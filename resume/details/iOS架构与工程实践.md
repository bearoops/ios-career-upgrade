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
- **真实佐证**：[demo-flutter](../../../demo-flutter/) 的 `ApiConfigStore`（数据层）与 UI 分离；`error_boundary.dart` 的 `FailureClassifier` 是独立的错误映射层。人寿 App 的 `APIService + BaseAPIRepo/Request/Response` 覆盖了 20+ 业务接口。

**面试一句话**：「MVVM 解决 UI 与业务逻辑解耦，Repo/Request/Response 分层让数据来源与错误映射可统一治理——AI 客户端里我把错误分类抽成独立层，就是同样的思路。」

**详情（面试官追问时这样展开）**：

- **MVVM 的数据流怎么走**：View 只渲染 ViewModel 输出的状态，用户操作 → ViewModel 方法 → 更新状态 → View 重绘；View 不直接改 Model，状态单向流动，出问题时只要看 ViewModel 输出。
- **Repo 怎么选数据源**：接口先读本地（快照 / DB）立即返回，同时发网络请求，成功后写回并刷新；失败时由错误分类决定是否用缓存兜底。上层只认 Repo，不关心数据来自本地还是网络。
- **错误映射层为什么独立**：`FailureClassifier` 把各种异常归一成内部错误枚举，UI 只对枚举决定「重试 / 降级 / 提示」；新增错误类型只改分类器，不散落到每个页面，避免每个页面重复写 `if (error.code == ...)`。
- **上下文预算裁剪与 Token 落盘怎么讲**：模型无状态，请求体要带 system + 历史 + 当前问题；历史增长就按字符预算裁剪——Demo 用 `lib/chat_context.dart`，6000 字符预算、始终保留 system、清洗续传状态前缀。真实 API 在末帧返回 usage 时随消息落盘；Mock 用字符数近似并标「≈」，不把估算冒充真实计量。见 [面试题库 A5/A6](../../jobs/面试题库-中英双语.md) 与 [待办问题清单](../../../demo-flutter/dev-docs/待办问题清单.md) P0-1。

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

### 2.2 人寿 App 的网络层（APIService + 三层抽象）

（这属于人寿 App，不是 Hybrid 桥接。）

- 单一 `APIService` 请求入口；
- `BaseAPIRepo` / `Request` / `Response` 三层抽象；
- 统一错误码与提示映射，覆盖 20+ 业务接口；
- 与证书、加密链路组合成端到端安全方案。

**详情（面试官追问时这样展开）**：
- **三层各自干什么**：`Request` 描述入参、签名规则和加解密开关；`Response` 描述返回字段映射和业务错误码；`BaseAPIRepo` 负责选数据源（先本地快照后网络）、组装 Request、把 Response 转成业务模型并统一抛错。业务 ViewModel 只调 Repo 方法，不直接碰网络。
- **统一错误码怎么映射**：网络层把 HTTP 状态、业务 code、加解密失败统一归一成内部错误枚举，上层只 switch 枚举决定「重试 / 跳登录 / 弹提示 / 用缓存兜底」；新增接口自动继承这套映射，不用各页面重复写判断。
- **20+ 接口怎么保持不失控**：接口定义用模板/协议统一生成，新增接口只需补 Request/Response 模型；「全链路加密」由统一入口兜底，所以接口数量增长不会带来加密遗漏的审查负担。
- **并发与优先级怎么做**：请求入口先过 actor 实现的并发限制器（默认 4 个许可），满额时按 priority 排序、同优先级按到达顺序 FIFO 等待；释放许可时直接交给下一个等待者，不回池再抢，避免高优请求饿死。
- **重试策略怎么定**：只对瞬时错误重试——超时、连接丢失、无网络、DNS/连不上主机等 URL 错误，以及 429 / 5xx；401/403/400 直接失败。退避是 `0.5 × 2^n` 上限 8s，再加最多 20% 随机抖动；按接口设置超时（普通 12s，长任务 60/120s）。
- **登录态超时怎么算**：用 1 秒定时器累计活跃时长，进后台记时间戳、回前台把后台秒数补进计数；超过 15 分钟无操作就登出并弹提示。这样后台停留不会被误记为活跃，也不会因切后台绕过超时。

---

## 3. 模块化：Framework / XCFramework / XCFramework 打包

- **Framework**：把代码、资源、头文件打包成可复用二进制库；
- **XCFramework**：Apple 推出的多平台/多架构统一分发格式，一个包同时支持 iOS 设备、模拟器、macOS 等，避免分别维护 `.framework`；
- **SWIFTPM**：Swift Package Manager，声明式依赖与构建，比 CocoaPods 更轻、与 Swift 生态原生集成。

**真实佐证**：[BearHttpServer](../../../BearHttpServer/) 同时提供 SwiftPM 集成与 Xcode framework 构建（CI 里两条 job：SwiftPM build/test + xcodebuild framework build），可选模块 `BearHttpServerRouting` 按需集成。

**面试一句话**：「Framework 是复用单元，XCFramework 解决多架构分发，SwiftPM 管依赖；我开源项目里同时提供 SwiftPM 与 framework 两种接入方式，可选路由模块按需引入。」

**详情（面试官追问时这样展开）**：

- **为什么需要 XCFramework**：传统 `.framework` 要把设备版和模拟器版合并成 fat binary，苹果芯片模拟器架构加入后容易冲突、且无法同时分发 macOS；XCFramework 把多个平台的二进制打在一个包里，Xcode 按目标自动选切片，不再手动合并。
- **SwiftPM 接入怎么用**：`Package.swift` 声明 target、product 和依赖版本，业务在 `Package.resolved` 锁定版本；CI 直接 `swift build` / `swift test`，不依赖本地 CocoaPods 环境。
- **可选模块怎么隔离**：核心库保持零依赖，`BearHttpServerRouting` 作为独立 product / target，业务按需声明依赖；不使用路由的项目不会把这部分代码链进来。

### 3.1 静态库与动态库：`.a` / static framework / dynamic framework

**先分清两个维度**：Framework 是「打包形式」，静态 / 动态是「链接方式」。`.framework` 既可以是静态库也可以是动态库；`.xcframework` 只是多平台分发容器，里面装的是静态还是动态，取决于构建时的 `MACH_O_TYPE`。

| 维度 | 静态库（static） | 动态库（dynamic） |
|---|---|---|
| 常见形态 | `.a`、static `.framework` | `.dylib`、dynamic `.framework` |
| 链接时机 | 编译链接期把代码复制进可执行文件 | 运行时由 dyld 加载并绑定符号 |
| 包体积 | 每个引用它的 target 各存一份，App + Extension 会重复 | 合理配置嵌入位置时，多个 target 可共享同一份 |
| 启动开销 | 不增加 dyld 加载项，启动略快 | 增加 dyld 加载与符号绑定，启动略慢 |
| 资源 | 需要单独的资源 bundle | framework 内可自带资源 |
| 上架 / 运行 | 不参与 Embed & Sign | 必须 Embed & Sign，否则真机启动报 dyld 错误 |
| 符号冲突 | 多个静态库带同一符号会 duplicate symbol | 符号在运行时解析，冲突表现不同 |

#### 内容结构

**`.a`：只是一个 object 归档**

```text
libMySDK.a
└── (ar archive)
    ├── MySDK.o
    ├── Network.o
    └── ...
```

没有头文件、没有 `Info.plist`、没有签名；头文件要单独提供，链接时靠 `-I` / `-L` / `-l` 指定。

**static `.framework`：归档 + 头文件 + modulemap**

```text
MySDK.framework/
├── MySDK                  # Mach-O static archive（MACH_O_TYPE=staticlib）
├── Headers/               # 公开头文件（ObjC）
│   └── MySDK.h
├── Modules/
│   └── MySDK.modulemap
├── Info.plist
└── Resources/             # 可选；静态库资源通常要额外 bundle 或 copy 脚本
```

Swift 还会带 `Modules/MySDK.swiftmodule/`（`arm64.swiftmodule`、`.swiftinterface`、`.swiftdoc`），所以业务侧能直接 `import MySDK`。

**dynamic `.framework`：动态库 + 头文件 + 签名**

```text
MySDK.framework/
├── MySDK                  # Mach-O dynamic library（MH_DYLIB）
├── Headers/
├── Modules/
├── Info.plist
├── Resources/             # Assets.car、bundle 等随 framework 一起走
├── _CodeSignature/        # 签名
└── PkgInfo
```

动态库的 install name 通常是 `@rpath/MySDK.framework/MySDK`，App 要把它放进 `Frameworks/` 并 Embed & Sign。

