## 一句话定位

这篇要学的不是「Vue 怎么写模板」，而是三条边界如何被同时收紧：**编译器与运行时之间的契约**（PatchFlags + Block Tree，运行时不再猜哪里会变）、**响应式图的数据结构**（Dep 与 Subscriber 之间用带版本号的 Link 双向链表连接，推拉结合、值不变即截断传播）、**批处理调度器**（组件 uid 拓扑序 + 位标志去重 + 微任务单次 flush）。它示范了「声明式语法 + 细粒度更新」这对看似矛盾的诉求，如何靠把确定性尽量前移到编译期、把不确定性收进一个可撤销的优化协议来解决。

> 路径约定：下文 `xxx/src/...` 均相对仓库 `packages/` 目录，即 `reactivity/src/...` = `packages/reactivity/src/...`。所有行号对应 `main` 分支 HEAD `79fb253e7fc416c8d38f2473cec57aa9527a74df`（2026-12-29 经 `gh api` 拉取），版本号 `3.5.48`。行号会随版本漂移，引用时以函数/类名为准。

## 项目名片

| 维度 | 事实 |
| --- | --- |
| 项目 | Vue 3 核心仓 `vuejs/core`（pnpm workspace 单体仓，12 个 `packages/*` 目录） |
| Star / 语言 / 许可 | 55,582 star（2026-12-29 现场 `gh api repos/vuejs/core` 核实）；TypeScript；MIT；默认分支 `main` |
| 作者 / 组织 | Evan You 创建，Vue.js 核心团队与社区维护；`vuejs/core` 仓库创建于 2018-06-12（Vue 3 开发仓，早期代号 vue-next）；Vue 3.0 于 2020-09-18 发布 |
| 主线状态 | `package.json` version `3.5.48`，CHANGELOG 最新条目 2026-12-18；`main` 上响应式已换成 Link 图实现（见 `computed.ts:21-24`），并非旧版 Set 模型 |
| 解决的痛点 | 模板要同时具备声明式可读性与手写虚拟 DOM 的更新精度；响应式要同时避免「每次求值重建依赖集合」与「上游变了但结果没变仍向下游传播」；调度要同时满足合并渲染、父先子后、卸载即跳过、递归可限 |
| 架构规模 | `reactivity`、`runtime-core`、`runtime-dom`、`runtime-test`、`compiler-core`、`compiler-dom`、`compiler-sfc`、`compiler-ssr`、`server-renderer`、`shared`、`vue`、`vue-compat` |
| 一手材料 | 源码头注释即设计文档：`shared/src/patchFlags.ts:1-18`、`runtime-core/src/vnode.ts:248-252`、`scheduler.ts:8-22`、`dep.ts:21-39`；另有 `CHANGELOG.md`、每文件 `__tests__` 套件；官方用户文档在 `vuejs/docs` 另仓，不在本仓 |

## 它面对的核心难题

**难题一：声明式模板的表达力，与「每次更新只付出变化量」的成本之间的张力。** 朴素虚拟 DOM 的做法是每次渲染产出一棵新树、逐节点 diff，成本与树大小成正比；可模板的结构在编译期就完全确定——`<div class="a">{{ msg }}</div>` 里只有一个文本节点会变。如果运行时还要像处理手写 `h()` 那样去比较 key、枚举 props、递归子节点，就是把编译器早已知道的信息全部扔掉重算。Vue 3 的答案是让编译器把「哪里会变」写进产物（位标志、动态 prop 键名数组、块内动态子节点清单），运行时只按标记执行——但代价是这份契约必须对「不走编译器的代码」也安全。

**难题二：细粒度响应式的成本与一致性。** 粒度粗（只按组件脏标记）会重渲染过多；粒度细到每个属性一个订阅集合，则要回答三个问题：一次写操作同时触及多个源时，中间派生值会不会被算两次（glitch）；派生值重算后和原来一样，下游还要不要重跑；依赖集合每次求值都重建，热路径上的对象分配谁来付。`reactivity/src/dep.ts` 的 `Link` 类注释（`:21-39`）直接给出了新一代答案：一条边同时是两个双向链表的节点，带一个 `version`，求值前全部置 `-1`、求值中同步版本、求值后仍为 `-1` 的就是不再需要的依赖。

**难题三：批量调度里的顺序即正确性。** 一次用户交互往往同步改多处状态，逐个触发渲染是 N 倍浪费，所以要合并到微任务；但合并之后必须回答：父组件和子组件谁先跑？父更新时把一个子组件卸载了，排在其后的子任务怎么办？一个组件更新时改了子组件的 props，会不会形成「更新触发更新」的环？`scheduler.ts:8-22` 的注释把最后一条写得很直白：`Array.prototype.push` 这种「写后又读」的方法会让 effect 自触发成死循环（#1740），所以自递归默认禁止，只有组件更新函数与 watch 回调（#1801、#1727）列入白名单。

**难题四：语法糖的体验由谁买单。** `<script setup>` 里作者希望在模板中写 `count` 而不是 `count.value`、写解构出的 `props` 别名而不是 `props.foo`。运行时代理转发（每次访问过一层 Proxy、组件实例要暴露全部绑定）是一种付法；Vue 3 选择编译期付：`compileScript` 用 Babel AST 给每个绑定打上 `BindingTypes`，模板编译器据此直接生成 `count.value`、`_unref(maybe)` 或 `__props.foo`——能静态确定的零开销，只有静态不确定的才包一个 `unref`。

## 整体架构

三条流水线在三个包里闭环：**SFC/模板 → 编译器产物 → 运行时挂载 → 响应式图驱动重渲染**。

```mermaid
flowchart TB
  subgraph COMP["编译期 packages/compiler-*"]
    A["template 字符串"] --> B["baseParse 解析为 AST"]
    B --> C["transform 管道<br/>nodeTransforms x directiveTransforms"]
    C --> D["cacheStatic 常量分级与静态缓存"]
    D --> E["generate 输出 render 函数<br/>_hoisted_n / _cache[n] / patchFlag"]
    S["script setup 源码"] --> SS["compileScript<br/>产 bindingMetadata"]
    SS -.-> C
  end

  subgraph RT["运行时 packages/runtime-core"]
    F["render 函数执行<br/>openBlock / createBlock"] --> G["VNode 树 + dynamicChildren 块树"]
    G --> H["patch 差分<br/>optimized 由 dynamicChildren 决定"]
    H --> I["HostConfig 宿主操作<br/>insert / patchProp / remove"]
  end

  subgraph RE["响应式 packages/reactivity"]
    J["ReactiveEffect 组件的 render"] --> K["Dep 与 Link 与 Subscriber<br/>推拉结合的依赖图"]
    K --> J
  end

  E --> F
  L["scheduler.ts<br/>queueJob 按 id 二分插入, flushJobs 微任务"] --> J
  K -- "trigger 标脏入批" --> L
  M["runtime-dom<br/>nodeOps 与 patchProp"] --> I
  N["runtime-test 自定义 HostConfig"] --> I
  O["server-renderer 走编译产物做字符串拼接"] -.-> COMP
```

