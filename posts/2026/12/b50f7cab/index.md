# Stage 与 Task 怎么活：三层生命周期、attempt 与失败重试


<!--more-->

上一篇说清了 Stage 按什么切：血缘里有几个 `ShuffleDependency` 就切几刀。
这一篇接着往下走，问一个更细的问题：

**Stage 和 Task 造出来之后，在运行过程中是怎么活的？**

具体到三件事：

- 一个 Job 提交下去，Stage 和 Task 是按什么顺序出现的？
- 一个 task 抛了异常，接下来重跑的是**那一个分区**，还是**整个 Stage**？
- 为什么同样写「重试」，在 `local` 模式下和在集群里行为不一样？

第三个问题最反直觉。实测下来，`local[2]` 下 task 失败一次，整个 Stage 直接挂掉，
中间**根本没有重试**——原因是一个硬编码的常量，跟 `spark.task.maxFailures` 无关。

| 层次 | 回答的问题 | 关键标识 | 本文对应章节 |
|---|---|---|---|
| **对象** | Stage 是个什么东西？带哪些字段？ | `Stage` / `ResultStage` / `ShuffleMapStage` | 第一章 |
| **时序** | Job、Stage、Task 按什么顺序出现？ | `submitStage` / `submitMissingTasks` | 第二、三章 |
| **失败** | 重跑一个分区还是整个 Stage？ | `taskAttempt` / `stageAttempt` | 第四章 |

## 一、Stage 是什么

### 1.1 类注释把话说完了

`Stage.scala:28-29` 的类注释：

> A stage is a set of parallel tasks all computing the same function that need to run as part
> of a Spark job, where all the tasks have the same shuffle dependencies.

三个要点：**一组并行 task**、**算同一个函数**、**共享同一份 shuffle 依赖**。

最后一条正是「Stage 按 shuffle 边界切」在对象层面的原因：
调度器按「同一个 Stage 里的 task 必须有相同的 shuffle 依赖」这条约束给 task 分组，
分出来的组就是 Stage。

### 1.2 字段

`Stage.scala:56` 的构造参数就是全部家当：

| 字段 | 含义 |
|---|---|
| `id` | Stage 的全局 id，自底向上递增，父 Stage 更小 |
| `rdd` | 这个 Stage 算的是哪个 RDD |
| `numTasks` | 这个 Stage 有几个 task |
| `parents` | 父 Stage 列表——也就是血缘里的 shuffle 边界 |
| `firstJobId` | 第一个用到它的 Job，FIFO 调度用 |
| `callSite` | 用户代码里的位置 |
| `resourceProfileId` | 资源档位，多资源集群用 |

构造完还有几个可变字段：

| 字段 | 位置 | 作用 |
|---|---|---|
| `numPartitions` | `Stage.scala:66` | `rdd.partitions.length` |
| `jobIds` | `Stage.scala:69` | 用过这个 Stage 的 Job 集合——并发 Job 可以共用同一个 Stage |
| `nextAttemptId` | `Stage.scala:72` | 下一次 attempt 用几号 |
| `name` | `Stage.scala:75` | `callSite.shortForm`，UI 上那个名字 |
| `details` | `Stage.scala:76` | `callSite.longForm`，UI 上那条调用栈 |
| `_latestInfo` | `Stage.scala:84` | 最近一次 attempt 的 `StageInfo`，给 listener 用 |
| `failedAttemptIds` | `Stage.scala:93` | 已经失败过的 attempt id 集合，防止无限重试 |

`name` 和 `details` 都从 `callSite` 派生，这是下一节那个现象的根因。

### 1.3 两个子类，`numTasks` 的来路不同

```scala
// ResultStage.scala:39
extends Stage(id, rdd, partitions.length, parents, firstJobId, callSite, resourceProfileId)

// ShuffleMapStage.scala:47
extends Stage(id, rdd, numTasks, parents, firstJobId, callSite, resourceProfileId)
```

- `ResultStage` 自己带一个 `partitions: Array[Int]`（`ResultStage.scala:34`）——
  **要算哪几个分区**，`numTasks` 就是这个数组的长度；
- `ShuffleMapStage` 的 `numTasks` 是 map 端 RDD 的分区数。

差别有实测后果，见 2.3。

`ShuffleMapStage` 还多两个字段：`shuffleDep`（这个 Stage 写的是哪一次 shuffle 的输出）
和 `pendingPartitions`（`ShuffleMapStage.scala:60`，还没算出来的分区号）。
以及一个判定方法：

