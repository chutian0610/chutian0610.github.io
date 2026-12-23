# 弹性分布式数据集（RDD）：面向内存集群计算的容错抽象（全文翻译）


如果一个集群上跑着 100 个作业，每个作业都把中间结果写回 HDFS 再读出来，你会先怀疑哪个环节？——磁盘 IO？网络？序列化？

2012 年的答案可能和今天不一样。那年 Spark 的作者们在论文里指出，瓶颈不在算力，而在于**数据没法留在内存里反复用**：中间结果必须落盘，每一轮迭代都要付一遍"写出去 + 读回来 + 反序列化"的钱。他们提的解法叫 **RDD（Resilient Distributed Datasets，弹性分布式数据集）**，核心只有一句话——**别存数据，存"这份数据是怎么算出来的"，数据丢了就重算**。

本文是这篇论文的全文翻译（*Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing*，NSDI 2012，**最佳论文奖**）。它值得完整读一遍，因为今天几乎所有基于内存的分布式计算框架——Spark、Flink 的批处理层、Ray 的对象存储——都在用它的某种变体。论文里那些具体的技术（Stage 划分、宽窄依赖、LRU 淘汰）今天会以你更熟悉的名字出现，但**为什么这样设计**的论证只在这篇原始论文里给全了。

| 层次 | 回答的问题 | 核心标识 | 本文对应章节 |
|---|---|---|---|
| **动机** | 为什么数据复用这么难？ | 中间结果落盘、IO、反序列化 | 第一章 |
| **抽象** | RDD 到底是个什么东西？ | 只读、分区、血统图 | 第二章 |
| **接口** | 用户怎么用？ | Transformation / Action、`persist` | 第二、三章 |
| **对比** | 比共享内存强在哪？ | 粗粒度变换 vs 细粒度更新 | 2.3 节 |
| **表示** | 血统怎么记？ | 窄依赖 / 宽依赖 | 第四章 |
| **实现** | 调度、内存、解释器怎么做？ | Stage、LRU、类分发 | 第五章 |
| **实验** | 到底快多少？ | 25.3×、7.4×、5–7 秒 | 第六章 |
| **外延** | 还能表达什么？ | Pregel、HaLoop、调试 | 第七章 |

## 一、引言

这一章交代论文要解决的问题：现有集群框架已经能简化并行计算，却**没法高效地复用中间结果**，而复用恰恰是迭代式算法和交互式挖掘的核心需求。

MapReduce [10] 和 Dryad [19] 这类集群计算框架已经被广泛用于大规模数据分析。它们让用户用一组高层算子编写并行计算，而不必操心工作分发和容错。

**但现有框架缺少利用分布式内存的抽象**。这让它们对一类新兴应用效率很低：那些需要在多次计算之间复用中间结果的应用。数据复用在很多迭代式机器学习和图算法里很常见——PageRank、K-means 聚类、逻辑回归都是如此。另一个同样有说服力的用例是**交互式数据挖掘**：用户对同一份数据子集反复跑临时查询。

不幸的是，在大多数现有框架里，在计算之间复用数据（比如两个 MapReduce 作业之间）的唯一办法是把它写进外部稳定存储系统，比如分布式文件系统。这会带来巨大的开销：**数据复制、磁盘 IO、序列化**。

> 这就是全文的起点：复用数据要付三笔钱——**复制、IO、序列化**。RDD 想把这三笔都省掉。

研究者们已经为需要数据复用的应用开发了专门的框架。比如 Pregel [22] 是面向迭代式图计算的系统，把中间数据留在内存里；HaLoop [7] 提供迭代式 MapReduce 接口。但这些框架只支持特定的计算模式（比如循环执行一系列 MapReduce 步骤），并且**隐式地**为这些模式做数据共享。它们没有为更通用的复用提供抽象——比如让用户把几个数据集都加载进内存，然后跨它们跑临时查询。

本文提出一个新的抽象：**弹性分布式数据集（RDD）**。RDD 是容错的、并行的数据结构，它让用户可以显式地把中间结果持久化在内存里、控制它们的分区以优化数据布局，并用一组丰富的算子来操作它们。

设计 RDD 的主要挑战是：**定义一个能高效提供容错的编程接口**。现有的集群内存存储抽象——分布式共享内存 [24]、键值存储 [25]、数据库、Piccolo [27]——都基于对可变状态的细粒度更新（比如表里的某个单元格）。用这种接口，提供容错的办法只有两个：**要么跨机器复制数据，要么跨机器记录更新日志**。这两种做法对数据密集型负载都很昂贵，因为它们需要在集群网络上复制大量数据（而网络带宽远低于 RAM），并且带来可观的存储开销。

与这些系统相反，RDD 提供的接口基于**粗粒度变换**（比如 map、filter、join），即把同一个操作应用到许多数据项上。这让它们能高效地提供容错：**记录的是构建一个数据集所用的变换（它的血统），而不是数据本身。**

> **一句话总结**：RDD 的容错不是靠"多存一份"，而是靠"记住怎么算出来的"。

如果 RDD 的某个分区丢失了，RDD 有足够的信息知道它是从别的 RDD 如何派生出来的，于是**只重算那个分区**，通常很快，而且不需要昂贵的复制。

> 虽然基于粗粒度变换的接口乍看起来受限，但 RDD 对很多并行应用是个好选择，因为这些应用天然地把同一个操作应用到多个数据项上。事实上，作者展示了 RDD 能高效表达许多迄今被当成独立系统提出的集群编程模型，包括 MapReduce、DryadLINQ、SQL、Pregel 和 HaLoop，以及这些系统无法覆盖的新应用，比如交互式数据挖掘。**RDD 能容纳那些原本只能靠"引入新框架"才能满足的计算需求，这是我们认为 RDD 抽象力量最可信的证据。**

作者在 Spark 中实现了 RDD，Spark 已在 UC Berkeley 和数家公司用于研究和生产应用。Spark 提供语言集成编程接口，类似 DryadLINQ [31]，使用 Scala [2] 编程语言。此外 Spark 可以在 Scala 解释器里交互式地查询大数据集。作者认为，Spark 是第一个允许通用编程语言以交互速度对集群上的内存数据做数据挖掘的系统。

评估结果：Spark 在迭代式应用上比 Hadoop 快最多 **20×**，把一个真实的数据分析报告加速 **40×**，并且能以 **5–7 秒**的延迟交互式扫描 1 TB 数据集。更根本地说，为了说明 RDD 的通用性，作者在 Spark 之上实现了 Pregel 和 HaLoop 编程模型（含它们采用的放置优化），每个只要约 **200 行代码**。

论文接下来的结构：第 2 节概述 RDD，第 3 节讲 Spark；第 4 节讨论 RDD 的内部表示，第 5 节讲实现，第 6 节给实验结果；第 7 节讨论 RDD 如何覆盖多个已有集群编程模型，第 8 节综述相关工作，最后是结论。

## 二、弹性分布式数据集（RDD）

本章讲清 RDD 是什么、Spark 怎么用它、RDD 相比更细粒度的共享内存抽象强在哪，以及它不适用的场景。

### 2.1 RDD 抽象

形式化地说，**RDD 是一个只读的、分区的记录集合**。RDD 只能通过确定性操作创建，操作的对象要么是**稳定存储中的数据**，要么是**其它 RDD**。我们把这些操作称为**变换（transformations）**，以区别于对 RDD 的其它操作。变换的例子包括 map、filter 和 join。

> **关键约束**：RDD 只能通过"确定性变换"从稳定存储或其它 RDD 创建。这个约束同时买来了两样东西——**可重算**（容错的基础）和**血统可追溯**（调试的基础）。

单个 RDD 虽然不可变，但**可以用多个 RDD 来表示同一份数据的多个版本**，从而实现可变状态。作者之所以让 RDD 不可变，是为了简化血统图的描述；换成"带版本的数据集"、在血统图里追踪版本，是等价的。

RDD 不需要时刻都被物化（materialize）。相反，一个 RDD 有足够的信息知道它是从其它数据集（它的**血统**）如何派生出来的，因此可以从稳定存储中的数据计算出它的各个分区。这是一个非常有力的性质：**本质上，一个程序不可能引用一个它在故障之后无法重建的 RDD。**

最后，用户还能控制 RDD 的另外两个方面：**持久化**和**分区**。

- **持久化**：用户可以指明哪些 RDD 将来会被复用，并为其选择存储策略（比如内存存储）。
- **分区**：用户可以要求某个 RDD 的元素基于记录中的某个键跨机器分区。这对放置优化很有用，比如**确保两个即将被 join 在一起的数据集以相同方式做哈希分区**。

### 2.2 Spark 编程接口

Spark 通过语言集成 API 暴露 RDD，类似于 DryadLINQ [31] 和 FlumeJava [8]，每个数据集表示为一个对象，变换通过对象上的方法调用。

