# Quartz 2D 编程指南

## 简介

Quartz 2D 是一款先进的二维绘图引擎，可用于 iOS 应用程序开发以及内核之外的所有 Mac OS X 应用程序环境。Quartz 2D 提供低级别、轻量级的 2D 渲染，无论显示或打印设备如何，输出保真度均无与伦比。Quartz 2D 与分辨率和设备无关；使用 Quartz 2D 应用程序编程接口 (API) 进行绘图时，您无需考虑最终目标。

Quartz 2D API 易于使用，并提供对强大功能的访问，例如透明图层、基于路径的绘制、离屏渲染、高级颜色管理、抗锯齿渲染以及 PDF 文档创建、显示和解析。

Quartz 2D API 是 Core Graphics 框架的一部分，因此您可能会看到 Quartz 被称为 Core Graphics，或者简称为 CG。

## 谁应该阅读本文档？

本文档面向需要执行以下任务之一的 iOS 和 Mac OS X 开发者：

- 绘制图形
- 在应用程序中提供图形编辑功能
- 创建或显示位图图像
- 使用 PDF 文档

## 本文档的组织结构

本文档按以下章节组织：

- “Quartz 2D 概述”（第 19 页）描述了页面、绘图目标、Quartz 不透明数据类型、图形状态、坐标和内存管理，并探讨了 Quartz 的“内部工作原理”。
- “图形上下文”（第 29 页）描述了绘图目标的类型，并提供创建各种图形上下文的逐步说明。
- “路径”（第 43 页）讨论构成路径的基本元素，展示如何创建和绘制路径，展示如何设置裁剪区域，并解释混合模式如何影响绘制。
- “颜色和颜色空间”（第 67 页）讨论颜色值和使用 alpha 值实现透明度，并描述如何创建颜色空间、设置颜色、创建颜色对象以及设置渲染意图。
- "Transforms"（第 75 页）描述当前变换矩阵并解释如何修改它，展示如何设置仿射变换，展示如何在用户空间和设备空间之间转换，并提供 Quartz 执行的数学运算的背景信息。
- "Patterns"（第 85 页）定义什么是图案及其组成部分，说明 Quartz 如何渲染它们，并展示如何创建彩色和模板图案。
- "Shadows"（第 101 页）描述什么是阴影，解释其工作原理，并展示如何使用阴影进行绘制。
- "Gradients"（第 105 页）讨论轴向渐变和径向渐变，并展示如何创建和使用 CGShading 和 CGGradient 对象。
- "Transparency Layers"（第 125 页）举例说明透明图层的外观，讨论其工作原理，并提供实现它们的逐步说明。
- "Data Management in Quartz 2D"（第 129 页）讨论如何将数据移入和移出 Quartz。
- "Bitmap Images and Image Masks"（第 135 页）描述位图图像定义的组成部分，并展示如何将位图图像用作 Quartz 绘图原语。它还描述了可用于图像的掩码技术，并展示了在绘制图像时使用混合模式可以实现的各种效果。
- "Core Graphics Layer Drawing"（第 163 页）描述如何创建和使用绘图图层以实现高性能图案绘制或进行离屏绘制。
- "PDF Document Creation, Viewing, and Transforming"（第 173 页）展示如何打开和查看 PDF 文档、对其应用变换、创建 PDF 文件、访问 PDF 元数据、添加链接以及添加安全功能（例如密码保护）。
- "PDF Document Parsing"（第 181 页）描述如何使用 CGPDFScanner 和 CGPDFContentStream 对象解析和检查 PDF 文档。
- "PostScript Conversion"（第 189 页）概述了可在 Mac OS X 中用于将 PostScript 文件转换为 PDF 文档的函数。这些函数在 iOS 中不可用。
- "Text"（第 193 页）描述 Quartz 2D 对文本和字形的低级支持，以及提供更高级别和 Unicode 文本支持的替代方案。它还讨论如何复制字体变体。
- "Glossary"（第 201 页）定义本指南中使用的术语。

## 另请参阅

以下内容是任何使用 Quartz 2D 的人必读的材料：

- Quartz 2D 参考集，按头文件组织，提供 Quartz 2D 应用程序编程接口的完整参考。
- 颜色管理概述是对色彩感知、颜色空间和颜色管理系统原理的简要介绍。
- 邮件列表。加入 quartz-dev 邮件列表以讨论使用 Quartz 2D 时遇到的问题。





《使用 Quartz 编程：Mac OS X 中的 2D 和 PDF 图形》提供了关于使用 Quartz 的深入信息。本书内容涵盖至 Mac OS X v10.4，并在 iOS 推出之前编写。书中包含示例，展示如何支持早期版本的 Mac OS X 以及如何使用 v10.4 中引入的功能。与本书关联的示例代码可从出版商处获取。

# Quartz 2D 概述

Quartz 2D 是一个二维绘图引擎，可在 iOS 环境以及内核之外的所有 Mac OS X 应用程序环境中访问。您可以使用 Quartz 2D 应用程序编程接口 (API) 来访问基于路径的绘制、透明度绘制、渐变、阴影绘制、透明图层、颜色管理、抗锯齿渲染、PDF 文档生成和 PDF 元数据访问等功能。只要有可能，Quartz 2D 就会利用图形硬件的性能。

在 Mac OS X 中，Quartz 2D 可以与所有其他图形和成像技术协同工作——Core Image、Core Video、OpenGL 和 QuickTime。可以使用 QuickTime 函数 GraphicsImportCreateCGImage，从 QuickTime 图形导入器在 Quartz 中创建图像。有关详细信息，请参阅 QuickTime Framework Reference。“在 Mac OS X 中在 Quartz 2D 和 Core Image 之间移动数据”（第 132 页）描述了如何向 Core Image 提供图像，Core Image 是一个支持图像处理的框架。

同样，在 iOS 中，Quartz 2D 可与所有可用的图形和动画技术协同工作，例如 Core Animation、OpenGL ES 和 UIKit 类。

## 页面

Quartz 2D 使用画家模型进行成像。在画家模型中，每个连续的绘图操作都会向输出“画布”（通常称为页面）应用一层“油漆”。页面上的油漆可以通过额外的绘图操作叠加更多油漆来修改。页面上绘制的对象除非通过叠加更多油漆，否则无法修改。此模型允许您从少量强大的基本图元构建极其复杂的图像。

图 1-1 展示了画家模型的工作原理。要获得图中上半部分的图像，先绘制左侧的形状，然后绘制实心形状。实心形状会覆盖第一个形状，遮挡除第一个形状边缘以外的所有部分。图中下半部分的形状绘制顺序相反，先绘制实心形状。如您所见，在画家模型中，绘制顺序非常重要。

### 图 1-1 画家模型

![](img/27813df55b86de1947bd9777af9951a0_19_0.png)

页面可以是真实的纸张（如果输出设备是打印机）；可以是虚拟纸张（如果输出设备是 PDF 文件）；甚至可以是位图图像。页面的确切性质取决于您使用的特定图形上下文。

## 绘图目标：图形上下文

图形上下文是一种不透明数据类型 (CGContextRef)，它封装了 Quartz 用于将图像绘制到输出设备（例如 PDF 文件、位图或显示器上的窗口）的信息。图形上下文内部的信息包括图形绘制参数以及页面上油漆的设备特定表示。Quartz 中的所有对象都绘制到图形上下文中，或由图形上下文包含。

您可以将图形上下文视为绘图目标，如图 1-2 所示。使用 Quartz 绘图时，所有设备特定特性都包含在您使用的特定类型的图形上下文中。换句话说，您只需向同一组 Quartz 绘图例程提供不同的图形上下文，即可将相同的图像绘制到不同的设备。您无需执行任何设备特定计算；Quartz 会为您完成。

### 图 1-2 Quartz 绘图目标

![](img/27813df55b86de1947bd9777af9951a0_20_0.png)

您的应用程序可使用以下图形上下文：

- 位图图形上下文允许您将 RGB 颜色、CMYK 颜色或灰度绘制到位图中。位图是像素的矩形数组（或栅格），每个像素代表图像中的一个点。位图图像也称为采样图像。有关详细信息，请参阅“创建位图图形上下文”（第 35 页）。

- 与位图不同，PDF 文件可能包含多个页面。

- 当您在不同设备上绘制 PDF 文件中的页面时，生成的图像会针对该设备的显示特性进行优化。

- PDF 文件天生分辨率独立——绘制时的大小可以无限增大或减小，而不会牺牲图像细节。位图图像的用户感知质量与位图预期查看的分辨率相关联。

请参阅“创建 PDF 图形上下文”（第 31 页）。

- 窗口图形上下文是您可以用于在窗口中绘图的图形上下文。请注意，由于 Quartz 2D 是图形引擎而不是窗口管理系统，您需要使用某个应用程序框架来获取窗口的图形上下文。有关详细信息，请参阅“在 Mac OS X 中创建窗口图形上下文”（第 29 页）。

- 图层上下文 (CGLayerRef) 是与另一个图形上下文关联的离屏绘图目标。它旨在在将图层绘制到创建它的图形上下文时实现最佳性能。与位图图形上下文相比，图层上下文可能是离屏绘图的更好选择。有关详细信息，请参阅“Core Graphics 图层绘图”（第 163 页）。

- 当您想要在 Mac OS X 中打印时，会将内容发送到由打印框架管理的 PostScript 图形上下文。有关更多信息，请参阅“获取打印用图形上下文”（第 41 页）。

## Quartz 2D 不透明数据类型

除了图形上下文之外，Quartz 2D API 还定义了多种不透明数据类型。由于该 API 是 Core Graphics 框架的一部分，因此数据类型和操作它们的例程都使用 CG 前缀。

Quartz 2D 从不透明数据类型创建对象，您的应用程序对这些对象进行操作以实现特定的绘图输出。图 1-3 显示了当您对 Quartz 2D 提供的三个对象应用绘图操作时可以实现的结果类型。例如：

- 您可以通过创建 PDF 页面对象、向图形上下文应用旋转操作，并请求 Quartz 2D 将页面绘制到图形上下文，来旋转和显示 PDF 页面。

- 您可以通过创建图案对象、定义构成图案的形状，并设置 Quartz 2D 在绘制到图形上下文时将图案用作油漆，来绘制图案。

- 您可以通过创建渐变对象、提供确定渐变中每个点颜色的函数，然后请求 Quartz 2D 将渐变用作填充颜色，来使用轴向或径向渐变填充区域。

### 图 1-3 不透明数据类型是 Quartz 2D 中绘图基本图元的基础

![](img/27813df55b86de1947bd9777af9951a0_21_0.png)

Quartz 2D 中可用的不透明数据类型包括以下内容：

- CGPathRef，用于矢量图形，用于创建您填充或描边的路径。有关详细信息，请参阅“路径”（第 43 页）。

- CGImageRef，用于表示基于您提供的采样数据的位图图像和位图图像掩码。有关详细信息，请参阅“位图图像和图像掩码”（第 135 页）。

- CGLayerRef，用于表示可用于重复绘制（例如背景或图案）和离屏绘制的绘图层。有关详细信息，请参阅“Core Graphics 图层绘图”（第 163 页）。

- CGPatternRef，用于重复绘制。有关详细信息，请参阅“图案”（第 85 页）。

- CGShadingRef 和 CGGradientRef，用于绘制渐变。有关详细信息，请参阅“渐变”（第 105 页）。

- CGFunctionRef，用于定义接受任意数量浮点参数的回调函数。在为渐变创建渐变时，您会使用此数据类型。有关详细信息，请参阅“渐变”（第 105 页）。

- CGColorRef 和 CGColorSpaceRef，用于告知 Quartz 如何解释颜色。有关详细信息，请参阅“颜色和颜色空间”（第 67 页）。

- CGImageSourceRef 和 CGImageDestinationRef，您使用它们将数据移入和移出 Quartz。有关详细信息，请参阅“Quartz 2D 中的数据管理”（第 129 页）和 Image I/O Programming Guide。

- CGFontRef，用于绘制文本。有关详细信息，请参阅“文本”（第 193 页）。

- CGPDFDictionaryRef、CGPDFObjectRef、CGPDFPageRef、CGPDFStream、CGPDFStringRef 和 CGPDFArrayRef，用于访问 PDF 元数据。有关详细信息，请参阅“PDF 文档创建、查看和转换”（第 173 页）。

- CGPDFScannerRef 和 CGPDFContentStreamRef，用于解析 PDF 元数据。有关详细信息，请参阅“PDF 文档解析”（第 181 页）。

- CGPSConverterRef，用于将 PostScript 转换为 PDF。它在 iOS 中不可用。有关详细信息，请参阅“PostScript 转换”（第 189 页）。

## 图形状态

Quartz 根据当前图形状态中的参数修改绘图操作的结果。图形状态包含原本会作为参数传递给绘图例程的参数。向图形上下文绘图的例程会查询图形状态，以确定如何呈现其结果。例如，当您调用函数设置填充颜色时，您正在修改存储在当前图形状态中的值。当前图形状态中其他常用元素包括线宽、当前位置和文本字体大小。

图形上下文包含一个图形状态堆栈。当 Quartz 创建图形上下文时，堆栈为空。当您保存图形状态时，Quartz 会将当前图形状态的副本压入堆栈。当您恢复图形状态时，Quartz 会将堆栈顶部的图形状态弹出。弹出的状态将成为当前图形状态。

要保存当前图形状态，请使用函数 CGContextSaveGState 将当前图形状态的副本压入堆栈。要恢复先前保存的图形状态，请使用函数 CGContextRestoreGState 将当前图形状态替换为堆栈顶部的图形状态。

请注意，当前绘图环境的并非所有方面都是图形状态的元素。例如，当前路径不被视为图形状态的一部分，因此在调用函数 CGContextSaveGState 时不会保存它。调用此函数时保存的图形状态参数列于表 1-1 中。





**表 1-1 与图形状态相关的参数**

| 参数 | 本章讨论 |
|---|---|
| 当前变换矩阵 (CTM) | "变换" (第 75 页) |
| 裁剪区域 | "路径" (第 43 页) |
| 线条：宽度、连接、端点、虚线、斜接限制 | "路径" (第 43 页) |
| 曲线估算精度（平坦度） | "路径" (第 43 页) |
| 抗锯齿设置 | "图形上下文" (第 29 页) |
| 颜色：填充和描边设置 | "颜色和颜色空间" (第 67 页) |
| Alpha 值（透明度） | "颜色和颜色空间" (第 67 页) |
| 渲染意图 | "颜色和颜色空间" (第 67 页) |
| 颜色空间：填充和描边设置 | "颜色和颜色空间" (第 67 页) |
| 文本：字体、字体大小、字符间距、文本绘制模式 | "文本" (第 193 页) |
| 混合模式 | "路径" (第 43 页) 和 "位图图像和图像掩码" (第 135 页) |

## Quartz 2D 坐标系统

如图 1-4 所示，坐标系定义了用于表示页面上要绘制的对象的位置和大小的位置范围。您在用户空间坐标系（更简单地说，即**用户空间**）中指定图形的位置和大小。坐标定义为浮点数值。

![](img/27813df55b86de1947bd9777af9951a0_23_0.png)

由于不同设备具有不同的底层成像能力，图形的位置和大小必须以与设备无关的方式定义。例如，屏幕显示设备可能每英寸最多可显示 96 个像素，而打印机可能每英寸可显示 300 个像素。如果在设备级别定义坐标系（在此示例中，为 96 个像素或 300 个像素），则在该空间中绘制的对象在其他设备上再现时会出现可见的失真。它们会显得过大或过小。

Quartz 通过一个独立的坐标系——用户空间——使用当前变换矩阵（即 CTM）将其映射到输出设备的坐标系——设备空间——来实现与设备无关性。矩阵是一种用于高效描述一组相关方程的数学构造。当前变换矩阵是一种称为仿射变换的特殊矩阵类型，它通过应用平移、旋转和缩放操作（移动、旋转和调整坐标系大小的计算）将点从一个坐标空间映射到另一个坐标空间。

当前变换矩阵还有第二个用途：它允许您转换对象的绘制方式。例如，要绘制旋转 45 度的方框，您需要在绘制方框之前旋转页面的坐标系（即 CTM）。Quartz 使用旋转后的坐标系绘制到输出设备。

用户空间中的点由坐标对 (x,y) 表示，其中 x 表示沿水平轴（左右）的位置，y 表示沿垂直轴（上下）的位置。用户坐标空间的原点是点 (0,0)。原点位于页面的左下角，如图 1-4（第 24 页）所示。在 Quartz 的默认坐标系中，x 轴值从页面左侧向右侧移动时增加。y 轴值从页面底部向顶部移动时增加。

某些技术使用与 Quartz 不同的默认坐标系来设置其图形上下文。相对于 Quartz，这样的坐标系是修改后的坐标系，在执行某些 Quartz 绘图操作时必须对其进行补偿。最常见的修改后的坐标系将原点放在上下文的右上角，并将 y 轴更改为指向页面底部。您可能会看到使用此特定坐标系的几个位置如下：

- 在 Mac OS X 中，重写其 isFlipped 方法以返回 YES 的 NSView 子类。
- 在 iOS 中，由 UIView 返回的绘图上下文。
- 在 iOS 中，通过调用 UIGraphicsBeginImageContextWithOptions 函数创建的绘图上下文。

UIKit 返回带有修改后坐标系的 Quartz 绘图上下文的原因是，UIKit 使用不同的默认坐标约定；它将变换应用到其创建的 Quartz 上下文，以使其符合其约定。如果您的应用程序希望使用相同的绘制例程同时绘制到 UIView 对象和 PDF 图形上下文（由 Quartz 创建并使用默认坐标系），则需要应用一个变换，使 PDF 图形上下文接收相同的修改后坐标系。为此，请应用一个将原点平移到 PDF 上下文左上角并将 y 坐标缩放为 -1 的变换。

使用缩放变换对 y 坐标取负会改变 Quartz 绘图中的一些约定。例如，如果您调用 CGContextDrawImage 将图像绘制到上下文中，则在将图像绘制到目标时，图像会被变换修改。同样，路径绘制例程接受参数，用于指定在默认坐标系中是按顺时针还是逆时针方向绘制弧。如果坐标系被修改，结果也会被修改，就像图像在镜子中反射一样。在图 1-5 中，向 Quartz 传递相同的参数会在默认坐标系中产生顺时针弧，在 y 坐标被变换取负后产生逆时针弧。

## 图 1-5 修改坐标系会创建镜像图像。

![](img/27813df55b86de1947bd9777af9951a0_25_0.png)

flipped_coordinates.eps
Cocoa 绘图
Apple 公司
2006 年 2 月 9 日

由您的应用程序负责调整其对带有应用变换的上下文所做的任何 Quartz 调用。例如，如果您希望图像或 PDF 正确绘制到图形上下文中，您的应用程序可能需要临时调整图形上下文的 CTM。在 iOS 中，如果您使用 UIImage 对象封装您创建的 CGImage 对象，则无需修改 CTM。UIImage 对象会自动补偿 UIKit 应用的修改后坐标系。

> **重要**：如果您计划编写直接针对 iOS 上 Quartz 的应用程序，则理解上述讨论至关重要，但这还不够。在 iOS 3.2 及更高版本中，当 UIKit 为您的应用程序创建绘图上下文时，它还会对上下文进行其他更改以匹配默认的 UIKit 约定。特别是，不受 CTM 影响的图案和阴影会单独进行调整，以使其约定与 UIKit 的坐标系匹配。在这种情况下，您的应用程序无法使用等效于 CTM 的机制来更改由 Quartz 创建的上下文以匹配由 UIKit 提供的上下文的行为；您的应用程序必须识别其正在绘制到哪种上下文，并调整其行为以匹配上下文的预期。

## 内存管理：对象所有权

Quartz 使用 Core Foundation 内存管理模型，其中对象是引用计数的。创建时，Core Foundation 对象的引用计数初始为 1。您可以通过调用保留对象的函数来增加引用计数，并通过调用释放对象的函数来减少引用计数。当引用计数减少到 0 时，对象会被释放。此模型允许对象安全地共享对其他对象的引用。

请记住以下几条简单规则：

- 如果您创建或复制对象，则您拥有该对象，因此必须释放它。也就是说，一般来说，如果您从名称中包含“Create”或“Copy”的函数获取对象，则在使用完毕后必须释放该对象。否则，会导致内存泄漏。
- 如果您从名称中不包含“Create”或“Copy”的函数获取对象，则您不拥有对该对象的引用，且不得释放它。该对象将由其所有者在将来的某个时间点释放。
- 如果您不拥有对象但需要保留它，则必须保留它并在使用完毕后释放它。您使用特定于对象的 Quartz 2D 函数来保留和释放该对象。例如，如果您创建 CGColorSpace 对象，则使用 CGColorSpaceRetain 和 CGColorSpaceRelease 函数根据需要保留和释放该对象。您也可以使用 Core Foundation 函数 CFRetain 和 CFRelease，但必须小心不要将 NULL 传递给这些函数。





# 图形上下文

图形上下文表示绘制目标。它包含绘制参数以及绘制系统执行后续任何绘制命令所需的所有设备特定信息。图形上下文定义基本绘制属性，例如绘制时使用的颜色、裁剪区域、线宽和样式信息、字体信息、合成选项以及其他几项。

可以使用Quartz上下文创建函数，或使用Mac OS X框架或iOS中UIKit框架提供的高级函数来获取图形上下文。Quartz为各种Quartz图形上下文（包括位图和PDF）提供函数，可用于创建自定义内容。

本章将向你展示如何为各种绘制目标创建图形上下文。图形上下文在代码中由数据类型`CGContextRef`表示，这是一个不透明数据类型。获取图形上下文后，可以使用Quartz 2D函数向上下文绘制、对上下文执行操作（例如平移），并更改图形状态参数，如线宽和填充颜色。

## 在iOS中向视图图形上下文绘制

在iOS应用中向屏幕绘制时，需设置一个`UIView`对象并实现其`drawRect:`方法来执行绘制。当视图在屏幕上可见且其内容需要更新时，会调用视图的`drawRect:`方法。在调用自定义`drawRect:`方法之前，视图对象会自动配置其绘制环境，以便代码立即开始绘制。作为此配置的一部分，`UIView`对象会为当前绘制环境创建一个图形上下文（一个`CGContextRef`不透明类型）。你可以在`drawRect:`方法中通过调用UIKit函数`UIGraphicsGetCurrentContext`来获取此图形上下文。

UIKit中使用的默认坐标系与Quartz使用的坐标系不同。在UIKit中，原点位于左上角，正y值向下指向。`UIView`对象通过将原点平移到视图左上角并将y轴乘以-1进行反转，来修改Quartz图形上下文的CTM以匹配UIKit约定。有关修改后的坐标系及其对自有绘制代码影响的更多信息，请参阅“Quartz 2D 坐标”（第24页）。

`UIView`对象在 _iOS 视图编程指南_ 中有详细描述。

## 在Mac OS X中创建窗口图形上下文

在Mac OS X中绘制时，需要创建适合所使用框架的窗口图形上下文。Quartz 2D API本身不提供获取窗口图形上下文的函数。相反，你使用Cocoa框架来获取在Cocoa中创建的窗口的上下文。你可以使用以下代码行在Cocoa应用程序的drawRect:例程中获取Quartz图形上下文：

```
CGContextRef myContext = [[NSGraphicsContext currentContext] graphicsPort];
```

currentContext方法返回当前线程的NSGraphicsContext实例。graphicsPort方法返回接收器所表示的低级平台特定图形上下文，即Quartz图形上下文。（不要被方法名称混淆；它们是历史遗留名称。）有关更多信息，请参阅NSGraphics 类参考。

获取图形上下文后，可以在Cocoa应用程序中调用任何Quartz 2D绘制函数。还可以将Quartz 2D调用与Cocoa绘制调用混合使用。可以通过查看图2-1来了解Quartz 2D向Cocoa视图绘制的示例。该绘制包含两个重叠的矩形，一个是不透明的红色矩形，另一个是半透明的蓝色矩形。你将在“颜色和颜色空间”（第67页）中了解更多关于透明度的内容。控制能“看透”颜色的程度是Quartz 2D的标志性功能之一。

### 图2-1 包含Quartz绘制的Cocoa框架中的视图

![](img/27813df55b86de1947bd9777af9951a0_29_0.png)

要创建图2-1中的绘制，首先创建一个Cocoa应用程序Xcode项目。在Interface Builder中，将自定义视图拖到窗口并对其进行子类化。然后为子类化的视图编写实现，类似于清单2-1所示。在此示例中，子类化的视图名为MyQuartzView。视图的drawRect:方法包含所有Quartz绘制代码。每个带编号代码行的详细说明出现在清单之后。

> 注意：NSView 类的 drawRect: 方法会在每次需要绘制视图时自动调用。有关重写 drawRect: 方法的更多信息，请参阅 NSView 类参考。

### 清单2-1 向窗口图形上下文绘制

```
@implementation MyQuartzView

- (id)initWithFrame:(NSRect)frameRect
{
    self = [super initWithFrame:frameRect];
    return self;
}

- (void)drawRect:(NSRect)rect
{
    CGContextRef myContext = [[NSGraphicsContext
        currentContext] graphicsPort];    // 1

    // ************** Your drawing code here **************    // 2
    CGContextSetRGBFillColor (myContext, 1, 0, 0, 1);    // 3
    CGContextFillRect (myContext, CGRectMake (0, 0, 200, 100 ));    // 4
    CGContextSetRGBFillColor (myContext, 0, 0, 1, .5);    // 5
    CGContextFillRect (myContext, CGRectMake (0, 0, 100, 200));    // 6
}
@end
```

代码的作用如下：

- 1. 为视图获取图形上下文。
- 
- 2. 此处插入绘制代码。以下四行代码是使用Quartz 2D函数的示例。
- 
- 3. 设置完全不透明的红色填充颜色。有关颜色和alpha（用于设置不透明度）的信息，请参阅“颜色和颜色空间”（第67页）。
- 
- 4. 填充原点为(0,0)、宽度为200、高度为100的矩形。有关绘制矩形的信息，请参阅“路径”（第43页）。
- 
- 5. 设置半透明的蓝色填充颜色。
- 
- 6. 填充原点为(0,0)、宽度为100、高度为200的矩形。

## 创建PDF图形上下文

创建PDF图形上下文并向其绘制时，Quartz会将绘制记录为写入文件的一系列PDF绘制命令。你需要提供PDF输出位置和默认媒体框（指定页面边界的矩形）。图2-2显示了向PDF图形上下文绘制然后在预览中打开生成的PDF的结果。

### 图2-2 使用CGPDFContextCreateWithURL创建的PDF

![](img/27813df55b86de1947bd9777af9951a0_31_0.png)

Quartz 2D API提供两个用于创建PDF图形上下文的函数：

- CGPDFContextCreateWithURL，当你想要以Core Foundation URL指定PDF输出位置时使用此函数。清单2-2（第32页）展示了如何使用此函数创建PDF图形上下文。
- CGPDFContextCreate，当你想要将PDF输出发送到数据消费者时使用此函数。（有关更多信息，请参阅“Quartz 2D 中的数据管理”（第129页）。）清单2-3（第33页）展示了如何使用此函数创建PDF图形上下文。

每个清单之后都会跟随每个带编号代码行的详细说明。

> iOS 注意：iOS 中的 PDF 图形上下文使用 Quartz 提供的默认坐标系，不应用变换来匹配 UIKit 坐标系。如果应用程序计划在 PDF 图形上下文与 UIView 对象提供的图形上下文之间共享绘制代码，则应用程序应修改 PDF 图形上下文的 CTM 以修改坐标系。请参阅“Quartz 2D 坐标”（第24页）。

### 清单2-2 调用CGPDFContextCreateWithURL创建PDF图形上下文

```
CGContextRef MyPDFContextCreate (const CGRect *inMediaBox,
                                     CFStringRef path)
{
    CGContextRef myOutContext = NULL;
    CFURLRef url;
```





```c
url = CFURLCreateWithFileSystemPath (NULL,
                                     path,
                                     kCFURLPOSIXPathStyle,
                                     false);

if (url != NULL) {
    myOutContext = CGPDFContextCreateWithURL (url,
                                              inMediaBox,
                                              NULL);
    CFRelease(url);
}
return myOutContext;
}
```

代码的作用如下：

- 1. 调用 Core Foundation 函数，从传递给 MyPDFContextCreate 函数的 CFString 对象创建 CFURL 对象。将 NULL 作为第一个参数传递以使用默认分配器。您还需要指定路径样式，在此示例中为 POSIX 风格的路径名。

- 2. 调用 Quartz 2D 函数，使用刚刚创建的 PDF 位置（作为 CFURL 对象）和指定 PDF 边界的矩形来创建 PDF 图形上下文。该矩形（CGRect）已传递给 MyPDFContextCreate 函数，是 PDF 的默认页面介质边界框。

- 3. 释放 CFURL 对象。

- 4. 返回 PDF 图形上下文。调用者在不再需要图形上下文时必须将其释放。

## 清单 2-3 调用 CGPDFContextCreate 创建 PDF 图形上下文

```c
CGContextRef MyPDFContextCreate (const CGRect *inMediaBox,
                                 CFStringRef path)
{
    CGContextRef    myOutContext = NULL;
    CFURLRef        url;
    CGDataConsumerRef dataConsumer;

    url = CFURLCreateWithFileSystemPath (NULL,
                                         path,
                                         kCFURLPOSIXPathStyle,
                                         false);

    if (url != NULL)
    {
        dataConsumer = CGDataConsumerCreateWithURL (url);
        if (dataConsumer != NULL)
        {
            myOutContext = CGPDFContextCreate (dataConsumer,
                                               inMediaBox,
                                               NULL);
            CGDataConsumerRelease (dataConsumer);
        }
        CFRelease(url);
    }
    return myOutContext;
}
```

代码的作用如下：

- 1. 调用 Core Foundation 函数，从传递给 MyPDFContextCreate 函数的 CFString 对象创建 CFURL 对象。将 NULL 作为第一个参数传递以使用默认分配器。您还需要指定路径样式，在此示例中为 POSIX 风格的路径名。

- 2. 使用 CFURL 对象创建 Quartz 数据消费者对象。如果您不想使用 CFURL 对象（例如，您希望将 PDF 数据放置在 CFURL 对象无法指定的位置），则可以改为从应用程序中实现的一组回调函数创建数据消费者。有关更多信息，请参见“Quartz 2D 中的数据管理”（第 129 页）。

- 3. 调用 Quartz 2D 函数创建 PDF 图形上下文，将数据消费者和传递给 MyPDFContextCreate 函数的矩形（CGRect 类型）作为参数传递。该矩形是 PDF 的默认页面介质边界框。

- 4. 释放数据消费者。

- 5. 释放 CFURL 对象。

- 6. 返回 PDF 图形上下文。调用者在不再需要图形上下文时必须将其释放。

列表 2-4 演示了如何调用 MyPDFContextCreate 例程并向其绘制。每行带编号代码的详细说明出现在列表之后。

## 清单 2-4 绘制 PDF 图形上下文

```c
CGRect mediaBox;
// 1
mediaBox = CGRectMake (0, 0, myPageWidth, myPageHeight);
// 2
myPDFContext = MyPDFContextCreate (&mediaBox, CFSTR("test.pdf")); // 3

CFStringRef myKeys[1];
// 4
CFTypeRef myValues[1];
myKeys[0] = kCGPDFContextMediaBox;
myValues[0] = (CFTypeRef) CFDataCreate(NULL, (const UInt8 *)&mediaBox, sizeof(CGRect));
CFDictionaryRef pageDictionary = CFDictionaryCreate(NULL, (const void **)myKeys, 1, (const void **)myValues, &kCFTypeDictionaryKeyCallBacks, &kCFTypeDictionaryValueCallBacks);
CGPDFContextBeginPage(myPDFContext, &pageDictionary);
// 5
// ************** Your drawing code here ***************
// 6
CGContextSetRGBFillColor (myPDFContext, 1.0, 0.0, 0.1);
CGContextFillRect (myPDFContext, CGRectMake (0, 0, 200, 100 ));
CGContextSetRGBFillColor (myPDFContext, 0.0, 1.0, .5);
CGContextFillRect (myPDFContext, CGRectMake (0, 0, 100, 200 ));
CGPDFContextEndPage(myPDFContext);
// 7
CFRelease(pageDictionary);
// 8
CFRelease(myValues[0]);
CGContextRelease(myPDFContext);
```

代码的作用如下：

- 1. 声明一个用于定义 PDF 介质框的矩形变量。

- 2. 将介质框的原点设置为 (0, 0)，宽度和高度设置为应用程序提供的变量。

- 3. 调用函数 MyPDFContextCreate（参见列表 2-3（第 33 页））以获取 PDF 图形上下文，提供介质框和路径名。宏 CFSTR 将字符串转换为 CFStringRef 数据类型。

- 4. 使用页面选项设置一个字典。在此示例中，仅指定介质框。您无需传递用于设置 PDF 图形上下文的相同矩形。此处添加的介质框将覆盖您传递以设置 PDF 图形上下文的矩形。

- 5. 发出页面开始的信号。此函数用于面向页面的图形，即 PDF 绘图。

- 6. 调用 Quartz 2D 绘图函数。请将此处及以下四行代码替换为适合您应用程序的绘图代码。

- 7. 发出 PDF 页面结束的信号。

- 8. 在不再需要字典和 PDF 图形上下文时将其释放。

您可以将适合您应用程序的任何内容写入 PDF——图像、文本、路径绘制——并且可以添加链接和加密。有关更多信息，请参见“PDF 文档创建、查看和转换”（第 173 页）。

## 创建位图图形上下文

位图图形上下文接受指向包含位图存储空间的内存缓冲区的指针。当您向位图图形上下文绘制时，缓冲区会被更新。释放图形上下文后，您将获得一个完全更新的位图，其像素格式为您指定的格式。

注意：位图图形上下文有时用于离屏绘制。在决定为此目的使用位图图形上下文之前，请参见“Core Graphics 层绘制”（第 163 页）。（CGLayer 对象（CGLayerRef）针对离屏绘制进行了优化，因为 Quartz 在可能的情况下会将层缓存在显卡上。）

iOS 注意：iOS 应用程序应使用函数 UIGraphicsBeginImageContextWithOptions，而不是使用此处描述的低级 Quartz 函数。如果您的应用程序使用 Quartz 创建离屏位图，则位图图形上下文使用的坐标系是默认 Quartz 坐标系。相比之下，如果您的应用程序通过调用函数 UIGraphicsBeginImageContextWithOptions 创建图像上下文，UIKit 会将相同的变换应用于上下文的坐标系，就像对 UIView 对象的图形上下文所做的那样。这使您的应用程序可以为两者使用相同的绘图代码，而无需担心不同的坐标系。虽然您的应用程序可以手动调整坐标变换矩阵以获得正确结果，但实际上这样做没有性能优势。

您使用函数 CGBitmapContextCreate 创建位图图形上下文。此函数接受以下参数：

- data. 提供指向内存中您希望渲染绘图的目标的指针。此内存块的大小应至少为 (bytesPerRow*height) 字节。

- width. 指定位图的宽度（以像素为单位）。

- height. 指定位图的高度（以像素为单位）。

- bitsPerComponent. 指定内存中每个像素组件使用的位数。例如，对于 32 位像素格式和 RGB 颜色空间，您将指定每个组件 8 位的值。请参见“支持的像素格式”（第 39 页）。

- bytesPerRow. 指定每行位图使用的内存字节数。

提示：创建位图图形上下文时，如果确保 data 和 bytesPerRow 按 16 字节对齐，将获得最佳性能。

- colorspace. 位图上下文使用的颜色空间。创建位图图形上下文时，您可以提供 Gray、RGB、CMYK 或 NULL 颜色空间。有关颜色空间和颜色管理原则的详细信息，请参见颜色管理概述。有关在 Quartz 中创建和使用颜色空间的信息，请参见“颜色和颜色空间”（第 67 页）。有关支持的颜色空间的信息，请参见“位图图像和图像掩码”（第 135 页）章中的“颜色空间和位图布局”（第 137 页）。

- bitmapInfo. 位图布局信息，表示为 CGBitmapInfo 常量，用于指定位图是否应包含 alpha 分量、像素中 alpha 分量的相对位置（如果有）、alpha 分量是否预乘，以及颜色分量是整数还是浮点值。有关这些常量的详细信息、何时使用每个常量，以及位图图形上下文和图像的 Quartz 支持像素格式，请参见“位图图像和图像掩码”（第 135 页）章中的“颜色空间和位图布局”（第 137 页）。

列表 2-5 演示了如何创建位图图形上下文。当您向生成的位图图形上下文绘制时，Quartz 会将您的绘图记录为指定内存块中的位图数据。每行带编号代码的详细说明出现在列表之后。





## 清单 2-5 创建位图图形上下文

