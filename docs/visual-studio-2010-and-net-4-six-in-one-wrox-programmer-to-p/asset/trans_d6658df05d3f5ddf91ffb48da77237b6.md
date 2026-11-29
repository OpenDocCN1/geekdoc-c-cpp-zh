

表 14-9（续）

| 注释类型 | 描述 |
|---|---|
| LineAnnotation | 这表示一个行注释。可以使用 StartCap 和 EndCap 属性设置行两端的端点样式。 |
| HorizontalLineAnnotation | 这表示一个水平行注释，并派生自 LineAnnotation。 |
| VerticalLineAnnotation | 这表示一个垂直行注释，并派生自 LineAnnotation。 |
| TextAnnotation | 这表示一个文本注释。使用 Text 属性定义要在注释中显示的文本。可以使用数据点值标记，例如 #VALX、#VAL、#TOTAL 等。（清单 14-10 和相关注释对其进行了处理。）IsMultiline 属性可以获取或设置指示注释文本是否为多行的标志。 |
| RectangleAnnotation | 这表示一个带文本的矩形注释，并派生自 TextAnnotation。它允许将文本封装在矩形中，并提供大约十几个属性来自定义矩形边框和填充区域。 |
| EllipseAnnotation | 这表示一个带文本的椭圆注释，并派生自 TextAnnotation。它允许将文本封装在椭圆中，并提供大约十几个属性来自定义椭圆边框和填充区域。 |
| ArrowAnnotation | 这表示一个箭头注释。箭头注释可用于连接图表上的点，或突出显示单个图表区域。可以分别使用 ArrowStyle 和 ArrowSize 属性定义箭头的样式和大小。 |
| Border3DAnnotation | 这表示一个带有三维边框的注释，并派生自 RectangleAnnotation。使用 BorderSkin 复合属性设置边框的属性。 |
| CalloutAnnotation | 这表示一个带文本的引出线注释，并派生自 TextAnnotation。可以分别使用 CalloutAnchorCap 和 CalloutStyle 属性设置引出线锚点端帽样式和注释引出线样式。 |
| PolylineAnnotation | 这表示一个多段线注释。可以使用 StartCap 和 EndCap 属性设置多段线两端的端点样式。有两个属性用于设置多段线注释的路径点。GraphicsPath 仅可在运行时使用，GraphicsPathPoints 仅可在设计时使用。 |
| PolygonAnnotation | 这表示一个多边形注释，并派生自 PolylineAnnotation。可以使用标准属性设置多边形的填充区域。 |
| ImageAnnotation | 这表示一个图像注释。Image 属性指定要使用的图像名称。ImageWrapMode 设置图像的绘制模式。可以使用 ImageTransparentColor 属性定义一种颜色，在绘制图像时该颜色将被替换为透明颜色。 |
| AnnotationGroup | 这表示一组注释，并实现了组合设计模式。将嵌套装饰添加到 Annotations 集合属性中。 |

图 14-47 显示了一个带有少量注释的简单图表。

![](img/82380937858cf194794c233587bd3c1e_676_0.png)

图 14-47：装饰有注释的图表

此图中有四个注释。图表区域中有一个包含“Does not tell...”文本的 RectangleAnnotation。其他三个注释锚定到数据点。Visual Basic 数据点包含一个 CalloutAnnotation，而 F# 数据点包含两个——一个 ArrowAnnotation 和一个 TextAnnotation。

## 固定注释

注释可以属于图表区域，或锚定到一个数据点。在指定注释的位置和大小时，有两种方法使用轴值：

- 将 AxisX、AxisY 或这两个注释属性设置为 ChartArea 对象的 AxisX 和 AxisY 属性值。
- 使用 AnchorDataPoint 属性将注释锚定到数据点。在此情况下，其定位会自动计算。在设计时，属性网格允许你从已添加到图表系列的数据点中进行选择。

表 14-10 描述了一组以 Anchor 开头的属性，用于定义注释应如何锚定。

表 14-10：锚定属性

| 属性 | 描述 |
| :--- | :--- |
| AnchorAlignment | 获取或设置注释相对于锚点的对齐方式。注释必须通过使用 AnchorDataPoint 属性，或通过设置 AnchorX 和 AnchorY 属性来锚定。其 X 和 Y 属性必须设置为 NaN（设计模式下为 NotSet）。 |
| AnchorDataPoint | 获取或设置注释锚定到的数据点。注释锚定到指定数据点的 X 和 Y 值，并自动使用与数据点相同的轴坐标。要使注释相对于锚点自动定位，请确保其 X 和 Y 属性设置为 NaN。AnchorAlignment 属性可用于更改注释相对于锚点的自动位置对齐。AnchorOffsetX 和 AnchorOffsetY 属性可用于添加额外间距。使用此属性时，请确保 AnchorX 和 AnchorY 属性设置为 Double.NaN，因为它们优先级更高。将此值设置为 null 引用（Visual Basic 中为 Nothing）以禁用注释对数据点的锚定。 |
| AnchorOffsetX | 获取或设置注释 X 位置相对于锚点的偏移量。 |
| AnchorOffsetY | 获取或设置注释 Y 位置相对于锚点的偏移量。 |
| AnchorX | 获取或设置注释锚定到的 X 坐标。要使注释相对于锚点自动定位，请确保其 x 属性设置为 NaN。AnchorAlignment 属性可用于更改注释相对于锚点的自动位置对齐。AnchorOffsetX 和 AnchorOffsetY 属性可用于添加额外间距。将此值设置为 NaN 以禁用注释对该值的锚定。 |
| | 此属性的优先级高于 AnchorDataPoint 属性。 |
| AnchorY | 获取或设置注释锚定到的 Y 坐标。 |

## 移动注释

默认情况下，注释固定在图表区域。由于它们使用相对坐标系，因此可以调整图表大小，注释也会随之调整大小，同时保持其相对位置。

使用少量属性，可以允许用户使用鼠标选择、调整大小和移动注释。这是一个很棒的功能，因为你可以创建允许在运行时向图表中添加和放置注释的应用程序。

图 14-48 显示了图 14-47 中的 RectangleAnnotation 如何被选择、调整大小和移动。

![](img/82380937858cf194794c233587bd3c1e_678_0.png)

图 14-48：注释可以被选择、调整大小和移动

在图 14-48 中，可以看到锚点可以与注释分开移动。用户完成注释移动后，可以编写代码查询表 14-9 中的锚定属性，并保存设计。

表 14-11 描述了影响用户在运行时如何与注释交互的属性。

表 14-11：锚定属性

| 属性 | 描述 |
| :--- | :--- |
| AllowAnchorMoving | 指定是否允许最终用户使用鼠标移动注释锚点。 |
| AllowMoving | 指定是否允许最终用户使用鼠标移动注释。 |
| AllowPathEditing | 指定是否允许最终用户使用鼠标移动多边形注释的点。 |
| AllowResizing | 指定是否允许最终用户使用鼠标调整注释大小。 |
| AllowSelecting | 指定是否允许最终用户使用鼠标选择注释。 |
| AllowTextEditing | 指定当最终用户双击文本时，是否可以编辑注释中的文本。 |

如果计划调整注释大小或编辑多段线路径，还必须将 AllowSelecting 设置为 true。

