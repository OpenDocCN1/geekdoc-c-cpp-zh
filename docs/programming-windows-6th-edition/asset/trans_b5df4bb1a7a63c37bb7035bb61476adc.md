

```
<TextBlock Text="Left Text"
           Foreground="{StaticResource rainbowBrush}"
           FontFamily="{StaticResource fontFamily}"
           FontSize="{StaticResource fontSize}"
           HorizontalAlignment="Left"
           VerticalAlignment="Center" />
```

```
<TextBlock Text="Right Text"
           Foreground="{StaticResource rainbowBrush}"
           FontFamily="{StaticResource fontFamily}"
           FontSize="{StaticResource fontSize}"
           HorizontalAlignment="Right"
           VerticalAlignment="Center" />
```

```
<TextBlock Text="Bottom Text"
           Foreground="{StaticResource rainbowBrush}"
           FontFamily="{StaticResource fontFamily}"
           FontSize="{StaticResource fontSize}"
           HorizontalAlignment="Center"
           VerticalAlignment="Bottom" />
```

```
</Grid>
</Page>
```

结果如下

![](img/9d61d99743d35bdf4f16b955a5508be2_55_0.png)

几点说明：

在四个 TextBlock 元素中引用相同的三个资源，这迫切需要一种更高效的方法，即样式，我将在本章后面讨论。

资源必须在 XAML 文件中按词法顺序在其使用之前定义。这就是为什么 Resources 字典通常位于 XAML 文件的顶部，并且最方便地定义在根元素上的原因。

但是，每个 FrameworkElement 后代都可以支持 Resources 字典，因此您可以将它们放在可视化树中更靠下的位置。任何 Resources 字典中的键必须是唯一的，但您可以在其他 Resources 字典中使用重复键。当 XAML 解析器遇到 StaticResource 标记扩展时，它会开始向上搜索可视化树，查找具有匹配键的 Resources 字典，并使用它遇到的第一个字典。您可以有效地使用更本地字典中的值来覆盖 Resources 键的值。

如果 XAML 解析器无法通过向上搜索可视化树来找到匹配的键，它会检查 Application 对象中的 Resources 字典。App.xaml 文件是定义整个应用程序中使用的资源的理想位置。要在多个应用程序中使用一组资源，您可以在具有 ResourceDictionary 根元素的单独 XAML 文件中定义它们。将该文件包含在项目中，在 App.xaml 文件中引用它，然后您就可以使用该字典中的项了。

事实上，在 Metro 风格应用程序的标准 Visual Studio 项目中，已经为您提供了一个示例。Common 文件夹包含一个名为 StandardStyles.xaml 的文件，其根元素为 ResourceDictionary：

```xml
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    ...
</ResourceDictionary>
```

此文件在标准 App.xaml 文件中被引用。事实上，引用此资源集几乎是标准 App.xaml 文件所做的全部工作：

```xml
<Application
    x:Class="SharedBrush.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:SharedBrush">
    <Application.Resources>
    <ResourceDictionary>
    <ResourceDictionary.MergedDictionaries>
    <ResourceDictionary Source="Common/StandardStyles.xaml"/>
    </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
    </Application.Resources>
</Application>
```

您可以通过在 MergedDictionaries 集合中插入其他 ResourceDictionary 标记来包含您自己的资源集。或者，您可以直接将自己的资源包含在 App 对象的 Resources 字典中。

您也可以从代码中引用 Resources 字典。在 InitializeComponent 调用之后，您可以使用索引器从字典中检索一项：

```
FontFamily fntfam = this.Resources["FontFamily"] as FontFamily;
```

现在试试这个：在 BlankPage.xaml 文件中注释掉 "fontFamily" 条目，但在 InitializeComponent 调用之前，将该项添加到 BlankPage 构造函数的字典中。

```
this.Resources.Add("FontFamily", new FontFamily("Times New Roman"));
```

当 XAML 文件由 InitializeComponent 解析时，此对象将在此 XAML 文件中可用。

就本文撰写时而言，ResourceDictionary 类未定义用于向上搜索可视化树中祖先类字典的公共方法。如果您需要类似的功能来在代码中搜索资源，您可以轻松地自己编写，方法是使用 FrameworkElement 定义的 Parent 属性或 Windows.UI.Xaml.Media 命名空间中定义的 VisualTreeHelper 类来“攀爬可视化树”。应用程序的 Application 对象可从静态 Application.Current 属性获取。

预定义资源（例如 Grid 引用的 ApplicationPageBackgroundBrush）似乎无法以编程方式枚举。它们也没有文档记录。但是，在 Visual Studio 中，您可以单击 BlankPage.xaml 文件中的 Grid，并在 Visual Studio 右下角的“属性”视图中查看可用的 Background 画笔标识符，从而查看预定义画笔列表。

在 ApplicationPageBackgroundBrush 之后，下一个最重要的预定义资源标识符是 ApplicationTextBrush，在浅色主题下为黑色，在深色主题下为白色。如果您需要一种颜色以便与背景正确对比（如我稍后将说明），这就是它。ControlHighlightBrush 也很方便，可用于与背景和前景都形成对比的色彩点缀。

## 资源是共享的

资源对象是否真的在引用它们的元素之间共享？还是为每个 StaticResource 引用创建单独的实例？

尝试在 SharedBrush.xaml.cs 文件的 InitializeComponent 调用之后插入以下代码：

```
TextBlock txtblk = (this.Content as Grid).Children[1] as TextBlock;
LinearGradientBrush brush = txtblk.Foreground as LinearGradientBrush;
brush.StartPoint = new Point(0, 1);
brush.EndPoint = new Point(0, 0);
```

此代码引用 Grid Children 集合中第二个 TextBlock 的 LinearGradientBrush，并更改其 StartPoint 和 EndPoint 属性。请看，所有引用该 LinearGradientBrush 的 TextBlock 元素都受到影响：

![](img/9d61d99743d35bdf4f16b955a5508be2_58_0.png)

结论：资源是共享的。

也很容易验证，即使资源未被任何元素引用，它仍然会被实例化。

## 矢量图形简介

如您所见，在 Metro 风格应用程序中显示文本和位图涉及创建 TextBlock 和 Image 类型的对象并将它们附加到可视化树。在应用程序级别，至少没有“绘制”或“绘画”的概念。在 Windows Runtime 内部，TextBlock 和 Image 元素正在自行呈现。

同样，如果您希望显示一些矢量图形——线条、曲线和填充区域——您不是通过调用 DrawLine 和 DrawBezier 等方法来实现的。这些方法不存在！相反，您创建 Line、Polyline、Polygon 和 Path 类型的元素。这些类派生自 Shape 类（其本身派生自 FrameworkElement），全部位于 Windows.UI.Xaml.Shapes 命名空间中，该命名空间有时被称为 Shapes 库。

对矢量图形的深入探索将在未来的章节中等待我们。目前，让我们只考察 Shapes 库中两个最强大的成员：Polyline 和 Path。

Polyline 渲染一组连接的直线，但它的真正目的是绘制复杂曲线。您只需保持各条线段较短并提供大量线段即可。不要犹豫，给 Polyline 提供成千上万条线段。这就是它存在的目的。

让我们使用 Polyline 绘制阿基米德螺旋线。Spiral 程序的 XAML 文件实例化了 Polyline 对象，但不包括定义图形的点：

