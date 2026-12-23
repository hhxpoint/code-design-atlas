## 一句话定位

gRPC C-core 是一份少见的、把「十年生产压力下的架构迁移」完整留在源码里的样本：它先用线性 filter 栈与统一 op batch 把跨语言、跨传输的 RPC 语义钉死，再用 Combiner/ExecCtx 在没有线程阻塞的前提下串行化共享状态，最近又用 EventEngine + Promise/Party 一步步替换自己的旧 I/O 内核。值得学的不是「怎么实现 HTTP/2」，而是**如何让一套被十几种语言绑定的底层库在不停止演进的情况下换掉心脏**。

## 项目名片

| 维度 | 内容 |
| --- | --- |
| 项目 | gRPC（`grpc/grpc`，C-core 为跨语言共同底座） |
| Star / 语言 | 45,547（现场 `gh api repos/grpc/grpc` 核实，2026-12-23） / C++ |
| 诞生 / 组织 | 2014-12-08，Google 发起，现由 CNCF 生态维护 |
| 许可证 | Apache-2.0 |
| 解决的痛点 | 让不同语言、不同平台、不同传输上的服务以同一套 RPC 语义互通，同时把重试、鉴权、压缩、负载均衡、流控做成可组合的横切能力，且不能牺牲延迟与内存 |
| 一手材料 | `CONCEPTS.md`、`doc/core/*.md`、`src/core/**/AGENTS.md`（维护者写的架构说明）、`src/core/lib/{channel,iomgr,promise,event_engine,resource_quota}` 源码 |

## 它面对的核心难题

gRPC 的约束不是单点性能，而是四组彼此拉扯的力量叠加：

**第一，语义必须唯一，实现必须多样。** 同一条 RPC 要能被 C++/Java/Python/Go 等语言调用，能跑在 HTTP/2、in-process、实验性的 chaotic_good 传输上，还要在中间插入重试、压缩、鉴权、xDS 路由。如果每个特性都自己包一层回调，语义会在组合爆炸中漂移。所以作者把「一条 RPC 能做哪些原子操作」收敛成一个统一的 `grpc_transport_stream_op_batch`（`src/core/lib/transport/transport.h:287`），并让所有横切能力排在一条线性 filter 栈上。

**第二，不能强迫应用交出线程。** `doc/core/grpc-polling-engines.md:15` 把这条约束写得极明确：gRPC 要「使用应用提供的线程（即不创建新线程）」来高效完成 fd 事件处理。这意味着核心层不能假设自己拥有调度权，也不能在共享状态的临界区里睡死一个应用线程。于是有了 ExecCtx + Combiner 这套「借用当前调用栈、延迟 flush、争用时把剩余工作 offload 出去」的机制。

**第三，异步状态机的复杂度随特性线性膨胀。** 一次 RPC 要串起名字解析、连接、鉴权握手、重试退避、流控等待、取消、统计上报，每一步都可能 Pending。传统 callback 嵌套会把控制流撕碎到几十个函数里；而 C++ 异常在多语言 ABI 边界又不可用（`src/core/AGENTS.md` 明令 No Exceptions）。gRPC 的解法是自建零分配的 Promise 组合子，并设计出 Party 这个「并发但不并行」的执行环境。

**第四，换内核不能停服。** iomgr 时代沉淀了海量代码与语言绑定，直接重写风险不可控。所以新架构必须能贴在旧接口上运行——`MakePromiseBasedFilter` 与 `EventEngine` 通道参数注入就是为这个过渡期服务的。理解了这四条约束，后面所有看起来「绕」的设计才成立。

## 整体架构

