# OpenLineage：给数据链路定一种通用事件语言


<!--more-->

数据平台常见的一种尴尬是：每套工具都有局部血缘，但没有一套统一账本。Airflow 知道 DAG 里哪些任务有依赖；Spark 知道这次执行真的读了哪些表；dbt 知道模型测试是否通过；catalog 里又维护着另一套业务语义。当有人问「改掉 `raw_orders` 会影响哪些下游」，答案散在日志、代码仓库和几个控制台里。

OpenLineage 的做法不是再造一个调度器或 catalog，而是规定一类运行时事件：某个 Job 在某次 Run 里读取和写入了哪些 Dataset。调度器、计算引擎和质量工具负责生产事件；catalog、治理平台或自建服务负责消费事件。生产者只要遵守同一个 JSON 契约，血缘图就不必绑定在某家工具上。

这篇文章拆开它的八部分：**为什么在执行时采血缘**、**核心事件模型**、**Facet 扩展机制**、**一条真实链路怎么读**、**批处理/流/OLAP 三种场景怎么映射**、**怎么接入和消费**、**血缘图怎么查**，以及**接入边界**。读完你会知道一个 OpenLineage 事件该怎么读、哪些字段决定图能不能连起来，以及什么时候它给不出你想要的答案。

| 部分 | 回答的问题 |
|---|---|
| 一、为什么在执行时采血缘 | 静态解析缺了哪些事实 |
| 二、核心事件模型 | 一个事件由哪些概念组成 |
| 三、Facet | 如何表达 SQL、质量、列级血缘等细节 |
| 四、一条真实链路 | 血缘图长什么样，事件怎么对上 |
| 五、三种场景的映射 | 批处理、流、OLAP 分别怎么表达 |
| 六、怎么接入和消费 | 现有集成、传输方式和自建服务 |
| 七、血缘图怎么查 | 后端怎么存图，查询长什么样 |
| 八、边界 | 它能回答什么，不能回答什么 |

## 一、为什么在执行时采血缘

静态解析当然是必要的。看到一个 `INSERT INTO ... SELECT ...`，可以马上知道表级输入和输出；看到 dbt 的 `ref()`，可以知道模型之间的声明依赖。但解析器只能回答「代码里写了什么」，回答不了「这次运行实际发生了什么」。

有几个差距很难靠仓库扫描补齐：

- 配置或宏展开后的 SQL 才是真正执行的 SQL；
- `if/else` 生成的目标表，要等参数确定后才知道；
- 任务失败、取消、重试会改变哪次输出可信；
- 引擎优化器、外部表、JDBC 下推和临时表可能改变读写范围。

OpenLineage 选择在任务运行时发事件。START 事件记录启动时已知的事实，COMPLETE 事件补齐执行后才能确定的输出和统计值。调度器仍然负责编排，引擎仍然负责计算，只是它们把「我这次做了什么」投递成一个标准事件。

一个常见部署形态是这样的：

```mermaid
flowchart LR
    A["调度器 / 引擎"] --> B["OpenLineage 集成"]
    B --> C["HTTP / Kafka"]
    C --> D["Marquez / catalog / 血缘图"]
```

这张图里的中间层可以很薄。OpenLineage 只定义事件和客户端，不规定后端必须用什么存储或查询语言。Marquez 是它的参考实现，DataHub、OpenMetadata 等平台也提供各自的接收端；事件也可以先落到 Kafka 或文件里，再由下游消费。

## 二、核心事件模型

OpenLineage 的主模型刻意很小：`RunEvent`、`Job`、`Run`、`Dataset`，再加一个扩展容器 `Facet`。截至 2026-12-28，主 JSON Schema 的版本是 `2-0-2`。

| 概念 | 身份 | 生命周期 | 例子 |
|---|---|---|---|
| **Job** | `namespace` + `name` | 流程定义，跨多次执行存在 | `finance-scheduler` 里的 `orders_etl.merge_orders` |
| **Run** | UUID | 一次执行，重试是新 Run | `01862f6a-...` |
| **Dataset** | `namespace` + `name` | 物理数据资产，不随 Run 结束消失 | `postgres://orders-db:5432` 里的 `finance.public.orders` |
| **RunEvent** | `eventTime` 观测 | 状态变化时发送 | `START`、`COMPLETE`、`FAIL` |

`Job` 和 `Dataset` 是稳定身份，`Run` 是时间上的实例。这个区分和调度系统很一致：DAG 节点是 Job，今天凌晨 3 点那次调度是 Run；仓库表是 Dataset，这次任务写入的某个分区或版本属于输出 Facet。

### 2.1 Run 状态

批处理任务通常至少有一个 `START` 和一个终态：

