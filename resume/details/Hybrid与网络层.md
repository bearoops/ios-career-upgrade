# Hybrid 容器与网络层（脱敏版）

> 说明：本文件从过往金融 / 人寿类 App 工作经历中提炼**面试可讲的技术要点**，已脱敏——不含客户名称、内部仓库名、内部文档路径与业务接口细节。
> 配合 [简历条目-详细内容速查.md](../简历条目-详细内容速查.md) 使用。

---

## 1. Hybrid 容器与 JSAPI 桥接

**定位**：Native 壳承载 WebView，H5 页面通过当前 WebView 注入的桥对象调用原生能力；原生侧统一接收、校验、执行并回调。

**JSAPI 的归属**：JSAPI 是**单个 WebView 的能力**，不是整个容器的全局能力——每个 WebView 有独立的桥接上下文、callbackId 映射和能力范围；只有少量**容器专属接口**（如 `hideHeader`）由容器宿主提供 / 转发，其余能力都挂在当前 WebView 上。

**能力范围**：25+ 项（WebView 级 + 少量容器专属）——App 信息、登出、字体缩放、多语言、权限、通讯录、离线包信息、PDF 打开、原生跳转、分享、弹窗、MFA、文件上传、日志等。

**跨端目标**：与 Android / 前端 / 后端共同制定通用 JSAPI 契约，目标是**通用、易用、易扩展**，避免各端各写一套；契约细节与扩展方式见 §1.4。

### 1.1 原生与 JS 交互常识

**为什么需要桥**：JS 跑在 WebView 的沙箱里，拿不到相机、通讯录、文件系统等系统能力；Native 也不能直接读 JS 的变量和函数。两边是两个独立的执行环境，只能靠约定好的通道传消息——这就是「桥」要解决的唯一问题。

**JS 调 Native 的三条路**：

| 通道 | 原理 | 局限 |
|---|---|---|
| 拦截 URL scheme | H5 改 `location.href` 到自定义协议，Native 在导航代理里拦下并解析 | 只适合传简单参数、URL 有长度上限；连续调用会互相覆盖 |
| `WKScriptMessageHandler`（无回复） | H5 调 `window.webkit.messageHandlers.<name>.postMessage(body)`，Native 在 `userContentController(_:didReceive:)` 里接收 | 单向：JS 发完拿不到返回值；name 要提前注册 |
| `WKScriptMessageHandlerWithReply`（带回复） | 同个 `postMessage`，但注册用 `addScriptMessageHandler(_:contentWorld:name:)`，Native 在 `userContentController(_:didReceive:replyHandler:)` 里调 `replyHandler(reply, errorMessage)` | iOS 14+；只回一次，reply 只能是 NSNumber / NSString / NSDate / NSArray / NSDictionary / NSNull |
| JavaScriptCore 注入 | 原生对象挂到 `JSContext`（UIWebView 时代） | WKWebView 不能直接拿 `JSContext`，这条路基本退场 |

**带回复的 messageHandler（iOS 14+，现在的首选）**：需要「JS 调一次、拿一个返回值」时，用 `WKScriptMessageHandlerWithReply` 替代自己拼 callbackId。JS 侧照旧调 `window.webkit.messageHandlers.<name>.postMessage(body)`，拿到的是一个 **Promise**；Native 在 `userContentController(_:didReceive:replyHandler:)` 里处理完调 `replyHandler(reply, errorMessage)`——成功给 reply、`errorMessage` 传 nil，失败 reply 传 nil 并给错误串，Promise 随之 resolve / reject。也有 `async -> (Any?, String?)` 的异步版实现。Apple 的取舍很明确：**不需要回 JS 就用普通 `WKScriptMessageHandler`，需要回就用 WithReply**。

**代码示例**（脱敏）：

```swift
// 遵守协议（iOS 14+）
final class BridgeReplyHandler: NSObject, WKScriptMessageHandlerWithReply {
    // 配置 WebView 时注册（name 全局唯一，非空）：
    // contentController.addScriptMessageHandler(self, contentWorld: .page, name: "bridge")

    func userContentController(_ controller: WKUserContentController,
                               didReceive message: WKScriptMessage,
                               replyHandler: @escaping (Any?, String?) -> Void) {
        guard let body = message.body as? [String: Any],
              let action = body["action"] as? String else {
            replyHandler(nil, "invalid payload")   // 失败：reply 给 nil，第二个参数给错误串
            return
        }
        // 统一鉴权、参数校验（略）
        let result: [String: Any] = ["ok": true, "action": action]
        replyHandler(result, nil)                  // 成功：errorMessage 传 nil；每条 message 只调一次
    }

    // 也可用 async 版（二选一，不需要手动调 replyHandler）
    // func userContentController(_ controller: WKUserContentController,
    //                            didReceive message: WKScriptMessage) async -> (Any?, String?) {
    //     return (["ok": true], nil)
    // }
}
```

```javascript
// JS 侧：带回复的 postMessage 返回 Promise
try {
  const res = await window.webkit.messageHandlers.bridge
    .postMessage({ action: "getAppInfo", data: {} });
  // res 就是 replyHandler 的第一个参数
} catch (err) {
  // err 是 errorMessage 字符串
}
```

**它替代不了什么**：`replyHandler` 是**一次调用只回一次**，且 reply 类型受上面那张白名单限制。所以① Native 要分多次回调（进度、扫码结果回来后的后续步骤）② Native 主动推事件给 H5（消息中心刷新）③ 要兼容 iOS 13 及以下——这三种场景仍需自己维护 callbackId / 事件订阅那套（见 §1.2、§5）。三端共用一套契约时也不能单端换实现，否则 Android / 前端对不上。

**Native 调 JS**：`WKWebView.evaluateJavaScript(_:completionHandler:)` 在页面上下文里执行字符串，结果 / 错误走 completion。注入脚本用 `WKUserScript` 配 `atDocumentStart`，保证页面脚本跑之前桥对象就存在。

