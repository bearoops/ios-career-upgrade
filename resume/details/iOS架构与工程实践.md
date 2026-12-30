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

> 证书与描述文件配对、发布检查清单与审核常识见 [发布与审核.md](发布与审核.md)，本文不展开。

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

### 4.2 `Task.yield()` 的作用与调度边界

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

## 5. UI 与性能：Core Animation / Auto Layout / Modifier / 预加载

- **Core Animation**：图层动画与渲染，关键点是只在必要时触发 commit、避免离屏渲染；
- **Auto Layout**：约束布局，复杂界面注意约束数量与 `intrinsicContentSize`；
- **SwiftUI Modifier**：视图修饰器，注意 modifier 顺序影响布局与身份（identity）；
- **预加载**：分执行与使用两个阶段——执行阶段提前加载 / 初始化，使用阶段直接复用，避免重复构建；**不能加快首屏**，收益在后续页面打开；
- **首屏持久化**：冷启动先读本地快照渲染，再网络校正——展开见本文 §9.2。

**面试一句话**：「性能治理的抓手是：首屏用持久化快照消除空白，滚动场景用懒加载 + 预加载平衡流畅度与内存，动画避免离屏渲染。AI 客户端的首 Token 延迟优化是同一套思路。」

**详情（面试官追问时这样展开）**：

- **离屏渲染怎么避免**：完整专题见 [正常渲染与离屏渲染.md](正常渲染与离屏渲染.md)——含渲染四步链路、图层树与三棵树、触发场景表、工具定位方法、圆角/阴影/遮罩的代码示例与四个常见误区。一句话口径：纯色圆角（iOS 9+）不触发，图片圆角预生成位图并缓存、阴影给 `shadowPath`、圆角与阴影拆两个 layer，`shouldRasterize` 只在内容静态时用。
- **Auto Layout 性能注意点**：复杂页面约束数量多会拖慢布局；优先用 UIStackView 减少约束、避免不必要的 `invalidatesIntrinsicContentSize`，自定义 View 给出合理的 `intrinsicContentSize`。
- **SwiftUI modifier 顺序为什么重要**：`.padding().background()` 与 `.background().padding()` 视觉不同；modifier 顺序还会影响视图 identity，顺序变化可能导致状态丢失或动画重放，调整时要一并验证状态保持。
- **预加载怎么做**：列表用懒加载只构建可见区 + 一段缓存区，滚动接近尾部时提前拉取下一页；首屏用本地快照先渲染，网络数据到位后增量替换，不整屏重建。
- **曲线图表怎么讲**：按「数据抽稀 + 复用绘制层」讲——点数多时先按可见区间/屏幕像素抽稀，避免一个数据点一个视图；更新只刷新变化区间，动画用系统动画而不是逐帧手动刷新。不主动展开具体业务指标。


### 5.1 多语言适配与 App 内切换

**基础做法**：

- 文案统一走本地化资源表（`.strings` / String Catalog / `.stringsdict`），key 按模块组织；代码里不写死中文，也不拼字符串——不同语言语序不同，用带位置参数的格式串（`%1$@`）；
- 复数规则用 `.stringsdict` 或 String Catalog，别在代码里 `count == 1` 自己拼；
- 日期、数字、货币用 `Locale` 格式化，不只翻译文案；图片 / Storyboard 也要走本地化资源；
- 布局留余量：约束用 `>=` 与 `priority`，`numberOfLines = 0`，配合 Dynamic Type；同一段德语可能比中文长很多。

**语序问题示例**：

```text
// zh-Hans
"transfer.summary" = "从 %1$@ 向 %2$@ 转账 %3$@ 元";
"delete.confirm"   = "确定删除「%1$@」吗？";

// en
"transfer.summary" = "Transfer %3$@ from %1$@ to %2$@";
"delete.confirm"   = "Delete \"%1$@\"?";
```

```swift
let text = String(
    format: languageManager.localized("transfer.summary"),
    fromAccount, toAccount, amount
)
```

关键点：

- **位置参数 `%1$@` / `%2$@` 不能省**：英文里金额可以放在最前面，中文里放在结尾；如果写成 `%@ %@ %@` 顺序固定就必然出错；
- **不要拼接句子**：`verb + 名词 + 介词短语` 在中英文里语序不同，不要拆成多个本地化片段再拼；整句作为一个 key 翻译；
- **复数另走 `.stringsdict`**：英文单复数形态和中文不同，不要写 `count == 1 ? item : items`；
- **缺词也要有兜底**：调用前确认参数个数，资源缺 key 时回落 Base 文案，别把格式串原样显示给用户。

**量词 / 复数问题示例**：

```xml
<!-- Localizable.stringsdict -->
<key>unread.messages</key>
<dict>
    <key>NSStringLocalizedFormatKey</key>
    <string>%#@count@</string>
    <key>count</key>
    <dict>
        <key>NSStringFormatSpecTypeKey</key>
        <string>NSStringPluralRuleType</string>
        <key>NSStringFormatValueTypeKey</key>
        <string>d</string>
        <key>one</key>
        <string>%d 条未读消息</string>
        <key>other</key>
        <string>%d 条未读消息</string>
    </dict>
</dict>
```

英文资源里 `one = "%d unread message"; other = "%d unread messages";`，代码统一写：

```swift
label.text = String(format: languageManager.localized("unread.messages"), count)
```

关键点：

