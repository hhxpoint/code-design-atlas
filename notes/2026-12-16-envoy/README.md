## 一句话定位

Envoy 是学习"如何在高并发数据面上彻底消灭锁"的最佳样本。它值得精读的不是代理功能清单，而是三条被生产验证的硬设计：连接线程亲和带来的 shared-nothing 数据面、TLS 槽位 + post 实现的配置快照发布、以及把异步暂停编码成 Status 状态机的过滤器链。这三条都能搬进任何需要"读远多于写、且读路径不能停顿"的系统。

## 项目名片

| 维度 | 内容 |
| --- | --- |
| 项目 | Envoy Proxy（`envoyproxy/envoy`） |
| Star | 29,387（2026-12-16 现场经 GitHub API 核实） |
| 语言 | C++（接口头文件直接位于仓库根 `envoy/` 目录） |
| 作者 / 组织 | 由 Matt Klein 在 Lyft 发起，现由 CNCF 托管，Apache-2.0（均见仓库 README） |
| 时间 | 仓库创建于 2016-08-08，主线仍在高频提交（最近 pushed_at 2026-12-16） |
| 解决的痛点 | 在单机上以可预测的低延迟处理海量长连接，同时允许控制面在不中断在途请求的前提下热更新配置 |
| 一手材料 | `docs/root/intro/arch_overview/intro/threading_model.rst`、`docs/root/intro/arch_overview/http/http_filters.rst`、`docs/root/intro/arch_overview/listeners/listeners.rst` 及本文引用的源码文件 |

## 它面对的核心难题

Envoy 的数据面有两个互相打架的约束。

第一，每个请求都要经过监听、TLS、协议编解码、路由、限流、鉴权、重试、连接池等一长串处理环节，任何一环加一把锁，都会在多核下把吞吐变成锁竞争。但配置（listener、cluster、route）又必须能在运行时由控制面推送更新——更新与请求读的是同一批对象。

第二，链上的很多环节天生是异步的：调用外部限流服务、等待鉴权响应、缓冲整个 body 再做内容检查。而底层事件循环又是单线程非阻塞的，不允许"停在那儿等"。如果让某个 filter 阻塞线程，整个 worker 上的几千条连接一起卡死。

Envoy 的答案是把矛盾拆开：**时间维度上**，让连接从 accept 到销毁只属于一个 worker，所有热路径状态都是线程本地的；**空间维度上**，把"暂停"变成返回值而不是线程状态，把"更新"变成投递到事件循环的闭包而不是原地写入。剩下的工作就是工程化地把这套约定贯彻到每一个模块。

## 整体架构

```mermaid
flowchart TD
    CP["控制面 xDS gRPC / REST"] --> MT["Main Thread<br/>配置解析 / 统计 / Admin / 信号"]
    MT -->|"allocateSlot + set"| TLS["ThreadLocal::InstanceImpl<br/>slot 索引表"]
    MT -->|"post 更新闭包"| W1["Worker 1 Dispatcher"]
    MT -->|"post 更新闭包"| W2["Worker 2 Dispatcher"]
    MT -->|"post 更新闭包"| WN["Worker N Dispatcher"]

    W1 --> L["Listener / FilterChain 匹配"]
    W2 --> L
    WN --> L
    L --> NF["L3/L4 Network Filters"]
    NF --> HCM["HTTP Connection Manager"]
    HCM --> DF["Decoder Filters 正向"]
    DF --> RT["Router filter / 上游连接池"]
    RT --> EF["Encoder Filters 逆向"]
    EF --> OUT["响应下行"]

    TLS -.->|"O(1) 槽内读取，无锁"| W1
    TLS -.-> OVR["OverloadManager 动作表"]
    OVR -->|"限流 / 拒连 / 重置流 / 关空闲连接"| W1
    W1 --> FF["File Flusher Thread<br/>访问日志落盘"]
```

