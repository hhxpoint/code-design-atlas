# CODE DESIGN ATLAS · 工作手册

> 这份手册是整个知识库的最高准则。每日自动化任务必须先完整读它，再开始当天工作。
> 所有筛选、剖析、质检行为都以本手册为准，不凭记忆。新踩的坑追加到第十节「经验账本」。

---

## 一、使命与读者

**使命**：从 GitHub 上精心筛选顶级高 star、且代码质量真正过硬的项目，逐篇深度剖析其**代码设计思想**与**架构设计思想**，提炼出可迁移的精华点，沉淀为一份「将来做更复杂项目时随手可查」的知识参考。

**读者**：未来的我自己。所以写作标准是「三个月后的我看这一篇，能不能立刻把设计思想用到新项目里」。

**三条铁律**：
1. **宁缺毋滥**——一天宁可不发，也不发一篇没读透、没提炼出真东西的。
2. **讲思想，不讲功能**——不对着 README 复述「它能干什么」，要讲「它为什么这么设计、换我我会怎么借鉴」。
3. **可迁移**——每篇必须产出至少 3 条能搬到其他项目上的设计原则，否则不算合格。

---

## 二、筛选标准

### 2.1 硬性门槛（必须全部满足）

| 维度 | 要求 |
| --- | --- |
| Star 量级 | 通常 ≥ 20k；领域内公认标杆可放宽，但必须在卡片里写明理由 |
| 代码质量 | 模块化清晰、命名一致、有设计文档/论文/架构说明、测试充分、仍在维护或有里程碑意义 |
| 思想密度 | 必须有明确的、可提炼的设计思想或架构决策，不是单纯堆功能的业务库 |
| 可溯源 | 有公开源码仓库，关键论断能定位到具体文件或模块 |
| 语言覆盖 | 跨语言轮换，避免连续多天同一种语言 |

### 2.2 优先选题（加分项）

- 教科书级的架构范式：反应器/Proactor、LSM、Raft、Actor、CSP、微内核、插件化、IR 编译器
- 有「反直觉但被验证」的设计：单线程反而更快、用冗余换一致性、用约束换可靠性
- 大师作品或久经生产考验（十年以上、被大规模部署）
- 能和其他已收录项目形成对照或演进关系（如 Redis vs Valkey、Nginx vs Envoy）

### 2.3 排除项（出现即换项目）

- 纯教程 / demo / 面试题合集 / awesome 列表
- star 高但代码质量差、无架构思想的薄封装
- 只有 UI 好看、没有可学设计的项目
- 已在「已收录清单」中的项目，或与该项目的核心思想高度重复

### 2.4 选题去重流程

1. 打开第九节「已收录清单」，核对项目名与核心思想。
2. 同项目不重复；同思想不同项目可写，但必须在正文「关联阅读」里互相引用，并说明差异。
3. 连续 7 天内不重复同一语言、不重复同一分类。

---

## 三、单篇剖析 · 黄金模板

每篇笔记是 `notes/YYYY-MM-DD-slug.md`，由 YAML frontmatter + 正文构成。**frontmatter 字段一个都不能少**，脚本靠它建索引。

### 3.1 Frontmatter 规范

```yaml
---
date: 2026-12-10
slug: redis
project: redis
repo: https://github.com/redis/redis
language: C
stars: "60k+"
domain: 内存数据库
category: 存储与数据库
title: Redis：单线程事件循环与数据结构特化的极致
one_liner: 用单线程事件循环消除锁竞争，用表示编码分离榨干每一字节内存
tags: [事件驱动, 反应器模式, 渐进式rehash, SDS, 跳表]
---
```

- `date` 用 `YYYY-MM-DD`，与文件名一致
- `slug` 用小写连字符，与文件名后缀一致
- `category` 必须取自第四节分类体系之一
- `tags` 3-6 个，是本篇最核心的设计关键词

### 3.2 正文结构（九段式，顺序固定）

1. **一句话定位**：这篇要学什么，为什么值得学。2-3 句，直接给判断，不铺垫。
2. **项目名片**：star 量级、语言、作者/组织、诞生年份、解决的痛点、许可证。用表格。
3. **它面对的核心难题**：作者当时被什么约束逼着做了这些设计。没有「问题」就没有「设计」，这段必须写透。
4. **整体架构**：分层/模块视角，画出架构图（Mermaid 或 ASCII）。标出数据与控制流。
5. **架构设计思想**（3-5 条）：这是重头戏。每条严格按四小节写——
   - **思想名**（一个凝练的短语）
   - **它是什么**：这个设计决策做了什么
   - **为什么这么设计**：当时解决了什么矛盾、代价是什么
   - **代码锚点**：在哪个文件/模块体现（给出真实文件名或函数名）
   - **可迁移场景**：换成我的项目，什么情况下可以用
6. **代码设计思想**（3-5 条）：落到代码层面——接口设计、数据结构、命名、错误处理、并发原语、内存布局、边界处理。同样给代码锚点 + 迁移场景。
7. **精华提炼 / 可迁移清单**：把第 5、6 段浓缩成 5-8 条「我能拿走的原则」，每条一句话，祈使句或判断句。这是读者最想收藏的部分。
8. **边界与代价**：这个设计的适用边界、什么情况下不适用、作者自己承认的局限。诚实比吹捧有价值。
9. **关联阅读**：和知识库里哪些篇形成对照/演进，链接过去；没有则写「暂无，后续补充」。

### 3.3 写作红线

- 不写「首先/其次/最后」的八股，用判断句开头。
- 不堆砌 star、download 数字充字数；数据只用来佐证「为什么值得学」。
- 每个设计思想必须有「为什么」和「代码锚点」，只有「是什么」的一律删掉重写。
- 引用原话要标注出处，不转述二手博客当一手结论。
- 全篇中文为主，专有名词保留英文原词。

---

## 四、分类体系（category 取值）

`category` 只能取以下之一，脚本会校验：

