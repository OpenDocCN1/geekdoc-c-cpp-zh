# Mac OS X 的 OpenGL 编程指南






OpenGL 是一个开放的、跨平台的图形标准，拥有广泛的行业支持。OpenGL 通过提供成熟且文档完善的图形处理管线来大大简化编写实时 2D 或 3D 图形应用程序的任务，该管线支持对当前和未来硬件加速器的抽象。

![](img/ba609b5db0c9a3d72a83f052078e6400_12_0.png)

## 一览

OpenGL 是 Macintosh 平台图形开发的绝佳选择，因为它提供了以下优势：

- 可靠的实现。OpenGL 客户端-服务器模型抽象了硬件细节，并保证在任何符合规范的硬件和软件配置上都能呈现一致的效果。每个 OpenGL 实现都遵循 OpenGL 规范，并必须通过一套符合性测试。
- 性能。应用程序可以利用图形硬件的强大性能来提高渲染速度和质量。
- 行业接受度。OpenGL 规范由 Khronos Group 控制，Khronos Group 是一个行业联盟，其成员包括计算机图形行业的许多主要公司，包括 Apple。除了 Mac OS X 上的 OpenGL 之外，还有适用于 Windows、Linux、Irix、Solaris 和许多游戏机的 OpenGL 实现。





## OpenGL 是基于 C 的、平台中立的 API

因为 OpenGL 是基于 C 的 API，所以它极具可移植性且广受支持。作为 C API，它可与基于 Objective-C 的 Cocoa 应用程序无缝集成。OpenGL 提供了应用程序用于生成 2D 或 3D 图像的函数。您的应用程序会将渲染后的图像呈现到屏幕上，或将其复制回自身内存。

OpenGL 规范不提供自己的窗口层。它依赖于 Mac OS X 定义的函数，将 OpenGL 绘图与窗口系统集成。您的应用程序会创建一个 Mac OS X OpenGL 渲染上下文，并将渲染目标附加到该上下文（称为可绘制对象）。渲染上下文管理 OpenGL 状态更改以及通过 OpenGL API 调用创建的对象。可绘制对象是 OpenGL 绘图命令的最终目标，通常与 Cocoa 窗口或视图相关联。

> 相关章节：“Mac 平台上的 OpenGL”（第 19 页）

## 不同的渲染目标需要不同的设置命令

取决于您的应用程序是打算将 OpenGL 内容绘制到窗口、绘制到整个屏幕，还是执行离屏图像处理，创建渲染上下文并将其与可绘制对象关联所需的步骤各不相同。

> 相关章节：“绘制到窗口或视图”（第 35 页）、“绘制到全屏”（第 43 页）和“离屏绘制”（第 45 页）

## Mac 上的 OpenGL 存在于异构环境中

Mac 支持不同类型的图形处理器，每种都具有不同的渲染功能，支持从 1.x 到 OpenGL 3.2 的 OpenGL 版本。创建渲染上下文时，您的应用程序可以接受广泛的渲染器，也可以将自身限制为具有特定功能的设备。获得上下文后，您可以配置该上下文执行 OpenGL 命令的方式。

Mac 上的 OpenGL 不仅是异构环境，也是动态环境。用户可以添加或移除显示器，或者将运行在电池供电下的笔记本电脑插到电源上。当 Mac 上的图形环境发生变化时，与上下文关联的渲染器可能会发生变化。您的应用程序必须处理这些变化，并调整其使用 OpenGL 的方式。

> 相关章节：“选择渲染器和缓冲区属性”（第 55 页）、“使用渲染上下文”（第 63 页）和“确定渲染器支持的 OpenGL 功能”（第 73 页）

## OpenGL 帮助应用程序发挥图形处理器的性能

图形处理器是针对图形操作优化的大规模并行设备。访问该计算能力会增加额外开销，因为数据必须通过较慢的内部总线从应用程序移动到 GPU。应用程序和 OpenGL 通常不允许同时访问相同的数据。要在应用程序中获得出色性能，您必须仔细设计应用程序，将数据和命令馈送到 OpenGL，以便图形硬件与应用程序并行运行。调制不当的应用程序可能会在 CPU 或 GPU 上停滞，等待另一方完成处理。

当您准备好优化应用程序性能时，Apple 提供了通用和 OpenGL 特定的性能分析工具，可轻松了解应用程序在哪些地方花费了时间。

> 相关章节：“Mac 平台上的 OpenGL”（第 19 页）、“OpenGL 应用程序设计策略”（第 79 页）、“使用顶点数据的最佳实践”（第 93 页）、“使用纹理数据的最佳实践”（第 105 页）、“使用着色器自定义 OpenGL 管道”（第 123 页）和“调制您的 OpenGL 应用程序”（第 141 页）

## OpenGL 应用程序中的并发需要额外努力

许多 Mac 出厂时配备多个处理器或多个内核，未来硬件预计会增加更多处理器和内核。设计应用程序以利用多处理至关重要。OpenGL 对多线程应用程序施加了额外限制。如果您打算向 OpenGL 应用程序添加并发，则必须确保应用程序不会同时从两个不同的线程访问同一上下文。

> 相关章节：“并发与 OpenGL”（第 133 页）

## 性能调优可让您的应用程序提供卓越的用户体验

一旦您提高了 OpenGL 应用程序的性能并利用了并发，就可以将部分释放的处理能力用于自身。更高分辨率的纹理、详细的模型以及更复杂的光照和着色算法可以提高图像质量。现代图形硬件上的全场景抗锯齿可以消除低分辨率图像中常见的许多“锯齿”。

> 相关章节：“使用着色器自定义 OpenGL 管道”（第 123 页）和“场景抗锯齿技术”（第 129 页）

## 如何使用本文档

如果您从未在 Mac 上进行过 OpenGL 编程，则应从头到尾阅读本书，从“Mac 平台上的 OpenGL”（第 19 页）开始。关键的 Mac 术语在该章节以及“术语表”（第 163 页）中定义。

如果您已经在 Mac 上运行 OpenGL 应用程序，但尚未针对 Mac OS X v10.7 进行更新，请阅读“选择渲染器和缓冲区属性”（第 55 页），了解如何为应用程序选择 OpenGL 配置文件。

## 简介

### 关于 Mac OS X 上的 OpenGL

一旦应用程序中有了 OpenGL 内容，请阅读“OpenGL 应用程序设计策略”（第 79 页），了解实现高性能 OpenGL 应用程序的基本模式，并阅读后续章节，了解如何将这些模式应用于特定的 OpenGL 问题。

**重要：**虽然本指南介绍了如何创建支持 OpenGL 3.2 的渲染上下文，但本书其余部分中的大多数代码示例和讨论都描述了早期的旧版 OpenGL。有关将应用程序迁移到 OpenGL 3.2 的更多信息，请参阅“将应用程序更新为支持 OpenGL 3.2 核心规范”（第 153 页）。

## 先决条件

本指南假设您有一些 OpenGL 编程经验，但希望了解如何将这些知识应用于创建 Mac OS X 软件。尽管本指南提供了优化 OpenGL 代码的建议，但它不提供有关如何使用 OpenGL API 的入门级信息。如果您不熟悉 OpenGL，应阅读“Mac 平台上的 OpenGL”（第 19 页）以了解 Mac 平台上 OpenGL 的概览，然后阅读以下 OpenGL 编程指南和参考文档：

- OpenGL 编程指南，由 Dave Shreiner 和 Khronos OpenGL 工作组编写；又称“红宝书”。
- OpenGL 着色语言，由 Randi J. Rost 编写，是希望编写计算表面属性（也称为着色器）程序的人的绝佳指南。
- OpenGL 参考页面。

阅读本文档之前，您应熟悉 Cocoa 窗口和视图，如“窗口编程指南”和“视图编程指南”中所述。

## 另请参阅

在为 Mac OS X 开发 OpenGL 程序时，请随时准备好这些参考文档：

- NSOpenGLView 类参考、NSOpenGLContext 类参考、NSOpenGLPixelBuffer 类参考和 NSOpenGLPixelFormat 类参考完整描述了将 OpenGL 内容集成到 Cocoa 应用程序中所需的类和方法。
- CGL 参考描述了可用于创建全屏 OpenGL 应用程序的低级函数。
- OpenGL 扩展指南提供了有关 Mac OS X 支持的 OpenGL 扩展的信息。

OpenGL 基金会网站 http://www.opengl.org 提供了有关 OpenGL 命令、Khronos OpenGL 工作组、徽标要求、OpenGL 新闻以及许多其他主题的信息。这是一个您希望定期访问的网站。在其提供的众多资源中，以下是 OpenGL 开发者的重要参考文档：

- OpenGL 规范提供了有关 OpenGL 实现预期如何处理每个 OpenGL 命令的详细信息。





## 简介

### 关于 Mac OS X 的 OpenGL

- OpenGL 参考文档描述了主 OpenGL 库。
- OpenGL GLU 参考文档描述了 OpenGL 实用程序库，其中包含在 OpenGL API 之上实现的便捷函数。
- OpenGL GLUT 参考文档描述了 OpenGL 实用程序工具包，一个跨平台窗口 API。
- OpenGL API 代码和教程清单为基本任务（例如建模和纹理映射）以及高级技术（例如高动态范围渲染 (HDRR)）提供代码示例。

## Mac 平台上的 OpenGL

可以通过查看随 Mac OS X 安装的许多应用程序的用户界面，看出 Apple 在其平台上实现了 OpenGL。iChat 中内置的反射（图 1-1）提供了一个更显著的示例。窗口的响应性、在 iPhoto 中应用效果的即时结果以及 Mac OS X 中的许多其他操作都归功于 OpenGL 的使用。OpenGL 可供所有 Macintosh 应用程序使用。

Mac OS X 的 OpenGL 实现为一组框架，这些框架包含 OpenGL 运行时引擎及其绘图软件。这些框架使用与平台无关的虚拟资源，尽可能使您的编程摆脱底层图形硬件。Mac OS X 提供了一组应用程序编程接口 (API)，Cocoa 应用程序可以使用这些接口来支持 OpenGL 绘图。

图 1-1 OpenGL 为 iChat 提供反射

![](img/ba609b5db0c9a3d72a83f052078e6400_18_0.png)

本章概述了 OpenGL 以及您的应用程序在 Mac OS X 上用于访问它的接口。

## OpenGL 概念

要了解 OpenGL 如何融入 Mac OS X 和您的应用程序，您首先应了解 OpenGL 的设计方式。

## OpenGL 实现客户端-服务器模型

OpenGL 使用客户端-服务器模型，如图 1-2 所示。当您的应用程序调用 OpenGL 函数时，它会与 OpenGL 客户端通信。客户端将绘图命令传递给 OpenGL 服务器。客户端、服务器及其之间的通信路径的性质特定于每个 OpenGL 实现。例如，服务器和客户端可能位于不同的计算机上，或者它们可能是同一计算机上的不同进程。

图 1-2 OpenGL 客户端-服务器模型

![](img/ba609b5db0c9a3d72a83f052078e6400_19_0.png)

客户端-服务器模型允许将图形工作负载在客户端和服务器之间划分。例如，所有 Macintosh 计算机都配备了专用图形硬件，该硬件经过优化可并行执行图形计算。图 1-3 显示了 CPU 和 GPU 的常见布局。使用此硬件配置，OpenGL 客户端在 CPU 上执行，服务器在 GPU 上执行。

图 1-3 图形平台模型

![](img/ba609b5db0c9a3d72a83f052078e6400_19_1.png)

## OpenGL 命令可以异步执行

OpenGL 客户端-服务器模型的一个好处是，客户端可以在命令执行完毕前将控制权返回给应用程序。OpenGL 客户端还可以缓冲或延迟 OpenGL 命令的执行。如果 OpenGL 要求所有命令在将控制权返回给应用程序之前完成，那么 CPU 或 GPU 将空闲等待另一方提供数据，从而导致性能降低。

某些 OpenGL 命令隐式或显式地要求客户端等待，直到先前提交的某些或所有命令完成。OpenGL 应用程序应设计为降低客户端-服务器同步的频率。有关如何设计 OpenGL 应用程序的更多信息，请参见“OpenGL 应用程序设计策略”（第 79 页）。

## OpenGL 命令按顺序执行

OpenGL 保证命令按 OpenGL 接收它们的顺序执行。

## OpenGL 在调用时复制客户端数据

当应用程序调用 OpenGL 函数时，OpenGL 客户端在将控制权返回给应用程序之前会复制参数中提供的任何数据。例如，如果参数指向存储在应用程序内存中的顶点数据数组，OpenGL 必须在返回前复制该数据。因此，应用程序可以自由更改其拥有的内存，无论其对 OpenGL 进行何种调用。

客户端复制的数据在传输到服务器之前通常会重新格式化。将参数复制、修改并传输到服务器会增加调用 OpenGL 的开销。应用程序应设计为尽量减少复制开销。

## OpenGL 依赖于特定于平台的库来实现关键功能

OpenGL 提供了一组丰富的跨平台绘图命令，但不定义与操作系统图形子系统交互的函数。相反，OpenGL 期望每个实现定义一个接口来创建渲染上下文并将其与图形子系统关联。渲染上下文保存 OpenGL 状态机中存储的所有数据。允许多个上下文可以让应用程序更改一个计算机中的状态而不影响其他上下文。

将 OpenGL 与图形子系统关联通常意味着允许将 OpenGL 内容渲染到特定窗口。当内容与窗口关联时，实现会创建所需的所有资源，以允许 OpenGL 渲染和显示图像。

## Mac OS X 中的 OpenGL

Mac OS X 中的 OpenGL 使用通用 OpenGL 框架和插件驱动程序实现 OpenGL 客户端-服务器模型。框架和驱动程序结合起来实现 OpenGL 的客户端部分，如图 1-4 所示。专用图形硬件提供服务器。尽管这是常见场景，但 Apple 还提供完全在 CPU 上实现的软件渲染器。

图 1-4 Mac OS X OpenGL 驱动程序模型

![](img/ba609b5db0c9a3d72a83f052078e6400_21_0.png)

Mac OS X 支持可以包含多个不同显示器的显示空间，每个显示器由具有不同功能的不同图形卡驱动。此外，多个 OpenGL 渲染器可以驱动每个图形卡。为了适应这种多功能性，Mac OS X 的 OpenGL 被分段为定义明确的层：窗口系统层、框架层和驱动程序层，如图 1-5 所示。这种分段允许窗口系统层和框架层都具有插件接口。插件接口在软件和硬件配置方面提供灵活性，而不会违反 OpenGL 标准。

图 1-5 Mac OS X 的 OpenGL 层

![](img/ba609b5db0c9a3d72a83f052078e6400_21_1.png)

**窗口系统层**是 Mac OS X 特定的层，您的应用程序使用它来创建 OpenGL 渲染上下文并将其与 Mac OS X 窗口系统关联。`NSOpenGL` 类和 Core OpenGL (CGL) API 还提供了一些额外控件，用于控制 OpenGL 在该上下文中的运行方式。有关更多信息，请参见“Mac OS X 特定的 OpenGL API”（第 23 页）。最后，此层还包括 OpenGL 库——GL、GLU 和 GLUT。（有关详细信息，请参见“Apple 实现的 OpenGL 库”（第 24 页）。）

通用 **OpenGL 框架层**是图形硬件的软件接口。此层包含 Apple 对 OpenGL 规范的实现。

**驱动程序层**包含可选的 GLD 插件接口和一个或多个 GLD 插件驱动程序，这些驱动程序可能具有不同的软件和硬件支持功能。GLD 插件接口支持第三方插件驱动程序，允许第三方硬件供应商提供针对其图形硬件进行优化的驱动程序。

## 在您的应用程序中访问 OpenGL

您的应用程序调用的编程接口分为两类——特定于 Macintosh 平台的接口和由 OpenGL 工作组定义的接口。Apple 特定的编程接口是 Cocoa 应用程序用于与 Mac OS X 窗口系统通信的接口。这些 API 不创建 OpenGL 内容，它们管理内容，将其定向到绘图目标，并控制渲染操作的各个方面。您的应用程序调用 OpenGL API 来创建内容。OpenGL 例程接受顶点、像素和纹理数据并组装数据以创建图像。最终图像驻留在帧缓冲区中，并通过窗口系统特定的 API 向用户呈现。

![](img/ba609b5db0c9a3d72a83f052078e6400_22_0.png)

## Mac OS X 特定的 OpenGL API

Mac OS X 提供了两个易于使用且特定于 Macintosh 平台的 API：`NSOpenGL` 类和 CGL API。在本文档中，这些 API 被称为 Apple 特定的 OpenGL API。

Cocoa 提供了许多专门用于 OpenGL 的类：



- NSOpenGLContext 类实现标准 OpenGL 渲染上下文。

- NSOpenGLPixelFormat 类由应用程序用于指定创建 OpenGL 上下文所用的参数。

- NSOpenGLView 类是 NSView 的子类，它使用 NSOpenGLContext 和 NSOpenGLPixelFormat 在视图中显示 OpenGL 内容。子类化 NSOpenGLView 的应用程序不需要直接子类化 NSOpenGLPixelFormat 或 NSOpenGLContext。需要定制或灵活性的应用程序，可以子类化 NSView 并手动创建 NSOpenGLPixelFormat 和 NSOpenGLContext 对象。

- NSOpenGLLayer 类允许您的应用程序将 OpenGL 绘图与 Core Animation 集成。

- NSOpenGLPixelBuffer 类提供硬件加速的离屏绘图。

Core OpenGL API (CGL) 位于 OpenGL 框架中，用于实现 NSOpenGL 类。CGL 提供对系统功能的最直接访问，并为全屏绘图提供最高级别的图形性能和控制。CGL 参考文档对此 API 提供了完整描述。

## Apple 实现的 OpenGL 库

Mac OS X 还提供了每种 OpenGL 实现都包含的完整图形库套件：GL、GLU、GLUT 和 GLX。其中两个——GL 和 GLU——提供低级绘图支持。另外两个——GLUT 和 GLX——支持向屏幕绘图。

您的应用程序通常直接与核心 OpenGL 库 (GL)、OpenGL 实用程序库 (GLU) 和 OpenGL 实用程序工具包 (GLUT) 交互。GL 库提供低级模块化 API，允许您定义图形对象。它支持 OpenGL 规范定义的核心函数。它支持两种基本类型的图形原语：由顶点集定义的对象（如线段和简单多边形）以及基于像素的图像对象（如填充矩形和位图）。GL API 不处理复杂的自定义图形对象；您的应用程序必须将其分解为更简单的几何体。

GLU 库结合 GL 库中的函数以支持更高级的图形功能。它在所有符合规范的 OpenGL 实现上运行。GLU 能够创建和处理复杂多边形（包括四次方程）、处理非均匀有理 B 样条曲线 (NURBS)、缩放图像，以及将表面分解为一系列多边形（细分）。

GLUT 库提供跨平台 API，用于执行与用户窗口环境相关的操作——显示和重绘内容、处理事件等等。它在大多数 UNIX、Linux 和 Windows 平台上实现。使用 GLUT 编写的代码可在多个平台上重用。然而，此类代码受限于一组通用的用户界面元素和事件处理选项。本文档不展示如何使用 GLUT。GLUTBasics 示例项目向您展示如何开始使用 GLUT。

GLX 是 OpenGL 扩展，支持在 X Window 系统提供的窗口中使用 OpenGL。Mac OS X 的 X11 可作为可选安装，使用 Mac OS X 安装 DVD 进行安装。（未在图 1-6（第 23 页）中显示。）有关更多信息，请参阅由 Addison Wesley 出版的《X Window 系统 OpenGL 编程》。

## 术语

有许多术语您需要理解，以便能够有效地使用 OpenGL 渲染器、渲染器属性、缓冲区属性、像素格式对象、渲染上下文、可绘制对象和虚拟屏幕编写代码。作为 OpenGL 程序员，其中一些术语对您来说可能很熟悉。然而，理解这些术语的 Apple 特定细微差别将帮助您在 Macintosh 平台上充分利用 OpenGL。

## 渲染器

渲染器是 OpenGL 用于执行 OpenGL 命令的硬件和软件的组合。最终图像的特征取决于与渲染器关联的图形硬件的功能以及用于显示图像的设备。Mac OS X 支持功能各异的图形加速卡，以及软件渲染器。多个渲染器（每个具有不同的功能或特性）可以驱动同一组图形硬件，这是可能的。要了解如何确定渲染器的确切功能，请参阅“确定渲染器支持的 OpenGL 功能”（第 73 页）。

## 渲染器和缓冲区属性

您的应用程序使用渲染器和缓冲区属性向 OpenGL 传达渲染器和缓冲区要求。Apple 的 OpenGL 实现会为当前渲染任务动态选择最佳渲染器，并且对您的应用程序是透明的。如果您的应用程序有非常特定的渲染要求并希望控制渲染器选择，可以通过提供适当的渲染器属性来实现。缓冲区属性描述颜色和深度缓冲区大小以及数据是立体还是单眼等内容。

渲染器和缓冲区属性由 Apple 特定 OpenGL API 中定义的常量表示。OpenGL 使用您提供的属性来执行绘制内容前所需的设置工作。“向窗口或视图绘图”（第 35 页）提供了一个简单示例，展示如何使用渲染器和缓冲区属性。“选择渲染器和缓冲区属性”（第 55 页）解释了如何选择渲染器和缓冲区属性以实现特定的渲染目标。

## 像素格式对象

像素格式描述内存中像素数据的存储格式。描述包括组件的数量和顺序以及它们的名称（通常为红色、蓝色、绿色和 alpha）。它还包括其他信息，例如像素是否包含模板和深度值。像素格式对象是不透明数据结构，它保存像素格式以及满足应用程序指定要求的渲染器和显示设备列表。Apple 特定 OpenGL API 中的每个 API 都定义了像素格式数据类型和访问器例程，您可以使用它们来获取此对象引用的信息。有关渲染器和显示设备的更多信息，请参阅“虚拟屏幕”（第 27 页）。

## OpenGL 配置文件

OpenGL 配置文件在 Mac OS X 10.7 中是新增的。OpenGL 配置文件是一种渲染器属性，用于请求特定版本的 OpenGL 规范。当您的应用程序将 OpenGL 配置文件作为其渲染器属性的一部分提供时，它只会接收提供该配置文件承诺的完整功能集的渲染器。只要渲染器提供给您的应用程序的版本提供了您的应用程序请求的相同功能，渲染器就可以实现不同版本的 OpenGL。

## 渲染上下文

渲染上下文（或简称上下文）包含您的应用程序的 OpenGL 状态信息和对象。状态变量包括绘图颜色、视图和投影变换、光照特性以及材质属性等内容。状态变量是针对每个上下文设置的。当您的应用程序创建 OpenGL 对象（例如纹理）时，这些对象也与渲染上下文关联。

虽然您的应用程序可以维护多个上下文，但在一个线程中只能有一个上下文是当前上下文。当前上下文是接收您的应用程序发出的 OpenGL 命令的渲染上下文。

## 可绘制对象

可绘制对象是指由窗口系统分配的、可充当 OpenGL 帧缓冲区的对象。可绘制对象是 OpenGL 绘图操作的目标。可绘制对象的行为不是 OpenGL 规范的一部分，而是由 Mac OS X 窗口系统定义的。

可绘制对象可以是以下任意一种：Cocoa 视图、离屏内存、全屏图形设备或像素缓冲区。

> 注意：像素缓冲区（pbuffer）是一种专为硬件加速离屏绘图以及作为纹理源而设计的 OpenGL 缓冲区。应用程序可以将图像渲染到像素缓冲区中，然后将像素缓冲区用作其他 OpenGL 命令的纹理。虽然 Apple 的 OpenGL 实现支持像素缓冲区，但 Apple 建议您改用帧缓冲区对象。有关离屏渲染的更多信息，请参阅“离屏绘图”（第 45 页）。

在 OpenGL 可以向可绘制对象绘图之前，该对象必须附加到渲染上下文。可绘制对象的特征会缩小渲染上下文指定的硬件和软件选择范围。Apple 的 OpenGL 会自动分配缓冲区、创建表面，并指定哪个渲染器是当前渲染器。

图 1-7 显示了从应用程序通过 OpenGL 到可绘制对象的数据逻辑流。应用程序发出的 OpenGL 命令被发送到当前渲染上下文。当前上下文（包含状态信息）限制了适当渲染器如何解释这些命令。渲染器将 OpenGL 原语转换为帧缓冲区中的图像。（另请参阅“在 Mac OS X 中运行 OpenGL 程序”（第 31 页）。）





## 虚拟屏幕

用户看到的 OpenGL 内容的特性和质量取决于渲染器和用于查看内容的物理显示器。渲染器和物理显示器的组合称为虚拟屏幕。这个重要概念对在 Mac OS X 上运行的任何 OpenGL 应用程序都有影响。

一个简单系统，拥有一个显卡和一个物理显示器，通常有两个虚拟屏幕。一个虚拟屏幕由基于硬件的渲染器和物理显示器组成，另一个虚拟屏幕由基于软件的渲染器和物理显示器组成。Mac OS X 提供基于软件的渲染器作为回退方案。您的应用程序可以拒绝使用此回退方案。您将在“选择渲染器和缓冲区属性”（第 55 页）中了解如何操作。

图 1-8 中 OpenGL 图像周围的绿色矩形围绕着一个拥有一个显卡和一个显示器的系统的虚拟屏幕。请注意，虚拟屏幕不是物理显示器，这就是为什么绿色矩形绘制在显示 OpenGL 内容的应用程序窗口周围。在此情况下，它是显卡提供的渲染器与显示器特性的组合。

### 图 1-8 虚拟屏幕显示用户所见内容

![](img/ba609b5db0c9a3d72a83f052078e6400_27_0.png)

由于虚拟屏幕不仅仅是物理显示器，拥有一个显示器的系统可以同时使用多个虚拟屏幕，如图 1-9 所示。绿色矩形用于指出每个虚拟屏幕。想象一下，右侧的虚拟屏幕仅使用软件渲染器，而左侧的虚拟屏幕使用依赖于硬件的渲染器。虽然这是一个人为构造的示例，但它说明了这一点。

### 图 1-9 两个虚拟屏幕

![](img/ba609b5db0c9a3d72a83f052078e6400_28_0.png)

还可以拥有一个可表示多个物理显示器的虚拟屏幕。图 1-10 中的绿色矩形绘制在跨越两个物理显示器的虚拟屏幕周围。在此情况下，相同的图形硬件驱动一对相同的显示器。镜像显示器也有一个与多个物理显示器关联的单个虚拟屏幕。

### 图 1-10 虚拟屏幕可以表示多个物理屏幕

![](img/ba609b5db0c9a3d72a83f052078e6400_28_1.png)

当用户将图像从一个物理屏幕拖动到另一个物理屏幕时，虚拟屏幕的概念尤其重要。当这种情况发生时，虚拟屏幕可能会改变，随之而来的，成像过程的多个属性（例如当前渲染器）也可能会改变。使用图 1-10（第 29 页）中所示的双头显卡时，在显示器之间拖动会保留相同的虚拟屏幕。但是，图 1-11 显示了两个显示器代表两个唯一虚拟屏幕的情况。不仅两个显卡不同，而且渲染器、缓冲区属性和像素特性也可能不同。这三项中任何一项的变化都可能导致虚拟屏幕的变化。

当用户将图像从一个显示器拖动到另一个显示器，并且两个显示器的虚拟屏幕相同时，图像质量应看起来相似。但是，对于图 1-11 所示的情况，图像质量可能会大不相同。

### 图 1-11 两个虚拟屏幕和两个显卡

![](img/ba609b5db0c9a3d72a83f052078e6400_29_0.png)

Mac OS X 的 OpenGL 会透明地管理多个显示器上的渲染。用户可以将窗口从一个显示器拖动到另一个显示器，即使它们的显示功能可能不同，或者它们可能由具有不同分辨率和色深的不同显卡驱动。

当 OpenGL 窗口中包含大部分像素的虚拟屏幕发生变化时，OpenGL 会动态切换渲染器。当窗口在多个虚拟屏幕之间拆分时，帧缓冲区完全由驱动包含窗口最大部分的屏幕的渲染器进行光栅化。窗口在其他虚拟屏幕上的区域是通过复制光栅化图像来绘制的。当整个 OpenGL 可绘制对象显示在一个虚拟屏幕上时，多显示器支持不会对性能产生影响。

应用程序需要跟踪虚拟屏幕更改，并在适当的时候更新当前应用程序状态以反映渲染器功能的变化。请参阅“使用渲染上下文”（第 63 页）。

## 离线渲染器

离线渲染器是当前未与显示器关联的渲染器。例如，图形处理器可能会断电以节省电力，或者显卡上可能没有连接显示器。离线渲染器通常对您的应用程序不可见，但您的应用程序可以通过添加适当的渲染器属性来启用它们。利用离线渲染器很有用，因为它在用户插入或移除显示器时可以提供无缝体验。

有关配置上下文以查看离线渲染器的更多信息，请参阅“选择渲染器和缓冲区属性”（第 55 页）。要使您的应用程序在连接显示器时能够切换到渲染器，请参阅“当渲染器或几何体发生变化时更新渲染上下文”（第 63 页）。

## 在 Mac OS X 上运行 OpenGL 程序

图 1-12 显示了 OpenGL 程序中的数据流，无论程序运行在什么平台上。

### 图 1-12 OpenGL 中的数据流

![](img/ba609b5db0c9a3d72a83f052078e6400_30_0.png)

每顶点操作包括应用变换矩阵以添加透视或进行裁剪，以及应用光照效果。每像素操作包括颜色转换以及应用模糊和畸变效果。注定用于纹理的像素被发送到纹理组装，OpenGL 在其中存储纹理，直到需要将其应用到对象上。

OpenGL 对处理后的顶点和像素数据进行光栅化，这意味着数据汇聚以创建片段。片段封装了像素的所有值，包括颜色、深度，有时还包括纹理值。这些值在抗锯齿以及填充形状和连接顶点所需的任何其他计算过程中使用。

每片段操作包括应用环境效果、深度和模板测试，以及执行混合和抖动等其他操作。某些操作（例如隐藏表面移除）会结束片段的处理。OpenGL 将完全处理的片段绘制到帧缓冲区的适当位置。

图 1-12 中的虚线箭头表示从帧缓冲区读回像素数据。它们表示由 OpenGL 函数（如 glReadPixels、glCopyPixels 和 glCopyTexImage2D）执行的操作。

迄今为止，您已了解 OpenGL 在任何平台上的运作方式。但是 Cocoa 应用程序如何向 OpenGL 提供数据以进行处理呢？Mac OS X 应用程序必须执行以下任务：

- 设置缓冲区和渲染器属性列表，以定义您要执行的绘图类型。（请参阅“渲染器和缓冲区属性”（第 25 页）。）
- 请求系统创建像素格式对象，该对象包含满足缓冲区和渲染器属性约束的像素格式，以及所有适合的显示器和渲染器组合列表。（请参阅“像素格式对象”（第 25 页）和“虚拟屏幕”（第 27 页）。）
- 创建渲染上下文以保存控制绘图颜色、视图和投影矩阵、光照特性以及用于打包像素的约定等状态信息。设置此上下文时，必须提供像素格式对象，因为渲染上下文需要知道可用于绘图的虚拟屏幕集。（请参阅“渲染上下文”（第 26 页）。）
- 将可绘制对象绑定到渲染上下文。可绘制对象是捕获发送到该渲染上下文的 OpenGL 绘图的对象。（请参阅“可绘制对象”（第 26 页）。）
- 将渲染上下文设为当前上下文。OpenGL 会自动定位到当前上下文。虽然您的应用程序可能设置了多个渲染上下文，但只有当前上下文是用于绘图的活动上下文。
- 发出 OpenGL 绘图命令。
- 刷新渲染上下文的内容。这会导致先前提交的命令呈现到可绘制对象并向用户显示它们。

