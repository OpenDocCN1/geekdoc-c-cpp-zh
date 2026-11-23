

## SUMMARY

本章探讨了 .NET Framework 中 System.Xml 命名空间的许多方面。你学习了如何使用非常快速的 XmlReader- 和 XmlWriter-based 类来读写 XML 文档。你了解了 .NET 中 DOM 的实现方式以及如何使用 DOM 的强大功能，并且你了解到 XML 和 ADO.NET 确实关系非常密切。DataSet 和 XML 文档只是同一底层架构的两种不同视图。此外，你还学习了 XPath、XSL 转换以及 Visual Studio 调试器的调试功能。最后，你还学习了如何将对象序列化为 XML，并只需几个方法调用即可将其还原。

未来多年，XML 将继续是你应用程序开发的重要组成部分。.NET Framework 提供了一组非常丰富且功能强大的用于处理 XML 的工具集。

本章还重点介绍了使用 LINQ to XML，以及从 XML 文件和 XML 源读取和写入时可用的某些选项，无论源是静态的还是动态的。

使用 LINQ to XML，你可以拥有一组强类型操作来对 XML 文件和源执行 CRUD 操作。不过，你仍然可以将 XmlReader 和 XmlWriter 代码与 LINQ to XML 功能一起使用。

本章还介绍了 LINQ to XML 辅助对象 XDocument、XElement、XNamespace、XAttribute 和 XComment。你会发现这些是出色的对象，使处理 XML 比以往任何时候都更加容易。

## PART V
## Presentation

- 第 35 章：WPF 核心
- 第 36 章：使用 WPF 的业务应用程序
- 第 37 章：使用 WPF 创建文档
- 第 38 章：Windows 8 应用
- 第 39 章：ASP.NET 核心
- 第 40 章：ASP.NET Web 窗体
- 第 41 章：ASP.NET MVC
- 第 42 章：ASP.NET 动态数据

## Core WPF
## WHAT'S IN THIS CHAPTER?

- 作为基础绘图元素的形状和几何图形
- 使用变换进行缩放、旋转和倾斜
- 用于填充背景的画笔
- WPF 控件及其功能
- 使用 WPF 面板定义布局
- 样式、模板和资源
- 触发器和可视化状态管理器
- 动画
- 3-D

## WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

本章的 wrox.com 代码下载位于 http://www.wrox.com/remtitle.cgi?isbn=1118144245 的“下载代码”选项卡中。本章的代码分为以下主要示例：

- 形状演示
- 几何演示
- 变换演示
- 画笔演示
- 装饰演示
- 布局演示
- 样式和资源
- 触发器演示
- 模板演示
- 动画演示
- 可视化状态演示
- 3D 演示

## UNDERSTANDING WPF

Windows Presentation Foundation (WPF) 是一个用于创建智能客户端应用程序 UI 的库。本章介绍了 WPF 的重要概念的广泛信息。它涵盖了大量不同的控件及其类别，包括如何使用面板排列控件、使用样式、资源和模板自定义外观、使用触发器和动画添加一些动态行为，以及使用 WPF 创建 3-D。

WPF 的主要优势之一是设计人员和开发人员之间的工作可以轻松分离。设计人员的工作成果可以直接由开发人员使用。为了实现这一点，你需要了解 _eXtensible Application Markup Language_，即 _XAML_。不熟悉 XAML 的读者可以阅读第 29 章“核心 XAML”以了解其语法。

本章的第一个主题概述了与 WPF 一起使用的类层次结构和类别，并包含了解 XAML 原理所需的其他信息。WPF 由包含数千个类的多个程序集组成。为了帮助你在庞大的类数量中导航并找到所需内容，本节解释了 WPF 中的类层次结构和命名空间。

### Namespaces

Windows 窗体和 WPF 的类很容易混淆。Windows 窗体类位于 System.Windows.Forms 命名空间中，而 WPF 类位于 System.Windows 命名空间及其子命名空间中（System.Windows.Forms 除外）。例如，Windows 窗体的 Button 类的全名是 System.Windows.Forms.Button，而 WPF 的 Button 类的全名是 System.Windows.Controls.Button。

