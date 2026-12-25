# 组件库与 SDK（脱敏版）

> 说明：本文件是从过往工作经历中提炼的**面试可讲技术要点**，已做脱敏——不含客户名称、内部仓库名、内部文档路径与具体业务接口。
> 用途：配合 [简历条目-详细内容速查.md](../简历条目-详细内容速查.md) 使用；面试官问到「8 个 SDK（含基础 SDK）」时按本文件回答。
> 原始资料不随本仓库分发，源码与内部文档不在本仓库内。

---

## 1. 总体背景

面向多条金融业务线的共性需求（日志、防截屏、扫码、协议预览、手写签名、网络、证书），从 0 到 1 设计并交付 **8 个 SDK（含 1 个基础 SDK）**，按需集成、按版本发布，支撑同一 App 体系下各业务线统一接入与并行迭代。

**关键决策**：
- 对外暴露稳定协议 / facade，内部实现可替换——业务侧依赖协议而非具体类；
- 制定命名、SemVer 语义化版本与兼容性策略，业务升级无需改调用代码；
- 新增能力用可选参数或扩展方法，旧接口走废弃（deprecation）过渡，不直接删除；
- 配置 Git Hooks（pre-commit / commit-msg）门禁 + 打包发布脚本，SDK 发布从手工操作变成一条命令。

### 1.1 SDK 契约、版本与兼容策略

**详情（面试官追问时这样展开）**：

- **facade / 稳定协议怎么落地**：每个 SDK 对外只暴露一个 facade 类 + 一组 protocol，业务侧依赖协议不依赖具体实现；内部实现替换、优化都不改调用代码。
- **SemVer 怎么执行**：主版本号=不兼容变更，次版本号=向后兼容新增，修订号=bugfix；业务侧锁定次版本范围，升级不破坏编译；破坏性变更走主版本并给迁移说明。
- **兼容性与废弃过渡**：新增能力用「可选参数 / extension」追加，旧接口先标 deprecated 并保留至少一个版本周期，日志提示替代方案，确认无调用后再删——避免一次性 breaking change。
- **多个功能 SDK、不同版本依赖不同基础库版本怎么管理**：这是依赖治理的难点，按「集成时的兼容处理」与「发布侧的历史版本与依赖管理」两个视角展开，见 [项目难点与解法.md](项目难点与解法.md) §2.1；本节只讲契约与 SemVer 策略。
- **一键发布包含什么**：脚本串起「打 version tag → 构建 framework/xcframework → 校验产物 → 推送到制品库 / Spec 仓库」，配合 pre-commit / commit-msg 门禁，发布从手工十几步变成一条命令且可追溯。

---

## 2. 八个 SDK 的技术要点

| SDK | 能力 | 关键接口 / 算法（面试可讲） |
|---|---|---|
| 日志（Logger） | 文件日志 + 崩溃捕获 + 上传策略 | mmap 按页批量落盘（`msync(MS_ASYNC)`）；崩溃抓栈写沙盒 + `kill(SIGKILL)` 防重复捕获；连续启动崩溃用 `dispatch_group` 等上传完再启动；上传策略位掩码 |
| AntiCapture | 敏感页面防截屏 / 防录屏 | `secureTextEntry` 安全 canvas；页面级重定向 `addSubview`，window 级重挂 layer；SwiftUI 用 `UIViewRepresentable` 桥接 |
| QRCode | 二维码识别（**已脱敏表述**） | 多码同时识别、二维码物件识别、GBK 内容解码——通过指定 `CFStringEncoding` 重新解码原始字节，解码失败走回调兜底 |
| Agreement | PDF 协议预览 + 滚动到底校验 + JS 桥接 | 本地 / 在线 PDF 预览；PDFKit 翻页与到底回调；原生确认动作通过 JS 桥接暴露给 H5 |
| 手写签名 | 笔迹采集 + 签名图片生成 | 自定义 View 采集笔画，导出 UIImage |
| Networking | 统一网络层 | 统一请求入口 + 回调契约，供多业务复用 |
| Certificate | 证书处理与密钥交换 | 证书校验、RSA 密钥交换；批量证书包下载后 gzip 解压 + tar 解包，再加载证书项 |
| 基础 SDK | 公共底座 | 安全取值 / 环境配置 / 日志门面 / 权限 / 文件 / 内存 / 语言与存储注入协议；对应 §5 |

> **注意**：简历早期版本写「银行卡 OCR」，现已更正为**扫码 SDK**（二维码识别 + 物件识别 + GBK 解码）。面试按扫码能力讲。

**详情（面试官追问时这样展开）**：

- **QRCode 的 GBK 解码怎么做**：系统默认按 UTF-8 解码二维码字节流，遇到 GBK 内容会得到乱码或失败；做法是保留扫描出的原始字节，按约定的 `CFStringEncoding`（GBK / GB18030）重新解码，仍失败则通过 `decodeStringFailed` 回调把原始 model 抛给业务兜底；多码同屏识别靠一次扫描返回多个结果，物件识别用元数据里的坐标/类型区分。
- **乱码根因与内容还原（排查实录）**：同事反馈扫码乱码、微信也提示无法识别但「复制」出来文字正确，判断是编码问题；难点在于系统接口只给**纠错后的数据**，需按二维码编码规则（模式指示 → 字符长度 → 按模式编码 → 结束符 / 对齐 / 填充）自行从比特流还原内容数据——关键是「从任意 bit 偏移读取任意长度数值」（`readBitsWithOffset:length:`）；网上示例只支持 Byte 模式，我补齐了 Numeric / Alphanumeric / Byte 三种模式的解码；还原后用 `GB_18030_2000` 成功解码，组件化时先探测 GBK、命中则用 GBK 解码，否则走 UTF-8。
- **Agreement 滚动到底校验怎么做**：用 PDFKit 渲染协议，监听 scrollView 的 contentOffset，到底部（末尾一页可见且滚动到阈值）才允许「确认已阅读」按钮可点；原生确认动作通过 JS 桥接暴露给 H5，H5 页面也能触发原生校验。
- **手写签名怎么做**：自定义 View 用 `CGMutablePathRef` 记录笔迹，`touchesMoved` 时取上一个点与当前点的中点，用二次贝塞尔（`addQuadCurveToPoint`）把折线抹平，`drawRect` 里描边渲染。导出图片时先取笔迹 boundingBox 与画布求交，支持两种尺寸口径——整块画布尺寸，或笔迹尺寸向外扩一个线宽；用 `UIGraphicsImageRenderer` 把 layer 渲染出来。重签即重建路径；还做了无障碍：滑入 / 滑出画布边界时用 `UIAccessibilityAnnouncementNotification` 播报提示。
- **Certificate 的批量证书包怎么处理**：证书更新走批量下载，拿到的是 `tar.gzip` 归档；组件先把下载文件落到本地，gzip 解压得到 tar，再 tar 解包到目标目录，最后从解包目录加载证书项。解压/解包属于 Certificate 组件，不在业务网络层或 Hybrid 桥接里。

