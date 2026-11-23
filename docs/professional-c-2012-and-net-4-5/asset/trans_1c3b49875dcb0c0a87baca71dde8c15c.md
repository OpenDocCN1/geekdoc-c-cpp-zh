

注意 第 41 章，“ASP.NET MVC”涵盖 ASP.NET MVC。

## ASP.NET Dynamic Data

使用 ASP.NET Dynamic Data 可以快速创建数据驱动的 Web 应用程序。使用 Entity Framework 和脚手架选项，可以以高效、快速的方式完成用于读取和写入数据的表单。ASP.NET Dynamic Data 并非创建表单的唯一方式；你还可以自定义表单和表单字段，以及应提供用于数据输入的类。

注意 第 42 章，“ASP.NET Dynamic Data”涵盖 ASP.NET Dynamic Data。

## ASP.NET Web API

ASP.NET Web API 提供了一种客户端与服务器之间简单通信的新方式——基于 REST 的样式。这个新框架基于 ASP.NET MVC，并使用控制器和路由。客户端可以根据 Open Data 规范接收 JSON 或 Atom 数据。

此新 API 的功能使其易于从使用 JavaScript 的 Web 客户端以及 Windows 8 应用中使用。

注意 由于 ASP.NET Web API 基于 ASP.NET MVC，因此此技术在第 41 章中介绍。

## Windows Presentation Foundation (WPF)

用于创建 Windows 桌面应用程序的两种可用技术是 Windows Forms 和 Windows Presentation Foundation。Windows Forms 由仅封装本机 Windows 控件的类组成，因此基于像素图形。Windows Presentation Foundation (WPF) 是基于矢量图形的较新技术。

WPF 在构建应用程序时使用 XAML。XAML 代表可扩展应用程序标记语言 (eXtensible Application Markup Language)。在 Microsoft 环境中创建应用程序的这种新方式于 2006 年引入，是 .NET Framework 3.0 的一部分。这意味着要运行任何 WPF 应用程序，需要确保客户端计算机上至少安装了 .NET Framework 3.0。当然，随着框架的更新版本，你将获得新的 WPF 功能。例如，在版本 4.5 中，功能区控件和实时塑造是众多新控件中的新功能。

XAML 是用于创建表示 WPF 应用程序所有可视方面和行为的表单的 XAML 声明。虽然你可以以编程方式处理 WPF 应用程序，但 WPF 是向声明式编程迈出的一步，而行业正朝着这个方向发展。声明式编程意味着，你不再通过在 C#、VB 或 Java 等编译型语言中编程来创建对象，而是通过 XML 类型编程来声明一切。第 29 章“核心 XAML”介绍了 XAML（它也用于 XAML 纸张规范、Windows Workflow Foundation 和 Windows Communication Foundation）。

第 35 章“核心 WPF”详细介绍了如何使用 XAML 和 C# 构建 WPF 应用程序。第 36 章详细介绍了使用 WPF 和 XAML 构建数据驱动的业务应用程序。打印和创建文档是 WPF 的另一个重要方面，在第 37 章“使用 WPF 创建文档”中介绍。

## Windows 8 Apps

Windows 8 以触控优先的 Windows 8 应用开启了新范式。对于桌面应用程序，用户通常会获得菜单和工具栏，并随应用程序一起获得界面框架（chrome），以了解接下来可以做什么。Windows 8 应用程序将重点放在内容上。界面框架应尽量减少到用户可以使用内容执行的任务，而不是用户拥有的不同选项。重点在于当前任务，而不是用户可能接下来做什么。这样，用户会根据应用程序的内容来记住它。内容无界面框架是这项技术的热门说法。

Windows 8 应用程序可以使用 C# 和 XAML 编写，并使用带有 .NET Framework 子集的 Windows 运行时。Windows 8 应用程序提供了巨大的新机遇。主要缺点是它们仅适用于 Windows 8 和更新的操作系统。

> 注意 第 38 章“Windows 8 UI”介绍了创建 Windows 8 应用程序。

## Windows Services

Windows 服务（最初称为 NT 服务）是设计为在基于 Windows NT 内核的操作系统中后台运行的程序。当你希望程序持续运行并准备响应事件，而无需用户显式启动时，服务非常有用。一个很好的示例是 Web 服务器上的 World Wide Web 服务，它会侦听来自客户端的 Web 请求。

使用 C# 编写服务很容易。System.ServiceProcess 命名空间中提供了 .NET Framework 基类，用于处理与服务相关的许多样板任务。此外，Visual Studio .NET 使你能够创建 C# Windows 服务项目，该项目使用 C# 源代码来实现基本的 Windows 服务。第 27 章“Windows 服务”探讨了如何编写 C# Windows 服务。

## Windows Communication Foundation

客户端和服务器之间融合的一种通信技术是 ASP.NET Web API。ASP.NET Web API 易于使用，但不提供 SOAP 协议等技术所提供的许多功能。