```mermaid
flowchart TB
  subgraph API["多语言 API 层"]
    SYNC["同步 Stub / 异步 Callback / CQ"]
  end
  subgraph SURFACE["Surface 与 Call 层"]
    CQ["completion_queue.cc<br/>Event 出队 / pluck 唤醒"]
    CALL["call.cc / filter_stack_call.cc<br/>Arena + CallCombiner"]
  end
  subgraph STACK["ChannelStack 线性过滤器栈"]
    ARGS["ChannelArgs + Preconditioning<br/>不可变配置 / 注入 EventEngine"]
    F1["filter: retry / auth / compression / telemetry"]
    F2["PromiseBasedFilter 适配桥<br/>MakePromiseBasedFilter"]
    F3["ClientChannel: resolver → LB → subchannel"]
    LAYOUT["单块 malloc 连续布局<br/>stack + element[] + per-filter data"]
  end
  subgraph TRANSPORT["Transport 层"]
    OP["grpc_transport_stream_op_batch<br/>统一操作契约"]
    CHTTP2["CHTTP2 / inproc / chaotic_good"]
  end
  subgraph RUNTIME["双异步内核（迁移中）"]
    direction LR
    OLD["legacy iomgr<br/>ExecCtx · Combiner · closure · pollset"]
    NEW["EventEngine + Promise/Party<br/>PosixEngine · WindowsEngine · CFEngine<br/>16 槽位并发非并行"]
  end
  subgraph QUOTA["资源治理"]
    RQ["MemoryQuota<br/>benign / idle / destructive 三级回收"]
    ARENA["Arena 按调用分配 + Context 索引"]
  end

  SYNC --> CQ --> CALL --> ARGS --> F1 --> F2 --> F3 --> OP --> CHTTP2
  LAYOUT -.-> STACK
  CALL --> OLD
  CALL --> NEW
  F2 --> NEW
  CHTTP2 --> OLD
  CHTTP2 --> NEW
  OLD -. "渐进替换" .-> NEW
  RQ --> ARENA
  RQ --> NEW
  NEW --> CQ
  OLD --> CQ
```

**控制流**：应用发起调用 → Surface 从 `Arena` 分配 per-call 状态并构造 `grpc_call_stack` → 操作以 `grpc_transport_stream_op_batch` 沿 filter 栈下行 → transport 转成 HTTP/2 帧 → fd 可读/写由 EventEngine（或旧 pollset）触发 closure / Waker → 沿栈回调上行 → 通过 Completion Queue 或 callback 归还应用。

**关键边界**：`ChannelArgs` 是不可变配置总线，在栈构建前经 `ChannelArgsPreconditioning::PreconditionChannelArgs`（`src/core/lib/channel/channel_args_preconditioning.cc:26`）逐阶段规范化；默认 `EventEngine` 正是在这个阶段被塞进参数（`src/core/lib/event_engine/default_event_engine.cc:106-113`），因此上层不必知道底层用的是 epoll 还是 IOCP。

## 架构设计思想

### 1. 线性过滤器栈 + 统一 op batch：把横切能力约束在同一条语义轨道上

**它是什么**：整条 channel 是一条线性 filter 链，每个 filter 实现 `grpc_channel_filter`（`src/core/lib/channel/channel_stack.h:95`）这一 C 风格函数表；上下层之间只传一种操作结构 `grpc_transport_stream_op_batch`（`src/core/lib/transport/transport.h:287`）和一种通道级结构 `grpc_transport_op`（`:447`）。`doc/core/transport_explainer.md:21-66` 列出了 batch 可携带的 `send_initial_metadata`、`recv_message`、`cancel_stream`、`collect_stats` 等原子操作，以及每层最多三个完成回调（`recv_initial_metadata_ready`、`recv_message_ready`、`on_complete`）。

**为什么这么设计**：HTTP/2 流、in-process 直连和未来的新传输，语义差异应止步于 transport；重试、压缩、鉴权这类能力则只关心「一批操作的含义」，不该 duplicated 到每个传输里。线性链（而不是任意 DAG）让顺序可静态确定、每个 filter 只需调用 `grpc_call_next_op`（`channel_stack.h:348`），也允许把整条栈的 per-channel/per-call 内存一次性连续分配。`doc/core/transport_explainer.md:189-196` 还把「保持不同类别 op 的偏序、在 `on_complete` 前完成所有相关 batch 操作」明确列为 transport 的义务——**顺序契约写在架构层，而不是寄望于某个 filter 自觉**。

