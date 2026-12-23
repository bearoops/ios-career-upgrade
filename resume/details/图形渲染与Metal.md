# 图形渲染与 Metal（脱敏版）

> 说明：本文件整理自本人独立开源项目 [OpenGLKit](https://github.com/bearoops/OpenGLKit)，只含公开技术要点与系统 API，不涉及任何公司代码或隐私。
> 配合 [简历条目-详细内容速查.md](../简历条目-详细内容速查.md) 使用。

---

## 1. 项目定位：同一效果、双后端对照

**场景**：OpenGL ES 与 Metal 的差异光看文档容易停留在名词层面，想通过「同一份几何数据与矩阵、两套完整实现、可实时切换」把渲染管线和 API 差异真正跑通、讲清。

**做法**：做一个 SwiftUI 示例集 App，包含 **9 个经典 OpenGL ES 3.0 示例**，每个都配一一对应的 Metal 实现；详情页用分段控件一键切换后端、画布即时重绘，下方逐项列出两套 API 的代码对照；首页另有 10 个维度的整体对比页。配套四份文档：OpenGL 常识速查、Metal 常识速查、MSL 解说与双后端工程实现说明。

**面试一句话**：「9 个渲染示例、两套完整后端，共用几何与矩阵层，App 内一键切换并逐项对照 API——把'OpenGL ES 和 Metal 差在哪'变成可运行、可验证的对比，而不是背概念。」

---

## 2. 双后端架构：协议与画布

**场景**：两套后端的生命周期、帧驱动、资源释放方式完全不同，需要一个干净的分层让示例实现专注在渲染本身。

**做法**：SwiftUI 目录/详情页按所选后端分别桥接 `GLRendererViewRepresentable` / `MetalRendererViewRepresentable`；两侧各自定义渲染器协议 `GLExampleRenderer` / `MetalExampleRenderer`（`setup` → `resize` → 每帧绘制 → `teardown`），9 个示例各自实现一份；几何体与矩阵数学抽到 `GLGeometry` / `GLMath` 共用层。

**面试一句话**：「用协议把渲染器生命周期统一成 setup / resize / draw / teardown，画布层各自封装 EAGL 与 MetalKit，几何与矩阵共用一份——差异被隔离在后端层，示例层可以一一对照。」

**详情（面试官追问时这样展开）**：

- **两套渲染器协议的关键差别**：OpenGL 侧每帧 `draw(time:aspect:targetFramebuffer:)` 直接发出 GL 调用，`glUniform*` / `glDraw*` **即时生效**；Metal 侧 `encode(in:renderPassDescriptor:drawable:...)` 只是把命令**录制**进 command buffer，GPU 在 `commit()` 后才读取 buffer 内容。这个差别直接决定了 uniform 内存能不能复用（见下文踩坑）。
- **画布与帧驱动对照**：OpenGL 用 `UIView` + `CAEAGLLayer` + `EAGLContext(api: .openGLES3)`，自建 framebuffer（颜色 renderbuffer 由 `renderbufferStorage(_:from:)` 从图层分配、深度 `GL_DEPTH_COMPONENT24`），`CADisplayLink` 驱动，结尾 `presentRenderbuffer`；Metal 用 `MTKView` + `MTLDevice` + `MTLCommandQueue`，直接取 `currentRenderPassDescriptor` 的 drawable 与 `depth32Float` 附件，`MTKViewDelegate.draw(in:)` 驱动，结尾 `present(drawable)` + `commit()`。
- **物理像素与前后台**：OpenGL 侧设 `contentScaleFactor = screen.scale`、`glViewport` 用 backing 尺寸；Metal 侧 `drawableSize` 已含 scale。两侧都监听 `willResignActive` / `didBecomeActive`，用 `isPaused` 停/启帧驱动，避免后台空转。
- **为什么资源释放写在 `cleanup()` 而不是 `deinit`**：`glDelete*` 必须在对应 `EAGLContext` 为 current 时调用，而 `deinit` 不保证时机与上下文状态；因此 `dismantleUIView` → `cleanup()` 里显式 `teardown()` 与释放，Metal 侧虽然由 ARC 管理对象，也走同一入口保持一致。

---

## 3. 共用层与九个示例覆盖的管线

**场景**：要让两套后端「严格对照」，前提是几何数据与矩阵计算不能各写一份导致比较失真。

**做法**：`GLMath` 用 `simd_float4x4`（列主序，与 GLSL / MSL 内存布局一致）实现透视投影、lookAt、平移/缩放/Rodrigues 旋转与法线矩阵 `simd_transpose(simd_inverse(self))`；`GLGeometry` 程序化生成彩色立方体、纯位置立方体、XY 四边形与 UV 球，返回 `[Float]` 交错顶点数组 + `[UInt16]` 索引，顶点布局同时供 `glVertexAttribPointer` 与 MSL 按 stride 手动取字段复用。

**面试一句话**：「用 `simd` 列主序矩阵和交错顶点布局做共用层，保证 OpenGL ES 与 Metal 跑的是同一份几何与变换，对照结果才有意义。」

**九个示例覆盖的链路**：

| 分类 | 示例 | 核心知识点 |
|---|---|---|
| 基础管线 | Hello Triangle | 着色器编译链接、VBO/VAO、`glDrawArrays` / `drawPrimitives` |
| 基础管线 | 顶点颜色与插值 | 交错 VBO、EBO 索引、`varying` / `[[stage_in]]` |
| 基础管线 | 纹理贴图 | 纹理上传、mipmap、UV 翻转、采样器 |
| 几何与光照 | 3D 立方体：MVP 与深度测试 | 透视投影、深度测试、背面剔除、EBO |
| 几何与光照 | Phong 光照 | 世界空间法线、法线矩阵、Blinn-Phong |
| 混合与后处理 | 混合与半透明 | Alpha 混合、关闭深度写入、由远到近排序 |
| 混合与后处理 | 离屏渲染与后处理 | FBO / 多 pass、渲染到纹理、灰度与暗角 |
| 批量与粒子 | 实例化绘制 | divisor / `[[instance_id]]`，一次 Draw Call 绘制 256 个立方体 |
| 批量与粒子 | 点精灵粒子 | `gl_PointSize` / `[[point_size]]`、加色混合 |

---

## 4. 高频追问与答案

**Q：OpenGL ES 与 Metal 在 NDC 深度范围上有什么坑？**
A：OpenGL 的 NDC 深度是 `[-1, 1]`，Metal 是 `[0, 1]`。本项目两侧共用 GLSL 习惯的投影矩阵（near=0.1、far=100），几何体都在相机前方且投影后 z 落在 `[0, 1]` 内，所以两边都能正常深度测试；但正式 Metal 工程应按 `[0, 1]` 约定写投影矩阵，不能默认照搬 OpenGL 的矩阵。

**Q：同一个 command buffer 里复用一块 uniform 内存为什么出错？**
A：Metal 的 `encode` 只是录制命令，GPU 在 `commit()` 时才读取 buffer。若多次 draw 共用同一偏移，前几次会全部读到最后一次写入的值。做法是按 256 字节对齐为每次 draw 分配独立 offset。

**Q：Metal 调试中遇到 pipeline 与 framebuffer 深度附件不匹配怎么定位？**
A：开启 Metal API Validation（`MTL_DEBUG_LAYER`）后报错会直接指出 pipeline 的 pixelFormat（`.invalid`）与 framebuffer 的 `.depth32Float` 不一致。原因是主 framebuffer 始终带深度附件而 `makePipeline` 默认不声明深度格式。修复是让所有提交到主 framebuffer 的 pipeline 统一声明 `.depth32Float`，是否真的测深度交给 encoder 的 `depthStencilState` 决定——「有没有附件」和「开不开深度测试」是两件事。

**Q：半透明叠加为什么会画错？**
A：Alpha 混合要 `glDepthMask(GL_FALSE)` 关闭深度写入，并按由远到近排序再绘制，画完恢复状态；否则后面的物体因深度被提前写入而被剔掉。离屏后处理纹理的 `depth32Float` 存储模式要用 `.private`，`.shared` 在 iOS 设备会断言失败。

**Q：mipmap 纹理全黑、全屏四边形读越界，分别是什么问题？**
A：`MIN_FILTER` 设为 mipmap 过滤却没调 `glGenerateMipmap`，纹理不完整就全黑；行字节非 4 对齐要设 `GL_UNPACK_ALIGNMENT = 1`。全屏四边形是 4 顶点 + 6 索引，必须用 `drawIndexedPrimitives`，按 6 顶点直读会越界。

---

## 相关

- 本人开源项目：[OpenGLKit](https://github.com/bearoops/OpenGLKit)
- 简历条目速查：[简历条目-详细内容速查.md](../简历条目-详细内容速查.md)
