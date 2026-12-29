# DAGScheduler 怎么调度：一个 Action 之后的线程、Stage 状态机与失败重试


<!--more-->

上一篇讲完了 Stage 与 Task 这两个对象怎么活：谁被造出来、谁在跑、失败了重跑什么。

这一篇往上走一层，看**决定这一切的那个类**——`DAGScheduler`。

一行 `count()` 之后，Driver 上发生了什么？

- 用户代码提交完 Action 之后，在等什么？
- 调度器在那段时间里做了什么？
- 两个 Stage 谁先谁后，是谁定的？
- 失败了，是重跑一个 task、一个 Stage，还是整个 Job？

最后一个问题要留神：「失败」在 Spark 里有三种，
它们分别落在**三个不同的层**上，重试粒度完全不一样。

本文的证据有三条线：调度器自己的决策日志、SparkListener 的事件时间线，
以及两个线程的实时栈。日志和时间线是确定的；抓栈只用来回答「此刻是哪个线程」。

| 层次 | 回答的问题 | 关键标识 | 本文对应章节 |
|---|---|---|---|
| **线程模型** | 调度器怎么接收指令？ | `EventLoop` / `doOnReceive` | 第一章 |
| **状态模型** | 调度状态存在哪、谁能改？ | 十张表 + 单写者 | 第二章 |
| **Stage 状态机** | 谁先谁后、谁在等？ | `waitingStages` / `submitStage` | 第三章 |
| **一个 Job 的链路** | 从受理到收尾逐拍是什么？ | `handleJobSubmitted` → `handleTaskCompletion` | 第四章 |
| **失败分层** | 失败在哪一级重试？ | FetchFailed vs ExecutorLost | 第五章 |

## 一、DAGScheduler 只有一根线程

### 1.1 EventLoop 的骨架

`util/EventLoop.scala:34` 的抽象类只做三件事：一个阻塞队列、一个线程、一个死循环。

```scala
private[spark] abstract class EventLoop[E](name: String) extends Logging {

  private val eventQueue: BlockingQueue[E] = new LinkedBlockingDeque[E]()
  ...
  private[spark] val eventThread = new Thread(name) {
    setDaemon(true)

    override def run(): Unit = {
      try {
        while (!stopped.get) {
          val event = eventQueue.take()      // 取一个事件
          try {
            onReceive(event)                 // 处理它
          } catch {
            case NonFatal(e) => onError(e)
          }
        }
      } catch { ... }
    }
  }
```

线程名就是构造参数。DAGScheduler 的那个叫 **dag-scheduler-event-loop**
（`DAGScheduler.scala:3026`：`extends EventLoop[DAGSchedulerEvent]("dag-scheduler-event-loop")`）。

关键在于：**只有这个线程会调用 `onReceive`**。
别的地方想改调度状态，只能发事件、排队。

### 1.2 事件就是它的指令集

`DAGSchedulerEventProcessLoop.doOnReceive`（`DAGScheduler.scala:3042`）是一张 match 表：

```scala
private def doOnReceive(event: DAGSchedulerEvent): Unit = event match {
  case JobSubmitted(jobId, rdd, func, partitions, callSite, listener, artifacts, properties) =>
    dagScheduler.handleJobSubmitted(jobId, rdd, func, partitions, callSite, listener, artifacts,
      properties)
  case MapStageSubmitted(...) => dagScheduler.handleMapStageSubmitted(...)
  case StageCancelled(...)    => dagScheduler.handleStageCancellation(...)
  case JobCancelled(...)      => dagScheduler.handleJobCancellation(...)
  case ExecutorAdded(...)     => dagScheduler.handleExecutorAdded(...)
  case ExecutorLost(...)      => dagScheduler.handleExecutorLost(...)
  case BeginEvent(task, taskInfo) => dagScheduler.handleBeginEvent(task, taskInfo)
  ...
}
```

这就是 DAGScheduler 的「指令集」：所有能改变它状态的事都是一张事件，
处理函数只有一个入口。

### 1.3 实测：每条决策都出自同一根线程

把 DAGScheduler 的 INFO 日志挂一个 appender 拦下来，连打这条日志的线程名一起记。
一次两 Stage 的作业，截到 17 条：

```text
[d11]   01  scheduler  Got job 0 (count at SchedulerTrace.scala:249) with 4 output partitions
[d11]   02  scheduler  Final stage: ResultStage 1 (count at SchedulerTrace.scala:249)
[d11]   03  scheduler  Parents of final stage: List(ShuffleMapStage 0)
[d11]   04  scheduler  Missing parents: List(ShuffleMapStage 0)
[d11]   05  scheduler  Submitting ShuffleMapStage 0 ..., which has no missing parents
...
[d11]   16  scheduler  Job 0 is finished. Cancelling potential speculative or zombie tasks
[d11]   17  user       Job 0 finished: count at SchedulerTrace.scala:249, took 0.544544 s
```