**`.xcframework`：只是切片容器**

```text
MySDK.xcframework/
├── Info.plist             # AvailableLibraries：平台、架构、切片路径
├── ios-arm64/MySDK.framework
├── ios-arm64_x86_64-simulator/MySDK.framework
└── macos-arm64_x86_64/MySDK.framework
```

每个切片自己是静态还是动态，取决于构建参数；XCFramework 只负责让 Xcode 按目标选对切片，不改变链接方式。

**这两个 `MySDK` 内部到底是什么**：

| | static `MySDK` | dynamic `MySDK` |
|---|---|---|
| 文件类型 | Unix **ar 归档**（magic `!<arch>`），不是 Mach-O 镜像 | 单个 **Mach-O 动态库**（`MH_DYLIB`） |
| 里面装什么 | 多个 `.o` 目标文件，每个是 `MH_OBJECT` | 一个完整的可加载镜像：代码段、数据段、符号、签名 |
| 链接方式 | 链接器按归档的符号索引，只抽出被引用到的 `.o`，合并进 App 可执行文件 | dyld 在启动时映射进进程，按 `LC_LOAD_DYLIB` 解析依赖 |
| 关键结构 | ar header + 符号索引（ranlib）+ 各 `.o` 的 section / relocation / symtab | load commands + sections + export trie + code signature |
| 签名 | 没有独立签名，最终随 App 一起签 | 独立签名（`LC_CODE_SIGNATURE` + `_CodeSignature/`） |

**静态 `MySDK` 展开看**：`ar -t` 列出的每一项都是一个 `.o`；每个 `.o` 是 `MH_OBJECT`，包含 `__TEXT,__text` 代码、`__DATA,__data` 数据、重定位表和符号表。归档本身还带一份符号索引，链接器靠它判断「哪个符号在哪个 `.o` 里」，只把用到的成员抽出来——所以静态库不是「整个塞进 App」，而是按需抽取。`-all_load` / `-force_load` 会改变这个抽取行为。

**动态 `MySDK` 展开看**：它是一个 `MH_DYLIB`，load commands 里关键有：
- `LC_ID_DYLIB`：install name（如 `@rpath/MySDK.framework/MySDK`）与版本；
- `LC_LOAD_DYLIB`：依赖的其他动态库；
- `LC_RPATH`：运行时搜索路径；
- `LC_CODE_SIGNATURE`：签名数据的位置。

`__TEXT,__text` 是**主要的机器码段**——C 函数、ObjC 方法实现、Swift 函数体通常都在这里，但它不是「全部代码」：

- 外部调用桩在 `__TEXT,__stubs`，惰性绑定跳板在 `__TEXT,__stub_helper`；
- unwind 信息在 `__TEXT,__unwind_info` / `__eh_frame`；
- 字符串、常量、Swift 元数据分别在 `__TEXT,__cstring`、`__TEXT,__const`、`__TEXT,__swift5_*`；
- 数据侧还有 `__DATA,__got` / `__DATA_CONST,__got` 的符号指针、`__DATA,__la_symbol_ptr` 的惰性指针，以及 ObjC / Swift 元数据；
- 导出符号在 export trie 里。

dyld 启动时映射整个镜像、绑定符号、跑初始化，再交给 App 使用。

**怎么快速判断**：
- `file MySDK.framework/MySDK`：`current ar archive` 是静态，`Mach-O ... dynamically linked shared library` 是动态；
- `ar -t libMySDK.a`：列出归档里的 `.o`；
- `otool -hv`：看 Mach-O header（`MH_DYLIB` 表示动态库）；
- `nm -gU`：看导出符号。

**选型判断**：
- 只被主 App 使用、追求启动速度和集成简单 → **静态**；
- 被 App + Extension / 多个 target 共用 → **动态**，避免每个二进制各拷一份；
- SDK 对外分发 → 静态 framework 接入成本低（业务方不用 Embed & Sign），但要注意 category 的链接参数；动态 framework 要处理签名、嵌入位置和版本兼容；
- SwiftPM 用 `library(type: .static/.dynamic)`；CocoaPods 用 `use_frameworks! :linkage => :static`；Xcode 直接看 `MACH_O_TYPE`（`staticlib` / `dynamiclib`）。

**常见坑**：
- 静态库里的 Objective-C category 默认可能被链接器裁掉，需要 `-ObjC`，必要时 `-all_load` 或 `-force_load`；
- 动态 framework 忘了 Embed & Sign，真机启动直接崩；
- 多个动态 framework 各自带同一份第三方静态库，会出现重复符号或体积膨胀；
- `XCFramework` 不解决静态 / 动态选择，只解决多架构、多平台分发。

**面试一句话**：「Framework 是打包形式，静态 / 动态是链接方式。静态库链接进可执行文件、启动快但多 target 会重复；动态库运行时加载、可共享但增加 dyld 开销且必须 Embed & Sign。选型看使用范围和分发方式，XCFramework 只是多平台容器，不改变链接方式。」

#### 静态库依赖传递：A 依赖 base 时 App 需要什么

**先纠正一个常见误解**：打包静态 `A.framework` 时，**不会把 `base` 的内容复制进 A**。静态库产物是 ar 归档，Xcode 只把 A 自己的 `.o` 打进去，对 `base` 的引用会留成**未定义符号**；`base` 仍然是一个独立的链接依赖。

只有两种情况会把 `base` 的代码并进 A：
- A 是**动态库**，且内部静态链接了 `base`；
- 手工用 `libtool -static` 合并归档，或最终链接时用 `-force_load` 强制装入。

普通静态 framework 不属于这两种。

**只加 `base.h` 会发生什么**：

| 阶段 | 结果 |
|---|---|
| 编译 | 可能过——只要 A 的公开头文件没有暴露 `base` 类型 |
| 链接 | **失败**：`Undefined symbols for architecture arm64`，缺的是 `base` 里的实现 |
| 运行 | 即使侥幸链接过，App 调用 base API 也会缺实现 |

**App 到底需要什么**：

| 场景 | 需要 base 头文件 | 需要 base 二进制 |
|---|---|---|
| A 的公开 API 不暴露 base 类型，A 未合并 base | 不需要 | **需要**（链接） |
| A 的公开 API 暴露了 base 类型（如 `BaseView *`） | **需要** | **需要** |
| A 是动态库，内部静态链接了 base | 视 API 是否暴露 | 不需要（base 已在 A 内） |
| A 静态库用 `libtool` 合并了 base | 视 API 是否暴露 | 不需要，但**不能再链 base**，否则 duplicate symbol |

**正确做法**：

1. App 同时链接 `A.framework` 和 `base.framework`；
2. 只有 App 直接调用 base API，或 A 的公开头文件里出现 base 类型时，才需要把 base 的头文件 / module 暴露给 App；
3. 想让 App 不感知 base：把 A 做成动态库并在内部静态链接 base，或用 `libtool` 合并归档——后者要确保 App 不再单独链接 base。

```bash
# 合并两个静态库（谨慎：合并后 App 不能再单独链接 base）
libtool -static -o AWithBase.a A.a base.a
```

**一句话**：静态库之间不会自动合并依赖。`base.h` 只解决「编译时认识类型」，链接时仍然需要 `base` 的二进制；要么让 App 链接 base，要么把 base 真正并进 A，二者不能混。

#### 四种组合：base 与 A 的动静态组合

先看总表（假设 A 的公开 API 不暴露 base 类型；如果暴露，四种组合都要额外给 App 提供 base 头文件）：

| A | base | base 代码最终在哪 | App 链接 base？ | App 嵌入 base？ | 运行时 |
|---|---|---|---|---|---|
| 静态 | 静态 | App 可执行文件（链接器从 base 归档抽取） | **是** | 否 | 无 dyld，随 App 启动 |
| 动态 | 静态 | **A 的 dylib 内部**（构建 A 时链进去） | 否 | 否（只嵌 A） | dyld 只加载 A |
| 静态 | 动态 | base 的 dylib | **是** | **是** | dyld 加载 base |
| 动态 | 动态 | 各自的 dylib | **是** | **是（A 和 base 都嵌）** | dyld 加载 A 和 base |

**组合 1：A 静态 + base 静态**
- A 的归档里只有 A 的 `.o`，对 base 的引用是未定义符号；
- App 链接时同时给 `A.framework` 和 `base.framework`，链接器按需从 base 归档抽 `.o`；
- 如果 App 自己也用 base，链接的是同一份归档，不会重复；
- 如果 A 事先用 `libtool` 合并了 base，App **不能再链 base**，否则 duplicate symbol。