**同步还是异步**：跨通道调用本质异步，不要设计成同步等返回。老办法用拦 `alert` / `prompt` 做「伪同步」，WKWebView 不可靠也不该用。取返回值的正确形态现在有两种：iOS 14+ 用 WithReply 的 Promise（首选），要兼容低版本或多段回调再用 callbackId（见 §1.2）。

**callbackId 的本质**：JS 函数不能跨环境交给 Native 持有，所以只传一个字符串 id；JS 侧把 id → 函数存进本地表，Native 回调时带 id 取回执行并删除。一次即失效既解决跨环境传函数，也顺带防重复回调和重放。

**数据与类型边界**：两边只传 JSON 可序列化的数据（字符串 / 数字 / 字典 / 数组），函数、Date、循环引用都过不去；参数要转义，回调解析要反向解码（见 §5）。

**生命周期与常见坑**：
- 桥对象随 WebView 注入，页面刷新 / 跳转后可能丢失，调用前要确认桥已就绪（H5 侧有限轮询，见 §5）；
- `WKScriptMessageHandler` 会强引用宿主，注册方要自己管理释放，避免 WebView 关不掉；
- 用 WithReply 时**每条 message 必须调一次 replyHandler**，漏调 JS 侧 Promise 会永远挂着；且 reply 类型必须在白名单内，传闭包 / 自定义对象会失败；
- `evaluateJavaScript` 必须回主线程调，回调里的 DOM 操作也在主线程；
- 桥上的入参全部不可信，鉴权与参数校验留在原生侧（见 §1.3）。

**面试一句话**：「原生和 JS 是两个隔离环境，桥就是传消息的约定。JS 调原生走拦截 scheme 或注入 messageHandler，原生调 JS 走 evaluateJavaScript；要返回值时 iOS 14+ 首选 `WKScriptMessageHandlerWithReply`——postMessage 拿 Promise、Native 调 replyHandler，省掉自己拼 callbackId；但只回一次、类型受限、且要兼容低版本或多段回调时仍得用 callbackId 映射本地表。调用一律异步、只传可序列化 JSON，鉴权留在原生侧。」

### 1.2 调用链：一次 JSAPI 调用怎么走完

1. **初始化**：每个 WebView 初始化自己的桥接上下文、回调表和 callbackId 映射；JSAPI 生命周期跟随 WebView。
2. **H5 调用**：H5 调当前 WebView 注入的桥对象，传 `target / action / callbackId / data`。
3. **原生接收**：`WKScriptMessageHandler` 收到消息后，先做参数校验与 JSAPI 鉴权。
4. **反射分发**：按 `target` 取缓存实例（没有则按类名创建），按 `action` 找到 `target/action:` 方法并安全调用；按返回类型处理 void / BOOL / 数值 / 对象，签名不匹配不崩桥。
5. **回调**：统一回 `{code, msg, result, data}`，按 callbackId 回到 JS 侧 Promise。

**为什么用 callbackId 而不是直接回函数**：JS 传过来的函数不能跨进程持有，所以用 callbackId 做映射；同时能防重复回调和重放——callbackId 用一次即失效。

**宿主侧能力怎么注册（人寿 App）**：业务 App 用 Swift 的 `@objc` 方法逐个暴露能力，统一把入参解析成强类型 Request，再调用同步或异步处理；成功 / 失败统一回 `{code, msg, result, data}`。像「用户取消上传」这类预期分支按业务码返回，不当异常抛。新增能力只加一个方法，不动桥内核。

### 1.3 安全边界

- **细粒度鉴权**：离线鉴权包按 group / module / page 三级授权 action，在线页按 domain / path 授权；鉴权包更新后自动刷新，未授权直接回专用错误码，不回显内部信息；在线降级等兜底场景有明确放行规则。
- **日志脱敏**：打印调用参数前先按 `password / token / idCard / secret` 等敏感键名列表替换为 `***`，长文本截断，避免 token / 证件号落日志。
- **敏感能力**：文件上传、通讯录、MFA 等再叠加系统权限校验与用户授权（MFA 见 [人寿App实践.md](人寿App实践.md) §2.3）。
- **能力边界**：离线包下载安全（密钥交换、双层解密、验签）属于**离线包链路**，不是 JSAPI 能力，详见 §2。

### 1.4 三端 JSAPI 契约统一

**难在哪**：Hybrid SDK 从 0 到 1，Android / iOS / 前端 / 后端同时参与，最终要支撑多项桥接能力。各端如果各自定义字段名和回调格式，同一个能力会走出三种行为，H5 得写兼容分支，长期维护成本失控。

**为什么难**：这不是桥接代码本身的技术难点，而是**契约难点**——接口要通用（覆盖多业务）、易用（H5 调用成本低）、易扩展（新增能力不动桥内核），同时 H5 不可信，参数校验和权限边界必须留在原生侧。

**怎么解**：
- 统一入参 `target / action / callbackId / data`，统一回包 `{code, msg, result, data}`；
- `callbackId` 一次即失效，既做 Promise 映射，也防重复回调与重放；
- 离线包按 group / module / page 三级授权 action，在线页按 domain / path 授权，敏感能力再叠加权限与用户授权；
- **支持集成方自定义 JSAPI**：分发层按 H5 传来的 `targetName` 做 `NSClassFromString`，按 `actionName:` 生成 selector 调用，所以宿主 App 只要暴露一个符合约定的 ObjC 类就能加能力，SDK 内核不用改。

**这里为什么难**：扩展点和权限边界要同时成立——宿主能加能力，但 H5 不可信；Swift 类要暴露给 ObjC 运行时、还要让 H5 传的 `target` 字符串对得上；selector 不存在或签名不匹配得安全失败，不能把桥打崩。

**集成方自定义怎么做**（脱敏示例，对应宿主侧自定义 target 的实现）：

