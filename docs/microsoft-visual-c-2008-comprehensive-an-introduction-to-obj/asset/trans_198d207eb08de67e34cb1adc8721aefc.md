

## 两真一假：使用渐变和图像绘制区域

- 1. 使用渐变画笔可以塑造和控制三维感，并可营造光影效果。
- 2. LinearGradientBrush 使用默认的渐变轴，该轴从右上角对角线延伸至左下角。
- 3. RadialGradientBrush 使用从对象中心向外延伸的轴。

> 注意 在第 17 章中，您了解到容器的控件是其子控件。

> 注意 在第 17 章中，您在了解 DockPanel 时初步接触了布局。

## 了解布局

布局描述了驻留在父容器上的子元素集合的排列方式。在 WPF 中，布局包括测量将放置在 Panel（或其后代之一）上的所有组件，并协商每个组件获得的空间。Panel 是 WPF 中所有提供布局支持的元素的基类。WPF 包含多个内置的 Panel 派生元素，可让您创建许多复杂的布局。表 18-1 描述了可用的 Panels。

| Panel | 描述 |
|---|---|
| Canvas | 定义一个区域，您可以在其中显式定位子元素 |
| DockPanel | 定义一个区域，您可以在其中水平或垂直地相互排列子元素 |
| Grid | 定义一个包含行和列的灵活网格区域 |
| StackPanel | 将子元素排列成一条线，该线可以水平或垂直方向 |
| VirtualizingPanel | 为 Panel 元素提供一个框架，通过仅生成当前可见元素来节省内存和处理器时间（这是一个抽象类） |
| WrapPanel | 将子元素按从左到右的顺序定位，在必要时将内容换行到下一行 |

表 18-1 WPF Panels

## 使用网格布局

默认情况下，您在 Visual Studio 中打开的每个 WPF 项目都以使用 Grid 布局的 Window 开始。但是，您看到的 Grids 看起来不像网格，因为它们不包含任何网格线；此外，默认情况下，这些 Grids 只包含一行和一列。

图 18-26 显示了可用于在网格中定义行和列以及查看分隔这些行和列的网格线的 XAML 代码。Grid 的 ShowGridLines 属性设置为 True，并定义了四行和三列。图 18-26 中的代码将一个 Button 添加到网格的第 0 行第 0 列，将一个 Ellipse 添加到第 1 行第 0 列，并将一个 Label 添加到第 1 行第 1 列。图 18-27 显示了结果。

```
<Grid ShowGridLines="True">
    <Grid.RowDefinitions>
        <RowDefinition/><RowDefinition/>
        <RowDefinition/><RowDefinition/>
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition/><ColumnDefinition/>
        <ColumnDefinition/>
    </Grid.ColumnDefinitions>
    <Button Grid.Row="0" Grid.Column="0" Width="100">
        Button 1</Button>
    <Ellipse Grid.Row="1" Grid.Column="0" Fill="Blue"/>
    <Label Grid.Row="1" Grid.Column="1"
        Background="Azure">Label 1</Label>
</Grid>
```

图 18-26 演示网格线和位置的 XAML 代码

![](img/eb7f478c8faf5839c481ed4df6f56c8b_850_0.png)

图 18-27 由图 18-26 中的代码生成的输出

> 注意
> 与本章中的其他示例一样，图 18-26 中的 XAML 代码生成的相同输出也可以使用 C# 代码生成。此处省略了 C# 代码，因为 XAML 比代码更频繁地用于布局设计，因为 XAML 代码示例会使显示其背后的 C# 代码变得困难，而且您应该对将 XAML 转换为 C# 相当有信心。

在图 18-27 中，您可以看到放置在网格上的两个 Controls 和 Shape 的大小来自其在网格中单元格的可用大小。如果需要，您仍然可以为子元素指定大小。例如，图 18-28 显示了当 Ellipse Height 属性设置为 30，然后设置为 80 时的输出。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_851_0.png)

**图 18-28** 网格中 *Ellipse* 的两个 *Height* 设置

当调整使用 *Grid* 布局的窗口大小时，子对象会拉伸以保持其相对位置。例如，**图 18-29** 显示了用户先将其缩小然后放大时的网格。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_851_1.png)

**图 18-29** 用户调整大小两次的图 18-27 中的 *Grid*

## 使用画布布局

