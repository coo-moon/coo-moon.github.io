---
title: "MapReduce 论文精读：三行模型如何把一千台机器变成一台计算机"
date: 2026-12-11T12:00:00+08:00
draft: false
tags: ["论文精读", "MapReduce", "分布式计算", "大数据", "Google"]
categories: ["数据库"]
slug: "mapreduce-simplified-data-processing"
summary: "Google 2004 年的 MapReduce 论文逐节精读：map/reduce 编程模型、M/R 与 master 的执行流程、靠重新执行实现的容错、locality/combiner/backup task 等工程优化、1TB grep 与 sort 的真实数字，以及从数据库内核视角看它的局限与遗产。"
---

# MapReduce 论文精读：三行模型如何把一千台机器变成一台计算机

> **原文**：MapReduce: Simplified Data Processing on Large Clusters
> **发表**：OSDI 2004（USENIX 操作系统设计与实现研讨会）
> **作者**：Jeffrey Dean、Sanjay Ghemawat（Google）
> **一句话**：把并行、分布、容错都藏进一个库，用户只写 `map` 和 `reduce` 两个函数。

这篇论文发表于 2004 年，但它描述的问题在 2026 年依然没有过时：**数据太大，一台机器放不下；计算太慢，一台机器算不完；机器太多，随时会坏。** 今天你用 Spark、Flink、Hive，甚至写一个 LLM 数据清洗管道，仍然绕不开它定义的几个词——split、shuffle、partition、straggler、re-execution。

不过，MapReduce 最容易被讲成“WordCount 示例”。这显然低估了它。它真正厉害的地方，是把分布式系统里最脏的那部分——并行化、数据分发、失败处理、负载均衡——从业务代码里拿掉，塞进一个运行时。**程序员写的是单机思维的纯函数，跑起来却是一千台机器。**

下面按论文的脉络拆一遍。最后两节我会从数据库内核的视角，聊聊它和并行数据库的恩怨，以及为什么今天 SQL 引擎反而赢了分析市场。

---

## 一、2003 年的 Google：每个计算都要重写一遍分布式

论文开头描述的场景很朴素。Google 内部有几百个“专用计算”：

- 处理爬下来的网页；
- 分析每天几亿条请求日志；
- 构建倒排索引；
- 统计每个 host 的页面数；
- 找出当天最热门的查询；
- 计算网页之间的反向链接图。

这些计算**概念上都很简单**，很多用几十行单机代码就能表达。但数据量一大，就必须拆到几百上千台机器上。于是每个程序都要自己处理：

- 怎么把输入切开、分给不同机器；
- 怎么把中间结果按 key 送到正确的机器；
- 某台机器中途挂了怎么办；
- 某台机器特别慢怎么办；
- 网络带宽不够怎么办。

论文里有一句很精辟的话：

> The issues of how to parallelize the computation, distribute the data, and handle failures conspire to obscure the original simple computation with large amounts of complex code.

翻译过来：**并行、分发、容错这三件事合谋，把原本简单的计算淹没在了大量复杂代码里。**

MapReduce 的出发点就是：既然每个程序都要重复解决这些问题，那就把它们抽成一个库。用户只提供两个函数：

```text
map    (k1, v1)             -> list(k2, v2)
reduce (k2, list(v2))       -> list(v2)
```

剩下的交给框架。这个模型来自 Lisp 等函数式语言里的 `map` 和 `reduce`，但 Google 的贡献不是发明这两个函数，而是**给它们配了一个能在一千台商品机上容错运行的实现**。

---

## 二、模型：Map 和 Reduce 到底在做什么

### 2.1 类型签名

论文给出的类型非常干净：

```text
map    (k1, v1)        → list(k2, v2)
reduce (k2, list(v2))  → list(v2)
```

几个关键点：

1. **Map 的输入和输出是不同类型的域**：输入的 key/value 是一类，输出的中间 key/value 是另一类。
2. **Reduce 的输入 key 和输出 key 属于同一个域**，中间 value 和输出 value 也是。
3. **同一个中间 key 的所有 value 会被聚在一起**，交给一次 `reduce` 调用。
4. Reduce 拿到的是 **iterator**，不是完整 list。这意味着某个 key 对应的 value 可能有几千万个，不能全部塞进内存——框架会流式地喂给用户代码。

第 4 点经常被忽略，但它是 MapReduce 能处理大数据的关键：**“group by key” 是框架做的，用户代码只负责“看到这个 key 的所有 value 时怎么归约”。**

### 2.2 最经典的例子：WordCount

论文里的伪代码：

