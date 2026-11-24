

![](img/6954614f8f991964a7238f0df4510617_111_0.png)

可以使用 HorizontalAlignment 和 VerticalAlignment 属性来控制裁剪的部分。

Rectangle 与 Ellipse 非常相似，并且与 Border 共享多个特性，尽管属性名称不同：

| Border | Rectangle |
| :--- | :--- |
| BorderBrush | Stroke |
| BorderThickness | StrokeThickness |
| Background | Fill |
| CornerRadius | RadiusX / RadiusY |

Border 与 Rectangle 之间的最大区别在于 Border 具有 Child 属性，而 Rectangle 没有。

## StackPanel

Panel 及其派生类构成了 Windows Runtime 布局系统的核心。Panel 本身只定义了少数几个属性，但其中一个是 Children，这一点至关重要。Panel 的派生类是唯一支持多个子元素的元素类型。

这个类层次结构显示了 Panel 及其一些派生类：

```
Object
    DependencyObject
        UIElement
            FrameworkElement
                Panel
                    Canvas
                    Grid
```

还有其他一些，但它们有限制，只能在 ItemsControl 类型的控件中使用（我将在未来章节中讨论）。我将把 Grid 留到第 5 章“控件交互”中，而在这里介绍其他三个。

在这些标准面板中，StackPanel 无疑是最易于使用的。正如名称所暗示的，它默认垂直堆叠其子元素。子元素可以有不同的高度，但每个子元素只获得其所需的高度。SimpleVerticalStack 程序展示了如何实现：

项目：SimpleVerticalStack | 文件：BlankPage.xaml（节选）

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel>
        <TextBlock Text="Right-Aligned Text"
            FontSize="48"
            HorizontalAlignment="Right" />
        <Image Source="http://www.charlespetzold.com/pw6/PetzoldJersey.jpg"
            Stretch="None" />
        <TextBlock Text="Figure 1. Petzold heading to the basketball court"
            FontSize="24"
            HorizontalAlignment="Center" />
        <Ellipse Stroke="Red"
            StrokeThickness="12"
            Fill="Blue" />
        <TextBlock Text="Left-Aligned Text"
            FontSize="36"
            HorizontalAlignment="Left" />
    </StackPanel>
</Grid>
```

在 XAML 中，StackPanel 的子元素按顺序列出，它们在屏幕上的显示顺序也是如此：

![](img/6954614f8f991964a7238f0df4510617_113_0.png)

图 1. Petzold 前往篮球场

请注意，我将此 StackPanel 作为 Grid 的子元素。面板可以嵌套，而且经常是嵌套的。在这种情况下，我本可以用 StackPanel 替换 Grid，并在其上设置相同的 Background 属性。

StackPanel 中的每个元素只获得其所需的高度，但可以拉伸到面板的完整宽度，这一点由第一个和最后一个 TextBlock（分别右对齐和左对齐）所演示。在垂直 StackPanel 中，子元素上的任何 VerticalAlignment 设置都无关紧要，基本上会被忽略。

请注意，Image 元素的 Stretch 属性设置为 None，以按像素尺寸显示位图。如果保留其默认值 Uniform，Image 将被拉伸到 StackPanel 的宽度（与 Page 的宽度相同），其垂直尺寸按比例增加。这可能导致 Image 下方的所有元素被推到屏幕底部之外，消失不见。

XAML 中还包含一个 Ellipse。它怎么了？与 StackPanel 的所有其他子元素一样，Ellipse 只获得其所需的垂直空间，而它实际上不需要任何空间，因此会缩小到不可见。如果要让 Ellipse 可见，请给它至少一个非零的 Height，例如 48：

![](img/6954614f8f991964a7238f0df4510617_114_0.png)

如果还将 Ellipse 的 Stretch 属性设置为 Uniform，你将得到一个圆，而不是一个非常宽的椭圆。

此 StackPanel 占据了整个页面。我怎么知道这一点？在尝试面板时，一种非常有用的技术是给每个面板设置一个唯一的 Background，以便你可以查看面板在屏幕上占据的区域。例如：

```
<StackPanel Background="Blue">
```

与所有其他 FrameworkElement 派生类一样，StackPanel 也具有 HorizontalAlignment 和 VerticalAlignment 属性。当设置为非默认值时，这些属性会导致 StackPanel 紧密包裹其内容，变化可能非常显著。以下是 StackPanel 设置为 Blue 背景，以及 HorizontalAlignment 和 VerticalAlignment 值为 Center 时的外观：

![](img/6954614f8f991964a7238f0df4510617_115_0.png)

### 水平堆叠

还可以通过将 StackPanel 的 Orientation 属性设置为 Horizontal 来水平堆叠元素。SimpleHorizontalStack 程序展示了一个示例：

项目：SimpleHorizontalStack | 文件：BlankPage.xaml（节选）

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel Orientation="Horizontal"
                VerticalAlignment="Center"
                HorizontalAlignment="Center">
        <TextBlock Text="Rectangle: "
                   VerticalAlignment="Center" />
        <Rectangle Stroke="Blue"
                   Fill="Red"
                   Width="72"
                   Height="72"
                   Margin="12 0"
                   VerticalAlignment="Center" />
        <TextBlock Text="Ellipse: "
                   VerticalAlignment="Center" />
        <Ellipse Stroke="Red"
                 Fill="Blue"
                 Width="72"
                 Height="72"
                 Margin="12 0"
                   VerticalAlignment="Center" />
        <TextBlock Text="Petzold: " VerticalAlignment="Center" />
        <Image Source="http://www.charlespetzold.com/pw6/PetzoldJersey.jpg" Stretch="Uniform" Width="72" Margin="12 0" VerticalAlignment="Center" />
    </StackPanel>
</Grid>
```

