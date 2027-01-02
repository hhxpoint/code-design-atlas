## 一句话定位

Ray 值得精读的不是「`@ray.remote` 怎么用」，而是它如何把**细粒度无状态任务、有状态 Actor、大对象共享、容错重建**这四件事统一在一套分布式运行时里，同时不让中心节点成为元数据与调度瓶颈。它的三个根本决策——Owner 持有对象元数据、raylet 两级租约加数据局部性优先、共享内存对象库配分布式引用计数——构成了今天 ML 分布式框架的事实底座。读懂它，等于读懂一套「以数据为中心的任务调度系统」该怎么切分状态与所有权。

## 项目名片

| 项 | 内容 |
| --- | --- |
| 项目 | Ray（ray-project/ray，当前主线 `master`） |
| Star 量级 | 44,673（2027-01-02 现场 `gh api repos/ray-project/ray` 核实） |
| 语言栈 | Python 面向用户 API + Cython 桥接 + C++ 核心运行时（gh `language` 字段为 Python） |
| 作者 / 组织 | Ray Project / Anyscale，2016 年发起 |
| 许可证 | Apache-2.0 |
| 解决的痛点 | Python 单进程受 GIL 与单机内存限制，而传统 MPI / 调度器要求用户手工管理节点、数据搬运与容错；Ray 要让「函数级并行」跨集群仍保持接近本地函数调用的语义 |
| 一手材料 | `doc/source/core/internals/task-lifecycle.md`、`doc/source/core/fault-tolerance/objects.md`、`src/ray/design_docs/{id_specification,task_states,actor_states}.md` 与 `src/ray/{core_worker,raylet,object_manager}/` 源码 |

## 它面对的核心难题

Ray 的设计被四个相互拉扯的约束逼出来。

**第一，任务粒度极细而对象极大。** 一个训练流水线可能每秒提交上万次毫秒级任务，同时每个任务读写几十 MB 到数 GB 的张量。若把每个对象的位置、引用和任务状态都塞进一个中心元数据服务，中心节点会先于计算节点崩溃；若每次参数传递都序列化走 RPC，网络与 Python pickle 开销会吞掉并行收益。

**第二，数据局部性与集群负载均衡冲突。** 大对象在哪，任务就应去哪；但把任务全堆在对象所在节点又会造成单点过载。而且「任务依赖的对象正在拉取」与「节点 CPU 有余量」是两种不同资源，传统只看 CPU 的调度器会把任务派到永远等不到数据的节点上。

**第三，Python 进程模型与分布式生命周期的错位。** `ObjectRef` 是 Python 对象，由 CPython 引用计数/GC 决定何时销毁；而它指向的数据可能在另一个节点的共享内存里。语言前端的「没人引用了」必须准确地翻译成集群范围的「可以回收了」，否则要么泄漏 `/dev/shm`，要么误删仍被远端任务使用的对象。

**第四，容错不能靠全量重算，也不能靠全量复制。** 对 GB 级中间对象做多副本复制代价过高；不做恢复则节点一挂整条流水线失败。需要一种「平时只存一份、丢了自己按依赖图重算」的机制，同时重算所需的历史记录又必须有界。

## 整体架构

Ray 的进程边界就是它的设计边界：每个节点上，`raylet` 是资源与调度权威，Plasma object store 是数据权威，若干 `core_worker` 进程执行用户代码；GCS（Global Control Store）只管节点、Actor 与作业级元数据，不碰对象位置。控制流走 gRPC/PubSub，数据流走共享内存文件描述符与分块推送。