数据流与控制流的四段：

1. **编译期**：`baseCompile`（`compiler-core/src/compile.ts:67-122`）= `baseParse` → `transform`（节点转换按「进入时注册、退出时执行」的顺序走完整棵树）→ `generate`。`transform` 收尾时调用 `cacheStatic` 做常量分级与缓存（`transform.ts:334-356`）。
2. **挂载期**：组件实例创建时 `setupRenderEffect` 把 `componentUpdateFn` 包成一个 `ReactiveEffect`，其 scheduler 是 `() => queueJob(job)`（`renderer.ts:1645-1658`）。首次 `update()` 同步执行 render 函数，`openBlock()/createBlock()` 在 `currentBlock` 上收集动态子节点，产出 subTree，再经 `patch(null, subTree)` 调 HostConfig 落到真实 DOM。
3. **更新期**：写 `ref.value` 或改 `reactive` 属性 → `Dep.trigger()` 递增版本、`notify` 把订阅者批量标脏 → `endBatch` 逐个调 `effect.trigger()` → 组件 effect 的 scheduler 把 job 入队 → 微任务 `flushJobs` 按 uid 升序执行 → `job` 是 `effect.runIfDirty`，先判脏再决定是否真的重渲。
4. **宿主边界**：`runtime-core` 不 import 任何 DOM API；`createRenderer(options)` 从入参解构出 `insert/patchProp/createElement/...`（`renderer.ts:362-381`），`runtime-dom` 注入 `nodeOps`（`runtime-dom/src/nodeOps.ts:44-`）与 `patchProp`（`runtime-dom/src/patchProp.ts`），`runtime-test` 注入内存对象实现，SSR 走另一套编译产物（`compiler-ssr`）。

## 架构设计思想

### 思想一：编译器写契约，运行时读契约——PatchFlags 与 Block Tree

**它是什么**：编译器为每个元素/组件生成一个整数 `patchFlag`，用位表示「这个节点会变的部分」：`TEXT=1`、`CLASS=1<<1`、`STYLE=1<<2`、`PROPS=1<<3`（此时附加一个 `dynamicProps` 键名数组）、`FULL_PROPS=1<<4`（动态键名，必须全量比较 props）、`NEED_HYDRATION=1<<5`、`STABLE_FRAGMENT/KEYED_FRAGMENT/UNKEYED_FRAGMENT`、`NEED_PATCH`、`DYNAMIC_SLOTS`；负数留给两个特殊语义：`CACHED=-1`、`BAIL=-2`（`shared/src/patchFlags.ts:19-124`）。在此之上是 **Block Tree**：以 v-if 分支和 v-for 片段为边界，`openBlock()` 开一个收集槽 `currentBlock`，块内凡是 `patchFlag>0` 或是组件的 vnode 都会被 `push` 进去（`vnode.ts:522-539`），最后 `createBlock()` 把这个数组存成块根节点的 `dynamicChildren`（`vnode.ts:312-324`）。

**为什么这么设计**：模板语法保证「同一模板位置上的节点结构在两次渲染间是稳定的」，编译器知道得比运行时多——它知道这个 div 只有 text 是动态的，知道这组 props 里只有 `id` 与 `class` 可能变。让编译器用最小代价（一个整数 + 一个静态字符串数组）把这确定性写进产物，运行时就可以把「递归 diff 整棵子树」降级为「按数组逐项 patch 动态节点，再按位检查属性」。代价是契约的双向性：只要结构可能变化就必须切新块（v-if 的每个分支、v-for 的每个片段各自是块），并且块数组必须与上一轮一一对应、长度相等，运行时对此有强制校验（见代码思想四）。

**代码锚点**：
- `shared/src/patchFlags.ts:1-18`：头注释给出「optimized mode」的完整定义——遇到带 `dynamicChildren` 的块就进入优化模式，只处理被显式标记的部分；`:103-109` 说明负数特殊标志只用 `===` 比较。
- `compiler-core/src/transforms/transformElement.ts:754-776`：patchFlag 的推导逻辑——有动态键名 → `FULL_PROPS`，否则分别按 class/style/props/hydration 监听 OR 上位；`:114-119` 决定哪些元素必须自己成为块（动态组件、Teleport、Suspense、svg/foreignObject/math）。
- `compiler-core/src/transform.ts:358-404`：`createRootCodegen` 把单元素根 `convertToBlock`，多根产出 `STABLE_FRAGMENT` 的片段块。
- `compiler-core/src/transforms/vFor.ts:101-122`：`isStableFragment` 由源表达式是否常量决定；不稳定片段 `disableTracking=true`（v-for 永远自己 diff 子项），并按有无 key 选 `KEYED_FRAGMENT` / `UNKEYED_FRAGMENT`。
- `runtime-core/src/vnode.ts:248-274`、`:312-324`：`blockStack`/`currentBlock` 的栈式开关；`setupBlock` 保存 `dynamicChildren` 并把块本身登记进父块。
- `runtime-core/src/renderer.ts:385-394`、`:903-912`、`:932-982`：`optimized` 缺省值就是 `!!n2.dynamicChildren`；`patchBlockChildren` 按同一索引成对 `patch(..., true)`；`patchElement` 在 `patchFlag>0` 时按位分派到 `hostPatchProp(el,'class'/...)`、只遍历 `dynamicProps`、或 `hostSetElementText`。

**可迁移场景**：任何「上层能静态分析、下层要反复执行」的系统——表格驱动引擎、规则引擎、编辑器、查询计划缓存。让分析方把结论压成紧凑的整数/数组随任务一起下发，执行方只做 `&` 判断与直接索引；同时必须为「无法静态判定」保留一个显式的未知标记（这里是 `FULL_PROPS`/`BAIL`/`0`），而不是靠运行时猜。

### 思想二：推拉结合的响应式图——Link 双向链表、版本号与按值截断

**它是什么**：`Dep`（一个响应式源，如 `ref.value` 或 `reactive` 的某个 key）与 `Subscriber`（`ReactiveEffect` 或 `ComputedRefImpl`）之间的多对多关系，实体化为一个 `Link` 对象；这个 Link 同时是两条双向链表的节点：订阅者侧的 `deps` 链（`nextDep/prevDep`）与源侧的 `subs` 链（`nextSub/prevSub`），并自带 `version`（`dep.ts:32-62`）。**写侧（push）**：`Dep.trigger()` 只做 `this.version++; globalVersion++` 然后 `notify()`，`notify()` 在一个 `startBatch/endBatch` 区间内遍历 `subs` 调每个订阅者的 `notify()`：普通 effect 只置 `NOTIFIED` 位并挂进 `batch` 链表，computed 额外标 `DIRTY` 并返回 `true` 让 `Dep.notify` 顺带通知它自己的 `dep`（把「可能变脏」沿计算链传播下去）。**读侧（pull）**：批结束后 `endBatch` 才逐个调订阅者的 `trigger()`；无 scheduler 的 effect 走 `runIfDirty()` → `isDirty()` 逐条比较 `link.version !== link.dep.version`，不等才 `run()`；有 scheduler 的（组件渲染、watch）只入队，等调度器执行到 `runIfDirty` 时再判。computed 走 `refreshComputed()`：`globalVersion` 没动直接返回；`TRACKING && !DIRTY` 直接返回；真正重算后只有在 `dep.version === 0 || hasChanged(value, _value)` 时才 `dep.version++`（`effect.ts:433-437`）——**值不变，版本不动，下游 `isDirty` 为假，整条下游被截断**。

