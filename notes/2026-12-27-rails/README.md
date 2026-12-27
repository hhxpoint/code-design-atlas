## 一句话定位

这篇要学的是一个「由十几个独立组件拼成的单体框架」如何在不把组件知识硬编码进内核的前提下，完成确定性的启动装配、跨版本行为演进和请求级资源隔离。Rails 给出的答案——声明式初始化拓扑、惰性加载钩子、版本化默认值、成对执行包装器——是插件化框架设计里被生产验证过二十年的教科书，尤其值得对照 Spring 的集中式容器来看取舍。

## 项目名片

| 维度 | 内容 |
| --- | --- |
| 项目 | Ruby on Rails（`rails/rails`） |
| Star / 语言 | 59,272（现场核实）/ Ruby |
| 作者与诞生 | David Heinemeier Hansson 发起，2008-04-11 首个公开提交；当前主线 8.2.0.alpha |
| 许可证 | MIT |
| 解决的痛点 | 让 Web 应用的 ORM、控制器、路由、视图、邮件、后台任务等以统一约定协作，同时允许组件单独使用或被替换 |
| 架构形态 | monorepo，10+ 个独立 gem 组件（Active Record / Action Pack / Active Support / Railties 等），各有 Gemfile 与测试套件 |
| 一手材料 | 根 `AGENTS.md` 架构总览、`guides/source/configuring.md`、各组件源码内维护者注释 |

## 它面对的核心难题

Rails 的物理结构先决定了它的设计约束：这不是一个单仓单体程序，而是 `activerecord/`、`actionpack/`、`activesupport/`、`activejob/`、`actionmailer/`、`railties/` 等十余个能动辄独立发布和独立使用的 gem。内核 `Rails::Application` 若直接写「先初始化数据库连接池，再装载路由，再注入视图路径」，就必然把 Active Record、Action View 的具体知识焊死在框架核心里，第三方 gem 也永远无法替换默认 ORM 或插入自己的初始化步骤。

第二个约束来自 Ruby 的动态类加载：启动时若为了给 `ActiveRecord::Base` 设一个 `time_zone_aware_attributes`，就 `require "active_record/base"`，那么即使用户这次请求根本没碰数据库，也会付出全部加载成本和常量污染；而在开发模式下常量还会被卸载重载，启动期对类的直接修改无法安全重放。

第三个约束是**升级兼容性**。框架每年要修安全默认项、改语义（如 cookies 序列化从 Marshal 改 JSON、CSRF 防护策略收紧），但又不能让存量应用在 `bundle update rails` 后行为突变。Rails 需要一种让「新行为」以显式开关逐步生效、且老应用能长期停留在新版本的旧默认配置上的机制。

第四个约束是**请求边界**。开发模式要在请求之间卸载并重载自动加载的常量，多线程服务器下多个请求并发进入，流式和 WebSocket hijack 又可能让 Rack body 永远不 close。框架必须保证每个请求的执行上下文干净、资源必然释放、且释放恰好一次。

## 整体架构

Rails 的架构可以沿两条时间轴读：启动期是一张由 `Initializable::Collection` 拓扑排序出来的初始化有向图，运行期是一条由 `DefaultMiddlewareStack` 拼装的 Rack 中间件链，两者通过 `Rails.application.executor` / `reloader` 接合。