程序员先通过对稳定存储中的数据做变换（比如 map 和 filter）定义一个或多个 RDD。然后可以在**动作（actions**）中使用这些 RDD——动作是返回某个值给应用、或把数据导出到存储系统的操作。动作的例子包括：

| 动作 | 语义 |
|---|---|
| `count()` | 返回数据集中的元素个数 |
| `collect()` | 返回元素本身 |
| `save(path)` | 把数据集输出到存储系统（例如 HDFS） |

和 DryadLINQ 一样，Spark **惰性计算** RDD——第一次在动作中使用时才计算，这样可以流水线化（pipeline）各个变换。

此外程序员可以调用 `persist` 方法，指明哪些 RDD 希望在后续操作中复用。Spark 默认把持久化的 RDD 放在内存里，但内存不够时也可以溢出（spill）到磁盘。用户还可以通过 `persist` 的标志位请求其它持久化策略，比如只存在磁盘上或跨机器复制。最后，用户可以为每个 RDD 设置**持久化优先级**，指定哪些内存数据应该先被挤出到磁盘。

#### 2.2.1 示例：控制台日志挖掘

假设一个 Web 服务出现了错误，运维人员想在 HDFS 里搜索 TB 级别的日志来找原因。用 Spark，运维可以把**仅仅包含错误消息的日志**加载进一组节点的 RAM，然后交互式地查询它们。

先输入以下 Scala 代码：

```scala
// 定义一个由 HDFS 文件支撑的 RDD（文本行集合）
val lines = spark.textFile("hdfs://...")
// 从中派生出一个过滤后的 RDD
val errors = lines.filter(_.startsWith("ERROR"))
// 请求把 errors 持久化到内存，以便在多个查询间共享
errors.persist()
```

第 1 行定义了一个由 HDFS 文件支撑的 RDD（一行行文本的集合），第 2 行从中派生出一个过滤后的 RDD，第 3 行则要求 errors 被持久化到内存里，从而可以在多个查询之间共享。注意 `filter` 的参数是 Scala 的**闭包**语法。

**此时集群上还没有执行任何工作**。不过用户现在可以在动作里使用这个 RDD，比如统计消息条数：

```scala
errors.count()
```

用户也可以对 RDD 做进一步的变换并使用结果：

```scala
// 统计提到 MySQL 的错误数量
errors.filter(_.contains("MySQL")).count()

// 以数组形式返回提到 HDFS 的错误的时间字段
// （假设时间是以制表符分隔的第 3 个字段）
errors.filter(_.contains("HDFS"))
      .map(_.split('\t')(3))
      .collect()
```

第一个涉及 errors 的动作执行之后，Spark 会把 errors 的各个分区存进内存，**大大加速后续对它的计算**。注意基 RDD `lines` 并**没有**被加载进 RAM。这是可取的，因为错误消息可能只占全部数据的一小部分（小到足以放进内存）。

最后我们用这个例子说明模型如何实现容错。上面第三个查询的血统图长这样：

```mermaid
flowchart TB
    L["lines<br/>HDFS 文件"] -->|"filter(_.startsWith('ERROR'))"| E["errors"]
    E -->|"filter(_.contains('HDFS'))"| HE["HDFS errors"]
    HE -->|"map(_.split('\t')(3))"| TF["time fields"]
```

方框代表 RDD，箭头代表变换。在这个查询里，我们从 `errors`（`lines` 过滤的结果）出发，做了进一步 filter 和 map，然后运行 collect。Spark 调度器会**流水线化**后两个变换，把一组任务发到持有 errors 已缓存分区的节点上。此外，**如果 errors 的某个分区丢失了，Spark 只对 lines 的对应分区重新做一次 filter，就能重建它**。

### 2.3 RDD 模型的优势

为了理解 RDD 作为分布式内存抽象的好处，我们把它与**分布式共享内存（DSM**）做对比。

| 方面 | RDD | 分布式共享内存 |
|---|---|---|
| 读 | 粗粒度或细粒度 | 细粒度 |
| 写 | 粗粒度 | 细粒度 |
| 一致性 | 天然满足（不可变） | 取决于应用/运行时 |
| 容错恢复 | 细粒度、低开销，用血统 + 程序回滚 | 需要检查点 |
| 拖尾任务缓解 | 可以，用备份任务 | 困难 |
| 任务放置 | 基于数据局部性自动完成 | 取决于应用（运行时追求透明） |
| 内存不足时 | 退化成现有数据流系统的行为 | 性能很差（换页？） |

在 DSM 系统里，应用读写全局地址空间中的任意位置。在这个定义下，我们不仅包括传统的共享内存系统 [24]，也包括其它对共享状态做细粒度写入的系统——包括提供共享 DHT 的 Piccolo [27] 和分布式数据库。

DSM 是一个非常通用的抽象，但这种通用性让它**在商用集群上难以高效且容错地实现**。

RDD 与 DSM 的主要区别在于：RDD **只能通过粗粒度变换"创建"（写入）**，而 DSM **允许读写每一个内存位置**。这限制了 RDD 只能用于批量写入的应用，但换来了更高效的容错。具体来说：

- **RDD 不需要付出检查点的开销**，因为它可以用血统恢复；
- **故障时只需重算丢失的分区**，而且这些分区可以在不同节点上并行重算，**不必回滚整个程序**。

RDD 的第二个好处是**不可变性让系统可以缓解慢节点（拖尾任务，straggler）**：像 MapReduce [10] 那样为慢任务运行备份副本。用 DSM 实现备份任务会很困难，因为一个任务的两份副本会访问相同的内存位置并互相干扰更新。

RDD 还提供另外两个好处：

- **批量操作时**，运行时可以**基于数据局部性调度任务**，从而优化性能；
- **内存不足时 RDD 会优雅降级**——只要它们只被用于扫描型（scan-based）操作。放不进 RAM 的分区可以存到磁盘，提供与当前数据并行系统相近的性能。

### 2.4 RDD 不适用的场景

如引言所述，RDD 最适合**对数据集中所有元素施加同一操作的批量应用**。在这些场景里，RDD 可以高效地把每个变换记成血统图里的一步，并在不记录大量数据的前提下恢复丢失的分区。

RDD **不太适合**那些对共享状态做异步细粒度更新的应用，比如 Web 应用的存储系统、增量式网络爬虫。对这些应用来说，用做传统更新日志和数据检查点的系统更高效，比如数据库、RAMCloud [25]、Percolator [26] 和 Piccolo [27]。

> 作者的目标很明确：**为批量分析提供高效的编程模型**，把这些异步应用留给专门的系统。

## 三、Spark 编程接口

本章讲用户实际怎么写代码：Spark 的编程模型、全部算子，以及两个典型应用。

Spark 通过语言集成的 API 暴露 RDD 抽象，类似于 DryadLINQ [31]，使用 Scala [2]——一门跑在 JVM 上的静态类型函数式编程语言。作者选择 Scala 是因为它兼具**简洁**（便于交互式使用）和**高效**（得益于静态类型）。不过 **RDD 抽象本身并不要求函数式语言**。

要使用 Spark，开发者要写一个**驱动程序（driver program）**，它连接到一组 worker 节点：

```mermaid
flowchart TB
    D["Driver<br/>定义 RDD、追踪血统、发起 Action"]
    subgraph wk["Worker 进程（常驻）"]
        W1["Worker 1<br/>RAM 中缓存 RDD 分区"]
        W2["Worker 2<br/>RAM 中缓存 RDD 分区"]
    end
    FS["HDFS<br/>分布式文件系统"]
    D -->|"下发 Task"| W1
    D -->|"下发 Task"| W2
    W1 -->|"读取数据块"| FS
    W2 -->|"读取数据块"| FS
    W1 -->|"返回结果"| D
    W2 -->|"返回结果"| D
```

driver 定义一个或多个 RDD 并对它们调用动作。driver 上的 Spark 代码同时**追踪 RDD 的血统**。worker 是**长驻进程**，可以在多次操作之间把 RDD 分区存放在 RAM 里。

在 2.2.1 节的日志挖掘例子里，用户给 RDD 算子提供的参数——比如 `map` 这样的变换——是通过传递**闭包**（函数字面量）实现的。Scala 把每个闭包表示为一个 Java 对象，这些对象可以被序列化并加载到另一个节点上，从而把闭包跨网络传递。Scala 还会把闭包里绑定的变量保存为这个 Java 对象的字段。例如可以这样写：

```scala
var x = 5
rdd.map(_ + x)   // 给 RDD 的每个元素加 5
```

RDD 本身是按元素类型参数化的静态类型对象。比如 `RDD[Int]` 是整数的 RDD。不过作者的大部分示例都省略类型，因为 Scala 支持类型推断。

虽然用 Scala 暴露 RDD 在概念上很简单，作者还是得绕开 Scala 闭包对象使用反射 [33] 带来的问题。也需要额外工作才能让 Spark 在 Scala 解释器里可用（见 5.2 节）。不过他们**不需要修改 Scala 编译器**。

### 3.1 Spark 中的 RDD 操作