---

## 3. 网络与证书组件：接口全链路安全

（这是 Networking / Certificate 组件的内容，属于业务 API 网络层，不属于 Hybrid 桥接；Hybrid 侧的加解密只用于离线包下载安全。）

**链路**：证书处理 → 密钥交换 → 请求 Body 加解密。

### 3.1 证书组件

**能力**：统一管理内置与远程下发的 SSL 证书（DER 格式 `.cer`），提供证书解析、按域名增量下载、批量打包下载（`tar.gz`）、以及服务端信任校验的锚点来源。

**关键设计（面试官追问时展开）**：
- **证书解析**：用 OpenSSL 读 X509，分别取 Subject CN 与 SAN 里的 DNS 域名（两者互不影响，只有 CN 的老证书也能识别）；公钥与有效期只保留 ASN.1 原始字符串，不做日期解析——组件不按有效期过滤证书，过期清理交给业务。
- **本地证书库**：按「CN 优先、无 CN 取 SAN 首项」建索引，同一域名可并存多张证书（`Set` 去重），所以新旧证书并存期内 pinning 自动兼容，轮换不用等旧证书下线。
- **远程下发**：先拉「域名 → 证书地址集合」映射（同一域名可配多个地址），再按域名补齐该域名下**全部**证书；地址表未拉取时自动先拉一次，并发调用合并成一次请求。
- **批量包**：服务端打成 `tar.gz`，下载后 gzip 解压 → tar 解包 → 扫描目录加载证书；解压目录名与协议约定写死，避免各环境目录结构不一致。
- **并发安全**：证书库会被网络线程（信任评估）与下载/解包线程并发读写，统一用锁保护，对外读取返回快照；回调一律在锁外触发，避免死锁。
- **下载去重**：同一 URL 并发调用合并为一次请求、共享回调；已成功的 URL 记入集合不再重下；删除证书时同步清掉该域名的「已下载」标记——否则会出现「证书被删但 URL 仍标记已下载」导致永久缺证书。

### 3.2 SSL Pinning（信任评估）

**三种模式**：不校验（仅系统信任）、公钥模式（服务端链上任一公钥与本地一致）、整证书模式（服务端链上任一证书字节与本地一致）。

**关键设计（面试官追问时展开）**：
- **系统链校验是强制前置**：所有模式都先跑 `SecTrustEvaluateWithError`，pinning 只是叠加在系统信任之上的额外约束；「信任非法证书」的开关已移除，没有跳过通道。
- **锚点按域名过滤**：只收集证书自身 CN/SAN 命中目标域名的本地证书作锚点，避免 A 域名的证书变成 B 域名的信任锚；过滤后无可用锚点直接判失败——**不退化为「无锚点放行」**，这是 fail-closed 的关键一笔。
- **两种模式的差别**：公钥模式只比公钥，服务端换证书但密钥对不变时不会失效，轮换成本低；整证书模式要求字节完全一致，最严格但一换证书就得同步替换本地文件。生产上一般用公钥模式 + 备用锚点（backup pin），防止主证书轮换导致全量用户失效。
- **自定义策略**：三种模式不够用时子类化重写评估方法，但重写后系统链校验要自己做，组件不再代劳。
- **调试 / 生产用不同 pin**，自签开发证书不阻断开发。
- **Pinning 的边界**：越狱环境可以 hook 掉证书校验，所以它不是绝对防线；价值在于把中间人攻击的门槛从「装个代理证书」提高到「越狱 + hook」，再叠加请求加密，即使传输被截也拿不到明文。
- **生效范围**：pinning 只在 task 级 challenge 生效；session 级 challenge 不要绕过。

### 3.3 加密网络层

**能力**：业务调用与普通 HTTP 完全一致，内部自动完成「换钥 → 请求加密 → 响应解密验签」，证书预取与校验放在 TLS 握手阶段。

**关键设计（面试官追问时展开）**：
- **密钥体系**：App 启动生成一对 RSA 密钥（1024 位）；服务端公钥通过换钥接口拿，用内置公钥加密 App 公钥上传、服务端回包下发自己的公钥；会话密钥**每次请求即时随机生成**（16 字节），不长期驻留。
- **换钥单飞**：换钥用共享 Task 做去重——并发请求同时发现没有服务端公钥时，只有一个真正发请求，其余 await 同一个 Task，避免启动瞬间打出一串换钥请求。
- **请求加密**：用服务端公钥以 PKCS1 加密本次的会话密钥，用会话密钥以 AES-128 加密 JSON body，再按固定字段顺序拼签名串做 SHA-256 后 RSA 签名；字段顺序固定是为了前后端算出的签名串完全一致。业务侧只声明 Request/Response 模型，完全接触不到明文收发那一段。
- **响应解密**：先验签（用服务端公钥验 SHA-256 摘要签名），验签通过才用 App 私钥解出会话密钥、再 AES 解业务数据；验签不过直接判失败，不返回半解密内容。
- **并发模型**：换钥、加密、请求构建收敛到同一个 actor 上串行执行，避免共享密钥状态被并发改写。
- **双接口**：completion 与 `async throws` 两套入口，加密与校验逻辑完全一致；async 版本返回解密后的业务对象，失败抛统一错误。
- **评审注意点**：换钥响应的签名要用可信的内置公钥验证；如果拿响应里的公钥验自己，等于自证，无法防中间人替换整个响应。

### 3.4 初始化顺序与开关粒度

- **顺序强制**：证书组件必须先于网络组件初始化，网络组件初始化时读证书组件的「已配置」标志，未配置直接崩溃——把顺序错误从「运行期偶发校验失败」提前到「启动即暴露」。
- **开关两级**：全局开关（是否加密、是否跳过校验）+ 实例级开关；实例级为 nil 时回落全局，非 nil 时覆盖（可 true 可 false）。不再靠请求头传开关，避免业务侧漏传或误传。
- **下载链路 fail-closed**：证书组件自身下载证书时也走信任评估，校验不过直接取消连接，不回落系统默认校验——与 Android 端行为对齐。

### 3.5 「100% 接口加解密覆盖」怎么做到无遗漏

- 不靠人自觉，靠**架构强制**：加解密收敛到统一网络层入口，所有业务请求必须走这个入口；
- 业务侧只声明 Request / Response 模型，不接触加解密细节；
- 加一层自动化校验：CI / 单测扫描所有 API 定义，断言都经过加密入口；
- 证书处理与密钥交换收敛到同一个 Certificate / Networking 组件，避免各业务线算法不一致。

**为什么这不是一个「难点」**：安全是**工程结果**，不是编码约定——只要有一处业务侧裸调 `URLSession`，「100%」就是假的。真正要处理的是三个边界：证书轮换期新旧证书并存、启动瞬间并发请求打出换钥风暴、初始化顺序错了只表现为运行期偶发校验失败。这些都有确定的机制兜底（见 §3.1 / §3.3 / §3.4），不是靠临场解决的难题。