前五个项目符号中描述的任务是特定于平台的。“绘制到窗口或视图”（第 35 页）提供了执行这些任务的简单示例。在阅读本文档的其他部分时，您会发现还有许多其他任务，虽然对绘图不是强制性的，但对于任何希望在各种 Macintosh 系统上高效使用 OpenGL 执行复杂 3D 绘图的应用程序来说，这些任务确实非常必要。

## 在 Macintosh 上制作出色的 OpenGL 应用程序

OpenGL 让您能够创建具有出色图形性能和出色用户体验的应用程序——但这两者都不是唾手可得的。当您的应用程序与 OpenGL 协同工作而非对抗时，性能最佳。请记住这一点，以下是您应遵循的准则，以创建高性能、面向未来的 OpenGL 应用程序：

- 确保您的应用程序能够与离线渲染器和多个显卡一起成功运行。
  Apple 出货许多复杂的硬件配置。您的应用程序应能无缝处理渲染器更改。您应该在带有多个图形处理器的 Mac 上测试您的应用程序，并包括连接和移除显示器的测试。有关如何正确实现热插拔的更多信息，请参阅“使用渲染上下文”（第 63 页）
- 避免完成和刷新操作。





# CHAPTER 1

## Mac 平台上的 OpenGL

请特别注意那些强制先前提交的命令完成的 OpenGL 函数。将图形硬件与 CPU 同步可能会导致性能大幅下降。性能问题在“OpenGL 应用程序设计策略”（第 79 页）中有详细介绍。

- 使用多线程来提高 OpenGL 应用程序的性能。

许多 Mac 支持多个同时执行的线程。您的应用程序应该利用并发性。编写良好的应用程序只需几行代码就能利用并发性。请参见“并发与 OpenGL”（第 133 页）。

- 使用缓冲区对象来管理您的数据。

顶点缓冲区对象 (VBO) 允许 OpenGL 管理您的应用程序的顶点数据。使用顶点缓冲区对象可以让 OpenGL 有更多机会以图形硬件友好的格式缓存顶点数据，从而提高应用程序性能。更多信息请参见“使用顶点数据的最佳实践”（第 93 页）。

同样，应该使用像素缓冲区对象 (PBO) 来管理图像数据。请参见“使用纹理数据的最佳实践”（第 105 页）

- 当您需要渲染到离屏内存时，请使用帧缓冲区对象 (FBO)。

帧缓冲区对象允许您的应用程序创建离屏渲染目标，而不受许多平台相关接口的限制。请参见“渲染到帧缓冲区对象”（第 45 页）。

- 在绑定对象之前先生成对象。

早期版本的 OpenGL 允许您的应用程序在绑定之前创建自己的对象名称。但是，您应该避免这样做。始终使用 OpenGL API 来生成对象名称。

- 将您的 OpenGL 应用程序迁移到 OpenGL 3.2

OpenGL 3.2 核心配置文件与早期版本的 OpenGL 有着清晰的断开，转而采用更简单的基于着色器的管线。为了与未来的硬件和 Mac OS X 版本更好地兼容，请将您的应用程序从 OpenGL 的旧版本迁移出来。当您的应用程序使用 OpenGL 3.2 时，上述许多建议都是必需的。

- 利用 Apple 开发工具的强大功能。

Apple 提供了许多有助于创建 OpenGL 应用程序以及分析和调优其性能的工具。学习如何使用这些工具可以帮助您创建快速、可靠的应用程序。“调优您的 OpenGL 应用程序”（第 141 页）介绍了其中许多工具。

## 绘制到窗口或视图

OpenGL 编程接口提供了数百个驱动图形硬件的绘图命令。它不提供任何与操作系统窗口系统交互的命令。如果没有窗口系统，OpenGL 程序的 3D 图形将被困在 GPU 内部。图 2-1 显示了绘制到 Cocoa 视图的立方体。

图 2-1 Cocoa 视图中的 OpenGL 内容

![](img/ba609b5db0c9a3d72a83f052078e6400_34_0.png)

本章展示了如何使用 Mac OS X 提供的 API 在屏幕上显示 OpenGL 绘图。（本章不展示如何使用 GLUT。）第一部分描述了在屏幕上绘制的总体方法，并概述了每个 API 使用的函数和方法。

### 总体方法

要将您的内容绘制到视图或图层，您的应用程序使用 Cocoa 应用程序框架中的 NSOpenGL 类。虽然 CGL API 仅由您的应用程序用于创建全屏内容，但每个 NSOpenGLContext 对象都包含一个 CGL 上下文对象。当您的应用程序需要直接引用它时，可以从 NSOpenGLContext 检索此对象。为了展示两者之间的相似之处，本章同时讨论了 NSOpenGL 类和 CGL API。

要使用 NSOpenGL 类将 OpenGL 内容绘制到窗口或视图，您需要执行以下任务：

- 1. 设置支持您要执行的 OpenGL 绘图的渲染器和缓冲区属性。

Mac OS X 中的每个 OpenGL API 都有自己的一组表示渲染器和缓冲区属性的常量。例如，所有渲染器属性在 Cocoa 中由 NSOpenGLPFAAllRenderers 常量表示，在 CGL API 中由 kCGLPFAAllRenderers 常量表示。

- 2. 从操作系统请求一个像素格式对象，该对象封装了像素存储信息以及您的应用程序所需的渲染器和缓冲区属性。返回的像素格式对象包含您的程序运行的系统上可用的所有渲染器和显示器的可能组合，并且符合属性指定的要求。这些组合被称为 *虚拟屏幕*。（参见“虚拟屏幕”（第 27 页）。）

可能会出现您希望确保程序使用特定渲染器的情况。“选择渲染器和缓冲区属性”（第 55 页）讨论了如何设置属性数组，以确保系统返回的像素格式对象仅使用该渲染器。

如果发生错误，您的应用程序可能会收到一个 NULL 像素格式对象。您的应用程序必须处理这种情况。

- 3. 创建渲染上下文并将像素格式对象绑定到它。渲染上下文跟踪控制绘图颜色、视图和投影矩阵、光照特性以及打包像素所用约定等状态信息。

您的应用程序需要一个像素格式对象来创建渲染上下文。

- 4. 释放像素格式对象。一旦像素格式对象绑定到渲染上下文，其资源就不再需要了。

- 5. 将可绘制对象绑定到渲染上下文。对于窗口上下文，这通常是一个 Cocoa 视图。

- 6. 将渲染上下文设置为当前上下文。系统将 OpenGL 绘图发送到指定为当前上下文的任何渲染上下文。您可以设置多个渲染上下文，因此需要确保您要绘制的那个是当前上下文。

- 7. 执行您的绘图。

用于执行每个步骤的特定函数或方法将在以下部分中讨论。

### 绘制到 Cocoa 视图

有两种方法可以将 OpenGL 内容绘制到 Cocoa 视图。如果您的应用程序的绘图要求适中，则可以使用 `NSOpenGLView` 类。请参见“绘制到 NSOpenGLView 类：教程”（第 37 页）。

如果您的应用程序更复杂，并且需要支持绘制到多个渲染上下文，则可能需要考虑子类化 `NSView` 类。例如，如果您的应用程序支持同时绘制到多个视图，则需要设置一个自定义 `NSView` 类。请参见“将 OpenGL 内容绘制到自定义视图”（第 39 页）。

### 绘制到 NSOpenGLView 类：教程

NSOpenGLView 类是 NSView 类的轻量级子类，提供用于设置 OpenGL 绘图的便捷方法。NSOpenGLView 对象维护一个 NSOpenGLPixelFormat 对象和一个 NSOpenGLContext 对象，OpenGL 调用可以渲染到其中。它提供用于访问和管理像素格式对象和渲染上下文的方法，并处理可见区域变化的通知。

NSOpenGLView 对象不支持子视图。但是，您可以使用 OpenGL 函数 glViewport 将视图划分为多个渲染区域。

本部分提供了创建一个简单 Cocoa 应用程序的逐步说明，该应用程序将 OpenGL 内容绘制到视图。本教程假设您知道如何使用 Xcode 和 Interface Builder。如果您从未使用过 Xcode 开发环境创建过应用程序，请参见“工具入门”。

- 1. 创建名为 Golden Triangle 的 Cocoa 应用程序项目。

- 2. 将 OpenGL 框架添加到您的项目中。

- 3. 使用 Objective-C 类模板向项目添加新文件。将文件命名为 MyOpenGLView.m 并为其创建头文件。

- 4. 打开 MyOpenGLView.h 文件并修改该文件，使其看起来如清单 2-1 所示的代码，以声明接口。

### 清单 2-1 MyOpenGLView 的接口

```
#import <Cocoa/Cocoa.h>

@interface MyOpenGLView : NSOpenGLView
{
}
- (void) drawRect: (NSRect) bounds;
@end
```

- 5. 保存并关闭 MyOpenGLView.h 文件。

- 6. 打开 MyOpenGLView.m 文件并包含 gl.h 文件，如清单 2-2 所示。

### 清单 2-2 包含 OpenGL/gl.h

```
#import "MyOpenGLView.h"
#include <OpenGL/gl.h>

@implementation MyOpenGLView
@end
```

- 7. 如清单 2-3 所示实现 drawRect: 方法，在 @implementation 语句之后添加代码。该方法将清除颜色设置为黑色并清除颜色缓冲区，为绘图做准备。然后，drawRect: 调用您的绘图例程，您将在下一部分添加该例程。OpenGL 命令 glFlush 将您的例程提供的内容绘制到视图。





## 清单 2-3 MyOpenGLView 的 drawRect: 方法

```
-(void) drawRect: (NSRect) bounds
{
    glClearColor(0, 0, 0, 0);
    glClear(GL_COLOR_BUFFER_BIT);
    drawAnObject();
    glFlush();
}
```

- 8. 添加执行绘图的代码。在您自己的应用程序中，您将执行任何合适的绘图。但为了学习如何将 OpenGL 内容绘制到视图中，请添加清单 2-4 中所示的代码。此代码绘制一个 2D 的金色三角形，其尺寸并不完全是真正的黄金三角形的尺寸，但足以展示如何执行 OpenGL 绘图。

请确保在 MyOpenGLView.m 文件中将此例程插入到 drawRect: 方法之前。

## 清单 2-4 使用 OpenGL 命令绘制三角形的代码

```
static void drawAnObject ()
{
    glColor3f(1.0f, 0.85f, 0.35f);
    glBegin(GL_TRIANGLES);
    {
        glVertex3f( 0.0, 0.6, 0.0);
        glVertex3f(-0.2, -0.3, 0.0);
        glVertex3f( 0.2, -0.3 ,0.0);
    }
    glEnd();
}
```

- 9. 在 Interface Builder 中打开 MainMenu.xib。
- 10. 将窗口标题更改为金色三角形。
- 11. 从库中拖动一个 NSOpenGLView 对象到窗口。调整视图大小以适应窗口。
- 12. 将此对象的类更改为 MyOpenGLView。
- 13. 打开视图检查器的属性面板，查看可用的渲染器和缓冲区属性。这些设置使您无需以编程方式设置属性。

仅在视图实例化时设置 Interface Builder 检查器中列出的属性。如果需要其他属性，则需要以编程方式设置它们。

- 14. 构建并运行您的应用程序。您应该会看到类似于图 2-2 中所示三角形的内容。

## 图 2-2 金色三角形程序的输出

![](img/ba609b5db0c9a3d72a83f052078e6400_38_0.png)

此示例非常简单。在更复杂的应用程序中，您可能希望执行以下操作：

- 将即时模式绘制命令替换为将顶点数据持久化到 OpenGL 内部的命令。请参阅“OpenGL 应用程序设计策略”（第 79 页）。
- 在视图的接口中，声明一个指示视图是否准备好接受绘图的变量。只有当视图绑定到渲染上下文且该上下文设置为当前上下文时，视图才准备好进行绘图。
- Cocoa 不会为在 Interface Builder 中创建的对象调用初始化例程。如果需要执行任何初始化任务，请在视图的 awakeFromNib 方法中执行。请注意，由于您在检查器中设置了属性，因此无需以编程方式设置它们，除非需要其他属性。同样，无需以编程方式创建像素格式对象；它在 Cocoa 加载 nib 文件时创建和加载。
- 您的 drawRect: 方法应测试视图是否准备好进行绘图。您需要提供代码来处理视图未准备好进行绘图的情况。
- OpenGL 在执行实时和交互式图形时效果最佳。您的应用程序需要提供计时器或支持用户交互。有关在 OpenGL 应用程序中创建动画的更多信息，请参阅“与屏幕刷新率同步”（第 85 页）。

## 向自定义视图绘制 OpenGL 内容

本节概述了为 OpenGL 绘图自定义 NSView 类所需执行的关键任务。在为 OpenGL 绘图创建自定义视图之前，您应阅读 View Programming Guide 中的“创建自定义视图”。

当您子类化 NSView 类以创建用于 OpenGL 绘图的自定义视图时，您会覆盖该视图中的任何 Quartz 绘图或其他内容。要设置用于 OpenGL 绘图的自定义视图，请子类化 NSView 并创建两个实例变量——一个是 NSOpenGLContext 对象，另一个是 NSOpenGLPixelFormat 对象，如清单 2-5 所示。

## 清单 2-5 自定义 OpenGL 视图的接口

```
@class NSOpenGLContext, NSOpenGLPixelFormat;
@interface CustomOpenGLView : NSView
{
@private
NSOpenGLContext* __openGLContext;
NSOpenGLPixelFormat* __pixelFormat;
}
+ (NSOpenGLPixelFormat*)defaultPixelFormat;
- (id)initWithFrame:(NSRect)frameRect pixelFormat:(NSOpenGLPixelFormat*)format;
- (void)setOpenGLContext:(NSOpenGLContext*)context;
- (NSOpenGLContext*)openGLContext;
- (void)clearGLContext;
- (void)prepareOpenGL;
- (void)update;
- (void)setPixelFormat:(NSOpenGLPixelFormat*)pixelFormat;
- (NSOpenGLPixelFormat*)pixelFormat;
@end
```

除了私有变量（openGLContext、setOpenGLContext:、pixelFormat 和 setPixelFormat:）的常规方法外，您还需要实现以下方法：

- + (NSOpenGLPixelFormat*) defaultPixelFormat
  使用此方法分配并初始化 NSOpenGLPixelFormat 对象。

- - (void) clearGLContext
  使用此方法清除并释放 NSOpenGLContext 对象。

- - (void) prepareOpenGL
  使用此方法在创建 NSOpenGLContext 对象后初始化 OpenGL 状态。

您需要覆盖 NSView 类的 update 和 initWithFrame: 方法。

- update 调用 NSOpenGLContext 类的 update 方法。

- initWithFrame:pixelFormat 保留像素格式并设置通知 NSViewGlobalFrameDidChangeNotification。请参阅清单 2-6。

## 清单 2-6 initWithFrame:pixelFormat: 方法

```
- (id)initWithFrame:(NSRect)frameRect pixelFormat:(NSOpenGLPixelFormat*)format
{
self = [super initWithFrame:frameRect];
if (self != nil) {
_pixelFormat = [format retain];
[[NSNotificationCenter defaultCenter] addObserver:self
selector:@selector(_surfaceNeedsUpdate:)
name:NSViewGlobalFrameDidChangeNotification
object:self];
return self;
}
- (void) _surfaceNeedsUpdate:(NSNotification*)notification
{
[self update];
}
```

如果不能保证自定义视图位于窗口中，则还必须覆盖 NSView 类的 lockFocus 方法。请参阅清单 2-7。此方法确保在绘制之前锁定视图，并且上下文是当前上下文。

## 清单 2-7 lockFocus 方法

```
- (void)lockFocus
{
NSOpenGLContext* context = [self openGLContext];
[super lockFocus];
if ([context view] != self) {
[context setView:self];
}
[context makeCurrentContext];
}
```

NSView 类不支持 reshape 方法。您需要在 drawRect: 方法中更新 bounds，其形式应如清单 2-8 所示。

## 清单 2-8 自定义视图的 drawRect 方法

```
- (void) drawRect
{
[context makeCurrentContext];
//Perform drawing here
[context flushBuffer];
}
```

您可能希望添加其他方法。例如，您可以考虑在将自定义视图从窗口移动时将上下文从可绘制对象分离，如清单 2-9 所示。

## 清单 2-9 将上下文从可绘制对象分离

```
- (void) viewDidMoveToWindow
{
[super viewDidMoveToWindow];
if ([self window] == nil) {
[context clearDrawable];
}
}
```

# 第 2 章 向窗口或视图绘图

## 绘制到全屏

在 Mac OS X 中，您可以选择绘制到整个屏幕。这是游戏和其他沉浸式应用程序的常见场景，Mac OS X 会应用额外的优化来提高全屏上下文的性能。

图 3-1 将 OpenGL 内容绘制到全屏

![](img/ba609b5db0c9a3d72a83f052078e6400_42_0.png)

Mac OS X v10.6 及更高版本会自动优化屏幕大小窗口的性能，使您的应用程序能够充分利用 Mac OS X 上的窗口服务器环境。例如，在必要时，关键操作系统对话框可能会显示在您的内容之上。

## 创建全屏应用程序

创建全屏上下文非常简单。您的应用程序应遵循以下步骤：

- 1. 在要接管的显示器上创建一个屏幕大小的窗口：

```
NSRect mainDisplayRect = [[NSScreen mainScreen] frame];
NSWindow *fullScreenWindow = [[NSWindow alloc] initWithContentRect:
mainDisplayRect styleMask:NSBorderlessWindowMask backing:NSBackingStoreBuffered
defer:YES];
```

- 2. 将窗口级别设置为高于菜单栏：

```
[fullScreenWindow setLevel:NSMainMenuWindowLevel+1];
```

- 3. 执行您想要的任何其他窗口配置：

```
[fullScreenWindow setOpaque:YES];
[fullScreenWindow setHidesOnDeactivate:YES];
```





- 4. 创建一个带有双缓冲 OpenGL 上下文的视图并将其附加到窗口：

```
NSOpenGLPixelFormatAttribute attrs[] = {
  NSOpenGLPFADoubleBuffer,
  0
};
NSOpenGLPixelFormat* pixelFormat = [[NSOpenGLPixelFormat alloc]
  initWithAttributes:attrs];
NSRect viewRect = NSMakeRect(0.0, 0.0, mainDisplayRect.size.width,
  mainDisplayRect.size.height);
MyOpenGLView *fullScreenView = [[MyOpenGLView alloc] initWithFrame:viewRect
  pixelFormat: pixelFormat];
[fullScreenWindow setContentView: fullScreenView];
```

- 5. 显示窗口：

```
[fullScreenWindow makeKeyAndOrderFront:self];
```

做到这一切你只需完成上述步骤。你的内容位于一个窗口中，该窗口位于大多数其他内容之上，但因为它在一个窗口中，Mac OS X 在必要时仍可以在你的内容之上显示关键 UI 元素（例如错误对话框）。当没有内容位于你的全屏窗口之上时，Mac OS X 会自动尝试优化此上下文性能。例如，当你的应用程序在 `NSOpenGLContext` 对象上调用 `flushBuffer` 时，系统可能会交换缓冲区，而不是将后台缓冲区的内容复制到前台缓冲区。当你的应用程序向上下文添加 `NSOpenGLPFABackingStore` 属性时，不会应用这些性能优化。因为系统可能会选择交换缓冲区而不是复制它们，所以你的应用程序在每次调用 `flushBuffer` 后必须完全重绘场景。有关 `NSOpenGLPFABackingStore` 的更多信息，请参阅“确保后台缓冲区内容保持不变”（第 56 页）。

避免更改用户选择的显示分辨率。如果你的应用程序出于性能原因需要以较低分辨率渲染数据，你可以在所需分辨率下显式创建后台缓冲区，并允许 OpenGL 将这些结果缩放到显示器。请参阅“控制后台缓冲区大小”（第 68 页）。

## 离屏绘制

OpenGL 应用程序可能希望使用 OpenGL 渲染图像，而不实际将其显示给用户。例如，图像处理应用程序可能会渲染图像，然后将该图像复制回应用程序并将其保存到磁盘。另一种有用的策略是创建稍后用于渲染其他内容的中间图像。例如，你的应用程序可能希望渲染一张图像，并在未来的渲染通道中将其用作纹理。为了获得最佳性能，离屏目标应由 OpenGL 管理。让 OpenGL 管理离屏目标可以让你避免将像素数据复制回应用程序，除非绝对必要。

Mac OS X 提供了两个用于创建离屏渲染目标的有用选项：

- 帧缓冲区对象。OpenGL 帧缓冲区扩展允许你的应用程序创建完全支持的离屏 OpenGL 帧缓冲区。帧缓冲区扩展作为跨平台扩展得到完全支持，因此它们是创建离屏渲染目标的首选方式。请参阅“渲染到帧缓冲区对象”（第 45 页）。

- 像素缓冲区可绘制对象。像素缓冲区可绘制对象是 Apple 特有的技术，用于创建离屏目标。Apple 特有的 OpenGL API 各提供用于创建离屏硬件加速像素缓冲区的例程。仅在帧缓冲区对象不可用时才建议使用像素缓冲区。请参阅“渲染到像素缓冲区”（第 51 页）。

## 渲染到帧缓冲区对象

OpenGL 帧缓冲区扩展（GL_EXT_framebuffer_object）允许应用程序在 OpenGL 内部创建离屏渲染目标。OpenGL 管理这些帧缓冲区的内存。

> 注意：扩展是按渲染器提供的。在使用帧缓冲区对象之前，你必须检查每个渲染器以确保它支持该扩展。有关更多信息，请参阅“检测功能”（第 73 页）。

帧缓冲区对象（FBO）与可绘制对象类似，但可绘制对象是窗口系统特定的对象，而帧缓冲区对象是定义在 OpenGL 标准中的与窗口无关的对象。向帧缓冲区对象绘制后，可以轻松地将像素数据读取到应用程序中，或将其用作其他 OpenGL 命令的源数据。

帧缓冲区对象提供多种优势：

- 它们与窗口系统无关，这使得代码移植更容易。

- 它们易于设置并节省内存。无需设置属性并获取像素格式对象。

- 它们与单个 OpenGL 上下文关联，而每个像素缓冲区必须绑定到上下文。

- 你可以在它们之间更快地切换，因为不像像素缓冲区那样存在上下文切换。由于所有命令都由单个上下文渲染，不需要额外的序列化。

- 它们可以共享深度缓冲区；像素缓冲区不能。

- 你可以将它们用于 2D 像素图像和纹理图像。

完整性是理解帧缓冲区对象的关键概念。**完整性**是指示帧缓冲区对象是否满足所有绘制要求的状态。在执行所有必要的设置工作后，你会测试此状态。如果帧缓冲区对象不完整，它不能用作渲染操作的目标和读取操作的源。

完整性取决于许多无法概括为一两句话的因素，但这些因素在帧缓冲区对象扩展的 OpenGL 规范中已得到详细定义。规范描述了附加到帧缓冲区的图像的内部格式要求、如何确定格式是否为颜色、深度和模板可渲染，以及其他要求。

在使用帧缓冲区对象之前，请阅读 OpenGL 规范，它不仅定义了帧缓冲区对象 API，还提供了理解其使用所需的所有术语的详细定义，并展示了几个代码示例。

本节其余部分概述了如何将帧缓冲区用作纹理或图像。用于设置纹理和图像的函数略有不同。图像的 API 使用 OpenGL 规范中定义的呈现缓冲区术语。**呈现缓冲区图像**只是一个 2D 像素图像。纹理的 API 使用纹理术语，正如你所料。例如，设置用于纹理的帧缓冲区对象的调用之一是 `glFramebufferTexture2DEXT`，而设置用于图像的帧缓冲区对象的调用是 `glFramebufferRenderbufferEXT`。你将看到如何为每种绘制类型设置一个简单的帧缓冲区对象，首先从纹理开始。

## 将帧缓冲区对象用作纹理

以下是设置帧缓冲区对象以离屏绘制纹理所需的基本步骤：

- 1. 确保你的代码运行的系统支持帧缓冲区扩展（GL_EXT_framebuffer_object）。请参阅“确定渲染器支持的 OpenGL 功能”（第 73 页）。

- 2. 检查渲染器限制。例如，你可能希望调用 OpenGL 函数 `glGetIntegerv` 来检查最大纹理大小（`GL_MAX_TEXTURE_SIZE`）或查找可以附加到帧缓冲区对象的最大颜色缓冲区数量（`GL_MAX_COLOR_ATTACHMENTS_EXT`）。

- 3. 通过调用以下函数生成帧缓冲区对象名称：

```
void glGenFramebuffersEXT (GLsizei n, GLuint *ids);
```

`n` 是你想要创建的帧缓冲区对象名称的数量。

返回时，`*ids` 指向生成的名称。

- 4. 通过调用以下函数将帧缓冲区对象名称绑定到帧缓冲区目标：

```
void glBindFramebufferEXT(GLenum target, GLuint framebuffer);
```

target 应为常量 `GL_FRAMEBUFFER_EXT`。

framebuffer 设置为未使用的帧缓冲区对象名称。

返回时，帧缓冲区对象将初始化为帧缓冲区对象扩展的 OpenGL 规范中描述的状态值。帧缓冲区的每个附加点都将初始化为规范中描述的附加点状态值。附加点的数量等于 GL_MAX_COLOR_ATTACHMENTS_EXT 加 2（用于深度和模板附加点）。

每当绑定帧缓冲区对象时，绘图命令将指向它，而不是指向与渲染上下文关联的可绘制对象。

- 5. 生成纹理名称。

```
void glGenTextures(GLsizei n, GLuint *textures);
```

n 是你想要创建的纹理对象名称的数量。

返回时，*textures 指向生成的名称。

- 6. 将纹理名称绑定到纹理目标。

```
void glBindTexture(GLenum target, GLuint texture);
```

target 是要绑定的纹理类型。

texture 是你刚刚创建的纹理名称。

- 7. 设置纹理环境和参数。

- 8. 通过调用适当的 OpenGL 函数来定义纹理，以指定目标、细节级别、内部格式、尺寸、边框、像素数据格式和纹理数据存储。

- 9. 通过调用以下函数将纹理附加到帧缓冲区：

```
void glFramebufferTexture2DEXT (GLenum target, GLenum attachment, GLenum textarget, GLuint texture, GLint level);
```

target 必须是 GL_FRAMEBUFFER_EXT。

attachment 必须是帧缓冲区的附加点之一：GL_STENCIL_ATTACHMENT_EXT、GL_DEPTH_ATTACHMENT_EXT 或 GL_COLOR_ATTACHMENTn_EXT，其中 n 是 0 到 GL_MAX_COLOR_ATTACHMENTS_EXT-1 之间的数字。

textarget 是纹理目标。

texture 是现有纹理对象。

level 是要附加到帧缓冲区的纹理图像的 mipmap 级别。

- 10. 通过调用以下函数检查帧缓冲区是否完整：

```
GLenum glCheckFramebufferStatusEXT(GLenum target);
```

target 必须是常量 GL_FRAMEBUFFER_EXT。





- 11. 将内容渲染到纹理。在渲染内容之前，必须确保将不同的纹理绑定到帧缓冲区对象，或禁用纹理。如果在该纹理当前已绑定并启用的情况下，将内容渲染到帧缓冲区对象纹理附件，结果是未定义的。

- 12. 要将纹理内容绘制到窗口，请通过调用函数 glBindFramebufferEXT 并传递常量 GL_FRAMEBUFFER_EXT 和 0，将窗口设为所有渲染命令的目标。窗口始终指定为 0。

- 13. 通过绑定纹理附件、启用纹理并进行绘制，将其作为普通纹理使用。

- 14. 删除纹理。

- 15. 通过调用以下函数删除帧缓冲区对象：

```
void glDeleteFramebuffersEXT (GLsizei n, const GLuint *framebuffers);
```

n 是要删除的帧缓冲区对象的数量。

*framebuffers 指向包含帧缓冲区对象名称的数组。

Listing 4-1 显示执行这些任务的代码。此示例创建并绘制到单个帧缓冲区对象。

### Listing 4-1 设置用于纹理的帧缓冲区

```
GLuint framebuffer, texture;
GLenum status;
glGenFramebuffersEXT(1, &framebuffer);
// Set up the FBO with one texture attachment
glBindFramebufferEXT(GL_FRAMEBUFFER_EXT, framebuffer);
glGenTextures(1, &texture);
glBindTexture(GL_TEXTURE_2D, texture);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
glTexImage2D(GL_TEXTURE_2D, 0, GL_RGBA8, TEXWIDE, TEXHIGH, 0,
GL_RGBA, GL_UNSIGNED_BYTE, NULL);
glFramebufferTexture2DEXT(GL_FRAMEBUFFER_EXT, GL_COLOR_ATTACHMENT0_EXT,
GL_TEXTURE_2D, texture, 0);
status = glCheckFramebufferStatusEXT(GL_FRAMEBUFFER_EXT);
if (status != GL_FRAMEBUFFER_COMPLETE_EXT)
// Handle error here
// Your code to draw content to the FBO
// ...
// Make the window the target
glBindFramebufferEXT(GL_FRAMEBUFFER_EXT, 0);
// Your code to use the contents of the FBO
// ...
// Tear down the FBO and texture attachment
glDeleteTextures(1, &texture);
glDeleteFramebuffersEXT(1, &framebuffer);
```

## 将帧缓冲区对象用作图像

设置用于绘制图像的帧缓冲区对象与设置用于绘制纹理的帧缓冲区对象有很多相似之处。以下是设置帧缓冲区对象以离屏绘制 2D 像素图像（渲染缓冲区图像）所需的基本步骤：

- 1. 确保帧缓冲区扩展 (EXT_framebuffer_object) 在运行代码的渲染器上受支持。

- 2. 检查渲染器限制。例如，您可能需要调用 OpenGL 函数 glGetIntegerv 来查找最大颜色缓冲区数量 (GL_MAX_COLOR_ATTACHMENTS_EXT)。

- 3. 通过调用函数 glGenFramebuffersEXT 生成帧缓冲区对象名称。

- 4. 通过调用函数 glBindFramebufferEXT 将帧缓冲区对象名称绑定到帧缓冲区目标。

- 5. 通过调用以下函数生成渲染缓冲区对象名称：

```
void glGenRenderbuffersEXT (GLsizei n, GLuint *renderbuffers );
```

n 是要创建的渲染缓冲区对象名称的数量。

*renderbuffers 指向用于存储生成名称的空间。

- 6. 通过调用以下函数将渲染缓冲区对象名称绑定到渲染缓冲区目标：

```
void glBindRenderbufferEXT (GLenum target, GLuint renderbuffer);
```

target 必须是常量 GL_RENDERBUFFER_EXT。

renderbuffer 是先前生成的渲染缓冲区对象名称。

- 7. 通过调用以下函数创建数据存储并建立渲染缓冲区图像的像素格式和尺寸：