下表列出 Spark 里主要的 RDD 变换和动作。变换是**惰性**操作，定义一个新 RDD；动作则**启动计算**，把值返回给程序或把数据写到外部存储。注意有些操作（比如 `join`）只在键值对 RDD 上可用。另外函数命名与 Scala 和其它函数式语言里的其它 API 保持一致：`map` 是一对一映射，`flatMap` 把每个输入值映射到一个或多个输出（类似 MapReduce 里的 map）。

| 操作 | 签名 |
|---|---|
| `map` | `(f : T ⇒ U) : RDD[T] ⇒ RDD[U]` |
| `filter` | `(f : T ⇒ Bool) : RDD[T] ⇒ RDD[T]` |
| `flatMap` | `(f : T ⇒ Seq[U]) : RDD[T] ⇒ RDD[U]` |
| `sample` | `(fraction : Float) : RDD[T] ⇒ RDD[T]`（确定性采样） |
| `groupByKey` | `() : RDD[(K, V)] ⇒ RDD[(K, Seq[V])]` |
| `reduceByKey` | `(f : (V, V) ⇒ V) : RDD[(K, V)] ⇒ RDD[(K, V)]` |
| `union` | `() : (RDD[T], RDD[T]) ⇒ RDD[T]` |
| `join` | `() : (RDD[(K, V)], RDD[(K, W)]) ⇒ RDD[(K, (V, W))]` |
| `cogroup` | `() : (RDD[(K, V)], RDD[(K, W)]) ⇒ RDD[(K, (Seq[V], Seq[W]))]` |
| `crossProduct` | `() : (RDD[T], RDD[U]) ⇒ RDD[(T, U)]` |
| `mapValues` | `(f : V ⇒ W) : RDD[(K, V)] ⇒ RDD[(K, W)]`（保持分区） |
| `sort` | `(c : Comparator[K]) : RDD[(K, V)] ⇒ RDD[(K, V)]` |
| `partitionBy` | `(p : Partitioner[K]) : RDD[(K, V)] ⇒ RDD[(K, V)]` |
| `count` | `() : RDD[T] ⇒ Long` |
| `collect` | `() : RDD[T] ⇒ Seq[T]` |
| `reduce` | `(f : (T, T) ⇒ T) : RDD[T] ⇒ T` |
| `lookup` | `(k : K) : RDD[(K, V)] ⇒ Seq[V]`（在哈希/范围分区 RDD 上） |
| `save` | `(path : String) : 把 RDD 输出到存储系统，例如 HDFS` |

其中 `Seq[T]` 表示元素类型为 T 的序列。

除了这些算子，用户还可以要求一个 RDD 持久化。此外，用户可以拿到一个 RDD 的**分区顺序**（用一个 `Partitioner` 类表示），并据此对另一个数据集分区。`groupByKey`、`reduceByKey` 和 `sort` 这类操作会自动产生哈希分区或范围分区的 RDD。

### 3.2 示例应用

除了 2.2.1 节的数据挖掘例子，作者补充了两个迭代式应用：**逻辑回归**和 **PageRank**。后者同时展示了控制 RDD 分区如何改进性能。

#### 3.2.1 逻辑回归

很多机器学习算法天然是迭代式的，因为它们要运行迭代优化过程（比如梯度下降）来最大化某个函数。因此它们把数据留在内存里可以跑得快得多。

下面的程序实现了逻辑回归 [14]——一个常见的分类算法，它搜索一个能最好地分开两类点（比如垃圾邮件和非垃圾邮件）的超平面。算法用梯度下降：把 $w$ 初始化为随机值，每一轮迭代都对数据求 $w$ 的某个函数之和，从而把 $w$ 往更优的方向移动。

```scala
val points = spark.textFile(...)
                  .map(parsePoint).persist()

var w = // 随机初始向量
for (i <- 1 to ITERATIONS) {
  val gradient = points.map{ p =>
    p.x * (1/(1+exp(-p.y*(w dot p.x)))-1)*p.y
  }.reduce((a,b) => a+b)
  w -= gradient
}
```

我们先定义一个持久化的 RDD 叫 `points`，它是一个文本文件经 `map` 变换（把每行解析成 `Point` 对象）的结果。然后反复在 `points` 上运行 `map` 和 `reduce`，通过把当前 $w$ 的某个函数求和来算出每一步的梯度。**在多轮迭代之间把 points 保持在内存里，可以带来 20× 的加速**（见 6.1 节）。

#### 3.2.2 PageRank

PageRank [6] 里出现了一种更复杂的数据共享模式。算法迭代地为每个文档更新排名，把链接到它的文档的贡献加起来。每一轮迭代里，每个文档向它的邻居发送一份贡献（贡献量是 $r/n$，其中 $r$ 是它的排名、$n$ 是它的邻居数），然后把它的排名更新为：

$$
\text{rank}_i = \frac{\alpha}{N} + (1 - \alpha) \sum_{j \to i} \frac{r_j}{n_j}
$$

其中求和是对所有发给 $i$ 的贡献进行的，$N$ 是文档总数。

在 Spark 里可以这样写 PageRank：

```scala
// 把图加载成 (URL, 出链) 对的 RDD
val links = spark.textFile(...).map(...).persist()
var ranks = // (URL, rank) 对的 RDD
for (i <- 1 to ITERATIONS) {
  // 构造一个 (目标 URL, float) 对的 RDD，
  // 值为每个页面发出的贡献
  val contribs = links.join(ranks).flatMap {
    (url, (links, rank)) =>
      links.map(dest => (dest, rank/links.size))
  }
  // 按 URL 累加贡献，得到新的排名
  ranks = contribs.reduceByKey((x,y) => x+y)
                 .mapValues(sum => a/N + (1-a)*sum)
}
```

这段程序对应的 RDD 血统图长这样：

```mermaid
flowchart TB
    IN["input file"] -->|"map"| L["links"]
    R0["ranks0"] -->|"join"| C0["contribs0"]
    L -->|"join"| C0
    C0 -->|"reduce + map"| R1["ranks1"]
    R1 -->|"join"| C1["contribs1"]
    L -->|"join"| C1
    C1 -->|"reduce + map"| R2["ranks2"]
    R2 -->|"join"| C2["contribs2"]
    L -->|"join"| C2
    C2 -->|"reduce + map"| R3["ranks3"]
```

每一轮迭代都会基于上一轮的 `contribs` 和 `ranks`、以及静态的 `links` 数据集创建一个新的 `ranks` 数据集。

这个图有一个有意思的特性：**它会随着迭代次数增长而变长**。因此在迭代次数很多的作业里，可能有必要可靠地复制某些 `ranks` 版本，以缩短故障恢复时间 [20]。用户可以调用带 `RELIABLE` 标志的 `persist` 来做到这一点。

> 注意 `links` 数据集**不需要**被复制——它的分区可以通过在输入文件的块上重跑一次 map 高效地重建出来。这个数据集通常比 ranks 大得多，因为每个文档有很多链接、却只有一个排名数字。**用血统恢复它，比那些检查点整个程序内存状态的系统更省时间。**

最后，我们可以通过控制 RDD 的分区来优化 PageRank 的通信。如果我们为 `links` 指定一种分区方式（比如按 URL 对链接列表做跨节点哈希分区），就可以用同样的方式给 ranks 分区，从而确保 `links` 与 `ranks` 之间的 join **完全不需要通信**——因为每个 URL 的排名和它的链接列表都在同一台机器上。

我们也可以写一个自定义的 `Partitioner` 类，把互相链接的页面分到一组（比如按域名给 URL 分区）。这两种优化都可以在定义 `links` 时调用 `partitionBy` 表达出来：

```scala
links = spark.textFile(...).map(...)
             .partitionBy(myPartFunc).persist()
```

在这次初始调用之后，`links` 与 `ranks` 之间的 join 会自动把每个 URL 的贡献聚合到它链接列表所在的那台机器上，在那里计算它的新排名，再和它的链接 join 起来。**这种跨迭代保持一致的分区方式，正是 Pregel 这类专门框架的主要优化之一**——而 RDD 让用户可以直接把这个目标表达出来。

## 四、RDD 的表示

这一章讲 RDD 在系统内部**长什么样**：一个公共接口暴露五样东西，加上把依赖分成窄与宽两类的那个关键决定——Spark 的 Stage 划分、流水线执行和故障恢复策略，全都是这一章的推论。

提供 RDD 抽象的一个挑战是：**为它选择一种表示方式**，使其能够在一大类变换上追踪血统。理想情况下，实现 RDD 的系统应该提供尽可能丰富的变换算子（比如表 2 里的那些），并让用户任意组合它们。

作者提出一种**简单的基于图的表示**，它让上述目标都变得容易。他们在 Spark 里用这种表示支持了大量变换，**而没有为每一种变换往调度器里加特殊逻辑**，这大大简化了系统设计。

简而言之，作者提议让每个 RDD 通过一个公共接口暴露五部分信息：