```mermaid
flowchart TB
  subgraph Py["用户进程（Python / Cython）"]
    API["@ray.remote / ray.put / ray.get\nworker.py · actor.py · object_ref.pxi"]
  end
  subgraph CW["CoreWorker（每 worker 进程一个，C++）"]
    TM["TaskManager\n谱系记录与重试"]
    RC["ReferenceCounter\nlocal/submitted/lineage/borrowed"]
    OR["ObjectRecoveryManager\n副本 pin / 谱系重建"]
    SUB["Normal/ActorTaskSubmitter\nDependencyResolver"]
    ODIR["OwnershipBasedObjectDirectory\n向 Owner 订阅位置"]
  end
  subgraph GCS["GCS（集群级控制面）"]
    GS["节点/Actor/Job 元数据\nActor 状态机 · PubSub 中转"]
  end
  subgraph RL["Raylet（每节点一个，C++）"]
    CLM["ClusterLeaseManager\n按 scheduling class 分桶"]
    LLM["LocalLeaseManager\n waiting queue · spillback · pin args"]
    CRS["ClusterResourceScheduler\nHybridSchedulingPolicy"]
    WP["WorkerPool\nraylet 持有并出租 worker"]
  end
  subgraph DATA["每节点数据面"]
    OM["ObjectManager\nPullManager · ChunkObjectReader"]
    PL["Plasma Object Store\nmmap + fd 传递 · LRU 淘汰"]
  end

  API -->|"Cython submit_task / get"| TM
  TM --> RC
  TM --> OR
  TM --> SUB
  RC --> ODIR
  ODIR <-->|"owner 位置订阅（GCS PubSub）"| GS
  SUB -->|"RequestWorkerLease"| CLM
  CLM --> CRS
  CRS --> LLM
  LLM --> WP
  LLM -->|"Spillback 重定向"| SUB
  SUB -->|"PushTask"| API
  SUB --> OM
  OM <-->|"Pull / Push 分块"| OM
  OM --> PL
  PL -.->|"SendFd + MAP_SHARED 零拷贝"| API
  GS -.->|"Actor 创建/重启"| RL
```

**控制流**：`.remote()` → `CoreWorker::SubmitTask` (`src/ray/core_worker/core_worker.cc:2247`) 生成 `TaskSpecification` 并交给 `TaskManager::AddPendingTask`，再由 `NormalTaskSubmitter::SubmitTask` (`src/ray/core_worker/task_submission/normal_task_submitter.cc:34`) 等待依赖、向 raylet 请求 worker lease，拿到租约后以 `PushTask` 把任务送达执行者。

**数据流**：小对象内联在 `PushTask` RPC 中；大对象写入本节点 Plasma，跨节点由 `ObjectManager` 以 5 MiB 分块推送/拉取，读取时 store 通过 Unix socket 发送 mmap 文件描述符，worker 直接 `MAP_SHARED` 映射，不经序列化拷贝。

## 架构设计思想

### 思想一：Owner 中心化的对象元数据与去中心化位置目录

**它是什么**：每个对象的数据可以存放在集群任意节点，但「这个对象的位置、引用计数、能否重建」全部由**创建原始 `ObjectRef` 的那个 worker（Owner）**维护。`ObjectRef` 自身携带 `owner_addr`（`python/ray/includes/object_ref.pxi:50-86`），任何想定位该对象的 worker 都按地址直接向 Owner 订阅，而不是查中心表。`OwnershipBasedObjectDirectory::SubscribeObjectLocations`（`src/ray/object_manager/ownership_object_directory.cc:340-453`）构造 `WorkerObjectLocationsSubMessage` 发给 GCS PubSub 中转，由 Owner 发布位置更新；`CoreWorker::GetLocationFromOwner`（`src/ray/core_worker/core_worker.cc:1916-1960`）则按 Owner 分桶，以 `worker_fetch_request_size=10000`（`src/ray/common/ray_config_def.h:322`）批量直询。

**为什么这么设计**：细粒度任务下对象数量与任务数同阶，若让 GCS 维护全部对象位置，每次 `ray.put`、每次驱逐、每次节点变动都要打中心节点，GCS 会成为集群吞吐上限和故障单点。把元数据分片到创建者，等于按「谁最清楚这个对象生死」做自然分片：Owner 本就要维护引用计数，位置信息顺带一起管，无需额外协调。代价是把对象可用性与 Owner 进程命运耦合——Owner 死则对象不可恢复，这是 Ray 明确接受的权衡。