16 条 `scheduler`、1 条 `user`。最后那条是 `DAGScheduler.runJob` 打的
（`DAGScheduler.scala:989`），它跑在用户线程上——除此之外，
**所有会改变调度状态的动作，都发生在 `dag-scheduler-event-loop` 这一根线程上**。

这比读代码得出的结论强一层：日志是调度器自己写的，
谁打的这条日志，就是谁做的这个决策。

## 二、它的全部状态，就在这十张表里

DAGScheduler 看着大，但它的可变状态其实就十张表，全在类顶部（`DAGScheduler.scala:149-196`）：

| 状态 | 位置 | 记什么 |
|---|---|---|
| `stageIdToStage` | `:150` | Stage id → Stage 对象 |
| `jobIdToStageIds` | `:149` | Job id → 它用到的 Stage id 集合 |
| `jobIdToActiveJob` | `:158` | Job id → ActiveJob（含 resultHandler） |
| `activeJobs` | `:169` | 还没结束的 Job 集合 |
| `shuffleIdToMapStage` | `:157` | shuffle id → 产出它的 ShuffleMapStage |
| `waitingStages` | `:161` | 父 Stage 没跑完、只能干等的 Stage |
| `runningStages` | `:164` | 正在跑的 Stage |
| `failedStages` | `:167` | 失败待重跑的 Stage |
| `cacheLocs` | `:181` | 每个 RDD 的分区缓存在哪些节点 |
| `executorFailureEpoch` | `:196` | Executor 挂掉时的 epoch |

把它们放在一起看，DAGScheduler 的职责就清楚了：**它是一台状态机**，
输入是事件，输出是「哪些 Stage 该跑、哪些该等」这个决定。

这些表的写入口只有一个——`dag-scheduler-event-loop`。
别的线程要改，只能发一张事件排队进去。

有一处例外值得留意：`cacheLocs` 自己带了一把 `synchronized`（`DAGScheduler.scala:433`、`:452`），
注释里写的是 SPARK-4454 的历史遗留。但它的所有访问点
（`:764`、`:1158`、`:1327`、`:2517`、`:2968`）都在调度器线程上——
这把锁是保险，不是必需。

把这些部件拼起来，是这样一个形状：

```mermaid
classDiagram
    class DAGScheduler {
        -HashMap~Int,Stage~ stageIdToStage
        -HashMap~Int,ActiveJob~ jobIdToActiveJob
        -HashSet~Stage~ waitingStages
        -HashSet~Stage~ runningStages
        -HashSet~Stage~ failedStages
        -HashMap~Int,ShuffleMapStage~ shuffleIdToMapStage
        +submitJob() JobWaiter
        +submitMapStage()
        +cancelJob()
        -handleJobSubmitted()
        -submitStage()
        -submitMissingTasks()
        -handleTaskCompletion()
    }
    class DAGSchedulerEventProcessLoop {
        -doOnReceive()
    }
    class EventLoop {
        -BlockingQueue eventQueue
        -Thread eventThread
        -onReceive()
    }
    class TaskScheduler {
        +submitTasks(TaskSet)
    }
    class JobWaiter {
        -Promise jobPromise
        +taskSucceeded()
        +jobFailed()
    }
    DAGSchedulerEventProcessLoop --> EventLoop : 继承
    DAGScheduler --> DAGSchedulerEventProcessLoop : post 事件
    DAGScheduler --> TaskScheduler : 交 TaskSet
    DAGScheduler --> JobWaiter : 兑现 Promise
    note for EventLoop "只有这个线程会调用 onReceive"
```

`DAGSchedulerEventProcessLoop` 是 `EventLoop` 的子类（`DAGScheduler.scala:3025`），
`TaskScheduler` 是接口。

三个出口值得盯着看：

- **往上**：`DAGScheduler` 只往事件队列里 `post` 事件，队列是唯一的入口；
- **往右**：TaskSet 交给 `TaskScheduler`，从这一刻起 task 的生死就不归它管了；
- **往左**：用户线程等的是 `JobWaiter` 里的那个 Promise，调度器兑现它，Action 才返回。

## 三、Stage 的三态：waiting / running / finished

### 3.1 状态机只有三个出口

一个 Stage 的一生，用三个集合就能描述完：`waitingStages`、`runningStages`、`failedStages`。
它们之间的转移全部发生在 `submitStage`（`DAGScheduler.scala:1392`）里：

