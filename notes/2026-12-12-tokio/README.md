## 一句话定位

Tokio 是 Rust 异步生态的事实标准运行时，值得学的是它如何把「一个线程跑成千上万个任务」这件事，从玄学变成一组可推理的工程约束：谁来跑、怎么公平、何时让出、如何唤醒。学它不是学 `async/.await` 怎么写，而是学一个把调度、I/O、计时、任务生命周期全部自己掌控的运行时，是如何在延迟与吞吐、公平与局部性之间逐项取舍的。它是与 Redis 截然相反的样本——Redis 用单线程消解并发，Tokio 用精细的多线程结构驾驭并发。

## 项目名片

| 项 | 内容 |
| --- | --- |
| 仓库 | tokio-rs/tokio |
| Star | 约 34k（2026-12-12 现场核实 34013） |
| 语言 | Rust |
| 作者/维护 | Tokio 团队与 Rust 基金会生态基金资助，Carl Lerche 等发起 |
| 诞生 | 2017 年首次发布，1.0 于 2021 年 |
| 解决的痛点 | 用普通线程写高并发网络服务时的上下文切换成本与回调地狱，用编译器生成的状态机换取零成本抽象 |
| 许可证 | MIT |
| 承载规模 | 大量生产级 Rust 服务与框架（Axum、Hyper 等）的底层运行时 |

## 它面对的核心难题

运行时的本质矛盾是：**任务永不阻塞线程，但线程又会在没有任务时空转**。async 模型把「等待」变成一个可被挂起的 future，于是运行时必须回答四个躲不掉的问题。

第一，**谁来执行**。任务就绪后放进哪个队列、空闲线程如何找到别人的活、如何避免所有线程抢同一个锁——直接决定多核伸缩性。第二，**公平性**。一个永不主动 yield 的死循环 future 会饿死同一线程上的所有其他任务，运行时必须在协作式模型下强制回收控制权。第三，**统一阻塞点**。I/O 就绪、定时器到期、线程唤醒是三种不同事件，如果各自轮询就浪费 CPU，必须把它们收敛到同一个「park」出口。第四，**任务生命周期**。一个任务同时被调度器、waker、JoinHandle 持有引用，何时真正释放内存不能靠 GC，必须在无 GC 的语言里用状态机精确定义。

这四个问题没有银弹，Tokio 的答案是四套彼此咬合的机制：工作窃取调度器、协作式预算、统一 park 反应器、原子任务状态机。

## 整体架构

```mermaid
graph TB
    SPAWN[用户 spawn future] --> INJECT[全局注入队列 Inject<br/>Mutex 保护的 MPSC]
    INJECT --> WORKER[多线程 Worker 池]
    subgraph WT[单个 Worker Core]
        LIFO[LIFO 槽<br/>刚唤醒的任务]
        LOCAL[本地运行队列<br/>256 槽环形缓冲]
        LIFO --> LOCAL
    end
    WORKER --> LIFO
    LOCAL --> POLL[Core::poll 执行 future]
    POLL -.yield/挂起.-> LOCAL
    POLL -.Pending.-> PARK[统一 park 点]
    POLL -.spawn 子进程.-> INJECT
    REACTOR[IO Driver / mio<br/>epoll + Waker] -.I/O 就绪.-> PARK
    WHEEL[6 层时间轮 Wheel<br/>64 槽 × 6] -.定时到期.-> PARK
    PARK -.唤醒.-> WORKER
    STEAL[steal_work 工作窃取] -.从别的 Worker 偷.-> LOCAL
    COOP[协作式 Budget<br/>每次 poll 128 操作] -.预算耗尽.-> INJECT
```

数据流：任务从全局注入队列或本地 spawn 进入某个 Worker 的 LIFO 槽与本地队列，`run_task` 取出后调用 `Core::poll` 驱动 future。future 返回 Pending 时挂起，Worker 走到统一 park 点阻塞。I/O driver、时间轮、其他 Worker 的唤醒信号都汇入这个 park 点，把对应任务重新置为 notified 并推回队列。控制流的关键在两条虚线：`steal_work` 让空闲 Worker 主动找活，`coop` 预算让跑太久的任务被强制重新排队。

## 架构设计思想

### 思想一：工作窃取 + 全局注入队列，让「谁执行」变成无中心的负载均衡