| 接口方法 | 含义 |
|---|---|
| `partitions()` | 返回一个 Partition 对象列表 |
| `preferredLocations(p)` | 返回能更快访问到分区 p 的节点列表（数据局部性） |
| `dependencies()` | 返回依赖列表 |
| `iterator(p, parentIters)` | 给定父分区的迭代器，计算分区 p 的元素 |
| `partitioner()` | 返回元数据，说明该 RDD 是哈希分区还是范围分区 |

例如，一个表示 HDFS 文件的 RDD，每个文件块对应一个分区（块的偏移量存在每个 Partition 对象里），`preferredLocations` 给出块所在的节点，`iterator` 则读取这个块。

**依赖分类是设计接口时最有趣的问题**。作者发现把依赖分成两类既足够又有用：

- **窄依赖（narrow dependencies）**：父 RDD 的每个分区最多被子 RDD 的一个分区使用；
- **宽依赖（wide dependencies）**：多个子分区可能依赖同一个父分区。

例如 `map` 产生窄依赖，`join` 产生宽依赖（除非两个父 RDD 是哈希分区的）。

```mermaid
flowchart TB
    P["父 RDD"] -->|"map / filter<br/>一对一"| C1["子 RDD<br/>窄依赖：可流水线执行<br/>故障只重算丢失的父分区"]
    P -->|"groupByKey / join<br/>多对一"| C2["子 RDD<br/>宽依赖：需要 shuffle<br/>故障可能触发祖先链重算"]
```

这个区分有两个用处：

**第一，窄依赖允许在一个集群节点上流水线执行**，该节点可以计算所有的父分区。例如可以逐元素地先 apply 一个 map 再 apply 一个 filter。相反，宽依赖需要所有父分区的数据都可用，并且要用类 MapReduce 的操作在节点之间做 shuffle。

**第二，节点故障后的恢复在窄依赖下更高效**，因为只有丢失的父分区需要重算，而且它们可以在不同节点上并行重算。相反，在含宽依赖的血统图里，**一个节点故障可能导致所有祖先 RDD 的某些分区丢失，需要完全重新执行**。

这个 RDD 的公共接口让作者得以**用不到 20 行代码实现 Spark 中的大多数变换**。实际上连新的 Spark 用户都实现了新的变换（比如采样和各种 join），而完全不需要了解调度器的细节。下面是几个 RDD 实现的草图：

- **HDFS 文件**：输入 RDD 是 HDFS 里的文件。对这类 RDD，`partitions` 每个文件块返回一个分区，`preferredLocations` 给出块所在节点，`iterator` 读取块。
- **map**：对任意 RDD 调用 `map` 返回一个 `MappedRDD` 对象。它有和父 RDD 相同的分区与 `preferredLocations`，但在 `iterator` 方法里把传入的函数应用到父记录上。
- **union**：对两个 RDD 调用 `union` 返回一个 RDD，其分区是两者分区之并。每个子分区通过对对应父分区的**窄依赖**计算出来。（注：作者的 `union` **不会**去掉重复值。）
- **sample**：采样类似映射，区别是 RDD 为每个分区存一个随机数生成器种子，从而确定性地采样父记录。
- **join**：join 两个 RDD 可能产生两个窄依赖（如果两者用相同的分区器做哈希/范围分区）、两个宽依赖，或者混合情况（如果一个父有分区器而另一个没有）。无论哪种情况，输出 RDD 都带一个分区器（要么继承自父，要么是默认的哈希分区器）。

## 五、实现

这一章讲 Spark 怎么把前面的抽象真正跑起来：调度器怎么切 Stage、解释器怎么支持交互式查询、内存不够时怎么淘汰、什么时候该做检查点。这四块是论文里工程细节最密的部分。

Spark 用大约 **14,000 行 Scala** 实现。系统跑在 **Mesos** [17] 集群管理器上，因而可以与 Hadoop、MPI 等应用共享资源。每个 Spark 程序作为一个独立的 Mesos 应用运行，有自己的 driver（master）和 worker，这些应用之间的资源共享由 Mesos 处理。

Spark 可以用 Hadoop 现有的 input plugin API 从任何 Hadoop 输入源读取数据（例如 HDFS 或 HBase），并运行在**未经修改的 Scala** 上。

下面梳理几个技术上最有意思的部分：**作业调度**（5.1）、**让交互式使用成为可能的 Spark 解释器**（5.2）、**内存管理**（5.3），以及**对检查点的支持**（5.4）。

### 5.1 作业调度

Spark 的调度器建立在第 4 节的 RDD 表示之上。

整体上，Spark 的调度器与 Dryad 的 [19] 类似，但它额外考虑了**持久化 RDD 的哪些分区在内存里、哪些在磁盘上**。在用户的 RDD 可用之前，持久化的 RDD 会被算出来并放进内存。

当用户在一个 RDD 上运行动作（比如 `count` 或 `save`）时，调度器检查该 RDD 的血统图，构建一个待执行的 **Stage 的 DAG**：

```mermaid
flowchart TB
    subgraph S1["Stage 1"]
        direction TB
        A["A: groupBy"] --> B["B"]
    end
    subgraph S2["Stage 2"]
        direction TB
        C["C: map"] --> D["D"] --> E["E: union"]
    end
    subgraph S3["Stage 3"]
        direction TB
        F["F: join"] --> G["G"]
    end
    B -->|"shuffle"| C
    E -->|"shuffle"| F
```

每个 Stage 包含**尽可能多的流水线变换**（以窄依赖相连）。Stage 的边界是**宽依赖所需的 shuffle 操作**，或者是**任何能短路父 RDD 计算的已计算分区**。随后调度器启动任务，从每个 Stage 计算缺失的分区，直到目标 RDD 被算出来。

Spark 调度器用**延迟调度**（delay scheduling）[32] 基于数据局部性把任务分配到机器上：如果一个任务要处理的分区已经在某个节点的内存里，就把它派到那个节点；否则，如果任务处理的分区所属 RDD 提供了 `preferredLocations`（比如一个 HDFS 文件），就派到那些节点去。

对于宽依赖（即 shuffle 依赖），Spark 目前把中间记录**物化在持有父分区的节点上**，以简化容错——这很像 MapReduce 物化 map 输出。

如果一个任务失败，只要它的 stage 的父分区仍然可用，Spark 就在另一个节点上重跑它。如果某些 stage 已经变得不可用（比如 shuffle 的"map 侧"输出丢失了），Spark 就重新提交任务、并行计算缺失的分区。作者当时**还不容忍调度器失败**，不过复制 RDD 的血统图就能直接解决。

最后，虽然目前 Spark 里所有计算都由驱动程序中调用的动作触发，作者也在实验让集群上的任务（比如 map）调用 `lookup` 操作，从而按键对哈希分区的 RDD 元素做随机访问。这种情况下，任务需要告诉调度器：如果所需分区缺失，就把它算出来。

### 5.2 解释器集成

Scala 内置了一个类似 Ruby 和 Python 的交互式 shell。鉴于内存数据带来的低延迟，作者希望用户能从解释器里交互式地运行 Spark 来查询大数据集。

Scala 解释器通常的工作方式是：为用户输入的每一行编译一个类，把它加载进 JVM，然后调用其中的一个函数。这个类包含一个**单例对象**，保存该行上的变量或函数，并在 `initialize` 方法里运行该行的代码。例如用户输入 `var x = 5` 然后 `println(x)`，解释器会定义一个名为 `Line1` 的类包含 `x`，并让第二行编译成 `println(Line1.getInstance().x)`。

作者在 Spark 里对解释器做了两处修改：

1. **类分发（class shipping）**：为了让 worker 节点能取到每一行创建的类的字节码，作者让解释器**通过 HTTP 提供这些类**。
2. **修改代码生成（modified code generation）**：通常，每一行代码创建的单例对象是通过对应类的静态方法访问的。这意味着当我们序列化一个引用了前面某行变量的闭包（比如上例中的 `Line1.x`）时，Java **不会**顺着对象图去传递那个包裹着 `x` 的 `Line1` 实例——于是 worker 节点根本收不到 `x`。作者修改了代码生成逻辑，让它**直接引用每一行对象的实例**。

改动之后，解释器把用户输入的几行翻译成 Java 对象的结果长这样：

| 用户输入 | 编译产物 |
|---|---|
| `var query = "hello"` | `Line1` 单例，字段 `query` 指向 `String("hello")` |
| `rdd.filter(_.contains(query)).count()` | `Line2` 单例，字段 `line1` 指向 `Line1`；`Closure1` 持有 `line1` 引用，其 `eval(s)` 实现为 `s.contains(line1.query)` |

作者发现 Spark 解释器在**处理研究中的大规模 trace**、以及**探索存储在 HDFS 里的数据集**时很有用。他们还计划用它交互式地运行高层查询语言，比如 SQL。

### 5.3 内存管理

Spark 为持久化 RDD 提供三种存储选项：