**为什么这么设计**：纯 push 的问题是「一次写多个源，派生值被算多次」；纯 pull 的问题是「读的时候不知道哪些变了，只能全量比对」。推送阶段只做便宜的标记（置位、入链），昂贵的重算推迟到有人真正读取时，并且由版本号给出 O(1) 的「未变」证据。computed 由此变成惰性节点：没人读就不算；更进一步，**它默认不订阅上游**——`addSub` 里只有当 computed 的 `dep` 迎来第一个下游订阅者时，才给它置 `TRACKING | DIRTY` 并沿它已有的 `deps` 逐个补 `addSub`（`dep.ts:210-218`）；最后一个下游离开时 `removeSub` 反向软退订、清 `TRACKING`（`dep.ts:468-477`），让它和它的值一起可被 GC。代价是状态复杂：一条 Link 有 5 个指针 + 1 个版本号，`prepareDeps/cleanupDeps` 要维护头尾与「求值顺序」；这份复杂度换来的是一张不需要每次重建的图和一套可证明「不重算、不 glitch」的传播规则。

**代码锚点**：
- `reactivity/src/dep.ts:32-62`（`Link` 与 `version` 三段协议注释）、`:108-151`（`Dep.track`：命中旧边走快路径，重访时若不在尾部就摘出挪到 tail 以保持「依赖顺序 = 访问顺序」）、`:167-204`（`trigger`/`notify`：`subs` 从尾到头遍历，与 `batch` 头插构成两次逆序，最终按订阅顺序执行，`:176-179` 注释写明）。
- `reactivity/src/effect.ts:41-53`（`EffectFlags`）、`:261-320`（`batch`/`startBatch`/`endBatch`；`endBatch` 先清掉 batchedComputed 的 `NOTIFIED` 让脏 computed 仍可再次被通知，再逐个 `trigger()` 普通订阅者）、`:322-361`（`prepareDeps` 置 `-1` 并保存/切走 `dep.activeLink`；`cleanupDeps` 从 tail 倒扫摘除仍为 `-1` 的边并回填新的头尾）、`:370-387`（`isDirty`：纯版本比较，computed 源顺带 `refreshComputed`）、`:391-447`（`refreshComputed`：`globalVersion` 快路径、`EVALUATED` 短路、仅按值变化递增版本、异常时也 `dep.version++` 再抛）。
- `reactivity/src/computed.ts:47-154`：`ComputedRefImpl` 自己实现 `Subscriber`；`flags` 初值 `DIRTY`（`:78`）；`get value` 先 `dep.track()` 再 `refreshComputed` 再把 `link.version` 同步为 `dep.version`（`:131-145`）；`:21-24,93` 注释与 `effect: this = this` 说明 computed 已不再是 effect。

**可迁移场景**：自研响应式/增量计算/表单联动/构建缓存失效/数据库物化视图——「边对象 + 版本号 + 批标记 + 值不变即截断」是通用骨架：任何「上游变了但产物没变」就应阻断下游传播的依赖图都能直接借用；「下游存在才订阅上游、下游离开即退订」则是让惰性中间结果可回收的标准手法。

### 思想三：以组件为粒度、按 uid 拓扑序的微任务调度器

**它是什么**：组件的 render effect 被 `effect.scheduler = () => queueJob(job)` 接管（`renderer.ts:1654`），job 是 `effect.runIfDirty.bind(effect)`，`job.id = instance.uid`（`:1651-1653`）。`queueJob` 先去重（`QUEUED` 位），再按 id 升序插入 `queue`（队尾 id 更大时直接 `push`，否则二分找插入点）；`queueFlush` 保证同一时刻只有一个 `resolvedPromise.then(flushJobs)`。`flushJobs` 顺序执行主队列，`finally` 里清标志、重置状态并调用 `flushPostFlushCbs` 跑 post 队列（组件 `updated` 钩子、`updated` 指令钩子、`flush:'post'` 的 watch），若两队列又进了新任务就递归再 flush。id 的单调性就是拓扑序：父组件先创建，uid 恒小于子组件；父更新时若卸载了子组件，该子组件的 job 会被打上 `DISPOSED` 并在执行前跳过。pre 级 watcher（`flush:'pre'`）与所属组件 job 同 id，以 `findInsertionIndex` 的 `afterPre` 规则插到组件更新之前，从而「父卸载子组件时子组件的 pre watcher 也被一起跳过」。

**为什么这么设计**：把同步多次写合并到一次微任务，需要三件事同时成立：**稳定顺序**（父先子后、pre 在 render 前、post 在全部 render 后）、**去重**（同一 job 一帧只跑一次）、**可失效**（排队后被卸载/被替换的 job 不再执行）。Vue 用三个机制分别对应：id 排序 + 二分插入；`QUEUED`/`DISPOSED` 位；`runIfDirty` 在执行时二次判脏（即便排进队，若依赖的 computed 重算后值没变，`isDirty` 为假，渲染直接跳过）。递归问题用白名单而不是开关：`ALLOW_RECURSE` 位只给组件更新与 watch 回调，且执行前先清 `QUEUED` 位允许自己再次入队（`scheduler.ts:315-325`），其余 job 在运行期间保持 `QUEUED`，自触发被静默去重。

**代码锚点**：
- `runtime-core/src/scheduler.ts:5-35`：`SchedulerJobFlags`（`QUEUED=1`、`PRE=1<<1`、`ALLOW_RECURSE=1<<2`、`DISPOSED=1<<3`、`REQUEUE_ON_SUSPENSE_DISCARD=1<<4`、`FLUSH_ON_SUSPENSE_RESOLVE=1<<5`）与 `ALLOW_RECURSE` 的完整论证（#1740、#1801、#1727）。
- `:80-133`：`findInsertionIndex` 注释（为什么按 id 排序：父先子后、卸载可跳过、pre watcher 同 id 但排在前）与 `queueJob` 的尾插快路径。
- `:135-139`（`queueFlush` 单微任务）、`:141-161`（`queuePostFlushCb`：`id === -1` 的回调插到「当前正在执行的 post 回调之后」；数组用循环而非 `push(...cb)` 防止大数组撑爆调用栈 #15142）、`:207-263`（`flushPostFlushCbs`：`Set` 去重 + 按 id 排序；嵌套调用时并入 `activePostFlushCbs` 继续跑 #1947）。
- `:291-292`（`getId`：无 id 的 pre 取 `-1` 排最前、其余取 `Infinity` 排最后）、`:294-348`（`flushJobs`：`finally` 复位 + 递归续跑）、`:64,350-370`（`RECURSION_LIMIT = 100` 与 `checkRecursiveUpdates`，仅 `__DEV__` 调用）。
- `runtime-core/src/renderer.ts:1311-1345`：`updateComponent` 先问 `shouldUpdateComponent`，为假时只把 `el/placeholder` 与 `instance.vnode` 搬过去、不触发更新；为真时 `instance.next = n2; instance.update()`。
- `runtime-core/src/componentRenderUtils.ts:375-435`：`shouldUpdateComponent` 在 `optimized && patchFlag >= 0` 时只看 `dynamicProps` 里真正变了的键，并排除 `emits` 监听器（`isEmitListener`）。