**它是什么**：每个 Worker 线程持有一个私有的 256 槽本地运行队列，新任务优先入本地；全局只有一个 `Inject` 注入队列（Mutex 保护的 MPSC）作为外部与溢出任务的入口。空闲 Worker 通过 `steal_work` 从随机起点遍历其他 Worker，用 `steal_into` 偷走对方队列一半的任务。

**为什么这么设计**：如果所有任务进一个全局队列，每次取任务都要抢锁，线程越多锁竞争越惨烈。Tokio 的取舍是「本地无锁、全局兜底」——绝大多数操作落在无需同步的本地队列，只有外部 spawn 和窃取才碰共享结构。窃取从随机起点开始（`fastrand_n`），并且只有少于一半的 Worker 处于 searching 状态时才允许新的窃取（`transition_worker_to_searching`），这是主动抑制「惊群」：不让所有空闲线程同时扑向同一个目标。代价是偷来的任务缓存局部性差，换来的是负载均衡和伸缩性。

**代码锚点**：`tokio/src/runtime/scheduler/multi_thread/worker.rs` 的 `Worker`、`next_task`、`steal_work`、`transition_to_searching`，随机起点用 `self.rand.fastrand_n(num as u32)`；队列在 `tokio/src/runtime/scheduler/multi_thread/queue.rs`（`LOCAL_QUEUE_CAPACITY = 256`、`steal_into`、`steal_into2`）；全局注入队列在 `tokio/src/runtime/scheduler/inject.rs`（`Inject`、`Mutex<Synced>`）。

**可迁移场景**：任何自建线程池/任务调度器，只要任务是独立可迁移的，都应优先「线程本地队列 + 全局兜底 + 工作窃取」，而不是单一共享队列。关键是配一个 searching 状态门控来避免窃取风暴。

### 思想二：LIFO 槽 + 限时轮询，用局部性对抗延迟

**它是什么**：每个 Worker 除本地队列外还有一个单槽的 `lifo_slot`。`next_local_task` 永远先看 LIFO 槽：`self.lifo_slot.take().or_else(|| self.run_queue.pop())`。刚被唤醒的任务放进这个槽，下一个 poll 立刻执行它。但 LIFO 不能无限——`MAX_LIFO_POLLS_PER_TICK = 3`，一个 tick 内最多连续 3 次吃 LIFO 槽，之后必须回头看本地队列和全局队列。

**为什么这么设计**：刚唤醒的任务，它要访问的数据（socket 缓冲、状态对象）大概率还在 CPU 缓存里，立刻执行命中率最高，延迟最低。这是经典的「消息传递的局部性红利」。但纯 LIFO 会让先来的任务饥饿——如果一个任务每次唤醒都把自己放回 LIFO 槽，它就能无限插队。Tokio 用 `MAX_LIFO_POLLS_PER_TICK` 给这个红利封顶，再用 `global_queue_interval`（按 tick 动态调整）周期性强制检查全局队列，防止本地队列和 LIFO 槽把外部任务饿死。**这是「优化局部性」与「保证公平」之间一个极克制的量化折中。**

**代码锚点**：`worker.rs` 的 `next_local_task`（LIFO 优先）、`run_task` 中 `lifo_polls >= MAX_LIFO_POLLS_PER_TICK` 的判定、`lifo_slot` 字段、`tune_global_queue_interval`，以及 `next_task` 里 `self.tick % self.global_queue_interval == 0` 的全局队列检查。

**可迁移场景**：设计任何「刚完成 A 就接着做 A 的下一段」的流水线（网络包处理、消息分派）时，用 LIFO 保缓存局部性，但一定配一个「每 N 次强制公平轮询」的阀门，否则会被单个热任务饿死整个队列。

### 思想三：协作式调度预算，在没有抢占的语言里实现公平

**它是什么**：Tokio 给每次 `poll` 分配一个预算 `Budget(Some(128))`，运行时库里的关键点（`consume_budget`）会消耗预算；预算耗尽时该任务被强制让出，重新排队。用户提供 `unconstrained` 可以关闭这个约束（`Budget(None)`）。