**代码锚点**：`python/ray/includes/object_ref.pxi:50-86`（`owner_addr`）、`src/ray/object_manager/ownership_object_directory.cc:340-388`（`SubscribeObjectLocations` 与 `failure_callback` 区分 `OWNER_DIED` / `OBJECT_DELETED`）、`src/ray/core_worker/core_worker.cc:1916-1960`（`GetLocationFromOwner`）、`src/ray/object_manager/ownership_object_directory.cc:222`（`SendObjectLocationUpdateBatchIfNeeded`，`max_object_report_batch_size=2000`）。

**可迁移场景**：自研任务调度器、分布式缓存、对象存储控制面。当元数据项与创建它的会话/进程强相关时，优先把元数据下放到创建者并按创建者地址路由，只让中心服务保存「节点存活 + 目录发现」这类低频全局状态。

### 思想二：局部性优先的两级租约调度，配依赖驱动的 spillback

**它是什么**：Ray 不设全局逐任务调度器。提交方先选一个 raylet 发 `RequestWorkerLease`；raylet 用本地视图选节点，若发现远端更合适就返回「另一个 raylet 地址」让提交方重定向（`doc/source/core/internals/task-lifecycle.md:58-60`）。调度单位是 **worker lease** 而非裸 CPU 时间片：`LocalLeaseManager` 只有在把参数对象 pin 到本地之后才把 worker 租给任务（`src/ray/raylet/scheduling/local_lease_manager.cc:788-846`）。调度打分看「关键资源利用率」：`RAY_scheduler_spread_threshold=0.5` 以下记 0 分，之上取利用率本身，再从得分最低的 top-k 节点中随机挑一个（`k = max(1, 节点数 × 0.2)`），同分时先按 NodeID 稳定排序再稳定排序分数（`src/ray/raylet/scheduling/policy/hybrid_scheduling_policy.cc:62-92`，`doc/source/core/scheduling/index.md:111`）。

**为什么这么设计**：在毫秒级任务密度下，全局锁保护的集中决策既慢又需要全量状态同步；把决策权分散到每个 raylet 的本地视图，换来水平扩展。同时，大对象搬运成本远高于 CPU 调度偏差，所以默认优先本地：只有当本地依赖**根本拉不动**（`LeaseDependenciesBlocked`）或本地资源不足时，才把等待队列里的 lease 从队尾开始 spill 到远端（`LocalLeaseManager::SpillWaitingLeases`，`:452-528`），避免把已经在本地拉取的依赖白白迁移。更关键的是 `ClusterResourceScheduler::IsSchedulable`（`:127-132`）把本地 object store 内存视为调度资源——「没地方放参数」与「没 CPU」是同一类不可调度原因。

**代码锚点**：`src/ray/raylet/scheduling/cluster_lease_manager.cc:195-221`（`ScheduleAndGrantLeases`）、`src/ray/raylet/scheduling/policy/hybrid_scheduling_policy.cc:62-92,96-186`（`GetBestNode` / `ScheduleImpl`）、`src/ray/raylet/scheduling/local_lease_manager.cc:452-528,533-555,788-846`（`SpillWaitingLeases` / `TrySpillback` / `PinLeaseArgsIfMemoryAvailable`）、`src/ray/raylet/scheduling/cluster_resource_scheduler.cc:127-132,151-192`（`IsSchedulable` / `GetBestSchedulableNode`）。

**可迁移场景**：任何数据密集型任务池、GPU 推理路由、批处理调度器。把「内存/缓存容量」与 CPU 一起纳入可调度资源，并让「等待依赖」的作业在阻塞时主动重定向，而不是死等本地拉取。

### 思想三：共享内存对象库 + fd 传递把同节点读取降为零拷贝

