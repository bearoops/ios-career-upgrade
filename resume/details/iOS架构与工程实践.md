# iOS 架构与工程实践（架构主干）

> 说明：架构原则、并发模型与多 App 共享架构方法；模块化交付、数据存储、弱网通信与 UI 适配已按主题拆出（见 §6）。已脱敏——不含公司 / 客户名称、内部仓库名、内部文档路径与真实业务接口。
> 配合 [简历条目-详细内容速查.md](../简历条目-详细内容速查.md) 使用；佐证来自本人开源项目 `demo-flutter`、`BearHttpServer`（可直接引用）。

---

## 1. 协议化 TDD（最高频、最容易被追问）
### 定义（面试怎么讲）

**协议化 TDD** = 先定义**协议/抽象接口**，再围绕协议写测试与实现，测试通过注入不同的实现（含假实现）驱动开发。在 Swift 里是 `protocol`，在 Dart 里是 `abstract class`。

三个要点：
1. **依赖抽象不依赖具体类**——业务代码只认协议，不认具体 HTTP 客户端；
2. **测试替身可注入**——用 Mock/Fake 实现协议，构造确定性的成功、失败、断流场景；
3. **测试先行**——先写断言（期望行为），再写实现让它通过。

### 真实佐证（可现场打开代码）

在 [demo-flutter](../../../demo-flutter/) 的流式 AI Demo 里：
- 协议：`lib/sse_client.dart` 的 `abstract class SseChatClient`，只声明 `Stream<String> streamChat(...)`；
- 生产实现：`LlmSseClient`（IO / Web 各一份）、`RetryingSseClient`（装饰器）；
- 测试替身：`FlakyMockSseClient`、`FailingMockClient`、`_CountingFailClient`、`_RecordingClient` 等，都 `implements SseChatClient`；
- 测试注入：`RetryingSseClient(inner: FlakyMockSseClient(...))` —— 把假客户端注入装饰器，精确验证「断网重试」「401 不重试」「续传不重复」等行为。

### 一句话答案

「协议化 TDD 就是先定协议、再写测试、用 Mock 实现注入驱动开发。我的流式客户端把 SSE 客户端抽象成 `SseChatClient` 协议，重试逻辑用各种假实现注入测试，能在不联网的情况下确定性覆盖成功、限流、认证失败、断流等场景。」

### 详情（面试官追问时这样展开）

- **协议怎么定**：`abstract class SseChatClient` 只声明一个方法 `Stream<String> streamChat(List<Map<String, String>> messages)`；业务代码依赖这个抽象，生产实现（`LlmSseClient`）和测试替身都实现它，互不耦合。
- **测试替身怎么构造场景**：`FlakyMockSseClient` 按脚本化序列产生成功/失败/断流，`FailingMockClient` 固定失败，`_CountingFailClient` 统计失败次数，`_RecordingClient` 记录传入参数；把假实现注入 `RetryingSseClient(inner: ...)`，就能精确断言重试次数、退避参数和续传内容。
- **为什么能确定性覆盖**：不发真实网络请求、不靠 sleep 等待，断流/限流/401/5xx 都由假实现精确构造；测试快、可重复、不 flaky，边界条件的回归能被稳定守住。

### 高频追问

- **Q：为什么不用单例直接测？** A：协议让依赖可替换，测试不用起真实网络，速度稳定、场景可控。
- **Q：TDD 真的先写测试吗？** A：核心路径先写断言再实现；探索性 UI 偶尔先跑通再补测试，但边界条件（重试、续传、错误分类）一定先写测试。

---

## 2. MVVM 与分层架构
- **MVVM**：Model（数据/业务）— View（UI）— ViewModel（状态与逻辑）。View 只依赖 ViewModel 输出的状态，不直接操作 Model。
- **分层**：`Repo / Request / Response` 三层——Repo 负责数据聚合与来源选择（本地/网络），Request 描述请求参数，Response 描述返回结构；上层统一错误码与提示映射。
- **真实佐证**：[demo-flutter](../../../demo-flutter/) 的 `ApiConfigStore`（数据层）与 UI 分离；`error_boundary.dart` 的 `FailureClassifier` 是独立的错误映射层。人寿 App 的 `APIService + BaseAPIRepo/Request/Response` 覆盖了 20+ 业务接口，详见 [人寿App实践.md](人寿App实践.md) §1。

