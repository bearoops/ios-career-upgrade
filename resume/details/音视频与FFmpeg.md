# 音视频与 FFmpeg（脱敏版）

> 说明：本文件整理自本人独立开源项目 [FFmpegKit / BearDemo](https://github.com/bearoops/FFmpegKit)，只含公开技术要点与通用 API，不涉及任何公司代码或隐私。
> 配合 [简历条目-详细内容速查.md](../简历条目-详细内容速查.md) 使用。

---

## 1. 项目定位与三层示例结构

**场景**：想把「FFmpeg C API 到底怎么用」「系统 AVFoundation 能做到什么程度」「VideoToolbox / AudioToolbox 底层硬编怎么接」讲清楚，而不是只会调一两个高层 API。

**做法**：做一个 iOS / macOS 音视频演示工程，分三层对照，每层都能一键运行、显示耗时与产物大小、分享输出文件：
- **FFmpeg 示例（16 个）**：信息探测、转码压缩、裁剪拼接、滤镜画面、音频处理、HLS 封装；每个示例同时显示等价的 CLI 命令；
- **系统库对比（6 个）**：AVFoundation 与 FFmpeg 侧同任务一一配对，可「仅运行系统库」或「一键对比」两边耗时与产物大小；
- **底层框架（4 个）**：直接调用 VideoToolbox / AudioToolbox C API，展示能力查询、H.264 硬编、PCM 采样率/格式转换与 AAC 编码。

各 Tab 自动用 AVFoundation 生成 3 秒带音轨的测试素材，打开即可跑，不依赖外部视频文件。

**面试一句话**：「这是一个能自证的音视频对照工程：同一任务分别在 FFmpeg、AVFoundation、VideoToolbox/AudioToolbox 三层实现，横向比耗时与产物，把'选哪层'变成可测量的判断而不是口头选型。」

---

## 2. FFmpegKit 桥接库的设计

**场景**：FFmpeg C API 状态多、指针与内存管理复杂，直接散落在业务/UI 里既难维护也容易出错。

**做法**：抽一层纯 Swift 桥接库 `FFmpegKit`（只封装底层管线，不含 UI 与业务逻辑），对外只暴露 `FFmpegProbe`、`FFmpegTranscoder` 两个门面与 `TranscodeOptions` / `TranscodeResult` / `FFmpegCancelToken` / `FFmpegError` 数据类型；内部 `FFmpegPipeline.swift` 统一处理解封装 → 解码 → 滤镜 → 编码 → 封装的完整管线。

**面试一句话**：「把 FFmpeg C 管线收敛到一个纯桥接库，对外只给探测与转码两个门面；SwiftUI 演示层通过 `import FFmpegKit` 调用，不直接碰 C 接口。」

**详情（面试官追问时这样展开）**：

- **探测怎么实现**：`FFmpegProbe.probe(_:)` 等价于 `ffprobe -show_format -show_streams`，用 `avformat_open_input` / `avformat_find_stream_info` 读出容器名、时长、码率与每路流信息（编码名、宽高、帧率、采样率、声道数），再整理成 `FFmpegMediaInfo` / `FFmpegStreamInfo` 值类型给上层。
- **转码管线怎么走**：`TranscodeOptions` 的字段与 CLI 参数一一对应（`startTime` 内部 `av_seek_frame` 到最近关键帧、`videoFilter` / `audioFilter`、`videoCodec` 为 `nil` 时走流拷贝、`faststart` 写 `movflags=+faststart`、`formatOptions` 透传给 `avformat_write_header` 以支持 HLS 分片）。管线内部按「读包 → 解码 → 送滤镜 → 取滤镜帧 → 编码 → 写包」推进，并在收尾时 drain 滤镜与编码器，避免尾部帧丢失。
- **取消怎么做才不卡死**：`FFmpegCancelToken` 设 `isCancelled = true`，内部同时注册 `AVIOInterruptCB` 中断阻塞 IO，并在读包/解码循环里检查标志，命中后抛 `.invalidInput("已取消")`；只靠循环标志无法打断卡在底层 IO 的调用，两者必须叠加。
- **进度和日志怎么回传**：`onProgress`（0...1）与 `onLog` 在调用 `run` 的线程同步触发；`FFmpegTranscoder.lastErrorLogs` 保留最近一次运行的日志行，失败后可直接读取，不用上层自己捕获 stderr。
- **错误分类**：`.avError(code, message)` 携带 FFmpeg 负错误码与 `av_strerror` 文本、`.invalidInput` 表示参数/状态无效或已取消、`.unsupportedStream` 表示缺流或精简构建不含对应编码器——上层能区分「输入问题 / 能力缺失 / 用户取消」。

---

## 3. 和 AVFoundation、底层框架的取舍

**场景**：iOS 上同样的转码/裁剪/抽封面，可以走 AVFoundation、FFmpeg 或 VideoToolbox/AudioToolbox，面试常问「为什么不用系统库」。

**做法**：把同任务配对实现并同机测耗时与文件大小，让选型有数据支撑；高层追求开发效率与系统深度集成，FFmpeg 追求滤镜与封装能力/跨端一致性，底层框架用于需要直接控制硬编参数或做格式转换的场景。

**面试一句话**：「不靠印象选型——同一任务在三层各写一份并对比耗时与产物：常规能力优先 AVFoundation，复杂滤镜/容器/HLS 用 FFmpeg，需要直接控制硬编或音频格式转换再下沉到 VideoToolbox / AudioToolbox。」

**详情（面试官追问时这样展开）**：

- **AVFoundation 侧怎么实现 6 个示例**：`AVURLAsset` + `AVAsset.load(.tracks)` 异步读属性做探测；`AVAssetExportSession` 按预设做转码压缩与 `timeRange` 裁剪；`AVAssetImageGenerator.image(at:)` + ImageIO 抽封面；`AVMutableComposition` 筛选轨道后搭配 `AVAssetExportPresetPassthrough` 提取音频或移除音轨。优势是代码短、系统深度优化；限制是滤镜链与封装格式受预设约束。
- **VideoToolbox 侧怎么做 H.264 硬编**：`VTIsHardwareDecodeSupported` / `VTCopySupportedPropertyDictionaryForEncoder` 先查能力；`VTCompressionSessionCreate` → 送 CMSampleBuffer 给 `EncodeFrame` → `CompleteFrames` 收尾并写出 Annex-B `.h264`。直接调用 C API 能控制码率、关键帧间隔与 profile，代价是要自己处理 CMSampleBuffer 时序与内存。
- **AudioToolbox 侧怎么做格式转换与 AAC 编码**：`AudioConverterNew` 指定输入输出 `AudioStreamBasicDescription`，`AudioConverterFillComplexBuffer` 驱动转换，配合 `AudioFile` 写 WAV 或 `kAudioFileAAC_ADTSType` 写 ADTS AAC。
- **模拟器与真机的差异怎么处理**：iOS 模拟器 SDK 缺 VideoToolbox 硬解 API，所以 `FFmpegCodecs.defaultVideoCodec` 在模拟器自动退回 `mpeg4`，真机与 macOS 用 `h264_videotoolbox`——上层示例不写死编码器。

---

## 4. 工程集成与合规边界

**场景**：FFmpeg 是自编译的二进制库，既要能在 Xcode 工程里跑，也要能被别的工程通过 SwiftPM 接入；同时 LGPL 与编解码专利是闭源分发前必须讲清的边界。

**做法**：维护 `FFmpegBuild/` 编译脚本生成精简 arm64 的 `FFmpeg.xcframework`；同一份 Swift 源码同时支持 Xcode framework target 与 SwiftPM 两种集成，用 `#if SWIFT_PACKAGE` 条件导入 C 模块名差异（`FFmpeg` vs `CFFmpeg`）。

**面试一句话**：「一份 Swift 桥接源码、两条集成路径，C 模块名用条件导入隔离；闭源分发前会先评估 LGPL 动态链接义务与 H.264/AAC 专利授权，不把'能编译'当成'能商用'。」

**详情（面试官追问时这样展开）**：

- **Xcode 与 SwiftPM 怎么共存**：Xcode target 链接 `Vendor/FFmpeg.xcframework`，C 模块名 `FFmpeg`，通过 `HEADER_SEARCH_PATHS` / `OTHER_LDFLAGS` 配切片与系统库；SwiftPM 包目录自带 `binaryTarget`（模块名 `CFFmpeg`）并在 `linkerSettings` 声明系统库，源码用 `#if SWIFT_PACKAGE` 切换导入。两份 xcframework 内容相同、由 git 自动去重，避免 Xcode 同时扫到两个同名 C 模块。
- **FFmpeg 构建怎么精简**：只启用需要的 demuxer / decoder / encoder / filter / muxer，库为 LGPL 2.1+ 构建，**未启用 x264 / x265 等 GPL 组件**；arm64 切片覆盖 Apple Silicon Mac、iOS 真机与 arm64 模拟器。
- **部署与验证**：Xcode 26.2，iOS 16+ / macOS 13+；产物落在 App `Documents/FFmpegOutputs/` 的 `FFmpeg/`、`System/`、`Toolbox/` 三个子目录，便于逐项比对。

---

## 5. 高频追问与答案

**Q：转码时为什么不能只设 `FFmpegCancelToken` 就万事大吉？**
A：取消信号要同时作用于两处——循环里的状态检查负责「还没进阻塞调用时发现」，registered `AVIOInterruptCB` 负责「已经卡在读 IO 时打断」。只做前者，任务可能卡在底层 IO 上退不出来。

**Q：AVFoundation 和 FFmpeg 你怎么选？**
A：常规探测、预设转码、裁剪、抽帧优先 AVFoundation（代码少、系统优化好）；需要复杂滤镜链、自定义容器参数或 HLS 分片这类超出预设的能力时用 FFmpeg；需要精细控制硬编参数或底层音频格式转换时下沉到 VideoToolbox / AudioToolbox。工程里三者并排跑同一任务，用耗时和产物大小支撑结论。

**Q：为什么 SwiftPM 和 Xcode 要用不同的 C 模块名？**
A：两条集成路径各自需要一个同名的 binary target，若模块名一致，Xcode 工程同时扫描时会冲突。用 `#if SWIFT_PACKAGE` 条件导入 `CFFmpeg` / `FFmpeg`，同一份 Swift 源码即可兼容两边。

---

## 相关

- 本人开源项目：[FFmpegKit / BearDemo](https://github.com/bearoops/FFmpegKit)
- 简历条目速查：[简历条目-详细内容速查.md](../简历条目-详细内容速查.md)