Windows Communication Foundation (WCF) 是一种功能丰富的技术，可提供一组广泛的通信选项。使用 WCF，你可以使用基于 REST 的通信，也可以使用基于 SOAP 的通信，并具备标准 Web 服务使用的所有功能，例如安全性、事务、双工和单向通信、路由、发现等。WCF 使你能够构建一次服务，然后仅通过更改配置文件，以多种方式（甚至不同协议下）公开此服务。你会发现，WCF 是连接不同系统的一种强大新方式。第 43 章“Windows Communication Foundation”详细介绍了这一点。你还可以在第 44 章“WCF 数据服务”和第 47 章“消息队列”中找到基于 WCF 的技术，例如 WCF 数据服务和带有 WCF 的消息队列。

## Windows Workflow Foundation

Windows Workflow Foundation (WF) 随 .NET Framework 3.0 的发布而推出，但经过良好的重新设计，许多人现在自 .NET 4 以来觉得它更易于使用。.NET 4.5 也有一些较小的改进。你会发现，Visual Studio 2012 在使用 WF 方面有了很大改进，使构建工作流和使用 C#（而不是之前版本中的 VB）编写表达式变得更加容易。你还可以找到新的状态机设计器和新活动。

> 注意 WF 在第 45 章“Windows Workflow Foundation”中介绍。

## C# 在 .NET 企业架构中的角色

新技术正在快速涌现。企业应用程序应该使用什么？有许多方面会影响决策。例如，现有应用程序是基于开发人员当前的技术知识开发的，该如何处理？能否将新功能与旧版应用程序集成？根据所需的维护工作量，也许重建某些现有应用程序并采用新技术是有意义的。通常，旧版和新技术可以在未来多年共存。客户端系统的要求是什么？.NET Framework 可以升级到 4.5 版，还是 2.0 是必需的？或者客户端上根本没有 .NET？

需要做出许多决策，而 .NET 提供了许多选项。你可以在客户端上使用 Windows Forms、WPF 或 Windows 8 风格的应用程序来使用 .NET。你可以在由 IIS 和 ASP.NET 运行时或 ASP.NET Web Forms 或 ASP.NET MVC 托管的 Web 服务器上使用 .NET。服务可以在 IIS 中运行，你也可以从 Windows 服务中托管服务。C# 为有兴趣构建强大的多层客户端-服务器应用程序的组织提供了绝佳的机会。

与 ADO.NET 结合使用时，C# 能够使用数据提供程序快速且通用地访问 SQL Server 或其他数据库等数据存储。ADO.NET Entity Framework 可以是将数据库关系映射到对象层次结构的一种简单方法。这不仅适用于 SQL Server，还适用于许多提供 Entity Framework 提供程序的不同数据库。返回的数据还可以使用 ADO.NET 对象模型或 LINQ 轻松操作，并自动呈现为 XML 或 JSON 以便在办公室内联网中传输。

为新项目建立数据库架构后，C# 提供了实现数据访问对象层的绝佳媒介，每个对象都可以提供对不同数据库表的插入、更新和删除访问。

因为它是第一种基于组件的 C 语言，C# 也是实现业务对象层的绝佳语言。它封装了组件间通信的混乱管道，使开发人员可以专注于将数据访问对象粘合在一起，以在方法中准确执行其组织的业务规则。

要使用 C# 创建企业应用程序，你需要为数据访问对象创建一个类库项目，为业务对象创建另一个项目。在开发过程中，可以使用控制台项目来测试类中的方法。极限编程的爱好者可以构建控制台项目，这些项目可以从批处理文件自动执行，以单元测试正常工作的代码未被破坏。

相关地说，C# 和 .NET 可能会影响你物理打包可重用类的方式。在过去，许多开发人员将大量类塞进单个物理组件中，因为这种安排使部署变得容易得多；如果出现版本问题，你知道该去哪里查找。因为部署 .NET 组件只需将文件复制到目录中，开发人员现在可以将类打包成更合理、离散的模块，而不会遇到“DLL 地狱”问题。

最后但同样重要的是，使用 C# 编写的 ASP.NET 页面是用户界面的绝佳媒介。因为 ASP.NET 页面会被编译，所以执行速度快。因为它们可以在 Visual Studio 2012 IDE 中调试，所以非常可靠。因为它们支持早期绑定、继承和模块化等完整的语言功能，所以使用 C# 编写的 ASP.NET 页面整洁且易于维护。

在 SOA 和基于服务的编程炒作之后，如今使用服务已成为常态。新的炒作是基于云的编程，Windows Azure 是 Microsoft 的产品。你可以在本地服务器或云中运行从 ASP.NET Web Forms、ASP.NET Web API 到 WCF 的一系列 .NET 应用程序。客户端可以使用 HTML 5 实现广泛覆盖，也可以使用 WPF 或 Windows 8 应用程序实现丰富功能。尽管有新技术和选项，.NET 仍然拥有繁荣的生命力。

## 摘要

本章内容广泛，简要回顾了 .NET Framework 的重要方面及其与 C# 的关系。它首先讨论了所有面向 .NET 的语言如何编译为 Microsoft 中间语言 (IL)，然后由公共语言运行时 (CLR) 编译和执行。本章还讨论了 .NET 的以下功能在编译和执行过程中的作用：