```swift
// 宿主 App 里加一个类即可，不需要改 SDK
@objc(CustomTarget) @objcMembers
final class CustomTarget: NSObject {
    func setFontScale(_ dict: [String: Any]) {
        let body = HybridScriptMessageBody(dict: dict)
        guard let scale = body.data["fontScale"] as? String else { return }
        HybridConfig.shared.fontScale = scale
    }

    func getClipboardContent(_ dict: [String: Any]) {
        let content = UIPasteboard.general.string ?? ""
        HybridCallback.success(result: ["content": content], data: dict)
    }

    func getStatusBar(_ dict: [String: Any]) {
        let body = HybridScriptMessageBody(dict: dict)
        guard let style = body.viewController?.preferredStatusBarStyle else {
            HybridCallback.failure(message: "", data: dict)
            return
        }
        let textColor = style == .lightContent ? "white" : "black"
        HybridCallback.success(result: ["textColor": textColor], data: dict)
    }
}
```

**四条约定**：
1. 类必须继承 `NSObject`，方法用 `@objcMembers` 或显式 `@objc` 暴露，签名 `(_ dict: [String: Any])`——分发层会在 action 后面拼一个冒号去找 selector；
2. `@objc(CustomTarget)` 要写死运行时类名，否则 Swift 模块名修饰后 H5 传的 `target` 对不上；H5 侧按 `target = "CustomTarget"`、`action = "setFontScale"` 调用；
3. 分发层先查实例缓存，没有就 `NSClassFromString` 创建并缓存；selector 不存在则回「接口不存在」错误码，不同签名按返回类型安全调用；
4. **鉴权在分发前由 SDK 统一执行**，自定义能力同样受白名单约束，不因为写在宿主侧就绕过权限边界。

**怎么验证**：SDK 内置能力之外，宿主新增几个 target 方法即可被 H5 调通，不动桥内核；整套方案通过安全评审。

**边界提醒**：离线包下载加解密（密钥交换、双层解密、验签）是**离线包链路**，与 JSAPI 契约无关，见 §2；这里只谈桥接契约、调用安全与扩展机制。

**面试一句话**：「难点是契约而不是桥接代码。统一入参回包 + 一次性 callbackId + 三级鉴权把『各端各写一套』变成『一套契约多端实现』；扩展上用 `NSClassFromString` + selector 分发，宿主自己暴露 `@objc` 类就能加 API，鉴权仍然收敛在 SDK。」

---

## 2. 离线包多版本管理

- H5 资源打包成离线包，Native 拦截 WebView 请求，命中本地资源直接返回，未命中才走网络；
- 版本按 **group / module** 管理，本地保留 **cur（生效）/ new（待装）/ old（回滚备份）** 三级目录，另有 cur / new 两份版本信息；
- **灰度下发**：服务端按用户比例 / 白名单分配版本；
- **原子切换**：new 验签通过并落盘后，按 `cur → old`、`new → cur` 重命名并保存版本信息，旧包保留，无需重新下载；
- **回滚**：按整套版本回退到上一版 old 快照，**不做单个 module 回滚**；old 至少保留一套完整回退点，避免混搭版本；
- 附加处理：版本兼容（包版本 vs Native API 版本）、完整性校验（签名 / 哈希）；拆分后单包不大，**不做断点续传**，弱网失败直接重下缺失 module。

**首屏与后续页的区别**：预加载发生在启动 / 空闲阶段，**不能缩短第一个页面的首屏时间**——首屏仍要冷启动；收益出现在后续页面打开时：直接复用已预热的 WebView，省掉 WebView 初始化与公共资源的本地读取 / 解析编译。

**详情（面试官追问时这样展开）**：

- **请求拦截怎么命中本地资源**：自定义 `WKURLSchemeHandler` 或 `URLProtocol` 拦截 WebView 请求，把 URL 归一化后按「域名 + 路径」去当前生效的 cur 版本目录里找资源；命中直接返回本地 data 和对应 MIME，未命中才 `continue` 走网络。
- **版本信息里有什么**：cur / new 两份，按 `groupId / moduleId` 记 `version` / `pkgType`；包元数据还有 `latestVersion`、`moduleLevel`（1 公共资源 / 97 配置 / 98 在线配置 / 99 离线配置 / 100 业务包）、增量或全量、`fallbackUrl`。首启从主 Bundle 及其他 Bundle 的 `offline_config.json` 解压出内置基线，避免全新安装白屏。完整机制见 [项目难点与解法.md](项目难点与解法.md) §2。
- **切换怎么做到原子**：下载、解密、验签全部通过后才把内容放进 new 目录；切换时先删上一个 old，再把 cur 重命名为 old、new 重命名为 cur，最后保存版本信息并通知业务刷新。任一步失败，cur 仍是上一个完整版本。
- **灰度下发怎么做**：服务端按用户 ID 哈希取模或白名单分配目标版本，客户端仍按版本规则判定是否需要更新；同一 group 的公共模块版本不齐时整体不可用，避免「新业务包配旧公共包」。
- **两段难点怎么分**：离线包问题分成**下载管理**与**打开使用**两段。下载侧保证同 group 各 module 版本配套、单模块原子切换，回滚按整套做；打开侧要连过**版本配套、下载验签、预加载**三道判断——缺 module 就补下并转圈，预加载没好就退普通 WebView 不阻塞。完整拆解见 [项目难点与解法.md](项目难点与解法.md) §2。
- **回滚怎么做**：按整套版本切回上一版 old 快照，**不做单个 module 回滚**；整组一起回退才能避免「新业务包 + 旧公共包」的混搭。回滚不依赖网络，old 至少保留一套完整回退点。
- **弱网下载怎么处理**：拆分后单包不大，不做断点续传；下载失败按 module 重下，解密、验签后才进入 new 目录，半成品不激活。
- **下载安全怎么保证（密钥交换 → 双层解密 → 验签）**：拉元信息时把本地 AES 密钥用服务端公钥按 RSA-OAEP 加密上传，同时带当前公钥版本与支持的版本列表；服务端为新包返回**包级加密密钥、签名和公钥版本**。下载完 zip 后，先用本地 AES 密钥以 CTR 模式解出包级密钥（数据前段是 IV），再用包级密钥同样方式解出 zip 内容；随后按包携带的公钥版本取本地公钥，用 RSA-PKCS1v15/SHA-256 验证解密后字节的签名。验签通过才把明文 zip 落盘并进入解压；失败则标记解密失败、删除密文文件，走重下。密钥与验签全在原生完成，不经过 JS 桥。


