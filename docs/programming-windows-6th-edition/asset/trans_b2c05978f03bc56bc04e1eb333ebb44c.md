

![](img/9d61d99743d35bdf4f16b955a5508be2_15_0.png)

你可以通过双击文件名，或右键单击文件名并选择“打开”来查看这两个文件中的任意一个。

BlankPage.xaml 和 BlankPage.xaml.cs 文件在“解决方案资源管理器”中相互关联，因为它们共同参与定义名为 BlankPage 的类。对于像 Hello 这样的简单程序，这个 BlankPage 类定义了应用程序的所有视觉元素和用户界面。正如类名所暗示的，这些视觉元素最初是“空白”的，但不会保持很久。

尽管文件名听起来有点奇怪，BlankPage.xaml.cs 确实带有 .cs 扩展名，它代表“C Sharp”。去掉所有注释后，空白的 BlankPage.xaml.cs 文件包含如下所示的 C# 代码：

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using Windows.Foundation;
using Windows.Foundation.Collections;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Data;
using Windows.UI.Xaml.Input;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Navigation;

namespace Hello
{
    public sealed partial class BlankPage : Page
    {
        public BlankPage()
        {
            this.InitializeComponent();
        }

        protected override void OnNavigatedTo(NavigationEventArgs e)
        {
        }
    }
}
```

该文件主要由 using 指令组成，用于引用你预计需要的所有命名空间。你会发现，大多数 BlankPage.xaml.cs 文件并不需要所有这些命名空间名称，而许多其他文件则需要一些额外的命名空间。

根据名称中的第一个单词，这些命名空间分为两大类：

- System.* 用于 Metro 风格应用程序的 .NET
- Windows.* Windows 运行时（或 WinRT）

正如 using 指令列表所示，以 Windows.UI.Xaml 开头的命名空间在 Windows 运行时中起着重要作用。

在 using 指令之后，这个 BlankPage.xaml.cs 文件定义了一个名为 Hello 的命名空间（与项目名称相同）和一个名为 BlankPage 的类，该类派生自 Page 类，而 Page 类是 Windows 运行时的一部分。

Windows 8 API 的文档按命名空间组织，因此如果你想查找 Page 类的文档，了解其定义所在的命名空间很有用。让鼠标指针悬停在 BlankPage.xaml.cs 源代码中的 Page 名称上，你会发现 Page 位于 Windows.UI.Xaml.Controls 命名空间中。

BlankPage 类的构造函数会调用 InitializeComponent 方法（我稍后会讨论），该类还包含一个名为 OnNavigatedTo 的方法的重写。Metro 风格应用程序通常具有一个类似网站的页面导航结构，因此它们通常由多个派生自 Page 的类组成。出于导航目的，Page 定义了名为 OnNavigatingFrom、OnNavigatedFrom 和 OnNavigatedTo 的虚拟方法。OnNavigatedTo 的重写是在页面变为活动状态时执行初始化的便利位置。但那是以后的事了；本书早期章节中的大多数程序只有一个页面。我倾向于更多地引用应用程序的“页面”而非“窗口”。应用程序下方仍然存在一个窗口，但它的作用远不如页面大。

请注意 BlankPage 类定义中的 partial 关键字。这个关键字通常意味着类定义在另一个 C# 源代码文件中继续。实际上（正如你将看到的），情况正是如此。但在概念上，BlankPage 类缺失的部分不是另一个 C# 代码文件，而是 BlankPage.xaml 文件：

```
<Page
x:Class="Hello.BlankPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:local="using:Hello"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
mc:Ignorable="d">
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
</Grid>
</Page>
```

该文件包含符合名为 eXtensible Application Markup Language（可扩展应用程序标记语言，或 XAML，发音为“zammel”）的标准的标记。正如名称所暗示的，XAML 基于 eXtensible Markup Language（可扩展标记语言，或 XML）。

通常，你会使用 XAML 文件来定义页面的所有可视元素，而 C# 文件处理标记中无法完成的工作，例如数值计算和响应用户输入。C# 文件通常被称为相应 XAML 文件的“代码隐藏”文件。

这个 XAML 文件的根元素是 Page，你已经知道它是 Windows 运行时中的一个类。但请注意 x:Class 特性：

```
<x:Class="Hello.BlankPage">
```

x:Class 特性只能出现在 XAML 文件的根元素上。这个特定的 x:Class 特性可翻译为“在 Hello 命名空间中定义了一个名为 BlankPage、派生自 Page 的类。”它与 C# 文件中的类定义含义相同！

x:Class 特性后面跟着一堆 XML 命名空间声明。和往常一样，这些 URI 并不实际引用有趣的网页，而是作为特定公司或组织维护的唯一标识符。前两个最重要：

```
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
```

2006 年这一日期追溯到微软推出 Windows Presentation Foundation 以及 XAML 首次亮相的时期。WPF 是 .NET Framework 3.0 的一部分，在发布之前被称为 WinFX，因此 URI 中包含了“winfx”。在某种程度上，XAML 文件在 WPF、Silverlight、Windows Phone 和 Windows 运行时之间是兼容的，但前提是它们使用所有环境中共有的类、属性和功能。

第一个不带前缀的命名空间声明引用了在 Windows 运行时中定义的公共类、结构和枚举，其中包括可以出现在 XAML 文件中的所有控件和其他所有内容，包括本文件中的 Page 和 Grid 类。此 URI 中的单词“presentation”指的是可视用户界面，这使其区别于其他可以使用 XAML 的应用程序类型。例如，如果你正在为 Windows Workflow Foundation (WF) 使用 XAML，则会使用以单词“workflow”结尾的默认命名空间 URI。

第二个命名空间声明将“x”前缀与 XAML 本身固有的元素和特性相关联。其中只有九个适用于 Windows 运行时应用程序，而显然，x:Class 特性是其中最重要的一个。

第三个命名空间声明很有趣：

```
xmlns:local="using:Hello"
```

这将 XML 前缀 local 与此特定应用程序的 Hello 命名空间关联起来。你可能会在应用程序中创建自定义类，并使用 *local* 前缀在 XAML 中引用它们。如果你需要引用代码库中的类，则会定义其他引用这些库的程序集名称和命名空间名称的 XML 命名空间声明。你将在后面的章节中了解如何执行此操作。

其余的命名空间声明用于 Microsoft Expression Blend。Expression Blend 可能会插入其自身的特殊标记，这些标记应被 Visual Studio 编译器忽略，这就是 *Ignorable* 特性存在的原因，而该特性又需要另一个命名空间声明。对于本书中的任何程序，*Page* 根元素的最后三行都可以删除。

*Page* 元素是一个名为 *Grid* 的子元素，*Grid* 是 Windows.UI.Xaml.Controls 命名空间中定义的另一个类。Grid 将变得非常熟悉：它有时被称为“容器”，因为它可以包含其他可视对象，但更正式地被归类为“面板”，因为它派生自 *Panel* 类。派生自 *Panel* 的类在 Metro 风格应用程序的布局中起着非常重要的作用。在 Visual Studio 为你创建的 BlankPage.xaml 文件中，Grid 根据预定义标识符被分配了一个背景颜色（实际上是一个 *Brush* 对象），使用的语法我将在第 2 章“XAML 语法”中讨论。

通常，你会将 *Grid* 划分为行和列以定义单个单元格（如我将在第 5 章“控件交互”中演示），这有点像 HTML 表格的一个大幅改进版本。没有行和列的 *Grid* 有时被称为“单元格 Grid”，并且仍然非常有用。

要在 Windows 运行时中显示最多一段文本，你通常会使用 *TextBlock*（Windows.UI.Xaml.Controls 命名空间中定义的另一个类），因此让我们在单元格 *Grid* 中放置一个 *TextBlock* 并分配一堆特性。这些特性实际上是由 *TextBlock* 类定义的属性：

```
Project Hello | File: BlankPage.xaml (excerpt)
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

> **注意** 在本书中，每当代码或标记块前面带有这样的标题时，你就会在本书的可下载配套内容中找到该代码。通常，我只会显示整个文件的摘录，但会提供足够的上下文，让你确切知道它所在的位置。

这些特性的顺序无关紧要，当然缩进也无关紧要，如果你赶时间，除了 *Text* 特性之外的所有特性都可以跳过。在输入时，你会注意到 Visual Studio 的 IntelliSense 功能会为你推荐特性名称和可能的值。通常你只需选择想要的那个即可。在输入完 *TextBlock* 后，Visual Studio 的设计视图会为你提供一个

