# .NET Core 跨平台应用构建指南：C# 11 和 .NET 7.0 实现

# 献给

献给我的母亲莉莉娅·萨扎纳韦茨，以及纪念已故的父亲德米特里·萨扎纳韦茨，他不幸已不在人世。献给我的妻子奥尔加·萨扎纳韦茨

# 关于作者

Fiodar Sazanavets 是 Microsoft MVP（最有价值专家）和拥有十余年专业经验的高级软件工程师。他主要专注于 .NET 和 Microsoft 技术栈。他热衷于创建完全满足业务需求的精心制作的软件。他喜欢教导有志于成为开发者的人，并与开发者社区分享他的知识。

在整个职业生涯中，他在多个行业构建了各种类型和各种复杂程度的软件。这包括铁路乘客信息管理系统、分布式智能 IoT 设备集群、电子商务系统、金融交易处理系统等。

# 关于审稿人

- Vache Chek 目前是一名专注于后端和云计算的高级软件工程师。

自青少年时代起，科学和技术一直是他持续着迷的源泉，当时他 13 岁就在 Commodore 64 上将编程作为爱好。随着时间的推移，他对编程的热情日益增长，并最终将其作为职业。尽管是自学成才，但他发现提升技能最有效的方法是与他人分享知识。

- Kratika Jain 是一位充满热情的高级软件开发人员，渴望通过努力工作、注重细节以及出色的组织能力来为团队成功做出贡献，能够领导和管理多个项目，同时确保代码质量、安全性、设计模式和测试用例，并配合持续集成构建流程。她参与了敏捷项目管理，并使用 Asp.NET、MVC、.NET CORE、Entity Framework、SQL Server 以及软件模式和实践知识开发了后端应用程序。

# 致谢

我想感谢在我职业生涯中支持和指导过我的所有人。这包括 Dikaios Papadogkonas、Vache Chek、Ian Turner、Paul Eccleston、Frank Lawrence，以及我合作或协作过的所有其他人。

# 前言

欢迎阅读这本关于 C# 11 和 .NET 7 的书！如果您是一名软件开发人员，您可能已经听说过 C# 和 .NET，并且可能使用它们创建过桌面、Web 或移动应用程序。C# 是由 Microsoft 开发的现代面向对象编程语言，而 .NET 是一个用于为 Windows、Linux、macOS 和其他平台构建应用程序的强大且灵活的软件框架。

本书面向希望了解 C# 11 和 .NET 7 最新功能和改进的开发人员。无论您是初学者还是经验丰富的程序员，本书都将为您提供利用 C# 和 .NET 最新发展所需的知识和技能。

在本书中，您将了解 C# 11 的新语言特性，例如原始字符串文本、改进的日期处理以及使用泛型数学。您还将发现 .NET 7 的新 API 和改进，例如更直观的命令行界面、核心库中的新功能以及新的项目模板。

此外，本书将指导您使用 C# 11 和 .NET 7 开发实用应用程序。您将学习如何使用 ASP.NET Core 创建 Web 应用程序，使用 .NET MAUI 创建移动应用程序，并使用 Blazor 编译浏览器内代码。虽然这些技术并不新，但所有这些技术都已随着最新的 .NET 更新得到显著增强，本书将演示这些增强功能。

本书还将教您如何使用一些更高级的 .NET 工具。您将学习如何使用 ML.NET 构建和运行人工智能模型。您还将学习如何使用 .NET 的最新容器化功能构建分布式应用程序。

我希望您阅读本书能像我撰写它一样感到愉快。祝编程愉快！

第 1 章：熟悉 .NET 7 应用程序结构 - 向读者介绍 .NET 7，并提供一整套入门指南，即使您以前从未使用过 .NET。

我们将首先设置开发环境。由于您可以在 Windows、Mac 或 Linux 上构建 .NET 应用，您将了解可以在所选操作系统上安装哪些集成开发环境 (IDE) 或代码编辑器。

接下来，我们将基于控制台应用程序模板创建一个基本的 .NET 应用程序。创建应用程序后，我们将检查 .NET 项目的结构。然后我们将编写一些代码，以便熟悉基本的 C# 语法及其内置数据类型。

# 第 2 章：C# 11 功能概述

本章展示了 C# 11 中添加的许多令人兴奋的新功能，旨在让开发者的生活更轻松，使软件编写过程更高效。本章将展示所有这些功能。

我们将首先介绍结构体自动默认值，它允许基于结构体的对象将其属性值设置为其数据类型的默认值。这将防止意外抛出异常。接下来，我们将介绍泛型特性。此功能允许开发者在定义特性时使用 C# 的泛型功能。这使得在代码中使用注解变得更加容易。

接下来，我们将讨论序列模式匹配。此功能在比较集合时为开发者提供了更多灵活性。然后我们将转到语言的新字符串相关功能。这些包括新的原始字符串文本和多行插值字符串。我们将通过查看必需对象成员和静态接口成员来完成本章。

# 第 3 章：.NET 7 的新增功能

本章关注 .NET 平台本身添加的新功能，该平台由 SDK、生成工具和核心库组成。我们将首先了解 SDK 和生成工具的改进。这些领域的新功能包括命令行界面的改进、编译器优化等等。

然后我们将介绍来自 Microsoft 和 System 命名空间的核心库的各种改进。这些库中添加的新功能包括更好的可观测性改进、新的 JSON 功能、改进的 RegEx、使用 TAR 压缩的功能以及其他几项改进。最后，我们将了解 .NET 7 的弃用功能以及引入到平台中的重大更改。





# 第 4 章：MAUI 与跨平台原生应用程序

MAUI（代表 Multi-platform App UI）是一个框架，允许开发者构建可编译为在 Windows、Mac OS、iOS 和 Android 上运行的原生应用程序。该框架背后的意图是，同一代码库可用于构建任何平台的可执行文件。这包括台式计算机和移动设备。

在本章中，你将学习如何使用 MAUI 构建框架支持的任何类型的原生应用程序。你将学习如何设置代码库，以便随后能够将代码编译为任何类型的可执行文件。MAUI 支持的一些平台在可执行和不可执行的操作方面存在一些限制。在本章中，你将了解这些限制。

# 第 5 章：使用 Entity Framework 7 进行数据库访问

Web 应用程序的服务器端组件通常需要访问某种数据库。通常，这是通过对象关系映射器（ORM）完成的，ORM 抽象了数据库访问，并使直接在代码中操作数据成为可能。ASP.NET Core 自带自己的 ORM，称为 Entity Framework Core。在本章中，我们将了解此 ORM 的最新版本——Entity Framework 7。

在本章中，我们将首先考察 Entity Framework 7 设计用于处理的关系型数据库基础知识。然后，你将学习如何使用 ORM 本身。在 ASP.NET Core 应用程序内设置 ORM 有几种方法。在本章中，我们将逐一介绍：代码优先和数据库优先。

# 第 6 章：.NET 上的 Web 应用程序类型

向读者介绍 ASP.NET Core——.NET 上用于构建 Web 应用程序的主要框架。我们还将了解 ASP.NET Core 支持的各种 Web 应用程序类型。

首先，我们将从所有 ASP.NET Core 应用程序类型共有的 ASP.NET Core 基础知识入手。随后，我们将了解 Web API，这是一种为传入的 HTTP 请求提供 REST API 但没有任何 Web 页面的应用程序类型。然后，我们将转向模型-视图-控制器（MVC）应用程序，这类应用程序允许根据控制器操作和模型中的数据动态渲染 Web 页面。最后，我们将介绍 Razor Pages，这是一种 ASP.NET Core 应用程序类型，其中每个 Web 页面都有一个关联的服务器端对象。

# 第 7 章：.NET 上的 Blazor 与 WebAssembly

Blazor 是一个框架，允许开发者编写可在浏览器中执行的 .NET 代码。这可以通过两种方式实现——使用 Blazor WebAssembly 或 Blazor Server。

Blazor WebAssembly 应用程序被编译为可直接在浏览器中运行的可执行文件。它也可以托管在标准 ASP.NET Core 应用程序内。另一方面，Blazor Server 在服务器上运行其所有代码。在这种情况下，浏览器中的组件将通过 SignalR 与服务器上的代码进行实时通信。每种托管模型都有其优缺点，尽管代码会非常相似。本章概述了所有这些托管模型。

# 第 8 章：SignalR 与双向通信

介绍 SignalR——一个内置的 ASP.NET Core 库，允许客户端和服务器进行双向实时通信。本章展示了如何构建 SignalR 的服务器端组件，以及如何设置各种类型的客户端。

我们将介绍两种 SignalR 客户端——JavaScript 和 .NET。这两种客户端类型既可在浏览器中使用，也可作为独立应用程序使用。例如，JavaScript 是一种原生用于浏览器应用程序的语言。但是，借助 Node.js 等技术，它也可用于独立应用程序。.NET 主要用于独立应用程序。但借助 Blazor 等技术，它也可以在浏览器中执行。

# 第 9 章：ASP.NET Core 上的 gRPC

gRPC 是一种依赖于 HTTP/2 并实现高效消息交换的封装协议。本章演示了如何在 ASP.NET Core 上启用 gRPC 通信。我们将介绍 gRPC 的所有基本概念。你将学习 Protobuf，即 gRPC 使用的消息协议。你将学习如何使用 Protobuf 设置服务器端和客户端 gRPC 组件。

你将学习 gRPC 支持的所有四种调用类型，即一元调用、服务器流式调用、客户端流式调用和双向流式调用。最后，你将熟悉 Protobuf 支持的所有数据类型。

# 第 10 章：使用 ML.NET 进行机器学习

ML.NET 是一个库，允许开发者在 .NET 上相对容易地构建机器学习应用程序。例如，该库使选择 ML 算法并在 C# 代码中为其生成模型成为可能。然后，该模型可重复用于多种场景。

在本章中，你将学习如何使用 ML.NET。首先，我们将介绍其最基本的功能。然后，我们将使用其一些最流行的算法创建一些示例 ML 模型。随后，你将学习训练和评估 ML 模型的基础知识。你还将看到如何使用低代码模型构建器在图形用户界面中构建 ML 模型。

# 第 11 章：.NET 7 上的微服务与容器化

大规模应用程序通常作为相互关联的微服务部署，这些微服务可以单独扩展。通常，部署微服务的最佳方式是通过容器。这将确保每个服务无论部署在什么环境下都能保持一致的行为。因为它在自己的隔离环境中运行，所以不会受到主机操作系统上发生的任何进程的影响，除非已明确将其暴露给这些进程。

本章将向你展示如何将编排应用于 .NET 7 应用程序。它将引导你了解 .NET 7 Docker 容器镜像以及将 Docker 功能集成到 .NET 项目的过程。然后，你将学习容器编排的基础知识。为此，我们将了解 Docker Swarm 和 Kubernetes。

# 代码包和彩色图片

请按照链接下载本书的代码包和彩色图片：

https://rebrand.ly/4xyu60p

本书的代码包也托管在 GitHub 上，网址为 https://github.com/bppublications/Implementing-C-Sharp-11-and--NET-7.0。如果代码有更新，将在现有 GitHub 仓库中更新。

我们丰富图书和视频目录中的代码包可在 https://github.com/bppublications 上获取。请查看！

# 勘误

我们以 BPB Publications 的工作为荣，并遵循最佳实践以确保内容的准确性，为订阅者提供引人入胜的阅读体验。我们的读者是我们的镜子，我们利用他们的反馈来反思和改进在出版过程中可能发生的人为错误（如有）。为了保持质量，并帮助我们联系到可能因任何不可预见的错误而遇到困难的读者，请写信至：errata@bpbonline.com

BPB Publications 团队非常感谢您的支持、建议和反馈。

> 您知道吗，BPB 为每本出版的图书提供电子书版本，可供下载 PDF 和 ePub 文件？您可以在 www.bpbonline.com 升级到电子书版本，作为印刷书籍客户，您有权享受电子书副本的折扣。如需更多详情，请联系我们：business@bpbonline.com。
>
> 在 www.bpbonline.com，您还可以阅读一系列免费技术文章，订阅各种免费新闻通讯，并获得 BPB 图书和电子书的独家折扣和优惠。

# 盗版

如果您在互联网上发现我们作品的任何非法副本，我们将不胜感激，如果您能向我们提供位置地址或网站名称。请通过 business@bpbonline.com 联系我们，并附上材料链接。

# 如果您有兴趣成为作者

如果您在某个主题上有专业知识，并有兴趣撰写或参与编写图书，请访问 www.bpbonline.com。我们已与成千上万像您一样的开发者和技术专业人士合作，帮助他们将见解分享给全球技术社区。您可以提交通用申请，申请我们正在招募作者的特定热门主题，或提交您自己的想法。

# 评论

请留下评论。读完并使用本书后，为什么不在您购买的网站上留下评论呢？这样，潜在读者就可以看到并使用您公正的意见来做出购买决策。我们在 BPB 可以了解您对我们产品的看法，我们的作者也可以看到您对其图书的反馈。谢谢！

如需了解有关 BPB 的更多信息，请访问 www.bpbonline.com。

# 加入我们图书的 Discord 空间

加入本书的 Discord 工作区，获取最新动态、优惠、全球技术动态、新版本以及与作者的交流：
https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_14_0.png)





# 第 1 章

## 熟悉 .NET 7 应用程序结构

### 简介

自 2022 年 11 月起，.NET 7 是由微软开发和维护的名为 .NET 的跨平台软件开发框架的最新版本。虽然该框架支持多种编程语言，但最流行的 .NET 语言是 C#，而该语言的新版本 C# 11 是 .NET 7 的组成部分。

与其他一些软件开发平台相比，使用 .NET 7 的主要优势在于它可以在个人电脑上的任何主要操作系统上运行，这些系统包括 Windows、MacOS 和 Linux。特别是在这个版本（即 .NET 7）中，你将能够构建同时在个人电脑和移动设备上运行的应用程序。本书后面将介绍具体方法。

本书将教你如何使用 .NET 7 和 C# 11 的最新功能。无论你是经验丰富的 .NET 开发人员，还是最近才开始使用 C# 和 .NET，本书都将为你提供足够的相关知识，使你能够编写自己的 .NET 应用程序。

如果你之前使用过 .NET 和 C#，本书将为你介绍平台和语言的最新功能。如果你是 C# 初学者，你可以跟随本书学习，但首先应该熟悉基本的 C# 语法。本书的主要重点是展示 C# 11 和 .NET 7 的最新功能。不过，我们仍将简要回顾所有基础知识。此外，本章末尾将提供精心挑选的官方语言文档链接。因此，无论你是刚开始学习 .NET，还是已经是专精于 .NET 的经验丰富的软件工程师，都会发现本书很有价值。

### 结构

本章将讨论以下主题：

- 设置你的开发环境
- 创建 .NET 7 应用程序
- .NET 7 项目结构概述
- C# 11 基础知识和内置数据类型

### 目标

本章将重点介绍如何使用 .NET 7 模板设置开发环境并创建基本应用程序。然后，在创建初始项目后，我们将回顾一些 C# 基础知识。

后续章节将重点介绍 .NET 7 和 C# 11 的新增和出色功能。但在此之前，我们需要设置好基本依赖项。那么，让我们开始吧。

### 设置开发环境

要开始使用 .NET 7 和 C# 11 进行开发，你需要以下内容：

- 一台运行 Windows、MacOS 或 Linux 操作系统的合适机器
- .NET 7 SDK
- 合适的 IDE 或代码编辑器

如果你尚未安装这些先决条件中的任何一项，让我们一起了解需要执行的安装步骤。

### 合适的开发机器

由于 .NET 是一个跨平台软件开发框架，它可以在 Windows、Linux 或 MacOS 上运行。因此，运行这些操作系统之一的机器都很合适。.NET 还与多种 CPU 架构兼容。它可以与 Intel/AMD 或 ARM 配合使用。

关于处理能力、磁盘空间和内存大小，任何普通的消费级笔记本电脑或台式机都可以。你不需要一台性能过强的机器来运行 .NET 代码。不过，我建议使用至少配备 8 GB 内存的机器。

### .NET 7 SDK

.NET 软件开发工具包（SDK）包含 .NET 开发人员所需的一切，包括平台、编译器和所有支持工具。可以通过以下步骤安装最新的 .NET 7 SDK：

- 要获取 .NET 7 SDK，你需要访问以下页面：
  https://dotnet.microsoft.com/

- 进入页面后，你需要点击下载选项卡，如图 1.1 所示：

![](img/265a42bff2d6586a2228a1507e329219_28_0.png)
图 1.1：Microsoft .NET 页面上的下载选项卡

- 然后你将被带到下载页面，在那里你需要选择下载最新的 .NET 7 SDK，并确保选择的是 SDK 而不是运行时。.NET 7 运行时将允许你在机器上运行 .NET 7 应用程序，但你将无法构建它们。另一方面，SDK 包含运行时和你需要的所有开发工具，包括我们将在第 3 章《.NET 7 中的新增功能》中详细介绍的命令行界面（CLI）工具。

- 接下来，如果你尚未设置，我们将设置合适的 IDE 或代码编辑器。

### 设置代码编辑器或 IDE

无论你为应用程序开发选择代码编辑器还是 IDE，都无所谓。你可以两者都使用。而且无论做出什么选择，都能完成本书中的所有练习。不过，了解两者的区别会很有用，这样你可以决定哪种工具更适合你。

代码编辑器允许你编写代码并浏览代码。它附带多种代码格式和高亮显示，因此你的代码易于阅读。但这基本上就是代码编辑器功能的全部限制。通常，你需要使用一些外部工具或安装额外插件才能从源代码构建应用程序。然而，由于代码编辑器的功能有限，它们通常比 IDE 更轻量且加载速度更快。

集成开发环境（IDE）可以做代码编辑器能做的一切，并且功能更多。例如，从各种模板创建新项目、运行和调试应用程序，以及将源代码构建为可部署的应用程序，这些功能都开箱即用。而且所有这些都可以通过图形用户界面（GUI）进行管理。但这一切都是以性能为代价的。通常，IDE 安装速度较慢，会占用相当大的磁盘空间，并且加载速度明显比代码编辑器慢，尤其是在较慢的机器上运行时。

那么，使用 .NET 7 进行应用程序开发时，你应该选择哪一个呢？嗯，你可以根据个人偏好选择其中任何一个。如果你不介意通过随 .NET 7 SDK 提供的 CLI 来构建和测试应用程序，那么代码编辑器可能就足够了；如果你更喜欢使用 GUI 进行所有操作的便利性，并且不介意较长的加载时间和偶尔的性能下降，那么你可能应该使用 IDE。另外，如果你是初学者，我建议你使用 IDE。

现在让我们回顾一下哪些代码编辑器和 IDE 可以与 .NET 7 和 C# 11 配合使用。

### 安装合适的代码编辑器

如果你想使用简单的代码编辑器，那么选择就是 Visual Studio Code。而且无论你的开发机器运行哪种操作系统，都无所谓。Visual Studio Code 有适用于所有受支持操作系统的版本。

Visual Studio Code 可以从以下网页下载：https://code.visualstudio.com/download

然后你需要选择与你的操作系统和 CPU 架构相关的下载选项，如图 1.2 所示：

### 下载 Visual Studio Code

免费且基于开源构建。集成 Git、调试和扩展。

![](img/265a42bff2d6586a2228a1507e329219_30_0.png)
**图 1.2：** Visual Studio Code 下载页面

下载完成后，你只需按照所使用操作系统特定的安装说明进行操作即可。安装完成后，你需要为代码编辑器下载 C# 插件，以确保所有 C# 代码都能正确高亮显示。你可以立即执行此操作，也可以在首次使用编辑器打开任何带 .cs 扩展名的文件时按提示执行。如果你选择立即执行，则需要打开 Visual Studio Code 并点击左侧表示为包含四个方块的符号的扩展栏。然后，你只需


需要在搜索面板中输入 C# 并安装搜索结果中出现的第一个插件，如图 1.3 所示：

![](img/265a42bff2d6586a2228a1507e329219_31_0.png)

图 1.3 Visual Studio Code 中的 C# 扩展

这就是你开始构建应用所需的全部内容。但是，如果你更喜欢使用 IDE，那么你需要执行以下步骤。

## 安装合适的 IDE

安装 IDE 不像安装代码编辑器那么简单。无论你使用什么操作系统，Visual Studio Code 都是 .NET 开发唯一推荐的代码编辑器。但说到 IDE，不同的操作系统有不同的可用选项。选项可以总结如下：

- Windows
  - Microsoft Visual Studio 2022
  - JetBrains Rider
- MacOS
  - Microsoft Visual Studio 2022 for Mac
  - JetBrains Rider
- Linux
  - JetBrains Rider

因此，如你所见，唯一的共同 IDE 是 JetBrains Rider。但它也有自己的注意事项，因此可能不是每个人的最佳选择。事实上，此列表中的每个 IDE 都有自己的优缺点。我们将逐一检查每个选项，以便你可以决定选择哪个 IDE。

## Microsoft Visual Studio 2022

这是来自 Microsoft 的官方 .NET IDE。虽然它主要是为与 .NET 配合使用而设计的，但它支持一系列不同的平台、语言和技术。尽管名字如此，它与 Visual Studio Code 毫无关系。它们看起来不同，感觉也不同。两者之间唯一的共同点是两者都由 Microsoft 制作，并且两者都可用于编写代码。

它附带了你需要的所有工具。你也可以免费获得它，因为它有所谓的社区版。还有高级专业版和企业版，你需要为其购买许可证。它们比免费的社区版附带更多的工具。但是，即使是社区版也附带了开发 .NET 应用程序所需的足够工具。你绝对不需要比社区版更多的东西来跟随本书中的练习。

使用 Visual Studio 2022 相对于任何其他 IDE 的最大优势是它会随 .NET 更新保持最新。因此，每当 .NET SDK 更新时（即使只是预览版），Visual Studio 的更新会立即提供以使其兼容。因此，你可以确信你的 IDE 始终能够处理最新的 .NET 功能。

要下载 Visual Studio 2022，你可以通过以下链接访问其官方页面：https://visualstudio.microsoft.com/downloads/

你将看到以下屏幕，如图 1.4 所示，你可以在其中选择要下载的版本。如果你不确定需要哪个版本，请选择 Community 选项。如果你需要，以后随时可以升级。

## Downloads

![](img/265a42bff2d6586a2228a1507e329219_32_0.png)

图 1.4: Visual Studio 2022 下载页面

一旦下载开始，你只需按照安装说明操作即可。但你需要注意，下载和安装可能都需要一段时间，因为 Visual Studio 2022 是一个相当庞大的 IDE。

尽管 Visual Studio 2022 为你提供了所需的所有工具，但主要的注意事项是它仅适用于 Windows。有一个名为 Visual Studio for Mac 的 IDE，但尽管名字如此，它并不是同一 IDE 的 Mac 版本。它是完全不同的软件。这就是我们接下来要看的内容。

## Microsoft Visual Studio 2022 for Mac

如果你使用 Mac 而不是 Windows，Visual Studio 2022 for Mac 可能是一个不错的 IDE 选项。这个 IDE 附带了构建 .NET 应用程序所需的足够工具，但它比 Visual Studio 2022 的 Windows 版本更基础。此外，IDE 的 GUI 看起来完全不同，因此如果你之前在 Windows 上使用过 Visual Studio，现在切换到 Mac，你需要一些时间来适应它。

使用 Visual Studio for Mac 的另一个注意事项是，它的开发在某种程度上滞后于 Visual Studio for Windows 的开发。它也没有跟上 .NET 的演进。有时你甚至需要等待几个月才能开始使用任何新的 .NET 功能。有时，在这个 IDE 中使用任何新的 .NET 功能的唯一方法是安装它的预览版，作为一种尚未获得官方发布签署的软件，可能会有一些错误。

你可以从其官方页面下载 Visual Studio for Mac，可以通过以下链接访问：

```
https://visualstudio.microsoft.com/vs/mac/
```

由于这个 IDE 只有一个版本，你将看到一个单独的下载按钮，如图 1.5 所示：

![](img/265a42bff2d6586a2228a1507e329219_33_0.png)

图 1.5: Visual Studio 2022 for Mac 下载页面

然后你只需按照下载和安装说明操作，这些说明应该不言自明。还有第三个 IDE 选项。有一个由 JetBrains 制作的名为 Rider 的 IDE。无论你使用什么操作系统，它都值得检查。

## JetBrains Rider

Rider 相对于任何其他 IDE 的主要优势是它默认附带大量内置工具。它会自动查找潜在的问题代码，并提供重构建议。它能够反编译第三方库，因此你将能够看到它们最初编写的代码。列表还在继续。

如果你是 Windows 用户，那么你将以相对较低的价格获得比 Visual Studio 更丰富的 IDE。如果你是 Mac 用户，这一点会更加明显。如果你碰巧是 Linux 用户，这将是你唯一的选择。无论你在什么操作系统上运行它，IDE 的外观和功能都将相同。

但是，它也有自己的注意事项。但我只能想到两个。它没有免费版本。在最初的 30 天试用期后，你必须购买许可证。但是，它的价格通常比 Visual Studio 的专业版或企业版更便宜。第二个注意事项是，由于它是由第三方而非 Microsoft 制作的，当新的 .NET SDK 更新发布时，它有时会稍微滞后。但是，Rider 开发团队倾向于工作迅速，因此这些延迟通常不会很大。它倾向于比 Visual Studio for Mac 更新得更快。

Rider 可以从其官方下载页面获得，可以通过以下链接找到：

```
https://www.jetbrains.com/rider/
```

网页应该会自动检测你使用的操作系统，因此你将看到特定于你操作系统的下载链接：

![](img/265a42bff2d6586a2228a1507e329219_34_0.png)

图 1.6: Rider 下载页面

然后你所要做的就是按照说明操作。

到现在为止，你已经选择并安装了适合你的 IDE 或代码编辑器。现在，我们准备好开始创建我们的第一个 .NET 7 应用程序并检查其结构。

## 创建 .NET 7 应用程序

当你编写 .NET 应用程序时，你将使用项目和解决方案。项目是一组代码文件，稍后将构建成单个可执行文件或单个引用库。这些文件构成一个应用程序。应用程序可以由单个可执行文件组成，也可以有主可执行文件以及一些提供额外功能的其他文件。后者类型的文件称为库，可以在不同的应用程序之间共享。库在源代码中也由项目表示。

解决方案是将多个项目保持在一起的东西。它由带有 .sln 扩展名的文件表示，该文件放置在源代码中的项目文件夹旁边。虽然你不严格需要解决方案，但如果你使用 IDE，拥有一个是有帮助的，因为它会使管理和组织相关项目变得更加容易。

项目和解决方案都可以通过 CLI 或 IDE GUI 创建。在本节中，我们将介绍这两种方法。在本书的后面部分，我们将主要使用 CLI 命令，因为它们在所有操作系统上都相同。此外，.NET CLI 随 .NET SDK 一起提供，因此如果你安装了 SDK，你也就拥有了 CLI。

### 通过 CLI 创建应用程序

.NET 应用程序最基本的类型称为控制台应用程序。它没有任何 GUI。它与外部世界交互的唯一方式是通过文本界面，例如 CMD、PowerShell、Terminal、Shell 等提供的界面。由于它非常基础，它是我们演示的完美应用程序类型。

现在，我们将继续创建我们的解决方案。为此，你可以打开任意命令行终端，创建一个你想放置解决方案的文件夹，导航到该文件夹，并执行以下命令：

```
dotnet new sln
```

这将在该文件夹内创建一个与文件夹同名并带有 .sln 扩展名的文件。因此，假设你的文件夹名为 BasicApp，解决方案文件将命名为 BasicApp.sln。

现在，我们将创建一个项目。为了演示目的，我们将其命名为 BasicConsoleApp。我们将通过执行以下命令来完成：

```
dotnet new console -o BasicConsoleApp
```




控制台参数用于指示我们正在使用控制台应用程序模板。-o 参数表示输出。这是我们用来指定项目名称的位置。

执行此命令后，您应该在解决方案文件夹中得到一个名为 BasicConsoleApp 的文件夹。在其中，您将看到两个文件：BasicConsoleApp.csproj 和 Program.cs。带有 .csproj 扩展名的文件是项目文件，它向编译器提供项目信息。它包含各种 XML 属性，包括 .NET 版本。并且，只要您安装了版本 7 的 SDK，它就会被自动选中。您的项目文件应如下所示：

```
<Project Sdk="Microsoft.NET.Sdk">

<PropertyGroup>
<OutputType>Exe</OutputType>
<TargetFramework>net7.0</TargetFramework>
<ImplicitUsings>enable</ImplicitUsings>
<Nullable>enable</Nullable>
</PropertyGroup>
</Project>
```

Program.cs 文件是应用程序的入口点。它包含应用程序启动时首先执行的 C# 代码。默认情况下，它将只是向控制台输出 Hello World! 消息，其内容如下：

```
// See https://aka.ms/new-console-template for more information
Console.WriteLine("Hello, World!");
```

您现在可以将此项目添加到解决方案中。为此，您需要导航到解决方案文件夹并执行以下命令：

```
dotnet sln add BasicConsoleApp/BasicConsoleApp.csproj
```

## 通过 IDE GUI 创建应用程序

在我们的示例中，我们将在 Windows 上使用 Visual Studio 2022。但无论您使用哪个 IDE，过程都会非常相似。GUI 的外观会不同。一些标签也会不同。但原则是相同的。

首先，您需要打开 IDE 并从菜单中选择允许创建新项目的选项，如图 1.7 所示：

![](img/265a42bff2d6586a2228a1507e329219_37_0.png)

图 1.7：从 Visual Studio 2022 创建新项目

然后，您需要将 Console App 选择为项目模板，如图 1.8 所示。但请确保选择其 C# 版本，因为此项目模板也提供其他语言版本。

![](img/265a42bff2d6586a2228a1507e329219_37_1.png)

图 1.8 Visual Studio 2022 中的 Console App 模板

然后，您将经历各种屏幕，系统会要求您为项目和解决方案提供名称并选择框架版本（应为 .NET 7）。不同 IDE 的具体操作略有不同。例如，以下是 Visual Studio 2022 中命名屏幕的外观：

![](img/265a42bff2d6586a2228a1507e329219_38_0.png)

图 1.9：为您的解决方案和项目命名

然后，如果您在所有其余设置中保留默认值并按照流程一直走到底，解决方案和项目都将为您创建，IDE 将自动打开解决方案。它应该看起来类似于图 1.10：

![](img/265a42bff2d6586a2228a1507e329219_38_1.png)

图 1.10：在 Visual Studio 2022 中打开的解决方案

现在，既然我们的解决方案已准备就绪，可以开始为其添加一些有用的功能了。

## .NET 7 项目结构概述

为了演示 .NET 7 项目结构，我们将为应用程序添加一些有意义的功能。完整示例可通过以下 URL 找到：

https://github.com/fiodarsazanavets/a-complete-guide-to-implementing-csharp-11-and-dotnet7/tree/main/Chapter-01

## 添加结构体对象

首先，我们将在 BasicConsoleApp 项目文件夹中创建一个 Customer.cs 文件。文件内容如下：

```
namespace BasicConsoleApp;

public struct Customer
{
    public Customer(string name)
    {
        Name = name;
    }

    public string Name { get; set; }
    public short Age { get; set; }
    public int Id => randomId;

    private int randomId = (new Random()).Next();
}
```

让我们使用此示例来回顾基本 C# 语法。我们以命名空间声明语句开始文件。C# 中的命名空间用于模块化。如果您的对象需要协同工作，则将它们分配给同一命名空间，然后您就可以引用该命名空间以使用分配给它的自定义数据类型。

在我们的示例中，我们创建的 Customer 数据类型是一个结构体。C# 支持其他对象类型，例如 class 和 record。我们将稍后回顾它们之间的区别。但目前，我们选择将对象用作结构体，以演示 C# 11 的最新结构体特定功能之一。

我们的 **Customer** 对象具有一个构造函数，接受类型为 string 的 name 参数。这允许在创建 Customer 实例时立即为 **Name** 属性赋值。它还有另外两个属性：**Age** 和 **Id**。**Age** 属性是 short 整数。默认情况下，其值将为 0。这演示了 C# 11 中添加的一个新功能。如果构造函数中未设置任何属性，则它们将自动设置为默认值，对于 short 数据类型，该值为 0。但是，这仅适用于结构体对象类型。在 C# 11 之前，这会引发编译错误，因为在构造函数内部的代码块执行之前，所有属性都必须赋值。

另一个属性 Id 是一个只读属性，在创建对象实例后无法更改。它从 **randomId** 字段获取值，该字段被分配了一个随机值。并且，由于该字段是私有的，它对该对象外部不可见。对象的其他成员都标记为 public。对象成员定义开头的这个关键字称为访问修饰符。

## 添加接口和类

接下来，我们将 **CustomerRepository.cs** 文件添加到项目文件夹中，并将以下接口定义插入到该文件中作为第一件事：

```
namespace BasicConsoleApp;

public interface ICustomerRepository
{
    int Count { get; }

    void AddNewCustomer(Customer customer);
    Customer GetCustomer(int id);
    Customer GetCustomer(string name);
    IEnumerable<Customer> GetCustomers();
    IEnumerable<Customer> GetCustomers(string nameMatch);
}
```

与之前一样，我们在文件顶部添加了命名空间定义。因为我们使用的命名空间与在 **Customer** 结构体中使用的相同，所以不需要向文件中导入任何其他命名空间。我们可以隐式访问任何使用相同命名空间的对象。

接口不是功能对象，因此不能直接使用。它们充当对象定义的契约。接口为实现该接口的对象必须拥有的所有公共成员提供签名。否则，代码将无法编译。这就是为什么接口成员中既没有主体也没有访问修饰符的原因。

但是，您可以将接口作为字段、属性、方法和变量的返回数据类型。如果这样做，则任何实现此接口的对象都可以分配给它。我们在这里确实有这样的示例。我们的 GetCustomers 方法的两个版本都将 IEnumerable 作为其数据类型。IEnumerable 是一个内置接口，旨在由集合实现。在我们的案例中，只要实现此接口，我们就可以返回任何具体集合类型。

接下来，我们将以下类定义添加到文件中：

```
internal class CustomerRepository : ICustomerRepository
{
    private readonly List<Customer> customers;

    public CustomerRepository()
    {
        customers = new List<Customer>();
    }

    public int Count => customers.Count;

    public void AddNewCustomer(Customer customer)
    {
        customers.Add(customer);
    }

    public Customer GetCustomer(int id)
    {
        return customers.SingleOrDefault(c => c.Id == id);
    }

    public Customer GetCustomer(string name)
    {
        return customers.SingleOrDefault(c => c.Name == name);
    }
}
```





```
public IEnumerable<Customer> GetCustomers()
{
    return customers;
}
```

```
public IEnumerable<Customer> GetCustomers(string nameMatch)
{
    return customers.Where(c => c.Name.Contains(nameMatch));
}
}
```

这个类实现了我们之前定义的接口，因为在类名后面有一个冒号，后面跟着接口名称。在 C# 中，在这个上下文中，冒号被用作实现或继承运算符。

你可能还注意到，该类的访问修饰符是 internal 而不是 public。两者之间存在差异。public 访问修饰符使对象对每个其他对象可见，无论是在你的项目内部还是在引用你的项目的任何项目中，而 internal 修饰符将可见性限制为仅存在于同一项目中的对象。在实现接口时，你可以从较低的限制级别转到较高的级别，但不能反过来。我们的示例通过一个 public 接口被一个 internal 类实现来演示这一点。

接下来，我们有一个私有只读的 Customer 对象列表。当我们使用只读修饰符时，字段的值只能在字段声明时或在对象的构造函数内部实例化。我们稍后不能为该字段赋予新值。

之后，我们只是为之前在接口中定义的所有成员提供实现。请注意，我们有一些重复的方法名称。但这没关系，因为它们有不同的签名。方法签名由名称、返回数据类型和输入参数的组合定义。能够定义具有相同名称和相同数据类型但不同参数的方法被称为多态性。

所以，我们正在实现以下接口成员：

- **Count:** 它返回客户列表的当前计数。
- **AddNewCustomer(Customer customer):** 它接受一个 Customer 对象作为输入参数，并将其添加到客户列表中。
- **GetCustomer(int id):** 它根据 id 输入参数检索单个 Customer 条目。
- GetCustomer(string name): 它按名称检索单个 Customer 对象。
- GetCustomers(): 它返回客户列表中的所有条目。
- GetCustomers(string nameMatch): 它仅返回客户列表中名称包含特定模式的那些条目。

后两个方法演示了如何在返回类型定义为接口时返回具体实现。这两个方法的返回类型都是 IEnumerable。但我们返回的是 List。我们可以这样做是因为 List 数据类型恰好实现了 IEnumerable。

## 修改应用的入口点

接下来，我们将替换 Program.cs 文件的内容。我们将先删除其中现有的内容。然后，我们将添加以下代码：using BasicConsoleApp;

```
// Creating a repository
var customerRepository = new CustomerRepository();

// Creating Customer objects
var customer1 = new Customer("John Smith");
var customer2 = new Customer("David Smith");
var customer3 = new Customer("Gary Rogers");
```

因此，由于 Program.cs 类没有任何命名空间定义，我们需要导入刚刚创建的对象的命名空间。为此，我们应用一个 using 语句，后跟命名空间名称。

然后我们创建一个 CustomerRepository 对象的实例，并将其存储在 customerRepository 变量中。之后，我们创建三个 Customer 对象的实例，并将它们存储在命名的变量中。变量是内存中的临时数据存储。它通常由 var 关键字定义。但是，你也可以提供显式数据类型而不是使用此关键字。但是，在大多数情况下，建议使用 var。

然后我们将添加以下代码，其中我们修改一些 Customer 对象中的数据，然后将它们全部插入到 customerRepository 中：

```
// Applying additional data
customer1.Age = 30;
customer2.Age = 21;
```

```
// Adding customers to the repository
customerRepository.AddNewCustomer(customer1);
customerRepository.AddNewCustomer(customer2);
customerRepository.AddNewCustomer(customer3);
```

最后，我们将以下代码添加到文件中，其中我们将尝试从 CustomerRepository 提取 Customer 对象实例的不同方法：

```
// Extracting data from the repository
Console.WriteLine("The following data has been obtained while iterating through all customers:");

foreach (var customer in customerRepository.GetCustomers())
{
    Console.WriteLine($"""
    Customer Id: {customer.Id},
    Customer Name: {customer.Name},
    Customer Age: {customer.Age}

    """);
}
```

```
// Extracting filtered data
Console.WriteLine("The following data has been obtained while iterating through customers while filtering by 'Smith' in name:");

foreach (var customer in customerRepository.GetCustomers("Smith"))
{
    Console.WriteLine($"""
    Customer Id: {customer.Id},
    Customer Name: {customer.Name},
    Customer Age: {customer.Age}

    """);
}
```

```
// Extracting a single customer by name
Console.WriteLine("The following data was returned for David Smith:");
var specificCustomer = customerRepository.GetCustomer("David Smith");

Console.WriteLine($"""
Customer Id: {specificCustomer.Id},
Customer Name: {specificCustomer.Name},
Customer Age: {specificCustomer.Age}

""");
```

这个示例展示了添加到 C# 11 的另一个新语言特性，即多行字符串文本。如果你用三个双引号符号包裹字符串值，那么你在其中写的任何内容都将被视为文本字符而不是特殊的 C# 字符。但是，如果你在开头放置一个 $ 美元符号，你仍然可以将其与插值字符串功能结合使用。这将允许你将代码中的数据插入到字符串中。为此，你需要在字符串内将代码包裹在花括号中。

我们现在可以启动应用程序，可以通过右键单击 IDE 并选择运行选项，或者在项目文件夹内执行以下命令来完成：
dotnet run

我们应该期望看到以下结果：

![](img/265a42bff2d6586a2228a1507e329219_45_0.png)

图 1.11：我们应用程序的输出

如我们在这里所见，Gary Rogers 的年龄是 0。这是因为我们没有为这个特定客户显式设置年龄。它只是被初始化为其数据类型的默认值，恰好是 0。这证明了将结构体属性自动初始化为其默认值的机制已经生效。

接下来，我们将简要回顾 C# 及其内置数据类型的基础知识。如果你刚刚开始成为 C# 程序员的旅程，还将提供各种在线文档来源的链接，以便你可以更详细地学习 C# 语法的基础知识。

## C# 11 基础知识和内置数据类型

许多 C# 语言特性自语言初始版本以来就已存在，其中许多仍然相关。然而，随着时间的推移，C# 不断发展，一些旧功能已过时，因为发明了更好的做法。语言的某些部分也改变了其范式。例如，string 数据类型曾经是值类型，这意味着如果你将其用作参数，只传递它的值。因此，如果参数在传递进去的方法内部被修改，原始字符串变量不会被修改。但是，自 C# 10 以来，string 现在是引用类型。这意味着当它作为参数传递时，在传递进去的方法内部对参数所做的修改会导致这些修改应用到原始变量。

仍然有各种方法将旧行为应用到行为已更改的语言部分。此外，旧的做法在语言中仍然可用，以使其与旧版本向后兼容。但在我们的示例中，我们将纯粹关注 C# 11 中事物的工作方式。我们将先列出所有内置数据类型。

## 内置数据类型

内置数据类型是语言原生支持的数据类型。即使没有任何额外库，这些类型在语言中也可用。

每种数据类型都有一个默认值。因此，如果你使用特定类型的变量、字段或属性，并且没有显式设置值，将使用默认值。

C# 中的数据类型也可以分为值类型或引用类型。当你使用值类型并将此类型的变量传递到方法时，只会将该变量的值传递给方法，而不是变量本身（除非你显式选择使用 ref 关键字按引用传递变量）。当你使用引用类型并将其传递到方法时，传递的是引用


传递的是整个变量，而不仅仅是它的值。因此，如果变量在方法内部被修改，你的原始变量也会被修改。

下表显示了 C# 中可用的所有内置数据类型：

| 名称 | 描述 | 引用或值类型 | 默认值 |
|:---|:---|:---|:---|
| bool | 布尔值的表示形式，可以是 true 或 false。 | 值类型 | false |
| byte | 由 8 位组成的单个字节的表示形式。如果转换为十进制，可接受 0 到 255 范围内的值。 | 值类型 | 0 |
| sbyte | 由 8 位组成的单个字节的表示形式。与 byte 的区别在于它接受的值的范围，如果转换为十进制，则在 –128 到 127 之间。 | 值类型 | 0 |
| char | 单个字符。 | 值类型 | '\0' |
| decimal | 支持高精度小数分数的数值数据类型。 | 值类型 | 0.0M |
| float | 支持小数分数的数值数据类型。它比 double 小，但精度要低得多。 | 值类型 | 0.0F |
| double | 与 float 类似的数值数据类型，但精度是 double 的两倍，大小也是 double 的两倍。 | 值类型 | 0.0D |
| int | 不支持小数点且大小为 16 位的数值。 | 值类型 | 0 |
| uint | 不支持小数点和负值的数值。大小为 16 位。 | 值类型 | 0 |
| nint | 指向包含整数值的内存位置的指针。 | 值类型 | 0 |
| nuint | 指向包含无符号整数值的内存位置的指针。 | 值类型 | 0 |
| long | 不支持小数点且大小为 64 位的数值。 | 值类型 | 0 |
| ulong | 不支持小数点和负值的数值。大小为 64 位。 | 值类型 | 0 |
| short | 不支持小数点且大小为 32 位的数值。 | 值类型 | 0 |
| ushort | 不支持小数点和负值的数值。大小为 32 位。 | 值类型 | 0 |
| string | 任意文本的表示形式。 | 自 .NET 6 起为引用类型。此前曾是值类型。 | "" |
| object | C# 中所有其他数据类型的基类型。 | 引用类型 | null |
| dynamic | 接受任何其他数据类型并允许其动态更改的数据类型。不推荐在大多数情况下使用。 | 引用类型 | null |

表 1.1：C# 中的内置数据类型

有关 C# 内置数据类型的更多详细信息，可通过以下链接在官方 Microsoft 文档中找到：

https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/built-in-types

接下来，我们将了解 C# 11 支持的不同类型的控制流。这些控制流允许你有条件地执行代码、在执行流中创建分支以及执行重复操作。

## 控制流

控制流是允许你的代码做出决策的机制。某些控制流元素允许你反复执行给定操作，而其他元素则仅在满足特定条件时才允许执行操作。

下表列出了 C# 中可用的主要控制流元素：

| 语句类型 | 描述 |
|:---|:---|
| if ... else if ... else | 指示需要对代码块应用什么条件才能执行。 |
| switch ... case | 另一种条件逻辑类型，即从多个选项中选择单个不同的场景。 |
| for | 循环执行语句，直到任意定义的计数器达到特定值为止。 |
| foreach | 对集合中的每个项目执行一段逻辑。 |
| while | 只要条件保持为 true，代码块就会继续执行。 |
| do .. while | 与 while 相同，但代码块至少执行一次。 |

要了解有关 C# 控制流的更多详细信息，可以通过以下链接访问官方语言文档中的相应部分：

https://docs.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/tutorials/branches-and-loops-local

接下来，我们将了解在 C# 中创建自定义类型的不同方式。

## C# 自定义类型

除了使用内置数据类型外，在编程中能够构建自定义对象也非常重要。C# 支持多种结构，允许软件开发人员执行此操作。这些结构在表 1.3 中列出：

| 结构类型 | 描述 |
|:---|:---|
| interface | 仅提供实现对象必须定义的公共成员（方法、字段和属性）的签名。 |
| class | 一种引用类型结构，用于创建带有自定义字段、属性和方法的自定义数据类型。 |
| struct | 一种值类型结构，用于创建带有自定义字段、属性和方法的自定义数据类型。 |
| record | 一种专门设计用于表示数据库对象和存储数据的类或结构。因此，它通常仅由属性组成。 |

要了解有关 C# 类型系统的更多信息，可以通过以下链接访问官方文档：

https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/types/

接下来，我们将回顾 C# 中可用的访问修饰符。

## 访问修饰符

访问修饰符是控制对象及其元素（如字段、属性和方法）可见性的关键字。例如，你可以使对象的某些元素对其他对象完全不可访问。你可以使某个对象对同一库内的其他对象可见，但对库外的任何代码完全不可访问。

表 1.4 提供了 C# 中可用的完整访问修饰符列表：

| 访问修饰符 | 描述 |
|:---|:---|
| public | 对可执行文件内的所有对象以及引用它的任何其他可执行文件中的所有对象可见。 |
| private | 仅对同一对象的成员可见。 |
| protected | 仅对同一对象的成员及任何派生对象的成员可见。 |
| internal | 对可执行文件内的所有对象可见。 |
| protected internal | 对可执行文件内的所有对象或在另一个可执行文件中创建的派生对象可见。 |
| private protected | 仅对同一对象的成员及派生对象的成员可见，前提是派生对象属于同一项目。 |

表 1.4：C# 访问修饰符

有关 C# 访问修饰符的更多详细信息，请参阅：

https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers

当然，C# 的内容远比本章所涵盖的要多。但这些摘要涵盖了语言基础知识的大部分。

至此，我们对 C# 11 和 .NET 7 的介绍就结束了。让我们总结一下所学内容。

## 结论

C# 11 和 .NET 7 带有一些新功能。但旧功能仍然有效。

如果你熟悉平台和语言的上一个版本，那么你可能已经注意到，在项目结构方面几乎没有任何变化。创建新项目后，它看起来几乎与你的 .NET 6 项目完全一样。

这样做是有充分理由的。Microsoft 始终坚持尽可能少地进行破坏性更改的传统。其好处之一是，将旧应用程序迁移到新平台非常简单。通常，你只需在项目文件中更改框架版本即可。

但这也有一个缺点。因为随着语言的发展，旧功能不会被标记为弃用，所以语言的复杂性不断增加。因此，C# 11 中要学习的内容比 C# 1 中多得多。

但你可以采用一种方法来规避这一问题。在学习语言时，只关注其最新的功能。忽略其他所有内容。如果你在查看他人代码时碰巧遇到某些旧代码功能，只要你了解语言基础知识（本章已简要回顾），就总能轻松查到。

在即将到来的章节中，你将了解添加到 C# 语言第 11 版中的新功能。

## 要点总结

- 使用 C# 11 和 .NET 7，你需要下载 .NET 7 SDK。
- 你可以使用代码编辑器或 IDE 来处理代码。
- 合适的代码编辑器是 Visual Studio Code。
- 根据你的操作系统，合适的 IDE 是 Visual Studio 2022、Visual Studio 2022 for Mac 或 Rider。
- C# 的新功能之一是将结构属性自动初始化为其数据类型的默认值。
- 另一个新的 C# 功能是一种新的字符串文本类型，无需转义任何特殊字符。

## 选择题

- 1. 开始使用 C# 11 和 .NET 7 所需的最小工具集是什么？
  - a. .NET 7 SDK
  - b. 代码编辑器
  - c. IDE
  - d. 以上全部




2. 哪些数据类型支持将其属性自动初始化为默认值？
a. class
b. struct
c. record
d. 所有这些
e. 都不是

3. 哪个陈述最能描述 C# 11 中的新字符串文本？
a. 你无法将其与插值字符串结合使用，因为花括号将被视为字面字符
b. 你无法将其与插值字符串结合使用，因为这种字符串类型在其值定义开头不支持美元符号
c. 你可以将其与插值字符串结合使用，只要在值定义开头放置美元符号
d. 这些都不正确

## 答案

1. a
2. b
3. c

## 关键术语

- IDE: 集成开发环境，提供管理代码所需的所有工具
- 代码编辑器: 这允许你编写代码，但你通常需要外部工具来运行它。
- SDK: 软件开发工具包，允许你使用特定语言、平台、框架和库集合来构建代码。
- CLI: 命令行界面，允许你在基于文本的终端中执行命令。
- 访问修饰符: 一个关键字，用于控制对象或对象成员的可见性。

## 加入我们书籍的 Discord 空间

加入本书的 Discord 工作区，获取最新动态、优惠、全球技术动态、新版本以及与作者的会议：https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_53_0.png)

# 第 2 章

## C# 11 功能概述

### 简介

本章将介绍 C# 11 中添加的所有最新功能。其中一些语言功能在旧版本语言中已可用，但我们需要安装一些外部依赖项才能启用它们。同时，其他一些功能是全新的。其中一些功能是对最近版本语言中添加的其他新功能的改进，而其他功能则是完全独立的。

无论新功能是什么，本章都会涵盖它们。对于每个功能，本章还提供实现示例并展示其优势。

### 结构

在本章中，我们将讨论以下主题：

- 结构体自动默认值
- 泛型特性
- 序列模式匹配
- 新字符串操作

### 目标

在本章结束时，你将学会如何使用随 11 版本更新添加到语言中的每个 C# 功能。这将通过演示你可以在自己的代码中尝试的实现示例来实现。这将帮助你理解每个新功能的重要性和优势。

### 先决条件

要跟随本章，你需要以下内容：

- 运行 Windows、MacOS 或 Linux 操作系统的计算机
- .NET 7 SDK
- 合适的 IDE 或代码编辑器
- 熟悉 C# 基础知识

如果你尚未安装上述列出的任何依赖项，请参阅第 1 章：熟悉 .NET 7 应用程序结构中提供的设置说明，该章还对 C# 基础知识进行了回顾。

### 结构体自动默认值

我们将首先研究结构体数据类型中的自动默认属性初始化。我们在第一章：熟悉 .NET 7 应用程序结构中已经涉及过它。但由于我们希望将所有新的 C# 11 功能列在一个地方，我们将在此更详细地研究它。

在开始研究新的 C# 语言功能之前，我们需要创建一个新的 .NET 控制台应用程序。在我的示例中，我将把应用程序项目命名为 NewFeatures。

如果你使用 IDE，可以通过 GUI 选择控制台应用程序模板来创建新应用程序项目。但你也可以使用命令行界面，它适用于任何安装了 .NET SDK 的系统。要通过 CLI 执行此操作，可以在任意文件夹中运行以下命令：

```
dotnet new console -o NewFeatures
```

这将创建一个名为 NewFeatures 的文件夹，其中包含一个控制台应用程序项目。现在，我们将添加一个结构体，以便演示自动默认功能。为此，在 NewFeatures 项目文件夹内创建一个名为 AutoDefaults 的文件夹。然后在此文件夹内创建一个 StructExample.cs 文件，并用以下内容填充它：

```
namespace NewFeatures.AutoDefaults;

public struct StructExample
{
    public int Id { get; set; } // Auto-initialized to 0

    public string Name { get; set; } // Auto-initialized to ""

    public bool Active { get; set; } // Auto-initialized to false
}
```

我们已经向此 **结构体** 的属性添加了一些注释，以指示每个属性将自动初始化为何。因此，基本上，当我们创建 **StructExample** 结构体的新实例时，我们可以立即读取属性。尝试读取它们不会导致抛出 **NullReferenceException**。尽管我们没有显式地为这些属性分配任何值，情况也是如此。

要测试此行为，我们可以用以下代码替换 **Program.cs** 文件的内容：

```
using NewFeatures.AutoDefaults;

Console.WriteLine("Testing auto-defaults.");

var testStruct = new StructExample();

Console.WriteLine($"""

Struct data is as follows:

Id: {testStruct.Id},
Name: {testStruct.Name},
Active: {testStruct.Active}

""");
```

在 C# 的早期版本中，一旦我们尝试读取 **testStruct** 变量的任何属性，这就会抛出 **NullReferenceException**。但如果我们在最新版本的 .NET 上运行应用程序，它将产生以下输出，这证实了所有属性都已自动初始化为其默认值，如下图所示：

![](img/265a42bff2d6586a2228a1507e329219_57_0.png)

图 2.1: 自动初始化的结构体属性

### 泛型特性

在 C# 中，特性类用于扩展类和类成员的功能并向其添加元数据。例如，将 Authorize 特性放置在 Web API 控制器中的方法上方，将确保该方法所代表的端点仅可由经过身份验证的用户访问。向此特性传递一些额外参数将对端点应用更严格的授权要求。

所有特性类都继承自 System.Attribute 类。按照惯例，特性类的名称应以 Attribute 后缀结尾，在代码中应用特性时可以去除该后缀。例如，之前提到的 Authorize 特性在其源代码中实际上定义为 AuthorizeAttribute。

特性放置在方括号中的类或类成员上方。将特性应用于类和类成员的语法如下：

```
[<attribute class name without Attribute suffix><optional: attribute properties in brackets>]
```

就像任何其他类一样，特性具有方法、字段和属性。但在 C# 11 版本之前，它们不支持泛型。因此，如果你需要将任何任意类型传递给特性类，唯一的方法是将其传递给特性构造函数并将其存储在某个字段或属性中。但现在，泛型特性已被添加。这使事情变得简单得多。

但你为什么要将任意类型定义传递给特性类呢？嗯，有许多场景中这种能力可能很有用。例如，你可能希望向特性添加特定于特性所放置的类成员的返回数据类型的行为。为了确保特性可以应用于任何位置，该类型应在运行时可注入。





## 泛型属性示例

## 泛型属性示例

To demonstrate how generic attributes work, we will compare them against the old way of passing arbitrary type definitions into attribute classes. This way, the benefit of using a generic attribute will be demonstrated more clearly.

为了演示泛型属性的工作原理，我们将其与将任意类型定义传递给属性类的旧方式进行对比。这样，使用泛型属性的好处将展示得更加清晰。

To make a start, we will add a GenericAttributes folder to our project and will place OldTypeAttribute.cs file into it with the following content:

首先，我们将向项目中添加一个 GenericAttributes 文件夹，并将 OldTypeAttribute.cs 文件放入其中，内容如下：

```csharp
namespace NewFeatures.GenericAttributes;

public class OldTypeAttribute : Attribute
{
    public OldTypeAttribute(Type attributeType) => AttributeType =
        attributeType;

    public Type AttributeType { get; }
}
```

As you can see, we have a read-only property in this class that holds a type. It is set during the class initialization via the class constructor. And to find out what type the attribute holds, you actually need to have a look at this property once the attribute has been initialized.

如您所见，这个类中有一个只读属性，用于保存类型。它在通过类构造函数进行类初始化时被设置。并且，要了解属性持有什么类型，您实际上需要在属性初始化后查看这个属性。

And we will now add a new generic attribute. To do so, we will create **NewTypeAttribute.cs** file inside the same folder and will populate it with the following content:

现在我们将添加一个新的泛型属性。为此，我们将在同一文件夹中创建 **NewTypeAttribute.cs** 文件，并用以下内容填充它：

```csharp
namespace NewFeatures.GenericAttributes;

public class NewTypeAttribute<T> : Attribute { }
```

As you can see, there is no longer any need for an additional class member to store the attribute in. This also makes it easier to obtain the type at runtime. Also, it makes for a cleaner syntax when applying the attribute.

如您所见，不再需要额外的类成员来存储属性。这也使得在运行时获取类型变得更加容易。此外，在应用属性时，语法更加简洁。

To demonstrate how both of these attributes are applied, we will add **ParametrizedClass.cs** file to the same folder. It will contain the following code:

为了演示这两个属性的应用方式，我们将向同一文件夹添加 **ParametrizedClass.cs** 文件。它将包含以下代码：

```csharp
namespace NewFeatures.GenericAttributes;

public class ParametrizedClass
{
    [OldType(typeof(int))]
    public int DoOldStyleJob() => default;

    [NewType<int>]
    public int DoNewStyleJob() => default;

}
```

As you can see, the generic attribute syntax is cleaner. There is one less keyword we have to use. But what is even better is that the type that the attribute stores can be instantly obtained by reflections without having to look at its members. To demonstrate this, we will add some code to our Program.cs file. First, we will add the following using statement at the beginning of the code in the file:

如您所见，泛型属性语法更加简洁。我们需要使用的关键字少了一个。但更好的一点是，属性存储的类型可以通过反射立即获取，而无需查看其成员。为了演示这一点，我们将向 Program.cs 文件添加一些代码。首先，我们将在文件代码开头添加以下 using 语句：

```csharp
using NewFeatures.GenericAttributes;
```

Then, we will add the following code at the end of the file:

然后，我们将在文件末尾添加以下代码：

```csharp
Console.WriteLine("Testing Generic Attributes.");

var methods = typeof(ParametrizedClass).GetMethods();

foreach (var method in methods)
{
    var attribute = method?
        .GetCustomAttributes(false)
        .FirstOrDefault();

    if (attribute != null)
    {
        Console.WriteLine($"***

        Method name: {method?.Name},
        Method attribute: {attribute.GetType()}
        ***");
    }
}
```

And the output of this code will look like the following:

这段代码的输出将如下所示：

![](img/265a42bff2d6586a2228a1507e329219_60_0.png)

Figure 2.2 Generic versus non-generic attribute class

图 2.2 泛型与非泛型属性类

As you can see, with a generic attribute, we can see what data type it represents right away. The old style attribute, however, does not show this information when we use reflections to obtain the definition of its instance. So, not only a generic attribute is easier to set up, but it is also easier to read.

如您所见，使用泛型属性，我们可以立即看到它代表的数据类型。然而，旧式属性在使用反射获取其实例定义时，不会显示此信息。因此，泛型属性不仅更容易设置，而且也更易于阅读。

## Sequence pattern matching

## 序列模式匹配

Pattern matching feature in C# allows you to identify whether a specific value adheres to a specific pattern. And in C# 11, this feature has been applied to collections.

C# 中的模式匹配功能允许您识别特定值是否符合特定模式。在 C# 11 中，此功能已应用于集合。

There are various patterns that you can match a collection against. There is an exact match, where the sequence that you are testing the collection against must be identical to the sequence inside the collection. But you can also do a loose match, where certain places in the sequence can match against any value or a range thereof.

您可以将集合与多种模式进行匹配。有一种是精确匹配，即用于测试集合的序列必须与集合内部的序列完全相同。但您也可以进行宽松匹配，即序列中的某些位置可以匹配任何值或一组值。

Sequence pattern matching completely disregards collection types. It only cares about the sequences in the collections. It does not matter if you are working with arrays, lists, or anything else. As long as your collection contains a specific sequence of values, it will match if this is the sequence that has been specified.

序列模式匹配完全不考虑集合类型。它只关心集合中的序列。无论您使用的是数组、列表还是其他任何东西，都无所谓。只要您的集合包含特定的值序列，如果这是指定的序列，则会匹配。

The syntax for sequence pattern matching is as follows:

序列模式匹配的语法如下：

```
collection variable is [sequence]
```

To check whether the collection that you are comparing the sequence against contains exactly the same sequence as specified, you just put the full list of the exact comma-separated values inside the square brackets in the same order as you expect them to appear inside the collection. To see if the collection contains specific values in specific positions, while you do not care about any other values, you can just use the discard (underscore: _) character in the positions of the values you do not care about. If you are looking for a specific sequence of values, while you do not care where exactly in the collection this sequence resides, you can use a double-dot character to represent a range of any values. And, of course, you can combine all of these to perform more sophisticated pattern matching.

要检查您正在将序列与之比较的集合是否包含与指定完全相同的序列，只需将完全用逗号分隔的值的完整列表按您期望它们在集合中出现的相同顺序放入方括号中即可。要查看集合是否在特定位置包含特定值，而不关心任何其他值，您可以在不关心的值的位置使用丢弃（下划线：_）字符。如果您正在寻找特定的值序列，而不关心该序列在集合中的确切位置，您可以使用双点字符来表示任何值的范围。当然，您可以结合所有这些来执行更复杂的模式匹配。

## Sequence pattern matching demonstrated

## 序列模式匹配演示

To demonstrate how sequence pattern matching works, we will create a **PatternMatching** folder inside our project. Then, we will add a **Collection Operations.cs** file to it and populate it with the following content:

为了演示序列模式匹配的工作原理，我们将在项目中创建一个 **PatternMatching** 文件夹。然后，我们将向其中添加一个 **Collection Operations.cs** 文件，并用以下内容填充它：

```csharp
namespace NewFeatures.PatternMatching;

public class CollectionOperations
{
    private List<int> items = new List<int>
    {
        2, 3, 6, 7, 8
    };

    public bool MatchExactSequence => items is [2, 3, 6, 7, 8];

    public bool MatchWithDiscard => items is [2, _, _, _, 8];

    public bool MatchWithRange => items is [2, ..];
}
```

In this class, we have the following three fields:

在这个类中，我们有以下三个字段：

- 1. **MatchExactSequence** performs an exact match. This means that the collection the sequence is being compared against must be comprised of exactly the same sequence as the one specified.
- 1. **MatchExactSequence** 执行精确匹配。这意味着用于比较的集合必须由与指定完全相同的序列组成。
- 2. **MatchWithDiscard** method only cares that the collection has a specific number of items and that items at the index of 0, 2, and 4 have specific values. It does not care what values the items at the indexes of 1 and 3 have.
- 2. **MatchWithDiscard** 方法只关心集合具有特定数量的项目，并且索引为 0、2 和 4 的项目具有特定值。它不关心索引为 1 和 3 的项目具有什么值。
- 3. **MatchWithRange** method only cares that the first item of the collection is 2. It does not care how many more items there are in the collection and what they are.
- 3. **MatchWithRange** 方法只关心集合的第一个项目是 2。它不关心集合中还有多少个项目以及它们是什么。

But the good news is that this new pattern matching feature does not only work with classic collection types but also with fairly recently added char span types. And this is what we will have a look at next.

但好消息是，这个新的模式匹配功能不仅适用于经典集合类型，还适用于相当最近添加的 char span 类型。这就是我们接下来要看的内容。

## Sequence pattern matching with char span

## 与 char span 的序列模式匹配

Span is a data type that has been added to version 8 of C# language. It is a collection type that is meant to represent a specific span of another collection. For example, if you are using an array and you only ever want to modify a specific set of items inside of it, you can assign this set of items to a Span object. This way, you will be protected from accidentally modifying the members of the original collection that you did not want to modify.

Span 是添加到 C# 语言第 8 版的一种数据类型。它是一种集合类型，旨在表示另一个集合的特定跨度。例如，如果您正在使用数组并且只想修改其中特定的一组项目，您可以将这组项目分配给 Span 对象。这样，您将受到保护，不会意外修改原始集合中您不想修改的成员。

In C# 11, you can use sequence pattern matching against a span. To demonstrate how this works, we will add a CharSpanOperations.cs file to our PatternMatching folder. In this class, we will first create the following class definition:

在 C# 11 中，您可以对 span 使用序列模式匹配。为了演示其工作原理，我们将向 PatternMatching 文件夹添加一个 CharSpanOperations.cs 文件。在这个类中，我们将首先创建以下类定义：

```csharp
namespace NewFeatures.PatternMatching;

public class CharSpanOperations
{
    private char[] charArray = new char[3]
    {
        'a',
        'b',
        'c'
    };

    private Span<char> GetSpan()
    {
        Span<char> span = charArray;
        return span;
    }

    private ReadOnlySpan<char> GetReadOnlySpan()
    {
        ReadOnlySpan<char> span = charArray;
        return span;
    }
}
```

And then, we will add the following public properties to it:

然后，我们将向其添加以下公共属性：

```csharp
public bool MatchWholeSpan => GetSpan() is ['a', 'b', 'c'];

public bool MatchWholeReadOnlySpan => GetReadOnlySpan() is ['a', 'b', 'c'];
```





public bool MatchWholeSpanWithDiscard => GetSpan() is ['a', _, 'c'];
public bool MatchWholeReadOnlySpanWithDiscard => GetReadOnlySpan() is ['a', _, 'c'];
public bool MatchWholeSpanByRange => GetSpan() is ['a', ..];
public bool MatchWholeReadOnlySpanByRange => GetReadOnlySpan() is ['a', ..];

现在，我们可以测试所有序列模式匹配示例是否正常工作。为此，我们将以下 using 语句添加到 Program.cs 文件中：

```
using NewFeatures.PatternMatching;
```

然后，我们将以下代码添加到文件中：

```
Console.WriteLine("Testing Pattern Matching");
```

```
var collectionOperations = new CollectionOperations();
```

```
Console.WriteLine($"""
MatchExactSequence returns {collectionOperations.MatchExactSequence},
MatchWithDiscard returns {collectionOperations.MatchWithDiscard},
MatchWithRange returns {collectionOperations.MatchWithRange}
""");
```

```
var charSpanOperations = new CharSpanOperations();
```

```
Console.WriteLine($"""
MatchWholeSpan returns {charSpanOperations.MatchWholeSpan},
MatchWholeReadOnlySpan returns {charSpanOperations.MatchWholeReadOnlySpan},
MatchWholeSpanWithDiscard returns {charSpanOperations.MatchWholeSpanWithDiscard},
MatchWholeReadOnlySpanWithDiscard returns {charSpanOperations.MatchWholeReadOnlySpanWithDiscard},
MatchWholeSpanByRange returns {charSpanOperations.MatchWholeSpanByRange},
MatchWholeReadOnlySpanByRange returns {charSpanOperations.MatchWholeReadOnlySpanByRange}
""");
```

如果序列模式匹配按我们预期的方式工作，我们期望新创建的类中的每个公共属性都返回 true。并且，如图 2.3 中的控制台输出所示，情况确实如此：

![](img/265a42bff2d6586a2228a1507e329219_64_0.png)

图 2.3: 序列模式匹配演示

由此可见，C# 11 大大扩展了语言的模式匹配功能。但它也改进了程序员处理字符串的方式。接下来我们将看看这一点。

## 新字符串操作

C# 11 包含了一些可用于字符串的新功能。这些新操作使您的代码更简洁、更易读。新改进之一是能够在插值字符串中使用多行。当您想要将某些复杂表达式的结果插入字符串时，此功能特别有用。另一个新添加的功能是新的原始字符串文本，我们在第 1 章：熟悉 .NET 7 应用程序结构中简要提及过。

我们将首先应用多行字符串插值。我们将使用多步 LINQ 表达式作为要插入字符串的代码。为了展示此功能的优势，我们将应用它两次。第一次，我们将使用旧式单行字符串插值。然后，我们将应用新式多行字符串插值。

我们将在项目文件夹内创建一个 **字符串操作** 文件夹，并向其中添加一个 **插值字符串.cs** 文件。文件内容如下：

```
namespace NewFeatures.StringOperations;

public class InterpolatedStrings
{
    private List<(string, int)> names = new List<(string, int)>
    {
        ("John", 25),
        ("Mike", 34),
        ("Laurence", 42)
    };

    public string OldStyleInterpolation => $"The age of Laurence is: {names.Where(n => n.Item1 == "Laurence").Select(n => n.Item2).FirstOrDefault()}.";

    public string NewStyleInterpolation => $"The age of Laurence is: {
        names
        .Where(n => n.Item1 == "Laurence")
        .Select(n => n.Item2)
        .FirstOrDefault()
    }.";
}
```

因此，我们有两个字符串属性：OldStyleInterpolation 和 NewStyleInterpolation。这两个都是只读属性，返回相同的值。它们之间的唯一区别在于代码的格式。

查看此代码，您可以立即看出多行字符串插值为何如此有用。当我们查看 OldStyleInterpolation 属性时，一个长 LINQ 表达式被放在单行上，这使得它难以阅读。事实上，该表达式太长，无法适应页面宽度。

另一方面，NewStyleInterpolation 将相同的 LINQ 表达式分成多行。这使得代码更易读。并且表达式的每行几乎都适应页面宽度。

接下来，我们将检查原始字符串文本。为此，我们将在 StringOperations 子文件夹内创建另一个文件并将其命名为 StringLiterals.cs。该文件内容如下：

```
namespace NewFeatures.StringOperations;

public class StringLiterals
{
    public string RawStringLiteral => """
    This text may contain any symbols, including
    newlines, "quoted text",
    indentations, and so on.

    There is no need to escape any characters.
    """;

    public string NewStyleInterpolation => $"""
    This is a combination of a new string
    literal and interpolated string.

    This is a value from inserted code: {5 + 8}.
    """;
}
```

因此，我们以两种方式应用了新的原始字符串文本：单独使用和与字符串插值结合使用。这种新字符串文本的语法是在两端用三个双引号字符包围文本值。并且，开始和结束的三个双引号序列必须各自单独占一行。

中间的任何内容都将被解释为文本，即使您使用的字符在 C# 中恰好有特殊含义。您不需要转义任何特殊字符。事实上，您通常用于转义特殊字符的反斜杠 (\\) 符号在文本中也将被解释为普通字符。双引号也是如此，直到我们遇到双引号以三个连续出现的新行。这就是我们知道已到达文本末尾的方式。

如果在开始双引号序列前放置美元符号，您就可以使用花括号将代码插入字符串，就像对其他任何类型的字符串插值所做的那样。这是唯一需要转义花括号的场景，如果您希望将它们作为文本的一部分包含在内，而不是用于字符串插值。

现在，我们可以测试已添加的所有字符串功能。因此，我们将一些代码放入 Program.cs 文件中。首先，我们将在文件开头添加以下语句：

```
using NewFeatures.StringOperations;
```

然后，我们将测试多行字符串插值功能，看看它是否产生与单行版本相同的结果。为此，我们将以下代码块添加到文件中：

```
Console.WriteLine("Testing String Operations.");
var interpolatedStrings = new InterpolatedStrings();
Console.WriteLine($"""
Old style interpolation:
{interpolatedStrings.OldStyleInterpolation}
New style interpolation:
{interpolatedStrings.NewStyleInterpolation}
""");
```

图 2.4 显示了它产生的结果，这确实证实了多行字符串插值按预期工作：

![](img/265a42bff2d6586a2228a1507e329219_67_0.png)

图 2.4: 测试多行字符串插值

接下来，我们将测试字符串文本以确认它们产生我们期望的结果。为此，我们将以下代码添加到 Program.cs 文件中：

```
var stringLiterals = new StringLiterals();
Console.WriteLine($"""

Raw string literal:

{stringLiterals.RawStringLiteral}

String literal with interpolation:

{stringLiterals.NewStyleInterpolation}

""");
```

此代码产生如图 2.5 所示的结果，这证实了新字符串文本在有和没有插值的情况下都能正常工作：

![](img/265a42bff2d6586a2228a1507e329219_68_0.png)

图 2.5: 测试字符串文本

另外，当我们在 Console 日志记录器中使用这些新式字符串文本时，可以看到明显的好处。我们不再需要多次调用 Console.WriteLine。现在可以进行单次调用，并将多行添加到文本本身中。

这就完成了对新引入的 C# 11 功能的概述。让我们总结一下所学内容。





## 结论

C# 11 添加了一系列有用的功能，使代码更易于阅读、编写和执行。其中一项功能是结构体中非可空字段的自动默认属性，这使我们能够减少代码的冗余，并在未显式设置结构体对象的任何属性时防止代码意外抛出错误。

另一项有用的功能是泛型属性类。此功能允许我们轻松确定与属性关联的确切类型。我们不再需要将类型存储在属性类的某个成员中。这使我们的代码更简洁且更易于使用。

除此之外，C# 11 还提供了新的序列模式匹配。这是一个强大的功能，提供了多种方式来在条件逻辑中使用各种集合类型。该功能适用于任何集合类型，包括 Span 和 ReadOnlySpan。

C# 11 还大幅改进了字符串的使用方式。首先，现在可以在插值字符串中使用多行。这使我们能够以更易于阅读的方式格式化代码。其次，有一种新的字符串字面量，不需要程序员使用转义字符。并且这种新的字符串字面量可以与插值字符串配合使用，也可以不配合使用。

在即将到来的章节中，我们将介绍 .NET 7 中新添加的功能，包括其基础 SDK、命令行界面及其核心库。

## 要点回顾

- 自动默认属性确保结构体数据类型中的非可空属性始终被设置。
- 泛型属性类允许将任何任意类型插入属性中。
- 序列模式匹配支持对集合进行模式匹配。
- 多行插值字符串允许程序员在插值字符串中使用多行表达式。
- 新的字符串字面量允许构建不需要转义特殊字符的字符串字面量。

## 选择题

- 1. 什么使自动默认属性有用？
  - a. 代码冗余更少
  - b. 防止错误被意外抛出
  - c. 无需使用构造函数
  - d. 以上都是

- 2. 什么使泛型属性有用？
  - a. 更容易确定与其关联的类型
  - b. 无需在专用类成员中存储类型
  - c. 以上两者皆是
  - d. 以上都不是

- 3. 使用不带插值的原始字符串字面量时，需要转义哪些字符？
  - a. 花括号
  - b. 换行符
  - c. 双引号
  - d. 以上都不是

- 4. 使用带插值的原始字符串字面量时，需要转义哪些字符？
  - a. 花括号
  - b. 换行符
  - c. 双引号
  - d. 以上都不是

## 答案

- 1. d
- 2. c
- 3. d
- 4. a

## 关键术语

- 自动默认属性：如果未显式设置，则设置为其数据类型默认值的非可空属性。
- 泛型属性类：可以使用泛型语法并可与任何任意类型关联的属性类。
- 原始字符串字面量：由三个双引号字符序列包围的字符串字面量。此类字符串字面量内部的字符均不需要转义。

## 加入我们书籍的 Discord 空间

加入本书的 Discord 工作区，获取最新动态、优惠、全球技术动态、新版本发布以及与作者的交流会议：

https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_71_0.png)

# 第 3 章

## .NET 7 有哪些新功能？

### 简介

我们已经介绍了 C# 11 语言的核心变更。然而，.NET 7 平台不仅仅是 C#。平台本身还添加了一些令人兴奋的变更。

广义上讲，.NET 包含广泛的组件。这些组件包括构建工具、代码生成工具、代码分析工具、编译器等。但它还包括命令行界面 (CLI) 以及任何 .NET 兼容编程语言都可使用的各种核心库。

如您所见，.NET 平台是一个相当广泛的话题。本章旨在介绍其所有部分中引入的主要改进。

### 结构

在本章中，我们将讨论 .NET 7 的新功能，包括以下主题：

- SDK 和构建工具改进
- 系统和 Microsoft 库更新
- 可观测性改进
- .NET 7 的重大变更

### 目标

本章结束时，您将熟悉 .NET 平台第 7 版中新添加的功能。您还将了解哪些旧功能已被标记为弃用、移除或行为发生了变化。这样，您就可以将代码库迁移到 .NET 7，而不会破坏任何现有代码。

### 先决条件

要学习本章，您需要以下内容：

- 运行 Windows、MacOS 或 Linux 操作系统的计算机
- .NET 7 SDK
- 合适的 IDE 或代码编辑器
- 熟悉 C# 基础知识

如果您尚未安装上述列出的任何依赖项，请参阅第 1 章：熟悉 .NET 7 应用程序结构中提供的设置说明，该章节还回顾了 C# 基础知识。

## SDK 和构建工具改进

我们将从介绍 .NET 最基本的组件开始——即其 SDK 及其附带的构建工具。这也包括 CLI。

.NET 7 已进行了许多纯粹与性能相关的改进。但也有一些易于演示的功能性变更。而这正是我们现在要做的，从 CLI 改进开始。

## CLI 工具改进

.NET CLI 工具的一项重大改进是 dotnet --help 命令的输出。其输出比以前详细得多。执行此命令后得到的输出将类似于以下内容：

```
Usage: dotnet [runtime-options] [path-to-application] [arguments]
```

执行 .NET 应用程序。

```
runtime-options:
--additionalprobingpath <path> Path containing probing policy and assemblies to probe for.
--additional-deps <path> Path to additional deps.json file.
--depsfile Path to <application>.deps.json file.
--fx-version <version> Version of the installed Shared Framework to use to run the application.
--roll-forward <setting> Roll forward to framework version (LatestPatch, Minor, LatestMinor, Major, LatestMajor, Disable).
--runtimeconfig Path to <application>.runtimeconfig.json file.
```

path-to-application:
要执行的应用程序 .dll 文件的路径。

```
Usage: dotnet [sdk-options] [command] [command-options] [arguments]
```

执行 .NET SDK 命令。

```
sdk-options:
-d|--diagnostics Enable diagnostic output.
-h|--help Show command line help.
--info Display .NET information.
--list-runtimes Display the installed runtimes.
--list-sdks Display the installed SDKs.
--version Display .NET SDK version in use.
```

SDK 命令：

- add 向 .NET 项目添加包或引用。
- build 生成 .NET 项目。
- build-server 与生成启动的服务器进行交互。
- clean 清理 .NET 项目的生成输出。
- format 将样式偏好应用于项目或解决方案。
- help 显示命令行帮助。
- list 列出 .NET 项目的项目引用。
- msbuild 运行 Microsoft 生成引擎 (MSBuild) 命令。
- new 创建新的 .NET 项目或文件。
- nuget 提供其他 NuGet 命令。
- pack 创建 NuGet 包。
- publish 为部署发布 .NET 项目。
- remove 从 .NET 项目中移除包或引用。
- restore 还原 .NET 项目中指定的依赖项。
- run 生成并运行 .NET 项目输出。
- sdk 管理 .NET SDK 安装。
- sln 修改 Visual Studio 解决方案文件。
- store 将指定的程序集存储在运行时包存储中。
- test 使用 .NET 项目中指定的测试运行器运行单元测试。
- tool 安装或管理扩展 .NET 体验的工具。
- vstest 运行 Microsoft 测试引擎 (VSTest) 命令。
- workload 管理可选工作负载。

捆绑工具的其他命令：

- dev-certs 创建和管理开发证书。
- fsi 启动 F# 交互式 / 执行 F# 脚本。
- user-jwts 在开发中管理 JSON Web 令牌。
- user-secrets 管理开发用户机密。
- watch 启动文件监视器，在文件更改时运行命令。

运行 dotnet [command] --help 以获取有关命令的更多信息。

但这并非 .NET CLI 的唯一改进。还包括制表符补全功能。因此，在部分输入命令属性后按 Tab 键将为您补全该属性。这使 CLI 与其他 CLI 保持一致。

## NativeAOT 和启用库修剪

预先编译 (AOT) 是一种用于将代码编译为特定于特定平台的二进制文件的机制。应用程序与其运行的计算机之间不再有任何中间代码运行。该应用程序已预先编译为在具有特定操作系统和 CPU 架构的计算机上运行。因为运行时不需要解释任何中间代码，因此此类预编译应用程序的性能显著优于其 .NET 运行时对应物。而 NativeAOT 是 .NET 7 的一项功能，可在 .NET 上启用此类编译。





因为应用程序已预编译为在特定类型的机器上运行，它不再依赖 .NET 组件。但也有一些 .NET 组件实际上会阻止代码被编译为完全原生的应用程序。如果需要对 .NET 应用程序进行修剪以使其与 NativeAOT 配合工作。

幸运的是，.NET 7 项目模板中添加了一个功能，使修剪库的过程变得简单。我们只需要在项目文件标记中添加以下条目：

```
<IsTrimmable>true</IsTrimmable>
```

.csproj 文件的完整内容可能如下所示：

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net7.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <LangVersion>preview</LangVersion>
    <Nullable>enable</Nullable>
    <IsTrimmable>true</IsTrimmable>
  </PropertyGroup>
</Project>
```

## 中央包管理器

中央包管理器是添加到 NuGet 包管理系统的一个新功能。此功能允许我们轻松管理复杂解决方案中多个项目的常见依赖项。

要启用此功能，需要在解决方案内创建一个 Directory.Packages.props 文件。该文件将包含带有 Project 根元素的 XML。然后需要在该元素内添加以下标记以启用中央包管理器：

```
<PropertyGroup>
  <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
</PropertyGroup>
```

然后，可以添加 ItemGroup 元素，其中包含项目中要使用的每个单独包的引用。这将由 PackageVersion 元素表示，将以以下格式添加：

```
<PackageVersion Include="{ NuGet package name }" Version="{ NuGet package version }" />
```

这将是整个解决方案中特定包所需的唯一引用。要在项目中应用它，只需将以下元素添加到 .csproj 文件中的任意 ItemGroup 元素中：

```
<PackageReference Include="{ NuGet package name }" />
```

这结束了对 SDK 和生成工具改进的概述。现在，我们将转到引入到核心 .NET 库的改进。

## System 和 Microsoft 库更新

我们将现在查看添加到 .NET 使用的核心库中的一些改进，这些改进主要来自 System 和 Microsoft 命名空间。为了展示这些新功能，我们将创建一个控制台应用程序项目。我们将把项目命名为 CoreLibraryImprovements。可以通过所选 IDE 的 GUI 创建它，也可以在计算机上的任何文件夹内执行以下命令：

```
dotnet new console -o CoreLibraryImprovements
```

这将创建一个包含项目结构的 CoreLibraryImprovements 文件夹。此后，我们将开始向项目添加类以展示新的核心库功能。我们将首先查看 System 库中时间相关数据类型的改进。

## 微秒和纳秒支持

在 .NET 7 之前，毫秒是 .NET 支持的最小时间单位。但现在，您可以使用微秒和纳秒。这两个时间单位已添加到 DateTime、DateTimeOffset、TimeOnly 和 TimeSpan 对象中。

要演示如何应用这些单位，请执行以下步骤：

- 1. 我们将 TimeDataTypeImprovements.cs 文件添加到 CoreLibraryImprovements 项目文件夹。此文件的初始内容如下：namespace CorelibraryImprovements;

```
public class TimeDataTypeImprovements
{
    public static void DemoNewTimeFeatures()
    {
```

```
}
}
```

- 2. 在 **DemoNewTimeFeatures** 方法内，我们将为每个添加了微秒和纳秒的数据类型放置一些代码。首先，我们将以下代码插入到方法中以演示新的 **DateTime** API：

```
var dateTime = new DateTime(2022, 3, 2, 15, 00, 30, 30);
```

```
Console.WriteLine($"""
DateTime object is {dateTime} with {dateTime.Microsecond} microseconds and {dateTime.Nanosecond} nanoseconds.
""");
```

- 3. 在此代码中，我们在创建 **DateTime** 对象的新实例时设置微秒和纳秒值。

- 4. 然后，我们在控制台中打印这些值。

- 5. 通过将以下代码插入到方法中，对 **DateTimeOffset** 对象应用类似操作：

```
var dateTimeOffset = new DateTimeOffset(2022,
3, 2, 15, 00, 30, 30,
TimeSpan.FromMicroseconds(60 * 1000 * 1000));
```

```
Console.WriteLine($"""
DateTimeOffset object is {dateTimeOffset} with
{dateTimeOffset.Microsecond} microseconds and {dateTimeOffset.Nanosecond} nanoseconds.
""");
```

- 6. 接下来，我们将插入以下代码，演示 **TimeOnly** 对象类型上的新 API：

```
var timeOnly = new TimeOnly(15, 00, 30, 30);
```

```
Console.WriteLine($"""
TimeOnly object is {timeOnly} with {timeOnly.Microsecond} microseconds and {timeOnly.Nanosecond} nanoseconds.
""");
```

- 7. 如您可能已注意到，TimeOnly 对象与 DateTime 非常相似，但它不包含日期部分。

- 8. 最后，我们将添加以下代码以演示 TimeOffset 数据类型的新 API：

```
var timeSpan = new TimeSpan(19, 3, 40, 20, 30, 30);
Console.WriteLine($"""
TimeSpan object is {timeSpan} with {timeSpan.Microseconds} microseconds and {timeSpan.Nanoseconds} nanoseconds.
Ticks per microsecond: {TimeSpan.TicksPerMicrosecond}.
Nanoseconds per tick: {TimeSpan.NanosecondsPerTick}.
""");
```

如您可能已注意到，此数据类型有一些额外的常量静态字段，即 TicksPerMicrosecond 和 NanosecondsPerTick。

- 9. 现在，要查看代码的实际运行效果，可以将项目文件夹中 Program.cs 文件的内容替换为以下内容：

```
using CorelibraryImprovements;
```

```
Console.WriteLine("Demonstrating time-related data type improvements.");
TimeDataTypeImprovements.DemoNewTimeFeatures();
```

如果现在运行应用程序，其输出预计将与图 3.1 中显示的类似：

![](img/265a42bff2d6586a2228a1507e329219_79_0.png)

图 3.1: 新时间相关 API 的演示

这结束了对新时间相关 .NET 功能的概述。接下来，我们将检查与 JSON 处理相关的新功能。

## 新 JSON 功能

添加到 .NET 7 的 JSON 改进包括以下内容：

- 已向 System.Text.Json 库的 JsonWriterOptions 类添加 MaxDepth 属性。
- 默认的 JsonSerializerOptions 正在对外部开放访问，以便开发者可以查看选项内容。
- 针对 JSON 的 HTTP PATCH 调用实现
- 已添加 JSON 对象多态性功能。

为了演示这些 JSON 功能，我们将 NewJsonFeatures.cs 文件添加到项目文件夹，并最初用以下内容填充它：

```
using System.Net.Http.Json;
using System.Text.Json;
using System.Text.Json.Serialization;

namespace CoreLibraryImprovements;

public static class NewJsonFeatures
{
}
```

接下来，我们将向此类添加一个方法，演示如何使用 JsonWriterOptions 类的 MaxDepth。

### JsonWriterOptions 类的 MaxDepth 属性

MaxDepth 属性强制执行 JSON 输出中内部对象的最大深度。如果超过此数字且对象结构更深，将抛出异常。我们将添加的用于演示此功能的方法如下所示：

```
public static void DemoJsonWriterOptions()
{
    var options = new JsonWriterOptions
    {
        Indented = true,
        MaxDepth = 5
    };

    using var fileStream = File.Create("output.json");
    using var writer = new Utf8JsonWriter(fileStream, options: options);
    using JsonDocument document = JsonDocument.Parse("""
        "level1": {
            "level2": {
                "level3": {
                    "key": "value"
                }
            }
        }
    """);

    var root = document.RootElement;

    if (root.ValueKind == JsonValueKind.Object)
    {
        writer.WriteStartObject();
    }
    else
    {
        return;
    }

    foreach (JsonProperty property in root.EnumerateObject())
    {
        property.WriteTo(writer);
    }

    writer.WriteEndObject();
    writer.Flush();
}
```





在这个方法中，我们正在设置一个 JSON 写入器，它可以写入带缩进的 JSON，并且只能处理最多五层深度。然后，我们使用此写入器将 JSON 文档写入文件。

在我们示例中使用的 JSON 中，只有三层深度，因此它符合最大值 5 的限制。但是，如果超过五层，此代码将抛出异常。

## Default JsonSerializerOptions 配置

接下来，我们将添加以下方法，用于演示 JsonSerializerOptions 对象中默认值的可访问性。该方法的形式如下：

```
public static void ShowDefaultJsonSerializerOptions()
{
    var options = new JsonSerializerOptions
    {
        WriteIndented = true
    };
    Console.WriteLine("Showing default JsonSerializerOptions.");
    Console.WriteLine(JsonSerializer.Serialize(JsonSerializerOptions.Default, options));
}
```

在这个方法中，我们正在序列化 JsonSerializerOptions 对象的 Default 静态属性，以查看如果在任何字段中都未设置任何显式值，默认设置是什么。

## JSON 专用的 HTTP PATCH

接下来，我们将添加以下方法，以演示如何从 HttpClient 类的实例发出 JSON 专用的 HTTP PATCH 请求。该方法的结构如下：

```
public static async Task DemoPatchAsJsonAsync()
{
    var client = new HttpClient();
    client.DefaultRequestHeaders.Add("Accept", "application/json");
    var jsonBody = new { Key = "value" };
    var response = await client.PatchAsJsonAsync("https://localhost", jsonBody);
}
```

要查看此方法的工作原理，我们需要托管一个带有适当端点的服务器应用程序，该端点接受 PATCH 动词和 JSON 有效负载。在此示例中，应用程序预计将托管在 https://localhost 地址。但是，如果您想查看此方法的工作原理，可能希望在任何适合您的地址上托管适当的应用程序。

最后，我们将了解新的 JSON 多态性功能。

## JSON 多态性

要演示 JSON 多态性，我们需要添加一些表示 JSON 对象的类。我们可以将它们添加到同一文件中，位于 NewJsonFeatures 类定义的正下方。第一对类的形式如下：

```
[JsonDerivedType(typeof(BasicBaseObject))]
[JsonDerivedType(typeof(BasicDerivedObject))]
public class BasicBaseObject
{
    public int BaseData { get; set; } = 1;
}

public class BasicDerivedObject : BasicBaseObject
{
    public int ExtraData { get; set; } = 2;
}
```

这里，我们有两个类。如 JsonDerivedType 特性所示，这两种类型都旨在表示 JSON 对象。这两种类型都可以继承和被继承。这就是为什么，当我们从 BasicBaseObject 派生 BasicDerivedObject 类时，JSON 序列化器和反序列化器会知道这一点。

这是 JSON 多态性的最基本设置。现在我们将添加两个更多的类，以演示更高级的用法。这些类的形式如下：

```
[JsonDerivedType(typeof(BaseStringDiscriminator), typeDiscriminator: "baseObject")]
[JsonDerivedType(typeof(DerivedStringDiscriminator), typeDiscriminator: "derivedObject")]
public class BaseStringDiscriminator
{
    public int BaseData { get; set; } = 1;
}

public class DerivedStringDiscriminator : BaseStringDiscriminator
{
    public int ExtraData { get; set; } = 2;
}
```

这些类在 `JsonDerivedType` 特性中设置了 `typeDiscriminator` 参数。此参数允许您在反序列化期间将 JSON 字符串派生为正确的类型。在 C# 中，当您从一个类派生另一个类时，派生类会隐式地将其类型与基类型匹配。因此，如果您的方法期望 `BaseStringDiscriminator` 类型的参数，您可以将 `DerivedStringDiscriminator` 类型的变量传递给它。

`typeDiscriminator` 参数允许您在将 JSON 字符串反序列化为类时使用此语言功能。此参数中指定的值对应于 JSON 字符串内部 `$type` 字段的值。当您将 `BaseStringDiscriminator` 类型指定为反序列化目标时，如果将 `baseObject` 指定为 `$type` 字段的值，则 JSON 字符串将反序列化为该类型。但如果您指定的值是 `derivedObject`，则它将反序列化为 `DerivedStringDiscriminator` 类型。

您也可以使用数值类型判别器。以下类对演示了如何使用它：

```
[JsonDerivedType(typeof(BaseIntDiscriminator), 0)]
[JsonDerivedType(typeof(DerivedIntDiscriminator), 1)]
public class BaseIntDiscriminator
{
    public int BaseData { get; set; } = 1;
}

public class DerivedIntDiscriminator : BaseIntDiscriminator
{
    public int ExtraData { get; set; } = 2;
}
```

在这种情况下，与字符串类型判别器适用相同的原理。但这一次，它将是 $type 字段内的整数。

现在，我们将添加一些代码来帮助我们查看这些功能的实际效果。我们将通过向 NewJsonFeatures 类添加以下方法来实现：

```
public static void DemoJsonPolymorphism()
{
    Console.WriteLine("Demonstrating basic JSON polymorphism:");
    Console.WriteLine(JsonSerializer.Serialize(new BasicDerivedObject()));

    Console.WriteLine(
    "Demonstrating JSON polymorphism with string type discriminator:");
    var jsonStringDiscriminator = JsonSerializer.Deserialize<BaseStringDiscriminator>("""
    {
        "$type": "derivedObject",
        "ExtraData":2,
        "BaseData":1
    }
    """);

    Console.WriteLine($"JSON is of derived type: {jsonStringDiscriminator is DerivedStringDiscriminator}.");

    Console.WriteLine(
    "Demonstrating JSON polymorphism with integer type discriminator:");
    var jsonIntDiscriminator = JsonSerializer.Deserialize<BaseIntDiscriminator>("""
    {
        "$type": 1,
        "ExtraData":2,
        "BaseData":1
    }
    """);

    Console.WriteLine($"JSON is of derived type: {jsonIntDiscriminator is DerivedIntDiscriminator}.");
}
```

因此，我们正在将具有基本 JSON 多态性的对象序列化为 JSON 字符串。然后，我们在将 JSON 字符串反序列化为类时测试类型判别器功能。我们测试了数值和文本类型判别器。

现在，我们将添加一些逻辑来执行我们添加的代码。

## 测试 JSON 功能

我们将向 Program.cs 文件添加以下代码：

```
Console.WriteLine("Demonstrating JSON improvements.");
NewJsonFeatures.DemoJsonWriterOptions();
NewJsonFeatures.ShowDefaultJsonSerializerOptions();
NewJsonFeatures.DemoJsonPolymorphism();
```

这应该会产生与图 3.2 中显示的类似的结果：

```
Demonstrating JSON Improvements.
Showing default JsonSerializerOptions.
{
"Converters": [],
"PolymorphicTypeConfigurations": [],
"AllowTrailingCommas": false,
"DefaultBufferSize": 16384,
"Encoder": null,
"MaxDepth": 64,
"PropertyNameCaseInsensitive": false,
"IgnoreReadOnlyProperties": false,
"DefaultIgnoreCondition": 0,
"NumberHandling": 0,
"IgnoreReadOnlyProperties": false,
"IgnoreReadOnlyFields": false,
"IncludeFields": false,
"MaxDepth": 64,
"PropertyNamingPolicy": null,
"PropertyNameCaseInsensitive": false,
"ReadCommentHandling": 0,
"UnknownTypeHandling": 0,
"WriteIndented": false,
"ReferenceHandler": null
}
Demonstrating basic JSON polymorphism:
{"ExtraData":[2,{"BaseData":1}]}
Demonstrating JSON polymorphism with string type discriminator:
JSON is of derived type: True.
Demonstrating JSON polymorphism with integer type discriminator:
JSON is of derived type: True.
```

图 3.2：我们 JSON 相关方法的输出

这结束了对 .NET 7 中新 JSON 相关功能的演示。接下来，我们将了解新的 Stream 功能。





## 新增流功能

.NET核心System库中Stream类的主要改进是向其添加了两个方法：ReadExactly和ReadAtLeast。这些方法在将数据从流读取到字节数组缓冲区时提供了更大的灵活性。

ReadExactly方法将读取缓冲区包含的精确字节数。如果没有足够的数据来填充缓冲区，将抛出异常。

ReadAtLeast方法将读取至少与特定参数中指定的字节数一样多的字节。它不必填充整个缓冲区。如果要读取的字节数少于参数中指定的数量，它将抛出异常。

为了演示这两个方法的实际应用，我们将NewStreamFeatures.cs文件添加到CoreLibraryImprovements项目中，并用以下内容填充它：

```
namespace CoreLibraryImprovements;

public static class NewStreamFeatures
{
    public static void DemoReadExactly()
    {
        using var fileStream = File.Open("output.json", FileMode.Open);

        var buffer = new byte[10];
        fileStream.ReadExactly(buffer);

        Console.WriteLine($"""
Bytes read with ReadExactly:
{BitConverter.ToString(buffer)}
""");
    }

    public static void DemoReadAtLeast()
    {
        using var fileStream = File.Open("output.json", FileMode.Open);

        var buffer = new byte[10];
        fileStream.ReadAtLeast(buffer, 10);

        Console.WriteLine($"""
Bytes read with ReadAtLeast:
{BitConverter.ToString(buffer)}
""");
    }
}
```

因此，这里有两个方法：DemoReadExactly和DemoReadAtLeast。这两个方法都从我们在测试一些新的JSON相关功能时创建的文件中读取数据。DemoReadExactly方法演示了如何在Stream类上使用ReadExactly方法，该方法可供任何继承自Stream的类访问，例如我们示例中的FileStream。DemoReadAtLeast方法演示了如何使用ReadAtLeast。在这里，我们将缓冲区长度和最小字节数都设置为10，这将使该方法的行为与ReadExactly相同。

现在，我们将以下代码添加到Program.cs文件中以测试这些新添加的方法：

```
Console.WriteLine("Demonstrating Stream improvements.");
NewStreamFeatures.DemoReadExactly();
NewStreamFeatures.DemoReadAtLeast();
```

如果我们现在运行程序，应该期望看到类似于图3.3所示的输出：

![](img/265a42bff2d6586a2228a1507e329219_88_0.png)

图3.3：ReadExactly和ReadAtLeast方法读取的数据

这结束了对.NET 7新增流功能的概述。现在，我们将查看RegEx引擎的改进。

## RegEx改进

RegEx是一种技术，允许程序员验证任意文本是否匹配特定模式。它非常强大，因为你可以用相对较少的符号构建任何模式。但是，由于其能够处理几乎无限的模式、规则及其组合，因此使用RegEx相对计算开销较大。

然而，.NET 7引入了一项功能，显著提高了RegEx引擎的性能。如果你希望代码路径仅处理特定的RegEx表达式，可以对其进行预编译。因此，模式比较在运行时将非常快速地执行。这就是我们现在要探讨的内容。

我们将NewRegexFeatures.cs文件添加到CoreLibraryImprovements项目中。该文件的内容如下：

```
using System.Text.RegularExpressions;

namespace CoreLibraryImprovements;

public partial class NewRegexFeatures
{
    [RegexGenerator(@"^[a-z]+$", RegexOptions.IgnoreCase)]
    public static partial Regex LettersRegex();

    public static void DemoPrecompiledRegex(string input)
    {
        Console.WriteLine(
            $"'{input}' matches ^[a-z]+$ Regex: { LettersRegex().IsMatch(input)}");
        Console.WriteLine(
            $"The number of matches: {LettersRegex().Count(input)}");

        var matchEnumerator = LettersRegex().EnumerateMatches(input);

        while (matchEnumerator.MoveNext())
        Console.WriteLine($"Match of {matchEnumerator.Current.Length } found at index {matchEnumerator.Current.Index}.");
    }
}
```

在这里，我们首先定义一个返回RegEx对象的方法。上面的RegexGenerator特性表示该对象带有预编译模式。要使其工作，它需要具有static和partial访问修饰符。在我们的例子中，该模式确定特定文本是否完全由字母组成。不允许其他字符。

然后，我们有DemoPrecompiledRegex方法，它使用预编译的RegEx模式。它接受输入文本并将其与模式进行比较。然后，它会根据此比较在控制台中生成输出。

该方法还展示了.NET 7中新增的另一项RegEx改进——EnumerateMatches方法。该方法允许你遍历输入文本中所有与模式匹配的部分。

关于这种新预编译RegEx的另一个值得提及的有用功能是，Roslyn分析器将自动突出显示代码中可以用此替换现有RegEx逻辑的位置。如果你使用Visual Studio等Roslyn兼容的IDE，这将允许你只需点击几下即可重构和优化旧代码。

现在，我们将测试此方法。我们将通过将以下代码行添加到项目的Program.cs文件中来实现：

```
Console.WriteLine("Demonstrating RegEx improvements.");
var lettersOnlyText = "letters";
var mixedText = "fweF340";
NewRegexFeatures.DemoPrecompiledRegex(lettersOnlyText);
NewRegexFeatures.DemoPrecompiledRegex(mixedText);
```

在这里，我们针对两个字符串运行比较。其中一个只包含字母，符合我们的RegEx模式预期，而另一个也包含数字。图3.4展示了执行此代码时你预期看到的结果类型：

![](img/265a42bff2d6586a2228a1507e329219_90_0.png)

图3.4：预编译RegEx演示

这结束了我们对RegEx改进的演示。现在，我们将查看新的加密相关功能。

## 加密改进

.NET一直有多种方式来处理SSL/TLS加密证书。以前，处理证书名称属性并不总是容易。主要的做法是传递一个字符串，其中不同的属性被编码。但是，如果名称中包含特殊字符，这并不是最方便的处理方式。此外，由于你处理的是原始字符串，很容易在某处出现拼写错误。

.NET 7通过添加X500DistinguishedNameBuilder类解决了这个问题。该类带有方法，允许你添加加密证书中常用的命名属性。这样，每个名称都足够短，以最大限度地减少意外拼写错误的机会。而且，由于它被视为一个独立单元，在其中使用特殊字符不会影响整个属性结构的完整性。

为了演示X500DistinguishedNameBuilder类，我们将CryptographyEnhancements.cs文件添加到项目中，并用以下内容填充它：

```
using System.Security.Cryptography.X509Certificates;

namespace CoreLibraryImprovements;

public static class CryptographyEnhancements
{
    public static void DemoCertificateNameBuilder()
    {
        var builder = new X500DistinguishedNameBuilder();
        builder.AddCommonName("CertificateSubject");
        builder.AddOrganizationalUnitName("TestUnit");
        builder.AddOrganizationName("Scientific Programmer Ltd.");

        Console.WriteLine($"The certificate name is: {
            builder.Build().Decode(X500DistinguishedNameFlags.None)}");
    }
}
```

在这里，我们向构建器添加一些任意名称；构建名称结构，然后对其进行解码以查看它包含的内容。我们现在将以下代码添加到Program.cs类中，这将允许我们运行此方法：

```
Console.WriteLine("Demonstrating cryptography improvements.");
CryptographyEnhancements.DemoCertificateNameBuilder();
```





现在，如果我们运行它，预期会看到以下输出：

```
Demonstrating cryptography improvements.
The certificate name is: OsirisScientific Programmer Ltd, OU=TestUnit, CN=CertificateSubject
```

图 3.5：使用 X500DistinguishedNameBuilder 解码的结果

我们现在将转向 .NET 7 的另一个极其有用的功能——TAR API。

## 新的 TAR API

TAR 是一种流行的文件归档算法。但尽管它很流行，.NET 之前没有任何内置功能来处理它。但现在有了。

为了演示这个新功能包含的内容，我们将向项目中添加 TarApi.cs 文件，然后填入以下内容：

```
using System.Formats.Tar;
using System.IO.Compression;
```

```
namespace CoreLibraryImprovements;
```

```
public static class TarApi
{
}
```

接下来，我们将向类中添加以下方法。该方法演示了如何使用 TAR API 获取指定文件夹中的所有文件，并将它们保存到指定位置的 TAR 归档文件中。

```
public static void CreateTarFile(
string sourceDirectoryName,
string destinationFileName)
{
TarFile.CreateFromDirectory(
sourceDirectoryName: sourceDirectoryName,
destinationFileName: destinationFileName,
includeBaseDirectory: true);
}
```

接下来，我们将添加以下方法来演示如何使用 API 将 TAR 文件的内容提取到指定目录：

```
public static void ExtractTarFile(
string sourceFileName,
string destinationDirectoryName)
{
TarFile.ExtractToDirectory(
sourceFileName: sourceFileName,
destinationDirectoryName: destinationDirectoryName,
overwriteFiles: false);
}
```

该 API 还可以处理流，包括内存流。这使您可以在不将中间文件存储到驱动器的情况下处理一些复杂逻辑。例如，此方法演示了如何将 TAR 归档提取到内存流中，然后再从此流写入另一个 TAR 归档：

```
public static void CreateTarFileFromStream(
string sourceDirectoryName,
string destinationDirectoryName)
{
using var stream = new MemoryStream();
TarFile.CreateFromDirectory(
sourceDirectoryName: sourceDirectoryName,
destination: stream,
includeBaseDirectory: true);

TarFile.ExtractToDirectory(
source: stream,
destinationDirectoryName: destinationDirectoryName,
overwriteFiles: false);
}
```

您还可以使用 API 将一个 TAR 文件的全部或部分内容传输到另一个 TAR 文件中。以下方法演示了如何实现此操作：

```
public static void TransferFilesToDifferentArchive(
string sourceFileName,
string destinationFileName)
{
using var stream = File.OpenRead(sourceFileName);
using var reader = new TarReader(stream, leaveOpen: false);

TarEntry? entry;
while ((entry = reader.GetNextEntry()) != null)
{
    destinationFileName = Path.Join(destinationFileName, entry.Name);
    entry.ExtractToFile(destinationFileName, overwrite: true);
}
}
```

此外，您可以将 GZIP 压缩算法与 TAR 一起使用。此方法的演示如下：

```
public static void ExtractFromGzipArchive(
    string sourceFileName,
    string destinationDirectoryName)
{
    using var compressedStream = File.OpenRead(sourceFileName);
    using var decompressor = new GZipStream(compressedStream,
    CompressionMode.Decompress);
    TarFile.ExtractToDirectory(
        source: decompressor,
        destinationDirectoryName: destinationDirectoryName,
        overwriteFiles: false);
}
```

这结束了对已添加到 .NET 平台第 7 版的新 TAR API 的概述。

.NET 7 中还有一些值得单独列为一类的核心库改进。这些改进与可观测性相关。我们将在下一节讨论。

## 可观测性改进

.NET 7 添加了一些新方法，可帮助您监控应用程序。由于其开发者希望该平台与新兴的云原生 OpenTelemetry 标准保持一致，因此向平台添加了一整套新的改进。

.NET 7 中的新可观测性功能大致可分为以下几类：

- 监控活动的新方式
- UpDownCounter 指标

为了演示这些改进，我们将创建一个新的控制台应用程序项目并将其命名为 **ObservabilityImprovements**。它可以通过 IDE 的 GUI 创建，也可以通过执行以下命令创建：

```
dotnet new console -o ObservabilityImprovements
```

现在，我们也将开始向其中添加内容。首先，我们将了解可以监控活动的新方式。

### 监控活动的新方式

**System.Diagnostics.Activity** 是一个类，它从日志记录的上下文中表示一个正在运行的进程。其主要目的是获取正在运行的进程的状态和一些其他支持信息并将其记录下来。

为了了解 .NET 7 中可用的活动监控选项，我们将向 **ObservabilityImprovements** 项目添加 **ActivityMonitoring.cs** 文件，内容如下：

```
using System.Diagnostics;
```

```
namespace ObservabilityImprovements;
```

```
public static class ActivityMonitoring
{
}
```

现在，我们将开始向其中添加各种方法以展示新的活动监控功能。我们将从添加监控已停止活动的逻辑开始。

### 监控已停止的活动

为了监控已停止的活动，**Activity** 类中添加了 **IsStopped** 属性。为了演示其用法，我们可以向新创建的类中添加以下方法：

```
public static void MonitorStoppedActivity()
{
    var activity = new Activity("test");
    activity.Start();
    activity.Stop();
    Console.WriteLine($"Is activity stopped? {activity.IsStopped}");
}
```

在这里，我们启动一个活动。然后停止它并检查其停止状态。

接下来，我们将了解当当前活动发生变化时触发事件的功能。

### 当前活动更改事件

为了演示当前活动的变化如何触发事件，我们将添加以下方法：

```
public static void DemoCurrentChangedEvent()
{
    Activity.CurrentChanged += ChangeEvent;

    var activity = new Activity("test");
    activity.Start();
    activity = new Activity("test2");
    activity.Start();

    void ChangeEvent(object? sender, ActivityChangedEventArgs e)
    {
        Console.WriteLine($"Operation changed from {
            (e.Previous?.OperationName ?? "[No Activity]")} to {
            e.Current?.OperationName}.");
    }
}
```

在这里，我们将事件处理程序与 Activity 类上的静态 CurrentChanged 事件关联起来。然后，我们启动一个新活动，这将为此事件创建触发器。即使当前活动从无活动状态发生变化，该事件也会被触发。然后，我们创建另一个活动，这将再次触发变化事件。

接下来，我们将了解新添加的枚举活动属性的功能。

### 枚举活动属性

.NET 7 添加了枚举活动的标记、链接和事件的功能。通过添加 EnumerateTagObjects、EnumerateLinks 和 EnumerateEvents 方法启用了此功能。为了演示其工作原理，我们将添加以下方法：

```
public static void DemoActivityEnumerators()
{
    var activity = new Activity("test");

    activity.SetTag("tag1", "value1");
    activity.SetTag("tag2", "value2");
    activity.SetTag("tag3", "value2");

    Console.WriteLine("Activity has the following tags:");

    foreach (ref readonly KeyValuePair<string, object?> tag
        in activity.EnumerateTagObjects())
    {
        Console.WriteLine($"Tag name: {tag.Key}, tag value: {tag.Value}");
    }

    activity.AddEvent(new ActivityEvent("event1"));
    activity.AddEvent(new ActivityEvent("event2"));

    Console.WriteLine("Activity has the following events:");

    foreach (var ev in activity.EnumerateEvents())
    {
        Console.WriteLine($"Event name: {ev.Name}");
    }
}
```

除此之外，这些属性本身也带有可枚举的标记。这可以通过以下方法演示：

```
public static void DemoInnerTagEnumerators()
{
    var tagCollection = new List<KeyValuePair<string, object?>>()
    {
        new KeyValuePair<string, object?>("tag1", "value1"),
        new KeyValuePair<string, object?>("tag2", "value2"),
```



```csharp
};
var activityLink = new ActivityLink(default, new ActivityTagsCollection(tagCollection));
Console.WriteLine("ActivityLink has the following tags:");
foreach (ref readonly KeyValuePair<string, object?> tag in activityLink.EnumerateTagObjects())
{
    Console.WriteLine($"Tag name: {tag.Key}, tag value: {tag.Value}");
}
var e = new ActivityEvent("TestEvent", tags: new ActivityTagsCollection(tagCollection));
Console.WriteLine("ActivityEvent has the following tags:");
foreach (ref readonly KeyValuePair<string, object?> tag in e.EnumerateTagObjects())
{
    Console.WriteLine($"Tag name: {tag.Key}, tag value: {tag.Value}");
}
}
}
```

Next, we will examine a new metric type that has been added to the .NET 7 platform—the UpDownCounter.

## UpDownCounter 度量

UpDownCounter is a class that has been added to System.Diagnostics.Metrics namespace. It is meant to be used alongside the Meter class from the same namespace.

This is a type of metric that is frequently referred to as a gauge in other telemetry libraries. A normal counter metric would only go up. However, a gauge (or up-down counter) is meant to go either up or down. The following example demonstrates how this metric can be used.

```
public static Meter MeterObject = new Meter("HTTP.Connections",
"1.0.0");
public static UpDownCounter<int> ActiveConnections = MeterObject.CreateUpDownCounter<int>("Active-Connections");
```

Then, to change the values of the metric, we can call the Add method on it with either positive or negative integer parameters.

```
ActiveConnections.Add(10);
ActiveConnections.Add(-2);
```

The normal counter metric is intended for monitoring the things that can only have their count increased. For example, it can be used for monitoring the number of requests that the system receives. An up-down counter, on the other hand, is there to monitor the counts that are meant to be changed in real time. For example, you can use it to monitor the real-time number of logged-in users. As a user logs in, the count increases. And as someone logs off, the count decreases.

This concludes the overview of the changes that were introduced into .NET 7. Now, we will cover the breaking changes that may cause your old code to not be fully compatible with .NET 7.

## .NET 7 的重大更改

This is a list of the main changes that may make your old code either behave differently once it has been migrated to .NET 7 or does not work at all. And that is why it is important to know these.

### Microsoft.Extensions 可为 null 性

.NET 6, the nullability of various types has changed. For example, until .NET 6, objects were nullable, and so were strings. Now, it has been changed. You now have to explicitly mark them as nullable to make them nullable.

On the one hand, you can still configure your applications to use the old behavior. But on the other hand, there are plenty of libraries that just did not keep up with these nullability changes. And those include various libraries that use Microsoft.Extensions namespace.

But now this has been fixed, and the libraries fully adhere to the nullability rules of both the new and the old versions of .NET. This, however, may cause potential problems if you have been using the libraries against .NET 6 with the new nullability rules enabled. If you are using any libraries with this namespace and you have migrated your application to .NET 7, make sure those code paths still work as intended.

### 已弃用和非可为 null 的终结点

There are some other endpoints in various .NET libraries that had their nullability behavior changed. There are also some endpoints that have been either deprecated or removed. The first type of endpoint will give you a warning. The endpoints from the second type will prevent your code from compiling.

The easiest way to identify if your code is affected is to migrate your solution to .NET 7 and then build it. If there are any new deprecation warnings or errors, you will know that you need to make some changes to your code to adhere to the new APIs.

### PatternContext 约束

Generic PatternContext<T> allowed any type to be used as T. However, in .NET 7, you can only use struct for this purpose. If you have been using any other type before, your code will no longer compile.

### Windows 上已禁用多级查找

Previously, if you were running the dotnet command, the command was looking for the framework in multiple install locations. And now, it only looks inside a single install location that is specified inside the DOTNET_ROOT environment variable. This will probably not be an issue for most developers, but it is still worth knowing about.

### MSBuild 自定义类型序列化

In .NET 7, MSBuild no longer supports the serialization of the types derived from BuildEventArgs and ITaskItem via BinaryFormatter serializer. So, you will need to change your code that was previously using these types.

### 结论

.NET 7 platform had many useful features added to it. They cover both the core SDK and the core libraries, which exist under either System or Microsoft namespace. Some of these improvements are non-functional, such as performance improvements to the compiler. But there are plenty of functional improvements too, the most notable of which have been covered in this chapter.

The notable SDK improvements that we have covered in this chapter are the new CLI features, the NativeAOT functionality, and the central package manager feature for NuGet. The core library improvements that we had a look at included new time-related APIs, new JSON features, new stream-related features, pre-compiled RegEx, cryptography improvements, and the new TAR API.

A notable category of the new core library features is the collection of observability improvements that were added to bring .NET more in line with OpenTelemetry standards. These include new ways to monitor activities and new metric types.

But there are also some breaking changes that have been introduced into .NET 7. But most of these are fairly easy to identify by migrating your code to .NET 7 and building your application. Deprecated features will then produce warnings, whereas the features with completely changed functionality will prevent your code from being built.

In the upcoming chapter, we will talk about MAUI, which is a framework for building native applications that can be ported to either mobile devices or desktop computers.

## 要点

- .NET 7 CLI is now more intuitive and provides more information on the available commands.
- .NET 7 应用程序可以编译为本机可执行文件并自动修剪。
- NuGet central package manager feature allows developers to easily manage dependencies inside complex solutions.
- Microseconds and nanoseconds have been added to the time-related objects.
- .NET 7 has new JSON functionalities, which include JSON polymorphism, access to default serialization options, and so on.
- New stream options allow you to specify the exact number of bytes to read into the stream.
- Pre-compiled RegEx allows you to execute textual pattern matching much quicker.
- With .NET 7, you can easily construct the name attributes of cryptographic certificates.
- A new API has been added to .NET 7 to deal with TAR files.
- Observability improvements that have been added to .NET 7 include activity monitoring and new metric types.
- Some breaking changes have been introduced into .NET 7 too, so developers need to be aware of those.

## 选择题

- 1. What is NativeAOT?
- a. A framework for building mobile applications
- b. A framework for building desktop applications
- c. A technology that compiled code into an application that runs directly on a specific hardware type
- d. None of these

- 2. What is JSON polymorphism?
- a. The ability to inherit from a JSON-specific class and deserialize JSON string into an appropriate type
- b. The ability to replace data types in JSON fields
- c. The ability to add or remove JSON fields at will
- d. The ability to store either a singular JSON object or a collection thereof in the same field

- 3. What can .NET TAR API be used for?
- a. Unpacking and packing TAR files
- b. Transferring the content between TAR archives
- c. Transferring the content between TAR archives and memory
- d. All of the above

- 4. Which of the following properties of System.Diagnostics.Activity class you can enumerate?
- a. Tags
- b. Links
- c. Events
- d. All of the above

## 答案

- 1. c
- 2. a
- 3. d
- 4. d





## 关键术语

- NativeAOT: 一种允许开发者将其应用程序编译为可在特定类型机器上近乎硬件层运行的格式的技术
- Library trimming: 从库中移除 .NET 特定组件以使其与 NativeAOT 兼容的过程
- NuGet Central Package Manager: 允许为整个解决方案在单一位置管理 NuGet 依赖项的功能
- JSON: JavaScript Object Notation——一种用于传输数据的格式
- JSON serialization: 将代码中的对象转换为 JSON 字符串的过程
- JSON deserialization: 将 JSON 字符串转换为指定类的过程
- JSON polymorphism: JSON 特定类能够相互继承，并在指定基类作为反序列化目标时，将 JSON 字符串反序列化为适当派生类的能力
- RegEx: 正则表达式，是一种用于字符串模式匹配的技术
- TAR: 文件归档格式
- GZIP: 与 TAR 协同工作的数据压缩算法
- OpenTelemetry: 一种用于向云原生应用程序应用可观测性功能的框架

## 加入我们图书的 Discord 空间

加入图书的 Discord 工作区，获取最新动态、优惠、全球技术动态、新版本发布以及与作者的会议：

https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_103_0.png)

# 第 4 章：MAUI 与跨平台原生应用程序

## 简介

多平台 UI (MAUI) 是一种使用同一代码库为移动设备和桌面计算机开发原生应用程序的框架。MAUI 框架最初引入到 .NET 6 中，但在 .NET 6 初始版本发布后的几个月才达到成熟状态。因此，在 .NET 7 发布时，将这项技术视为新技术仍然合适。

在 MAUI 之前，.NET 上存在多种原生应用程序开发选项。WinForms 和 Windows Presentation Framework 使我们能够为 Windows 构建桌面应用程序。Xamarin.Forms 允许开发跨平台移动应用程序。它通过统一 Windows 平台具有一些有限的构建 Windows 应用程序的能力。但 .NET 中没有内置框架用于为非 Windows 操作系统开发桌面应用程序。并且没有一个统一框架能够同样出色地支持桌面计算机和移动设备的应用程序开发。

而现在，MAUI 改变了这一切。它是一个真正的统一平台，可从同一代码库开发任何类型的原生应用程序。在本章中，你将学习如何使用它。

## 结构

在本章中，我们将讨论 .NET 7 的新功能，将包括以下主题：

- MAUI 简介
- 使用 MAUI 构建桌面应用程序
- 使用 MAUI 构建移动应用
- 为 macOS 和 iOS 开发的局限性

## 目标

本章结束时，你将能够创建自己的 MAUI 应用程序。你将学习 MAUI 使用的主要设计模式。你还将学习如何将代码库编译为 MAUI 支持的任何操作系统的平台特定应用程序。

## 前提条件

要跟随本章学习，你需要以下内容：

- 运行 Windows、macOS 或 Linux 操作系统的机器
- .NET 7 SDK
- 合适的 IDE 或代码编辑器
- 熟悉 C# 基础知识

如果你尚未安装上述列出的任何依赖项，请按照第 1 章：熟悉 .NET 7 应用程序结构中提供的说明进行设置，该章节还对 C# 基础知识进行了回顾。

## MAUI 简介

那些以前使用 Xamarin.Forms 构建移动应用程序的人会发现 MAUI 相对容易学习。这样做有充分的理由，因为 MAUI 是 Xamarin.Forms 的演进版本。

但它不仅仅是一个碰巧具有额外桌面部署功能的 Xamarin.Forms 新版本。它与其前身在许多根本方面有所不同。例如，它使用了更简单的项目结构，其中所有受支持的部署平台（无论是桌面还是移动）共享同一个项目。当然，你仍然可以在应用程序中使用其他项目。甚至有一种特定于 MAUI 的新类库项目模板。但我们不再需要为每个目标操作系统创建单独的项目。

Xamarin.Forms 和 MAUI 在构建用户界面的标记语法方面也存在一些差异。尽管两种技术都可以使用 XAML 作为其主要标记语言，但它们使用不同的元素库。因此，应用程序布局中的某些元素将具有不同的名称和属性。

但也许，Xamarin.Forms 和 MAUI 之间最根本的区别在于：前者是一个独立的框架，而后者自 .NET 6 起已完全集成到 .NET 中。因此，MAUI 可以访问所有最新的语言功能和所有其他框架功能。例如，你可以将 .NET CLI 命令与 MAUI 应用程序一起使用。而这正是我们接下来要做的。

## 启用 MAUI 开发环境

在开始编写 MAUI 应用程序之前，你需要在开发机器上启用 MAUI 工作负载。你可以通过 .NET CLI 执行以下命令来完成：

```
dotnet workload install maui
```

然后，你可以安装一个工具来检查环境中是否缺少任何 MAUI 依赖项：

```
dotnet tool install -g Redth.Net.Maui.Check
```

要使用此工具，你可以执行以下命令：

```
maui-check
```

或者，你可以通过 IDE 工具设置 MAUI 工作负载。例如，如果你在 Windows 上使用 Visual Studio，可以打开 Visual Studio Installer，并单击 IDE 最新版本旁边的“修改”按钮，如图 4.1 所示：

## Visual Studio Installer

![](img/265a42bff2d6586a2228a1507e329219_106_0.png)

图 4.1: 通过 Visual Studio Installer 修改工作负载

然后，你需要启用标题为“.NET 多平台应用 UI 开发”的工作负载，如图 4.2 所示：

![](img/265a42bff2d6586a2228a1507e329219_107_0.png)

图 4.2: 通过 Visual Studio Installer 启用 MAUI 工作负载

现在，我们可以开始创建 MAUI 应用程序以了解其工作原理。

## 创建基本 MAUI 应用程序

要创建名为 SampleMauiApp 的新 MAUI 应用程序，你可以执行以下命令：

```
dotnet new maui -o SampleMauiApp
```

现在，我们可以查看 MAUI 应用程序项目的基本结构，如图 4.3 所示：

![](img/265a42bff2d6586a2228a1507e329219_107_1.png)

图 4.3: MAUI 项目的根文件夹

默认情况下，根文件夹中有几个包含代码的文件。MauiProgram.cs 是包含所有平台共享的应用程序入口点的文件。App.xaml 是应用程序使用的基础文件。它包含指向所有共享资源的链接，例如特定字体和样式。它有一个名为 App.xaml.cs 的代码隐藏文件。此文件告诉应用程序加载哪个 shell 布局。

AppShell.xaml 文件表示主应用程序布局。其目的是为应用程序的所有页面提供通用结构。它本身不旨在表示应用程序 UI。为此，我们在示例中有 MainPage.xaml 文件。就像所有其他 XAML 文件一样，它有一个带有 CS 扩展名的代码隐藏 C# 文件。

MAUI 项目还具有 Platforms 文件夹，其中包含平台特定的入口点代码以及适用于平台的任何其他原生代码。其结构如图 4.4 所示：

![](img/265a42bff2d6586a2228a1507e329219_108_0.png)

图 4.4: Platforms 文件夹的结构

最后，MAUI 项目中另一个值得注意的文件夹是 **资源**。它是一个包含所有图像、字体、特定于区域设置的文本以及应用程序可能需要的任何其他资源的文件夹。此文件夹的结构如图 4.5 所示：

![](img/265a42bff2d6586a2228a1507e329219_109_0.png)

图 4.5: 资源文件夹的结构

现在我们将对 **MainPage.xaml** 文件进行一些修改以演示其工作原理。如果我们打开它，将看到各种嵌套元素。根元素称为 **ContentPage**。它是一个容器元素，表示整个页面。紧随其后的是 **ScrollView**。这是一个容器元素，具有内置滚动功能，当页面内容无法在单个屏幕上显示时可以滚动。接下来，我们有 **Image** 和 **Label** 元素，分别表示图像和文本标签。

我们还有一个 **Button** 元素，表示可单击的按钮。但除此之外，我们没有用户可以交互的任何元素。因此，我们将添加一个。我们将在 **Button** 上方插入一个 **Entry** 元素。此元素表示带有可编辑文本的字段。现在，我们的 **MainPage.xaml** 文件的内容将如下所示：

```
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
x:Class="SampleMauiApp.MainPage">

<ScrollView>
<VerticalStackLayout
Spacing="25"
Padding="30,0"
VerticalOptions="Center">
```





```
<Image
    Source="dotnet_bot.png"
    SemanticProperties.Description="Cute dot net bot waving hi
to you!"
    HeightRequest="200"
    HorizontalOptions="Center" />
```

```
<Label
    Text="Hello, World!"
    SemanticProperties.HeadingLevel="Level1"
    FontSize="32"
    HorizontalOptions="Center" />
```

```
<Label
    Text="Welcome to .NET Multi-platform App UI"
    SemanticProperties.HeadingLevel="Level2"
    SemanticProperties.Description="Welcome to dot net Multi
platform App UI"
    FontSize="18"
    HorizontalOptions="Center" />
```

```
<Entry
    x:Name="IncrementInput"
    Placeholder="1"
    HorizontalOptions="Center" />
```

```
<Button
    x:Name="CounterBtn"
    Text="Click me"
    SemanticProperties.Hint="Counts the number of times you click"
    Clicked="OnCounterClicked"
    HorizontalOptions="Center" />
```

```
</VerticalStackLayout>
</ScrollView>
</ContentPage>
```

这将添加更改按钮点击时计数器增加量的功能。要使其工作，我们将用以下内容替换 MainPage.xaml.cs 文件的内容：

```
namespace SampleMauiApp;

public partial class MainPage : ContentPage
{
    int count = 0;

    public MainPage()
    {
        InitializeComponent();
    }

    private void OnCounterClicked(object sender, EventArgs e)
    {
        var increment = int.Parse(IncrementInput.Text);

        count += increment;

        if (count == 1)
            CounterBtn.Text = $"Clicked {count} time";
        else
            CounterBtn.Text = $"Clicked {count} times";

        SemanticScreenReader.Announce(CounterBtn.Text);
    }
}
```

如我们所见，IncrementInput 属性在我们的代码隐藏文件中变得可访问。这与我们在新添加的 Entry 元素的 x.Name 属性中指定的名称相同。我们将此属性的内容解析为 int。然后，我们将此数字应用为增量。

我们刚刚简要地接触了 MAUI XAML 语法。现在，让我们更详细地查看 XAML 中可用的元素。

## MAUI XAML 参考

MAUI 使用的 XAML 元素大致可分为页面、布局和视图，后者也常被称为控件。我们将查看所有类别，从页面开始，页面在下表中列出：

| 页面类型 | 描述 |
|---|---|
| ContentPage | 最基本的页面类型，用于显示单个页面。 |
| FlyoutPage | 管理两个相关页面：表示项目的飞出菜单和包含单个项目详细信息的详细信息页面。 |
| NavigationPage | 表示导航层次结构的页面。 |
| TabbedPage | 包含一系列由选项卡表示的页面的页面。 |

接下来，我们将讨论布局。在 MAUI 的上下文中，布局是一个定位在页面控件内部的控件。它的责任是充当视图的容器。表 4.2 显示了 MAUI 支持的布局：

| 布局类型 | 描述 |
|---|---|
| AbsoluteLayout | 将每个子元素定位在特定位置。 |
| BindableLayout | 可以通过将其绑定到项集合来自动生成其内容。 |
| FlexLayout | 允许子元素以不同的样式选项进行堆叠或换行。 |
| Grid | 类似表格的布局，子控件放置在行和列中。 |
| HorizontalStackLayout | 水平堆叠子元素。 |
| StackLayout | 水平或垂直堆叠子元素。 |
| VerticalStackLayout | 垂直堆叠子元素。 |

最后，我们将浏览 MAUI 支持的各个视图。它们列在表 4.3 中：

| 视图类型 | 描述 |
|---|---|
| ActivityIndicator | 使用动画显示应用程序正忙。 |
| BlazorWebView | 在 MAUI 内部托管 Blazor 应用程序。 |
| Border | 绘制边框或背景。 |
| BoxView | 绘制正方形或矩形。 |
| Button | 可点击的按钮。 |
| CarouselView | 显示可滚动的项集合。 |
| CheckBox | 可选中的复选框。 |

| 视图类型 | 描述 |
|---|---|
| CollectionView | 根据布局规范显示可滚动的项集合。 |
| ContentView | 启用创建自定义可重用控件。 |
| DatePicker | 允许选择特定日期。 |
| Editor | 接受多行文本输入。 |
| Ellipse | 绘制椭圆或圆形。 |
| Entry | 接受单行文本输入。 |

.NET MAUI 中有许多可用的视图，因此在多个表中显示它们会更容易。表 4.4 显示了其他视图：

| 视图类型 | 描述 |
|---|---|
| Frame | 在可配置边框内包装布局元素。 |
| GraphicsView | 用于绘制 2D 图形的画布。 |
| Image | 显示图像。 |
| ImageButton | 可执行某些操作的可点击图像。 |
| IndicatorView | 与 CarouselView 配合使用，并显示其上的项数。 |
| Label | 显示只读文本。 |
| Line | 显示一条线。 |
| ListView | 显示可选择项的可滚动列表。 |
| Path | 显示复杂的曲线状形状。 |
| Picker | 显示可选择一项的列表。 |
| Polygon | 显示任意 2D 多边形。 |
| Polyline | 显示带有多个顶点的线。 |
| ProgressBar | 显示给定长时间运行操作的进度。 |
| RadioButton | 允许用户在多个值之间切换。 |
| Rectangle | 显示矩形或正方形。 |
| RefreshView | 为可滚动内容启用下拉刷新功能。 |
| RoundRectangle | 显示带圆角的矩形或正方形。 |
| ScrollView | 允许滚动其子元素的容器元素。 |
| SearchBar | 启用搜索功能。 |
| Slider | 允许用户从范围中选择分数数值。 |

| 视图类型 | 描述 |
|---|---|
| Stepper | 允许用户从一系列增量值中选择分数数值。 |
| SwipeView | 启用滑动手势。 |
| Switch | 开/关样式切换。 |
| TableView | 表示表格。 |
| TimePicker | 允许选择特定时间。 |
| WebView | 允许显示任何可在浏览器中正常显示的任意 HTML。 |

表 4.4：其他 MAUI XAML 视图

然而，XAML 不是在 MAUI 中构建视图的唯一方式。由于每个元素在代码中都由一个类表示，您可以使用纯 C# 编写用户界面。这在 Xamarin.Forms 中也是可行的。但是，由于 MAUI 完全集成在当前版本的 .NET 中，还有一种在 Xamarin.Forms 中不可用的编写 UI 的方式。您可以使用 Blazor 来实现。

## 在 .NET MAUI 上使用 Blazor

Blazor 是一组技术，允许开发人员将 .NET 代码编译为 WebAssembly，即可在浏览器中运行的二进制代码。Blazor 的好处多种多样，从能够使用 C# 编写前端代码到运行低级编译代码的性能优势。由于 MAUI 和 Blazor 都完全集成在 .NET 中，您可以将这两种技术结合起来。现在您将学习如何操作。

虽然可以将 Blazor 依赖项追加到 MAUI 项目中，但有适用于带有 Blazor UI 的 MAUI 应用程序的项目模板。这使其可用。您需要在开发机上启用 MAUI 和 ASP.NET Core Web 开发工作负载。您需要后者，因为 Blazor 主要是一种 Web 开发技术。

我们将通过执行以下命令创建带有 Blazor UI 的 MAUI 项目：

```
dotnet new maui-blazor -o BlazorMauiApp
```

现在，我们可以查看项目结构，它应该如图 4.6 所示：

![](img/265a42bff2d6586a2228a1507e329219_115_0.png)

### 图 4.6: Blazor Maui App 项目结构

我们拥有所有标准 MAUI 组件，包括 App.xaml、MauiProgram.cs 和 MainPage.xaml。但这一次，我们的 MainPage.xaml 文件在其标记中包含 BlazorView 组件。我们还带有 RAZOR 扩展名的 Blazor 特定文件。并且我们有 wwwroot 文件夹，其中包含通常在 Web 应用程序中看到的 JavaScript、HTML 和 CSS 文件。

因此，MAUI 组件仅充当我们应用程序的基础。由于 BlazorView 是 UI 的主导组件，整个 UI 委托给 Blazor。

我们将在第 7 章：.NET 上的 Blazor 和 WebAssembly 中更详细地介绍 Blazor。但目前，我们将对现有代码进行一些修改，以查看它如何反映在我们正在构建的应用程序中。为此，我们将在 Pages 文件夹中找到 Counter.razor 文件。此页面类似于默认的 Blazor UI，因为它带有一个计数器和一个可点击的按钮来递增它。并且，就像之前一样，我们将通过将其绑定到变量来添加更改增量值的功能。因此，Counter.razor 文件的内容现在将如下所示：

```
@page "/counter"

<h1>Counter</h1>

<p role="status">Current count: @currentCount</p>

<input type="number" @bind="increment" />
```





## MAUI 架构模式

使用 MAUI，您可以直接使用项目模板附带的默认编码模式。但一旦您的应用程序变得更加复杂，您可能就需要开始使用经过验证的架构模式。否则，您的代码将难以维护。

MAUI 支持三种主要的架构模式：Model-View-ViewModel (MVVM)、ReactiveUI (RxUI) 和 Model-View-Update (MVU)。MVVM 是 MAUI 原生支持的模式，因此我们将查看其实现示例。其他两种模式通过第三方库在 MAUI 中启用。但我们仍将对每种模式进行概述。

## Model-View-ViewModel

MVVM 设计模式包含三个主要组件：Model、View 和 ViewModel。

- Model 是表示某些后端数据（如数据库记录）的组件。
- View 表示 UI 的单个页面。
- ViewModel 是持有直接绑定到特定视图中控件的数据的对象。

要展示 MVVM 实现示例，我们将通过执行以下命令创建一个新的 MAUI 项目：

```
dotnet new maui -o MvvmMauiApp
```

然后，我们将 MainPageViewModel.cs 文件放入项目文件夹，并用以下内容填充它：

```
namespace MvvmMauiApp
{
    public class MainPageViewModel
    {
        public int IncrementBy { get; set; } = 1;
    }
}
```

基本上，我们正在构建一个与之前类似逻辑的应用程序。但这次，我们的增量值将位于视图模型中，该模型将直接绑定到 UI 中的控件。为了使其工作，我们需要将 ViewModel 插入到 MainPage 类的构造函数中。然后，我们将此 ViewModel 映射到如下所示的 BindingContext 属性：

```
namespace MvvmMauiApp;
public partial class MainPage : ContentPage
{
    int count = 0;
    public MainPage(MainPageViewModel viewModel)
    {
        BindingContext = viewModel;
        InitializeComponent();
    }
    private void OnCounterClicked(object sender, EventArgs e)
    {
        count += ((MainPageViewModel)BindingContext).IncrementBy;
        if (count == 1)
            CounterBtn.Text = $"Clicked {count} time";
        else
            CounterBtn.Text = $"Clicked {count} times";
    }
    SemanticScreenReader.Announce(CounterBtn.Text);
}
```

现在，我们需要修改 MainPage.xaml 文件内的标记。首先，我们将用以下内容替换开头的 ContentPage 元素：

```
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
xmlns:local="clr-namespace:MvvmMauiApp"
x:Class="MvvmMauiApp.MainPage">
```

```
<ContentPage.BindingContext>
<local:MainPageViewModel />
</ContentPage.BindingContext>
```

在这里，我们指定了将用作 BindingContext 的类型。现在，我们将在 Button 元素标记之前添加以下元素：

```
<Entry
x:Name="IncrementInput"
Text="{Binding IncrementBy}"
HorizontalOptions="Center" />
```

此字段中的文本现在直接绑定到 MainPageViewModel 的 IncrementBy 属性。但是，由于此类现在通过其构造函数注入到 MainPage 中，我们需要在依赖注入容器中注册这两个类。为此，我们将打开 MauiProgram.cs 文件，并在 return builder.Build() 之前添加以下行：

```
builder.Services.AddTransient<MainPage>();
builder.Services.AddTransient<MainPageViewModel>();
```

现在，我们的应用程序功能应与我们创建的第一个应用程序相同。但这次，UI 与后端之间的交互是通过 ViewModel 绑定完成的。

现在，我们将简要了解可以通过第三方框架在 MAUI 应用程序中应用的架构模式。

## 通过第三方框架支持的 MAUI 模式

尽管这些模式在 MAUI 中不是原生可用的，但它们可以让 MAUI 开发人员的生活变得轻松得多。因此，它们仍然值得了解。

## ReactiveUI

ReactiveUI 模式将 MVVM 与响应式编程相结合。因此，如果您作为开发人员之前使用过 MVVM，您会看到许多熟悉的概念，例如 ViewModels 和数据绑定。但是，此模式还添加了许多用于快速高效更新 UI 的技术，因此 UI 会感觉比其他情况更加灵敏。

在 MAUI 上，ReactiveUI 模式可通过安装 ReactiveUI.Maui NuGet 包使用。其 API 文档可通过以下 URL 获取。

```
https://www.reactiveui.net/api/reactiveui.maui/
```

## Model-View-Update

MVU 模式由 Web 开发框架和库（如 React）推广开来。与 ReactiveUI 类似，它非常适合构建响应式用户界面。但是，其结构完全不同。

正如其名称所示，该模式包含三个主要组件：View、Model 和 Update。

View 表示用户界面及其所有数据。因此，它类似于 MVVM 中的 View 和 ViewModel。Model 表示应用程序的当前状态。Update 是一个函数，用于创建应用程序状态（即 Model）的新副本。

在 MAUI 上启用 MVU 的最简单方法是使用 Comet 库，该库由 Clancy.Comet NuGet 包表示。该包的代码仓库可通过以下链接找到。

```
https://github.com/dotnet/Comet
```

现在，我们将介绍在特定平台上运行和发布 MAUI 应用程序的过程。我们将从介绍在 Windows 上构建桌面应用程序的过程开始。

## 使用 MAUI 构建桌面应用程序

MAUI 可在两种桌面操作系统上使用：Mac 和 Windows。您也可以为 Linux 构建 MAUI 应用程序。但这只是一个纯社区支持的功能，未得到 Microsoft 官方支持。现在我们将讨论在 Windows PC 上运行和发布 MAUI 应用程序的过程。

## 准备桌面开发环境

在 Windows 上构建和运行 MAUI 应用程序之前，我们需要开启开发者模式。这可以在设置中找到。或者，如果您尝试从 IDE 运行应用程序，系统会提示您开启开发者模式。图 4.7 演示了此提示在 Visual Studio 中的样子：

![](img/265a42bff2d6586a2228a1507e329219_120_0.png)

**图 4.7：** 在 Windows 上启用开发者模式的提示

现在您的环境已准备好运行 MAUI 应用程序。我们将首先介绍以调试模式运行 MAUI 应用程序。

## 以调试模式运行桌面应用程序

与其他类型的应用程序一样，您应该能够调试 MAUI 代码库并在其中设置断点。为 MAUI 应用程序执行此操作的过程与任何其他应用程序类型相同。

如果您在 Windows 上运行 MAUI 应用程序，Windows 配置文件应默认启用。因此，您可以通过执行 .NET CLI 中的相应命令，或单击 IDE 中的 **运行** 按钮来运行应用程序。

如果我们启动之前创建的 SampleMauiApp 或 MvvmMauiApp 应用程序，我们预期会看到如图 4.8 所示的用户界面：

![](img/265a42bff2d6586a2228a1507e329219_121_0.png)

图 4.8：MAUI 用户界面

如果我们启动 BlazorMauiApp 并导航到 Counter 组件，我们应该期望看到图 4.9 所示的 UI：

![](img/265a42bff2d6586a2228a1507e329219_121_1.png)

图 4.9：Blazor MAUI 应用 UI

这结束了在桌面 PC 上启动 MAUI 应用程序过程的概述。现在，我们将了解如何发布它，以便可以在其他设备上部署。

## 发布桌面应用程序

如果您想将任何 Windows 应用程序部署到任何官方应用商店，或以其他方式在专业环境中分发，您的应用程序需要使用证书进行签名。否则，操作系统会抱怨该应用程序



来自未知发布者。但是，如果您仅为了评估和测试目的创建部署包，则并非严格必要。

与任何其他类型的 .NET 应用程序一样，发布 MAUI 应用最简单的方式是通过 IDE。您也可以通过 CLI 执行此操作，但过程会更复杂。要从 Visual Studio 发布应用程序，您只需在解决方案资源管理器中选择主应用程序项目，右键单击它，然后单击“发布”。随后，系统将提示您选择分发方法，如图 4.10 所示：

![](img/265a42bff2d6586a2228a1507e329219_122_0.png)

图 4.10：发布 MAUI Windows 应用时选择分发模式

随后，您将看到选择包签名方法的选项，您需要执行此操作以使包可用于生产环境。之后，您可以为包指定 CPU 架构。您只需按照所有步骤完成包生成过程即可。

这涵盖了在 Windows 桌面上运行和部署 MAUI 应用程序的过程。接下来，我们将了解如何为 Android 构建 MAUI 移动应用。

## 使用 MAUI 构建移动应用

您可以使用任何带有任何操作系统的机器为 Android 构建 MAUI 应用，只要它支持连接真实 Android 设备并以开发者模式运行，或使用模拟器。那么，让我们现在学习如何设置开发环境，以便在其上开始构建移动应用程序。

## 准备移动开发环境

在发布移动应用之前，测试它的最简单方法是使用模拟器。模拟器是一种紧密模拟真实移动设备的虚拟机。设置模拟器的最简单方法是使用 IDE。例如，在 Visual Studio 中，您可以单击“工具”选项卡，选择 Android，然后单击“Android SDK 管理器”，如图 4.11 所示：

![](img/265a42bff2d6586a2228a1507e329219_123_0.png)

图 4.11：Visual Studio 中的 Android SDK 管理器菜单选项

随后，您将能够从列表中选择任何模拟器并安装它。选择安装将提示您接受许可协议，如图 4.12 所示：

![](img/265a42bff2d6586a2228a1507e329219_123_1.png)

图 4.12：Android SDK 许可协议

模拟器安装需要一段时间。之后，我们将能够在其上运行应用程序。

## 在模拟器上运行移动应用

您将能够从 IDE 的“运行”菜单中选择模拟器作为执行目标，如图 4.13 所示：

![](img/265a42bff2d6586a2228a1507e329219_124_0.png)

图 4.13：从 Visual Studio 的“运行”菜单中选择 Android 模拟器

其余过程与在 Visual Studio 中运行任何其他类型的应用程序相同。一旦在选定 Android 模拟器的情况下单击“运行”，模拟器将启动，您的应用程序也将在其上启动。在运行期间，您将能够在代码中设置断点。

这结束了在 PC 上运行 Android MAUI 应用的主题。接下来，我们将了解发布应用的过程，以便您能够通过应用商店分发它。

## 发布移动应用

为 Android 发布 MAUI 应用的过程与为 Windows 发布它们并无太大区别。当 Android 被选为生成目标且生成配置被选为 Release 时，您只需在解决方案资源管理器中右键单击项目并单击“发布”。随后，它将带您进入 Android 特定的发布屏幕，如图 4.14 所示：

![](img/265a42bff2d6586a2228a1507e329219_124_1.png)

图 4.14：为 Android 发布 MAUI 应用

这将生成一个 APK 文件，可用于在 Android 设备上安装应用。该文件将位于项目中的以下位置：

```
bin/Release/net7.0-android
```

或者，可以从项目文件夹通过 CLI 执行以下命令：

```
dotnet build -f net7.0-android -c:Release
```

这结束了为 Windows 和 Android 发布 MAUI 应用的过程。现在，我们将介绍为 Mac 和 iOS 运行和发布 MAUI 应用的过程。

## 为 Mac OS 和 iOS 开发的局限性

当我们介绍为 Windows 构建 MAUI 应用的过程时，您可能已经注意到，所有步骤都暗示我们在 Windows 设备上执行。不存在 Windows 模拟器。如果您尝试在非 Windows 机器上运行 Windows 应用，它根本无法工作。

Mac 和 iOS 应用也存在类似的限制。您需要 Apple 设备来运行它们。但是，尽管 iOS 模拟器可用，但它们只能在另一台 Apple 设备上运行。原因之一是，您需要 Apple 帐户才能将应用部署到 Apple 的任何应用商店。但这不是唯一原因。要在开发机器上模拟 iOS，您需要一些特殊工具。Apple 拒绝为 Apple 自己的操作系统以外的任何操作系统发布这些工具中的任何一种。

## 为 iOS 发布应用所需的额外工具

通常，如果您想构建标准原生 iOS 应用，您将需要一个名为 Xcode 的 IDE。此 IDE 仅在 Mac 上提供。不幸的是，没有此 IDE 提供的工具，您无法模拟 iOS 设备。同样，您也无法为应用构建原生 iOS 部署包。因此，即使您打算使用 MAUI 开发 iOS 应用，您仍然需要安装 Xcode，可以通过以下链接找到：

https://developer.apple.com/xcode/

安装 Xcode 后，您需要将现有开发者帐户连接到它或创建一个新帐户。为此，您需要从 **Xcode** 菜单打开 **偏好设置** 对话框。然后，您需要选择 **账户** 选项卡。从出现的对话框中，您可以选择加号 (+) 按钮来添加新帐户。然后，您可以链接您的 Apple ID 并按照其余说明操作。

随后，您需要向项目文件添加一些元数据并对包进行签名。但是，如果缺少任何内容，发布工具应会通知您。同样，您可以将 Visual Studio for Mac 连接到 Mac 生成主机，以便使用 IDE 处理 MAUI 代码。如果您仍想使用完整的 IDE 功能，则需要这样做，因为 Xcode 并未设计为与 .NET 和 C# 配合使用。

然后，要为 iOS 发布应用程序，您需要从项目文件夹执行以下命令：

```
dotnet publish -f net7.0-ios -c Release
```

您的应用程序包将随后放置在项目的 bin 文件夹中。

## 为 Mac OS 应用稍微宽松的要求

如果您想为 Mac OS 发布 MAUI 应用程序，限制会稍微宽松一些。您不需要 Xcode 或任何其他额外工具。您甚至不需要超出任何标准 .NET IDE 或代码编辑器的任何东西。但是，如果您随后打算将应用发布到任何官方应用仓库，您仍然需要开发者帐户并需要对包进行签名。

Mac 仍将允许您下载和安装未签名的包。但会给出安全警告。我们现在已经完成了 .NET MAUI 的概述。

## 结论

在本章中，您了解到 .NET MAUI 是 Xamarin.Forms 的演进版本，允许开发者编写桌面和移动应用程序。与其前身不同，MAUI 与 .NET 7 完全集成，并可访问 C# 11 的所有最新语言特性。同样，其项目结构比 Xamarin.Forms 更易于使用。它还支持全系列移动和桌面操作系统。

由于 .NET MAUI 与 .NET 7 完全集成，它可以与任何 .NET 7 库和框架结合使用。例如，您可以使用 Blazor WebAssembly 构建其 UI。

.NET MAUI 支持三种主要架构模式：MVVM、RxUI 和 MVU。后一种模式允许之前没有使用 MAUI 经验的开发者快速学习它，因为该模式非常易于理解。

使 MAUI 特别方便的是，您可以在任何类型的机器上编写应用程序，并将其编译为任何其他受支持的操作系统。但是，有一个注意事项。如果您打算为 Mac 或 iOS 开发应用程序，您将需要 Mac 来执行此操作。这是因为 Apple 不允许开发者



发布未在Mac上开发的软件，并且它不为任何其他操作系统提供工具。

在即将到来的章节中，你将了解Entity Framework Core的最新版本，它用于通过在代码中对结构化SQL数据进行抽象来访问此类数据。

## 要点

- .NET MAUI可用于构建移动和桌面应用程序。
- MAUI是Xamarin.Forms的演进版本。
- MAUI完全集成在.NET 7中，并可完全访问最新的语言特性。
- MAUI用户界面的主要标记语言是XAML。
- MAUI的UI可以使用其他技术构建，包括Blazor WebAssembly。
- MAUI可以使用以下任一架构模式：MVVM、RxUI和MVU。
- 由于Apple施加的限制，为Mac或iOS构建的应用程序只能从Mac设备发布。

## 选择题

- 1. 可以在哪些操作系统上运行MAUI应用？
  - a. Android
  - b. iOS
  - c. Windows
  - d. 以上全部

- 2. MAUI与Xamarin.Forms的关键区别是什么？
  - a. Xamarin.Forms无法访问最新的C#语言特性，而MAUI可以
  - b. Xamarin.Forms无法运行Blazor WebAssembly，而MAUI可以
  - c. Xamarin.Forms主要面向移动端，而MAUI面向移动端和桌面端
  - d. 以上全部

- 3. 以下哪种架构模式不受MAUI支持？
  - a. ReactiveUI
  - b. MVVM
  - c. MVC
  - d. MVU

- 4. MAUI用于定义用户界面布局的主要语言是什么？
  - a. XML
  - b. XAML
  - c. JSON
  - d. HTML

## 答案

- 1. d
- 2. d
- 3. c
- 4. b

## 关键术语

- MAUI：多平台UI；用于在.NET上开发原生移动和桌面应用程序的框架。
- Xamarin.Forms：MAUI的前身，专门用于构建跨平台移动应用程序。
- MVVM：模型-视图-视图模型；一种由用户界面组件（视图）、后端数据抽象（模型）和填充用户界面的数据（视图模型）组成的架构模式。
- ReactiveUI：在MVVM基础上添加响应式编程组件的框架。
- MVU：模型-视图-更新，也称为Elm架构，是一种由用户界面（视图）、数据抽象（模型）以及在UI中触发某些操作时更新模型的组件（更新）组成的架构模式。

## 加入我们图书的Discord空间

加入图书的Discord工作区，获取最新动态、优惠、全球技术动态、新版本发布以及与作者的会议：

https://discord.bponline.com

![](img/265a42bff2d6586a2228a1507e329219_129_0.png)

# 第 5 章

## 使用Entity Framework 7进行数据库访问

## 简介

Entity Framework Core（EF Core）是.NET平台使用的对象关系映射器（ORM）。ORM的目的是允许应用程序代码通过将数据库中的对象抽象为代码中的对象（类、记录等）来与关系型数据库交互。.NET上还有其他可用的ORM，但它们由第三方开发和维护。EF Core由微软核心团队与.NET的其余部分一起开发。

在本章中，我们将介绍EF Core的最基本功能。到本章结束时，你将学会如何在应用程序代码中使用它来操作数据库中的数据。我们还将介绍从现有数据库创建EF Core代码的场景，以及从EF Core对象创建新数据库的过程。

此外，由于ORM与关系型数据库协同工作，你需要了解关系型数据库的基础知识才能完全理解ORM。因此，本章将简要概述关系型数据库概念。

最后，由于本书的范围是介绍C# 11和.NET 7的最新功能，我们将了解EF Core第7版中添加了哪些新功能，它正确地被称为EF7，而不是EF Core 7。因此，你不仅会了解EF Core的基础知识，还会了解如何使用其前沿功能。

## 结构

在本章中，我们将讨论Entity Framework 7的最新功能，包括以下主题：

- 关系型数据库基础知识简介
- Entity Framework 7简介
- EF7中的代码优先方法
- EF7中的数据库优先方法
- EF7的最新功能

## 目标

到本章结束时，你将学会如何使用EF7将.NET Core应用程序与数据库集成。你还将了解如何应用EF7的最新功能。

## 前提条件

要学习本章，你需要以下内容：

- 运行Windows、macOS或Linux操作系统的计算机
- .NET 7 SDK
- 合适的IDE或代码编辑器
- 熟悉C#基础知识

如果你尚未安装上述列出的任何依赖项，请按照第1章“熟悉.NET 7应用程序结构”中提供的说明进行设置，该章还对C#基础知识进行了回顾。

## 关系型数据库基础知识简介

由于EF7主要设计用于与关系型数据库互操作的ORM，因此在尝试了解ORM的工作原理之前，需要先了解关系型数据库的工作原理。幸运的是，在开始使用EF7之前，你不需要成为数据库专家。但你肯定需要了解基础知识。

## 关系型数据库管理系统和SQL概述

关系型数据库托管在关系型数据库管理系统（RDBMS）中。不同供应商制造了多种不同的RDBMS技术。尽管它们之间存在一些基本的架构差异，但也存在一些共同特征。无论供应商是谁，任何RDBMS都包含以下组件：

- 由表组成的数据库。
- 每个表都有严格的架构，这意味着它由固定数量的列组成，并且每个列只接受特定类型的数据（整数、文本、二进制/布尔值等）。
- 表通过所谓的外键相互引用，从而实现表之间的关系。
- SQL语言用于检索数据、操作数据以及修改数据库本身的结构。

结构化查询语言（SQL）是数据库管理的通用语言。不同的RDBMS供应商使用不同的SQL方言（或变体），因此为特定类型的RDBMS编写的语句不一定与另一供应商制造的另一种类型的RDBMS兼容。最基本的命令无论供应商如何都会相同或非常相似。例如，让我们来看看以下SQL表达式：

```
SELECT * FROM USERS
```

任何熟悉SQL的人都能判断这个表达式的作用。SELECT关键字表示我们正在选择一些数据。*符号表示我们正在选择所有字段。或者，我们也可以写下想要返回的特定字段。FROM是用于指定我们要从中检索数据的对象的关键字，该对象通常是一个表。USER是特定对象的名称。

通常，用于检索数据的SQL表达式称为查询。用于修改数据（插入或更新）的SQL表达式称为命令。

最流行的RDBMS类型如下：

- SQL Server：由微软作为专有产品制造，主要用于商业项目
- Oracle Database：由Oracle作为专有产品制造的主要RDBMS产品，主要用于商业项目
- MySQL：由Oracle维护的轻量级免费开源RDBMS，经常用于非商业项目
- PostgreSQL：具有高级功能的免费开源RDBMS，主要用于商业项目

现在，让我们来看看RDBMS表的典型结构。

## 表、关系和规范化

由于关系型数据库在表中存储数据，我们将查看这样一个表的示例。然后，我们将对其进行一些更改，以突出显示RDBMS的基本功能。

假设我们有一个为拥有多个工厂的公司管理数据的系统。该系统背后的数据库将存储工厂员工、薪资、班次、职位等信息。最初，我们会将这些信息存储在一个单表中，该表将包含以下列，如表5.1所示：

| 列名 | 数据类型 |
|---|---|
| 名 | 文本 |
| 姓 | 文本 |
| 职位 | 文本 |
| 年薪 | 十进制 |
| 出生日期 | 日期 |
| 加入公司日期 | 日期 |
| 雇佣地点 | 文本 |
| 工厂名称 | 文本 |
| 班次开始 | 时间 |
| 班次结束 | 时间 |

表5.1：包含员工信息的初始扁平表结构

尽管这种存储数据的方式没有任何障碍，但这种方法存在许多问题。

- 首先，这只是一个包含所有员工数据的扁平表。这是我们可以在Excel电子表格中轻松完成的事情。那么，我们为什么还需要设置RDBMS呢？
- 其次，将所有信息存储在单个表中会使应用任何变更变得更加困难。例如，职位名称的数量可能非常有限



带有关联薪资。此外，员工工作的工厂数量是有限的。但是，如果某个职位的关联薪资增加了怎么办？或者，如果某个特定工厂关闭，其员工需要转移到附近的工厂怎么办？如果你将职位、薪资和站点数据与员工信息存储在同一张表中，那么你就需要查找并更新每条包含过期信息的记录。如果你拥有一个拥有数千名员工的大型组织，那么这个过程可能需要更长时间。

- 此外，单一扁平表使得存储员工班次信息变得困难。我们目前有班次开始和结束时间。如果给定员工始终执行相同的班次，且工厂仅在特定日期开放，这还可以。但如果情况并非如此呢？如果工厂全天候（24/7）开放，且每位员工可能要组合执行不同的班次呢？或者，如果同一员工在不同工厂之间轮班呢？在扁平表中存储这些信息会非常困难。你要么需要将此信息存储在自由文本字段中（这将更难以查询），要么需要多个冗余列来存储多个开始和结束时间以及工作天数。

这些或许是将大量数据存储在扁平表中最明显的缺点。但关系型数据库能够解决所有这些问题。我们需要做的就是将这个扁平表转换为相互关联的多个表。接下来我们将这样做。

## 引入主键

在拆分我们的表之前，我们将首先向其中添加一个主键。主键是每行中具有唯一值的列。或者它可以是多个列的组合，但每行中值的组合仍然必须是唯一的。

使用主键有多种优势。但主要优势如下：

- 主键既充当记录的唯一标识符，也充当其索引，因此特定记录的检索速度更快。

- 一个表的主键可以用作另一个表中所谓的外键，从而实现两个表之间的关系。

那么，我们可以在表中使用什么作为主键呢？嗯，理论上，我们可以使用名和姓的组合。但是，这不能保证每行都有唯一的组合，因为存在同名同姓的不幸之人。也许我们可以添加出生日期。即便如此，也不一定能保证唯一性。此外，主键中包含不同的数据类型会使其更加复杂且更难管理。

为了解决这个问题，我们将采用这种情况下通常做的方法，添加另一列来仅存储主键。它将是一个带有自动生成的顺序值的整数列，因此每条记录都保证具有唯一值。这种类型的列通常称为标识列。其名称可以是 id 或 表名_id，例如 employee_id。接下来，我们将应用称为规范化的技术，将表拆分为多个表。

## 规范化和外键关系

规范化是将一个表中的重复和冗余数据移除，并移入单独表格的过程，原始表仍然可以引用这些表格。这样一来，每个值都将存储在其自己的表中，而不是被重复。然后，如果另一个表需要引用这个值，它将引用存储该值的表中记录的索引。因此，如果你随后需要更改该值（例如工厂名称或职位名称），只需在一个位置进行更改。

现在，我们将把规范化应用到我们自己的数据上。由于我们有有限数量的工作类型，每种类型都有自己的年薪，我们将把工作信息移入单独的表中，该表的结构如表 5.2 所示：

| 列名 | 数据类型 | 备注 |
|---|---|---|
| 职位 ID | 整数（标识） | 主键 |
| 职位名称 | 文本 | |
| 薪酬 | 十进制 | |

表 5.2: 工作表的结构

接下来，我们可以创建一个包含工厂信息的表，结构如表 5.3 所示：

| 列名 | 数据类型 | 备注 |
|---|---|---|
| 工厂 ID | 整数（标识） | 主键 |
| 工厂名称 | 文本 | |
| 工厂位置 | 文本 | |

表 5.3: 工厂表的结构

我们稍后再处理班次表。目前，我们将回到包含其余员工数据的表，其结构现在如表 5.4 所示：

| 列名 | 数据类型 | 备注 |
|---|---|---|
| 员工 ID | 整数（标识） | 主键 |
| 名 | 文本 | |
| 姓 | 文本 | |
| 出生日期 | 日期 | |
| 加入公司日期 | 日期 | |
| 职位 ID | 整数 | 外键（匹配工作表的主键） |

这里，我们通过外键展示了两个表之间关系的第一个例子。**员工** 表中的职位 ID 列引用 **工作** 表中的职位 ID 列。在这里，工作与员工之间是一对多关系，因为可以有多个员工拥有相同的职位名称。在前面的示例（以及任何其他外键关系实例中），你放入 **员工** 表的职位 ID 列中的值必须匹配 **工作** 表职位 ID 列中存在的值。

最后，我们将添加一个 **班次** 表，其结构如表 5.5 所示：

| 列名 | 数据类型 | 备注 |
|---|---|---|
| 班次 ID | 整数（标识） | 主键 |
| 星期 | 整数 | 必须在 1 和 7 之间 |
| 开始时间 | 时间 | |
| 结束时间 | 时间 | |
| 员工 ID | 整数 | 外键（员工表的主键） |
| 工厂 ID | 整数 | 外键（工厂表的主键） |

现在，我们可以轻松存储关于员工被分配执行的班次的足够详细信息。现在，还可以通过班次表将员工与多个工厂关联。因此，员工与工厂之间现在存在多对多关系。

这就结束了对关系型数据库的概述。当然，这个主题要大得多，尤其是因为每种关系型数据库管理系统都有自己的细微差别。但我们已经涵盖了足够的基础知识，以便理解 EF7 的工作原理。那么，让我们为使用它设置环境。

## 介绍实体框架 7

到目前为止，我们简要提到过，关系型数据库依赖于称为 SQL 的语言来进行数据检索和操作。但是，如果你使用 ORM，例如实体框架 7（EF7），在大多数情况下你不需要直接使用 SQL。你的表和关系将由代码中的对象表示，在 C# 中，这些对象通常是类或记录。ORM 将为你完成所有必要的映射。

要开始使用 EF7，你需要两样东西：EF CLI 工具和代表特定关系型数据库管理系统提供程序的 NuGet 包。

EF7 支持以下提供程序：

- Microsoft SQL Server: 由 `Microsoft.EntityFrameworkCore.SqlServer` NuGet 包表示。
- SQLite: 由 `Microsoft.EntityFrameworkCore.Sqlite` NuGet 包表示。
- Azure Cosmos DB: 由 `Microsoft.EntityFrameworkCore.Cosmos` NuGet 包表示。
- PostgreSQL: 由 `Npgsql.EntityFrameworkCore.PostgreSQL` NuGet 包表示。
- MySQL: 由 `Pomelo.EntityFrameworkCore.MySql` NuGet 包表示。
- 内存数据库: 由 `Microsoft.EntityFrameworkCore.InMemory` NuGet 包表示。

并非所有这些提供程序都代表真正的关系型数据库。例如，Azure Cosmos DB 是文档存储，是另一种类型的数据库。同样，内存数据库也不是真正的数据库。尽管如此，关系型数据库仍然是 EF7 设计用于使用的主要数据库类型。

要安装 EF CLI 工具，可以在终端中执行以下命令：

```
dotnet tool install --global dotnet-ef
```

如果你已经安装了这些工具，可以执行以下命令将其更新到最新版本：

```
dotnet tool update --global dotnet-ef
```

你可以在任何支持 .NET 的操作系统上使用 EF7。但适用于 Windows 的 Visual Studio 2022 提供了最丰富的用户体验。例如，Visual Studio 2022 自带名为 LocalDB 的 SQL Server 内置版本，因此你不需要手动设置 SQL Server 实例。它只需通过 Visual Studio 启用即可。





安装程序。你只需打开安装程序，单击 Visual Studio 2022 实例旁边的 **修改** 按钮，并选择安装 **数据存储和处理** 工作负载，如图 5.1 所示：

![](img/265a42bff2d6586a2228a1507e329219_138_0.png)

图 5.1: 安装数据存储和处理工作负载

安装完成后，我们将能够通过从 **视图** 选项卡中选择 **SQL Server 对象资源管理器** 选项来访问 SQL Server，如图 5.2 所示：

![](img/265a42bff2d6586a2228a1507e329219_138_1.png)

图 5.2: 访问 SQL Server 对象资源管理器

这就是你开始使用 EF7 所需的一切。现在，我们将了解如何在代码中使用 EF7。我们将从应用其一项最强大的功能开始——能够纯粹从代码创建全新数据库。这被称为 **代码优先方法**。

## EF7 中的代码优先方法

代码优先方法不仅能让你从代码创建完整的数据库，还允许你使用初始数据填充数据库。现在，我们将介绍在应用程序中设置 Entity Framework 所需的步骤，使其自动为你生成数据库，然后用一些数据填充它。我们将从 EF7 基础知识开始。

## 添加 Entity Framework 代码

Entity Framework 常用于 ASP.NET Core 模型-视图-控制器 (MVC) 应用程序中。我们将在第 6 章：.NET 上的 Web 应用程序类型 中详细介绍此类应用程序。但是，目前，我们将通过执行以下命令创建一个带有数据库访问功能的 MVC Web 应用程序：

```
dotnet new mvc -o MvcDataApp
```

接下来，我们将进入 MvcDataApp 项目文件夹并运行以下命令来安装包含 EF7 诊断的 NuGet 包。或者，你可以通过 IDE 的 GUI 安装此包。

```
dotnet add package Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore
```

接下来，我们将安装以下 NuGet 包，其中包含 SQL Server 的 Entity Framework 提供程序：

```
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
```

现在，我们准备好添加将表示数据库表的对象了。我们将使用之前在介绍数据库规范化时描述过的同一工厂管理解决方案。

## 添加实体对象

我们将添加的第一个对象将表示 Jobs 表中的一个条目。要添加该对象，我们将把 Job.cs 文件添加到项目的 Models 文件夹中，并用以下代码填充它：

```
using System.ComponentModel.DataAnnotations.Schema;

namespace MvcDataApp.Models;

public record Job
{
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int JobId { get; set; }
    public string JobTitle { get; set; }
    [Column(TypeName = "decimal(8, 2)")]
    public decimal Compensation { get; set; }
    public ICollection<Employee> Employees { get; set; }
}
```

我们使用 record 作为基础类型。此关键字已在 C# 10 中添加。它类似于类，但主要设计用于表示数据库记录。但是，使用类也可以使代码正常工作。

此代码包含一些我们添加的特性属性，用于演示 EF7 的功能。第一个是 **DatabaseGeneratedAttribute**，我们将其放置在 **JobId** 属性上方。此属性并非严格必要，因为根据命名约定，该属性将被识别为主键标识列。但我们将其放在那里是为了演示如何将任意列标记为主键标识。

SQL Server 中的 decimal 数据类型要求精度和小数位数。精度是我们允许存储的总位数。小数位数是小数点后可以有的位数。为了指定此信息，我们添加了 **Column** 特性。

Entity Framework 对象将一对多关系表示为集合。在我们的例子中，由于 **Job** 实体与 **Employee** 记录之间存在一对多关系，因此我们在 Job 记录中有一个 **Employee** 对象集合。

接下来，我们将添加员工记录的定义。我们将再次将 **Employee.cs** 文件放入 **Models** 文件夹，并用以下代码填充它：

```
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace MvcDataApp.Models;

public record Employee
{
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int EmployeeId { get; set; }
    [StringLength(20)]
    public string FirstName { get; set; }
    [StringLength(20)]
    public string LastName { get; set; }
    public DateTime DateOfBirth { get; set; }
    public DateTime StartDate { get; set; }
    public int JobId { get; set; }
    public Job Job { get; set; }
    public ICollection<Shift> Shifts { get; set; }

    [NotMapped]
    public string FullName => FirstName + " " + LastName;
}
```

在这里，我们添加了一些更有用的特性。**StringLength** 特性将在数据库列上添加约束，将其限制为特定数量的字符。**NotMapped** 特性添加到代码中可能有用但不应表示数据库列的属性上。

由于每个 Employee 实体只能与一个 Job 实体相关联，因此我们添加了一个单数 Job 属性。但是，由于 Employee 可以与多个 Shift 实体关联，因此我们有一个表示 Shift 实体集合的 Shifts 属性。

接下来，我们将带有以下内容的 Factory.cs 文件添加到 Models 文件夹中：

```
using System.ComponentModel.DataAnnotations.Schema;

namespace MvcDataApp.Models;

public record Factory
{
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int FactoryId { get; set; }
    public string FactoryName { get; set; }
    public string Location { get; set; }

    public ICollection<Shift> Shifts { get; set; }
}
```

最后，我们将添加表示 Shift 实体的以下对象：

```
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace MvcDataApp.Models;

public record Shift
{
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int ShiftId { get; set; }
    [Range(1, 7)]
    public int WeekDay { get; set; }
    public TimeSpan StartTime { get; set; }
    public TimeSpan EndTime { get; set; }
    public int FactoryId { get; set; }
    public int EmployeeId { get; set; }

    public Employee Employee { get; set; }
    public Factory Factory { get; set; }
}
```

我们现在有表示之前描述的所有数据库表的实体对象。此类中的属性映射到 SQL 数据类型。我们还可以对这些数据类型应用其他约束，就像我们对 WeekDay 属性使用 Range 特性所做的那样。在我们的示例中，我们允许插入到相应整数列中的唯一值是 1 到 7 之间。

现在，我们需要让 Entity Framework 知道这些对象表示数据库表中的实体。为此，我们需要添加所谓的数据库上下文并对其进行注册。

## 添加数据库上下文

数据库上下文是派生自 Entity Framework DbContext 基类的自定义类。此类允许我们注册打算映射到数据库表的所有实体对象。

在我们的例子中，我们将把数据库上下文类命名为 FactoryManagerContext。要创建它，我们将在项目根文件夹内创建一个 Data 文件夹，并向其中添加 FactoryManagerContext.cs 文件，包含以下代码：

```
using Microsoft.EntityFrameworkCore;
using MvcDataApp.Models;

namespace MvcDataApp.Data;

public class FactoryManagerContext : DbContext
{
    public FactoryManagerContext(DbContextOptions<FactoryManagerContext>
options) : base(options)
    {
    }

    public DbSet<Employee> Employees { get; set; }
    public DbSet<Factory> Factories { get; set; }
    public DbSet<Job> Jobs { get; set; }
    public DbSet<Shift> Shifts { get; set; }
}
```

我们为之前添加的每种实体类型添加了一个 DbSet 属性。现在，我们需要注册此数据库上下文对象，并将其与 SQL Server 实例的特定连接字符串关联。我们将在 Program.cs 文件中执行此操作，该文件开头将具有以下内容：

```
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddControllersWithViews();

var app = builder.Build();

CreateDbIfNotExists(app);

// Configure the HTTP request pipeline.
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Home/Error");
    // The default HSTS value is 30 days. You may want to change this
    // for production scenarios, see https://aka.ms/aspnetcore-hsts.
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();

app.UseRouting();





app.UseAuthorization();

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.Run();

static void CreateDbIfNotExists(IHost app)
{
    using var scope = app.Services.CreateScope();
    var services = scope.ServiceProvider;
    try
    {
        var context = services.GetRequiredService<FactoryManagerContext>();
        DbInitializer.Initialize(context);
    }
    catch (Exception ex)
    {
        var logger = services.GetRequiredService<ILogger<Program>>();
        logger.LogError(ex, "Failed to create the DB.");
    }
}

我们将首先将以下 using 语句添加到 Program.cs 文件中：

```
using Microsoft.EntityFrameworkCore;
using MvcDataApp.Data;
```

然后，我们将在 builder.Build() 之前的任何位置添加以下代码行：

```
builder.Services
    .AddDbContextFactory<FactoryManagerContext>(options =>
    options
    .UseSqlServer(builder
    .Configuration
    .GetConnectionString("DefaultConnection")));
builder.Services.AddDatabaseDeveloperPageExceptionFilter();
```

在此，我们已使用键为 **DefaultConnection** 的数据库连接字符串注册了数据库上下文。**AddDatabaseDeveloperPageExceptionFilter** 方法调用将通过将错误输出为 HTML 来帮助我们调试数据库设置中的任何错误。但是，在生产环境中使用此行是不良实践。

为了使数据库连接正常工作，我们需要将此条目添加到设置中。为此，我们将 **ConnectionStrings** 节添加到 **appsettings.json** 文件中，并在其中包含 **DefaultConnection** 条目。以下示例显示了使用内置 **LocalDB** 连接的 **appsettings.json** 文件的内容：

```
{
    "Logging": {
        "LogLevel": {
            "Default": "Information",
            "Microsoft.AspNetCore": "Warning"
        }
    },
    "AllowedHosts": "*",
    "ConnectionStrings": {
        "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=FactoryManager;Trusted_Connection=True;MultipleActiveResultSets=true"
    }
}
```

现在，我们已在应用程序中完全配置了 Entity Framework。接下来，我们将添加一些额外代码，以充分利用代码优先方法。

## 添加数据库创建脚本

如果我们对 Entity Framework 应用代码优先方法，则在首次启动应用程序时，将在连接字符串指定的位置生成数据库。为启用此功能，我们可以将 **DbInitializer** 类添加到 **Data** 文件夹中，并向其中添加以下内容：

```
using MvcDataApp.Models;

namespace MvcDataApp.Data;

public class DbInitializer
{
    public static void Initialize(FactoryManagerContext context)
    {
        context.Database.EnsureCreated();

        if (context.Jobs.Any())
        {
            return;
        }
    }
}
```

如果数据库不存在，Initialize 方法将创建一个数据库。这是通过在数据库上下文对象的 Database 属性上调用 EnsureCreated 方法来完成的。此外，如果 Jobs 表中已存在一些数据，此代码将退出。这样做是为了在我们已经执行过数据插入步骤时可以跳过这些步骤。

要添加数据插入步骤，我们需要向 Initialize 方法添加更多代码。由于这是一个相对较长的脚本，我们将分步添加。首先，我们将添加以下代码以向 Jobs 表添加一些条目：

```
var jobs = new Job[]
{
    new Job
    {
        JobTitle = "Manager",
        Compensation = 50000
    },
    new Job
    {
        JobTitle = "Laborer",
        Compensation = 25000
    }
};
foreach (var j in jobs)
{
    context.Jobs.Add(j);
}
context.SaveChanges();
```

在此，我们正在创建一个 `Job` 对象集合。然后，我们将它们中的每一个添加到数据库上下文的 Jobs 数据集中。然后，我们正在调用 `SaveChanges` 方法。

在准备插入数据后调用 `SaveChanges` 方法至关重要。这是执行将数据实际插入数据库的方法。在调用它之前，所有数据都将仅驻留在内存中。

接下来，我们将向 `Employees` 表添加一些数据：

```
var employees = new Employee[]
{
    new Employee
    {
        FirstName = "John",
        LastName = "Smith",
        DateOfBirth = DateTime.Parse("1992-10-01"),
        StartDate = DateTime.Parse("2020-09-01"),
        JobId = 1,
    },
    new Employee
    {
        FirstName = "Alexander",
        LastName = "Marshall",
        DateOfBirth = DateTime.Parse("1982-09-12"),
        StartDate = DateTime.Parse("2017-09-01"),
        JobId = 2,
    },
    new Employee
    {
        FirstName = "Michael",
        LastName = "Davidson",
        DateOfBirth = DateTime.Parse("1989-05-11"),
        StartDate = DateTime.Parse("2010-09-01"),
        JobId = 2,
    },
};
foreach (var e in employees)
{
    context.Employees.Add(e);
}
context.SaveChanges();
```

随后，我们将添加一些 **Factories** 实体：

```
var factories = new Factory[]
{
    new Factory
    {
        FactoryName = "Best Cookies",
        Location = "New York"
    }
};
foreach (var f in factories)
{
    context.Factories.Add(f);
}
context.SaveChanges();
```

然后，我们可以应用相同的原则来插入任意数量的 **Shifts** 数据，如以下示例所示：

```
var shifts = new Shift[]
{
    new Shift
    {
        WeekDay = 1,
        StartTime = new TimeSpan(9, 0, 0),
        EndTime = new TimeSpan(17, 0, 0),
        FactoryId = 1,
        EmployeeId = 1
    },
    new Shift
    {
        WeekDay = 2,
        StartTime = new TimeSpan(9, 0, 0),
        EndTime = new TimeSpan(17, 0, 0),
        FactoryId = 1,
        EmployeeId = 1
    },
};
foreach (var s in shifts)
{
    context.Shifts.Add(s);
}
context.SaveChanges();
```

请注意，我们并未手动插入标识列。这是因为数据库会自动为我们完成此操作。如果我们将数据插入到新创建的数据库中，则每个表中第一条记录的标识值将为 1。下一条将为 2，每条记录的标识值都将自动递增 1。我们的外键列值正是基于此原则。例如，由于我们只有两个 Job 实体，Employees 表中的 JobId 列只能具有值 1 和 2。

现在，我们只需添加一些代码，以便在应用程序启动时调用此脚本。为此，我们将首先向 Program.cs 文件添加以下方法：

```
static void CreateDbIfNotExists(IHost app)
{
    using var scope = app.Services.CreateScope();

    var services = scope.ServiceProvider;
    try
    {
        var context = services.GetRequiredService<FactoryManagerContext>();
        DbInitializer.Initialize(context);
    }
    catch (Exception ex)
    {
        var logger = services.GetRequiredService<ILogger<Program>>();
        logger.LogError(ex, "Failed to create the DB.");
    }
}
```

然后，我们将通过将 app 变量传递给它来调用此方法：

```
CreateDbIfNotExists(app);
```

现在，我们已准备好启动应用程序并查看数据库是如何生成的。

## 通过运行应用程序创建数据库

我们可以通过从控制台执行 dotnet run 命令或通过 IDE 来启动应用程序。由于我们尚未创建数据库，应预期会在控制台中看到各种 SQL 语句显示。然后，当应用程序启动并运行后，我们可以打开 SQL Server 对象资源管理器并查看新创建的数据库。图 5.3 显示了 **Jobs** 表中的数据应呈现的样子：

| JobId | JobTitle | Compensation |
|---|---|---|
| 1 | Manager | 50000.00 |
| 2 | Laborer | 25000.00 |

**图 5.3：** Jobs 表中的数据

图 5.4 演示了您应在 **Factories** 表中看到的内容：

| FactoryId | FactoryName | Location |
|---|---|---|
| 1 | Best Cookies | New York |

**图 5.4：** Factories 表中的数据

我们预期在 **Employees** 表中看到的数据如图 5.5 所示：

| EmployeeId | FirstName | LastName | DateOfBirth | StartDate | JobId |
|---|---|---|---|---|---|
| 1 | John | Smith | 01/10/1992 | 01/09/2020 | 1 |
| 2 | Alexander | Marshall | 12/09/1982 | 01/09/2017 | 2 |
| 3 | Michael | Davidson | 11/05/1989 | 01/09/2010 | 2 |

**图 5.5：** Employees 表中的数据

最后，具体取决于我们向 **Shifts** 表添加了哪些记录，其数据将类似于图 5.6 中所示的内容：

| ShiftId | WeekDay | StartTime | EndTime | FactoryId | EmployeeId |
|---|---|---|---|---|---|
| 1 | 1 | 09:00:00 | 17:00:00 | 1 | 1 |
| 2 | 3 | 09:00:00 | 17:00:00 | 1 | 1 |
| 3 | 5 | 09:00:00 | 17:00:00 | 1 | 1 |
| 4 | 4 | 09:00:00 | 17:00:00 | 1 | 1 |
| 5 | 5 | 09:00:00 | 17:00:00 | 1 | 1 |
| 6 | 1 | 09:00:00 | 17:00:00 | 1 | 2 |
| 7 | 2 | 09:00:00 | 17:00:00 | 1 | 2 |
| 8 | 3 | 09:00:00 | 17:00:00 | 1 | 2 |
| 9 | 4 | 09:00:00 | 17:00:00 | 1 | 2 |
| 10 | 5 | 09:00:00 | 17:00:00 | 1 | 2 |
| 11 | 1 | 09:00:00 | 17:00:00 | 1 | 3 |
| 12 | 2 | 09:00:00 | 17:00:00 | 1 | 3 |
| 13 | 3 | 09:00:00 | 17:00:00 | 1 | 3 |
| 14 | 4 | 09:00:00 | 17:00:00 | 1 | 3 |
| 15 | 5 | 09:00:00 | 17:00:00 | 1 | 3 |

**图 5.6：** Shifts 表中的数据





这总结了 EF7 中代码优先方法的概述。但你也可以采取相反的方式。你可以通过反向工程现有数据库来自动创建实体对象。接下来我们将看看这一点。

## EF7 中的数据库优先方法

EF7 CLI 工具可以从现有数据库连接中创建完整的 Entity Framework 代码。该工具并不完美，而且非常频繁地，你需要重构自动生成的类并从中删除冗余代码。但生成的实体对象通常仍能以合理的准确度表示数据库表。

## 从现有数据库创建 EF7 模型

在开始对现有数据库进行反向工程之前，我们需要将以下 NuGet 包添加到要在其中执行此操作的项目中：

```
Microsoft.EntityFrameworkCore.Design
```

然后，我们需要添加一个代表我们打算使用的特定数据库提供程序的 NuGet 包。例如，要使用 SQL Server 提供程序，我们将添加以下 NuGet 包：

```
Microsoft.EntityFrameworkCore.SqlServer
```

然后，要触发反向工程过程，你需要从项目文件夹中执行以下命令：

```
dotnet ef dbcontext scaffold <database connection string> <the name of the database provider NuGet package>
```

这将启动脚手架过程，该过程包括读取数据库架构并根据该架构自动生成代码。我们在代码优先方法中手动创建的 EF 对象（例如 DB 上下文和数据模型）会自动创建。

你可以应用一些其他参数。例如，如果只想包含特定表，可以多次使用 --table 参数。或者，可以使用 --schema 参数仅包含特定架构中的对象。例如，如果我们想要反向工程之前创建的 SQL Server 数据库，并且只包含默认 dbo 架构中的对象，我们将执行以下命令：

```
dotnet ef dbcontext scaffold "Server=(localdb)\\mssqllocaldb;Database=FactoryManager;Trusted_Connection=True;MultipleActiveResultSets=true" Microsoft.EntityFrameworkCore.SqlServer --schema dbo
```

我们还可以通过从 .NET 机密中检索连接字符串而不是使用明文值来提高此命令的安全性。为此，我们首先需要通过执行以下命令来添加一个机密条目：

```
dotnet user-secrets set ConnectionStrings:Default "Server=(localdb)\\mssqllocaldb;Database=DatabaseFactoryManager;Trusted_Connection=True;MultipleActiveResultSets=true"
```

然后，我们可以通过引用机密的键而不是实际值来修改原始命令：

```
dotnet ef dbcontext scaffold Name=ConnectionStrings:Default Microsoft.EntityFrameworkCore.SqlServer --schema dbo
```

现在，我们可以创建另一个 Web 应用程序项目，向其中添加必要的 NuGet 包，并在项目文件夹中运行上述命令之一。

## 查看自动生成的代码

在新项目文件夹中运行这些命令后，我们应该期望所有实体对象都存在于其中，连同数据库上下文一起，如图 5.7 所示：

![](img/265a42bff2d6586a2228a1507e329219_152_0.png)

图 5.7：项目文件夹中的自动生成代码

如果我们打开包含实体对象的文件之一，它将类似于图 5.8 中显示的内容：

```
using System;
using System.Collections.Generic;
using System.Text;

namespace DatabaseFirstDataApp
{
    public partial class Employee
    {
        public Employee()
        {
            Shifts = new HashSet<Shift>();
        }

        public int EmployeeId { get; set; }
        public string FirstName { get; set; } = null!;
        public string LastName { get; set; } = null!;
        public DateTime DateOfBirth { get; set; }
        public int InternalStartDate { get; set; }
        public int? JobId { get; set; }
        public virtual Job? Job { get; set; } = null!;
        public virtual ICollection<Shift> Shifts { get; set; }
    }
}
```

图 5.8：自动生成的员工实体类

如你所见，代码可能需要一些重构和冗余条目的删除。例如，我们可以清楚地看到，不需要前面示例中的任何 using 语句。但它仍然能为我们节省大量时间，因为我们不必手动编写任何实体类。

这总结了 Entity Framework 最基本功能的概述。现在，我们将看看添加到 EF7 中的新功能。

## EF7 的最新功能

Entity Framework 7 版本，与之前发布的每个版本一样，附带自己的一组有用功能。这些功能超出了简单的错误修复和性能改进。

## 通过 T4 模板控制数据库优先

T4 模板已被各种 Microsoft 技术使用多年。这些模板主要用于根据特定规则生成文本。T4 模板的格式允许开发人员应用文本和控制逻辑的复杂混合来生成任何复杂度的文档。现在，T4 模板可用于为 EF7 应用数据库优先反向工程定义复杂配置。

并非所有数据库都像单个架构中的表集合那样简单。有许多企业数据库使用大量表、多个架构和复杂业务规则。有时你不希望在 ORM 代码中表示所有这些内容。这时 T4 模板可能特别有用。

## 受保护的键

默认情况下，Entity Framework 使用的标识对象使用 int 数据类型来表示主键 `identity` 属性。该属性需要同时具有 getter 和 setter，这可能会引起一些问题。尽管数据库中 `identity` 列内的值旨在不可变，但在表示数据库记录的对象中，它只是一个可写的 int。因此，没有什么能阻止你意外修改键值并得到意外结果，例如在数据库中更新错误的记录。

为了防止这些情况，EF7 添加了受保护键的概念。受保护键是包装在其自身类中的键。该值可以通过构造函数来模拟，因此 Entity Framework 仍然可以将值从数据库提取到实体对象中。但是，一旦创建，该值就无法修改。

要应用受保护键，我们可以对自动生成的 `Employee` 实体类进行以下修改：

```
namespace DatabaseFirstDataApp
{
    public partial class Employee
    {
        public Employee()
        {
            Shifts = new HashSet<Shift>();
        }

        public EmployeeKey EmployeeId { get; set; }
        public string FirstName { get; set; } = null!;
        public string LastName { get; set; } = null!;
        public DateTime DateOfBirth { get; set; }
        public DateTime StartDate { get; set; }
        public int JobId { get; set; }

        public virtual Job Job { get; set; } = null!;
        public virtual ICollection<Shift> Shifts { get; set; }
    }
}
```

```
public class EmployeeKey
{
    public EmployeeKey(Func<int> generator) => EmployeeId = generator();
    public EmployeeKey(int id) => EmployeeId = id;
    public int EmployeeId { get; private set; }
}
```

如我们所见，我们没有将 **员工 ID** 属性设为 **整数**，而是将其设为 **员工键** 类，该类充当只读 **整数** 属性的包装器。该类有两个构造函数。一个接受 **整数** 值，而另一个接受返回 **整数** 值的函数。因此，它与 Entity Framework 可能调用的任何代码兼容。

## 表-每具体类型 (TPC) 映射

EF7 的前身 EF Core 6 有两种处理相互继承的实体对象的方法：

- **表-每层次结构 (TPH)** 映射，其中每个完整的继承层次结构由单个表表示。
- **表-每类型 (TPT)** 映射，其中任何类型（包括抽象类型）都被放入各自的单独表中，这些表通过外键关系相互引用。

现在，添加了第三种映射类型，**表-每具体类型 (TPC)**，它基于层次结构中的每个具体类型创建一个表。

为了解释不同类型的映射如何工作，让我们修改我们原来的代码优先应用程序。让我们向 **模型** 文件夹添加一个 **人员.cs** 文件，并用以下代码填充它：

```
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace MvcDataApp.Models;

public abstract record Person
{
    public int Id { get; set; }
}
```




[StringLength(20)]
public string FirstName { get; set; }
[StringLength(20)]
public string LastName { get; set; }
public DateTime DateOfBirth { get; set; }

[NotMapped]
public string FullName => FirstName + " " + LastName;
}

我们将修改 Employee 记录，使其从此基础记录继承：

```
namespace MvcDataApp.Models;
```

```
public record Employee : Person
{
    public DateTime StartDate { get; set; }
    public int JobId { get; set; }

    public Job Job { get; set; }
    public ICollection<Shift> Shifts { get; set; }
}
```

然后，我们将添加一个 Supervisor.cs 文件，其中将包含一个从 Employee 记录继承的记录：

```
namespace MvcDataApp.Models;
```

```
public record Supervisor : Employee
{
    public int TeamSize { get; set; }
}
```

不同映射类型的工作方式如下。如果我们使用 TPH，数据库中将只有一个表，因为我们只有一个继承层次结构（Person 到 Employee 到 Supervisor）。如果我们使用 TPT，将有三个表，一个用于 Person，一个用于 Employee，一个用于 Supervisor。每个表将只包含与原始实体类属性对应的字段，Id 列除外，该列将出现在所有表中。表将使用此列相互链接。如果我们使用新添加的 TPC 映射，将有两个表：Supervisors 和 Employees。Person 实体将没有关联的表，因为它是一个抽象记录。但是，每个表将包含整个继承层次结构中存在的所有字段。

为了演示 TPC 的工作原理，我们将删除现有数据库并修改 FactoryManagerContext 定义：

```
using Microsoft.EntityFrameworkCore;
using MvcDataApp.Models;

namespace MvcDataApp.Data;

public class FactoryManagerContext : DbContext
{

    public FactoryManagerContext(DbContextOptions<FactoryManagerContext>
    options) : base(options)
    {
    }

    public DbSet<Employee> Employees { get; set; }
    public DbSet<Supervisor> Supervisors { get; set; }
    public DbSet<Factory> Factories { get; set; }
    public DbSet<Job> Jobs { get; set; }
    public DbSet<Shift> Shifts { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Person>().UseTpcMappingStrategy();
        modelBuilder.Entity<Employee>();
        modelBuilder.Entity<Supervisor>();
        modelBuilder.Entity<Factory>();
        modelBuilder.Entity<Job>();
        modelBuilder.Entity<Shift>();
    }
}
```

要应用 TPC，我们需要在 OnModelCreating 方法的重写中注册所有实体对象，包括抽象类。我们还需要在注册层次结构基础类型（在本例中为 Person）的行上调用 UseTpcMappingStrategy。TPT 默认启用，也可以通过调用 UseTptMappingStrategy 方法显式启用。TPH 通过调用 UseTphMappingStrategy 方法启用。

现在，在删除原始数据库后，我们可以在创建新数据库时应用 TPC。为此，我们将用以下内容替换 DbInitializer 类中插入 Employee 记录的脚本：

```
var employees = new Employee[]
{
    new Employee
    {
        Id = 1,
        FirstName="Alexander",
        LastName="Marshall",
        DateOfBirth=DateTime.Parse("1982-09-12"),
        StartDate=DateTime.Parse("2017-09-01"),
        JobId = 2,
    },
    new Employee
    {
        Id=3,
        FirstName="Michael",
        LastName="Davidson",
        DateOfBirth=DateTime.Parse("1989-05-11"),
        StartDate=DateTime.Parse("2010-09-01"),
        JobId = 2,
    },
};
foreach (var e in employees)
{
    context.Employees.Add(e);
}
context.SaveChanges();
```

然后，我们将添加以下脚本来插入 Supervisor 记录：

```
var supervisors = new Supervisor[]
{
    new Supervisor
    {
        Id=1,
        FirstName="John",
        LastName="Smith",
        DateOfBirth=DateTime.Parse("1992-10-01"),
        StartDate=DateTime.Parse("2020-09-01"),
        JobId = 1,
    },
};
foreach (var s in supervisors)
{
    context.Employees.Add(s);
}
context.SaveChanges();
```

现在，我们的 Employees 表应该如图 5.9 所示：

| Id | FirstName | LastName | DateOfBirth | StartDate | JobId |
|---|---|---|---|---|---|
| 2 | Alexander | Marshall | 12/09/198... | 01/09/201... | 2 |
| 3 | Michael | Davidson | 11/05/1989... | 01/09/201... | 2 |

图 5.9：Employees 表中的数据

我们的 Supervisors 表应该如图 5.10 所示：

| Id | FirstName | LastName | DateOfBirth | StartDate | JobId | TeamSize |
|---|---|---|---|---|---|---|
| 1 | John | Smith | 01/10/199... | 01/09/202... | 1 | 0 |

图 5.10：Supervisors 表中的数据

现在，我们将继续介绍 EF7 的最后一个值得注意的新功能：拦截器。

## 拦截器

EF7 使用拦截器在发起查询时应用一些额外逻辑。此类拦截器需要实现 Microsoft.EntityFrameworkCore.Diagnostics 命名空间中的 IMaterializationInterceptor 接口。我们将添加一个示例。

让我们在原始项目的 Data 文件夹中创建 EmployeeCachingInterceptor.cs 文件，并用以下内容填充它：

```
using Microsoft.EntityFrameworkCore.Diagnostics;
using MvcDataApp.Models;
using System.Collections.Concurrent;

namespace MvcDataApp.Data;

public class EmployeeCachingInterceptor : IMaterializationInterceptor
{
    private static readonly ConcurrentDictionary<string, Employee>
    EmployeeCache = new();

    public InterceptionResult<object> CreatingInstance(
        MaterializationInterceptionData materializationData,
        InterceptionResult<object> result)
    {
        if (materializationData.EntityType.ClrType == typeof(Employee))
        {
            var employeeName = materializationData
            .GetPropertyValue<string>(nameof(Employee.FullName));
            if (EmployeeCache.TryGetValue(employeeName, out var
            employee))
            {
                Console.WriteLine($"Got employee '{
                employee.FullName}' from the cache.");
                return InterceptionResult<object>
                .SuppressWithResult(employee);
            }
        }

        return result;
    }
}
```

此拦截器使用并发字典来缓存 Employee 数据。如果特定的 Employee 记录存在于字典中，我们将检索它。否则，我们将从数据库中检索它。

现在，我们需要注册拦截器。为此，我们将向 FactoryManagerContext 类添加以下 `OnConfiguring` 方法的重写：

```
protected override void OnConfiguring(DbContextOptionsBuilder
optionsBuilder)
=> optionsBuilder.AddInterceptors(new
EmployeeCachingInterceptor());
```

这就结束了对 EF7 及其所有新功能的概述。

## 结论

在本章中，我们概述了关系数据库。我们还了解了 SQL——关系数据库用于与数据交互的语言。我们还介绍了 EF7 可以使用的各种方式。您现在应该熟悉设置关系数据库并将 EF7 连接到它的所有方式，无论是代码优先还是数据库优先。

代码优先方法允许您从代码创建全新的数据库。这种方法允许开发人员专注于代码，并允许框架自动化数据存储的创建。

数据库优先更适合 ORM 需要连接到现有数据库的场景。EF7 具有可以读取数据库架构并生成相应代码抽象的工具。

我们还介绍了 EF7 的最新功能，例如受保护的键，它们隐藏了键生成逻辑的实现细节，并防止开发人员意外将错误的键传递给方法。

在即将到来的章节中，您将学习如何使用 ASP.NET Core，它是构建 .NET 上 Web 应用程序的主要框架。

## 要点

- 关系数据库由通过所谓的外键关系相互链接的表定义。
- 结构化查询语言 (SQL) 的目的是与关系数据库交互。
- EF7 是主要（也是当前）的 .NET ORM，并具有使其与所有主要关系数据库类型兼容的库。
- EF7 既能从代码生成数据库，也能从现有数据库生成代码。




- 代码优先方法是指先编写 ORM 代码，然后从中创建关系数据库。
- 数据库优先方法是指从现有数据库生成 ORM 代码。

## 多选题

- 1. 查询和命令有什么区别？
- a. 没有区别，二者可以互换
- b. 查询用于检索数据，而命令用于操作数据
- c. 查询用于操作数据，而命令用于检索数据
- d. 查询会被记录，而命令不会

- 2. EF7 中代码优先和模型优先方法有什么区别？
- a. 二者相同
- b. EF7 中没有代码优先
- c. EF7 中没有模型优先
- d. 代码优先生成新数据库，而模型优先依赖于现有数据库

- 3. 要从现有数据库生成 EF7 模型，需要应用什么方法？
- a. 代码优先
- b. 模型优先
- c. 架构优先
- d. 数据库优先

- 4. 什么是数据库规范化？
- a. 消除冗余条目的过程
- b. 使每个表包含尽可能少列的过程
- c. 以上全部
- d. 以上都不是

## 答案

- 1. b
- 2. c
- 3. d
- 4. c

## 关键术语

- RDBMS：关系数据库管理系统。
- SQL Server：来自 Microsoft 的关系数据库管理系统。
- Oracle Database：来自 Oracle 的商业关系数据库管理系统。
- MySQL：来自 Oracle 的半商业轻量级关系数据库管理系统。
- PostgreSQL：一个高级开源关系数据库管理系统。
- SQL：用于与 RDBMS 交互的结构化查询语言。
- ORM：对象关系映射器。一个将代码中的对象（例如，类）映射到数据库中的对象（例如，表）的框架。
- Entity Framework 7：主要的 .NET ORM，由 Microsoft 与 .NET 本身一起开发。
- 代码优先：一种设置 ORM 的方法，先编写代码，随后生成数据库。
- 数据库优先：一种通过从现有数据库生成代码来设置 ORM 的技术。

## 加入我们图书的 Discord 空间

加入图书的 Discord 工作区，获取最新动态、优惠、全球技术动态、新版本发布以及与作者的会议：

https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_163_0.png)

# 第 6 章
## .NET 上的 Web 应用程序类型

### 简介

.NET 拥有自己的 Web 应用程序开发框架，名为 ASP.NET Core。**活动服务器页面 (ASP)** 及其初始版本（现称为 ASP 经典版）由半静态文件组成，这些文件混合了 HTML 标记和服务器端代码。此后，一个高级版本被创建并命名为 ASP.NET。在此版本中，开发人员不再需要将客户端标记和服务器端代码合并在同一文件中。他们可以将前端和后端组件分离到不同的文件中，从而保持清晰的关注点分离，并使代码更易读、更易维护。新框架还自带了常用架构模式（如 MVC）的实现，因此开发人员不再需要手动应用它们。

ASP.NET 的一个主要缺点是它仅适用于 Windows，就像当时的其余 .NET Framework 一样。但这一切在 2016 年发生了改变，当时跨平台的 .NET Core 诞生了。一个新版本的 ASP.NET 被创建出来，可部署在任何主要操作系统上，而不仅仅是 Windows。这个新框架变体被命名为 ASP.NET Core。

ASP.NET Core 是一个不断发展的 Web 应用程序开发框架。在本章中，我们将介绍 ASP.NET Core 上可用的所有应用程序模板。在此过程中，我们将查看其版本 7 中引入的最新功能。

### 结构

在本章中，我们将讨论 ASP.NET Core 7 的最新功能，其中将包括以下主题：

- ASP.NET Core 基础
- ASP.NET Core 上的 Web API
- ASP.NET Core 上的 MVC
- ASP.NET Core 上的 Razor 页面

### 目标

本章结束时，您将学会如何使用 ASP.NET Core 的所有主要 Web 应用程序类型，并熟悉框架版本 7 中添加的最新功能。

### 先决条件

要跟随本章，您需要以下内容：

- 运行 Windows、MacOS 或 Linux 操作系统的计算机
- .NET 7 SDK
- 合适的 IDE 或代码编辑器：
- 熟悉 C# 基础知识

如果您尚未安装上述任何依赖项，可以使用第 1 章：熟悉 .NET 7 应用程序结构中提供的设置说明，该章还对 C# 基础知识进行了回顾。

## ASP.NET Core 基础

ASP.NET Core 项目模板默认在 .NET SDK 中可用。但是，如果您使用 Visual Studio 2022 并希望从 GUI 创建 ASP.NET Core 项目，可能需要通过 Visual Studio Installer 启用 Web 开发工作负载。为此，您需要打开 Visual Studio Installer，单击 Visual Studio 2022 实例旁边的 Modify 按钮，并选择 ASP.NET 和 Web 开发工作负载进行安装，如图 6.1 所示：

![](img/265a42bff2d6586a2228a1507e329219_166_0.png)

图 6.1：在 Visual Studio Installer 中启用 ASP.NET Core 工作负载

完成所有必需组件的安装后，我们可以创建一个基本的 ASP.NET Core 应用程序，并了解其结构。

## 基本 ASP.NET Core 应用程序结构

让我们使用 ASP.NET Core Empty 项目模板创建一个项目，并将其命名为 BasicAspNetCoreApp。如果您使用 .NET CLI，可以通过执行以下命令来完成：

```
dotnet new web -o BasicAspNetCoreApp
```

创建后，您的项目将具有图 6.2 所示的结构：

![](img/265a42bff2d6586a2228a1507e329219_166_1.png)

图 6.2：ASP.NET Core 项目的基本结构

名为 appsettings.json 的文件是保存应用程序设置的主文件。也可以有特定于环境的变体，例如 appsettings.Development.json。如果应用程序在运行的机器上将 ASPNETCORE_ENVIRONMENT 变量设置为与文件名后缀相同的值，则特定于环境的文件将覆盖主文件。

还有一个包含 launchSettings.json 文件的 Properties 文件夹。该文件主要用于开发环境，并设置应用程序的托管规则。例如，图 6.3 中的设置允许应用程序在 IIS Express 和名为 Kestrel 的内置 Web 服务上托管：

```
{
    "iisSettings": {
        "windowsAuthentication": false,
        "anonymousAuthentication": true,
        "iisExpress": {
            "applicationUrl": "http://localhost:12138",
            "sslPort": 44317
        }
    },
    "profiles": {
        "BasicConsoleApp": {
            "commandName": "Project",
            "dotnetRunMessages": "true",
            "launchBrowser": true,
            "launchUrl": "http://localhost:5051/http://localhost:5051",
            "environmentVariables": {
                "ASPNETCORE_ENVIRONMENT": "Development"
            }
        },
        "IIS Express": {
            "commandName": "IISExpress",
            "launchBrowser": true,
            "environmentVariables": {
                "ASPNETCORE_ENVIRONMENT": "Development"
            }
        }
    }
}
```

图 6.3：launchSettings.json 文件示例

如果在 IIS Express 上托管，未使用证书时应用程序可通过 http://localhost:12138 访问，使用 SSL 证书时则通过 https://localhost:44317 访问。对于 Kestrel 托管的应用程序，这些值分别为 http://localhost:5051 和 https://localhost:7051。

要在开发机器上运行带有 SSL 证书的应用程序，需要将开发证书设置为受信任。您可以通过 IDE 或通过 .NET CLI 在 Mac OS 或 Windows 上执行以下命令来完成：

```
dotnet dev-certs https --trust
```

如果您使用的是 Linux，命令将有所不同，并取决于您使用的特定发行版。

最后，我们有一个 Program.cs 文件，它是标准 .NET 应用程序入口点。其内容如下所示：

```
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
```





```
app.MapGet("/", () => "Welcome to ASP.NET Core!");
```

```
app.Run();
```

在此文件中，我们有一个 **builder** 变量，它允许我们为应用程序配置各种服务依赖项。配置完所需的所有内容后，我们在 **builder** 变量上调用 **Build** 方法，并从中创建 app 变量。该变量允许我们向请求处理中间件添加各种步骤。自 .NET6 起，我们也可以直接在 **Program.cs** 文件的 **app** 变量上配置应用程序的 HTTP 端点。例如，当调用应用程序的根地址时，我们正在调用 **MapGet** 来返回特定文本。

要查看其工作原理，我们可以更改此文本，启动应用程序，打开浏览器，并导航到 **launchSettings.json** 文件中定义的应用程序 URL。例如，如果将文本替换为 **欢迎使用 ASP.NET Core！**，则文件内容将如下所示：

```
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
```

```
app.MapGet("/", () => "Welcome to ASP.NET Core!");
```

```
app.Run();
```

要在 Kestrel 中启动应用程序，我们只需在 **application** 文件夹内执行 **dotnet run** 命令即可。然后，我们可以在浏览器中导航到其 URL，并验证它是否显示 **欢迎使用 ASP.NET Core！**。

现在，我们将转向更高级的 Web 应用程序模板，从 Web API 开始。

## Web API on ASP.NET Core

ASP.NET Core 上的 Web API 应用程序模板主要用于构建没有用户界面的应用程序。此类应用程序也称为 Web 服务，其目的是在应用请求时向其他授权应用程序提供数据。

ASP.NET Core 上的 Web API 主要依赖 **RE**presentative **S**tate **T**ransfer (**REST**) 作为其外部接口。它与 OpenAPI（也称为 Swagger）等工具集成，这些工具可帮助在浏览器中可视化应用程序的 REST 端点。

在 ASP.NET Core 7 版本中，有两种 Web API 应用程序：带控制器的 Web API 和最小化 API 应用程序。我们将分别查看这两者。

## Web API with controllers

带控制器的 Web API 依赖于所谓的控制器类来定义可通过 HTTP 访问的端点。为了演示其工作原理，我们将从 ASP.NET Core Web API 模板创建一个新应用程序。如果通过 IDE 创建应用程序，需要确保启用了 Use Controllers 选项。如果使用 .NET CLI，可以使用以下命令创建应用程序：

```
dotnet new webapi -o WebApiAppWithControllers
```

现在，我们有一个应用程序，其中 Program.cs 文件中添加了一些其他选项。例如，它有 builder.Services.AddControllers() 调用以添加控制器组件，builder.Services.AddSwaggerGen() 以启用 Swagger 支持，以及 app.MapControllers() 以将控制器类添加到请求处理管道并使其可用。

事实上，该模板展示了如何构建合适的请求处理中间件管道。app 变量上的大多数方法确保以调用这些方法的顺序将某些步骤添加到管道中。例如，在 UseAuthorization 之前调用 UseHttpsRedirection，并在之后调用 MapControllers，可确保如果原始请求使用了 HTTP 协议，则首先发生重定向到 HTTPS。然后，我们验证客户端是否有权继续。只有在此时，客户端才会根据 URL 中提供的路径被定向到特定资源。

现在让我们来看看位于 Controllers 文件夹内的 WeatherForecastController.cs 文件。我们知道该类是 API 控制器，因为它具有 ApiController 特性并继承自 ControllerBase。由于它将 [controller] 设置为默认路由，因此此控制器上任何端点的基路径都将与控制器类名称（去掉 Controller 后缀）匹配。它将如下所示：

```
{base URL}/WeatherForecast
```

为了演示 ASP.NET Core 的一些有用功能，我们将重构此代码。我们将创建一个服务，然后使用依赖注入将其注入到控制器中。这将使我们能够维护所谓的“瘦控制器”原则，该原则规定控制器应仅处理 HTTP 请求并向客户端返回响应。所有业务逻辑都需要在独立的服务中进行。

我们将首先将 WeatherForecastService.cs 文件添加到项目中，并向其中添加以下接口：

```
namespace WebApiAppWithControllers;

public interface IWeatherForecastService
{
    IEnumerable<WeatherForecast> GetFiveDayForecast();
}
```

然后，我们可以将实现此接口的类添加到同一文件中：

```
public class WeatherForecastService : IWeatherForecastService
{
    private static readonly string[] Summaries = new[]
    {
        "Freezing",
        "Bracing",
        "Chilly",
        "Cool",
        "Mild",
        "Warm",
        "Balmy",
        "Hot",
        "Sweltering",
        "Scorching"
    };

    public IEnumerable<WeatherForecast> GetFiveDayForecast()
    {
        return Enumerable.Range(1, 5).Select(index => new WeatherForecast
        {
            Date = DateOnly.FromDateTime(DateTime.Now.AddDays(index)),
            TemperatureC = Random.Shared.Next(-20, 55),
            Summary = Summaries[Random.Shared.Next(Summaries.Length)]
        })
        .ToArray();
    }
}
```

本质上，我们创建了一个单独的类，它执行控制器过去所做的相同工作。现在，我们可以在依赖注入容器中注册此类。为此，我们只需在 Program.cs 文件中 builder 变量调用 Build 方法之前的任何位置添加以下行：

```
builder.Services.AddTransient<IWeatherForecastService, WeatherForecastService>();
```

这告诉底层框架，如果任何未直接从代码引用的文件（例如控制器）的构造函数中传入了 IWeatherForecastService 类型的参数，它将自动解析为 WeatherForecastService 类的新实例。

由于我们使用了 AddTransient，因此每个请求都会有此类的新实例。但是，如果我们希望在整个应用程序中使用 WeatherForecastService 类的同一实例，可以改用 AddSingleton。

在 Program.cs 文件中，我们还可以配置日志记录以输出到控制台。为此，我们将在调用 Build 方法之前添加以下两行：

```
builder.Logging.ClearProviders();
builder.Logging.AddConsole();
```

现在，我们将对控制器进行更改，使其如下所示：

```
using Microsoft.AspNetCore.Mvc;

namespace WebApiAppWithControllers.Controllers;

[ApiController]
[Route("[controller]")]
public class WeatherForecastController : ControllerBase
{
    private readonly IWeatherForecastService _weatherForecastService;

    private readonly ILogger<WeatherForecastController> _logger;

    public WeatherForecastController(
        ILogger<WeatherForecastController> logger,
        IWeatherForecastService weatherForecastService)
    {
        _logger = logger;
        _weatherForecastService = weatherForecastService;
    }
}
```

然后我们将添加以下方法，它将替换我们之前拥有的方法：

```
[HttpGet(Name = "GetWeatherForecast")]
public IActionResult Get()
{
    _logger.LogInformation("Obtaining 5-day weather forecast.");
    try
    {
        var forecast = _weatherForecastService.GetFiveDayForecast();
        return Ok(forecast);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Error obtaining weather forecast.");
        throw;
    }
}
```

HttpGet 特性表示当客户端提交 GET HTTP 请求时会调用此方法。由于此方法未指定路径，因此在使用控制器的基路径时将触发该方法。

此方法依赖于注入到构造函数中的 IWeatherForecastService 实现。但您也可以将依赖注入应用到单个方法中。ASP.NET Core 7 版本会隐式执行此操作。要测试此功能，可以添加以下方法：

```
[HttpGet("injected-service")]
public IActionResult GetFromService(
    IWeatherForecastService weatherForecastService)
{
    _logger.LogInformation("Obtaining 5-day weather forecast.");
    try
    {
        var forecast = weatherForecastService.GetFiveDayForecast();
        return Ok(forecast);
    }
}
```



```csharp
catch (Exception ex)
{
    _logger.LogError(ex, "Error obtaining weather forecast.");
    throw;
}
}
```

此方法将 injected-service 指定为路径。因此，触发此端点的完整路径如下：
{base URL}/weatherforecast/injected-service

现在，我们将查看框架第 7 版中新添加的另一项功能——在控制器方法参数中使用 TryParse 功能的能力。此功能允许您优雅地处理客户端发送错误数据类型参数的情况。为了演示此功能的工作原理，我们将 TryParseDemoController.cs 控制器添加到 Controllers 文件夹中，并用以下内容填充它：

```csharp
using Microsoft.AspNetCore.Mvc;

namespace WebApiAppWithControllers.Controllers;

[ApiController]
[Route("[controller]")]
public class TryParseDemoController : ControllerBase
{
    [HttpGet(Name = "TryParseInt")]
    public IActionResult Get([FromQuery] IntParser parser)
    {
        if (parser?.Value == null)
            return NoContent();

        return Ok(parser.Value);
    }
}

public class IntParser
{
    public int? Value { get; set; }

    public static bool TryParse(int? input, out IntParser? result)
    {
        if (input is null)
        {
            result = default;
            return false;
        }

        result = new IntParser { Value = input };
        return true;
    }
}
```

要使此功能正常工作，我们需要一个带有静态布尔 TryParse 方法的自定义类，该方法返回一个输出参数。这就是 IntParser 类的作用。现在，如果我们通过以下 URL 调用此端点，它将返回 204 响应代码，因为未提供查询字符串参数，并且 parser 将 Value 属性设置为 null。

```
{base URL}/TryParseDemo
```

但是，如果我们按如下提供查询字符串参数，我们将获得带有返回的整数值的 200 响应代码：

```
{base URL}/TryParseDemo?Value=2
```

现在，我们可以启动应用程序，查看新添加的控制器端点在 Swagger 中的外观。我们已在 Program.cs 文件中设置好所有必需的 Swagger 中间件，因此只需导航到应用程序的基础 URL 即可。我们预计会看到类似于图 6-4 所示的页面：

![](img/265a42bff2d6586a2228a1507e329219_175_0.png)

图 6-4：Swagger 用户界面

## 最小化 API 端点

最小化 API 是一项功能，允许您在不使用控制器的情况下向 Web 应用程序添加 REST API 端点。此功能仅添加到 ASP.NET Core 版本 6，并且与在 Node.js 应用程序中配置 REST 端点的方式非常相似。

在创建初始基本 ASP.NET Core 应用程序时，我们简要地了解了最小化 API 的用法。它是在 Program.cs 文件的 app 变量上调用 MapGet 方法。但还有一个更高级的最小化 API 模板可供使用。您只需从 Web API 创建应用程序，然后如果在 IDE 中操作，取消选中 Use Controllers 选项；如果在 .NET CLI 中操作，添加 -minimal 参数。因此，我们的完整命令可能如下所示：

```
dotnet new webapi -o WebApiAppWithMinimalApis -minimal
```

它将创建的应用程序将把所有 HTTP 端点映射在 Program.cs 类中。在 ASP.NET Core 版本 7 中，专门针对最小化 API 功能添加了一整套新功能。我们现在将查看这些功能。

### 添加 Open API 元数据

在新添加项目的 Program.cs 文件中，您可以找到 app 变量对 MapGet 的调用，并在完整语句末尾的分号之前插入以下语句：

```
.WithDescription("The endpoint for retrieving weather forecasts.")
```

这将把描述添加到 Open API 文档中，该描述可以在 Swagger 页面上显示。或者，您可以通过将 EndpointSummary 特性插入到主调用中来添加相同的描述，如下所示：

```
app.MapGet("/weatherforecast", [EndpointSummary("The endpoint for retrieving weather forecasts.")]) => ...
```

或者，您可以找到 WithOpenApi 调用并按如下方式修改它：

```
.WithOpenApi(operation => {
    operation.Summary = "The endpoint for retrieving weather forecasts.";
    return operation;
}))
```

接下来，我们将查看最小化 API 端点接受参数方式的最新改进。

### 最小化 API 参数的改进

如果您使用多个相同数据类型的参数，现在可以将所有参数作为单个数组传递到端点方法中。但这仅适用于原始类型数组、字符串数组和 StringValues 对象。具体做法如下：

```
app.MapGet("/repeated-strings", (string[] names) => $"`value 1: {names[0]}, value 2: {names[1]}, value 3: {names[2]}");
```

同样，您不必将单个参数传递到端点方法中，只需创建一个对象，将每个参数表示为属性，然后传递此对象即可。具体做法如下。首先，我们添加此对象：

```csharp
internal struct ParamsRequest
{
    public int Id { get; set; }
    public int Page { get; set; }
}
```

然后，我们可以创建一个接受此对象作为一组参数的端点方法：

```
app.MapGet("/parameters-object",
([AsParameters] ParamsRequest request) =>
$"Id({request.Id}), Page: ({request.Page})");
```

它会自动将此对象识别为一组参数，因为它被 AsParameters 特性标记。

接下来，我们将查看如何使最小化 API 返回类型化结果。

### 最小化 API 与类型化结果

类型化结果允许您返回带有强类型数据有效载荷和各种相关元数据字段的对象。要启用此功能，您的端点方法需要返回 IResult 接口的实现。为了演示这一点，我们将添加带有以下内容的 TypedResultsDemo.cs 文件：

```csharp
namespace WebApiAppWithMinimalApis;

public class Data
{
    public int Id { get; set; } = 1;
    public string Name { get; set; } = "test";
}

public static class TypedResultsDemo
{
    public static void MapTypedDataApi(this IEndpointRouteBuilder routes)
    {
        routes.MapGet("/typed-data", ReturnTypedResult);
    }

    public static Task<IResult> ReturnTypedResult()
    {
        return Task.FromResult(Results.Ok(Task.FromResult(new Data())));
    }
}
```

现在，我们可以从 `Program.cs` 类调用 `MapTypedDataApi` 扩展方法来注册此端点。为此，我们需要确保新添加文件的命名空间被 `Program.cs` 文件引用，如下所示：using WebApiAppWithMinimalApis;

然后我们只需在 `app.Run()` 之前的任何位置添加以下行：

```
app.MapTypedDataApi();
```

现在，如果我们启动应用程序，打开其 Swagger 页面，并调用刚刚添加的端点，我们可以看到它返回了 `Data` 对象的 JSON 版本以及几个元数据字段，如图 6.5 所示：

![](img/265a42bff2d6586a2228a1507e329219_178_0.png)

图 6.5：IResult 实现的 JSON 序列化版本

我们还可以配置端点以返回多种类型的结果。为了演示这一点，我们可以将以下方法添加到 `TypedResultsDemo` 类中：

```csharp
public static Results<Ok<Data>, NotFound> ReturnSingleItem(int id)
{
    return id == 1
        ? TypedResults.Ok(new Data())
        : TypedResults.NotFound();
}
```

然后，将以下行添加到 MapTypedDataApi 方法中：

```
routes.MapGet("/typed-data/{id}", (int id) => ReturnSingleItem(id));
```

此端点返回的响应对象将类似于以下内容：

```json
{
"result": {
"id": 1,
"name": "test"
},
"id": 686,
"exception": null,
"status": 5,
"isCanceled": false,
"isCompleted": true,
"isCompletedSuccessfully": true,
"creationOptions": 0,
"asyncState": null,
"isFaulted": false
}
```

现在，我们将转到最小化 API 的另一项新功能：以安全方式上传文件的能力。

### 将文件上传到最小化 API

向服务器上传文件需要 POST HTTP 请求，而不是 GET，因此我们需要调用 MapPost 方法而不是 MapGet 来添加相应的端点。我们的端点可能如下所示：

```
app.MapPost("/upload", async (IFormFile file) =>
{
using var stream = File.OpenWrite("test.txt");
await file.CopyToAsync(stream);
}).RequireAuthorization();
```

在这里，我们获取表示用户上传的文件的数据，并将其保存到应用程序所在文件夹中的 test.txt 文件中。在实际场景中，我们可能会将数据传递到 Blob 存储。





我们在调用末尾还有一个 **RequireAuthorization** 调用。这是我们可以添加到端点映射中的内容，以确保只有授权用户才能访问它。我们还可以将一些额外选项传递给此方法，以指定更精细的访问要求（角色、策略、声明等）。但要使其工作，我们需要配置身份验证和授权中间件。

说到中间件，最近向其中添加了一些新功能，我们将在下一节中查看。

## 请求处理中间件的新功能

Program.cs 允许你通过 builder 变量配置请求处理中间件，并通过 app 变量为其构建管道。现在，我们将检查添加到 ASP.NET Core 中间件的最新功能。

我们将首先通过 builder 配置中间件。新添加的功能之一是在服务器日志中记录自定义标头信息的功能，称为 W3C 日志。这可以是任何带有任意键的任意数据。例如，要记录包含 custom-header 和 another-custom-header 自定义键的请求信息，可以添加以下代码：

```
builder.Services.AddW3CLogging(logging =>
{
    logging.AdditionalRequestHeaders.Add("custom-header");
    logging.AdditionalRequestHeaders.Add("another-custom-header");
});
```

你还可以配置可在代码中记录的自定义问题信息。为此，需要在 `builder.Build()` 之前添加以下代码：

```
builder.Services.AddProblemDetails();
```

这将注册 **IProblemDetailsService** 接口的实现。然后，你可以从应用程序中的任何位置解析它并调用其 **WriteAsync** 方法来记录问题的详细信息。以下是从 **IHttpContext** 解析此服务的方法：

```
var problemDetailsService =
context.RequestServices.GetService<IProblemDetailsService>();
```

然后，我们将添加以下行，它将注册适当的提供程序，以便我们可以解压缩任何压缩的请求数据：

```
builder.Services.AddRequestDecompression();
```

接下来，我们将查看实际的中间件管道。我们可以添加到其中的第一件事是自动解压缩压缩请求数据的功能。为此，可以在 `builder.Build()` 之后添加以下行：

```
app.UseRequestDecompression();
```

然后，我们可以获取或设置跟踪用户是否同意使用 Cookie 策略的 Cookie 的值。这可以通过 `CookiePolicyOptions` 类的 `ConsentCookieValue` 属性来完成。以下是我们在请求处理管道中设置此值的方法：

```
app.UseCookiePolicy(new CookiePolicyOptions
{
    ConsentCookieValue = "yes"
});
```

某些请求处理步骤会添加到端点映射中。例如，可以添加 `CacheOutput` 方法来缓存请求结果，以便调用不必多次往返数据存储或进行计算开销大的计算。例如，以下端点只会计算一次日期。然后，如果同一客户端再次调用，它将只返回已计算的值：

```
app.MapGet("/cached-date", () => DateTime.UtcNow.ToString()).
    CacheOutput();
```

接下来，还有一些自定义过滤，我们可以通过 `AddEndpointFilter` 方法应用。例如，以下代码演示了一个限制特定用户访问的端点：

```
string GetGreetingMessage(string name) => $"User {name} is allowed to access resource";

app.MapGet("/filter/invocation-context/{name}", GetGreetingMessage)
    .AddEndpointFilter(async (routeHandlerInvocationContext, next) =>
    {
        var name = (string)routeHandlerInvocationContext.Arguments[0];
        if (name == "Chris Davidson")
        {
            return Results.Problem("Access is not allowed for Chris Davidson!");
        }
        return await next(routeHandlerInvocationContext);
    });
```

AddEndpointFilter 方法还可以与 RouteHandlerContext 特性或 IRouteHandlerFilter 接口的实现一起工作。

这结束了对 Web API 及其最近添加的功能的概述。接下来，我们将查看具有用户界面的 Web 应用程序类型，并从 MVC 模板开始。

## ASP.NET Core 上的 MVC

模型-视图-控制器（MVC）是一种专门设计用于通过用户界面实现高效数据操作的架构模式。这一特性使得 MVC 模式特别适合构建企业级应用程序。

顾名思义，MVC 应用程序由三种类型的组件组成：

- (1) 模型，表示后端中的数据
- (2) 视图，表示用户界面中的特定屏幕
- (3) 控制器，促进视图和模型之间的连接

从概念上讲，MVC 控制器与我们之前查看的 Web API 控制器相似。但它们不仅仅是返回一些数据，而是将视图提供给浏览器。

我们已经在第 5 章：使用 Entity Framework Core 进行数据库访问中查看了 MVC 模型的示例，实体对象（例如 Employee）在 MVC 上下文中是一个模型。为了演示 ASP.NET Core MVC 应用程序的基础知识，我们将继续在该章中创建的 MvcDataApp 应用程序基础上进行构建。

为了简化演示，我们将删除已添加的任何拦截器。最简单的方法是从 FactoryManagerContext 类中删除 OnConfiguring 重写。

接下来，我们将对 _Layout.cshtml 文件进行一些修改，该文件位于 Views 文件夹内的 Shared 文件夹中。这是为应用程序内所有视图提供共享布局的文件。因此，它启用了常见标题、常见导航栏、常见页脚等功能。它作为 Razor 模板编写，是原始 HTML 标记、C# 以及各种关键字和运算符的组合，用于将标记和代码粘合在一起。该模板在服务器上执行并呈现 HTML 页面，然后将其传送到客户端。

我们要做的第一件事是找到 title HTML 元素，并将其替换为以下内容：

```
<title>@ViewData["Title"] - Factory Manager</title>
```

然后，我们将对导航栏进行一些更改。为此，我们将找到带有 navbar-nav class 属性的 ul 元素，并将其替换为以下内容：

```
<ul class="navbar-nav flex-grow-1">
    <li class="nav-item">
        <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Index">Home</a>
    </li>
    <li class="nav-item">
        <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Privacy">Privacy</a>
    </li>
    <li class="nav-item">
        <a class="nav-link text-dark" asp-area="" asp-controller="Employees" asp-action="Index">Employees</a>
    </li>
</ul>
```

现在，导航栏上有三个项目：Home、Privacy 和 Employees。asp-controller 和 asp-action 元素指示每个项目代表哪个控制器和哪个操作方法（即视图）。MVC 控制器与我们之前查看的 Web API 控制器具有相同的命名约定。因此，在这种情况下，前两个项目引用 HomeController 类。第一个项目引用名为 Index 的操作方法，而第二个项目引用 Privacy 操作方法。我们可以通过打开 Controllers 文件夹内的 HomeController.cs 类来查看这些操作方法的样子。视图位于 Views 文件夹内的 Home 文件夹中。第三个项目引用 EmployeesController 类的 Index 操作方法，我们尚未添加该类。因此，我们现在将添加它。

我们的 EmployeesController 类及其相应视图将使我们能够查看和管理我们之前创建的数据库中的 Employees 数据。如果你使用的是 Visual Studio 2022，添加相应控制器和视图的最简单方法是对其进行脚手架。为此，你需要在解决方案资源管理器中右键单击项目，单击“新建”并选择“脚手架项”。在出现的对话框中，你需要选择“使用 Entity Framework 的带视图的 MVC 控制器”，如图 6.6 所示：



![img](img/265a42bff2d6586a2228a1507e329219_184_0.png)

图 6.6: 从 EF 模型生成视图和控制器

然后，您需要选择适当的数据库上下文类（**FactoryManagerContext**，在我们的示例中），以及实体模型（**Employee**），为视图选择所有选项，并确保控制器的名称为 **EmployeesController**，如图 6.7 所示：

![img](img/265a42bff2d6586a2228a1507e329219_184_1.png)

图 6.7: 配置要生成架构的项目

生成架构过程可能需要一段时间，但完成后，您应该在项目的 **Controllers** 文件夹中看到 **EmployeesController.cs** 文件。您还应该在 **Views** 文件夹中看到 **Employees** 文件夹，其中包含一堆 **CSHTML** 文件，如图 6.8 所示：

![img](img/265a42bff2d6586a2228a1507e329219_185_0.png)

图 6.8: 新创建的控制器和视图

如果您未使用 Visual Studio 2022，我们可以手动添加控制器和视图。我们将首先向 **Controllers** 文件夹添加 **EmployeesController.cs** 文件，并用以下内容填充它：

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.EntityFrameworkCore;
using MvcDataApp.Data;
using MvcDataApp.Models;

namespace MvcDataApp.Controllers;

public class EmployeesController : Controller
{
    private readonly FactoryManagerContext _context;

    public EmployeesController(FactoryManagerContext context)
    {
        _context = context;
    }

    private bool EmployeeExists(int id)
    {
```

```csharp
    return (_context.Employees?.Any(e => e.Id == id)).GetValueOrDefault();
}
}
```

然后，我们将添加 **Index** 操作方法，它将为我们提供列出数据库中所有 **Employees** 实体的视图：

```csharp
public async Task<IActionResult> Index()
{
    var factoryManagerContext = _context.Employees.Include(e => e.Job);
    return View(await factoryManagerContext.ToListAsync());
}
```

然后，我们将添加 **Details** 操作方法，它将根据其 **Id** 显示特定 **Employee** 实体的详细信息：

```csharp
public async Task<IActionResult> Details(int? id)
{
    if (id == null || _context.Employees == null)
    {
        return NotFound();
    }

    var employee = await _context.Employees
        .Include(e => e.Job)
        .FirstOrDefaultAsync(m => m.Id == id);
    if (employee == null)
    {
        return NotFound();
    }

    return View(employee);
}
```

我们还将添加两个操作方法，使我们能够创建新的 **Employee** 实体。其中一个将通过 **GET** 请求访问，并为我们提供创建表单。另一个将通过 **POST** 请求访问，允许我们提交表单：

```csharp
public IActionResult Create()
{
    ViewData["JobId"] = new SelectList(_context.Jobs, "JobId", "JobId");
    return View();
}
```

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Create(
    [Bind("StartDate,JobId,Id,FirstName,LastName,DateOfBirth")]
    Employee employee)
{
    if (ModelState.IsValid)
    {
        _context.Add(employee);
        await _context.SaveChangesAsync();
        return RedirectToAction(nameof(Index));
    }
    ViewData["JobId"] =
        new SelectList(_context.Jobs, "JobId", "JobId", employee.JobId);
    return View(employee);
}
```

然后，我们将添加 GET 和 POST 操作方法，使我们能够编辑现有的 Employee 实体。请注意，操作端点默认可通过 GET HTTP 动词访问。如果我们需要应用不同的动词，需要向方法添加特性，例如 HttpPost 或 HttpDelete。

```csharp
public async Task<IActionResult> Edit(int? id)
{
    if (id == null || _context.Employees == null)
    {
        return NotFound();
    }

    var employee = await _context.Employees.FindAsync(id);
    if (employee == null)
    {
```

```csharp
        return NotFound();
    }
    ViewData["JobId"] =
        new SelectList(_context.Jobs, "JobId", "JobId", employee.JobId);
    return View(employee);
}

[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Edit(int id,
    [Bind("StartDate,JobId,Id,FirstName,LastName,DateOfBirth")] Employee employee)
{
    if (id != employee.Id)
    {
        return NotFound();
    }

    if (ModelState.IsValid)
    {
        try
        {
            _context.Update(employee);
            await _context.SaveChangesAsync();
        }
        catch (DbUpdateConcurrencyException)
        {
            if (!EmployeeExists(employee.Id))
            {
                return NotFound();
            }
            else
            {
                throw;
            }
        }
    }
}
```

```csharp
        return RedirectToAction(nameof(Index));
    }
    ViewData["JobId"] =
        new SelectList(_context.Jobs, "JobId", "JobId", employee.JobId);
    return View(employee);
}
```

最后，我们将添加 GET 和 POST 操作方法来删除 Employee 实体：

```csharp
public async Task<IActionResult> Delete(int? id)
{
    if (id == null || _context.Employees == null)
    {
        return NotFound();
    }

    var employee = await _context.Employees
        .Include(e => e.Job)
        .FirstOrDefaultAsync(m => m.Id == id);
    if (employee == null)
    {
        return NotFound();
    }

    return View(employee);
}
```

```csharp
[HttpPost, ActionName("Delete")]
[ValidateAntiForgeryToken]
public async Task<IActionResult> DeleteConfirmed(int id)
{
    if (_context.Employees == null)
    {
        return Problem("Entity set 'FactoryManagerContext.Employees' is null.");
    }
    var employee = await _context.Employees.FindAsync(id);
    if (employee != null)
    {
```

```csharp
        _context.Employees.Remove(employee);
    }

    await _context.SaveChangesAsync();
    return RedirectToAction(nameof(Index));
}
```

现在，我们需要为添加到控制器中的每个 GET 操作方法创建 Razor 视图。为此，我们将在 Views 文件夹中创建 Employees 文件夹。我们将插入的第一个文件是 Index.cshtml，其第一部分如下所示：

```razor
@model IEnumerable<MvcDataApp.Models.Employee>

@{
    ViewData["Title"] = "Index";
}

<h1>Index</h1>

<p>
    <a asp-action="Create">Create New</a>
</p>
<table class="table">
    <thead>
        <tr>
            <th>
                @Html.DisplayNameFor(model => model.StartDate)
            </th>
            <th>
                @Html.DisplayNameFor(model => model.Job)
            </th>
            <th>
                @Html.DisplayNameFor(model => model.FirstName)
            </th>
            <th>
                @Html.DisplayNameFor(model => model.LastName)
            </th>
```

```razor
            </th>
            <th>
                @Html.DisplayNameFor(model => model.DateOfBirth)
            </th>
        </tr>
    </thead>
    <tbody>
```

然后，为了构建表格的行，我们可以执行以下 foreach 循环：

```razor
@foreach (var item in Model) {
    <tr>
        <td>
            @Html.DisplayFor(modelItem => item.StartDate)
        </td>
        <td>
            @Html.DisplayFor(modelItem => item.Job.JobId)
        </td>
        <td>
            @Html.DisplayFor(modelItem => item.FirstName)
        </td>
        <td>
            @Html.DisplayFor(modelItem => item.LastName)
        </td>
        <td>
            @Html.DisplayFor(modelItem => item.DateOfBirth)
        </td>
        <td>
            <a asp-action="Edit" asp-route-id="@item.Id">Edit</a> |
            <a asp-action="Details" asp-route-id="@item.Id">Details</a> |
            <a asp-action="Delete" asp-route-id="@item.Id">Delete</a>
        </td>
    </tr>
}
</tbody>
</table>
```

然后，我们将插入 Create.cshtml 文件，其内容如下：

```razor
@model MvcDataApp.Models.Employee

@{
    ViewData["Title"] = "Create";
}

<h1>Create</h1>

<h4>Employee</h4>
<hr />
<div class="row">
    <div class="col-md-4">
        <form asp-action="Create">
            <div asp-validation-summary="ModelOnly" class="text-danger"></div>
            <div class="form-group">
                <label asp-for="StartDate" class="control-label"></label>
                <input asp-for="StartDate" class="form-control" />
                <span asp-validation-for="StartDate" class="text-danger"></span>
            </div>
            <div class="form-group">
                <label asp-for="JobId" class="control-label"></label>
                <select asp-for="JobId" class="form-control" asp-items="ViewBag.JobId"></select>
            </div>
            <div class="form-group">
                <label asp-for="FirstName" class="control-label"></label>
                <input asp-for="FirstName" class="form-control" />
                <span asp-validation-for="FirstName" class="text-danger"></span>
            </div>
            <div class="form-group">
                <label asp-for="LastName" class="control-label"></label>
```



```
<input asp-for="LastName" class="form-control" />
<span asp-validation-for="LastName" class="text-danger"></span>
</div>
<div class="form-group">
<label asp-for="DateOfBirth" class="control-label"></label>
<input asp-for="DateOfBirth" class="form-control" />
<span asp-validation-for="DateOfBirth" class="text-danger"></span>
</div>
<div class="form-group">
<input type="submit" value="Create" class="btn btn-primary" />
</div>
</div>
</div>
```

```
<div>
<a asp-action="Index">Back to List</a>
</div>
```

```
@section Scripts {
@await Html.RenderPartialAsync("_ValidationScriptsPartial");
}
```

请注意，这些文件的名称与控制器上的某个 GET 操作方法的名称相同；再加上 CSHTML 扩展名。因此，Details 操作方法的文件将如下所示：

```
@model MvcDataApp.Models.Employee
@{
ViewData["Title"] = "Details";
}
<h1>Details</h1>
```

```html
<div>
    <h4>Employee</h4>
    <hr />
    <dl class="row">
        <dt class = "col-sm-2">
            @Html.DisplayNameFor(model => model.StartDate)
        </dt>
        <dd class = "col-sm-10">
            @Html.DisplayFor(model => model.StartDate)
        </dd>
        <dt class = "col-sm-2">
            @Html.DisplayNameFor(model => model.Job)
        </dt>
        <dd class = "col-sm-10">
            @Html.DisplayFor(model => model.Job.JobId)
        </dd>
        <dt class = "col-sm-2">
            @Html.DisplayNameFor(model => model.FirstName)
        </dt>
        <dd class = "col-sm-10">
            @Html.DisplayFor(model => model.FirstName)
        </dd>
        <dt class = "col-sm-2">
            @Html.DisplayNameFor(model => model.LastName)
        </dt>
        <dd class = "col-sm-10">
            @Html.DisplayFor(model => model.LastName)
        </dd>
        <dt class = "col-sm-2">
            @Html.DisplayNameFor(model => model.DateOfBirth)
        </dt>
        <dd class = "col-sm-10">
            @Html.DisplayFor(model => model.DateOfBirth)
        </dd>
    </dl>
</div>
```

```
<div>
<a asp-action="Edit" asp-route-id="@Model.Id">Edit</a> |
<a asp-action="Index">Back to List</a>
</div>
```

Edit 视图将如下所示：

```
@model MvcDataApp.Models.Employee
```

```
@{
 ViewData["Title"] = "Edit";
 }
```

```
<h1>Edit</h1>
```

```
<h4>Employee</h4>
<hr />
```

然后，我们将有以下表单：

```
<div class="row">
<div class="col-md-4">
<form asp-action="Edit">
<div asp-validation-summary="ModelOnly" class="text-danger"></div>
<div class="form-group">
<label asp-for="StartDate" class="control-label"></label>
<input asp-for="StartDate" class="form-control" />
<span asp-validation-for="StartDate" class="text-danger"></span>
</div>
<div class="form-group">
<label asp-for="JobId" class="control-label"></label>
<select asp-for="JobId" class="form-control" asp-items="ViewBag.JobId"></select>
<span asp-validation-for="JobId" class="text-danger"></span>
</div>
<input type="hidden" asp-for="Id" />
```

```
<div class="form-group">
    <label asp-for="FirstName" class="control-label"></label>
    <input asp-for="FirstName" class="form-control" />
    <span asp-validation-for="FirstName" class="text-danger"></span>
</div>
<div class="form-group">
    <label asp-for="LastName" class="control-label"></label>
    <input asp-for="LastName" class="form-control" />
    <span asp-validation-for="LastName" class="text-danger"></span>
</div>
<div class="form-group">
    <label asp-for="DateOfBirth" class="control-label"></label>
    <input asp-for="DateOfBirth" class="form-control" />
    <span asp-validation-for="DateOfBirth" class="text-danger"></span>
</div>
<div class="form-group">
    <input type="submit" value="Save" class="btn btn-primary" />
</div>
</form>
</div>
</div>
```

然后，我们将用以下页脚结束：

```
<div>
    <a asp-action="Index">Back to List</a>
</div>
```

```
@section Scripts {
    @await Html.RenderPartialAsync("_ValidationScriptsPartial");
}
```

Delete 视图将如下所示：

```
@model MvcDataApp.Models.Employee
@{
    ViewData["Title"] = "Delete";
}
<h1>Delete</h1>
<h3>Are you sure you want to delete this?</h3>
<div>
    <h4>Employee</h4>
    <hr />
    <dl class="row">
        <dt class = "col-sm-2">
            @Html.DisplayNameFor(model => model.StartDate)
        </dt>
        <dd class = "col-sm-10">
            @Html.DisplayFor(model => model.StartDate)
        </dd>
        <dt class = "col-sm-2">
            @Html.DisplayNameFor(model => model.Job)
        </dt>
        <dd class = "col-sm-10">
            @Html.DisplayFor(model => model.Job.JobId)
        </dd>
        <dt class = "col-sm-2">
            @Html.DisplayNameFor(model => model.FirstName)
        </dt>
        <dd class = "col-sm-10">
            @Html.DisplayFor(model => model.FirstName)
        </dd>
        <dt class = "col-sm-2">
            @Html.DisplayNameFor(model => model.LastName)
        </dt>
        <dd class = "col-sm-10">
@Html.DisplayFor(model => model.LastName)
</dd>
<dt class = "col-sm-2">
@Html.DisplayNameFor(model => model.DateOfBirth)
</dt>
<dd class = "col-sm-10">
@Html.DisplayFor(model => model.DateOfBirth)
</dd>
</dl>
<form asp-action="Delete">
<input type="hidden" asp-for="Id" />
<input type="submit" value="Delete" class="btn btn-danger" /> |
<a asp-action="Index">Back to List</a>
</form>
</div>
```

一个基本的 MVC 应用程序现在已完成，并且完全能够操作 Employee 数据。要对其进行测试，我们可以启动应用程序并导航到 Employees 选项卡。我们应该看到图 6-9 所示的页面。如果我们单击任何链接，都应该被带到适当的视图，无论是 Edit、Details 还是 Delete。

![](img/265a42bff2d6586a2228a1507e329219_198_0.png)

图 6-9：Employees 控制器的 Index 视图

这结束了对 ASP.NET Core MVC 应用程序模板的概述。接下来，我们将看一下最后一个带有用户界面的 ASP.NET Core 应用程序模板——Razor Pages。

## ASP.NET Core 上的 Razor Pages

与 MVC 不同，Razor Pages 应用程序并非专门为处理数据而设计。虽然它们可以处理数据，但比 MVC 更灵活，因为每个页面都是一个半自治单元，具有自己的后端逻辑。因此，虽然 Razor Pages 允许更大的灵活性，但当应用程序需要专门为通过用户界面促进创建、读取、更新、删除 (CRUD) 操作而设计时，它们可能不如 MVC 易于使用。

要创建 Razor Pages 应用程序，可以在通过 GUI 创建新项目时选择 ASP.NET Core Razor Pages 模板，或通过 CLI 执行以下命令：

```
dotnet new web -o RazorPagesApp
```

我们的项目结构将与图 6.10 所示类似：

![](img/265a42bff2d6586a2228a1507e329219_199_0.png)

图 6.10：Razor Pages 项目的结构

在此项目类型中，我们没有 Models、Views 和 Controllers 文件夹，而是有一个名为 Pages 的文件夹。就像在 MVC 模板中一样，我们有一些常见的布局组件，位于 Pages 文件夹内的 Shared 文件夹中。就像 MVC 视图一样，表示页面的文件具有 CSHTML 扩展名并使用 Razor 语法。但相似之处到此为止。在 Razor Pages 中，一个页面可以有所谓的代码隐藏文件，其名称与表示页面的文件相同，但带有额外的 CS 扩展名。因此，对于 Index.cshtml 文件，代码隐藏文件称为 Index.cshtml.cs。

代码隐藏文件是一个纯 C# 文件，因此你可以在其中执行任何其他 C# 类中可执行的操作，例如通过构造函数向其传递依赖项并拥有任何类型的业务逻辑。在 Razor Pages 的上下文中，继承自 PageModel 的此类类可以从页面的 Razor 代码中完全引用。

当客户端请求 Razor Pages 应用程序中的页面时，代码隐藏文件中会按特定顺序触发某些事件。还有一些方法会按约定执行。这些方法的名称如下：

On<Pascal-case version of an HTTP verb>

因此，如果向页面提交 GET 请求，将触发 OnGet 方法。如果提交 POST 请求，将触发 OnPost 方法，以此类推。我们可以对这些方法应用一些额外逻辑。例如，如果我们用以下内容替换 Index.cshtml.cs 文件的内容，会话 ID 将作为调试消息记录在日志中。

```
using Microsoft.AspNetCore.Mvc.RazorPages;
namespace RazorPagesApp.Pages;
```

```
public class IndexModel : PageModel
{
    private readonly ILogger<IndexModel> _logger;

    public IndexModel(ILogger<IndexModel> logger)
    {
        _logger = logger;
    }

    public void OnGet()
    {
        _logger.LogDebug($"Homepage requested. Session id: {HttpContext.Session.Id}");
    }
}
```

请注意，ILogger 构造函数参数的实现是在依赖注入管道中配置的。此对象允许我们记录信息。如果需要，我们可以注册自己的实现。

这结束了对所有 ASP.NET Core 模板的概述。让我们总结一下本章所学的内容。





## 结论

在本章中，我们学习了 ASP.NET Core 的所有基础知识。我们涵盖了 ASP.NET Core 的所有可用项目模板：空项目；MVC、Web API 和 Razor Pages。我们涵盖了 ASP.NET Core 应用程序的基本结构，例如其启动脚本，其中包括依赖项注册和请求处理中间件。我们还涵盖了 ASP.NET Core 托管模型以及在开发环境中托管它的过程。

我们查看了 MVC 项目模板，允许开发人员将显示组件与后端业务逻辑和数据库访问分开构建。我们还查看了 Web API 模板，用于构建带有 REST API 端点的 Web 服务。最后，我们查看了 Razor Pages，它允许开发人员为每个页面拥有单独的后端逻辑。

我们还涵盖了添加到 ASP.NET Core 版本 7 的新功能，例如缓存机制的改进。

在即将到来的章节中，我们将介绍 Blazor，它允许开发人员构建可以在浏览器中运行的编译 .NET 应用程序。

## 要点

- ASP.NET Core 是 .NET 上可用的主要 Web 应用程序开发框架。
- 任何 ASP.NET Core 应用程序都将在其启动代码中具有依赖项注册和链式请求处理中间件。
- ASP.NET Core 默认带有四个主要项目模板：空项目；MVC、Web API 和 Razor Pages。
- 空项目模板仅为 Web 应用程序开发提供最基本的管道，允许开发人员仅添加他们严格需要的组件。
- MVC 模板使用模型-视图-控制器架构模式。
- Web API 模板主要用于构建 REST API。
- Razor Pages 模板包含 Web 页面模板，每个页面可能还带有所谓的代码隐藏文件。

## 选择题

- 1. Web API 控制器与 MVC 控制器有什么区别？
  - a. 没有区别，它们完全等价
  - b. MVC 控制器用于提供视图，而 Web API 控制器仅返回数据
  - c. Web API 中没有控制器
  - d. Web API 控制器可以返回数据，而 MVC 控制器不能

- 2. 在 Razor Pages 的上下文中，Razor 是什么？
  - a. 一种可以在应用程序后端代替 C# 使用的语言
  - b. Razor Pages 使用的依赖注入框架的名称
  - c. 一种专为编写前端模板而设计的语言
  - d. 这只是应用程序模板的一个任意名称

- 3. 在 ASP.NET Core 启动脚本中，生成器对象的 Services 属性用于什么？
  - a. 注册所需服务，即其他对象依赖的对象
  - b. 提供请求处理中间件
  - c. 将应用程序连接到任何外部 Web 服务
  - d. 启动后台任务

- 4. ASP.NET Core 的请求处理中间件用于什么？
  - a. 强制执行身份验证
  - b. 强制执行授权
  - c. 提供一组请求在到达预定目标之前必须经过的处理步骤链
  - d. 以上全部

## 答案

- 1. b
- 2. c
- 3. a
- 4. d

## 关键术语

- ASP.NET Core: .NET 上的主要 Web 应用程序开发框架。
- Model-View-Controller (MVC): 一种架构模式，其中 Views 负责显示逻辑，Models 负责业务逻辑和后端数据操作，Controllers 负责将这些组件结合在一起。
- Representational state transfer (REST): 一种 Web 服务接口类型，表示客户端应用程序与 Web 服务交换数据，通常使用 JSON。
- Web API: 一个 ASP.NET Core 应用程序模板，专为构建带有 REST API 的 Web 服务而设计。
- Minimal API: 一种 Web API 应用程序开发实践，不使用 Controller 类。
- Razor pages: 一个 ASP.NET Core 应用程序模板，允许开发人员构建带有单独后端逻辑的单独 Web 页面模板。
- Dependency injection: 应用程序启动时注册所需服务（例如类）的过程。
- Request processing middleware: 在请求到达其预定目标之前，按特定顺序应用于传入请求的可配置处理步骤链。

## 加入我们书籍的 Discord 空间

加入本书的 Discord 工作区，获取最新更新、优惠、全球技术动态、新版本以及与作者的会议：
https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_203_0.png)

# 第 7 章

## Blazor and WebAssembly on .NET

### Introduction

不久以前，在浏览器中运行编译的高性能应用程序的唯一方法是安装特殊插件。即便如此，插件也只与特定应用程序类型兼容。例如，您需要 Java 插件来运行 Java 应用程序，需要 Adobe Flash 插件来运行 Flash 应用程序，需要 Microsoft Silverlight 来运行 .NET Framework 应用程序。唯一的其他选择是运行 JavaScript 代码，它是解释执行而不是编译的，因此在性能方面无法达到编译代码的水平。

但这一切随着 WebAssembly 的引入而改变，WebAssembly 成为所有浏览器的标准功能。WebAssembly 是编译应用程序的二进制指令格式。本质上，就像标准汇编语言一样，源代码会预先编译为这种格式。由于应用程序由低级指令组成，其执行速度比 JavaScript 更快，JavaScript 以文本形式存储，并在读取时被解释为可执行指令。

.NET 有自己的 WebAssembly 实现，称为 Blazor。这允许开发人员使用 C# 编写浏览器内应用程序。因此，在能够为浏览器构建高性能应用程序的同时，.NET 开发人员还可以进行全栈开发，而无需学习 JavaScript 及其无数现代框架。

但 Blazor 不仅仅是一种促进将 .NET 代码转换为 WebAssembly 过程的技术。它还提供了一种在标准 ASP.NET Core 应用程序中托管 WebAssembly 应用程序的简便方法。还有一种称为 Blazor Server 的 Blazor 变体。如果您选择使用它，您的代码将与 Blazor WebAssembly 代码相同。但编译器会对其做不同的处理。您的编译代码将在服务器上运行，但浏览器和服务器将实时相互通信，因此页面上的元素将立即响应服务器上发生的事件。并且服务器上的代码可以由浏览器中的事件立即触发。

在本章中，我们将介绍所有这些概念。我们还将重点介绍 .NET 7 中添加的新 Blazor 功能。

### Structure

在本章中，我们将讨论 ASP.NET Core 7 上 Blazor 的最新功能，并涵盖以下主题：

- 介绍 Blazor
- Blazor WebAssembly 概述
- 在 ASP.NET Core 中托管 Blazor WebAssembly
- 设置 Blazor Server

### Objectives

在本章结束时，您将学会如何在所有形式中使用 .NET Blazor。您将熟悉构建独立的 Blazor WebAssembly 应用程序。您还将学习如何在标准 ASP.NET Core 应用程序中托管 Blazor WebAssembly 应用程序。您将知道何时以及如何使用 Blazor Server，并熟悉 Blazor 的最新功能。

### Prerequisites

要学习本章，您需要以下内容：

- 运行 Windows、MacOS 或 Linux 操作系统的计算机
- .NET 7 SDK
- 合适的 IDE 或代码编辑器
- 熟悉 C# 基础知识



如果尚未安装前面列出的任何依赖项，请参阅第 1 章：熟悉 .NET 7 应用程序结构中提供的设置说明，该章节还对 C# 基础知识进行了回顾。

## Blazor 简介

Blazor 有两种形式——Blazor WebAssembly 和 Blazor Server。每种都有其独特的项目模板，并且编译方式不同。Blazor Server 无非是带有一些附加库的服务器托管 ASP.NET Core Web 应用程序，而 Blazor WebAssembly 编译成完全在浏览器中托管的可执行文件。

但是，尽管应用程序结构存在差异，Blazor 的两种形式在其模块中共享完全相同的语法，这些模块称为 Razor 组件。这些不应与 Razor 页面混淆。两者都用于生成随后在浏览器中呈现的 HTML。但是，虽然 Razor 页面具有 `.cshtml` 文件扩展名，Razor 组件的扩展名是 `.razor`。此外，尽管两种类型的模块都使用 Razor 语法，但有些关键字仅适用于 Razor 组件而不适用于 Razor 页面。对于其他一些关键字，情况也相反。例如，`@code` 关键字仅适用于 Razor 组件，而 `@model` 关键字仅适用于 Razor 页面。

Razor 组件引用其他 Razor 组件的方式类似于引用 HTML 元素。有开始标记和结束标记，你可以像使用 HTML 和 XML 那样在元素内部放置进一步的内容。你也可以以类似于 HTML 属性的方式使用元素的属性。但是命名约定不同。如果你通常使用小写字母编写 HTML 元素，Razor 组件使用 PascalCase，即每个单词以大写字母开头，而所有其他字母保持不变。例如，如果存在名为 `Counter` 的 Razor 组件，并且它有一个名为 `IncrementBy` 的属性，那么它将在其他 Razor 组件中按如下方式引用：
`<Counter IncrementBy="5" />`

让我们现在来看一些 Razor 组件的示例，以了解它们的结构。

### Razor 组件示例

当你从 Blazor WebAssembly 或 Blazor Server 模板创建新应用程序项目时，它将包含一些已作为示例存在的 Razor 组件。两个项目都将在 `Pages` 文件夹中包含 `Counter.razor` 文件，该文件将具有以下内容：

```
@page "/counter"

<PageTitle>Counter</PageTitle>

<h1>Counter</h1>

<p role="status">Current count: @currentCount</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

@code {
    private int currentCount = 0;

    private void IncrementCount()
    {
        currentCount++;
    }
}
```

让我们来拆解一下。

### @page

我们首先看到的是 @page 指令。此指令表示组件默认可访问的路径。因此，在这种情况下，如果你输入基础应用程序 URL 后跟 /counter 路径，浏览器将带你到达此组件。

接下来，我们有一个对 PageTitle Razor 组件的引用，其内部内容设置为 Counter。我们可以根据它看起来类似于 HTML/XML 元素但名称采用 PascalCase 来判断它是 Razor 组件。

接下来，我们有一个段落元素，其部分文本绑定到 currentCount 字段。如果我们查看下方的 @code 指令，会发现有一个名为 currentCount 的私有整数字段。请注意，Razor 组件中的标记可以完全访问其代码的私有成员。因此，每当代码中 currentCount 的值发生变化时，段落元素内部的内容也会随之更新。

### @onclick

接下来，我们有一个带有 @onclick 事件处理程序的按钮。与之前一样，我们可以根据它以 @ 符号开头来判断这是 Razor 事件处理程序。此事件处理程序引用 @code 指令内部的 IncrementCount 方法。单击此按钮时，将触发该方法。

### @code

最后，我们有 @code 指令，它表示可以从标记中触发的 C# 代码。如果我们有带有 public 访问修饰符和 [Parameter] 特性的成员，那么可以从其他 Razor 组件访问这些成员。但是，我们也可以从常规 C# 代码访问此代码。每个 Razor 组件都表示为从 Microsoft.AspNetCore.Components 命名空间中的 ComponentBase 继承的类。类名与文件名相同。在本文件中，由于文件名为 Counter.razor，该类将作为 Counter 可访问。在其他 Razor 组件中，你可以将其引用为 <Counter />。

Razor 组件不代表整个页面。就像 Razor 页面和 MVC 视图一样，它被包装在共享布局中。布局包含所有剩余页面元素，例如 HTML 标题和导航菜单。但是，布局的格式取决于你使用的是 Blazor WebAssembly 还是 Blazor Server 项目模板。我们将在本章后面介绍这两种变体。现在，让我们浏览一下 Razor 组件中使用的所有关键字。

### Razor 组件中的 Razor 关键字

我们已经介绍了 @page、@onclick 和 @code 指令。我们还了解了单个 @ 字符如何引用常规 C# 代码中的内容。那么，让我们来看看可以在 Razor 组件中使用的一些其他关键字。

### @using

在 Razor 组件的上下文中，此关键字用于将命名空间插入 @code 块，方式与 using 关键字用于将命名空间引用插入 C# 类相同。带有此指令的语句位于 @page 指令下方。以下是此类语句的示例：

```
@using HostedBlazorWasmDemo.Client.Models;
```

### @implements

如果你希望 Razor 组件实现接口，则使用此指令。例如，如果你想实现 IDisposable 接口，将按如下方式使用此指令：

```
@implements IDisposable
```

### @inherits

如果你希望 Razor 组件从特定 C# 类继承，可以使用此指令。应用方法如下：

```
@inherits SomeBaseClass
```

### @inject

此指令用于将应用程序启动时在 Program.cs 文件中注册的任何依赖项添加到 Razor 组件中。以下示例将 NavigationManager 实例注入组件：

```
@inject NavigationManager
```

### @layout

此指令指定可应用于 Razor 组件的布局组件。尽管通常配置了应用程序范围的布局，但此指令允许将特定的可重用元素集应用于特定 Razor 组件。此指令在 Razor 组件顶部的用法如下：

```
@layout CustomLayout
```

### @namespace

此指令允许我们重写 Razor 组件的默认命名空间（对应于项目文件夹结构）并为其设置特定命名空间。用法如下：

```
@namespace SomeNamespace
```

### @preservewhitespace

默认情况下，Blazor 会从 HTML 标记中修剪不必要的空白以提高性能。但是，如果需要保留空白，可以按如下方式实现：

```
@preservewhitespace true
```

### @attributes

此指令允许从 C# 字典动态将任意 HTML 属性插入 HTML 元素中。例如，我们可能有以下元素：

```
<input id="mainText" @attributes="Attributes" />
```

我们可以有一个类似于以下内容的字典字段：

```
private Dictionary<string, object> Attributes { get; set; } =
    new()
    {
        { "maxlength", "10" },
        { "placeholder", "Default value" },
        { "required", "required" },
        { "class", "green-textbox" }
    };
```

### @bind

此关键字允许你将 HTML 元素绑定到 C# 代码中的变量。如果应用它，更改输入值将更改变量的值，反之亦然。例如，如果你有一个名为 name 的字符串变量，可以按如下方式将其绑定到输入元素：

```
<input @bind="name" />
```

### @ref

当你想要向另一个 Razor 组件的特定引用发送命令时，使用此指令。要使用它，需要在代码中将目标 Razor 组件用作变量，然后在标记中将变量名与关键字一起使用。

例如，如果你有一个名为 ChildComponent 的 Razor 组件，可以按如下方式在 @code 指令内将其声明为私有字段：

```
private ReferenceChild? child;
```

然后，在标记中声明它，以确保引用的是此特定字段而不是此组件的新实例：

```
<ReferenceChild @ref="child" />
```

### @typeparam

此指令允许你在 Razor 组件中使用泛型。其用法示例如下：

```
@typeparam TEntity where TEntity : class
```





## Blazor WebAssembly 概述

这完成了适用于 Blazor WebAssembly 和 Blazor Server 的功能基本概述。现在，我们将查看设置 Blazor WebAssembly 项目的过程。

我们可以通过 IDE 中的相应模板或运行以下命令来创建新的 Blazor WebAssembly 项目，该命令将创建名为 BlazorWasmDemo 的项目：

```
dotnet new blazorwasm -o BlazorWasmDemo
```

WASM 是 WebAssembly 的常用缩写。因此，我们在前面的命令中使用了它。

项目创建完成后，让我们来看看它的结构。我们首先要看的是最顶层的布局，它由 `wwwroot` 文件夹中的 `index.html` 文件提供。这个纯 HTML 文件为 Blazor WebAssembly 应用程序提供结构；它被所有 Blazor 组件用作外壳。HTML 标头在此定义，同时还包括任何占位符元素、附加脚本和样式引用。

值得注意的脚本引用是对 `_framework/blazor.webassembly.js` 文件的引用。该文件提供了呈现客户端 Razor 组件以及在它们与纯 JavaScript 之间提供互操作功能所需的所有 JavaScript。因此，如果您需要添加任何旨在与 Blazor 一起工作的 JavaScript，则需要在此脚本文件引用之后添加此代码（或对 JS 文件的引用）。

接下来，我们在项目文件夹根目录下有 `_Imports.razor` 文件。此文件用于列出我们希望可导入到 Razor 组件的任何命名空间。

然后，有 `App.razor` 文件，它充当 Blazor 应用程序本身的根元素。此文件决定使用哪个布局文件，以及当浏览器中指定的路径与任何 Razor 组件不匹配时显示什么。此外，这是您不会为其他错误响应（例如用户未授权）添加自定义逻辑的文件。此文件在 `Program.cs` 文件中注册，并在以下行插入到适当的 HTML 元素中：

```
builder.RootComponents.Add<App>("#app");
```

默认情况下，这将是 id 属性设置为 app 的元素，位于 index.html 文件中。

默认情况下，`App.razor` 文件将 `MainLayout` 作为布局组件。此布局位于 `Shared` 文件夹中的 `MainLayout.razor` 文件中。除非使用 @layout 指令覆盖，否则这将是 Razor 组件将使用的默认布局。布局包含一些顶级 HTML 和 Razor 元素。我们导航到的 Razor 组件的内容将替换布局中的 @Body 指令。

然后，我们有单独的 Razor 组件。它们位于 Pages 文件夹中，并带有 Razor 扩展名。除此之外，进入 Blazor WebAssembly 应用编译部分的入口点是 Program.cs，就像大多数 .NET 应用程序类型一样。

这完成了基本 Blazor WebAssembly 项目结构的概述。到目前为止，我们已介绍标记和代码放在同一文件中的场景。但是，当您有复杂的标记和复杂的代码时，这种安排不一定能确保最佳可读性。因此，Blazor 允许您将标记和代码拆分为单独的文件。这称为代码隐藏方法。我们将在下一节中查看此方法。

## 使用代码隐藏方法

如果您想将 C# 代码从 Razor 文件移动到单独的文件中，则需要创建与 Razor 文件同名但带有额外 CS 扩展名的文件。为了演示这一点，我们将 FetchData.razor 文件的内容拆分为两个单独的文件。为此，我们将在原始 FetchData.razor 文件旁边创建 FetchData.razor.cs 文件，并用以下内容填充它：

```
using Microsoft.AspNetCore.Components;
using System.Net.Http.Json;

namespace BlazorWasmDemo.Pages;

public class FetchDataBase : ComponentBase
{
    [Inject] HttpClient Http { get; set; }

    protected WeatherForecast[]? forecasts;

    protected override async Task OnInitializedAsync()
    {
        forecasts =
        await Http.GetFromJsonAsync<WeatherForecast[]>
        ("sample-data/weather.json");
    }
}

public class WeatherForecast
{
    public DateOnly Date { get; set; }

    public int TemperatureC { get; set; }

    public string? Summary { get; set; }

    public int TemperatureF => 32 + (int)(TemperatureC / 0.5556);
}
```

我们从 ComponentBase 类继承，因为每个 Razor 组件都必须从 ComponentBase 继承。请注意，我们还将类命名为 FetchDataBase，这与我们的原始 FetchData 组件不同。这是因为 Blazor 仍然会将这两个文件视为两个独立的类。代码隐藏功能的实现是通过继承完成的。这也是我们将所有成员的访问修饰符从 private 更改为 protected 的原因。

请注意带有 [Inject] 特性的字段。此特性用于将服务注入 Razor 组件的代码隐藏文件中，而不是使用构造函数注入。此特性相当于在 Razor 组件中使用 @Inject。

在此类中，我们在组件初始化时从 sample-data 文件夹中可找到的 weather.json 文件加载一些数据。文件内容如下：

```
[
    {
        "date": "2022-01-06",
        "temperatureC": 1,
        "summary": "Freezing"
    },
    {
        "date": "2022-01-07",
        "temperatureC": 14,
        "summary": "Bracing"
    },
    {
        "date": "2022-01-08",
        "temperatureC": -13,
        "summary": "Freezing"
    },
    {
        "date": "2022-01-09",
        "temperatureC": -16,
        "summary": "Balmy"
    },
    {
        "date": "2022-01-10",
        "temperatureC": -2,
        "summary": "Chilly"
    }
]
```

现在，我们将用以下内容替换 FetchData.razor 文件的内容：

```
@page "/fetchdata"
@inherits FetchDataBase

<PageTitle>Weather forecast</PageTitle>

<h1>Weather forecast</h1>

<p>This component demonstrates fetching data from the server.</p>

@if (forecasts == null)
{
    <p><em>Loading...</em></p>
}
else
{
    <table class="table">
        <thead>
            <tr>
                <th>Date</th>
                <th>Temp. (C)</th>
                <th>Temp. (F)</th>
                <th>Summary</th>
            </tr>
        </thead>
        <tbody>
@foreach (var forecast in forecasts)
{
    <tr>
        <td>@forecast.Date.ToShortDateString()</td>
        <td>@forecast.TemperatureC</td>
        <td>@forecast.TemperatureF</td>
        <td>@forecast.Summary</td>
    </tr>
}
        </tbody>
    </table>
}
```

如我们所见，整个 @code 部分已被删除。该文件现在从 FetchDataBase 类继承。否则，它在功能上与之前相同。

Blazor 的另一个有趣功能是它能够与网页上的 JavaScript 进行互操作，我们将在下一节中查看此功能。

## JavaScript 互操作

Blazor 中的 JavaScript 互操作功能允许 C# 代码调用 JavaScript 方法，也允许 JavaScript 代码调用 C# 方法。让我们演示一下它的工作原理。首先，我们将以下脚本元素添加到 wwwroot 文件夹中的 index.html 文件中，位置在对 Blazor JavaScript 库的引用下方的任何位置：

```
<script>
window.displayAlert = () => {
    alert('Counter successfully increased');
}
</script>
```

请注意，**displayAlert** 方法已添加到 window 的作用域中。这是 Blazor 使用的作用域。否则，该方法对 Blazor 代码不可达。

然后，我们将打开 **Pages** 文件夹中的 **Counter.razor** 文件，并用以下内容替换其内容：

```
@page "/counter"
@inject IJSRuntime JS

<PageTitle>Counter</PageTitle>

<h1>Counter</h1>

<p role="status">Current count: @currentCount</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

@code {
    private int currentCount = 0;

    private async Task IncrementCount()
    {
        currentCount++;

        await JS.InvokeVoidAsync("displayAlert");
    }
}
```

为了使 JavaScript 互操作正常工作，我们注入了一个 **IJSRuntime** 对象，该对象会与所有其他 Blazor 依赖项一起自动注册。此服务允许我们调用任何合适的 JavaScript 方法。在我们的示例中，我们通过 **InvokeVoidAsync** 调用 **displayAlert** 方法，因为它不返回任何值。但是，如果我们想从 JavaScript 方法中提取值，则会改用 **InvokeAsync**。另外，如果 JavaScript 方法接受任何参数，我们会在方法名之后传递它们。例如，如果我们有一个名为 **getFullName** 的方法，它接受两个字符串参数并返回一个字符串，我们将以以下方式调用它：


var fullName = await JS.InvokeAsync<string>("getFullName", "John", "Smith");

要从 JavaScript 调用 C# 方法，该方法必须是带有 **[JSInvokable]** 特性的公共静态任务。然后，要从 JavaScript 调用此方法，您需要使用 Blazor JavaScript 库中可用的 DotNet 对象。调用需要构造如下：

```
DotNet.invokeMethodAsync( '{Namespace Name}', '{ .NET Method Name }',
{parameters});
```

接下来，我们将了解如何将参数从 Razor 组件传递到其子组件。

## 将参数传递到 Razor 组件

要将参数从一个 Razor 组件传递到其子组件，表示子组件的类型需要是公共的，并标记有 **[Parameter]** 特性。例如，我们可以更改 Counter 组件中的递增逻辑。与其让它每次加一，不如在点击按钮时使其增加一个自定义数字。为此，我们通过向组件添加标记有 **[Parameter]** 特性的 IncrementBy 属性来修改了组件的内容：

```
<PageTitle>Counter</PageTitle>

<h1>Counter</h1>

<p role="status">Current count: @currentCount</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>
</button>

@code {
    private int currentCount = 0;

    [Parameter]
    public int IncrementBy { get; set; } = 1;

    private async Task IncrementCount()
    {
        currentCount += IncrementBy;

        await JS.InvokeVoidAsync("displayAlert");
    }
}
```

现在，我们只需像在 HTML 中设置属性值一样设置此属性的值即可。为演示此功能，我们将 Index.razor 文件的内容更改为以下内容：

```
@page "/"
```

```
<Counter IncrementBy="5" />
```

现在，如果我们启动应用程序，Counter 组件将显示在主页上。如果我们点击按钮，数字将增加一。

迄今为止，我们只查看了使用 Blazor WebAssembly 默认编译机制的示例：编译为 .NET 中间语言 (IL)，在运行代码时使用即时 (JIT) 编译转换为机器指令。因此，当应用程序运行时，其逻辑的每一部分在读取时都会被解释为低级机器指令。

但 Blazor WebAssembly 还可以使用另一种编译机制：预先 (Ahead-of-Time, AoT) 编译，我们将在下一部分介绍。

## 预先编译

预先编译确保应用程序被预编译为一组特定于硬件的指令。因此，没有中间语言，也没有每条指令的解释。硬件已经直接了解如何运行可执行文件中的所有内容。

由于没有中间解释步骤，此类应用程序的执行速度更快。但是，也有一个缺点。为特定硬件准备可执行文件的过程会使文件变大。因此，文件的初始下载时间会更长。

要准备开发环境，您需要安装 wasm-tools 工作负载，可以在终端中执行以下命令来完成：

```
dotnet workload install wasm-tools
```

接下来，我们需要将以下部分添加到 .csproj 文件中：

```
<PropertyGroup>
<RunAOTCompilation>true</RunAOTCompilation>
</PropertyGroup>
```

由于 AOT 编译创建的是不再依赖任何外部 .NET 依赖项的自包含可执行文件，因此无法在调试模式下运行。因此，要将项目编译为可执行文件，您需要以发布模式发布它。可以通过从项目文件夹执行以下命令来完成：

```
dotnet publish -c Release
```

接下来，我们将简要介绍可使用的另一种 Blazor WebAssembly 项目模板。

## 空 Blazor WebAssembly 模板

如果使用默认的 Blazor WebAssembly 项目模板，它将提供您需要的所有依赖项和示例。但随后您将不得不删除所有默认的 Razor 组件，因为它们纯粹用于演示目的，不提供任何有用功能。

但是，如果您已经熟悉 Blazor，可以直接创建一个不包含任何这些演示组件的空 Blazor 项目。该模板称为 blazorwasm-empty，可以通过执行以下命令将其应用于新项目：

```
dotnet new blazorwasm-empty -o EmptyBlazorWasm
```

创建后，该项目的文件将比原始 Blazor WebAssembly 项目少。差异如图 7.1 所示：

![](img/265a42bff2d6586a2228a1507e329219_219_0.png)

图 7.1: 默认 Blazor WebAssembly 项目与空项目之间的差异

迄今为止，我们已将 Blazor WebAssembly 作为独立的自包含应用程序进行了介绍。但我们也可以将其托管在 ASP.NET Core 应用程序中，并使其自动加载为其视图之一。

## 在 ASP.NET Core 中托管 Blazor WebAssembly

可以创建一个将在 ASP.NET Core 应用程序中托管的 Blazor WebAssembly 项目。您只需在从该模板创建项目时选择此类选项即可。或者，可以向 CLI 命令指定 --hosted 标志。例如，要创建名为 HostedBlazorWasmDemo 的托管 Blazor WebAssembly 应用程序，可以执行以下命令：

```
dotnet new blazorwasm -o HostedBlazorWasmDemo --hosted
```

此命令将创建名为 HostedBlazorWasmDemo 的解决方案。这些文件夹中将包含三个项目文件夹：Client、Server 和 Shared：

- Client 是我们的 Blazor WebAssembly 应用程序。
- Server 是托管 WebAssembly 的 ASP.NET Core 应用程序。
- Shared 是包含两个应用程序都使用的组件的类库。

当 Blazor WebAssembly 由 ASP.NET Core 托管时，您需要启动 ASP.NET Core 项目才能查看整个设置的运行情况。您不再需要独立运行 Blazor 应用程序。因此，在我们的特定情况下，需要运行 Server 文件夹中的项目来同时启动服务器和 WebAssembly。

我们还可以将托管的 Blazor WebAssembly 应用程序添加到现有的 ASP.NET Core 应用程序中。我们可以查看项目结构，了解如何操作。

## 将托管的 Blazor WebAssembly 添加到现有 ASP.NET Core 应用程序

要托管 Blazor WebAssembly 应用程序，需要在 ASP.NET Core 应用程序中安装以下 NuGet 包：

```
Microsoft.AspNetCore.Components.WebAssembly.Server
```

然后，需要从 ASP.NET Core 应用程序引用 Blazor WebAssembly 项目，以确保在服务器应用程序准备好之前 WebAssembly 可用。例如，我们的 HostedBlazorWasmDemo.Server.csproj 文件引用了 HostedBlazorWasmDemo.Client 项目。

然后，需要通过在 ASP.NET Core 项目的 Program.cs 文件中添加以下行来启用 WebAssembly 托管：

```
app.UseBlazorFrameworkFiles();
```

然后，如果服务器应用程序中未配置任何默认索引页，Blazor WebAssembly 将接管并成为您的索引页。否则，如果 Blazor 应用程序不打算放在主页上，您需要为要托管 Blazor 应用程序的 Razor 页面或 MVC 视图添加一个 .cshtml 文件，并向其中添加以下内容：

```
@using { name of the Blazor application namespace that hosts the component that you need };
<component type="typeparamof{ name of the Razor Component you want to host }">
render-mode="WebAssemblyPrerendered" />
<script src="_framework/blazor.webassembly.js"></script>
```

这结束了在 ASP.NET Core 项目中托管 Blazor 应用程序的基本概述。由于此类设置同时使用客户端和服务器组件，现在是谈论 Blazor 表单及其验证的合适时机。

## Blazor 中的表单验证

在 Blazor 中，您可以使用表单将可编辑数据发布到服务器，就像在标准 HTML 页面中所做的那样。数据还可以使用验证特性进行验证，这些特性是可执行任何验证逻辑的自定义类。这些类继承自 System.ComponentModel.DataAnnotations 命名空间的 ValidationAttribute 类。自 .NET 7 起，您还可以通过依赖注入将服务传递到这些类中。

让我们在 Client 项目文件夹中创建一个 MaxIncrementValidator.cs 文件，并用以下内容填充它：

```
using System.ComponentModel.DataAnnotations;

namespace HostedBlazorWasmDemo.Client;

public class MaxIncrementValidator : ValidationAttribute
{
    protected override ValidationResult? IsValid(object? value,
    ValidationContext validationContext)
    {
        var paramValuesConfig = validationContext.
        GetRequiredService<ParamValuesConfig>();

        if ((int)value > paramValuesConfig.MaxIncrementValue)
        return new ValidationResult($"Values greater than
```


{paramValuesConfig.MaxIncrementValue
    } are not allowed!", new[]{ validationContext.
MemberName });
    return ValidationResult.Success;
}
}
```

```
public class ParamValuesConfig
{
    public int MaxIncrementValue { get; set; } = 5;
}
```

在这个类中，我们检查整数值是否不大于特定数量。我们将其比较的数量是从 ParamValuesConfig 服务的实例中提取的，默认值为 5。我们通过 ValidationContext 参数解析此服务。要注册此服务，我们只需在 Program.cs 文件中添加以下行：

```
builder.Services.AddScoped<ParamValuesConfig>();
```

接下来，我们需要向表单添加一个模型，以便可以将此特性应用到该模型上。在我们的示例中，我们将在项目内创建一个 Models 文件夹，并向其中添加 CounterModel.cs 文件，内容如下：

```
namespace HostedBlazorWasmDemo.Client.Models;
public class CounterModel
{
    [MaxIncrementValidator]
    public int IncrementBy { get; set; } = 1;
}
```

如您所见，我们有一个名为 IncrementBy 的整数字段。这是我们要应用该特性的字段。

接下来，我们将用以下内容替换 Counter.razor 文件的内容：

```
@page "/counter"
@using HostedBlazorWasmDemo.Client.Models;
<PageTitle>Counter</PageTitle>

<h1>Counter</h1>

<p role="status">Current count: @currentCount</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

<EditForm Model="@counterModel" >
    <DataAnnotationsValidator />
    <ValidationSummary />
    <label for="incrementBy">Increment by:</label>
    <InputNumber id="incrementBy" @bind-Value="counterModel.IncrementBy" />
</EditForm>
```

在这里，我们有一个 EditForm Razor 组件，它代表一个 Blazor 表单。在其中，我们有 DataAnnotationsValidator 和 ValidationSummary 组件，它们提供验证表单和显示验证错误的功能。还有一个 InputNumber Razor 组件，我们将其绑定到 CounterModel 实例的 IncrementBy 字段。

现在，我们需要对 @code 块进行一些更改。它应该如下所示：

```
@code {
    private CounterModel counterModel = new();

    private int currentCount = 0;

    private async Task IncrementCount()
    {
        currentCount += counterModel.IncrementBy;
    }
}
```

现在，如果我们构建并启动 Server 项目并导航到 Counter 页面，就可以测试我们的验证逻辑。如果在 IncrementBy 字段中输入高于 5 的任何数字，我们应该会看到验证错误，如图 7.2 所示：

![](img/265a42bff2d6586a2228a1507e329219_224_0.png)

图 7.2：Blazor 表单上的验证错误

这结束了 Blazor 中表单验证的概述。现在，我们将查看其导航功能以及在一个 Razor 组件之间传递状态的能力。

## NavigationManager 和页面之间的状态传递

Blazor 自带 NavigationManager 类，允许在页面之间导航。从 .NET 7 版本开始，您还可以使用它在页面之间传递信息。

为了演示这一点，我们用以下内容替换了 Index.razor 组件的内容：

```
@page "/"
@inject NavigationManager NavigationManager

<button class="btn btn-primary" @onclick="NavigateToCounterComponent">
    Go to Counter
</button>

@code {
    private void NavigateToCounterComponent()
    {
        NavigationManager.NavigateTo("counter",
        new NavigationOptions
        {
            HistoryEntryState = "Navigated here from Index page"
        });
    }
}
```

因此，我们的索引页面现在有一个按钮，将重定向到 Counter 页面。Counter 页面预计会收到一条消息，内容为“Navigated here from Index page”。

现在，我们将对 Counter.razor 文件进行一些更改，以查看是否有效。首先，我们将通过在 @using 指令下方立即放置以下语句，将 NavigationManager 实例注入到其中：

```
@inject NavigationManager NavigationManager
```

然后，我们将在标记区域的任何位置添加以下元素：

```
<p>History entry state : @NavigationManager.HistoryEntryState</p>
```

现在，如果我们启动 Server 应用程序并单击主页上新添加的导航按钮，我们应该会看到带有从 Index 页面传递的消息的 Counter 元素，如图 7.3 所示：

## Counter

![](img/265a42bff2d6586a2228a1507e329219_225_0.png)

图 7.3：从另一个 Razor 组件传递的导航状态

这结束了托管 Blazor WebAssembly 的概述。现在，我们将了解 Blazor Server 的基础知识，并演示一些其他 Blazor 功能。

## 设置 Blazor Server

我们现在将创建一个名为 BlazorServerDemo 的 Blazor Server 项目。可以通过 IDE 中的 Blazor Server 项目模板创建，也可以通过执行以下 CLI 命令创建：

```
dotnet new blazorserver -o BlazorServerDemo
```

创建后，我们可以查看该项目在结构上与我们的 Blazor WebAssembly 有何不同。首先要注意的是，这个项目只不过是一个标准的 ASP.NET Core 应用程序，只是添加了一些额外的 Blazor 依赖项。它在服务器上运行。您可以向其中添加任何标准 ASP.NET Core 组件，例如 MVC 组件、Razor Pages、API 控制器等等。

Blazor Server 组件通过在 Program.cs 文件中添加以下行来配置：

```
builder.Services.AddServerSideBlazor();
```

并将以下步骤添加到中间件管道中：

```
app.MapBlazorHub();
app.MapFallbackToPage("*/_Host");
```

项目结构中还存在一些其他差异。如您可能已注意到，wwwroot 文件夹中没有 index.html 文件。相反，基础级 HTML 位于 _Host.cshtml 文件中，该文件位于 Pages 文件夹内。如您可能已注意到，此文件的名称是 Program.cs 文件中 app.MapFallbackToPage 调用中的默认参数。

其余结构与 Blazor WebAssembly 项目中的结构相似。App.razor 是 Blazor 应用程序的根元素。Shared 文件夹中的 MainLayout.razor 是默认布局，以此类推。

Razor 组件本身使用与 Blazor WebAssembly 项目中相同的语法。这就是为什么您可以从两种 Blazor 应用程序类型引用 Blazor 类库的原因。但是，这些组件不再编译为可在浏览器中执行的程序集。它们被编译为服务器端类，编译器会完成额外工作来生成将与这些类交互的 HTML 和 JavaScript。SignalR 用作浏览器与服务器之间的通信机制。我们将在第 8 章：SignalR 和双向通信中更详细地介绍它。

由于您已经熟悉 Blazor WebAssembly 和 Blazor Server 的项目结构，我们将查看 Blazor 生成自定义 HTML 元素的能力，这取决于您使用的是哪种类型的 Blazor 应用程序，略有不同。

## Blazor 中的自定义元素

HTML 规范允许您向文档添加自定义元素。您可以将 Blazor 组件转换为纯自定义 HTML 元素。为此，您需要安装以下 NuGet 包：

```
Microsoft.AspNetCore.Components.CustomElements
```

然后，如果您使用的是 Blazor WebAssembly，需要将以下脚本引用添加到 index.html 文件中；如果使用的是 Blazor Server，则添加到 _Host.cshtml 文件中：<script src="_content/Microsoft.AspNetCore.Components.CustomElements/BlazorCustomElements.js"></script>

请注意，与任何其他与 Blazor 互操作的脚本一样，此引用需要插入到对主 Blazor JavaScript 库的引用之后。

然后，您的操作将取决于您使用的是哪种类型的 Blazor 项目。如果我们想将 Counter Razor 组件转换为名为 custom-counter 的 HTML 元素，在 Blazor Server 应用程序的 Program.cs 文件中，我们可以这样做：

```
builder.Services.AddServerSideBlazor(options =>
{
    options.RootComponents.RegisterCustomElement<Counter>("custom-counter");
});
```

同样，在 Blazor WebAssembly 应用程序的 Program.cs 文件中，我们可以这样做：

```
builder.RootComponents.RegisterCustomElement<Counter>("custom-counter");
```

然后，要应用此自定义 HTML 元素，我们只需将其插入到任何页面的标记中，就像插入任何标准 HTML 元素一样：<custom-counter></custom-counter>

接下来，我们将介绍 Razor 组件生命周期以及表示您可以重写的生命周期事件的方法。

## Razor 组件生命周期

ComponentBase 类具有在特定生命周期事件期间触发的可重写方法。通过重写它们，您可以在各种加载阶段添加一些自定义逻辑。这些方法具有同步和异步变体。

其中第一个方法是 SetParameters。在其中，您可以访问 ParameterView 输入参数，它允许您拦截和修改正在 Razor 组件上设置的参数。

下一个方法是 OnInitialized。当组件内部的代码已初始化但组件尚未呈现时，它会被触发。

下一个方法是 OnParametersSet。它允许您在组件类的成员已填充为作为参数传递给它们的值后应用任何自定义逻辑。




最后，还有一个名为 OnAfterRender 的方法。此时，组件已完全准备就绪并已渲染，您可以在用户开始与其交互之前，向其应用任何进一步的自定义逻辑。

为了演示这一点，我们可以将以下 @code 块传递给 Blazor Server 应用程序的 Index.razor 文件。我们在 Blazor Server 上这样做，因为这将允许我们轻松读取应用程序运行所在机器上的控制台输出，并且我们将能够看到事件触发的顺序：

```
@code {
    public override async Task SetParametersAsync(ParameterView parameters)
    {
        Console.WriteLine($"Started setting parameters at {DateTime.Now}.");
        await base.SetParametersAsync(parameters);
    }

    protected override void OnInitialized()
    {
        Console.WriteLine($"Initialized at {DateTime.Now}.");
        base.OnInitialized();
    }

    protected override void OnParametersSet()
    {
        Console.WriteLine($"Parameters set at {DateTime.Now}.");
        base.OnParametersSet();
    }

    protected override void OnAfterRender(bool firstRender)
    {
        Console.WriteLine($"Completed rendering at {DateTime.Now}.");
        base.OnAfterRender(firstRender);
    }
}
```

这就结束了对 Blazor Server 基础知识的概述。现在我们来看看空的 Blazor Server 模板。

## 空的 Blazor Server 模板

与 Blazor WebAssembly 一样，您可以创建一个空的 Blazor Server 模板。要通过 CLI 从这样的模板创建项目，可以执行以下命令：

```
dotnet new blazorserver-empty -o EmptyBlazorServer
```

现在，我们可以看看标准 Blazor Server 模板与空模板之间的区别。关键区别在于，在空模板中，没有示例 Razor 组件。它只是构建 Blazor 应用程序所需的最基本组件的精简集合，如图 7.4 所示：

![](img/265a42bff2d6586a2228a1507e329219_229_0.png)

图 7.4：默认 Blazor Server 模板与空模板之间的区别

这就结束了对 Blazor、其主要变体及其功能的概述。

## 结论

在本章中，您学习了 Blazor 的基本功能。我们首先介绍了 WebAssembly 及其优势。我们还介绍了在 Blazor 中使用 AoT 编译的优点和缺点。

您现在已熟悉将 Blazor WebAssembly 应用程序托管在标准 ASP.NET Core 应用程序中以及为托管的 Blazor 应用程序设置标准项目模板的过程。您还必须熟悉将 Blazor 应用程序追加添加到 ASP.NET Core 的过程。

最后，我们考察了 Blazor Server 应用程序的优缺点，这些应用程序使 Blazor 代码能够在不使用 WebAssembly 的情况下工作。

在即将到来的章节中，我们将介绍 .NET 上的 gRPC 使用情况——一种基于 HTTP/2 和 HTTP/3 的高效通信机制。

## 要点

- WebAssembly 是一种二进制指令格式，允许在浏览器中运行已编译的应用程序。
- Blazor 是一种技术，允许您将 .NET 代码编译为 WebAssembly 或构建高度交互的 Web 页面。
- Blazor 可以预先编译为 WebAssembly，这使应用程序运行更快并减少下载文件大小。
- Blazor WebAssembly 可以托管在标准 ASP.NET Core 应用程序中。
- Blazor Server 会被编译为分离的浏览器和服务器组件，它们彼此紧密耦合。

## 选择题

- 1. 什么是 Razor 组件？
  - a. Razor 页面中的关键字
  - b. Razor 页面中的 HTML 辅助程序
  - c. Razor 应用程序内的单个模块
  - d. 以上全部

- 2. Blazor 中 AoT 的主要优点是什么？
  - a. 减小下载大小
  - b. 使应用程序运行更快
  - c. 使应用程序启动更快
  - d. 以上全部

- 3. 使用 Blazor Server 的缺点是什么？
  - a. 客户端离线时无法运行应用程序
  - b. 性能取决于网络速度
  - c. 无法进行无服务器部署
  - d. 以上全部

- 4. 使用 Blazor Server 的优点是什么？
  - a. 下载大小小
  - b. 客户端和服务器可以独立开发
  - c. 可以在没有浏览器的情况下工作
  - d. 以上全部

## 答案

- 1. c
- 2. b
- 3. d
- 4. a

## 关键术语

- WebAssembly：一组二进制指令，允许在浏览器中执行已编译的代码。
- Blazor：一种技术，允许将 .NET 代码编译为 WebAssembly 或创建交互式 Web 应用程序。
- Razor 组件：Blazor 应用程序中继承自 ComponentBase 类的单个模块。
- Blazor WebAssembly：编译为 WebAssembly 的 Blazor 项目。
- Blazor Server：使浏览器和服务器之间能够实时交互的 Blazor 项目。
- 预先编译 (Ahead-of-time Compilation, AoT)：将 Blazor 项目预编译为不依赖中间 .NET 代码的纯 WebAssembly。

## 加入我们书籍的 Discord 空间

加入本书的 Discord 工作区，获取最新动态、优惠、全球技术动态、新版本发布以及与作者的交流会议：

https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_231_0.png)

# 第 8 章

## SignalR 与双向通信

### 简介

实时交互是现代 Web 应用程序的必备功能。当您访问社交媒体网站时，您期望在收到消息或帖子回复时立即收到通知。您不需要不断刷新页面。同样的情况也适用于配送跟踪应用程序或任何其他应用程序，在这些应用程序中，客户端（无论是浏览器还是移动应用）预期在特定事件发生后立即从服务器接收更新。

传统上，构建客户端和服务器可以实时相互通信的完全交互式应用程序一直很困难，因为有多种可用选项。但其中没有一种容易实现。因为此功能的预期行为与互联网标准请求-响应模型的设计行为不同。

通常，客户端会向服务器发送请求，服务器会发送响应。但在交互式应用中，您需要能够以临时方式双向发送信息。当您查看配送跟踪应用程序并实时观看司机移动时，是服务器向客户端发送信息，而不是反过来。

存在多种技术，但它们不一定容易实现。其中一种技术是长轮询，它通过向服务器提交请求并保持连接打开直到响应到达来工作。它相对容易实现，但效率不高。还有 WebSocket 协议，它允许客户端和服务器在它们之间建立持久连接，从而实现双向通信。但实现不容易编写，因为该协议使用原始字节，因此代码不易理解。

但在 ASP.NET Core 中，有一个名为 SignalR 的库，它使构建实时应用程序的过程变得容易。它在底层仍然使用一些复杂的通信机制。但它抽象掉了复杂性，因此在代码中实现它比直接使用这些通信机制更容易。

SignalR 不需要任何 NuGet 包，因为它已包含在 ASP.NET Core 中，并且该库在 .NET 7 版本中已经获得了一些值得注意的更新。这就是本章将要讨论的内容。

### 结构

在本章中，我们将讨论 ASP.NET Core 7 上 SignalR 的最新功能。我们将涵盖以下主题：

- SignalR 概述
- 在服务器上创建 SignalR 中心
- SignalR 的 JavaScript 客户端
- SignalR 的 .NET 客户端

### 目标

在本章结束时，您将学习如何使用 SignalR 构建交互式实时 Web 应用程序。您将学习如何在浏览器内以及任何任意客户端应用程序中使用 SignalR。

### 先决条件

要跟随本章，您需要以下内容：

- 运行 Windows、MacOS 或 Linux 操作系统的机器
- .NET 7 SDK
- 合适的 IDE 或代码编辑器
- 熟悉 C# 基础知识





如果您尚未安装前面列出的任何依赖项，可以使用第 1 章：熟悉 .NET 7 应用程序结构中提供的设置说明，该章节还回顾了 C# 基础知识。

## SignalR 概述

由于 SignalR 是内置在 ASP.NET Core 中的库，您无需安装任何 NuGet 包即可启用它。您可以通过在程序入口点添加几行代码来启用它。但是，如果您使用任何类型的 ASP.NET Core 项目模板，该库的功能将可用。

虽然 SignalR 使用非常直观的语言让客户端和服务器相互通信，但它内部确实依赖一些标准通信机制。支持三种机制：WebSocket、服务器发送事件和长轮询。但无论选择哪一种，客户端和服务器代码都将保持不变。与直接实现这些机制中的任何一种相比，此代码会更简单。

这些机制可以在客户端或服务器上配置。但默认回退顺序如下：

- 如果可能，请使用 WebSocket。
- 如果无法使用 WebSocket，请使用服务器发送事件。
- 如果 WebSocket 和服务器发送事件都不可用，请使用长轮询。

在大多数情况下，SignalR 内部将仅使用 WebSocket，因为这是其默认机制。但存在由于网络配置而可能无法使用 WebSocket 的场景。服务器发送事件也是如此。然而，长轮询只不过是一个标准 HTTP 请求。因此，任何支持 HTTP 的东西都将支持长轮询。

让我们现在总结一下每种传输机制是什么。

### WebSocket

WebSocket 是一种与 HTTP 协同工作的协议。但与纯 HTTP 不同，它在客户端和服务器之间打开一个持久双工连接。一旦建立，消息可以双向流动。

该协议对于双向通信非常高效。客户端-服务器握手仅在建立连接时执行一次。之后，只有偶尔的心跳消息流经网络以检查连接状态，其大小仅为几个字节。

尽管 WebSocket 协议很高效，但它也存在一些潜在问题。例如，并发连接数有限。此外，并非每种客户端类型都支持它。这就是为什么 SignalR 不仅支持这一种协议的原因。

### 服务器发送事件

服务器发送事件允许客户端订阅服务器并从中接收事件。首先，客户端会向服务器发送一个普通 HTTP 请求，并将 Content-Type 设置为 text/event-stream。该请求不仅期望一个单一响应。它会保持响应通道打开，以便可以继续从服务器接收消息。

服务器发送事件不如 WebSocket 高效的主要原因是它只能单向工作。如果客户端需要向服务器发送消息，则需要重新提交 HTTP 请求。在这样做时，它需要经历完整的握手过程，因此会涉及更多开销。

但并非所有类型的客户端都能订阅服务器发送事件。这就是为什么 SignalR 还有一种可用的传输机制。

### 长轮询

长轮询是 SignalR 中可用的效率最低的传输机制。但是，它适用于任何支持 HTTP 的客户端类型，因为它只不过是一个等待服务器响应的标准 HTTP 请求。

之所以效率低下，正是因为客户端发送的每条消息都必须提交一个新的完整 HTTP 请求。除此之外，它还需要不断重新提交新请求来监听来自服务器的下一条消息。

这就完成了 SignalR 的基本概述。现在，我们将创建一个 ASP.NET Core 应用程序，并在其中设置服务器端 SignalR 中心。

## 在服务器上创建 SignalR 中心

在我们的示例中，将使用 Razor Pages ASP.NET Core 应用程序。但是，SignalR 可以与任何其他 ASP.NET Core 应用程序类型一起使用。

我们将创建一个名为 SignalRServer 的应用程序项目。要从 CLI 执行此操作，可以运行以下命令：

```
dotnet new webapp -o SignalRServer
```

创建项目后，我们可以创建 SignalR 中心。SignalR 中心是一个继承自 Microsoft.AspNetCore.SignalR 命名空间的 Hub 类的类。这是您定义客户端可以调用的终结点的地方。

要创建我们自己的 Hub 实现，我们将在项目中创建 Hubs 文件夹，并向其中添加 MessageHub.cs 文件，内容如下：

```
using Microsoft.AspNetCore.SignalR;
using System.Runtime.CompilerServices;

namespace SignalRServer.Hubs;

public class MessageHub : Hub
{
}
```

这提供了我们 SignalR 中心的基本结构。现在，我们将用各种终结点方法填充它以演示其功能。每个终结点方法必须是公共的。它还可以接受任意数量的参数或任何 JSON 可序列化类型，例如原始 C# 数据类型和数据类。

第一个终结点方法将命名为 BroadcastMessage。它将接受一个字符串参数。当客户端触发时，它将通过调用 Hub 基类的 Clients 属性的所有属性上的 SendAsync 方法，将此消息广播到所有其他连接的客户端：

```
public async Task BroadcastMessage(string message)
{
    await Clients.All.SendAsync("ReceiveMessage", message);
}
```

这将在连接的客户端上触发 ReceiveMessage 事件，即 SendAsync 调用的第一个参数。其他参数是传入客户端该事件的参数。

然后，我们可以添加一个终结点，将消息重新路由到触发终结点的原始客户端以外的连接客户端。这是通过使用 Clients 的 Others 属性来完成的：

```
public async Task SendToOthers(string message)
{
    await Clients.Others.SendAsync("ReceiveMessage", message);
}
```

如果您希望以请求-响应方式使用 SignalR 中心，并让它仅将消息发回给您自己，可以通过 Caller 属性实现，如以下代码所示：

```csharp
public async Task SendToSelf(string message)
{
    await Clients.Caller.SendAsync("ReceiveMessage", message);
}
```

您还可以向特定连接的客户端发送消息。但要做到这一点，您需要知道其唯一连接 ID，这是客户端连接时自动生成的 GUID。要获取当前客户端的连接 ID，可以访问 Hub 基类的 **Context.ConnectionId** 属性。以下是如何使用它向特定客户端发送消息：

```csharp
public async Task SendToSpecificClient(string message, string clientId)
{
    await Clients.Client(clientId).SendAsync("ReceiveMessage", message);
}
```

也可以向多个客户端发送消息。要做到这一点，可以使用 **Clients.Clients** 方法并将客户端 ID 集合作为参数传递。但更简单的方法是将客户端添加到组，然后仅向组发送消息。以下方法演示了如何实现：

```csharp
public async Task SendToGroup(string message, string groupName)
{
    await Clients.Group(groupName).SendAsync("ReceiveMessage", message);
}
```

如果触发终结点的客户端恰好在该组中，可以使用 **OthersInGroup** 方法将消息发送到组中的所有其他成员，排除调用客户端。以下方法演示了如何实现：

```csharp
public async Task SendToOthersInGroup(string message, string groupName)
{
    await Clients.OthersInGroup(groupName).SendAsync("ReceiveMessage", message);
}
```

到目前为止，我们只介绍了单条消息。但是，SignalR 还支持流式传输，无论是从客户端到服务器还是从服务器到客户端。例如，以下方法演示了如何从客户端流中读取。我们只需传递一组实现 **IAsyncEnumerable** 接口的 JSON 可序列化对象。代码将能够从流中读取，直到客户端关闭流：



```csharp
public async Task BroadcastStream(IAsyncEnumerable<string> stream)
{
    await foreach (var item in stream)
    {
        await Clients.Caller.SendAsync("$Server received {item}");
    }
}
```

使用服务器流式传输时，客户端仍需通过向适当端点发送参数化调用来启动流。然后，我们可以继续将对象添加到流中，如以下方法所示。这些对象将由触发该端点的客户端从流中读取。

```csharp
public async IAsyncEnumerable<string> TriggerStream(
    int jobsToProcess,
    [EnumeratorCancellation]
    CancellationToken cancellationToken)
{
    for (var i = 0; i < jobsToProcess; i++)
    {
        cancellationToken.ThrowIfCancellationRequested();
        yield return $"*Job {i} processed successfully.*";
        await Task.Delay(1000, cancellationToken);
    }
}
```

SignalR 集线器还有一些由事件触发的可重写方法。例如，当客户端连接时，会触发 OnConnectedAsync 方法。以下重写示例展示了如何在连接后立即将客户端添加到 ConnectedClients 组：

```csharp
public override async Task OnConnectedAsync()
{
    await Groups.AddToGroupAsync(Context.ConnectionId,
        "ConnectedClients");
    await base.OnConnectedAsync();
}
```

同样，你可以重写 OnDisconnectedAsync 方法，当客户端断开连接时会触发该方法。在以下示例中，当这种情况发生时，我们将客户端从 ConnectedClients 组中移除：

```csharp
public override async Task OnDisconnectedAsync(Exception? exception)
{
    await Groups.RemoveFromGroupAsync(Context.ConnectionId,
        "ConnectedClients");
    await base.OnDisconnectedAsync(exception);
}
```

我们对 SignalR 集线器的初始实现现已完成。现在需要做的是将其注册并分配到一个 URL 路径。为此，我们将首先在 app 变量生成之前，将以下代码行放入 Program.cs 文件中来注册所有 SignalR 依赖项：

```csharp
builder.Services.AddSignalR();
```

然后，你需要通过在 app 变量上调用 MapHub 方法，将集线器类注册到特定路径。在这样做之前，请确保在文件开头的 using 语句中添加集线器类的命名空间。在以下示例中，我们将 MessageHub 类映射到 /messagehub URL 路径：

```csharp
app.MapHub<MessageHub>("/messagehub");
```

我们的集线器现已就绪。但我们可以对其进行改进。如你可能已注意到，我们的大多数端点方法都会向连接客户端上的 ReceiveMessage 事件发送消息。我们使用字符串字面量来指定事件名称，但并非必须这样做。我们可以使集线器成为强类型，这样客户端事件将作为方法可用。

## 强类型集线器

要实现强类型 SignalR 集线器，我们需要添加一个表示客户端形状的接口。在我们的示例中，我们将 IMessageHubClient.cs 文件添加到 Hubs 文件夹，并用以下内容填充它：

```csharp
namespace SignalRServer.Hubs;
```

```csharp
public interface IMessageHubClient
{
    Task ReceiveMessage(string message);
}
```

接下来，如果我们想将 MessageHub 类转换为强类型 SignalR 集线器，则需要将其签名更改为以下内容：

```csharp
MessageHub : Hub<IMessageHubClient>
```

现在，所有调用 SendAsync 方法的代码行都会抛出错误。你只需将它们替换为对 ReceiveMessage 的调用，并从其参数中删除事件名称，这样你的调用将类似于以下内容：

```csharp
await Clients.All.ReceiveMessage(message);
```

接下来，我们将了解如何将依赖项注入到 SignalR 集线器中。

## SignalR 集线器中的依赖注入

就像 MVC 和 Web API 控制器一样，SignalR 集线器可以将服务注入其中。这些服务可以注入到构造函数或单个端点方法中。

例如，假设我们有一个名为 SomeService 的类。我们可以在 Program.cs 文件中注册一个作用域实例，如下行所示：

```csharp
builder.Services.AddScoped<SomeService>();
```

然后，我们可以在 MessageHub 类中定义以下私有字段：

```csharp
private readonly SomeService _someService;
```

此外，我们可以为该类添加以下构造函数，它将把该字段的值赋为从依赖注入接收到的实例：

```csharp
public MessageHub(SomeService someService)
{
    _someService = someService;
}
```

但是，如果你只需要在单个方法中使用该服务，那么将其注入构造函数并设置类级变量可能有些大材小用。因此，你也可以通过将服务作为方法的最后一个参数来将其注入到单个端点方法中：

```csharp
public async Task BroadcastMessage(string message, SomeService someService)
```

你也可以通过向其添加 [FromServices] 特性来使其更加明确：

```csharp
public async Task BroadcastMessage(string message,
[FromServices] SomeService someService)
```

如果你希望只能使用显式版本，可以在注册 SignalR 依赖项时将 DisableImplicitFromServicesParameters 设置为 false，如以下示例所示：

```csharp
services.AddSignalR(options =>
{
    options.DisableImplicitFromServicesParameters = true;
});
```

现在，我们将概述 SignalR 支持的消息序列化格式。

## JSON 与 MessagePack

默认情况下，SignalR 在客户端和服务器之间传输消息时使用 JSON 进行序列化。它还支持 MessagePack 协议。该协议类似于 JSON，但是二进制的。这意味着消息在序列化后不可读。但与此同时，它们的体积要小得多。

要在 SignalR 服务器上启用 MessagePack 协议，你只需下载一个额外的 NuGet 包并应用一些额外配置。你需要安装的 NuGet 包名称如下：

```
Microsoft.AspNetCore.SignalR.Protocols.MessagePack
```

要启用 MessagePack，你只需在 Program.cs 文件中注册 SignalR 依赖项时调用 AddMessagePackProtocol() 方法：

```csharp
services.AddSignalR().AddMessagePackProtocol();
```

这就结束了对 SignalR 服务器配置的概述。接下来，我们将了解 SignalR 客户端。我们将从浏览器内的 JavaScript 客户端开始。

## SignalR 的 JavaScript 客户端

要使 SignalR 的 JavaScript 客户端正常工作，我们需要为其安装一个库。安装它主要有以下两种方式：

- 1. 从内容分发网络 (CDN) 获取，或
- 2. 从源代码构建一个。

使用 CDN 是最简单的方式。网上已经有一个可用的 JavaScript 文件。你只需指向它即可。为此，请打开位于 Pages 文件夹的 Shared 文件夹中的 _Layout.cshtml 文件。你需要找到引用 site.js 文件的 script HTML 元素，并在其前面插入以下元素：

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/microsoft-signalr/6.0.1/signalr.min.js"></script>
```

尽管 CDN 链接非常易于设置，但你依赖的是托管在外部的脚本。这就是为什么你可以选择从源代码构建库，然后直接将其复制到项目文件夹中。以下是使用 Node.js 包管理器 (NPM) 构建库的步骤：

- 1. 在你的机器上安装 Node.js。
- 2. 在任意文件夹中执行 npm init -y 命令。
- 3. 执行以下命令以安装最新版本的 SignalR 库：

```
npm install @microsoft/signalr
```

- 4. 现在，你应该在启动 NPM 项目的文件夹中有一个 node_modules 文件夹。在这个文件夹内，你可以导航到以下路径：

```
@microsoft/signalr/dist/browser
```

这个文件夹将包含 signalr.js 和 signalr.min.js 文件。你可以将其中任何一个文件复制到 ASP.NET Core 项目 wwwroot 文件夹中的适当位置。这些文件是等效的。它们之间的唯一区别是 signalr.js 包含以人类可读形式的所有脚本，而 signalr.min.js 是压缩的，这意味着所有不必要的字符（例如空格）都已删除，所有变量名都已缩短。此脚本不再是人类可读的，但将占用显著更少的空间。

然后，你只需将对该文件的引用插入到 _Layout.cshtml 文件中，位置与你插带有 CDN 链接的 script 元素的位置相同（假设你已将 signalr.js 文件放置在 lib 文件夹内的 signalr 文件夹中）：

```html
<script src="~/lib/signalr/signalr.js"></script>
```

我们的库现已就绪。现在，我们需要通过添加适当的 HTML 标记和 JavaScript 来构建客户端。

## 为 SignalR 客户端添加 HTML 标记

要为我们的 SignalR 客户端添加标记，我们将打开 Pages 文件夹内的 Index.cshtml 文件，并用以下内容替换文件中的 HTML 标记：

```html
<div class="row" style="padding-top: 50px;">
<div class="col-md-4">
</div>
<div class="col-md-7">
<p>SignalR Messages:</p>
```



```
<pre id="signalr-message-panel"></pre>
</div>
</div>
```

此标记提供了一个区域，用于写入从 SignalR 中心接收到的消息。它还有一个空区域，我们将填充各种文本框和按钮，以允许我们发送 SignalR 消息。在我们的示例中，此区域由带有 col-md-4 类的 “div” 元素表示。我们将向此区域插入以下元素，以允许我们向所有连接的客户端广播消息：

```
<div class="control-group">
<div>
<label for="broadcast">Message</label>
<input type="text" id="broadcast" name="broadcast" />
</div>
<button id="btn-broadcast">Broadcast</button>
</div>
```

接下来，我们将插入以下元素，以允许我们向消息发起者以外的所有客户端发送消息：

```
<div class="control-group">
<div>
<label for="others">Message</label>
<input type="text" id="others" name="others" />
</div>
<button id="btn-others">Send to Others</button>
</div>
```

然后，我们将添加此 HTML，以允许我们向自己发送消息：

```
<div class="control-group">
<div>
<label for="self">Message</label>
<input type="text" id="self" name="self" />
</div>
<button id="btn-self">Send to Self</button>
</div>
```

然后，以下控件将允许我们在知道其唯一连接 ID 的情况下，向特定 SignalR 客户端发送消息：

```
<div class="control-group">
<div>
<label for="individual">Message</label>
<input type="text" id="individual" name="individual" />
</div>
<div>
<label for="connection-id">User connection id:</label>
<input type="text" id="connection-id" name="connection-id" />
</div>
<button id="btn-individual">Send to Specific User</button>
</div>
```

接下来，我们可以添加以下控件，以向特定组发送消息：

```
<div class="control-group">
<div>
<label for="group">Message</label>
<input type="text" id="group" name="group" />
</div>
<div>
<label for="group1">Group Name</label>
<input type="text" id="group1" name="group1" />
</div>
<button id="btn-group">Send to Group</button>
</div>
```

此标记将允许我们向组中的所有客户端发送消息，但如果我们碰巧是该组的成员，则会排除我们自己：

```
<div class="control-group">
<div>
<label for="others-in-group">Message</label>
<input type="text" id="others-in-group" name="others-in-group"
/>
</div>
<div>
<label for="group1">Group Name</label>
<input type="text" id="group2" name="group2" />
</div>
<button id="btn-others-in-group">Send to Others in Group</button>
</div>
```

然后，我们将添加以下控件，以允许我们向 SignalR 服务器发送一条消息流：

```
<div class="control-group">
  <div>
    <label for="broadcast">Messages</label>
    <input type="text" id="broadcast-stream" name="broadcast-stream"
  />
  </div>
  <button id="btn-broadcast-stream">Broadcast Stream</button>
</div>
```

最后，将插入以下控件以触发来自服务器的流：

```
<div class="control-group">
  <div>
    <label for="number-of-jobs">Number of Jobs</label>
    <input type="text" id="number-of-jobs" name="number-of-jobs" />
  </div>
  <button id="btn-trigger-stream">Trigger Server Stream</button>
</div>
```

我们的 HTML 已完成。现在，我们只需为其应用一些样式。为此，我们将把以下 CSS 插入到 wwwroot 的 css 文件夹中位于 site.css 文件中：

```
.body-content {
  padding-left: 15px;
  padding-right: 15px;
}

.control-group {
  padding-top: 50px;
}

label {
  width: 100px;
}
```

```
#signalr-message-panel {
    height: calc(100vh - 200px);
}
```

现在，我们将开始添加 JavaScript 以实现 JavaScript 客户端。

## 在 JavaScript 中应用 SignalR 功能

要应用 JavaScript 功能，我们需要打开位于 wwwroot 的 js 文件夹中的 site.js 文件。我们将先向其中添加以下脚本：

```
const connection = new signalR.HubConnectionBuilder()
    .withUrl("/messagehub")
    .configureLogging(signalR.LogLevel.Information)
    .build();
```

```
async function start() {
    try {
        await connection.start();
        console.log('connected');
    } catch (err) {
        console.log(err);
    }
    setTimeout(() => start(), 5000);
}
```

```
connection.onclose(async () => {
    await start();
});
```

我们在这里正在构建一个 SignalR 连接。我们正在连接到应用程序的 /messagehub 路径。这是我们之前将 SignalR 中心映射到服务器上的路径。我们不需要指定基 URL，因为我们是从托管中心的同一 Web 应用程序中运行客户端。如果我们是从独立的 JavaScript 应用程序运行它，则需要指定完整的 URL。

然后，我们有 start 函数，它启动连接，并在检测到断开连接时自动修复它。这也是我们在 `onclose` 事件中调用的函数，因此如果发生连接错误并触发此事件，我们将重新启动连接。

接下来，我们将向连接添加一个可从 SignalR 服务器触发的事件。如果您记得，从我们的服务器中心设置中，我们期望连接的客户端具有一个 `ReceiveMessage` 事件。此事件在我们的 JavaScript 客户端中的形式如下：

```
connection.on("ReceiveMessage", (message) => {
    $('#signalr-message-panel').prepend($('<div />').text(message));
});
```

当中心将 message 参数发送到此事件时，该参数将被插入到 id 为 `signalr-message-panel` 的 HTML 元素开头：

接下来，我们将为先前添加的 HTML 按钮添加一些 onclick 事件。每个事件都将调用 SignalR 中心上的一个终结点。广播消息的事件处理程序如下：

```
$("#btn-broadcast").click(function () {
    var message = $('#broadcast').val();
    connection.invoke("BroadcastMessage", message).catch(err => console.error(err.toString()));
});
```

因此，在 JavaScript 客户端上，触发 SignalR 中心终结点是通过 invoke 方法完成的。此方法的第一个参数是要调用的 SignalR 中心方法的名称。其余参数是此方法的输入参数。这与从服务器中心调用客户端事件非常相似，只是方向相反。

```
$("#btn-others").click(function () {
    var message = $('#others').val();
    connection.invoke("SendToOthers", message).catch(err => console.error(err.toString()));
});
```

```
$("#btn-self").click(function () {
    var message = $('#self').val();
    connection.invoke("SendToSelf", message).catch(err => console.error(err.toString()));
});
```

```
$('#btn-individual').click(function () {
    var message = $('#individual').val();
    var connectionId = $('#connection-id').val();
    connection.invoke('SendToSpecificClient', message, connectionId).
    catch(err => console.error(err.toString()));
});
```

```
$('#btn-group').click(function () {
    var message = $('#group').val();
    var group = $('#group1').val();
    connection.invoke("SendToGroup", message, group).catch(err =>
    console.error(err.toString()));
});
```

```
$('#btn-others-in-group').click(function () {
    var message = $('#others-in-group').val();
    var group = $('#group2').val();
    connection.invoke('SendToOthersInGroup', message, group).catch(err
    => console.error(err.toString())));
});
```

接下来，我们将添加一些功能来处理消息流。我们将先添加以下代码，以向服务器发送一条消息流：

```
$('#btn-broadcast-stream').click(function () {
    var message = $('#broadcast-stream').val();
    var messages = message.split(';');
    var subject = new signalR.Subject();

    connection.send("BroadcastStream", subject).catch(err => console.
    error(err.toString()));

    for (var i = 0; i < messages.length; i++) {
        subject.next(messages[i]);
    }

    subject.complete();
});
```





这段代码将按分号将字符串拆分为多个消息。然后，它将创建一个 SignalR 子集，用于表示我们的客户端流。然后，通过在连接对象上调用 send 方法，我们获取 SignalR 服务器中心中的特定端点，以监听来自客户端的流。此后，我们通过在主题上调用 next 方法将单个消息放入流中。最后，发送完消息后，我们在主题上调用 complete 方法来关闭流。

接下来，我们将插入以下代码以从服务器触发流：

```
$('#btn-trigger-stream').click(function () {
    var numberOfJobs = parseInt($('#number-of-jobs').val(), 10);

    connection.stream("TriggerStream", numberOfJobs)
        .subscribe({
        next: (message) => $('#signalr-message-panel').
        prepend($('<div />').text(message))
        });
});
```

在这段代码中，我们通过在连接对象上调用 stream 方法来触发 SignalR 中心上的服务器流式端点。然后，我们调用 subscribe 方法来订阅该流。

配置好 SignalR 连接并添加所有适当的事件处理程序后，我们可以启动连接。在我们的例子中，可以直接调用之前创建的 start 函数：
start();

至此，我们已完成对 JavaScript SignalR 客户端的概述。接下来，我们将构建一个基于 .NET 的客户端。

## SignalR 的 .NET 客户端

为了演示 .NET SignalR 客户端功能，我们将构建一个 .NET 控制台应用程序。但同样的原则可以应用于任何其他类型的应用程序，甚至包括 Blazor WebAssembly。

我们将创建一个控制台应用程序项目，可以通过在 CLI 中执行以下命令来完成：

```
dotnet new console -o SignalRClient
```

接下来，我们需要向项目添加一个 NuGet 包以启用 SignalR 客户端功能。我们需要安装的包名称如下：

```
Microsoft.AspNetCore.SignalR.Client
```

无论您想向哪种类型的 .NET 应用程序添加 SignalR 客户端功能，所使用的包都是相同的。

接下来，我们将以下代码添加到 Program.cs 文件中：

```
using Microsoft.AspNetCore.SignalR.Client;
using System.Threading.Channels;

var url = args[0];

var hubConnection = new HubConnectionBuilder()
    .WithUrl(url)
    .Build();

hubConnection.On<string>("ReceiveMessage",
    message => Console.WriteLine($"Message received from the server: {message}"));

await hubConnection.StartAsync();
```

在前面的代码中，我们正在根据作为应用程序参数提供的 URL 构建 SignalR 连接。它需要是托管 SignalR 中心的 Web 应用程序的完整 URL，包括映射到中心的路径。

接下来，我们将插入以下代码，以便与控制台应用交互并在 SignalR 服务器上触发各种操作：

```
var running = true;

while (running)
{
    var message = string.Empty;
    var groupName = string.Empty;

    Console.WriteLine("Please specify the action:");
    Console.WriteLine("0 - Broadcast a message to all");
    Console.WriteLine("1 - Send a message to others");
    Console.WriteLine("2 - Send a message to self");
    Console.WriteLine("3 - Send a message to a specific client");
    Console.WriteLine("4 - Send a message to a group");
    Console.WriteLine("5 - Send a message to others in the group");
    Console.WriteLine("6 - Broadcast messages from client");
    Console.WriteLine("7 - Trigger a stream from the server");
    Console.WriteLine("exit - Terminate the program");
    var action = Console.ReadLine();
    if (action != "7")
    {
        Console.WriteLine("Please specify the message:");
        message = Console.ReadLine();
    }
    if (action == "4")
    {
        Console.WriteLine("Please specify the group name:");
        groupName = Console.ReadLine();
    }
    switch (action)
    {
    }
}
```

现在，我们只需将 case 插入到 **switch** 块中。首先，我们将插入处理单条消息的 case：

```
case "0":
    await hubConnection.SendAsync("BroadcastMessage", message);
    break;
case "1":
    await hubConnection.SendAsync("SendToOthers", message);
    break;
case "2":
    await hubConnection.SendAsync("SendToCaller", message);
    break;
case "3":
    Console.WriteLine("Please specify the connection id:");
    var connectionId = Console.ReadLine();
    await hubConnection
    .SendAsync("SendToSpecificClient", message, connectionId);
    break;
case "4":
    await hubConnection.SendAsync("SendToGroup", message, groupName);
    break;
case "5":
    await hubConnection.SendAsync("SendToOthersInGroup", message,
        groupName);
    break;
```

原理相同，与我们在 JavaScript 客户端中使用的类似。我们正在 SignalR 连接对象上调用 SendAsync 方法。第一个参数是服务器端 SignalR 中心上的名称。其余参数是该方法接受的参数。

然后，我们将插入以下 case 以处理客户端流：

```
case "6":
    var channel = Channel.CreateBounded<string>(10);
    await hubConnection.SendAsync("BroadcastStream", channel.Reader);
    foreach (var item in message.Split(';'))
    {
        await channel.Writer.WriteAsync(item);
    }
    channel.Writer.Complete();
    break;
```

在这里，我们创建一个通道。然后，我们调用 SendAsync 方法，并将通道的读取器作为其中一个参数传递。然后，我们使用通道的写入器将消息写入通道。完成后，我们关闭通道写入器。

此后，我们将添加以下 case 以处理服务器流式功能：

```
case "7":
    Console.WriteLine("How many jobs to run?");
    var numberOfJobs = int.Parse(Console.ReadLine() ?? "0");
    var cancellationTokenSource = new CancellationTokenSource();
    var stream = hubConnection.StreamAsync<string>(
        "TriggerStream", numberOfJobs, cancellationTokenSource.Token);
    await foreach (var reply in stream)
    {
        Console.WriteLine(reply);
    }
    break;
```

在这里，我们通过在 hubConnection 对象上调用 StreamAsync 方法来创建一个流。然后，我们从该流中读取。

我们可以通过添加以下 case 来完成 switch 块：

```
case "exit":
    running = false;
    break;
default:
    Console.WriteLine("Unknown action. Please try again.");
    break;
```

现在，我们可以先启动托管 SignalR 中心的 ASP.NET Core 应用程序，然后执行以下命令来启动新添加的控制台应用程序，将基 URL 占位符替换为 Web 应用程序的实际基 URL：

```
dotnet run -- {base URL}/messagehub
```

至此，我们已完成对 .NET 7 上 SignalR 的概述。让我们总结一下所学内容。

## 结论

在本章中，我们了解了如何使用 ASP.NET Core 上的 SignalR 构建交互式 Web 应用程序。我们学习了如何在 ASP.NET Core 应用的服务器端启用它，以及需要安装哪些依赖项以在客户端启用它。

我们还了解到，SignalR 使用三种通信机制之一，这些机制可以配置。但无论选择哪种机制，使用 SignalR 的应用程序代码都将保持不变，因为该库抽象了其传输机制的具体实现。

我们还了解到，支持任何类型的 SignalR 客户端。有一些 JavaScript 库可以帮助您在 Web 页面或独立的 Node.js 应用程序中构建 SignalR 客户端。但也有 .NET NuGet 包可以将任何 .NET 应用程序转换为 SignalR 客户端，包括浏览器内的 Blazor WebAssembly 应用程序。

在即将到来的章节中，我们将了解 .NET 上的 gRPC 实现，这是一个用于网络上服务之间非常高效通信的框架。

### 要点回顾

- SignalR 的设计旨在实现客户端和服务器之间的持久连接，允许双方实时交换临时消息。
- SignalR 的服务器组件包含在 ASP.NET Core 中，但客户端组件需要安装。
- SignalR 内部使用三种通信机制之一：WebSocket、Server-sent Events 和 long-polling。
- SignalR 适用于任何类型的客户端，包括浏览器内和独立客户端。
- SignalR 使用 JSON 有效载荷，但也可以使用 MessagePack，后者是 JSON 的二进制版本，因此占用空间更小。

### 选择题

- 1. SignalR on ASP.NET Core 不支持以下哪种通信机制？
- a. Long-polling
- b. Server-sent events
- c. ForeverFrame
- d. WebSocket

- 2. SignalR 中通信机制的回退顺序是什么？
- a. WebSocket, long-polling, server-sent events
- b. WebSocket, server-sent events, long-polling
- c. ForeverFrame, WebSocket, long-polling
- d. Server-sent events, long-polling, WebSocket

- 3. 微软官方支持哪些 SignalR 客户端类型？
- a. JavaScript
- b. Blazor WebAssembly
- c. 通用 .NET 客户端
- d. 以上全部





#### 4. 要在 .NET 应用中启用 SignalR 客户端功能，需要安装哪个 NuGet 包？

- a. Microsoft.AspNetCore.SignalR.Client
- b. Microsoft.AspNet.SignalR.JS
- c. Microsoft.AspNet.SignalR
- d. 以上皆是

### 答案

- 1. c
- 2. b
- 3. d
- 4. a

### 关键术语

- SignalR: 构建于 ASP.NET Core 上的库，用于在客户端和服务器之间实现双向实时通信。
- WebSocket: 一种互联网通信协议，允许客户端与服务器建立持久连接，以便两台机器之间进行双向通信。
- Server-sent events: 一种服务器发送推送技术，允许向订阅的客户端发送消息。
- Long-polling: HTTP 请求，在服务器响应之前保持连接打开，可能持续很长时间。

### 加入本书的 Discord 空间

加入本书的 Discord 工作区，获取最新动态、优惠、全球技术动态、新版本发布以及与作者的会议：
https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_255_0.png)

# 第 9 章：ASP.NET Core 上的 gRPC

## 简介

你的服务可以通过网络进行通信的方式有很多种。有一种 REST 协议，允许你针对 Web API 端点提交 HTTP 请求，正如我们在第 6 章：.NET 上的 Web 应用程序类型中所介绍的那样。你也可以使用 SOAP 定义更强类型的消息架构。你可以使用 GraphQL 并添加一些高级查询功能。

虽然所有这些通信机制对其设计目的都很好，但它们有一个主要缺点。它们运行在 HTTP/1.1 之上。这意味着 HTTP/2 和 HTTP/3 的新功能对它们不可用。例如，这些机制中没有一种能达到依赖于较新版本 HTTP 协议的机制所具有的性能水平。

但有一种通信框架利用了最新的 HTTP/2 和 HTTP/3 功能，同时抽象了其实现复杂性，称为 gRPC。它被大多数语言和平台的软件开发人员广泛使用。自 2019 年以来，它一直是 ASP.NET Core 的一等公民，这意味着它作为 ASP.NET Core 的官方扩展可用。

gRPC 中的 RPC 代表远程过程调用。这足以解释该技术的作用。尽管不同的软件组件（客户端和服务器）在网络上交换消息，但你编写的代码看起来就像是在单个应用程序内部调用某个过程。随着我们在本章中介绍示例，你将看到它是如何工作的。

## 结构

在本章中，我们将介绍在 ASP.NET Core 7 上使用 gRPC。我们将涵盖以下主题：

- gRPC 概述
- 设置 gRPC 服务器
- 设置 gRPC 客户端
- gRPC 数据类型概述

## 目标

在本章结束时，你将学习如何在客户端和服务器上启用 gRPC 通信框架。你还将学习 Protobuf 的基础知识，Protobuf 是 gRPC 使用的消息序列化协议。

## 先决条件

要跟随本章，你需要以下内容：

- 运行 Windows、MacOS 或 Linux 操作系统的计算机
- .NET 7 SDK
- 合适的 IDE 或代码编辑器
- 熟悉 C# 基础知识

如果你尚未安装上述列出的任何依赖项，可以使用第 1 章：熟悉 .NET 7 应用程序结构中提供的设置说明，该章还回顾了 C# 基础知识。

## gRPC 概述

gRPC 最初由 Google 创建，并用作其内部传输机制之一。但是，在 2016 年，它作为开源通信框架发布。从那以后，它已被各种编程语言和软件平台采用，使其高度标准化。因此，几乎所有流行的编程语言都有其实现。

在幕后，gRPC 依赖于 HTTP/2 协议的最新功能。这使得它与其他通信机制相比非常高效。例如，HTTP/2 功能（也称为多路复用）允许 gRPC 在同一连接上执行多个并发通信。这使得 gRPC 在使用网络带宽方面以及无需打开许多单独连接方面都很高效。

新的 HTTP/2 功能不一定容易编写代码。但是 gRPC 向开发人员隐藏了所有这些实现复杂性。这就是为什么它通常被称为封装协议。核心 gRPC 功能执行一些复杂的连接管理逻辑。但是开发人员接触到的都是非常用户友好的 API。从开发人员的角度来看，通过网络进行 gRPC 调用与在同一应用程序内部调用方法毫无区别。这得益于 gRPC 消息序列化协议的结构，该协议称为 Protocol buffers 或简称 Protobuf。

## Protobuf 作为主要消息序列化协议

Protobuf 有两个目的：

- 1. 使在代码中生成抽象变得容易。
- 2. 使生成可以高效通过网络传输的消息变得容易。

前者是 gRPC 在代码中如此容易实现的原因。Protobuf 依赖于服务定义文件。这些带有 .proto 扩展名的文件定义了 gRPC 服务的结构、可调用的过程以及请求和响应消息。但所有这些都以一种结构化的方式组织，可以轻松转换为编程语言通常支持的结构，例如类、对象等。

后者通过将消息序列化为二进制形式并仅保留所需信息来实现。例如，Protobuf 数据类型具有默认值，如果特定字段的值与其默认值相同，则无需通过网络传输该字段。同样，尽管 Protobuf 使用字段名称来提高可读性，但这些名称不会通过网络传输。每个字段都有一个整数序列号，它占用的空间远小于任意名称。消息接收者正是依靠此来准确识别字段。

我们将查看 Protobuf 消息的结构。为此，我们将设置一个基本的 gRPC 服务应用程序，它将作为我们传入消息的服务器。

## 设置 gRPC 服务器

.NET SDK 已经带有一个 ASP.NET Core 项目模板，包含所有所需的 gRPC 服务依赖项以及一些基本代码示例。让我们现在使用此模板创建一个项目并将其命名为 GrpcServiceApp。如果你使用 IDE，可以使用 **ASP.NET Core gRPC 服务** 模板来创建项目。否则，你可以通过在终端中执行以下命令来创建项目：

```
dotnet new grpc -o GrpcServiceApp
```

项目创建完成后，我们可以查看其结构。

### ASP.NET Core gRPC 项目结构

创建的项目类似于基本的 ASP.NET Core 应用程序。但是，它有一些额外的组件。其中之一是 **Protos** 文件夹，包含带有 `.proto` 扩展名的文件。另一个是 **Services** 文件夹，包含实现 `.proto` 文件中服务定义的类。项目结构在 _图 9.1_ 中演示：

![](img/265a42bff2d6586a2228a1507e329219_259_0.png)

图 9.1：gRPC 服务项目结构

这是我们仔细查看典型 **proto** 文件结构的机会。如果我们打开 **Protos** 文件夹中的 **greet.proto** 文件，可以看到它以以下语句开头：

```
syntax = "proto3";
```

这表明我们使用的是 Protobuf 版本 3，在撰写本文时，这是最新的协议版本。然后，有以下语句：

```
option csharp_namespace = "GrpcServiceApp";
```





option 关键字表示我们正在处理一个自定义可配置选项。在这种情况下，我们有 `csharp_namespace` 选项。此选项仅适用于 C# 应用程序，并将覆盖自动生成的代码文件的命名空间。

下一条语句如下：

```
package greet;
```

这是 gRPC 包名。它类似于 C# 命名空间。如果我们没有前面提到的 `csharp_namespace` 选项，C# 命名空间将是此包名的 Pascal 格式版本。

接下来，我们有以下服务定义：

```
service Greeter {
  rpc SayHello(HelloRequest) returns (HelloReply);
}
```

这是 gRPC 服务的签名。在我们的示例中，该服务称为 **Greeter**。它有一个名为 **SayHello** 的 RPC。此 RPC 接受 `HelloRequest` 消息作为其请求，并将 `HelloReply` 作为其响应。每个 RPC 定义都必须同时具有请求和响应类型。但是，允许这些类型中的任何一个没有字段。

`HelloRequest` 消息的定义如下：

```
message HelloRequest {
  string name = 1;
}
```

这里，我们有一个类型为 string 的单个字段。旁边的数字 1 是其序列号。消息定义中的每个字段都必须关联一个序列号。并且每个序列号必须是唯一的。

我们的 `HelloReply` 消息的定义如下：

```
message HelloReply {
  string message = 1;
}
```

当我们将此 Protobuf 定义转换为代码时，每个消息和服务都将由一个类表示。表示服务的类将是抽象的，因为我们希望通过重写其方法来应用自定义逻辑。服务中的每个 RPC 定义都将由一个方法表示。我们可以通过打开位于 **Services** 文件夹中的 **GreeterService** 类来查看它是如何转换为 C# 代码的。由于我们正在重写一个从 proto 文件自动生成的类，该类的签名将如下所示：

public class GreeterService : Greeter.GreeterBase

以下是 **SayHello** RPC 的实现。附加的 **ServerCallContext** 参数用于存储会话特定的元数据：

public override Task<HelloReply> SayHello(
    HelloRequest request, ServerCallContext context)

要在我们的 ASP.NET Core 应用程序中启用 gRPC 功能，我们需要安装以下 NuGet 包：

Grpc.AspNetCore

另外，我们的 **CSProj** 文件必须包含一个指向我们要使用的每个 proto 文件的 **Protobuf** XML。我们在 **GrpcServiceApp** 文件中定义如下：

<ItemGroup>
<Protobuf Include="Protos\\greet.proto" GrpcServices="Server" />
</ItemGroup>

请注意，**GrpcServices** 参数设置为 **Server**。这将限制代码生成器仅为指定的 proto 文件生成与服务器相关的 gRPC 组件。我们也可以将此属性的值设置为 **Client**。如果根本不设置它，代码生成器将生成客户端和服务器组件。

在我们开始在应用程序中使用 gRPC 之前，还有几件事需要做。如果我们打开 **Program.cs** 文件，可以找到以下行：

builder.Services.AddGrpc();

此语句将把所有必需的 gRPC 依赖项添加到我们的应用程序中。然后我们还需要注册打算使用的每个 gRPC 服务实现。这是通过在 app 变量上调用 **MapGrpcService** 方法来完成的，并将服务实现指定为其类型。我们的代码中有以下示例：

app.MapGrpcService<GreeterService>();

这结束了基本 gRPC 服务设置的概述。接下来，我们将查看 gRPC 支持的调用类型和数据类型。

## gRPC 调用类型和数据类型

到目前为止，我们只查看过一种 RPC 类型，即一元调用。这种调用类型接受单个请求并返回单个响应。但是，gRPC 还支持以下调用类型：

- 服务器流式传输
- 客户端流式传输
- 双向流式传输

为了演示所有这些，我们将按照以下方式修改 **greet.proto** 文件中 **Greeter** 服务的定义：

```
service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
  rpc RequestManyReplies (HelloRequest) returns (stream HelloReply);
  rpc SendManyRequests (stream HelloRequest) returns (HelloReply);
  rpc InitiateBidirectionalStreaming (stream HelloRequest) returns
(stream HelloReply);
}
```

因此，要定义任何流式调用，您只需将 stream 关键字放在输入类型、输出类型或两者之前即可。在此示例中，**RequestManyReplies** RPC 是服务器流式调用，**SendManyRequests** RPC 是客户端流式调用，而 **InitiateBidirectionalStreaming** RPC 是双向流式调用。

我们还将查看一些内置数据类型。为此，我们将修改 **HelloReply** 消息的定义，使其变为以下内容：

```
message HelloReply {
  string message = 1;
  int32 message_id = 2;
  bytes content_in_bytes = 3;
  float message_size_in_kilobytes = 4;
  bool reply_processed = 5;
}
```

我们稍后将更详细地查看内置 Protobuf 数据类型。但是在此示例中，我们有以下内容：

- **int32**，它是一个 32 位整数，将转换为 C# 中的标准 int 类型
- bytes，它类似于字节数组，并在 C# 中由 Google.Protobuf 命名空间中的 ByteString 数据类型表示
- float，它是 C# 中 float 类型的直接等效项
- bool，它是 C# 中 bool 类型的直接等效项

现在，我们将对 GreeterService 类进行一些修改，以查看这些数据类型的工作方式。我们需要做的第一件事是向其中添加以下 using 语句：

```
using Google.Protobuf;
```

然后，我们将添加以下私有方法，所有 RPC 实现都将使用它来生成响应：

```
private HelloReply GenerateReplyMessage(HelloRequest request)
{
    var message = "Hello " + request.Name;

    return new HelloReply
    {
        Message = message,
        MessageId = 1,
        ContentInBytes = ByteString
        .CopyFrom(Encoding.ASCII.GetBytes(message)),
        MessageSizeInKilobytes = (float)ByteString.CopyFrom(Encoding.
        ASCII.GetBytes(message)).Length / 1024,
        ReplyProcessed = false
    };
};
```

如我们所见，有一些数据类型可以直接应用。还有 ByteString 类型，我们可以通过调用 CopyFrom 方法从标准字节字符串填充它。然后我们的原始 SayHello 方法将变成这样：

```
public override Task<HelloReply> SayHello(HelloRequest request,
ServerCallContext context)
{
    return Task.FromResult(GenerateReplyMessage(request));
}
```

服务器流式 RequestManyReplies 方法的实现将是这样：

```
public override async Task RequestManyReplies(
    HelloRequest request,
    IServerStreamWriter<HelloReply> responseStream,
    ServerCallContext context)
{
    var i = 3;

    while (i > 0)
    {
        await responseStream.WriteAsync(GenerateReplyMessage(request));
        i--;
    }
}
```

在这里，我们将三条消息放入响应流中。该方法没有返回类型，因为在我们从方法返回之前流会被填充。客户端将能够在流被填充时从中读取数据。

我们将为 SendManyRequests 方法添加以下实现：

```
public override async Task<HelloReply> SendManyRequests(
    IAsyncStreamReader<HelloRequest> requestStream,
    ServerCallContext context)
{
    var reply = new HelloReply();

    await foreach (var request in requestStream.ReadAllAsync())
    {
        reply = GenerateReplyMessage(request);
    }

    return reply;
}
```

在此方法中，我们从客户端流中读取。我们将继续这样做，直到客户端关闭其流。

最后，双向流式方法将如下所示：

```
public override async Task InitiateBidirectionalStreaming(
    IAsyncStreamReader<HelloRequest> requestStream,



```
IServerStreamWriter<HelloReply> responseStream,
ServerCallContext context)
{
    await foreach(var request in requestStream.ReadAllAsync())
    {
        await responseStream.WriteAsync(GenerateReplyMessage(request));
    }
}
```

在这种调用类型中，我们不会返回响应。相反，我们有两个作为输入参数的流：客户端流和服务器流。我们可以从客户端流中读取，并向服务器流中写入。

我们将很快了解如何在 .NET 中设置 gRPC 客户端。但在此之前，我们将了解 ASP.NET Core 7 中添加到 gRPC 的名为 JSON 转码的功能。

## gRPC JSON 转码

JSON 转码允许开发人员通过标准 REST 协议连接到 gRPC 服务器。它通过将 Protobuf 消息转换为 JSON 对象来工作。

JSON 转码存在局限性。首先，它仍在标准 HTTP/1.1 协议下运行，因此 HTTP/2 的优势将丢失。其次，它不支持客户端流。然而，它仍然有用，因为开发人员不再需要编写单独的 gRPC 和 REST 实现。

我们甚至可以将其与 Swagger 一起使用。为此，我们需要安装以下 NuGet 包：

```
Microsoft.AspNetCore.Grpc.Swagger
```

然后，我们需要打开 Program.cs 文件并修改 AddGrpc 调用，使其如下所示：

```
builder.Services.AddGrpc().AddJsonTranscoding();
```

然后，我们可以添加标准 Swagger 依赖项：

```
builder.Services.AddGrpcSwagger();
builder.Services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1",
        new OpenApiInfo { Title = "REST API to gRPC", Version = "v1" });
});
```

添加完所有依赖项后，我们可以通过添加以下代码来注册 Swagger 中间件：

```
app.UseSwagger();
app.UseSwaggerUI(c =>
{
    c.SwaggerEndpoint("/swagger/v1/swagger.json", "My API V1");
});
```

现在，为了使 JSON 转码工作，我们需要将一些 Protobuf 文件复制到项目文件夹中。首先，我们需要在项目根目录下创建一个名为 `google` 的文件夹。然后，我们将在此文件夹内创建 `api` 文件夹。此后，我们将向此文件夹添加一个带有以下内容的 `http.proto` 文件：

```
syntax = "proto3";

package google.api;

option cc_enable_arenas = true;
option go_package = "google.golang.org/genproto/googleapis/api/annotations;annotations";
option java_multiple_files = true;
option java_outer_classname = "HttpProto";
option java_package = "com.google.api";
option objc_class_prefix = "GAPI";

message Http {
    repeated HttpRule rules = 1;
    bool fully_decode_reserved_expansion = 2;
}

message HttpRule {
    string selector = 1;

    oneof pattern {
        string get = 2;
        string put = 3;
        string post = 4;
        string delete = 5;
        string patch = 6;
        CustomHttpPattern custom = 8;
    }
    string body = 7;
    string response_body = 12;
    repeated HttpRule additional_bindings = 11;
}

message CustomHttpPattern {
    string kind = 1;
    string path = 2;
}
```

然后，我们将在同一文件夹中创建一个 annotations.proto 文件，并用以下内容填充它：

```
syntax = "proto3";

package google.api;

import "google/api/http.proto";
import "google/protobuf/descriptor.proto";

option go_package = "google.golang.org/genproto/googleapis/api/annotations;annotations";
option java_multiple_files = true;
option java_outer_classname = "AnnotationsProto";
option java_package = "com.google.api";
option objc_class_prefix = "GAPI";

extend google.protobuf.MethodOptions {
HttpRule http = 72295728;
}
```

现在，我们将打开原始的 greet.proto 文件，并在包定义之前向其中添加以下语句：

```
import "google/api/annotations.proto";
```

接下来，我们将修改 SayHello 和 RequestManyReplies RPC，使其如下所示：

```
rpc SayHello (HelloRequest) returns (HelloReply) {
option (google.api.http) = {
get: "/v1/greeter/{name}"
};
}

rpc RequestManyReplies (HelloRequest) returns (stream HelloReply) {
option (google.api.http) = {
get: "/v1/greeter/{name}/stream"
};
};
```

这将把这些 RPC 与 REST API 路径关联起来。我们可以通过启动应用程序并导航到其 Swagger 页面来测试这些路径，该页面默认可在 /swagger 路径上访问。如图 9.2 所示，我们现在可以使用这些路径：

![](img/265a42bff2d6586a2228a1507e329219_268_0.png)

图 9.2：带有映射到 gRPC 方法的 REST 端点的 Swagger 页面

使用 JSON 转码时，一元 gRPC 调用将被转换为标准请求-响应端点，而服务器流式调用将返回 JSON 集合。
这结束了我们的 gRPC 服务器设置。现在让我们设置客户端。

## 设置 gRPC 客户端

gRPC 客户端功能可以添加到任何 .NET 应用程序类型中，包括最基本的控制台应用程序。因此，为了演示客户端功能，我们将创建一个名为 BasicGrpcClient 的控制台应用程序。我们可以通过 CLI 执行以下命令来完成：

```
dotnet new console -o BasicGrpcClient
```

我们需要安装以下三个 NuGet 包以启用客户端功能：

- Google.Protobuf
- Grpc.Net.Client
- Grpc.Tools

接下来，由于我们将使用与服务器相同的 Protobuf 定义，我们需要将 GrpcServiceApp 项目中的 Protos 文件夹复制到 BasicGrpcClient 项目中。不过，这次我们不需要 JSON 转码功能。因此，在从 BasicGrpcClient 项目中的 greet.proto 文件中删除所有冗余引用后，它应如下所示：

```
syntax = "proto3";

option csharp_namespace = "GrpcServiceApp";

package greet;

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
  rpc RequestManyReplies (HelloRequest) returns (stream HelloReply);
  rpc SendManyReplies (stream HelloRequest) returns (HelloReply);
  rpc InitiateBidirectionalStreaming (stream HelloRequest) returns
(stream HelloReply);
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
string message = 1;
int32 message_id = 2;
bytes content_in_bytes = 3;
float message_size_in_kilobytes = 4;
bool reply_processed = 5;
}
```

接下来，我们需要通过添加以下标记将此 proto 文件注册到 BasicGrpcClient.csproj 文件中：

```
<ItemGroup>
<Protobuf Include="Protos\\greet.proto" GrpcServices="Client" />
</ItemGroup>
```

这次，GrpcServices 属性设置为 Client，因为我们只对导入客户端功能感兴趣。

接下来，我们将用以下内容替换 Program.cs 文件的内容：

```
using Grpc.Core;
using Grpc.Net.Client;
using GrpcServiceApp;
```

```
using var channel = GrpcChannel.ForAddress("https://localhost:7222");
```

我们正在添加所需的命名空间。然后，我们正在创建一个 GrpcChannel 类型的可释放实例。在 ForAddress 调用中，我们指定了 gRPC 服务器应用程序的地址，该地址可以在 Properties 文件夹中的 launchSetting.json 文件中找到。在此示例中，地址是 https://localhost:7222，但在您的实例中可能会有所不同。

需要注意的是，gRPC 默认使用安全的 HTTPS 协议。这是因为不安全的 HTTP URL 默认映射到 HTTP/1.1 协议，而该协议不支持 gRPC。但是，我们可以对服务器代码进行一些更改，以启用对 HTTP/2 的不安全访问，如果您不想使用开发 TLS 证书，则可以执行此操作。如果您使用的是 Mac，则必须执行此操作，因为 macOS 在操作系统级别不支持 TLS 映射到 HTTP/2。为此，我们需要将以下代码插入到 gRPC 服务应用程序的 Program.cs 文件中，其中我们将 {port number} 替换为要映射的实际端口号：

```
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenLocalhost((port number), o => o.Protocols =
        HttpProtocols.Http2);
});
```

现在让我们继续设置客户端功能。我们已经打开了 gRPC 通道。现在，我们需要添加一些控制台提示，并根据用户的控制台输入创建一个 HelloRequest 类的实例。然后，我们可以创建一个客户端实例：

```
Console.WriteLine("What is your name?");
var name = Console.ReadLine();
```

```
var request = new HelloRequest()
{
    Name = name
};
```

```
var client = new Greeter.GreeterClient(channel);
```

现在，我们可以使用客户端实例进行一元调用：

```
var reply = await client.SayHelloAsync(request);
Console.WriteLine("Message received from a unary call: " + reply.Message);
```

请注意，表示一元 gRPC 调用的客户端方法名称带有 Async 后缀。这是因为我们正在使用它的异步版本。但是，该方法还有一个不带此后缀的同步版本。

然后，我们可以进行服务器流式调用。这是通过打开一个可释放流并从中读取来完成的：

```
using var serverStreamingCall = client.RequestManyReplies(request);
while (await serverStreamingCall
    .ResponseStream.MoveNext(CancellationToken.None))
{
    Console.WriteLine("Message received from a server streaming call: "
        + serverStreamingCall.ResponseStream.Current.Message);
}
```



接下来，我们将创建一个客户端流式调用。在这里，我们将打开一个流，向其中写入一些消息，关闭流，并等待响应：

```
using var clientStreamingCall = client.SendManyRequests();
```

```
for (var i = 0; i < 3; i++)
{
    await clientStreamingCall.RequestStream.WriteAsync(request);
}
await clientStreamingCall.RequestStream.CompleteAsync();
var response = await clientStreamingCall;
Console.WriteLine("Message received from a client streaming call: " +
    response.Message);
```

随后，我们将添加一个双向流式调用。在这里，我们将创建一个表示客户端和服务器流的可释放对象。我们通过创建异步任务向客户端流写入数据并从服务器流读取数据。然后，我们关闭客户端流并等待该任务完成：

```
using var bidirectionalCall = client.InitiateBidirectionalStreaming();
var readTask = Task.Run(async () =>
{
    await foreach (var response in bidirectionalCall.ResponseStream.ReadAllAsync())
    {
        Console.WriteLine("Message received from a bidirectional call: "
            + response.Message);
    }
});
await bidirectionalCall.RequestStream.WriteAsync(request);
await bidirectionalCall.RequestStream.CompleteAsync();
await readTask;
```

最后，我们可能需要添加以下几行，以确保应用程序执行完逻辑后终端不会关闭：

```
Console.WriteLine("Press any key to exit...");
Console.ReadKey();
```

这就完成了对基本 gRPC 客户端功能的概述。然而，在实际中，gRPC 客户端通常是另一个 Web 应用程序或托管的 Web 服务。好消息是 ASP.NET Core 支持 gRPC 客户端组件的依赖注入。接下来我们将查看这一点。

## 使用 gRPC 客户端工厂和依赖注入

我们现在将创建一个名为 GrpcMvcClient 的 ASP.NET Core MVC 应用程序。这可以通过从 CLI 执行以下命令来完成：

```
dotnet new mvc -o GrpcMvcClient
```

然后，可以通过安装以下 NuGet 包来添加所有客户端功能，包括依赖注入：

```
Grpc.AspNetCore.Server.ClientFactory
```

如果你希望将应用程序同时用作 gRPC 客户端和 gRPC 服务器，可以直接安装 Grpc.AspNetCore 包。它将包含所有必要的客户端包，包括前面提到的那个。

然后，我们需要将之前创建的 BasicGrpcClient 项目文件夹中的 Protos 文件夹复制到 GrpcMvcClient 文件夹中。接着，我们需要在 GrpcMvcClient.csproj 文件中注册 proto 文件。我们可以使用与在 BasicGrpcClient.csproj 中使用的相同标记，也可以改用以下替代标记：

```xml
<ItemGroup>
  <None Update="Protos\\greet.proto">
    <GrpcServices>Client</GrpcServices>
  </None>
</ItemGroup>
```

接下来，我们将为依赖注入注册 gRPC 客户端。为此，我们首先将以下语句添加到 Program.cs 文件的顶部：

```
using GrpcServiceApp;
```

然后，我们将在创建 app 变量之前的任何位置添加以下内容：

```csharp
builder.Services.AddGrpcClient<Greeter.GreeterClient>(o =>
{
    o.Address = new Uri("https://localhost:7222");
});
```

请注意，传递给 Uri 类构造函数的输入是 gRPC 服务器应用程序的 URL。你实例中的端口号可能会不同。

现在，我们将 **ResponseModel.cs** 文件放入 **Models** 文件夹，并用以下内容填充它：

```
namespace GrpcMvcClient.Models;

public class ResponseModel
{
    public string Message { get; set; }
}
```

接下来，我们将以下语句添加到 **HomeController.cs** 文件中，该文件位于 **Controllers** 文件夹内：

```
using GrpcServiceApp;
```

然后，我们将以下私有字段添加到 **HomeController** 类中：

```
private readonly Greeter.GreeterClient _client;
```

随后，我们将用以下内容替换类构造函数：

```
public HomeController(
    ILogger<HomeController> logger,
    Greeter.GreeterClient client)
{
    _logger = logger;
    _client = client;
}
```

在这里，我们注入了一个之前在 **Program.cs** 文件中注册的 gRPC 客户端实例。现在，我们可以使用这个客户端实例。为此，我们将用以下内容替换 **Index** 方法：

```
public async Task<IActionResult> Index()
{
    var reply = await _client.SayHelloAsync(
        new HelloRequest
        {
            Name = "User"
        });

    var response = new ResponseModel
    {
        Message = reply.Message
    };
    return View(response);
}
```

在这里，我们正在进行一元 gRPC 调用。然后我们提取从 gRPC 服务器接收到的消息并将其放入视图模型中。要显示其值，我们需要找到位于 Views 文件夹下 Home 文件夹中的 Index.cshtml 文件。我们将用以下内容替换其内容：

```
@model ResponseModel
```

```
@{
    ViewData["Title"] = "Home Page";
}
```

```
<div class="text-center">
    <h1 class="display-4">@Model.Message</h1>
</div>
```

当我们启动此应用程序并在浏览器中打开其主页时，我们将看到从 gRPC 服务器应用程序检索到的消息，前提是服务器也在运行并且我们已正确配置连接。

这就结束了在 .NET 上设置 gRPC 服务器的概述。现在让我们了解一下 gRPC 支持的数据类型。

## gRPC 数据类型概述

gRPC 中的原始数据类型（也称为标量值类型）不可为 null。相反，每种类型都有一个默认值。例如，任何数值数据类型的默认值都是 0，而 bool 类型的默认值是 false。这与 C# 中等效数据类型的工作方式非常相似。

然而，与 C# 不同，Protobuf 有不同的整数类型。这允许在通过网络传输消息时具有更大的灵活性和效率。Protobuf 支持的所有内置数据类型都列在表 9.1 中：

| 类型 | 描述 | 默认值 | C# 等效类型 |
|---|---|---|---|
| int32 | 一个最多占用 32 位的整数，但如果值较小则可占用更少位。支持正值和负值。 | 0 | int |
| int64 | 一个最多占用 64 位的整数，但如果值较小则可占用更少位。支持正值和负值。 | 0 | long |
| uint32 | 一个最多占用 32 位的整数，但如果值较小则可占用更少位。仅支持正值。 | 0 | uint |
| uint64 | 一个最多占用 64 位的整数，但如果值较小则可占用更少位。仅支持正值。 | 0 | ulong |
| sint32 | 一个最多占用 32 位的整数，但如果值较小则可占用更少位。支持正值和负值，但对编码负值尤其高效。 | 0 | int |
| sint64 | 一个最多占用 64 位的整数，但如果值较小则可占用更少位。支持正值和负值，但对编码负值尤其高效。 | 0 | int |
| fixed32 | 一个始终恰好占用 32 位的整数，对编码大数尤其高效。仅支持正值。 | 0 | uint |
| fixed64 | 一个始终恰好占用 64 位的整数，对编码大数尤其高效。仅支持正值。 | 0 | ulong |
| sfixed32 | 一个始终恰好占用 32 位的整数，对编码大数尤其高效。支持正值和负值。 | 0 | int |
| sfixed64 | 一个始终恰好占用 64 位的整数，对编码大数尤其高效。支持正值和负值。 | 0 | long |
| float | 一个支持小数点的数值数据类型。 | 0 | float |
| double | 一个支持小数点并具有双精度的数值数据类型。 | 0 | double |
| string | 自由文本 | -- | string |
| bytes | 字节集合 | 空字节数组 | Google.Protobuf.ByteString |
| bool | 真或假 | false | bool |

表 9.1: Protobuf 数据类型

除此之外，Protobuf 还支持枚举、重复字段、映射字段和 oneof 关键字。让我们简要概述一下这些。

## Protobuf 枚举

Protobuf 中的枚举与 C# 中的枚举类似。语法也相似。但有几点需要记住。例如，由于 Protobuf 中的每种内置数据类型都有默认值，枚举也是如此。对于任何枚举类型，其值为 0。因此，每种枚举类型都必须有一个映射到 0 的值。另外，Protobuf 中的枚举必须在每个键旁边指定一个数值。枚举定义可能如下所示：

```
enum DemoEnum {
    VALUE_ONE = 0;
    VALUE_TWO = 1;
    VALUE_THREE = 2;
}
```

接下来，我们将了解 repeated 关键字，它用于表示 Protobuf 集合。

## 使用 repeated 关键字启用集合

如果我们想将任何消息字段作为集合，只需在字段定义前放置 repeated 关键字即可。这样，我们将拥有特定数据类型的值的集合，而不是单个值。





你也可以在 Protobuf 中拥有类似字典的功能。这由我们即将介绍的 map 关键字启用。

## 类似字典的 Protobuf 功能

在 Protobuf 中，map 关键字允许我们拥有类似字典的功能。应用后，该字段成为键值对的存储，其中每个键必须是唯一的。以下是该关键字的示例。在此示例中，我们将 32 位整数作为键，字符串作为值：

```
map<int32, string> map_example = 1;
```

接下来，我们将介绍没有 C# 等效项的 oneof 关键字。

## 在 Protobuf 中使用 oneof 关键字

在 Protobuf 消息中使用 oneof 关键字时，我们可以拥有一个字段集合，其中一次只能填充一个字段。当我们为其中任何字段设置值时，之前设置的任何字段都会自动取消设置。

我们在 GrpcServiceApp 项目的 google/api 文件夹中的 http.proto 文件里有一个 oneof 关键字的示例。我们在 HttpRule 消息定义中有以下代码块：

```
oneof pattern {
  string get = 2;
  string put = 3;
  string post = 4;
  string delete = 5;
  string patch = 6;
  CustomHttpPattern custom = 8;
}
```

这结束了对 Protobuf 支持的内置数据类型和关键字的概述。好消息是，我们并不局限于这些类型。我们可以创建自己的自定义消息类型，并添加所需的任何功能。幸运的是，其中一些类型已经由核心 Google 库提供给我们。它们被称为所谓的 well-known 类型。

## Well-known 数据类型

为了演示 well-known 类型的工作原理，我们将向 GrpcServiceApp 项目的 Protos 文件夹添加一个 nullable_greet.proto 文件。然后我们将用以下内容填充此文件：

```
syntax = "proto3";

option csharp_namespace = "GrpcServiceApp";

import "google/protobuf/wrappers.proto";

package greet;

service NullableGreeter {
  rpc SayHello (NullableHelloRequest) returns (NullableHelloReply);
  rpc RequestManyReplies (NullableHelloRequest) returns (stream NullableHelloReply);
  rpc SendManyRequests (stream NullableHelloRequest) returns (NullableHelloReply);
  rpc InitiateBidirectionalStreaming (stream NullableHelloRequest) returns (stream NullableHelloReply);
}

message NullableHelloRequest {
  google.protobuf.StringValue name = 1;
}

message NullableHelloReply {
  google.protobuf.StringValue message = 1;
  google.protobuf.Int32Value message_id = 2;
  google.protobuf.BytesValue content_in_bytes = 3;
  google.protobuf.FloatValue message_size_in_kilobytes = 4;
  google.protobuf.BoolValue reply_processed = 5;
}
```

此文件与我们之前使用的 **greet.proto** 等效。但这次，所有字段都是可空的。这是因为我们导入了 **google/protobuf/wrappers.proto** 包，该包包含所有可空类型，例如 **StringValue**、**Int32Value** 等等。但这并不是我们可以导入的唯一内置包，well-known 类型也不局限于可空类型。表 9.2 列出了主要的 well-known 类型：

| 数据类型 | 包名称 | 描述 |
|---|---|---|
| Any | google/protobuf/any.proto | 可以存储任何数据类型的类型。等效于 C# 中的 dynamic。 |
| BoolValue | google/protobuf/wrappers.proto | 可空 bool |
| StringValue | google/protobuf/wrappers.proto | 可空 string |
| BytesValue | google/protobuf/wrappers.proto | 可空 bytes |
| FloatValue | google/protobuf/wrappers.proto | 可空 float |
| DoubleValue | google/protobuf/wrappers.proto | 可空 double |
| Int32Value | google/protobuf/wrappers.proto | 可空 int32 |
| Int64Value | google/protobuf/wrappers.proto | 可空 int64 |
| UInt32Value | google/protobuf/wrappers.proto | 可空 uint32 |
| UInt64Value | google/protobuf/wrappers.proto | 可空 uint64 |
| Duration | google/protobuf/duration.proto | 等效于 C# 中的 TimeSpan |
| Timestamp | google/protobuf/timestamp.proto | 等效于 C# 中的 DateTime |
| Empty | google/protobuf/empty.proto | 用于空请求和响应的填充 |

还可以从 Google 库导入一些其他数据类型。但这些是主要的类型，对于许多 Google 用例来说已经足够。

现在，我们已经结束了对 ASP.NET Core 上 gRPC 的概述。让我们总结一下所学内容。

## 结论

在本章中，我们介绍了 gRPC 及其 .NET 实现。现在我们应该熟悉如何使用带有所有预安装依赖项的 gRPC 服务项目模板，以及如何在现有 ASP.NET Core 应用程序中添加 gRPC 依赖项。我们已经介绍了客户端和服务器上的设置。

我们看到 gRPC 实现起来有多简单，以及在客户端和服务器之间编写调用几乎就像在单个应用程序中调用方法一样容易。虽然 gRPC 在内部使用了一些高级的 HTTP/2 和 HTTP/3 功能，但作为 gRPC 库的消费者，我们永远看不到这些。所有内容都已被抽象化。这大大简化了编写代码的过程。

我们还学习了 Protobuf，它是 gRPC 使用的主要消息序列化协议。我们学习了它的语法、基本结构和数据类型。我们还学习了如何通过引用外部包来扩展它。例如，这就是我们如何将所谓的 well-known 类型添加到消息定义中的方式。

在即将到来的章节中，我们将介绍 ML.NET，这是一个用于构建机器学习模型的基于 .NET 的框架。

## 要点总结

- gRPC 是一种强类型通信框架，专门设计用于利用 HTTP/2 协议的最新功能。
- gRPC 使用 Protobuf 作为其主要消息序列化协议
- gRPC 中有四种调用类型：一元调用、客户端流式调用、服务器流式调用和双向流式调用
- 一元调用期望一个请求并返回一个响应
- 客户端流式调用期望来自服务器的消息流并返回一个响应
- 服务器流式调用期望一个请求并返回消息流
- 双向流式调用在客户端到服务器和服务器到客户端之间都使用流
- Protobuf 中的默认数据类型不可空
- gRPC 中的每个 RPC 都需要同时具有请求消息类型和响应消息类型，尽管其中任何一个都可以放在流中

## 选择题

1. Protobuf 中的 fixed 32 数据类型是什么？
   a. 可以存储负值的固定大小 32 位整数
   b. 只能存储负值的固定大小 32 位整数
   c. 固定大小 32 位浮点数
   d. 只能存储正数的固定大小 32 位整数

2. gRPC 中的 unary 调用是什么？
   a. 接受单个请求消息并返回单个响应消息的调用
   b. 接受单个请求消息并可以返回单个响应消息或流的调用
   c. 接受单个请求消息或请求流但始终返回单个响应的调用
   d. 可以双向流式传输的调用

3. 以下哪项是 well-known 类型的示例？
   a. Int32
   b. double
   c. StringValue
   d. 以上全部

4. 要启用 gRPC 客户端功能，需要安装哪些 NuGet 包？
   a. Grpc.Net.Client
   b. Google.Protobuf
   c. Grpc.Tools
   d. 以上全部

## 答案

1. d
2. a
3. c
4. d

## 关键术语

- **gRPC**: 由 Google 最初开发的一种通信框架，旨在实现服务之间的高效通信。
- **Protobuf**: gRPC 使用的主要消息序列化协议。
- **gRPC service**: 一种 Protobuf 结构，提供客户端可以调用和服务器可以实现的端点签名。
- **gRPC message**: 一种 Protobuf 结构，用于存储在服务器和客户端之间交换的数据。





- 一元 gRPC 调用：接受单个请求并返回单个响应的 RPC 调用。
- 客户端流式 gRPC 调用：接受来自客户端的消息流并返回单个响应消息的 RPC 调用。
- 服务器流式 gRPC 调用：接受来自客户端的单个请求消息并返回响应消息流的 RPC 调用。
- 双向流式 gRPC 调用：接受来自客户端的消息流并返回来自服务器的消息流的 RPC 调用。
- 知名类型：存在于所有主流编程语言中的 Protobuf 数据类型，但需要通过外部包引用添加到 Protobuf 中。

## 加入我们图书的 Discord 空间

加入图书的 Discord 工作区，获取最新动态、优惠、全球技术动态、新版本发布以及与作者的会议：

https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_283_0.png)

# 第 10 章
使用 ML.NET 进行机器学习

## 简介

从历史上看，人工智能（AI）和机器学习（ML）曾是统计学和高级数学（如微积分）专家的领域。此外，Python 和 R 实际上是数据科学家编写 ML 模型所使用的唯一编程语言。然而，ML.NET 改变了这一切。借助此工具，任何 .NET 开发人员都可以承担数据科学家的角色。他们不再需要学习 R 和 Python。虽然了解各种特定算法的实际数学公式仍然有用，但已不再必要。

ML.NET 是一款工具，开发人员只需提供一组简单直观的参数组合即可构建 ML 模型。我们需要做的就是执行一个简单的命令，告诉工具我们想要执行哪项任务。然后，工具将获取输入数据，根据我们提供的一些参数尝试弄清楚如何处理这些数据，并生成代码，我们可以在需要执行类似任务时在应用程序中重复使用这些代码。例如，我们可以确定具有特定属性的记录是否代表年龄小于 24 岁的人，根据房屋的一些信息预测房价，等等。

如果我们要从头开始构建 ML 模型，则需要一些复杂的代码。而且，除非你知道哪种算法最适合哪种类型的任务以及该算法使用什么公式，否则无法构建它们。但使用 ML.NET，这两者都不是必须的。它不仅会生成代码，还会尝试使用不同的算法来完成某项任务，从而确定最合适的算法。当然，自动生成的代码可以由具备 ML 知识的人进一步优化。但优化现有模型仍然比从头开始编写一个模型要容易得多。

为了使其更加用户友好，ML.NET 可以使用可视化低代码编辑器来构建模型。开发人员不再需要编写命令来构建模型，所有所需参数都可以在输入表单中定义。然后，可以通过拖放将各种组件添加到模型中。

## 结构

在本章中，我们将介绍在所有受支持的操作系统上安装和运行 ML.NET 的步骤。我们将涵盖以下主题：

- ML.NET 基础知识
- 为 ML 选择问题
- 训练和评估模型
- 使用低代码模型生成器

## 目标

本章结束时，您将了解 ML 的基础知识。您还将知道如何使用 ML.NET 并使用它构建模型，无论是从命令行还是从低代码可视化编辑器。

## 先决条件

要学习本章，您需要以下内容：

- 运行 Windows、MacOS 或 Linux 操作系统的 64 位机器
- .NET 7 SDK
- 合适的 IDE 或代码编辑器
- 熟悉 C# 基础知识

如果您尚未安装上述列出的任何依赖项，可以使用第 1 章：熟悉 .NET 7 应用程序结构中提供的设置说明，该章节还对 C# 基础知识进行了回顾。

## ML.NET 基础知识

在开始讨论 ML.NET 的基础知识之前，我们需要先了解 ML 的基础知识。尽管您不一定需要是数据科学专家或具备良好的数学知识才能使用 ML.NET，但您仍然需要了解一些基本的 ML 概念。

从最基本的层面来看，ML 是指编写软件以根据提供的数据自动调整其决策逻辑。这是使软件能够做出决策的传统方式的相反方式，后者仅通过使用 **if** 和 **switch** 关键字将此类功能硬编码为条件。ML 特别适用于处理复杂的现实世界问题，其中决策逻辑可能需要根据不断变化的数据集进行调整，或者此类逻辑仅仅太复杂，无法硬编码为一堆 **if** 语句。

存在不同的 ML 算法，它们具有不同的公式和内部逻辑。但它们都共享一些共同特征。在最基本的层面上，ML 模型在内部会用一些随机数值参数进行初始化。这些参数使模型能够产生特定结果。然后，通过多次迭代将特定输入数据集与模型运行来实现学习过程。在每次迭代中，模型内部的公式用于根据输出结果与预期结果的差异程度来调整这些内部参数的值。在无监督学习的情况下，这些参数会被重新调整，以改进数据项的分类方式。

模型在调整自身以产生更好结果时内部发生的情况称为学习。配置学习过程的过程称为训练。最终模型的准确性将取决于以下因素：

- 用于训练的数据量
- 提供的数据点的多样性
- 学习迭代次数
- 学习算法的选择
- 特定于算法的配置选择

还需要做一些权衡。我们无法应用无限次迭代并使用数十亿个数据点来训练模型。我们拥有的存储空间、CPU 和内存是有限的。因此，我们的目标应该是使模型足够准确以满足我们构建它的目的，而不是使其完全无瑕疵。

在学习过程中，模型的准确性始终可以根据模型输出有多少是正确的或接近预期值来确定。然后，我们继续训练模型，直到准确度变得可以接受，或者训练算法达到其极限（无法在进一步迭代中提高准确度）为止。

模型训练完成后，我们可以针对其从未见过的记录运行它。然后，根据我们构建模型的任务，模型应该为该记录分配特定类别、进行一些预测，等等。

### 机器学习类型

总体而言，机器学习有三种类型：监督学习、无监督学习和强化学习。让我们逐一查看每个类别。

### 监督学习

这种学习类型将输入数据与预期值一起使用。例如，如果我们有一个包含各种字段的记录，如职位、收入水平和该人拥有的房产类型（如果有），我们可以将该人的年龄作为预期输出值。然后，当模型处理许多此类记录时，它将不断调整其内部参数，直到尽可能接近许多训练值的预期结果。

监督学习用于涉及分类和预测的任务。一个很好的例子是图像分类。这是将图像数据提供给 ML 模型并告知图像应归类于哪个类别。然后模型不断调整自身，直到能够将特定的像素和颜色模式关联为特定类别。

### 无监督学习

无监督学习不带预期值。相反，它查看数据并自行对其进行分类。这可能是为了将具有共同特征的数据点聚集在一起，或者检测数据中的异常。

### 强化学习

强化学习是所有学习类型中最复杂的一种。这是当 ML 模型因执行特定类型的操作而获得一个分数。操作越可取，分数越高。因此，这种学习方法使用奖励和惩罚相结合的方式。强化学习的实际用途包括自然语言处理、自动驾驶汽车、训练 AI 玩视频游戏等。





ML.NET 原生不支持强化学习。但是，可以通过向其中添加自己的算法、为现有类应用新的扩展方法，或修改为其他类型任务生成的模型代码，将此类功能添加到 ML.NET 中。

现在，我们将介绍在环境中设置 ML.NET 工具并使用这些工具构建第一个 ML 模型的过程。此过程会根据你使用的操作系统略有不同。

## 开始使用 ML.NET

在使用 ML.NET 构建 ML 模型之前，我们需要为环境安装合适的工具集。

## 安装 ML.NET 工具

安装 ML.NET CLI 工具的命令会根据你在开发机上使用的操作系统和 CPU 架构略有不同。我们将逐一查看所有受支持的场景。

## 在 Windows 上安装 ML.NET

在使用 Intel/AMD CPU 的 Windows 机器上，可以执行以下命令安装 ML.NET 工具：

```
dotnet tool install -g mlnet-win-x64
```

如果我们的机器使用 ARM CPU 架构，则命令如下：

```
dotnet tool install -g mlnet-win-arm64
```

此外，Windows 上的 Visual Studio IDE 允许我们通过 GUI 安装工具。为此，我们需要打开 Visual Studio Installer，选择 .NET 桌面开发，勾选 ML.NET 模型生成器选项，然后单击安装按钮，如图 10.1 所示：

![](img/265a42bff2d6586a2228a1507e329219_289_0.png)

图 10.1: 在 Visual Studio Installer 中选择 ML.NET 模型生成器选项

Visual Studio 不仅允许我们以低代码方式安装 ML.NET 工具，还允许我们使用 GUI 设置 ML 模型。我们将在本章后面介绍此过程。

## 在 Linux 上安装 ML.NET

运行在 Intel/AMD (x64) CPU 上的 Linux 机器将使用以下安装命令：

```
dotnet tool install -g mlnet-linux-x64
```

对于基于 ARM 的机器，安装命令如下：

```
dotnet tool install -g mlnet-linux-arm64
```

## 在 macOS 上安装 ML.NET

在运行 x64 CPU 架构的 Mac 上，安装命令如下：

```
dotnet tool install -g mlnet-osx-x64
```

如果 Mac 设备具有 ARM64 CPU 架构，则应使用以下命令：

```
dotnet tool install -g mlnet-osx-arm64
```

安装 ML.NET 工具后，我们可以开始使用它们来构建 ML 模型。

## 使用 ML.NET 创建你的第一个 ML 模型

我们将首先为 ML 模型创建一个文件夹。然后，我们将下载一个训练数据集，以便在此基础上构建模型。我们将使用一个常用于此类目的知名数据集。可以通过以下 URL 获取：

- https://archive.ics.uci.edu/ml/machine-learning-databases/00331/sentiment%20labelled%20sentences.zip

下载 zip 文件后，我们可以从存档中将 yelp_labelled.txt 文件复制到刚刚创建的文件夹中。这个文本文件包含制表符分隔的数据，其中第一列包含输入，第二列包含所谓的标签。在机器学习中，标签是模型根据输入数据生成的值。在此示例中，我们有两个表示句子情感的整数值。这里，1 表示正面情感，而 0 表示负面情感。

将文件复制到文件夹后，我们可以在文件夹内运行以下命令：

```
mlnet classification --dataset "yelp_labelled.txt" --label-col 1 --has-header false --train-time 60
```

我们选择分类作为任务，并将刚刚复制的文件作为训练数据集。我们表示第二列（索引为 1 的列）是我们的标签列。我们告诉模型数据没有标题，第一行应被视为数据。我们将训练时间设置为 60 秒。给予的时间越多，模型就越准确。

在训练过程运行期间，控制台将显示评估了哪些训练算法、评估每个算法花费了多长时间以及每个算法的准确率是多少。准确率是根据模型在查看初始数据后正确将多少句子分类为 1 或 0 来确定的。训练输出将类似于图 10.2 所示：

| | 训练器 | 微准确率 | 宏准确率 | 持续时间 | 迭代次数 |
|---|---|---|---|---|---|
| 10 | SdcaMaximumEntropy/multi | 0.4838 | 0.5808 | 2.7 | 0 |
| 11 | SdcaNonCalibrated/multi | 0.6838 | 0.6980 | 1.4 | 1 |
| 12 | FastForestOva | 0.7184 | 0.7185 | 6.7 | 2 |
| 13 | FastTreeOva | 0.6488 | 0.6473 | 3.3 | 3 |
| 14 | SdcaLogisticRegression/Ova | 0.4838 | 0.5808 | 2.4 | 4 |
| 15 | LightGbmOva | 0.6889 | 0.6853 | 2.9 | 5 |
| 16 | AveragedPerceptron/multi | 0.4838 | 0.5808 | 2.4 | 6 |
| 17 | LbfgsLogisticRegression/Ova | 0.8047 | 0.8057 | 2.8 | 7 |
| 18 | FastForestOva | 0.7545 | 0.7548 | 14.0 | 8 |
| 19 | SdcaMaximumEntropy/multi | 0.6915 | 0.6937 | 1.4 | 9 |
| 10 | LightGbmOva | 0.7421 | 0.7429 | 2.7 | 10 |
| 11 | SdcaMaximumEntropy/multi | 0.7985 | 0.7914 | 4.6 | 11 |
| 12 | FastTreeOva | 0.7485 | 0.7489 | 6.3 | 12 |
| 13 | SdcaLogisticRegression/Ova | 0.7292 | 0.7294 | 2.4 | 13 |

图 10.2: ML 训练过程的输出

训练过程完成后，将在执行训练的文件夹内生成一个新文件夹。默认情况下，此文件夹名为 SampleClassification，与我们的模型名称相同。但我们可以通过在之前提到的 mlnet classification 命令中添加 --name 参数，将其重命名为任何想要的名称。该文件夹的内容是一个控制台应用程序，其中包含为我们的模型自动生成的代码。

文件夹内的 Program.cs 文件是应用程序的入口点。可以执行它来运行模型。{model name}.consumption.cs 文件包含模型的输入和输出。它还包含用于模型使用的 Predict 方法。{model name}.mbconfig 文件包含详细的模型配置和训练结果。{model name}.training.cs 文件包含训练期间使用的数据转换管道代码。最后，{model name}.zip 文件夹包含此代码使用的实际 ML 模型。

在内部，C# 文件中的代码以一种方式构建，使其对经验丰富的 .NET 开发人员来说尽可能直观，即使他们没有任何机器学习经验。例如，表示模型输入的类将类似于以下内容，这也类似于 MVC 和 Entity Framework 等框架中的典型数据库模型抽象：

```
public class ModelInput
{
    [ColumnName(@"col0")]
    public string Col0 { get; set; }

    [ColumnName(@"col1")]
    public float Col1 { get; set; }

}
```

大部分 ML 相关功能通过 **MLContext** 类访问，该类在概念上类似于 Entity Framework 使用的 **DbContext** 类。训练期间使用的转换管道在概念上类似于 ASP.NET Core 的请求处理管道。

我们的训练数据由 **IDataView** 接口的实现表示，该实现将传入 **RetrainPipeline** 方法。带有多个转换步骤的训练管道实现了 **IEstimator<ITransformer>** 接口。我们需要对输入数据进行多个转换步骤，因为每个训练算法只能处理特定形状的数据，因此不能直接使用原始数据。构建管道后，可以通过在管道对象上调用 **Fit** 方法并将我们的 **IDataView** 实现传入其中，从管道构建模型。因此，我们的 **RetrainPipeline** 方法将类似于以下内容：

```
public static ITransformer RetrainPipeline(MLContext mlContext,
    IDataView trainData)
{
    var pipeline = BuildPipeline(mlContext);
    var model = pipeline.Fit(trainData);

    return model;
}
```

我们现在已经构建了第一个简单的 ML 模型。让我们看看还可以用 ML.NET 做什么。

## 为 ML 选择问题

以下是 ML.NET 能够处理的任务的完整列表。对于每个任务，我们将介绍其基本概述，了解如何为其构建命令，并查看此类任务可以使用的内部训练器算法。

### 二元分类

二元分类是确定数据集中的特定记录是否属于两个类别之一的过程。这是最简单的分类类型。





ML 可以做的事情，因为类别可以由二进制值（1 和 0）或布尔值（true 或 false）定义。

此算法可用于确定某人是就业还是失业、某人是否拥有房产，以及许多其他需要非此即彼决策或预测的场景。二元分类是一种监督学习。

我们之前运行 mlnet classification 命令时执行的分类任务是一个二元分类问题，因为我们只有两个情感类别：1 和 0。

可以通过运行带有适当参数的以下命令生成二元分类模型：

```
mlnet classification
```

以下命令支持的参数列表如下：

- --dataset <dataset> (必需)
  单个数据集或用于训练/测试方法的训练数据集的文件路径。

- --label-col <label-col> (必需)
  要预测的标签（目标）列的名称或从零开始的索引。

- --cache <Auto|Off|On>
  指定 [On|Off|Auto] 以打开、关闭或自动确定缓存（默认值）。[default: Auto]

- --has-header
  根据数据集文件是否包含标题行指定 [true|false]。如果未设置此标志，请使用自动检测。

- --ignore-cols <ignore-cols>
  指定给定数据集中要忽略的列。使用空格分隔的列名或从零开始的索引。

- --log-file-path <log-file-path>
  日志文件路径。

- --name <name>
  要创建的输出项目或解决方案的名称。默认值为 SampleClassification。[default: SampleClassification]

- -o, --output <output>
  生成输出的位置文件夹。默认值为当前目录。

- --test-dataset <test-dataset>
  训练/测试方法中测试数据集的文件路径。

- --train-time <train-time>
  探索最佳配置模型的最大时间（秒）。默认时间为 100 秒。[default: 100]

- -v, --verbosity <verbosity>
  输出详细程度选项：q[uiet]、m[inimal]（默认值）和 diag[nostic]。
  [default: m]

适用于二元分类的算法列表如下：

- AveragedPerceptronTrainer
- SdcaLogisticRegressionBinaryTrainer
- SdcaNonCalibratedBinaryTrainer
- SymbolicSgdLogisticRegressionBinaryTrainer
- LbfgsLogisticRegressionBinaryTrainer
- LightGbmBinaryTrainer
- FastTreeBinaryTrainer
- FastForestBinaryTrainer
- GamBinaryTrainer
- FieldAwareFactorizationMachineTrainer
- PriorTrainer
- LinearSvmTrainer

## 多类分类

多类分类在概念上与二元分类相似。然而，它通常处理包含两个以上类别的情况。这使得此类问题比二元分类问题复杂得多，因为我们的类别不再能用二进制值或布尔值表示。

此算法的用途包括任何需要确定给定记录是否属于特定类别的场景。例如，我们可以根据某人的兴趣、收入、职位和房屋所有权状态，用它来确定该人属于哪个年龄段。由于多类分类在概念上与二元分类相似，它属于监督学习类别。

多类分类模型也可以通过执行 mlnet classification 命令来创建。

此任务支持的算法如下：

- LightGbmMulticlassTrainer
- SdcaMaximumEntropyMulticlassTrainer
- SdcaNonCalibratedMulticlassTrainer
- LbfgsMaximumEntropyMulticlassTrainer
- NaiveBayesMulticlassTrainer
- OneVersusAllTrainer
- PairwiseCouplingTrainer

## 回归

回归是根据相关特征的变化来预测特定特征将如何变化的一种尝试。当我们使用回归算法训练模型时，我们试图让其得出一个数学函数，当特征值变化时，该函数能产生相当准确的结果。

回归可用于根据房屋属性和历史市场数据预测未来房价的变化。它也可用于预测股价变化。回归是一种监督学习。

可以通过执行以下命令创建回归模型：

```
mlnet regression
```

支持的参数如下：

- --dataset <dataset> (必需)
  单个数据集或用于训练/测试方法的训练数据集的文件路径。

- --label-col <label-col> (必需)
  要预测的标签（目标）列的名称或从零开始的索引。

- --cache <Auto|Off|On>
  指定 [On|Off|Auto] 以打开、关闭或自动确定缓存（默认值）。[default: Auto]

- --has-header
  根据数据集文件是否包含标题行指定 [true|false]。如果未设置此标志，请使用自动检测。

- --ignore-cols <ignore-cols>
  指定给定数据集中要忽略的列。使用空格分隔的列名或从零开始的索引。

- --log-file-path <log-file-path>
  日志文件路径。

- --name <name>
  要创建的输出项目或解决方案的名称。默认值为 SampleRegression。

- -o, --output <output>
  生成输出的位置文件夹。默认值为当前目录。

- --test-dataset <test-dataset>
  训练/测试方法中测试数据集的文件路径。

- --train-time <train-time>
  探索最佳配置模型的最大时间（秒）。默认时间为 100 秒。[default: 100]

- -v, --verbosity <verbosity>
  输出详细程度选项：q[uiet]、m[inimal]（默认值）和 diag[nostic]。[default: m]

回归任务支持以下算法：

- LbfgsPoissonRegressionTrainer
- LightGbmRegressionTrainer
- SdcaRegressionTrainer
- OlsTrainer
- OnlineGradientDescentTrainer
- FastTreeRegressionTrainer
- FastTreeTweedieTrainer
- FastForestRegressionTrainer
- GamRegressionTrainer

## 推荐

此任务的目标是根据历史数据生成推荐项目列表。例如，我们可以根据用户过去购买的产品，向用户提供产品推荐。

此类任务属于无监督学习类别，因为我们无法获得用于训练模型的确定答案。相反，由算法来建立数据中的关系。

推荐 ML 模型可以通过执行以下命令来创建：

```
mlnet recommendation
```

支持以下参数：

- --dataset <dataset> (必需)
  单个数据集或用于训练/测试方法的训练数据集的文件路径。

- --item-col <item-col> (必需)
  项目列的名称或从零开始的索引。项目会推荐给用户。

- --rating-col <rating-col> (必需)
  要预测的评级（目标）列的名称或从零开始的索引。

- --user-col <user-col> (必需)
  用户列的名称或从零开始的索引。用户接收推荐项目。

- --cache <Auto|Off|On>
  指定 [On|Off|Auto] 以打开、关闭或自动确定缓存（默认值）。[default: Auto]

- --has-header
  根据数据集文件是否包含标题行指定 [true|false]。如果未设置此标志，请使用自动检测。

- --log-file-path <log-file-path>
  日志文件路径。

- --name <name>
  要创建的项目或解决方案的名称。默认值为 SampleRecommendation。

- -o, --output <output>
  生成输出的位置文件夹。默认值为当前目录。

- --test-dataset <test-dataset>
  训练/测试方法中测试数据集的文件路径。

- --train-time <train-time>
  探索最佳配置模型的最大时间（秒）。默认时间为 100 秒。[default: 100]

- -v, --verbosity <verbosity>
  输出详细程度选项：q[uiet]、m[inimal]（默认值）和 diag[nostic]。
  [default: m]

此任务支持以下算法：
MatrixFactorizationTrainer

## 预测

预测可用于根据一些过去的数据（例如天气和股票市场价格）预测未来事件，或确定何时需要执行特定操作（例如汽车保养任务）。

分类和回归等监督学习任务可用于预测。然而，它也附带专门用于预测的算法。此外，根据所进行的预测类型，它可能属于无监督学习类别。在这种情况下，预测将基于在历史数据中发现的模式进行。

可以使用以下命令训练预测模型：

```
mlnet forecasting
```




该命令支持以下参数：

--dataset <dataset> (REQUIRED)
单个数据集或用于 train/test 方法的训练数据集的文件路径。

--horizon <horizon> (REQUIRED)
定义您希望向前预测多少个周期。horizon 的单位是时间序列频率的单位。单位基于训练数据的时间间隔，例如，forecaster 应该预测的月度、周度。

--label-col <label-col> (REQUIRED)
要预测的标签（目标）列的名称或从零开始的索引。

--time-col <time-col> (REQUIRED)
用于指定输入数据中用于构建时间序列并推断其频率的 datetime 列。

--cache <Auto|Off|On>
指定 [On|Off|Auto] 以打开、关闭或自动确定缓存（默认值）。[default: Auto]

--has-header
指定 [true|false]，具体取决于数据集文件是否包含标题行。如果未设置此标志，请使用自动检测。

--log-file-path <log-file-path>
日志文件路径。

--name <name>
要创建的输出项目或解决方案的名称。默认值为 SampleClassification。[default: SampleClassification]

-o, --output <output>
生成输出的位置文件夹。默认值为当前目录。

--test-dataset <test-dataset>
train/test 方法中测试数据集的文件路径。

--train-time <train-time>
探索具有最佳配置的模型的最大秒数。默认时间为 100 秒。[default: 100]

-v, --verbosity <verbosity>
输出详细程度选项：q[uiet]、m[inimal]（默认值）和 diag[nostic]。[default: m]

预测可以使用以下算法：
ForecastBySsa

## 图像分类

图像分类是一种多类分类，但专门用于图像。通常涉及多级处理的复杂算法（例如神经网络）用于确定特定类别中常见的颜色和像素模式。然后，它会尝试将新看到的图像归入已知类别之一。由于图像分类是一种多类分类，因此它是监督学习的一个示例。

可以使用以下命令训练图像分类模型：
mlnet image-classification

此命令使用以下参数：

--dataset <dataset> (REQUIRED)
包含所有图像的带标签子文件夹的本地文件夹路径。

--cache <Auto|Off|On>
指定 [On|Off|Auto] 以打开、关闭或自动确定缓存（默认值）。[default: Auto]

--log-file-path <log-file-path>
日志文件路径。

--name <name>
要创建的输出项目或解决方案的名称。默认值为 SampleImageClassification。

-o, --output <output>
生成输出的位置文件夹。默认值为当前目录。

--test-dataset <test-dataset>
train/test 方法中包含测试数据集的父文件夹的文件路径。

-v, --verbosity <verbosity>
输出详细程度选项：q[uiet]、m[inimal]（默认值）和 diag[nostic]。[default: m]

图像分类可以使用以下训练算法：ImageClassificationTrainer

## 聚类

聚类是根据某些共享特征将记录分组到簇中的过程。可以根据记录之间的相似性建立不同记录之间的关系。聚类在营销中特别有用，目的是了解目标受众。它是无监督学习的一个示例。

聚类不使用专用命令。可以通过创建以下通用命令来创建专用于聚类任务的 ML 模型：
mlnet train

命令的参数如下：

--training-config <training-config> (REQUIRED) 训练配置文件的路径

--log-file-path <log-file-path> 日志文件路径。

-v, --verbosity <verbosity> 输出详细程度选项：q[uiet]、m[inimal]（默认值）和 diag[nostic]。[default: m]

任务选择和其他配置在带有 mbconfig 扩展名的文件中执行，例如我们之前生成的文件。此文件的路径添加到 --training-config 参数中。

聚类 ML 模型可以使用以下训练算法：KMeansTrainer

## 异常检测

异常检测是识别数据集中看起来不协调的数据点的过程。例如，可以使用它来确定 Web 流量是否表现异常，以检测服务器上的潜在攻击。

异常检测是一项可以属于监督学习或无监督学习类别的任务。在监督学习中，训练数据中的每个项目都可以被赋予二元标签，以将其标识为异常或非异常，这使其类似于二元分类。另一方面，可以使用类似于聚类的活动将异常数据与其余数据分开，因为异常将具有独特的特征。

异常检测没有专用命令。相反，使用通用 mlnet train 命令，并将配置添加到 mbconfig 文件中。异常检测任务可以使用的训练算法如下：

RandomizedPcaTrainer

## 排名

这种 ML 任务在每条记录旁边都有一个数值排名。然后，模型的工作是找出数据中的特征组合如何决定排名。

这是一种概念上与多类分类相似的监督学习类型。但是，也存在一个主要区别。虽然多类分类中的类别是不同的，但每个排名值表示特定记录是“更好”还是“更差”于其他记录。这就是为什么为特定问题构建的模型可以用作强化学习任务的基础。

排名没有专用命令。相反，使用通用 mlnet train 命令，并将配置添加到 mbconfig 文件中。排名任务可以使用的训练算法如下：

LightGbmRankingTrainer

FastTreeRankingTrainer

## 训练和评估模型

在训练 ML 模型时，涉及的算法会尝试找出输入数据（特征）和输出数据（标签）之间的关系。然后，将使用训练数据的一个子集，通过将输入值传递给模型并检查产生的输出值来评估模型的准确性。学习过程随后会调整模型的一些内部变量，以提高下一次运行的准确性。

训练模型的时间通常越长，准确性通常越高。但是，模型在复杂现实数据中达到 100% 准确性的情况很少见。因此，存在这样的风险：如果运行模型时间过长，只会浪费时间和资源。还存在将模型针对示例数据过度拟合的风险。这种情况是指模型对特定数据集的数据拟合得相当好，但该配置不够通用。当这种情况发生时，模型会对训练数据集中的输入数据进行准确预测，但对从未见过的数据表现不佳。这就是为什么我们需要追求可容忍的准确度，而不是 100% 的准确性。这也是为什么我们需要检查其他指标，而不仅仅是准确性。

在模型训练期间和训练完成后，会显示我们可以评估的指标。可用的具体指标将取决于我们训练模型执行的任务。让我们逐一介绍。

### 二元分类指标

执行二元分类训练时会显示以下指标：

- **准确率**：指模型给出正确答案的频率。数字范围可以从 0 到 1。数字越接近 1，准确率越高。但如果数字正好为 1，则表明可能存在过拟合问题。

- **曲线下面积 (AUC)**：通过将真正率与假正率进行对比生成一条曲线。该值应尽可能接近 1，但应大于 0.5。如果该值小于 0.5，则模型无用。

- **精确率-召回率曲线下面积 (AUCPR)**：值越接近 1，表示模型返回的结果越准确，并返回了大部分正结果。此度量在高度不平衡的数据集中尤其有用。

- **F1 分数**：分数范围从 0 到 1，告诉我们分类器的精确度。分数越接近 1，分类器越好。

### 多类分类指标

多类分类有其自身的指标，与二元分类使用的指标不同。

- **微准确率**：值范围从 0 到 1。值越接近 1，效果越好。此指标优于宏准确率


- 宏观准确率：取值范围为 0 到 1。值越接近 1，效果越好。

- 对数损失：取值范围为 1 到 0。值越接近 0，效果越好。

## 对数损失降低

取值范围可从负无穷到 1。小于 0 的值表示模型表现不如随机猜测。值越接近 1，效果越好。

## 图像分类

图像分类具有以下指标：

- 对数损失：取值范围为 1 到 0。值越接近 0，效果越好。

- 每类对数损失：针对每个图像类别计算一组对数损失值。这有助于我们确定模型在识别特定图像类型方面的表现。

## 预测

预测具有以下指标：

- 平均绝对误差：该数字表示实际值与预测值之间的平均差异。数值越低，效果越好。

- 均方根误差：它与平均绝对误差类似，但基于预测值与实际值之间平方差的平方根。该指标有助于识别较大的单个误差，因为将较大的数字平方会产生较大的平均数。

## 回归和推荐

这些任务拥有相同的一组指标，我们现在来看一下：

- R-平方：取值范围为 0 到 1。值越接近 1，效果越好。但是，值为 1 可能表示模型过拟合。值为 0.5 通常是可以接受的。

- 绝对损失：值为正数。值越接近 0，效果越好。

- 平方损失：值为正数。值越接近 0，效果越好。但是，相对较大的值不一定表示存在问题。

- RMB 损失：值为正数。与任何类型的损失一样，值越接近 0，效果越好。

## 聚类指标

聚类模型的准确性可以通过查看以下指标来评估：

- 平均距离：值越接近 0，模型效果越好。值越接近 0，与数据越聚集相关。

- Davies Bouldin 指数：值越接近 0，效果越好。数据越分散，得分越好。

- 归一化互信息：值在 0 到 1 之间。值越接近 1，效果越好。

## 异常检测指标

当我们有兴趣评估异常检测算法的性能时，应查看以下指标：

- ROC 曲线下面积：取值范围为 0 到 1。值越接近 1，效果越好。但是，低于 0.5 的值表示模型无用。

- 假正计数下的检测率：取值范围为 0 到 1。值越接近 1，效果越好。这意味着检测到的假正数更少。

## 排序指标

可以通过查看以下指标来评估排序 ML 模型：

- 折扣累积增益：数值无上限。值越高，效果越好。

- 归一化折扣累积增益：数值范围可在 0 到 1 之间。值越接近 1，效果越好。

这总结了每种模型类型的主要指标。迄今为止，我们一直使用 CLI 和代码的组合来构建模型。但是，如果您是 Windows 用户，可以使用 GUI 以低代码方式构建 ML.NET 模型。接下来我们将了解这一点。

## 使用低代码模型生成器

要了解如何完全使用 GUI 构建机器学习模型，我们需要先通过 Visual Studio Installer 启用 ML.NET 工作负载，如前所述。然后，我们可以在 Visual Studio 中创建控制台应用程序项目。接着，右键单击该项目，单击“添加”选项，然后单击“机器学习模型”，如图 10.3 所示。

![](img/265a42bff2d6586a2228a1507e329219_306_0.png)

图 10.3: 将机器学习模型添加到控制台应用程序

在出现的对话框中，我们将选择机器学习模型 (ML.NET) 模板，如图 10.4 所示：

![](img/265a42bff2d6586a2228a1507e329219_307_0.png)

图 10.4: 选择 ML.NET 模板

这将带我们进入可以选择 ML 场景的屏幕，如图 10.5 所示：

![](img/265a42bff2d6586a2228a1507e329219_308_0.png)

图 10.5: ML 场景选择

然后，我们可以选择在本地或 Azure 中运行 ML 训练。某些任务仅支持一种选项，而其他任务支持两种选项。当我们选择正确的选项并单击 **下一步** 时，将进入下一屏幕，我们可以从 SQL 数据库或文件中选择数据集。加载数据集后，我们可以预览它并选择标签列，如图 10.6 所示：

## 添加数据

要构建模型，必须添加数据并选择要预测的列。如何获取示例数据集并继续？

## 输入

数据源类型
○ 文件 (.csv, .tsv, .txt)
○ SQL Server
C:\Kapil\a complete guide to implementing chap17 and dataset\Chapter 10-MachineLearning\Demo\app\labeledData.tsv [浏览...]
要预测的列 (标签): [col1 v]
高级数据选项...

## 数据预览

共 1,000 行中的 10 行，以及 2 列（包括 0 个被忽略的列），

| col1 | col2 |
|---|---|
| 我喜欢这个地方。 | 1 |
| 饼皮不好。 | 0 |
| 不好吃，口感很糟糕。 | 0 |
| 趁五月底银行假日顺道来访，根据 Rick Steves 的推荐，非常喜欢。 | 1 |
| 我吃过的最好的披萨，远胜其他。 | 1 |
| 我现在很生气，要退款。 | 0 |
| 老实说，不够新鲜。 | 0 |
| 土豆像橡胶一样，能看出是提前做好放在保温灯下的。 | 0 |
| 薯条也很棒。 | 1 |
| 一群很棒的人。 | 1 |

下一步

图 10.6: 预览数据集并选择标签列

在下一屏幕上，我们可以配置训练参数并开始训练模型。训练完成后，我们可以查看模型的准确性。我们还可以通过传递任意输入数据并检查是否返回正确答案来对其进行评估。然后，当我们对模型满意时，可以使用或部署它。如果我们不完全满意，也可以重新训练或改进模型。

幕后，此过程将创建与我们使用命令行时所见的相同类型的代码。此外，在训练运行期间，Visual Studio 中的终端将生成与 CLI 工具在命令终端中生成的相同类型的输出。两种工具都将生成可直接修改的类似代码。

## 结论

在本章中，我们介绍了任何想要在实践中应用 ML 或分析 ML 模型准确性的人都应该了解的 ML 基础知识。我们了解了 ML 可以执行的学习类型以及每种学习类型可以处理的任务类型。

我们还介绍了 ML.NET 的用法，这是一种工具，只需运行带有简单参数集的直观命令即可生成 ML 模型代码。我们学习了如何从 CLI 和可视化编辑器两个角度使用此工具。

我们了解了 ML.NET 支持的所有任务，并查看了可用于每个任务的所有算法。我们现在知道 ML.NET 开箱即用支持各种监督和无监督学习任务。虽然 ML.NET 默认不支持强化学习，但我们简要了解了如何通过编写一些额外的扩展方法或将额外功能插入生成的代码来使用 ML.NET 处理此类任务。

在即将到来的章节中，我们将了解在容器中运行 .NET 应用的过程，以便它们可以连同其执行环境一起部署到任何位置。

## 要点

- ML.NET 是一种基于 .NET 的工具，可以从 CLI 或图形用户界面构建 ML 模型。
- ML 学习活动有三种类型：监督学习、无监督学习和强化学习。ML.NET 开箱即用支持前两种。
- ML.NET 将为其构建的模型生成代码，以解决为指定数据集指定的任务。
- 模型的准确性将取决于所使用的算法和指定的输入参数，例如学习迭代次数以及如果所选算法使用神经网络，则神经网络的深度。
- ML.NET 可以评估多种算法并选择产生最佳结果的算法。





### 多项选择题

- 1. ML中可以使用哪些类型的学习？
  - a. 监督学习
  - b. 无监督学习
  - c. 强化学习
  - d. 以上都是

- 2. MLContext类在ML.NET中的作用是什么？
  - a. 它提供对大部分ML功能的访问
  - b. 它存储已加载到模型中的数据
  - c. 它存储转换后的数据
  - d. 它存储模型的评估结果

- 3. 什么是多类分类？
  - a. 预测输入对象是否具有特定属性的过程
  - b. 将输入数据分配给两个类别中的一个
  - c. 将输入数据分配给任意数量的类别中的一个
  - d. 确定特定图像是否属于特定类别

- 4. ML.NET原生不支持以下哪项任务？
  - a. 回归
  - b. 排序
  - c. 自然语言处理
  - d. 以上都受支持

### 答案

- 1. d
- 2. a
- 3. c
- 4. c

### 关键术语

- ML.NET: 基于.NET的工具，允许使用C#代码构建ML模型。

- 监督学习: 一种ML类型，其中原始输入数据与预期输出一起给出。

- 无监督学习: 一种在没有提供任何预期输入的情况下在数据中查找常见模式的ML类型。

- 强化学习: 一种通过奖励/惩罚机制鼓励模型执行特定活动的ML类型。

- 二分类: 一项确定特定记录是否属于两个类别之一的ML任务。

- 多类分类: 一项确定记录是否属于多个类别之一的ML任务。

- 回归: 从一组相关值中预测一个值的尝试。

- 聚类: 一种基于相似特征将各种记录分入不同组的无监督学习任务。

- 异常检测: 一种检测不符合既定模式的值的无监督学习任务。

- 排序: 一种基于某些示例为各种数据点分配排名的任务。

- 推荐: 一项尝试基于用户历史行为向用户推荐的ML任务。

- 预测: 一项尝试基于历史值集得出特征值的ML任务。

- 图像分类: 一种确定图像属于哪个类别的尝试，这通常与确定图像中显示的内容相同。

## 加入我们书籍的Discord空间

加入本书的Discord工作区，获取最新动态、优惠、全球技术动态、新版本发布以及与作者的会话：
https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_313_0.png)

# 第 11 章

## .NET 7上的微服务与容器化

## 简介

许多流行的Web应用程序需要处理大量数据；例如，Facebook和Twitter等应用程序在某一时刻需要处理巨大的流量。它们需要支持数百万用户同时进行实时交互，同时保持高性能。

需要处理大规模使用的Web应用程序通常构建为分布式微服务集合，而不是单体应用程序。每个微服务仅负责特定功能或一组相关功能。这样，系统的每个部分都可以独立扩展，负载可以根据需要分布在尽可能多的独立组件中。

通常，高性能应用程序使用两种不同类型的扩展：垂直扩展（纵向扩展）和水平扩展（横向扩展）。垂直扩展的过程涉及添加更多硬件资源，例如RAM和CPU，以使机器更快。这有效，但有其局限性。另一方面，水平扩展是指将负载分布在应用程序的多个实例中。通过精心实现的架构，此过程几乎没有限制。微服务的用处就体现在此。

为了使微服务更加有效，容器化应运而生。此过程允许每个应用程序与其运行时环境一起部署。应用程序将与外部世界完全隔离，除了可以有意配置的某些部分。这将确保应用程序在任何环境中行为一致，因为主机上发生的任何处理都不会对应用程序造成任何意外副作用。这还确保应用程序可以在支持特定容器化技术的任何机器上运行，无论该机器上运行什么操作系统以及安装了什么系统级依赖项。

IT行业中使用的主要容器化技术是Docker。虽然存在替代方案，但Docker是事实标准容器化技术。它还与.NET SDK很好地集成。本章将介绍这些内容。

## 结构

在本章中，我们将了解Docker容器的基础知识及其在.NET中的用法。我们将涵盖以下主题：

- Docker容器基础知识
- .NET 7的基础Docker镜像
- 使用Docker Swarm编排应用程序
- 使用Kubernetes编排应用程序

## 目标

本章结束时，您将学习如何在容器中发布.NET应用程序，以及如何通过Docker Swarm和Kubernetes编排分布式容器化应用程序。

## 先决条件

要跟随本章，您需要以下内容：

- 运行Windows、MacOS或Linux操作系统的机器
- .NET 7 SDK
- 合适的IDE或代码编辑器
- 熟悉C#基础知识

如果您尚未安装上述列出的任何依赖项，可以使用第1章：熟悉.NET 7应用程序结构中提供的设置说明，该章还回顾了C#基础知识。

## Docker容器基础知识

Docker容器可以被视为轻量级虚拟机（VM）。普通VM是运行在操作系统或物理计算机内部并共享其资源的计算机虚拟版本。它通常是一台功能齐全的计算机，只是与主机环境隔离。它将拥有功能齐全的操作系统，可通过用户界面访问，并且可以像普通计算机一样使用。

VM的这些特性使其变得笨重。尽管可以限制其可访问的硬件量，但执行最基本的操作仍然需要相当多的资源。由于需要拥有完整的操作系统，它还会占用磁盘上大量存储空间。这也使得将VM移动到不同硬件的过程有些困难且耗时。

Docker改变了这一切。Docker容器仍然是一个可以在其中运行应用程序的隔离环境，就像VM一样。但它没有完整的操作系统。通常，容器将拥有非常轻量级的操作系统版本，仅包含其运行所需的核心组件。如果需要部署到容器中的应用程序需要任何特定工具、驱动程序或实用程序，可以在将应用程序放入容器之前将这些内容添加到容器中。这样，容器的大小可能不会比在其中运行的应用程序大多少。这正是容易复制、部署和在物理机之间移动容器的原因。

## 容器和容器镜像

Docker容器是指系统中运行的活动单元。在构建和启动容器之前，必须创建容器镜像。容器镜像表示容器拥有的所有数据。但它不处于活动状态。事实上，它可以被视为可以下载和上传的文件；尽管它不完全是文件，但在概念上是相似的。构建镜像后，可以将其推送到镜像注册表，这相当于将文件上传到存储中。然后可以从注册表拉取镜像，这类似于下载文件。拉取镜像后，可以从中启动容器。

可以创建私有Docker镜像注册表来托管特定于具体系统和/或具体组织的容器镜像。默认情况下，Docker连接到公开可用的Docker Hub注册表。通常可以将其上的任何镜像拉取到运行Docker的任何机器上。Docker Hub可通过以下网址访问：

https://hub.docker.com/




## 基础镜像和图层

每个 Docker 容器镜像都是在基础镜像之上构建的。每个基础镜像很可能也基于其自身的基础镜像。唯一的例外是所谓的 scratch 镜像，它是空的。

基础镜像提供了一组可重用的依赖项。例如，如果我们想在容器中运行 .NET 应用程序，可以基于标准 .NET 基础镜像创建我们的镜像。此镜像将包含构建和运行应用程序所需的所有 SDK 组件和工具。

构建镜像时，Docker 使用所谓的 Dockerfile 脚本。Dockerfile 是包含将所有所需组件添加到镜像所需的所有命令的文件的标准名称。我们可以复制文件、构建应用程序、公开特定端口、下载、安装任何缺失的操作系统组件，等等。

通常，每次在 Dockerfile 中执行命令时，都会创建一个镜像层并在本地 Docker 实例中缓存。这使得后续构建快得多。如果命令序列未更改且这些命令的结果是确定性的，那么在需要重建镜像时，Docker 不一定会再次执行所有这些命令。相反，它只需拉取之前执行这些命令时创建的镜像层。只有在添加新命令或给定命令的目标发生更改（例如，正在构建的应用程序中有代码更改）时，才会执行后续命令。

## 网络隔离和端口映射

默认情况下，Docker 容器与同一环境中运行的任何其他应用程序完全隔离。它可以从内部 Docker 网络访问，但其他任何东西都无法与其通信。但是，容器内的应用程序可以与外部世界通信并发送请求。因此，默认情况下，Docker 容器内的应用程序可以充当客户端，但不能充当服务器。

要使 Docker 容器内的应用程序充当服务器，可以使用端口映射。要使其工作，在构建镜像时，Dockerfile 中的命令会将特定端口标记为公开。然后，将端口映射添加到启动容器的命令中。公开的容器端口映射到主机上的特定端口。这使得应用程序可以被主机连接到的网络上的任何东西访问，包括互联网。

## 文件系统隔离和绑定挂载

默认情况下，Docker 容器内的文件系统完全隔离。它可以由 Docker 以及通过执行特定 Docker 命令来访问。但是，主机上的其他任何东西都无法访问容器内的文件。

但是，有时需要在 Docker 容器和主机之间实现轻松的文件共享。以这种方式公开日志文件可能很方便。如果发生在开发环境中，实时查看容器内发生的情况会很方便。Docker 有能力将容器内部文件系统的部分映射到主机操作系统上的特定文件夹。实现此目的有多种方法，但绑定挂载可能是最流行的技术。

绑定挂载是在 Docker 容器内的特定文件或文件夹与主机上的等效文件或文件夹之间建立双向映射的过程。在主机上对映射内容进行更改会在容器内发生相同的更改。反之亦然。

现在，我们将继续进行 Docker 的安装。该过程将取决于您使用的操作系统。

## 在 Linux 上安装 Docker

Docker 最初仅为 Linux 开发，之后才在 Windows 和 Mac OS 上可用。安装它有多种方式。可以纯粹通过命令行界面完成，也可以通过完全托管的 Docker Desktop 完成。安装方式也会因所使用的具体 Linux 发行版而有所不同。

由于在 Linux 上安装 Docker 的方式因个人偏好和所使用的发行版而异，最佳做法是遵循 Linux 的官方安装说明。可以通过以下链接找到：

https://docs.docker.com/desktop/install/linux-install/

## 在 Mac 上安装 Docker

Mac 上安装 Docker 也会因特定机器使用 Intel 还是 Apple Silicon 而有所不同。最新的安装说明可以在此处找到：

https://docs.docker.com/desktop/install/mac-install/

## 在 Windows 上安装 Docker

在 Windows 上安装 Docker Desktop 需要 Hyper-V，后者仅适用于 Windows 10 或 11 的 64 位专业版、企业版和教育版。因此，在 Windows 家庭版上安装 Docker 的唯一方法是在虚拟机中进行。

Windows 的详细安装说明可通过以下链接获取：
https://docs.docker.com/desktop/install/windows-install/

一旦我们在开发机器上安装了 Docker，就可以开始研究它与 .NET 7 SDK 的集成。我们还将研究一些基本的 Docker 命令，包括在 Dockerfile 中用于构建镜像的命令和由 CLI 使用的命令。

## .NET 7 的基础 Docker 镜像

自 .NET 7 起，Docker 功能已完全集成到 SDK 中，在镜像中创建包含应用程序的 Docker 镜像的最简单方法是将其作为 Docker 镜像发布。这就是我们接下来要做的。

我们可以使用任何 .NET 应用程序类型，但将使用 ASP.NET Core Razor Pages 应用程序作为示例。我们可以通过执行以下命令创建此类应用程序：

```
dotnet new web -o BasicContainerApp
```

然后，我们可以在新创建的项目文件夹中打开终端，并执行以下命令将临时 NuGet 包添加到项目中，该包是无缝创建 Docker 镜像所必需的：

```
dotnet add package Microsoft.NET.Build.Containers
```

接下来，我们将执行以下命令来创建 Docker 镜像：

```
dotnet publish --os linux --arch x64 -c Release
-p:PublishProfile=DefaultContainer
```

--os 参数指示 Docker 配置为运行的操作系统。它与主机的操作系统不同，因为 Docker Desktop for Windows 仍可配置为运行 Linux 容器。--arch 参数指示正在使用的 CPU 架构，可以是 x64 或 arm64。这指的是主机的 CPU 架构。-c 参数指示发布的应用程序配置为 Release。-p 参数可用于向 .NET 编译器提供任何其他自定义参数。在我们的情况中，我们正在设置一个发布配置文件，允许我们自动构建镜像。

默认情况下，此过程创建的 Docker 镜像具有项目名称的小写形式和语义软件版本 1.0.0。因此，假设我们的原始项目名为 BasicContainerApp，则生成的镜像的完整名称将是 basiccontainerapp:1.0.0。

要基于此镜像启动容器，我们可以执行以下命令：

```
docker run -it --rm -p 5010:80 basiccontainerapp:1.0.0
```

docker run 是用于基于特定镜像启动 Docker 容器的命令。-it 标志表示我们正在交互模式下运行，因此控制台将在容器运行时显示来自容器内部的输出。如果我们想以分离模式运行，也可以使用 -d。--rm 标志表示容器停止后我们将删除容器及其所有关联数据。-p 属性是端口映射。第一个数字是主机上的端口。第二个数字是容器中映射到的端口。后者需要由容器公开才能使映射生效。如果使用这种特定的构建容器方式，端口 80 默认会被公开。最后，命令末尾是镜像名称，即 basiccontainerapp:1.0.0。

当我们启动容器时，控制台将开始显示应用程序的输出。因为容器内的 Web 应用程序正在监听端口 80，该端口映射到主机的端口 5010，我们可以在浏览器中输入以下 URL 来导航到应用程序：

http://localhost:5010/

但这并不是向 .NET 应用程序添加 Docker 支持的唯一方法。传统的方法是向应用程序添加 Dockerfile，并使用 Docker CLI 而不是 .NET CLI 来构建镜像。如果我们使用 Visual Studio 作为 IDE 的 Windows，则不必手动添加 Dockerfile。我们可以在从 GUI 创建应用程序项目时添加 Docker 支持。




## 使用 Docker 支持创建应用程序

在 Visual Studio 中创建新的 .NET 应用程序时，我们可以选择“启用 Docker”选项。这还会提示我们选择 Docker 操作系统，可以是 Windows 或 Linux，如图 11.11 所示：

![](img/265a42bff2d6586a2228a1507e329219_321_0.png)

图 11.11：使用 Docker 支持创建应用程序

创建应用程序项目后，名为 Dockerfile 的文件将放置在项目文件夹中。其内容将类似于以下内容：

```
FROM mcr.microsoft.com/dotnet/aspnet:7.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /src
COPY ["WindowsContainerExample/WindowsContainerExample.csproj", "WindowsContainerExample/"]
RUN dotnet restore "WindowsContainerExample/WindowsContainerExample.csproj"
COPY . .
WORKDIR "/src/WindowsContainerExample"
RUN dotnet build "WindowsContainerExample.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "WindowsContainerExample.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "WindowsContainerExample.dll"]
```

无论我们选择哪个 Docker 操作系统，此文件的内容都将相同。唯一的区别将是项目和解决方案的名称。在前面的示例中，我们假设项目名为 **WindowsContainerExample**。

除此之外，以下元素将添加到 `.csproj` 文件中：
`<DockerDefaultTargetOS>Windows</DockerDefaultTargetOS>`

此元素并非严格必要。可以在没有它的情况下构建 Docker 映像。但是，如果我们选择使用此元素，则需要将 Docker 实例设置为运行此处指定的操作系统。否则，Docker 将仅为本地 Docker 实例设置的操作系统构建映像。

Visual Studio 用户也可以将 Docker 支持添加到现有应用程序。接下来我们将查看此过程。

## 将 Docker 支持添加到现有应用程序

如果在 Visual Studio 中打开的 .NET 项目尚未具有 Docker 支持，我们可以右键单击项目并单击“Docker 支持”，如图 11.2 所示：

![](img/265a42bff2d6586a2228a1507e329219_323_0.png)

图 11.2：将 Docker 支持添加到现有应用程序

如果不使用 Visual Studio，则需要手动创建 Dockerfile。现在，我们将更仔细地检查其结构。

### Dockerfile 结构

让我们假设我们有一个名为 LinuxContainerExample 的 ASP.NET Core 应用程序项目。它具有以下内容，这些内容基于 Visual Studio 生成的内容：

```
FROM mcr.microsoft.com/dotnet/aspnet:7.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /src
COPY ["LinuxContainerExample/LinuxContainerExample.csproj",
"LinuxContainerExample/"]
RUN dotnet restore "LinuxContainerExample/LinuxContainerExample.csproj"
COPY . .
WORKDIR "/src/LinuxContainerExample"
RUN dotnet build "LinuxContainerExample.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "LinuxContainerExample.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "LinuxContainerExample.dll"]
```

让我们逐行检查它。第一行如下：

```
FROM mcr.microsoft.com/dotnet/aspnet:7.0 AS base
```

这里我们告诉 Docker 使用 mcr.microsoft.com/dotnet/aspnet:7.0 作为容器的基础映像。这是 ASP.NET Core 7 的标准运行时映像。运行时映像仅包含运行时组件，没有 SDK，因此可以用于运行应用程序，但不能用于构建它。我们将很快使用一个中间映像。接下来的几行如下：

```
WORKDIR /app
EXPOSE 80
EXPOSE 443
```

这里我们将容器文件夹结构根目录中的 app 目录设置为工作目录，并向外部公开端口：80 和 443。端口 80 是默认 HTTP 端口，而端口 443 是默认 HTTPS 端口。

在接下来的两行中，我们将官方 .NET SDK 映像设置为中间映像的基础映像，并将此映像根目录中的 src 文件夹设置为工作目录：

```
FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /src
```

然后，我们将项目文件复制到工作目录中的 LinuxContainerExample 文件夹：

```
COPY ["LinuxContainerExample/LinuxContainerExample.csproj",
"LinuxContainerExample/"]
```

COPY 命令的原始路径可以是主机上的绝对路径，也可以是相对于执行 docker build 命令的位置的路径。在我们的情况中，我们假设 docker build 命令是从项目文件夹上一级的文件夹执行的。

以下两个命令从映像中的项目还原 NuGet 依赖项，并将主机当前文件夹中的内容复制到工作目录：

```
RUN dotnet restore "LinuxContainerExample/LinuxContainerExample.csproj"
COPY . .
```

这将剩余的项目文件复制到映像中。在接下来的两个命令中，我们将映像中的项目目录设置为工作目录，并从项目编译应用程序：

```
WORKDIR "/src/LinuxContainerExample"
RUN dotnet build "LinuxContainerExample.csproj" -c Release -o /app/build
```

接下来的几行将从构建映像创建另一个中间映像，并创建可发布的可执行应用程序：

```
FROM build AS publish
RUN dotnet publish "LinuxContainerExample.csproj" -c Release -o /app/publish /p:UseAppHost=false
```

最后，我们将发布的应用程序从发布映像复制到最终映像，并通过 dotnet CLI 启动应用程序：

```
FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "LinuxContainerExample.dll"]
```

在最终映像中，只有发布的应用程序存在。我们只有 .NET 运行时和在其中运行的应用程序。带有 .NET SDK 和各种构建工件的中间映像已被丢弃。

这是 Dockerfile 的基本结构。现在，我们将了解如何从中构建映像并从映像启动容器。

## 构建和运行 Docker 容器

要构建 Docker 容器映像，我们可以执行类似于以下内容的命令：

```
docker build -t basicapp:1.0.0 .
```

docker build 是用于构建映像的基本命令。-t 参数表示映像标记。我们可以选择任何名称，只要它不是由其他人制作的现有映像已占用的名称即可。冒号后面的部分可以是任何内容，但通常用于版本号。命令的最后一部分表示主机上的工作目录。如果我们在命令语句末尾使用点，如前面的示例所示，那么我们运行命令的目录就是工作目录。这意味着当前目录是命令将查找所有必要文件的位置。

前面的示例假设我们在执行命令的目录中有 Dockerfile。但是，我们可以将 Dockerfile 放在任何位置，并通过添加 -f 或 --file 参数后跟文件路径来通过绝对路径或相对路径指向它。

在前面的示例中，我们创建了完整标记名为 basicapp:1.0.0 的映像。我们可以通过执行类似于以下内容的命令从此映像启动容器：

```
docker run -it --rm -p 5010:80 basicapp:1.0.0
```

这就结束了构建和运行单个 Docker 容器的概述。在实际场景中，我们通常需要运行多个容器作为单个分布式应用程序的一部分。我们还希望确保容器在遇到问题时可以重新启动，并可以根据需要进行扩展。这就是编排的由来。

## 使用 Docker Swarm 编排应用程序

正如名称所示，编排过程类似于让管弦乐队作为一个整体协同工作。在管弦乐队中，有许多人演奏各种各样的乐器。但他们以协调的方式共同工作，以创作一首预定义的音乐作品。

编排分布式应用程序的过程也是一样的。应用程序由单个微服务组成。但这些微服务作为一个单个分布式应用程序协同工作。编排确保应用程序内的一切都能无缝运行。被迫停止的微服务将被重新启动。如果特定微服务遇到负载增加，它将被扩展。如果特定机器上的硬件发生故障，部署在该机器上的服务将被删除并在集群中的不同机器上重新创建。

有多种方法可以编排 Docker 容器。Docker 提供的生产级编排系统称为 Docker Swarm。我们将查看


稍后我们将简要介绍。但首先，我们将看一下可以通过使用 Docker Compose 实现的更基本的编排类似功能。

## 使用 Docker Compose 进行基本编排

Docker Compose 是随 Docker 一起提供的工具。它使用 YAML 文件一起启动多个 Docker 容器。还有其他一些编排功能，例如能够按特定顺序启动容器，并预先配置单个容器，以便在因错误停止时重新启动。但这些是 Docker Compose 的局限性。

要使用 Docker Compose，我们需要创建一个 YAML 文件。按照惯例，该文件名为 docker-compose.yml。但我们可以给它任何名称。如果这样做，我们将需要在 Docker Compose 命令中显式指定它。

如果你在 Windows 机器上工作并将 Visual Studio 用作 IDE，你可以通过右键单击项目，单击“添加 | 容器编排支持”来为应用程序添加 Docker Compose 编排支持，如图 11.3 所示：

![](img/265a42bff2d6586a2228a1507e329219_327_0.png)

图 11.3: 向 .NET 应用添加 Docker Swarm 编排

这将在解决方案根目录下创建一些文件。Docker Compose 使用的主文件是 docker-compose.yml，其内容将类似于以下内容：

```
version: '3.4'

services:
linuxcontainerexample:
image: ${DOCKER_REGISTRY-}linuxcontainerexample
build:
context: .
dockerfile: LinuxContainerExample/Dockerfile
```

此文件可能包含多个服务，但在前面的示例中，它只包含一个服务。services 部分中的每个服务都有其名称。在前面的示例中，我们的服务名为 **linuxcontainerexample**。

然后，我们提供一些指令来为容器构建镜像或拉取现有镜像。在我们的示例中，我们正在从特定相对路径下的 Dockerfile 构建新镜像。image 字段允许我们设置镜像名称。我们还可以使用环境变量，例如镜像名称中的 `${DOCKER_REGISTRY-}` 值，如前面的示例所示。

现在，要启动分布式应用程序并创建所有所需的容器，我们可以在 YAML 文件所在的目录中运行以下命令：

```
docker-compose up -d
```

在此示例中，我们通过指定 -d 标志以分离模式运行所有容器。但我们也可以通过省略此标志以交互模式运行它们。要停止容器，我们可以执行以下命令：

```
docker-compose down
```

这结束了对基本 Docker Compose 编排的概述。这种编排机制非常有限，仅适用于非常基本的应用程序或临时开发环境。现在，我们将看一下更高级的 Docker Swarm 编排机制。

## 启动 Docker Swarm

与 Docker Compose 类似，Docker Swarm 也随 Docker 一起提供。但作为编排机制，它比 Docker Compose 高级得多。它适用于可扩展分布式应用程序的生产级部署，因为它能够在多台机器上运行，自动在机器之间分发容器，检测并响应硬件故障，并通过复制单个微服务来进行扩展。

Docker Swarm 是一组协调的节点集群，可以表示为物理机或虚拟机。要启动 Docker Swarm，我们需要执行以下命令，该命令将创建一个充当编排器的主节点 VM：

```
docker swarm init
```

此命令的输出将显示加入 Swarm 所需执行的命令。它特定于某个 Swarm 实例，因为需要生成唯一的加入令牌。它将类似于以下内容：

```
docker swarm join --token SWMTKN-1-bj1jtc2l4e4bq5s4q748vt6f1ryx3ghrwe2zxqlcakh7u15x-csqtvb1ydyh7nge5m9wgixu0 192.168.65.3:2377
```

如果我们需要提醒自己该命令是什么，可以在托管 Swarm 的机器上执行以下命令：

```
docker swarm join-token worker
```

一旦我们执行 `docker swarm join` 命令，就可以开始向 Swarm 添加服务。我们还可以指定要为每个服务添加多少个副本。例如，以下命令基于 `basiccontainerapp:1.0` 镜像添加三个容器副本，并将此服务命名为 `basic-service`：

```
docker service create --replicas 3 --name basic-service basiccontainerapp:1.0.0
```

如果我们想查看 Swarm 实例中存在哪些服务，可以执行以下命令：

```
docker service ls
```

此命令的输出应类似于以下内容：

| ID | 名称 | 模式 | 副本 | 镜像 | 端口 |
|---|---|---|---|---|---|
| kgd33x7zae3l | basic-service:replicated | | 3/3 | basiccontainerapp:1.0.0 | |

我们还可以通过执行以下命令删除特定服务的所有实例：

```
docker service rm basic-service
```

如果指定的服务是 Swarm 中唯一存在的服务，则 `docker service ls` 命令的输出应如下所示：

| ID | 名称 | 模式 | 副本 | 镜像 | 端口 |
|---|---|---|---|---|---|

如果我们想从 Swarm 中移除特定节点，可以执行以下命令：

```
docker swarm leave
```

如果我们想解散 Swarm，可以在主节点上执行此命令并添加 `--force` 标志。

Docker Swarm 不是在生产环境中编排 Docker 容器的唯一方式。另一个流行平台是 Kubernetes，我们将在下一节中介绍。

## 使用 Kubernetes 编排应用程序

Kubernetes 是一个流行的容器编排平台，最初由 Google 创建。它比 Docker Swarm 更适合大规模分布式应用程序。这是因为它具有许多额外功能，使该过程变得容易。例如，相关容器组可以组织到所谓的“Pod”中。另外，Helm 图表允许我们基于预定义模式快速构建分布式应用程序。

### 在 Linux 上安装 Kubernetes

在 Linux 机器上，我们可以安装 minikube 工具，它将代表 Kubernetes 服务器的开发版本。如果我们拥有 x64 CPU 架构的机器，命令将如下所示：

```
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

对于 ARM64 机器，命令将如下所示：

```
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-arm64
sudo install minikube-linux-arm64 /usr/local/bin/minikube
```

然后，我们需要安装 kubectl 工具，以便与集群交互。在 x64 机器上，下载命令将如下所示。在 AMD 机器上，我们需要将 amd64 部分替换为 amd64：

```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

然后，我们需要安装它，可以通过执行以下命令完成：

```
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

### 在 Mac 上安装 Kubernetes

Mac OS 也可以在开发环境中使用 minikube 作为 Kubernetes 服务器。对于带有 Intel CPU 芯片的 Mac，下载和安装命令将如下所示：

```
curl -Lo https://storage.googleapis.com/minikube/releases/latest/
minikube-darwin-amd64
sudo install minikube-darwin-amd64 /usr/local/bin/minikube
```

对于带有 Apple Silicon 芯片的设备，命令将如下所示：

```
curl -Lo https://storage.googleapis.com/minikube/releases/latest/
minikube-darwin-arm64
sudo install minikube-darwin-arm64 /usr/local/bin/minikube
```

然后，我们可以通过执行以下命令下载 kubectl 工具，其中路径中的 amd64 选项用于 Intel 芯片设备版本，arm64 用于 Apple Silicon 版本。

```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl"
```

接下来，我们需要执行以下命令，使 kubectl 在终端中可用：

```
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl
sudo chown root: /usr/local/bin/kubectl
```

### 在 Windows 上安装 Kubernetes

在 Windows 上，安装 Kubernetes 最简单的方式是通过 Docker Desktop。我们可以通过右键单击任务栏托盘中的 Docker Desktop 图标，选择“设置”，导航到 Kubernetes 部分，并勾选“启用 Kubernetes”选项，如图 11.4 所示：

![](img/265a42bff2d6586a2228a1507e329219_331_0.png)

图 11.4: 在 Windows 上的 Docker Desktop 中启用 Kubernetes




一旦我们保存设置，所有所需的Kubernetes组件都将被安装，包括kubectl。

## 向Kubernetes集群添加服务

一旦我们的本地Kubernetes集群安装完成，可以通过在终端中执行以下命令来验证它：

```
kubectl --help
```

如果没有错误，我们就可以开始在Kubernetes集群中部署容器。首先，我们可以通过执行kubectl create deployment命令来部署特定的Docker容器。以下示例从名为basiccontainerapp:1.0.0的Docker镜像部署一个名为basic-service的服务。

```
kubectl create deployment basic-service --image basiccontainerapp:1.0.0
```

接下来，我们可以执行以下命令来暴露服务的80端口：

```
kubectl expose deployment basic-service --type=NodePort --port=80
```

我们可以通过执行以下命令来查看任何给定服务的信息：

```
kubectl get services basic-service
```

此命令的输出应类似于以下内容：

| 名称 | 类型 | 集群IP | 外部IP | 端口 | 存在时间 |
|---|---|---|---|---|---|
| basic-service | NodePort | 10.109.141.219 | <none> | 80:31546/TCP | 50s |

为了使服务从外部可访问，我们需要将其内部暴露的端口转发到主机上的一个端口。我们可以通过执行以下命令，将服务先前暴露的80端口转发到主机的7080端口：

```
kubectl port-forward service/basic-service 7080:80
```

现在，我们可以通过在浏览器中导航到以下地址来测试我们的设置：

http://localhost:7080

如果我们想要删除Kubernetes集群，可以在Windows的Docker Desktop中取消勾选“启用Kubernetes”选项并保存设置。如果我们使用Mac或Linux，可以通过执行以下命令来停止集群中的所有服务：

```
minikube stop
```

然后我们可以执行以下命令来删除所有服务。

```
minikube delete --all
```

这结束了构建和编排Docker容器的概述。让我们总结一下我们所学到的内容。

## 结论

在本章中，我们介绍了容器化.NET应用程序的过程。我们了解到，为此目的使用的主要容器化工具是Docker，并且.NET 7 SDK内置了对它的支持。

我们学习了如何安装Docker、编写Dockerfile脚本，以及如何将.NET应用程序构建为Docker容器。我们使用各种GUI工具和命令行界面介绍了此过程。

我们还介绍了编排由容器化微服务组成的分布式应用程序的过程。我们查看了三种行业标准工具来实现此目的：Docker Compose，它允许我们一起运行容器；Docker Swarm，它允许我们缩放单个服务；以及Kubernetes，它带有许多高级编排功能。对于每种工具，我们都查看了如何在开发环境中运行它。

这结束了关于C# 11和.NET 7核心功能的图书。

## 要点总结

- Docker 是一种允许在容器中部署应用程序的技术。
- 每个容器将包括应用程序及其最基本的操作系统依赖项。
- 容器内的应用程序通常无法从外部访问，除非它有端口映射，并将其内部文件夹绑定挂载到主机上的特定文件夹。
- 容器化在分布式应用程序中特别有用，这些应用程序可以通过Docker Swarm或Kubernetes进行编排。

## 选择题

- 1. Docker容器和Docker镜像之间有什么区别？
  - a. 它们可以互换
  - b. 容器是Docker镜像的仓库
  - c. 镜像表示容器处于被动状态的数据，而容器表示正在运行的应用程序
  - d. 容器表示镜像处于被动状态的数据，而镜像表示正在运行的应用程序

- 2. 可以使用什么系统来编排Docker容器？
  - a. Docker Swarm
  - b. Kubernetes
  - c. 以上皆是
  - d. Cron

- 3. 使用容器化有哪些好处？
  - a. 在所有环境中行为一致
  - b. 将应用程序与任何潜在的意外副作用来源隔离
  - c. 应用程序易于部署和编排
  - d. 以上全部

- 4. 在Docker中使用多阶段镜像构建过程的主要好处是什么？
  - a. 将运行时与构建SDK和构建特定依赖项分开
  - b. 改善可读性
  - c. 遵循通用标准
  - d. 这样做没有实际好处

## 答案

- 1. c
- 2. c
- 3. d
- 4. a

## 关键术语

- Docker：一种允许将应用程序打包到称为容器的隔离环境中的系统。
- Docker容器镜像：一个预构建的软件片段，包含应用程序及其操作系统依赖项，可以作为容器启动。
- Docker容器：一个可执行文件，包括主应用程序和允许应用程序运行的核心操作系统组件。
- Docker镜像仓库：一种存储可拉取的Docker容器镜像的系统。
- Dockerfile：一个规定如何构建Docker镜像的文件。
- 绑定挂载：将Docker容器内的文件和文件夹映射到主机内文件和文件夹的过程。
- 编排：协调分布式应用程序的组件以作为一个单元工作的过程。
- Docker Swarm：一组协同工作作为单个集群的物理或虚拟机器，可以编排一组Docker容器。
- Kubernetes：一种重量级容器编排系统，适用于分布式应用程序的大规模生产部署。

## 加入我们图书的Discord空间

加入图书的Discord工作区，获取最新更新、优惠、全球技术动态、新版本以及与作者的会议：

https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_335_0.png)

# 索引

- 符号
- .NET 7 1
- 中央包管理器 51, 52
- CLI工具改进 48, 50
- 开发环境，设置 2
- Microsoft.Extensions 可空性 74
- MSBuild自定义类型序列化 75
- NativeAOT 50, 51
- 可观测性改进 69, 70
- 已弃用和非可空端点 75
- PatternContext约束 75
- SDK和构建工具 48
- System和Microsoft库更新 52
- .NET 7应用程序创建 10
  - 创建，通过CLI 10, 11
  - 创建，通过IDE GUI 11-13
- .NET 7项目结构类，添加 15-18
- 入口点，修改 18-20
- 接口，添加 15-18
- 概述 14
- 结构体对象，添加 14, 15
- .NET 7 SDK 3
- .NET SignalR客户端演示 224-228
- A
- Active Server Pages (ASP) 139
- 预先编译（AOT）50
- 异常检测 277
- 异常检测指标 ROC曲线下面积 280
- 检测率，在误正计数处 280
- 使用Docker Swarm编排应用程序 301
- 人工智能（AI）259
- ASP.NET Core 139
- 应用程序结构 141-143
- 基础 140, 141
- B
- 二分类 267-269
- 二分类指标 278
- 准确率 278
- 曲线下面积（AUC）278
- 精确率-召回率曲线下面积（AUCPR）278
- F1分数 278
- Blazor 89, 181
- Blazor Server 181
- Blazor WebAssembly 181
  - 在.NET MAUI上使用 89-91
- Blazor Server
  - 自定义元素 201, 202
  - 空Blazor Server模板 204
  - Razor组件生命周期 202, 203
  - 设置 200, 201
- Blazor WebAssembly
  - 预先编译（AoT）编译 193, 194
  - 使用代码隐藏方法 187-190
  - 默认Blazor WebAssembly项目模板 194
  - JavaScript互操作 190-192
  - 概述 186, 187
  - 参数，传递到Razor组件 192, 193
- Blazor WebAssembly, on ASP.NET Core
  - 表单验证 196-199
  - 托管Blazor WebAssembly，添加 195, 196
  - 托管 195
  - NavigationManager类 199, 200
- C#
  - C# 11
    - 访问修饰符 25
    - 基础 21
    - 控制流 23, 24
    - 自定义类型 24
    - 泛型特性 32
    - 内置数据类型 21-23
    - 新字符串操作 39-43
    - 序列模式匹配 35
    - 结构体自动默认值 30-32
  - 中央包管理器 51
  - 聚类 276
  - 聚类指标
    - 平均距离 280
    - Davies Bouldin指数 280
    - 归一化互信息 280
  - 代码编辑器 4
  - 代码优先方法，EF7 113
  - 数据库上下文，添加 117-120
  - 数据库创建，通过运行应用程序 125
  - 数据库创建脚本，添加 120-124
  - Entity Framework代码，添加 114
  - 实体对象，添加 114-117
  - 创建、读取、更新、删除（CRUD）操作 174





## D

- 数据库优先方法，EF7 126
- 自动生成的代码 127, 128
- 从现有数据库创建 EF7 模型 126, 127
- 开发环境，.NET 7 代码编辑器，设置 4
- 开发机器 2, 3
- IDE，设置 4
- JetBrains Rider 9, 10
- Microsoft Visual Studio 2022 7, 8
- 适用于 Mac 的 Microsoft Visual Studio 2022 8
- .NET 7 SDK 3
- 安装合适的代码编辑器 4-6
- 安装合适的 IDE 6
- Docker
  - 在 Linux 上安装 293
  - 在 Mac 上安装 293
  - 在 Windows 上安装 293, 294
- Docker Compose 302
- 使用 Docker Compose 进行编排 302, 303
- Docker 容器
  - 基础镜像和图层 292
  - 绑定挂载 293
  - 构建 300
  - 文件系统 292, 293
  - 基础 291
  - 镜像 291
  - 网络解决方案 292
  - 端口映射 292
  - 运行 301
- Dockerfile 结构 298, 299, 300
- 适用于 .NET 7 的 Docker 镜像 294, 295
- Docker 支持
  - 向现有应用程序添加 298
- 使用 Docker 创建 .NET 应用程序 296, 297
- Docker Swarm 303, 304
- 使用 Docker Swarm 编排应用程序 301

## E

- EF CLI 工具
  - 安装 112
- Entity Framework 7 105, 112, 113
  - 代码优先方法 113
  - 数据库优先方法 126
  - 提供程序 112
- Entity Framework 7 功能 128
  - 数据库优先，通过 T4 模板控制 128, 129
  - 保护键 129, 130
  - 拦截器 134-136
  - 每具体类型一张表 (TPC) 映射 130-134
- Entity Framework Core (EF Core) 105

## F

- 预测指标
  - 平均绝对误差 279
  - 均方根误差 279
- 预测模型 273-275

## G

- gRPC
  - 概述 232, 233
  - gRPC 客户端
    - 工厂和依赖注入 248-250
    - 设置 244-247
  - gRPC 数据类型
    - 使用 repeated 关键字启用集合 252
    - 类字典的 Protobuf 功能 253
    - 在 Protobuf 中使用 oneof 关键字 253
    - 概述 250, 252
    - Protobuf 枚举 252
  - gRPC 服务器
    - ASP.NET Core gRPC 项目结构 234-236
    - 数据类型 237-240
    - gRPC 调用类型 237-240
    - gRPC JSON 转码 240-243
    - 设置 234
- 保护键
  - 应用 129, 130

## I

- 图像分类 275, 276
- 图像分类指标
  - 对数损失 279
  - 每类对数损失 279
- 集成开发环境 (IDE) 4
- 拦截器 134-136

## J

- 适用于 SignalR 的 JavaScript 客户端 216, 217
  - 添加 HTML 标记 217-221
  - 在 JavaScript 中应用 SignalR 功能 221-224
- JetBrains Rider 9
- .NET 7 的 JSON 功能 55
  - JsonSerializerOptions 的默认配置 57
  - JSON 多态性 58-61
  - JSON 特定的 HTTP PATCH 57, 58
  - JsonWriterOptions 类的 MaxDepth 属性 55, 57
  - 测试 61

## K

- Kubernetes 305
  - 在 Linux 上安装 305
  - 在 Mac 上安装 306
  - 向集群添加服务 307

## L

- 长轮询 210
- 使用低代码模型生成器 281-284

## M

- 机器学习 (ML) 259
  - 强化学习 262
  - 监督学习 262
  - 无监督学习 262
- 适用于 Mac OS 和 iOS 的 MAUI 应用的限制 100, 101
- MAUI 架构模式 91
  - 模型-视图-更新 94
  - 模型-视图-视图模型 (MVVM) 91-93
  - ReactiveUI 94
  - 通过第三方框架 94
- 适用于桌面应用程序的 MAUI 95
  - 发布桌面应用程序 96, 97
  - 在调试模式下运行桌面应用程序 95, 96
  - 准备开发环境 95
- 适用于移动应用的 MAUI 97
  - 准备开发环境 98
  - 发布移动应用程序 99, 100
  - 在模拟器上运行移动应用程序 99
- Microsoft Visual Studio 2022 7
  - 适用于 Mac 8
- 最小化 API 端点 150
  - 上传文件 154, 155
- 最小化 API 参数
  - 改进 151, 152
  - 添加 Open API 元数据 151
  - 类型化结果 152-154
- ML 模型
  - 异常检测指标 280
  - 二进制分类指标 278
  - 聚类指标 280
  - 评估 278
  - 预测指标 279
  - 图像分类指标 279
  - 对数损失减少 279
  - 多类分类指标 278
  - 排名指标 280
  - 回归和推荐指标 279
  - 训练 277
- ML.NET 259
  - 基础 261, 262
  - 机器学习类型 262
  - 为 ML 选择问题 267
  - 用于创建 ML 模型 265-267
  - 使用 ML.NET 263
- ML.NET 工具
  - 安装 263
  - 在 Linux 上安装 264
  - 在 MacOS 上安装 264
  - 在 Windows 上安装 263, 264
- 模型-视图-控制器 (MVC) 157
- 模型-视图-更新 (MVU) 94
- 模型-视图-视图模型 (MVVM)
  - 91-93
- 多类分类 269, 270
- 多类分类指标
  - 对数损失 279
  - 宏观准确率 279
  - 微观准确率 278
- 多平台 UI (MAUI) 79-81
  - 创建应用程序 82-86
  - 使用 Blazor 89-91
  - 启用开发环境 81, 82
  - XAML 引用 86-89
- ASP.NET Core 上的 MVC 157-173
- MySQL 108

## N

- 规范化 110

## O

- 对象关系映射器 (ORM) 105
- .NET 7 的可观测性功能 69, 70
  - 活动监控 70
  - 枚举活动属性 71-73
  - 当前活动更改事件 71
  - 停止的活动监控 70, 71
  - UpDownCounter 指标 73, 74
- Oracle Database 107
- 编排 301
  - 使用 Docker Compose 302, 303
  - 使用 Docker Swarm 301
  - 使用 Kubernetes 305

## P

- PostgreSQL 108
- 主键 109
  - 优势 109, 110
- Protobuf
  - 作为主要消息序列化协议 233
  - 协议缓冲区 233

## R

- 排名 277
- 排名指标
  - 折扣累积增益 280
  - 归一化折扣累积增益 280
- Razor 组件示例 181
  - @code 指令 183
  - @onclick 事件处理程序 183
  - @page 指令 182
- Razor 组件 181
  - Razor 组件中的 Razor 关键字
    - @attributes 184, 185
    - @bind 185
    - @implements 183
    - @inherits 184
    - @Inject 184
    - @layout 184
    - @namespace 184
    - @preservewhitespace 184
    - @ref 185
    - @typeparam 185
    - @using 183
- Razor 页面 174
  - ASP.NET Core 上的 Razor 页面 174, 175
- ReactiveUI 模式 94
- 实时交互性 207
- 推荐 ML 模型 272, 273
- RegEx 63-65
- 回归算法 270, 271
- 回归和推荐指标
  - 绝对损失 279
  - RMS 损失 280
  - R-Squared 279
  - 平方损失 279
- 关系数据库管理系统 (RDBMS) 107
  - 外键关系 110, 111
  - MySQL 108
  - 规范化 110, 111
  - Oracle Database 107
  - PostgreSQL 108
  - 主键 109, 110
  - SQL Server 107
  - 表 108, 109
- 关系数据库基础 106
- 表述性状态转移 (REST) 143
- 请求处理中间件 155, 156

## S

- 序列模式匹配 35
  - 演示 36
  - 使用 char span 37-39
- 服务器发送事件 210
- SignalR
  - 长轮询 210
  - 概述 209
  - 服务器发送事件 210
  - WebSocket 209
- SignalR 中心
  - 在服务器上创建 210-214
  - 依赖注入 215
- 适用于 SignalR 的 JavaScript 客户端 216, 217
  - JSON 与 MessagePack 相比 216
  - 强类型中心 214, 215
- SQL Server 107
- .NET 7 的流功能 62, 63
- 结构自动默认值 30-32
- 结构化查询语言 (SQL) 107
- .NET 7 的系统和 Microsoft 库更新 52
  - 密码学改进 65, 66
  - JSON 功能 55
  - 微秒和纳秒支持 52-54
  - RegEx 改进 63-65
  - 流功能 62, 63
  - TAR API 67-69

## T

- 每具体类型一张表 (TPC) 映射 130, 131
  - 工作原理 132-134
- 每层次结构一张表 (TPH) 映射 130
- 每类型一张表 (TPT) 映射 130
- TAR 67

## U

- UpDownCounter 指标 73

## V

- 虚拟机 (VM) 291

## W

- ASP.NET Core 上的 Web API 143
  - 最小化 API 端点 150
  - 请求处理中间件 155-157
- 带控制器的 Web API 144-150
- WebSocket 209
- 众所周知的数据类型 253-255

# 实现 C# 11 和 .NET 7.0

# 描述

.NET 是一个编程平台，允许开发人员编写和运行任何类型的应用程序。虽然 .NET 平台官方支持许多编程语言，但 C# 是其主要且最流行的语言。

本书将带你了解 .NET 的基础知识，并提供构建可在多个平台上无缝运行的 .NET 原生应用程序的分步指导。随后，你将熟悉关系数据库和 Entity Framework Core 7 的基础知识，包括其代码优先、数据库优先和模型优先方法。接着，本书将向你介绍 ASP.NET Core，这是 .NET 的主要框架，专为构建 Web 应用程序而设计。你还将学习如何使用 ASP.NET Core 托管和部署 Blazor WebAssembly 应用。一个小节将帮助你设置和使用本地 SQL 服务器，在服务器客户端之间使用 SignalR 进行客户端直接通信，并在 ASP.NET Core 上启用 gRPC 通信。最后，你将掌握使用 Docker Swarm 和 Kubernetes 管理和部署应用程序的技能。

读完本书后，你将能够使用 C# 和 .NET 构建跨平台原生应用程序。

# 主要功能

- 使用 .NET MAUI (多平台应用 UI) 框架开发可扩展的原生应用程序。
- 学习如何使用 .NET Core 设置、开发和部署跨平台应用程序。
- 构建可在多个平台、设备和操作系统上无缝运行的应用程序。

# 你将学到的内容

- 熟悉 C# 的所有最新功能。
- 使用 .NET 7 的新功能，包括其 SDK 和库。
- 学习如何使用 ASP.NET Core 7 构建 Web 应用程序。
- 使用 ML.NET 构建机器学习模型。
- 学习如何更快、更安全地构建和部署分布式应用程序。

# 本书适用人群

本书面向广泛的读者群体，包括希望使用 C# 和 .NET 构建跨平台应用程序的初学者和有经验的 .NET 开发人员。

