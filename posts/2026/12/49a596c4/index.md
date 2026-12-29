# Stage 是怎么切出来的：依赖模型与判定规则


<!--more-->

上一篇拆了 `map` 怎么变成 `MapPartitionsRDD`，顺带确认了血缘在内存里长什么样。这一篇接着往调度器里走，问一个具体问题：

**一个 Job 是按什么边界切成 Stage 的？**

关于这个问题，有个流传很广的说法：**分区数变了，就发生 shuffle 了**。

它听起来很顺——分区数变了，数据总得重新分一下嘛。但它经不起检验：这条规则在两个方向上都能找到反例。更麻烦的是，按它推 Stage 划分，推错了都不知道错在哪一步。

这一篇给出真正的判定规则，再用七组实测把它证伪。规则本身很短，难的是知道怎么用它——而它的根据，是 Spark 的依赖模型。

| 层次 | 回答的问题 | 关键 |
|---|---|---|
| **规则** | Stage 按什么切？ | `Stage 数 = ShuffleDependency 个数 + 1` |
| **模型** | 血缘上的边有哪几种？ | 窄依赖 / 宽依赖 |
| **依据** | 调度器怎么找到边界？ | 遍历血缘，遇到就停 |
| **判定** | 某个算子会不会 shuffle？ | 查血缘 / 看语义 |
| **实测** | 「分区数变了就 shuffle」对吗？ | 七组场景，两个方向都错 |

## 一、规则：数 shuffle 边界，不数分区

先给结论：

```
Stage 数 = 血缘里 ShuffleDependency 的个数 + 1
```

一个 Job 末尾永远是一个 `ResultStage`，每遇到一个 shuffle 边界就多一个 `ShuffleMapStage`。所以问题变成：**哪些边算 shuffle 边界？**

### 调度器怎么遍历

规则落到源码上是两段代码的配合。

第一段，`getShuffleDependenciesAndResourceProfiles`（`DAGScheduler.scala:705`）负责找**本 Stage 内的**边界：

```scala
toVisit.dependencies.foreach {
  case shuffleDep: ShuffleDependency[_, _, _] =>
    parents += shuffleDep              // 记下来，这是个边界
  case dependency =>
    waitingForVisit.prepend(dependency.rdd)   // 窄依赖：继续往下走
}
```

遍历是广度优先的。窄依赖的父 RDD 继续进队列，shuffle 依赖则**只记一笔、不再往里走**——因为边界另一侧的数据属于另一个 Stage。

第二段，`getMissingAncestorShuffleDependencies`（`DAGScheduler.scala:668`）负责把**边界之前**的 shuffle 也找出来：

```scala
shuffleDeps.foreach { shuffleDep =>
  if (!shuffleIdToMapStage.contains(shuffleDep.shuffleId)) {
    ancestors.prepend(shuffleDep)
    waitingForVisit.prepend(shuffleDep.rdd)   // 继续往 shuffle 的上游走
  }
}
```

这里跟第一段相反：碰到 shuffle 边界之后**继续往它的上游走**。两段合起来，才能把一条链上所有的边界都数齐。

这两段代码是规则的完整依据。手推 Stage 划分时，就是在纸上走这两段。

```mermaid
graph LR
  R1["R1<br/>parallelize"] -->|"窄依赖"| R2["R2<br/>map"]
  R2 -->|"ShuffleDependency<br/>边界 1"| R3["R3<br/>shuffle 后"]
  R3 -->|"窄依赖"| R4["R4<br/>map"]
  R4 -->|"ShuffleDependency<br/>边界 2"| R5["R5<br/>shuffle 后"]
  R5 -->|"窄依赖"| R6["R6<br/>Action"]
```

数下来 2 个边界，切 2 刀，3 个 Stage：

