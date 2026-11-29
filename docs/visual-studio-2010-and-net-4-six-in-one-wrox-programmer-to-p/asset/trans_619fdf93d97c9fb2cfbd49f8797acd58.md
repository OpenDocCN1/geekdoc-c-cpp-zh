

这段代码在 TextBox 周围创建了一个 Border。如图 8-10 所示，边框厚度为 3 像素，其角落也以 5 像素的半径圆角化。但更有趣的是，文本框和边框的大小都由文本框内的文本大小决定。这是前面描述的自适应布局算法的结果。在布局过程中，Border 要求 TextBox 自身测量，而 TextBox 通过测量其自身的内容元素（主要是文本及其周围的装饰器）来实现这一点。

![](img/82380937858cf194794c233587bd3c1e_359_0.png)

图 8-10：Border 随 TextBox 调整大小

因为 Border 没有设置任何特定大小（这就是设置 HorizontalAlignment 和 VerticalAlignment 属性的原因），它会围绕其内容（即 TextBox）调整自身大小。如果你运行前面的示例，可以看到，当你更改 TextBox 中的文本时，Border 会相应地调整自身大小。

你还可以通过修改 Border 的 Padding 属性来控制 Border 与 TextBox 之间的间距。Padding 属性在 Silverlight 的许多控件上都有定义。例如，在 TextBox 中，Padding 控制文本与控件边界之间的间距。

## Canvas

Canvas 是最简单的面板，也是能容纳多个子元素的最简单布局容器。在 Canvas 上，你只需将项目放置在绝对坐标上。左上角为“0,0”。Canvas 允许其子元素的大小任意。如果子元素不适合 Canvas，它们仍会显示在 Canvas 外部。（在 WPF 中，你可以使用 ClipToBounds 属性将内容裁剪到 Canvas 的边界。）Canvas 本身的大小不依赖于其子元素。这种简单性使其成为最快的布局控件，因此，当不需要自适应布局时，它是最佳选择。

![](img/82380937858cf194794c233587bd3c1e_359_1.png)

图 8-11：带有 Ellipse 和 Rectangle 的 Canvas

下面的代码在 Canvas 中放置了一个 Rectangle 和一个 Ellipse。Ellipse 超出了 Canvas 范围，如图 8-11 所示。Rectangle 在 Ellipse 上方，因为它在 XAML 中出现得更晚。如果你想将 Ellipse 放在 Rectangle 上方，可以使用 Canvas.ZIndex 属性。

```
<Grid x:Name="LayoutRoot" Background="White">
    <Canvas Width="200" Height="300" Background="Gray" >
        <Ellipse Width="150" Height="100"
            Canvas.Left="100" Canvas.Top="100" Fill="Black" />
        <Rectangle Width="150" Height="100"
            Canvas.Left="20" Canvas.Top="33" Fill="White" />
    </Canvas>
</Grid>
```

前面你了解到，控件不负责自身的定位。那么，你如何在 XAML 中看到 Ellipse 和 Rectangle 的左侧和顶部坐标呢？诀窍在于，这些坐标（Canvas.Left 和 Canvas.Top）是通过一种称为附加依赖属性的机制提供的。可视化树中 Canvas 的任何子控件都可以设置这些属性。尽管这些属性是在子元素中设置的，但处理这些属性仍然是 Canvas 的责任，并且这些属性本身是在 Canvas 中定义的。

## StackPanel

如前面所见，StackPanel 将其子元素水平或垂直排列。下面是一个稍微复杂的示例：

```
<StackPanel Orientation="Horizontal" Background="Black">
    <StackPanel Orientation="Vertical">
        <Button Content="Button 1"/>
        <Button Content="Button 2" Width="100" />
        <Button Content="Button 3 with long text" />
    </StackPanel>
    <StackPanel Orientation="Horizontal" Background="Gray">
        <Button Content="Button 4"/>
        <Button Content="Button 5" Height="40" />
        <Button Content="Button 6 with long text" />
    </StackPanel>
</StackPanel>
```

渲染效果如图 8-12 所示。

第一个黑色 StackPanel 设置为水平方向，并有两个 StackPanel 作为其子元素。两个子元素都有三个按钮——StackPanel A 垂直排列它们，StackPanel B 水平排列它们（该面板有灰色背景）。对于垂直 StackPanel，其宽度由其最大的子元素决定——即文本最多的 Button 3。StackPanel 会将 Button 1 调整大小以填充面板的水平宽度。Button 2 有指定宽度，因此不会被 StackPanel 调整大小。

