# RDD 是什么：定义、能力与分类


<!--more-->

上一篇把 Action → Job → Stage → Task 这条链路走完了：Action 触发 Job，Job 按 shuffle 边界展开成 Stage，Stage 按分区展开成 Task。

但有个东西一直被留到最后：**Task 本身不带业务数据**。它只是一张配方单，写着「算哪个 RDD 的哪个分区、用哪个函数」，数据是算的时候现取的。这个 RDD 到底是什么、有哪些能力、分成哪几类——这一篇补上。

| 层次 | 回答的问题 | 核心标识 | 本文对应章节 |
|---|---|---|---|
| **是什么** | RDD 由什么组成？ | 五个属性、三个方法 | 第一章 |
| **怎么分类** | 从哪几个角度看它？ | 按操作、按依赖、按形态、按实现 | 第二章 |
| **能干什么** | 不可变和血统换来了什么？ | 惰性、容错、流水线 | 第三章 |
| **怎么执行** | 一个分区怎么变成一个 Task？ | `compute`、`taskBinary` | 第四章 |

## 一、RDD 是什么

### 1.1 定义：不可变、分区化、可并行

`rdd/RDD.scala:55` 的类注释写得很直白：

> A Resilient Distributed Dataset (RDD), the basic abstraction in Spark. Represents an immutable, partitioned collection of elements that can be operated on in parallel.

三个关键词，每一个后面都挂着一整套机制：

- **不可变**——RDD 建好之后不再改，Transformation 只能造出新的 RDD；
- **分区化**——数据切成若干块，每块是一个 `Partition`，并行和任务的单位都是分区，不是元素；
- **可并行操作**——分区间没有顺序依赖，才能同时算。

「Resilient」这个词在类注释里没展开，它的实现方式就是**血缘**：记下每个分区是从哪些父分区算出来的，丢了能重算。这是第三章要展开的。

### 1.2 五个属性

同一段注释接着列出 RDD 的五个内部属性（`RDD.scala:67`）：

| 属性 | 代码里的对应 | 说明 |
|---|---|---|
| 分区列表 | `getPartitions` | 数据切成几块，每块一个 Partition |
| 每个 split 的计算函数 | `compute` | 拿到分区和上下文，产出迭代器 |
| 对其他 RDD 的依赖 | `getDependencies` | 血缘的边 |
| 可选的 Partitioner | `partitioner` | key-value RDD 的分区规则 |
| 可选的 preferred locations | `getPreferredLocations` | 想在哪个节点算 |

这五个属性落成了五个**可覆写的方法**：每个具体的 RDD 子类，都只是在回答其中的一部分。

### 1.3 落到代码里，是三个方法

前三个属性落在 `RDD` 的三个方法上（`RDD.scala:114` / `:123` / `:129`）：

```scala
def compute(split: Partition, context: TaskContext): Iterator[T]
protected def getPartitions: Array[Partition]
protected def getDependencies: Seq[Dependency[_]] = deps
```

- `getPartitions` 回答「我分成几块」；
- `compute` 回答「这一块怎么算出来」；
- `getDependencies` 回答「我的数据从哪来」。

`Partition` 本身是个空壳 trait（`Partition.scala:23`），只有一个序号：

```scala
trait Partition extends Serializable {
  def index: Int

  // A better default implementation of HashCode
  override def hashCode(): Int = index

  override def equals(other: Any): Boolean = super.equals(other)
}
```

**分区里没有数据**，只有「我是第几块」。数据在哪儿、怎么算出来，是 `compute` 的事。

```mermaid
classDiagram
    class RDD {
        +getPartitions() Array~Partition~
        +compute(split, context) Iterator~T~
        +getDependencies() Seq~Dependency~
        +partitioner Partitioner
    }
    class Partition {
        +index Int
    }
    class Dependency {
        +rdd() RDD~T~
    }
    RDD --> Partition : 切成若干块
    RDD --> Dependency : 记着父 RDD
```

到这里 RDD 的全貌就清楚了：**一个分区数组 + 一组依赖 + 一个计算函数**。第四章会看到，Task 里传的就是这三样打包起来的东西。

### 1.4 RDD 不是执行计划

这里有个特别容易混的点：**RDD 不是 Job 的执行计划。**