**面试一句话**：「MVVM 解决 UI 与业务逻辑解耦，Repo/Request/Response 分层让数据来源与错误映射可统一治理——AI 客户端里我把错误分类抽成独立层，就是同样的思路。」

**详情（面试官追问时这样展开）**：

- **MVVM 的数据流怎么走**：View 只渲染 ViewModel 输出的状态，用户操作 → ViewModel 方法 → 更新状态 → View 重绘；View 不直接改 Model，状态单向流动，出问题时只要看 ViewModel 输出。
- **Repo 怎么选数据源**：接口先读本地（快照 / DB）立即返回，同时发网络请求，成功后写回并刷新；失败时由错误分类决定是否用缓存兜底。上层只认 Repo，不关心数据来自本地还是网络。
- **错误映射层为什么独立**：`FailureClassifier` 把各种异常归一成内部错误枚举，UI 只对枚举决定「重试 / 降级 / 提示」；新增错误类型只改分类器，不散落到每个页面，避免每个页面重复写 `if (error.code == ...)`。
- **上下文预算裁剪与 Token 落盘怎么讲**：模型无状态，请求体要带 system + 历史 + 当前问题；历史增长就按字符预算裁剪——Demo 用 `lib/chat_context.dart`，6000 字符预算、始终保留 system、清洗续传状态前缀。真实 API 在末帧返回 usage 时随消息落盘；Mock 用字符数近似并标「≈」，不把估算冒充真实计量。见 [待办问题清单](../../../demo-flutter/dev-docs/待办问题清单.md) P0-1。

### 2.1 MVVM 详解与架构对比
**三层各管什么**：

| 层 | 职责 | 不该做什么 |
|---|---|---|
| Model | 领域数据、业务规则、DTO → 领域模型转换 | 不认识具体 View / 页面 |
| View | UI 展示与交互采集，渲染 ViewModel 输出的状态 | 不直接请求网络、不写业务逻辑 |
| ViewModel | 展示逻辑：把 Model 转成可渲染状态，暴露命令，管理 loading / empty / error / 选中态 | 不 import UIKit / SwiftUI 的 View 类型，不直接持有页面 |

**数据流**：View 事件 → ViewModel 命令 → Repo 取数 → Request / Response → Model → ViewModel 映射成 view state → View 渲染。状态单向流动，UI 只有一个数据源。

**SwiftUI 里的落点**：`@StateObject` 管 ViewModel 生命周期，`@ObservedObject` 接外部传入的 ViewModel，`@Published` 暴露状态，`async/await` 调 Repo，UI 状态更新回主 actor。ViewModel 不依赖具体视图，所以可以脱离 UI 做单测。

**容易写歪的地方**：
- ViewModel 只做 Model 的转发器，没有真正承担展示逻辑；
- View 里还留着 `if (error.code == ...)` 这类业务判断；
- 同一个状态在 View 和 ViewModel 各存一份，双向同步导致不一致；
- 为了「MVVM」给每个小页面都建一套文件，复杂度超过收益。

**和其它架构对比**：

| 架构 | 逻辑放在哪 | 与 View 的通信 | 优点 | 代价 | 适用 |
|---|---|---|---|---|---|
| MVC（Apple 版） | Controller | delegate / target-action / KVO | 系统原生、上手快 | Controller 容易膨胀成 Massive VC | 简单页面、系统组件 |
| MVP | Presenter | Presenter 调 View 协议 | View 很薄，Presenter 可测 | 每个 View 要写协议，胶水代码多 | 需要强隔离的 UI 模块 |
| **MVVM** | ViewModel | 状态绑定 / 观察 | 展示逻辑可测，SwiftUI 绑定自然，协议注入方便 | ViewModel 容易变胖，绑定过度会难调 | **中大型业务页、状态驱动的 UI** |
| VIPER | Interactor + Presenter | Presenter 输出，Router 管跳转 | 职责最细，路由独立 | 类多、模板化重 | 大型复杂模块、多人长期维护 |
| MVVM + Coordinator | ViewModel + Coordinator | 状态绑定 + Coordinator 管路由 | 解决 ViewController 里写跳转的问题 | 多一层路由抽象 | 导航复杂的 App |
| Redux / TCA | Reducer + Store | Action → State → View | 单向数据流彻底，状态可追溯 | 学习成本与模板代码高 | 状态复杂、需要强追踪的场景 |

