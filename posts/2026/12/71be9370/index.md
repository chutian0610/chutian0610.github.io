# Spark 作业生命周期：从 spark-submit 到 Task 执行


<!--more-->

跑完一条 `spark-submit`，控制台刷出几十行 INFO，作业结束了。但只要有人问起下面三个问题，多数人当场答不上：

- 我的 Driver 到底跑在哪个进程里？
- `--deploy-mode client` 和 `cluster` 的差别，除了「多一个进程」还有什么？
- 从按下回车到第一个 Task 开始，中间这 5 秒花在了哪里？

这三个问题的答案都在同一条链路上：**命令 → 参数 → 环境 → 进程 → 作业 → Task**。

而这条链路第一件事就有点反直觉：`spark-submit` 根本不启动 Spark。它只是一个「命令行到 JVM 参数」的翻译器，真正决定 Driver 在哪、用什么方式起来的，是 `SparkSubmit.prepareSubmitEnvironment` 最后算出来的一个字符串——`childMainClass`。

这篇把链路拆成八个环节，每个环节都给出源码位置和实测输出，上面三个问题至少能答上两个。

| 层次 | 回答的问题 | 核心标识 | 本文对应章节 |
|---|---|---|---|
| 提交 | 命令行被翻译成了什么？ | `childArgs` / `childClasspath` | 第二、三章 |
| 分流 | Driver 跑在哪个进程里？ | `childMainClass` | 第一、三章 |
| 装配 | SparkContext 起了哪些组件？ | `SparkEnv` | 第四章 |
| 执行 | Task 怎么落到 Executor 上？ | `TaskSet` / `TaskRunner` | 第四章 |