### 2.1 离线包里 JS 怎么拆：单包 vs 按功能分包

**前提先摆正**：命中离线包后**不走 HTTP**。`WKURLSchemeHandler` / `URLProtocol` 拦下 WebView 的资源请求，Native 按「域名 + 路径」去当前生效版本目录找文件，直接返回本地 data 和 MIME——没有 DNS / TCP / TLS / 状态码，也没有 `Range`、`If-Range` 这些 HTTP 语义。所以「请求数多会不会慢」在离线包场景下不是主要矛盾；打开一个 JS 的成本只有三块：**本地路径查找 + 文件读取、JS 解析与编译、执行**。其中解析编译是移动端大头，且跟代码体积近似线性相关。**离线网页预加载针对的正是这部分**：预热阶段加载 `common.js`，把公共资源的本地读取与解析编译前移；具体页面再加载 `business.js`，只解析当前页代码。省的不是网络请求时间。

**Vue 的拆包是构建期决定的，不是框架自动按功能模块拆**：

| 产物 | 来源 |
|---|---|
| 入口 chunk `index-xxx.js` | 启动必需代码 |
| vendor chunk | `vue` / `vue-router` 等稳定依赖，由 `manualChunks` / `splitChunks` 拆出 |
| 异步 chunk | 路由 `() => import('./views/Trade.vue')` 或 `defineAsyncComponent` 才生成 |
| runtime chunk | webpack 的运行时清单，Vue CLI 默认会拆 |

普通静态 `import` 的代码仍然会被打进同一个 chunk。

**单包还是分包**（以打开交易详情为例）：

| 方案 | 打开交易详情的实际成本 |
|---|---|
| 一个大 `index.js` | 读 1 个文件，但**解析 + 编译所有功能**的代码 |
| `index.js` + `trade.js` | 读 2 个文件（本地读很便宜），只解析入口 + 交易详情的代码 |

结论：**按功能分包更好**，多出来的一次本地文件读取远小于省下来的解析开销，低端安卓机上差距更明显。

**三个必须成立的前提**：
1. `trade.js` 必须是**真异步加载**——如果 HTML 里写的是 `<script src="trade.js">`，不管打开哪个页面它都会被加载，拆分白做；
2. **别把所有 chunk 都 preload**——Vite 会自动给异步 chunk 注入 `modulepreload`，把 `account.js`、`stock.js` 全 preload 回来等于变回单包，只是文件多了几个；
3. 多一次**异步边界**——`import()` 会引入一个调度间隔，首屏可能比「代码全在入口里」晚一个 tick，但离线场景下这个代价很小，换来的解析收益更大。

**单包反而更合适的场景**：页面功能单一、几乎所有 JS 每次打开都要用；或者拆得太细（每个组件一个 chunk），导致 manifest 的 hash 清单和 `cur / new / old` 版本一致性管理成本超过收益。

**建议粒度**：按**路由 / 业务域**拆——`index.js`（入口 + 路由）、`trade.js`（交易详情）、`account.js`（账户）——不要按组件碎切。

**面试一句话**：「离线包打开阶段没有 HTTP 开销，成本主要在 JS 解析执行，而解析成本跟体积线性相关。所以按路由把交易详情拆成 `trade.js`，打开时只加载入口和交易模块，比包含所有功能的大 `index.js` 更快；前提是不能把其他 chunk 同步写在 HTML 或全量 preload，否则拆分没有意义。粒度按路由而不是按组件，避免离线包版本清单过碎。」
---

## 3. 预加载与四态开关

**场景**：首个 WebView 仍要冷启动，预加载无法加快首屏；它主要让**后续页面**打开更快。但也不能所有页面无条件预热，要能按总开关和页面配置决定用不用。

**预加载的两个阶段**：

| 阶段 | 做什么 | 关键点 |
|---|---|---|
| **执行阶段**（预热） | 启动 / 空闲时按 host 匹配预加载器，传入在线地址与离线包信息，按加载类型提前创建 WebView 并加载页面 / 公共资源 | 把 WebView 初始化、离线公共资源本地读取、JS 解析编译前移，供后续页面使用；由开关裁决是否执行 |
| **使用阶段**（复用） | 后续页面打开时先检查预加载状态；只有预热成功的 WebView 才取出来，Native 只把 hash 替换为目标页面路由，**业务 JS 由 Vue 路由负责加载** | 状态不是「成功」（未预热 / 失败 / 已消费）就回退普通 WebView 正常加载；预热实例一次性消费，取走后立即触发下一轮预热 |

**加载内容按阶段区分（最容易混）**：

| 阶段 | 谁发起 | WebView 加载什么 | 目的 | 用户是否看见 |
|---|---|---|---|---|
| **执行阶段**（预热） | 启动 / 空闲时的预加载器 | 按加载类型先建 WebView 并加载入口；离线模块加载 `common.js` 与公共 CSS，完成 WebView 初始化与公共代码解析编译 | 把公共成本前移 | 后台执行，用户看不见 |
| **使用阶段**（复用） | 页面打开时的业务调用 | **先检查预加载状态**：成功才取预热 WebView，Native 替换 hash 到目标路由，**Vue 路由据此加载对应 `business.js`** | 只付当前页业务代码成本 | 用户可见，落到目标页面；非成功状态回退普通加载 |