**组合 2：A 动态 + base 静态**
- 构建 A 时，base 的 `.o` 被链接进 A 的 Mach-O，base 代码成为 A 的一部分；
- App 只需要嵌入并签名 A，**不需要 base 的二进制**；
- 但 base 的符号在 A 里是否可见，取决于导出设置；如果 App 也要直接调 base API，要么 A 通过 umbrella header / modulemap 把 base 重新导出，要么 App 再链一份 base——后者会出现两份 base 代码，ObjC 类会报 `Class ... is implemented in both ...`；
- 头文件仍然按「A 的公开 API 是否暴露 base 类型」决定。

**组合 3：A 静态 + base 动态**
- A 的归档对 base 的引用是未定义符号，最终由 App 链接时解析；
- App 必须同时链接并**嵌入 base.framework**，否则启动时 dyld 找不到镜像；
- base 需要独立签名；A 的代码则进 App 可执行文件，不单独签；
- 如果 App 不直接用 base，只是 A 内部依赖，也仍然要嵌 base——因为 A 是静态的，没有自己的 dylib 去带依赖。

**组合 4：A 动态 + base 动态**
- A 的 dylib 里有 `LC_LOAD_DYLIB` 指向 base，运行时由 dyld 解析；
- App 必须同时嵌入并签名 A 和 base，且两者的 `@rpath` 要能对上；
- base 的版本要满足 A 的兼容要求，升级 base 时要做回归；
- 如果 App 又静态链了一份 base，同样会出现两份实现，不要混。

**最容易踩的坑**：
- A 动态 + base 静态，App 又链 base 静态 → 两份 base，重复类/重复符号；
- A 静态合并了 base，App 又链 base → duplicate symbol；
- A 静态 + base 动态，App 忘了嵌 base → `dyld: Library not loaded`；
- A 动态 + base 动态，只嵌 A 没嵌 base → 同样 dyld 找不到；
- 把「头文件能编译」当成「二进制已满足」，链接/运行才暴露问题。

**选型建议**：
- 想让业务方只感知 A：A 动态 + base 静态，base 不导出；
- App 也要用 base：base 动态，A/base 都嵌；或 base 静态但由 App 统一链接，A 不合并；
- 无论哪种，**同一份 base 只保留一份实现**。

### 3.2 发布包防逆向：剥离局部符号

**先分清剥什么**：

| 符号类型 | 例子 | 发布包怎么处理 |
|---|---|---|
| 局部符号（local） | 内部函数名、静态变量、源文件名 | **剥掉**，这是逆向时最好用的线索 |
| 导出符号（global / external） | 业务方要链接的公开 API | **保留**，剥了业务方链接失败 |
| 调试符号（DWARF） | 行号、变量类型、源码路径 | 先产出 dSYM 归档，再从二进制里剥掉 |

**Xcode 设置**：

| 设置 | 建议值 | 作用 |
|---|---|---|
| `Strip Linked Product`（`COPY_PHASE_STRIP`） | `YES` | 链接后执行 strip |
| `Deployment Postprocessing`（`DEPLOYMENT_POSTPROCESSING`） | `YES` | 允许对安装产物做后处理 |
| `Strip Style`（`STRIP_STYLE`） | framework 用 `Non-Global Symbols`；App 可用 `All Symbols` | 只剥局部，保留导出 |
| `Debug Information Format` | `DWARF with dSYM File` | **先产 dSYM，再剥** |
| `Symbols Hidden by Default`（`GCC_SYMBOLS_PRIVATE_EXTERN`） | `YES` | 默认 hidden，减少导出面 |
| `Optimization Level` | `-O` / `-Osize` | 配合内联，减少可读结构 |

**命令行等价**：

```bash
# 动态 framework：剥局部符号 + 调试符号，保留导出
strip -x -S MySDK.framework/MySDK

# 静态库：不要手工对 .a 做 -x（可能影响归档符号索引）；
# 真正生效的剥离在最终 App 链接阶段，用 Strip Linked Product + Strip Style 统一处理。
# 只想减体积，可以只去调试段：
strip -S libMySDK.a
```

`-x` 去 local symbols，`-S` 去 debug symbols；不要用会把导出符号一起干掉的方式，否则业务方链接时报 undefined symbol。

**静态 / 动态的差别**：
- **动态 framework**：在 framework 自身构建时剥，产物直接分发；剥完仍保留 `LC_ID_DYLIB` 的导出符号；
- **静态 framework / `.a`**：符号最终进入 App 可执行文件，真正生效的剥离在 **App 链接阶段**（`Strip Linked Product` + `Strip Style`），framework 内预先剥调试段只能减小中间产物体积。

**边界（很重要）**：
- **剥符号不等于防逆向**：ObjC 类名 / 方法名在 `__objc_*` 元数据里、Swift 类型名在 `__swift5_*` 里、字符串常量仍在；`nm` 看不到，不代表 `class-dump`、`strings` 看不到。它的价值是提高门槛，不是绝对防护。
- **dSYM 必须归档**：先 `DWARF with dSYM File` 产出 dSYM，再剥二进制；dSYM 不要随包分发，但要上传崩溃平台，否则线上崩溃无法符号化。
- **导出面最小化**：能用 `@_spi`、hidden visibility、`GCC_SYMBOLS_PRIVATE_EXTERN` 收窄的就不导出；导出符号越少，可读的 API 面越小。
- **动态库能不能不签名**：模拟器 / 本地调试可以 `CODE_SIGNING_ALLOWED=NO`；真机和分发不行——嵌入的 dynamic framework 必须签名。最稳的做法是 Embed 阶段用宿主 App 的 identity 重签（Code Sign On Copy），或分发前用同一证书预签；静态库不单独签名，随 App 一起签。

**面试一句话**：「发布包剥的是局部符号和调试符号，导出符号必须留着。顺序是先产 dSYM 再 strip，动态 framework 在自身构建时剥，静态库在最终 App 链接时剥。要清楚它只是提高逆向门槛——ObjC/Swift 元数据和字符串还在，不能当成绝对防护。」

### 3.3 二进制交付：API 稳定、打包、签名与兼容

**一句话**：framework 交付的不是「一个能编译的库」，而是「业务方敢升级的契约」。

| 问题 | 判断 | 做法 |
|---|---|---|
| **API 怎么保持稳定** | 扩展不破坏旧调用 | 对外只暴露 facade + protocol；新增能力用可选参数 / extension，不改旧签名；旧接口先标 deprecated、保留至少一个版本周期；内部实现可替换 |
| **静态还是动态** | 看使用范围与分发方式 | 只主 App 用 → 静态；App + Extension / 多 target 共用 → 动态；对外 SDK 静态接入成本低，动态要处理 Embed & Sign（详见 §3.1） |
| **多平台怎么打包** | 一个 XCFramework 多切片，CI 出包 | 按平台 / 架构分别构建 slice，`xcodebuild -create-xcframework` 合并；CI 校验切片架构、dSYM、导出符号；产物带 checksum |
| **符号和签名怎么处理** | 剥局部、留导出、先 dSYM 再 strip | `Strip Style = Non-Global Symbols`；`strip -x -S`；动态库 Embed & Sign；`codesign --verify --deep --strict` 校验（详见 §3.2） |
| **业务方升级要不要改代码** | 目标是不改；破坏性变更走主版本 | SemVer；兼容层 / 适配层；`BUILD_LIBRARY_FOR_DISTRIBUTION = YES` 产出 `.swiftinterface`；废弃期给迁移说明 |
| **依赖治理** | 依赖单向、尽量零依赖 | 基础库只依赖系统框架；需要宿主能力时定义 protocol 注入；三方库不暴露到公开 API；注意静态重复符号与动态版本冲突 |
| **签名与分发** | 产物可追溯、可回滚 | 制品库按版本存 xcframework + dSYM + checksum；release notes；接入文档 / 示例；出问题能回退到上一版 |

**兼容策略分三层**：
- **源码兼容**：业务不改调用代码就能编译通过；
- **二进制兼容**：已编译的 App 替换动态 framework 不用重编；静态库做不到，必须重新链接；
- **行为兼容**：默认值、错误码、回调时机不变；要变就加开关，或走主版本 + 迁移说明。

**依赖治理的三条底线**：
- 基础库只依赖系统框架，不把三方库类型出现在公开头文件 / 公开 API 里；
- 需要多语言、存储等上层能力时，只定义 protocol 由宿主注入，保持依赖单向；
- 多个 SDK 共用基础库时，静态链接注意重复符号，动态链接注意版本冲突与加载顺序。