**可迁移场景**：DAG 任务调度、增量索引构建、编辑器重绘队列、后端批处理。可借用的三条：(1) 若创建序天然等于依赖序，用单调 id 代替显式拓扑排序；(2) 去重用位标志而不是 Set，取消用 `DISPOSED` 位而不是从队列删除；(3) 「入队时判一次、执行时再判一次」（runIfDirty），把合并窗口内失效的任务挡在执行前。

### 思想四：把「运行时查找」前移到编译期绑定分析（`<script setup>` 与 BindingTypes）

**它是什么**：`compiler-sfc/src/compileScript.ts` 的 `compileScript` 用 Babel AST 遍历 `<script setup>` 的顶层声明，把每个绑定分类为 `BindingTypes`（`compiler-core/src/options.ts:113-152`）：`SETUP_REF`（确定是 ref）、`SETUP_MAYBE_REF`（const 但可能是 ref）、`SETUP_LET`（let，可能是 ref 也可能不是）、`SETUP_CONST`/`LITERAL_CONST`（不可能是 ref）、`SETUP_REACTIVE_CONST`（不会变但可变内容）、`PROPS`/`PROPS_ALIASED`（defineProps 解构出的本地别名）、`OPTIONS`（computed/inject 等）等，汇总为 `ctx.bindingMetadata`（`compileScript.ts:754-765`）交给模板编译器。模板编译器在 `transformExpression.ts:127-233` 的 `rewriteIdentifier` 里按类型改写表达式：inline 模式下确定是 ref → `count.value`；可能是 ref → `_unref(count)`；`SETUP_LET` 的赋值/自增 → `_isRef(x) ? x.value = y : x = y` 或 `_isRef(a) ? a.value++ : a++`；props → `genPropsAccessExp` 生成 `__props.foo`（TS 下保留类型）；非 inline 模式则退回 `$setup.foo` 走公共实例代理。

**为什么这么设计**：`ref` 是显式盒子，但作者在模板里希望写 `count` 而非 `count.value`。运行时做这层解包意味着每次读取都穿过一层 Proxy 的 get/拦截判断，且组件必须把 setup 的全部返回暴露到实例上。编译期已经能知道「这个标识符是什么种类」，就把解包动作直接编译成最便宜的代码：确定的直接 `.value`，不确定的包一个单函数调用 `unref`（一次 `isRef` 判断），完全不可能为 ref 的原样输出。这层分析的边界也被诚实标注：inline 模式下 `SETUP_LET` 无法静态判定只能生成 `isRef` 三元；解构赋值（`({x} = y)`）直接按非 ref 处理并留着 `TODO`（`transformExpression.ts:203-209`）。非 inline 模式退化为 `$setup.x`，此时由 `__isScriptSetup` 不可枚举标记告诉公共实例代理「允许访问 `$` 与 `_` 开头的属性」（`compileScript.ts:997-1003`）。

**代码锚点**：
- `compiler-core/src/options.ts:113-152`（`BindingTypes` 每个枚举值的语义注释，如 `SETUP_CONST` 写明「不需要 `unref()`」）、`:200`（`CompilerOptions.bindingMetadata`）。
- `compiler-sfc/src/compileScript.ts:166-218`（`compileScript` 入口、`scriptBindings`/`setupBindings` 两张表）、`:754-765`（合并进 `ctx.bindingMetadata`）、`:1126-1230`（`registerBinding`/`walkDeclaration`：按 `const`/`let`、初值是否为 `ref()`/`computed()` 调用等决定绑定种类）。
- `compiler-core/src/transforms/transformExpression.ts:127-233`（`rewriteIdentifier` 的 inline 与非 inline 两支）、`:134`（`hasOwn(bindingMetadata, raw)` 查表）。
- `compiler-sfc/src/compileScript.ts:100`（`inlineTemplate` 选项）、`:1012-1077`（inline 模式下把模板直接编进 setup 返回的 render 函数）。

**可迁移场景**：模板引擎、ORM 查询 DSL、IaC 配置语言、任何「糖语法 + 运行时解释」的系统：在宿主语言侧做一次静态分析把语义标注出来，代码生成时按标注选最便宜的访问路径；对静态无法确定的情况，统一收敛到一个保守包装函数（这里是 `unref`/`isRef`），而不是让所有情况都走慢路径。

### 思想五：静态的东西在编译期就「定型」——常量分级、CACHED 缓存与块追踪关闭

**它是什么**：`cacheStatic` 对每个节点计算 `getConstantType`（`NOT_CONSTANT` → `CAN_STRINGIFY` → `CAN_HOIST` → `CAN_CACHE` 四级，`cacheStatic.ts:255-`）：达到 `CAN_CACHE` 的整棵静态元素把 `patchFlag` 改成 `CACHED(-1)` 并放进 `toCache`；动态节点若 props 是常量、`dynamicProps` 数组是常量，则把 props 对象与 `dynamicProps` 用 `context.hoist` 提升为模块级 `_hoisted_n`；如果某元素的**全部**子节点都可缓存，连 children 数组（或组件 default/named slot 的返回数组）整体包成一个缓存表达式；缓存表达式在代码生成阶段被写成 `_cache[n] || (...)`，创建 VNode 期间用 `setBlockTracking(-1)` 暂停块追踪、结束后 `setBlockTracking(1)` 恢复，避免静态子树被塞进 `dynamicChildren`。而带 `CACHED` 标志的节点在运行时 diff 里整棵跳过（包括 hydration 阶段）。

