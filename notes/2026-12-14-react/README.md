## 一句话定位

React 最值得学的不是「声明式 UI」，而是它如何把一次 UI 更新**改造成一个可以被打断、可以被丢弃、可以按优先级重排的工作单元序列**。当你的系统需要在「计算结果很大」和「结果必须原子可见」之间取得平衡——编辑器、游戏 UI、流式计算、任何带优先级的任务管道——Fiber 的这套双缓冲 + 链表遍历 + 位掩码优先级 + 两阶段提交，是一份可以直接搬的设计蓝图。

## 项目名片

| 项目 | React |
| --- | --- |
| 仓库 | https://github.com/facebook/react |
| Star | 252,571（2026-12-14 现场 `gh api` 核实） |
| 主语言 | JavaScript（Flow 注解，Rollup 构建时做 fork 与 feature flag 替换） |
| 作者/组织 | Meta Platforms, Inc. 及社区 |
| 诞生 | 2013-05-24（GitHub 创建时间），Fiber 重写自 2016 年起 |
| 默认分支 | `main`；本笔记锚点均核实自该分支 |
| 许可证 | MIT |
| 解决的痛点 | UI 是一棵大树，浏览器主线程是单线程；大更新一旦开始就无法被用户交互打断，且中间态不能暴露给用户 |
| 一手材料 | `packages/react-reconciler/src/` 源码、`packages/react-reconciler/README.md`（HostConfig 契约）、`packages/shared/ReactFeatureFlags.js` |

## 它面对的核心难题

**递归调用栈不可暂停。** 传统 UI 渲染是「组件函数调用子组件函数」的深度递归。JS 的函数调用栈一旦压下去，就没有 API 能在第 300 层停住、让位给点击、再回来接着跑。而浏览器主线程同时承担输入、动画、布局，一次 200ms 的渲染会直接把交互冻住。

**但 UI 更新又必须是原子的。** 用户绝不能看到「一半新、一半旧」的 DOM。这带来一个矛盾：计算过程要能被打断和重做，发布结果却要一次性完成。

**还要处理优先级与饥饿。** 输入框的一个按键比后台列表加载更急；但后台任务不能无限被插队饿死。传统「一个 expirationTime 数字」的模型很难同时表达「这批更新属于同一事务」「这几个可以合并」「那几个必须插队」。

**最后，协调算法不该绑定 DOM。** React 同时要服务 DOM、Native、Canvas、测试渲染器、服务端。如果 diff 算法里写着 `document.createElement`，就只有一份实现。

Fiber 架构就是这四条约束逼出来的答案。

## 整体架构

```mermaid
flowchart TB
    subgraph 触发层
      UI[用户事件 / setState / Suspense 恢复]
      SCH[packages/scheduler<br/>优先级队列 + MessageChannel 时间切片]
    end

    subgraph 调度层
      LANE[ReactFiberLane.js<br/>Lane 位掩码 / getNextLanes]
      WL[ReactFiberWorkLoop.js<br/>workLoopConcurrent / performUnitOfWork]
    end

    subgraph 协调层
      BW[ReactFiberBeginWork.js<br/>beginWork / bailout]
      CF[ReactChildFiber.js<br/>reconcileChildrenArray / key Map]
      CW[ReactFiberCompleteWork.js<br/>bubbleProperties 聚合 subtreeFlags]
    end

    subgraph 内存模型
      CUR[(current 树<br/>已提交)]
      WIP[(workInProgress 树<br/>构建中)]
    end

    subgraph 平台层
      HC[ReactFiberConfig.js<br/>HostConfig shim]
      DOM[React DOM]
      NAT[React Native]
      CUS[自定义渲染器]
    end

    UI --> SCH --> LANE --> WL
    WL --> BW --> CF --> CW
    BW --- CUR
    BW --- WIP
    CUR -. createWorkInProgress .-> WIP
    CW --> COMMIT[commitRoot 同步提交]
    COMMIT --> HC
    HC --> DOM
    HC --> NAT
    HC --> CUS
    COMMIT -. 切换 root.current .-> CUR
```

