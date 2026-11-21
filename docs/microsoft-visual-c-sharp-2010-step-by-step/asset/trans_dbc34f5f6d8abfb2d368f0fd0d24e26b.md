

我不得不问她会如何解释屏障避孕法。她用疑惑的眼神看着我，给出的答复虽然在解剖学上如果是在医生诊所里是正确的，但表明要么我提问不够仔细，要么她完全误解了我的问题！James 现在已经长大，很快就得学习什么是真正的工作，如果他要让 Diana 和我能够在晚年过上我们习惯的生活的话。Francesca 也已经长大，似乎已经炼就了一套策略，只需用睁大、明亮的眼睛看着我并微笑，就能得到她想要的一切。

最后，“Up the Gills！”

—John Sharp

## Introduction

Microsoft Visual C# 是一种功能强大但简单的语言，主要面向使用 Microsoft .NET Framework 开发应用程序的开发人员。它继承了 C++ 和 Microsoft Visual Basic 的许多优秀特性，但很少有不一致和过时之处，从而形成了一种更清晰、更合乎逻辑的语言。C# 1.0 于 2001 年首次公开亮相。C# 2.0 随 Visual Studio 2005 的问世，向语言中添加了几项重要新特性，包括泛型（Generics）、迭代器（Iterators）和匿名方法。C# 3.0 随 Visual Studio 2008 发布，添加了扩展方法、lambda 表达式，以及最著名的语言集成查询设施（LINQ）。该语言的最新版本 C# 4.0 提供了进一步的增强功能，以改善其与其他语言和技术的互操作性。这些功能包括对命名参数和可选参数的支持、dynamic 类型（指示语言运行时应对对象实现晚期绑定），以及协变/逆变（variance，解决了泛型接口定义方式中的一些问题）。C# 4.0 利用了 .NET Framework 的最新版本（也是 4.0 版）。此版本的 .NET Framework 有许多新增内容，但可以说最重要的是构成任务并行库（TPL）的类和类型。使用 TPL，您现在可以快速轻松地构建高度可扩展的应用程序，充分利用多核处理器。对 Web 服务和 Windows Communication Foundation (WCF) 的支持也已扩展；您现在可以构建遵循 REST 模型以及更传统的 SOAP 方案的服务。

The development environment provided by Microsoft Visual Studio 2010 makes all these powerful features easy to use, and the many new wizards and enhancements included in Visual Studio 2010 can greatly improve your productivity as a developer.

Microsoft Visual Studio 2010 提供的开发环境使所有这些强大功能易于使用，Visual Studio 2010 中包含的众多新向导和增强功能可以大大提高您作为开发人员的生产力。

## Who This Book Is For

本书假设您是一名开发人员，希望使用 Visual Studio 2010 和 .NET Framework 4.0 学习 C# 编程基础。在本书中，您将学习 C# 语言的特性，然后使用它们来构建运行在 Microsoft Windows 操作系统上的应用程序。读完本书后，您将对 C# 有透彻的理解，并使用它构建 Windows Presentation Foundation 应用程序、使用 ADO.NET 和 LINQ 访问 Microsoft SQL Server 数据库、使用 TPL 构建响应迅速且可扩展的应用程序，以及使用 WCF 创建 REST 和 SOAP Web 服务。

## Finding Your Best Starting Point in This Book

本书旨在帮助您在若干关键领域建立技能。如果您是编程新手，或正在从 C、C++、Java 或 Visual Basic 等其他编程语言转过来，都可以使用本书。请使用下表找到您的最佳起点。

