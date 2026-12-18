# 人寿 App 实践

> 说明：本文件从 [iOS架构与工程实践.md](iOS架构与工程实践.md) 拆出人寿 App 相关实现，按「网络层 → 登录 → UI → 推送 → 通用链接」组织，便于面试前集中复习。内容已脱敏。
> 网页版：[详情-人寿App实践.html](详情-人寿App实践.html)。
> 配套：[简历条目-详细内容速查.md](../简历条目-详细内容速查.md)、[面试题库](../../jobs/面试题库-中英双语.md)。

---
## 1. 人寿 App 网络层（APIService + 三层抽象）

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

- **统一请求模型长什么样**：请求体分 请求头 / 请求体——头部带语言、加密标记、流水号和时间戳，Body 放业务入参。Repo 只需声明 endpoint、Request、Response，调用方统一走 `APIService.makeRequest(repo:)`，新增接口不重复写 URL、加密和错误分支。
- **请求体加密怎么做**：随机生成一次性对称密钥加密业务 Body，再用当前环境的公钥加密这把密钥，连同密文一起提交；明文 Body 不进网络请求。公钥按环境从资源包加载并缓存，切换环境时同步切换，避免测试包和生产包串用。
- **H5 请求怎么复用 Native 链路**：H5 通过桥发起通用请求，Native 把它包装成动态 Repo 走同一个 `APIService`；所以加密、重试、超时、错误码映射对原生页面和 H5 页面是一致的，不会出现「H5 自己发一条裸请求」的旁路。

---

## 2. 登录认证与 SSO

（这是人寿 App 的登录链路，与 Hybrid 桥接无关。）

- 完整链路：账密登录（前端端到端加密）、注册、忘记密码、SSO、FIDO 设备绑定 / 生物识别、掩码格式输入框、图形 / 短信验证码（含语音播报）；
- SSO 由外部 App 通过 URL 回传 token / 握手 token，App 解析参数后调用服务端换登录态；
- 登录态存本地存储中心；服务端返回设备绑定状态，驱动 FIDO 注册、重绑或认证分支；
- 生物识别走 FIDO 本地授权，生物特征不上传，敏感数据不落盘。

**详情（面试官追问时这样展开）**：

- **SSO 怎么接**：外部 App 通过 URL 回调带 token 和 握手 token；App 在统一 URL 入口解析参数，先拉功能开关决定是否展示 SSO 入口，再用 token 换登录态。登录响应里的设备绑定状态决定后续分支：未绑定走注册页、异账号同设备走重绑提示、已绑定则认证后进首页。
- **登录态与会话怎么管**：用户对象存本地存储中心，退出登录时同时清空缓存容器与 WebView 页面。会话超时由网络层统一累计：活跃时每秒 +1，进后台记时间戳、回前台补算后台秒数，超过阈值就登出并提示。
- **生物识别的正确定位**：Face ID / Touch ID 用于本地授权生成一次性认证码，服务端只认 FIDO 校验结果；不是把生物特征当密码上传，也不是简单的「解锁 Keychain token」。失败按业务码回退到密码或系统密码。
- **敏感输入与验证码播报怎么讲**：掩码格式输入框按「输入时规范格式、明文不进日志/缓存」讲；对外展示的脱敏 ID 按「可见位数受控」讲。图形/短信验证码由服务端校验，语音播报走无障碍通道，不把验证码回显到可回放的日志里。这条的重点是登录链路的敏感信息处理，不是某个控件的 API。
- **密码端到端加密怎么做**：登录前先向服务端取一次性公钥、随机数和会话标识，前端按 RSA-OAEP / SHA-256 在本地加密密码后再提交，明文密码不进请求体；FIDO 设备标识随登录请求上报，服务端据此判断设备绑定状态。面试按「挑战 → 前端加密 → 服务端验签/验密」讲，不展开内部字段名。
- **FIDO / 生物识别怎么闭环**：注册走「本地初始化 → 服务端下挑战 → 本地注册 → 回传结果 → 绑定设备标识」；认证走「本地授权生成一次性码 → 服务端校验 → 返回客户端标识」。服务端按设备绑定状态分流：未绑定走注册页，异账号同设备走重绑提示，已绑定则认证后进入首页。Face ID / Touch ID 只是本地解锁手段，生物特征不上传。
- **敏感输入的 UX 细节**：证件号输入框默认遮蔽、提供显示/隐藏切换；大写规范化只在值真的变化时赋值，避免光标跳动；动态字体与本地化提示跟随全局配置。验证码限制 4 位、支持语音播报和刷新，视图消失时主动释放焦点，避免输入焦点残留。