```
CGContextRef MyCreateBitmapContext (int pixelsWide,
                                    int pixelsHigh)
{
    CGContextRef context = NULL;
    CGColorSpaceRef colorSpace;
    void * bitmapData;
    int bitmapByteCount;
    int bitmapBytesPerRow;

    bitmapBytesPerRow = (pixelsWide * 4);
    bitmapByteCount = (bitmapBytesPerRow * pixelsHigh); // 1

    colorSpace = CGColorSpaceCreateWithName(kCGColorSpaceGenericRGB); // 2
    bitmapData = calloc( bitmapByteCount ); // 3
    if (bitmapData == NULL)
    {
        fprintf (stderr, "Memory not allocated!");
        return NULL;
    }

    context = CGBitmapContextCreate (bitmapData, // 4
                                     pixelsWide,
                                     pixelsHigh,
                                     8, // bits per component
                                     bitmapBytesPerRow,
                                     colorSpace,
                                     kCGImageAlphaPremultipliedLast);

    if (context== NULL)
    {
        free (bitmapData); // 5
        fprintf (stderr, "Context not created!");
        return NULL;
    }

    CGColorSpaceRelease( colorSpace ); // 6

    return context; // 7
}
```

代码的作用如下：

- 1. 声明一个变量来表示每行的字节数。本示例中的位图中每个像素由 4 字节表示；红、绿、蓝和 alpha 各 8 位。

- 2. 创建一个通用 RGB 颜色空间。你也可以创建 CMYK 颜色空间。有关详细信息以及通用颜色空间与设备相关颜色空间的讨论，请参见“颜色和颜色空间”（第 67 页）。

- 3. 调用 calloc 函数来创建并清除一块用于存储位图数据的内存。本示例创建一个 32 位 RGBA 位图（即每个像素 32 位的数组，每个像素包含红、绿、蓝和 alpha 信息，各 8 位。位图中的每个像素占用 4 字节内存。在 Mac OS X 10.6 和 iOS 4 中，可以省略此步骤——如果将 NULL 作为位图数据传递，Quartz 会自动为位图分配空间。

- 4. 创建一个位图图形上下文，提供位图数据、位图的宽度和高度、每个分量的位数、每行的字节数、颜色空间，以及一个指定位图是否应包含 alpha 通道及其在像素中相对位置的常量。常量 kCGImageAlphaPremultipliedLast 表示 alpha 分量存储在每个像素的最后一个字节中，且颜色分量已乘以此 alpha 值。有关预乘 alpha 的更多信息，请参见“alpha 值”（第 68 页）。

- 5. 如果出于某种原因未创建上下文，则释放为位图数据分配的内存。

- 6. 释放颜色空间。

- 7. 返回位图图形上下文。调用者必须在不再需要图形上下文时将其释放。

清单 2-6 展示了调用 MyCreateBitmapContext 来创建位图图形上下文、使用位图图形上下文创建 CGImage 对象，然后将生成的图像绘制到窗口图形上下文的代码。图 2-3（第 39 页）显示了绘制到窗口的图像。每个带编号代码行的详细解释在清单之后。

## 清单 2-6 绘制到位图图形上下文

```
CGRect myBoundingBox; // 1
myBoundingBox = CGRectMake (0, 0, myWidth, myHeight); // 2
myBitmapContext = MyCreateBitmapContext (400, 300); // 3
// ************ Your drawing code here ************ // 4
CGContextSetRGBFillColor (myBitmapContext, 1, 0, 0, 1);
CGContextFillRect (myBitmapContext, CGRectMake (0, 0, 200, 100));
CGContextSetRGBFillColor (myBitmapContext, 0, 0, 1, .5);
myImage = CGBitmapContextCreateImage (myBitmapContext); // 5
CGContextDrawImage(myContext, myBoundingBox, myImage); // 6
char *bitmapData = CGBitmapContextGetData(myBitmapContext); // 7
CGContextRelease (myBitmapContext); // 8
if (bitmapData) free(bitmapData); // 9
CGImageRelease(myImage); // 10
```

代码的作用如下：

- 1. 声明一个变量来存储边界框的原点和尺寸，Quartz 将把从位图图形上下文创建的图像绘制到该边界框中。

- 2. 将边界框的原点设置为 (0, 0)，宽度和高度设置为先前声明的变量（但这些变量的声明未在此代码中显示）。

- 3. 调用应用程序提供的函数 MyCreateBitmapContext（参见清单 2-5（第 37 页））来创建宽 400 像素、高 300 像素的位图上下文。你可以使用适合你的应用程序的任何尺寸来创建位图图形上下文。

- 4. 调用 Quartz 2D 函数向位图图形上下文绘图。你将用适合你的应用程序的绘图代码替换此处及接下来四行代码。

- 5. 从位图图形上下文创建一个 Quartz 2D 图像（CGImageRef）。

- 6. 将图像绘制到边界框指定的窗口图形上下文位置。边界框指定了在用户空间中绘制图像的位置和尺寸。

本示例未显示窗口图形上下文的创建。有关如何创建窗口图形上下文的信息，请参见“在 Mac OS X 中创建窗口图形上下文”（第 29 页）。

- 7. 获取与位图图形上下文关联的位图数据。

- 8. 在不再需要位图图形上下文时将其释放。

- 9. 如果位图数据存在，则释放它。

- 10. 在不再需要图像时将其释放。

## 图 2-3 从位图图形上下文创建并绘制到窗口图形上下文的图像

![](img/27813df55b86de1947bd9777af9951a0_38_0.png)

## 支持的像素格式

表 2-1 汇总了位图图形上下文支持的像素格式、关联的颜色空间（cs）以及该格式首次可用的 Mac OS X 版本。像素格式以每像素位数（bpp）和每分量位数（bpc）指定。表中还包含与该像素格式关联的位图信息常量。有关每个位图信息格式常量所代表内容的详细信息，请参见 CGImage 参考文档。

## 表 2-1 位图图形上下文支持的像素格式

| CS | 像素格式和位图信息常量 | 可用性 |
|---|---|---|
| Null | 8 bpp, 8 bpc, kCGImageAlphaOnly | Mac OS X, iOS |
| Gray | 8 bpp, 8 bpc, kCGImageAlphaNone | Mac OS X, iOS |
| Gray | 8 bpp, 8 bpc, kCGImageAlphaOnly | Mac OS X, iOS |
| Gray | 16 bpp, 16 bpc, kCGImageAlphaNone | Mac OS X |
| Gray | 32 bpp, 32 bpc, kCGImageAlphaNone, kCGBitmapFloatComponents | Mac OS X |
| RGB | 16 bpp, 5 bpc, kCGImageAlphaNoneSkipFirst | Mac OS X, iOS |
| RGB | 32 bpp, 8 bpc, kCGImageAlphaNoneSkipFirst | Mac OS X, iOS |
| RGB | 32 bpp, 8 bpc, kCGImageAlphaNoneSkipLast | Mac OS X, iOS |
| RGB | 32 bpp, 8 bpc, kCGImageAlphaPremultipliedFirst | Mac OS X, iOS |
| RGB | 32 bpp, 8 bpc, kCGImageAlphaPremultipliedLast | Mac OS X, iOS |
| RGB | 64 bpp, 16 bpc, kCGImageAlphaPremultipliedLast | Mac OS X |
| RGB | 64 bpp, 16 bpc, kCGImageAlphaNoneSkipLast | Mac OS X |
| RGB | 128 bpp, 32 bpc, kCGImageAlphaNoneSkipLast, kCGBitmapFloatComponents | Mac OS X |
| RGB | 128 bpp, 32 bpc, kCGImageAlphaPremultipliedLast, kCGBitmapFloatComponents | Mac OS X |
| CMYK | 32 bpp, 8 bpc, kCGImageAlphaNone | Mac OS X |
| CMYK | 64 bpp, 16 bpc, kCGImageAlphaNone | Mac OS X |
| CMYK | 128 bpp, 32 bpc, kCGImageAlphaNone, kCGBitmapFloatComponents | Mac OS X |

## 抗锯齿

位图图形上下文支持抗锯齿，这是在绘制文本或形状时，对位图图像中有时出现的锯齿（或称别名）边缘进行人工修正的过程。当位图的分辨率显著低于人眼分辨率时，就会出现这些锯齿边缘。为了使位图中的对象看起来平滑，Quartz 为围绕形状轮廓的像素使用不同的颜色。通过以这种方式混合颜色，形状看起来平滑。你可以在图 2-4 中看到使用抗锯齿的效果。你可以通过调用函数 CGContextSetShouldAntialias 来关闭特定位图图形上下文的抗锯齿。抗锯齿设置是图形状态的一部分。

你可以通过使用函数 CGContextSetAllowsAntialiasing 来控制是否允许特定图形上下文进行抗锯齿。向此函数传递 true 以允许抗锯齿；传递 false 以不允许。此设置不是图形状态的一部分。当上下文和图形状态设置均设置为 true 时，Quartz 会执行抗锯齿。





## 图 2-4 走样与抗锯齿绘图的对比

![](img/27813df55b86de1947bd9777af9951a0_40_0.png)

## 为打印获取图形上下文

Mac OS X 中的 Cocoa 应用程序通过自定义 NSView 子类实现打印。通过调用视图的 print: 方法来指示视图打印。视图随后创建一个面向打印机的图形上下文，并调用其 drawRect: 方法。您的应用程序使用与绘制到屏幕相同的绘图代码来绘制到打印机。它还可以自定义 drawRect: 调用，以发送到打印机的图像与发送到屏幕的图像不同。

有关 Cocoa 中打印的详细讨论，请参阅《Cocoa 打印编程主题》。

# 路径

一个 **路径** 定义一个或多个形状，或子路径。子路径可以由直线、曲线或两者组成。它可以是开放的或封闭的。子路径可以是简单的形状，例如线、圆、矩形或星形，也可以是更复杂的形状，例如山脉的剪影或抽象涂鸦。图 3-1 显示了您可以创建的一些路径。直线（位于图的左上角）是虚线；线条也可以是实线。蜿蜒的路径（位于顶部中间）由多条曲线组成，是一条开放路径。同心圆被填充，但未描边。加利福尼亚州是一条封闭路径，由许多曲线和线条组成，路径既被描边又被填充。星形说明了填充路径的两个选项，您将在本章后面阅读相关内容。

### 图 3-1 Quartz 支持基于路径的绘图

![](img/27813df55b86de1947bd9777af9951a0_42_0.png)

在本章中，您将了解构成路径的基础构建块、如何描边和绘制路径，以及影响路径外观的参数。

## 路径创建与路径绘制

路径创建和路径绘制是分离的任务。首先创建路径。当您想要渲染路径时，请求 Quartz 对其进行绘制。如图 3-1 所示，您可以选择描边路径、填充路径，或同时描边和填充路径。您还可以使用路径来约束路径边界内其他对象的绘制，从而创建一个 **裁剪区域**。

图 3-2 显示了已绘制且包含两个子路径的路径。左侧的子路径是一个矩形，右侧的子路径是由直线和曲线组成的抽象形状。每个子路径都被填充，其轮廓被描边。

### 图 3-2 包含两个形状（或子路径）的路径

![](img/27813df55b86de1947bd9777af9951a0_43_0.png)

图 3-3 显示了独立绘制的多个路径。每个路径包含随机生成的曲线，其中一些被填充，另一些被描边。绘制通过裁剪区域约束在圆形区域内。

### 图 3-3 裁剪区域约束绘制

![](img/27813df55b86de1947bd9777af9951a0_43_1.png)

## 基础构建块

子路径由线、弧和曲线构建。Quartz 还提供便捷函数，通过单个函数调用添加矩形和椭圆。点也是路径的基本构建块，因为点定义了形状的起始和结束位置。

### 点

点是指定用户空间中位置的 x 和 y 坐标。您可以调用函数 CGContextMoveToPoint 为新子路径指定起始位置。Quartz 会跟踪 **当前点**，即用于路径构建的最后位置。例如，如果您调用函数 CGContextMoveToPoint 将位置设置为 (10,10)，则会将当前点移动到 (10,10)。如果您随后绘制一条长度为 50 个单位的水平线，则线上的最后一点，即 (60,10)，将成为当前点。线、弧和曲线始终从当前点开始绘制。

大多数时候，您通过向 Quartz 函数传递两个浮点值来指定点，以指定 x 和 y 坐标。有些函数要求您传递 `CGPoint` 数据结构，该结构包含两个浮点值。

### 线

线由其端点定义。其起始点始终假定为当前点，因此在创建线时，您只需指定其端点。您使用函数 `CGContextAddLineToPoint` 将单条线追加到子路径。

您可以通过调用函数 `CGContextAddLines` 将一系列连接的线添加到路径。您向此函数传递一个点数组。第一个点必须是第一条线的起始点；其余点是端点。Quartz 在第一个点处开始新子路径，并将直线段连接到每个端点。

### 弧

弧是圆段。Quartz 提供两个创建弧的函数。函数 `CGContextAddArc` 从圆中创建一条曲线段。您指定圆的中心、半径和径向角度（以弧度为单位）。您可以通过指定 2 pi 的径向角度来创建完整的圆。图 3-4 显示了独立绘制的多个路径。每个路径包含随机生成的圆；一些被填充，另一些被描边。

### 图 3-4 多个路径；每个路径包含随机生成的圆

![](img/27813df55b86de1947bd9777af9951a0_45_0.png)

当您想要圆角矩形时，函数 CGContextAddArcToPoint 非常理想。Quartz 使用您提供的端点创建两条切线。您还提供圆的半径，Quartz 从该圆中切割出弧。弧的中心点是两条半径的交点，每条半径都垂直于两条切线中的一条。弧的每个端点都是两条切线之一上的切点，如图 3-5 所示。圆的红色部分是实际绘制的内容。

### 图 3-5 使用两条切线和一个半径定义弧

![](img/27813df55b86de1947bd9777af9951a0_45_1.png)

如果当前路径已包含子路径，Quartz 会从当前点追加一条直线段到弧的起始点。如果当前路径为空，Quartz 会在弧的起始点处创建新子路径，且不添加初始直线段。

### 曲线

二次和三次贝塞尔曲线是代数曲线，可以指定任意数量的有趣曲线形状。这些曲线上的点通过对起始点、结束点和一个或多个控制点应用多项式公式来计算。以这种方式定义的形状是矢量图形的基础。与存储位数组相比，公式的存储更加紧凑，并且具有可以在任何分辨率下重新创建曲线的优势。

图 3-6 显示了通过独立绘制多个路径创建的各种曲线。每个路径包含随机生成的曲线；一些被填充，另一些被描边。

### 图 3-6 多个路径；每个路径包含随机生成的曲线

![](img/27813df55b86de1947bd9777af9951a0_46_0.png)

产生二次和三次贝塞尔曲线的多项式公式，以及如何从公式生成曲线的详细信息，在许多描述计算机图形学的数学教材和在线资源中有所讨论。这些详细信息在此不予讨论。

您使用函数 CGContextAddCurveToPoint 从当前点追加三次贝塞尔曲线，使用您指定的控制点和端点。图 3-7 显示了由图中所示的当前点、控制点和端点产生的三次贝塞尔曲线。两个控制点的位置决定了曲线的几何形状。如果两个控制点都位于起始点和结束点上方，则曲线向上拱起。如果两个控制点都位于起始点和结束点下方，则曲线向下拱起。如果第二个控制点比第一个控制点更靠近当前点（起始点），则曲线会自交，形成一个环。

### 图 3-7 三次贝塞尔曲线使用两个控制点

![](img/27813df55b86de1947bd9777af9951a0_47_0.png)

您可以通过调用函数 CGContextAddQuadCurveToPoint 从当前点追加二次贝塞尔曲线，并指定一个控制点和一个端点。图 3-8 显示了使用相同端点但不同控制点产生的两条曲线。控制点决定了曲线拱起的方向。与三次曲线相比，使用二次贝塞尔曲线无法创建那么多有趣的形状，因为二次曲线只使用一个控制点。例如，无法使用单个控制点创建交叉。

### 图 3-8 二次贝塞尔曲线使用一个控制点

![](img/27813df55b86de1947bd9777af9951a0_47_1.png)

### 关闭子路径

要关闭当前子路径，您的应用程序应调用 CGContextClosePath。此函数从当前点添加一条线段到子路径的起始点，并关闭子路径。结束于子路径起始点的线、弧和曲线并不会实际关闭子路径。您必须显式调用 CGContextClosePath 来关闭子路径。

某些 Quartz 函数将路径的子路径视为已由您的应用程序关闭。这些命令将每个子路径视为您的应用程序已调用 CGContextClosePath 来关闭它，隐式地添加一条线段到子路径的起始点。

关闭子路径后，如果您的应用程序进行额外调用以向路径添加线、弧或曲线，Quartz 将从您刚刚关闭的子路径的起始点开始新子路径。





## 椭圆

椭圆本质上是一个被压扁的圆。你通过定义两个焦点，然后描绘所有满足以下条件的点来创建椭圆：从椭圆上任意一点到一个焦点的距离加上该点到另一个焦点的距离，始终等于同一个值。图 3-9 显示了多条独立绘制的路径。每条路径包含一个随机生成的椭圆；有些是填充的，有些是描边的。

图 3-9 多条路径；每条路径包含一个随机生成的椭圆

![](img/27813df55b86de1947bd9777af9951a0_48_0.png)

你可以通过调用函数 CGContextAddEllipseInRect 将椭圆添加到当前路径。你需要提供一个定义椭圆边界的矩形。Quartz 使用一系列贝塞尔曲线来近似椭圆。椭圆的中心是矩形的中心。如果矩形的宽度和高度相等（即为正方形），则椭圆为圆形，其半径等于矩形宽度（或高度）的一半。如果矩形的宽度和高度不相等，它们定义了椭圆的长轴和短轴。

添加到路径中的椭圆以移动到操作开始，以关闭子路径操作结束，所有移动均按顺时针方向进行。

## 矩形

你可以通过调用函数 CGContextAddRect 将矩形添加到当前路径。你需要提供一个包含矩形原点及其宽度和高度的 CGRect 结构。

添加到路径中的矩形以移动到操作开始，以关闭子路径操作结束，所有移动均按逆时针方向进行。

你可以通过调用函数 `CGContextAddRects` 并提供一个 `CGRect` 结构数组，将许多矩形添加到当前路径。图 3-10 显示了多条独立绘制的路径。每条路径包含一个随机生成的矩形；有些是填充的，有些是描边的。

图 3-10 多条路径；每条路径包含一个随机生成的矩形

![](img/27813df55b86de1947bd9777af9951a0_49_0.png)

## 创建路径

当你想要在图形上下文中构建路径时，通过调用函数 `CGContextBeginPath` 向 Quartz 发出信号。接下来，通过调用函数 `CGContextMoveToPoint` 设置路径中第一个形状（或子路径）的起点。在建立第一个点后，你可以向路径添加线段、圆弧和曲线，请牢记以下几点：

- 在开始新路径之前，调用函数 `CGContextBeginPath`。
- 线段、圆弧和曲线从当前点开始绘制。空路径没有当前点；你必须调用 `CGContextMoveToPoint` 来设置第一个子路径的起点，或者调用一个隐式为你执行此操作的便捷函数。
- 当你想要关闭路径中的当前子路径时，调用函数 `CGContextClosePath` 将一段线段连接到子路径的起点。后续的路径调用将开始一个新的子路径，即使你没有显式设置新的起点。
- 当你绘制圆弧时，Quartz 会在当前点和圆弧的起点之间绘制一条线段。
- 添加椭圆和矩形的 Quartz 例程会向路径添加一个新的封闭子路径。
- 你必须调用绘图函数来填充或描边路径，因为创建路径不会绘制路径。有关详细信息，请参见“绘制路径”（第 51 页）。

在绘制路径后，它会从图形上下文中刷新。你可能不希望轻易丢失路径，尤其是当它描绘了你想要反复使用的复杂场景时。出于这个原因，Quartz 提供了两种用于创建可重用路径的数据类型——CGPathRef 和 CGMutablePathRef。你可以调用函数 CGPathCreateMutable 来创建一个可变的 CGPath 对象，你可以向其中添加线段、圆弧、曲线和矩形。Quartz 提供了一组 CGPath 函数，与“构建基块”（第 44 页）中讨论的函数相对应。这些路径函数作用于 CGPath 对象，而不是图形上下文。这些函数是：

- CGPathCreateMutable，替代 CGContextBeginPath
- CGPathMoveToPoint，替代 CGContextMoveToPoint
- CGPathAddLineToPoint，替代 CGContextAddLineToPoint
- CGPathAddCurveToPoint，替代 CGContextAddCurveToPoint
- CGPathAddEllipseInRect，替代 CGContextAddEllipseInRect
- CGPathAddArc，替代 CGContextAddArc
- CGPathAddRect，替代 CGContextAddRect
- CGPathCloseSubpath，替代 CGContextClosePath

有关路径函数的完整列表，请参见 Quartz 2D 参考集。

当你想要将路径追加到图形上下文时，调用函数 CGContextAddPath。路径会保留在图形上下文中，直到 Quartz 将其绘制。你可以通过调用 CGContextAddPath 再次添加该路径。

> 注意：你可以通过调用函数 CGContextReplacePathWithStrokedPath，将图形上下文中的路径替换为该路径的描边版本。

## 绘制路径

你可以通过描边或填充（或两者兼用）来绘制当前路径。描边会沿着路径绘制一条线条。填充会绘制路径内部的区域。Quartz 提供了允许你描边路径、填充路径，或同时描边和填充路径的函数。描边线条的特征（宽度、颜色等）、填充颜色以及 Quartz 用于计算填充区域的方法，都是图形状态的一部分（请参见“图形状态”（第 23 页））。

## 影响描边的参数

你可以通过修改表 3-1 中列出的参数来影响路径的描边方式。这些参数是图形状态的一部分，这意味着你为某个参数设置的值会影响随后的所有描边操作，直到你将该参数设置为另一个值。

表 3-1 影响 Quartz 描边当前路径的参数

| 参数 | 用于设置参数值的函数 |
| :--- | :--- |
| 线宽 | CGContextSetLineWidth |
| 线段连接 | CGContextSetLineJoin |
| 线帽 | CGContextSetLineCap |
| 斜接限制 | CGContextSetMiterLimit |
| 线条虚线样式 | CGContextSetLineDash |
| 描边颜色空间 | CGContextSetStrokeColorSpace |
| 描边颜色 | CGContextSetStrokeColor CGContextSetStrokeColorWithColor |
| 描边图案 | CGContextSetStrokePattern |

线宽是线条的总宽度，以用户空间的单位表示。线条沿着路径两侧分布，总宽度的一半在每一侧。

线段连接指定 Quartz 如何绘制连接线段之间的连接点。Quartz 支持表 3-2 中描述的线段连接样式。默认样式为斜接连接。

表 3-2 线段连接样式

| 样式 | 外观 | 描述 |
| :--- | :--- | :--- |
| 斜接连接 | ![Miter join illustration] | Quartz 将两个线段的描边外边缘延伸，直到它们在一个角度处相交，如同相框一样。如果线段相交角度过于锐利，则改用斜角连接。如果斜接长度除以线宽大于斜接限制，则该线段角度过于锐利。 |
| 圆角连接 | ![Round join illustration] | Quartz 在端点周围绘制一个直径等于线宽的半圆弧。封闭区域会被填充。 |
| 斜角连接 | ![Bevel join illustration] | Quartz 对两个线段使用平头帽。线段末端之外产生的缺口会用三角形填充。 |

线帽指定 CGContextStrokePath 用于绘制线条端点的方法。Quartz 支持表 3-3 中描述的线帽样式。默认样式为平头帽。

表 3-3 线帽样式

| 样式 | 外观 | 描述 |
|---|---|---|
| 平头帽 | [Visual: thick black line with flat ends] | Quartz 在路径端点处将描边截断。路径末端之外没有延伸部分。 |
| 圆头帽 | [Visual: thick black line with rounded ends] | Quartz 在两个线段交汇点周围绘制一个直径等于线宽的圆，从而产生圆角。封闭区域会被填充。 |
| 突出方头帽 | [Visual: thick black line with squared ends extending slightly] | Quartz 将描边延伸至路径端点之外，距离等于线宽的一半。延伸部分被截断为方形。 |

封闭子路径将起点视为连接线段之间的连接点；起点使用所选的线段连接方法进行渲染。相比之下，如果你通过添加一条连接到起点的线段来关闭路径，则路径的两端都将使用所选的线帽方法进行绘制。

线条虚线样式允许你沿描边路径绘制分段线条。你可以通过指定虚线数组和虚线相位作为 CGContextSetLineDash 的参数，来控制线条沿虚线段的大小和位置：

```
void CGContextSetLineDash (
   CGContextRef ctx,
   float phase,
   const float lengths[],
   size_t count
);
```

lengths 参数的元素指定虚线的宽度，在线条的绘制段和未绘制段之间交替。phase 参数指定虚线样式的起点。图 3-11 显示了一些线条虚线样式。

图 3-11 线条虚线样式示例

![](img/27813df55b86de1947bd9777af9951a0_52_0.png)

描边颜色空间决定 Quartz 如何解释描边颜色值。你还可以指定一个 Quartz 颜色（CGColorRef 数据类型），它同时封装了颜色和颜色空间。有关设置颜色空间和颜色的更多信息，请参见“颜色和颜色空间”（第 67 页）。





## 描边路径的函数

Quartz 提供了表 3-4 中所示的函数用于描边当前路径。其中一些是用于描边矩形或椭圆的便捷函数。

### 表 3-4 描边路径的函数

| 函数 | 描述 |
| :--- | :--- |
| CGContextStrokePath | 描边当前路径。 |
| CGContextStrokeRect | 描边指定的矩形。 |
| CGContextStrokeRectWithWidth | 使用指定的线宽描边指定的矩形。 |
| CGContextStrokeEllipseInRect | 描边适合在指定矩形内的椭圆。 |
| CGContextStrokeLineSegments | 描边一系列线条。 |
| CGContextDrawPath | 如果传递常量 kCGPathStroke，则描边当前路径。如果要同时填充和描边路径，请参阅“填充路径”（第 54 页）。 |

函数 CGContextStrokeLineSegments 等效于以下代码：

```c
CGContextBeginPath (context);
for (k = 0; k < count; k += 2) {
    CGContextMoveToPoint(context, s[k].x, s[k].y);
    CGContextAddLineToPoint(context, s[k+1].x, s[k+1].y);
}
CGContextStrokePath(context);
```

调用 CGContextStrokeLineSegments 时，您将线段指定为点数组，按对组织。每对包含线段的起点，后跟线段的终点。例如，数组中的第一个点指定第一条线的起始位置，第二个点指定第一条线的结束位置，第三个点指定第二条线的起始位置，依此类推。

## 填充路径

当您填充当前路径时，Quartz 表现得好像路径中包含的每个子路径都已关闭。然后它使用这些闭合子路径并计算要填充的像素。Quartz 可以用两种方式计算填充区域。椭圆和矩形等简单路径具有明确定义的区域。但是，如果您的路径由重叠段组成，或者路径包含多个子路径（例如图 3-12 所示的同心圆），则可以使用两条规则来确定填充区域。

默认填充规则称为非零绕数规则。要确定是否应绘制特定点，请从该点开始，绘制一条超出绘图范围的线。计数初始为 0，每当路径段从左到右穿过该线时，计数加 1；每当路径段从右到左穿过该线时，计数减 1。如果结果为 0，则不绘制该点。否则，绘制该点。绘制路径段的方向会影响结果。图 3-12（第 55 页）显示了使用非零绕数规则填充的两组内圆和外圆。当每个圆以相同方向绘制时，两个圆都会被填充。当圆以相反方向绘制时，内圆不会被填充。

您可以选择使用奇偶规则。要确定是否应绘制特定点，请从该点开始，绘制一条超出绘图范围的线。计算该线穿过的路径段数量。如果结果为奇数，则绘制该点。如果结果为偶数，则不绘制该点。绘制路径段的方向不影响结果。如图 3-12 所示，无论每个圆以哪个方向绘制，填充结果始终如图所示。

### 图 3-12 使用不同填充规则填充的同心圆

![](img/27813df55b86de1947bd9777af9951a0_54_0.png)

Quartz 提供了表 3-5 中所示的函数用于填充当前路径。其中一些是用于描边矩形或椭圆的便捷函数。

### 表 3-5 填充路径的函数

| 函数 | 描述 |
| :--- | :--- |
| CGContextEOFillPath | 使用奇偶规则填充当前路径。 |
| CGContextFillPath | 使用非零绕数规则填充当前路径。 |
| CGContextFillRect | 填充适合在指定矩形内的区域。 |
| CGContextFillRects | 填充适合在指定矩形内的区域。 |
| CGContextFillEllipseInRect | 填充适合在指定矩形内的椭圆。 |
| CGContextDrawPath | 如果传递 kCGPathFill（非零绕数规则）或 kCGPathEOFill（奇偶规则），则填充当前路径。如果传递 kCGPathFillStroke 或 kCGPathEOFillStroke，则填充并描边当前路径。 |

## 设置混合模式

混合模式指定 Quartz 如何在背景上应用涂料。Quartz 默认使用正常混合模式，它使用以下公式将前景绘制与背景绘制相结合：

```
result = (alpha * foreground) + (1 - alpha) * background
```

“颜色和颜色空间”（第 67 页）详细讨论了颜色的 alpha 分量，该分量指定颜色的不透明度。对于本节中的示例，您可以假设颜色完全不透明（alpha 值 = 1.0）。对于不透明颜色，使用正常混合模式绘制时，您在背景上绘制的任何内容都会完全遮盖背景。

您可以通过调用函数 CGContextSetBlendMode 并传递适当的混合模式常量来设置混合模式，以实现各种效果。请记住，混合模式是图形状态的一部分。如果在更改混合模式之前使用函数 CGContextSaveState，那么调用函数 CGContextRestoreState 会将混合模式重置为正常。

本节其余部分展示了将图 3-13 所示的矩形绘制在图 3-14 所示的矩形之上的结果。在每种情况下（图 3-15 至图 3-30），背景矩形使用正常混合模式绘制。然后通过调用函数 CGContextSetBlendMode 并传递适当的常量来更改混合模式。最后，绘制前景矩形。

### 图 3-13 前景中绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_55_0.png)

### 图 3-14 背景中绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_55_1.png)

> 注：您还可以使用混合模式合成两个图像，或将图像合成到图形上下文中已绘制的任何内容之上。“将混合模式与图像一起使用”（第 151 页）提供了有关如何使用混合模式合成图像的信息，并展示了将混合模式应用于两个图像的结果。

### 正常混合模式

因为正常混合模式是默认混合模式，所以您只在使用过其他混合模式常量后，才调用函数 CGContextSetBlendMode 并传递常量 kCGBlendModeNormal，以将混合模式重置回默认值。图 3-15 显示了使用正常混合模式绘制图 3-13（第 56 页）的结果。

### 图 3-15 使用正常混合模式绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_56_0.png)

### 正片叠底混合模式

正片叠底混合模式指定将前景图像样本与背景图像样本相乘。生成的颜色至少与两个参与的样本颜色中的任一者一样暗。图 3-16 显示了使用正片叠底混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请调用函数 CGContextSetBlendMode 并传递常量 kCGBlendModeMultiply。

### 图 3-16 使用正片叠底混合模式绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_56_1.png)

### 滤色混合模式

滤色混合模式指定将前景图像样本的反相与背景图像样本的反相相乘。生成的颜色至少与两个参与的样本颜色中的任一者一样亮。图 3-17 显示了使用滤色混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请调用函数 CGContextSetBlendMode 并传递常量 kCGBlendModeScreen。

![](img/27813df55b86de1947bd9777af9951a0_57_0.png)

### 叠加混合模式

叠加混合模式指定根据背景颜色，将前景图像样本与背景图像样本进行正片叠底或滤色处理。背景颜色与前景颜色混合，以反映背景的明暗程度。图 3-18 显示了使用叠加混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请调用函数 CGContextSetBlendMode 并传递常量 kCGBlendModeOverlay。

![](img/27813df55b86de1947bd9777af9951a0_57_1.png)

### 变暗混合模式

指定通过选择较暗的样本（来自前景图像或背景）来创建合成图像样本。任何比背景图像样本更暗的前景图像样本都会替换背景图像样本。否则，背景图像样本保持不变。图 3-19 显示了使用变暗混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请调用函数 CGContextSetBlendMode 并传递常量 kCGBlendModeDarken。





### 图 3-19 使用变暗混合模式绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_58_0.png)

### 变亮混合模式

指定通过选择较浅的样本（来自前景或背景）来创建合成图像样本。结果是，背景图像样本会被任何较浅的前景图像样本替换。否则，背景图像样本保持不变。图 3-20 显示了使用变亮混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请使用常量 kCGBlendModeLighten 调用函数 CGContextSetBlendMode。

### 图 3-20 使用变亮混合模式绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_58_1.png)

### 颜色减淡混合模式

指定以反映前景图像样本来亮化背景图像样本。指定黑色的前景图像样本值不会产生变化。图 3-21 显示了使用颜色减淡混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请使用常量 kCGBlendModeColorDodge 调用函数 CGContextSetBlendMode。

### 图 3-21 使用颜色减淡混合模式绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_59_0.png)

### 颜色加深混合模式

指定以反映前景图像样本来暗化背景图像样本。指定白色的前景图像样本值不会产生变化。图 3-22 显示了使用颜色深入混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请使用常量 `kCGBlendModeColorBurn` 调用函数 `CGContextSetBlendMode`。

### 图 3-22 使用颜色加深混合模式绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_59_1.png)

### 柔光混合模式

指定根据前景图像样本颜色来暗化或亮化颜色。如果前景图像样本颜色比 50% 灰色更浅，则背景会被亮化，类似于减淡。如果前景图像样本颜色比 50% 灰色更深，则背景会被暗化，类似于加深。如果前景图像样本颜色等于 50% 灰色，则背景不变。等于纯黑或纯白的图像样本会产生更深或更浅的区域，但不会产生纯黑或纯白。整体效果类似于在前景图像上照射漫射聚光灯所能达到的效果。使用此模式可为场景添加高光。图 3-23 显示了使用柔光混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请使用常量 `kCGBlendModeSoftLight` 调用函数 `CGContextSetBlendMode`。

### 图 3-23 使用柔光混合模式绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_60_0.png)

### 强光混合模式

指定根据前景图像样本颜色来正片叠底或滤色颜色。如果前景图像样本颜色比 50% 灰色更浅，则背景会被亮化，类似于滤色。如果前景图像样本颜色比 50% 灰色更深，则背景会被暗化，类似于正片叠底。如果前景图像样本颜色等于 50% 灰色，则前景图像不变。等于纯黑或纯白的图像样本会产生纯黑或纯白。整体效果类似于在前景图像上照射强光聚光灯所能达到的效果。使用此模式可为场景添加高光。图 3-24 显示了使用强光混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请使用常量 kCGBlendModeHardLight 调用函数 CGContextSetBlendMode。

### 图 3-24 使用强光混合模式绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_60_1.png)

### 差值混合模式

指定根据哪个样本的亮度值更大，从背景图像样本颜色中减去前景图像样本颜色，或反之。黑色的前景图像样本值不会产生变化；白色会反转背景颜色值。图 3-25 显示了使用差值混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请使用常量 kCGBlendModeDifference 调用函数 CGContextSetBlendMode。

![](img/27813df55b86de1947bd9777af9951a0_61_0.png)

### 排除混合模式

指定产生与 kCGBlendModeDifference 类似的效果，但对比度较低。黑色的前景图像样本值不会产生变化；白色会反转背景颜色值。图 3-26 显示了使用排除混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请使用常量 kCGBlendModeExclusion 调用函数 CGContextSetBlendMode。

![](img/27813df55b86de1947bd9777af9951a0_61_1.png)

### 色相混合模式

指定使用背景的亮度和饱和度值，以及前景图像的色相。图 3-27 显示了使用色相混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请使用常量 kCGBlendModeHue 调用函数 CGContextSetBlendMode。

### 图 3-27 使用色相混合模式绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_62_0.png)

### 饱和度混合模式

指定使用背景的亮度和色相值，以及前景图像的饱和度。背景中没有饱和度的区域（即纯灰色区域）不会产生变化。图 3-28 显示了使用饱和度混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请使用常量 `kCGBlendModeSaturation` 调用函数 `CGContextSetBlendMode`。

### 图 3-28 使用饱和度混合模式绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_62_1.png)

### 颜色混合模式

指定使用背景的亮度值，以及前景图像的色相和饱和度值。此模式保留图像中的灰度级。您可以使用此模式为单色图像上色或为彩色图像着色。图 3-29 显示了使用颜色混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请使用常量 `kCGBlendModeColor` 调用函数 `CGContextSetBlendMode`。

### 图 3-29 使用颜色混合模式绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_63_0.png)

### 亮度混合模式

指定使用背景的色相和饱和度，以及前景图像的亮度。此模式创建的效果与 kCGBlendModeColor 创建的效果相反。图 3-30 显示了使用亮度混合模式将图 3-13（第 56 页）绘制在图 3-14（第 56 页）之上的结果。要使用此混合模式，请使用常量 kCGBlendModeLuminosity 调用函数 CGContextSetBlendMode。

