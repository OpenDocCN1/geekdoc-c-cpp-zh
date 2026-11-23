

- 12. 现在在地球/天空交界处画一条更粗的线。在绘制线条之前更改 markerPaint 对象的描边粗细（然后将其设置回之前的值）。

```java
markerPaint.setStrokeWidth(2);
canvas.drawLine(center.x - radius / 2,
                (float) justTilt,
                center.x + radius / 2,
                (float) justTilt,
                markerPaint);
markerPaint.setStrokeWidth(1);
```

- 13. 为了更轻松地读取精确的横滚角，你应该画一个箭头并显示一个显示数值的文本字符串。

创建一个新的 Path，并使用 moveTo/lineTo 方法构建一个指向正上方的开放箭头。绘制路径和一个显示当前横滚角的文本字符串。

```java
// Draw the arrow
Path rollArrow = new Path();
rollArrow.lineTo(center.x - 3, (int)innerBoundingBox.top + 14);
rollArrow.lineTo(center.x, (int)innerBoundingBox.top + 10);
rollArrow.moveTo(center.x + 3, innerBoundingBox.top + 14);
rollArrow.lineTo(center.x, innerBoundingBox.top + 10);
canvas.drawPath(rollArrow, markerPaint);
// Draw the string
String rollText = String.valueOf(rollDegree);
double rollTextWidth = textPaint.measureText(rollText);
canvas.drawText(rollText,
                (float)(center.x - rollTextWidth / 2),
                (float)(innerBoundingBox.top + textHeight + 2),
                textPaint);
```

- 14. 将画布旋转回正立位置，以便你可以绘制其余的表面标记。

```java
canvas.restore();
```

- 15. 通过每次旋转画布 10 度来绘制横滚表盘标记，每次绘制一个标记或一个数值。当你完成表面绘制后，将画布恢复到正立位置。

```java
canvas.save();
canvas.rotate(180, center.x, center.y);
for (int i = -180; i < 180; i += 10)
{
    // Show a numeric value every 30 degrees
    if (i % 30 == 0)
    {
        String rollString = String.valueOf(i-1);
        float rollStringWidth = textPaint.measureText(rollString);
        PointF rollStringCenter = new PointF(center.x-rollStringWidth/2,
                                             innerBoundingBox.top+textHeight);
        canvas.drawText(rollString,
                        rollStringCenter.x, rollStringCenter.y,
                        textPaint);
    }
    // Otherwise draw a marker line
    else {
        canvas.drawLine(center.x, (int)innerBoundingBox.top,
                        center.x, (int)innerBoundingBox.top + 5,
                        markerPaint);
    }
    canvas.rotate(10, center.x, center.y);
}
canvas.restore();
```

## 16. 创建表面的最后一步是在外边缘绘制航向标记。

```java
canvas.save();
canvas.rotate(-1*(bearing), px, py);
double increment = 22.5;
for (double i = 0; i < 360; i += increment) {
    CompassDirection cd = CompassDirection.values()[(int)(i / 22.5)];
    String headString = cd.toString();
    float headStringWidth = textPaint.measureText(headString);
    PointF headStringCenter =
        new PointF(center.x - headStringWidth / 2,
                   boundingBox.top + 1 + textHeight);
    if (i % increment == 0) {
        canvas.drawText(headString,
                        headStringCenter.x, headStringCenter.y,
                        textPaint);
    } else {
        canvas.drawLine(center.x, (int)boundingBox.top,
                        center.x, (int)boundingBox.top + 3,
                        markerPaint);
    }
    canvas.rotate((int)increment, center.x, center.y);
}
canvas.restore();
```

## 17. 表面完成后，你可以添加一些收尾工作。

首先在顶部添加一个“玻璃穹顶”，以营造表盘的错觉。使用你之前构建的径向渐变数组，创建一个新的 Shader 和 Paint 对象。使用它们在内部表面上绘制一个圆，使其看起来像是被玻璃覆盖。

```java
RadialGradient glassShader =
    new RadialGradient(px, py, (int)innerRadius,
                       glassGradientColors,
                       glassGradientPositions,
                       Shader.TileMode.CLAMP);
Paint glassPaint =
    new Paint();
glassPaint.setShader(glassShader);
canvas.drawOval(innerBoundingBox, glassPaint);
```