| 状态 | 含义 | 常见用途 |
|---|---|---|
| `START` | Run 开始 | 记录入口、父 Run、计划时间 |
| `RUNNING` | 运行中 | 补充进度或新发现的输入 |
| `COMPLETE` | 正常结束 | 写输出 schema、行数、版本 |
| `FAIL` | 执行失败 | 记录错误消息和堆栈 |
| `ABORT` | 被外部终止 | 取消、超时、下游停止 |
| `OTHER` | 生命周期外的补充事件 | 发送额外元数据 |

同一 Run 的所有事件必须使用同一个 `runId`；重试、重启要生成新的 `runId`，否则消费端会把两次执行合并成一条历史。批处理事件通常可累加，比如 START 只报输入，COMPLETE 再报输出；流式任务和常驻服务没有天然终态，通常按时间窗口发快照，不能假设一定收到 `COMPLETE`。

### 2.2 一个可读的事件

下面是精简到接图必需字段的 `COMPLETE` 事件。它说：`orders_etl.merge_orders` 这次 Run 读取 `orders`，写入 `order_daily`。细节字段先省掉，下一章再看 Facet。

```json
{
  "eventType": "COMPLETE",
  "eventTime": "2026-12-28T03:00:05.123Z",
  "run": {
    "runId": "0194e7c5-6f21-7cc1-a740-9f7d0d6f8db1"
  },
  "job": {
    "namespace": "finance-scheduler",
    "name": "orders_etl.merge_orders"
  },
  "inputs": [{
    "namespace": "postgres://orders-db:5432",
    "name": "finance.public.orders"
  }],
  "outputs": [{
    "namespace": "postgres://orders-db:5432",
    "name": "finance.public.order_daily"
  }],
  "producer": "https://example.com/finance-etl/v1.2.0",
  "schemaURL": "https://openlineage.io/spec/2-0-2/OpenLineage.json"
}
```

`namespace` 是容易低估的字段。它不是显示名，而是把不同系统里的对象接到同一身份上的关键：同一个 PostgreSQL 表如果被 Spark、dbt 和自建脚本写成三个 namespace，图上就会出现三个节点；如果命名不一致，下游边也连不上。

## 三、Facet：把细节放进版本化容器

核心模型只保留接图必需的字段。SQL 文本、列级依赖、质量结果、输出行数、Iceberg snapshot 这些信息如果都塞进主结构，规范会很快失去稳定性。OpenLineage 的办法是把它们放到 `facets` 里。

| 挂载位置 | Facet 例子 | 回答的问题 |
|---|---|---|
| Run | `parent`、`nominalTime`、`errorMessage`、`processingEngine` | 这次执行是谁派生的、计划时间是什么、为什么失败 |
| Job | `sql`、`sourceCodeLocation`、`jobType`、`ownership` | 这个流程跑什么代码或 SQL，属于哪类处理 |
| Dataset | `schema`、`version`、`documentation`、`columnLineage` | 数据长什么样，版本和列依赖如何变化 |
| Input | `dataQualityMetrics`、`dataQualityAssertions` | 输入在这次 Run 里通过哪些检查 |
| Output | `outputStatistics`、`lifecycleStateChange` | 输出写了几行，是创建、覆盖还是追加 |

每个 Facet 都带 `_producer` 和 `_schemaURL`。前者说明是谁产生的这段元数据，后者指向具体版本的 schema。消费端可以忽略不认识的 Facet，也可以按 schema 版本决定怎么解释字段。

这套机制让规范保持两层：

- 核心身份很少变，图节点和边靠它稳定下来；
- 领域细节按 Facet 演进，SQL 方言、存储引擎、质量工具可以带自己的字段。

列级血缘就是一个典型例子。引擎能解析逻辑计划时，Spark 集成可以把输出列追溯到输入列，放进 `columnLineage`；如果调用方只发一个手工脚本事件，没有解析出列依赖，核心表级血缘仍然有效。也就是说，**Facet 是增强，不是所有生产者都会提供完整能力**。

企业内部字段也可以做成 Custom Facet。命名时要用自己的项目前缀避免和标准 Facet 冲突，`_schemaURL` 要指向不可变的版本，例如固定 tag 或 commit，而不是 `main`。这样下游在两年后重放事件时，还能知道字段当时长什么样。

## 四、一条真实链路长什么样

血缘图最终长什么样，取决于各个工具报出的 Job 名和 Dataset 名。先看一条典型链路：电商平台每天凌晨把 MySQL 里的订单同步进湖仓，用 dbt 加工出日汇总表，Trino 再基于它刷新一个物化视图。

它落到 OpenLineage 上，就是下面这张血缘图：矩形是数据集，虚线框是作业，边来自作业的 `inputs` 和 `outputs`。图里没有「数据流」以外的东西——节点只有「谁做的」和「数据在哪」两类。

![图 1：一条真实链路的表级血缘。数据集是矩形，作业是虚线框，边是 inputs 和 outputs](ol-lineage-01-tables.svg)