```
void glRenderbufferStorageEXT (GLenum target, GLenum internalformat,
GLsizei width, GLsizei height);
```

target 必须是常量 GL_RENDERBUFFER_EXT。

internalformat 是图像的像素格式。该值必须是 RGB、RGBA、DEPTH_COMPONENT、STENCIL_INDEX，或 OpenGL 规范中列出的其他格式之一。

width 是图像的宽度，以像素为单位。

height 是图像的高度，以像素为单位。

- 8. 通过调用函数 glFramebufferRenderbufferEXT 将渲染缓冲区附加到帧缓冲区目标。

```
void glFramebufferRenderbufferEXT(GLenum target, GLenum attachment,
GLenum renderbuffertarget, GLuint renderbuffer);
```

target 必须是常量 GL_FRAMEBUFFER_EXT。

attachment 应该是帧缓冲区的附加点之一：GL_STENCIL_ATTACHMENT_EXT、GL_DEPTH_ATTACHMENT_EXT 或 GL_COLOR_ATTACHMENTn_EXT，其中 n 是 0 到 GL_MAX_COLOR_ATTACHMENTS_EXT-1 之间的数字。

renderbuffertarget 必须是常量 GL_RENDERBUFFER_EXT。

renderbuffer 应设置为要附加到帧缓冲区的渲染缓冲区对象的名称。

- 9. 通过调用以下函数检查以确保帧缓冲区完整：

```
GLenum glCheckFramebufferStatusEXT(GLenum target);
```

target 必须是常量 GL_FRAMEBUFFER_EXT。

此函数返回一个状态常量。您必须测试以确保该常量是 GL_FRAMEBUFFER_COMPLETE_EXT。如果不是，请参阅帧缓冲区对象扩展的 OpenGL 规范，以了解状态枚举中其他常量的描述。

- 10. 将内容渲染到渲染缓冲区。

- 11. 要访问渲染缓冲区对象的内容，请绑定帧缓冲区对象，然后使用 OpenGL 函数（如 glReadPixels 或 glCopyTexImage2D）。

- 12. 删除带有其渲染缓冲区附件的帧缓冲区对象。

Listing 4-2 显示设置并绘制到单个渲染缓冲区对象的代码。如果需要，您的应用程序可以设置多个渲染缓冲区对象。

### Listing 4-2 设置用于绘制图像的渲染缓冲区

```
GLuint framebuffer, renderbuffer;
GLenum status;
// Set the width and height appropriately for you image
GLuint imageWidth = 1024,
imageHeight = 1024;
//Set up a FBO with one renderbuffer attachment
glGenFramebuffersEXT(1, &framebuffer);
glBindFramebufferEXT(GL_FRAMEBUFFER_EXT, framebuffer);
glGenRenderbuffersEXT(1, &renderbuffer);
glBindRenderbufferEXT(GL_RENDERBUFFER_EXT, renderbuffer);
glRenderbufferStorageEXT(GL_RENDERBUFFER_EXT, GL_RGBA8, imageWidth, imageHeight);
glFramebufferRenderbufferEXT(GL_FRAMEBUFFER_EXT, GL_COLOR_ATTACHMENT0_EXT,
GL_RENDERBUFFER_EXT, renderbuffer);
status = glCheckFramebufferStatusEXT(GL_FRAMEBUFFER_EXT);
if (status == GL_FRAMEBUFFER_COMPLETE_EXT)
// Handle errors
//Your code to draw content to the renderbuffer
// ...
// Your code to use the contents
// ...
// Make the window the target
glBindFramebufferEXT(GL_FRAMEBUFFER_EXT, 0);
// Delete the renderbuffer attachment
glDeleteRenderbuffersEXT(1, &renderbuffer);
```

## 将内容渲染到像素缓冲区

OpenGL 扩展字符串 GL_APPLE_pixel_buffer 提供对像素缓冲区进行硬件加速的离屏渲染。像素缓冲区通常用作纹理源。它也可用于远程渲染。

> Important: 从 Mac OS X v10.7 开始，像素缓冲区已弃用，并且不受 OpenGL 3.2 Core 配置文件支持；请改用帧缓冲区对象。

必须为每个像素缓冲区创建渲染上下文。例如，如果要将像素缓冲区用作纹理源，则创建一个附加到像素缓冲区的渲染上下文和第二个附加到窗口或视图的上下文。

使用像素缓冲区的第一步是创建它。Apple 特定的 OpenGL API 各自为此目的提供一个例程：

- • NSOpenGLPixelBuffer 方法 initWithTextureTarget:textureInternalFormat:textureMaxMipMapLevel:pixelsWide:pixelsHigh:

- • CGL 函数 CGLCreatePBuffer

每个这些例程都要求您提供纹理目标、内部格式、最大 mipmap 级别以及纹理的宽度和高度。

纹理目标必须是以下 OpenGL 纹理常量之一：用于 2D 纹理的 GL_TEXTURE_2D、用于矩形（非二的幂）纹理的 GL_TEXTURE_RECTANGLE_ARB，或用于立方体贴图纹理的 GL_TEXTURE_CUBE_MAP。

内部格式指定如何解释纹理操作的数据。您可以提供以下任何选项：GL_RGB（每个像素是一个三分量组）、GL_RGBA（每个像素是一个四分量组）或 GL_DEPTH_COMPONENT（每个像素是一个单一深度分量）。

最大 mipmap 级别对于没有 mipmap 的像素缓冲区应为 0。您提供的值不应超过给定宽度和高度可表示的实际最大 mipmap 级别数。

请注意，创建像素缓冲区的任何例程都不分配所需的存储。存储由系统在将像素缓冲区附加到渲染上下文时分配。

## 设置用于离屏绘制的像素缓冲区

创建像素缓冲区后，使用像素缓冲区进行绘制的一般过程与设置窗口和视图以进行绘制的方式类似：

- 1. 指定渲染器和缓冲区属性。

- 2. 获取像素格式对象。

- 3. 创建渲染上下文并使其成为当前上下文。

- 4. 使用相应的 Apple OpenGL 附加函数将像素缓冲区附加到上下文：



- NSOpenGLContext 类的 setPixelBuffer:cubeMapFace:mipMapLevel:currentVirtualScreen: 方法指示接收者渲染到像素缓冲区。
- CGL 函数 CGLSetPBuffer 将 CGL 渲染上下文附加到像素缓冲区。
- 5. 照常使用 OpenGL 进行绘制。

## 将像素缓冲区用作纹理源

像素缓冲区可让你执行直接纹理映射，而无需承担额外副本的开销。向像素缓冲区绘制后，可以按以下步骤创建纹理：

- 1. 调用 OpenGL 函数 glGenTextures 生成纹理名称。
- 2. 调用 OpenGL 函数 glBindTexture 将命名纹理绑定到目标。
- 3. 调用 OpenGL 函数 glTexEnvParameter 设置纹理参数。
- 4. 调用以下任一 Apple OpenGL 函数，将像素缓冲区设置为纹理的源：

NSOpenGLContext 类的 setTextureImageToPixelBuffer:colorBuffer: 方法将像素缓冲区中的图像数据附加到接收者当前绑定的纹理对象。

CGL 函数 CGLTexImagePBuffer 将 CGL 像素缓冲区的内容绑定为纹理对象的数据源。

你附加到像素缓冲区的上下文是目标渲染上下文：即使用像素缓冲区作为纹理数据源的上下文。这些例程中的每一个都需要一个 source 参数，该参数是一个 OpenGL 常量，用于指定用于纹理的源缓冲区。source 参数必须是有效的 OpenGL 缓冲区，例如 GL_FRONT、GL_BACK 或 GL_AUX0，并且应与用于创建与像素缓冲区关联的 OpenGL 上下文的缓冲区属性兼容。这意味着，像素缓冲区必须拥有相关缓冲区，纹理映射才能成功。例如，如果与像素缓冲区一起使用的缓冲区属性仅为单缓冲，那么从 GL_BACK 缓冲区进行纹理映射将失败。

如果你修改了包含 mipmap 级别的任何像素缓冲区的内容，则必须在使用像素缓冲区进行绘制之前再次调用相应的 Apple OpenGL 函数（setTextureImageToPixelBuffer:colorBuffer: 或 CGLTexImagePBuffer），以确保内容与 OpenGL 同步。要同步没有 mipmap 的像素缓冲区的内容，只需使用 glBind 重新绑定到纹理对象即可。

- 5. 使用适当的纹理坐标绘制图元。（有关详细信息，请参见“红皮书”—OpenGL Programming Guide。）
- 6. 调用 glFlush 以执行所有绘制命令。
- 7. 当不再需要纹理对象时，调用 OpenGL 函数 glDeleteTextures。
- 8. 使用以下任一 Apple OpenGL 例程将当前上下文设置为 NULL：
  - NSOpenGLContext 类的 makeCurrentContext 方法
  - CGL 函数 CGLSetCurrentContext
- 9. 调用 CGLDestroyPBuffer 销毁像素缓冲区。
- 10. 调用 CGLDestroyContext 销毁上下文。
- 11. 调用 CGLDestroyPixelFormat 销毁像素格式。

在将像素缓冲区用于纹理映射时，你可能会发现以下指南很有用：

- 你不能使用像素缓冲区作为目标来进行修改像素缓冲区内容的 OpenGL 纹理调用（例如 glTexSubImage2D 或 glCopyTexImage2D）。你可以使用纹理命令从像素缓冲区读取数据，例如将像素缓冲区纹理用作源的 glCopyTexImage2D。你还可以使用 glReadPixels 等 OpenGL 函数直接从像素缓冲区上下文读取像素缓冲区的内容。
- 纹理映射可能无法产生预期结果且不报告错误。你必须确保启用正确的纹理目标，设置兼容的过滤模式，并遵守 OpenGL 规范中描述的其他要求。
- 从像素缓冲区进行纹理映射时，无需设置上下文共享。你可以为像素缓冲区和目标可绘制对象使用不同的像素格式对象和渲染上下文，而无需共享资源，仍可在目标上下文中使用像素缓冲区进行纹理映射。

## 在远程系统上渲染到像素缓冲区

按照以下步骤在远程系统上渲染到像素缓冲区。远程系统不需要连接显示器。

- 1. 设置渲染器和缓冲区属性时，包括远程像素缓冲区属性 kCGLPFARemotePBuffer。
- 2. 使用 ssh 命令登录到远程机器以确保安全。
- 3. 在目标系统上运行应用程序。
- 4. 检索内容。

## 选择渲染器和缓冲区属性

渲染器和缓冲区属性决定系统为你的应用程序选择的渲染器。Apple 特定的 OpenGL API 中的每一个都提供常量，用于指定各种渲染器和缓冲区属性。你将属性常量列表提供给用于选择像素格式对象的 Apple OpenGL 函数之一。像素格式对象维护一个满足这些属性定义的要求的渲染器列表。

在实际应用程序中，选择属性是一门艺术，因为你不知道你的应用程序将运行在哪种确切的硬件和软件组合上。过于严格的属性列表可能会错过未来的功能，或者在某些系统上可能无法返回渲染器。例如，如果你指定特定深度的缓冲区，当未来有更多内存可用时，你的应用程序将无法利用更大的缓冲区。在这种情况下，你可以指定所需的最小值，并指示 OpenGL 使用最大可用值。

虽然你可以指定使 OpenGL 内容以最佳外观和性能运行的属性，但你还需要考虑你的应用程序是否应该在功能较弱、速度较慢或细节较少的系统上运行。如果可以接受权衡，你需要相应地设置属性。

## OpenGL 配置文件（Mac OS X v10.7）

当你的应用程序在 Mac OS X v10.7 上运行时，应始终包含 kCGLPFAOpenGLProfile 属性，后跟你的应用程序所需功能的配置文件常量。配置文件会影响 Mac OS X 中 OpenGL 的不同部分：

- 配置文件要求渲染器必须提供特定版本的 OpenGL API。只有当该版本实现了配置文件要求的相同函数和常量时，渲染器才可以实现不同版本的 OpenGL 规范；通常，这意味着渲染器支持较新版本的 OpenGL 规范，而该版本未删除或更改你的应用程序请求的 OpenGL 规范版本中指定的行为。
- 配置文件会更改渲染器返回的 OpenGL 扩展列表。例如，你请求的 OpenGL 规范版本已提供功能的扩展，不会也在扩展列表中返回。
- 在 Mac OS X 上，配置文件会影响属性列表中可能包含的其他渲染器和缓冲区属性。

按照以下指南选择 OpenGL 配置文件：

- 如果你正在开发新的 Mac OS X v10.7 应用程序，请使用 OpenGL 3.2 Core 配置文件实现 OpenGL 功能；包含 kCGLOpenGLVersion_3_2_Core 常量。

OpenGL 3.2 Core 配置文件由 Khronos 定义，并明确删除早期版本 OpenGL 规范中描述的弃用功能；此外，Core 配置文件禁止通过扩展将这些函数重新添加到 OpenGL 中。OpenGL 3.2 Core 代表与 OpenGL 1.x 的固定功能管道完全决裂，转而采用干净、精简的基于着色器的管道。

在 Mac OS X 上使用 OpenGL 3.2 Core 配置文件时，如果 OpenGL 3.2 已提供相应功能，则会删除旧扩展。此外，标记为弃用的像素和缓冲区格式属性不能与 OpenGL 3.2 Core 配置文件一起使用。

- 如果你正在更新现有的 Mac OS X 应用程序，请包含 kCGLPGLPVersion_Legacy 常量。

旧版配置文件提供早期版本 Mac OS X 中的相同功能，无任何更改。它继续支持旧扩展以及弃用的像素和缓冲区格式属性。未来版本的 Mac OS X 中不会向旧版配置文件添加新功能。

- 如果你希望在应用程序中使用 OpenGL 3.2，但也希望支持早期版本的 Mac OS X 或缺乏 OpenGL 3.2 硬件支持的 Mac，则必须在应用程序中实现多个 OpenGL 渲染选项。在 Mac OS X v10.7 上，你的应用程序应首先测试是否支持 OpenGL 3.2。如果支持 OpenGL 3.2，则创建上下文并将其提供给 OpenGL 3.2 渲染路径。否则，改用旧版配置文件搜索像素格式。

有关将应用程序迁移到 OpenGL 3.2 的更多信息，请参见“将应用程序更新以支持 OpenGL 3.2 Core 规范”（第 153 页）。

## 缓冲区大小属性选择提示

按照以下指南选择指定缓冲区大小的缓冲区属性：

- 要选择大小大于或等于你指定的大小的颜色、深度和累积缓冲区，请使用最小策略属性（NSOpenGLPFAMinimumPolicy 或 kCGLPFAMinimumPolicy）。
- 要选择大小最接近你指定的大小的颜色、深度和累积缓冲区，请使用最接近策略属性（NSOpenGLPFAClosestPolicy 或 kCGLPFAClosestPolicy）。
- 要选择可用的最大颜色、深度和累积缓冲区，请使用最大策略属性（NSOpenGLPFAMaximumPolicy 或 kCGLPFAMaximumPolicy）。只要你传递的值大于 0，此属性就指定使用尽可能大的颜色、深度和累积缓冲区大小。

## 确保后台缓冲区内容保持不变

当你的应用程序使用双缓冲上下文时，它通过调用函数将图像刷新到屏幕来显示渲染的图像 — NSOpenGLContext 类的 flushBuffer 方法或 CGL 函数 CGLFlushDrawable。显示图像后，后台缓冲区的内容不会被保留。下次你的应用程序想要更新后台缓冲区时，必须完全重绘场景。





## 确保像素格式对象有效

像素格式例程（NSOpenGLPixelFormat 类的 initWithAttributes 方法和 CGLChoosePixelFormat 函数）会向您的应用程序返回一个像素格式对象，您可使用该对象创建渲染上下文。您向像素格式例程提供的缓冲区和渲染器属性决定了发送到渲染上下文的 OpenGL 绘图特性。如果系统找不到至少一个满足属性数组所指定约束的像素格式，则会为像素格式对象返回 NULL。在这种情况下，您的应用程序应当有备选方案，以确保能够获取有效对象。

一种备选方案是将属性数组按从最不严格到最严格的顺序排列，即最不严格的属性放在最前面，最严格的属性放在最后面。然后，调整属性列表并再次请求像素格式对象就非常容易了。清单 5-1 中的代码使用 CGL API 说明了这种技术。请注意，初始属性列表将超采样属性放在列表的最后。如果函数 CGLChoosePixelFormat 返回 NULL，它会将超采样属性清除为 NULL 并再次尝试。

## 清单 5-1 使用 CGL API 创建像素格式对象

```
int last_attribute = 6;
CGLPixelFormatAttribute attribs[] =
{
    kCGLPFAAccelerated,
    kCGLPFAColorSize, 24,
    kCGLPFADepthSize, 16,
    kCGLPFADoubleBuffer,
    kCGLPFAMultisample,
    0
};

CGLPixelFormatObj pixelFormatObj;
GLint numPixelFormats;
long value;

CGLChoosePixelFormat (attribs, &pixelFormatObj, &numPixelFormats);

if (pixelFormatObj == NULL ) {
    attribs[last_attribute] = NULL;
    CGLChoosePixelFormat (attribs, &pixelFormatObj, &numPixelFormats);
}

if (pixelFormatObj == NULL ) {
    // Your code to notify the user and take action.
}
```

### 确保特定类型的渲染器

有时，您希望确保获得支持特定渲染器类型（例如硬件加速渲染器）的像素格式。表 5-1 列出了支持特定渲染器类型的属性。该表反映了设置像素格式的以下提示：

- 要仅选择硬件加速渲染器，请同时使用加速和无恢复属性。
- 要仅使用浮点软件渲染器，请使用适当的通用浮点常量。
- 要渲染到系统内存，请使用离屏像素属性。请注意，此渲染选项不使用硬件加速。
- 要使用硬件加速进行离屏渲染，请指定像素缓冲区属性。（参见“渲染到像素缓冲区”（第 51 页）。）

表 5-1 渲染器类型和像素格式属性

| 渲染器类型 | CGL | Cocoa |
|---|---|---|
| 硬件加速屏幕 | kCGLPFAAccelerated kCGLPFANoRecovery | NSOpenGLPFAAccelerated NSOpenGLPFANoRecovery |
| 软件（浮点） | kCGLPFARendererID kCGLRendererGenericFloatID | NSOpenGLPFARendererID kCGLRendererGenericFloatID |
| 系统内存（未加速） | kCGLPFAOffScreen | NSOpenGLPFAOffScreen |
| 硬件加速离屏 | kCGLPFABuffer | NSOpenGLPFAPixelBuffer |

### 确保显示器使用单一渲染器

在某些情况下，您可能希望仅使用特定的硬件渲染器而不使用其他渲染器。由于 OpenGL 框架通常会在所选硬件渲染器之外提供软件渲染器作为后备，因此您需要防止 OpenGL 将软件渲染器作为选项。为此，请为窗口化可绘制对象指定无恢复属性。

将上下文限制为使用特定显示器（从而使用单一渲染器）存在风险。如果您的应用程序在使用多个显示器的系统上运行，将窗口化可绘制对象从一个显示器拖到另一个显示器可能会产生不尽如人意的结果。要么渲染失败，要么 OpenGL 使用指定的渲染器，然后将结果复制到第二个显示器。将全屏上下文附加到另一个显示器时也会出现同样的不尽如人意的结果。如果您选择使用与特定显示器关联的硬件渲染器，则需要添加代码来检测和处理显示器更改。

以下代码示例展示了如何使用每个 Apple 特定的 OpenGL API 来设置使用单一渲染器的上下文。清单 5-2 展示了如何设置支持单一渲染器的 NSOpenGLPixelFormat 对象。属性 NSOpenGLPFANoRecovery 指示 OpenGL 不提供软件渲染器的后备选项。

## 清单 5-2 将 NSOpenGLContext 对象设置为使用特定显示器

```
#import <Cocoa/Cocoa.h>
+ (NSOpenGLPixelFormat*)defaultPixelFormat
{
    NSOpenGLPixelFormatAttribute attributes [] = {
        NSOpenGLPFAScreenMask, 0,
        NSOpenGLPFANoRecovery,
        NSOpenGLPFADoubleBuffer,
        (NSOpenGLPixelFormatAttribute)nil };
    CGDirectDisplayID display = CGMainDisplayID ();
    // Adds the display mask attribute for selected display
    attributes[1] = (NSOpenGLPixelFormatAttribute)
    CGDisplayIDToOpenGLDisplayMask (display);
    return [[[NSOpenGLPixelFormat alloc]
    initWithAttributes:attributes] autorelease];
}
```

清单 5-3 展示了如何使用 CGL 来设置使用单一渲染器的上下文。属性 kCGLPFANoRecovery 确保 OpenGL 不提供软件渲染器的后备选项。

## 清单 5-3 将 CGL 上下文设置为使用特定显示器

```
#include <OpenGL/OpenGL.h>
CGLPixelFormatAttribute attribs[] = { kCGLPFADisplayMask, 0,
    kCGLPFANoRecovery,
    kCGLPFADoubleBuffer,
    0 };
CGLPixelFormatObj pixelFormat = NULL;
GLint numPixelFormats = 0;
CGLContextObj cglContext = NULL;
CGDirectDisplayID display = CGMainDisplayID ();
// Adds the display mask attribute for selected display
attribs[1] = CGDisplayIDToOpenGLDisplayMask (display);
CGLChoosePixelFormat (attribs, &pixelFormat, &numPixelFormats);
```

## 允许脱机渲染器

添加属性 NSOpenGLPFAAllowOfflineRenderers 允许 OpenGL 在像素格式对象返回的虚拟屏幕列表中包含脱机渲染器。Apple 建议您包含此属性，因为它允许您的应用程序在渲染器动态变化的环境中工作得更好，例如当新显示器插入 Mac 时。

如果您的应用程序在属性列表中包含 NSOpenGLPFAAllowOfflineRenderers，则您的应用程序还必须监视显示器更改并更新其渲染上下文。参见“当渲染器或几何体更改时更新渲染上下文”（第 63 页）。

## OpenCL

如果您的应用程序使用 OpenCL 执行其他计算，您可能希望查找也支持 OpenCL 的 OpenGL 渲染器。为此，请将属性 NSOpenGLPFAAcceleratedCompute 添加到像素格式属性列表中。添加此属性会将渲染器列表限制为同时支持 OpenCL 的渲染器。

有关 OpenCL 的更多信息，请参阅《Mac OS X OpenCL 编程指南》。

## 已弃用的属性

有几个渲染器和缓冲区属性不再推荐使用，要么是因为它们过于狭隘，要么是因为不再有用。您的应用程序应当避免使用这些属性中的任何一个：

- 强健属性（NSOpenGLPFARobust 或 kCGLPFARobust）仅指定与显卡资源不足相关的任何故障模式的渲染器。
- 多屏幕属性（NSOpenGLPFAMultiscreen 或 kCGLPFAMultiscreen）仅指定可以同时驱动多个屏幕的渲染器。
- 多处理安全属性（kCGLPFAMPSafe）仅指定线程安全的渲染器。此属性在 Mac OS X 中已弃用，因为所有渲染器都可以接受在第二个处理器上运行的线程的命令。但是，这并不意味着所有渲染器都是线程安全或可重入的。参见“并发和 OpenGL”（第 133 页）。
- 合规属性（NSOpenGLPFACompliant 或 kCGLPFACompliant）仅指定 OpenGL 合规渲染器。所有 Mac OS X 渲染器都是 OpenGL 合规的，因此此属性不再有用。
- 全屏属性（kCGLPFAFullScreen）请求特殊的全屏上下文。窗口屏幕属性（kCGLPFAWindow）要求上下文支持窗口化上下文。Mac OS X 不再需要创建特殊的全屏上下文，因为它通过格式正确的窗口自动提供相同的性能优势。
- 离屏缓冲区属性（kCGLPFAOffscreen）选择能够渲染到离屏内存的渲染器。相反，请使用帧缓冲区对象作为渲染目标，并将最终结果读回应用程序内存。
- 像素缓冲区属性（kCGLPFABuffer 和 kCGLPFARemotePBuffer）不再推荐使用；请改用帧缓冲区对象。
- 辅助缓冲区属性（kCGLPFAAuxBuffers）指定应用程序所需的辅助缓冲区数量。OpenGL 3.2 Core 配置文件不支持辅助缓冲区。由于不支持辅助缓冲区，修改它的 kCGLPFAAuxDepthStencil 属性也已弃用。
- 累积缓冲区大小属性（kCGLPFAAccumSize）指定累积缓冲区所需的大小。OpenGL 3.2 Core 配置文件不支持累积缓冲区。





> **重要:** 您的应用程序不得将任何已弃用的属性与除旧版配置文件以外的配置文件一起使用；如果这样做，像素格式创建将失败。

# 第 5 章
选择渲染器和缓冲区属性

## 使用渲染上下文

渲染上下文是状态信息的容器。当您将渲染上下文指定为当前渲染上下文时，后续的 OpenGL 命令会修改该上下文的状态、附加到该上下文的对象或与该上下文关联的可绘制对象。实际的绘图表面从不由渲染上下文拥有，而是在渲染实际附加到可绘制对象时根据需要创建。您可以将多个渲染上下文附加到同一绘图表面。每个上下文都维护自己的绘图状态。

“绘制到窗口或视图”（第 35 页）、“绘制到全屏”（第 43 页）和“离屏绘制”（第 45 页）展示了如何创建渲染上下文并将其附加到可绘制对象。本章介绍了与渲染上下文交互的高级方法。

### 当渲染器或几何体发生变化时更新渲染上下文

当用户将窗口从一个显示器拖到另一个显示器，或连接或移除显示器时，可能会发生渲染器更改。当显示模式更改或窗口大小调整或移动时，会发生几何体更改。如果您的应用程序使用 NSOpenGLView 对象来维护上下文，则它会自动更新。创建自定义视图以保存渲染上下文的应用程序必须跟踪相应的系统事件，并在几何体或显示发生变化时更新上下文。

更新渲染上下文会通知它几何体发生了变化；它不会刷新内容。调用更新函数会更新附加的可绘制对象，并确保渲染器针对任何虚拟屏幕更改得到正确更新。如果不更新渲染上下文，您可能会看到渲染伪影。

您用于更新的例程决定了如何处理与渲染器和几何体更改相关的事件。对于使用或子类化 NSOpenGLView 的应用程序，Cocoa 会自动调用更新方法。手动创建 NSOpenGLContext 对象的应用程序必须直接调用 NSOpenGLContext 的更新方法。对于全屏 Cocoa 应用程序，调用 NSOpenGLContext 的 setFullScreen 方法可确保深度、大小或显示更改生效。

您的应用程序必须在系统事件之后但在绘制到上下文之前更新渲染上下文。如果可绘制对象的大小发生了变化，您可能希望发出 glViewport 命令以确保内容正确缩放。

> 注意: 某些需要上下文更新的系统级事件（例如显示模式更改）可能会重新分配上下文的缓冲区；因此，在所有上下文更新后，您需要重新绘制整个场景。

重要的是，您不应过度更新渲染上下文。您的应用程序应该响应系统级事件和通知，而不是每帧都进行更新。例如，您需要响应窗口移动和大小调整操作以及显示配置更改（例如颜色深度更改）。

### 跟踪渲染器更改

跟踪几何体更改相当简单，但渲染器更改如何跟踪呢？这时虚拟屏幕的概念就变得很重要了（参见“虚拟屏幕”（第 27 页））。虚拟屏幕的变化表明发生了渲染器更改、渲染器功能更改或两者皆有。当您的应用程序检测到窗口大小调整事件、窗口移动事件或显示更改时，它应该检查虚拟屏幕变化并响应该变化，以确保当前应用程序状态反映渲染器功能的任何变化。

Apple 特定的 OpenGL API 各有一个返回当前虚拟屏幕编号的函数：

- NSOpenGLContext 类的 currentVirtualScreen 方法
- CGLGetVirtualScreen 函数

虚拟屏幕编号表示专门为渲染上下文使用的像素格式对象设置的虚拟屏幕列表中的索引。该编号在列表中是唯一的，但除此之外没有意义。

当渲染器发生变化时，OpenGL 可用的限制和扩展也可能发生变化。您的应用程序应重新测试渲染器的功能，并使用这些功能来适当选择其渲染算法。参见“确定渲染器支持的 OpenGL 功能”（第 73 页）。

### 为自定义 Cocoa 视图更新渲染上下文

如果您子类化 NSView 而不是使用 NSOpenGLView 类，则您的应用程序必须更新渲染上下文。这是因为 NSView 类通常处理的事件与 NSOpenGLView 类处理的事件之间存在细微差别。当大小发生变化时，Cocoa 不会为 NSView 类调用 reshape 方法，因为该类不导出用于覆盖的 reshape 方法。相反，您需要直接在 drawRect: 方法中执行 reshape 操作，在绘制内容之前查找视图边界的变化。使用此方法可提供与使用 NSOpenGLView 类的 reshape 方法等效的结果。

清单 6-1 是一个自定义视图的部分实现，展示了如何处理上下文更新。update 方法在移动、大小调整和显示更改事件之后以及表面需要更新时调用。该类将观察者添加到通知 NSViewGlobalFrameDidChangeNotification，每当带有附加表面（即 NSOpenGLContext 对象）的 NSView 对象调整大小、移动或更改坐标偏移量时，都会发布该通知。

处理显示配置更改稍微复杂一些。为此，您需要通过 NSApplication 类注册通知 NSApplicationDidChangeScreenParametersNotification。每当计算机上连接的任何显示器的配置发生更改时（无论是以编程方式还是当用户在界面中更改设置时），都会发布此通知。

### 清单 6-1 为自定义视图处理上下文更新

```
#import <Cocoa/Cocoa.h>
#import <OpenGL/OpenGL.h>
#import <OpenGL/gl.h>

@class NSOpenGLContext, NSOpenGLPixelFormat;

@interface CustomOpenGLView : NSView
{
    @private
    NSOpenGLContext*      _openGLContext;
    NSOpenGLPixelFormat*  _pixelFormat;
}

- (id)initWithFrame:(NSRect)frameRect
    pixelFormat:(NSOpenGLPixelFormat*)format;

- (void)update;
@end
```

```
@implementation CustomOpenGLView

- (id)initWithFrame:(NSRect)frameRect
    pixelFormat:(NSOpenGLPixelFormat*)format
{
    self = [super initWithFrame:frameRect];
    if (self != nil) {
        _pixelFormat = [format retain];
        [[NSNotificationCenter defaultCenter] addObserver:self
            selector:@selector(_surfaceNeedsUpdate:)
            name:NSViewGlobalFrameDidChangeNotification
            object:self];
    }
    return self;
}

- (void)dealloc
{
    [[NSNotificationCenter defaultCenter] removeObserver:self
        name:NSViewGlobalFrameDidChangeNotification
        object:self];
    [self clearGLContext];
    [_pixelFormat release];
    [super dealloc];
}

- (void)update
{
    if ([_openGLContext view] == self) {
        [_openGLContext update];
    }
}

- (void) _surfaceNeedsUpdate:(NSNotification*)notification
{
    [self update];
}

@end
```

### 上下文参数会改变上下文的行为

渲染上下文有多种参数，您可以根据 OpenGL 绘图的需要进行设置。本节讨论了一些最有用且常被忽略的上下文参数：交换间隔、表面不透明度、表面绘制顺序和后缓冲区大小控制。

