---
title: "湖仓一体到底「合」了什么？Iceberg 元数据树与对象存储上的 MVCC"
date: 2026-12-05T14:15:00+08:00
draft: false
tags: ["湖仓一体", "Apache Iceberg", "数据湖", "MVCC", "大数据"]
categories: ["技术实践"]
slug: "iceberg-lakehouse-metadata-tree-mvcc"
summary: "2026 年 Iceberg v3 在主流云平台陆续 GA，湖仓之争尘埃落定。但湖仓一体的本质不是 Parquet，也不是某个 SQL 引擎，而是一棵不可变的元数据树：快照、清单、删除向量与原子提交。本文用数据库内核的视角，拆解 Iceberg 如何让对象存储拥有事务、时间旅行与行级更新。"
---

# 湖仓一体到底「合」了什么？Iceberg 元数据树与对象存储上的 MVCC

> 2026 年，数据圈的"表格式战争"基本结束了。Iceberg v3 在 Snowflake、Databricks、AWS S3 Tables 等平台陆续 GA，带来了删除向量、行级血缘和 VARIANT 类型；Databricks 早在 2024 年就把 Iceberg 创始团队所在的 Tabular 收入囊中，Delta 与 Iceberg 从对手变成了互相读写的"联邦"。REST Catalog 成为事实标准，"换引擎不搬数据"第一次真正成立。
>
> 但大多数人对 Iceberg 的理解仍停留在"一种开放表格式"。这篇文章往下挖一层：**它其实是把数据库的 MVCC 内核，搬到了对象存储上。**

## 一、先讲人话：一座没有目录卡的仓库

想象三种仓库：

- **Hive 时代的数据湖**：书按"年份/月份"堆进不同房间，找书靠房间号。想找"所有北京订单"？如果当初没按城市分房间，只能翻遍全馆——这就是全表扫描。想改分类方式？全馆搬家。
- **传统数据仓库**：有卡片目录和借阅系统，找书很快；但书必须按馆员规定的规格装订，搬出去别的图书馆就不认——这就是专有格式与封闭生态。
- **Iceberg**：书还是那些书（Parquet/ORC），但配了一套**版本化目录系统**。每次上架、下架、修改，都不动已经上架的书，只写一张新的目录页，然后原子地替换"总目录指针"。读者按某个目录版本取书，永远看到一致的一整套馆藏。

这套设计可以浓缩成三句话：

1. 数据文件一旦写下，**永不修改**（immutable）；
2. 所有变更 = 写新文件 + 写新元数据；
3. 提交 = **原子替换一个指针**。

眼熟吗？旧版本不被覆盖，新版本另起炉灶；读者拿快照，写者乐观并发——这就是数据库里的 **MVCC（多版本并发控制）**。Iceberg 没有发明新魔法，它只是把数据库玩了五十年的老办法，适配到了"没有 rename、没有随机写"的对象存储上。

## 二、四层元数据树：把"目录"变成"索引"

Iceberg 的表不是"一个目录下的文件集合"，而是一棵树：

```
Catalog（保存"当前元数据文件在哪"）
  └── table metadata.json      ← schema、分区 spec、快照日志、current-snapshot-id
        └── snapshot           ← 某一时刻的完整表状态（不是 diff）
              └── manifest list (Avro)   ← 每个 manifest 的分区边界 + 文件数
                    ├── manifest A (Avro) ← 数据文件清单 + 每列 min/max/null count
                    │     ├── data/0001.parquet
                    │     └── data/0002.parquet
                    └── manifest B (Avro)
                          └── data/0003.parquet
```

每一层都承担一次"剪枝"：

| 层 | 存什么 | 查询时用来干什么 |
|---|---|---|
| table metadata | schema（带 field ID）、分区 spec、快照列表 | 定位当前版本、支持 schema 演进 |
| manifest list | 每个 manifest 的分区上下界、文件计数 | 整段跳过不可能命中的 manifest |
| manifest | 每个数据文件的分区值、列级 min/max、null 数 | 跳过不可能命中的文件 |
| Parquet footer | row group / page 级统计 | 跳过不可能命中的页 |

于是查询计划不再需要 `LIST` 整个桶（对象存储上这是灾难），而是"读目录 → 读索引 → 只打开命中的文件"。Iceberg 规范里把目标写得很直白：**规划一次扫描用 O(1) 次远程调用，而不是随分区/文件数增长的 O(n) 次。**

