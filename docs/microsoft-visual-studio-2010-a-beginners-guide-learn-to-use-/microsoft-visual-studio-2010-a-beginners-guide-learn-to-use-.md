# Microsoft Visual Studio 2010 初学者指南：学习使用 C#、VB.NET、ASP.NET 和 Silverlight；从零开始构建应用程序；自定义集成开发环境






![](img/57f8685d8b653269d84a489497e4dd61_1_0.png)

由互联网档案馆于 2022 年数字化，资金由 Kahle/Austin 基金会提供

## 关于作者

乔·梅奥于 1986 年开始其软件开发生涯，在 RCA Spectrum 70 大型机上工作，使用汇编语言编程，输入通过 Hollerith 卡片，输出是行式打印机，调试体验是灯光面板，您需要按按钮来加载寄存器并逐步执行命令。从那以后，Joe 曾使用过各种小型计算机、工作站和个人电脑。他使用过的操作系统包括专有系统、基于 UNIX 的系统、MS-DOS 和 Windows。除了汇编语言和几十种脚本语言外，Joe 还专业使用过 C、C++、VBA、Visual C++、Forte Tool、Java、VB.NET 和 C#。除了软件工程，他还担任过许多职位，包括团队负责人、主管、经理（甚至运营一个拥有 50 多人员的 24x7 计算机运营中心）。今天，Joe 经营自己的公司 Mayo Software，提供定制软件开发服务，专注于 Microsoft .NET 技术。他是 *LINQ 编程* (McGraw-Hill Professional, 2008) 及其他书籍的作者。Joe 也是多次 Microsoft MVP 奖的获得者。您可以在 Twitter 上关注 Joe：@JoeMayo。

## 关于技术编辑

Roy Ogborn 在其信息技术领域有趣且持续的职业生涯中几乎担任过每一种角色。他在苏联莫斯科的德士德欧洲研究公司（Texaco Europe Research, Inc.）担任系统经理和开发人员，当时正值政变未遂。回到美国后，他设计并实现了一个用于管理油气井和租赁的 GIS 系统，并架构并实现了一个企业工作流系统，用于管理从井的构思到完成的业务流程。他为丹佛的 Forest Oil 架构了一个系统，将分散的会计、租赁管理和生产跟踪系统关联起来，为高级主管的日常和战略决策提供商业智能。最近，他使用新的 Visual Studio 2010 架构版工具，为一家跨国环境工程公司架构并设计了一个基于 SharePoint、Silverlight 和 CSLA 的温室气体排放评估、预测和决策工具。Roy 是丹佛大都会地区的独立软件架构顾问，专注于利用 SharePoint 的定制解决方案。2010 年 1 月，他在丹佛 Visual Studio .NET 用户组上发表了关于面向开发人员的 SharePoint 2010 的演讲。


![](img/57f8685d8b653269d84a489497e4dd61_4_0.png)



献给我的儿子，Kamo。

## 致谢

如此规模的作品绝非单一作者的随笔，而是一支高技能专业人士团队奉献的成功结合。我谨向几位帮助本书得以完成的人表示个人感谢。

执行编辑 Jane Brownlow 帮助启动本书，并使其走上正轨。采编编辑 Meg Morin 从 Jane 手中接过重担，领导了后续工作。采编协调员 Joya Anthony 帮助保持章节流转。项目经理 Madhu Bhardwaj 和编辑主管 Patty Mon 帮助协调文稿编辑和最终排版。我真的要感谢大家的耐心和协助。McGraw-Hill 还有许多人帮助编纂本书，我感谢他们的贡献和专业精神。

Roy Ogborn 是本书的技术编辑。我认识 Roy 几年了，当他同意担任本书技术编辑时，我非常高兴。除了发现我许多错误之外，Roy 还提供了宝贵的见解，在多个方面产生了影响，他不断提出诸如初学者是否能理解某个概念、为实现目标应使用何种语言的正确应用、以及技术的哪些部分需要强调等问题。感谢 Roy 出色的技术编辑和建议。





## Introduction

Visual Studio 几年来一直是 Microsoft 软件开发的主要集成开发环境（IDE）。Visual Studio 2010（VS）是本书的主题，因此是对其前身的成熟演进，在前代产品的成功基础上不断发展。本书将向你展示如何利用 Visual Studio 2010 获得优势，提升你的技能，并帮助你在构建软件时更加高效。你将学习编写的软件是针对 .NET（读作“Dot Net”）的，这是一个用于编写不同类型应用程序的 Microsoft 平台。

正如标题所示，这是一本面向初学者的书。然而，关于谁是初学者存在许多不同的看法，因此让我们讨论一下在本书语境下初学者的含义。你可能应该从总体上了解什么是编程。最好至少编写过批处理文件、宏或脚本，指示计算机执行某些任务。初学者也可能是使用过 Cobol、Dreamweaver 或 Java 等技术编写过软件，但不熟悉 Visual Studio 的人。无论你的背景如何，本书都为使用 Visual Studio 2010 开发应用程序提供了一个循序渐进的入门途径。

本书共有 13 个章节，分为四个部分和若干附录作为参考材料。以下是各部分的概述：

Part I: Understanding Visual Studio 2010 Essentials 第 1 章首先解释了什么是 VS、它对你的好处，以及 VS 将帮助你构建哪种类型的应用程序。实操指导从安装开始，为你提供关于正在安装的内容及其在计算机上的位置的提示。第 2 章至第 4 章是对 C# 和 VB 的介绍，这是 VS 支持的两种最广泛使用的编程语言。请注意，这些章节的标题包含“Just Enough”，表明你将学习本书中所需的语言功能。随着你逐步阅读本书，你将接触到讨论的所有语言功能，并了解它们的使用方法。即使你已经知道如何编程，你可能仍然想浏览编程语言章节，因为我在其中穿插了数十条宝贵的提示，这些提示将使你在 VS 中的编码体验更加愉快。

Part II: Learning the VS 2010 Environment 大多数开发人员每天都会执行一些通用任务，包括处理项目、调试代码和操作数据。虽然第 5 章的标题是“Creating and Building Projects”，但处理项目时涉及的内容很多。请特别注意关于程序集和类库的指导，因为随着你的开发活动超越简单程序，它们往往会变得更加突出。无论你的开发理念如何，修复错误的需求一直存在，并且在未来将继续重要。第 6 章旨在帮助你使用 VS 的众多工具来查找和修复错误。你将面临的另一项常见任务是处理数据。VS 允许你创建数据库、添加表格，以及更多操作。当数据库准备就绪后，你将学习如何编写与数据库交互的代码。我选择介绍 LINQ to SQL，因为它是一种较简单的数据库技术，但又足够强大，可用于专业应用程序开发。

Part III: Building Programs with VS 2010 掌握编程语言基础并熟悉 VS 环境后，你将准备好使用 VS 构建应用程序。.NET 平台支持各种技术，本书采用前瞻性方法，选择最近引入的技术。这些章节的重点不是教你关于这些技术的所有内容（这些内容本身可以填满整本书），而是向你展示如何利用 VS 构建应用程序。你将获得基础，为构建自己的应用程序抢占先机。第 8 章和第 10 章都使用一种名为可扩展应用程序标记语言（XAML）的可扩展标记语言（XML）形式。考虑到这是一本初学者的书，我添加了几个附录来介绍 XML 和 XAML。我建议你在阅读第 8 章和第 10 章之前先阅读附录。此外，你应该先阅读第 8 章，再阅读第 10 章，因为用于处理 Windows Presentation Foundation（WPF，一种用于构建桌面应用程序的技术）的许多相同概念也适用于 Silverlight（一种用于构建 Web 应用程序的技术）。本部分的另外两个章节将向你展示如何使用 ASP.NET MVC 构建 Web 应用程序，以及如何使用 Windows Communication Foundation 创建 Web 服务。

Part IV: Enhancing the VS 2010 Experience 除了 VS 提供的所有向导、工具和编辑帮助之外，你还可以扩展 VS，使其工作得更好。第 12 章向你展示如何创建自己的项目和项目项向导、如何创建自动生成代码的代码片段，以及如何创建自动化 VS 环境的宏。如果你在 VS 中学习的宏功能不够强大，请阅读第 13 章，它向你展示如何构建 Add-In，这是一个你可以安装以向 VS 添加新功能的程序。

从安装到 IDE 的自定义，VS 是一个有用且强大的工具。我希望你喜欢这本书，并希望它能帮助你学习如何让 VS 为你工作。

# Part I

## Understanding Visual Studio 2010 Essentials

## Chapter 1

### Introducing Visual Studio 2010

### Key Skills & Concepts

- Learn What Visual Studio 2010 Can Do for You
- Install and Choose Among Installation Options
- Understand What Types of Applications You Can Build

你第一次使用 Visual Studio（VS）2010 的体验通常是安装。与大多数软件一样，VS 相当容易安装；本章描述了安装过程，并为你提供提示，帮助你了解可用选项。安装完成后，你将第一次打开 VS，并需要知道如何在 VS 环境中导航；本章将为你提供 VS 组织方式的高层视图，如何找到所需功能，以及如何使用窗口。最后，你将学习如何找到 VS 帮助你构建的不同应用程序类型。此时，你知道 VS 将帮助你构建 .NET 应用程序，但让我们先从更详细地解释 VS 能为你做什么开始。

### What Is Visual Studio 2010 About?

Visual Studio 2010（VS）是一个集成开发环境（IDE）；一个单一应用程序中的一组工具，可帮助你编写程序。如果没有 VS，你需要打开文本编辑器，编写所有代码，然后运行命令行编译器来创建可执行应用程序。文本编辑器和命令行编译器的问题在于，你会因手动流程而损失大量生产力。幸运的是，你有 VS 来自动化开发应用程序所需的许多琐碎任务。以下部分将解释 VS 能为你做什么，以及为什么 VS 关乎开发人员的生产力。

### Automatically Generated Code

VS 包含一套你可以选择的项目类型。每当你启动新项目时，VS 都会自动生成可以立即编译和运行的框架代码。每种项目类型都有你可以添加的项目项，而项目项包含框架代码。在下一章中，你将学习如何创建项目、添加项目项以及查看自动生成的代码。VS 提供许多现成的控件，这些控件包含框架代码，使你无需为重复性任务编写自己的代码。许多更复杂的控件包含向导，可帮助你自定义控件的行为，并根据你选择的向导选项生成代码。

### Rapid Coding Experience

VS 编辑器优化了你的编码体验。你的大部分代码都有颜色标记；你拥有 IntelliSense，在输入时会弹出提示；以及用于执行大量任务的键盘快捷方式。有一些重构功能，这些功能可帮助你在编码时快速改进代码的组织方式。例如，重命名重构允许你更改标识符在定义处的名称，这也会更改程序中引用该标识符的每个位置。VS 还引入了更多功能，例如调用层次结构，它让你查看代码中的调用路径；代码片段，允许你输入缩写以展开为代码模板；以及用于自动生成新代码的操作列表。

### Everything at Your Fingertips

你真的很想学习如何在 VS 环境中导航，因为有大量工具可帮助你快速创建高质量软件。你拥有装满控件的工具箱、用于处理操作系统服务和数据库的服务器资源管理器、用于处理项目的解决方案资源管理器、测试实用程序和可视化设计器。顺便说一句，还有编译器。

### Customizability and Extensibility

你可以自定义 VS 环境的许多部分，包括颜色、编辑器选项和布局。选项非常广泛，你需要知道在哪里查找才能找到它们全部。如果开箱即用的 VS 开发环境没有提供你需要的功能，你可以编写自己的宏来自动化你发现自己正在重复执行的一系列任务。对于更复杂的自定义，VS 公开了一个应用程序编程接口（API），用于创建加载项和扩展。几家第三方公司选择将其自身应用程序与 VS 集成。例如，Embarcadero 的 Delphi 语言和开发环境托管在 Visual Studio 中。VS 中丰富且可自定义的开发环境帮助你按照自己的方式工作。

在阅读本书的过程中，请牢记这些重要概念，并寻找所有将帮助你利用 VS 获得优势的提示。你使用 VS 的第一步将是安装，这将在下一节中讨论。





## 安装 Visual Studio 2010

希望前面的讨论能让你对 Visual Studio（VS）能为你做什么产生兴趣。如果你尚未安装 VS，本节将引导你完成设置过程。一路的指导将解释如何在可用选项中进行选择，以将安装定制为符合你的需求。以下步骤说明如何安装 VS：

## 系统要求

撰写本文时，Microsoft 建议你拥有 32 位 x86 或 64 位（x64）CPU，至少 1GB 内存、5400 RPM 硬盘驱动器、3GB 硬盘空间、DVD-ROM、分辨率为 1280 x 1024 的 DirectX 视频以及 1.6 GHz 处理器。推荐的操作系统包括 Windows Vista（除 Starter 版外的所有版本）、Windows XP SP2 或更高版本（除 Starter 版外的所有版本）、Windows 7（撰写本章时仅限旗舰版）、Windows 2003（SP1 或 R2 或更高版本）和 Windows 2008（SP1 或 R2 或更高版本）。请务必在线查看 Microsoft 开发者网络 (MSDN)，因为系统要求可能会随时间变化。

- 1. 当你首次将 VS DVD 放入驱动器时，将看到 Microsoft Visual Studio 2010 窗口，如图 1-1 所示。可用选项包括安装 Microsoft Visual Studio 2010 和检查服务更新。单击安装 Microsoft Visual Studio 2010。

![](img/57f8685d8b653269d84a489497e4dd61_29_0.png)

图 1-1 Microsoft Visual Studio 2010 安装窗口

![](img/57f8685d8b653269d84a489497e4dd61_30_0.png)

图 1-2 安装欢迎窗口

- 2. 接下来你将看到的窗口，即图 1-2，是欢迎窗口，标题为 Microsoft Visual Studio 2010。图 1-2 显示我正在安装旗舰版。其他版本的安装过程类似，但可用于安装的功能数量有所不同。

如果你在本页的“帮助改进安装”部分勾选该复选框，安装程序将在安装过程中收集生成的日志，并在安装完成后通过 Internet 将其发送到 Microsoft。为了帮助你决定是否勾选此框，复选框下方有一个隐私声明链接，你可以单击并阅读，以了解 Microsoft 如何处理安装信息。准备就绪后，单击“下一步”。安装组件加载完成后，你将看到图 1-3 中的许可证屏幕。

![](img/57f8685d8b653269d84a489497e4dd61_31_0.png)

图 1-3 安装许可证窗口

- 3. 在图 1-3 中，你将看到将要安装的组件。你需要阅读 VS 许可证，以确保你理解条款。许可条款可能会有所不同，具体取决于你获取的包类型以及你所在的国家或地区。阅读完许可证后，你需要勾选“我已阅读并接受许可条款”才能继续。接下来，输入随软件附带的许可证密钥并输入你的姓名。如果你通过 Microsoft 开发者网络 (MSDN) 下载了 VS，安装程序将自动填充产品密钥。单击“下一步”，你将看到自定义产品安装的选项。

- 4. 图 1-4 允许你在完整安装和自定义安装之间进行选择。如果你单击“自定义”选项，你将能够精确选择应安装哪些组件。这是一个取消勾选你永远不会使用的项目的好机会。如果这是你的第一次安装并且存储空间充足，你可能希望浏览列表并勾选所有内容，以查看有哪些可用内容。你随时可以稍后返回此安装并进行调整。

![](img/57f8685d8b653269d84a489497e4dd61_32_0.png)

图 1-4 安装自定义窗口

图 1-4 中的配置屏幕显示，你还可以更改 VS 的安装位置。请记住安装位置，因为你将前往该位置查找示例代码、常见程序集以及影响开发环境的更多项目。评估磁盘空间要求，以确保你有足够的可用存储空间。你现在已完成安装的配置选项。单击“安装”以开始安装。在安装过程中，你将看到类似于图 1-5 的屏幕，其中的小对勾标记指示哪些 VS 组件已成功安装。

![](img/57f8685d8b653269d84a489497e4dd61_33_0.png)

图 1-5 安装进度窗口

- 5. 在安装过程中，VS 安装程序将需要重新启动你的计算机，并显示图 1-6 中的重启消息。请确保关闭当前打开的任何应用程序，以免丢失工作，然后单击“立即重启”。

![](img/57f8685d8b653269d84a489497e4dd61_33_1.png)

图 1-6 安装重启窗口

![](img/57f8685d8b653269d84a489497e4dd61_34_0.png)

图 1-7 安装成功窗口

- 6. 如果安装无错误完成，你将看到成功窗口，如图 1-7 所示。如果安装过程中出现错误，此窗口将提供解决问题的指导。

你的安装现在几乎完成了。你可以单击“安装文档”按钮（如图 1-7 所示）来安装产品文档。开始安装时出现的初始安装屏幕将重新出现，如图 1-8 所示。你还应该检查服务更新；不仅是为了 VS 的更新功能，也是因为服务更新通常包含重要的安全更新。

你现在已准备好首次运行 VS。到那时，你需要执行最后一个简单的配置步骤，即选择默认环境设置，如图 1-9 所示。

![](img/57f8685d8b653269d84a489497e4dd61_35_0.png)

图 1-8 检查服务更新

![](img/57f8685d8b653269d84a489497e4dd61_35_1.png)

图 1-9 默认环境设置窗口

你为默认环境设置所做的选择很大程度上取决于你将使用哪种语言或环境来编写软件。环境设置的选择并非一成不变，如果你不喜欢这些设置，可以重置。本章后面的“设置后修改环境设置”一节解释了如何更改环境设置。本书涵盖 VB 和 C#，因此你很可能希望选择特定于你将使用的语言的设置。本书中的示例将根据主题使用 VB 或 C# 设置。设置的选择决定了 VS 将如何布局窗口以及在整个 VS IDE 中设置的默认选项。

**注意**

C# 还是 VB，我该选哪个？C# 和 VB 都是 .NET 平台上的头等语言。这些语言本身被精简为基本语法，所有附加服务都已移至所有语言共用的 .NET Framework 类库中。语言之间存在一些微小差异，但实际上，选择真正取决于个人偏好。在实践中，精通两种语言是一项优势，因为许多文章和书籍都展示了如何使用 .NET 技术，而这些技术不依赖于所使用的语言。无论内容使用哪种语言编写，你都不想错过优秀的内容。

你现在应该已经完成了带有所选配置和环境设置的良好安装。首次打开 VS 时，下一节将介绍“开始”页面的高级部分。

## 浏览 Visual Studio 2010 环境

本节对 VS 进行了高级视图，描述了首次启动 Visual Studio 2010 时可用的内容，也称为 Visual Studio 集成开发环境，通常称为 IDE，发音为逐字母念出 I-D-E。了解可用内容将帮助你更快地找到功能。此外，了解默认可用内容将帮助你区分默认功能和你正在处理的软件项目的上下文相关功能。

图 1-10 显示了 VS 首次启动时的外观。它引用了屏幕的各个部分，帮助你看到 IDE 是如何组织的。以下描述将每个功能与一个名称关联起来，以便你在本书其余部分更深入地讨论这些功能时知道在哪里查找。

以下各节将描述图 1-10 中显示的“开始”屏幕的各个部分。





![](img/57f8685d8b653269d84a489497e4dd61_37_0.png)

图 1-10 Visual Studio 2010 启动画面

## The Menu

At the very left of Figure 1-10, you’ll see the menu bar, which includes the words “File,” “Edit,” “View,” “Tools,” and so on. The menu bar is a standard part of most windows applications. Besides standard file management functionality, the File menu is where you visit to create new projects. The File menu also gives you access to recently opened files and projects.

The Edit menu has your standard cut, copy, and paste operations. It also gives you access to bookmark feature for providing easy navigation through source code.

It would be worth your effort to explore the View menu to see what is available, but if you are just learning Visual Studio and how to write software, it’s best to not click these different views just yet; we’ll explore most of those views and what they’re used for later. The View menu gives you access to all of the tool windows in VS. The View menu also has a menu item named Other Windows that includes more application windows that will come in handy as you create new software.

The Tools menu contains a grab-bag of functionality; for instance, you can attach a debugger to see your other programs run, line by line; connect to a database for data; set add-ins, macros, and more. One very important menu item on the Tools menu is Options, which exposes hundreds of settings for customizing your VS environment.

You can use the Test menu to find all of the functionality for performing unit tests to test your new software one part at a time. This is also where other editions of VS include access to other types of testing tools.

The Analyze, Architecture, and Team menus have advanced functionality for improving the performance of an application, working with application architecture, and integrating with Microsoft's Team Foundation Server.

The Windows and Help menus are similar to most other application types, where the Windows menu allows you to manipulate the VS windows and the Help menu is where you visit to find the technical documentation on VS.

## 提示

Many menu items contain shortcut keys that perform the same action as selecting the menu item. If you are curious about what shortcut keys are associated with a particular action, you can often find them by opening the menu to see if there are shortcuts associated with that action. For example, to open the Solution Explorer window and visit the View menu, the shortcut keys are CTRL+W, S.

## Toolbar

Beneath the menu in Figure 1-10, you'll find a toolbar. The toolbar contains frequently accessed functionality that is a subset of what is available via menus. The toolbars are context-sensitive, showing and hiding depending on what you are doing in VS. You can display any toolbar by selecting View | Toolbars.

You can also customize toolbars by right-clicking the toolbar of your choice, scrolling to the bottom of the list, and selecting Customize. The toolbar customization window allows you to add any feature you would like to the current toolbar.

## Work Area

In the center of Figure 1-10, you can see the Start page. This is the same area that you'll use to write code and work with visual designers. The Start page is divided into two sections: project management and information. The project management side of the page, on the left, offers a quick way to start new projects or work with a list of recently opened projects. The information side of the page, on the right, contains resources to help you get started with VS, such as links to the Microsoft Web site, walkthroughs to help you learn new features, and a tab that updates with the latest developer news from Microsoft.

## Toolbox

On the far left side of Figure 1-10 is a vertical tab, titled Toolbox, which contains a context-sensitive list of controls that can be dragged and dropped onto the current designer surface. The term “context-sensitive” means that certain items are visible or hidden, depending on where you’ve clicked last or what context you are working in, such as creating or editing a new Web page. If you’re following along, you don’t have a designer surface open right now, so the Toolbox is empty.

## Solution Explorer

The Solution Explorer window, to the right of the Start page in Figure 1-10, is where your solutions, projects, and project items will appear. This is where you can find and organize all of the files and settings that belong to a project. In Figure 1-10, the Solution Explorer is blank because there isn’t an open solution. If you close this window and need to find it again, just remember the View menu discussed earlier.

## Status Bar

At the very bottom of Figure 1-10 is the Status bar, which communicates what is happening with VS at the current time. In Figure 1-10, the Status bar displays the word “Ready” to indicate you can begin using VS at any time. As you work with VS, the Status bar changes in a context-sensitive way to give you information specific to the task you are working on. For example, the editor displays line, column, and other information pertaining to the status of the editor.

## Managing VS Windows

Looking at the VS screen in Figure 1-10, you can see how the windows in the work area— Toolbox, Start, and Solution Explorer—are decorated with various title bars. Window title bars include a set of three icons: Window Position (down arrow), Maximize/Restore Down (window), and Close (cross). Figure 1-11 shows the Solution Explorer with these three icons on its title bar at the top-right corner.

The Window Position allows you to treat the window as Dock, Float, Dock As Tabbed Document, Auto Hide, and Hide. You can expand a window to fill the entire work area or allow the window to be resized and float freely around the work area with the Maximize/Restore Down icon. In the docked position, the Maximize/Restore Down icon becomes a pin that can be used to pin the window open or allow it to slide shut. The Close icon allows you to close a window. The following sections describe how use these title icons to manipulate these windows through expanding and collapsing, docking, floating, tabbing, and closing and opening.

![](img/57f8685d8b653269d84a489497e4dd61_40_0.png)

Figure 1-11 Window title bar icons

## Expanding and Collapsing Windows

Hovering over the Toolbox tab will expand the Toolbox and display a set of three icons in the title bar of the Toolbox window: Window Position (down arrow), Hide (pin), and Close (cross). You can see what the Toolbox window looks like when expanded in Figure 1-12; the pin in the Hide icon is sideways and the vertical tab still appears in the left margin.

![](img/57f8685d8b653269d84a489497e4dd61_40_1.png)

Figure 1-12 Expanded Toolbox

If you move the caret away from the Toolbox, the Toolbox will collapse and turn back into a tab on the left side of the screen.

For any collapsed window, such as the Toolbox, you can expand that collapsed window and click the Hide (pin) icon to pin the window, which will make the window layout similar to the Solution Explorer. Figure 1-13 shows the pinned window; the pin in the Hide icon (above the Auto Hide tooltip) is vertical and you no longer see the Toolbox tab in the left margin.

Clicking the Hide icon on any expanded window will cause the window to collapse and display as a tab, similar to the Toolbox. Another way to collapse a window is by selecting the Auto Hide option on the Window Position (down arrow) menu.

## Docking Windows

The Dock option displays the window in an open docked position, similar to the Solution Explorer in Figure 1-10. You can move a docked window to any position in the work area. To move a docked window, select its title bar and drag the window out of its current position. Figure 1-14 shows VS when you're dragging a window.

![](img/57f8685d8b653269d84a489497e4dd61_41_0.png)

Figure 1-13 Pinned Toolbox

![](img/57f8685d8b653269d84a489497e4dd61_42_0.png)

Figure 1-14 Dragging a window for docking

As shown in Figure 1-14, you'll see a visual set of icons appear over the workspace, indicating the docking zones where you can move the window to. The shadow of the window will show what the new location will be whenever you drag a window into a docking zone. Dropping the window into the docking zone will move the window from its old docking zone into the new docking zone.

## Floating Windows

The Float option allows windows to appear anywhere in the VS IDE, where you can move them at will. You move a floating window by selecting the floating window's title bar and moving the caret to the new location where you want the window to be. Alternatively, you can double-click on the title bar. Figure 1-15 shows the Toolbox floating over other windows.





![](img/57f8685d8b653269d84a489497e4dd61_43_0.png)

图 1-15 浮动窗口

## 选项卡式窗口

使用“停靠为选项卡式文档”选项的一个示例是“开始”页。任何设置为“停靠为选项卡式文档”的窗口都将显示为工作区中的一个新选项卡，与所有其他设置为“停靠为选项卡式文档”的窗口一起。例如，如果将“工具箱”设置为“停靠为选项卡式文档”，它将成为与“开始”窗口同一组中的选项卡式文档，如图 1-16 所示。

> **提示**
> 以能让你最高效的方式定位窗口。在实际操作中，你可能不希望“工具箱”是一个选项卡式窗口。你将在本书后面的章节中看到示例，即从“工具箱”将项目拖放到设计器页面上，该页面也布局为选项卡式文档窗口。因此，在两个选项卡式文档窗口之间尝试拖放可能会很麻烦。在 VS 中处理窗口有多种选项，通常使用 VS 一段时间后，你会想要选择最适合你的布局。

要将窗口从选项卡式文档更改，请选择选项卡并将窗口从其他文档拖离，使其成为浮动窗口。

![](img/57f8685d8b653269d84a489497e4dd61_44_0.png)

图 1-16 选项卡式文档窗口

## 关闭和打开窗口

单击窗口标题栏上的关闭图标将关闭窗口。关闭窗口的另一种方法是从窗口位置图标菜单中选择“隐藏”选项。

重新打开窗口取决于窗口的类型：VS 窗口或项目项。如果窗口来自 VS，你可以重新访问“视图”菜单并选择需要打开的窗口。或者，你可以使用键盘快捷键打开窗口。这些窗口的快捷键显示在“视图”菜单菜单项的右侧。

其他窗口用于解决方案资源管理器中的项目项。在大多数情况下，你可以通过在解决方案资源管理器的相应项目中找到项目项并双击它来重新打开项目项。也有边缘情况，你需要在解决方案资源管理器中右键单击项目项并选择菜单项来打开项目项，但我将在本书其余部分专门讨论这些情况时加以说明。

现在你可以操作窗口，根据需要自定义 VS 环境的布局。不过，有时你会想要将布局重置为原始默认值，这将在下一部分中介绍。

## 安装后修改环境设置

修改环境设置的原因包括想要将所有内容重置为默认值、从另一位开发者导入共享设置，或在不同项目之间切换设置。本节将介绍如何修改设置并实现每个目标。

打开 VS 后，选择“工具”|“导入和导出设置”，这将启动图 1-17 所示的导入和导出设置向导。

从图 1-17 中，你可以看到导出、导入和重置设置的选项。以下各节将分别介绍这些选项。

![](img/57f8685d8b653269d84a489497e4dd61_45_0.png)

图 1-17 导入和导出设置向导

## 导出选定的环境设置

我们将从导出开始，你可能会使用导出将设置与另一位开发者共享。如果你计划对设置进行重大更改，并希望备份以便在需要时恢复到之前的设置，这也很有用。要执行导出，请从图 1-17 中选择“导出选定的环境设置”选项，然后单击“下一步”以显示图 1-18 中的“选择要导出的设置”窗口。

有一个选项树可供你选择，以确定要导出哪些设置。警告标志表示出于个人或安全原因你可能不希望导出的设置。警告设置通常与系统文件路径或 VS 外部的内容有关，你通常不会与其他人共享这些内容。

选择选项后，单击“下一步”以显示图 1-19 中的“命名设置文件”窗口。

![](img/57f8685d8b653269d84a489497e4dd61_46_0.png)

图 1-18 选择要导出的设置窗口

![](img/57f8685d8b653269d84a489497e4dd61_47_0.png)

图 1-19 命名设置文件窗口

图 1-19 中的两个文本框用于保存设置文件的文件名和路径。请注意，默认文件名包含日期，如果你需要恢复设置，这可能会很有帮助。单击“完成”，这将执行导出，并在导出操作完成后显示图 1-20 中的“完成”窗口。

单击“关闭”以关闭窗口。有了导出的设置文件，你或另一个人可以使用该文件执行导入，如下一节所述。

## 导入选定的环境设置

你会执行设置导入来恢复之前的设置、从另一个人导入设置，或更改为你正在处理的项目的特定设置。要执行导入，请打开 VS 并选择“工具”|“导入和导出设置”，这将打开图 1-17 所示的导入和导出设置向导。选择“导入选定的环境设置”选项，然后单击“下一步”以查看图 1-21 所示的“保存当前设置”窗口。

> **提示**
> 你可以在 Internet 上搜索 Visual Studio 的各种配色方案进行下载。撰写本文时，一个网站是 http://winterdom.com/2007/11//vs2008colorschemes；它提供为 Visual Studio 2008 制作的配色方案，但也可以导入到 Visual Studio 2010。

![](img/57f8685d8b653269d84a489497e4dd61_49_0.png)

图 1-21 保存当前设置窗口

“保存当前设置”窗口允许你在更改设置之前备份当前环境设置。如果你进行备份，当导入操作未按预期工作时，你将能够稍后恢复。你也可以选择不备份。单击“下一步”以查看图 1-22 中的“选择要导入的设置集合”窗口。

如图 1-22 所示，你可以导入 VS 默认设置分支下的一些预定义设置，或导入“我的设置”分支下的自定义设置。自定义设置包括当前设置以及你已保存到默认路径的任何其他设置（如图 1-19 和 1-21 所示）。可选地，你可以单击“浏览”并导航到存放设置文件的位置。选择设置文件后，单击“下一步”，这将带你进入图 1-23 所示的“选择要导入的设置”窗口。

![](img/57f8685d8b653269d84a489497e4dd61_50_0.png)

图 1-22 选择要导入的设置集合窗口

“选择要导入的设置”窗口允许你仅指定想要在环境中使用的设置。它只会更新图 1-23 中选中的设置。你的其他所有当前设置（即图 1-23 中未选中的设置）都不会更改。单击“完成”以开始导入操作。导入完成后，你将看到图 1-24 所示的“导入完成”窗口。

![](img/57f8685d8b653269d84a489497e4dd61_51_0.png)

图 1-23 选择要导入的设置窗口

你的导入现已完成，可以单击“关闭”窗口。另一个设置选项是将当前设置重置为 VS 默认选项之一，将在下一部分介绍。

## 重置所有设置

如果你想要恢复 VS 的默认设置，或在默认 VS 设置之间切换，可以重置设置。在本书中，我在 VB 和 C# 的默认设置之间切换，以确保环境设置适合我正在讨论的任何语言。要执行重置，请打开 VS 并选择“工具”|“导入和导出设置”，这将打开前面图 1-17 所示的导入和导出设置向导。

选择“重置所有设置”选项并单击“下一步”。你将看到“保存当前设置”窗口，它与图 1-21 完全相同。选择保存选项并单击“下一步”以查看图 1-25 所示的“默认设置集合”窗口。





![](img/57f8685d8b653269d84a489497e4dd61_52_0.png)

图 1-24 导入完成窗口

图 1-25 显示，您可以从一组 VS 默认设置中进行选择。这些默认设置均与您在安装过程中所选内容相同（之前在图 1-9 和图 1-22 的“默认设置”分支中显示过）。选择一个设置并单击“完成”，这将启动重置操作。重置完成后，您将看到重置完成窗口，如图 1-26 所示。重置现已完成，操作结束后，您可以单击“关闭”关闭窗口。

本章前面我们简单地讨论了项目，但随着本书的深入，我们将逐步深入探讨。下一节将进一步介绍 VS 中有哪些项目类型。

![](img/57f8685d8b653269d84a489497e4dd61_53_0.png)

图 1-25 默认设置集合窗口

## 熟悉 Visual Studio 项目类型

Visual Studio 包含大量项目类型，可让您使用预制模板轻松构建应用程序。以下讨论将展示如何查找可用的项目类型，并说明这些项目类型是什么。

要查看可用的项目，请选择“文件 | 新建 | 项目”，如图 1-27 所示。

> **注意**
> >
> > 如果您已将环境设置为 VB，您会立即注意到，选择“文件 | 新建项目”的选项仅需两个菜单项，而 C# 需要 3 个。虽然选项的具体措辞和位置不一定总是一致，但您可以依赖功能是相同的，除非我另有说明。

![](img/57f8685d8b653269d84a489497e4dd61_54_0.png)

图 1-26 重置完成窗口

除了新建项目外，图 1-27 还显示，您可以创建新的 Web 站点、仅打开文件进行编辑，或打开一个向导，从现有文件创建新项目。本书后面将介绍其中的许多选项，但让我们先看看新建项目窗口（图 1-28），它是选择“文件 | 新建 | 项目”后打开的。图 1-28 中的新建项目窗口显示，有许多项目可供选择，包括 Windows、Web、Office、SharePoint、Cloud、Reporting、Silverlight、Test、WCF 和 Workflow。其中一些项目类型未在图 1-28 中显示，但如果您向下滚动新建项目窗口中的“模板”列表，就会看到它们。图 1-28 还显示了 C# 项目的外观，但还有适用于 VS 随附的其他编程语言的类似项目，包括 VB、C++（发音为 see-plus-plus）和 F#（发音为 f-sharp）。如果您在安装过程中选择了 VB 设置

![](img/57f8685d8b653269d84a489497e4dd61_55_0.png)

图 1-27 通过“文件”菜单选择新建项目

本章前面所述，默认项目类型集将为 VB，C# 项目将列在“其他语言”分支中。以下各节将描述可用的项目类型，其中一些您将在本书后面学习如何创建。

### Windows 项目

选择 Windows 项目将显示可用于桌面应用程序的项目类型列表，包括 Windows Presentation Foundation (WPF)、Windows Forms 和控制台应用程序。控制台应用程序用于构建不需要图形用户界面（也称为 GUI，发音为 "goo-ee"）的应用程序，通常用于创建管理员可以编写脚本的实用程序，或用于为程序编写快速测试。在本书后面学习 VB 和 C# 语言时，您将使用控制台应用程序，因为这是一种无需任何干扰即可专注于语言的简单方法。Windows Forms 是一种较旧的桌面 GUI 技术。.NET 的新桌面 GUI 技术称为 WPF，将在本书后面的章节中介绍。

![](img/57f8685d8b653269d84a489497e4dd61_56_0.png)

图 1-28 新建项目窗口

其他 Windows 项目包括 Windows 服务，这些应用程序始终运行并在后台以服务形式运行，没有 GUI。类库用于存放可重用代码（通常称为中间件），控件库用于存放图形控件，这些控件可以从工具箱拖放到 VS 内的可视化设计器上。

### Web 项目

Web 项目包括 ASP.NET、服务器控件、Web 服务和动态数据。ASP.NET 项目允许您编写由 Web 服务器（例如 Internet Information Server (IIS)）托管并在 Web 浏览器中运行的应用程序。服务器控件项目使您能够构建 GUI 控件库，这些控件可以拖放到 VS 中 Web 页面的设计图面上。Web 服务是可重用组件，您可以通过 Internet 调用它们。Web 服务的一个重要特性是它们使用无处不在的协议，使任何平台的代码都能调用它们，从而促进异构计算系统之间的集成。动态数据项目提供了一种基于现有数据库架构快速构建可用 Web 站点的方法。

### Office 项目

多年来，开发人员一直在编写 Visual Basic for Applications (VBA) 程序来自动化 Microsoft Office 应用程序。Office 项目允许您使用 VB 和 C# 等语言通过 .NET 自动化 Office 应用程序。支持的 Office 应用程序包括 Excel、Word、Project、PowerPoint、Outlook、Visio 和 InfoPath。

### SharePoint 项目

SharePoint 是一种用于构建门户样式 Web 应用程序的技术。它与 Office 应用程序和工作组协作管理密切相关。要创建和运行 SharePoint 项目，用于运行 VS 的计算机需要运行 Microsoft 的服务器平台之一，例如 Server 2008。SharePoint 不能在 Windows 7、Vista 或 Windows XP 上运行。

### 数据库项目

数据库项目包括 SQL Server 项目类型，可与 SQL Server 紧密集成，用于构建在 SQL Server 内运行的 .NET 代码。例如，您可以使用 C# 或 VB 编写存储过程和函数，并在代码中享受 .NET Framework 的优势。VS 可让您轻松通过单击鼠标将代码部署到 SQL Server。

### 摘要

了解 VS 的优势后，您将了解 VS 能为您做什么，并通过自动生成代码、快速编码和可视化设计以及可扩展性来提高生产力。您应该能够安装 VS，选择专门为您想要完成的工作准备环境的选项。您获得的另一组技能是能够操作环境布局并管理环境设置，包括如果更改过多，如何将环境恢复为默认设置。在熟悉 IDE 的每个主要功能后，您可以打开 VS 并找到所需的功能。凭借对 VS 优势、正确安装以及对 VS 功能的了解，您现在已准备好开始第一个软件开发项目，您将在下一章中了解相关内容。

## 第 2 章 学习足够的 C# 或 VB.NET：基本语法

### 关键技能与概念

- 了解启动项目的基础知识
- 使用 VS 编辑器
- 代码表达式和语句

.NET 平台支持多种不同的编程语言。由于所有语言都在同一平台上运行并共享相同的类库，语言选择成为个人偏好的问题。换句话说，无论您使用何种编程语言，都可以完成相同的任务。使用 .NET，您可以选择语言，同时保留 .NET 所有功能均可用的相同优势。Visual Studio (VS) 2010 随附四种编程语言：C#、C++、F# 和 Visual Basic.NET (VB)。这些语言的发音分别为 See Sharp、See Plus Plus、Eff Sharp 和 Vee Bee。C# 和 VB 是两种最流行的 .NET 编程语言，在 VS 中获得的支持也最大。因此，本书在所有示例中同时使用 C# 和 VB。虽然您可以将其中一种语言作为最爱，但了解两种语言大有裨益。网上、杂志和书籍中大部分内容包含 C# 或 VB 的示例，有时（但不总是）两者都有。您可能不希望因为语言选择有限而错过精彩内容。

第 1 章对项目及其可用内容进行了概略介绍。了解这些概览很重要，但我相信您很渴望看到一些代码。本章将令您满意，因为您将学习如何创建项目、查看生成的代码以及学习如何自行添加代码。这是涵盖语言语法的三章中的第一章，将每种语言功能与 VS 帮助您编码的技巧相结合。您将从创建一个简单的项目开始，然后学习语言类型和语句。

### 创建精简项目

第 1 章介绍了您可以创建的项目类型。本章进一步带您实际创建一个项目。由于本章的主要重点是学习 C# 和 VB，因此项目类型将是控制台应用程序。控制台应用程序非常简单，允许您从命令提示符窗口读取和写入文本。后面的章节将向您介绍最常用的项目类型，例如 WPF 和 ASP.NET。





![](img/57f8685d8b653269d84a489497e4dd61_60_0.png)

图 2-1 新建项目窗口

要开始使用，请打开 VS 并选择 文件 | 新建 | 项目。你将看到新建项目窗口，如图 2-1 所示。你的第一个任务是将程序类型选择为控制台应用程序。然后将程序名称设置为 FirstProgram，并指定项目创建位置。新建项目窗口的其他功能包括指定 .NET Framework 版本、排序选项、图标大小选项以及搜索功能。

> **NOTE**
> 
> 选择非默认的项目位置通常很有用。默认位置是你的个人“我的文档”文件夹，输入路径较长、导航麻烦且容易出错。选择较短的路径有助于缓解这些问题。如果你正在与其他开发人员组成团队工作，使用一个所有人文件都位于同一位置的公共项目位置也很有帮助。

> **NOTE**
> 
> 在随本书提供的示例代码中，项目名为 FirstProgramCS（包含 C# 示例）和 FirstProgramVB（包含 VB 示例）。你会在随本书提供的所有代码示例中看到这种约定，即在项目名称后缀中指定语言。

如图 2-1 所示对话框顶部中央，.NET Framework 是一组类库、运行时和语言，是 VS 支持的开发平台。VS 允许你面向多个版本的 .NET Framework，包括 2.0、3.0、3.5 和 4.0 版本。VS 将针对你选择的版本编译你的代码。通常，你希望所有新项目都从最新版本 4.0 开始，因为你希望能够使用最新且最具生产力的 .NET 功能。使用早期版本的主要原因是，如果你必须处理为早期版本 .NET 编写的代码。此选择右侧的排序和搜索功能使你能够以不同方式查找项目类型，无论哪种方式对你来说最舒适。

单击确定将生成你所选编程语言的控制台应用程序项目，你可以在解决方案资源管理器中看到它，如图 2-2 所示。图 2-2 中的解决方案资源管理器包含一个解决方案，解决方案是多个项目的容器。稍后，当你组织项目以支持软件应用程序时，你将更深入地理解解决方案的作用。解决方案下方是 FirstProgram 项目。在 FirstProgram 项目中包含项目项，例如文件和设置。许多不同类型的项目项可以放入项目中，放入项目中的特定项目项取决于项目类型。例如，有些项目项是 WPF 应用程序的一部分，但不是控制台应用程序的一部分。FirstProgram 项目中特别感兴趣的是名为 Program.cs（如果使用 VB 编程则为 Module1.vb）的文件，它是一个代码文件，我们将在下一节中讨论。

![](img/57f8685d8b653269d84a489497e4dd61_61_0.png)

图 2-2 解决方案资源管理器中的控制台应用程序

## 检查代码骨架

为控制台应用程序运行新建项目向导后，你将在编辑器中看到一个名为 Program.cs（或 Module1.vb）的文件，其中包含骨架代码。VS 将为你创建的大多数项目类型使用内置模板创建骨架代码。你可以随意添加、删除或修改此代码。清单 2-1 包含骨架代码，我将在下一部分进行说明。

### 清单 2-1 控制台应用程序骨架代码

```
C#:
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    class Program
    {
        static void Main(string[] args)
        {
        }
    }
}

VB:
Module Module1
    Sub Main()
    End Sub
End Module
```

清单 2-1 中的骨架代码是创建新控制台应用程序时 VS 生成的代码。它旨在帮助你快速开始编写程序。你现在拥有一个完整的计算机程序。目前这个程序功能不多，但它实际上会运行然后自行结束。查看整个程序，你可以看到 C# 代码中有嵌套的花括号集合。VB 代码具有 Module 和 Sub 以及相应的 End 标识符，用于指示块的边界。C# 代码中的花括号总是成对出现并定义一个块。下面的解释从内到外进行，以帮助你理解这段代码的含义。

### Main 方法

C# 代码中最内层的块是 static void Main(string[] args) 定义，称为方法。VB 中的方法称为 Sub Main，用途相同。你将稍后了解，方法是将代码分组为功能逻辑块的一种方式。你可以将方法视为操作，作为方法的作者，你告诉计算机要做什么。这个特定方法的名称为 Main，称为程序的入口点，即控制台应用程序开始运行的位置。另一种思考 Main 的方式是，这是计算机首次将控制权转移给你的程序的位置。因此，你希望将代码放在 Main 内部，以使程序按你想要的方式运行。

在 C# 中，Main 必须大写。同样重要的是要记住，C# 区分大小写，这意味着 Main（大写）与 main（小写）不同。虽然如果你忘记大写，VS 会为你大写代码，但 VB 不区分大小写。大小写是一个常见的陷阱，尤其是对学习 C# 的 VB 程序员而言。

在 C# 中，方法可以返回值，例如数字、文本或其他类型的值，它们可以返回的内容类型由你在方法名称之前指定。在 VB 中，Sub（源自子程序一词的缩写关键字）不返回值，但 Function 返回值，你很快就会看到示例。由于 C# 示例中的 Main 不返回值，因此返回类型被关键字 void 替换。方法可以指定参数，用于保存调用者传递给方法的参数。在 Main 的情况下，参数是字符串数组，变量名为 args。args 参数将保存从命令行传递给此程序的所有参数。

C# Main 方法的另一部分是 static 关键字，它是一个修饰符，表示在程序生命周期内此方法只有一个实例。要理解实例，请考虑方法是对象类型的成员，对象可以是你正在编写的应用程序领域中的任何内容，例如 Customer、Account 或 Vehicle。考虑一家拥有多个客户的公司。每个客户都是一个单独的实例，这也意味着每个 Customer 实例包含属于每个实例的方法。如果 Customer 等对象具有属于每个实例的方法，则这些方法不是静态的。但是，如果 Customer 对象类型具有静态方法，那么该方法只有一个副本，由所有 Customer 对象共享。例如，如果你想为所有客户获取折扣价格，无论客户是谁，你会声明一个名为 GetCustomerDiscount 的静态方法。但是，如果你想获取属于特定客户的信息，例如地址，你会创建一个名为 GetAddress 的实例方法，该方法不会被修改为 static。

VB 使用术语 shared，其含义与 static 相同。模块本质上是共享的，所有模块方法都必须是共享的。因此，VB Main 方法是共享的。

在 C# 中，花括号定义 Main 方法的开始和结束。在 VB 中，Main 以 Sub 开始，并作用域到 End Sub。接下来，请注意 C# Main 方法被包含在一组属于名为 Program 的类的花括号内。VB Main 方法被包含在名为模块的内容中。你将在下一节了解封装类和模块。

### Program 类

方法始终位于类型声明内部。类型可以是 C# 中的类或结构，或 VB 中的类、模块或结构。术语类型对你来说可能有点陌生，但如果你将其视为包含事物的东西，可能更容易理解。方法是类型包含的事物之一。以下来自清单 2-1 的代码片段显示了包含 Main 方法的类型，在 C# 中是类，在 VB 中是模块（在此示例中）：

```
class Program
{
    // Main Method omitted for brevity
}
```

VB:

```
Module Module1
    ' Main omitted for brevity
End Module
```

你创建的大多数对象类型都将是类，如之前的 C# 示例所示。在 VB 中，你会将 Module 替换为 Class。虽然 VS 将 Module 用作新项目的默认对象类型，但这是早期 VB 版本的遗留。在实践中，你不应该使用 VB Module，而应优先使用 Class。Program 类包含 Main 方法。你可以向 Program 类或 Module1 模块添加其他方法，



在本书中你会多次看到这一点。Console应用程序将骨架代码类定义为名为 `Program`。实际上，你可以随意命名类。无论你选择什么名称，都应该与类的用途相符。例如，一个处理客户的类命名为 `Customer` 并且只包含帮助你处理客户的方法是合理的。你不会添加用于直接处理发票、产品或任何非客户相关内容的方法，因为这会使你 `Customer` 类中的代码变得混乱。类通过命名空间进行组织，这将在下一节讨论。

## FirstProgram 命名空间

命名空间有助于使你的类名唯一，因此不会产生歧义。它们就像在你的名字中加上中间名和姓氏，使你的全名更加独特。不过，命名空间名称位于类名之前，而你的中间名和姓氏则位于你的名或教名之后。命名空间还能帮助你组织代码，并帮助你在其他程序员的代码中找到所需内容。这种组织有助于构建代码库，程序员更有机会找到所需内容。.NET 平台拥有一个庞大的类库，该类库组织为命名空间和程序集；你编程越多，这会越来越清楚。主要的 .NET 命名空间是 `System`，它包含多个子命名空间。例如，猜猜在哪里可以找到用于处理数据的 .NET 类？请查看 `System.Data`。再来一个快速测试：用于处理 TCP/IP、FTP 或 HTTP 等网络协议的 .NET 类在哪里？请尝试 `System.Net`。

命名空间的另一个好处是区分不同库中同名的类。例如，如果你购买了一个包含 `Customer` 类的第三方库，会怎样？想想你会如何区分 `Customer` 类。解决方案是命名空间，因为如果每个 `Customer` 都有自己的命名空间，你可以编写按命名空间指定每个 `Customer` 的代码。始终使用命名空间被广泛认为是最佳实践。

清单 2-1 中的 `Program` 类属于 `FirstProgram` 命名空间，此处为方便起见重新列出（C#）：

```
namespace FirstProgram
{
    // Program class omitted for brevity
}
```

你可以在命名空间内放置许多类，这里的“内”是指位于命名空间的开始和结束大括号之间。

清单 2-1 C# 部分顶部的 using 指令实际上是一种快捷方式，可让你更轻松地编写代码。例如，System 命名空间包含 Console 类。如果没有 using System 指令，你将被要求编写 System.Console.WriteLine，而不是仅编写 Console.WriteLine。这是一个简短的示例，但 using 指令可以帮助清理代码并使其更易读。

VB 模块必须在全局级别声明，这意味着它不能添加到你创建的命名空间中。以下示例演示了 VB 命名空间的样子：

```
Namespace FirstProgram
    Public Class Customer
End Class
End Namespace
```

在此示例中，你可以看到 FirstProgram 命名空间包含一个 Customer 类。你接下来要处理的任务是编写代码，但在此之前，让我们先看看 VS Code 编辑器的一些功能。

## VS Code 编辑器概述

VS Code 编辑器是你进行大部分编码工作的地方。本节将指出一些你感兴趣的功能，并向你展示如何进行自定义。图 2-3 显示了带有清单 2-1 C# 部分中 Console 应用程序骨架代码的编辑器。

![](img/57f8685d8b653269d84a489497e4dd61_66_0.png)

图 2-3 VS Code 编辑器

以下各节将探讨 Code 编辑器的各种元素，从类和成员定位器开始。

## 类和成员定位器

编辑器顶部的两个下拉列表（类定位器和成员定位器）用于导航代码。如果文件中有多个类，你可以使用左侧的类定位器下拉列表选择要查找的类，编辑器将跳转到该类声明的第一行。在实践中，我通常只在一个文件中放置一个类，因此类定位器不受太多关注。但是，你会使用 VS 向导自动生成代码并将许多类放在同一文件中，如果你想查找特定类并了解自动生成的代码在做什么，类定位器非常有用。右上角的成员定位器下拉列表包含类定位器中所选类的方法和其他成员列表。迄今为止我们讨论过的唯一类成员是方法，但还有更多，如你在即将到来的章节中将了解到的。选择一个成员会导致编辑器跳转到该类成员的第一行。每当你发现自己在大型文件中滚动时，请记住成员定位器将帮助你快速找到所需内容。

编辑器左侧的垂直栏称为指示器边距，你将在那里看到书签和调试断点等功能的图标。下一节讨论书签。

## 书签

图 2-3 显示了程序类所在行的书签。书签允许你在处理多个文档或同一文档中的多个位置时快速导航代码，无需手动导航。表 2-1 列出了书签的键盘命令。

| 按键代码 | 含义 |
|---|---|
| CTRL+B, T | 切换书签开启或关闭 |
| CTRL+B, N | 移动到下一个书签 |
| CTRL+B, P | 移动到上一个书签 |
| CTRL+B, C | 清除所有书签 |
| CTRL+W, B | 打开书签窗口 |

表 2-1 书签快捷键

![](img/57f8685d8b653269d84a489497e4dd61_68_0.png)

图 2-4 书签窗口

表 2-1 中的一项，CTRL+W, B 打开图 2-4 所示的书签窗口，允许你在整个应用程序中管理书签。

书签有一个工具栏，即编辑器窗口处于活动状态时 VS 中出现的同一工具栏。工具栏上的操作包括表 2-1 中的项目，以及在文件夹之间移动的功能。

在书签列表中，你可以勾选以使书签处于活动或非活动状态。当书签处于非活动状态时，上一个和下一个导航不会停在书签处。你可以双击名称来更改书签的名称。文件位置和行号告诉你书签的位置。

## 设置编辑器选项

编辑器非常可配置，可用选项比许多人想象的要多。你可以通过选择“工具 | 选项”来查看可用选项，如图 2-5 所示的选项窗口。如图所示，选择“环境 | 字体和颜色”允许你更改 VS 的外观。就我们当前讨论的编辑器而言，这是你可以自定义编辑器中代码元素着色的位置。

### 提示

如果你想共享自定义编辑器设置，可以使用在第 1 章中了解到的“导入和导出设置向导”。在选项窗口中，“字体和颜色”下方还有一个“导入和导出设置”分支。

大多数编辑器自定义都在选项窗口的特定于语言的分支中。图 2-6 显示了 C# 程序员可用的选项。

![](img/57f8685d8b653269d84a489497e4dd61_69_0.png)

图 2-5 选项窗口

![](img/57f8685d8b653269d84a489497e4dd61_69_1.png)

图 2-6 C# 代码编辑器选项

图 2-6 中的选项窗口打开到“文本编辑器, C#, 格式化新行”。如你所见，甚至有关于编辑器如何自动格式化新行以及大括号出现位置的非常详细的设置。如果代码格式不符合你的要求，请访问此页面将选项设置为你喜欢的样式。

## 使用代码片段节省时间

学习代码片段很重要，因为它们可以节省你的时间。代码片段是一组按键，构成一段代码的模板。代码片段的代码通常是常规编程中常见的内容。你将在本章中看到许多常见的语句和代码块，其中许多都有相关的代码片段。此语句向你展示了使用代码片段的机制，你将在本章余下部分看到更多示例。

要使用代码片段，开始输入代码片段前缀，直到代码片段缩写出现在 IntelliSense 完成列表中，按两次 TAB 键，并在通过每个字段制表符时填写代码片段表单。完成后按 ENTER 键。

既然你已经了解了命名空间，我将向你展示命名空间代码片段。首先，打开任何代码文件，单击开始在文件中所有代码块之外的部分输入内容，例如在任何 using 语句下方但高于任何现有命名空间语句处。输入字母 n，观察完成列表直接跳转到命名空间元素。输入字母 a，你将在完成列表中只看到命名空间，如图 2-7 所示。

### 注意

图 2-7 中的 CTRL+ALT+SPACE 按键在 IntelliSense 的“先使用”和“标准”模式之间切换。在标准模式下（显示 CTRL+ALT+SPACE），键入字符会自动选择关键字。但是，存在你尝试输入尚不存在的单词且 IntelliSense 过于激进（添加选定的完成列表项，而不是你输入的内容）的情况。在这些情况下，你可以按 CTRL+ALT+SPACE 键切换到“先使用”模式，你输入的内容将被选中。你仍然可以在“先使用”模式下使用键盘上的向下箭头键来选择完成列表中高亮显示的术语。

![](img/57f8685d8b653269d84a489497e4dd61_70_0.png)

图 2-7 使用代码片段





![](img/57f8685d8b653269d84a489497e4dd61_71_0.png)

图 2-8 填充代码片段模板

你可以通过完成列表中的撕纸图标来识别代码片段。此时，你可以按 TAB 键来完成命名空间关键字。然后再次按 TAB 键以生成一个模板，你可以在其中填写高亮显示的字段。图 2-8 显示了通过键入 n 并按 TAB、TAB 来创建命名空间代码片段的结果。

如图 2-8 所示，你会在高亮显示的表单字段中键入命名空间名称，以替换占位符文本 MyNamespace。对于包含更多字段的模板，你会按 TAB 键在字段之间移动。对于图 2-8 中所示的命名空间，模板中只有一个字段需要完成。

VB 提供了几种添加代码片段的方式：通过键入前缀或通过选择列表。要了解 VB 代码片段的工作原理，请将光标放置在 Module1 模块内，位于 End Main 下方（不在 Main 块内）。键入 Su 并按 TAB，你会发现 VS 创建了一个 Sub（方法）以及一个包含用于填写 Sub 代码片段字段的模板。

添加 VB 代码片段的另一种方式是键入 ? 并按 TAB。你将收到一个选择列表，如图 2-9 所示。你可以浏览此选择列表来找到所需的代码片段，这些代码片段按文件夹分类。VB 自带的内置代码片段比 C# 多得多。

既然你已经知道如何使用代码片段，让我们继续了解 C# 和 VB 中可用的不同类型的语句，以及代码片段如何与这些语句协同工作。

![](img/57f8685d8b653269d84a489497e4dd61_71_1.png)

图 2-9 VB 代码片段选择列表

## 编写表达式和语句

使用 C# 和 VB 可以编写多种类型的语句，包括赋值、方法调用、分支和循环。我们将首先查看原始类型，例如整数和字符串，然后我将展示如何通过编程赋值来构建表达式和设置值。接着，你将学习分支语句，例如 C# 中的 if 和 switch 或 VB 中的 case 语句。最后，你将学习各种循环，例如 for 和 while。我用通用术语描述这些语言特性，因为它们在 C# 和 VB 之间有所不同，但你将了解这些概念基本相同。

在编写任何代码之前，你应该了解 IntelliSense 的工作原理；它是一个重要的生产力工具，可减少常见编码场景中的按键次数。

### 让 IntelliSense 为你工作

之前，你已经了解了代码片段的工作原理。代码片段使用 IntelliSense 来显示完成列表。IntelliSense 集成到 VS 编辑器中，允许你使用最少的按键次数来完成语句。以下演练将向你展示如何使用 IntelliSense，我们将在 Main 方法中添加以下行。暂时不要键入任何内容；只需跟随操作，了解 IntelliSense 的工作原理：

```
C#:
Console.WriteLine("Hello from Visual Studio 2010");
```

```
VB:
Console.WriteLine("Hello from Visual Studio 2010!")
```

以下步骤展示了 VS 如何帮助你节省按键：

- 1. 在 `Main` 方法的大括号内，键入 `c`，你会看到 IntelliSense 窗口出现，其中列出了所有以 `c` 开头的可用标识符。此列表称为完成列表。
- 2. 键入 `o`，你会发现完成列表筛选掉了所有不以 `co` 开头的标识符。
- 3. 键入 `n`，你会发现唯一可用的标识符是 `Console`。这就是我们想要的，你只需键入三个字符即可到达。
- 4. 此时，大多数人会按 ENTER 或 TAB 键让 VS 完成键入 Console，但这实际上是浪费按键。

你知道 Console 和 WriteLine 之间有一个点运算符，所以请继续键入句点字符，这会导致 VS 在编辑器中显示“Console.”，并显示一个新的完成列表，其中包含你现在可以选择的 Console 类成员。

**注意** 我承认，我花了几段话试图向你解释如何节省一次按键，但这不是你从解释中应该得到的唯一东西。真正的价值在于，你知道有很多这样的详细选项可用于提高你的生产力。每次你利用新的 VS 选项，你都会稍微提高你的生产力水平。

- 5. 现在键入 write，你会发现 Write 和 WriteLine 都出现在完成列表中。现在键入字母 I，你会发现 WriteLine 是完成列表中剩下的唯一选项。

**注意** 如果你键入过几次 WriteLine，你会发现完成列表在键入几个字符后会直接跳转到 WriteLine，而不仅仅是 Write。这是因为 IntelliSense 会记住你最常用的标识符，并优先从列表中选择它们。如果你继续键入，IntelliSense 将突出显示与之完全匹配的标识符。请注意图 2-10 中的选中选项；IntelliSense 预先选择最近使用的成员，表明此行为默认处于开启状态。

- 6. 再节省一次按键，按 ( 键让 VS 完成 WriteLine 方法名。
- 7. 此时，你可以完成语句的键入，得到如下所示的 Main 方法：

```
C#:
static void Main(string[] args)
{
    Console.WriteLine("Hello from Visual Studio 2010!");
}

VB:
Sub Main()
    Console.WriteLine("Hello from Visual Studio 2010!")
End Sub
```

如果你是 C# 开发人员并想要更改 IntelliSense 选项，请打开工具 | 选项并选择 文本编辑器 | C# | IntelliSense，你将看到图 2-10 中的 IntelliSense 选项。此选项对 VB 不可用。

![](img/57f8685d8b653269d84a489497e4dd61_74_0.png)

图 2-10 IntelliSense 选项

请注意，有一个标题为“Committed by typing the following characters”的文本框，其中包含一组字符，这些字符会导致 VS 键入完成列表中所选标识符的其余部分以及你键入的字符。回顾步骤 4，这就是你知道句点会提交当前选择的方式。

你现在有一个能够运行的程序；它可以向控制台打印一条消息。下一节将解释如何运行此程序。

## 运行程序

在 VS 中，你可以调试或不调试地运行程序。调试是查找代码中错误的过程。如果调试运行，你将能够设置断点并逐行执行代码，如第 6 章所述。不调试运行允许你运行应用程序，避开可能已设置的任何断点。

要不调试运行，请选择 调试 | 启动但不调试 或按 CTRL+F5。这将运行命令提示符窗口，你将在屏幕上看到“Hello from Visual Studio 2010!”或你要求计算机写入的任何内容。命令提示符窗口将保持打开，直到你按 ENTER 或关闭窗口。

要调试运行，请选择 调试 | 启动调试 或按 F5。由于目前应用程序的编码方式，命令提示符窗口会快速运行并关闭；你可能眨眼就错过了。为防止这种情况，你可以在 Console.WriteLine 下方添加一个 Console.ReadKey 语句，这将保持窗口打开，直到你按下任意键。以下是更新后的 Main 方法：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("Hello from Visual Studio 2010!");
    Console.ReadKey();
}
```

```vb
Sub Main()
    Console.WriteLine("Hello from Visual Studio 2010!")
    Console.ReadKey()
End Sub
```

按 F5 将在命令提示符窗口中显示“Hello from Visual Studio 2010!”，与不调试运行时一样。

要了解为什么有两个选项，请考虑仅运行程序与调试之间的区别。如果你运行程序，你希望它保持打开直到你关闭它。但是，如果你正在调试程序，你很可能已设置断点，并在调试时逐行执行代码。当调试会话结束时，你希望程序关闭，以便你可以立即重新开始编码。

既然你知道如何向 Main 方法添加代码并运行它，你可以开始研究算法的构建块，从下一节开始。

## 原始类型和表达式

你编写的任何代码的基本元素都将包括原始类型和表达式，如以下各节所述。

### 原始类型

你可以在程序中定义类型为原始类型之一的变量。变量可以保存你可以读取、操作和写入的值。有不同类型的变量，类型指定变量可以持有的数据类型。在 .NET 中，有原始类型（又称内置类型）和自定义类型。自定义类型是你自己创建且特定于你正在编写的程序的类型。例如，如果你正在编写一个用于管理业务客户的程序，那么你会创建一个可用作保存客户类型变量类型的类型。你将



| VB | C# | .NET | Description |
|---|---|---|---|
| Byte | byte | Byte | 8 位无符号整数 |
| SByte | sbyte | SByte | 8 位有符号整数 |
| Short | short | Int16 | 16 位有符号整数 |
| UShort | ushort | UInt16 | 16 位无符号整数 |
| Integer | int | Int32 | 32 位有符号整数 |
| UInteger | uint | UInt32 | 32 位无符号整数 |
| Long | long | Int64 | 64 位有符号整数 |
| ULong | ulong | UInt64 | 64 位无符号整数 |
| Single | float | Single | 32 位浮点数 |
| Double | double | Double | 64 位浮点数 |
| Boolean | bool | Boolean | true 或 false |
| Char | char | Char | 16 位 Unicode 字符 |
| Decimal | decimal | Decimal | 96 位十进制数（用于货币） |
| String | string | String | Unicode 字符串 |

### 表 2-2 基元类型

稍后将学习如何创建自定义类型。首先，你需要了解基元类型。基元类型是编程语言的一部分，并内置于 .NET 中。基元类型是你在 .NET 中可以使用的最基本的数据类型，它不能被分解为更小的部分。相比之下，自定义类型可以由一个或多个基元类型组成，例如 Customer 类型会包含名称、地址以及可能更多属于基元类型的数据。表 2-2 列出了基元类型及其描述。

查看表 2-2 时，请记住 C# 区分大小写，所有基元类型均为小写。你还可以看到第三列是 .NET 类型。偶尔，你会看到使用 .NET 类型的代码，它是 C# 和 VB 语言特定类型的别名。以下示例展示了如何在 C# 和 VB 中声明 32 位有符号整数，以及 .NET 类型：

```
C#:
int age1;
Int32 age2;
```

```
VB:
Dim age1 as Integer
Dim age2 as Int32
```

与表 2-2 一致，C# 使用 int，VB 使用 Integer 作为 32 位有符号整数的本机类型定义。此外，你会看到在 C# 和 VB 中都使用 .NET 类型 Int32 定义了 age。请注意，.NET 类型在两种语言中是相同的。事实上，.NET 类型在运行于 .NET 上的每种语言中始终相同。每种语言都有针对 .NET 类型的语法，每种语言特定类型都被认为是 .NET 类型的别名。

## 表达式

在代码中执行计算时，将通过表达式来完成，表达式是变量、运算符（例如加法或乘法）或对其他类成员的引用的组合。以下是一个执行数学计算并将结果赋给整数变量的表达式示例：

```
C#:
int result = 3 + 5 * 7;
```

```
VB:
Dim result As Int32 = 3 + 5 * 7
```

本示例中名为 result 的变量是 C# 类型 int 或 VB 类型 Int32，如表 2-2 所示。变量可以随意命名；本示例中我选择了 result 这个词。VB 示例中新变量 result 的类型是 Int32，它是一种基元 .NET 类型。你也可以使用 VB 关键字 Integer，它是 Int32 的别名。表达式是 3 + 5 * 7，其中包含运算符 +（加法）和 *（乘法），程序运行时会对其进行计算并赋值给 result。result 的值将为 38，因为表达式使用标准代数优先级。在前面的示例中，先计算 5 * 7，乘法具有优先级，然后将该结果加上 3。

可以使用括号修改运算顺序。以下示例先将 3 加到 5，然后再乘以 7：

```
C#:
int differentResult = (3 + 5) * 7;
```

```
VB:
Dim differentResult As Int32 = (3 + 5) * 7
```

由于括号分组，该语句执行后 differentResult 的值将为 56。

## 三元运算符和即时 If 运算符

C# 三元运算符和 VB 即时 If 运算符允许你测试条件，并根据条件为 true 还是 false 返回不同的值。清单 2-2 展示了三元运算符和即时 If 运算符的工作原理。

### 清单 2-2 三元运算符示例

```
C#:
int bankAccount = 0;
string accountString = bankAccount == 0 ? "checking" : "savings";

VB:
Dim accountString As String =
IIf(bankAccount = 0, "checking", "savings")
```

该运算符的条件部分会在程序运行时（通常称为“运行时”）计算 bankAccount 是否等于 0。只要条件为 true，就会返回第一个表达式，即 C# 中问号后面或 VB 中逗号后面的表达式，本例中为“checking”。否则，如果条件计算结果为 false，则返回第二个表达式，即 C# 中冒号后面或 VB 中第二个逗号后面的表达式。返回的值（本例中为字符串“checking”或“savings”）将赋给已声明的 accountString 变量。

> **注意**
> 
> 在早期版本的 VB 编程语言中，跨行语句必须在行尾放置下划线。在最新版本的 VB 中，行续行符是可选的。如果你以前编写过 VB 代码，缺少的语句续行下划线可能会引起你的注意，但现在这样做完全合法。

## 枚举

枚举允许你指定一组在代码中易于读取的值。我将使用的示例是创建一个枚举，列出银行账户类型，例如支票账户、储蓄账户和贷款。要创建枚举，请右键单击项目，选择“添加 | 新建项 | 代码文件”，将文件命名为 BankAccounts.cs（或 BankAccounts.vb），你将得到一个空白文件。在清单 2-3 中输入枚举。

### 清单 2-3 枚举示例

```
C#:
public enum BankAccount
{
    Checking,
    Saving,
    Loan
}

VB:
Enum BankAccount
    Checking
    Saving
    Loan
End Enum
```

清单 2-4 展示了如何使用 BankAccount 枚举：

### 清单 2-4 使用枚举

```
C#:
BankAccount accountType = BankAccount.Checking;

string message =
    accountType == BankAccount.Checking ?
    "Bank Account is Checking" :
    "Bank Account is Saving";

VB:
Dim accountType As BankAccount = BankAccount.Checking

Dim message =
    IIf(accountType = BankAccount.Checking,
    "Bank Account is Checking",
    "Bank Account is Saving")
```

accountType 枚举变量是 BankAccount 类型，并初始化为 BankAccount 的 Checking 成员的值。下一条语句使用三元运算符检查 accountType 的值，判断其是否为 Checking。如果是，message 将赋值为第一个字符串。否则，message 将赋值为第二个字符串。当然，我们知道它是第一个字符串，因为示例非常简单，你可以看出它就是这么编写的。

## 分支语句

分支语句允许你根据条件从多条路径中选择一条。例如，考虑根据客户是否为首选客户来给予折扣的情况。条件是客户是否为首选客户，路径是给予折扣或收取全价。两种主要的分支语句是 if 和 switch（VB 中为 Select Case）。以下部分展示了如何使用 if 和 switch 语句对逻辑进行分支。

### 表达式

if 语句允许仅在指定条件在运行时计算结果为 true 时执行操作。以下示例使用 >（大于）运算符，如果变量 result 的内容大于 48，则将语句打印到控制台：

```
C#:
if (result > 48)
{
    Console.WriteLine("result is > 48");
}
```

```
VB:
If result > 48 Then
    Console.WriteLine("Result is > 48")
End If
```

如果条件计算结果为 true，且 if 之后只有一条语句要执行，则 C# 的花括号是可选的；但如果要在条件为 true 时执行两条或多条语句（也称为“执行”），则需要花括号。条件必须计算结果为布尔值 true 或 false。此外，你可以添加一个 else 子句，在 if 条件为 false 时执行。子句只是另一种说法，表示某项是另一条语句的一部分。else 关键字不用作语句



if (true)
{
}

**图 2-11** C# if 语句代码片段模板

其本身，因此我们称其为子句，因为它可以是 *if* 语句的一部分。*else* 子句的示例如下所示：

```
C#:
if (result > 48)
{
    Console.WriteLine("result is > 48");
}
else
{
    Console.WriteLine("result is <= 48");
}
```

```
VB:
If result > 48 Then
    Console.WriteLine("Result is > 48")
Else
    Console.WriteLine("Result is <= 48")
End If
```

如前面的示例所示，如果 *result* 不大于 48，那么它必须小于或等于 48。

## if 和 else 代码片段

*if* 代码片段为你创建一个用于构建 *if* 语句的模板。要使用 *if* 代码片段，请键入 *if* 并按 TAB、TAB；你将看到 C# 的图 2-11 中的模板或 VB 的图 2-12 中的模板。

```
If True Then
End If
```

**图 2-12** VB if 语句代码片段模板

如图 2-11 所示，模板会将你带到一个高亮字段，用于指定 if 语句的条件。对于 C#，键入要计算的条件并按 ENTER；代码片段会通过将光标放置在 if 语句块内来完成。对于 VB，只需将光标放置在你想要开始键入的位置即可。

在 C# 中，else 语句代码片段与 if 类似：键入 else 并按 TAB、TAB——else 模板会出现，光标位于 else 块之间。VB 没有 else 代码片段；只需在 If 的最后一条语句和 End If 之间键入 Else 即可。

## Switch/Select 语句

switch 语句（VB 中为 Select Case 语句）告诉计算机评估一个或多个条件并适当分支。下面是一个示例，它将根据 name 变量的值执行不同的操作：

```
C#:

var name = "Megan";
switch (name)
{
    case "Joe":
        Console.WriteLine("Name is Joe");
        break;
    case "Megan":
        Console.WriteLine("Name is Megan");
        break;
    default:
        Console.WriteLine("Unknown Name");
        break;
}
```

```
VB:

Dim name As String = "Megan"
Select Case name
    Case "Joe"
        Console.WriteLine("Name is Joe")
    Case "Megan"
        Console.WriteLine("Name is Megan")
    Case Else
        Console.WriteLine("Unknown name")
End Select
```

在 C# 示例中，你可以看到 switch 关键字，括号中是要评估的值。要执行的代码将基于哪个 case 语句与 switch 值匹配。default case 在没有匹配时执行。break 关键字

```
switch (switch_on)
{
    default:
}
```

**图 2-13** switch 代码片段模板

是必需的。当程序执行 break 语句时，它将停止执行 switch 语句，并开始执行 switch 语句最后一个右花括号之后的下一条语句。

对于 VB 示例，Select Case 语句使用 name 作为条件，并根据哪个 case 匹配 name 来执行代码。如果没有其他 case 匹配，则会运行 Case Else 代码块。

### Switch 语句代码片段

switch 语句代码片段有两种场景：最小 switch 语句和带有 enum case 的扩展 switch。首先，尝试键入 sw 并按 TAB、TAB 来使用最小 switch 语句，结果如图 2-13 所示。

你将用要在 switch 语句中使用的值替换图 2-13 中的 switch_on。按 ENTER 后，你将看到代码片段扩展为带有 default case 的 switch 语句，如下所示：

```
switch (name)
{
    default:
    break;
}
```

VB Select 语句的工作方式与 C# switch 类似；键入 Se 并按 TAB、TAB；你将看到图 2-14 中所示的 VB 模板。

```
Select Case VariableName
    Case 1
Case 2
Case Else
```

**图 2-14** Select Case 代码片段模板

在 C# 中，你通常只需添加所需的 case 语句。但是，switch 代码片段有一个特殊功能，使使用 enum 更加高效，它会为每个 enum 值自动创建一个 case。在以下示例中，我们使用来自清单 2-3 的枚举类型 BankAccount 的 accountType 变量。要了解 switch 语句如何与 enum 配合使用，请键入 sw 并按 TAB、TAB；你将看到带有高亮条件字段的 switch 模板。在字段中键入 accountType 并按 ENTER。switch 代码片段将自动为 BankAccount 枚举的每个成员生成 case，如下所示：

```
switch (accountType)
{
    case BankAccount.Checking:
        break;
    case BankAccount.Saving:
        break;
    case BankAccount.Loan:
        break;
    default:
        break;
}
```

enum 作为一种便捷方式，易于阅读，并最大限度地减少使用字符串时可能出现的拼写错误。既然你了解了分支语句的工作原理，让我们继续学习循环。

## 循环

你可以执行四种不同类型的循环：for、for each、while 和 do。以下部分解释了循环的工作原理。

### For 循环

For 循环允许你指定执行语句块的次数。下面是一个示例：

```
C#:
for (int i = 0; i < 3; i++)
{
    Console.WriteLine("i = " + i);
}
```

```
VB:
For I As Integer = 0 To 2
    Console.WriteLine("i = " & i)
Next
```

```
for (int i = 0; i < 3; i++)
{
    ...WriteLine("i = " + i);
}
```

**图 2-15** C# for 循环代码片段模板

在前面的 C# 循环中，i 是 int 类型的变量，只要 i 小于 3，循环就会继续执行，并且每次循环执行后 i 都会加 1。条件 i < 3 在循环执行前进行评估，如果条件评估为 false，则循环不会执行。

VB For 循环将 i 初始化为整数，从 0 到 2（包含 0 和 2）迭代（重复）三次。

### for 循环代码片段

要使用 C# for 循环代码片段，请键入 fo 并按 TAB、TAB；你将看到图 2-15 中的代码片段模板。

### 注意

前面代码示例中的 + 和 & 运算符执行字符串连接。虽然 'i' 是整数，但在连接之前它会被转换为字符串。

相同的按键序列 (fo, TAB, TAB) 也适用于 VB For 循环代码片段，只不过你将看到图 2-16 中的代码片段模板。

C# for 循环代码片段模板与之前的模板不同，因为你需要填写两个字段。首先，为你的索引器命名，默认值为 i，然后按 TAB，这会将焦点移动到循环大小字段，其中包含 Length 作为占位符。如果你喜欢变量名 i（这是一个公认的约定），只需按 TAB 键并设置循环长度即可。你最终会得到一个 for 循环，光标位于块内。

### For Each 循环

For Each 循环允许你对数组或集合中的每个值执行一段代码。数组将对象作为列表存储在内存中。集合比数组更复杂

```
For Index As Integer = 1 To 10
Next
```

**图 2-16** VB For 循环代码片段模板

并以不同形式在内存中保存对象，这些形式可以是 Stack、List、Queue 等。下面是一个在字符串数组上循环的示例：

```
C#:
string[] people = { "Megan", "Joe", "Silvia" };
foreach (var person in people)
{
    Console.WriteLine(person);
}
```

```
VB:
Dim people = {"Megan", "Joe", "Silvia"}
For Each person As String In people
    Console.WriteLine(person)
Next
```

在此示例中，people 是一个包含三个特定文本字符串的字符串数组。循环块将执行三次，每次针对数组中的一个项目。每次循环迭代都会将当前名称分配给 person。

### For Each 循环代码片段

要在 C# 中使用 for each 代码片段添加代码，请键入 foreach 并按 TAB、TAB，这将生成图 2-17 中所示的代码片段模板。

for each 循环代码片段为你提供三个需要完成的字段。var 是一个隐式类型说明符，允许你避免指定项目的类型；编译器会为你推断，从而节省一些按键。item 字段将是集合元素类型。你可以保持 var 不变，也可以提供显式类型，在此示例中为 string。你可以通过 Tab 键在字段之间切换，为需要迭代的项目和集合添加有意义的标识符。

要执行 VB For Each 代码片段，请键入 ?, TAB, C, ENTER, C, ENTER, f, ENTER，你将看到图 2-18 中所示的 For Each 循环模板。

```
foreach (var item in collection)
{
}
```




图 2-18 VB For Each 循环代码片段模板

## While 循环

只要指定条件为真，while 循环就会允许一段代码执行。下面是一个倒计数字的示例：

### C#:

```
int count = 3;
while (count > 0)
{
    Console.WriteLine("count: " + count);
    count--;
}
```

### VB:

```
Dim count As Integer = 3
While count > 0
    Console.WriteLine("count: " & count)
    count -= 1
End While
```

只要 count 大于 0，while 循环就会继续执行。由于 count 初始为 3，并且每次循环递减 1，其值将从 3 变为 2，再变为 1，之后循环将不再执行。请注意不要创建无限循环。

## while 循环代码片段

要创建 while 循环代码片段，输入 wh 并按 TAB、TAB；你将在图 2-19 (C#) 或图 2-20 (VB) 中看到代码片段模板。

对于 C#，填写条件并按 ENTER 会将插入符放置在 while 循环块内。

```
while (true)
{
}
```

图 2-19 C# while 循环代码片段模板

```
while True
End While
```

图 2-20 VB while 循环代码片段模板

## Do 循环

如果你希望循环中的代码至少执行一次，可以使用 do 循环。下面是一个演示简单菜单并获取用户输入的示例：

### C#:

```
string response = "";
do
{
 Console.Write("Press 'Q' and Enter to break: ");
 response = Console.ReadLine();
} while (response != "Q");
```

### VB:

```
Do
 Console.Write("Press Q and Enter to break: ")
 response = Console.ReadLine()
Loop While response <> "Q"
```

在此示例中，你将始终看到提示 "Press 'Q' and Enter to break:"。Console.ReadLine 读取用户输入，其类型为字符串。如果输入是仅包含大写 Q 的字符串，则循环将结束。

VB 还有另一种使用 Until 关键字的循环变体，如下所示：

```
Do
 Console.Write("Press Q and Enter to break: ")
 response = Console.ReadLine()
Loop Until response = "Q"
```

在此代码中，你可以看到 Until 条件会在条件不为真时继续循环，这与 Do Loop While 相反。

## Do 循环代码片段

要使用 do 循环代码片段，输入 do 并按 TAB、TAB；你将看到图 2-21 所示的 do 循环模板。

```
do
{
}
while (true);
```

图 2-21 C# do 循环代码片段模板

```
Do
Loop While True
```

图 2-22 VB do 循环 while 代码片段模板

在 do 循环中填写条件并按 ENTER，将插入符放置在 do 循环块中。

对于 VB Do 代码片段，输入 ? .TAB、C、ENTER、C、ENTER，并使用箭头键选择所需的 Do 循环变体。图 2-22 显示了 Do Loop While 模板的示例。

## 摘要

在构建 .NET 应用程序时，使用语言是一项核心技能。.NET 中最常用的两种语言是 C# 和 VB，因此本章专门介绍这两种语言。你学习了类型、表达式、语句、代码块、条件和分支。此外，你还学习了 VS 用于编写代码的一些基本功能，例如代码编辑器、书签、Intellisense 和代码片段。

第 3 章将带你进入语言学习的下一步，教授有关类以及你可以作为类的一部分编写的各种成员的知识。

## 第 3 章

### 学习足够的 C# 和 VB.NET：类型和成员

## 关键技能与概念

- 创建类
- 编写方法
- 编写字段和属性

类型是类、模块、枚举等的统称。本章将专门讨论类类型，它允许你创建自己的自定义类型。当你学习类成员时，你还将看到类的价值。你将看到字段、方法和属性类成员的使用方式。我们将从学习如何创建和使用类开始。

## 创建类

此前，你学习过原始类型，它们内置于语言中并是底层 .NET 类型的别名。你也可以通过类创建自己的类型，并可对其实例化以创建对象。以下部分将介绍如何创建类，然后从中实例化对象。

## 类语法

要创建新的自定义类定义，右键单击项目，选择“添加 | 类”，为本示例将类命名为 Employee，并键入 C# 的文件扩展名 .cs 或 VB 的文件扩展名 .vb；然后单击“添加”（如果你不输入，VS 会为你添加此文件扩展名）。你将看到与清单 3-1 相同代码的文件。

```
Listing 3-1 A new Employee class

C#:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    public class Employee
    {
        public string FirstName;
    }
}
VB:
Public Class Employee
Public FirstName As String
End Class
```

C# 的 Employee 类与你在前一章中创建的 Program 类几乎相同，只是此处的类名为 Employee。在 VB 中，你之前只创建过模块，Employee 类是本书中的第一个类。你可以向类添加成员，这些成员可以是事件、字段、方法和属性。清单 3-1 显示了一个字段 FirstName 的示例，你将在本章后面的部分中学习事件、方法和属性。字段是类中保存特定于该类的信息的变量。

清单 3-2 展示了如何实例化 Employee 类型（即你的新自定义类型）的对象并使用它。你会将此代码放在 Main 或另一个方法中。你将在后面的“编写方法”部分了解更多有关方法的信息。

### 清单 3-2 使用类的代码

```
C#:
Employee emp = new Employee();
emp.FirstName = "Joe";
```

```
VB:
Dim emp As New Employee
emp.FirstName = "Joe"
```

在清单 3-2 中，你可以看到 emp 是一个声明为 Employee 类型的变量。C# 的 new Employee() 或 VB 的 New Employee 子句创建 Employee 的新实例，你可以看到此新实例正被赋值给 emp。通过该新实例，通过 emp 变量，你可以访问 Employee 对象，包括其实例成员。在清单 3-2 中，该 Employee 实例的 FirstName 字段被赋予字符串值“Joe”。这里你可以看到对象可以包含数据。

现在你可以定义新类、从该类创建实例并使用它，下一节将向你展示类的另一个特性，即继承。

## 类继承

一个类可以通过称为继承的特性重用另一个类的成员。从编程术语来看，我们说子类可以派生自父类，并且子类将继承父类允许继承的成员（例如字段和方法）。以下示例将创建一个从 Employee 类派生的 Cashier 类。要创建此类，右键单击项目，选择“添加 | 类”，并将类命名为 Cashier。清单 3-3 显示了用于实现继承的新类和修改内容。

### 清单 3-3 类继承

```
C#:
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    public class Cashier : Employee
    {
    }
}

VB:
Public Class Cashier
    Inherits Employee
End Class
```

C# 中的继承关系由 Cashier 标识符后的冒号指示，后跟要派生的类 Employee。在 VB 中，你在新行上编写关键字 Inherits，后跟要派生的类。本质上，这意味着 Cashier 具有与 Employee 相同的所有成员。清单 3-4 演示了继承的好处。

### 清单 3-4 使用继承的代码

```
C#:
Cashier cashir = new Cashier();
cashir.FirstName = "May";

VB:
Dim cashir As New Cashier
cashir.FirstName = "May"
```

根据清单 3-4，Cashier 没有名为 FirstName 的字段。但是，Employee 确实有一个 FirstName 字段，并且 Cashier 派生自 Employee。由于继承，Cashier 自动继承 FirstName，清单 3-4 中的代码完全合法。继承可以被视为一种专业化，在此示例中，Cashier 是一种专门的 Employee。要利用这种专业化，你可以向新的 Cashier 类添加一个名为 "assignedCashRegister" 的新字段，这样 Cashier 类不仅拥有 Employee 的字段和方法，还能保存特定收银机名称或编号的值。Employee 类的实例将无法包含此信息。.NET Framework 广泛使用继承来为你提供可重用的类库。

### 提示

你通常可以使用“是一个”短语来描述从子类开始的继承类之间的关系。例如，你可以说“Cashier 是一个 Employee”。如果你将此短语技巧应用于软件设计，并且句子在逻辑上听起来正确，那么你很可能正确地使用了继承。

## 类代码片段

C# 有类代码片段，但 VB 没有。在使用类代码片段之前，右键单击项目，选择“添加 | 新建项 | 代码文件”，并将文件命名为 Manager。你现在将有一个空白文件可用。要使用类代码片段，输入 cl 并按 TAB、TAB；你将在图 3-1 中看到代码片段模板。

![](img/57f8685d8b653269d84a489497e4dd61_94_0.png)

图 3-1 C# 类代码片段模板





在字段中输入类名并按 ENTER。光标将定位到类块内部。既然你已经知道如何创建类，那么你需要知道如何添加成员，从方法开始。

## 编写方法

你可以将算法划分为称为方法的代码块。在不同的编程语言中，方法被称为函数、过程或子程序。除非需要更具体，否则我将使用“方法”作为通用术语。你在编写 Console.WriteLine 时已经使用过方法，其中 WriteLine 是 Console 类的一个方法。方法包含一个或多个语句。创建方法的原因包括能够模块化你的代码、将复杂操作隔离在一个位置，或将可在多个位置重复使用的常见操作分组。以下部分将向你展示如何声明和使用方法。

## 声明和使用方法

首先，我将向你展示一个非常简单的方法，以便你可以看到语法并理解程序流程。清单 3-5 将把第 2 章中讨论的 Main 方法中的 Console.WriteLine 语句移动到一个新的包含方法中，然后向 Main 方法添加一个调用新方法的语句。

### 清单 3-5 声明和调用方法

```
C# (Program.cs)
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    class Program
    {
        static void Main(string[] args)
        {
            MessagePrinter msgPrint = new MessagePrinter();
            msgPrint.PrintMessageInstance();
        }
    }
}
```

### C#: (MessagePrinter.cs)

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    class MessagePrinter
    {
        public static void PrintMessageStatic()
        {
            Console.WriteLine("Hello from a static method.");
        }

        public void PrintMessageInstance()
        {
            Console.WriteLine("Hello from an instance method.");
        }
    }
}
```

### VB (Module1.vb):

```
Module Module1
    Sub Main()
        MessagePrinter.PrintMessageShared()

        Dim msgPrinter As New MessagePrinter()
        msgPrinter.PrintMessageInstance()
    End Sub
End Module
```

### VB (MessagePrinter.vb)

```
Public Class MessagePrinter
    Public Shared Sub PrintMessageShared()
        Console.WriteLine("Hello from a shared method.")
    End Sub

    Public Sub PrintMessageInstance()
        Console.WriteLine("Hello from an instance method.")
    End Sub
End Class
```

清单 3-5 包含两种类型的方法：静态方法和实例方法。在 VB 中，共享方法与静态方法相同。你可以通过以下方式判断每个方法的类型：静态方法具有 static 修饰符（VB 中为 shared），而实例方法没有 static（或 VB 中的 shared）修饰符。首先，让我们来看看静态（共享）方法声明，然后你将看到如何调用它。

静态（VB 中为共享）方法 PrintMessageStatic（VB 中为 PrintMessageShared）具有一个 public 访问修饰符，这意味着任何使用包含类 MessagePrinter 的其他代码都将能够看到该方法。如果你未包含 public 访问修饰符，该方法将自动默认为 private，只有驻留在 MessagePrinter 类内部的其他代码才能使用该方法。

PrintMessageStatic 具有一个 void 关键字，这意味着该方法不返回值。在 VB 中，你通过将方法设为 Sub 来指示该方法不返回值，如清单 3-5 所示。稍后，你将学习如何创建一个向调用该方法的调用代码返回值的方法。附加到 PrintMessageStatic（VB 中为 PrintMessageShared）的空参数列表意味着该方法没有任何参数。参数允许调用者向方法传递信息；我们将很快讨论这个主题。

在方法块中，你可以看到有一个 Console.WriteLine 语句。你可以根据方法的目的添加所需数量的语句。接下来，我们将研究如何调用 PrintMessageStatic（VB 中为 PrintMessageShared），以下代码从清单 3-5 中重复：

```
C#:
Program.PrintMessageStatic();
```

```
VB:
MessagePrinter.PrintMessageShared()
```

查看前面的示例（该示例显示 Main 方法内部的一个语句），你可以看到对 Program.PrintMessageStatic（VB 中为 PrintMessageShared）的调用。请注意，包含所有方法的类（即类型）名为 MessagePrinter。在 C# 中，静态方法是通过其包含类型来调用的，这就是为什么你使用 Program 前缀来调用 PrintMessageStatic。在 VB 中，你可以通过方法的类型或该类型的实例来调用共享方法。我们将在下一部分讨论实例方法。

下一个方法 PrintMessageInstance 是一个实例方法；它没有 static 修饰符。方法定义的其余部分与 PrintMessageStatic 方法的定义相同。

由于 `PrintMessageInstance` 是一个实例方法，你以不同的方式调用它；即通过其包含类型的实例，以下代码从清单 3-5 中重复：

```
C#:
MessagePrinter msgPrint = new MessagePrinter();
msgPrint.PrintMessageInstance();
```

```
VB:
Dim msgPrint As New MessagePrinter()
msgPrint.PrintMessageInstance()
```

如本示例所示，`msgPrint` 的类型是 `MessagePrinter`。使用语句 `new MessagePrinter` 在运行时创建 `MessagePrinter` 的一个新实例，并将其分配给 `msgPrint` 变量。既然你已创建 `MessagePrinter` 的一个实例，并且 `msgPrint` 持有对该实例的引用，你就可以通过 `msgPrint` 变量调用实例方法 `PrintMessageInstance`。接下来，让我们看看如何向方法添加参数，并讨论为什么这很重要。

## 声明参数和传递参数

向方法传递参数是使代码更具可重用性的好方法。例如，假设你有一个打印包含所有客户名称的报告的方法，为每个客户创建一个方法就没有意义了，尤其是当列表不断变化时。清单 3-6 显示了一个接受客户列表并打印带有客户名称的报告的方法。

### 清单 3-6 声明接受参数的方法

```
C# (Program.cs):
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    class Program
    {
        static void Main(string[] args)
        {
            MessagePrinter msgPrint = new MessagePrinter();

            string[] customerNames = { "Jones", "Smith", "Mayo" };
            string reportTitle = "Important Customer Report";

            msgPrint.PrintCustomerReport(customerNames, reportTitle);
        }
    }
}
```

### C# (MessagePrinter.cs):

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    public void PrintCustomerReport(
        string[] customers, string title = "Customer Report")
    {
        Console.WriteLine(title);
        Console.WriteLine();

        foreach (var name in customers)
        {
            Console.WriteLine(name);
        }
    }
}
```

### VB (Module1.vb):

```
Module Module1
    Sub Main()
        Dim msgPrint As New MessagePrinter()

        Dim customerNames = {"Jones", "Smith", "Mayo"}
        Dim reportTitle As String = "Important Customer Report"

        msgPrint.PrintCustomerReport(customerNames, reportTitle)
    End Sub
End Module
```

### VB (MessagePrinter.vb):

```
Public Class MessagePrinter
    Sub PrintCustomerReport(ByVal customers As String(), ByVal title As String)
        Console.WriteLine(title)
        Console.WriteLine()
        For Each name In customers
            Console.WriteLine(name)
        Next
    End Sub
End Class
```

参数是由逗号分隔的标识符列表，以及每个标识符的类型，这清楚地指示了方法期望的参数类型。在清单 3-6 中，PrintCustomerReport 方法有两个参数：类型为 string 的 title 和类型为 string 数组的 customers。运行程序时，该方法在控制台窗口中显示标题，显示一个空行，然后遍历列表，将每个客户名称显示到控制台。

你可以看到 Main 方法如何创建一个 MessagePrinter 的新实例（msgPrint 指向该实例），然后使用 msgPrint 调用 PrintCustomerReport。传递的参数 reportTitle 和 customerNames 与 PrintCustomerReport 的参数位置和类型匹配，这些类型正是 PrintCustomerReport 方法所期望的。

在前面的示例中，调用代码必须为所有参数提供参数（实际数据）。但是，你可以将参数指定为可选，这样如果需要，可以省略可选参数的参数。以下是对 PrintCustomerReport 的修改，其中 title 成为可选参数：

```
C#:
public void PrintCustomerReport(
    string[] customers, string title = "Customer Report")
{
    Console.WriteLine(title);
    Console.WriteLine();

    foreach (var name in customers)
    {
        Console.WriteLine(name);
    }
}
```



```
VB:
Sub PrintCustomerReport(
    ByVal customers As String(),
    Optional ByVal title As String = "Customer Report")

    Console.WriteLine(title)
    Console.WriteLine()

    For Each name In customers
        Console.WriteLine(name)
    Next
End Sub
```

前面的代码要求调用方传递一个客户数组，但不需要标题。编写方法时，可选参数必须列在最后。以下是不带可选参数的方法调用：

```
C#:
custProg.PrintCustomerReport(customerNames);
```

```
VB:
msgPrint.PrintCustomerReport(customerNames)
```

因为调用方没有为 title 传递参数，PrintCustomerReport 内部的 title 值变为分配给 title 参数的默认值。

除了向方法传递参数之外，你还可以接收方法返回的值。

## 返回数据和使用方法结果

调用返回值的方法很常见。为演示正确语法，清单 3-7 包含一个接受 int 并返回该 int 平方值的方法。调用代码随后将方法的返回值赋给变量，并在控制台窗口中显示该值。创建一个名为 Calc.cs 或 Calc.vb 的新类来保存新方法。

### 清单 3-7 从方法返回值

```
C# (Program.cs):
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    class Program
    {
        static void Main(string[] args)
        {
            Calc mathProg = new Calc();
            int squaredInt = mathProg.SquareInt(3);
            Console.WriteLine("3 squared is " + squaredInt);
            Console.ReadKey();
        }
    }
}
```

### C# (Calc.cs):

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    public class Calc
    {
        public int SquareInt(int number)
        {
            return number * number;
        }
    }
}
```

### VB (Module1.vb):

```
Module Module1

Sub Main()
    Dim mathProg As New Calc()
    Dim squaredInt As Integer = mathProg.SquareInt(3)
    Console.WriteLine("3 squared is " & squaredInt)
End Sub

End Module
```

Sub MySub()
End Sub

### 图 3-2 VB 子过程代码片段模板

```
VB (Calc.vb):
Public Class Calc
    Public Function SquareInt(ByVal number As Integer) As Integer
        Return number * number
    End Function
End Class
```

对于 C# 示例，请注意 SquareInt 方法的返回类型是 int 类型，而不是我们之前方法中使用的 void 关键字。每当你指定返回类型时，方法必须返回与声明的返回类型相同类型的内容。在前面的示例中，返回类型声明为 int；因此，该方法保证计算结果的类型是 int。Main 方法中有几条语句调用此方法并将结果显示到控制台。

在 VB 示例中，该方法现在是一个 Function。Sub 方法不返回值。请注意，函数签名在参数列表后追加了 As Integer，这表明该函数的返回类型是 Integer。

## 方法代码片段

C# 没有用于编写方法的代码片段（尽管你可以创建自己的代码片段），但 VB 有。在 VB 中，键入 Sub，TAB，TAB；将生成图 3-2 所示的模板；或者键入 Fun，TAB，TAB；将生成图 3-3 所示的模板。

```
Function MyFunc() As Integer
    Return 0
End Function
```

### 图 3-3 VB 函数代码片段模板

## 编写字段和属性

字段是类（类型）的成员变量，与在方法内部声明的变量（称为局部变量或局部作用域变量）相对。属性是类型成员，提供介于字段和方法之间的功能。你可以像读写字段一样读写属性。此外，你可以定义在读取或写入属性时运行的代码，类似于方法。以下各节定义字段和属性。

### 声明和使用字段

如前所述，字段是类（或其他容器，例如 struct，与类非常相似）的成员变量。这提供了将字段及其包含的数据提供给类中所有其他成员（以及通过继承提供给任何派生类，具体取决于字段的访问修饰符）的好处。为演示如何声明和使用字段，清单 3-8 中的示例模拟了一个银行账户，该账户有一个名为 currentBalance 的 decimal 类型字段，用于保存账户余额。该类有两个方法：Credit 和 Debit。Credit 增加 currentBalance 的值，Debit 减少 currentBalance 的值。

### 清单 3-8 使用字段和属性

```
csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    class Program
    {
        private decimal accountBalance = 100m;

        static void Main(string[] args)
        {
            Program account = new Program();
            account.Credit(100m);
            account.Debit(50m);
            Console.WriteLine("Balance: " + account.CurrentBalance);
            Console.ReadKey();
        }
    }
}
```

```
public void Credit(decimal amount)
{
    accountBalance += amount;
}

public void Debit(decimal amount)
{
    accountBalance -= amount;
}

public decimal CurrentBalance
{
    get
    {
        return accountBalance;
    }
    set
    {
        if (value < 0)
        {
            // charge fee
        }
        accountBalance = value;
    }
}
}
```

```
VB:
Module Module1
    Private accountBalance As Decimal = 100
    Sub Main()
        Credit(100)
        Debit(50)
        Console.WriteLine("Balance: " & CurrentBalance)
        Console.ReadKey()
    End Sub
    Sub Credit(ByVal amount As Decimal)
        accountBalance += amount
    End Sub
    Sub Debit(ByVal amount As Decimal)
        accountBalance -= amount
    End Sub
```

```
Public Property CurrentBalance() As Decimal
    Get
        Return accountBalance
    End Get
    Set(ByVal value As Decimal)
        If value < 0 Then
            ' charge fee
        End If
        accountBalance = value
    End Set
End Property
End Module
```

查看 `accountBalance` 的声明位置：在 `Program (Module1 in VB)` 类块的开头。它与 `Main` 和其他方法处于相同的作用域，这意味着它是 `Program (Module1 in VB)` 的成员，就像 `Main`、`Credit` 和 `Debit` 一样。当像 `accountBalance` 这样的变量声明为类成员（而不是在方法块内部声明的局部变量）时，它们被称为字段。`accountBalance` 是 decimal 类型，这是保存财务值的不错选择。

`accountBalance` 字段带有 `private` 修饰符，这意味着它只能由同一类的成员使用。`Credit` 和 `Debit` 的实现分别增加和减少 `accountBalance` 的值。由于 `Credit` 和 `Debit` 是与 `accountBalance` 同一类的成员，因此它们被允许读取和写入 `accountBalance`。

`Main` 调用 `Credit` 和 `Debit` 来更改 `accountBalance` 字段的值。此外，`Main` 通过名为 `CurrentBalance` 的属性在控制台窗口中显示 `accountBalance` 的值。下一节将解释 `CurrentBalance` 属性的工作原理。

### 声明和使用属性

属性是类成员，使用方式与字段类似，但区别在于你可以在读取或写入属性时添加专用逻辑。清单 3-8 包含一个属性示例 `CurrentBalance`，为方便起见，如下重复：

```
C#:
public decimal CurrentBalance
{
    get
    {
        return accountBalance;
    }
    set
    {
        if (value < 0)
        {
            // charge fee
        }
        accountBalance = value;
    }
}
```

```
VB:
Public Property CurrentBalance() As Decimal
    Get
        Return accountBalance
    End Get
    Set (ByVal value As Decimal)
        If value < 0 Then
            ' charge fee
        End If
        accountBalance = value
    End Set
End Property
```

属性具有名为 get 和 set 的访问器，允许你在使用属性时添加特殊逻辑。当你从属性读取时，只有 get 访问器代码会执行；set 访问器代码仅在你为属性赋值时执行。在前面的示例中，get 访问器不做任何修改地返回 currentBalance 的值。如果要应用某些逻辑（例如在当前余额之外计算利息），get 访问器可能在返回值之前包含该计算的逻辑。set 访问器确实包含检查值是否小于零的逻辑，这可能发生在客户透支的情况下。如果值小于零，则可以实现逻辑向客户收取透支费。value 关键字包含正在分配给属性的值，前面的 set 访问器将 value 分配给 accountBalance 字段。清单 3-8 中 Main 方法的以下语句从 CurrentBalance 读取，实际上执行了 get 访问器，该访问器返回 currentBalance 的值：

```
C#:
Console.WriteLine("Balance: " + account.CurrentBalance);
```

```
VB:
Console.WriteLine("Balance: " & CurrentBalance)
```





由于 CurrentBalance 属性返回 accountBalance 字段的值，Console.WriteLine 语句将打印从 CurrentBalance 读取的值到命令行。

你编写的许多属性都只是围绕当前对象状态的简单包装器，不包含其他逻辑，如清单 3-9 所示。

## 清单 3-9 不包含逻辑且仅包装对象状态的属性

```
C#:
private string m_firstName;
public string FirstName
{
    get
    {
        return m_firstName;
    }
    set
    {
        m_firstName = value;
    }
}

VB:
Private m_firstName As String
Public Property FirstName() As String
    Get
        Return m_firstName
    End Get
    Set(ByVal value As String)
        m_firstName = value
    End Set
End Property
```

在清单 3-9 中，你可以看到 m_firstName（通常称为后备字段）是一个私有变量，而 FirstName 属性仅在 get 访问器中返回 m_firstName，并在 set 访问器中将值赋给 m_firstName。由于这种情况非常普遍，你可以通过使用自动属性来节省语法，如清单 3-10 所示。

## 清单 3-10 自动实现的属性

```
C#:
public string FirstName { get; set; }
VB:
Public Property FirstName As String
```

## 图 3-4 C# 属性代码片段模板

自动属性 FirstName 在逻辑上等同于带有访问器和后备字段的扩展 FirstName。在幕后，编译器生成扩展版本，其中后备字段保证具有唯一名称以避免冲突。请注意，使用自动属性时，你无法添加在 get 或 set 访问器内运行的自定义代码。

## 属性代码片段

要创建属性代码片段，请键入 pro 并按 TAB、TAB；你将看到针对 C# 显示的图 3-4 中的属性代码片段模板，或针对 VB 显示的图 3-5。

C# 属性代码片段模板默认创建自动属性，但 VB 代码片段模板是带有完整 get 和 set 访问器的常规属性。

```
Private newPropertyValue As String
Public Property NewProperty() As String
    Get
        Return newPropertyValue
    End Get
    Set(ByVal value As String)
        newPropertyValue = value
    End Set
End Property
```

## 图 3-5 VB 属性代码片段模板

## 摘要

你现在能够创建类来定义自己的自定义类型。在学习如何创建类和使用类实例（也称为对象）后，你学习了如何向类定义添加字段、方法和属性。方法部分的讨论更深入，向你展示了如何定义参数和返回值。你还学习了如何定义自动实现属性和常规属性，并了解了一点关于类继承的知识。

下一章将通过向你展示如何创建另一种称为接口的类型，来提升你的语言技能水平。你还将学习如何添加另一种类的成员：事件。

## 第 4 章
学习足够的 C# 和 VB.NET：
中级语法

### 关键技能与概念

- 使用委托和事件
- 实现接口
- 使用数组和泛型编写代码

在前面的章节中，你学习了基本语法以及如何创建自己的类型。本章通过委托和事件、接口，以及对数组和泛型的快速介绍，补充了你需要知道的最基本内容。这些材料并不试图过于高深，而是为你提供足够的信息来理解所涉及的语言概念。你将在整本书中看到所有这些语言特性的使用，了解它们的含义是有好处的。让我们从委托和事件开始。

### 理解委托和事件

有时你需要编写灵活的代码来执行通用操作。例如，当 .NET Framework 的设计者创建用户界面时，他们添加了可重用的控件，如按钮、列表框和网格。在编写这些控件时，框架设计者不知道你将如何使用它们。例如，当用户在用户界面上单击按钮时，谁知道我们希望代码做什么？因此，这些控件内置了交互点，以便它们可以与你的程序通信；这些交互点称为事件。每当用户执行操作（例如单击按钮或选择列表框项）时，这些事件就会触发。我们编写代码将这些事件连接到程序中我们希望在事件发生时运行的其他代码（例如，当用户单击按钮时），这就是委托的用途。

事件定义对象可以提供的通知类型，而委托允许我们将事件连接到我们希望运行的代码。

本节将展示委托和事件工作原理的机制，但你应该理解，起初这些机制可能看起来有些抽象。委托和事件最常用于使用它们的 .NET Framework 技术，例如 Windows Presentation Foundation (WPF)、Silverlight 和 ASP.NET。你现在应该先掌握这些机制的感觉，然后在后续章节中遇到委托和事件时再回头参考此讨论。

下一节将在下一个清单中为 `CurrentBalance` 的 `set` 访问器添加更多逻辑，并为调用代码引发一个事件。

### 事件

事件是一种类成员，允许你的类或类实例通知任何其他代码有关该类中发生的事情。为了帮助你理解事件的用法，本节将把一个事件与账户的 `accountBalance` 关联起来。清单 4-1 是第 3 章中清单 3-8 的修改版本。它还包含一个事件和引发该事件的逻辑。

要了解事件的用途，请考虑一个使用管理账户的类的程序。可能有不同类型的账户，例如支票账户或储蓄账户。如果客户发生透支，后果可能因所使用的账户类型而异。但是，你只需要一个通用的账户类，它可以被任何银行账户类型使用，并且不知道透支规则是什么，这使得该类在不同场景中更具可重用性。因此，你可以给账户类添加一个事件，每当发生透支时就会发出通知。然后，例如，在你的专用支票账户类实例中，你可以注册一个称为事件处理程序的东西，以便类实例通过处理程序知道每次透支事件发生时。

在清单 4-1 中，`CurrentBalance` 属性已被修改，每当赋值小于 0 时就会引发（或触发）`Overdraft` 事件。`Main` 方法连接了另一个方法，该方法将在事件发生时运行。我将先解释事件，然后再讨论如何连接一个侦听事件引发并接收事件发送的消息的方法。

### 清单 4-1 事件演示

```
C#:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    class Program
    {
        private decimal accountBalance = 100m;

        static void Main(string[] args)
        {
            Program account = new Program();
            account.Overdraft += new EventHandler(account_Overdraft);
            account.CurrentBalance = -1;

            Console.ReadKey();
        }

        public decimal CurrentBalance
        {
            get
            {
                return accountBalance;
            }
            set
            {
                if (value < 0)
                {
                    if (Overdraft != null)
                        Overdraft(this, EventArgs.Empty);
                }
                accountBalance = value;
            }
        }

        static void account_Overdraft(object sender, EventArgs e)
        {
            Console.WriteLine("Overdraft Occurred");
        }

        public event EventHandler Overdraft;
    }
}
```

```
VB:

Module Module1
    Private accountBalance As Decimal = 100

    Sub Main()
        AddHandler Overdraft, AddressOf AccountOverdraft
        CurrentBalance = -1
```



```
Console.ReadKey()
End Sub

Public Event OverDraft As EventHandler

Public Sub AccountOverdraft (ByVal sender As Object, ByVal e As EventArgs)
Console.WriteLine("Overdraft Occurred")
End Sub
End Module
```

清单 4-1 中有一个名为 OverDraft 的事件。OverDraft 事件是公共的，并使用 event 关键字声明。EventHandler 是一个委托，我们很快就会讨论它，但它基本上允许你定义事件可以调用的方法类型。它定义了任何希望监听事件触发的代码都必须遵守的通信协议。

查看 CurrentBalance 属性的 set 访问器，在判断 value 是否小于 0 的 if 语句内部。C# 示例中有另一个 if 语句来检查 OverDraft 事件是否等于 null。

在 C# 中，当事件等于 null 时，表示没有任何代码订阅以在事件触发时接收通知——本质上，没有其他代码在监听。但是，当 C# 事件不为 null 时，这表明某处的代码已将一个方法挂钩到事件，以便在事件触发时调用。该方法被认为正在监听该事件。因此，假设调用者已挂钩一个方法，则会触发 OverDraft 事件。这个 null 检查很重要。如果没有任何代码监听该事件（当事件为 null 时，我们的代码知道这种情况），并且我们通过调用 OverDraft(this, EventArgs.Empty) 引发或触发事件，那么每当向 CurrentBalance 属性设置值时，都会在运行时发生错误（null reference 异常）。传递给 C# 事件的参数意味着，当前对象（即 Program 类实例）this 和一个空的 EventArgs 将作为事件消息传递给任何挂钩到该事件的其他方法。值得注意的是，许多方法可以挂钩到你的事件（或者一个也没有），并且每个方法都会在事件触发时依次收到通知。你应该开始看到，事件实际上是程序内部一种近乎自发的通信形式。

在 VB 中，你不需要检查 Nothing（相当于 C# 中的 null）。

前面的讨论介绍了一个挂钩到事件并在事件触发时执行（接收消息）的方法。下一节将解释如何使用委托来指定这个方法是什么。

## 委托

委托允许你将方法作为接收器挂钩到事件。委托指定了作为监听器或处理程序挂钩到事件的方法允许的签名、参数数量及其类型。OverDraft 事件的 EventHandler 委托类型指定了方法的签名应如下：

```
C#:

public event EventHandler OverDraft;
```

```
VB:

Public Event OverDraft As EventHandler
```

这个 EventHandler 是 .NET Framework 类库中的一个类，按定义，它指定任何挂钩到 OverDraft 事件的方法都必须定义两个参数：一个任意类型的 object 和一个 EventArgs 类。EventHandler 还指定该方法不显式返回值。下面的方法 account_OverDraft（VB 中为 AccountOverdraft）与预定义的 EventHandler 签名匹配：

```
C#:

static void account_OverDraft(object sender, EventArgs e)
{
    Console.WriteLine("Overdraft Occurred");
}
```

```
VB:

Public Sub AccountOverdraft(ByVal sender As Object, ByVal e As EventArgs)
    Console.WriteLine("Overdraft Occurred")
End Sub
```

请注意，C# 中的 account_OverDraft（VB 中为 AccountOverdraft）不返回值，并且有两个参数，类型分别为 object 和 EventArgs。account_OverDraft（VB 中为 AccountOverdraft）方法在清单 4-1 的 Main 方法中挂钩到 OverDraft 事件，为方便起见，再次列出如下：

```
C#:

account.OverDraft += new EventHandler(account_OverDraft);
account.CurrentBalance = -1;
```

```
VB:

AddHandler OverDraft, AddressOf AccountOverdraft
CurrentBalance = -1
```

在 C# 示例中，+= 语法用于将委托分配给事件（使用一点程序员俚语，这种语法通常被称为“连接事件”）。VB 示例使用 AddHandler 和 AddressOf 将 AccountOverDraft 方法分配给 OverDraft 事件。在 C# 示例中，委托是 EventHandler 的新实例，事件是 OverDraft。如果你记得，OverDraft 的委托类型是 EventHandler，它定义了精确的消息协议。

拼图的下一部分是事件发生时要通知的方法。此方法被传递给新的 EventHandler 委托实例。你之前看到过，account_OverDraft（VB 中为 AccountOverDraft）方法具有 EventHandler 类指定的签名，这使得我们的方法可以作为新的 EventHandler 参数来指定。通过那一行代码（即包含 += 语句的那行），account_OverDraft（VB 中为 AccountOverDraft）现在已挂钩到 OverDraft 事件。这意味着，当通过 CurrentBalance 的 set 访问器将 CurrentBalance 的值设置为小于零时，OverDraft 事件会被触发，因为会调用 OverDraft(this, EventArgs.Empty)，然后调用 account_OverDraft（VB 中为 AccountOverDraft）方法（我们连接到事件的方法），进而执行其代码。

关于事件的另一点说明：你会在图形用户界面（GUI）代码中广泛看到它们的使用。考虑具有可重用组件（如按钮和列表框）的 GUI 代码。每当用户单击按钮或在列表框中选择某个项目时，你都希望代码执行并做一些事情，例如将用户的数据保存到某个位置。你通过事件来实现这一点：按钮的 Click 事件和列表框的 SelectedItemChanged 事件。这是编程 GUI 的标准方式；你有一个事件，并定义一个方法挂钩到该事件，以便你的运行程序可以对用户的操作做出响应并执行一些工作。

## 事件、委托和处理程序代码补全

虽然并没有专门用于创建事件或委托的代码片段，但在 C# 中，IntelliSense 代码补全支持将委托挂钩到事件，同时也会生成处理程序方法。该过程分两步：创建委托和处理程序。要开始，请键入事件所在实例的引用、事件名称和 +=。一旦键入 = 号，你就会看到类似图 4-1 中的提示。

![](img/57f8685d8b653269d84a489497e4dd61_118_0.png)

图 4-1 委托分配的代码补全

![](img/57f8685d8b653269d84a489497e4dd61_119_0.png)

图 4-2 处理程序方法创建的代码补全

如你所见，编辑器会弹出一个提示，指导你键入 TAB 以创建新的委托实例。键入 TAB 后，代码补全会弹出另一个提示用于创建处理程序方法，如图 4-2 所示。

在图 4-2 中，你可以看到代码补全正在为你建议一个方法名称。你可以选择按 TAB，或者更改方法名称后再按 TAB。无论哪种方式，你都有一种通过事件的委托类型快速将处理程序方法挂钩到事件的快捷方式。

正如委托为方法提供了一个接口，基本上是一个描述如何通信的协议一样，你也可以为类定义接口，以便以指定的方式与它们通信，这些接口直观地命名为……接口。

## 实现接口

另一种赋予你灵活性的语言特性是接口。如果你想要一组可以随时互换的类，但又需要为每个类编写相同的操作，那么接口会很有用。本质上，你只想编写一次使用类的代码，但仍然可以切换实际的类是什么。接口正是为此而生。接口创建了每个可互换类都必须遵守的协议。因此，如果接口规定所有实现该接口的类都具有方法 A 和属性 B，那么每个实现该接口的类都必须具有方法 A 和属性 B；编译器会像执行不可违反的协议一样强制执行这一点。接下来的几节将向你展示如何编写接口，然后构建几个实现该接口的类。最后，你将看到如何针对接口编写代码。

关于接口需要记住的一个重要事实是，它们除了成员定义之外没有任何代码。这种成员定义就是接口的协议。你必须编写一个包含接口成员的类，并且必须编写提供接口成员实现的代码。一个常见的混淆点是，接口没有任何可执行代码，但实现接口的类有。

接下来的几节将向你展示如何创建接口，如何创建一个包含代码（由你编写）以实现接口协议的类，以及如何编写针对实现（保证协议的）接口的类的代码。





## 创建接口

要创建接口，在解决方案资源管理器中右键单击项目，选择“添加 | 新建项”，在“已安装模板”的语言分支下选择“代码”，然后选择“接口”项。将接口命名为 IAccount 并单击“添加”。按照标准惯例，你创建的任何接口类都应以大写字母 I 开头命名。你将看到 Listing 4-2 中的接口已添加到你的项目：

### Listing 4-2 An interface

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    public interface IAccount
    {
        void Credit(decimal amount);
        void Debit(decimal amount);
        decimal CurrentBalance { get; set; }
    }
}
```

```vb
Public Interface IAccount
    Sub Credit(ByVal amount As Decimal)
    Sub Debit(ByVal amount As Decimal)
    Property CurrentBalance As Decimal
End Interface
```

添加接口后，你需要进行修改以使代码与清单 4-2 匹配。请注意，IAccount 成员没有实现，因此看起来不完整，因为它们没有代码行。此外，每个成员都没有 public 修饰符，因为接口成员默认是公共的。以下部分将向你展示如何构建实现 IAccount 接口的类；在那里，你应该开始看到接口可以带来的好处。

## 使类实现接口

要创建类，在解决方案资源管理器中右键单击项目，选择“添加 | 新建项”，在“已安装模板”的语言分支下选择“代码”，然后选择“类”项。将类命名为 Checking 并单击“添加”。使用与 Checking 相同的过程，添加另一个类，但将其命名为 Saving。清单 4-3 和 4-4 显示了这两个新类。

### Listing 4-3 Checking class that implements IAccount interface

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    class Checking : IAccount
    {
        public void Credit(decimal amount)
        {
            // implement checking logic
            CurrentBalance += amount;
            Console.WriteLine("Added " + amount.ToString() +
                " to Checking Account");
        }

        public void Debit(decimal amount)
        {
            // implement checking logic
            CurrentBalance -= amount;
            Console.WriteLine("Debited " + amount.ToString() +
                " From Checking Account");
        }

        public decimal CurrentBalance { get; set; }
    }
}
```

```vb
Public Class Checking
    Implements IAccount

    Public Sub Credit(ByVal amount As Decimal) Implements IAccount.Credit
        ' Implement Checking logic
        CurrentBalance += amount
        Console.WriteLine("Added " & amount.ToString() & " to Checking Account")
    End Sub
    Public Sub Debit(ByVal amount As Decimal) Implements IAccount.Debit
        ' Implement Checking logic
        CurrentBalance -= amount
        Console.WriteLine("Debited " + amount.ToString() + " from Checking Account")
    End Sub
    Public Property CurrentBalance As Decimal Implements IAccount.CurrentBalance
End Class
```

### Listing 4-4 Saving class that implements IAccount interface

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
namespace FirstProgram
{
    class Saving : IAccount
    {
        public void Credit(decimal amount)
        {
            // Implement savings logic
            CurrentBalance += amount;
            Console.WriteLine("Added " + amount.ToString() + " to Saving Account");
        }
        public void Debit(decimal amount)
        {
            // Implement savings logic
            CurrentBalance -= amount;
            Console.WriteLine("Debited " + amount.ToString() + " from Saving Account");
        }
        public decimal CurrentBalance { get; set; }
    }
}
```

```vb
Public Class Saving
    Implements IAccount
    Public Sub Credit(ByVal amount As Decimal) Implements IAccount.Credit
        ' Implement Saving logic
        CurrentBalance += amount
        Console.WriteLine("Added " & amount.ToString() &
            " to Saving Account")
    End Sub
    Public Sub Debit(ByVal amount As Decimal) Implements IAccount.Debit
        ' Implement Saving logic
        CurrentBalance -= amount
        Console.WriteLine("Debited " + amount.ToString() +
            " from Saving Account")
    End Sub
    Public Property CurrentBalance As Decimal Implements IAccount.CurrentBalance
End Class
```

在清单 4-3 和 4-4 中，请注意 Checking 和 Saving 分别实现了 IAccount 接口，重复如下：

```csharp
class Checking : IAccount
and
class Saving : IAccount
```

```vb
Public Class Checking
    Implements IAccount
and
Public Class Saving
    Implements IAccount
```

在 C# 清单中，在类名后跟冒号和接口名称指定该类将实现该接口。VB 清单使用 Implements 关键字指示 Checking 和 Saving 类实现 IAccount 接口。查看 Checking 和 Saving，你可以看到它们具有 IAccount 中指定的 Credit、Debit 和 CurrentBalance 成员。主要区别在于 IAccount 没有实现，但你为 Checking 和 Saving 编写了实现。清单 4-3 和 4-4 简化了接口的实现，因此你不必阅读大量与清单目的无关的代码来了解类如何实现接口。实际上，方法中的代码对于 Checking 和 Saving 会有所不同，因为它们是具有不同业务规则的不同账户类型。

你已创建接口并编写了类来实现该接口的契约。下一部分将提供一些示例，帮助澄清接口的实际用途。

## 编写使用接口的代码

理解接口价值的最佳方法之一是看到接口解决的问题。在本节中，我将向你展示一些单独访问 Checking 和 Saving 类的代码，这本质上是重复代码。然后，我将向你展示如何使用接口只编写一次代码。特定示例通过获取 Checking 和 Saving 类的实例并为每个类贷记（即员工获得报酬）来运行工资单。从不良示例开始，清单 4-5 显示了此代码的工作方式。

### Listing 4-5 Processing payroll with explicit checking and saving class instances

```csharp
public void ProcessPayrollForCheckingAndSavingAccounts()
{
    Checking[] checkAccounts = GetCheckingAccounts();
    foreach (var checkAcct in checkAccounts)
    {
        checkAcct.Credit(500);
    }
}
Saving[] savingAccounts = GetSavingAccounts();
foreach (var savingAcct in savingAccounts)
{
    savingAcct.Credit(500);
}
}
public Checking[] GetCheckingAccounts()
{
    Checking[] chkAccts = new Checking[2];
    chkAccts[0] = new Checking();
    chkAccts[1] = new Checking();
    return chkAccts;
}
public Saving[] GetSavingAccounts()
{
    int numberOfAccounts = 5;
    Saving[] savAccts = new Saving[numberOfAccounts];
    for (int i = 0; i < numberOfAccounts; i++)
    {
        savAccts[i] = new Saving();
    }
    return savAccts;
}
```

```vb
Sub ProcessPayrollForCheckingAndSavingAccounts()
    Dim checkAccounts As Checking() = GetCheckingAccounts()
    For Each checkAcct In checkAccounts
        checkAcct.Credit(500)
    Next
    Dim savingAccounts As Saving() = GetSavingsAccounts()
    For Each savingAcct In savingAccounts
        savingAcct.Credit(500)
    Next
End Sub
```

```vb
Function GetCheckingAccounts() As Checking()
    Dim chkAccts() As Checking

    chkAccts(0) = New Checking()
    chkAccts(1) = New Checking()

    Return chkAccts
End Function
```

```vb
Function GetSavingsAccounts() As Saving()
    Dim numberOfAccounts As Integer = 5
    Dim savAccts(numberOfAccounts) As Saving

    For i As Integer = 0 To numberOfAccounts
        savAccts(i) = New Saving()
    Next

    Return savAccts
End Function
```

为节省空间，我未在清单 4-5 中包含整个应用程序，该应用程序可随本书通过 McGraw-Hill 网站提供的源代码一起获取。要了解其工作原理，请想象你已在 `Main` 方法中编写了以下代码：

```csharp
Program bank = new Program();
bank.ProcessPayrollForCheckingAndSavingAccounts();
```

```vb
ProcessPayrollForCheckingAndSavingAccounts()
```

逐行查看代码，让我们从 `ProcessPayrollForCheckingAndSavingAccounts` 方法开始。你可以看到算法如何调用 `GetCheckingAccounts` 来检索 `Checking` 对象数组。如果你记得，数组是指定类型的元素列表，在此情况下该类型为 `Checking`。算法继续遍历 `Checking` 对象，对每个对象调用 `Credit` 以向账户添加 500。一些员工希望将工资存入 `Checking`，但其他员工可能希望将工资存入 `Saving`（或其他账户）。因此，算法调用 `GetSavingsAccounts` 来获取希望将工资存入储蓄账户的员工的账户列表。你会注意到 `GetSavingsAccounts` 内部的算法与



GetCheckingAccounts，我这样做是故意的，这样你就能看到使用循环的不同方式；但这不会影响调用代码，因为它被封装在单独的方法中。这里要强调的一点是，GetCheckingAccounts 只会返回 Checking 类的实例，而 GetSavingAccounts 只会返回 Saving 类的实例。ProcessPayrollForCheckingAndSavingAccounts 方法中算法的其余部分与 Checking 的处理方式相同。

需要引起你注意的是 ProcessPayrollForCheckingAndSavingAccounts 方法中的代码重复问题。虽然 Checking 和 Saving 的 Credit 方法应该有不同的实现，但调用 Credit 的代码可以是相同的，从而消除重复。清单 4-6 展示了如何利用 Checking 和 Saving 都实现了同一个接口 IAccount 这一事实。你将看到如何对任何 IAccount 派生类型使用同一个算法来调用 Credit，从而消除你在清单 4-5 中看到的重复。

### Listing 4-6 Processing payroll through the IAccount interface

```csharp
public void ProcessPayrollForAllAccounts()
{
    IAccount[] accounts = GetAllAccounts();
    foreach (var account in accounts)
    {
        account.Credit(1000);
    }
}

public IAccount[] GetAllAccounts()
{
    IAccount[] allAccounts = new IAccount[4];

    allAccounts[0] = new Checking();
    allAccounts[1] = new Saving();
    allAccounts[2] = new Checking();
    allAccounts[3] = new Saving();

    return allAccounts;
}
```

```vb
Sub ProcessPayrollForAllAccounts()
    Dim accounts As IAccount() = GetAllAccounts()
    For Each account In accounts
        account.Credit(1000)
    Next
End Sub
Function GetAllAccounts() As IAccount()
    Dim allAccounts(3) As IAccount
    allAccounts(0) = New Checking()
    allAccounts(1) = New Saving()
    allAccounts(2) = New Checking()
    allAccounts(3) = New Saving()
    Return allAccounts
End Function
```

你可以像这样从 Main 方法调用清单 4-6 中的代码：

```csharp
Program bank = new Program();
bank.ProcessPayrollForAllAccounts();
```

```vb
ProcessPayrollForAllAccounts()
```

检查清单 4-6，你可以看到 accounts 是一个 IAccount 数组。虽然你不能单独实例化一个接口，但可以使用声明为接口类型的变量来分配实现该接口的类的实例。在此示例中，GetAllAccounts 返回一组实现 IAccount 的对象。

查看 GetAllAccounts 方法内部，你可以看到如何使用 Checking 和 Saving 对象构建一个数组。由于 Checking 和 Saving 都实现了 IAccount（你在清单 4-3 和 4-4 中见过），Checking 和 Saving 的实例可以直接分配给 IAccount 数组的元素。

回到 ProcessPayrollForAllAccounts 方法，你可以看到一个循环遍历每个 IAccount 实例并调用 Credit。之所以可以这样调用 Credit，是因为 IAccount 为 Credit 方法定义了一个契约。对每个实例调用 Credit 实际上

### Figure 4-3 The C# interface snippet template

调用运行时 Checking 或 Saving 实例上的 Credit 方法。

你为 Checking.Credit 和 Saving.Credit 编写的代码将像你在清单 4-5 中直接调用它们一样执行。还要注意，我们消除了重复，因为一个算法（在我们的示例中即 IAccount.Credit()）同时适用于 Checking 和 Saving 对象。

现在你可以看到，接口可以帮助你将不同类型的对象视为同一类型，并简化与这些对象交互时需要编写的代码，从而消除重复。想象一下，如果没有接口，而你被要求向此算法添加更多银行账户类型，会发生什么：你需要进入算法，为每个账户类型编写重复代码。但是现在，你可以创建新的账户类型并从 IAccount 派生；新的账户类型会自动在同一算法中工作。

### The interface Snippet

在使用接口代码段之前，在 VS 解决方案资源管理器中右键单击你的项目，选择“添加 | 新建项 | 代码文件”，并将文件命名为 IInvestment.cs（VB 中为 IInvestment.vb）。你将获得一个空白文件进行编辑。要使用接口代码段，请键入 int 并按 TAB、TAB；你将看到类似于图 4-3（C#）或图 4-4（VB）的代码段模板。

因为给接口加 I 前缀是一种预期的约定，该模板会高亮显示 I 后面的标识符。

### Figure 4-4 The VB interface snippet template

## Applying Arrays and Generics

无论你编写什么代码，通常都需要将对象分组到单个集合中。为此，你可以使用数组，它是一个可以包含零个或多个元素的容器，每个元素都持有特定类型的实例。你很快就会看到如何使用数组来定位你想要的元素（项）。.NET Framework 中还有比数组更强大的泛型集合类。在本节中，你将学习如何使用数组和泛型集合。

### Coding Arrays

你在本章前面已经看到过几个使用数组的示例。你声明一个数组类型的变量，将数组实例化为指定大小，然后通过索引其元素来使用数组。清单 4-7 展示了一个示例，演示了创建和使用数组的机制。

### Listing 4-7 Creating and using an array

```csharp
private void ArrayDemo()
{
    double[] stats = new double[3];

    stats[0] = 1.1;
    stats[1] = 2.2;
    stats[2] = 3.3;

    double sum = 0;

    for (int i = 0; i < stats.Length; i++)
    {
        sum += stats[i];
    }

    Console.WriteLine(
        stats[0] + " + " + 
        stats[1] + " + " + 
        stats[2] + " = " + 
        sum);
}
```

```vb
Sub ArrayDemo()
    Dim stats(2) As Double
    stats(0) = 1.1
    stats(1) = 2.2
    stats(2) = 3.3
    Dim sum As Double = 0
    For i As Integer = 0 To 2
        sum += stats(i)
    Next
    Console.WriteLine(
        stats(0) & " + " &
        stats(1) & " + " &
        stats(2) & " = " &
        sum)
End Sub
```

在清单 4-7 的 C# 示例中，你可以看到 stats 变量声明为 double[]，即 double 类型的数组。你必须实例化数组，例如将 new double[3] 赋值给 stats，其中 3 是数组中的元素数量。C# 数组通过基于 0 的索引访问，这意味着 stats 有三个元素，索引分别为 0、1 和 2。

VB 示例将 stats 声明为 double 类型的数组。请注意，数组的秩为 2，这意味着 2 是数组中的最高索引。由于数组是基于 0 的，stats 包含索引 0、1 和 2；总共三个元素。

为数组赋值意味着使用数组的名称并指定要为其赋值的元素的索引。例如，stats[0]（VB 中为 stats()）是 stats 数组的第一个元素，你可以从清单中看到 stats 数组的每个元素如何被赋值为 1.1、2.2 和 3.3。for 循环将数组的每个元素添加到 sum 变量中。最后，你可以通过检查 Console.WriteLine 语句的参数来了解如何从数组读取值。使用元素访问语法，你可以看到如何从 stats 数组读取特定元素。

数组是一个固定大小的集合，因此功能有些受限。在实践中，你会想要使用更复杂的集合，例如 List 类，它被称为泛型集合。.NET Framework 中的并非所有集合类都是泛型集合；但是，在大多数情况下，泛型集合现在是首选的集合类型。

### Coding Generics

泛型是一种语言特性，允许你编写能够高效处理多种类型的代码。泛型类定义包含一个类型占位符，你想让它表示什么类型，就使用这个占位符来声明要使用的类型。.NET 中有一整套泛型集合库，整个 .NET Framework 类库中也有泛型类型。由于全面覆盖泛型所需的信息量很大，本节仅作为简要介绍，为你提供一个未来最可能遇到的泛型用法示例。清单 4-8 演示了如何声明泛型 List。代码将列表的类型指定为 Checking 账户，然后填充泛型列表并对泛型列表中的 Checking 元素执行操作。请记住在文件顶部附近包含 System.Collections.Generic 命名空间的 using 指令（VB 中为 Imports）。

### Listing 4-8 Coding a generic list collection

```csharp
private void ListDemo()
{
    List<Checking> checkAccts = new List<Checking>();
    checkAccts.Add(new Checking());
    checkAccts.Add(new Checking());
    for (int i = 0; i < checkAccts.Count; i++)
    {
        Console.WriteLine(checkAccts[i].CurrentBalance);
    }
}
```

```vb
Sub ListDemo()
    Dim checkAccts As New List(Of Checking)
    checkAccts.Add(New Checking())
    checkAccts.Add(New Checking())
    For i As Integer = 0 To checkAccts.Count - 1
        Console.WriteLine(checkAccts(i).CurrentBalance)
    Next
End Sub
```





在 .NET 中，泛型 List 类型声明为 List<T>，在 VB 中则为 List(Of T)。T 是类型占位符，你可以指定任何想要的类型。例如，你可以创建 List<int> 用于整数或 List<string> 用于字符串，在 VB 中分别对应 List(Of Integer) 和 List(Of String)。在清单 4-8 中，你可以看到 checkActs 被声明为 List<Checking>（在 VB 中为 List(Of Checking)）。由于列表会动态增长以容纳任意数量的元素，你使用 Add 方法将元素添加到 List 中。一旦元素在列表中，你可以使用元素访问语法（如 for 循环所示）逐个访问元素。像 List 这样的集合很方便，因为它们具有多个便捷方法，例如 Clear、Contains、Remove 等。

除了 List，System.Collections.Generic 命名空间还有几种其他泛型集合，例如 Dictionary、Queue 和 Stack。每种泛型都通过将类型参数替换为你想使用的类型，然后使用该集合的专用方法来初始化。每当你看到类型参数语法时，都应该意识到正在使用泛型，并了解代码的含义以及如何在文档中阅读它。

## 总结

本章所学内容是本书后续章节所需的基本技能。了解委托和事件的工作原理有助于进行事件驱动开发，这在 GUI 应用程序开发中很常见。理解接口与构建 Web 服务等直接相关。你还将经常使用数组和泛型，本章为你提供了了解集合所需的基础知识。

请记住，这只是对 C# 和 VB 的介绍，关于这些语言还有很多需要学习的内容。当然，本书是关于 VS 而非语言的，因此下一章你将学习如何构建 VS 项目。

# 第二部分

## 学习 VS 2010 环境

## 第 5 章 创建和生成项目

### 关键技能与概念

- 使用项目和解决方案
- 在“属性”窗口中设置属性
- 引用和使用类库
- 编译和运行项目
- 使用“类设计器”

项目和解决方案是 VS 帮助你组织代码以进行开发和部署的方式。对于开发，你拥有一个灵活的层次结构，可以让你以对你和你的团队有意义的方式组织代码。对于部署，你可以生成不同的项目类型，这些类型将产生可执行文件或库文件（通常称为程序集），在执行时运行你的程序。

阅读本章时，你将学习如何使用解决方案和项目。你将学习如何查找自定义项目的设置和选项、如何引用程序集以及不同的代码编译选项。作为额外奖励，你将学习“类设计器”如何让你获得代码的高级可视化并执行一些设计工作。我们将从了解解决方案和项目开始。

### 构建解决方案和项目

使用 VS，你可以构建大小和复杂程度各异的应用程序。在最基本的层面上，你可以启动一个包含一个或多个代码文件的控制台项目，这非常简单。在更高的复杂度级别上，你可以构建由多种类型的许多项目组成的企业级应用程序，这些项目组织起来以支持大型开发团队协同工作。

VS 使用层次模型来帮助你组织代码，并为项目的设置提供灵活性。某些功能（例如解决方案和项目）定义明确，但你可以自由添加文件夹，以自定义文件排列以满足你的需求。

关于解决方案和项目组织的两个原则始终成立：你一次只能处理一个解决方案，而该解决方案始终包含一个或多个项目。为简单起见，我将使用“项目”这一术语，但这仍然意味着我们在解决方案内有一个项目。不同的项目类型具有独特的设置和选项，但我们将从创建控制台应用程序开始，这将减少不必要的细节并帮助关注所有项目类型的共同功能。

### 创建新项目

作为快捷方式，按 CTRL+SHIFT+N 打开“新建项目”窗口，如图 5-1 所示。CTRL+N 只会打开单个文件，你无法编译该文件，所以不要忘记按 Shift 键。当然，你始终可以使用菜单创建新项目。

第 2 章介绍了“新建项目”窗口的功能。每次创建新项目时，流程都相同。VS 会记住你上次使用的项目类型，如果你要创建多个相同类型的项目，这可能会很有帮助。请确保将项目类型选择为控制台应用程序。

创建和命名 VB 和 C# 项目的方式不同，因为 C# 项目的所有决策一次性完成，而 VB 将创建分为初始项目创建，然后在首次保存项目时保存其他信息。

C# 项目允许你配置名称、位置、解决方案和解决方案名称，如图 5-1 所示。在 C# 中，名称字段是你要创建的项目的名称，解决方案名称字段是解决方案的名称。在键入项目名称时，

![](img/57f8685d8b653269d84a489497e4dd61_138_0.png)

图 5-1 “新建项目”窗口

VS 将使用相同的名称更新解决方案名称。在多项目解决方案中，这可能不合适。因此，先键入项目名称，然后你可以为解决方案提供一个更合适的名称。在图 5-1 中，你可以看到项目名为 ProjectDemo，解决方案名为 SolutionDemo。VS 允许在名称中使用空格。这会导致项目的默认命名空间使用项目名称，并将空格转换为下划线；如果你的编码规范不允许标识符名称中包含下划线，则需要注意这一点。

如果你有一个非常简单的项目，并且希望所有项目文件都在同一文件夹中，请取消选中“为解决方案创建目录”。但是，你构建的大多数应用程序都会有多个项目，保持此框选中更合理，因为它保持文件夹与解决方案组织之间的一致性。无论如何，当向解决方案添加其他项目时，VS 始终会将新项目放入单独的子文件夹中。

如果选中“添加到源代码管理”，VS 将打开一个窗口供你配置源代码管理。源代码管理是一个用于签入代码的存储库。这对于团队尤其有用，每个开发人员可以在创建解决方案时将自己的代码签入此解决方案的共享源代码存储库。单击“确定”以创建解决方案。

**提示**

如果你意外启动了不想要的项目类型，请选择“文件”➤“关闭解决方案”，然后从文件系统中删除解决方案文件夹。VS 通常会对文件设置操作系统锁，因此关闭解决方案非常重要，以便你能够删除文件。VS“最近的项目”列表中会有一个条目，显示你刚刚删除的解决方案的名称，但你可以单击该条目，VS 会识别解决方案不再存在，并提示你从列表中删除该条目。之后，你可以重新开始，使用你原本打算的相同解决方案/项目名称，但使用正确的项目类型。

在 VB 中启动新控制台项目时，只需提供名称参数，即要创建的项目名称。创建项目后，首次创建项目时，你会收到一个窗口，要求你输入名称、解决方案名称、位置、创建目录和添加到源代码管理选项，这些选项的工作方式与前面的 C# 示例中描述的相同。无论使用哪种语言，你都完成了相同的任务，只是方式不同。

### 浏览“解决方案资源管理器”

VS 在“解决方案资源管理器”窗口中创建新项目，如图 5-2 所示。虽然其他 VS 窗口提供对应用程序专用部分的专用视图，但“解决方案资源管理器”窗口是你可以找到应用程序所有文件的地方。

图 5-2 中显示的项目的第一个特征之一是层次关系。你只能有一个解决方案。VB 默认不显示解决方案文件，但你可以



![](img/57f8685d8b653269d84a489497e4dd61_140_0.png)

图 5-2 解决方案资源管理器窗口

通过选择“工具 | 选项 | 项目和解决方案”并勾选“始终显示解决方案”复选框，可更改此设置。

你可以向解决方案中添加多个项目，以及用于组织项目的文件夹。在解决方案资源管理器中右键单击解决方案名称，然后选择“添加 | 新建项目”，即可添加更多项目。“添加 | 现有项目”允许你将已存在的项目添加到打开的解决方案中。此选项之所以存在，是因为虽然 VS 解决方案会将一个或多个项目关联为一个解决方案单元，但任何单个项目都可以选择关联到其他解决方案。换句话说，单个项目可以与其他解决方案共享。

选择“添加 | 新建解决方案文件夹”可向解决方案添加文件夹。你可以向解决方案添加文件夹层结构来组织项目。关于解决方案文件夹需要记住的一点是，与在项目中创建会变成物理文件系统文件夹的文件夹不同，解决方案文件夹是逻辑文件夹，不会在文件系统中创建物理文件夹。如果你希望文件系统布局与包含解决方案文件夹的解决方案资源管理器布局匹配，则必须自己创建文件系统文件夹。为避免混淆，请记住，项目的物理位置可能与解决方案资源管理器布局不同。

除了组织项目，解决方案文件夹还可用于将特定项目与你的项目关联。虽然解决方案文件夹不与物理文件系统文件夹绑定，但它们会随源代码控制提供程序（例如 Visual Source Safe 和 Team System）一起包含。解决方案文件夹的一个潜在用途是包含用于构建项目的外部类库的副本。这样，每当团队中的其他成员从源代码控制中签出解决方案时，他们都使用相同的文件和版本。解决方案文件夹还可用于任何类型的文件，包括项目文档或任何你希望保持在单一位置中有条理的内容。

根据项目类型，VS 会隐藏与项目关联的各种文件。解决方案资源管理器工具栏上有一个“显示所有文件”按钮，可显示这些隐藏文件。如果选中了解决方案，你只能看到“添加新解决方案文件夹”按钮，因此需要先选择一个项目，才能显示“显示所有文件”按钮。隐藏文件的一个示例是 bin 文件夹层结构，它包含编译项目时生成的输出。

## 检查属性设置

每个项目都有可配置的关联设置。初次创建项目时，这些设置会针对该项目类型的常见值进行配置。不过，你可以修改这些设置以满足需求。每个项目都有一个名为 Properties 的逻辑文件夹，如图 5-2 所示，双击项目中的 Properties（VB 中为 My Project）文件夹将打开属性设置窗口，如图 5-3 所示。

有多个选项卡，每个选项卡都按主题对相关属性进行分组。根据项目类型，你可能会看到其他选项卡，但有些选项卡对所有项目都通用。

![](img/57f8685d8b653269d84a489497e4dd61_141_0.png)

图 5-3 项目属性窗口

## 程序集名称

VS 项目创建 *.dll 或 *.exe 程序集。程序集名称提供此项目的文件名，默认为项目名称。从图 5-3 可以看出，程序集名称设置为 ProjectDemo。由于这是控制台应用程序，输出将是 *.exe 文件。因此，文件名将是 ProjectDemo.exe。如果项目类型是类库，文件名将是 ProjectDemo.dll。

## 默认命名空间

默认命名空间（VB 中为根命名空间）设置决定了每次向项目添加新代码文件时，命名空间会自动定义为什么。它最初设置为项目名称。如果希望新文件的命名空间不同，请在此处设置命名空间。

## 目标框架

VS 支持 .NET Framework 多目标功能，可使用 v2.0 到 v4.0 之间的任意 .NET 版本。在“目标框架”组合框中选择所需的 .NET 版本。VB 在单击“高级编译选项”按钮时，在“编译”选项卡中包含此选项。请记住，将 VB 项目从 .NET Framework 4.0 客户端配置文件设置为 .NET Framework 4.0，因为稍后我们将引用设置为 .NET Framework 4.0 的类库，且一个程序集引用另一个程序集时，目标框架必须兼容。

由于可以在运行 VS 2010 的同一台计算机上安装多个 .NET 版本，因此可以在使用不同 .NET 版本的不同项目之间自由切换。如果你是顾问，正在使用不同版本的不同项目，或者在使用 .NET 4.0 的另一个项目进行活跃开发的同时，为产品的旧版本提供维护支持，这将特别有用。

## 输出类型

输出类型（VB 中为应用程序类型）是生成项目时创建的程序集类型。三种输出类型为 Windows 应用程序、控制台应用程序和类库。你已经知道如何创建控制台应用程序，它会生成 *.exe 程序集。本章稍后你将学习如何创建类库项目，它会生成 *.dll 程序集。在第 8 章中，你将学习如何创建 Windows 应用程序项目，它是 *.exe 文件。

**提示**

如果你有 WPF 项目，其输出类型设置为 Windows 应用程序。如果将 WPF 应用程序的输出类型切换为控制台应用程序，你还会看到控制台窗口出现。这对于某些中间调试可能很有用，你可以在其中发出 Console.WriteLine 消息。当然，VS 提供了出色的调试工具，你将在第 6 章中了解这些工具（包括输出窗口），但这只是另一个可选方案，以防你需要它。

## 启动对象

你可以向控制台应用程序或 WPF 应用程序添加多个 Main 方法，但同一时间只能有一个 Main 方法处于活动状态。启动对象允许你指定哪个类包含要用作应用程序入口点的 Main 方法。你可能希望这样做的原因之一是，以不同配置启动应用程序，这可能有助于测试，因为它允许你直接进入程序的某个部分，而无需进行太多导航。

## 图标和清单

通过单击图标下拉列表右侧的省略号按钮，可以浏览到 *.ico 图标文件，该文件将显示为应用程序图标。

**提示**

VS 随附了可在你自己的应用程序中使用的系统图标。导航到 C:\Program Files\Microsoft Visual Studio 10.0\Common7\VS2010ImageLibrary\1033，你会看到一个名为 VS2010ImageLibrary 的 Zip 文件。如果你选择将 VS2010 安装在默认位置以外的地方，你的路径可能会不同。解压缩此 VS2010ImageLibrary，你会看到大量资源，包括图像、音频、动画和图标，这些资源常见于 Microsoft 操作系统和应用程序。

清单允许你指定 Microsoft Windows 用户访问控制 (UAC) 设置，或支持一种称为 ClickOnce 的部署形式，其中 WPF 应用程序可以从 Web 页面部署并在桌面计算机上本地运行。清单描述了 ClickOnce 应用程序的应用程序和部署功能。由于发布 ClickOnce 应用程序时会自动生成这些清单，因此你通常不会手动生成清单文件；这被视为高级做法，包含超出初学者指南范围的知识。

在 VB 中，有一个 UAC 设置按钮，允许你直接修改 app.manifest 文件。这是一种高级技术，需要了解操作系统 UAC 设置。





如果选择“资源”选项，您可以包含一个 Win32 资源文件，然后可以通过应用程序中的代码访问它。这超出了本书范围的另一种高级场景。

### 程序集信息

单击“程序集信息”将显示图 5-4 中的窗口。生成项目时，此信息会包含在程序集元数据中。此窗口中的大部分信息不言自明。由于程序集可以包含多个文件，因此您可以更改程序集（所有文件）和此文件的程序集版本号。

使用 .NET，您可以与组件对象模型 (COM) 应用程序进行双向通信。您可以通过允许程序集具有全局唯一标识符 (GUID) 以便 COM 可以找到它，并选中 COM 可见复选框来启用此功能。除非您希望默认区域设置不是 en-US（即美国英语的区域设置），否则请将中性语言保留为 None。

要查看这些设置的效果，请按 F5 生成应用程序，然后导航到文件系统中创建项目的位置。此演示在我的计算机上的位置是 C:\VS2010\Chapter05\SolutionDemo\ProjectDemo\bin\Debug，但如果您在其他位置创建了项目，则您的位置可能不同。无论如何，您都会在 bin\Debug 文件夹中找到 ProjectDemo.exe 文件。右键单击 ProjectDemo.exe，选择“属性”，然后单击 ProjectDemo 属性窗口的“详细信息”选项卡，如图 5-5 所示。

![](img/57f8685d8b653269d84a489497e4dd61_144_0.png)

图 5-4 程序集信息

![](img/57f8685d8b653269d84a489497e4dd61_145_0.png)

图 5-5 文件属性窗口

如图 5-5 所示，项目属性中的程序集信息已包含在文件中。这对您（或最终用户）来说很方便，可以打开文件并读取相关信息（尤其是版本信息），以确认您正在使用正确的程序集，用于调试，或者只是了解系统中有什么内容。

## 引用程序集

所有项目通常都会引用外部程序集。例如，System.dll 是一个 .NET Framework 程序集，包含所有基本 .NET 类型，通常包含在每个项目中。每种项目类型都有一组特定的程序集，这些程序集出现在“引用”列表中。此列表中出现的程序集要么是因为您正在构建的项目类型而必需，要么是可选的，包含通常用于该项目类型的库。如果愿意，您可以自由删除程序集引用，但请注意，删除该项目类型所需程序集的引用可能会导致您的代码无法编译。

将程序集引用添加到项目中，是为了告诉编译器在应用程序中查找其使用的类型的位置。当编译器运行时，它将知道您的代码中有哪些类型，并会浏览引用的程序集集合以查找该类型。添加程序集引用不会将引用程序集的所有代码添加到您的代码中；它只是告诉编译器在哪里查找。

### 注意

关于程序集引用与命名空间之间的关系，常常存在混淆。命名空间 using 语句（VB 中为 Imports）允许您编写代码，而无需对程序集中的类型进行完全限定的类型引用。但是，程序集引用只是告诉编译器在哪个特定的外部程序集中查找这些类型的一种方式。两者目的不同。这种混淆因以下事实而加剧：无论是缺少程序集引用，还是代码中没有为类型所在的命名空间添加 using（VB 中为 Imports）指令，编译器都会给出相同的错误消息。只需记住先确保有程序集引用，然后在文件顶部添加 using（Imports）指令。

## 添加 .NET 程序集引用

您可以通过右键单击项目并单击“添加引用”来向项目添加引用。您将看到“添加引用”窗口，如图 5-6 所示。在此窗口的 .NET 选项卡上，您将看到来自全局程序集缓存的程序集列表

![](img/57f8685d8b653269d84a489497e4dd61_146_0.png)

图 5-6 “添加引用”窗口

(GAC)，它是程序集的共享存储库。Microsoft 和第三方会将程序集放置在 GAC 中，以便任何程序都能更轻松地共享它们。

COM 选项卡显示计算机上当前注册的所有 COM 应用程序。例如，如果您想与 Excel 通信，可以单击 COM 选项卡并添加对您正在使用的 Microsoft Office Excel 版本的引用。添加对 COM 对象的引用会导致 VS 自动生成一个名为 Interop 程序集的新程序集，该程序集包含存根方法，可让您轻松对该 COM 对象执行操作。您需要参考 COM 对象/应用程序的文档来确定可能的操作，但这是处理公开 COM 接口的旧版应用程序和 Microsoft Office 应用程序的一种非常强大的方法。

### 警告

如果为 VB 项目添加程序集引用，请记住打开 ProjectDemo 上的“我的项目”，转到“编译”选项卡，单击“高级编译选项”按钮，并确保目标框架设置为 .NET Framework 4.0（而不是 .NET Framework 4.0 客户端配置文件）。原因是类库项目自动设置为 .NET Framework 4.0，并且引用程序集和被引用程序集的目标框架必须相同。

“最近”选项卡列出了您最近添加到项目的引用，这是一种便利功能，基于这样的概率：如果您在解决方案中的一个项目添加了引用，可能希望快速将同一引用添加到其他项目。“添加引用”窗口的“浏览”选项卡允许您搜索文件系统中的 *.dll 文件以将其添加为引用。请记住，如果您要引用同一解决方案中某个项目的 *.dll，最好使用“项目”选项卡，它管理依赖项并确保在被引用项目更改时更新您的项目。文件引用无法知道外部 *.dll 是否更改，因为外部 *.dll 在您的解决方案之外。在大多数情况下，如果您引用外部 *.dll，则没有代码，因此项目引用不可能。下一部分将详细介绍项目引用。

### 注意

“新建项目”窗口（CTRL+N）包含 Office 项目类型，可帮助您开始生成 Microsoft Office 应用程序。

## 管理程序集引用

偶尔，您可能希望删除程序集引用，因为它不再必要，或者您不小心添加了错误的引用。在 C# 中，您将打开“引用”文件夹，选择要删除的引用，然后按 DELETE 键。在 VB 中，您将

![](img/57f8685d8b653269d84a489497e4dd61_148_0.png)

图 5-7 VB“我的项目”引用选项卡

通过双击“我的项目”打开“属性”窗口，单击“引用”选项卡，选择要删除的引用，然后单击“删除”。图 5-7 显示了 VB 引用选项卡。

VB 在“引用”选项卡上包含其他功能。例如，您可以单击“添加”来添加引用。您还可以单击“未使用的引用”来删除代码中未使用的程序集的引用。单击“引用路径”允许您指定一个文件夹，VS 将在其中查找您想要引用的程序集。

C# 在“属性”窗口上有一个用于管理引用路径的单独选项卡。当 VS 查找引用的程序集时，它将搜索当前项目目录，然后是“引用路径”中标识的文件夹，然后是“添加引用”窗口指定的程序集列表的文件夹。

## 引用您自己的类库

创建自己的代码库有多种原因。例如，您可能有可重用的代码，或者希望将代码组织到单独的程序集中。为此，您将创建类库项目，然后从其他代码引用这些类库项目。首先，让我们创建一个类库项目，然后从控制台应用程序创建对该类库项目的引用。





在 SolutionDemo 解决方案中，我们将为类库创建一个新项目。右键单击 SolutionDemo 并选择“添加 | 新建项目”。这次，选择“类库”而不是“控制台应用程序”，并将其命名为 ClassLibraryDemo。单击“确定”将向你的 SolutionDemo 解决方案添加一个新的类库项目。现在你的解决方案中将有两个项目。

要使用 ClassLibrary 项目中的代码，右键单击 ProjectDemo 项目并选择“添加引用”。这次，选择“项目”选项卡，其中将包含属于同一解决方案的所有项目。选择 ClassLibraryDemo 项目并单击“确定”。你将看到对 ClassLibraryDemo 的引用出现在 ProjectDemo 项目的“引用”文件夹中。

## 提示

重置重命名项目的引用。你可以通过右键单击项目并选择“重命名”来重命名任何项目。但是，这不会更改物理文件夹名称。如果要更改物理文件夹名称，请关闭解决方案（选择“文件 | 关闭解决方案”），然后更改项目文件夹名称。当你重新打开解决方案时，解决方案资源管理器将无法加载项目。这是因为项目的文件夹名称和项目名称都已更改。要修复此问题，请在解决方案资源管理器中选择项目并打开属性窗口。在属性窗口中，选择文件路径属性，然后键入新更改的路径或单击省略号按钮导航到 .csproj 文件。返回解决方案资源管理器，右键单击未加载的项目，并选择“重新加载项目”。

现在你已经有了对类库的引用，你将想要编写使用类库中对象的代码，这将在下一部分中介绍。

## 在类库中使用代码

要使用类库代码，你需要确保已添加对类库的引用。如果使用 C#，可以添加 using 指令；在 VB 中，可以添加 Imports 指令，这样你就可以在不完全限定类型的情况下使用类库中的类型。

引用类库程序集并妥善管理命名空间后，你可以使用类库类并实例化这些外部引用的对象，访问或调用其成员，就像它们是你自己的程序集中的代码一样。

.NET CLR 将负责确保你对类库对象的调用在幕后透明地工作。前一部分向你展示了如何从一个项目创建对另一个项目的引用，从而允许编译器找到另一个程序集。本节将解释如何编写指定要使用的类库中哪些对象的代码。

假设你正在构建一个教育应用程序，你可能有一个帮助你跟踪学生的类库。为了便于此场景，你可以将 ClassLibraryDemo 项目中的 Class1.cs 或 Class1.vb 文件重命名为 Student.cs 或 Student.vb。如果在执行此操作时使用 C#，VS 会询问你是否要将类文件名从 Class1 更改为 Student。VB 会自动更改类名，而无需询问。这是保持类和文件名同步的一种便捷方式。通常每个文件只创建一个类。清单 5-1 显示了重命名并添加代码使其可用后的新学生文件。

## 清单 5-1 类库代码

```
C#:
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace ClassLibraryDemo
{
    public class Student
    {
        public List<int> GetStudentGrades(string studentName)
        {
            return new List<int> { 80, 100, 95 };
        }
    }
}
VB:
Public Class Student
    Public Function GetStudentGrades(ByVal studentName As String) As List(Of Integer)
        Dim intList As New List(Of Integer)
        intList.Add(80)
        intList.Add(100)
        intList.Add(95)
        Return intList
    End Function
End Class
```

就当前讨论而言，清单 5-1 的重要部分在于 Student 是 ClassLibraryDemo 命名空间内的一个类。你需要记住该命名空间，以便从调用代码获取对 Student 实例的引用。清单 5-2 演示了如何操作。请记住，VB 命名空间被隐式设置为 My Project 页面上定义的命名空间设置，默认为项目名称。

## 清单 5-2 调用类库代码的应用程序代码

```
C#:
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

using ClassLibraryDemo;

namespace ProjectDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            string studentName = "Joe";
            Student myStudent = new Student();
            List<int> grades = myStudent.GetStudentGrades(studentName);

            Console.WriteLine("Grades for {0}:", studentName);
            foreach (int grade in grades)
            {
                Console.WriteLine(" - " + grade);
            }

            Console.ReadKey();
        }
    }
}
```

```
VB:
Imports ClassLibraryDemo

Module Module1

    Sub Main()
        Dim grades As List(Of Integer)
        Dim studentName As String = "Joe"
        Dim myStudent As New Student

        grades = myStudent.GetStudentGrades(studentName)

        Console.WriteLine("Grades for {0}:", studentName)
        For Each grade In grades
            Console.WriteLine(" - " & grade)
        Next
        Console.ReadKey()
    End Sub
End Module
```

清单 5-2 中需要引起你注意的一项是 using 指令（VB 中为 Imports），它指定你可以在不完全限定类型的情况下使用 ClassLibraryDemo 命名空间中的类型。之后，你可以看到清单 5-2 如何创建 Student 和 myStudent 的实例并调用 GetStudentGrades。

> **提示**
>
> 清单 5-2 中对 Console.ReadKey 的调用会导致程序执行停止，直到用户在键盘上按下一个键。如果没有 Console.ReadKey，程序将完成 Main 方法，这会在你有机会看到输出之前关闭应用程序。

接下来，你将想要编译代码以查看语法是否正确，然后运行程序以查看其是否正常运行。下一部分将解释编译和运行在 VS 中的工作原理。

## 编译应用程序

你将在“生成”菜单中找到多个编译选项。由于选项众多，并不总是直观地知道应该使用哪个选项。这些选项的范围既可以是当前项目，也可以是整个解决方案。菜单的上半部分适用于整个解决方案，第二部分是上下文相关的，适用于当前选定的项目。以下各部分将描述每组选项，包括针对项目和解决方案的生成、重新生成和清理。

## 生成解决方案/项目

生成通常意味着运行编译器来编译源代码文件。有时生成不仅仅包含编译。例如，如果你正在编写 ASP.NET 应用程序，VS 将根据页面上的 Web 控件生成代码，然后将生成的代码与常规代码一起编译。因此，使用“生成”一词比“编译”更准确。

在正常生成期间，VS 只会生成项目或解决方案中过期的项目。更具体地说，只有有更改和编辑的项目才会被重新生成，而未触动的项目将按原样重用。在正常开发期间，生成通常是最快的选项，因为仅生成过期的项目意味着可能有不需要生成的项目。但是，请注意，你偶尔需要生成所有内容，以确保你不会意外地使用旧代码。

## 重新生成解决方案/项目

重新生成执行与生成相同的操作，只不过它强制生成属于项目或解决方案的所有项目。重新生成的原因包括确保你编写的新代码与现有代码协同工作、为部署创建全新生成，以及在正常生成无法工作时确保重要项目被生成。

许多开发人员（包括我自己）喜欢在开始工作前每天早上从源代码控制中拉取最新更改到解决方案中。这确保了解决方案中的当前代码将与源代码控制中的内容一起生成。这使得本地解决方案中的代码与源代码控制中的代码不会相差太多。

在部署应用程序之前，你将想要执行重新生成以确保所有代码都能生成。根据你的流程，你将在部署前测试刚刚重新生成的代码。重新生成确保你正在准备部署的应用程序是最新的。

有时你的正常生成无法正确工作，或者你发现的错误似乎与你已经编写的代码相关。虽然 VS 是一个出色的工具并管理项目之间的依赖关系，但仍有复杂的情况会导致无法正确生成所有内容。在这种情况下，你可以尝试重新生成，它会强制生成项目或解决方案的所有项目。

重新生成需要更多时间来执行，因为项目中的所有项目都必须重新生成。如果你有一个小型项目，可能不会注意到差异。但是，如果你有一个包含几十个项目的相当大的解决方案，全天持续的重新生成模式可能会影响你的生产力。对项目的重新生成通常比对项目的生成工作量不大，但可能存在一些边缘情况，时间差异会很明显。对解决方案的重新生成最有可能引起你的注意。话虽如此，每个版本的 VS 都在逐步改进生成过程的性能，因此你应该将性能解释为生成和重新生成之间的关系，而不是将其视为 VS 与任何其他工具相比的声明。

## 清理解决方案/项目

清理操作将删除项目输出，其中包括生成过程产生的 *.dll、*.exe 或其他项目。你通常会执行清理操作以确保所有输出都是最新的，或获取项目的较小副本。





通常，完全重新生成可确保您拥有最新的输出。您也可以执行清理操作以确保移除所有输出，然后执行生成以查看创建了哪些输出。这可能会让您了解解决方案生成是否包含了所有项目。在正常情况下，VS 会为您管理所有依赖项，如下一节所述。但是，在高级场景中，一些开发人员可能会偶尔更改这些依赖项。清理是一款帮助您了解项目是否真的正在生成的工具。从实际角度来看，这种情况很少见，您可以检查文件日期来了解同样的情况，但清理是您可以采取的另一条路径。

清理更常见的用途是从项目中移除输出以使其更小。您可能想要压缩项目或解决方案并通过电子邮件发送给另一个人，这要求您尽量减小附件大小。虽然代码文件通常压缩效果很好，但 *.dll 和 *.exe 文件即使添加到压缩文件中也会占用一些文件空间。如果在压缩文件之前执行清理，您将使用少得多的文件空间。

## 管理依赖项和生成顺序

依赖项向 VS 说明给定项目为正常运行所依赖的其他项目。本章示例中，ProjectDemo 项目引用 ClassLibraryDemo 并使用 ClassLibraryDemo 中的代码。因此，ProjectDemo 对 ClassLibraryDemo 存在依赖项。VS 会自动添加此依赖项，这很好，因为当 VS 生成解决方案时，它会保持所有项目处于最新状态。VS 管理一个依赖项树。每当您执行重新生成时，VS 会查看依赖项树并生成所有没有依赖项的项目。然后，VS 生成依赖于上一组重新生成项目的所有项目。此过程将持续进行，直到整个解决方案重新生成完毕，并且树顶部的所有项目都引用所有被引用项目的更新版本。

您可以通过在“解决方案资源管理器”中右键单击项目或解决方案并选择“项目依赖项”来手动管理依赖项。图 5-8 显示了“项目依赖项”窗口。

在“项目依赖项”窗口中，您可以从下拉列表中选择要为其设置依赖项的项目。有一个项目列表，您可以在其中设置依赖项。如图 5-8 所示，ProjectDemo 项目对 ClassLibraryDemo 存在依赖项。VS 已自动创建此依赖项。

项目依赖项直接影响项目的生成顺序。如果您还记得之前的讨论，被依赖的项目将在依赖它们的项目之前生成。从图 5-8 所示的“项目依赖项”窗口中，您可以单击“生成顺序”选项卡来管理生成顺序。您也可以通过在“解决方案资源管理器”中右键单击项目或解决方案并选择“项目生成顺序”来访问“生成顺序”选项卡。您可以在图 5-9 中看到“生成顺序”选项卡。

![](img/57f8685d8b653269d84a489497e4dd61_155_0.png)

## 图 5-8 项目依赖项窗口

![](img/57f8685d8b653269d84a489497e4dd61_155_1.png)

## 图 5-9 项目生成顺序选项卡

## 注意

除非您非常了解自己在做什么，否则请勿更改项目依赖项。后果可能很严重，因为在大型项目中修复依赖项可能需要很长时间。VS 提供的自动依赖项管理非常可靠，您应尽可能依赖它。

## 管理编译设置

项目属性页包含一个用于编译器设置的选项卡。您为每个单独的项目设置编译器设置。图 5-10 显示了 C# 选项卡，您可以通过双击项目上的“属性”文件夹来打开它。其中一些设置是高级主题，超出了本书的范围。例如，本书不讨论 COM Interop、非安全代码生成或序列化程序集。我将简单提及这些设置并简要说明，以便您在将来遇到这些场景之一时知道它们存在。

DEBUG 和 TRACE 编译常数使您能够分别使用 Debug 和 Trace 类，它们是 .NET Framework System.Diagnostics

![](img/57f8685d8b653269d84a489497e4dd61_156_0.png)

图 5-10 C# 编译器选项

命名空间的成员。您还可以通过将自己的常数作为逗号分隔的字符串列表添加到“条件编译符号”框中，来生成依赖于自定义常数的代码。

C# 允许您编写被归类为非安全的代码，这意味着您可以在非安全上下文中使用指针和其他功能。非安全代码仍然是托管代码（由 CLR 托管）。但是，CLR 无法验证代码是否安全，因为非安全代码可能包含指针。这是一项高级功能，且该框未选中，确保您必须选中它才能启用此类编码。

所有警告消息都与某个级别相关联，且警告级别默认设置为 4，这包括所有编译器警告。将其设置为较低级别将禁止显示该级别或更高级别的所有警告。您还可以通过在“禁止显示的警告”框中将特定警告添加为逗号分隔的列表来禁止特定警告。您真的不应该禁止警告，因为此设置可能会掩盖否则难以检测的错误。

生成应用程序时，即使存在警告，您的程序也会运行，但如果编译器遇到错误，则不会运行。有时警告非常重要，您可能希望将其视为错误，“将警告视为错误”部分为处理警告即错误场景提供了灵活性。

应用程序的输出路径默认为 Debug 生成的项目文件夹下的 bin\Debug，以及发布生成的 bin\Release。如果需要，您可以更改此位置。选中“XML 文档文件”会导致从代码中提取 XML 文档注释到您指定的 XML 文件中。选中此框会增加生成过程的时间，因此在进行大部分编码的 Debug 生成期间，您不一定希望将其保持开启。XML 文档文件可以作为输入提供给第三方工具，这些工具会自动为您生成技术文档。

仅当您要生成由 COM 应用程序调用的 .NET 程序集时，才会选中“注册 COM Interop”框。

如果您正在对程序集中的类型进行 XML 序列化，可以打开“生成序列化程序集”以加快序列化过程。

C# 在“生成事件”选项卡上还有一组设置。您可以为每个项目在生成之前或之后运行代码。您可以设置生成发生的条件，可以是始终、生成成功时，或仅在发生更新时。生成事件具有一组您可以访问的宏，可提供有关当前生成过程的信息。

VB 在其“编译”页上具有特定于 VB 编译器的选项，如图 5-11 所示。

![](img/57f8685d8b653269d84a489497e4dd61_158_0.png)

## 图 5-11 VB 编译选项页

VB 和 C# 编译器选项大多相似，但 Option Explicit、Option Strict、Option Compare 和 Option Infer 除外。在 VB 中，可以关闭使用前的变量声明。当 Option Explicit 开启时，您必须在使用前声明任何变量。默认情况下，您也可以将任何类型赋值给另一个类型，但如果打开 Option Strict，它将强制您使用执行从较大类型到较小类型转换的代码，这通常称为缩小转换。

Option Compare 导致字符串以二进制方式进行比较。但是，使用不同语言时，您可能希望将 Option Compare 更改为文本，以便比较会考虑影响字符串比较的区域性特定问题。Option Infer 允许变量根据分配给它的内容推断其类型，而不是显式声明变量类型。以下是变量推断类型的示例：

```
Dim studentName = "Joe"
```

在此示例中，“Joe”的类型显然是 String。由于 Option Infer 已开启，此语法有效，studentName 成为 String，因为这是所赋值的值的类型。





## 使用类视图导航项目

使用项目的另一种方式是通过类视图，它允许您通过代码的逻辑布局查看解决方案和项目工件。在 C# 中，您可以按 CTRL-W, C 打开类视图，或从“视图”菜单中选择“类视图”。在 VB 中，您可以按 CTRL-SHIFT, C 打开类视图，或选择“类视图” | “其他窗口” | “类视图”。图 5-12 显示了类视图窗口。

在类视图中，您有一个从项目开始、包含引用和命名空间，并包含这些命名空间下的类的节点层次结构。在每个类下，您有基类型，其中包含从该特定类派生的基类列表和已实现的接口。请注意我在图 5-12 中选择了 Student 类，它在底部窗格中显示了类的成员。

如类视图工具栏所示，您可以创建新文件夹，使用箭头在层次结构中向上或向下导航，或选择要在层次结构中显示的选项。还有一个带有对象图形的按钮，指示如何创建类图，这将在下一节中讨论。

![](img/57f8685d8b653269d84a489497e4dd61_159_0.png)

图 5-12 类视图窗口

## 使用类设计器

在处理项目时，有时拥有项目内容的高层次视图会很有帮助，尤其是当项目是由他人创建且您之前未使用过该项目时。类设计器可以提供帮助。除了代码可视化之外，类设计器的另一个功能是为您提供一个基本工具来自行进行一些设计。我们将首先查看现有类的可视化。

### 类设计器可视化

每当您在解决方案资源管理器中选择一个项目时，您将看到类设计器按钮出现在解决方案资源管理器工具栏中。类设计器按钮也出现在类视图窗口中。单击“查看类图”将生成解决方案中类的图表，如图 5-13 所示。

如图 5-13 所示，VS 生成一个名为 ClassDiagram1.cd 的新文件，其中包含代码的可视化表示。您可以看到属性窗口已打开，允许您查看有关所选 `Program` 类的信息。此外，类详细信息窗口提供有关 Program.cs 类成员的其他详细信息。图 5-13 是一个包含单个类和单个方法 Main 的最小图表，如果当前项目中有更多类，您将看到所有类。这可能是帮助您了解现有代码库的好方法。

除了代码可视化之外，您还可以使用类设计器进行一些轻量级设计，这将在下一节中讨论。

### 类设计器代码生成

类设计器允许您以图形方式生成代码。在图 5-13 的左侧，您将看到一个名为“工具箱”的选项卡。将鼠标悬停在该选项卡上，您将看到一组代码项图片，例如类、枚举、继承等。图 5-14 显示了使用工具箱项增强现有图 5-14 图表的结果。

在图 5-14 中，您可以看到工具箱，其中包含可添加到类图的项类型选项。每个工具箱项都与您通常会编写的某种代码相匹配。类图本身还有其他项，包括名为 Staff 的抽象类、名为 Teacher 的普通类、Teacher 从 Staff 派生的继承关系，以及从 Program 到 Staff 的关联。

![](img/57f8685d8b653269d84a489497e4dd61_161_0.png)

图 5-14 使用类设计器生成代码

要创建新对象，请将对象从“工具箱”拖放到类设计器画布上；您将看到类似于图 5-15 的输入窗口。

图 5-15 中的“新建抽象类”窗口是您可以添加到图表中的大多数类设计器对象的典型示例，您需要在其中填写用于命名类和指定代码将添加到的文件的初始数据。不过，并非所有工具箱选项都以这种方式工作；关联和继承的工作方式是在“工具箱”中选择项，在类设计器中选择线条起始的对象，然后将线条拖动到类设计器中被引用的对象。

您可以修改数据的其他两个位置是“类详细信息”和“属性”窗口。您可以看到我在“类详细信息”中如何添加了 GradePapers 方法。您可以通过在类设计器中单击对象，然后在“类详细信息”中添加成员，自己向对象添加成员。GradePapers 方法还带有用于文档的“摘要”注释以及名为 papers、类型为 List<string> 的参数。

“属性”窗口是上下文敏感的，显示您在类设计器中所选内容的可用选项。在图 5-14 中，类设计器中选中了 Teacher 类，且“属性”窗口中的“摘要”属性填充了注释。清单 5-3 显示了在图形设计器中执行所有这些操作后生成的 Teacher.cs（VB 中为 Teacher.vb）文件的代码。

![](img/57f8685d8b653269d84a489497e4dd61_162_0.png)

图 5-15 向类设计器添加新对象

### 清单 5-3 从类设计器生成的代码

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace ProjectDemo
{
    /// <summary>
    /// Teaches Classes
    /// </summary>
    public class Teacher : Staff
    {
        /// <summary>
        /// Grade student papers
        /// </summary>
        /// <param name="papers">Papers to grade</param>
        public void GradePapers(List<string> papers)
        {
            throw new System.NotImplementedException();
        }
    }
}
```

```
''' <summary>
''' Teaches Classes
''' </summary>
Public Class Teacher
    Inherits Staff

    ''' <summary>
    ''' Grade student papers
    ''' </summary>
    Public Sub GradePapers(ByVal papers As List(Of String))

    End Sub
End Class
```

如清单 5-3 所示，从类设计器生成的代码包括项目属性中指定的默认 using 指令和命名空间。类名 Teacher 与类图中的可视对象相同，GradePapers 方法与“类详细信息”窗口中指定的相同。您还可以看到“属性”窗口中指定的 Teacher 上的注释。您需要做的就是将 C# 中对 throw new System.NotImplementedException 的调用替换为您自己的代码，或在 VB 中将代码添加到 GradePapers。

## 摘要

您现在应该知道如何创建解决方案和项目。您可以设置项目属性并向项目添加新成员。此外，您可以将类库添加到项目中，并从使用这些库的其他项目引用这些类库。如果您更喜欢更正式的设计流程，VS 提供了类设计器，您已学习如何使用它进行可视化和代码生成。下一章将通过展示如何调试代码，在 VS 中的编码过程基础上进行深入。

## 第 6 章 使用 Visual Studio 进行调试

## 关键技能与概念

- 探索可用的调试工具
- 设置断点
- 检查程序状态
- 使用 VS 调试工具解决问题

代码中出现 bug 的频率往往高于我们所希望的。幸运的是，当 bug 发生时，VS 提供了大量帮助。本章将向您展示如何使用 VS 调试器通过设置断点、逐行执行代码和检查程序状态来修复问题。还有一个关于开发时工具的部分，用于检查代码结构。除了设置断点之外，您还将学习如何自定义断点以及如何管理断点列表。然后，您将了解 VS 提供的逐行执行代码的选项。本章还将向您展示查看代码中变量值的多种方法以及可用于检查代码的各种工具。首先，我们将从一些示例代码开始，您可以使用这些代码来练习本章学习的概念。

## 本章示例代码

要展示一个具有真实场景全部复杂性的完整程序，可能需要很多页代码，这对于本章的目的来说可能难以跟随。因此，您将看到的示例模拟了完整应用程序的环境。在执行调试时，您需要在代码中遍历层次结构，其中一个方法调用另一个方法，这可能会根据程序深入多个层级。示例代码将具有多个层级的方法调用，以便您可以了解如何使用 VS 调试代码。

清单 6-1 显示了本章的示例代码。它是一个控制台应用程序，与之前章节中创建的所有应用程序一样。您可以通过选择“文件” | “新建” | “项目”，选择控制台应用程序项目，为项目命名，然后单击“确定”生成项目。清单 6-1 中的应用程序根据客户的特殊折扣百分比以及客户所订购的内容来计算客户的折扣。





## 清单 6-1 示例代码

```
C#: Program.cs
using System;
namespace DebugAndTestDemo
{
    class Program
    {
        static void Main()
        {
            Customer cust = new Customer();
            cust.Discount = .1m;
            Order ord = new Order();
            ord.AddItem(5.00m);
            ord.AddItem(2.50m);
            cust.Order = ord;
            decimal discount = cust.GetOrderDiscount();
            Console.WriteLine("Customer Discount: {0}", discount);
            Console.ReadKey();
        }
    }
}
```

```
C#: Customer.cs
namespace DebugAndTestDemo
{
    class Customer
    {
        public decimal Discount { get; set; }
        public Order Order { get; set; }
        public decimal GetOrderDiscount()
        {
            return Order.Total * Discount;
        }
    }
}
```

```
C#: Order.cs
using System.Collections.Generic;
namespace DebugAndTestDemo
{
    class Order
    {
        private List<decimal> orderItems = new List<decimal>();
        public decimal Total
        {
            get
            {
                decimal amount = 0;
                foreach (var item in orderItems)
                {
                    amount = amount + item;
                }
                return amount;
            }
        }

        public void AddItem(decimal amount)
        {
            orderItems.Add(amount);
        }
    }
}
```

### VB: Module1.vb

```
Module Module1

Sub Main()
    Dim cust As Customer = New Customer()
    cust.Discount = 0.1D

    Dim ord As Order = New Order()
    ord.AddItem(5D)
    ord.AddItem(2.5D)

    cust.Order = ord

    Dim discount As Decimal = cust.GetOrderDiscount()

    Console.WriteLine("Customer Discount: {0}", discount)
    Console.ReadKey()
End Sub

End Module
```

```
VB: Customer.vb
Class Customer
    Property Discount As Decimal
    Property Order As Order
    Function GetOrderDiscount() As Decimal
        Return Order.Total * Discount
    End Function
End Class
VB: Order.vb
Class Order
    Private orderItems As New List(Of Decimal)

    Public ReadOnly Property Total() As Decimal
        Get
            Dim amount As Decimal = 0

            For Each item In orderItems
                amount = amount + item
            Next

            Return amount
        End Get
    End Property

    Sub AddItem(ByVal item As Decimal)
        orderItems.Add(item)
    End Sub
End Class
```

快速查看清单 6-1 中的代码，你会发现这个程序比你在前面章节中遇到的示例更为复杂。要了解正在发生的事情，请从 Main 方法（即应用程序的入口点）开始。Main 中实例化了两个对象，即 Customer 和 Order。

实例化 Customer 后，你可以看到 cust 的 Discount 属性被设置为 .1（10%）。这意味着每个 Customer 实例都可以有独特的折扣金额，如果你想奖励良好的购物习惯，这将很有用。

接下来，你可以看到 Order 的实例化以及对对象引用 ord 后续调用 AddItem。此代码仅添加订单金额，但在实际场景中，它可能是一个带有更多字段以承载订单项具体详细信息的类。Customer 类具有一个 Order 属性，代码随后将我们的 Order 实例 ord 传递给该属性。现在，你拥有一个带有折扣金额的 Customer，并且它引用了我们特定的 Order，而该 Order 反过来包含项目（此处仅出于简洁起见，以项目的金额表示）。

该程序通过在 Customer 实例上调用 GetOrderDiscount 方法来计算客户针对该订单将获得的总货币折扣，然后返回计算出的折扣金额以便随后在控制台上显示。本质上，我们创建了几个对象实例 cust 和 ord，为对象实例提供了所需的数据，并指示对象实例为我们执行一些工作。结果是基于客户订购的项目，为给定客户提供特定的货币折扣金额。

Main 方法中的所有代码都位于调用层次结构的第一级。Customer 和 Order 中的方法和属性位于层次结构的第二级。查看 Order，你可以看到有一个 Total 属性和一个 AddItem 方法。AddItem 将 item 参数添加到其 orderItems 集合中。Total 遍历 orderItems 集合，先计算然后返回所有项目的总和。请注意，Customer 类具有一个 Discount 属性，该属性持有将用作百分比的十进制值。Customer 中的 GetOrderDiscount 方法将 Discount 与 Order 中的 Total 相乘以返回订单的折扣。

研究此示例并理解各种对象之间的关系和通信对你很重要。请注意，每个类都有明确的目的，这与其命名方式相关。类的目的有助于决定该类将拥有什么数据和方法；Order 具有 Total 和 AddItem，而 Customer 类具有 Discount 和 GetOrderDiscount。每个对象与其他对象通信，协作执行任务。例如，计算折扣是 Customer 的职责，因为 Customer 类知道折扣应该是多少（因为我们在 Main 中告诉它折扣是多少）。但是，Customer 必须与 Order 通信，因为 Order 是唯一了解订单项目以及如何计算总计的对象。

虽然我已向你展示了代码并解释了其工作原理，但亲自查看实际运行程序的逻辑流通常很有用。VS 包含各种可视化和调试工具，可帮助你理解逻辑流，这些工具将在下一部分讨论。

## 开发时代码工具

VS 2010 的新功能之一是调用层次结构，它允许你查看哪些代码调用某个方法以及你的代码调用了哪些方法。首先，我将解释调用层次结构为什么重要，然后我将向你展示如何使用它。图 6-1 显示了调用层次结构窗口的外观，随后的讨论将解释调用层次结构功能的动机和用法。

调用层次结构会告诉你关于代码的几件事，包括重用程度、更改的影响以及例程的潜在重要性。为了帮助理解讨论，调用点是调用另一个类成员的代码。例如，在清单 6-1 中，Main 方法是调用点，GetOrderDiscount 方法是被调用的代码。

![](img/57f8685d8b653269d84a489497e4dd61_172_0.png)

图 6-1 调用层次结构窗口

从重用角度来看，对某个方法的许多调用点可能表明该方法相对通用且可重用。虽然调用点数量少可能无法表明方法的可重用性，但零个调用点肯定表明该方法未被使用，并且可能可以删除。

大量调用点也可能表明对方法的更改可能会产生重大影响。查看方法拥有的调用点数量，从传递不同值或查看被调用方法需要进行多少更改的角度来看，可能会很有信息量。

先前的讨论旨在帮助你了解调用层次结构可能有何用处。现在，让我们看看调用层次结构是如何工作的。首先，请记住，调用层次结构是上下文敏感的，这意味着编辑器中具有焦点的任何代码都定义了你的观点。本示例的观点将是 Customer 类中的 GetOrderDiscount 方法，我们想查看 GetOrderDiscount 的调用点以及 GetOrderDiscount 内部哪些语句是调用点。要使用调用层次结构，请在编辑器中右键单击 GetOrderDiscount 方法并选择“查看调用层次结构”，或者在编辑器中选择 GetOrderDiscount 并按 CTRL+K，T。VS 将在图 6-1 中显示调用层次结构窗口。

图 6-1 中的调用层次结构窗口显示了 GetOrderDiscount 方法的“调用到”和“调用自”。“调用到”是指向 GetOrderDiscount 方法的调用点列表。“调用自”是 GetOrderDiscount 内部作为其他类成员调用点的语句列表。

图 6-1 左上角的下拉列表（已选中 My Solution）标识了调用层次结构将查找多远以查找“调用到”和“调用自”调用点。选项为我的解决方案 (My Solution)、当前项目 (Current Project) 和当前文档 (Current Document)，这些选项不言自明。





如果你一直在处理代码并想要更新调用层次结构窗口，请单击“刷新”。每次查看调用层次结构时，所选项都会添加到列表中。你可以使用“移除根”按钮从列表中删除一个项。“切换详细信息窗格”按钮显示和隐藏详细信息窗格，该窗格显示调用站点的代码和位置。在图 6-1 中，Main 方法被选中，它显示了从清单 6-1 中 Customer 的 cust 实例调用 GetOrderDiscounts 的情况。实际代码行也会显示。你可以双击语句以将编辑器导航到该语句的位置。事实上，你可以双击调用层次结构中的任何调用站点，以在编辑器中导航到该调用站点的位置。

调用层次结构显示了你可以通过代码中特定点的所有可能路径。虽然非常有用，但它仅限于提供代码的静态视图，并不提供调试可能需要的对运行中程序的详细洞察。调试时，你通常需要查看特定时间点应用程序的运行状态。以下各节将向你展示调试器的各种功能，这些功能可帮助你检查代码的运行时行为。

## 配置调试模式

默认情况下，VS 会启用调试模式创建项目，该模式指定了使你能够调试应用程序的项目设置。VS 工具栏显示你当前使用的配置设置；单击下拉列表将显示调试和发布配置。发布配置定义了你在部署程序以供生产（实际）使用时想要使用的设置。你还可以创建自定义配置，以便按需设置项目属性。出于本章的目的，我们将使用调试配置。

要了解调试配置为你提供了什么，请确保工具栏中选中了调试配置；为此你需要打开一个项目。然后双击项目的属性文件夹并单击“生成”选项卡，如图 6-2 所示。

图 6-2 显示优化已关闭，并且已定义 TRACE 和 DEBUG。图 6-2 显示了 C# 项目的属性，但在 VB 中，该选项卡称为“编译”。当优化打开时，编译器会对代码进行额外处理，使其更小、更快，并改变代码结构。调试时，你不希望启用优化，因为你需要逐行执行的代码与编译器生成的代码匹配。编译器常量（也称为编译器指令），例如 TRACE 和 DEBUG，由编译器用于启用或禁用代码块。例如，System.Diagnostics 命名空间有一个 Debug 类，只有在定义 DEBUG 时才会工作。

![](img/57f8685d8b653269d84a489497e4dd61_174_0.png)

图 6-2 生成（C#）和编译（VB）属性选项卡

生成你的应用程序，这将生成适合调试的各种文件。要查看这些文件，请在解决方案资源管理器中右键单击解决方案、项目或文件夹，然后选择“在 Windows 资源管理器中打开文件夹”。然后导航到 bin\Debug 文件夹，它应该类似于图 6-3。

![](img/57f8685d8b653269d84a489497e4dd61_175_0.png)

图 6-3 调试输出文件夹

图 6-3 中有四个文件，两个用于应用程序，两个用于支持在调试器中运行。DebugAndTestDemoCS.exe 是可执行控制台应用程序，这可能是你已经预料到的。*.pdb 文件是符号文件，它有助于将代码中的标识符与可执行文件同步，从而更容易使用 VS 调试器逐行执行代码。

有两个文件名中包含 vshost，它们对调试过程至关重要。*.vshost 文件可使你的应用程序在调试期间加载得更快，让你能够使用不同的安全配置测试应用程序，并允许你在调试期间计算表达式。vshost 文件仅用于调试，因此你不应将它们与应用程序一起部署；它们只会占用额外空间且没有实际用途。在 VS 中调试时，你通常希望 vshost 文件就位。你可以在 VS 中配置各种会影响会话并修改 vshost 配置文件的调试器设置。打开属性页并单击“调试”选项卡，如图 6-4 所示。

![](img/57f8685d8b653269d84a489497e4dd61_176_0.png)

图 6-4 调试属性

在图 6-4 中，你可以看到配置设置为调试，平台设置为 x86。平台目标可以是 Any CPU、x86、x64 或 Itanium，具体取决于你正在其上生成应用程序的 CPU 类型。编译器将针对你选择的 CPU 类型执行优化。如果你在 64 位操作系统上运行 VS，则活动解决方案平台可能显示为“活动 (Any CPU)”。

调试选项卡的“启动操作”部分决定调试会话如何开始。启动项目是默认设置，启动外部程序允许你将 VS 调试会话附加到已运行的应用程序，而“使用 URL 启动浏览器”让你调试 Web 应用程序。通常，你只会为桌面应用程序使用启动项目。Web 应用程序的属性页会发生变化，它们会自动在浏览器中运行。

你可以为命令行参数添加一个由空格分隔的值列表。如果你正在构建一个需要从命令窗口或命令脚本运行的应用程序，这种方法对于测试和调试特定命令行配置非常有用。然后，你可以通过读取传递给 Main 方法的 args 数组来读取你在命令行参数文本框中输入的值。

工作目录是程序读取和写入文件的根位置。默认情况下，调试配置的此位置为 bin\Debug，发布配置的此位置为 bin\Release。你可以通过在“工作目录”属性框中输入文件路径来更改工作目录位置。

使用远程计算机是一种高级场景，可让你调试运行在远程计算机上的应用程序。为此，你需要在远程计算机上安装远程调试软件，确保属性窗口“生成”选项卡的输出路径指定了要调试的程序的可执行文件位置，输出文件夹已共享，并且你的应用程序对共享文件夹具有权限。

本书的重点是托管代码，它在 .NET CLR 上运行。VS 有能力调试非托管代码，例如直接与操作系统通信的 C++ 代码。通常，你希望保持“启用托管代码调试”复选框未选中，除非你正在编写与非托管代码（例如 COM DLL 库）互操作的托管代码，并且需要调试两者的能力。VS 将允许你打开 SQL Server 存储过程、设置断点并逐行执行存储过程代码进行调试。如果你需要调试存储过程，请确保选中此复选框。

### 注意

托管代码是指在 .NET 公共语言运行时 (CLR) 上运行的代码。CLR 是一个虚拟机，提供多种服务，例如内存管理、代码执行、垃圾回收、安全性等。与托管代码相反，还有一种称为非托管代码的代码。非托管代码不使用 .NET CLR；相反，它直接在计算机上运行并与操作系统通信。使用非托管代码时，你必须自行管理内存，并编写低级代码以适应 CLR 通常会为你提供的所有服务。你可以使用 VS 编写 C++ 非托管代码，但本书专注于 C# 和 VB，它们生成在 CLR 上运行托管代码的可执行文件。

“启用 Visual Studio 托管进程”设置导致在输出文件夹中生成 vshost 文件。通常，你希望保持此复选框选中，因为前面描述的 vshost 的优势。唯一的例外可能是你遇到一种独特情况，其中 vshost 进程提供的服务与你正在运行的代码冲突，这将是一种高级且罕见的场景。

### 提示

在早期版本的 VS 中，你偶尔会遇到 vshosts 文件的文件权限错误，这是由于文件被锁定所导致的。如果你从另一个 VS 实例附加到正在运行的进程，或者进程以未释放 vshosts 文件锁的顺序不正常关闭，就可能发生这种情况。一种解决方法是取消选中“启用 Visual Studio 托管进程”复选框，重新生成，再次选中该复选框，然后再次生成。你也可以选择重启操作系统，两者任选其一即可。这种情况并不表明 VS 或操作系统存在缺陷，因为应用程序运行时文件锁是必要的。相反，这种情况是代码中存在 bug 或应用程序未正常关闭的后果。

除了属性设置之外，你还可以通过“选项”窗口访问大量选项，你可以通过选择“工具 | 选项”打开该窗口，如图 6-5 所示。





![](img/57f8685d8b653269d84a489497e4dd61_178_0.png)

## 图 6-5 调试选项

如图 6-5 所示，有多种选项可让你配置调试。项目设置与选项设置的主要区别在于：项目设置仅适用于该项目，而选项设置允许你更改所有项目的设置，并在适用时将这些设置应用到你创建的任何新项目。因此，如果你希望所有项目都使用某些默认设置，请先访问选项设置进行配置。选项数量太多，无法在此一一列举，其中许多涉及本书范围之外的高级场景。如果你对某项功能是否可用或是否需要保存设置有疑问，应访问选项窗口查看该功能是否可用。现在你的系统已配置为调试模式，你可以设置断点并启动调试过程。

## 设置断点

断点是代码中你希望程序自动暂停运行的位置，类似于使用家用 DVD 或 Blu-ray 播放器观看电影时按下暂停按钮。一旦程序命中（停在）断点，你就能执行调试任务，例如查看此冻结时间点（程序状态）的变量值、计算表达式，或编辑代码并继续执行。以下内容将向你展示如何在应用程序中创建和管理断点。

## 创建断点

要创建断点，你需要打开一个项目，并在编辑器中打开一个代码文件。一个不错的项目选择是带有清单 6-1 代码的示例应用程序。在 VS 编辑器中，左侧有一个边距。如果你在此边距中单击，VS 将在匹配的代码语句上设置断点。单击代码中的语句使其获得焦点并按 F9 也会设置断点。你将在边距中看到一个红点，匹配的语句会以红色高亮显示，如图 6-6 所示。请注意，你只能在运行时实际会被执行的代码上设置断点。如果你尝试选择不会被执行的代码行（例如命名空间名称定义），红点将不会出现，并且你会在 VS 底部看到一条消息：“无法在此位置插入断点。”

要确保 VS 在断点处停止，应用程序必须以调试模式运行。你可以通过选择“调试 | 开始调试”、按 F5 或单击“开始调试”工具栏按钮（带绿色箭头的那个）以调试模式启动程序。图 6-6 中的断点位于 Main 方法中对 GetOrderDiscount 的调用处。当程序命中断点时，断点行将变为黄色，并且边距中的红点上会出现一个黄色箭头。单击“继续”按钮（即用于启动调试的同一个绿色箭头按钮）或按 F5 将使 VS 恢复执行。随时想要停止调试时，请选择“调试 | 停止调试”，按 F5，或单击“停止调试”工具栏按钮（小蓝色方块）。

![](img/57f8685d8b653269d84a489497e4dd61_179_0.png)

## 图 6-6 断点

**提示**

如果你编写的程序正在执行大量工作，或者工作量很小但陷入了你无意中创建的无限循环，你可以通过选择屏幕上蓝色停止按钮左侧的蓝色垂直条按钮来暂停执行。这样做时，你的程序将在你选择暂停按钮那一刻正在执行的代码行处停止。然后你可以从该点恢复。此按钮的工作方式很像遥控器或个人媒体播放器上的暂停按钮。

## 自定义断点

前面的说明介绍了如何设置位置断点，即在指定的代码行上停止执行。但是，你可以根据各种条件（如命中次数、条件等）使程序停止执行。要查看其他可用选项，请设置一个位置断点，然后右键单击边距中的点以查看上下文菜单。表 6-1 描述了断点上下文菜单中可用的每个断点选项。

你也可以通过单击要中断的方法并选择“调试 | 新建断点 | 在函数处中断”或按 CTRL+D, N 来设置函数断点。

| 选项 | 含义 |
| :--- | :--- |
| 删除断点 | 删除断点。 |
| 禁用/启用断点 | 如果你不想删除断点（因为以后还会用到），可以先禁用断点，然后在想要再次使用时启用它。 |
| 位置 | 当你在边距中单击时会设置此项。你可以通过对话框窗口更改位置的功能。 |
| 条件 | 允许你输入一个表达式，当表达式求值为 true 或变量值发生变化时，程序将停止。该表达式基于你代码中的变量。 |
| 命中次数 | 使程序在该行每次执行指定次数后、命中次数是某个数的倍数时（即每第 n 次）、或命中次数大于或等于某个数时中断。 |
| 筛选器 | 断点仅会针对你设置的任何机器、进程或线程组合命中（导致执行暂停）。 |
| 命中时 | 设置一个跟踪点，将消息打印到输出窗口。该消息可配置为包含各种系统值（如函数、线程等）的输出。你可以通过选择“视图 | 输出窗口”或按 CTRL+ALT+O 在输出窗口中查看消息。你还可以选择在命中断点时运行宏。 |
| 编辑标签 | 你可以将断点与标签关联，以帮助将断点组织成组。 |
| 导出 | 允许你将断点导出到外部 XML 文件。 |

![](img/57f8685d8b653269d84a489497e4dd61_181_0.png)

## 图 6-7 断点窗口

## 管理断点

随着时间的推移，断点可能会在项目的多个位置设置。你可以通过选择“调试 | 窗口 | 断点”在一个中心位置管理所有这些断点，这将显示图 6-7 中的窗口。

断点窗口的大部分功能已在前面说明过，只不过工具栏选项适用于当前选中的所有断点。单击列可对内容进行排序。搜索框可帮助你筛选断点，“在列中”框可帮助聚焦搜索适用范围。工具栏上有导出和导入按钮，分别允许你将断点保存到 XML 文件中以及从 XML 文件中检索断点。双击任何断点将带你前往编辑器中设置断点的位置。右键单击断点将显示一个上下文菜单，其中包含本节已讨论过的选项。

设置断点后，你可以逐行执行代码以查看程序的执行流程，如下一节所述。

## 逐行执行代码

逐行执行代码是以受控方式执行一行或多行代码的过程。在最细粒度级别，你可以逐行执行代码。虽然逐行移动通常是必要的，但也可能很繁琐，因此有方法可以跳过多行代码，使它们静默且快速地执行。

要逐行执行代码，请打开一个项目，设置一个断点，并以调试模式运行直到程序命中断点。此时，你可以执行各种操作，例如单步执行、单步过程和单步退出。表 6-2 说明了可用的逐行执行操作。表中的说明假设已命中断点，执行中的程序当前已暂停，然后再执行单步操作。

| 操作 | 说明 |
| :--- | :--- |
| 单步过程 | 执行当前行中的代码并移动到下一行代码，在那里它再次暂停，等待你的指令。通过选择“调试 | 单步过程”、按 F10 或单击工具栏中的“单步过程”按钮来执行单步过程。你也可以右键单击并选择此选项。大多数 Visual Studio 开发者很快就会记住 F10 快捷键。 |
| 单步进入特定 | 当当前行位于方法调用上时，单步进入会将控制权移动到被调用方法的第一行，执行将在那里暂停。通过选择“调试 | 单步进入”、按 F11 或单击工具栏中的“单步进入”按钮来执行单步进入。F11 是你执行此操作的最快方式。 |
| 单步退出 | 如果你在方法中，可以通过执行单步退出操作返回到调用方。通过选择“调试 | 单步退出”、按 SHIFT+F11 或单击工具栏上的“单步退出”按钮来执行单步退出。请注意，函数内部不会跳过任何代码行；它们仍将按照程序的逻辑运行。你的程序将自动在该函数返回后的代码行处暂停。 |
| 运行到光标 | 有时你想执行一段代码并在某一行停止。你可以设置另一个断点并运行直到命中断点。但是，当你不想保留新断点时，更快的方法是右键单击你想停止的行并选择“运行到光标”。同样，不会跳过任何代码行；程序仅会在到达你放置光标的行时暂停。或者，你可以单击要运行到的行并按 CTRL+F10。如果你不想逐个遍历循环的每次迭代，这特别有用。 |
| 设置下一条语句 | 你可以在不执行跳过代码的情况下，向前或向后跳过多行代码。例如，很容易单步过程一个方法，然后才意识到你实际上想单步进入该方法。除非必要，你不想重新启动应用程序。要返回到该代码行以便单步进入方法调用，请选择边距中的黄色箭头并将其拖回到方法调用处。然后你可以执行单步进入。或者，如果你有一个或多个不想执行的语句，请将边距中的黄色箭头拖到你想下一步执行的语句处。你不会运行这些语句来恢复调试会话。当你使用“编辑并继续”功能时，此技术也非常方便，你可以即时更改程序，尝试不同的编码想法，并立即重新运行这些代码行。请注意，VS 不会将变量重置回初始状态，因此你可能需要手动重置值才能获得预期结果。 |

## 表 6-2 单步操作

单步过程操作执行当前行中的代码并移动到下一行。你可以通过选择“调试 | 单步过程”、按 F10 或单击工具栏中的“单步过程”按钮来执行单步过程。

你现在知道如何逐行执行代码，这很有用。但是，能够查看变量的值并观察其变化是一项重要技能，你将在下一节中学习。





## 检查应用程序状态

应用程序状态是代码中变量的值、当前执行路径，或任何其他能告诉你程序正在做什么的信息。在调试期间，能够查看应用程序状态并将实际发生的情况与你预期的情况进行比较非常重要。VS 提供了各种窗口用于查看应用程序状态，你将在本节中了解这些窗口。

> **注意**
> 
> 在检查应用程序状态时，你需要牢记作用域的概念。当变量在作用域内时，你将能够看到该变量的值。作用域在块内定义。在 C# 中，块由花括号定义，而 VB 使用 begin 和 end 语句定义块。作用域的几个示例涉及类字段和局部变量。私有类字段在该类的所有方法中都在作用域内，但在另一个类中不在作用域内。局部变量在其定义所在的方法的所有语句中都在作用域内，但在其他方法中不在作用域内。另一种情况是 for 循环在其主体中定义了一个变量——该变量在循环主体内在作用域内，但在循环主体外不在作用域内。

## 局部变量和自动变量窗口

局部变量和自动变量窗口显示当前断点处系统中的变量。局部变量窗口提供当前语句可访问的所有变量列表（也称为在作用域内）。自动变量窗口显示当前行和上一行的变量。当 VS 调试会话处于活动状态并在断点处暂停时，你可以从“调试 | 窗口”菜单打开局部变量和自动变量窗口。如果你未重新排列 VS 布局，这些窗口可能已被放置在 Visual Studio 左下角，紧邻输出窗口。

如图 6-8 所示，局部变量窗口显示清单 6-1 中 Main 方法的所有作用域内变量。局部变量窗口是一个粗粒度视图，并且

![](img/57f8685d8b653269d84a489497e4dd61_183_0.png)

![](img/57f8685d8b653269d84a489497e4dd61_184_0.png)

图 6-9 自动变量窗口

列表可能相当长，具体取决于作用域内有多少个变量。你会希望使用局部变量窗口来查找当前算法影响的任何变量。相比之下，图 6-9 显示了自动变量窗口。

请注意，自动变量窗口对当前行和上一行的变量及对象属性提供了更精细的视图。当你需要更有针对性地查看代码中当前发生的情况时，会希望使用自动变量窗口。

## 监视窗口

监视窗口允许你创建要监视的自定义变量列表。你可以从编辑器拖放变量，或在监视窗口中键入变量名。选择“调试 | 窗口 | 监视”将显示四个监视窗口的列表，你可以一次检查四组不同的数据。图 6-10 显示了带有变量的监视窗口。

![](img/57f8685d8b653269d84a489497e4dd61_184_1.png)

图 6-10 监视窗口

局部变量和自动变量窗口有时会因变量过多而变得拥挤，尤其是在代码变得更复杂时，当你感兴趣的变量位于列表底部或相距甚远以至于必须在它们之间滚动时，这会拖慢你的速度。监视窗口的另一个好处是，你可以深入对象以显示值，而无需不断展开树视图。例如，如图 6-10 所示，键入 cust.Order.Total，以查看 cust 实例的 Order 属性的 Totals 属性的结果。此外，你可以通过双击“值”列中显示的当前值，或右键单击变量名并选择“编辑”，在此窗口中编辑变量和属性的值。当值更改时，它会从黑色变为红色，以告知你已发生更改。这种即时编辑值的技术非常方便，尤其是当你发现自己正在将黄色箭头滑动到之前的代码行以重新运行它们而无需重新启动程序时。这些技术应该能为你节省大量时间。

## 即时窗口

在调试期间，键入表达式以查看当前结果通常很有用。即时窗口允许你键入变量名和许多其他类型的语句。你可以通过选择“调试 | 窗口”访问即时窗口，或者它可能在调试期间自动在 VS 右下角为你打开。你可以在图 6-11 中看到即时窗口的使用情况。

图 6-11 中的即时窗口有三条语句，表明你可以读取属性、执行方法或求值表达式。我亲自键入了这些语句，你也可以这样做，编写几乎任何你想要的代码。

在 VB 中求值表达式时，用问号作为语句前缀。2.

![](img/57f8685d8b653269d84a489497e4dd61_185_0.png)

图 6-11 即时窗口

## 调用堆栈窗口

如果你还记得前一节关于设计时工具的内容，调用层次结构窗口为你提供设计时代码的视图。相关地，你还可以通过调用堆栈窗口在运行时查看执行路径。在调试期间，如果你未更改布局且取决于初始 VS 环境设置，你可能会发现调用堆栈窗口已在 VS 右下角与即时窗口相邻的选项卡中打开。否则，你可以从顶部菜单栏选择“调试 | 窗口 | 调用堆栈”来打开此窗口。使用调用堆栈窗口，你可以查看从 Main 到当前执行行的应用程序当前执行路径。图 6-12 显示了调用堆栈窗口。要理解为什么它被称为调用堆栈，请注意每个方法调用都堆叠在其他调用之上，当前方法在顶部，入口点在底部，后续调用位于中间；这就像一叠盘子，最后放入的盘子在顶部。

如图 6-12 所示的调用堆栈窗口中，你可以看到我已进入 GetOrderDiscount 方法。在调用堆栈窗口中双击另一个方法会将你带到调用该方法的调用站点。这是一个非常重要且强大的工具，因为它允许你访问调用代码并在调用站点检查应用程序状态，从而提供有关当前方法被调用之前计算是如何制定的宝贵信息。

## 快速监视窗口

快速监视窗口允许你快速查看表达式。它在编写表达式时提供 Intellisense，允许你重新求值表达式并将表达式添加到监视窗口。你可以通过选择“调试 | 快速监视”或按 CTRL-D, Q 打开快速监视窗口。如果你在编辑器中选中了一个表达式，

![](img/57f8685d8b653269d84a489497e4dd61_186_0.png)

图 6-12 调用堆栈窗口

快速监视窗口将显示该表达式。图 6-13 显示了快速监视窗口的使用情况。

![](img/57f8685d8b653269d84a489497e4dd61_187_0.png)

图 6-13 快速监视窗口

单击图 6-13 所示的“重新求值”按钮，将在“值”区域中显示求值结果。“值”区域仅保留当前表达式。如果要保存表达式，请单击“添加监视”，这将把表达式加载到监视窗口中。请注意，关闭监视窗口将删除你的表达式，但该表达式将成为你可以从中选择的历史记录列表的一部分。

## 使用固定到源监视变量

在调试期间，你可以将鼠标悬停在任何变量上以查看其值，但当你移开鼠标时，带有值的提示会消失。“固定到源”功能更进一步，始终显示该值。要使用“固定到源”，请右键单击变量并选择“固定到源”。或者，你可以在调试器中将鼠标悬停在变量上，然后单击提示中显示的图钉。图 6-14 显示了一个固定的值。

固定值后，你可以继续调试并向上滚动到变量以读取其当前值。除了查看值外，你还可以通过单击将鼠标悬停在固定值上时出现的箭头来添加注释。固定值的注释为“折扣与订单项总和的乘积”。





![](img/57f8685d8b653269d84a489497e4dd61_188_0.png)

## 图 6-14 已固定的值

VS 会在行尾定位已固定的值，如果该值出现在超出屏幕宽度的长行上，你可能看不到该值。幸运的是，你可以点击已固定的值并将其拖动到屏幕上的任意位置。为避免混淆，请记住将已固定的值保持在显示其值的变量附近。

右键单击已固定的值以显示上下文相关的菜单，其中包含“编辑值 | 十六进制显示 | 添加/移除表达式”等选项。图 6-14 展示了我如何添加表达式 `(discount * 100). ToString("P")` 以将值显示为百分比。添加表达式可以使值更易读，或允许你添加相关表达式，以查看值如何即时生成其他计算结果。

你可以将鼠标悬停在已固定的值上并单击 X（关闭图标）来关闭它。

## 使用 IntelliTrace

IntelliTrace 窗口让你查看调试会话期间应用程序中发生的所有更改。在逐行执行代码时，IntelliTrace 窗口会显示调试会话的每个步骤。通过 IntelliTrace 工具栏，你可以设置“诊断事件”或“调用视图”视图。诊断事件允许你按类别或线程筛选。单击 IntelliTrace 窗口中的每个项目，即可查看该时间点的应用程序状态。图 6-15 显示了 IntelliTrace 窗口。

![](img/57f8685d8b653269d84a489497e4dd61_189_0.png)

图 6-15 调试历史记录窗口

如果你跳过了一条更改了变量值的语句，并且需要回退查看跳过之前变量的值，IntelliTrace 将非常有用。图 6-15 展示了这种场景，其中高亮显示的事件“命中断点: Main”允许你查看局部变量或调用堆栈。重要的区别是，显示的值是事件发生时的值，而不是当前时间，这可能是非常有价值的信息。IntelliTrace 的另一个重要应用是检查由其他开发人员或新的 Microsoft 测试和实验室工具生成的 IntelliTrace 日志文件，该工具记录了测试人员的测试会话。

你可以通过选择“工具 | 选项 | IntelliTrace”来配置 IntelliTrace 选项。IntelliTrace 将创建一个日志文件，该文件在 VS 运行期间始终存在。当 VS 停止时，日志文件会被删除，因此在关闭 VS 之前复制此文件非常重要。日志文件的位置在“工具 | 选项”中 IntelliTrace 的“高级”节点上。

如果你从其他开发人员那里接收到日志文件，可以通过选择“文件 | 打开 | 打开新文件”来加载它。然后，你可以查看调试历史记录，以查看会话期间每个事件的应用程序状态。

## 使用 VS 调试器解决问题

此前，你已经了解了 VS 工具的工作原理，并掌握了一些调试技巧。本节在你所学的基础上，通过几个实际场景逐步演示如何使用 VS 调试器解决问题：查找和处理错误数据以及修复空引用。该程序本身并不复杂，但包含足够的逻辑，足以让你陷入困境，并向你展示如何摆脱困境。首先，我们将查看该程序，然后进行两个错误修复练习。

## 存在错误的程序

本节中的代码包含错误，因此你必须按原样输入代码，或使用本书可从 McGraw-Hill 网站下载的代码。我将描述每段代码，并尽量暂时不泄露所有错误的秘密。稍后，我将引导你完成一个发现过程，以找出并修复错误。该程序是一个搜索应用程序，它获取某人的名，并在客户列表中搜索该人。如果程序找到了正在搜索的客户，它将打印该客户的名和姓。否则，程序将打印一条消息，说明未找到该客户。

该程序分为三个主要部分：一个用于保存客户信息的类、一个用于返回客户列表的类，以及包含运行程序的 Main 方法的类。以下各节将描述这些类中的每一个。

## Customer 类

每当你处理数据时，都会有一个类来保存该数据。由于此应用程序处理客户，自然的方法是使用 Customer 类，如下所示：

```
C#:
public class Customer
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}
```

```
VB:
Public Class Customer
    Property FirstName As String
    Property LastName As String
End Class
```

这是此演示所需的最少信息，你构建的任何类都会有更多属性。请注意，这两个属性的类型均为 string。

## CustomerRepository 类

在此程序中，我们创建了一个仅负责处理数据的类。这是一种常见模式，称为仓储模式。以下 CustomerRepository 类具有一个返回 Customer 对象列表的方法：

```
C#:
using System.Collections.Generic;
public class CustomerRepository
{
    public List<Customer> GetCustomers()
    {
        var customers = new List<Customer>
        {
            new Customer
            {
                FirstName = "Franz",
                LastName = "Smith"
            },
            new Customer
            {
                FirstName = "Jean "
            },
            new Customer
            {
                FirstName = "Wim",
                LastName = "Meister"
            }
        };
        return customers;
    }
}
```

```
VB:
Public Class CustomerRepository
    Public Function GetCustomers() As List(Of Customer)
        Dim customers As New List(Of Customer) From
        {
            New Customer With
            {
                .FirstName = "Franz",
                .LastName = "Smith"
            },
            New Customer With
            {
                .FirstName = "Jean "
            },
            New Customer With
            {
                .FirstName = "Wim",
                .LastName = "Meister"
            }
        }
        Return customers
    End Function
End Class
```

GetCustomers 方法返回 List<Customer>（VB 中为 List(Of Customer)）。就本讨论而言，GetCustomers 方法的工作原理无关紧要。此类方法可以轻松地从数据库、Web 服务或其他对象中获取客户。为简单起见，GetCustomers 使用 Customer 对象初始化一个 List。此方法中特别重要的部分是 FirstName 属性设置为 "Jean " 的客户。请注意名称后面追加的空格，这是使该场景按设计运行所必需的（即，故意创建一个错误）。同样显而易见的是，FirstName 属性设置为 "Jean " 的 Customer 对象也没有 LastName。

## 带有错误的程序

以下是一个使用 CustomerRepository 获取 Customer 对象列表的搜索程序。逻辑将遍历结果，检查结果是否等于搜索词。当结果相等时，程序将打印客户的全名。如果未找到匹配的客户，程序将指示未找到客户：

```
C#:
using System;

class Program
{
static void Main()
{
var custRep = new CustomerRepository();
var customers = custRep.GetCustomers();
var searchName = "Jean";
bool customerFound = false;

foreach (var cust in customers)
{
    // 1. First Bug
    if (searchName == cust.FirstName)
    {
        Console.WriteLine(
            "Found: {0} {1}",
            cust.FirstName,
            cust.LastName);
        customerFound = true;
    }
}

if (!(customerFound))
{
    Console.WriteLine("Didn't find customer.");
}

Console.ReadKey();
}
```

### VB:

```
Module Module1

Sub Main()
    Dim custRep As New CustomerRepository

    Dim customers As List(Of Customer)
    customers = custRep.GetCustomers()

    Dim searchName As String = "Jean"
    Dim customerFound As Boolean = False

    For Each cust As Customer In customers
        ' 1. First Bug
        If (searchName = cust.FirstName) Then

            Console.WriteLine(
                "Found: {0} {1}",
                cust.FirstName,
                cust.LastName)
            customerFound = True

        End If
    Next
```





```vb
If (customerFound = False) Then
    Console.WriteLine("Didn't find customer.")
End If

Console.ReadKey()

End Sub

End Module
```

请注意，searchName 变量被设置为 "Jean"。在循环中，searchName 与每个 Customer 实例的 FirstName 属性进行相等性比较。程序运行时的输出如下：

未找到客户。

本应发生的情况是程序应找到匹配的记录并将其打印出来，但实际情况并非如此。这里存在第一个 bug，后续讨论将描述如何使用 VS 调试器查找 bug 的原因。

## 查找 bug

此时，我们知道存在一个 bug，并且可以重现，这意味着我们可以使用 VS 进行调试并找到问题的原因。在这种情况下，程序表示它没有找到 Customer 记录，换句话说，没有 FirstName 为 Jean 的记录。然而，我们确切知道数据中确实包含一个 FirstName 为 Jean 的客户。我们需要找出程序为什么找不到它。以下步骤展示了 VS 调试器如何帮助隔离问题。

- 1. 首先在 Main 方法的 foreach 循环上设置断点。这并非随意决定。相反，考虑到问题的性质，我选择了程序中可能开始提供问题线索的部分。查看程序，程序可能找不到 searchName 的一个原因是我们没有获取数据，导致程序不执行 foreach 循环的主体。

- 2. 按 F5 在调试模式下运行程序。这将执行程序并在 foreach 循环处停止，从而可以查看程序状态。

- 3. VS 命中断点后，将鼠标悬停在 customers 上查看是否有值。你会发现 customers 确实有三个值。存在 customers 这一事实表明 foreach 循环正在执行，我们已排除这种可能性。

- 4. 接下来，在 if 语句上设置断点，右键单击断点，并按如下设置条件：

C#:
```
cust.FirstName == "Jean"
```

VB:
```
cust.FirstName = "Jean"
```

这里的目标是查看当 if 语句找到与 searchName 匹配的记录时会发生什么。此时，我们假设数据中确实存在 Jean。在处理小型程序时，可以使用 Autos、Locals 或 Watch 等窗口来查找此记录。但是，许多实际场景会给你一个包含更多记录的列表。因此，与其浪费时间逐个查看几十条记录，不如使用 VS 调试器快速查找记录。请记住，最好的计划也不一定总能成功，如你很快就会看到，但首要的是先采取最有效的步骤。设置条件断点演示了如何设置条件，以避免因逐步执行循环而浪费时间。

- 5. 按 F5 运行程序。你预期会命中断点，但不会发生。困惑吗？我们知道逻辑没有问题，因为 if 语句的条件是一个简单的相等运算符。也许我们已经查看了数据库或数据来源，但在此场景中，Jean 肯定在数据中。然而，这说明了一个常见问题：你所使用的数据质量不尽如人意。

- 6. 这次，按如下更改 if 语句上的断点条件并重新运行程序：

C#:
```
cust.FirstName.Contains("Jean")
```

VB:
```
cust.FirstName.Contains("Jean")
```

请记住，我们怀疑数据有问题，因此对字符串调用 Contains 假设数据中的名称周围可能有一些多余的空白字符或其他字符。将鼠标悬停在 cust.FirstName 上，或在调试窗口之一中查看 cust，以验证它是你要查找的记录。此断点将在任何包含字符序列 "Jean" 的记录上暂停，例如 Jean-Claude。因此，你可能会有多个不是你想要的匹配项。好处是你必须查看的记录数量少得多，可以节省时间。如果有多条记录，可以按 F5，断点将在每条记录上暂停，从而允许你检查值。在此示例中，记录集非常小，因此我们立即命中了正确的记录。

- 7. 按 F10 逐过程执行 if 条件。这将告诉我们条件是否被正确求值。在此示例中，VS 不会进入 if 语句，而是移动到 if 语句的末尾，这意味着 searchName 和 cust.FirstName 不相等。这意味着你需要更仔细地查看 cust.FirstName，以了解数据中的问题是什么。

- 8. 接下来，我们将使用几个 VS 调试器工具来检查 cust.FirstName 并找出相等性检查为什么不起作用。打开即时窗口 (CTRL-D, I) 并执行以下表达式：

```
cust.FirstName
```

这将返回：

```
"Jean "
```

在这里，你可以看到结果有一个尾随空格——脏数据。显然，"Jean" 不等于 "Jean "，因为数据中有额外的字符。可能会出现各种不可打印字符，VS 也能在此提供帮助。

- 9. 打开内存窗口 (CTRL-D, Y)，将 cust.FirstName 键入地址框，然后按 ENTER。这将显示变量内存位置处的数据的十六进制表示形式，如图 6-16 所示。

内存窗口的布局从左侧的地址开始，向下滚动到 cust.FirstName 变量中的数据首次出现的行。中间是数据的十六进制表示。最后一列是可读的

![](img/57f8685d8b653269d84a489497e4dd61_196_0.png)

图 6-16 内存窗口

表示数据的列，其中任何没有可读表示的字符都显示为点。你可以在第三列的第一行看到 “.J.e.a.n.”。.NET 字符是 16 位 Unicode，字符的数据仅填充第一个字节，导致第二个字节设置为 00，从而导致你在第一列中看到字符之间的点。如果数据使用另一种字符集，例如日文汉字，你将看到字符两个字节中都有数据。第二列中此数据的十六进制表示为 “00 4a 00 65 00 61 00 6e 00 20”。查看 Unicode 表示，你可以在 http://unicode.org/ 上找到它，你会看到字符的十六进制和可视表示相匹配。

你可以看到，我在图 6-16 中第二列第一行末尾高亮显示了 00 20，这证明 Jean 后面跟着一个 Unicode 空格字符。了解这些信息可能有助于你与负责此数据的人共享信息，让他们知道数据中存在多余的空格。某些计算机或软件系统甚至可能使用其他类型的字符，也许是用于分隔数据的初始分隔符，并意外地将分隔符和数据一起保存。

## 修复第一个 bug

虽然你可能有糟糕的数据，而且这可能不是你的错，但通过修复数据源来修复问题的前景往往是难以捉摸的，这意味着你需要在代码中应用修复。在本节中，我们将应用一个修复。但是，我们会在解决方案中加入一个复杂的转折，即在修复第一个 bug 时发现一个新 bug。其目的是双重的：一是说明现实世界中给定代码通常存在多个问题的事实，二是展示你在编写自己的代码时会遇到的完全不同类型的 bug。以下步骤将引导你完成修复以及随后发现新 bug 的过程：

- 1. 按 SHIFT+F5 停止之前的调试会话。

- 2. 通过注释掉 foreach 循环的内容并替换为保护数据免受多余空格影响的代码来实现修复，如下所示：

```
C#:
var firstName = cust.FirstName.Trim();
var lastName = cust.LastName.Trim();
if (searchName == cust.FirstName)
```



```
{
    Console.WriteLine(
        "Found: {0} {1}",
        firstName,
        lastName);
    customerFound = true;
}
VB:
Dim firstName As String = cust.FirstName.Trim()
Dim lastName As String = cust.LastName.Trim()
If (searchName = cust.FirstName) Then
    Console.WriteLine(
        "Found: {0} {1}",
        cust.FirstName,
        cust.LastName)
    customerFound = True
End If
Next
```

请注意，修复方法是使用 string.Trim 方法从数据中删除多余的空格，并将清理后的结果分配给局部变量。Trim 默认使用空格字符，但具有重载，允许您指定不同的字符，以防您在图 6-16 中看到的实际字符不是空格。其余逻辑使用带有清理数据的变量。

- 3. 按 F5 运行程序，看看修复是否生效。不幸的是，由于发生了一个新错误：NullReferenceException，您被迫停止。与会给您错误数据的运行时错误不同，VS 在代码中发生异常时会大大帮助您中断。下一节将更详细地描述此错误（NullReferenceException），并提供信息，帮助您在程序中发生该问题时进行处理。

## 调试和解决 NullReferenceException 问题

在代码中遇到 NullReferenceException 是一种常见情况，值得讨论，以帮助您有效地处理这些问题。如前一节第 3 步所述，VS 在运行程序时会在 NullReferenceException 处暂停。在此示例中，VS 在清理 LastName 属性的行上暂停，此处重复以方便您查看：

```
C#:
var firstName = cust.FirstName.Trim();
var lastName = cust.LastName.Trim();
```

```
VB:
Dim firstName As String = cust.FirstName.Trim()
Dim lastName As String = cust.LastName.Trim()
```

如果您记得，在 FirstName 和 LastName 属性上调用 Trim 的原因是为了在对数据执行进一步操作之前清理数据。虽然我们关心的是 FirstName，但我们也在 LastName 上调用了 Trim，以帮助防止那里也出现无效数据，以防万一。以下步骤将向您展示如何使用 VS 分析当前情况并对适当的修复做出有效决策。

- 1. 如果 VS 未运行，请重新启动程序并让它运行，直到 VS 在 NullReferenceException 处暂停。

- 2. 将光标悬停在 cust.LastName 上以查看值。或者，您可以查看调试窗口之一以查看值。观察 LastName 为 null。

这是分析中的关键点，即找到为 null 的值。很明显 cust 不是 null，因为上一条语句（清理 FirstName）在没有错误的情况下执行了，通过检查 firstName 变量可以验证这一点。此示例使查找 null 值变得非常容易，因为它发生在 VS 暂停的行上。在更具挑战性的情况下，您可能正在将对象传递给第三方库中的方法，而您没有该代码，VS 将在方法调用所在的行上暂停。在这种情况下，您必须检查传递给方法的值，看是否有任何值为 null。

找到 null 值后，您必须了解代码为何引发 NullReferenceException 错误。null 值是值的缺失，未向变量分配任何内容。如果您尝试引用分配了 null 的变量，将收到 NullReferenceException。这很合理，因为您正在尝试对没有定义的变量执行操作。在此示例中，LastName 为 null，但我们仍然通过调用 Trim 方法来引用 LastName。这不合逻辑，因为没有可修剪的字符串；字符串变量设置为 null。

您希望引发 NullReferenceException，因为它可以保护您免于在代码中执行无效操作。在找到 null 值并确定原因后，是时候找出值为 null 的原因，以便对修复做出明智的决策。

- 3. 在即时窗口中，键入以下命令：

```
C#:
customers.IndexOf(cust)
```

```
VB:
?customers.IndexOf(cust)
```

这将返回 1，即集合 customers 中当前 Customer 记录 cust 的索引。在尝试在数据中查找此对象时，这将节省大量时间。

- 4. 调试器当前暂停在清理 LastName 的行上，NullReferenceException 就发生在那里，断点上有一个黄色箭头。使用鼠标，将黄色错误拖动到调用 GetCustomers 的行上。我们目前正在尝试回答这个问题：该值在哪里变为 null。如果幸运，我们可以在源头阻止它，并可能发现一个值被意外设置为 null 的 bug。

- 5. 按 F11 进入 GetCustomers 方法。VS 将导航到 GetCustomer 方法的第一行。

- 6. 按两次 F10 以查看返回的值。此示例非常简单，您可以直观地看到数据。但是，在实际场景中，您可能会运行查询数据库或其他数据源的代码，并可能将数据准备为任何潜在调用者都能消化的形式。在第 7 章中，您将了解如何执行数据库查询，但目前我们希望保持简单，以免您分心于与本练习重点（即调试）无关的细节。因此，我们需要检查数据，看它是否是 null 数据的源头，方法是将以下命令键入即时窗口：

```
C#:
customers[1].LastName
```

```
VB:
?customers(1).LastName
```

此外，您可以在调试窗口之一（如 Autos、Locals 或 Watch）中深入探索 customers 集合，检查索引 1 处的 Customer 对象。如果您记得前一序列中的第 3 步，我们感兴趣的 Customer 对象位于索引 1。此结果告诉我们，此 Customer 的 LastName 在数据源中被设置为 null，我们无法阻止它被设置为 null；又是坏数据的一个案例。如果您看到一种趋势，您是正确的：永远不要信任数据，无论它来自前端的用户还是来自后端的数据库。此时，我们拥有修复问题所需的所有信息，并确保不会意外地在 null 数据上调用方法。

按 SHIFT+F5 停止调试。

- 7. 在此示例中，我们将通过在使用变量之前检查 null，然后将 null 替换为默认值来修复问题。注释掉 foreach 循环的内容，并用以下代码替换它：

```
C#:
string firstName = string.Empty;
if (cust.FirstName != null)
    firstName = cust.FirstName.Trim();
string lastName =
    cust.LastName == null ?
    "" : cust.LastName.Trim();
if (searchName == firstName)
{
    Console.WriteLine(
        "Found: {0} {1}.",
        firstName,
        lastName);
    customerFound = true;
}
```

```
VB:
Dim firstName As String = String.Empty
If (cust.FirstName IsNot Nothing) Then
    firstName = cust.FirstName.Trim()
End If
Dim lastName As String
If cust.LastName Is Nothing Then
    lastName = ""
Else
    lastName = cust.LastName.Trim()
End If

If (searchName = firstName) Then
    Console.WriteLine(
        "Found: {0} {1}",
        cust.FirstName,
        cust.LastName)
    customerFound = True
End If
```

此代码以两种不同的方式修复问题，为您提供多种解决问题的方法，具体取决于您偏好的风格。本质上，该解决方案检查 FirstName 和 LastName 属性，看它们是否为 null（VB 中为 Nothing）。如果它们不是 null，我们知道属性具有有效字符串且可以安全使用。否则，我们返回一个空字符串。

在 VB 中，使用 Is 和 IsNot 运算符处理 Nothing，而不是分别使用 == 和 != 来处理 C# null。此外，VB If（相当于 C# 三元运算符）会对 true 和 false 表达式都进行求值，即使 false 条件不执行，也会导致 NullReferenceException。因此，前面的 VB 示例使用了更冗长的 If Then Else 语法。

默认使用空字符串的选择仅适用于此示例。在实际中，您需要查看自己的情况，看是否使用默认值是合理的。例如，null 值的存在可能表示错误条件，您可能更愿意记录该条件并不允许用户继续当前操作。另一种策略可能是跳过此记录，处理所有其他记录，然后向用户显示未处理的记录列表。您可能想使用我这里的任何想法或都不使用来修复问题，但我的观点是，您应该思考处理 null 值对您特定情况意味着什么，而不应认为修复 null 引用 bug 的唯一方法就是我们在这里做的方式。

- 8. 按 F5 运行程序。它将提供以下输出：

```
Found: Jean

Victory!
```




## Summary

您现在可以调试代码了。“开发时代码工具”部分解释了如何在开发时查看代码结构。您学习了如何设置断点以及可用于断点自定义的众多条件。“逐行执行代码”部分解释了如何在应用程序中导航，进入和退出方法，并更改应用程序的可执行位置。您还可以打开多个窗口并检查应用程序的状态。特别是，您学习了如何使用调试历史记录窗口，该窗口可让您查看调试会话各个阶段的应用程序状态。

在下一章中，我们将从纯粹关注使用代码转移到使用 Visual Studio 的功能，这些功能允许您使用 .NET 技术。更具体地说，下一章展示了 Visual Studio 如何使使用数据变得容易。

## Chapter 7

### 使用数据

### 关键技能与概念

- 使用 Visual Studio 2010 处理 SQL Server 数据库
- 使用语言集成查询 (LINQ) 查询数据
- 使用 LINQ to SQL 查询和操作 SQL Server 数据

我们每天做的大部分工作都涉及数据，而我们使用的大部分数据都来自数据库。由于数据在我们的应用程序中至关重要，本章介绍了如何在 Visual Studio 中使用数据。学习本章中的概念非常重要，因为这将影响您编程时所做的所有工作。您还将在本书余下部分中看到许多使用数据的示例，这凸显了数据在软件工程中的重要性。

虽然您可以自由使用任何想要的数据源，但 Microsoft 有多个版本的 SQL Server，从免费的 Express 版本到企业级版本。由于 SQL Server Express 随 Visual Studio 一起提供，我们将在本章和本书余下部分的所有示例中使用它。不用担心；Express 的开发体验与所有其他版本相似，因此您学到的内容将适用于其他版本的 SQL Server。

数据操作非常重要，以至于编程语言中也有用于处理数据的支持，称为语言集成查询 (LINQ)。您可以使用 LINQ 查询多种类型的数据源，无论是对象、XML 还是关系数据。本章将向您展示如何使用 LINQ 从 SQL Server 查询数据。

### 使用数据库

Visual Studio 提供多种用于直接处理数据库的工具。Visual Studio 的免费 Express 版本，例如 Visual C# Express 和 Visual Basic Express，不带有此内置支持。但是，您可以访问 MSDN 并下载免费的 SQL Server Express，以便与 Express 版本一起用于数据库工作。本章中我将向您展示的内容将在 Visual Studio Professional 或更高版本中可用，这些版本包括在 Visual Studio IDE 中直接处理 SQL Server 的支持。

### 服务器资源管理器简介

您不需要打开项目即可执行任何数据库工作。要在 Visual Studio 中开始处理数据库，您需要启动 Visual Studio，然后通过单击

![](img/57f8685d8b653269d84a489497e4dd61_206_0.png)

图 7-1 服务器资源管理器

“视图 | 服务器资源管理器”或按 CTRL+ALT+S 打开服务器资源管理器。如图 7-1 所示的服务器资源管理器，允许您处理数据库、服务器和 SharePoint。服务器可让您访问用于管理操作系统的各种服务，例如事件日志、性能计数器和服务。在开发期间能够在 Visual Studio 中访问这些服务非常方便。例如，如果您需要重新启动操作系统服务，可以快速完成。SharePoint 超出了本书的范围，但服务器资源管理器中相关的部分是顶部的数据连接部分，如图 7-1 所示。

数据连接部分将包含您可以选择和使用的数据库列表。最初，列表将为空，您必须自己添加连接，可以通过右键单击数据连接并配置数据库设置来完成。由于连接到现有数据库的过程与创建数据库的任务类似，我将向您展示如何创建一个全新的数据库，这将在下一节中介绍。

### 创建数据库

本章中的所有示例都将使用我们将在本节中创建的数据库。因此，我们需要创建一个数据库来使用。使用 Visual Studio 标准版及更高版本，您不需要外部工具来创建简单数据库，因为有内置支持可供入门。也就是说，存在高级场景，数据库管理员可能希望使用 SQL Server 工具自己创建数据库，这意味着您只想连接他们创建的数据库。在许多情况下，您可以自己创建数据库以入门。

![](img/57f8685d8b653269d84a489497e4dd61_207_0.png)

图 7-2 创建新 SQL Server 数据库

要创建数据库，请在服务器资源管理器中右键单击数据连接，然后选择创建新 SQL Server 数据库。这将显示创建新 SQL Server 数据库窗口，如图 7-2 所示。

在图 7-2 中，服务器名称是 .\sqlexpress。反斜杠前的点表示当前计算机名称，而 .\sqlexpress 是 SQL Server Express 数据库的名称。服务器名称会有所不同，具体取决于服务器的位置和分配给数据库服务器实例的名称。例如，如果您要将应用程序部署到共享 Web 托管站点，服务器名称可能类似于 sql02.somedomain.com，这是由您使用的托管提供商建立的。

您的身份验证选项包括 Windows 身份验证和 SQL Server 身份验证。这里，我选择 Windows 身份验证，因为它是最简单的选项。此处创建的数据库是本地的，但您可能已在另一位置的服务器上创建了数据库。另一台服务器上的数据库可能有 SQL 登录名，这是另一种身份验证方法。

添加数据库名称后，单击确定以创建数据库。如图 7-2 所示，我们将此数据库命名为 MyShop，表示支持从商店订购产品的客户的应用程序。您将在服务器资源管理器的数据连接下看到新数据库，类似于图 7-1 中的内容。现在您已准备好添加表。

### 添加表

数据库本身将保存我们在前一章中介绍的客户、订单和订单详细信息的数据。数据将保存在我们将在本节中创建的表中。在后续部分中，我将向您展示如何对这些数据执行创建、读取、更新和删除 (CRUD) 操作。现在，您将学习如何创建表。

要创建表，请在服务器资源管理器中右键单击数据库下的表分支，然后选择添加新表；您将看到类似于图 7-3 的表设计器。您的表设计器目前还没有 CustomerID 或 Name 列；这部分内容将在后面介绍。

表设计器允许您添加列并配置每个列和表的数据类型（例如整数、日期、浮点数或字符）和其他详细信息。图 7-3 显示了一个包含两列的表，CustomerID 的数据类型为 int，Name 的数据类型为 nvarchar(50)。确保每个列的 Null 未被选中，以避免本章后面不检查 null 的代码中出现错误。

### 注意

诸如 SQL Server 之类的数据库有自己的类型系统，该系统并不总是与 .NET 类型系统完美匹配。也就是说，有些类型匹配得非常好；例如，SQL int 与 C# int 或 VB Integer 相同。SQL nvarchar(50) 可以与 C# string 或 VB String 匹配。但是，nvarchar 限制为 50 个字符，或括号中指定的任何长度，而 C# string 和 VB String 没有指定大小。SQL 类型的完整讨论超出了本书范围，但您应该意识到 SQL 和 .NET 类型之间存在差异。

![](img/57f8685d8b653269d84a489497e4dd61_208_0.png)

图 7-3 客户表




CustomerID 具有主键符号，该符号通过右键单击列并选择“设置主键”创建。如果你需要复合键（定义键的多个列），而在这个简单示例中不需要，则需按住 CTRL 并单击属于该键的每个列，然后右键单击并选择“设置主键”。

## 注意

使用 LINQ 时（我们将在本章后面讨论），为每个表指定主键至关重要。

除了设置主键之外，将键号设置为自动递增也很有帮助，这样每条插入的记录都会有一个唯一值。如图 7-3 所示，CustomerID 已被选中，且“列属性”已向下滚动到“标识规范”属性。默认情况下，“标识规范”处于折叠状态并设置为“否”。你需要通过选择左侧的箭头展开“标识规范”属性，并通过选择“(是标识)”设置右侧的下拉箭头将值更改为“是”（默认值为“否”）。这还会启用“标识递增”（用于指定每条新记录要添加的数字）和“标识种子”（用于指定第一个数字是什么）。设置“标识递增”的效果是：添加到表中的第一条记录的 CustomerID 值为 1（标识种子），后续记录的 CustomerID 值依次为 2、3、4，以此类推（标识递增）。每条记录中的 CustomerID 值会创建一个用于标识该记录的唯一值，从而简化数据应用程序的编程。

创建表完成后，单击工具栏上的“保存”按钮，并在提示时将表命名为 Customer。

你可以通过在“服务器资源管理器”中打开数据库、导航到 MyShop 数据库的“表”文件夹、右键单击 Customer 并选择“显示表数据”来向 Customer 表添加数据。你将看到类似于图 7-4 的网格，可以在其中输入一些

![](img/57f8685d8b653269d84a489497e4dd61_209_0.png)

### 图 7-4 向表中添加数据

客户数据。请注意，你只需在“名称”列中键入一个名称（替换单词 NULL），无需为 CustomerID 输入值，因为我们已将 CustomerID 列设置为自动递增。

在功能较完善的数据库中，你会有多个表。在 MyShop 数据库中，Customer 拥有 Order。因此，创建一个名为 Order 的新表（如图 7-5 所示），该表包含主键 OrderID、名为 OrderDate 的 datetime 字段以及名为 CustomerID 的 int 字段。

CustomerID 字段的“列属性”中的说明显示为“FK to Customer”。FK 是外键的缩写，用于在父表和子表之间创建关系。下一节将详细介绍什么是外键以及如何创建外键。

## 使用外键关联表

外键允许你在两个表之间建立关系。你可以将此关系视为父/子、主/明细或一对多；每种类比都等效。我将使用父/子。前一节展示了如何创建 Customer 和 Order 表。这两个表之间的关系是：Customer 是父表，Order 是子表。Customer 中的一条记录可以对应 Order 中的多条记录；客户

可以有零个或多个订单。外键可以帮助管理 Customer 和 Order 之间的关系。

创建外键关系的机制是：在子表（Order）中放置外键列，并使该外键列引用父表（Customer）的主键。在此示例中，引用仅通过匹配整数值来实现；如果两个表中的 ID 编号相同，则记录相关联。如图 7-5 所示，Order 确实包含类型为 int 的 CustomerID 列，我们将把此列设置为外键，用于引用 Customer 中的 CustomerID 主键（如图 7-3 所示）。

要在 VS 中创建此外键关系，请右键单击 Order 表中的 CustomerID 列并选择“关系”。我们将创建图 7-6 中所示的外键关系。

接下来，单击“添加”，选择“表和列特定”属性，然后单击选择区域最右侧出现的省略号按钮（在“外键关系”对话框窗口中，只有先单击“(常规)”下方的“表和列特定”，省略号才会出现）。这将打开图 7-7 所示的“表和列”窗口。

![](img/57f8685d8b653269d84a489497e4dd61_211_0.png)

### 图 7-6 管理外键关系

![](img/57f8685d8b653269d84a489497e4dd61_212_0.png)

### 图 7-7 配置外键关系

在图 7-7 所示的主键表下拉列表中，选择 Customer，这将自动选择主键 CustomerID。（注意：如果未出现此行为，请检查是否已按前面所述设置主键列并保存了表更改。）在图 7-7 的“外键表”列表中，你最初会看到 OrderID，即订单表的主键。选择 OrderID 并将其更改为 CustomerID 作为外键列。单击“确定”退出，单击“关闭”以完成外键关系的创建。当你单击“保存”以保存新的外键关系时，将出现类似于图 7-8 的警告消息，列出参与更改的表。选择“是”以对 SQL Server 表进行更改。如果你不想再看到此消息，可以取消选中“警告受影响的表”复选框，但该消息确实充当安全网，以确保你不会意外保存对 SQL Server（VS 2010 的外部产品）的未预期更改。

外键设置完成后，你可以向 Order 表添加一些记录，操作方式与 Customer 表类似，但请记住，由于外键关系，CustomerID 必须与 Customer 表中现有的 CustomerID 匹配。强制子表引用其父表是有益的，因为这维护了数据库的完整性，体现了外键的价值。

![](img/57f8685d8b653269d84a489497e4dd61_213_0.png)

### 图 7-8 外键关系保存警告消息

## 提示

图 7-7 显示了一个可编辑的“关系名称”字段。在许多情况下，你不在乎这个名称是什么，因为它遵循 FK_Child_Parent 的标准约定。但是，有时你在同一组表之间存在多个关系，这意味着 VS 会在名称末尾追加一个递增数字。例如，同一两个表之间的下一个外键关系将是 FK_Child_Parent1。在这种情况下，最好提前规划并将名称更改为有意义的内容，以便你以后能够理解或快速回忆外键正在强制执行哪些关系规则。要了解我所说的“强制执行规则”是什么意思，请在 Order 表中输入一条新记录，但在 CustomerID 列中输入一个 Customer 表中不存在的整数，例如 9999。尝试保存该记录，然后阅读呈现给你的错误消息。

使用多个表时，你可能希望更好地了解数据库结构和关系。在这种情况下，数据库关系图可能会有所帮助。要创建数据库关系图，请在“服务器资源管理器”中的数据库下右键单击“数据库关系图”文件夹，然后单击“添加新关系图”。当收到请求创建数据库关系图对象的信息消息时，单击“是”。在“添加表”窗口中，按住 CTRL 键以便选择多行，单击选择每个表，然后单击“添加”。你将看到类似于图 7-9 的新数据库关系图（你可能会在关系图中看到 Order 出现在 Customer 上方，这没关系；关系图中表的位置



![](img/57f8685d8b653269d84a489497e4dd61_214_0.png)

### 图 7-9 数据库图

符号——连接两个表的线末端的键和无穷大符号——才是重要的)。

如图 7-9 所示，数据库图显示表、列和关系。您可以使用此窗口添加新表和关系。当要创建新表时，右键单击设计曲面，选择“添加表”，并使用可视化设计器配置表，如之前的示例所示。此设计器的有帮助之处在于，与我们之前用来完成同一任务的方法相比，创建外键关系更加容易。要创建外键关系，请单击子表中的外键列，将插入符号拖动到父表，并将插入符号放置在父表的主键上。创建完数据库图后，VS 会提示输入图名称；您可以输入所选名称并单击“确定”以保存图。

数据库图的其他功能包括导航、打印和多个图。当数据库图大于屏幕大小时，请单击数据库图右下角带有四个箭头的符号，并移动鼠标以快速浏览文档。如果要获取图的永久副本，请右键单击并复制到剪贴板，或选择“文件 | 打印”。您还可以向“数据库图表”文件夹添加多个图，以便为您提供多个不同的视图。

除了表和图之外，您还可以添加数据库视图、存储过程、函数、同义词、类型和程序集。这些数据库项目中的大多数用于高级场景，但了解存储过程很重要，我们将在下一部分介绍。

## 添加存储过程

存储过程是用 SQL 编写并作为数据库一部分保存的代码。它是存储在数据库本身中的方法，而不是存储在您的程序代码中；因此称为存储过程。在本节中，我将向您展示如何创建和执行存储过程。本章后面的部分将向您展示如何通过 LINQ to SQL 执行此存储过程（该过程运行数据查询）。

要创建存储过程，请在“服务器资源管理器”中右键单击数据库的“存储过程”文件夹，并选择“添加新存储过程”。您将看到一个编辑器出现，其中包含存储过程的骨架代码。修改代码，使其检索 Customer 表中的所有数据，如清单 7-1 所示。修改模板代码后，单击“保存”，您将看到存储过程出现在“服务器资源管理器”中数据库的“存储过程”文件夹中。

### 清单 7-1 存储过程示例

```
CREATE PROCEDURE GetCustomers
AS
declare @cust_count int
select @cust_count = count(*) from Customer
if @cust_count > 0
begin
    select [Name] from Customer
end
return
```

清单 7-1 声明一个名为 @cust_count 的变量，并运行 select 语句将客户数量 count(*) 分配给 @cust_count。如果 @cust_count 大于 0，则存在客户，存储过程将查询客户名称。教授 TSQL（Microsoft 的 SQL 方言）语法超出了本书的范围，但您可以免费下载 SQL Server 联机丛书，并购买 Dusan Petkovic 编著的 McGraw-Hill 出版的《Microsoft SQL Server 2008：初学者指南（第四版）》（McGraw-Hill/Professional，2008）以入门。

要执行此存储过程，请在“服务器资源管理器”中右键单击数据库中的存储过程，然后单击“执行”。如果客户表中有记录，您将看到类似以下的输出：

```
Running [dbo].[GetCustomers].

Name
-------
Meg
Joe
May
No rows affected.
(3 row(s) returned)
@RETURN_VALUE = 0
Finished running [dbo].[GetCustomers].
```

除了执行之外，您还可以在 VS 中调试存储过程。要调试，请在存储过程的任何行上设置断点，在“服务器资源管理器”中右键单击存储过程，然后选择“逐过程进入存储过程”或按 ALT+F5。如果您需要更多调试帮助，请访问第 6 章以回顾 VS 调试功能。

## 配置数据库选项

VS 有许多数据库配置设置，您可以通过“工具 | 选项”菜单并选择“数据库工具”来查看，如图 7-10 所示。例如，单击箭头按钮展开“数据库工具”，然后选择“表和数据库设计器”后找到的选项之一是

![](img/57f8685d8b653269d84a489497e4dd61_216_0.png)

“阻止保存需要重新创建表的更改”。VS 不允许您将外键更改保存到现有表。但是，取消选中“阻止保存需要重新创建表的更改”后，您将能够将外键更改保存到现有表。

与 VS 的许多其他功能一样，数据库设置多达几十种；如果您已经了解 SQL Server，大多数设置都很直观。其他选项因您拥有的 VS 版本而异，您的“选项”屏幕可能与图 7-10 不同。

既然您知道如何创建数据库、表和存储过程，就需要知道如何从代码中使用数据库。本章其余部分将向您展示如何使用 LINQ 处理数据。首先，我们将通过 LINQ to Objects 查看 LINQ 的基本语法，然后再通过 LINQ to SQL 使用 SQL Server。

## 学习语言集成查询 (LINQ)

LINQ 是一组内置于编程语言（如 C# 和 VB）中的功能，用于处理数据。之所以称其为语言集成查询，是因为 LINQ 语法是语言的一部分，而不是单独的库。本节将通过 LINQ to Objects（用于查询内存中对象集合的 LINQ 提供程序）向您展示 LINQ 的基础知识。好消息是，您在此处学习的语法不仅适用于 LINQ to Objects，还适用于您将遇到的所有其他 LINQ 提供程序，例如 LINQ to SQL 等。

本章示例将为简单起见使用控制台项目。后面的章节将向您展示如何在桌面和 Web 应用程序中显示数据。如果要运行本章中的代码，可以创建控制台应用程序，并将示例键入 Main 方法，如本书每一章之前所解释的那样。

## 使用 LINQ 查询对象集合

使用 LINQ 的一种方式是通过 LINQ to Objects，它允许您查询对象集合。您可以使用 LINQ 查询任何实现 IEnumerable 接口的集合。如您可能记得，我们在第 4 章中讨论了接口；现在您可以看到接口对 .NET 开发有多么重要的另一个示例。清单 7-2 显示了一个使用 LINQ 查询集合的程序。对象类型是一个名为 Customer 的自定义类。Main 方法创建一个 Customer 的泛型列表，并使用 LINQ 查询提取名字以字母 M 开头的 Customer 对象。

### 清单 7-2 演示如何进行 LINQ to Objects 查询的程序

```
C#:
using System;
using System.Collections.Generic;
using System.Linq;

class Customer
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}

class Program
{
    static void Main(string[] args)
    {
        List<Customer> custList = new List<Customer>
        {
            new Customer
            {
                FirstName = "Joe",
                LastName = "Zev"
            },
            new Customer
            {
                FirstName = "May",
                LastName = "Lee"
            },
            new Customer
            {
                FirstName = "Meg",
                LastName = "Han"
            }
        };

        var customers =
            from cust in custList
            where cust.FirstName.StartsWith("M")
            select cust;

        foreach (var cust in customers)
        {
            Console.WriteLine(cust.FirstName);
        }
    }
}



```
Console.ReadKey();
}
}
VB:
Class Customer
    Property FirstName As String
    Property LastName As String
End Class

Module Module1

    Sub Main()
        Dim custList As New List(Of Customer) From
        {
            New Customer With
            {
                .FirstName = "Joe",
                .LastName = "Zev"
            },
            New Customer With
            {
                .FirstName = "May",
                .LastName = "Lee"
            },
            New Customer With
            {
                .FirstName = "Meg",
                .LastName = "Han"
            }
        }

        Dim customers =
            From cust In custList
            Where cust.FirstName.StartsWith("M")
            Select cust

        For Each cust In customers
            Console.WriteLine(cust.FirstName)
        Next

        Console.ReadKey()
    End Sub

End Module
```

C# 和 VB 中的清单 7-2 示例都包含类似的 LINQ 查询。为了澄清，以下示例分别展示了 C# LINQ 查询：

```
var customers =
   from cust in custList
   where cust.FirstName.StartsWith("M")
   select cust;
```

和 VB LINQ 查询：

```
Dim customers =
   From cust In custList
   Where cust.FirstName.StartsWith("M")
   Select cust
```

LINQ 查询中的 customers 变量引用了一个新集合，该集合保存运行 LINQ 查询的结果，其中包含所有 FirstName 属性首字母为 M 的客户。from 子句指定你命名的范围变量，cust 是我选择的名称，而要查询的集合对象 custList 是在前一行代码中创建并填充的。范围变量是你用来指定 LINQ 查询参数的变量。在前面的示例中，我们使用 where 子句来过滤查询结果。这个 where 子句对 cust 范围变量的每个 FirstName 属性调用 StartsWith 方法来指定过滤条件。

select 子句指定将每个单独的客户对象返回到我们的新 customers 集合中，我们将其声明为 var 类型（VB 中为 Dim），这意味着我们的 customers 变量最终将是 LINQ 查询返回的任何集合类型。这也意味着生成的 customers 集合将包含零个或多个 Customer 类型实例，具体取决于我们指定的过滤条件，以及 custList 最初是否包含任何 Customer 对象（这是由 LINQ 语句中的 Select cust 部分决定的）。C# 查询的 select 子句是必需的，但 VB 查询的 select 子句是可选的，如果省略，将返回范围变量实例。

我们的 LINQ 语句实际上是在用英语表达：“创建一个新集合对象并将其赋值给我们的变量 customers（我们不关心 customers 最终是什么类型的对象，只要我们以后可以使用它即可），然后遍历我们之前定义并加载的 custList 集合中的每个对象，仅选择 FirstName 属性为以字母 M 开头的字符串的对象，忽略其余所有对象，然后获取符合此过滤条件的对象，并将它们填充到你之前为我创建并赋值给我变量 customers 的任何集合中。”

## 使用匿名类型创建 LINQ 投影

你可以通过使用所谓的匿名类型来自定义 select 子句返回的内容。这种对返回值的自定义称为投影。匿名类型有助于自定义投影，允许你以指定的形式返回 LINQ 查询的结果，而无需事先声明新类型。下面是一个示例，演示如何创建一个查询，该查询声明一个新的匿名类型，用于将 Customer 的 FirstName 和 LastName 属性组合到一个名为 FullName 的变量中，该变量作为字符串类型属性与返回到 foreach 语句中 cust 对象相关联：

```
C#:
var customers =
    from cust in custList
    where cust.FirstName.StartsWith("M")
    select new
    {
        FullName =
            cust.FirstName + " " +
            cust.LastName
    };

foreach (var cust in customers)
{
    Console.WriteLine(cust.FullName);
}
```

```
VB:
Dim customers =
    From cust In custList
    Where cust.FirstName.StartsWith("M")
    Select New With
    {
        .FullName =
            cust.FirstName & " " &
            cust.LastName
    }

For Each cust In customers
    Console.WriteLine(cust.FullName)
Next
```

在 C# 和 VB 的 select 子句中，你都会看到一个定义匿名类型的新语句（VB 中为 New With）。这个新的匿名类型只有一个属性 FullName，它是 Customer 中 FirstName 和 LastName 的组合，但新类型将只有 FullName 属性。请注意，foreach 循环使用的是 FullName 属性，而不是清单 7-2 中的 FirstName 属性。这种匿名类型的妙处在于，我们不关心 LINQ 查询为我们生成什么类型的对象，只要该对象具有我们指定的新属性（本例中为 FullName）即可，而它确实具有该属性。

前面示例中的变量 cust 用于两个不同的作用域：LINQ 查询和 foreach 语句。尽管标识符 cust 相同，但这两个用法是分离的实例。尽管你在自己的代码中可能不会采用同样的做法，但我希望演示这一点，以便你可以看到范围变量（如 cust）的作用域限于其定义所在的查询。

前面代码的另一个细微之处在于，foreach 循环中的 cust 不是 Customer 类型。相反，它是 LINQ 查询投影（select 子句）创建的匿名类型的实例。因此，FullName 是每个匿名类型实例 cust 包含的唯一属性。

## 使用 LINQ 对集合结果进行排序

你会想要对数据执行的另一项常见任务是排序，以便可以将对象按特定顺序排列。以下示例修改了清单 7-2 中的示例，以按降序对客户 List 中的项目进行排序：

```
C#:
var customers =
    from cust in custList
    orderby cust.FirstName descending
    select cust;
```

```
VB:
Dim customers =
    From cust In custList
    Order By cust.FirstName Descending
    Select cust
```

orderby（VB 中为 Order By）子句指定要排序的属性。此示例按 FirstName 属性的降序对列表进行排序。

这只是对你可以使用 LINQ 做的事情的简要介绍，还有更多内容。

事实上，我写了一本关于该主题的整本书，书名为《LINQ Programming》（McGraw-Hill/Professional, 2008）。本书的其余部分将在此处所学内容的基础上进行扩展，向你展示更多 LINQ 查询示例。不同之处在于，你将使用 SQL Server 数据，而不是内存中的对象。

## 使用 LINQ to SQL 处理数据

LINQ to SQL 提供程序允许你与 SQL Server 数据库进行通信。还有许多其他类型的提供程序，例如用于通用数据库（包括 SQL Server）的 LINQ to Entities、用于 XML 数据源的 LINQ to XML 以及用于 Oracle 数据库的 LINQ to Oracle。前面一节向你展示了如何使用内存提供程序 LINQ to Objects。但是，LINQ to SQL 是最容易学习的数据库提供程序，并且随 VS 一起提供。一旦你学会了 LINQ to SQL，学习其他提供程序就会更容易。以下各节将向你展示如何设置 LINQ to SQL、执行查询和修改数据。

## 设置 LINQ to SQL

设置 LINQ to SQL 包括运行 LINQ to SQL 向导以及添加类和方法。在幕后，LINQ to SQL 生成代码，为你节省了大量工作。设置 LINQ to SQL 的结果是你将拥有一个数据模型，即一个包含类的环境，你可以使用这些类来查询和修改数据库数据，并调用方法来调用存储过程。

在设置 LINQ to SQL 之前，你需要创建一个项目（本章以控制台项目为例）。如果你需要回顾如何设置控制台项目，请参阅第 5 章。选择“添加 | 新建项”，选择 LINQ to SQL 类，将文件命名为 MyShop.dbml，然后单击“添加”。这将向你显示 LINQ to SQL 设计器，其中包含用于类和方法的两个画布。图 7-11 显示了带有几个类和一个方法的 LINQ to SQL 设计器。

![](img/57f8685d8b653269d84a489497e4dd61_223_0.png)

图 7-11 LINQ to SQL 设计器





要将实体添加到 LINQ to SQL 设计器，请打开“服务器资源管理器”，选择一个数据库，并打开“表”文件夹。然后将 Customer 和 Order 表从“服务器资源管理器”拖放到 LINQ to SQL 设计器的左侧画布上。你可以在图 7-11 中看到 Customer 和 Order 类，以及与数据库中每个表的字段对应的属性。

Customer 和 Order 之间的线称为关联。如前面关于类关系的讨论所暗示的那样，关联定义了两个类之间的关系。尽管表之间的关系受子表中引用其父表主键的外键约束，但关联的方向相反；它是父类的一个属性，用于引用该类的所有子项。在编码时，你可以使用此关联在父对象和子对象之间进行导航。

> **注意**
> 
> 诸如关系型数据库中外键关系与面向对象代码中关联之间的差异等特性，常被称为数据与对象之间的“阻抗失配”（impedance mismatch），该术语源自电气工程。LINQ 的设计目的是通过允许你从面向对象的角度处理数据来减少阻抗失配，而无需自己完成所有底层工作，例如将数据记录复制到你设计和创建的数据传输对象（DTO）中。

在图 7-11 的右侧窗格中，你可以看到一个 GetCustomers 方法，它允许你调用 GetCustomers 存储过程。你可以通过在“服务器资源管理器”中打开数据库的“存储过程”文件夹，并将存储过程（例如 GetCustomers）拖放到 LINQ to SQL 设计器的右侧窗格，来将存储过程放置到设计器画布上。

如果你的数据库中有视图和函数，可以以与之前为类和函数相同的方式添加它们。在向你展示如何使用这些新类和视图之前，我将先介绍一些可以在 LINQ to SQL 设计器中执行的操作。

## 使用 LINQ to SQL 设计器

虽然 LINQ to SQL 设计器最重要的部分是能够添加类和方法，但你还应了解其一些功能，例如隐藏“方法”窗格、缩放和自动布局。你可以通过设计器画布的上下文菜单（右键单击）查看这些选项。

大多数使用设计器的时间都在处理类，你希望尽可能多地利用屏幕空间。可以通过隐藏“方法”窗格来实现此目标。只需右键单击设计器画布，然后选择“隐藏方法窗格”。同样，选择“显示方法窗格”可使“方法”窗格重新出现。

设计器的默认缩放级别为 100%，但你可以通过右键单击，选择“缩放”，然后选择缩放百分比来更改它。如果你需要更高层级的视图，以便一次在屏幕上容纳更多对象，这可能会很有用。

如果右键单击并选择“布局图”，VS 将自动布局你的图表，使具有关系的类可以物理地位于同一区域，且关联线重叠最少，我将此功能称为自动布局。执行自动布局后，你可以通过选择并拖动每个类到新位置来手动更改类的位置，我将此功能称为手动布局。

### 提示

在布局按你想要的方式完成后，执行自动布局时要小心。我倾向于在首次针对数据库使用 LINQ to SQL 设计器后执行自动布局。然后我会接着进行手动布局，以使使用类更加容易。在手动布局后使用自动布局会导致大量工作丢失。

在开发中，向数据库添加新表并希望在设计器中也拥有这些表是很常见的。在这种情况下，可以像之前对 Customer 和 Order 所做的那样，从“服务器资源管理器”拖放表。如果某个表发生更改，可以在设计器中选择其对应的类并删除该类，然后将新表拖放到设计器画布上。如果两个表的类都位于设计器中，任何外键引用都会在设计器中生成关联。

使用设计器的重要部分之一是属性。右键单击设计器，选择“属性”，你将看到“属性”窗口，类似于图 7-12。

![](img/57f8685d8b653269d84a489497e4dd61_225_0.png)

## 图 7-12 LINQ to SQL 类设计器“属性”窗口

LINQ to SQL 会为你生成大量代码，而“属性”窗口允许你通过“代码生成”部分修改其中的部分代码。要查看此部分，请确保“属性”窗口左上角附近选择了“分类”按钮，而不是字母顺序“AZ”按钮。你还可以看到数据库连接字符串，该字符串是在你从“服务器资源管理器”拖放到设计器并保存时创建的。

除了设计器本身的属性外，你还可以查看类、关联和方法等对象的属性。选择要使用的对象，右键单击该对象，然后选择“属性”以显示该对象的“属性”窗口。

你现在有了一个可用于操作的数据模型。以下部分将向你展示如何使用此数据模型来查询、插入、更新和删除数据。

## LINQ to SQL 查询简介

之前，你学习了如何通过 LINQ to Objects 提供程序使用 LINQ。使用 LINQ to Objects 学到的所有内容都适用于其他 LINQ 提供程序，包括 LINQ to SQL。本节将 LINQ to SQL 的细微差别与你已学到的内容相结合，用于查询数据库数据。清单 7-3 显示了一个使用 LINQ to SQL 的 LINQ 查询，用于从 MyShop 数据库的 Customer 表中检索值，该数据库包含本章前面添加的表。

- 清单 7-3 使用 LINQ to SQL 查询数据

```
C#:
using System;
using System.Linq;
namespace LinqToSqlDemoCS
{
    class Program
    {
        static void Main()
        {
            var myShop = new MyShopDataContext();
            var customers =
                from cust in myShop.Customers
                where cust.Name == "Joe"
                select cust;
            foreach (var cust in customers)
            {
                Console.WriteLine("Name: " + cust.Name);
            }
            Console.ReadKey();
        }
    }
}
```

### VB：

```
Module Module1
    Sub Main()
        Dim myShop As New MyShopDataContext

        Dim customers =
            From cust In myShop.Customers
            Where cust.Name IsNot "Joe"
            Select cust

        For Each cust In customers
            Console.WriteLine("Name: " & cust.Name)
        Next
        Console.ReadKey()
    End Sub
End Module
```

以下是使用我的数据得到的输出：

```
Name: Meg
Name: May
```

除了我们现在从真实数据库获取数据这一显而易见的事实之外，清单 7-3 与你之前看到的 LINQ to Objects 示例之间的区别在于，你必须使用 System.Linq 命名空间（仅限 C#），声明 MyShopDataContext 数据上下文，并从数据上下文中查询 Customers。在 C# 中，System.Linq 命名空间的 using 指令是必需的。如果省略了它，编译器会给出以下错误消息：

> "找不到源类型 'System.Data.Linq.Table<LinqToSqlDemoCS.Customer>' 的查询模式实现。找不到 'Where'。是否缺少对 'System.Core.dll' 的引用或针对 'System.Linq' 的 using 指令？"

请记住此消息，因为每当你向正在编写 LINQ 查询的 C# 项目中添加新文件时，这都表明你需要添加针对 System.Linq 命名空间的 using 指令。

数据上下文是运行 LINQ to SQL 项目项向导时由 VS 生成的代码。Main 方法实例化 MyShopDataContext，即数据上下文。该名称来自运行 LINQ to SQL 项目项向导时以及你为 *.dbml 文件命名时。

LINQ to SQL 查询是使用数据上下文进行的，数据上下文包含一个属性，该属性持有属性所命名的类类型的集合，在此例中为 myShop.Customers 和 myShop.Orders。Main 方法中的 LINQ 查询使用 myShop 数据上下文实例来访问查询 from 部分中的 Customers 集合。

### 注意

LINQ to SQL 提供程序使用复数形式的数据上下文属性。但是，结果并不完美；例如，Deer 会变成 Deers，这在英语中是不正确的。此外，复数形式是为英语设计的，在非英语语言中会产生奇怪的结果。如果类生成的 LINQ 复数形式不正确，你可以双击设计器中的类名，或通过“属性”窗口更改类名。

本节介绍了创建 LINQ to SQL 查询所需的内容，但你的查询可能需要处理多个表，如下一节所述。

## 对多个表执行查询

到目前为止，所有查询都来自单个数据源或表，例如清单 7-3 中的 Customers。通常，你需要合并多个表的结果，这时 select many 和 join 查询非常有用。为了演示连接的工作原理，我们将定义一个场景，你需要知道所有已下订单的日期以及下订单的客户姓名。

select many 允许你根据 LINQ to SQL 设计器中的关联连接表。从父对象开始，你可以导航到子对象，并访问父对象和子对象的属性。以下代码演示了如何执行 select many 查询，从 Customer 和 Order 表中获取数据并将其重新打包为数据传输对象的集合：

```
C#:
var myShop = new MyShopDataContext();
var customers =
    from cust in myShop.Customers
    from ord in cust.Orders
    select new
    {
        Name = cust.Name,
        Date = ord.OrderDate
    };
```





```csharp
foreach (var custOrd in customers)
{
    Console.WriteLine(
        " Name: " + custOrd.Name +
        " Date: " + custOrd.Date);
}
```

VB:

```vb
Dim myShop As New MyShopDataContext

Dim customers =
    From cust In myShop.Customers
    From ord In cust.Orders
    Select New With
    {
        .Name = cust.Name,
        .Date = ord.OrderDate
    }

For Each custOrd In customers
    Console.WriteLine(
        " Name: " & custOrd.Name &
        " Date: " & custOrd.Date)
Next
```

这里是输出：

姓名: Joe 日期: 1/5/2010 12:00:00 AM
姓名: May 日期: 10/5/2010 12:00:00 AM
姓名: May 日期: 10/23/2010 12:00:00 AM

假设前面的代码位于 Main 方法中，就像你在清单 7-3 中看到的那样。使此查询成为多重选择查询的不同之处在于第二个 from 子句。考虑 Customer 和 Order 之间的父/子关系，在本查询中由 cust 和 ord 表示。第二个 from 子句使用 cust 实例来指定要查询的订单，即每个客户的所有订单。ord 实例将保存与其关联的 cust 的每个订单。为了使此数据有用，投影是在一个匿名类型上，它将客户的名称和该客户订单的日期合并在一起。

在数据库中，我为 May 创建了两个订单，为 Joe 创建了一个订单，为 Meg 创建了零个订单。由于 Meg 没有订单，因此在输出中看不到任何来自 Meg 的项目。稍后，我将向你展示如何添加父记录，即使该父记录没有子记录。

多重选择查询适用于简单查询，但在更复杂的查询中使用起来会更加困难。在这种情况下，连接查询成为更简单的选择。与多重选择查询一样，连接查询将合并具有匹配键的两个表。以下是一个连接查询示例，它完成与前面的多重选择查询完全相同的任务：

```csharp
var myShop = new MyShopDataContext();
var customers =
    from cust in myShop.Customers
    join ord in myShop.Orders
    on cust.CustomerID equals ord.CustomerID
    select new
    {
        Name = cust.Name,
        Date = ord.OrderDate
    };
foreach (var custOrd in customers)
{
    Console.WriteLine(
        " Name: " + custOrd.Name +
        " Date: " + custOrd.Date);
}
```

```vb
Dim myShop As New MyShopDataContext
Dim customers =
    From cust In myShop.Customers
    Join ord In myShop.Orders
    On cust.CustomerID Equals ord.CustomerID
    Select New With
    {
        .Name = cust.Name,
        .Date = ord.OrderDate
    }
For Each custOrd In customers
    Console.WriteLine(
        " Name: " & custOrd.Name &
        " Date: " & custOrd.Date)
Next
```

此查询与多重选择查询的区别在于，它使用 join 子句而不是第二个 from。join 子句标识一个范围变量 ord，并对数据上下文的 Orders 属性进行操作。你还必须指定表中哪些键进行连接，先提及父级 cust.CustomerID，然后是子级 ord.CustomerID。请记住使用 equals 关键字，因为相等运算符不起作用。

多重选择和 join 子句与 SQL 内连接同义，因为在返回父级的任何记录之前，子表中必须有一个与父表中父级匹配的外键。为了解决需要获取没有子级的父级的问题，你必须执行 *左外连接*。要在 LINQ 中执行 SQL 左外连接的等效操作，必须使用名为 `DefaultIfEmpty` 的标准运算符。以下查询将获取所有客户的记录，无论他们是否有订单：

```csharp
var myShop = new MyShopDataContext();
var customers =
from cust in myShop.Customers
join ord in myShop.Orders
on cust.CustomerID equals ord.CustomerID
into customerOrders
from custOrd in customerOrders.DefaultIfEmpty()
select new
{
Name = cust.Name,
Date = custOrd == null ?
new DateTime(1800, 1, 1) :
custOrd.OrderDate
};
foreach (var custOrd in customers)
{
Console.WriteLine(
" Name: " + custOrd.Name +
" Date: " + custOrd.Date);
}
```

```vb
Dim myShop As New MyShopDataContext
Dim customers =
From cust In myShop.Customers
Group Join ord In myShop.Orders
On cust.CustomerID Equals ord.CustomerID
Into customersOrders = Group
From custOrd In customersOrders.DefaultIfEmpty()
Select New With
{
.Name = cust.Name,
.Date = IIf(custOrd Is Nothing,
New DateTime(1800, 1, 1),
custOrd.OrderDate)
}
For Each custOrd In customers
    Console.WriteLine(
        " Name: " & custOrd.Name &
        " Date: " & custOrd.Date)
Next
```

输出如下

```
Name: Meg Date: 1/1/1800 12:00:00 AM
Name: Joe Date: 1/5/2010 12:00:00 AM
Name: May Date: 10/5/2010 12:00:00 AM
Name: May Date: 10/23/2010 12:00:00 AM
```

对于 C#，左外连接的实现方式与连接相同，只是多了两行：into 子句和第二个 from 子句。对于 VB，左外连接与连接相同，只是多了三行：Into 子句、第二个 From 子句和 Group 关键字。into 子句指定一个由 from 子句使用的标识符。在 from 子句中，DefaultIfEmpty 将返回延续变量类型的默认值。在前面的示例中，延续变量是 customerOrders，其类型为 Order。由于 LINQ to SQL 类型是类，而 Order 是 Orders 实体集合中的一个类，因此默认值为 null（VB 中为 Nothing）。请注意，我如何使用三元运算符（VB 中的即时 if）来增强投影，以控制当父级没有子级时返回什么值。执行左外连接时，请确保将值与其默认值进行比较，以确定父级是否没有子级，并确保设置有效值。前面的示例不仅演示了如何检查默认值，还表明你可以在投影中使用表达式。

除了 LINQ 查询之外，你还可以调用存储过程。如你在之前关于使用 LINQ to SQL 设计器的讨论中所记得的，我描述了如何从服务器资源管理器将存储过程拖放到设计器界面。将存储过程添加到设计器界面后，也向数据上下文添加了一个方法。以下是使用该方法的方法：

```csharp
myShop = new MyShopDataContext();
var customers = myShop.GetCustomers();
foreach (var cust in customers)
{
    Console.WriteLine("Name: " + cust.Name);
}
```

```vb
Dim myShop As New MyShopDataContext
Dim customers As IEnumerable =
myShop.GetCustomers()
For Each custOrd In customers
Console.WriteLine("Name: " & custOrd.Name)
Next
```

这里是输出：

姓名: Meg
姓名: Joe
姓名: May

只需调用 myShop.GetCustomers，你就会收到一组 Customer 对象。使用 LINQ 可以处理更多高级场景，但这只是一本初学者指南。不过，你现在有了坚实的查询技术基础，可以帮助你入门。除了查询数据库之外，你还需要执行插入操作，这是下一节的内容。

## 提示

LINQ to SQL 会为你的查询生成 SQL（结构化查询语言）语句发送到数据库。如果你想查看生成的 SQL，请在查询后面的行上设置断点，并以调试模式运行程序。当命中断点时，将鼠标悬停在保存查询结果的变量上，你将看到 SQL 语句。

## 使用 LINQ to SQL 插入数据

要向表中插入新记录，需要为该表创建 LINQ to SQL 类的实例，调用插入方法，然后调用另一个方法来提交更改。以下示例演示如何向 Customer 表添加新记录：

```csharp
private static int InsertCustomer()
{
var cust = new Customer { Name = "Jim" };
var myShop = new MyShopDataContext();
myShop.Customers.InsertOnSubmit(cust);
myShop.SubmitChanges();
return cust.CustomerID;
}
```





```vb
Function InsertCustomer() As Integer
    Dim cust = New Customer With
    {
        .Name = "Jim"
    }

    Dim myShop As New MyShopDataContext

    myShop.Customers.InsertOnSubmit(cust)

    myShop.SubmitChanges()

    Return cust.CustomerID
End Function
```

如图所示，每个集合属性（例如 `Customers`）都有一个 `InsertOnSubmit` 方法，该方法接受集合类型的对象，本例中为 `Customer`。不要忘记调用 `SubmitChanges`，否则您将看不到数据的任何更改。下一节将讨论更新。插入执行后，通过 `SubmitChanges`，新对象 `cust` 将使用新的 `CustomerID` 进行更新，您可以读取该 ID 并将其返回给调用代码。

## 使用 LINQ to SQL 更新数据

要更新数据，您需要获取要更新的记录的对象，更改所接收的对象，然后将更改保存回数据库。以下示例展示了如何更新记录：

```csharp
private static void UpdateCustomer(int custID)
{
    var myShop = new MyShopDataContext();

    var customers =
        from cust in myShop.Customers
        where cust.CustomerID == custID
        select cust;

    Customer firstCust = customers.SingleOrDefault();

    if (firstCust != null)
    {
        firstCust.Name = "James";
    }

    myShop.SubmitChanges();
}
```

```vb
Sub UpdateCustomer(ByVal custID As Integer)
    Dim myShop As New MyShopDataContext

    Dim customers =
        From cust In myShop.Customers
        Where cust.CustomerID = custID
        Select cust

    Dim firstCust As Customer =
        customers.SingleOrDefault()

    If (firstCust IsNot Nothing) Then
        firstCust.Name = "James"
    End If

    myShop.SubmitChanges()
End Sub
```

在之前针对名为 Jim 的客户的查询中，将对象更改为 James 并保存更改。调用 SingleOrDefault 是必要的，因为 LINQ to SQL 查询的结果是一个集合，但我们只想要返回的第一条或唯一记录。还有一个名为 Single 的运算符方法，但使用 SingleOrDefault 更有利，因为如果没有返回记录，它会返回默认值，而 Single 会抛出异常。代码使用 if 语句来防止可能出现异常；否则，当 firstCust 为 null（VB 中为 Nothing）且代码尝试访问 null 对象的 Name 属性时，代码会抛出 NullReferenceException。请记住调用 SubmitChanges；否则，更新不会生效。您现在可以查询、插入和更新。您要学习的最后一项技能是删除数据。

## 使用 LINQ to SQL 删除数据

要从数据库中删除记录，您需要获取该记录对象的引用，调用方法删除该对象，然后保存更改。以下示例删除一条记录：

```csharp
private static void DeleteCustomer(int custID)
{
    var myShop = new MyShopDataContext();

    var customers =
        from cust in myShop.Customers
        where cust.CustomerID == custID
        select cust;

    Customer firstCust = customers.SingleOrDefault();
    if (firstCust != null)
    {
        myShop.Customers.DeleteOnSubmit(firstCust);
    }
    myShop.SubmitChanges();
}
```

```vb
Sub DeleteCustomer(ByVal custID As Integer)
    Dim myShop As New MyShopDataContext
    Dim customers =
        From cust In myShop.Customers
        Where cust.CustomerID = custID
        Select cust
    Dim firstCust As Customer =
        customers.SingleOrDefault()
    If (firstCust IsNot Nothing) Then
        myShop.Customers.DeleteOnSubmit(firstCust)
    End If
    myShop.SubmitChanges()
End Sub
```

此示例与更新示例类似，先执行查询，然后调用 SingleOrDefault 以获取请求对象的引用。然后，您使用集合属性（本例中为 Customers）来调用 DeleteOnSubmit 方法。您需要检查 null（VB 中为 Nothing），否则，当 DeleteOnSubmit 执行且 firstCust 参数为 null（VB 中为 Nothing）时，您会收到 ArgumentNullException。请记住调用 SubmitChanges；否则，您将无法删除记录。

对前三部分的最后说明。代码按插入、更新和删除的顺序运行。请注意，插入方法返回一个 int，即 CustomerID。每次从数据库执行查询时，您通常都希望同时获取记录的 ID 字段。原因是 ID 唯一标识该记录，您可以使用 ID 执行后续操作。前面示例中的更新和删除方法都接受了一个 int 参数，用于执行数据库记录查找。同样，使用 ID 可保证只返回一条记录，这也是我有信心调用 SingleOrDefault 的原因。由于本章是关于数据的，我故意没有展示程序如何处理该 ID。但是，您将在多个后续章节中看到 ID 的使用，这些章节将展示如何构建用户界面。请注意 UI 代码如何保留 ID，然后在调用与数据库交互的代码时使用它们。您将看到许多不同的示例，但您看到并在自己的程序中使用的大多数示例都将是您在此处所学内容的变体。

## 摘要

本章向您展示了如何使用 VS 数据库工具。您可以创建表、关系和存储过程。章节“使用 LINQ 查询对象集合”帮助您了解基本 LINQ 查询。您现在可以使用 LINQ to SQL，设置带有类和方法的设计器。此外，您可以使用 LINQ to SQL 创建、读取、更新和删除数据。

本章使用控制台应用程序向您展示了如何处理数据。这样做是为了帮助您专注于数据访问，最大限度地减少其他干扰。但是，实际应用程序需要图形用户界面 (GUI)。本书的其余章节将向您展示如何创建使用数据的 GUI 应用程序，为您提供更多关于 LINQ to SQL 在应用程序中如何工作的示例。下一章将帮助您开始使用 WPF 进行 GUI 开发。

# 第三部分

## 使用 VS 2010 构建程序

## 第 8 章

## 使用 WPF 构建桌面应用程序

### 关键技能与概念

- 执行屏幕布局
- 使用控件
- 在 UI 中处理数据

Windows Presentation Foundation (WPF) 是一种用于构建桌面应用程序的 .NET 技术。构建 WPF 应用程序的结果是一个 *.exe 文件，您可以直接在计算机上运行，也可以部署并在安装了 .NET 的任何其他计算机上运行。使用 WPF，您可以添加图形用户界面 (GUI)，发音为“Gooey”，这使用户更轻松地使用您的程序。本章将向您展示如何在 WPF 中布局屏幕，并解释您可以放置在屏幕上的控件，例如 Button 和 TextBox。您还将学习如何捕获控件事件，从而添加基于用户输入运行的代码。由于大多数应用程序都处理数据，本章在第 7 章所学内容的基础上，展示了如何将数据绑定到 GUI 中的控件。

本章将向您展示如何使用 VS 设计器构建 WPF GUI，但有时您必须在较低级别工作并操作 XAML，发音为“Zammel”。XAML 定义了 GUI。XAML 是 WPF 和 Silverlight 用于定义 GUI 的一种 XML 格式。本书中有两个附录可帮助您快速上手 XAML：附录 A，“XML 简介”，和附录 B，“XAML 简介”。如果您不熟悉 XML，请从附录 A 开始。但是，如果您已掌握基本 XML 语法，请直接转到附录 B。我会尽量以一种方式解释 WPF，使您看到的任何 XAML 都能在其上下文中理解，但您可能希望查阅附录以避免任何混淆。一旦您熟悉 XAML，就可以返回此处，从下一节开始，该节将解释如何启动 WPF 项目。

### 启动 WPF 项目

在第 5 章中，您学习了如何创建和生成项目。示例解释了如何创建控制台应用程序。但是，您在那里学到的内容通常适用于大多数其他应用程序类型。本节在您已有的项目知识基础上，解释了 WPF 应用程序的独特之处。要开始，请打开“新建项目”窗口；选择 WPF 应用程序；并填写项目名称、位置和



解决方案名称。我将本章中的示例命名为 MyShop，以延续第 7 章讨论数据时开始的购买产品的客户的概念。图 8-1 显示了 VS 中的新 WPF 应用程序，包括工具箱、设计器和解决方案资源管理器。工具箱包含控件，即用户界面（UI）元素，例如 Button 和 TextBox，你可以将其拖放到设计器上。

## 注意

还有另一种 .NET 技术，即 Windows Forms，用于创建桌面应用程序。本书不讨论 Windows Forms，因为它是较旧的技术。桌面应用程序开发的未来方向是 WPF，本书的意图是帮助你朝对你最有益的方向发展。

设计器允许你布局应用程序的 UI；它分为顶部的设计和底部的 XAML。设计画布允许你以可视方式处理控件及其布局。XAML 编辑器允许你处理设计画布上控件的 XML 表示形式。设计和 XAML 是相互关联的，因为一个的更改会导致另一个的更改。例如，如果你向设计中添加一个 Button，你将在 XAML 中看到该 Button 的 XML 表示形式。

![](img/57f8685d8b653269d84a489497e4dd61_242_0.png)

图 8-1 新的 WPF 应用程序项目

同样，如果你向 XAML 中添加一个 TextBox 元素，你将在设计中看到该 TextBox 的可视表示形式。

你有多种控件可用于操作窗口。设计和 XAML 都有缩放控件。设计上的缩放工具是左上角的滑块，XAML 的缩放是左下角的下拉控件。你也可以通过单击设计或 XAML 并移动鼠标滚轮来缩放。在 XAML 编辑器的右上角（设计画布的右下角），你可以在窗口的水平分割和垂直分割之间切换，或单击 chevron 来折叠 XML。chevron 下方的分割器图标允许你通过向下拖动将 XAML 编辑器分割为两个。设计和 XAML 选项卡之间的上下箭头允许你切换两侧，使每个面板显示另一个面板之前的位置。将插入符定位在设计和 XAML 之间的分隔符中间，允许你调整每个窗口的大小。

## 了解布局

布局定义了你如何在屏幕上定位和调整控件的大小。WPF 窗口和控件具有一个 Content（有时可能称为其他名称）属性，该属性接受单个控件。在某些情况下，例如 Button 控件，内容可以是文本。但是，许多情况需要能够布局多个控件。本节专注于在窗口中执行布局，而 Window 具有一个仅接受一个控件的 Content 属性；该控件应该是布局控件，这是本节的主题。

WPF 包含多个布局控件，包括 Grid、StackPanel、DockPanel、WrapPanel 和 Canvas。默认情况下，VS 会生成一个以 Grid 作为布局控件的窗口。但是，你可以自由地将 Grid 替换为任何适合你需求的其他布局控件。本节将向你展示如何使用这些控件中的每一个。

## 网格布局

每次创建新的 WPF 项目时，VS 都会添加一个 Grid。Grid 是一种布局控件，允许你创建一组行和列来容纳其他控件。你可以通过在设计视图中单击窗口中间，通过可视设计器向 Grid 添加行和列。图 8-2 显示正在向 Grid 添加一列。

窗口中间的细垂直线是两列之间的新边框。单击窗口后，你会在窗口的左侧和顶部看到两个粗边框。当你将鼠标悬停在顶部边框上时，VS 会绘制一条垂直线，当你沿着顶部边框移动鼠标时，该线会左右移动。你可以对左侧边框执行相同操作，向 Grid 添加行。这是向 Grid 添加行和列的一种非常快速的方法。

![](img/57f8685d8b653269d84a489497e4dd61_244_0.png)

图 8-2 向 Grid 添加列和行

Grid 边框中的箭头允许你重新定位列或行边框。你可以通过选择 Grid 边框中的箭头并将箭头拖离窗口来删除列或行边框。

> 注意
> 当边框被选中时，不要按 DELETE 键。你可能会意外删除你的 Grid，而你可能在上面花费了一些时间。如果要删除列或行，请抓住要删除的边框的箭头并将边框拖离窗口。

创建行和列后，你可以添加进一步的自定义设置，以定义列或行可以占用多少空间。有三种大小自定义设置：固定、加权和自动。要设置每个选项，请将鼠标悬停在列或行边框上，VS 将显示一个大小面板，如图 8-3 中左侧列设计边框上方所示。

左侧的菱形图标表示固定，即大小将保持不变。中间的星号图标是加权比例，即大小相对于其他列保持不变。最右侧的图标是自动，意味着大小将根据

![](img/57f8685d8b653269d84a489497e4dd61_245_0.png)

图 8-3 列和行大小选项

其他列的大小设置后剩余的空间。在向 Grid 添加内容后，你可以使用这些大小选项来尝试你想要的布局。

图 8-3 中需要注意的一件事是每行和每列的 Grid 边框中的数字。这些数字告诉你它们出现的每行和每列的大小（以像素为单位）。

图 8-3 还显示了右侧的属性窗口，你可以在其中选择和自定义列和行集合。

忠实于 Grid 的目的，图 8-3 显示了已添加到 Grid 的控件，放置在 Grid 的每个单元格中。另一种常用的布局控件是 StackPanel，将在下一节讨论。

## 堆积面板布局

StackPanel 适用于你希望将控件一个接一个地垂直排列（像堆栈一样）的情况。你可以通过从工具箱将 StackPanel 控件拖到设计画布上来使用 StackPanel。如果你想将 StackPanel 用作主布局，你可以

![](img/57f8685d8b653269d84a489497e4dd61_246_0.png)

图 8-4 使用 StackPanel 布局

选择默认添加到新项目中的网格并删除 Grid。图 8-4 显示了一个包含多个按钮控件的 StackPanel。

在图 8-4 中，无论你尝试在哪里放置按钮，StackPanel 都将始终将它们一个接一个地排列。除了垂直布局外，StackPanel 还可以水平布局控件。只需将图 8-4 属性窗口中显示的 Orientation 属性更改为 Horizontal。接下来，你将学习如何将控件停靠到容器的两侧。

## 停靠面板布局

你已经看到 VS 如何允许你在应用程序边框内停靠窗口。这有助于你组织屏幕，以便一次使用多种工具。你可以使用 DockPanel 控件以同样的方式布局控件。

开始方法是从工具箱将 DockPanel 控件拖放到设计画布上的窗口中。你可能需要先删除默认的 Grid。此外，DockPanel 初始化时带有 Height 和 Width，你可能希望通过选择 DockPanel、打开属性窗口并清除 Height 和

![](img/57f8685d8b653269d84a489497e4dd61_247_0.png)

图 8-5 DockPanel 布局

Width 属性。删除 Height 和 Width 属性允许 DockPanel 扩展并覆盖整个窗口。图 8-5 显示了在每个停靠位置都带有 Label 控件的 DockPanel。

每次将控件拖放到 DockPanel 的设计画布上时，该控件默认会占据中心位置。要指定控件应停靠的位置，请打开属性窗口并设置 DockLayout.Dock 属性。当你添加新控件时，新控件将成为中心控件，而其他控件将停靠到你在 Dock 属性中指定的 DockPanel 的一侧。下一个布局控件是 WrapPanel。

## 换行面板布局

当控件应自然地按顺序相互跟随并继续在新行上换行时，你可以使用 WrapPanel。此方法有用的示例可能是添加包含文本的控件，并且按顺序查看控件很有用。图 8-6 显示了 WrapPanel 中的多个 CheckBox 控件。





![](img/57f8685d8b653269d84a489497e4dd61_248_0.png)

图 8-6 WrapPanel 布局控件

在 CheckBox 控件的情况下，WrapPanel 的 Orientation 设置为 Vertical（默认值为 Horizontal）。当 CheckBox 控件的数量填满垂直列时，其余的 CheckBox 会换行到下一列。由于 CheckBox 控件的大小相同，您将获得统一的布局，这比尝试使用 Grid 或其他布局控件实现相同效果更容易。我们将讨论的最后一个布局控件是 Canvas，将在下一部分介绍。

## Canvas 布局

有时您可能希望对控件进行显式布局。如果您正在构建绘图应用程序或绘图程序，或者只是想要显式指定控件的位置，Canvas 布局将非常合适。图 8-7 显示了 Canvas 布局上的某些控件。

Rectangle 和 Ellipse 控件已从工具箱拖放到 Canvas 控件上。请注意属性窗口中的 Canvas.Left、Canvas.Top、Width 和 Height 属性，这些属性演示了所选 Ellipse 控件的绝对定位。

![](img/57f8685d8b653269d84a489497e4dd61_249_0.png)

图 8-7 Canvas 布局控件

既然您知道了如何使用布局控件，下一部分将更深入地介绍 WPF 控件，并为您提供在应用程序中使用它们的技巧。

## 使用 WPF 控件

WPF 包含许多用于帮助您构建用户界面的控件。本节将控件分为多个类别，包括文本、选择、容器、信息、形状和装饰器。数据控件被有意排除在外，因为控件之后的部分是“在 WPF 中使用数据”。在深入了解每个控件之前，让我们先概述一下与控件工作相关的 VS 环境。

## 管理控件窗口

使用控件时，您将使用四个不同的窗口：工具箱、解决方案资源管理器、设计器和属性。您在前面的章节中学习了如何访问每个窗口；但为方便起见，表 8-1 快速总结了如何打开这些窗口。

| 窗口 | 菜单 | 快捷键 |
| :--- | :--- | :--- |
| 工具箱 | 视图 > 工具箱 | CTRL+W, X |
| 解决方案资源管理器 | 视图 > 解决方案资源管理器 | CTRL+W, L |
| 设计器 | 在解决方案资源管理器中双击 *.xaml 文件 | SHIFT+F7 |
| 属性窗口 | 视图 > 属性窗口 | CTRL+W, P |

表 8-1 使用控件的主要窗口

您将在工具箱中找到所有可用控件，这些控件被分为多个面板，其中顶部面板是常用 WPF 控件，这使得查找您最常用的控件变得容易。所有 WPF 控件选项卡包含 WPF 控件的完整列表。

您在前一部分（讨论布局控件的部分）中已经了解了如何使用设计器。您可以通过在解决方案资源管理器中双击 *.xaml 文件来打开设计器。要将控件添加到设计器，请在工具箱中选择控件，然后将控件拖到设计器上。图 8-8 显示了一个已拖放到设计器上的 Button。

![](img/57f8685d8b653269d84a489497e4dd61_250_0.png)

图 8-8 将控件添加到 VS 设计器

在图 8-8 中，您可以看到已选中 Button 控件的工具箱。设计器显示了一个已拖放的 Button 控件。在实际操作中，您会将此控件添加到某种布局控件中，以便能在屏幕上适当地定位它。

在设计器下方，Button 控件出现在此窗口的 XAML 中。如果您不习惯查看 XAML，可以复习附录 B 以回顾相关知识。XAML 中 Button 控件的属性与属性窗口中的属性相匹配。

### 提示

学习如何使用可视化设计器快速构建 UI 非常重要，因为这能提高生产力。但是，能够读取与窗口关联的 XAML 同样重要，因为当您超出本书的初学者内容时，您会发现有些场景中仅靠设计器可能无法让您控制可视化呈现的每一个细节。一个很好的方法是亲自实验：将工具箱中的每个控件添加到设计器，然后检查生成的 XAML。

### 设置属性

属性窗口显示了配置控件的所有方式。对于按钮控件，您需要更改 Content 属性，以使按钮上的文本有意义。在此示例中，我们假设按钮的目的是允许用户为客户创建新订单。因此，将 Content 属性设置为新订单。

### 处理事件

除了属性之外，您还可以通过属性窗口顶部的事件选项卡来处理控件事件。图 8-9 显示了事件选项卡的内容。

控件拥有数十个事件，可让您管理其在应用程序中的行为。某些事件（如 Click）经常使用，而其他事件（如 Drag Over）仅支持拖放等独特场景，您可能根本不会关心。要处理事件，可以在属性窗口中双击任意事件，VS 会将该事件绑定到一个带有默认名称的处理程序方法。

由于 Click 事件非常常见，我将演示其工作原理。您可以通过在属性窗口的事件选项卡中双击 Click 事件来实现 Click 事件的处理程序。双击时，VS 会打开名为 MainWindow.xaml.cs 的文件（假设您正在使用的窗口名为 MainWindow.xaml）。MainWindow.xaml.cs 称为代码隐藏文件，您可以在其中添加事件处理程序。VS 还会在 MainWindow.xaml.cs 中创建一个处理 Button Click 事件的框架方法，如清单 8-1 所示。

![](img/57f8685d8b653269d84a489497e4dd61_252_0.png)

图 8-9 属性窗口事件选项卡

### 提示

控件具有默认事件。默认事件的意义在于，如果您在设计器中双击控件，VS 会为默认事件生成一个事件处理程序。更具体地说，考虑默认事件为 Click 事件的 Button 控件。如果您在设计器中双击 Button 控件，VS 会为 Click 事件生成一个事件处理程序。

清单 8-1 一个 WPF 代码隐藏文件

```
C#:
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Navigation;
using System.Windows.Shapes;

namespace ControlsCS
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        private void button1_Click(object sender, RoutedEventArgs e)
        {
        }
    }
}
```

```
VB:
Class MainWindow

    Private Sub Button1_Click(
    ByVal sender As System.Object,
    ByVal e As System.Windows.RoutedEventArgs)
    Handles Button1.Click

    End Sub

End Class
```

刚创建的 Click 事件处理程序是清单 8-1 中您看到的高亮方法 button1_Click（VB 中为 Button1_Click）。我们在第 4 章中介绍了委托和事件，您可以复习该章以更好地理解此方法如何处理 Click 事件。请注意，VB 代码展示了在 VB 中处理事件的另一种方式，即通过显式指定 Handles Button1.Click。基本上，当用户单击名为 button1 的按钮时，将调用此处理程序。这说明了事件驱动编程的概念，即您编写处理程序（例如 button1_Click），根据用户操作运行代码。除了在代码隐藏中创建事件处理程序外，VS 还会将方法名称添加到属性窗口事件选项卡上的 Click 事件中，如图 8-9 所示。

除了在属性窗口中创建处理程序方法并分配方法名称外，VS 还会将该方法作为属性添加到 XAML 中的 Button 控件，如下所示。XAML 与编程语言无关，无论您使用 C# 还是 VB 进行编码，其工作方式都相同：

```
<Button Content="Button" Height="23" HorizontalAlignment="Left" Margin="76, 43, 0, 0" Name="button1" VerticalAlignment="Top" Width="75" Click="button1_Click" />
```

请注意方法名称中使用的命名约定 controlName_Event。controlName 部分来自控件的名称（即 button1），而 event 是正在处理的事件。问题在于 button1 没有意义，当您稍后返回此代码时，会因为看到名为 button1_Click、button2_Click 等的方法而感到困惑。要解决命名问题，您应该在对控件进行任何其他操作之前先为其指定适当的名称。

要撤销此操作，请返回属性窗口的事件选项卡。请记住在设计器中选择 Button。属性窗口左上角包含控件的 ID，您应将其从 button1 更改为有意义的名称。例如，如果按钮的目的是为客户创建新订单，您可以将按钮命名为 NewOrderButton。然后删除分配给 Button Click 事件的事件处理程序。图 8-10 显示了属性窗口中的这些更改。现在 ID 和事件处理程序更易读。

删除事件处理程序并为控件指定新 ID 后，再次双击 Click 事件。VS 会为您创建一个新的事件处理程序，如下所示：

C#:

```
private void button1_Click(object sender, RoutedEventArgs e)
{
}
private void NewOrderButton_Click(object sender, RoutedEventArgs e)
{
}
```





![](img/57f8685d8b653269d84a489497e4dd61_255_0.png)

图 8-10 可读的按钮 ID 和事件处理程序名称

```vb
VB:
Class MainWindow
    Private Sub Button1_Click(
        ByVal sender As System.Object,
        ByVal e As System.Windows.RoutedEventArgs)
    End Sub

    Private Sub NewOrderButton_Click(
        ByVal sender As System.Object,
        ByVal e As System.Windows.RoutedEventArgs) Handles
        NewOrderButton.Click
    End Sub
End Class
```

前面的代码同时显示了旧的 button1_Click（VB 中的 Button1_Click）事件处理程序和新的 NewOrderButton_Click 事件处理程序。你可能会好奇，为什么在属性窗口中从 Click 事件删除了 button1_Click 事件处理程序后，它并没有被删除，但这有充分的理由。如果你已经在事件处理程序中编写了代码怎么办？VS 倾向于安全一侧，不会删除你的代码。使用前面的步骤，你有两个事件处理程序并排存在，这意味着你可以轻松地将代码从 button1_Click 复制到 NewOrderButton_Click，然后删除 button1_Click 事件处理程序。到目前为止，我们还没有为事件处理程序编写任何代码，你将在下一节中了解相关内容。

## 编写事件处理程序

当用户单击按钮时，你可能想要执行的任务之一是打开一个新窗口。首先需要做的是添加一个新窗口。要使其正常工作，你需要打开解决方案资源管理器，右键单击你正在使用的项目，选择“添加 | 新建项”，选择“窗口 (WPF)”，将窗口命名为 NewOrder.xaml，然后单击“添加”。这将在设计器中创建一个新窗口。

提示
项目的“添加 | 新建项”上下文菜单中包含“窗口”条目，在创建新窗口时可以节省几次单击。

设计器加载后，你可以按 F7 快速打开代码隐藏文件。在代码隐藏文件中，你将看到以下代码：

```csharp
C#:
public partial class NewOrder : Window
{
    public NewOrder()
    {
        InitializeComponent();
    }
}
```

```vb
VB:
Public Class NewOrder
End Class
```

请注意，此代码中的类名为 NewOrder，说明窗口只是另一个类。如你所知，你可以实例化类并调用其方法，这就是你将用于从 MainWindow 窗口的代码隐藏文件中的 NewOrder_Click 事件处理程序打开此窗口的技术。

在实践中，你将使用所需的任何控件填充 NewOrder 窗口以实现新订单。你将通过拖放控件来填充窗口，就像本示例中的 Button 一样。不过，我们暂时跳过该任务，因为当前重点是向 NewOrderButton_Click 事件处理程序添加代码，以便你学习如何编写事件处理程序并打开另一个窗口。返回 MainWindow.xaml.cs 中的 NewOrderButton_Click 事件处理程序，并添加以下代码：

```csharp
C#:
private void NewOrderButton_Click(object sender, RoutedEventArgs e)
{
    NewOrder newOrd = new NewOrder();
    newOrd.Show();
}
```

```vbnet
VB:
Private Sub NewOrderButton_Click (
    ByVal sender As System.Object,
    ByVal e As System.Windows.RoutedEventArgs)
    Handles NewOrderButton.Click

    Dim newOrd As New NewOrder
    newOrd.Show()
End Sub
```

由于 NewOrder 是一个类，你可以像前面的代码示例中所示对其进行实例化。要打开窗口，请调用 Show 方法。

现在你有了一个处理事件并打开新窗口的 WPF 程序。按 F5 运行程序。单击“新订单”，观察“新订单”窗口出现。“新订单”窗口不是很有用，因为它缺少控件和数据管理。下一节将向你展示如何向窗口控件填充数据。

## 在 WPF 中使用数据

本节基于你在第 7 章中学到的内容，展示如何将数据绑定到 WPF 控件。绑定是向控件填充和从控件检索数据的过程。你将学习如何在用户界面中显示数据。以下各节中的示例将向你展示如何通过 WPF 执行创建、读取、更新和删除（CRUD）操作。你将首先了解如何插入数据，使用 VS 工具构建数据输入屏幕。然后，你将学习如何通过 DataGrid 读取、修改和删除数据。我们将从单值绑定开始。为了使示例更有趣，我向表中添加了额外字段。你可以复习第 7 章，了解如何向数据库添加字段并创建 LINQ to SQL 实体模型。

## 设置数据源

在窗口中绑定数据之前，你需要一个用于处理数据的数据源。要开始，请更新在第 7 章中创建的 Order 表，使其包含以下字段：

- OrderID, int, 主键, 自动递增
- CustomerID, int
- OrderDate, datetime
- Location, varchar(50)
- Amount, money

然后使用以下字段更新 Customer 表：

- CustomerID, int, 主键, 自动递增
- Name, nvarchar(50)
- Age, int
- Birthday, datetime
- Income, money

数据库更新后，你可以使用第 7 章中描述的相同技术向项目添加 LINQ to SQL 实体模型。

要添加用于绑定的数据源，请在设计器中打开 NewOrder 窗口，并选择“数据 | 添加新数据源”菜单，这将打开“选择数据源类型”窗口，如图 8-11 所示。

连接到数据源有多种方式，包括直接连接到数据库、通过 Web 服务、通过对象或通过 SharePoint。本书将向你展示如何使用 LINQ to SQL，方法是选择“对象”并单击“下一步”，这将显示“选择数据对象”窗口，如图 8-12 所示。

![](img/57f8685d8b653269d84a489497e4dd61_259_0.png)

图 8-11 选择新数据源

在“选择数据对象”窗口中，选中要在应用程序中绑定的每个对象旁边的复选框。本章中的示例使用 Customer 和 Order 对象，如图 8-12 所示，你可以看到它们已被选中。单击“完成”将配置数据源以供应用程序使用。你可以通过选择“数据 | 显示数据源”来查看数据源，如图 8-13 所示。

数据源窗口允许你在窗体上创建与数据源中每个字段绑定的控件。在图 8-13 的数据源窗口中，你可以看到 Customer 和 Object 及其字段都已列出。同样明显的是与每个字段关联的图标。图标描述了应与每个数据字段关联的控件类型。例如，Customer 上的 Name 是 TextBox，因为它是 nvarchar(50)，但 Birthday 是日历控件，因为它是 datetime。如果你不喜欢字段的默认控件类型，可以选择该字段，并从下拉列表中选择另一种控件类型来更改它，如图 8-14 所示。

![](img/57f8685d8b653269d84a489497e4dd61_260_0.png)

图 8-12 选择数据对象

![](img/57f8685d8b653269d84a489497e4dd61_260_1.png)

图 8-13 数据源窗口

![](img/57f8685d8b653269d84a489497e4dd61_261_0.png)

图 8-14 更改字段的控件类型

在图 8-14 中，CustomerID 正在更改为 ComboBox，因为为新订单让用户从列表中选择客户比输入 ID 号更合理。此外，对象默认为 Grid 控件，但在此示例中，我们只想添加新订单，这意味着控件类型应更改为详细。要创建带有绑定到订单数据的控件的新订单窗体，请在数据源窗口中选择 Order 对象，并将订单拖放到 NewOrder 窗口的设计器上。图 8-15 显示了这个新窗口。

图 8-15 显示了 VS 如何添加一个带有两列和 Order 表中每个字段一行的 Grid 布局。如所述，CustomerID 是 ComboBox，OrderDate 是日历控件。VS 足够智能，在标签中的单词之间添加了空格，但 VS 没有将“保存”按钮放在屏幕上，这是你需要执行以保存数据的操作。除了向设计器添加控件外，VS 还向 NewOrder 窗口的 XAML 添加了以下 CollectionViewSource 控件：

```xml
<Window.Resources>
    <CollectionViewSource x:Key="orderViewSource"
        d:DesignInstance="{d:DesignInstance my:Order, CreateList=True}" />
</Window.Resources>
```



![](img/57f8685d8b653269d84a489497e4dd61_262_0.png)

图 8-15 通过数据源绑定的控件

这就是为什么能够读取窗口的 XAML 很重要的另一个原因，这样你可以看到像这样的对象是如何被添加的，并在需要时对其进行配置。在我们的例子中，需要知道 CollectionViewSource 的名称，即 orderViewSource。需要向 CollectionViewSource 添加一个 Order 对象，以便绑定到它的控件有地方保存用户输入的数据。按 F7 查看 VS 添加到 Window Loaded 事件处理程序中的代码，如下所示：

```
C#:
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    System.Windows.Data.CollectionViewSource
    orderViewSource =
    (System.Windows.Data.CollectionViewSource)
    (this.FindResource("orderViewSource"));
    // Load data by setting the
    // CollectionViewSource.Source property:
    // orderViewSource.Source = [generic data source]
}
```

```
VB:
Private Sub Window_Loaded(
    ByVal sender As System.Object,
    ByVal e As System.Windows.RoutedEventArgs) Handles MyBase.Loaded

    Dim OrderViewSource As System.Windows.Data.CollectionViewSource
        = CType(Me.FindResource("OrderViewSource"),
        System.Windows.Data.CollectionViewSource)
    'Load data by setting the CollectionViewSource.Source property:
    'OrderViewSource.Source = [generic data source]
End Sub
```

前面的框架代码仅提供对 OrderViewSource 的引用，仅此而已。代码中被注释的部分暗示了如何填充该控件。但是，我们不感兴趣用数据填充 OrderViewSource，因为此屏幕的目的是插入新记录。相反，正确的方法是绑定一个空对象。稍后，你将看到在用户填写表单并单击保存按钮后，如何从该对象中提取数据。除了将空 Order 对象分配给 OrderViewSource 之外，还需要填充包含客户列表及其 ID 的 ComboBox。以下代码是对 Window_Loaded 事件处理程序的修订，它将空 Order 对象分配给 OrderViewSource，并将客户绑定到保存客户的 ComboBox：

```
C#:
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    var orderViewSource =
        FindResource("orderViewSource") as CollectionViewSource;
    orderViewSource.Source =
        new List<Order>
        {
            new Order
            {
                OrderDate = DateTime.Now
            }
        };

    customerIDComboBox.ItemsSource =
        from cust in new MyShopDataContext().Customers
        select cust;
}
```

```
VB:
Private Sub Window_Loaded(
    ByVal sender As System.Object,
    ByVal e As System.Windows.RoutedEventArgs) Handles MyBase.Loaded
Dim OrderViewSource As CollectionViewSource =
    CType(FindResource("OrderViewSource"), CollectionViewSource)
OrderViewSource.Source =
    New List(Of Order) From
    {
        New Order With
        {
            .OrderDate = DateTime.Now
        }
    }
CustomerIDComboBox.ItemsSource =
    From cust In New MyShopDataContext().Customers
End Sub
```

对 Window_Loaded 的前面重写完成了两件事：将订单分配给 orderViewSource，并使用客户填充 customerIDComboBox。分配给 orderViewSource 的 Source 属性的 Order 对象是空的，只是将今天的日期分配给了 OrderDate，演示了如何设置默认值。当用户在页面上填写表单时，WPF 将使用数据填充此 Order，因为它通过 orderViewSource 与屏幕上的控件进行数据绑定。本节向你展示了如何将数据分配给控件，但某些控件需要更多关注，以确保它们正确显示数据。下一部分将详细说明为了使 ComboBox 工作你必须做什么。

## 配置 ComboBox

特别复杂的一些需要配置的控件是 ComboBox 和 ListBox。原因是它们有几个不同的属性必须设置，以确保所选内容可以被读取并正确引用回原始数据源。本节不试图教你关于 WPF 绑定的知识，因为有关该主题的整本书都有多个章节。相反，你将学习一项基本技能，帮助你弄清楚如何在 ComboBox 控件上设置正确的属性。这样做，你将更好地了解 VS 的功能，这些功能可帮助你执行设置控件的任务。

前面的示例将针对 Customer 对象的 LINQ 查询结果分配给 customerIDComboBox，但这只是使组合框正常工作的第一步；你必须指定 Customer 的哪个属性必须显示，Customer 的哪个属性映射到 Order，以及 Order 的哪个属性将所选项绑定到。要执行此绑定，请在设计器中打开 NewOrder.xaml 文件，选择组合框，并按表 8-2 所述设置属性。

以下 XAML 显示了你应在属性窗口中根据表 8-2 进行的设置结果：

```
<ComboBox DisplayMemberPath="Name"
    SelectedValuePath="CustomerID"
    SelectedValue="{Binding CustomerID}"
    Grid.Column="1" Grid.Row="1"
    Height="23" HorizontalAlignment="Left"
    Margin="3" Name="customerIDComboBox"
    VerticalAlignment="Center" Width="120">
</ComboBox>
```

DisplayMemberPath 和 SelectedValuePath 是绑定到 ComboBox 的 Customer 对象的属性名称。但是，SelectedValue 语法使用绑定表达式，其中 Path 标识将通过 SelectedValuePath 分配给的 Order 的属性。SelectedValue 的绑定基于在 Window_Loaded 中分配给 orderViewSource 的 Source 属性的 Order 对象。环环相扣，orderViewSource 是包含 Grid 布局的默认绑定所基于的内容；它是在将 Order 数据源拖放到设计器表面上时设置的。

现在你有一个显示数据的输入窗体，允许用户输入新订单信息。用户填写表单后，你需要保存数据，这将在下一部分讨论。

## 读取和保存数据

接下来，当用户单击保存时，你希望保存订单。为此，向窗体添加一个 Button 控件，将其 Content 属性设置为 Save，并将其 Name 属性设置为 SaveButton，这在本章前面已经学习过如何操作。然后双击 Save 以创建如下所示的 Click 事件处理程序：

```
C#:
private void SaveButton_Click(object sender, RoutedEventArgs e)
{
    CollectionViewSource orderViewSource =
    FindResource("orderViewSource") as CollectionViewSource;

    List<Order> ordList =
    orderViewSource.Source as List<Order>;
    Order ord = ordList.FirstOrDefault();

    var ctx = new MyShopDataContext();
    ctx.Orders.InsertOnSubmit(ord);
    ctx.SubmitChanges();

    MessageBox.Show("Order Saved!");
}
```

```
VB:
Private Sub SaveButton_Click(
    ByVal sender As System.Object,
    ByVal e As System.Windows.RoutedEventArgs)
    Handles SaveButton.Click

    Dim OrderViewSource As CollectionViewSource =
    CType(FindResource("OrderViewSource"), CollectionViewSource)
```



```
Dim ordList As List(Of Order)
ordList = CType(OrderViewSource.Source, List(Of Order))
Dim ord As Order
ord = ordList.FirstOrDefault()

Dim ctx As New MyShopDataContext

ctx.Orders.InsertOnSubmit(ord)
ctx.SubmitChanges()

MessageBox.Show("Order Saved!")
End Sub
```

在 SaveButton_Click 事件处理程序结束之前，它会向用户显示一个带有状态消息“订单已保存”的消息框。MessageBox 类有多个 Show 方法的重载，允许你指定按钮、图标等。

迄今为止，你已学习如何创建用于向数据库添加新记录的输入窗体。下一节将在此基础上展示如何使用 DataGrid 查看、修改和删除记录。

## 使用 DataGrid

DataGrid 是处理需要以多行多列显示的数据的最佳选择。本节将展示如何使用网格显示、更新和删除项目。首先，我们将显示订单。

我们将基于前一个示例中创建的数据源在网格中显示数据。首先，你需要通过选择“数据 | 打开数据源”打开“数据源”窗口。前一节将 CustomerID 指定为 ComboBox。如果你跟随操作，你会希望在“数据源”窗口中单击 Order 对象的 CustomerID 并选择 TextBox，将其更改为 TextBox。通过在“数据源”窗口中选择 Order 对象的组合框并选择 DataGrid 选项，将 Order 的控件类型从窗体更改为网格。在设计器中打开 MainWindow.xaml 文件，并将 Order 从“数据源”窗口拖放到设计器。请记住，有一个“新建订单”按钮，你需要将其移动到窗体底部。另外，添加另一个按钮，将其 Name 属性设置为 UpdateButton，将其 Content 属性设置为“更新”。将“新建订单”和“更新”按钮定位在窗体底部。调整控件大小并移动它们，使其看起来如图 8-16 所示。

与前一节中的窗体视图一样，VS 在将 Order 添加到设计器时向窗口添加了一个 CollectionViewSource。以下 Window_Loaded 事件处理程序提供要在网格中显示的 Order 数据：

![](img/57f8685d8b653269d84a489497e4dd61_268_0.png)

## 图 8-16 在网格中显示信息

C#:

```
private MyShopDataContext m_ctx = new MyShopDataContext();
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    CollectionViewSource orderViewSource =
        FindResource("orderViewSource") as CollectionViewSource;
    orderViewSource.Source =
        from ord in m_ctx.Orders
        select ord;
}
```

VB:

```
Dim m_ctx As New MyShopDataContext
Private Sub Window_Loaded(
    ByVal sender As System.Object,
    ByVal e As System.Windows.RoutedEventArgs)
    Handles MyBase.Loaded

    Dim OrderViewSource As CollectionViewSource =
        CType(FindResource("OrderViewSource"), CollectionViewSource)

    OrderViewSource.Source =
        From ord In m_ctx.Orders
        Select ord

End Sub
```

此代码将订单加载到网格中。请注意，MyShopDataContext（m_ctx）是 Window_Loaded 方法处理程序外部的字段。它被提升到字段级别，以便同一实例可在多个方法中使用。如图 8-16 所示，窗体上还有一个“更新”按钮。双击“更新”按钮生成了以下 Click 事件处理程序，用于将更改（例如更新和删除）保存到网格中：

C#:

```
private void UpdateButton_Click(object sender, RoutedEventArgs e)
{
    m_ctx.SubmitChanges();

    MessageBox.Show("Updates and Deletes Saved!");
}
```

VB:

```
Private Sub UpdateButton_Click(
    ByVal sender As System.Object,
    ByVal e As System.Windows.RoutedEventArgs)
    Handles UpdateButton.Click

    m_ctx.SubmitChanges()

    MessageBox.Show("Updates and Deletes Saved!")
End Sub
```

运行程序时，你可以添加新行、修改现有行的单元格，或通过选择行并按键盘上的 Delete 键来删除行。对网格进行更改后，单击“更新”，这将调用前面的 UpdateButton_Click 事件处理程序。

要了解此工作原理，请记住，Window_Loaded 事件处理程序将 Order 对象集合分配给了 CollectionViewSource（orderViewSource），该源与网格数据绑定。网格的每一行都绑定到 Order 对象的一个实例。每个 Order 对象都是 LINQ to SQL MyShopDataContext 的一部分。由于我们使用的是字段 m_ctx，因此 Window_Loaded 方法和 UpdateButton_Click 方法都使用同一对象实例。在网格中进行更改时，这些更改会保存在更改行的 Order 对象中。Order 对象会通知 MyShopDataContext 它们已更改，这是 LINQ to SQL 提供的一项服务。UpdateButton_Click 方法使用 m_ctx，即了解 Order 对象更改的 MyShopDataContext。在 m_ctx 上调用 SubmitChanges 会将所有更改保存到数据库。

你可能需要多次阅读前一段才能理解其工作原理。如果仍然模糊，回顾本书前面的语言章节以了解对象如何实例化和使用，并回顾第 7 章以确保你理解数据操作的全貌，这可能会有所帮助。

## 摘要

尽管关于 WPF 还有很多需要学习的内容，但这是一本初学者指南，旨在为你提供基础知识，以便你能开始朝正确的方向前进。现在你应该能够创建新的 WPF 项目。你了解了布局控件及其如何让你管理控件在窗体上的显示方式。一个节解释了使用控件所涉及的窗口。尽管 WPF 和许多第三方产品附带了许多可用的控件，但请记住，使用控件的概念大致相同：拖放和配置属性。大多数应用程序都处理数据，因此本章在你对 LINQ to SQL 的了解基础上，展示了如何将此数据管理知识应用于创建用户可用于管理其数据的用户界面。

本章向你介绍了使用桌面应用程序，这些应用程序仍然非常必要且流行。然而，当今许多应用程序是为 Internet 编写的。下一章将展示如何使用 ASP.NET 构建 Web 应用程序。

## 第 9 章
使用 ASP.NET MVC 创建 Web 应用程序

## 关键技能与概念

- 了解 MVC 的含义
- 创建模型
- 创建控制器
- 创建视图
- 在 ASP.NET MVC 中处理数据

ASP.NET 是一种用于构建 Web 应用程序的 .NET 技术。VS 通过工具箱、设计器和属性窗口以及解决方案资源管理器等窗口为构建 Web 应用程序提供支持。本章将展示如何使用 ASP.NET MVC。MVC 是 Model View Controller（模型 - 视图 - 控制器）的缩写，是构建应用程序的一种知名设计模式。你将了解 MVC 的工作原理及其在 ASP.NET MVC 中的实现方式。让我们先从帮助你理解 MVC 是什么开始。

## 理解 ASP.NET MVC

要成功使用 ASP.NET MVC，所需的基本知识是模型 - 视图 - 控制器模式。在 MVC 中，模型、视图和控制器是三个独立的对象。表 9-1 描述了每个 MVC 对象的用途。使用 MVC 时，你可以清晰地关注点分离，其中模型、视图和控制器各有明确的职责。这使得编写良好的程序变得更加容易，以后可以返回来修复错误和添加新功能。除了了解这三个对象各自是什么之外，你还必须理解它们之间的关系。图 9-1 说明了模型、

| MVC 对象 | 用途 |
| :--- | :--- |
| 模型 | 模型由业务对象和数据组成。 |
| 视图 | 每个 MVC 应用程序通常都有一个用户界面，用于向用户显示信息并允许用户输入数据。视图显示的数据从模型读取，用户添加到视图的数据会分配给模型。 |
| 控制器 | 控制器协调应用程序的活动。当用户为你的应用程序发出请求时，ASP.NET MVC 会调用控制器。控制器将与模型和视图通信，以确保程序正确运行。 |

表 9-1 MVC 对象的用途





![](img/57f8685d8b653269d84a489497e4dd61_274_0.png)

图 9-1 模型-视图-控制器模式

视图，和控制器，包括它们之间的关系。模型、视图和控制器之间的关系有多种变体，因此图 9-1 并非对所有场景的理论上正确的描述，而是一个简化图，旨在帮助你入门。

在图 9-1 中，你可以看到控制器同时引用了视图和模型。考虑到控制器管理应用程序的操作，这很合理。控制器在响应用户请求时执行。由于控制器还负责协调模型和视图之间的活动，你可以在图 9-1 中看到控制器引用模型的关系。视图引用模型，因为视图必须将数据绑定到用户界面，并需要知道有哪些数据可用。模型不引用视图或控制器。模型是一个持有数据以及任何有助于管理该数据的其他成员（例如用于执行验证的方法）的对象。

ASP.NET MVC 操作的典型操作序列始于对控制器的请求。控制器将执行请求的操作，并与模型协作。然后控制器将模型交给视图并运行视图。视图将显示模型数据，并与用户交互以执行任何屏幕操作。基于用户与视图的交互，将向控制器发出更多请求以重复此过程。本章的其余部分将向你展示如何编写代码使此过程正常工作，从创建新的 ASP.NET MVC 项目开始。

## 启动 ASP.NET MVC 项目

与 VS 中的任何其他项目一样，你通过选择“文件 | 新建 | 项目”打开“新建项目”窗口。然后创建一个名为 MyShopCS（VB 对应 MyShopVB）的 ASP.NET MVC 2 Web Application 项目。VS 会询问你是否要创建测试项目，你可以选择是或否。选择是会将单元测试项目添加到解决方案中。你可以任选其一，目前这无关紧要，因为我们不会在此处讨论此主题，但这绝对值得你自行探索。图 9-2 显示了解决方案资源管理器中的新项目。

VS 创建了几个包含可用代码的文件夹：

- 模型、视图和控制器文件夹分别存放 MVC 模型、视图和控制器的代码。
- 前面的章节已经解释了“属性”和“引用”文件夹的用途。
- App_Data 文件夹旨在允许你随应用程序一起发布本地数据库，非常适合小型程序，因为你可以使用免费的 SQL Express 数据库。请参阅随附的注释，了解如何在 App_Data 文件夹中添加数据库。
- Content 文件夹是用于添加任何层叠样式表 (CSS) 文件的位置。CSS 是一种用于定义网站布局和外观的标准化语言。

![](img/57f8685d8b653269d84a489497e4dd61_275_0.png)

图 9-2 全新的 ASP.NET MVC 项目

- Scripts 文件夹存放 JavaScript 文件，其中包括 jQuery 和 ASP.NET AJAX 客户端库。JavaScript 有助于使视图更具交互性，并能有效提供令人愉悦的用户体验。
- Global.asax 文件存放在应用程序生命周期不同阶段运行的代码：我们将在本章后面讨论路由时研究此文件。
- web.config 文件存放配置信息，例如数据库连接字符串以及你不希望硬编码到应用程序中的更多项目。

**注意**

如果你想随应用程序一起发布本地数据库，可以右键单击项目的 App_Data 文件夹，选择“添加 | 新建项”，导航到“数据”，并选择 SQL Server 数据库。这将在 App_Data 文件夹下添加一个空白的 *.mdf 数据库文件。你可以通过服务器资源管理器使用第 7 章中学到的技术来操作此数据库，以添加表和其他对象。请记住，部署目标服务器必须安装 SQL Server Express，否则数据库操作将无法正常工作。

新建项目向导生成的代码将能够运行，按 F5 执行应用程序将显示类似于图 9-3 的屏幕。当出现询问是否要以调试模式运行程序的屏幕时，单击确定。这将修改 web.config 文件以允许调试，这正是开发应用程序时所需要的。

![](img/57f8685d8b653269d84a489497e4dd61_276_0.png)

图 9-3 运行 ASP.NET MVC 项目生成的默认代码

VS 生成的骨架代码为你提供了一些可用于构建和推进的示例。VS 未生成的一项是模型，将在下一部分讨论。

## 创建模型

如前所述，模型代表应用程序的数据。本节中的示例使用 LINQ to SQL 为该应用程序生成模型。要创建模型，请右键单击“模型”文件夹，选择“添加 | 新建项”，然后选择 LINQ to SQL。这将创建一个 *.dbml 文件，你应向其中添加 Customer 和 Order 实体，使用与第 7 章中描述的相同技术。

在更复杂的场景中，你会有其他对象来保存业务逻辑或与 LINQ to SQL 不相关的其他数据。本书将任务保持在基础级别，以便你了解如何使用 VS。你可以将模型对象放在“模型”文件夹或单独的类库中。本章使用“模型”文件夹。

## 构建控制器

请求直接发送到控制器，如前面所述。如图 9-2 所示，MVC 项目有一个控制器文件夹。控制器类通常位于控制器文件夹中。图 9-2 显示控制器文件夹中有两个文件：AccountController.cs 和 HomeController.cs。清单 9-1 显示了 HomeController.cs 文件的内容。

清单 9-1 HomeController 类

```
C#:
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace MyShop.Controllers
{
    [HandleError]
    public class HomeController : Controller
    {
        public ActionResult Index()
        {
            ViewData["Message"] = "Welcome to ASP.NET MVC!";
            return View();
        }

        public ActionResult About()
        {
            return View();
        }
    }
}
```

```
VB:
<HandleError()> _
Public Class HomeController
    Inherits System.Web.Mvc.Controller

    Function Index() As ActionResult
        ViewData("Message") = "Welcome to ASP.NET MVC!"
        Return View()
    End Function

    Function About() As ActionResult
        Return View()
    End Function
End Class
```

清单 9-1 演示了 ASP.NET MVC 与约定的紧密结合。请注意，类名是 HomeController。将 Controller 追加到类名是 ASP.NET MVC 用于识别哪些类是控制器的约定。此外，类中的方法在 ASP.NET MVC 中称为操作。使用控制器文件夹存放控制器、将类名追加 Controller 以及可用操作，都是你必须遵循的约定。以下 URL（浏览器地址）演示了这些约定如何支持路由以查找控制器并调用 About 操作。如果你运行应用程序并单击“关于”选项卡，可以看到此 URL：

```
http://localhost:1042/Home/About
```

URL 中的 http://localhost:1042 部分是 VS 内置的 Web 服务器，无需 Internet Information Server (IIS) 等 Web 服务器即可运行 Web 应用程序。数字 1042 是 Web 服务器生成的随机端口号，你的端口号可能不同。

> **提示**
> 
> 你可以更改 VS Web 服务器的端口号。如果在解决方案资源管理器中右键单击项目并选择“属性”，然后在左侧选择 Web 选项卡，在“服务器”下，你可以指定特定端口或做出其他 Web 服务器选择。

对于 ASP.NET MVC，URL 的重要部分是 /Home/About。Home 是控制器的名称，ASP.NET MVC 将 Controller 追加到 URL 名称，查找 HomeController 类（如清单 9-1 所示，位于控制器文件夹中），这就是为什么确保在正确位置创建文件很重要。About 是一个操作，对应于清单 9-1 中显示的 About 方法。类似于 About 方法，Index 操作通过以下 URL 运行：

```
http://localhost:1042/Home/Index
```

在本章后面的部分中，你将了解 ASP.NET MVC 如何执行路由，该路由将 URL 映射到控制器。

清单 9-1 中的 Index 和 About 操作都调用一个名为 View 的方法。这是调用与操作方法同名的视图的约定。例如，在 Index 操作中调用 View 将显示名为 Index 的视图，在 About 方法中调用 View 将显示名为 About 的视图。

还需要指出的一点是，Index 操作如何将一个字符串分配给名为 ViewData 的集合。ViewData 集合是控制器将模型数据传递给视图的一种方式。我将在本章后面部分更多地介绍控制器，包括如何创建自己的控制器，但现在，让我们快速回顾一下视图，以便你可以看到控制器调用视图时会发生什么。

## 显示视图

视图是在浏览器中显示并允许与用户交互的内容。视图可以显示控制器传递给它的任何信息。例如，请注意，清单 9-1 中的 Index 操作将字符串“Welcome to ASP.NET MVC!”以“Message”键分配给 ViewData 集合。

## 查看视图内部

图 9-3 显示了浏览器中的视图，显示了该消息。清单 9-2 显示了显示该消息的视图的超文本标记语言 (HTML)。视图实际上是 HTML 和 ASP.NET 标记的组合，有时称为 ASPX，但本章余下部分我将统一称其为 HTML。





## 清单 9-2 视图的 HTML

```
<%@ Page Language="C#"
    MasterPageFile="~/Views/Shared/Site.Master"
    Inherits="System.Web.Mvc.ViewPage" %>

<asp:Content ID="indexTitle"
    ContentPlaceHolderID="TitleContent"
    runat="server">
    Home Page
</asp:Content>

<asp:Content ID="indexContent"
    ContentPlaceHolderID="MainContent"
    runat="server">
    <h2><%= Html.Encode(ViewData["Message"]) %></h2>
    <p>
    To learn more about ASP.NET MVC visit
    <a href="http://asp.net/mvc" title="ASP.NET MVC Website">
        http://asp.net/mvc</a>.
    </p>
</asp:Content>
```

对清单 9-2 简单浏览可知，其中包含一个 Page 指令及若干个 Content 容器。Page 指令指定了 MasterPage 和 Inherits 属性。MasterPage 是一个独立文件，用于保存可在站点所有页面上显示的通用 HTML。您很快就会了解 MasterPage 的工作原理，但在此之前，让我们先专注于清单 9-2 中的当前文件。ASP.NET MVC 会在幕后将此 HTML 编译为代码，生成的代码将派生自 Inherits 属性所定义的类。

第一个 Content 容器可存放进入 HTML 标头的元数据。第二个 Content 容器包含将在屏幕上显示的信息。请注意绑定标签 `<%=` 和 `%>` 内部的 `Html.Encode(ViewData["Message"])`。每当您添加代码或需要访问由 Controller 传递的 ViewData 时，都会使用绑定标签。Encode 是 `Html` 类的多个辅助方法之一，您很快就会看到更多此类方法。`Encode` 的目的是出于安全考虑，将 HTML 标记转换为其编码表示形式，以确保用户看不到任何有害的 JavaScript 或其他可能执行的标记。`ViewData["Message"]` 应该很熟悉，因为它在清单 9-2 的 Index 操作中设置过，但现在正由此视图读取并在屏幕上显示。

## 组织视图文件

图 9-2 中的文件结构显示，视图位于 Views 文件夹中，并具有 *.aspx 文件扩展名。Views 文件夹下的每个子文件夹对应一个控制器，子文件夹中的视图通常对应控制器操作。当控制器通过调用 View 将控制权传递给视图时，ASP.NET MVC 会在 Views 文件夹中搜索视图，子文件夹名称与控制器相同，文件名与调用视图的操作相同。

请注意，有一个 Shared 文件夹。有时，您希望有一个视图被两个或多个控制器操作共享，可以将这些共享视图放在 Shared 子文件夹中。每当 ASP.NET MVC 在以控制器命名的子文件夹中找不到视图时，就会在 Shared 文件夹中搜索该视图。Shared 子文件夹中的一个重要文件是 MasterPage，将在下一节讨论。

## 分配 MasterPage 文件

Web 上的大多数网站都有多个带有公共元素的页面。它们都有相同的标题、菜单、侧边栏和页脚。初次构建网站时，您可以毫无困难地复制这些公共内容，但这种复制粘贴式的重复将在未来带来很多麻烦。第一次需要更改公共元素时，您将需要访问每个页面。如果网站只有几个页面，没问题，但现实是，任何成功的网站都会增长到几十个或几百个页面。每次公共内容更改时，都试图更新网站上的每个页面，这已不切实际。

MasterPage 派上用场了，它允许您在一个位置指定公共内容，从而拥有使用 MasterPage 的内容页面。每当公共内容发生更改时，您更新 MasterPage，使用 MasterPage 的网站上的每个页面都会自动更新。清单 9-3 显示了 ASP.NET MVC 创建的 MasterPage，清单 9-2 中的内容页面使用该 MasterPage。

## 清单 9-3 一个 MasterPage

```html
<%@ Master Language="C#" Inherits="System.Web.Mvc.ViewMasterPage" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>
        <asp:ContentPlaceHolder ID="TitleContent"
            runat="server" />
    </title>
    <link href="../Content/Site.css"
        rel="stylesheet" type="text/css" />
</head>

<body>
    <div class="page">

        <div id="header">

            <div id="title">
                <h1>My MVC Application</h1>
            </div>

            <div id="logindisplay">
                <%= Html.RenderPartial("LogOnUserControl"); %>
            </div>

            <div id="menucontainer">

                <ul id="menu">
                    <li>
                        <%= Html.ActionLink("Home", "Index", "Home") %>
                    </li>
                    <li>
                        <%= Html.ActionLink("About", "About", "Home") %>
                    </li>
                </ul>

            </div>

        </div>

        <div id="main">
            <asp:ContentPlaceHolder ID="MainContent" runat="server" />
        </div>

        <div id="footer">
        </div>
    </div>
</body>
</html>
```

从清单 9-3 的顶部向下看，您可以看到页面顶部的 MasterPage 指令，它声明这是一个 MasterPage，ASP.NET MVC 将适当地处理该页面。DTD 是一个标签，指定该页面支持哪些 Web 标准，浏览器会读取它，以帮助确定显示页面的最佳方式。

页面的其余部分包含在 HTML 标记和 ASP.NET MVC 标记中。html 标记声明这是一个 HTML 文档。HTML 文档有两个部分，head 和 body，head 用于描述页面的元数据，body 包含显示内容。

在 HTML 中，div 标记用于划分一块 HTML，对页面的布局和组织很有用。Hx 标记（x 为 1 到 6 之间的数字）描述标题，其中 h1 最大，h6 最小。

ContentPlaceHolder 控件对 MasterPage 的成功至关重要。如果您查看清单 9-2 中的 Content 标记，会发现它们有一个 ContentPlaceHolderID，与清单 9-3 中 ContentPlaceHolder 控件的 ID 属性匹配。这意味着，当视图呈现时，MasterPage 将显示，ASP.NET MVC 会将内容页面的 Content 区域注入到 MasterPage 匹配的 ContentPlaceHolder 中。ASP.NET MVC 知道使用哪个 MasterPage，因为如清单 9-2 所示，Page 指令指定了 MasterPage 属性。

如果您还记得上一节的内容，清单 9-2 有一个用于 Html 编码器辅助方法的绑定表达式。清单 9-3 中的 MasterPage 介绍了另外两个 Html 辅助方法，RenderPartial 和 ActionLink。

ActionLink 方法有三个参数：id、controller 和 action。当 ActionLink 在浏览器中呈现时，它会转换为一个带有 id 的锚标记 a，该 id 在 ActionLink 的第一个参数中指定。当用户在浏览器中单击链接时，应用程序将导航到 ActionLink 第三个参数中的控制器，并调用 ActionLink 第二个参数中的操作。因此，如果用户单击 ActionLink("About", "About", "Home") 生成的链接，ASP.NET MVC 将调用 Home 控制器的 About 操作。下一节将更详细地讨论 RenderPartial。

## 部分视图（又称用户控件）

经常会出现这种情况：您在一个页面上编写了视图内容，需要在两个或多个页面上使用完全相同的内容。如 MasterPage 部分所述，您希望避免更新多个页面上相同内容所带来的维护工作。虽然 MasterPage 适用于装饰整个站点页面的内容，但部分视图非常适合在站点不同页面上有限地重用视图内容。

部分视图有用的一个很好的示例，体现在 ASP.NET MVC 项目向导生成的代码中，它创建了 LogonUserControl.ascx。部分视图和用户控件这两个术语是同义词，其中用户控件一词对曾使用过早期版本 ASP.NET Web Forms 的开发人员来说很熟悉。部分视图与 ASP.NET MVC 对视图的观点一致，部分视图不是一个完整的视图，而是一段可与多个视图重用的视图内容。这个控件物理位于 Views Shared 文件夹中，并非巧合，因为它可以在多个页面上使用。请记住，如果 ASP.NET MVC 在以控制器命名的视图文件夹中找不到文件，它会在 Shared 文件夹中查找。清单 9-4 显示了 LogonUserControl.ascx 的内容。

## 清单 9-4 部分视图的内容

```
<%@ Control Language="C#"
    Inherits="System.Web.Mvc.ViewUserControl" %>
<%
    if (Request.IsAuthenticated) {
%>
Welcome <b><%= Html.Encode(Page.User.Identity.Name) %></b>!
[ <%= Html.ActionLink("Log Off", "LogOff", "Account") %> ]
<%
    } else {
%>
[ <%= Html.ActionLink("Log On", "LogOn", "Account") %> ]
<%
    }
%>
```

清单 9-4 顶部的 Control 指令表明这是一个部分视图。在控件中，您可以看到一个 if 语句，其中语言语法被 <% 和 %> 绑定符号包围。用于分隔代码和标记的额外语法可能需要一点时间来适应，但在 MVC 应用程序中控制标记呈现方式是典型的。Request 对象的 IsAuthenticated 属性告诉当前用户是否已登录，逻辑确保显示适当的消息。ActionLink Html 辅助方法生成带有 Account 控制器操作 URL 的操作标记。我们几乎没有涉及路由以及 URL 如何匹配控制器和操作，但下一节将更深入地解释路由的工作原理。





## 管理路由

ASP.NET MVC 具有一个路由系统，可将 URL 与带有操作的控制器以及传递给这些操作的参数进行匹配。当你启动新的 ASP.NET MVC 项目时，默认路由将通过名为 Global.asax 的文件建立，许多影响应用程序的事件都放置在此处。当你运行 ASP.NET MVC 应用程序时，它将使用形式为 http://domain/controller/action/param1/param2/.../paramN?optionalArg=optionalVal 的 URL。以下是示例：

http://localhost:1042/Home/About

在此示例中，localhost:1042 是域，Home 是控制器，About 是操作。当 ASP.NET MVC 看到此 URL 时，它将实例化 HomeController 类并调用 About 方法。

Global.asax 文件具有一个 Application_Start 事件，该事件在应用程序首次运行时被调用。路由在此处设置，以便在应用程序运行期间的所有请求中都可用。清单 9-5 显示了 ASP.NET MVC 项目的默认路由。

### 清单 9-5 设置路由

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace MyShopCS
{
    // Note: For instructions on enabling IIS6 or IIS7 classic mode,
    // visit http://go.microsoft.com/?LinkId=9394801

    public class MvcApplication : System.Web.HttpApplication
    {
        public static void RegisterRoutes(RouteCollection routes)
        {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

            routes.MapRoute(
                "Default",
                "{controller}/{action}/{id}", // URL with parameters
                new {
                    controller = "Home",
                    action = "Index",
                    id = "" // Parameter defaults
                }
            );
        }
        protected void Application_Start()
        {
            RegisterRoutes(RouteTable.Routes);
        }
    }
}
```

```vbnet
' Note: For instructions on enabling IIS6 or IIS7 classic mode,
' visit http://go.microsoft.com/?LinkId=9394802

Public Class MvcApplication
    Inherits System.Web.HttpApplication

    Shared Sub RegisterRoutes(ByVal routes As RouteCollection)
        routes.IgnoreRoute("{resource}.axd/{*pathInfo}")

        ' MapRoute takes the following parameters, in order:
        ' (1) Route name
        ' (2) URL with parameters
        ' (3) Parameter defaults

        routes.MapRoute( _
            "Default", _
            "{controller}/{action}/{id}", _
            New With _
                .controller = "Home", .action = "Index", .id = ""
        )
    End Sub

    Sub Application_Start()
        AreaRegistration.RegisterAllAreas()

        RegisterRoutes(RouteTable.Routes)
    End Sub
End Class
```

清单 9-5 显示，Application_Start 事件调用名为 RegisterRoutes 的方法，并传递 RouteTable 类的 Routes 属性。Routes 属性是一个静态 RouteCollection，这意味着整个应用程序只有一个副本，并且它将保存多个路由。当应用程序启动时，此集合将为空，RegisterRoutes 方法将使用此应用程序的路由填充该集合。

路由通过模式匹配工作，你可以通过 RegisterRoutes 方法中的两条语句看到这一点：IgnoreRoute 和 MapRoute。IgnoreRoute 在你希望让 IIS 请求确切 URL 的情况下很有用。在此示例中，它是任何带有 *.axd 扩展名的文件，无论参数如何。

MapRoute 方法展示了将 URL 匹配到控制器、操作和参数的常见模式。第一个参数是路由名称。第二个参数描述模式，其中每个模式匹配都定义在花括号之间。基于 URL http://localhost:1042/Home/About，模式 {controller}/{action}/{id} 将 Home 匹配到 {controller}，将 About 匹配到 {action}；{id} 没有匹配项。因此，ASP.NET MVC 将“Controller”附加到与 {controller} 匹配的 URL 段，这意味着要实例化的控制器名称是 HomeController。About 是 HomeController 内要调用的方法。由于 About 没有参数，因此提供 {id} 是不必要的。

MapRoute 的第三个参数指定默认值，其中键与模式参数匹配，分配给键的值是 ASP.NET MVC 在未找到与 URL 的模式匹配时所使用的值。以下是几个示例：

- http://localhost:1042 调用 HomeController 的 Index 方法，因为没有匹配的控制器或操作，且默认值为 {controller} 的 Home 和 {action} 的 Index。
- http://localhost:1042/Home 调用 HomeController 的 Index 方法，因为未指定操作，且 {action} 的默认值为 Index。

你可以使用 MapRoute 方法并为参数指定其他默认值来创建自己的自定义路由。

## 构建客户管理应用程序

现在，我们将汇总你所学的 ASP.NET MVC 概念，并描述如何构建一个非常简单的应用程序，用于显示、添加、修改和删除客户。在此过程中，你将了解如何构建支持客户的模型，如何创建带有管理客户操作的自定义控制器，以及如何创建多个视图来处理用户在使用客户时的交互。

## 创建存储库

处理数据的常见模式是构建一个负责所有数据相关操作的存储库。这是促进关注点分离的另一种方式，以便将逻辑隔离到应用程序的特定部分，从而使代码更易于处理。
存储库是一个类，用于对特定数据类型执行创建、读取、更新和删除（CRUD）操作。清单 9-6 显示了用于处理客户对象的存储库。你可以通过右键单击模型文件夹并选择“添加 | 类”来创建此类，并将类命名为 CustomerRepository。代码还假设你已创建名为 MyShop 的 LINQ to SQL *.dbml，其中包含 MyShop（第 7 章中创建的数据库）的 Customers 表的 Customer 实体。

### 清单 9-6 用于处理客户数据的存储库

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace MyShopCS.Models
{
    public class CustomerRepository
    {
        private MyShopDataContext m_ctx
            = new MyShopDataContext();

        public int InsertCustomer(Customer cust)
        {
            m_ctx.Customers.InsertOnSubmit(cust);
            m_ctx.SubmitChanges();
            return cust.CustomerID;
        }

        public void UpdateCustomer(Customer cust)
        {
            var currentCust =
                (from currCust in m_ctx.Customers
                 where currCust.CustomerID == cust.CustomerID
                 select currCust)
                .SingleOrDefault();

            if (currentCust != null)
            {
                currentCust.Age = cust.Age;
                currentCust.Birthday = cust.Birthday;
                currentCust.Income = cust.Income;
                currentCust.Name = cust.Name;
            }

            m_ctx.SubmitChanges();
        }

        public Customer GetCustomer(int custID)
        {
            return
                (from cust in m_ctx.Customers
                 where cust.CustomerID == custID
                 select cust)
                .SingleOrDefault();
        }

        public List<Customer> GetCustomers()
        {
            return
                (from cust in m_ctx.Customers
                 select cust)
                .ToList();
        }

        public void DeleteCustomer(int custID)
        {
            var customer =
                (from cust in m_ctx.Customers
                 where cust.CustomerID == custID
                 select cust)
                .SingleOrDefault();

            m_ctx.Customers.DeleteOnSubmit(customer);
            m_ctx.SubmitChanges();
        }
    }
}
```

```vbnet
Public Class CustomerRepository

    Private m_ctx As New MyShopDataContext

    Public Function InsertCustomer(
        ByVal cust As Customer) As Integer

        m_ctx.Customers.InsertOnSubmit(cust)
        m_ctx.SubmitChanges()
        Return cust.CustomerID

    End Function

    Public Sub UpdateCustomer(ByVal cust As Customer)

        Dim currentCust =
            (From currCust In m_ctx.Customers
             Where currCust.CustomerID = cust.CustomerID
             Select currCust).SingleOrDefault()

        If Not currentCust Is Nothing Then

            With currentCust
                .Age = cust.Age
                .Birthday = cust.Birthday
                .Income = cust.Income
                .Name = cust.Name
            End With

            m_ctx.SubmitChanges()

        End If

    End Sub

    Public Function GetCustomer(ByVal custID As Integer) As Customer

        Dim customer =
            (From cust In m_ctx.Customers
             Where cust.CustomerID = custID
             Select cust).SingleOrDefault()

        Return customer

    End Function

    Public Function GetCustomers() As List(Of Customer)

        Dim customers =
```





```
(From cust In m_ctx.Customers
Select cust).ToList()

Return customers

End Function
```

```
Public Sub DeleteCustomer(ByVal custID As Integer)

Dim customer =

(From cust In m_ctx.Customers
Where cust.CustomerID = custID
Select cust).SingleOrDefault()

m_ctx.Customers.DeleteOnSubmit(customer)
m_ctx.SubmitChanges()

End Sub
End Class
```

你可以在仓库中添加更多方法来处理应用程序所需的任何数据操作，但清单 9-6 中的项目是典型的。LINQ to SQL 操作与第 7 章中涵盖的材料一致，因此无需在此重复相同的材料。仓库的目的是为控制器提供一个用于获取数据的对象，而无需用数据访问逻辑填充控制器方法。接下来，让我们看看控制器如何与这个仓库协同工作。

## 创建客户控制器

右键单击 Controllers 文件夹，选择 添加 | 控制器，或按 CTRL-M，按 CTRL-c，并将文件命名为 **客户控制器**。如图 9-4 所示，选中 "添加用于创建、更新和详细信息场景的操作方法" 复选框。

![](img/57f8685d8b653269d84a489497e4dd61_291_0.png)

图 9-4 创建新控制器

这将创建一个带有多个用于处理客户数据的方法的新控制器。清单 9-1 已经展示了控制器的外观，这与此无不同，只不过它包含更多操作方法。以下各节将解释如何对客户数据执行各种操作。

## 显示客户列表

处理客户的第一件事是显示一个列表，它将作为其他操作的起点。清单 9-7 显示了客户控制器的 Index 操作方法，以及它如何获取要显示的客户列表。代码使用了前一节中创建的 CustomerRepository。对于 C#，您需要在文件顶部为 MyShopCS.Models 命名空间添加 using 指令。

### 清单 9-7 用于显示列表的控制器

```
C#:
public ActionResult Index()
{
    var customers =
        new CustomerRepository()
        .GetCustomers();

    return View(customers);
}

VB:
Function Index() As ActionResult
    Dim custRep As New CustomerRepository
    Dim customers As List(Of Customer)

    customers = custRep.GetCustomers()
    Return View(customers)
End Function
```

清单 9-7 展示了 Index 方法如何使用 CustomerRepository 获取客户列表。您需要将该列表传递给 View 以进行显示。

要创建 View，请在 Index 方法中的任意位置右键单击并选择 添加 View，这将显示 添加 View 窗口，如图 9-5 所示。

View 的名称为 Index，对应于调用该 View 的操作方法的名称。将 View 命名为与操作方法相同的名称是默认行为，但您可以随意为 View 命名。如果需要显示的 View 与操作方法名称不同，可以使用以下 View 方法重载：

`View("SomeOtherViewName", customers);`

我们希望使用强类型 View，这意味着在使用 View 时，您将获得 IDE 支持来引用您自己的对象的属性。所选对象是 Customer，它已定义为 LINQ to SQL 实体，与 CustomerRepository 中 GetCustomers 方法调用返回的类型相同。

此 View 的目的是显示客户列表，因此我们将选择 List 作为 View 内容。这将使用显示客户的模板预填充 View。您可以随意修改屏幕。此外，如果您更喜欢编写自己的代码来填充屏幕，可以为 View 内容选择 Empty 选项，然后手动编码 View。选择 List 是快速入门的一种方式。

您在本章前面了解了 MasterPage，您可以选择自己喜欢的 MasterPage，并指定代码将在哪个 ContentPlaceHolder 中呈现。

单击 Add 生成清单 9-8 中所示的 View。

![](img/57f8685d8b653269d84a489497e4dd61_293_0.png)

图 9-5 添加 View 窗口

### 清单 9-8 客户列表 View

```
<%@ Page Title="" Language="C#"
    MasterPageFile="~/Views/Shared/Site.Master"
    Inherits="System.Web.Mvc.ViewPage<IEnumerable<MyShopCS.Models.Customer>>" %>
<asp:Content ID="Content1"
    ContentPlaceHolderID="TitleContent"
    runat="server">
Index
</asp:Content>
<asp:Content ID="Content2"
    ContentPlaceHolderID="MainContent"
    runat="server">
<h2>Index</h2>
<table>
<tr>
    <th></th>
    <th>
        CustomerID
    </th>
    <th>
        Name
    </th>
    <th>
        Age
    </th>
    <th>
        Birthday
    </th>
    <th>
        Income
    </th>
</tr>
<% foreach (var item in Model) { %>
<tr>
<td>
<%= Html.ActionLink("Edit", "Edit",
    new { id=item.CustomerID }) %>
<%= Html.ActionLink("Details", "Details",
    new { id=item.CustomerID }) %>
</td>
<td>
    <%= Html.Encode(item.CustomerID) %>
</td>
<td>
    <%= Html.Encode(item.Name) %>
</td>
<td>
    <%= Html.Encode(item.Age) %>
</td>
<td>
    <%= Html.Encode(String.Format("{0:g}", item.Birthday)) %>
</td>
<td>
    <%= Html.Encode(String.Format("{0:F}", item.Income)) %>
</td>
</tr>
<% } %>
</table>
<p>
    <%= Html.ActionLink("Create New", "Create") %>
</p>
</asp:Content>
```

清单 9-8 在表格中组织客户列表。tr 标记是行，th 是标题单元格，td 是内容单元格。指定标题行后，foreach 循环遍历 Model 以呈现每个内容行。如果您还记得清单 9-7，Index 操作方法使用 List<Customer>（VB 中为 List(Of Customer)）调用了 View。创建 View 时，我们将对象类型指定为 Customer，这意味着 foreach 语句中对 Model 的引用是指 List<Customer>，而 item 包含一个 Customer 对象。

对于正在呈现的每个单元格，item 是当前的 Customer，该单元格的属性由应显示的 Customer 属性引用。关于显示数据尤其重要的是，每个单元格使用 Html.Encode 辅助方法，而不是直接显示数据。这是出于安全考虑的最佳实践，以确保显示的任何数据都不会被视为 HTML 标记或意外运行您不打算运行的 JavaScript。请注意，恶意黑客可能在数据输入期间添加 JavaScript，当您显示该字段时，浏览器会尝试运行 JavaScript 代码，这将是不好的。使用 Html.Encode 可以防止这种情况发生。其他 Html 辅助方法（例如 ActionLink）已对输出进行编码，因此当未使用其他辅助方法时，应使用 Html.Encode。请注意，foreach 循环的代码用 <% 和 %> 符号括起来，以便将其视为代码而不是标记。

接下来，您希望能够从主菜单导航到客户列表页面，因此请打开 MasterPage Site.Master，并按如下方式添加 Customers ActionLink：

```
<ul id="menu">
    <li><%= Html.ActionLink("Customers", "Index", "Customer") %></li>
    <li><%= Html.ActionLink("Home", "Index", "Home") %></li>
    <li><%= Html.ActionLink("About", "About", "Home") %></li>
</ul>
```

新 ActionLink 的参数从左到右表示，锚文本将为 Customers，并且当用户单击链接时，ASP.NET 将调用客户控制器类上的 Index 操作方法。图 9-6 显示了程序运行时客户列表的外观。

![](img/57f8685d8b653269d84a489497e4dd61_296_0.png)

如图 9-6 所示，Customer 选项卡出现在列表的第一位，单击它将显示客户列表。除了列表中显示的内容外，还有 Edit 和 Create 等链接。下一节将介绍 Create 操作。

## 添加新客户

创建新客户涉及显示数据输入屏幕并在提交时保存新数据。创建新对象时，您的控制器需要两个方法：一个用于初始化空 Customer 的 get 方法，以及一个用于保存新客户数据的 post 方法。清单 9-9 显示了客户控制器类中的 get 和 post 方法。

### 清单 9-9 创建新客户对象

```
C#:

// GET: /Customer/Create

public ActionResult Create()
{
    Customer cust = new Customer
    {
        Birthday = new DateTime(1980, 1, 1)
    };
    return View(cust);
}

// POST: /Customer/Create

[AcceptVerbs(HttpVerbs.Post)]
public ActionResult Create(Customer cust)
{
    try
    {
        if (string.IsNullOrEmpty(cust.Name))
        {
            ModelState.AddModelError(
                "Name", "Name is required.");
            return View();
        }
    }
```





new CustomerRepository()
    .InsertCustomer(cust);

return RedirectToAction("Index");
}
catch
{
    return View();
}
}
```

VB:

```
' GET: /Customer/Create

Function Create() As ActionResult
    Dim cust As New Customer With
        .Birthday = New DateTime(1980, 1, 1)
    End With

    Return View(cust)
End Function
```

' POST: /Customer/Create

```
<HttpPost()> _
Function Create(ByVal cust As Customer) As ActionResult
    Try
        If String.IsNullOrEmpty(cust.Name) Then
            ModelState.AddModelError(
                "Name", "Name is required.")
        End If

        Dim custRep As New CustomerRepository
        custRep.InsertCustomer(cust)

        Return RedirectToAction("Index")
    Catch
        Return View()
    End Try
End Function
```

在 HTTP 协议中，针对正在进行的操作有不同类型的动词。清单 9-9 演示了其中两个动词，即 get 和 post。get 通常与读取数据相关联，而 post 通常与写入数据相关联。清单 9-9 在 Create 方法重载中同时展示了 get 和 post 方法。在 ASP.NET MVC 中，操作方法默认使用 get 请求，你必须使用 HttpVerbs 特性来指定 post。

Get Create 操作方法实例化一个新的 Customer 对象并将其传递给视图。当用户填写表单并提交时，post Create 操作方法将执行并将新记录插入数据库。

注意我如何将 Create 方法的参数从 FormsCollection 更改为 Customer。ASP.NET MVC 将自动读取表单值，并将这些值与传递给方法的对象中的匹配属性进行匹配。该方法还会检查是否填写了名称，并向模型状态添加错误。每当发生错误时，你需要返回到同一个视图，以确保用户看到错误并可以更正并重新提交。ASP.NET MVC 将使用此错误在视图中显示错误消息。要创建视图，请右键单击任一 Create 方法，选择 Add View，并按图 9-7 所示填写值。

![](img/57f8685d8b653269d84a489497e4dd61_299_0.png)

图 9-7 添加新客户

图 9-7 中的 Add View 屏幕在 Customer 类上指定了强类型，但这次它将 Create 选为视图内容。清单 9-10 显示了生成的视图。

### 清单 9-10 创建新客户的视图

```
<%@ Page Title="" Language="C#"
    MasterPageFile="~/Views/Shared/Site.Master"
    Inherits="System.Web.Mvc.ViewPage<MyShopCS.Customer>" %>

<asp:Content ID="Content1" ContentPlaceHolderID="TitleContent"
    runat="server">
    Create
</asp:Content>

<asp:Content ID="Content2" ContentPlaceHolderID="MainContent"
    runat="server">

<h2>Create</h2>

<% using (Html.BeginForm()) { %>

<fieldset>
<legend>Fields</legend>

<div class="editor-label">
    <%= Html.LabelFor(model => model.CustomerID) %>
</div>
<div class="editor-field">
    <%= Html.TextBoxFor(model => model.CustomerID) %>
    <%= Html.ValidationMessageFor(
        model => model.CustomerID) %>
</div>

<div class="editor-label">
    <%= Html.LabelFor(model => model.Name) %>
</div>
<div class="editor-field">
    <%= Html.TextBoxFor(model => model.Name) %>
    <%= Html.ValidationMessageFor(
        model => model.Name) %>
</div>

<div class="editor-label">
    <%= Html.LabelFor(model => model.Age) %>
</div>
<div class="editor-field">
    <%= Html.TextBoxFor(model => model.Age) %>
    <%= Html.ValidationMessageFor(
        model => model.Age) %>
</div>

<div class="editor-label">
    <%= Html.LabelFor(model => model.Birthday) %>
</div>
<div class="editor-field">
    <%= Html.TextBoxFor(model => model.Birthday) %>
    <%= Html.ValidationMessageFor(
        model => model.Birthday) %>
</div>

<div class="editor-label">
    <%= Html.LabelFor(model => model.Income) %>
</div>
<div class="editor-field">
    <%= Html.TextBoxFor(model => model.Income) %>
    <%= Html.ValidationMessageFor(
        model => model.Income) %>
</div>

<p>
    <input type="submit" value="Create" />
</p>
</fieldset>

<% } %>

<div>
    <%=Html.ActionLink("Back to List", "Index") %>
</div>

</asp:Content>
```

ValidationMessageFor Html 辅助程序显示此页面上发生的任何错误。每当控制器操作方法将错误添加到模型状态时，都会显示错误消息。当用户单击 Submit 按钮时，此页面将带有 post 的 AcceptVerbs 特性回发到 Create 方法。图 9-8 显示了运行时的 Create 屏幕。

除了创建新客户外，你还可以编辑现有客户，如下文所述。

![](img/57f8685d8b653269d84a489497e4dd61_302_0.png)

图 9-8 Create 屏幕

## 更新现有客户

与创建客户类似，编辑客户也需要两个方法。get 方法使用现有数据填充编辑表单，而 post 方法保存更改。清单 9-11 显示了这两个方法。

### 清单 9-11 编辑客户的方法

```
C#:

// GET: /Customer/Edit/5

public ActionResult Edit(int id)
{
    Customer cust =
        new CustomerRepository()
        .GetCustomer(id);

    return View(cust);
}

// POST: /Customer/Edit/5
[AcceptVerbs(HttpVerbs.Post)]
public ActionResult Edit(Customer cust)
{
    try
    {
        new CustomerRepository()
        .UpdateCustomer(cust);
        return RedirectToAction("Index");
    }
    catch
    {
        return View();
    }
}
```

VB:

```
' GET: /Customer/Edit/5
Function Edit(ByVal id As Integer) As ActionResult
    Dim custRep As New CustomerRepository
    Dim cust As Customer

    cust = custRep.GetCustomer(id)

    Return View(cust)
End Function

' POST: /Customer/Edit/5
<HttpPost()>
Function Edit(ByVal id As Integer, ByVal cust As Customer) As ActionResult
    Try
        Dim custRep As New CustomerRepository
        custRep.UpdateCustomer(cust)
        Return RedirectToAction("Index")
    Catch
        Return View()
    End Try
End Function
```

在 get Edit 操作方法中，你需要获取对当前记录的引用（由传入的 id 指示），并将该引用传递给视图以供显示。post Edit 操作方法接受修改后的客户，并将其传递给存储库以在数据库中进行更新。你还应该在任一 Edit 方法中右键单击并选择 Add View。使视图为强类型，将类设置为 Customer，并将内容类型设置为 Edit。

下文将讨论要完成的最后一个操作，即如何删除客户。

## 删除客户

创建列表的默认模板会在 Edit ActionLink 旁边添加一个指向 Details 的 ActionLink。如果需要，你可以创建一个只读的详细信息页面，或者只是确保列表采用你想要显示每个客户记录的格式，但就我们的目的而言，Details 选项并非必需。因此，此示例将 Details 链接替换为用于删除记录的链接。清单 9-12 显示了 Delete 控制器方法，它替换了 Detail 控制器方法。

### 清单 9-12 Delete 控制器方法

```
C#:
//
// GET: /Customer/Delete/5
public ActionResult Delete(int id)
{
    new CustomerRepository().
    DeleteCustomer(id);
    TempData["Result"] = "Customer Deleted.";
    return RedirectToAction("Index");
}
```

```
VB:
'
' GET: /Customer/Delete/5
Function Delete(ByVal id As Integer) As ActionResult
    Dim custRep As New CustomerRepository
    custRep.DeleteCustomer(id)
    TempData("Result") = "Customer Deleted."
    Return RedirectToAction("Index")
End Function
```

除了展示如何使用存储库执行删除操作外，清单 9-12 中还有几个你需要知道的新项目：TempData 和指定视图。TempData 是一个特殊对象，用于保存视图单次显示的数据。因此，当视图显示时，它可以读取 TempData 的当前值，但除非控制器显式再次加载，否则该值在下一个视图中不可用。

在所有其他对视图的调用中，都假设会返回一个与控制器方法同名的视图，因此无需指定视图的名称。但是，我们没有 delete 视图，因此我们显式指定 Index 作为视图。

为了适应删除操作，清单 9-13 显示了客户 Index.aspx 视图（位于 Views/Customer 下）的修改。

### 清单 9-13 删除客户

```
C#:
... content removed
<h2>Index</h2>
<%
    <% if (TempData["Result"] != null)
    { %>
        <label><%= Html.Encode(TempData["Result"].ToString() ) %></label>
    <% } %>
</table>
```





```
<% foreach (var item in Model) { %>
<tr>
<td>
<%= Html.ActionLink("Edit", "Edit",
new { id=item.CustomerID }) %> |
<%= Html.ActionLink("Delete", "Delete",
new { id=item.CustomerID })%>
</td>
... content removed
```

VB:

```
... content removed
<h2>Index</h2>
<p>
<% If Not TempData("Result") Is Nothing Then %>
<label>
<%= Html.Encode(TempData("Result").ToString())%>
</label>
<% End If%>
</p>
<p>
<%= Html.ActionLink("Create New", "Create")%>
</p>
</table>
... content removed
```

```
<% For Each item In Model%>
<tr>
<td>
<%=Html.ActionLink("Edit", "Edit",
New With { .id = item.CustomerID})%> |
<%=Html.ActionLink("Delete", "Delete",
New With {.id = item.CustomerID})%>
</td>
... content removed
```

清单 9-13 已删除内容，以避免重复你已见过的代码。在清单顶部附近，你可以看到一个 if 语句，它会检查 TempData["Result"]（VB 中为 TempData("Result")）是否有值，如果存在，则会在标签中显示该值。在 Edit ActionLink 旁边，Details ActionLink 已更改为 Delete ActionLink，将当前客户端的 id 传回 Controller 以进行删除。

## 摘要

你现在了解 MVC 的基本组成部分：模型、视图和控制器。你学习了如何实现仓储模式来管理数据访问层并简化代码。本章展示了如何创建控制器和视图。你还了解了路由及其如何帮助将 URL 与控制器、操作和参数匹配。最后，有一节演示了如何使用 ASP.NET MVC 执行 CRUD 操作。另一种流行的 Web 技术是 Silverlight，它使你能够创建丰富的用户体验。下一章将帮助你开始 Silverlight 开发。

## 第 10 章 设计 Silverlight 应用程序

## 关键技能与概念

- 创建新的 Silverlight 项目
- 使用 Silverlight 设计器
- 向应用程序添加控件
- 播放 Silverlight 视频
- 部署 Silverlight 应用程序

Silverlight 是一种 Web 技术，可让你向 Web 应用程序添加丰富的用户体验。它使用 XAML，就像 WPF 应用程序一样，但在受 ASP.NET 支持的 Web 页面中运行。

本书的其他部分将为你使用 Silverlight 做好准备。由于 Silverlight 使用 XAML，你可以复习附录 A 和 B 以快速掌握 XAML 基础知识。Silverlight 还与 WPF 具有许多共同功能。因此，在阅读本章之前复习第 8 章会很有用。本章你将学习如何使用 VS 创建 Silverlight 项目、如何向 Silverlight 设计器添加控件，以及如何部署 Silverlight 应用程序。

## 创建 Silverlight 项目

与启动其他项目一样，你可以选择“文件 | 新建 | 项目”或按 CTRL+SHIFT+N；然后在“新建项目”窗口中选择 Silverlight 应用程序。在为项目设置名称和文件夹后，VS 将显示另一个用于配置 Silverlight 应用程序的窗口，如图 10-1 所示。

Silverlight 让你在创建 Silverlight 应用程序的同时创建 Web 站点。你可以选择不创建 Web 站点，但最终，你需要在 Web 页面上托管 Silverlight 应用程序。有一种基于 ASP.NET Web 窗体的替代 Web 技术，但本书专注于第 9 章中讨论的 ASP.NET MVC Web 开发模型，这就是为什么你看到新 Web 项目类型设置为 ASP.NET MVC Web 项目。单击“确定”以创建 Silverlight 应用程序，如图 10-2 所示。你还会看到一个询问是否要创建单元测试项目的屏幕，这是第 9 章中讨论的同一窗口。单击“确定”继续。

![](img/57f8685d8b653269d84a489497e4dd61_310_0.png)

图 10-1 创建新的 Silverlight 应用程序

![](img/57f8685d8b653269d84a489497e4dd61_310_1.png)

图 10-2 新的 Silverlight 项目

与 WPF 应用程序类似，Silverlight 应用程序以 MainPage.xaml 文件和 App.xaml 文件开始，其中 App.xaml 运行以初始化应用程序，MainPage.xaml 包含显示页面。该 Web 站点是典型的 ASP.NET MVC 应用程序，只是它有一个用于托管 Silverlight 应用程序的测试页，即 SilverlightDemoCSTestPage.aspx（VB 版为 SilverlightDemoVBTestPage.aspx）。还有一个 SilverlightDemoCSTestPage.html（VB 版为 SilverlightDemoVBTestPage.html），它与 SilverlightDemoCSTestPage.aspx（VB 版为 SilverlightDemoVBTestPage.aspx）执行相同的托管 Silverlight 功能，只是 *.html 版本使用 JavaScript 和 HTML object 标记来托管 Silverlight。清单 10-1 显示了测试页的内容及其如何托管 Silverlight 应用程序。清单 10-1 没有 C# 或 VB 版本，因为代码是 XAML，与任一语言的工作方式完全相同。

### 清单 10-1 在 Web 页面上托管 Silverlight 应用程序

```
<%@ Page Language="C#" AutoEventWireup="true" %>
<!DOCTYPE html PUBLIC
"-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" >
<head runat="server">
<title>SilverlightDemoCS</title>
<style type="text/css">
// css styles omitted
</style>
<script type="text/javascript" src="Silverlight.js"></script>
<script type="text/javascript">
function onSilverlightError(sender, args) {
// error handling code omitted
}
</script>
</head>
<body>
<form id="form1" runat="server" style="height:100%">
<div id="silverlightControlHost">
<object data="data:application/x-silverlight-2,"
type="application/x-silverlight-2"
width="100%" height="100%">
<param name="source"
value="ClientBin/SilverlightDemoCS.xap"/>
<param name="onError" value="onSilverlightError"/>
<param name="background" value="white" />
```

```
<param name="minRuntimeVersion" value="3.0.40818.0" />
<param name="autoUpgrade" value="true" />
<a
href="http://go.microsoft.com/fwlink/?LinkId=149156&v=3.0.40818.0"
style="text-decoration:none;">
<img src="http://go.microsoft.com/fwlink/?LinkId=161376"
alt="Get Microsoft Silverlight"
style="border-style:none"/>
</a>
</object>
<iframe id="_sl_historyFrame"
style="visibility:hidden;height:0px;width:0px;border:0px">
</iframe>
</div>
</form>
</body>
</html>
```

清单 10-1 包含一个用于托管 Silverlight 应用程序的 object 标记。该 object 标记具有多个参数，如表 10-1 所述。你可以运行应用程序并查看 Web 页面，但目前没什么可看的。下一节将通过回顾设计器，引导你朝着使用 Silverlight 实现有用功能的方向发展。

| 参数 | 描述 |
| :--- | :--- |
| source | 在图 10-2 中，你可以看到 ASP.NET MVC Web 应用程序项目中有一个 ClientBin 文件夹。当 Silverlight 项目生成时，VS 会获取该项目的输出并将其放入 ClientBin 文件夹。编译的 Silverlight 项目的输出是一个 *.xap 文件，它与压缩的 *.zip 文件相同，只是名称不同。Silverlight 在运行时将 *.xap 文件加载到浏览器中并运行应用程序。 |
| onError | 清单 10-1 省略了 onSilverlightError JavaScript 函数的内容，该函数在 Silverlight 中发生错误时被调用。 |
| background | 设置控件背景。 |
| minRuntimeVersion | 说明用户必须安装 v3.0.40818.0 或更高版本的 Silverlight 插件才能运行此应用程序。如果用户没有最低版本，将收到错误消息。 |
| autoUpgrade | 如果用户没有 minRuntimeVersion 指定的最低版本，则将此项设置为 true 将提示用户开始升级过程。 |

### 表 10-1 Silverlight 的 Object 标记参数

### 浏览 Silverlight 设计器

显示 UI 的基础技术是可扩展应用程序标记语言（XAML），发音为“Zamel”。附录 A 包含 XML 简介，附录 B 包含 XAML 简介，如果你需要获得对这两种技术的基本了解。复习第 8 章对你将非常有帮助，因为你会发现 Silverlight 和 WPF 中有许多相同的布局和显示控件。

Silverlight 设计器在使用控件方面与 WPF 设计器非常相似。从工具箱拖放、配置网格、与 XAML 交互以及设置属性的方式与 WPF 完全相同。由于有太多相似之处，我不会重复第 8 章中涵盖的内容，而是将在此基础上进行扩展，向你展示 Silverlight 的特别之处。

### 使用 Silverlight 控件

Silverlight 通过流式音频和视频提供强大的多媒体支持。事实上，工具箱中有控件可让你轻松托管自己的视频并控制视频播放的用户体验。以下步骤展示了如何设计一个显示视频的屏幕，如图 10-3 所示。

- 1. 你的项目最初有一个名为 MainPage.xaml 的页面，你应该将其打开以便显示设计器。如果显示的是 XAML 编辑器，请单击设计器窗口底部的“设计”选项卡。

- 2. 你将有一个默认网格，其操作方式与第 8 章中讨论的 WPF 设计器完全相同。你需要确保网格有两行，顶行足够大以容纳 MediaElement，底行足够大以容纳一个按钮。将鼠标悬停在窗口左边距，直到窗口中出现一条网格线。垂直移动网格线，直到创建两行，其中底行足够大以容纳一个按钮，如图 10-3 所示。当网格线定位到你想要的位置时，单击窗口边距。

- 3. 在工具箱中找到 MediaElement，并将其拖到设计器中窗口的顶行。如果你发现顶行不够大，请抓住左边距中的网格线箭头并向下拖动更多。

- 4. 将 MediaElement 控件的 Name 属性设置为 VideoPlayer。





- 5. MediaElement 控件具有一个 Source 属性，你可以使用电影的 URL 来设置它。将 MediaElement 控件的 Source 属性设置为 http://mschnlnine.vo.llnwd.com/d1/ch9/8/3/7/10/7/4/OfficeVS10SC1_2MB_ch9.wmv，这是一个介绍 VS 2010 的视频。

- 6. 在设计器中，从工具箱拖动一个 Button 到 Window 的底部行。

- 7. 将 Button 的 Name 属性设置为 StartStopButton，并将 Button 的 Content 属性设置为 Start。

在图 10-3 中，你可以看到一个包含两行的 Grid。顶行包含一个 MediaElement 控件，底行包含一个按钮。Video 控件的名称为 VideoPlayer，按钮的名称为 StartStopButton。

![](img/57f8685d8b653269d84a489497e4dd61_314_0.png)

图 10-3 播放 Silverlight 视频

双击 StartStopButton 控件将在 MainPage.xaml.cs 的代码隐藏文件中生成此 Click 事件处理程序，如清单 10-2 所示。

### 清单 10-2 播放和停止视频

```
C#:
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Animation;
using System.Windows.Media.Shapes;

namespace SilverlightDemoCS
{
    public partial class MainPage : UserControl
    {
        public MainPage()
        {
            InitializeComponent();
            VideoPlayer.AutoPlay = false;
        }

        private bool m_isPlaying = false;

        private void StartStopButton_Click(
            object sender, RoutedEventArgs e)
        {
            if (m_isPlaying)
            {
                VideoPlayer.Stop();
                StartStopButton.Content = "Start";
                m_isPlaying = false;
            }
            else
            {
                VideoPlayer.Play();
                StartStopButton.Content = "Stop";
                m_isPlaying = true;
            }
        }
    }
}
```

```
VB:
Partial Public Class MainPage
Inherits UserControl

Public Sub New()
    InitializeComponent()
    VideoPlayer.AutoPlay = False
End Sub

Dim m_isPlaying As Boolean = False

Private Sub StartStopButton_Click(
    ByVal sender As System.Object,
    ByVal e As System.Windows.RoutedEventArgs)
    If (m_isPlaying) Then
        VideoPlayer.Stop()
        StartStopButton.Content = "Start"
        m_isPlaying = False
    Else
        VideoPlayer.Play()
        StartStopButton.Content = "Stop"
        m_isPlaying = True
    End If
End Sub
End Class
```

默认情况下，MediaElement 在应用程序加载后立即开始播放 Source 视频，因此我在代码隐藏构造函数中将 AutoPlay 设置为 false。m_isPlaying 字段用于跟踪 MediaElement 是否正在播放。Click 事件处理程序使用 m_isPlaying 在播放和停止之间切换。

这是一个快速演示，展示如何使用 MediaElement 控件，但你还可以做更多事情，例如暂停、跟踪缓冲、检查视频位置等。

你只需捕获 MediaElement 控件的事件，或使用按钮和滑块等控件与 MediaElement 进行交互，如清单 10-2 中的示例所示。将所学知识应用到 MediaElement 控件并添加更多功能，对你来说将是很好的练习。

## 在浏览器外运行 Silverlight (OOB)

Silverlight 3 的一项新功能是在浏览器外运行，这意味着用户可以将你的应用程序加载到桌面上，而无需访问托管站点。要实现 OOB，请在解决方案资源管理器中双击 Properties 文件夹以打开 Silverlight 应用程序属性。你将看到类似于图 10-4 的窗口。

图 10-4 中的大多数属性在前面的章节中已介绍过。不同之处在于 Silverlight 生成选项部分，它允许你设置版本并勾选复选框以通过缓存减小 *.xap 文件的大小。但是，如果在 OOB 下运行，请保持“减小 *.xap 文件大小”选项未勾选，因为它与

![](img/57f8685d8b653269d84a489497e4dd61_317_0.png)

图 10-4 Silverlight 属性

![](img/57f8685d8b653269d84a489497e4dd61_318_0.png)

图 10-5 浏览器外设置

OOB 不兼容。清单文件描述了 *.xap 文件的内容。要启用 OOB，请勾选复选框“在浏览器外运行应用程序”。然后单击“浏览器外设置”按钮以显示图 10-5 所示的窗口。

图 10-5 中的 OOB 设置允许你设置应用程序的信息、运行时占用的大小以及 Windows 将显示的各种大小的图标。设置 GPU 加速允许应用程序利用本地硬件来优化图形。

保存 OOB 设置并运行应用程序后，用户可以右键单击在浏览器中运行的应用程序，并选择“将 SilverlightDemoCSApplication 安装到此计算机”，如图 10-6 所示。

![](img/57f8685d8b653269d84a489497e4dd61_319_0.png)

图 10-6 选择 OOB

接下来出现的窗口提供将应用程序添加到“开始”菜单和桌面图标的选项。图 10-7 显示这两个选项均已勾选。

单击“确定”后，Silverlight 将创建“开始”菜单项并将应用程序添加到桌面，如图 10-8 所示。启动应用程序时，它将在窗口中运行，而不是在浏览器中运行。

![](img/57f8685d8b653269d84a489497e4dd61_319_1.png)

图 10-7 选择 OOB 部署选项

![](img/57f8685d8b653269d84a489497e4dd61_320_0.png)

图 10-8 执行 OOB 应用程序

## 部署 Silverlight 应用程序

你可以将 Silverlight 应用程序部署到 Web 站点，就像部署 ASP.NET MVC 应用程序一样。但是，你需要确保已配置 MIME 类型和策略，以确保应用程序可以在开发环境之外运行。

如果你运行的是 IIS 7，Silverlight 已经设置好了。但是，如果你要部署到 IIS 6 服务器，则必须按照以下步骤将 *.xap 文件的 MIME 类型设置为 application/x-silverlight-app：

- 1. 打开“管理工具”|“Internet Information Services (IIS) 管理器”。
- 2. 在 IIS 的“Web 站点”下，右键单击 Silverlight 应用程序的 Web 站点，然后选择“属性”。
- 3. 单击“HTTP 标头”选项卡，单击“MIME 类型”，然后单击“新建”。
- 4. 将扩展名键入为 .xap，将 MIME 类型键入为 application/x-silverlight-app。

单击三次“确定”以关闭所有窗口并关闭 IIS。
此外，你的 Web 站点根文件夹中必须有一个策略文件。可使用的策略文件有两种类型：crossdomain.xml 或 clientaccesspolicy.xml。

crossdomain.xml 策略最初是为 Adobe Flash 应用程序创建的，也可以与 Silverlight 应用程序一起使用。示例如下：

```
<!DOCTYPE cross-domain-policy
SYSTEM "http://www.macromedia.com/xml/dtds/cross-domain-policy.dtd">
<cross-domain-policy>
<allow-access-from domain="*" />
<allow-http-request-headers-from domain="*" headers="*" />
</cross-domain-policy>
```

在设计 Silverlight 时，Microsoft 认识到 crossdomain.xml 文件不够灵活，因此添加了对另一种名为 clientaccesspolicy.xml 的策略的支持。示例如下：

```
<?xml version="1.0" encoding="utf-8"?>
<access-policy>
<cross-domain-access>
<policy>
<allow-from http-methods="*">
<domain uri="*"/>
</allow-from>
<grant-to>
<resource path="/" include-subpaths="true"/>
</grant-to>
</policy>
</cross-domain-access>
</access-policy>
```

此 clientaccesspolicy.xml 清单允许所有域访问站点上未通过其他方式保护的所有内容。你可以通过将域 uri 中的 * 替换为允许的域来限制访问。此外，你可以将资源路径替换为站点上的路径，以限制对特定文件夹的访问。向此文件添加更多策略元素，以添加更多域和路径。

## 摘要

本章介绍了如何运行 Silverlight 应用程序。你学习了如何使用 MediaElement 控件以及如何使用与 WPF 相同的技术构建 UI。OOB 功能允许你从桌面运行 Silverlight。一个部分描述了将 Silverlight 应用程序部署到 Web 服务器。

我们已经讨论了几种 Web 技术：第 9 章中的 ASP.NET MVC 和本章中的 Silverlight。下一章将向你展示另一种 Web 技术：WCF Web 服务。





## 第 11 章
使用 WCF 部署 Web 服务

## 关键技能与概念

- 创建 Web 服务
- 部署 Web 服务
- 编写使用 Web 服务的客户端

Windows Communication Foundation (WCF) 是一种 .NET 技术，用于创建 Web 服务。Web 服务是一种软件，可供任何其他软件应用程序使用，无论使用何种编程语言，运行在任何能够通过网络通信的硬件和操作系统上。

Web 服务的功能可以是公共的，也可以是私有的。公共 Web 服务的示例可能是天气服务，你提供位置，然后获取可在屏幕上显示的预报数据；或者是地址验证应用程序，用于验证邮寄地址是否存在或推荐备选地址。私有 Web 服务的示例可能是大型公司中多个应用程序使用客户 ID 调用客户 Web 服务并接收该客户记录的功能，或者是订购系统，你可以提交新客户订单，Web 服务会在后台为你处理提交。

前一段中所有示例的共同点是，无论是公共还是私有，Web 服务都对不止一个应用程序或系统有用。每个人都需要 Web 服务提供的相同服务，那么为什么每个应用程序都要每次都重新发明轮子呢！只需设置一个服务，每个人都可以使用该服务。

你一定在想，如何能如此大胆地声称一种技术可以被任何系统访问，无论平台、语言或软件如何。Web 服务通过开放标准和定义明确的接口与调用系统分离。存在无处不在的通信协议，例如 HTTP，以及数据格式标准，例如 XML，Web 服务可以使用这些标准。因此，如果通信的两个系统以相同的方式使用超文本传输协议 (HTTP) 和 XML，那么 Web 服务就可以发挥作用。例如，如果一个应用程序是在运行 Solaris 的 Sun 工作站上构建的，将数据保存在 Oracle 数据库中，并使用 Java 编写，它仍然可以与你的 WCF 服务通信，该服务位于运行 Windows 2008 的基于 Intel 的服务器上，将数据保存在 SQL Server 中，并使用 VB 编写。这无关紧要，因为 Java 系统会将其调用转换为 XML，并通过 HTTP 将 XML 数据发送到 WCF 服务。WCF 服务理解 XML，因为正是 WCF 服务告诉 Java 应用程序将 XML 放入什么格式。如果你对格式感到好奇，它被称为 Web 服务描述语言 (WSDL)，这是一个合同（或接口），告诉调用者如何打包 XML 以及可以在 Web 服务上调用哪些操作（例如 GetWeather）。WSDL 在幕后还有更多功能，但主要观点是，客户端（例如 Java 应用）使用 WSDL 来打包其 XML 并将其发送到 WCF 服务。服务将 XML 转换为对方法的调用，运行该方法，将结果重新打包为 XML（由 WSDL 定义），并将结果发送回 Java 应用程序。本质上，WCF 服务使用开放标准，以便任何其他系统都可以使用相同的开放标准进行通信。

本章将向你展示 VS 如何帮助你创建 WCF 服务，如何创建与 WCF 服务通信的客户端，以及如何部署 WCF 服务。本章中的部署信息对于了解其他类型的 Web 应用程序（例如 ASP.NET MVC 和 Silverlight）也很有用。让我们从创建 WCF 项目开始。

## 启动 WCF 项目

要创建新的 WCF 项目，请按 CTRL+SHIFT+N 启动新项目，然后选择 WCF 服务库，将项目命名为 WcfDemo，并将位置设置为文件系统中你希望项目所在的任何位置。这将生成类似于图 11-1 的项目。

![](img/57f8685d8b653269d84a489497e4dd61_324_0.png)

图 11-1 WCF 服务库项目

WCF 服务库以两个默认名为 IService1.cs（VB 为 IService1.vb）和 Service1.cs（VB 为 Service1.vb）的文件开始，这些文件包含一个接口和一个实现该接口的类。如果你需要复习接口，请回顾第 4 章，因为接口是 WCF 开发不可或缺的一部分。

## 使用 WCF 接口指定合同

图 11-1 中的 IService1.cs（VB 中为 IService1.vb）类包含一个接口。如你在第 4 章中所学，接口定义一组没有实现的成员。实际实现将由实现该接口的类提供。你可以将接口视为一个合同，它保证为服务提供一组操作。除了接口之外，与服务关联的类型也是服务合同的一部分。合同很重要，因为当你编写使用 Web 服务的代码时，你的代码将看到的是合同，而合同中不包含的内容将不可见。任何希望使用 Web 服务的应用程序都将根据合同中指定的内容调用 Web 服务。在本节中，你将看到如何使用接口、内置类型和自定义类型定义 WCF 合同。后续章节将展示如何实现和使用合同，使合同的重要性形成闭环，让你看到合同是如何定义、实现和使用的。

## 检查 VS 生成的合同

你真的不想使用名为 IService1 的接口；它没有任何含义。因此，将 IService1.cs 重命名为 ICustomerService.cs（VB 中将 IService1.vb 重命名为 ICustomerService.vb），因为它将配置为管理客户记录。你会收到一个关于重命名代码的消息框，你应该肯定响应。当你打开 ICustomerService.cs 文件时，你将看到与清单 11-1 相同的代码，其中包含用于定义 ICustomerService 合同的接口和特性。

## 清单 11-1 WCF 服务接口

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.Serialization;
using System.ServiceModel;
using System.Text;

namespace WcfDemoCS
{
// NOTE: You can use the "Rename" command on the
// "Refactor" menu to change the interface name
// "IService1" in both code and config file together.
[ServiceContract]
public interface ICustomerService
{
    [OperationContract]
    string GetData(int value);

    [OperationContract]
    CompositeType GetDataUsingDataContract
    (CompositeType composite);

    // TODO: Add your service operations here
}

// Use a data contract as illustrated in the sample
// below to add composite types to service operations
[DataContract]
public class CompositeType
{
    bool boolValue = true;
    string stringValue = "Hello ";

    [DataMember]
    public bool BoolValue
    {
        get { return boolValue; }
        set { boolValue = value; }
    }

    [DataMember]
    public string StringValue
    {
        get { return stringValue; }
        set { stringValue = value; }
    }
}
}
```

```vb
' NOTE: You can use the "Rename" command on the
' context menu to change the interface name "IService1"
' in both code and config file together.
<ServiceContract()>
Public Interface ICustomerService

<OperationContract()>
Function GetData(ByVal value As Integer) As String

<OperationContract()>
Function GetDataUsingDataContract(
    ByVal composite As CompositeType) As CompositeType

    ' TODO: Add your service operations here

End Interface

    ' Use a data contract as illustrated in the sample below
    ' to add composite types to service operations

<DataContract()>
Public Class CompositeType

<DataMember()>
Public Property BoolValue() As Boolean

<DataMember()>
Public Property StringValue() As String

End Class
```

清单 11-1 中有两种类型：ICustomerService 和 CompositeType。这两种类型均由 VS 生成，以提供如何定义服务合同的示例。在解释默认代码后，我们将修改代码，使其可用于处理 Customer 对象。

从 ICustomerService 接口开始，代码中最重要的两个部分是 ServiceContract 和 OperationContract 特性。ServiceContract 特性声明此接口定义 WCF Web 服务的合同。如果没有 ServiceContract 特性，WCF 将不会识别此接口。OperationContract 特性指定由 WCF 服务公开的方法。如果没有 OperationContract 特性，方法将不会作为 WCF 服务的一部分可见。

WCF 服务方法可以使用任何内置类型作为参数或返回类型，GetData 方法演示了这一点，它接受 int 参数并返回 string。使用自定义类型时，需要额外的语法来指定类型的哪些部分属于合同。这些类型是服务方法的参数和返回类型，除了接口之外，它们也是合同的一部分。





GetDataUsingDataContract 方法演示了一个使用自定义类型 CompositeType 作为参数和返回类型的方法。作为自定义类型，CompositeType 具有帮助定义其契约的属性：DataContract 和 DataMember。DataContract 属性将 CompositeType 标识为可以包含在 WCF 服务契约中的类型。如果没有 DataContract 属性，则无法将类型作为服务契约的一部分包含在内。DataMember 属性装饰属于此服务契约的类型成员。如果没有 DataMember 属性，则类型成员将不会作为契约的一部分可见。

## 创建您自己的契约

我们不会像清单 11-1 中的 CompositeType 那样显式构建用于 DataContract 的数据类型。相反，我们将使用 LINQ to SQL 的内置功能，该功能可为 LINQ to SQL 实体提供 DataContract。要使用 LINQ to SQL 实体，请在 WCF 服务所在的同一项目中创建一个新的 LINQ to SQL 项目项，并将 Customer 表添加到设计器中。然后单击设计曲面（而非 Customer 实体）并查看属性。将序列化模式设置为单向，如图 11-2 所示。

![](img/57f8685d8b653269d84a489497e4dd61_328_0.png)

我们在将 IService1 重命名为 ICustomerService 时开始自定义契约，但我们需要继续定义将成为 CustomerService 契约一部分的方法：GetCustomers、GetCustomer、InsertCustomer、UpdateCustomer 和 DeleteCustomer。在实际操作中，您可能需要更多方法，仅为了根据应用程序的特殊需求自定义契约，但这些方法描述了您将频繁遇到的典型场景，并代表了您将执行的任何工作。清单 11-2 显示了对 ICustomerService 的修改，以支持客户操作。在进行清单 11-2 中的更改后，您的应用程序将无法编译，直到您在下一节中实现 ICustomerService 接口。如果您正在跟随操作，请进行更改，并继续阅读直到下一节。

## 清单 11-2 WCF 服务契约实现

```csharp
[ServiceContract]
public interface ICustomerService
{
    [OperationContract]
    Customer GetCustomer(int custID);

    [OperationContract]
    List<Customer> GetCustomers();

    [OperationContract]
    int InsertCustomer(Customer cust);

    [OperationContract]
    void UpdateCustomer(Customer cust);

    [OperationContract]
    void DeleteCustomer(int custID);
}
```

```vb
<ServiceContract()>
Public Interface ICustomerService
    <OperationContract()>
    Function GetCustomer(ByVal custID As Integer) As Customer

    <OperationContract()>
    Function GetCustomers() As List(Of Customer)

    <OperationContract()>
    Function InsertCustomer(ByVal cust As Customer) As Integer
    <OperationContract()>
    Sub UpdateCustomer(ByVal cust As Customer)
End Interface
```

您已经知道如何指定接口，前一节解释了 ServiceContract 和 OperationContract 属性的用途。清单 11-2 表明，您只需指定希望作为契约一部分包含的方法即可。

有时，您需要从 WCF 服务返回自定义类型。例如，如果您需要填充下拉列表，只需为值提供一个键，为文本提供一个名称即可。因此，您可以创建一个自定义 CustomerLookup 类，如清单 11-3 所示，该类指定 DataContract 和 DataMember 属性。清单 11-3 演示了如果您需要这样做，自定义类型可以如何编码。

## 清单 11-3 WCF 服务契约的自定义类型

```csharp
[DataContract]
public class CustomerLookup
{
    [DataMember]
    public int CustomerID { get; set; }
    [DataMember]
    public string CustomerName { get; set; }
}
```

```vb
<DataContract()>
Public Class CustomerLookup
    <DataMember()>
    Public Property CustomerID() As Integer
    <DataMember()>
    Public Property CustomerName() As String
End Class
```

在 UI 级别使用自定义类型用于查找控件（例如清单 11-3 中的 CustomerLookup 类），可以只传输必要的信息，而不是传输所有数据都未被使用的整个对象。考虑到网络通信可能存在的延迟，限制 Web 服务与您的应用程序之间传输的信息量可以提高应用程序的性能。

现在您已建立契约，下一步是编写实现该契约的类。

## 使用 WCF 类实现逻辑

前一节中创建的契约很重要，因为它指定了必须实现的内容。如您所知，接口仅指定成员（即契约），但您必须编写包含实现接口代码的类。本节将使用名为 CustomerService 的类实现 ICustomerService 接口。

您应该做的第一件事是将 Service1.cs（VB 中为 Service1.vb）文件重命名为 CustomerService.cs（VB 中为 CustomerService.vb），并在 VS 询问是否要更改代码时单击“是”。清单 11-4 显示了 VS 生成的 WCF 服务类，并已对类应用重命名。

## 清单 11-4 默认 WCF 服务实现类

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.Serialization;
using System.ServiceModel;
using System.Text;

namespace WcfDemoCS
{
    // NOTE: You can use the "Rename" command on the
    // "Refactor" menu to change the class name "Service1"
    // in both code and config file together.
    public class CustomerService : ICustomerService
    {
        public string GetData(int value)
        {
            return string.Format("You entered: {0}", value);
        }

        public CompositeType GetDataUsingDataContract(
            CompositeType composite)
        {
            if (composite == null)
            {
                throw new ArgumentNullException("composite");
            }
            if (composite.BoolValue)
            {
                composite.StringValue += "Suffix";
            }
            return composite;
        }
    }
}
```

```vb
' NOTE: You can use the "Rename" command on the
' context menu to change the class name "Service1"
' in both code and config file together.
Public Class Service1
    Implements ICustomerService

    Public Function GetData(
        ByVal value As Integer) As String
        Implements ICustomerService.GetData
        Return String.Format("You entered: {0}", value)
    End Function

    Public Function GetDataUsingDataContract(
        ByVal composite As CompositeType) As CompositeType
        Implements ICustomerService.GetDataUsingDataContract
        If composite Is Nothing Then
            Throw New ArgumentNullException("composite")
        End If
        If composite.BoolValue Then
            composite.StringValue &= "Suffix"
        End If
        Return composite
    End Function
End Class
```

清单 11-4 中 CustomerService 类的方法显示了 ICustomerService 接口的骨架实现。如您所知，清单 11-2 为 ICustomerService 接口提供了新方法，因此清单 11-4 中的代码无法编译，因为它未实现 ICustomerService 方法。要解决此问题，请从 CustomerService 类中删除 GetData 和 GetDataUsingDataContract 方法。然后在 CustomerService.cs 文件中选择 ICustomerService 标识符，这将在 ICustomerService 标识符左侧显示下划线。将鼠标悬停在该下划线上以打开菜单，其中包含实现 ICustomerService 接口的选项，这将在 CustomerService 类内部为 ICustomerService 接口的每个成员生成骨架代码。默认方法实现会引发 NotImplementedException 异常，这意味着您需要根据 ICustomerService 接口编写代码来实现这些方法。清单 11-5 显示了 CustomerService 类中 ICustomerService 接口的实现。如果使用 C#，请将代码添加到每个方法中。如果使用 VB（它不像 C# 那样具有相同的接口重构支持），请按清单 11-5 中指定的内容将所有方法和代码添加到 CustomerService 类中。

## 清单 11-5 WCF 服务实现

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.Serialization;
using System.ServiceModel;
using System.Text;

namespace WcfDemoCS
{
    public class CustomerService : ICustomerService
    {
        public Customer GetCustomer(int custID)
        {
            var ctx = new MyShopDataContext();

            var customer =
            (from cust in ctx.Customers
            where cust.CustomerID == custID
            select cust)
            .SingleOrDefault();
        }
    }
}
```





```
return customer;

}
```

```
public List<Customer> GetCustomers()
{
    var ctx = new MyShopDataContext();

    return
        (from cust in ctx.Customers
         select cust)
        .ToList();
}
```

```
public int InsertCustomer(Customer cust)
{
    var ctx = new MyShopDataContext();

    ctx.Customers.InsertOnSubmit(cust);

    ctx.SubmitChanges();

    return cust.CustomerID;
}
```

```
public void UpdateCustomer(Customer cust)
{
    var ctx = new MyShopDataContext();

    var customer =
        (from cst in ctx.Customers
         where cst.CustomerID == cust.CustomerID
         select cst)
        .SingleOrDefault();

    if (customer != null)
    {
        customer.Age = cust.Age;
        customer.Birthday = cust.Birthday;
        customer.Income = cust.Income;
        customer.Name = cust.Name;

        ctx.SubmitChanges();
    }
}
```

```
public void DeleteCustomer(int custID)
{
    var ctx = new MyShopDataContext();
    var customer =
    (from cust in ctx.Customers
    where cust.CustomerID == custID
    select cust)
    .SingleOrDefault();
    if (customer != null)
    {
    ctx.Customers.DeleteOnSubmit(customer);
    ctx.SubmitChanges();
    }
}
}
```

```
VB:
' NOTE: You can use the "Rename" command on the context
' menu to change the class name "Service1" in both code
' and config file together.
Public Class CustomerService
    Implements ICustomerService
```

```
Public Function GetCustomer(ByVal custID As Integer) As Customer
    Implements ICustomerService.GetCustomer
    Dim ctx As New MyShopDataContext
    Dim customer =
    (From cust In ctx.Customers
    Where cust.CustomerID = custID
    Select cust).SingleOrDefault()
    Return customer
End Function
```

```
Public Function GetCustomers() As List(Of Customer) Implements ICustomerService.GetCustomers
    Dim ctx As New MyShopDataContext
    Return (From cust In ctx.Customers
            Select cust).ToList()
End Function
```

```
Public Function InsertCustomer(ByVal cust As Customer) As Integer
    Implements ICustomerService.InsertCustomer
    Dim ctx = New MyShopDataContext
    ctx.Customers.InsertOnSubmit(cust)
    ctx.SubmitChanges()
    Return cust.CustomerID
End Function
```

```
Public Sub UpdateCustomer(ByVal cust As Customer)
    Implements ICustomerService.UpdateCustomer
    Dim ctx As New MyShopDataContext
    Dim customer = (From cust In ctx.Customers
                    Where cust.CustomerID = cust.CustomerID
                    Select cust).SingleOrDefault()
    If Not (customer Is Nothing) Then
        With customer
            .Age = cust.Age
            .Birthday = cust.Birthday
            .Income = cust.Income
            .Name = cust.Name
        End With
        ctx.SubmitChanges()
    End If
End Sub
```

```
Public Sub DeleteCustomer(ByVal custID As Integer)
    Dim ctx As New MyShopDataContext
    Dim customer = (From cust In ctx.Customers
                    Where cust.CustomerID = custID
                    Select cust).SingleOrDefault()
    If Not (customer Is Nothing) Then
        ctx.Customers.DeleteOnSubmit(customer)
        ctx.SubmitChanges()
    End If
End Sub

End Class
```

## 托管 WCF 服务

CustomerService 的实现与您在前面章节中看到的类似。不同之处在于，该实现位于 Web 服务中，其使用方式也不同。我们很快就会讲到本章中展示如何使用 Web 服务的部分，但您必须理解，Web 服务是一个通过网络进行通信的组件。在前面章节中，您已看到与应用程序代码集成的数据操作代码。但是，Web 服务必须由服务器（例如 Internet Information Services (IIS)）托管，而使用代码必须通过对 IIS 的调用来连接和通信。下一部分将指导您如何在 IIS 中托管 Web 服务。

### 遵循常规托管过程

出于安全考虑，IIS 不会随 Windows 操作系统（OS）的默认安装而安装。桌面版和服务器版有不同的 Windows 版本，因此我将提供安装 IIS 所需步骤的一般说明。第一步是在 Windows 操作系统中找到控制面板。旧版 Windows 有一个“添加或删除程序”链接，但新版本将其称为“程序和功能”，您需要打开它。服务器 OS 版本有一个可用于安装 IIS 的控制面板。接下来，搜索添加或删除 Windows 组件（或 Windows 功能）的链接并单击该链接。找到 IIS 并安装它，如果您想使用 FTP 进行部署，请记得打开文件传输协议（FTP）支持。FTP 是一种 Internet 协议，允许您处理文件；在部署中很有用，因为它允许在服务器之间移动文件。您需要在较新版本的 Windows 上启用 ASP.NET，我将在后面部分说明如何操作。

安装 IIS 后，即可托管您的应用程序。在 Windows 桌面版本中，IIS 6 仅支持单个 Web 站点，但您可以将多个 Web 站点添加到任何服务器 OS 或 IIS 7 及更高版本。要创建 Web 站点，您需要创建虚拟目录（针对桌面版 IIS 6）或 Web 应用程序。您可以通过打开 IIS 来完成此操作，IIS 可通过“管理工具”菜单找到；您通常可以从控制面板找到“管理工具”菜单。找到“Web 站点”，右键单击，然后选择“创建新 Web 应用程序”。如果您在桌面上使用 IIS 6，则需要再下一级，右键单击“默认 Web 站点”，然后选择“创建虚拟目录”。在向导过程中不要更改任何默认值，但您需要为虚拟目录或站点名称以及物理路径指定一个名称。虚拟目录/站点名称是用户添加到地址栏的位置。物理路径是您希望应用程序所在的文件系统位置。默认情况下，此位置为 c:\inetpub，假设您的 OS 已部署到 c: 驱动器。

### 在 Windows 7 上安装 IIS 7

以下是在 Windows 7 上设置 IIS 7 的演练。

- 1. 选择“开始” | “控制面板” | “程序和功能”，这将显示“卸载或更改程序”窗口，如图 11-3 所示。

- 2. 单击“打开或关闭 Windows 功能”链接，这将显示“Windows 功能”窗口，如图 11-4 所示。

![](img/57f8685d8b653269d84a489497e4dd61_339_0.png)

图 11-3 “卸载或更改程序”窗口

![](img/57f8685d8b653269d84a489497e4dd61_339_1.png)

图 11-4 “Windows 功能”窗口

### 安装顺序很重要

ASP.NET 和 WCF Web 服务托管在 IIS 中，需要特殊配置才能允许 IIS 托管。因此，最好在安装 VS 之前安装 IIS。如果已安装 IIS，VS 将安装所有 ASP.NET 和 WCF 服务设置。如果在安装 VS 之后安装 IIS，您仍可使用以下命令设置 ASP.NET 和 WCF 服务设置：首先是 ASP.NET：

```
"%windir%\Microsoft.NET\Framework\v4.0.21006\aspnet_regiis.exe" -i -enable
```

然后是 WCF 服务（全部在一行上）：

```
"%WINDIR%\Microsoft.Net\Framework\v3.0\Windows Communication Foundation\ServiceModelReg.exe" -r
```

aspnet_regiis.exe 文件的实际目录名称可能不同，因为 v4.x.x.x 将来会更改，因此您可能需要自行打开 Windows 资源管理器并搜索实际目录名称。

- 3. 此示例启用 FTP，这是部署 Web 站点的一种方式。请确保在 IIS 6 管理兼容性分支下选择了“确保 IIS 元基和 IIS 6 配置兼容性”选项。单击“确定”后，将安装 IIS 服务器。

### 在 Windows 7 上的 IIS 7 中创建 Web 站点

接下来，您需要按照以下步骤在 Windows 7 上的 IIS 7 中创建 Web 站点：

- 1. 选择“开始” | “控制面板” | “管理工具”，这将显示“管理工具”窗口，如图 11-5 所示。

- 2. 双击“Internet Information Services (IIS) 管理器”以显示“Internet Information Services (IIS) 管理器”窗口，如图 11-6 所示。





![](img/57f8685d8b653269d84a489497e4dd61_341_0.png)

图 11-5 管理工具窗口

- 3. 右键单击“Sites”并选择“Add Web Site”，或单击“Actions”面板上的“Add Web Site”链接以显示“Add Web Site”窗口，如图 11-7 所示。

- 4. 为网站指定名称并指定物理位置。如图 11-7 所示，站点名称为 WcfDemo，站点将物理位于 c:\WebSites\WcfDemo。请注意，“Binding”部分中的“Port”设置为 8080。网站端口的默认值为 80，但只能有一个站点使用该端口。或者，您可以更改主机名并保留端口 80。在此示例中，我们决定将端口设置为 8080，以便网站地址不重叠。如果系统中已使用 8080，请使用不同的端口号。单击“OK”将创建网站。

![](img/57f8685d8b653269d84a489497e4dd61_342_0.png)

图 11-6 IIS 管理器窗口

- 5. 确保在 IIS 管理器中选中了 WcfDemo 网站，并单击 IIS 管理器右侧“Actions”窗格上的“Add FTP Publishing”链接。您将看到“Binding And SSL Settings”窗口，如图 11-8 所示。

- 6. 在“Binding And SSL Settings”窗口上接受默认设置，并单击“Next”以显示“Authentication And Authorization”窗口，如图 11-9 所示。

- 7. 根据您希望谁能访问此网站，在“Authentication And Authorization”窗口上设置选项。“Anonymous”允许任何人访问站点，安全性较低。更安全的选项是限制对您信任的指定用户或组的访问。当有人连接到 FTP 站点时，“Basic authorization”会显示登录屏幕。单击“Finish”将启用此站点的 FTP 访问。

![](img/57f8685d8b653269d84a489497e4dd61_343_0.png)

图 11-7 添加网站窗口

- 8. 在 IIS 管理器中，选择“Application Pools”。应用程序池是一个进程，您可以将网站分配给它。这样可以使网站相互受到保护，因为如果一个进程崩溃，它不会使其他进程中的网站停止工作。IIS 在之前创建网站时，已为您的网站创建了同名的应用程序池。双击以您的网站命名的应用程序池，并将其 .NET Framework 版本设置为 v4。确切的版本号将来可能会有所不同，因此您需要确保它与您在 VS 中构建应用程序所使用的 .NET Framework 版本号相同。

设置好网站后，您可以进行部署，这将在下一部分讨论。

![](img/57f8685d8b653269d84a489497e4dd61_344_0.png)

## 将 WCF 服务部署到 IIS

如果您想在 VS 中运行 WCF 服务，则无需执行任何操作，因为 VS 已将项目设置为使用内置服务器运行。本节的讨论旨在帮助您将服务部署到 Windows 2008 服务器上的 IIS。如果您只想在 VS 中运行 Web 服务，可以暂时跳过本节，转到下一节，了解如何构建与 Web 服务通信的客户端。然后，在您实际准备好部署到 IIS 时，再返回本节。

要部署 Web 服务项目，您需要获取网站地址、修改项目配置文件，并使用 VS 发布工具。

![](img/57f8685d8b653269d84a489497e4dd61_345_0.png)

图 11-9 身份验证和授权窗口

**提示**
发布时，您必须以管理员身份运行 VS。具体操作如下：关闭 VS（如果正在运行），找到 VS 开始菜单项（暂不要单击），右键单击，然后选择“以管理员身份运行”。

前一节中用于创建网站的技术是通过让网站在端口 8080 上运行来区分网站。尽管该网站名为 WcfDemo，但它位于本地计算机上，其域名为 localhost。如果您将 Web 服务部署到已有域的站点，则会使用该域名。例如，C# Station 社区站点的域名为 csharp-station.com，其地址为 http://www.csharp-station.com。某个位置上的每个 Web 服务均由一个 *.svc 文件名来寻址，VS 创建的名称为 WcfDemoCS.CustomerService.svc。将 WcfDemo 站点的各部分组合在一起，得到的地址为 http://localhost:8080/WcfDemoCS.CustomerService.svc。

创建新的 WCF 服务项目时，VS 会向项目添加一个名为 app.config 的文件，该文件仅属于 VS。app.config 文件永远不会随 Web 服务一起部署，但它会生成一个名为 web.config 的文件，该文件会随项目一起部署。在 WPF 项目中，VS 使用 app.config 文件生成一个名为 projectname.exe.config 的文件，该文件位于与 projectname.exe 文件相同的文件夹中。WCF 服务项目不会在输出文件夹中生成配置文件，但在部署时会生成 web.config 文件。部署后，您将很快看到 web.config 文件。

开发期间，您使用 app.config 文件，该文件在项目中易于查找和打开。app.config 文件包含大量信息，因此清单 11-6 是一小段摘录，向您展示了 WCF 配置的主要元素。

### 清单 11-6 app.config 中的 WCF 服务地址

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
...
<system.serviceModel>
<bindings>
...
</bindings>
<client>
<services>
<service name="WcfDemoCS.CustomerService">
...
<endpoint address="mex" binding="mexHttpBinding"
contract="IMetadataExchange" />
<host>
<baseAddresses>
<add baseAddress=
"http://localhost:8732/Design_Time_Addresses
/WcfDemoCS/CustomerService/" />
</baseAddresses>
</host>
</service>
</services>
...
</system.serviceModel>
...
</configuration>
```

按照清单 11-6 中的路径——configuration、system.serviceModel、services、service、host 和 baseAddresses——您将找到一个加粗的 baseAddress 元素。清单 11-6 中的 baseAddress 被分成两行以适应图书排版，但请记住将其合并为一行。baseAddress 声明应用程序可以通过此地址与此服务通信。这是为此 WCF 服务生成的 VS 开发 Web 服务器地址。此前，您已了解如何确定此应用程序的部署地址应该是什么。因此，在部署时，请注释掉开发地址，并将其替换为部署地址，如下所示：

```xml
<baseAddresses>
<!-- add baseAddress=
"http://localhost:8732/Design_Time_Addresses/WcfDemoCS/Service1/" /> -->
<add baseAddress="http://localhost:8080/WcfDemoCS.CustomerService.svc" />
</baseAddresses>
```

<!-- 和 --> 是注释分隔符，它们之间的任何内容都不会被解释为配置的一部分。请注意，部署地址（未注释）被用作基地址。部署后，您可以注释掉部署地址并取消注释开发地址，以便继续使用 VS Web 服务器处理 WCF 服务。

除了 baseAddress 之外，您还需要确保数据库连接已针对部署环境进行更新。在开发环境中，默认 DB 连接字符串默认使用 Integrated Security = true 作为登录凭据，这使用当前登录用户的身份。在部署环境中，结果是应用程序将以分配给网站的应用程序池的身份运行。问题在于，应用程序池无法访问您的数据库。最佳方法是为您的应用程序创建一个专用用户，授予该用户对数据库的访问权限，然后将连接字符串设置为使用该用户的凭据。

在 Windows 操作系统中创建一个用于 SQL Server 的用户，然后授予该用户对数据库的访问权限。如果您使用的是 SQL Server Express 版本，下载免费的 SQL Server Express Management Studio 可能会有所帮助。由于有许多变量可能影响安全设置，请参阅 SQL Server 文档以获取更多指导。本章使用 SQL 身份验证，因此请为 MyShop 数据库创建 Windows 用户或 SQL 用户。





为数据库设置好用户帐户后，更新服务的 app.config 文件以使用该用户帐户的凭据，如下所示。为获得最佳安全性，请记住更改密码：

```
<add name=
"WcfDemoCS.Properties.Settings.MyShopConnectionString"
connectionString=
"Data Source=.\\sqlexpress;Initial Catalog=MyShop;
User ID=MyUserAccount;Password=G7b5H6M2a%IM6y;Pooling=False"
providerName="System.Data.SqlClient" />
```

要部署，右键单击 Web 服务项目 WcfDemo，然后单击“发布”，这将显示图 11-10 中所示的“发布 WCF 服务”窗口。

在“发布 WCF 服务”窗口中，将目标位置设置为部署 WCF 服务的地址。你已在本节前面了解了如何确定该地址。

你可以选择仅替换匹配的文件，或删除部署位置中的所有文件。通常你只想复制运行此应用程序所需的文件，因为文件越少，部署速度越快，且仅部署必要内容可能更安全。来自 App_Data 文件夹的文件复选框已禁用，因为 WCF 服务项目中没有 App_Data 文件夹。但是，此同一工具也用于部署 ASP.NET 网站，该网站可能包含 App_Data 文件夹。

![](img/57f8685d8b653269d84a489497e4dd61_348_0.png)

图 11-10 “发布 WCF 服务”窗口

通常，你不想部署 App_Data 文件夹，因为它可能包含一个巨大的数据库文件，这会显著拖慢你的应用程序。当然，如果你在部署位置安装了 SQL Server Express 并且需要部署 App_Data 中的数据库，请选中此框以在部署中包含数据库。单击“发布”以部署你的服务。

部署完成后，你将在 VS 状态栏上看到一条消息，显示“发布成功”或“发布失败”。如果发布失败，请打开“输出”窗口（Ctrl+W, O）以查看原因。部署可能失败的原因有很多，因此请查看错误消息，看它是否对你有意义。验证你的网站是否已按前一节所述正确设置。其他信息来源包括微软开发者网络 (MSDN)，网址为 http://msdn.microsoft.com，你可以在那里搜索知识库支持文章。或者，你可以复制错误消息并将其粘贴到你喜欢的搜索引擎中。许多部署问题都围绕 IIS 设置，因此了解 IIS 的工作原理是有价值的。McGraw-Hill 出版了 Marty Matthews (2008) 编著的《Windows Server 2008：初学者指南》，其中包含 IIS 7 信息。如果你要部署到 IIS 6，还有 Windows Server 2003 版本。

现在你已了解如何开发和部署 WCF 服务，接下来需要知道如何编写使用该服务的程序，这将在下一部分介绍。

## 与 WCF 服务通信

任何 .NET 应用程序都可以与 Web 服务通信。事实上，拥有 Web 服务的好处之一是公开可供多个应用程序使用的功能。理论上，任何平台上的任何应用程序都可以通过 Web 服务进行通信，因为底层技术依赖于 HTTP 和 XML 等开放标准。在实践中，跨平台通信的目标是一种高级技术，由对 Web 服务内部工作原理有详细了解的架构师和工程师完成。对于初学者来说，只需知道可以使用任何 .NET 技术与 Web 服务通信即可。以下部分将向你展示如何让你的应用程序（客户端）与 Web 服务通信。首先，让我们看看通常创建 Web 服务引用的任务。

## 创建服务引用

无论你构建的是哪种类型的应用程序，创建 Web 服务引用（称为服务引用）的方式都是相同的。你从一个项目开始，任何项目类型（控制台、WPF、ASP.NET 或 Silverlight）均可。右键单击项目

![](img/57f8685d8b653269d84a489497e4dd61_350_0.png)

图 11-11 “添加服务引用”窗口

并选择“添加服务引用”。你将看到“添加服务引用”窗口，如图 11-11 所示。

如你可能记得，本章前面的讨论中，我们花了一些时间来设置 Web 服务并配置 Web 服务地址。现在地址成为焦点，因为它是 Web 服务的部署位置——你将其键入到“添加服务引用”窗口（如图 11-11 所示）的“地址”框中。如果你使用 VS 内置的 Web 服务器来使用同一解决方案中的 Web 服务项目，则单击“发现”按钮很方便，它将为你提供与你正在添加服务引用的项目位于同一解决方案中的 Web 服务列表。图 11-11 中的地址与你在计算机上看到的不同，因为项目名称、端口号和服务名称都会不同。

如果你需要使用已部署的 Web 服务，则将已部署 Web 服务的地址放入“地址”框中。例如，本章前面你已了解我们如何将 Web 服务部署到本地 IIS 服务器，并且要使用该已部署的 Web 服务，你会将 http://localhost:8080/WcfDemo.CustomerService.svc 放入“地址”框中。在已部署的服务中，服务名称可能不像本演示中所示的 WcfDemo.CustomerService.svc。要了解实际服务名称文件应该是什么，请导航到服务部署到的物理目录，并使用 *.svc 文件的文件名。有时，你需要使用第三方或公司内另一组织的 Web 服务。在这些情况下，你将从另一组织的人员那里获取要使用的地址，或阅读其文档以了解要使用的地址。如果你添加自己的地址，请单击“转换”以获取有关 Web 服务的更多信息。

单击“发现”或添加地址并单击“转换”后，服务列表中将有一个或多个服务。此时，如果收到错误，可能是因为地址不正确、服务正在经历中断，或者（在引用你自己项目中的服务的情况下）服务无法编译。首先，如果是你自己输入的地址，请检查地址。如果你引用的是自己解决方案中的项目，请返回并重新编译 Web 服务项目以确保其生成，修复任何问题，然后再次尝试创建服务引用。一旦确保已纠正你这边的所有问题，请联系 Web 服务的所有者来排查问题。

当 Web 服务可以成功通信时，你将看到服务列表。你可以钻取每个服务，直到找到你感兴趣的服务的接口。在图 11-11 中，已选中 ICustomerService，这将显示所有可用操作。回顾前面关于创建 CustomerService 的讨论，你可以看到已创建的接口和方法。如果你看不到接口或方法，请检查代码中的特性，以确保接口具有 ServiceContract 特性，并且任何应公开的方法都具有 OperationContract 特性。

Web 服务将在你的项目中创建一个代理，代理是与 Web 服务通信的类，使用项目属性中声明的默认命名空间。“添加服务引用”中的命名空间默认为 Service1，你会希望将其更改为有意义的名称，例如 CustomerService，如图 11-11 所示。这将导致在 MyProjectNamespace.CustomerService 中创建代理类。了解这一点很重要，因为你需要创建代理的实例，并且必须知道代理所在的命名空间。单击“确定”以创建服务引用，如图 11-12 所示。

如图 11-12 所示，项目中有一个名为“服务引用”的新文件夹。ServiceReferences 下的 CustomerService 引用以你在“添加服务引用”窗口中指定的命名空间命名。





![](img/57f8685d8b653269d84a489497e4dd61_352_0.png)

图 11-12 项目中的新服务引用

现在你已有服务引用，可以在任何 .NET 应用程序中使用它。以下部分将展示如何编写代码与 Web 服务进行通信。

## 编写 Web 服务调用

本节将解释如何编写与 Web 服务通信的代码。你将看到调用 Web 服务所需的各个语句的解释，然后看到所有这些语句的完整列表。调用 Web 服务的程序是一个控制台应用程序。你应提前创建一个新的控制台应用程序，并将本节中的代码添加到 Main 方法内。如果你想在阅读解释之前跳过前面，可以在清单 11-7 中查看调用 Web 服务的控制台应用程序的完整代码列表。不过，我们将从第一条语句开始，一直跟随，直到你看到调用和与前面章节中创建的 CustomerService Web 服务交互所需的所有代码。

如前一节所述，创建服务引用时，VS 将生成一个名为代理的新类。代理看起来与你的 Web 服务类完全一样，但不包含任何相同的代码。相反，代理将翻译来自客户端的调用并与 Web 服务通信。前一节中添加服务引用后创建的代理名为 CustomerServiceClient。请记住为 Web 服务代理添加 using 语句（VB 中为 Imports）。由于本章示例代码的默认命名空间是 CustomerConsole，因此 Web 服务代理的命名空间是 CustomerConsole.CustomerService。以下是实例化代理的代码：

```
C#:
var svc = new CustomerServiceClient();
```

```
VB:
Dim svc = New CustomerServiceClient
```

代理以服务引用命名，并在名称后附加 Client。与任何其他类一样，你实例化代理，从而得到对代理的引用，名为 svc。使用代理会让你的代码感觉一切都在同一个项目中，但实际上代理通过 HTTP 进行调用，向 Web 服务发送 XML 包。Web 服务将 XML 转换为方法调用，执行方法调用的代码，并将结果转换回 XML。与此同时，代理正在等待 Web 服务，并将接收 XML 响应，将该响应转换为 .NET 对象，并将对象传回给你的调用代码。如果方法返回 void 而不是类型，则没有任何值可返回。

有了服务引用，你就可以开始与 Web 服务通信了。以下示例创建一个新客户记录，调用 Web 服务代理上的 InsertCustomer 方法：

```
C#:
var newCust = new Customer
{
    Age = 36,
    Birthday = new DateTime(1974, 8, 22),
    Income = 56000m,
    Name = "Venus"
};

var newCustID = svc.InsertCustomer(newCust);
```

```
VB:
Dim newCust = New Customer

With newCust
    .Age = 36
    .Birthday = New DateTime(1974, 8, 22)
    .Income = 56000
    .Name = "Venus"
End With
Dim newCustID As Integer
newCustID = svc.InsertCustomer(newCust)
```

此时，你可能在想 Customer 类型来自哪里。如你可能记得，本章前面讨论自定义对象的部分中，Customer 类型是 LINQ to SQL 中定义的 Customer 的代理类型。由于我们将 LINQ to SQL 实体模型的序列化模式设置为单向，因此 Web 服务能够通过 Web 服务接口传递 Customer 的定义，从而生成一个 Customer 代理。

要执行插入操作，请使用服务代理引用 svc 来传递 Customer 代理的实例。以下示例展示如何从 Web 服务获取指定客户：

```
C#:
Customer cust = svc.GetCustomer(newCustID);
```

```
VB:
Dim cust As New Customer
cust = svc.GetCustomer(newCustID)
```

在这里，服务代理引用用于使用请求客户的 ID 调用 GetCustomer，返回一个 Customer 代理实例。下一个示例展示如何更新 Customer 实例：

```
C#:
cust.Income = 49000m;
svc.UpdateCustomer(cust);
```

```
VB:
cust.Income = 49000
svc.UpdateCustomer(cust)
```

本示例中的 cust 引用与之前创建的引用相同。在本示例中，我们只更改 Income 属性。接下来，我们使用服务代理调用 UpdateCustomer 方法，传递 Customer 代理引用。如果你想查看所做的更改，可以再次调用 GetCustomer 方法，如下所示：

```
C#:
Customer updatedCust = svc.GetCustomer(cust.CustomerID);
```

```
VB:
Dim updatedCust As Customer
updatedCust = svc.GetCustomer(cust.CustomerID)
```

同样，你可以删除一个 Customer，如下所示：

```
C#:
svc.DeleteCustomer(updatedCust.CustomerID);
```

```
VB:
svc.DeleteCustomer(updatedCust.CustomerID)
```

与前面的示例一样，我们使用服务代理引用调用 DeleteCustomer 方法，传入更新客户的 ID。updatedCust 引用来自之前对 GetCustomer 的调用。如果你想从 Web 服务获取所有 Customer 记录，可以调用 GetCustomers，如下所示：

```
C#:
Customer[] customers = svc.GetCustomers();
```

```
VB:
Dim customers As Customer()
customers = svc.GetCustomers()
```

虽然这与前面示例中的其他方法调用类似，但你可能会注意到这里 GetCustomers 的返回值是一个 Customer 数组，Customer[]（VB 中为 Customer()）。但是，Web 服务将 GetCustomers 定义为返回 Customer 列表，List<Customer>（VB 中为 List(Of Customer)），如清单 11-2 中的 ICustomerService 接口所指定，并在清单 11-5 中的 CustomerService 类中实现。如你可能记得，代理负责将 Web 服务的 XML 返回值转换为对象，或者在此情况下是对象集合。默认情况下，代理将所有集合转换为数组。但是，你可以通过右键单击项目中的服务引用并选择配置服务引用来更改返回集合类型，如图 11-13 所示的服务引用设置窗口。

![](img/57f8685d8b653269d84a489497e4dd61_356_0.png)

图 11-13 服务引用设置窗口

服务引用设置中的大多数项都是高级选项，但请关注数据类型部分中的集合类型设置。将集合类型从 System.Array 切换到 System.Collections.Generic.List，然后单击确定关闭。然后将之前对 GetCustomers 的调用更改为以下内容：

```
C#:
List<Customer> customers = svc.GetCustomers();
```

```
VB:
Dim cust As New Customer
cust = svc.GetCustomer(newCustID)
```

此示例表明代理将结果转换为 `List<Customer>`（VB 中为 `List(Of Customer)`）。虽然我向你展示了在创建 Web 服务后如何进行此设置，但我选择此顺序是因为它展示了更改集合返回类型的价值。但是，你可以在首次创建 Web 引用时进行此设置。查看图 11-11，你可以在添加服务引用窗口底部看到一个高级按钮。单击高级按钮将显示服务引用设置窗口，如图 11-13 所示，允许你在首次创建服务引用时设置集合返回类型。

现在，你已经看到了 Web 服务的所有五种操作。请记住，这里使用的技术与任何其他类型的 .NET 应用程序完全相同。为方便起见，清单 11-7 向你展示了使用 Web 服务的完整示例。

## 清单 11-7 使用 Web 服务的应用程序

```
C#:
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using CustomerConsole.CustomerService;

namespace CustomerConsole
{
    class Program
    {
        static void Main()
        {
            var svc = new CustomerServiceClient();

            var newCust = new Customer
            {
                Age = 36,
                Birthday = new DateTime(1974, 8, 22),
                Income = 56000m,
                Name = "Venus"
            };

            var newCustID = svc.InsertCustomer(newCust);

            Console.WriteLine("New Customer ID: " + newCustID);

            Customer cust = svc.GetCustomer(newCustID);
```





```csharp
Console.WriteLine("New Customer: " + cust.Name);
cust.Income = 49000m;
svc.UpdateCustomer(cust);
Customer updatedCust = svc.GetCustomer(cust.CustomerID);
Console.WriteLine("Economic Adjustment: " + cust.Income);
svc.DeleteCustomer(updatedCust.CustomerID);
//<Customer> customers = svc.GetCustomers();
//List<Customer> customers = svc.GetCustomers();
Console.WriteLine("\nAll Customers:\n");
foreach (var custitem in customers)
{
    Console.WriteLine(custitem.Name);
}
Console.ReadKey();
}
}
```

```vb
VB:
Imports CustomerConsoleVB.CustomerService
Module Module1
Sub Main()
    Dim svc = New CustomerServiceClient
    Dim newCust = New Customer
    With newCust
        .Age = 36
        .Birthday = New DateTime(1974, 8, 22)
        .Income = 56000
        .Name = "Venus"
    End With
    Dim newCustID As Integer
    newCustID = svc.InsertCustomer(newCust)
    Console.WriteLine("New Customer ID: " & newCustID)
    Dim cust As New Customer
    cust = svc.GetCustomer(newCustID)
    cust.Income = 49000
    svc.UpdateCustomer(cust)
    Dim updatedCust As Customer
    updatedCust = svc.GetCustomer(cust.CustomerID)
    Console.WriteLine("Economic Adjustment: " & cust.Income)
    svc.DeleteCustomer(updatedCust.CustomerID)
    Dim customers As List(Of Customer)
    'Dim customers As List(Customer)
    customers = svc.GetCustomers()
End Sub
End Module
```

## 部署使用 Web 服务的客户端

部署使用 Web 服务的客户端时，需要在配置文件中更新服务地址。配置文件会根据你构建的应用程序类型而有所不同。表 11-1 描述了本书中涵盖的应用程序类型的配置文件。

| 应用程序类型 | 配置文件 |
|---|---|
| 控制台 | App.config |
| WPF | App.config |
| ASP.NET MVC | Web.config |
| Silverlight | ServiceReferences.ClientConfig |

表 11-1 各应用程序类型的配置文件

无论名称如何，每个配置文件都将包含带有 Web 服务配置设置的 system.serviceModel 元素。清单 11-8 显示了你应查找的配置文件部分，以更改要与之通信的 Web 服务地址。

## 清单 11-8 Web 服务客户端配置

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.serviceModel>
...
<client>
<endpoint address="http://localhost:8732/Design_Time_Addresses/WcfDemoCS/CustomerService/"
binding="wsHttpBinding"
bindingConfiguration="WSHttpBinding_ICustomerService"
contract="CustomerService.ICustomerService"
name="WSHttpBinding_ICustomerService">
...
</client>
</system.serviceModel>
</configuration>
```

沿着 system.serviceModel、client、endpoint 的路径，你会找到一个 address 属性。在前面的示例中，地址设置为同一解决方案中 WcfDemo 项目的地址。部署客户端时，你希望它能与已部署的 Web 服务通信。以下修改允许此客户端与前面章节中讨论的部署到 IIS 的 Web 服务通信：

```xml
<endpoint
address="http://localhost:8080/WcfDemoCS.CustomerService.svc"
binding="wsHttpBinding"
bindingConfiguration="WSHttpBinding_ICustomerService"
contract="CustomerService.ICustomerService"
name="WSHttpBinding_ICustomerService">
```

地址包含一个文件名 WcfDemoCS.CustomerService.svc，该文件在部署 WcfDemo 服务时自动生成。你可以通过查看部署 Web 服务的物理文件夹来查看此文件的名称。

## 在网站中创建 Web 服务

前面关于创建 Web 服务的讨论为 Web 服务创建了一个单独的项目。这种方法假设你有能力为 Web 服务配置 IIS 网站，并且如果你有 Web 应用程序作为 Web 服务客户端，还可以为你的应用程序拥有另一个 IIS 网站。但是，如果你部署到第三方互联网服务提供商托管的服务器且只有一个网站，则可能无法实现。在这种情况下，你有额外的选项，即将 Web 服务直接添加到现有网站中。

要了解此过程的工作原理，请创建一个新的 ASP.NET MVC 网站。右键单击项目，选择“添加 | 新建项”，并创建一个新的 WCF 服务。你将看到一个接口文件 IService1.cs；一个可寻址的服务文件；一个实现类 Service1.svc；以及 Service1.svc.cs，你可以在 Service1.svc 节点下找到它。本章前面学到的所有信息都适用于编写作为 Web 应用程序一部分的 Web 服务。你应该知道，如果这符合你的需求，这是一个选项。

## 摘要

你已学习如何构建 Web 服务、如何部署 Web 服务以及如何编写使用 Web 服务的客户端。关于创建 Web 服务的讨论向你展示了如何使用接口和适用特性定义 Web 服务协议。你还了解了如何实现该服务。部署讨论解释了如何使用 IIS 托管 Web 服务以及如何使用 VS 发布向导进行部署。你还了解了如何编写创建 Web 服务引用并编写代码与 Web 服务通信的客户端。

# 第四部分 增强 VS 2010 体验

## 第 12 章 自定义开发环境

### 关键技能与概念

- 实现自定义模板
- 创建自定义代码片段
- 编写宏

除了前面章节中你看到的所有出色功能之外，VS 还为你提供了自定义环境的功能。我将讨论的自定义内容包括自定义模板、自定义代码片段和宏。

在本书中，你已使用 VS 提供的内容启动新项目并向其中添加项目。在某些情况下，你可能希望拥有特殊类型的项目或根据自己的需求自定义现有项目。同样的需求可能适用于项目项（例如特殊类型的类文件），你可以更改项的内容或创建新项。

第 2 章向你展示了如何使用代码片段，第 3 章和第 4 章展示了如何使用更多代码片段来快速编写常见语句。除了使用现有代码片段外，你还可以创建自己的代码片段。VS 还有一个管理窗口，允许你按需组织代码片段，添加、删除和重新排列。

每当遇到重复场景时，捕获你执行的操作以便快速完成任务会很不错。例如，如果你发现自己使用同一组按键，将该操作合并为一个命令会很不错。宏允许你将重复任务合并为单个任务，节省时间。

让我们通过查看自定义模板来开始自定义 VS 的旅程。

### 实现自定义模板

如前面章节所示，VS 通过提供默认项目项和骨架代码来帮助你开始新项目和项目项。在大多数情况下，这是开始项目的一种非常快速的方式。随着你对 VS 变得更加熟练，你可能希望拥有与 VS 附带的不同的项目项或具有不同代码的项模板。本节将向你展示如何创建自己的项目和项模板。

### 创建新项目模板

如果你正在处理一个持续很长时间的单个项目，你可能对使用默认模板并进行一次性修改感到满意。但是，如果你经常启动新项目，自定义项目模板会非常有用。你可能希望创建自定义项目模板的原因有很多，例如添加默认项目模板中未包含的新项、从默认模板中删除你永远不会使用的项，或更改现有项以进行版本升级。除了自定义现有模板外，你可能还希望为尚不存在的新项目类型创建全新模板。

本节中的示例将向你展示如何自定义 ASP.NET MVC 项目模板。对模板所做的具体更改是删除模板提供的大部分默认代码。假设是，一旦你编写了几个 ASP.NET MVC 应用程序，你就不再需要默认文件作为示例，而是更愿意从更精简的模板开始，自己从头构建应用程序。

### 修改项目

创建新项目模板的最简单方法是启动一个与你想要创建的项目类型最相似的新项目。如果你想要一个空项目，你可能会从控制台项目开始，因为它的项不多，删除它们也更快。在本节的场景中，我们想要创建一个专用的 ASP.NET MVC 项目，因此创建一个新的 ASP.NET MVC 项目是合理的。以下步骤向你展示如何操作：

- 1. 按 CTRL+SHIFT+N 创建新项目并选择 ASP.NET MVC 2 Web 应用程序。将项目和解决方案命名为 **自定义 ASP.NET MVC Web 应用程序**，并将位置设置为你喜欢的任何位置。单击“确定”创建项目。接下来，将出现“创建单元测试项目”窗口，你应单击“不，不创建单元测试项目”，然后单击“确定”。VS 将创建一个带有项目的新解决方案。第 9 章解释了每个项目和项的内容。
- 2. 打开 Controllers 文件夹并删除其内容。
- 3. 打开 Models 文件夹并删除其内容。
- 4. 打开 Views 文件夹，但仅删除 Account 和 Home 文件夹。
- 5. 打开 Views 文件夹下的 Shared 文件夹，并删除其内容。
- 6. 双击 Global.asax，并在编辑器中注释掉对 routes.MapRoute 的调用。





7. 要确保你的更改没有问题，请生成并运行项目。选择“生成 | 重新生成解决方案”，并确保没有收到编译器错误。然后按 F5 运行，并允许 VS 修改 Web.config 文件。由于你已在 Global.asax 中注释掉路由且没有可定位的文件，浏览器中将显示消息“The resource can’t be found”。这没关系，因为默认你想要构建自己的控制器、模型和视图，并应用自定义路由。

你现在已拥有一个自定义的 ASP.NET MVC 项目，可让你在没有任何预安装项的情况下构建应用程序。VS 很可能会随附一个空模板，但如需进一步自定义，你可以替换 Content 文件夹中的 CSS 文件，或将自己的 JavaScript 库添加到 Scripts 文件夹。做出你认为对启动新 ASP.NET MVC 项目最有帮助的任何更改。接下来，你将学习如何将此项目转换为可重用的项目模板。

## 导出项目模板

配置好项目后，你可以将其保存为项目模板。第一步是选择“文件 | 导出模板”，这将显示“选择模板类型”窗口，如图 12-1 所示。选择“项目模板”并单击“下一步”。

![](img/57f8685d8b653269d84a489497e4dd61_367_0.png)

图 12-1 “选择模板类型”窗口

下一个窗口是“选择模板选项”，如图 12-2 所示。模板名称默认为项目名称，你可以更改它。你可以看到填写的模板说明说明了模板的用途。此外，如果要关联图标或预览，可以单击相应的“浏览”按钮并选择要与项目关联的图片。如你所记得，“新建项目”窗口为项目带有一个图标，并在你选择项目时显示预览。“自动将模板导入 Visual Studio”选项将通过“新建项目”窗口提供项目模板。“在输出文件夹上显示资源管理器窗口”将允许你访问新文件，如输出位置所示。单击“完成”以创建模板。

单击“完成”后，VS 会执行两项操作：将其保存到输出位置，并在 VS 中提供该模板。输出位置只是存储项目模板的一个位置，即 Custom ASP.NET Web Application.zip，其中包含 VS 显示模板并在“新建项目”窗口中选择该模板时创建项目所需的所有信息。

![](img/57f8685d8b653269d84a489497e4dd61_368_0.png)

图 12-2 “选择模板选项”窗口

你也可以与其他开发人员共享项目模板。下一部分将介绍如何使项目模板在 VS 中出现。

## 使用新项目模板

前一部分中导出项目模板的说明选择了“自动将模板导入 Visual Studio”。使用“导入”一词可能会让你认为后台存在某种神奇的过程，在某种程度上确实如此。但是，导出模板向导所做的只是将 Custom ASP.NET MVC Web Application.zip 文件从输出位置复制到 <我的文档>\Visual Studio 2010\Templates\ProjectTemplates，我将其称为本地项目模板。<我的文档> 文件夹的位置可能因你运行的 Windows 版本而异。一旦文件出现在本地项目模板文件夹中，你可以通过按 CTRL-SHIFT-N 并观察 Custom ASP.NET MVC Web Application 出现在列表中，来验证它是否已导入 VS。

如果你未勾选“自动将模板导入 Visual Studio”（图 12-2），则可以自己将 Custom ASP.NET MVC Web Application.zip 文件复制到本地项目模板文件夹，项目模板就会在 VS 中出现。如果你将 Custom ASP.NET MVC Web Application.zip 文件共享给另一位开发人员，她也可以将其复制到本地项目模板文件夹。

如果从本地项目模板文件夹中删除该文件，它将不再出现在 VS“新建项目”窗口中。

添加项目模板的另一种选择是将项目模板文件复制到 \Program Files\Microsoft Visual Studio 10.0\Common7\IDE\ProjectTemplates 下的某个文件夹，我将其称为全局项目模板。全局项目模板下有各种文件夹，包括 CSharp\VisualBasic、Web 等；每个文件夹对应 VS“新建项目”窗口中的文件夹。每个文件夹下都有一个区域代码——例如，英语是 1033——你会将文件复制到你希望项目模板出现的类别的区域文件夹中。例如，如果你希望项目模板在“新建项目”窗口的 Visual C# \Web 中出现，请将项目模板 *.zip 文件复制到 \Program Files\Microsoft Visual Studio 10.0\Common7\IDE\ProjectTemplates\CSharp\Web。

与本地项目模板文件夹中的模板不同（后者只需复制文件即可），全局项目模板文件夹中的项目模板不会自动显示。要测试全局项目模板场景，应从本地项目模板文件夹中删除项目模板。你必须关闭 VS，并在命令窗口中执行以下命令，该命令窗口可通过选择“开始 | 所有程序 | Microsoft Visual Studio 2010 | Visual Studio 工具 | 右键单击 Visual Studio 命令提示符 (2010) 并选择“以管理员身份运行”来打开。运行需要几分钟时间，之后你将看到项目出现在 VS“新建项目”窗口中。此命令将全局项目模板文件夹中的所有项目模板导入 VS：

```
devenv /installvstemplates
```

如果你后来决定不希望某个模板出现在 VS“新建项目”窗口中，请从全局项目模板文件夹中删除该项目模板，并再次运行上述命令。

现在你可以创建和使用自定义项目模板了。虽然你可能会偶尔创建项目，但创建项目项是一项常见任务，将在下一部分介绍。

## 创建新项模板

有时，你会频繁使用某些项模板，但经常会为自己的目的修改项的内容。在这种情况下，创建自定义项模板会很有用。本节的示例将创建 VS 中当前不存在的项：一个用于枚举的新项模板。要创建新项模板，我们将创建用于保存项的文件，保存新项，然后在项目中使用该新项。

## 创建项模板

创建新项模板的最简单方法是启动一个新项目，该项目拥有与你想要创建的模板最相似的现有项模板。对于新的枚举模板，我们只需要一个类文件，因此任何允许添加类文件模板的项目都可以。本节的示例将使用控制台项目，但项目类型无关紧要，因为我们只关心提取用于项模板的单个文件。以下步骤展示了如何操作：

- 1. 按 CTRL-SHIFT-N 创建新项目并选择“控制台应用程序”。为项目命名（随意），并设置任意位置；名称和位置无关紧要，因为我们只关心项模板文件名，而不关心项目。单击“确定”创建项目。VS 将创建一个包含项目的新解决方案。到目前为止，你在前面章节中已经看到过许多新的控制台应用程序，此过程也相同。

- 2. 在“解决方案资源管理器”中右键单击项目，选择“添加 | 新建项”，选择“代码文件”，将文件命名为 Enum.cs（VB 为 Enum.vb），然后单击“添加”。这将向项目中添加一个新的空白文件。

- 3. 将以下代码添加到文件中：

```
C#:
/// <summary>
/// Enum description
/// </summary>
public enum MyEnum
{
    /// <summary>
    /// Item 1 description
    /// </summary>
    Item1,

    /// <summary>
    /// Item 2 description
    /// </summary>
    Item2
}
```

```
VB:
' <summary>
' Enum description
' </summary>
Public Enum MyEnum
    ' <summary>
    ' Item 1 description
    ' </summary>
    Item1

    ' <summary>
    ' Item 2 description
    ' </summary>
    Item2
End Enum
```

- 4. 保存文件。

你现在有了一个可用作新枚举骨架的文件。下一部分将展示如何导出此文件，以便将其用作项模板。

## 导出项模板

编写好所需文件后，可以将其保存为项模板。第一步是选择“文件 | 导出模板”，这将显示“选择模板类型”窗口，如图 12-3 所示。选择“项模板”并单击“下一步”。





![](img/57f8685d8b653269d84a489497e4dd61_372_0.png)

图 12-3 选择模板类型窗口

下一个窗口是“选择要导出的项”，如图 12-4 所示。列表显示所有可用于创建项的文件。选中 Enum.cs，这是本示例中我们感兴趣的唯一文件。单击 Next 继续。

接下来，你将看到“选择项目引用”窗口，如图 12-5 所示。这些是你正在从中提取项模板的项目所包含的程序集。选中此项所需的程序集。在此示例中，我希望确保包含 System 程序集。忽略警告消息，因为默认你始终已安装 .NET Framework，且 System.dll 程序集始终可用。单击 Next 继续。

![](img/57f8685d8b653269d84a489497e4dd61_373_0.png)

图 12-4 “选择要导出的项”窗口

图 12-6 显示“选择模板选项”，在此你可以指定项模板在“新建项”窗口中的显示方式（该窗口在项目中选择“添加 | 新建项”时出现）。模板名称默认为项目名称，你应将其更改为项名称，方法是将模板名称改为 Enum。描述可让用户了解项模板的用途。如果要关联图标或预览，可以单击相应的“浏览”按钮，选择要与项关联的图片。如你所记得，“新建项”窗口为项带有图标，并在你选择项目时显示预览。“自动将模板导入 Visual Studio”选项将通过“新建项”窗口提供项模板。“在输出文件夹上显示资源管理器窗口”将允许你访问“输出位置”所示的新文件。单击“完成”以创建项模板。

![](img/57f8685d8b653269d84a489497e4dd61_374_0.png)

图 12-5 “选择项目引用”窗口

单击“完成”后，VS 会执行两个操作：将其保存到输出位置，并在 VS 中提供该模板。输出位置只是用于存储项模板 Enum.zip 的位置，该文件包含 VS 显示模板并在你在“新建项”窗口中选择它时创建项所需的所有信息。你也可以与其他开发者共享项模板。下一节将展示如何使项模板在 VS 中出现。

## 使用项模板

前一节中导出项模板的说明选择了“自动将模板导入 Visual Studio”，将 Enum.zip 文件从输出位置复制到 <My Documents>\Visual Studio 2010\Templates\ItemTemplates，我将其称为本地项模板。<My Documents> 文件夹位置会因你运行的 Windows 版本而异。文件出现在本地

![](img/57f8685d8b653269d84a489497e4dd61_375_0.png)

图 12-6 “选择模板选项”窗口

项模板文件夹后，你可以通过在解决方案资源管理器中选择一个打开的项目（如果未打开任何项目，请打开一个新项目或现有项目），按 CTRL+SHIFT+A，并观察 Enum 是否出现在“新建项”窗口的列表中，来验证它是否已导入 VS。

如果你未勾选“自动将模板导入 Visual Studio”（图 12-6），则可以自己将 Enum.zip 文件复制到本地项目模板文件夹，项目模板就会出现在 VS 中。如果你与另一位开发者共享 Enum.zip 文件，他也可以将其复制到本地项模板文件夹。

如果你从本地项模板文件夹中删除该文件，它将不再出现在 VS 的“新建项”窗口中。

添加项模板的另一种选择是将项目模板文件复制到 \Program Files\Microsoft Visual Studio 10.0\Common7\IDE\ItemTemplates 下的文件夹中，我将其称为全局项模板。全局项模板下有各种文件夹，包括 C#、VisualBasic、Web 等，每个文件夹对应 VS“新建项”窗口中的文件夹。每个文件夹下有一个区域代码——例如，英语为 1033——你会将文件复制到你希望项目模板出现的类别的区域文件夹中。

与本地项模板文件夹中的模板不同（只需复制文件即可），全局项模板文件夹中的项模板不会自动显示。要测试全局项模板场景，你应从本地项模板文件夹中删除项模板。你必须关闭 VS，并在命令窗口中执行以下命令，该命令窗口可通过选择“开始 | 所有程序 | Microsoft Visual Studio 2010 | Visual Studio 工具 | 右键单击 Visual Studio 命令提示符 (2010) 并选择“以管理员身份运行”来打开。运行需要几分钟时间，之后你将看到项目出现在 VS“新建项”窗口中。此命令将全局项模板文件夹中的所有项模板导入 VS：

```
devenv /installvstemplates
```

如果你后来决定不希望某个模板出现在 VS“新建项”窗口中，请从全局项模板文件夹中删除该项模板，并再次运行上述命令。

本节向你展示了如何向 VS 添加新的项目和项模板，但有时你在编程时只想添加一段常用代码。下一节将展示如何向 VS 添加自己的自定义代码片段。

## 创建自定义代码片段

如第 2 章所述，如果你一直在使用 VS 代码片段，你就会知道它们在编写常用代码块时能节省多少时间。随着时间的推移，你会疑惑为什么某些项尚未被代码片段覆盖，尤其是如果你是一名注意到 VB 有更多代码片段的 C# 开发者。即使你是一名拥有大量可用代码片段的 VB 开发者，你可能也会发现一些代码块，以代码片段形式编写后会让你更高效。本章将带你进入使用代码片段的下一个层次，向你展示如何创建和管理自己的代码片段。

## 创建新代码片段

VB 已经为 Sub 和 Function 提供了代码片段，但 C# 没有。由于 C# 的代码片段不如 VB 多，我将向你展示如何在 C# 中创建代码片段，但为 VB 创建代码片段的过程类似。要创建新代码片段，你可以基于现有代码片段文件进行操作，也可以从头开始。我将先向你展示如何查找和打开现有代码片段。

![](img/57f8685d8b653269d84a489497e4dd61_377_0.png)

## 检查现有代码片段

随 VS 提供的代码片段位于 \Program Files\Microsoft Visual Studio 10.0 下，位于你需要查找代码片段的语言（VC#、VB、XML 等）文件夹下。在那里，你会找到一个或多个以语言代码命名的文件夹（英语为 1033），或者一个名为 Snippets 的文件夹。对于某些语言，语言代码位于更高级别，Snippets 文件夹位于其下，或者反之；无论如何，你要查找的是包含 .snippet 文件扩展名项目的 Snippets 文件夹。C# 的文件路径为 \Program Files\Microsoft Visual Studio 10.0\VC#\Snippets\1033。在 Snippets 文件夹下，你会看到用于对其他代码片段进行分类的其他文件夹。

我们将打开 for 代码片段，因为它包含几个功能，能让你很好地了解代码片段的工作原理。按 CTRL+N 打开一个空白文件，选择 Visual C# 类，为文件命名，然后在继续之前尝试使用 for 代码片段，这可能会有所帮助；这将让你很好地了解代码片段应该做什么。或者，你可以查看第 2 章中 for 代码片段的描述。

代码片段扩展名已在 VS 中注册，因此你可以双击 Snippets 文件夹中的 for 代码片段文件，它将在 VS 中打开。清单 12-1 显示了该文件的外观。

清单 12-1 for 代码片段内部

```
<?xml version="1.0" encoding="utf-8" ?>
<CodeSnippets xmlns="http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet">
<CodeSnippet Format="1.0.0">
<Header>
<Title>for</Title>
<Shortcut>for</Shortcut>
<Description>Code snippet for 'for' loop</Description>
<Author>Microsoft Corporation</Author>
<SnippetTypes>
<SnippetType>Expansion</SnippetType>
<SnippetType>SurroundsWith</SnippetType>
</SnippetTypes>
</Header>
<Snippet>
<Declarations>
<Literal>
<ID>index</ID>
<Default>i</Default>
<ToolTip>Index</ToolTip>
</Literal>
```




```xml
<Literal>
    <ID>max</ID>
    <Default>Length</Default>
    <ToolTip>Length</ToolTip>
</Literal>
</Code>
<Code Language="csharp"><![CDATA[ for ( int $index$ = 0;
$index$ < $max$; $index$++)
{
    $selected$ $end$
]]>
</Code>
</Snippet>
</CodeSnippets>
```

如清单 12-1 所示，代码片段是一个 XML 文件，其中所有数据均由按层级排列的开始和结束标签定义。在 `CodeSnippet` 标签内包含 `Header` 和 `Snippet` 元素。

在 `Header` 元素内包含一个 `Shortcut` 元素，用于定义在 VS 编辑器中使用代码片段时必须输入的前缀。`Title` 和 `Description` 标签定义在输入快捷方式时 VS 中 IntelliSense 显示的内容。`Author` 指明谁编写了该代码片段。

`SnippetTypes` 元素定义了使用代码片段的两种方式：`Expansion` 和 `SurroundsWith`。第 2 章介绍了许多通过 `Expansion` 工作的代码片段。不过，`SurroundsWith` 代码片段也非常有用。要使用 `SurroundsWith` 代码片段，请选中要包围的代码，按 `CTRL-SPACE`，然后选择代码片段。选择代码片段后，代码片段模板将出现在 VS 中，其块将围绕选中的文本。由于 `for` 循环包含一个可容纳语句的块，因此 `for` 代码片段既是 `SurroundsWith` 代码片段，也是 `Expansion` 代码片段，这很合理。

清单 12-1 中的 `Snippet` 元素包含 `Declarations` 和 `Code` 元素，其中声明在代码中使用。思考代码片段模板的工作原理时，请记住，您的光标定位于要更改的代码块上，并通过 Tab 键完成代码片段。要填充的代码块对应于声明中的 `Literal` 元素。

每个 `Literal` 元素都有一个 `ID`，用于在 `Code` 中定义 `Literal` 的位置。`Default` 描述在开始输入之前模板中显示的数据。每当您填充代码片段模板时，可以将鼠标悬停在数据字段上，提示将描述应将什么信息填入该数据字段。此提示在代码片段定义的 `ToolTip` 元素中定义。每个 `Literal` 的 `ID` 在 `Code` 元素中定义。

`Code` 元素内是代码片段的代码。代码中带有 `$` 前缀和后缀的变量有助于定义代码片段模板的工作方式。请注意，`$index$` 和 `$max$` 与 `Declarations` 元素中的 `Literal` 元素匹配：在 VS 中填充代码片段模板时，这就是您必须填写数据项的位置。`$end$` 变量定义代码片段完成后（在代码片段模板中按 ENTER 键后）光标的位置。您希望将 `$end$` 定位在开发者通常会继续输入的位置。`$selected$` 变量与 `$surroundsWith$` 代码片段一起使用，定义选定文本与代码片段代码位置之间的关系。现在您已对代码片段有基本了解，下一节将带您进入下一级，实际创建一个新代码片段。

## 创建新代码片段

要创建新代码片段，可以基于现有代码片段文件进行操作，也可以从头开始。如果基于现有代码片段，请查找并打开最接近您想要实现功能的代码片段，使用前一节中描述的技术。如果从头开始，有一个快速入门方法是使用代码片段代码片段；没错，有一个代码片段可帮助您创建新代码片段。

如前一节所学，代码片段定义为 XML 文件。幸运的是，VS 拥有一个出色的 XML 编辑器，支持 XML 代码片段。因此，当我说我们将从头开始创建代码片段时，这并不完全正确，因为我们将利用 VS 快速入门。在以下步骤中，我将向您展示如何创建一个可用于快速向类添加 C# 方法的代码片段：

- 1. 打开 VS，按 CTRL+N 创建一个新 XML 文件。如果是从现有项目打开文件，则需要提供名称，即 meth snippet。新 XML 文件只有一行，称为 XML 前缀。
- 2. 移动到 XML 前缀下方的行，按 CTRL+K+X，输入 sn 以在 IntelliSense 列表中选择 Snippet，然后按 ENTER。您将看到一个 XML 代码片段模板，其中包含 Title、Author、Shortcut、Description、ID 和 Default 的值。
- 3. 按如下方式填充数据并通过 Tab 键在代码片段模板中切换：Title 设为 Method Snippet，Author 设为 <your name>，Shortcut 设为 meth，Description 设为 Create a New Method，ID 设为 access，Default 设为 public。完成后按 ENTER。
- 4. 生成的代码片段仍需要代码和模板项定义，这通过填充 Code 元素并添加所需的 Literal 元素来完成。首先，按如下方式修改代码元素：

```
<Code Language="csharp">
<![CDATA[$access$ $return$ $methodName$($paramList$)
{
    $end$
}
]]>
</Code>
```

- 5. 除了 access 之外，前一步中的代码示例还包含 return、methodName 和 paramList 变量。为每个变量添加 Literal 元素，其中 ID 为变量名，Default 分别设为 return 为 void、methodName 为 MethodName、paramList 为 int p1。
- 6. 保存文件并将其命名为 methSnippet。下一节将说明文件的存放位置，但目前请将其放在您能记住的位置，以便日后复制。顺便说一句，保存文件对话框中有“另存为类型”选项的 Snippet Files (*.snippet)，您可以使用它来确保代码片段具有正确的文件扩展名。

您现在有一个可用的代码片段。清单 12-2 完整显示了该代码片段。此外，请注意每个 Literal 都有一个 Tooltip，可帮助代码片段用户填充每个数据项。还要注意，Code 元素的 Language 属性拼写为 csharp，而不是 C#。这些小细节（例如语言的拼写）可能会导致代码片段文件无效。一个良好的故障排除技术是打开前一节中描述的为 VS 预定义的类似代码片段，并比较格式，看是否可能输入错误。下一节将说明如何处理此代码片段文件，以便您可以开始使用它。

## 清单 12-2 自定义方法代码片段

```
<?xml version="1.0" encoding="utf-8"?>
<CodeSnippet Format="1.0.0"
xmlns="http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet">
<Header>
<Title>Method Snippet</Title>
<Author>Joe Mayo</Author>
<Shortcut>meth</Shortcut>
<Description>Create a New Method</Description>
<SnippetTypes>
<SnippetType>SurroundsWith</SnippetType>
<SnippetType>Expansion</SnippetType>
</SnippetTypes>
</Header>
<Snippet>
<Declarations>
<Literal>
<ID>access</ID>
<Default>public</Default>
<ToolTip>Access modifier</ToolTip>
</Literal>
<Literal>
<ID>return</ID>
<Default>void</Default>
<ToolTip>Return value</ToolTip>
</Literal>
<Literal>
<ID>methodName</ID>
<Default>MethodName</Default>
<ToolTip>Name of Method</ToolTip>
</Literal>
<Literal>
<ID>paramList</ID>
<Default>int p1</Default>
<ToolTip>
Comma-separated list of parameters
</ToolTip>
</Literal>
</Declarations>
<Code Language="csharp" >
<![CDATA[
$access$ $return$ $methodName$($paramList$)
{
    $end$
}]]>
</Code>
</Snippet>
</CodeSnippet>
```

## 管理代码片段库

要使用代码片段，可以将代码片段复制到 VS 文件夹中，也可以使用名为 Snippet Manager 的 VS 工具。本节将说明如何使前一节中创建的 *method* 代码片段可供您的代码使用。

## 存放代码片段的文件夹

本地代码片段文件夹位于 C:\Users\<your name>\Documents\Visual Studio 2010\Code Snippets。您将看到每种语言/技术的一组文件夹，每个文件夹都有用于组织代码片段的子文件夹。将代码片段文件复制并粘贴到其中一个文件夹中，例如 Visual C#\My Code Snippets，该代码片段将立即可供您的代码使用。

本地代码片段文件夹使代码片段可供您的计算机登录使用。您还可以通过将代码片段复制到全局代码片段文件夹（位于 \Program Files\Microsoft Visual Studio）来使代码片段可供登录到该计算机的每个人使用。




10.0. 你会看到语言技术文件夹，例如用于 C# 的 VC# 或用于 VB 的 VB。在这些文件夹中，你要么会看到语言代码文件夹（英语为 1033），要么会看到 Snippets 文件夹。深入两层，通过语言代码文件夹和 Snippet 文件夹（无论哪个先显示），你会看到更多片段和子文件夹，用于组织该语言技术的片段。将片段复制到你觉得合适的文件夹中。该片段将立即可用于你的代码。使用系统文件夹可能很麻烦，因此 VS 提供了一个工具来帮助组织片段，即 Snippets Manager。

## 使用片段管理器

片段管理器允许你导入新片段并组织现有片段。选择“工具 | 代码片段管理器”或按 CTRL+K, CTRL+B。你会看到片段管理器窗口，如图 12-7 所示。

“语言”下拉列表显示你可以使用的片段类型。文件夹显示片段的组织方式。使用“添加”和“删除”按钮来管理文件夹。单击“导入”按钮来查找并使新片段可供应用程序使用。

正如你所见，片段为你提供了一种明确指定的快速编写代码的方法。但是，还有一种更强大的功能，即宏，将在下一节中讨论。

![](img/57f8685d8b653269d84a489497e4dd61_382_0.png)

图 12-7 片段管理器窗口

## 编写宏

当 VS 自带的生产力功能和自定义片段无法为你提供足够的能力时，下一步是考虑创建宏，宏是一组可重复的操作，你可以录制并多次重新运行。当你发现自己在 VS 中不断重复同一组操作时，宏就很有用。本节将向你展示如何创建和运行一个宏，该宏使用 VS 功能为验证字符串创建自定义代码块。

## 录制宏

创建业务对象时，验证输入参数以确保其有效是常见的操作。此类验证之一是强制调用代码传递必需参数。本节中的示例将向你展示如何编写一个宏，用于验证字符串类型参数是否不为 null、空或空白（例如空格或制表符）。要开始，创建一个新的控制台项目，并将带有以下方法的类文件添加到项目中，该方法模拟添加新客户：

```
C#:
using System;
class Customer
{
    public int AddNewCustomer(string firstName, string lastName)
    {
        int newCustID = 0;
        // Logic to add customer
        return newCustID;
    }
}
```

```
VB:
Public Class Customer
Function AddNewCustomer(
    ByVal firstName As String,
    ByVal lastName As String) As Integer
    Dim newCustID As Integer = 0
    ' Logic to add customer
    Return newCustID
End Function
End Class
```

AddNewCustomer 方法中值得关注的是 firstName 和 lastName 参数。在处理数据时，你通常希望确保输入数据合法。在处理用户输入时，即使你在用户界面代码中有良好的输入验证，也常会收到错误信息。例如，以下代码调用前面的 AddNewCustomer 方法，并传入错误数据作为参数：

```
C#:
Class Program
{
    static void Main()
    {
        string firstName = "Joe";
        string lastName = null;
        Customer cust = new Customer();
        cust.AddNewCustomer(firstName, lastName);
    }
}
```

```
VB:
Module Module1
Sub Main()
    Dim firstName As String = "Joe"
    Dim lastName As String = Nothing
    Dim cust As New Customer
    cust.AddNewCustomer(firstName, lastName)
End Sub
End Module
```

在前面的示例中，firstName 没问题，因为它包含一个有效的名称。但是，请注意 lastName 设置为 null（VB 中为 Nothing）。如果 AddNewCustomer 尝试对参数调用字符串操作，这会导致 NullReferenceException；AddNewCustomer 调用的代码可能会抛出 NullReferenceException；或者（假设在此情况下 null 被视为无效）你最终可能会保存错误数据。由于 AddNewCustomer 没有实现，这全是推测，但这概述了如果允许业务对象接受对程序有害的数据时可能出现的许多问题中的一些问题。

本节演示的宏将向你展示如何检查字符串参数是否为 null、空或空白，并抛出 ArgumentNullException。这将防止调用者传递错误数据，并向他们提供有意义的消息。要创建宏，你需要找到宏开始的代码位置（如果适用），开始录制，执行 VS 操作，然后停止录制。这有点像使用录像机，你需要找到一个电视节目，开始录制，允许节目播放，然后停止录制。执行以下步骤来创建参数验证宏：

- 1. 单击 AddNewCustomer 方法的 firstName 参数，使光标位于 firstName 参数标识符内。这一点很重要，因为我们需要代码中的参数名称。
- 2. 通过选择“工具 | 宏 | 录制临时宏”或按 CTRL-SHIFT-R 来启动宏录制机。
- 3. 对于 C#，按 CTRL-左箭头、CTRL-SHIFT-右箭头和 CTRL-C。对于 VB，按 CTRL-左箭头、CTRL-SHIFT-右箭头、SHIFT-左箭头和 CTRL-C。这将复制参数名称。
- 4. 对于 C#，按 CTRL-F 打开“查找和替换”窗口，在“查找内容”中键入 {，单击“查找下一项”，关闭“查找和替换”窗口，按 End，然后按 Enter。对于 VB，按 End，然后按 Enter。这将光标定位到开始输入代码的位置。
- 5. 键入 if 并按两次 TAB（if 代码片段），在条件中键入 string.IsNullOrWhiteSpace(，按 CTRL-V 粘贴参数名称作为参数，然后键入 )。对于 C#，按 Enter。对于 VB，按下箭头。光标移动到 if 语句的主体中（如使用 if 代码片段时所期望的那样）。这设置了参数的验证检查，查看它是否为 null（VB 中为 Nothing）、空字符串或某些空白字符（例如空格或制表符）。
- 6. 键入 throw new ArgumentNullException("，按 CTRL-V 粘贴参数名称，键入 "，按 CTRL-V 粘贴参数名称，键入一个空格，然后键入 value is not valid.")。对于 C#，在行末添加分号 ;。这是值无效时要执行的操作，抛出异常以告知调用者该值不良。
- 7. 按下箭头，然后按 Enter。这将光标定位到代码之后，如果你想从此处继续输入，这可能很方便。
- 8. 选择“工具 | 宏 | 停止录制临时宏”或按 CTRL-SHIFT-R 来停止录制。

你现在已经录制了一个宏。要检查前面的步骤与你生成的内容是否一致，以下是修订后的 AddNewCustomer 方法，展示了结果应该是什么样子：

### C#

```
using System;
class Customer
{
    public int AddNewCustomer(string firstName, string lastName)
    {
        if (string.IsNullOrWhiteSpace(firstName))
        {
            throw new ArgumentNullException(
                "firstName",
                "firstName value is not valid.");
        }

        int newCustID = 0;

        // Logic to add customer

        return newCustID;
    }
}
```

### VB

```
Public Class Customer

    Function AddNewCustomer(
        ByVal firstName As String,
        ByVal lastName As String) As Integer

        If String.IsNullOrWhiteSpace(firstName) Then
            Throw New ArgumentNullException(
                "firstName",
                "firstName value is not valid.")
        End If

        Dim newCustID As Integer = 0

        ' Logic to add customer

        Return newCustID

    End Function

End Class
```

在前面的代码中，我将 ArgumentNullException 的参数移到单独的行，以适应书籍的行长度，但这就是你应该看到的内容。接下来，你可以通过运行宏来测试它。单击 lastName 参数，选择“工具 | 宏 | 运行临时宏”或按 CTRL+SHIFT+P。这将生成以下代码：

```
public int AddNewCustomer(string firstName, string lastName)
{
    if (string.IsNullOrWhiteSpace(lastName))
    {
        throw new ArgumentNullException("lastName", "lastName value is not valid.");
    }

    if (string.IsNullOrWhiteSpace(firstName))
    {
        throw new ArgumentNullException("firstName", "firstName value is not valid.");
    }

    int newCustID = 0;

    // Logic to add customer

    return newCustID;
}
```

现在，你可以在类中对任何方法的字符串参数运行此宏，并快速添加验证支持。当前唯一的问题是，一旦你开始录制新宏，宏就会被覆盖，并且如果你关闭 VS，宏就会消失。下一节通过展示如何保存宏来解决这个问题。

## 保存宏

你可以保存宏以便在以后的会话中重复使用。要保存宏，请选择“工具 | 宏 | 保存临时宏”。VS 将保存 TemporaryMacro 并打开宏资源管理器窗口，如图 12-8 所示。

VS 使用 TemporaryMacro 作为其将要录制的任何宏的名称。因此，如果你想保留宏，必须重命名它，因为下一次录制会覆盖此宏。在宏资源管理器中右键单击 TemporaryMacro，显示上下文菜单，并选择“重命名”，将该宏重命名为 ValidateStringParameter。





![](img/57f8685d8b653269d84a489497e4dd61_388_0.png)

## 图 12-8 宏资源管理器窗口

在宏资源管理器中，可以通过右键单击“宏”并选择“新建宏项目”来添加新的宏项目，宏项目是用于保存宏模块的容器。如果有人与您共享其宏项目，请右键单击“宏”并选择“加载宏项目”以在文件系统中找到该项目并加载它。宏模块保存宏，您可以右键单击任何宏项目（例如图 12-8 中的 MyMacros 或 Samples），并选择“新建模块”来添加新的宏模块。您也可以在“工具 | 宏”菜单上找到所有这些命令。

要运行现有宏，请在宏资源管理器中双击该宏。要更改宏，可以重新录制或编辑现有宏。下一节将介绍如何编辑宏。

## 编辑宏

宏是可编辑的，允许您修改先前录制的宏或创建全新宏。要编辑宏，请在宏资源管理器中右键单击该宏并选择“编辑”。您将看到宏编辑器，如图 12-9 所示，其中包含前一节中创建的 ValidateStringParameter 宏的代码。

如图 12-9 所示，编辑器在代码编辑窗口中打开宏。

该语言为 VB，因此如果您通常使用 C# 进行编程，可能需要回顾第 2 章至第 4 章中的 VB 部分以作复习。宏编辑器的功能与常规 VS IDE 非常相似，只不过现在您需要使用宏项目和模块。清单 12-3 显示了图 12-9 中的宏代码。在清单 12-3 中，C# 宏和 VB 宏均使用 VB 编写。不过，C# 代码用于处理 C# 代码的宏，而 VB 代码用于处理 VB 代码的宏。

![](img/57f8685d8b653269d84a489497e4dd61_389_0.png)

## 图 12-9 宏编辑器

## 清单 12-3 ValidateStringParameter 宏的代码

```
C#:
Option Strict OFF
Option Explicit OFF
Imports System
Imports EnvDTE
Imports EnvDTE80
Imports EnvDTE90
Imports EnvDTE90a
Imports EnvDTE100
Imports System.Diagnostics

Public Module RecordingModule

Sub ValidateStringParameter()
    DTE.ActiveDocument.Selection.WordLeft()
    DTE.ActiveDocument.Selection.WordRight(True)
    DTE.ActiveDocument.Selection.Copy()
    DTE.ExecuteCommand("Edit.Find")
    DTE.Windows.Item("Customer.cs").Activate()
    DTE.Windows.Item("{CF2DDC32-8CAD-11D2-9302-005345000000}").Activate() ' Find and Replace
    DTE.Windows.Item("Customer.cs").Activate()
    DTE.Find.FindWhat = "{'"
    DTE.Find.Target = vsFindTarget.vsFindTargetCurrentDocument
    DTE.Find.MatchCase = False
    DTE.Find.MatchWholeWord = False
    DTE.Find.Backwards = False
    DTE.Find.MatchInHiddenText = False
    DTE.Find.PatternSyntax = vsFindPatternSyntax.vsFindPatternSyntaxLiteral
    DTE.Find.Action = vsFindAction.vsFindActionFind
    If (DTE.Find.Execute()) = vsFindResult.vsFindResultNotFound Then
        Throw New System.Exception("vsFindResultNotFound")
    End If
    DTE.Windows.Item("{CF2DDC32-8CAD-11D2-9302-005345000000}").Close()
    DTE.Windows.Item("Customer.cs").Activate()
    DTE.ActiveDocument.Selection.EndOfLine()
    DTE.ActiveDocument.Selection.NewLine()
    DTE.ActiveDocument.Selection.Text = "if"
    DTE.ExecuteCommand("Edit.InsertTab")
    DTE.ExecuteCommand("Edit.InsertTab")
    DTE.ExecuteCommand("Selection.Paste")
    "string.IsNullOrWhiteSpace("
    DTE.ActiveDocument.Selection.Paste()
    DTE.ActiveDocument.Selection.Text = ")"
    DTE.ExecuteCommand("Edit.BreakLine")
    DTE.ActiveDocument.Selection.Text = "throw new NullReferenceException("" ""
    DTE.ActiveDocument.Selection.Paste()
    DTE.ActiveDocument.Selection.Text = """, "" ""
    DTE.ActiveDocument.Selection.Paste()
    DTE.ActiveDocument.Selection.Text = " value is not valid. "");"
    DTE.ActiveDocument.Selection.LineDown()
    DTE.ActiveDocument.Selection.NewLine()
End Sub
End Module
```

## VB:

```
Option Strict Off
Option Explicit Off
Imports System
Imports EnvDTE
Imports EnvDTE80
Imports EnvDTE90
Imports EnvDTE90a
Imports EnvDTE100
Imports System.Diagnostics

Public Module RecordingModule

Sub ValidateStringParameter()
    DTE.ActiveDocument.Selection.WordLeft()
    DTE.ActiveDocument.Selection.WordRight(True)
    DTE.ActiveDocument.Selection.CharLeft(True)
    DTE.ActiveDocument.Selection.Copy()
    DTE.ActiveDocument.Selection.EndOfLine()
    DTE.ActiveDocument.Selection.NewLine()
    DTE.ActiveDocument.Selection.Text = ""
    DTE.ExecuteCommand("Edit.InsertTab")
    DTE.ExecuteCommand("Edit.InsertTab")
    DTE.ActiveDocument.Selection.Text = "string.IsNullOrEmpty("
    DTE.ActiveDocument.Selection.Paste()
    DTE.ActiveDocument.Selection.Text = ")"
    DTE.ActiveDocument.Selection.LineDown()
    DTE.ActiveDocument.Selection.Text = "throw new ArgumentNullException(""")
    DTE.ActiveDocument.Selection.Paste()
    DTE.ActiveDocument.Selection.Text = "", """
    DTE.ActiveDocument.Selection.Paste()
    DTE.ActiveDocument.Selection.Text = " value is not valid."")"
    DTE.ActiveDocument.Selection.LineDown()
    DTE.ActiveDocument.Selection.NewLine()
End Sub
End Module
```

在清单 12-3 中，所有以 EnvDTE 开头的命名空间都包含允许您操作 VS 环境的代码。宏本身是模块中的一个 Sub 过程。

每条语句都对应前一节中用于创建宏的步骤。例如，“查找和替换”窗口有多个选项，此宏会对其进行填充，无论这些选项是否有助于宏的目的。

如果您想快速更改而无需重新录制整个宏，在编辑器中打开宏会非常有用。例如，如果您漏掉了某个按键或拼错了某个单词怎么办？您只需编辑代码、保存文件、关闭宏编辑器，然后重新运行宏即可。事实上，C# 宏存在一个问题：它只能在运行它的文件中工作。此问题在 VB 宏中不会出现。我将向您展示如何修复此问题，但先让我们打开宏编辑器。

您可以通过在 VS 中选择“工具 | 宏 | 宏 IDE”来打开宏编辑器，启动新项目，向项目添加模块，并向模块添加 Sub 作为新宏。然后通过键入 DTE. 并使用 Intellisense 查找 IDE 的各个部分来编写宏。查找和替换窗口的 Windows.Item 的晦涩参数 {CF2DDC32-8CAD-11D2-9320-005345000000} 称为全局唯一标识符 (GUID)。GUID 常用作软件组件的特殊标识符，是 VS 用于唯一标识工具的方法。因此，DTE.Windows.Item("{CF2DDC32-8CAD-11D2-9320-005345000000}").Activate() 是引用和打开“查找和替换”窗口的一种方式。

清单 12-3 中的 C# 宏存在一个问题，因为它只能在 VS 的 Customers.cs 文件中工作。下面提供的 VB 代码仅供您参考，但此问题仅发生在编写用于 C# 代码的宏中；VB 宏在下面的 VB 代码上工作正常。如果您在名为 Product.cs 的文件中创建了一个名为 Product 的新类，并添加了如下所示的 AddNewProduct 方法，则宏将尝试打开并写入 Customer.cs 文件，这不是您想要的结果：

```
C#:

using System;

namespace ConsoleApplication1
{
    class Product
    {
        public int AddNewProduct(string productName)
        {
            int newProdID = 0;

            // Logic to add product

            return newProdID;
        }
    }
}
```

## VB（不存在 C# 代码中出现的问题）：

```
Public Class Product

Function AddNewProduct(ByVal productName As String) As Integer

    Dim newProdID As Integer = 0

    ' Logic to add product
    Return newProdID
End Function
End Class
```

要修复宏（针对 C# 代码）打开 Customer.cs 文件的问题，请注意宏中有三条语句用于激活 Customer.cs 文件。如以下摘录所示，将每条语句注释掉：

```
...
'DTE.Windows.Item("Customer.cs").Activate()
...
'DTE.Windows.Item("Customer.cs").Activate()
DTE.Find.FindWhat = "{
...
'DTE.Windows.Item("Customer.cs").Activate()
...
```

如果您要通过代码编写自己的宏，快速了解需要编写什么代码的方法是在 VS 中启动宏录制器 (CTRL-SHIFT-R)，使用您想要编码的 VS 功能，停止录制 (CTRL-SHIFT-R)，然后保存宏。接着在宏编辑器中检查代码并复制所需的部分。这种技术对于了解如何打开窗口（如前一段中讨论的“查找和替换”窗口）尤其有价值。要获得更多帮助，Samples 文件夹下有几个示例宏，如图 12-9 所示，向您展示了编写 VS 宏的不同方法。

## 摘要

现在您了解了各种自定义 VS 的技术。您学习了如何自定义项目并将工作保存为自定义项目模板。在相关任务中，您了解了如何创建新文件并将该文件保存为自定义项模板。这使您能够按自己的方式使用项目和项目项。除了使用随 VS 附带的代码片段外，您还学习了如何查找现有代码片段的定义，并修改代码片段或从头创建全新代码片段。您还了解了如何使用代码片段管理器组织代码片段。最后，您学习了如何使用 VS 宏录制和保存可重复的操作。您还可以使用宏编辑器自定义现有宏或自行创建新宏。

宏非常强大，但 VS 具有更多功能，允许您扩展 IDE。您将在下一章中学习如何通过编写 Add-Ins 来扩展 VS。





## 第 13 章

### 扩展 Visual Studio 2010

### 关键技能与概念

- 使用 VS 创建加载项
- 了解要创建哪些类型的加载项
- 部署加载项

前面的章节讨论了使用 VS 的多种方法，上一章向你展示了创建自定义内容的几种方法。特别是，宏提供了执行可重复操作的能力，并让你可以访问 VS 提供的大部分功能。在宏的基础上更进一步，本章将向你展示如何使用名为加载项（Add-In）的软件组件来扩展 VS 功能。

本质上，加载项是一种软件组件，允许你向 VS 添加以前不存在的新功能。加载项插入到 VS 中，你可以像运行 VS 的一部分一样运行它。本章将向你展示创建加载项的工作流程。你将看到如何添加功能，使加载项执行你想要的任何任务。除了创建加载项之外，本章还会指引你正确的方向，以便你了解如何访问 VS 的不同部分。本章中的具体示例是一个加载项，它查找 VS 中的所有快捷键，并将它们打印到“输出”窗口。了解如何创建加载项后，你将学习如何部署加载项，以便将其加载到 VS 中。我们将从 VS 如何帮助你创建加载项的演练开始。

## 创建 Visual Studio 加载项

与在 VS 中创建其他项目类型一样，你可以运行项目向导来为 VS 创建加载项。以下讨论将向你展示如何启动和运行加载项项目向导，并检查结果。

### 运行加载项项目向导

启动加载项项目的方式与启动任何其他项目相同。不同之处在于，加载项项目向导会提出比平时更多的问题。以下步骤将引导你完成加载项项目向导的过程，并解释你需要回答的各种屏幕和问题。

![](img/57f8685d8b653269d84a489497e4dd61_396_0.png)

图 13-1 在“新建项目”窗口中选择 Visual Studio 加载项

- 1. 打开 VS 并按 CTRL+SHIFT+N 打开“新建项目”窗口。选择“其他项目类型”|“可扩展性”，并观察有两种加载项项目类型：Visual Studio 加载项和共享加载项。共享加载项是你用来创建 Microsoft Office 加载项的类型。Visual Studio 加载项命名得当，因为它描述了我们想要做的事情。图 13-1 显示了屏幕应有的样子。

- 2. 选择 Visual Studio 加载项。将项目命名为 KeystrokeFinder，指定项目所在位置，然后单击“确定”。单击“下一步”跳过欢迎屏幕，你将看到“选择编程语言”屏幕，如图 13-2 所示。

- 3. 选择你想要使用的语言。本书不讨论 C++，但选择 C# 或 VB 都是安全的选择，你可以在第 2 章至第 4 章中了解更多相关内容。单击“下一步”将显示“选择应用程序主机”窗口，如图 13-3 所示。

- 4. 你的选择包括 Microsoft Visual Studio 2010 和 Microsoft Visual Studio 2010 宏。选中 Microsoft Visual Studio 2010 将允许加载项在 VS 环境中工作，这是你在本书大部分内容中使用的环境。选中 Microsoft Visual Studio 2010 宏将允许此加载项与宏编辑器（在上一章中解释）一起工作。我们只对当前加载项的 VS 感兴趣，因此仅选中 Microsoft Visual Studio 2010（不选中宏选项）。单击“下一步”将显示“输入名称和描述”窗口，如图 13-4 所示。

![](img/57f8685d8b653269d84a489497e4dd61_397_0.png)

图 13-2 “选择编程语言”窗口

![](img/57f8685d8b653269d84a489497e4dd61_397_1.png)

图 13-3 “选择应用程序主机”窗口

![](img/57f8685d8b653269d84a489497e4dd61_398_0.png)

图 13-4 “输入名称和描述”窗口

- 5. “输入名称和描述”窗口首先会在名称和描述字段中的项目名称后分别追加“– 未提供名称。”和“– 未提供描述。”。只需删除默认值，然后添加你希望加载项具有的名称和描述。加载项将以你在此处输入的内容命名，用户将能够在 VS 加载项管理器中阅读描述，我将在本章后面讨论该管理器。单击“下一步”将显示“选择加载项选项”窗口，如图 13-5 所示。

![](img/57f8685d8b653269d84a489497e4dd61_398_1.png)

图 13-5 “选择加载项选项”窗口

- 6. 图 13-5 中的第一个选项，“是否要为加载项创建命令栏 UI？”将在“工具”菜单中添加一个带有加载项名称的菜单项。也要选中第二个复选框，以允许加载项在 VS 加载时加载；另一种选择是你可以稍后通过加载项管理器手动加载加载项（我将在本章后面讨论）。第三个选项在你希望允许加载项在有人通过命令行运行 VS 时工作时发挥作用。上一章展示了在安装全局项目模板时通过运行 devenv /installvstemplates 在命令行上运行 VS 的示例。弹出模态窗口（即要求你单击确定按钮才能关闭的窗口）将停止命令行操作的运行，因为它正在等待对模态窗口的确认。如果该命令行操作作为计划的 Windows 后台作业运行，则无法确认该窗口，作业将无法工作。因此，仅当通过命令行运行是安全的时，才选中第三个复选框。选中前两个复选框，并保持第三个复选框未选中。单击“下一步”移动到“选择‘关于’信息”窗口，如图 13-6 所示。

- 7. 你可以选择为加载项显示“关于”窗口。选中该复选框并修改你希望在“关于”框中显示的文本。单击“下一步”，然后在“摘要”窗口中单击“完成”。

一分钟后，VS 将创建一个包含帮助你创建加载项的项目项的新解决方案和项目。下一节将讨论这些项目项是什么。

![](img/57f8685d8b653269d84a489497e4dd61_399_0.png)

图 13-6 “选择‘关于’”窗口

## 检查加载项向导解决方案

运行新建项目加载项项目向导后，你将拥有一个带有项目的解决方案，该项目包含构成应用程序基础的框架代码。你不仅需要知道有哪些文件可用，还需要了解几个接口以及如何正确实现接口方法。如果你对接口有点生疏，现在可能是回顾第 4 章的好时机。关于这个项目，你主要需要知道的是有新的引用、一个 Connect 类和几个 *.AddIn 文件。在我们讨论每个加载项项目项时，请参阅图 13-7。

查看程序集引用（在“引用”文件夹下），你可能会好奇所有带有 EnvDTE 名称的程序集是什么。拆分名称，Env 是 environment 的缩写，DTE 表示 Development Tools Extensibility。因此，EnvDTE 是一个包含允许你扩展 VS 开发环境的代码的程序集。每个程序集代表特定版本 VS 的功能：EnvDTE 适用于 VS.NET（第一个支持 .NET 开发的 VS 版本）和 VS 2003，EnvDTE80 适用于 VS 2005，EnvDTE90 适用于 VS 2008，EnvDTE100 适用于 VS 2010（本书的主题）。你需要引用所有 EnvDTE 版本的原因是，每个新版本都在以前版本的基础上增加新功能，而不是取代旧版本。因此，你有时会遇到带编号的类、接口或方法，例如 `IDTExtensibility` 和 `IDTExtensibility2`，其中 `IDTExtensibility2` 是带有更多成员的较新版本。我将稍后解释 `IDTExtensibility2` 接口的作用，但你应该从这个示例中了解到的是，每个版本的 `EnvDTE` 程序集如何管理较新版本的代码。这种方案促进了每个 VS 版本新功能的添加，同时不牺牲向后兼容性。

`Connect` 类包含与 VS 交互以使加载项工作的代码。请记住，这是一个 VS 项目，就像你可以创建的所有其他项目一样。你可以自由添加包含你功能的类，并让 `Connect` 中的代码调用你的类，将代码组织到文件夹中，或将类库添加到解决方案并调用类库中的代码。下一节将详细讨论 `Connect` 的内部结构。

此项目中值得注意的其他项目是带有“*.AddIn 扩展名的文件。这些是部署文件。曾经有一段时间，你需要进入 Windows 注册表来配置加载项，但现在不再需要了。加载项配置在“*.AddIn 文件中完成，这些文件包含 XML。在本章的后面部分，你将看到“*.AddIn 文件的内部结构，并学习如何操作此文件以进行部署。

此外，其中一个“*.AddIn 文件带有快捷方式箭头，这是一个用于调试的特殊快捷方式文件。如果你查看此快捷方式文件的属性，你会注意到它指向你的 Documents\Visual Studio 2010\AddIns\ 文件夹，这是一个部署位置。每当你调试此应用程序时，VS 都会使用调试“*.AddIn 文件在新的 VS 副本中加载加载项。你将在新的 VS 副本中操作加载项，而你当前处于调试模式的 VS 副本可以命中断点并调试加载项。

现在你了解了加载项项目的关键元素，下一节将深入探讨 `Connect` 类，并描述与 VS 交互以运行加载项的成员。

## 深入探讨 Connect 类

`Connect` 类实现了两个接口，`IDTExtensibility2` 和 `IDTCommandTarget`，并包含多个成员。在检查代码之前，你将了解这些接口、它们的成员和目的。

这些接口（`IDTExtensibility2` 和 `IDTCommandTarget`）的目的是帮助管理加载项的生命周期。VS 理解这些接口，但它不知道你编写的代码。因此，你必须在你的代码和 VS 使加载项工作所需的内容之间架起桥梁。为此，你使用一个实现这些接口（`IDTExtensibility2` 和 `IDTCommandTarget`）的类（`Connect`）。然后，你将代码放入实现（匹配）这些接口的 `Connect` 方法和成员中。当 VS 与接口通信时，你的代码（实现接口）将执行。





| 成员 | 用途 |
|---|---|
| OnAddInsUpdate | 加载或卸载加载项。 |
| OnBeginShutdown | 加载项正在运行且 VS 正在关闭。 |
| OnConnection | 已加载加载项。 |
| OnDisconnection | 已卸载加载项。 |
| OnStartupComplete | VS 已启动，随后加载加载项。 |

表 13-1 IDTExtensibility2 接口

这就像来自不同国家的人们试图交流，他们有一个要讨论的主题，但需要一种共同语言才能相互理解；这种共同语言就是人们之间的接口。

首先要讨论的接口是 IDTExtensibility2，其目的是让 VS 管理加载项的加载和卸载。加载和卸载很重要，因为 VS 在启动时加载加载项，在关闭时卸载加载项。根据加载项的加载时间以及可能需要访问的信息类型，您可能希望执行某些操作。例如，第一次加载加载项时，您可能希望执行特殊操作，如配置或询问用户是否要注册您的加载项。表 13-1 列出了 IDTExtensibility2 的成员并说明了其用途。

Connect 实现的第二个接口是 IDTCommandTarget。构建加载项时，需要一种方式让 VS IDE 执行加载项。例如，您将创建一个命名命令，将加载项作为“工具”菜单中的菜单项公开。每当用户选择该菜单项时，命名命令将执行并运行您的加载项代码。IDTCommandTarget 是 VS 用来执行加载项的接口。表 13-2 列出了 IDTCommandTarget 的成员并说明了其用途。

IDTExtensibility2 和 IDTCommandTarget 接口的所有方法均由提供的 Connect 类实现。代码清单 13-1 显示了这些成员，并附带完整的文档注释和骨架代码。代码清单 13-1 中的代码是 C# 编写的，但从前一张表格中了解接口概览，然后

| 成员 | 用途 |
|---|---|
| Exec | VS 调用以执行您的加载项。 |
| QueryStatus | VS 调用以确定命令是应启用、隐藏还是受支持。 |

表 13-2 IDTCommandTarget 接口

仔细查看代码中的注释，以更好地理解代码的功能。VB 中的代码注释完全相同。部分注释引用了宿主应用程序，宿主应用程序可以是 VS IDE 或 VS 宏编辑器，具体取决于在前一部分运行加载项项目向导时的选择，如图 13-3 所示。我已删除每个方法的内容，因为本章后续部分将介绍重要的方法实现以及如何使加载项执行有用操作。

## 代码清单 13-1 Connect 类的骨架代码

```csharp
using System;
using Extensibility;
using EnvDTE;
using EnvDTE80;
using Microsoft.VisualStudio.CommandBars;
using System.Resources;
using System.Reflection;
using System.Globalization;

namespace KeystrokeFinder
{
    /// <summary>The object for implementing an Add-in.</summary>
    /// <seealso class="IDTExtensibility2" />
    public class Connect : IDTExtensibility2, IDTCommandTarget
    {
        /// <summary>
        /// Implements the constructor for the Add-in object.
        /// Place your initialization code within this method.
        /// </summary>
        public Connect()
        {
        }
        /// <summary>
        /// Implements the OnConnection method of the
        /// IDTExtensibility2 interface. Receives notification
        /// that the Add-in is being loaded.
        /// </summary>
        /// <param term='Application'>
        /// Root object of the host application.
        /// </param>
        /// <param term='ConnectMode'>
        /// Describes how the Add-in is being loaded.
        /// </param>
        /// <param term='addInInst'>
        /// Object representing this Add-in.
        /// </param>
        /// <seealso class='IDTExtensibility2' />
        public void OnConnection(
            object application, ext_ConnectMode connectMode,
            object addInInst, ref Array custom)
        {
        }
        /// <summary>
        /// Implements the OnDisconnection method of the
        /// IDTExtensibility2 interface. Receives notification
        /// that the Add-in is being unloaded.
        /// </summary>
        /// <param term='disconnectMode'>
        /// Describes how the Add-in is being unloaded.
        /// </param>
        /// <param term='custom'>
        /// Array of parameters that are host application specific.
        /// </param>
        /// <seealso class='IDTExtensibility2' />
        public void OnDisconnection(
            ext_DisconnectMode disconnectMode, ref Array custom)
        {
        }
        /// <summary>
        /// Implements the OnAddInsUpdate method of the
        /// IDTExtensibility2 interface. Receives notification
        /// when the collection of Add-ins has changed.
        /// </summary>
        /// <param term='custom'>
        /// Array of parameters that are host application specific.
        /// </param>
        /// <seealso class='IDTExtensibility2' />
        public void OnAddInsUpdate(ref Array custom)
        {
        }
        /// <summary>
        /// Implements the OnStartupComplete method of the
        /// IDTExtensibility2 interface. Receives notification
        /// that the host application has completed loading.
        /// </summary>
        /// <param term='custom'>
        /// Array of parameters that are host application specific.
        /// </param>
        /// <seealso cref='IDTExtensibility2' />
        public void OnStartupComplete(ref Array custom)
        {
        }
        /// <summary>
        /// Implements the OnBeginShutdown method of the
        /// IDTExtensibility2 interface. Receives notification
        /// that the host application is being unloaded.
        /// </summary>
        /// <param term='custom'>
        /// Array of parameters that are host application specific.
        /// </param>
        /// <seealso cref='IDTExtensibility2' />
        public void OnBeginShutdown(ref Array custom)
        {
        }
        /// <summary>
        /// Implements the QueryStatus method of the
        /// IDTCommandTarget interface. This is called
        /// when the command's availability is updated
        /// </summary>
        /// <param term='CommandName'>
        /// The name of the command to determine state for.
        /// </param>
        /// <param term='neededText'>
        /// Text that is needed for the command.
        /// </param>
        /// <param term='status'>
        /// The state of the command in the user interface.
        /// </param>
        /// <param term='commandText'>
        /// Text requested by the neededText parameter.
        /// </param>
        /// <seealso cref='Exec' />
        public void QueryStatus(
            string commandName,
            vsCommandStatusTextWanted neededText,
            ref vsCommandStatus status,
            ref object commandText)
        {
        }
        /// <summary>
        /// Implements the Exec method of the IDTCommandTarget
        /// interface. This is called when the command is invoked.
        /// </summary>
        /// <param name='commandName'>
        /// The name of the command to execute.
        /// </param>
        /// <param name='executeOption'>
        /// Describes how the command should be run.
        /// </param>
        /// <param name='varIn'>
        /// Parameters passed from the caller to the command handler.
        /// </param>
        /// <param name='varOut'>
        /// Parameters passed from the command handler to the caller.
        /// </param>
        /// <param name='handled'>
        /// Informs the caller if the command was handled or not.
        /// </param>
        /// <seealso class='Exec' />
        public void Exec(
            string commandName, vsCommandExecOption executeOption,
            ref object varIn, ref object varOut, ref bool handled)
        {
        }
        private DTE2 _applicationObject;
        private AddIn _addInInstance;
    }
}
```

您已了解 IDTExtensibility2 和 IDTCommandTarget 接口的功能，并查看了代码清单 13-1 中的注释。在下一节中，您将了解如何将自己的代码添加到接口方法中，以使 KeystrokeFinder 加载项执行一些有用工作。

## 为加载项添加功能

实现加载项功能时，您最关心的是捕获对 Exec 的调用，每当用户为您的加载项选择“工具”菜单项时，VS 都会调用它。本节还将介绍另外两个方法：OnConnection（包含大量初始化代码）和 QueryStatus（用于管理加载项菜单项状态非常实用）。我们将先查看 OnConnection，以便您了解加载项是如何初始化的。





## 审查 OnConnection 方法

如前所述，Connect 类实现了各种接口方法，以便 VS 可以调用这些方法来运行你的加载项。主要方法之一是 OnConnection，它是 IDTExtensibility2 接口的成员。当加载项加载时，VS 会调用 OnConnection。在调用 OnConnection 时，VS 会传递四个参数，你可以使用这些参数来初始化加载项。本章前一节介绍过的加载项项目向导会生成大量框架代码，这些代码使用 OnConnection 中的参数值来初始化加载项。虽然本章中的示例未修改 OnConnection 方法，但理解该代码有助于了解加载项的初始化方式，以及它如何影响你稍后将编写的代码。我们将先再次查看 OnConnection 参数，然后检查生成的代码。

## 了解 OnConnection 参数

OnConnection 方法有四个参数。每个参数都由 VS 传递给 OnConnection 方法：这些参数提供了初始化加载项所需的所有信息。表 13-3 列出了每个参数及其用途。

| 成员 | 类型 | 用途 |
| :--- | :--- | :--- |
| application | 编译时类型为 Object，但运行时类型由你所使用的版本定义。例如，在旧版 VS 中，Application 的运行时类型是 DTE，但在 VS 2010 中，Application 的运行时类型是 DTE2。 | Application 是整个 VS 应用程序模型的父对象。你使用它来访问 IDE 中的所有窗口、命令和其他部分。 |
| connectMode | ext_ConnectMode 类型的枚举 | 读取此参数以了解加载项的加载时间和方式。在后续章节中，你将看到 OnConnection 方法如何读取此值以确定加载项首次加载的时间。 |
| addInInst | 编译时类型为 Object，但运行时类型是 AddIn。 | 这指的是加载项本身，允许你检查加载项的各种属性。 |
| custom | 数组 | custom 参数在当前示例中未使用，但请考虑我们正在实现一个接口这一事实。除了 VS 2010 之外，你还可以拥有另一个支持实现 IDTExtensibility2 接口的加载项的应用程序（宿主）。这些宿主可以使用 custom 数组参数来传递特定于该应用程序的信息。因此，custom 是另一个可扩展性点，用于使 IDTExtensibility2 接口更加灵活。 |

## 审查 OnConnection 生成的代码

你知道 OnConnection 方法的目的是帮助初始化加载项，并且你已经了解了 VS 填充的参数以及每个参数的含义。清单 13-2 显示了加载项项目向导完成后 VS 生成的代码。它反映了选择命令栏 UI 的结果，如图 13-5 所示。为了更专注于代码本身，已省略代码注释。

### 清单 13-2 OnConnection 方法

```csharp
public void OnConnection(
    object application, ext_ConnectMode connectMode,
    object addInInst, ref Array custom)
{
    _applicationObject = (DTE2)application;
    _addInInstance = (AddIn)addInInst;
    if (connectMode == ext_ConnectMode.ext_cm_UISetup)
    {
        object[] contextGUIDS = new object[] { };
        Commands2 commands = (Commands2)_applicationObject.Commands;
        string toolsMenuName = "Tools";
        Microsoft.VisualStudio.CommandBars.CommandBar
        menuBarCommandBar = ((Microsoft.VisualStudio.CommandBars.CommandBars)
        _applicationObject.CommandBars)["MenuBar"];
        CommandBarControl toolsControl =
        menuBarCommandBar.Controls[toolsMenuName];
        CommandBarPopup toolsPopup =
        (CommandBarPopup)toolsControl;
    }
    Command command = commands.AddNamedCommand2(
    _addInInstance, "KeystrokeFinder",
    "KeystrokeFinder",
    "Executes the command for KeystrokeFinder",
    true, 59, ref contextGUIDS,
    (int)vsCommandStatus.vsCommandStatusSupported +
    (int)vsCommandStatus.vsCommandStatusEnabled,
    (int)vsCommandStyle.vsCommandStylePictAndText,
    vsCommandControlType.vsCommandControlTypeButton);

    if ((command != null) &&
        (toolsPopup != null))
    {
        command.AddControl(
            toolsPopup.CommandBar, 1);
    }
}
catch (System.ArgumentException)
{
}
}
}
```

```vb
Public Sub OnConnection(
    ByVal application As Object,
    ByVal connectMode As ext_ConnectMode,
    ByVal addInInst As Object,
    ByRef custom As Array) Implements IDTExtensibility2.OnConnection
    _applicationObject = CType(application, DTE2)
    _addInInstance = CType(addInInst, AddIn)

    If connectMode = ext_ConnectMode.ext_cm_UISetup Then

        Dim commands As Commands2 =
            CType(_applicationObject.Commands, Commands2)
        Dim toolsMenuName As String = "Tools"

        Dim commandBars As CommandBars =
            CType(_applicationObject.CommandBars, CommandBars)
        Dim menuBarCommandBar As CommandBar =
            commandBars.Item("MenuBar")

        Dim toolsControl As CommandBarControl =
            menuBarCommandBar.Controls.Item(toolsMenuName)
        Dim toolsPopup As CommandBarPopup =
            CType(toolsControl, CommandBarPopup)

        Try

            Dim command As Command =
                commands.AddNamedCommand2(
                    _addInInstance, "KeystrokeFinderVB",
                    "KeystrokeFinderVB",
                    "Executes the command for KeystrokeFinderVB",
                    True, 59, Nothing,
                    CType(vsCommandStatus.vsCommandStatusSupported,
                    Integer) +
                    CType(vsCommandStatus.vsCommandStatusEnabled,
                    Integer),
                    vsCommandStyle.vsCommandStylePictAndText,
                    vsCommandControlType.vsCommandControlTypeButton)
            command.AddControl(toolsPopup.CommandBar, 1)
        Catch argumentException As System.ArgumentException
        End Try
    End If
End Sub
```

将清单 13-2 分解为其组成部分，可以展示 OnConnection 的作用及其对后续代码的影响。方法的第一部分获取几个重要对象的引用：application 和 addInInst。以下摘录展示了如何获取这些对象的引用，并分别将其转换为 DTE2 和 AddIn。对 _applicationObject 和 _addInInstance 的引用是 Connect 类的字段，这一点很重要，因为现在该类的其他方法将能够访问这些对象。

```csharp
_applicationObject = (DTE2)application;
_addInInstance = (AddIn)addInInst;
```

```vb
_applicationObject = CType(application, DTE2)
_addInInstance = CType(addInInst, AddIn)
```

OnConnection 中的其余代码会在“工具”菜单下设置菜单项，如选择构建命令 UI 所示（如图 13-5 所示）。但是，这只发生一次——即应用程序首次运行时。为了确保菜单项只设置一次，代码会检查 connectMode 参数是否设置为 ext_ConnectMode.ext_cm_UISetup，如以下代码所示。OnConnection 方法中的其余代码仅在以下条件为真时才会执行：

```csharp
if (connectMode == ext_ConnectMode.ext_cm_UISetup)
```

```vb
If connectMode = ext_ConnectMode.ext_cm_UISetup Then
```

代码首次运行时，前面 if 语句中的代码将执行，在“工具”菜单中为 KeystrokeFinder 加载项创建一个菜单项。本节后续的代码示例均包含在前面的 if 语句中；了解这一点很有帮助，因为它向你展示了如何在 VS 对象模型中导航以找到所需内容。

以下代码使用 _applicationObject 获取命令列表，即你可以在 VS 中执行的所有操作的列表。如前所述，_applicationObject 的类型是 DTE2，并充当访问 VS 中所有功能的父对象。

```csharp
Commands2 commands =
(Commands2)_applicationObject.Commands;
```

```vb
Dim commands As Commands2 =
CType(_applicationObject.Commands, Commands2)
```

在 VS 自动化对象模型中，菜单项称为 CommandBar。因此，你再次通过 _applicationObject 获取 CommandBars 集合的引用，以引用主 VS 菜单 MenuBar，并将其分配给 menuBarCommandBar。

```csharp
Microsoft.VisualStudio.CommandBars.CommandBar
menuBarCommandBar = (
Microsoft.VisualStudio.CommandBars.CommandBars)
_applicationObject.CommandBars["MenuBar"];
```

```vb
Dim commandBars As CommandBars =
CType(_applicationObject.CommandBars, CommandBars)
Dim menuBarCommandBar As CommandBar =
commandBars.Item("MenuBar")
```





在 CommandBars 集合 menuBarCommandBar 中，接着查看 Controls 集合，这是主菜单上的菜单列表，用于查找 Tools 菜单，并将其分配给 toolsControl，如下所示：

```
C#:
string toolsMenuName = "Tools";
CommandBarControl toolsControl =
menuBarCommandBar.Controls[toolsMenuName];
```

```
VB:
Dim toolsMenuName As String = "Tools"
Dim toolsControl As CommandBarControl =
menuBarCommandBar.Controls.Item(toolsMenuName)
```

在 VS 自动化对象模型中，单个菜单是 CommandBarPopup，并将其分配给 toolsPopup，如下所示：

```
C#:
CommandBarPopup toolsPopup =
(CommandBarPopup) toolsControl;
```

```
VB:
Dim toolsPopup As CommandBarPopup =
CType(toolsControl, CommandBarPopup)
```

现在你已获得对必须添加加载项菜单项的菜单的引用。你已准备好使用 commands 集合的 AddNamedCommand2 方法来添加命令。请记住，先前的代码已将这些命令从应用程序对象分配给 commands 变量。快速查看 AddNamedCommand2 的参数，即可了解发生的情况：代码传递对加载项的引用；提供菜单项名称和描述；并指示命令的状态为受支持且已启用，菜单项将包含图片和文本，且菜单项类型为按钮（可单击）。如果你想了解此方法调用的所有详细信息，现在是查阅文档的好时机。虽然了解主要接口（例如 IDTExtensibility2 的 OnConnection）很重要，但当你刚开始时，记忆每个 API 调用可能不是利用时间的最有效方式。以下代码显示了对 AddNamedCommand2 的调用：

```
C#:
Command command = commands.AddNamedCommand2(
_addInstance, "KeystrokeFinder",
"KeystrokeFinder",
"Executes the command for KeystrokeFinder",
true, 59, ref contextGUIDS,
(int)vsCommandStatus.vsCommandStatusSupported +
(int)vsCommandStatus.vsCommandStatusEnabled,
(int)vsCommandStyle.vsCommandStylePictAndText,
vsCommandControlType.vsCommandControlTypeButton);
```

```
VB:
Dim command As Command =
commands.AddNamedCommand2(
_addInstance, "KeystrokeFinderVB",
"KeyStrokeFinderVB",
"Executes the command for KeystrokeFinderVB",
True, 59, Nothing,
CType(vsCommandStatus.vsCommandStatusSupported,
Integer) +
CType(vsCommandStatus.vsCommandStatusEnabled,
Integer),
vsCommandStyle.vsCommandStylePictAndText,
vsCommandControlType.vsCommandControlTypeButton)
```

AddNamedCommand2 返回了一个 Command 对象 command，必须将其放置在 VS 的某个位置，以便用户可以单击它来调用加载项。下一条语句通过将 command 添加到 Tools 菜单来完成此任务。如你从先前示例中可能记得，代码搜索并获取了对 Tools 菜单的引用。在确保 command 和 toolsPopup 均引用有效对象（一种最佳实践）后，以下代码将 command 放置在 Tools 菜单的第一个位置（顶部）：

```
C#:
if ((command != null) &&
(toolsPopup != null))
{
command.AddControl(
toolsPopup.CommandBar, 1);
}
```

```
VB:
command.AddControl(toolsPopup.CommandBar, 1)
```

这完成了 OnConnection 方法的职责。如果你有用于初始化加载项的自有代码，OnConnection 方法是放置代码的好位置。前面的示例很有用，因为现在你知道如何访问 VS 菜单和命令。该示例还演示了主应用程序对象的重要性，以及它如何用作访问 VS 其他部分的起点。

如你可能记得，OnConnection 方法将主应用程序对象分配给了 Connect 类的字段 _applicationObject。这一点很重要，因为现在你可以访问主应用程序对象，并且你将在下一节中看到它的用法，该节演示了如何通过 Exec 方法执行加载项。

## 实现 Exec 方法

每当用户启动加载项时，VS 都会调用 IDTCommandTarget 接口的 Exec 方法。Exec 方法很重要，因为你需要在此处添加代码来实现加载项的行为。前面几节讨论了由 VS 生成的代码，但清单 13-3 包含你应自行输入的 Exec 方法代码，以使 KeystrokeFinder 加载项正常工作。本节中加载项的目的是列出所有 VS 命令及其关联的快捷键。命令和快捷键列表将显示在 VS 输出窗口中。清单 13-3 显示了 KeystrokeFinder 加载项的 Exec 方法。

### 清单 13-3 实现 Exec 方法

```
C#:
public void Exec(
    string commandName, vsCommandExecOption executeOption,
    ref object varIn, ref object varOut, ref bool handled)
{
    handled = false;
    if(executeOption ==
        vsCommandExecOption.vsCommandExecOptionDoDefault)
    {
        if (commandName ==
            "KeystrokeFinder.Connect.KeystrokeFinder")
        {
            OutputWindow outWin =
                _applicationObject.ToolWindows.OutputWindow;
            OutputWindowPane outPane =
                outWin.OutputWindowPanes.Add(
                    "Keyboard Shortcuts");
            outPane.Activate();
        }
        foreach (Command cmd in
            _applicationObject.Commands)
        {
            object[] cmdBindings =
                cmd.Bindings as object[];
            if (cmdBindings.Length > 0)
            {
                string bindingStr =
                    string.Join(", ", cmdBindings);
                outPane.OutputString(
                    "Command: " + cmd.Name +
                    ", Shortcut: " + bindingStr +
                    "\n");
            }
        }
        handled = true;
        return;
    }
}
```

```
VB:
Public Sub Exec(
    ByVal commandName As String,
    ByVal executeOption As vsCommandExecOption,
    ByRef varIn As Object, ByRef varOut As Object,
    ByRef handled As Boolean) Implements IDTCommandTarget.Exec
    handled = False
    If executeOption =
        vsCommandExecOption.vsCommandExecOptionDoDefault Then
        If commandName =
            "KeystrokeFinderVB.Connect.KeystrokeFinderVB" Then
            Dim outWin As OutputWindow =
                _applicationObject.ToolWindows.OutputWindow
            Dim outPane As OutputWindowPane =
                outWin.OutputWindowPanes.Add(
                    "Keyboard Shortcuts")
            outPane.Activate()
        For Each cmd As Command In _applicationObject.Commands
            Dim cmdBindings As Object() =
                CType(cmd.Bindings, Object())
            If cmdBindings.Length > 0 Then
                Dim bindingStr As String =
                    String.Join(", ", cmdBindings)
                outPane.OutputString(
                    "Command: " & cmd.Name &
                    " , Shortcut: " & bindingStr &
                    " , Environment.NewLine")
                End If
            Next
            handled = True
            Exit Sub
        End If
    End If
End Sub
```

Exec 的 executeOption 参数允许你确定是要提示用户输入、执行操作还是显示帮助，这些是 vsCommandExecOption 的选项。你只需检查选项并针对 executeOption 的当前值执行操作即可。在当前加载项中，我们仅检查 vsCommandExecOptionDoDefault，这意味着只需执行操作：

```
C#:
if(executeOption ==
vsCommandExecOption.vsCommandExecOptionDoDefault)
```

```
VB:
If executeOption =
vsCommandExecOption.vsCommandExecOptionDoDefault Then
```

本章示例只有一个命令，但如果你决定在 OnConnection 方法中添加更多命令，则可能会有多个命令。添加 if 语句以确保你正在为正确的命令执行代码，例如以下代码：

```
C#:
if (commandName =
"KeystrokeFinder.Connect.KeystrokeFinder")
```

```
VB:
If commandName =
"KeystrokeFinderVB.Connect.KeystrokeFinderVB" Then
```

如前面所学，应用程序对象是访问所有 VS 对象的起点。由于我们需要写入输出窗口，代码访问应用程序对象的 ToolWindows 属性，该属性提供对多个 VS 窗口的访问。以下代码获取对 OutputWindow 的引用，添加新窗格，并激活该窗格：

```
C#:
OutputWindow outWin =
_applicationObject.ToolWindows.OutputWindow;
OutputWindowPane outPane =
outWin.OutputWindowPanes.Add(
"Keyboard Shortcuts");
outPane.Activate();
```

```
VB:
Dim outWin As OutputWindow =
_applicationObject.ToolWindows.OutputWindow
Dim outPane As OutputWindowPane =
outWin.OutputWindowPanes.Add(
"Keyboard Shortcuts")
outPane.Activate()
```

回到应用程序对象，我们需要访问 Commands 集合，使用 foreach 循环访问每个 Command 对象。每个命令名称都在 Name 属性中。Bindings 属性是命令的快捷键集合。某些命令没有快捷键，如空 Bindings 集合所示（其 Length 属性将设置为 0），因此我们会跳过它们。以下代码展示了如何遍历所有 VS 命令，并将每个命令名称及其关联的快捷键打印到输出窗口：

```
C#:
foreach (Command cmd in
_applicationObject.Commands)
{
object[] cmdBindings =
cmd.Bindings as object[];
if (cmdBindings.Length > 0)
{
string BindingStr =
string.Join(", ", cmdBindings);
outPane.OutputString(
"Command: " + cmd.Name +
```





" , Shortcut: " + bindingStr +
"\n");
}
}
handled = true;

```vb
For Each cmd As Command In _applicationObject.Commands
Dim cmdBindings As Object() =
CType(cmd.Bindings, Object())
If cmdBindings.Length > 0 Then
Dim bindingStr As String =
String.Join("", cmdBindings)
outPane.OutputString(
"Command: " & cmd.Name &
" Shortcut: " & bindingStr &
Environment.NewLine)
End If
Next
handled = True
```

请注意，我们将 handled 设置为 true，以让 VS 知道代码已识别并处理了该命令。除了让用户执行该加载项之外，你还需要确保用户使用该加载项的体验是合理的，并且命令能正确显示其状态，如下一节所述。

### 使用 QueryStatus 设置状态

当 VS 正在处理你的加载项时，它会调用 IDTCommandTarget 的 QueryStatus 方法，以确保正确显示该命令。清单 13-4 显示了 QueryStatus 的默认实现。

### 清单 13-4 QueryStatus 方法

```csharp
public void QueryStatus(
string commandName,
vsCommandStatusTextWanted neededText,
ref vsCommandStatus status,
ref object commandText)
{
if(neededText ==
vsCommandStatusTextWanted
.vsCommandStatusTextWantedNone)
{
if(commandName ==
"KeystrokeFinder.Connect.KeystrokeFinder")
{
status = (vsCommandStatus)
(vsCommandStatus.vsCommandStatusSupported|
vsCommandStatus.vsCommandStatusEnabled);
return;
}
}
}
```

```vb
Public Sub QueryStatus(
ByVal commandName As String,
ByVal neededText As vsCommandStatusTextWanted,
ByRef status As vsCommandStatus,
ByRef commandText As Object) Implements IDTCommandTarget.QueryStatus
If neededText =
vsCommandStatusTextWanted.vsCommandStatusTextWantedNone Then
If commandName =
"KeystrokeFinderVB.Connect.KeystrokeFinderVB" Then
status = (vsCommandStatus.vsCommandStatusEnabled +
CType(vsCommandStatus.vsCommandStatusSupported,
vsCommandStatus))
Else
status = vsCommandStatus.vsCommandStatusUnsupported
End If
End If
End Sub
```

清单 13-4 中的 QueryStatus 方法会检查 commandName，以确保它正在处理正确的加载项。在此过程中，它会将 status 参数设置为 vsCommandStatus 枚举中的值的组合。在清单 13-4 中，状态为受支持和已启用。这演示了如何创建加载项。接下来，你将学习如何部署加载项。

### 部署加载项

部署加载项涉及两个文件：*.AddIn 文件和 *.dll 文件。*.AddIn 文件包含加载项的注册信息，而 *.dll 是包含加载项的类库输出程序集。

你可以通过将 *.AddIn 文件复制到 VS 识别的文件夹中来部署该文件。VS 识别一组指定的文件夹，但你可以添加自己的文件夹位置。要查看 VS 设置，请选择“工具 | 选项 | 环境 | 加载项/宏安全性”。你将看到类似于图 13-8 的窗口。加载项/宏安全性窗口还包含一些选项，允许你确定宏是否可以运行、是否可以加载任何加载项，或者是否允许加载项通过 Internet 加载。

![](img/57f8685d8b653269d84a489497e4dd61_420_0.png)

### 图 13-8 加载项/宏安全性窗口

除了 *.AddIn 文件之外，你还需要确定加载项类库文件 (*.dll) 的位置。默认情况下，加载项项目向导假设 *.dll 文件部署在与 *.AddIn 文件相同的位置。清单 13-5 显示了 *.AddIn 文件的内容。*.dll 文件的位置在 `Assembly` 元素中指定，可以是文件系统路径或 URL。

### 清单 13-5 *.AddIn 文件的内容

```xml
<?xml version="1.0" encoding="UTF-16" standalone="no"?>
<Extensibility xmlns="http://schemas.microsoft.com/AutomationExtensibility">
<HostApplication>
<Name>Microsoft Visual Studio</Name>
<Version>10.0</Version>
</HostApplication>
<Addin>
<FriendlyName>Keystroke Finder</FriendlyName>
<Description>
Displays a List of VS Shortcut Keystrokes.
</Description>
<AboutBoxDetails>
Creating an Add...
</AboutBoxDetails>
<AboutIconData>
</AboutIconData>
<Assembly>KeystrokeFinder.dll</Assembly>
<FullClassName>
KeystrokeFinder.Connect
</FullClassName>
<LoadBehavior>1</LoadBehavior>
<CommandPreload>1</CommandPreload>
<CommandLineSafe>0</CommandLineSafe>
</Addin>
</Extensibility>
```

处理加载项的另一种方式是通过加载项管理器，你可以通过选择“工具 | 加载项管理器”来打开它。图 13-9 显示了列表中包含 KeystrokeFinder 加载项的加载项管理器。选中“可用加载项”会立即加载或卸载加载项，选中“启动”指示加载项是否会在 VS 启动时加载，选中“命令行”会在用户通过命令行运行 VS (devenv.exe) 时加载加载项。

![](img/57f8685d8b653269d84a489497e4dd61_422_0.png)

### 图 13-9 加载项管理器

加载项部署并加载后，用户可以通过选择“工具 | KeystrokeFinder”来运行该加载项。加载项运行时，输出窗口将包含命令和快捷键的列表。要查看结果，应在运行加载项之前打开输出窗口，按 CTRL-W,O。

现在你已了解如何创建和部署加载项，但还需要一些指导来帮助你创建自己的加载项。下一节提供了该指导。

### 下一步

如前几节所示，应用程序对象是开始进行加载项开发的核心。每当你需要查找某项内容时，请使用应用程序对象引用，按键盘上的句点键，Intellisense 将显示命令和窗口等属性。

查看应用程序对象属性时，请打开 VS 文档，了解每个属性的含义以及其工作原理的示例代码。

有时没有示例，文档也不够清晰。在这种情况下，你可能需要进行一些调查。用于进行此调查的工具包括调试器的断点和即时窗口。在加载项方法之一中设置断点并检查对象的值。要了解该对象内部包含的内容，请打开即时窗口；键入对象名称；然后按回车键，让 Intellisense 帮助你查找感兴趣的属性。

偶尔，你会遇到是集合的属性。在这种情况下，可以在要通过其访问集合的加载项方法中编写代码，添加 foreach (VB 中为 For Each) 循环，并将集合的值打印到输出窗口。

### 摘要

本章的每一节都引导你完成编写加载项所需的步骤。你了解了如何启动加载项项目，这与其他项目类似，只是创建加载项的向导更为详尽。一旦了解了创建的项目项，你就了解了加载项本身的内容、实现的接口以及加载项项目向导生成的框架代码。本章展示了如何向加载项添加代码，以搜索所有 VS 命令及其相关快捷键。此过程演示了如何通过代码访问 VS 中的任何内容。你学习了如何部署和管理加载项，最后还提供了关于创建自己加载项的前进建议。

这是本书的最后一章，但只是你使用 Microsoft Visual Studio 2010 进行软件开发经历的开始。我由衷感谢你阅读我的书，并希望它能助你取得更高的技能和成功。

> —Joe Mayo

# 第 V 部分

# 附录

## 附录 A

### XML 简介

可扩展标记语言 (XML) 是一种用于指定文档的开放标准跨平台方式。最初，XML 用于表示数据，但其用途已扩展到包括用户界面技术甚至可执行逻辑。虽然 XML 有许多实际用途，但本书主要关注解释 XML 如何用于 ASP.NET、Silverlight 和 Windows Presentation Foundation (WPF)，所有这些都在本书的章节中讨论。在这些场景中，都在使用某种 XML 专用化来构建用户界面。在 ASP.NET 中，你使用 XML 来表示 HTML (XHTML)。Silverlight 和 WPF 都使用 XML 应用程序标记语言 (XAML)，发音为“Zamel”。在学习 XHTML 或 XAML 之前，你可能需要对 XML 进行介绍或复习，这就是本附录的目的。虽然本介绍不会教你关于 XML 的所有知识，但它会提供在查看 XML 使用方式时有所帮助的基本知识。

### VS 2010 XML 编辑器

你可以在 VS 2010 中使用 XML 编辑器创建自己的 XML 文档。打开新 XML 文档有几种方法，可以在项目内或项目外打开。在项目外，选择“文件 | 新建 | 文件”，选择“XML 文件”，然后单击“确定”。保存时可以重命名文件（例如，Customer.xml）。在项目内，右键单击项目，选择“添加 | 新建项”，选择“数据”列表，选择“XML 文件”，为文档命名（例如，Customer.xml），然后单击“确定”。这将为你提供一个比记事本更好的、带有 Intellisense 支持的编辑器。清单 A-1 显示了一个包含客户数据的 XML 文档。

### 清单 A-1 XML 文档示例

```xml
<?xml version="1.0" encoding="utf-8" ?>
<customer id="7">
<name>Joe</name>
<address>123 4th St</address>
</customer>
```

如清单 A-1 所示，XML 文档是可读文本。它包含数据，该数据的含义特定于需要使用它的应用程序。以下各节将解读清单 A-1 并解释文档中各部分的含义。

### XML 前缀

清单 A-1 中文档的顶部包含一个 XML 前缀，此处为方便起见再次列出：

```xml
<?xml version="1.0" encoding="utf-8" ?>
```





前缀的常见用途是让读取文档的应用程序知道它确实是一个 XML 文档。版本是自描述的。编码很重要，因为它指定了文本的二进制格式。如果有一个应用程序将数据传递给另一个应用程序，那么两个应用程序都能读取文档并使用相同的编码非常重要。utf-8 编码是默认编码，就本书而言，也是你唯一需要关心的编码。

尖括号 < 和 > 定义了 XML 中的标记。对于文件前缀，内容位于 <? 和 ?> 字符序列之间，但如以下各节所示，大多数其他标记都不同。

### XML 元素

清单 A-1 中的 XML 元素为 customer、name 和 address。每个元素由匹配的标记对定义，遵循以下模式：

```
<elementName>value</elementName>
```

在前面的示例中，elementName 是元素的名称，value 是与该元素关联的数据。元素始终有开始标记和结束标记。你可以通过以下方式识别结束标记：它始终最终跟在开始标记之后（两者之间可能嵌套其他元素标记），并且在元素名称之前包含一个正斜杠字符。

前面示例中的值有时可以为空，意味着该元素没有值。值也可以是一个或多个元素，例如清单 A-1 中的 customer，它包含 name 和 address 元素。在清单 A-1 中，name 的值是 Joe，address 的值是 123 4th St。除了元素之外，你还可以有属性，将在下一节讨论。

### 属性

属性用单个值装饰元素，如以下示例所示：

```
<elementName attributeName="attributeValue"> elementValue </elementName>
```

请注意，属性 attributeName 位于元素的开始标记内。它包含一个等号和一个带引号的值。你可以在单个元素上拥有多个属性，它们之间将用空格分隔。请记住，属性只能有一个值，但如果你需要定义多个值，则必须使用元素。

清单 A-1 中的属性示例包括前缀中的 version 和 encoding，以及 customer 上的 id。

### 命名空间

你需要理解的 XML 的另一个重要部分是命名空间。在第 2 章中，你了解了 C# 和 VB 中的命名空间如何帮助为给定命名空间内的代码提供唯一标识。XML 中命名空间的目的类似。在清单 A-1 的情况下，有一个 customer 元素，但想想有多少不同的程序处理客户数据。一个程序中的客户定义不会与另一个程序中的客户定义相同，你需要一种方法来区分它们，这就是命名空间的用武之地。你可以在自己选择的命名空间中定义客户数据，而其他开发者则会为他们的客户定义一个唯一的命名空间。这样，如果你的程序尝试读取错误的数据，它们就永远不会混淆。清单 A-2 展示了如何使用命名空间使客户唯一。

### 提示

你可能已经注意到，清单 A-2 中的命名空间看起来像 Web 地址。然而，这只是巧合，是一种常见做法，用于增加命名空间唯一的可能性。实际上，命名空间只是一个字符串，这会让初次接触命名空间的人措手不及。例如，http://mcgraw-hill.com/vs2010bg 与 http://mcgraw-hill.com/vs2010bg/ 是不同的命名空间，因为末尾多了一个正斜杠，使其成为不同的字符串。因此，如果你犯了这个错误，那么程序可能无法将数据识别为有效格式，因为数据所在的命名空间与程序预期的不同。请记住，命名空间是一个唯一字符串，而不是 Web 地址。

### 清单 A-2 XML 命名空间示例

```
<?xml version="1.0" encoding="utf-8" ?>
<customer id="7" xmlns="http://mcgraw-hill.com/vs2010bg" xmlns:a="http://somedomain.com/addresses">
<name>Joe</name>
<a:address>123 4th St</a:address>
</customer>
```

命名空间通过在元素上放置 xmlns 属性来指定，可以带前缀，也可以不带前缀。不带前缀的 xmlns 指定了命名空间所在元素及其子元素的默认命名空间。这意味着 customer 和 name 位于 http://mcgraw-hill.com/vs2010bg 命名空间中。

命名空间也可以带有前缀，以帮助你定位它们应用的位置。在清单 A-2 中，有一个 xmlns:a，其中 a 是 http://somedomain.com/addresses 命名空间的前缀。前缀的便利之处在于它们有助于使 XML 更易读。在清单 A-2 中，address 命名空间使用 a: 前缀进行装饰，例如 <a:address>，以指示 address 属于 http://somedomain.com/addresses 命名空间。如果没有前缀，你将被迫按以下方式编写 address 元素，这更难以阅读：

```
<http://somedomain.com/addresses:address>
123 4th St
</http://somedomain.com/addresses:address>
```

我添加了换行符以提高可读性，但在实际中，读取的数据部分仅是值，而不是周围的空白（例如换行符）。

### XML 菜单

在 VS 中打开 XML 文档时，你会看到 XML 菜单出现，其中包含运行、调试和分析 XML 转换（XSLT）文档以及使用架构的选项。XSLT 由运行中的程序或实用程序使用，用于将 XML 文档从一种形式更改为另一种形式。XML 架构是描述另一个 XML 文档允许格式的 XML 文档。XML 架构对 XML 文档就像 SQL 表定义对表所持有的数据一样。XSLT 和架构都超出了本书的范围，但现在你知道工具在哪里，以防你需要使用它们。

### 配置 XML 选项

选择“工具”|“选项”将打开 VS 选项窗口。从选项窗口，你可以选择“文本编辑器”XML 并配置与编写 XML 文档相关的许多选项，例如打开行号或指定标记格式。

### 摘要

你现在应该了解了在 VS 中使用 XML 的基础知识。你学习了如何创建 XML 文档，以及前缀、元素、属性和命名空间是什么。你还学习了如何找到 XML 选项以自定义 XML 文档编辑体验。XML 是 XAML 和 XHTML 的基础，将在后续附录中介绍。这应该能让你熟悉本书各章中呈现的 XML。

## 附录 B

### XAML 简介

XAML 应用程序标记语言（XAML），发音为“Zamel”，是一种用于构建用户界面的基于 XML 的语言。你会发现 XAML 既用于 Windows Presentation Foundation（WPF）应用程序，也用于 Silverlight 应用程序。WPF 用于桌面应用程序开发，而 Silverlight 用于 Web 开发。WPF 和 Silverlight 通过使用 XAML 进行编程有许多共同之处。因此，本附录介绍了 XAML，并向你展示了如何执行布局，这些布局对 WPF 和 Silverlight 都是通用的。在阅读 WPF 和 Silverlight 章节之前，本附录可能会很有用，以便你充分了解每种技术特有的内容。为简单起见，我将使用 WPF 应用程序来演示概念，但你学到的内容将适用于 WPF 和 Silverlight。在阅读本附录之前，你可能需要阅读或复习附录 A 以了解 XML 简介，这将让你熟悉基本的 XML 语法。

### 启动 WPF 项目

由于你正在阅读一本关于 VS 的书，你自然希望在 VS IDE 中体验 XAML。如前所述，我们将使用 WPF 应用程序项目来描述 XAML，因为它的文件更少，比 Silverlight 应用程序更简单。要创建 WPF 应用程序项目，请选择“文件”|“新建”|“项目”，并在新建项目窗口中选择 WPF 应用程序。为应用程序起个你喜欢的名称，然后单击“确定”。你将看到一个新项目，其中 Window1.xaml 文件在 VS 中打开，内容类似于清单 B-1。

### 清单 B-1 新的 XAML 文件

```
<Window x:Class="WpfApplication1.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="350" Width="525">
    <Grid>
    </Grid>
</Window>
```

在 VS 中，Window1.xaml 的默认布局是工作窗口上半部分为可视化设计器，下半部分为 XAML。你可以通过抓住 XAML 部分的顶部边缘并将其拖到屏幕顶部来查看完整的 XAML 文档，这样你就只能看到 XAML 编辑器了。关于清单 B-1，你首先应该注意的一点是



之所以如此，是因为它是一个带有元素、属性和命名空间的 XAML 文档。你看到的每一项都有特殊含义，这将在后面的章节中讨论。

### 元素即类

要使 XAML 作为代码有意义，元素必须与类相关联。清单 B-1 中的 Window 元素与名为 WpfApplication1.MainWindow 的类相关联，由 x:Class 属性指定。x 前缀是 http://schemas.microsoft.com/winfx/2006/xaml 命名空间的别名，Class 属性在该命名空间中定义。通过将元素映射到类，你允许 VS 将 XAML 编译为可运行的代码。请注意，默认命名空间是 http://schemas.microsoft.com/winfx/2006/xaml/presentation，它定义了没有前缀的每个元素将如何编译为代码。这里需要意识到的重要事实是，编写 XAML 时，你正在创建一个文档，该文档将在编译时被翻译为可执行代码。

### 属性即属性

Title、Height 和 Width 是清单 B-1 中 Window 元素的属性。当 VS 编译 XAML 时，元素的每个属性都将被翻译为元素所翻译到的类的属性。更具体地说，WpfApplication1.MainWindow 类将具有 Title、Height 和 Width 属性。每个属性都将设置为分配给其对应属性的值。

### 执行 XAML 文档

请记住，这不是 WPF 教程，重点在于理解 XAML 的工作原理。尽管如此，了解 XAML 编译和执行时会发生什么仍然很有启发性。按 F5 或单击工具栏上的“开始调试”按钮来运行此程序。你将看到一个类似于图 B-1 的窗口。

### 图 B-1 执行 XAML

![](img/57f8685d8b653269d84a489497e4dd61_435_0.png)

图 B-1 展示了 Window 元素的执行方式，创建了一个带有普通标题栏、最小化和关闭按钮以及边框的应用程序窗口。你还可以看到应用 Window 元素属性的结果，其中 MainWindow 出现在标题栏上，尺寸由 Height 和 Width 设置。

这说明了 XAML 的强大之处，你可以在不编写一行 C# 或 VB 代码的情况下产生复杂的结果。当然，所有 XAML 都会被翻译为代码，但 XAML 的声明性特性让你可以说明你想要什么，而无需指定如何实现。XAML 使你免于编写大量代码来产生等效结果。实际运行的代码是为你生成的。

### 属性元素

你已经看到属性如何翻译为属性。除了属性之外，XAML 还有属性元素，它们是子元素，其中一个或多个其他元素被分配给一个属性。属性元素的一个示例是 Button 的 Content 属性。Button 是 WPF 和 Silverlight 中的一个类，用户可以单击它在程序中产生某些操作。Button 的 Content 属性决定用户看到什么。为了描述属性特性和属性元素之间的区别，我将使用 Button 类的 Content 属性向你展示两者的示例。清单 B-2 显示了一个 Content 设置为属性的 Button。

```xml
<Window x:Class="WpfApplication1.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="350" Width="525">
    <Button Content="Click Me" />
</Window>
```

### 图 B-2 Content 属性设置为文本的 Button

![](img/57f8685d8b653269d84a489497e4dd61_436_0.png)

在清单 B-2 中，你可以看到 Window 包含一个 Button 元素，其 Content 属性包含文本。图 B-2 显示了运行时的效果。

XAML 的一个强大功能是属性元素，它允许你添加将分配给类属性的复杂标记。对于 Button，我们将 Content 属性作为 XAML 中的属性元素来增强，以展示如何添加文本以外的内容。以下标记是清单 B-2 中的 Button，增强为包含图像而不是文本。为了可读性，我为 Source 属性的值添加了换行符：

```xml
<Button>
    <Button.Content>
        <Image Source=
            "C:\Users\Public\Pictures\Sample Pictures\Penguins.jpg" />
    </Button.Content>
</Button>
```

与设置 Content 属性不同，前面的示例使用属性元素语法，其中子元素命名为 <parentElementName.attributeName>。前面代码中显示的属性元素语法的好处是，Content 属性现在将设置为图像。使用属性语法时，你仅限于文本，但使用属性元素语法，你可以将任何内容放入按钮中。当然，与我对图像所做的不同，你会想要运用常识，只添加对应用程序有意义的内容。图 B-3 显示了带有图像的新按钮。

### 图 B-3 Content 属性元素设置为图像的 Button

![](img/57f8685d8b653269d84a489497e4dd61_437_0.png)

**提示**
VS 通过允许你将光标放在开始标记和结束标记之间、按 ENTER 以及缩进开始和结束标记之间新行上的光标起始位置，来提供 XAML 编辑器支持。从那时起，你可以键入 < 并开始使用 IntelliSense 来选择你需要使用属性元素语法实现的元素和属性。

### 标记扩展

XAML 中的另一个可扩展点是标记扩展，它允许你将属性设置为引用另一个值。标记扩展的常见用途包括数据绑定和资源使用。数据绑定是将数据与用户界面控件关联的做法。例如，如果你需要在屏幕上显示客户记录，你会将客户对象的每个属性绑定到屏幕的各个部分，例如将客户名称绑定到屏幕上的 TextBox。你将在本书的 WPF 和 Silverlight 章节（第 8 章和第 10 章）中看到数据绑定的示例。现在，重要的是要专注于了解什么是标记扩展，你将看到一个将资源应用于元素的示例。

资源是一种可由多个控件使用的对象或值。例如，你可以在一个位置定义屏幕上按钮的特殊颜色，然后使用标记扩展将所有这些按钮指向同一资源。这样，你可以在一个位置更改颜色资源，所有引用该颜色资源的按钮都会自动更改。清单 B-3 定义了特定颜色的画笔资源，并展示了如何使用标记扩展从多个按钮引用该画笔。

### 清单 B-3 用于使用资源的标记扩展

```xml
<Window x:Class="WpfApplication1.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="350" Width="525">
  <Window.Resources>
    <SolidColorBrush x:Key="ButtonBrush" Color="Yellow" />
  </Window.Resources>
  <StackPanel>
    <Button Background="{StaticResource ResourceKey=ButtonBrush}"
        Content="Button One" />
    <Button Background="{StaticResource ResourceKey=ButtonBrush}"
        Content="Button Two" />
  </StackPanel>
</Window>
```

清单 B-3 中的 Window.Resources 元素是 Window 的属性元素。它包含一个 Color 设置为 Yellow 的 SolidColorBrush。WPF 和 Silverlight 中的所有内容都是使用画笔绘制的，画笔定义颜色、渐变、图像、媒体或图案。在此示例中，我们将保持简单，使用单一颜色，这正是 SolidColorBrush 擅长的。这里的重点不是画笔是什么，而是画笔是一个资源，它将帮助演示如何使用标记扩展来访问该资源。为每个资源分配一个键很重要，因为资源标记扩展使用该键来标识资源。

你可以看到清单 B-3 中 Button 元素的 Background 属性分配了标记扩展。标记扩展由花括号包围。花括号内是扩展类型和与扩展关联的属性。在清单 B-3 中，扩展类型是 StaticResource，它允许你引用资源。StaticResource 扩展的 ResourceKey 属性指定要使用的特定资源。值 ButtonBrush 与 SolidColorBrush 资源的键匹配。因此，Button 元素的 Background 属性的值是一个 StaticResource，用于颜色设置为 Yellow 的 SolidColorBrush。这实际上意味着按钮将具有黄色背景。

要了解使用资源的价值，请考虑如果你直接将每个按钮的 Background 属性设置为 Yellow 而不是使用



![](img/57f8685d8b653269d84a489497e4dd61_439_0.png)

图 B-4 两个按钮通过标记扩展使用同一资源

StaticResource 标记扩展。此外，请考虑如果您想更改所有按钮的背景颜色，需要做多少工作，这将导致重新编码每个单独的按钮。但是，使用 StaticResource 标记扩展，您可以更改 SolidColorBrush 资源中的颜色，所有按钮的 Background 都将在无需任何额外工作的情况下更改。图 B-4 显示了每个按钮。虽然您无法在这本书的灰度中分辨出背景颜色，但我保证它们是黄色。

### 摘要

本附录向您介绍了 XAML，它是用于为 WPF 和 Silverlight 构建用户界面的 XML 文档类型。您了解到元素映射到类，属性映射到类属性。您还学习了如何指定属性元素，以获得比仅使用属性更多的控制。最后，您了解了标记扩展的语法，以及 StaticResource 标记扩展如何允许您引用资源。您现在已准备好阅读本书中大量使用 XAML 构建用户界面的 WPF 和 Silverlight 章节。

## 索引

### 符号

- <>（尖括号），405
- { }（花括号），40, 57, 160
- ?（问号），162
- /（正斜杠），53
- *整数*，62
- / & 运算符，62
- + 运算符，62

### A

- 访问器，84, 86
- 添加引用窗口，122-123
- 加载项项目向导，372-383, 398
- 加载项，371-400
- 向其添加功能，383-397
- 创建，372-383
- 部署，397-399
- 常规信息，372, 399-400
- 分析菜单，15
- 尖括号，405
- 匿名类型，198-199, 206
- API（应用程序编程接口），5
- 应用程序图标，120
- 应用程序编程接口（API），5
- 应用程序
  - 构件，116, 117, 136
  - 使用 ASP.NET MVC 构建，262-264
  - Click-Once，120
  - COM，121, 124, 134
  - 组件，129-135
  - Composite_Server 应用程序
    - 包含数据库，253
  - Java，300-301
  - Microsoft Office，124
  - OOB，294-296
  - 在线帮助，734
  - Silverlight，285-298
  - 状态，160-166
  - Web，152-153
  - Windows 服务，33
  - WPF，另见 Windows
- 架构，15
- 参数，75-78, 153
- args，62-63, 107-108
- 构件，116, 117, 136
- ASP.NET
  - 部署 Web 服务，315, 317, 325-326, 336
  - 描述，250
- ASP.NET MVC，249-284
  - 构建应用程序，264-284
  - 创建控制器，254-256, 268-269
  - 创建模型，254
  - 显示视图，256-261
  - 管理路由，262-264
  - ASP.NET MVC（续）
    - MVC 对象，250-254, 270-276
    - 概述，250-251
    - 启动 ASP.NET MVC 项目，251-254
- ASP.NET MVC 项目向导，261
- ASP.NET 项目，33
- 程序集，114, 119, 122-129
  - 程序集信息对话框，118, 121-122
  - 引用，118, 119
  - 程序集引用，122-129
- 关联，201
- 身份验证，184, 319, 322
- 自动属性，85-86
- Auto 窗口，160-161, 162

### B

- 支持字段，85, 86
- 绑定，234-247
- 书签，44-45
- 花括号 { }，40-57, 160
- 分支语句，57-61
- 断点，155-157
  - 条件断点，172
  - 创建，156-157
  - 删除，157-158
  - 管理，158
  - 概述，155
  - 使用，171-173
- 错误，167-179。另见 调试
- 生成事件宏，134
- 生成顺序，131-132

### C

- C# 编译器，133, 135
- C# 语言
  - 大小写敏感，40, 53
  - 代码编辑器选项，46-47
  - 注意事项，13
  - 随 Visual Studio 包含，36
  - 语言特性
    - IntelliSense，50-51
    - 流行度，36
    - 基本类型，53
    - 与 VB 语言相比，13, 36, 115-116
- C++ 语言，31, 36, 154, 373
- C# 项目，31, 33, 115-116, 150, 151。另见 项目
- 调用层次结构功能，148-150
- 调用点，148-150, 163
- 调用堆栈窗口，163
- 画布布局，225-226
- 类
  - 子类，70-71
  - 创建，68-72
  - 为接口创建，98-101
  - 自定义定义，68-70
  - 调试与，148
  - 查找，44
  - 继承，70-72
  - 从中继承对象，69
  - 父类，70, 71
  - Program，41-42
  - 代码片段，71-72
  - 语法，68-70
  - WCF，308-314
- 清理
  - 事件处理程序，130-131
- 单击事件，228-234, 246
- Click-Once 应用程序，120
- CLR（公共语言运行库），154
- 代码。另见 编程语言；程序
  - 自动生成，4-5
  - 断点。另见 断点
  - 调用层次结构功能，148-150
  - 调用点，148-150, 163
  - 在类库中，126-129
  - 调试。另见 调试
  - 使用类设计器生成，138-141
  - 层次结构，144-145
  - IntelliTrace，165-166
  - 用于接口，101-106
  - 托管，154
  - 在 McGraw-Hill 网站上，103
  - 转到源代码功能，164-165
  - 重构，149
  - 骨架代码，4-5, 39-43
  - 代码片段。另见 代码片段
  - 逐行执行，158-159
  - 非托管，154
  - 不安全，153, 154
  - 在类库中使用，126-129
  - 使用类设计器可视化，137-138
- 代码编辑器。另见 VS 代码编辑器
- 代码库。另见 类库
- 代码隐藏文件，228-234
- 编码，49-66。另见 特定语言
  - 分支语句，57-61
  - 类。另见 类
  - 调试。另见 调试
  - 事件。另见 事件
  - 表达式。另见 表达式
  - IntelliSense。另见 IntelliSense
  - 方法。另见 方法
  - 基本类型，52-54
  - 运行程序，51-52
  - 语句。另见 语句
  - 工具，148-150
  - VS 功能，4-5
  - Web 服务调用，329-336
- 集合
  - 缺点，110
  - 泛型，107-110
  - 对象，194-197
  - 与数组相比，62-63
- 颜色方案，25
- COM（组件对象模型）应用程序，121, 124
- COM 1.0，134
- COM Interop，133, 134
- COM 对象，124
- ComboBox 控件，241-243
- 命令行参数，153
- 公共语言运行库 (CLR)，154
- 常量，150
- 编译器
  - 程序集引用，123
  - C#，133, 135
  - 条件编译，4, 86, 96
  - 条件编译，123, 134, 204, 344
  - 优化，150, 152
  - 设置，133-135
  - VB，134-135
- 编译应用程序，129-135
- 组件对象模型。另见 COM
- 组件图，133
- 计算表达式，54
- 计算断点，172
- Connect 类，378-383
- 控制台应用程序，37-38
  - 控制台应用程序，115-116
  - 调试，144-179
  - 描述，32, 36
  - 骨架代码，39-43
- 上下文敏感，16
- Control.IButtons。另见 特定控件
- 控件
  - Silverlight 特定控件，290-293
  - WPF，226-234
- .cs 扩展名，69
- CSS（层叠样式表），252, 344
- 自定义类型，52
- Customer 类，167
- CustomerRepository 类，168-171

### D

- 数据，181-214。另见 数据库
  - 添加到表，186-187
  - 绑定，234-247
  - 脏数据，173
  - 在网格中显示，244-247
  - 使用 LINQ to SQL 的层次结构，200-214
  - 使用 LINQ 查询，194-214
  - 读取/保存，243-244
- 数据模型，200-201
- 数据源，242-244, 247
- 数据库图，190-192
- 数据库项目，34
- 数据库，182-194。另见 数据
  - 身份验证，184
  - 连接字符串，183-184
  - 创建，183-185
  - 与应用程序一起包含，253
  - 服务器资源管理器，182-193
  - 设置，193-194
  - 存储过程，192-193
- DataContext 类，204
- DataGrid 选项，244-247
- Debug 类，133-134
- DEBUG 编译常量，133-134, 150
- 调试配置，150, 153
- 调试模式
  - 配置，150-155
  - 在其中运行程序，156, 171
  - 在其中启动程序，156, 171
  - 调试输出文件夹，151, 152
- 调试属性，152-155
- 调试器
  - 应用程序状态，160-166
  - 调用层次结构功能，148-150
  - 调用堆栈，163
  - 配置调试模式，150-155
  - 调试，51
  - 事件，171-174, 151-152, 162
  - 查找错误，171-174
  - 修复错误，174-175
  - 历史记录，166
  - null 引用异常，175-179
  - 属性，150-155
  - 在状态机上，153-154
  - 运行应用程序，152-153





- 调试（续）
- 带调试运行程序，52
- 不带调试运行程序，51
- 带有bug的示例程序，167–179
- 在Debug模式下启动程序，156, 171
- 存储过程，154
- VS调试器，166–179
- vshost文件，151–152
- 监视窗口，152–153
- Web，90–94。另请参阅 events
- Delphi语言，5
- 依赖项，131–133
- 开发时代码工具，148–150
- 诊断事件，165–166
- 目录
  - 创建目录，116
  - 名称，317
  - 物理，328
  - 虚拟，315
- 脏数据，173
- dll导出，119, 124
- do循环，65–66
- 停靠窗口，18–19
- DockPanel布局，223–224
- 文档，11
- 动态数据项目，33

- 控件，278
- null引用异常，93, 175–179
- 与警告相比
- 事件处理程序，91, 95–96, 228–234
- event关键字，93
- EventHandler类，94–95
- 事件，91–93。另请参阅 delegates
  - 单击，228–234, 246
  - CommandName属性，95–96
  - 描述，90, 91
  - 诊断，165–166
  - 示例，91–93
  - 处理，228–234
  - null，91
  - 使用，92–93, 95
- .exe扩展名，119
- Exec方法，391–395
- 导出模板向导，346
- 表达式
  - 装箱，57–59
  - 注意事项，49
  - 描述，54
  - 调试期间求值，151–152, 162
  - 执行计算，54
  - 项目类型，4–4
  - 查看，163–164
- 可扩展标记语言。另请参阅 XML

### E

- 编辑菜单，14
- 元素
  - 访问，110
  - 在数组中，107–108
  - 作为类，411
  - 在泛型列表中，109–110
  - 属性，412–414
- else语句，40–41
- else语句，58–59
- 启用托管代码选项，154
- 无限循环，157
- 枚举，55–57
- 环境
  - IDE，4, 13
  - 宏，134, 342, 360–370
  - 代码片段。另请参阅 snippets
  - 模板。另请参阅 templates
- 环境设置
  - 配置，13
  - 默认，11–12, 13, 28–30, 31
  - 导出，23–24
  - 导入，24–28
  - 修改，13, 22–30
  - 重置，28–30
- 错误。另请参阅 warnings
  - 编译器，123, 134, 204, 344
  - 注意事项，134

### F

- F#语言，31, 36
- false/true条件，55, 57, 62
- 字段
  - 后备，85, 86
  - 一致性，81, 83
  - 声明，81–83
  - 描述，69, 81
  - 示例，68, 69
  - 使用，81–83
  - 与属性相比，83
- 文件锁，154
- 文件菜单，14
- 文件属性窗口，122
- 文件传输协议(FTP)，315, 317, 319
- 文件
  - 代码隐藏，228–234
  - 编译，131
  - .dll，124
  - 隐藏，117–118
  - 日志，7, 166
  - .pdb，151
  - 项目，116–121
  - .vshost，151–152
  - XML，134
- 浮动窗口，19–20

- 文件夹
  - 层次结构，116–118
  - 项目，116–118
  - 代码片段，358–359
  - 解决方案，116–118
- for循环，61–64
- 外键，187–192
- FTP(文件传输协议)，5, 315, 317, 319

- 集成开发环境(IDE)，4, 13
- IntelliSense
  - C#选项，50–51
  - 先使用模式，47
  - 描述，5
  - 节省按键，49–51
  - 代码片段完成列表，47, 49, 50
  - 智能标记，47, 49
  - 在模式之间切换，47
  - 使用，49–51
  - 编写表达式，163

### G

- GAC(全局程序集缓存)，122–123
- 泛型集合，107–110
- 泛型列表，109–110
- get访问器，84, 86
- 全局程序集缓存(GAC)，122–123
- Globals.aspx文件，253
- 全局唯一标识符(GUID)，121
- goto语句，204
- Grid布局，220–222
- GUI(图形用户界面)，95
- GUI(图形用户界面)，95
- GUID(全局唯一标识符)，121

- IntelliTrace窗口，165–166
- 接口代码片段，106–110
- 接口代码片段，106–110
  - 创建，97
  - 为其创建类，98–101
  - 修改，97
  - 概述，96
- WCF，305–308, 377–383, 389
- WCF，305–308, 377–383, 389
- Internet Information Server(IIS)，314–326
- 项目项模板，347–353
- 项目项。另请参阅 project items

### H

- 帮助菜单，15
- 隐藏文件，117–118
- HTML(超文本标记语言)
  - 代码缩进，256
  - 注释，272–273
  - 代码高亮，272–273, 278
  - 查看代码，256–261
  - XHTML，404

### J

- Java应用程序，300–301
- JavaScript，253, 257, 272, 288
- 连接，205–209

### I

- .ico扩展名，120
- 图标设置，118, 120
- 图标，16–17, 120, 236, 295
- IDE(集成开发环境)，4, 13
- if代码片段，58–60
- if...else代码片段，57–59
- IIS(Internet Information Server)，314–326
- 即时if运算符，55
- 即时窗口，162
- 阻抗失配，201
- 隐式类型局部变量
- 导入和导出设置向导，22–32, 45
- Imports指令，129
- 指示器边距，44
- 继承，70–72
- 实例方法，74–75
- 实例属性，129, 148
- int类型，78, 80, 81
- Integer关键字，54

### K

- 键盘快捷键，15, 44, 47
- 关键字，47

### L

- 语言集成查询。另请参阅 LINQ
- 语言
  - C#，另请参阅 C#语言
  - C++，31, 36, 154, 373
  - Delphi，5
  - F#，31, 36
  - HTML。另请参阅 HTML
  - 随VS 2010附带，36
  - Visual Basic。另请参阅 VB
  - WSDL，301
  - XML。另请参阅 XAML
  - XML。另请参阅 XML
- 类库。另请参阅 class libraries
- 程序集文件。另请参阅 assemblies
- 许可条款，7–8
- LINQ(语言集成查询)，186, 194–214

- LINQ投影，198–199
- LINQ to SQL，200–214
  - 创建项，205
  - 数据绑定，212–214
  - 插入数据，210–211
  - 多个表，205–210
  - 概述，200
  - 查询，203–210
  - 设置，200–201
  - 测试，201–212
  - WPF应用程序，246–247
- LINQ to SQL设计器，200–203
- LINQ to SQL向导，200, 205
- ListBox控件，241–243
- 列表，泛型，108–110
- 字面量，109–110
- 局部变量窗口，160–161, 162
- 日志文件，7, 166
- 循环
  - 无限，64
  - for，61–64
  - while，64–65

### M

- 宏编辑器，365–370, 374, 380
- 宏资源管理器，364–365
- 宏，134, 342, 360–370
- Main方法，40–41, 49, 120
- 清单，120–121
- 清单设置，118, 120–121
- 母版页，114–116
- MasterPages，257–260, 270, 273
- 数学运算符，54
- McGraw-Hill网站，103
- 成员定位器，44
- 内存窗口，173
- 方法，14–15
- 方法结果，78–80
- 方法，72–80。另请参阅 specific methods
  - 添加参数，75–78
  - 调用，72–73
  - 声明，72–75
  - 委托。另请参阅 delegates
  - 事件。另请参阅 events
  - 实例，74–75
  - 命名，40–41, 231
  - 概述，72
  - 参数，74
  - 公共，74
  - 返回值，78–80
  - 共享，74
  - 代码片段，80
  - 静态，41, 74
  - 使用，72–75
- Microsoft Developer Network(MSDN)，6, 326

- Microsoft Office应用程序，124
- Microsoft Office项目，34
- 模型-视图-控制器。另请参阅 ASP.NET MVC
- MSDN(Microsoft Developer Network)，6, 326
- MVC对象，250–254, 270–276。另请参阅 ASP.NET MVC

### N

- 命名空间代码片段，47–48
- 命名空间
  - 程序集引用和，122
  - 默认，116, 119, 328, 406
  - 概述，42–43
  - 根，119
  - 解决方案，119
  - VB，43
  - XML，406–407
- 命名约定，40–43, 116, 231
- .NET程序集引用，123–124
- .NET CLR。另请参阅 CLR
- .NET Framework，8, 90, 119, 124, 320
- .NET Framework类库，13
- .NET类型，53–54
- 新建项目窗口，37, 115–116
- 新建项目向导，39, 253
- null事件，95
- null引用异常，93, 175–179
- null值，176–179

### O

- 对象集合，194–197
- 对象
  - COM，124
  - 创建，139
  - 调试和，148
  - 从类继承，69
  - MVC，250–254, 270–276
- Office应用程序，124
- Office项目类型，124
- Office项目，34
- OnConnect方法，384–391
- OOB(脱机)功能，294–297
- 操作系统。另请参阅 specific Windows systems
- 运算符
  - 即时if，55
  - 数学，54
  - 三元，55, 57
- 优化，131
- 选项菜单，15
- 选项窗口，45, 46, 154–155
- 其他窗口菜单项，14
- 脱机(OOB)功能，294–297
- 输出类型，119–120
- 输出类型设置，118, 119–120





### P

- 参数, 75–78
- 父类, 70
- 父/子关系, 187–192, 206
- pdb 文件, 151
- 固定到源功能, 164–165
- 主键, 166–189, 191, 201
- 主键, 52–54
- private 修饰符, 83
- private 变量, 85
- 产品密钥, 81
- Program 类, 41–42, 44, 137
- Program.cs, languages。另请参阅 languages
- C#。另见 C# 语言
- C++, 31, 36, 154, 373
- Delphi, 5
- F#, 31, 36
- 包含, 36
- Visual Studio 2010, 36
- 项目。另请参阅 VB
- 调试, 52, 156, 171
- 暂停执行, 157
- 运行, 51–52
- 项目类型, 21, 86–116
- 项目属性窗口, 118–122
- 投影, 198–199
- 项目。另请参阅 解决方案
- 添加到解决方案, 117–118
- 与解决方案, 107, 136
- ASP.NET MVC。另见 ASP.NET MVC
- “精简版”, 36–39
- 生成顺序, 131–132
- 生成/重新生成, 129–130
- C#, 31, 33, 115–116, 150, 151
- C# 与 VB, 115–116
- 类库项目, 137–138
- 类库, 119, 124, 125–129
- 清理, 130–131
- 编译器设置, 133–135
- 控制台。另见 控制台应用程序
- 控制台应用程序, 115–116
- 数据库, 34
- 删除, 116
- 依赖项, 131–133
- 文件夹, 116–118
- 隐藏文件, 117–118
- 位置关系, 116–118
- 位置, 37
- Microsoft Office, 34
- 修改, 343–344
- 命名/重命名, 37, 115–116, 119, 126
- 使用类视图命名, 156
- 新建, 31–32
- 优化, 131
- 组织原则, 114–115
- 概述, 31–32
- 属性设置, 118–122
- 最近使用的, 116
- 引用程序集, 122–129
- 重置引用, 126
- 另存为模板, 344–346
- 搜索, 38
- SharePoint, 34
- Silverlight, 285–298
- 排序, 38
- 项目模板。另见 模板
- 类型, 30–34
- 查看可用的, 30–32
- 在类设计器中查看, 137–141
- WCF。另见 WCF
- Web, 33, 286
- Windows 项目, 32–33
- WPF。另见 WPF
- 属性
- 访问器, 84
- 自动属性, 85–86
- 调试, 150–155
- 声明, 81–86
- 默认值, 84
- 示例, 83–84
- 项目, 118–122
- 设置, 228
- 使用, 81–86
- 与字段的比较, 83
- 属性窗口, 17, 118
- 属性窗口, 118–122, 139, 227–233
- 属性元素, 412–414
- 属性代码片段, 86
- public 访问修饰符, 74

### Q

- 查询。另请参阅 LINQ to SQL
- 在多个表上, 205–210
- 对象集合, 197–197
- 存储过程, 192
- QueryStatus 方法, 395–397
- 问号 (?), 162
- 快速监视窗口, 163–164

### R

- 重构, 5
- 引用路径, 125
- 引用
- 添加到 COM 对象, 124
- 程序集, 122–129
- 类库, 125–126
- 外部 .dll 文件与引用, 124
- 重置, 126
- 发布配置, 150, 153
- 发布, 6, 11, 12
- 远程调试, 153–154
- 仓库, 265–268, 282
- 资源。引用, 414–416
- 资源选项, 121
- 根命名空间, 119
- 路由, 262–264

### S

- 作用域, 160–161
- 搜索功能, 38–158
- select 语句, 59–60
- 选定的项, 133
- 服务器控件项目, 33
- 服务器资源管理器, 182–193
- 服务引用, 326–334
- 服务发行版, 6, 11, 12
- SetFocus 方法, 74
- 共享方法, 74
- 共享模块, 41
- 共享项目, 34
- SharePoint 项目, 41
- 快捷键, 15, 44, 47
- Silverlight, 285–298, 326–336。另请参阅 XAML
- Silverlight 应用程序, 285–298
- 骨架代码
- 自动生成, 4–5
- 控制台应用程序, 39–43
- .snippet 扩展名, 354
- 代码片段。
- 类, 71–72
- 创建, 353–358
- do 循环, 65–66
- else, 58–59
- 检查, 354–356
- For Each 循环, 63–64
- for 循环, 62
- if 语句, 58–59
- 接口, 106
- 库, 358–359
- 方法, 86
- 模块, 47–48
- 概述, 47–48
- 选择列表, 47
- 属性, 87
- switch 语句, 60–61
- 使用, 47–48
- while 循环, 64–65
- 文件夹, 358–359
- 代码片段管理器, 359
- 解决方案资源管理器, 116–118
- 控制台应用程序创建, 38
- 管理生成顺序, 131–132
- 管理依赖项, 131–133
- 打开/关闭项, 21
- 概述, 16
- 使用控件, 227
- 解决方案文件夹, 116–118
- 解决方案。另请参阅 项目
- 添加项目到, 117–118
- 产出物, 116, 117, 136
- 生成, 129–130
- 清理, 130–131
- 内容, 38–39
- 描述, 38
- 文件夹, 116–118
- 层次关系, 116–118
- 命名, 115–116
- 组织原则, 114–115
- 显示, 116–117
- 排序/搜索功能, 38, 158
- 源代码。另见 代码
- 源代码控制, 16
- SQL。另见 LINQ to SQL
- StackPanel 布局, 222–223
- 开始页, 15
- 启动对象, 118, 120
- 语句
- 分支, 57–61
- 注意事项, 49
- else, 58–59
- if, 57–59
- 使用 Intelligence, 49–51
- static 关键字, 40
- 静态成员, 41, 74
- static 修饰符, 16
- 状态栏, 16
- 逐过程操作, 159
- 存储过程
- 数据库, 192–193
- 表, 154
- 在 LINQ to SQL 中, 209–210
- Sub Main 方法, 40
- switch 语句, 59–61
- switch 语句代码片段, 60–61
- 系统图标, 120
- 系统命名空间, 42, 43
- 系统要求, 6

### T

- 选项卡窗口, 20–21
- 表
- 添加数据到, 186–187
- 添加到数据库, 185–187
- 注意事项, 201, 202
- 外键, 187–192
- 多个, 187–192, 205–210
- 在其上执行查询, 205–210
- 目标框架, 119
- 目标框架设置, 118, 119
- Team Foundation Server (TFS), 15
- 团队菜单, 15
- 模板
- 创建, 343–347
- 导出, 344–346
- 实现, 342–353
- 项目项, 347–353
- 选项, 345–346, 352–353
- 概述, 342–343
- 将项目另存为, 344–346
- 三元运算符, 55, 57
- 测试菜单, 15
- TFS (Team Foundation Server), 15
- 标题栏图标, 16, 17
- 工具栏, 15
- 工具箱
- 类设计器, 138–139
- 常规信息, 16–20
- 使用控件, 227–228
- 工具菜单, 15
- Trace 类, 133–134
- TRACE 常量, 133–134, 150
- true/false 条件, 55, 57, 62
- 类型。另请参阅 特定类型
- 匿名类型, 198–199, 206
- 类, 68
- 注意事项, 41
- 转换, 52
- 描述, 68
- .NET, 53–54
- Office 项目, 124
- 基元类型, 52–54

### U

- UAC (User Account Control), 120
- 下划线 (_), 55
- 撤销按钮, 65
- Until 关键字, 65
- 用户帐户控制 (UAC), 120
- 用户界面, 120
- 用户界面, 226, 234, 251, 404
- using 指令, 43, 129

### V

- value 关键字, 84
- 值
- null, 176–179
- 从方法返回, 78–80
- 变量
- 应用程序状态, 160–166
- 描述, 52
- 局部变量, 81
- 基元类型, 52–54
- private, 85
- 在作用域内, 160–161
- 在“监视”窗口中监视, 161–162
- 使用“固定到源”监视, 164–165
- VB (Visual Basic.NET)
- 常量, 13
- 继承, 70
- 流行度, 36
- 基元类型, 53
- 与 C# 语言的比较, 13, 36, 115–116
- VB 编译器选项, 115
- .vb 扩展名, 48
- VB 命名空间, 43
- VB 项目。另请参阅 项目
- 程序集引用, 124
- 命名, 116
- 目标框架, 119
- 与 C# 项目的比较, 115–116
- VBA (Visual Basic for Applications), 34
- 视图菜单, 14
- 视图, 256–261
- 查看项目, 315
- Visual Basic for Applications。另见 VBA
- Visual Basic.NET。另见 VB
- 可视化设计器, 191, 220, 227, 228
- Visual Studio 2010。另见 VS 2010
- Visual Studio 托管进程, 154
- Visual Studio 项目。另请参阅 项目
- void 关键字, 40, 70
- VS (Visual Studio) 2010
- 外接程序。另见 外接程序
- 描述, 4
- 文档, 11
- 安装, 6–13
- 界面, 13–16
- 包含的语言, 36
- 许可证密钥, 8
- 最低要求, 7–8
- 管理窗口, 16–21
- 修改环境设置, 22–30
- 导航, 13–16
- 隐私声明, 7
- 产品密钥, 8
- 注册, 6, 11, 12
- 还原默认设置, 28–30, 31
- 启动, 13–14
- 系统要求, 6
- 版本, 6, 7
- VS 代码编辑器, 45–48
- VS 调试, 166–179
- VS 编辑器, 5
- VS 最近的项目列表, 116
- VS2010ImageLibrary 文件, 120
- .vshost 文件, 151–152





- 警告，23, 134, 169, 190。另请参阅错误
- 监视窗口，161–162
- WCF (Windows Communication Foundation)，299–338。
  - 另请参阅 Web 服务
  - 与 WCF 服务通信，326–338
  - 托管 WCF 服务，314–326
  - IIS，314–316
  - 启动 WCF，301
  - WCF 类，308–314
  - WCF 协定，302–308
  - WCF 项目，301–314
  - WCF 服务。另请参阅 Web 服务
- Web 应用程序
  - 构建控制器，254–256
  - 创建，251–254
  - 创建模型，254
  - 客户控制器，264–284
  - 默认路由，153
  - 显示数据，256–261
  - 管理路由，262–264
  - 门户样式，34
  - Web 项目，33, 286
- Web 服务描述语言 (WSDL)，301
- Web 服务
  - ASP.NET，299–338。另请参阅 WCF
  - 添加到 Web 站点，337–338
  - 与之通信，326–338
  - 在 IIS 上托管，314–326
  - 概述，300–301
  - 代理，328–333
  - 发布，336–337
- Web 服务项目，33
- Web 站点
  - 添加 Web 服务到，337–338
  - 在 IIS 上创建，315, 317–321
  - 部署 Silverlight 应用程序到，297–298
  - 部署 Web 服务应用程序到，317, 325–326, 336
- web.config 文件，253
- while 循环代码片段，64–65
- while 循环，64–65
- Win32 资源，121
- Windows
  - 7 系统，16–21
  - 7 系统，6, 34, 315–317
  - Windows 2003 系统，6
  - Windows 2008 系统，6, 34, 300, 321
  - Windows 应用程序项目，119, 120
  - Windows Communication Foundation。另请参阅 WCF
  - Windows 窗体，32–219
  - Windows 菜单，15
  - Windows Presentation Framework。另请参阅 WPF
  - Windows 项目，32–33
  - Windows 服务，33
  - Windows 版本，6
  - Windows Vista 系统，6, 34
  - Windows XP 系统，6, 34
- 向导
  - 加载项项目向导，372–383, 398
  - ASP.NET MVC 项目向导，261
  - 导出模板向导，346
  - 导入和导出设置向导，22–32, 45
  - LINQ to SQL 对象关系设计器，205
  - 新建项目向导，39, 253
  - 选项，5
- 工作区，15
- 工作目录，153
- WPF (Windows Presentation Framework)，217–407
  - 数据绑定，224–247
  - ClickOnce 应用程序，120
  - 控件，226–234
  - 布局，220–226
  - 概述，218–220
  - 启动项目，218–220, 410–411
  - 在其中使用数据，234–247
  - XAML。另请参阅 XAML
  - WrapPanel 布局，224–225
- WSDL (Web 服务描述语言)，301
### X
- XAML (XML 应用程序标记语言)，409–416
  - 特性，411
  - 注意事项，218
  - 控件，227
  - 元素，411
  - 标记扩展，414–416
  - 概述，410
  - 属性，412–414
  - Silverlight 元素，286–290
  - 启动 WPF 项目，218–220, 410–411
  - WPF 控件，228
  - XAML 文档，执行，411–412
  - xaml 扩展，227
- XHTML (用于 HTML 的 XML)，404
- XHTML (用于标记语言的 XML)
  - 简介，403–407
  - WCF 服务，300–301, 330
- XML 应用程序标记语言。另请参阅 XAML
- XML 文档文件，134
- XML 编辑器，356, 404
- XML 文件，134
- 用于 HTML 的 XML (XHTML)，404
- XML 菜单，407
- XML 序列化，134
- XML 转换 (XSLT)，407
- XSLT (XML 转换)，407

## 轻松掌握基本技能！

由 Microsoft MVP 和 Visual Studio 专家编写，这本实践指南将帮助您入门 Microsoft 最新旗舰集成开发环境 (IDE)。Microsoft® Visual Studio® 2010：初学者指南将教您如何从零开始构建应用程序，涵盖 C#、VB.NET、ASP.NET、Silverlight、Windows Presentation Foundation (WPF) 和 Windows Communication Foundation (WCF)。您还将学习如何自定义 IDE，添加与 Visual Studio 2010 集成的自有工具，以及编辑和调试应用程序。

## 专为轻松学习而设计

- 关键技能与概念—章节开头列出本章涵盖的特定技能
- 注释—与所涵盖主题相关的额外信息
- 提示—有用的提醒或替代做法
- 带注释的语法—带有描述所演示编程技术的注释的示例代码

Joe Mayo 是一名独立顾问，专注于 Microsoft .NET 技术。他是 LINQ Programming 及其他书籍的作者。Joe 也是多次 Microsoft MVP 奖项的获得者。

了解更多。做更多。MHPROFESSIONAL.COM 编程/Visual Studio 封面设计：Jeff Weeks

