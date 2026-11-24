
此文件由符合名为 eXtensible Application Markup Language（可扩展应用程序标记语言，简称 XAML，发音为“zammel”）的标准的标记组成。顾名思义，XAML 基于 eXtensible Markup Language（可扩展标记语言，简称 XML）。

通常，你会使用 XAML 文件来定义页面的所有可视元素，而 C# 文件处理标记中无法完成的工作，例如数值计算和响应用户输入。C# 文件通常被称为相应 XAML 文件的“代码隐藏”文件。

此 XAML 文件的根元素是 Page，你已知道它是 Windows Runtime 中的一个类。但请注意 x:Class 特性：

```
<x:Class="Hello.BlankPage">
```

x:Class 特性只能出现在 XAML 文件的根元素上。这个特定的 x:Class 特性可译为“在 Hello 命名空间中定义了一个名为 BlankPage 的类，它派生自 Page。”它与 C# 文件中的类定义含义相同！

x:Class 特性后面跟着一堆 XML 命名空间声明。和往常一样，这些 URI 并不实际引用有趣的网页，而是作为特定公司或组织维护的唯一标识符。前两个最重要：

```
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
```

2006 年这一日期追溯到 Microsoft 推出 Windows Presentation Foundation 以及 XAML 首次亮相的时期。WPF 是 .NET Framework 3.0 的一部分，在发布前曾被称为 WinFX，因此 URI 中包含“wpf”。在一定程度上，XAML 文件在 WPF、Silverlight、Windows Phone 和 Windows Runtime 之间是兼容的，但前提是它们使用所有环境中共有的类、属性和功能。

第一个不带前缀的命名空间声明引用的是在 Windows Runtime 中定义的公共类、结构和枚举，其中包括可出现在 XAML 文件中的所有控件及其他内容，包括本文件中的 Page 和 Grid 类。此 URI 中的单词“presentation”指可视用户界面，这使其区别于其他可使用 XAML 的应用程序类型。例如，如果你为 Windows Workflow Foundation (WF) 使用 XAML，则会使用以单词“workflow”结尾的默认命名空间 URI。

第二个命名空间声明将“x”前缀与 XAML 本身固有的元素和特性关联起来。其中只有九个适用于 Windows Runtime 应用程序，显然，x:Class 特性是其中最重要的一个。

第三个命名空间声明很有趣：

```
xmlns:local="using:Hello"
```

这将 XML 前缀 local 与此特定应用程序的 Hello 命名空间关联起来。你可能会在应用程序中创建自定义类，并使用 local 前缀在 XAML 中引用它们。如果需要引用代码库中的类，则会定义其他引用这些库的程序集名称和命名空间名称的 XML 命名空间声明。你将在后面的章节中了解如何执行此操作。

其余的命名空间声明用于 Microsoft Expression Blend。Expression Blend 可能会插入其自身的特殊标记，这些标记应被 Visual Studio 编译器忽略，因此才有 Ignorable 特性，而该特性又需要另一个命名空间声明。对于本书中的任何程序，Page 根元素的最后三行都可以删除。

Page 元素具有一个名为 Grid 的子元素，Grid 是 Windows.UI.Xaml.Controls 命名空间中定义的另一个类。Grid 将变得非常熟悉：它有时被称为“容器”，因为它可以包含其他可视对象，但更正式地被归类为“面板”，因为它派生自 Panel 类。派生自 Panel 的类在 Metro 风格应用程序的布局中起着非常重要的作用。在 Visual Studio 为你创建的 BlankPage.xaml 文件中，Grid 根据预定义标识符被分配了一个背景颜色（实际上是一个 Brush 对象），使用的语法我将在第 2 章“XAML 语法”中讨论。

通常，你会将 Grid 分为行和列以定义单个单元格（我将在第 5 章“控件交互”中演示，这有点像 HTML 表格的一个大幅改进版本。没有行和列的 Grid 有时被称为“单单元格 Grid”，并且仍然非常有用。

要在 Windows Runtime 中显示最多一段文本，你通常会使用 TextBlock（Windows.UI.Xaml.Controls 命名空间中定义的另一个类），因此让我们在单单元格 Grid 中放置一个 TextBlock 并分配一堆特性。这些特性实际上是 TextBlock 类定义的属性：