```mermaid
flowchart TB
    subgraph Boot["启动期：声明式装配图"]
        subgraph Components["独立 gem 组件（各自 Railtie）"]
            AR["activerecord<br/>ActiveRecord::Railtie"]
            AP["actionpack<br/>ActionController::Railtie<br/>ActionDispatch::Railtie"]
            AS["activesupport<br/>ActiveSupport::Railtie"]
            EXT["第三方 gem / Engine<br/>MyEngine < Rails::Engine"]
        end
        INIT["Rails::Initializable::Collection<br/>@order / @resolve + TSort"]
        BOOT["Rails::Application::Bootstrap<br/>logger / cache / once autoloader"]
        MID["Rails::Application::Finisher<br/>setup_main_autoloader / build_middleware_stack<br/>configure_executor_for_concurrency / eager_load!"]
        CFG["Application::Configuration<br/>load_defaults 5.0 → 8.2 递归级联"]
        HOOK["ActiveSupport::LazyLoadHooks<br/>@load_hooks / @loaded / @run_once"]
        INIT --> BOOT --> MID
        AR & AP & AS & EXT --> INIT
        CFG --> BOOT
        INIT -. before/after 边 .-> INIT
        MID --> HOOK
    end

    subgraph Request["运行期：Rack 请求链"]
        R1["HostAuthorization / SSL / Static"] --> R2["ActionDispatch::Executor<br/>run! → complete!"]
        R2 --> R3["Reloader（开发模式）<br/>Interlock / 常量卸载"]
        R3 --> R4["Callbacks / Cookies / Session / Flash"]
        R4 --> R5["Router → Controller → ActionView"]
        R5 -->|rack.response_finished / BodyProxy / hijack| R2
    end

    MID -->|build_middleware_stack| R1
    EXEC["ActiveSupport::Executor<br/>= Class.new(ActiveSupport::Executor)<br/>per application"]
    MID --> EXEC
    EXEC --> STATE["IsolatedExecutionState<br/>@scope = Thread | Fiber"]
    R2 -->|state.complete!| EXEC
```

控制流要点：所有组件通过 `initializer` 宏把步骤登记到 `Collection`，前者只声明名字和 `before/after`，不直接调用别的组件；`Rails::Application#initialize!` 触发 `run_initializers`，由 `TSort` 给出线性序。运行期请求进入 `ActionDispatch::Executor`，它向 `Rails.application.executor` 申请一个 execution，并在响应真正结束（而非仅仅 `@app.call` 返回）时调用 `state.complete!`。

## 架构设计思想

### 思想一：内核不认识组件——Railtie 契约加拓扑排序决定启动顺序

**它是什么**：每个核心组件和第三方扩展都继承 `Rails::Railtie`，用 `initializer "name", before: ..., after: ... do |app|` 声明自己的初始化步骤；`Rails::Initializable::Collection` 混入 Ruby 标准库 `TSort`，把这些 `before/after` 转成有向边并做拓扑排序，按 `group` 过滤后依次 `instance_exec`。

**为什么这么设计**：`railties/lib/rails/railtie.rb:13-19` 的类注释直说了动机——「每个主要组件实现自己的 railtie，各自负责初始化，这让 Rails 自身不含任何组件钩子，从而允许其他组件替换任何 Rails 默认实现」。顺序约束用名字声明而不是用调用顺序表达，才能同时满足「组件可独立使用」「第三方引擎可插到确定的前后位置」「循环依赖可被 TSort 检出」三个目标。`railties/lib/rails/application.rb:492-496` 把整条链明确拆成 `Bootstrap.initializers_for(self) + railties_initializers(super) + Finisher.initializers_for(self)`，而 `railties_initializers`（`:781-791`）按 `ordered_railties.reverse.flatten` 合并各引擎，使宿主应用永远排在引擎之后、可覆盖引擎设定；`initializers_chain`（`railties/lib/rails/initializable.rb:130-137`）沿 `ancestors.reverse_each` 收集，保证继承链上父类先于子类。`run_initializers`（`:113-119`）用 `@ran` 保证只跑一次，`group: :all` 则让引导步骤在每个初始化分组都参与排序。

**代码锚点**：`railties/lib/rails/railtie.rb:13-19,159-169`；`railties/lib/rails/initializable.rb:38-149`；`railties/lib/rails/application.rb:485-496,781-791`；`railties/lib/rails/engine.rb:663-724`（如 `:663` `before: :load_environment_hook`、`:675` `before: :bootstrap_hook`、`:715` `add_locales` 注释解释后来者优先级更高）。

