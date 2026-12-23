# Spark 全景：四层架构、运行时角色与应用执行流程


当数据量超过单机内存和 CPU 的处理能力时，很多熟悉的批处理程序会遇到同一个问题：逻辑不难，但很难高效地拆到多台机器上运行。Spark 要解决的正是这件事。它把分布式存储上的数据抽象成可并行操作的数据集，把用户代码转换成可以在集群中调度的任务，同时提供 SQL、流处理、机器学习等统一 API。

<!--more-->

## Spark 是什么

Apache Spark 是一个分布式计算引擎，而不是数据库或资源管理系统。它通常从 HDFS、对象存储、Hive、Kafka、JDBC 等外部系统读取数据，完成计算后再把结果写回这些系统。集群资源则由 YARN、Kubernetes 或 Spark Standalone 等系统管理。

Spark 的几个核心特征如下：

- **统一 API**：可以用 Scala、Java、Python、R 或 SQL 表达计算，上层组件包括 Spark SQL、Structured Streaming、MLlib 和 GraphX。
- **基于内存的计算**：中间结果可以保存在 Executor 的内存或本地磁盘中，减少反复读写 HDFS 的开销。
- **惰性求值**：Transformation 只记录依赖关系，不触发计算。RDD 侧记录的是血缘 DAG（lineage），DataFrame 侧记录的是逻辑计划（LogicalPlan）；遇到 `count`、`collect`、`write` 这类 Action 才会真正执行。
- **分区并行**：数据被划分成多个 Partition，一个 Partition 通常对应一个 Task，由不同 Executor 并行处理。

下面这个 PySpark 示例体现了“Transformation 惰性、Action 触发执行”的特点：

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("word-count").getOrCreate()

text = spark.read.text("hdfs:///data/logs/app.log")
words = text.selectExpr("explode(split(value, ' ')) as word")
counts = words.groupBy("word").count()

