

## 用渐变和图像绘制区域

渐变画笔通过沿称为渐变轴的线连续混合颜色来创建有趣的绘制效果。使用渐变画笔可以使形状和控件具有三维感，并可营造光影效果。您使用 GradientStop 对象指定渐变的颜色及其沿渐变轴的位置。LinearGradientBrush 使用默认渐变轴，该轴沿从左上到右下的对角线运行。RadialGradientBrush 使用从对象中心向外延伸的轴。

**3D 注释** 在呈现对象时，可以更改边界框的坐标系统，以修改对象的 MappingMode 属性。

## 线性渐变

图 18-16 包含创建 LinearGradientBrush 的代码，该画笔用于绘制 Ellipse。在 XAML 代码和 C# 代码中，您都可以看到已声明起点和终点。默认情况下，对象边界框（围绕对象的虚拟框）的左上角和右下角分别定义为 0,0 和 1,1。您可以为起点和终点中的一个或两个使用分数值来绘制对象的一部分。在图 18-16 的代码中，完整对象已被绘制。图 18-17 显示输出。

| XAML 代码 | C# 代码 |
| :--- | :--- |
| <Ellipse
    Name="anEllipse"
    Height="200"
    Width="200">
    <Ellipse.Fill>
    <LinearGradientBrush
        StartPoint="0,0"
        EndPoint="1,1">
        <GradientStop
            Color="Black"
            Offset="0.0" />
        <GradientStop
            Color="White"
            Offset="0.33" />
        <GradientStop
            Color="Black"
            Offset="0.67" />
    </LinearGradientBrush>
    </Ellipse.Fill>
</Ellipse> | Ellipse anEllipse =
    new Ellipse ();
anEllipse.Height = 200;
anEllipse.Width = 200;
LinearGradientBrush aBrush = new
    LinearGradientBrush ();
aBrush.StartPoint = new Point(0,0);
aBrush.EndPoint = new Point(1,1);
aBrush.GradientStops.Add(
    new GradientStop(Colors.Black, 0.0));
aBrush.GradientStops.Add(
    new GradientStop(Colors.White, 0.33));
aBrush.GradientStops.Add(
    new GradientStop(Colors.Black, 0.67));
anEllipse.Fill = aBrush; |

图 18-16 创建图 18-17 中输出的代码

![](img/eb7f478c8faf5839c481ed4df6f56c8b_844_0.png)

**图 18-17** 由图 18-16 中的代码创建的图形

使用渐变画笔时，您定义 GradientStop，它们提供关于一种颜色变为另一种颜色的点的信息。您为每个 GradientStop 提供一种颜色和一个偏移量。Offset 属性是一个 double，范围可从 0.0 到 1.0；换句话说，它表示已绘制区域的百分比。绘制区域中每个点的颜色会逐渐从指定的较低偏移量颜色变为指定的较高偏移量颜色。图 18-18 显示图 18-17 输出中渐变停止点的位置。渐变轴是一条穿过图形的对角线。停止点位于 0.0、0.33 和 0.67 处。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_844_1.png)

**图 18-18** 渐变停止点分析

第一个渐变停止点在偏移量 0.0 处指定颜色 Black。第二个渐变停止点在偏移量 0.33 处指定颜色 White。当您的视线沿渐变轴从左向右移动时，这两个停止点之间的点会逐渐从 Black 变为 White。第三个渐变停止点在偏移量 0.67 处指定颜色 Black。第二个和第三个渐变停止点之间的点会逐渐从 White 变回 Black。因为未指定大于 0.67 的偏移量值，因此图形从停止点 0.67 到位置 1.0 保持 Black。

## 更改渐变轴

当使用不是从左上到右下对角线的渐变画笔时，您可以更改渐变轴。例如，您可以通过更改画笔的起点和终点来使轴变为垂直或水平。默认情况下，线性渐变画笔的 StartPoint 为 0,0，EndPoint 为 1,1。图 18-19 显示如何通过将画笔的 StartPoint 指定为 0,0.5 且 EndPoint 指定为 1,0.5 来创建水平渐变。换句话说，起始轴和结束轴的 y 值位于绘制区域的中间位置。图 18-20 显示了除了 LinearGradientBrush 的起点和终点外，与图 18-16 中未做任何更改时的结果。使用水平渐变时，阴影从穿过填充区域的虚拟水平线发散。换句话说，从图像左到右的每个点上，水平线上方和下方的颜色相同。水平渐变的效果是产生一系列垂直线，每条线的颜色略有不同。

| XAML 代码 | C# 代码 |
|---|---|
| `<LinearGradientBrush StartPoint="0, 0.5" EndPoint="1, 0.5" >` | `LinearGradientBrush aHorizontalGradient = new LinearGradientBrush(); aHorizontalGradient.StartPoint = new Point(0, 0.5); aHorizontalGradient.EndPoint = new Point(1, 0.5);` |