**代码锚点**：`src/core/lib/channel/channel_stack.h:18-22`（线性链减少分配的设计注释）、`:95-155`（`struct grpc_channel_filter` vtable）、`src/core/lib/channel/channel_stack.cc:36-64`（单块内存布局与 `grpc_channel_stack_size`）、`src/core/lib/transport/transport.h:287`、`doc/core/transport_explainer.md:147-196`（`perform_stream_op` 等 vtbl 职责）。

**可迁移场景**：设计 RPC 框架、消息中间件、存储引擎的请求处理管线时，先定义一份「操作 batch + 完成回调」的唯一内部契约，再让所有横切特性作为有序线性 filter 实现它；比让每个中间件自由定义回调签名可靠得多，也天然支持单块内存分配。

### 2. 用执行权移交替代锁阻塞：Combiner 串行化共享状态

**它是什么**：`Combiner` 不用 mutex 包住临界区，而是把待执行的 `grpc_closure` 推入 `MultiProducerSingleConsumerQueue`（`src/core/lib/iomgr/combiner.cc:142`）；第一个入队者成为执行者，后续入队者立即返回，由当前执行者在 `grpc_combiner_continue_exec_ctx()`（`:170`）里排干队列。状态字 `state_` 只用两个标志位编码：`STATE_UNORPHANED = 1` 与 `STATE_ELEM_COUNT_LOW_BIT = 2`（`:33-34`），低位计数队列元素，原子 `fetch_add` 即完成「入队 + 抢占执行权」。

**为什么这么设计**：`doc/core/combiner-explainer.md:31-38` 指出根因——用 mutex 包裹 `f()` 会阻塞一个属于应用的线程，而 gRPC 的线程是借来的。Combiner 把「串行执行」与「占用某个线程」解耦：允许回调在另一个线程上跑，但绝不睡眠调用者。它还有两个精巧补丁：一是 `final_list` / `combiner_finally_exec`（`combiner.cc:276`）让 `chttp2` 把写操作推迟到主队列排空后执行，于是期间入队的所有操作能合并进同一次写（写批处理，`combiner-explainer.md:60-69`）；二是 `queue_offload`（`combiner.cc:155`）在「Combiner 已被争用且当前 `ExecCtx::IsReadyToFinish()` 为真」时把剩余工作交给 EventEngine 线程池（`:186-192`），避免一个调用者被无限排干拖住，与 distributor 的「尽量铺开并发」形成互补（`combiner-explainer.md:108-126`）。

**代码锚点**：`src/core/lib/iomgr/combiner.cc:33-34,117-144,155-163,170-238,276-300`；`doc/core/combiner-explainer.md:12-69,108-133`；`src/core/lib/iomgr/exec_ctx.h:174 IsReadyToFinish()`。

**可迁移场景**：任何「借用外部线程 / 不能自建线程池」的库（嵌入式 SDK、宿主插件、JS/Python 扩展）需要保护共享连接状态时，都可以用「MPSC 队列 + 首个入队者执行 + 过载 offload」替代互斥锁；写密集路径再加一个 finally 队列做批量合并。

### 3. 把平台 I/O 收敛成可注入的 EventEngine，以依赖注入完成内核热替换

**它是什么**：`EventEngine`（`include/grpc/event_engine/event_engine.h:38-112`）把网络 I/O、定时器、异步任务调度、DNS 解析全部收进一个 `std::enable_shared_from_this<EventEngine>` 抽象接口，平台实现由 `DefaultEventEngineFactory()`（`src/core/lib/event_engine/default_event_engine_factory.cc:30`）按编译宏选择 `WindowsEventEngine` / `CFEventEngine` / `PosixEventEngine`。应用可用 `SetEventEngineFactory` 或 `SetDefaultEventEngine` 注入自定义实现（`src/core/lib/event_engine/default_event_engine.cc:57,87`），默认引擎则以 `std::weak_ptr` 形式全局保存，无人持有时自动重建。

