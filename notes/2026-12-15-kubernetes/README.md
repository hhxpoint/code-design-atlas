## 一句话定位

Kubernetes 最值得学的不是「能编排容器」，而是它把「让一群机器维持某个状态」这件没有终点的事，压缩成了一个**可以被无限重放、天然幂等、出错后自己恢复**的机械循环。当你的系统要管理的是成百上千个会自己漂移的对象——配置下发、任务调度、租户资源、任何需要「最终达到某状态」的后台平面——这套「期望状态 + 调谐循环 + 共享缓存 + 按 key 去重队列」的组合，是一份被生产验证过十几年的蓝图。

## 项目名片

| 项目 | Kubernetes |
| --- | --- |
| 仓库 | https://github.com/kubernetes/kubernetes |
| Star | 128,903（2026-12-15 现场 `gh api` 核实） |
| 主语言 | Go（源码在 `staging/src/k8s.io/` 下按独立模块组织） |
| 作者/组织 | 源于 Google Borg 经验，现由 CNCF 与全球社区维护 |
| 诞生 | 2014-06-06（GitHub 仓库创建时间，现场核实） |
| 默认分支 | `master`；本篇所有锚点均核实自该分支的当前源码 |
| 许可证 | Apache-2.0 |
| 解决的痛点 | 大规模集群里对象会失败、会被误删、会乱序变更；靠「下发一条命令然后祈祷成功」无法收敛，必须持续把实际状态推向期望状态 |
| 一手材料 | `pkg/controller/deployment/deployment_controller.go`、`staging/src/k8s.io/client-go/tools/cache/{reflector,delta_fifo,shared_informer,controller,store}.go`、`staging/src/k8s.io/client-go/util/workqueue/`、`staging/src/k8s.io/client-go/tools/leaderelection/`、`pkg/scheduler/framework/runtime/`，以及官网 `content/en/docs/concepts/architecture/controller.md`、`leases.md` |

## 它面对的核心难题

**没有「执行成功」这个终点。** 一条命令发出去，可能没送达、送达了但执行到一半失败、执行成功了但回包丢了，还可能对象随后被别的操作改掉。命令式系统把这些都当成异常分支，越补越复杂。Kubernetes 换了个问法：不追问「上一条命令成功了吗」，而是反复问「当前实际状态和期望状态一样吗」。官方文档把这一点讲得很直白：对象的 `spec` 表达期望状态，控制器的职责是让实际状态靠近它（`website content/en/docs/concepts/architecture/controller.md`，Desired versus current state 一节）。

**事件会重复、乱序、丢失，还不能丢掉变更。** watch 连接会断，断了之后只能重新 LIST；LIST 到的是全量快照，中间发生过什么并不知道。更麻烦的是，周期性 resync 会产生「其实什么都没变」的事件——如果给它们和真实变更同等对待，控制器会陷入无意义的全量重算。

**一个对象的多个下游资源都要影响它。** Deployment 拥有 ReplicaSet，ReplicaSet 拥有 Pod。Pod 被删了、ReplicaSet 副本数变了，最终都要让 Deployment 重新算一次账。为每个资源写一套独立状态机，等于把同一个一致性问题写三遍。

**控制平面自己也是分布式系统。** 控制器多副本部署才能高可用，但同一时刻只能有一个实例在写，否则两个副本互相打架。而集群里的时钟并不可信，不能用「谁的时间戳更新」来判断谁该掌权。

**最后，调度和准入策略永远有下一个需求。** 如果每种调度算法、每条准入规则都改核心代码，项目很快就会被 fork 成一堆互不兼容的发行版。

这五条约束共同逼出了下面这套架构。

## 整体架构