```mermaid
graph TB
  subgraph S0["Stage 0 · ShuffleMapStage · 4 tasks"]
    direction LR
    T0["Task 0"] --- T1["Task 1"] --- T2["Task 2"] --- T3["Task 3"]
  end
  subgraph S1["Stage 1 · ShuffleMapStage · 4 tasks"]
    direction LR
    T4["Task 4"] --- T5["Task 5"] --- T6["Task 6"] --- T7["Task 7"]
  end
  subgraph S2["Stage 2 · ResultStage · 4 tasks"]
    direction LR
    T8["Task 8"] --- T9["Task 9"] --- T10["Task 10"] --- T11["Task 11"]
  end
  S0 -->|"shuffle 边界 1"| S1
  S1 -->|"shuffle 边界 2"| S2
```

## 二、依赖模型：血缘上的边只有两种

上一节说的「窄依赖」和「shuffle 边界」，不是两个概念——它们是同一件事的两种说法。Spark 把血缘的边抽象成 `Dependency`（`Dependency.scala:39`），只有两个子类。

### 2.1 边只有一个成员

```scala
abstract class Dependency[T] extends Serializable {
  def rdd: RDD[T]
}
```

血缘的边就这么简单：指向父 RDD。除此之外的所有信息，都由子类补充。

### 2.2 窄依赖：getParents 说了算

```scala
abstract class NarrowDependency[T](_rdd: RDD[T]) extends Dependency[T] {
  def getParents(partitionId: Int): Seq[Int]
  override def rdd: RDD[T] = _rdd
}
```

多出来的这个方法回答一个问题：**子 RDD 的第 partitionId 个分区，要从父 RDD 的哪几个分区取数？**

这就是「窄」的定义——**一个子分区只依赖少数几个父分区**。分类不是先定好再套用的：某个依赖算宽还是窄，看它的 `getParents` 会返回几个父分区就行。

### 2.3 五种窄依赖的实现

Spark 里 `NarrowDependency` 有五个具体形态——两个具名类（`OneToOneDependency`、`RangeDependency`），
三个别的实现（`PruneDependency`，以及 `CartesianRDD` / `CoalescedRDD` 里匿名创建的 `NarrowDependency`），
`getParents` 的返回各不相同：

| 实现 | 位置 | `getParents` 返回 | 出现在 |
|---|---|---|---|
| `OneToOneDependency` | `Dependency.scala:219` | `List(partitionId)` | `map` `filter` |
| `RangeDependency` | `Dependency.scala:233` | 按区间平移 | `union` |
| `PruneDependency` | `PartitionPruningRDD.scala:35` | 只保留命中的分区 | 分区裁剪 |
| `CartesianRDD` | `CartesianRDD.scala:81` | 两个父各一个 | `cartesian` |
| `CoalescedRDD` | `CoalescedRDD.scala:104` | 多个父分区 | `coalesce` |

三个值得多看一眼：

**`OneToOneDependency`** 最简单，同号映射：

```scala
override def getParents(partitionId: Int): List[Int] = List(partitionId)
```

**`RangeDependency`** 服务于 `union`。`UnionRDD.getDependencies`（`UnionRDD.scala:96`）把多个父 RDD 的分区首尾拼起来，每个父 RDD 的分区号要平移到自己的区间：

```scala
var pos = 0
for (rdd <- rdds) {
  deps += new RangeDependency(rdd, 0, pos, rdd.partitions.length)
  pos += rdd.partitions.length
}
```

三个参数 `inStart` / `outStart` / `length` 就是「父内起点 / 拼接后起点 / 长度」。于是：

```scala
override def getParents(partitionId: Int): List[Int] = {
  if (partitionId >= outStart && partitionId < outStart + length) {
    List(partitionId - outStart + inStart)
  } else {
    Nil
  }
}
```

**`CartesianRDD`** 一次挂两条边，每条给一个父分区（`CartesianRDD.scala:79`）：

```scala
override def getDependencies: Seq[Dependency[_]] = List(
  new NarrowDependency(rdd1) {
    def getParents(id: Int): Seq[Int] = List(id / numPartitionsInRdd2)
  },
  new NarrowDependency(rdd2) {
    def getParents(id: Int): Seq[Int] = List(id % numPartitionsInRdd2)
  }
)
```

