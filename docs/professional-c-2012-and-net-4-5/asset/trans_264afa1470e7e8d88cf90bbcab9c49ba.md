

文化、区域和资源的概念是相同的，但因为 Windows 应用商店应用可以使用 C# 和 XAML、C++ 和 XAML，以及 JavaScript 和 HTML 编写，因此这些概念需要对所有语言可用。只有 Windows 运行时可用于所有这些编程语言和 Windows 8 应用。因此，Windows 运行时提供了用于全球化和资源的新命名空间：Windows.Globalization 和 Windows.ApplicationModel.Resources。使用全球化命名空间，您可以找到 Calendar、GeographicRegion（与 .NET RegionInfo 相比）和 Language 类。使用子命名空间，有用于数字和日期格式化的类，这些类会根据语言而有所不同。使用 C# 和 Windows 应用商店应用，您仍然可以使用 .NET 类来处理文化和区域。

让我们来看一个示例，以便您可以看到 Windows 应用商店应用中的本地化实际效果。使用“空白应用 (XAML)”Visual Studio 项目模板创建一个小型应用程序。向页面添加两个 TextBlock 控件和一个 TextBox 控件。

在代码文件的 OnNavigatedTo 方法中，您可以将当前格式的日期分配给 text1 控件的 Text 属性。DateTime 结构的使用方式与之前非常相似。只需注意，Windows 应用商店应用中有几个方法不可用——例如，您不能使用 ToLongDateString 方法，但可以使用具有相同格式的 ToString 方法：

```
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    text1.Text = DateTime.Now.ToString("D");
}
```

## 使用资源

使用 Windows 应用商店应用，您可以创建扩展名为 .resw 而非 .resx 的资源文件。在幕后，.resw 文件使用相同的 XML 格式，您可以使用相同的 Visual Studio 资源编辑器来创建和修改这些文件。以下示例使用图 28-17 所示的结构。子文件夹 Messages 包含一个子目录 en-us，其中创建了两个资源文件 Errors.resw 和 messages.resw。在文件夹 Strings\en-US 中，创建了资源文件 resources.resw。

![](img/9fdff676649c44eb6299d9627f96c2c3_902_0.png)

图 28-17

messages.resw 文件包含英文文本资源。Hello 资源的值为 Hello, World，以及名为 GoodDay、GoodEvening 和 GoodMorning 的资源。Resources.resw 文件包含资源 Text1.Text 和 Text1.Width，其值分别为“This is a sample message for Text 4”和“300”。

在代码中，可以借助命名空间 Windows.ApplicationModel.Resources 中的 ResourceLoader 类来访问资源。这里我们使用构造函数参数中的字符串 "Messages"。因此，正在使用资源文件 Messages.resw。调用 GetString 方法，资源将检索键为“Hello”的资源：

```
var resourceLoader = new ResourceLoader("Messages");
text2.Text = resourceLoader.GetString("Hello");
```

使用 Windows 应用商店应用，也可以轻松地直接从 XAML 代码中使用资源。对于以下 TextBox，x:Uid 特性被赋予值 Text3。这样，将在资源文件 resources.resw 中搜索名为 Text3 并带有扩展名的资源。该资源文件包含键 Text3.Text 和 Text3.Width 的值。将检索这些值，并同时设置文本和 Width 属性：

```
<TextBox x:Uid="Text3" HorizontalAlignment="Left" Margin="219,343,0,0"
TextWrapping="Wrap" Text="TextBox" VerticalAlignment="Top"/>
```

## 使用多语言应用工具包进行本地化

