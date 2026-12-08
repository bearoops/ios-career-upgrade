# 李招雄

> 📌 **内部导航（仅 workbench，投递版 HTML/PDF 不含此块）**：面试被问到简历细节时，用 [简历条目-详细内容速查.md](简历条目-详细内容速查.md) 30 秒定位到文档/源码/关键词。

**iOS 工程师 / 移动端架构（金融综合）**

📱 15014134223 ｜ ✉️ 164508906@qq.com ｜ 📍 深圳 ｜ 本科 ｜ 12 年经验

关键词：Flutter / Swift / SwiftUI / Hybrid 容器 / SDK 组件化 / 金融安全合规 / AI 客户端 / 开源 / SDD / OpenSpec / Appium / 自动化测试 / Scurm

> 12 年移动端从业经历，近 3 年主导香港中银 Hybrid 前端架构与金融级 iOS SDK 组件库建设：从 0 到 1 交付 8 个可复用 SDK，覆盖全行系统 App；独立负责中银人寿 SwiftUI App 的登录认证、设计系统与网络层；熟悉金融合规（防截屏/录屏、全链路接口加解密、证书与密钥交换）。业余独立开发并开源 BearHttpServer 与流式 AI 对话 Demo。

---

## 核心能力与技能

- **架构与 iOS**：Swift（Swift Concurrency：actor / async-await）、Objective-C、JavaScript / TypeScript、Python（脚本）；SwiftUI、UIKit、Core Animation、Auto Layout、自定义控件与 Modifier；MVVM、分层架构（Repo / Request / Response）、协议化 TDD、模块化（Framework / XCFramework）、性能优化（预加载 / 预渲染、首屏数据持久化）。
- **金融安全**：防截屏/录屏、AES/RSA 加解密、证书校验与密钥交换、请求全链路加密、生物识别与 SSO。
- **网络与数据**：URLSession、Socket 订阅、Network.framework / NWListener、HTTP/1.1 协议实现、SQLite / CoreData（多线程与迁移）、加解密链路。
- **Hybrid / 跨端**：Hybrid 容器、JSBridge（25+ 能力）、离线包多版本管理、Cordova、微信小程序；Flutter 3.50 / Dart 3.14（SSE 客户端）。
- **AI 客户端**：SSE（`dart:io HttpClient` / `package:http` 条件导入）、`Stream` 订阅 + `StringBuffer` 逐字渲染、`ListView.builder` 懒加载、`flutter_markdown`、`sqflite`、Token 用量。
- **AI 应用与工程化**：`spec → plan → code` 工作流、AI 辅助上线审查与变异测试；Git Hooks、CocoaPods / 私有 Pod、XCFramework 打包、SwiftPM、GitHub Actions CI、Swift Testing、SwiftLint、Appium。
- **多媒体**：PDFKit、AVFoundation、二维码识别（多码 / GBK 解码）。

---

## 工作经历

### 港中银前端架构项目 · iOS / 负责人 / 前端架构师 / 主程
*2023.09 – 至今 ｜ 深圳中银香港 · 驻场*

> 亮点：1、主导项目，技术攻关，了解项目每个细节，能重新从0到1搭建整个项目；2、积极探索新技术，包括行内AI辅助开发、自动化测试等

- **架构搭建/核心能力落地**：从0到1，搭建和开发HybridSDK。主导项目迭代，落地js bridge、SailDesign等核心能力，与三端同事讨论并制定通用型的JSAPI，满足通用、易用、易扩展的诉求。
- **自动化测试流程搭建**：核心接口单元测试、用 Appium 搭建自动化测试框架覆盖核心流程，代码覆盖率60%。
- **离线包管理模块**：与Android、Vue、后端一起讨论设计Hybrid离线包管理的技术方案。
- **业务交付**：基于Scrum研发模式，保质按时完成开发并交付需求。今年也开始使用行内AI模型，使用SDD研发流程，实现多端逻辑统一和提高开发效率。 

### 中银人寿 App · SwiftUI 核心开发者
*2023.09 – 至今 ｜ 港中银项目子团队*

> 亮点：1、0～1搭建并独立开发金融类App项目；2、选用SwiftUI技术栈，提高开发效率，以及代码的可读性和可维护性。

- **容器化的项目框架搭建**：技术选型、启动流程、UI架构设计。
- **登录认证**：登录、注册、忘记密码、SSO 单点登录、生物识别（Face ID / Touch ID）、MaskedID 输入框、图形 / 短信验证码（含语音播报）全链路实现。
- **网络层**：APIService 统一请求入口 + BaseAPIRepo / Request / Response 三层抽象，统一错误码与提示映射，覆盖 **20+ 业务接口**。
- **Hybrid 与安全**：实现 **25+ JSBridge 能力**（App 信息、登出、字体缩放、多语言、权限、通讯录、离线包信息、PDF 打开、原生跳转、分享、弹窗、MFA、文件上传、日志等），通过 AES 加密封装与 JavaScriptCrypto 桥接满足安全评审要求。
- **设计系统与组件**：建立 SwiftUI 设计系统抽象 UI 与视觉规范；动态高度 BottomSheet、统一弹窗与全局 Loading 被后续业务页直接复用。

### 金融级 iOS SDK 组件库 · 架构负责人
*2023.09 – 至今 ｜ 港中银项目*

> 亮点：1、组件业务覆盖全。涉及银行、人寿、行家等金融类Hybrid App的公共组件需求，包括加密、防截屏、扫码、协议、PDF 预览、手写签名等；2、精通业务特性诉求；3、0～1开发；4、接口两端统一，规范易用。