- 中文没有单复数变形，`one` / `other` 文案可以相同，但 key 仍要走复数规则，不能只靠 `count == 1`；
- 英文、阿拉伯语等语言有不同复数类别，交给 `.stringsdict` / String Catalog 按 `CLDR` 规则选；
- 数量与名词不要拆成两个本地化片段再拼——不同语言量词位置和结构都不同；
- 带单位的字符串也用同一套机制，避免「1 天 / 2 天」在英文里变成 `1 day / 2 day`。

**App 内切换的关键**：

- 不要只靠「写 `AppleLanguages` 然后重启 App」这种老办法，体验断层且状态容易丢；
- 自己做语言管理：持久化选中的语言 → 按 language 加载对应 `.lproj` bundle → 所有文案通过统一 `localized(key, table:)` 读取；
- 语言变化时发通知 / 更新 `@Observable` 状态，UIKit 刷新可见页面，SwiftUI 用 `@Environment` 注入并在根节点 `.id(language)` 触发重建；
- Native 与 H5 共用一份配置：语言变化同步给 WebView / 桥接层，原生页和 H5 一起刷新；字号缩放同理；
- 兜底顺序：用户选择 → 系统首选语言 → Base / 简体中文；缺失 key 在开发环境记录，线上回落兜底文案。

**验证**：切到最长语言 + 最大动态字体跑一遍关键页；验证复数、格式化、 storyboard、H5 文案、推送文案与重启后的语言保持。


---

### 5.2 曲线图表：抽稀与复用绘制层

**场景**：需要展示多组随时间变化的指标曲线。核心不是画得更花，而是控制图层数量、重算范围和动画成本。

**做法（图表）**：
- **数据抽稀**：按可见区间和屏幕像素密度抽稀，避免「一个数据点一个视图」；
- **复用绘制层**：一条曲线对应一个 `CAShapeLayer`，更新时只重算变化区间的 `path`，不整图重建；
- **坐标与刻度独立算**：横轴时间范围、纵轴量程变化只更新变换和刻度，不重建数据源；
- **动画走系统能力**：用 `CABasicAnimation` 改 `path` / `strokeEnd`，不逐帧手动刷新；
- **手势只改可视区间**：缩放 / 平移改的是区间参数，触发一次重绘，不搬动视图。


**示例代码（抽稀 + 复用绘制层）**：

```swift
import UIKit

/// 按像素列抽稀：每个桶保留最小 / 最大两个点，压掉数据量但不丢尖峰
func thinned(_ points: [CGPoint], pixelWidth: CGFloat) -> [CGPoint] {
    guard pixelWidth > 0, points.count > Int(pixelWidth) else { return points }
    let bucketSize = max(1, Int(ceil(Double(points.count) / Double(pixelWidth))))
    var result: [CGPoint] = []
    result.reserveCapacity(Int(pixelWidth) * 2)

    for start in stride(from: 0, to: points.count, by: bucketSize) {
        let slice = points[start..<min(start + bucketSize, points.count)]
        guard let low = slice.min(by: { $0.y < $1.y }),
              let high = slice.max(by: { $0.y < $1.y }) else { continue }
        // 同一像素列内按 x 排序，保证连线不回折
        for point in [low, high].sorted(by: { $0.x < $1.x }) {
            result.append(point)
        }
    }
    return result
}

/// 只更新这条曲线的 path，图层数量不随数据量增长
func updatePath(_ layer: CAShapeLayer, points: [CGPoint]) {
    guard points.count > 1 else { layer.path = nil; return }
    let path = UIBezierPath()
    path.move(to: points[0])
    for point in points.dropFirst() { path.addLine(to: point) }
    layer.path = path.cgPath
}
```

> 实际项目里 `points` 已经在坐标变换后传入；追加数据时只重算尾部区间，历史 path 不动。

**展开见**：[iOS架构与工程实践.md](iOS架构与工程实践.md) §5.2。


## 6. 网络与数据：URLSession / NWListener / HTTP/1.1 / CoreData

- **URLSession**：系统网络栈，适合常规 HTTPS 请求，复用代理与证书策略；
- **Network.framework / NWListener**：更细的连接控制与 TLS 配置，适合自己实现协议的服务端场景；
- **HTTP/1.1 实现**：[BearHttpServer](../../../BearHttpServer/) 从零实现——keep-alive、Content-Length、chunked 编解码、`Expect: 100-continue`、HEAD 无 body；
- **SQLite / CoreData 多线程与迁移**：读写队列分离 / WAL 模式，CoreData 用 `viewContext` 主线程读 + `performBackgroundTask` 后台写，通过 `objectID` 跨上下文；轻量迁移处理加字段，复杂变更用 MappingModel。

**面试一句话**：见 [人寿App实践.md](人寿App实践.md) §1。

**详情（面试官追问时这样展开）**：