**它是什么**：每个节点一个 Plasma object store 进程，单线程通过 Unix domain socket 服务所有客户端（`src/ray/object_manager/plasma/store.cc:18-27`）。对象分配在共享内存文件上，`PlasmaStore::ReturnFromGet`（`:196-235`）把 mmap 文件描述符连同大小通过 `SendFd` 交给客户端，客户端 `ClientMmapTableEntry`（`src/ray/object_manager/plasma/shared_memory.cc:43-51`）以 `MAP_SHARED` 映射，读取期间 `PlasmaBuffer` 持有 client 引用防止过早 unmap（`:80-83`）。跨节点用 `ObjectManager::PushFromPlasma`（`src/ray/object_manager/object_manager.cc:469-514`）包成 `ChunkObjectReader`，按 `object_manager_default_chunk_size=5 MiB` 分块，并用 `object_manager_max_bytes_in_flight=2 GiB` 限制广播时的在途内存（`src/ray/common/ray_config_def.h:503-515`）。

**为什么这么设计**：ML 负载里同一份模型权重或训练数据常被同节点多个 worker 反复读取；如果每次 `ray.get` 都把字节从 store 拷进 worker 堆，内存带宽与 GC 压力会随并发线性放大。fd 传递让「取对象」退化成一次元数据交换 + 一次页表映射，多个 worker 共享同一物理页。驱逐侧则把「正在被映射」的对象排除在 LRU 外（`EvictionPolicy::BeginObjectAccess`/`EndObjectAccess`，`src/ray/object_manager/plasma/eviction_policy.cc:136-151`），空间不足时 `RequireSpace`（`:117-134`）至少腾出所需、理想腾出 20% 总容量以减少反复驱逐；`ObjectLifecycleManager::CreateObjectInternal`（`:184-218`）最多重试 10 轮驱逐，仍失败则回退文件系统分配，避免共享内存碎片直接把任务打死。

**代码锚点**：`src/ray/object_manager/plasma/store.cc:18-27,196-235`、`src/ray/object_manager/plasma/shared_memory.cc:43-51,80-83`、`src/ray/object_manager/plasma/eviction_policy.cc:117-151`、`src/ray/object_manager/plasma/object_lifecycle_manager.cc:128-165,184-218`、`src/ray/object_manager/object_manager.cc:469-514`、`src/ray/common/ray_config_def.h:503-515`。

**可迁移场景**：多进程共享大张量/图像/模型的推理服务、本地 IPC 数据总线。Unix 域 socket + SCM_RIGHTS 传 fd 是 Linux 上绕开序列化拷贝的标准手段，配合「访问期间 pin、释放后入 LRU」即可安全淘汰。

### 思想四：分布式引用计数与谱系重建分工，而非二选一

**它是什么**：Ray 把「对象何时能 freed」与「对象丢了怎么恢复」拆给两套机制。前者是 Owner 上的分布式引用计数：`Reference::RefCount()` = `local_ref_count + submitted_task_ref_count + nested().contained_in_owned.size()`（`src/ray/core_worker/reference_counter.h:381-384`），而 `OutOfScope()` 还要叠加借用者集合、序列化在别的对象里的嵌套引用、以及可选的 `lineage_ref_count`（`:390-417`）。后者是任务谱系：每个可重建任务保留其 `TaskSpecification`，对象丢失时 `ObjectRecoveryManager::RecoverObject`（`src/ray/core_worker/object_recovery_manager.cc:25-120`）先尝试把其他节点的副副本 pin 成主副本，找不到才重放创建它的任务，并递归重放其参数；谱系总大小受 `max_lineage_bytes=1 GiB`（`src/ray/common/ray_config_def.h:224`）约束，超限时驱逐至少一半（`src/ray/core_worker/task_manager.cc:1495-1542`）。

