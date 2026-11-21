

## 在桌面上运行的 Windows Forms 应用程序

![](img/71238040e6ebdb807ff663de9d2d2b61_30_0.png)

## .NET 应用程序的常见类型

| 类型 | 说明 |
| :--- | :--- |
| Windows Forms | 在用户 PC 的独立窗口中运行，由一个或多个提供应用程序用户界面的 Windows 窗体组成。 |
| ASP.NET Web Forms | 在 Web 服务器上运行，由一个或多个定义应用程序页面的 Web 窗体组成。页面在客户端机器的浏览器中显示，并为应用程序提供用户界面。 |
| ASP.NET MVC | 在 Web 服务器上运行，由在客户端机器浏览器中显示的页面组成。与 ASP.NET Web Forms 不同，ASP.NET MVC 使用模型-视图-控制器设计模式来创建其页面。 |
| WPF | 在用户 PC 的窗口中运行并提供增强的用户体验。也可以在 Internet Explorer 中查看。 |

## 说明

- Windows Forms 应用程序（或 WinForms 应用）是运行在用户 PC 上的传统 Windows 应用程序。为这类应用程序提供用户界面的 Windows 窗体包含 Windows Forms 控件，如标签、文本框、按钮和单选按钮，这些控件允许用户与应用程序进行交互。
- ASP.NET Web Forms 应用程序是运行在 Web 服务器上的传统 Web 应用程序，但其用户界面在客户端机器的浏览器中显示。
- ASP.NET MVC（模型-视图-控制器）应用程序是 .NET 家族中较新的成员。MVC 解决了 Web Forms 中被认为存在的弱点，例如关注点分离不足和单元测试困难等问题。
- 使用 C# 开发的 WPF（Windows Presentation Foundation）应用程序提供的增强用户体验是使用 XAML（可扩展应用程序标记语言）实现的。

## Visual Studio 和 .NET 编程语言

在本书中，你将学习如何使用 Visual Studio 2015 开发 Windows Forms 应用程序。在图 1-2 的第一个表中，你可以看到 Visual Studio 2015 有三种不同的版本，从免费的社区版到昂贵的企业版。

此表中的三个版本都包含第二个表中显示的所有四种编程语言。在本书中，你当然将学习如何使用 Visual C# 2015（读作“Visual C sharp”）来开发应用程序。为此，你需要获取 Visual Studio 2015 社区版。正如你将看到的，你可以使用此版本来完成本书中介绍的所有内容。

随 Visual Studio 2015 提供的另外三种语言是 Visual Basic、C++ 和 F#。与 C# 类似，Visual Basic 是一种可用于快速应用程序开发的语言。相比之下，Visual C++ 是 Microsoft 的 C++ 语言版本。Visual F# 是一种相对较新的语言，除了面向对象和过程式编程外，还提供函数式编程。

无论使用哪种语言，Visual Studio 2015 都提供可用于应用程序开发的集成开发环境（IDE）。Visual Studio 还包括 .NET Framework（读作“dot net framework”），它定义了执行 Visual C# 应用程序的环境。随着你阅读本章，你将了解更多关于这两者的内容。

Visual Studio 还包括 SQL Server 2014 Express LocalDB。LocalDB 是 SQL Server 家族中相对较新的成员，专为开发人员设计且无需任何管理。因此，它非常适合在自己的 PC 上测试数据库应用程序。

在此图中，你可以看到 Visual Studio 可以在运行 Windows 7 或更高版本的任何 PC 上使用。然后，使用 Visual Studio 开发的应用程序可以在运行 Windows XP 或更高版本的任何 PC 上运行，具体取决于应用程序使用的 .NET 组件。

## Visual Studio 2015 版本

| 版本 | 说明 |
|---|---|
| 社区版 | 一个免费、可下载的版本，可用于开发 Windows 桌面、Web、通用 Windows 和跨平台应用程序。它支持下面显示的编程语言，适合爱好者、学生以及构建非企业应用程序的开发人员。 |
| 专业版 | 专为构建各种类型应用程序的个人开发人员和小型团队设计。包括用于分析代码和与团队协作的工具。 |
| 企业版 | 专为任何规模的团队设计，他们希望构建复杂、可扩展的企业应用程序。 |

## Visual Studio 2015 支持的编程语言

| 语言 | 说明 |
|---|---|
| Visual Basic | 专为快速应用程序开发而设计 |
| Visual C# | 结合了 Java 和 C++ 的特性，适合快速应用程序开发 |
| Visual C++ | Microsoft 的 C++ 版本 |
| Visual F# | 结合了函数式、过程式和面向对象编程 |

## 可以运行 Visual Studio 2015 的平台

- Windows 7、Windows 8、Windows 10 或更高版本的 Windows

## 可以运行使用 Visual Studio 2015 创建的应用程序的平台

- Windows XP 和更高版本的 Windows，具体取决于应用程序使用的 .NET 组件

## 说明

- Visual Studio 2015 是一个产品套件，包括 .NET Framework 和集成开发环境（IDE）。
- .NET Framework 提供一个代码库，支持上面显示的所有四种编程语言。
- Visual Studio IDE 可以使用四种编程语言中的任何一种来开发应用程序。
- Visual Studio 2015 包括 SQL Server 2014 Express LocalDB，这是专为开发人员设计的 Microsoft SQL Server 2014 数据库管理系统的一个版本。

## .NET Framework

为了让你更详细地了解 .NET Framework，图 1-3 展示了其主要组件。如你所见，.NET Framework 提供了一组通用服务，使用 C# 等 .NET 语言编写的应用程序可以使用这些服务在各种操作系统和硬件平台上运行。.NET Framework 分为两个主要组件：.NET Framework 类库和公共语言运行时。

.NET Framework 类库由称为类的预先编写的代码段组成，这些类提供了开发 .NET 应用程序所需的许多功能。例如，Windows Forms 类用于开发 Windows Forms 应用程序。ASP.NET 类用于开发 Web Forms 应用程序。其他类则允许你处理数据库、管理安全性、访问文件以及执行许多其他功能。

虽然在此图中不明显，但 .NET Framework 类库中的类按层次结构组织。在此结构中，相关类被组织成称为命名空间的组。每个命名空间包含用于支持特定功能的类。例如，System.Windows.Forms 命名空间包含用于创建窗体的类，System.Data 命名空间包含用于访问数据的类。

公共语言运行时（CLR）提供执行使用任何 .NET 语言开发的应用程序所需的服务。之所以可能，是因为所有 .NET 语言都编译为一种公共中间语言，你将在图 1-5 中了解更多相关内容。CLR 还提供公共类型系统，用于定义所有 .NET 语言使用的数据类型。由于所有 .NET 应用程序都由 CLR 管理，它们有时被称为托管应用程序。

如果你是编程新手，可能无法完全理解此图，但这没关系。目前，你只需要了解 .NET Framework 的总体结构以及迄今为止介绍的术语。随着你阅读本书，此图将变得更加清晰，你也将更熟悉每个术语。