### 4.1 每个 Job 报出的身份

同一条链路上，四个生产者的命名规则各不相同：

| 环节 | 生产者 | Job 名 | 命名依据 | 输入 → 输出 |
|---|---|---|---|---|
| 同步 | Spark 集成 | `orders_etl.sql.orders_daily` | `{appName}.{command}.{table}` | `mysql://shop-db:3306` / `shop.orders_raw`、`shop.products` → `s3://lake` / `orders_daily` |
| 建模 | dbt 集成 | `analytics.public.mall.daily_sales` | `{database}.{schema}.{project}.{model}` | `s3://lake` / `orders_daily` → `hive://analytics:9083` / `analytics.public.daily_sales` |
| 调度 | Airflow provider | `daily_sales.build_daily_sales` | `{dag_id}.{task_id}` | 不直接产生表级边，靠 `parent` 挂到子作业下面 |
| 查询 | Trino 插件 | 一次查询一个 Job | 由查询本身生成 | 读取查询涉及的表；刷物化视图时是一个固定名的作业 |

Airflow 和 Spark 这两条来自官方 Naming 规范：Airflow 任务名是 `{dag_id}.{task_id}`，Spark 作业名是 `{appName}.{command}.{table}`。dbt 不在规范里，作业名是集成自己拼的——`{database}.{schema}.{project}.{model}`，也就是 `analytics.public.mall.daily_sales`，比它写出的同名 Dataset（`analytics.public.daily_sales`）多一段 dbt project 名。

Job 的 namespace 和 Dataset 的 namespace 不是一回事。dbt 这一侧，作业 namespace 由 `OPENLINEAGE_NAMESPACE` 决定（默认 `default`），Dataset 的 namespace 则是数据源本身的地址，比如 `hive://analytics:9083`。

### 4.2 一条完整事件

上面那个 dbt 模型跑完，发出的事件大致长这样：

```json
{
  "eventType": "COMPLETE",
  "eventTime": "2026-12-28T03:20:11.482Z",
  "run": {
    "runId": "0194e7c5-6f21-7cc1-a740-9f7d0d6f8c93d"
  },
  "job": {
    "namespace": "analytics",
    "name": "analytics.public.mall.daily_sales"
  },
  "inputs": [{
    "namespace": "s3://lake",
    "name": "orders_daily"
  }],
  "outputs": [{
    "namespace": "hive://analytics:9083",
    "name": "analytics.public.daily_sales"
  }],
  "producer": "https://github.com/OpenLineage/OpenLineage/tree/1.56.0/integration/dbt",
  "schemaURL": "https://openlineage.io/spec/2-0-2/OpenLineage.json"
}
```

细节挂在 Facet 上，和第二章说的一样：

| 位置 | Facet | 这一条里的内容 |
|---|---|---|
| `run` | `parent` | 父作业 `airflow` / `daily_sales.build_daily_sales`，父 Run ID `0194e7c5-6f21-7cc1-a740-9f7d0d6f8a10` |
| `job` | `jobType` | `processingType=BATCH`、`integration=DBT`、`jobType=MODEL` |
| `job` | `sql` | dbt 编译后的模型 SQL |
| `output` | `outputStatistics` | 写入行数和字节数 |

`parent` 是把整条链串起来的关键。dbt 通过 `OPENLINEAGE_CONTEXT` 环境变量拿到父作业和父 Run 的标识，于是 Airflow 的任务、它拉起的 Spark 作业、再往下 dbt 的模型，在图上就成了有父子关系的三个 Job，而不是三个孤立的点。

![图 2：作业之间的父子关系由 parent Run Facet 串起来，和数据边是两回事](ol-lineage-02-jobs.svg)

### 4.3 同一张表的三种拼法

血缘图常常断在节点的名字上，而不是断在边上。同一张 Hive 表 `analytics.public.daily_sales`，三个生产者给出的身份并不相同：

| 生产者 | namespace | name |
|---|---|---|
| dbt 集成 | `hive://analytics:9083` | `analytics.public.daily_sales` |
| Hive 集成（按 Naming 规范） | `hive://analytics:9083` | `analytics.daily_sales` |
| Trino 集成 | `trino://analytics-trino:8080` | `hive.analytics.daily_sales` |

规范给的是「按数据源类型」的推荐拼法，各集成不一定照抄。接图前要按数据源把拼法统一，常见做法是在接收端做 namespace/name 归一化；不做的话，图上会出现三个「同一张表」的节点，边也就断在这里。

## 五、批处理、流和 OLAP 分别怎么映射

三种场景共用 `Job` / `Run` / `Dataset` 这套模型，差异落在 `jobType` Facet 的 `processingType` 和 `emissionPattern` 两个字段上。

### 5.1 批处理

