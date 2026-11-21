

## ASP.NET 的两种主要技术

- ASP.NET Web Forms
- ASP.NET MVC

## 其他三种 ASP.NET 技术

- 带 Razor 的 ASP.NET Web 页面
- ASP.NET 动态数据实体
- ASP.NET 报告网站

## 技术功能说明

| ASP.NET | 说明 |
|---|---|
| Web Forms | 类似于 Windows 窗体的开发环境，在设计界面上带有控件。其重点是快速应用程序开发 (RAD)。 |
| MVC | 类似于 PHP 或经典 ASP 的开发环境。它使用模型-视图-控制器 (MVC) 设计模式和 Razor 模板引擎进行内联数据绑定。其重点是关注点分离和单元测试，并让开发人员完全控制 HTML。 |
| 带 Razor 的 Web 页面 | 使用 Razor 模板引擎进行内联数据绑定的 Web Forms 版本，无需使用 MVC 设计模式。它用于简单场景。 |
| 动态数据实体 | 使用 Entity Framework 和路由动态生成数据驱动网站的 Web Forms 版本。它用于简单场景。 |
| 报告网站 | 包含报告的 Web Forms 网站。 |

## 描述

- Microsoft 多年来开发了多种 ASP.NET 技术。最流行的两种是 ASP.NET Web Forms 和 ASP.NET MVC。
- Web Forms 是最古老、最成熟的技术。它通过让开发人员在设计界面上使用控件来构建网页，从而实现 RAD（快速应用程序开发）。
- MVC（模型-视图-控制器）相对较新，是 .NET 家族的一员。它解决了 Web Forms 中被认为存在的弱点，例如关注点分离不足和单元测试困难。
- 带 Razor 的 Web 页面、动态数据实体和报告网站是 ASP.NET 的最近新增内容。每种都有狭窄的适用范围。
- 因为 70% 或更多的 ASP.NET Web 开发是使用 Web Forms 完成的，所以本书将向您展示如何进行 Web Forms 开发。
- 因为其余约 30% 的 ASP.NET Web 开发是使用 MVC 完成的，所以本书的最后一章将介绍这种方法。然后，您可以决定是否需要为您的工作学习它。

## 开发 ASP.NET 应用程序的三种环境

图 1-6 显示了 ASP.NET 应用程序的三种开发环境。在独立环境中，一台计算机既充当客户端也充当服务器。在内联网环境中，客户端通过内联网连接到服务器。在 Internet 环境中，客户端通过 Internet 连接到服务器。

在所有三种环境中，客户端都需要支持 ASP.NET 4.5 开发的操作系统（如 Windows 7 或 8）、.NET Framework 4.5 和 Visual Studio 2012。由于 .NET Framework 4.5 随 Windows 7 和 8 以及 Visual Studio 2012 一起提供，因此您无需单独安装它。

对于服务器，您需要安装 IIS 作为应用程序服务器，以及像 SQL Server 这样的数据库管理系统。在独立环境中，您可能会使用随 Visual Studio 2012 提供的 IIS Express 和 SQL Server Express LocalDB。但在内联网或 Internet 环境中，您可能会使用完整版的 IIS 和 SQL Server。

在内联网环境中，服务器还需要 FPSE（FrontPage 服务器扩展）或 WebDAV（基于 Web 的分布式创作和版本控制），具体取决于服务器使用的 IIS 版本。FPSE 和 WebDAV 提供 Visual Studio 2012 用于与服务器上的网站通信的服务。不过，通常您不必担心这个，因为网络管理员会进行设置。

在 Internet 环境中，服务器还需要 FTP 服务器，用于在客户端计算机和服务器之间复制网站文件。FTP 服务器使用文件传输协议 (FTP) 执行复制操作，IIS 可以配置为既充当 FTP 服务器也充当 Web 服务器。同样，您通常不必担心这个，因为服务器管理员会进行设置。

