

## Visual Basic 的未来

在 .NET 采用周期早期，微软的新语言 C# 获得了大部分关注。然而，随着 .NET 采用率的提高，Visual Basic 的持续重要性也变得显而易见。微软已公开表示，它认为 Visual Basic 是开发者生产力是最高优先级之一的应用程序的首选语言。

Visual Basic 未来的开发将强调能够以最具生产力的方式访问整个 .NET Framework 范围的功能。过去，微软和其他公司常常“针对”不同的开发风格，随着 Visual Studio 2010 的发布，微软宣布 VB 和 C# 将遵循协同演进的过程。随着新语言功能的开发，它们将同时引入到 Visual Basic 和 C# 中。此版本是该过程的第一步，尽管目前尚未完成。

协同演进并不意味着语言看起来会相同，而是它们将支持相同的功能。例如，Visual Basic 拥有 XML 文本，但这并不意味着 C# 将获得完全相同的功能，因为 C# 可以通过现有框架类处理 XML。过去先在 Visual Basic 中引入功能，然后在下一个版本中让 C# 赶上，反之亦然的旧过程已经结束。随着新功能和特性的引入，它们将同时引入到 Visual Basic 和 C# 中。

如前所述，尽管更改尚未完成，下一版 Visual Basic 将与新版 Visual Studio 协调发布，C# 和 Visual Basic 的功能应完全相互映射，因为两者都将是一流的 .NET 开发语言。这符合 Visual Basic 作为开发者在现实世界中用于尽可能快速地创建业务应用程序的语言的传统角色。

.NET Framework 最重要的优势之一是它能够让应用程序使用大幅减少的代码来编写。在业务应用程序领域，目标是专注于编写业务逻辑，并尽可能消除例行编码任务。换句话说，在这种新范式中，最有价值的是编写健壮、实用的应用程序，而不需要编写大量代码。

Visual Basic 非常适合这种类型的开发，而这种开发构成了当今经济中软件开发的主体。此外，随着 Visual Basic 为此目的而不断完善和演进，它将变得更加适合。

## 本书适合人群

本书旨在帮助有经验的开发者学习 Visual Basic 2010。无论是刚开始从早期版本过渡，还是已经使用 Visual Basic 一段时间并需要深入理解的开发者，本书都提供了您所需的最常见编程任务和概念的信息。

《Professional Visual Basic 2010》对 Visual Basic 概念进行了广泛的介绍，但 .NET Framework 非常庞大和全面，没有一本书能涵盖所有内容。本书的重点是提供对 Visual Basic 开发者重要的关键技术的工作知识。它为开发者在任何这些领域工作提供了足够的知识，尽管开发者可以选择通过利用专门针对单一技术领域的书籍来增加他们的知识。

## 使用本书所需条件

虽然可以使用 .NET Framework 包含的命令行工具创建 Visual Basic 应用程序，但为了充分利用本书，您需要 Visual Studio 2010（标准版或更高版本），它包含 .NET Framework 4。您也可以改用 Visual Basic Express Edition，但在某些情况下，练习将无法工作，因为此受限版本中没有相应的功能和能力。此外，请注意以下事项：

- 您需要 .NET Framework 4，它会随您选择的任何版本的 Visual Studio 2010 一起安装。
- 某些章节使用 SQL Server 2008。您可以使用随 Visual Studio 2010 一起提供的 Microsoft SQL Express 运行示例代码。
- 第 7 章引用了单元测试工具，这些工具包含在 Visual Studio Professional Edition 或更高版本中。
- 几个章节使用 Internet Information Services (IIS)。IIS 是自 Windows XP 以来微软发布的每个操作系统的一部分，但在较新的操作系统上，您需要以管理员身份运行才能针对其进行开发。或者，您可以利用随 Visual Studio 2010 一起提供的开发服务器。
- 第 18 章使用 Expression Blend 3.0。Blend 可用于高级 MSDN 订阅，但您应该能够利用试用版来探索该章中描述的功能。
- 第 24 章探讨 SharePoint 开发。SharePoint 服务随 Windows Server 版本一起提供。完整的 Microsoft Office SharePoint Server 是需要许可证的产品，尽管 MSDN 所有者可以访问开发服务器。
- 第 25 章探讨 Visual Studio Tools for Office，因此为了利用针对 Office 套件构建的产品，您需要指定产品的副本。
- 附录 D 使用 MSMQ 处理排队事务。MSMQ 也随 Windows 一起提供，但默认未安装。
- 附录 E 探讨 Microsoft 开发者可访问的在线服务。Azure 提供试用期，以便您可以处理该章中的示例。

## 本书涵盖内容

第 1 部分，“语言构造和环境”——本书的前七章专注于 Visual Basic 开发者使用的核心语言元素和开发工具。本部分介绍 Visual Studio 2010、对象、语法和调试。

第 1 章，“Visual Studio 2010”——从您将使用 Visual Basic 10 的环境开始。本章介绍新重新设计的基于 WPF 的 Visual Studio 开发环境。通过介绍简单的 Windows 窗体项目并回顾调试器等关键功能，本章将帮助您为使用这个强大环境做好准备并熟悉它。