**可迁移场景**：任何需要「插件可注册启动步骤、且插件之间有序依赖」的框架或应用平台（IDE 插件系统、数据管线调度器、服务启动器），都应该把顺序声明为边、交给拓扑排序，而不是靠文件加载顺序或人工维护的 phase 编号。

### 思想二：惰性加载钩子把「配置类」从启动期移到类载入期

**它是什么**：组件在初始化器里不直接引用目标类，而是调 `ActiveSupport.on_load(:active_record) { ... }`；目标类文件求值到最后一行的 `ActiveSupport.run_load_hooks(:active_record, ActiveRecord::Base)` 时才执行这些块，块的 `self` 就是那个类或对象。

**为什么这么设计**：`activesupport/lib/active_support/lazy_load_hooks.rb:7-12` 明写「不再需要为了应用配置而在启动时 require `ActiveRecord::Base`」，配置改为在类真正载入时补上——既省掉启动时间，又让 `Active Record` 能脱离 Rails 单独使用。难点在于「先注册还是先载入」两种次序都可能发生，所以 `on_load`（`:67-73`）先遍历 `@loaded[name]` 立即重放、再把块存进 `@load_hooks[name]`；`run_load_hooks`（`:84-89`）反过来对所有已注册块执行并记入 `@loaded`。两个方向的对称设计让延迟绑定对调用次序不敏感，也支持模块头部 `:41-49` 所示的嵌套钩子（同时等 `:action_controller_base` 与 `:action_text_content`）。`railties/lib/rails/engine.rb:719-724` 的 `add_view_paths` 就是典型用法：引擎不碰宿主应用代码，只向 `:action_controller` / `:action_mailer` 挂 `prepend_view_path`。

**代码锚点**：`activesupport/lib/active_support/lazy_load_hooks.rb:7-49,67-112`；`railties/lib/rails/engine.rb:719-724`；`railties/lib/rails/application/finisher.rb:92-94`（`:after_initialize`）；`railties/lib/rails/railtie.rb:230-264`（`guard_load_hooks` 检测过早加载）。

**可迁移场景**：插件要对宿主的核心类打配置或补丁、但又不愿承担强制 eager load 成本时，用「命名事件 + 双向重放 + 以目标类为执行上下文」的钩子模型替代直接 `require` 与 monkey patch。

### 思想三：版本化 `load_defaults` 把框架演进做成显式刻度盘

**它是什么**：新生成的应用在 `config/application.rb` 写 `config.load_defaults 8.2`；`Rails::Application::Configuration#load_defaults` 按 `case target_version.to_s` 递归加载所有前序版本（`when "8.2"` 先 `load_defaults "8.1"`，一路回溯到 `"5.0"`），最后记录 `@loaded_config_version`。

**为什么这么设计**：`railties/lib/rails/application/configuration.rb:100-116` 的维护者操作手册直接暴露了设计意图——引入一个行为变更必须先给目标对象加 accessor 并保持老默认值，再按新配置值实现新行为，然后在「下一版本」分支里翻转默认值，并给老应用留一份注释掉的 `new_framework_defaults` 以便逐项试验。这样框架每年能推进安全默认值（如 7.0 的 `cookies_serializer = :json`、8.0 的 `Regexp.timeout ||= 1`、8.1 的 `self.yjit = !Rails.env.local?`）而不静默破坏存量应用。每个分支都套 `if respond_to?(:action_view)` 之类的守卫，是因为组件可拆装，不能假设所有模块都在。8.1 分支 `:348-350` 的注释还说明了 YJIT 关闭 reason：开发/测试环境频繁重载代码和重定义方法，YJIT 通常并不更快——这是一手「为什么」而非事后推测。