**为什么这么设计**：模板里多数节点永远不变，每次 render 重建 VNode 与 props 对象是纯粹的分配浪费。缓存把「每次新建」变成「首次新建、之后复用同一对象」，diff 侧再以 `CACHED` 标志直接剪掉整棵子树。代价是缓存对象成了跨渲染、跨实例共享的可变体：一旦挂载，VNode 上会写入 `el` 等运行时句柄；数组缓存若被 `mountChildren` 克隆替换了元素，原数组里残留的引用会让旧 DOM 无法回收（`cacheStatic.ts:224-230` 的 #13221 注释）。所以缓存数组必须生成成 `[...(_cache[n] || (...))]`（每次展开成新数组），挂载时 `cloneIfMounted` 还会对已挂载或非 `CACHED` 的 VNode 克隆（`vnode.ts:846-851`），开发构建下 `cloneVNode` 对 `CACHED` 节点的数组子节点做 `deepCloneVNode`（`:712-714`）。此外根节点不参与提升：它可能被父组件的 fallthrough attrs 穿透（`:45-47`），说明优化不是全局最优，而是按安全性逐处判定。

**代码锚点**：
- `compiler-core/src/transforms/cacheStatic.ts:40-49`（入口，根不提升）、`:62-86`（常量类型 ≥ `CAN_CACHE` → `patchFlag = CACHED`）、`:88-108`（动态节点只提升 props / dynamicProps）、`:158-211`（全子节点可缓存则整体缓存 children 数组或 slot returns）、`:219-232`（`getCacheExpression` 设 `needArraySpread` 及泄漏注释）。
- `compiler-core/src/codegen.ts:1015-1044`（`genCacheExpression`：`[...(`、`_cache[n] || (`、`SET_BLOCK_TRACKING(-1)`/`(1)`、`.cacheIndex = n`）、`:567-581`（`_hoisted_n` 声明）。
- `runtime-core/src/vnode.ts:281-310`（`isBlockTreeEnabled` 计数、`setBlockTracking` 与 `hasOnce` 标记）、`:846-851`（`cloneIfMounted`）。
- `runtime-core/src/renderer.ts:903-916`、`:2595-2620`（`traverseStaticChildren` 只在开发给 HMR 用；`CACHED` 在开发下的特殊处理）。

**可迁移场景**：编译缓存、SSR 片段缓存、查询计划缓存、不可变对象复用。原则：**缓存即共享，共享必须界定所有权**——只要缓存对象会被写入运行时句柄（DOM 引用、连接、游标、锁），要么在交出前克隆、要么在读取侧强制复制容器（这里靠数组展开），并把「共享可变」的风险写进注释与防御性测试，而不是相信调用方不会改。

## 代码设计思想

### 代码思想一：用位标志枚举代替布尔字段——一个整数同时表达状态、去重与许可

**它是什么**：`EffectFlags`（`ACTIVE/RUNNING/TRACKING/NOTIFIED/DIRTY/ALLOW_RECURSE/PAUSED/EVALUATED` 共 8 位，`effect.ts:41-53`）、`SchedulerJobFlags`（6 位，`scheduler.ts:5-35`）、`PatchFlags`（11 个正位 + `CACHED=-1`/`BAIL=-2`，`patchFlags.ts:19-124`）、`ShapeFlags`（`shapeFlags.ts:1-13`）全部是 `1 << n`。判断用 `&`，置位 `|=`，清位 `&= ~`。`SchedulerJob.flags` 允许是 `undefined`，注释写明「位运算里等价于 0」（`scheduler.ts:39-43`）。

**为什么这么写**：这些状态天然可并存——一个 effect 可以同时 `PAUSED` 且 `NOTIFIED`（所以 `resume()` 里要查 `pausedQueueEffects` 决定是否补一次 `trigger()`，`effect.ts:137-145`），一个 job 可以同时 `PRE` 且 `QUEUED`。用布尔字段会撑大对象形状、产生多组分支；单个整数在位运算层面是一条指令，且对象的隐藏类稳定。`PatchFlags` 把负数留给互斥的特殊语义，并约定「位运算只对 `patchFlag > 0` 做」（`patchFlags.ts:103-109`），于是一个字段同时承载「可组合的增量」与「不可组合的整类退化」。

**代码锚点**：`reactivity/src/effect.ts:41-53,137-160`（`notify()` 用 `RUNNING && !ALLOW_RECURSE` 做自触发保护、用 `NOTIFIED` 做去重）；`scheduler.ts:5-35,291-292`；`shared/src/patchFlags.ts:103-124`；`shared/src/shapeFlags.ts:1-13`（`COMPONENT = STATEFUL_COMPONENT | FUNCTIONAL_COMPONENT` 用或运算表达「二者之一」）。

**可迁移**：状态机、任务调度、协议帧头、权限位。纪律：每个 bit 必须有一行注释回答「为什么需要它、和谁互斥」，新增 bit 之前先穷举它与既有 bit 的全部组合语义。

### 代码思想二：边即节点——一条 Link 同时挂两条链表，版本号当墓碑实现零分配依赖更新

**它是什么**：`Link{sub, dep, version, nextDep, prevDep, nextSub, prevSub, prevActiveLink}`。订阅者侧的 deps 链与源侧的 subs 链共用同一批 Link 节点。effect 每次 `run()`：`prepareDeps` 把旧边 `version` 全置 `-1`，并把每条边的 `dep.activeLink` 指向自己（先把旧值存进 `prevActiveLink` 以支持同一 dep 被嵌套访问）；执行 `fn` 时属性访问进入 `Dep.track()`——若 `activeLink` 已是当前 `activeSub` 的边且 `version === -1`，只同步版本、不分配；若该边不是尾节点，把它从链中摘出移到 tail（保持「依赖顺序 = 求值顺序」）；`run` 结束 `cleanupDeps` 从 tail 倒扫，`version` 仍为 `-1` 的边摘掉并同步摘 subs 链，顺带回填新的头尾指针。

**为什么这么写**：教科书式「每个 Dep 持一个 Set」的实现，订阅者每次求值都要清空重建自己的依赖集合，稳定依赖的 effect 重跑一次就产生 N 个条目分配与哈希表操作。Link 模型让稳定依赖的热路径变成「纯版本号写回 + 少量指针改写」，零对象创建；链表头尾可 O(1) 增删，且通过 `depsTail` 保证顺序。`prevActiveLink` 的保存/恢复是必需的：一次求值里 computed 嵌套读取同一个 dep 时，内层会覆盖 `activeLink`，退栈时必须还原，否则外层后续的复用判定会拿到别人的边。

**代码锚点**：`reactivity/src/dep.ts:32-62`（类字段与 `version` 三段协议注释）、`:108-151`（`track()` 复用旧边的快路径与 move-to-tail）、`:449-487`（`removeSub` 双向摘链、最后一个订阅者离开时 computed 的软退订）；`reactivity/src/effect.ts:322-361`（`prepareDeps`/`cleanupDeps`）、`:363-368`（`removeDeps`）、`:449-499`（`removeSub`/`removeDep`）。

**可迁移**：观察者注册表、缓存淘汰、增量依赖图、热重载模块依赖。模式本身通用：**「先全部标死、访问时复活、结束扫墓碑」**比「重建集合」少了全部分配；把关系建成有身份的边对象，边才能携带版本、顺序与生命周期。

### 代码思想三：出错也要把状态机走完——首错记录、余者照跑、finally 复原