**为什么这么设计**：Rust 的 async 是协作式的——future 不主动 `return Poll::Pending`，运行时没有权力剥夺它的线程（没有抢占式信号）。一个写错的死循环 future 就能卡死整个 Worker。但完全信任用户主动 yield 不现实，所以 Tokio 在**自己的库代码里**埋入让出点：每次 poll 给 128 个单位，读取、channel 操作等关键点各消耗一个，用完就 `yield_now`。这是「不抢占，但在受控点强制协作」——既保留了协作式的低开销，又堵住了饿死漏洞。128 这个数字是启发式的（源码注释明确说会随着生态 yield 点增多而调整），本质是一个吞吐与公平的调参旋钮。

**代码锚点**：`tokio/src/task/coop/mod.rs` —— `Budget(Option<u8>)`、`Budget::initial()` 返回 `Budget(Some(128))`、`Budget::unconstrained()`、`has_budget_remaining()`、`budget()` / `with_budget()`；让出点在 `tokio/src/task/coop/consume_budget.rs`，模块头注释直言「a task that does not yield... will starve other tasks」。

**可迁移场景**：在协作式任务系统（协程、Actor、JS 微任务、自研调度器）里，不要指望每个任务自觉 yield。在框架的受控执行点埋预算计数器，超限强制让出。同时留一个「脱离预算」的显式逃生口给确实需要长跑的任务，并把默认值注明是启发式。

### 思想四：统一 park 出口，把三种等待事件收敛到一个阻塞点

**它是什么**：Worker 在没有任务可做时，统一调用一个 `Park` 实现阻塞自己。这个 park 被 I/O driver 接管：`Driver::park` 内部调用 `turn()`，用 mio 的 `poll` 同时等待 I/O 事件、定时器到期和显式唤醒（`mio::Waker`）。`ParkThread` 用 `EMPTY/PARKED/NOTIFIED` 三态 + condvar 处理纯线程唤醒。

**为什么这么设计**：如果 I/O 轮询、定时器检查、线程条件等待各有各的阻塞循环，Worker 要么忙轮询浪费 CPU，要么睡在一个事件上错过另外两个。统一 park 让线程「一次睡下，任一事件都能唤醒」——mio 的 `Waker` 让外部线程能穿透 epoll 唤醒 driver，`turn()` 一次 poll 处理所有到期的 fd 与唤醒 token。这是反应器（Reactor）模式的完整落地：事件源注册到下层的 epoll，就绪后统一分发到对应任务。代价是 driver 成为单点，所有唤醒都要过它。

**代码锚点**：`tokio/src/runtime/io/driver.rs` —— `Driver`、`park`、`park_timeout`、`turn`（内部 `self.poll.poll(events, max_wait)`）、`unpark`（`self.waker.wake()`）、`register`、`Direction::Read => Ready::READABLE`；唤醒 token `TOKEN_WAKEUP`；`tokio/src/runtime/park.rs` 的 `ParkThread` / `UnparkThread` / `Inner` 三态。

**可迁移场景**：事件驱动系统要有一个统一的「无处可去时睡在哪里」的出口，把定时器、I/O、外部唤醒都接到这一个阻塞点上，而不是分散轮询。用可变句柄（如 mio Waker）让外部线程能打断这个阻塞。

### 思想五：六层时间轮，把定时器管理从 O(log n) 降到与数量无关

**它是什么**：定时器不进二叉堆，而是放进 `Wheel`——6 层、每层 64 槽（`BITS_PER_LEVEL = 6`、`NUM_LEVELS = 6`），总跨度 `1 << 36`。每个 `Level` 用 `occupied` 位图标记哪些槽有任务，`next_expiration` 用位运算找到下一个该处理的槽，无需遍历空槽。

**为什么这么设计**：海量定时器（每连接一个超时）用堆管理，插入/删除是 O(log n)，且堆顶比较有常数开销。时间轮把「时间」切成固定粒度的槽，任务按到期时间挂进对应槽，插入是 O(1) 的链表头插；推进时只处理当前槽，位图让空槽跳过近乎零成本。层级结构解决跨度问题：低位层粒度细、容量小，高位层粒度粗、跨度大，任务到期前会从高层逐级「降级」到低层。代价是时间精度被槽粒度量化，且超过 `MAX_DURATION` 的定时器要做回绕处理（源码有专门的 wrap 逻辑）。