```mermaid
flowchart TB
  subgraph APIL["API 层"]
    CLIENT["kubectl / 其他客户端"]
    API["kube-apiserver<br/>Scheme 编解码 + Admission 两阶段链"]
    ETCD[("etcd<br/>持久化 + resourceVersion")]
  end

  subgraph CACHE["共享缓存层 client-go/tools/cache"]
    REF["Reflector.ListAndWatchWithContext<br/>LIST 一次 → WATCH 增量"]
    FIFO["DeltaFIFO<br/>Added/Updated/Deleted/Replaced/Sync"]
    IDX[("Indexer 本地缓存 + ByIndex")]
    PROC["sharedProcessor.distribute<br/>一份通知扇出给多个 listener"]
  end

  subgraph CTRL["控制器层"]
    Q["TypedRateLimitingQueue<br/>dirty + processing 双集合"]
    WORKER["DeploymentController<br/>processNextWorkItem → syncDeployment"]
    WRITEBACK["写回 spec / status"]
  end

  subgraph SCHED["调度层"]
    REG["Registry.Register / PluginFactory"]
    FW["Scheduler Framework<br/>QueueSort → PreFilter → Filter → Score → Permit"]
  end

  subgraph HA["选主"]
    LEASE[("Lease<br/>holderIdentity + renewTime")]
    ELECT["LeaderElector.tryAcquireOrRenew"]
  end

  CLIENT --> API --> ETCD
  API -->|watch 流| REF --> FIFO --> IDX --> PROC
  PROC --> Q --> WORKER
  WORKER -->|List/Get 走本地 lister| IDX
  WORKER --> WRITEBACK --> API
  REG --> FW
  API --> LEASE
  ELECT --> LEASE
  ELECT -->|OnStartedLeading| WORKER
```

数据流的方向很关键：**读几乎从不打 apiserver，写才回 apiserver**。控制器眼里的「当前状态」是本地 Indexer 缓存，而期望状态来自从缓存读到的对象 `spec`；只有把收敛结果写回去时才走网络。事件在这里的角色被降级成「叫醒某个 key」，不再携带业务数据。

## 架构设计思想

### 1. 期望状态驱动的调谐循环（Level-triggered Reconciliation）

**它是什么**：控制器不消费「命令」，只消费一个对象的 key。拿到 key 后从 lister 重新读出对象当前状态，与期望状态比较，执行差异修正，然后结束。下一次事件来了再来一遍，永远不问「上次做到哪了」。

**为什么这么设计**：level-triggered（按当前电平行动）和 edge-triggered（按边沿行动）的差别，在这里就是自愈能力的差别。边沿事件丢了就永远丢了；电平状态只要还在，下一轮循环就会重新读到。代价是每次都要重新计算一遍全量差异，比「记住上次进度接着做」更费 CPU——Kubernetes 用共享缓存和按 key 去重把这部分成本压了下来。官方文档明确把它类比为恒温器：读温度（实际状态）、对比设定值（期望状态）、开关设备（修正动作），如此循环。

**代码锚点**：`pkg/controller/deployment/deployment_controller.go` 的 `DeploymentController.processNextWorkItem` 只取 `key`，`syncDeployment` 用 `dc.dLister.Deployments(namespace).Get(name)` 从缓存读全量对象；注释写明 `This function is not meant to be invoked concurrently with the same key`。官网一手材料：`content/en/docs/concepts/architecture/controller.md` 的 control loop / Desired versus current state 两节。

**可迁移场景**：配置中心客户端（目标是目标配置全集，不是「下发第 N 条配置」）、K8s Operator、数据同步任务、任何补偿事务（saga）的兜底重放器。

### 2. 把多层事件归一化为拥有者的 key

**它是什么**：Deployment 控制器同时监听 Deployment、ReplicaSet、Pod 三类 informer，但三类事件最终都只做一件事——把「拥有它的那个 Deployment」的 `namespace/name` 塞进同一条队列。事件本身的数据被丢弃。

**为什么这么设计**：父子资源的状态变化，本质上都会影响父对象的收敛决策。如果每个资源各写一套状态机，就要处理三份「什么时候算完成」的判断；归一化为 key 后，只剩一个决策点。代价是每次唤醒都要重新遍历相关的 ReplicaSet 和 Pod（由 `getReplicaSetsForDeployment`、`getPodMapForDeployment` 完成），但换来的是「任一环节出错，下一轮自动重算」的强鲁棒性。

**代码锚点**：`pkg/controller/deployment/deployment_controller.go` 的 `NewDeploymentController` 为三个 informer 注册 handler（`addDeployment` / `addReplicaSet` / `deletePod` 等）；`enqueue` 用 `controller.KeyFunc` 生成 key；`getDeploymentsForReplicaSet`、`getDeploymentForPod`、`resolveControllerRef` 完成从子到父的归属解析。删除事件的处理注释更直接：`This will enter the sync loop and no-op, because the deployment has been deleted from the store`——用空转换掉分支判断。