```text
map(String key, String value):
    // key: document name
    // value: document contents
    for each word w in value:
        EmitIntermediate(w, "1");

reduce(String key, Iterator values):
    // key: a word
    // values: a list of counts
    int result = 0;
    for each v in values:
        result += ParseInt(v);
    Emit(AsString(result));
```

Map 把每个单词变成 `(word, 1)`，Reduce 把同一个单词的所有 `1` 加起来。就这么简单。

但注意：**Map 阶段并没有把同一个单词的 `1` 合并**，它只是傻傻地发出去。合并发生在 Reduce 阶段的 `for each v in values` 里。后面我们会看到，Combiner 做的正是把这个合并提前到 Map 端，从而大幅减少网络传输。

### 2.3 不止 WordCount：论文里的六个例子

论文用一张表证明了“这个模型能表达很多东西”：

| 任务 | Map 做什么 | Reduce 做什么 |
|:--|:--|:--|
| 分布式 Grep | 匹配到 pattern 就输出该行 | 原样复制，相当于 identity |
| URL 访问频次 | 输出 `⟨URL, 1⟩` | 对同一个 URL 求和 |
| 反向网页链接图 | 对页面里的每个链接输出 `⟨target, source⟩` | 把同一个 target 的所有 source 拼成 list |
| 每个 host 的 term vector | 对每篇文档输出 `⟨hostname, term vector⟩` | 把同一个 host 的所有 term vector 相加，丢掉低频词 |
| 倒排索引 | 解析文档，输出 `⟨word, document ID⟩` | 对同一个 word 的 doc ID 排序，输出 `⟨word, list(docID)⟩` |
| 分布式排序 | 提取 key，输出 `⟨key, record⟩` | 原样输出，靠分区和排序保证全局有序 |

这张表看起来平平无奇，但它说明了一件事：**很多“大数据处理”本质上是同一类形状**——对每条记录做点变换，然后按某个 key 聚合。MapReduce 把这类形状固定下来，换来了自动并行化和容错。

当然，反过来说，**只能表达这类形状，也是它最大的局限**。后面会展开。

---

## 三、执行流程：Master、Worker 和那一次 Shuffle

论文第 3 节讲实现。先给结论：

- **输入被切成 M 个 split**，每个 split 通常 16MB–64MB；
- **中间 key 空间被分成 R 个分区**，默认 `hash(key) mod R`；
- 一个 **master** 负责调度，其余是 **worker**；
- Map 的中间结果**写本地磁盘**，Reduce 通过 RPC 远程读取；
- Reduce 读完所有中间数据后**按 key 排序**，再逐个 key 调用用户函数；
- 最终输出是 **R 个文件**，通常直接作为下一个 MapReduce job 的输入，不需要合并成一个大文件。

完整流程七步，对应论文 Figure 1：

```text
                     ┌──────────────┐
                     │    Master    │
                     │  调度 M+R    │
                     └──────┬───────┘
                            │ assign
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │ Worker  │  ...   │ Worker  │  ...   │ Worker  │
   │  Map    │        │  Map    │        │  Map    │
   └────┬────┘        └────┬────┘        └────┬────┘
        │ 本地磁盘 R 个分区  │                  │
        └──────────┬────────┴──────────────────┘
                   │ 远程 RPC 读取（shuffle）
                   ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │ Worker  │  ...   │ Worker  │  ...   │ Worker  │
   │ Reduce  │        │ Reduce  │        │ Reduce  │
   └────┬────┘        └────┬────┘        └────┬────┘
        ▼                  ▼                  ▼
    output 0           output 1           output R-1
              （写到 GFS，全局持久化）
```

### 3.1 七步细节

1. **切分**：用户程序调用 `MapReduce`，库把输入文件切成 M 个 split（典型 16–64MB），然后在集群上启动一堆程序副本。
2. **选 master**：其中一个副本是 master，其余是 worker。master 有 M 个 map 任务、R 个 reduce 任务要分配。
3. **Map 读入**：拿到 map 任务的 worker 读取对应的 split，解析出 key/value，喂给用户的 `Map`。中间结果先缓存在内存。
4. **写本地磁盘**：缓冲的中间结果**周期性地**写到本地磁盘，并按分区函数切成 R 个区域。这些文件的位置回传给 master，由 master 转告 reduce worker。
5. **Shuffle**：reduce worker 通过 RPC 从 map worker 的本地磁盘读取中间数据。读完后**按中间 key 排序**，这样同一个 key 的所有 value 会连续出现。中间数据太大放不下内存时，用外部排序。
6. **Reduce**：reduce worker 遍历排序后的数据，对每个唯一的 key 调用用户的 `Reduce`，输出追加到这个 reduce 分区的最终文件。
7. **返回**：所有 map 和 reduce 任务完成后，master 唤醒用户程序，`MapReduce` 调用返回。

