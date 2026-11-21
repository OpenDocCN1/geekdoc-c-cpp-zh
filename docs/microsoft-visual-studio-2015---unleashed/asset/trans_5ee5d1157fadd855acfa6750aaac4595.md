

## 源代码

您可以从本书的网站下载与此书相关的所有源代码：www.informit.com/title/9780672337369

## 第一部分：Visual Studio 2015 简介

### 第1章 Visual Studio 2015 快速导览

- 本章内容
- Visual Studio 产品线
- 语言与框架
- .NET 应用程序的多种形态
- 开发 Windows 8/10 客户端
- 使用 ASP.NET 5 创建 Web 应用程序
- 为 Azure 编写代码
- 使用数据
- 编写移动应用

Visual Studio 2015 和最新版本的 .NET Framework 引入了新功能，以解决现代移动优先/云优先开发所面临的问题，例如跨平台开发、采用开放标准以及通过开源实现透明度。此最新版本还在为 Web、Windows、Office、数据库和移动应用程序编写代码时，持续改进现有的开发者体验。2015 版产品让开发者在构建用户所需的现代应用程序时，能够大幅拓展其能力范围。2015 版本的主要亮点包括以下内容：

- 代码编辑器中的开发者效率增强功能，包括触摸支持
- 面向 Windows、iOS 和 Android 的跨平台移动开发
- 使用 ASP.NET 5 进行现代统一的 Web 开发
- 云就绪集成，以简化开发和部署
- 集成面向 VB、C# 以及现在 TypeScript 的新开源“Roslyn”编译器
- 使用 Entity Framework 7 在 Web、Windows、Windows Phone 和 Windows Store 上进行更轻松、更快速的数据开发
- 用于 C# 和 JavaScript 的共享项目，以便在应用程序之间更轻松地共享代码
- 用于使用 XAML 创建精美用户界面 (UI) 的重新设计版 Blend
- 增强的 IDE 支持，用于使用面向对象的 TypeScript 语言（JavaScript 本身的超集）构建 JavaScript 解决方案
- 包括编译器、.NET Core、TypeScript、ASP.NET 等在内的许多 .NET 元素已开源

本章介绍 Visual Studio 2015 的核心构成和功能。我们首先帮助您梳理面向 .NET 开发者的产品选择。接着，我们将比较 .NET 编程语言。本章的其余部分将介绍面向 .NET 程序员的众多可能性，包括构建 Web、Windows、云、数据和移动应用程序。我们希望本章能为您提供足够的信息，让您全面了解使用 Visual Studio 构建解决方案时可用的资源。

### 注意

第一部分“Visual Studio 2015 简介”分为三个章节。本章概览了 Visual Studio 的方方面面。第2章“Visual Studio IDE”介绍如何安装工具、运行它以及创建第一个项目，同时也会让您熟悉 IDE 的基础知识。第3章“.NET 语言”是对 Visual Basic 和 C# 中编码结构的快速入门，同时也涵盖针对 .NET Framework 的一般性编程。

### Visual Studio 产品线

Visual Studio 产品有三个主要版本：Community、Professional with MSDN 和 Enterprise with MSDN。开发团队需要了解其开发项目和价格点所需的工具。从高层次来看，主要工具版本的区别如下：

- Visual Studio Community — 用于构建 Web、Windows、桌面和移动应用程序的免费全功能开发工具版本。此新版工具面向学习编码、开展开源项目和参加学术课程的开发者。
- Professional with MSDN — 包含 IDE 的核心功能，可使用所有 .NET 语言构建各类应用程序。面向希望构建商业或企业软件的专业开发者和团队。包含编写、调试和测试代码的支持。
- Enterprise with MSDN — 原名 Ultimate 版，Enterprise 版包含 IDE 的核心功能以及许多用于构建应用程序的高级工具。它在 Professional 版的基础上增加了额外的负载测试支持、架构工具、实验室管理、发布管理等功能。

### 注意