RDD 描述的是**数据**——切成几块、每块怎么算、数据从哪来。
执行计划是另一套东西：Stage 和 Task，由 `DAGScheduler` 遍历 RDD 血缘、按 shuffle 边界切出来（第 04 篇细讲怎么切）。

```mermaid
graph TD
  subgraph DAG["RDD 血缘：用户写的算子链"]
    R3["RDD #3<br/>filter"]
    R2["RDD #2<br/>map"]
    R1["RDD #1<br/>parallelize"]
    R3 --> R2
    R2 --> R1
  end
  subgraph PLAN["执行计划：系统调度出来的"]
    ST["Stage<br/>ResultStage"]
    TK["Task<br/>一个分区一个"]
    ST --> TK
  end
  DAG -->|"DAGScheduler 遍历血缘<br/>按 shuffle 边界切"| ST
```

两者的差别：

| | RDD 血缘 | 执行计划 |
|---|---|---|
| 是什么 | 数据依赖图 | 调度依赖图 |
| 粒度 | 一个算子一个节点 | 一个 Stage 一批 Task |
| 边的含义 | 数据从哪来 | 谁先谁后、要不要等 |
| 份数 | 一棵 | 一个 Action 一份，可以有多份 |

最后一行是关键：**同一棵 RDD 血缘，配不同的 Action 会得到不同的执行计划**；
AQE 还能在运行时把 Stage 动态合并或拆开。
所以 RDD 血缘不是执行计划，它是执行计划的**输入**。

## 二、RDD 的四个分类视角

RDD 的「种类」没有官方单一答案，因为分类维度不止一个。
源码里站得住的有四个角度：前三个是「怎么理解它」，最后一个是「源码里长什么样」。

### 2.1 按操作：Transformation 与 Action

最常用的一刀。`RDD.scala` 里没有基类区分它们，靠的是返回类型约定：

| 类型 | 返回 | 干什么 | 什么时候执行 |
|---|---|---|---|
| **Transformation** | 新的 RDD | 造一个血缘节点 | 不执行，只建对象 |
| **Action** | 结果（数字、集合、Unit） | 拿结果 | 触发 Job，一个分区一个 Task |

`map`、`filter`、`flatMap`、`union` 是 Transformation；`collect`、`count`、`sum`、`reduce` 是 Action。

有两个方法容易放错边：

- `persist` / `cache`（`RDD.scala:184` / `:203`）返回的还是**同一个** RDD，不加血缘节点，只是给它挂一个存储级别——它既不是 Transformation，也不触发 Job；
- `distinct`（`RDD.scala:465`）返回 RDD，但内部要做一次去重聚合，它属于 Transformation。
  聚合方式分两种：RDD 已经有 partitioner、且去重后的分区数刚好对得上时，走 `mapPartitions` 本地去重，
  不产生 shuffle；否则走 `map(x => (x, null)).reduceByKey(...)`，会带一次 shuffle（`RDD.scala:455-459`）。

所以真正的判断标准是**有没有触发 Job**，不是返回类型。

### 2.2 按依赖：窄依赖与宽依赖

这一刀直接决定 Stage 怎么切。判定落在 `Dependency` 的继承关系上：
`NarrowDependency`（`Dependency.scala:50`）是窄依赖的基类，
`ShuffleDependency`（`Dependency.scala:78`）则直接继承 `Dependency`——
两条分支没有交集，宽窄之分就此划定。源码里判断「这条边算不算窄依赖」就一行
（`RDD.scala:344`）：

```scala
val narrowDependencies = rdd.dependencies.filter(_.isInstanceOf[NarrowDependency[_]])
```

- **窄依赖（NarrowDependency）**：子分区只从少数几个父分区取数据，`map`、`filter` 这种 1:1 的属于此列；
- **宽依赖（ShuffleDependency）**：每个子分区都可能从所有父分区取数据，`reduceByKey`、`groupByKey` 是典型。

窄依赖可以流水线执行，父 Stage 的输出直接喂给子 Task，不切 Stage；宽依赖是 barrier，必须等所有 map 端写完才动。

| 依赖 | 映射规则 | 典型算子 | 切 Stage |
|---|---|---|---|
| `OneToOneDependency` | 父分区号原样传下去 | `map` / `filter` | 否 |
| `RangeDependency` | 区间平移 | `union` | 否 |
| `ShuffleDependency` | 按 key 散列，全连接 | `reduceByKey` / `groupByKey` | 是 |