- **keep-alive 怎么维持**：HTTP/1.1 默认复用 TCP 连接，响应必须给出确切的 `Content-Length` 或用 chunked 分帧，客户端才能知道一条消息在哪里结束、下一条从哪里开始；空闲超过阈值主动关闭，避免连接表被占满。
- **chunked 编解码怎么实现**：发送端把 body 切成块，每块是「十六进制长度 + CRLF + 数据 + CRLF」，用 `0\r\n\r\n` 收尾；接收端用状态机解析长度和数据，边读边吐给上层，关掉 chunked 后校验 trailer 是否完整，防止畸形输入导致死等。
- **`Expect: 100-continue` 解决什么**：大 body 上传前先发一个只带 header 的请求，服务端回 100 再发正文；服务端若因鉴权/容量直接拒绝就不用传大文件，节省带宽。
- **HTTP/1.0 与 HEAD 怎么处理**：HTTP/1.0 不支持 chunked，流式响应先收集成 `Data` 再用 `Content-Length` 一次发出；HEAD 与 1xx/204/304 按「只给元信息、不给 body」处理，不消费 `bodyStream`、不发任何块。实现见 [BearHttpServer/docs/streaming.md](../../../BearHttpServer/docs/streaming.md)「响应侧：边产边发」。
- **响应头 CR/LF 注入怎么防**：在头字段写入和序列化两处都过滤换行符，避免通过 header 值注入伪造响应/拆分报文；`Content-Length` 与 `Transfer-Encoding` 并存直接 400，防请求走私。见 [comparison-and-roadmap.md](../../../BearHttpServer/docs/comparison-and-roadmap.md) 第 3 节。



---

## 7. 依赖管理与组件分发

- **CocoaPods / 私有 Pod**：组件通过私有 Spec 仓库分发，业务侧声明依赖版本即可接入；
- **SwiftPM**：声明式依赖与构建，[BearHttpServer](../../../BearHttpServer/) 同时提供 SwiftPM 接入；OC 库接入见 §7.1；
- **XCFramework**：多平台 / 多架构统一分发，选型与打包细节见 §3、§3.1–3.3。

> 提交门禁、CI、SwiftLint、一键发布与 AI 产出的验收口径统一收敛到 [工程化与 AI 工作流.md](工程化与AI工作流.md) §5，这里不重复正文。

**面试一句话**：「组件分发的核心是版本契约和接入成本：私有 Pod 让业务只声明版本，SwiftPM 管依赖与构建，XCFramework 解决多平台切片；门禁和 CI 属于流程治理，放在工程化专题讲。」

**详情（面试官追问时这样展开）**：

- **私有 Pod 怎么分发**：组件发布到私有 Spec 仓库，业务在 Podfile 加私有 source 并声明版本；Spec 里写明依赖、版本和 source，升级只改版本号。
- **SwiftPM 和私有 Pod 怎么选**：SwiftPM 更适合 Swift 生态与声明式依赖；私有 Pod 更适合已有 CocoaPods 体系的业务线渐进接入；两者都靠语义化版本控制升级范围。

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

---

### 7.3 生产环境排除 Debug 专用 SDK（以 FLEX 为例）

FLEX 这类调试工具不能进 Release 包。目标不是「运行时不用」，而是**编译、链接、打包三个阶段都不进生产产物**。

**做法**：

1. 把 `FLEX.xcframework` 拖进项目，但**不要勾选 "Add to targets" 的主 App 目标**——先让它只作为文件存在于工程里；
2. **Framework Search Paths**：只在 `Debug` 配置下添加 FLEX 所在的本地路径，`Release` 不配；
3. **Other Linker Flags**：只在 `Debug` 配置下添加 `-framework FLEX`，`Release` 不配。

这样 Debug 能链接到 FLEX，Release 既找不到、也不会链接它。

**为什么不用 `#if DEBUG` 就够了**：`#if DEBUG` 只能控制代码分支，控制不了「库被链接进二进制」。如果 Release 仍然配了 Search Paths 和 `-framework FLEX`，即使代码不调用，链接器仍可能把库带进去；配置隔离才是真正的边界。

**怎么验证**：

- 对 Release 产物执行 `otool -L`，确认依赖列表里没有 FLEX；
- 检查 Archive 的 `Frameworks/` 目录，确认没有 FLEX 的 framework；
- 在 Xcode Build Settings 里分别切到 Debug / Release，确认 `Framework Search Paths` 和 `Other Linker Flags` 只在 Debug 有值；
- 如果配置写在 `.xcconfig` 里，确认 Release 的 xcconfig 没有继承 Debug 的 `-framework FLEX`。

**CocoaPods 配置**：

```ruby
target 'App' do
  pod 'FLEX', '~> 5.0', :configurations => ['Debug']
end
```

`:configurations => ['Debug']` 让 FLEX 只出现在 Debug 的 `Pods-App.debug.xcconfig`，Release 不会链接；本地 pod 用 `:path` 时同样加这个参数。

**SPM 配置**：

如果依赖声明在 `Package.swift` 里（本地 wrapper 包或包目标），用 `condition` 限定配置：

```swift
.target(
    name: "App",
    dependencies: [
        .product(name: "FLEX", package: "FLEX", condition: .when(configuration: .debug))
    ]
)
```

如果是在 Xcode target 里直接 “Add Package Dependency”，UI 没有 per-configuration 开关；这种场景不要用 SPM 直接链主 App，改用「xcframework + Debug-only Search Paths / Other Linker Flags」，或用 CocoaPods 的 `:configurations`。

**常见坑**：

- 拖库时顺手勾了主 App target，或开了 `Embed & Sign`，Release 会直接带进去；
- 只在代码里包 `#if DEBUG`，但链接配置是全局的；
- 用 CocoaPods / SPM 引入时，忘了把依赖限定到 Debug configuration；
- 多个 xcconfig 叠加时，Release 继承了 Debug 的 `OTHER_LDFLAGS`。