### 3.2 为什么中间结果写本地磁盘，最终结果写 GFS？

这是理解 MapReduce 的第一个关键设计。

- **中间结果**是临时的，只会被 reduce 读一次（或者少数几次），没必要复制三份写到 GFS。写本地磁盘最快，也最省网络。
- **最终结果**是用户要的，必须持久化、可靠，所以写到 GFS（Google File System），由 GFS 负责复制。
- 如果 map 所在机器挂了，本地中间结果就没了——**没关系，重新跑这个 map 任务就行**。这是“用重新计算换存储可靠性”的典型交易。
- 如果 reduce 所在机器挂了，已经完成的 reduce 输出在 GFS 上，不需要重跑；只需要重跑没完成的 reduce 任务。

所以论文里说：**completed map tasks 要重跑，completed reduce tasks 不用重跑。** 原因不是 map 更重要，而是 map 的输出在本地磁盘、reduce 的输出在全局文件系统。

### 3.3 Master 的状态有多大？

Master 要为每个 map/reduce 任务记录：

- 状态：idle / in-progress / completed；
- 执行它的 worker；
- 对于已完成的 map 任务，还要记录它产生的 R 个中间文件的位置和大小。

所以调度决策是 `O(M + R)`，内存状态是 `O(M × R)`。论文说常数很小：**每个 map/reduce 任务对大约 1 字节**。这不是理论上的小，而是真的能跑：论文提到常用配置是 **M = 200,000，R = 5,000，使用 2,000 台 worker**——20 万个 map 任务，状态表约 1GB 量级，分摊到 master 内存里可以接受。

### 3.4 为什么 M 和 R 要远大于机器数？

论文 3.5 节专门讲了 task granularity：

- 每个 worker 执行很多个小任务，**动态负载均衡**才好做；
- 某台机器挂了，它完成的很多 map 任务可以分散到其他机器上重跑，恢复更快；
- 但 M、R 也不能无限大，因为 master 要维护 `O(M×R)` 状态，而且 R 受输出文件数约束。

经验值：**map 任务处理 16–64MB 输入**，R 取 worker 数量的一个小倍数。论文的常用配置是 M=200,000、R=5,000、2,000 台机器。

---

## 四、容错：为什么“重新跑一遍”就够了

分布式系统里，容错通常有三条路：

1. 复制（replication）：每份数据存多份；
2. 检查点（checkpoint）：定期落盘，失败后回滚；
3. 重新执行（re-execution）：失败了就重算。

MapReduce 选的是第三条，而且选得很彻底。**它敢这么做，是因为 map 和 reduce 被限制成了纯函数**：给定同样的输入，永远产生同样的输出；没有副作用，没有外部状态。既然是纯函数，重跑就是安全的。

### 4.1 Worker 失败

Master 会周期性 ping 每个 worker。如果一段时间没有响应，就标记为 failed：

- 这个 worker 上**已经完成**的 map 任务，全部重置为 idle，等待被其他 worker 重跑；
- 这个 worker 上**正在执行**的 map/reduce 任务，也重置为 idle；
- 这个 worker 上**已经完成**的 reduce 任务，不需要重跑，因为输出已经在 GFS 上。

当 map 任务从 worker A 换到 worker B 重跑后，所有正在执行 reduce 的 worker 会收到通知：**如果还没从 A 读数据，就去 B 读。**

论文举了一个真实例子：一次 MapReduce 运行期间，网络维护导致**每次 80 台机器**失联几分钟。master 只是把这些机器上的工作重新执行，整个作业继续前进，最终完成。

### 4.2 Master 失败

论文很诚实：

- master 可以定期把状态写 checkpoint，理论上挂了可以从 checkpoint 恢复；
- 但当前实现**直接 abort 整个作业**，由客户端决定是否重试；
- 理由是：只有一个 master，它挂的概率很低。

这在 2004 年是合理的工程取舍，但在生产系统里 master 是单点。后来的 Hadoop 给 JobTracker 做了 HA，Spark 给 driver 做了恢复，本质上都是在补这个洞。

### 4.3 失败语义：确定性是关键

论文 3.3 节讨论了语义：