这张表在 [Stage 是怎么切出来的：依赖模型与判定规则](/posts/2026/12/49a596c4/) 那篇会展开成完整的分区映射图。

### 2.3 按形态：普通 RDD 与键值 RDD

键值 RDD 的额外算子（`groupByKey`、`join`、`reduceByKey`）不在 `RDD` 类里，而在 `PairRDDFunctions`（`rdd/PairRDDFunctions.scala:50`），靠隐式转换挂上去：

```scala
class PairRDDFunctions[K, V](self: RDD[(K, V)])
```

**源码里没有 `PairRDD` 这个类。** `RDD.scala:58` 的注释把这条讲得很清楚：`PairRDDFunctions` 装着「只对键值 RDD 可用」的那部分算子，通过 implicit 自动出现在 `RDD[(Int, Int)]` 上。

同一个模式还有 `DoubleRDDFunctions`（`sum`、`mean` 这些）和 `SequenceFileRDDFunctions`。

### 2.4 按实现：rdd/ 包里的一堆具体类

上面三个视角是「怎么理解它」，这个视角是「源码里长什么样」：

| 实现类 | 源码位置 | 谁创建它 |
|---|---|---|
| `MapPartitionsRDD` | `MapPartitionsRDD.scala:39` | `map` / `filter` / `mapPartitions` / `mapValues` |
| `UnionRDD` | `UnionRDD.scala:68` | `union`（`RDD.scala:659`） |
| `ShuffledRDD` | `ShuffledRDD.scala:41` | `reduceByKey` / `groupByKey`（`PairRDDFunctions.scala:96`） |
| `CoGroupedRDD` | `CoGroupedRDD.scala:78` | `cogroup` / `leftOuterJoin` |
| `ParallelCollectionRDD` | `ParallelCollectionRDD.scala:84` | `parallelize` |
| `HadoopRDD` | `HadoopRDD.scala:99` | `textFile` |

这六行连起来看，其实就是「按依赖分类」的另一种写法：`MapPartitionsRDD` 是窄依赖的典型，`ShuffledRDD` 是宽依赖的典型。

## 三、RDD 的能力

前两节讲的是 RDD「长什么样」。这一节讲它「能干什么」——五个能力，每个都有明确的源码支撑。

| 能力 | 从哪来 | 你拿它做什么 |
|---|---|---|
| 并行 | 分区化，一个分区一个 Task | 把大任务切到多核、多节点 |
| 惰性 | Transformation 只造对象 | 把一串算子拼成一张计划，Action 之前什么都不跑 |
| 容错 | 不可变 + 血缘 | 分区丢了按血缘重算，不修补别人的结果 |
| 流水线 | 窄依赖不切 Stage | 一串窄算子合成一个 Stage，一次调度跑完 |
| 重算代价可控 | `persist` / `cache` / `checkpoint` | 重算太贵时把中间结果留下来 |

**容错**这一条值得多说一句：RDD 的容错不是「副本」，是「重算」。

`Resilient` 靠的是血缘加不可变：结果算错了、Executor 挂了、分区数据丢了，都不需要修补，直接按血缘重算一遍。而重算的代价由使用者控制——这就是 `persist`（`RDD.scala:184`）和 `checkpoint`（`RDD.scala:1655`）存在的理由。

**流水线**这一条是上一篇的延续：`map`、`filter` 造出来的都是 `MapPartitionsRDD`，`getPartitions` 直接返回父分区，分区数 1:1 继承，依赖是 `OneToOneDependency`。所以 `map → filter → sum` 整条链只有一个 Stage、一次调度。

**重算**有多贵，下一篇有实测：6 个元素、两次 Action，`map` 的函数体被调用了 12 次——每次 Action 都把整条血缘重跑一遍。
（这条说的是纯窄依赖的链。链上有 shuffle 时另说：shuffle 的 map 输出留在 `MapOutputTracker` 里，
下一个 Action 直接拉现成的块，map 端不重算——第 04 篇 3.7 节有实测。）

## 四、RDD 怎么变成 Task：数据从哪儿来

上一篇说过 Task 本身不带业务数据。桥在这里。

Task 的字节是 Driver 在提交前打好的（`DAGScheduler.scala:1596`）：

