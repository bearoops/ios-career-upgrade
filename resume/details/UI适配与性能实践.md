# UI 适配与性能实践（脱敏版）

> 说明：本文件从原「iOS 架构与工程实践」按主题拆出，内容已脱敏——不含公司 / 客户名称、内部仓库名、内部文档路径与真实业务接口。
> 配合 [简历条目-详细内容速查.md](../简历条目-详细内容速查.md) 与 [详情速查总目录](../详情速查.html) 使用。

---

## 1. UI 与性能：Core Animation / Auto Layout / Modifier / 预加载
- **Core Animation**：图层动画与渲染，关键点是只在必要时触发 commit、避免离屏渲染；
- **Auto Layout**：约束布局，复杂界面注意约束数量与 `intrinsicContentSize`；
- **SwiftUI Modifier**：视图修饰器，注意 modifier 顺序影响布局与身份（identity）；
- **预加载**：分执行与使用两个阶段——执行阶段提前加载 / 初始化，使用阶段直接复用，避免重复构建；**不能加快首屏**，收益在后续页面打开；
- **首屏持久化**：冷启动先读本地快照渲染，再网络校正——展开见本文 §1.2。

**面试一句话**：「性能治理的抓手是：首屏用持久化快照消除空白，滚动场景用懒加载 + 预加载平衡流畅度与内存，动画避免离屏渲染。AI 客户端的首 Token 延迟优化是同一套思路。」

**详情（面试官追问时这样展开）**：

- **离屏渲染怎么避免**：完整专题见 [正常渲染与离屏渲染.md](正常渲染与离屏渲染.md)——含渲染四步链路、图层树与三棵树、触发场景表、工具定位方法、圆角/阴影/遮罩的代码示例与四个常见误区。一句话口径：纯色圆角（iOS 9+）不触发，图片圆角预生成位图并缓存、阴影给 `shadowPath`、圆角与阴影拆两个 layer，`shouldRasterize` 只在内容静态时用。
- **Auto Layout 性能注意点**：复杂页面约束数量多会拖慢布局；优先用 UIStackView 减少约束、避免不必要的 `invalidatesIntrinsicContentSize`，自定义 View 给出合理的 `intrinsicContentSize`。
- **SwiftUI modifier 顺序为什么重要**：`.padding().background()` 与 `.background().padding()` 视觉不同；modifier 顺序还会影响视图 identity，顺序变化可能导致状态丢失或动画重放，调整时要一并验证状态保持。
- **预加载怎么做**：列表用懒加载只构建可见区 + 一段缓存区，滚动接近尾部时提前拉取下一页；首屏用本地快照先渲染，网络数据到位后增量替换，不整屏重建。
- **曲线图表怎么讲**：按「数据抽稀 + 复用绘制层」讲——点数多时先按可见区间/屏幕像素抽稀，避免一个数据点一个视图；更新只刷新变化区间，动画用系统动画而不是逐帧手动刷新。不主动展开具体业务指标。


### 1.1 多语言适配与 App 内切换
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

### 1.2 曲线图表：抽稀与复用绘制层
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

**展开见**：[UI适配与性能实践.md](UI适配与性能实践.md) §1.2。


## 2. 相关

- [正常渲染与离屏渲染](正常渲染与离屏渲染.md)：渲染管线、图层树、圆角/阴影与离屏渲染取舍
- [iOS 架构与工程实践](iOS架构与工程实践.md)：架构主干与 MVVM 分层
- [人寿 App 实践](人寿App实践.md)：多语言与动态字体配置落地
- [简历条目-详细内容速查](../简历条目-详细内容速查.md)