**代码锚点**：`railties/lib/rails/application/configuration.rb:95-118,337-418`（`:418` `@loaded_config_version = target_version`）；`railties/lib/rails/generators/rails/app/templates/config/application.rb.tt:13`；`guides/source/configuring.md:51,53-57`。

**可迁移场景**：长期演进的平台型产品（框架、SDK、SaaS 服务端）需要批量改变默认行为时，用「生成时钉死版本 + 递归版本默认值函数 + 单项开关」的组合，替代「发大版本强切」或「全局配置泛滥」。

### 思想四：条件拼装的中间件栈把请求边界对齐到代码加载边界

**它是什么**：`DefaultMiddlewareStack#build_stack` 按配置条件逐条 `middleware.use`，安全边界（`HostAuthorization`、`SSL`、`Static`）在最外，应用执行器 `ActionDispatch::Executor` 在中间，会话与视图相关中间件对 `api_only` 直接省略；`Finisher` 再根据 `allow_concurrency` 给同一个 executor 注册 `MonitorHook`（全局串行）或 `InterlockHook`（开发模式重载互锁）。

**为什么这么设计**：Rails 开发模式会在请求之间卸载自动加载的常量，因此「一次请求」必须同时是「一段受保护的常量使用期」。`railties/lib/rails/application/finisher.rb:117-138` 的三个分支把并发策略变成可插拔 hook：`allow_concurrency == false` 时用户自认代码非线程安全，挂 `MonitorHook`（`Monitor#enter/exit`）全局串行；默认配置下开发模式挂 `InterlockHook`（`start_running/done_running`）让请求与卸载互锁；`:unsafe` 分支注释坦白「什么也不做，即使知道危险，这是 `true` 的历史行为」。把并发策略下沉为 `ExecutionWrapper` hook 而非散落在 Rack 中间件里，使 `ActionDispatch::Executor` 保持 62 行的稳定形态。

**代码锚点**：`railties/lib/rails/application/default_middleware_stack.rb:14-115`（`:47-54`、`:74-76`、`:100-113`）；`actionpack/lib/action_dispatch/middleware/executor.rb:11-53`；`railties/lib/rails/application/finisher.rb:96-138`；`activesupport/lib/active_support/reloader.rb:11-30`（回调时序契约）。

**可迁移场景**：凡是有「请求作用域状态 / 动态代码重载 / 租户上下文」的服务端系统，都可以把作用域生命周期抽象成成对 hook，挂在统一中间件边界上，而不是让业务代码各自 `begin/ensure`。

### 思想五：Application 只是特殊的 Engine，装配能力自上而下复用

**它是什么**：`Rails::Engine` 文档（`railties/lib/rails/engine.rb:13-19`）写明「每个 `Rails::Application` 只是一个 engine」，`Rails::Engine` 本身又是 `Rails::Railtie`；引擎通过 `isolate_namespace`、`paths`、`routes` 定义自己的可挂载子集，并沿用与 Application 完全相同的 `initializer` 图。

**为什么这么设计**：可挂载引擎（如 Active Storage、Action Text、第三方后台管理）需要在宿主应用里携带自己的路由、迁移、视图和 locale，同时不能污染宿主命名空间。`railties/lib/rails/engine.rb:452` 的 `isolate_namespace` 与 `:663-724` 一组引擎初始化器（装环境配置、`$LOAD_PATH`、autoload/eager load 路径、懒路由、i18n 路径、视图路径）让「复用一个应用的基础设施」和「作为 gem 被挂载」共用同一套机制，避免为插件另写一套加载器。`railties/lib/rails/application.rb:485-490` 的 `initialize!` 用 `@initialized` 守卫把一次性装配封死。

**代码锚点**：`railties/lib/rails/engine.rb:13-19,452,628,663-724`；`railties/lib/rails/application.rb:485-490`；`railties/lib/rails/application/finisher.rb:60-62`（`define_mounted_helper(:main_app)` 让引擎能反向链接宿主路由）。