**为什么这么设计**：接口文档 `:44-52` 直接点名两个动机——挂接到宿主已有的事件循环，以及为每个 channel 配独立引擎以隔离网络 I/O 与回调处理。更关键的是迁移策略：`RegisterEventEngineChannelArgPreconditioning`（`default_event_engine.cc:106-113`）把引擎作为标准对象塞进 `ChannelArgs`，于是同一套 filter 与 transport 代码可以无感地从旧 iomgr 切到新引擎；`src/core/lib/iomgr/AGENTS.md` 明确标注 iomgr "is a legacy component that is being replaced by the Event Engine"。**用一个不可变配置总线做依赖注入点，比逐层传参改造几百万行代码更可控**。

**代码锚点**：`include/grpc/event_engine/event_engine.h:38-112`；`src/core/lib/event_engine/default_event_engine_factory.cc:24-53`；`src/core/lib/event_engine/default_event_engine.cc:38-113`；`src/core/lib/channel/channel_args_preconditioning.cc:26-34`；`src/core/lib/iomgr/AGENTS.md:1-5`。

**可迁移场景**：给长期维护的基础库替换底层 I/O 或调度器时，先定义窄接口 + 工厂注入点 + 配置规范化阶段，让新旧实现按模块逐步切换，而不是搞一次「大爆炸重写」；接口文档要像 `event_engine.h` 一样显式写清所有权、线程安全与禁止阻塞的契约。

### 4. Promise / Party：并发但不并行，把每 RPC 异步状态机压进单个原子字

**它是什么**：`Promise<T>` 本质是「无参调用返回 `Poll<T>` 的函数对象」，组合子（`Seq`、`TrySeq`、`Race`、`Loop`、`Map`、`Join`）在编译期拼成状态机（`src/core/lib/promise/promise.h:23-28`，`poll.h:35,58`）。`Party`（`src/core/lib/promise/party.h:159`）是它们的执行环境，头部注释 `:44-58` 精确区分了 concurrent 与 parallel：最多 16 个 participant 可以**并发**推进，但保证**绝不并行**执行。整个 Party 的运行状态被打包进一个 `std::atomic<uint64_t> state_`（`:620-642`）：低 16 位 `kWakeupMask` 是每个 participant 的唤醒位，接着 16 位 `kAllocatedMask` 是槽位占用位，第 35 位 `kLocked` 表示有人持有执行权，高 24 位 `kRefMask` 是引用计数。

**为什么这么设计**：一次 RPC 内部有多个独立推进又彼此共享状态的异步流程（读、写、取消、超时），把它们放进同一个 Party 后，**共享状态不再需要细粒度锁**：谁抢到 `kLocked` 谁串行轮询所有被唤醒的槽位，退出时一次 CAS 同时释放锁、回收槽位并清掉已消费的唤醒位（`party.cc:374-435`）。而 `WakeupMask = uint16_t`（`activity.h:50`）让一次唤醒只 repoll 真正有进展的 participant，避免「任一事件到来就轮询整条 RPC」的惊群。`RunLockedAndUnref`（`party.cc:293-369`）还用线程局部 `g_run_state` 把同一调用栈里连续的 Party 唤醒合并成批处理，一旦队列已有待跑Party 就 offload 给 EventEngine，防止单个调用链霸占线程。

**代码锚点**：`src/core/lib/promise/party.h:44-67,133-155,159,620-642,657-703`；`src/core/lib/promise/party.cc:293-369,374-468`；`src/core/lib/promise/activity.h:50,87-105,478-645`；`src/core/lib/promise/AGENTS.md:15`。

**可迁移场景**：网络协议栈、数据库连接、游戏会话这类「一个逻辑实体内有多股异步流、但共享可变状态」的场景，可以借鉴「单执行者 + 位图精准唤醒 + 状态字 atomically 打包」；它比给每个字段上锁更简单，也比无锁多写者状态机更容易验证正确性。