**它是什么**：`endBatch` 在逐个调用订阅者时 try/catch，只把第一个错误存进 `error`，让其余订阅者照常跑完，最后再 `throw error`（`effect.ts:299-319`）。`flushJobs` 在 `finally` 里做四件事：把还没执行的 job 的 `QUEUED` 位逐一清掉、`flushIndex = -1` 且清空 `queue`、调用 `flushPostFlushCbs`、清 `currentFlushPromise`；若此后任一队列又有任务，直接递归 `flushJobs(seen)`（`scheduler.ts:328-347`）。用户回调统一经 `callWithErrorHandling(fn, instance, ErrorCode)` 进入，错误按 `ErrorCodes`（`SETUP_FUNCTION`、`RENDER_FUNCTION`、`COMPONENT_UPDATE`、`SCHEDULER`、`NATIVE_EVENT_HANDLER` …）路由到组件 `errorCaptured` 或 `app.config.errorHandler`（`errorHandling.ts:11-32,70-110`）。computed 求值抛错时 `refreshComputed` 在 catch 里仍执行 `dep.version++` 再重抛（`effect.ts:438-440`），保证下游读到的是「版本已变、需要重试」而不是陈旧值。

**为什么这么写**：批处理深度 `batchDepth`、`QUEUED` 位、`currentFlushPromise` 都是全局状态，只要有一个回调抛异常就让状态停在半路，之后整个应用可能永久停止更新。所以这里把「状态复位」的优先级放在「异常原样冒泡」之上：异常先捕获，状态机走完，再在安全点重抛；用户的错误统一带上来源码，交由上层策略决定是上报、降级还是卸载组件。一个容易被忽略的工程细节：开发期的递归更新检查刻意放在 `try` 之外，因为 Rollup 默认不对 `try-catch` 内的代码做 tree-shaking（`scheduler.ts:299-306` 的注释，附 esbuild #1610 链接），把 dev-only 逻辑提出来才能保证生产包把它整段摇掉。

**代码锚点**：`reactivity/src/effect.ts:283-320`（`endBatch`）、`:438-440`（`refreshComputed` catch）；`runtime-core/src/scheduler.ts:299-306,328-347`；`runtime-core/src/errorHandling.ts:11-32,70-81,83-110`（`callWithAsyncErrorHandling` 对返回 Promise 的再挂 `.catch`）。

**可迁移**：调度器、事务批处理、事件总线、状态机驱动。规则：**捕获—记录—继续—最后重抛**；凡是有计数的全局状态一律放 `finally` 归位；错误在底层只分类不改写，处置权交给上层。

### 代码思想四：快速路径必须可撤销——每处乐观优化都配一条保守退化分支

**它是什么**：block 优化假定「vnode 来自编译器、结构稳定」，但代码里到处都是假定不成立时的判定：`patch()` 若 `n2.patchFlag === BAIL` 就把 `optimized` 置假并清空 `n2.dynamicChildren`（`renderer.ts:407-410`）；`patchElement` 遇到 HMR 或「新旧 `dynamicChildren` 长度不等」就把 `patchFlag` 清 0、`optimized = false`、`dynamicChildren = null` 退回全量 diff（`:880-892`）；`patchElement` 开头还会把旧 vnode 的 `FULL_PROPS` 并入本次 `patchFlag`（`:862-865`，#1426：用户可能克隆过编译器产物）；`cloneVNode` 带 `extraProps` 时把 `patchFlag` OR 上 `FULL_PROPS`（`CACHED` 则直接替换为 `FULL_PROPS`），注释明说「克隆后不能再假设原 patchFlag 可靠」（`vnode.ts:733-742`）；`createVNode` 收到一个现成 vnode 时克隆并把 `patchFlag` 设为 `BAIL`（`:582-604`）。`shouldUpdateComponent` 只在 `optimized && patchFlag >= 0` 时用 `dynamicProps` 判定，否则走手写 render 函数的保守路径（`componentRenderUtils.ts:396-435`）。

**为什么这么写**：优化是编译器单方面给出的承诺，可用户能用手写 render 函数、`h()`、`cloneVNode`、JSX 绕过编译器，甚至把编译器产物与手写结构混在同一棵树里。运行时若无条件信任标志，结果不是慢而是错。Vue 的选择是：只做最窄假设，任何破坏假设的入口都主动打降级标记，运行时见到标记就回全量 diff——**正确性不依赖使用者守规矩，性能只依赖编译器的诚实**。这也是为什么 `BAIL` 的注释要专门列出触发者（`patchFlags.ts:116-123`：非编译器生成的插槽、手动 `cloneVNode`）。

**代码锚点**：`runtime-core/src/renderer.ts:385-423,849-892`；`runtime-core/src/vnode.ts:582-604,733-742`；`runtime-core/src/componentRenderUtils.ts:375-435`；`shared/src/patchFlags.ts:116-123`。

**可迁移**：JIT 优化、预计算计划、缓存命中、增量构建的守卫纪律：每个 fast path 都必须有「谁能让它失效」的清单、一个廉价的失效标记、以及失效后的正确慢路径；三者写进注释与测试，而不是靠口头约定。

### 代码思想五：引用计数式辅助函数收集 + 纯度注解，让生成物只带入真正用到的部分

**它是什么**：transform 期间 `context.helper(OPEN_BLOCK)` 计数 +1、`context.removeHelper(...)` 计数 −1，`transform()` 收尾把 `helpers`、`hoists`、`cached`、`imports`、`temps` 写回 `root`（`transform.ts:207-225,344-351`）。`vFor` 在把子节点从 block 改判为普通 vnode（或反向）时，显式 `removeHelper(OPEN_BLOCK)` 与块 helper、再补上 vnode helper（`vFor.ts:189-214`）。codegen 在模块前言里只导入 `root.helpers` 里的符号并起别名（`openBlock as _openBlock`，`codegen.ts:470-530`），纯调用前加 `/*@__PURE__*/`（`codegen.ts:102`）；reactivity 的 `reactive`/`ref` 工厂标 `/*@__NO_SIDE_EFFECTS__*/`（`reactive.ts:88`、`ref.ts:63`）。

**为什么这么写**：编译器生成的代码很容易带上用不到的 import——每个 `v-for` 起初都可能用 `openBlock/createElementBlock/renderList`，但稳定列表退化成普通 vnode 后 `openBlock` 就多余了；而 transform 是流式改写 AST 的，事后回头重算「用了哪些 helper」既易错又费事。引用计数把「用了才引入」变成自动的不变量，`removeHelper` 让改写路径能对称撤销。纯度注解则是给 minifier 的承诺：无副作用、结果未被使用即可删除——对运行时库来说，这意味着用户只 import `ref` 时 `reactive` 那一大块可以被摇掉。

