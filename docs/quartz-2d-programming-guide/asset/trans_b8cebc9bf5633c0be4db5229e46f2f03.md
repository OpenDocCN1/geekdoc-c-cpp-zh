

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