**详情（面试官追问时这样展开）**：
- **CI 全链路覆盖校验怎么做**：写一个扫描测试遍历所有 API 定义，断言每个接口都走统一网络层封装（比如都经过统一加密入口、没有裸调 URLSession），新增接口漏接就直接构建失败——「100%」是被测试守住的工程结果，不是靠人自觉。
- **证书轮换怎么兼容**：证书按域名建库，同一域名多张证书并存，轮换期自动兼容；生产用公钥模式 + 备用锚点，不必等全量用户更新本地证书文件。
- **换钥风暴怎么避免**：共享 Task 单飞，并发请求只发一次换钥；会话密钥每请求随机生成（见 §3.3）。
- **初始化顺序怎么守**：证书组件先于网络组件初始化，未配置直接启动即崩，把顺序错误从偶发校验失败提前暴露（见 §3.4）；信任评估无可用锚点直接判失败，fail-closed。

**怎么验证**：「100%」由 CI 扫描守住；生产用公钥模式 + 备用锚点，证书轮换不必等全量用户更新本地文件。

**面试一句话**：「把 100% 覆盖做成架构强制 + CI 校验，而不是口头规范；真正容易出事的是证书轮换、换钥并发和初始化顺序这些边界。」

---

## 4. 日志组件

> 日志组件是 8 个 SDK 之一，面试被问到日志能力时按本节回答。正文已脱敏，不含客户名称、内部仓库名与业务标识符。


**输出分路**：控制台 + 文件 + 额外的自定义文件输出，多路可同时开；按级别掩码与来源（App / SDK / Web / JSSDK）过滤。

### 4.1 mmap 文件写入

文件用 `mmap` 映射到内存，写入走 `memcpy` + 偏移量，按页做 `msync(MS_ASYNC)` 批量落盘，避免每条日志一次系统调用；文件达到上限停止写入，App 终止时 `munmap` 并同步未落盘页。

**原理**：`mmap` 把文件映射进进程虚拟地址空间，由 vnode pager 按需调页；写入即写内存，不产生系统调用，也没有用户态 → 内核态的数据拷贝。注意这不等于「绕过磁盘 IO」——Apple 的 UBC（Universal Buffer Cache）是全局统一缓存，`read` / `write` 同样落在 UBC 上，`mmap` 只是把 UBC 的页直接映射到地址空间，**省掉的是 syscall 与拷贝，不是落盘本身**。

**关键 API**：`MAP_SHARED` 表示写回文件；`msync` 的 `MS_ASYNC` 只把回写排队、立即返回，`MS_SYNC` 阻塞到落盘；`addr` 必须页对齐，`MS_ASYNC` 不能与其他 flag 组合。

**与 FileHandle 对比**

| 维度 | mmap | FileHandle |
|---|---|---|
| 写入路径 | 写映射内存，无 syscall、无额外拷贝 | 每次 `write` 一次 syscall，数据拷进 UBC |
| 扩容 | 需 `ftruncate` 预分配，写满即停 | 自动追加，无需预分配 |
| 随机访问 | 偏移量即指针，随机访问同样便宜 | 顺序追加自然，随机要 `seek` |
| 落盘时机 | `MS_ASYNC` 只排队，崩溃可能丢脏页；`MS_SYNC` 阻塞到落盘 | syscall 返回即进 UBC，同样非强制落盘；`synchronizeFile()` 可强制 |
| 边界风险 | 映射期间文件被截断 → SIGBUS | 无此问题；老 API 抛 OC 异常，新版返回 error |
| 异步支持 | 不适用 | 读侧有 async/await，写侧支持弱；短写不通过高层 API 暴露 |
| 适用场景 | 固定大小、高频小写入的普通日志 | 通用文件 IO、需要增长、追求简单可靠 |

**三个坑**：
- **预分配 + 预触碰**：映射区大小固定，启动时 `ftruncate` 到上限、写满即停；先把映射页触碰一遍，避免首次写入时缺页抖动；
- **`MS_ASYNC` 不是持久化保证**：进程异常终止时最后一批脏页可能丢失，日志场景接受这个上限，关键数据改用 `MS_SYNC`；
- **不要在映射期间 truncate 文件**：访问超出文件末尾的映射页会收到 SIGBUS 直接终止进程；`munmap` 前先用 `MS_SYNC` 同步未落盘页。

**面试一句话**：「日志是高频小写入，FileHandle 每条一次 syscall 加一次拷贝；mmap 把 UBC 页直接映射进地址空间，写入变成纯内存操作，按页 `msync` 摊薄回写成本。代价是必须预分配固定大小、处理 SIGBUS 与脏页丢失，所以它只用于普通日志；崩溃日志走独立的同步写文件链路。」

### 4.2 崩溃捕获

**OC 层（原有方案）**：注册 `NSSetUncaughtExceptionHandler`，崩溃时把异常名 / reason / 调用栈写到沙盒 Caches 目录；先备份并回调原有 handler，再 `kill(SIGKILL)` 防止后续 SIGABRT 被重复捕获。

**边界要说清**：这个 handler 只接 Objective-C 的 `NSException`（`@throw` 与系统抛出的未捕获异常）。它接不到 Swift 的 `fatalError` / 强制解包 nil / 数组越界——那些是 Swift runtime trap，最终表现为 SIGTRAP 或 SIGABRT，不是 NSException；也接不到 C 层的野指针、非法指令、除零，那些是 BSD 信号。

**异常的四层链路**：硬件异常 → Mach 异常（`EXC_BAD_ACCESS` / `EXC_BAD_INSTRUCTION` / `EXC_ARITHMETIC` / `EXC_BREAKPOINT`）→ BSD 信号（`SIGSEGV` / `SIGBUS` / `SIGILL` / `SIGFPE` / `SIGTRAP` / `SIGABRT`）→ 应用层。注意 `NSException` 是 ObjC 运行时机制，不是 Mach 异常；未捕获时 runtime 调 `abort()`，才转成 SIGABRT / EXC_CRASH。

**补齐方案：三层同时挂**

| 层 | 手段 | 覆盖范围 |
|---|---|---|
| OC 运行时 | `NSSetUncaughtExceptionHandler` | 未捕获的 `NSException` |
| BSD 信号 | `sigaction` 注册 `SIGSEGV` / `SIGBUS` / `SIGILL` / `SIGFPE` / `SIGTRAP` / `SIGABRT`，配 `sigaltstack` 备用栈 | C 层野指针 / 除零 / 非法指令；Swift runtime trap（SIGTRAP / SIGABRT） |
| Mach 异常 | `task_set_exception_ports` 注册 `EXC_BAD_ACCESS` / `EXC_BAD_INSTRUCTION` / `EXC_ARITHMETIC` / `EXC_BREAKPOINT` | 比信号多拿到异常类型与细粒度 code，便于区分野指针与保护页 |