此图中的表格显示 Visual Studio 2012 有多个版本可用。大多数专业开发人员将使用 Professional 或 Premium 版本。但大型开发团队可能会使用 Ultimate 版本，其中包括为架构师、开发人员和测试人员等专业开发角色提供功能。

一个免费的替代方案是 Visual Studio Express 2012 for Web。此版本专为个人开发人员、学生和爱好者设计，本书中您学到的几乎所有内容都适用于 Express 版本。但是，如果某些功能在 Express 版本中不工作或工作方式不同，相关图表将注明差异。

如果您是自学，您很可能会在独立环境中使用 Visual Studio 2012 Express for Web、IIS Express 和 SQL Server Express LocalDB 进行工作，这些都是免费的。如果您是在课程的计算机实验室中工作，您很可能会在内联网环境中工作，但也可能是 Internet 环境。要安装这些环境中所需的客户端软件，您可以按照附录 A 中的过程进行操作。

## 独立开发

![](img/5851b0288f4f8850a77a096ee3768af3_36_0.png)

- Windows 7 或更高版本
- .NET Framework 4.5
- Visual Studio 2012
- IIS Express
- SQL Server

## 内联网开发

![](img/5851b0288f4f8850a77a096ee3768af3_36_1.png)

- Windows Server 2008 R2 或更高版本
- .NET Framework 4.5
- IIS 7.0 或更高版本
- SQL Server
- FPSE 或 WebDAV

## Internet 开发

![](img/5851b0288f4f8850a77a096ee3768af3_36_2.png)

- Windows Server 2008 R2 或更高版本
- .NET Framework 4.5
- IIS 7.0 或更高版本
- FTP 服务器
- SQL Server

## Visual Studio 2012 的四个版本

| 版本 | 说明 |
| :--- | :--- |
| Visual Studio Express 2012 for Web | 用于 Visual Basic 或 C# Web 开发的免费版本 |
| Visual Studio Professional 2012 | 让您构建 Windows、Web、移动和 Office 应用。 |
| Visual Studio Premium 2012 | 面向个人或团队，包括用于测试、数据库部署以及变更和生命周期管理的基本工具。 |
| Visual Studio Ultimate 2012 | 面向团队，包括完整的测试、建模、数据库和生命周期管理工具。 |

## 描述

- 使用独立开发时，一台计算机既充当客户端也充当服务器。
- 使用内联网开发时，客户端通过局域网 (LAN) 与服务器通信。为此，服务器需要 FPSE（FrontPage 服务器扩展）或 WebDAV（基于 Web 的分布式创作和版本控制）。
- 使用 Internet 开发时，客户端通过 Internet 与服务器通信。为此，服务器需要 FTP 服务器。FTP 服务器使用文件传输协议 (FTP) 在客户端计算机和服务器之间传输文件。

## .NET Framework 的组件

由于您在开发应用程序时应基本了解 .NET Framework 的功能，图 1-7 总结了其主要组件。如您所见，此框架分为两个主要组件：.NET Framework 类库和公共语言运行时，这些组件为使用 Visual Basic 或 C# 等 .NET 语言编写的应用程序提供一组通用服务。

.NET Framework 类库由提供开发 .NET 应用程序所需的许多功能的类组成。例如，ASP.NET 类用于开发 ASP.NET Web 应用程序，而 Windows 窗体类用于开发标准 Windows 应用程序。其他 .NET 类让您可以使用数据库、管理安全性、访问文件并执行许多其他功能。

公共语言运行时（CLR）提供执行使用任何 .NET 语言开发的应用程序所需的服务。之所以可能，是因为所有 .NET 语言都编译为公共中间语言（IL），并存储在程序集中。

CLR 还提供公共类型系统，用于定义所有 .NET 语言使用的数据类型。这样，无论您使用哪种 .NET 语言开发应用程序，都可以使用相同的数据类型。