数据流：`触发 → 标 lane → 选下一个 lane → 遍历 WIP 树（可中断）→ 冒泡副作用标志 → 同步 commit → 切换 current 指针`。
控制流的关键在于 `current`/`workInProgress` 两棵树始终并存，用户只会看到 `current`，直到 `commitRoot` 完成。

## 架构设计思想

### 1. 双缓冲 Fiber 树：用「两个版本」换原子可见性

**它是什么**
每棵 UI 树同时维护 `current`（已提交、用户可见）与 `workInProgress`（正在构建）两个版本，二者通过 `alternate` 互相指回。所有更新写在 WIP 树上，commit 阶段才把 `root.current` 切过去。`ReactFiber.js` 的 `createWorkInProgress()` 注释直接点明动机：「We use a double buffering pooling technique because we know that we'll only ever need at most two versions of a tree... This is lazily created to avoid allocating extra objects for things that are never updated.」

**为什么这么设计**
渲染过程中断、重做、并发跑两个优先级时，如果只改一棵树，用户会看到中间态，而且低优先级计算可能污染高优先级结果。双缓冲把「过程」和「结果」物理隔离：WIP 可以反复丢弃，current 永远是一份完整一致的快照。代价是内存翻倍——作者用**惰性创建 + 对象池复用**来缓解：没被更新过的节点永远不分配第二个 Fiber。

**代码锚点**
- `packages/react-reconciler/src/ReactFiber.js` → `createWorkInProgress(current, pendingProps)`：优先复用 `current.alternate`，为空才 `createFiber`；随后从 `current` 拷贝 `memoizedProps`、`memoizedState`、`updateQueue`、`childLanes`。
- 同文件 Fiber 节点字段：`return / child / sibling / alternate / flags / subtreeFlags / lanes / childLanes`——树结构与调度信息存在同一个对象上。

**可迁移场景**
任何「计算中 + 对外可见」分离的场景：编辑器文档模型（draft 与 committed 双份）、游戏帧的 back buffer、配置热更新（新旧配置集并存，校验通过再原子切指针）。判断标准：你的中间态一旦泄漏就会破坏一致性，且重算比修补更便宜。

### 2. 把递归改造成链表遍历：可中断渲染的物理基础

**它是什么**
Fiber 既是「工作单元」也是「树节点」：`child` 指向第一个子节点，`sibling` 指向兄弟，`return` 指向父节点。工作循环一次只处理一个 Fiber，`beginWork` 返回下一个工作对象，返回 `null` 时进入 `completeUnitOfWork` 向上收尾。整个遍历是显式的 `while` 循环，不是函数调用栈。

**为什么这么设计**
函数调用栈无法保存现场、无法从中间恢复、无法丢弃。链表结构则把「下一步做什么」变成一个可读写的变量 `workInProgress`：想在帧边界停下就停，想丢弃整批就把它指向别处。`performUnitOfWork()` 中有一行极具代表性的注释——「Ideally nothing should rely on this, but relying on it here means that we don't need an additional field on the work in progress」——为了少一个字段，直接读 `unitOfWork.alternate`。这种对内存布局的吝啬贯穿整个代码库。

**代码锚点**
- `ReactFiberWorkLoop.js` → `performUnitOfWork(unitOfWork)`：调用 `beginWork`，`next === null` 时转 `completeUnitOfWork`，否则把 `workInProgress = next`。
- 同文件 → `workLoopConcurrentByScheduler()`：`while (workInProgress !== null && !shouldYield())` ——每个节点之后都能检查是否让位。
- 同文件 → `workLoopConcurrent(nonIdle)`：Transition/Retry 工作每 25ms 让一次，Idle 工作每 5ms 让一次，注释说明目的是「降低动画帧率而非避免让位开销」，本质是主动给主线程工作留窗口。