- **从 0 到 1**：设计并交付 **8 个独立 Framework SDK** —— Crypto（AES-128、RSA-OAEP 加解密、PKCS1v15 签名验签）、AntiCapture（敏感页面防截屏/录屏）、QRCode（二维码识别，支持多码同时识别、二维码物件识别、GBK 内容解码）、Agreement（PDF 协议预览 + 滚动到底校验 + JS 桥接）、PDF 预览、手写签名（手写笔迹采集 + 签名图片生成）、Networking / Certificate —— 按需集成、按版本发布，支撑港中银全系 App 统一接入与并行迭代。
- **接口与工程化**：制定命名、SemVer 与兼容性策略，业务侧升级无需改调用代码；配置 Git Hooks（pre-commit / commit-msg）门禁与打包发布脚本，SDK 发布从手工操作变为一条命令。

### 海南辣椒红 · iOS 工程师
*2021.09 – 2023.09 ｜ 深圳*

- **「天下有约」**：负责首页、动态、消息、任务中心等核心模块；实现推荐流、图文发布、IM 会话与未读回执，配合心跳、重连、去重、离线补偿与草稿保留，做到弱网可用、失败可恢复。
- **「赚优优」**：打通身份证 OCR + 活体检测的实名验证全流程，并实现请求加密、定位、即时通讯、图片加载与多级缓存。

### 埃森哲 · iOS 工程师
*2020.03 – 2021.08 ｜ 深圳*

- **华为运动健康**：负责发现频道、轻断食与个人中心，独立完成曲线图表、动画、多语言适配与蓝牙硬件连接。
- **WeLink**：负责消息模块与新版视图改版，覆盖单聊/群聊、转发/收藏/撤回/删除与引用回复，配合已读回执、未读角标与消息统计形成触达闭环；处理长连接重连、离线补偿、消息去重排序，以及数据库多线程访问与版本迁移。

### 融易科技 · iOS 工程师
*2017.09 – 2020.03 ｜ 深圳*

- **「捷利交易宝」**：负责首页、新闻、新股通与个人中心；冷启动先读本地快照再由 Socket 增量推送刷新，行情从轮询改为推送，避免首屏空白与重复全量请求。
- **基础能力**：基于 Cordova 设计原生–Web 桥接协议，统一 JS 调用入口与回调约定；整合推送/分享/登录链路供多业务复用。

### 金致远科技 · 前端 / 小程序 / iOS 工程师
*2014.09 – 2017.08 ｜ 深圳*

- **iOS 客户端**：负责架构设计与核心功能开发；与硬件部门协作从零制定蓝牙设备通信协议，解决扫描过滤、特征 ID 确定与 OTA 固件升级。
- **小程序**：独立交付「阿米」商家售后平台与「烁烟」工具（自定义蓝牙协议、社区与个人中心）。

---

## 开源项目

### [BearHttpServer](https://github.com/bearoops/BearHttpServer) · 独立作者
*2026.11 – 至今 ｜ Swift 5.9 / Network.framework ｜ MIT ｜ 当前版本 v0.5.0*

> 面向 Apple 平台的零依赖轻量 HTTP/1.1 服务器，从协议解析到连接管理全部用 Swift 原生实现，可嵌入 iOS/macOS 应用内提供本地或局域网 HTTP 服务。

- **协议与连接**：基于 `NWListener` / `NWConnection` 管理 TCP 连接与资源上限（最大连接数、空闲超时、handler 超时 504）；支持 HTTP/1.0 / 1.1、keep-alive、`Content-Length` 与 chunked 编解码、`Expect: 100-continue`、`HEAD` 无 body 响应。
- **安全与可靠性**：TLS/HTTPS（`SecIdentity` 与 PKCS#12 加载）、响应头 CR/LF 清洗防注入；优雅关闭先停止接入、释放空闲连接，再等待在途请求完成。
- **流式与并发**：带背压的流式请求/响应；服务端以 `actor` + `async/await` 组织并发，Swift Testing 累计 **92 个测试用例**。
- **工程与 AI 实践**：可选 `BearHttpServerRouting` 提供路由与 Query/Cookie 解析；SwiftPM + GitHub Actions CI + SemVer / CHANGELOG；以 `spec → plan → code` 推进，按 P0 / P1 / P2 修复上线就绪问题，用变异测试验证断言，并完成 NSLock → actor 并发重构。

### [流式 AI 对话 Demo](https://github.com/bearoops/demo-flutter) · 独立作者
*2026.12 – 至今 ｜ Flutter 3.50 / Dart 3.14 ｜ v1.0.0 ｜ [在线演示](https://bearoops.github.io/demo-flutter/)*

> AI 客户端岗位作品集：一套 UI、解析与重试逻辑覆盖 iOS / Android / Web，默认 Mock 零配置演示，也可接任意 OpenAI 兼容流式接口。

- **流式内核**：手动 SSE 分帧（半行 chunk / CRLF / 心跳 / 多行 data / `[DONE]`）；IO 用 `dart:io HttpClient`、Web 用 `package:http` 条件导入；`Stream` 订阅 + `StringBuffer` 逐字上屏。
- **可靠性与续传**：指数退避重试按错误类型分流——401 / 400 / 内容审核直接失败，网络 / 429 / 5xx / 超时才重试；重试把 partial 作为 assistant 历史续传；切后台把流式快照落盘，回前台自动续传，冷启动询问恢复。
- **数据与质量**：`sqflite` 保存会话与草稿并迁移旧数据；6 类错误分类、多轮上下文按字符预算裁剪、Token 用量随消息落盘；`flutter analyze` 0 issue、**159 个测试通过**、Web 构建与 GitHub Pages 发布通过。

---

## 教育背景

**湖南科技大学** ｜ 本科 ｜ 2010 年入学