```scala
// ShuffleMapStage.scala:88-89
def numAvailableOutputs: Int = mapOutputTrackerMaster.getNumAvailableOutputs(shuffleDep.shuffleId)
def isAvailable: Boolean = numAvailableOutputs == numPartitions
```

——「这个 Stage 的 map 输出是不是都齐了」。这是下游 Stage 能不能开跑的判据。

## 二、三层嵌套

### 2.1 时间线

一次 Action 跑完，时间线是三层的：

```mermaid
sequenceDiagram
    participant J as Job
    participant S as Stage
    participant T as Task
    J->>S: Stage 提交<br/>attempt / tasks / parents / 调用栈
    S->>T: Task 起 (partition 0)
    S->>T: Task 起 (partition 1)
    T-->>S: Task 止 Success
    T-->>S: Task 止 Success
    S-->>J: Stage 完成
```

探针在 `spark-demos` 的 `d9.StageLifecycle` 里（跑法：`./scripts/run.sh demos.d9.StageLifecycle`），
用 `SparkListener` 抓结构化事件，不翻日志。
场景 A 是一条 `parallelize(8, 4) → map → reduceByKey → count` 的链，实测：

```text
[d9] >> Job 0 提交 | stageIds=0,1
[d9] >> Stage 0 提交 | attempt=0 | tasks=4 | parents= | 调用栈=3 帧(首帧 org.apache.spark.rdd.RDD.map)
[d9]    >> Task 起 | stage=0 stageAttempt=0 | partition=0 taskAttempt=0
[d9]    << Task 止 | stage=0 stageAttempt=0 | partition=0 taskAttempt=0 | reason=Success | 49ms
[d9]    << Task 止 | stage=0 stageAttempt=0 | partition=1 taskAttempt=0 | reason=Success | 49ms
[d9]    << Task 止 | stage=0 stageAttempt=0 | partition=2 taskAttempt=0 | reason=Success | 11ms
[d9]    << Task 止 | stage=0 stageAttempt=0 | partition=3 taskAttempt=0 | reason=Success | 10ms
[d9] << Stage 0 完成 | attempt=0 | tasks=4
[d9] >> Stage 1 提交 | attempt=0 | tasks=4 | parents=0 | 调用栈=3 帧(首帧 org.apache.spark.rdd.RDD.count)
[d9]    >> Task 起 | stage=1 stageAttempt=0 | partition=0 taskAttempt=0
[d9]    << Task 止 | stage=1 stageAttempt=0 | partition=0 taskAttempt=0 | reason=Success | 28ms
[d9]    << Task 止 | stage=1 stageAttempt=0 | partition=1 taskAttempt=0 | reason=Success | 29ms
[d9]    << Task 止 | stage=1 stageAttempt=0 | partition=2 taskAttempt=0 | reason=Success | 10ms
[d9]    << Task 止 | stage=1 stageAttempt=0 | partition=3 taskAttempt=0 | reason=Success | 3ms
[d9] << Stage 1 完成 | attempt=0 | tasks=4
```

三件事直接读得出来：

- **两个 Stage 是串行的**——Stage 0 全部完成之后 Stage 1 才提交。
  串起来的机制是 `submitStage` 里的 `waitingStages`（`DAGScheduler.scala:1392`）；
- **Stage 一提交就带四个字段**：`attempt` / `tasks` / `parents` / 调用栈帧数；
- **`parents=0`**——Stage 1 的父 Stage 是 Stage 0，这就是血缘里那个 shuffle 边界。

### 2.2 两种 Stage 的调用栈不一样

上面两行的「首帧」是关键：

| Stage | 类型 | 首帧 | 为什么 |
|---|---|---|---|
| Stage 0 | `ShuffleMapStage` | `RDD.map` | 它的 RDD 是 `map` 造的，callSite 记的是**造 RDD 的那一行** |
| Stage 1 | `ResultStage` | `RDD.count` | 它的 callSite 记的是**调 Action 的那一行** |

差别就写在两个建 Stage 的地方。

`ShuffleMapStage` 的 callSite 是**从 RDD 上取的**（`DAGScheduler.scala:518-520`）：

```scala
val stage = new ShuffleMapStage(
  id, rdd, numTasks, parents, jobId, rdd.creationSite, shuffleDep, mapOutputTracker,
  resourceProfile.id)
```

`rdd.creationSite` 是什么？每个 RDD 出生时就把「我是在哪一行被造出来的」记下来了
（`RDD.scala:1854`）：