### 图 3-30 使用亮度混合模式绘制的矩形

![](img/27813df55b86de1947bd9777af9951a0_63_1.png)

## 裁剪到路径

当前裁剪区域是从用作掩码的路径创建的，允许您屏蔽不想绘制的页面部分。例如，如果您有一个非常大的位图图像且只想显示其中的一小部分，可以将裁剪区域设置为仅显示想要显示的部分。

绘制时，Quartz 仅在裁剪区域内呈现绘制内容。发生在裁剪区域闭合子路径内部的绘制可见；发生在裁剪区域闭合子路径外部的绘制不可见。

初始创建图形上下文时，裁剪区域包含上下文的所有可绘制区域（例如，PDF 上下文的媒体框）。您可以通过设置当前路径，然后使用裁剪函数而不是绘图函数来更改裁剪区域。裁剪函数将当前路径的填充区域与现有裁剪区域相交。因此，您可以相交裁剪区域，缩小图像的可见区域，但不能增加裁剪区域的面积。





裁剪区域是图形状态的一部分。要将裁剪区域恢复到之前的状态，可以在裁剪前保存图形状态，并在完成裁剪绘图后恢复图形状态。

清单 3-1 显示了设置圆形裁剪区域的代码片段。此代码会导致绘图被裁剪，类似于图 3-3（第 44 页）所示内容。（另一个示例，请参见“Gradients”（第 105 页）章节中的“Clip the Context”（第 117 页）。）

### 清单 3-1 设置圆形裁剪区域

```
CGContextBeginPath (context);
CGContextAddArc (context, w/2, h/2, ((w>h) ? h : w)/2, 0, 2*PI, 0);
CGContextClosePath (context);
CGContextClip (context);
```

### 表 3-6 裁剪图形上下文的函数

| Function | Description |
|---|---|
| CGContextClip | Uses the nonzero winding number rule to calculate the intersection of the current path with the current clipping path. |
| CGContextEOClip | Uses the even-odd rule to calculate the intersection of the current path with the current clipping path. |
| CGContextClipToRect | Sets the clipping area to the area that intersects both the current clipping path and the specified rectangle. |
| CGContextClipToRects | Sets the clipping area to the area that intersects both the current clipping path and region within the specified rectangles. |
| CGContextClipToMask | Maps a mask into the specified rectangle and intersects it with the current clipping area of the graphics context. Any subsequent path drawing you perform to the graphics context is clipped. (See “Masking an Image by Clipping the Context” (page 149).) |

# 颜色和颜色空间

Devices (displays, printers, scanners, cameras) don't treat color the same way; each has its own range of colors that the device can produce faithfully. A color produced on one device might not be able to be produced on another device.

To work with color effectively and to understand the Quartz 2D functions for using color spaces and color, you should be familiar with the terminology discussed in Color Management Overview. That document discusses color perception, color values, device-independent and device color spaces, the color-matching problem, rendering intent, color management modules, and ColorSync.

In this chapter, you'll learn how Quartz represents color and color spaces, and what the alpha component is. This chapter also discusses how to:

- Create color spaces
- Create and set colors
- Set rendering intent

## 关于颜色和颜色空间

A color in Quartz is represented by a set of values. The values are meaningless without a color space that dictates how to interpret color information. For example, the values in Table 4-1 all represent the color blue at full intensity. But without knowing the color space or the allowable range of values for each color space, you have no way of knowing which color each set of values represents.

Table 4-1 Color values in different color spaces

| Values | Color space | Components |
|---|---|---|
| 240 degrees, 100%, 100% | HSB | Hue, saturation, brightness |
| 0, 0, 1 | RGB | Red, green, blue |
| 1, 1, 0, 0 | CMYK | Cyan, magenta, yellow, black |
| 1, 0, 0 | BGR | Blue, green, red |

If you provide the wrong color space, you can get quite dramatic differences, as shown in Figure 4-1. Although the green color is interpreted the same in BGR and RGB color spaces, the red and blue values are flipped.

### 图 4-1 将 BGR 和 RGB 颜色配置文件应用于同一图像

![](img/27813df55b86de1947bd9777af9951a0_67_0.png)

Color spaces can have different numbers of components. Three of the color spaces in the table have three components, while the CMYK color space has four. Value ranges are relative to that color space. For most color spaces, color values in Quartz range from 0.0 to 1.0, with 1.0 meaning full intensity. For example, the color blue at full intensity, specified in the RGB color space in Quartz, has the values (0, 0, 1.0). In Quartz, color also has an alpha value that specifies the transparency of a color. The color values in Table 4-1 don’t show an alpha value.

## Alpha 值

The alpha value is the graphics state parameter that Quartz uses to determine how to composite newly painted objects to the existing page. At full intensity, newly painted objects are opaque. At zero intensity, newly painted objects are invisible. Figure 4-2 shows five large rectangles, drawn using alpha values of 1.0, 0.75, 0.5, 0.1, and 0.0. As the large rectangle becomes transparent, it exposes a smaller, opaque red rectangle drawn underneath.

### 图 4-2 使用不同 Alpha 值绘制的大矩形的比较

![](img/27813df55b86de1947bd9777af9951a0_67_1.png)

You can make both the objects on the page and the page itself transparent by setting the alpha value globally in the graphics context before painting. Figure 4-3 compares a global alpha setting of 0.5 with the default value of 1.0.

![](img/27813df55b86de1947bd9777af9951a0_68_0.png)

In the normal blend mode (which is the default for the graphics state) Quartz performs alpha blending by combining the components of the source color with the components of the destination color using the formula:

```
destination = (alpha * source) + (1 - alpha) * destination
```

where source is one component of the new paint color and destination is one component of the background color. This formula is executed for each newly painted shape or image.

For object transparency, set the alpha value to 1.0 to specify that objects you draw should be fully opaque; set it to 0.0 to specify that newly drawn objects are fully transparent. An alpha value between 0.0 and 1.0 specifies a partially transparent object. You can supply an alpha value as the last color component to all routines that accept colors. You can also set the global alpha value using the CGContextSetAlpha function. Keep in mind that if you set both, Quartz multiplies the alpha color component by the global alpha value.

To allow the page itself to be fully transparent, you can explicitly clear the alpha channel of the graphics context using the CGContextClearRect function, as long as the graphics context is a window or bitmap graphics context. You might want to do this when creating a transparency mask for an icon, for example, or to make the background of a window transparent.

## 创建颜色空间

Quartz supports the standard color spaces used by color management systems for device-independent color spaces and also supports generic, indexed, and pattern color spaces. Device-independent color spaces represent color in a way that is portable between devices. They are used for the interchanges of color data from the native color space of one device to the native color space of another device. Colors in a device-independent color space appear the same when displayed on different devices, to the extent that the capabilities of the device allow. For that reason, device-independent color spaces are your best choice for representing color.

Applications that have precise color requirements should always use a device-independent color space. A common device independent color space is the **generic color space**. Generic color spaces let the operating system provide the best color space for your application. Drawing to the display looks as good as printing the same content to a printer.

> **Important:** iOS does not support device-independent or generic color spaces. iOS applications must use device color spaces instead.

### 创建设备无关颜色空间

To create a device-independent color space, you provide Quartz with the reference white point, reference black point, and gamma values for a particular device. Quartz uses this information to convert colors from your source color space into the color space of the output device.

The device-independent color spaces supported by Quartz, and the functions that create them are:

- L*a*b* is a nonlinear transformation of the Munsell color notation system (a system that specifies colors by hue, value, and saturation—or chroma—values). This color space matches perceived color difference with quantitative distance in color space. The L* component represents the lightness value, the a* component represents values from green to red, and the b* component represents values from blue to yellow. This color space is designed to mimic how the human brain decodes color. Use the function CGColorSpaceCreateLab.

- ICC is a color space from an ICC color profile, as defined by the International Color Consortium. ICC profiles define the gamut of colors supported by a device along with other device characteristics so that this information can be used to accurately transform the color space of one device to the color space of another. The manufacturer of the device typically provides an ICC profile. Some color monitors and printers contain embedded ICC profile information, as do some bitmap formats such as TIFF. Use the function CGColorSpaceCreateICCBased.

- Calibrated RGB is a device-independent RGB color space that represents colors relative to a reference white point that is based on the whitest light that can be generated by the output device. Use the function CGColorSpaceCreateCalibratedRGB.

- Calibrated gray is a device-independent grayscale color space that represents colors relative to a reference white point that is based on the whitest light that can be generated by the output device. Use the function CGColorSpaceCreateCalibratedGray.

### 创建通用颜色空间

Generic color spaces leave color matching to the system. For most cases, the result is acceptable. Although the name may imply otherwise, each “generic” color space—generic gray, generic RGB, and generic CMYK—is a specific device-independent color space.

Generic color spaces are easy to use; you don’t need to supply any reference point information. You create a generic color space by using the function CGColorSpaceCreateWithName along with one of the following constants:

- kCGColorSpaceGenericGray, which specifies generic gray, a monochromatic color space that permits the specification of a single value ranging from absolute black (value 0.0) to absolute white (value 1.0).





- kCGColorSpaceGenericRGB，指定通用 RGB，一种三分量颜色空间（红、绿、蓝），模拟单个像素在彩色显示器上的组成方式。RGB 颜色空间的每个分量值范围从 0.0（零强度）到 1.0（全强度）。

- kCGColorSpaceGenericCMYK，指定通用 CMYK，一种四分量颜色空间（青、品红、黄、黑），模拟印刷过程中油墨叠加的方式。CMYK 颜色空间的每个分量值范围从 0.0（不吸收该颜色）到 1.0（完全吸收该颜色）。

### 创建设备颜色空间

设备颜色空间主要由 iOS 应用程序使用，因为其他选项不可用。在大多数情况下，Mac OS X 应用程序应使用通用颜色空间，而不是创建设备颜色空间。但是，某些 Quartz 例程期望图像具有设备颜色空间。例如，如果您调用 CGImageCreateWithMask 并将图像指定为掩码，则该图像必须使用设备灰度颜色空间定义。

您可以使用以下函数之一创建设备颜色空间：

- CGColorSpaceCreateDeviceGray 用于设备相关的灰度颜色空间。

- CGColorSpaceCreateDeviceRGB 用于设备相关的 RGB 颜色空间。

- CGColorSpaceCreateDeviceCMYK 用于设备相关的 CMYK 颜色空间。

### 创建索引和图案颜色空间

索引颜色空间包含最多 256 个条目的颜色表，以及一个基础颜色空间，颜色表条目映射到该基础颜色空间。颜色表中的每个条目指定基础颜色空间中的一种颜色。使用函数 CGColorSpaceCreateIndexed。

图案颜色空间（在“图案”（第 85 页）中讨论）用于使用图案进行绘制。使用函数 CGColorSpaceCreatePattern。

## 设置和创建颜色

Quartz 提供了一组用于设置填充颜色、描边颜色、颜色空间和 alpha 的函数。这些颜色参数中的每一个都应用于图形状态，这意味着一旦设置，该设置将保持有效，直到设置为另一个值。

颜色必须具有关联的颜色空间。否则，Quartz 将不知道如何解释颜色值。此外，您需要为绘制目标提供适当的颜色空间。比较图 4-4 左侧的蓝色填充颜色（一种 CMYK 填充颜色）与右侧显示的蓝色（一种 RGB 填充颜色）。如果您查看本文档的屏幕版本，您会看到填充颜色之间存在很大差异。颜色在理论上是相同的，但只有在 RGB 颜色用于 RGB 设备且 CMYK 颜色用于 CMYK 设备时，它们才看起来相同。

![](img/27813df55b86de1947bd9777af9951a0_71_0.png)

您可以使用函数 CGContextSetFillColorSpace 和 CGContextSetStrokeColorSpace 设置填充和描边颜色空间，也可以使用其中一个便捷函数（在表 4-2 中列出）来为设备颜色空间设置颜色。

## 表 4-2 颜色设置函数

| 函数 | 用于为以下内容设置颜色 |
|---|---|
| CGContextSetRGBStrokeColor<br>CGContextSetRGBFillColor | 设备 RGB。在 PDF 生成时，Quartz 会将颜色写入，就好像它们位于相应的通用颜色空间中。 |
| CGContextSetCMYKStrokeColor<br>CGContextSetCMYKFillColor | 设备 CMYK。（在 PDF 生成时仍保持为设备 CMYK。） |
| CGContextSetGrayStrokeColor<br>CGContextSetGrayFillColor | 设备灰度。在 PDF 生成时，Quartz 会将颜色写入，就好像它们位于相应的通用颜色空间中。 |
| CGContextSetStrokeColorWithColor<br>CGContextSetFillColorWithColor | 任何颜色空间；您提供一个指定颜色空间的 CGColor 对象。对于需要反复使用的颜色，请使用这些函数。 |
| CGContextSetStrokeColor<br>CGContextSetFillColor | 当前颜色空间。不推荐。相反，请使用 CGColor 对象和函数 CGContextSetStrokeColorWithColor 及 CGContextSetFillColorWithColor 设置颜色。 |

您将填充和描边颜色指定为位于填充和描边颜色空间内的值。例如，RGB 颜色空间中的纯饱和红色指定为四个数字的数组：(1.0, 0.0, 0.0, 1.0)。前三个数字指定全红强度且无绿色或蓝色强度。第四个数字是 alpha 值，用于指定颜色的不透明度。

如果您在应用程序中重复使用颜色，设置填充和描边颜色的最高效方法是创建一个 CGColor 对象，然后将其作为参数传递给函数 CGContextSetFillColorWithColor 和 CGContextSetStrokeColorWithColor。您可以根据需要保留 CGColor 对象。通过直接使用 CGColor 对象，可以提高应用程序的性能。

您可以通过调用函数 CGColorCreate 来创建 CGColor 对象，传递一个 CGColorSpace 对象和一个指定颜色强度值的浮点数值数组。数组中的最后一个分量指定 alpha 值。

## 设置渲染意图

渲染意图指定 Quartz 如何将源颜色空间中的颜色映射到图形上下文目标颜色空间的色域内的颜色。如果您没有显式设置渲染意图，Quartz 会对除位图（采样）图像以外的所有绘图使用相对色度渲染意图。Quartz 对位图图像使用感知渲染意图。

要设置渲染意图，请调用函数 CGContextSetRenderingIntent，传递一个图形上下文和以下常量之一：

- kCGRenderingIntentDefault。使用上下文的默认渲染意图。

- kCGRenderingIntentAbsoluteColorimetric。将输出设备色域外的颜色映射到输出设备色域内最接近的匹配值。这可能会产生裁剪效果，即图形上下文色域中的两个不同颜色值映射到输出设备色域中的同一颜色值。当图形中使用的颜色同时位于源和目标的色域内时，这是最佳选择，这在使用徽标或专色时很常见。

- kCGRenderingIntentRelativeColorimetric。相对色度会移动所有颜色（包括色域内的颜色），以考虑图形上下文白点与输出设备白点之间的差异。

- kCGRenderingIntentPerceptual。通过压缩图形上下文的色域以适应输出设备的色域，保持颜色之间的视觉关系。感知意图适用于照片和其他复杂、详细的图像。

- kCGRenderingIntentSaturation。在转换为输出设备色域时保持颜色的相对饱和度值。结果是一张色彩鲜艳、饱和度高的图像。饱和度意图适用于复制低细节图像，例如演示文稿图表和图形。

# 变换

Quartz 2D 绘图模型定义了两个完全独立的坐标空间：用户空间（表示文档页面）和设备空间（表示设备的原生分辨率）。用户空间坐标是浮点数，与设备空间中像素的分辨率无关。当您要打印或显示文档时，Quartz 会将用户空间坐标映射到设备空间坐标。因此，您永远不需要重写应用程序或编写额外代码来调整应用程序的输出，以便在不同设备上获得最佳显示效果。

您可以通过操作当前变换矩阵（或 CTM）来修改默认用户空间。创建图形上下文后，CTM 为单位矩阵。您可以使用 Quartz 变换函数修改 CTM，从而修改用户空间中的绘图。

本章：

- 提供可用于执行变换的函数概述

- 介绍如何修改 CTM

- 描述如何创建仿射变换

- 介绍如何判断两个变换是否等效

- 描述如何获取用户到设备空间变换

- 讨论仿射变换背后的数学原理

## 关于 Quartz 变换函数

您可以使用 Quartz 2D 内置变换函数轻松地平移、缩放和旋转绘图。只需几行代码，您就可以以任何顺序和任何组合应用这些变换。图 5-1 说明了缩放和旋转图像的效果。您应用的每个变换都会更新 CTM。CTM 始终表示用户空间和设备空间之间的当前映射。此映射确保您的应用程序输出在任何显示屏或打印机上都呈现出色。

图 5-1 应用缩放和旋转

![](img/27813df55b86de1947bd9777af9951a0_74_0.png)





## 修改当前变换矩阵

Quartz 2D API 提供了五个函数，允许你获取和修改 CTM。你可以旋转、平移和缩放 CTM，并可以将仿射变换矩阵与 CTM 连接。参见“修改当前变换矩阵”（第 76 页）。

Quartz 还允许你创建仿射变换，这些变换在你决定将变换应用到 CTM 之前不会作用于用户空间。你使用另一组函数来创建仿射变换，然后可以将其与 CTM 连接。参见“创建仿射变换”（第 80 页）。

你可以使用任意一组函数而无需了解任何矩阵数学知识。但是，如果你想了解调用变换函数时 Quartz 做了什么，请阅读“矩阵背后的数学”（第 82 页）。

在绘制图像之前，你可以操纵 CTM 来旋转、缩放或平移页面，从而转换你即将绘制的对象。在转换 CTM 之前，你需要保存图形状态，以便在绘制后恢复它。你还可以将 CTM 与仿射变换连接（参见“创建仿射变换”（第 80 页））。本节将描述这四种操作——平移、旋转、缩放和连接——以及执行每种操作的 CTM 函数。

以下代码行绘制一幅图像，前提是你提供一个有效的图形上下文、一个指向要绘制图像的矩形的指针，以及一个有效的 CGImage 对象。该代码绘制一幅图像，例如图 5-2 中显示的示例公鸡图像。在阅读本节其余部分时，你将看到在应用变换时图像如何变化。

```
CGContextDrawImage (myContext, rect, myImage);
```

### 图 5-2 未变换的图像

![](img/27813df55b86de1947bd9777af9951a0_75_0.png)

平移会按你为 x 轴和 y 轴指定的量移动坐标空间的原点。你调用函数 CGContextTranslateCTM 以指定的量修改每个点的 x 和 y 坐标。图 5-3 显示了一幅图像，沿 x 轴平移了 100 个单位，沿 y 轴平移了 50 个单位，使用以下代码行：

```
CGContextTranslateCTM (myContext, 100, 50);
```

### 图 5-3 已平移的图像

![](img/27813df55b86de1947bd9777af9951a0_76_0.png)

旋转会按你指定的角度移动坐标空间。你调用函数 CGContextRotateCTM 以弧度指定旋转角度。图 5-4 显示了一幅图像，围绕原点（即窗口的左下角）旋转了 -45 度，使用以下代码行：

```
CGContextRotateCTM (myContext, radians(-45.));
```

图像被裁剪，因为旋转将图像的一部分移动到了上下文之外的位置。你需要以弧度指定旋转角度。

如果你打算执行许多旋转，编写一个弧度例程会很有用。

```
#include <math.h>
static inline double radians (double degrees) {return degrees * M_PI/180;}
```

### 图 5-4 已旋转的图像

![](img/27813df55b86de1947bd9777af9951a0_76_1.png)

缩放会按你为 x 和 y 指定的因子更改坐标空间的比例，从而拉伸或缩小图像。x 和 y 因子的大小决定新坐标比原始坐标大还是小。此外，通过将 x 因子设为负数，你可以沿 x 轴翻转坐标；同样，通过将 y 因子设为负数，你可以沿 y 轴水平翻转坐标。你调用函数 CGContextScaleCTM 以指定 x 和 y 缩放因子。图 5-5 显示了一幅图像，其 x 值按 .5 缩放，y 值按 .75 缩放，使用以下代码行：

```
CGContextScaleCTM (myContext, .5, .75);
```

### 图 5-5 已缩放的图像

![](img/27813df55b86de1947bd9777af9951a0_77_0.png)

连接通过将两个矩阵相乘来组合它们。你可以连接多个矩阵，形成一个包含矩阵累积效果的单个矩阵。你调用函数 CGContextConcatCTM 将 CTM 与仿射变换组合。仿射变换及其创建函数在“创建仿射变换”（第 80 页）中讨论。

实现累积效果的另一种方法是执行两个或多个变换，而在变换调用之间不恢复图形状态。图 5-6 显示了一幅图像，该图像是先平移图像然后旋转它的结果，使用以下代码行：

```
CGContextTranslateCTM (myContext, w, h);
CGContextRotateCTM (myContext, radians(-180.));
```

### 图 5-6 已平移并旋转的图像

![](img/27813df55b86de1947bd9777af9951a0_78_0.png)

图 5-7 显示了一幅图像，该图像被平移、缩放并旋转，使用以下代码行：

```
CGContextTranslateCTM (myContext, w/4, 0);
CGContextScaleCTM (myContext, .25, .5);
CGContextRotateCTM (myContext, radians ( 22. ));
```

### 图 5-7 已平移、缩放并旋转的图像

![](img/27813df55b86de1947bd9777af9951a0_78_1.png)

执行多个变换的顺序很重要；如果反转顺序，你会得到不同的结果。反转用于创建图 5-7 的变换顺序，你会得到图 5-8 中显示的结果，该结果由以下代码生成：

```
CGContextRotateCTM (myContext, radians ( 22.));
CGContextScaleCTM (myContext, .25, .5);
CGContextTranslateCTM (myContext, w/4, 0);
```

![](img/27813df55b86de1947bd9777af9951a0_79_0.png)

## 创建仿射变换

Quartz 中可用的仿射变换函数作用于矩阵，而不是作用于 CTM。你可以使用这些函数构建一个矩阵，稍后通过调用函数 CGContextConcatCTM 将其应用到 CTM。仿射变换函数要么作用于 CGAffineTransform 数据结构，要么返回该结构。你可以构建可重用的简单或复杂的仿射变换。

仿射变换函数执行与 CTM 函数相同的操作——平移、旋转、缩放和连接。表 5-1 列出了执行这些操作的函数及其使用信息。请注意，平移、旋转和缩放操作各有两个函数。

### 表 5-1 用于平移、旋转和缩放的仿射变换函数

| Function | Use |
| :--- | :--- |
| CGAffineTransformMakeTranslation | 要从指定原点移动量的 x 和 y 值构建新的平移矩阵。 |
| CGAffineTransformTranslate | 要将平移操作应用到现有的仿射变换。 |
| CGAffineTransformMakeRotation | 要从指定以弧度旋转坐标系统的量构建新的旋转矩阵。 |
| CGAffineTransformRotate | 要将旋转操作应用到现有的仿射变换。 |
| CGAffineTransformMakeScale | 要从指定拉伸或缩小坐标量的 x 和 y 值构建新的缩放矩阵。 |
| CGAffineTransformScale | 要将缩放操作应用到现有的仿射变换。 |

Quartz 还提供一个反转矩阵的仿射变换函数 CGAffineTransformInvert。反转通常用于提供变换对象内点的逆变换。当你需要恢复被矩阵变换的值时，反转很有用：反转矩阵，将值乘以反转后的矩阵，结果就是原始值。你通常不需要反转变换，因为你可以通过保存和恢复图形状态来逆转转换 CTM 的效果。

在某些情况下，你可能不想转换整个空间，而只是转换一个点或一个大小。你通过调用函数 CGPointApplyAffineTransform 来操作 CGPoint 结构。你通过调用函数 CGSizeApplyAffineTransform 来操作 CGSize 结构。你可以通过调用函数 CGRectApplyAffineTransform 来操作 CGRect 结构。该函数返回包含传递给它的矩形的变换后角点的最小矩形。如果作用于矩形的仿射变换仅执行缩放和平移操作，则返回的矩形与由四个变换后的角点构建的矩形重合。

你可以通过调用函数 CGAffineTransformMake 来创建新的仿射变换，但与其他创建新仿射变换的函数不同，这个函数要求你提供矩阵项。要有效地使用此函数，你需要了解矩阵数学。参见“矩阵背后的数学”（第 82 页）。

## 评估仿射变换

你可以通过调用函数 CGAffineTransformEqualToTransform 来确定一个仿射变换是否等于另一个。如果传递给它的两个变换相等，则该函数返回 true，否则返回 false。

函数 CGAffineTransformIsIdentity 是一个有用的函数，用于检查变换是否为恒等变换。恒等变换不执行平移、缩放或旋转。将此变换应用到输入坐标时，始终返回输入坐标。Quartz 常量 CGAffineTransformIdentity 表示恒等变换。





## 获取用户空间到设备空间的变换

通常使用 Quartz 2D 绘图时，你仅在用户空间中工作。Quartz 会为你处理用户空间与设备空间之间的转换。如果你的应用程序需要获取 Quartz 用于在用户空间和设备空间之间转换的仿射变换，可以调用函数 CGContextGetUserSpaceToDeviceSpaceTransform。

Quartz 提供了一些便捷函数，用于在用户空间和设备空间之间转换以下几何类型。你可能会发现，使用这些函数比应用函数 CGContextGetUserSpaceToDeviceSpaceTransform 返回的仿射变换更简单。

- 点。函数 CGContextConvertPointToDeviceSpace 和 CGContextConvertPointToUserSpace 用于在两个空间之间转换 CGPoint 数据类型。
- 尺寸。函数 CGContextConvertSizeToDeviceSpace 和 CGContextConvertSizeToUserSpace 用于在两个空间之间转换 CGSize 数据类型。
- 矩形。函数 CGContextConvertRectToDeviceSpace 和 CGContextConvertRectToUserSpace 用于在两个空间之间转换 CGRect 数据类型。

## 矩阵背后的数学

唯一需要你理解矩阵数学的 Quartz 2D 函数是 CGAffineTransformMake，它根据 3 x 3 矩阵中的六个关键项创建一个仿射变换。即使你从不打算从头构建仿射变换矩阵，你可能也会对变换函数背后的数学感兴趣。如果不感兴趣，可以跳过本章的其余部分。

3 x 3 变换矩阵的六个关键值——a、b、c、d、tx 和 ty——如下矩阵所示：

```
[ a b 0 ]
[ c d 0 ]
[ tx ty 1 ]
```

> 注意：矩阵的最右列始终包含常数值 0、0、1。从数学上讲，这一第三列是允许连接所必需的，连接将在本节后面解释。它出现在本节中仅是为了数学上的正确性。

鉴于上述 3 x 3 变换矩阵，Quartz 使用以下方程将点 (x, y) 转换为结果点 (x', y')：

```
[ x' y' 1 ] = [ x y 1 ] x [ a b 0 ]
                                    [ c d 0 ]
                                    [ tx ty 1 ]
```

结果位于一个不同的坐标系中，即由变换矩阵中的变量值变换后的坐标系。以下方程是前面矩阵变换的定义：

```
x' = ax + cy + t_x
y' = bx + dy + t_y
```

以下矩阵是单位矩阵。它不执行任何平移、缩放或旋转。将此矩阵与输入坐标相乘始终返回输入坐标。

```
[ 1 0 0 ]
[ 0 1 0 ]
[ 0 0 1 ]
```

使用前面讨论的公式，你可以看到，此矩阵将生成一个新点 (x', y')，它与旧点 (x, y) 相同：

```
x' = x · 1 + y · 0 + 0 = x
y' = x · 0 + y · 1 + 0 = y
```

此矩阵描述一个平移操作：

```
[ 1 0 0 ]
[ 0 1 0 ]
[ t_x t_y 1 ]
```

Quartz 用于应用平移的结果方程如下：

```
x' = x + t_x
y' = y + t_y
```

此矩阵描述对点 (x, y) 进行缩放操作：

```
[ s_x 0 0 ]
[ 0 s_y 0 ]
[ 0 0 1 ]
```

Quartz 用于缩放坐标的结果方程如下：

```
x' = x · s_x
y' = y · s_y
```

此矩阵描述一个旋转操作，按角度 a 逆时针旋转点 (x, y)：

```
[ cos a  sin a  0 ]
[ -sin a cos a  0 ]
[ 0      0      1 ]
```

Quartz 用于应用旋转的结果方程如下：

```
x' = x cos a - y sin a
y' = x sin a + y cos a
```

此方程将旋转操作与平移操作连接：

```
[ cos a  sin a  0 ]   [ cos a  sin a  0 ]   [ 1 0 0 ]
[ -sin a cos a  0 ] = [ -sin a cos a  0 ] x [ 0 1 0 ]
[ tx     ty     1 ]   [ 0      0      1 ]   [ tx ty 1 ]
```

Quartz 用于应用变换的结果方程如下：

```
x' = x cos a - y sin a + tx
y' = x sin a + y cos a + ty
```

请注意，连接矩阵的顺序很重要——矩阵乘法不满足交换律。也就是说，将矩阵 A 与矩阵 B 相乘的结果不一定等于将矩阵 B 与矩阵 A 相乘的结果。

如前所述，连接是仿射变换矩阵包含第三列（常数值为 0、0、1）的原因。要将一个矩阵与另一个矩阵相乘，一个矩阵的列数必须与另一个矩阵的行数匹配。这意味着 2 x 3 矩阵不能与 2 x 3 矩阵相乘。因此，我们需要包含常数值的额外列。

反演操作从变换后的坐标生成原始坐标。给定坐标 (x, y)，它已由给定矩阵 A 变换为新坐标 (x', y')，则通过矩阵 A 的逆对坐标 (x', y') 进行变换可生成原始坐标 (x, y)。当矩阵与其逆相乘时，结果是单位矩阵。

# 图案

**图案**是一系列绘图操作，会反复绘制到图形上下文中。你可以像使用颜色一样使用图案。使用图案绘制时，Quartz 将页面划分为一组图案单元，每个单元的大小与图案图像相同，并使用你提供的回调绘制每个单元。图 6-1 显示绘制到窗口图形上下文中的图案。

图 6-1 绘制到窗口中的图案

![](img/27813df55b86de1947bd9777af9951a0_84_0.png)

## 图案的结构

图案单元是图案的基本组件。图 6-1（第 85 页）中所示图案的图案单元如图 6-2 所示。黑色矩形不是图案的一部分；它被绘制出来是为了显示图案单元的结束位置。

图 6-2 图案单元

![](img/27813df55b86de1947bd9777af9951a0_84_1.png)

此特定图案单元的大小包括四个彩色矩形的区域以及矩形上方和右侧的空间，如图 6-3 所示。图中围绕每个图案单元的黑色矩形不是单元的一部分；它被绘制出来是为了指示单元的边界。创建图案单元时，你定义单元的边界并在边界内绘制。

图 6-3 带有绘制黑色矩形以显示每个单元边界的图案单元

![](img/27813df55b86de1947bd9777af9951a0_85_0.png)

你可以指定 Quartz 在水平和垂直方向上绘制每个图案单元起始位置与下一个单元起始位置之间的间距。图 6-3 中的图案单元绘制方式使得一个图案单元的起始位置与下一个图案单元正好相隔一个图案宽度，从而使每个图案单元相互紧邻。图 6-4 中的图案单元在水平和垂直两个方向上都添加了间距。你可以为每个方向指定不同的间距值。如果将间距设置为小于图案单元的宽度或高度，图案单元将重叠。

图 6-4 图案单元之间的间距

![](img/27813df55b86de1947bd9777af9951a0_85_1.png)

绘制图案单元时，Quartz 使用图案空间作为坐标系。图案空间是一个抽象空间，它通过你在创建图案时指定的变换矩阵（即图案矩阵）映射到默认用户空间。

注意：图案空间与用户空间是分开的。未变换的图案空间映射到基础（未变换）用户空间，无论当前变换矩阵的状态如何。当你对图案空间应用变换时，Quartz 仅将变换应用于图案空间。

图案坐标系的默认约定与底层图形上下文的约定相同。默认情况下，Quartz 使用一个坐标系，其中正 x 值表示向右的位移，正 y 值表示向上的位移。但是，由 UIKit 创建的图形上下文使用不同的约定，其中正 y 值表示向下的位移。虽然此约定通常通过将变换连接到坐标系来应用于图形上下文，但在这种情况下，Quartz 还会修改图案空间的默认约定以使其匹配。

如果你不希望 Quartz 变换图案单元，可以指定单位矩阵。但是，通过提供变换矩阵，你可以实现有趣的效果。图 6-5 显示了缩放图 6-2 中所示图案单元的效果。图 6-6 演示了旋转图案单元。平移图案单元稍微微妙一些。图 6-7 显示了图案的原点，图案单元在水平和垂直两个方向上都进行了平移，因此图案不再像图 6-1（第 85 页）中那样紧贴窗口。

图 6-5 缩放的图案单元

![](img/27813df55b86de1947bd9777af9951a0_86_0.png)

图 6-6 旋转的图案单元

![](img/27813df55b86de1947bd9777af9951a0_86_1.png)



图 6-7 已翻译的图案单元

![](img/27813df55b86de1947bd9777af9951a0_87_0.png)

## 彩色图案和模板（未着色）图案

彩色图案具有固有的关联颜色。更改用于创建图案单元的着色方式，图案将失去其含义。苏格兰格子呢（如图 6-8 中所示的样本）是彩色图案的一个示例。彩色图案（如格子呢）中的颜色是在图案单元创建过程中指定的，而不是在图案绘制过程中指定的。

图 6-8 彩色图案具有固有颜色

![](img/27813df55b86de1947bd9777af9951a0_87_1.png)

其他图案仅根据其形状定义，因此可以将其视为模板图案、未着色图案，甚至图像掩码。图 6-9 中所示的红色和黑色星星均是同一图案单元的不同呈现。该单元本身由一个形状组成——一个填充的星形。在定义图案单元时，未将任何颜色与其关联。颜色是在图案绘制过程中指定的，而不是在图案单元创建过程中指定的。

图 6-9 模板图案没有固有颜色

![](img/27813df55b86de1947bd9777af9951a0_87_2.png)

你可以在 Quartz 2D 中创建任一类型的图案——彩色图案或模板图案。

## 平铺

平铺是将图案单元渲染到页面一部分的过程。当 Quartz 将图案渲染到设备时，Quartz 可能需要调整图案以适应设备空间。也就是说，由于用户空间单位与设备像素之间存在差异，在用户空间中定义的图案单元在渲染到设备时可能无法完美适配。

Quartz 有三种平铺选项可在必要时用于调整图案。Quartz 可以保留：

- 图案，代价是略微调整图案单元之间的间距，但不超过一个设备像素。这称为无畸变。
- 单元之间的间距，代价是略微畸变图案单元，但不超过一个设备像素。这称为最小畸变的恒定间距。
- 单元之间的间距（与最小畸变选项相同），代价是根据需要畸变图案单元以实现快速平铺。这称为恒定间距。

## 图案的工作原理

图案的工作方式与颜色类似，即先设置填充或描边图案，然后调用绘图函数。Quartz 将你设置的图案用作“油漆”。例如，如果要用纯色绘制填充矩形，则首先调用 CGContextSetFillColor 等函数来设置填充颜色。然后调用 CGContextFillRect 函数，使用你指定的颜色绘制填充矩形。要使用图案绘制，首先调用 CGContextSetFillPattern 函数来设置图案。然后调用 CGContextFillRect，使用你指定的图案实际绘制填充矩形。使用颜色绘制与使用图案绘制的区别在于，你必须定义图案。你将图案和颜色信息提供给函数 CGContextSetFillPattern。你将在“绘制彩色图案”（第 90 页）和“绘制模板图案”（第 95 页）中了解如何创建、设置和绘制图案。

以下是 Quartz 在幕后使用你提供的图案进行绘制的示例。当使用图案进行填充或描边时，Quartz 概念上会执行以下任务来绘制每个图案单元：

- 1. 保存图形状态。
- 2. 将当前变换矩阵平移到图案单元的原点。
- 3. 将 CTM 与图案矩阵连接。
- 4. 裁剪到图案单元的边界矩形。
- 5. 调用你的绘制回调来绘制图案单元。
- 6. 恢复图形状态。

Quartz 会为你处理所有平铺工作，反复将图案单元渲染到绘图空间，直到整个空间被绘制完毕。你可以使用图案进行填充或描边。图案单元可以是你指定的任何大小。如果要查看图案，应确保图案单元适合绘图空间。例如，如果你的图案单元为 8 个单位乘 10 个单位，并且你使用该图案描边一条宽度为 2 个单位的线，则图案单元将被裁剪，因为它宽 10 个单位。在这种情况下，你可能无法识别该图案。

### 绘制彩色图案

绘制彩色图案所需执行的五个步骤在以下部分中描述：

- 1. “编写绘制彩色图案单元的回调函数”（第 90 页）
- 2. “设置彩色图案颜色空间”（第 91 页）
- 3. “设置彩色图案的结构”（第 92 页）
- 4. “将彩色图案指定为填充或描边图案”（第 93 页）
- 5. “使用彩色图案绘制”（第 93 页）