**笛卡尔积没有 shuffle，但一个子分区确实要读两个父分区**——所以「窄依赖」不等于「1:1」。窄的意思是「少数几个」，不是「恰好一个」。

### 2.4 另一类边：ShuffleDependency

`ShuffleDependency`（`Dependency.scala:78`）走的是另一条路：它**没有** `getParents`。

这不是遗漏。shuffle 之后，数据靠 `shuffleId + 分区号` 去 `MapOutputTracker` 查落在哪个 BlockManager 上，父子分区之间不再有编号上的对应关系——`getParents` 无从谈起。

它带的东西也不同：

```scala
class ShuffleDependency[K: ClassTag, V: ClassTag, C: ClassTag](
    @transient _rdd: RDD[K, V, C],
    val partitioner: Partitioner,
    val serializer: Serializer,
    val keyOrdering: Option[Ordering[K]],
    val aggregator: Option[Aggregator[K, V, C]],
    val mapSideCombine: Boolean = false)
```

`partitioner` 决定数据怎么分（`HashPartitioner` 还是 `RangePartitioner`），`aggregator` 是 map 端的预聚合，`mapSideCombine` 决定这次聚合在 map 端做不做——`reduceByKey` 和 `groupByKey` 的区别就落在这个布尔值上。

### 2.5 判定规则表

到这里，宽窄依赖的规则表可以填出来了：

| 依赖类型 | 一个子分区依赖几个父分区 | 宽 / 窄 | 切不切 Stage | 典型来源 |
|---|---|---|---|---|
| `OneToOneDependency` | 1 | 窄 | 不切 | `map` `filter` |
| `RangeDependency` | 0 或 1 | 窄 | 不切 | `union` |
| `PruneDependency` | 1 | 窄 | 不切 | 分区裁剪 |
| `CartesianRDD` | 2 | 窄 | 不切 | `cartesian` |
| `CoalescedRDD` | 多个 | 窄 | 不切 | `coalesce` |
| `ShuffleDependency` | 全部 | 宽 | **切** | `reduceByKey` `join` |

一句话版本：

> **`getParents` 只返回少数几个父分区 → 窄依赖，不切 Stage；shuffle 边 → 宽依赖，切。**

### 2.6 宽窄依赖到底决定了什么

分类本身不是目的，它有两个直接后果。

**一、容错粒度。** 窄依赖的父分区失败，只要重算依赖它的那一个子分区，不必连带重算整个 Stage。宽依赖不行——上游任何一个分区失败，下游都得等。

**二、能不能流水线。** 窄依赖的父分区算完，下游分区就能接着算，不用等上游整个 Stage 跑完。这就是「窄依赖允许 pipelined execution」的含义，也是它不切 Stage 的原因。宽依赖天然是 barrier：所有上游分区就位，下游才能开始。

## 三、怎么判断一个算子会不会 shuffle

规则有了，落到日常还有两个问题：**某个具体算子会不会引入边界？** 以及**不看源码怎么快速判断？**

### 查血缘

最准的办法是直接查：`rdd.dependencies` 里有没有 `ShuffleDependency`。

```scala
def countShuffleDeps(rdd: RDD[_]): Int = {
  rdd.dependencies.map {
    case sd: ShuffleDependency[_, _, _] => 1 + countShuffleDeps(sd.rdd)
    case d: Dependency[_] => countShuffleDeps(d.rdd)
  }.sum
}
```

注意遇到 `ShuffleDependency` 之后**还要继续往它的 `prev` 里走**——一个边界之前可能还藏着别的边界。这正是第一节里那两段代码的分工。

### 看语义

查血缘准，但每次都查太慢。有一个够用的判据：

> **shuffle 的本质是重分布数据——下游分区不再只依赖一个上游分区。**
> 所以问的是：**这个算子要不要按键把数据重新聚到一起？**

要，就 shuffle；不要，就不 shuffle。

| 会引入边界 | 不会引入边界 |
|---|---|
| `reduceByKey` `groupByKey` `aggregateByKey` `combineByKey` | `map` `filter` `flatMap` `mapPartitions` |
| `join`（普通 join）`distinct` `sortBy` | `mapValues` `flatMapValues`（只改 value） |
| `repartition` `coalesce(n, shuffle = true)` | `coalesce(n)`（默认 `shuffle = false`） |