批处理是默认形态：Job 是一次调度任务或一个 Spark 应用里的一个作业，Run 是那一次执行，事件按生命周期推进。

```json
"jobType": {
  "processingType": "BATCH",
  "integration": "AIRFLOW",
  "jobType": "TASK"
}
```

`emissionPattern` 描述事件什么时候发、每条事件是否自足：

```json
"emissionPattern": {
  "eventTrigger": "EVENT_BASED",
  "eventContentMode": "ACCUMULATIVE"
}
```

`EVENT_BASED` 表示状态变化时发事件，`ACCUMULATIVE` 表示单条事件可能只带部分信息，消费端要按 `runId` 把一个 Run 的多条事件合并起来。这也是最常见的形态：START 报输入，COMPLETE 补输出和统计值，终态一定是 `COMPLETE`、`FAIL` 或 `ABORT` 之一。

### 5.2 流

流式作业没有天然终点。Flink 作业、Spark Structured Streaming 应用、Kafka Streams 应用一旦启动就一直跑，Job 是「这个作业」，Run 是「这个作业的这次部署实例」，不是每条消息一个 Run。

```json
"jobType": {
  "processingType": "STREAMING",
  "integration": "FLINK",
  "jobType": "JOB",
  "emissionPattern": {
    "eventTrigger": "PERIODIC",
    "eventContentMode": "COMPLETE_SNAPSHOT",
    "windowDuration": 300
  }
}
```

三个字段的含义：

- `PERIODIC`：按固定间隔发事件，而不是等状态变化；
- `COMPLETE_SNAPSHOT`：每条事件自带一个时间窗内的完整状态，消费端可以独立处理，不必等前一窗；
- `windowDuration`：窗口长度，单位秒。

对消费端的影响很直接：不要等 `COMPLETE`，它可能永远不来；统计口径要按窗口累加，否则算的是「最后一个窗口」而不是「今天累计」。常驻微服务这类场景用 `processingType=SERVICE`，规则一样。

流式场景里的数据本身也是普通 Dataset。Kafka topic 按 `kafka://{bootstrap server host}:{port}` 加 topic 名来命名，读写它的 Flink 作业和写文件的批作业在图上是同一类节点。

Flink 集成还有一个实现细节：2.x 的连接器走 Flink 官方的 FLIP-314 原生接口，不用改业务代码，也支持 Flink SQL；1.x 的连接器基于 `JobListener`，拿不到血缘，需要在代码里把 `ExecutionEnvironment` 交给 `OpenLineageFlinkJobListener`，且不支持 Flink SQL。接流作业前先确认版本，这决定了你是否要动代码。

### 5.3 OLAP

OLAP 场景常常没有调度器，任务边界落在「一次查询」上。Trino 和 Presto 的事件监听器把每次查询当作一个 Job，查询的生命周期就是 Run 的生命周期：

```json
"jobType": {
  "processingType": "BATCH",
  "integration": "TRINO",
  "jobType": "QUERY"
}
```

事件形态和批处理一样是 `EVENT_BASED`：Trino 插件对每个查询发两条事件，`START` 和 `COMPLETE`（查询失败时是 `FAIL`），输入输出、schema、表级和列级血缘都在后者里。官方文档里写作 STARTED 和 SUCCEEDED/FAILED，但落到事件里的 `eventType` 是前面那六个值。

差异在 Dataset 的含义。OLAP 的数据集是 cube、视图或表，按 `trino://{host}:{port}` 加 `{catalog}.{schema}.{table}` 命名。OpenLineage 规范里没有专门的 cube、维度、度量抽象，所以 cube 在模型里就是一个 Dataset，它的维度和度量落在列上——`schema` Facet 描述有哪些列，`columnLineage` 描述这些列从哪来。

这带来一个实际差别：只拿到表级血缘时，你能回答「改这张表会影响哪些 cube」，但回答不了「改这个维度字段会影响哪些度量」。后者依赖列级血缘，而列级血缘能不能拿到，取决于查询引擎的集成深度。

列级血缘不一定靠解析 SQL 文本。OpenLineage 生态里有三条路子：

| 来源 | 谁在用 | 怎么拿 |
|---|---|---|
| 引擎的分析后计划 | Trino、Presto 插件 | 读引擎给的查询输出元数据，拿到每个输出列的来源列 |
| SQL 文本解析 | dbt 集成、Flink 的 JDBC source | 用 `openlineage-sql` 解析编译后的 SQL |
| 手工声明 | 自研脚本、BI 工具 | 自己填 `columnLineage` Facet |

Trino 和 Presto 走的是第一条路。插件从查询元数据里取每个输出列的来源列，SQL 文本只是顺带记录在 `sql` Facet 里。dbt 相反，它拿不到引擎计划，只能对编译后的 SQL 做解析。