**为什么这么设计**：纯引用计数只能判断「还有没有人要」，数据一旦因节点故障丢失就束手无策；纯谱系重算又必须永久保存所有历史任务描述，元数据会无界膨胀。Ray 的洞见是：引用计数负责**活跃对象的空间回收**，谱系负责**已丢失对象的按需再生**，两者通过 `lineage_ref_count` 这座桥连接——只要还有可重试任务依赖某参数，它的谱系就不能被 GC；一旦任务结束且不可重试，`UpdateFinishedTaskReferences`（`src/ray/core_worker/reference_counter.cc:561-584`）先合并远端 borrower 再减计数，安全释放谱系。并且用 `objects_pending_recovery_` 去重，防止并发节点故障触发同一对象重复重算。

**代码锚点**：`src/ray/core_worker/reference_counter.h:381-417,505-545`、`src/ray/core_worker/reference_counter.cc:515-546,561-626`、`src/ray/core_worker/task_manager.cc:1495-1542`、`src/ray/core_worker/object_recovery_manager.cc:25-120`、`doc/source/core/fault-tolerance/objects.md:20-40`。

**可迁移场景**：不可变数据流水线、函数式 DAG 执行引擎、增量计算缓存。用「引用计数管回收、血统管恢复、血统预算设上限」三件套，可以用有限元数据覆盖节点故障恢复。

### 思想五：把 Actor 建模为有状态、可分组的长驻任务

**它是什么**：Actor 不是独立于任务系统的一套 RPC 服务，而是「创建任务占住一个专用 worker、后续方法调用都是发往该 worker 的任务」。`src/ray/design_docs/actor_states.md` 把 Actor 定义为 `DEPENDENCIES_UNREADY → PENDING_CREATION → ALIVE → RESTARTING → DEAD` 状态机，重启由 GCS 统一负责；方法调用的任务 ID 内嵌 `ActorID`（`src/ray/design_docs/id_specification.md`），因此天然继承 Actor 的串行/顺序语义。需要并发时，`ConcurrencyGroupManager<ExecutorType>`（`src/ray/core_worker/task_execution/concurrency_group_manager.cc:28-53,57-84`）按方法描述符或组名把不同方法映射到独立线程池/fiber 池，默认组并发为 1 且无其他组时直接在主线程执行，避免多余线程。

**为什么这么设计**：把 Actor 复用为任务特例，意味着它能直接享受同一套 lease 调度、对象库、引用计数与 task event 体系，不必维护第二套服务发现与负载均衡。而「有状态」与「高并发」的矛盾是用**方法级资源隔离**化解的：默认串行保证状态安全，显式声明 `concurrency_groups` 才为只读/健康检查方法开并发配额（`doc/source/core/actors/concurrency-group-api.md:8-60`，asyncio Actor 默认组 1000、线程 Actor 默认 1）。

**代码锚点**：`src/ray/design_docs/actor_states.md`、`src/ray/design_docs/id_specification.md`、`src/ray/core_worker/task_execution/concurrency_group_manager.cc:28-84`、`src/ray/core_worker/task_submission/{sequential_actor_submit_queue,out_of_order_actor_submit_queue}.cc`、`doc/source/core/actors/concurrency-group-api.md`。

**可迁移场景**：会话服务、有状态密态计算、带本地缓存的推理 worker。用「一个长驻执行单元 + 任务队列 + 方法级并发组」替代自研 RPC 框架，可以让状态服务与普通作业共用一套监控与容错设施。

## 代码设计思想

### 代码思想一：组合式 ID 把血缘与归属编进 28 字节

`src/ray/design_docs/id_specification.md` 定义了一套逐层嵌套的定长 ID：`JobID` 4B → `ActorID` 16B（12B 随机 + JobID）→ `TaskID` 24B（8B 随机 + ActorID）→ `ObjectID` 28B（TaskID + 4B index，1..num_return 为任务返回值，大于返回值数为任务内 `ray.put` 的对象）→ `LeaseID` 32B（4B 请求者计数器 + WorkerID）。这不是为了省字节，而是让 ID 自带路由信息：`ObjectRef.task_id()`（`python/ray/includes/object_ref.pxi:103`）直接取父任务，于是 `ObjectRecoveryManager::RecoverObject` 开头一行 `object_id.TaskId().IsForActorCreationTask()`（`src/ray/core_worker/object_recovery_manager.cc:27`）就能把 Actor 创建任务从普通谱系重建中一刀切开，因为 Actor 重启归 GCS 管。**迁移**：设计分布式对象 ID 时，把「创建者/作用域/序号」结构化编码进去，可以在不查中心表的前提下直接做归属判定与去重。