### 5. 内存配额按破坏性分级回收，并让回收器自身由 Promise 自举

**它是什么**：`MemoryQuota` 维护一个可超限的 `free_bytes_`，欠债（`free_bytes_ < 0`）时启动一条用 gRPC 自己的 Promise 组合子写成的回收循环（`src/core/lib/resource_quota/memory_quota.cc:475-541`）：`Loop(Seq(等待超债 → Race(benign, idle, destructive) → 执行一个 ReclamationSweep → WaitForSweepPromise))`，再由 `MakeActivity(std::move(reclamation_loop), ExecCtxWakeupScheduler(), ...)` 驱动。`ReclamationPass`（`memory_quota.h:75-91`）把回收动作分成三档：`kBenign`（缩缓冲，外部不可见）、`kIdle`（断空闲连接，不丢在途工作）、`kDestructive`（取消在途请求）。`Race` 按参数顺序偏向第一个就绪者，因此永远优先选破坏性最低的可行动作。

**为什么这么设计**：单个进程承载成百上千条 channel，一个慢消费者或峰值缓冲不能把整个进程 OOM。与其只设一个硬上限直接拒绝分配，不如给系统一条「逐级降级」的退路：先花 CPU 换内存，再牺牲空闲连接，最后才牺牲在途请求。`TryReserve`（`memory_quota.cc:324-346`）还按内存压力做弹性收缩——`pressure > 0.8` 时把 `request.max() - request.min()` 按 `(1 - pressure) / 0.2` 线性压低，让调用方在宽限区间内主动少要内存。**这套回收机制本身就是 Promise 框架的「吃自己的狗粮」式验证**：框架能稳稳托住自己的资源生命周期，才敢托业务。

**代码锚点**：`src/core/lib/resource_quota/memory_quota.h:75-91,391`；`src/core/lib/resource_quota/memory_quota.cc:218-235,303-346,475-541,590`；`src/core/lib/promise/race.h`、`src/core/lib/promise/loop.h`。

**可迁移场景**：做多租户服务、嵌入式网关或高吞吐代理时，用「弹性分配区间 + 按破坏性分级的回收阶梯」替代一刀切的 OOM/限流；回收阶梯要显式标注哪些动作对上层可见、哪些会丢工作，并在压力解除时自动停止回收。

## 代码设计思想

### 1. vtable + 单块连续内存：filter 栈的每调用零逐层分配

`grpc_channel_filter`（`src/core/lib/channel/channel_stack.h:95`）把函数指针与 `sizeof_call_data`、`sizeof_channel_data` 放在一起，`channel_stack.cc:36-48` 的注释给出了精确布局：`{ stack 头 | padding | grpc_channel_element[count] | 各 filter 私有数据（按 GPR_MAX_ALIGNMENT 对齐） }`。`grpc_channel_stack_size`（`:50`）先算出总字节数，一次 `malloc` 搞定所有 filter 的通道状态，per-call 同理；`refcount` 被规定必须是 stack 结构首成员（`channel_stack.h:232-234`），让底层 destroy 与上层 `RefCountedPtr` 共用同一地址。把「函数表 + 数据大小 + 生命周期钩子」绑成一个描述符，换来的是每调用只分配一次内存、遍历栈是连续访存。**迁移点**：任何固定拓扑的中间件管线都可以用「预计算总尺寸 + 连续槽位 + 偏移访问」替代每层各自 `new`，代价是拓扑必须在构建期确定。

### 2. ExecCtx 栈上 TLS + 延迟 Flush：把回调从持锁调用栈里赶出去