**面试一句话**：「二进制交付的核心是契约：API 用 facade + protocol 保持稳定，扩展只加不改；静态 / 动态按使用范围选，多平台用 XCFramework 切片；发布前先产 dSYM 再剥局部符号、动态库签名嵌入；兼容分源码、二进制、行为三层，破坏性变更走主版本；依赖保持单向、产物可追溯可回滚。」

---

## 4. Swift Concurrency：actor / async-await

- **actor**：隔离内部状态，保证同一时刻只有一个任务访问，从语言层面消除数据竞争；
- **async/await**：线性可读的异步代码，结构化并发能让取消向子任务传播；
- 与 NSLock 的区别：actor 编译期检查、不会忘解锁/死锁；NSLock 手动管理易错。

**真实佐证**：[BearHttpServer](../../../BearHttpServer/) 用 `actor` 管理连接状态与空闲超时（`IdleTimeoutGuard`、`HandlerResponseOnce`、`HTTPDateFormatter`），完成过 NSLock → actor 重构。

**面试一句话**：见 [面试题库 B1](../../jobs/面试题库-中英双语.md) 与 [BearHttpServer 相关条目](../简历条目-详细内容速查.md)。

**详情（面试官追问时这样展开）**：

- **actor 怎么解决数据竞争**：把连接表、共享计数等可变状态放进 `actor`，外部只能 `await` 访问，编译器保证串行执行，从语言层面消除数据竞争；相比 NSLock 不会出现「忘记解锁」或加锁顺序导致的死锁。
- **async/await 的价值**：异步代码写成线性顺序，可读性好；结构化并发下父任务取消会传播到子任务，配合取消处理器统一清理 socket / timer 资源。
- **NSLock → actor 重构怎么保证不回归**：先把受锁保护的状态收拢进 actor，再逐个把同步调用点改成 `await`，最后用并发场景测试（多任务同时读写同一状态）验证无竞态；依赖完整的 Swift Testing 用例集守住行为不变。

### 4.1 Task 是什么，和 Swift Concurrency 什么关系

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

---

## 5. UI 与性能：Core Animation / Auto Layout / Modifier / 预加载预渲染

- **Core Animation**：图层动画与渲染，关键点是只在必要时触发 commit、避免离屏渲染；
- **Auto Layout**：约束布局，复杂界面注意约束数量与 `intrinsicContentSize`；
- **SwiftUI Modifier**：视图修饰器，注意 modifier 顺序影响布局与身份（identity）；
- **预加载 / 预渲染**：提前准备下一屏数据与视图，减少首次展示延迟；
- **首屏持久化**：冷启动先读本地快照渲染，再网络校正——见 [早期项目经历](早期项目经历.md) §2。

**面试一句话**：「性能治理的抓手是：首屏用持久化快照消除空白，滚动场景用懒加载 + 预加载平衡流畅度与内存，动画避免离屏渲染。AI 客户端的首 Token 延迟优化是同一套思路。」

**详情（面试官追问时这样展开）**：

- **离屏渲染怎么避免**：完整专题见 [正常渲染与离屏渲染.md](正常渲染与离屏渲染.md)——含渲染四步链路、图层树与三棵树、触发场景表、工具定位方法、圆角/阴影/遮罩的代码示例与四个常见误区。一句话口径：纯色圆角（iOS 9+）不触发，图片圆角预生成位图并缓存、阴影给 `shadowPath`、圆角与阴影拆两个 layer，`shouldRasterize` 只在内容静态时用。
- **Auto Layout 性能注意点**：复杂页面约束数量多会拖慢布局；优先用 UIStackView 减少约束、避免不必要的 `invalidatesIntrinsicContentSize`，自定义 View 给出合理的 `intrinsicContentSize`。
- **SwiftUI modifier 顺序为什么重要**：`.padding().background()` 与 `.background().padding()` 视觉不同；modifier 顺序还会影响视图 identity，顺序变化可能导致状态丢失或动画重放，调整时要一并验证状态保持。
- **预加载怎么做**：列表用懒加载只构建可见区 + 一段缓存区，滚动接近尾部时提前拉取下一页；首屏用本地快照先渲染，网络数据到位后增量替换，不整屏重建。
- **曲线图表怎么讲**：按「数据抽稀 + 复用绘制层」讲——点数多时先按可见区间/屏幕像素抽稀，避免一个数据点一个视图；更新只刷新变化区间，动画用系统动画而不是逐帧手动刷新。不主动展开具体业务指标。
- **多语言适配怎么讲**：文案走本地化资源表，切换语言后统一刷新界面；重点是布局适配——同一段文案在不同语言下长度差异大，动态字体与换行要把控件约束留足。

---

## 6. 网络与数据：URLSession / NWListener / HTTP/1.1 / CoreData

- **URLSession**：系统网络栈，适合常规 HTTPS 请求，复用代理与证书策略；
- **Network.framework / NWListener**：更细的连接控制与 TLS 配置，适合自己实现协议的服务端场景；
- **HTTP/1.1 实现**：[BearHttpServer](../../../BearHttpServer/) 从零实现——keep-alive、Content-Length、chunked 编解码、`Expect: 100-continue`、HEAD 无 body；
- **SQLite / CoreData 多线程与迁移**：读写队列分离 / WAL 模式，CoreData 用 `viewContext` 主线程读 + `performBackgroundTask` 后台写，通过 `objectID` 跨上下文；轻量迁移处理加字段，复杂变更用 MappingModel。

**面试一句话**：见 [面试题库 B4](../../jobs/面试题库-中英双语.md) 与本文档 §2「人寿 App 的网络层」。

**详情（面试官追问时这样展开）**：

- **keep-alive 怎么维持**：HTTP/1.1 默认复用 TCP 连接，响应必须给出确切的 `Content-Length` 或用 chunked 分帧，客户端才能知道一条消息在哪里结束、下一条从哪里开始；空闲超过阈值主动关闭，避免连接表被占满。
- **chunked 编解码怎么实现**：发送端把 body 切成块，每块是「十六进制长度 + CRLF + 数据 + CRLF」，用 `0\r\n\r\n` 收尾；接收端用状态机解析长度和数据，边读边吐给上层，关掉 chunked 后校验 trailer 是否完整，防止畸形输入导致死等。
- **`Expect: 100-continue` 解决什么**：大 body 上传前先发一个只带 header 的请求，服务端回 100 再发正文；服务端若因鉴权/容量直接拒绝就不用传大文件，节省带宽。
- **CoreData 多线程与迁移**：`viewContext` 只在主线程读，`performBackgroundTask` 后台写，跨上下文只传 `objectID` 再用 `existingObject(with:)` 取回；轻量迁移（加字段）用自动推断，复杂变更用 MappingModel 手动映射。
- **HTTP/1.0 与 HEAD 怎么处理**：HTTP/1.0 不支持 chunked，流式响应先收集成 `Data` 再用 `Content-Length` 一次发出；HEAD 与 1xx/204/304 按「只给元信息、不给 body」处理，不消费 `bodyStream`、不发任何块。实现见 [BearHttpServer/docs/streaming.md](../../../BearHttpServer/docs/streaming.md)「响应侧：边产边发」。
- **响应头 CR/LF 注入怎么防**：在头字段写入和序列化两处都过滤换行符，避免通过 header 值注入伪造响应/拆分报文；`Content-Length` 与 `Transfer-Encoding` 并存直接 400，防请求走私。见 [comparison-and-roadmap.md](../../../BearHttpServer/docs/comparison-and-roadmap.md) 第 3 节。

---

## 7. 工程化：CocoaPods / 私有 Pod / Git Hooks / SwiftPM / CI / SwiftLint

- **CocoaPods / 私有 Pod**：组件通过私有 Spec 仓库分发，业务侧声明依赖版本即可接入；
- **Git Hooks**：`pre-commit` / `commit-msg` 做提交门禁；
- **SwiftPM / GitHub Actions CI**：依赖管理与自动化验证，[BearHttpServer](../../../BearHttpServer/) 的 CI 跑 `swift test` + `xcodebuild`；
- **Swift Testing**：Apple 的新测试框架，`@Test` + `#expect`，替代 XCTest；[BearHttpServer](../../../BearHttpServer/) 有 92 个用例；
- **SwiftLint**：静态代码规范检查，纳入 CI 门禁。

**面试一句话**：「组件化靠语义化版本 + 门禁 + 一键发布，质量靠单测 + CI + 规范检查——AI 辅助产出也必须过同一套门禁，不因其来自 AI 就降低标准。」

**详情（面试官追问时这样展开）**：