Canvas 布局是布局中最简单的一种。与 Grid 中的子元素不同，Canvas 的子元素永远不会调整大小；它们位于指定的坐标上。

图 18-30 显示了创建包含三个矩形的 Canvas 的代码。第一个（灰色）矩形大小为 100 x 100，位于 Canvas 的位置 0, 0。第二个（黑色）矩形位于位置 50, 50，因此它重叠并似乎位于第一个矩形右下部分的上方。最后一个矩形是浅灰色且小得多。它从位置 30, 30 开始，因此似乎覆盖了前两个矩形的部分区域。图 18-31 显示了输出。

```
<Canvas Height="300" Width="300">
    <Rectangle Height="100" Width="100" Canvas.Top="0"
        Canvas.Left="0" Fill="Gray"/>
    <Rectangle Height="100" Width="100" Canvas.Top="50"
        Canvas.Left="50" Fill="Black"/>
    <Rectangle Height="40" Width="40" Canvas.Top="30"
        Canvas.Left="30" Fill="LightGray"/>
</Canvas>
```

图 18-30 创建包含三个矩形的 Canvas 的 XAML 代码

![](img/eb7f478c8faf5839c481ed4df6f56c8b_852_0.png)

图 18-31 图 18-30 中代码的输出

当调整 Canvas 的大小时，形状不会像使用 Grid 时那样发生畸变。图 18-32 显示了调整大小后的图 18-31 中的 Canvas。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_853_0.png)

图 18-32 调整大小两次的图 18-31 中的 Canvas

> ZIndex 属性之所以如此命名，是因为它类似于水平和垂直维度：z 是第三个维度；前后维度。

Canvas 的 ZIndex 属性定义了重叠元素的显示方式。ZIndex 值越高，元素出现在前景的可能性就越大。例如，图 18-33 显示了包含三个矩形的 Canvas 的代码。第一个矩形位于位置 10, 10，被赋予最高的 ZIndex，因此在图 18-34 的输出中，它出现在其他矩形前面。第二个矩形位于位置 40, 40，具有最低的 ZIndex 值，因此出现在后面。第三个矩形位于 80, 80，出现在中间。

```
<Canvas>
    <Rectangle Canvas.ZIndex="3" Width="100" Height="100"
        Canvas.Top="10" Canvas.Left="10" Stroke="Black"
        StrokeThickness="5" Fill="White"/>
    <Rectangle Canvas.ZIndex="1" Width="100" Height="100"
        Canvas.Top="40" Canvas.Left="40" Stroke="Black"
        StrokeThickness="5" Fill="White"/>
    <Rectangle Canvas.ZIndex="2" Width="100" Height="100"
        Canvas.Top="80" Canvas.Left="80" Stroke="Black"
        StrokeThickness="5" Fill="White"/>
</Canvas>
```

图 18-33 创建包含重叠矩形的 Canvas 的 XAML 代码

![](img/eb7f478c8faf5839c481ed4df6f56c8b_853_1.png)

图 18-34 图 18-33 中代码的输出

## 使用 StackPanel 布局

顾名思义，StackPanel 允许您堆叠组件。图 18-35 按顺序显示了创建的几个子元素，如下所示：

- 一个高度为 40 且未指定宽度的黑色矩形
- 一个宽度为 50 的按钮
- 一个未指定宽度的按钮
- 另一个黑色矩形
- 第三个按钮
- 一个小椭圆
- 第四个按钮

图 18-36 显示了子元素在 StackPanel 上的显示方式。

```
<StackPanel>
<Rectangle Height="40" Fill = "Black"/>
<Button Width="50">Button 1</Button>
<Button>Button 2</Button>
<Rectangle Height="40" Width="100" Fill = "Black"/>
<Button>Button 3</Button>
<Ellipse Height="30" Width="30" Fill = "Black"/>
<Button>Button 4</Button>
</StackPanel>
```

图 18-35 创建图 18-36 中所示 StackPanel 的代码

在 StackPanel 中，如果子控件未指定宽度，则控件会拉伸以填充可用空间；但是，如果指定了子控件的宽度，则控件居中。默认情况下，子元素在 StackPanel 中垂直堆叠；您可以将 Orientation 属性从 Vertical 更改为 Horizontal。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_854_0.png)

图 18-36 由图 18-35 中的代码创建的 StackPanel