- **登录表单怎么校验**：用轻量 schema 只做必填和邮箱格式校验，提交前一次性解析出「字段 → 错误」，有错就不发请求；错误通过输入框下方的 inline error 就地展示，不在页面里散落 `if (code == ...)`。
- **验证码生命周期怎么管**：进入页面且没有图片时拉取验证码；图片在后台解码，不阻塞主线程；刷新或登录失败时先清空旧图片、旧 key 和错误，再强制重新拉取，避免用旧验证码重试。登录请求带上 验证码标识 / 验证码输入，由服务端做最终校验。
- **H5 注册与 FIO 绑定闭环怎么做**：设备未绑定时，Native 推一个 H5 绑定页并带上必要的用户上下文；H5 需要生物识别能力时通过桥调用 Native，Native 完成注册 / 认证 / 解绑后把状态回给 H5；注册成功后把临时登录升级为正式登录并准备主页。用户信息回写走统一的会话数据通道，H5 后续可以读回同一份数据；Native 不因为一次回写就直接写「已登录」，状态仍由正式登录流程推进。
- **密码加密的注入边界**：加密脚本在隐藏 WebView 中执行，先等待 crypto ready，再以 JSON 序列化参数调用，避免把密码直接拼进 JavaScript 字符串；明文密码只存在于输入框和加密前的内存里。

---

### 2.1 表单校验方案：轻量 schema

**方案**：把「必填 / 格式」声明成 schema，提交时一次 `parse`，得到 `isValid` 和「字段 → 错误」字典；View 只读错误字典渲染 inline error，业务代码不再散落 `if field.isEmpty / if !isEmail`。新增字段只改 schema 和错误文案，调用点不变。

**为什么适合登录表单**：
- **规则集中**：必填、邮箱格式、trim 顺序写在一处，避免每个页面各写一套；
- **一次解析**：校验结果一次返回，能同时显示多个字段错误，而不是逐条弹窗；
- **易测**：schema 是纯逻辑，不依赖 UIKit / SwiftUI，可直接单测各种输入组合；
- **错误可本地化**：schema 返回错误类型，View 层再映射成当前语言的文案。

**伪代码**（脱敏，不照抄内部实现）：

```swift
// 1. 声明规则
let loginSchema = FormSchema([
    "username": StringRule().required(message: .required).email(message: .invalidEmail),
    "password": StringRule().required(message: .required),
    "captcha":  StringRule().required(message: .required)
])

// 2. 提交时一次解析；required 内部先 trim 空白
let result = loginSchema.parse([
    "username": username,
    "password": password,
    "captcha": captchaInput
])

// 3. 有错就停，不发请求；错误按字段回填
guard result.isValid else {
    usernameError = result.errors["username"].map(localize)
    passwordError = result.errors["password"].map(localize)
    captchaError  = result.errors["captcha"].map(localize)
    return
}

// 4. 无错才进入登录请求
await login(username: username, password: password, captcha: captchaInput)
```

**详情（面试官追问时这样展开）**：

- **输入校验怎么做**：ViewModel 用 `@MainActor ObservableObject` 持有用户名、密码、验证码输入以及四类错误状态；校验只启用必填和邮箱格式两条规则，`required` 会先 trim 空白，`parse` 返回 `isValid` 与「字段 → 错误」字典。任一字段有错直接 return，不发请求；错误通过字段下方的 inline error 显示，登录失败信息单独显示在表单底部。
- **输入状态怎么收口**：密码变化时清空上次的登录错误，避免用户改了密码还看到旧提示；点击表单空白处收起键盘，提交时先清空焦点；用户名限制邮箱键盘、关闭自动大写与纠正、限制最大长度，验证码限制 4 位并支持图片 / 语音 / 刷新。