要本地化 Windows 应用商店应用，您可以下载之前提到的多语言应用工具包。该工具包与 Visual Studio 2012 集成。安装工具包后，您可以通过“工具”➤“启用多语言工具包”来启用多语言应用工具包支持。该应用可以生成以支持项目文件，并向“解决方案资源管理器”上下文菜单中添加一个选项。选择“添加翻译语言...”选项以调用图 28-18 所示的对话框，您可以在其中选择应翻译哪些语言。示例使用伪语言、法语、德语和西班牙语。对于这些语言，可使用 Microsoft Translator。此工具现在会创建一个 .xlf ResourceFiles 子目录，其中包含所选语言的 .xlf 文件。.xlf 文件由 XLIFF XML 本地化交换文件格式标准定义，这是一种与 Microsoft 无关的本地化标准。

![](img/9fdff676649c44eb6299d9627f96c2c3_903_0.png)

图 28-18

下次启动项目生成过程时，XLIFF 文件将填充来自所有资源的内容。在“解决方案资源管理器”中选择 XLIFF 文件后，您可以直接将其发送到翻译。为此，请选择“发送到翻译...”，这将打开电子邮件并附加 XLIFF 文件。

因为系统中安装了多语言工具包，您还可以通过打开多语言编辑器（如图 28-19 所示）来启动翻译过程。单击“翻译”按钮将使用 Microsoft 翻译服务自动翻译所有资源值。

![](img/9fdff676649c44eb6299d9627f96c2c3_903_1.png)

图 28-19

在未经人工审核的情况下，请勿使用翻译结果。该工具会为每个已翻译的资源显示状态。自动翻译后，状态将设置为“需审核”。您可能见过自动翻译不正确且有时非常滑稽的应用程序。

## 摘要

本章演示了如何全球化和本地化 .NET 应用程序。对于应用程序的全球化，您学习了如何使用命名空间 `System.Globalization` 来格式化依赖于文化的数字和日期。此外，您了解到默认情况下字符串排序因文化而异，并探讨了使用不变文化进行与文化无关的排序。使用 `CultureAndRegionInfoBuilder` 类，您学习了如何创建自定义文化。

应用程序本地化是通过使用资源来实现的，您可以将资源打包到文件、卫星程序集或自定义存储（例如数据库）中。用于本地化的类位于命名空间 `System.Resources` 中。要从其他位置（例如卫星程序集或资源文件）读取资源，您可以创建自定义资源读取器。

您还学习了如何本地化 Windows 窗体、WPF、ASP.NET 和 Windows 应用商店应用，以及不同语言中的一些重要词汇。

下一章将介绍 XAML 的相关信息。XAML 与 WPF、Silverlight、XPS、Windows Workflow Foundation 和 Windows 应用商店应用一起使用，因此它为许多技术提供了基础。

## 核心 XAML

### 本章内容？

- XAML 语法
- 依赖属性
- 附加属性
- 标记扩展
- 动态加载 XAML

### 本章的 WROX.COM 代码下载

本章的 wrox.com 代码下载位于 http://www.wrox.com/remtitle.cgi?isbn=1118344425 的“下载代码”选项卡中。本章的代码分为以下主要示例：

- 代码简介
- XAML 简介
- XAML 语法
- 依赖对象
- 气泡演示
- 附加属性
- 标记扩展

### XAML 的用途

编写 .NET 应用程序时，通常 C# 不是您需要了解的唯一语法。如果您编写 Windows Presentation Foundation (WPF) 应用程序、使用 Windows Workflow Foundation (WF)、创建 XPS 文档，或编写 Silverlight 或 Windows 8 应用程序，您也需要 XAML。XAML（可扩展应用程序标记语言）是一种声明性 XML 语法，通常用于这些应用程序。本章描述了 XAML 的语法以及这种标记语言中可用的扩展机制。

## XAML 基础

XAML 代码使用文本 XML 进行声明。您可以使用设计器来创建 XAML 代码，也可以手写 XAML 代码。Visual Studio 包含用于为 WPF、Silverlight、WF 或 Windows 8 应用编写 XAML 代码的设计器。其他工具也可用于创建 XAML，例如 Microsoft Expression Design 和 Microsoft Expression Blend。

