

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