**可迁移场景**：需要「子系统既能独立运行、又能作为模块挂载进宿主」的平台，用同一套组件契约与装配管线覆盖两种形态，比维护独立/嵌入式两套启动代码可靠得多。

## 代码设计思想

### 代码思想一：双向索引图与冻结时清除默认过程

`railties/lib/rails/initializable.rb:45-61,86-92` 的 `Collection` 同时维护 `@order`（`before/after` 名字 → 依赖名集合）和 `@resolve`（名字 → `Initializer` 对象集合），两者都是带 `Hash.new { |h,k| h[k] = Set.new }` 默认过程的哈希；`<<` 一次写入把「A 在 B 之前」和「B 在 A 之后」两种写法归一到同一张边表，`tsort_each_child` 通过 `@order[name]` 再查 `@resolve[name]` 得到节点。真正的细节在 `freeze`（`:52-61`）：先 `@order.default_proc = nil`、`@resolve.default_proc = nil`，再冻结三个容器——否则冻结后对未知 key 的读取会试图写入新 Set 而抛 `FrozenError`，把「图已封版」与「哈希默认行为」明确切开。

**迁移场景**：用哈希默认值累积边或索引的容器，在冻结/封版时必须同步摘掉 `default_proc`，避免只读访问触发隐式写入。

### 代码思想二：不可变重绑定的 Initializer 让定义与宿主解耦

`railties/lib/rails/initializable.rb:11-36` 中 `Initializer#initialize` 接收 `context`；类级 `initializer` 宏登记时传 `nil`（`:146-148`），真正运行前 `ClassMethods#initializers_for(binding)`（`:139-141`）对每个定义调用 `bind(binding)`，`bind` 在 `@context` 为空时**返回一个新的 `Initializer`** 而不是原地改字段（`:28-31`）；`run` 用 `@context.instance_exec(*args, &block)`（`:24-26`）。这让同一份类级初始化定义可以被多个 `Application` 实例安全绑定到不同宿主，且不污染类定义本身。

**迁移场景**：DSL 注册的回调需要延迟绑定到具体执行上下文时，优先返回「绑定后的副本」而非原地修改共享定义对象。

### 代码思想三：三张表 + 上下文自适应的惰性钩子执行器

`activesupport/lib/active_support/lazy_load_hooks.rb:51-57` 用 `@load_hooks`（待执行）、`@loaded`（已载入目标）、`@run_once`（一次性块）三个表覆盖注册/载入的全部时序；`execute_hook`（`:100-112`）先经 `with_execution_control`（`:92-98`）判重，再按 `options[:yield]` 决定 `block.call(base)`，否则 `base.is_a?(Module) ? base.class_eval(&block) : base.instance_eval(&block)`。同一个钩子因此既能给类设置类属性、也能给实例对象设配置，且 `:run_once` 不会因为同一目标被多次 `run_load_hooks` 而重复执行。

**迁移场景**：实现「按名字延迟回调」机制时，把「已注册 / 已触发 / 已执行过一次」建成独立状态表，并显式定义回调的 `self` 绑定规则。

### 代码思想四：`run!` / `complete!` 成对契约 + 每应用独立子类隔离 active_key

`activesupport/lib/active_support/execution_wrapper.rb:24-26` 在 `inherited` 时给每个子类分配唯一的 `@active_key = :"active_execution_wrapper_#{object_id}"`；`railties/lib/rails/application.rb:128-130` 正是利用这一点，为每个应用实例创建匿名子类 `Class.new(ActiveSupport::Executor)`，再赋给 `@reloader.executor = ActiveSupport.executor = @executor`，使同一进程内多个应用的执行状态互不串台。`ExecutionWrapper.run!`（`:77-94`）在 `reset: true` 时主动 `complete!` 遗留实例，`:101-122` 的 `wrap` 在嵌套执行时只通过 `with_nested_timeout` **缩短**当前 deadline 而不覆盖，`complete!`（`:162-167`）用 `ensure` 保证 `@deadline.close` 和 `IsolatedExecutionState.delete(active_key)` 必然发生；`RunHook`/`CompleteHook`（`:36-69`）还把 `hook.run` 的返回值经 `hook_state` 传给 `hook.complete`，并有 `Null` 空对象（`:10-13`）让「不需要运行」的分支零分支判断。