两条路的精度差别在复杂 SQL 上很明显：文本解析看不见运行时的表达式展开、UDF 内部逻辑和动态拼出来的条件。所以能用引擎计划就别用文本解析。

列级血缘长什么样，看这张图：输出的每个列都指回它的来源列，`DIRECT` 表示直接取值，`INDIRECT` 表示通过过滤、聚合这类间接依赖。

![图 3：列级血缘把输出列映射回输入列，并标注 DIRECT 或 INDIRECT](ol-lineage-03-columns.svg)

另一种常见形态是 OLAP 存储作为批处理的输出：Spark 作业把结果写进 ClickHouse 或其他 OLAP 引擎，这时 cube 是那个批处理 Job 的输出 Dataset，血缘链和前面的批处理场景完全一致。

### 5.4 没有集成的引擎怎么办

不是所有分析型数据库都有 OpenLineage 集成。StarRocks 就是一个例子：OpenLineage 仓库里没有它的集成、命名规则和 JDBC extractor，StarRocks 上游提过的 OpenLineage 支持请求也在 2026 年 11 月因为长期无人跟进被标记过期关闭。厂商自家的血缘产品（阿里云 DataWorks、火山引擎 EMR 血缘探索）能覆盖 StarRocks，但那是各自的采集链路，吐的不是 OpenLineage 事件。

这种情况下有四条路可选，成本和精度依次递减：

| 路线 | 谁来产生事件 | 能拿到什么 | 代价 |
|---|---|---|---|
| 写入端上报 | Spark、Flink、dbt 等把数据写进 StarRocks 的一方 | 表级，部分场景有列级 | 不用碰 StarRocks，但漏掉直连查询 |
| 查询引擎转发 | 查询走 Trino 或 Presto | 列级，来自引擎的分析后计划 | 要改造接入方式 |
| 入口抓 SQL | JDBC 代理或应用侧埋点 | 表级 + 解析成功时的列级 | 覆盖全，但精度看 SQL 能不能解析 |
| FE 侧旁路 | 审计日志或云厂商的 statement 事件监听器 | 表级 + 解析成功时的列级 | 依赖厂商实现，输出格式不是 OpenLineage |

第一条最省事：血缘由「谁把数据写进去」负责报出，完全不碰 StarRocks。Spark 经 JDBC 写 StarRocks 时，Spark 集成会把目标表报成输出 Dataset——StarRocks 兼容 MySQL 协议，JDBC extractor 会把它命名成 `mysql://{fe_host}:9030` 加 `{database}.{table}`，要和查询侧统一成同一套拼法，图才连得起来。查询如果走 Trino 或 Presto，则由查询引擎的插件直接给出列级血缘，那是最准的一档。

第三条就是「proxy 加 SQL 解析」。它的精度边界很实在：表血缘可以靠任务上下游依赖拿到，字段血缘只能靠解析用户写的 SQL，SQL 解析不出来就没有字段血缘——火山引擎的 StarRocks 血缘文档就是这么描述的，而且涉及 external catalog 的 SQL 暂不支持字段血缘。

想同时做到「不动引擎」和「字段级血缘」，基本没有第三条路。精确的列级血缘依赖引擎暴露分析后的计划，Trino 的 `QueryOutputMetadata` 和 Presto 的同类接口就是这么给的，社区版 StarRocks 没有等价物。

### 5.5 三种场景对照

| 维度 | 批处理 | 流 | OLAP 查询 |
|---|---|---|---|
| Job | 一次调度任务 | 常驻作业 | 一次查询 |
| Run | 那一次执行 | 作业的部署实例 | 查询执行 |
| 终态事件 | 有 | 通常没有 | 有 |
| `processingType` | `BATCH` | `STREAMING` / `SERVICE` | `BATCH` |
| `eventTrigger` | `EVENT_BASED` | `PERIODIC` | `EVENT_BASED` |
| `eventContentMode` | `ACCUMULATIVE` | `COMPLETE_SNAPSHOT` | `ACCUMULATIVE` |
| Dataset 是什么 | 表、分区、文件 | topic、表 | cube、视图、表 |
| 消费端要点 | 按 `runId` 合并事件 | 按窗口累计 | 按查询维度建图 |

## 六、怎么接入和消费

优先找现成集成，而不是每个脚本手写事件。OpenLineage 项目和生态里已经覆盖了几类常见入口：

| 场景 | 接入方式 | 通常能拿到 |
|---|---|---|
| Apache Airflow | Airflow 2.7+ 的 OpenLineage provider | DAG 与任务层级、父 Run、任务状态 |
| Apache Spark | Spark Listener | 逻辑计划、表、schema、部分列级血缘 |
| dbt | `dbt-ol` 或 dbt 集成 | 模型血缘、SQL、测试结果 |
| Flink / 流处理 | Flink 集成 | 作业、连接器、周期性事件 |
| Great Expectations | Action | 输入数据质量指标和断言 |
| 自建脚本 | Python / Java / Go 客户端 | 手工声明的 Job、输入、输出 |