- 如果用户的 map/reduce 是**确定性函数**，那么整个分布式执行的输出，和“在一台机器上顺序执行”完全一样。
- 实现上靠两点：
  1. **原子提交**：每个任务先写私有临时文件，完成后通过原子 rename 变成最终文件；
  2. **master 去重**：如果收到同一个 map 任务的重复完成消息，只认第一次。
- 如果 map/reduce 是**非确定性的**，语义会弱一些：不同的 reduce 分区可能看到同一个 map 任务的不同次执行结果。论文认为这仍然“可接受”，因为大多数用户函数是确定性的。

这段看起来是理论细节，其实是 MapReduce 能大胆重跑的根基。**如果 map 里写了个“往数据库插一条记录”的副作用，重跑就会重复插入。** 所以论文 4.5 节专门说：副作用要由应用自己保证原子性和幂等性，通常也是写临时文件再 rename。

---

## 五、工程优化：论文真正见功力的地方

如果只有 map/reduce 两个函数，MapReduce 只是一个漂亮的编程模型。让它能在 2004 年的商品机上跑出规模的是下面这些优化。

### 5.1 Locality：把计算搬到数据旁边

论文说，网络带宽是集群里最稀缺的资源。Google 的 GFS 把文件切成 **64MB 的 block**，每个 block 存 **3 个副本**，分散在不同的机器上。

Master 在调度 map 任务时，会看输入文件的位置：

- 优先把 map 任务调度到**存有该输入副本的机器**；
- 如果不行，就调度到**同一台交换机下**的机器；
- 再不行，才走跨机架网络。

论文说，在集群大部分机器都参与的大作业里，**大多数输入数据都是本地读取的，不消耗网络带宽**。这也解释了后面性能数据里，为什么 map 的输入速率能远高于 shuffle 速率。

这个思想后来被概括成一句话：**Move computation to data, not data to computation.** 今天的 Spark、Flink、Trino 仍然在做同样的事。

### 5.2 Combiner：在 Map 端先做一次局部合并

WordCount 里，每个 map 任务会输出成百上千个 `⟨the, 1⟩`。如果全部通过网络发给 reduce，网络会被大量重复的 key 淹没。

Combiner 允许用户提供一个“局部合并”函数：

- 它在**每个 map 机器上**执行；
- 通常和 reduce 用同一份代码；
- 区别是：reduce 的输出写最终文件，combiner 的输出写中间文件，之后还会再发给 reduce；
- 框架可能调用它 **0 次、1 次或多次**。

因此，Combiner 有一个硬性前提：**reduce 函数必须是可交换、可结合的（commutative and associative）**，而且不能改变最终结果。WordCount 的加法满足；求平均值就不行（除非 combiner 传递 `(sum, count)` 二元组，而不是单个平均值）。

Combiner 的收益很直接：**把 shuffle 的数据量降下来**。论文说某些类型的作业因此显著加速。

### 5.3 Partitioning：数据怎么分到 R 个 reduce

默认分区函数是 `hash(key) mod R`，通常能把数据分得比较均匀。但用户也可以自定义。

论文举的例子：如果输出 key 是 URL，而用户希望**同一个 host 的所有 URL 进入同一个输出文件**，可以用：

```text
hash(Hostname(urlkey)) mod R
```

这就是“按业务语义分区”。代价是：如果某个 host 特别大，就会造成**数据倾斜**，一个 reduce 任务拖慢整个作业。MapReduce 没有自动处理倾斜的机制，只能靠用户设计 key 和分区函数。这也是它被后来引擎诟病的地方之一。

### 5.4 Ordering：分区内有序

MapReduce 保证：**在每个 reduce 分区内，中间 key/value 按 key 递增处理。**

这个保证带来两个好处：

- 输出文件天然按 key 有序，方便后续做随机查找；
- 如果用户要做排序，直接让 reduce 输出原样数据即可（Identity reducer），后面接一个按范围分区的 partitioner，就能得到全局有序的输出。

### 5.5 Backup Tasks：对付“拖后腿的机器”

这是论文里最实用的一个优化。

一个作业快结束时，经常有少数几个任务跑得特别慢，把整个作业的完成时间拖得很长。论文叫这些任务 **stragglers**。原因五花八门：

- 某台机器磁盘有问题，读速度从 30MB/s 掉到 1MB/s；
- 同一台机器上跑了别的任务，抢 CPU/内存/磁盘/网络；
- 机器初始化 bug 导致 CPU cache 被禁用，计算慢了 **100 倍以上**。

MapReduce 的办法很简单：**当作业接近完成时，master 给剩下还在跑的任务都启动一份 backup execution。** 哪个副本先完成，就把这个任务标记为完成。论文说，这个机制通常只增加**几个百分点**的计算资源，但效果巨大：