**面试一句话**：「Debug 专用 SDK 的边界要落在构建配置上：文件不进 target，Search Paths 和 `-framework` 只在 Debug 配；Release 不链接、不嵌入，再用 `otool -L` 和 `Frameworks/` 目录验证。只靠 `#if DEBUG` 挡不住链接器。」

## 8. 数据库：SQLite3、WAL 与版本迁移


**WAL（Write-Ahead Logging）**：

```text
默认 rollback journal：
  写事务 → 原始页写 journal → 直接改主库 → 提交后删 journal
  写的时候读者通常要等

WAL 模式：
  写事务 → 新页追加到 xxx.db-wal → COMMIT
  读事务 → 读 xxx.db + xxx.db-wal 的组合快照
  checkpoint → 把 WAL 合并回主库
```

- **价值**：一个 writer 追加日志，多个 reader 读快照，读写互不阻塞；append 比随机改页更省 IO；提交记录完整才生效，崩溃安全更好。
- **代价**：仍然只有一个 writer；WAL 文件会增长，靠 checkpoint 回收；长读事务会卡住 checkpoint，所以查询要 `LIMIT` + 游标，statement 要 `finalize`。
- **开启方式**：

```sql
PRAGMA journal_mode=WAL;
PRAGMA busy_timeout=3000;
```

- **可见性**：写完只要 `COMMIT`，新的读事务就能看到；**不需要手动 `wal_checkpoint` 才能让别的连接读到**。checkpoint 只是搬数据，不决定可见性。

**读写并发怎么处理**：

```text
writeDB（单连接） → serial writeQueue     写事务串行
readDB（多连接）  → concurrent readQueue  读并发
              ↓
            WAL
```

- 写全部走 serial queue，`BEGIN IMMEDIATE` 提前拿写锁，`COMMIT` / `ROLLBACK` 成对；事务里不做网络、不做 `await`；
- 读用独立连接，WAL 下每个读事务看到开始时的快照；批量查询分页，避免长事务占住 WAL；
- `SQLITE_BUSY` / `SQLITE_LOCKED` 用 `busy_timeout` + 有限次数退避重试，不要死等；
- UI 读内存 snapshot，不直接同步查库；写完后更新 snapshot 或发通知。

**写完下一行读怎么保证最新**：

- 最稳是**同一连接、同一队列**写完立刻读；`writeQueue.sync { upsert(); return fetch(on: writeDB) }` 叫 read-your-writes，语义最确定；
- 如果写用 `writeDB`、读用 `readDB`，必须等写 `COMMIT` 完成，且读连接没有未结束的旧事务 / 未 finalize 的 statement；
- 如果 `upsert` 用 `writeQueue.async`，返回时可能还没提交，下一行 fetch 不保证读到；
- 读到的「最新」是读事务开始时的已提交版本；写事务没提交前，其他连接看不到。

**多线程访问**：

- **SQLite / FMDB**：写一个串行写队列收口所有写事务，读可以并发；开 WAL 让读写不互相阻塞，配 `busy_timeout` 并处理锁竞争；事务尽量短，别在事务里做网络请求。
- **CoreData**：`viewContext` 只在主线程读，`performBackgroundTask` 后台写；跨上下文只传 `objectID`，到目标 context 用 `existingObject(with:)` 取回，绝不把托管对象跨线程传；`mergeChanges(fromContextDidSave:)` 把后台变更合并回主线程。
- **冲突策略**：明确谁赢——客户端时间、服务端版本或字段级合并；CoreData 可设 `NSMergeByPropertyObjectTrumpMergePolicy`，但要和业务的「最后一条消息为准」保持一致，不能只看 technical default。
- **索引与批量写**：消息表按 `conversationID + seq` 建索引；批量插入用单事务 + 复用 prepared statement，避免逐条提交。

**版本迁移**：

- **轻量迁移**：加字段 / 加实体用 `shouldMigrateStoreAutomatically` + `shouldInferMappingModelAutomatically`；默认值为新字段兜底。
- **复杂迁移**：字段改名、拆分表、类型转换要用 MappingModel 或自定义 `NSEntityMigrationPolicy`；按产品版本逐步迁移，不跨多个大版本一步到位。
- **迁移前备份**：迁移失败要能回到旧库；用旧版本真实数据做迁移测试，验证条数、关键字段和索引；迁移完成写 schema version，避免重复执行。
- **回滚策略**：App 版本回退通常不回退数据库，所以新版本字段要可空、可忽略，旧版本读到新字段不能崩。

**示例（脱敏）**：

```swift
let desc = container.persistentStoreDescriptions.first!
desc.shouldMigrateStoreAutomatically = true
desc.shouldInferMappingModelAutomatically = true   // 仅适合加字段等轻量变更

container.loadPersistentStores { _, error in
    if let error { fatalError("Store failed: \(error)") }
}
```

**SQLite3 示例（脱敏，`import SQLite3`）**：