控制流与数据流在此分离：配置只从主线程经 `post` 单向流向 worker，worker 之间默认不协调；请求数据则被内核按连接哈希分配到某个 worker，此后不再跨线程。`ListenerManagerImpl` 负责把 listener 的 warming / active / draining 三态在这条边界上推进。

## 架构设计思想

### 思想一：连接线程亲和，把并发切成互不重叠的孤岛

**它是什么**：单进程内分三类线程——一个 Main Thread 做 xDS、统计与 Admin，N 个 Worker Thread 做监听/过滤/转发，一个 File Flusher Thread 专门刷访问日志。连接被 accept 后绑定到一个 worker 直到生命周期结束；默认不做 worker 间协调，靠内核的 `SO_REUSEPORT` 做哈希平衡。

**为什么这么设计**：`docs/root/intro/arch_overview/intro/threading_model.rst` 明确说这个模型"avoids complex locking for the vast majority of request processing"。锁的成本不只是临界区本身，还有缓存行迁移与锁持有者被抢占后的长尾延迟。把状态所有权固定到线程，就等于把锁从设计空间里删掉。代价是负载可能偏斜——少量超长连接（典型如 service mesh 的 HTTP/2 egress）会挤在一个 worker 上，所以官方又提供 `connection_balance_config` 作为逃生口，并坦白 Windows 的异步 IO 模型无法正确平衡，只能强制平衡且付出性能代价。

**代码锚点**：`source/server/worker_impl.cc` 的 `ProdWorkerFactory::createWorker()` 为每个 worker 调 `api_.allocateDispatcher(...)` 建独立 dispatcher；`WorkerImpl::WorkerImpl()` 调 `tls_.registerThread(*dispatcher_, false)` 把自己登记进 TLS；`WorkerImpl::threadRoutine()` 用 `dispatcher_->run(Event::Dispatcher::RunType::Block)` 进入该线程唯一的事件循环。

**可迁移场景**：网关、RPC 框架、数据库代理这类"连接/会话长期存在"的服务，把 session  affinity 到执行单元作为不变量，能让 hottest path 天然无锁；只有当连接负载明显偏斜时才引入显式再平衡。

### 思想二：TLS 槽位 + post，让热路径只读一个向量下标

**它是什么**：`ThreadLocal::Instance` 提供槽位分配。主线程 `allocateSlot()` 拿到索引，调用 `SlotImpl::set(InitializeCb)`；这个回调被 `post` 到每个已注册线程的 dispatcher，在各线程本地构造对象并写入 `thread_local_data_.data_[index]`。运行时 worker 用 `get()` 按下标 O(1) 取对象。

**为什么这么设计**：配置更新是低频、可容忍延迟的；请求处理是高频、不能停顿的。于是把"复制 + 构造"的成本全部挪到更新路径，数据路径只做一次 vector 索引。`cluster_manager_impl.cc` 就是最典型的用户：构造函数里 `tls_.set(...)` 为每个 dispatcher 创建一个 `ThreadLocalClusterManagerImpl`，于是每个 worker 拥有自己的 host set 视图、连接池与负载均衡器，主线程改 cluster 时用 `postThreadLocalClusterUpdate` 扇出，而不是去锁共享 cluster。

**代码锚点**：`source/common/thread_local/thread_local_impl.cc` 的 `InstanceImpl::allocateSlot()`（含 `free_slot_indexes_` 复用）、`SlotImpl::set()`（遍历 `registered_threads_` 逐个 `dispatcher.post(...)`）、`InstanceImpl::setThreadLocal()`；`source/common/upstream/cluster_manager_impl.cc` 中的 `tls_.set([this, local_cluster_params](Event::Dispatcher& dispatcher) { return std::make_shared<ThreadLocalClusterManagerImpl>(...); })` 与 `ClusterManagerImpl::onClusterInit()`。

**可迁移场景**：路由表、特性开关、模型权重、黑白名单等"写少读爆多"的全局状态。用不可变快照 + 按线程发布替代读写锁；需要等待全线程生效时，再补一个完成回调（见代码思想一）。