**边界**：schema 只管本地格式校验，密码是否正确、验证码是否有效、账号是否注册都由服务端判定；本地规则报错不发请求，服务端报错写到表单底部的 `loginError`。两者不要混成一套错误码。

### 2.2 生物识别：本地授权与 FIDO 闭环

**常识**：

- **LocalAuthentication 只做本地校验**：系统返回成功 / 失败，App 拿不到人脸 / 指纹模板，更不能把生物特征上传；`NSFaceIDUsageDescription` 是上架必需。
- **正确定位是「本地解锁 + 服务端校验」**：生物识别只负责解锁 Keychain / Secure Enclave 里的私钥，服务端通过挑战 — 签名 — 验签判断身份；「Face ID 通过」本身不等于登录态。
- **设备绑定**：注册时生成设备密钥对，私钥存本地安全区域、公钥注册到服务端；认证时用服务端挑战让私钥签名，服务端验签；换设备 / 重装需要重新绑定。
- **策略选择**：`deviceOwnerAuthenticationWithBiometrics` 仅允许生物识别；`deviceOwnerAuthentication` 包含设备密码兜底，适合支付 / 账户类敏感操作。
- **状态判断**：调用前先看 `canEvaluatePolicy`、`biometryType`；`evaluatedPolicyDomainState` 变化说明生物信息录入发生变化，需要重新绑定；`biometryLockout` 要引导用户走系统密码解锁。
- **错误分支要分层**：`userCancel` 不反复弹窗；`biometryNotEnrolled` / `passcodeNotSet` 引导设置；`biometryLockout` 引导系统解锁；服务端返回的设备绑定状态决定走注册、重绑还是认证。
- **边界**：越狱 / Hook 可以绕过本地生物识别结果，所以最终裁决必须在服务端；本地结果只用于解锁本地密钥和提升体验。

**示例（脱敏伪代码）**：

```swift
let context = LAContext()
var error: NSError?
guard context.canEvaluatePolicy(.deviceOwnerAuthentication, error: &error) else {
    // 引导设置生物识别或设备密码
    return
}
context.evaluatePolicy(.deviceOwnerAuthentication, localizedReason: "验证身份以继续") { ok, err in
    guard ok else { /* 按 LAError 分支处理取消 / 锁定 */ return }
    // 用已解锁的私钥对服务端挑战签名，交给服务端验签
}
```

### 2.3 MFA：多因素认证与风险联动

**常识**：

- **MFA 是「两类不同因素」**：知识因素（密码 / PIN）、持有因素（设备 / 动态口令 / 硬件密钥）、生物因素（Face ID / 指纹）；密码 + 另一个密码不算 MFA。
- **常见第二因素**：短信验证码（覆盖广但容易被拦截 / 社工）、TOTP 动态口令（离线可算、需时钟同步）、推送确认（体验好但要防误触与钓鱼）、FIDO / WebAuthn（抗钓鱼最强，依赖设备与服务端支持）。
- **服务端才是裁决方**：App 只负责采集与展示，MFA 是否通过由服务端验证一次性 token；客户端不能拿「Face ID 成功」直接当 MFA 结果。
- **风险联动**：登录、改绑设备、支付、查看敏感信息等按风险分级，低风险静默、高风险 step-up；同一个会话里验证过一次不代表所有操作都免验证。

**典型链路**：

```text
业务请求 → 服务端返回 mfaRequired + challengeId
  → H5 通过 JSBridge 调起原生 MFA 页面
  → 原生完成本地生物识别 / 设备密钥签名，向服务端换取一次性 token
  → H5 带 token 重新提交业务请求
  → 服务端验证 token、绑定业务意图、单次消费后失效
```