```scala
private def submitStage(stage: Stage): Unit = {
  val jobId = activeJobForStage(stage)
  if (jobId.isDefined) {
    if (!waitingStages(stage) && !runningStages(stage) && !failedStages(stage)) {
      if (stage.getNextAttemptId >= maxStageAttempts) {
        abortStage(stage, reason, None)          // 出口一：放弃
      } else {
        val missing = getMissingParentStages(stage).sortBy(_.id)
        if (missing.isEmpty) {
          submitMissingTasks(stage, jobId.get)   // 出口二：开始跑
        } else {
          for (parent <- missing) { submitStage(parent) }
          waitingStages += stage                 // 出口三：排队等
        }
      }
    }
  } else {
    abortStage(stage, "No active job for stage " + stage.id, None)
  }
}
```

三个出口分别是：**放弃**（重试次数用尽）、**开始跑**（父 Stage 都好了）、**排队等**（父 Stage 还没好）。

### 3.2 谁先谁后不是排出来的，是依赖决定的

上面那句 `waitingStages += stage` 就是状态机分流的地方：
父 Stage 没好，这个 Stage 就只能等。

Stage 之间谁先谁后，从来不靠优先级、也不靠分区数，而是靠**依赖关系**：
一个 Stage 的父 Stage 没跑完，它就只能待在 `waitingStages` 里。

实测抓到的日志正好把这件事摊开了（这是同一次作业的决策日志，完整版在第四章）：

```text
[d11]   05  scheduler  Missing parents: List(ShuffleMapStage 0)
[d11]   06  scheduler  Submitting ShuffleMapStage 0 ..., which has no missing parents
...
[d11]   09  scheduler  looking for newly runnable stages
[d11]   10  scheduler  running: Set()
[d11]   11  scheduler  waiting: Set(ResultStage 1)
[d11]   12  scheduler  failed: Set()
[d11]   13  scheduler  Submitting ResultStage 1 ..., which has no missing parents
```

`waiting: Set(ResultStage 1)` 那一行是整个状态机的现场：

- `ResultStage 1` 是这次作业的结果 Stage，**在 Job 一提交时就已经造好了**
  （`JobStart` 事件里的 `stageIds=0,1` 能看到两个 Stage 同时存在）；
- 但它跑不了，因为父 Stage `ShuffleMapStage 0` 还没出结果；
- 所以它待在 `waitingStages` 里，直到 `processShuffleMapStageCompletion`
  发现父 Stage 收工，才调用 `submitWaitingChildStages`（`:1172`）把它捞出来提交。

```mermaid
stateDiagram-v2
    [*] --> waiting : 父 Stage 还没好
    waiting --> running : submitMissingTasks
    running --> [*] : 全部 task 完成
    running --> failed : FetchFailed / 重试用尽
    failed --> running : ResubmitFailedStages
    failed --> [*] : abortStage
```

这张图和第 07 篇的判定规则是同一件事的两端：
第 07 篇讲「Stage 按 ShuffleDependency 个数 + 1 来切」，
这一篇讲「切出来的 Stage 按依赖排队，一个都不多、也一个都不乱」。

## 四、一个 Job 的完整链路

这一章把 `count()` 这一行拆成逐拍。
算子链是 `parallelize(1 to 64, 16).map(x => (x % 4, x)).reduceByKey(_ + _, 4).count()`，
所以有两个 Stage：Stage 0 是 `ShuffleMapStage`，Stage 1 是 `ResultStage`。

### 4.1 受理：handleJobSubmitted

用户线程在 `DAGScheduler.runJob`（`:977`）里提交完就等：

```scala
val waiter = submitJob(rdd, func, partitions, callSite, resultHandler, properties)
ThreadUtils.awaitReady(waiter.completionFuture, Duration.Inf)
```

`submitJob`（`:918`）做两件事：先在事件循环**之外**把血缘的分区算出来
（`eagerlyComputePartitionsForRddAndAncestors`，`:936`），
再把一张 `JobSubmitted` 事件发给事件循环。

`handleJobSubmitted`（`:1278`）在调度器线程上跑，它做四件事：

1. `createResultStage` 造结果 Stage（连带把父 Stage 造出来）；
2. `new ActiveJob(...)` 登记 Job；
3. `listenerBus.post(SparkListenerJobStart(...))` 发事件；
4. `submitStage(finalStage)` 交给状态机。

### 4.2 造 Stage：一条血缘，两层 Stage

`createResultStage`（`:636`）是这么写的：