- 排序程序不启用 backup task：**1283 秒**；
- 启用 backup task：**891 秒**；
- 也就是说，**不启用会慢 44%**。

这背后是一个重要的系统思想：**尾延迟（tail latency）往往由最慢的少数任务决定，复制执行比优化平均情况更划算。**

### 5.6 其他小优化

论文第 4 节还列了一堆工程细节，挑几个有意思的：

- **Skipping bad records**：某条记录让用户代码确定性崩溃（比如第三方库 bug），可以跳过它继续跑。实现是 worker 捕获 SIGSEGV/SIGBUS，发一个 UDP “last gasp” 包给 master，master 发现同一条记录失败多次就标记跳过。
- **Local execution**：提供一个单机顺序执行版本，方便用 gdb 调试，不用一上来就上集群。
- **Status page**：master 内置 HTTP server，展示任务进度、输入/输出字节、处理速率、失败 worker 等。
- **Counters**：用户代码可以定义计数器（比如“处理了多少个单词”），master 聚合并去重（避免 backup task 重复计数）。
- **Input/output types**：文本按行解析（key 是偏移量，value 是行内容），也支持按 key 排序的格式；用户可以扩展 reader，甚至从数据库读。

---

## 六、性能：2004 年的 1TB 是什么概念

论文第 5 节的实验环境：

| 项目 | 配置 |
|:--|:--|
| 机器数 | 约 1,800 台 |
| CPU | 双路 2GHz Intel Xeon，开启超线程 |
| 内存 | 4GB（其中约 1–1.5GB 被其他任务占用） |
| 磁盘 | 2 × 160GB IDE |
| 网络 | 千兆以太网，两级树状交换网络，根带宽约 100–200Gbps |
| 机房间延迟 | 同一机房，任意两台机器 RTT < 1ms |

### 6.1 Grep：1TB 数据，150 秒

Grep 任务扫描 **10^10 条 100 字节的记录**，约 1TB 数据，寻找一个比较稀有的三字符 pattern（总共命中 **92,337 条**）。

- 输入切成约 64MB 的 split，**M = 15,000**；
- 输出放到一个文件，**R = 1**；
- 当 1,764 个 worker 参与时，扫描速率峰值超过 **30GB/s**；
- 整个计算约 **150 秒**，其中约 **60 秒是启动开销**（把程序分发到所有 worker、打开 1,000 个输入文件、获取 locality 信息）。

150 秒里 60 秒是启动，说明当年“让一千台机器同时开始干活”本身就是一项开销。这也解释了为什么 MapReduce 不适合小数据：**启动成本比计算还贵。**

### 6.2 Sort：1TB 排序，891 秒

排序程序更接近 TeraSort benchmark：

- 输入同样是 10^10 条 100 字节记录，约 1TB；
- 用户代码**不到 50 行**；
- Map 提取 10 字节的排序 key，输出 `⟨key, 原始记录⟩`；
- Reduce 用 Identity 函数，原样输出；
- **M = 15,000，R = 4,000**；
- 输出写到 GFS，2 副本，所以最终写了约 **2TB**。

结果：

- 正常执行：**891 秒**；
- 当时 TeraSort 最好成绩：**1,057 秒**；
- 关闭 backup task：**1,283 秒**（慢 44%）；
- 运行几分钟后**故意杀掉 1,746 个 worker 中的 200 个**：**933 秒**，只比正常慢 **5%**。

为什么 sort 的输入速率低于 grep？因为 sort 的 map 任务要把中间结果写到本地磁盘，大约一半的时间和 I/O 花在这上面；grep 的中间结果几乎可以忽略。

为什么 shuffle 速率高于输出速率？因为输出写了两份副本；论文还特意说，如果 GFS 用纠删码而不是复制，写网络的带宽可以降低。

### 6.3 这组数字的真正含义

891 秒 ≈ 15 分钟，1TB 数据，1,800 台 2004 年的机器。按今天的标准，单机 NVMe 都能在几分钟内处理 1TB，更别说现在的分布式引擎。但这组数字的价值不在绝对值，而在于**它展示了近乎线性的扩展形态**：

- 1,764 个 worker 把 grep 扫描推到 30GB/s；
- 杀掉 200 个 worker 只损失 5%；
- 关掉 backup task 却损失 44%。

**前者说明“机器多”能换来吞吐，后者说明“尾部任务”才是真正的敌人。** 这两个结论今天仍然成立。

