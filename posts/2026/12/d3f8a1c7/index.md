# RDD 的算子：map 是怎么变成 MapPartitionsRDD 的


<!--more-->

上一篇把 RDD 的全貌摊开了：定义、五个属性、四个分类视角、五种能力，以及一个分区怎么变成一个 Task。

这一篇往下一层，看**算子怎么改写 RDD**。

具体问题：**`map` 到底做了什么？**

```scala
def map[U: ClassTag](f: T => U): RDD[U] = withScope {
  val cleanF = sc.clean(f)
  new MapPartitionsRDD[U, T](this, (_, _, iter) => iter.map(cleanF))
}
```

三行里没有一个字节的数据被处理过——没有读取、没有计算、没有任何 Task 被创建。但 `map` 确实「加工」了数据。

加工发生在哪里？这一篇把 `map` 拆到源码级，顺着血缘往下看：四个动作 → 它的家族 → 什么时候真正执行 →
闭包的代价 → `MapPartitionsRDD` 接管了什么 → 血缘在内存里长什么样 → 两个能对上的真实调用栈。

| 层次 | 回答的问题 | 核心标识 | 本文对应章节 |
|---|---|---|---|
| **造对象** | `map` / `filter` 各自干了哪几件事？ | `sc.clean`、`MapPartitionsRDD` | 1.1 |
| **家族** | 同一副模板还有哪些变体？ | `mapPartitions`、`mapValues` | 1.2 |
| **时机** | 什么时候真正执行？ | 每次 Action 重算 | 1.3 |
| **代价** | 闭包为什么要清洗？ | `Task not serializable` | 1.4 |
| **接管执行** | 谁决定分区数？谁真正跑函数？ | `getPartitions` / `compute` | 第二章 |
| **血缘结构** | 父子 RDD 的关系存在哪儿？ | `Dependency.getParents` | 第三章 |
| **运行时** | Driver 和 Executor 各自负责什么？ | 两个真实调用栈 | 第四章 |

## 一、map 到底做了什么

### 1.1 三行代码，四个动作

`map` 和 `filter` 是 RDD 里最基础的两个算子，但它们做的事比看起来多。拆开 `map`（`RDD.scala:417`）：

```scala
def map[U: ClassTag](f: T => U): RDD[U] = withScope {
  val cleanF = sc.clean(f)
  new MapPartitionsRDD[U, T](this, (_, _, iter) => iter.map(cleanF))
}
```

| 步骤 | 做什么 | 为什么要有 |
|---|---|---|
| `withScope` | 把新建的 RDD 登记进 `RDDOperationScope` | UI 上能看出这批 RDD 属于哪次操作 |
| `sc.clean(f)` | 调 `ClosureCleaner.clean`（`SparkContext.scala:2668`） | 清理闭包里没真正用到的外部引用，别把整个作用域拖去序列化 |
| `new MapPartitionsRDD(this, ...)` | 把自己登记成父 RDD | 血缘从这一行开始生长 |
| `(_, _, iter) => iter.map(cleanF)` | 把用户函数包进一个 lambda | 这个 lambda 才是最终在 Executor 上跑的东西 |

这四步里，`withScope` 和 `sc.clean` 值得单独看一眼：

- `withScope`（`RDDOperationScope.scala:99`）会一路回溯调用栈找出调用方的方法名，
  把新建的 RDD 挂到 scope 上——scope 决定这批 RDD 在 UI 的血缘视图里算作一次操作。
  至于 `at map at HelloSpark.scala:40` 这种名字，来自的是 RDD 构造时记下的
  `creationSite`（`RDD.scala:1854`），跟 scope 是两回事。
- `sc.clean(f)` 调的是 `ClosureCleaner.clean`（`ClosureCleaner.scala:159`），
  它整理闭包的外层引用，并**当场试序列化一次**。
  这道坎能不能过，取决于闭包捕获的值能不能序列化——细节见第 04 篇 1.3 节。