```scala
val (shuffleDeps, resourceProfiles) = getShuffleDependenciesAndResourceProfiles(rdd)
...
val parents = getOrCreateParentStages(shuffleDeps, jobId)
val id = nextStageId.getAndIncrement()
val stage = new ResultStage(id, rdd, func, partitions, parents, jobId, callSite, resourceProfile.id)
stageIdToStage(id) = stage
updateJobIdStageIdMaps(jobId, stage)
```

`getOrCreateParentStages`（`:660`）把血缘里的每个 `ShuffleDependency`
变成一个 `ShuffleMapStage`。于是 `map` 那层是父 Stage，`reduceByKey` 那层是结果 Stage——
这正是第 07 篇那条「Stage 数 = ShuffleDependency 个数 + 1」的落地过程。

父 Stage 不是只造一层。`getOrCreateShuffleMapStage`（`:461`）在造一个 map Stage 之前，
先把它的祖先 shuffle 全部补齐：

```scala
case None =>
  // Create stages for all missing ancestor shuffle dependencies.
  getMissingAncestorShuffleDependencies(shuffleDep.rdd).foreach { dep =>
    if (!shuffleIdToMapStage.contains(dep.shuffleId)) {
      createShuffleMapStage(dep, firstJobId)
    }
  }
  // Finally, create a stage for the given shuffle dependency.
  createShuffleMapStage(shuffleDep, firstJobId)
```

一层层递归下去，所以**一个 Job 的所有 Stage 都在 `handleJobSubmitted` 这一步造齐**，
不是边跑边造的。

顺带一个能直接用的结论：**同一条血缘里，父 Stage 的 id 一定比子 Stage 小。**
因为祖先先造、自己后造，而结果 Stage 最后造（`createResultStage` 里
`getOrCreateParentStages` 在 `:647`，`nextStageId.getAndIncrement()` 在 `:648`）。
d11 那次实测里 Stage 0 是 `ShuffleMapStage`、Stage 1 是 `ResultStage`，正是这个顺序。

### 4.3 定顺序：getMissingParentStages

`getMissingParentStages`（`:754`）从结果 Stage 往回走，
只认 `ShuffleDependency` 那一种边（窄依赖直接跳过，因为窄依赖在同一个 Stage 内）：

```scala
dep match {
  case shufDep: ShuffleDependency[_, _, _] =>
    val mapStage = getOrCreateShuffleMapStage(shufDep, stage.firstJobId)
    if (!mapStage.isAvailable || !mapStage.shuffleDep.shuffleMergeFinalized) {
      missing += mapStage
    } else {
      mapStage.increaseAttemptIdOnFirstSkip()
    }
  case narrowDep: NarrowDependency[_] =>
    waitingForVisit.prepend(narrowDep.rdd)
}
```

返回的 `missing` 就是「还得先跑谁」。`submitStage` 拿着它做决定：
非空就先提交父 Stage、自己进 `waitingStages`；空了就自己开跑。

### 4.4 交 Task：submitMissingTasks 里的九步

`submitMissingTasks`（`:1482`）是 Stage 从「抽象的 Stage 对象」变成「TaskSet」的转换点。
按源码顺序，它做了这些事：

| 步 | 位置 | 做什么 |
|---|---|---|
| 1 | `:1516` | `findMissingPartitions()` 算出这次要算哪几个分区 |
| 2 | `:1523` | `runningStages += stage` |
| 3 | `:1530` / `:1546` | `outputCommitCoordinator.stageStart` 登记输出提交 |
| 4 | `:1549` | `getPreferredLocs` 算每个分区的本地性偏好 |
| 5 | `:1569` | `makeNewStageAttempt` 开一个新的 attempt |
| 6 | `:1577` | 发 `SparkListenerStageSubmitted` 事件 |
| 7 | `:1596` | 序列化 `(rdd, shuffleDep)` 或 `(rdd, func)` 成 taskBinary |
| 8 | `:1611` | `sc.broadcast(taskBinaryBytes)` 广播出去 |
| 9 | `:1671` | `new TaskSet(...)` 交给 `TaskSchedulerImpl.submitTasks` |

第 7、8 步值得单独说一句：**taskBinary 是在调度器线程上序列化并广播的**，
不是 Executor 自己去 Driver 拉的。Executor 拿到的是一份已经躺在 BlockManager 里的字节。

### 4.5 收 Task：handleTaskCompletion

Task 回来的消息也走事件循环：`CompletionEvent` → `handleTaskCompletion`（`:1822`）。
它按 `event.reason` 分岔，最常见的两条是：

- 成功（`Success`）：`ResultTask` 走 `job.finished(rt.outputId) = true`，
  `job.numFinished += 1`，凑齐 `job.numPartitions` 就收工；
- 失败（`ExceptionFailure` / `TaskKilled`）：只更新累加器，Stage 本身不动。