如下所示：

![](img/6954614f8f991964a7238f0df4510617_116_0.png)

你可能会质疑看似过多的对齐设置。尝试删除所有 VerticalAlignment 和 HorizontalAlignment 设置，结果如下所示：

![](img/6954614f8f991964a7238f0df4510617_117_0.png)

StackPanel 现在占据了整个页面，每个单独的元素都占据了 StackPanel 的完整高度。TextBlock 将自身对齐到顶部，而其他元素位于中心。将 Panel 的 HorizontalAlignment 和 VerticalAlignment 设置为 Center 会收紧面板占据的空间，并将其移动到显示区域的中心，如下所示：

![](img/6954614f8f991964a7238f0df4510617_117_1.png)

StackPanel 的高度现在由其最高元素的高度决定，但所有元素都被拉伸到该高度。要使所有元素相互居中，最简单的方法是给它们都设置 VerticalAlignment 为 Center。

### 带绑定的 WhatSize（以及转换器）

在第 3 章中，我讨论了 WhatSize 程序如何无法容纳数据绑定，因为 Run 类中的 Text 属性不是依赖属性。只有依赖属性可以作为数据绑定的目标。

幸运的是，对于单行文本，你可以在水平 StackPanel 中使用多个 TextBlock 元素来模拟多个 Run 对象。以下是 WhatSizeWithBindings：

项目：WhatSizeWithBindings | 文件：BlankPage.xaml（节选）

```
<Page
    x:Class="WhatSizeWithBindings.BlankPage"
    ...
    FontSize="36"
    Name="page">
<Grid Background="{ThemeResource ApplicationPageBackgroundBrush}">
    <StackPanel Orientation="Horizontal"
                HorizontalAlignment="Center"
                VerticalAlignment="Center">
        <TextBlock Text="{Binding ElementName=page, Path=ActualWidth}" />
        <TextBlock Text=" pixels &#x2014;" />
    </StackPanel>
    <StackPanel HorizontalAlignment="Center"
                VerticalAlignment="Center">
        <TextBlock Text="&#x2192;" TextAlignment="Center" />
    </StackPanel>
    <StackPanel Orientation="Horizontal"
                HorizontalAlignment="Center">
        <TextBlock Text="{Binding ElementName=page, Path=ActualHeight}" />
        <TextBlock Text=" pixels" />
    </StackPanel>
    <TextBlock Text="&#x2197;" TextAlignment="Center" />
</Grid>
</Page>
```

请注意，根元素现在被命名为 page，并在两个数据绑定中引用它以获取 ActualWidth 和 ActualHeight 属性。与之前版本相比，最大的优势是不再需要在代码隐藏文件中使用事件处理程序。以下是它：

