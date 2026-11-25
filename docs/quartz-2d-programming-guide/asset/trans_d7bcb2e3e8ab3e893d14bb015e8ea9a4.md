

## 第 9 章

### 透明图层

- 5. 接下来的六行代码设置填充颜色并填充图 9-3（第 127 页）中显示的三个矩形。请使用您自己的绘图代码替换这些行。
- 6. 表示透明图层的结束，并指示 Quartz 将结果合成到上下文中。

## Quartz 2D 中的数据管理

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

### 将数据移入 Quartz 2D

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

### 将数据移出 Quartz 2D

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

### 在 Mac OS X 中在 Quartz 2D 和 Core Image 之间移动数据

Core Image 框架是 Mac OS X 中提供的一种 Objective-C API，支持图像处理。Core Image 让您可以访问用于视频和静态图像的内置图像滤镜，并为自定义滤镜和近实时处理提供支持。您可以将 Core Image 滤镜应用于 Quartz 2D 图像。例如，您可以使用 Core Image 来校正颜色、扭曲图像几何形状、模糊或锐化图像，并创建一个