Apple 特定的 OpenGL API 各提供一个用于设置和获取渲染上下文参数的例程：

- NSOpenGLContext 类的 setValues:forParameter: 方法以值列表和参数列表作为参数。
- CGLSetParameter 函数以渲染上下文、指定选项的常量以及该选项的值作为参数。

某些参数需要启用，其值才能生效。参数的参考文档指示是否需要启用参数。参见 NSOpenGLContext 类参考和 CGL 参考。

### 交换间隔允许应用程序将更新与屏幕刷新同步

如果交换间隔设置为 0（默认值），则缓冲区会尽快交换，而不考虑显示器的垂直刷新率。如果交换间隔设置为任何其他值，则缓冲区仅在显示器的垂直回扫期间交换。有关更多信息，请参见“与屏幕刷新率同步”（第 85 页）。

您可以使用以下常量来指定正在设置交换间隔值：

- 对于 Cocoa，请使用 NSOpenGLCPSwapInterval。
- 如果使用 CGL API，请使用 kCGLPSSwapInterval，如清单 6-2 所示。

### 清单 6-2 使用 CGL 设置同步

```
GLint sync = 1;
// ctx must be a valid context
CGLSetParameter (ctx, kCGLPSSwapInterval, &sync);
```

### 表面不透明度指定 OpenGL 表面如何与其后的表面混合

OpenGL 表面通常呈现为不透明。因此，alpha 值为 0.0 的像素的背景颜色是表面背景颜色。如果将表面不透明度参数的值设置为 0，则表面的内容将与 OpenGL 表面后面的表面的内容混合。此操作



相当于OpenGL混合，其中源贡献与源alpha成正比，背景贡献与1减去源alpha成正比。值为1表示表面不透明（默认值）；0表示完全透明。

可以使用以下常量来指定正在设置表面不透明度值：

- 对于 Cocoa，使用 NSOpenGLContextSurfaceOpacity。
- 如果使用 CGL API，请使用 kCGLPSSurfaceOpacity，如清单 6-3 所示。

## 清单 6-3 使用 CGL 设置表面不透明度

```
GLint opaque = 0;
// ctx must be a valid context
CGLSetParameter (ctx, kCGLPSSurfaceOpacity, &opaque);
```

## 表面绘制顺序 指定 OpenGL 表面相对于窗口的位置

值为 1 表示位置在窗口之上；值为 -1 指定位置在窗口之下。当存在重叠视图时，将顺序设置为 -1 会导致 OpenGL 在下方绘制，设置为 1 会导致 OpenGL 在上方绘制。此参数对于在 OpenGL 视图之上绘制用户界面控件很有用。

可以使用以下常量来指定正在设置表面绘制顺序值：

- 对于 Cocoa，使用 NSOpenGLContextSurfaceOrder。
- 如果使用 CGL API，请使用 kCGLPSSurfaceOrder，如清单 6-4 所示。

## 清单 6-4 使用 CGL 设置表面绘制顺序

```
GLint order = -1; // below window
// ctx must be a valid context
CGLSetParameter (ctx, kCGLPSSurfaceOrder, &order);
```

## 确定顶点和片段处理是否在 GPU 上进行

CGL 提供两个参数用于检查系统是否使用 GPU 进行处理：kCGLPGPUVertexProcessing 和 kCGLPGPUFragmentProcessing。要检查顶点处理，请将顶点常量传递给 CGLGetParameter 函数。要检查片段处理，请将片段常量传递给 CGLGetParameter。清单 6-5 演示了如何使用这些参数。

> **重要**：虽然可以随时执行这些查询，但请记住，此类查询会强制进行内部状态验证，这可能会影响性能。为获得最佳性能，请不要在绘制循环中使用这些查询。相反，应在初始化或上下文设置时执行一次查询，以确定 OpenGL 是使用 CPU 还是 GPU 进行处理，然后在绘制循环中相应地操作。

## 清单 6-5 使用 CGL 检查 GPU 是否正在处理顶点和片段

```
BOOL gpuProcessing;
GLint fragmentGPUProcessing, vertexGPUProcessing;
CGLGetParameter(CGLGetCurrentContext(), kCGLPGPUFragmentProcessing,
&fragmentGPUProcessing);
CGLGetParameter(CGLGetCurrentContext(), kCGLPGPUVertexProcessing,
&vertexGPUProcessing);
gpuProcessing = (fragmentGPUProcessing && vertexGPUProcessing) ? YES : NO;
```

## 控制后缓冲区大小

通常，后缓冲区的大小与其绘制所在的窗口或视图相同，并且会随窗口或视图大小的变化而改变。对于大小为 720x480 像素的窗口，OpenGL 后缓冲区的大小会相应匹配。例如，如果窗口增大到 1024x768 像素，则后缓冲区也会随之调整大小。如果不希望出现此行为，请使用后缓冲区大小控制参数。

使用此参数可固定后缓冲区的大小，并允许系统在将数据移动到可变大小缓冲区时自动缩放图像（参见图 6-1）。无论图像是否调整大小以在屏幕上显示得更大，后缓冲区的大小都保持固定在您设置的大小。

可以使用以下常量来指定正在设置表面支持大小：

- 如果使用 CGL API，请使用 kCGLPSSurfaceBackingSize，如清单 6-6 所示。

## 清单 6-6 使用 CGL 设置后缓冲区大小控制

```
GLint dim[2] = {720, 480};
// ctx must be a valid context
CGLSetParameter(ctx, kCGLPSSurfaceBackingSize, dim);
CGLEnable (ctx, kCGLCESurfaceBackingSize);
```

## 图 6-1 固定大小的后缓冲区和可变大小的前缓冲区

![](img/ba609b5db0c9a3d72a83f052078e6400_68_0.png)

## 共享渲染上下文资源

渲染上下文不拥有附加到其上的绘图对象，因此留出了共享的选项。渲染上下文可以共享资源，并可以附加到同一可绘制对象（参见图 6-2（第 69 页））或不同的可绘制对象（参见图 6-3（第 70 页））。您在创建渲染上下文时设置上下文共享——无论是与多个可绘制对象还是与另一个上下文共享。

上下文可以通过在上下文创建时指示共享上下文来共享对象资源及其关联的对象状态。共享上下文会共享在启动共享之前和之后创建的所有纹理对象、显示列表、顶点程序、片段程序和缓冲区对象。对象的状态也会共享，但其他上下文状态除外，例如当前颜色、纹理坐标设置、矩阵和光照设置、光栅化状态以及纹理环境设置。您需要根据需要复制上下文状态更改，但只需设置单个对象一次。

## 图 6-2 附加到同一可绘制对象的共享上下文

![](img/ba609b5db0c9a3d72a83f052078e6400_68_1.png)

创建 OpenGL 上下文时，可以指定另一个要共享其对象资源的上下文。所有共享都是对等的。共享资源是引用计数的，因此会一直保留直到显式释放或最后一个共享上下文资源被释放。

并非每个上下文都可以与每个其他上下文共享。两个上下文必须共享相同的 OpenGL 配置文件。还必须确保两个上下文共享相同的渲染器集。可以通过确保每个上下文使用相同的虚拟屏幕列表来满足这些要求，使用以下任一技术：

- 使用相同的像素格式对象创建要共享的所有渲染上下文。
- 使用属性创建像素格式对象，以将选择范围缩小到单个显示器。此做法可确保每个像素格式对象的虚拟屏幕相同。

## 图 6-3 共享上下文和多个可绘制对象

![](img/ba609b5db0c9a3d72a83f052078e6400_69_0.png)

设置共享渲染上下文非常简单。每个 Apple 特定的 OpenGL API 都在其上下文创建例程中提供带有指定要共享的上下文选项的函数：

- 对于 NSOpenGLContext 类的 initWithFormat:shareContext: 方法，请使用 share 参数。参见清单 6-7（第 70 页）。
- 对于函数 CGLCreateContext，请使用 share 参数。参见清单 6-8（第 71 页）。

清单 6-7 通过为每个共享上下文使用相同的像素格式对象来确保相同的虚拟屏幕列表。

## 清单 6-7 设置用于共享的 NSOpenGLContext 对象

```
#import <Cocoa/Cocoa.h>
+ (NSOpenGLPixelFormat*)defaultPixelFormat
{
    NSOpenGLPixelFormatAttribute attributes [] = {
        NSOpenGLPFADoubleBuffer,
        NSOpenGLPFAClosestPixelFormat,
        (NSOpenGLPixelFormatAttribute)nil };
    return [[[NSOpenGLPixelFormat *]alloc
        initWithAttributes:attributes] autorelease];
}
- (NSOpenGLContext*)openGLContextWithShareContext:(NSOpenGLContext*)context
{
    if ( _openGLContext == NULL ) {
        _openGLContext = [[NSOpenGLContext alloc]
            initWithFormat:[self class] defaultPixelFormat]
        shareContext:context];
    }
}
[_openGLContext makeCurrentContext];
[self prepareOpenGL];
}
return _openGLContext;
}
- (void)prepareOpenGL
{
// Your code here to initialize the OpenGL state
}
```

清单 6-8 通过为每个共享上下文使用相同的像素格式对象来确保相同的虚拟屏幕列表。

## 清单 6-8 设置用于共享的 CGL 上下文

```
#include <OpenGL/OpenGL.h>

CGLPixelFormatAttribute attrib[] = {kCGLPFADoubleBuffer, 0};
CGLPixelFormatObj pixelFormat = NULL;
GLint numPixelFormats = 0;
CGLContextObj cglContext1 = NULL;
CGLContextObj cglContext2 = NULL;
CGLChoosePixelFormat (attrib, &pixelFormat, &numPixelFormats);
CGLCreateContext(pixelFormat, NULL, &cglContext1);
CGLCreateContext(pixelFormat, cglContext1, &cglContext2);
```





## 确定渲染器支持的 OpenGL 功能

使用 OpenGL 的好处之一是它具有可扩展性。扩展通常由一个或多个供应商引入，随后由 OpenGL 工作组接受。有些扩展会从供应商特定的扩展提升为多个供应商共享的扩展，有时甚至会被纳入核心 OpenGL API。扩展使 OpenGL 能够拥抱创新，但要求你验证想要使用的 OpenGL 功能是否可用。

由于扩展可以在供应商级别引入，多个扩展可以提供相同的基本功能。也可能存在功能与供应商特定扩展相似的 ARB 批准扩展。当同一渲染器同时提供这两者时，你的应用程序应优先选择核心功能或 ARB 批准的扩展，而非特定于某个供应商的扩展。这样可以更轻松地透明支持其他供应商的新渲染器。

当特定功能被广泛采用时，ARB 可以将其移入核心 OpenGL API。因此，你想要使用的功能可能作为扩展、作为核心 API 的一部分，或两者兼有。例如，合并纹理环境的功能通过 GL_ARB_texture_env_combine 和 GL_EXT_texture_env_combine 扩展支持，它也是核心 OpenGL 1.3 API 的一部分。虽然每个功能相似，但它们使用不同的语法。你可能需要在多个位置（核心 OpenGL API 或扩展字符串）中检查，以确定特定渲染器是否支持你想要使用的功能。

## 检测功能

OpenGL 有两种命令——属于核心 API 的命令和属于 OpenGL 扩展的命令。你的应用程序首先需要检查核心 OpenGL API 的版本，然后检查可用的扩展。请记住，OpenGL 功能是按渲染器提供的。例如，软件渲染器可能不支持雾效，即使同一系统上由硬件供应商实现的 OpenGL 扩展中提供了雾效。因此，按渲染器检查功能非常重要。

无论检查什么功能，方法都是一样的。你需要两次调用 OpenGL 函数 glGetString。第一次传递 GL_VERSION 常量。该函数返回一个指定 OpenGL 版本的字符串。第二次，传递 GL_EXTENSIONS 常量。该函数返回一个指向扩展名称字符串的指针。扩展名称字符串是当前渲染器支持的 OpenGL 扩展的空格分隔列表。这个字符串可能相当长，因此不要为 glGetString 函数的返回值分配固定长度的字符串。使用指针并就地计算该字符串。

将扩展名称字符串连同你想要检查的扩展名称一起传递给函数 glCheckExtension。glCheckExtension 函数返回一个布尔值，指示该扩展是否可用于当前渲染器。

如果扩展成为核心 OpenGL API 的一部分，OpenGL 将继续导出提升扩展的名称字符串。它还将继续支持在早期版本的 Mac OS X 中导出的任何扩展的先前版本。由于扩展通常不会被移除，你今天用来检查功能的方法在未来版本的 Mac OS X 中仍然有效。

检查功能虽然相当简单，但涉及编写大量代码。检查 OpenGL 功能的最佳方法是实现一个功能检查函数，在程序启动时以及每次渲染器更改时调用它。清单 7-1 显示了一段检查几个扩展的代码片段。每行代码的详细说明将在清单之后给出。

## 清单 7-1 检查 OpenGL 功能

```
GLint maxRectTextureSize;
GLint myMaxTextureUnits;
GLint myMaxTextureSize;
const GLubyte *strVersion;
const GLubyte *strExt;
float myGLVersion;
GLboolean isVAO, isTexLOD, isColorTable, isFence, isShade,
    isTextureRectangle;
strVersion = glGetString (GL_VERSION);
sscanf((char *)strVersion, "%f", &myGLVersion);
strExt = glGetString (GL_EXTENSIONS); // 1
glGetIntegerv(GL_MAX_TEXTURE_UNITS, &myMaxTextureUnits); // 2
glGetIntegerv(GL_MAX_TEXTURE_SIZE, &myMaxTextureSize); // 3
glGetIntegerv(GL_MAX_TEXTURE_SIZE, &myMaxTextureSize); // 4
isVAO =
    glCheckExtension ((const GLubyte*)"GL_APPLE_vertex_array_object",strExt); // 5
isFence = glCheckExtension ((const GLubyte*)"GL_APPLE_fence", strExt); // 6
isShade =
    glCheckExtension ((const GLubyte*)"GL_ARB_shading_language_100", strExt); // 7
isColorTable =
    glCheckExtension ((const GLubyte*)"GL_SGI_color_table", strExt) ||
    glCheckExtension ((const GLubyte*)"GL_ARB_Imaging", strExt); // 8
isTexLOD =
    glCheckExtension ((const GLubyte*)"GL_SGIS_texture_lod", strExt) ||
    (myGLVersion >= 1.2); // 9
isTextureRectangle = glCheckExtension ((const GLubyte*)
    "GL_EXT_texture_rectangle", strExt);
if (isTextureRectangle)
    glGetIntegerv (GL_MAX_RECTANGLE_TEXTURE_SIZE_EXT, &maxRectTextureSize);
else
    maxRectTextureSize = 0; // 10
```

代码的作用如下：

- 1. 获取指定 OpenGL 版本的字符串。
- 2. 获取扩展名称字符串。
- 3. 调用 OpenGL 函数 glGetIntegerv 获取传递给它的属性值，在此例中为最大纹理单元数量。
- 4. 获取最大纹理大小。
- 5. 检查是否支持顶点数组对象。
- 6. 检查 Apple 围栏扩展。
- 7. 检查是否支持 OpenGL 着色语言 1.0 版本。
- 8. 检查 RGBA 格式颜色查找表支持。在此例中，代码需要检查供应商特定字符串和 ARB 字符串。如果其中任何一个存在，则该功能受支持。
- 9. 检查与纹理细节级别参数（LOD）相关的扩展。在此例中，代码需要检查供应商特定字符串和 OpenGL 版本。如果供应商字符串存在或 OpenGL 版本大于或等于 1.2，则该功能受支持。
- 10. 获取矩形纹理的 OpenGL 限制。对于某些扩展（例如矩形纹理扩展），仅检查功能是否受支持可能不够。你可能还需要检查限制。你可以使用 glGetIntegerv 和相关函数（glGetBooleanv、glGetDoublev、glGetFloatv）来获取各种参数值。

你可以扩展此示例，为你的应用程序创建一个全面的功能检查例程。有关更多详细信息，请参阅 Cocoa OpenGL 示例应用程序中的 GLCheck.c 文件。

清单 7-2 中的代码展示了查询当前渲染器的一种方法。它使用可以从 Cocoa 应用程序调用的 CGL API。实际上，你需要遍历所有显示器以及每个显示器上的所有渲染器，才能了解特定系统上可用的 OpenGL 功能的真实情况。你还需要在显示器列表或显示器配置发生变化时更新功能快照。

## 清单 7-2 设置有效的渲染上下文以获取渲染器功能信息

```
#include <OpenGL/OpenGL.h>
#include <ApplicationServices/ApplicationServices.h>
CGDirectDisplayID display = CGMainDisplayID (); // 1
CGOpenGLDisplayMask myDisplayMask = CGDisplayIDToOpenGLDisplayMask (display); // 2
{ // Check capabilities of display represented by display mask
CGLPixelFormatAttribute attribs[] = { kCGLPFAOpenGLProfile,
myDisplayMask,
0}; // 3
CGLPixelFormatObj pixelFormat = NULL;
GLint numPixelFormats = 0;
CGLContextObj myCGLContext = 0;
CGLContextObj cur_ctx = CGLGetCurrentContext (); // 4
CGLChoosePixelFormat (attribs, &pixelFormat, &numPixelFormats); // 5
if (pixelFormat) {
CGLCreateContext (pixelFormat, NULL, &myCGLContext); // 6
CGLDestroyPixelFormat (pixelFormat); // 7
CGLSetCurrentContext (myCGLContext); // 8
if (myCGLContext) {
// Check for capabilities and functionality here
} // 9
CGLDestroyContext (myCGLContext);
CGLSetCurrentContext (cur_ctx); // 10
}
```





代码的作用如下：

- 1. 获取主显示器的显示 ID。
- 2. 将显示 ID 映射到 OpenGL 掩码。
- 3. 使用显示掩码属性和掩码值填充像素格式属性数组。
- 4. 保存当前上下文，以便稍后恢复。
- 5. 获取显示器的像素格式对象。numPixelFormats 参数指定像素格式对象中列出了多少个像素格式。
- 6. 基于像素格式对象提供的列表中的第一个像素格式创建上下文。只有一个渲染器会与此上下文关联。
    - 在您的应用程序中，您需要遍历此显示器的所有像素格式。
- 7. 当不再需要像素格式对象时将其销毁。
- 8. 将当前上下文设置为新创建的单渲染器上下文。现在您可以检查当前渲染器支持的功能了。有关功能检查代码示例，请参见清单 7-1（第 74 页）。
- 9. 由于不再需要该上下文，因此将其销毁。
- 10. 将先前保存的上下文恢复为当前上下文，从而确保不会干扰用户。

## 检查功能的代码准则

本节中的准则可确保您的功能检查代码既全面又高效。

- 不要依赖头文件中的内容。头文件中的函数声明并不能确保当前渲染器支持某项功能。链接到导出函数的桩库也不能。
- 在检查渲染器的功能之前，请确保渲染器已附加到有效的渲染上下文。
- 在发出 OpenGL 命令之前，请先检查当前渲染器的 API 版本或扩展名称字符串。
- 每个渲染器只检查一次。在确定当前渲染器支持某个 OpenGL 命令后，您无需再次为该渲染器检查该功能。
- 请确保您了解某项功能是作为核心 OpenGL API 的一部分使用，还是作为扩展使用。当某项功能既作为核心 OpenGL API 的一部分实现，又作为扩展实现时，它使用不同的常量和函数名称。

## OpenGL 渲染器实现相关值

OpenGL 规范定义了实现相关值，用于定义 OpenGL 实现所能达到的极限。例如，纹理的最大尺寸和纹理单元的数量都是应用程序应检查的实现相关值。这些值中的每一个都提供了所有符合规范的 OpenGL 实现都应支持的最小值。如果您的应用程序用量超过这些最小值，则必须先检查限制，如果实现无法提供所需的限制，则应优雅地失败。您的应用程序可能需要加载更小的纹理、禁用渲染功能或选择不同的实现。

尽管规范提供了这些限制的综合列表，但在大多数 OpenGL 应用程序中，有几个限制尤为突出。表 7-1 列出了如果应用程序需要超过规范中的最小值，则应测试的值。

| | |
| - | - |
| 纹理的最大尺寸 | GL_MAX_TEXTURE_SIZE |
| 深度缓冲区平面数 | GL_DEPTH_BITS |
| 模板缓冲区平面数 | GL_STENCIL_BITS |

对着色器大小和复杂度的限制是您需要测试的关键领域。所有图形硬件都支持有限的内存来将属性传递到顶点着色器和片元着色器。您的应用程序必须将其用量保持在规范定义的最小值以下，或者检查表 7-2 中记录的着色器限制，并选择在限制范围内的着色器。

| | |
| - | - |
| 顶点属性的最大数量 | GL_MAX_VERTEX_ATTRIBS |
| 统一顶点向量的最大数量 | GL_MAX_VERTEX_UNIFORM_COMPONENTS |
| 统一片元向量的最大数量 | GL_MAX_FRAGMENT_UNIFORM_COMPONENTS |
| 变化向量的最大数量 | GL_MAX_VARYING_FLOATS |
| 顶点着色器可用的纹理单元的最大数量 | GL_MAX_VERTEX_TEXTURE_IMAGE_UNITS |
| 片元着色器可用的纹理单元的最大数量 | GL_MAX_TEXTURE_IMAGE_UNITS |

# 第 7 章

## 确定渲染器支持的 OpenGL 功能

## OpenGL 应用程序设计策略

OpenGL 在大型数据集上执行许多复杂操作——变换、光照、裁剪、纹理、环境效果等等。您的数据大小以及对其执行的计算复杂度会影响性能，使您出色的 3D 图形无法如您所愿般光彩夺目。无论您的应用程序是使用 OpenGL 向用户提供身临其境的实时图像的游戏，还是更关注图像质量的图像处理应用程序，都请使用本章中的信息来帮助您设计应用程序。

## 可视化 OpenGL

可视化 OpenGL 最常见的方式是将其视为图形管道，如图 8-1（第 80 页）所示。您的应用程序将顶点和图像数据、配置和状态更改以及渲染命令发送到 OpenGL。顶点会被处理、组装成图元，并光栅化为片元。每个片元都会被计算并合并到帧缓冲区中。管道模型有助于确定您的应用程序必须执行哪些工作才能生成所需的结果。OpenGL 允许您通过自定义着色器程序或通过 OpenGL 函数调用配置固定功能管道来自定义图形管道的每个阶段。

在大多数实现中，每个管道阶段可以与其他阶段并行工作。这是一个关键点。如果任何一个管道阶段执行的工作过多，其他阶段就会空闲等待其完成。您的设计应将每个管道阶段执行的工作与渲染器的能力相平衡。在调整应用程序性能时，第一步通常是确定应用程序在哪个阶段出现瓶颈以及原因。

![](img/ba609b5db0c9a3d72a83f052078e6400_79_0.png)

可视化 OpenGL 的另一种方式是将其视为客户端-服务器架构，如图 8-2（第 81 页）所示，OpenGL 状态更改、纹理和顶点数据以及渲染命令都必须从应用程序传输到 OpenGL 客户端。客户端会转换这些项目，使图形硬件能够理解它们，然后将其转发到 GPU。这些转换不仅会增加开销，而且 CPU 与图形硬件之间的带宽通常也低于系统的其他部分。

要实现出色的性能，应用程序必须减少对 OpenGL 的调用频率，最大限度地降低转换开销，并仔细管理应用程序与图形硬件之间的数据流。例如，OpenGL 提供了一些机制，允许将某些类型的数据缓存在专用图形内存中。在图形内存中缓存可重用数据可减少向图形硬件传输数据的开销。

## 图 8-2 OpenGL 客户端-服务器架构

![](img/ba609b5db0c9a3d72a83f052078e6400_80_0.png)

## 设计高性能 OpenGL 应用程序

总结一下，设计良好的 OpenGL 应用程序需要：

- 利用 OpenGL 管道中的并行性。
- 管理应用程序与图形硬件之间的数据流。

图 8-3 显示了使用 OpenGL 向显示器执行动画的应用程序的建议流程。

## 图 8-3 管理资源的应用程序模型

![](img/ba609b5db0c9a3d72a83f052078e6400_81_0.png)

当应用程序启动时，它会创建并初始化打算在渲染器中使用的任何静态资源，并尽可能将这些资源封装到 OpenGL 对象中。目标是创建在应用程序运行期间可以保持不变的任何对象。这以增加初始化时间来换取更好的渲染性能。理想情况下，复杂的命令或状态更改批次应替换为可以通过单个函数调用切换的 OpenGL 对象。例如，配置固定功能管道可能需要几十个函数调用。将其替换为在初始化时编译的图形着色器，您就可以通过单个函数调用切换到不同的程序。特别是，创建或修改成本高昂的 OpenGL 对象应创建为静态对象。

渲染循环处理您打算渲染到 OpenGL 上下文的所有项目，然后交换缓冲区以向用户显示结果。在动画场景中，某些数据需要每帧更新。在图 8-3 所示的内部渲染循环中，应用程序在更新渲染资源（在此过程中可能会创建或修改 OpenGL 对象）和提交使用这些资源的渲染命令之间交替进行。这个内部循环的目标是平衡工作负载，使 CPU 和 GPU 并行工作，而不会因同时使用相同资源而相互阻塞。

内部循环的一个目标是避免将数据从图形处理器复制回 CPU。需要 CPU 从图形硬件读取结果的操作有时是必要的，但一般来说，读取结果应谨慎使用。如果这些结果也用于渲染当前帧（如中间渲染循环所示），这可能会非常慢。将数据从 GPU 复制到 CPU 通常需要先前提交的某些或所有绘图命令已完成。

应用程序提交帧中所需的所有绘图命令后，会将结果呈现到屏幕上。或者，非交互式应用程序可能会将最终图像读回 CPU，但这也比将结果呈现到屏幕上要慢。此步骤仅应针对必须读回应用程序的结果执行。例如，您可能会将后台缓冲区中的图像复制到磁盘以保存。





最后，当您的应用程序准备关闭时，它会删除静态资源和动态资源，以便为其他应用程序腾出更多硬件资源。如果您的应用程序被移至后台，将资源释放给其他应用程序也是良好的做法。

要总结这种设计的重要特征：

- 尽可能创建静态资源。
- 内部渲染循环在修改动态资源和提交渲染命令之间交替进行。此循环中应包含足够的工作量，以便当应用程序需要读取或写入任何OpenGL对象时，图形处理器已完成处理任何使用过该对象的命令。
- 避免将中间渲染结果读取到应用程序中。

本章其余部分提供了实现此渲染循环功能的有用OpenGL编程技术。后续章节演示了如何将这些通用技术应用于OpenGL编程的特定领域。

- “仅在数据更改时更新OpenGL内容”（第83页）
- “避免同步和刷新操作”（第85页）
- “允许OpenGL管理您的资源”（第88页）
- “使用最佳数据类型和格式”（第90页）
- “使用双缓冲避免资源冲突”（第88页）
- “注意OpenGL状态变量”（第90页）
- “使用OpenGL宏”（第91页）
- “使用OpenGL对象替代状态更改”（第90页）

## 仅在数据更改时更新 OpenGL 内容

当数据未更改时，OpenGL应用程序应避免重新计算场景。这在便携设备上至关重要，因为节电对于最大化电池寿命至关重要。您可以遵循几条简单的准则，确保应用程序仅在必要时进行绘制：

- 如果您的应用程序正在渲染动画，请使用Core Video显示链接来驱动动画循环。清单8-1（第84页）提供了代码，可在需要显示新帧时通知您的应用程序。此代码还将图像更新与显示器的刷新率同步。有关更多信息，请参阅“与屏幕刷新率同步”（第85页）。
- 如果您的应用程序不为其OpenGL内容制作动画，则应允许系统调节绘制。例如，在Cocoa中，当数据更改时调用setNeedsDisplay:方法。

如果您的应用程序不使用Core Video显示链接，您仍应仅在必要时推进动画。要确定何时绘制动画的下一帧，请计算当前时间与上一帧开始时间之间的差值。使用该差值来确定推进动画的幅度。您可以使用Core Foundation函数CFAbsoluteTimeGetCurrent来获取当前时间。

## 清单 8-1 设置Core Video显示链接

```
@interface MyView : NSOpenGLView
{
    CVDisplayLinkRef displayLink; //display link for managing rendering thread
}
@end

- (void)prepareOpenGL
{
    // Synchronize buffer swaps with vertical refresh rate
    GLint swapInt = 1;
    [[self openGLContext] setValues:&swapInt forParameter:NSOpenGLCPSwapInterval];

    // Create a display link capable of being used with all active displays
    CVDisplayLinkCreateWithActiveCGDisplays(&displayLink);

    // Set the renderer output callback function
    CVDisplayLinkSetOutputCallback(displayLink, &MyDisplayLinkCallback, self);

    // Set the display link for the current renderer
    CGContextObj cglContext = [(self openGLContext) CGLContextObj];
    CGLPixelFormatObj cglPixelFormat = [[self pixelFormat] CGLPixelFormatObj];
    CVDisplayLinkSetCurrentCGDisplayFromOpenGLContext(displayLink, cglContext,
    cglPixelFormat);

    // Activate the display link
    CVDisplayLinkStart(displayLink);
}

// This is the renderer output callback function
static CVReturn MyDisplayLinkCallback(CVDisplayLinkRef displayLink, const
CVTimeStamp* now, const CVTimeStamp* outputTime,
CVOptionFlags flagsIn, CVOptionFlags* flagsOut, void* displayLinkContext)
{
    CVReturn result = [(MyView*)displayLinkContext getFrameForTime:outputTime];
    return result;
}

- (CVReturn)getFrameForTime:(const CVTimeStamp*)outputTime
{
    // Add your drawing codes here

    return kCVReturnSuccess;
}

- (void)dealloc
{
    // Release the display link
    CVDisplayLinkRelease(displayLink);
    [super dealloc];
}
```

## 与屏幕刷新率同步

撕裂是一种视觉异常，当当前帧的一部分在当前帧在屏幕上完全渲染之前覆盖了帧缓冲区中的上一帧数据时就会发生。为避免撕裂，应用程序使用双缓冲上下文，并将缓冲区交换与屏幕刷新率（有时称为VBL、垂直消隐或vsynch）同步，以消除帧撕裂。

> **注意：** 开发期间，最好禁用同步，以便您可以更准确地对应用程序进行基准测试。准备部署应用程序时启用同步。

显示器的刷新率限制了屏幕刷新的频率。屏幕可以以整数倍数的速率刷新。例如，刷新率为60 Hz的CRT显示器可以支持60 Hz、30 Hz、20 Hz和15 Hz的屏幕刷新率。LCD显示器在CRT意义上没有垂直回扫，通常被认为具有固定的60 Hz刷新率。

在您告诉上下文交换缓冲区后，OpenGL必须推迟该交换之后的任何渲染命令，直到缓冲区成功交换为止。在等待期间尝试绘制到屏幕的应用程序会浪费时间，这些时间本可用于执行其他绘制操作或节省电池寿命并尽量减少风扇运行。

清单8-2展示了NSOpenGLView对象如何与屏幕刷新率同步；如果您的应用程序使用CGL上下文，可以采用类似的方法。它假设您已将上下文设置为双缓冲。交换间隔只能设置为0或1。如果交换间隔设置为1，则仅在垂直回扫期间交换缓冲区。

## 清单 8-2 设置同步