真正妙的是**跨快照复用**：一次追加只产生新的 manifest，旧的 manifest 原封不动继续被引用；提交时只重写 manifest list 和一份很小的 metadata.json。这让每次提交的元数据开销正比于"变了多少文件"，而不是"表有多大"。

这其实就是函数式编程里的**持久化数据结构（persistent data structure）**：每次更新产生新根节点，未改动的子树全部共享。和 git 每次 commit 只新增一棵树、复用未变 blob 是同一个套路；和 LSM-Tree 里 SST 文件不可变、由 manifest 指路，也是一个模子。

## 三、一次 commit 发生了什么：五步与一个原子指针

假设要往表里追加一批数据：

1. 写数据文件（Parquet）到对象存储；
2. 如果有删除/更新，写对应的删除文件或删除向量；
3. 写新的 manifest，只登记这次新增/删除的文件；
4. 写新的 manifest list：老 manifest + 新 manifest；
5. 写新的 metadata.json（新 snapshot ID、新 sequence number）；
6. 到 Catalog 做一次 **compare-and-swap**：把指针从 `metadata-vN.json` 换到 `metadata-vN+1.json`。

第 6 步是唯一的"提交点"。两个写入者同时基于 vN 提交时，先到者成功，后到者的 CAS 失败，于是**校验 + 重放（rebase）**或直接报冲突——这就是乐观并发控制，读路径完全不需要加锁。

失败也很容易处理：如果进程在第 6 步之前崩溃，数据文件已经写进桶里，但没有被任何已提交快照引用，成了**孤儿文件**，由 `remove_orphan_files` 清理。旧快照引用的文件则要等快照过期（expire snapshots）后才能删——这几乎就是数据库的 "未提交事务垃圾" 与 "MVCC 旧版本回收"。

还有一个容易被忽略的细节：**sequence number**。每次成功提交分配一个递增序号，删除文件只作用于序号更小的数据文件。这样，一个并发的 DELETE 不会误杀刚刚插入的新行。它相当于 Iceberg 世界里的 LSN / 事务 ID。

也正因为如此，**Catalog 才是湖仓真正的控制面**。对象存储没有原子 rename，多文件提交的原子性必须由外部系统提供 CAS。格式开源了，但 catalog（REST Catalog、JDBC、Hive Metastore、Nessie）掌握着"谁是当前版本"，这也解释了为什么 2024 年之后，巨头们的竞争从"表格式"上移到了"catalog 与治理层"。

## 四、不可变文件怎么"改一行"：COW 与 MOR 的取舍

一个 1GB 的 Parquet 文件里改一行，怎么办？Iceberg 给出两条路：

| 策略 | 写路径 | 读路径 | 适合场景 |
|---|---|---|---|
| **COW**（copy-on-write） | 重写整个数据文件 | 直接读，无合并开销 | 批量更新、读多写少 |
| **MOR**（merge-on-read） | 只写删除文件/新数据文件 | 读时合并删除信息 | 高频小更新、流式摄入 |

MOR 的关键是"删除"怎么记。v2 用**位置删除文件**：每行记录 `(文件路径, 行号)`，读时与数据文件做 join；删除一多，读放大就上来了。v3 换成了**删除向量（deletion vector）**：每个数据文件配一个 Roaring bitmap，一个 bit 对应一行，`1` 表示已删除，存放在 Puffin 文件的 `deletion-vector-v1` blob 里，manifest 条目只记录偏移和长度。读时一次 ranged read 拿到位图，按行号 O(1) 判位，不再 join 一堆删除文件。

规范还加了一条硬约束：**每个数据文件最多一个删除向量**。这逼着引擎在写入时就合并删除信息，而不是像 v2 那样让删除文件无限堆积——用规范强制把"读放大的锅"摁在写路径上。

代价并没有消失，只是被挪到了别处：

- 删除向量/删除文件积累 → 读放大；
- 定期 compaction 重写数据文件、应用删除、丢弃旧向量 → 写放大；
- 旧快照和孤儿文件占着存储 → 空间放大。

写放大、读放大、空间放大，三者最多同时压住两个——这是存储引擎的"不可能三角"，湖仓也不例外。COW 选了读，MOR 选了写，compaction 在中间找平衡。