`ExecCtx`（`src/core/lib/iomgr/exec_ctx.h:72-95`）在核心入口以栈对象构造，通过 `thread_local ExecCtx* exec_ctx_`（`:231`）全局可见，约定「必须栈分配、不得作为参数传递」。它收集 `closure_list_`（`:224`）与 `combiner_data_`（`:225`），在析构时 `Flush()`（`:128-131`），把本轮要执行的回调推迟到调用栈底部；`HasWork()`（`:160`）与 `IsReadyToFinish()`（`:174`）则向 Combiner 提供「这个借来的线程是否该尽快归还」的决策信号。**为什么**：在持有内部锁的调用栈里直接触发用户回调，是最经典的死锁与重入来源；把回调延迟到栈底 flush，就等于用调用栈本身做了一层天然的事务边界。**迁移点**：C/C++ 底层库如果要回调外部代码，用线程局部延迟队列比到处小心翼翼地「先解锁再回调」更不容易漏。

### 3. `Waker` 一次消费 + `ActionDuringRun` 优先级合并：取消绝不丢给重入唤醒

`Waker`（`src/core/lib/promise/activity.h:87-105`）是不可复制、可移动的一次性句柄：析构即 `Drop()`，`Wakeup()` 内部先 `Take()` 再调用，注释明确「只能唤醒一次」。这杜绝了同一个等待者被重复唤醒两次导致的双完成。`PromiseActivity::Wakeup`（`:553-563`）区分两种情形：若当前线程正在执行本 Activity（`Activity::is_current()`），只设置 `ActionDuringRun::kWakeup` 并原地返回，避免持 `mu_` 递归重入；否则走 `WakeupAsync`，靠 `wakeup_scheduled_` 原子交换去重后调度。运行期间收到的动作存在 `ActionDuringRun {kNone, kWakeup, kCancel}`（`:391`），用 `std::max` 合并（`:415`），**保证 Cancel 永远覆盖 Wakeup**，在 `StepLoop`（`:611`）末尾统一处理。**迁移点**：手写异步状态机时，把「唤醒句柄做成一次性所有权」与「运行内事件先记账、循环末统一结算」两条规则落实到类型系统，可以消掉一大类重入与双重完成 Bug。

### 4. LockfreeEvent：利用指针字对齐低位，把三种状态压进一个原子字

`LockfreeEvent`（`src/core/lib/event_engine/posix_engine/lockfree_event.h:34-64`）用单个 `std::atomic<intptr_t> state_` 同时表达「无事件 `kClosureNotReady=0`」「事件已到但无等待者 `kClosureReady=2`」「等待者 closure 指针」以及「`shutdown_error | kShutdownBit=1`」；`lockfree_event.cc:26-49` 的注释画出了完整 7 条状态转移边，并解释了低位借用的前提——所有内存分配字对齐，低两位恒为 0。`NotifyOn` 与 `SetReady` 通过 CAS 竞争：谁先到谁决定另一方立即执行 closure，不需要任何 mutex。`DestroyEvent()`（`:65`）更要处理一个反直觉竞态：fd 还在 freelist 上时就可能被迟到事件 `SetReady`，所以销毁不是简单赋值，而是 CAS 写一个 `kShutdownBit` 状态防止错误指针泄漏。**迁移点**：单生产者/单消费者的事件通知可以做成「一个原子字 + 标记位 + CAS 交接」，但前提是公开写出状态转移图并证明指针对齐，否则这类技巧极难维护。

### 5. `MAX_EPOLL_EVENTS_HANDLED_PER_ITERATION = 1`：用自我限流换公平性

现代 `Epoll1Poller` 采用单例 `g_epoll_set_`（`src/core/lib/event_engine/posix_engine/ev_epoll1_linux.h:77-92`），一次 `epoll_wait` 最多取 `MAX_EPOLL_EVENTS 100` 个事件（`:36`），但 `ev_epoll1_linux.cc:54` 把每轮可处理事件数限制为 **1**：`ProcessEpollEvents(was_kicked_ ? INT_MAX : MAX_EPOLL_EVENTS_HANDLED_PER_ITERATION, ...)`（`:432`），随后调用 `schedule_poll_again()`（`:442`）把剩余事件交给下一个轮询迭代。反直觉之处在 `Work` 的注释（`:418-419`）：被 kick 时才会一次性收走积压事件。这是一次刻意的公平性取舍——不让某个线程池线程一口气处理整批事件而让其余空闲线程无事可做，也避免单条热连接饿死其他 fd。对比旧 iomgr：`src/core/lib/iomgr/ev_epoll1_linux.cc:204,208` 的 `pollset_neighborhood` / `MAX_NEIGHBORHOODS 1024u` 与 `begin_worker`（`:749`）/ `end_worker`（`:925`）通过「指定唯一 poller + 按核分片的 neighborhood」实现相似的负载扩散，但复杂度高得多。**迁移点**：共享工作队列的消费者不要贪心地一次排干全部任务，限制每轮取用量并主动重新排队，往往比精巧的 stealing 策略更简单且尾延迟更稳。