拿 Python 客户端演示最小事件时，代码大概是：

```python
from datetime import datetime, timezone

from openlineage.client import OpenLineageClient
from openlineage.client.event_v2 import (
    InputDataset, Job,
    OutputDataset, Run,
    RunEvent, RunState,
)
from openlineage.client.uuid import generate_new_uuid

client = OpenLineageClient(config={
    "transport": {
        "type": "http",
        "url": "http://localhost:5000",
        "endpoint": "api/v1/lineage",
    }
})

producer = "https://example.com/finance-etl/v1.2.0"
db = "postgres://orders-db:5432"
run = Run(runId=str(generate_new_uuid()))
job = Job(namespace="finance-scheduler", name="orders_etl.merge_orders")
orders = InputDataset(namespace=db, name="finance.public.orders")
daily = OutputDataset(namespace=db, name="finance.public.order_daily")

client.emit(RunEvent(
    eventType=RunState.START,
    eventTime=datetime.now(timezone.utc).isoformat(),
    run=run,
    job=job,
    producer=producer,
))

client.emit(RunEvent(
    eventType=RunState.COMPLETE,
    eventTime=datetime.now(timezone.utc).isoformat(),
    run=run,
    job=job,
    producer=producer,
    inputs=[orders],
    outputs=[daily],
))
```

生产链路里通常不需要这么手工。Spark 集成会挂在 driver 的 listener 上，Airflow provider 会挂在任务生命周期上，dbt 集成会在运行模型时发事件。客户端的作用是给没有现成 hook 的系统一个出口。

传输层也可以按环境选择。HTTP 适合直接发给 catalog 或 Marquez；Kafka 适合多消费者和解耦；`console` 适合本地排障；`file` 可以先落地成 JSONL 再异步处理；`composite` 能同时发到多个目标。Python 客户端没有找到配置时默认走 `ConsoleTransport`，所以第一次调试不用急着搭后端。

如果要本地试，可以直接起 Marquez，把客户端指向它的 lineage API；也可以写一个几十行的 HTTP 服务，把 JSONL 打到日志里。OpenLineage API 本身有 OpenAPI 定义，不必先接入完整的 catalog。

## 七、血缘图怎么查

写入端只管发事件，血缘图存在哪、怎么查，是后端的事。OpenLineage 规范刻意不定义查询接口——它只规定「怎么描述一次数据加工」，存储和查询留给实现。

但不管后端用什么存，图里常见的是四类节点、四种边。先看这个抽象模型，再看它怎么落成具体实现。

### 7.1 图数据模型

| 节点 | 身份 | 在事件里对应 |
|---|---|---|
| **Dataset** | namespace + name | `inputs`、`outputs` 里的元素 |
| **Job** | namespace + name | `job` |
| **Run** | runId | `run` |
| **Column** | dataset + field | `schema`、`columnLineage` 里的字段 |

| 边 | 方向 | 来源 |
|---|---|---|
| **READS** | Job → Dataset | `inputs` |
| **WRITES** | Job → Dataset | `outputs` |
| **SPAWNED** | Run → Run | `parent` Run Facet |
| **DERIVED_FROM** | Column → Column | `columnLineage` |

Job 和 Run 的父子关系单独画过（见图 2），图数据模型的主体长这样：

![图 4：血缘图的节点和边。Job 读写的 Dataset，Dataset 的字段之间由 DERIVED_FROM 连起来](ol-lineage-04-model.svg)

### 7.2 典型问题怎么表达

边的方向定下来之后，两类最常见的问题就只是「往哪边走」：

| 典型问题 | 起点 | 走法 | 用在哪 |
|---|---|---|---|
| 数据溯源：这批数据是谁算出来的 | Dataset | 沿 WRITES 反向，再看该作业的输入 | 口径核对、审计 |
| 影响分析：改这张表谁受影响 | Dataset | 沿 READS 反向，可以继续递归 | 变更评估、回归范围 |
| 某次运行的来龙去脉 | Run | 取该 Run 的 inputs/outputs，再展开作业 | 排障、复现 |
| 字段级影响：改这个字段影响哪些指标 | Column | 沿 DERIVED_FROM 反向 | 指标变更、schema 演进 |

写成图查询的样子大致是这样（示意语法，各后端写法不同）：

```
MATCH (d:Dataset {name: 'daily_sales'})
      <-[:READS]-(j:Job)
      <-[:READS]-(up:Job)
RETURN up.namespace, up.name
```

落到具体存储上就三条路：

| 落地方式 | 适合什么 | 长什么样 |
|---|---|---|
| 后端自带查询 API | 已经在用某个 catalog | Marquez、DataHub 的 GraphQL，OpenMetadata 的 REST |
| 自己写图查询 | 图数据库 | Cypher / GQL 风格的遍历 |
| 自己写 SQL | 关系库存边表 | 递归 CTE 沿边表走 |