```
GLint swapInterval = 1;
[[self openGLContext] setValues:&swapInterval forParameter:NSOpenGLCPSwapInterval];
```

## 避免同步和刷新操作

OpenGL不需要立即执行大多数命令。通常，它们会被排队到命令缓冲区中，并在稍后由硬件读取和执行。通常，OpenGL会等到应用程序排队了大量命令后才将缓冲区发送到硬件——允许图形硬件批量执行命令通常更高效。但是，某些OpenGL函数必须立即刷新缓冲区。其他函数不仅刷新缓冲区，而且还会阻塞，直到先前提交的命令完成后才将控制权返回给应用程序。您的应用程序应仅在必要时才使用刷新和同步命令。过度使用刷新或同步命令会增加等待硬件完成渲染的额外停顿。在单缓冲上下文中，刷新还可能导致视觉异常，例如闪烁或撕裂。

以下情况需要OpenGL将命令缓冲区提交给硬件执行。

- 函数glFlush等待命令提交，但不等待命令执行完成。
- 函数glFinish等待所有先前提交的命令执行完成。
- 检索OpenGL状态的函数（例如glGetError），也会等待提交的命令完成。
- 缓冲区交换例程（NSOpenGLContext类的flushBuffer方法或CGLFlushDrawable函数）会隐式调用glFlush。请注意，使用NSOpenGLContext类或CGL API时，术语flush实际上是指缓冲区交换操作。对于单缓冲上下文，glFlush和glFinish等同于交换操作，因为所有渲染都直接在前缓冲区中进行。
- 命令缓冲区已满。

## 有效使用 glFlush

大多数情况下，您不需要调用glFlush将图像数据移动到屏幕上。只有少数几种情况需要您调用glFlush函数：

- 如果您的应用程序提交使用特定OpenGL对象的渲染命令，并且打算在不久的将来修改该对象。如果您尝试修改具有未完成绘制命令的OpenGL对象，您的应用程序可能被迫等待这些命令完成。在这种情况下，调用glFlush可确保硬件立即开始处理命令。刷新命令缓冲区后，您的应用程序应执行不需要该资源的工作。它可以执行其他工作（甚至修改其他OpenGL对象）。
- 您的应用程序需要更改与渲染上下文关联的可绘制对象。在切换到另一个可绘制对象之前，必须调用glFlush以确保先前可绘制对象的命令队列中写入的所有命令都已提交。
- 当两个上下文共享一个OpenGL对象时。提交任何OpenGL命令后，在切换到另一个上下文之前调用glFlush。
- 为在多个线程之间保持绘制同步并防止命令缓冲区损坏，每个线程应提交其渲染命令，然后调用glFlush。

## 避免查询 OpenGL 状态

调用glGet*()（包括glGetError()）可能要求OpenGL在检索任何状态变量之前先执行先前的命令。这种同步迫使图形硬件与CPU同步运行，减少了并行化的机会。

您的应用程序应保留需要查询的任何OpenGL状态的副本，并在更改状态时维护这些副本。

发生错误时，OpenGL会设置一个错误标志，您可以使用函数glGetError来检索它。在开发期间，您的代码包含错误检查例程至关重要，不仅适用于标准OpenGL调用，也适用于CGL API提供的Apple特定函数。如果您正在开发性能关键型应用程序，仅在调试阶段检索错误信息。在发布版本中过度调用glGetError会降低性能。





## 使用围栏实现更精细的同步

避免在应用程序中使用 glFinish，因为它会在将控制权返回给应用程序之前，一直等待所有先前提交的命令完成。相反，你应该使用围栏扩展（APPLE_fence）。创建此扩展的目的是提供 glFinish 未提供的粒度级别。围栏是一种用于标记命令流中当前点的令牌。正确使用时，它允许你确保特定的一系列命令已完成。当 CPU 和 GPU 使用相同资源时，围栏有助于协调两者之间的活动。

按照以下步骤设置和使用围栏：

- 1. 在初始化时，通过调用函数 glGenFencesAPPLE 创建围栏对象。
  ```
  GLint myFence;
  glGenFencesAPPLE(1, &myFence);
  ```
- 2. 调用必须在围栏之前完成的 OpenGL 函数。
- 3. 通过调用函数 glSetFenceAPPLE 设置围栏。此函数将令牌插入命令流，并将围栏状态设置为 false。
  ```
  void glSetFenceAPPLE(GLuint fence);
  ```
- fence 指定要插入的令牌。例如：
  ```
  glSetFenceAPPLE(myFence);
  ```
- 4. 调用 glFlush 强制将命令发送到硬件。此步骤为可选，但建议执行，以确保硬件开始处理 OpenGL 命令。
- 5. 在应用程序中执行其他工作。
- 6. 通过调用函数 glFinishFenceAPPLE 等待围栏之前发出的所有 OpenGL 命令完成。
  ```
  glFinishFenceAPPLE(myFence);
  ```
- 作为调用 glFinishFenceAPPLE 的替代方案，你可以调用 glTestFenceAPPLE 来确定是否已到达围栏。测试围栏的优势在于，你的应用程序不会阻塞等待围栏完成。如果应用程序可以在等待围栏触发的同时继续处理其他工作，这很有用。
  ```
  glTestFenceAPPLE(myFence);
  ```
- 7. 当应用程序不再需要围栏时，通过调用函数 glDeleteFencesAPPLE 将其删除。
  ```
  glDeleteFencesAPPLE(1, &myFence);
  ```

在命令流中确定插入围栏的位置是一门艺术。如果为太少的绘制命令插入围栏，则应用程序可能会在等待绘制完成时停滞。你希望设置围栏，使应用程序尽可能异步运行且不停滞。

围栏扩展还允许你同步顶点数组和纹理等对象的缓冲区更新。为此，你需要调用函数 glFinishObjectAPPLE，并提供对象名称和令牌。

有关此扩展的详细信息，请参阅 Apple 围栏扩展的 OpenGL 规范。

## 允许 OpenGL 管理你的资源

OpenGL 允许多种数据类型在 OpenGL 内持久存储。创建 OpenGL 对象来存储顶点、纹理或其他形式的数据，可让 OpenGL 减少转换数据并将其发送到图形处理器的开销。如果数据的使用频率高于修改频率，OpenGL 可以显著提高应用程序的性能。

OpenGL 允许你的应用程序提示其打算如何使用数据。这些提示使 OpenGL 能够就如何处理数据做出明智的选择。例如，静态数据可能会放置在直接连接到图形处理器的高速图形内存中。经常更改的数据可能会保留在主内存中，并通过 DMA 由图形硬件访问。

## 使用双缓冲避免资源冲突

当你的应用程序和 OpenGL 同时想要访问资源时，就会发生资源冲突。当一个参与者尝试修改另一个参与者正在使用的 OpenGL 对象时，会出现以下两种问题之一：

- 想要修改对象的参与者会阻塞，直到该对象不再被使用。然后，在修改完成之前，另一个参与者不得读取或写入该对象。这是安全的，但这可能是应用程序中的隐藏瓶颈。
- 某些扩展允许 OpenGL 访问应用程序可同时访问的应用程序内存。在这种情况下，两个参与者之间的同步由应用程序自行管理。你的应用程序调用 glFlush 来强制 OpenGL 执行命令，并使用围栏或 glFinish 来确保没有访问该内存的命令处于挂起状态。

无论你的应用程序依赖 OpenGL 来同步对资源的访问，还是手动同步访问，资源竞争都会迫使其中一个参与者等待，而不是允许两者并行执行。图 8-4 演示了此问题。顶点数据只有一个缓冲区，应用程序和 OpenGL 都想使用它，因此应用程序必须等到 GPU 完成命令处理后才能修改数据。

### 图 8-4 单缓冲顶点数组数据

![](img/ba609b5db0c9a3d72a83f052078e6400_88_0.png)

要解决此问题，你的应用程序可以用其他处理（甚至不需要相关对象的其他 OpenGL 处理）来填充这段空闲时间。如果需要处理更多 OpenGL 命令，解决方案是创建两个相同类型的资源，并让每个参与者访问一个资源。图 8-5 说明了双缓冲方法。当 GPU 在处理一组顶点数组数据时，CPU 正在修改另一组。初始启动后，两个处理单元都不会空闲。此示例使用围栏来确保对每个缓冲区的访问已同步。

### 图 8-5 双缓冲顶点数组数据

![](img/ba609b5db0c9a3d72a83f052078e6400_88_1.png)

双缓冲对大多数应用程序来说已足够，但它要求两个参与者都完成命令处理后才能进行交换。对于传统的生产者-消费者问题，超过两个缓冲区可能会防止参与者阻塞。使用三重缓冲时，生产者和消费者各有一个缓冲区，还有一个空闲缓冲区。如果生产者在消费者完成命令处理之前完成，它会获取空闲缓冲区并继续处理命令。在这种情况下，只有当消费者严重落后时，生产者才会空闲。

## 注意 OpenGL 状态变量

硬件具有一个当前状态，该状态已编译并缓存。切换状态代价高昂，因此最好设计应用程序以尽量减少状态切换。

不要设置已经设置的状态。启用某个功能后，无需再次启用。多次调用启用函数除了浪费时间外，什么也不做，因为 OpenGL 在调用 glEnable 或 glDisable 时不会检查功能的状态。例如，如果多次调用 glEnable(GL_LIGHTING)，OpenGL 不会检查照明状态是否已启用。它只是更新状态值，即使该值与当前值相同。

可以通过使用专用的设置或关闭例程，而不是将此类调用放在绘制循环中，来避免不必要地多次设置状态。设置和关闭例程也适用于打开和关闭实现特定视觉效果的功能——例如，在纹理多边形周围绘制线框轮廓时。

如果正在绘制 2D 图像，请禁用所有无关的状态变量，类似于清单 8-3 中所示的内容。

```
Listing 8-3 Disabling state variables
glDisable(GL_DITHER);
glDisable(GL_ALPHA_TEST);
glDisable(GL_BLEND);
glDisable(GL_STENCIL_TEST);
glDisable(GL_FOG);
glDisable(GL_TEXTURE_2D);
glDisable(GL_DEPTH_TEST);
glPixelZoom(1.0, 1.0);
// Disable other state variables as appropriate.
```

## 使用 OpenGL 对象替代状态更改

“注意 OpenGL 状态变量”（第 90 页）部分建议，减少状态更改的数量可以提高性能。某些 OpenGL 扩展还允许你创建对象，将多个 OpenGL 状态更改收集到一个可通过单个函数调用绑定的对象中。在可用此类技术的地方，建议使用它们。例如，配置固定功能管线需要许多函数调用来更改各个操作器的状态。这不仅会为每个被调用的函数带来开销，而且代码更复杂、更难以管理。相反，请使用着色器。着色器编译后可以产生相同的效果，但只需一次 glUseProgram 调用。

可替代多个状态更改的对象的其他示例包括“顶点数组范围扩展”（第 100 页）和“统一缓冲区”（第 127 页）。

## 使用最佳数据类型和格式

如果不使用图形硬件原生的数据类型和格式，OpenGL 必须将这些数据类型转换为图形硬件可理解的格式。





## 使用 OpenGL 宏

OpenGL 在执行每条命令时都会执行全局上下文和渲染器查找，以确保所有 OpenGL 命令都发送到正确的渲染上下文和渲染器。这些查找会带来显著的开销；调用频率极高的应用程序可能会发现该开销会显著影响性能。Mac OS X 允许您的应用程序使用宏来提供局部上下文变量，并在该变量中缓存当前渲染器。当您的代码每秒进行数百万次函数调用时，使用宏的好处更明显。

在实施此技术之前，请仔细考虑是否可以重新设计您的应用程序以减少函数调用。频繁更改 OpenGL 状态、压入或弹出矩阵，甚至一次提交一个顶点，都是应该用更高效的操作替换的技术示例。

如果您的应用程序从 Cocoa 应用程序使用 CGL，则可以使用 CGL 宏头文件 (CGL/CGLMacro.h)。您必须将局部变量 cgl_ctx 定义为等于当前上下文。清单 8-4 显示了为 CGL API 设置宏使用所需的内容。首先，您需要包含正确的宏头文件。然后，您必须设置当前上下文。

## 清单 8-4 使用 CGL 宏

```c
#include <CGL/CGLMacro.h> // include the header
CGL_MACRO_DECLARE_VARIABLES // set the current context
glBegin (GL_QUADS); // This code now uses the macro
// draw here
glEnd ();
```

## 使用顶点数据的最佳实践

复杂形状和详细的 3D 模型需要大量顶点数据来在 OpenGL 中描述它们。将顶点数据从应用程序移动到图形硬件会带来性能开销，具体取决于数据集的大小，开销可能非常大。

## 图 9-1 顶点数据集可能非常大

![](img/ba609b5db0c9a3d72a83f052078e6400_92_0.png)

使用大顶点数据集的应用程序可以采用“OpenGL 应用程序设计策略”（第 79 页）中描述的一种或多种策略，以优化向 OpenGL 提供顶点数据的方式。本章将通过针对顶点数据的具体技术，进一步阐述这些最佳实践。

## 了解顶点数据如何在 OpenGL 中流动

了解顶点数据如何在 OpenGL 中流动，对于选择处理数据的策略非常重要。顶点数据进入顶点阶段，在那里由内置的固定功能顶点阶段或自定义顶点进行处理。

## 图 9-2 顶点数据路径

![](img/ba609b5db0c9a3d72a83f052078e6400_93_0.png)

图 9-3 更详细地查看了使用即时模式时的顶点数据路径。如果没有任何优化，您的顶点数据可能会在数据路径的各个点被复制。如果您的应用程序使用即时模式分别处理每个顶点，则对 OpenGL 的调用首先会修改当前顶点，每当您的应用程序进行 glVertex* 调用时，该顶点就会被复制到命令缓冲区中。这不仅在复制操作方面代价高昂，而且在指定每个顶点的函数开销方面也代价高昂。

## 图 9-3 即时模式需要复制当前顶点数据

![](img/ba609b5db0c9a3d72a83f052078e6400_93_1.png)

OpenGL 命令 glDrawRangeElements、glDrawElements 和 glDrawArrays 使用极少的子程序调用，从数组数据中渲染多个几何图元。清单 9-1 显示了典型实现。您的应用程序创建一个顶点结构，用于保存每个顶点的所有元素。对于每个元素，您启用客户端数组，并向 OpenGL 提供指针和偏移量，以便它知道如何查找这些元素。

## 清单 9-1 使用 glDrawElements 提交顶点数据。

```c
typedef struct _vertexStruct
{
    GLfloat position[2];
    GLubyte color[4];
} vertexStruct;

void DrawGeometry()
{
   const vertexStruct vertices[] = {...};
   const GLubyte indices[] = {...};

   glEnableClientState(GL_VERTEX_ARRAY);
   glVertexPointer(2, GL_FLOAT, sizeof(vertexStruct), &vertices[0].position);
   glEnableClientState(GL_COLOR_ARRAY);
   glColorPointer(4, GL_UNSIGNED_BYTE, sizeof(vertexStruct), &vertices[0].color);

   glDrawElements(GL_TRIANGLE_STRIP, sizeof(indices)/sizeof(GLubyte),
                  GL_UNSIGNED_BYTE, indices);
}
```

# 第 9 章
## 使用顶点数据的最佳实践

每次调用 glDrawElements 时，OpenGL 必须将所有顶点数据复制到命令缓冲区，随后再将其复制到硬件中。复制开销仍然很高。

## 处理顶点数据的技术

避免不必要的顶点数据复制对于应用程序性能至关重要。本节总结了使用内置功能或 OpenGL 扩展管理顶点数据的常见技术。在使用这些技术之前，您必须确保所需函数可供您的应用程序使用。请参阅“检测功能”（第 73 页）。

- 避免使用 glBegin 和 glEnd 来指定顶点数据。函数和复制开销使得此路径仅适用于非常小的数据集。此外，使用 glBegin 和 glEnd 编写的应用程序无法移植到 iOS 上的 OpenGL ES。

- 为顶点数据提供 OpenGL 数据类型，以最大限度地减少数据类型转换。使用 GLfloat、GLshort 或 GLubyte 数据类型，因为大多数图形处理器都原生处理这些类型。如果使用其他类型，OpenGL 可能需要执行代价高昂的数据转换。

- 管理顶点数据的首选方法是使用顶点缓冲区对象。顶点缓冲区对象是由 OpenGL 拥有的缓冲区，用于保存您的顶点信息。这些缓冲区允许 OpenGL 将顶点数据放置在图形硬件可访问的内存中。有关更多信息，请参阅“顶点缓冲区”（第 96 页）。

- 如果顶点缓冲区对象不可用，您的应用程序可以搜索 GL_APPLE_vertex_array_range 和 APPLE_fence 扩展。顶点数组范围允许您防止 OpenGL 将顶点数据复制到命令缓冲区。相反，您的应用程序必须在 OpenGL 完成绘制命令执行之前避免修改或删除顶点数据。此解决方案需要应用程序投入更多精力，并且与其他平台（包括 iOS）不兼容。有关更多信息，请参阅“顶点数组范围扩展”（第 100 页）。

- 复杂的顶点操作在调用 glDrawElements 之前需要启用和设置许多数组指针。GL_APPLE_vertex_array_object 扩展允许您的应用程序将一组数组指针合并为单个对象。您的应用程序通过绑定单个顶点数组对象来切换多个指针，从而减少更改状态的开销。有关更多信息，请参阅“顶点数组对象”（第 102 页）。

- 使用双缓冲来减少应用程序与 OpenGL 之间的资源竞争。有关更多信息，请参阅“使用双缓冲避免资源冲突”（第 88 页）。

- 如果需要在帧之间计算新的顶点信息，请考虑使用顶点着色器和缓冲区对象来执行和存储计算。

## 顶点缓冲区

顶点缓冲区从 OpenGL 1.5 开始作为核心功能提供，在早期版本的 OpenGL 中则通过顶点缓冲区对象扩展 (`GL_ARB_vertex_buffer_object`) 提供。顶点缓冲区用于提高应用程序中静态或动态顶点数据的吞吐量。

缓冲区对象是 OpenGL 拥有的一块内存。您的应用程序使用 `glBufferData`、`glBufferSubData` 和 `glGetBufferSubData` 等 OpenGL 调用从缓冲区读取或写入缓冲区。您的应用程序还可以获取指向此内存的指针，此操作称为 _映射缓冲区_。OpenGL 防止您的应用程序和其自身同时使用缓冲区中存储的数据。当您的应用程序映射缓冲区或尝试修改它时，OpenGL 可能会阻塞，直到先前的绘制命令完成。

## 使用顶点缓冲区

您可以按照以下步骤设置和使用顶点缓冲区：

- 1. 调用函数 `glGenBuffers` 为缓冲区对象创建新名称。

```c
void glGenBuffers(GLsizei n, GLuint *buffers );
```

`n` 是您希望为其创建标识符的缓冲区数量。

`buffers` 指定用于存储缓冲区名称的内存指针。

- 2. 调用函数 `glBindBuffer` 将未使用的名称绑定到缓冲区对象。此调用后，新创建的缓冲区对象将使用大小为零的内存缓冲区和默认状态进行初始化。（有关默认设置，请参阅 `ARB_vertex_buffer_object` 的 OpenGL 规范。）

```c
void glBindBuffer(GLenum target, GLuint buffer);
```

`target` 必须设置为 `GL_ARRAY_BUFFER`。

`buffer` 指定缓冲区对象的唯一名称。

- 3. 通过调用函数 `glBufferData` 填充缓冲区对象。本质上，此调用将您的数据上传到 GPU。

```c
void glBufferData(GLenum target, GLsizeiptr size,
                  const GLvoid *data, GLenum usage);
```

`target` 必须设置为 `GL_ARRAY_BUFFER`。

`size` 指定数据存储的大小。





data 指向源数据。如果 data 不是 NULL，源数据会被复制到缓冲区对象的数据存储中。如果为 NULL，数据存储的内容是未定义的。

usage 是一个常量，用于提示你的应用程序计划如何使用缓冲区对象中存储的数据。这些示例使用 GL_STREAM_DRAW，它表示应用程序计划同时修改和绘制缓冲区；GL_STATIC_DRAW 表示应用程序只定义一次数据，但会使用它多次绘制。有关缓冲区提示的更多详细信息，请参见“缓冲区使用提示”（第 98 页）

- 4. 通过调用 glEnableClientState 并提供 GL_VERTEX_ARRAY 常量来启用顶点数组。

- 5. 通过调用 glVertexPointer 等函数指向顶点缓冲区对象的内容。不提供指针，而是提供顶点缓冲区对象中的偏移量。

- 6. 要更新缓冲区对象中的数据，你的应用程序会调用 glMapBuffer。映射缓冲区会阻止 GPU 对数据进行操作，并为你的应用程序提供一个可用于更新缓冲区的内存指针。

```
void *glMapBuffer(GLenum target, GLenum access);
```

target 必须设置为 GL_ARRAY_BUFFER。

access 表示你计划对数据执行的操作。你可以提供 READ_ONLY、WRITE_ONLY 或 READ_WRITE。

- 7. 将像素数据写入从 glMapBuffer 调用中接收到的指针。

- 8. 当你的应用程序完成对缓冲区内容的修改后，调用函数 glUnmapBuffer。你必须将 GL_ARRAY_BUFFER 作为参数提供给此函数。一旦缓冲区取消映射，指针将不再有效，缓冲区的内容会再次上传到 GPU。

清单 9-2 展示了使用顶点缓冲区对象扩展处理动态数据的代码。此示例在每次绘制操作期间都会覆盖所有顶点数据。

## 清单 9-2 将顶点缓冲区对象扩展用于动态数据

```
// To set up the vertex buffer object extension
#define BUFFER_OFFSET(i) ((char*)NULL + (i))
glBindBuffer(GL_ARRAY_BUFFER, myBufferName);

glEnableClientState(GL_VERTEX_ARRAY);
glVertexPointer(3, GL_FLOAT, stride, BUFFER_OFFSET(0));

// When you want to draw using the vertex data
draw_loop()
{
    glBufferData(GL_ARRAY_BUFFER, bufferSize, NULL, GL_STREAM_DRAW);
    my_vertex_pointer = glMapBuffer(GL_ARRAY_BUFFER, GL_WRITE_ONLY);
    GenerateMyDynamicVertexData(my_vertex_pointer);
    glUnmapBuffer(GL_ARRAY_BUFFER);

    PerformDrawing();
}
```

清单 9-3 展示了使用顶点缓冲区对象扩展处理静态数据的代码。

## 清单 9-3 将顶点缓冲区对象扩展用于静态数据

```
// To set up the vertex buffer object extension
#define BUFFER_OFFSET(i) ((char*)NULL + (i))
glBindBuffer(GL_ARRAY_BUFFER, myBufferName);
glBufferData(GL_ARRAY_BUFFER, bufferSize, NULL, GL_STATIC_DRAW);
GLvoid* myVertexPointer = glMapBuffer(GL_ARRAY_BUFFER, GL_WRITE_ONLY);
GenerateMyStaticVertexData(myVertexPointer);
glUnmapBuffer(GL_ARRAY_BUFFER);

glEnableClientState(GL_VERTEX_ARRAY);
glVertexPointer(3, GL_FLOAT, stride, BUFFER_OFFSET(0));

// When you want to draw using the vertex data
drawLoop() {
    PerformDrawing();
}
```

## 缓冲区使用提示

缓冲区对象的一项关键优势是，应用程序可以提供有关其如何使用每个缓冲区中存储数据的信息。例如，清单 9-2 和清单 9-3 区分了数据预期永不更改的情况（GL_STATIC_DRAW）和缓冲区数据可能更改的情况（GL_DYNAMIC_DRAW）。usage 参数允许 OpenGL 渲染器更改分配顶点缓冲区的策略以提高性能。例如，静态缓冲区可以直接分配在 GPU 内存中，而动态缓冲区可以存储在主内存中并由 GPU 通过 DMA 检索。

如果 OpenGL ES 兼容性对你有用，你应该将使用提示限制为以下三种使用情况之一：

- GL_STATIC_DRAW 应用于指定一次且永不更改的顶点数据。你的应用程序应在初始化期间创建这些顶点缓冲区，并反复使用直到应用程序关闭。

- 当预期缓冲区在创建后会更改时，应使用 GL_DYNAMIC_DRAW。你的应用程序仍应在初始化期间分配这些缓冲区，并通过映射缓冲区定期更新它们。

- 当你的应用程序需要创建渲染后即丢弃的临时几何体时，使用 GL_STREAM_DRAW。当你的应用程序必须以顶点着色器无法执行的方式在每帧动态更改顶点数据时，这最有用。要使用流顶点缓冲区，你的应用程序最初使用 glBufferData 填充缓冲区，然后在使用缓冲区绘制和修改缓冲区之间交替进行。

其他使用常量在顶点缓冲区规范中有详细说明。

如果顶点格式中的不同元素具有不同的使用特性，你可能希望将元素拆分为每种使用模式的一个结构，并为每个结构分配一个顶点缓冲区。清单 9-4 展示了如何实现这一点。在此示例中，位置数据在每帧中预期相同，而颜色数据可能在每帧中动画化。

## 清单 9-4 具有不同使用模式的几何体

```
typedef struct __vertexStatic
{
    GLfloat position[2];
} vertexStatic;

typedef struct __vertexdynamic
{
    GLubyte color[4];
} VertexDynamic;

// Separate buffers for static and dynamic data.
GLuint  staticBuffer;
GLuint  dynamicBuffer;
GLuint  indexBuffer;

const vertexStatic staticVertexData[] = { ... };
vertexDynamic dynamicVertexData[] = { ... };
const GLubyte indices[] = { ... };

void CreateBuffers()
{
    glGenBuffers(1, &staticBuffer);
    glGenBuffers(1, &dynamicBuffer);
    glGenBuffers(1, &indexBuffer);

    // Static position data
    glBindBuffer(GL_ARRAY_BUFFER, staticBuffer);
    glBufferData(GL_ARRAY_BUFFER, sizeof(staticVertexData), staticVertexData,
                 GL_STATIC_DRAW);

    glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, indexBuffer);
    glBufferData(GL_ELEMENT_ARRAY_BUFFER, sizeof(indices), indices,
                 GL_STATIC_DRAW);

    // Dynamic color data
    // While not shown here, the expectation is that the data in this buffer changes
    // between frames.
    glBindBuffer(GL_ARRAY_BUFFER, dynamicBuffer);
    glBufferData(GL_ARRAY_BUFFER, sizeof(dynamicVertexData), dynamicVertexData,
                 GL_DYNAMIC_DRAW);
}

void DrawUsingVertexData()
{
    glBindBuffer(GL_ARRAY_BUFFER, staticBuffer);
    glEnableClientState(GL_VERTEX_ARRAY);
    glVertexPointer(2, GL_FLOAT, sizeof(vertexStatic),
                    (void*)offsetof(vertexStatic, position));
    glColorPointer(4, GL_UNSIGNED_BYTE, sizeof(vertexStatic),
                   (void*)offsetof(vertexStatic, color));
    glEnableClientState(GL_COLOR_ARRAY);

    glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, indexBuffer);
    glDrawElements(GL_TRIANGLE_STRIP, sizeof(indices)/sizeof(GLubyte),
                   GL_UNSIGNED_BYTE, (void*)0);
}
```

## 刷新缓冲区范围扩展

当你的应用程序取消映射顶点缓冲区时，OpenGL 实现可能会将缓冲区的完整内容复制到图形硬件。如果你的应用程序只更改了大缓冲区的一个子集，这效率低下。APPLE_flush_buffer_range 扩展允许你的应用程序告诉 OpenGL 缓冲区中哪些部分被修改了，从而仅将更改的数据发送到图形硬件。

要使用刷新缓冲区范围扩展，请执行以下步骤：

- 1. 通过调用 glBufferParameteriAPPLE 启用刷新缓冲区扩展。

    glBufferParameteriAPPLE(GL_ARRAY_BUFFER, GL_BUFFER_FLUSHING_UNMAP_APPLE, GL_FALSE);

    这会禁用 OpenGL 的正常刷新行为。

- 2. 在取消映射缓冲区之前，你必须为应用程序修改的缓冲区中的每个范围调用 glFlushMappedBufferRangeAPPLE。

    void glFlushMappedBufferRangeAPPLE(enum target, intptr offset, sizeiptr size);

    target 是正在修改的缓冲区类型；对于顶点数据，它是 ARRAY_BUFFER。

    offset 是修改后数据在缓冲区中的偏移量。

    size 是修改后数据的长度（以字节为单位）。

- 3. 调用 glUnmapBuffer。OpenGL 会取消映射缓冲区，但只需更新你的应用程序明确标记为更改的缓冲区部分。

有关更多信息，请参见 APPLE_flush_buffer_range 规范。

## 顶点数组范围扩展

顶点数组范围扩展（APPLE_vertex_array_range）允许你为顶点数据定义一个内存区域。OpenGL 驱动程序可以通过为顶点数据创建单个内存映射来优化内存使用。你还可以提供有关数据应如何存储的提示：缓存或共享。缓存选项指定将顶点数据缓存在视频内存中。共享选项表示数据应映射到允许 GPU 使用 DMA 传输直接访问顶点数据的内存区域。此选项最适合动态数据。如果你使用共享内存，则需要对数据进行双缓冲。

你可以通过以下步骤设置和使用顶点数组范围扩展：

- 1. 通过调用 glEnableClientState 并提供 GL_VERTEX_ARRAY_RANGE_APPLE 常量来启用扩展。

- 2. 为顶点数据分配存储空间。你负责维护数据的存储空间。

- 3. 通过调用 glVertexPointer 等函数定义顶点数据数组。你需要提供指向你的数据的指针。

- 4. （可选）通过调用 glVertexArrayParameteriAPPLE 函数设置有关处理数组数据存储的提示。





```
GLvoid glVertexArrayParameteriAPPLE(GLenum pname, GLint param);
```

pname 必须是 VERTEX_ARRAY_STORAGE_HINT_APPLE。

param 是一个提示，指定您的应用程序预期如何使用数据。OpenGL 使用此提示来优化性能。您可以提供 STORAGE_SHARED_APPLE 或 STORAGE_CACHED_APPLE。默认值为 STORAGE_SHARED_APPLE，它表示顶点数据是动态的，OpenGL 应使用适合此类数据的优化和刷新技术。如果您预期提供的数据是静态的，请使用 STORAGE_CACHED_APPLE，以便 OpenGL 可以适当优化。

- 5. 调用 OpenGL 函数 glVertexArrayRangeAPPLE 以建立数据集。

```
void glVertexArrayRangeAPPLE(GLsizei length, GLvoid *pointer);
```

length 指定顶点数组范围的长度。长度通常是无符号字节的数量。

*pointer 指向顶点数组范围的基址。

- 6. 使用标准 OpenGL 顶点数组命令绘制顶点数据。

- 7. 如果需要修改顶点数据，请在提交所有绘制命令后设置栅栏对象。参见“使用栅栏进行更精细的同步”（第 87 页）

- 8. 执行其他工作，以便 GPU 有时间处理使用顶点数组的绘制命令。

- 9. 调用 glFinishFenceAPPLE 以获取对顶点数组的访问权限。

- 10. 修改顶点数组中的数据。

- 11. 调用 glFlushVertexArrayRangeAPPLE。

```
void glFlushVertexArrayRangeAPPLE(GLsizei length, GLvoid *pointer);
```