**怎么选**：简单页面不必硬上 MVVM；状态多、需要复用和单测的业务页用 MVVM + Repo 最划算；导航特别复杂再加 Coordinator；只有模块大到多人长期并行、且团队愿意承担模板成本时才上 VIPER / TCA。Hybrid 容器里 WebView 本身就是一个 View，业务逻辑在 H5，Native 侧更适合薄的 ViewModel + Repo，而不是把容器做成重型架构。

**面试一句话**：「MVVM 的核心不是多一个 ViewModel 类，而是把展示逻辑和状态从 View 里搬出来，让 View 只渲染一份状态。和 MVC 比它解决 Massive VC，和 MVP 比少写 View 协议，和 VIPER / TCA 比更轻；代价是 ViewModel 容易变胖，所以要用 Repo 分层、错误归一和协议注入把边界守住。」

---

## 3. Swift Concurrency：actor / async-await
- **actor**：隔离内部状态，保证同一时刻只有一个任务访问，从语言层面消除数据竞争；
- **async/await**：线性可读的异步代码，结构化并发能让取消向子任务传播；
- 与 NSLock 的区别：actor 编译期检查、不会忘解锁/死锁；NSLock 手动管理易错。

**真实佐证**：[BearHttpServer](../../../BearHttpServer/) 用 `actor` 管理连接状态与空闲超时（`IdleTimeoutGuard`、`HandlerResponseOnce`、`HTTPDateFormatter`），完成过 NSLock → actor 重构。

**面试一句话**：见 [BearHttpServer 相关条目](../简历条目-详细内容速查.md)。

**详情（面试官追问时这样展开）**：

- **actor 怎么解决数据竞争**：把连接表、共享计数等可变状态放进 `actor`，外部只能 `await` 访问，编译器保证串行执行，从语言层面消除数据竞争；相比 NSLock 不会出现「忘记解锁」或加锁顺序导致的死锁。
- **async/await 的价值**：异步代码写成线性顺序，可读性好；结构化并发下父任务取消会传播到子任务，配合取消处理器统一清理 socket / timer 资源。
- **NSLock → actor 重构怎么保证不回归**：先把受锁保护的状态收拢进 actor，再逐个把同步调用点改成 `await`，最后用并发场景测试（多任务同时读写同一状态）验证无竞态；依赖完整的 Swift Testing 用例集守住行为不变。

**BearHttpServer 的并发治理怎么落地**：actor 只解决数据竞争，可靠性还要靠资源与超时兜底——

- **只把共享状态放进 actor**：连接表、在途请求、空闲计数这类真正共享的可变状态才隔离；耗时的 socket I/O 留在 actor 外，否则单个 actor 的串行化会把吞吐压死——不是把所有代码塞进 actor 就叫并发治理；
- **背压 + 资源上限**：流式请求 / 响应用 `AsyncStream` 做背压，消费者慢时不无限堆积；再设最大连接数、空闲超时、handler 超时返回 504，防止资源耗尽；
- **优雅关闭三阶段**：先停止接入新连接 → 释放空闲连接 → 等在途请求完成，不丢在途请求也不截断响应；
- **取舍**：actor 串行化让吞吐上限受单个 actor 约束，所以粒度要收在共享状态上，I/O 并发交给 Task；
- **怎么验证**：Swift Testing 累计 92 个用例守住行为，CI 跑 `swift test` 与 `xcodebuild`；并发场景测试确认多任务读写同一状态无竞态。

**面试一句话**：「把锁的正确性交给语言层，actor 消除死锁和忘解锁；可靠性再用超时和资源上限兜住，优雅关闭分三阶段不丢在途请求。」

**NSLock 什么时候仍然合适**：

actor 是默认选择，但 NSLock 在这些场景更直接：

- **同步上下文不能 `await`**：ObjC / C 回调、必须同步返回的属性或协议方法，没法把调用点改成 `await`，用 NSLock 保护临界区最实用；
- **临界区极短且纯 CPU**：计数器、布尔开关、小型缓存的读写，只有几行代码不涉及挂起，锁的开销比切到 actor 更低；
- **与 OC / C 层共享状态**：actor 对 Objective-C 不友好，跨语言边界的可变状态用锁更稳；
- **需要条件 / 递归语义**：`NSCondition`、`NSConditionLock`、`NSRecursiveLock` 有明确的同步原语，actor 不直接替代；
- **性能热点已测量**：确认 actor hop 是瓶颈，且临界区可控时，用细粒度锁更合适。

