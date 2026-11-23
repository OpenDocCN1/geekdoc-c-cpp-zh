

学习新技术的同时构建新软件？然而，这正是所需要的。

我们的首要使命是支持您，这位软件工程师，节省时间。本书浓缩了多年的研究和示例代码，以您可用的方式提供所需信息。我们在培训课程、杂志文章以及会议演讲中也做同样的事情。我们致力于帮助软件工程师提高生产力。在学习软件开发问题上节省的时间，可以用于满足您所支持的最终用户的特定需求（或者，也许在项目之间休息一下，充电您的身心）。

## 使用本书所需的内容

为了充分利用本书提供的内容，您需要一些东西，如以下小节所述。

### 硬件

软件开发人员历来都会使用他们能弄到手的最快、最强大的计算机系统。为 Pocket PC 和 Smartphone 等智能设备开发也不例外。要开始，我们建议您具备以下条件：

- 与 Microsoft Windows XP/Vista/Windows 7 兼容的台式机系统
- 最低 1.6 GHz CPU（推荐 2.2 GHz）
- 最低 384 MB 内存（推荐 1,024 MB）
- 最低 50 GB 硬盘（推荐 200 GB）
- 运行 Windows Mobile 的设备，例如 Windows Mobile Standard Edition 设备（Smartphone）或 Windows Mobile Professional Edition 设备（Pocket PC）

严格来说，您不需要 Windows Mobile 设备，因为可以在开发系统上运行的模拟器中运行软件。不过，您最终还是会想在真实设备上测试软件，即您预期用户使用的同一类设备。模拟器技术非常出色——事实上，远不止如此。当今的模拟器对设备上的软件环境提供了出色的模拟。但仍存在重要差异——主要在硬件及相关设备驱动程序方面——所有这些差异意味着模拟器不应是您用于软件测试的唯一设备。我们建议在真实的 Windows Mobile 硬件上测试软件——这是您预期用户拥有的各种设备的超集。

### 软件

开发工具需要 Microsoft Windows，包括 Microsoft Windows XP 之后的所有 32 位版本。Windows Vista 及 Windows Mobile 6 及更高版本支持 64 位开发系统。这意味着您需要以下操作系统之一：

- 带有 Service Pack 2 或更高版本的 Microsoft Windows XP Professional
- 带有 Service Pack 1 或更高版本的 Microsoft Windows Server 2003
- 带有 Service Pack 1 的 Microsoft Windows Vista（32 位或 64 位）
- Microsoft Windows Server 2008（64 位）；您还需要安装 Desktop Experience 功能以及 Microsoft Windows Mobile Device Center
- Microsoft Windows 7

安装好合适的操作系统后，即可使用软件开发工具。以下列表中的第一项为必需；其他项为“锦上添花”的工具：

- Microsoft Visual Studio 2008（必需）
- Windows Mobile 软件开发工具包 (SDK)；当 Microsoft 推出新的 Windows Mobile 设备时，下载新的 SDK
- .NET Compact Framework 3.5 Power Toys，用于构建 WCF 客户端所需（参见第 10 章）
- P/Invoke Wizard，可从 The Paul Yao Company 获取，用于帮助创建从 .NET Compact Framework 调用本机代码所需的声明（从 www.paulyao.com/pinvoke 下载演示版）

### .NET Compact Framework 版本

当今的 Windows Mobile 设备随附 .NET Compact Framework 版本 2。但最新版本——也是我们用于本书的版本——是版本 3.5。您应该面向哪一个？

两个因素将影响您的选择：目标受众（或目标市场）以及软件所需的功能。在本书第一版中，我们热情地建议开发者面向最新（编号最高）的版本。对于新技术，跟随最新最潮的浪潮是有道理的。在那个年代，每个人都需要下载并安装 .NET Compact Framework 才能使用它。

但情况已经改变——我们的建议也随之改变。一般来说，面向 .NET Compact Framework 版本 2.0 会更好，因为这是当今更多设备上随附的版本。因此，在其他条件相同的情况下，选择面向的版本时应保守一些。

然而，.NET Compact Framework 版本 3.5 中有许多出色的新功能。如果您需要使用语言集成查询 (LINQ)，则需要版本 3.5。如果您想在应用程序开发中使用 Windows Communication Foundation (WCF)，情况也是如此。这是两个最大的变化；本书为每个重要主题都设有一章。显然，如果您需要较新版本中的某些内容，那么就应该面向该版本。

### 示例代码

在此处下载本书的示例代码：www.paulyao.com/cfbook/code。

从网站安装示例代码目录树后，您将看到三个顶级目录。

- .CS 包含所有 C# 示例。
- .CPP 包含 C/C++ 示例。
- .Tools 包含有用工具的二进制文件。

每个 .NET Compact Framework 示例都有两种语言版本：C# 和 Visual Basic .NET。有些示例使用 C++ 编写，调用 Windows API（也称为 Win32）。

在两个示例目录（.CS 和 .CPP）中，您会找到每个章节的目录。在每个章节目录中，您会找到该章节所有示例的另一组目录。

## 本书的目标读者

在本书第一版中，我们假设读者没有 .NET 编程经验。四年后，我们假设读者在桌面或服务器系统上有一些 .NET 编程经验。也许您为桌面系统构建过厚客户端应用程序，或者——更有可能的是——深入构建过基于 .NET 的网站。无论哪种情况，您都已投入 .NET 编程，并准备好学习更高级的主题。

如果您有编写使用 .NET Framework 程序的经验，您会发现许多熟悉的内容。例如，C# 语言在 Windows Mobile 上的语法与桌面 .NET 开发相同。支持桌面上不同语言之间互操作性的基本数据类型，也在智能设备程序的互操作性中发挥核心作用。

令桌面 .NET Framework 开发人员感到惊讶的一件事是，他们可能需要在多大程度上依赖 P/Invoke 支持来调用 Windows CE 支持的底层 Win32 API 函数。虽然桌面 .NET Framework 提供了一组广泛的类，以最大限度地减少在框架外调用的需求，但 .NET Compact Framework 提供了一组精简的类，以满足移动和嵌入式设备的大小限制。

为了帮助程序员从 .NET Framework 迁移到 .NET Compact Framework，本书全书提供了关于两个框架之间差异的详细讨论。在我们教授的众多研讨会中，我们观察到，有 .NET Framework 经验的程序员的知识和技能可以相当容易地迁移到 .NET Compact Framework。

主要挑战来自我们称之为“碰脚趾”的经历——被桌面上熟悉的功能（无论是类、枚举、特性还是操作系统功能）绊倒，而这些功能在智能移动设备上不存在。当这种情况发生时，您就发现了 .NET Compact Framework 中可用支持的限制（或者，也许是底层 Windows CE 操作系统支持的限制）。您处理此类经历的态度将在很大程度上决定您在 .NET Compact Framework 编程中取得成功的程度——以及您会觉得它有多有趣。我们观察到，在设备开发中表现出色的程序员，正是那些能够在这些限制中看到一个诱人的挑战和探索解决旧问题新方法的机会的人。