**客户端注意点**：

- JSBridge 里的 MFA 是**敏感能力**：走白名单 + 参数校验 + 明确授权，不能把 token / 验证码写进日志或回传给任意页面；
- token 短 TTL、单次使用、绑定业务意图（转账 / 改绑 / 登录），避免被截后复用；
- 处理取消、超时、锁定、网络中断与重试：取消要明确回调错误码，不能静默挂住；
- 保留备用路径（备用码 / 人工客服 / 设备解冻），但备用路径同样要有审计与限流。

**面试一句话**：「MFA 的关键是因素类型要不同、服务端验一次性 token、按风险 step-up；客户端只负责安全采集和桥接调用，不能把本地生物识别成功直接当成认证通过，也不能让 token 脱离业务意图复用。」

## 3. 掩码输入控件与脱敏标识符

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

## 4. SwiftUI 设计系统

（这是人寿 App 的 UI 架构与组件体系，与 Hybrid 桥接无关。）

- 抽象 UI 与视觉规范，建立可复用组件体系；
- 统一弹窗、全局 Loading，被后续业务页直接复用；
- 颜色 / 字号 / 尺寸抽成 Design Token，业务视图不写魔法数字；
- 统一多语言与全局字体缩放，Native 与 H5 的文案、字号跟随同一份配置。

**详情（面试官追问时这样展开）**：

- **组件怎么被业务复用**：把颜色、字号、间距、圆角抽成统一的 Design Token，组件只读 Token 不写魔法数字；统一弹窗和全局 Loading 做成单例入口（如 `Toast.show(...)`），业务页一行调用即接入，视觉改一处全量生效。
- **SwiftUI 与 UIKit 混用怎么讲**：需要精细手势/列表控制的场景仍用 UIKit，新业务页用 SwiftUI；双向桥接用 `UIHostingController` 承载 SwiftUI 页面、`UIViewRepresentable` 包装 UIKit 组件，视觉统一靠同一套 Design Token。按「按场景选型 + 统一视觉规范」讲，不把混编说成技术债。
- **导航怎么在 SwiftUI / UIKit 间统一**：封装一个导航工具，遍历前台场景的 window（keyWindow 优先）并递归查找可见 `UINavigationController`，包含 presented 链；早期启动时拿不到就按固定间隔重试（10 次 × 60ms）。SwiftUI 页面用 `UIHostingController` 包一层再 push，业务侧不用各自写遍历逻辑。

- **Design Token 怎么分层**：语义色按用途命名而不是按色值命名；字体分别给 SwiftUI 与 UIKit 一套入口，业务只用 `.dynamicFont(...)` 这样的修饰器；尺寸常量集中管理。新增页面先选 Token，不允许直接写字面量，视觉改一处全量生效。
- **多语言与字体缩放怎么贯通**：项目里由设计系统统一配置，Native 与 H5 共用语言 / 字号设置；文案 key、App 内切换、语言包兜底和动态字体适配见 [iOS架构与工程实践.md](iOS架构与工程实践.md) §5.1。

## 5. 推送、角标与点击通知到 H5

### 5.1 推送常识

**是什么**：远程推送走苹果的 APNs（Apple Push Notification service）。App 不直接连 APNs，系统替设备维持一条长连接；业务服务端把请求发给 APNs，APNs 按 device token 下发到设备。所以推送依赖「服务端 → APNs → 设备」这条链路，不是 App 自己轮询。

**完整链路**：

1. 首次启动调 `UNUserNotificationCenter.requestAuthorization` 申请 alert / badge / sound 权限；
2. 调 `UIApplication.registerForRemoteNotifications` 注册；
3. 系统回调 `didRegisterForRemoteNotificationsWithDeviceToken` 给出 device token，App 上传业务服务端；
4. 服务端按 token 组装 payload 调 APNs（HTTP/2，token-based JWT 或证书两种认证）；
5. APNs 下发：前台交给 App 决定展示、后台 / 锁屏由系统展示；
6. 用户点击 → `didReceive response`，App 按 payload 做路由。