### 6. `MakePromiseBasedFilter` 适配桥 + No Exceptions 分层错误约定

`src/core/lib/channel/promise_based_filter.h:18-20` 坦白写着：这是让 filter 的 per-call 部分用 Promise 风格编写的脚手架，「大部分会在 Promise 转换完成后移除」。核心是 `ChannelFilter::MakeCallPromise`（`:96`）与模板函数 `MakePromiseBasedFilter<F, kEndpoint, kFlags>()`（`:2463,2501`）——它把一个现代 C++ `ChannelFilter` 子类直接铸造成旧的 `grpc_channel_filter` vtable，逐槽填入 `StartTransportStreamOpBatch`、`InitCallElem`、`sizeof_call_data` 等。与之配套的是 `src/core/AGENTS.md` 的硬规范：核心层禁用 C++ 异常，简单函数返回 `bool`，跨层返回 `absl::Status`/`absl::StatusOr`，Promise 层用 `StatusFlag`/`ValueOrError`，自定义错误类型必须提供降级到 `absl::Status` 的途径。**迁移点**：大规模重构时，与其冻结接口等全部模块改完，不如写一个编译期生成的双向适配器，让新旧模块在同一条管线上共存；同时把错误表示按层约定死，避免迁移期出现异常与错误码混用。

## 精华提炼

- 先把跨模块通信的唯一操作契约（batch + 完成回调）钉死，再让横切特性排成有序线性栈，不要让每个中间件自定义接口。
- 需要序列化共享状态又不能占用/阻塞调用者线程时，用「MPSC 队列 + 首个入队者执行 + 过载 offload」的执行权移交替代 mutex。
- 给延迟敏感的批处理加一层 finally 队列，把同一窗口内的写操作合并成一次写出。
- 替换长期演进项目的基础内核时，靠「窄接口 + 工厂注入 + 配置规范化阶段 + 编译期适配桥」渐进迁移，不要大爆炸重写。
- 同一逻辑实体内多股异步流共享状态时，用「单执行者串行 + 每位参与者一个唤醒位 + 单原子字打包状态」换取无锁与精准唤醒。
- 一次性 `Waker` 所有权加「运行内事件记账、循环末结算、取消覆盖唤醒」，能从类型层面消灭重入与双完成。
- 资源治理要做成按破坏性排序的回收阶梯（缩缓冲 → 断空闲 → 取消在途），并用 `Race` 之类的优先级语义保证永远先选代价最低的动作。
- 共享事件循环的消费者每轮限量取任务再主动重新排队，用自我限流换公平性与尾延迟，比 greedily 排干更稳。

## 边界与代价

**双内核并存是真实的历史税。** `src/core/lib/iomgr/AGENTS.md` 明写 iomgr 是 legacy，`promise_based_filter.h:18-20` 明写脚手架待删，`channel_stack.h:235` 也写着 `grpc_call_stack will be eliminated once the promise conversion completes`。这意味着阅读和调试 gRPC 时必须同时掌握 callback/closure 与 Promise/Party 两套心智模型，调用栈经常在两套之间来回转换，迁移跨度以年计。