**两个关键坑**：
- **不接 `EXC_CRASH`**：abort 时接它会让进程死锁在不可断等待，SIGABRT 交给 BSD 信号层处理即可；
- **handler 内只做 async-signal-safe 的事**：`write` / `open` / `_exit` 可以，`malloc` / `NSLog` / ObjC 消息 / Swift 字符串都不行（不可重入，容易二次崩溃）。崩溃日志走独立链路：用已打开的崩溃日志文件描述符直接 `write` 信号号、指令指针与寄存器上下文，不走 mmap 的延迟回写；符号化与堆栈解析留到下次启动再做。

**双通道去重**：Mach 异常与 BSD 信号可能先后到达，用原子标记保证只落一份；写完恢复默认 handler 并重抛信号（`signal(sig, SIG_DFL); raise(sig)`），让系统按默认行为终止并生成崩溃报告，不试图恢复现场。

**为什么这么设计**：崩溃现场必须同步落盘，异步写来不及；单一 handler 覆盖不了三种崩溃来源——OC 异常、Swift runtime trap、C 层信号走的是不同通路，所以按层各挂一个捕手，再靠去重与重抛收敛成一份报告。

### 4.3 连续启动崩溃识别

用 NSUserDefaults 计数崩溃次数，超过阈值判定为「启动即崩溃」，用 `dispatch_group` 等宿主提示 + 日志上传完成后再继续启动（避免崩溃—重启死循环里日志来不及上传）；正常启动与上传并行，5 秒后清计数。

**为什么这么设计**：只靠「上次崩溃过」会误伤偶发崩溃；连续计数才定位到「启动即崩」的死循环，而这类场景恰恰最需要把日志送出去再重启。

### 4.4 上传策略位掩码

启动 / 回前台 / 出错三态可组合，命中时上传对应日志；额外输出用 configId 管理，配置 ID 与目录都校验唯一性、目录必须在沙盒内，上传成功的日志文件由组件删除。

**为什么这么设计**：三个时机不是互斥的，位掩码让「启动 + 出错」这类组合不用增加分支；目录必须在沙盒内是安全边界，防止配置被篡改成读外部路径。

### 4.5 堆栈信息获取

崩溃和卡顿都要「拿栈」，但时机完全不同：崩溃时进程即将终止，只能同步写裸地址；卡顿时进程还活着，可以暂停主线程取完整栈、现场符号化，但必须控制采样开销。

**崩溃时堆栈获取（两条路，取决于崩在哪一层）**：

- **OC 异常走 `NSException`，直接拿现成栈**：`NSSetUncaughtExceptionHandler` 的回调参数就是 `NSException`，它自带 `callStackSymbols`（字符串形式的符号栈，格式由 `backtrace_symbols()` 决定）和 `callStackReturnAddresses`（裸地址数组，`NSNumber` 包 `NSUInteger`）。**这两个属性是在异常抛出的那一刻就抓好的**，不是回调时才取，所以比事后回溯更贴近现场。回调运行在 OC 运行时里、不是信号上下文，可以正常调 Objective-C 方法——直接 `[exception callStackSymbols]` 拼字符串落盘即可，简单且多数时候自带符号；符号不全时再用 `callStackReturnAddresses` 配合 dSYM 补。
- **Swift trap / C 信号走 handler，只能拿裸地址**：信号 / Mach handler 里**不能符号化**——`dladdr`、Objective-C 消息、`malloc` 都不在 async-signal-safe 清单里，所以这里用不了上一行的 `callStackSymbols`；
- 做法是从 handler 的 `ucontext_t` 读 PC / LR / SP，沿帧指针链回溯若干帧（优化构建可能省略帧指针，完整展开依赖 unwind 表，handler 里未必可行，至少保住 PC 和头几帧）；
- 同时记录各二进制镜像的 **UUID + 加载基址（slide）**，和裸地址一起用 `write` 同步落进崩溃日志文件；
- 下次启动再用 dSYM 做离线符号化——地址到函数名的映射必须有「对应版本的 dSYM + 当时的 slide」才能还原，缺一不可。

**卡顿时堆栈获取**：
- **检测**：主线程 RunLoop 加 Observer，盯 `kCFRunLoopBeforeSources` / `kCFRunLoopAfterWaiting` 两个状态；另起监控子线程用信号量等状态变化，超时（常见 2–3 秒，须小于系统 Watchdog 阈值）仍无变化即判定卡顿；
- **取栈**：监控线程拿不到主线程栈，用 `pthread_kill` 给主线程发自定义信号，主线程的信号处理器里 `backtrace` 取地址，写完用信号量通知监控线程继续；也可用 `task_threads` + `thread_get_state` 取各线程上下文再逐个展开；
- **降噪**：同一处卡顿会连续多次命中，所以把新栈与上次比对，相同就跳过，并按斐波那契数列拉长检查间隔（退火）；否则主线程真卡死时会反复写快照文件；
- **取最耗时的栈**：超时那一刻的栈不一定是元凶（耗时操作可能已经结束）。用环形缓冲每 50ms 采样一次主线程栈、保留最近约 20 个，命中卡顿时从缓冲里挑重复出现次数最多的那段，而不是只看当前帧；
- **开销控制**：采样本身有成本（公开方案实测约 3% CPU），只在调试 / 灰度开启，线上按配置开关。

**为什么这么设计**：崩溃取栈求「快且安全」——进程要死了，只写裸地址 + 镜像 UUID，符号化推迟到下次启动；卡顿取栈求「准且不扰民」——进程还活着，能拿完整栈并现场符号化，但要靠退火 + 环形缓冲 + 开关把采样开销和重复上报压下去。

---

## 5. 基础 SDK（公共底座）

> 这一层是 8 个 SDK 中的基础 SDK，承载上面另外 7 个业务 SDK 的公共能力：环境配置、日志门面、安全取值、权限、图片与文件处理。面试被问到「这些 SDK 的公共底座怎么做的」时按本节回答。

**定位与依赖方向**：
- 基础库只依赖系统框架，不依赖任何业务组件；上层 SDK（网络、证书、存储、Hybrid）都依赖它，形成单向依赖，不会出现循环。
- 需要上层能力时（例如多语言、本地存储），基础库只定义 **协议**（如「语言注入」「存储注入」），由宿主或上层组件实现后注入——基础库不认识具体实现，避免反向依赖（落地方式与优缺点见 §5.7）。

### 5.1 防崩溃的安全取值

金融 App 的服务端字段类型不稳定（同一个字段有时是数字、有时是字符串、有时是 null），直接强转或 KVC 赋值很容易崩。做法是提供一套**带默认值的强类型取值**：