```swift
import SQLite3

let SQLITE_TRANSIENT = unsafeBitCast(-1, to: sqlite3_destructor_type.self)

final class IMMessageStore {
    private var writeDB: OpaquePointer?   // 写连接，串行队列
    private var readDB: OpaquePointer?    // 读连接，WAL 下可与写并发
    private let writeQueue = DispatchQueue(label: "im.sqlite.write")
    private let readQueue = DispatchQueue(label: "im.sqlite.read", attributes: .concurrent)

    init(path: String) {
        writeDB = Self.open(path)
        readDB = Self.open(path)
        _ = sqlite3_exec(writeDB, """
            PRAGMA journal_mode=WAL;
            PRAGMA busy_timeout=3000;
            CREATE TABLE IF NOT EXISTS messages (
                id TEXT PRIMARY KEY,
                conversation_id TEXT NOT NULL,
                seq INTEGER NOT NULL,
                content TEXT,
                sender_id TEXT,
                timestamp INTEGER
            );
            CREATE INDEX IF NOT EXISTS idx_msg_conv_seq
                ON messages(conversation_id, seq);
        """, nil, nil, nil)
    }

    deinit {
        sqlite3_close(writeDB)
        sqlite3_close(readDB)
    }

    private static func open(_ path: String) -> OpaquePointer? {
        var db: OpaquePointer?
        sqlite3_open(path, &db)
        return db
    }

    // 批量写：单事务，失败回滚
    func upsert(_ messages: [Message]) {
        writeQueue.sync {
            guard sqlite3_exec(writeDB, "BEGIN", nil, nil, nil) == SQLITE_OK else { return }
            var stmt: OpaquePointer?
            let sql = "INSERT OR REPLACE INTO messages (id, conversation_id, seq, content, sender_id, timestamp) VALUES (?, ?, ?, ?, ?, ?)"
            guard sqlite3_prepare_v2(writeDB, sql, -1, &stmt, nil) == SQLITE_OK else {
                sqlite3_exec(writeDB, "ROLLBACK", nil, nil, nil)
                return
            }
            var ok = true
            for m in messages {
                sqlite3_bind_text(stmt, 1, m.id, -1, SQLITE_TRANSIENT)
                sqlite3_bind_text(stmt, 2, m.conversationID, -1, SQLITE_TRANSIENT)
                sqlite3_bind_int64(stmt, 3, m.seq)
                sqlite3_bind_text(stmt, 4, m.content, -1, SQLITE_TRANSIENT)
                sqlite3_bind_text(stmt, 5, m.senderID, -1, SQLITE_TRANSIENT)
                sqlite3_bind_int64(stmt, 6, m.timestamp)
                if sqlite3_step(stmt) != SQLITE_DONE { ok = false; break }
                sqlite3_reset(stmt)
            }
            sqlite3_finalize(stmt)
            sqlite3_exec(writeDB, ok ? "COMMIT" : "ROLLBACK", nil, nil, nil)
        }
    }

    // 增量读：按会话 + seq 游标
    func fetch(conversationID: String, after seq: Int64) -> [Message] {
        readQueue.sync {
            var stmt: OpaquePointer?
            let sql = "SELECT id, seq, content, sender_id, timestamp FROM messages WHERE conversation_id = ? AND seq > ? ORDER BY seq ASC LIMIT 200"
            guard sqlite3_prepare_v2(readDB, sql, -1, &stmt, nil) == SQLITE_OK else { return [] }
            sqlite3_bind_text(stmt, 1, conversationID, -1, SQLITE_TRANSIENT)
            sqlite3_bind_int64(stmt, 2, seq)
            var result: [Message] = []
            while sqlite3_step(stmt) == SQLITE_ROW {
                let id = String(cString: sqlite3_column_text(stmt, 0))
                let nextSeq = sqlite3_column_int64(stmt, 1)
                let content = String(cString: sqlite3_column_text(stmt, 2))
                let sender = String(cString: sqlite3_column_text(stmt, 3))
                let ts = sqlite3_column_int64(stmt, 4)
                result.append(Message(id: id, conversationID: conversationID, seq: nextSeq,
                                      content: content, senderID: sender, timestamp: ts))
            }
            sqlite3_finalize(stmt)
            return result
        }
    }
}
```

> 要点：读写各开一个连接，写连接走串行队列，读连接并发；WAL 让读写不互相阻塞；`busy_timeout` 处理锁竞争；`conversation_id + seq` 索引支撑增量拉取；批量写用单事务，失败 `ROLLBACK`；绑定文本都要传 `SQLITE_TRANSIENT`，避免指针失效。

> 复杂迁移（如字段改名、表拆分）要显式 MappingModel，并在测试中用旧版本 DB 验证；不能靠 `infer` 猜。

## 9. 即时通讯与弱网可用性（共用）

### 9.1 即时通讯与弱网可用性

**场景**：社交类 App 的消息、动态、推荐流等核心模块，需要在弱网环境下稳定可用。

**即时通讯常识**：

- **通道与消息是两层**：长连接 / WebSocket / TCP 只是传输通道，消息层还要有唯一 ID、序号、ACK、已读回执；连接断了不等于消息丢了，恢复后按序号补增量即可。
- **投递语义**：业务上通常做「至少一次 + 幂等」——服务端可重发，客户端按消息 ID 去重；不要迷信「恰好一次」，那是端到端协议难题。
- **顺序保证**：全局有序成本高且多数业务不需要，一般保证**单会话内 seq 递增**；跨会话不强序，按会话各自维护游标。
- **消息状态**：发送中 / 已发送 / 已送达 / 已读是四段状态；本地先乐观更新保证跟手，服务端确认后收敛，失败按 ID 回滚或重试。
- **离线与推送**：系统推送（APNs）只负责提醒和唤醒，不能当完整消息源；真正内容在连上后按 seq / 最后一条消息 ID 拉增量，避免推送 payload 截断或乱序。
- **未读与角标**：未读数以服务端为准，多端已读要同步；本地只做增量合并和展示，别在多个页面各算一遍。
- **弱网五件套**：心跳、重连退避、去重、离线补偿、草稿保留——目标不是「永远在线」，而是「可见、不重、不丢、失败可恢复」。