**代码锚点**：`compiler-core/src/transform.ts:207-225,334-356`；`compiler-core/src/transforms/vFor.ts:189-214`；`compiler-core/src/codegen.ts:102,470-530`；`reactivity/src/reactive.ts:88`、`reactivity/src/ref.ts:63`；`scheduler.ts:299-306`（同一思想的另一面：为避免 try-catch 阻断摇树而重排代码）。

**可迁移**：代码生成器、AST 改写工具、schema-to-client、gRPC/OpenAPI 代码生成：输出侧只保留实际用到的依赖，靠「收集期计数、输出期结算」而不是事后扫描；给生成物与库入口打纯度标记，把死代码消除交给下游打包器。

### 代码思想六：元数据放在对象之外——WeakMap 旁路表、跳过代理的标记与类型层品牌

**它是什么**：响应式关系全部存在模块级 `targetMap: WeakMap<object, Map<key, Dep>>`，原对象不写入任何属性；`Dep` 反过来自己存 `map`（所属的 `KeyToDepMap`）与 `key`，当最后一个订阅者离开（`!--dep.sc`）时 `dep.map.delete(dep.key)` 把空壳 Dep 也回收（`dep.ts:480-486`），注释写明「概念上是 Dep 持一个订阅者集合，为省内存直接用 Map 存」（`dep.ts:234-238`）。watch 的 cleanup 用 `cleanupMap: WeakMap<ReactiveEffect, fn[]>`（`watch.ts:93`）；`pausedQueueEffects` 是 `WeakSet`（`effect.ts:85`）；`Dep` 与 `EffectScope` 带 `__v_skip` 不被再代理（`dep.ts:99`、`effectScope.ts:44`）。类型层：`Ref<T, S>` 双泛型把「读类型」与「写类型」分开（`ref.ts:29-38`），私有 `[RefSymbol]` 只出现在 d.ts 不进 IDE 补全；`ShallowReactiveBrandClass` 用 `private` 字段做品牌而非普通属性，注释说明是为了不污染 `keyof` 与索引访问（`reactive.ts:99-108`）。

**为什么这么写**：把内部指针挂到用户对象上会污染可枚举属性、被 Proxy 的 `ownKeys`/`get` 误追踪、并让对象隐藏类变形；WeakMap 的弱引用语义保证对象死亡时元数据随之释放，不会因为「依赖表强引用键」而泄漏。「源→订阅者」与「订阅者→源」双向都要能回收，所以 Dep 既要能反向删 key（map/delete），computed 也要能在最后一个下游离开时软退订（`dep.ts:468-477`）。类型品牌选 `private` 字段，是因为品牌属性若可枚举就会进入映射类型结果，破坏 `UnwrapRef`/`keyof` 推导。

**代码锚点**：`reactivity/src/dep.ts:99,234-240,262-284,480-486`；`reactivity/src/effect.ts:85`；`reactivity/src/watch.ts:93`；`reactivity/src/reactive.ts:28-37,99-108,427-432`（`markRaw` 用 `def` 写不可枚举 `SKIP`）；`reactivity/src/ref.ts:29-38`。

**可迁移**：给第三方对象加注解一律走 WeakMap 而不是扩属性；可回收的订阅关系要同时设计「源→订阅者」与「订阅者→源」两条回收路径，并给无订阅者的源节点一个显式回收条件；类型品牌优先用私有成员而不是可见属性。

## 精华提炼

1. **能在编译期确定的，不要留给运行时去问**：把「哪里会变」压成位标志与静态键名数组随产物下发，让执行方只做 `&` 判断和直接索引。
2. **优化只做最窄假设，每个绕过入口都主动打降级标记**：`BAIL`/`FULL_PROPS`/`patchFlag=0` 是承认「世界不总是编译器造的」，正确性不能依赖调用方守规矩。
3. **订阅关系用「边对象 + 版本号」建模**：写侧只标脏、入批、切版本；读侧用版本比较决定是否重算，推和拉各做便宜的那一半。
4. **输出值不变就不递增版本**：用值相等截断下游传播，是依赖图里最便宜也最有效的一条正确性优化。
5. **计算节点默认惰性、无人订阅即退订**：订阅关系随下游的存亡建立与拆除，中间结果才可被回收，不变成全局强引用的缓存。
6. **把调度顺序编码进单调 id**：创建序等于依赖序时，id 排序就是拓扑排序；去重用位标志、取消用位标志，不删队列元素。
7. **入队时判一次、执行时再判一次**：合并窗口内失效的任务（依赖重算后值没变、组件被卸载）在执行前用 `runIfDirty`/`DISPOSED` 挡掉。
8. **全局状态机必须在 `finally` 里归位**：批深度、去重位、当前 flush Promise；错误先记录、把剩余订阅者跑完、最后重抛，异常不能把计数器留在半路。
9. **热路径不分配**：可复用的链表节点 +「先全部标死、访问时复活、结束扫墓碑」的版本标记，代替每次求值重建集合；变更判定用 `Object.is`（`shared/src/general.ts:150-152` 的 `hasChanged`）以正确处理 `NaN`。
10. **缓存即共享，共享必须界定所有权**：静态节点缓存后跨渲染共享，写入运行时句柄前要么克隆（`cloneIfMounted`）、要么展开成新容器（`needArraySpread`），并把泄漏成因写进注释。
11. **生成物按引用计数只引入用到的依赖，并打纯度注解**：`/*@__PURE__*/`、`/*@__NO_SIDE_EFFECTS__*/` 是把死代码消除交给下游打包器的契约；dev-only 逻辑要放在可能被摇掉的形状里（避开 try-catch）。

## 边界与代价

