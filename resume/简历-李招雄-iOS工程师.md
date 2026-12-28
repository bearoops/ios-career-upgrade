# 李招雄

> 📌 **内部导航（仅 workbench，投递版 HTML/PDF 不含此块）**：面试被问到简历细节时，用 [简历条目-详细内容速查.md](简历条目-详细内容速查.md) 30 秒定位到文档/源码/关键词。

**iOS 工程师 / 移动端架构（金融综合）**

📱 15014134223 ｜ ✉️ 164508906@qq.com ｜ 📍 深圳 ｜ 本科 ｜ 12 年经验

关键词：AI 客户端流式可靠性（SSE / 断流重试 / 断点续传）· 金融安全合规（全链路加密 / 证书 / 防截屏）· 客户端架构与从 0 到 1 · Appium 自动化测试搭建与测试脚本 · spec → plan → code 与变异测试 · Flutter / Swift / SwiftUI · 开源作品集

> 12 年移动端从业经历，近 3 年主导香港中银 Hybrid 前端架构与金融级 iOS SDK 组件库建设：从 0 到 1 交付 8 个 SDK（含基础 SDK），覆盖全行系统 App；独立负责中银人寿 SwiftUI App 的登录认证、设计系统与网络层；熟悉金融合规（防截屏/录屏、全链路接口加解密、证书与密钥交换）。业余独立开发并开源 BearTools 基础工具库、BearHttpServer、流式 AI 对话 Demo、FFmpegKit 音视频桥接库与 OpenGLKit 双后端渲染示例集。

---

## 核心能力与技能