### 代码思想二：把语言 GC 生命周期桥接到 C++ 分布式引用计数

`cdef class ObjectRef`（`python/ray/includes/object_ref.pxi:50-86`）在 `__init__` 里调用 `worker.core_worker.add_object_ref_reference(self)`，在 `__dealloc__` 里调用 `remove_object_ref_reference(self)`，并保存 `call_site_data` 供内存泄漏诊断；`skip_adding_local_ref` 参数专门给 C++ 侧已自行计数的引用留口子。这一层极薄，却把 CPython 的引用计数变成了整个集群内存安全的触发器：Python 变量出作用域 → `__dealloc__` → Owner 的 `RemoveLocalReference` → `RefCount()==0` → 通知删除共享内存对象。**迁移**：用托管语言包装原生资源（文件句柄、GPU 张量、远端句柄）时，必须在包装对象的构造/析构里显式成对挂钩底层计数，并保留 `call_site` 便于追查悬挂引用；同时要像 `__dealloc__` 那样吞掉解释器关闭期的异常，避免 GC 中抛出无法追踪的错误。

### 代码思想三：按 scheduling class 分桶与从队尾 spill，专治队头阻塞

`ClusterLeaseManager::ScheduleAndGrantLeases`（`src/ray/raylet/scheduling/cluster_lease_manager.cc:195-221`）的注释写得很直白：逐个 scheduling class 检查队列，是为了「避免某个因资源不足无法调度的 lease 挡住后面其他 lease」；`TryScheduleInfeasibleLease`（`:296-302`）只检查队首，因为同一 shape 内所有 lease 的资源需求相同。本地等待队列的 spill 则刻意从 `waiting_lease_queue_.end()` 倒序遍历（`src/ray/raylet/scheduling/local_lease_manager.cc:452-480`），优先把队尾「依赖被阻塞、根本没在拉取」的 lease 赶走，而把正在拉取的留在本地。**迁移**：多资源形状的任务队列绝不能用单 FIFO，按资源规格分桶 + 桶内检查队首 + 桶间轮转，是兼顾公平与低延迟的常用结构。

### 代码思想四：传输层的双重活性检查与 seal 通知顺序屏障

`ObjectManager::ReceiveObjectChunk`（`src/ray/object_manager/object_manager.cc:675-738`）在 `buffer_pool_.CreateChunk` **前后各查一次** `pull_manager_->IsObjectActive(object_id)`：因为 PullManager 运行在另一线程，对象可能在创建块的瞬间被取消。更细的是 `is_move` 分支：代码特意在 `WriteChunk` 之前读取 `IsMovePull(object_id)`，注释解释「一旦 seal，store 的对象新增通知可能到达主服务并借 `CancelPull` 删掉 move 记录」；sealed 后又用 `main_service_->post` 把 `ReleaseObject` 排到 store 通知之后，保证 raylet 有机会先 pin 住对象，不被 LRU 抢先驱逐。**迁移**：跨线程异步流水线里，「检查—创建—再检查」和「把释放动作排到通知之后」是两类可复用的正确性屏障，比加大锁范围更利于吞吐。

### 代码思想五：pin/unpin 把 LRU 与活跃引用解耦