您可以在 https://www.visualstudio.com/products/compare-visual-studio-2015-products-vs 查看详细的产品对比。

Visual Studio 产品还有一个名为 Test Professional 的外围版本。它是专门面向测试人员的工具。您将在即将到来的章节中了解更多有关此产品的信息。

### Visual Studio Code

Microsoft 在 Visual Studio 2015 旁边发布了另一款开发工具。该工具名为 Visual Studio Code。它是一款免费工具，允许开发者在 Windows、Mac 和 Linux 上编写 Web 应用程序。.NET Framework 已实现跨平台；这就是允许开发者在这些其他平台上工作的工具。您可以在 https://code.visualstudio.com/ 上找到更多信息。

### Community 版

全新的 Visual Studio Community 2015 版是一款功能齐全的 IDE，与 Professional 类似，但面向学生、小型开发者团队和开源贡献者（而非企业团队）。此版本免费且可立即下载。请注意，Microsoft 还发布了 Visual Studio Community 2013 版。

以前的 Express 版本已停用。这些版本也是免费的，但功能受限。Community、学生和创业开发者会很高兴地了解到，此新版本几乎与 Professional 相同，只是有许可限制。

由于基于 Professional，Community 版让社区开发者能够使用 Visual Studio 中内置的强大生产力工具开发各类应用程序。同样重要的是，它确保 Community 版支持 Visual Studio 插件（现有超过 5,000 个），用于使用旨在提高生产力的社区扩展。它还允许开发者使用这一单一工具面向多个不同平台。

Community 版与 Professional 版（除许可和成本外）的主要区别在于，Microsoft 决定不将某些项目类型包含在 Community 版中。这些项目类型专门面向企业开发者。它们包括 SharePoint、Office、LightSwitch 和 Cloud Business Apps。这类解决方案超出了 Microsoft 认为学生、爱好者和小团体需要创建的解决方案范围。

### 注意

有关 Visual Studio Community 版（包括许可限制）的更多信息或下载，您可以访问 Microsoft 网站：https://www.visualstudio.com/products/visual-studio-community-vs。

### Professional 版

Visual Studio Professional 是大多数靠编写代码谋生的开发者的基础入门版本。Visual Studio Professional 提供所有语言支持（包括 VB、C#、F#、TypeScript、C++）；编写各类应用程序的能力，包括跨平台移动、Web 和 JavaScript、控制台、Windows、云、数据库、Office、SharePoint 等；以及更多功能。此版本提供构建专业应用程序所需的关键工具。以下是随 Visual Studio Professional（及更高版本）提供的重要功能：

- 单元测试和测试驱动开发
- 代码分析和代码度量
- 开发所有应用程序类型，包括 Windows、Web、移动、Office、SharePoint、云、SQL 等
- CodeLens，可在 IDE 中直接提供有关代码的引用、链接的项目（如错误）和更改等快速详细信息
- 性能和诊断中心
- 用于构建 XAML 界面的 Blend 工具
- 服务器资源管理器
- C# 和 Visual Basic 中的重构
- 用于数据库开发的 SQL Server Data Tools (SSDT)
- 代码审查工具（使用 Team Foundation Server 或 TFS 时）
- 更多功能

### 注意

本书仅针对 Visual Studio Professional。快速浏览本书即可了解使用此强大版本工具可以做什么的深度和广度。

### Enterprise 版

Visual Studio Enterprise 2015 面向构建企业和商业应用程序的专业开发者。它包含 Professional 中的所有功能，以及帮助开发者验证、测试和检查代码以解决常见问题的工具。它还包含旨在消除“无法复现”错误的调试工具。它提供用于创建 UML 模型和直观探索代码的架构工具。此产品版本是单一包中包罗万象的选项。以下列表突出了 Enterprise 版的功能：

- 高级性能和代码分析
- 用于查找和消除重复代码的 Code Clone 工具
- 单元测试代码覆盖率分析和桩
- 代码化 UI 测试
- 测试用例管理和探索性测试
- 测试实验室管理工具