还有两条容易踩的：

- **只改 value 的算子不引入新边界。** `reduceByKey` 已经 shuffle 过了，后面再接 `mapValues`，Stage 数不变。
- **RDD 层的 `groupBy` 一定 shuffle。** `GroupedRDD` 内部就是 `ShuffledRDD`。DataFrame 里 `groupBy` 接 `mapGroups` 有时能靠 map 端预聚合躲开 shuffle，那是 SQL 物理计划层的优化，RDD API 这层躲不掉。

### 落到实践：想少切 Stage，就少造边界

这条规则反过来用才有价值：

- 用 `reduceByKey` 而不是 `groupByKey`——两者 Stage 数一样，但前者有 map 端预聚合，shuffle 的数据量小得多；
- 用 `coalesce(n)` 而不是 `repartition(n)`——同样是把分区数调小，前者不 shuffle。

## 四、七组实测与两个反例

现在用实测把「分区数变了就 shuffle」这个说法拆掉。

探针在 `spark-demos` 的 `d8.StageCutRules` 里。每个场景并排打印三个数：**这条链最终 RDD 的分区数**、**血缘里 `ShuffleDependency` 的个数**、**实测提交了几个 Stage**。

```text
[d8] A coalesce(2)              输出分区数= 2 | 血缘 ShuffleDependency=0 | 实测 Stage 数=1 | StageInfo(0,2,count,List())
[d8] B repartition(2)           输出分区数= 2 | 血缘 ShuffleDependency=1 | 实测 Stage 数=2 | StageInfo(1,4,repartition,List()) + StageInfo(2,2,count,List(1))
[d8] C groupByKey(4)            输出分区数= 4 | 血缘 ShuffleDependency=1 | 实测 Stage 数=2 | StageInfo(3,4,map,List()) + StageInfo(4,4,count,List(3))
[d8] D map+filter               输出分区数= 4 | 血缘 ShuffleDependency=0 | 实测 Stage 数=1 | StageInfo(5,4,count,List())
[d8] E reduceByKey x2           输出分区数= 4 | 血缘 ShuffleDependency=2 | 实测 Stage 数=3 | StageInfo(6,4,map,List()) + StageInfo(7,4,map,List(6)) + StageInfo(8,4,count,List(7))
[d8] F groupBy.mapValues        输出分区数= 4 | 血缘 ShuffleDependency=1 | 实测 Stage 数=2 | StageInfo(9,4,groupBy,List()) + StageInfo(10,4,count,List(9))
[d8] G reduceByKey.mapValues    输出分区数= 4 | 血缘 ShuffleDependency=1 | 实测 Stage 数=2 | StageInfo(11,4,map,List()) + StageInfo(12,4,count,List(11))
```

三列并排看，规则自己就显出来了：**「血缘 ShuffleDependency」+ 1 = 「实测 Stage 数」**，七行全中。

### 反例一：分区数减半，shuffle 却不一定发生

A 和 B 的输入一样（4 个分区），输出分区数也一样（都是 2），但 A 只有 1 个 Stage，B 有 2 个。

差别在算子：

- `coalesce(2)` → `CoalescedRDD.getDependencies`（`CoalescedRDD.scala:104`）返回的是 **`NarrowDependency`**，一个子分区认领多个父分区
- `repartition(2)` → `repartition` 就是 `coalesce(n, shuffle = true)`（`RDD.scala:478`），里面包了 `ShuffledRDD`

`coalesce` 的源码注释写得很直白：

> This results in a narrow dependency, e.g. if you go from 1000 partitions to 100
> partitions, there will not be a shuffle, instead each of the 100 new partitions
> will claim 10 of the current partitions.

「claim」这个词是关键：新分区直接认领多个父分区，数据一个字节都没挪。`CoalescedRDDPartition` 带着 `parentsIndices`，`compute` 里把父分区的迭代器首尾接起来而已。