> 同一个 WebView 会经历两次「加载」：预热时加载公共内容，复用时 Native 只替换 hash，**由网页 / Vue 路由加载对应业务 JS**。且**只有预热状态为成功**才走「替换 hash → Vue 加载 `business.js`」这条路径；其它状态全部回退普通加载网页方式，不能假定拿到 WebView 就一定能复用。

**加载文件说明**：

| 加载类型 | 内容来源 | 适用场景 |
|---|---|---|
| **网络请求** | 在线 URL，走 WebView 正常网络加载 | 在线页面 |
| **HTML 模板** | 本地拼装的 HTML 字符串 | 简单本地页 / 错误页等无需完整离线包的场景 |
| **模块文件** | 用 group / module / page 定位当前生效版本目录里的本地文件，Native 按域名 + 路径返回数据与 MIME；预热加载 `common.js`，具体页面打开时再加载该页的 `business.js` | 离线包页面 |

> 离线模块必须按 group / module / page 走本地文件加载，不能当普通 URL 请求；预热与复用都按同一加载类型处理，避免拿错资源或串登录态。

**预加载完成怎么判定**（`didFinishNavigation` 只是前提）：

- **发起预加载**：把 WebView 标记为预加载实例，状态置为「加载中」。
- **资源加载完成**：`WKWebView` 的 `didFinishNavigation` 回调到达，且当时状态仍是「加载中」→ 置为「就绪」。这只代表主文档与静态资源加载完成，**不代表预加载页已经可复用**。
- **预加载失败**：`didFailProvisionalNavigation` / `didFailNavigation` 时若状态仍是「加载中」→ 置为「失败」。
- **页面就绪由 Vue 报告**：预加载阶段加载 `common.js`，具体业务页的 `business.js` 由 Vue 路由按需加载；**Vue 处理完 `business.js` 后才置位页面里的就绪标记**，Native 只读取该标记，不注入。只有标记为真才进入替换 hash 分支，否则直接走普通加载。
- **使用成功是另一个状态**：状态「就绪」且就绪标记为真后，替换前再检查 hash 非空与离线内容最新；替换 hash 后延迟检查 loading overlay——仍在则使用失败并回退普通加载，消失则使用成功。

**详情（面试官追问时这样展开）**：

- **执行阶段具体做了什么**：按 host 维护预加载器，初始化时传入在线地址与离线包信息；提前创建 WebView 并加载页面 / 公共资源（vendor / common JS / CSS），把本地读取、解析编译和 WebView 初始化前移；同一 host 的多个页面共享预热实例最经济，跨域名复用会带错登录态和缓存，所以按 host 隔离。
- **使用阶段怎么取，先看预加载状态**：后续页面打开时，只有预加载状态为**成功**的 WebView 才进入复用分支——取出预热实例，Native 把 hash 替换成目标页面路由；**网页里的 Vue 路由监听到 hash 变化后，才去加载对应的 `business.js`**（Native 不直接加载业务 JS，不替换就停在预热入口页）。未预热、预热失败、已消费或开关关闭，都回退普通 WebView 正常加载网页，不阻塞首屏。预热实例一次性消费，取走后立即补预热下一个，避免同一实例被重复使用导致状态污染。
- **加载文件怎么分工，别把阶段搞混**：预热阶段由 Native 加载各页面共用的 `common.js`（vendor / common JS / CSS 等公共产物），提前完成 WebView 初始化与公共代码解析编译；具体页面打开时，**只有预热成功**才取已预热 WebView，由 Native 替换 hash 到目标路由，**网页 / Vue 路由再去加载该页的 `business.js`**（按页面 / 路由拆分）；否则走普通加载。公共成本前移，业务代码只在用户可见阶段由页面自己加载，避免预热阶段把所有业务代码都解析一遍。
- **为什么不是「提前渲染页面」**：预加载做的是**提前创建 WebView 并完成加载**，不是把页面渲染结果截成缓存；离线包场景打开时没有 HTTP 往返可省，省的是 WebView 初始化与公共资源的本地读取 / 解析编译时间。
- **打开离线包时的判断链**：先判断同 group 版本是否配套，再判断目标 module **下载并验签是否成功**，最后判断**离线网页预加载是否完成**。下载 / 验签是硬前提，没好就按 module 补下并转圈；预加载只是优化，没预热好就退回普通 WebView。
- **四态开关怎么裁决**：强制全开 / 强制全关直接短路，忽略页面子开关；普通开 / 关下，页面子开关有明确值就听子开关，未设置才继承总开关；未初始化默认「关」，未知枚举值按安全侧不预加载。运行期改总开关只影响下一次「是否复用」，不影响已产出的预热产物——所以它能紧急止血，但不是撤销预热。

## 4. WebView 请求鉴权注入

- 场景：H5 里的业务 Ajax 需要带登录态，但静态资源请求不该被拦截；登录态过期时要能无感刷新且不丢请求。
- 做法：通过自定义 scheme 拦截页面请求，按扩展名区分资源与 Ajax；只对需要登录的 Ajax 注入 token / Cookie；识别 401 后触发刷新 token，刷新期间的同类请求排队，成功后统一重放；任务取消时从队列移除，避免重复回调。

**详情（面试官追问时这样展开）**：
- **为什么只拦 Ajax**：js / css / 图片等资源请求带 token 没有意义，还会放大拦截失败面；按扩展名先分流，只有业务请求才进入鉴权链。
- **token 刷新队列怎么做**：多个并发请求同时拿到 401 时，只发一次刷新；其余请求按 clientId 缓存等待，刷新成功后用新 token 重放；刷新失败则回原始业务响应或走兜底。队列在任务停止时清理，防止已取消请求被回调两次。
- **Cookie 与 Authorization 怎么合并**：从 WebView 的 CookieStore 取当前 Cookie，按 name 去重（后写覆盖旧值）；需要时把 token 写成 Authorization，是否加 Bearer 由页面解析出的标记决定。这样 Native 注入与 H5 自身 Cookie 不会互相覆盖。