**Socket 示例（脱敏伪代码，URLSessionWebSocketTask）**：

```swift
final class IMSocket: NSObject, URLSessionWebSocketDelegate {
    private var task: URLSessionWebSocketTask?
    private var heartbeat: Timer?
    private var seenIDs = Set<String>()     // 按消息 ID 去重
    private var lastSeq: Int64 = 0           // 单会话游标
    private var retryCount = 0

    func connect() {
        let url = URL(string: "wss://example.com/im")!
        let task = URLSession.shared.webSocketTask(with: url)
        task.delegate = self
        task.resume()
        self.task = task
        startHeartbeat()
        receiveLoop()
    }

    private func receiveLoop() {
        task?.receive { [weak self] result in
            guard let self else { return }
            switch result {
            case .success(.string(let text)):
                self.handle(text)
            case .success(.data(let data)):
                self.handle(String(decoding: data, as: UTF8.self))
            case .failure:
                self.reconnect()
            }
            self.receiveLoop()   // 递归接收，连接断开时由 reconnect 重建
        }
    }

    private func startHeartbeat() {
        heartbeat?.invalidate()
        heartbeat = Timer.scheduledTimer(withTimeInterval: 25, repeats: true) { [weak self] _ in
            self?.task?.sendPing { error in
                if error != nil { self?.reconnect() }
            }
        }
    }

    private func reconnect() {
        task?.cancel(with: .goingAway, reason: nil)
        heartbeat?.invalidate()
        let base = min(1 << retryCount, 60)
        retryCount += 1
        let delay = Double(base) * (0.8 + Double.random(in: 0...0.4))  // 指数退避 + 抖动
        DispatchQueue.main.asyncAfter(deadline: .now() + delay) { [weak self] in
            self?.connect()
            self?.syncIncremental(sinceSeq: self?.lastSeq ?? 0)
        }
    }

    private func handle(_ text: String) {
        guard let msg = decodeMessage(text),
              seenIDs.insert(msg.id).inserted else { return }  // 去重与渲染同一入口
        guard msg.seq > lastSeq else { return }                 // 单会话内按 seq 递增
        lastSeq = msg.seq
        render(msg)
    }

    private func syncIncremental(sinceSeq: Int64) {
        // 重连后按游标拉断线期间的增量，而不是从头全量拉
        api.fetchMessages(since: sinceSeq) { [weak self] messages in
            messages.forEach { msg in
                guard self?.seenIDs.insert(msg.id).inserted == true else { return }
                self?.render(msg)
            }
        }
    }
}
```

> 示例要点：心跳间隔要短于 NAT 空闲超时；`sendPing` 失败或 `receive` 报错才触发重连；重连带指数退避 + 抖动；`seenIDs` 去重和 `seq` 递增校验放在同一个入口；增量同步用服务端 seq / 最后一条消息 ID 做游标。

**做法**：
- 心跳保活 + 断线重连，维持长连接；
- 消息按唯一 ID **去重**，避免重连后重复展示；
- **离线补偿**——断网期间的增量在数据恢复后补齐；
- **草稿保留**——发送失败的内容本地留存，不丢失；
- 未读回执与角标统计形成触达闭环。

**面试一句话**：把「弱网可用、失败可恢复」做成机制——心跳、重连、去重、离线补偿、草稿保留五件套，而不是靠用户重试。

**详情（面试官追问时这样展开）**：

- **心跳保活是怎么做的**：长连接靠「应用层心跳」维持——客户端按固定间隔（如 25–30s）发一个极小的 ping 包，服务端回 pong；连续 2–3 个周期没收到 pong 就判定连接已死，主动断开并重连。间隔要卡在运营商 NAT/防火墙的空闲超时（通常几分钟）之内，太短费电、太长会被中间设备静默掐断。App 退到后台会暂停心跳、回前台立刻补发一次探测，避免后台耗电和「假在线」。
- **断线重连怎么做**：监听两个信号——网络状态变化和系统回调的读写失败；重连用指数退避 + 随机抖动（1s → 2s → 4s → … 加 ±20%），防止断网恢复时所有客户端同时冲上来把服务端打挂；重连后带上「最后一条消息 ID」向服务端拉增量，而不是从头全量拉。
- **消息去重怎么落地**：服务端给每条消息全局唯一 ID，客户端用本地集合（已见 ID 集）过滤；增量回来按 ID 合并，重复的直接丢。关键是去重和渲染放在同一个入口，避免「集合里加过了但 UI 又渲染一遍」的竞态。
- **离线补偿**：断网期间的操作记成本地待发送队列，网络恢复后按序重放；服务端按消息 ID 做幂等，客户端按 ID 去重，两侧一起保证「不丢、不重」。
- **草稿保留**：发送失败不清空输入框，把内容落到本地草稿表（带会话 ID / 时间戳），下次进同一会话自动恢复；用户可选择重发或编辑后再发。
- **推荐流与图文发布怎么讲**：按内容流处理——分页拉取、按 ID 增量合并去重，发布失败保留草稿重试；和本节的弱网机制是同一套思路。不主动展开推荐算法或后台接口；被追问就讲客户端如何保证「可见、不重、不丢」。
- **消息操作与回执怎么讲**：转发 / 收藏 / 撤回 / 删除 / 引用回复都归为「带消息 ID 的状态变更」——本地先更新保证交互跟手，服务端确认后再收敛，失败按 ID 回滚或重试；已读回执、未读角标与消息统计共用同一份状态源，避免各页面各算一遍导致数字对不上。