| 选项 | 说明 | 取舍 |
|---|---|---|
| 内存（反序列化的 Java 对象） | JVM 可以原生地访问每个 RDD 元素 | 性能最快 |
| 内存（序列化数据） | 更省内存的表示 | 性能更低，代价可达 2×（取决于每字节数据的计算量） |
| 磁盘 | RDD 太大放不进 RAM，但每次重算又太贵 | 最慢，但可持久保存 |

为了管理有限的内存，Spark 在**RDD 粒度**上使用 **LRU 淘汰策略**。当一个新 RDD 分区被算出来但没有足够空间存放时，就从**最近最少访问的 RDD** 里淘汰一个分区——除非那个 RDD 和正在写入新分区的 RDD 是同一个。那种情况下 Spark 会**保留旧分区**，以防止同一 RDD 的分区在内存里反复进出。这一点很重要，因为大多数操作都会在整个 RDD 上运行任务，已经在内存里的分区很可能后面还要用。作者发现这个默认策略在迄今的所有应用里都表现良好，同时还给用户提供"持久化优先级"以获得更多控制权。

最后，目前集群上每个 Spark 实例都有自己独立的内存空间。未来的工作会研究通过一个统一的内存管理器，让不同 Spark 实例之间共享 RDD。

### 5.4 对检查点的支持

虽然血统总可以用来在故障后恢复 RDD，但对血统链很长的 RDD 来说，这种恢复可能很耗时。因此把一些 RDD **检查点到稳定存储**是有帮助的。

一般来说，检查点对**含宽依赖的长血统图**的 RDD 特别有用，比如 3.2.2 节 PageRank 例子里的 rank 数据集。在这些情况下，集群里一个节点故障可能导致**每个父 RDD 的一部分数据丢失**，需要完全重算 [20]。

相反，对于**窄依赖且依赖稳定存储**的 RDD——比如逻辑回归例子的 `points`、PageRank 的链接列表——检查点可能**永远不划算**。这类 RDD 丢失的分区可以在其它节点上并行重算，代价只是复制整个 RDD 的一小部分。

Spark 目前提供检查点的 API（`persist` 的 `REPLICATE` 标志），但把"检查哪些数据"的决定权留给用户。不过作者也在研究如何做**自动检查点**：因为调度器既知道每个数据集的大小、也知道首次计算它花了多少时间，它应该能挑出一个最优的检查点集合，把系统恢复时间降到最小 [30]。

最后要注意，RDD 的**只读**性质让它们比通用共享内存**更容易检查点**：因为一致性不是问题，RDD 可以在后台写出，既不需要暂停程序，也不需要分布式快照机制。

## 六、评估

这一章是论文的实验部分，回答三个问题：**到底快多少**（迭代式应用、PageRank）、**故障时恢复代价多大**（血统 vs 检查点）、**内存装不下会怎样**（优雅降级）。所有数字都可以对照原文的 Figure 7 到 Figure 14。

作者在 Amazon EC2 上做了一系列实验，也对用户应用做了基准测试。整体结果如下：

- **Spark 在迭代式机器学习和图应用上比 Hadoop 快最多 20×**。加速来自把数据以 Java 对象形式存在内存里，从而避开了 IO 和反序列化成本。
- **用户写的应用表现和扩展性都很好**。特别是作者用 Spark 把一个跑在 Hadoop 上的数据分析报告**加速了 40×**。
- **节点故障时，Spark 能通过只重建丢失的 RDD 分区快速恢复。**
- **Spark 能以 5–7 秒的延迟交互式查询 1 TB 数据集。**

除特别说明外，测试使用 **m1.xlarge EC2 节点**（4 核、15 GB RAM），存储用 HDFS，块大小 256 MB。每次测试前都**清空操作系统 buffer cache**，以准确测量 IO 成本。

### 6.1 迭代式机器学习应用

作者实现了逻辑回归和 k-means 两个迭代式机器学习应用，对比三个系统：

- **Hadoop**：Hadoop 0.20.2 稳定版；
- **HadoopBinMem**：一个 Hadoop 部署，在第一轮迭代把输入数据转成低开销的二进制格式以消除后续迭代的文本解析，并把它存在**内存版 HDFS 实例**里；
- **Spark**：作者的 RDD 实现。

两个算法都在 100 GB 数据集上跑 10 轮迭代，使用 25～100 台机器。两个应用的关键差别在于**每字节数据所做的计算量**：k-means 的迭代时间由计算主导，而逻辑回归计算量较小，因此**对反序列化和 IO 花费的时间更敏感**。

由于典型的学习算法需要几十轮迭代才能收敛，作者把**首次迭代**和**后续迭代**的时间分开报告。

**首次迭代**：三个系统都从 HDFS 读文本输入。如 Figure 7 的浅色柱所示，Spark 在各实验中都略快于 Hadoop，这个差异来自 Hadoop 心跳协议在 master 与 worker 之间的信令开销。HadoopBinMem 最慢，因为它额外跑了一个 MapReduce 作业把数据转成二进制，还得把这份数据跨网络写到一个复制过的内存 HDFS 实例里。

**后续迭代**：Figure 7 给出了平均运行时间，Figure 8 展示了它如何随集群规模变化。

| 算法 | 系统 | 首次迭代 (s) | 后续迭代 (s) |
|---|---|---|---|
| 逻辑回归 | Hadoop | 80 | 76 |
| 逻辑回归 | HadoopBinMem | 139 | 62 |
| 逻辑回归 | Spark | 46 | 3 |
| K-Means | Hadoop | 115 | 106 |
| K-Means | HadoopBinMem | 182 | 87 |
| K-Means | Spark | 82 | 33 |

后续迭代随集群规模的扩展如下（单位：秒）。

逻辑回归：

| 机器数 | Hadoop | HadoopBinMem | Spark |
|---|---|---|---|
| 25 | 184 | 116 | 15 |
| 50 | 111 | 80 | 6 |
| 100 | 76 | 62 | 3 |

K-Means：

| 机器数 | Hadoop | HadoopBinMem | Spark |
|---|---|---|---|
| 25 | 274 | 197 | 143 |
| 50 | 157 | 121 | 61 |
| 100 | 106 | 87 | 33 |

**逻辑回归在 100 台机器上，Spark 比 Hadoop 快 25.3×、比 HadoopBinMem 快 20.7×**（76/3 = 25.3，62/3 = 20.7）。对于计算密集得多的 k-means，Spark 仍取得了 **1.9×～3.2×** 的加速（274/143 ≈ 1.9，106/33 ≈ 3.2）。

**加速来自哪里**？作者惊讶地发现，Spark 甚至比 Hadoop 的内存二进制存储（HadoopBinMem）还快出一个 20× 的量级。在 HadoopBinMem 里，他们用了 Hadoop 的标准二进制格式（SequenceFile）、256 MB 的大块大小，并强制把 HDFS 的数据目录放在内存文件系统上。但 Hadoop 仍然更慢，原因有三：

1. **Hadoop 软件栈的最小开销**。作者跑了空操作（no-op）的 Hadoop 作业，发现仅仅为了完成作业设置、启动任务和清理这些最低要求，就至少要花 **25 秒**开销。
2. **HDFS 提供数据时的开销**。他们发现 HDFS 为服务每个块会做多次内存拷贝和一次校验和。
3. **把二进制记录转成可用的内存 Java 对象的反序列化成本。**

作者逐项测量了这三个因素。前两项如上；第三项（反序列化成本）他们在单机上跑了微基准（原文 Figure 9）：用多种格式的 256 MB 输入跑逻辑回归计算，特别地，比较了从 HDFS（会暴露 HDFS 栈的开销）和**内存本地文件**（内核可以非常高效地把数据交给程序）处理文本和二进制输入的时间：

| 输入来源 | 文本输入 (s) | 二进制输入 (s) |
|---|---|---|
| 内存 HDFS | 15.4 | 8.4 |
| 内存本地文件 | 13.1 | 6.9 |
| Spark RDD | 2.9 | 2.9 |

> **三个数字拆开看，就是 Spark 省下的三笔钱**：内存 HDFS 与本地文件之差（15.4 − 13.1 ≈ 2 秒）是**走 HDFS 读取的开销**，哪怕数据就在本机内存里；文本与二进制之差（15.4 − 8.4 = 7 秒）是**文本解析的开销**；即使从内存文件读，把预解析的二进制数据转成 Java 对象也要 **3 秒**，几乎和逻辑回归本身一样贵。**Spark 直接把 RDD 元素以 Java 对象形式存在内存里，绕开了以上全部开销。**

### 6.2 PageRank

作者用一个 54 GB 的 Wikipedia dump 对比 Spark 与 Hadoop 的 PageRank 性能，跑 10 轮迭代，处理一张约 400 万篇文章的链接图。

| 机器数 | Hadoop (s) | 基础 Spark (s) | Spark + 受控分区 (s) |
|---|---|---|---|
| 30 | 171 | 72 | 23 |
| 60 | 80 | 28 | 14 |