**可迁移场景**
大数据 ETL、增量编译、大表单校验：把「一次递归到底」改写成「显式工作队列 + 单步函数 + 可查询的中断条件」。只要你的任务可能超过一帧，就值得把递归摊平成链表/队列。

### 3. Lane 位掩码：用一个整数同时表达优先级、批次与饥饿控制

**它是什么**
React 把更新优先级编码为 31 个 bit（`TotalLanes = 31`）：`SyncLane = 0b...0010`、`InputContinuousLane = 0b...1000`、`DefaultLane = 0b...0100000`，中间 14 个 `TransitionLane1..14` 是可并行的过渡批次，另有 Retry、SelectiveHydration、Idle 等。`Lanes` 类型就是一个 `number`；多个更新合并 = 按位或，选下一批 = 位运算取最高优先级。`getNextLanes()` 先过滤 suspended、pinged、warm lanes，再取最高优先级集合。

**为什么这么设计**
单个 `expirationTime` 数字只能表达「谁先谁后」，无法表达「这几个更新属于同一批、要一起提交」「这个 lane 挂起了、先做别的 lane」「这批在预热」。位掩码让「状态集合」和「优先级排序」共用一份数据结构：位的位置编码优先级，位的组合编码批次。代价是可读性差、`clz32` 等位运算心智负担高，且 31 位上限是个硬约束。

**代码锚点**
- `ReactFiberLane.js` → 常量定义区（第 40 行起）与 `export type Lanes = number`。
- 同文件 → `getNextLanes(root, wipLanes, rootHasPendingCommit)`：按 `nonIdlePendingLanes & ~suspendedLanes` 等位运算筛出下一批。
- 同文件 → `getHighestPriorityLane(lanes)`（第 750 行）。
- `ReactFiber.js` / `ReactFiberBeginWork.js` → 每个 Fiber 都带 `lanes` 与 `childLanes`，剪枝时直接问「本批 lane 是否命中子树」。

**可迁移场景**
任务调度器中用 bitmask 代替 priority 枚举：既要做优先级队列又要做「同批任务原子提交」时，bit 位置放优先级、bit 组合放批次 ID，比维护两个结构更不容易不一致。日志采样、特性开关分组也适用。

### 4. 两阶段提交：计算可中断，发布必须原子

**它是什么**
渲染阶段（`beginWork`/`completeWork`）只计算 Fiber 树与副作用标志，可随时中断重来；提交阶段（`commitRoot`）同步执行 DOM 变更与 effect，不可中断。`ReactFiberFlags.js` 定义了 `Placement`、`Update`、`ChildDeletion` 等位标志，以及 `MutationMask`、`LayoutMask`、`PassiveMask` 三组"该在哪个阶段处理哪些 flag"的掩码。

**为什么这么设计**
副作用如果边算边执行，中断后就无法回滚——用户会看到半成品。把「决定做什么」和「真正做」分开，前者可以失败、重试、被高优先级结果覆盖，后者只在完整树就绪后一次性跑完。这是「以计算换一致性」的经典取舍。

**代码锚点**
- `ReactFiberFlags.js` → `NoFlags / Placement / Update / ChildDeletion`，以及 `MutationMask = ...`、`LayoutMask = Update | Callback | Ref | Visibility`、`PassiveMask = Passive | Visibility | ChildDeletion`。
- `ReactFiberWorkLoop.js` → `commitRoot(root, finishedWork, lanes, ...)`（第 3723 行）：先 `markRootFinished` 标记完成 lane，再进入提交。
- `ReactFiberCompleteWork.js` → `bubbleProperties(completedWork)`（第 783 行）：`subtreeFlags |= child.subtreeFlags; subtreeFlags |= child.flags` 把子树副作用冒泡到父节点。

**可迁移场景**
数据库迁移、配置发布、消息投递：把「校验/计算差异」与「执行变更」拆成两个阶段，前者可重入，后者短小原子。用位标志而不是布尔字段记录"这一批处理需要哪些动作"，能让阶段分发变成一次掩码测试。

### 5. HostConfig：把平台差异压到一层薄接口后面