- `objectForKey` 把 `NSNull` 统一归一成 `nil`，业务侧不用到处判 `isKindOfClass`；
- 数字、布尔、`CGPoint / CGSize / CGRect / UIEdgeInsets` 等都有「取不到就给默认值」的版本，字符串形式的数字（含 `"true" / "yes" / "y"` 这类）也能正确解析；
- 数组提供越界安全取（`objectOrNilAtIndex`）与空值保护的 append / pop；
- 模型基类统一走 KVC 赋值，并**显式忽略未定义 key 与 nil 值**——服务端多返回字段、少返回字段都不会崩。

**一句话**：把「类型不符 → 崩溃」变成「类型不符 → 取默认值」，这是金融 App 稳定性的第一道防线。

### 5.2 环境配置与日志门面

- 环境枚举只有生产 / SIT / UAT 三档，**只允许初始化一次**（重复调用直接忽略），避免运行期被改环境；
- 日志统一走一个门面：Swift 侧 `debugPrint`、OC 侧 `SBLog`，两者都读同一个环境配置，**生产环境直接静默**——不需要每个调用点自己判断 `#if DEBUG`；
- 机型标识与营销机型名分开：底层拿 `uname` 的 machine 串，再查内置映射表转成可读机型名，映射表懒加载并缓存。

### 5.3 权限统一入口

把相机、相册、定位（使用中 / 始终）、推送、麦克风、通讯录收敛到一个管理器：

- 先查当前状态，**只有「未决定」才真正弹系统授权**，已决定直接回调结果——避免重复弹窗或状态误判；
- 各系统框架的状态枚举统一映射成一套业务状态（授权 / 拒绝 / 受限 / 未决定 / 部分授权），相册的「Limited」单独保留，不粗暴当成已授权；
- 所有回调统一切回主线程，业务侧不用关心系统回调在哪个队列。

### 5.4 图片与文件处理

- **图片压缩是两步**：先按最长边降采样（`CGImageSourceCreateThumbnailAtIndex`，顺带修正 EXIF 方向），再以 0.1 为步长循环降质量，直到体积落到目标 MB 以下——只降质量不降尺寸，或只降尺寸不控体积，都达不到上传要求；
- 压缩、降采样都提供 `async` 版本，内部丢到 detached task，避免大图压缩卡主线程；
- **文件选择统一封装成 `async throws`**：相册、相机、文件 App 三个入口，取消时抛统一错误而不是静默不回调；从文件 App 取文件要 `startAccessingSecurityScopedResource` 后再拷贝到临时目录，用完立即释放安全作用域——不这么做会拿到一个随时失效的 URL；
- 文件 MIME 从系统 UTI 反推，不靠扩展名硬猜。

### 5.5 其他常用工具

- **版本号比较**：按 `.` 分段转 int 逐段比，段数不同时长的为大，避免字符串比较把 `1.10` 判成小于 `1.9`；
- **编码探测**：解码前先按 UTF-8 规则校验字节序列（首字节前缀 + 续字节 `10xxxxxx`），不合法再按 GBK 双字节规则校验，命中哪个用哪个解——比「先试 UTF-8 失败再试 GBK」更准，不会把 GBK 内容解成乱码；
- **畸形 URL 纠正**：有些 H5 链接把 `?` 写在 `#` 后面，解析时把 fragment 里的 query 拆出来归位，保证路由和参数匹配正确；
- **URL 参数子集匹配**：规则里配的参数只要都能在目标 URL 里对上就算命中，规则没配的参数忽略——用于路由 / 鉴权规则的匹配；
- **内存监控**：App 内存取 `phys_footprint`（比 resident size 更接近真实占用），系统可用内存按「空闲页 + 非活跃页」估算；
- **命名空间式扩展**：给系统类型（UIApplication / FileManager / String / UIImage / Data / UIColor / UIView / URLComponents / HTTPCookie / HTTPURLResponse 等）加能力时，统一挂在一个包装器上而不是直接给系统类加方法，避免与三方库或未来系统 API 冲突；
- **UI 便捷**：多 Scene 下找 keyWindow、present 时沿 `presentedViewController` 链找到最上层控制器再弹、按边批量建约束、从 Nib 创建视图时自动去掉 Swift 命名空间前缀。

### 5.6 组件构成与双语言桥接

基础工具库按「公共定义 → 运行时能力 → 安全类别 → 注入协议」四层组织：

| 层 | 主要入口 | 作用 |
|---|---|---|
| 公共定义 | 完成回调、执行状态枚举 | 统一异步回调签名与状态机，避免各 SDK 各定义一套 |
| 环境配置 | 单例配置（`prod / sit / uat`） | 只允许初始化一次；机型标识与可读机型名懒加载缓存 |
| 日志门面 | Swift `debugPrint` / OC 日志宏 | 共用环境配置，生产静默，不靠每个调用点判断编译宏 |
| 安全类别 | 字典 / 数组 / 数据 / 字符串 / 日期 / 文件管理 / UIView / URLComponents | 安全取值、JSON / plist、十六进制 / Base64 / 按 bit 读取、版本比较、编码探测、URL 参数修正 |
| 权限与文件 | 权限管理器、文件选择器 | 统一权限状态；相册 / 相机 / 文件 App 走 `async throws` 入口，文件 App 处理安全作用域 |
| 运行时工具 | 主线程派发、几何函数、内存监控 | `phys_footprint` 取 App 内存，空闲页 + 非活跃页估算系统可用内存 |
| 模型与桥接 | 模型基类 / HTTP 响应包装 / 可选布尔 / 语言与存储注入协议 | Swift 类型用 `@objc` 暴露稳定运行时名；上层能力靠协议注入，依赖方向单向 |

**要点**：

- 所有类别统一挂在自己的命名空间下，不直接给系统类加裸方法，减少与三方库和未来系统 API 冲突；
- Swift 与 Objective-C 混编时，Swift 类型通过 `@objc` 指定稳定运行时名，OC 侧按固定名字调用，重构 Swift 类名不影响接入方；
- 语言 / 存储这类上层能力只定义协议，由宿主注入实现，基础库不反向依赖业务模块。

**面试一句话**：「基础库不只是工具函数集合，它有清晰的层级：公共定义统一契约，运行时工具处理环境 / 日志 / 线程 / 内存，安全类别挡住脏数据与越界，语言 / 存储通过协议注入保持依赖单向。Swift 类型用 `@objc` 固定运行时名，保证 OC 与 Swift 混编时接入稳定。」

### 5.7 协议注入

**协议注入怎么落地**：底座 / 容器的配置对象暴露一组**注入点**（日志、存储、网络、多语言、配置代理等），每个注入点声明为协议而非具体类；宿主在全局初始化时，把各能力的实现实例一次性赋给对应注入点，底座只 import 协议定义、不 import 具体实现。依赖方向因此始终单向——上层与宿主指向底座协议，底座不反向依赖任何业务模块。好处是：换实现或给单测注入替身都不用改底座代码，多条业务线共用同一套底座、各自决定能力实现；**让固定依赖变成可选依赖**——注入点是可选的，宿主不注入某个能力时底座仍能正常编译与运行、只是不启用该能力，不必像直接依赖具体类那样把所有实现都强绑进来；注入在启动时静态生效，运行期不随意替换。