### 7.3 以 Marquez 为例

Marquez 是参考实现，把上面的模型落成关系库里的节点表加边表：

| 存储 | 表 | 内容 |
|---|---|---|
| 节点 | `datasets`、`jobs`、`job_versions`、`runs` | 数据集、作业及其版本、运行实例 |
| 边 | `job_versions_io_mapping` | `job_version` × `dataset` × `io_type`，类型是 INPUT 或 OUTPUT |
| 列级边 | `column_lineage` | 输出字段指向输入字段，带 `transformation_type` |
| 原始事件 | `lineage_events` | 收到的 OpenLineage 事件原文，方便回放 |

写入端点在 `/api/v1/lineage`，查询端点在 `/api/v1-beta/graphql`。下面几个查询都在 Marquez 0.51.1 加 Postgres 14 上真实跑过，喂进去的就是第四章那几条事件。

**查一个作业的输入输出**

```graphql
query {
  job(namespace: "analytics", name: "analytics.public.mall.daily_sales") {
    name
    currentVersion {
      version
      inputs { name }
      outputs { name }
    }
  }
}
```

返回的 `currentVersion` 就是这个作业当前版本的输入和输出：

```json
{
  "data": {
    "job": {
      "name": "analytics.public.mall.daily_sales",
      "currentVersion": {
        "version": "f3e4c762-a4b3-3910-bd28-c1aeeb7efae1",
        "inputs": [{ "name": "orders_daily" }],
        "outputs": [{ "name": "analytics.public.daily_sales" }]
      }
    }
  }
}
```

**查一张表的上下游**

`lineageFromJob` 以作业为中心把邻居节点拉出来，`depth` 控制跳几层：

```graphql
query {
  lineageFromJob(namespace: "spark://analytics-prod",
                 name: "orders_etl.sql.orders_daily", depth: 3) {
    graph {
      __typename
      ... on DatasetLineageEntry { name namespace type }
      ... on JobLineageEntry { name namespace type }
    }
  }
}
```

节点用 `__typename` 区分是 DATASET 还是 JOB，这正是前面那类血缘图的数据来源：

```json
{
  "data": {
    "lineageFromJob": {
      "graph": [
        { "__typename": "JobLineageEntry",
          "name": "orders_etl.sql.orders_daily",
          "namespace": "spark://analytics-prod", "type": "JOB" },
        { "__typename": "DatasetLineageEntry",
          "name": "orders_daily",
          "namespace": "s3://lake", "type": "DATASET" },
        { "__typename": "DatasetLineageEntry",
          "name": "shop.orders_raw",
          "namespace": "mysql://shop-db:3306", "type": "DATASET" },
        { "__typename": "DatasetLineageEntry",
          "name": "shop.products",
          "namespace": "mysql://shop-db:3306", "type": "DATASET" }
      ]
    }
  }
}
```

**影响分析：沿边表递归查下游**

真正的问题通常是「改这张表会影响谁」。既然边在表里，一段递归 CTE 就能走到底——输出里的 `depth` 就是影响链条的层数：

```sql
WITH RECURSIVE down(job_id, depth, path) AS (
    SELECT j.uuid, 1, ARRAY[j.uuid]
    FROM job_versions_io_mapping m
    JOIN job_versions jv ON jv.uuid = m.job_version_uuid
    JOIN jobs j ON j.uuid = jv.job_uuid
    JOIN datasets_view d ON d.uuid = m.dataset_uuid
    WHERE m.io_type = 'OUTPUT'
      AND d.namespace_name = 's3://lake' AND d.name = 'orders_daily'
    UNION ALL
    SELECT j.uuid, dn.depth + 1, dn.path || j.uuid
    FROM down dn
    JOIN job_versions jv ON jv.job_uuid = dn.job_id
    JOIN job_versions_io_mapping om
      ON om.job_version_uuid = jv.uuid AND om.io_type = 'OUTPUT'
    JOIN job_versions_io_mapping im
      ON im.dataset_uuid = om.dataset_uuid AND im.io_type = 'INPUT'
    JOIN job_versions jv2 ON jv2.uuid = im.job_version_uuid
    JOIN jobs j ON j.uuid = jv2.job_uuid
    WHERE NOT (j.uuid = ANY(dn.path))
)
SELECT DISTINCT dn.depth, j.namespace_name, j.name
FROM down dn JOIN jobs j ON j.uuid = dn.job_id
ORDER BY dn.depth, j.name;
```

跑出来的结果是三层，正好对上第四章那条链路：

```
 depth |         job_ns         |             job
-------+------------------------+-----------------------------
     1 | spark://analytics-prod | orders_etl.sql.orders_daily
     2 | analytics              | analytics.public.mall.daily_sales
     3 | trino                  | refresh_materialized_view
```