这些是绘制模板图案所使用的相同步骤。两者的区别在于如何设置颜色信息。你可以在“完整的彩色图案绘制函数”（第 93 页）中查看所有步骤如何结合在一起。

### 编写绘制彩色图案单元的回调函数

图案单元的外观完全由你决定。对于本示例，清单 6-1（第 91 页）中的代码绘制了图 6-2（第 85 页）中所示的图案单元。请记住，围绕图案单元的黑线不是单元的一部分；它是绘制出来的，用于显示图案单元的边界大于代码绘制的矩形。你稍后将图案大小指定给 Quartz。

你的图案单元绘制函数是一个回调，遵循以下形式：

```
typedef void (*CGPatternDrawPatternCallback) (
    void *info,
    CGContextRef context
);
```

你可以随意命名回调。清单 6-1 中的回调名为 MyDrawColoredPattern。该回调接受两个参数：

- info，一个指向与图案关联的私有数据的通用指针。此参数是可选的；你可以传递 NULL。传递给回调的数据与你稍后创建图案时提供的数据相同。
- context，用于绘制图案单元的图形上下文。

清单 6-1 中的代码绘制的图案单元是任意的。你的代码绘制你创建的图案所需的任何内容。关于代码的这些细节很重要：

- 已声明图案大小。编写绘图代码时，需要牢记图案大小。在此，大小声明为全局变量。绘图函数不特别引用大小，除非在注释中。稍后，你将图案大小指定给 Quartz 2D。参见“设置彩色图案的结构”（第 92 页）。
- 绘图函数遵循 CGPatternDrawPatternCallback 回调类型定义所定义的原型。
- 代码中执行的绘图设置了颜色，因此这是一个彩色图案。

### 清单 6-1 绘制彩色图案单元的绘图回调

```
#define H_PATTERN_SIZE 16
#define V_PATTERN_SIZE 18

void MyDrawColoredPattern (void *info, CGContextRef myContext)
{
    float subunit = 5; // the pattern cell itself is 16 by 18

    CGRect myRect1 = {{0,0}, {subunit, subunit}},
    myRect2 = {{subunit, subunit}, {subunit, subunit}},
    myRect3 = {{0,subunit}, {subunit, subunit}},
    myRect4 = {{subunit,0}, {subunit, subunit}};

    CGContextSetRGBFillColor (myContext, 0, 0, 1, 0.5);
    CGContextFillRect (myContext, myRect1);
    CGContextSetRGBFillColor (myContext, 1, 0, 0, 0.5);
    CGContextFillRect (myContext, myRect2);
    CGContextSetRGBFillColor (myContext, 0, 1, 0, 0.5);
    CGContextFillRect (myContext, myRect3);
    CGContextSetRGBFillColor (myContext, .5, 0, .5, 0.5);
    CGContextFillRect (myContext, myRect4);
}
```

### 设置彩色图案颜色空间

清单 6-1（第 91 页）中的代码使用颜色绘制图案单元。你必须通过将基图案颜色空间设置为 NULL，确保 Quartz 使用你在绘图例程中使用的颜色进行绘制，如清单 6-2 所示。清单之后将对每个带编号的代码行进行详细说明。

### 清单 6-2 创建基图案颜色空间

```
CGColorSpaceRef patternSpace;

patternSpace = CGColorSpaceCreatePattern (NULL);    // 1
CGContextSetFillColorSpace (myContext, patternSpace);   // 2
CGColorSpaceRelease (patternSpace);                     // 3
```

代码的作用如下：

- 1. 通过调用函数 CGColorSpaceCreatePattern 并将 NULL 作为基颜色空间传递，创建适用于彩色图案的图案颜色空间。




- 2. 将填充颜色空间设置为模式颜色空间。如果您正在描边模式，请调用 CGContextSetStrokeColorSpace。

- 3. 释放模式颜色空间。

## 设置彩色模式的结构

有关模式结构的信息保存在 CGPattern 对象中。通过调用函数 CGPatternCreate 来创建 CGPattern 对象，其原型如清单 6-3 所示。

### 清单 6-3 CGPatternCreate 函数原型

```
CGPatternRef CGPatternCreate (
    void *info,
    CGRect bounds,
    CGAffineTransform matrix,
    float xStep,
    float yStep,
    CGPatternTiling tiling,
    int isColored,
    const CGPatternCallbacks *callbacks );
```

info 参数是指向您要传递给绘制回调的数据的指针。这与在“编写绘制彩色模式单元格的回调函数”（第 90 页）中讨论的指针相同。

您在 bounds 参数中指定模式单元格的大小。matrix 参数用于指定模式矩阵，该矩阵将模式坐标系映射到图形上下文的默认坐标系。如果您希望使用与图形上下文相同的坐标系来绘制模式，请使用单位矩阵。xStep 和 yStep 参数指定模式坐标系中单元格之间的水平和垂直间距。请参阅“模式的结构”（第 85 页）以复查有关 bounds、模式矩阵和间距的信息。

tiling 参数可以是以下三个值之一：

- kCGPatternTilingNoDistortion
- kCGPatternTilingConstantSpacingMinimalDistortion
- kCGPatternTilingConstantSpacing

请参阅“平铺”（第 89 页）以复查有关平铺的信息。

isColored 参数指定模式单元格是彩色模式（true）还是模板模式（false）。如果在此处传递 true，则您的绘制模式回调指定模式颜色，并且必须将模式颜色空间设置为彩色模式颜色空间（请参阅“设置彩色模式颜色空间”（第 91 页））。

传递给函数 CGPatternCreate 的最后一个参数是指向 CGPatternCallbacks 数据结构的指针。该结构包含三个字段：

```
struct CGPatternCallbacks
{
    unsigned int version;
    CGPatternDrawPatternCallback drawPattern;
    CGPatternReleaseInfoCallback releaseInfo;
};
```

将 version 字段设置为 0。drawPattern 字段是指向您的绘制回调的指针。releaseInfo 字段是指向回调的指针，该回调在释放 CGPattern 对象时被调用，以释放传递给绘制回调的 info 参数所占用的存储空间。如果您未在此参数中传递任何数据，请将此字段设置为 NULL。

## 将彩色模式指定为填充或描边模式

您可以通过调用相应的函数（CGContextSetFillPattern 或 CGContextSetStrokePattern）将模式用于填充或描边。Quartz 会对后续的任何填充或描边操作使用您的模式。

这些函数各接受三个参数：

- 图形上下文
- 您之前创建的 CGPattern 对象
- 颜色分量数组

虽然彩色模式提供其自身颜色，但您必须传递一个 alpha 值来告知 Quartz 绘制模式时的整体不透明度。alpha 值可从 1（完全不透明）变化到 0（完全透明）。以下代码行展示了如何为用于填充的彩色模式设置不透明度的示例。

```
float alpha = 1;
CGContextSetFillPattern (myContext, myPattern, &alpha);
```

## 使用彩色模式进行绘制

完成上述步骤后，您可以调用任何 Quartz 2D 绘图函数。您的模式将用作“油漆”。例如，您可以调用 CGContextStrokePath、CGContextFillPath、CGContextFillRect 或任何其他绘图函数。

## 一个完整的彩色模式绘制函数

清单 6-4 中的代码包含一个用于绘制彩色模式的函数。该函数包含之前讨论的所有步骤。清单之后是对每行带编号代码的详细说明。

### 清单 6-4 绘制彩色模式的函数

```
void MyColoredPatternPainting (CGContextRef myContext,
    CGRect rect)
{
    CGPatternRef   pattern;                // 1
    CGColorSpaceRef patternSpace;          // 2
    float           alpha = 1,             // 3
                    width, height;         // 4
    static const CGPatternCallbacks callbacks = {0,
        &MyDrawPattern,
        NULL};
// 5
CGContextSaveGState (myContext);
patternSpace = CGColorSpaceCreatePattern (NULL); // 6
CGContextSetFillColorSpace (myContext, patternSpace); // 7
CGColorSpaceRelease (patternSpace); // 8
pattern = CGPatternCreate (NULL, // 9
    CGRectMake (0, 0, H_PSIZE, V_PSIZE), // 10
    CGAffineTransformMake (1, 0, 0, 1, 0, 0), // 11
    H_PATTERN_SIZE, // 12
    V_PATTERN_SIZE, // 13
    kCGPatternTilingConstantSpacing, // 14
    true, // 15
    &callbacks); // 16
CGContextSetFillPattern (myContext, pattern, &alpha); // 17
CGPatternRelease (pattern); // 18
CGContextFillRect (myContext, rect); // 19
CGContextRestoreGState (myContext);
}
```

代码的作用如下：

- 1. 为稍后创建的 CGPattern 对象声明存储空间。
- 2. 为稍后创建的模式颜色空间声明存储空间。
- 3. 声明 alpha 变量并将其设置为 1，以指定模式的不透明度为完全不透明。
- 4. 声明变量以保存窗口的高度和宽度。在此示例中，模式绘制在窗口区域上。
- 5. 声明并填充回调结构，将 0 传递为版本，并传递绘制回调函数的指针。此示例不提供释放信息回调，因此该字段设置为 NULL。
- 6. 创建模式颜色空间对象，将模式的基础颜色空间设置为 NULL。绘制彩色模式时，模式在绘制回调中提供其自身颜色，因此将颜色空间设置为 NULL。
- 7. 将填充颜色空间设置为刚刚创建的模式颜色空间对象。
- 8. 释放模式颜色空间对象。
- 9. 传递 NULL，因为模式不需要向绘制回调传递任何其他信息。
- 10. 传递指定模式单元格边界的 CGRect 对象。
- 11. 传递 CGAffineTransform 矩阵，指定如何将模式空间转换为使用模式的上下文的默认用户空间。此示例传递单位矩阵。
- 12. 将水平模式大小作为每个单元格起始位置之间的水平位移传递。在此示例中，一个单元格紧挨着下一个单元格绘制。
- 13. 将垂直模式大小作为每个单元格起始位置之间的垂直位移传递。
- 14. 传递常量 kCGPatternTilingConstantSpacing 以指定 Quartz 应如何呈现模式。有关更多信息，请参阅“平铺”（第 89 页）。
- 15. 为 isColored 参数传递 true，以指定模式是彩色模式。
- 16. 传递指向回调结构的指针，该结构包含版本信息，以及指向绘制回调函数的指针。
- 17. 设置填充模式，传递上下文、刚刚创建的 CGPattern 对象以及指向 alpha 值的指针，该值指定 Quartz 应用于模式的不透明度。
- 18. 释放 CGPattern 对象。
- 19. 填充与传递给 MyColoredPatternPainting 例程的窗口大小相同的矩形。Quartz 使用刚刚设置的模式填充该矩形。

## 绘制模板模式

绘制模板模式需要执行的五个步骤在以下部分中描述：

- 1. “编写绘制模板模式单元格的回调函数”（第 95 页）
- 2. “设置模板模式颜色空间”（第 96 页）
- 3. “设置模板模式的结构”（第 97 页）
- 4. “将模板模式指定为填充或描边模式”（第 97 页）
- 5. “使用模板模式进行绘制”（第 98 页）

这些实际上与绘制彩色模式所用的步骤相同。两者之间的区别在于如何设置颜色信息。您可以在“完整的模板模式绘制函数”（第 98 页）中查看所有步骤如何结合在一起。

## 编写绘制模板模式单元格的回调函数

您为绘制模板模式编写的回调遵循与彩色模式单元格中所述相同的形式。请参阅“编写绘制彩色模式单元格的回调函数”（第 90 页）。唯一的区别是，您的绘制回调不指定任何颜色。图 6-10 所示的模式单元格不从绘制回调获取其颜色。颜色在模式颜色空间中在绘制颜色之外设置。




## 图 6-10 模板图案单元

![](img/27813df55b86de1947bd9777af9951a0_95_0.png)

查看清单 6-5 中的代码，该代码绘制图 6-10 所示的图案单元。请注意，该代码仅创建路径并填充路径。代码未设置颜色。

### 清单 6-5 绘制模板图案单元的绘制回调

```
#define PSIZE 16 // size of the pattern cell
static void MyDrawStencilStar (void *info, CGContextRef myContext)
{
    int k;
    double r, theta;
    r = 0.8 * PSIZE / 2;
    theta = 2 * M_PI * (2.0 / 5.0); // 144 degrees
    CGContextTranslateCTM (myContext, PSIZE/2, PSIZE/2);
    CGContextMoveToPoint(myContext, 0, r);
    for (k = 1; k <= 5; k++) {
        CGContextAddLineToPoint (myContext,
            r * sin(k * theta),
            r * cos(k * theta));
    }
    CGContextClosePath(myContext);
    CGContextFillPath(myContext);
}
```

## 设置模板图案颜色空间

模板图案要求您为 Quartz 设置一个图案颜色空间以供绘制，如清单 6-6 所示。清单之后对每个带编号的代码行进行了详细说明。

### 清单 6-6 为模板图案创建图案颜色空间的代码

```
CGPatternRef pattern;
CGColorSpaceRef baseSpace;
CGColorSpaceRef patternSpace;
baseSpace = CGColorSpaceCreateWithName (kCGColorSpaceGenericRGB); // 1
patternSpace = CGColorSpaceCreatePattern (baseSpace); // 2
CGContextSetFillColorSpace (myContext, patternSpace); // 3
CGColorSpaceRelease(patternSpace); // 4
CGColorSpaceRelease(baseSpace); // 5
```

代码作用如下：

- 1. 此函数创建通用 RGB 颜色空间。通用颜色空间将颜色匹配交给系统。有关详细信息，请参阅“创建通用颜色空间”（第 70 页）。
- 2. 创建图案颜色空间。您提供的颜色空间指定图案中颜色的表示方式。稍后，为图案设置颜色时，必须使用图案颜色空间来设置。对于本示例，您需要使用 RGB 值指定颜色。
- 3. 设置填充图案时使用的颜色空间。您可以通过调用函数 CGContextSetStrokeColorSpace 来设置描边颜色空间。
- 4. 释放图案颜色空间对象。
- 5. 释放基础颜色空间对象。

## 设置模板图案的结构

您指定图案结构的信息，与彩色图案的方式相同——通过调用函数 CGPatternCreate。唯一的区别是，您为 isColored 参数传递 false。有关您向 CGPatternCreate 函数提供的参数的更多信息，请参阅“设置彩色图案的结构”（第 92 页）。

## 将模板图案指定为填充或描边图案

您可以通过调用相应的函数 CGContextSetFillPattern 或 CGContextSetStrokePattern，将图案用于填充或描边。Quartz 将对后续的任何填充或描边使用您的图案。

这些函数各接受三个参数：

- 图形上下文
- 您先前创建的 CGPattern 对象
- 颜色分量数组

模板图案在绘制回调中不提供颜色，因此您必须向填充或描边函数传递颜色，以告知 Quartz 使用什么颜色。清单 6-7 显示了如何为模板图案设置颜色的示例。颜色数组中的值由 Quartz 在您先前设置的颜色空间中解释。由于本示例使用设备 RGB，颜色数组包含红色、绿色和蓝色分量的值。第四个值指定颜色的不透明度。

### 清单 6-7 为彩色图案设置不透明度的代码

```
static const float color[4] = { 0, 1, 1, 0.5 }; //cyan, 50% transparent
CGContextSetFillPattern (myContext, myPattern, color);
```

## 使用模板图案进行绘制

完成前面的步骤后，您可以调用任何 Quartz 2D 绘图函数。您的图案将用作“油漆”。例如，您可以调用 CGContextStrokePath、CGContextFillPath、CGContextFillRect 或任何其他绘图函数。

## 完整的模板图案绘图函数

清单 6-8 中的代码包含一个绘制模板图案的函数。该函数包含前面讨论的所有步骤。清单之后对每个带编号的代码行进行了详细说明。

### 清单 6-8 绘制模板图案的函数

```
#define PSIZE 16

void MyStencilPatternPainting (CGContextRef myContext,
                               const Rect *windowRect)
{
    CGPatternRef pattern;
    CGColorSpaceRef baseSpace;
    CGColorSpaceRef patternSpace;
    static const float color[4] = { 0, 1, 0, 1 };
    static const CGPatternCallbacks callbacks = {0, &drawStar, NULL}; // 1

    baseSpace = CGColorSpaceCreateDeviceRGB (); // 3
    patternSpace = CGColorSpaceCreatePattern (baseSpace); // 4
    CGContextSetFillColorSpace (myContext, patternSpace); // 5
    CGColorSpaceRelease (patternSpace);
    CGColorSpaceRelease (baseSpace);
    pattern = CGPatternCreate (NULL, CGRectMake(0, 0, PSIZE, PSIZE),
                               CGAffineTransformIdentity, PSIZE, PSIZE,
                               kCGPatternTilingConstantSpacing,
                               false, &callbacks); // 6
    CGContextSetFillPattern (myContext, pattern, color); // 7
    CGPatternRelease (pattern); // 8
    CGContextFillRect (myContext,CGRectMake (0,0,PSIZE*20,PSIZE*20)); // 9
}
```

代码作用如下：

- 1. 声明一个数组来保存颜色值，并将该值（将在 RGB 颜色空间中）设置为不透明绿色。
- 2. 声明并填充回调结构，将 0 作为版本传递，并传递指向绘制回调函数的指针。本示例不提供释放信息回调，因此该字段设置为 NULL。
- 3. 创建 RGB 设备颜色空间。如果图案绘制到显示器上，则需要提供此类颜色空间。
- 4. 从 RGB 设备颜色空间创建图案颜色空间对象。
- 5. 将填充颜色空间设置为您刚刚创建的图案颜色空间对象。
- 6. 创建图案对象。请注意，倒数第二个参数——isColored 参数——为 false。模板图案不提供颜色，因此您必须为此参数传递 false。所有其他参数与传递给彩色图案示例的参数类似。有关详细信息，请参阅“完整的彩色图案绘图函数”（第 93 页）。
- 7. 设置填充图案，传递先前声明的颜色数组。
- 8. 释放 CGPattern 对象。
- 9. 填充矩形。Quartz 将使用您刚刚设置的图案填充矩形。

# 第 6 章
# 图案

# 第 6 章
# 图案

# 阴影

阴影是在图形对象下方绘制并偏移的图像，使阴影模拟投射到图形对象上的光源效果，如图 7-1 所示。文本也可以添加阴影。阴影可以使图像看起来具有三维效果，或仿佛在漂浮。

### 图 7-1 阴影

![](img/27813df55b86de1947bd9777af9951a0_100_0.png)

阴影具有三个特征：

- x 偏移量，指定阴影在水平方向上相对于图像的偏移距离。
- y 偏移量，指定阴影在垂直方向上相对于图像的偏移距离。
- 模糊值，指定图像是具有硬边（如图 7-2 左侧所示）还是扩散边（如图右侧所示）。

本章介绍阴影的工作原理，并展示如何使用 Quartz 2D API 创建阴影。

### 图 7-2 无模糊的阴影和带有柔边的阴影

![](img/27813df55b86de1947bd9777af9951a0_100_1.png)

## 阴影的工作原理

Quartz 中的阴影是图形状态的一部分。您调用函数 `CGContextSetShadow`，传递图形上下文、偏移值和模糊值。设置阴影后，您绘制的任何对象都会带有阴影，该阴影在设备 RGB 颜色空间中使用具有 1/3 Alpha 值的黑色绘制。换句话说，阴影是使用 RGBA 值 {0, 0, 0, 1.0/3.0} 绘制的。

您可以通过调用函数 `CGContextSetShadowWithColor` 绘制彩色阴影，传递图形上下文、偏移值、模糊值和 `CGColor` 对象。颜色所需的值取决于您要绘制的颜色空间。

在调用 `CGContextSetShadow` 或 `CGContextSetShadowWithColor` 之前保存图形状态，您可以通过恢复图形状态来关闭阴影。您还可以通过将阴影颜色设置为 `NULL` 来禁用阴影。

## 阴影绘制约定因上下文而异

前面描述的偏移量指定阴影相对于投射阴影的图像的位置。这些偏移量由上下文解释，并用于计算阴影的位置：

- 正 x 偏移量表示阴影位于图形对象的右侧。
- 在 Mac OS X 中，正 y 偏移量表示向上位移。这与 Quartz 2D 的默认坐标系匹配。
- 在 iOS 中，如果您的应用程序使用 Quartz 2D API 创建 PDF 或位图上下文，正 y 偏移量表示向上位移。
- 在 iOS 中，如果图形上下文由 UIKit 创建（例如由 `UIView` 对象创建的图形上下文，或通过调用 `UIGraphicsBeginImageContextWithOptions` 函数创建的上下文），则正 y 偏移量表示向下位移。这与 UIKit 坐标系的绘制约定匹配。
- 阴影绘制约定不受当前变换矩阵的影响。

## 使用阴影进行绘制

按以下步骤使用阴影进行绘制：

- 1. 保存图形状态。
- 2. 调用函数 `CGContextSetShadow`，传递适当的值。
- 3. 执行要应用阴影的所有绘图操作。
- 4. 恢复图形状态。





按照以下步骤使用彩色阴影进行绘制：

- 1. 保存图形状态。
- 2. 创建 CGColorSpace 对象，以确保 Quartz 正确解释阴影颜色值。
- 3. 创建 CGColor 对象，指定要使用的阴影颜色。
- 4. 调用函数 CGContextSetShadowWithColor，传递适当的值。
- 5. 执行所有要应用阴影的绘制。
- 6. 恢复图形状态。

图 7-3 中的两个矩形都绘制了阴影——其中一个使用了彩色阴影。

## 图 7-3 彩色阴影和灰色阴影

![](img/27813df55b86de1947bd9777af9951a0_102_0.png)

## 清单 7-1 设置阴影的函数

```
void MyDrawWithShadows (CGContextRef myContext,
   float wd, float ht)
{
   CGSize   myShadowOffset = CGSizeMake (-15, 20);   // 2
   float    myColorValues[] = {1, 0, 0, .6};         // 3
   CGColorRef myColor;                               // 4
   CGColorSpaceRef myColorSpace;                     // 5

   CGContextSaveGState(myContext);                   // 6

   CGContextSetShadow (myContext, myShadowOffset, 5); // 7
   // Your drawing code here                           // 8
   CGContextSetRGBFillColor (myContext, 0, 1, 0, 1);
   CGContextFillRect (myContext, CGRectMake (wd/3 + 75, ht/2, wd/4, ht/4));

   myColorSpace = CGColorSpaceCreateDeviceRGB ();    // 9
   myColor = CGColorCreate (myColorSpace, myColorValues); // 10
   CGContextSetShadowWithColor (myContext, myShadowOffset, 5, myColor); // 11
   // Your drawing code here                           // 12
   CGContextSetRGBFillColor (myContext, 0, 0, 1, 1);
   CGContextFillRect (myContext, CGRectMake (wd/3-75,ht/2-100,wd/4,ht/4));
   CGColorRelease (myColor); // 13
   CGColorSpaceRelease (myColorSpace); // 14
   CGContextRestoreGState(myContext); // 15
}
```

代码的作用如下：

- 1. 接受三个参数——一个图形上下文，以及构建矩形时使用的宽度和高度。
- 2. 声明并创建一个包含阴影偏移值的 CGSize 对象。这些值指定相对于对象向左偏移 15 个单位、向上偏移 20 个单位的阴影偏移。
- 3. 声明一个颜色值数组。本示例使用 RGBA，但这些值在连同颜色空间一起传递给 Quartz 之前都没有任何含义，颜色空间对于 Quartz 正确解释这些值是必需的。
- 4. 声明颜色引用的存储空间。
- 5. 声明颜色空间引用的存储空间。
- 6. 保存当前图形状态，以便稍后恢复。
- 7. 设置阴影，使用先前声明的偏移值和模糊值 5，该值表示柔和的阴影边缘。阴影将显示为灰色，其 RGBA 值为 {0, 0, 0, 1/3}。
- 8. 接下来的两行代码绘制图 7-3（第 103 页）右侧的矩形。请将这些行替换为您自己的绘制代码。
- 9. 创建设备 RGB 颜色空间。创建 CGColor 对象时需要提供颜色空间。
- 10. 创建 CGColor 对象，提供设备 RGB 颜色空间和先前声明的 RGBA 值。该对象指定阴影颜色，在此示例中为带有 0.6 Alpha 值的红色。
- 11. 设置彩色阴影，提供刚才创建的红色。阴影使用先前创建的偏移量和模糊值 5，该值表示柔和的阴影边缘。
- 12. 接下来的两行代码绘制图 7-3（第 103 页）左侧的矩形。请将这些行替换为您自己的绘制代码。
- 13. 释放颜色对象，因为它不再需要。
- 14. 释放颜色空间对象，因为它不再需要。
- 15. 将图形状态恢复到设置阴影之前的状态。

# 渐变

Quartz 提供了两种用于创建渐变的不透明数据类型——CGShadingRef 和 CGGradientRef。您可以使用其中任意一种来创建轴向或径向渐变。渐变是一种从一种颜色过渡到另一种颜色的填充。

轴向渐变（也称为线性渐变）沿两个定义端点之间的轴线变化。位于垂直于轴线的直线上的所有点都具有相同的颜色值。

径向渐变是一种沿两个定义端点之间的轴线径向变化的填充，这两个端点通常都是圆。如果点位于圆周上，且该圆的中心点落在轴线上，则这些点共享相同的颜色值。渐变的圆形部分半径由端点圆的半径定义；每个中间圆的半径从一端线性变化到另一端。

本章提供了使用 Quartz 可以创建的线性和径向渐变示例，比较了绘制渐变的两种方法，然后展示了如何使用每种不透明数据类型来创建渐变。

## 轴向和径向渐变示例

Quartz 函数为创建渐变效果提供了丰富的词汇。本节展示了您可以实现的一些结果。图 8-1 中的轴向渐变在一种橙色阴影和一种黄色阴影之间变化。在此示例中，轴线相对于原点呈 45 度角。

图 8-1 沿 45 度轴线的轴向渐变

![](img/27813df55b86de1947bd9777af9951a0_104_0.png)

Quartz 还允许您沿轴线指定颜色和位置，以创建更复杂的轴向渐变，如图 8-2 所示。起点的颜色是一种红色阴影，终点的颜色是一种紫色阴影。但是，轴线上还有五个位置，其颜色分别设置为橙色、黄色、绿色、蓝色和靛蓝色。您可以将结果视为沿同一轴线的六个连续线性渐变。虽然此处使用的轴线与图 8-1 中使用的相同（45 度角），但不必如此。轴线的角度由您提供的起点和终点定义。

## 图 8-2 使用七个位置和颜色创建的轴向渐变

![](img/27813df55b86de1947bd9777af9951a0_105_0.png)

图 8-3 显示了一个在小而明亮的红色圆和较大的黑色圆之间变化的径向渐变。

## 图 8-3 在两个圆之间变化的径向渐变

![](img/27813df55b86de1947bd9777af9951a0_105_1.png)

使用 Quartz 时，您不局限于基于颜色变化创建渐变；您可以仅改变 Alpha 值，也可以连同其他颜色分量一起改变 Alpha 值。图 8-4 显示了一个渐变，其红、绿、蓝分量保持不变，而 Alpha 值从 1.0 变化到 0.1。

## 图 8-4 仅通过改变 Alpha 分量创建的径向渐变

![](img/27813df55b86de1947bd9777af9951a0_106_0.png)

您可以定位径向渐变中的圆来创建各种形状。如果一个圆部分或完全位于另一个圆之外，Quartz 会为周长不相等的圆创建圆锥面，为周长相等的圆创建圆柱面。径向渐变的常见用途是创建带阴影的球体，如图 8-5 所示。在此示例中，一个单点（半径为 0 的圆）位于一个较大的圆内。

## 图 8-5 在点和圆之间变化的径向渐变

![](img/27813df55b86de1947bd9777af9951a0_106_1.png)

您可以通过嵌套多个类似图 8-6 所示形状的径向渐变来创建更复杂的效果。形状的环面部分是使用同心圆创建的。

## 图 8-6 嵌套径向渐变

![](img/27813df55b86de1947bd9777af9951a0_107_0.png)

## CGShading 和 CGGradient 对象的比较

有两种可用于创建渐变的对象类型，您可能想知道哪个最好用。本节有助于回答这个问题。

CGShadingRef 不透明数据类型让您控制渐变中每个点的颜色如何计算。在创建 CGShading 对象之前，必须先创建一个 CGFunction 对象（CGFunctionRef），该对象定义用于计算渐变中颜色的函数。编写自定义函数让您有自由创建平滑渐变，例如图 8-1（第 105 页）、图 8-3（第 106 页）和图 8-5（第 107 页）中所示的渐变，或者更非传统的效果，例如图 8-12（第 120 页）中所示的效果。

创建 CGShading 对象时，您需要指定它是轴向（线性）还是径向。除了渐变计算函数（封装为 CGFunction 对象）外，您还需要提供颜色空间，以及起点和终点或半径，具体取决于您绘制的是轴向渐变还是径向渐变。在绘制时，您只需将 CGShading 对象连同绘制上下文一起传递给函数 CGContextDrawShading。Quartz 会为渐变中的每个点调用您的渐变计算函数。

CGGradient 对象是 CGShading 对象的一个子集，设计时以易用性为目标。CGGradientRef 不透明数据类型使用简单，因为 Quartz 会为您计算渐变中每个点的颜色——您不需要提供渐变计算函数。创建渐变对象时，您需要提供一个位置和颜色数组。Quartz 会为每组相邻位置计算渐变，使用您分配给每个位置的颜色作为渐变的端点。您可以将渐变对象设置为使用单个起始位置和结束位置，如图 8-1（第 105 页）所示，也可以提供多个点来创建类似图 8-2（第 106 页）所示的效果。能够提供超过两个位置是相对于 CGShading 对象的优势，后者仅限于两个位置。

创建 CGGradient 对象时，您只需设置颜色空间、位置以及每个位置的颜色。使用渐变对象向上下文绘制时，您需要指定 Quartz 应绘制轴向渐变还是径向渐变。在绘制时，您需要指定起点和终点或半径，具体取决于您绘制的是轴向渐变还是径向渐变，这与 CGShading 对象不同，后者的几何形状在创建时而非绘制时定义。

表 8-1 总结了两种不透明数据类型之间的差异。





### 表 8-1 CGShading 和 CGGradient 对象的区别

| CGGradient | CGShading |
| :--- | :--- |
| 可使用同一对象绘制轴向和径向渐变。 | 需为轴向和径向渐变分别创建对象。 |
| 在绘制时设置渐变的几何形状。 | 在创建对象时设置渐变的几何形状。 |
| Quartz 计算渐变中每个点的颜色。 | 必须提供一个回调函数来计算渐变中每个点的颜色。 |
| 轻松定义多于两个位置和颜色。 | 需设计回调函数以使用多于两个位置和颜色，因此需要多花些工夫。 |

## 超出渐变末端扩展颜色

创建渐变时，可以选择用纯色填充渐变两端之外的空间。Quartz 使用渐变边界处定义的颜色作为填充颜色。您可以扩展渐变的起点、终点或两者。该选项可应用于使用 CGShading 对象或 CGGradient 对象创建的轴向或径向渐变。每种对象都提供可用于设置扩展选项的常量，如“使用 CGGradient 对象”（第 110 页）和“使用 CGShading 对象”（第 113 页）中所示。

图 8-7 显示了在起点和终点都扩展的轴向渐变。图中的线显示了渐变轴。如您所见，填充颜色对应于起点和终点的颜色。

### 图 8-7 扩展轴向渐变

![](img/27813df55b86de1947bd9777af9951a0_108_0.png)

图 8-8 对比了未使用扩展选项的径向渐变和同时对起点和终点使用扩展选项的径向渐变。Quartz 获取起始和结束颜色值，并使用这些纯色扩展表面，如图所示。图中显示了起始和结束圆以及渐变轴。

### 图 8-8 扩展径向渐变

![](img/27813df55b86de1947bd9777af9951a0_109_0.png)

## 使用 CGGradient 对象

CGGradient 对象是渐变的抽象定义——它仅指定颜色和位置，而不指定几何形状。您可以将同一对象用于轴向和径向几何形状。作为抽象定义，CGGradient 对象可能比其对应对象 CGShading 对象更易于重用。由于 CGGradient 对象未锁定几何形状，因此可以根据相同的颜色方案迭代绘制渐变，而无需在多个 CGGradient 对象中占用内存资源。

由于 Quartz 会为您计算渐变，因此使用 CGGradient 对象创建和绘制渐变相当简单，只需执行以下步骤：

- 1. 创建 CGGradient 对象，提供颜色空间、两个或多个颜色分量的数组、两个或多个位置的数组，以及两个数组中各自的项目数。
- 2. 通过调用 CGContextDrawLinearGradient 或 CGContextDrawRadialGradient 绘制渐变，并提供上下文、CGGradient 对象、绘制选项以及起始和结束几何形状（轴向渐变的点，或径向渐变的圆心和半径）。
- 3. 当不再需要 CGGradient 对象时将其释放。

位置是一个范围为 0.0 到 1.0（含）的 CGFloat 值，用于指定沿渐变轴的归一化距离。值 0.0 指定轴的起点，而 1.0 指定轴的终点。其他值指定距离的比例，例如 0.25 表示从起点开始的四分之一距离，0.5 表示轴上的中点。至少，Quartz 使用两个位置。如果为位置数组传递 NULL，Quartz 将第一个位置设为 0，第二个位置设为 1。

每种颜色的颜色分量数量取决于颜色空间。对于屏幕绘制，您将使用 RGB 颜色空间。由于 Quartz 带有 alpha 通道进行绘制，每种屏幕颜色都有四个分量——红色、绿色、蓝色和 alpha。因此，对于屏幕绘制，您提供的颜色分量数组中的元素数量必须包含位置数量的四倍。Quartz RGBA 颜色分量的值范围为 0.0 到 1.0（含）。

清单 8-1 是一个创建 CGGradient 对象的代码片段。在声明必要的变量后，代码设置位置和所需的颜色分量数量（本示例中为 2 X 4 = 8）。它创建一个通用 RGB 颜色空间。（在 iOS 中，由于不提供通用 RGB 颜色空间，您的代码应改为调用 CGColorSpaceCreateWithDeviceRGB。）然后，它将必要的参数传递给函数 CGGradientCreateWithColorComponents。如果您的应用程序设置了 CGColor 对象，也可以使用函数 CGGradientCreateWithColors，这非常方便。

### 清单 8-1 创建 CGGradient 对象

```
CGGradientRef myGradient;
CGColorSpaceRef myColorspace;
size_t num_locations = 2;
CGFloat locations[2] = { 0.0, 1.0 };
CGFloat components[8] = { 1.0, 0.5, 0.4, 1.0, // Start color
                          0.8, 0.8, 0.3, 1.0 }; // End color

myColorspace = CGColorSpaceCreateWithName(kCGColorSpaceGenericRGB);
myGradient = CGGradientCreateWithColorComponents(myColorspace, components,
                                                  locations, num_locations);
```

创建 CGGradient 对象后，可以使用它绘制轴向或线性渐变。清单 8-2 是一个代码片段，用于声明并设置线性渐变的起点和终点，然后绘制渐变。图 8-1（第 105 页）显示了结果。代码未显示如何获取 CGContext 对象 (myContext)。

### 清单 8-2 使用 CGGradient 对象绘制轴向渐变

```
CGPoint myStartPoint, myEndPoint;
myStartPoint.x = 0.0;
myStartPoint.y = 0.0;
myEndPoint.x = 1.0;
myEndPoint.y = 1.0;
CGContextDrawLinearGradient (myContext, myGradient, myStartPoint, myEndPoint,
                              0);
```

清单 8-3 是一个代码片段，它使用清单 8-1（第 111 页）中创建的 CGGradient 对象来绘制图 8-9（第 112 页）中所示的径向渐变。此示例说明了通过用纯色填充来扩展渐变区域的结果。

### 清单 8-3 使用 CGGradient 对象绘制径向渐变

```
CGPoint myStartPoint, myEndPoint;
CGFloat myStartRadius, myEndRadius;
myStartPoint.x = 0.15;
myStartPoint.y = 0.15;
myEndPoint.x = 0.5;
myEndPoint.y = 0.5;
myEndRadius = 0.5;
myStartRadius = 0.1;
myEndRadius = 0.25;
CGContextDrawRadialGradient (myContext, myGradient, myStartPoint,
myStartRadius, myEndPoint, myEndRadius,
kCGGradientDrawsAfterEndLocation);
```

### 图 8-9 使用 CGGradient 对象绘制的径向渐变

![](img/27813df55b86de1947bd9777af9951a0_111_0.png)

图 8-4（第 107 页）中所示的径向渐变是使用清单 8-4 中显示的变量创建的。

### 清单 8-4 通过变化 alpha 创建径向渐变所用的变量