**伪代码（脱敏，仅示意依赖方向）**：

```swift
// 底座层：只定义协议与注入点，不 import 任何具体实现
protocol LoggerInjecting { func log(_ message: String) }
protocol StorageInjecting { func save(_ value: String, forKey key: String) }

final class BaseConfig {
    static let shared = BaseConfig()
    var loggerInjector: LoggerInjecting?   // 注入点声明为协议，而非具体类
    var storageInjector: StorageInjecting?
}

// 宿主层：实现协议，全局初始化时一次性注入
final class AppBootstrap {
    static func setup() {
        let config = BaseConfig.shared
        config.loggerInjector = HostLogger.shared     // 底座不认识具体实现类
        config.storageInjector = HostStorage.shared
    }
}

// 单测：注入替身即可，底座代码不动
config.loggerInjector = MockLogger()
```

**优点 / 代价**：

| | 说明 |
|---|---|
| 优点 · 依赖单向 | 底座只认协议不认具体类，上层与宿主指向底座，杜绝循环依赖 |
| 优点 · 可替换可测 | 换实现或单测注入替身都不改底座代码，多条业务线共用底座、各自决定实现 |
| 优点 · 可选依赖 | 注入点是可选的，宿主不注入某能力时底座仍能编译运行、只是不启用该能力，不强绑全部实现 |
| 代价 · 多一层间接 | 调用经协议分发，读代码 / 断点要多跳一层才能看到实现，排障成本略高 |
| 代价 · 初始化约束 | 注入时机和顺序要约定清楚（启动时一次性注入、之后静态生效），否则出现「用到时还没注入」的 nil，需要可选降级或 fail-fast |
| 代价 · 协议维护 | 协议一旦公开就是契约，改签名会影响所有实现方；协议粒度要拿捏，过粗失去解耦意义、过细又徒增样板 |

**面试一句话**：「协议注入不是把对象传进来那么简单，而是把依赖方向倒过来——底座只定义协议、宿主在启动时注入实现，底座不认识具体类，既保证单向不循环，又让实现可替换、可选、可测试；代价是多一层间接、要管好注入时机，且协议本身成了需要谨慎维护的契约。」

---

## 6. 扫码组件：二维码识别与乱码排查

> 这一节把散落在 §2 及前文的扫码要点集中成独立章节，面试被问到「扫码组件 / 二维码 SDK」时按本节回答。已脱敏——不含客户名称、内部仓库名、业务接口与具体项目代号。

**二维码识别常识**：

- **结构**：二维码由定位图形（三个角）、时序图形、校正图形、数据区与静区组成；静区被裁掉或角度太斜会直接降低识别率。
- **版本与容量**：Version 1–40，边长模块数 = `17 + 4 × version`；版本越高容量越大、单点越小，采集质量要求也越高。
- **纠错级别**：L / M / Q / H 大约可恢复 7% / 15% / 25% / 30% 的码字；不是「多印几份」，而是 Reed-Solomon 冗余。中间放 Logo 通常用 H，长文本追求容量可用 M / L。
- **编码模式**：Numeric / Alphanumeric / Byte / Kanji。中文按 GBK / GB18030 编码属于 Byte 模式，扫出来本质是一串字节，不是天然 UTF-8 字符串。
- **识别流程**：定位 → 透视校正 → 按网格采样 → 读格式 / 版本信息 → 去掩码 → Reed-Solomon 纠错 → 按模式解析内容。
- **系统输出边界**：系统元数据输出通常给「纠错后的字符串」，不保留原始字节；要处理非 UTF-8 内容，必须取 descriptor 里的原始数据或用视频帧输出自解。

**Vision 静态图识别的格式坑**：

- `VNImageRequestHandler` 的 `initWithCGImage:options:` 对 CGImage 的像素格式有要求；相机 / 视频帧转化来的 CGImage 可能仍由 `IOSurface` 承载，像素格式是 `YCC420f / 601` 这类 YUV，直接喂给 Vision 可能识别失败或结果不稳定。
- 实际做法是先把 UIImage 重新编码成 PNG，再从 PNG 解回 UIImage 取 `CGImage`——这一步不是「压缩图片」，而是把像素格式归一成 RGBX8 / RGBA8，并脱离 IOSurface。
- 图片方向也要处理：`UIImage.imageOrientation` 不会自动带进 `CGImage`，必要时用 `cgImagePropertyOrientation` 传入 `options`，否则坐标和识别率都会受影响。
- PNG round-trip 有成本，适合静态图识别；视频流逐帧识别更合适直接提供 `CVPixelBuffer`（32BGRA）或做一次 format conversion，而不是每帧 PNG 往返。

**示例**：

```swift
// 1) 生成二维码时选择纠错级别：中间叠 Logo 用 H
let filter = CIFilter(name: "CIQRCodeGenerator")
filter?.setValue(Data(text.utf8), forKey: "inputMessage")
filter?.setValue("H", forKey: "inputCorrectionLevel")

// 2) 识别中文：拿到原始字节后按约定字符集解（伪代码）
// rawBytes 来自 descriptor / 端侧识别库；不要用已被 UTF-8 解坏的 stringValue 反推
let gb18030 = String.Encoding(rawValue: CFStringEncoding(CFStringEncodings.GB_18030_2000.rawValue))
if let decoded = String(data: rawBytes, encoding: gb18030) {
    // decoded 为按 GB18030 还原的中文
}

// 3) Vision 静态图识别前归一化 CGImage 像素格式
let normalized = image.pngData().flatMap { UIImage(data: $0) }
let cgImage = normalized?.cgImage ?? image.cgImage
let handler = VNImageRequestHandler(cgImage: cgImage, options: [:])
```

> 示例只说明判断路径：先确认内容是否为 Byte 模式，再拿到原始字节按约定字符集解；不要对已经按 UTF-8 解坏的字符串再做一次转码。

### 6.1 能力范围与采集链路

**对外能力**：多码同屏识别、二维码物件识别、GBK / GB18030 内容解码、端侧自动变焦、弱光与发热降频、解码失败回调兜底。

**采集链路（双输出）**：

- `AVCaptureMetadataOutput`（系统元数据输出）：常规码识别，descriptor 里能取到纠错后的原始字节；
- `AVCaptureVideoDataOutput`（视频帧输出）：交给端侧识别库做二维码物件检测，给出候选码的四角点与类型；
- 两条链路结果在组件内聚合，对外走统一 facade + 回调契约，不把系统 API 细节漏给业务侧。

**定位**：早期命名不提；面试按「扫码 SDK」讲，能力边界是二维码识别 + 物件识别 + 内容解码。

### 6.2 乱码排查实录（核心难点）

按「现象 → 判断 → 难点 → 还原 → 解码」讲，这是一道能体现底层功力的题。