```scala
@transient private[spark] val creationSite = sc.getCallSite()
```

`ResultStage` 的 callSite 则是**从 Job 一路传下来的**（`DAGScheduler.scala:649-650`）：

```scala
val stage = new ResultStage(id, rdd, func, partitions, parents, jobId,
  callSite, resourceProfile.id)
```

这个 `callSite` 由 `submitJob` 塞进 `JobSubmitted` 事件（`DAGScheduler.scala:957`），
再由 `handleJobSubmitted` 交给 `createResultStage`（`DAGScheduler.scala:1290`）。
它的源头是 `SparkContext.runJob` 里那句 `getCallSite()`——
也就是**用户代码里调 Action 的那一行**。

两段代码并排看，差别一目了然：

| | callSite 从哪来 | 指向用户代码的哪一行 |
|---|---|---|
| `ShuffleMapStage` | `rdd.creationSite` | 造这个 RDD 的那一行（`map`） |
| `ResultStage` | Job 传下来的 `callSite` | 调 Action 的那一行（`count`） |

`Stage.scala:53-54` 的参数注释写明了这条规则：

> Location in the user program associated with this stage: either where the target
> RDD was created, for a shuffle map stage, or where the action for a result stage was called.

所以同一个 Job 里，UI 上两个 Stage 显示不同的行号，不是显示错乱，是两种 Stage 本来就
指向用户代码里的不同位置。

### 2.3 Task 数不是 RDD 的分区数

场景 C 用 `base.first()`。RDD 有 4 个分区，实测：

```text
[d9] >> Job 2 提交 | stageIds=3
[d9] >> Stage 3 提交 | attempt=0 | tasks=1 | parents= | 调用栈=3 帧(首帧 org.apache.spark.rdd.RDD.first)
[d9]    >> Task 起 | stage=3 stageAttempt=0 | partition=0 taskAttempt=0
[d9]    << Task 止 | stage=3 stageAttempt=0 | partition=0 taskAttempt=0 | reason=Success | 3ms
[d9] << Stage 3 完成 | attempt=0 | tasks=1
[d9] first() = 1
```

`tasks=1`。因为 `first()` 走 `take(1)`（`RDD.scala:1505`），只提交第 0 个分区，
`ResultStage.partitions` 里只有一个元素。

所以准确的说法是：**Task 数 = 这个 Stage 要算的分区数**。
大部分时候它等于 RDD 的分区数，`first` / `lookup` / `take` 这类动作是例外。

## 三、Task 是怎么造出来的

`DAGScheduler.submitMissingTasks`（`DAGScheduler.scala:1482`）是 Task 的工厂。三步。

**① 算要算哪些分区**（`DAGScheduler.scala:1516`）

```scala
val partitionsToCompute: Seq[Int] = stage.findMissingPartitions()
```

两个子类的问法不同：

- `ResultStage.findMissingPartitions()`（`ResultStage.scala:62`）——
  `(0 until job.numPartitions).filter(id => !job.finished(id))`；
- `ShuffleMapStage.findMissingPartitions()`（`ShuffleMapStage.scala:92`）——
  问 `MapOutputTracker` 要还差哪些分区的输出。

**② 算 Stage 的一次 attempt**（`DAGScheduler.scala:1569`）

```scala
stage.makeNewStageAttempt(partitionsToCompute.size, taskIdToLocations.values.toSeq)
```

`makeNewStageAttempt`（`Stage.scala:100`）新建一个 `StageInfo`，并把 `nextAttemptId` 加一。

所以 **Stage 的 attempt 是每次提交算出来的，不是失败才加**——
一个 Stage 对象被重新提交一次，它的 attempt 就 +1，哪怕上一次跑得完全正常。

**③ 造 Task**（`DAGScheduler.scala:1630`）

```scala
val tasks: Seq[Task[_]] = try {
  stage match {
    case stage: ShuffleMapStage =>
      partitionsToCompute.map { id => new ShuffleMapTask(...) }
    case stage: ResultStage =>
      partitionsToCompute.map { id => new ResultTask(...) }
  }
}
```

Task 需要的字节在 `DAGScheduler.scala:1596` 打包成一份广播下去：

```scala
taskBinaryBytes = stage match {
  case stage: ShuffleMapStage =>
    closureSerializer.serialize((stage.rdd, stage.shuffleDep): AnyRef)
  case stage: ResultStage =>
    closureSerializer.serialize((stage.rdd, stage.func): AnyRef)
}
```