| 如果您是 | 按以下步骤操作 |
| :--- | :--- |
| 初学者，不熟悉面向对象编程 | 1. 按下一节“安装和使用练习文件”中所述安装练习文件。<br>2. 按顺序学习第一、二、三部分的章节。<br>3. 根据您的经验程度和兴趣完成第四、五、六部分。 |
| 熟悉 C 等过程式编程语言，但初学 C# | 1. 按下一节“安装和使用练习文件”中所述安装练习文件。浏览前五章以了解 C# 和 Visual Studio 2010 的概况，然后集中学习第 6 章至第 21 章。<br>2. 根据您的经验程度和兴趣完成第四、五、六部分。 |
| 从 C++ 或 Java 等面向对象语言迁移 | 1. 按下一节“安装和使用练习文件”中所述安装练习文件。<br>2. 浏览前七章以了解 C# 和 Visual Studio 2010 的概况，然后集中学习第 8 章至第 21 章。<br>3. 有关构建 Windows 应用程序和使用数据库的信息，请阅读第四和第五部分。<br>4. 有关构建可扩展应用程序和 Web 服务的信息，请阅读第六部分。 |
| 从 Visual Basic 6 转换 | 1. 按下一节“安装和使用练习文件”中所述安装练习文件。<br>2. 按顺序学习第一、二、三部分的章节。<br>3. 有关构建 Windows 应用程序的信息，请阅读第四部分。<br>4. 有关访问数据库的信息，请阅读第五部分。<br>5. 有关构建可扩展应用程序和 Web 服务的信息，请阅读第六部分。<br>6. 阅读各章末尾的快速参考部分，了解特定 C# 和 Visual Studio 2010 构造的信息。 |
| 完成练习后参考本书 | 1. 使用索引或目录查找特定主题的信息。<br>2. 阅读各章末尾的快速参考部分，查找本章介绍的语法和技术的简要回顾。 |

## Conventions and Features in This Book

本书采用旨在使信息易于阅读和遵循的约定来呈现信息。在开始之前，请阅读以下列表，它解释了您在全书中将看到的约定，并指出您可能想要使用的有用功能。

## Conventions

- 每个练习都是一系列任务。每个任务都以一系列编号步骤（1、2 等）的形式呈现。圆点项目符号（•）表示只有一个步骤的练习。
- 标记为“提示”的注释提供完成步骤所需的其他信息或替代方法。
- 标记为“重要”的注释提醒您在继续之前需要检查的信息。
- 您键入的文本以粗体显示。

两个键名之间的加号（+）表示必须同时按下这些键。例如，“按 Alt+Tab”表示在按 Tab 键的同时按住 Alt 键。

## Other Features

- 全书中的边栏提供了有关练习的更深入信息。边栏可能包含背景信息、设计提示或与所讨论信息相关的功能。
- 每章末尾都有快速参考部分。快速参考部分包含有关如何执行在本章学习的任务的快速提醒。

## Prerelease Software

本书是针对 Visual Studio 2010 Beta 2 编写和测试的。我们确实审查并测试了我们的示例，以针对软件的最终版本。但是，您可能会发现本书中的示例、文本和屏幕截图与生产版本之间存在细微差别。

## Hardware and Software Requirements

完成本书中的练习需要以下硬件和软件：

- Microsoft Windows 7 家庭高级版、Windows 7 专业版、Windows 7 企业版或 Windows 7 旗舰版。练习也可在安装 Service Pack 2 或更高版本的 Microsoft Windows Vista 上运行。
- Microsoft Visual Studio 2010 标准版、Visual Studio 2010 专业版，或 Microsoft Visual C# 2010 Express 和 Microsoft Visual Web Developer 2010 Express。
- Microsoft SQL Server 2008 Express（随所有版本的 Visual Studio 2010、Visual C# 2010 Express 和 Visual Web Developer 2010 Express 提供）。
- 1.6 GHz 或更快的处理器。第 27 章和第 28 章要求双核或更好的处理器。
- x32 处理器 1 GB、x64 处理器 2 GB 的可用物理 RAM。
- 分辨率为 1024 × 768 或更高、支持至少 256 色的视频显示器。
- CD-ROM 或 DVD-ROM 驱动器。
- Microsoft 鼠标或兼容的指针设备

您还需要拥有计算机的管理员访问权限，以配置 SQL Server 2008 Express 版。