### 思想三：配置的 warming → active → draining 三态发布

**它是什么**：新 listener 不会直接顶掉旧的。它先进入 `warming_listeners_`，等初始化与 init target 完成后，才用 `std::exchange(*existing_active_listener, std::move(new_listener))` 原子替换 active 指针；被换下的 listener 进入 `draining_listeners_`，等 drain 计时器和所有 worker 都移除完成后才真正销毁。

**为什么这么设计**：配置生效必须同时满足两个条件——新配置在被使用前已经完整初始化，旧配置在仍有在途请求时不能被析构。两态切换只能保证其中一个。三态把"准备"和"退场"变成显式阶段，`workers_pending_removal_` 以原子计数汇聚 N 个 worker 的移除完成事件；最后还用 `server_.dispatcher().post(...)` 把销毁拉回主线程，源码注释写明这是"to avoid locking"并保证 filter 不会在使用中失去它的 context。

**代码锚点**：`source/common/listener_manager/listener_manager_impl.cc` 的 `ListenerManagerImpl::addOrUpdateListenerInternal()`（`warming_listeners_.emplace_back`、`std::exchange`、`active_listeners_.emplace_back`）；draining 流程中 `startDrainSequence` 回调里的 `worker->removeListener(...)` 与 `if (--draining_it->workers_pending_removal_ == 0) draining_listeners_.erase(draining_it)`。同源思想也见于 cluster 侧的 `warming_clusters_` / `active_clusters_`。

**可迁移场景**：在线路由表切换、灰度配置发布、插件热重载。永远不要在请求路径上原地改动一个"正在被读"的对象。

### 思想四：Dispatcher 是线程内唯一执行上下文，跨线程只传闭包

**它是什么**：`Event::Dispatcher` 是对 libevent 的封装，统一管 fd 读写、定时器和信号。`envoy/event/dispatcher.h` 的接口契约只有两个核心方法：`post(PostCb)` 声明"safe cross thread，回调运行在 dispatcher 所属线程"，`isThreadSafe()` 用来断言当前是否就在该线程。所有跨线程操作都被收敛成 post。

**为什么这么设计**：一旦规定"状态只归一个线程所有，想改就发消息给它"，并发正确性就从"处处加锁"退化成"检查 post 是否用对"。这还带来一个巨大测试红利：事件循环可以被 `SimulatedTimeSystem` 驱动，并发时序变成可控的。官方 threading model 文档因此专设"Development Patterns"章节，要求扩展作者不要直接 `std::thread`，而是通过 `Thread::ThreadFactory` 创建可被追踪的线程。

**代码锚点**：`envoy/event/dispatcher.h` 的 `DispatcherBase::post` / `isThreadSafe` 注释；`source/server/worker_impl.cc` 中 `overload_manager.registerForAction(..., *dispatcher_, ...)` 把动作注册进特定 dispatcher；`source/common/thread_local/thread_local_impl.cc` 的 `runOnAllThreads()` 对每个已注册 dispatcher 执行 `dispatcher.post(cb)`。

**可迁移场景**：任何自研网络框架，先定义"单线程事件循环 + 线程安全 post + 所有权断言"三件套，再谈性能优化；它比事后补锁便宜得多。

### 思想五：过载保护是一张动作表，不是散落的 if

**它是什么**：过载状态不是某个 filter 的内部逻辑，而是由 OverloadManager 统一注册到每个 worker 的动作集合：停止接受连接、按比例拒绝连接、按内存压力重置流、关闭空闲 HTTP 连接，各自有独立回调和分级状态。

**为什么这么设计**：背压要在不同阶段以不同强度发生——先拒新连接，再丢低价值长连接，最后重置流。把它们做成注册式动作表，可以在运行时按压力连续调节（`setListenerRejectFraction(state.value())`），而且每个动作都在自己的 dispatcher 上执行，不需要跨线程同步。`kCloseIdleHttpConnectionsInterval = 100ms` 这种常量被集中定义，也说明作者把清理节奏当作可调的工程参数而非随手写的休眠。