——`ShuffleMapStage` 带的是 shuffle 依赖，`ResultStage` 带的是 Action 函数。
**Task 的类型由「这个 Stage 是哪一种」决定**，不是由算子决定的。

## 四、失败与重试：两种 attempt

### 4.1 task 级重试（实测）

场景 B：分区 2 的 task 第一次抛异常、第二次成功。实测：

```text
[d9]    << Task 止 | stage=2 stageAttempt=0 | partition=2 taskAttempt=0 | reason=ExceptionFailure | 10ms
[d9]    >> Task 起 | stage=2 stageAttempt=0 | partition=2 taskAttempt=1
[d9]    << Task 止 | stage=2 stageAttempt=0 | partition=2 taskAttempt=1 | reason=Success | 1ms
[d9] << Stage 2 完成 | attempt=0 | tasks=4
```

**`taskAttempt` 从 0 变成 1，`stageAttempt` 始终是 0。**
普通 task 失败只重跑那一个分区，在同一个 Stage attempt 内解决。

机制在 `TaskSetManager.taskFailed`（`TaskSetManager.scala:979`）：

```scala
numFailures(index) += 1
if (numFailures(index) >= maxTaskFailures) {
  abort(...)
  return
}
...
addPendingTask(index)   // 重新入队，等着重跑
```

两个计数器在这里就分开了：

| | 谁在加 | 什么时候加 | 后果 |
|---|---|---|---|
| `taskAttempt` | `TaskInfo` | 同一个 task 重跑 | 只重跑这一个分区 |
| `stageAttempt` | `StageInfo` | 整个 Stage 重来 | 全部 task 重跑 |

### 4.2 Stage 级重试（实测）

`stageAttempt` 什么时候才 +1？**下游拉不到上游数据的时候**。

reduce task 去 fetch map 端写下的输出，如果那个 BlockManager 已经没了，就是 `FetchFailed`。
这时上游 map 端的输出已经不完整，只能把上游 Stage 重新提交一次。
源码路径在 `DAGScheduler.handleTaskFailure` 的 `FetchFailure` 分支：
把 `failedStage` 和 `mapStage` 一起加进 `failedStages`（`DAGScheduler.scala:2060-2062`），
等 `ResubmitFailedStages` 事件把整个 Stage 重新提交一次——那时
`makeNewStageAttempt` 才把 `stageAttempt` 加一。

**怎么造出来**：起一个真的集群（standalone master + worker），driver 用 client 模式连上去，
在第一个 map task 跑完时把它的 executor 杀掉——那份已经写好的 shuffle 输出随之消失。
探针是 `spark-demos` 的 `d10.StageRetry`。

实测（8 个分区、4 个 executor）：

```text
[d10] >> Stage 0 提交 | attempt=0 | tasks=8 | parents=
[d10] >>> 杀掉 executor 2（它上面写好的 shuffle 输出会一起消失）
[d10] << Stage 0 完成 | attempt=0 | tasks=8
[d10] >> Stage 1 提交 | attempt=0 | tasks=8 | parents=0
[d10]    << Task 止 | stage=1 stageAttempt=0 | partition=1 | executor=3 | reason=FetchFailed
[d10]    << Task 止 | stage=1 stageAttempt=0 | partition=0 | executor=1 | reason=FetchFailed
[d10] >> Stage 0 提交 | attempt=1 | tasks=3 | parents=
[d10] << Stage 0 完成 | attempt=1 | tasks=3
[d10] >> Stage 1 提交 | attempt=1 | tasks=2 | parents=0
[d10] count = 2
```

两个数字值得看：

- **Stage 0 的 attempt 从 0 变成 1**——这就是 Stage 级重试；
- **重试时 task 数从 8 变成 3**——不是整个 Stage 重跑，
  只有「输出没了」的那几个分区要重算（这次正好是被杀的 executor 处理过的 3 个）。
  下游的 ResultStage 也一样，只补「还没成功的那几个 task」（8 → 2）。

机制在 `submitMissingTasks`（`DAGScheduler.scala:1516`）：

```scala
val partitionsToCompute: Seq[Int] = stage.findMissingPartitions()
```

- `ShuffleMapStage.findMissingPartitions()`（`ShuffleMapStage.scala:92`）问 `MapOutputTracker`
  要「还差哪些分区的输出」——被杀的 executor 上那几份已经注销了；
- `ResultStage.findMissingPartitions()`（`ResultStage.scala:62`）看 `JobWaiter` 里哪些 task 已经成功。