成功分支里还有一段值得看：

```scala
if (job.numFinished == job.numPartitions) {
  markStageAsFinished(resultStage)
  cancelRunningIndependentStages(job, s"Job ${job.jobId} is finished.")
  cleanupStateForJobAndIndependentStages(job)
  taskScheduler.killAllTaskAttempts(stageId, shouldInterruptTaskThread(job), reason = "Stage finished")
  listenerBus.post(SparkListenerJobEnd(job.jobId, clock.getTimeMillis(), JobSucceeded))
}
```

Job 的收尾顺序是**先标记 Stage 完成 → 再清理状态 → 最后发 JobEnd 事件**。
倒过来发，UI 上就会出现「Job 已结束但 Stage 还在跑」的中间态。

### 4.6 唤醒子 Stage

ShuffleMapStage 的 task 全齐之后，`processShuffleMapStageCompletion`（`:2501`）接手：

```scala
markStageAsFinished(shuffleStage)
mapOutputTracker.incrementEpoch()
clearCacheLocs()
if (!shuffleStage.isAvailable) {
  submitStage(shuffleStage)              // 有 task 失败，重来
} else {
  markMapStageJobsAsFinished(shuffleStage)
  submitWaitingChildStages(shuffleStage) // 叫醒等着的子 Stage
}
```

`submitWaitingChildStages`（`:1172`）只做一件事：
从 `waitingStages` 里挑出 `parents` 包含这个父 Stage 的那些，重新 `submitStage`。

```scala
val childStages = waitingStages.filter(_.parents.contains(parent)).toArray
waitingStages --= childStages
for (stage <- childStages.sortBy(_.firstJobId)) { submitStage(stage) }
```

### 4.7 唤醒用户线程

最后一步在 `handleTaskCompletion` 里（`:1924`）：

```scala
job.listener.taskSucceeded(rt.outputId, event.result)
```

`JobWaiter.taskSucceeded`（`JobWaiter.scala:56`）数着完成数：

```scala
if (finishedTasks.incrementAndGet() == totalTasks) {
  jobPromise.success(())      // JobWaiter.scala:62
}
```

Promise 一兑现，阻塞在 `awaitReady` 的用户线程就醒了。

### 4.8 全景：一次作业的完整决策序列

把上面的段落拼起来，就是那次作业的完整决策日志（实测输出）：

```text
[d11]   01  scheduler  Registering RDD 1 (map at ...) as input to shuffle 0
[d11]   02  scheduler  Got job 0 (count at ...) with 4 output partitions
[d11]   03  scheduler  Final stage: ResultStage 1 (count at ...)
[d11]   04  scheduler  Parents of final stage: List(ShuffleMapStage 0)
[d11]   05  scheduler  Missing parents: List(ShuffleMapStage 0)
[d11]   06  scheduler  Submitting ShuffleMapStage 0 ..., which has no missing parents
[d11]   07  scheduler  Submitting 16 missing tasks from ShuffleMapStage 0 ...
[d11]   08  scheduler  ShuffleMapStage 0 (map at ...) finished in 0.354 s
[d11]   09  scheduler  looking for newly runnable stages
[d11]   10  scheduler  running: Set()
[d11]   11  scheduler  waiting: Set(ResultStage 1)
[d11]   12  scheduler  failed: Set()
[d11]   13  scheduler  Submitting ResultStage 1 ..., which has no missing parents
[d11]   14  scheduler  Submitting 4 missing tasks from ResultStage 1 ...
[d11]   15  scheduler  ResultStage 1 (count at ...) finished in 0.075 s
[d11]   16  scheduler  Job 0 is finished. Cancelling potential speculative or zombie tasks
[d11]   17  user       Job 0 finished: count at ..., took 0.544544 s
```

对照着看，状态机的每一步都能对上号：
第 5 行 `Missing parents` 决定了第 6 行先跑父 Stage；
第 11 行 `waiting: Set(ResultStage 1)` 是子 Stage 在等；
第 13 行是父 Stage 完成后把它捞出来的时刻。

事件时间线是同一件事的另一个视角——它按 listener 收到的顺序走：

```text
[d11]   + 207 ms  JobStart         job=0  stageIds=0,1
[d11]   + 218 ms  StageSubmitted   stage=0  attempt=0  numTasks=16  parents=
[d11]   + 507 ms  TaskEnd x16  stage=0  reason=Success
[d11]   + 573 ms  StageCompleted   stage=0  attempt=0
[d11]   + 579 ms  StageSubmitted   stage=1  attempt=0  numTasks=4  parents=0
[d11]   + 639 ms  TaskEnd x4   stage=1  reason=Success
[d11]   + 654 ms  StageCompleted   stage=1  attempt=0
[d11]   + 655 ms  JobEnd           job=0  JobSucceeded
```