```
CGPoint myStartPoint, myEndPoint;
CGFloat myStartRadius, myEndRadius;
myStartPoint.x = 0.2;
myStartPoint.y = 0.5;
myEndPoint.x = 0.65;
myEndPoint.y = 0.5;
myStartRadius = 0.1;
myEndRadius = 0.25;
size_t num_locations = 2;
CGFloat locations[2] = { 0, 1.0 };
CGFloat components[8] = { 0.95, 0.3, 0.4, 1.0,
0.95, 0.3, 0.4, 0.1 };
```

清单 8-5 显示了用于创建图 8-10 中所示的具有三个位置的灰度渐变的变量。

### 清单 8-5 创建灰度渐变所用的变量

```
size_t num_locations = 3;
CGFloat locations[3] = { 0.0, 0.5, 1.0};
CGFloat components[12] = { 1.0, 1.0, 1.0, 1.0,
0.5, 0.5, 0.5, 1.0,
```

### 图 8-10 具有三个位置的轴向渐变

![](img/27813df55b86de1947bd9777af9951a0_112_0.png)

## 使用 CGShading 对象

通过创建 CGShading 对象并调用函数 CGShadingCreateAxial 或 CGShadingCreateRadial 来设置渐变，需提供以下参数：

- 一个 CGColorSpace 对象，用于描述 Quartz 在解释回调提供的颜色分量值时所使用的颜色空间。
- 起点和终点。对于轴向渐变，这些是轴的起始和结束坐标（在用户空间中）。对于径向渐变，这些是起始和结束圆的圆心坐标。
- 起始和结束半径（仅用于径向渐变），用于定义渐变区域的圆。
- 一个 CGFunction 对象，您可通过调用本节稍后讨论的函数 CGFunctionCreate 获得该对象。此回调例程必须返回要在特定点绘制的颜色。
- 布尔值，用于指定是否用纯色填充起点或终点之外的区域。

您提供给 CGShading 创建函数的 CGFunction 对象包含一个回调结构以及 Quartz 实现回调所需的所有信息。设置 CGShading 对象时最棘手的部分可能是创建 CGFunction 对象。当您调用函数 CGFunctionCreate 时，需提供以下内容：

- 您的回调所需的任何数据的指针。





- 回调函数的输入值数量。Quartz 要求你的回调函数接受一个输入值。

- 浮点数值数组。Quartz 仅向你的回调函数提供该数组中的一个元素。输入值范围可从 0（渐变起点的颜色）到 1（渐变终点的颜色）。

- 你的回调函数提供的输出值数量。对于每个输入值，你的回调函数必须为每个颜色分量和一个表示不透明度的 alpha 值提供数值。Quartz 会在你创建并提供给 CGShading 创建函数的颜色空间中解释颜色分量值。例如，如果你使用的是 RGB 颜色空间，则将 4 作为输出值数量提供（R、G、B 和 A）。

- 指定每个颜色分量和一个 alpha 值的浮点数值数组。

- 回调数据结构，包含结构体的版本（将此字段设置为 0）、用于生成颜色分量值的回调函数，以及用于释放 info 参数中提供给回调函数的数据的可选释放回调函数。如果将回调函数命名为 myCalculateShadingValues，则其形式如下：

```
void myCalculateShadingValues (void *info, const float *in, float *out)
```

创建 CGShading 对象后，如果需要，可以设置额外的裁剪。然后，调用函数 CGContextDrawShading 使用渐变绘制上下文的裁剪区域。调用此函数时，Quartz 会调用你的回调函数以获取从起点到终点的颜色值。

当不再需要 CGShading 对象时，通过调用函数 CGShadingRelease 将其释放。

“使用 CGShading 对象绘制轴向渐变”（第 114 页）和“使用 CGShading 对象绘制径向渐变”（第 120 页）提供了使用 CGShading 对象绘制渐变的代码分步说明。

### 使用 CGShading 对象绘制轴向渐变

轴向渐变和径向渐变需要执行类似的步骤。本示例展示了如何使用 CGShading 对象绘制轴向渐变，在图形上下文中创建半圆裁剪路径，然后将渐变绘制到裁剪后的上下文，以实现图 8-11 所示的输出。

## 图 8-11 已裁剪并绘制的轴向渐变

![](img/27813df55b86de1947bd9777af9951a0_114_0.png)

要绘制图中所示的轴向渐变，请按照这些章节中解释的步骤操作：

- 1. “设置 CGFunction 对象以计算颜色值”（第 115 页）
- 2. “为轴向渐变创建 CGShading 对象”（第 117 页）
- 3. “裁剪上下文”（第 117 页）
- 4. “使用 CGShading 对象绘制轴向渐变”（第 118 页）
- 5. “释放对象”（第 118 页）

#### 设置 CGFunction 对象以计算颜色值

你可以以任何喜欢的方式计算颜色值，只要你的颜色计算函数接受三个参数：

- `void *info`。这是 NULL 或指向你传递给 CGShading 创建函数的数据的指针。
- `const float *in`。Quartz 将 in 数组传递给你的回调函数。数组中的值必须在为你的 CGFunction 对象定义的输入值范围内。对于本示例，输入范围是 0 到 1；请参见清单 8-7（第 116 页）。
- `float *out`。你的回调函数将 out 数组传递给 Quartz。它包含颜色空间中每个颜色分量的一个元素，以及一个 alpha 值。输出值应在为你的 CGFunction 对象定义的输出值范围内。对于本示例，输出范围是 0 到 1；请参见清单 8-7（第 116 页）。

有关这些参数的更多信息，请参见 CGFunctionEvaluateCallback。

清单 8-6 显示了一个函数，该函数通过将常量数组中定义的值乘以输入值来计算颜色分量值。由于输入值范围为 0 到 1，输出值范围从黑色（对于 RGB，值为 0、0、0）到 (1, 0, 0.5)（紫色色调）。请注意，最后一个分量始终设置为 1，因此颜色始终完全不透明。

## 清单 8-6 计算颜色分量值

```
static void myCalculateShadingValues (void *info,
                                      const float *in,
                                      float *out)
{
    float v;
    size_t k, components;
    static const float c[] = {1, 0, .5, 0 };

    components = (size_t)info;

    v = *in;
    for (k = 0; k < components -1; k++)
        *out++ = c[k] * v;
    *out++ = 1;
}
```

编写用于计算颜色值的回调函数后，将其作为 CGFunction 对象的一部分进行封装。当你创建 CGShading 对象时，就是将此 CGFunction 对象提供给 Quartz。清单 8-7 显示了一个创建包含清单 8-6 中回调函数的 CGFunction 对象的函数。每行带编号代码的详细说明出现在清单之后。

## 清单 8-7 创建 CGFunction 对象

```
static CGFunctionRef myGetFunction (CGColorSpaceRef colorspace) // 1
{
    size_t components;
    static const float input_value_range [2] = { 0, 1 };
    static const float output_value_ranges [8] = { 0, 1, 0, 1, 0, 1, 0, 1 };
    static const CGFunctionCallBacks callbacks = { 0, // 2
        &myCalculateShadingValues,
        NULL };

    components = 1 + CGColorSpaceGetNumberOfComponents (colorspace); // 3
    return CGFunctionCreate ((void *) components, // 4
        1, // 5
        input_value_range, // 6
        components, // 7
        output_value_ranges, // 8
        &callbacks); // 9
}
```

代码的作用如下：

- 1. 将颜色空间作为参数。
- 2. 声明一个回调结构体，并用结构体版本（0）、颜色分量计算回调函数的指针以及可选释放函数的 NULL 填充它。
- 3. 计算颜色空间中的颜色分量数量，并将值加 1 以考虑 alpha 值。
- 4. 传递 components 值的指针。回调函数 myCalculateShadingValues 使用此值。
- 5. 指定回调函数的输入值数量为 1。
- 6. 提供一个指定输入有效区间的数组。该数组包含 0 和 1。
- 7. 传递输出值数量，即颜色分量数量加上 alpha。
- 8. 提供一个指定每个输出值有效区间的数组。该数组为每个分量指定区间 0 和 1。由于有四个分量，因此该数组中有八个元素。
- 9. 传递先前声明并填充的回调结构体的指针。

#### 为轴向渐变创建 CGShading 对象

要创建 CGShading 对象，请调用函数 CGShadingCreateAxial，如清单 8-8 所示，传递颜色空间、起点和终点、CGFunction 对象，以及一个指定是否填充渐变起点和终点之外区域的布尔值。

```
Listing 8-8    为轴向渐变创建 CGShading 对象
CGPoint    startPoint,
           endPoint;
CGFunctionRef myFunctionObject;
CGShadingRef myShading;

startPoint = CGPointMake(0,0.5);
endPoint = CGPointMake(1.0,5);
colorspace = CGColorSpaceCreateDeviceRGB();
myFunctionObject = myGetFunction (colorspace);

myShading = CGShadingCreateAxial (colorspace,
                                   startPoint, endPoint,
                                   myFunctionObject,
                                   false, false);
```

#### 裁剪上下文

绘制渐变时，Quartz 会填充当前上下文。绘制渐变与使用颜色和图案不同，颜色和图案用于描边和填充路径对象。因此，如果你希望渐变以特定形状出现，则需要相应地裁剪上下文。清单 8-9 中的代码向当前上下文添加一个半圆，以便将渐变绘制到该裁剪区域，如图 8-11（第 115 页）所示。

仔细观察，你会发现代码应产生半圆，而图中显示的是半椭圆。为什么呢？当你查看“使用 CGShading 对象的轴向渐变完整例程”（第 118 页）中的完整例程时，你会发现上下文也进行了缩放。稍后将详细介绍这一点。虽然你的应用程序可能不需要应用缩放或裁剪，但 Quartz 2D 中存在这些以及许多其他选项，可帮助你实现有趣的效果。





## 清单 8-9 向图形上下文添加半圆裁剪

```
CGContextBeginPath (myContext);
CGContextAddArc (myContext, .5, .5, .3, 0,
    myConvert_to_radians (180), 0);
CGContextClosePath (myContext);
CGContextClip (myContext);
```

#### 使用 CGShading 对象绘制轴向渐变

调用函数 CGContextDrawShading，使用 CGShading 对象中指定的颜色渐变填充当前上下文：

```
CGContextDrawShading (myContext, myShading);
```

#### 释放对象

当不再需要 CGShading 对象时，调用函数 CGShadingRelease。您还需要释放 CGColorSpace 对象和 CGFunction 对象，如清单 8-10 所示。

## 清单 8-10 释放对象

```
CGShadingRelease (myShading);
CGColorSpaceRelease (colorspace);
CGFunctionRelease (myFunctionObject);
```

#### 使用 CGShading 对象的轴向渐变完整例程

清单 8-11 中的代码展示了一个绘制轴向渐变的完整例程，它使用了在清单 8-7（第 116 页）中设置的 CGFunction 对象以及清单 8-6（第 116 页）中显示的回调。每行带编号代码的详细解释将在清单之后给出。

## 清单 8-11 使用 CGShading 对象绘制轴向渐变

```
void myPaintAxialShading (CGContextRef myContext,
    CGRect bounds)                    // 1
{
    CGPoint    startPoint,
                endPoint;
    CGAffineTransform myTransform;
    float width = bounds.size.width;
    float height = bounds.size.height;

    startPoint = CGPointMake(0,0.5);   // 2
    endPoint = CGPointMake(1,0.5);     // 3

    colorspace = CGColorSpaceCreateDeviceRGB();   // 4
    myShadingFunction = myGetFunction(colorspace); // 5

    shading = CGShadingCreateAxial (colorspace,   // 6
                                    startPoint, endPoint,
                                    myShadingFunction,
                                    false, false);
    myTransform = CGAffineTransformMakeScale (width, height); // 7
    CGContextConcatCTM (myContext, myTransform); // 8
    CGContextSaveGState (myContext); // 9

    CGContextClipToRect (myContext, CGRectMake(0.0, 0.1, 1)); // 10
    CGContextSetRGBFillColor (myContext, 1, 1, 1, 1);
    CGContextFillRect (myContext, CGRectMake(0.0, 0.1, 1));

    CGContextBeginPath (myContext); // 11
    CGContextAddArc (myContext, .5, .5, .3, 0,
    myConvert_to_radians (180.0), 0);
    CGContextClosePath (myContext);
    CGContextClip (myContext);

    CGContextDrawShading (myContext, shading); // 12
    CGColorSpaceRelease (colorspace); // 13
    CGShadingRelease (shading);
    CGFunctionRelease (myShadingFunction);

    CGContextRestoreGState (myContext); // 14
}
```

代码的作用如下：

- 1. 将图形上下文和要绘制的矩形作为参数。

- 2. 为起点赋值。该例程基于从 0 变化到 1 的用户空间计算数值。您稍后会将该空间缩放到 Quartz 绘制的窗口大小。您可以将此坐标位置视为 x 位于最左侧，y 位于底部 50% 处。

- 3. 为终点赋值。您可以将此坐标位置视为 x 位于最右侧，y 位于底部 50% 处。如您所见，渐变的轴是一条水平线。

- 4. 创建设备 RGB 颜色空间，因为该例程绘制到显示器上。

- 5. 通过调用清单 8-7（第 116 页）中显示的例程并传递您刚刚创建的颜色空间，来创建 CGFunction 对象。

- 6. 为轴向渐变创建 CGShading 对象。最后两个参数为 false，以指示 Quartz 不应填充起点和终点之外的区域。

- 7. 设置一个缩放到绘制窗口高度和宽度的仿射变换。请注意，高度不一定等于宽度。在此示例中，由于两者不相等，最终结果是椭圆而非圆形。

- 8. 将您刚刚设置的变换与传递给例程的图形上下文进行连接。

- 9. 保存图形状态，以便您稍后可以恢复此状态。

- 10. 设置裁剪区域。此行及接下来两行将上下文裁剪到一个填充白色的矩形。其效果是渐变绘制到带有白色背景的窗口中。

- 11. 创建路径。此行及接下来三行设置一个半圆弧，并将其添加到图形上下文作为裁剪区域。其效果是渐变绘制到半圆区域。然而，圆将由窗口的高度和宽度进行变换（参见步骤 8），最终效果是渐变绘制到半椭圆上。当用户调整宽度时，裁剪区域也会随之调整大小。

- 12. 将渐变绘制到图形上下文，如前所述对渐变进行变换和裁剪。

- 13. 释放对象。此行及接下来两行释放您创建的所有对象。

- 14. 将图形状态恢复到在设置填充背景和裁剪到半圆之前的状态。恢复的状态仍然由窗口的宽度和高度进行变换。

### 使用 CGShading 对象绘制径向渐变

本示例展示了如何使用 CGShading 对象生成图 8-12 所示的输出。

图 8-12 使用 CGShading 对象创建的径向渐变

![](img/27813df55b86de1947bd9777af9951a0_119_0.png)

要绘制径向渐变，请按照以下各节中解释的步骤操作：

- 1. “设置用于计算颜色值的 CGFunction 对象”（第 121 页）。

- 2. “为径向渐变创建 CGShading 对象”（第 121 页）

- 3. “使用 CGShading 对象绘制径向渐变”（第 122 页）

- 4. “释放对象”（第 122 页）

#### 设置用于计算颜色值的 CGFunction 对象

编写用于计算径向渐变和轴向渐变颜色值的函数之间没有区别。事实上，您可以按照轴向渐变中“设置用于计算颜色值的 CGFunction 对象”（第 115 页）概述的说明进行操作。清单 8-12 计算颜色，使颜色分量按正弦方式变化，其周期基于函数中声明的频率值。图 8-12（第 120 页）中看到的结果与图 8-11（第 115 页）中显示的颜色截然不同。尽管颜色输出有所不同，但清单 8-12 中的代码与清单 8-6（第 116 页）相似，因为每个函数都遵循相同的原型。每个函数接受一个输入值并计算 N 个值，每个颜色空间颜色分量一个值，外加一个 alpha 值。

## 清单 8-12 计算颜色分量值

```
static void myCalculateShadingValues (void *info,
    const float *in,
    float *out)
{
    size_t k, components;
    double frequency[4] = { 55, 220, 110, 0 };
    components = (size_t)info;
    for (k = 0; k < components - 1; k++)
    *out++ = (1 + sin(in * frequency[k]))/2;
    *out++ = 1; // alpha
}
```

请记住，编写颜色计算函数后，您需要创建一个 CGFunction 对象，如“设置用于计算颜色值的 CGFunction 对象”（第 115 页）中针对轴向值所述。

#### 为径向渐变创建 CGShading 对象

要创建用于径向渐变的 CGShading 对象，请调用函数 CGShadingCreateRadial，如清单 8-13 所示，传递颜色空间、起点和终点、起始和结束半径、CGFunction 对象，以及用于指定是否填充渐变起点和终点之外区域的布尔值。

## 清单 8-13 为径向渐变创建 CGShading 对象

```
CGPoint startPoint, endPoint;
float startRadius, endRadius;

startPoint = CGPointMake(0.25,0.3);
startRadius = .1;
endPoint = CGPointMake(.7,0.7);
endRadius = .25;
colorspace = CGColorSpaceCreateDeviceRGB();
myShadingFunction = myGetFunction();
CGShadingCreateRadial (colorspace,
    startPoint,
    startRadius,
    endPoint,
    endRadius,
    myShadingFunction,
```



```
false,
false);
```

#### 使用 CGShading 对象绘制径向渐变

调用函数 CGContextDrawShading 使用 CGShading 对象中指定的颜色渐变填充当前上下文。

```
CGContextDrawShading (myContext, shading);
```

请注意，无论渐变是轴向还是径向，都使用同一个函数来绘制渐变。

#### 释放对象

当不再需要 CGShading 对象时，调用函数 CGShadingRelease。你还需要释放 CGColorSpace 对象和 CGFunction 对象，如清单 8-14 所示。

### 清单 8-14 释放对象的代码

```
CGShadingRelease (myShading);
CGColorSpaceRelease (colorspace);
CGFunctionRelease (myFunctionObject);
```

#### 使用 CGShading 对象绘制径向渐变的完整例程

清单 8-15 中的代码展示了一个完整例程，用于绘制径向渐变，该例程使用在清单 8-7（第 116 页）中设置的 CGFunction 对象和清单 8-12（第 121 页）中显示的回调。每行带编号代码的详细说明出现在清单之后。

### 清单 8-15 使用 CGShading 对象绘制径向渐变的例程

```
void myPaintRadialShading (CGContextRef myContext,
                             CGRect bounds);
// 1
{
CGPoint startPoint,
        endPoint;
float   startRadius,
        endRadius;
CGAffineTransform myTransform;
float width = bounds.size.width;
float height = bounds.size.height;
startPoint = CGPointMake(0.25,0.3); // 2
startRadius = 1; // 3
endPoint = CGPointMake(7.0,7); // 4
endRadius = .25; // 5
colorspace = CGColorSpaceCreateDeviceRGB(); // 6
myShadingFunction = myGetFunction (colorspace); // 7
shading = CGShadingCreateRadial (colorspace, // 8
                                 startPoint, startRadius,
                                 endPoint, endRadius,
                                 myShadingFunction,
                                 false, false);

myTransform = CGAffineTransformMakeScale (width, height); // 9
CGContextConcatCTM (myContext, myTransform); // 10
CGContextSaveGState (myContext); // 11

CGContextClipToRect (myContext, CGRectMake(0.0, 1.0, 1.0)); // 12
CGContextSetRGBFillColor (myContext, 1.0, 1.0, 1.0);
CGContextFillRect (myContext, CGRectMake(0.0, 1.0, 1.0));

CGContextDrawShading (myContext, shading); // 13
CGColorSpaceRelease (colorspace); // 14
CGShadingRelease (shading);
CGFunctionRelease (myShadingFunction);

CGContextRestoreGState (myContext); // 15
}
```

代码的作用如下：

- 1. 将图形上下文和要绘制的矩形作为参数。

- 2. 为起始圆的中心赋值。该例程基于从 0 变化到 1 的用户空间计算数值。你稍后会为 Quartz 绘制的窗口缩放该空间。你可以将此坐标位置理解为距离左侧 25% 处的 x 坐标和距离底部 30% 处的 y 坐标。

- 3. 为起始圆的半径赋值。你可以将其视为用户空间宽度的 10%。

- 4. 为结束圆的中心赋值。你可以将此坐标位置理解为距离左侧 70% 处的 x 坐标和距离底部 70% 处的 y 坐标。

- 5. 为结束圆的半径赋值。你可以将其视为用户空间宽度的 25%。结束圆将大于起始圆。圆锥形状将从左到右定向，并向上倾斜。

- 6. 为设备 RGB 创建颜色空间，因为该例程绘制到显示器上。

- 7. 通过调用清单 8-7（第 116 页）中显示的例程并传递刚创建的颜色空间来创建 CGFunction 对象。但是，请记住，你将使用清单 8-12（第 121 页）中显示的颜色计算函数。

- 8. 为径向渐变创建 CGShading 对象。最后两个参数为 false，以指示 Quartz 不应填充渐变起点和终点以外的区域。

- 9. 设置一个缩放到绘图窗口高度和宽度的仿射变换。请注意，高度不一定等于宽度。事实上，每当用户调整窗口大小时，变换都会改变。

- 10. 将刚设置的变换与传递给例程的图形上下文进行连接。

- 11. 保存图形状态，以便稍后可以恢复此状态。

- 12. 设置裁剪区域。此行和接下来的两行将上下文裁剪到填充白色的矩形。效果是渐变绘制到带有白色背景的窗口上。

- 13. 将渐变绘制到图形上下文，并按先前描述的方式转换渐变。

- 14. 释放对象。此行和接下来的两行释放你创建的所有对象。

- 15. 将图形状态恢复到设置填充背景之前存在的状态。恢复的状态仍然由窗口的宽度和高度进行转换。

## 另请参阅

- CGGradient 参考文档描述创建 CGGradient 对象的函数。
- CGShading 参考文档描述创建 CGShading 对象的函数。
- CGFunction 参考文档描述为 CGShading 对象计算渐变颜色所需的函数。
- CGContext 参考文档描述使用 CGGradient 和 CGShading 对象绘制到上下文的函数。

# 透明度图层

透明度图层由两个或多个对象组合而成，生成合成图形。生成的合成图形被视为单个对象。当你想要对一组对象应用效果（例如图 9-1 中应用于三个圆的阴影）时，透明度图层非常有用。

图 9-1 透明度图层中的合成三个圆

![](img/27813df55b86de1947bd9777af9951a0_124_0.png)

如果在未先将图 9-1 中的三个圆渲染到透明度图层的情况下直接应用阴影，则会得到图 9-2 所示的结果。

图 9-2 作为独立实体绘制的三个圆

![](img/27813df55b86de1947bd9777af9951a0_125_0.png)

## 透明度图层的工作原理

Quartz 透明度图层与许多流行图形应用程序中提供的图层类似。图层是独立实体。Quartz 为每个上下文维护一个透明度图层栈，透明度图层可以嵌套。但是，由于图层始终是栈的一部分，因此你无法独立操作它们。

你通过调用函数 CGContextBeginTransparencyLayer 来标记透明度图层的开始，该函数将图形上下文和 CFDictionary 对象作为参数。字典允许你提供选项以指定关于图层的其他信息，但由于字典尚未被 Quartz 2D API 使用，因此你传递 NULL。此调用后，图形状态参数保持不变，除了 alpha（设置为 1）、阴影（已关闭）、混合模式（设置为正常）以及影响最终合成的其他参数。

开始透明度图层后，你执行想要在该图层中显示的任何绘制操作。指定上下文中的绘制操作会作为合成图形绘制到完全透明的背景中。此背景被视为与上下文分离的目标缓冲区。

绘制完成后，你调用函数 CGContextEndTransparencyLayer。Quartz 使用上下文的全局 alpha 值和阴影状态，并尊重上下文的裁剪区域，将结果合成到上下文中。

## 绘制到透明度图层

绘制到透明度图层需要三个步骤：

- 1. 调用函数 CGContextBeginTransparencyLayer。
- 2. 绘制你想要在透明度图层中合成的项目。
- 3. 调用函数 CGContextEndTransparencyLayer。

图 9-3 中的三个矩形绘制到透明度图层中。Quartz 渲染阴影，仿佛矩形是一个单元。

图 9-3 绘制到透明度图层的三个矩形

![](img/27813df55b86de1947bd9777af9951a0_126_0.png)

清单 9-1 中的函数展示了如何使用透明度图层生成图 9-3 中的矩形。每行带编号代码的详细说明出现在清单之后。

### 清单 9-1 绘制到透明度图层

```
void MyDrawTransparencyLayer (CGContext myContext,
 float wd,
 float ht)
{
 CGSize myShadowOffset = CGSizeMake (10, -20);
 CGContextSetShadow (myContext, myShadowOffset, 10);
 CGContextBeginTransparencyLayer (myContext, NULL);
 // Your drawing code here
 CGContextSetRGBFillColor (myContext, 0, 1, 0, 1);
 CGContextFillRect (myContext, CGRectMake (wd/3+50,ht/2 ,wd/4,ht/4));
 CGContextSetRGBFillColor (myContext, 0, 1, 1);
 CGContextFillRect (myContext, CGRectMake (wd/3-50,ht/2-100,wd/4,ht/4));
 CGContextSetRGBFillColor (myContext, 1, 0, 0, 1);
 CGContextFillRect (myContext, CGRectMake (wd/3,ht/2-50,wd/4,ht/4));
 CGContextEndTransparencyLayer (myContext);
}
```

代码的作用如下：

- 1. 接受三个参数——图形上下文以及构建矩形时使用的宽度和高度。

- 2. 设置包含阴影 x 和 y 偏移值的 CGSize 数据结构。该阴影在水平方向上偏移 10 个单位，在垂直方向上偏移 –20 个单位。

- 3. 设置阴影，将模糊值指定为 10。（值为 0 指定没有模糊的硬边阴影。）

- 4. 标记透明度图层的开始。从这一点开始，绘制操作发生在该图层上。





# 第 9 章

# 透明度图层

- 5. 接下来的六行代码设置填充颜色并填充图 9-3（第 127 页）中显示的三个矩形。请使用您自己的绘图代码替换这些行。
- 6. 表示透明图层的结束，并指示 Quartz 将结果合成到上下文中。

# Quartz 2D 中的数据管理

管理数据是每个图形应用程序都需要执行的任务。对于 Quartz，数据管理是指向 Quartz 2D 例程提供数据或从中接收数据。某些 Quartz 2D 例程将数据移入 Quartz，例如从文件或应用程序的其他部分获取图像或 PDF 数据的例程。其他例程接受 Quartz 数据，例如将图像或 PDF 数据写入文件或将数据提供给应用程序其他部分的例程。

Quartz 提供了多种用于管理数据的函数。阅读本章后，您应该能够确定哪些函数最适合您的应用程序。

> 注：读取和写入图像数据的首选方法是使用 Image I/O 框架，该框架可在 iOS 4 和 Mac OS X 10.4 及更高版本中使用。有关 CGImageSourceRef 和 CGImageDestinationRef 不透明数据类型的更多信息，请参阅 Image I/O Programming Guide。图像源和目标不仅提供对图像数据的访问，还为访问图像元数据提供更好的支持。

Quartz 识别三大类数据源和目标：

- URL。可将其位置指定为 URL 的数据可以充当数据的提供方或接收方。您使用 Core Foundation 数据类型 CFURLRef 将 URL 传递给 Quartz 函数。
- CFData。Core Foundation 数据类型 CFDataRef 和 CFMutableDataRef 是数据对象，可让简单的分配缓冲区采用 Core Foundation 对象的行为。CFData 与其 Cocoa Foundation 对应类（NSData 类）“免过桥”；如果您将 Quartz 2D 与 Cocoa 框架一起使用，可以将 NSData 对象传递给任何接受 CFData 对象的 Quartz 函数。
- 原始数据。您可以提供指向任意类型数据的指针，以及一组负责处理该数据原始内存管理的回调。

数据本身（无论是由 URL、CFData 对象还是数据缓冲区表示）可以是图像数据或 PDF 数据。图像数据可以使用任何类型的文件格式。Quartz 理解大多数常见的图像文件格式。某些 Quartz 数据管理函数专门用于图像数据，少数仅适用于 PDF 数据，而其他函数则更通用，可用于 PDF 或图像数据。

URL、CFData 和原始数据源及目标指 Mac OS X 或 iOS 图形技术范围之外的数据，如图 10-1 所示。Mac OS X 或 iOS 中的其他图形技术通常提供自己的例程来与 Quartz 通信。例如，Mac OS X 应用程序可以将 Quartz 图像发送到 Core Image，并使用它来应用复杂的效果来修改图像。

### 图 10-1 在 Mac OS X 中将数据移入和移出 Quartz 2D

![](img/27813df55b86de1947bd9777af9951a0_129_0.png)

## 将数据移入 Quartz 2D

从数据源获取数据的函数列于表 10-1（第 131 页）。除 CGPDFDocumentCreateWithURL 外，所有这些函数都返回图像源（CGImageSourceRef）或数据提供程序（CGDataProviderRef）。图像源和数据提供程序抽象了数据访问任务，并消除了应用程序通过原始内存缓冲区管理数据的需要。

图像源是将图像数据移入 Quartz 的首选方法。图像源表示多种图像数据。图像源可以包含多个图像、缩略图图像以及每个图像和图像文件的属性。获得 CGImageSourceRef 后，您可以完成以下任务：

- 使用函数 CGImageSourceCreateImageAtIndex、CGImageSourceCreateThumbnailAtIndex 或 CGImageSourceCreateIncremental 创建图像（CGImageRef）。CGImageRef 数据类型表示单个 Quartz 图像。
- 使用函数 CGImageSourceUpdateData 或 CGImageSourceUpdateDataProvider 向图像源添加内容。
- 使用函数 CGImageSourceGetCount、CGImageSourceCopyProperties 和 CGImageSourceCopyTypeIdentifiers 从图像源获取信息。

函数 CGPDFDocumentCreateWithURL 是一个便捷函数，用于从指定 URL 位置的文件创建 PDF 文档。

数据提供程序是一种功能较有限的旧机制。它们可用于获取图像或 PDF 数据。

您可以将数据提供程序提供给：

- 图像创建函数，例如 CGImageCreate、CGImageCreateWithPNGDataProvider 或 CGImageCreateWithJPEGDataProvider。
- PDF 文档创建函数 CGPDFDocumentCreateWithProvider。
- 函数 `CGImageSourceUpdateDataProvider`，用于用新数据更新现有图像源。

有关图像的更多信息，请参阅“位图图像和图像掩码”（第 135 页）。

### 表 10-1 将数据移入 Quartz 2D 的函数

| 函数 | 用途 |
|---|---|
| CGImageSourceCreateWithDataProvider | 从数据提供程序创建图像源。 |
| CGImageSourceCreateWithData | 从 CFData 对象创建图像源。 |
| CGImageSourceCreateWithURL | 从指定图像数据位置的 URL 创建图像源。 |
| CGPDFDocumentCreateWithURL | 从驻留在指定 URL 的数据创建 PDF 文档。 |
| CGDataProviderCreateSequential | 以流形式读取图像或 PDF 数据。您提供回调来处理数据。 |
| CGDataProviderCreateDirectAccess | 以块形式读取图像或 PDF 数据。您提供回调来处理数据。 |
| CGDataProviderCreateWithData | 读取应用程序提供的图像或 PDF 数据缓冲区。您提供回调来释放为数据分配的内存。 |
| CGDataProviderCreateWithURL | 只要您可以提供指定图像或 PDF 数据访问目标的 URL。 |
| CGDataProviderCreateWithCFData | 从 CFData 对象读取图像或 PDF 数据。 |

## 将数据移出 Quartz 2D

表 10-2（第 132 页）中列出的函数将数据移出 Quartz 2D。除 `CGPDFContextCreateWithURL` 外，所有这些函数都返回图像目标（`CGImageDestinationRef`）或数据消费者（`CGDataConsumerRef`）。图像目标和数据消费者抽象了数据写入任务，让 Quartz 为您处理详细信息。

图像目标是将图像数据移出 Quartz 的首选方法。与图像源类似，图像目标可以表示多种图像数据，从单个图像到包含多个图像、缩略图图像以及每个图像或图像文件属性的目标。获得 `CGImageDestinationRef` 后，您可以完成以下任务：

- 使用函数 `CGImageDestinationAddImage` 或 `CGImageDestinationAddImageFromSource` 将图像（`CGImageRef`）添加到目标。`CGImageRef` 数据类型表示单个 Quartz 图像。
- 使用函数 CGImageDestinationSetProperties 设置属性。
- 使用函数 CGImageDestinationCopyTypeIdentifiers 或 CGImageDestinationGetTypeID 从图像目标获取信息。

函数 CGPDFContextCreateWithURL 是一个便捷函数，用于将 PDF 数据写入 URL 指定的位置。

数据消费者是一种功能较有限的旧机制。它们用于写入图像或 PDF 数据。您可以将数据消费者提供给：

- PDF 上下文创建函数 CGPDFContextCreate。该函数返回一个图形上下文，它将您的绘图记录为一系列传递给数据消费者对象的 PDF 绘图命令。
- 函数 CGImageDestinationCreateWithDataConsumer，用于从数据消费者创建图像目标。

有关图像的更多信息，请参阅“位图图像和图像掩码”（第 135 页）。

### 表 10-2 将数据移出 Quartz 2D 的函数

| 函数 | 用途 |
|---|---|
| CGImageDestinationCreateWithDataConsumer | 将图像数据写入数据消费者。 |
| CGImageDestinationCreateWithData | 将图像数据写入 CFData 对象。 |
| CGImageDestinationCreateWithURL | 只要您可以提供指定图像数据写入位置的 URL。 |
| CGPDFContextCreateWithURL | 只要您可以提供指定 PDF 数据写入位置的 URL。 |
| CGDataConsumerCreateWithURL | 只要您可以提供指定图像或 PDF 数据写入位置的 URL。 |
| CGDataConsumerCreateWithCFData | 将图像或 PDF 数据写入 CFData 对象。 |
| CGDataConsumerCreate | 使用您提供的回调写入图像或 PDF 数据。 |

## 在 Mac OS X 中在 Quartz 2D 和 Core Image 之间移动数据

Core Image 框架是 Mac OS X 中提供的一种 Objective-C API，支持图像处理。Core Image 让您可以访问用于视频和静态图像的内置图像滤镜，并为自定义滤镜和近实时处理提供支持。您可以将 Core Image 滤镜应用于 Quartz 2D 图像。例如，您可以使用 Core Image 来校正颜色、扭曲图像几何形状、模糊或锐化图像，并创建一个





# 第 10 章
# Quartz 2D 中的数据管理

transition between images. Core Image 也允许你将迭代过程应用于图像——即将滤镜操作的输出反馈到输入。要更全面地了解 Core Image 的功能，请参阅《Core Image 编程指南》。

Core Image 方法作用于打包为 Core Image 图像（即 CIImage 对象）的图像。Core Image 不直接作用于 Quartz 图像（CGImageRef 数据类型）。在将 Core Image 滤镜应用于图像之前，必须先将 Quartz 图像转换为 Core Image 图像。

Quartz 2D API 不提供将 Quartz 图像打包为 Core Image 图像的任何函数，但 Core Image 提供。以下 Core Image 方法可从 Quartz 图像或 Quartz 图层（CGLayerRef）创建 Core Image 图像。你可以使用它们将 Quartz 2D 数据移动到 Core Image。

- imageWithCGImage:
- imageWithCGImage:options:
- imageWithCGLayer:
- imageWithCGLayer:options:

以下 Core Image 方法从 Core Image 图像返回 Quartz 图像。你可以使用它们将处理后的图像移回 Quartz 2D：

- createCGImage:fromRect:
- createCGLayerWithSize:info:

有关 Core Image 方法的完整说明，请参阅《Core Image 参考集》。

# 位图图像和图像掩模

位图图像和图像掩模就像 Quartz 中的任何绘图原语一样。Quartz 中的图像和图像掩模均由 `CGImageRef` 数据类型表示。如本章后面所述，有多种函数可用于创建图像。其中一些需要数据提供程序或图像来源来提供位图数据。其他函数通过复制图像或对图像应用操作，从现有图像创建图像。无论你在 Quartz 中如何创建位图图像，都可以将其绘制到任何类型的图形上下文中。请记住，位图图像是特定分辨率下的位数组。如果将位图图像绘制到分辨率独立的图形上下文（例如 PDF 图形上下文）中，则位图受限于创建它时的分辨率。

创建 Quartz 图像掩模的一种方法是调用函数 `CGImageMaskCreate`。你将在“创建图像掩模”（第 142 页）中了解如何创建一个。应用图像掩模不是遮罩绘图的唯一方法。“用颜色遮罩图像”（第 146 页）、“用图像掩模遮罩图像”（第 143 页）和“通过裁剪上下文遮罩图像”（第 149 页）讨论了 Quartz 中可用的所有遮罩方法。

## 关于位图图像和图像掩模