至于签名里的 `[U: ClassTag]`，那是 Scala 2.12 的类型系统要求：
没有 `ClassTag`，编译器拿不到 `U` 的运行时类型信息，`map` 之后想构造 `Array[U]`
或者做类型匹配就编译不过。Spark 自己大量依赖这个隐式参数。

`filter`（`RDD.scala:434`）的骨架和 `map` 一模一样，只多传了一个参数：

```scala
def filter(f: T => Boolean): RDD[T] = withScope {
  val cleanF = sc.clean(f)
  new MapPartitionsRDD[T, T](
    this,
    (_, _, iter) => iter.filter(cleanF),
    preservesPartitioning = true)
}
```

`preservesPartitioning = true` 不是随手写的：`filter` 不改 key，partitioner 可以沿用；
而 `map` 可能把 key 换掉，所以 `MapPartitionsRDD` 默认把 partitioner 丢掉。

**注意这几行里没有任何一行碰到数据。** `map` 返回的是一个「待执行的计划」，不是结果。

### 1.2 map 的家族：同一副模板的六个变体

看清 `map` 之后再看它的兄弟，会发现它们都是同一副模板：造一个 `MapPartitionsRDD`，
区别只在**作用粒度**和**要不要保留 partitioner**。

| 算子 | 源码位置 | 作用粒度 | 改 key 吗 | partitioner |
|---|---|---|---|---|
| `map` | `RDD.scala:417` | 元素 | 可能改 | 丢弃 |
| `flatMap` | `RDD.scala:426` | 元素，一个变多个 | 可能改 | 丢弃 |
| `filter` | `RDD.scala:434` | 元素 | 不改 | 保留 |
| `mapPartitions` | `RDD.scala:852` | 分区 | 可能改 | 默认丢弃，可显式保留 |
| `mapPartitionsWithIndex` | `RDD.scala:904` | 分区，带分区号 | 可能改 | 默认丢弃 |
| `mapValues` | `PairRDDFunctions.scala:749` | 元素，只改 value | 不改 | 保留 |

粒度从「元素」升到「分区」之后，能做的事就不一样了：
`map` 只能逐个元素地映射，`mapPartitions` 可以一次拿到整个分区的迭代器，
既能做批量计算，也能顺手做「一个分区输出一行」的聚合。
`mapPartitionsWithIndex` 多给一个分区序号，就是 `d3.DebugTarget` 打印 `idx` 的那个 `idx`。

「改不改 key」直接决定 partitioner 的去留。实测（`spark-shell`，`local[2]`，
先 `reduceByKey` 造一个带 `HashPartitioner` 的 RDD）：

```text
grouped-partitioner  = Some(org.apache.spark.HashPartitioner@3)
mapValues-partitioner= Some(org.apache.spark.HashPartitioner@3)
map-partitioner      = None
filter-partitioner   = Some(org.apache.spark.HashPartitioner@3)
```

`mapValues` 保留、`map` 丢弃——因为它改的是 value，key 原样留着。

### 1.3 map 什么时候真正执行

Transformation 阶段只造对象，这是前面反复提到的结论。用一个探针把它量化：
6 个元素、3 个分区，在 `map` 的函数体里打印一行，连着做两次 `sum()`（Action）。

```scala
import org.apache.spark.TaskContext

val rdd = sc.parallelize(1 to 6, 3).map { x =>
  val tc = TaskContext.get()
  println(s"[probe] map-call x=$x  stage=${tc.stageId()}  partition=${tc.partitionId()}")
  x * 7
}

println(s"[probe] sum1=${rdd.sum()}")
println(s"[probe] sum2=${rdd.sum()}")
```

在 `spark-shell --master 'local[2]'` 里跑出来是这样：