**可迁移场景**：订单-子订单-物流单的状态机、父任务与子任务的工作流引擎、任何有 OwnerReference 语义的领域模型。

### 3. 一份 watch、多个消费者：Informer 共享缓存与扇出

**它是什么**：每种资源只有一个 Reflector 做 LIST + WATCH；变更写进 DeltaFIFO，消费后落到 Indexer 本地缓存；同一个对象的一次变化由 `sharedProcessor` 分发给所有注册过的 listener。

**为什么这么设计**：如果有 N 个控制器各自 watch 同一种资源，apiserver 就要维持 N 条连接、发送 N 份相同事件。共享一份 watch、本地缓存负责读，把「网络放大」变成「内存换带宽」。resync 机制则提供周期性兜底：即便 watch 漏了什么，过一阵子也会靠本地缓存重放一次。代价是每个 informer 都要在客户端驻留该类资源的全量对象，集群规模上去后内存相当可观。

**代码锚点**：`staging/src/k8s.io/client-go/tools/cache/reflector.go` 的 `Reflector.ListAndWatchWithContext`、`watchWithResync`；`tools/cache/delta_fifo.go` 的类型注释直接列出设计目标：`You want to process every object change (delta) at most once` / `you want to see everything that's happened to it since you last processed it`；`tools/cache/shared_informer.go` 的 `sharedIndexInformer.RunWithContext` 把 `Process` 设成 `handleDeltas`，`sharedProcessor.distribute` 按 listener 是否请求 resync 决定是否投递。`waitForCacheSync` 系列函数保证控制器在缓存同步完成前不开始工作。

**可迁移场景**：行情/配置的广播式客户端、多模块订阅同一数据源的事件总线、需要「读多写少 + 最终一致」的任何本地镜像。

### 4. Scheme 注册表 + Admission 两阶段链

**它是什么**：`runtime.Scheme` 是一张注册表，把 GVK（Group/Version/Kind）映射到 Go 类型，并集中管理跨版本转换、默认值和校验函数；API server 的准入控制把 handler 排成链，`Admit` 做变更（mutating）、`Validate` 做校验（validating），两段分开跑，遇错立即短路。

**为什么这么设计**：API 要活十年以上，多版本必须共存；而配额、默认标签、注入 sidecar 这类横切策略，塞进每个业务 handler 会立刻失控。把「类型与版本」收敛到 Scheme，把「策略」收敛到有序链，业务代码就只剩下真正的业务。代价是注册必须在启动期完成——源码注释明确写着 `Schemes are not expected to change at runtime and are only threadsafe after registration is complete`，运行期动态加类型是不被支持的。

**代码锚点**：`staging/src/k8s.io/apimachinery/pkg/runtime/scheme.go` 的 `Scheme` 结构体（`gvkToType` / `typeToGVK` 双向映射）、`AddKnownTypes`、`ConvertToVersion`、`Default`、`Validate`；`staging/src/k8s.io/apiserver/pkg/admission/chain.go` 的 `chainAdmissionHandler.Admit` / `Validate`，两者都会先 `handler.Handles(a.GetOperation())` 过滤，再按 mutating/validating 接口断言执行。

**可迁移场景**：多版本 API 网关、需要插件化策略（鉴权/限流/审计）的服务、任何「对象结构会演进十年」的配置系统。

### 5. 按阶段切分的插件框架，而不是 if-else 调度器

**它是什么**：Scheduler Framework 把一个 Pod 的调度切成 QueueSort、PreFilter、Filter、PostFilter、PreScore、Score、Permit 等扩展点；每个阶段是一组插件，插件通过 `Registry.Register` 注册为 `PluginFactory`，由 profile 决定启用哪些、权重多少。

**为什么这么设计**：调度策略是典型的「需求无穷、核心不能改」。阶段化之后，亲和性、污点、资源均衡各自只解决一个正交问题，可以自由组合与替换；新增策略不需要 fork 调度器。代价是插件之间的隐式契约变多——比如 PreFilter 可以通过 `PreFilterResult` 让某些插件被跳过（`state.SetSkipFilterPlugins`），不熟悉框架的人容易写出相互干扰的插件。