**边界**：锁内不要做 `await`、网络 / 磁盘 IO 或外部回调；用 `defer { unlock() }` 保证异常路径释放；多把锁固定加序，避免死锁。如果状态跨越多个异步步骤，优先 actor，不要为了「快」把锁链路拉长。

### 3.1 Task 是什么，和 Swift Concurrency 什么关系
**一句话**：`async` 函数定义「能怎么异步」，`Task` 决定「什么时候、在哪个隔离域里跑」。`Task` 是一段异步工作的**句柄 + 调度单元**，不是线程。

**它到底是什么**：
- `Task { ... }` 从同步上下文启动一段异步工作，返回 `Task<Success, Failure>` 句柄；
- 句柄可以 `await task.value` 取结果、`try await task.result` 拿 `Result`、`task.cancel()` 请求取消；
- 具体跑在哪个线程由 runtime 的 cooperative thread pool 决定，**不保证主线程**；碰 UI 要 `@MainActor`。

**和 Swift Concurrency 的关系**：

| 概念 | 角色 |
|---|---|
| `async` / `await` | 语法层：把异步代码写成顺序 |
| `Task` | 入口 / 句柄：从同步世界启动异步工作，并管理它的生命周期 |
| `actor` | 隔离层：保护共享可变状态 |
| `async let` / `TaskGroup` | 结构化并发：父子任务自动等待、取消传播 |
| `AsyncSequence` | 异步数据流 |
| `Sendable` | 跨隔离域传递时的安全检查 |

**结构化 vs 非结构化**：
- `async let`、`withTaskGroup` 是**结构化**：父任务会等子任务，父任务取消会传播给子任务；
- `Task { }` 是**非结构化**：没有父子等待关系，作用域结束不会自动取消，必须自己保存句柄并 `cancel()`；
- `Task.detached` 更彻底：不继承 actor 隔离、优先级、`TaskLocal`，适合确实要脱离当前上下文的后台工作。

**继承规则**：
- `Task { }` 会继承创建时的 actor 隔离、任务优先级和 `TaskLocal` 值；
- `Task.detached { }` 不继承，需要显式指定优先级或 `@MainActor`；
- 在 actor 内创建 `Task { }`，闭包默认继承该 actor 的隔离，可以直接访问 actor 状态。

**取消是协作式的**：
- `cancel()` 只是把任务标记为取消，**不会强杀**；
- 任务内部要检查 `Task.isCancelled` 或 `try Task.checkCancellation()`；
- 阻塞式 API（`sleep`、同步 IO）不会自动被打断，要自己响应取消。

**常见坑**：
- `Task` 不 `await` 也会跑，生命周期不受作用域约束；不保存句柄就永远取消不了；
- 在 `Task` 里直接改 UI 可能不在主线程，必须 `@MainActor`；
- `Task.detached` 里访问 actor 状态要 `await`，不能假设继承隔离；
- SwiftUI 的 `.task` 会随视图消失自动取消；自己写的 `Task { }` 不会。

**面试一句话**：「Task 是 Swift Concurrency 的调度入口和句柄，不是线程。async 函数只是定义异步能力，真正跑起来要靠 Task；Task {} 是非结构化的，不继承父子等待关系，必须自己保存句柄、自己取消；结构化并发用 async let / TaskGroup，取消会传播。取消是协作式的，任务内部要主动检查。」

### 3.2 `Task.yield()` 的作用与调度边界
**一句话**：`await Task.yield()` 制造一个**显式挂起点**，告诉执行器「我愿意让出，别的任务可以先跑」；它**不切线程、不省 CPU、不保证公平轮转**，只是给调度器一个建议。

**它解决什么问题**：Swift 的 `await` 是「可能挂起」标记，不是「必定挂起」——被调 async 函数内部若没有任何真正未完成的挂起点，会同步跑完，调用方拿不到控制权。`Task.yield()` 就是人为造一个挂起点。典型场景：在 `@MainActor` 的长循环里周期性让出，让 UI 和其他任务有机会插入。

**调用方示例（在 MainActor 上让 UI 有机会刷新）**：

```swift
@MainActor
func updateProgress() async {
    for i in 1...100 {
        progress = Double(i) / 100.0
        await Task.yield()   // 让出 MainActor 执行权，UI 有机会渲染
    }
}

Button("开始") {
    Task { await updateProgress() }
}
```