`EvictionPolicy::BeginObjectAccess`（`src/ray/object_manager/plasma/eviction_policy.cc:136-151`）在对象首次被客户端使用时把它从全局 LRU 链表摘除并累加 `pinned_memory_bytes_`，`EndObjectAccess` 再插回链表头；`ObjectLifecycleManager::AddReference`（`src/ray/object_manager/plasma/object_lifecycle_manager.cc:128-146`）以 `ref_count_ == 0` 作为触发边界，保证 pin 只计一次。上层 raylet 还有第二道闸：`PinLeaseArgsIfMemoryAvailable`（`src/ray/raylet/scheduling/local_lease_manager.cc:788-846`）在授权 lease 前 pin 住全部参数，并受 `max_pinned_lease_arguments_bytes_` 门控，超过阈值就撤销本次授权以防大任务撑爆内存。**迁移**：实现进程内缓存时，区分「最近使用」与「正在使用」两条链表/状态，并在授权执行前一次性 pin 齐所有输入，可消除「执行到一半输入被淘汰」的竞态。

### 代码思想六：用参数个数分档的 typed 重载守住动态 API 的类型边界

`@ray.remote` 本质是动态装饰器，但 `python/ray/_private/worker.py:158-436` 手工定义了 `RemoteFunction0` 到 `RemoteFunction9` 十个泛型类，每个都同时提供 `remote()`（返回 `ObjectRef[R]`）与 `bind()`（返回 `Any`，供编译期 DAG 捕获）；`python/ray/actor.py:91-299` 对 `_RemoteMethod0..9` 做同样分层，`worker.py:3710-3809` 用 `@overload` 把函数签名映射到对应档位。这样既保留 Python 运行时的任意参数能力，又让类型检查器能静态推断 `.remote()` 的参数个数与返回值类型。**迁移**：为反射式/动态注册型 SDK 提供类型门面时，按参数个数分档生成重载类比 `**kwargs: Any` 有价值得多，且能顺带把「立即执行」与「构图延后执行」两种模式在类型层面分开。

## 精华提炼

1. 对象元数据归属给创建者而非中心服务，让元数据分片随应用自然扩展，代价是创建者故障即对象不可用。
2. 调度决策下放到节点本地视图，并把「内存/对象库容量」与 CPU 一起当作可调度资源，避免任务被派到拉不动数据的节点。
3. 数据局部性优先、依赖阻塞才 spillback；从等待队列尾部开始重定向，保护已在拉取的任务不被反复迁移。
4. 同节点大对象用 Unix socket 传 mmap fd 实现零拷贝共享，跨节点用有界分块传输控制广播内存峰值。
5. 引用计数管「何时回收」、任务谱系管「丢了怎么重算」，并用有界谱系预算防止历史元数据无界增长。
6. 把语言前端的 GC 钩子直接桥接到分布式引用计数，用构造/析构成对操作把单机内存语义延伸到集群。
7. 有状态服务复用任务运行时（Actor 即长驻任务），用方法级并发组而非独立服务框架解决状态与并发的矛盾。
8. 设计自描述的结构化 ID，让归属、作用域与重建边界在 ID 层面即可判定，省掉大量中心查询。

## 边界与代价

**Owner 故障是硬边界，而非可调参数。** `doc/source/core/fault-tolerance/objects.md:42-48` 明确写着「Ray doesn't currently support recovery from owner failure」：Owner 死了，Ray 会主动清理所有残留副本以防内存泄漏，后续 `ray.get` 得到 `OwnerDiedError`。这意味着把 Owner 放在易抢占的短命 Driver 上，整个对象图的可用性都会绑死在 Driver 上；生产部署要刻意把关键对象的 Owner 放在长驻 Actor 里。

**谱系重建的适用条件相当苛刻。** `doc/source/core/fault-tolerance/objects.md:24-40` 列出四条限制：只有任务（非 `ray.put`）生成的对象可重建；任务必须确定且幂等；Actor 任务默认不可重建，需显式设置 `max_task_retries`；非 Actor 任务默认最多重试 3 次。为保存谱系，Driver 内存会显著上涨，默认 `RAY_max_lineage_bytes=1 GiB`，超限后驱逐谱系会把原本可重建的对象降级为不可重建。