### 反例二：分区数没变，shuffle 照样发生

C 和 D 的输出分区数都是 4，跟输入一样。C 有 shuffle，D 没有。

`groupByKey(4)` 造了一个 `ShuffledRDD`，血缘里就多了一个 `ShuffleDependency`。而 `map` + `filter` 是 `OneToOneDependency`，血缘干干净净。

所以两个方向都反了：**分区数变了未必有 shuffle，分区数没变也可能有 shuffle。**

### 三条链手推

拿规则推一遍，再对 d8 的输出：

| 链 | 边界在哪 | Stage 数 | Task 数 |
|---|---|---|---|
| `parallelize(4) → map → filter → sum` | 无 | 1 | 4 |
| `parallelize(4) → map(打 key) → reduceByKey → sum` | `reduceByKey` | 2 | 4 + 4 |
| `parallelize(4) → map → reduceByKey → map → reduceByKey → sum` | 两个 `reduceByKey` | 3 | 4 + 4 + 4 |

第三条链就是 E 场景。它还多给了一条信息：每个 `ShuffleMapStage` 的父是它上游那个 `ShuffleMapStage`——E 的输出里 `List(6)`、`List(7)` 就是这条父子链。

每个 Stage 的 Task 数也遵循一条规律：**等于该 Stage 最后一个 RDD 的分区数**。看 B 场景，`StageInfo(1,4,repartition,List())` 是 4 个 task（上游 4 个分区），`StageInfo(2,2,count,List(1))` 是 2 个（`repartition` 之后的分区数）。

## 五、总结

如果只能带走几句话：

1. **`Stage 数 = 血缘里 ShuffleDependency 的个数 + 1`。** 这是唯一的判据，其余说法都是它的推论。
2. **宽窄依赖只有两种边。** `NarrowDependency` 用 `getParents` 说明「一个子分区读哪几个父分区」，`ShuffleDependency` 没有这个方法——shuffle 后父子分区不再有编号对应关系。
3. **窄不等于 1:1。** `union` 要平移编号，`coalesce` 一个子分区认领多个父分区，`cartesian` 一个子分区读两个父分区。窄的意思是「少数几个」。
4. **调度器只做遍历，不做推导。** 窄依赖继续往下走，shuffle 依赖记一笔并停；祖先的边界由 `getMissingAncestorShuffleDependencies` 单独去找。
5. **分区数变没变跟 shuffle 无关。** `coalesce` 减分区数不 shuffle，`groupByKey` 到相同分区数照样 shuffle。
6. **想判断一个算子，问它要不要按键把数据聚到一起。** 要，就 shuffle。
7. **手推的顺序是：标边界 → 数 Stage → 填 Task 数 → 连 parentIds。** 别盯着分区数看。

这套方法在下一次遇到 `join`、`sortBy`、`distinct` 时可以直接套用——它们都在「会引入边界」那一列里。而宽窄依赖的划分，正是这套判据的底层依据：**窄依赖可以流水线、可以只重算一个分区；宽依赖天然是 barrier。**

## 参考资料

- [Apache Spark 3.5.10 源码](https://github.com/apache/spark/tree/v3.5.10)——`Dependency.scala`、`scheduler/DAGScheduler.scala`、`rdd/ShuffledRDD.scala`、`rdd/CoalescedRDD.scala`、`rdd/UnionRDD.scala`、`rdd/CartesianRDD.scala`
- [Job 是怎么来的：一个 Action 如何变成 Job](/posts/2026/12/c4bb4c7d/)——本文的前置：Job 到 Stage 的拆解
- [RDD 是什么：定义、能力与分类](/posts/2026/12/be93470d/)——血缘与依赖的分类视角
- [RDD 的算子：map 是怎么变成 MapPartitionsRDD 的](/posts/2026/12/d3f8a1c7/)——本文的前置：算子怎么改写 RDD
- [spark-demos 实验场](https://github.com/chutian0610/spark-demos)——`d8.StageCutRules`（本文的七组实测）、`d6.StageCreation`（Stage 怎么造出来）