`yield` 只是「让出机会」，**不保证 UI 一定渲染**；要明确延迟用 `try await Task.sleep(for:)`。

**多次 yield 会怎样**：效果不叠加、不保证公平。Apple 文档明确——若当前任务优先级最高，执行器可能立刻恢复它，所以 yield **不保证避免资源饥饿**。紧密循环里每次都 yield 还会累积「挂起 + 重新调度」的开销，反而降低吞吐；推荐做法是长任务里**每 N 次迭代 yield 一次**（如每 1000 个元素），给其他任务「周期性呼吸」。

**打印顺序（面试爱追问）**：

| 维度 | 结论 |
|---|---|
| 单任务内循环 | `process 1 → 2 → 3` 确定——`for` 顺序执行，yield 不重排本任务语句 |
| 与调用方代码 | `Task { }` 闭包异步投递、不同步执行，调用方 `print` 通常先输出 |
| 多个并发任务 | 交错顺序**不确定**，yield 只提供机会，不保证严格交替 |
| 多次 yield | 若没有其他任务等待，调度器可能立刻恢复当前任务，看起来像「没让出」 |

```swift
func processItems(_ items: [Int]) async {
    for item in items {
        print("process \(item)")
        await Task.yield()
    }
}

Task { await processItems([1, 2, 3]) }
print("caller after Task")   // 通常先打印
// 典型输出：caller after Task / process 1 / process 2 / process 3（不保证固定）
```

**`await processItems(...)` 下一行何时打印**：总是在 `processItems` 返回之后，但「返回」的时机不确定——若内部 yield 后被立即恢复，看起来像同步跑完，下一行紧跟最后一条打印；若有其他任务竞争，下一行会被推迟，中间可能插入别的任务输出。需要确定性顺序时用 `Task.sleep` 或 actor / 串行队列显式序列化，不要依赖 yield。

**常见坑**：
- 靠「多 yield 几次」强制 UI 刷新或保证其他任务先跑——不保证，用 `Task.sleep` 或显式同步；
- 以为 yield 能省 CPU——循环还在快速重排，要降 CPU 用非零 `Task.sleep` 或等取消信号；
- 把 yield 当「切到后台线程」——切线程用 `Task.detached` 或独立 actor。

**面试一句话**：「`Task.yield()` 是轻量的异步让出原语，制造挂起点让调用方先继续；它不切线程、不省 CPU、不保证公平，多次 yield 也不叠加效果。我在 MainActor 的长循环里周期性 yield 给 UI 喘息，但要把 UI 刷新或执行顺序做成确定的，用 sleep 或显式序列化。」

---

## 4. 网络层架构

**分层选型**：业务 API 入口（`APIService` + `BaseAPIRepo / Request / Response`，统一错误码与提示映射）→ 传输实现（`URLSession` 系统栈，或 `Network.framework` 精细控制）→ 自研协议栈（[BearHttpServer](../../../BearHttpServer/)，本地 / 局域网服务端场景）。数据持久化与多线程不在本章展开，见 [数据存储与弱网通信.md](数据存储与弱网通信.md) §1。

- **URLSession**：系统网络栈，适合常规 HTTPS 请求，复用代理与证书策略；
- **Network.framework / NWListener**：更细的连接控制与 TLS 配置，适合自己实现协议的服务端场景；
- **HTTP/1.1 实现**：[BearHttpServer](../../../BearHttpServer/) 从零实现——keep-alive、Content-Length、chunked 编解码、`Expect: 100-continue`、HEAD 无 body；

**面试一句话**：见 [人寿App实践.md](人寿App实践.md) §1。

**详情（面试官追问时这样展开）**：