---

## 七、真实使用：2004 年 8 月，一个月 29,423 个作业

论文第 6 节给了一张表，是 Google 内部 2004 年 8 月一部分 MapReduce 作业的统计：

| 指标 | 数值 |
|:--|--:|
| 作业数 | 29,423 |
| 平均完成时间 | 634 秒 |
| 消耗机器天数 | 79,186 天 |
| 读取输入 | 3,288 TB |
| 产生中间数据 | 758 TB |
| 写出输出 | 193 TB |
| 每个作业平均机器数 | 157 台 |
| 每个作业平均 worker 死亡数 | 1.2 台 |
| 每个作业平均 map 任务数 | 3,351 |
| 每个作业平均 reduce 任务数 | 55 |
| 不同 map 实现 | 395 种 |
| 不同 reduce 实现 | 269 种 |
| 不同 map/reduce 组合 | 426 种 |

几个观察：

- **一个月 3,288TB 输入**，2004 年这是非常惊人的量级；
- **平均每个作业 157 台机器，平均死亡 1.2 台 worker**——注意，这是“平均每个作业”，不是“平均每天”。机器故障是常态，不是异常；
- **395 种 map、269 种 reduce、426 种组合**——说明它不是只服务于某一类业务，而是成了内部通用的数据处理底座；
- 中间数据 758TB，是输入的四分之一左右；输出 193TB，说明大部分中间数据被合并掉了——这正是 combiner 和 reduce 的价值。

论文还讲了最重的一个用例：**重写 Google 的生产索引系统**。

- 原始文档超过 **20TB**；
- 整个索引流程由 **5 到 10 个 MapReduce 作业**串联组成；
- 原来一个阶段的代码约 **3,800 行 C++**，用 MapReduce 重写后约 **700 行**；
- 原来要几个月才能改动的流程，新系统里**几天**就能改；
- 运维变简单：机器故障、慢机器、网络抖动由库自动处理，不用人工介入。

3,800 行降到 700 行，不是“代码高尔夫”，而是**把分布式系统的复杂度从业务代码里移走了**。论文说，这是 MapReduce 最核心的价值：让没有分布式系统经验的程序员，也能用上千台机器。

---

## 八、局限与批评：MapReduce 不是终点

读论文要读它的边界。MapReduce 的局限，论文自己也承认了一部分，后来又被系统界反复批评。

### 8.1 固定的两阶段模型

MapReduce 只有 Map → Shuffle → Reduce 两个阶段。很多真实计算不适合这个形状：

- **迭代算法**：PageRank、K-means、梯度下降、图算法，每一轮都要读写 HDFS；
- **多表 Join**：复杂查询需要多个 MapReduce 作业串联，中间结果反复落盘；
- **有状态计算**：流式聚合、会话窗口，MapReduce 不是为这个设计的；
- **低延迟查询**：启动开销 + 批处理模型，不适合交互式 SQL。

Spark 之所以在 2010 年后崛起，核心就是：**用 DAG 代替固定的两阶段，用内存代替每一步落盘**。RDD 的论文标题就是“Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing”，针对的正是 MapReduce 的落盘开销。

### 8.2 没有 Schema、没有索引、没有优化器

MapReduce 只认 key/value 字节串，用户自己解析、自己设计 key、自己决定分区。它没有：

- 表结构（schema）；
- 统计信息（statistics）；
- 索引（index）；
- 基于代价的查询优化器（cost-based optimizer）；
- 声明式查询语言（SQL）。

这意味着同样一个“按 URL 统计访问量”的任务，用户要自己写 map/reduce、自己设计 key、自己处理倾斜；而并行数据库里，一句 SQL 加优化器就能做很多事。

2008 年，Michael Stonebraker 等人发表了一篇很有争议的文章 **《MapReduce: A Major Step Backwards》**，观点很直接：MapReduce 缺 schema、缺索引、缺优化器，是站在“20 年并行数据库研究”的肩膀上往回走。支持者则反驳：MapReduce 的价值在于**在廉价商品机上、以极低的编程门槛处理超大规模非结构化数据**，而当时的并行数据库价格昂贵、部署复杂、扩展性有限。

这场争论没有绝对的赢家，但结果是清楚的：**后来的系统把两边结合了**。Hive 给 Hadoop 加了 SQL 和 schema；Spark SQL 加了 Catalyst 优化器；Presto/Trino、ClickHouse 在分析场景把 SQL 执行做到极致。MapReduce 从“一种编程范式”变成了“查询引擎里的一个算子”。

### 8.3 数据倾斜要靠用户