**前置条件**：

| 项 | 说明 |
|---|---|
| App ID | 开启 Push Notifications capability |
| 认证方式 | `.p8` token-based（推荐，无过期日）或 `.p12` 证书（有有效期，需续期） |
| 签名环境 | `aps-environment` 由签名配置决定，开发走沙盒、上架走生产，两套 token 不通用 |
| 设备 | 远程推送必须真机，模拟器收不到 |
| 用户授权 | 权限被拒就收不到横幅；要能降级到应用内红点 / 消息中心 |

**三种通知形态**：

| 形态 | 触发方 | 特点 |
|---|---|---|
| 远程通知 | 服务端 → APNs | 可离线到达、跨设备；依赖网络与 APNs |
| 本地通知 | App 本地 `UNNotificationRequest` | 不依赖网络，用于定时 / 条件提醒 |
| 静默推送 | 远程 payload 带 `content-available: 1`，不带 alert / sound / badge | 不打扰用户、后台唤醒刷新内容；有配额且系统不保证立即送达 |

**payload 结构**（脱敏示例）：

```json
{
  "aps": {
    "alert": { "title": "...", "body": "..." },
    "badge": 3,
    "sound": "default",
    "content-available": 1,
    "mutable-content": 1
  },
  "业务自定义字段": "..."
}
```

- `aps` 是系统保留字典，展示、角标、声音、静默标记都放这里；业务字段放同级；
- `alert` 可以是字符串或字典；`mutable-content: 1` 配 Notification Service Extension 才能在展示前改内容 / 解密 / 下载富媒体附件；
- payload 有体积上限（约 4KB），内容多就让客户端按标识回服务端拉。

**回调分场景**：

| 状态 | 回调 | 要点 |
|---|---|---|
| 前台收到 | `UNUserNotificationCenterDelegate.willPresent(_:withCompletionHandler:)` | 前台默认不弹横幅，要在这里指定 `presentationOptions` 才会展示 |
| 用户点击 | `didReceive(_:withCompletionHandler:)` | 从 response 的 payload 取路由参数；处理完调 completionHandler |
| 后台唤醒 | 静默推送触发 `didReceiveRemoteNotification` + `fetchCompletionHandler` | 必须调 completionHandler，否则系统按超时处理、影响后续配额 |
| 冷启动点击 | `launchOptions[.remoteNotification]` | 此时页面栈还没就绪，要暂存等首页起来再处理（见 §5.2） |

**device token 的几个事实**：

- 它是「App + 设备 + 环境」维度的标识，**不是用户标识**，不能拿它当用户账号；
- 重装 App、换设备、备份恢复后可能变，所以每次启动都注册并把最新 token 更新到服务端；
- 注册失败系统不抛异常，要走 `didFailToRegisterForRemoteNotificationsWithError` 单独处理；
- 沙盒 token 只能在开发环境用，环境搞混是「收不到推送」的高频原因。

**送达语义（面试常追问）**：APNs 是尽力而为——不保证送达、不保证顺序，设备离线时同一 App 的多条通知还可能被合并。所以推送只当「提醒 + 唤醒」用，真正的业务内容不能只塞在 payload 里，客户端联网后要按 ID / 序号从服务端拉全量或增量补齐，见 [iOS架构与工程实践.md](iOS架构与工程实践.md) §10「离线与推送」。

**常见坑**：
- 角标以服务端为准，本地不做加减，避免和服务端不一致；
- payload 超 4KB 会被拒，长文本改成「提示 + 回服务端拉详情」；
- 用户关了通知权限要有降级路径，别把关键链路只挂在推送上；
- 静默推送有配额、不可当实时通道，处理完及时调 completionHandler；
- 证书 / token 过期或环境用错是收不到推送的首要排查点，先看注册回调再查服务端发送日志。

### 5.2 项目里的实现

**场景**：App 要接收系统推送、维护应用图标角标，并在用户点击通知后把页面带到对应的 H5 内容（如通知中心）；冷启动或未登录时点击也不能丢。