- **编译器契约的适用范围有限**：block 优化只在编译器生成的树上成立。手写 render 函数、`h()`、JSX、`cloneVNode` 都会落入 `BAIL` 或非 optimized 路径，退回全量 diff；一棵混合树里只要某层被 `BAIL`，该子树的块数组就被清空。这不是缺陷而是设计边界：性能承诺以「用模板/编译器」为前提。
- **不变量多，认知成本高**：`EffectFlags` 的 8 个位在 `effect.ts`、`dep.ts`、`computed.ts` 三处读写；一条 Link 有 5 个指针加 1 个版本号，`prevActiveLink` 要在嵌套访问中保存恢复；甚至还留着为兼容生态（注释点名 Pinia 测试模块直接设内部字段）而保留的 `_dirty` 后门（`effect.ts:381-385`）。与「每个 Dep 持一个 Set」的教学式实现相比，这套实现行数更多、正确性更依赖注释与测试对不变量的覆盖。
- **递归保护只在开发构建**：`checkRecursiveUpdates` 只在 `__DEV__` 调用（`scheduler.ts:304-306,312,251,187`），生产构建没有 100 次上限；由同步递归更新（如 `flush:'sync'` 的 watch 改自己的依赖）造成的死循环在线上会表现为栈溢出或页面卡死，而不是一条可读的警告。
- **调度器是模块级单例**：`queue`、`flushIndex`、`pendingPostFlushCbs`、`currentFlushPromise`、`batchDepth`、`activeSub` 都是模块级变量，同一 JS realm 内所有应用共享一个批处理与一个微任务；`flushOnAppMount(fn, minUid)` 用 `minUid`/`skip` 过滤「这次挂载只 flush 自己创建的任务」（`scheduler.ts:267-289`），恰恰说明在多根并发挂载场景下全局队列需要额外的过滤器才能保持隔离。
- **「异步批量」的心智模型代价**：DOM 不是同步更新的，`nextTick` 依赖 `currentFlushPromise`；同一 tick 内多次改状态只渲染一次，代价是作者必须理解「改完状态立刻读 DOM 是旧值」。一旦引入可中断渲染（Suspense 的异步分支被丢弃/恢复），队列还得为 post 回调加 `REQUEUE_ON_SUSPENSE_DISCARD`、`FLUSH_ON_SUSPENSE_RESOLVE` 两个位（`scheduler.ts:25-35`），状态显著复杂化。
- **编译期绑定分析有静态上限**：`<script setup>` 的绑定必须顶层可判定；inline 模式下「可能是 ref」只能运行时 `_unref`、「let 绑定赋值」展开成 `_isRef` 三元、解构赋值直接按非 ref 处理并留着 TODO（`transformExpression.ts:159-209`），说明不确定的绑定只是把成本推回运行时而非消除；非 inline 模式退回 `$setup.foo` 走代理。依赖 `with`/`eval` 这类动态作用域的模板不可能享受这层优化。
- **静态缓存带来共享可变性的防御成本**：`CACHED` 节点与缓存数组跨实例共享，需要 `cloneIfMounted`、`needArraySpread`、开发下 `deepCloneVNode`、`hasOnce` 标记等多重防御；#13221 的 DOM 引用泄漏（`cacheStatic.ts:224-230`）就是这类代价的真实案例。且根节点因可能被 fallthrough attrs 穿透而不参与提升（`:45-47`），说明优化是按安全性逐处让路，不是全局最优。
- **本文范围**：只覆盖 reactivity、runtime-core 的渲染/调度主链路、compiler-core 与 compiler-sfc 的绑定分析；未展开 hydration（`runtime-core/src/hydration.ts` 1144 行）、`compiler-ssr`/`server-renderer`、KeepAlive/Suspense/Transition 内部状态机，也未引用任何性能基准数字（未现场实测）。行号基于 `main @ 79fb253e`（`package.json` 3.5.48），后续提交会使行号漂移，检索以函数名/类名为准。

## 关联阅读

- [React：Fiber 链表可中断渲染](../2026-12-14-react/README.md) —— 同样面对「声明式 UI + 高效更新」，两者的根本分岔在**树的生命周期**：React 维护一棵持久 Fiber 树，更新是把新元素与旧 Fiber 双缓冲复用、按 Lane 位掩码优先级做可中断的时间切片；Vue 的 VNode 树是每次渲染重建的一次性快照，靠编译期契约把 diff 缩到动态节点，`patch` 本身是同步不可中断的。React 的 `position` 基于虚拟 DOM，Vue 的 `class/style` 直接用 `hostPatchProp` 改真实节点。它们都用位掩码（Lane vs PatchFlags/EffectFlags），但 React 的位表达的是**优先级**，Vue 的位表达的是**变化位置**。
- [Flutter：Widget/Element/RenderObject 三树](../2026-12-21-flutter/README.md) —— Flutter 把配置（Widget，不可变、频繁重建）、身份（Element，持久）、几何（RenderObject，约束布局）分三层，重建的是配置而 Element 持久 diff；Vue 只有「一次性 VNode + 真实 DOM」两层，更轻，但静态部分必须靠 `_cache` 显式复用才能避免重建。Flutter 的 `Widget.canUpdate`（runtimeType + key）与 Vue 的 `isSameVNodeType`（type + key）判据同构，是「最小身份判据」在两条技术路线上的不约而同；差异在于 Flutter 的布局下推约束/上收尺寸是 Vue 完全不做的一层。
- [Ruff：单遍求值序语义分析与修复收敛](../2026-12-28-ruff/README.md) —— 同属「静态分析 → 代码生成」家族：Ruff 用单遍 AST 重建 Python 求值序来解释动态作用域，Vue 的 `compileScript` 用 Babel AST 为 `<script setup>` 打绑定类型；两者都把「运行时才知道的成本」前移成编译期数据（Ruff 的规则通道位集 + 编译期 const 索引 vs Vue 的 `BindingTypes` + `PatchFlags`），且都保留了「不确定时的保守通道」（Ruff 的 deferred 分析、Vue 的 `_unref` 包装）。
- [Flink：带内 barrier 对齐与 Mailbox 单线程事件队列](../2026-12-24-flink/README.md) —— Flink 的 checkpoint barrier 随数据流内联传播，Vue 的 `NOTIFIED`/`DIRTY` 位随订阅者图传播，都是「把控制标记搭在数据路径上」；Flink 的 `MailboxProcessor`（单线程事件循环 + 紧急邮件插队 + 默认邮件 FIFO 因果序）与 Vue 的 `scheduler`（按 id 插入 + pre/post 两段 + 取消位）是单线程任务队列的两种形态：Flink 要保证「同一输入通道的因果序」，Vue 要保证「父先子后、卸载可跳过」。
- [Tokio：工作窃取调度与协作式预算](../2026-12-12-tokio/README.md) —— 都面对「任务触发任务」的自激环：Tokio 用协作式预算让超时的 task 主动归还执行权并重新入队，Vue 用 `ALLOW_RECURSE` 白名单 + `QUEUED` 位静默去重 + 微任务重入递归 flush；Tokio 的多线程 steal 在 Vue 里不存在对应物（调度器完全是单线程的），但两者都选择了「去重位而非删除队列元素」的取消/合并策略（Tokio 的 LIFO 槽与 Vue 的 `DISPOSED`）。
- [CPython：内联缓存、特化与退避计数器](../2026-12-25-cpython/README.md) —— CPython 是「运行时观测到类型后再特化、用 16 位退避计数器决定何时退回通用路径」；Vue 是「编译期已知就固化、编译期不确定就包一个 `unref` 慢路径」。对照点在于两者都把「不确定」当作一等状态并有显式的降级通道（`LOAD_GLOBAL` 的 `_SPECIALIZE` 失败退回通用指令 vs `SETUP_MAYBE_REF` 的 `_unref`）。
- [Ruby on Rails：Executor 请求边界与初始化装配](../2026-12-27-rails/README.md) —— Rails 的 `ActiveSupport::Executor` 用 `run!/complete!` 在请求边界包住一次执行并批量清理副作用，Vue 的 `EffectScope` 在组件/setup 边界收集 effect 并在卸载时 `stop()` 批量拆除（`effectScope.ts:47-62` 的父作用域登记、`:125-160` 的 `on/off` 计数与 active 链恢复）；一个管请求级资源，一个管组件级依赖作用域。
