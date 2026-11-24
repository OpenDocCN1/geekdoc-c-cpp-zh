

VerticalAlignment.Stretch。这些默认的 Stretch 设置暗示了父级驱动的布局：元素会自动拉伸以变得与其父级一样大。这并不总是直观可见，但在上一章中，你已经看到 TextBlock 如何拉伸到父级的大小，从而在父级内的任何位置接收所有 Tapped 事件。

当 HorizontalAlignment 或 VerticalAlignment 属性设置为 Stretch 以外的值时，元素会根据其内容自行设置宽度或高度，布局变得更偏向子级驱动。

当你开始向页面添加更多父级和子级时，HorizontalAlignment 和 VerticalAlignment 的重要作用也会变得明显。例如，假设你想显示一个带有边框的 TextBlock。你可能会发现（或许有些沮丧）TextBlock 没有与边框相关的属性。但是，Windows.UI.Xaml.Controls 命名空间包含一个名为 Child 的属性的 Border 元素。因此，你将 TextBlock 放入 Border 中，并将 Border 放入 Grid 中，如下所示：

```
Project: NaiveBorderedText | File: BlankPage.xaml (excerpt)
<Page >
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<Border BorderBrush="Red"
BorderThickness="12"
CornerRadius="24"
Background="Yellow">
<TextBlock Text="Hello Windows 8!"
FontSize="96"
Foreground="Blue"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
</Border>
</Grid>
</Page>
```

由 Border 定义的 BorderThickness 属性可以为四个边设置不同的值。只需按左、上、右、下的顺序指定四个不同的值即可。如果只指定两个值，则第一个值应用于左和右，第二个值应用于上和下。CornerRadius 属性定义角的圆度。你可以将其设置为统一值，或按左上、右上、右下、左下的顺序指定四个不同的值。

注意 TextBlock 上设置的 HorizontalAlignment 和 VerticalAlignment 属性。标记看起来合理，但结果可能不是你想要的：

![](img/9d61d99743d35bdf4f16b955a5508be2_107_0.png)

因为 Border 派生自 FrameworkElement，它也具有 HorizontalAlignment 和 VerticalAlignment 属性，且它们的默认值为 Stretch，这会导致 Border 的大小拉伸到与其父级相同。为了获得你可能想要的效果，你需要将 HorizontalAlignment 和 VerticalAlignment 设置从 TextBlock 移动到 Border。

项目：BetterBorderedText | 文件：BlankPage.xaml（节选）

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<Border BorderBrush="Red"
BorderThickness="12"
CornerRadius="24"
Background="Yellow"
HorizontalAlignment="Center"
VerticalAlignment="Center">
<TextBlock Text="Hello Windows 8!"
FontSize="96"
Foreground="Blue"
Margin="24" />
</Border>
</Grid>
```

我还通过设置 TextBlock 的 Margin 属性为其添加了四分之一英寸的边距。这会导致 Border 在四边上都比文本大四分之一英寸：

![](img/9d61d99743d35bdf4f16b955a5508be2_108_0.png)

Margin 属性由 FrameworkElement 定义，因此可用于每个元素。该属性的类型为 Thickness（与 BorderThickness 属性的类型相同）——一个具有名为 Left、Top、Right 和 Bottom 的四个属性的结构。Margin 非常适合在元素周围定义一点呼吸空间，使它们不会互相挤在一起，并且在实际 XAML 中经常出现。与 BorderThickness 类似，Margin 可能具有四个不同的值。在 XAML 中，它们按左、上、右、下的顺序出现。只需指定两个值，第一个值应用于左和右，第二个值应用于上和下。

此外，Border 定义了一个 Padding 属性，它与 Margin 类似，只不过它应用于元素的内部而不是外部。尝试从 TextBlock 中删除 Margin 属性，而是在 Border 上设置 Padding。

```xml
<Border BorderBrush="Red"
        BorderThickness="12"
        CornerRadius="24"
        Background="Yellow"
        HorizontalAlignment="Center"
        VerticalAlignment="Center"
        Padding="24">
    <TextBlock Text="Hello Windows 8!"
               FontSize="96"
               Foreground="Blue" />