**它是什么**
Reconciler 包不直接 import DOM API，而是从一个可被 shim 的模块 `ReactFiberConfig.js` 取平台操作。该文件本体只有一句 `throw new Error('This module must be shimmed by a specific renderer.')`——构建时 Rollup/Jest/Flow 必须把它替换成对应渲染器的实现。`packages/react-reconciler/README.md` 说明 HostConfig 是一个对象，含 `createInstance`、`appendChild`、`supportsMutation` 等方法。

**为什么这么设计**
一套 diff 算法要服务 DOM、Native、Canvas、服务端、测试渲染器。把平台操作收敛到一个接口，核心算法就能保持平台无关、可单测、可复用。用"故意抛错的占位文件"而不是空实现，是为了让配置遗漏在构建期就响亮失败，而不是静悄悄跑出错误行为。

**代码锚点**
- `packages/react-reconciler/src/ReactFiberConfig.js`（20 行）：注释明确「We expect that our Rollup, Jest, and Flow configurations always shim this module」，末尾 throw。
- `packages/react-reconciler/README.md` → "A 'host config' is an object that you need to provide... describes how to make something happen in the host environment"。
- `packages/shared/ReactFeatureFlags.js` → 大量 `__EXPERIMENTAL__` 开关，配合 fork 机制做编译期裁剪，实验特性不进入稳定构建的运行时。

**可迁移场景**
任何需要多后端的引擎：规则引擎对接不同数据源、爬虫对接不同站点、编译器对接不同目标平台。定义一个"必须被替换"的适配层 + 编译期 feature flag，比运行时 if-else 分叉更可控。

## 代码设计思想

### 1. Hook 是挂在 Fiber 上的链表，调用顺序就是身份

**它是什么**
`hook` 结构含 `memoizedState / baseState / baseQueue / queue / next`。`mountWorkInProgressHook()` 把新 hook 追加到 `currentlyRenderingFiber.memoizedState` 链表尾部；`updateWorkInProgressHook()` 沿 `current.memoizedState` 与 WIP 链表同步前进，逐个克隆或复用。

**为什么这么设计**
不用给每个 state 分配 ID、不用 Map 查找，只要调用顺序稳定，第 n 次调用天然对应第 n 个 hook——把"身份"编码进"位置"，省掉一整套键管理。代价正是著名的 Rules of Hooks：条件调用会错位。React 选择用约束换性能与简洁。

**代码锚点**
- `ReactFiberHooks.js` → `mountWorkInProgressHook()`（第 1012 行）、`updateWorkInProgressHook()`（第 1033 行），后者在数量不匹配时明确抛 `'Rendered more hooks than during the previous render.'`。

**可迁移场景**
组件状态管理、插件上下文、有序中间件参数：当对象数量固定且顺序由代码结构决定时，用链表/数组下标代替 ID 映射，并显式把"顺序不可变"写成文档或断言。

### 2. dispatch 阶段就算 eager state，把无效更新挡在调度之外

**它是什么**
`dispatchSetStateInternal()` 在入队前就用 `queue.lastRenderedReducer(currentState, action)` 算出 `eagerState`；若 `is(eagerState, currentState)` 为真，直接 `enqueueConcurrentHookUpdateAndEagerlyBailout()` 返回，不触发重新渲染。

**为什么这么设计**
`setState(x => x)` 这类无变化更新很常见；如果能提前判定"结果不变"，就省掉整棵树的调度。关键前提是 fiber 记录着每个待处理 update 的 lane——代码注释专门解释：否则可能在有排队更新时算出过期的 eager state 并把它插到队列前面。这里体现了 React 一贯的"快路径必须建立在不变量之上"。

**代码锚点**
`ReactFiberHooks.js` → `dispatchSetStateInternal()`（第 3762 行），eager 计算在 3796–3812 行；配合 `basicStateReducer`（第 1294 行）。