- **AI 客户端与可靠性**：SSE 流式解析（`dart:io` / `package:http` 条件导入）、逐字渲染；**按错误类型分流的重试**（网络/429/5xx 重试、401/400/审核直接失败）+ 指数退避 jitter；**断点续传**（partial 作为 assistant 历史回传）、切后台快照落盘与冷启动恢复；6 类错误分类、Token 用量、多轮上下文预算裁剪。
- **安全与合规（金融刚需）**：请求**全链路加密 100% 覆盖**、证书校验与密钥交换、防截屏/录屏、生物识别与 SSO。
- **架构与判断层**：从 0 到 1 的 Hybrid 容器与 8 个 SDK 设计；MVVM / Repo-Request-Response 分层、**协议化 TDD**（协议 + 测试替身注入）、Swift Concurrency（actor / async-await）并发状态治理；**模块化与二进制交付**（Framework / XCFramework、静态/动态选型、符号剥离与签名、SemVer 兼容策略）、性能取舍（列表懒加载 / 预加载；原生首屏快照见早期行情项目）。
- **AI 协作质量门禁**：`spec → plan → code` 工作流——AI 产出逐条回改到「能当面讲清每处取舍」才保留；**变异测试验证断言有效性**、P0/P1/P2 上线就绪审查；Git Hooks + CI + 从 0 搭建的 Appium 端到端自动化框架与测试脚本。
- **跨端与基础**：Flutter 3.50 / Dart 3.14、SwiftUI / UIKit、Hybrid 容器与 JSAPI 桥接（25+ 能力）、离线包多版本与秒级回滚；Objective-C / JS / TS / Python 协作；SQLite / CoreData、URLSession / Network.framework。
- **网页打开速度（离线包 + 预加载）**：[离线包](details/详情-Hybrid与网络层.html#hybrid-s2)把 H5 资源本地化，Native 按域名 + 路径命中本地文件，不走 HTTP；[预加载](details/详情-Hybrid与网络层.html#hybrid-s3)在后台预热 WebView 并加载 `common.js`，预热成功后替换 hash，由 Vue 路由按需加载 `business.js`；收益在**后续页面打开**，与首屏无关。
- **多媒体**：PDFKit、AVFoundation；二维码识别 SDK（多码同屏 / 物件识别）；**扫码乱码排查**：系统仅返回纠错后数据，自行按 bit 从比特流还原内容（补齐 Numeric / Alphanumeric / Byte 三种模式解码），再按 GBK / GB18030 探测解码、否则 UTF-8，失败走回调兜底。[详情](details/详情-组件库与SDK.html#components-s8)
- **音视频与图形渲染**：FFmpeg C API Swift 桥接（探测 / 解封装→解码→滤镜→编码→封装管线、取消中断回调、HLS 封装）；AVFoundation 同任务对比与 VideoToolbox / AudioToolbox 硬编硬解；OpenGL ES 3.0 与 Metal 双后端渲染（管线、光照、混合、离屏后处理、实例化、粒子），`simd` 矩阵与几何共用层。

---

## 工作经历

### 港中银前端架构项目 · iOS / 负责人 / 前端架构师 / 主程
*2023.09 – 至今 ｜ 深圳中银香港 · 驻场*

> 亮点：1、主导项目，技术攻关，了解项目每个细节，能重新从0到1搭建整个项目；2、积极探索新技术，包括行内AI辅助开发、自动化测试等

- **架构搭建与契约决策**：从 0 到 1 搭建 Hybrid SDK；主导迭代，与三端共同制定**通用 JSAPI 契约**——核心判断是接口要通用、易用、易扩展，避免各端各写一套导致长期维护成本失控。
- **离线包技术方案**：与 Android / 前端 / 后端共同设计离线包多版本管理方案，重点解决同 group 各 module 版本配套与**整套回滚**——旧包已在本地，按整套切回 old，无需重新下载，也不做单个 module 回滚。
- **大文件流式传输**：自定义 scheme 拦截 WebView 资源请求，未命中缓存时 URLSession 边下边回传并写盘，命中后按 1MB 分块回传；用 sidecar 还原响应头、单写者防缓存竞态、taskSet 防取消后回调。
- **Web Token 管理 SDK**：主 / 子两级 Token 缓存与换取；同 clientId 并发请求合并；401 触发 SSO 刷新并重放被阻断的 Ajax 请求；自定义 scheme 只拦截 Ajax，静态资源透传，注入 Authorization 头与登录态 Cookie。
- **转场动画与手势**：容器支持自定义 push/pop 转场（全局开关 + 单页动画名 + 宿主自定义代理）与进度驱动的交互返回；边缘手势先让 H5 返回，再判方向 / 边缘 / 栈深，并与系统侧滑互斥。
- **Appium 自动化测试搭建与测试脚本**：从 0 搭建端到端自动化框架——TestNG + Maven 组织用例，Appium Server（W3C WebDriver / XCUITest）经 WebDriverAgent 打通 Mac 脚本到 iPhone 页面操作链路；编写测试脚本覆盖核心业务流程，Native 用 `accessibilityIdentifier`、WebView 用 `data-testid` 稳定定位，BaseTest / WebViewHelper 封装多 WebView 上下文切换，设备 udid / bundleId / WDA 端口写入 CI 环境不硬编码；失败保留截图与 page source 便于复现，配合核心接口单测与**变异测试验证断言确实能抓到回归**。
- **AI 协作的验收责任**：使用行内 AI 模型按 SDD（`spec → plan → code`）推进多端逻辑统一；AI 产出逐条回改并确认能讲清取舍，上线前统一过代码评审与质量门禁；用领域模型与概念完整性约束 AI 产出，定期反讲确保人仍掌控代码。

### 中银人寿 App · SwiftUI 核心开发者
*2023.09 – 至今 ｜ 港中银项目子团队*

> 亮点：1、0～1搭建并独立开发金融类App项目；2、选用SwiftUI技术栈，提高开发效率，以及代码的可读性和可维护性。

- **登录认证**：登录、注册、忘记密码、SSO 单点登录、生物识别（Face ID / Touch ID）、掩码格式输入框、图形 / 短信验证码（含语音播报）全链路实现。
- **登录表单校验**：登录表单用轻量 schema 做必填与邮箱格式校验，提交前一次性产出字段级错误并就地展示；有错不发请求，失败统一刷新验证码并清空输入。
- **网络层**：APIService 统一请求入口 + BaseAPIRepo / Request / Response 三层抽象，统一错误码与提示映射，覆盖 **20+ 业务接口**。
- **Hybrid 与安全评审**：实现 **25+ JSBridge 能力**，关键不是数量而是**安全边界**——白名单限制可调用接口、参数校验转义、敏感能力单独授权，通过安全评审。
- **安全审计整改**：参与金融 App 安全审计，按「二进制 / 资源 / 配置 / 网络 / 权限」拆解问题；Release 剥离调试框架与测试端点，证书钉扎建立清单与到期监控，entitlements / Keychain 收敛到最小权限，并评估反调试 / 加固方案，补发布前残留扫描门禁。
- **离线包下载安全**：由 Native 侧加密管理器保障——RSA-OAEP 交换密钥、zip 双层解密 + 签名验签后才解压；这是离线包链路，不经过 JS 桥。
- **设计系统与组件**：建立 SwiftUI 设计系统，统一弹窗与全局 Loading 被后续业务页复用。
- **推送与角标**：接入推送注册与 `badge` 同步（iOS 17 `setBadgeCount` / 低版本 `applicationIconBadgeNumber`）；点击通知按 payload 打开 H5 通知中心，未登录时暂存、登录后补处理，并通过桥接事件通知页面刷新。
- **通用链接**：配置多环境 Associated Domains 与 AASA 校验，SwiftUI `.onOpenURL` 统一接链接；冷启动暂存 URL、首页就绪后消费，按 `params` JSON / query 解析业务返回码，驱动 SSO 登录、注册引导或首页刷新。

### 金融级 iOS SDK 组件库 · 架构负责人
*2023.09 – 至今 ｜ 港中银项目*

> 亮点：1、组件业务覆盖全。涉及银行、人寿、行家等金融类Hybrid App的公共组件需求，包括加密、防截屏、扫码、协议预览、手写签名等；2、精通业务特性诉求；3、0～1开发；4、接口两端统一，规范易用。

- **从 0 到 1**：设计并交付 **8 个 SDK（含 1 个基础 SDK）** —— Logger（文件日志 + 崩溃捕获 + 上传策略）、AntiCapture（敏感页面防截屏/录屏）、QRCode（二维码识别，支持多码同时识别、二维码物件识别、GBK 内容解码）、Agreement（PDF 协议预览 + 滚动到底校验 + JS 桥接）、手写签名（手写笔迹采集 + 签名图片生成）、Networking（统一网络层）、Certificate（证书处理与密钥交换）、基础 SDK（公共底座）—— 按需集成、按版本发布，支撑港中银全系 App 统一接入与并行迭代。
- **基础库与稳定性**：8 个 SDK 中，基础 SDK 作为公共底座，只依赖系统框架，需要上层能力时用[协议注入](details/详情-组件库与SDK.html#components-s5-7)——底座配置对象暴露日志 / 存储 / 网络 / 多语言等协议注入点，宿主在启动时注入实现，底座只依赖协议不 import 具体类，保证依赖单向不循环、实现可替换。核心是**防崩溃的安全取值**——服务端字段类型不稳定（同一字段数字 / 字符串 / null 混用）时统一归一、类型不符退默认值，把「类型不符崩溃」变成「降级取默认」；另含权限统一入口（只对「未决定」弹窗，相册受限状态单独处理）、图片两步压缩（先降采样修方向、再逐档降质量到目标体积）、文件选择统一 `async throws` 封装（含安全作用域资源访问）。
- **接口与工程化**：制定命名、SemVer 与兼容性策略——稳定 facade + 协议、可选参数扩展、废弃过渡，业务侧升级不改调用代码；配套接入文档与示例；配置 Git Hooks（pre-commit / commit-msg）门禁与打包发布脚本，SDK 发布从手工操作变为一条命令。

### 海南辣椒红 · iOS 工程师
*2021.09 – 2023.09 ｜ 深圳*

- **「天下有约」**：负责首页、动态、消息、任务中心等核心模块；实现推荐流、图文发布、IM 会话与未读回执，配合心跳、重连、去重、离线补偿与草稿保留，做到弱网可用、失败可恢复。
- **「赚优优」**：打通身份证 OCR + 活体检测的实名验证全流程，并实现请求加密、定位、即时通讯、图片加载与多级缓存。

### 埃森哲 · iOS 工程师
*2020.03 – 2021.08 ｜ 深圳*

- **华为运动健康**：负责发现频道、轻断食与个人中心；独立完成曲线图表（按像素密度抽稀 + 复用绘制层，只重算变化区间）、动画与多语言适配；基于 CoreBluetooth 完成设备扫描过滤、特征订阅、帧解析与断连重连。
- **WeLink**：负责消息模块与新版视图改版，覆盖单聊/群聊、转发/收藏/撤回/删除与引用回复，配合已读回执、未读角标与消息统计形成触达闭环；处理长连接重连、离线补偿、消息去重排序，以及数据库多线程访问与版本迁移。

### 融易科技 · iOS 工程师
*2017.09 – 2020.03 ｜ 深圳*

- **「捷利交易宝」**：负责首页、新闻、新股通与个人中心；冷启动先读本地快照再由 Socket 增量推送刷新，行情从轮询改为推送，避免首屏空白与重复全量请求。
- **基础能力**：设计原生–Web 桥接协议，统一 JS 调用入口与回调约定；整合推送/分享/登录链路供多业务复用。

### 金致远科技 · 前端 / 小程序 / iOS 工程师
*2014.09 – 2017.08 ｜ 深圳*

- **iOS 客户端**：负责架构设计与核心功能开发；与硬件部门协作从零制定蓝牙设备通信协议，解决扫描过滤、特征 ID 确定与 OTA 固件升级。
- **小程序**：独立交付商家售后平台与工具类小程序（自定义蓝牙协议、社区与个人中心）。

---

## 开源项目

### [BearTools](https://github.com/bearoops/bear-tools) · 独立作者
*2026.03 – 至今 ｜ Swift 5.9 / Objective-C / SwiftUI ｜ Apache 2.0 ｜ v0.1.0*

> 面向 Apple 平台的 Swift / Objective-C 基础工具库，SwiftPM 与 Xcode 双集成，把多端项目沉淀的通用能力做成可复用底座。

- **命名空间与基础能力**：Swift 扩展统一挂在 `.bear` 命名空间避免污染系统类；环境配置与机型映射、[mmap 固定上限日志写入器](details/详情-组件库与SDK.html#components-s4-1)（按页 `MS_ASYNC` 批量回写、上传前 `MS_SYNC` 落盘）、MIME 解析与 `UTType` 互转、相册 / 相机 / 文件 App 的 `async` 选择入口。
- **解码与运行时**：从 `CIQRCodeDescriptor.errorCorrectedPayload` 按 ISO/IEC 18004 比特流还原二维码内容，保留原始字节兼容 GBK / GB18030（见 [扫码组件 §6](details/详情-组件库与SDK.html#components-s6)）；敏感页面防截屏 / 防录屏、手写签名采集、内存与主线程卡顿监控；Swift Testing **43 用例**（MIME / MmapFile / QRCodeParser）。

### [BearHttpServer](https://github.com/bearoops/BearHttpServer) · 独立作者
*2026.11 – 至今 ｜ Swift 5.9 / Network.framework ｜ MIT ｜ v0.5.0*

> 面向 Apple 平台的零依赖 HTTP/1.1 服务器，可嵌入 iOS/macOS 提供本地或局域网服务。

- **协议与并发**：`NWListener` / `NWConnection` 连接与资源上限；HTTP/1.0/1.1、keep-alive、chunked、`Expect: 100-continue`、TLS/HTTPS；带背压流式响应，`actor` + `async/await` 并发。
- **可靠性与工程**：优雅关闭等在途请求、响应头 CR/LF 清洗；SwiftPM + CI + SemVer，Swift Testing **92 用例**，**用变异测试验证断言有效性**，按 spec → plan → code 推进。

### [流式 AI 对话 Demo](https://github.com/bearoops/demo-flutter) · 独立作者
*2026.12 – 至今 ｜ Flutter 3.50 / Dart 3.14 ｜ v1.0.0 ｜ [在线演示](https://bearoops.github.io/demo-flutter/)*

> AI 客户端作品集：一套 UI / 解析 / 重试覆盖 iOS、Android、Web，默认 Mock 零配置，也可接 OpenAI 兼容流式接口。

- **流式与可靠性**：手动 SSE 分帧 + 条件导入；指数退避按错误类型分流、partial 续传、切后台快照落盘与冷启动恢复。
- **数据与质量**：`sqflite` 会话与草稿、6 类错误分类、上下文预算裁剪；`flutter analyze` 0 issue、**160+ 测试通过**、GitHub Pages 发布。

### [FFmpegKit / BearDemo](https://github.com/bearoops/FFmpegKit) · 独立作者
*2026.12 – 至今 ｜ Swift 5.9 / FFmpeg 9.0.3 / AVFoundation / VideoToolbox ｜ MIT*

> iOS / macOS 音视频演示工程与纯 Swift 桥接库，同一任务在 FFmpeg、AVFoundation、底层硬件框架三层对照耗时与产物。

- **桥接与示例**：`FFmpegProbe` / `FFmpegTranscoder` 门面统一「解封装 → 解码 → 滤镜 → 编码 → 封装」管线，`AVIOInterruptCB` 中断阻塞 IO；16 个 FFmpeg + 6 个 AVFoundation 配对 + 4 个 VideoToolbox / AudioToolbox 示例。
- **工程与合规**：自编译精简 arm64 `FFmpeg.xcframework`（LGPL 2.1+，无 GPL 组件），SwiftPM / Xcode 双集成，模拟器自动退回 `mpeg4`。

### [OpenGLKit](https://github.com/bearoops/OpenGLKit) · 独立作者
*2026.12 – 至今 ｜ SwiftUI / OpenGL ES 3.0 / Metal ｜ MIT*

> 双后端图形渲染示例集：9 个经典示例各配 OpenGL ES 3.0 与 Metal 完整实现，共用几何与矩阵，App 内一键切换对照 API。

- **架构与覆盖**：`GLExampleRenderer` / `MetalExampleRenderer` 统一生命周期，`CAEAGLLayer` 与 `MTKView` 画布，`simd` 矩阵与几何共用；覆盖管线、光照、混合、FBO 后处理、实例化、粒子。
- **工程深度**：处理 NDC 深度差异、Metal uniform 256B 对齐、深度附件匹配与 GL 资源释放时机，Metal API Validation 下验证通过。

---

## 教育背景

**湖南科技大学** ｜ 本科 ｜ 2010 年入学