> **实验环境**：Spark 3.5.10 / Scala 2.12.18 / JDK 17。文中所有输出都来自真实运行——client 模式用 `local[2]`，cluster 模式起了一个 standalone master + worker，同一个 jar 只换提交方式。
>
> 实测使用 `demos.d5.SubmitLifecycle` 打印进程信息和 Spark 配置。运行步骤和探针源码见 [d5 示例文档](https://github.com/chutian0610/spark-demos/blob/main/docs/demos/d5-SubmitLifecycle.md)。

## 一、先把「Driver 在哪」钉死

先不读源码。用一个只做打印的程序回答问题：它在 `main` 开头打印自己的 PID、进程名，以及 JVM 启动时记录的真实主类 `sun.java.command`。这个属性不会撒谎——它就是「谁把这个 JVM 拉起来的」。

### 1.1 client 模式：提交进程就是 Driver

```text
[d5] PID              = 53687
[d5] sun.java.command = org.apache.spark.deploy.SparkSubmit
                         --master local[2] --class demos.d5.SubmitLifecycle app.jar
[d5] SPARK_SUBMIT 属性 = true
[d5] 类加载器链        = MutableURLClassLoader -> AppClassLoader -> PlatformClassLoader
[d5] spark.master           = local[2]
[d5] spark.submit.deployMode = client
[d5] spark.jars             = file:/opt/app.jar
```

结论很直接：**跑 `spark-submit` 的那个 JVM 就是 Driver**。没有任何隐藏的 fork，
`SparkSubmit` 把你的 main 类加载出来，直接反射调用。

### 1.2 cluster 模式：Driver 换了个进程

同样的 jar，改成 `--deploy-mode cluster` 提交到 standalone 集群。提交端（`spark-submit` 自己的 JVM）打印：

```text
INFO ClientEndpoint: Driver successfully submitted as driver-20261208120523-0000
INFO ClientEndpoint: Driver running on 192.168.1.10:49655 (worker-20261208120453-...)
INFO ClientEndpoint: spark-submit not configured to wait for completion,
                     exiting spark-submit JVM.
```

注意最后一行：**提交进程提交完就退出了**，它不等作业跑完。

而 Driver 那边的输出，是另一个进程写的：

```text
[d5] PID              = 73587
[d5] sun.java.command = org.apache.spark.deploy.worker.DriverWrapper
                         spark://Worker@...:49655 /opt/work/driver-xxx/app.jar
                         demos.d5.SubmitLifecycle
[d5] SPARK_SUBMIT 属性 = null
[d5] spark.submit.deployMode = cluster
```

### 1.3 三个探针，三种答案

| 观察项 | client | standalone cluster |
|---|---|---|
| 跑用户 main 的 JVM 主类 | `org.apache.spark.deploy.SparkSubmit` | `org.apache.spark.deploy.worker.DriverWrapper` |
| `SPARK_SUBMIT` 系统属性 | `true` | `null` |
| Driver PID | 53687（= 提交进程） | 73587（独立进程） |
| applicationId | `local-1796702459266` | `app-20261208120529-0000` |
| 用户 jar 从哪来 | 本地 classpath | Master 先复制到 `work/driver-xxx/` 再传给 Worker |
| 提交进程生命周期 | 跑完用户 main 才退出 | **提交完立刻退出** |

`SPARK_SUBMIT` 这个系统属性是个现成的探针：`SparkSubmit.scala:627` 设置它，
`deploy/Client.scala:269` 用它判断「当前进程是不是被 spark-submit 拉起来的」。

client 模式下它为 `true`，因为整条链路都在 `SparkSubmit` 这一个 JVM 里跑完；
cluster 模式下 Driver 是 Worker 另起的 JVM，自然读不到这个属性。

下面两条链对应本文的两次实测。箭头上的「同 JVM」和「新 JVM」标出了用户 `main` 的进程边界。

```mermaid
flowchart TB
    subgraph C["client（local[2]）"]
        direction TB
        C1["提交端 JVM：SparkSubmit"] -->|"同 JVM 调用"| C2["Driver：用户 main"]
    end
    subgraph S["standalone cluster"]
        direction TB
        S1["提交端 JVM：SparkSubmit"] -->|"提交 Driver 请求"| S2["Standalone Master"]
        S2 -->|"分配 Worker"| S3["Worker"]
        S3 -->|"启动新 JVM"| S4["DriverWrapper → 用户 main"]
    end
```

## 二、八环节链路

把上面两个实验展开，加上源码位置，链路一共有八段：

```mermaid
flowchart TB
    A["① 脚本层<br/>bin/spark-submit → bin/spark-class<br/>→ launcher.Main 拼 JVM 命令行"] --> B["② 参数解析<br/>SparkSubmitArguments"]
    B --> C["③ 环境准备<br/>prepareSubmitEnvironment<br/>childArgs / childClasspath / sparkConf / childMainClass"]
    C --> D{"④ deploy-mode"}
    D -->|"client"| E["⑤a Driver = 当前 JVM<br/>反射调用用户 main"]
    D -->|"cluster"| F["⑤b Driver = 新 JVM<br/>Master → Worker → DriverWrapper"]
    E --> G["⑥ SparkContext 装配<br/>SparkEnv / DAGScheduler / TaskScheduler"]
    F --> G
    G --> H["⑦ 作业调度<br/>runJob → DAGScheduler.submitJob<br/>切 Stage → TaskSet"]
    H --> I["⑧ 执行与回收<br/>Executor 线程跑 Task<br/>→ 结果回 Driver → sc.stop()"]
```

| # | 环节 | 关键代码 | 发生了什么 |
|---|---|---|---|
| 1 | 脚本层 | `bin/spark-submit:27` → `bin/spark-class:71` → `launcher/Main.java` | bash 把 `org.apache.spark.deploy.SparkSubmit` 交给 launcher，后者拼出完整 JVM 命令行再 exec |
| 2 | 参数解析 | `deploy/SparkSubmitArguments.scala:42` | 解析 `--master / --deploy-mode / --class / --jars / --executor-memory` 等 |
| 3 | 环境准备 | `deploy/SparkSubmit.scala:239` | 产出四件套：`childArgs` / `childClasspath` / `sparkConf` / `childMainClass` |
| 4 | 模式分流 | `deploy/SparkSubmit.scala:717 / 775 / 805 / 845` | client → 用户 main；standalone → `RestSubmissionClientApp`；yarn → `YarnClusterApplication`；k8s → `KubernetesClientApplication` |
| 5 | Driver 进程 | `deploy/SparkSubmit.scala:968` `runMain` | `Utils.classForName` → `app.start` → 反射调用 main |
| 6 | SparkContext 装配 | `SparkContext.scala` → `SparkEnv.create` | 拉起 DAGScheduler / TaskScheduler / BlockManager，向集群管理器注册 |
| 7 | 作业调度 | `SparkContext.scala:2379` → `DAGScheduler.scala:918` → `:1392` | 切 Stage、生成 TaskSet、交给 TaskSchedulerImpl |
| 8 | 执行与回收 | `executor/Executor.scala:454` `TaskRunner` | Executor 线程执行 Task → 结果回 Driver → Stage 完成 → `sc.stop()` |

## 三、拆开前四个环节

### 3.1 脚本层：bash 只做翻译

`bin/spark-submit` 的全部内容就是一行 exec：

```bash
exec "${SPARK_HOME}"/bin/spark-class org.apache.spark.deploy.SparkSubmit "$@"
```

`bin/spark-class` 也不启动 JVM，它调用 `org.apache.spark.launcher.Main`，
由后者根据 `SparkSubmitCommandBuilder` 拼出完整的 `java -cp ... org.apache.spark.deploy.SparkSubmit ...` 命令行，
再 `exec` 出去。**整个脚本层没有一行 Spark 逻辑**，它的职责就是「把命令行变成 JVM 参数」。

### 3.2 参数解析

`SparkSubmitArguments`（`deploy/SparkSubmitArguments.scala:42`）是个规规矩矩的命令行解析类，
把 `--master`、`--deploy-mode`、`--class`、`--jars`、`--executor-memory` 这些参数拆成字段。

它的优先级链是：**命令行 > `--conf` 与 properties 文件 > 环境变量兜底**。
比如 `--master` 找不到时会退到 `MASTER` 环境变量，`--executor-memory` 会退到
`SPARK_EXECUTOR_MEMORY`。在容器里注入配置时，能不能覆盖掉默认值就取决于这条链的顺序。

### 3.3 环境准备：四件套

`prepareSubmitEnvironment`（`deploy/SparkSubmit.scala:239`）是整个提交过程的中枢，它返回四样东西：

| 产物 | 作用 |
|---|---|
| `childArgs` | 传给子进程的命令行参数与 `--conf` |
| `childClasspath` | 子进程的 classpath（用户 jar、`--jars` 都在这里） |
| `sparkConf` | 一份 `SparkConf`，装满了所有选项转换出来的配置 |
| `childMainClass` | **决定谁来跑用户 main 的那个类名** |

其中最容易被忽略的是 `childMainClass`。它是整条链路的分叉点：

```scala
// deploy/SparkSubmit.scala:716-723 —— client 模式
if (deployMode == CLIENT) {
  childMainClass = args.mainClass        // ← 直接就是用户的 main 类
  if (localPrimaryResource != null && isUserJar(localPrimaryResource)) {
    childClasspath += localPrimaryResource
  }
  if (localJars != null) { childClasspath ++= localJars.split(",") }
}
```

```scala
// deploy/SparkSubmit.scala:773-786 —— standalone cluster 模式
if (args.isStandaloneCluster) {
  if (args.useRest) {
    childMainClass = REST_CLUSTER_SUBMIT_CLASS        // RestSubmissionClientApp
    childArgs += (args.primaryResource, args.mainClass)
  } else {
    childMainClass = STANDALONE_CLUSTER_SUBMIT_CLASS   // ClientApp（老协议）
    ...
  }
}
```

**同一个字段，两种完全不同的语义**：client 模式下它是「要执行的类」，
cluster 模式下它是「负责提交的中介类，用户 main 被塞进了 `childArgs` 里传给它」。

这是这段代码里一处典型的「ugly 但必要」：为了让两条路径复用同一套参数准备逻辑，
`childMainClass` 被迫同时承担「入口类」和「提交代理类」两种角色，
读代码时必须先确认当前 deploy-mode，否则很容易把两个分支搞混。

### 3.4 模式分流：一个字符串扛两件事

把上面那几处分流摊平，就是一张部署模式对照表：

| 集群管理器 | deploy-mode | `childMainClass` | 谁最终调用用户 main |
|---|---|---|---|
| local | client | 用户 main 类 | 当前 JVM（`SparkSubmit` 自己） |
| standalone | cluster | `RestSubmissionClientApp` | Worker 起的 `DriverWrapper` JVM |
| YARN | cluster | `YarnClusterApplication` | YARN 起的 ApplicationMaster → Driver 容器 |
| Kubernetes | cluster | `KubernetesClientApplication` | K8s 起的 Driver Pod |

以 standalone 为例，cluster 模式下那一跳是这样的：

```text
spark-submit JVM
  └─ RestSubmissionClientApp          ← childMainClass
       └─ RestSubmissionClient → HTTP POST → Master
            └─ Master: Launching driver driver-xxx on worker worker-xxx
                 └─ Worker: Asked to launch driver
                      └─ DriverRunner: java ... DriverWrapper
                                           <workerUrl> <jar> <mainClass>
                           └─ DriverWrapper (新 JVM) → 反射调用用户 main
                                └─ new SparkContext → 向 Master 注册 app
                                     └─ Master: Start scheduling for app ...
                                          └─ Worker: Asked to launch executor app-.../0
                                               └─ Executor JVM ← Task 真正跑在这里
```

`DriverWrapper` 的实现朴素得有点意外——它就是个参数匹配加反射调用：

```scala
// deploy/worker/DriverWrapper.scala:34
case workerUrl :: userJar :: mainClass :: extraArgs =>
  ...
  val loader = new MutableURLClassLoader(Array(userJarUrl), currentLoader)
  Thread.currentThread.setContextClassLoader(loader)
  setupDependencies(loader, userJar)
  val clazz = Utils.classForName(mainClass)
  val mainMethod = clazz.getMethod("main", classOf[Array[String]])
  mainMethod.invoke(null, extraArgs.toArray[String])
```

用户 jar 会被 Master 先复制到工作目录，再由 Worker 交给 Driver 进程——
所以 cluster 模式下 `spark.jars` 里的路径指的是**提交端**的路径，而 jar 实体在集群节点上。

## 四、Driver 起来之后

### 4.1 SparkContext 装配

用户的 `main` 被调用后，第一件事通常是 `new SparkContext(conf)`。
这一步在 `SparkContext` 内部建 `SparkEnv`，把 DAGScheduler、TaskScheduler、
BlockManager、SchedulerBackend 一个个拉起来，最后向集群管理器注册自己。

cluster 模式下这里有个容易踩的坑：Driver 注册时申请的资源里，
**包含它自己**——standalone 的 Driver 跑在 Worker 进程里，
启动时会先从 Worker 扣掉 1 core 和一份内存（后面 5.1 节会展开）。

### 4.2 作业调度：从 Action 到 TaskSet

`Action`（比如 `sum()`）触发 `SparkContext.runJob`（`SparkContext.scala:2379`），
然后交给 `DAGScheduler.submitJob`（`DAGScheduler.scala:918`）。
DAGScheduler 切出 Stage、生成 TaskSet，再通过 `submitStage`（`:1392`）推给 TaskSchedulerImpl。

如果还看不出「按什么边界切 Stage」，可以先看第二篇用 `SparkListener` 做的三组对照实验：
[Spark 源码调试环境：从跑通到打断点](/posts/2026/12/47afd189/)。

这一步的日志长这样（在 cluster 模式的 driver 日志里抓的）：

```text
INFO DAGScheduler: Got job 0 (sum at SubmitLifecycle.scala:81) with 4 output partitions
INFO DAGScheduler: Final stage: ResultStage 0 (sum at SubmitLifecycle.scala:81)
INFO DAGScheduler: Parents of final stage: List()
INFO DAGScheduler: Submitting 4 missing tasks from ResultStage 0 ...
INFO TaskSchedulerImpl: Adding task set 0.0 with 4 tasks resource profile 0
```

Stage 怎么切、Task 数怎么来，是这一系列后面要展开的主线，这里先记住出口在哪：
`DAGScheduler` 交出的是 **Stage**，Stage 里装的是 **Task 描述**，Task 的序列化形态是 `TaskDescription`。

以这次 `sum()` 为例，4 个输出分区对应 4 个 ResultTask。图里省略了资源分配和任务重试，只保留一次成功执行的调度与结果回传。

```mermaid
sequenceDiagram
    participant A as Driver 用户代码
    participant D as DAGScheduler
    participant T as TaskScheduler 与 Backend
    participant E as Executor
    A->>D: sum() → SparkContext.runJob
    D->>T: 提交 ResultStage 的 TaskSet（4 个 Task）
    T->>E: 分派 Task
    E-->>T: 上报执行状态与结果
    T-->>D: 通知各 Task 完成
    D-->>A: Job 完成，sum() 返回
```

### 4.3 Task 执行

Executor 侧真正执行 Task 的地方是 `executor/Executor.scala:454` 的 `TaskRunner`——
一个跑在 Executor 工作线程上的独立类，负责反序列化 Task、跑用户函数、上报指标、回传结果。

client 模式下的 `local[2]`，这个「Executor」其实是 Driver 进程里的线程；
cluster 模式下则是独立 JVM。两种形态在源码里被抹平成同一套描述，
差别藏在 `LocalSchedulerBackend` 与 `CoarseGrainedExecutorBackend` 的分叉上——
这是后续读源码时可以单独拆一次的点。

## 五、两个坑

### 5.1 cluster 模式第一次提交就被拒

第一次起 standalone 集群，提交直接卡住，Master 打了一句警告：

```text
WARN Master: App app-20261208120529-0000 requires more resource
             than any of Workers could have.
```

Driver 侧只留下一句 `Initial job has not accepted any resources`，然后一直不动。

原因在 `Master.canLaunchExecutor`（`deploy/master/Master.scala:821`）：
它比较的是 **Worker 的剩余内存** 和 **每个 Executor 需要的内存**。
而 standalone cluster 模式下 Driver 就跑在 Worker 进程里，
它启动时先从 Worker 扣掉 1 core + 1g 内存（`Master.scala:855` 的 `worker.acquireResources`）。

Worker 只给 2c/1g 时：Driver 吃掉 1c/1g，剩下 0 内存 → Executor 永远起不来。

**结论**：standalone 的 Worker 资源要按「Driver + Executor」一起算，不能只按 Executor 算。
把 Worker 调到 4c/4g、并显式指定 `--driver-memory 512m --executor-memory 512m` 之后，作业一次跑通。

### 5.2 SPARK_HOME 指向源码树

本地同时有源码仓库和发行版时，`SPARK_HOME` 指向哪个，发行版脚本就去哪个找 jar：

```text
Failed to find Spark jars directory (/path/to/spark/assembly/target/scala-2.12/jars).
You need to build Spark with the target "package" before running this program.
```

解决办法很直接：跑发行版时把 `SPARK_HOME` 指回发行版目录。
源码树留给读代码，发行版留给跑代码，两套环境各司其职。

## 六、那 5 秒去哪了

同一份代码、同样 4 个分区，两种模式的时间线：

| 时刻 | client（local[2]） | standalone cluster |
|---|---|---|
| 用户 main 开始 | 0 ms | 0 ms |
| `new SparkContext` 返回 | 761 ms | 261 ms |
| `parallelize` 返回 | 855 ms | 323 ms |
| 4 个 Task 结束 | 1158 ms | **6253 ms** |
| `sc.stop()` | 1258 ms | 6309 ms |

下图把各阶段的耗时拆开看。横轴的「等 Task 完成」从 `parallelize` 返回开始计时，包含调度、执行与结果回传。每组中第一根柱是 client，第二根是 standalone cluster。

```mermaid
xychart-beta
    x-axis ["创建上下文", "构造 RDD", "等 Task 完成", "停止上下文"]
    y-axis "耗时（ms）" 0 --> 6500
    bar [761, 94, 303, 100]
    bar [261, 62, 5930, 56]
```

cluster 模式慢 5 秒，不是代码慢——是**要现起一个 Executor JVM**：
下载 jar、注册 BlockManager、和 Driver 建立 RPC 连接，一整套都得现场做。

这解释了 cluster 模式最常见的抱怨：作业越大越划算，作业越小越亏。
资源是在运行时才落实的，提交那一刻什么都没有。

> **一句话总结**：`spark-submit` 只翻译命令行，真正决定进程形态的是 `childMainClass`——client 让它指向你的 main 类，cluster 让它指向各集群的提交代理，剩下的事情才由 Driver 自己去谈资源。

如果只能带走三句话：

1. **client 模式下，`spark-submit` 的 JVM 就是 Driver 本身**，cluster 模式则由 Worker 用 `DriverWrapper` 另起一个 JVM。`sun.java.command` 一行就能分辨。
2. **`childMainClass` 是提交链路的总开关**：它同时扮演「入口类」和「提交代理类」两种角色，看代码前先确认 deploy-mode。
3. **standalone cluster 模式下 Driver 占用 Worker 的 core 和内存**，Executor 的可用资源要在 Driver 扣减之后再算。

## 参考资料

- [Spark 官方文档：Cluster Overview](https://spark.apache.org/docs/3.5.10/cluster-overview.html)
- [Spark 官方文档：Spark Properties](https://spark.apache.org/docs/3.5.10/configuration.html)
- 源码：`core/src/main/scala/org/apache/spark/deploy/SparkSubmit.scala`、`core/src/main/scala/org/apache/spark/deploy/worker/DriverWrapper.scala`