```text
[probe] map-call x=3  stage=0  partition=1
[probe] map-call x=1  stage=0  partition=0
[probe] map-call x=2  stage=0  partition=0
[probe] map-call x=4  stage=0  partition=1
[probe] map-call x=5  stage=0  partition=2
[probe] map-call x=6  stage=0  partition=2
[probe] sum1=147.0
[probe] map-call x=1  stage=1  partition=0
[probe] map-call x=2  stage=1  partition=0
[probe] map-call x=3  stage=1  partition=1
[probe] map-call x=4  stage=1  partition=1
[probe] map-call x=5  stage=1  partition=2
[probe] map-call x=6  stage=1  partition=2
[probe] sum2=147.0
```

函数体一共被调用了 **12 次**：6 个元素 × 2 次 Action。
`stage` 那一列交代了这 12 次怎么分的——前 6 行是 stage 0，后 6 行是 stage 1。
两个 stage 对应两个 Job，是两次 `sum()` 各触发的一次，不是同一个 Job 跑了两遍。
`partition` 列顺带把分区划分也露了出来：`(1,2)`、`(3,4)`、`(5,6)`，
分区数还是 3——`map` 不改分区数，1:1 继承。

同一个 stage 内这 6 行的先后顺序是不固定的：`local[2]` 只有两个线程，
三个分区的 task 排队执行，谁先跑完谁先打印。
稳定的是 `partition` 那一列——partition 0 拿到 x=1、2，partition 1 拿到 x=3、4，
partition 2 拿到 x=5、6。

**第二次为什么还要再算一遍**：RDD 存的是「怎么算」，不存「算出来是多少」。
第一次 `sum()` 触发 Job，Task 在 Executor 上把 `map` 跑一遍，得出 147.0；
这个中间结果没有任何地方存下来，用完就丢。
第二次 `sum()` 又是一个新 Job，血缘还在，于是从头再走一遍。

要不要重算是使用者说了算——`cache()` 一下，或者把结果收进变量复用：

```scala
val rdd = sc.parallelize(1 to 6, 3).map(x => heavyComputation(x)).cache()
rdd.sum()   // 算一遍，顺手缓存
rdd.sum()   // 读缓存，不再重算
```

探针里每次都只重算一遍整条血缘，是因为链上全是窄依赖（`map` 是 `OneToOneDependency`），
重算等于把函数再过一遍，很便宜。
链上要是插了 shuffle 就另说——shuffle 的 map 端输出留在 `MapOutputTracker` 里，
下一个 Action 直接拉现成的块，map 端不重算（第 04 篇 3.7 节有实测）。

（血缘字符串长什么样，上一篇用 `d1.HelloSpark` 演示过。）

### 1.4 map 的代价：闭包要跟着 Task 走

用户函数最终要在 Executor 上执行，所以它必须能被序列化过去。
在闭包里抓一个不可序列化的对象，就能看到这条约束长什么样：

```scala
class NotSerializable { val data = Array.fill(1024)(0) }
val captured = new NotSerializable
val mapped = sc.parallelize(1 to 3, 1).map(x => { captured.data.length; x + 1 })
```

```text
org.apache.spark.SparkException: Task not serializable
```

关键在于**抛异常的时机**：`map` 那一行就炸了，Action 还没执行。
抛出点是 `ClosureCleaner.ensureSerializable`（`ClosureCleaner.scala:438`）——
`sc.clean(f)` 默认 `checkSerializable = true`（默认值得在 `SparkContext.scala:2668`，
判断发生在 `:415`），
清理完之后顺手试序列化一次，失败就包成 `SparkException("Task not serializable")`。

真正把 `(RDD, func)` 序列化进 `taskBinary` 是后面的事（`DAGScheduler.scala:1596`），
那里失败会 `abortStage(..., "Task not serializable: ...")`。两个地方都会拦，但先撞上的是前者。

于是有三个实践要点：

- **`clean` 只能救「没用的引用」。** 它的机制是沿着闭包层级往上走，
  把没被真正用到的外部引用置空（`ClosureCleaner.scala:170` 的注释就是这么写的）。
  但你**有意**引用的大对象照样会被序列化过去，一个字都省不掉。