**做法**：
- **注册与 token**：`didRegisterForRemoteNotificationsWithDeviceToken` 把 device token 交给推送组件，存到 AppState，由 H5 通过桥上传业务服务端；注册失败单独处理，不影响其他登录流程。
- **收通知与角标**：前台收到 `UNNotification` 交给组件；后台 / 冷启动拿到 payload，解析 `aps.badge`——iOS 17+ 用 `UNUserNotificationCenter.setBadgeCount`，低版本用 `applicationIconBadgeNumber`；角标以服务端下发为准，进入对应页面后再重算或清零。
- **点击分发**：`UNNotificationResponse` 先交给统一 AppState；如果未登录（没有 user / clientId），把 response 存成 `pendingNotification`，登录完成后补处理，避免点击丢失。
- **带到 H5**：按 payload 里的 路由标识 / 动作标识 打开对应离线包页面（如通知中心），参数随页面 URL 传入，H5 按参数定位内容；如果页面已经打开，则通过 Native 消息中心事件 / JSBridge 通知页面刷新，不重复开容器。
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
    // 按 payload 路由到 H5 通知中心，带路由标识与动作标识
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

## 6. 通用链接（Universal Links）

### 6.1 通用链接常识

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

### 6.2 项目里的实现

**链路**：
- 各环境 entitlements 配不同 `applinks:` 域名，网站侧由 Web 团队维护 AASA；
- SwiftUI 入口用 `.onOpenURL { url in ... }` 接通用链接和自定义 scheme，转给统一的 `AppState.handleOpen(url:)`；
- 冷启动时 root 还是 splash，链接不能立刻处理——先存 `pendingOpenUrl`，等进入主界面后在 `handlePandingActions` 里短暂延迟再消费，避免被启动流程覆盖；
- 参数解析优先取 `params` 里的 percent-encoded JSON，失败再退回 query dictionary；字段包括 业务返回码、token、业务 token、保单号、`source`；
- 按 业务返回码 分流：`0` 未登录则带参数走 SSO 登录，已登录则刷新首页 WebView 让页面自己读取 保单号；`16` 弹提示；`17` 引导注册；其他忽略。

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
    switch params.code {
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
- **为什么已登录时只刷新首页 WebView**：保单号 这类业务数据最终由 H5 页面消费；Native 直接开详情页容易和页面自己的路由状态冲突，刷新首页让 H5 从 URL 参数读取更稳。
- **params 为什么要做两种解析**：服务端下发的链接有时把全部参数塞进一个 JSON 字符串再编码，有时直接放 query；两种兼容，避免服务端改动就导致 App 打不开链接。
- **怎么保证安全**：先校验 host / path 在预期范围，再校验 token；`业务返回码为 0` 触发 SSO 时仍走正常登录链路，不能因为链接里有 token 就直接写登录态。
- **多环境怎么配**：debug / UAT / 生产分别配 entitlement 域名和 AASA；切包时最容易漏配，排查先看 entitlement 和 AASA 是否匹配，再看系统是否缓存了旧 AASA。

**面试一句话**：「通用链接不是自定义 scheme，而是域名 ownership 绑定的 https 链接：App 配 Associated Domains，域名提供 AASA，系统验证后静默打开 App。项目里用 `.onOpenURL` 统一接链接，冷启动先暂存、首页就绪后消费；参数兼容 JSON 和 query 两种形态，按业务返回码分流到 SSO、注册引导或首页刷新，并做 host/path 与 token 校验。」

---

## 相关

- [iOS架构与工程实践.md](iOS架构与工程实践.md)：MVVM、模块化、Swift Concurrency、工程化等通用 iOS 架构主题。
- [Hybrid与网络层.md](Hybrid与网络层.md)：Hybrid 容器与 JSAPI 桥接（与本文的 Native App 能力互补）。
- [简历条目-详细内容速查.md](../简历条目-详细内容速查.md)：按关键词定位。