XAML 与多种技术一起使用，但各种技术之间存在差异。使用 XAML 命名空间 http://schemas.microsoft.com/winfx/2006/xaml/presentation（作为 WPF 和 Windows 8 应用程序的默认命名空间映射），定义了 WPF 对 XAML 的扩展。WPF 使用依赖属性、附加属性以及几种 WPF 特定的标记扩展。WPF 4 使用 XAML 命名空间 http://schemas.microsoft.com/netfx/2009/xaml/activities 来定义工作流活动。XAML 命名空间 http://schemas.microsoft.com/winfx/2006/xaml 用于 Windows Workflow Foundation，而 Silverlight 命名空间 http://schemas.microsoft.com/winfx/2006/xaml/presentation 用于 Silverlight 应用程序。

使用 WPF 时，应用程序可以将元素从 .NET 类进行映射。这并非 XAML 的严格要求。使用 Silverlight 4.0 时，插件中不提供 .NET，XAML 代码被解释，并且只能通过 JavaScript 以编程方式访问。Silverlight 2.0 改变了这一情况，其中较新版本的 .NET Framework 是 Silverlight 插件的一部分。使用 WPF 时，每个 XAML 元素背后都有一个类。Windows Workflow Foundation 也是这种情况——例如，`While` XAML 元素是一个循环活动，由命名空间 `System.Activities.Statements` 中的 `DoWhile` 类支持。Button XAML 元素与 System.Windows.Controls 命名空间中的 Button 类相同。使用 Windows 8 应用程序时，每个 XAML 元素都映射到 .NET 类或 Windows 运行时类。

还可以通过将 .NET 命名空间映射到 XML 别名，在 XAML 中使用自定义 .NET 类，这将在“使用自定义 .NET 类”部分中解释。使用 .NET 4 时，XAML 的语法得到了增强，较新版本称为 XAML 2009。（XAML 的第一个版本是 XAML 2006，定义在 XAML 命名空间 http://schemas.microsoft.com/winfx/2006/xaml 中。）XAML 的最新版本支持增强功能，例如 XAML 代码中的泛型。但是，Visual Studio 2012 版本中提供的 WPF、WF 和 Windows 8 应用设计器仍然基于 XAML 2006。您可以通过在应用程序中直接使用 XAML 2009 来加载 XAML。本章将介绍 XAML 2009 的变更信息。

生成过程中 XAML 代码会发生什么情况？要编译 WPF 项目，MSBuild 任务在名为 PresentationBuildTasks 的程序集中定义，名为 MarkupCompilePass1 和 MarkupCompilePass2。这些 MSBuild 任务创建名为 BAML（二进制应用程序标记语言）的标记代码的二进制表示形式，并将其添加到程序集的 .NET 资源中。运行时使用此二进制表示形式。

您可以使用读取器和写入器来读取和写入 XAML 和 BAML。在命名空间 System.Xml 中，可用于核心 XAML 功能的类，例如抽象 XamlReader 和 XamlWriter 类，以及用于以 XAML XML 格式读取和写入对象的具体实现。命名空间 System.Windows.Markup 还包含一些功能，这些功能可用于从程序集 System.Xaml 使用 XAML 的所有技术。来自此命名空间但位于程序集 PresentationFramework 中的类是 WPF 特定的扩展。例如，您可以在那里找到其他针对 WPF 功能进行了优化的 XamlReader 和 XamlWriter 类。

### 元素如何映射到 .NET 对象

如前所述，通常 XAML 元素映射到 .NET 类。在本节中，您将首先通过 C# 控制台项目以编程方式在 Window 中创建一个 Button 对象。要编译以下代码（其中实例化了 Content 属性设置为字符串的 Button 对象，定义了设置了 Title 和 Content 属性的 Window，并且需要引用 PresentationFramework、PresentationCore、WindowsBase 和 System.Xaml 程序集（代码文件 Intro/Program.cs）：