![](img/82380937858cf194794c233587bd3c1e_360_0.png)

对于水平方向的 StackPanel，面板决定其子元素的高度。灰色 StackPanel 的高度由最外层的黑色 StackPanel 指定——就像 Button 4 和 Button 6 的高度一样。Button 5 的 Height 属性已设置，因此该设置优先。

## Grid

Grid 是最复杂但也最通用的布局控件。它在某种程度上类似于 HTML 表格。正如其名称所暗示的那样，它允许将子元素放置在行和列中。下面是一个示例。（图 8-13 显示了 Visual Studio 中的 Grid。）

```
<Grid x:Name="LayoutRoot" Background="Gray">
    <Grid.RowDefinitions>
    <RowDefinition Height="1*" />
    <RowDefinition Height="2*" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
    <ColumnDefinition Width="136" />
    <ColumnDefinition Width="264" />
    </Grid.ColumnDefinitions>
    <Ellipse Stroke="Black" StrokeThickness="1" Fill="White" />
    <Ellipse Stroke="Black" StrokeThickness="3" Fill="White" Grid.Column="1"
    Margin="10,10,0,0" />
    <Ellipse Stroke="Black" StrokeThickness="5" Fill="White" Grid.Row="1"
    Grid.ColumnSpan="2" />
</Grid>
```

![](img/82380937858cf194794c233587bd3c1e_361_0.png)

图 8-13：作为布局容器的 Grid

这段 XAML 代码片段创建了一个灰色背景的 Grid。Grid 有两行：第二行的大小是第一行的两倍。这意味着，如果 Grid 高 300 像素，第一行将为 100 像素，第二行将为 200 像素。Grid 还有两列，它们的大小固定为 136 和 264 像素。行或列也可以自动调整大小。在这种情况下，内容的大小以及其他行或列的剩余空间决定了行或列的大小。

Grid 中包含三个 Ellipse。第一个位于第 0 列和第 0 行（如果未指定 Grid.Row 或 Grid.Column 属性，则 0 为默认值）。第一个 Ellipse 的大小由左上角单元格的大小决定。

第二个 Ellipse 的 Grid.Column="1" 属性将其放置在第一行的第二列。这个 Ellipse 还有一个 "10,10,0,0" 的 Margin，表示顶部和左侧边距为 10 像素。第二个 Ellipse 的大小也由右上角单元格的大小减去指定的 Margin 决定。

第三个 Ellipse 放置在第二行。它还设置了 ColumnSpan 属性为 2，因此它将占据第二行的两个单元格。

如果意图是让单元格的内容不占据整个可用空间，则必须更改 HorizontalAlignment 和 VerticalAlignment 属性。这些属性默认为 Stretch，但也可以分别取值 HorizontalAlignment.Left、HorizontalAlignment.Center、HorizontalAlignment.Right，或 VerticalAlignment.Top、VerticalAlignment.Center、VerticalAlignment.Bottom。在这种情况下，你可以使用 Margin 属性来设置与单元格边缘的距离。

## Viewport

Viewport 是 Silverlight 核心框架的新增内容。在 Silverlight 4.0 之前，它是 Silverlight Toolkit 的一部分。（Silverlight Toolkit 是由 Microsoft 开发的一组开源控件，不属于 Silverlight 核心平台。）与 Border 类似，Viewport 只能有一个子元素。Viewport 控件的目标是在内容不完全适合可用空间时提供调整大小策略。

下面的示例有一个包含四个等大单元格的 Grid；每个单元格中都有一个 Viewbox。Viewbox 最重要的属性是 Stretch 属性。Stretch 属性定义了 Viewbox 内容的调整大小方式。

```
<Grid x:Name="LayoutRoot" Background="White">
    <Grid.RowDefinitions>
        <RowDefinition Height="150" />
        <RowDefinition Height="150" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="200" />
        <ColumnDefinition Width="200" />
    </Grid.ColumnDefinitions>
    <Viewbox Stretch="None">
        <Viewbox Content="Stretch:None" />
    </Viewbox>
    <Viewbox Stretch="Fill" Grid.Column="1">
        <Button Content="Stretch:Fill" />
    </Viewbox>
    <Viewbox Stretch="Uniform" Grid.Row="1">
        <Button Content="Stretch:Uniform" />
    </Viewbox>
    <Viewbox Stretch="UniformToFill" Grid.Column="1" Grid.Row="1">
        <Button Content="Stretch:UniformToFill" />
    </Viewbox>
</Grid>
```