- 18. 剩下的就是再画两个圆，作为内外表面边界的干净边框。然后将画布恢复到正立位置，并完成 onDraw 方法。

```java
// Draw the outer ring
canvas.drawOval(boundingBox, circlePaint);
// Draw the inner ring
circlePaint.setStrokeWidth(2);
canvas.drawOval(innerBoundingBox, circlePaint);
canvas.restore();
}
```

本示例中的所有代码片段均属于第 15 章人工地平线项目，可在 Wrox.com 下载。

## 让地图叠加层活起来

在第 8 章中，你学习了如何使用 Overlays 为 Map Views 添加注释层。用于注释 Map View Overlays 的 Canvas 类与用于绘制新 View 控件的类相同。因此，本节中迄今描述的所有高级功能都可用于增强 map Overlays。

这意味着你可以使用 Android 图形框架中的任何绘制方法、透明度、Shaders、Color Masks 和 Filter Effects 来创建丰富的 Overlays。

Map Views 中的触摸屏交互由每个 Overlay 单独处理。要在 Overlay 中处理地图点按，请重写 onTap 事件。

## 清单 15-22：处理 Map View Overlay 触摸事件

```java
@Override
public boolean onTap(GeoPoint point, MapView map) {
    // Get the projection to convert to and from screen coordinates
    Projection projection = map.getProjection();
    // Return true if we handled this onTap()
    return ... true if test passed ... ;
}
```

可以使用 MapView 获取点按时地图的 Projection。通过将其与 GeoPoint 参数结合使用，你可以确定按下的现实世界经纬度在屏幕上的位置。

如果 Overlay 派生类的 onTap 方法已处理点按，则应返回 true（否则返回 false）。如果分配给 Map View 的没有任何 Overlay 返回 true，则点按事件将由 Map View 本身处理，或者如果失败，则由 Activity 处理。

## 介绍 Surface View

在正常情况下，你的应用程序的所有 Views 都在同一 GUI 线程上绘制。此主应用程序线程也用于所有用户交互（例如按钮单击或文本输入）。

在第 9 章中，你学习了如何将阻塞进程移至后台线程。不幸的是，你无法对 View 的 onDraw 方法这样做，因为从后台线程修改 GUI 元素被明确禁止。

当你需要快速更新 View 的 UI，或渲染代码阻塞 GUI 线程时间过长时，SurfaceView 类就是答案。Surface View 包装的是 Surface 对象，而不是 Canvas。这一点很重要，因为 Surfaces 可以从后台线程进行绘制。这对于资源密集型操作，或需要快速更新或高帧率的情况特别有用，例如使用 3D 图形、创建游戏或实时预览相机（如第 11 章所示）。

独立于 GUI 线程绘制的能力需要以额外的内存消耗为代价，因此，虽然这是创建自定义 Views 的一种有用——有时是必要——的方法，但应谨慎使用 Surface Views。

## 何时应该使用 Surface View？

Surface View 的使用方式与任何 View 派生类完全相同。你可以像对待任何其他 View 一样对其应用动画并将其放置在布局中。

Surface View 封装的 Surface 支持绘制，可以使用本章前面描述的大多数标准 Canvas 方法，还支持完整的 OpenGL ES 库。

使用 OpenGL，你可以将任何受支持的 2D 或 3D 对象绘制到 Surface 上，依靠硬件加速（如果可用）与在 2D 画布上模拟相同效果相比，可显著提高性能。

Surface Views 特别适用于显示动态 3D 图像，例如交互式游戏中提供沉浸式体验的图像。它们也是显示实时相机预览的最佳选择。

## 创建新的 Surface View

要创建新的 Surface View，请创建一个扩展 SurfaceView 并实现 SurfaceHolder.Callback 的新类。

当底层 Surface 被创建、销毁或修改时，SurfaceHolder 回调会通知 View。它会传递一个对包含有效 Surface 的 SurfaceHolder 对象的引用。

典型的 Surface View 设计模式包括一个 Thread 派生类，它接受对当前 SurfaceHolder 的引用并独立更新它。

清单 15-23 显示了一个使用 Canvas 进行绘制的 Surface View 实现。在 Surface View 控件中创建了一个新的 Thread 派生类，所有 UI 更新都在该新类中处理。