一个 **位图图像**（或采样图像）是像素（或样本）数组。每个像素表示图像中的单个点。JPEG、TIFF 和 PNG 图形文件是位图图像的示例。应用程序图标是位图图像。位图图像仅限于矩形形状。但通过使用 alpha 分量，它们可以呈现各种形状，并可以旋转和裁剪，如图 11-1 所示。

图 11-1 位图图像

![](img/27813df55b86de1947bd9777af9951a0_134_0.png)

位图中的每个样本包含指定颜色空间中的一个或多个颜色分量，加上一个用于指定 alpha 值以指示透明度的其他分量。每个分量可以从 1 位到多达 32 位。在 Mac OS X 中，Quartz 还支持浮点分量。Mac OS X 和 iOS 中支持的格式在“位图图形上下文支持的像素格式”（第 39 页）中描述。ColorSync 为位图图像提供颜色空间支持。

Quartz 还支持图像掩模。图像掩模是指定要绘制的区域但不指定颜色的位图。实际上，图像掩模充当模板，用于指定在页面上放置颜色的位置。Quartz 使用当前填充颜色绘制图像掩模。图像掩模的深度可以是 1 到 8 位。

## 位图图像信息

Quartz 支持多种图像格式，并内置了对几种流行格式的知识。在 iOS 中，格式包括 JPEG、GIF、PNG、TIFF、ICG、ICO、XBM 和 CUR。其他位图图像格式或专有格式要求你向 Quartz 指定图像格式的详细信息，以确保正确解释图像。你提供给函数 CGImageCreate 的图像数据必须按每个像素（而非每个扫描行）交错。Quartz 不支持平面数据。

本节描述与位图图像关联的信息。创建和使用 Quartz 图像（使用 CGImageRef 数据类型）时，你会发现某些 Quartz 图像创建函数要求你指定所有这些信息，而其他函数只需要其中一部分信息。你提供的内容取决于位图数据使用的编码，以及位图是表示图像还是图像掩模。

Quartz 在创建位图图像（CGImageRef）时使用以下信息：

- 位图数据来源，可以是 Quartz 数据提供程序或 Quartz 图像来源。“Quartz 2D 中的数据管理”（第 129 页）同时描述了两者，并讨论了提供位图数据来源的函数。
- 可选的解码数组（“解码数组”（第 137 页））。
- 插值设置，是一个布尔值，指定 Quartz 在调整图像大小时是否应用插值算法。
- 渲染意图，指定如何将位于图形上下文目标颜色空间内的颜色进行映射。图像掩模不需要此信息。有关更多信息，请参阅“设置渲染意图”（第 73 页）。
- 图像尺寸。
- 像素格式，包括每个分量的位数、每个像素的位数和每行的字节数（“像素格式”（第 137 页））。
- 对于图像，颜色空间和位图布局（“颜色空间和位图布局”（第 137 页））信息，用于描述 alpha 的位置以及位图是否使用浮点值。图像掩模不需要此信息。

### 解码数组

解码数组将图像颜色值映射到其他颜色值，这对于去饱和图像或反转颜色等任务很有用。该数组为每个颜色分量包含一对数字。当 Quartz 渲染图像时，它会应用线性变换，将原始分量值映射到适合目标颜色空间的指定范围内的相对数字。例如，RGB 颜色空间中图像的解码数组包含六个条目，每个红、绿、蓝颜色分量一对。

### 像素格式

像素格式包含以下信息：

- 每个分量的位数，即像素中每个单独颜色分量的位数。对于图像掩模，此值是源像素中有效掩码位的数量。例如，如果源图像是 8 位掩模，请指定每个分量 8 位。

- 每个像素的位数，即源像素中的总位数。此值必须至少等于每个分量的位数乘以每个像素的分量数。

- 每行的字节数。图像中每行水平行的字节数。

### 颜色空间和位图布局

为确保 Quartz 正确解释每个像素的位，你必须指定：

- 位图是否包含 alpha 通道。Quartz 支持 RGB、CMYK 和灰度颜色空间。它还支持 alpha（透明度），尽管并非所有位图图像格式都提供 alpha 信息。当可用时，alpha 分量可以位于像素的最高有效位或最低有效位。

- 对于具有 alpha 分量的位图，颜色分量是否已乘以 alpha 值。预乘 alpha 描述的是其分量已乘以 alpha 值的源颜色。预乘可通过消除每个颜色分量的额外乘法操作来加快图像渲染速度。例如，在 RGB 颜色空间中，使用预乘 alpha 渲染图像可消除图像中每个像素的三个乘法操作（红乘以 alpha、绿乘以 alpha 和蓝乘以 alpha）。

- 样本的数据格式——整数或浮点值。

使用函数 CGImageCreate 创建图像时，你需要提供一个类型为 CGImageBitmapInfo 的 bitmapInfo 参数，以指定位图布局信息。以下常量指定 alpha 分量的位置以及颜色分量是否预乘：

- kCGImageAlphaLast—alpha 分量存储在每个像素的最低有效位中，例如 RGBA。

- kCGImageAlphaFirst—alpha 分量存储在每个像素的最高有效位中，例如 ARGB。





- kCGImageAlphaPremultipliedLast—alpha 分量存储在每个像素的最低有效位中，颜色分量已乘以此 alpha 值。

- kCGImageAlphaPremultipliedFirst—alpha 分量存储在每个像素的最高有效位中，颜色分量已乘以此 alpha 值。

- kCGImageAlphaNoneSkipLast—没有 alpha 分量。如果像素的总大小大于颜色空间中颜色分量数量所需的空间，则忽略最低有效位。

- kCGImageAlphaNoneSkipFirst—没有 alpha 分量。如果像素的总大小大于颜色空间中颜色分量数量所需的空间，则忽略最高有效位。

- kCGImageAlphaNone—等效于 kCGImageAlphaNoneSkipLast。

您使用常量 kCGBitmapFloatComponents 来指示使用浮点值的位图格式。对于浮点格式，您将此常量与前面列表中的适当常量进行逻辑 OR 运算。例如，对于使用预乘 alpha 的 128 位每像素浮点格式，且 alpha 位于每个像素的最低有效位中，您向 Quartz 提供以下信息：

```
kCGImageAlphaPremultipliedLast | kCGBitmapFloatComponents
```

图 11-2 直观地描绘了在使用 16 位或 32 位整数格式的 CMYK 和 RGB 颜色空间中像素的表示方式。32 位整数像素格式每个分量使用 8 位。16 位整数格式每个分量使用 5 位。Quartz 2D 还支持每个分量使用 32 位的 128 位浮点像素格式。图中未显示 128 位格式。

图 11-2 Quartz 2D 中 CMYK 和 RGB 颜色空间的 32 位和 16 位像素格式

每像素 32 位 CMYK，kCGImageAlphaNone

每像素 32 位 RGB，kCGImageAlphaLast

每像素 32 位 ARGB，kCGImageAlphaFirst

每像素 32 位 RGB，kCGImageAlphaNoneSkipLast

每像素 32 位 RGB，kCGImageAlphaNoneSkipFirst

每像素 16 位 RGB，kCGImageAlphaNoneSkipFirst

## 创建图像

表 11-1（第 140 页）列出了 Quartz 提供的用于创建 CGImage 对象的函数。图像创建函数的选择取决于图像数据的来源。最灵活的函数是 CGImageCreate。它可从任何类型的位图数据创建图像。但是，它是使用起来最复杂的函数，因为您必须指定所有位图信息。要使用此函数，您需要熟悉“位图图像信息”（第 136 页）中讨论的主题。

如果要从使用 PNG 或 JPEG 等标准图像格式的图像文件创建 CGImage 对象，最简单的解决方案是调用函数 CGImageSourceCreateWithURL 创建图像源，然后调用函数 CGImageSourceCreateImageAtIndex 从图像源中特定索引处的图像数据创建图像。如果原始图像文件仅包含一张图像，则提供 0 作为索引。如果图像文件格式支持包含多张图像的文件，则需要向相应图像提供索引，请记住索引值从 0 开始。

如果您已将内容绘制到位图图形上下文，并希望将该绘制捕获到 CGImage 对象，请调用函数 CGBitmapContextCreateImage。

几个函数是实用函数，用于对现有图像进行操作，无论是制作副本、创建缩略图，还是从较大图像的一部分创建图像。无论您如何创建 CGImage 对象，都使用函数 CGContextDrawImage 将图像绘制到图形上下文。请记住，CGImage 对象是不可变的。当您不再需要 CGImage 对象时，请通过调用函数 CGImageRelease 将其释放。

| 函数 | 描述 |
| :--- | :--- |
| CGImageCreate | 用于创建图像的灵活函数。您必须指定“位图图像信息”（第 136 页）中讨论的所有位图信息。 |
| CGImageSourceCreateImageAtIndex | 从图像源创建图像。图像源可以包含多个图像。有关创建图像源的信息，请参见“Quartz 2D 中的数据管理”（第 129 页）。 |
| CGImageSourceCreateThumbnailAtIndex | 创建与图像源关联的图像的缩略图。有关创建图像源的信息，请参见“Quartz 2D 中的数据管理”（第 129 页）。 |
| CGBitmapContextCreateImage | 通过从位图图形上下文复制位来创建图像。 |
| CGImageCreateWithImageInRect | 从图像的子矩形中包含的数据创建图像。 |
| CGImageCreateCopy | 一个实用函数，用于创建图像的副本。 |
| CGImageCreateCopyWithColorSpace | 一个实用函数，用于创建图像的副本并替换其颜色空间。 |

以下各节讨论如何创建：

- 从现有图像创建子图像
- 从位图图形上下文创建图像

您可以参考以下来源获取更多信息：

- “Quartz 2D 中的数据管理”（第 129 页）讨论如何读取和写入图像数据。
- CGImage 参考、CGImageSource 参考和 CGBitmapContext 参考，以获取表 11-1 中列出的函数及其参数的更多信息。

### 从较大图像的一部分创建图像

函数 CGImageCreateWithImageInRect 允许您从现有 Quartz 图像创建子图像。图 11-3 说明了通过提供指定字母“A”位置的矩形，从较大图像中提取包含字母“A”的图像。

图 11-3 从较大图像创建的子图像

![](img/27813df55b86de1947bd9777af9951a0_140_0.png)

函数 CGImageCreateWithImageInRect 返回的图像保留对原始图像的引用，这意味着您可以在调用此函数后释放原始图像。

图 11-4（第 141 页）显示了提取图像一部分以创建另一图像的另一个示例。在此示例中，公鸡的头部从较大图像中提取，然后绘制到比子图像更大的矩形中，从而有效地放大了图像。

清单 11-1（第 141 页）显示创建然后绘制子图像的代码。函数 CGContextDrawImage 绘制公鸡头部的矩形尺寸是提取的子图像尺寸的两倍。该清单是一个代码片段。您需要声明适当的变量，创建公鸡图像，并释放公鸡图像和公鸡头部子图像。由于代码是片段，它未显示如何创建图像绘制到的图形上下文。您可以使用任何喜欢的图形上下文。有关如何创建图形上下文的示例，请参见“图形上下文”（第 29 页）。

图 11-4 一张图像、从中取出的子图像以及放大后绘制的图像

![](img/27813df55b86de1947bd9777af9951a0_140_1.png)

清单 11-1 创建子图像并将其放大绘制的代码

```
myImageArea = CGRectMake (rooster_head_x_origin,
                                rooster_head_y_origin,
                                myWidth, myHeight);
mySubimage = CGImageCreateWithImageInRect (myRoosterImage, myImageArea);
myRect = CGRectMake(0.0, 0.0, myWidth*2, myHeight*2);
CGContextDrawImage(context, myRect, mySubimage);
```

### 从位图图形上下文创建图像

要从现有位图图形上下文创建图像，请按如下方式调用函数 CGBitmapContextCreateImage：

```
CGImageRef myImage;
myImage = CGBitmapContextCreateImage (myBitmapContext);
```

函数返回的 CGImage 对象是通过复制操作创建的。因此，您对位图图形上下文所做的任何后续更改都不会影响返回的 CGImage 对象的内容。在某些情况下，复制操作实际上遵循写时复制语义，因此仅在修改位图图形上下文中的基础数据时才会发生位的实际物理复制。您可能希望在向位图图形上下文执行其他绘制之前使用并释放生成的图像，以便避免数据的实际物理复制。

有关如何创建位图图形上下文的示例，请参见“创建位图图形上下文”（第 35 页）。

### 创建图像掩码

Quartz 位图图像掩码的使用方式与艺术家使用丝网印刷相同。位图图像掩码决定颜色的传输方式，而不是使用哪些颜色。图像掩码中的每个采样值指定在特定位置当前填充颜色被掩码的程度。采样值指定掩码的不透明度。较大的值表示更高的不透明度，并指定 Quartz 绘制较少颜色的位置。您可以将采样值视为反向 alpha 值。值为 1 表示透明，0 表示不透明。

图像掩码每个分量为 1、2、4 或 8 位。对于 1 位掩码，采样值为 1 指定阻挡当前填充颜色的掩码部分。采样值为 0 指定在绘制掩码时显示图形状态当前填充颜色的掩码部分。您可以将 1 位掩码视为黑白；采样要么完全阻挡颜料，要么完全允许颜料。

每个分量为 2、4 或 8 位的图像掩码表示灰度值。每个分量使用以下公式映射到 0 到 1 的范围：

![](img/27813df55b86de1947bd9777af9951a0_141_0.png)

例如，4 位掩码的值以 1/15 为增量从 0 范围到 1。值为 0 或 1 的分量表示两个极端——完全阻挡颜料和完全允许颜料。0 和 1 之间的值允许使用公式 1 – MaskSampleValue 进行部分绘制。例如，如果 8 位掩码的采样值缩放为 0.7，则颜色的绘制方式就像它具有 (1 – 0.7) 的 alpha 值，即 0.3。

函数 CGImageMaskCreate 从您提供的位图图像信息创建 Quartz 图像掩码，该信息在“位图图像信息”（第 136 页）中讨论。您提供用于创建图像掩码的信息与创建图像时提供的信息相同，只是您不提供颜色空间信息、位图信息常量或呈现意图，如清单 11-2 中的函数原型所示。





## 清单 11-2 函数 CGImageMaskCreate 的原型

```
CGImageRef CGImageMaskCreate (
    size_t width,
    size_t height,
    size_t bitsPerComponent,
    size_t bitsPerPixel,
    size_t bytesPerRow,
    CGDataProviderRef provider,
    const float decode[],
    int shouldInterpolate
);
```

## 遮罩图像

遮罩技术可以通过控制图像的哪些部分被绘制来产生许多有趣的效果。你可以：

- 将图像遮罩应用于图像。你也可以使用图像作为遮罩，以达到与应用图像遮罩相反的效果。
- 使用颜色遮罩图像的部分，这包括称为色键遮罩的技术。
- 将图形上下文裁剪到图像或图像遮罩，这在 Quartz 将内容绘制到裁剪后的上下文时，实际上会遮罩图像（或任何类型的绘图）。

### 使用图像遮罩遮罩图像

函数 CGImageCreateWithMask 返回通过将图像遮罩应用于图像而创建的图像。此函数接受两个参数：

- 你想要应用遮罩的图像。该图像不能是图像遮罩，也不能与遮罩颜色（参见“使用颜色遮罩图像”（第 146 页））相关联。
- 通过调用函数 CGImageMaskCreate 创建的图像遮罩。可以提供图像而不是图像遮罩，但这会产生截然不同的结果。参见“使用图像遮罩图像”（第 145 页）。

图像遮罩的源样本充当反向 alpha 值。图像遮罩样本值 (S)：

- 等于 1 会阻止绘制相应的图像样本。
- 等于 0 允许以完全覆盖绘制相应的图像样本。
- 大于 0 且小于 1 允许使用等于 (1 - S) 的 alpha 值绘制相应的图像样本。

图 11-5 显示了使用 Quartz 图像创建函数之一创建的图像，图 11-6 显示了使用函数 CGImageMaskCreate 创建的图像遮罩。图 11-7（第 145 页）显示了调用函数 CGImageCreateWithMask 将图像遮罩应用于图像后得到的图像。

### 图 11-5 原始图像

![](img/27813df55b86de1947bd9777af9951a0_143_0.png)

### 图 11-6 图像遮罩

![](img/27813df55b86de1947bd9777af9951a0_143_1.png)

请注意，原始图像中与遮罩黑色区域对应的区域会在结果图像中显示出来（图 11-7）。与遮罩白色区域对应的区域不会被绘制。与遮罩中灰色区域对应的区域将使用等于 1 减去图像遮罩样本值的中间 alpha 值进行绘制。

### 图 11-7 将图像遮罩应用于原始图像后得到的图像

![](img/27813df55b86de1947bd9777af9951a0_144_0.png)

### 使用图像遮罩图像

你可以使用函数 CGImageCreateWithMask 用另一张图像而不是图像遮罩来遮罩图像。这样做是为了达到与使用图像遮罩遮罩图像时相反的效果。你不是传递使用函数 CGImageMaskCreate 创建的图像遮罩，而是提供使用 Quartz 图像创建函数之一创建的图像。

用作遮罩的图像（但不是 Quartz 图像遮罩）的源样本作为 alpha 值运行。图像样本值 (S)：

- 等于 1 允许以完全覆盖绘制相应的图像样本。
- 等于 0 阻止绘制相应的图像样本。
- 大于 0 且小于 1 允许使用等于 S 的 alpha 值绘制相应的图像样本。

图 11-8（第 146 页）显示了调用函数 CGImageCreateWithMask 将图 11-6（第 144 页）中显示的图像应用到图 11-5（第 144 页）中显示的图像后得到的图像。在此情况下，假设图 11-6 中显示的图像是使用 Quartz 图像创建函数之一（例如 CGImageCreate）创建的。将图 11-8 与图 11-7（第 145 页）进行比较，以了解相同的样本值在用作图像样本而不是图像遮罩样本时如何产生相反的效果。

原始图像中与图像黑色区域对应的区域在结果图像中不会被绘制（图 11-8）。与白色区域对应的区域会被绘制。与遮罩中灰色区域对应的区域将使用等于遮罩图像样本值的中间 alpha 值进行绘制。

![](img/27813df55b86de1947bd9777af9951a0_145_0.png)

### 使用颜色遮罩图像

函数 CGImageCreateWithMaskingColors 通过遮罩传递给该函数的图像中的一种颜色或一系列颜色来创建图像。使用此函数，你可以执行类似于图 11-9（第 146 页）中所示的色键遮罩，也可以遮罩一系列颜色，类似于图 11-1（第 148 页）、图 11-12（第 148 页）和图 11-13（第 149 页）中所示的内容。

函数 CGImageCreateWithMaskingColors 接受两个参数：

- 不是图像遮罩，也不是将图像遮罩或遮罩颜色应用于另一张图像的结果的图像。
- 指定函数要在图像中遮罩的颜色或颜色范围的颜色分量数组。

![](img/27813df55b86de1947bd9777af9951a0_145_1.png)

颜色分量数组中的元素数量必须等于图像颜色空间中颜色分量数量的两倍。对于颜色空间中的每个颜色分量，提供一个最小值和一个最大值，以指定要遮罩的颜色范围。要仅遮罩一种颜色，请将最小值设置为等于最大值。颜色分量数组中的值按以下顺序提供：

```
[min[1], max[1], ... min[N], max[N]], where N is the number of components.
```

如果图像使用整数像素分量，则颜色分量数组中的每个值必须在范围 [0 .. 2^bitsPerComponent - 1] 内。如果图像使用浮点像素分量，则每个值可以是任何有效颜色分量的浮点数。

如果图像样本的颜色值落在以下范围内，则不会绘制该图像样本：

```
[c[1], ... c[N]]
```

其中 min[i] <= c[i] <= max[i]，且 1 <= i <= N

未绘制样本下方的任何内容（例如当前填充颜色或其他绘图）都会显示出来。

图 11-10 中显示的两只老虎的图像使用每个分量 8 位的 RGB 颜色空间。要遮罩此图像中的一系列颜色，请提供 0 到 255 范围内的最小和最大颜色分量值。

### 图 11-10 原始图像

![](img/27813df55b86de1947bd9777af9951a0_146_0.png)

清单 11-3 显示了一段代码片段，该片段设置颜色分量数组并将该数组提供给函数 CGImageCreateWithMaskingColors，以实现图 11-11 中显示的结果。

## 清单 11-3 遮罩图像中的浅色到中等棕色

```
CGImageRef myMaskedImage;
const float myMaskingColors[6] = { 124, 255, 68, 222, 0, 165 };
myColorMaskedImage = CGImageCreateWithMaskingColors (image,
    myMaskingColors);
CGContextDrawImage (context, myContextRect, myColorMaskedImage);
```

### 图 11-11 遮罩了浅色到中等棕色的图像

![](img/27813df55b86de1947bd9777af9951a0_147_0.png)

清单 11-4 显示了另一段代码片段，该片段对图 11-10（第 147 页）中显示的图像进行操作，以获得图 11-12 中显示的结果。此示例遮罩了较深的一系列颜色。

## 清单 11-4 遮罩从棕色到黑色的色调

```objc
CGImageRef myMaskedImage;
const float myMaskingColors[6] = { 0, 124, 0, 68, 0, 0 };
myColorMaskedImage = CGImageCreateWithMaskingColors (image,
                                                            myMaskingColors);
CGContextDrawImage (context, myContextRect, myColorMaskedImage);
```

### 图 11-12 遮罩了从深棕色到黑色的颜色后的图像

![](img/27813df55b86de1947bd9777af9951a0_147_1.png)

你可以遮罩图像中的颜色并设置填充颜色，以实现图 11-13 中显示的效果，其中遮罩区域被填充颜色替换。清单 11-5 显示了生成图 11-13 中显示的图像的代码片段。





## 清单 11-5 掩盖一系列颜色并设置填充颜色

```
CGImageRef myMaskedImage;
const float myMaskingColors[6] = { 0, 124, 0, 68, 0, 0 };
myColorMaskedImage = CGImageCreateWithMaskingColors (image,
    myMaskingColors);
CGContextSetRGBFillColor (myContext, 0.6373, 0.6373, 0, 1);
CGContextFillRect (context, rect);
CGContextDrawImage(context, rect, myColorMaskedImage);
```

## 图 11-13 掩盖一系列颜色并设置填充颜色后绘制的图像

![](img/27813df55b86de1947bd9777af9951a0_148_0.png)

### 通过裁剪上下文来掩盖图像

函数 CGContextClipToMask 将掩模映射到一个矩形，并将其与图形上下文的当前裁剪区域相交。您需要提供以下参数：

- 要裁剪的图形上下文。
- 要应用掩模的矩形。
- 通过调用函数 CGImageMaskCreate 创建的图像掩模。您可以提供图像而不是图像掩模，以达到与提供图像掩模相反的效果。该图像必须使用 Quartz 图像创建函数创建，但不能是将掩模或掩盖颜色应用到另一张图像的结果。

得到的裁剪区域取决于您向函数 CGContextClipToMask 提供的是图像掩模还是图像。如果您提供图像掩模，得到的结果与“使用图像掩模掩盖图像”（第 143 页）中描述的类似，只是图形上下文被裁剪了。如果您提供图像，图形上下文的裁剪方式与“使用图像掩盖图像”（第 145 页）中描述的类似。

请看图 11-14。假设它是通过调用函数 CGImageMaskCreate 创建的图像掩模，然后将掩模作为参数提供给函数 CGContextClipToMask。得到的上下文允许在黑色区域进行绘制，不允许在白色区域进行绘制，并允许以 alpha 值为 1 - S 的方式在灰色区域进行绘制，其中 S 是图像掩模的采样值。如果您使用函数 CGContextDrawImage 将图像绘制到裁剪后的上下文中，您将得到与图 11-15 所示类似的结果。

## 图 11-14 掩盖图像

![](img/27813df55b86de1947bd9777af9951a0_149_0.png)

## 图 11-15 使用图像掩模裁剪内容后将图像绘制到上下文中

![](img/27813df55b86de1947bd9777af9951a0_149_1.png)

当掩盖图像被视为图像时，您会得到相反的结果，如图 11-16 所示。

## 图 11-16 使用图像裁剪内容后将图像绘制到上下文中

![](img/27813df55b86de1947bd9777af9951a0_150_0.png)

## 将混合模式与图像一起使用

您可以使用 Quartz 2D 混合模式（参见“设置混合模式”（第 55 页））来合成两张图像，或将图像合成到图形上下文中已绘制的任何内容之上。本节讨论将图像合成到背景绘制之上。

将图像合成到背景之上的一般步骤如下：

- 1. 绘制背景。
- 2. 通过调用函数 CGContextSetBlendMode 并传入一种混合模式常量来设置混合模式。（混合模式基于 PDF Reference, Fourth Edition, Version 1.5, Adobe Systems, Inc. 中定义的模式。）
- 3. 通过调用函数 CGContextDrawImage 将要合成到背景之上的图像绘制出来。

此代码片段使用“变暗”混合模式将一张图像合成到背景之上：

```
CGContextSetBlendMode (myContext, kCGBlendModeDarken);
CGContextDrawImage (myContext, myRect, myImage2);
```

本节其余部分使用 Quartz 中可用的每种混合模式，将图 11-17 右侧显示的图像绘制到由图左侧显示的绘制矩形组成的背景之上。在所有情况下，矩形首先绘制到图形上下文中。然后，通过调用函数 CGContextSetBlendMode 并传入适当的混合模式常量来设置混合模式。最后，将跳跃者的图像绘制到图形上下文中。

## 图 11-17 背景绘制（左侧）和前景图像（右侧）

![](img/27813df55b86de1947bd9777af9951a0_151_0.png)

### 正常混合模式

正常混合模式将源图像采样值绘制到背景图像采样值之上。正常混合模式是 Quartz 中的默认混合模式。只有在当前使用另一种混合模式并希望切换到正常混合模式时，才需要显式设置正常混合模式。您可以通过将常量 `kCGBlendModeNormal` 传递给函数 `CGContextSetBlendMode`，或通过使用函数 `CGContextRestoreGState` 恢复图形状态（假设先前的图形状态使用了正常混合模式）来设置正常混合模式。

图 11-19 显示了使用正常混合模式将图 11-17（第 152 页）中显示的图像绘制到同一图中显示的矩形之上的结果。在此示例中，图像使用 alpha 值 1.0 绘制，因此背景被图像完全遮挡。

## 图 11-18 使用正常混合模式将图像绘制到背景之上

![](img/27813df55b86de1947bd9777af9951a0_151_1.png)

### 正片叠底混合模式

正片叠底混合模式将源图像采样值与背景图像采样值相乘。得到的图像中的颜色至少与两个参与的采样颜色中的任一者一样暗。

您通过将常量 kCGBlendModeMultiply 传递给函数 CGContextSetBlendMode 来指定正片叠底混合模式。图 11-19 显示了使用正片叠底混合模式将图 11-17（第 152 页）中显示的图像绘制到同一图中显示的矩形之上的结果。

## 图 11-19 使用正片叠底混合模式将图像绘制到背景之上

![](img/27813df55b86de1947bd9777af9951a0_152_0.png)

### 滤色混合模式

滤色混合模式将源图像采样值的反相与背景图像采样值的反相相乘，以获得至少与两个参与的采样颜色中的任一者一样亮的颜色。

您通过将常量 kCGBlendModeScreen 传递给函数 CGContextSetBlendMode 来指定滤色混合模式。图 11-20 显示了使用滤色混合模式将图 11-17（第 152 页）中显示的图像绘制到同一图中显示的矩形之上的结果。

## 图 11-20 使用滤色混合模式将图像绘制到背景之上

![](img/27813df55b86de1947bd9777af9951a0_153_0.png)

### 叠加混合模式

叠加混合模式根据背景采样值的颜色，将源图像采样值与背景图像采样值相乘或滤色。结果是在保留背景高光和阴影的同时，将现有图像采样值叠加。背景颜色与源图像混合，以反映背景的明暗程度。

您通过将常量 `kCGBlendModeOverlay` 传递给函数 `CGContextSetBlendMode` 来指定叠加混合模式。图 11-21 显示了使用叠加混合模式将图 11-17（第 152 页）中显示的图像绘制到同一图中显示的矩形之上的结果。

## 图 11-21 使用叠加混合模式将图像绘制到背景之上

![](img/27813df55b86de1947bd9777af9951a0_153_1.png)

### 变暗混合模式

变暗混合模式通过从源图像或背景中选择较暗的采样值来创建合成图像采样值。比背景图像采样值更暗的源图像采样值将替换相应的背景采样值。

您通过将常量 kCGBlendModeDarken 传递给函数 CGContextSetBlendMode 来指定变暗混合模式。图 11-22 显示了使用变暗混合模式将图 11-17（第 152 页）中显示的图像绘制到同一图中显示的矩形之上的结果。

## 图 11-22 使用变暗混合模式将图像绘制到背景之上

![](img/27813df55b86de1947bd9777af9951a0_154_0.png)

### 变亮混合模式

变亮混合模式通过从源图像或背景中选择较亮的采样值来创建合成图像采样值。比背景图像采样值更亮的源图像采样值将替换相应的背景采样值。

您通过将常量 kCGBlendModeLighten 传递给函数 CGContextSetBlendMode 来指定变亮混合模式。图 11-23 显示了使用变亮混合模式将图 11-17（第 152 页）中显示的图像绘制到同一图中显示的矩形之上的结果。





### 图 11-23 使用浅色混合模式在背景上绘制图像

![](img/27813df55b86de1947bd9777af9951a0_155_0.png)

### 颜色加深混合模式

颜色加深混合模式会亮化背景图像样本以反映源图像样本。指定黑色的源图像样本值保持不变。

要指定颜色加深混合模式，请将常量 kCGBlendModeColorDodge 传递给函数 CGContextSetBlendMode。图 11-24 显示了使用颜色加深混合模式将图 11-17（第 152 页）中所示的图像绘制在同一图中所示的矩形上的结果。

### 图 11-24 使用颜色加深混合模式在背景上绘制图像

![](img/27813df55b86de1947bd9777af9951a0_155_1.png)

### 颜色减淡混合模式

颜色减淡混合模式会暗化背景图像样本以反映源图像样本。指定白色的源图像样本值保持不变。要指定颜色减淡混合模式，请将常量 kCGBlendModeColorBurn 传递给函数 CGContextSetBlendMode。图 11-25 显示了使用颜色减淡混合模式将图 11-17（第 152 页）中所示的图像绘制在同一图中所示的矩形上的结果。

### 图 11-25 使用颜色减淡混合模式在背景上绘制图像

![](img/27813df55b86de1947bd9777af9951a0_156_0.png)

### 柔光混合模式

柔光混合模式会根据源图像样本颜色来暗化或亮化颜色。如果源图像样本颜色比 50% 灰色更浅，则背景会变亮，类似于减淡。如果源图像样本颜色比 50% 灰色更深，则背景会变暗，类似于加深。如果源图像样本颜色等于 50% 灰色，则背景不变。

等于纯黑或纯白的图像样本会产生更暗或更亮的区域，但不会产生纯黑或纯白。总体效果类似于在源图像上照射漫射聚光灯所达到的效果。

要指定柔光混合模式，请将常量 kCGBlendModeSoftLight 传递给函数 CGContextSetBlendMode。图 11-26 显示了使用柔光混合模式将图 11-17（第 152 页）中所示的图像绘制在同一图中所示的矩形上的结果。

### 图 11-26 使用柔光混合模式在背景上绘制图像

![](img/27813df55b86de1947bd9777af9951a0_157_0.png)

### 强光混合模式

强光混合模式会根据源图像样本颜色来正片叠底或滤色颜色。如果源图像样本颜色比 50% 灰色更浅，则背景会变亮，类似于滤色。如果源图像样本颜色比 50% 灰色更深，则背景会变暗，类似于正片叠底。如果源图像样本颜色等于 50% 灰色，则源图像不变。等于纯黑或纯白的图像样本会产生纯黑或纯白。总体效果类似于在源图像上照射强光聚光灯所达到的效果。

要指定强光混合模式，请将常量 kCGBlendModeHardLight 传递给函数 CGContextSetBlendMode。图 11-27 显示了使用强光混合模式将图 11-17（第 152 页）中所示的图像绘制在同一图中所示的矩形上的结果。

### 图 11-27 使用强光混合模式在背景上绘制图像

![](img/27813df55b86de1947bd9777af9951a0_157_1.png)

### 差值混合模式

差值混合模式会根据哪个样本的亮度值更大，从背景图像样本颜色中减去源图像样本颜色，或反之。源图像样本值为黑色时不产生任何变化；白色会反转背景颜色值。

要指定差值混合模式，请将常量 kCGBlendModeDifference 传递给函数 CGContextSetBlendMode。图 11-28 显示了使用差值混合模式将图 11-17（第 152 页）中所示的图像绘制在同一图中所示的矩形上的结果。

### 图 11-28 使用差值混合模式在背景上绘制图像

![](img/27813df55b86de1947bd9777af9951a0_158_0.png)

### 排除混合模式

排除混合模式会产生差值混合模式的低对比度版本。源图像样本值为黑色时不会产生变化；白色会反转背景颜色值。

要指定排除混合模式，请将常量 kCGBlendModeExclusion 传递给函数 CGContextSetBlendMode。图 11-29 显示了使用排除混合模式将图 11-17（第 152 页）中所示的图像绘制在同一图中所示的矩形上的结果。

### 图 11-29 使用排除混合模式在背景上绘制图像

![](img/27813df55b86de1947bd9777af9951a0_159_0.png)

### 色相混合模式

色相混合模式使用背景的亮度和饱和度值，以及源图像的色相。要指定色相混合模式，请将常量 kCGBlendModeHue 传递给函数 CGContextSetBlendMode。图 11-30 显示了使用色相混合模式将图 11-17（第 152 页）中所示的图像绘制在同一图中所示的矩形上的结果。

### 图 11-30 使用色相混合模式在背景上绘制图像

![](img/27813df55b86de1947bd9777af9951a0_159_1.png)

### 饱和度混合模式

饱和度混合模式使用背景的亮度和色相值，以及源图像的饱和度。纯灰色区域不会产生变化。要指定饱和度混合模式，请将常量 kCGBlendModeSaturation 传递给函数 CGContextSetBlendMode。图 11-31 显示了使用饱和度混合模式将图 11-17（第 152 页）中所示的图像绘制在同一图中所示的矩形上的结果。

### 图 11-31 使用饱和度混合模式在背景上绘制图像

![](img/27813df55b86de1947bd9777af9951a0_160_0.png)

### 颜色混合模式

颜色混合模式使用背景的亮度值，以及源图像的色相和饱和度值。此模式保留图像中的灰度级别。要指定颜色混合模式，请将常量 kCGBlendModeColor 传递给函数 CGContextSetBlendMode。图 11-32 显示了使用颜色混合模式将图 11-17（第 152 页）中所示的图像绘制在同一图中所示的矩形上的结果。

### 图 11-32 使用颜色混合模式在背景上绘制图像

![](img/27813df55b86de1947bd9777af9951a0_160_1.png)

### 亮度混合模式

亮度混合模式使用背景的色相和饱和度，以及源图像的亮度，来创建与颜色混合模式创建的效果相反的效果。要指定亮度混合模式，请将常量 kCGBlendModeLuminosity 传递给函数 CGContextSetBlendMode。图 11-33 显示了使用亮度混合模式将图 11-17（第 152 页）中所示的图像绘制在同一图中所示的矩形上的结果。

### 图 11-33 使用亮度混合模式在背景上绘制图像

![](img/27813df55b86de1947bd9777af9951a0_161_0.png)

# Core Graphics 图层绘制

CGLayer 对象（CGLayerRef 数据类型）允许您的应用程序使用图层进行绘制。

图层适用于以下情况：

- 高质量的离屏渲染，用于您计划重复使用的绘图。例如，您可能正在构建一个场景并计划重复使用相同的背景。将背景场景绘制到图层中，然后在需要时绘制该图层。额外的好处是，您不需要知道颜色空间或设备相关信息即可绘制到图层。
- 重复绘制。例如，您可能希望创建一个由同一项目反复绘制而成的图案。将项目绘制到图层中，然后反复绘制该图层，如图 12-1 所示。任何您反复绘制的 Quartz 对象（包括 CGPath、CGShading 和 CGPDFPage 对象）如果绘制到 CGLayer，都能获得性能改进。请注意，图层不仅用于屏幕绘制；您还可以将其用于非面向屏幕的图形上下文，例如 PDF 图形上下文。
- 缓冲。虽然您可以将图层用于此目的，但不应该需要这样做，因为 Quartz Compositor 使得您这边的缓冲变得不必要。如果您必须绘制到缓冲区，请使用图层而不是位图图形上下文。

### 图 12-1 反复绘制同一张蝴蝶图像

![](img/27813df55b86de1947bd9777af9951a0_162_0.png)

CGLayer 对象和透明图层与 CGPath 对象以及由 CGContext 函数创建的路径是并行的。在 CGLayer 或 CGPath 对象的情况下，您会将绘图内容绘制到抽象目标，然后可以稍后将完整的绘图内容绘制到另一个目标，例如显示器或 PDF。当您将绘图内容绘制到透明图层或使用绘制路径的 CGContext 函数时，您会直接绘制到由图形上下文表示的目标。没有用于组装绘图内容的中间抽象目标。

