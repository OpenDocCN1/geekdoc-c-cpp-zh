

| Date | Notes |
|---|---|
| | TN2080 "了解和检测 OpenGL 功能" |
| | TN2093 "OpenGL 性能优化：基础知识" |
| | 本文档包含来自以下技术问答的信息： |
| | 技术问答 OGL01 "aglChoosePixelFormat，内幕详解" |
| | 技术问答 OGL02 "AGLDrawable 的正确设置" |
| | 技术问答 QA1158 "glFlush() 与 glFinish()" |
| | 技术问答 QA1167 "在 OpenGL 应用程序中使用 Interface Builder 的 NSOpenGLView 或自定义 View 对象" |
| | 技术问答 QA1188 "GetProcAddress 和 OpenGL 入口点" |
| | 技术问答 QA1209 "更新 OpenGL 上下文" |
| | 技术问答 QA1248 "上下文共享技巧" |
| | 技术问答 QA1268 "全场景抗锯齿细节增强" |
| | 技术问答 QA1269 "Mac OS X OpenGL 接口" |
| | 技术问答 QA1325 "从 NSView 创建 OpenGL 纹理" |

## REVISION HISTORY

文档修订历史

## Glossary

本术语表包含专门用于 Apple OpenGL 实现的术语，以及图形编程中常见的少数术语。有关其他 OpenGL 术语的定义，请参阅 Khronos OpenGL 工作组编写的《OpenGL 编程指南》。

- **aliased** 指边缘出现锯齿状的图形；可以通过执行抗锯齿操作来修复。

- **anti-aliasing** 在图形中，一种用于平滑和软化绘制文本、线条艺术和图像等图形对象时有时会出现的锯齿（或锯齿状）边缘的技术。

- **ARB** Khronos OpenGL 工作组，负责监督 OpenGL 规范及其扩展的组织。

- **attach** 在两个现有对象之间建立连接。参见 绑定。

- **bind** 创建一个新对象，然后在该对象和渲染上下文之间建立连接。参见 附加。

- **bitmap** 矩形位阵列。

- **bitplane** 矩形像素阵列。

- **buffer** 专门用于存储特定类型数据的内存块，例如深度值、绿色颜色值、模板索引值和颜色索引值。

- **CGL (Core OpenGL 框架)** Apple 框架，用于在需要低级别 OpenGL 访问权限的 Mac OS X 应用程序中使用 OpenGL 图形。

- **clipping** 识别绘制区域的操作。不在裁剪区域内的内容不会被绘制。

- **clip coordinates** 用于视图体裁剪的坐标系统。裁剪坐标在应用投影矩阵之后、透视除法之前应用。

- **color lookup table** 用于将颜色索引映射到实际颜色值的值表。

- **completeness** 指示帧缓冲区对象是否满足所有绘制要求的状态。

- **context** 一组 OpenGL 状态变量，影响附加到该上下文的可绘制对象的绘制方式。也称为渲染上下文。

- **culling** 消除观察者无法看到的场景部分。

- **current context** OpenGL 将应用程序发出的命令路由到的渲染上下文。

- **current matrix** OpenGL 用于将一个坐标系统中的坐标转换到另一个坐标系统的矩阵，例如模型视图矩阵、透视矩阵和纹理矩阵。GL 着色语言允许用户定义矩阵。

- **depth** 在 OpenGL 中，指 z 坐标，指定像素距离观察者的远近。

- **depth buffer** 用于为每个像素存储深度值的内存块。深度缓冲区用于确定像素是否可见。隐藏的像素通常会被移除。

- **display list** 具有一个关联名称、上传到 GPU、预处理并在稍后执行的 OpenGL 命令列表。显示列表通常用于计算密集型命令。

- **double buffering** 使用前缓冲区和后缓冲区来实现平滑动画的做法。后缓冲区不显示，而是与前缓冲区交换。

- **drawable object** 在 Mac OS X 中，在 OpenGL 之外分配并可用作 OpenGL 帧缓冲区的对象。可绘制对象可以是以下任一项：窗口、视图、像素缓冲区、屏幕外内存或全屏图形设备。另请参阅 帧缓冲区对象

- **extension** OpenGL 的一项功能，不属于 OpenGL 核心 API，因此不能保证每个 OpenGL 实现都支持它。扩展使用的命名约定指示扩展被广泛接受的程度。仅由特定公司支持的扩展名称包含公司名称的缩写。如果多家公司采用该扩展，扩展名称会更改为包含 EXT 而不是公司缩写。如果 Khronos OpenGL 工作组批准了扩展，扩展名称会更改为包含 ARB 而不是 EXT 或公司缩写。

- **eye coordinates** 以观察者为原点的坐标系统。眼睛坐标由模型视图矩阵生成并传递给投影矩阵。

- **fence** GL_APPLE_fence 扩展使用的令牌，用于确定给定命令是否已完成。

- **filtering** 通过组合像素或纹素来修改图像的过程。

- **fog** 根据与观察者的距离将颜色淡化为背景颜色而实现的效果。雾为观察者提供深度线索。