**代码锚点**：`source/server/worker_impl.cc` 的四个 `registerForAction` 调用与 `stopAcceptingConnectionsCb()`、`rejectIncomingConnectionsCb()`、`resetStreamsUsingExcessiveMemory()`、`closeIdleHttpConnectionsCb()`、`maybeCloseIdleHttpConnections()`；常量 `kCloseIdleHttpConnectionsInterval` 在同文件顶部。

**可迁移场景**：把服务降级策略做成"动作 × 压力等级"的注册表，每个动作注明生效线程与副作用，比在业务代码里散落 `if (mem > threshold)` 可维护得多。

## 代码设计思想

### 代码思想一：用 shared_ptr 的删除器实现跨线程完成屏障

`InstanceImpl::runOnAllThreads(cb, complete_cb)` 的做法很巧：主线程先同步执行一次 `cb()`，然后建一个 `std::shared_ptr<std::function<void()>> cb_guard`，它的自定义删除器里执行 `main_thread_dispatcher_->post(all_threads_complete_cb)`；每个 worker 被 post 一个捕获该 guard 的 lambda。最后一个 worker 执行完、guard 引用计数归零时，删除器把完成回调投回主线程。

**为什么**：N 路 fan-out 的"全部完成"通常需要原子计数器或 condition variable，还要处理异常路径。这里借用 `shared_ptr` 的引用计数天然做聚合，并且删除器在销毁它的那个 worker 上执行，于是刻意 `post` 回主线程以保持"对象只在拥有者线程析构"的不变量。源码注释直说：主线程先执行是为了"trading off parallelism for programming simplicity"。

**可迁移场景**：并行扇出任务后的统一回调、批量 RPC 的 barrier、多 shard 加载完成通知。

### 代码思想二：跨线程回调一律 weak_ptr 包装

`SlotImpl::wrapCallback()` 与 `dataCallback()` 都先 `weak_from_this()`，回调触发时 `if (auto slot = weak_slot.lock())` 才执行。`removeSlot()` 的注释进一步说明安全性来自"所有 slot 更新都通过 post 排序，因此移除必然排在之前 pending 的更新之后"。

**为什么**：slot 属于主线程，回调在 worker 执行，二者生命周期不同步。用 weak_ptr 把"迟到的回调"变成 no-op，比强行延长生命周期更省事也更安全。`thread_local.h` 的接口注释还明确警告：initialize callback 不允许捕获 Slot 或其 owner，因为 owner 可能已在主线程析构——这是一条写在接口文档里的线程契约。

**可迁移场景**：定时器回调、异步 IO 完成回调、观察者注册，凡是"注册者可能先于被注册者死亡"的地方都应默认弱引用。

### 代码思想三：过滤器链把"暂停"编码成 Status + 迭代游标

`FilterHeadersStatus` 不是一个布尔值，而是 `Continue` / `StopIteration` / `StopAllIterationAndBuffer` / `StopAllIterationAndWatermark` / `ContinueAndDontEndStream` 五种；`commonHandleAfterHeadersCallback()` 把它们映射到 `IterationState` 的 `StopSingleIteration` / `StopAllBuffer` / `StopAllWatermark`。恢复时 `commonContinue()` 严格按 headers → metadata → data → trailers 顺序重放。而 `commonDecodePrefix()` 用 `FilterIterationStartState::{AlwaysStartFromNext, CanStartFromCurrent, AlwaysStartFromCurrent}` 决定续跑时是从当前 filter 重入还是从下一个开始——因为 StopAll 时当前 filter 的回调还没执行完。

**为什么**：异步鉴权/限流需要"停在这里，稍后继续"；如果靠阻塞等待会毁掉整个 worker。把暂停变成返回值，filter 作者只需返回一个枚举，复杂的重放语义集中在 `FilterManager` 一处。