- **私有 Pod 怎么分发**：组件发布到私有 Spec 仓库，业务在 Podfile 加私有 source 并声明版本；Spec 里写明依赖、版本和 source，升级只改版本号。
- **Git Hooks 门禁怎么做**：`pre-commit` 跑格式化 / lint、拦截敏感信息和大文件；`commit-msg` 校验提交信息格式，不合规直接拒绝，问题在提交阶段就被挡住。
- **CI 跑什么**：开源项目用 GitHub Actions 同时跑 `swift test`（Swift Testing，`@Test` + `#expect`）和 `xcodebuild` 构建 framework，SwiftLint 纳入门禁；任一失败不允许合并。
- **AI 产出怎么管**：和人写的代码同一套门禁——单测、Lint、Review 一个不少；AI 生成的用例要人审断言是否有效，不因来自 AI 就降低标准。

### 7.1 Objective-C 库怎么用 SwiftPM 集成

**先分两条路**：

| 形态 | 适用 | 做法 |
|---|---|---|
| 源码集成 | 自己维护的 OC 库、开源库 | `.target` + `include/` 公开头 + SwiftPM 自动生成 module map |
| 二进制集成 | 闭源 / 预编译 `.xcframework` | `.binaryTarget(path:)` 或 `url + checksum` |

**源码集成的目录结构**：

```text
MyOCLib/
├── Package.swift
└── Sources/MyOCLib/
    ├── include/
    │   ├── MyOCLib.h          # umbrella header：只 import 公开头
    │   └── MyPublicClass.h
    ├── Internal/
    │   └── MyPrivate.h        # 私有头，不放在 include
    └── MyPublicClass.m
```

**`Package.swift`**：

```swift
// swift-tools-version: 5.9
import PackageDescription

let package = Package(
    name: "MyOCLib",
    platforms: [.iOS(.v13)],
    products: [
        .library(name: "MyOCLib", targets: ["MyOCLib"])
    ],
    targets: [
        .target(
            name: "MyOCLib",
            path: "Sources/MyOCLib",
            publicHeadersPath: "include",
            cSettings: [
                .headerSearchPath("Internal"),
                .define("MYOCLIB_EXPORTS")
            ],
            linkerSettings: [
                .linkedFramework("UIKit"),
                .linkedLibrary("z")
            ]
        )
    ]
)
```

**umbrella header**：

```objc
// include/MyOCLib.h
#import <Foundation/Foundation.h>
#import "MyPublicClass.h"
```

SwiftPM 会为 Clang target 自动生成 module map，module 名就是 target 名，业务侧直接 `import MyOCLib`。

**二进制集成**：

```swift
.binaryTarget(name: "MyOCLib", path: "Vendor/MyOCLib.xcframework")
```

远程包则用 `url` + `checksum`，校验和用 `swift package compute-checksum MyOCLib.zip` 生成。二进制 target 必须是 `.xcframework`（或 zip 包），不能直接塞一个 `.framework`。

**OC + Swift 混合**：SwiftPM 的一个 target 不能同时混 `.m` 和 `.swift`，要拆成两个 target，Swift target 依赖 OC target：

```swift
.target(name: "MyOCLib"),
.target(name: "MyOCLibSwift", dependencies: ["MyOCLib"])
```

**几个容易踩的坑**：
- 公开头必须放在 `include/`，私有头放外面；否则 Swift 侧 `No such module` 或看不到类型；
- umbrella header 要 import 全部公开头，漏一个 Swift 就少一个类型；
- target 名不要和类名 / 其他 module 重名，`import` 会歧义；
- OC category 在静态库里有被裁掉的风险，需要 `-ObjC`；SwiftPM 里可用 `.unsafeFlags(["-ObjC"])`，但作为远程依赖时优先在宿主 target 配，避免 unsafe flags 限制；
- `platforms` 要声明 iOS，否则命令行 `swift build` 会按 macOS 编，UIKit 直接失败；
- 带资源用 `resources: [.process("Resources")]`，代码里用 `Bundle.module`；
- 给 Swift 用的 OC API 加 `NS_ASSUME_NONNULL_BEGIN` / `NS_SWIFT_NAME`，减少隐式可选和难读的方法名。

**面试一句话**：「OC 库接 SwiftPM 分源码和二进制两条路。源码集成把公开头放 `include/`、umbrella header 汇总、`publicHeadersPath` 指过去，SwiftPM 自动生成 module map；预编译库用 `.binaryTarget` 接 xcframework。OC 和 Swift 不能混在同一个 target，要拆两个 target 做依赖。」

### 7.2 私有 Pod

**场景**：内部 SDK / 组件不公开到公网，通过私有 Spec 仓库分发，业务侧只声明版本。

**发布侧**：
- 组件仓库里写 `.podspec`：`name` / `version` / `source`（tag）/ `dependency` / `vendored_frameworks` 或 `source_files`；
- 校验：`pod lib lint`（本地）、`pod spec lint`（远程 tag 可访问）；
- 推送：`pod repo push <私有Spec仓库> MySDK.podspec`，失败则不入库。

**接入侧**：

```ruby
source 'https://github.com/CocoaPods/Specs.git'
source 'https://your-domain/specs.git'   # 私有 Spec 仓库

target 'App' do
  use_frameworks! :linkage => :static   # 静态链接，避免绕开网络层加密入口
  pod 'MySDK', '~> 2.3'
end
```

**关键点**：`~>` 控制升级范围；业务不直接依赖组件内部实现；传递依赖在 spec 里声明清楚；静态/动态链接要按 SDK 形态选择。

**常见坑**：Spec 仓库没同步导致找不到版本；`source` 指向不可达 tag；私有仓库权限没配；多个组件传递依赖同一库时版本冲突。

**面试一句话**：「私有 Pod 的价值是把组件分发变成版本声明：发布侧 lint + push 进私有 Spec，接入侧声明版本号；用 `~>` 控制升级范围，依赖和链接方式在 spec 里说清。」

### 7.3 Git Hooks 门禁

**两个钩子**：`pre-commit` 在提交前跑，`commit-msg` 校验提交信息。

**`pre-commit` 查什么**：格式 / lint、敏感信息与大文件拦截、必要的快速单测；目标是**秒级反馈**，重测试留到 CI。

**`commit-msg` 查什么**：`type(scope): description` 这类格式，不合规直接拒绝提交。

**为什么本地 + CI 双份**：Hooks 可以用 `--no-verify` 绕过，也可以被删掉，所以 CI 才是**最终门禁**；本地 Hooks 只是把反馈提前，减少无效提交。

**一键发布串联**：工作区干净 → 跑测试 → 按 SemVer bump → 构建 framework / xcframework → 打 tag → 推制品 / Spec；任一步失败立刻中止，避免半成品发布。

**面试一句话**：「Hooks 把问题挡在提交前，CI 才是不可绕过的门禁；一键发布把版本、构建、tag、制品串成一条命令，出错即停。」

### 7.4 CI

**触发**：push / PR 触发；PR 必须全绿才允许合并。

**iOS 项目典型步骤**：checkout → 选 Xcode 版本 → 依赖缓存 → Lint → 单测 → 构建 framework / xcframework → 上传制品与 dSYM → 打 tag 发布。

** simulator destination 跑测试**：PR 阶段用 simulator 目标跑 `xcodebuild test`，不需要代码签名；签名相关的检查放到发布 job。

**用 BearHttpServer 举例**：CI 同时跑 `swift test`（Swift Testing，`@Test` + `#expect`，92 个用例）与 `xcodebuild` 构建 framework，SwiftLint 纳入门禁；任一失败不允许合并。

**关键点**：CI 命令要和本地命令同源，否则「本地绿、CI 红」；制品带版本号和 checksum；dSYM 与二进制一起归档，便于线上符号化。

**面试一句话**：「CI 不只是跑测试，而是把 Lint、测试、构建、制品、dSYM 串成一条可重复的链；PR 全绿才合并，本地命令和 CI 命令保持同源。」

### 7.5 SwiftLint

**做什么**：静态代码规范检查——行宽、命名、force unwrap、文件长度等；`swiftlint lint --strict` 让 warning 也失败。

**配置**：`.swiftlint.yml` 里写 `included` / `excluded`、禁用与自定义规则阈值。

**本地 + CI 双跑**：pre-commit 跑增量检查给即时反馈；CI 跑全量检查作为最终门禁。

**lint 与 format 分开**：`swiftlint format` 会自动改代码，适合本地修格式；`lint` 只报告、不改代码，适合 CI 把关。

**规则怎么收敛**：规则少而明确，优先禁真正会出问题的（force unwrap、隐式解包、超长文件）；历史项目用基线逐步清零，别一次开几百条 warning。