下表描述了 WPF 中的命名空间及其功能。

| NAMESPACE | DESCRIPTION |
| :--- | :--- |
| System.Windows | WPF 的核心命名空间。在这里你可以找到 WPF 的核心类，例如 Application 类；用于依赖项对象的类，DependencyObject 和 DependencyProperty；以及所有 WPF 元素的基类 FrameworkElement。 |
| System.Windows.Annotations | 此命名空间中的类用于用户创建的注释和应用程序数据的备注，这些注释和备注与文档分开存储。命名空间 System.Windows.Annotations.Storage 包含用于存储注释的类。 |
| System.Windows.Automation | 此命名空间可用于 WPF 应用程序的自动化。有多个子命名空间可用。System.Windows.Automation.Peers 将 WPF 元素公开给自动化——例如，ButtonAutomationPeer 和 CheckBoxAutomationPeer。如果你创建自定义自动化提供程序，则需要命名空间 System.Windows.Automation.Provider。 |
| System.Windows.Baml2006 | 此命名空间包含 Baml2006Reader 类，该类用于读取二进制标记语言并生成 XAML。 |
| System.Windows.Controls | 此命名空间包含所有 WPF 控件，例如 Button、Border、Canvas、ComboBox、Expander、Slider、ToolTip、TreeView 等。在命名空间 System.Windows.Controls.Primitives 中，你可以找到用于复杂控件的类，例如 Popup、ScrollBar、StatusBar、TabPanel 等等。 |
| System.Windows.Converters | 此命名空间包含用于数据转换的类。不要指望在这个命名空间中找到所有转换器类；核心转换器类定义在命名空间 System.Windows 中。 |
| System.Windows.Data | 此命名空间由 WPF 数据绑定使用。此命名空间中的一个重要类是 Binding 类，用于定义 WPF 目标元素与 CLR 源之间的绑定。数据绑定在第 36 章“使用 WPF 的业务应用程序”中介绍。 |
| System.Windows.Documents | 使用文档时，你可以在这个命名空间中找到许多有用的类。FixedDocument 和 FlowDocument 是可以包含此命名空间中其他元素的内容元素。使用命名空间 System.Windows.Documents.Serialization 中的类，你可以将文档写入磁盘。此命名空间中的类在第 37 章“使用 WPF 创建文档”中解释。 |
| System.Windows.Ink | 随着 Windows Tablet PC 和 Ultra Mobile PC 越来越流行，墨迹可用于用户输入。命名空间 System.Windows.Ink 包含用于处理墨迹输入的类。 |
| System.Windows.Input | 包含用于命令处理、键盘输入、使用触控笔等的多个类。 |
| System.Windows.Interop | 为了将 WPF 与来自 Windows API 和 Windows 窗体的本机窗口句柄集成，你可以在这个命名空间中找到类。 |
| System.Windows.Markup | XAML 标记代码的辅助类位于此命名空间中。 |
| System.Windows.Media | 要处理图像、音频和视频内容，可以使用此命名空间中的类。 |
| System.Windows.Navigation | 包含用于在窗口之间导航的类。 |
| System.Windows.Resources | 包含用于资源的支持类。 |
| System.Windows.Shapes | UI 的核心类位于此命名空间中：Line、Ellipse、Rectangle 等等。 |
| System.Windows.Threading | WPF 元素绑定到单个线程。在此命名空间中，你可以找到用于处理多个线程的类——例如，Dispatcher 类属于此命名空间。 |
| System.Windows.Xps | XML 纸张规范 (XPS) 是一种文档规范，也受 Microsoft Word 支持。在命名空间 System.Windows.Xps、System.Windows.Xps.Packaging 和 System.Windows.Xps.Serialization 中，你可以找到用于创建和流式传输 XPS 文档的类。 |

## Class Hierarchy

WPF 在深层次结构中包含数千个类。要了解类之间关系的概述，请参见图 35-1。下表描述了某些类及其功能。