### 7.4 三个容易搞错的地方

1. **查到的默认是「当前状态」。** `job.currentVersion`、`dataset.currentVersion` 给的是最新版本，历史版本藏在 `versions` 数组和 `runs` 里。做「上个月这张表的血缘是什么样」这种问题，要自己去翻版本，不能拿当前图当历史。
2. **作业跑成功不等于事件写成功。** 投递失败时的行为取决于各集成的配置，可能只记一条日志了事。图上缺了一块时，先去看事件有没有真的送到后端，而不是先怀疑采集代码。
3. **别把 GraphQL 字段名当成通用契约。** DataHub、OpenMetadata 各有自己的查询 API，字段名不通用；OpenLineage 事件只是它们的输入格式之一。真正跨后端通用的只有事件本身。

至于后端自身的坑——比如 Marquez 0.51.1 的 `/api/v1/lineage` 只收单条事件、`dataset(namespace, name)` 拼错 SQL 别名——那是版本问题，不是协议问题，遇到查一下对应版本的 release note 就行。

## 八、边界和常见误读

OpenLineage 解决的是**任务运行时的血缘声明**，不是所有数据治理问题的总协议。接入前值得先确认几个边界：

1. **它不自动发现所有访问。** 没有被 hook 或手工 emit 的读取不会出现在图里。审计用户查询，还是要看数据库审计日志。
2. **表级血缘比列级血缘成熟。** `inputs` 和 `outputs` 是核心；列级血缘依赖引擎或 SQL 解析器的支持。
3. **Dataset 命名决定图能不能连。** 同一张物理表在不同生产者里要有稳定的 namespace 和 name，否则格式合法也会画出孤岛。
4. **不是所有 Run 都有终态。** 流式任务、常驻服务通常按窗口发快照，消费端不能只等 `COMPLETE`。
5. **Facet 能力要逐项确认。** 官方文档维护了能力矩阵，但不同版本、算子和连接器的覆盖差别很大，升级前要验证你关心的 Facet。

最后一个常见误读是把 OpenLineage 和数据 catalog 混为一谈。OpenLineage 负责定义「怎么说清楚一次数据加工」，Marquez 这类后端负责收集和展示，DataHub、OpenMetadata 负责把事件映射进各自的资产模型。把它当成协议看，选型和排障都会清楚很多。

如果只能带走五句话：

1. **核心契约很小：Job、Run、Dataset、RunEvent。** 身份和状态先稳定，细节再扩展。
2. **血缘要采运行时事实。** 静态解析负责设计态，OpenLineage 补上实际执行、失败和重试。
3. **Facet 是版本化扩展点。** SQL、质量、列级血缘不必挤进主 schema。
4. **命名和集成能力决定价值。** 事件合法只是最低要求，图连得起来、细节够用才是目标。
5. **三种场景共用一套模型。** 批处理、流、OLAP 的差异只落在 `jobType` Facet 的 `processingType` 和 `emissionPattern` 上。

> **一句话总结**：OpenLineage 只管「这次加工读了什么、写了什么」，用什么存、怎么查是后端的事；
> 真正决定血缘图好不好用的，是各生产者能不能把 namespace 和 name 拼成同一套。

## 参考资料

- [OpenLineage 官方站点](https://openlineage.io/)
- [Object Model 规范](https://openlineage.io/docs/spec/object-model/)
- [Run Cycle 规范](https://openlineage.io/docs/spec/run-cycle/)
- [Naming 规范](https://openlineage.io/docs/spec/naming/)
- [Job Type Facet](https://openlineage.io/spec/facets/2-0-4/JobTypeJobFacet.json)
- [Python 客户端配置](https://openlineage.io/docs/client/python/configuration)
- [OpenLineage 集成文档](https://openlineage.io/docs/integrations/)
- [Airflow provider 文档](https://airflow.apache.org/docs/apache-airflow-providers-openlineage/stable/index.html)
- [dbt 集成文档](https://openlineage.io/docs/integrations/dbt/)
- [Flink 集成文档](https://openlineage.io/docs/integrations/flink/about/)
- [Trino 集成文档](https://openlineage.io/docs/integrations/trino/)
- [Presto 集成文档](https://openlineage.io/docs/integrations/presto/)
- [Marquez 项目](https://marquezproject.ai/)
- [Marquez 的 GraphQL schema](https://github.com/MarquezProject/marquez/blob/main/api/src/main/resources/schema.graphqls)
- [DataHub 的 OpenLineage 集成](https://github.com/datahub-project/datahub/blob/master/docs/lineage/openlineage.md)
- [OpenMetadata 的 OpenLineage 兼容性](https://docs.open-metadata.org/how-to-guides/data-lineage/openlineage)