`JobStart` 那行的 `stageIds=0,1` 说明两个 Stage 是**一起造好的**；
而 `StageSubmitted stage=1` 出现在 `StageCompleted stage=0` **之后**，
说明子 Stage 是父 Stage 跑完才被提交的。

```mermaid
sequenceDiagram
    participant U as 用户线程<br/>main
    participant Q as 事件队列<br/>dag-scheduler-event-loop
    participant T as TaskScheduler
    U->>U: runJob → clean → 试序列化
    U->>Q: submitJob<br/>post(JobSubmitted)
    Note over U: awaitReady(Promise)<br/>阻塞
    Q->>Q: handleJobSubmitted<br/>造 ResultStage + ShuffleMapStage
    Q->>Q: submitStage(ResultStage)<br/>父 Stage 没好 → waitingStages
    Q->>Q: submitStage(ShuffleMapStage)<br/>无父 Stage → submitMissingTasks
    Q->>T: submitTasks(TaskSet)
    T-->>Q: 16 个 task 完成
    Q->>Q: processShuffleMapStageCompletion<br/>submitWaitingChildStages
    Q->>Q: submitStage(ResultStage)<br/>submitMissingTasks
    Q->>T: submitTasks(TaskSet)
    T-->>Q: 4 个 task 完成
    Q->>Q: markStageAsFinished → cleanupState
    Q->>U: jobPromise.success(())
    Note over U: 醒了，拿到结果
```

## 五、失败分三种，处理位置完全不同

「失败了重跑什么」这个问题没有单一答案，因为 Spark 里的失败有三个层级：

| 失败 | 谁先看到 | DAGScheduler 做什么 | 重试粒度 |
|---|---|---|---|
| task 内部抛异常<br/>`ExceptionFailure` | `TaskSetManager` | `handleTaskCompletion` 里只更新累加器，Stage 不动 | **task 级**：TaskSetManager 重跑那个分区 |
| Executor 整个挂掉<br/>`ExecutorLostFailure` | `TaskSchedulerImpl` → `TaskSetManager.executorLost` | `handleExecutorLost`（`:2624`）注销该 executor 的 shuffle 输出 | **task 级**：Stage 不重跑 |
| 下游拉不到上游数据<br/>`FetchFailed` | Executor 抛出 → `TaskSetManager` → `DAGScheduler.taskEnded` | `failedStages += failedStage` 再 `+= mapStage`，发 `ResubmitFailedStages` | **Stage 级**：上游整个 Stage 重来 |

三者的分界线画出来是这样：

```mermaid
flowchart TB
    subgraph TASK["失败被 TaskSchedulerImpl 接住"]
        direction LR
        A["task 抛异常<br/>ExceptionFailure"] --> A1["重跑那个 task<br/>上限 4 次"]
        B["Executor 挂掉<br/>ExecutorLostFailure"] --> B1["重跑那些 task<br/>节点自己挂的不计数"]
    end
    subgraph STAGE["失败被 DAGScheduler 接住"]
        direction LR
        C["reduce 拉不到 map 数据<br/>FetchFailed"] --> C1["重跑整个上游 Stage<br/>连续失败上限 4"]
    end
    subgraph JOB["两边都救不回来"]
        direction LR
        D["Stage aborted"] --> E["Job failed"]
    end
    TASK --> JOB
    STAGE --> JOB
```

### 5.1 task 抛异常：Stage 不动

`handleTaskCompletion` 的 match 表里，这两种失败是明确「什么都不做」的：

```scala
case _: ExceptionFailure | _: TaskKilled =>
  // Nothing left to do, already handled above for accumulator updates.
```

重跑那个 task 的活儿在 `TaskSetManager.handleFailedTask`（`TaskSetManager.scala:872`）：
它给 `numFailures(index)` 加一，没超过上限就由 TaskSetManager 重新把这个 task 发出去。

超过上限就整个 Stage 挂掉（`TaskSetManager.scala:975`）：

```scala
if (numFailures(index) >= maxTaskFailures) {
  logError("Task %d in stage %s failed %d times; aborting job"...)
  abort("Task %d in stage %s failed %d times, most recent failure: %s"...)
}
```

上限来自 `spark.task.maxFailures`（默认 4）。但 `local` / `local[N]` 是例外：
`SparkContext.scala:3109` 写死了 `MAX_LOCAL_TASK_FAILURES = 1`，
所以本地模式下 task 失败一次，Stage 就直接挂——第 08 篇实测过这个行为。