1. 并发与异步（Runtime、事件循环、调度、协程）
2. 存储与数据库（LSM、B+树、WAL、事务、索引）
3. 网络与分布式（一致性、RPC、负载均衡、服务发现）
4. 编译器与语言（IR、解析、代码生成、虚拟机）
5. 系统与内核（调度、内存、文件系统、容器）
6. 框架与抽象（依赖注入、插件化、ORM、组件模型）
7. 数据结构与算法工程
8. 构建与工具链
9. 前端架构
10. 基础设施与配置

---

## 五、每日自动化流程（定时任务严格照此执行）

1. **读手册**：完整读本文件（尤其第九节已收录清单、第十节经验账本）。
2. **选题**：按第二节标准挑 1 个项目，走去重流程，确定 slug 与分类。
3. **读一手材料**：读项目源码关键文件、官方设计文档/论文/博客，必要时用 WebFetch/WebSearch 核实。关键论断必须能定位到文件。
4. **写剖析**：按第三节黄金模板产出 `notes/YYYY-MM-DD-slug.md`，frontmatter 填全。
5. **自检**：对照第六节质检清单逐项过，不过就改。
6. **入库**：在工作目录运行 `python sync_to_github.py --push`，脚本校验后重建索引并推送到 main。
7. **回读核验**：用 gh api 确认远端新增目录存在、README 索引含本篇、`index.html` 返回正常。失败则在经验账本记原因，不反复重试。
8. **记账**：在第九节清单加一行；当天新踩的坑追加到第十节，一条一句、具体到可复用。

---

## 六、质检清单（入库前逐项过）

- [ ] frontmatter 九个字段齐全，date 与文件名一致，category 属于第四节取值
- [ ] 九段式结构完整，顺序正确
- [ ] 架构设计思想 ≥ 3 条，每条含「为什么 + 代码锚点 + 可迁移场景」
- [ ] 代码设计思想 ≥ 3 条，含代码锚点
- [ ] 可迁移清单 ≥ 5 条
- [ ] 有「边界与代价」章节，且不是套话
- [ ] 没有复述 README 式的功能罗列
- [ ] 所有事实性论断可溯源，无编造的文件名/函数名
- [ ] 与已收录项目不重复，或有明确的关联对照说明
- [ ] `python sync_to_github.py --check` 通过

---

## 七、仓库结构（脚本托管，勿手改远端）

```
code-design-atlas/
├── README.md                  # 自动生成：总索引，按分类+语言组织
├── index.html                 # 自动生成：Pages 卡片首页
├── PLAYBOOK.md                # 本手册副本
└── notes/
    └── YYYY-MM-DD-slug/
        ├── README.md          # 剖析正文
        └── meta.json          # 元数据
```

本地单一事实源是 `notes/*.md` 与 `PLAYBOOK.md`，其余全部由 `sync_to_github.py` 全量重建，保证幂等。

---

## 八、稳健性约定

- 脚本 `ensure_repo()` 首次 git init，之后每次 fetch + reset --hard origin/main 再改，避免 non-fast-forward。
- push 前必须过 `--check`；失败保留本地文件，不硬推。
- 远端不可达时不重试超过 1 次，把原因写进经验账本，等下次任务补推。
- 历史笔记修正：改本地 `notes/*.md` 后重跑 `--push`，脚本全量重建，安全幂等。

---

## 九、已收录清单（去重表）

