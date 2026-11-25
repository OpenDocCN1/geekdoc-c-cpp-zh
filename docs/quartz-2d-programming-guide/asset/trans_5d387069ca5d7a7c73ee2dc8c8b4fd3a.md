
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