**代码锚点**：`pkg/scheduler/framework/runtime/framework.go` 的 `frameworkImpl` 持有 `queueSortPlugins`、`filterPlugins`、`scorePlugins`、`permitPlugins` 等一整排切片，`NewFramework` 按 profile 装配并校验权重；`pkg/scheduler/framework/runtime/registry.go` 的 `Registry` 是 `map[string]PluginFactory`，`Register` 对重名直接报错，`Merge` 用于叠加插件集。

**可迁移场景**：规则引擎、CI/CD 流水线、推荐排序系统、任何「流程固定但每步策略可变」的处理管道。

## 代码设计思想

### 1. dirty + processing 双集合：去重且可重入的 workqueue

**它是什么**：队列不是一个简单的 slice。`Typed[T]` 同时维护 `dirty`（需要被处理）和 `processing`（正在被处理）两个集合：`Add` 时若已在 dirty 就直接返回；若正在 processing 则只标 dirty、不入队；`Done` 时若发现 key 又变 dirty，再重新入队。

**为什么这么设计**：同一个对象在处理的 200ms 内又变了三次，正确的结果是「再处理一次最终状态」，而不是并发跑三份、也不是把变化丢掉。双集合用极小的状态机把这两个需求同时满足了。`doc.go` 把这个契约浓缩成 Fair（按加入顺序）、Stingy（同一 item 不并发、重复 Add 只处理一次）、多生产者多消费者且允许处理中重新入队。

**代码锚点**：`staging/src/k8s.io/client-go/util/workqueue/queue.go` 的 `Typed.Add` / `Typed.Get` / `Typed.Done`，以及 `dirty` / `processing` 两个 `sets.Set[T]` 字段；同目录 `doc.go` 的四条契约注释。

**可迁移场景**：任何「消息按业务主键合并」的消费者、定时器触发的后台任务、需要处理中变更重放的同步器。

### 2. 重试策略：按对象指数退避 + 全局令牌桶 + 硬上限丢弃

**它是什么**：默认控制器限速器把两个退避源取最大值：单个对象按失败次数 `baseDelay * 2^n` 退避，以及一个全局 10 qps / burst 100 的令牌桶。控制器再叠一层 `maxRetries`，超过就 `Forget` 彻底丢弃。

**为什么这么设计**：只做按对象退避，一个坏对象会疯狂重试打爆 API；只做全局限流，一个持续失败的对象会永久霸占队列。两者取大值，既公平又自保护。但有上限意味着「放弃」是设计的一部分——无限重试只会让队列永远排不空。

**代码锚点**：`staging/src/k8s.io/client-go/util/workqueue/default_rate_limiters.go` 的 `DefaultTypedControllerRateLimiter`（`NewTypedItemExponentialFailureRateLimiter[T](5*time.Millisecond, 1000*time.Second)` 与 `rate.NewLimiter(rate.Limit(10), 100)` 经 `NewTypedMaxOfRateLimiter` 组合）；`pkg/controller/deployment/deployment_controller.go` 的 `maxRetries = 15`，其注释直接列出了 5ms→82s 的完整退避序列，`handleErr` 里用 `NumRequeues(key) < maxRetries` 决定 `AddRateLimited` 还是 `Forget`。

**可迁移场景**：消息队列消费重试、外部 API 调用退避、爬虫抓取失败处理——凡是「失败会反复发生」的地方都该同时设单实体退避、全局速率和放弃阈值。

### 3. 用 DeltaType 和 resourceVersion 区分真实变更与兜底重放

**它是什么**：DeltaFIFO 给每个变化打类型标签：`Added` / `Updated` / `Deleted` / `Replaced` / `Sync` / `Bookmark` 等。`sharedIndexInformer.OnUpdate` 比较新旧对象的 `resourceVersion`，相等就判定为 Sync 事件，只投递给显式请求了 resync 的 listener。

**为什么这么设计**：周期性 resync 的目的只是「防止漏事件」，它本身不代表状态变了。如果无差别广播，每个 listener 都要做一次无效的全量重算，集群越大浪费越惊人。用 resourceVersion 是否变化来判定，既不需要额外协议字段，又能精确区分「服务端真的推进了状态」和「本地兜底重放」。