- **fragment** 单个像素的颜色和深度值；也可以包括纹理坐标值。片段是光栅化基本图元的结果。

- **framebuffer** 与窗口或渲染上下文关联的缓冲区集合。

- **framebuffer attachable image** 帧缓冲区对象的渲染目标。

- **framebuffer object** 一种 OpenGL 扩展，允许渲染到常规 OpenGL 缓冲区或窗口系统提供的目标以外的目标。帧缓冲区对象 (FBO) 包含 OpenGL 帧缓冲区及其图像集的状态信息。帧缓冲区对象类似于可绘制对象，不同之处在于可绘制对象是特定于窗口系统的对象，而帧缓冲区对象是与窗口无关的对象。绑定到帧缓冲区对象的上下文可以绑定到窗口系统提供的可绘制对象，以显示与帧缓冲区对象关联的内容。

- **frustum** 观察者看到的空间区域，并由透视除法变形。

- **FSAA (full scene anti-aliasing)** 一种在像素处采取多个样本并将其与覆盖值相结合以得出最终片段的技术。

- **gamma correction** 更改颜色强度值以纠正眼睛或显示器非线性响应的函数。

- **GLU** 图形库实用程序。

- **GL** 图形库。

- **GLUT** 图形库实用程序工具包，与窗口系统无关。在 Mac OS X 中，GLUT 是在 Cocoa 之上实现的。

- **GLX** 一种 OpenGL 扩展，支持在 X Window 系统提供的窗口中使用 OpenGL。

- **image** 矩形像素阵列。

- **immediate mode** OpenGL 在应用程序发出命令时立即执行命令的做法。为了防止命令立即发出，应用程序可以使用显示列表。

- **interleaved data** 将不同类型的数据（例如顶点数据和纹理坐标）组合在一起的数组。交错可以加快数据检索速度。

- **mipmaps** 一组以各种分辨率提供的纹理映射，其目的是最大限度地减少当纹理应用于其屏幕分辨率与源纹理映射不匹配的几何基本图元时可能出现的伪影。Mipmapping 源自拉丁语短语 *multum in parvo*，意为“小地方容纳多事”。

- **modelview matrix** OpenGL 用于将点、线、多边形和位置从对象坐标转换为眼睛坐标的 4 x 4 矩阵。

- **mutex** 多线程应用程序中的互斥对象。

- **NURBS (nonuniform rational basis spline)** 用于指定参数曲线和曲面的方法。

- **packing** 将缓冲区中的像素颜色分量转换为应用程序所需的格式。

- **pbuffer** 另请参阅 像素缓冲区。

- **pixel** 图像元素；图形硬件可以在屏幕上显示的最小元素。像素由帧缓冲区中所有位平面在位置 x, y 处的所有位组成。

- **pixel buffer** 一种可绘制对象，允许使用屏幕外缓冲区作为 OpenGL 纹理的源。像素缓冲区允许硬件加速渲染到纹理。

- **pixel depth** 像素图像中每个像素的位数。

- **pixel format** 用于在内存中存储像素数据的格式。该格式描述像素分量（即红色、蓝色、绿色、alpha）、分量的数量和顺序以及其他相关信息，例如像素是否包含模板和深度值。

- **primitives** OpenGL 中最简单的元素——点、线、多边形、位图和图像。

- **projection matrix** OpenGL 用于将点、线、多边形和位置从眼睛坐标转换为裁剪坐标的矩阵。

- **rasterization** 将顶点和像素数据转换为片段的过程，每个片段对应帧缓冲区中的一个像素。

- **renderbuffer** 用于 2D 像素图像的渲染目标，用于通用屏幕外渲染，如 OpenGL 规范中针对 GL_EXT_framebuffer_object 扩展所定义。

- **renderer** OpenGL 用于从视图和模型创建图像的硬件和软件组合。渲染器的硬件部分与特定显示设备相关联并支持特定功能，例如支持某些颜色深度或模糊模式的能力。仅使用软件的渲染器称为软件渲染器，通常用作回退方案。

- **rendering context** 状态信息的容器。

- **rendering pipeline** OpenGL 用于将像素和顶点数据转换为帧缓冲区中图像的操作顺序。

- **render-to-texture** 将内容直接绘制到纹理目标的操作。

- **RGBA** 红色、绿色、蓝色和 alpha 颜色分量。

- **shader** 计算表面属性的程序。

- **shading language** 一种高级语言，可通过 C 访问，用于生成高级成像效果。

- **stencil buffer** 专门用于模板测试的内存。模板测试通常用于识别遮罩区域、识别需要封顶的实体几何体以及重叠半透明多边形。

- **surface** OpenGL 实际绘制和读取的单个缓冲区的内部表示。对于窗口化可绘制对象，此表面是 Mac OS X 窗口服务器用于在桌面上合成 OpenGL 内容的内容。

- **tearing** 当当前帧的一部分在当前帧在屏幕上完全渲染之前覆盖帧缓冲区中的前一帧数据时引起的视觉异常。

- **tessellation** 将表面减少为多边形网格，或将曲线减少为线条序列的操作。

- **texel** 用于指定应用于片段的颜色的纹理元素。