### 5.2 Executor 挂掉：Stage 也不动

Executor 整个没了，走的是另一条路：`TaskSchedulerImpl` 收到 `ExecutorLost`，
调 `TaskSetManager.executorLost`（`:1043`），
再由 `TaskSetManager` 给每个受影响的 task 补一个 `ExecutorLostFailure`。

注意 `TaskSetManager.scala:958` 这一段：

```scala
case e: ExecutorLostFailure if !e.exitCausedByApp =>
  logInfo(s"${taskName(tid)} failed because while it was being computed, its executor " +
    "exited for a reason unrelated to the task. Not counting this failure towards the " +
    "maximum number of failures for the task.")
```

这条规则由 `ExecutorLostFailure.countTowardsTaskFailures` 决定
（`TaskEndReason.scala:275`）：它等于 `exitCausedByApp`。

- 节点自己挂了（`ExecutorProcessLost`）、executor 被 decommission 或者被 kill
  —— `exitCausedByApp = false`，**不计入** task 的失败次数；
- 反过来，是 task 本身把 executor 撑爆的（比如 OOM）—— `exitCausedByApp = true`，
  **要计入**。

判断在 `TaskSetManager.scala:1096`：

```scala
val exitCausedByApp: Boolean = reason match {
  case ExecutorExited(_, false, _) => false
  case ExecutorKilled | ExecutorDecommission(_, _) => false
  case ExecutorProcessLost(_, _, false) => false
  case _ => !info.launching
}
```

最后那行 `!info.launching` 是兜底：task 已经在跑了，那 executor 的死多半是它造成的。

DAGScheduler 这一侧收到的是另一张事件：`ExecutorLost`（`DAGScheduler.scala:378`）
→ `handleExecutorLost`（`:2624`），它把该 executor 的 shuffle 输出注销掉，
免得后面的 reduce task 去拉一堆已经没了的数据。

### 5.3 FetchFailed：唯一会重跑整个 Stage 的

只有一种情况会升级到 Stage 级：**下游拉不到上游的数据**。

reduce task 去 fetch map 端写下的输出，如果那个 BlockManager 已经没了，
就抛 `FetchFailed`。此时上游 map 端的输出可能已经不完整，只能整个上游 Stage 重来。

源码路径在 `handleTaskCompletion` 的 `FetchFailed` 分支（`:1969`）：

```scala
failedStages += failedStage
failedStages += mapStage
if (noResubmitEnqueued) {
  messageScheduler.schedule(
    new Runnable {
      override def run(): Unit = eventProcessLoop.post(ResubmitFailedStages)
    },
    DAGScheduler.RESUBMIT_TIMEOUT,   // 200ms
    TimeUnit.MILLISECONDS)
}
```

这里有两个细节：

- **failed Stage 和它的 map Stage 一起进 `failedStages`**。
  只重跑失败的 Stage 没用——它依赖的 map 输出已经没了。
- **重提交要等 200ms**（`DAGScheduler.scala:3137` 的 `RESUBMIT_TIMEOUT`）。
  因为一次 Executor 挂掉往往会让一批 task 同时报 FetchFailed，
  等 200ms 让这批消息到齐，只重提交一次，而不是一次一个。

Stage 连续失败超过上限就放弃。上限是 `spark.stage.maxConsecutiveAttempts`，默认 4
（`DAGScheduler.scala:3140` 的 `DEFAULT_MAX_CONSECUTIVE_STAGE_ATTEMPTS`）。

这条路径要杀掉一个 Executor 才能造出来，实测见 `spark-demos` 的 `d10.StageRetry`。

### 5.4 一张表记住谁重跑什么

| 现象 | 你看到的 | 真正重跑的 | 决策者 |
|---|---|---|---|
| task 里抛了业务异常 | task 失败，Stage 失败 | 那个 task（≤4 次） | `TaskSetManager` |
| Executor 挂了 | 多个 task 同时失败 | 那些 task（节点自己挂的不计数） | `TaskSchedulerImpl` |
| reduce 拉不到 map 的数据 | `FetchFailed` | **整个上游 Stage** | `DAGScheduler` |
| Stage 连续失败超限 | Stage aborted，Job 失败 | 什么都不重跑 | `DAGScheduler.abortStage` |

## 六、取消：Job、Job Group、Tag

取消有三个入口，对应三种事件：

| 入口 | 位置 | 事件 | 处理函数 |
|---|---|---|---|
| `cancelJob(jobId)` | `:1088` | `JobCancelled` | `handleJobCancellation`（`:2769`） |
| `cancelJobGroup(groupId)` | `:1096` | `JobGroupCancelled` | `handleJobGroupCancelled`（`:1194`） |
| `cancelJobsWithTag(tag)` | `:1104` | `JobTagCancelled` | `handleJobTagCancelled`（`:1207`） |