图 18-19 设置起点和终点以创建水平渐变

> 您可以将 LinearGradientBrush 的起点和终点定义为大于 1 或小于 0，以实现有趣的效果。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_845_0.png)

图 18-20 将图 18-16 中的代码修改为 LinearGradientBrush 起点和终点的新值时的输出

## 径向渐变

RadialGradientBrush 的轴是一个圆；其颜色从原点向外辐射。
图 18-21 包含创建使用 RadialGradientBrush 绘制的 Rectangle 的代码。
原点设置为 0,0.5，Black 和 White 停止点的设置与 LinearGradientBrush 示例中的相同。图 18-22 显示结果。

| XAML 代码： | C# 代码 |
| :--- | :--- |
| <Rectangle
    Name="aRectangle"
    Width="200"
    Height="200" >
    <Rectangle.Fill>
        <RadialGradientBrush
            GradientOrigin="0,0.5"
            Center="0.5,0.5"
            RadiusX="1"
            RadiusY="1">
            <GradientStop
                Color="Black"
                Offset="0" />
            <GradientStop
                Color="White"
                Offset="0.33" />
            <GradientStop
                Color="Black"
                Offset="0.67" />
        </RadialGradientBrush>
    </Rectangle.Fill>
</Rectangle> | Rectangle aRectangle = new Rectangle();
aRectangle.Width = 200;
aRectangle.Height = 200;
RadialGradientBrush aRadialGradientBrush =
    new RadialGradientBrush();
aRadialGradientBrush.GradientOrigin =
    new Point(0, 0.5);
aRadialGradientBrush.Center =
    new Point(0.5, 0.5);
aRadialGradientBrush.RadiusX = 1;
aRadialGradientBrush.RadiusY = 1;
aRadialGradientBrush.GradientStops.Add(new
    GradientStop(Colors.Black, 0.0));
aRadialGradientBrush.GradientStops.Add(new
    GradientStop(Colors.White, 0.33));
aRadialGradientBrush.GradientStops.Add(new
    GradientStop(Colors.Black, 0.67));
aRectangle.Fill = aRadialGradientBrush; |

图 18-21 创建图 18-22 中矩形的代码

![](img/eb7f478c8faf5839c481ed4df6f56c8b_847_0.png)

图 18-22 由图 18-21 中的代码创建的矩形

通过对渐变画笔设置进行非常小的更改，可以实现惊人的效果。例如，图 18-23 显示图 18-21 中同一程序的输出，仅将 GradientOrigin 设置为 0,0 这一微小更改。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_847_1.png)

图 18-23 将原点更改为 0,0 时生成的输出

## 使用 ImageBrush

您可以使用 ImageBrush 引用存储的文件，以将图像加载到 WPF 应用程序中。图 18-24 显示访问存储 .jpg 文件的代码，图 18-25 显示结果。

| XAML 代码 | C# 代码 |
| :--- | :--- |
| `<Grid Background="ForestGreen">
<Rectangle
    Width="200"
    Height="175">
    <Rectangle.Fill>
    <ImageBrush ImageSource=
        "C:\\C#\\Chapter.18\\puppy.jpg"
        />
    </Rectangle.Fill>
</Rectangle>
</Grid>` | `Grid aGrid = new Grid();
aGrid.Background = Brushes.ForestGreen;
Rectangle aRectangle = new Rectangle();
aRectangle.Width = 200;
aRectangle.Height = 175;
ImageBrush aBrush = new ImageBrush();
aBrush.ImageSource = new
    BitmapImage(new
    Uri("C:\\C#\\Chapter.18\\puppy.jpg"));
aRectangle.Fill = aBrush;
aGrid.Children.Add(aRectangle);` |

图 18-24 创建图 18-25 中输出的代码

![](img/eb7f478c8faf5839c481ed4df6f56c8b_848_0.png)

图 18-25 由图 18-24 中的代码创建的输出

> > **NOTE**
> > 统一资源指示符也称为统一资源标识符。

> > **TIP**
> > 默认情况下，ImageBrush 对象填充正在绘制的区域，可能会扭曲图像；通过将 Stretch 属性从 Fill（默认值）更改为其他值，可以改变图像的纵横比以改变此行为。

ImageBrush 使用 ImageSource 来绘制区域。最常用的 ImageSource 类型是 BitmapImage。在图 18-24 的 C# 代码中，您可以看到使用 BitmapImage 来设置 ImageBrush 的 ImageSource 属性。BitmapImage 对象使用 Uri 对象进行初始化，该对象的构造函数接受图像文件的名称。Uri 对象是统一资源指示符，用于定义计算机、网络或 Internet 上的对象。创建 ImageBrush 后，将其应用于要绘制的对象——在此示例中为矩形。在 XAML 代码中，过程更简单；您只需使用要显示的图像的路径设置 ImageBrush 的 ImageSource 属性即可。