- **keep-alive 怎么维持**：HTTP/1.1 默认复用 TCP 连接，响应必须给出确切的 `Content-Length` 或用 chunked 分帧，客户端才能知道一条消息在哪里结束、下一条从哪里开始；空闲超过阈值主动关闭，避免连接表被占满。
- **chunked 编解码怎么实现**：发送端把 body 切成块，每块是「十六进制长度 + CRLF + 数据 + CRLF」，用 `0\r\n\r\n` 收尾；接收端用状态机解析长度和数据，边读边吐给上层，关掉 chunked 后校验 trailer 是否完整，防止畸形输入导致死等。
- **`Expect: 100-continue` 解决什么**：大 body 上传前先发一个只带 header 的请求，服务端回 100 再发正文；服务端若因鉴权/容量直接拒绝就不用传大文件，节省带宽。
- **HTTP/1.0 与 HEAD 怎么处理**：HTTP/1.0 不支持 chunked，流式响应先收集成 `Data` 再用 `Content-Length` 一次发出；HEAD 与 1xx/204/304 按「只给元信息、不给 body」处理，不消费 `bodyStream`、不发任何块。实现见 [BearHttpServer/docs/streaming.md](../../../BearHttpServer/docs/streaming.md)「响应侧：边产边发」。
- **响应头 CR/LF 注入怎么防**：在头字段写入和序列化两处都过滤换行符，避免通过 header 值注入伪造响应/拆分报文；`Content-Length` 与 `Transfer-Encoding` 并存直接 400，防请求走私。见 [comparison-and-roadmap.md](../../../BearHttpServer/docs/comparison-and-roadmap.md) 第 3 节。



---

## 5. 从现有 App 提取通用能力：多 App 共享架构准备方案
> 定位：面向「已有 App 上线、要再启动新 App」的场景，整理如何用差异度筛选可复用资产、让 AI 做结构分析而由工程师做边界决策。以下为通用方法论（已脱敏，不指向任何具体公司或内部项目），与本文 §1 协议化 TDD、[模块化与组件分发](模块化与组件分发.md) §1、§2 一脉相承。

### 5.1 核心判断：按「差异度」而非「相似度」筛选
共享包只应纳入**尚未分化**的代码。两个 App 都有同名功能，不代表它是同一个组件；一旦实现已产生显著差异，强行抽取只会造出塞满配置开关的「伪通用组件」。

- **经验阈值**：跨 App 差异度 **< 15%** 的模块是抽取候选；**> 40%** 的大概率是「看起来像、实际业务不同」，留在各自 App 内。
- **三类代码先拆开**：基础组件（网络、存储、日志、埋点、图片加载）、功能组件（登录、支付、订单等）、UI 组件（按钮、弹窗、列表）；先分基础 / 功能 / UI，再筛掉纯业务代码，保留可共享的中间层。
- **候选清单字段**：每个候选标注「预估复用 App 数 / 当前差异度 / 依赖复杂度」，按收益与成本排序，而不是凭直觉挑。

### 5.2 AI 与工程师的分工：AI 做结构分析，人做边界决策
| 环节 | AI 能做什么 | 工程师必须做什么 |
| --- | --- | --- |
| 代码克隆检测 | 用语义相似度找出跨 App 重复逻辑，比结构哈希更准 | 判断「相似」是偶然还是真正的共享意图 |
| 依赖关系梳理 | 从调用图、schema 提取模块间耦合 | 区分「历史遗留的耦合」与「架构上应保留的耦合」 |
| 候选边界生成 | 按命名语义、调用频率、数据归属提出分组建议 | 结合领域知识确认边界是否合理 |
| 抽象策略草拟 | 分析差异点，提出参数化 / 配置化方案 | 决定抽象粒度、命名、哪些差异保留为变体 |

**关键约束**：LLM 擅长利用语义标识符（服务名、表名等）理解领域职责，但对「**观察到的依赖**」和「**期望的架构亲和性**」区分能力有限——AI 输出的分组建议必须经架构师审核，不能直接采纳。

### 5.3 四层结构：把「变」与「不变」隔离开
| 层 | 内容 | 形态与原则 |
| --- | --- | --- |
| **1. 基础公用库** | 网络、存储、日志、埋点、图片、权限、工具 | 与业务完全无关；私有包源统一分发，稳定后极少变更，所有 App 强制同版本 |
| **2. 中间层通用组件** | 登录态、通用列表 / 表单容器、路由、错误兜底、主题 | 只纳入「尚未分化」的能力；差异通过**参数 / 接口注入**，不在组件内部写 `if (appType == ...)`；流程骨架可共享、步骤实现可插拔 |
| **3. 适配层** | 定义抽象协议（如认证 / 支付能力协议），各 App 在初始化时注册实现 | **防止通用层被个性化需求腐蚀的关键屏障**；通用组件只调用抽象，不依赖任何 App 的具体实现（对应 [组件库与 SDK](组件库与SDK.md) §5.7 协议注入与 [软件开发通识](软件开发通识.md) §4 DI/DIP） |
| **4. App 业务包** | 各 App 独有的业务、页面、资源、配置 | 只依赖下层，不被下层依赖 |