**代码锚点**：`tokio/src/runtime/time/wheel/mod.rs` —— `Wheel`、`NUM_LEVELS = 6`、`BITS_PER_LEVEL = 6`、`MAX_DURATION = 1 << (BITS_PER_LEVEL * NUM_LEVELS)`、`level_for`、`poll`；`tokio/src/runtime/time/wheel/level.rs` —— `Level`、`slot: [LinkedList<TimerShared>; LEVEL_MULT]`（`LEVEL_MULT = 1 << BITS_PER_LEVEL = 64`）、`occupied` 位图、`next_expiration` / `next_occupied_slot`（用 `rotate_right` 找下一个占用槽）、`add_entry`、`remove_entry`。

**可迁移场景**：需要管理大量超时/调度任务（连接超时、重试退避、定时快照）且对精度要求不苛刻时，时间轮比堆更稳——插入删除 O(1)，空转成本几乎为零。用位图标记占用槽是关键技巧，能让「找下一个到期」变成几次位运算。

## 代码设计思想

### 一、任务状态机：一个 AtomicUsize 编码全部生命周期

任务的状态不是一堆 bool，而是一个 `AtomicUsize` 的位图：`State { val: AtomicUsize }`。`RUNNING = 0b0001`、`NOTIFIED = 0b100`，还有 `COMPLETE`、`CANCELLED`、`JOIN_INTEREST`、`JOIN_WAKER` 等位；引用计数也塞进同一个字（`INITIAL_STATE = (REF_ONE * 3) | JOIN_INTEREST | NOTIFIED`）。所有状态迁移都是一次 CAS（compare-and-swap）。代码锚点：`tokio/src/runtime/task/state.rs` 的 `State` 及 `transition_to_running` / `transition_to_notified` / `transition_to_completed` 系列。

**可迁移**：无 GC 环境里，凡是有多方持有引用的对象，把「状态 + 引用计数」打包进一个原子字、用 CAS 做迁移，比多个独立字段加互斥锁更快，也把「何时释放」变成可推理的状态转换。

### 二、Core::poll 的阶段机：future、schedule、waker 三者分离

`Cell<T, S>` 把 future 存在 `Stage::Running(future)` 里，poll 时取出、执行、根据结果决定阶段迁移；调度器 `S: Schedule` 是泛型参数，waker 单独存 `UnsafeCell<Option<Waker>>`，任务归属用 `owner_id` 追踪。这让同一套任务核心能服务于多线程、单线程、local 三种调度器。代码锚点：`tokio/src/runtime/task/core.rs` 的 `Cell<T, S>`、`Stage::Running`、`poll`、`owner_id`、`queue_next`、`waker` 字段。

**可迁移**：把「任务内容」「调度策略」「唤醒通道」做成三个正交的组件，用泛型参数注入策略，而不是在任务里硬编码一种调度方式。这是策略模式在零成本抽象下的实现。

### 三、溢出即搬移一半：用摊销思想处理队列满

本地队列满时（`push_back_or_overflow`），不是拒绝任务，而是把当前队列的一半（128 个）搬到全局注入队列，腾出空间。`NUM_TASKS_TAKEN = LOCAL_QUEUE_CAPACITY / 2`。代码锚点：`queue.rs` 的 `push_back_or_overflow`、`push_overflow`、`NUM_TASKS_TAKEN`，搬移后调用 `overflow.push_batch` 并 `stats.incr_overflow_count()`。

**可迁移**：有界缓冲区满时的通用手法不是扩容或拒绝，而是「批量转移一半到后备结构」——一次付出 O(n/2)，换来后续大量插入无需再处理，摊销成本极低。这与 Redis 渐进式 rehash 是同一种「摊平」思想的不同应用。

### 四、全局队列按 tick 自适应轮询，而非固定频率

`next_task` 里不是每次都查全局队列，而是 `self.tick % self.global_queue_interval == 0` 才查，且 `global_queue_interval` 会由 `tune_global_queue_interval` 根据统计动态调整（变化超过 2 才更新，避免抖动）。代码锚点：`worker.rs` 的 `tick`、`global_queue_interval`、`tune_global_queue_interval`、`next_task`。