length 指定顶点数组范围的长度，以字节为单位。

*pointer 指向顶点数组范围的基址。

对于动态数据，每次更改数据时，都需要通过调用 glFlushVertexArrayRangeAPPLE 来保持同步。您提供数组大小和指向数组的指针作为参数，该数组可以是数据的子集，只要它包含所有更改的数据即可。与函数名称相反，glFlushVertexArrayRangeAPPLE 并不像 OpenGL 函数 glFlush 那样实际刷新数据。它只是让 OpenGL 知道数据已更改。

列表 9-5 显示了使用动态数据设置和使用顶点数组范围扩展的代码。它在绘制循环的每次迭代中覆盖所有顶点数据。对 glFinishFenceAPPLE 命令的调用保证了 CPU 和 GPU 不会同时访问数据。尽管此示例在设置栅栏后几乎立即调用 glFinishFenceAPPLE 函数，但实际上您需要分开这些调用以允许 GPU 和 CPU 并行操作。要了解如何操作，请阅读“使用双缓冲区避免资源冲突”（第 88 页）。

### 清单 9-5 将顶点数组范围扩展与动态数据一起使用

```
// To set up the vertex array range extension
glVertexArrayParameteriAPPLE(GL_VERTEX_ARRAY_STORAGE_HINT_APPLE,
    GL_STORAGE_SHARED_APPLE);
glVertexArrayRangeAPPLE(buffer_size, my_vertex_pointer);
glEnableClientState(GL_VERTEX_ARRAY_RANGE_APPLE);

glEnableClientState(GL_VERTEX_ARRAY);
glVertexPointer(3, GL_FLOAT, 0, my_vertex_pointer);
glSetFenceAPPLE(my_fence);

// When you want to draw using the vertex data
draw_loop {
    glFinishFenceAPPLE(my_fence);
    GenerateMyDynamicVertexData(my_vertex_pointer);
    glFlushVertexArrayRangeAPPLE(buffer_size, my_vertex_pointer);
    PerformDrawing();
    glSetFenceAPPLE(my_fence);
}
```

列表 9-6 显示了使用静态数据的顶点数组范围扩展的代码。与动态数据的设置不同，静态数据的设置包括使用缓存数据的提示。由于数据是静态的，因此无需设置栅栏。

### 清单 9-6 将顶点数组范围扩展与静态数据一起使用

```
// To set up the vertex array range extension
GenerateMyStaticVertexData(my_vertex_pointer);
glVertexArrayParameteriAPPLE(GL_VERTEX_ARRAY_STORAGE_HINT_APPLE,
    GL_STORAGE_CACHED_APPLE);
glVertexArrayRangeAPPLE(array_size, my_vertex_pointer);
glEnableClientState(GL_VERTEX_ARRAY_RANGE_APPLE);

glEnableClientState(GL_VERTEX_ARRAY);
glVertexPointer(3, GL_FLOAT, stride, my_vertex_pointer);

// When you want to draw using the vertex data
draw_loop {
    PerformDrawing();
}
```