`hash(key) mod R` 在 key 分布均匀时很好，但如果某个 key 特别大（比如一个热门 URL、一个巨型 host），就会有一个 reduce 任务处理绝大部分数据，其他 reduce 干等。

MapReduce 没有自动的 skew handling。用户只能在 key 设计上做文章（加随机前缀、二次聚合、自定义 partitioner）。这是一个典型的**把复杂度推给用户**的设计。

### 8.4 Master 单点与语义边界

- master 挂了整个作业 abort，虽然有 checkpoint 的设想，但实现没有做自动恢复；
- 非确定性函数的语义较弱；
- 副作用需要用户自己保证幂等。

这些在论文里都有讨论，不是隐藏的缺陷。读论文时，**作者主动写出来的局限，往往比优点更有信息量**——它告诉你这个系统在哪些条件下成立。

---

## 九、从数据库内核视角看 MapReduce

这一节是我自己的读后延伸。做过 TP/OLAP 的人看 MapReduce，会有一种强烈的既视感：**它其实就是一套被重新包装过的并行查询执行器。**

### 9.1 算子映射

| MapReduce 概念 | 数据库执行里的对应物 | 说明 |
|:--|:--|:--|
| Map | Scan + Project + UDF | 读输入、做变换、输出中间 tuple |
| Shuffle | Exchange / Hash Partition | 按 key 重新分布数据 |
| Sort | Sort 算子 | reduce 端按 key 排序，保证 group 连续 |
| Reduce | Group By + Aggregation | 对同一个 key 的所有 value 归约 |
| Combiner | Map 端局部聚合（partial aggregation） | 减少 shuffle 数据量 |
| Partitioner | 分布键 / hash 分桶 | 决定数据去哪个分区 |
| Master | Coordinator / Executor Driver | 调度、状态管理、失败重试 |
| Re-execution | Restart recovery | 粗粒度的“从任务边界重来” |
| Output files | 物化结果（materialization） | 每个作业写 R 个文件 |

把这张表对完，你会发现：**MapReduce 的“创新”在数据库人眼里并不新**——hash join、partial aggregation、exchange、sort 都是并行数据库的老朋友。

但 MapReduce 有两个数据库系统当时不太愿意做的东西：

1. **任意 UDF**：Map 和 Reduce 可以是任意代码，不要求声明式 SQL；这使得它能处理非结构化数据、复杂解析、机器学习特征提取。
2. **商品机上的大规模容错**：不是靠昂贵的高可用硬件，而是靠“任务级重执行”在几千台廉价机器上容错。这个工程能力，是当时并行数据库产品没有普及到的规模。

### 9.2 为什么最后是 SQL 赢了分析市场？

因为 SQL 引擎把 MapReduce 的通用性和数据库的优化能力结合了：

- **声明式**：用户说“要什么”，不说“怎么算”；
- **优化器**：基于统计信息选择 join order、join 算法、聚合方式；
- **列式存储 + 向量化**：减少 I/O、提高 CPU 利用率；
- **代码生成**：把查询编译成机器码；
- **事务与元数据**：schema、ACID、权限、血缘。

Spark SQL、Trino、ClickHouse、DuckDB 都是这条路。MapReduce 则退居为“批处理原语”和“教学模型”。

但这不代表 MapReduce 的理念消失了。**恰恰相反，它已经变成了所有引擎的默认假设**：

- 数据要按 key 分区（partition）；
- 分区之间要 shuffle；
- shuffle 要尽量在 map 端先聚合（combiner）；
- 慢任务要用 speculative execution 复制跑（backup task）；
- 失败要能按任务粒度重试（re-execution）；
- 计算要尽量靠近数据（locality）。

今天的分布式 SQL 引擎，每一个都能找到这几条的影子。**MapReduce 不是被抛弃了，而是被吸收进了后来者的身体里。**

### 9.3 如果面试被问到

几个高频问题，答题要点：

