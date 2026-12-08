# iOS 架构与工程实践（脱敏版）

> 说明：本文件补齐简历「核心能力与技能」里偏架构/工程化的术语，给出**面试能展开的定义 + 真实项目佐证**，已脱敏。
> 配合 [简历条目-详细内容速查.md](../简历条目-详细内容速查.md) 使用。
> 佐证来自本人开源项目：`demo-flutter`、`BearHttpServer`（可直接引用）。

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

### 高频追问

- **Q：为什么不用单例直接测？** A：协议让依赖可替换，测试不用起真实网络，速度稳定、场景可控。
- **Q：TDD 真的先写测试吗？** A：核心路径先写断言再实现；探索性 UI 偶尔先跑通再补测试，但边界条件（重试、续传、错误分类）一定先写测试。

---

## 2. MVVM 与分层架构

- **MVVM**：Model（数据/业务）— View（UI）— ViewModel（状态与逻辑）。View 只依赖 ViewModel 输出的状态，不直接操作 Model。
- **分层**：`Repo / Request / Response` 三层——Repo 负责数据聚合与来源选择（本地/网络），Request 描述请求参数，Response 描述返回结构；上层统一错误码与提示映射。
- **真实佐证**：[demo-flutter](../../../demo-flutter/) 的 `ApiConfigStore`（数据层）与 UI 分离；`error_boundary.dart` 的 `FailureClassifier` 是独立的错误映射层。之前金融 App 的 `APIService + BaseAPIRepo/Request/Response` 覆盖了 20+ 业务接口。

**面试一句话**：「MVVM 解决 UI 与业务逻辑解耦，Repo/Request/Response 分层让数据来源与错误映射可统一治理——AI 客户端里我把错误分类抽成独立层，就是同样的思路。」

---

## 3. 模块化：Framework / XCFramework / XCFramework 打包

- **Framework**：把代码、资源、头文件打包成可复用二进制库；
- **XCFramework**：Apple 推出的多平台/多架构统一分发格式，一个包同时支持 iOS 设备、模拟器、macOS 等，避免分别维护 `.framework`；
- **SWIFTPM**：Swift Package Manager，声明式依赖与构建，比 CocoaPods 更轻、与 Swift 生态原生集成。

**真实佐证**：[BearHttpServer](../../../BearHttpServer/) 同时提供 SwiftPM 集成与 Xcode framework 构建（CI 里两条 job：SwiftPM build/test + xcodebuild framework build），可选模块 `BearHttpServerRouting` 按需集成。

**面试一句话**：「Framework 是复用单元，XCFramework 解决多架构分发，SwiftPM 管依赖；我开源项目里同时提供 SwiftPM 与 framework 两种接入方式，可选路由模块按需引入。」

---

## 4. Swift Concurrency：actor / async-await

- **actor**：隔离内部状态，保证同一时刻只有一个任务访问，从语言层面消除数据竞争；
- **async/await**：线性可读的异步代码，结构化并发能让取消向子任务传播；
- 与 NSLock 的区别：actor 编译期检查、不会忘解锁/死锁；NSLock 手动管理易错。

**真实佐证**：[BearHttpServer](../../../BearHttpServer/) 用 `actor` 管理连接状态与空闲超时（`IdleTimeoutGuard`、`HandlerResponseOnce`、`HTTPDateFormatter`），完成过 NSLock → actor 重构。

**面试一句话**：见 [面试题库 B1](../../jobs/面试题库-中英双语.md) 与 [BearHttpServer 相关条目](../简历条目-详细内容速查.md)。

---

## 5. UI 与性能：Core Animation / Auto Layout / Modifier / 预加载预渲染

- **Core Animation**：图层动画与渲染，关键点是只在必要时触发 commit、避免离屏渲染；
- **Auto Layout**：约束布局，复杂界面注意约束数量与 `intrinsicContentSize`；
- **SwiftUI Modifier**：视图修饰器，注意 modifier 顺序影响布局与身份（identity）；
- **预加载 / 预渲染**：提前准备下一屏数据与视图，减少首次展示延迟；
- **首屏持久化**：冷启动先读本地快照渲染，再网络校正——见 [早期项目经历](早期项目经历.md) §2。

**面试一句话**：「性能治理的抓手是：首屏用持久化快照消除空白，滚动场景用懒加载 + 预加载平衡流畅度与内存，动画避免离屏渲染。AI 客户端的首 Token 延迟优化是同一套思路。」

---

## 6. 网络与数据：URLSession / NWListener / HTTP/1.1 / CoreData

- **URLSession**：系统网络栈，适合常规 HTTPS 请求，复用代理与证书策略；
- **Network.framework / NWListener**：更细的连接控制与 TLS 配置，适合自己实现协议的服务端场景；
- **HTTP/1.1 实现**：[BearHttpServer](../../../BearHttpServer/) 从零实现——keep-alive、Content-Length、chunked 编解码、`Expect: 100-continue`、HEAD 无 body；
- **SQLite / CoreData 多线程与迁移**：读写队列分离 / WAL 模式，CoreData 用 `viewContext` 主线程读 + `performBackgroundTask` 后台写，通过 `objectID` 跨上下文；轻量迁移处理加字段，复杂变更用 MappingModel。

**面试一句话**：见 [面试题库 B4](../../jobs/面试题库-中英双语.md) 与 [Hybrid与网络层](Hybrid与网络层.md) §4。

---

## 7. 工程化：CocoaPods / 私有 Pod / Git Hooks / SwiftPM / CI / SwiftLint

- **CocoaPods / 私有 Pod**：组件通过私有 Spec 仓库分发，业务侧声明依赖版本即可接入；
- **Git Hooks**：`pre-commit` / `commit-msg` 做提交门禁；
- **SwiftPM / GitHub Actions CI**：依赖管理与自动化验证，[BearHttpServer](../../../BearHttpServer/) 的 CI 跑 `swift test` + `xcodebuild`；
- **Swift Testing**：Apple 的新测试框架，`@Test` + `#expect`，替代 XCTest；[BearHttpServer](../../../BearHttpServer/) 有 92 个用例；
- **SwiftLint**：静态代码规范检查，纳入 CI 门禁。

**面试一句话**：「组件化靠语义化版本 + 门禁 + 一键发布，质量靠单测 + CI + 规范检查——AI 辅助产出也必须过同一套门禁，不因其来自 AI 就降低标准。」

---

## 8. 其他技术栈（知道即可，不主动展开）

| 术语 | 一句话定位 | 佐证 |
|---|---|---|
| Objective-C | 老代码维护与runtime 特性，与 Swift 混编 | 早期项目与组件库 |
| JavaScript / TypeScript | Hybrid 桥接层与 H5 模块 | [Hybrid与网络层](Hybrid与网络层.md) §1 |
| Python（脚本） | 构建/发布脚本、AI 辅助工具链 | 工程化实践 |
| 微信小程序 | 独立交付商家售后与工具类小程序 | [早期项目经历](早期项目经历.md) §5 |
| AVFoundation / PDFKit | 扫码、PDF 预览 | [组件库与SDK](组件库与SDK.md) §2 |

---

## 相关

- [简历条目-详细内容速查](../简历条目-详细内容速查.md)
- [面试题库](../../jobs/面试题库-中英双语.md)