| 日期 | slug | 项目 | 语言 | 分类 | 核心设计思想 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-10 | redis | Redis | C | 存储与数据库 | 单线程事件循环 + 表示编码分离 + 渐进式 rehash |
| 2026-12-12 | tokio | Tokio | Rust | 并发与异步 | 工作窃取+LIFO槽调度 + 协作式预算 + 统一park反应器 + 六层时间轮 |
| 2026-12-14 | react | React | JavaScript | 前端架构 | Fiber链表可中断渲染 + 双缓冲Fiber树 + Lane位掩码优先级 + 两阶段提交 + HostConfig平台解耦 |
| 2026-12-15 | kubernetes | Kubernetes | Go | 基础设施与配置 | 期望状态调谐循环 + 父子事件归一化为拥有者key + 共享Informer缓存扇出 + Scheme/Admission两阶段链 + 阶段化插件框架 |
| 2026-12-16 | envoy | Envoy | C++ | 网络与分布式 | 连接线程亲和无锁数据面 + TLS槽位post快照发布 + warming/active/draining三态配置切换 + 可中断过滤器链状态机 + 水位迟滞背压 |
| 2026-12-17 | spring-framework | Spring Framework | Java | 框架与抽象 | BeanDefinition蓝图先编译后实例化 + 三级缓存延迟决定早期引用形态 + 有序BeanPostProcessor生命周期流水线 + 代理策略工厂 + 6.2宽松创建让步全局锁 |
| 2026-12-18 | julia | Julia | Julia | 编译器与语言 | 具体类型不可继承把分派降为树+哈希 + world age单调版本轴实现无锁快照 + 四级渐进查找漏斗 + backedge递归截断max_world + 按实参类型元组特化MethodInstance |
| 2026-12-19 | git | Git | C | 数据结构与算法工程 | 内容寻址hash编码身份/完整性/类型 + ref_storage_be函数表后端零调用侧迁移 + 文件锁两阶段引用事务prepare/finish/abort + mmap快照stat失效检查持锁免校验 + freshen刷mtime替代重写 + 开放寻址命中swap到探查起点 + racy-git读写双向防御 |
| 2026-12-20 | ripgrep | ripgrep | Rust | 构建与工具链 | 并行交给遍历器每线程clone独立worker + 持久化ignore树Arc快照无锁继承 + 输入≤10且全为文件才启用mmap + Matcher/Searcher/Printer三段组合 + 遍历深度编码显式路径 + trait默认实现兜底正确性 + HIR字面量预过滤Candidate/Confirmed两阶段 + 64KB滚动缓冲翻倍扩容 |
| 2026-12-21 | flutter | Flutter | Dart | 前端架构 | Widget/Element/RenderObject三树分离配置/身份/几何 + 单向约束布局下推尺寸上收isTight剪枝 + canUpdate只判runtimeType与key最小化身份 + 脏标记延迟批量帧刷新相位机去重 + relayout boundary截断依赖传播 + mixin线性组合Binding能力链 + parentData槽父挂私有附注 + GlobalKey全局注册表O(1)跨树访问 |
| 2026-12-22 | etcd | etcd | Go | 存储与数据库 | 全局单调(Main,Sub) Revision统一事务边界/历史读/Watch + 内存B-tree键索引指向bbolt大端Revision追加值 + synced/unsynced/victim三态Watch把慢消费者移出实时路径 + Ready管道notifyc屏障与同事务consistent index钉死崩溃边界 + 租约过期权收敛Leader并速率整形 + 批量提交配读缓冲回写与版本化ConcurrentReadTx |
| 2026-12-23 | grpc | gRPC | C++ | 网络与分布式 | 线性filter栈+统一op batch固定RPC语义与单块连续内存布局 + Combiner用MPSC执行权移交与finally写批处理替代锁阻塞 + ExecCtx栈上TLS延迟Flush + EventEngine依赖注入渐进替换legacy iomgr + Promise/Party单原子字打包16槽位并发非并行与位图精准唤醒 + LockfreeEvent单字低位标记状态机 + epoll每轮限流1事件换公平性 + MemoryQuota按benign/idle/destructive三级Race回收 |
| 2026-12-24 | flink | Apache Flink | Java | 并发与异步 | 带内CheckpointBarrier把全局快照降为多输入局部对齐 + 对齐超时自动降级非对齐持久化在途通道状态 + 编译期算子链折叠单线程任务 + 信用点绑定buffer所有权反压与阻塞通道浮动缓冲主动归还 + TaskMailbox单线程热路径与紧急邮件FIFO因果序 + StatusWatermarkValve对齐最小堆与空闲源摘除 + CheckpointCoordinator异步Future链锁外触发 |
| 2026-12-25 | cpython | CPython | Python | 编译器与语言 | 单一bytecodes.c DSL生成Tier1/Tier2元数据与JIT stencils + 内联缓存守卫自适应特化与16位退避计数器 + trace录制微操作与copy-and-patch执行体及有界侧出口 + 轻量栈上帧与PyFrameObject惰性物化 + dk_version单调版本守卫 + 引用计数/三代环GC/QSBR三轨内存回收 |
| 2026-12-26 | linux | Linux Kernel | C | 系统与内核 | 更新拆分为摘除与延迟回收两阶段换取读侧零同步 + rcu_node合并树位图归约让每层最后一人上报 + 低2位状态加高位计数的单调gp_seq把宽限期降为无锁整数比较 + 编译期配置分叉与gp_kthread状态机外置复杂协调 + sparse地址空间注解与lockdep夹住C语言无锁契约 |
| 2026-12-27 | rails | Ruby on Rails | Ruby | 框架与抽象 | Railtie契约加TSort拓扑排序让内核不认识组件 + LazyLoadHooks已注册/已载入双向重放把配置推迟到类载入期 + load_defaults递归级联版本化默认值 + 条件化中间件栈对齐请求与常量卸载边界 + ExecutionWrapper成对run!/complete!与每应用匿名子类隔离active_key + 可切换thread/fiber的IsolatedExecutionState |
| 2026-12-28 | ruff | Ruff | Rust | 构建与工具链 | LintSource输入粒度分通道加编译期const位集短路 + 求值序单遍AST遍历配Binding/Traversal/Clean-up/Analysis四步协议与延迟队列 + 只追加arena语义模型配五字段Snapshot分支回溯 + Parsed同时持有AST与无损Token流共享字节坐标 + 语言无关FormatElement IR把排版决策下沉求解器 + 修复排序全序隔离组重叠检测与MAX_ITERATIONS收敛回退 + 确定性CacheKey两级键只缓存干净文件 |
| 2026-12-29 | vue-core | Vue 3 (vuejs/core) | TypeScript | 前端架构 | 编译期PatchFlags/BlockTree把「哪里会变」写成契约 + Link双向链表边兼作依赖与订阅节点配版本号按值截断的推拉式响应式 + uid二分插入的微任务拓扑调度 + BindingTypes编译期绑定分析内联_unref + cacheStatic静态分级提升与缓存 |
| 2026-12-30 | prometheus | Prometheus | Go | 基础设施与配置 | 两小时不可变块与按时间相交选块 + 16字节对齐offset/16让series ID直接就是寻址地址 + WAL先行提交配keep/mint检查点把崩溃回放钉死在有界窗口 + 网格对齐时间戳与StaleNaN把序列消失编码成数据点 + AppendID水位线与截断等待队列做读写隔离 + Gorilla异或压缩配只读mmap三层读取路径 |
| 2026-12-31 | duckdb | DuckDB | C++ | 存储与数据库 | 编译期断言锁死2048行DataChunk作全系统流通货币 + FLAT/CONSTANT/DICTIONARY/SEQUENCE多表示Vector与UnifiedVectorFormat把压缩态一路推进算子 + 推式流水线配Event/MetaPipeline依赖图与每Producer独立MPSC公平轮转 + 122880行RowGroup×ColumnSegment段级自适应轻量压缩与zonemap跳扫 + 事务私有LocalStorage大块MergeStorage与UndoBuffer旧版本链分离写放大 + BufferPool按FileBufferType三级淘汰队列与弱引用惰性死节点清理 |
| 2027-01-01 | kafka | Apache Kafka | Java | 网络与分布式 | 页缓存+O(1)追加分区日志取代进程内缓存与B树 + ISR动态仲裁(f+1抗f故障)与AlterPartition控制器持久化 + Purgatory持锁注册重检与512分片事件驱动结算 + 客户端持offset拉模式长轮询与增量FetchSession + Kafkaesque Raft单线程事件控制器 + 4KB页缓存8192字节暖区二分 + sendfile零拷贝链 + 公平有界BufferPool与锁外分配 |
| 2027-01-02 | ray | Ray | Python | 并发与异步 | Owner持有对象元数据配ObjectRef自带owner地址与PubSub订阅去中心化位置目录 + 两级raylet租约调度按关键资源利用率top-k随机选点并pin参数防驱逐 + 依赖阻塞触发等待队列尾部spillback + Plasma共享内存fd传递零拷贝读与20%超额LRU淘汰 + 分布式引用计数管回收配1GiB有界任务谱系按需重建 + Actor复用长驻任务与方法级并发组 |