**菜单功能示例（转发 / 收藏 / 撤回 / 删除）**：

```swift
// 消息长按菜单：只给当前消息可用的动作，不做全局禁用按钮
MessageBubble(message: message)
    .contextMenu {
        Button("转发") { viewModel.perform(.forward, for: message) }
        Button(message.favorite ? "取消收藏" : "收藏") {
            viewModel.perform(.favorite, for: message)
        }
        if message.senderID == currentUserID, viewModel.canRecall(message) {
            Button(role: .destructive) { viewModel.perform(.recall, for: message) }
        }
        Button(role: .destructive) { viewModel.perform(.delete, for: message) }
    }
```

```swift
func perform(_ action: MessageAction, for message: Message) async {
    applyOptimistically(action, messageID: message.id)   // 本地先更新，交互跟手
    do {
        try await api.messageAction(action, messageID: message.id)
        reconcile(messageID: message.id)                 // 服务端确认后收敛
    } catch {
        rollback(messageID: message.id)                  // 失败按 ID 回滚
        presentRetry(action, messageID: message.id)
    }
}
```

| 动作 | 客户端语义 | 服务端语义 |
|---|---|---|
| 转发 | 选择目标会话，发送一条**新消息**（新 ID），引用原消息摘要 | 生成新消息 ID，不修改原消息 |
| 收藏 | 切换 `favorite` 标记，本地先变 UI | 按消息 ID 持久化收藏状态，多端同步 |
| 撤回 | 仅自己的消息且在时间窗内可点 | 按消息 ID 下发撤回事件，所有端把原消息替换为「已撤回」占位 |
| 删除 | 区分「删除本地记录」和「删除所有端」 | 按消息 ID 记删除状态或墓碑，配合 seq 同步 |

**要点**：四个动作都归为「带消息 ID 的状态变更」，本地乐观更新 + 服务端确认 / 回滚；撤回不是本地删一行，所有端按 ID 同步；删除要讲清「仅本地」还是「所有端」；转发生成新 ID，不复用原消息 ID。


---

### 9.2 行情 / 数据推送

**场景**：金融行情类页面，首屏不能空白，数据要实时。

**做法**：
- 冷启动先读**本地快照**渲染首屏，再由 Socket 增量推送刷新；
- 把轮询改成推送，配合心跳、重连、增量合并；
- 避免首屏空白和重复全量请求。

**面试一句话**：首屏快照解决「快」，Socket 增量推送解决「准」，两者组合避免空白与重复请求。

**详情（面试官追问时这样展开）**：

- **本地快照怎么做**：把上一次拉到的行情列表序列化到本地（DB / 文件），冷启动先读出来直接渲染首屏，同时发起网络订阅；快照带时间戳，界面上标注数据时间，等增量数据到位后再校正，避免「先白屏再突兀跳变」。
- **轮询改推送怎么改**：原来是定时全量拉，改成建立 Socket 订阅后由服务端推增量（只推变化字段）；客户端按标的 ID 做增量合并，只更新变化的 cell，不整表刷新。推送通道自己也要心跳 + 重连，重连后按快照版本号补齐断线期间的增量。
- **怎么避免重复全量请求**：首屏快照命中就不再发全量请求，只订阅差异；只有快照过期或版本不兼容时才回退到全量拉取。

---

## 10. 从现有 App 提取通用能力：多 App 共享架构准备方案

> 定位：面向「已有 App 上线、要再启动新 App」的场景，整理如何用差异度筛选可复用资产、让 AI 做结构分析而由工程师做边界决策。以下为通用方法论（已脱敏，不指向任何具体公司或内部项目），与本文 §1 协议化 TDD、§3 模块化、§7 依赖管理一脉相承。

### 10.1 核心判断：按「差异度」而非「相似度」筛选

共享包只应纳入**尚未分化**的代码。两个 App 都有同名功能，不代表它是同一个组件；一旦实现已产生显著差异，强行抽取只会造出塞满配置开关的「伪通用组件」。

- **经验阈值**：跨 App 差异度 **< 15%** 的模块是抽取候选；**> 40%** 的大概率是「看起来像、实际业务不同」，留在各自 App 内。
- **三类代码先拆开**：基础组件（网络、存储、日志、埋点、图片加载）、功能组件（登录、支付、订单等）、UI 组件（按钮、弹窗、列表）；先分基础 / 功能 / UI，再筛掉纯业务代码，保留可共享的中间层。
- **候选清单字段**：每个候选标注「预估复用 App 数 / 当前差异度 / 依赖复杂度」，按收益与成本排序，而不是凭直觉挑。

### 10.2 AI 与工程师的分工：AI 做结构分析，人做边界决策