```scala
taskBinaryBytes = stage match {
  case stage: ShuffleMapStage =>
    closureSerializer.serialize((stage.rdd, stage.shuffleDep): AnyRef)
  case stage: ResultStage =>
    closureSerializer.serialize((stage.rdd, stage.func): AnyRef)
}
```

序列化的是一对东西：**RDD** 和 **函数**。

Executor 端在 `ResultTask.runTask`（`ResultTask.scala:78`）把它们拆出来：

```scala
val (rdd, func) = ser.deserialize[(RDD[T], (TaskContext, Iterator[T]) => U)](
  ByteBuffer.wrap(taskBinary.value), Thread.currentThread.getContextClassLoader)
...
func(context, rdd.iterator(partition, context))
```

`rdd.iterator`（`RDD.scala:327`）先看缓存：命中走 `getOrCompute`（`:374`），没命中走 `computeOrReadCheckpoint`（`:362`），最后落到 `compute`——**数据真正被处理的地方，只有这一处**。

```mermaid
graph TD
  R["RDD<br/>分区数组 + 依赖 + compute"]
  R --> P0["分区 0"]
  R --> P1["分区 1"]
  R --> PN["分区 N-1"]
  P0 --> T0["Task 0<br/>func(rdd.iterator(分区 0))"]
  P1 --> T1["Task 1<br/>func(rdd.iterator(分区 1))"]
  PN --> TN["Task N-1"]
```

**一个分区一个 Task。** 这条对应关系是 Spark 并行模型的核心：分区是数据的切分，也是任务的切分。

### 4.1 数据在哪儿

Task 拿到的是「RDD + 函数」，数据得靠 `compute` 现算。顺着血缘往上追，落点有四类：

| 情况 | Task 怎么拿到数据 | 典型实现 |
|---|---|---|
| 血缘上的中间分区 | 调父 RDD 的 `iterator`，**现算** | `MapPartitionsRDD.compute` → `firstParent.iterator(split, context)` |
| 叶子，数据已经在 Driver 内存里 | 数据随分区对象一起下发 | `parallelize` → Driver 内存里的数组，切片后进 `ParallelCollectionPartition` |
| 叶子，数据在集群外部 | Executor 现读 | `textFile` → HDFS 上的文件 |
| shuffle 边界的下游 | 不看父 RDD，直接读上游写下的块 | `ShuffledRDD.compute` → `shuffleManager.getReader(...)` |

中间两类其实是同一条链的两端：中间分区一路往上追父分区，最后停在叶子上——
叶子 RDD 的 `compute` 不再往上找，直接把数据取回来。
只是叶子有两种取法：`parallelize` 的数据本来就在 Driver 内存里，
`ParallelCollectionRDD` 把它切成 slice，塞进 `ParallelCollectionPartition.values`
（`ParallelCollectionRDD.scala:31-38`）。分区对象是 Task 的**独立参数**——
调度器造 Task 时单独传进去（`DAGScheduler.scala:1651`），随 Task 一起序列化下发，
不走 `taskBinary` 那条广播（源码注释写得很直白：每个 split 都带着自己那份完整数据，
`ParallelCollectionRDD.scala:89-92`）。所以 `ParallelCollectionRDD.compute`
（`ParallelCollectionRDD.scala:100`）在 Executor 上返回的是**本地那份反序列化后的副本**，
不是 Driver 内存里的原对象；
`textFile` 则是另一回事——`HadoopRDD.compute`（`HadoopRDD.scala:246`）在 Executor 上现读文件。

第四类是唯一的例外——链路在这里不再往上走，而是横向去读上游写下的块：

```scala
override def compute(split: Partition, context: TaskContext): Iterator[(K, C)] = {
  val dep = dependencies.head.asInstanceOf[ShuffleDependency[K, V, C]]
  ...
  SparkEnv.get.shuffleManager.getReader(
    dep.shuffleHandle, split.index, split.index + 1, context, metrics).read()
}
```

`ShuffledRDD.compute`（`ShuffledRDD.scala:102`）**根本不看它的父 RDD**，
而是直接按 `shuffleId` 去取上游 map task 写到本地磁盘或内存的块。
写入的那一端在 `ShuffleMapTask.runTask`（`ShuffleMapTask.scala:82`），落笔在 `:104`：

```scala
dep.shuffleWriterProcessor.write(rdd, dep, mapId, context, partition)
```