**面试一句话**：「SwiftLint 的价值是让 review 聚焦逻辑而不是格式；规则少而明确、本地 pre-commit 给即时反馈、CI 全量把关，历史债用基线逐步收敛。」

---

## 8. 其他技术栈（知道即可，不主动展开）

| 术语 | 一句话定位 | 佐证 |
|---|---|---|
| Objective-C | 老代码维护与runtime 特性，与 Swift 混编 | 早期项目与组件库 |
| JavaScript / TypeScript | Hybrid 桥接层与 H5 模块 | [Hybrid与网络层](Hybrid与网络层.md) §1 |
| Python（脚本） | 构建/发布脚本、AI 辅助工具链 | 工程化实践 |
| 微信小程序 | 独立交付商家售后与工具类小程序 | [早期项目经历](早期项目经历.md) §5 |
| AVFoundation / PDFKit | 扫码、PDF 预览 | [组件库与SDK](组件库与SDK.md) §2 |

**详情（面试官追问时这样展开）**：这些属于「知道即可、不主动展开」的栈，但被随机抽到要能接住——Objective-C 讲清与 Swift 混编的桥接头和 runtime 场景；JS/TS 指 Hybrid 桥接层；Python 用于构建/发布脚本和 AI 辅助工具链；微信小程序独立交付过商家售后与工具类；AVFoundation / PDFKit 分别对应扫码和 PDF 预览。每条按上表一句话定位到对应 details 文档再展开，不要在现场从头编。

---

## 9. 人寿 App 登录认证与 SSO

（这是中银人寿 App 的登录链路，与 Hybrid 桥接无关。）

- 完整链路：账密登录（前端端到端加密）、注册、忘记密码、SSO、FIDO 设备绑定 / 生物识别、掩码格式输入框、图形 / 短信验证码（含语音播报）；
- SSO 由外部 App 通过 URL 回传 token / handshake token，App 解析参数后调用服务端换登录态；
- 登录态存本地存储中心；服务端返回设备绑定状态，驱动 FIDO 注册、重绑或认证分支；
- 生物识别走 FIDO 本地授权，生物特征不上传，敏感数据不落盘。

**详情（面试官追问时这样展开）**：

- **SSO 怎么接**：外部 App 通过 URL 回调带 token 和 handshake token；App 在统一 URL 入口解析参数，先拉功能开关决定是否展示 SSO 入口，再用 token 换登录态。登录响应里的设备绑定状态决定后续分支：未绑定走注册页、异账号同设备走重绑提示、已绑定则认证后进首页。
- **登录态与会话怎么管**：用户对象存本地存储中心，退出登录时同时清空缓存容器与 WebView 页面。会话超时由网络层统一累计：活跃时每秒 +1，进后台记时间戳、回前台补算后台秒数，超过阈值就登出并提示。
- **生物识别的正确定位**：Face ID / Touch ID 用于本地授权生成一次性认证码，服务端只认 FIDO 校验结果；不是把生物特征当密码上传，也不是简单的「解锁 Keychain token」。失败按业务码回退到密码或系统密码。
- **敏感输入与验证码播报怎么讲**：掩码格式输入框按「输入时规范格式、明文不进日志/缓存」讲；对外展示的脱敏 ID 按「可见位数受控」讲。图形/短信验证码由服务端校验，语音播报走无障碍通道，不把验证码回显到可回放的日志里。这条的重点是登录链路的敏感信息处理，不是某个控件的 API。
- **密码端到端加密怎么做**：登录前先向服务端取一次性公钥、随机数和会话标识，前端按 RSA-OAEP / SHA-256 在本地加密密码后再提交，明文密码不进请求体；FIDO 设备标识随登录请求上报，服务端据此判断设备绑定状态。面试按「挑战 → 前端加密 → 服务端验签/验密」讲，不展开内部字段名。
- **FIDO / 生物识别怎么闭环**：注册走「本地初始化 → 服务端下挑战 → 本地注册 → 回传结果 → 绑定设备标识」；认证走「本地授权生成一次性码 → 服务端校验 → 返回客户端标识」。服务端按设备绑定状态分流：未绑定走注册页，异账号同设备走重绑提示，已绑定则认证后进入首页。Face ID / Touch ID 只是本地解锁手段，生物特征不上传。
- **敏感输入的 UX 细节**：证件号输入框默认遮蔽、提供显示/隐藏切换；大写规范化只在值真的变化时赋值，避免光标跳动；动态字体与本地化提示跟随全局配置。验证码限制 4 位、支持语音播报和刷新，视图消失时主动释放焦点，避免输入焦点残留。

### 9.1 掩码输入控件与脱敏标识符

**掩码输入控件与脱敏 ID 是两件不同的事**，做法完全不同——一个是输入侧，一个是输出侧，面试不要混着讲。

| 类别 | 语境 | 含义 | 典型形态 |
|---|---|---|---|
| ① 掩码格式输入控件 | iOS 自定义输入控件 | 通过**输入掩码（Mask）**强制用户按指定格式录入 ID | `mask = "000-00-0000"`：只接受 9 位数字、中间用连字符分隔；本项目用 `XXX-XX-XXXX` |
| ② 脱敏标识符 | API 设计、数据安全 | 一个**已脱敏的 ID 字符串**，在不暴露真实 ID 的前提下引用某条记录 | Hapi Cloud 的证件字段 `7709yyuFUFU98OP`；SAP 支付卡脱敏 ID 如 `99341*********77` |

**核心区别**：①是**输入阶段的控制**，目标是规范格式、减少后续校验；②是**输出阶段的数据形态**，目标是减少暴露面。两者可以出现在同一条链路里——用户用 ① 录入，系统对外用 ② 展示。

#### ① 掩码格式输入控件

掩码里的 `X` 表示「必须是一位数字」，其余字符（这里是 `-`）由控件自动插入。它的价值是**把格式约束前移到输入时**：用户打完就是合法格式，后端不必再写一堆格式清洗。不同控件库的占位符写法不同——上面 Xamarin 示例用 `0`（`000-00-0000`），这里项目里用 `X`（`XXX-XX-XXXX`），语义相同。

原生 iOS 没有对应的内置控件，用 `UITextFieldDelegate` 自己实现。掩码抽成 `MaskedTextField` 的属性，换格式只改一处：

```swift
final class MaskedTextField: UITextField {
    private let mask = "XXX-XX-XXXX"

    /// 按掩码排版纯数字串：X = 必填数字，其余字符作为分隔符原样插入
    private func applyMask(to digits: String) -> String {
        var result = ""
        var digitIndex = digits.startIndex

        for char in mask {
            guard digitIndex < digits.endIndex else { break }
            if char == "X" {
                result.append(digits[digitIndex])
                digitIndex = digits.index(after: digitIndex)
            } else {
                result.append(char)
            }
        }
        return result
    }
}

/// 光标前有多少个数字——格式化后按这个数字把光标放回逻辑位置
private func cursorDigitCount(range: NSRange, currentText: String, string: String) -> Int {
    // 光标前的原始文本
    let prefixRange = NSRange(location: 0, length: range.location)
    guard let prefix = Range(prefixRange, in: currentText) else { return 0 }
    let textBeforeCursor = String(currentText[prefix])

    // 加上本次插入的字符（如果是删除则 string 为空）
    let combined = textBeforeCursor + string

    // 计算其中数字的个数
    return combined.filter { $0.isNumber }.count
}

private func restoreCursor(in textField: UITextField, digitsBeforeCursor: Int) {
    guard let text = textField.text else { return }
    var digitCount = 0
    var cursorOffset = 0

    for (index, char) in text.enumerated() {
        if digitCount >= digitsBeforeCursor { break }
        if char.isNumber { digitCount += 1 }
        cursorOffset = index + 1
    }

    // 如果光标前没有数字，定位到第一个数字前
    if digitsBeforeCursor == 0 {
        cursorOffset = 0
    }

    if let position = textField.position(from: textField.beginningOfDocument, offset: cursorOffset) {
        textField.selectedTextRange = textField.textRange(from: position, to: position)
    }
}
```

核心的 delegate 方法：