- **现象**：同事反馈用扫码组件扫二维码出现乱码；拿同事给的码复现成功。用微信扫也提示无法识别，但下方「复制」按钮粘出来的文字是正确的。
- **判断**：微信能复制出正确文字，说明码本身没问题，问题在解码——系统默认按 UTF-8 解码，遇到 GBK 内容会乱码或失败。
- **难点**：要用别的编码重解，得先拿到文字的二进制数据；但系统接口只给**纠错后的数据**，拿不到原始内容字节。于是只能从纠错码流里按二维码编码规则把内容数据还原出来。
- **还原过程**（见下方流程图）：生成共 9 步（纠错等级 → 最小版本 → 模式指示 → 字符长度 → 按模式编码 → 循环 → 结束符 → 对齐 → 填充），还原只需处理第 3–7 步；关键是**从任意 bit 偏移读取任意长度数值**（bit 而非 byte）。网上示例只支持 Byte 模式，我补齐了 Numeric / Alphanumeric / Byte 三种模式的解码——同事那张码恰好三种模式都包含。

```mermaid
flowchart TB
    A["系统接口只给纠错后数据"] --> B["按 QR 编码规则还原内容<br/>生成 9 步中只处理第 3–7 步"]
    B --> C["readBitsWithOffset<br/>从任意 bit 偏移读任意长度"]
    C --> D{"读 4 bit 模式指示"}
    D -->|Numeric| E1["数字压缩解码<br/>每 3 个数字 → 10 bit"]
    D -->|Alphanumeric| E2["45 字符表解码<br/>每 2 字符 → 11 bit"]
    D -->|Byte| E3["字节解码<br/>每字节 → 8 bit"]
    E1 --> F["读字符长度指示<br/>按模式还原内容段"]
    E2 --> F
    E3 --> F
    F --> G{"还有下一段？"}
    G -->|是，循环第 3–5 步| D
    G -->|否，遇结束符| H["拼出完整内容字节流"]
    H --> I{"UTF-8 字节规则校验"}
    I -->|合法| J["UTF-8 解码"]
    I -->|不合法| K["GBK / GB18030 解码"]
    J --> L["正确文字"]
    K --> L
```
- **解码**：还原出内容字节后用 `GB_18030_2000` 成功解出文字；组件化时先探测 GBK、命中则用 GBK 解码，否则走 UTF-8。

**bit 读取的骨架（脱敏示例）**：

```objc
// 从任意 bit 偏移读取任意长度的数值（二维码码字解析的基础）
- (NSUInteger)readBitsWithOffset:(NSUInteger)offset length:(NSUInteger)length {
    if (length == 0 || offset + length > self.length * 8) { return 0; }
    const uint8_t *bytes = self.bytes;
    uint64_t result = 0;
    for (NSUInteger i = 0; i < length; i++) {
        NSUInteger byteIndex = (offset + i) / 8;
        NSUInteger bitIndex  = (offset + i) % 8;
        uint8_t bit = (bytes[byteIndex] >> (7 - bitIndex)) & 1;
        result = (result << 1) | bit;
    }
    return result;
}
```

### 6.3 解码策略与失败兜底

- **探测顺序**：先按 UTF-8 字节规则校验（首字节前缀 + 续字节 `10xxxxxx`），不合法再按 GBK 双字节规则校验，命中哪个用哪个解——比「先试 UTF-8 失败再试 GBK」更准，不会把 GBK 内容解成乱码（与 §5.5 的编码探测是同一套思路）。
- **指定编码重解**：保留字节流，按约定的 `CFStringEncoding`（GBK / GB18030）重新解码。
- **失败兜底**：仍失败则通过 `decodeStringFailed` 回调把原始 model 抛给业务层处理，不静默丢结果、不返回半解码内容。

### 6.4 采集体验与稳定性

- **自动变焦**：端侧给出候选码四角点 → 换算成预览层坐标 → 码过小或过大且位于画面中间时，连续命中两次后用 `rampToVideoZoomFactor` 平滑拉近；用户手动 pinch 缩放过就不再自动变焦，缩放后 1 秒内也暂停检测。
- **弱光判定**：用 `CIAreaAverage` 取画面平均亮度，连续多次低于阈值才回调，避免单帧抖动误报。
- **发热 / 超时降频**：设备发热或扫描超过一定时长就放宽检测间隔来降频省电。
- **多码聚合**：0.2 秒窗口聚合结果，数量稳定后再显示可点选的位置按钮。

### 6.5 高频追问与面试一句话

**Q：为什么系统解不出来、微信「复制」却能拿到正确文字？**
A：微信识别出的字符串同样按 UTF-8 解是乱的，但它保留了原始字节并尝试其它编码解码，「复制」走的就是这条重解链路。我们做的是同一件事——拿到原始字节后按 GBK / GB18030 重解。

**Q：为什么要自己实现 bit 读取，不能按字节解吗？**
A：二维码的内容段不是按字节对齐的，模式指示符固定 4 bit，字符长度指示符按模式与版本分 8 / 9 / 10 / 11 / 12 / 13 / 14 / 16 bit 几档（见 §6.6），必须能在任意 bit 偏移读任意长度；按字节读会把模式位和长度位错位，内容段起点就找错了。

**Q：网上示例为什么不够用？**
A：网上示例基本只覆盖 Byte 模式；真实码里会出现 Numeric（数字压缩编码）和 Alphanumeric（45 字符集两字符压一字节），不补齐这两种模式，混合模式的码就还原不对。

**面试一句话**：「扫码乱码的根因是编码而非码本身——系统默认按 UTF-8，且只给纠错后数据；我按 QR 编码规则从比特流还原内容，补齐 Numeric / Alphanumeric / Byte 三种模式和 bit 级读取，再按 GBK / GB18030 探测解码，失败走回调兜底；采集侧用元数据 + 视频帧双输出做多码、物件识别、自动变焦和弱光 / 发热降频。」

### 6.6 编码规则依据（面试被追问规则时查）