</Border>
```

结果是一样的。无论哪种情况，TextBlock 上的任何 HorizontalAlignment 或 VerticalAlignment 设置现在都无关紧要了。

出于布局目的，Margin 被视为元素大小的一部分，但除此之外，它完全不受元素控制。例如，元素无法控制其边距的背景颜色。该颜色取决于元素的父级。元素也不会从边距区域获取用户输入。如果你在元素的边距区域轻触，元素的父级将接收 Tapped 事件。

Padding 属性也是 Thickness 类型，但只有少数几个类定义了 Padding 属性：Control、Border、TextBlock、RichTextBlock 和 RichTextBlockOverflow。Padding 属性定义元素内部的一个区域。出于所有目的（包括用户输入），该区域都被视为元素的一部分。

如果你希望 TextBlock 不仅响应文本本身的轻触，还响应文本周围 100 像素区域内的轻触，请将 TextBlock 的 Padding 属性设置为 100，而不是 Margin 属性。

## 矩形和椭圆

如你在第 2 章“XAML 语法”中所见，Windows.UI.Xaml.Shapes 命名空间包含用于呈现矢量图形的类：直线、曲线和填充区域。Shape 类本身派生自 FrameworkElement，并定义了各种属性，包括 Stroke（用于指定呈现直线和曲线所用的画笔）、StrokeThickness 和 Fill（用于指定呈现封闭区域所用的画笔）。

有六个类派生自 Shape。Line、Polyline 和 Polygon 基于坐标点呈现直线，而 Path 使用 Windows.UI.Xaml.Media 中的一系列类来呈现一系列直线、圆弧和贝塞尔曲线。

派生自 Shape 的剩余两个类是 Rectangle 和 Ellipse。尽管名称看起来无害，但这些元素是真正的奇特之处，因为它们在不使用坐标点的情况下定义图形。例如，下面是一小段用于呈现椭圆的 XAML：

项目：SimpleEllipse | 文件：BlankPage.xaml（节选）

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Ellipse Stroke="Red"
        StrokeThickness="24"
        Fill="Blue" />
</Grid>
```

注意椭圆如何填充其容器：

![](img/9d61d99743d35bdf4f16b955a5508be2_110_0.png)

与所有其他 FrameworkElement 派生类一样，Ellipse 的默认 HorizontalAlignment 和 VerticalAlignment 设置为 Stretch，但 Ellipse 最决然地揭示了这些设置的含义。

如果在此 Ellipse 元素上设置非默认的 HorizontalAlignment 或 VerticalAlignment，会发生什么？试试看！椭圆会缩小到消失。它不见了。事实上，很难想象它能有其他合法行为。如果你不希望 Ellipse 或 Rectangle 元素填充其容器，你唯一真正的替代方案是在其上设置显式的 Height 和 Width 值。

Shape 类还定义了一个 Stretch 属性，它与 Image 定义的 Stretch 属性类似。例如，在 SimpleEllipse 程序中，如果将 Stretch 属性设置为 Uniform，你将得到一个水平和垂直半径相等的特殊椭圆。这是一个圆，其直径设置为容器宽度和高度中的较小值。将 Stretch 属性设置为 UniformToFill 也会得到一个圆，但此时直径是容器宽度和高度中的较大值，因此圆的一部分会被裁剪：

![](img/9d61d99743d35bdf4f16b955a5508be2_111_0.png)

你可以使用 HorizontalAlignment 和 VerticalAlignment 属性来控制裁剪哪部分。

Rectangle 与 Ellipse 非常相似，并且与 Border 共享多个特征，尽管属性名称不同：

| Border | Rectangle |
| :--- | :--- |
| BorderBrush | Stroke |
| BorderThickness | StrokeThickness |
| Background | Fill |
| CornerRadius | RadiusX / RadiusY |

Border 与 Rectangle 之间的最大区别在于 Border 具有 Child 属性，而 Rectangle 没有。

## StackPanel 面板

Panel 及其派生类构成了 Windows Runtime 布局系统的核心。Panel 本身只定义了几个属性，但其中一个是 Children，这一点至关重要。Panel 派生类是唯一支持多个子元素的元素类型。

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