### 4.1 Web Token 管理 SDK：两级 Token、并发合并与失效重放

**定位**：独立的 WebView Token 注入 SDK，作为 Hybrid 容器的 Token 注入实现——自定义 `WKURLSchemeHandler` 拦截 http/https 请求，注入 `Authorization` 头 / `access_token` Cookie；Token 失效时触发 SSO 刷新并重放被阻断的请求。

**两级 Token**：

- **主 Token（main）**：用 SSO Token + 用户名 + 设备号向主接口换取，作为全局登录态；
- **子 Token（child）**：用主 Token + 业务 `clientId` 向子接口换取，每个业务线 / WebView 对应一个；
- 请求子 Token 时本地没有主 Token，会先请求主 Token；主 Token 失效（401）先刷新主 Token，再重新请求子 Token。

**并发与缓存**：

- 内存维护 `tokenDict`（Token 缓存）、`requestingDict`（请求中标记）、`callbackDict`（同 clientId 的等待回调）；
- 同一 `clientId` 并发请求只发一次，其余调用排队等回调；多个 WebView 使用相同 `clientId` 时，刷新成功后统一重放；
- 被 401 阻断的 `WKURLSchemeTask` 按 `clientId` 暂存，拿到新 Token 后用新凭据重放，不把 401 直接抛给页面；
- 任务取消时从 `taskSet` / 等待队列移除，所有回调前检查任务仍存活，避免取消后重复回调。

**请求注入**：

- 按扩展名分流：js / css / svg / gif / jpg / png 等静态资源直接透传，只拦截 Ajax；
- 从 `WKHTTPCookieStore` 取全部 Cookie，按 name 去重，替换旧的 `access_token`；
- 需要登录的请求：`needBearer` 为真时写 `Authorization: Bearer <token>`，否则写裸 Token；Cookie 与 Authorization 同时合并；
- Token 模型从 `accessTokenCookieOptions` 解析 domain / path / secure / expires 生成 Cookie；主 / 子 Token 的 domain / path 来源不同。

**失效判定与 SSO 闭环**：

- 默认 `HTTP 401` 或 `body.code == 401` 判失效；宿主可实现自定义判定方法，实现后完全覆盖默认逻辑；
- 失效后标记 `needLogin`，调用宿主 `requestSsoTokenWithInvalidToken:...` 弹登录；返回 YES 后必须回调新 SSO Token，否则等待请求永久挂起；
- SSO 登录本身用 `requestingDict` 去重，避免并发弹多个登录页；
- `clearAllToken` 同时清内存 Token、`NSHTTPCookieStorage` 与 `WKWebsiteDataStore` 中的 Cookie。

**接入注意点**：

- 为了让 `WKURLSchemeHandler` 能拦截 http/https，SDK 会 swizzle `WKWebView.handlesURLScheme:`，这是**全局影响**，接入前要评估工程里其他 WebView；
- 静态资源不注入 Token；主文档请求目前也按 Ajax 处理，需要按业务确认是否拦截；
- 日志里 Token 只保留末位片段，不能把完整 Token / Cookie 打出来；
- 宿主协议必须提供主 / 子 Token 接口地址、SSO 配置、登录能力和 scheme handler，缺一项都会让链路断开。

**面试一句话**：「Web Token SDK 把登录态拆成主 / 子两级 Token：主 Token 用 SSO 换，子 Token 用主 Token + clientId 换；同 clientId 并发合并、401 触发 SSO 后重放被阻断的 Ajax 请求，静态资源透传；核心风险是 SSO 回调不闭环、多个 WebView 回调漏发和 Swizzle 的全局影响。」

---

## 5. JS SDK 客户端设计（H5 侧）

- 场景：H5 侧不能假设 Native 注入一定就绪，也不能把 callback 函数直接传给 Native；SDK 要提供稳定的 Promise 风格 API。
- 做法：SDK 用单例 + Proxy 防止未初始化调用；调用走约定全局桥对象，传 `target / action / callbackId / data`；callbackId 由随机串 + 自增计数生成，callback 存在本地表里；用 `Promise.race` 在回调与超时之间裁决；等待 Native 注入时用队列 + 有限轮询（20 次 × 50ms），超时清空回调并报错。

**详情（面试官追问时这样展开）**：
- **一次调用的完整链路**：`call({action, data, timeOut})` → 组默认 target 与参数 → 序列化特殊字符、把函数参数转成 callback 名 → 注册 callback 与可选超时 → 触发 beforeCall hook → 等桥就绪后 `call(JSON.stringify(params))` → Native 回调 `callbackToJs(callbackId, json)` → 解析数据、触发 afterCall hook、resolve Promise 并删除 callback。无回调的 API 直接返回成功占位，不挂起调用方。
- **为什么轮询而不是一次性判断**：H5 脚本可能先于 Native 注入执行，直接调会失败；把等待者放进队列，轮询到桥对象出现后统一放行，调用方无感知。轮询上限 20 次，超时后清空 callback 表，避免悬挂 Promise 与重复回调。
- **函数参数怎么处理**：JS 函数不能跨 WebView/Native 边界传递，SDK 把函数换成 callback 名存进本地表，由 Native 回调时再取回执行；对引号、反斜杠等特殊字符做编码，回调解析时反向解码。这样 API 仍可写成「传个回调」，底层却只传字符串。
- **hooks 解决什么问题**：beforeCall / afterCall / nativeNotice / timeout / error / cancelCallback 六个钩子，让业务可统一做埋点、日志、超时告警和取消清理，不必在每个 API 调用点重复写。
- **事件订阅怎么分域**：支持本页事件、Web 自定义事件、Native 消息中心事件三类；消息中心事件要先向 Native 注册订阅，生命周期与保留事件名不允许业务占用，避免误触发系统事件。

