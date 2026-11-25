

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

## 第 6 章
### 图案

## 第 6 章
### 图案

## 阴影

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