规则来源：[Thonky QR Code Tutorial · Data Encoding](https://www.thonky.com/qr-code-tutorial/data-encoding)（QR 数据编码的标准流程，本节还原过程即按其逆序实现）。

- **完整编码 9 步**：选纠错等级（L 7% / M 15% / Q 25% / H 30%）→ 定最小版本（v1 21×21，每版 +4，至 v40 177×177）→ 加模式指示符 → 加字符长度指示符 → 按模式编码 → 循环 → 加结束符 → 对齐字节 → 填充字节。
- **模式指示符（4 bit）**：Numeric `0001` / Alphanumeric `0010` / Byte `0100` / Kanji `1000` / ECI `0111`。
- **字符长度指示符位数**（按版本分档，这是 bit 读取必须不定长的原因）：

  | 版本 | Numeric | Alphanumeric | Byte | Kanji |
  |---|---|---|---|---|
  | 1–9 | 10 bit | 9 bit | 8 bit | 8 bit |
  | 10–26 | 12 bit | 11 bit | 16 bit | 10 bit |
  | 27–40 | 14 bit | 13 bit | 16 bit | 12 bit |

- **每段编码位数**：Numeric 每 3 个数字 → 10 bit（不足 3 个分别 7 / 4 bit）；Alphanumeric 每 2 字符 → 11 bit（单个 6 bit）；Byte 每字节 8 bit；Kanji 每字 13 bit。
- **结束与填充**：结束符最多 4 个 `0`（剩余不足 4 位时只补所需位数）→ 补 `0` 对齐到 8 bit 边界 → 仍不足则交替填充 `11101100`(0xEC) / `00010001`(0x11) 直到填满容量。还原时这些尾部填充要在结束符处截断，不能当内容解。
- **上限参考**：40-L 最大容量 Numeric 7089 / Alphanumeric 4296 / Byte 2953 / Kanji 1817 字符；纠正级别越高容量越小。

> 面试纪律：能讲清「4 bit 模式 + 分档长度指示 + 按模式编码 + 结束符截断」即可，具体表格数字记不住就说是按 QR 规范查表，不要现场编。

---

## 7. AntiCapture：敏感页面防截屏 / 防录屏

**核心机制**：不是「检测到截屏再弹提示」，而是把敏感内容放进 `UITextField.secureTextEntry = YES` 的安全 canvas 里。系统在截屏 / 录屏时会排除 secure text field 的内容，所以业务视图在截图里是空白，不是先渲染再遮盖。

**页面级容器**：

- `AntiCaptureView` 内部创建一个 `secureTextEntry` 的 `UITextField`，取它的第一个子视图作为安全 canvas；
- 重写 `addSubview:` / `bringSubviewToFront:`，业务加进来的子视图实际都挂到安全 canvas 下；
- 对外只暴露 `switchAntiCapture:` 开关，默认开启；关闭时恢复普通视图层级；
- iOS 13.2 以下拿不到安全 canvas 时降级为普通 `UIView`，此时只能做录屏提示，不能保证截图空白。

**录屏与前后台**：

- 监听 `UIScreenCapturedDidChangeNotification`，用 `UIScreen.main.isCaptured` 判断是否在录屏；
- 录屏时隐藏安全 canvas，并把自定义 `antiRecordView` 盖在最上层；停止录屏后移除提示、恢复 canvas；
- `UIApplicationWillResignActiveNotification` 时隐藏安全 canvas，避免 App Switcher 快照露内容；`DidBecomeActive` 时按录屏状态恢复；
- 初始化时就主动刷新一次录屏状态，保证「页面显示前已经开始录屏」也能防住。

**Window 级**：

- 提供 `makeSecureWindow:color:` / `removeSecureWindow:`：把一个 `secureTextEntry` 文本框的 layer 插到 window 的父 layer 上，再把 `window.layer` 重挂到安全 canvas 的 layer 下；
- 这样整个 window 的内容都走 secure canvas，适合登录、账户等整页敏感场景；
- `removeSecureWindow:` 必须把 `window.layer` 还原到原来的父 layer，否则旋转、弹窗、多窗口会出问题；关联对象负责持有文本框，移除时一并清理。

**Window 级示例代码**：

```objc
#import <objc/runtime.h>

static const void *kSecureWindowKey = &kSecureWindowKey;

+ (BOOL)makeSecureWindow:(UIWindow *)window color:(UIColor *)color {
    if (!window || window.layer.superlayer == nil) { return NO; }

    UITextField *secureField = [[UITextField alloc] initWithFrame:window.bounds];
    secureField.backgroundColor = color ?: UIColor.whiteColor;
    secureField.secureTextEntry = YES;

    CALayer *hostLayer = window.layer.superlayer;
    [hostLayer addSublayer:secureField.layer];

    // 安全 canvas 取不到时回滚，避免 window.layer 被挂到错误层级
    CALayer *secureLayer = secureField.layer.sublayers.lastObject;
    if (secureLayer == nil) {
        [secureField.layer removeFromSuperlayer];
        return NO;
    }

    objc_setAssociatedObject(window, kSecureWindowKey, secureField, OBJC_ASSOCIATION_RETAIN_NONATOMIC);
    [secureLayer addSublayer:window.layer];
    return YES;
}

+ (void)removeSecureWindow:(UIWindow *)window {
    UITextField *secureField = objc_getAssociatedObject(window, kSecureWindowKey);
    if (!secureField) { return; }

    CALayer *hostLayer = secureField.layer.superlayer;
    [secureField.layer removeFromSuperlayer];
    if (hostLayer) {
        [hostLayer addSublayer:window.layer];
    }
    objc_setAssociatedObject(window, kSecureWindowKey, nil, OBJC_ASSOCIATION_RETAIN_NONATOMIC);
}
```

使用顺序：`makeKeyAndVisible` 之后调用，确保 `window.layer.superlayer` 已存在；返回 `NO` 时走页面级 `AntiCaptureView` 或录屏提示降级。`removeSecureWindow` 要在 window 销毁前调用，保证 `window.layer` 回到原父 layer。

**SwiftUI 桥接**：

用 `UIViewRepresentable` 包一个 `AntiCaptureView`，`makeUIView` 时创建并默认开启，`dismantleUIView` 时关闭并移除监听；业务页面只加一个容器 / modifier，不直接碰 UIKit 生命周期。SwiftUI 反复 appear / disappear 时注意不要重复注册通知。

**边界与风险**：

- 依赖系统内部视图层级（secure text field 的子视图 / 子 layer），**iOS 升级可能失效**，必须按系统版本回归；
- 属于未公开的实现方式，App Store 审核有不确定性；要保留降级路径，不能因为防护导致页面白屏或无法点击；
- 防不住越狱 Hook、外接相机、HDMI / 采集卡录制；定位是合规 + 提高门槛，不是绝对防泄露；
- 只对敏感页开启，不要全 App 无脑包一层；全 window 级防护影响面更大，必须验证旋转、弹窗、多 scene。

**验证**：

- 真机截屏，确认敏感内容在截图里是空白；
- 控制中心开始录屏，确认安全 canvas 隐藏、自定义提示出现；停止后恢复；
- 切后台看 App Switcher，确认快照不露内容；
- 旋转、弹窗、iPad 分屏 / 多 window 各测一遍，确认 `window.layer` 还原正常；
- 覆盖最低支持 iOS 版本和当前最新版本，确认 secure canvas 仍能取到；取不到时走降级路径。

**面试一句话**：「防截屏不是事后弹提示，而是把敏感视图挂进 `secureTextEntry` 的安全 canvas，让系统在截图 / 录屏时直接排除；页面级用容器重定向 `addSubview`，window 级把 `window.layer` 重挂到安全 layer。代价是依赖系统内部层级、iOS 升级和审核都有不确定性，所以必须做降级和回归，边界是防不住越狱和外接录制。」

## 8. 相关

- 简历条目速查：[简历条目-详细内容速查.md](../简历条目-详细内容速查.md)