**可迁移场景**：中间件链需要异步中断时（Node/Express 的 next、Java FilterChain、自研 pipeline），用显式状态机描述"在哪停、从哪续、缓冲哪些帧"，不要靠线程挂起。

### 代码思想四：水位回调用迟滞闩锁，避免抖动风暴

`WatermarkBuffer::setWatermarks()` 令 `low_watermark_ = high_watermark / 2`，`overflow_watermark_ = multiplier * high_watermark`。`checkHighAndOverflowWatermarks()` 用 `above_high_watermark_called_` 闩锁保证高水位回调只触发一次；`checkLowWatermark()` 只有在已触发且长度降到半高水位以下时才复位并调用 `below_low_watermark_()`。`reserveForRead()` 甚至按 `high_watermark_ - current_length` 限制本次预读字节数。

**为什么**：缓冲区长度在阈值附近抖动时，如果没有迟滞，回调会每秒触发成千上万次，每次都引发上游暂停/恢复，反而放大问题。半高水位复位是最简单的施密特触发器。

**可迁移场景**：队列积压告警、连接池扩容缩容、CPU 负载降级——凡是把连续量变成开关信号的地方都该加迟滞。

### 代码思想五：HeaderMap 的三层查找与伪首部位置约束

`StaticLookupTable::lookup()` 先用 `CompiledStringMap`（trie）把字符串键映射到一个固定的 inline slot，命中后直接 `inlineHeaders()[handle.it_->second]` O(1) 访问。非内联头在 `HeaderList` 里按链表维护；`kMinHeadersForLazyMap = 3; // Optimal hard-coded value based on benchmarks`，只有头数达到 3 才 `maybeMakeMap()` 惰性建 `absl::flat_hash_map`。同时 `pseudo_headers_end_` 把 `:` 开头的伪首部始终保持在链表前部，因为 nghttp2 要求如此。

**为什么**：绝大多数请求的头数量很少，为每个 map 预建哈希表纯属浪费；而 `:method`、`:path`、`host` 这类头几乎每条都有，值得专门开槽位。三层策略把常见情形压到 O(键长) 的 trie 查找 + O(1) 索引，冷路径才退化到链表扫描。一个极好的细节：`removeIf()` 如果发现被删的 entry 正是 `lazy_map_` 里某个 `string_view` key 的所有者，就 `lazy_map_.clear()` 整体作废重建，避免悬垂视图。阈值注释明确来自 benchmark，说明这是测量驱动而非直觉。

**可迁移场景**：为热点字段建立特化槽位、其余字段惰性建索引；任何用 `string_view` 做 map key 的结构都要回答"key 所有者被删了怎么办"。

### 代码思想六：Buffer 用 slice 队列实现零拷贝转移

`OwnedImpl::move(Instance& rhs)` 不是逐字节复制，而是把 rhs 的 `slices_` 逐个 `std::move` 进目标并通过 `coalesceOrAddSlice` 合并；`addBufferFragment()` 允许接入外部内存片段。`WatermarkBuffer` 作为 `OwnedImpl` 的子类，只在 `add` / `drain` / `move` / `commit` 这些入口挂上水位检查（`postProcess()` 也一样）。

**为什么**：代理的核心工作就是把字节从下游搬到上游，任何一次多余拷贝都会被放大到每条请求上。把 buffer 建成"片段队列 + 所有权转移"，配合 TLS 让连接内的 buffer 不用跨线程，就能做到近乎零拷贝。把水位逻辑做成子类的入口钩子，则让无水位需求的场景不必付检查成本。

**可迁移场景**：消息中间件、RPC 框架的序列化缓冲、文件传输；优先设计所有权可转移的分段缓冲，而不是一整块 `std::vector`。

## 精华提炼 / 可迁移清单