## 图层绘制的工作原理

图层由 CGLayerRef 数据类型表示，经过设计可实现最佳性能。在可能的情况下，Quartz 会使用与其关联的 Quartz 图形上下文类型相适应的机制来缓存 CGLayer 对象。例如，与显卡关联的图形上下文可能会将图层缓存在



显卡，这使得绘制图层中的内容比从位图图形上下文构建的类似图像渲染快得多。因此，图层通常比位图图形上下文更适合离屏绘制。

所有Quartz绘图函数都绘制到图形上下文。图形上下文提供了目标的抽象，使您无需关心目标的细节，例如其分辨率。您在用户空间中工作，Quartz执行必要的转换以将绘图正确呈现到目标。当您使用CGLayer对象进行绘图时，您也绘制到图形上下文。图12-1说明了图层绘制的必要步骤。

## 图12-2 图层绘制

![](img/27813df55b86de1947bd9777af9951a0_163_0.png)

所有图层绘制都始于一个图形上下文，您使用函数CGLayerCreateWithContext从中创建一个CGLayer对象。用于创建CGLayer对象的图形上下文通常是窗口图形上下文。Quartz创建图层，使其具有图形上下文的所有特征——其分辨率、颜色空间和图形状态设置。如果您不想使用图形上下文的大小，可以为图层提供一个大小。在图12-2中，左侧显示了用于创建图层的图形上下文。右侧框中标记为CGLayer对象的灰色部分表示新创建的图层。

在绘制到图层之前，您必须通过调用函数CGLayerGetContext获取与图层关联的图形上下文。此图形上下文与用于创建图层的图形上下文类型相同。只要用于创建图层的图形上下文是窗口图形上下文，则CGLayer图形上下文会尽可能缓存到GPU。图12-2右侧框中的白色部分表示新创建的图层图形上下文。

您绘制到图层的图形上下文，就像绘制到任何图形上下文一样，将图层的图形上下文传递给绘图函数。图12-2显示了绘制到图层上下文的叶子形状。

当您准备使用图层的内容时，可以调用函数CGContextDrawLayerInRect或CGContextDrawLayerAtPoint，将图层绘制到图形上下文中。通常您会绘制到用于创建图层对象的同一图形上下文，但这不是必须的。您可以将图层绘制到任何图形上下文，但请记住，图层绘制具有用于创建图层对象的图形上下文的特征，这可能会施加某些约束（例如性能或分辨率）。例如，与屏幕关联的图层可能缓存在视频硬件中。如果目标上下文是打印或PDF上下文，则可能需要从图形硬件获取到内存，导致性能不佳。

图12-2（第164页）显示了图层的内容——叶子——反复绘制到用于创建图层对象的图形上下文中。在释放CGLayer对象之前，您可以重复使用图层中的绘图任意次数。

> 提示：当您想要合成绘图的部分以实现诸如对一组对象投射阴影等效果时，请使用透明图层。（参见“透明图层”（第125页）。）当您想要离屏绘制或需要反复绘制相同内容时，请使用CGLayer对象。

## 使用图层绘制

要使用CGLayer对象进行绘制，需要执行以下部分中描述的任务：

- 1. “使用现有图形上下文初始化CGLayer对象”（第165页）
- 2. “获取图层的图形上下文”（第165页）
- 3. “绘制到CGLayer图形上下文”（第166页）
- 4. “将图层绘制到目标图形上下文”（第166页）

有关详细代码示例，请参见“示例：使用多个CGLayer对象绘制旗帜”（第167页）。

### 使用现有图形上下文初始化CGLayer对象

函数CGLayerCreateWithContext返回一个使用现有图形上下文初始化的图层。图层继承图形上下文的所有特征，包括颜色空间、大小、分辨率和像素格式。稍后，当您将图层绘制到目标时，Quartz会自动将图层与目标上下文进行颜色匹配。

函数CGLayerCreateWithContext接受三个参数：

- 用于创建图层的图形上下文。通常您传递窗口图形上下文，以便稍后可以将图层绘制到屏幕上。
- 相对于图形上下文的图层大小。图层可以与图形上下文大小相同或更小。如果您需要稍后检索图层大小，可以调用函数CGLayerGetSize。
- 辅助字典。此参数当前未使用，因此传递NULL。

### 获取图层的图形上下文

Quartz始终绘制到图形上下文。现在您有了图层，必须创建与图层关联的图形上下文。您绘制到图层图形上下文中的任何内容都是图层的一部分。

函数CGLayerGetContext将图层作为参数，并返回与图层关联的图形上下文。

### 绘制到CGLayer图形上下文

获取与图层关联的图形上下文后，您可以执行任何想要的绘制到图层图形上下文。您可以打开PDF文件或图像文件，并将文件内容绘制到图层。您可以使用任何Quartz 2D函数来绘制矩形、线条和其他绘图原语。图12-3显示了将矩形和线条绘制到图层的示例。

图12-3 包含两个矩形和一系列线条的图层

![](img/27813df55b86de1947bd9777af9951a0_165_0.png)

例如，要将填充矩形绘制到CGLayer图形上下文，您调用函数CGContextFillRect，提供从函数CGLayerGetContext获得的图形上下文。如果图形上下文名为myLayerContext，函数调用如下所示：

```
CGContextFillRect (myLayerContext, myRect)
```

### 将图层绘制到目标图形上下文

当您准备将图层绘制到其目标图形上下文时，可以使用以下任一函数：

- CGContextDrawLayerInRect，将图层绘制到指定矩形的图形上下文中。
- CGContextDrawLayerAtPoint，将图层绘制到指定点的图形上下文中。

通常您提供的目标图形上下文是窗口图形上下文，并且是用于创建图层的同一图形上下文。图12-4显示了反复绘制图12-3（第166页）中所示图层绘图的结果。要实现图案效果，请反复调用任一图层绘图函数——CGContextDrawLayerAtPoint或CGContextDrawLayerInRect——每次更改偏移量。例如，您可以调用函数CGContextTranslateCTM，每次绘制图层时更改坐标空间的原点。

## 图12-4 反复绘制图层

![](img/27813df55b86de1947bd9777af9951a0_166_0.png)

> 注意：您不需要将图层绘制到用于初始化图层的同一图形上下文。但是，如果您将图层绘制到另一个图形上下文，则原始图形上下文的任何限制都会强加于您的绘图。

## 示例：使用多个CGLayer对象绘制旗帜

本节展示了如何使用两个CGLayer对象在屏幕上绘制图12-5所示的旗帜。首先，您将看到如何将旗帜简化为简单的绘图原语，然后您将查看完成绘图所需的代码。

## 图12-5 使用图层绘制美国国旗的结果

![](img/27813df55b86de1947bd9777af9951a0_166_1.png)

从在屏幕上绘制的角度来看，旗帜有三个部分：

- 红白条纹图案。您可以将图案简化为一条红色条纹，因为对于屏幕绘制，可以假设白色背景。您创建一个红色矩形，然后在不同偏移量处反复绘制该矩形，以创建美国国旗所需的七条红色条纹。图层非常适合反复绘制。您将红色矩形绘制到图层，然后在屏幕上绘制七次图层。





- 一个蓝色矩形。你只需要一次蓝色矩形，因此使用图层没有好处。到了需要绘制蓝色矩形的时候，直接在屏幕上绘制它。

- 50颗白色星星的图案。与红色条纹一样，图层非常适合绘制星星。你创建一个描绘星星形状的路径，然后用白色填充该路径。将一颗星星绘制到图层中，然后绘制该图层50次，每次调整偏移量以获得适当的间距。

图12-2（第164页）中的代码生成图12-5所示的输出。每行带编号代码的详细说明出现在代码清单之后。该清单相当长，因此你可能希望打印说明，以便在查看代码时阅读。myDrawFlag例程从Cocoa应用程序中调用。该应用程序传递一个窗口图形上下文和一个指定与窗口图形上下文关联的视图大小的矩形。

> 注意：在调用此或任何使用CGLayer对象的例程之前，你必须检查系统是否运行Mac OS X v10.4或更高版本，并拥有支持使用CGLayer对象的显卡。

## 清单12-1 使用图层绘制旗帜的代码

```
void myDrawFlag (CGContextRef context, CGRect *contextRect)
{
    int     i, j,
           num_six_star_rows = 5,
           num_five_star_rows = 4;
    float   start_x = 5.0,        // 1
           start_y = 108.0,       // 2
           red_stripe_spacing = 34.0, // 3
           h_spacing = 26.0,      // 4
           v_spacing = 22.0;      // 5
    CGContextRef myLayerContext1,
           myLayerContext2;
    CGLayerRef   stripeLayer,
           starLayer;
    CGRect      myBoundingBox,
           stripeRect,
           starField;
    // ***** Setting up the primitives *****
    const CGPoint myStarPoints[] = {(5, 5),        (10, 15),   // 7
                                   (15, 5),        (2.5, 11),
                                   (25, 11),       (16.5, 11),
                                   (16.5, 11),(5, 5)};
    stripeRect = CGRectMake (0, 0, 400, 17);      // stripe   // 8
    starField  = CGRectMake (0, 102, 160, 119);   // star field // 9
    myBoundingBox = CGRectMake (0, 0, contextRect->size.width,
                                contextRect->size.height);   // 10
    // ***** Creating layers and drawing to them *****
    stripeLayer = CGLayerCreateWithContext (context,      // 11
                                             stripeRect.size, NULL);
    myLayerContext1 = CGLayerGetContext (stripeLayer);   // 12
    CGContextSetRGBFillColor (myLayerContext1, 1, 0 , 0, 1);   // 13
    CGContextFillRect (myLayerContext1, stripeRect); // 14
    starLayer = CGLayerCreateWithContext (context,
    starField.size, NULL); // 15
    myLayerContext2 = CGLayerGetContext (starLayer); // 16
    CGContextSetRGBFillColor (myLayerContext2, 1.0, 1.0, 1.0, 1); // 17
    CGContextAddLines (myLayerContext2, myStarPoints, 10); // 18
    CGContextFillPath (myLayerContext2); // 19
    // ***** Drawing to the window graphics context *****
    CGContextSaveGState(context); // 20
    for (i=0; i < 7; i++) // 21
    {
    CGContextDrawLayerAtPoint (context, CGPointZero, stripeLayer); // 22
    CGContextTranslateCTM (context, 0.0, red_stripe_spacing); // 23
    }
    CGContextRestoreGState(context); // 24
    CGContextSetRGBFillColor (context, 0, 0, 0.329, 1.0); // 25
    CGContextFillRect (context, starField); // 26
    CGContextSaveGState (context); // 27
    CGContextTranslateCTM (context, start_x, start_y); // 28
    for (j=0; j < num_six_star_rows; j++) // 29
    {
    for (i=0; i < 6; i++) // 30
    {
    CGContextDrawLayerAtPoint (context, CGPointZero,
    starLayer); // 30
    CGContextTranslateCTM (context, h_spacing, 0); // 31
    }
    CGContextTranslateCTM (context, (-1*h_spacing), v_spacing); // 32
    }
    CGContextRestoreGState(context);
    CGContextSaveGState(context);
    CGContextTranslateCTM (context, start_x + h_spacing/2,
    start_y + v_spacing/2); // 33
    for (j=0; j < num_five_star_rows; j++) // 34
    {
    for (i=0; i < 5; i++) // 35
    {
    CGContextDrawLayerAtPoint (context, CGPointZero,
    starLayer); // 35
    CGContextTranslateCTM (context, h_spacing, 0); // 36
    }
    CGContextTranslateCTM (context, (-1*h_spacing), v_spacing); // 37
    }
    CGContextRestoreGState(context);
    CGLayerRelease(stripeLayer); // 38
    CGLayerRelease(starLayer); // 39
}
```

代码的作用如下：

- 1. 声明一个用于第一颗星星水平位置的变量。
- 2. 声明一个用于第一颗星星垂直位置的变量。
- 3. 声明一个用于旗帜上红色条纹之间间距的变量。
- 4. 声明一个用于旗帜上星星之间水平间距的变量。
- 5. 声明一个用于旗帜上星星之间垂直间距的变量。
- 6. 声明矩形，用于指定绘制旗帜的位置（边界框）、条纹图层和星星区域。
- 7. 声明一个点数组，用于指定描绘单颗星星的线条。
- 8. 创建一个形状为单个条纹的矩形。
- 9. 创建一个形状为星星区域的矩形。
- 10. 创建一个与传递给myDrawFlag例程的窗口图形上下文大小相同的边界框。
- 11. 创建一个使用传递给myDrawFlag例程的窗口图形上下文初始化的图层。
- 12. 获取与该图层关联的图形上下文。你将使用此图层进行条纹绘制。
- 13. 将与条纹图层关联的图形上下文的填充颜色设置为不透明红色。
- 14. 填充一个表示单个红色条纹的矩形。
- 15. 创建另一个使用传递给myDrawFlag例程的窗口图形上下文初始化的图层。
- 16. 获取与该图层关联的图形上下文。你将使用此图层进行星星绘制。
- 17. 将与星星图层关联的图形上下文的填充颜色设置为不透明白色。
- 18. 将myStarPoints数组定义的10条线条添加到与星星图层关联的上下文中。
- 19. 填充路径，该路径由你刚刚添加的10条线条组成。
- 20. 保存窗口图形上下文的图形状态。你需要这样做，因为你将反复绘制相同的条纹，但位置不同。
- 21. 设置一个循环，迭代7次，每次对应旗帜上的一条红色条纹。
- 22. 绘制条纹图层（由单个红色条纹组成）。
- 23. 转换当前变换矩阵，使原点定位到下一条红色条纹必须绘制的位置。
- 24. 将图形状态恢复到绘制条纹之前的状态。
- 25. 将填充颜色设置为星星区域的适当蓝色阴影。请注意，此颜色的不透明度为1.0。虽然本示例中的所有颜色都是不透明的，但它们不需要是。你可以通过使用半透明颜色来创建分层绘制的良好效果。请记住，alpha值0.0指定透明颜色。
- 26. 用蓝色填充星星区域矩形。你直接将此矩形绘制到窗口图形上下文。如果你只绘制一次某物，请不要使用图层。
- 27. 为窗口图形上下文保存图形状态，因为你将转换CTM以正确定位星星。
- 28. 转换CTM，使原点位于星星区域，定位到第一行（底行）的第一颗星星（左侧）。
- 29. 此循环和下一个for循环设置代码以反复绘制星星图层，使旗帜上的五个奇数行每行包含六颗星星。
- 30. 将星星图层绘制到窗口图形上下文。请记住，星星图层包含一颗白色星星。
- 31. 定位CTM，使原点向右移动，为绘制下一颗星星做准备。
- 32. 定位CTM，使原点向上移动，为绘制下一行星星做准备。
- 33. 转换CTM，使原点位于星星区域，定位到从底部数第二行的第一颗星星（左侧）。请注意，偶数行相对于奇数行有偏移。
- 34. 此循环和下一个for循环设置代码以反复绘制星星图层，使旗帜上的四个偶数行每行包含五颗星星。
- 35. 将星星图层绘制到窗口图形上下文。
- 36. 定位CTM，使原点向右移动，为绘制下一颗星星做准备。
- 37. 定位CTM，使原点向下且向左移动，为绘制下一行星星做准备。
- 38. 释放条纹图层。
- 39. 释放星星图层。





# PDF 文档的创建、查看与转换

PDF 文档将与分辨率无关的矢量图形、文本和图像存储为用紧凑型编程语言编写的一系列命令。PDF 文档可包含多页图像和文本。PDF 适用于创建跨平台、只读文档以及绘制与分辨率无关的图形。

Quartz 为所有应用程序创建高保真 PDF 文档，以保留应用程序的绘图操作，如图 13-1 所示。生成的 PDF 可由系统的其他部分或第三方产品针对特定用途（例如特定打印机或 Web）进行优化。Quartz 生成的 PDF 文档在 Preview 和 Acrobat 中均可正确查看。

### 图 13-1 Quartz 创建高质量的 PDF 文档

![](img/27813df55b86de1947bd9777af9951a0_172_0.png)

Quartz 不仅将 PDF 用作其“数字纸张”，而且还在其 API 中包含许多函数，你可以使用这些函数来显示和生成 PDF 文件，并完成许多其他与 PDF 相关的任务。

有关 PDF（包括 PDF 语言和语法）的详细信息，请参阅《PDF 参考，第四版，版本 1.5》。

## 打开和查看 PDF

Quartz 提供数据类型 CGPDFDocumentRef 来表示 PDF 文档。你可以使用函数 CGPDFDocumentCreateWithProvider 或函数 CGPDFDocumentCreateWithURL 创建 CGPDFDocument 对象。创建 CGPDFDocument 对象后，你可以将其绘制到图形上下文中。图 13-2 显示了在窗口中显示的 PDF 文档。

### 图 13-2 PDF 文档

![](img/27813df55b86de1947bd9777af9951a0_173_0.png)

清单 13-1 演示了如何创建 CGPDFDocument 对象并获取文档中的页数。每行带编号代码的详细说明将在清单之后给出。

### 清单 13-1 从 PDF 文件创建 CGPDFDocument 对象

```c
CGPDFDocumentRef MyGetPDFDocumentRef (const char *filename)
{
    CFStringRef path;
    CFURLRef url;
    CGPDFDocumentRef document;
    size_t count;

    path = CFStringCreateWithCString (NULL, filename,
        kCFStringEncodingUTF8);
    url = CFURLCreateWithFileSystemPath (NULL, path,
        kCFURLPOSIXPathStyle, 0);    //1
    CFRelease (path);
    document = CGPDFDocumentCreateWithURL (url);    //2
    CFRelease(url);
    count = CGPDFDocumentGetNumberOfPages (document);    //3

    if (count == 0) {
        printf("%s needs at least one page!", filename);
        return NULL;
    }
    return document;
}
```

代码作用如下：

- 1. 调用 Core Foundation 函数，从表示要显示的 PDF 文件文件名的 CFString 对象创建 CFURL 对象。
- 2. 从 CFURL 对象创建 CGPDFDocument 对象。
- 3. 获取 PDF 中的页数，以便代码中的下一条语句可以确保文档至少包含一页。

你可以通过查看清单 13-2 中的代码，了解如何将 PDF 页面绘制到图形上下文中。每行带编号代码的详细说明将在清单之后给出。

### 清单 13-2 绘制 PDF 页面

```c
void MyDisplayPDFPage (CGContextRef myContext,
    size_t pageNumber,
    const char *filename)
{
    CGPDFDocumentRef document;
    CGPDFPageRef page;

    document = MyGetPDFDocumentRef (filename); // 1
    page = CGPDFDocumentGetPage (document, pageNumber); // 2
    CGContextDrawPDFPage (myContext, page); // 3
    CGPDFDocumentRelease (document); // 4
}
```

代码作用如下：

- 1. 调用你的函数（请参阅清单 13-1（第 174 页）），从你提供的文件名创建 CGPDFDocument 对象。
- 2. 从 PDF 文档中获取指定页码的页面。
- 3. 通过调用函数 CGContextDrawPDFPage 绘制 PDF 文件中的指定页面。你需要提供图形上下文和要绘制的页面。
- 4. 释放 CGPDFDocument 对象。

## 为 PDF 页面创建变换

Quartz 提供一个函数——CGPDFPageGetDrawingTransform，它通过将 PDF 页面中的一个框映射到你指定的矩形来创建仿射变换。该函数的原型如下：

```c
CGAffineTransform CGPDFPageGetDrawingTransform (
    CGPDFPageRef page,
    CGPDFBox box,
    CGRect rect,
    int rotate,
    bool preserveAspectRatio
);
```

该函数使用以下算法返回仿射变换：

- 将 box 参数中你指定的 PDF 框类型（media、crop、bleed、trim 或 art）关联的矩形与指定 PDF 页面的 /MediaBox 条目相交。交集生成一个有效矩形。
- 按照 PDF 页面的 /Rotate 条目指定的量旋转有效矩形。
- 将生成的矩形居中于你在 rect 参数中提供的矩形。
- 如果你提供的 rotate 参数值非零且为 90 的倍数，则该函数将按你提供的度数旋转有效矩形。正值将矩形向右旋转；负值将矩形向左旋转。请注意，你传递的是角度，而非弧度。请记住，PDF 页面的 /Rotate 条目也包含一个旋转，你提供的 rotate 参数将与 /Rotate 条目组合。
- 如果需要，将有效矩形缩放，使其与你提供的矩形的边缘重合。
- 如果你通过在 preserveAspectRatio 参数中传递 true 来指定保持宽高比，则最终矩形将与你在 rect 参数中提供的矩形的更受限维度的边缘重合。

例如，如果你正在编写类似于图 13-3（第 177 页）所示的 PDF 查看应用程序，可以使用此函数。如果你要提供“向左旋转/向右旋转”功能，可以调用 CGPDFPageGetDrawingTransform 来计算当前窗口大小和旋转设置的适当变换。

### 图 13-3 向右旋转 90 度的 PDF 页面

![](img/27813df55b86de1947bd9777af9951a0_176_0.png)

清单 13-3 显示了一个函数，该函数使用传递给函数的参数为 PDF 页面创建仿射变换，应用该变换，然后绘制 PDF 页面。每行带编号代码的详细说明将在清单之后给出。

### 清单 13-3 为 PDF 页面创建仿射变换

```c
void MyDrawPDFPageInRect (CGContextRef context,
    CGPDFPageRef page,
    CGPDFBox box,
    CGRect rect,
    int rotation,
    bool preserveAspectRatio)
{
    CGAffineTransform m;

    m = CGPDFPageGetDrawingTransform (page, box, rect, rotation,
        preserveAspectRatio); // 1

    CGContextSaveGState (context); // 2
    CGContextConcatCTM (context, m); // 3
    CGContextClipToRect (context, CGPDFPageGetBoxRect (page, box)); // 4
    CGContextDrawPDFPage (context, page); // 5
    CGContextRestoreGState (context); // 6
}
```

代码作用如下：

- 1. 从提供给函数的参数创建仿射变换。
- 2. 保存图形状态。
- 3. 将 CTM 与仿射变换连接。
- 4. 将图形上下文裁剪到 box 参数指定的矩形。函数 CGPDFPageGetBoxRect 获取与你提供的常量关联的页面边界框（media、crop、bleed、trim 和 art 框）——kCGPDFMediaBox、kCGPDFCropBox、kCGPDFBleedBox、kCGPDFTrimBox 或 kCGPDFArtBox。
- 5. 将 PDF 页面绘制到变换并裁剪后的上下文中。
- 6. 恢复图形状态。

## 创建 PDF 文件

使用 Quartz 2D 创建 PDF 文件与绘制到任何图形上下文一样简单。你指定 PDF 文件的位置，设置 PDF 图形上下文，并使用与任何图形上下文相同的绘制例程。清单 13-4 所示的函数 MyCreatePDFFile 展示了你的代码为创建 PDF 文件所执行的所有任务。每行带编号代码的详细说明将在清单之后给出。

请注意，代码通过调用函数 CGPDFContextBeginPage 和 CGPDFContextEndPage 来划分页面。你可以传递一个 CFDictionary 对象来指定页面属性，包括 media、crop、bleed、trim 和 art 框。有关字典键常量列表及每个常量的更详细说明，请参阅 CGPDFContext Reference。

### 清单 13-4 创建 PDF 文件

```c
void MyCreatePDFFile (CGRect pageRect, const char *filename)
// 1
{
    CGContextRef pdfContext;
    CFStringRef path;
    CFURLRef url;
    CFData boxData = NULL;
    CFMutableDictionaryRef myDictionary = NULL;
    CFMutableDictionaryRef pageDictionary = NULL;

    path = CFStringCreateWithCString (NULL, filename,
        kCFStringEncodingUTF8); // 2
    url = CFURLCreateWithFileSystemPath (NULL, path,
        kCFURLPOSIXPathStyle, 0); // 3
    CFRelease (path);

    myDictionary = CFDictionaryCreateMutable(NULL, 0,
        &kCFTypeDictionaryKeyCallBacks,
        &kCFTypeDictionaryValueCallBacks); // 4
    CFDictionarySetValue(myDictionary, kCGPDFContextTitle, CFSTR("My PDF File"));
    CFDictionarySetValue(myDictionary, kCGPDFContextCreator, CFSTR("My Name"));
    pdfContext = CGPDFContextCreateWithURL (url, &pageRect, myDictionary); // 5
    CFRelease(myDictionary);
    CFRelease(url);

    pageDictionary = CFDictionaryCreateMutable(NULL, 0,
        &kCFTypeDictionaryKeyCallBacks,
        &kCFTypeDictionaryValueCallBacks); // 6
    boxData = CFDataCreate(NULL,(const UInt8 *) &pageRect, sizeof (CGRect));
    CFDictionarySetValue(pageDictionary, kCGPDFContextMediaBox, boxData);
```





```c
CGPDFContextBeginPage (pdfContext, &pageRect);
// 7
myDrawContent (pdfContext);
// 8
CGPDFContextEndPage (pdfContext);
// 9
CGContextRelease (pdfContext);
// 10
CFRelease(pageDictionary);
// 11
CFRelease(boxData);
}
```

Here's what the code does:

- 1. 将指定PDF页面大小的矩形和指定文件名的字符串作为参数。

- 2. 从传递给函数 MyCreatePDFFile 的文件名创建 CFString 对象。

- 3. 从 CFString 对象创建 CFURL 对象。

- 4. 创建一个空的 CFDictionary 对象来保存元数据。接下来的两行添加标题和创建者。您可以使用函数 CFDictionarySetValue 添加任意数量的键值对。有关创建字典的更多信息，请参阅 CFDictionary Reference。

- 5. 创建 PDF 图形上下文，传递三个参数：

  - • 指定 PDF 数据位置的 CFURL 对象。

  - • 指向定义PDF页面默认大小和位置的矩形的指针。矩形的原点通常为 (0, 0)。Quartz 将此矩形用作页面媒体框的默认边界。如果传递 NULL，Quartz 将使用默认页面大小 8.5 x 11 英寸（612 x 792 点）。

  - • 包含 PDF 元数据的 CFDictionary 对象。如果没有要添加的元数据，请传递 NULL。

您可以使用 CFDictionary 对象指定输出意图选项——意图子类型、条件、条件标识符、注册表名称、目标输出配置文件以及包含有关预期目标设备或生产条件的其他信息或注释的人类可读文本字符串。有关输出意图选项的更多信息，请参阅 CGPDFContext Reference。

- 6. 创建一个 CFDictionary 对象来保存 PDF 页面的页面框。此示例设置媒体框。

- 7. 发出页面开始的信号。当您使用支持多页（例如 PDF）的图形上下文时，您会调用函数 CGPDFContextBeginPage 与 CGPDFContextEndPage 共同用于划定输出中的页面边界。每个页面必须通过调用 CGPDFContextBeginPage 和 CGPDFContextEndPage 来括起来。Quartz 忽略在基于页面的上下文中页面边界之外执行的所有绘制操作。

- 8. 调用应用程序定义的函数以将内容绘制到 PDF 上下文。在此处提供您的绘制例程。

- 9. 在基于页面的图形上下文中发出页面结束的信号。

- 10. 释放 PDF 上下文。

- 11. 释放页面字典。

## 添加链接

您可以向创建的 PDF 上下文添加链接和锚点。Quartz 提供三个函数，每个函数都将 PDF 图形上下文作为参数，以及有关链接的信息：

- CGPDFContextSetURLForRect 允许您指定当用户单击当前 PDF 页面中的矩形时要打开的 URL。
- CGPDFContextSetDestinationForRect 允许您设置当用户单击当前 PDF 页面中的矩形时要跳转到的目标。您必须提供目标名称。
- CGPDFContextAddDestinationAtPoint 允许您设置当用户单击当前 PDF 页面中的点时要跳转到的目标。您必须提供目标名称。

## 保护 PDF 内容

要保护 PDF 内容，您可以在传递给函数 CGPDFContextCreate 的辅助字典中指定多个安全选项。您可以通过在辅助字典中包含以下键来设置所有者密码、用户密码以及 PDF 是否可以打印或复制：

- kCGPDFContextOwnerPassword，用于定义 PDF 文档的所有者密码。如果指定了此键，则文档将使用该值作为所有者密码进行加密；否则，文档不加密。此键的值必须是可以用 ASCII 编码表示的 CFString 对象。仅使用前 32 个字节作为密码。此键没有默认值。如果此键的值无法用 ASCII 表示，则不会创建文档，创建函数将返回 NULL。Quartz 使用 40 位加密。
- kCGPDFContextUserPassword，用于定义 PDF 文档的用户密码。如果文档已加密，则此键的值即为文档的用户密码。如果未指定，用户密码为空字符串。此键的值必须是可以用 ASCII 编码表示的 CFString 对象；仅使用前 32 个字节作为密码。如果此键的值无法用 ASCII 表示，则不会创建文档，创建函数将返回 NULL。
- kCGPDFContextAllowsPrinting 指定使用用户密码解锁文档时是否可以打印文档。此键的值必须是 CFBoolean 对象。此键的默认值为 kCFBooleanTrue。
- kCGPDFContextAllowsCopying 指定使用用户密码解锁文档时是否可以复制文档。此键的值必须是 CFBoolean 对象。此键的默认值为 kCFBooleanTrue。

Listing 14-4 (page 185) (in the next chapter) shows code that checks PDF document to see if it's locked and if it is, attempts to open the document with a password.

# PDF 文档解析

Quartz 提供允许您检查 PDF 文档结构和内容流的函数。检查文档结构可让您读取文档目录中的条目及其关联的内容。通过递归遍历目录，您可以检查整个文档。

PDF 内容流正如其名称所示——一个按顺序排列的数据流，例如 ‘BT 12 /F71 Tf (draw this text) Tj . . . ’，其中 PDF 运算符及其描述符与实际的 PDF 内容混合在一起。检查内容流需要按顺序访问它。

本章展示了如何检查 PDF 文档的结构并解析 PDF 文档的内容。

## 检查 PDF 文档结构

PDF 文件可能包含多页图像和文本。您可以使用 Quartz 访问文档级和页面级的元数据以及 PDF 页面上的对象。本节对可访问的元数据进行了非常简要的介绍。

PDF 文档对象 (CGPDFDocument) 包含与 PDF 文档相关的所有信息，包括其目录和内容。目录中的条目递归描述了 PDF 文档的内容。您可以通过调用函数 CGPDFDocumentGetCatalog 来访问 PDF 文档目录的内容。

PDF 页面对象 (CGPDFPage) 表示 PDF 文档中的一个页面，并包含与特定页面相关的信息，包括页面字典和页面内容。您可以通过调用函数 CGPDFPageGetDictionary 来获取页面字典。

图 14-1 显示了描述构成图 13-2（第 174 页）中显示的 PDF 文件的两个图像（文本和公鸡图像）的一些元数据。

## 图 14-1 PDF 文件中两个图像的元数据

```
/XObject Dictionary
/im1 Stream
/Type Name /XObject
/Subtype Name /Image
/Width Integer 758
/Height Integer 581
/BitsPerComponent Integer 8
/ColorSpace Name /DeviceRGB
/Length Integer 1321195
/im2 Stream
/Type Name /XObject
/Subtype Name /Image
/Width Integer 221
/Height Integer 58
/BitsPerComponent Integer 8
/ColorSpace Name /DeviceRGB
/Length Integer 38455
```

通过访问 PDF 元数据，您可以获取更多有用信息。图 14-1 中的项目只是一个示例。例如，您可以使用清单 14-1 中所示的代码检查 PDF 是否包含缩略图（如图 14-2（第 183 页）所示）。

## 清单 14-1 获取 PDF 的缩略图视图

```
CGPDFDictionaryRef d;
CGPDFStreamRef stream; // represents a sequence of bytes
d = CGPDFPageGetDictionary(page);
// check for thumbnail data
if (CGPDFDictionaryGetStream (d, "Thumb", &stream)) {
    // get the data if it exists
    data = CGPDFStreamCopyData (stream, &format);
}
```

Quartz 会为您执行数据流的所有解密和解码。





## 图 14-2 缩略图

![](img/27813df55b86de1947bd9777af9951a0_182_0.png)

![](img/27813df55b86de1947bd9777af9951a0_182_1.png)

![](img/27813df55b86de1947bd9777af9951a0_182_2.png)

Quartz 提供了一系列函数，可用于获取 PDF 元数据中各项的单独值。你使用函数 CGPDFObjectGetValue，传入一个 CGPDFObjectRef、一个 PDF 对象类型（CGPDFObjectTypeBoolean、CGPDFObjectTypeInteger 等等）以及用于存储值的空间。返回时，存储空间会被填充为该值。

还有许多其他函数可用于遍历 PDF 文件的层次结构，以访问各个节点及其子节点。例如，CGPDFArray 函数（CGPDFArrayGetBoolean、CGPDFArrayGetDictionary、CGPDFArrayGetInteger 等等）可让你访问值数组以检索特定类型的值。你可以通过阅读 PDF 规范了解如何使用这些函数的更多信息。

## 解析 PDF 内容

PDF 内容流包含运算符，用于标记 PDF 内容流中可能与你的应用相关的部分。运算符要么标记单个点，要么标记一个序列。运算符指定为带有关联属性列表或对象的标记。标记指定点或内容序列表示的内容。属性列表是一个字典，包含 PDF 内容创建者指定的键值对。当你解析 PDF 内容流时，你的应用会查找任何感兴趣的标记，检查与标记关联的标记、属性列表或对象，然后执行任何适当的后续处理。有关 PDF 运算符的完整列表，请参阅 PDF 参考。

你使用 CGPDFScanner 对象（CGPDFScannerRef 数据类型）来解析 PDF 内容流。CGPDFScanner 对象会为流中你已注册回调的任何运算符调用回调。

要解析内容流，请执行以下各节中描述的任务：

- 1. “为运算符编写回调”（第 184 页）。你只需为想要处理的运算符编写回调。
- 2. “创建并设置运算符表”（第 185 页）。
- 3. “打开 PDF 文档”（第 185 页）。
- 4. “扫描每页的内容流”（第 186 页）。

在适当的时候，你需要确保释放扫描器、内容流和运算符表。

以下各节展示了如何解析内容流以查找标记内容运算符（参见表 14-1）。标记内容运算符仅代表 PDF 内容中使用的一部分 PDF 运算符。当你编写自己的代码时，会查找适合你的应用的 PDF 运算符。

## 表 14-1 标记内容运算符代表你可以解析的一些 PDF 运算符

| 运算符 | 说明 |
|---|---|
| MP | 一个带有关联标记的标记点。 |
| DP | 一个带有关联标记以及属性列表或对象的标记点。 |
| BMC | 标记标记内容序列的开始（开始标记内容），并与标记序列结束的 EMC 标记配对。带有关联标记。 |
| BDC | 标记标记内容序列的开始，并与标记序列结束的 EMC 标记配对。带有关联标记以及属性列表或对象。 |
| EMC | 标记以 BMC 或 BDC 标记开始的标记内容序列的结束（结束标记内容）。此运算符没有关联标记。 |

## 为运算符编写回调

当 Quartz 为 PDF 运算符调用你的回调时，它会传入一个 CGPDFScanner 对象和一个指向回调所需任何信息的指针。通常，你的回调会检索与运算符关联的任何项目。例如，清单 14-2 中所示的 MP 运算符回调会调用函数 CGPDFScannerPopName，从堆栈中检索与运算符关联的字符串。如果清单中的代码成功从扫描器堆栈检索到名称，则会打印该名称。

Quartz 提供了一组 CGPDFScannerPop 函数，用于检索对象、布尔值、名称、数字、字符串、数组、字典和流。每个函数都返回一个布尔值，以指示项目是否成功检索。

## 清单 14-2 MP 运算符的回调

```
static void
op_MP (CGPDFScannerRef s, void *info)
{
    const char *name;

    if ((CGPDFScannerPopName(s, &name)))
        return;

    printf("MP /%s\n", name);
```

## 创建并设置运算符表

CGPDFOperatorTable 对象存储你编写的 PDF 运算符回调函数。函数 CGPDFOperatorTableCreate 创建一个运算符表，如清单 14-3 所示。创建运算符表后，你会为要添加到表中的每个回调调用函数 CGPDFOperatorTableSetCallback。你传入表、指定 PDF 运算符的字符串，以及指向你编写的用于处理该运算符的回调函数的指针。你可以随意命名回调。只需确保传递给函数 CGPDFOperatorTableSetCallback 的回调名称没有拼写错误即可。

清单 14-3 中的代码为表 14-1（第 184 页）中列出的每个标记内容运算符设置回调。你的应用只会为感兴趣的运算符设置回调。PDF 运算符字符串在 Adobe 的 PDF 参考中定义。

## 清单 14-3 为运算符表设置回调