**可迁移**：公平性检查本身有成本，频率应该是自适应的——负载变化时动态调整检查间隔，并设一个「变化阈值」防止参数本身频繁抖动。固定写死的轮询间隔在负载变化时要么太激进要么太迟钝。

### 五、Loom 抽象的并发原语：测试期可建模，运行期零成本

所有并发原语来自 `crate::loom::sync` 而非标准库（如 `loom::sync::atomic::AtomicUsize`、`Mutex`），loom 是一个能在测试时穷举线程交错、检测数据竞争的工具。`queue.rs` 里在 loom 模式下把 `LOCAL_QUEUE_CAPACITY` 从 256 降到 4，缩小状态空间以便穷举。代码锚点：`state.rs` 的 `use crate::loom::sync::atomic::AtomicUsize`、`inject.rs` 的 `crate::loom::sync::Mutex`、`queue.rs` 的容量条件编译。

**可迁移**：并发正确性不能靠跑几次测试碰运气。把并发原语抽象成一层，测试期换成可穷举交错的工具，生产期零成本映射回原生原语；测试时缩小数据结构规模让状态空间可枚举。

## 精华提炼 / 可迁移清单

1. 并发任务调度优先「线程本地无锁队列 + 全局兜底队列 + 工作窃取」，而不是所有线程抢一个共享队列。
2. 工作窃取要设 searching 状态门控，只允许少于一半的空闲线程同时偷，抑制惊群。
3. 用 LIFO 槽保缓存局部性，但必须配一个「每 tick 最多 N 次」的公平阀门防止饥饿。
4. 协作式系统要在框架受控点埋预算计数器，超限强制让出，不指望任务自觉 yield。
5. 给运行时留一个统一的 park 阻塞出口，把 I/O、定时器、外部唤醒都收敛到它，避免分散轮询。
6. 海量定时器用分层时间轮 + 占用位图，插入删除 O(1)，跳过空槽近乎零成本。
7. 多引用对象的生命周期用「状态 + 引用计数」打包进一个原子字，CAS 迁移，精确控制释放时机。
8. 有界队列满时批量转移一半到后备结构，用摊销代替扩容或拒绝。
9. 并发原语抽一层 loom 抽象：测试期穷举交错查竞争，生产期零成本，测试时缩小数据规模。

## 边界与代价

**复杂度极高，调试门槛陡峭**。六层时间轮、LIFO 槽、工作窃取、原子状态机叠加，正确性依赖大量不变量。Tokio 用 loom 穷举交错才敢这么写——普通团队照搬这套结构，很可能引入自己无法调试的竞态。这些机制的收益要在高并发场景下才显现，低负载时反而得不偿失。

**协作式调度有硬伤**。预算机制只在 Tokio 自己的库代码里埋点，用户写的纯计算循环（不含任何 Tokio 异步操作）不会消耗预算，依然能把线程卡死。官方因此提供 `spawn_blocking` 和 `block_in_place`，等于承认「协作式无法防住所有用户代码」。`Budget::initial() = 128` 是启发式常数，源码注释直言会随生态变化调整——这是经验值，不是定理。

**时间轮牺牲精度换吞吐**。定时器精度受槽粒度量化，超长定时器要做回绕，代码里专门处理 `MAX_DURATION` 之外的 wrap 逻辑。对硬实时或微秒级精度要求的场景并不合适。

**LIFO 与公平是持续的张力**。LIFO 槽优化局部性但天然偏向热任务，`MAX_LIFO_POLLS_PER_TICK` 和 `global_queue_interval` 都是可调参数，说明这里没有静止的最优解，只有随负载变化的权衡。

**与 Redis 的对照**：Redis 用单线程把并发复杂度整体消除，Tokio 用精细结构正面驾驭并发。前者简单但吃不满多核，后者能榨干多核但把复杂度推到极致。选哪个取决于问题是「状态简单、要极致延迟」还是「任务海量、要伸缩性」。

## 关联阅读

- **Redis**（2026-12-10，存储与数据库）：单线程事件循环 vs Tokio 多线程工作窃取——同为事件驱动，一个用约束消解并发，一个用结构驾驭并发，是理解「并发取舍光谱」两端的最佳对照。
- 待补充：Envoy（线程本地存储 + 事件循环，与 Tokio 的多线程模型对照）、Linux CFS 调度器（公平性与工作窃取的操作系统视角）。