**代码锚点**：`staging/src/k8s.io/client-go/tools/cache/delta_fifo.go` 的 `DeltaType` 常量定义与 `DeltaFIFO` 类型注释；`staging/src/k8s.io/client-go/tools/cache/shared_informer.go` 的 `OnUpdate`（`accessor.GetResourceVersion() == oldAccessor.GetResourceVersion()` 判定 isSync）与 `sharedProcessor.distribute(obj, sync)` 的三分支投递；`processorListener.pop` 用 `pendingNotifications` 环形缓冲在慢 handler 与快速事件流之间做背压，避免一个慢消费者阻塞全局扇出。

**可迁移场景**：CDC 里的 heartbeat 与真实 change 分流、缓存刷新与失效通知的区分、任何「兜底扫描」与「增量事件」共存的系统。

### 4. 共享缓存只读约定：取出即 DeepCopy

**它是什么**：`syncDeployment` 从 lister 拿到对象后，第一件事是 `d := deployment.DeepCopy()`，注释只有一句：`Deep-copy otherwise we are mutating our cache`。

**为什么这么设计**：lister 返回的是全局共享 Indexer 里的对象指针，多个 worker 并发读。任何原地修改都会变成数据竞争，更糟的是「半个控制器算出来的中间态」会被另一个控制器当成事实读走。用深拷贝把「读缓存」和「改工作副本」彻底分开，是这份代码里最便宜也最关键的隔离手段。

**代码锚点**：`pkg/controller/deployment/deployment_controller.go` 的 `syncDeployment` 中 `deployment.DeepCopy()`；配套的 `staging/src/k8s.io/client-go/tools/cache/store.go` 提供 `Indexer` / `ByIndex` 等只读查询接口。

**可迁移场景**：多 worker 共享内存缓存、不可变状态快照、任何「读出来要改一改再用」的场景——默认拷贝，除非明确知道不会改。

### 5. 用装饰器把可观测性从插件业务里剥离

**它是什么**：调度框架在装配插件时，把每个插件包一层 `instrumentedXxxPlugin`：外层只做 `metric.Inc()`，然后原样委派给内层插件；`PreFilter` / `PreScore` 还要判断 `status.IsSkip()` 才计数。

**为什么这么设计**：如果让每个插件作者自己埋点，指标名、计数时机、跳过语义必然五花八门。框架统一包裹，保证所有插件自动获得一致的指标，且插件实现完全不需要知道监控的存在。这是装饰器模式在大型插件系统里最划算的用法之一。

**代码锚点**：`pkg/scheduler/framework/runtime/instrumented_plugins.go` 的 `instrumentedFilterPlugin.Filter`（`p.metric.Inc()` 后 `return p.FilterPlugin.Filter(...)`）与 `instrumentedPreFilterPlugin.PreFilter`；`pkg/scheduler/framework/runtime/framework.go` 的 `NewFramework` 中把 `f.filterPlugins[i]` 等替换为包装后的实例。

**可迁移场景**：给所有 RPC handler 自动加耗时统计、给所有策略插件自动加调用次数、任何「横切关注点不该污染业务实现」的地方。

### 6. 泛型升级用类型别名保住旧 API

**它是什么**：workqueue 已经全面泛型化——核心类型是 `Typed[T comparable]`，但 `Type` 仍是 `Typed[any]` 的别名，`RateLimiter` 仍是 `TypedRateLimiter[any]` 的别名；旧构造函数标为 Deprecated 但继续可用，新代码用 `NewTyped[T]`、`DefaultTypedControllerRateLimiter[T]`。Deployment 控制器已经切到 `NewTypedRateLimitingQueueWithConfig[string]`。

**为什么这么设计**：这是一个被几万个下游依赖的基础库，一夜之间改成 `Typed[T]` 会让所有用户编译失败。用类型别名做「同一份实现、两套入口」，让旧代码零改动、新代码拿到编译期类型安全。迁移成本被摊薄，而不是一次性转嫁给社区。

**代码锚点**：`staging/src/k8s.io/client-go/util/workqueue/queue.go` 的 `type Type = Typed[any]`、`NewTyped[T comparable]`；`default_rate_limiters.go` 的 `type RateLimiter = TypedRateLimiter[any]` 与 `DefaultTypedControllerRateLimiter[T]`（旧版 `DefaultControllerRateLimiter` 标注 Deprecated）；`pkg/controller/deployment/deployment_controller.go` 的 `workqueue.NewTypedRateLimitingQueueWithConfig[string]`。