# 前面的 select、groupBy 都没有真正执行，
# show() 这个 Action 才会生成 Job 并调度到集群。
counts.show()
```

可以把 Spark 理解成一条编译和调度流水线：用户声明“想要什么结果”，Spark 分析依赖关系，生成分布式执行计划，再把计算拆成许多 Task 放到集群里运行。

### 容错：血缘重算，而不是副本复制

Hadoop 时代中间结果要落 HDFS，容错靠**多副本**：数据丢了就从另一份副本读回来。

Spark 换了思路。中间结果留在内存或本地磁盘，容错靠**血缘（lineage）**：每个 RDD 都记录自己由哪些父 RDD、经过什么函数推导而来。推导关系还在，数据丢了就能重算，不必事先复制一份。

代价是重算可能很贵 —— 血缘越深，重算代价越大。

需要澄清的是，Spark 并非完全不用副本。两套容错机制并存，服务不同对象：

| 被保护的对象 | 机制 | 位置 |
| :--- | :--- | :--- |
| RDD 的中间计算结果（尚未落地） | 血缘重算 | `RDD.dependencies` |
| BlockManager 中的数据块（缓存的 RDD、Shuffle 输出） | 副本复制 | `StorageLevel` 的 `_2` 档位（如 `MEMORY_AND_DISK_2`），副本放置策略由 `spark.storage.replication.policy` 控制 |

血缘的形状由**宽窄依赖**决定，这直接决定了重算代价：窄依赖（`map`、`filter`）是父分区的数据只流向一个子分区，丢一个分区只影响对应的下游分区；宽依赖（`groupBy`、`reduceByKey`、`join`）需要跨分区重新分发，一次上游失败可能牵连多个下游分区重算。

血缘也不能无限延长 —— 链太长时重算代价会超过存储一份。Spark 因此提供 `checkpoint()`，主动把中间结果落盘并切断血缘，用存储换重算速度。

## 分层架构

从软件栈的角度看，Spark 从上到下分成四层：API 层负责表达计算，Catalyst 负责把声明式代码编译成执行计划，执行引擎负责把计划拆成 Task 调度执行，最底层的集群管理器负责提供运行资源。这张分层视图回答的是“代码怎么变成集群上的任务”；下一节的内部集群架构回答的是“这些组件跑在哪些进程里”。

<style>
.spark-stack { margin: 1rem auto; border: 1px solid color-mix(in srgb, var(--global-font-color) 22%, transparent); border-radius: 10px; overflow: hidden; font-size: 0.95rem; }
.spark-layer { display: flex; align-items: center; gap: 1rem; padding: 0.7rem 1rem; }
.spark-layer + .spark-layer { border-top: 1px solid color-mix(in srgb, var(--global-font-color) 12%, transparent); }
.spark-layer-name { flex: 0 0 7.5em; font-weight: 600; font-size: 0.88em; line-height: 1.35; color: var(--global-font-secondary-color); }
.spark-layer-name small { display: block; font-weight: 400; opacity: 0.85; }
.spark-items { display: flex; flex-wrap: wrap; align-items: center; gap: 0.45rem 0.5rem; flex: 1; min-width: 0; }
.spark-chip { display: inline-block; padding: 0.18rem 0.7rem; border: 1px solid color-mix(in srgb, var(--global-font-color) 20%, transparent); border-radius: 6px; background: var(--bgColor-neutral-muted); font-size: 0.88em; white-space: nowrap; }
.spark-arrow { color: var(--global-font-secondary-color); padding: 0 0.15rem; }
@media (max-width: 560px) { .spark-layer { flex-direction: column; align-items: flex-start; gap: 0.5rem; } }
</style>

<div class="spark-stack">
  <div class="spark-layer">
    <div class="spark-layer-name">API 层</div>
    <div class="spark-items">
      <span class="spark-chip">RDD</span>
      <span class="spark-chip">DataFrame / SQL</span>
      <span class="spark-chip">MLlib</span>
      <span class="spark-chip">GraphX</span>
      <span class="spark-chip">Structured Streaming</span>
    </div>
  </div>
  <div class="spark-layer">
    <div class="spark-layer-name">优化执行层<small>Catalyst</small></div>
    <div class="spark-items">
      <span class="spark-chip">SQL 解析</span>
      <span class="spark-arrow">→</span>
      <span class="spark-chip">逻辑计划</span>
      <span class="spark-arrow">→</span>
      <span class="spark-chip">优化器</span>
      <span class="spark-arrow">→</span>
      <span class="spark-chip">物理计划</span>
      <span class="spark-arrow">→</span>
      <span class="spark-chip">Codegen</span>
    </div>
  </div>
  <div class="spark-layer">
    <div class="spark-layer-name">执行引擎</div>
    <div class="spark-items">
      <span class="spark-chip">DAGScheduler</span>
      <span class="spark-chip">TaskScheduler</span>
      <span class="spark-chip">BlockManager</span>
      <span class="spark-chip">Shuffle</span>
    </div>
  </div>
  <div class="spark-layer">
    <div class="spark-layer-name">集群管理器</div>
    <div class="spark-items">
      <span class="spark-chip">Standalone</span>
      <span class="spark-chip">YARN</span>
      <span class="spark-chip">Kubernetes</span>
      <span class="spark-chip">Mesos（已废弃）</span>
    </div>
  </div>
</div>

分层图看的是静态结构，真正容易误解的是执行路径。很多人以为 DataFrame 就是“带 Schema 的 RDD”，实际上 RDD 和 DataFrame 是**两条不同的编译路径**：

- **RDD 路线**：Transformation 构建 lineage 血缘图，Action 触发后由 DAGScheduler 直接按 Shuffle 边界切分 Stage；
- **DataFrame / SQL 路线**：先进入 Catalyst，经过解析、逻辑计划优化、物理计划和 Codegen，产出 SparkPlan，再交给同一个 DAGScheduler。

两条路只是前端不同，后端的 DAG 调度是共用的。这个差异直接决定了优化空间：Catalyst 能看到完整的表达式树，可以做谓词下推、列裁剪这类优化；而 RDD 的 `map`、`filter` 对优化器来说是黑盒函数，无从下手。API 层内部也有同样的分界——GraphX 建立在 RDD 之上，Structured Streaming 和 MLlib 的主力 API 建立在 DataFrame 之上。

## 内部集群架构

一个 Spark 应用由 Driver、Executor 和 Cluster Manager 协作完成。三者的职责不同，但共同目标只有一个：把用户代码转换成可并行执行的任务。

```mermaid
flowchart TB
    subgraph app["Spark Application"]
        direction TB
        driver["Driver
SparkSession / DAG Scheduler / Task Scheduler"]
        manager["Cluster Manager
Standalone / YARN / Kubernetes"]
        executors["Executors
Executor 1 / Executor 2 / Executor N
Task / Cache / Shuffle"]

        driver -->|"请求资源、下发 Task、接收状态"| manager
        manager -->|"启动并监控 Executor"| executors
    end
```

### Driver

Driver 是 Spark 应用的控制中心。用户程序中的 `main` 函数通常运行在 Driver 进程里，`SparkSession` 也在这里创建。

Driver 的主要工作包括：

- 解析用户代码，构建 RDD 或 DataFrame 的依赖关系图；
- 遇到 Action 时生成 Job，并根据 Shuffle 边界划分 Stage；
- 把 Stage 拆成 TaskSet，调度到不同 Executor；
- 跟踪 Task 状态，处理失败重试和推测执行；
- 协调结果返回、缓存清理和作业关闭。

需要注意的是，Driver 并不负责执行大部分数据计算。它的核心价值是维护全局执行计划、任务状态和数据依赖。

### Executor

Executor 是运行在工作节点上的进程，通常以 JVM 进程形式存在。它持有 CPU 和内存资源，是真正执行 Task 的地方。

Executor 的职责主要有三类：

- 执行 Driver 分配的 Task；
- 缓存 RDD、DataFrame 的 Partition，供后续 Stage 或 Action 复用；
- 管理 Shuffle 数据，为其他 Executor 提供读取服务。

一个 Executor 内部可以运行多个 Task，数量通常由分配给它的 CPU core 数决定。例如一个 Executor 拿到 4 个 core，就通常可以同时执行 4 个 Task。

> **动手验证**：local 模式下 Executor 并不是一个独立进程——它被建在 Driver 进程内部（`isLocal = true`），`ps` 里看不到 executor 进程，但 Spark UI 的 Executors 页会有一条 `id=driver` 的条目。跑一遍 [spark-demos 的 d1.HelloSpark](https://github.com/chutian0610/spark-demos/blob/main/docs/demos/d1-HelloSpark.md) 就能看到这个事实，同时还能把「并发度（`defaultParallelism`）」和「任务量（分区数）」这两个容易混的数分开。

### Cluster Manager

Cluster Manager 负责资源分配，不理解具体的业务计算逻辑。Spark 应用提交后，Driver 或集群服务会向它申请启动 Executor 的资源。

常见选择包括：

| Cluster Manager | 特点 |
| :--- | :--- |
| Local | 进程内模拟并行，适合开发、调试和小数据验证 |
| Standalone | Spark 自带的简单集群管理器，部署轻量 |
| YARN | Hadoop 生态中常见，能够和其他大数据组件共享资源 |
| Kubernetes | 使用 Pod 运行 Driver 和 Executor，适合云原生环境 |

Cluster Manager 只决定“资源在哪里、由谁启动”。Spark 作业的 DAG、Stage、Task 仍然由 Driver 和 Spark 框架负责。

## 应用如何运行

Spark 应用从提交到结束，大致经历六个阶段。

1. **提交应用**：用户通过 `spark-submit` 指定主类或脚本、master 地址、deploy mode、资源大小和依赖包。
2. **启动 Driver**：Driver 创建 `SparkSession`，初始化调度器和通信模块。
3. **申请资源**：Cluster Manager 根据配置启动 Executor，Executor 反向注册到 Driver。
4. **生成执行计划**：Catalyst 会分析、优化 SQL / DataFrame 计划，RDD 则根据转换关系构建 DAG。
5. **划分 Stage**：Driver 根据 Shuffle 依赖切分 Job。宽依赖处形成 Stage 边界，窄依赖则尽量合并到同一个 Stage。
6. **调度 Task**：Task 被发送到 Executor，按 Partition 并行执行。Shuffle Map Stage 写出中间数据，Result Stage 生成最终结果。

```mermaid
sequenceDiagram
    autonumber
    participant U as spark-submit
    participant D as Driver
    participant M as Cluster Manager
    participant E as Executors

    U->>D: 提交应用并启动 Driver
    D->>M: 申请 Executor 资源
    M->>E: 启动 Executor 进程
    E-->>D: 注册并汇报可用资源
    D->>D: 生成 DAG、划分 Stage、构建 TaskSet
    D->>E: 下发 Task
    E->>E: 执行 Task、读写 Cache 和 Shuffle
    E-->>D: 返回 Task 状态和结果
    D-->>U: 汇总结果并关闭应用
```

以一个典型的 DataFrame Word Count 为例，用户代码先形成一条惰性转换链路：

```mermaid
flowchart TD
    read["读取文本"] --> split["split / explode"]
    split --> group["groupBy"]
    group --> count["count"]
    count --> show["show()"]
```

当 `show()` 触发 Action 后，Driver 才会把它转换成真正的分布式执行过程：

```mermaid
flowchart TD
    show --> trigger["触发 Job"]
    trigger --> stage0["Stage 0
读取和 FlatMap"]
    stage0 -->|"Shuffle Write"| shuffle["Shuffle 数据"]
    shuffle -->|"Shuffle Read"| stage1["Stage 1
聚合和计数"]
    stage1 --> result["汇总结果返回 Driver"]
```

这里的关键概念是**宽依赖**。容错一节讲过它会放大重算代价，在调度层面它同样关键：`groupBy`、`reduceByKey`、`join` 这类操作需要跨分区重新组织数据，Spark 会在宽依赖处插入 Shuffle，并以此切分 Stage。Shuffle 带来的磁盘写入、网络传输和序列化成本，也让它成为 Spark 调优时最需要关注的区域。

### Job、Stage、Task 与并行度

把上面的链路放大到分区级别，就能看清运行时的四个核心概念：

| 概念 | 是什么 | 数量由什么决定 |
| :--- | :--- | :--- |
| Application | 一次 `spark-submit` 启动的完整程序，含 Driver 和全部 Executor | — |
| Job | 一个 Action 通常触发一个 Job | 代码里 Action 的调用次数 |
| Stage | Job 按 Shuffle 边界切出的阶段 | 宽依赖（Shuffle）的个数 + 1 |
| Task | 最小调度单元，一个 Task 处理一个 Partition | 该 Stage 的分区数（本文称之为并行度） |

用一段 RDD 代码对着看——`numSlices` 和 `numPartitions` 把两段的分区数显式写了出来：

```python
# 输入切成 4 个 Partition
rdd = sc.parallelize(["a", "b", "a", "c", "b", "a"], numSlices=4)
# 窄依赖：仍是 4 个 Partition
pairs = rdd.map(lambda w: (w, 1))
# 宽依赖：触发 Shuffle，变成 2 个 Partition
summed = pairs.reduceByKey(lambda x, y: x + y, numPartitions=2)
# Action：触发 Job
summed.collect()
```

`collect()` 触发的 Job 运行起来是这样（网状虚线就是 Shuffle）：

```mermaid
flowchart LR
    t0["Stage 0 · Task 0
处理 Partition 0"] -.->|"Shuffle Write"| s0["Shuffle 分区 0
key = a"]
    t0 -.-> s1["Shuffle 分区 1
key = b"]
    t1["Stage 0 · Task 1
处理 Partition 1"] -.-> s0
    t1 -.-> s1
    t2["Stage 0 · Task 2
处理 Partition 2"] -.-> s0
    t2 -.-> s1
    t3["Stage 0 · Task 3
处理 Partition 3"] -.-> s0
    t3 -.-> s1
    s0 --> u0["Stage 1 · Task 0
Shuffle Read + 聚合"]
    s1 --> u1["Stage 1 · Task 1
Shuffle Read + 聚合"]
```

图里能读出三件事：

- **并行度（parallelism）就是分区数**。Stage 0 并行度是 4，4 个 Task 可以同时跑在 4 个 core 上；集群只有 2 个 core 时就分两批执行。并行度由分区数决定，跟集群核数是两回事。

> **关于「并行度」这个词**：Spark 官方 tuning 文档里的 "level of parallelism" 说的正是这个分区数——"for distributed reduce operations, such as `groupByKey` and `reduceByKey`, it uses the largest parent RDD's number of partitions"，它也就是 `reduceByKey` 那个第二个参数（`numPartitions`）和 `spark.default.parallelism` 所控制的东西。
>
> 真正需要分清的是**任务总量**和**并发能力**：并行度是 4，说明这个 Stage 一共有 4 个 Task；而同时能跑几个，由集群核数决定。4 个 Task 挤在 2 个 core 上，就是分两批跑完。
- **分区数在 Shuffle 处重新决定**。窄依赖继承上游分区数，所以 Stage 0 还是 4；宽依赖之后的分区数由算子的 `numPartitions` 指定，DataFrame / SQL 里对应 `spark.sql.shuffle.partitions`（默认 200），它是 shuffle 类算子最常调的参数之一。
- **网状虚线就是 Shuffle 的代价所在**。每个上游分区按 key 把数据重新分发给每个下游分区，数据需要落盘并跨节点传输——上一段说的成本都发生在这里。分区数越大，单个 Task 的数据量越小、负载越均匀，但网络往返和临时文件也越多，调优就是在两头之间找平衡。

> **动手验证**：上面这套「并行度 vs 并发能力」的说法，可以用 [spark-demos 的 d1.HelloSpark](https://github.com/chutian0610/spark-demos/blob/main/docs/demos/d1-HelloSpark.md) 直接跑出来——`local[2]` 的并发度是 2，而显式指定的 4 个分区意味着 4 个 Task，分两波跑完。d2 则用三种算子链把「Shuffle 边界决定 Stage 边界」也实测了一遍。

一个简单的 `spark-submit` 命令如下：

```bash
spark-submit \
  --master yarn \
  --deploy-mode cluster \
  --class com.example.WordCount \
  --num-executors 10 \
  --executor-memory 4g \
  --executor-cores 2 \
  word-count.jar
```

这条命令向 YARN 申请 10 个 Executor，每个 Executor 使用 4 GB 内存和 2 个 CPU core。

## 应用运行模式

Spark 的 **deploy mode** 决定 Driver 进程运行在哪里。它不改变程序逻辑，但会影响资源占用、日志查看方式和提交进程的生命周期。

### Client 模式

在 client 模式下，Driver 运行在提交命令的进程中。`spark-submit` 启动后，本机进程就是 Driver。

```mermaid
flowchart TB
    subgraph local["提交节点"]
        submit["spark-submit"]
        driver["Driver Program
SparkSession"]
    end

    subgraph cluster["集群"]
        e1["Executor 1"]
        e2["Executor 2"]
        e3["Executor 3"]
    end

    submit --- driver
    driver <--> e1
    driver <--> e2
    driver <--> e3
```

这种方式适合开发调试和交互式场景：

- 代码和日志离开发者更近，排障方便；
- 可以方便地接入 `spark-shell`、PySpark REPL 或 Notebook；
- Driver 使用的是提交节点资源，不占用集群分配的 Driver 容器。

但它也有明显限制：提交进程不能退出，否则应用结束；提交节点和 Executor 之间要频繁交换调度信息和数据，网络距离过远时效率会下降。

### Cluster 模式

在 cluster 模式下，Driver 由 Cluster Manager 启动在集群内部。YARN 中通常运行在 Application Master 进程里，Kubernetes 中则运行在 Driver Pod 中。

```mermaid
flowchart TB
    subgraph cluster["Cluster"]
        manager["Application Master / Driver Pod
SparkSession -> DAG Scheduler -> Task Scheduler"]
        e1["Executor Pod 1
Task / Shuffle"]
        e2["Executor Pod 2
Task / Shuffle"]
        e3["Executor Pod N
Task / Shuffle"]

        manager --> e1
        manager --> e2
        manager --> e3
    end
```

这种方式更适合生产作业：

- Driver 和 Executor 位于同一套集群资源体系内，调度通信更均衡；
- `spark-submit` 提交完成后可以退出，长任务继续由集群管理；
- Driver 的资源、日志和生命周期由 YARN 或 Kubernetes 统一治理。

代价是调试不如 client 模式直接。开发者通常需要查看 YARN Application 日志、Kubernetes Pod 日志或 Spark History Server。

### 模式选择

常见选择可以概括为：

| 场景 | 推荐模式 |
| :--- | :--- |
| 本地开发 | `--master local[*]` |
| Notebook、REPL、临时调试 | client 模式 |
| 定时批处理、生产长任务 | cluster 模式 |
| Hadoop 平台 | YARN + cluster 模式 |
| 云原生平台 | Kubernetes + cluster 模式 |

> **想知道 Driver 到底跑在哪个进程里**：client 模式下，跑 `spark-submit` 的那个 JVM 就是 Driver 本身；cluster 模式下则由集群另起一个进程。两种模式的实测对照见 [Spark 作业生命周期：从 spark-submit 到 Task 执行](/posts/2026/12/71be9370/)。

## 小结

Spark 的价值在于把分布式计算拆成了几个清晰的层次：用户用 DataFrame、SQL 或 RDD 描述计算；Driver 负责生成 DAG 和调度任务；Cluster Manager 提供资源；Executor 并行执行 Task 并管理缓存与 Shuffle。

理解一个 Spark 应用时，可以沿这条链路思考：程序以什么模式提交，Driver 在哪里，Cluster Manager 是谁，Action 触发后生成了哪些 Stage，哪些地方发生了 Shuffle，Task 是否有足够分区和资源。很多性能问题，本质上都藏在这条链路里。

## 参考

- [Apache Spark Overview](https://spark.apache.org/docs/latest/cluster-overview.html)
- [Apache Spark Tuning](https://spark.apache.org/docs/latest/tuning.html#level-of-parallelism) —— "Level of Parallelism" 一节讲的就是分区数
- [Spark SQL, DataFrames and Datasets Guide](https://spark.apache.org/docs/latest/sql-programming-guide.html)
- [Running Spark on Kubernetes](https://spark.apache.org/docs/latest/running-on-kubernetes.html)