有关此扩展的详细信息，请参阅 [顶点数组范围扩展的 OpenGL 规范](https://www.opengl.org/registry/specs/APPLE/vertex_array_range.txt)。

### 顶点数组对象

查看列表 9-4（第 98 页）中的 DrawUsingVertexBuffers 函数。它在调用 glDrawElements 之前配置位置、颜色和索引的缓冲区指针。更复杂的顶点结构可能需要在最终绘制几何体之前启用和更改其他缓冲区指针。如果您的应用程序频繁在多个元素配置之间切换，更改这些参数会为您的应用程序增加显著开销。APPLE_vertex_array_object 扩展允许您将一组缓冲区指针组合为单个 OpenGL 对象，从而通过绑定不同的顶点数组对象来更改所有缓冲区指针。

要使用此扩展，请在应用程序的初始化例程中执行以下步骤：

- 1. 为您希望一起使用的指针配置生成顶点数组对象。

```
void glGenVertexArraysAPPLE(sizei n, const uint *arrays);
```

n 是您希望为其创建标识符的数组数量。

arrays 指向用于存储数组名称的内存的指针。

```
glGenVertexArraysAPPLE(1,&myArrayObject);
```

- 2. 绑定要配置的顶点数组对象。

```
void glBindVertexArrayAPPLE(uint array);
```

array 是您从 glGenVertexArraysAPPLE 接收的数组的标识符。

```
glBindVertexArrayAPPLE(myArrayObject);
```

- 3. 调用您通常在渲染循环中调用的指针例程（glColorPointer 等等）。当绑定顶点数组对象时，这些调用会更改当前绑定的顶点数组对象，而不是默认的 OpenGL 状态。

```
glBindBuffer(GL_ARRAY_BUFFER, staticBuffer);
glEnableClientState(GL_VERTEX_ARRAY);
glVertexPointer(2, GL_FLOAT, sizeof(vertexStatic),
(void*)offsetof(vertexStatic, position));
...
```

- 4. 为每个顶点指针配置重复上述步骤。

- 5. 在渲染循环中，用绑定顶点数组对象的调用替换配置数组指针的调用。

```
glBindVertexArrayAPPLE(myArrayObject);
glDrawArrays(...);
```

- 6. 如果需要恢复默认 OpenGL 行为，请调用 glBindVertexArrayAPPLE 并传入 0。

```
glBindVertexArrayAPPLE(0);
```

# 第 9 章 使用顶点数据的最佳实践

## 使用纹理数据的最佳实践

纹理为 OpenGL 对象增加了真实感。它们帮助由顶点数据定义的对象呈现真实世界对象（如木材、砖块、金属和毛皮）的材质属性。纹理数据可以来自多种来源，包括图像。

您的应用程序在顶点数据上使用的许多相同技术也可用于提高纹理性能。

图 10-1 纹理为场景增添真实感

![](img/ba609b5db0c9a3d72a83f052078e6400_104_0.png)

纹理最初是像素数据，如图 10-2 所示，流经 OpenGL 程序。

图 10-2 纹理数据路径

![](img/ba609b5db0c9a3d72a83f052078e6400_104_1.png)

纹理数据从您的应用程序到最终目的地所采取的精确路径可能会影响应用程序的性能。本章的目的是为您提供可用于确保应用程序中纹理数据得到最佳处理的技术。本章

- 显示如何使用 OpenGL 扩展来优化性能
- 列出最佳数据格式和类型
- 提供有关处理尺寸不是二的幂的纹理的信息
- 描述从图像数据创建纹理
- 显示如何下载纹理
- 讨论使用双缓冲区处理纹理数据

### 使用扩展提高纹理性能

如果没有任何优化，纹理数据将如图 10-3 所示流经 OpenGL 程序。来自您的应用程序的数据首先进入 OpenGL 框架，该框架在将数据交给驱动程序之前可能会复制数据。如果您的数据不是硬件的本机格式（请参阅“最佳数据格式和类型”（第 113 页）），驱动程序也可能会复制数据以将其转换为特定于硬件的格式，以便上传到视频内存。反过来，视频内存可以保留数据的副本。理论上，系统中可能存在四份纹理数据副本。

### 图 10-3 OpenGL 程序中的数据副本

![](img/ba609b5db0c9a3d72a83f052078e6400_105_0.png)

数据以不同速率流经系统，如图 10-3 中箭头的大小所示。最快的数据传输发生在 VRAM 和 GPU 之间。最慢的传输发生在 OpenGL 驱动程序和 VRAM 之间。数据在应用程序和 OpenGL 框架之间，以及在框架和驱动程序之间以相同的“中等”速率移动。消除任何数据传输（尤其是最慢的传输）都将提高应用程序性能。

您可以使用多种扩展来消除一个或多个数据副本，并控制纹理数据如何从您的应用程序传输到 GPU：



- GL_ARB_pixel_buffer_object 允许您的应用程序使用 OpenGL 缓冲区对象来管理纹理和图像数据。与顶点缓冲区对象一样，它们允许您的应用程序提示缓冲区的使用方式，并决定何时将数据复制到 OpenGL。

- GL_APPLE_client_storage 允许您防止 OpenGL 将纹理数据复制到客户端。相反，OpenGL 保留您在创建纹理时提供的内存指针。您的应用程序必须在引用的 OpenGL 纹理被删除之前，一直将纹理数据保留在该位置。

- GL_APPLE_texture_range 连同存储提示（GL_STORAGE_CACHED_APPLE 或 GL_STORAGE_SHARED_APPLE 之一），允许您指定一个纹理内存块并按您认为合适的方式对其进行管理。

- GL_ARB_texture_rectangle 提供对非二次幂纹理的支持。

以下是一些建议：

- 如果您的应用程序需要最佳纹理上传性能，请一起使用 GL_APPLE_client_storage 和 GL_APPLE_texture_range 来管理纹理。

- 如果您的应用程序需要最佳纹理下载性能，请使用像素缓冲区对象。

- 如果您的应用程序需要跨平台技术，请对纹理上传和纹理下载都使用像素缓冲区对象。

- 当源图像未对齐到二次幂大小时，请使用 GL_ARB_texture_rectangle。

以下各部分描述了扩展及其使用方法。

## 像素缓冲区对象

像素缓冲区对象是 OpenGL 2.1 的核心功能，也可通过 GL_ARB_pixel_buffer_object 扩展使用。设置像素缓冲区对象的过程几乎与顶点缓冲区对象相同。

### 使用像素缓冲区对象高效加载纹理

- 1. 调用函数 glGenBuffers 为缓冲区对象创建一个新名称。

```
void glGenBuffers(sizei n, uint *buffers );
```

n 是您希望为其创建标识符的缓冲区数量。

buffers 指定一个指向用于存储缓冲区名称的内存的指针。

- 2. 调用函数 glBindBuffer 将未使用的名称绑定到缓冲区对象。此调用后，新创建的缓冲区对象将使用大小为零的内存缓冲区和默认状态进行初始化。（有关默认设置，请参阅 ARB_vertex_buffer_object 的 OpenGL 规范。）

```
void glBindBuffer(GLenum target, GLuint buffer);
```

target 应设置为 GL_PIXEL_UNPACK_BUFFER 以将缓冲区用作像素数据的源。buffer 指定缓冲区对象的唯一名称。

- 3. 通过调用函数 glBufferData 创建并初始化缓冲区对象的数据存储。本质上，此调用将您的数据上传到 GPU。

```
void glBufferData(GLenum target, sizeiptr size,
const GLvoid *data, GLenum usage);
```

target 必须设置为 GL_PIXEL_UNPACK_BUFFER。

size 指定数据存储的大小。

*data 指向源数据。如果此项不为 NULL，则源数据会被复制到缓冲区对象的数据存储中。如果为 NULL，则数据存储的内容未定义。

usage 是一个常量，用于提示您的应用程序计划如何使用数据存储。有关缓冲区提示的更多详细信息，请参阅“缓冲区使用提示”（第 98 页）。

- 4. 每当您调用 glDrawPixels、glTexSubImage 或从应用程序读取像素数据的类似函数时，这些函数将改用绑定像素缓冲区对象中的数据。

- 5. 要更新缓冲区对象中的数据，您的应用程序会调用 glMapBuffer。映射缓冲区会阻止 GPU 对数据进行操作，并为您的应用程序提供一个可用于更新缓冲区的内存指针。

```
void *glMapBuffer(GLenum target, GLenum access);
```

target 必须设置为 GL_PIXEL_UNPACK_BUFFER。

access 指示您计划对数据执行的操作。您可以提供 READ_ONLY、WRITE_ONLY 或 READ_WRITE。

- 6. 使用映射缓冲区提供的指针修改纹理数据。

- 7. 修改完纹理后，调用函数 glUnmapBuffer。您应提供 GL_PIXEL_UNPACK_BUFFER。一旦缓冲区取消映射，您的应用程序将无法再通过指针访问缓冲区的数据，且缓冲区的内容会再次上传到 GPU。

### 使用像素缓冲区对象进行异步像素传输

glReadPixels 通常会阻塞，直到先前的命令完成，其中包括将像素数据复制到应用程序的缓慢过程。但是，如果在绑定像素缓冲区对象时调用 glReadPixels，则该函数会立即返回。它不会阻塞，直到您实际将像素缓冲区对象映射以读取其内容为止。

- 1. 调用函数 glGenBuffers 为缓冲区对象创建一个新名称。

```
void glGenBuffers(sizei n, uint *buffers );
```

n 是您希望为其创建标识符的缓冲区数量。

buffers 指定一个指向用于存储缓冲区名称的内存的指针。

- 2. 调用函数 glBindBuffer 将未使用的名称绑定到缓冲区对象。此调用后，新创建的缓冲区对象将使用大小为零的内存缓冲区和默认状态进行初始化。（有关默认设置，请参阅 ARB_vertex_buffer_object 的 OpenGL 规范。）

```
void glBindBuffer(GLenum target, GLuint buffer);
```

target 应设置为 GL_PIXEL_PACK_BUFFER 以将缓冲区用作像素数据的目标。buffer 指定缓冲区对象的唯一名称。

- 3. 通过调用函数 glBufferData 创建并初始化缓冲区对象的数据存储。

```
void glBufferData(GLenum target, sizeiptr size, const GLvoid *data, GLenum usage);
```

target 必须设置为 GL_PIXEL_PACK_BUFFER。

size 指定数据存储的大小。

*data 指向源数据。如果此项不为 NULL，则源数据会被复制到缓冲区对象的数据存储中。如果为 NULL，则数据存储的内容未定义。

usage 是一个常量，用于提示您的应用程序计划如何使用数据存储。有关缓冲区提示的更多详细信息，请参阅“缓冲区使用提示”（第 98 页）。

- 4. 调用 glReadPixels 或类似函数。该函数会插入一条命令，将像素数据读入绑定的像素缓冲区对象，然后返回。

- 5. 要利用异步像素读取，您的应用程序应执行其他工作。

- 6. 要检索像素缓冲区对象中的数据，您的应用程序会调用 glMapBuffer。这会阻塞 OpenGL，直到先前排队的 glReadPixels 命令完成，映射数据，并为您的应用程序提供一个指针。

```
void *glMapBuffer(GLenum target, GLenum access);
```

target 必须设置为 GL_PIXEL_PACK_BUFFER。

access 指示您计划对数据执行的操作。您可以提供 READ_ONLY、WRITE_ONLY 或 READ_WRITE。

- 7. 将顶点数据写入映射缓冲区提供的指针。

- 8. 当您不再需要顶点数据时，调用函数 glUnmapBuffer。您应提供 GL_PIXEL_PACK_BUFFER。一旦缓冲区取消映射，数据将不再对您的应用程序可访问。

### 使用像素缓冲区对象将数据保留在 GPU 上

顶点缓冲区对象和像素缓冲区对象之间没有区别，除了它们绑定的目标不同。应用程序可以获取一个缓冲区中的结果，并将其用作另一种缓冲区类型。例如，您可以使用片段着色器的像素结果，并在未来的通道中将其重新解释为顶点数据，而无需离开 GPU。

- 1. 设置您的第一个通道并提交绘图命令。

- 2. 绑定一个像素缓冲区对象并调用 glReadPixels 将中间结果获取到缓冲区中。

- 3. 将同一缓冲区绑定为顶点缓冲区。

- 4. 设置算法的第二个通道并提交绘图命令。

在执行多个通道时将中间数据保留在 GPU 内部，可以带来巨大的性能提升。

## Apple 客户端存储

Apple 客户端存储扩展（APPLE_client_storage）允许您向 OpenGL 提供由您的应用程序分配和维护的内存指针。OpenGL 保留对您数据的指针，但不会复制数据。因为 OpenGL 引用您的数据，您的应用程序必须在所有引用的纹理被删除之前，一直保留其数据副本。通过使用此扩展，您可以消除如图 10-4 所示的 OpenGL 框架复制。请注意，纹理宽度必须是 32 字节的倍数，OpenGL 才能绕过从应用程序到 OpenGL 框架的复制操作。

图 10-4 客户端存储扩展消除了数据复制

![](img/ba609b5db0c9a3d72a83f052078e6400_109_0.png)

Apple 客户端存储扩展定义了一个像素存储参数 GL_UNPACK_CLIENT_STORAGE_APPLE，您将其传递给 OpenGL 函数 glPixelStorei 以指定您的应用程序保留纹理的存储。以下代码设置客户端存储：

```
glPixelStorei(GL_UNPACK_CLIENT_STORAGE_APPLE, GL_TRUE);
```

有关详细信息，请参阅 Apple 客户端存储扩展的 OpenGL 规范。

## Apple 纹理范围和矩形纹理

Apple 纹理范围扩展（APPLE_texture_range）允许您定义用于纹理数据的内存区域。通常，您会指定一个涵盖一组纹理存储的地址范围。这允许 OpenGL 驱动程序通过为所有纹理创建单个内存映射来优化内存使用。您还可以提供关于数据应如何存储的提示：缓存或共享。缓存提示指定将纹理数据缓存在视频内存中。当您拥有纹理时，建议使用此提示



计划多次使用或使用线性过滤的纹理。共享提示指示数据应映射到 GPU 可直接通过 DMA 访问纹理数据的内存区域，而无需复制它。当您仅使用一次大图像、执行最近邻过滤或需要缩小图像大小时，此提示最为合适。

纹理范围扩展定义了以下例程，用于为应用程序使用的所有纹理创建单个内存映射：

```
void glTextureRangeAPPLE(GLenum target, GLsizei length, GLvoid *pointer);
```

target 是有效的纹理目标，例如 GL_TEXTURE_2D。

length 指定 pointer 参数所引用地址空间中的字节数。

pointer 指向应用程序为纹理存储提供的地址空间。

您向 OpenGL 函数 glTexParameteri 提供提示参数及其参数值。存储提示参数 (GL_TEXTURE_STORAGE_HINT_APPLE) 的可能值为 GL_STORAGE_CACHED_APPLE 或 GL_STORAGE_SHARED_APPLE。

某些硬件要求纹理尺寸为二的幂次方，然后才能使用 DMA 上传数据。矩形纹理扩展 (ARB_texture_rectangle) 的引入是为了允许任何尺寸的纹理目标——即矩形纹理 (GL_TEXTURE_RECTANGLE_ARB)。您需要将矩形纹理扩展与 Apple 纹理范围扩展一起使用，以确保 OpenGL 使用 DMA 访问纹理数据。这些扩展允许您绕过 OpenGL 驱动程序，如图 10-5 所示。

请注意，OpenGL 不会对二的幂次方纹理目标 (GL_TEXTURE_2D) 使用 DMA。因此，与矩形纹理不同，二的幂次方纹理会增加一次复制，性能不会那么快。性能通常不是问题，因为最可能使用二的幂次方纹理的游戏会在游戏或关卡开始时加载纹理，并不像使用矩形纹理（通常用于播放视频或显示图像）的应用程序那样频繁地实时上传纹理。

下一节包含代码示例，展示如何将纹理范围和矩形纹理与 Apple 客户端存储扩展一起使用。

## 图 10-5 纹理范围扩展消除了数据副本

![](img/ba609b5db0c9a3d72a83f052078e6400_110_0.png)

有关这些扩展的详细信息，请参阅 Apple 纹理范围扩展的 OpenGL 规范和 ARB 纹理矩形扩展的 OpenGL 规范。

## 将客户端存储与纹理范围相结合

您可以将 Apple 客户端存储扩展与 Apple 纹理范围扩展一起使用，以简化应用程序中的纹理数据路径。二者一起使用时，OpenGL 会将纹理数据直接移入视频内存，如图 10-6 所示。GPU 直接访问您的数据（通过 DMA）。矩形纹理和二的幂次方纹理的设置略有不同。本节中的代码示例将纹理上传到 GPU。您也可以使用这些扩展下载纹理，请参阅“下载纹理数据”（第 119 页）。

## 图 10-6 组合扩展以消除数据副本

![](img/ba609b5db0c9a3d72a83f052078e6400_111_0.png)

清单 10-1 演示了如何为矩形纹理使用这些扩展。启用纹理矩形扩展后，您需要将矩形纹理绑定到目标。接下来，设置存储提示。调用 glPixelStorei 来设置 Apple 客户端存储扩展。最后，使用矩形纹理目标和指向纹理数据的指针调用 glTexImage2D 函数。

> 注意：纹理矩形扩展限制了矩形纹理可执行的操作。要详细了解限制，请阅读纹理扩展的 OpenGL 扩展规范。请参阅“使用非二的幂次方纹理”（第 113 页），了解限制概述以及使用此扩展的替代方案。

## 清单 10-1 为矩形纹理使用纹理扩展

```
glEnable (GL_TEXTURE_RECTANGLE_ARB);
glBindTexture(GL_TEXTURE_RECTANGLE_ARB, id);
glTexParameteri(GL_TEXTURE_RECTANGLE_ARB,
    GL_TEXTURE_STORAGE_HINT_APPLE,
    GL_STORAGE_CACHED_APPLE);
glPixelStorei(GL_UNPACK_CLIENT_STORAGE_APPLE, GL_TRUE);
glTexImage2D(GL_TEXTURE_RECTANGLE_ARB,
    0, GL_RGBA, sizex, sizey, 0, GL_BGRA,
    GL_UNSIGNED_INT_8_8_8_8_REV,
    myImagePtr);
```

设置二的幂次方纹理以使用这些扩展与设置矩形纹理类似，如清单 10-2 所示。区别在于 GL_TEXTURE_2D 纹理目标替换了 GL_TEXTURE_RECTANGLE_ARB 纹理目标。

## 清单 10-2 为二的幂次方纹理使用纹理扩展

```
glBindTexture(GL_TEXTURE_2D, myTextureName);

glTexParameteri(GL_TEXTURE_2D,
	GL_TEXTURE_STORAGE_HINT_APPLE,
	GL_STORAGE_CACHED_APPLE);

glPixelStorei(GL_UNPACK_CLIENT_STORAGE_APPLE, GL_TRUE);

glTexImage2D(GL_TEXTURE_2D, 0, GL_RGBA,
	sizex, sizey, 0, GL_BGRA,
	GL_UNSIGNED_INT_8_8_8_8_REV, myImagePtr);
```

## 最佳数据格式和类型

纹理数据的最佳格式和数据类型组合如下：

- GL_BGRA, GL_UNSIGNED_INT_8_8_8_8_REV
- GL_BGRA, GL_UNSIGNED_SHORT_1_5_5_5_REV
- GL_YCBCR_422_APPLE, GL_UNSIGNED_SHORT_8_8_REV_APPLE

许多显卡在加载数据时需要对 GL_RGBA 和 GL_UNSIGNED_BYTE 组合进行分量重排，因此不推荐使用。

## 使用非二的幂次方纹理

OpenGL 常用于处理视频和图像，其尺寸通常不是二的幂次方。在 OpenGL 2.0 之前，纹理矩形扩展 (ARB_texture_rectangle) 是矩形纹理目标的唯一选项。然而，此扩展对矩形纹理施加了以下限制：

- 不能对其使用 mipmap 过滤。
- 只能使用以下环绕模式：GL_CLAMP、GL_CLAMP_TO_EDGE 和 GL_CLAMP_TO_BORDER。
- 纹理不能有边框。
- 纹理使用非归一化纹理坐标。（参见图 10-7）

OpenGL 2.0 通过 ARB_texture_non_power_of_two 扩展为矩形纹理目标提供了另一种选项，该扩展支持此类纹理，且不受 ARB_texture_rectangle 扩展的限制。在使用之前，必须检查以确保该功能可用。您还应查阅非二的幂次方扩展的 OpenGL 规范。

## 图 10-7 归一化和非归一化坐标

![](img/ba609b5db0c9a3d72a83f052078e6400_113_0.png)

如果您的代码在不支持 ARB_texture_rectangle 或 ARB_texture_non_power_of_two 扩展的系统上运行，则有以下选项可用于处理矩形图像：

- 使用 OpenGL 函数 `gluScaleImage` 缩放图像，使其适合尺寸为二的幂次方的矩形。当您将图像从大小合适的矩形绘制回具有正确纵横比的多边形时，图像会经历缩放效果。

> **注意：** 此选项可能导致部分数据丢失。但如果您的应用程序在不支持 `ARB_texture_rectangle` 扩展的硬件上运行，则可能需要使用此选项。

- 将图像分割为二的幂次方矩形，如图 10-8 所示，使用一个图像缓冲区和不同的纹理指针。请注意，图 10-8 中图像的边和角被分割为越来越小的矩形，以确保每个矩形的尺寸均为二的幂次方。如果纹理被缩放或旋转，则在每个分段之间的边界处可能需要特别小心，以避免过滤伪影。

## 图 10-8 分割为二的幂次方瓦片的图像

![](img/ba609b5db0c9a3d72a83f052078e6400_114_0.png)

## 从图像数据创建纹理

Macintosh 上的 OpenGL 提供了多种从图像数据创建高质量纹理的选项。Mac OS X 支持浮点像素值、多种图像文件格式和多种颜色空间。您可以将浮点图像导入浮点纹理。图 10-9 显示了用于为立方体贴图的图像。





### 图 10-9 将图像用作立方体的纹理

![](img/ba609b5db0c9a3d72a83f052078e6400_115_0.png)

对于 Cocoa，您需要提供位图表示。您可以从 NSView 对象的内容创建 NSBitmapImageRep 对象。您可以使用 Image I/O 框架（参见 CGImageSource 参考）。该框架支持多种不同的文件格式、浮点数据和多种颜色空间。此外，它易于使用。您只需提供一个指定纹理位置的 CFURL 对象，即可将图像数据作为纹理导入。无需将图像转换为中间整数 RGB 格式。

## 从 Cocoa 视图创建纹理

您可以在 OpenGL 中使用 NSView 类或其子类进行纹理处理。该过程是首先将 NSView 对象中的图像数据存储在 NSBitmapImageRep 对象中，以便图像数据处于 OpenGL 可随即用作纹理数据的格式。然后，在设置纹理目标后，将位图数据提供给 OpenGL 函数 glTexImage2D。请注意，您必须设置有效的当前 OpenGL 上下文。

> 注意：您无法从由以下类创建的视图提供的图像数据中创建 OpenGL 纹理：NSProgressIndicator、NSMovieView 和 NSOpenGLView。这是因为这些视图不使用窗口后备存储，而方法 initWithFocusedViewRect: 正是从中读取。

### 清单 10-3 从 NSView 对象构建 OpenGL 纹理

```
- (void)myTextureFromView:(NSView *)theView
textureName:(GLuint *)texName
{
    NSBitmapImageRep *bitmap = [theView bitmapImageRepForCachingDisplayInRect:[theView visibleRect]];
    int samplesPerPixel = 0;
    [theView cacheDisplayInRect:[theView visibleRect] toBitmapImageRep:bitmap];
    // 2
    samplesPerPixel = [bitmap samplesPerPixel]; // 3
    glPixelStorei(GL_UNPACK_ROW_LENGTH, [bitmap bytesPerRow] / samplesPerPixel); // 4
    glPixelStorei(GL_UNPACK_ALIGNMENT, 1); // 5
    if (*texName == 0) // 6
    {
        glGenTextures(1, texName);
        glBindTexture(GL_TEXTURE_RECTANGLE_ARB, *texName); // 7
        glTexParameteri(GL_TEXTURE_RECTANGLE_ARB,
            GL_TEXTURE_MIN_FILTER, GL_LINEAR); // 8
    }
    if ([bitmap isPlanar] &&
        (samplesPerPixel == 3 || samplesPerPixel == 4)) { // 9
        glTexImage2D(GL_TEXTURE_RECTANGLE_ARB,
            0,
            samplesPerPixel == 4 ? GL_RGBA8 : GL_RGB8,
            [bitmap pixelsWide],
            [bitmap pixelsHigh],
            0,
            samplesPerPixel == 4 ? GL_RGBA : GL_RGB,
            GL_UNSIGNED_BYTE,
            [bitmap bitmapData]);
    } else {
        // Your code to report unsupported bitmap data
    }
}
```

以下是代码的作用：

- 1. 分配一个 NSBitmapImageRep 对象。
- 2. 使用当前视图的位图数据初始化 NSBitmapImageRep 对象。
- 3. 获取每个像素的采样数。
- 4. 为位图设置适当的解包行长度。
- 5. 设置每个像素为 3 字节的位图所需的字节对齐解包。
- 6. 如果未传入纹理对象，则生成一个新的纹理对象。
- 7. 将纹理名称绑定到纹理目标。
- 8. 设置过滤，使其不使用 mipmap，因为对于纹理矩形扩展来说，使用 mipmap 是多余的。
- 9. 检查位图是否为非平面，并且是 24 位 RGB 位图或 32 位 RGBA 位图。如果是，则使用 bitmapData 方法检索像素数据，并将其连同其他适当参数传递给 OpenGL 函数以指定 2D 纹理图像。

## 从 Quartz 图像源创建纹理

Quartz 图像（CGImageRef 数据类型）定义在 Core Graphics 框架（ApplicationServices/CoreGraphics.framework/CGImage.h）中，而用于读取图像数据并从图像源创建 Quartz 图像的图像源数据类型则在 Image I/O 框架（ApplicationServices/ImageIO.framework/CGImageSource.h）中声明。Quartz 提供了读取多种图像数据的例程。

要将 Quartz 图像用作纹理源，请执行以下步骤：

- 1. 通过向函数 CGImageSourceCreateWithURL 提供 CFURL 对象来创建 Quartz 图像源。
- 2. 使用函数 CGImageSourceCreateImageAtIndex 从图像源提取图像来创建 Quartz 图像。
- 3. 使用函数 CGImageGetWidth 和 CGImageGetHeight 提取图像尺寸。您需要这些值来计算纹理所需的存储空间。
- 4. 为纹理分配存储空间。
- 5. 为图像数据创建颜色空间。
- 6. 创建用于绘图的 Quartz 位图图形上下文。请确保将上下文设置为预乘 alpha。
- 7. 将图像绘制到位图上下文中。
- 8. 释放位图上下文。
- 9. 通过调用函数 glPixelStorei 设置像素存储模式。
- 10. 创建并绑定纹理。
- 11. 设置适当的纹理参数。
- 12. 调用 glTexImage2D，提供图像数据。
- 13. 释放图像数据。

### 清单 10-4 将 Quartz 图像用作纹理源

```
CGImageSourceRef myImageSourceRef = CGImageSourceCreateWithURL(url, NULL);
CGImageRef myImageRef = CGImageSourceCreateImageAtIndex(myImageSourceRef, 0, NULL);
GLint myTextureName;
size_t width = CGImageGetWidth(myImageRef);
size_t height = CGImageGetHeight(myImageRef);
CGRect rect = CGRectMake(0, 0, width, height);
void *myData = calloc(width * 4, height);
CGColorSpaceRef space = CGColorSpaceCreateDeviceRGB();
CGContextRef myBitmapContext = CGBitmapContextCreate(myData,
    width, height, 8,
    width * 4, space,
    kCGBitmapByteOrder32Host |
    kCGImageAlphaPremultipliedFirst);
CGContextSetBlendMode(myBitmapContext, kCGBlendModeCopy);
CGContextDrawImage(myBitmapContext, rect, myImageRef);
CGContextRelease(myBitmapContext);
glPixelStorei(GL_UNPACK_ROW_LENGTH, width);
glPixelStorei(GL_UNPACK_ALIGNMENT, 1);
glGenTextures(1, &myTextureName);
glBindTexture(GL_TEXTURE_RECTANGLE_ARB, myTextureName);
glTexParameteri(GL_TEXTURE_RECTANGLE_ARB,
    GL_TEXTURE_MIN_FILTER, GL_LINEAR);
glTexImage2D(GL_TEXTURE_RECTANGLE_ARB, 0, GL_RGBA8, width, height,
    0, GL_BGRA_EXT, GL_UNSIGNED_INT_8_8_8_8_REV, myData);
free(myData);
```

有关使用 Quartz 的更多信息，请参见《Quartz 2D 编程指南》、《CGImage 参考》和《CGImageSource 参考》。

## 从源图像获取未压缩的原始像素数据

您可以将 Image I/O 框架与 Quartz 数据提供程序结合使用，以从源图像获取未压缩的原始像素数据，如清单 10-5 所示。然后，您可以将像素数据用于 OpenGL 纹理。该数据的格式与源图像相同，因此您需要确保使用的源图像具有所需的布局。

清单 10-5 中获取的像素数据的 alpha 未预乘，但使用“从 Cocoa 视图创建纹理”（第 116 页）和“从 Quartz 图像源创建纹理”（第 118 页）中描述的代码获取的像素数据的 alpha 是预乘的。

### 清单 10-5 从源图像获取像素数据

```
CGImageSourceRef myImageSourceRef = CGImageSourceCreateWithURL(url, NULL);
CGImageRef myImageRef = CGImageSourceCreateImageAtIndex(myImageSourceRef, 0, NULL);
CFDataRef data = CGDataProviderCopyData(CGImageGetDataProvider(myImageRef));
void *pixelData = CFDataGetBytePtr(data);
```

## 下载纹理数据

纹理下载操作使用与上传操作相同的数据路径，只是数据路径是反向的。下载使用直接内存访问 (DMA) 将纹理数据从 VRAM 传输到纹理中，然后应用程序可以直接访问该纹理。您可以使用 Apple 客户端范围、纹理范围和纹理矩形扩展进行下载，就像上传一样。

要使用 Apple 客户端存储、纹理范围和纹理矩形扩展下载纹理数据：

- 将纹理名称绑定到纹理目标。

- 设置扩展





- 调用函数 glCopyTexSubImage2D 从指定的窗口坐标复制纹理子图像。此调用会在下次调用刷新例程时启动向系统内存的异步 DMA 传输。CPU 不会等待此操作完成。

- 调用函数 glGetTexImage 将纹理传输到系统内存。请注意，参数必须与调用函数 glTexImage2D 时设置纹理所用的参数匹配。此调用是同步点；它会等待传输完成。

清单 10-6 显示了一段下载使用缓存内存的矩形纹理的代码片段。您的应用程序在 glCopyTexSubImage2D 和 glGetTexImage 调用之间处理数据。处理多少？足以让您的应用程序无需等待 GPU。

## 清单 10-6 下载纹理数据的代码

```
glBindTexture(GL_TEXTURE_RECTANGLE_ARB, myTextureName);
glTexParameteri(GL_TEXTURE_RECTANGLE_ARB, GL_TEXTURE_STORAGE_HINT_APPLE,
GL_STORAGE_SHARED_APPLE);
glPixelStorei(GL_UNPACK_CLIENT_STORAGE_APPLE, GL_TRUE);
glTexImage2D(GL_TEXTURE_RECTANGLE_ARB, 0, GL_RGBA,
sizeX, sizeY, 0, GL_BGRA,
GL_UNSIGNED_INT_8_8_8_8_REV, myImagePtr);

glCopyTexSubImage2D(GL_TEXTURE_RECTANGLE_ARB,
0, 0, 0, 0, Image_width, Image_height);

glFlush();
// Do other work processing here, using a double or triple buffer

glGetTexImage(GL_TEXTURE_RECTANGLE_ARB, 0, GL_BGRA,
GL_UNSIGNED_INT_8_8_8_8_REV, pixels);
```

## 双缓冲纹理数据

当您使用任何允许 GPU 直接访问纹理数据的技术时，例如纹理范围扩展，GPU 和 CPU 可能会同时访问数据。为避免此类冲突，您必须同步 GPU 和 CPU。最简单的方法如图 10-10 所示。您的应用程序处理数据，将其刷新到 GPU，并在 GPU 完成后再次处理数据之前等待。

在应用程序发送更多数据之前确保 GPU 已完成命令执行的一种技术是，将令牌插入命令流，并使用它来确定 CPU 何时可以再次访问数据，如“使用栅栏进行更精细的同步”（第 87 页）中所述。图 10-10 使用栅栏扩展命令 glFinishNvObject 来同步单缓冲纹理数据流的缓冲区更新。请注意，当 CPU 正在处理纹理数据时，GPU 处于空闲状态。同样，当 GPU 正在处理纹理数据时，CPU 处于空闲状态。GPU 和 CPU 异步工作比同步工作高效得多。双缓冲数据是一种允许您异步处理数据的技术，如图 10-11（第 121 页）所示。

## 图 10-10 单缓冲数据

![](img/ba609b5db0c9a3d72a83f052078e6400_120_0.png)

要双缓冲数据，您必须提供两组要处理的数据。请注意图 10-11，当 GPU 正在渲染一帧数据时，CPU 正在处理下一帧。初始启动后，两个处理单元都不会空闲。使用栅栏扩展提供的 glFinishObject 函数可确保缓冲区更新同步。

## 图 10-11 双缓冲数据

![](img/ba609b5db0c9a3d72a83f052078e6400_120_1.png)

# 第 10 章 使用纹理数据的最佳实践

# 使用着色器自定义 OpenGL 管道

OpenGL 1.x 使用固定函数为应用程序开发者提供了有用的图形管道。要配置图 11-1 所示管道的各个阶段，应用程序会调用 OpenGL 函数来调整每个顶点和片段所执行的计算。复杂算法需要多个渲染通道和数十个函数调用来配置程序员所需的计算。扩展提供了新的配置选项，但并未改变 OpenGL 编程的复杂性。

## 图 11-1 OpenGL 固定功能管道

| 组件 | 阶段 |
|---|---|
| 应用程序 | 原始图元和图像数据 |
| 顶点 | 变换和光照 |
| 几何 | 图元装配 |
| 几何 | 裁剪 |
| 片段 | 纹理 |
| 片段 | 雾 |
| 帧缓冲区操作 | Alpha、模板和深度测试 |
| 帧缓冲区操作 | 帧缓冲区混合 |

从 OpenGL 2.0 开始，OpenGL 管道的某些阶段可以用着色器替换。着色器是一种用特殊着色语言编写的程序。该程序由 OpenGL 编译并直接上传到图形硬件。图 11-2 显示了您的应用程序可以使用着色器接入管道的位置。

## 图 11-2 OpenGL 着色器管道

![](img/ba609b5db0c9a3d72a83f052078e6400_123_0.png)

着色器为您的应用程序提供了许多优势：

- 着色器让您对渲染图像所执行的操作进行精确控制。
- 着色器允许以简洁、富有表现力的格式编写算法。您无需编写复杂的配置调用块来实现数学运算，而是编写直接表达算法的代码。
- 较旧的图形处理器在硬件或微码中实现了固定功能管道，但现在图形处理器是通用计算设备。固定功能管道本身就是作为着色器实现的。
- 着色器允许使用单个渲染通道实现更长、更复杂的算法。由于您对管道有广泛控制权，因此无需将数据读回 GPU 即可更轻松地实现多通道算法。
- 您的应用程序可以通过单个函数调用在不同着色器之间切换。相比之下，配置固定功能管道会带来显著的函数调用开销。

如果您的应用程序使用固定功能管道，一项关键任务是使用着色器替换这些任务。

如果您是着色器的新手，Randi J. Rost 编写的《OpenGL Shading Language》是那些希望了解更多有关编写着色器并将其集成到应用程序中的人的绝佳指南。本章其余部分提供了一些样板代码，简要描述了实现着色器的扩展，并讨论了 Apple 提供的用于协助您编写着色器的工具。

## 着色器基础

OpenGL 2.0 提供顶点着色器和片段着色器，以接管图形管道的这两个阶段的处理。ARB_shader_objects、ARB_vertex_shader 和 ARB_fragment_shader 扩展也提供了相同的功能。顶点着色可在运行 Mac OS X v10.5 或更高版本的所有硬件上使用。片段着色可在运行 Mac OS X v10.6 的所有硬件以及运行 Mac OS X v10.5 的大多数硬件上使用。

与其他 OpenGL 状态更改相比，创建着色器程序是一项开销较大的操作。清单 11-1 展示了加载、编译和验证着色器程序的典型策略。

## 清单 11-1 加载着色器

```
/** Initialization-time for shader **/
GLuint shader, prog;
GLchar *shaderText = "... shader text ...";

// Create ID for shader
shader = glCreateShader(GL_VERTEX_SHADER);

// Define shader text
glShaderSource(shaderText);

// Compile shader
glCompileShader(shader);

// Associate shader with program
glAttachShader(prog, shader);

// Link program
glLinkProgram(prog);

// Validate program
glValidateProgram(prog);

// Check the status of the compile/link
glGetProgramiv(prog, GL_INFO_LOG_LENGTH, &logLen);
if(logLen > 0)
{
    // Show any errors as appropriate
    glGetProgramInfoLog(prog, logLen, &logLen, log);
    fprintf(stderr, "Prog Info Log: %s\n", log);
}

// Retrieve all uniform locations that are determined during link phase
for(i = 0; i < uniformCt; i++)
{
    uniformLoc[i] = glGetUniformLocation(prog, uniformName[i]);
}

// Retrieve all attrib locations that are determined during link phase
for(i = 0; i < attribCt; i++)
{
    attribLoc[i] = glGetAttribLocation(prog, attribName[i]);
}

/** Render stage for shaders **/
glUseProgram(prog);
```

此代码加载顶点着色器的文本源，对其进行编译，并将其添加到程序中。更复杂的示例还可能附加片段和几何着色器。程序会链接并验证其正确性。最后，程序会检索有关着色器输入的信息，并将其存储在其自身的数组中。当应用程序准备好使用着色器时，它会调用 glUseProgram 使其成为当前着色器。

为获得最佳性能，您的应用程序应在初始化时创建着色器，而不是在渲染循环内创建。在渲染循环内，您可以通过调用 glUseProgram 快速切换到合适的着色器。为获得最佳性能，请使用顶点数组对象扩展来切换顶点指针。有关更多信息，请参阅“顶点数组对象”（第 102 页）。

## 高级着色扩展

除了标准着色器之外，某些 Mac 还提供其他着色扩展以揭示高级硬件功能。并非所有扩展都在所有硬件上可用，因此您需要评估每个扩展的功能是否值得在您的应用程序中实现。

### 变换反馈

EXT_transform_feedback 扩展可在运行 Mac OS X v10.5 或更高版本的所有硬件上使用。使用反馈扩展，您可以将顶点着色器的结果捕获到缓冲区对象中，该对象可用作未来命令的输入。这类似于“使用像素缓冲区对象将数据保留在 GPU 上”（第 109 页）中描述的像素缓冲区对象技术，但更直接地捕获您想要的结果。

### GPU Shader 4

EXT_gpu_shader4 扩展扩展了 OpenGL 着色语言，以提供新操作，包括：

- 完整的整数支持。
- 用于引用当前顶点的内置着色器变量。
- 用于引用当前图元的内置着色器变量。这使得使用着色器和一组相同的静态顶点数据来渲染多个图元变得更加容易，可以使用着色器和 uniform 变量来自定义该图元的每个实例。
- 使用整数坐标进行未过滤的纹理提取。
- 在着色器中查询纹理的大小。
- 带偏移量的纹理查找。
- 显式梯度和 LOD 纹理查找。
- 深度立方体贴图。





## Geometry Shaders

EXT_geometry_shader4 扩展允许你创建几何着色器。几何着色器接受变换后的顶点，并在将其传递给光栅化器之前可以添加或删除顶点。这允许应用程序基于顶点中的计算值添加或删除几何体。例如，给定一个三角形及其相邻顶点，你的应用程序可以发射额外的顶点，以更好地创建曲面更准确的外观。

## Uniform Buffers

EXT_bindable_uniform 扩展允许你的应用程序分配缓冲区对象，并将其用作着色器中统一数据的源。而不是依赖OpenGL提供的单个统一内存块，你的应用程序使用与实现顶点缓冲区对象（“顶点缓冲区”（第96页））相同的API来分配缓冲区对象。而不是为要更改的每个统一变量进行函数调用，你可以通过绑定到不同的统一缓冲区来交换所有统一数据。

# 第 11 章 使用着色器自定义 OpenGL 管线

## 场景抗锯齿技术

锯齿是数字领域的大敌。在个人计算机的早期，用户接受了锯齿状边缘和方块状图形，仅仅因为无法对其进行太多修正。现在，随着更快的硬件和更高分辨率的显示器，有几种抗锯齿技术可以平滑边缘，以实现更逼真的场景。

OpenGL支持在线条和多边形级别以及全场景级别进行抗锯齿。本章讨论全场景抗锯齿（FSAA）技术。如果你的应用程序需要点或线抗锯齿，而不是全场景抗锯齿，请使用内置的OpenGL点和线抗锯齿函数。这些在OpenGL规范的第3.4.2节中有描述。

当前使用的三种抗锯齿技术是多重采样、超采样和Alpha通道混合：

- **多重采样**定义了一种在每个像素的多个位置对像素内容进行采样的技术。如果你想平滑多边形边缘，这是一种不错的技术。
- **超采样**以远高于显示所需分辨率的分辨率进行渲染。在将内容绘制到显示器之前，OpenGL会将内容缩放和过滤到适当的分辨率。如果你想在平滑多边形边缘的同时平滑纹理内部，这是一种不错的技术。
- **Alpha通道混合**使用片段的Alpha值来控制如何将片段与帧缓冲区中已有的像素值进行混合。如果你想确保前景和背景图像平滑合成，这是一种不错的技术。

ARB_multisample 扩展为全场景抗锯齿定义了规范。它描述了多重采样和Alpha通道采样。规范并未特别提及超采样，但其措辞并未排除超采样。可用的抗锯齿方法取决于硬件，实际实现取决于供应商。一些显卡支持使用多重采样和超采样混合的抗锯齿。用于选择采样的方法也可能有所不同。你的最佳方法是查询渲染器以了解确切支持的内容。OpenGL允许你向渲染器提供关于你偏好的抗锯齿技术的提示。提示作为你在创建像素格式对象时提供的渲染器属性可用。

较小一部分渲染器支持 EXT_framebuffer_blit 和 EXT_framebuffer_multisample 扩展。这些扩展允许你的应用程序创建多重采样的离屏帧缓冲区对象，将详细场景渲染到其中，并精确控制多重采样渲染缓冲区何时被解析为每个像素的单个可显示颜色。

### 准则

设置全场景抗锯齿时，请牢记以下几点：

- 虽然系统可能有足够的VRAM来容纳多重采样缓冲区，但大缓冲区可能会影响OpenGL维护正常工作的纹理集的能力。请记住，与渲染上下文关联的缓冲区——深度和模板——的大小会按每个像素的采样数增加。
- OpenGL驱动程序分配多重采样缓冲区所需的内存；你的应用程序不应分配此内存。
- 任何在全场景上运行的抗锯齿算法都需要额外的计算资源。性能和质量之间存在权衡。出于这个原因，你可能希望提供一个用户界面，允许用户启用和禁用FSAA，或选择抗锯齿的质量级别。
- 命令 glEnable(GL_MULTISAMPLE) 和 glDisable(GL_MULTISAMPLE) 在某些硬件上会被忽略，因为某些显卡始终启用该功能。这并不意味着你不应该调用这些命令，因为你在不忽略这些命令的硬件上肯定需要它们。
- 关于你想要的采样变体的提示是建议，而不是命令。并非所有硬件都支持所有类型的抗锯齿。其他硬件将多重采样与超采样技术混合使用。驱动程序决定你的应用程序中实际使用的抗锯齿类型。
- 了解支持哪些采样模式的最佳方法是使用渲染器属性 kCGLRPSSampleModes 或 kCGLRPSSampleAlpha 调用 CGL 函数 CGLDescribeRenderer。你也可以通过使用渲染器属性 kCGLRPMaxSamples 调用 CGLDescribeRenderer 来确定渲染器支持多少个采样。

### 常规方法

设置全场景抗锯齿的常规方法如下：

- 1. 检查支持的内容。并非所有渲染器都支持ARB多重采样扩展，因此你需要检查此功能（请参阅“检测功能”（第73页））。

要了解特定渲染器支持哪种类型的抗锯齿，请调用函数 CGLDescribeRenderer。提供渲染器属性 kCGLRPSSampleModes 以了解渲染器是否支持多重采样和超采样。提供 kCGLRPSSampleAlpha 以查看渲染器是否支持Alpha采样。

你可以选择在像素格式搜索中排除不支持的硬件，只指定支持多重采样抗锯齿的硬件。请记住，如果你排除不支持的硬件，不支持的显示将不会渲染任何内容。如果你包含不支持的硬件，OpenGL将使用普通抗锯齿渲染到不支持的显示，并使用多重采样渲染到支持的显示。

- 2. 将这些缓冲区属性包含在属性数组中：
  - 适当的采样缓冲区属性常量（NSOpenGLPFAASampleBuffers 或 kCGLPFAASampleBuffers）以及多重采样缓冲区的数量。目前规范仅允许一个多重采样缓冲区。
  - 适当的采样常量（NSOpenGLPFASamples 或 kCGLPFASamples）以及每个像素的采样数。你可以根据渲染器支持的内容和可用的VRAM数量提供2、4、6或更多。你提供的值会影响多重采样操作的质量、内存使用和速度。为了获得最快的性能并使用最少的视频内存，请指定2个采样。当你需要更高质量时，请指定4个或更多。
  - 无恢复属性（NSOpenGLPFANoRecovery 或 kCGLPFANoRecovery）。虽然启用此属性不是强制性的，但建议启用以防止OpenGL将软件回退用作渲染器。多重采样抗锯齿在软件渲染器中的性能较慢。

- 3. 可选地为你想要的抗锯齿类型（多重采样、超采样或Alpha采样）提供提示。请参阅“针对特定抗锯齿技术的提示”（第131页）。

- 4. 使用以下命令启用多重采样：

```
glEnable(GL_MULTISAMPLE);
```

无论启用状态如何，如果你在设置像素格式对象时提供了适当的缓冲区属性，OpenGL始终使用多重采样缓冲区。如果你没有提供适当的属性，启用多重采样将无效。

禁用多重采样时，所有覆盖值都设置为1，这会呈现出未使用多重采样渲染的外观。

某些图形硬件始终启用多重采样。但是，不要依赖硬件启用多重采样；使用 glEnable 以编程方式打开此功能。

- 5. 可选地为渲染算法提供提示。只有当你希望OpenGL通过非均匀加权采样并平均的方法来计算覆盖值时，才执行此可选步骤。

某些硬件通过OpenGL扩展 GL_NV_multisample_filter_hint 支持多重采样滤波器提示。此提示允许OpenGL实现使用替代方法来解析多重采样像素的颜色。

你可以通过调用OpenGL函数 glHint，将常量 GL_MULTISAMPLE_FILTER_HINT_NV 作为目标参数，将 GL_FASTEST 或 GL_NICEST 作为模式参数，来指定OpenGL使用更快或更好的渲染。提示允许硬件在可能时优化输出。发出不支持的提示不会有性能惩罚或返回错误。

有关更多信息，请参阅OpenGL扩展注册表中的 NV_multisample_filter_hint。

### 针对特定抗锯齿技术的提示

当你为全场景抗锯齿设置渲染器和缓冲区属性时，可以指定一个提示以偏好一种抗锯齿技术而非其他技术。如果底层渲染器没有足够的资源来支持你请求的内容，OpenGL将忽略该提示。如果你在创建像素格式对象时没有提供适当的缓冲区属性，则该提示无效。表12-1列出了NSOpenGLPixelFormat类和CGL可用的提示常量。





| 多重采样 | 超采样 | Alpha 混合 |
|---|---|---|
| NSOpenGLPFAMultisample | NSOpenGLPFASupersample | NSOpenGLPFASampleAlpha |
| KCGLPFAMultisample | KCGLPFASupersample | KCGLPFASampleAlpha |

## 并发与 OpenGL

并发是指多件事情同时发生的概念。在计算机语境下，并发通常指在多个处理器上同时执行任务。通过并行执行工作，任务能更快完成，应用程序对用户也更加响应。好消息是，设计良好的 OpenGL 应用程序已经表现出一种特定的并发形式——CPU 上的应用程序处理与 GPU 上的 OpenGL 处理之间的并发。“OpenGL 应用程序设计策略”（第 79 页）中介绍的许多技术专门旨在创建表现出出色 CPU-GPU 并行性的 OpenGL 应用程序。然而，现代计算机不仅包含强大的 GPU，还包含多个 CPU。有时这些 CPU 有多个内核，每个内核都能独立于其他内核执行计算。将应用程序设计为在可能的情况下利用并发至关重要。设计并发应用程序意味着将应用程序执行的工作分解为子任务，并确定哪些任务可以安全地并行执行，哪些任务必须按顺序执行——也就是说，哪些任务依赖于其他任务使用的资源或从这些任务返回的结果。

Mac OS X 中的每个进程由一个或多个线程组成。线程是为进程运行代码的执行流。多核系统通过允许多个线程同时执行来提供真正的并发。Apple 提供传统线程和一个称为 Grand Central Dispatch (GCD) 的功能。Grand Central Dispatch 允许将应用程序分解为小任务，而无需应用程序管理线程。GCD 根据系统上可用的内核数量分配线程，并自动将任务调度到这些线程。

在更高层面上，Cocoa 提供 NSOperation 和 NSOperationQueue 以提供创建和调度工作单元的 Objective-C 抽象。在 Mac OS X v10.6 上，操作队列使用 GCD 调度工作；在 Mac OS X v10.5 上，操作队列创建线程来执行应用程序的任务。

本章不试图详细描述这些技术。在考虑如何向 OpenGL 应用程序添加并发之前，应首先阅读 Concurrency Programming Guide。如果计划手动管理线程，还应阅读 Threading Programming Guide。无论使用哪种技术，在多线程系统上调用 OpenGL 时都有额外的限制。本章帮助您了解多线程何时能提高 OpenGL 应用程序的性能、OpenGL 对多线程应用程序施加的限制，以及可能用于在 OpenGL 应用程序中实现并发的常见设计策略。其中一些设计技术只需几行代码即可带来性能改进。

### 识别 OpenGL 应用程序是否可从并发中受益

创建多线程应用程序需要在应用程序的设计、实现和测试中投入大量精力。线程还会为应用程序增加复杂性和开销。例如，应用程序可能需要复制数据以便将其交给工作线程，或者多个线程可能需要同步对同一资源的访问。在尝试在 OpenGL 应用程序中实现并发之前，应使用“OpenGL 应用程序设计策略”（第 79 页）中描述的技术在单线程环境中优化 OpenGL 代码。首先专注于实现出色的 CPU-GPU 并行性，然后再评估并发编程是否能提供额外的性能收益。

良好候选者应具备以下一种或两种特征：

- 应用程序在 CPU 上执行许多与 OpenGL 渲染无关的任务。例如，游戏会模拟游戏世界、计算计算机控制对手的人工智能并播放声音。可以利用此场景中的并行性，因为其中许多任务不依赖于 OpenGL 绘图代码。

- 对应用程序进行性能分析显示，OpenGL 渲染代码在 CPU 上花费了大量时间。在此场景中，GPU 处于空闲状态，因为应用程序无法足够快地向其提供命令。如果 CPU 绑定代码已经过优化，可以通过将工作分解为并发执行的任务来进一步提高其性能。

如果应用程序正在阻塞等待 GPU，且没有可以与 OpenGL 绘图命令并行执行的工作，那么它不是并发的良好候选者。如果 CPU 和 GPU 都处于空闲状态，那么 OpenGL 需求可能足够简单，无需进一步调优即可。

有关如何确定应用程序在何处花费时间的更多信息，请参见“调优 OpenGL 应用程序”（第 141 页）。

### OpenGL 将每个上下文限制为单个线程

Mac OS X 进程中的每个线程都有一个当前 OpenGL 渲染上下文。每次应用程序调用 OpenGL 函数时，OpenGL 都会隐式查找与当前线程关联的上下文，并修改与该上下文关联的状态或对象。

OpenGL 不是可重入的。如果从多个线程同时修改同一上下文，结果是不可预测的。应用程序可能会崩溃或渲染不正确。如果出于某种原因决定让多个线程以同一上下文为目标，则必须通过在所有针对该上下文的 OpenGL 调用（例如 gl* 和 CGL*）周围放置互斥锁来同步线程。阻塞的 OpenGL 命令（例如栅栏命令）不会同步线程。

GCD 和 NSOperationQueue 对象都可以在它们选择的线程上执行任务。它们可能专门为该任务创建一个线程，也可能重用现有线程。但在任何情况下，都无法保证哪个线程执行任务。对于 OpenGL 应用程序，这意味着：

- 每个任务在执行任何 OpenGL 命令之前必须设置上下文。

- 应用程序必须确保访问同一上下文的两个任务不允许并发执行。

### 在 OpenGL 应用程序中实现并发的策略

并发 OpenGL 应用程序希望专注于 CPU 并行性，以便 OpenGL 可以向 GPU 提供更多工作。以下是一些在 OpenGL 应用程序中实现并发的推荐策略：

- 将应用程序分解为可以并发执行的 OpenGL 和非 OpenGL 任务。OpenGL 渲染代码作为单个任务执行，因此仍在单个线程中执行。当应用程序有其他需要大量 CPU 处理的任务时，此策略效果最佳。

- 如果性能分析显示应用程序在 OpenGL 内花费了大量 CPU 时间，可以通过启用 OpenGL 引擎中的多线程将部分处理移至另一个线程。此方法的优点是简单：启用多线程 OpenGL 引擎只需几行代码。请参见“多线程 OpenGL”（第 135 页）

- 如果应用程序花费大量 CPU 时间准备发送到 OpenGL 的数据，可以将工作划分为准备渲染数据的任务和向 OpenGL 提交渲染命令的任务。请参见“在工作任务中执行 OpenGL 计算”（第 136 页）

- 如果应用程序有多个可以同时渲染的场景或可以在多个上下文中执行的工作，可以创建多个任务，每个任务一个 OpenGL 上下文。如果上下文可以共享相同的资源，可以在创建上下文时使用上下文共享来共享表面或 OpenGL 对象：显示列表、纹理、顶点和片段程序、顶点数组对象等等。请参见“使用多个 OpenGL 上下文”（第 137 页）

### 多线程 OpenGL

每当应用程序调用 OpenGL 时，渲染器都会处理参数以将其放入硬件可理解的格式。处理这些命令所需的时间因输入是否已采用硬件友好格式而异，但为硬件准备命令始终存在一些开销。

如果应用程序花费大量时间在 OpenGL 内执行计算，并且已经采取措施选择理想的数据格式，则启用 OpenGL 引擎内的多线程可能会带来额外收益。多线程 OpenGL 引擎会自动创建一个工作线程并将部分计算转移到该线程。在多核系统上，这允许在 CPU 上执行的内部 OpenGL 计算与应用程序并行，从而提高性能。同步函数仍会阻塞调用线程。

清单 13-1 显示启用多线程 OpenGL 引擎所需的代码。

```
Listing 13-1 Enabling the multithreaded OpenGL engine
CGLError err = 0;
CGLContextObj ctx = CGLGetCurrentContext();
// Enable the multithreading
err = CGLEnable(ctx, kCGLCPMEngine);
if (err != kCGLNoError )
{
// Multithreaded execution may not be available
// Insert your code to take appropriate action
}
```





> 注意：启用或禁用多线程执行会导致 OpenGL 刷新先前的命令，并产生设置额外线程的开销。你应该在初始化函数中启用或禁用多线程执行，而不是在渲染循环中。

启用多线程是有代价的——OpenGL 必须复制参数以将其传输到工作线程。由于这种开销，你应该始终在启用和禁用多线程的情况下测试你的应用程序，以确定它是否提供了显著的性能提升。

## 在工作任务中执行 OpenGL 计算

某些应用程序在将数据传递给 OpenGL 渲染器之前，会对其数据进行大量计算。例如，应用程序可能会创建新几何体或对现有几何体进行动画处理。在可能的情况下，此类计算应在 OpenGL 内部执行。例如，顶点着色器和变换反馈扩展可能允许你完全在 OpenGL 内部执行这些计算。这利用了 GPU 内部可用的更高并行性，并减少了在应用程序和 OpenGL 之间复制结果的开销。

图 8-3（第 82 页）中描述的方法在更新 OpenGL 对象和执行使用这些对象的渲染命令之间交替进行。OpenGL 在 GPU 上渲染，与在 CPU 上运行的应用程序更新并行。如果在 CPU 上执行的计算所需的处理时间比在 GPU 上更长，那么 GPU 将花费更多时间处于空闲状态。在这种情况下，你可能可以利用多 CPU 系统上的并行性。将 OpenGL 渲染代码拆分为单独的计算和处理任务，并并行运行它们。图 13-1 显示了清晰的分工。一个任务生成数据，由第二个任务消耗并提交给 OpenGL。

图 13-1 CPU 处理和在单独线程上的 OpenGL

![](img/ba609b5db0c9a3d72a83f052078e6400_135_0.png)

为了获得最佳性能，你的应用程序应避免在任务之间复制数据。例如，不要在一个任务中计算数据并将其复制到另一个任务中的顶点缓冲区对象，而是在设置代码中映射顶点缓冲区对象，并直接将指针交给工作任务。

如果你的应用程序可以进一步将修改任务分解为子任务，你可能会看到更好的效果。例如，假设有两个或更多顶点缓冲区，每个都需要在提交绘图命令之前更新。每个缓冲区都可以独立于其他缓冲区重新计算。在此场景中，对每个缓冲区的修改成为一个操作，使用 NSOperationQueue 对象来管理工作：

- 1. 设置当前上下文。
- 2. 映射第一个缓冲区。
- 3. 创建一个 NSOperation 对象，其任务是填充该缓冲区。
- 4. 将该操作排队到操作队列中。
- 5. 对其他缓冲区执行步骤 2 到 4。
- 6. 在操作队列上调用 waitUntilAllOperationsAreFinished。
- 7. 取消映射缓冲区。
- 8. 执行渲染命令。

在多核系统上，多个执行线程可能允许同时填充缓冲区。步骤 7 和 8 甚至可以由排队到同一操作队列的单独操作执行，前提是该操作设置了适当的依赖关系。

## 使用多个 OpenGL 上下文

如果你的应用程序有多个可以并行渲染的场景，你可以为每个需要渲染的场景使用一个上下文。为每个场景创建一个上下文，并将每个上下文分配给一个操作或任务。因为每个任务都有自己的上下文，所有任务都可以并行提交渲染命令。

Apple 特定的 OpenGL API 还提供了在上下文之间共享数据的选项，如图 13-2 所示。共享资源会自动设置为互斥（mutex）对象。请注意，线程 2 将像素缓冲区作为纹理链接到共享状态并绘制到其中。然后，线程 1 可以使用该纹理进行绘制。

## 图 13-2 在单独线程上的两个上下文

![](img/ba609b5db0c9a3d72a83f052078e6400_137_0.png)

这是设计应用程序最复杂的模型。对一个上下文中对象的更改必须被刷新，以便其他上下文能够看到这些更改。同样，当你的应用程序完成对对象的操作时，它必须在退出前刷新这些命令，以确保所有渲染命令都已提交给硬件。

## 线程化 OpenGL 应用程序的指南

遵循这些指南，以确保使用 OpenGL 的应用程序中线程化成功：

- 每个上下文仅使用一个线程。特定上下文的 OpenGL 命令不是线程安全的。你绝不应该同时有多个线程访问单个上下文。
- 不同线程上的上下文可以共享对象资源。例如，一个线程中的上下文修改纹理，而第二个线程中的上下文修改同一纹理是可以接受的。Apple API 提供的共享对象处理会自动防止线程错误。而且，你的应用程序遵循了“每个上下文一个线程”的指南。
- 当你使用 NSOpenGLView 对象并从主线程以外的线程发出 OpenGL 调用时，你必须设置互斥锁定。除非你覆盖默认行为，否则需要互斥锁定，主线程可能需要与视图通信以进行诸如调整大小之类的操作。

使用 Objective-C 进行多线程的应用程序可以使用 CGLLockContext 和 CGLUnlockContext 函数锁定上下文。如果你想在主线程以外的线程中执行渲染，你可以锁定要访问的上下文并安全地执行 OpenGL 命令。锁定调用必须放在所有线程中所有 OpenGL 调用的周围。

CGLLockContext 会阻塞其所在的线程，直到所有其他线程都使用 CGLUnlockContext 函数解锁了同一个上下文。你可以递归地使用 CGLLockContext。特定于上下文的 CGL 调用本身不需要锁定，但你可以通过将一组调用放在 CGLLockContext 和 CGLUnlockContext 之间来保证串行处理。请记住，来自 OpenGL API（由 Khronos OpenGL 工作组提供的 API）的调用需要锁定。

- 跟踪当前上下文。在切换线程时，很容易无意中切换上下文，这会对图形命令的执行产生意想不到的影响。在切换到新创建的线程时，必须设置当前上下文。

## 调优你的 OpenGL 应用程序

在设计和实现你的应用程序后，花些时间分析其性能很重要。调优 OpenGL 应用程序性能的关键是逐步改进应用程序的设计和实现。你可以通过在测量应用程序、识别瓶颈所在以及消除瓶颈之间交替进行来实现这一点。

如果你不熟悉 Macintosh 平台上的一般性能问题，你会想阅读 Getting Started with Performance 和 Performance Overview。Performance Overview 包含对所有应用程序都有用的一般性能提示。它还描述了 Mac OS X 提供的大多数性能工具。

接下来，仔细查看 Instruments。Instruments 将许多测量工具整合到一个全面的性能调优应用程序中。

除了 OpenGL Profiler 之外，还有两个专门用于 OpenGL 开发的工具——OpenGL Driver Monitor 和 OpenGL Shader Builder。OpenGL Driver Monitor 从硬件收集实时数据。OpenGL Shader Builder 对你编写的顶点和片段程序提供即时反馈。

有关这些工具的更多信息，请参见：

- 面向专业图形开发的 OpenGL 工具
- 使用 Shark 进行优化：大回报，小努力
- Instruments 用户指南
- Shark 用户指南
- 使用 OpenGL Profiler 进行实际性能分析
- OpenGL Driver Monitor 用户指南
- OpenGL Shader Builder 用户指南

以下书籍包含许多从 GPU 获得最大性能的技术：

- GPU Gems: Programming Techniques, Tips and Tricks for Real Time Graphics，作者 Randima Fernando。特别是，Graphics Pipeline Performance 是理解如何查找 OpenGL 应用程序中瓶颈的关键文章。
- GPU Gems 2: Programming Techniques for High-Performance Graphics and General-Purpose Computation，作者 Matt Pharr 和 Randima Fernando。

本章主要关注两个主题：

- “收集和分析基准性能数据”（第 142 页）展示了如何使用 top 和 OpenGL Profiler 获取和解释基准性能数据。





"Identifying Bottlenecks with Shark"（第 147 页）讨论了 Shark 性能工具可以揭示的使用模式，这些模式指示了你代码中可能需要改进的位置。

## 收集和分析基准性能数据

分析性能是一个从收集基准数据开始的系统过程。Mac OS X 提供了几个应用程序，你可以使用它们来评估 OpenGL 应用程序的基准性能：

- top 是在 Terminal 窗口中运行的命令行实用程序。你可以使用 top 来评估你的应用程序消耗了多少 CPU 时间。
- OpenGL Profiler 是一个用于确定应用程序在 OpenGL 中花费多少时间的应用程序。它还提供函数跟踪，你可以使用这些跟踪来查找冗余调用。
- OpenGL Driver Monitor 允许你收集 GPU 操作的实时数据，并允许你查看可用渲染器的信息（支持的 OpenGL 扩展、缓冲区模式、采样模式等等）。有关更多信息，请参阅面向专业图形开发的 OpenGL 工具。

本节展示了如何结合使用 top 和 OpenGL Profiler 来分析应将优化工作投入到哪里——是在你的 OpenGL 代码、其他应用程序代码中，还是两者皆是。你将了解如何收集基准数据，以及如何确定 OpenGL 性能与整体应用程序性能之间的关系。

- 1. 启动你的 OpenGL 应用程序。
- 2. 打开一个 Terminal 窗口，并将其与你的应用程序窗口并排放置。
- 3. 在 Terminal 窗口中，键入 top 并按 Return 键。你将看到类似于图 14-1 所示的输出。

top 程序显示应用程序使用的 CPU 时间量。CPU 时间是衡量你的代码需要多少调优的良好基准值。图 14-1 显示了 OpenGL 应用程序 GLCannon1C（高亮显示）的 CPU 时间百分比。请注意，该应用程序利用了 31.5% 的 CPU 资源。

### 图 14-1 top 应用程序生成的输出

![](img/ba609b5db0c9a3d72a83f052078e6400_142_0.png)

- 4. 打开位于 /Developer/Applications/Graphics Tools/ 中的 OpenGL Profiler 应用程序。在出现的窗口中，选择收集跟踪和包含回溯的选项，如图 14-2 所示。

### 图 14-2 OpenGL Profiler 窗口

![](img/ba609b5db0c9a3d72a83f052078e6400_143_0.png)

- 5. 选择“附加到应用程序”选项，然后从应用程序列表中选择你的应用程序。

你可能会在应用程序中看到小的暂停或卡顿，尤其是在 OpenGL Profiler 收集函数跟踪时。这是正常的，不会显著影响性能统计数据。这些故障是由于 OpenGL Profiler 写出的大量数据造成的。

- 6. 单击“挂起”以停止数据收集。
- 7. 通过“视图”菜单打开“统计”和“跟踪”窗口。

图 14-3 提供了“统计”窗口外观的示例。图 14-4（第 146 页）显示了“跟踪”窗口。

图 14-3 底部显示了在 OpenGL 中花费时间的估计百分比。请注意，在此示例中，该值为 28.91%。该数字越高，应用程序在 OpenGL 中花费的时间就越多，通过优化 OpenGL 代码来提高应用程序性能的机会也就越多。

你可以将在 OpenGL 中花费的时间与 CPU 时间结合使用，来计算应用程序时间与 OpenGL 时间的比率。该比率指示应将大部分优化工作投入到哪里。

### 图 14-3 统计窗口

![](img/ba609b5db0c9a3d72a83f052078e6400_144_0.png)

- 8. 在“跟踪”窗口中，查找重复的函数调用以及冗余或不必要的状态更改。

查找具有相同或相似数据的连续函数调用。这些区域通常可以优化。调用次数超过必要次数的函数包括 glTexParameter、glPixelStore、glEnable 和 glDisable。对于大多数应用程序，这些函数可以从设置或状态修改例程中调用一次，并且仅在必要时调用。

通常最好尽可能将状态更改保留在渲染循环之外（在函数跟踪中可以看到相同的状态更改和绘制序列反复出现），并使用单独的例程根据需要调整状态。

查看每个函数调用左侧的时间值，以确定调用的开销。

### 图 14-4 跟踪窗口

![](img/ba609b5db0c9a3d72a83f052078e6400_145_0.png)

使用这些来确定调用的开销

- 9. 确定如果将所有 OpenGL 调用的执行时间减少到零，性能收益将是多少。

例如，获取本节中使用的 GLCarbonC1 应用程序的性能数据，以确定归因于 OpenGL 调用的性能。

| 指标 | 值 |
| --- | --- |
| 总应用程序时间（来自 top） | 31.5% |
| 在 OpenGL 中的总时间（来自 OpenGL Profiler） | 28.91% |

乍一看，你可能会认为优化 OpenGL 代码可以将应用程序性能提高近 29%，从而将总应用程序时间减少 29%。情况并非如此。通过将总 CPU 时间乘以在 OpenGL 中花费的时间百分比来计算理论性能提升。本示例的理论性能改进为：

```
31.5 X .2891 = 9.11%
```

如果 OpenGL 根本不需要执行时间，应用程序将看到 9.11% 的性能提升。因此，如果应用程序以每秒 60 帧（FPS）运行，其性能将如下所示：

```
New FPS = previous FPS * (1 + (% performance increase)) = 60 fps * (1.0911) = 65.47 fps
```

通过将 OpenGL 从 28.91% 减少到 0%，应用程序几乎提高了 5.5 帧每秒。这表明 OpenGL 性能与应用程序性能之间的关系不是非线性的。仅仅减少在 OpenGL 中花费的时间可能会也可能不会在应用程序性能中提供任何明显的好处。

## 使用 OpenGL Driver Monitor 测量停顿

你可以使用 OpenGL Driver Monitor 来测量 CPU 等待 GPU 的时间，如图 14-5 所示。OpenGL Driver Monitor 也有助于分析其他参数。你可以通过单击图中抽屉里的参数名称来选择要监视的参数。

### 图 14-5 OpenGL Driver Monitor 中的图形视图

![](img/ba609b5db0c9a3d72a83f052078e6400_146_0.png)

## 使用 Shark 识别瓶颈

Shark 是一种非常有用的工具，用于识别代码中缓慢且可从优化中受益的位置。一旦掌握基础知识，你就可以在 OpenGL 应用程序中使用它来识别瓶颈。

在使用 Shark 分析 OpenGL 性能时，有三个问题需要注意：

- 代价高昂的数据转换。如果你在分析中注意到 glgProcessPixels 调用（在 libGLImage.dylib 库中）出现，这表明驱动程序没有以最佳方式处理纹理上传。当你的应用程序使用对驱动程序而言是非本机格式的数据进行 glTexImage 或 glTexSubImage 调用时，会使用该调用，这意味着在驱动程序上传数据之前必须先转换数据。你可以通过将数据更改为驱动程序的本机格式来提高性能。请参阅“使用最佳数据类型和格式”（第 90页）。

> 注意：如果你的数据只需要进行通道重排，glgProcessPixels 执行通道重排的速度相当快，尽管不如不需要通道重排时那么快。但非本机数据格式是逐字节转换的，会带来最好避免的性能开销。

- mach_kernel 库中的时间，如果你看到花费时间等待时间戳或等待驱动程序，这表明你的应用程序正在等待 GPU 完成处理。例如，在纹理上传期间会出现这种情况。

- 误导性符号。你可能会看到一个符号，例如 glGetString，它看起来正在耗费时间，但在你的应用程序中不应该耗费时间。这种情况有时会发生，因为系统执行的底层优化在驱动程序侧没有附加任何符号。没有可显示的符号时，Shark 会显示最后一个符号。你需要查找你的应用程序在该符号之前进行的调用，并将注意力集中在那里。你不需要关心在你的调用“下面”进行的调用。





## 按版本划分的旧版 OpenGL 功能

OpenGL 功能随 OpenGL API 的每个版本而变化。本附录描述了每个版本中添加的功能。有关详细信息，请参阅官方 OpenGL 规范。

每个版本的功能都保证可以通过 OpenGL API 使用，即使特定渲染器不支持该版本中的所有扩展。例如，声称支持 OpenGL 1.3 的渲染器可能不会导出 GL_ARB_texture_env_combine 或 GL_EXT_texture_env_combine 扩展。查询渲染器版本和扩展字符串非常重要，以确保渲染器支持您想要使用的任何功能。

> 注意：供应商和 ARB 扩展可能提供类似功能。当特定功能被广泛采用时，可以将其移入核心 OpenGL API。因此，您想要使用的功能可能作为扩展、作为核心 API 的一部分或两者兼有而包含在内。您应仔细阅读扩展和核心 OpenGL 规范以了解差异。此外，当扩展被提升时，与该功能关联的 API 可能会发生变化。有关更多信息，请参阅“确定渲染器支持的 OpenGL 功能”（第 73 页）。

在以下表格中，扩展描述了核心功能所基于的特性。核心功能可能与扩展不相同。例如，将核心纹理交叉栏功能与其所基于的扩展进行比较。

### 1.1 版本

表 A-1 OpenGL 1.1 中添加的功能

| 功能 | 扩展 |
| :--- | :--- |
| 复制纹理和子纹理 | GL_EXT_copy_texture 和 GL_EXT_subtexture |
| 逻辑操作 | GL_EXT_blend_logic_op |
| 多边形偏移 | GL_EXT_polygon_offset |
| 纹理图像格式 | GL_EXT_texture |
| 纹理对象 | GL_EXT_texture_object |
| 纹理代理 | GL_EXT_texture |
| 纹理替换环境 | GL_EXT_texture |
| 顶点数组 | GL_EXT_vertex_array |

OpenGL 规范附录 C 第 9 节中概述了其他一些次要更改。请参阅 http://www.opengl.org。

### 1.2 版本

| 功能 | 扩展 |
|---|---|
| BGRA 像素格式 | GL_EXT_bgra |
| 成像子集（可选） | GL_SGI_color_table、GL_EXT_color_subtable、GL_EXT_convolution、GL_HP_convolution_border_modes、GL_SGI_color_matrix、GL_EXT_histogram、GL_EXT_blend_minmax 和 GL_EXT_blend_subtract |
| 法线重缩放 | GL_EXT_rescale_normal |
| 压缩像素格式 | GL_EXT_packed_pixels |
| 分离镜面颜色 | GL_EXT_separate_specular_color |
| 纹理坐标边缘夹紧 | GL_SGIS_texture_edge_clamp |
| 纹理细节级别控制 | GL_SGIS_texture_lod |
| 三维纹理 | GL_EXT_texture3D |
| 顶点数组绘制元素范围 | GL_EXT_draw_range_elements |

> 注意：成像子集可能不存在于所有实现中；您必须通过检查 ARB_imaging 扩展来验证。

OpenGL 1.2.1 引入了没有特定核心 API 更改的 ARB 扩展。

### 1.3 版本

| 功能 | 扩展 |
|---|---|
| 压缩纹理 | GL_ARB_texture_compression |
| 立方体贴图纹理 | GL_ARB_texture_cube_map |
| 多重采样 | GL_ARB_multisample |
| 多纹理 | GL_ARB_multitexture |
| 纹理添加环境模式 | GL_ARB_texture_env_add |
| 纹理边框夹紧 | GL_ARB_texture_border_clamp |
| 纹理组合环境模式 | GL_ARB_texture_env_combine |
| 纹理 dot3 环境模式 | GL_ARB_texture_env_dot3 |
| 转置矩阵 | GL_ARB_transpose_matrix |

### 1.4 版本

表 A-4 OpenGL 1.4 中添加的功能

| 功能 | 扩展 |
|---|---|
| 自动生成 mipmap | GL_SGIS_generate_mipmap |
| 分离混合函数 | GL_ARB_blend_func_separate |
| 混合平方 | GL_NV_blend_square |
| 深度纹理 | GL_ARB_depth_texture |
| 雾坐标 | GL_EXT_fog_coord |
| 多重绘制数组 | GL_EXT_multi_draw_arrays |
| 点参数 | GL_ARB_point_parameters |
| 次要颜色 | GL_EXT_secondary_color |
| 分离混合函数 | GL_EXT_blend_func_separate、GL_EXT_blend_color |
| 阴影 | GL_ARB_shadow |
| 模板包裹 | GL_EXT_stencil_wrap |
| 纹理交叉栏环境模式 | GL_ARB_texture_env_crossbar |
| 纹理细节级别偏差 | GL_EXT_texture_lod_bias |
| 纹理镜像重复 | GL_ARB_texture_mirrored_repeat |
| 窗口光栅位置 | GL_ARB_window_pos |

### 1.5 版本

| 功能 | 扩展 |
|---|---|
| 缓冲区对象 | GL_ARB_vertex_buffer_object |
| 遮挡查询 | GL_ARB_occlusion_query |
| 阴影函数 | GL_EXT_shadow_funcs |

### 2.0 版本

| 功能 | 扩展 |
|---|---|
| 多重渲染目标 | GL_ARB_draw_buffers |
| 非二次幂纹理 | GL_ARB_texture_non_power_of_two |
| 点精灵 | GL_ARB_point_sprite |
| 分离混合方程 | GL_EXT_blend_equation_separate |
| 分离模板 | GL_ATI_separate_stencil<br>GL_EXT_stencil_two_side |
| 着色语言 | GL_ARB_shading_language_100 |
| 着色器对象 | GL_ARB_shader_objects |
| 着色器程序 | GL_ARB_fragment_shader<br>GL_ARB_vertex_shader |

### 2.1 版本

| 功能 | 扩展 |
|---|---|
| 像素缓冲区对象 | GL_ARB_pixel_buffer_object |
| sRGB 纹理 | GL_EXT_texture_sRGB |

## 将应用程序更新以支持 OpenGL 3.2 核心规范

OpenGL 3.0 规范弃用了 OpenGL 规范早期版本中定义的许多功能领域。OpenGL 3.2 Core 配置文件明确删除了这些弃用功能，并调整了规范的其他部分，以提供精简、清晰的 OpenGL 编程接口。使用本章来帮助您将 Mac OS X 应用程序从这些弃用功能中迁移出来。

### 已删除的功能

从 OpenGL 中删除的功能在 OpenGL 3.2 Core 规范的附录 E 中有所描述，您应将其作为应用程序所需更改的权威指南。以下是发生重大变化的领域摘要：

- 如果您的应用程序使用固定功能管道，则必须重写以改用着色器。
- 如果您的应用程序使用着色器，则必须重写着色器以使用 OpenGL 着色语言 1.5；OpenGL 着色语言早期版本中提供的许多内置着色器变量已从 OpenGL 着色语言 1.5 规范中明确删除。同样，您的应用程序不再可以使用固定功能例程提供顶点数据；所有顶点属性现在都指定为通用顶点属性。
- 您的应用程序必须使用 OpenGL API 显式生成对象名称。
- 必须使用缓冲区对象将顶点数据提供给 OpenGL。
- 早期版本 OpenGL 中的内置矩阵堆栈功能已被删除；您必须使用着色器输入重新创建此功能。
- 辅助缓冲区和累积缓冲区的支持已被删除；请改用帧缓冲区对象。
- 您的应用程序不再作为单个字符串获取扩展列表。相反，您首先获取扩展数量，然后分别获取每个扩展字符串。

### Mac OS X 上的扩展更改

OpenGL 3.2 提供了早期版本的 OpenGL 以前通过扩展提供的功能。当您的应用程序使用 OpenGL 3.2 Core 配置文件时，Mac OS X 上以前支持的其他扩展不再受支持。表 B-1 列出了本指南其他位置描述的扩展；使用此表来确定扩展是否受支持，如果不受支持，则支持哪些等效功能。

表 B-1 本指南中描述的扩展

| 扩展 | 状态 |
| :--- | :--- |
| APPLE_fence | 已弃用。使用 OpenGL 3.2 (Core) 提供的 ARB_Sync 功能。 |
| ARB_vertex_buffer_object | OpenGL 3.2 (Core) 提供的功能。 |
| APPLE_vertex_array_object | 已弃用。使用 OpenGL 3.2 (Core) 提供的 ARB_vertex_array_object 功能。 |
| APPLE_vertex_array_range | 已弃用。使用 OpenGL 3.2 (Core) 提供的 ARB_map_buffer_range 功能。 |
| APPLE_flush_buffer_range | 已弃用。使用 OpenGL 3.2 (Core) 提供的 ARB_map_buffer_range 功能。 |
| APPLE_client_storage | 支持。 |
| APPLE_texture_range | 支持。 |
| ARB_texture_rectangle | OpenGL 3.2 (Core) 提供的功能。 |
| ARB_shader_objects | OpenGL 3.2 (Core) 提供的功能。 |
| ARB_vertex_shader | OpenGL 3.2 (Core) 提供的功能。 |
| ARB_fragment_shader | OpenGL 3.2 (Core) 提供的功能。 |
| EXT_transform_feedback | OpenGL 3.2 (Core) 提供的功能。 |
| EXT_gpu_shader4 | 已弃用。功能包含在 GLSL 1.5 中 |
| EXT_geometry_shader4 | OpenGL 3.2 (Core) 提供的功能。 |
| EXT_bindable_uniform | 已弃用。使用 OpenGL 3.2 (Core) 提供的 ARB_uniform_buffer_object 功能。 |
| ARB_pixel_buffer_object | OpenGL 3.2 (Core) 提供的功能。 |
| EXT_framebuffer_object | 已弃用。使用 OpenGL 3.2 (Core) 提供的 ARB_framebuffer_object 功能。 |
| APPLE_pixel_buffer | 已弃用。改用帧缓冲区对象。 |
| NV_multisample_filter_hint | 已弃用。使用多重采样渲染缓冲区来精确控制多重采样。 |





## 设置 OpenGL 例程的函数指针

OpenGL 例程的函数指针允许您将应用程序部署到多个版本的 Mac OS X 上，无论入口点在链接时还是运行时是否受支持。此做法还为需要在 Mac OS X 和 Windows 上跨平台运行的代码提供支持。

注意：如果您仅在 Mac OS X v10.4 或更高版本中部署应用程序，则无需阅读本章。相反，请考虑替代方案，即设置允许弱链接符号的 gcc 属性。但请记住，弱链接可能会影响应用程序的性能。有关更多信息，请参阅“框架和弱链接”。

本附录讨论了设置和使用函数指针作为 OpenGL 例程入口点所需的任务：

- “获取任意 OpenGL 入口点的函数指针”（第 155 页）展示了如何编写可重用于 Macintosh 平台上任何 OpenGL 应用程序的通用例程。
- “初始化入口点”（第 156 页）介绍了如何声明函数指针类型定义，并使用适合您应用程序的 OpenGL 命令入口点对其进行初始化。

## 获取任意 OpenGL 入口点的函数指针

从 Cocoa 获取 OpenGL 入口点函数的指针相当简单。您可以使用动态加载器函数 NSLookupAndBindSymbol 来获取 OpenGL 入口点的地址。

请记住，获得有效的函数指针意味着该入口点由 OpenGL 框架导出；它并不保证特定例程受支持且可以从应用程序中调用。您仍需按每个渲染器的基础检查 OpenGL 功能，如“检测功能”（第 73 页）中所述。

### 清单 C-1 使用 NSLookupAndBindSymbol 为符号名称获取符号

```
#import <mach-o/dyld.h>
#import <stdint.h>
#import <string.h>

void * MyNSGLGetProcAddress (const char *name)
{
    NSSymbol symbol;
    char *symbolName;
```

# 附录 C
## 设置 OpenGL 例程的函数指针

```
symbolName = malloc (strlen (name) + 2);    // 1
strcpy(symbolName + 1, name);               // 2
symbolName[0] = '_';                        // 3
symbol = NULL;                              // 4
if (NSIsSymbolNameDefined (symbolName))
{
    symbol = NSLookupAndBindSymbol (symbolName);  // 5
    free (symbolName);                      // 5
    return symbol ? NSAddressOfSymbol (symbol) : NULL; // 6
}
```

代码的作用如下：

- 1. 为符号名称加下划线字符（`'_'`）分配存储空间。下划线字符是 UNIX C 符号修饰约定的一部分，因此请确保为其提供存储空间。
- 2. 将符号名称复制到字符串变量中，从第二个字符开始，以留出前缀下划线字符的空间。
- 3. 将下划线字符复制到符号名称字符串的第一个字符。
- 4. 检查符号名称是否已定义，如果已定义，则查找该符号。
- 5. 释放符号名称字符串，因为它不再需要。
- 6. 如果成功，则返回相应的指针；如果不成功，则返回 NULL。在使用此指针之前，您应确保其有效。

## 初始化入口点

清单 C-2 展示了如何使用清单 C-1（第 155 页）中的 MyNSGLGetProcAddress 函数来获取一些 OpenGL 入口点。每个带编号代码行的详细说明出现在清单之后。

### 清单 C-2 使用 MyNSGLGetProcAddress 获取 OpenGL 入口点

```
#import "MyNSGLGetProcAddress.h"    // 1
static void InitEntryPoints (void);
static void DeallocEntryPoints (void);

// Function pointer type definitions
typedef void (*glBlendColorProcPtr)(GLclampf red, GLclampf green,
                                      GLclampf blue, GLclampf alpha);
typedef void (*glBlendEquationProcPtr)(GLenum mode);
typedef void (*glDrawRangeElementsProcPtr)(GLenum mode, GLuint start,
                                           GLuint end, GLsizei count, GLenum type, const GLvoid *indices);

glBlendColorProcPtr    pfglBlendColor = NULL;    // 2
glBlendEquationProcPtr pfglBlendEquation = NULL;
glDrawRangeElementsProcPtr pfglDrawRangeElements = NULL;

static void InitEntryPoints (void)    // 3
{
```

```
pfglBlendColor = (glBlendColorProcPtr) MyNSGLGetProcAddress
    ("glBlendColor");
pfglBlendEquation = (glBlendEquationProcPtr) MyNSGLGetProcAddress
    ("glBlendEquation");
pfglDrawRangeElements = (glDrawRangeElementsProcPtr)MyNSGLGetProcAddress
    ("glDrawRangeElements");
```

```
}
// ........................................
static void DeallocEntryPoints (void)              // 4
{
    pfglBlendColor = NULL;
    pfglBlendEquation = NULL;
    pfglDrawRangeElements = NULL;
}
```

代码的作用如下：

- 1. 导入包含清单 C-1（第 155 页）中 MyNSGLGetProcAddress 函数的头文件。
- 2. 为感兴趣的函数声明函数指针。请注意，每个函数指针都使用前缀 pf 以将其与所指向的函数区分开来。虽然使用此前缀不是强制要求，但最好避免使用确切的函数名称。
- 3. 初始化入口点。此函数反复调用 MyNSGLGetProcAddress 函数，为每个感兴趣的函数（glBlendColor、glBlendEquation 和 glDrawRangeElements）获取函数指针。
- 4. 当不再需要时，将每个函数指针设置为 NULL。

## 文档修订历史

此表描述了 Mac OS X OpenGL 编程指南的更改。

| 日期 | 备注 |
| :--- | :--- |
| 2011-06-06 | 添加了新的上下文选项。 |
| 2010-11-15 | 修复了纹理章节中的一些小错误。 |
| | 更新了关于何时使用每种纹理上传和下载技术的建议。 |
| | 更新了从视图内容创建纹理的代码，以使用更新、支持更好的技术。 |
| 2010-06-14 | 修正了纹理创建代码片段。 |
| 2010-03-24 | 小更新和澄清。 |
| 2010-02-24 | 对 Mac OS X v10.5 和 Mac OS X v10.6 上的 OpenGL 行为进行了重大修订。删除了有关过时和弃用行为的信息。 |
| 2009-08-28 | 修正了代码清单中的错误。像素格式属性列表应以 0 终止，而不是 NULL。一次对 glTexImage2D 的调用具有不正确的参数数量。 |
| 2008-06-09 | 更新了 Cocoa OpenGL 教程，并进行了许多其他小更改。 |
| | 修复了清单 7-1（第 74 页）中的编译错误。 |
| | 添加了“从源图像获取解压缩的原始像素数据”（第 119 页）。 |
| | 更新了指向 OpenGL 扩展的链接。 |
| | 进行了几处小修改。 |
| 2007-12-04 | 修正了小的拼写和技术错误。 |
| | 添加了“确保后备缓冲区内容保持不变”（第 56 页）。 |
| | 修订了“弃用的属性”（第 60 页）。 |
| 2007-08-07 | 修复了几个技术问题。 |
| 2007-05-29 | 修复了损坏的链接。 |
| 2007-05-17 | 修正了代码清单中的几个技术不准确之处。 |
| | 在清单 5-2（第 59 页）中将 attribs 改为 attributes。 |
| | 修复了“绘制到窗口或视图”（第 35 页）中 drawRect 方法的实现。 |
| 2006-12-20 | 修复了小错误。 |
| | 添加了有关 Apple 客户端存储扩展的信息。修复了一个拼写错误。 |
| 2006-11-07 | 添加了有关性能问题和处理器查询的信息。 |
| | 请参阅“确定顶点和片段处理是否在 GPU 上发生”（第 67 页）。 |
| 2006-10-03 | 添加了关于检查 GPU 处理的章节。 |
| | 添加了“确定顶点和片段处理是否在 GPU 上发生”（第 67 页）。 |
| | 修复了代码和文本中的许多小拼写错误。 |
| 2006-09-05 | 修复了小的技术问题。 |
| 2006-07-24 | 在整个文档中进行了小的技术和拼写更改。 |
| | 向“表面绘制顺序指定 OpenGL 表面相对于窗口的位置”（第 67 页）添加了信息。 |
| | 在“下载纹理数据”（第 119 页）中将 glCopyTexSubImage 改为 glCopyTexSubImage2D。 |
| | 对清单 10-6（第 120 页）进行了小的改进。 |
| | 删除了有关 1D 纹理的信息。 |
| 2006-06-28 | 进行了几处小的技术更正。 |
| | 将指向帧缓冲区对象扩展 OpenGL 规范的链接重定向到 SGI 开源网站，该网站托管了此规范的最新版本。 |
| | 从表 A-6（第 152 页）中删除了逻辑操作混合条目，因为此功能在 OpenGL 2.0 中不可用。 |
| 2006-05-23 | 首个版本。 |
| | 本文档取代了 Macintosh OpenGL 编程指南和 AGL 编程指南。 |
| | 本文档包含来自以下技术说明的信息： |
| | TN2007 "The CGDirectDisplay API" |
| | TN2014 "Insights on OpenGL" |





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





- **纹理** 用于修改光栅化片段颜色的图像数据；可以是一维、二维或三维，也可以是立方体贴图。

- **纹理映射** 将纹理应用到基本图元的过程。

- **纹理矩阵** OpenGL 用于将纹理坐标转换为用于插值和纹理查找的坐标的 4 x 4 矩阵。

- **纹理对象** 用于存储与纹理相关的所有数据的不透明数据结构。纹理对象可以包含图像、mipmap 和纹理参数（宽度、高度、内部格式、分辨率、环绕模式等）等内容。

- **顶点** 三维点。一组顶点指定图形的几何形状。顶点可以具有颜色和纹理坐标等多种其他属性。参见顶点数组。

- **顶点数组** 一种数据结构，用于存储指定顶点坐标、纹理坐标、表面法线、RGBA 颜色、颜色索引和边标志等内容的数据块。

- **虚拟屏幕** OpenGL 为成像任务选定的硬件、渲染器和像素格式的组合。当当前虚拟屏幕更改时，当前渲染器通常也会更改。