- **不可序列化的闭包在 Driver 侧当场就炸。** 不用等 Task 发出去才发现，
  报错点就在你写 `map` 的那一行。
- **大数据别放进闭包。** 要在算子里用一份大表，用 `broadcast` 把它变成广播变量，
  而不是让每个 Task 都拖一份过去。

## 二、MapPartitionsRDD 接管了三件事

`MapPartitionsRDD`（`MapPartitionsRDD.scala:39`）只有几十行，但它是 RDD 体系里最典型的窄依赖实现：

```scala
override val partitioner =
  if (preservesPartitioning) firstParent[T].partitioner else None

override def getPartitions: Array[Partition] = firstParent[T].partitions

override def compute(split: Partition, context: TaskContext): Iterator[U] =
  f(context, split.index, firstParent[T].iterator(split, context))
```

- `getPartitions` 直接返回父 RDD 的分区——**分区数 1:1 继承**，窄依赖就是这么来的；
- `compute` 才是执行点："拿父分区的迭代器 → 交给 `f` → 返回新迭代器"；
- `partitioner` 取决于 `preservesPartitioning`，也就是第一章里 `filter` 多传的那个参数。

而 `extends RDD[U](prev)` 用的是 RDD 的辅助构造器（`RDD.scala:101`）：

```scala
def this(@transient oneParent: RDD[_]) =
  this(oneParent.context, List(new OneToOneDependency(oneParent)))
```

**血缘从这里开始。** 每建一个 `MapPartitionsRDD`，就多一个 `OneToOneDependency`。

## 三、血缘在内存里长什么样

很多资料把 RDD 的血缘画成一张箭头图，但源码里它是三层结构：

| 层 | 字段 / 方法 | 作用 |
|---|---|---|
| 边 | `RDD.getDependencies`（`RDD.scala:129`） | 这个 RDD 依赖哪些父 RDD |
| 边的映射规则 | `Dependency.getParents(partitionId)` | 父分区编号怎么映射到子分区 |
| 点 | `RDD.partitions`（`RDD.scala:289`） | 本 RDD 有哪些分区 |

`Dependency` 的继承关系在 `Dependency.scala` 里摊开：

```mermaid
classDiagram
    class Dependency {
        +rdd() RDD~T~
    }
    class NarrowDependency {
        +getParents(partitionId) Seq~Int~
    }
    class OneToOneDependency {
        +getParents(id) List
    }
    class RangeDependency {
        +inStart
        +outStart
        +length
    }
    class ShuffleDependency {
        +partitioner
        +serializer
        +keyOrdering
        +aggregator
        +mapSideCombine
    }
    NarrowDependency --> Dependency : 继承
    ShuffleDependency --> Dependency : 继承
    OneToOneDependency --> NarrowDependency : 继承
    RangeDependency --> NarrowDependency : 继承

    note for Dependency "抽象基类：只声明 rdd()"
    note for NarrowDependency "抽象基类：声明 getParents()"
```

`Dependency` 是「边」，`NarrowDependency` 在边上补了一条规则：**子分区从哪些父分区来**。
`ShuffleDependency` 不走这套规则——父分区由 Shuffle 决定。


`OneToOneDependency.getParents` 只有一行：

```scala
override def getParents(partitionId: Int): List[Int] = List(partitionId)
```

**父分区编号原样传给子分区**——这就是"窄依赖"在代码里的全部含义。
`map`、`filter`、`mapPartitions` 造出来的都是 `OneToOneDependency`，
所以它们永远不会把 Stage 切开。真正会切 Stage 的是 `ShuffleDependency`。

### 3.1 三种依赖，三种分区映射

`getParents` 的返回值决定了子分区去哪里取数据。三种依赖的映射规则完全不同：