```
CGPDFOperatorTableRef myTable;
myTable = CGPDFOperatorTableCreate();
CGPDFOperatorTableSetCallback (myTable, "MP", &op_MP);
CGPDFOperatorTableSetCallback (myTable, "DP", &op_DP);
CGPDFOperatorTableSetCallback (myTable, "BMC", &op_BMC);
CGPDFOperatorTableSetCallback (myTable, "BDC", &op_BDC);
CGPDFOperatorTableSetCallback (myTable, "EMC", &op_EMC);
```

## 打开 PDF 文档

在扫描 PDF 文档的内容之前，你需要先打开它。清单 14-4 显示了一个代码片段，该片段从代码提供的 URL 创建一个 CGPDFDocument 对象。请注意，该清单是一个代码片段，因此并未声明所有变量。每行带编号代码的详细说明将在清单之后给出。

## 清单 14-4 从 URL 打开 PDF 文档

```
CGPDFDocumentRef myDocument;
myDocument = CGPDFDocumentCreateWithURL(url); // 1
if (myDocument == NULL) { // 2
    error ("Cannot open '%s'.", filename);
    CFRelease (url);
    return EXIT_FAILURE;
}
CFRelease (url);
if (CGPDFDocumentIsEncrypted (myDocument)) { // 3
    if (!CGPDFDocumentUnlockWithPassword (myDocument, "")) {
        printf ("Enter password: ");
        fflush (stdout);
        password = fgets(buffer, sizeof(buffer), stdin);
        if (password == NULL) {
            buffer[strlen(buffer) - 1] = '\0';
            if (!CGPDFDocumentUnlockWithPassword (myDocument, password)) {
                error("invalid password.");
            }
        }
    }
    if ( !CGPDFDocumentIsUnlocked( myDocument ) ) {
        error("can't unlock %s", filename);
        CGPDFDocumentRelease(myDocument);
        return EXIT_FAILURE;
    }
    if ( CGPDFDocumentGetNumberOfPages( myDocument ) == 0 ) {
        CGPDFDocumentRelease(myDocument);
        return EXIT_FAILURE;
    }
```

代码的作用如下：

- 1. 从代码提供的 URL 创建一个 CGPDFDocument 对象。
- 2. 检查是否已创建 CGPDFDocument 对象。如果没有，代码将退出，因为没有文档继续下去也没有意义。
- 3. 检查文档是否加密。如果文档加密，代码会尝试使用空密码打开它。如果失败，代码会要求用户输入密码，并尝试使用该密码解锁文档。
- 4. 检查文档是否已解锁。如果未解锁，代码将退出。
- 5. 检查文档是否至少包含一页。否则，代码将退出。

## 扫描每页的内容流

清单 14-5 中的代码片段扫描文档中的每一页。当扫描器遇到你已为其注册回调的 PDF 运算符之一时，Quartz 会调用你的回调。每行带编号代码的详细说明将在清单之后给出。

## 清单 14-5 扫描文档的每一页

```
int k;
CGPDFPageRef myPage;
CGPDFScannerRef myScanner;
CGPDFContentStreamRef myContentStream;

numOfPages = CGPDFDocumentGetNumberOfPages (myDocument); // 1
for (k = 0; k < numOfPages; k++) { // 2
    myPage = CGPDFDocumentGetPage (myDocument, k + 1 ); // 3
    myContentStream = CGPDFContentStreamCreateWithPage (myPage); // 4
    myScanner = CGPDFScannerCreate (myContentStream, myTable, NULL); // 5
    CGPDFScannerScan (myScanner); // 6
    CGPDFPageRelease (myPage); // 7
    CGPDFScannerRelease (myScanner); // 8
    CGPDFContentStreamRelease (myContentStream); // 9
} // 9
CGPDFOperatorTableRelease(myTable); // 10
```





这里是代码的作用：

- 1. 获取您先前打开的文档中的页数。请参阅“打开 PDF 文档”（第 185 页）。
- 2. 检索要扫描的页面。页码从 1 开始。
- 3. 为页面创建内容流。
- 4. 为内容流创建扫描器。您必须传递内容流和您先前创建并设置了回调的运算符表。请参阅“创建并设置运算符表”（第 185 页）。您也可以传递回调所需的任何数据。
- 5. 解析与扫描器关联的内容流，Quartz 每次遇到您提供了回调的运算符时都会调用您的回调。
- 6. 释放页面。
- 7. 释放扫描器。
- 8. 释放内容流。
- 9. 扫描完 PDF 中的所有页面后，释放运算符表。

# PostScript 转换

Preview 应用程序会自动将 PostScript 文件转换为 PDF。Quartz 2D API 提供了可用于在应用程序中执行 PostScript 转换的函数。Quartz 2D PostScript 转换函数在 iOS 中不可用。

按照以下步骤将 PostScript 文档转换为 PDF 文档：

- 1. 编写回调。Quartz 通过回调传达每页进程的状态。
- 2. 填充回调结构。
- 3. 创建 PostScript 转换器对象。
- 4. 为要转换的 PostScript 文件创建数据提供程序对象。
- 5. 为转换生成的 PDF 创建数据消费者对象。
- 6. 执行转换。

以下各节将详细讨论这些步骤。

## 编写回调

回调为 Quartz 向您的应用程序通知转换状态提供了一种方式。如果您的应用程序具有用户界面，您可以使用状态信息向用户提供反馈，如图 15-1 所示。

图 15-1 PostScript 转换应用程序的状态消息

![](img/27813df55b86de1947bd9777af9951a0_188_0.png)

您可以提供回调，以通知您的应用程序 Quartz 2D 正在：

- 开始转换（`CGPSConverterBeginDocumentCallback`）。Quartz 2D 将您提供的数据的通用指针传递给您的回调。
- 结束转换（`CGPSConverterEndDocumentCallback`）。Quartz 2D 将您提供的数据的通用指针以及指示成功（`true`）或失败（`false`）的布尔值传递给您的回调。
- 开始页面（`CGPSConverterBeginPageCallback`）。Quartz 2D 将您提供的数据的通用指针、页码以及当前未使用的 `CFDictionary` 对象传递给您的回调。
- 结束页面（`CGPSConverterEndPageCallback`）。Quartz 2D 将您提供的数据的通用指针以及指示成功（`true`）或失败（`false`）的布尔值传递给您的回调。
- 转换进度（`CGPSConverterProgressCallback`）。此回调在转换过程中定期调用。Quartz 2D 将您提供的数据的通用指针传递给您的回调。
- 发送关于进程的消息（`CGPSConverterMessageCallback`）。在转换过程中可以发送几种类型的消息。最可能的是字体替换消息，以及 PostScript 代码本身生成的任何消息。写入 `stdout` 的任何 PostScript 消息都通过此回调路由——通常这些是调试或状态消息。此外，如果文档格式不正确，还可能有错误消息。

Quartz 2D 将您提供的数据的通用指针以及包含有关转换消息的 `CFString` 对象传递给您的回调。

- 释放 PostScript 转换器对象（`CGPSConverterReleaseInfoCallback`）。如果您提供了数据，可以使用此回调释放通用指针并执行任何其他后处理任务。Quartz 2D 将您提供的数据的通用指针传递给您的回调。

请参阅 `CGPSConverter Reference` 以了解每个回调遵循的原型。

## 填充回调结构

您需要将版本号和创建的回调分配给 `CGPSConverterCallbacks` 数据结构（如清单 15-1 所示）的相应字段。版本为 0。对于未提供回调的字段，请分配 `NULL`。

```
Listing 15-1 The PostScript converter callbacks data structure
struct CGPSConverterCallbacks {
    unsigned int version;
    CGPSConverterBeginDocumentCallback beginDocument;
    CGPSConverterEndDocumentCallback endDocument;
    CGPSConverterBeginPageCallback beginPage;
    CGPSConverterEndPageCallback endPage;
    CGPSConverterProgressCallback noteProgress;
    CGPSConverterMessageCallback noteMessage;
    CGPSConverterReleaseInfoCallback releaseInfo;
};
```

## 创建 PostScript 转换器对象

您调用函数 CGPSConverterCreate 来创建 PostScript 转换器对象。此函数接受三个参数：

- 指向您希望传递给回调的通用数据的指针。如果您不需要提供任何数据，可以提供 NULL。
- 指向已填充的 CGPSConverterCallbacks 数据结构的指针。
- NULL。此字段保留供将来使用。

> **重要：** 虽然 CGPSConverterConvert 函数是线程安全的（它使用锁来防止同一进程中同时进行多个转换），但它相对于资源管理器不是线程安全的。如果您的应用程序在单独的线程上使用资源管理器，您应该使用锁来防止在使用资源管理器期间执行 CGPSConverterConvert，或者您应该在单独的进程中使用 PostScript 转换器执行转换。

## 创建数据提供程序和数据消费者对象

您通过调用函数 CGDataProviderCreateWithURL 创建数据提供程序对象，并提供一个指定要转换的 PostScript 文件地址的 CFURL 对象。

同样，您通过调用函数 CGDataConsumerCreateWithURL 创建数据消费者对象，并提供一个指定转换生成的 PDF 文档地址的 CFURL 对象。

## 执行转换

您调用函数 CGPSConverterConvert 来执行从 PostScript 到 PDF 的实际转换。此函数接受以下参数：

- PostScript 转换器对象。
- 提供 PostScript 数据的数据提供程序对象。
- 用于转换后数据的数据消费者对象。
- NULL。此参数保留供将来使用。

如果转换成功，该函数返回 true。

您可以调用函数 CGPSConverterIsConverting 来检查转换是否仍在进行中。

# 文本

本章介绍 Quartz 提供的基本文本支持，并展示如何在应用程序中使用 Quartz 2D 文本。Quartz 2D 提供了用于绘制以 MacRoman 文本编码编码的文本以及绘制字形的有限低级接口。（有关 Quartz 2D 提供的字体相关 API，请参阅 `CGFont Reference`。）

如果您正在为 iOS 开发文本应用程序，请首先参阅面向 iOS 的文本、Web 和编程指南，该指南描述了 iOS 中的文本支持。特别是，UIKit 提供了实现常见任务的类，使向应用程序添加文本变得容易：

- UILabel 类支持绘制一行或多行静态文本，例如您可能用来标识用户界面其他部分的文本。基础 UILabel 类提供对文本外观的控制，包括是否使用阴影或带高亮绘制。如果需要，您可以通过子类化进一步自定义文本的外观。
- UITextField 类旨在从用户那里收集少量文本，并根据该文本执行某些即时操作（例如搜索操作）。
- UITextView 类支持使用自定义字体、颜色和对齐方式显示文本，并且还支持文本编辑。您通常使用文本视图显示多行文本，例如在显示大型文本文档的正文时。
- UIFont 类提供获取和设置字体信息的接口。
- UIKit 扩展了 NSString 类，以添加在当前图形上下文中测量和绘制字符串的方法。有关更多信息，请参阅 `NSString UIKit Additions Reference`。

如果您正在为需要处理文本的 Mac OS X 开发文本应用程序，请首先参阅 Cocoa 文本系统，该系统在 Cocoa 文本架构指南中有所描述。Cocoa 提供完整的 Unicode 支持、文本输入和编辑、精确的文本布局和排版、字体管理以及许多其他高级文本处理功能。

iOS 3.2 及更高版本和 Mac OS X 均支持 Core Text，这是一种用于布局文本和处理字体的高级低级技术。Core Text 旨在实现高性能和易用性，并允许您将 Unicode 文本直接绘制到图形上下文中。如果您正在编写需要精确控制文本显示方式的应用程序，请参阅 Core Text Programming Guide。

如果您的应用程序只需要 Quartz 2D 在图形上下文中呈现 MacRoman 字形的有限功能，那么请阅读本章。

## Quartz 2D 如何绘制文本

Quartz 2D 使用字体（与字符关联的形状集）来绘制文本。字符抽象地表示概念，例如小写“b”、数字“2”或算术运算符“+”。您在显示设备上永远看不到字符。您在显示设备上看到的是字形，即充当字符视觉表示的路径。一个字形可以表示一个字符，例如



作为小写 "b"；多个字符，例如 "fi" 连字，它是一个表示两个字符的单个字形；或者是一个非打印字符，例如空格字符。Quartz 使用 Apple Type Services (ATS) 框架提供的字体数据来渲染字形。

从字节码（有时称为字符码）到特定字符的映射由文本编码指定。例如，您使用数值字节码 65 来指定使用 ASCII 文本编码编码的字体中的大写 "A"。当您想要打印或显示文本时，通常引用字符而不是字形。

您在用户空间坐标中指定文本的位置。文本矩阵指定从文本空间到用户空间的变换。文本位置存储在文本矩阵的 tx 和 ty 变量中。当您首次创建图形上下文时，它将文本矩阵初始化为单位矩阵；因此，文本空间坐标最初与用户空间坐标相同。

Quartz 在概念上将文本矩阵与当前变换矩阵以及图形状态中的其他参数连接起来，以生成最终的文本渲染矩阵，即实际用于在页面上绘制文本的矩阵。文本矩阵不包括字体大小，字体大小始终以文本空间单位表示。

当 Quartz 绘制文本时，它会从 ATS 字体服务器检索相关字形，并使用图形状态中的当前参数（例如填充颜色（如果文本被填充）和描边颜色）将其绘制。绘图操作后，文本位置保留在用于成像文本的最后一点。

## 控制文本外观

图形状态中适用于绘制路径的一些设置也适用于文本绘制。描边颜色和填充颜色是两个这样的属性。（有关影响文本渲染的其他属性和操作，请参见“路径”（第 43 页）。）

若干文本绘制属性仅适用于文本。您可以使用表 16-1 中列出的 Quartz 函数设置这些属性的值。请注意，函数 CGContextSelectFont 同时设置字体和字体大小。它还设置文本编码。“绘制文本”（第 195 页）讨论了使用 CGContextSelectFont 和 CGContextSetFont 的区别。

### 表 16-1 文本属性及控制它们的函数

| 属性 | 函数 | 说明 |
|---|---|---|
| 字体 | CGContextSetFont<br>CGContextSelectFont | 字体族。 |
| 字体大小 | CGContextSetFontSize | 以文本空间单位表示的大小。 |
| 字符间距 | CGContextSetCharacterSpacing | 字符字形之间的额外空间量（以文本空间单位表示）。 |
| 文本绘制模式 | CGContextSetTextDrawingMode | Quartz 在屏幕上渲染单个字形的方式。有关文本绘制模式列表，请参见表 16-2（第 195 页）。 |
| 文本矩阵 | CGContextSetTextMatrix | 从文本空间到用户空间的变换。 |
| 文本位置 | CGContextSetTextPosition | 绘制文本的位置。 |

文本矩阵是一个变换，其运作方式与当前变换矩阵（CTM）类似，但仅作用于文本。您可以使用任何仿射变换函数对文本矩阵应用变换，以构建所需的复杂变换。绘制文本时，Quartz 将与 CTM 一起使用您提供的文本矩阵。绘制除文本以外的任何内容时，Quartz 使用 CTM 而不使用文本矩阵。

### 表 16-2 文本绘制模式

| 使用此模式 | 当您想要... | 示例 |
|---|---|---|
| kCGTextFill | 对文本执行填充操作。 | 文本 |
| kCGTextStroke | 对文本执行描边操作。 | 文本 |
| kCGTextFillStroke | 对文本执行填充和描边操作。 | 文本 |
| kCGTextInvisible | 获取文本位置以用于测量文本，但不显示文本。请注意，与所有绘制模式一样，文本位置 (x, y) 会被更新。 | |
| kCGTextFillClip | 执行填充操作，然后将文本添加到裁剪区域。 | 文本 |
| kCGTextStrokeClip | 执行描边操作，然后将文本添加到裁剪区域。 | 文本 |
| kCGTextFillStrokeClip | 执行填充和描边操作，然后将文本添加到裁剪区域。 | 文本 |
| kCGTextClip | 将文本添加到裁剪区域，但不绘制文本。 | 文本 |

## 绘制文本

使用 Quartz 2D 绘制文本时，需要执行以下任务：

- 设置字体和字体大小。
- 设置文本绘制模式。
- 根据需要设置其他项目——描边颜色、填充颜色、裁剪区域。
- 如果要转换、旋转或缩放文本空间，请设置文本矩阵。
- 绘制文本。

Quartz 2D 提供两种设置字体和字体大小的方法。您可以调用函数 CGContextSelectFont，也可以调用函数 CGContextSetFont 和 CGContextSetFontSize。如果您的要求简单，可能会希望使用 CGContextSelectFont。如果您的要求更复杂，可以使用替代函数 CGContextSetFont 和 CGContextSetFontSize。但是，您可能希望改用 Cocoa 来设置字体并执行文本绘制，而不是使用 CGContextSetFont 和 CGContextSetFontSize。这是因为 Quartz 在绘制文本方面存在一些限制。下面将详细介绍这两种 Quartz 2D 替代方案。

如果将字体设置为 MacRoman 文本编码对您的应用程序来说已足够，请使用 CGContextSelectFont 函数。然后，在准备好绘制文本时，调用函数 CGContextShowTextAtPoint。函数 CGContextSelectFont 的参数为图形上下文、要设置的字体的 PostScript 名称、字体大小（以用户空间单位表示）以及文本编码。

要将字体设置为 MacRoman 以外的文本编码，可以使用函数 CGContextSetFont 和 CGContextSetFontSize。您必须向函数 CGContextSetFont 提供一个 CGFont 对象。您调用函数 CGFontCreateWithPlatformFont 从 ATS 字体获取 CGFont 对象。在准备好绘制文本时，请使用函数 CGContextShowGlyphsAtPoint 而不是 CGContextShowTextAtPoint。

当您使用 CGContextSetFont 时无法使用 CGContextShowTextAtPoint 的原因是，Quartz 需要一个文本编码来将文本字符串中的字节映射到字体中的字形。默认情况下，文本编码为 kCGEncodingFontSpecific，因此调用 CGContextShowTextAtPoint 时无法保证获得什么。由于除了调用 CGContextSelectFont 之外没有设置文本编码的方法，因此如果您使用 CGContextSetFont 设置字体，则无法使用 CGContextShowTextAtPoint 绘制文本。如果以这种方式设置字体，您还必须准备好使用 Cocoa 或您自己的代码将字符字符串映射到字形，以便随后调用 CGContextShowGlyphsAtPoint。对您来说，直接使用 Cocoa 执行文本绘制，而不使用任何 Quartz 2D 函数可能更简单。

现在您了解了使用 Quartz 绘制文本的一些限制，可以查看一些示例代码，这些代码在使用函数 CGContextSelectFont 设置字体和字体大小时绘制文本。虽然不推荐使用此函数，除非 MacRoman 编码已足够，但它使用起来相当简单。清单 16-1 显示了一个函数——MyDrawText，它绘制图 16-1（第 198 页）中所示的文本。每个带编号的代码行的详细说明出现在清单之后。

### 清单 16-1 绘制文本

```
void MyDrawText (CGContextRef myContext, CGRect contextRect) // 1
{
    float w, h;
    w = contextRect.size.width;
    h = contextRect.size.height;
    CGAffineTransform myTextTransform; // 2
    CGContextSelectFont (myContext, // 3
    "Helvetica-Bold",
    h/10,
    CGContextSetCharacterSpacing (myContext, 10); // 4
    CGContextSetTextDrawingMode (myContext, kCGTextFillStroke); // 5
    CGContextSetRGBFillColor (myContext, 0, 1, 0, .5); // 6
    CGContextSetRGBStrokeColor (myContext, 0, 0, 1, 1); // 7
    myTextTransform = CGAffineTransformMakeRotation (MyRadians (45)); // 8
    CGContextSetTextMatrix (myContext, myTextTransform); // 9
    CGContextShowTextAtPoint (myContext, 40, 0, "Quartz 2D", 9); // 10
}
```

以下是代码的作用：

- 1. 将图形上下文和要绘制的矩形作为参数。
- 2. 声明用于存储仿射变换的空间。
- 3. 将字体设置为 Helvetica，将字体大小设置为页面矩形高度除以 10。字体大小以文本空间单位表示。在此示例中，文本绘制到可调整大小的窗口中。当用户调整窗口大小时，文本也会随之调整大小。编码设置为 kCGEncodingMacRoman，但唯一的其他选择是 kCGEncodingFontSpecific。
- 4. 将字符间距设置为 10 个文本空间单位。只有在希望在一个字形的原点与下一个字形的原点之间的推进量上添加额外空间时，才调用此函数。
- 5. 将文本绘制模式设置为填充和描边。
- 6. 将填充颜色设置为绿色，alpha 值为 .5，以实现半透明填充。请注意，这不是文本特定属性。填充颜色适用于图形状态。
- 7. 将描边颜色设置为不透明蓝色。这是另一个非文本特定属性。
- 8. 创建一个执行 45 度旋转的仿射变换。MyRadians 例程是应用程序定义的便捷函数，用于从弧度计算角度。您需要提供自己的例程来将角度转换为弧度，或者需要用指定弧度的值替换此调用。否则，此代码示例将无法编译。
- 9. 将文本矩阵设置为上一步中创建的变换。
- 10. 绘制文本，传递文本空间中的 x 和 y 坐标以从 (40,0) 开始绘制，传递要绘制的字符数组，以及指定文本数组长度的值。在此示例中，您传递一个 C 样式字符串和值 9 以指定字符数量。





## 图 16-1 使用 Quartz 2D 函数绘制的文本

![](img/27813df55b86de1947bd9777af9951a0_197_0.png)

在 iOS 中，您必须对当前图形上下文应用变换，以便文本的方向如图 16-1（第 198 页）所示。此变换会反转 y 轴，并将原点移动到屏幕底部。清单 16-2 演示了如何在 iOS 视图的 drawRect: 方法中应用此类变换。然后，该方法会调用清单 16-1（第 196 页）中的相同 MyDrawText 方法以实现相同的结果。

## 清单 16-2 在 iOS 应用程序中使用 Quartz 2D 绘制文本

```objectivec
- (void)drawRect:(CGRect)rect
{
    CGContextRef theContext = UIGraphicsGetCurrentContext();
    CGRect viewBounds = self.bounds;

    CGContextTranslateCTM(theContext, 0, viewBounds.size.height);
    CGContextScaleCTM(theContext, 1, -1);

    // Draw the text using the MyDrawText function
    MyDrawText(theContext, viewBounds);
}
```

### 绘制前测量文本

如果文本测量对您的应用程序很重要，可以使用 Quartz 2D 函数进行计算。按照以下步骤测量一行文本的宽度：

- 1. 调用函数 CGContextGetTextPosition 以获取当前文本位置。
- 2. 使用函数 CGContextSetTextDrawingMode 将文本绘制模式设置为 kCGTextInvisible。
- 3. 调用函数 CGContextShowText 在当前文本位置绘制文本。
- 4. 通过调用函数 CGContextGetTextPosition 确定最终文本位置。
- 5. 用结束位置减去起始位置以确定文本的宽度。

## 复制字体变体

字体变体是沿变体轴的一个设置，可让您的应用程序以算法方式生成一系列字体样式。每个变体轴都有：

- 一个名称（例如 ‘wght’），指示该轴代表的字体样式，在字体变体轴字典中使用键 kCGFontVariationAxisName 指定。
- 该轴的一组最大值和最小值，在字体变体轴字典中使用键 kCGFontVariationAxisMinValue 和 kCGFontVariationAxisMaxValue 指定。
- 该轴的默认值，在字体变体轴字典中使用键 kCGFontVariationAxisDefaultValue 指定。

例如，重量轴控制字体重量的可能值——最小值生成该字体最轻的外观，最大值生成最粗的外观。默认值是该字体通常所处的变体轴位置。由于轴由字体设计师创建，字体变体可针对其特定字体进行优化。并非所有字体都有变体。

Quartz 提供了三个函数，可让您使用字体变体：

- CGFontCreateCopyWithVariations，使用变体规范字典创建字体的副本。该函数返回通过将指定的变体规范字典应用于您提供的字体而创建的字体。
- CGFontCopyVariations，返回包含字体变体的字典，如果字体不支持变体，则返回 NULL。
- CGFontCopyVariationAxes，返回变体轴字典数组，如果字体不支持变体，则返回 NULL。

## PostScript 字体

Quartz 提供了几个支持 PostScript 的函数，可让您：

- 获取字体的 PostScript 名称。
- 确定是否可以以 PostScript 格式创建字体的子集。
- 以 PostScript 格式创建字体的子集。
- 创建字体的 PostScript 编码。

# 第 16 章
文本

如果您需要使用 PostScript 字体，请参阅 CGFont 参考，以获取有关 Quartz PostScript 函数的详细信息。

# 术语表

**alpha 值** Quartz 用于确定如何将新绘制的对象合成到现有页面上的图形状态参数。在全强度（alpha = 1.0）下，新绘制的对象是不透明的。在零强度下，新绘制的对象是不可见的（alpha = 0.0）。

**轴向渐变** 沿两个定义端点之间的轴变化的填充。位于垂直于轴的直线上的所有点都具有相同的颜色值。也称为 _线性渐变_。

**位图** 像素的矩形数组（或栅格），每个像素代表图像中的一个点。位图图像也称为 _采样图像_。

**混合模式** 指定 Quartz 如何将前景绘制与背景绘制相结合。

**裁剪区域** 用于在其边界内约束其他对象绘制的路径。

**颜色空间** 一个一维、二维、三维或四维的环境，其组件（或通道）表示强度值。例如，RGB 空间是一个三维颜色空间，其刺激为构成给定颜色的红、绿和蓝强度；红、绿和蓝是颜色通道。

**串联** 通过将两个矩阵相乘来组合它们的操作。

**当前图形状态** 决定 Quartz 在绘制时如何呈现结果的参数值。

**当前点** Quartz 在绘制路径时使用的最后一个位置。

**当前变换矩阵** Quartz 用于将点从一个坐标空间映射到另一个坐标空间的仿射变换。

**设备颜色空间** 与特定设备的颜色表示系统相关联的颜色空间。这种类型的颜色空间不适合在不同设备之间交换颜色数据。

**设备无关颜色空间** 一种在设备之间可移植的颜色表示，用于将一个设备的原生颜色空间的颜色数据交换到另一个设备的原生颜色空间。在设备无关颜色空间中的颜色在不同设备上显示时看起来相同，具体取决于设备的功能。

**奇偶规则** 一种确定何时绘制像素的填充规则。结果不取决于绘制路径段的方向。与 **非零绕数规则** 比较。

**填充** 绘制路径内区域的操作。

**通用颜色空间** Mac OS X 自动选择的设备无关颜色空间，以便为绘制目标生成最佳颜色。

**渐变** 从一种颜色变化到另一种颜色的填充。另请参阅 **轴向渐变** 和 **径向渐变**。

**图形上下文** 一个不透明数据类型（`CGContextRef`），封装了 Quartz 用于将图像绘制到输出设备（例如 PDF 文件、位图或显示器上的窗口）的信息。图形上下文内部的信息包括图形绘制参数和页面上油漆的设备特定表示。

**恒等变换** 应用于输入坐标时始终返回输入坐标的仿射变换。

**图像掩码** 指定要绘制的区域但不指定颜色的位图。图像掩码像模板一样，用于指定在页面上放置颜色的位置。

**反演** 从变换后的坐标生成原始坐标的操作。

**图层上下文** 专为最佳性能设计的离屏绘制目标（CGLayerRef）。与位图图形上下文相比，图层上下文是离屏绘制的更好选择。

**线帽** Quartz 用于绘制线条端点的样式——平头、圆头或投射方形。

**线条虚线模式** 用于绘制虚线的重复线段和空格系列。

**线条连接** Quartz 用于绘制连接线段之间连接处的样式——斜接、圆角或斜角。

**线宽** 线条的总宽度，以用户空间单位表示。

**线性渐变** 另请参阅轴向渐变。

**非零绕数规则** 一种确定何时绘制像素的填充规则。结果取决于绘制路径段的方向。与奇偶规则比较。

**页面** Quartz 绘制的虚拟画布。

**画家模型** 一种绘图模型，其中每个连续的绘图操作将一层油漆应用到页面上。

**路径** Quartz 作为一个单元绘制的一个或多个形状（称为子路径）。子路径可以由直线、曲线或两者组成。它可以是开放的或封闭的。

**图案** Quartz 可以重复绘制到图形上下文的一系列绘图操作。

**图案空间** 一个抽象空间，在创建图案时，通过您指定的变换矩阵（图案矩阵）映射到默认用户空间。图案空间与您的用户空间分离。未变换的图案空间映射到基础（未变换）用户空间，无论当前变换矩阵的状态如何。

**预乘 alpha** 其组件已乘以 alpha 值的源颜色。预乘通过消除每个颜色组件的额外乘法操作来加快图像渲染速度。另请参阅 alpha 值。

**径向渐变** 沿两个定义端点（通常都是圆）之间的轴径向变化的填充。如果点位于其圆心在轴上的圆的圆周上，则这些点共享相同的颜色值。渐变的圆形部分的半径由端圆的半径定义；每个中间圆的半径从一端线性变化到另一端。

**渲染意图** 指定 Quartz 如何将源颜色空间中的颜色映射到图形上下文目标颜色空间色域内的颜色。

**旋转** 将坐标空间移动指定角度的操作。

**缩放** 通过指定的 x 和 y 因子更改坐标空间比例的操作，实际上是拉伸或收缩坐标。x 和 y 因子的大小决定新坐标是比原始坐标大还是小。负因子会翻转相应的轴。

**阴影** 在图形对象下方并偏移绘制的图像，使阴影模拟投射到图形对象上的光源效果。

**描边** 绘制跨越路径的线条的操作。

**平铺** 将图案单元渲染到页面一部分的过程。Quartz 有三种平铺选项——无畸变、恒定间距且畸变最小，以及恒定间距。

**平移** 将坐标空间的原点移动 x 和 y 轴指定的单位数的操作。

**透明图层** Quartz 在应用阴影等效果时将其视为单个对象的两个或多个对象的合成。

**用户空间** 使用 Quartz 2D 绘图时使用的设备无关坐标系统。





# 文档修订历史

| 日期 | 备注 |
| --- | --- |
| 2010-11-19 | 已针对 Mac OS X 10.6 和 iOS 4.2 进行更新。 |
| 2010-06-25 | 进行了小幅澄清和编辑。 |
| 2009-05-18 | 更新了文本示例中的字体名称，以反映 iOS 和 Mac OS X 上均可用的字体。 |
| 2008-06-04 | 已针对 iOS SDK 进行更新。 |
| | 向“位图图像信息”（第 136 页）添加了关于图像格式的信息。 |
| | 更正了拼写错误。 |
| 2007-12-11 | 修订了文本章节并添加了术语表。 |
| | 添加了创建字典并向其中添加元数据的代码。参见清单 13-4（第 178 页）。 |
| 2007-07-02 | 已针对 Mac OS X v10.5 进行更新。 |
| | 将“渐色”章节重命名为“渐变”并对其进行修订，以包含有关使用 CGGradientRef 不透明数据类型的信息。 |
| | 在“Quartz 2D 中的数据管理”（第 129 页）中添加了指向 Image I/O 编程指南的链接和相关信息。 |
| | 使用最新的相关文档更新了简介，并添加了对修订后的“渐变”（第 105 页）章节的描述。 |
| | 修订了“Quartz 2D 不透明数据类型”（第 22 页）以包含 CGGradientRef，并提供了指向 CGImageSourceRef 和 CGImageDestinationRef 不透明数据类型信息的链接，这些类型属于 Image I/O 框架。 |
| | 使用其他像素格式更新了表 2-1（第 39 页）。 |
| 2007-01-08 | 修复了许多小的技术问题。 |
| | 改进了“渐变”（第 105 页）第一段的措辞。 |
| | 更正了表 2-1（第 39 页）中浮点灰度信息。 |
| | 更正了清单 14-5（第 186 页）中的声明。 |
| 2006-10-03 | 进行了小的技术改进。 |
| | 为表 2-1（第 39 页）中列出的常量添加了指向参考文档的交叉引用。 |
| | 删除了关于使用 CGGLContextRef 对象的信息，因为使用图形上下文进行 OpenGL 渲染不可靠且不推荐。 |
| | 向“创建 PostScript 转换器对象”（第 191 页）添加了线程安全信息。 |
| 2006-07-24 | 进行了小的技术改进。 |
| | 更改了清单 2-6（第 38 页），使其能正确释放位图数据。 |
| | 为“从较大图像的一部分创建图像”（第 140 页）和“从位图图形上下文创建图像”（第 142 页）添加了交叉引用，这些引用链接到创建图形上下文的示例。 |
| 2006-06-28 | 进行了小幅更改以澄清一些概念。 |
| | 修订了图 12-2（第 164 页）及其描述文本。 |
| | 修订了图 1-2（第 21 页）及其描述文本。 |
| | 修订了“Quartz 2D 的 Python 绑定”（第 $@ 页）中的信息。 |
| | 为“Quartz 2D 中的数据管理”（第 129 页）中讨论的函数和方法提供了超链接。 |
| | 更正了清单 2-2（第 32 页）中的印刷错误。 |
| 2006-02-07 | 更正了印刷错误。 |
| 2006-01-10 | 进行了小的印刷和技术更正。 |
| 2005-11-09 | 更正了若干技术、印刷和格式错误。 |
| | 对清单 12-1（第 168 页）中的代码进行了更改。 |
| | 修订了“变换”（第 75 页）中的介绍性段落。 |
| | 修订了“Quartz 2D 如何绘制文本”（第 193 页）中的若干句子。 |
| 2005-07-07 | 更正了拼写错误，并添加了关于 Quartz OpenGL 图形上下文的澄清。 |
| 2005-06-04 | 修复了拼写错误并添加了 Python 脚本名称。 |
| 2005-04-29 | 已针对 Mac OS X v10.4 进行更新。 |
| | 将标题从“使用 Quartz 2D 绘图”更改为使其与类似文档的标题更加一致。 |
| | 修订了简介以反映新内容。 |
| | 简化了图 3-1（第 43 页）中的代码。 |
| | 修订了“颜色和颜色空间”（第 67 页）、“变换”（第 75 页）、“位图图像和图像掩码”（第 135 页）和“PDF 文档解析”（第 181 页）的介绍。 |
| | 对“使用图层绘制旗帜的代码”（第 168 页）中的代码进行了更改，以便使用大小更合适的图层；用 CGContextDrawLayerAtPoint 替换了函数 CGContextDrawLayerInRect。 |
| | 修订了“设置混合模式”（第 55 页）部分；添加了显示使用混合模式生成的实际输出的图形。 |
| | 修订了“将混合模式与图像一起使用”（第 151 页）部分，并用使用不同混合模式绘制图像的更好示例替换了图形。 |
| | 在“Quartz 2D 概述”（第 19 页）的开头段落中添加了关于 Core Image 和 Core Video 的信息。 |
| | 在“绘图目标：图形上下文”（第 20 页）部分引入了 CGLayer 对象的概念。 |
| | 将新的 Tiger 不透明对象添加到了“Quartz 2D 不透明数据类型”（第 22 页）。 |
| | 将混合模式添加到了“图形状态”（第 23 页）。向“路径”（第 43 页）和“位图图像和图像掩码”（第 135 页）添加了关于使用混合模式的信息。 |
| | 修订了“图形上下文”（第 29 页）以展示如何使用 HIView。还在许多部分添加了新图形，并提供了 HIView 坐标与 Quartz 坐标相比的信息。 |
| | 添加了表 2-1（第 39 页）以显示支持的颜色空间和像素格式。 |
| | 替换了图 2-4（第 41 页）以显示别名和抗锯齿绘图及文本的放大图。 |
| | 添加了“椭圆”（第 49 页），并修订了“绘制路径”（第 51 页）和“裁剪到路径”（第 64 页）的讨论，以反映新的 Tiger 内容。 |
| | 在整本书中将“剪切区域”更改为“裁剪区域”。 |
| | 修订了“创建颜色空间”（第 69 页）的信息以反映 Tiger 内容。 |
| | 添加了“求解仿射变换”（第 81 页）和“获取用户到设备空间变换”（第 82 页）。 |
| | 修订了原名为“数据提供者和数据消费者”的章节，使其包含有关图像源和图像目标的信息，以及如何在 Quartz 2D 和 Core Image 之间移动数据。将章节重命名为“Quartz 2D 中的数据管理”（第 129 页）以反映修订后的内容。 |
| | 将“位图图像”章节重命名为“位图图像和图像掩码”（第 135 页），并大幅修订了内容以反映有关图像源、新图像创建函数、图像掩码函数以及使用混合模式合成图像的信息。 |
| | 添加了“Core Graphics 图层绘图”（第 163 页）章节。 |
| | 添加了“PDF 文档解析”（第 181 页）章节，其中包含旧 PDF 文档章节中的一些材料，以及关于扫描仪和内容流的新材料。 |
| | 向文本章节添加了“复制字体变体”（第 199 页）和“PostScript 字体”（第 199 页）。 |
| 2004-06-28 | 已针对 Mac OS X v10.3 进行修订。 |
| 2001-07-01 | 首个版本。 |