| 环节 | AI 能做什么 | 工程师必须做什么 |
| --- | --- | --- |
| 代码克隆检测 | 用语义相似度找出跨 App 重复逻辑，比结构哈希更准 | 判断「相似」是偶然还是真正的共享意图 |
| 依赖关系梳理 | 从调用图、schema 提取模块间耦合 | 区分「历史遗留的耦合」与「架构上应保留的耦合」 |
| 候选边界生成 | 按命名语义、调用频率、数据归属提出分组建议 | 结合领域知识确认边界是否合理 |
| 抽象策略草拟 | 分析差异点，提出参数化 / 配置化方案 | 决定抽象粒度、命名、哪些差异保留为变体 |

**关键约束**：LLM 擅长利用语义标识符（服务名、表名等）理解领域职责，但对「**观察到的依赖**」和「**期望的架构亲和性**」区分能力有限——AI 输出的分组建议必须经架构师审核，不能直接采纳。

### 10.3 四层结构：把「变」与「不变」隔离开

| 层 | 内容 | 形态与原则 |
| --- | --- | --- |
| **1. 基础公用库** | 网络、存储、日志、埋点、图片、权限、工具 | 与业务完全无关；私有包源统一分发，稳定后极少变更，所有 App 强制同版本 |
| **2. 中间层通用组件** | 登录态、通用列表 / 表单容器、路由、错误兜底、主题 | 只纳入「尚未分化」的能力；差异通过**参数 / 接口注入**，不在组件内部写 `if (appType == ...)`；流程骨架可共享、步骤实现可插拔 |
| **3. 适配层** | 定义抽象协议（如认证 / 支付能力协议），各 App 在初始化时注册实现 | **防止通用层被个性化需求腐蚀的关键屏障**；通用组件只调用抽象，不依赖任何 App 的具体实现（对应 §5.7 协议注入与 DI/DIP） |
| **4. App 业务包** | 各 App 独有的业务、页面、资源、配置 | 只依赖下层，不被下层依赖 |

### 10.4 分阶段准备（约 6–8 周，可裁剪）

| 阶段 | 动作 | 产出 |
| --- | --- | --- |
| **0. 数据准备**（1–2 周） | 导出各 App 仓库结构、模块依赖图与 schema；标注基础 / 功能 / UI / 业务归属；列清新 App 功能清单 | 可扫描的资产底账 |
| **1. AI 辅助候选识别**（1 周） | 用代码克隆检测扫描现有 App 之间、以及与新 App 清单的重叠；让 LLM 按三类归档并给抽取优先级 | 带差异度评分的候选清单 |
| **2. 人工评审与边界确认**（1 周） | 逐项判断差异是「配置能解决」还是「本质不同业务」；为确认抽取的组件定义契约（输入 / 输出 / 依赖的抽象接口 / 允许的变体范围） | 轻量组件规格（每个组件一页） |
| **3. 试点抽取与验证**（2–3 周） | 选 2–3 个差异度最低、依赖最少的组件（通常是基础库或错误兜底页），发到私有包源，在现有 App 的一个分支接入验证；用 AI 辅助生成适配层接口桩与注册代码 | 可运行共享包 + 接入指南 + 踩坑记录 |
| **4. 规模化与 CI 治理**（持续） | 共享包版本发布与变更日志规范；CI 加「差异度监控」，发现某 App 绕过抽象直接改实现即告警；新 App 默认从共享包组装基础层与中间层 | 可持续演进的共享体系 |

### 10.5 四个常见坑与度量指标

1. **把「相似」当「相同」**：两个 App 都有「订单列表」，但排序与分组逻辑完全不同，应保留两份实现。经验信号：抽象后配置项超过 5 个，或组件内出现超过 3 处 `if (appType == ...)`，说明抽取错了。
2. **通用层被业务需求倒逼膨胀**：某 App 要加一个专属登录步骤，不应直接改共享登录组件（会让其他 App 被迫带上无用代码）；共享组件暴露扩展插槽，由该 App 在业务包实现并经适配层注入。
3. **AI 生成的抽象缺乏领域语义**：结构几乎一样的代码可能业务含义不同（如「用户头像」与「商品缩略图」）。评审 AI 建议时优先看**命名语义与业务归属**，而非代码相似度。
4. **没有度量复用效果**：启动时就定义指标——新 App 开发中「共享包组装」vs「新写代码」比例、共享组件缺陷率、跨 App 升级共享包的平均耗时。没有度量就无法判断架构项目是否真的产生价值。

### 10.6 面试怎么讲与起步建议

**面试一句话**：「抽取通用能力不是按相似度合并代码，而是按差异度筛出尚未分化的部分；AI 负责语义克隆检测、依赖梳理和候选生成，边界与抽象粒度由人拍板；用「基础库 / 中间层 / 适配层 / App 业务包」四层把变与不变隔开，适配层用协议注入承接差异，先用 2–3 个低差异组件试点并度量复用收益，再规模化。」

**起步建议（资源有限时只做一件事）**：选一个目标新 App 的 MVP 功能清单，用 AI 扫描现有 App 中与清单重叠的模块，挑差异度最低的 3 个做成共享包并在新 App 试用；用一次真实复用验证分层是否成立，再逐步扩展。

**与简历条目的对应**：适配层与协议注入见 [组件库与 SDK](组件库与SDK.md) §5.7；通用组件的可测性见本文 §1 协议化 TDD；私有包分发与版本兼容见本文 §3、§7；「依赖方向倒置」的通识见 [软件开发通识](软件开发通识.md) §4。

---

## 11. 相关

- [简历条目-详细内容速查](../简历条目-详细内容速查.md)
- [软件开发通识：依赖注入与依赖倒置](软件开发通识.md)