| 依赖 | 源码位置 | 映射规则 | 典型算子 | 切 Stage |
|---|---|---|---|---|
| `OneToOneDependency` | `Dependency.scala:219` | `List(id)` | `map` / `filter` | 否 |
| `RangeDependency` | `Dependency.scala:233` | `List(id - outStart + inStart)` | `union` | 否 |
| `ShuffleDependency` | `Dependency.scala:78` | 不走 `getParents`，按 key 散列 | `reduceByKey` / `groupByKey` | 是 |

**1:1 —— `OneToOneDependency`**

```mermaid
graph LR
  p0["父分区 0"] -->|"List(0)"| c0["子分区 0"]
  p1["父分区 1"] -->|"List(1)"| c1["子分区 1"]
  p2["父分区 2"] -->|"List(2)"| c2["子分区 2"]
```

每个子分区只认一个同编号的父分区。`map`、`filter` 造出来的都是这种边——
分区数 1:1 继承、可以流水线执行、不会切 Stage，都源于这一行 `List(partitionId)`。

**区间平移 —— `RangeDependency`**

`union` 两个 RDD 时，结果的分区是父分区顺次拼接，但依赖要记清楚「结果里这一段来自哪个父 RDD」：

```mermaid
graph LR
  subgraph RA["父 RDD A（2 个分区）"]
    a0["A 的分区 0"]
    a1["A 的分区 1"]
  end
  subgraph RB["父 RDD B（2 个分区）"]
    b0["B 的分区 0"]
    b1["B 的分区 1"]
  end
  subgraph U["union 结果（4 个分区）"]
    u0["子分区 0"]
    u1["子分区 1"]
    u2["子分区 2"]
    u3["子分区 3"]
  end
  a0 --> u0
  a1 --> u1
  b0 --> u2
  b1 --> u3
```

`UnionRDD.scala:100` 就是这么建的：`new RangeDependency(rdd, 0, pos, rdd.partitions.length)`，
`pos` 就是这个父 RDD 在结果里的起始偏移。查父分区时用 `id - outStart + inStart` 平移回去——
依然是窄依赖，不切 Stage。

**散列 —— `ShuffleDependency`**

shuffle 之后，父子分区之间的连线是**全连接**的——每个 reduce 分区都要从所有 map 分区取数据：

```mermaid
graph LR
  p0["父分区 0"] --> c0["子分区 0"]
  p0 --> c1["子分区 1"]
  p0 --> c2["子分区 2"]
  p1["父分区 1"] --> c0
  p1 --> c1
  p1 --> c2
  p2["父分区 2"] --> c0
  p2 --> c1
  p2 --> c2
```

每个 reduce 任务都得等所有 map 任务写完，才能开始读——这就是 shuffle 天然是 barrier 的原因。

至于每条线上跑的是哪些数据，由 key 决定。默认的 `HashPartitioner` 用
`Utils.nonNegativeMod(key.hashCode, numPartitions)` 定分区
（`Partitioner.scala:117-119`）——不是裸的 `%`，负数哈希会被拉回正数区间；
`null` key 单独归到 0 号分区。落到哪个分区在建依赖时就定死了：

```mermaid
graph LR
  k1["父分区 0 的 k1"] -->|"hash % 3 = 0"| c0["子分区 0"]
  k2["父分区 1 的 k2"] -->|"hash % 3 = 1"| c1["子分区 1"]
  k3["父分区 2 的 k3"] -->|"hash % 3 = 2"| c2["子分区 2"]
```

**连线是全的，每条线上跑的是 key 的 hash 结果。**
一个父分区的不同 key 会散到不同子分区，所以 `ShuffleDependency` 不继承 `NarrowDependency`——
它没有 `getParents`，**这也是 DAGScheduler 唯一会切 Stage 的地方**。

## 四、两个调用栈

光看源码容易产生一种错觉：既然 `map` 里写着 `iter.map(cleanF)`，那它就是在处理数据。
真实调用栈能一眼看出分工——下面两个栈是用 JDWP 断点抓的，
抓法（不装 IDEA，用 `jdb`）见第 02 篇的 4.6 节。