**Party 的 16 槽位是硬上限，不是可调参数。** `party.h:133-140` 的 Non-Guarantees 明确不保证顺序、不保证执行线程，且注释「We guarantee safe working of up to 16 un-resolved participants」（`:133`），`party_detail::kMaxParticipants = 16`（`:155`）由唤醒位图宽度决定。要突破就得改状态字布局；同时 `promise.h:23-28` 刻意通过模板传递具体 functor 而避免类型擦除的 `Promise<T>`，代价是编译时间与模板膨胀，对构建系统不友好。

**Combiner 的 offload 依赖有空闲的 EventEngine 线程。** `doc/core/combiner-explainer.md:154-157` 自己承认 `run_finally` 理论上可能被饿死（实践中未发生），`covered_by_poller` 在不确定的路径上只能保守判为 false；`include/grpc/event_engine/event_engine.h:78-88` 也明确警告不要在 EventEngine 回调里做阻塞工作，因为默认线程池扩容不是瞬时完成的，用户自定义引擎甚至可能完全不扩容。

**一手文档存在滞后甚至自相矛盾，必须以源码为准。** `doc/core/grpc-polling-engines.md:112-117` 与 `combiner-explainer.md` 仍是 2017-2018 年文本，讲的 `pollset_neighborhood` / 指定轮询者属于旧 iomgr；现代 `src/core/lib/event_engine/posix_engine/ev_epoll1_linux.cc` 已是单例 epoll set + 每轮 1 事件。更微妙的是 `src/core/lib/promise/AGENTS.md:51` 将 `ArenaPromise` 标为 deprecated「不应在新代码中使用」，同文件 `:72` 却仍建议性能敏感场景考虑它。这类内部不一致恰好说明：大型项目的设计文档会随时间分层沉积，判断「现在的设计」只能读当前分支的实现。

## 关联阅读

- [Tokio：工作窃取调度与协作式预算](../2026-12-12-tokio/README.md)：同为异步运行时，但 Tokio 以多线程工作窃取 + `coop` 预算保证公平，任务可自由跨线程并行；gRPC 的 `Party` 反其道而行之，用「并发非并行」和 16 位唤醒掩码把单实体内的共享状态串行化，Combiner 则解决「借用应用线程时的执行权移交」。一个偏通用调度吞吐，一个偏 RPC 状态机确定性。
- [Envoy：连接线程亲和无锁数据面](../2026-12-16-envoy/README.md)：两者都是 C++ 网络基础设施标杆。Envoy 用 TLS 槽位 + `shared_ptr` 删除器让配置快照跨线程无锁切换，且始终绑定连接线程；gRPC 不依赖长连接线程亲和，而是靠不可变 `ChannelArgs` 在构建期固定 filter 栈、运行期用 Combiner / Party 串行化状态。Envoy 的 warming/active/draining 是动态配置热切换，gRPC 则是「一次构建、整体不可变」。
- [Kubernetes：期望状态调谐与共享 Informer](../2026-12-15-kubernetes/README.md)：Kubernetes 把一致性收敛到共享 Informer 缓存与工作队列的「拥有者 key 归一化」，gRPC 把配置一致性收敛到 `ChannelArgsPreconditioning` 的逐阶段规范化与单块 filter 栈；两者都避免让每个消费者各自维护一份容易漂移的视图。
- [etcd：单调 Revision 与三态 Watch](../2026-12-22-etcd/README.md)：etcd 用 Ready 管道的 `notifyc` 屏障串行化 Raft apply，gRPC 用 Combiner / Party 串行化每条连接或每次 RPC 的状态转换——都是「把并发收束到单写者状态机」的不同尺度实现；etcd 的租约速率整形与 gRPC 的三级内存回收则分别解决分布式与进程内的资源退化。
- [Redis：单线程事件循环与表示编码分离](../2026-12-10-redis/README.md)：Redis 用彻底的单线程事件循环消灭锁竞争，前提是数据结构与计算都留在单线程内；gRPC 面对多语言绑定与不能创建线程的约束，选择了 LockfreeEvent 单字状态机 + 执行权移交 + 并发非并行 Party，说明「单线程」并非消除锁竞争的唯一解。