**可迁移场景**
状态容器、事件总线：在写入队列前用纯函数预计算并检查等价性，能砍掉大量无效唤醒；但必须先确保"预计算所依赖的版本"是最新的，否则快路径会引入乱序 bug。

### 3. keyed reconciliation：两遍扫描 + Map，把移动识别做成 O(n)

**它是什么**
`reconcileChildrenArray()` 第一遍按位置对齐扫描；一旦遇到 key 不匹配，就调用 `mapRemainingChildren(oldFiber)` 把剩余旧子节点按 key（无 key 用 index）装进 `Map`，第二遍用 `updateFromMap()` 查找复用，匹配后从 Map 删除，最后未被消费的 `existingChildren.forEach(child => deleteChild(...))` 全部删除。

**为什么这么设计**
朴素做法对每次移动都做嵌套查找会退化成 O(n²)；Map 把"跨位置复用"变成常数查找。用 key 表达"这是同一个逻辑节点"，让节点状态在重排后仍然保留。代价是必须要求 key 稳定唯一。

**代码锚点**
- `ReactChildFiber.js` → `reconcileChildrenArray()`（第 1160 行）、`mapRemainingChildren()`（第 452 行附近，Map 类型标注）、`updateFromMap()`（第 969 行）、`placeChild()` 中的 `lastPlacedIndex` 最小移动策略。

**可迁移场景**
列表 diff、增量同步、编辑器 block 模型：给稳定实体显式 ID，用 Map 做两遍匹配，比按下标硬对齐可靠得多。

### 4. 用位标志聚合子树副作用，让剪枝变成一次位测试

**它是什么**
每个 Fiber 有 `flags`（自身副作用）与 `subtreeFlags`（子树副作用）。`completeUnitOfWork` 阶段 `bubbleProperties()` 把子节点的两个标志或运算到自己身上。`beginWork` 里的 `bailoutOnAlreadyFinishedWork()` 只要发现 `!includesSomeLane(renderLanes, workInProgress.childLanes)` 就直接 `return null`，整棵子树不遍历。

**为什么这么设计**
大 UI 树里每次更新只有极小部分真正变化。把"有没有活干"压缩成一个整数标志位，父节点能在常数时间决定跳过整棵子树，这是 React 性能的关键杠杆。位运算同时天然支持"多个副作用共存"（一个节点既要移动又要更新）。

**代码锚点**
- `ReactFiberCompleteWork.js` → `bubbleProperties()`（第 783 行），`subtreeFlags |= child.subtreeFlags | child.flags`。
- `ReactFiberBeginWork.js` → `bailoutOnAlreadyFinishedWork()`（第 3777 行，含 `includesSomeLane(renderLanes, workInProgress.childLanes)` 判断与 `cloneChildFibers`）。
- 同文件 → `beginWork()`（第 4177 行）用 `oldProps !== newProps || hasLegacyContextChanged()` 设置 `didReceiveUpdate`。

**可迁移场景**
增量编译、依赖图重算、ECS：为每个节点维护"自身脏位 + 子树脏位"并在自底向上阶段聚合，可以用一次位测试换掉整棵子树的遍历。

### 5. Scheduler 用 MessageChannel 而非 setTimeout 驱动时间切片

**它是什么**
`Scheduler.js` 用 `MessageChannel` 的 `port.postMessage(null)` 触发 `performWorkUntilDeadline`；`shouldYieldToHost()` 比较 `getCurrentTime() - startTime` 与 `frameInterval`（默认 fork 的 `frameYieldMs = 5`ms，`www` fork 为 10ms，可通过 `forceFrameRate()` 覆盖）。`workLoop()` 中若 task 未过期且 `shouldYieldToHost()` 为真就 break；callback 返回 continuation 函数时，即使还有时间也立即让出主线程。

**为什么这么设计**
源码注释直说原因：「We prefer MessageChannel because of the 4ms setTimeout clamping.」嵌套 `setTimeout(0)` 会被浏览器钳到 4ms，浪费帧预算。MessageChannel 提供宏任务语义但不被钳制。continuation 机制则让渲染任务能"分多次回调完成"，把长任务切成帧大小。