先看被调试的程序（`spark-demos` 仓库里的 `demos.d3.DebugTarget`；
为省篇幅，下面省略了打印线程名的那几行）：

```scala
val conf = new SparkConf().setAppName("d3-debug-target").setMaster("local[2]")
val sc = new SparkContext(conf)

val rdd = sc.parallelize(1 to 20, 4)
val mapped = rdd.mapPartitionsWithIndex { (idx, iter) =>
  iter.map(x => x * 2)
}

// 这一行同时干了三件事：造 RDD #2、造 RDD #3、触发 Action
val sum = mapped.filter(_ > 20).sum()
```

跑起来是 4 个分区、2 个 core，Task 线程名会打出来：

```text
[d3] partition=0 thread=Executor task launch worker for task 0.0 in stage 0.0 (TID 0)
[d3] partition=1 thread=Executor task launch worker for task 1.0 in stage 0.0 (TID 1)
[d3] partition=2 thread=Executor task launch worker for task 2.0 in stage 0.0 (TID 2)
[d3] partition=3 thread=Executor task launch worker for task 3.0 in stage 0.0 (TID 3)
[d3] sum = 310.0
```

在这个程序上分别给 `RDD.map` 和 `MapPartitionsRDD.compute` 下断点，就得到下面两个栈。

### 4.1 Driver 侧：只造对象

```text
[1] org.apache.spark.rdd.RDD.map (RDD.scala:417)
[2] org.apache.spark.rdd.RDD$.numericRDDToDoubleRDDFunctions (RDD.scala:2168)
[3] demos.d3.DebugTarget$.main (DebugTarget.scala:45)
[4] demos.d3.DebugTarget.main
```

线程是 `main`，跑在 Driver 进程里。栈顶 `RDD.map` 里没有任何数据处理，
只有对象创建。

### 4.2 Executor 侧：数据在这里动

```text
[1]  org.apache.spark.rdd.MapPartitionsRDD.compute (MapPartitionsRDD.scala:52)
[2]  org.apache.spark.rdd.RDD.computeOrReadCheckpoint (RDD.scala:367)
[3]  org.apache.spark.rdd.RDD.iterator (RDD.scala:331)
[4]  org.apache.spark.scheduler.ResultTask.runTask (ResultTask.scala:93)
[5]  org.apache.spark.TaskContext.runTaskWithListeners (TaskContext.scala:166)
[6]  org.apache.spark.scheduler.Task.run (Task.scala:141)
[7]  org.apache.spark.executor.Executor$TaskRunner.$anonfun$run$4 (Executor.scala:621)
[8]  org.apache.spark.util.SparkErrorUtils.tryWithSafeFinally (SparkErrorUtils.scala:64)
[12] org.apache.spark.executor.Executor$TaskRunner.run (Executor.scala:624)
[13] java.util.concurrent.ThreadPoolExecutor.runWorker (ThreadPoolExecutor.java:1136)
[15] java.lang.Thread.run (Thread.java:840)
```

（编号保留抓栈时的原样，没有重新编号，所以中间有跳号。）

线程名是 `Executor task launch worker for task 1.0 in stage 0.0`。
从下往上读：线程池 → `TaskRunner` → `Task.run` → `ResultTask.runTask` →
`RDD.iterator` → `computeOrReadCheckpoint` → `MapPartitionsRDD.compute`。

**`RDD.iterator`（`RDD.scala:327`）先看缓存**：命中缓存走 `getOrCompute`，
没命中才走 `computeOrReadCheckpoint` → `compute`。用户函数在这里、也只有在这里被执行。

### 4.3 顺带发现：`sum()` 也会多建一个 RDD

Driver 侧栈的第 2 帧很值得一看。`RDD[Int].sum()` 返回 Double，走的是隐式转换，
而隐式转换内部又调了一次 `map`（定义在 `RDD.scala:2166`，`map` 的调用在 `:2168`——
栈里记的是调用行）：

