

```
false,
false);
```

## 使用 CGShading 对象绘制径向渐变

调用函数 CGContextDrawShading 使用 CGShading 对象中指定的颜色渐变填充当前上下文。

```
CGContextDrawShading (myContext, shading);
```

请注意，无论渐变是轴向还是径向，都使用同一个函数来绘制渐变。

## 释放对象

当不再需要 CGShading 对象时，调用函数 CGShadingRelease。你还需要释放 CGColorSpace 对象和 CGFunction 对象，如清单 8-14 所示。

### 清单 8-14 释放对象的代码

```
CGShadingRelease (myShading);
CGColorSpaceRelease (colorspace);
CGFunctionRelease (myFunctionObject);
```

## 使用 CGShading 对象绘制径向渐变的完整例程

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

## 透明度图层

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