第 2 章，“对象和 Visual Basic”——这是探讨面向对象编程和 .NET Framework 在 Visual Basic 中作用的三章中的第一章。本章介绍对象、类型、类型转换、引用类型以及构成 Visual Basic 核心的关键语法的基础知识。

第 3 章，“自定义对象”——本章探讨创建对象，并描述它们如何适应 Visual Basic。从继承开始，您将创建简单类和抽象类，并学习如何创建其他类可以从中派生的基类。本章将面向对象开发的理论付诸实践。描述了四个定义面向对象的概念（抽象、封装、多态、继承），您将学习如何在设计和开发中应用这些概念来创建有效的面向对象应用程序。

第 4 章，“公共语言运行时”——本章探讨 .NET 平台的核心：公共语言运行时 (CLR)。CLR 负责管理为 .NET 平台编译的代码的执行。您将了解版本控制和部署、内存管理、跨语言集成、元数据和 IL 反汇编器。本章还介绍命名空间及其层次结构。提供了命名空间的说明和一些常见示例。此外，您将了解自定义命名空间，以及如何在项目中导入和别名现有命名空间。本章还探讨了 Visual Basic 中可用的 `My` 命名空间。

第 5 章，“使用 Visual Basic 进行声明式编程”——Windows Presentation Foundation、Windows Workflow (WF) 和 Silverlight 的引入为 .NET 带来了一种新语法：XML。XML for Application Markup Language（通常发音为“xamel”）是新声明式编程模型的核心。使用此模型，开发者描述他们想要的内容——例如，一个窗口。实现创建此窗口的代码从请求中抽象出来。如前所述，XAML 是几种新技术功能集的启用语法。本章介绍 XAML 语法的核心常见元素，以便利用此语法的其他章节拥有一个共同基线。

第 6 章，“异常处理和调试”——本章通过讨论 CLR 异常处理程序和 Try...Catch...Finally 结构，介绍了 Visual Basic 2010 中错误处理和调试的工作原理。还涵盖了错误和跟踪日志记录，以及如何使用这些方法来获取有关程序运行情况的反馈。

第 7 章，“测试驱动开发”——本章介绍了使用 Visual Studio 2010 和单元测试工具进行测试驱动开发 (TDD) 的概念。

第 II 部分，“业务对象和数据访问”——接下来的七章（第 8 章至第 14 章）探讨用于包含和访问数据的常见结构。这包括数组和集合、XML、数据库访问以及 Windows Communication Foundation (WCF) 服务等框架元素。这些章节专注于为应用程序收集数据。

第 8 章，“数组、集合、泛型”——本章重点介绍数组和集合，作为拥有一组相关项的基线。然后通过探索泛型来扩展这些基本结构。泛型随 .NET Framework 2.0 版引入，可实现强类型集合。与 .NET Framework 4 相关的重要新功能之一是将泛型支持扩展到包括协变。

第 9 章，“将 XML 与 Visual Basic 一起使用”——本章介绍了 .NET Framework 中有助于生成和操作 XML 的功能。我们描述了 .NET Framework 的 XML 相关命名空间，并详细考察了这些命名空间公开的部分类。本章还涉及一组利用 XML 的技术——具体来说，ADO.NET 和 SQL Server——然后详细描述了如何使用 LINQ to XML。

第 10 章，“ADO.NET 和 LINQ”——本章重点介绍您需要了解的 ADO.NET 对象模型，以构建灵活、快速且可扩展的数据访问对象和应用程序。探讨了 ADO 到 ADO.NET 的演变，并解释了构建 .NET 应用程序数据访问所需了解的 ADO.NET 中的主要对象。此外，本章深入探讨了 LINQ to SQL。LINQ 提供了轻松访问底层数据的功能——基本上是 ADO.NET 上的一层。Microsoft 将 LINQ 作为一个轻量级门面提供，为底层数据存储提供强类型接口。

第 11 章，“使用 Entity Framework 进行数据访问”——随 Visual Studio 2010 发布的主要增强功能之一是 Entity Framework (EF)。EF 代表 Microsoft 对实体关系建模 (ERM) 工具的实现。使用 EF，开发者可以生成类来表示在 SQL Server 中定义的数据结构，并在其应用程序中利用这些对象。

第 12 章，“使用 SQL Server”——本章描述了如何将 SQL Server 2008 与 .NET 应用程序一起使用。SQL Server 为您的应用程序提供强大的连接，本章解释了如何有效利用这个强大的数据库。

第 13 章，“服务 (XML/WCF)”——本章探讨构建面向服务组件的最新方式，这些组件允许通过多种协议进行基于标准的通信。WCF 是 Microsoft 对企业内外组件通信的最新解决方案。此外，本章回顾了 XML Web 服务的创建和使用。讨论了 CLR 提供的用于设置和使用 Web 服务的抽象类，以及支持 Web 服务的一些技术。还考察了使用任何分布式架构的一些缺点。