### 5.4 分阶段准备（约 6–8 周，可裁剪）
| 阶段 | 动作 | 产出 |
| --- | --- | --- |
| **0. 数据准备**（1–2 周） | 导出各 App 仓库结构、模块依赖图与 schema；标注基础 / 功能 / UI / 业务归属；列清新 App 功能清单 | 可扫描的资产底账 |
| **1. AI 辅助候选识别**（1 周） | 用代码克隆检测扫描现有 App 之间、以及与新 App 清单的重叠；让 LLM 按三类归档并给抽取优先级 | 带差异度评分的候选清单 |
| **2. 人工评审与边界确认**（1 周） | 逐项判断差异是「配置能解决」还是「本质不同业务」；为确认抽取的组件定义契约（输入 / 输出 / 依赖的抽象接口 / 允许的变体范围） | 轻量组件规格（每个组件一页） |
| **3. 试点抽取与验证**（2–3 周） | 选 2–3 个差异度最低、依赖最少的组件（通常是基础库或错误兜底页），发到私有包源，在现有 App 的一个分支接入验证；用 AI 辅助生成适配层接口桩与注册代码 | 可运行共享包 + 接入指南 + 踩坑记录 |
| **4. 规模化与 CI 治理**（持续） | 共享包版本发布与变更日志规范；CI 加「差异度监控」，发现某 App 绕过抽象直接改实现即告警；新 App 默认从共享包组装基础层与中间层 | 可持续演进的共享体系 |

### 5.5 四个常见坑与度量指标
1. **把「相似」当「相同」**：两个 App 都有「订单列表」，但排序与分组逻辑完全不同，应保留两份实现。经验信号：抽象后配置项超过 5 个，或组件内出现超过 3 处 `if (appType == ...)`，说明抽取错了。
2. **通用层被业务需求倒逼膨胀**：某 App 要加一个专属登录步骤，不应直接改共享登录组件（会让其他 App 被迫带上无用代码）；共享组件暴露扩展插槽，由该 App 在业务包实现并经适配层注入。
3. **AI 生成的抽象缺乏领域语义**：结构几乎一样的代码可能业务含义不同（如「用户头像」与「商品缩略图」）。评审 AI 建议时优先看**命名语义与业务归属**，而非代码相似度。
4. **没有度量复用效果**：启动时就定义指标——新 App 开发中「共享包组装」vs「新写代码」比例、共享组件缺陷率、跨 App 升级共享包的平均耗时。没有度量就无法判断架构项目是否真的产生价值。

### 5.6 面试怎么讲与起步建议
**面试一句话**：「抽取通用能力不是按相似度合并代码，而是按差异度筛出尚未分化的部分；AI 负责语义克隆检测、依赖梳理和候选生成，边界与抽象粒度由人拍板；用「基础库 / 中间层 / 适配层 / App 业务包」四层把变与不变隔开，适配层用协议注入承接差异，先用 2–3 个低差异组件试点并度量复用收益，再规模化。」

**起步建议（资源有限时只做一件事）**：选一个目标新 App 的 MVP 功能清单，用 AI 扫描现有 App 中与清单重叠的模块，挑差异度最低的 3 个做成共享包并在新 App 试用；用一次真实复用验证分层是否成立，再逐步扩展。

**与简历条目的对应**：适配层与协议注入见 [组件库与 SDK](组件库与SDK.md) §5.7；通用组件的可测性见本文 §1 协议化 TDD；私有包分发与版本兼容见 [模块化与组件分发](模块化与组件分发.md) §1、§2；「依赖方向倒置」的通识见 [软件开发通识](软件开发通识.md) §4。

---

## 6. 相关

- [模块化与组件分发](模块化与组件分发.md)：Framework / XCFramework、二进制交付、SwiftPM 与私有 Pod
- [数据存储与弱网通信](数据存储与弱网通信.md)：SQLite3 / WAL、即时通讯与弱网可用性、行情推送
- [UI 适配与性能实践](UI适配与性能实践.md)：多语言适配、曲线图表、UI 性能
- [软件开发通识](软件开发通识.md)：依赖注入与依赖倒置
- [简历条目-详细内容速查](../简历条目-详细内容速查.md)