这正好接上第 04 篇的 3.7：**shuffle 输出按 `shuffleId` 共享，跟 Stage 对象没关系**。
Task 认的是 `shuffleId + 分区号`，不是血缘。

还有两个常被误当成数据源的东西，方向正好相反：

- **广播变量**——随 Task 下发的一份只读副本，参与计算但不参与分区；
- **累加器**——Task 回传给 Driver 的计数，是结果回传，不是数据输入。

## 五、动手看一次

`spark-demos` 里的 `d1.HelloSpark`（跑法：`./scripts/run.sh demos.d1.HelloSpark`）能一眼看到血缘长什么样：

```scala
val nums = sc.parallelize(1 to 100, 4)      // 4 个分区
val mapped = nums.map(_ * 2).filter(_ % 3 == 0)
println(mapped.toDebugString)               // Action 之前，血缘已经成形
val result = mapped.sum()                   // 这里才真正跑
```

```text
[d1] executor id        = driver
[d1] defaultParallelism = 2
[d1] 分区数(任务量)      = 4
[d1] 血缘（Action 之前就能看到）:
(4) MapPartitionsRDD[2] at filter at HelloSpark.scala:40 []
 |  MapPartitionsRDD[1] at map at HelloSpark.scala:40 []
 |  ParallelCollectionRDD[0] at parallelize at HelloSpark.scala:25 []
[d1] sum = 3366.0
```

这段输出，每个信息都能对上前面几节：

- **血缘在 Action 之前就成形了**——`toDebugString` 只是把 `dependencies` 打印出来，一个字节的数据都没动（惰性）；
- **三个节点是 `MapPartitionsRDD` / `MapPartitionsRDD` / `ParallelCollectionRDD`**：前两个由 `map`、`filter` 造出来，窄依赖、1:1 继承；第三个是 `parallelize` 的叶子（2.2 的窄依赖、2.4 的实现类）；
- **`at filter at HelloSpark.scala:40`** 是 callSite——每个节点都记着自己是在哪一行被造出来的，Spark UI 上显示的就是它；
- **4 个分区、2 个 core**——任务量由分区数决定，并发度由 core 数决定，两个数不是一回事。

> **一句话总结**：RDD 是「不可变的分区集合 + 算子怎么算 + 数据从哪儿来」三件事的打包；
> 有了不可变和血缘，才谈得上惰性、容错和重算。

如果只能带走七句话：

1. **RDD = 分区数组 + 依赖 + `compute`。** 五个属性落到三个可覆写的方法上。
2. **分区里没有数据**，只有序号和长度；数据什么时候被处理，取决于 `compute` 什么时候被调用。
3. **RDD 不是执行计划**：它是数据抽象，执行计划是 DAGScheduler 从血缘上切出来的 Stage/Task DAG。
4. **四种分类视角**：按操作分 Transformation/Action，按依赖分窄/宽，按形态分普通/键值，按实现分 `rdd/` 包里的具体类——源码里没有 `PairRDD` 这个类，键值算子挂在 `PairRDDFunctions` 上。
5. **能力来自不可变和血缘**：并行、惰性、容错、流水线，外加 `persist` / `checkpoint` 给重算的代价封顶。
6. **一个分区一个 Task**，Task 里传的是「RDD + 函数」，数据顺着血缘往上找：中间分区现算、叶子读外部存储、shuffle 边界直接读上游写下的块。
7. **窄依赖不切 Stage，宽依赖切**——这是第 04 篇 Stage 划分的依据，也是下一篇算子篇的起点。

## 参考资料

- [Apache Spark 3.5.10 源码](https://github.com/apache/spark/tree/v3.5.10)——`rdd/RDD.scala`、`rdd/PairRDDFunctions.scala`、`rdd/` 包下的具体实现类、`Partition.scala`、`Partitioner.scala`
- [Job 是怎么来的：一个 Action 如何变成 Job](/posts/2026/12/c4bb4c7d/)——本文的前置：Job / Stage / Task 这条链路
- [RDD 的算子：map 是怎么变成 MapPartitionsRDD 的](/posts/2026/12/d3f8a1c7/)——本文的下一篇：算子怎么改写 RDD
- [spark-demos 实验场](https://github.com/chutian0610/spark-demos)——`d1.HelloSpark`（血缘与分区）、`d6.StageCreation`（Stage 划分）