**仅仅把数据放进内存**，就让 Spark 在 30 节点上比 Hadoop 快 **2.4×**（171/72 ≈ 2.4）。再加上 3.2.2 节讨论的**让 RDD 分区跨迭代保持一致**这一步，把加速提到了 **7.4×**（171/23 ≈ 7.4）。结果几乎线性地扩展到了 60 节点。

作者还评估了一个用他们在 Spark 上实现的 Pregel 写的 PageRank 版本（见 7.1 节）。迭代时间与 Figure 10 相似，但**长了约 4 秒**——因为 Pregel 每轮会多跑一个操作，让顶点"投票"决定是否结束作业。

### 6.3 容错恢复

作者在 k-means 应用里评估了节点故障后**用血统重建 RDD 分区**的成本。对比的是 75 节点集群上 k-means 跑 10 轮迭代的运行时间（原文 Figure 11）：一种场景一切正常，另一种场景在第 6 轮迭代开始时有一台节点失效。没有故障时，每轮迭代由 400 个任务处理 100 GB 数据。

| 迭代轮次 | 无故障 (s) | 第 6 轮故障 (s) |
|---|---|---|
| 1 | 119 | 119 |
| 2 | 57 | 57 |
| 3 | 56 | 56 |
| 4 | 58 | 58 |
| 5 | 58 | 58 |
| 6 | 57 | **81** |
| 7 | 57 | 57 |
| 8 | 59 | 59 |
| 9 | 57 | 57 |
| 10 | 59 | 59 |

直到第 5 轮迭代结束，迭代时间都在 58 秒左右。在第 6 轮迭代，一台机器被杀掉，导致运行在该机器上的任务和存储在那里的 RDD 分区全部丢失。Spark 在其它机器上**并行重跑**这些任务——它们重新读取对应的输入数据、通过血统重建 RDD——这让该轮迭代时间涨到 **81 秒**。丢失的 RDD 分区重建完成后，迭代时间回落到 58 秒。

作者强调，对比基于检查点的容错机制：恢复很可能需要**至少重跑若干轮迭代**（取决于检查点的频率）；而且系统需要在网络上复制整个应用的 **100 GB 工作集**（转成二进制的文本输入数据），要么消耗 Spark **两倍的内存**来在 RAM 里复制它，要么等 100 GB 写盘。相比之下，例子中这些 RDD 的**血统图全都小于 10 KB**。

> **这就是"存血统而不是存数据"的全部价值**：故障恢复的代价，从"重放 100 GB 的计算"变成了"重放 10 KB 的依赖关系"。

### 6.4 内存不足时的行为

一个自然的问题是：**如果内存装不下一个作业的数据，Spark 会怎样**？在这个实验里（原文 Figure 12），作者把 Spark 配置成每台机器最多只用一定百分比的内存来存放 RDD。

| 内存中的数据占比 | 迭代时间 (s) |
|---|---|
| 0% | 68.8 |
| 25% | 58.1 |
| 50% | 40.7 |
| 75% | 29.7 |
| 100% | 11.5 |

逻辑回归，100 GB 数据、25 台机器。可以看到，**性能随着可用空间减少而优雅降级**。

### 6.5 用 Spark 构建的用户应用

**内存分析（Conviva Inc.）**：一家视频分发公司用 Spark 加速了多个原先跑在 Hadoop 上的数据分析报告。例如有一个报告是一串 Hive [1] 查询，为某个客户计算各种统计量。这些查询都在**同一份数据子集**上工作（匹配客户提供的过滤条件），但对**不同的分组字段**做聚合（平均数、分位数、COUNT DISTINCT），因而需要各自的 MapReduce 作业。

把这些查询用 Spark 实现、并把跨查询共享的那份数据子集**一次性加载进一个 RDD**，该公司得以把报告**加速 40×**。一个处理 200 GB 压缩数据的报告，在 Hadoop 集群上要跑 20 小时，现在用**两台 Spark 机器 30 分钟**就能跑完。而且 Spark 程序只用了 **96 GB RAM**——因为它只把匹配客户过滤条件的行列存进 RDD，而不是整个解压后的文件。

**交通建模（Mobile Millennium）**：Berkeley 的 Mobile Millennium 项目 [18] 并行化了一个学习算法，用于从配备 GPS 的汽车的抽样数据推断道路拥堵。源数据是一个 10,000 条边的城市道路网络，以及 600,000 个点到点行程时间的采样（一条路径可能包含多条道路边）。有了交通模型，系统就能估计穿过单条道路边需要多久。研究人员用 **EM 算法**训练这个模型，它迭代地重复两个 map 和 reduceByKey 步骤（原文 Figure 13a）。

| 机器数 | 交通建模每轮迭代 (s) | 垃圾邮件分类每轮迭代 (s) |
|---|---|---|
| 20 | 70.6 | 1521 |
| 40 | 38.6 | 820 |
| 80 | 27.6 | 422 |

表中第一列是交通建模，第二列是垃圾邮件分类（误差棒是标准差）。

**Twitter 垃圾邮件分类**：Berkeley 的 Monarch 项目 [29] 用 Spark 识别 Twitter 消息里的链接垃圾。他们在 Spark 之上实现了一个类似 6.1 节例子的逻辑回归分类器，但用**分布式的 `reduceByKey` 并行求和梯度向量**。在 50 GB 数据子集上训练分类器：250,000 个 URL，以及每个 URL 的 107 个特征/维度（与页面的网络属性和内容属性相关）。扩展性没那么接近线性，原因是**每轮迭代的固定通信成本更高**（原文 Figure 13b）。

### 6.6 交互式数据挖掘

为了展示 Spark 交互式查询大数据集的能力，作者用它分析了 **1 TB 的 Wikipedia 页面浏览日志**（2 年的数据）。实验用了 100 台 m2.4xlarge EC2 实例，每台 8 核、68 GB RAM。他们跑的查询包括：(1) 所有页面的总浏览量；(2) 标题**完全匹配**某个词的页面的总浏览量；(3) 标题**部分匹配**某个词的页面的总浏览量。**每个查询都扫描全部输入数据**（原文 Figure 14）。

| 数据量 | 标题精确匹配 + 浏览量 (s) | 标题子串匹配 + 浏览量 (s) | 总浏览量 (s) |
|---|---|---|---|
| 100 GB | 1.7 | 2.0 | 3.2 |
| 500 GB | 2.8 | 4.5 | 4.7 |
| 1 TB | 5.5 | 6.6 | 7.0 |

**即使在 1 TB 数据上，Spark 上的查询也只花 5–7 秒**。这比在磁盘数据上工作快了一个数量级以上——比如从磁盘查询那个 1 TB 文件要 **170 秒**。作者据此认为，RDD 让 Spark 成为交互式数据挖掘的强大工具。

## 七、讨论

这一章讲 RDD 的适用边界：它能表达哪些已有编程模型、为什么以前没人做出同样通用的抽象，以及血统除了容错还能拿来调试。

虽然 RDD 因为不可变性和粗粒度变换而显得编程接口受限，作者却发现它适用于相当宽的一类应用。特别是，RDD 能表达**数量惊人的、迄今被当作独立框架提出的集群编程模型**，从而允许用户在一个程序里组合这些模型（比如先跑一个 MapReduce 作业来构建图，再在图上跑 Pregel），并在它们之间共享数据。

### 7.1 表达已有的编程模型

RDD 能高效表达若干集群编程模型。所谓"高效"，作者的意思是：**不仅能用 RDD 产出与这些模型下写的程序相同的输出，RDD 还能捕获这些框架所做的优化**——比如把特定数据留在内存里、对它分区以最小化通信、高效地从故障中恢复。

**MapReduce**：这个模型可以用 Spark 的 `flatMap` 和 `groupByKey` 表达；如果有 combiner，也可以用 `reduceByKey`。

**DryadLINQ**：DryadLINQ 系统在更通用的 Dryad 运行时上提供了比 MapReduce 更宽的算子集合，但这些**全都是批量算子**，直接对应 Spark 里可用的 RDD 变换（`map`、`groupByKey`、`join` 等）。

**SQL**：和 DryadLINQ 表达式一样，SQL 查询也是对记录集合执行数据并行操作。

**Pregel**：Google 的 Pregel [22] 是面向迭代式图应用的专门模型，一开始看和别的系统里的集合式编程模型很不一样。在 Pregel 里，程序以一系列协调的"**超级步**（superstep）"运行。每个超级步里，图中的每个顶点运行一个用户函数，这个函数可以更新与该顶点关联的状态、改变图拓扑、并给其它顶点发送消息供下一个超级步使用。这个模型能表达多种图算法，包括最短路径、二分图匹配和 PageRank。

让作者能用 RDD 实现这个模型的关键观察是：**Pregel 在每轮迭代中对所有顶点应用同一个用户函数**。因此可以把每轮迭代的顶点状态存进一个 RDD，做一次批量变换（`flatMap`）来应用这个函数，生成一个消息 RDD；然后 join 这个消息 RDD 与带顶点状态的 RDD 来完成消息交换。同样重要的是，**RDD 允许像 Pregel 那样把顶点状态留在内存里以最小化通信**，并通过控制分区来支持部分恢复。作者把 Pregel 实现成了 Spark 之上**约 200 行**的库，细节见技术报告 [33]。