## 五、分区演进：把"目录名"变成"元数据里的函数"

Hive 的分区是**物理目录**：`dt=2026-12-05/hour=14/`。它有两个硬伤：查询必须知道分区列；改分区粒度等于全表重写。

Iceberg 把分区变成了**表配置里的转换函数**：`identity`、`bucket[N]`、`truncate[W]`、`year/month/day/hour`，全部作用在源列上。更关键的是，每个 manifest 都记录自己使用的 partition spec ID，**多种分区规格可以在同一张表里共存**：

```
2025 年的文件：按 day(ts) 分区   ─┐
2026 年的文件：按 hour(ts) 分区  ─┴→ 同一个快照， planner 分别处理
```

于是"日志表从按天分区改成按小时分区"只需要改 spec，新数据按新规则写，历史文件一个都不用搬。用户查询时写 `WHERE ts >= '...'` 即可，引擎自动推导出该扫哪些分区——这就是**隐藏分区（hidden partitioning）**。

本质上是把"物理布局"从"用户可见的目录约定"里解耦出来，交给元数据描述。和数据库里"逻辑 schema 不变、物理索引可以换"是同一个思想，只是湖仓把它做成了表级、可并存、可演进的。

## 六、代价清单：湖仓不是免费的数据库

- **小文件问题**：流式写入每分钟提交一次，就是成千上万个几 MB 的 Parquet；manifest 和文件数一起膨胀，规划变慢。必须配合 compaction / bin-packing，把目标文件大小调大。
- **元数据沼泽**：快照、manifest、删除向量都会累积。生产环境要定时 `expire_snapshots`、`rewrite_manifests`、`remove_orphan_files`。**Iceberg 表的主要运维对象不是数据，是元数据。**
- **并发写有边界**：乐观并发适合追加和分区级冲突；大量写入者高频改同一批行，会不断冲突重试。它不是 OLTP 数据库，别拿它当 MySQL 用。
- **Catalog 是单点**：控制面挂了，提交就停；REST Catalog 要做 HA 和权限治理，这部分的复杂度常被低估。
- **引擎决定下限**：同一张表，Trino、Spark、DuckDB 的表现可能差几倍；文件大小、排序、统计信息质量，比"选了哪个格式"更影响体验。
- **它只是湖仓的一层**：湖仓 = 对象存储 + 表格式 + Catalog + 计算引擎 + 治理。Iceberg 负责中间两层，不负责让你"自动变快"。

顺便把几个常被拿来对比的格式放在一起：

| | 元数据模型 | 行级更新 | 强项 |
|---|---|---|---|
| **Iceberg** | 快照 + manifest 树 | COW / MOR + v3 删除向量 | 多引擎、超大规模、开放标准 |
| **Delta Lake** | JSON 事务日志 + Parquet checkpoint | COW / deletion vectors | Databricks 生态、Spark 体验 |
| **Hudi** | timeline + file group | COW / MOR + 索引 | 流式 upsert、增量拉取 |
| **Paimon** | LSM 树 + 快照 | LSM 合并 | Flink 流批一体、实时湖仓 |

## 七、结尾：数据库的五十年，在对象存储上重演

"湖仓一体"常被理解成"用一套引擎同时查湖和仓"，但真正被合起来的是**元数据与事务语义**：用数据湖的廉价存储，加上数据仓库的目录、快照和原子提交。

回头看，Iceberg 身上全是数据库内核的老朋友：

- 不可变数据文件 + 版本化元数据 = **MVCC**；
- manifest 树跨快照共享 = **持久化索引 / COW B+Tree**；
- 删除向量 = **tombstone**，compaction = **vacuum / LSM merge**；
- Catalog 的 CAS = **WAL 的 commit record**。

2026 年的新变化，是把这套内核继续往前推：v3 的 VARIANT、地理类型和行级血缘，让湖开始承接半结构化与 AI 数据；仍在开发中的 v4 则要用 **adaptive metadata tree / root manifest** 替代 manifest list，继续压低小提交的元数据成本。表格式标准化之后，竞争上移到了 catalog、引擎和治理——但底座仍然是那棵树，和那个原子替换的指针。

所以下次有人问"湖仓一体到底是什么"，别只说 "Parquet + SQL"。更准确的说法是：**它是一棵永远不会被原地修改的树，和一个永远原子替换的指针。**