**迁移场景**：作用域状态放进 execution wrapper 时，用「类继承生成独立状态 key + 成对 `run!/complete!` + 空对象」替代全局单例，可以把嵌套、重入、多实例隔离一次解决。

### 代码思想五：可切换 thread/fiber 隔离与显式借用

`activesupport/lib/active_support/isolated_execution_state.rb:7-8` 同时在 `Thread` 和 `Fiber` 上 `attr_accessor :active_support_execution_state`；`isolation_level=`（`:13-29`）把 `@scope` 指向 `Thread` 或 `Fiber`，切换前先 `clear` 当前作用域状态；读写统一经 `@scope.current`（`:31-56`）。`share_with`（`:58-71`）提供显式借用：复制对方状态、按 `except:` 剔除键、临时替换当前 scope 的状态并在 `ensure` 中还原。注释（`:59-61`）坦承这是为 Action Controller streaming 复制线程局部变量的兼容 hack。

**迁移场景**：从 thread 并发迁移到 fiber 并发时，把「上下文状态」收敛到一个可切换隔离级别的抽象层，并提供显式、有 `ensure` 还原的借用入口，比让状态散落在各处的 thread-local 更可控。

### 代码思想六：幂等终结闭包覆盖正常、流式与 hijack 三条路径

`actionpack/lib/action_dispatch/middleware/executor.rb:14-52` 的 `call` 用 `completed = false` 加闭包 `finalize = -> { next if completed; completed = true; state.complete! }` 把「恰好一次 `complete!`」做成局部不变量：优先把 `finalize` 挂进 `env["rack.response_finished"]`（Rack 3 响应结束通知）；若响应被 `hijacked?`（`env["rack.hijack_io"]` 或状态码 `101`，`:56-60`），注释指出 `close` 与 `response_finished` 可能永不触发，于是立刻主动终结；常规响应则用 `Rack::BodyProxy` 包住 body，在 body 关闭时终结；异常路径由 `ensure` 中 `!returned && !response_finished` 兜底。

**迁移场景**：任何要求「必须调用一次释放函数」的资源（执行上下文、事务、文件句柄、分布式锁），面对流式/升级协议等不保证正常关闭的通道时，都要有幂等终结闭包 + 显式提前终结分支 + 异常兜底三件套。

## 精华提炼

1. 内核不要认识具体组件；让组件声明 `before/after` 依赖边，用拓扑排序把「插件顺序」变成可验证的数据而不是隐式调用序。
2. 需要延迟配置类时，用「命名事件 + 已注册/已载入双向重放」的惰性钩子，别在启动期 `require` 业务常量。
3. 框架要改默认行为，就把默认值绑到显式版本号上并递归级联，让升级成为一次主动选择而不是一次意外。
4. 把请求级作用域生命周期做成成对 `run!/complete!` 的执行包装器，并让「外层资源」和「内层工作」通过 hook 传递状态。
5. 对每个执行上下文生成独立的状态 key（如按子类 `object_id`），嵌套执行只能收紧超时、不能放宽；用空对象消除「是否需要运行」的分支。
6. 请求终结要同时覆盖正常响应、流式 body 和协议 hijack，用幂等闭包保证释放恰好一次。
7. 上下文隔离级别（thread/fiber）应当可配置，但跨上下文共享必须显式借用并在 `ensure` 中还原，绝不隐式继承。
8. 容器一旦冻结，就要同时摘掉哈希的 `default_proc`，把「封版后不再可变」落实到所有访问路径。