**迭代式 MapReduce**：HaLoop [7] 和 Twister [11] 等最近提出的系统提供了迭代式 MapReduce 模型，用户交给系统一串要循环执行的 MapReduce 作业。这些系统跨迭代保持数据的一致分区，Twister 还能把数据留在内存里。**这两种优化用 RDD 表达都很简单**，作者用 Spark 把 HaLoop 实现成了一个 **200 行**的库。

**批式流处理**：研究者最近提出了若干增量处理系统 [21, 15, 4]，用于周期性用新数据更新结果的应用。例如，一个每 15 分钟更新一次广告点击统计的应用，应该能把上一个 15 分钟窗口的中间状态与新日志的数据结合起来。这些系统执行类似 Dryad 的批量操作，但把应用状态存在分布式文件系统里。**把中间状态放进 RDD 会加速它们的处理。**

**为什么 RDD 能表达这么多样的编程模型**？原因是**对 RDD 的限制在很多并行应用里几乎没有影响**。具体来说，虽然 RDD 只能通过批量变换创建，但很多并行程序天然地把同一个操作应用到很多记录上，因此容易表达。同理，RDD 的不可变性也不是障碍，因为可以创建多个 RDD 来表示同一数据集的多个版本。事实上，**今天很多 MapReduce 应用跑在根本不允许更新文件的文件系统上**，比如 HDFS。

最后一个问题是：**为什么之前的框架没有提供同等程度的通用性**？作者认为，这是因为这些系统是在探索 MapReduce 和 Dryad 处理不好的**具体问题**（比如迭代），却没有观察到这些问题的**共同原因**是缺少数据共享抽象。

### 7.2 利用 RDD 做调试

RDD 最初被设计成确定性可重算的以实现容错，但**这个性质同时也便利了调试**。具体来说，通过记录作业中创建的 RDD 的血统，可以：(1) **事后重建这些 RDD**，让用户交互式地查询它们；(2) **在单进程调试器里重跑作业中的任意任务**，只需重算它所依赖的 RDD 分区。

与面向通用分布式系统的传统回放调试器 [13]（必须捕获或推断跨多个节点的事件顺序）相比，这个方法的**录制开销几乎为零**——因为只需要记录 RDD 的血统图。作者当时正在基于这些想法开发一个 Spark 调试器 [33]。

> 作者在脚注里补了一句限制：与那些系统不同，基于 RDD 的调试器**不会回放用户函数中的非确定性行为**（比如非确定性的 `map`），但它至少能通过对数据做校验和来报告这类情况。

## 八、相关工作

这一章把 RDD 放进同期工作的坐标系里：它跟 MapReduce/Dryad 这类数据流模型、DSM 这类共享内存系统、Nectar 这类缓存系统、以及数据库分别是什么关系，又各自差在哪。

**集群编程模型**。相关工作分几类。

第一类是**数据流模型**，比如 MapReduce [10]、Dryad [19] 和 Ciel [23]，它们支持丰富的算子集合，但**通过稳定存储系统共享数据**。RDD 是一种比稳定存储更高效的数据共享抽象，因为它避开了数据复制、IO 和序列化的成本。

> 作者的脚注补充：在内存数据存储（比如 RAMCloud [25]）上跑 MapReduce/Dryad 仍然需要数据复制和序列化，对某些应用来说代价很高——6.1 节的实验正好量化了这一点。

第二类是给数据流系统提供**高层编程接口**的系统，包括 DryadLINQ [31] 和 FlumeJava [8]，它们提供语言集成的 API，让用户通过 `map`、`join` 之类的算子操作"并行集合"。然而在这些系统里，并行集合代表的要么是磁盘上的文件，要么是用来表达查询计划的临时数据集。虽然它们会在同一个查询内跨算子流水线化数据（比如一个 `map` 之后再一个 `map`），**却无法跨查询高效地共享数据**。作者基于并行集合模型来设计 Spark 的 API，**并不声称语言集成接口本身有新意**——但通过把 RDD 作为这个接口背后的存储抽象，他们让它能支持远为宽泛的一类应用。

第三类是给**需要数据共享的特定类别应用**提供高层接口的系统。例如 Pregel [22] 支持迭代式图应用，Twister [11] 和 HaLoop [7] 是迭代式 MapReduce 运行时。但这些框架**隐式地**为它们所支持的计算模式做数据共享，**并不提供一个让用户按自己意愿分享数据的通用抽象**。比如，用户没法用 Pregel 或 Twister 把一个数据集加载进内存、然后再决定跑什么查询。RDD **显式地**提供了一个分布式存储抽象，因而能支持这些专门系统无法覆盖的应用，比如交互式数据挖掘。

第四类是**暴露共享可变状态**的系统。比如 Piccolo [27] 让用户运行读/写分布式哈希表单元的并行函数。分布式共享内存（DSM）系统 [24] 和 RAMCloud [25] 之类的键值存储也提供类似模型。RDD 与这些系统有两点不同：

- **第一**，RDD 提供基于 `map`、`sort`、`join` 这类算子的**更高层编程接口**，而 Piccolo 和 DSM 的接口只是对表单元的读和更新。
- **第二**，Piccolo 和 DSM 通过**检查点和回滚实现恢复**，这在很多应用里比 RDD 基于血统的策略更昂贵。

最后，如 2.3 节所讨论，RDD 还提供其它好处，比如拖尾任务缓解。

**缓存系统**。Nectar [12] 通过程序分析 [16] 识别公共子表达式，从而在多个 DryadLINQ 作业之间复用中间结果。这个能力加到基于 RDD 的系统上会很有吸引力。但 Nectar **不提供内存缓存**（它把数据放在分布式文件系统里），**也不让用户显式控制缓存哪些数据集以及如何对它们分区**。Ciel [23] 和 FlumeJava [8] 也能缓存任务结果，但同样不提供内存缓存，也不提供对哪些数据被缓存的显式控制。Ananthanarayanan 等人 [3] 提议在分布式文件系统里加一个内存缓存，以利用数据访问的时间局部性和空间局部性。这个方案能更快地访问已经在文件系统里的数据，但**作为在应用内部共享中间结果的手段，它不如 RDD 高效**——因为阶段之间仍然需要把这些结果写到文件系统。

**血统**。捕获数据的血统或来源信息在科学计算和数据库里是长期的研究主题，用途包括解释结果、让结果可被他人复现、以及在工作流中发现 bug 或数据集丢失时重算数据。关于这条研究线的综述，可以参见 [5] 和 [9]。作者把 RDD 定位为一种并行编程模型，其中**细粒度血统的捕获代价很低**，因而可以用来做故障恢复。作者基于血统的恢复机制也类似 MapReduce 和 Dryad **在单个计算（作业）内部**的恢复机制——那些系统在一张任务 DAG 里追踪依赖关系。但在那里的系统里，血统信息在作业结束后就丢了，要跨计算共享数据就必须使用复制的存储系统。相反，**RDD 把血统用在跨计算持久化内存数据上**，既没有复制的代价，也没有磁盘 IO。

**关系数据库**。RDD 在概念上类似数据库里的**视图**，持久化的 RDD 则类似**物化视图** [28]。但和 DSM 系统一样，数据库通常允许对所有记录做细粒度读写访问，需要记录操作日志来容错，还要付出维护一致性的额外开销。**这些开销在 RDD 的粗粒度变换模型下都不需要。**

## 九、结论

这一章是全文的收口：RDD 用「记录怎么算出来的」换掉了「多存一份数据」，代价是只能批量写入，收益是容错几乎零开销。

作者提出了**弹性分布式数据集（RDD）**——一个高效的、通用的、容错的抽象，用于在集群应用中共享数据。

RDD 能表达广泛的并行应用，包括许多为迭代计算提出的专门编程模型，以及这些模型无法覆盖的新应用。与集群上现有的存储抽象（它们要求用数据复制来做容错）不同，**RDD 提供基于粗粒度变换的 API，让它能够高效地用血统恢复数据**。

作者在 Spark 中实现了 RDD：它在迭代式应用上比 Hadoop 快最多 **20×**，并且能交互式查询数百 GB 的数据。Spark 已在 **spark-project.org** 开源，作为可扩展数据分析与系统研究的载体。

> **一句话总结**：RDD 用"记住怎么算出来的"换掉了"多存一份数据"——前者是 10 KB 的依赖图，后者是 100 GB 的复制流量。

如果只能带走五句话：