---

## 6. 系统分享：文本 / 图片 / 链接与指定渠道

**场景**：H5 页面要发起分享，Native 提供系统分享面板；同时支持指定渠道（如社交 App）和「保存到相册」，失败或渠道未安装要有回退，不能让页面卡住。

**做法**：
- H5 通过桥传入 `shareType`、`content`、`shareSubj`、`imgLink`；Native 按 `content` 类型构造分享项——文本直接用、链接转 `URL`、图片把 base64 解成 `UIImage`，类型不对直接回错误码；
- 默认走 `UIActivityViewController(activityItems:applicationActivities:nil)`；iPad 必须设置 `popoverPresentationController` 的 `sourceView` / `sourceRect` / `permittedArrowDirections`，否则直接崩；
- 指定渠道时先 `canOpenURL` 判断 App 是否安装，再 `openURL`；未安装或失败回退系统分享面板，不静默失败；
- `imgLink` 存在时先异步下载图片：成功则「文本 + 图片」一起分享，失败降级为纯文本，不能因为图片失败就阻断分享；
- 保存到相册单独做权限判断，`granted` / `limited` 才写入，拒绝时给明确引导；
- `completionWithItemsHandler` 只回调一次——用标志位防重复；`completed` 视为成功，否则带错误回 H5。

**关键代码形态**（脱敏）：

```swift
let activity = UIActivityViewController(activityItems: items, applicationActivities: nil)
if let popover = activity.popoverPresentationController {
    popover.sourceView = top.view
    popover.sourceRect = CGRect(x: top.view.bounds.midX,
                                y: top.view.bounds.midY,
                                width: 0, height: 0)
    popover.permittedArrowDirections = []
}
top.present(activity, animated: true)

activity.completionWithItemsHandler = { _, completed, _, error in
    guard !didCallback else { return }
    didCallback = true
    // completed 成功；否则回 error
}
```

**详情（面试官追问时这样展开）**：

- **怎么找到可 present 的控制器**：从 `UIApplication.shared.connectedScenes` 里筛 `UIWindowScene`，取 `keyWindow` 的 `rootViewController`；不要依赖旧的单例 `keyWindow`，多场景 / iPad 上会拿错；present 必须在主线程。
- **为什么要防重复回调**：`UIActivityViewController` 的 completion 在部分系统版本 / 分享渠道下可能多次触发；不设标志位会让 H5 收到多次成功回调，重复埋点或重复刷新。
- **指定渠道与系统面板怎么选**：渠道可用 URL scheme 直接跳（如社交 App），但前提是 `canOpenURL` 为真且 scheme 在白名单里；否则回退系统面板，避免 H5 传任意 scheme 造成安全问题。
- **图片分享为什么要限制大小**：base64 图片直接解码可能很大，先限制尺寸和字节数，超大图先压缩再进分享面板，避免 OOM。
- **保存到相册的权限怎么走**：请求相册权限，只在 `granted` / `limited` 时写；被拒时给引导去设置页，不静默失败，也不把「保存失败」说成「分享失败」。
- **和 H5 的边界**：分享内容来自 H5，Native 负责 URL scheme 白名单、图片大小限制和权限边界；H5 只拿成功 / 失败回调，不接触系统 API。

**面试一句话**：「系统分享不是弹一个面板就完了：内容按类型构造，指定渠道先 `canOpenURL` 且校验 scheme 白名单，图片异步下载失败降级纯文本，iPad 要配 popover 锚点，completion 要防重复回调；Native 守住权限、体积和 scheme 边界，H5 只拿结果。」

## 7. 大文件流式传输到 WebView

**场景**：H5 要打开大文件或视频，不能把整个文件读进内存；还要支持边下边播、失败重下、页面取消后不再回调。

**做法**：
- 自定义 scheme 拦截 WebView 资源请求，只在 `...://fs/read?realUrl=...` 这一条路径处理；`realUrl` 区分本地相对路径和远端 URL；
- **远端未命中缓存**：`URLSession` 收到一段 data 就 `task.didReceive(data)` 交给网页，同时把 data 追加写进临时文件；另写一份 `.info` sidecar 保存原始状态码和响应头；
- **同一 URL 单写者**：`writeFileTask` 保证只有一个任务写缓存，写失败就删除缓存文件，下次请求重新下载，避免半截文件被当成完整缓存；
- **缓存命中**：`FileHandle` 按 1MB 分块读，逐块 `task.didReceive(chunk)`，最后 `didFinish`；分块读放到 detached task 里避免主线程磁盘 IO，回调仍回主 actor；
- **响应头**：本地文件按扩展名推 MIME、用文件大小填 `Content-Length`；远端缓存用 sidecar 还原状态码和响应头，统一补 `Access-Control-Allow-Origin`；
- **生命周期**：`@MainActor` 的 `taskSet` 用 `ObjectIdentifier` 记活跃 task，`stop` 时移除，所有回调前都检查——页面已经取消再回调会崩；
- **错误与循环引用**：统一错误码 + 文本 body + CORS；URLSessionDelegate 用弱引用持有宿主，打破「宿主 → session → delegate → 宿主」的环。

**关键代码形态**（脱敏）：

```swift
// 缓存命中：分块读，不整包进内存
while true {
    let chunk = await withCheckedContinuation { cont in
        Task.detached {
            cont.resume(returning: handle.readData(ofLength: 1024 * 1024))
        }
    }
    if chunk.isEmpty { break }
    guard activeTasks.contains(ObjectIdentifier(task)) else { return }
    task.didReceive(chunk)
}
if activeTasks.contains(ObjectIdentifier(task)) { task.didFinish() }
```

**详情（面试官追问时这样展开）**：