```swift
extension MaskedTextField: UITextFieldDelegate {
func textField(
_ textField: UITextField,
shouldChangeCharactersIn range: NSRange,
replacementString string: String
) -> Bool {
    // 1. 获取当前文本并应用变更
    let currentText = textField.text ?? ""
    guard let stringRange = Range(range, in: currentText) else { return false }
    let updatedText = currentText.replacingCharacters(in: stringRange, with: string)
    // 2. 只保留数字（去掉分隔符）
    let digits = updatedText.filter { $0.isNumber }
    // 3. 按掩码重新格式化
    let formatted = applyMask(to: digits)
    // 4. 如果格式化后与当前文本相同，说明是无效操作（如输入到最大长度后继续按数字）
    if formatted == currentText && !string.isEmpty {
        return false
    }
    // 5. 设置新文本并恢复光标位置
    textField.text = formatted
    restoreCursor(in: textField, digitsBeforeCursor: cursorDigitCount(range: range, currentText: currentText, string: string))
    return false // 已经手动设置了文本，返回 false 阻止系统默认行为
}
}
```

**为什么这样写**：先算出「变更后的完整文本」而不是只看 `string`，才能正确处理中间插入和粘贴；`isNumber` 过滤 + `applyMask` 保证写进文本框的永远是合法格式，掩码存在 `mask` 属性里，格式变更只改一处；光标按**数字个数**而不是字符位置还原——连字符是自动插入的，字符索引会漂移，数字索引不会。

**几个容易踩的坑**：

- **不要用 `.editingChanged`**：在里面改 `text` 会触发递归调用，光标也难控制。`shouldChangeCharactersIn` 能在文本真正改变前拦截并重算，是更稳的做法。
- **粘贴天然支持**：粘贴同样走这个代理方法，`string` 就是粘贴内容，过滤成纯数字后重新格式化。
- **最大长度**：数字位数达到掩码里 `X` 的数量后继续输入，由第 4 步 `formatted == currentText && !string.isEmpty` 拦掉。
- **删除分隔符**：退格删掉 `-` 时 `updatedText` 会同时少一个数字，重新格式化后光标自然落到前一个数字后，不需要特判。
- **国际化**：如果分隔符随地区变化（比如日期），把 `mask` 做成可配置参数，不要写死在方法里。

> 代码细节：`restoreCursor` 里的 `cursorOffset` 用的是 `enumerated()` 的字符下标，掩码只有 ASCII 数字和连字符时等价于 UTF-16 offset；若掩码可能含多字节字符，要改用 `String.Index` 换算 `utf16.count`。

**现成方案**：`InputMask`（`InputMask(format: "[000]-[00]-[0000]")`）支持声明式掩码；`AnyFormatKit` 支持格式化与反向解析，适合既要展示又要取回原始值的场景。自己手写的好处是逻辑透明、没有第三方依赖。

**SwiftUI 侧**：思路相同，但 `TextField` 的 `onChange` + `Binding` setter 对光标的控制能力弱，建议用 `UIViewRepresentable` 包装上面的 `UITextField` 方案。

#### ② 脱敏后的标识符

这一类不是控件，是**数据**。两种常见形态：

- **令牌式**：`7709yyuFUFU98OP` 这种不可读的串，本质是替代标识符，由服务端维护与真实 ID 的映射；从串本身推不回原文。
- **部分遮蔽式**：`99341*********77` 这种保留头尾、中间打星号，让人能核对末几位，但不足以还原完整 ID。

客户端的通用展示函数只负责「按规则把字符串画出来」，不掌握也不可能反推出原文：

```swift
/// 保留前 head 位、后 tail 位，中间用 * 补齐；长度不足时按实际长度遮蔽
func redactedID(_ id: String, head: Int, tail: Int) -> String {
    let chars = Array(id)
    let keptHead = min(max(head, 0), chars.count)
    let keptTail = min(max(tail, 0), chars.count - keptHead)
    let hidden = chars.count - keptHead - keptTail
    return String(chars.prefix(keptHead))
         + String(repeating: "*", count: hidden)
         + String(chars.suffix(keptTail))
}
```

**四条工程约束**：
1. 脱敏在**服务端**生成，客户端只拿到已脱敏结果；如果把明文下发到端上再遮蔽，等于没脱敏；
2. 保留几位要按场景定义（用户自己核对、客服工单、对外 API 各不相同），不要一个规则走天下；
3. **不能当唯一键用**：多个真实 ID 可能落到同一个脱敏 ID，它只能展示，不能做关联查询或去重；
4. 日志与埋点只记脱敏 ID，不记明文。

**面试怎么答**：「掩码输入控件用输入掩码把格式约束前移到输入时，典型写法是给掩码属性设 `000-00-0000` 或 `XXX-XX-XXXX`；脱敏 ID 是 API 侧的展示数据，可能是令牌串，也可能是保留头尾的星号串。前者解决格式合规，后者解决暴露面——一个是输入侧，一个是输出侧，不能混着讲。」

---

## 10. 人寿 App SwiftUI 设计系统

（这是中银人寿 App 的 UI 架构与组件体系，与 Hybrid 桥接无关。）

- 抽象 UI 与视觉规范，建立可复用组件体系；
- 统一弹窗、全局 Loading，被后续业务页直接复用；
- 选型 SwiftUI 的理由：提高开发效率与代码可读性 / 可维护性。

**详情（面试官追问时这样展开）**：

- **组件怎么被业务复用**：把颜色、字号、间距、圆角抽成统一的 Design Token，组件只读 Token 不写魔法数字；统一弹窗和全局 Loading 做成单例入口（如 `Toast.show(...)`），业务页一行调用即接入，视觉改一处全量生效。
- **为什么选 SwiftUI**：声明式写法让状态与 UI 一一对应，减少命令式更新遗漏；预览和组件复用降低多业务线并行迭代的成本。已知的坑（如 iOS 15 以下兼容、modifier 顺序影响 identity）通过最低版本约束和代码规范规避。
- **SwiftUI 与 UIKit 混用怎么讲**：需要精细手势/列表控制的场景仍用 UIKit，新业务页用 SwiftUI；双向桥接用 `UIHostingController` 承载 SwiftUI 页面、`UIViewRepresentable` 包装 UIKit 组件，视觉统一靠同一套 Design Token。按「按场景选型 + 统一视觉规范」讲，不把混编说成技术债。
- **导航怎么在 SwiftUI / UIKit 间统一**：封装一个导航工具，遍历前台场景的 window（keyWindow 优先）并递归查找可见 `UINavigationController`，包含 presented 链；早期启动时拿不到就按固定间隔重试（10 次 × 60ms）。SwiftUI 页面用 `UIHostingController` 包一层再 push，业务侧不用各自写遍历逻辑。
- **目录分层怎么组织**：业务按 feature 纵向切分 Views / ViewModels / Models / Repo / Tests；DesignSystem 只放 Components / Modifiers / Tokens，不承载业务逻辑；导航封装抽到 Navigation 层。这样改视觉走 Token，改数据流走 Repo，互不串味。

## 11. 人寿 App 推送、角标与点击通知到 H5

**场景**：App 要接收系统推送、维护应用图标角标，并在用户点击通知后把页面带到对应的 H5 内容（如通知中心）；冷启动或未登录时点击也不能丢。

**做法**：
- **注册与 token**：`didRegisterForRemoteNotificationsWithDeviceToken` 把 device token 交给推送组件，存到 AppState，由 H5 通过桥上传业务服务端；注册失败单独处理，不影响其他登录流程。
- **收通知与角标**：前台收到 `UNNotification` 交给组件；后台 / 冷启动拿到 payload，解析 `aps.badge`——iOS 17+ 用 `UNUserNotificationCenter.setBadgeCount`，低版本用 `applicationIconBadgeNumber`；角标以服务端下发为准，进入对应页面后再重算或清零。
- **点击分发**：`UNNotificationResponse` 先交给统一 AppState；如果未登录（没有 user / clientId），把 response 存成 `pendingNotification`，登录完成后补处理，避免点击丢失。
- **带到 H5**：按 payload 里的 `routeId` / `actionId` 打开对应离线包页面（如通知中心），参数随页面 URL 传入，H5 按参数定位内容；如果页面已经打开，则通过 Native 消息中心事件 / JSBridge 通知页面刷新，不重复开容器。
- **页面侧订阅**：H5 SDK 支持订阅 Native 消息中心事件，推送点击是其中一个事件源；用保留事件名避免和业务自定义事件冲突。

**关键代码形态**（脱敏）：

```swift
// 角标：iOS 17+ 与低版本分路
if let aps = payload["aps"] as? [String: Any], let badge = aps["badge"] as? Int {
    if #available(iOS 17, *) {
        UNUserNotificationCenter.current().setBadgeCount(badge, withCompletionHandler: nil)
    } else {
        UIApplication.shared.applicationIconBadgeNumber = badge
    }
}

// 点击：未登录先暂存
func handleNotification(_ response: UNNotificationResponse) {
    guard LoginManager.shared.user?.clientId != nil else {
        pendingNotification = response
        return
    }
    // 按 payload 路由到 H5 通知中心，带 routeId / actionId
}
```