1. **RDD 只能通过确定性变换创建，这一个约束同时买来了容错（可重算）和可调试（血统可回放）。**
2. **粗粒度变换 vs 细粒度更新，是 RDD 与分布式共享内存的根本分野**。代价是 RDD 只能做批量写入；收益是容错不需要检查点、不需要回滚整个程序。
3. **窄依赖可以流水线执行、故障时只需重算丢失的父分区**；宽依赖则必须 shuffle，故障可能触发祖先链的完全重算。这个区分是 Spark Stage 划分的全部依据。
4. **加速不只来自"数据在内存里"**。Spark 比 Hadoop 的内存二进制方案还快 20×，因为它同时省掉了 Hadoop 软件栈的固定开销、HDFS 的拷贝与校验、以及反序列化成本——这三项加起来比计算本身还贵。
5. **血统图能用来调试**。只需记录依赖图（几乎零开销），就能事后重建任意中间结果，或在单进程调试器里重跑任意一个任务。

## 参考资料

### 论文原文

- *Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing*，NSDI 2012，作者 Matei Zaharia、Mosharaf Chowdhury、Tathagata Das、Ankur Dave、Justin Ma、Murphy McCauley、Michael J. Franklin、Scott Shenker、Ion Stoica（UC Berkeley）。这篇拿了 **NSDI'12 最佳论文奖**和 Community Award 荣誉提名。[USENIX 正式版 PDF](https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf)｜[会议技术场次页](https://www.usenix.org/conference/nsdi12/technical-sessions)
- 正文里的编号 **[33]** 指本文的**技术报告版本** UCB/EECS-2011-82（2011 年）。第 7.1 节提到的 Pregel 调试器、以及本文删去的脚注细节，在报告里有更完整的展开：[Berkeley 技术报告 PDF](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2011/Archive/EECS-2011-82.pdf)

### 原文参考文献

原文共引用 33 篇，正文里的 `[n]` 即指向下表。条目保留英文原貌，便于检索：

- **[1]** Apache Hive. http://hadoop.apache.org/hive.（现为 <https://hive.apache.org/>）
- **[2]** Scala. http://www.scala-lang.org.
- **[3]** G. Ananthanarayanan, A. Ghodsi, S. Shenker, and I. Stoica. Disk-locality in datacenter computing considered irrelevant. In HotOS '11, 2011.
- **[4]** P. Bhatotia, A. Wieder, R. Rodrigues, U. A. Acar, and R. Pasquin. Incoop: MapReduce for incremental computations. In ACM SOCC '11, 2011.
- **[5]** R. Bose and J. Frew. Lineage retrieval for scientific data processing: a survey. ACM Computing Surveys, 37:1–28, 2005.
- **[6]** S. Brin and L. Page. The anatomy of a large-scale hypertextual web search engine. In WWW, 1998.
- **[7]** Y. Bu, B. Howe, M. Balazinska, and M. D. Ernst. HaLoop: efficient iterative data processing on large clusters. Proc. VLDB Endow., 3:285–296, September 2010.
- **[8]** C. Chambers, A. Raniwala, F. Perry, S. Adams, R. R. Henry, R. Bradshaw, and N. Weizenbaum. FlumeJava: easy, efficient data-parallel pipelines. In PLDI '10. ACM, 2010.
- **[9]** J. Cheney, L. Chiticariu, and W.-C. Tan. Provenance in databases: Why, how, and where. Foundations and Trends in Databases, 1(4):379–474, 2009.
- **[10]** J. Dean and S. Ghemawat. MapReduce: Simplified data processing on large clusters. In OSDI, 2004.
- **[11]** J. Ekanayake, H. Li, B. Zhang, T. Gunarathne, S.-H. Bae, J. Qiu, and G. Fox. Twister: a runtime for iterative mapreduce. In HPDC '10, 2010.
- **[12]** P. K. Gunda, L. Ravindranath, C. A. Thekkath, Y. Yu, and L. Zhuang. Nectar: automatic management of data and computation in datacenters. In OSDI '10, 2010.
- **[13]** Z. Guo, X. Wang, J. Tang, X. Liu, Z. Xu, M. Wu, M. F. Kaashoek, and Z. Zhang. R2: an application-level kernel for record and replay. OSDI'08, 2008.
- **[14]** T. Hastie, R. Tibshirani, and J. Friedman. The Elements of Statistical Learning: Data Mining, Inference, and Prediction. Springer Publishing Company, New York, NY, 2009.
- **[15]** B. He, M. Yang, Z. Guo, R. Chen, B. Su, W. Lin, and L. Zhou. Comet: batched stream processing for data intensive distributed computing. In SoCC '10.
- **[16]** A. Heydon, R. Levin, and Y. Yu. Caching function calls using precise dependencies. In ACM SIGPLAN Notices, pages 311–320, 2000.
- **[17]** B. Hindman, A. Konwinski, M. Zaharia, A. Ghodsi, A. D. Joseph, R. H. Katz, S. Shenker, and I. Stoica. Mesos: A platform for fine-grained resource sharing in the data center. In NSDI '11.
- **[18]** T. Hunter, T. Moldovan, M. Zaharia, S. Merzgui, J. Ma, M. J. Franklin, P. Abbeel, and A. M. Bayen. Scaling the Mobile Millennium system in the cloud. In SOCC '11, 2011.
- **[19]** M. Isard, M. Budiu, Y. Yu, A. Birrell, and D. Fetterly. Dryad: distributed data-parallel programs from sequential building blocks. In EuroSys '07, 2007.
- **[20]** S. Y. Ko, I. Hoque, B. Cho, and I. Gupta. On availability of intermediate data in cloud computations. In HotOS '09, 2009.
- **[21]** D. Logothetis, C. Olston, B. Reed, K. C. Webb, and K. Yocum. Stateful bulk processing for incremental analytics. SoCC '10.
- **[22]** G. Malewicz, M. H. Austern, A. J. Bik, J. C. Dehnert, I. Horn, N. Leiser, and G. Czajkowski. Pregel: a system for large-scale graph processing. In SIGMOD, 2010.
- **[23]** D. G. Murray, M. Schwarzkopf, C. Smowton, S. Smith, A. Madhavapeddy, and S. Hand. Ciel: a universal execution engine for distributed data-flow computing. In NSDI, 2011.
- **[24]** B. Nitzberg and V. Lo. Distributed shared memory: a survey of issues and algorithms. Computer, 24(8):52–60, Aug 1991.
- **[25]** J. Ousterhout, P. Agrawal, D. Erickson, C. Kozyrakis, J. Leverich, D. Mazières, S. Mitra, A. Narayanan, G. Parulkar, M. Rosenblum, S. M. Rumble, E. Stratmann, and R. Stutsman. The case for RAMClouds: scalable high-performance storage entirely in DRAM. SIGOPS Op. Sys. Rev., 43:92–105, Jan 2010.
- **[26]** D. Peng and F. Dabek. Large-scale incremental processing using distributed transactions and notifications. In OSDI 2010.
- **[27]** R. Power and J. Li. Piccolo: Building fast, distributed programs with partitioned tables. In Proc. OSDI 2010, 2010.
- **[28]** R. Ramakrishnan and J. Gehrke. Database Management Systems. McGraw-Hill, Inc., 3 edition, 2003.
- **[29]** K. Thomas, C. Grier, J. Ma, V. Paxson, and D. Song. Design and evaluation of a real-time URL spam filtering service. In IEEE Symposium on Security and Privacy, 2011.
- **[30]** J. W. Young. A first order approximation to the optimum checkpoint interval. Commun. ACM, 17:530–531, Sept 1974.
- **[31]** Y. Yu, M. Isard, D. Fetterly, M. Budiu, Ú. Erlingsson, P. K. Gunda, and J. Currey. DryadLINQ: A system for general-purpose distributed data-parallel computing using a high-level language. In OSDI '08, 2008.
- **[32]** M. Zaharia, D. Borthakur, J. Sen Sarma, K. Elmeleegy, S. Shenker, and I. Stoica. Delay scheduling: A simple technique for achieving locality and fairness in cluster scheduling. In EuroSys '10, 2010.
- **[33]** M. Zaharia, M. Chowdhury, T. Das, A. Dave, J. Ma, M. McCauley, M. Franklin, S. Shenker, and I. Stoica. Resilient distributed datasets: A fault-tolerant abstraction for in-memory cluster computing. Technical Report UCB/EECS-2011-82, EECS Department, UC Berkeley, 2011.

33 条里挑出最值得顺读的：

| 想搞清什么 | 看哪几条 | 理由 |
|---|---|---|
| RDD 的直接前身与对照物 | [19] Dryad、[24] DSM 综述 | Dryad 是 Spark 调度器的模板；DSM 是 2.3 节 Table 1 拿来对照的抽象 |
| RDD 能表达的图计算 | [22] Pregel | 论文用它论证 RDD 的通用性，实现只花 200 行 |
| 血统的来龙去脉 | [5]、[9] 两篇综述 | RDD 容错机制的理论背景 |
| RDD 不覆盖的那一半 | [21]、[26] Percolator、[15] Comet | 增量与流式处理，2.4 节说这类该留给专门系统 |
| 查点间隔的经典结论 | [30] Young | 5.4 节"自动检查点"的理论出处 |