**共享内存受操作系统与平台强约束。** `doc/source/core/scheduling/memory-management.md:33-50` 说明默认预留 30% 可用内存、上限 200 GB，Linux 还受 `/dev/shm` 95% 上限约束；macOS 不用 `/dev/shm` 而落 `/tmp`，默认对象库硬限 2 GiB，超限需 `RAY_ENABLE_MAC_LARGE_OBJECT_STORE=1`。库满后 spill 到磁盘会带来数量级延迟变化；`ObjectLifecycleManager::CreateObjectInternal`（`:186-188`）还坦承 dlmalloc 内存碎片会让「footprint 显示够用但分配失败」的情况反复出现。

**调度策略里留有明确的工程妥协。** `LocalLeaseManager::SpillWaitingLeases`（`src/ray/raylet/scheduling/local_lease_manager.cc:458-465`）的 TODO 承认不按 scheduling class 遍历、不等待时长就激进 spill 全部等待 lease、也不按对象库可用内存挑远端节点；`ClusterResourceScheduler::GetBestSchedulableNode`（`:186-187`）把 `require_available == force_spillback` 直称为「为了与旧调度算法保持 bug 兼容的 hack」。

**文档与代码存在可核实的滞后。** `doc/source/core/internals/task-lifecycle.md:47,53,58,66,78` 仍链接到旧路径 `src/ray/core_worker/transport/normal_task_submitter.cc`，而当前 `master` 已迁至 `src/ray/core_worker/task_submission/normal_task_submitter.cc`；`src/ray/object_manager/plasma/store.cc:26` 头部注释仍称 object_id 为「20 byte long, just enough to store and SHA1 hash」，而 `src/ray/design_docs/id_specification.md` 定义的 `ObjectID` 已是 28 字节。此外 `doc/source/core/fault-tolerance/objects.md:51` 提到分布式引用计数存在已知边界 case 会触发 `ReferenceCountingAssertionError`（issue #18456），`reference_counter.cc:711-712` 也注明 Java 前端的引用计数维护并不完整。

## 关联阅读

- [Tokio：单线程调度器、协作预算与工作窃取](../2026-12-12-tokio/README.md)：同为「并发与异步」但层次完全不同——Tokio 解决**单机 Rust 异步任务**的公平调度与 I/O 反应器，Ray 解决**跨节点大对象任务**的数据局部性与租约；Ray 的两级 lease 可看作把 Tokio 的 work-stealing 从「偷任务」推广到「重定向任务 + 只搬对象引用」。
- [Apache Flink：带内 Barrier 与状态快照](../2026-12-24-flink/README.md)：两者都要在分布式失败下保正确性，但 Flink 用**全局一致的检查点**保存算子状态，适合长流；Ray 用**按对象粒度的任务谱系重放**做按需恢复，适合短任务 DAG，代价是要求任务确定且幂等。
- [etcd：全局单调 Revision 与 Watch 同步](../2026-12-22-etcd/README.md)：etcd 把全部元数据集中在 Raft 复制的状态机里以获得强一致；Ray 的 GCS 只保留节点、Actor、作业级元数据，把高频对象位置下沉给 Owner，是「一致性与元数据吞吐量」的另一侧取舍。
- [DuckDB：共享内存向量与压缩态执行](../2026-12-31-duckdb/README.md)：DuckDB 在**单进程内**用 2048 行 DataChunk 做免拷贝流通货币；Ray 在**跨进程跨节点**用 Plasma 共享内存 + fd 传递达到类似的零拷贝效果，两者共同点是「让数据表示本身承载零拷贝契约」。
- [Prometheus：两小时不可变块与 WAL 先行](../2026-12-30-prometheus/README.md)：Prometheus 用不可变块 + WAL 换崩溃可恢复；Ray 用不可变对象 + 有界 lineage 换按需重建，都是「写前先固定恢复依据」的思路，但一个面向时序追加，一个面向任意 DAG 重算。