## 边界与代价

- **惰性钩子是软约束，不是硬保证**。`Railtie.guard_load_hooks`（`railties/lib/rails/railtie.rb:230-264`）只在 `Rails.configuration.action_on_early_load_hook` 为 `:raise` 时才打断过早加载，而默认值为 `:log`（`railties/lib/rails/application/configuration.rb:92`）。官方配置指南（`guides/source/configuring.md:49,51`）明确要求 initializer 里用 lazy load hook 而不要直接引用类，因为自动加载在初始化期发生会在应用重载时无法安全重复——这份便利换来的是一条必须靠日志和纪律遵守的心智规则。
- **fiber 隔离的兼容包袱是明写的**。`IsolatedExecutionState.share_with`（`:59-61`）注释直言复制线程局部状态「非常像 hack，streaming 应当重新设计」；`isolation_level=` 切换时 `clear` 当前状态（`:20`），运行时热切换并非无代价。
- **线程安全无法由框架兜底**。`Finisher.configure_executor_for_concurrency`（`railties/lib/rails/application/finisher.rb:120-138`）保留 `allow_concurrency = :unsafe` 逃生阀，注释（`:127-129`）承认「即使知道危险也不做」，默认值也只是「启用但安全」而非强制代码线程安全。
- **重载精度有已知缺口**。`set_routes_reloader_hook`（`finisher.rb:160-185`）注释（`:168-178`）解释：为了在常量卸载后也重载路由，故意用 `execute` 而非 `execute_if_updated`，代价是 i18n 更新时会多余重载一次路由，因为「还需要某种 reloaders 依赖支持」；`set_clear_dependencies_hook` 里的 `# Order matters.`（`:191`）也说明卸载顺序本身是脆弱点。
- **版本化默认值把复杂度搬进了框架核心**。`load_defaults` 从 `"5.0"` 一路堆到 `"8.2"`（`configuration.rb:118-418`），每档都要 `respond_to?` 守卫、注释掉的 `new_framework_defaults` 与文档同步；老行为和新行为长期并存，核心维护者承担了巨大的条件分支债。

## 关联阅读

- [Spring Framework](../2026-12-17-spring-framework/README.md)：同属「框架与抽象」，但路线正好相反——Spring 由集中式容器持有 `BeanDefinition`，靠 `Ordered` 的 `BeanPostProcessor` 流水线与三级缓存破循环依赖；Rails 把初始化权下放给各组件自己的 Railtie，用 `before/after` 拓扑排序与 `LazyLoadHooks` 推迟类配置，内核不含组件钩子。前者强在统一生命周期与精细 Bean 语义，后者强在组件可拆装与启动期不加载业务类。
- [Kubernetes](../2026-12-15-kubernetes/README.md)：K8s 用期望状态调谐循环对外部世界持续收敛；Rails 启动是一次性拓扑排序（`@ran` 后不可重入），只在开发模式借助 `Reloader` + `Interlock` 对常量和路由做请求边界上的局部收敛，属于「启动期确定性 vs 运行期持续调谐」的对照。
- [Apache Flink](../2026-12-24-flink/README.md)：Flink 的 `TaskMailbox` 用单线程邮箱与紧急邮件 FIFO 保证算子侧因果序；Rails 的 `ExecutionWrapper` 用 `to_run`/`to_complete` 回调与 `register_hook(outer:)` 控制请求内资源因果序，两者都在解决「并发外壳下的有序执行」，但一个约束单线程调度，一个约束作用域进出。
- [Tokio](../2026-12-12-tokio/README.md)：Tokio 通过协作式预算把调度权交还运行时；Rails 的 `IsolatedExecutionState` 通过 `@scope` 把执行状态绑到 Thread 或 Fiber 并可显式 `share_with` 借用，是「任务调度公平性」与「上下文归属可控」的两种不同切面。