| 问题 | 答题要点 |
|:--|:--|
| 为什么 map 输出写本地磁盘，而不是 GFS？ | 中间结果临时、只读一次；本地磁盘省网络；失败可重算。最终结果才需要 GFS 的持久化/复制。 |
| worker 挂了，为什么已完成 map 要重跑，reduce 不用？ | map 输出在本地磁盘，机器挂了就没了；reduce 输出在 GFS，已经持久化。 |
| Combiner 的使用条件？ | reduce 必须是可交换、可结合的；combiner 可能被调用 0/1/多次；不能改变最终结果。平均值场景要传 `(sum, count)`。 |
| 数据倾斜怎么处理？ | 自定义 partitioner、给 key 加随机前缀做二次聚合、拆分热点 key、采样预估分区。MapReduce 本身不自动处理。 |
| Backup task 是什么？ | 作业接近完成时，为仍在运行的任务启动备份执行；谁先完成算谁。用于对抗 straggler；论文中关闭它排序慢 44%。 |
| Master 挂了怎么办？ | 论文实现是 abort 整个作业，客户端重试；可以定期 checkpoint，但没有自动恢复。生产系统后来补了 HA。 |
| MapReduce 为什么不适合迭代计算？ | 固定两阶段，每轮读写 HDFS；没有内存缓存/DAG；启动开销大。Spark 用 RDD 内存缓存 + DAG 解决。 |
| MapReduce 和并行数据库的区别？ | MR 无 schema/索引/优化器，靠 UDF 和 task 级重执行；并行 DBMS 有声明式 SQL、优化器、事务，但部署成本高、扩展性受限于当时硬件。后来 Spark SQL 融合两者。 |

---

## 十、核心数字与公式速查

| 项目 | 数值/公式 |
|:--|:--|
| 编程模型 | `map (k1,v1) → list(k2,v2)`；`reduce (k2,list(v2)) → list(v2)` |
| 输入 split | 16–64MB |
| 中间分区 | `hash(key) mod R`（可自定义） |
| 中间结果 | 写 map 机器本地磁盘，R 个分区 |
| 最终结果 | 写 GFS，R 个输出文件 |
| GFS block | 64MB，默认 3 副本 |
| Master 状态 | `O(M+R)` 调度、`O(M×R)` 内存，约 1 字节/任务对 |
| 常用规模 | M=200,000，R=5,000，2,000 台 worker |
| Grep | 约 1TB，M=15,000，R=1，峰值 >30GB/s，150 秒（约 60 秒启动） |
| Sort | 约 1TB，M=15,000，R=4,000，891 秒；TeraSort 最好 1,057 秒 |
| 关闭 backup task | 1,283 秒（慢 44%） |
| 杀掉 200/1,746 worker | 933 秒（慢 5%） |
| 2004 年 8 月作业数 | 29,423 |
| 2004 年 8 月输入 | 3,288 TB |
| 2004 年 8 月中间数据 | 758 TB |
| 2004 年 8 月输出 | 193 TB |
| 索引系统重写 | 20TB 原始文档，5–10 个 MR 作业，单阶段 3,800 行 → 700 行 |

---

## 十一、参考文献

1. Jeffrey Dean, Sanjay Ghemawat. **MapReduce: Simplified Data Processing on Large Clusters**. OSDI 2004. [PDF](https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf)
2. Sanjay Ghemawat, Howard Gobioff, Shun-Tak Leung. **The Google File System**. SOSP 2003.
3. Jeffrey Dean, Sanjay Ghemawat. **MapReduce: Simplified Data Processing on Large Clusters**. Communications of the ACM, 2008（期刊版）.
4. Michael Stonebraker et al. **MapReduce: A Major Step Backwards**. 2008.
5. Matei Zaharia et al. **Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing**. NSDI 2012.
6. Tyler Akidau et al. **The Dataflow Model**. VLDB 2015.
7. Apache Hadoop **MapReduce** 文档。

---

## 最后：MapReduce 留下了什么

如果只看“map + reduce 两个函数”，MapReduce 似乎很简单；如果只看“2004 年 1TB 排序 891 秒”，它又似乎只是旧时代的性能数字。

但把论文完整读一遍，会发现它真正留下的是一套**思考分布式计算的语法**：

- 用 **restricted programming model** 换取自动并行化和容错；
- 用 **re-execution** 代替昂贵的 checkpoint，前提是函数纯、输出幂等；
- 用 **locality** 把网络从瓶颈变成次要矛盾；
- 用 **combiner** 在 shuffle 前先做局部聚合；
- 用 **backup task** 对抗尾延迟；
- 用 **partition** 把“数据去哪”变成用户可控制的旋钮。

这些词，今天一个都没过时。Spark 的 shuffle、Flink 的 keyBy、Trino 的 exchange、ClickHouse 的分布式聚合，仍然在回答 MapReduce 在 2004 年提出的同一批问题。

**MapReduce 的历史地位，不在于它今天还跑不跑，而在于它把分布式系统的复杂性收进了一个库。** 后来的系统在此基础上加了 SQL、加了内存、加了流处理，但它们都站在同一个起点上：**让写单机程序的人，也能用上一千台机器。**
