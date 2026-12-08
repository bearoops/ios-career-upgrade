# 组件库与 SDK（脱敏版）

> 说明：本文件是从过往工作经历中提炼的**面试可讲技术要点**，已做脱敏——不含客户名称、内部仓库名、内部文档路径与具体业务接口。
> 用途：配合 [简历条目-详细内容速查.md](../简历条目-详细内容速查.md) 使用；面试官问到「8 个 SDK」时按本文件回答。
> 原始资料不随本仓库分发，源码与内部文档不在本仓库内。

---

## 1. 总体背景

面向多条金融业务线的共性需求（加密、防截屏、扫码、协议、PDF 预览、手写签名、网络、证书），从 0 到 1 设计并交付 **8 个独立 Framework SDK**，按需集成、按版本发布，支撑同一 App 体系下各业务线统一接入与并行迭代。

**关键决策**：
- 对外暴露稳定协议 / facade，内部实现可替换——业务侧依赖协议而非具体类；
- 制定命名、SemVer 语义化版本与兼容性策略，业务升级无需改调用代码；
- 新增能力用可选参数或扩展方法，旧接口走废弃（deprecation）过渡，不直接删除；
- 配置 Git Hooks（pre-commit / commit-msg）门禁 + 打包发布脚本，SDK 发布从手工操作变成一条命令。

**详情（面试官追问时这样展开）**：

- **facade / 稳定协议怎么落地**：每个 SDK 对外只暴露一个 facade 类 + 一组 protocol，业务侧依赖协议不依赖具体实现；内部实现替换、优化都不改调用代码。
- **SemVer 怎么执行**：主版本号=不兼容变更，次版本号=向后兼容新增，修订号=bugfix；业务侧锁定次版本范围，升级不破坏编译；破坏性变更走主版本并给迁移说明。
- **兼容性与废弃过渡**：新增能力用「可选参数 / extension」追加，旧接口先标 deprecated 并保留至少一个版本周期，日志提示替代方案，确认无调用后再删——避免一次性 breaking change。
- **一键发布包含什么**：脚本串起「打 version tag → 构建 framework/xcframework → 校验产物 → 推送到制品库 / Spec 仓库」，配合 pre-commit / commit-msg 门禁，发布从手工十几步变成一条命令且可追溯。

---

## 2. 八个 SDK 的技术要点

| SDK | 能力 | 关键接口 / 算法（面试可讲） |
|---|---|---|
| Crypto | 对称 + 非对称加解密、签名验签 | AES-128 对称加密；RSA-OAEP 加密（`kSecKeyAlgorithmRSAEncryptionOAEPSHA256`）；RSA-PKCS1v15 签名验签（`kSecKeyAlgorithmRSASignatureMessagePKCS1v15SHA256`） |
| AntiCapture | 敏感页面防截屏 / 防录屏 | 监听截屏通知 + 安全遮罩覆盖；SwiftUI 侧用 `UIViewRepresentable` 桥接 |
| QRCode | 二维码识别（**已脱敏表述**） | 多码同时识别、二维码物件识别、GBK 内容解码——通过指定 `CFStringEncoding` 重新解码原始字节，解码失败走回调兜底 |
| Agreement | PDF 协议预览 + 滚动到底校验 + JS 桥接 | 滚动到最后一页触发确认；原生能力通过桥接暴露给 H5 |
| PDF 预览 | PDFKit 封装的预览组件 | 支持本地与在线 URL；翻页回调判断最后一页 |
| 手写签名 | 笔迹采集 + 签名图片生成 | 自定义 View 采集笔画，导出 UIImage |
| Networking | 统一网络层 | 统一请求入口 + 回调契约，供多业务复用 |
| Certificate | 证书处理与密钥交换 | 证书校验、RSA 密钥交换，与加解密链路配合 |

> **注意**：简历早期版本写「银行卡 OCR」，现已更正为**扫码 SDK**（二维码识别 + 物件识别 + GBK 解码）。面试按扫码能力讲。

**详情（面试官追问时这样展开）**：

- **Crypto 怎么落地**：AES-128 做正文对称加密（密钥由 RSA 交换或派生）；RSA 加密用 OAEP（`kSecKeyAlgorithmRSAEncryptionOAEPSHA256`），签名用 PKCS1v15（`kSecKeyAlgorithmRSASignatureMessagePKCS1v15SHA256`）；密钥存 Keychain、不硬编码，算法常量直接用系统常量避免自造实现。
- **AntiCapture 怎么落地**：监听截屏通知做事后告警，敏感页在 `applicationWillResignActive` 时盖一层安全遮罩（SwiftUI 用 `UIViewRepresentable` 桥接），回前台再移除；要说清边界——防不住越狱/外接录屏，定位是抬高门槛 + 满足合规，不是绝对防护。
- **QRCode 的 GBK 解码怎么做**：系统默认按 UTF-8 解码二维码字节流，遇到 GBK 内容会得到乱码或失败；做法是保留扫描出的原始字节，按约定的 `CFStringEncoding`（GBK / GB18030）重新解码，仍失败则通过 `decodeStringFailed` 回调把原始 model 抛给业务兜底；多码同屏识别靠一次扫描返回多个结果，物件识别用元数据里的坐标/类型区分。
- **Agreement 滚动到底校验怎么做**：用 PDFKit 渲染协议，监听 scrollView 的 contentOffset，到底部（末尾一页可见且滚动到阈值）才允许「确认已阅读」按钮可点；原生确认动作通过 JS 桥接暴露给 H5，H5 页面也能触发原生校验。
- **手写签名怎么做**：自定义 View 用 `touchesMoved` 采集点序列，连成贝塞尔路径渲染到 `CALayer`，导出 UIImage 后按需压缩上传；支持撤销上一步（回退点栈）和重签清空。

---

## 3. 高频追问与答案

**Q：怎么保证 8 个 SDK 升级时业务不用改代码？**
A：三个手段——稳定协议抽象（业务只依赖协议）、SemVer 控制升级节奏、新能力用可选参数/扩展方法并保留旧接口做废弃过渡。再配 Git Hooks 门禁和一键发布脚本，发布成本也降下来。

**Q：Crypto SDK 里加密为什么用 OAEP、签名用 PKCS1v15？**
A：PKCS#1 v1.5 填充存在已知的 chosen-ciphertext 攻击风险，加密用更安全的 OAEP；PKCS1v15 在签名场景没有 OAEP 要防的解密 oracle 问题，且实现广泛、确定性，所以签名用它。

**Q：GBK 解码为什么要单独处理？**
A：系统默认的字符串解码按 UTF-8，遇到 GBK 编码的二维码内容会解码失败。我们保留原始字节，允许指定 `CFStringEncoding`（GBK / GB18030）重新解码，失败时通过回调把原始 model 抛给业务层处理。

---

## 4. 面试讲述模板（STAR）

- **情境**：多条业务线重复建设加密、防截屏、扫码等能力，标准不统一、成本高。
- **任务**：从 0 到 1 建一套可按需集成的 SDK 体系。
- **行动**：抽象共性能力为 8 个独立 Framework；统一协议与 SemVer；上 Git Hooks 与一键发布脚本。
- **结果**：全业务线统一接入、并行迭代；业务侧升级无需改调用代码。

---

## 相关

- 面试题库 D3：[面试题库-中英双语.md](../../jobs/面试题库-中英双语.md)
- 简历条目速查：[简历条目-详细内容速查.md](../简历条目-详细内容速查.md)