**详情（面试官追问时这样展开）**：

- **为什么要 pendingNotification**：点击推送时用户可能还没登录，此时无法构造带用户态的 H5 页面；把 response 暂存，等登录完成后在恢复流程里统一处理，并在页面栈就绪后再跳转，避免跳到一半被登录页盖掉。
- **为什么要延迟一点再处理**：冷启动后 root 还是 splash / 容器未就绪时直接 push，页面会被后续流程覆盖；所以登录后等一个短暂间隔再消费 pendingNotification。
- **角标为什么要分版本 API**：iOS 17 起推荐 `UNUserNotificationCenter.setBadgeCount`，旧系统只能用 `applicationIconBadgeNumber`；两条路都要以服务端 badge 为准，避免本地加一减一和服务端不一致。
- **点击是「开页面」还是「发事件」**：两者结合。页面没开就按 payload 打开对应离线页并带参数；页面已开就通过消息中心事件通知 H5 刷新，避免重复打开容器。
- **怎么保证 H5 能收到**：H5 SDK 在初始化时向 Native 注册消息中心事件订阅；Native 只发约定事件名和参数，页面按事件更新未读列表或跳转到具体通知。

**面试一句话**：「推送这块不是只注册的 token，而是把角标、点击、页面路由做成一条链：token 给 H5 上传，badge 按系统版本分路且以服务端为准；点击先过 AppState，未登录暂存、登录后补处理；页面没开就按 payload 打开 H5，已开就走消息中心事件通知页面刷新。」

---

## 12. 人寿 App 通用链接（Universal Links）

### 12.1 通用链接常识

**是什么**：通用链接就是一个普通的 `https` 链接。装了 App 时系统直接打开 App 并把 URL 交给它；没装时正常打开网页。它用**域名所有权**证明「这个链接属于这个 App」，所以别的 App 抢不走。

**前置条件**：

| 条件 | 说明 |
|---|---|
| App 侧 | `Associated Domains` entitlement 里配 `applinks:<域名>` |
| 网站侧 | `https://<域名>/.well-known/apple-app-site-association`（或根目录同名文件）提供 AASA JSON |
| AASA 内容 | `applinks.apps` 写 TeamID + BundleID；`details` 写 `paths` 白名单 |
| 网络 | AASA 必须 HTTPS、证书有效、**不能重定向**、返回正确 JSON；系统安装 / 首次启动时会拉取并缓存 |

**AASA 文件结构**（脱敏示例）：

```json
{
  "applinks": {
    "apps": [],
    "details": [
      {
        "appID": "<TeamID>.<BundleID>",
        "paths": ["/app/", "/app/page.html", "/app/*", "NOT /app/private/*"]
      }
    ]
  }
}
```

- `apps`：iOS 通常写空数组，真正生效的是 `details`；
- `details`：可以配多组，每组一个 `appID` 对应一组 `paths`；
- `appID`：TeamID + BundleID，必须和 installed App 完全匹配，SIT / UAT / 生产是不同 appID；
- `paths`：必须以 `/` 开头，支持 `*` 通配、`?` 单字符、`NOT ` 前缀排除；系统按出现顺序匹配，命中即停；
- `components`：可选，做更细的片段 / query 匹配，不常用。

**缓存可查**：

| 位置 | 地址 | 用途 |
|---|---|---|
| 源站 | `https://<域名>/.well-known/apple-app-site-association`（或根目录同名文件） | Web 团队维护的真实文件 |
| Apple CDN | `https://app-site-association.cdn-apple.com/a/v1/<域名>` | Apple 抓取后的缓存副本，可随时查看 |

排查时**两边都看**：CDN 和源站不一致说明 Apple 还没刷新；源站和 CDN 都对但手机仍不生效，多半是 App / 系统本地缓存了旧 AASA，重装 App 可刷新。Apple CDN 不能手动清除，只能等系统重新抓取。

**工作流程**：用户点 `https` 链接 → 系统查已缓存的 AASA → 域名和路径命中 → 打开 App 并回调 URL → App 解析参数做业务；未安装或用户长按选「在 Safari 打开」→ 走网页。

**和 URL Scheme 的区别**：

| | 通用链接 | URL Scheme |
|---|---|---|
| 形式 | 正常 https 链接 | `myapp://...` |
| 未安装 | 回退网页 | 无反应或报错 |
| 归属 | 域名所有权绑定，别人抢不走 | 任何 App 都能声明同一 scheme |
| 用户提示 | 无弹窗，系统静默打开 | 部分场景有确认弹窗 |
| 路径匹配 | AASA 的 `paths` 限定 | 无系统级路径校验 |

**常见坑**：
- AASA 被重定向或 CDN 返回 HTML → 校验失败，链接只会打开网页；
- entitlement 配了域名但 AASA 里的 appID / paths 不匹配 → 同样不生效；
- 调试 / UAT / 生产的域名不同，每个环境的 entitlements 都要单独配；
- 系统缓存 AASA，**改完网站要重装 App 才会刷新**；
- 微信等内置浏览器不一定遵守通用链接，常被拦成网页；
- 参数来自 URL，必须校验 host / path，并用服务端校验 token，不能只信 query。
- `paths` 少了开头 `/` 大概率不命中；AASA 里缺少生产 appID，生产包就不会被唤起；重复 path 无害但说明配置不干净。

### 12.2 项目里的实现

**链路**：
- 各环境 entitlements 配不同 `applinks:` 域名，网站侧由 Web 团队维护 AASA；
- SwiftUI 入口用 `.onOpenURL { url in ... }` 接通用链接和自定义 scheme，转给统一的 `AppState.handleOpen(url:)`；
- 冷启动时 root 还是 splash，链接不能立刻处理——先存 `pendingOpenUrl`，等进入主界面后在 `handlePandingActions` 里短暂延迟再消费，避免被启动流程覆盖；
- 参数解析优先取 `params` 里的 percent-encoded JSON，失败再退回 query dictionary；字段包括 `returnCode`、token、业务 token、`policyNum`、`source`；
- 按 `returnCode` 分流：`0` 未登录则带参数走 SSO 登录，已登录则刷新首页 WebView 让页面自己读取 `policyNum`；`16` 弹提示；`17` 引导注册；其他忽略。

**关键代码形态**（脱敏）：

```swift
.onOpenURL { url in
    Task { await AppState.shared.handleOpen(url: url) }
}

func handleOpen(url: URL) async {
    if root == .splash {
        pendingOpenUrl = url
        return
    }
    guard let params = URLParams(url: url) else { return }
    switch params.returnCode {
    case "0":
        if loginManager.user == nil {
            await loginManager.ssoLogin(params: params)
        } else {
            homeWebViewController?.webView.reload()
        }
    default:
        break
    }
}
```

**详情（面试官追问时这样展开）**：

- **为什么等 root 变成 main 才处理**：冷启动时页面栈还没就绪，直接 push 或 reload 会被后续的启动流程盖掉；存到 `pendingOpenUrl`，等主界面 ready 后再消费，并留一个短延迟。
- **为什么已登录时只刷新首页 WebView**：`policyNum` 这类业务数据最终由 H5 页面消费；Native 直接开详情页容易和页面自己的路由状态冲突，刷新首页让 H5 从 URL 参数读取更稳。
- **params 为什么要做两种解析**：服务端下发的链接有时把全部参数塞进一个 JSON 字符串再编码，有时直接放 query；两种兼容，避免服务端改动就导致 App 打不开链接。
- **怎么保证安全**：先校验 host / path 在预期范围，再校验 token；`returnCode=0` 触发 SSO 时仍走正常登录链路，不能因为链接里有 token 就直接写登录态。
- **多环境怎么配**：debug / UAT / 生产分别配 entitlement 域名和 AASA；切包时最容易漏配，排查先看 entitlement 和 AASA 是否匹配，再看系统是否缓存了旧 AASA。

**面试一句话**：「通用链接不是自定义 scheme，而是域名 ownership 绑定的 https 链接：App 配 Associated Domains，域名提供 AASA，系统验证后静默打开 App。项目里用 `.onOpenURL` 统一接链接，冷启动先暂存、首页就绪后消费；参数兼容 JSON 和 query 两种形态，按 returnCode 分流到 SSO、注册引导或首页刷新，并做 host/path 与 token 校验。」

---

## 相关

- [简历条目-详细内容速查](../简历条目-详细内容速查.md)
- [面试题库](../../jobs/面试题库-中英双语.md)