而 `makeNewStageAttempt`（`DAGScheduler.scala:1569`）传的是 `partitionsToCompute.size`，
所以 `StageInfo.numTasks` 记的是「这次要算几个」，不是 Stage 的总分区数。

### 4.3 重试上限：local 模式是 1

场景 D 是对照组，把 master 换成 `local[2]`（没有第二个数字）。同样的代码，实测：

```text
[d9]    << Task 止 | stage=0 stageAttempt=0 | partition=2 taskAttempt=0 | reason=ExceptionFailure | 3ms
[d9] << Stage 0 完成 | attempt=0 | tasks=4
[d9] 观察点：异常直接抛给 Driver，Stage 没重试 ——
[d9]         Job aborted due to stage failure: Task 2 in stage 0.0 failed 1 times,
```

**task 失败一次，Stage 直接挂掉，中间没有重试。**

原因在 `SparkContext`：

```scala
// SparkContext.scala:3109
val MAX_LOCAL_TASK_FAILURES = 1

// SparkContext.scala:3139 —— local[N]
val scheduler = new TaskSchedulerImpl(sc, MAX_LOCAL_TASK_FAILURES, isLocal = true)

// SparkContext.scala:3150 —— local[N, M]
val scheduler = new TaskSchedulerImpl(sc, maxFailures.toInt, isLocal = true)
```

于是三种 master 的重试上限来源完全不同：

| master | 重试上限来自 | 默认值 |
|---|---|---|
| `local[N]` | 硬编码的 `MAX_LOCAL_TASK_FAILURES` | **1**（失败一次就挂） |
| `local[N, M]` | master 串里的 M | M |
| `spark://…` 等集群模式 | 配置 `spark.task.maxFailures` | 4 |

**local 模式下 `spark.task.maxFailures` 是不生效的。**
写 local 模式的容错测试，不写第二个数字就等于「不许重试」。
（场景 B 之所以能重试成功，用的就是 `local[2, 4]`。）

这件事在 `local` 上很容易被误判成 bug：作业在集群里能自愈，在本地一跑就整片失败。
反过来也成立——在 `local` 下测通了，不代表集群里的重试次数够用。

## 五、总结

如果只能带走几句话：

1. **三层嵌套，一个 Stage 是个容器。** Stage 是「一组算同一个函数、共享同一份 shuffle 依赖的并行 task」。
   它一提交就带 attempt / tasks / parents / 调用栈四个字段。
2. **Task 数 = 这个 Stage 要算的分区数**，不等于 RDD 的分区数。`first()` 只提交一个分区，
   所以 `tasks=1`。
3. **两种 Stage 的调用栈指向不同位置。** `ShuffleMapStage` 记造 RDD 的那一行，
   `ResultStage` 记调 Action 的那一行。
4. **两种 attempt 别搞混。** `taskAttempt` 加一 = 重跑一个分区；`stageAttempt` 加一 = 整个 Stage 重跑。
   普通 task 失败走前者；只有 `FetchFailed` 才走后者——而且重跑的是**缺的那几个分区**，不是全部。
5. **Stage 的 attempt 是提交时算的**，不是失败才加——同一个 Stage 对象被重新提交一次就 +1。
6. **local 模式的重试上限是硬编码的 1。** `local[N, M]` 的 M 才是重试次数；
   集群模式才用 `spark.task.maxFailures`（默认 4）。

> **一句话总结**：Stage 决定「切在哪、算几个分区」，Task 决定「算哪个分区、第几次尝试」；
> 失败时先在 Stage 内部重试那个分区，实在拿不到上游数据才整个 Stage 重来。

## 参考资料

- [Apache Spark 3.5.10 源码](https://github.com/apache/spark/tree/v3.5.10)——`scheduler/Stage.scala`、`scheduler/ResultStage.scala`、`scheduler/ShuffleMapStage.scala`、`scheduler/DAGScheduler.scala`、`scheduler/TaskSetManager.scala`、`scheduler/StageInfo.scala`、`SparkContext.scala`
- [Stage 是怎么切出来的：依赖模型与判定规则](/posts/2026/12/49a596c4/)——本文的前置：Stage 按什么切
- [Job 是怎么来的：一个 Action 如何变成 Job](/posts/2026/12/c4bb4c7d/)——Stage 的父 Stage 顺序、callSite 与 Stage 名字
- [spark-demos 实验场](https://github.com/chutian0610/spark-demos)——`d9.StageLifecycle`（task 级重试）、`d10.StageRetry`（Stage 级重试，需要真集群）、`d6.StageCreation`（Stage 怎么造出来）