```scala
implicit def numericRDDToDoubleRDDFunctions[T](rdd: RDD[T])(implicit num: Numeric[T])
  : DoubleRDDFunctions = {
  new DoubleRDDFunctions(rdd.map(x => num.toDouble(x)))
}
```

`sum()` 本体也在 `DoubleRDDFunctions.scala:35`，它并没有自己的聚合逻辑，只是转手给 `fold`：

```scala
class DoubleRDDFunctions(self: RDD[Double]) extends Logging with Serializable {
  def sum(): Double = self.withScope {
    self.fold(0.0)(_ + _)
  }
}
```

`fold`（`RDD.scala:1196`）才是真正干活的地方——`sc.runJob` 在这里被调用：

```scala
def fold(zeroValue: T)(op: (T, T) => T): T = withScope {
  val cleanOp = sc.clean(op)
  val foldPartition = (iter: Iterator[T]) => iter.fold(zeroValue)(cleanOp)
  sc.runJob(this, foldPartition, mergeResult)
  jobResult
}
```

把三段拼起来，`mapped.filter(_ > 20).sum()` 的完整链路是这样：

```mermaid
graph TD
    A["RDD #1<br>mapPartitionsWithIndex<br>MapPartitionsRDD[Int]"]
    B["RDD #2<br>filter(_ > 20)<br>MapPartitionsRDD[Int]"]
    C["RDD #3<br>map(_.toDouble)<br>MapPartitionsRDD[Double]"]
    D["DoubleRDDFunctions.sum()<br>fold(0.0)(_ + _)"]
    E["RDD.fold -> sc.runJob<br>Action 真正发生"]

    A -->|"OneToOneDependency"| B
    B -->|"隐式转换<br>numericRDDToDoubleRDDFunctions<br>RDD.scala:2166"| C
    C --> D
    D --> E
```

**所以是 3 个 RDD，不是 2 个。** 第 3 个是隐式转换里的 `map(_.toDouble)`，
它由隐式转换生成，调用方根本看不见。

这三个节点全是 `OneToOneDependency`（窄依赖），所以仍然在同一个 Stage 里——
这和第 04 篇的 Stage 观测结果（`map / filter / sum` 只有一个 Stage）对得上。

> **一句话总结**：Transformation 阶段只造对象，计算发生在 `compute`，
> 而 `compute` 只在 Executor 的 Task 线程上被调用。

如果只能带走四句话：

1. **`map` / `filter` 只做四件事：挂 scope、清闭包、造 RDD、把用户函数包进 lambda。** 数据一次都没动。
2. **分区数 1:1 继承来自 `getPartitions` 直接返回父分区。** 这就是窄依赖的来源。
3. **血缘 = RDD 节点 + `Dependency` 边。** 边上的 `getParents` 决定父子分区怎么映射。
4. **想知道代码到底在哪跑，看线程名。** Driver 是 `main`，Executor 是 `Executor task launch worker ...`。

## 参考资料

- [Apache Spark 3.5.10 源码](https://github.com/apache/spark/tree/v3.5.10)——`rdd/RDD.scala`、`rdd/MapPartitionsRDD.scala`、`Dependency.scala`
- [RDD 是什么：定义、能力与分类](/posts/2026/12/be93470d/)——本文的前置：RDD 的定义、分类与能力
- [Job 是怎么来的：一个 Action 如何变成 Job](/posts/2026/12/c4bb4c7d/)——Stage 是怎么按依赖切出来的
- [Spark 作业生命周期：从 spark-submit 到 Task 执行](/posts/2026/12/71be9370/)——本文的调用栈与它衔接
- [Spark 源码调试环境：从跑通到打断点](/posts/2026/12/47afd189/)——调试手法，含 4.6 节的 `jdb` 抓栈
- [spark-demos 实验场](https://github.com/chutian0610/spark-demos)——`d3.DebugTarget`（两个调用栈）、`d7.ClosureCleaner`（闭包清洗）