**代码锚点**
- `packages/scheduler/src/forks/Scheduler.js` → `workLoop(initialTime)`（第 193 行）、`shouldYieldToHost()`（第 459 行）、`frameInterval = frameYieldMs`、`MessageChannel` 分支（第 546 行起）、`forceFrameRate()`。

**可迁移场景**
浏览器端长任务拆分、批量数据渲染：把任务设计成"返回 continuation 的可恢复函数"，用 MessageChannel 调度而非 setTimeout；服务端 Node 环境会自动回退到 `setImmediate`。

## 精华提炼 / 可迁移清单

1. 只要结果必须原子可见而过程可能很长，就上双缓冲：**计算写 WIP，发布切指针**，不要边算边改对外状态。
2. 把递归改写成"显式工作单元 + 下一步指针 + 中断条件"，长任务才可能被暂停、恢复、丢弃。
3. 优先级不要只用数字：用 **bit 位置表达优先级、bit 组合表达批次**，一个整数同时解决排序与分组。
4. 副作用分两种阶段处理：**决定做什么可以重入，真正执行必须短小原子**；用位标志跨阶段传递意图。
5. 给每个节点维护"自身脏位 + 子树脏位"并自底向上聚合，剪枝就是一次位测试。
6. 身份能由顺序决定时，就别引入 ID；但要给"顺序不可变"配上显式断言或错误提示。
7. 快路径（如 eager state）必须建立在明确的不变量之上，注释里写清"为什么这样不会算错"。
8. 平台差异压到一层**构建期必须被替换**的适配接口里；故意抛错的占位文件比静默的默认实现更安全。

## 边界与代价

- **内存翻倍与对象池复杂度**：双缓冲让 Fiber 节点最多两份，虽有惰性创建，但大型树（十万级节点）内存开销仍然显著，`resetWorkInProgress` 里那一大段"为什么需要第二次 pass 重置"的注释本身就是复杂度账单。
- **Lane 数量硬上限 31**：`TotalLanes = 31`，位掩码换来性能，也换来不可无限扩展的优先级数量；一旦需要更多并发批次就得重设计。
- **Rules of Hooks 是隐性契约**：用位置当身份很高效，但条件调用会静默错位，只能靠 lint 规则兜底——这是把复杂度从运行时转移到工具链。
- **调度器行为依赖宿主环境**：MessageChannel、`setImmediate`、`setTimeout` 三条回退路径的行为不完全一致，源码里也承认「inferior to native scheduling」；跨端一致性需要额外测试。
- **大量 feature flag 与 fork**：`ReactFeatureFlags.js` 中大量 `__EXPERIMENTAL__` 开关，主分支代码同时容纳多种行为，阅读和调试成本远高于"单一路径"的实现；本篇锚点取自 `main`，稳定版源码可能不同。
- **并发默认开启后的心智负担**：开发者仍需要理解 `startTransition`、`useDeferredValue` 等语义，否则优先级机制反而会制造难以复现的竞态。

## 关联阅读

- [Redis：单线程事件循环与数据结构特化的极致](../2026-12-10-redis/README.md) — Redis 用**单线程事件循环**把并发压平成顺序执行以消灭锁；React 却把一棵树拆成可中断的工作单元、**主动引入并发**。二者是同一问题（单线程上如何既快又响应）的两种相反解法：Redis 靠"每步极短 + 不做抢占"，React 靠"显式可抢占 + 双缓冲回滚"。
- [Tokio：工作窃取+LIFO槽调度、协作式预算与统一 park 反应器](../2026-12-12-tokio/README.md) — Tokio 的 **budget 协作式让出**与 React 的 `shouldYieldToHost()` / `workLoopConcurrent` 是同一思想的两种宿主：前者在 Rust 异步运行时里按操作数让出，后者在浏览器主线程里按毫秒让出；都要求任务本身可恢复。对照看可以理解"可中断性"作为跨语言设计原语的形态。