**可迁移场景**：给广泛使用的内部库引入泛型、从 `interface{}` API 迁移到类型安全 API、任何需要长期兼容下游的公共接口演进。

## 精华提炼 / 可迁移清单

1. 先把系统定义成「不断逼近期望状态」，再写命令——level-triggered 是分布式自愈的地基。
2. 事件只负责叫醒，业务数据永远从可信的当前状态源重新读取。
3. 父子资源的变化统一归一化为拥有者的 key，一个工作单元只有一个决策点。
4. 处理中的对象再次变更必须重新排队：既不能并发双跑，也不能悄悄丢弃。
5. 重试同时设置单实体指数退避、全局速率上限和放弃阈值，缺一个都会在生产上出事。
6. 兜底重放要和真实变更区分开，否则周期性任务会把系统拖垮。
7. 共享缓存一律只读；要修改就先深拷贝，别相信「我这个 worker 不会改」。
8. 策略系统按阶段切扩展点、用注册表装配，把横切关注点用装饰器织入。
9. 公共库做类型升级时用别名保留旧入口，把迁移成本留给自己而不是下游。

## 边界与代价

**调谐循环不是免费的。** 每次都从状态重新计算，意味着事件风暴时会有大量重复计算；Kubernetes 靠工作队列去重、本地缓存和二级索引缓解，但这些机制本身也是复杂度。小规模、状态简单的系统照搬全套，属于过度设计。

**它只给最终一致，不给强一致。** 从 spec 变更到 status 反映，中间必然有窗口期；多个控制器同时写同一对象仍会互相覆盖，需要靠 OwnerReference、资源版本和约定来规避。官网文档也直说 control loop 自动修复故障「意味着」存在延迟。

**Leader election 不是 fencing。** `leaderelection` 包自己的注释就承认：`This implementation does not guarantee that only one client is acting as a leader (a.k.a. fencing)`。它只依赖本地观测的时间戳变化来判断租约是否续期，容忍时钟偏移但**不容忍任意的偏移速率**，需要靠 `LeaseDuration` / `RenewDeadline` 的比例来配置容忍度；一旦 apiserver 延迟升高，选主抖动会明显加剧。要真正防止脑裂写入，还得在资源层面做版本校验。

**缓存是内存开销换网络开销。** 每个 informer 在客户端驻留全类资源对象，再叠加索引和事件缓冲。集群规模上去后，这是控制器内存占用的主要来源；resync 也会周期性放大 CPU 开销，必须按 listener 粒度控制。

**Scheme 不是运行时可扩展的。** 注册完成后才线程安全、不预期运行时变更，意味着想动态加载新类型得另起一个 Scheme，而不是往现有实例里塞。

**源码注释也会过时。** `leaderelection` 的包注释至今仍写「用 endpoints 对象的 annotation 存选主记录」，而当前 master 的实际实现已通过 `resourcelock.LeaseLock` 操作 `coordination.k8s.io/Lease`（见 `resourcelock/leaselock.go` 的 `LeaseLock.Get/Create/Update` 与 `LeaseSpecToLeaderElectionRecord`）。一手材料也要以代码实体为准，不能只抄注释。

## 关联阅读

- [Redis：单线程事件循环与数据结构特化的极致](../2026-12-10-redis/README.md)——同为事件驱动，Redis 是单进程内的内存状态机、追求确定性延迟；Kubernetes 是跨机器的声明式调谐、接受延迟换自愈。对照看点：事件在两者手中分别是「输入」还是「唤醒信号」。
- [Tokio：工作窃取、协作式预算与统一 park](../2026-12-12-tokio/README.md)——Tokio 调度的是**任务**，用工作窃取和 LIFO 槽优化局部性；Kubernetes 的 workqueue 调度的是**对象 key**，用 dirty+processing 去重与限速换正确性。一个是吞吐优先，一个是收敛优先。
- [React：Fiber 可中断渲染、双缓冲与 Lane 优先级](../2026-12-14-react/README.md)——React 用双缓冲树保证中间态不可见，Kubernetes 用 spec/status 分离保证中间态不被当成事实。两者都在解决「计算过程可见性」，一个在渲染树里，一个在分布式对象里。