- **为什么不用 `Data(contentsOf:)` 一次读完**：大文件（视频 / 安装包）一次读进内存会造成内存峰值，低端机直接 OOM；分块读把内存占用固定在块大小。
- **为什么要 sidecar 存响应头**：缓存命中时没有原始网络响应了，但网页仍需要正确的 `Content-Type`、`Content-Length` 和状态码；把元数据和文件分开存，恢复响应时不用重新请求网络。
- **为什么要单写者**：同一个 URL 可能同时被 H5 请求多次，两个任务交错写同一个文件会写出混合内容；用 `writeFileTask` 限定一个写任务，其他任务只拿数据、不写盘。
- **为什么 `stop` 要从 taskSet 移除**：`WKURLSchemeTask` 在 WebView 取消后不能再回调，`didReceive` / `didFinish` 会触发异常；用 `ObjectIdentifier` 集合在每次回调前校验，比持有 task 避免循环引用更安全。
- **为什么读文件放 detached**：磁盘 IO 可能慢，放在主 actor 上会卡 UI；但 `WKURLSchemeTask` 的回调仍要在主线程，所以用 continuation 把数据送回主 actor 再回调。
- **进度事件太少怎么办**：分块大小直接影响网页收到的进度次数；块太大进度稀疏，块太小回调频繁。源码里实测过「响应太快只收到两个进度」的问题，调节块大小或做轻量节流，不要先上人为 sleep。

**面试一句话**：「大文件不能整包进内存：未命中缓存时 URLSession 边下边回传边写盘，命中时按 1MB 分块回传；用 sidecar 还原响应头、单写者避免缓存竞态、taskSet 防止取消后回调。难点不在分块本身，而在缓存状态、任务生命周期和 WebView 回调时机的组合。」

## 8. 容器转场动画与返回手势

### 8.1 转场动画与手势常识

**一次转场由三件事组成**：
- `UINavigationControllerDelegate` 在 push / pop 时返回 `id<UIViewControllerAnimatedTransitioning>`；
- 动画对象实现 `transitionDuration` 和 `animateTransition:`，从 `UIViewControllerContextTransitioning` 拿 fromVC / toVC / containerView；
- 动画结束必须调用 `completeTransition:`，并用 `transitionWasCancelled` 判断是完成还是取消。

**交互式转场**：
- 同一个代理再返回 `id<UIViewControllerInteractiveTransitioning>`，通常是 `UIPercentDrivenInteractiveTransition`；
- 手势过程中调 `updateInteractiveTransition(progress)`，松手按阈值调 `finishInteractiveTransition` 或 `cancelInteractiveTransition`；
- `completionSpeed` / `completionCurve` 决定松手后剩余动画的手感；交互式时动画曲线用 linear，非交互式用 easeOut 更自然。

**系统返回手势**：
- `UINavigationController.interactivePopGestureRecognizer` 是系统自带的侧滑返回；自定义侧滑时要**禁用它**，否则两个手势会同时响应；页面退出时恢复原状态。
- 恢复时不能挑手势正在 changed / began 的时机，否则会留下半截交互状态。

**手势冲突怎么判**：
- 用 `UIGestureRecognizerDelegate.gestureRecognizerShouldBegin` 决定要不要接管；
- WebView 场景先看 `webView.canGoBack`——H5 有历史时优先让 H5 返回，而不是 Native pop；
- 再看方向（只接右滑）、起点（左边缘一定范围内）、页面栈深度（至少两个 VC）。

**常见坑**：
- 取消转场后没有把 fromVC / toVC 的 transform 复位，页面留下偏移；
- 没调 `completeTransition:`，导航栈卡在「转场中」；
- 主线程做重活导致动画掉帧；
- 导航栏隐藏 / 显示时机不对，转场中露出黑条或跳动。

### 8.2 项目里的实现

**配置层**：单例管理器提供三个开关 / 参数——`customOpen`（是否启用自定义动画）、`customPop`（是否启用自定义返回手势）、`globalTransition`（全局动画名）；宿主可返回自定义动画对象，返回 nil 才回退到内置动画。

**按容器选动画**：push 看 toVC、pop 看 fromVC，只有 Hybrid 容器才走自定义。动画名优先级是**单个容器的 `animationName` > 全局动画名**；内置支持从底部推入和从右侧推入两种效果。动画时长 0.25s，交互式用 linear、非交互式用 easeOut。

**返回手势**：
- 容器 `viewDidLoad` 时挂一个 pan 手势，默认只在左侧边缘 100pt 内、向右滑生效；
- `webView.canGoBack` 为真或页面栈只有一个 VC 时直接不接管，避免和 H5 返回 / 根页面冲突；
- 进度 = `abs(translation.x) / 屏宽`；松手时 `progress > 0.5` 或右扫速度大于阈值就完成，否则取消；
- 只在 `customOpen && customPop && 当前容器有动画` 时禁用系统 `interactivePopGestureRecognizer`，`viewDidAppear` 重装、`viewWillDisappear` 卸载；
- 通过 delegate 把 began / update / ended / failed 回调给业务，便于 H5 做埋点或联动。

**H5 侧配置**：页面参数里可以关转场动画、指定 `animationName`、控制返回手势是否启用及触发区域，容器解析后写入当前 VC，不改桥内核。

**面试一句话**：「转场不是写个动画块就完了：要用 navigation delegate 返回动画对象，交互式转场靠 percent-driven 更新进度，取消时复位视图并 completeTransition。容器里把动画做成可配置——全局开关 + 单页动画名 + 宿主自定义代理；返回手势要先让 H5 返回，再判边缘、方向和页面栈，并和系统侧滑互斥。」

---

## 相关

- 面试题库 C1 / C3 / C4 / D1 / D2：[面试题库-中英双语.md](../../jobs/面试题库-中英双语.md)
- 简历条目速查：[简历条目-详细内容速查.md](../简历条目-详细内容速查.md)