```
Project: Hello | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Text="Hello, Windows 8!"
        FontFamily="Times New Roman"
        FontSize="96"
        FontStyle="Italic"
        Foreground="Yellow"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
</Grid>
```

> 注意 在本书中，每当代码或标记块前面有这样的标题时，你都可以在本书的可下载配套内容中找到该代码。通常我只会显示整个文件的摘录，但会包含足够的上下文，让你确切知道它的位置。

这些特性的顺序无关紧要，当然缩进也无关紧要，如果你赶时间，除了 Text 特性之外，其他所有特性都可以跳过。在输入时，你会注意到 Visual Studio 的 Intellisense 功能会为你推荐特性名称和可能的值。通常你只需选择想要的那个即可。当你输入完 TextBlock 后，Visual Studio 的设计视图会为你提供页面外观的预览。

你也可以跳过所有输入，直接从 Visual Studio 工具箱拖动一个 TextBlock，然后在表格中设置属性，但我不会在本书中这样做。相反，我会像你和我真正像程序员一样输入代码和标记来描述这些程序的创建过程。

按 F5 编译并运行此程序，或从“调试”菜单中选择“开始调试”。即使对于像这样的简单程序，最好也在 Visual Studio 调试器下运行程序。如果一切顺利，你将看到以下内容：

![](img/6954614f8f991964a7238f0df4510617_19_0.png)

TextBlock 上的 HorizontalAlignment 和 VerticalAlignment 特性导致文本居中，显然无需你作为程序员显式确定视频显示的大小和呈现文本的大小。你也可以将 HorizontalAlignment 设置为 Left 或 Right，并将 VerticalAlignment 设置为 Top 或 Bottom，以将 TextBlock 定位在 Grid 中的九个位置之一。如你在第 4 章“使用面板进行呈现”中将看到的，Windows Runtime 提供可视对象的精确像素放置，但通常你会希望依赖内置的布局功能。

TextBlock 具有 Width 和 Height 属性，但通常你不需要费心去设置它们。事实上，如果你在这个特定的 TextBlock 上设置 Width 和 Height 属性，可能会导致部分文本被裁剪或干扰页面上文本的居中。TextBlock 比你更清楚它应该有多大。

你可能在响应方向变化的设备（例如平板电脑）上运行此程序。如果是这样，你会注意到页面内容会动态适应方向和宽高比的变化，表面上无需程序进行任何交互。Grid、TextBlock 和 Windows 8 布局系统正在完成大部分工作。

要终止 Hello 程序，请在 Visual Studio 中按 Shift+F5，或从“调试”菜单中选择“停止调试”。你会注意到该程序不仅仅是被执行，而是已实际部署到 Windows 8，现在可以从开始屏幕执行。图标不太好看，但程序的图标都存储在项目的 Assets 目录中，如果你愿意，可以对它们进行美化。你可以直接从 Windows 8 开始屏幕在 Visual Studio 调试器之外再次运行该程序。

## 图形问候

传统的“hello”程序以文本形式显示问候语，但这并不是唯一的方法。HelloImage 项目使用一小段 XAML 从我的网站访问位图：

Project: HelloImage | File: BlankPage.xaml (摘录)

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Image Source="http://www.charlespetzold.com/pwfc/PetzoldDresser.jpg" />
</Grid>
```

Image 元素定义在 Windows.UI.Xaml.Controls 命名空间中，它是在 Windows Runtime 程序中显示位图的标准方式。默认情况下，位图会拉伸以适应可用空间，同时保持原始宽高比：

![](img/6954614f8f991964a7238f0df4510617_20_0.png)

如果你缩小页面（例如通过更改方向或调用 snapped 视图），图像将改变大小以适应页面的新尺寸。

你可以通过使用 Image 定义的 Stretch 属性来重写此位图的默认显示。默认值是枚举成员 Stretch.Uniform。尝试将其设置为 Fill：

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Image Source="http://www.charlespetzold.com/pwfc/PetzoldDresser.jpg"