三个处理函数最后都汇到一处：`failJobAndIndependentStages`（`:2890`）。

```scala
private def failJobAndIndependentStages(
    job: ActiveJob,
    failureReason: String,
    exception: Option[Throwable] = None): Unit = {
  if (cancelRunningIndependentStages(job, failureReason)) {
    cleanupStateForJobAndIndependentStages(job)
    val error = new SparkException(failureReason, exception.orNull)
    job.listener.jobFailed(error)
    listenerBus.post(SparkListenerJobEnd(job.jobId, clock.getTimeMillis(), JobFailed(error)))
  }
}
```

注意取消走的是**失败**语义：Job 结束事件发的是 `JobFailed`，不是「已取消」。

`cancelRunningIndependentStages`（`:2855`）里藏着一个细节：

```scala
} else if (jobsForStage.get.size == 1) {
  // 这个 Stage 只被这一个 Job 用着，可以放心取消
  taskScheduler.cancelTasks(stageId, shouldInterruptTaskThread(job), reason)
  markStageAsFinished(stage, Some(reason))
}
```

只有 `jobIds.size == 1` 的 Stage 才会被取消。
被多个 Job 共用的 Stage 不动它——因为别的 Job 还在用。
这和第 08 篇「Stage 未必是 Job 私有的」是同一件事的两面：
共用的时候不能乱杀。

## 七、为什么不需要锁

因为**只有一个线程能改调度状态**。

第二章那十张表，全部只被 `dag-scheduler-event-loop` 这一个线程读写。
别的线程要改状态，只能**发事件**，排队等事件循环处理。

这不是「忘了加锁」，是拿「一个线程 + 一个队列」换掉了「到处加锁」：

- **好处**：不用考虑并发写的一致性；
- **代价**：所有调度动作串行，Driver 侧的调度开销随作业数线性增长。

`EventLoop.scala:50-57` 那段 catch 也印证了这条思路：事件处理里抛异常，
只会 `onError` 记一笔，不会让整个调度器挂掉——因为状态都在这一个线程上，
一个事件处理失败不会留下改了一半的状态。

## 八、总结

如果只能带走几句话：

1. **DAGScheduler 是一台只有一根线程的状态机。** 输入是事件，输出是「谁该跑、谁该等」。
   实测的每一条决策日志都出自 `dag-scheduler-event-loop` 这一个线程。
2. **Stage 的先后由依赖决定。** 父 Stage 没跑完，子 Stage 就待在 `waitingStages` 里；
   Stage 的个数由第 07 篇那条规则定，排队的顺序由血缘定。
3. **一个 Job 的链路是固定的七步**：受理 → 造 Stage → 定顺序 → 交 Task → 收 Task →
   唤醒子 Stage → 收尾唤醒用户。每一步都能在决策日志里对上号。
4. **taskBinary 是在调度器线程上序列化并广播的**，Executor 拿到的是已经躺在
   BlockManager 里的字节，不是自己来 Driver 拉的。
5. **失败分三层**：task 抛异常和 Executor 挂掉都只重跑 task，
   只有 `FetchFailed` 会重跑整个上游 Stage，且失败上限是 4 次连续。
6. **共享的 Stage 不会被取消。** 取消只动那些只被一个 Job 用着的 Stage。
7. **它不需要锁，是因为只有一个线程能改它的状态**——不是忘了加锁。

> **一句话总结**：DAGScheduler 把「一个 Action 之后该谁跑」这件事，
> 变成了一根线程上一个可以逐拍回放的状态机；依赖决定先后，
> 失败类型决定重试粒度，单写者换来免锁。

## 参考资料

- [Apache Spark 3.5.10 源码](https://github.com/apache/spark/tree/v3.5.10)——`scheduler/DAGScheduler.scala`、`util/EventLoop.scala`、`scheduler/JobWaiter.scala`、`scheduler/TaskSetManager.scala`、`scheduler/LiveListenerBus.scala`
- [Stage 与 Task 怎么活：三层生命周期、attempt 与失败重试](/posts/2026/12/b50f7cab/)——本文的前置：Stage / Task 这两个对象怎么活
- [Stage 是怎么切出来的：依赖模型与判定规则](/posts/2026/12/49a596c4/)——本文的前置：Stage 按什么切
- [spark-demos 实验场](https://github.com/chutian0610/spark-demos)——`d11.SchedulerTrace`（本文的决策日志与事件时间线）、`d10.StageRetry`（Stage 级重试）

