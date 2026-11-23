

WCF 应用程序在第 43 章“Windows Communication Foundation”中有详细讨论。

## 使用 Visual Studio 2012 构建 WF 应用程序

另一种在从 Visual Studio 内构建应用程序时截然不同的应用程序样式是 Windows Workflow 应用程序类型。要查看示例，请在“新建项目”对话框的 Workflow 部分中选择 Workflow Console Application 项目类型。这将创建一个带有 Workflow1.xaml 文件的控制台应用程序。

构建使用 Windows Workflow Foundation 的应用程序时，你会发现高度依赖设计器视图。使用设计器，你可以创建变量，并将工具箱中的许多不同活动拖放到设计视图上。仔细查看工作流（参见图 17-57），你可以看到它由 while 循环、序列和基于条件的操作（例如 if-else 语句）组成。

![](img/9fdff676649c44eb6299d9627f96c2c3_525_0.png)

图 17-57

Windows Workflow Foundation 在第 45 章“Windows Workflow Foundation”中有详细介绍。

## 使用 Visual Studio 2012 构建 Windows Store 应用

Windows Store 应用可用一整套新的 Visual Studio 项目模板类别：Windows Store。Grid App (XAML) 模板已包含带示例数据的三个页面。使用此模板，你将在解决方案资源管理器中找到多个文件。Assets 文件夹包含一些预定义图标。Common 文件夹包含一些辅助类，例如可绑定对象的基类、转换器、挂起管理器以及感知布局更改的基页类。DataModel 文件夹包含生成示例数据的类，并且有一些带有代码隐藏的 XAML 页面。当你单击 Package.appxmanifest 文件时，将打开包清单编辑器（参见图 17-58）。此编辑器专用于 Windows Store 应用，可用于配置 UI 以定义名称和磁贴、功能和声明，以及应用程序的打包方式。

![](img/9fdff676649c44eb6299d9627f96c2c3_526_0.png)

图 17-58

运行应用程序（参见图 17-59），你可以看到该模板已根据 Windows Store 应用指南定义了格式和样式。显然，从这个模板开始比从头创建所有样式要容易得多。你可能已经知道一些是使用此项目模板开发的 Windows Store 应用。

![](img/9fdff676649c44eb6299d9627f96c2c3_526_1.png)

图 17-59

Windows Store 应用在第 31 章“Windows Runtime”和第 38 章“Windows Store 应用”中有更详细的介绍。

## 摘要

本章探讨了 .NET 环境中最重要的编程工具之一：Visual Studio 2012。本章大部分内容考察了该工具如何便于编写 C# 代码。

Visual Studio 2012 是编程世界中最易于使用的开发环境之一。Visual Studio 不仅使快速应用程序开发（RAD）变得容易实现，还使你能够深入了解应用程序创建的机制。本章重点介绍了使用 Visual Studio 进行重构、多目标、分析现有代码、创建单元测试以及使用 Fakes 框架。

本章还介绍了 .NET Framework 4.5 提供的一些最新项目，包括 Windows Presentation Foundation、Windows Communication Foundation、Windows Workflow Foundation，当然还有 Windows Store 应用。

第 18 章介绍应用程序部署。

## 部署

### 本章内容

- 部署要求
- 部署场景
- 使用 ClickOnce 进行部署
- Web 应用程序部署
- Windows 8 应用部署

### 本章 WROX.COM 代码下载

本章的 wrox.com 代码下载位于 http://www.wrox.com/remtitle.cgi?isbn=111814425 的“下载代码”选项卡中。本章的代码位于以下示例中：

- WPFsampleApp
- WebSampleApp
- Win8SplitApp
- Win8PackageSample

### 作为应用程序生命周期一部分的部署

当源代码编译完成且测试结束时，开发过程并未结束。此时，将应用程序交到用户手中的工作才刚刚开始。无论是 ASP.NET 应用程序、WPF 客户端应用程序，还是为 Windows 8 构建的应用程序，软件都必须部署到目标环境。

部署应在应用程序设计的早期阶段予以考虑，因为这可能会影响应用程序本身所使用的技术。

.NET Framework 使部署比过去容易得多。注册 COM 组件和向注册表写入新配置单元的痛苦已被消除。

本章探讨了应用程序部署的可用选项，既包括 ASP.NET 视角，也包括包括 Windows 8 应用在内的富客户端视角。

### 部署规划

通常，部署是开发过程中的事后考虑，可能会导致不愉快，甚至代价高昂的意外情况。为了避免部署场景中的麻烦，你应该在初始设计阶段规划部署过程。任何特殊的部署注意事项——例如服务器容量、桌面安全或程序集加载位置——都应从一开始就纳入设计，从而实现更顺畅的部署过程。

开发过程中应尽早解决的另一个问题是部署测试环境。虽然可以在开发人员系统上对应用程序代码和部署选项进行单元测试，但部署必须在类似于目标系统的环境中进行测试。这一点很重要，可以消除目标计算机上不存在的依赖项。例如，这可能是项目早期安装在开发人员计算机上的第三方库。目标计算机可能没有此库。很容易忘记将其包含在部署包中。在开发人员系统上测试不会发现错误，因为该库已经存在。记录依赖项有助于消除此潜在问题。

对于大型应用程序，部署过程可能很复杂。对部署进行规划可以在实际实施部署过程时节省时间和精力。

选择合适的部署选项必须像对待系统开发的其他任何方面一样谨慎并进行规划。选择错误的选项会使将软件交到用户手中的过程变得困难且令人沮丧。

### 部署选项概述

本节概述了 .NET 开发人员可用的部署选项。其中大多数选项将在本章后面部分更详细地讨论：

- **xcopy** — xcopy 实用程序允许你将程序集或一组程序集复制到应用程序文件夹，从而缩短开发时间。因为程序集是自发现的（即，描述程序集的元数据包含在程序集中），所以你不需要在注册表中注册任何内容。

    每个程序集都会跟踪其执行所需的其他程序集。默认情况下，程序集会在当前应用程序文件夹中查找依赖项。将程序集移动（或探测）到其他文件夹的过程将在本章后面部分讨论。

- **ClickOnce** — ClickOnce 技术提供了一种构建自更新 Windows 应用程序的方法。ClickOnce 使应用程序可以发布到网站、文件共享，甚至 CD。当应用程序进行更新和新构建时，开发团队可以将其发布到同一位置或站点。当最终用户使用应用程序时，它可以自动检查该位置以查看是否有可用更新。如果有，将尝试更新。

- **Windows Installer** — 当 ClickOnce 不起作用时，存在一些限制。如果安装需要管理员权限（例如，用于部署 Windows 服务），Windows Installer 可能是最佳选择。

- **部署 Web 应用程序** — 部署网站时，将使用 IIS 创建虚拟站点，并将运行应用程序所需的文件复制到服务器。使用 Visual Studio，你有多种复制文件的选项：使用 FTP 协议、访问网络共享，或使用多年前常用的 FrontPage Server Extensions (FPSE)。一种较新的技术是创建 Web Deploy 包，这将在本章后面部分讨论。

- **Windows 8 应用** — 这些应用可以从 Windows Store 部署，也可以通过从企业环境使用 PowerShell 脚本进行部署。从 Windows 8 应用创建包将在本章后面部分介绍。