1. 把"每个连接只属于一个执行单元"写成不变量，热路径就不需要锁。
2. 读远多于写的全局状态，用槽位发布不可变快照，别在热路径上加读写锁。
3. 跨线程只传递闭包；把线程安全收敛到一个 `post` 原语和一个所有权断言上。
4. 在线配置切换必须经过 warming、active、draining 三态，旧对象等最后一个使用者退出再销毁。
5. 需要"暂停后继续"的中间件链，用显式 Status 枚举 + 迭代游标表达，不要挂起线程。
6. 背压信号要有迟滞：高水位触发一次，跌破半高水位才复位。
7. 热点字段走特化槽位、冷字段走惰性索引；阈值用 benchmark 定，不靠拍脑袋。
8. 缓存/索引里存 `string_view` 时，必须先想清楚 key 所有者被删除时如何整体失效。

## 边界与代价

这套设计不是免费的。

**线程亲和的偏斜是真实存在的**。官方文档直接承认少量长寿命连接会导致 worker 间不均衡，需要额外配置 `connection_balance_config`；Windows 上因异步 IO 模型无法正确平衡，只能强制平衡并承受性能损失。shared-nothing 换来的是负载均衡要为它单独付费。

**TLS 更新是最终一致的，不是瞬时一致的**。主线程 `post` 之后，各 worker 按各自事件循环的顺序应用更新，短期内不同 worker 可能持有不同版本的配置。`runOnAllThreads` 提供 `complete_cb` 就是为了让人能等待汇聚，但默认路径并不等待——如果你需要一个"全局同一时刻切换"的语义，得自己加屏障。

**槽位析构顺序存在已知的近似处理**。`InstanceImpl::shutdownThread()` 逆序 reset 槽位，长注释解释这是为了让依赖 cluster manager 的高层对象先销毁；但源码 TODO 明说这只是"逆序索引"，不是真正的"逆分配顺序"，一个组件交错分配两个槽位时仍可能出错，作者称当前代码库里没有这种情形。这是难得的诚实自述。

**可中断过滤器链的状态空间非常复杂**。`commonHandleAfterDataCallback()` 里为了处理 wasm filter 的场景叠加了五个判定条件并附上 issue 链接；`decodeData()` 有大段注释描述递归 `commonContinue()` 如何触发断言。扩展作者必须遵守大量隐式契约，比如"initialize callback 不能捕获 Slot 或 owner"。把灵活性交给 filter 的代价，是核心框架要承担组合爆炸。

**内联头表一旦冻结就不再变化**。`StaticLookupTable::size()` 的注释说，第一个该类型 HeaderMap 创建后查找表即定型，从而支持晚绑定的自定义头；TODO 也承认通过 xDS 动态注入 O(1) 头尚未实现。这是"为性能牺牲动态性"的明确边界。

Star 与 pushed_at 为 2026-12-16 现场核实值，会随时间变化；本文所有代码锚点均取自 `main` 分支当日原文。

## 关联阅读

- [Redis：单线程事件循环与数据结构特化的极致](../2026-12-10-redis/README.md)——Redis 用一个线程消灭锁，Envoy 把同样的单线程哲学复制到每个 worker 上，再叠加 TLS 扇出；对照可见"单线程无锁"如何扩展到多核。
- [Tokio：工作窃取调度与协作式预算](../2026-12-12-tokio/README.md)——Tokio 用工作窃取在任务间平衡，Envoy 反其道而行，固定连接归属以换取零锁；两种并发哲学的适用边界正好互补。
- [Kubernetes：期望状态调谐循环与共享 Informer 缓存](../2026-12-15-kubernetes/README.md)——K8s 是控制面的调谐与缓存扇出，Envoy 是数据面的 TLS 快照扇出；串起来看就是一条完整的"期望状态 → 各执行单元"链路。
- [React：双缓冲 Fiber 树与两阶段提交](../2026-12-14-react/README.md)——React 在备胎树上构建再原子提交，Envoy 的 warming/active listener 切换是同一思想的后端版本，差异在于 Envoy 还要额外处理旧版本的 draining。