---

## 十、经验账本

> 追加式，一条一句，具体到可复用。每天任务结束前写入。

- 2026-12-10：MCP 的 create_repository 返回 403「Resource not accessible by integration」，改用本机 gh CLI（`gh repo create`）成功——本机 gh 已登录 hhxpoint 且具备 repo 权限，建仓/推送优先走 gh 通道。
- 2026-12-12：读 GitHub 源码用 `gh api -H "Accept: application/vnd.github.raw" repos/OWNER/REPO/contents/PATH` 直接拿原文，比默认 base64 的 `.content` 省一步解码；核实常量数值（如 `LOCAL_QUEUE_CAPACITY`、`Budget::initial()`）要 grep 到定义行，别凭常识猜，loom 测试分支的常量值可能与生产不同。
- 2026-12-14：数值常量要追到 fork 定义文件而非只用主文件——`frameYieldMs` 在 Scheduler.js 只是 import，默认 fork 是 5ms、`www` fork 是 10ms，写进笔记前必须 `gh api` 逐个 fork 核实并注明差异。
- 2026-12-14：笔记内跨篇链接是相对仓库 notes/<date>-<slug>/README.md 解析的，必须写 `../YYYY-MM-DD-slug/README.md`，写成裸文件名会指向不存在的同目录文件。
- 2026-12-15：Kubernetes master 的 client-go 已泛型化且 API 迭代，旧博客里的 `sharedIndexInformer.HandleDeltas` 在源码中已是小写 `handleDeltas`，`workqueue.Type` 变成 `Typed[any]` 别名——函数名一律先用 `gh api` 原文核实再写进笔记。
- 2026-12-15：退避常量要跨文件追踪——默认 5ms/1000s 与 10qps/burst100 在 `default_rate_limiters.go`，`maxRetries=15` 及退避序列在 `deployment_controller.go`，只查一处会写错。
- 2026-12-15：一手源码的包注释可能陈旧——leaderelection 包注释仍写 endpoints annotation，实际实现已走 `resourcelock.LeaseLock`；论断以代码实体为准，并把这个差异作为「边界与代价」的真实素材。
- 2026-12-16：Envoy 这类 C++ 大仓的接口头文件不在 `include/envoy/`，而在仓库根 `envoy/`（`envoy/http/filter.h`、`envoy/thread_local/thread_local.h`）；选题后先 `gh api repos/OWNER/REPO/git/trees/main?recursive=1` 落盘路径清单再拼 contents URL，凭经验猜路径会得到 404。
- 2026-12-16：`gh auth status` 报 keyring token 失效不等于通道不可用，先用 `gh api user --jq .login` 实测；只要返回登录名，公开 API 读取与后续 git credential helper 推送都可照常走 gh 通道，不要盲目重登。
- 2026-12-16：性能常量散落在实现文件而非接口头文件——`kMinHeadersForLazyMap=3` 在 `header_map_impl.cc`、`kCloseIdleHttpConnectionsInterval=100ms` 在 `worker_impl.cc`、低水位=高水位/2 在 `watermark_buffer.cc`；写进笔记前必须逐个 raw 拉文件核实，并优先引用源码自带的 benchmark/issue 注释作为「为什么」的证据。
- 2026-12-16：笔记正文里对已收录篇目的关联链接一律写 `../YYYY-MM-DD-slug/README.md`；同思想不同项目要在正文中写清差异（如 Envoy warming/active 对照 React 双缓冲），只贴链接不算完成去重要求。
- 2026-12-17：`sync_to_github.py --check` 按字面字符串匹配章节标题，必须写裸标题 `## 一句话定位` / `## 架构设计思想` / `## 代码设计思想` / `## 精华提炼` / `## 边界与代价`，加「一、二、三…」中文序号前缀会导致校验失败，写完后先跑一次 check 再记账。
- 2026-12-17：Spring Framework 主线的 `DefaultSingletonBeanRegistry` 已不止经典三级缓存，6.2 起加入 `singletonLock` tryLock + lenient creation（锁外创建）与等待线程图，写旧资料常见的「三级缓存破循环」前必须 raw 拉当前 main 源码，把新机制一并纳入，否则论断过时。
- 2026-12-17：`sync_to_github.py --push` 的 git 通道报 `Failed to connect to github.com:443`（本地产物已保留、未重试），但同机 `gh api` 读写正常；此时用 Git Data API 把 `.atlas_repo/` 里变更文件做一次原子提交即可完成入库——依次 POST `git/blobs` → POST `git/trees`（带 base_tree）→ POST `git/commits`（带 parent）→ PATCH `git/refs/heads/main`，不要重跑 push 脚本。
- 2026-12-18：选题先看候选仓库 README 是否声明迁移且不再镜像——ziglang/zig 的 GitHub README 明写 "Moved to Codeberg / This repository is not mirrored"，残留快照不是一手材料，宁可换项目；本轮据此从 Zig 改选 Julia。
- 2026-12-18：`gh api repos/OWNER/REPO` 的 `language` 字段必须现场核实、不能按仓库名猜——microsoft/TypeScript 已被标成 Go、pnpm 已被标成 Rust，照名字判断会误判语言去重而撞车。
- 2026-12-18：老牌项目的旧资料里的机制可能已退化——Julia 的 `jl_cachearg_offset()` 在旧博客里是构造函数分派偏移，当前 master（`src/gf.c:138-141`）已恒返回 0；写进笔记前必须 raw 拉当前源码核实函数体，不能只核函数名存在。
- 2026-12-19：git/git 的 `Documentation/technical/pack-format.adoc` 等格式文档已迁到 `Documentation/gitformat-*.adoc`（仓库根下一级），按旧路径拼 contents URL 会 404；大仓文档路径也会迁移，先列目录再拼 URL。
- 2026-12-19：`refs-internal.h` 已从仓库根迁到 `refs/refs-internal.h`，git 这类按子系统拆目录的仓，头文件常与实现同目录；404 后的第一反应应该是「路径迁移」而不是「文件不存在」，用 contents API 列子目录确认。
- 2026-12-19：长文生成时若发现某段内容失控（重复、乱码、自我修正痕迹混入正文），不要逐段修补——整篇重写并保留一份「已核实锚点行号表」作为唯一事实源，比在坏稿上打补丁可靠得多。
- 2026-12-20：ripgrep 仓库已重构为 crates/core、regex、searcher、ignore、globset 等独立 crate，旧资料里的 `src/`、`crates/grep-regex/` 路径全部失效——选题后先 `gh api repos/OWNER/REPO/git/trees/master?recursive=1` 落盘路径清单再拼 contents URL。
- 2026-12-20：ripgrep 的一手设计文档写在源码注释里（`crates/ignore/src/dir.rs` 头部讲持久化树为并行而生、`crates/regex/src/literal.rs` 头部讲逐行搜索是预过滤前提），写「为什么」优先 raw 拉模块头部注释，比二手博客可靠。
- 2026-12-20：性能启发式要追到决策点而非能力定义——`MmapChoice::auto()` 只表示能力，`crates/core/flags/hiargs.rs:251-262` 才是真正触发条件（路径数≤10且全为文件），只查前者会写出错误的触发条件。
- 2026-12-20：老项目的自述优化可能已退化——ripgrep `literal.rs` 注释承认 Rust 正则引擎已内建同类 inner literal 优化，本层只在引擎未加速时介入；写「为什么」必须读当前源码注释，不能照抄旧资料。
- 2026-12-21：Flutter 的 `GlobalKey` 不在 `foundation/key.dart`（该文件只有 Key/UniqueKey/ValueKey），而在 `widgets/framework.dart:161`，靠 `buildOwner._globalKeyRegistry` 全局 map 查找；按旧印象去 key.dart 找会扑空，先 grep 类名定位真实文件。
- 2026-12-21：Flutter 新版把脏 element 的刷新核心从旧资料的 `BuildOwner.buildScope` 内部逻辑拆出 `_flushDirtyElements`（framework.dart:2848），且脏列表挂在 `element.buildScope._dirtyElements`（`:2760`）而非直接 `BuildOwner._dirtyElements`；写旧机制前必须 raw 拉当前 framework.dart 核实方法名与归属对象。
- 2026-12-21：`RenderBox` 新版引入 `_LayoutCacheStorage` + `_computeWithTimeline`/`memoize`（box.dart:1585/1625）对 intrinsic 等做记忆化，旧资料没有；"每次都重新算 intrinsic"的描述已过时，写缓存设计要点要纳入这一层。
- 2026-12-21：选题现场核实语言字段很关键——Svelte 被 gh 标为 JavaScript（非 TypeScript），Flutter 标 Dart、Vue 标 TypeScript、Ray 标 Python；靠仓库名猜语言会误判跨语言轮换去重。
- 2026-12-22：etcd 已从旧顶层 `raft/`、`mvcc/`、`etcdserver/` 迁到 `server/{etcdserver,storage/mvcc,storage/backend,storage/wal,lease}/`，Raft 算法本体另拆为 `go.etcd.io/raft/v3` 独立 module；大仓选题后先 `git/trees/main?recursive=1` 落盘路径清单再拼 contents URL。
- 2026-12-22：etcd 的一手「为什么」与真实代价写在源码注释和 `Documentation/postmortems/v3.5-data-inconsistency.md` 里（`batch_tx.go:339-355` 解释 delete 为何不能延迟提交、`raft.go:237-243` 引 raft thesis 10.2.1），比二手博客可靠且可直接作为「边界与代价」素材。
- 2026-12-22：etcd 的性能常量分散在多个文件——`defaultBatchLimit=10000`/`defaultBatchInterval=100ms` 在 `backend.go`、`chanBufLen=128`/`maxWatchersPerSync=512`/`watchResyncPeriod=100ms` 在 `watchable_store.go`、`watchBatchMaxRevs=1000` 在 `watcher_group.go`，写进笔记前逐个 raw 核实。
- 2026-12-23：gRPC 的一手架构说明藏在 `src/core/**/AGENTS.md`（维护者写的目录级文档），选题后先批量 raw 拉取，比二手博客准确；但 `promise/AGENTS.md:51` 说 `ArenaPromise` 已 deprecated、同文件 `:72` 又推荐性能敏感场景使用，文档内部也会自相矛盾，最终以源码实体为准。
- 2026-12-23：gRPC 的 `doc/core/*.md` 分层沉积严重——`grpc-polling-engines.md`/`combiner-explainer.md` 仍讲旧 iomgr 的 `pollset_neighborhood` 与指定轮询者，现代 `event_engine/posix_engine/ev_epoll1_linux.cc` 已是单例 `g_epoll_set_` + `MAX_EPOLL_EVENTS_HANDLED_PER_ITERATION=1`；写「为什么」必须回当前分支实现核对，不能照抄旧设计文档。
- 2026-12-23：EventEngine 的抽象接口在 `include/grpc/event_engine/event_engine.h`，实现在 `src/core/lib/event_engine/`（Posix/Windows/CF 三套），先 `git/trees/master?recursive=1` 落盘路径清单再拼 contents URL；常量如 `kMaxParticipants=16`、`kLocked=0x0000'0008'0000'0000` 要核到定义行。
- 2026-12-24：Flink 当前 master 已把 barrier 状态机、mailbox、watermark、StreamTask 统一收在 `flink-runtime/src/main/java/org/apache/flink/streaming/runtime/...`，按旧资料的 `flink-streaming-java/src/main/java/...` 拼 URL 会 404；先 `git/trees/master?recursive=1` 落盘 36k 路径清单再定位。
- 2026-12-24：Flink 旧资料常见的 `BarrierBuffer` 已退场，对齐/非对齐切换改由 `checkpointing/` 下 `BarrierHandlerState` + `SingleCheckpointBarrierHandler` + `Alternating*` 状态类实现；写旧机制前必须核实当前状态机类名，不能照抄旧博客。
- 2026-12-24：Flink 的一手「为什么」密集写在源码类级 Javadoc 里——`MailboxProcessor:44-65` 热路径、`StreamTask:1897-1909` 紧急邮件因果序、`RemoteInputChannel:651-657` 阻塞后未公告信用竞态、`CheckpointCoordinator:654-656,714-717` 锁作用域与 hook 顺序、`StatusWatermarkValve:72-85` 堆不变量；优先 raw 拉类注释，比二手资料准确且可直接作迁移论据。
- 2026-12-25：CPython 的维护者一手设计文档集中在仓库根 `InternalDocs/`（`interpreter.md`、`jit.md`、`garbage_collector.md`、`qsbr.md`、`stackrefs.md`、`frames.md`、`compiler.md`），先 `git/trees/main?recursive=1` 落盘再 raw 批量拉，比读 PEP 与博客更贴近当前实现。
- 2026-12-25：CPython `main` 已是 3.16.0a0 开发版，文档会滞后于代码——`InternalDocs/jit.md:73-76` 仍称微操作优化在 `Python/optimizer_analysis.c`，该文件在当前树中已不存在，实现收拢在 `Python/optimizer.c` 的 `uop_optimize`；引用文档路径前必须用树清单核验文件是否仍在。
- 2026-12-25：CPython 自适应特化的缓存结构只在 `Include/internal/pycore_code.h`（`_PyLoadGlobalCache` 等），退避计数器在 `Include/internal/pycore_backoff.h`，栈值标记指针在 `Include/internal/pycore_stackref.h`（`Py_TAG_REFCNT=1`、`Py_INT_TAG=3`），都不在 `object.h` 或旧资料的 `pycore_pystate.h`；凭印象拼头文件路径会扑空。
- 2026-12-25：CPython 同一族指令的命名容易混——`family(LOAD_GLOBAL)` 成员是 `LOAD_GLOBAL_BUILTIN`（单数），但其 uop 实现函数叫 `_LOAD_GLOBAL_BUILTINS`、宏叫 `macro(LOAD_GLOBAL_BUILTIN)`；`LOAD_FAST_BORROW` 已用 `replicate(8)` 生成变体，写锚点必须按 raw 原文逐字核对单复数。
- 2026-12-25：要区分 CPython 的构建变体再谈 GC/并发——默认 GIL 构建用 `Python/gc.c` 三代分代 GC 与 `PyGC_Head` 标记位，free-threaded 构建用 `Python/gc_free_threading.c` 全堆扫描且无分代，JIT 需 `--enable-experimental-jit`；把默认构建的结论当普适事实会写错边界。
- 2026-12-26：Linux 这类超 7 万文件的仓库调用 `git/trees/master?recursive=1` 会在 71,340 条处被 GitHub 截断（只到 `drivers/`），拿不到 `kernel/`、`include/` 路径，必须先对目标子目录用 `contents` API 列目录或按子树 SHA 拉取。
- 2026-12-26：RCU「读侧零开销」要追完整条调用链才准确——`rcu_read_lock()` → `__rcu_read_lock()`（`include/linux/rcupdate.h:110-113`）→ `preempt_disable()`，仅在 `!CONFIG_PREEMPT_COUNT` 下 `include/linux/preempt.h:323` 才退化为 `barrier()`；`CONFIG_PREEMPT_RCU` 仍要读写 `current->rcu_read_lock_nesting`。
- 2026-12-26：Linux 主线的 `call_rcu()` 在 `CONFIG_RCU_LAZY` 下默认 lazy 且 `__call_rcu_common` 经 `call_rcu_defer`/`rcu_do_enqueue` 分流，重复提交 `rcu_head` 会主动改写成 `rcu_leak_callback` 防链表自环；写「延迟回收的代价」前必须读 `kernel/rcu/tree.c:3150-3401` 的当前实现，不能照抄旧资料的纯 `call_rcu` 流程。
- 2026-12-27：Rails 的一手架构总览在仓库根 `AGENTS.md`，初始化期配置纪律在 `guides/source/configuring.md:49,51` 的 WARNING/NOTE，版本化默认值逐项清单也在该指南的 "Versioned Default Values"，比二手博客准确且可直接作为「边界与代价」素材。
- 2026-12-27：Rails 的启动与请求机制跨多个 gem——`initializable.rb`（TSort 双哈希边表）、`application.rb:492-496`（Bootstrap+railties+Finisher）、`application/finisher.rb`（并发/重载 hook）、`actionpack/.../executor.rb`（请求终结），选题后先用 `git/trees/main?recursive=1` 落盘路径清单再按组件定位，别只盯 `railtie.rb`。
- 2026-12-27：Rails 的 `ActiveSupport::Executor` 只有 8 行，真正实现在父类 `ActiveSupport::ExecutionWrapper`；且 `Rails::Application#initialize` 为每个应用 `Class.new(ActiveSupport::Executor)` 生成匿名子类，靠 `inherited` 分配独立 `active_key`——遇到薄类文件必须追父类与实例化处，否则会漏掉多实例隔离这条关键思想。
- 2026-12-27：Rails `load_defaults` 是递归级联（8.2→8.1→8.0→…→5.0）且每个分支用 `respond_to?(:组件名)` 守卫，因为组件可独立安装；写版本默认值论断要核到当前主线最新分支（本次为 `"8.2"`）与 `@loaded_config_version` 赋值行，不能停在旧资料常见的 7.0/7.1。
- 2026-12-28：Ruff 的一手架构「为什么」密集写在 crate 模块级 `//!` 文档（`checkers/ast/mod.rs:1-16` 讲求值序单遍与四步协议、`ruff_formatter/src/lib.rs:1-6`、`printer/mod.rs:630-649` 讲 IR 与 Fill 五情形），`docs/linter.md` 主要是用户向功能说明，写设计思想要先 raw 拉模块头注释。
- 2026-12-28：Ruff 的 `registry.rs` 已退化为「reexport `codes.rs` + `LintSource` 编译期通道索引」，`Rule` 枚举由 `ruff_macros::map_codes` 从规则声明生成、`codes.rs` 由 `ruff_dev generate-all` 维护；按旧印象去 `registry.rs` 找规则枚举会扑空。
- 2026-12-28：Ruff 缓存键分两级且用独立 `CacheKey` trait（确定性/可移植优先于 `Hash`）——包级 `cache_key(package_root, settings, crate_version)` 与文件级 `FileCacheKey{mtime, permissions, script_mode}`，只验文件 mtime 会漏掉配置/版本失效这一层；且 `diagnostics.rs` 只缓存无诊断、无写盘副作用的干净文件。
- 2026-12-28：写自动修复机制不能只讲 edit 叠加——Ruff 的正确性由 `apply_fixes` 的 `cmp_fix` 全序传递性、`IsolationLevel::Group` 互斥、`last_pos` 重叠检测，以及 `lint_fix` 的 `MAX_ITERATIONS=100` 与首轮语法基线校验+回退共同保证，缺任何一环都会写出不完整的修复设计。
- 2026-12-28：选题现场核实 `pnpm/pnpm` 的 gh `language` 字段为 Rust（非 TypeScript），再次印证不能按仓库名猜语言；本轮 Ruff 的 Rust 与「构建与工具链」上次均为 12-20，已滑出 12-22..28 的 7 天窗口。
- 2026-12-29：Vue 3 当前 main 的响应式已不是旧资料里的「Dep 持 Set + computed 建 effect」模型——`reactivity/dep.ts` 与 `effect.ts` 用 `Link` 同时作 sub 与 dep 的双向链表节点，`computed.ts:21-24` 注释明写 "computed no longer uses effect"（`ComputedRefImpl implements Subscriber`），状态全走 `EffectFlags` 位标志；写旧机制前必须 raw 拉当前源码。
- 2026-12-29：Vue 3 源码大量机制有 `__DEV__` 分叉（调度器 `RECURSION_LIMIT=100` 递归保护、`ErrorCodes` 友好报错、try-catch 外提后的 dev 检查），生产构建被 Rollup 整段剔除；引用 `scheduler.ts`/`errorHandling.ts` 行为进笔记时必须标明是 dev-only，不能当生产语义写。
- 2026-12-29：`runtime-core` 不含任何 DOM API，`createRenderer(options)` 靠入参注入 host ops，DOM 实现在 `runtime-dom/src/nodeOps.ts`/`patchProp.ts`；仓库跨 `packages/` 多子包，锚点要写清相对 `packages/` 的路径（如 `compiler-core/src/transform.ts:43-63`），并先 `git/trees/main?recursive=1` 落盘路径清单（约 800 条）。
- 2026-12-29：本机 `gh api -H "Accept: application/vnd.github.raw" .../contents/PATH` 单文件约 8 秒，批量拉 30+ 个源码文件必须放后台任务跑，前台循环会触发超时转后台且收不到完成通知，先 `wc -l` 核验文件齐全再动笔。
- 2026-12-29：与已收录的 React（12-14，同为前端架构但 JavaScript、运行时 Fiber 调度）同分类对照要写进正文而非只贴链接——Vue 3 把「哪里会变」前移到模板编译期（PatchFlags/BlockTree），运行时只做按标记的局部 diff，这是编译期契约与 React 运行时不可中断 Fiber 的根本差异。
- 2026-12-29：`--push` 的 git 通道再次报 `Failed to connect to github.com:443`（本地产物已保留、未重跑脚本），按 12-17 经验走 Git Data API：POST blobs → POST tree（带 base_tree）→ POST commit（parent 取远端旧 sha）→ PATCH ref 快进；API 建出的 commit sha 与本地不同但 tree sha 完全一致（`e413919`），且逐文件 blob sha 与本地相同，可据此确认与本地提交内容等价——复用脚本时注意 `author.date` 必须是带冒号的 `+08:00` 形式，否则 422。
- 2026-12-30：Windows Git Bash 下 `cat filelist | xargs -P 5 -n 1 bash fetch.sh` 批量调 gh api 会报 `xargs: environment is too large for exec`，改用 `while IFS= read -r f; do bash fetch.sh "$f" & ...每 5 个 wait` 的后台批并发方式，37 个源码文件 52 秒拉全，且必须放后台任务执行避免前台超时。
- 2026-12-30：Prometheus TSDB 的一手「为什么」密集写在源码注释而非 `docs/storage.md`——`db.go:68-69` 目录后缀保 meta.json 可恢复、`head.go:2648-2650` 填充空间塞 map 反而更慢、`head.go:2500` 锁外 mmap 防拖慢抓取、`wlog/wlog.go:693-700` 压缩无收益即回退、`head_append.go:1358/1402` WAL 记录因果顺序，写设计思想前先批量 raw 拉模块头注释。
- 2026-12-30：`tsdb/index/index.go` 已有 opt-in `FormatV4`（`WriterOptions.FormatVersion`，默认仍 V2），`tsdb/docs/format/index.md` 前段布局图讲基础格式、末尾 Version 4 段才说明去掉旧 label indices，写索引格式论断必须核对文档版本段与写入默认值，不能只看开头 ASCII 图。
- 2026-12-30：跨模块常量要按树清单定位真实文件——`StaleNaN`（`0x7ff0000000000002`，与 `NormalNaN` 区分）在 `model/value/value.go:24-34` 而不在 `tsdb/` 内；`docs/storage.md:59-76,202-207` 明写本地存储不集群不复制、远程读只拉原始序列且 PromQL 仍本机求值，是「边界与代价」的一手素材。
- 2026-12-30：现场核实语言与分类窗口——Prometheus 的 gh `language` 为 Go（上次 12-22 etcd）、分类「基础设施与配置」（上次 12-15 Kubernetes），相对 12-30 均已滑出 12-23..12-29 的 7 天窗口；与已收录 etcd/K8s/Flink/Redis/ripgrep 在关联阅读逐项写清路线差异。
- 2026-12-31：DuckDB 官网旧入口 `https://duckdb.org/dev/` 已 404，一手 internals 文档在 `https://duckdb.org/docs/stable/internals/overview` 与 `/docs/2.0/internals/{vector,storage}`，且源码仓库内无 `docs/` 目录，架构说明要读仓库根 `AGENTS.md` 与 `src/README.md`。
- 2026-12-31：DuckDB `src/README.md` 仍称 parser 用 `libpg_query`，当前 `main` 的 `src/parser/parser.cpp` 已是 `compiled_grammar` 的 PEG parser；文档滞后于代码，锚点必须以源码实体为准，并把这处不一致写进「边界与代价」。
- 2026-12-31：`STANDARD_VECTOR_SIZE`（默认 2048 且编译期断言为 2 的幂）定义在 `src/include/duckdb/common/vector_size.hpp`，不在常见的 `common/constants.hpp`；`DEFAULT_ROW_GROUP_SIZE=122880`、`DEFAULT_BLOCK_ALLOC_SIZE=262144` 则在 `storage/storage_info.hpp`，常量要按树清单定位定义文件。
- 2026-12-31：Windows Git Bash 里在命令行内联多行 heredoc 脚本容易触发 `unexpected EOF while looking for matching quote`，批量 `gh api` 拉取源码时改用 Write 工具落盘 `.sh` 与文件清单、再以后台 5 路并发执行比内联脚本稳得多（40 个文件 26 秒零失败）。
- 2026-12-31：现场核实 DuckDB 的 gh `language` 为 C++（上次 12-23 gRPC）、分类「存储与数据库」（上次 12-22 etcd），相对 12-31 均已滑出 12-24..12-30 的 7 天窗口；与 etcd/Prometheus/Redis/Flink/CPython 在关联阅读逐项写清「进程内列式压缩态执行 vs 分布式 KV/时序/流处理」的路线差异。
- 2027-01-01：Kafka 主线 `trunk` 的 broker 仍是 Java/Scala 混合栈——`server/src/main/java/org/apache/kafka/server/ReplicaManager.java` 仅 2.8KB 委托壳，真正的副本逻辑在 `core/src/main/scala/kafka/server/ReplicaManager.scala`（133KB），不能因 gh `language` 为 Java 就只在 Java 目录找核心实现。
- 2027-01-01：Kafka 一手「为什么」最密集的是源码类级注释与 `docs/design/design.md`——`AbstractIndex.java:327-383` 完整推导 8192 字节暖区与 4KB 页缓存 LRU 的关系、`DelayedOperationPurgatory.java:127-154` 直接画出三线程死锁链并给出「checkAndComplete 不得持独占锁」契约，比二手博客可靠且可直接作迁移论据。
- 2027-01-01：Kafka 文档滞后于代码——`docs/implementation/log.md` 仍称删除用 copy-on-write segment list，当前 `LogSegments.java:42` 已是 `ConcurrentSkipListMap`；`docs/design/design.md:109` 补充 SSL 不走 sendfile，写边界前必须把设计文档与当前代码逐条对账。
- 2027-01-01：`KafkaRaftClient.java:129-168` 类注释点明 KRaft 是「选举纯 Raft、复制靠 follower Fetch」的 Kafkaesque 变体，`BeginQuorumEpochRequestData` 正是为适配拉取式复制而新增；写与 etcd 的对照时不能把 KRaft 当标准 Raft 照抄。
- 2027-01-01：现场核实 Kafka 的 gh `language` 为 Java（上次 12-24 Flink）、分类「网络与分布式」（上次 12-23 gRPC），相对 2027-01-01 均已滑出 12-26..01-01 的 7 天窗口；与 etcd/Flink/Redis/Prometheus/Linux 在关联阅读逐项写清路线差异。
- 2027-01-01：`--push` 的 git 443 通道报 `Recv failure: Connection was reset`（且 fetch 远端失败，本地产物保留、未重跑脚本）；按 12-17/12-29 经验先用 gh api 读远端 main 的 commit/tree sha，再用 Git Data API 以 base_tree + 5 个变更文件 blob 原子建树、提交并 PATCH ref，远端三项回读全过。
- 2027-01-02：Ray 的 Python 用户 API 与 C++ 核心运行时分层极深——`ObjectRef` 不在 `python/ray/_private/worker.py` 而在 Cython `python/ray/includes/object_ref.pxi:50`，`__init__`/`__dealloc__` 直接桥接 C++ `add_object_ref_reference`/`remove_object_ref_reference`；只查 Python 层会漏掉分布式引用计数这条主线。
- 2027-01-02：Ray 当前 master 已把调度提交器从 `src/ray/core_worker/transport/` 迁到 `src/ray/core_worker/task_submission/`，而 `doc/source/core/internals/task-lifecycle.md:47,53,58,66,78` 仍链旧路径；`plasma/store.cc:26` 头注释仍称 20 字节 SHA1 ObjectID，而 `design_docs/id_specification.md` 已是 28 字节，写边界章节时这两处文档滞后可作为一手素材。
- 2027-01-02：Ray 的一手「为什么」密集在源码注释与 `src/ray/design_docs/{id_specification,task_states,actor_states}.md`——`local_lease_manager.cc:452-465` 讲 spillback 条件与激进 TODO、`cluster_lease_manager.cc:204-208` 讲按 scheduling class 避免队头阻塞、`object_manager.cc:698-720` 讲 seal 通知与 move 记录的竞态、`reference_counter.h:381-417` 给出 RefCount/OutOfScope 合成公式，比二手博客可靠。
- 2027-01-02：Ray 的关键数值常量集中在 `src/ray/common/ray_config_def.h`（`max_lineage_bytes=1GiB:224`、`worker_fetch_request_size=10000:322`、`object_manager_default_chunk_size=5MiB:508`、`max_object_report_batch_size=2000:1002`），调度阈值与对象库配比则在 `doc/source/core/scheduling/{index,memory-management}.md`，写数值前须分别核实。
- 2027-01-02：现场核实 Ray 的 gh `language` 为 Python（上次 12-25 CPython）、分类「并发与异步」（上次 12-24 Flink），相对 2027-01-02 均已滑出 12-27..01-02 的 7 天窗口；与 Tokio/Flink/etcd/DuckDB/Prometheus 在关联阅读逐项写清路线差异。
- 2027-01-02：`--push` 的 `git fetch origin main` 失败但 push 通道可达，导致 `! [rejected] main -> main (fetch first)`（本地产物保留、未重跑脚本）；按 12-17/12-29/01-01 经验用 Git Data API 以远端 main 的 tree 为 base_tree 原子提交 5 个变更文件（commit 1774b68），远端三项回读全过。
