# Microsoft Visual C# 从入门到精通 (Step by Step 开发者)

## 致谢

嘿，伙计！欢迎来到第 10 版。在之前版本的致谢中，我曾把涂刷福斯铁路桥和西西弗斯推石头比作永无止境的任务。将来，也许更新 Microsoft C# Step By Step 的任务也会被加入到这个传奇任务中。话虽如此，编写和更新书籍比挥舞画笔或永远把石头推上山丘要有成就感得多，而且额外的好处是我总有一天可以退休。

尽管我的名字印在封面上，但编写这样的书绝非一人之功。我要感谢以下人士，他们在整个过程中提供了不遗余力的支持和帮助。

首先，皮尔森教育的洛雷塔·叶茨（Loretta Yates），她承担了催促我行动，并温和地将我束缚在明确交付物和交付日期上的角色。如果没有她最初的推动和劝说，这个项目就不会起步。

接下来，查尔维·阿罗拉（Charvi Arora）及其不知疲倦的编辑团队，尤其是凯特·舒普（Kate Shoup）和丹·福斯特（Dan Foster），他们确保我的语法至少还算勉强可以接受，并发现了文本中缺失的单词和无意义的短语。还有大卫·弗兰森（David Fransen），他承担了审查和测试代码及练习的不讨好的任务。根据经验，我知道这可能是一项不讨好且令人沮丧的任务，但投入的时间和随之而来的反馈只会让本书更好。当然，任何残留的错误完全由我负责，我很乐意听取任何读者的反馈。

一如既往，我还要感谢我的另一半戴安娜（Diana），她让我保持理智、有饭吃、有水喝。在 Covid-19 封锁期间，她觉得我们的房子还不够拥挤，于是把两只相当亢奋的小猫带进了家里。狗现在吓坏了，但我们乐此不疲地重新挂上窗帘，玩“捉老鼠/青蛙/蜘蛛或它们抓来带进屋里的任何东西”的游戏。我家的生活我不会有任何改变。

最后，要感谢詹姆斯（James）和弗兰基（Frankie），他们都已经长大离家了。詹姆斯过去几年一直在马尼拉为英国政府工作（他说的）。从照片来看，看起来更像是他在东南亚海滩度假旅行。弗兰基待在家附近，这样她可以时不时地过来抓老鼠/青蛙/蜘蛛。顺便说一句，对于她在工作单位管理的那些开发人员，是时候为她泡杯茶了！





## 关于作者

JOHN SHARP 是 CM Group Ltd 的首席技术专家，该公司隶属于 Civica Group，是一家位于英国的软件开发和咨询公司。他精通软件顾问、开发人员、作者和培训师工作，拥有 35 多年的经验，涵盖从 CP/M 上的 Pascal 编程和各种 UNIX 版本上的 C/Oracle 应用程序开发，到 C# 和 JavaScript 分布式应用程序的设计以及 Windows 11 和 Microsoft Azure 上的开发。他还花费大量时间为 Microsoft 编写课件，重点关注使用 R 和 Python 进行数据科学、使用 Spark 和 CosmosDB 进行大数据处理、SQL Server、NoSQL、Web 服务、Blazor、使用 Xamarin 和 MAUI 等框架进行跨平台开发，以及使用 Azure 构建可扩展的应用程序架构。

## 简介

过去 20 年发生了很大变化。有时为了好玩，我会翻出我那本 2001 年发行的《Microsoft C# Step By Step》第一版，对自己当年的天真无知感到惊叹。毫无疑问，在那个时代，C# 是编程语言完美的巅峰。C# 和 .NET 框架以惊人的冲击力冲击了开发界，其回响直到今天仍在继续。然而，它们并没有消失，而是以日益增长的重要性在软件开发领域持续回响。C# 和 .NET 并非像 2001 年的反对者最初嚷嚷的那样只是单一平台方案，而是证明自己是一个完整的多平台解决方案，无论你是为 Windows、macOS、Linux 还是 Android 构建应用程序。此外，C# 和 .NET 已被证明是许多基于云的系统的首选运行时。没有它们，Azure 又将如何呢？

在过去，大多数常见编程语言都会偶尔进行更新，更新之间通常间隔数年。例如，如果你查看 Fortran，会看到名为 Fortran 66、Fortran 77、Fortran 90、Fortran 95、Fortran 2003、Fortran 2008 和 Fortran 2018 的标准。过去 55 年里只有七次更新。虽然这种相对缓慢的变更周期有助于稳定性，但也可能导致停滞不前。问题是，开发人员必须解决的问题性质变化迅速，他们依赖的工具理应保持同步，以便开发出有效的解决方案。Microsoft .NET 提供了一个不断发展的框架，C# 也会频繁更新，以充分利用该平台。因此，与 Fortran 形成对比的是，C# 自首次发布以来经历了快速演进——仅过去五年就有六个版本，另一个更新预计将在 2022 年发布。C# 语言仍然支持 20 多年前编写的代码，但如今对语言的新增和增强功能使你能够使用更优雅的代码和简洁的结构来创建解决方案。出于这个原因，我会定期更新这本书；现在已是第 10 版！

如果你感兴趣，下面的列表包含 C# 的简要历史：

- C# 1.0 于 2001 年首次公开亮相。
- C# 2.0 随 Visual Studio 2005 推出，提供了几个重要的新功能，包括泛型、迭代器和匿名方法。
- C# 3.0 随 Visual Studio 2008 发布，添加了扩展方法、Lambda 表达式，以及最著名的语言集成查询 (LINQ) 功能。
- C# 4.0 于 2010 年发布，提供了进一步的增强功能，改进了与其他语言和技术的互操作性。这些功能包括对命名参数和可选参数的支持，以及 dynamic 类型，该类型指示语言运行时应对对象实现晚期绑定。与 C# 4.0 同时发布的 .NET 框架的重要新增内容是构成任务并行库 (TPL) 的类和类型。使用 TPL，你可以构建高度可扩展的应用程序，充分利用多核处理器。
- C# 5.0 通过 async 方法修饰符和 await 运算符，为基于任务的异步处理提供了本机支持。
- C# 6.0 是一次增量升级，旨在简化开发人员的工作。这些功能包括字符串插值（你再也不需要使用 String.Format 了！）、属性实现方式的增强、表达式主体方法等。
- C# 7.0 到 7.3 添加了进一步的增强功能，以提高生产力并消除 C# 中的一些小陈旧之处。例如，这些版本使你能够将属性访问器实现为表达式主体成员，方法可以以元组的形式返回多个值，out 参数的使用得到了简化，switch 语句被扩展以支持模式匹配和类型匹配。这些语言版本还包含许多其他小调整，以解决许多开发人员关注的问题，例如允许 Main 方法为异步方法。
- C# 8.0、C# 9.0 和 C# 10.0 继续这一主题，即增强语言以提高可读性并帮助开发人员提高生产力。一些主要新增内容包括记录（可用于构建不可变引用类型）；模式匹配的扩展，使你能够在整个语言中使用此功能，而不仅仅是在 switch 语句中；顶级语句，使你能够将 C# 用作脚本语言（你不需要始终编写 Main 方法）；默认接口方法；静态局部函数；异步可释放类型；以及本书中涵盖的许多其他功能。

不用说，Microsoft Windows 是运行 C# 应用程序的重要平台，但现在你也可以通过 .NET 运行时在其他操作系统（例如 Linux）上运行使用 C# 开发的代码。这为编写可在多种环境中运行的代码打开了可能性。此外，Windows 支持高度交互的应用程序，这些应用程序可以共享数据和协作，并连接到云中运行的服务。Windows 中的关键概念是通用 Windows 平台 (UWP) 应用——旨在在任何 Windows 10 或 Windows 11 设备上运行的应用程序，无论是功能齐全的桌面系统、笔记本电脑、平板电脑，甚至是资源有限的物联网 (IoT) 设备。一旦掌握了 C# 的核心功能，获得构建可在所有这些平台上运行的应用程序的技能就至关重要。

云已成为许多系统架构中如此重要的一个元素——从大型企业应用程序到运行在便携设备上的移动应用——因此我决定在本书的最后一章中关注开发的这一方面。

Visual Studio 提供的开发环境使这些功能易于使用，最新版 Visual Studio 中包含的众多新向导和增强功能可以大大提高你作为开发人员的生产力。希望你阅读本书的过程能像我编写它一样有趣！

### 谁应该阅读本书

本书假设你是一名开发人员，希望使用 Visual Studio 和 .NET 6 或更高版本学习 C# 编程基础。读完本书后，你将对 C# 有深入的理解，并使用它构建可在 Windows 操作系统上运行的响应式和可扩展应用程序。

### 谁不应该阅读本书

本书面向初学者（对 C# 新手，但并非完全不了解编程）。因此，它主要集中在 C# 语言本身。本书不打算详细介绍用于为 Windows 构建企业级和全球应用程序的众多技术，例如 ADO.NET、ASP.NET、Azure 或 Windows Communication Foundation。如果你需要了解这些项目的更多信息，可以考虑阅读 Microsoft Press 提供的其他书籍。

### 在本书中找到你的最佳起点

本书旨在帮助你在几个关键领域建立技能。如果你是编程新手，或者正在从 C、C++、Java 或 Visual Basic 等其他编程语言转换，可以使用本书。使用下表找到你的最佳起点。





| 如果你是 | 按以下步骤操作 |
| :--- | :--- |
| 初次接触面向对象编程 | 1. 按即将到来的章节“代码示例”中所述安装练习文件。<br>2. 按顺序学习第 1 章到第 22 章。<br>3. 根据你的经验和兴趣完成第 23 章到第 27 章。 |
| 熟悉过程式编程语言（如 C），但初次接触 C# | 1. 按即将到来的章节“代码示例”中所述安装练习文件。<br>2. 浏览前七章以了解 C# 和 Visual Studio 2022 的概览，然后集中精力学习第 6 章到第 22 章。<br>3. 根据你的经验和兴趣完成第 23 章到第 27 章。 |
| 从面向对象语言（如 C++ 或 Java）迁移 | 1. 按即将到来的章节“代码示例”中所述安装练习文件。<br>2. 浏览前七章以了解 C# 和 Visual Studio 2022 的概览，然后集中精力学习第 8 章到第 22 章。<br>3. 参见关于构建通用 Windows 平台应用程序的章节，并阅读第 23 章到第 27 章。 |
| 从 Visual Basic 切换到 C# | 1. 按即将到来的章节“代码示例”中所述安装练习文件。<br>2. 按顺序学习第 1 章到第 22 章。<br>3. 如需了解构建通用 Windows 平台应用程序的信息，请阅读第 23 章到第 27 章。<br>4. 阅读每章末尾的“快速参考”部分，了解特定的 C# 和 Visual Studio 2022 构造。 |
| 在完成练习后参考本书 | 1. 使用索引或目录查找特定主题的信息。<br>2. 阅读每章末尾的“快速参考”部分，了解本章介绍的语法和技术的简要回顾。 |

本书的大多数章节都包含动手示例，让你尝试刚学到的概念。无论你选择关注哪些章节，请务必在系统上下载并安装示例应用程序。

## 本书中的约定和功能

本书使用旨在使信息易读且易于遵循的约定来呈现信息。

- 每个练习由一系列任务组成，以编号步骤（1、2 等）的形式列出，列出完成练习必须执行的每个操作。
- 带有“注意”、“提示”、“重要”和“更多信息”等标签的框元素提供附加信息或成功完成步骤的替代方法。
- 你键入的文本（代码块除外）以及你在屏幕上选择的元素以粗体显示。
- 两个键名之间的加号（+）表示必须同时按下这些键。例如，“按 Alt+Tab”表示在按 Tab 键的同时保持 Alt 键按下。

## 系统要求

完成本书中的练习需要以下硬件和软件：

- Windows 10（家庭版、专业版、教育版或企业版）或 Windows 11（家庭版、专业版、教育版或企业版）。
- Visual Studio Community 2022、Visual Studio Professional 2022 或 Visual Studio Enterprise 2022 的最新生成版本。（确保已安装任何更新。）至少，安装 Visual Studio 2022 时应选择以下工作负载：
  - 通用 Windows 平台开发
  - .NET 桌面开发
  - ASP.NET 和 Web 开发
  - Azure 开发
  - 数据存储和处理
  - .NET Core 跨平台开发

> 注意 本书中的所有练习和代码示例均使用 Visual Studio Community 2022 开发和测试。它们应在 Visual Studio Professional 2022 和 Visual Studio Enterprise 2022 中保持不变地正常工作。

- 1.8 GHz 或更快的 64 位处理器；推荐四核或更高。不支持 ARM 处理器。
- 4 GB RAM。
- 硬盘空间：最少 850 MB 至 210 GB 的可用空间，具体取决于已安装的功能；典型安装需要 20 至 50 GB 的可用空间。
- 支持最低显示分辨率 720p（1280 × 720）的显卡；Visual Studio 在 WXGA（1366 × 768）或更高分辨率下效果最佳。
- 用于下载软件或章节示例的 Internet 连接。

根据你的 Windows 配置，安装或配置 Visual Studio 可能需要本地管理员权限。

你还需要在计算机上启用开发者模式，才能创建和运行 UWP 应用。有关如何执行此操作的详细信息，请参阅 [为开发启用你的设备](https://msdn.microsoft.com/library/windows/apps/dn706236.aspx)。

## 代码示例

本书的大多数章节都包含练习，让你可以交互式地尝试在正文中学习的新内容。你可以从以下页面下载所有示例项目（包括练习前和练习后的格式）：

MicrosoftPressStore.com/VisualCsharp10e/downloads

## 安装代码示例

按照以下步骤在计算机上安装代码示例，以便可以将其与本书中的练习一起使用：

1. 解压缩从本书网站下载的 CSharpSBS.zip 文件，将文件提取到“文档”文件夹中。
2. 如果出现提示，请查看最终用户许可协议。如果接受条款，请选择“接受”选项，然后单击“下一步”。

> **注意** 如果未显示许可协议，可以从下载 CSharpSBS.zip 文件的同一网页访问它。

## 使用代码示例

本书的每个章节都说明何时以及如何使用该章节的代码示例。到了使用代码示例的时候，本书将列出打开文件的说明。

> 重要 许多代码示例依赖于未随代码包含的 NuGet 包。这些包将在你首先生成项目时自动下载。因此，如果在生成项目之前打开项目并查看代码，Visual Studio 可能会报告大量未解析引用的错误。生成项目将解析这些引用，错误应会消失。

如果你想了解所有详细信息，以下是示例 Visual Studio 项目和解决方案的列表，按你可以找到它们的文件夹分组。在许多情况下，练习提供入门文件和同一项目的已完成版本，你可以将其用作参考。每个章节的已完成项目存储在带有后缀“- Complete”的文件夹中。

| 项目/解决方案 | 说明 |
| :--- | :--- |
| **第 1 章** | |
| HelloWorld | 此项目可帮助你入门。它将逐步介绍使用文本编辑器创建简单程序的过程。该程序显示基于文本的问候语。 |
| HelloWorld2 | 此项目演示如何使用 .NET 命令行接口 (CLI) 生成和运行简单的 C# 应用程序。 |
| TestHello | 这是一个显示问候语的 Visual Studio 项目。 |
| HelloUWP | 此项目打开一个窗口，提示用户输入姓名，然后显示问候语。 |
| **第 2 章** | |
| PrimitiveDataTypes | 此项目演示如何使用每种原始类型声明变量、为这些变量赋值，以及在窗口中显示它们的值。 |
| MathOperators | 此程序介绍算术运算符（+ - * / %）。 |
| **第 3 章** | |
| Methods | 在此项目中，你将重新检查 MathOperators 项目中的代码，并探讨它如何使用方法来构建代码。 |
| DailyRate | 此项目将指导你编写自己的方法、运行方法，并使用 Visual Studio 2015 调试器逐步执行方法调用。 |
| DailyRate Using Optional Parameters | 此项目演示如何定义接受可选参数的方法，并使用命名参数调用该方法。 |
| Factorial | 此项目演示一个递归方法，用于计算数字的阶乘。 |





| Project/Solution | Description |
|---|---|
| 第 4 章 | |
| Selection | 该项目演示如何使用级联 if 语句实现复杂逻辑，例如比较两个日期的等效性。 |
| SwitchStatement | 此简单程序使用 switch 语句将字符转换为其 XML 表示形式。 |
| SwitchStatement using Pattern Matching | 这是 SwitchStatement 项目的修订版本，使用模式匹配来简化 switch 语句中的逻辑。 |
| 第 5 章 | |
| WhileStatement | 该项目演示 while 语句，该语句一次读取源文件的一行内容，并在窗体上的文本框中显示每一行。 |
| DoStatement | 该项目使用 do 语句将十进制数转换为其八进制表示形式。 |
| 第 6 章 | |
| MathOperators | 该项目重新探讨第 2 章中的 MathOperators 项目，并展示各种未处理的异常如何导致程序失败。然后 try 和 catch 关键字使应用程序更加健壮，因此不再失败。 |
| 第 7 章 | |
| Classes | 该项目涵盖定义自己的类的基础，包括公共构造函数、方法和私有字段。它还展示如何使用 new 关键字创建类实例，以及如何定义静态方法和字段。 |
| 第 8 章 | |
| Parameters | 该程序探讨值参数和引用参数之间的区别。它演示如何使用 ref 和 out 关键字。 |
| 第 9 章 | |
| StructsAndEnums | 该项目定义结构体类型以表示日历日期。 |
| 第 10 章 | |
| Cards | 该项目展示如何使用数组来建模纸牌游戏中的一手牌。 |
| 第 11 章 | |
| ParamsArray | 该项目演示如何使用 params 关键字创建单个方法，该方法可以接受任意数量的 int 参数。 |
| 第 12 章 | |
| Vehicles | 该项目通过使用继承创建简单的车辆类层次结构。它还演示如何定义虚方法。 |
| ExtensionMethod | 该项目展示如何为 int 类型创建扩展方法，提供将整数值从基数 10 转换为不同数基的方法。 |

| Project/Solution | Description |
| :--- | :--- |
| **第 13 章** | |
| Drawing | 该项目实现图形绘图包的一部分。该项目使用接口来定义绘图形状公开和实现的方法。 |
| **第 14 章** | |
| GarbageCollectionDemo | 该项目展示如何使用 Dispose 模式实现资源的异常安全释放。 |
| **第 15 章** | |
| Drawing Using Properties | 该项目扩展在第 13 章中开发的 Drawing 项目中的应用程序，通过使用属性在类中封装数据。 |
| AutomaticProperties | 该项目展示如何为类创建自动属性，并使用它们来初始化类的实例。 |
| Student enrollment | 该项目演示如何使用记录来建模结构化不可变类型。 |
| **第 16 章** | |
| Indexers | 该项目使用两个索引器：一个在给定姓名时查找某人的电话号码，另一个在给定电话号码时查找某人的姓名。 |
| **第 17 章** | |
| BinaryTree | 此解决方案展示如何使用泛型构建类型安全的结构，该结构可以包含任何类型的元素。 |
| BuildTree | 该项目演示如何使用泛型实现类型安全的方法，该方法可以接受任何类型的参数。 |
| **第 18 章** | |
| Cards | 该项目更新第 10 章中的代码，以展示如何使用集合来建模纸牌游戏中的一手牌。 |
| **第 19 章** | |
| BinaryTree | 该项目展示如何实现泛型 IEnumerator<T> 接口以创建泛型 Tree 类的枚举数。 |
| IteratorBinaryTree | 此解决方案使用迭代器为泛型 Tree 类生成枚举数。 |
| **第 20 章** | |
| Delegates | 该项目展示如何使用委托将方法与调用它的应用程序逻辑解耦。然后扩展该项目，以展示如何使用事件向对象发出重大情况的警报，以及如何捕获事件并执行所需的任何处理。 |
| **第 21 章** | |
| QueryBinaryTree | 该项目展示如何使用 LINQ 查询从二叉树对象中检索数据。 |

| Project/Solution | Description |
|---|---|
| 第 22 章 | |
| ComplexNumbers | 该项目定义新类型来建模复数，并为该类型实现常用运算符。 |
| 第 23 章 | |
| GraphDemo | 该项目在 UWP 窗体上生成和显示复杂图形。它使用单个线程执行计算。 |
| Parallel GraphDemo | GraphDemo 项目的此版本使用 Parallel 类来抽象创建和管理任务的过程。 |
| GraphDemo with Cancellation | 该项目展示如何实现取消，以在任务完成前以受控方式停止任务。 |
| ParallelLoop | 此应用程序提供示例，说明在什么情况下不应使用 Parallel 类来创建和运行任务。 |
| 第 24 章 | |
| GraphDemo | 这是第 23 章中 GraphDemo 项目的一个版本，它使用 async 关键字和 await 运算符异步执行生成图形数据的计算。 |
| PLINQ | 该项目展示使用 PLINQ 通过并行任务查询数据的一些示例。 |
| CalculatePi | 该项目使用统计采样算法计算 pi 的近似值。它使用并行任务。 |
| ParallelTest | 此程序说明允许并行线程对共享数据进行不受控制的数据访问的危险。 |
| 第 25 章 | |
| Customers | 该项目实现可扩展的用户界面，可以适应不同的设备布局和外形规格。用户界面应用 XAML 样式来更改应用程序显示的字体和背景图像。 |
| 第 26 章 | |
| DataBinding | 这是 Customers 项目的一个版本，它使用数据绑定在用户界面中显示从数据源检索的客户信息。它还展示如何实现 NotifyPropertyChanged 接口，以使应用程序能够提供客户信息并将这些更改发送回数据源。 |
| ViewModel | 此版本的 Customers 项目通过实现 Model-View-ViewModel 模式将用户界面与访问数据源的逻辑分开。 |

| Project/Solution | Description |
| :--- | :--- |
| 第 27 章 | |
| Web Service | 此解决方案包括一个 Web 应用程序，它提供 REST Web 服务，Customers 应用程序使用该服务来检索客户信息并修改 SQL Server 数据库中保存的数据。Web 服务使用 Entity Framework 访问数据库。数据库和 Web 服务使用 Azure 运行。 |
| Customers with insert and update features | 此解决方案包含 Customers 项目的更新版本，该版本使用 REST Web 服务来创建新客户并修改现有客户的详细信息。 |

## 勘误和图书支持

我们已竭尽全力确保本书及其配套内容的准确性。自本书出版以来报告的任何错误均列在我们的 Microsoft Press 网站上：

MicrosoftPressStore.com/VisualCsharp10e/errata

如果您发现未列出的错误，请在同一页面向我们提交。

如需获取更多图书支持和信息，请访问：

MicrosoftPressStore.com/Support

请注意，通过上述地址不提供 Microsoft 软件和硬件的产品支持。如需获取 Microsoft 软件或硬件的帮助，请访问：

http://support.microsoft.com

## 保持联系

让我们继续对话！我们在 Twitter 上：http://twitter.com/MicrosoftPress.

## 介绍 Microsoft Visual C# 和 Microsoft Visual Studio 2022

- 第 1 章 欢迎使用 C# ........................ 3
- 第 2 章 使用变量、运算符和表达式 ........ 45
- 第 3 章 编写方法并应用作用域 ......... 73
- 第 4 章 使用决策语句 ................ 111
- 第 5 章 使用复合赋值和迭代语句 ......... 133
- 第 6 章 管理错误和异常 ........... 153





本书的入门部分涵盖了 C# 语言的基础知识，并向你展示如何使用 Visual Studio 2022 开始构建应用程序。

在第一部分中，你将学习如何在 Visual Studio 中创建新项目，如何声明变量、使用运算符创建值、调用方法，以及编写实现 C# 程序时所需的许多语句。你还将学习如何处理异常，以及如何使用 Visual Studio 调试器逐行执行代码并发现阻止应用程序正常运行的问题。

### 欢迎使用 C#

完成本章后，你将能够：

- 创建 C# 控制台应用程序。
- 使用 Microsoft Visual Studio 2022 编程环境。
- 解释命名空间的用途。
- 创建简单的图形 C# 应用程序。

本章介绍 Visual Studio 2022，这是专为帮助你构建 Microsoft Windows 应用程序而设计的编程环境和工具集。Visual Studio 2022 是编写 C# 代码的理想工具，它提供了许多你将在本书学习过程中了解的功能。在本章中，你将使用 Visual Studio 2022 构建一些简单的 C# 应用程序，并开始踏上为 Windows 构建高度功能化解决方案的道路。

#### 编写你的第一个 C# 程序

开始学习几乎任何编程语言最简单的方法是编写无处不在的“Hello World”应用程序。这是一个从计算机控制台运行并显示消息“Hello World！”的简单程序。

> **注意** 控制台应用程序是在命令提示符窗口中运行的应用程序，而不是提供图形用户界面 (GUI)。

Visual Studio 2022 提供图形化集成开发环境 (IDE)。IDE 提供编辑器、语法检查、文件管理和项目组织工具等项目。它能让你高效工作，但初次使用时可能会让人感到有些不知所措。为了在开始时保持简单，在本章的前几个练习中，你将从 Windows 命令提示符工作，并使用一组称为 .NET 命令行界面 (CLI) 的工具。这些工具作为 Visual Studio 2022 的一部分安装。你将使用记事本编写 C# 程序。创建几个简单的应用程序并对工作原理有基本了解后，你将切换到 Visual Studio IDE。

- 1. 在 Windows 任务栏上，选择“开始”，键入 Command，然后按 Enter。

- 2. 在命令提示符窗口中，键入 cd C:\Users\YourName\Documents\Microsoft Press\VCSBS\Chapter 1 以移动到包含第 1 章代码的文件夹。将此路径中的文本 YourName 替换为你的 Windows 用户名。

> 注意 为避免重复并节省空间，在本书余下部分中，我将把路径 C:\Users\YourName\Documents 简称为你的“文档”文件夹。

- 3. 运行以下命令创建名为 HelloWorld 的新文件夹：

```
mkdir HelloWorld
```

- 4. 键入 Notepad，然后按 Enter。

- 5. 在记事本中，键入以下文本：

```
System.Console.WriteLine("Hello World!");
```

![](img/9e8943a8ec32fe260d556824a524bdf0_36_0.png)

在这行代码中，WriteLine 函数将指定为参数（括号之间的值）的字符串写入特定目标。WriteLine 函数属于名为 Console 的类，该类对应屏幕。任何传递给 Console 类 WriteLine 方法的文本都将打印在屏幕上。Console 类属于随 C# 提供的对象库。此库中的项目被收集到名为 System 的命名空间中。System 命名空间及其对应的库包含多个用于在 C# 中执行基本操作的实用程序类。你将在本书学习过程中探索其中的许多类。

> 注意 严格来说，属于类的函数（如 WriteLine）应称为方法。你将从第 3 章“编写方法和应用作用域”中开始学习方法。

- 6. 打开“文件”菜单，选择 **另存为**，并将文件保存为 **Program.cs**，保存位置为你的 **文档** 文件夹中的 **Microsoft Press\VCSBS\Chapter 1\HelloWorld** 文件夹。

注意 所有 C# 代码文件都应带有 .cs 后缀。

- 7. 打开“文件”菜单并选择 **新建** 以创建一个新的空白文件。

- 8. 将以下文本添加到此文件中：

```
<Project Sdk="Microsoft.NET.Sdk">
<PropertyGroup>
<OutputType>Exe</OutputType>
<TargetFramework>net6.0</TargetFramework>
</PropertyGroup>
</Project>
```

这是一个 C# 项目文件示例。.NET CLI 工具将使用此文件将你的代码编译为可执行应用程序。此文件的内容指定要创建的可执行文件类型（.exe 文件）以及用于生成和运行应用程序的 .NET 运行时版本（.NET 6.0）。你将在本书后面了解到，可以创建其他类型的可执行文件，例如可由多个应用程序共享的动态链接库 (DLL)。

- 9. 打开“文件”菜单，选择 **另存为**，并将文件保存为 **Hello.csproj**，保存位置为你的 **文档** 文件夹中的 **Microsoft Press\VCSBS\Chapter 1\HelloWorld** 文件夹。

注意 C# 项目文件应带有 .csproj 后缀。

- 10. 关闭记事本，返回命令提示符窗口，并运行以下命令移动到 HelloWorld 文件夹：

```
cd HelloWorld
```

- 11. 运行 dir 命令并验证文件夹是否包含两个文件 HelloWorld.csproj 和 Program.cs。

![](img/9e8943a8ec32fe260d556824a524bdf0_37_0.png)

- 12. 键入以下命令以生成并运行应用程序：

```
dotnet run
```

在 .NET CLI 工具下载并安装一个或两个附加库以及开发证书时，你会看到几条消息。最后，你应该看到文本 Hello World！这是你的程序的输出。

![](img/9e8943a8ec32fe260d556824a524bdf0_38_0.png)

- 13. 重复 dotnet run 命令。这次，.NET CLI 工具不需要下载任何库或证书，因为它们已安装。相反，你应该只看到消息 Hello World！

Hello World！应用程序编写起来又快又简单，但你必须添加项目文件，以便 .NET CLI 工具了解如何生成和运行程序。这种方法对于简单的应用程序没问题，但更复杂的系统可能需要大量配置以及相应复杂的项目文件。例如，应用程序可能需要多个不同的库，项目文件必须指定这些库的名称以及 .NET CLI 工具应从何处下载它们。幸运的是，.NET CLI 可以自动化大部分这种复杂性，或者至少使其更易于管理。

在下一个练习中，你将创建 Hello World！的另一个版本，但这次你将让 .NET CLI 工具为你生成项目文件。

- 1. 在命令提示符窗口中，返回你的“文档”文件夹中的 Microsoft Press\VCSBS\Chapter 1\HelloWorld 文件夹。
  `cd C:\Users\YourName\Documents\Microsoft Press\VCSBS\Chapter 1`

- 2. 创建名为 HelloWorld2 的新文件夹。
  `mkdir HelloWorld2`

- 3. 移动到 HelloWorld2 文件夹。
  `cd HelloWorld2`

- 4. 运行以下命令创建新的控制台应用程序。单词 console 是 .NET CLI 用于生成应用程序的模板名称。
  `dotnet new console`
  当 .NET CLI 为新控制台应用程序创建 C# 项目文件时，你会看到几条消息。

![](img/9e8943a8ec32fe260d556824a524bdf0_39_0.png)

> 注意 .NET CLI 提供了用于创建其他类型应用程序的多个其他模板，例如 ASP.NET Web 应用程序或 Windows 窗体图形应用程序。

- 5. 键入 dir 以显示 HelloWorld2 文件夹的内容。
  你会看到一个名为 HelloWorld2.csproj 的项目文件、一个名为 Program.cs 的 C# 代码文件以及一个名为 obj 的文件夹。obj 文件夹包含 .NET CLI 将用于编译和运行应用程序的配置文件和其他数据片段。

- 6. 启动记事本。然后打开“文件”菜单，选择“打开”，并打开 HelloWorld2 文件夹中的 HelloWorld2.csproj 文件。你可能需要将文件类型下拉列表框设置为“所有文件”才能查看 HelloWorld2 文件夹中的文件。





![](img/9e8943a8ec32fe260d556824a524bdf0_40_0.png)

7. HelloWorld2.csproj 文件的内容应如下所示：

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net6.0</TargetFramework>
  </PropertyGroup>

</Project>
```

此项目文件与您在上一练习中手动创建的文件相同。

8. 打开 Program.cs 文件。它应包含以下代码：

```csharp
using System;

namespace HelloWorld2
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World!");
        }
    }
}
```

此程序文件比您之前创建的文件稍微复杂一些，尽管它的作用完全相同。Program.cs 文件定义了一个名为 Program 的类，该类包含一个名为 Main 的方法。在 C# 中，所有可执行代码都必须定义在方法内，且所有方法都必须属于一个类或结构体。您将在第 7 章“创建和管理类和对象”中了解更多关于类的内容，在第 9 章“使用枚举和结构体创建值类型”中了解结构体。

Main 方法指定程序的入口点。此方法应按 Program 类中指定的方式定义为静态方法；否则，.NET Framework 在运行应用程序时可能无法将其识别为起始点。（您将在第 3 章“编写方法和应用作用域”中详细了解方法。第 7 章提供了有关静态方法的更多信息。）

此时，您可能在想：“我在上一练习中并没有创建 Program 类或 Main 方法。”在最新版本的 C# 中，如果您有一个简单的应用程序（如第一个练习中所示），而您未提供入口点，则 C# 编译器会自行创建一个入口点。（您可以将其视为编译器合成的 Main 方法，尽管其名称实际上是 Main。）在许多情况下，这可以为您省去编写不必要的样板代码；只需将前面的代码与您在上一练习中编写的程序进行比较，即可明白我的意思。但是，.NET CLI 提供的控制台应用程序模板始终会创建一个 Program 类和一个 Main 方法。此外，其他类型的应用程序使用不同的方式来标记不使用 Main 方法的程序的入口点。这些类型应用程序的模板会生成相应的启动代码。您将在本章后面的“创建图形应用程序”部分中看到一个示例。

至于 using 语句和命名空间定义，您将在本章后面了解更多相关内容。

- 9. 不要更改任何内容；关闭记事本，然后返回命令提示符。

- 10. 编译并运行应用程序。这是您在上一练习中使用的同一命令。

```
dotnet run
```

结果应是在屏幕上显示消息 Hello World!。

### 使用 Visual Studio 2022 环境进行编程入门

现在您已了解 C# 应用程序的基本结构，是时候将注意力转向 Visual Studio 2022 了。Visual Studio 是一个功能丰富的开发环境，包含您在 Windows 上创建大型或小型 C# 项目所需的功能。您甚至可以构建将不同编程语言（如 C++、Visual Basic 和 F#）编写的模块无缝组合在一起的项目。在下一个练习中，您将打开 Visual Studio 2022 开发环境并创建另一个版本的 Hello World! 控制台应用程序。

- 1. 在 Windows 任务栏上，选择“开始”，键入 Visual Studio 2022，然后按 Enter。或者，在“开始”菜单上选择 Visual Studio 2022 图标。

Visual Studio 2022 启动并显示“开始”页，类似于以下图像：

![](img/9e8943a8ec32fe260d556824a524bdf0_42_0.png)

- 2. 在“开始”窗格中，选择“创建新项目”。

“创建新项目”对话框打开。此对话框列出了您可用作构建应用程序起点的模板。该对话框按您使用的编程语言和应用程序类型对模板进行分类。

- 3. 在“创建新项目”对话框中，输入以下值，然后选择“下一步”：

  - a. 在“所有语言”下拉列表框中，选择 C#。
  - b. 在“所有平台”下拉列表框中，选择 Windows。
  - c. 在“所有项目类型”下拉列表框中，选择控制台。
  - d. 选择“控制台应用(.NET Framework)”模板。

![](img/9e8943a8ec32fe260d556824a524bdf0_43_0.png)

> 注意 该模板的 .NET Framework 版本使用特定于 Windows 的 .NET 实现。控制台应用程序模板的 .NET Core 版本使用不仅可在 Windows 上，还可在 Linux 和 macOS 上使用的 .NET 版本。但是，该模板的 .NET Framework 版本足以完成本练习。

- 4. 在“配置新项目”对话框中，输入以下值，然后选择“创建”：

  - a. 在“项目名称”字段中，键入 TestHello。
  - b. 在“位置”字段中，键入 C:\Users\YourName\Documents\Microsoft Press\VCSBS\Chapter 1\。
  - c. 将“解决方案名称”框保留为 TestHello。
  - d. 确保“将解决方案和项目放在同一目录中”复选框未被选中。
  - e. 将“框架”选项保留为默认值。

![](img/9e8943a8ec32fe260d556824a524bdf0_44_0.png)

Visual Studio 使用控制台应用程序模板创建项目。然后，Visual Studio 显示项目的启动代码，如下图所示。

菜单栏 工具栏 代码和文本编辑器窗口

![](img/9e8943a8ec32fe260d556824a524bdf0_44_1.png)

屏幕顶部的菜单栏提供对编程环境中所用功能的访问。您可以使用键盘或鼠标访问菜单和命令，这与所有基于 Windows 的程序完全相同。工具栏位于菜单栏下方。它提供运行最常用命令的按钮快捷方式。

代码和文本编辑器窗口占据屏幕的主要部分，显示源文件的内容。在多文件项目中，当您编辑多个文件时，每个源文件都有自己的选项卡，并标记有源文件的名称。您可以选择该选项卡，以在代码和文本编辑器窗口中将命名的源文件置于前景。

解决方案资源管理器窗格出现在 IDE 的右侧，与代码和文本编辑器窗口相邻。

![](img/9e8943a8ec32fe260d556824a524bdf0_45_0.png)

解决方案资源管理器显示与项目关联的文件名称等项目。您还可以在解决方案资源管理器中双击文件名，以在代码和文本编辑器窗口中将该源文件置于前景。

- 5. 检查解决方案资源管理器中列出的文件，这些文件是 Visual Studio 2022 作为您项目的一部分创建的：

  - **“TestHello”解决方案** 这是顶级解决方案文件。每个应用程序包含一个解决方案文件。一个解决方案可以包含一个或多个项目，Visual Studio 2022 创建解决方案文件以帮助组织这些项目。如果您使用文件资源管理器查看 Documents\Microsoft Press\VCSBS\Chapter 1\TestHello 文件夹，您会发现此文件的实际名称是 TestHello.sln。

  - **TestHello** 这是 C# 项目文件。每个项目文件引用一个或多个包含项目源代码和其他项目（例如图形图像）的文件。您必须在同一项目中使用同一编程语言编写所有源代码。在文件资源管理器中，此文件实际上称为 TestHello.csproj，并存储在您的文档文件夹中的 [Microsoft Press]\VCSBS\Chapter 1\TestHello/TestHello 文件夹中。

  - **Properties** 这是 TestHello 项目中的一个文件夹。如果您展开它（选择 Properties 旁边的箭头），您会发现它包含一个名为 AssemblyInfo.cs 的文件。这是一个特殊文件，您可以使用它向程序添加属性，例如作者名称、程序编写日期等等。您可以指定其他属性来修改程序的运行方式。解释如何使用这些属性超出了本书的范围。

  - **References** 此文件夹包含对应用程序可使用的已编译代码库的引用。当您的 C# 代码被编译时，它会被转换为一个库并赋予唯一名称。在 Microsoft .NET Framework 中，这些库称为 **程序集**。开发人员使用程序集将他们编写的有用功能打包，以便分发给可能希望在自己的应用程序中使用这些功能的其他开发人员。如果您展开 References 文件夹，您会看到 Visual Studio 2022 添加到您项目中的默认引用集。这些程序集提供对 .NET Framework 中许多常用功能的访问，并由 Microsoft 随 Visual Studio 2022 一起提供。您将在本书的练习中了解许多这些程序集。

  - **App.config** 这是应用程序配置文件。它是可选的，可能并不总是存在。您可以指定应用程序在运行时用于修改其行为的设置，例如用于运行应用程序的 .NET Framework 版本。您将在本书后面的章节中了解更多有关此文件的信息。

  - **Program.cs** 这是模板生成的 C# 源文件，在首次创建项目时会在代码和文本编辑器窗口中显示。您将使用自己的应用程序代码替换此文件的内容。

#### 使用 Visual Studio 2022 编写您的第一个程序

您之前了解到，Program.cs 文件定义了一个名为 Program 的类，该类包含一个名为 Main 的方法。

> 注意 C# 是区分大小写的语言。您必须使用大写 M 拼写 Main。

在以下练习中，您将修改代码，以在控制台窗口中也显示消息 Hello YourName!。您将使用 Visual Studio 生成并运行应用程序。您还将了解如何使用命名空间来划分代码元素。





- 在显示 Program.cs 文件的“代码和文本编辑器”窗口中，将光标放在 Main 方法中，位于 static void Main(string[] args) 语句下方一行的左花括号 ({) 后面。按 Enter 键创建新行。

- 在新行上，键入单词 Console。Console 类由应用程序引用的程序集提供。此类包含用于在控制台窗口中显示消息和从键盘读取输入的多个方法，而不仅仅是 WriteLine 方法。

当你在单词 Console 的开头键入字母 C 时，会出现一个 IntelliSense 列表。此列表包含在此上下文中有效的所有 C# 关键字和数据类型。你可以继续键入，也可以滚动列表并用鼠标双击 Console 项。或者，在键入 Cons 之后，IntelliSense 列表会自动定位到 Console 项，你可以按 Tab 或 Enter 键将其选中。

![](img/9e8943a8ec32fe260d556824a524bdf0_47_0.png)

- 在 Console 后面立即键入一个句点。

会出现另一个 IntelliSense 列表，显示 Console 类的方法、属性和字段。

![](img/9e8943a8ec32fe260d556824a524bdf0_48_0.png)

- 在列表中向下滚动，选择 WriteLine，然后按 Enter 键。或者，按 Tab 键选择默认方法。（默认方法是最常用的方法。）

IntelliSense 列表关闭，单词 WriteLine 被添加到源文件中。新语句应如下所示：

```
Console.WriteLine
```

- 如果尚未添加左括号，请键入 (。将出现另一个 IntelliSense 提示。

此提示显示 WriteLine 方法可以接受的参数。WriteLine 是一个重载方法，这意味着 Console 类包含多个名为 WriteLine 的方法。事实上，它提供了此方法的 18 个不同版本。你可以使用 WriteLine 方法的每个版本来输出不同类型的数据。（第 3 章详细介绍了重载方法。）新语句现在应如下所示：

```
Console.WriteLine(
```

提示 你可以在提示中选择上下箭头，以浏览 WriteLine 的不同重载。

- 键入 ); 语句现在应如下所示：

```
Console.WriteLine();
```

- 移动光标，在 WriteLine 方法后面的左括号和右括号之间键入字符串 "Hello YourName"（包括引号）。

语句现在如下所示：

```
Console.WriteLine("Hello YourName");
```

提示 养成在填充内容之前先键入匹配字符对（例如括号 ( 和 ) 以及花括号 { 和 }）的习惯。如果在输入内容后才添加结束字符，很容易忘记。

#### IntelliSense 图标

在类名后键入句点时，IntelliSense 会显示该类的每个成员的名称。每个成员名称左侧有一个表示成员类型的图标。常见图标及其类型包括以下内容：

| 图标 | 含义 |
|---|---|
| | 方法（在第 3 章中讨论） |
| | 类（在第 7 章中讨论） |
| | 结构体（在第 9 章中讨论） |
| | 枚举（在第 9 章中讨论） |
| | 扩展方法（在第 12 章“使用继承”中讨论） |
| | 接口（在第 13 章“创建接口和定义抽象类”中讨论） |
| | 委托（在第 17 章“介绍泛型”中讨论） |
| | 事件（在第 17 章中讨论） |
| {} | 命名空间（在本章下一节中讨论） |

在不同上下文中键入代码时，你还会看到其他 IntelliSense 图标出现。

- 打开“生成”菜单并选择“生成解决方案”。

这将编译 C# 代码，生成可运行的程序。“输出”窗口将出现在“代码和文本编辑器”窗口下方。

> 提示 如果“输出”窗口未出现，请在“视图”菜单上选择“输出”以将其显示。

在“输出”窗口中，你应该会看到类似于以下的消息，指示程序正在如何编译：

```
Build started...
1>------ Build started: Project: TestHello, Configuration: Debug Any CPU ------
1>TestHello > C:\Users\student\Documents\Microsoft Press\VCSBS\Chapter 1\TestHello\TestHello\bin\Debug\net6.0\TestHello.dll
1>TestHello -> C:\Users\student\Documents\Microsoft Press\VCSBS\Chapter 1\TestHello\TestHello\bin\Debug\net6.0\TestHello.dll
========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
```

如果有任何错误，它们将在“错误列表”窗口中报告。以下图片显示如果在 WriteLine 语句中的文本 Hello World 后忘记键入结束引号会发生什么。请注意，单个错误有时会导致多个编译器错误。

![](img/9e8943a8ec32fe260d556824a524bdf0_50_0.png)

> 提示 请注意，Visual Studio 会在输入时在任何无法编译的代码行下显示红色波浪线。要直接转到导致错误的行，请双击“错误列表”窗口中的某个项。

如果你仔细遵循了前面的说明，则不应有任何错误或警告，并且程序应生成成功。

> 提示 生成前无需显式保存文件，因为“生成解决方案”命令会自动保存它。“代码和文本编辑器”窗口上方选项卡中的文件名后带有星号，表示文件自上次保存以来已更改。

- 在“调试”菜单上，选择“启动但不调试”。

将打开一个命令窗口，程序将运行。消息“Hello World!”和“Hello YourName”将出现。程序现在正在等待你按任意键。

![](img/9e8943a8ec32fe260d556824a524bdf0_51_0.png)

> 注意 “按任意键继续”提示由 Visual Studio 生成。你没有编写任何代码来执行此操作。如果使用“调试”菜单上的“启动调试”命令运行程序，应用程序将运行，但命令窗口会立即关闭，而不会等待你按键。

- 确保显示程序输出的命令窗口当前处于活动状态，然后按 Enter 键。

命令窗口关闭，你将返回到 Visual Studio 2022 编程环境。

- 在“解决方案资源管理器”中，选择 **TestHello** 项目（不是解决方案）。然后，在“解决方案资源管理器”工具栏上，选择 **显示所有文件** 按钮。

![](img/9e8943a8ec32fe260d556824a524bdf0_52_0.png)

名为 *bin* 和 *obj* 的条目将出现在 Program.cs 文件上方。这些条目直接对应于项目文件夹（Microsoft Press\CSBS\Chapter 1\TestHello\TestHello）中名为 *bin* 和 *obj* 的文件夹。生成应用程序时，Visual Studio 会创建这些文件夹；它们包含程序的可执行版本以及用于生成和调试应用程序的一些其他文件。

- 在“解决方案资源管理器”中，展开 **bin** 条目。

将出现一个名为 **Debug** 的文件夹。

- 在“解决方案资源管理器”中，展开 **Debug** 文件夹。

将出现更多项，包括名为 TestHello.exe 的文件。这是已编译的程序，即在调试模式下执行程序的文件。其他文件包含 Visual Studio 2022 在调试模式下运行程序时使用的信息（当你在“调试”菜单上选择“启动调试”时）。

你还可以创建应用程序的发布生成。此生成不包含调试信息且更加紧凑（运行时可能也更快）。成功生成并测试应用程序后，你会生成发布版本并将其部署给用户。你可以通过在 Visual Studio 工具栏中选择 Release 配置，然后使用“生成”菜单上的“生成解决方案”命令来创建发布版本。

![](img/9e8943a8ec32fe260d556824a524bdf0_53_0.png)

![](img/9e8943a8ec32fe260d556824a524bdf0_53_1.png)

## 使用命名空间

迄今为止你所看到的示例是一个非常小的程序。但是，小程序很快就会发展成更大的程序。随着程序的增长，会出现两个问题：

- 大型程序比小型程序更难理解和维护。

- 更多代码通常意味着更多类，以及更多方法，要求你跟踪更多名称。随着名称数量的增加，项目生成因两个或多个名称冲突而失败的可能性也随之增加。例如，你可能尝试创建两个同名的类。当程序引用由其他开发人员编写且也使用了各种名称的程序集时，情况会变得更加复杂。

在过去，程序员曾尝试通过在名称前加上某种限定符或一组限定符来解决名称冲突问题。但是，使用前缀作为限定符不是一个好的解决方案，因为它不可扩展。名称会变得更长，你编写软件的时间减少，而花在键入上的时间增加（两者有区别），并且你花太多时间阅读和重新阅读难以理解的过长名称。





命名空间通过为类等项创建容器来帮助解决此问题。如果两个同名类位于不同的命名空间中，它们不会相互混淆。你可以使用 namespace 关键字在名为 TestHello 的命名空间内创建一个名为 Greeting 的类，如下所示：

```
namespace TestHello
{
    class Greeting
    {
        ...
    }
}
```

然后你可以在程序中将 Greeting 类引用为 TestHello.Greeting。如果另一位开发者在不同的命名空间（例如 NewNamespace）中也创建了一个 Greeting 类，并且你将包含该类的程序集安装到计算机上，你的程序仍将按预期工作，因为它们使用的是你的 TestHello.Greeting 类。如果你想引用另一位开发者的 Greeting 类，必须将其指定为 NewNamespace.Greeting。

将所有类都定义在命名空间中是一种良好的做法，Visual Studio 2022 环境遵循此建议，使用项目名称作为顶级命名空间。随 .NET Core 和 .NET Framework 提供的库也遵循此做法；每个类都位于某个命名空间内。你已经在实际操作中见过这种方法。Console 类位于 System 命名空间中，其全名实际上是 System.Console。的确，在本章开头创建的第一个应用程序中，你使用了这个完全限定名来引用 Console 类。当然，如果每次使用类时都要写出其全名，情况与添加限定符前缀（甚至直接将类命名为 SystemConsole 之类的全局唯一名称）相比也好不到哪里去。幸运的是，你可以在程序中使用 using 指令来解决这个问题。如果你回到 Visual Studio 2022 中的 TestHello 程序，并在“代码和文本编辑器”窗口中查看 Program.cs 文件，你不会注意到文件顶部的以下行：

```
using System;
```

此行是一个 using 指令。using 指令将命名空间引入作用域，使应用程序能够使用该命名空间中定义的项。在同一文件的后续代码中，你不再需要显式限定 System 命名空间中的对象。System 命名空间包含使用频率极高的类，因此 Visual Studio 2022 在每次创建新控制台项目时都会自动添加此 using 指令。创建其他类型的项目时，你可能会看到引用的其他命名空间。如果需要引用其他命名空间，可以在源文件顶部添加更多 using 指令。

> 注意 有时 using 指令会显示为灰色。这些指令对应于应用程序当前未使用的命名空间。如果在编写完代码后不需要它们，可以安全地删除它们。但是，如果以后需要这些命名空间中的项，则必须重新添加 using 指令。

### 命名空间和程序集

using 指令只是将命名空间中的项引入作用域，使你无需在代码中完全限定类名。类被编译到程序集中。程序集是一个通常带有 .dll 文件扩展名的文件，尽管严格来说，带有 .exe 文件扩展名的可执行程序也是程序集。

一个程序集可以包含许多类。System.Console 之类的类是随 Visual Studio 一起安装到计算机上的程序集中提供的。随 .NET Core 和 .NET Framework 提供的类库包含成千上万个类。如果它们都放在同一个程序集中，该程序集将非常庞大且难以维护。（如果 Microsoft 要更新单个类中的单个方法，就必须将整个类库分发给所有开发者！）

出于这个原因，类库被拆分为多个程序集，按其执行的功能或实现的技术进行分区。例如，.NET Core 使用名为 System.Runtime.dll 的“核心”程序集，其中包含所有常见的 C# 类型。其他程序集包含用于向控制台写入数据（例如 System.Console）、操作数据库、访问 Web 服务、构建 GUI 等的类。

如果要使用程序集中的类，必须将对该程序集的引用添加到项目中。然后可以在代码中添加 using 指令，将该程序集中命名空间内的项引入作用域，并在代码中访问它们。使用 Visual Studio 创建应用程序时，所选模板会自动包含对相应程序集的引用。要为 .NET Core 项目添加其他程序集的引用，请在 Visual Studio 中使用 NuGet 包管理器。你将在后面的章节中看到此过程。

> 注意 .NET Framework（与 .NET Core 相对）有其自己的“核心”程序集，名为 mscorlib.dll，其中包含许多与 System.Runtime.dll 中的类和方法看似相似的类和方法。但是，这两个程序集不同，不能互换。mscorlib 中的类和方法是 Windows 特定的实现，而 System.Runtime.dll 中的类和方法是跨平台的，旨在在 Windows、Linux 和 macOS 上运行。System.Runtime.dll 程序集目前不包含 mscorlib 中的所有功能。但是，你不应尝试将 mscorlib 程序集添加到 .NET Core 应用程序中。如果需要 Windows 特定的功能，请使用基于 .NET Framework 而非 .NET Core 的模板。如果所有这些听起来很技术化，请不要担心。Microsoft 正在努力统一这两组库。计划是在未来，.NET Core 和 .NET Framework 将被一个名为 .NET 的单一运行时和一组程序集所取代。

程序集与命名空间之间不一定存在 1:1 的对应关系。单个程序集可以包含在多个命名空间中定义的类，而单个命名空间可以跨越多个程序集。这一切起初听起来非常令人困惑，但你很快就会习惯。

### 注释代码

在 C# 代码中，你经常会看到后跟普通文本的两个正斜杠（//）。这些是注释。编译器会忽略它们，但对开发者非常有用，因为它们有助于记录程序实际在做什么。例如，请看下面的示例：

```
Console.ReadLine(); // Wait for the user to press the Enter key
```

编译器会跳过从两个斜杠到行尾的所有文本。你可以添加以正斜杠后跟星号（/*）开头的多行注释。编译器会跳过所有内容，直到找到星号后跟正斜杠序列（* /），这可能在许多行之后，如下所示：

```
/* This is a multi-line comment
All text is ignored by the compiler
until the closing comment sequence of characters */
```

建议你根据需要用尽可能多的有意义的注释来记录代码。你也可以使用注释临时禁用一行或多行代码，通常在测试或调试期间。

### 创建图形应用程序

到目前为止，你已使用 Visual Studio 2022 创建并运行了一个基本控制台应用程序。Visual Studio 2022 编程环境还包含创建 Windows 10 和 Windows 11 图形应用程序所需的一切。这些模板被称为通用 Windows 平台 (UWP) 应用，因为它们使你能够创建在任何运行 Windows 的设备上都能运行的应用，例如台式计算机、平板电脑和手机。你可以交互式设计 Windows 应用程序的用户界面 (UI)。然后，Visual Studio 2022 生成程序语句以实现你设计的用户界面。

Visual Studio 2022 为图形应用程序提供两种视图：代码和文本编辑器窗口（用于修改图形应用程序的代码和程序逻辑）和设计视图窗口（用于布局 UI）。你可以随时在两种视图之间切换。

在接下来的一组练习中，你将学习如何使用 Visual Studio 2022 创建图形应用程序。该程序将显示一个简单的窗体，其中包含一个用于输入姓名的框和一个按钮，选择该按钮后，将在消息框中显示个性化的问候语。

> 注意 如果要了解编写 UWP 应用的更多详细信息，本书第 IV 部分的章节提供了更多详细信息和指导。





### 在 Visual Studio 2022 中创建图形应用程序

- 1. 如果 Visual Studio 2022 仍从上一个练习保持打开状态，请打开 **文件** 菜单，选择 **新建**，并选择 **项目**。如果已关闭 Visual Studio，请启动它并选择 **创建新项目**。

- 2. 在 **创建新项目** 对话框中，在 **语言** 下拉列表框中选择 **C#**，在 **平台** 列表框中选择 **Windows**，并在 **项目类型** 下拉列表框中选择 **UWP**。选择 **空白应用(通用 Windows)** 模板，然后选择 **下一步**。

![](img/9e8943a8ec32fe260d556824a524bdf0_57_0.png)

- 3. 在 **配置新项目** 对话框中，输入以下值并选择 **创建**：

  - a. 将项目名称设置为 **HelloUWP**。
  - b. 在 **位置** 字段中，键入 C:\Users\YourName\Documents\Microsoft Press\VCSBS\Chapter 1\
  - c. 在 **解决方案** 下拉列表框中，选择 **创建新解决方案**。

> **注意** 仅当您之前在 Visual Studio 2022 中编辑过另一个应用程序时，**解决方案** 下拉列表框才会出现。如果您只是重新启动了 Visual Studio，则不会显示它。

  - d. 保持 **解决方案名称** 框设置为 **HelloUWP**
  - e. 确保 **将解决方案和项目放在同一目录中** 复选框未被选中。

将出现一个对话框，提示您指定应用程序将运行的 Windows 生成版本。较新的 Windows 生成版本提供更多且更新的功能。Microsoft 建议您始终选择最新的 Windows 生成版本作为目标版本，但如果您正在开发还需要在旧版本上运行的企业应用程序，请选择用户当前使用的最旧 Windows 版本作为最低版本。但是，不要自动选择最旧的 Windows 版本，因为这可能会限制应用程序可用的某些功能。

- 4. 接受默认值。（这些值可能与以下图像中显示的不同，具体取决于您在计算机上应用了哪些 Windows 更新。）

![](img/9e8943a8ec32fe260d556824a524bdf0_58_0.png)

- 5. 如果这是您第一次创建 UWP 应用程序，系统可能还会提示您为 Windows 启用开发者模式，并且会出现 Windows 设置屏幕。选择 **开发者模式**。

- 6. 将出现一个对话框，确认您确实想要执行此操作，因为它会绕过某些 Windows 安全功能。选择 **是**。Windows 将下载并安装开发者模式包，该包提供用于调试 UWP 应用程序的其他功能。

![](img/9e8943a8ec32fe260d556824a524bdf0_58_1.png)

> **注意** 从 Windows 商店外下载的外部应用程序可能会泄露个人数据并带来其他安全风险，但如果您要构建和测试自己的自定义应用程序，则有必要启用开发者模式。

- 7. 返回 Visual Studio。创建应用程序后，查看 **解决方案资源管理器** 窗格。
不要被应用程序模板的名称所迷惑。虽然它被称为 **空白应用**，但此模板实际上提供了多个文件并包含一些代码。例如，如果您展开 MainPage.xaml 文件夹，将找到名为 MainPage.xaml.cs 的 C# 文件。

- 8. 选择此文件以在 **代码和文本编辑器** 窗口中显示它。您将在此文件中添加应用程序的初始代码。

![](img/9e8943a8ec32fe260d556824a524bdf0_59_0.png)

- 9. 在 **解决方案资源管理器** 窗格中，双击 MainPage.xaml。
此文件包含 UI 的布局。**设计视图** 窗口显示此文件的两种表示形式。

> **提示** 关闭屏幕底部的 **输出** 和 **错误列表** 窗口，以便为显示 **设计视图** 窗口提供更多空间。

![](img/9e8943a8ec32fe260d556824a524bdf0_60_0.png)

默认情况下，顶部是一个描绘 Surface Book 屏幕的图形视图。您可以使用百分比下拉列表框（在前面的屏幕截图中突出显示）来放大和缩小。下方窗格包含使用 XAML 对此屏幕内容的描述。XAML 是一种类似 XML 的语言，UWP 应用程序使用它来定义窗体及其内容的布局。如果您了解 XML，XAML 应该看起来很熟悉。

> **注意** XAML 代表可扩展应用程序标记语言，是 UWP 应用程序用于定义应用程序 GUI 布局的语言。随着您在本书的练习中不断深入，将了解更多有关 XAML 的内容。

在深入之前，有必要解释一些术语。在传统的 Windows 应用程序中，UI 由一个或多个窗口组成，但在 UWP 应用中，相应的项目被称为页面。为了清晰起见，我将简单地使用统一术语 **窗体** 来指代这两个项目。但是，我将继续使用 **窗口** 一词来指代 Visual Studio 2022 IDE 中的项目，例如 **设计视图** 窗口。

在以下练习中，您将使用 **设计视图** 窗口向应用程序显示的窗体添加三个控件。您还将检查 Visual Studio 2022 自动生成的部分 C# 代码，以实现这些控件。

- 1. 选择 **设计视图** 窗口中窗体左侧边距上的 **工具箱** 选项卡。

![](img/9e8943a8ec32fe260d556824a524bdf0_61_0.png)

**工具箱** 将出现，显示您可以放置在窗体上的各种组件和控件。默认情况下，工具箱的 **常规** 部分被选中。它目前不包含任何控件。

- 2. 展开 **常见 XAML 控件** 部分。

此部分显示大多数图形应用程序使用的控件列表。

> **提示** **所有 XAML 控件** 部分显示更广泛的控件列表。

- 3. 在 **常见 XAML 控件** 部分中，选择 **TextBlock**。然后将 **TextBlock** 控件拖动到 **设计视图** 窗口中显示的窗体上。

![](img/9e8943a8ec32fe260d556824a524bdf0_62_0.png)

> **提示** 请务必选择 **TextBlock** 控件，而不是 **TextBox** 控件。如果您不小心将错误的控件放置在窗体上，可以通过在窗体上选择该项目并按 Delete 键来轻松删除它。

将 **TextBlock** 控件添加到窗体上（您稍后将把它移动到正确位置），**工具箱** 将从视图中消失。

> **提示** 如果您希望 **工具箱** 保持可见但不遮挡窗体的任何部分，请选择工具箱标题栏右端的 **自动隐藏** 按钮（看起来像一个图钉）。**工具箱** 将停靠在 Visual Studio 2022 窗口的左侧，**设计视图** 窗口将缩小以容纳它。（如果您使用的是低分辨率屏幕，可能会损失大量空间。）再次选择 **自动隐藏** 按钮会使 **工具箱** 再次消失。

- 4. 窗体上的 **TextBlock** 控件可能不在您想要的位置。您可以选择并拖动添加到窗体上的控件来重新定位它们。使用此技术，将 **TextBlock** 控件移动到窗体左上角附近。（对于此应用程序，精确位置并不关键。）在 **设计视图** 窗口中移动控件之前，您可能需要先单击控件外部取消选择，然后再次选择它。

下方窗格中窗体的 XAML 描述现在包括 **TextBlock** 控件，其属性包括由 **Margin** 属性控制的控件在窗体上的位置、由 **Text** 属性控制的控件显示的默认文本、由 **HorizontalAlignment** 和 **VerticalAlignment** 属性指定的控件显示文本的对齐方式，以及当文本超过控件宽度时是否应换行。

您的 **TextBlock** XAML 代码将类似于此（您的 **Margin** 属性值可能略有不同，具体取决于您在窗体上放置 **TextBlock** 控件的位置）：

```
<TextBlock HorizontalAlignment="Left" Margin="211,166,0,0" TextWrapping="Wrap" Text="TextBlock" VerticalAlignment="Top"/>
```

XAML 窗格和 **设计视图** 窗口之间存在双向关系。您可以编辑 XAML 窗格中的值，更改将反映在 **设计视图** 窗口中。例如，您可以通过修改 **Margin** 属性中的值来更改 **TextBlock** 控件的位置。

- 5. 在 **视图** 菜单上，选择 **属性** 窗口。（它是菜单中的倒数第二个项目。）

如果它尚未显示，**属性** 窗口将出现在屏幕右下角，**解决方案资源管理器** 窗格下方。您可以使用 **设计视图** 窗口下方的 XAML 窗格来指定控件的属性，但 **属性** 窗口提供了一种更方便的方式来修改窗体上项目以及项目中其他项目的属性。

**属性** 窗口是上下文敏感的，即它显示当前选定项目的属性。如果您选择 **设计视图** 窗口中显示的窗体（**TextBlock** 控件外部），您将看到 **属性** 窗口显示 **Grid** 元素的属性。如果您查看 XAML 窗格，应该会看到 **TextBlock** 控件包含在 **Grid** 元素中。所有窗体都包含一个控制显示项目布局的 **Grid** 元素；例如，您可以通过向 **Grid** 元素添加行和列来定义表格布局。






![](img/9e8943a8ec32fe260d556824a524bdf0_64_0.png)

- 6. 在“设计视图”窗口中，选择 TextBlock 控件。“属性”窗口显示 TextBlock 控件的属性。

- 7. 在“属性”窗口中，展开 TextBlock 控件的 Text 属性。将 FontSize 属性更改为 30 px 并按 Enter。该属性位于包含字体名称的下拉列表框旁边，该列表框将显示 Segoe UI。

![](img/9e8943a8ec32fe260d556824a524bdf0_64_1.png)

> 注意 前缀 px 表示字体大小以像素为单位。

- 8. 在“设计视图”窗口下方的 XAML 窗格中，检查定义 TextBlock 控件的文本。如果滚动到列表末尾，应能看到文本 FontSize="30"。使用“属性”窗口所做的任何更改都会自动反映在 XAML 定义中，反之亦然。

在 XAML 窗格中键入 FontSize 属性的值并将其更改为 36。“设计视图”窗口和“属性”窗口中 TextBlock 控件的文本字体大小将随之更改。

- 9. 在“属性”窗口中，检查 TextBlock 控件的其他属性。随意通过更改它们来进行实验，以查看其效果。请注意，在更改属性值时，这些属性会添加到 XAML 窗格中 TextBlock 控件的定义中。添加到窗体的每个控件都有一组默认的属性值，除非更改这些值，否则它们不会显示在 XAML 窗格中。

- 10. 将 **文本块** 控件的 **文本** 属性值从 **文本块** 更改为 **请输入您的姓名**。可以通过编辑 XAML 窗格中的 Text 元素或更改“属性”窗口中的值来实现此操作。（该属性位于“属性”窗口的“常规”部分中。）

- 11. 在“设计视图”窗口中选择窗体，然后再次显示“工具箱”。

- 12. 在“工具箱”中，选择并拖动 TextBox 控件到窗体上。将 TextBox 控件移动到 TextBlock 控件的正下方。

> 提示 在窗体上拖动控件时，对齐指示器会自动出现。这些指示器可提供快速的视觉提示，以确保控件整齐排列。您也可以手动编辑 XAML 窗格中的 Margin 属性，以将左边距设置为与 TextBlock 控件相同的值。

- 13. 在“设计视图”窗口中，将鼠标指针悬停在 TextBox 控件右边缘的句柄上。鼠标指针将变为双向箭头，指示可以调整控件大小。拖动 TextBox 控件的右边缘，直到其与上方 TextBlock 控件的右边缘对齐。如果看不到右边缘的句柄，请使用百分比下拉列表框控件进行缩放。

![](img/9e8943a8ec32fe260d556824a524bdf0_65_0.png)

- 14. 在选中 TextBox 控件的同时，在“属性”窗口顶部，将 Name 属性的值从 <No Name> 更改为 userName。还将 Text 属性的字体大小更改为 36 px，以与 TextBlock 控件匹配。

![](img/9e8943a8ec32fe260d556824a524bdf0_66_0.png)

> > 注意 您将在第 2 章“使用变量、运算符和表达式”中了解有关控件和变量命名规则的更多信息。

- 15. 再次显示“工具箱”。然后选择并拖动一个 Button 控件到窗体上，位于窗体上 TextBox 控件的右侧，使按钮的底部与文本框的底部水平对齐。

- 16. 在“属性”窗口中，将 Button 控件的 Name 属性更改为 ok，将字体大小设置为 36 px，并将 Content 属性（“属性”窗口的“常规”部分中）从 Button 更改为 OK，然后按 Enter。

- 17. 验证窗体上 Button 控件的标题是否更改为显示文本 OK。

- 18. 在“属性”窗口的“布局”部分中，将宽度更改为 120。窗体现在应类似于下图。

![](img/9e8943a8ec32fe260d556824a524bdf0_67_0.png)

> 注意 “设计视图”窗口左上角的下拉菜单可让您查看窗体在不同屏幕尺寸和分辨率下的呈现效果。在本示例中，已选择带有 3,000 x 2,000 分辨率的 13.5 英寸 Surface Book 的默认视图。在横向菜单右侧，两个按钮可让您在纵向视图和横向视图之间切换。

- 19. 在“生成”菜单上，选择“生成解决方案”，然后验证项目是否成功生成。

- 20. 确保“调试目标”下拉列表设置为“本地计算机”。（它可能默认为“设备”并尝试连接到 Windows 手机设备，在这种情况下，生成可能会失败。）然后，在“调试”菜单上，选择“开始调试”。

![](img/9e8943a8ec32fe260d556824a524bdf0_67_1.png)

应用程序应运行并显示您的窗体。窗体如下所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_68_0.png)

> 注意 在调试模式下运行 UWP 应用时，调试工具栏会出现在窗体顶部附近。您可以使用此工具栏跟踪用户在窗体中的导航方式，并监控窗体上控件内容的变化。暂时可以忽略此菜单；选择工具栏底部的双栏以将其最小化。

- 21. 在框中，用您的姓名覆盖现有文本，然后选择“确定”。

目前尚未发生任何情况。您需要添加一些代码来指示用户选择“确定”按钮时应发生什么，这正是您接下来要做的。

- 22. 返回 Visual Studio 2022。在“调试”菜单上，选择“停止调试”。

> 注意 您也可以选择“关闭”按钮（窗体右上角的 X）来关闭窗体、停止调试并返回 Visual Studio。

您已成功创建一个图形应用程序，而无需编写一行 C# 代码。它目前功能不多（您很快就需要编写一些代码），但 Visual Studio 2022 生成了大量代码来处理所有图形应用程序都必须执行的运行时任务，例如启动和显示窗口。在向应用程序添加自己的代码之前，了解 Visual Studio 为您生成了什么会很有帮助。以下部分介绍了这些自动生成的项目。

### 检查通用 Windows 平台应用

在“解决方案资源管理器”中，展开 MainPage.xaml 节点。将出现文件 MainPage.xaml.cs；双击此文件。窗体的以下代码将在“代码和文本编辑器”窗口中显示：

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Runtime.InteropServices.WindowsRuntime;
using Windows.Foundation;
using Windows.Foundation.Collections;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Data;
using Windows.UI.Xaml.Input;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Navigation;

// The Blank Page item template is documented at https://go.microsoft.com/fwlink/?LinkId=402352
//&cid=0x409

namespace HelloUWP
{
    /// <summary>
    /// An empty page that can be used on its own or navigated to within a Frame.
    /// </summary>
    public sealed partial class MainPage : Page
    {
        public MainPage()
        {
            this.InitializeComponent();
        }
    }
}
```

除了大量 using 指令以将大多数 UWP 应用使用的某些命名空间引入作用域之外，该文件还包含名为 MainPage 的类定义，但除此之外没什么内容。MainPage 类中有一小段称为构造函数的代码，它会调用名为 InitializeComponent 的方法。构造函数是与类同名的特殊方法。在创建类的实例时运行，可以包含用于初始化实例的代码。您将在第 7 章了解构造函数。

该类包含的代码远多于 MainPage.xaml.cs 文件中显示的几行代码，但其中大部分是根据窗体的 XAML 描述自动生成的，并且对您隐藏。此隐藏代码执行诸如创建和显示窗体以及在窗体上创建和定位各种控件等操作。

此时，您可能想知道 Main 方法在哪里，以及应用程序运行时如何显示窗体。请记住，在控制台应用程序中，Main 定义了程序的起始点。图形应用程序略有不同。





在“解决方案资源管理器”中，请注意另一个源文件：App.xaml。如果展开该文件的节点，你会看到另一个名为 App.xaml.cs 的文件。在 UWP 应用中，App.xaml 文件提供应用程序开始运行的入口点。如果在“解决方案资源管理器”中双击 App.xaml.cs，你应该会看到类似于以下的代码：

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Runtime.InteropServices.WindowsRuntime;
using Windows.ApplicationModel;
using Windows.ApplicationModel.Activation;
using Windows.Foundation;
using Windows.Foundation.Collections;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Data;
using Windows.UI.Xaml.Input;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Navigation;

namespace HelloWorldWP
{
    /// <summary>
    /// Provides application-specific behavior to supplement the default Application class.
    /// </summary>
    sealed partial class App : Application
    {
        /// <summary>
        /// Initializes the singleton application object.  This is the first line of authored code
        /// executed, and as such is the logical equivalent of main() or WinMain().
        /// </summary>
        public App()
        {
            this.InitializeComponent();
            this.Suspending += OnSuspending;
        }
        /// <summary>
        /// Invoked when the application is launched normally by the end user.  Other entry points
        /// will be used such as when the application is launched to open a specific file.
        /// </summary>
        /// <param name="e">Details about the launch request and process.</param>
        protected override void OnLaunched(LaunchActivatedEventArgs e)
        {
            Frame rootFrame = Window.Current.Content as Frame;
            // Do not repeat app initialization when the Window already has content,
            // just ensure that the window is active
            if (rootFrame == null)
            {
                // Create a Frame to act as the navigation context and navigate to the first page
                rootFrame = new Frame();
            }
            rootFrame.NavigationFailed += OnNavigationFailed;

            if (e.PreviousExecutionState == ApplicationExecutionState.Terminated)
            {
                // TODO: Load state from previously suspended application
            }

            // Place the frame in the current Window
            Window.Current.Content = rootFrame;

            if (e.PrelaunchActivated == false)
            {
                if (rootFrame.Content == null)
                {
                    // When the navigation stack isn't restored navigate to the first page,
                    // configuring the new page by passing required information as a navigation
                    // parameter
                    rootFrame.Navigate(typeof(MainPage), e.Arguments);
                }

                // Ensure the current window is active
                Window.Current.Activate();
            }
        }

        /// <summary>
        /// Invoked when Navigation to a certain page fails
        /// </summary>
        /// <param name="sender">The Frame which failed navigation</param>
        /// <param name="e">Details about the navigation failure</param>
        void OnNavigationFailed(object sender, NavigationFailedEventArgs e)
        {
            throw new Exception("Failed to load Page " + e.SourcePageType.FullName);
        }

        /// <summary>
        /// Invoked when application execution is being suspended. Application state is saved
        /// without knowing whether the application will be terminated or resumed with the contents
        /// of memory still intact.
        /// </summary>
        /// <param name="sender">The source of the suspend request.</param>
        /// <param name="e">Details about the suspend request.</param>
        private void OnSuspending(object sender, SuspendingEventArgs e)
        {
            var deferral = e.SuspendingOperation.GetDeferral();
            //TODO: Save application state and stop any background activity
            deferral.Complete();
        }
    }
}
```

这段代码的大部分由注释（以 `//` 开头的行）以及你暂时无需理解的其他语句组成，但关键元素位于 OnLaunched 方法中，该方法已加粗显示。当应用程序启动时，此方法会运行，方法中的代码会导致应用程序创建一个新的 Frame 对象，在此框架中显示 MainPage 窗体，然后激活它。在这个阶段，无需完全理解此代码的工作原理或这些语句的任何语法，但有必要简单意识到，应用程序启动运行时就是以这种方式显示窗体的。

### 向图形应用程序添加代码

现在你已经了解了一些图形应用程序的结构，是时候编写一些代码来让你的应用程序真正发挥作用了。在下一个练习中，你将编写在用户选择“确定”按钮时运行的 C# 代码。此代码将显示个性化的问候语，使用用户在 TextBox 控件中输入的名称。

#### 编写“确定”按钮的代码

- 1. 在“解决方案资源管理器”中双击 **MainPage.xaml** 文件，在“设计视图”窗口中打开窗体。
- 2. 在“设计视图”窗口中，选择窗体上的 **“确定”** 按钮将其选中。
- 3. 在“属性”窗口中，选择 **“事件处理程序”** 按钮。该按钮显示一个类似闪电的图标。

![](img/9e8943a8ec32fe260d556824a524bdf0_72_0.png)

“属性”窗口显示 **Button** 控件的事件名称列表。事件表示通常需要响应的重要操作，例如用户选择按钮。你可以编写自己的代码来执行此响应。

- 4. 在 Click 事件旁边的框中，键入 **okClick**，然后按 **Enter**。

MainPage.xaml.cs 文件将出现在“代码和文本编辑器”窗口中，并且一个名为 okClick 的新方法将被添加到 MainPage 类中。该方法如下所示：

```csharp
private void okClick(object sender, RoutedEventArgs e)
{
}
```

暂时不要过分担心此代码的语法；你将在第 3 章中了解有关方法的所有内容。

- 5. 向上滚动，将文件顶部列表中显示为粗体的以下 using 指令添加进去（省略号字符 [...] 表示为简洁起见省略了语句）：

```csharp
using System;
...
using Windows.UI.Xaml.Navigation;
using Windows.UI.Popups;
```

- 6. 返回到 okClick 方法，并添加此处以粗体显示的代码：

```csharp
private void okClick(object sender, RoutedEventArgs e)
{
    MessageDialog msg = new MessageDialog("Hello <userName.Text>");
    _ = msg.ShowAsync(); // Display the message box, but ignore the value returned
}
```

当用户选择“确定”按钮时，此代码将运行。同样，不要过分担心语法。只需确保你按所示精确复制代码，你将在接下来的几章中了解这些语句的含义。需要理解的关键是，第一条语句创建一个带有消息 "Hello <YourName>" 的 MessageDialog 对象，其中 <YourName> 是你在窗体上的 TextBox 控件中键入的名称。第二条语句显示 MessageDialog，使其出现在屏幕上。MessageDialog 类定义在 Windows.UI.Popups 命名空间中，这就是为什么你在第 5 步中添加它的原因。

**注意** ShowAsync() 方法返回一个值，但在此示例中，你并不关心这个值是什么。你只想使用该方法来显示消息。在这种情况下，语法 `_ =` 表示应丢弃该值。如果你省略这两个字符，代码仍然可以工作，但 Visual Studio 会显示警告。Visual Studio 通过在整个语句下方添加一条绿色波浪线来实现这一点。如果你将鼠标悬停在该行代码上，Visual Studio 会显示一条警告消息，内容为：“由于此调用未被等待，当前方法的执行将在调用完成之前继续。考虑对调用结果应用 'await' 运算符。表达式值从未被使用。” 实质上，这会提醒你，你的调用忽略了返回值，但你可能没有意识到这一点。在这种情况下，最好始终明确说明并强调你是故意忽略返回值的。此语法称为丢弃。

- 7. 选择“代码和文本编辑器”窗口上方的 MainPage.xaml 选项卡，以再次在“设计视图”窗口中显示窗体。

- 8. 在显示窗体 XAML 描述的下方窗格中，检查 Button 元素，但要小心不要更改任何内容。请注意，它现在包含一个名为 Click 的属性，该属性引用 okClick 方法。

```xml
<Button x:Name="ok" ... Click="okClick" />
```

- 9. 在“调试”菜单上，选择“开始调试”。





- 10. 当窗体出现时，在框中将现有文本替换为你的姓名，然后选择“确定”。

A message dialog appears displaying the following greeting:

![](img/9e8943a8ec32fe260d556824a524bdf0_74_0.png)

- 11. 在消息框中选择“关闭”。

- 12. 返回到 Visual Studio 2022。然后，在“调试”菜单上，选择“停止调试”。

#### 其他类型的图形应用程序

除了 UWP 应用，Visual Studio 2022 还允许你创建其他类型的图形应用程序。这些应用程序面向特定环境，不包含使其能够在多个平台上不做更改即可运行的适应性。

Visual Studio 2022 中提供的其他图形应用程序模板包括以下几种：

**WinUI3 应用** WinUI3 是用于构建图形应用程序的最新 API 和工具集。UWP 应用在受安全约束的沙盒中运行，这限制了部分可用功能。WinUI3 应用作为本机桌面应用运行，可完全访问 Windows 提供的所有功能。你可能会合理地问：“这本书为什么使用 UWP 而不是 WinUI3？”答案是，在撰写本书时，WinUI3 目前仍在开发中，尚未完全完成。使用 UWP 提供了一定程度的稳定性，而这是 WinUI3 目前尚不具备的，尽管我希望如果未来有新版本，会将本书中的所有代码和示例切换到 WinUI3！此外，微软已表示，WinUI3 的图形设计工具不会作为第一个版本的一部分提供，这意味着你将不得不手动开发用户界面——要么从头手动编写自己的 XAML 标记，要么使用各种 C# API。因此，为了保持简单，我选择在本书的大部分内容中继续使用 UWP；这不影响 C#，只影响你创建 UI 的方式。

**.NET MAUI 应用** MAUI 代表多平台应用程序用户界面（Multi-platform Application User Interface）。.NET MAUI 应用可以在 Windows 计算机和非 Windows 设备上运行。支持的操作系统包括 Android、macOS、iOS 和 iPadOS。使用 .NET MAUI，你可以构建可在多个平台上不做更改即可运行的移动和桌面应用，例如 Microsoft Surface 笔记本电脑、Mac Mini、iPhone 和 Android 平板电脑。.NET MAUI 超出了本书的范围，但其基础知识与构建 UWP 应用程序非常相似。你使用 XAML 定义用户界面，并使用 C# 编写应用程序逻辑。与 UWP 应用相比，可用控件存在一些差异，并且由于底层操作系统和设备功能的特性，应用程序结构也略有不同，但一旦你知道如何创建 UWP 应用程序，过渡到 .NET MAUI 应用相对简单。

**WPF 应用** WPF 代表 Windows Presentation Foundation。WPF 面向在 Windows 桌面上运行的应用程序，而非能够适应各种不同设备和外形规格的应用程序。它提供了一个基于矢量图形的功能极其强大的框架，使用户界面能够在不同屏幕分辨率之间平滑缩放。WPF 的许多关键功能在 UWP 应用程序中也可用，尽管 WPF 提供了仅适用于在强大桌面机上运行的应用程序的其他功能。

**Windows Forms 应用** 这是一个较旧的图形库，可追溯至 .NET Framework 的起源。正如其名称所示，Windows Forms 库旨在使用当时随 Windows 提供的图形设备接口（GDI）库构建更经典的基于窗体的应用程序。尽管此框架使用起来很快，但它既不提供 WPF 的功能和可扩展性，也不提供 UWP 的可移植性。

如果你正在构建图形应用程序，除非有充分的理由不这样做，否则我建议你选择 UWP 模板。

#### 摘要

在本章中，你学习了如何使用 Visual Studio 2022 创建、生成和运行应用程序。你创建了一个在控制台窗口中显示其输出的控制台应用程序，并创建了一个带有简单 GUI 的 UWP 应用程序。

- 如果你想继续学习下一章，请保持 Visual Studio 2022 运行，并转到第 2 章。

- 如果你想现在退出 Visual Studio 2022，请打开“文件”菜单并选择“退出”。如果 Windows 显示“保存”对话框，请选择“是”以保存项目。

### 快速参考

| To | Do this |
|---|---|
| 使用 .NET CLI 创建新控制台应用程序 | 在命令行上，运行以下命令来创建应用：dotnet new console。要生成并运行应用，请使用以下命令：dotnet run |
| 使用 Visual Studio 2022 创建新控制台应用程序 | 打开“文件”菜单，指向“新建”，然后选择“项目”以打开“创建新项目”对话框。选择 C# 语言、Windows 平台和控制台项目类型。选择“控制台应用程序”模板。在“配置新项目”对话框中，指定项目名称、位置和解决方案名称。在“位置”框中，指定项目文件的目录。在“其他信息”对话框中，选择 .NET 6.0 作为目标框架。 |
| 使用 Visual Studio 2022 创建新 UWP 应用 | 打开“文件”菜单，选择“新建”，然后选择“项目”以打开“创建新项目”对话框。选择 C# 语言、Windows 平台和 UWP 项目类型。选择“空白应用(通用 Windows)”模板。在“配置新项目”对话框中，指定项目名称、位置和解决方案名称。在“位置”框中，指定项目文件的目录。指定你希望应用能够运行的 Windows 版本。 |
| 生成应用程序 | 在“生成”菜单上，选择“生成解决方案”。 |
| 在调试模式下运行应用程序 | 在“调试”菜单上，选择“开始调试”。 |
| 不调试运行应用程序 | 在“调试”菜单上，选择“启动但不调试”。 |

## 使用变量、运算符和表达式

完成本章后，你将能够：

- 了解语句、标识符和关键字。
- 使用变量存储信息。
- 使用原始数据类型。
- 使用算术运算符，例如加号 (+) 和减号 (-)。
- 递增和递减变量。
- 声明隐式类型的局部变量。

第 1 章“欢迎使用 C#”介绍了如何使用 Microsoft Visual Studio 2022 编程环境生成和运行控制台程序和图形应用程序。本章将向你介绍 Microsoft Visual C# 语法和语义，包括语句、关键字和标识符。你将学习 C# 语言内置的原始类型以及每种类型所持有的值的特征。你还将了解如何声明和使用局部变量（仅在方法或另一小段代码中存在的变量），了解 C# 提供的算术运算符，了解如何使用运算符操作值，以及学习如何控制包含两个或多个运算符的表达式。

### 了解语句

语句是执行操作的命令，例如计算值并存储结果，或向用户显示消息。你将语句组合起来以创建方法。你将在第 3 章“编写方法和应用作用域”中了解更多有关方法的信息，但目前，可以将方法视为一系列命名的语句。在第 1 章中介绍的 Main 是方法的一个示例。

C# 中的语句遵循一组描述其格式和构造的明确定义的规则。这些规则统称为语法。（相比之下，语句 *所做的* 规范统称为 *语语义*。）最简单且最重要的 C# 语法规则之一规定，必须使用分号终止所有语句。例如，第 1 章演示了，如果没有终止分号，以下语句将无法编译：

```
Console.WriteLine("Hello, World!");
```

**提示** C# 是一种自由格式语言，这意味着空白字符（例如空格字符或新行）除了作为分隔符外无关紧要。换句话说，你可以随心所欲地以任何风格布局语句。但是，你应该采用简单且一致的布局风格，以使你的程序更易于阅读和理解。

在任何语言中编写优秀代码的诀窍是学习该语言的语法和语义，然后以自然且符合惯例的方式使用该语言。这种方法使你的程序更易于维护。（难以阅读的代码被称为 *混淆代码*。此类代码可能看起来很巧妙，但如果你或其他人稍后需要再次处理它，则会非常麻烦！）随着你深入学习本书，你将看到最重要的 C# 语句示例。

### 使用标识符

标识符是你用于标识程序中元素（例如命名空间、类、方法和变量）的名称。（你将很快了解变量。）在 C# 中，选择标识符时必须遵循以下语法规则：

- 只能使用字母（大写和小写）、数字和下划线字符。
- 标识符必须以字母或下划线开头。

例如，result_、_score、footballTeam 和 plan9 都是有效的标识符，而 result%、footballTeam$ 和 9plan 则不是。

**重要** C# 是区分大小写的语言。例如，footballTeam 和 FootballTeam 是两个不同的标识符。

### 识别关键字

C# 保留 77 个标识符供其自身使用。你不能将这些标识符用于自己的目的。这些标识符称为 *关键字*，每个都有特定含义。关键字示例包括



class、namespace 和 using。随着你阅读本书，将了解大多数 C# 关键字的含义。以下是关键字列表：

| abstract | do | in | protected | true |
| --- | --- | --- | --- | --- |
| as | double | int | public | try |
| base | else | interface | readonly | typeof |
| bool | enum | internal | ref | uint |
| break | event | is | return | ulong |
| byte | explicit | lock | sbyte | unchecked |
| case | extern | long | sealed | unsafe |
| catch | false | namespace | short | ushort |
| char | finally | new | sizeof | using |
| checked | fixed | null | stackalloc | virtual |
| class | float | object | static | void |
| const | for | operator | string | volatile |
| continue | foreach | out | struct | while |
| decimal | goto | override | switch | |
| default | if | params | this | |
| delegate | implicit | private | throw | |

> 提示 在 Visual Studio 2022 代码和文本编辑器窗口中，键入关键字时，它们会显示为蓝色。

C# 还使用以下标识符。这些标识符未被 C# 保留，这意味着你可以将这些名称用作自己的方法、变量和类的标识符，但如果可能，应尽量避免这样做，因为这可能会导致试图理解和维护你代码的其他开发人员感到困惑。

| add | global | select |
| --- | --- | --- |
| alias | group | remove |
| and | into | set |
| ascending | join | value |
| async | let | var |
| await | nameof | when |
| descending | not | where |
| dynamic | or | yield |
| from | orderby | |
| get | partial | |

### 使用变量

变量是存储值的位置。你可以将变量视为计算机内存中存储临时信息的盒子。你必须为程序中的每个变量赋予一个明确的名称，以便在其使用的上下文中唯一地标识它。

你使用变量的名称来引用它所持有的值。例如，如果要存储商店中商品的成本值，可以创建一个名为 cost 的变量，并将商品的成本存储在此变量中。稍后，如果引用 cost 变量，检索到的值将是你之前存储在那里的商品成本。

### 命名变量

你应该为变量采用命名约定，以帮助避免对已定义变量的混淆。如果你是项目团队的一员，有多个开发人员正在处理应用程序的不同部分，这一点尤其重要。一致的命名约定有助于避免混淆，并可以减少错误的范围。以下列表包含一些常规命名建议：

- 不要以下划线开头命名标识符。虽然在 C# 中这是合法的，但它可能会限制你的代码与使用其他语言（例如 Microsoft Visual Basic）构建的应用程序的互操作性。
- 不要创建仅大小写不同的标识符。例如，不要同时创建一个名为 myVar1 和另一个名为 MyVar1 的变量，因为很容易将两者混淆。此外，定义仅大小写不同的标识符可能会限制在与其他不区分大小写的语言（例如 Visual Basic）开发的应用程序中重用类的能力。
- 名称以小写字母开头。
- 在多单词标识符中，将第二个及每个后续单词的首字母大写。（这称为 camelCase 表示法。）
- 不要使用匈牙利命名法。（如果你是 Microsoft Visual C++ 开发人员，可能熟悉匈牙利命名法。如果你不知道什么是匈牙利命名法，不用担心！）

例如，score、footballTeam_score 和 Football1Team 都是有效的变量名，但仅推荐前两个。

### 声明变量

变量持有值。C# 可以存储和处理多种不同类型的值，例如整数、浮点数和字符串。声明变量时，必须指定它将持有的数据类型。

你在声明语句中声明变量的类型和名称。例如，以下语句声明名为 age 的变量持有 int（整数）值。和往常一样，必须用分号终止语句。

```
int age;
```

变量类型 int 是 C# 原始类型之一的名称，即整数，是一个整数。（你将在本章后面了解几种原始数据类型）

> 注意 如果你是 Visual Basic 程序员，应注意 C# 不允许隐式变量声明。在使用变量之前，必须显式声明所有变量。

声明变量后，可以为其赋值。以下语句将 age 赋值为 42。同样，请注意需要分号。

```
age = 42;
```

等号（=）是赋值运算符，它将右侧的值赋给左侧的变量。此次赋值后，你可以在代码中使用 age 变量来引用它所持有的值。下一条语句将 age 变量的值（42）写入控制台：

```
Console.WriteLine(age);
```

> 提示 如果将鼠标指针悬停在 Visual Studio 2022 代码和文本编辑器窗口中的变量上，屏幕提示将指示变量的类型。

### 指定数值

了解变量类型对变量可持有的数据及其处理方式的影响非常重要。例如，显而易见，数值变量不能持有诸如“Hello”之类的字符串值。但是，在某些情况下，赋给变量的值的类型并不总是明确的。

以字面量 42 为例。它是数值。此外，它是整数，可以直接将其赋给整数变量。但是，如果尝试将此值赋给非整数类型（例如浮点变量），会发生什么情况？答案是 C# 会静默地将整数值转换为浮点值。这相对无害，但不一定是良好做法。你应该指定你打算将字面量 42 视为浮点数，并没有错误地将其赋给错误类型的变量。可以通过在数值字面量后追加 F 后缀来实现，如下所示：

```
float myVar; // declare a floating-point variable
myVar = 42F; // assign a floating-point value to the variable
```

值 0.42 呢？这个表达式的类型是什么？答案是，与所有包含小数点的数值字面量一样，它实际上是双精度浮点数，简称 double。在下一节中，你将看到 double 的范围比 float 更大，精度更高。如果要将值 0.42 赋给 float，必须应用 F 后缀（C# 编译器坚持此要求）：

```
myVar = 0.42F;
```

C# 还有其他数值类型：长整数（范围比整数更大）和 decimal（可保存精确的十进制值）。（浮点数和双精度数在参与计算时可能会受到舍入和其他近似值的影响。）应使用 L 后缀将数值字面量赋给长整数，使用 M 后缀将数值字面量赋给 decimal。

这看起来可能是个小问题，但意外地将错误类型的值赋给变量，可能会让许多微妙的错误潜入程序。考虑一下，如果尝试执行涉及大量有效小数位的计算并将结果存储在 float 中，会发生什么。最坏的情况下，这可能导致数据截断，从而引起计算错误。例如，如果你的程序是一款空间探测器的导航应用程序，此类错误可能导致它完全错过火星，转而飞向太阳系更深处！

### 使用原始数据类型

C# 的数值类型，以及用于存储字符串、字符和布尔值的其他常见类型，统称为 *原始数据类型*。下表列出了最常用的原始数据类型及其可存储的值范围：

| 数据类型 | 描述 | 大小（位） | 范围 | 示例用法 |
| :--- | :--- | :--- | :--- | :--- |
| int | 整数 | 32 | –2^31 到 2^31 – 1 | int count; count = 42; |
| long | 整数（范围更大） | 64 | –2^63 到 2^63 – 1 | long wait; wait = 42L; |
| float | 浮点数 | 32 | –3.4 x 10^38 到 3.4 x 10^38 | float away; away = 0.42F; |
| double | 双精度（更精确）浮点数 | 64 | ±5.0 x 10^-324 到 ±1.7 x 10^308 | double trouble; trouble = 0.42; |
| decimal | 货币值 | 128 | 28 位有效数字 | decimal coin; coin = 0.42M; |
| string | 字符序列 | 每个字符 16 位 | 不适用 | string vest; vest = "forty two"; |
| char | 单个字符 | 16 | 单个字符 | char grill; grill = 'X'; |
| bool | 布尔值 | 8 | true 或 false | bool teeth; teeth = false; |





### 未赋值的局部变量

当你声明一个变量时，在为其赋值之前，它包含一个随机值。这种行为在 C 和 C++ 程序中是 bug 的丰富来源，这些程序创建了一个变量，并在赋值前意外地将其用作信息来源。

C# 不允许你使用未赋值的变量。在使用变量之前，必须先为其赋值；否则，你的程序将无法编译。此要求称为 *确定赋值规则*。例如，以下语句会生成编译时错误消息“使用未赋值的局部变量‘age’”，因为 `Console.WriteLine` 语句尝试显示未初始化变量的值：

```
int age;
Console.WriteLine(age); // compile-time error
```

### 显示原始数据类型值

在以下练习中，你将使用名为 PrimitiveDataTypes 的 C# 程序来演示几种原始数据类型的工作原理。

#### 显示原始数据类型值

- 1. 如果 Visual Studio 2022 已在运行，在“文件”菜单上，选择“打开”，然后选择“项目/解决方案”。

![](img/9e8943a8ec32fe260d556824a524bdf0_83_0.png)

如果 Visual Studio 2022 未在运行，请启动它，然后选择 **打开项目或解决方案**。

![](img/9e8943a8ec32fe260d556824a524bdf0_84_0.png)

“打开项目”对话框将打开。

- 2. 导航到“文档”文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 2\\PrimitiveDataTypes 文件夹。

- 3. 选择 PrimitiveDataTypes 解决方案文件，然后选择“打开”。

解决方案将加载，且“解决方案资源管理器”将显示 PrimitiveDataTypes 项目。

> **注意** 解决方案文件名带有 .sln 后缀，例如 PrimitiveDataTypes.sln。一个解决方案可以包含一个或多个项目。Visual C# 项目文件带有 .csproj 后缀。如果你打开的是项目而不是解决方案，Visual Studio 2022 会自动为其创建一个新的解决方案文件。如果你不了解此功能，这种情况可能会令人困惑，因为它可能导致你意外为同一项目生成多个解决方案。

- 4. 在“调试”菜单上，选择“开始调试”。这使应用程序能够比直接运行应用程序更轻松地捕获和报告错误。

![](img/9e8943a8ec32fe260d556824a524bdf0_85_0.png)

- 5. 在“选择数据类型”列表中，选择 **字符串**。

文本 _四十二_ 将出现在“示例值”框中。

- 6. 在“选择数据类型”列表中，选择 **整数**。

文本 _0_ 将出现在“示例值”框中，这表明显示 int 值的语句仍需编写。

- 7. 选择列表中的每种数据类型。确认 `double` 和 `bool` 类型的代码尚未实现；应用程序将结果显示为 _待办_。

- 8. 返回到 Visual Studio 2022，然后在“调试”菜单上选择“停止调试”。

或者，关闭窗口以停止调试。

### 在代码中使用原始数据类型

- 1. 在“解决方案资源管理器”中，展开 **PrimitiveDataTypes** 项目（如果尚未展开），然后双击 **MainPage.xaml**。

应用程序窗体将出现在“设计视图”窗口中。

> **提示** 如果屏幕不足以显示整个窗体，你可以在“设计视图”窗口中通过按 Ctrl+Alt-= 和 Ctrl+Alt+- 进行缩放，或者通过选择“设计视图”窗口左下角的“缩放”下拉列表中的大小来缩放。

- 2. 在 XAML 窗格中，向下滚动以找到 ListBox 控件的标记。此控件在窗体左侧显示数据类型列表。它如下所示（此文本中已删除某些属性以帮助提高可读性）：

```
<ListBox x:Name="type" ... SelectionChanged="typeSelectionChanged">
    <ListBoxItem:int/><ListBoxItem>
    <ListBoxItem:long/><ListBoxItem>
    <ListBoxItem:float/><ListBoxItem>
    <ListBoxItem:double/><ListBoxItem>
    <ListBoxItem:decimal/><ListBoxItem>
    <ListBoxItem:string/><ListBoxItem>
    <ListBoxItem:char/><ListBoxItem>
    <ListBoxItem:boolean/><ListBoxItem>
</ListBox>
```

ListBox 控件将每种数据类型显示为单独的 ListBoxItem。当应用程序运行时，如果用户在列表中选择一个项目，则会发生 SelectionChanged 事件（这有点类似于用户选择按钮时发生的 Click 事件，如第 1 章所示）。在这种情况下，ListBox 调用 typeSelectionChanged 方法。该方法在 MainPage.xaml.cs 文件中定义。

- 3. 在“视图”菜单上，选择“代码”。

“代码和文本编辑器”窗口将打开，显示 MainPage.xaml.cs 文件。

> **注意** 你也可以使用“解决方案资源管理器”访问代码。选择 MainPage.xaml 文件左侧的箭头以展开节点，然后双击 MainPage.xaml.cs。

- 4. 在“代码和文本编辑器”窗口中，找到 typeSelectionChanged 方法。

若要在项目中查找某个项，请打开“编辑”菜单，选择“查找和替换”，然后选择“快速查找”。一个快捷菜单将在“代码和文本编辑器”窗口的右上角打开。在此快捷菜单的文本框中，键入要查找的项的名称，然后选择“查找下一个”（文本框旁边的右箭头符号）。

![](img/9e8943a8ec32fe260d556824a524bdf0_87_0.png)

默认情况下，搜索不区分大小写。如果要执行区分大小写的搜索，请选择要搜索文本下方的 Aa（区分大小写）按钮。

而不是使用“编辑”菜单，你可以按 Ctrl+F 显示“快速查找”对话框。你还可以按 Ctrl+H 显示“快速替换”对话框。

作为使用“快速查找”的替代方法，你可以使用“代码和文本编辑器”窗口右上方的“类成员”下拉列表来查找类中的方法。此下拉列表显示类中的所有方法，以及类包含的变量和其他项。（你将在后面的章节中了解更多有关这些项的信息。）在下拉列表中，选择 typeSelectionChanged 方法；光标将直接移动到类中的 typeSelectionChanged 方法。

![](img/9e8943a8ec32fe260d556824a524bdf0_88_0.png)

如果你使用过其他语言进行编程，你可能可以猜出 typeSelectionChanged 方法的工作原理。如果不能，第 4 章“使用决策语句”将使此代码变得清晰。目前，你只需要理解的是，当用户在 ListBox 控件中选择一个项目时，该项目的详细信息会传递给此方法，然后该方法使用此信息来确定接下来发生什么。例如，如果用户选择 float 值，此方法会调用名为 showFloatValue 的另一个方法。

- 5. 向下滚动代码并找到 showFloatValue 方法，它如下所示：

```
private void showFloatValue()
{
    float floatVar;
    floatVar = 0.42F;
    value.Text = floatVar.ToString();
}
```

此方法的主体包含三条语句。

- 第一条语句声明一个名为 floatVar 的 float 类型变量。

- 第二条语句将值 0.42F 赋给 floatVar。

> **重要** 请记住，F 类型后缀指定 0.42 应被视为 float 值。如果忘记 F，则值 0.42 将被视为 double，你的程序将无法编译，因为在不编写额外代码的情况下，你不能将一种类型的值赋给另一种类型的变量。C# 在这方面非常严格。

- 第三条语句在窗体的值文本框中显示此变量的值。此语句需要你的关注。如第 1 章所示，在文本框中显示项的方法是设置其 Text 属性（你在第 1 章中通过使用 XAML 执行了此操作）。你也可以以编程方式执行此任务，这正是此处所做的。请注意，你可以使用与运行方法时相同的点表示法来访问对象的属性。（还记得第 1 章中的 Console.WriteLine 吗？）另外，你放入 Text 属性的数据必须是字符串而不是数字。如果尝试将数字赋给 Text 属性，你的程序将无法编译。幸运的是，.NET 库以 ToString 方法的形式提供了一些帮助。

.NET 库中的每种数据类型都有一个 ToString 方法。ToString 的目的是将对象转换为其字符串表示形式。showFloatValue 方法使用 float 变量 floatVar 对象的 ToString 方法来生成此变量值的字符串版本。然后，你可以安全地将此字符串赋给值文本框的 Text 属性。当你创建自己的数据类型和类时，可以定义自己的 ToString 方法实现来指定你的类应如何表示为字符串。你将在第 7 章“创建和管理类和对象”中了解更多有关创建自己的类的信息。

- 6. 在“代码和文本编辑器”窗口中，找到 showIntValue 方法：

```
private void showIntValue()
{
    value.Text = "to do";
}
```

当你在列表框中选择 int 类型时，将调用 showIntValue 方法。

- 7. 在 showIntValue 方法的开头，在左大括号后的新行上，添加以下以粗体显示的两条语句：

```
private void showIntValue()
{
    int intVar;
    intVar = 42;
    value.Text = "to do";
}
```

第一条语句创建一个名为 intVar 的变量，该变量可以保存 int 值。第二条语句将值 42 赋给此变量。





- 8. 在此方法的原始语句中，将字符串 "to do" 更改为 intVar.ToString(); 该方法现在应完全如下所示：

```csharp
private void showIntValue()
{
    int intVar;
    intVar = 42;
    value.Text = intVar.ToString();
}
```

- 9. 在“调试”菜单上，选择“开始调试”。窗体再次出现。

- 10. 在“选择数据类型”列表中，选择 int。确认“示例值”框中显示值 42。

- 11. 返回 Visual Studio，然后在“调试”菜单上，选择“停止调试”。

- 12. 在“代码和文本编辑器”窗口中，找到 showDoubleValue 方法。

- 13. 按以下代码中粗体所示，精确编辑 showDoubleValue 方法：

```csharp
private void showDoubleValue()
{
    double doubleVar;
    doubleVar = 0.42;
    value.Text = doubleVar.ToString();
}
```

这段代码与 showIntValue 方法类似，只不过它创建了一个名为 doubleVar 的变量，用于保存 double 类型的值，并将其赋值为 0.42。

- 14. 在“代码和文本编辑器”窗口中，找到 showBoolValue 方法。

- 15. 按以下内容精确编辑 showBoolValue 方法：

```csharp
private void showBoolValue()
{
    bool boolVar;
    boolVar = false;
    value.Text = boolVar.ToString();
}
```

同样，这段代码与前面的示例类似，只不过 boolVar 只能保存布尔值（true 或 false）。在此示例中，赋值为 false。

- 16. 在“调试”菜单上，选择“开始调试”。

- 17. 在“选择数据类型”列表中，选择 float、double 和 bool。每种情况下，都验证“示例值”框中是否显示正确的值。

- 18. 返回 Visual Studio，然后在“调试”菜单上，选择“停止调试”。

### 使用算术运算符

C# 支持你童年时学过的常规算术运算：加号（+）用于加法，减号（-）用于减法，星号（*）用于乘法，正斜杠（/）用于除法。符号 +、-、* 和 / 称为运算符，因为它们会对值进行“运算”以创建新值。在以下示例中，变量 moneyPaidToConsultant 最终保存的是 750（日薪）与 20（顾问受雇天数）的乘积：

```csharp
long moneyPaidToConsultant;
moneyPaidToConsultant = 750 * 20;
```

> **注意** 对运算符执行其功能的值称为操作数。在表达式 750 * 20 中，* 是运算符，750 和 20 是操作数。

### 运算符与类型

并非所有运算符都适用于所有数据类型。可对某个值使用的运算符取决于该值的类型。例如，你可以对 char、int、long、float、double 或 decimal 类型的值使用所有算术运算符。但是，除了加法运算符（+）之外，不能对 string 类型的值使用算术运算符，也不能将它们与 bool 类型的值一起使用。因此，以下语句不被允许，因为 string 类型不支持减法运算符（用一个字符串减去另一个字符串没有意义）：

```csharp
// compile-time error
Console.WriteLine("Gillingham" - "Forest Green Rovers");
```

但是，你可以使用 + 运算符来连接字符串值。需要小心，因为这可能会产生意外结果。例如，以下语句将向控制台写入 431（而不是 44）：

```csharp
Console.WriteLine("43" + "1");
```

> **提示** .NET 库提供了一个名为 Int32.Parse 的方法，如果需要对作为字符串保存的值执行算术计算，可以使用该方法将字符串值转换为整数。

### 字符串插值

C# 使许多用于连接字符串的 + 运算符用法变得过时。

字符串连接的常见用途是生成包含变量值的字符串值。例如，请考虑以下语句：

```csharp
string username = "John";
string message = "Hello " + username;
```

字符串插值允许你改用以下语法：

```csharp
string username = "John";
string message = $"Hello {username}";
```

字符串开头的 $ 符号表示这是一个插值字符串，并且 { 和 } 字符之间的任何表达式都应被求值，并将结果替换到其位置。如果没有前导 $ 符号，字符串 {username} 将被视为文本。

与使用 + 运算符相比，字符串插值效率更高；使用 + 运算符进行字符串连接可能会占用大量内存，这是因为 .NET 库处理字符串的方式。字符串插值也可以说更易读且不易出错。

还应注意，算术运算结果的类型取决于所用操作数的类型。例如，表达式 5.0 / 2.0 的值为 2.5；两个操作数的类型都是 double，因此结果的类型也是 double。（请记住，在 C# 中，带小数点的文本数字始终是 double 而不是 float，以尽可能保持精度。）但是，表达式 5 / 2 的值为 2。在此情况下，两个操作数的类型都是 int，因此结果的类型也是 int。在类似情况下，C# 始终向零舍入。

如果混合操作数的类型，情况会稍微复杂一些。例如，表达式 5/2.0 由一个 int 和一个 double 组成。C# 编译器会检测到这种不匹配，并生成代码，在执行操作之前将 int 转换为 double。因此，操作的结果是 double（2.5）。但是，虽然这样可行，但以这种方式混合类型被视为不良实践。

C# 还支持一个不太常见的算术运算符：余数（或模）运算符，由百分号（%）表示。x % y 的结果是将整数值 x 除以整数值 y 后的整数余数。例如，9 % 2 是 1，因为 9 除以 2 等于 4，余数为 1。

> **注意** 如果你熟悉 C 或 C++，则知道在这些语言中不能对 float 或 double 值使用余数运算符。但是，C# 放宽了此规则。余数运算符适用于所有数值类型，结果不一定是整数。例如，表达式 7.0 % 2.4 的结果是 2.2。

### 数值类型与无限值

在 C# 中，还有其他你应该了解的数字特性。例如，将任何数字除以零的结果是无穷大，这超出了 int、long 和 decimal 类型的范围；因此，计算 5 / 0 之类的表达式会导致错误。但是，double 和 float 类型有一个可以表示无穷大的特殊值，表达式 5.0 / 0.0 的值为 Infinity。此规则的唯一例外是表达式 0.0 / 0 的值。通常，如果将零除以任何数，结果为零，但如果将零除以零，结果为无穷大。表达式 0.0 / 0.0 会导致一个悖论；该值必须同时为零和无穷大。C# 为这种情况提供了另一个特殊值，称为 NaN，即“非数字”。因此，如果计算 0.0 / 0.0，结果为 NaN。

NaN 和 Infinity 会在表达式中传播。如果计算 10 + NaN，结果为 NaN；如果计算 10 + Infinity，结果为 Infinity。表达式 Infinity * 0 的值为 NaN。

### 检查算术运算符

以下练习演示如何在 int 值上使用算术运算符。

### 运行 MathOperators 项目

- 1. 如果 Visual Studio 2022 未运行，请启动它。

- 2. 打开 MathOperators 解决方案，位于你“文档”文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 2\\ MathOperators 文件夹中。

- 3. 在“调试”菜单上，选择“开始调试”。

将出现以下窗体：

![](img/9e8943a8ec32fe260d556824a524bdf0_93_0.png)

- 4. 在“左操作数”框中，键入 54。

- 5. 在“右操作数”框中，键入 13。

现在可以将任何运算符应用于文本框中的值。

- 6. 选择“- 减法”选项，然后选择“计算”。

“表达式”框中的文本将更改为 54 - 13，但“结果”框中出现的值为 0。这显然是错误的。

- 7. 选择“/ 除法”选项，然后选择“计算”。

“表达式”框中的文本将更改为 54/13，再次出现值为 0 的“结果”框。

- 8. 选择“% 余数”选项，然后选择“计算”。

“表达式”框中的文本将更改为 54 % 13，但再次在“结果”文本框中出现值为 0。测试其他数字和运算符的组合；你会发现它们目前都产生值为 0。

> **注意** 如果在任一操作数框中键入非整数值，应用程序会检测到错误并显示消息“Input string was not in a correct format.”。你将在第 6 章“管理错误和异常”中了解有关如何捕获和处理错误和异常的更多信息。

- 9. 完成后，返回 Visual Studio，然后在“调试”菜单上，选择“停止调试”。

如你所料，MathOperators 应用程序目前未实现任何计算。在下一个练习中，你将纠正此问题。




- 1. 在设计视图窗口中显示 MainPage.xaml 窗体。(在解决资源管理器中，在 MathOperators 项目中，打开文件 MainPage.xaml。)

![](img/9e8943a8ec32fe260d556824a524bdf0_95_0.png)

文档大纲窗口出现，显示窗体上控件的名称和类型。文档大纲窗口提供了一种简单的方法来定位和选择复杂窗体上的控件。控件按层次结构排列，从构成窗体的 Page 开始。如第 1 章中所述，通用 Windows 平台 (UWP) 应用页面包含一个 Grid 控件，其他控件放置在此 Grid 中。如果在文档大纲窗口中展开 Grid 节点，则会显示其他控件，从另一个 Grid 开始（外部 Grid 充当框架，内部 Grid 包含窗体上可见的控件）。如果展开内部 Grid，可以看到窗体上的每个控件。

![](img/9e8943a8ec32fe260d556824a524bdf0_96_0.png)

如果选择其中任何控件，则在设计视图窗口中会突出显示相应的元素。同样，如果在设计视图窗口中选择控件，则在文档大纲窗口中会选择相应的控件。(要查看此操作，请通过取消选择文档大纲窗口右上角的“自动隐藏”按钮来固定文档大纲窗口。)

- 3. 在窗体上，选择用户输入数字的两个 TextBox 控件。在文档大纲窗口中，验证它们分别命名为 lhsOperand 和 rhsOperand。窗体运行时，这些控件各自的 Text 属性保存用户输入的值。

- 4. 在窗体底部附近，验证用于显示正在计算的表达式的 TextBlock 控件命名为 expression，以及用于显示计算结果的 TextBlock 控件命名为 result。

- 5. 关闭文档大纲窗口。

- 6. 在“视图”菜单上，选择“代码”以在代码和文本编辑器窗口中显示 MainPage.xaml.cs 文件的代码。

- 7. 在代码和文本编辑器窗口中，找到 addValues 方法。它如下所示：

```
private void addValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;
    // TODO: Add rhs to lhs and store the result in outcome
    expression.Text = $"({lhsOperand.Text}) + ({rhsOperand.Text})";
    result.Text = outcome.ToString();
}
```

此方法的主体包含六条语句：

  - 此方法中的第一条语句声明一个名为 lhs 的 int 变量，并使用用户在 lhsOperand 框中输入的值对应的整数对其进行初始化。请记住，TextBox 控件的 Text 属性包含字符串，但 lhs 是 int，因此在将其赋值给 lhs 之前，必须先将此字符串转换为整数。int 数据类型提供 int.Parse 方法，它正是用于此目的。

  - 第二条语句声明一个名为 rhs 的 int 变量，并将其初始化为 rhsOperand 框中的值（转换为 int 后）。

  - 第三条语句声明一个名为 outcome 的 int 变量。

  - 第四条语句由一条注释组成，该注释指出需要将 rhs 加到 lhs 并将结果存储在 outcome 中。这是你需要实现的缺失代码部分，将在下一步中完成。

  - 第五条语句使用字符串插值构建一个指示正在执行的计算的字符串，并将结果赋值给 expression.Text 属性。这会导致该字符串出现在窗体的 Expression 框中。

  - 第六条语句通过将计算结果赋值给结果框的 Text 属性来显示计算结果。请记住，Text 属性是字符串，而计算结果是 int，因此在将其赋值给 Text 属性之前，必须先将 int 转换为字符串。请回顾，int 类型的 ToString 方法正是用于此目的。

- 8. 在 addValues 方法中间的注释下方，添加以下语句（此处以粗体显示）：

```
private void addValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;
    // TODO: Add rhs to lhs and store the result in outcome
    outcome = lhs + rhs;
    expression.Text = $"({lhsOperand.Text}) + ({rhsOperand.Text})";
    result.Text = outcome.ToString();
}
```

此语句计算表达式 lhs + rhs 并将结果存储在 outcome 中。

- 9. 检查 subtractValues 方法。你会发现它遵循类似的模式。此处需要添加语句以计算 lhs 减去 rhs 的结果并将其存储在 outcome 中。向此方法添加以下语句（以粗体显示）：

```csharp
private void subtractValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;
    // TODO: Subtract rhs from lhs and store the result in outcome
    outcome = lhs - rhs;
    expression.Text = $"({lhsOperand.Text}) - ({rhsOperand.Text})";
    result.Text = outcome.ToString();
}
```

- 10. 检查 multiplyValues、divideValues 和 remainderValues 方法。同样，它们都缺少执行指定计算的关键语句。向这些方法添加适当的语句（以粗体显示）：

```csharp
private void multiplyValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;
    // TODO: Multiply lhs by rhs and store the result in outcome
    outcome = lhs * rhs;
    expression.Text = $"({lhsOperand.Text}) * ({rhsOperand.Text})";
    result.Text = outcome.ToString();
}
```

```csharp
private void divideValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;
    // TODO: Divide lhs by rhs and store the result in outcome
    outcome = lhs / rhs;
    expression.Text = $"({lhsOperand.Text}) / ({rhsOperand.Text})";
    result.Text = outcome.ToString();
}
```

```csharp
private void remainderValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;
    // TODO: Calculate the remainder after dividing lhs by rhs and store the result in outcome
    outcome = lhs % rhs;
    expression.Text = $"({lhsOperand.Text}) % ({rhsOperand.Text})";
    result.Text = outcome.ToString();
}
```

- 1. 在 **调试** 菜单上，选择 **开始调试** 以生成并运行应用程序。

- 2. 在 **左操作数** 框中键入 **54**，在 **右操作数** 框中键入 **13**，选择 **+ 加法** 选项，然后选择 **计算**。

  值 **67** 应出现在结果框中。

- 3. 选择 **- 减法** 选项，然后选择 **计算**。验证结果现在为 **41**。

- 4. 选择 **\* 乘法** 选项，然后选择 **计算**。验证结果现在为 **702**。

- 5. 选择 **/ 除法** 选项，然后选择 **计算**。验证结果现在为 **4**。

  在现实生活中，54/13 是 4.153846 循环小数，但这并非现实生活；这是 C# 执行整数除法。当用一个整数除以另一个整数时，得到的答案是一个整数，如前所述。

- 6. 选择 **% 余数** 选项，然后选择 **计算**。验证结果现在为 **2**。

  在处理整数时，54 除以 13 后的余数是 2：(54 – (54/13) * 13) 等于 2。这是因为计算在每个阶段都向下取整为整数。（如果告诉我的文法学校数学老师 (54/13) * 13 不等于 54，他会震惊不已！）

- 7. 返回 Visual Studio 并停止调试。

### 控制优先级

优先级控制表达式中运算符的求值顺序。请考虑使用 + 和 * 运算符的以下表达式：

```
2 + 3 * 4
```

此表达式可能存在歧义：是先执行加法还是先执行乘法？运算顺序很重要，因为它会改变结果：

- 如果先执行加法，然后执行乘法，则加法的结果 (2 + 3) 构成 * 运算符的左操作数，整个表达式的结果是 5 * 4，即 20。
- 如果先执行乘法，然后执行加法，则乘法的结果 (3 * 4) 构成 + 运算符的右操作数，整个表达式的结果是 2 + 12，即 14。

在 C# 中，乘法运算符 (*, / 和 %) 的优先级高于加法运算符 (+ 和 -)，因此在诸如 2 + 3 * 4 之类的表达式中，先执行乘法，然后执行加法。因此，2 + 3 * 4 的答案是 14。




你可以使用括号来覆盖优先级，并强制操作数以不同的方式绑定到运算符。例如，在以下表达式中，括号强制 2 和 3 绑定到 + 运算符（得到 5），此加法的结果作为 * 运算符的左操作数，从而产生值 20：

```
(2 + 3) * 4
```

> 注意 括号或圆括号指的是 ( )。花括号或大括号指的是 { }。方括号指的是 [ ]。

### 使用结合性求值表达式

运算符优先级只是故事的一半。当表达式中包含不同但优先级相同的运算符时会发生什么？这时结合性就变得很重要了。结合性是指对运算符的操作数求值的方向（左或右）。请考虑以下使用 / 和 * 运算符的表达式：

```
4 / 2 * 6
```

乍一看，这个表达式可能存在歧义。你是先执行除法还是先执行乘法？两个运算符的优先级相同（它们都是乘法运算符），但表达式中运算符应用的顺序很重要，因为你可能会得到两种不同的结果：

- 如果先执行除法，除法的结果 (4 / 2) 构成 * 运算符的左操作数，整个表达式的结果为 (4 / 2) * 6，即 12。
- 如果先执行乘法，乘法的结果 (2 * 6) 构成 / 运算符的右操作数，整个表达式的结果为 4 / (2 * 6)，即 4 / 12。

在这种情况下，运算符的结合性决定了表达式的求值方式。* 和 / 运算符都是左结合的，这意味着操作数从左到右求值。在这种情况下，4 / 2 会在乘以 6 之前求值，结果为 12。

### 结合性与赋值运算符

在 C# 中，等号 (=) 是一个运算符。所有运算符都根据其操作数返回一个值。赋值运算符 = 也不例外。它接受两个操作数：右侧的操作数被求值，然后存储在左侧的操作数中。赋值运算符的值是赋给左操作数的值。例如，在以下赋值语句中，赋值运算符返回的值是 10，这也是赋给变量 myInt 的值：

```
int myInt;
myInt = 10; // value of assignment expression is 10
```

到此，你可能会觉得这都很精妙且深奥，但那又如何呢？嗯，因为赋值运算符返回一个值，你可以将这个相同的值与另一个赋值语句结合使用，如下所示：

```
int myInt;
int myInt2;
myInt2 = myInt = 10;
```

赋给变量 myInt2 的值就是赋给 myInt 的值。赋值语句将相同的值赋给两个变量。如果你想将多个变量初始化为相同的值，这种技术很有用。它可以让任何阅读你代码的人都非常清楚，所有变量都必须具有相同的值：

```
myInt5 = myInt4 = myInt3 = myInt2 = myInt = 10;
```

从这段讨论中，你可能推断出赋值运算符是从右到左结合的。最右边的赋值首先发生，赋值从右到左通过变量传播。如果任何变量之前有值，它将被当前正在赋的值覆盖。

不过，你应该谨慎对待这种结构。新 C# 程序员常犯的一个错误是试图将这种赋值运算符的用法与变量声明结合起来。例如，你可能期望以下代码创建并初始化三个具有相同值（10）的变量：

```
int myInt, myInt2, myInt3 = 10;
```

这是合法的 C# 代码（因为它可以编译）。它的作用是声明变量 myInt、myInt2 和 myInt3，并将 myInt3 初始化为值 10。但是，它不会初始化 myInt 或 myInt2。如果你尝试在类似以下的表达式中使用 myInt 或 myInt2：

```
myInt3 = myInt / myInt2;
```

编译器会生成以下错误：

```
Use of unassigned local variable 'myInt'
Use of unassigned local variable 'myInt2'
```

### 递增和递减变量

如果你想给变量加 1，可以使用 + 运算符，如下所示：

```
count = count + 1;
```

但是，给变量加 1 是如此常见，以至于 C# 专门为此提供了自己的运算符：++ 运算符。要使变量 count 加 1，可以编写以下语句：

```
count++;
```

同样，C# 提供了 -- 运算符，你可以用它从变量中减去 1，如下所示：

```
count--;
```

++ 和 -- 运算符是一元运算符，意味着它们只接受一个操作数。它们共享相同的优先级，并且都是左结合的。

### 前缀和后缀

递增 (++) 和递减 (--) 运算符不寻常的地方在于，你可以将它们放在变量之前或之后。将运算符符号放在变量之前称为运算符的 *前缀形式*，将运算符符号放在变量之后称为 *后缀形式*。以下是示例：

```
count++; // postfix increment
++count; // prefix increment
count--; // postfix decrement
--count; // prefix decrement
```

无论你使用 ++ 或 -- 运算符的前缀形式还是后缀形式，对被递增或递减的变量都没有区别。例如，如果你写 count++，count 的值会增加 1，如果你写 ++count，count 的值也会增加 1。知道这一点，你可能会好奇为什么要有两种写同一件事的方法。要理解答案，你必须记住 ++ 和 -- 是运算符，而所有运算符都用于求值一个具有值的表达式。count++ 返回的值是递增发生前 count 的值，而 ++count 返回的值是递增发生后 count 的值。以下是示例：

```
int x;
x = 42;
Console.WriteLine(x++); // x is now 43, 42 written out
x = 42;
Console.WriteLine(++x); // x is now 43, 43 written out
```

记住哪个操作数起什么作用的方法是查看前缀或后缀表达式中元素（操作数和运算符）的顺序。在表达式 x++ 中，变量 x 首先出现，因此在 x 递增之前，其值被用作表达式的值。在表达式 ++x 中，运算符首先出现，因此在 x 的值作为结果求值之前，先执行其操作。

这些运算符最常用于 while 和 do 语句，这些语句将在第 5 章“使用复合赋值和迭代语句”中介绍。如果你是单独使用递增和递减运算符，请坚持使用后缀形式并保持一致。

### 声明隐式类型局部变量

本章前面，你了解到声明变量需要指定数据类型和标识符，如下所示：

```
int myInt;
```

还提到，在尝试使用变量之前，应该先给变量赋值。你可以在同一语句中声明并初始化变量，如下所示：

```
int myInt = 99;
```

或者，你甚至可以这样做，假设 myOtherInt 是一个已初始化的整数变量：

```
int myInt = myOtherInt * 99;
```

请记住，你赋给变量的值必须与变量的类型相同。例如，你只能将 int 值赋给 int 变量。C# 编译器可以快速确定用于初始化变量的表达式的类型，并指示它是否与变量的类型匹配或不匹配。

你也可以要求 C# 编译器从表达式中推断变量的类型，并在声明变量时使用 var 关键字代替类型，如下所示：

```
var myVariable = 99;
var myOtherVariable = "Hello";
```

变量 myVariable 和 myOtherVariable 被称为隐式类型变量。var 关键字导致编译器从用于初始化变量的表达式的类型中推断变量的类型。在这些示例中，myVariable 是 int，myOtherVariable 是 string。但是，重要的是要理解，这仅是声明变量的一种便利。变量声明后，你只能向其赋予推断类型的值。例如，你不能在程序后面向 myVariable 赋予 float、double 或 string 值。你还应该理解，只有在提供表达式来初始化变量时，才能使用 var 关键字。以下声明是非法的，会导致编译错误：`var yetAnotherVariable; // Error - compiler cannot infer type`

重要 如果你过去使用过 Visual Basic 编程，可能熟悉 Variant 类型，可以用它在变量中存储任何类型的值。我在此强调，你应该忘记使用 Visual Basic 编程时关于 Variant 变量所学的一切。尽管关键字看起来相似，var 和 Variant 的含义完全不同。在 C# 中使用 var 关键字声明变量时，你赋给变量的值的类型不能改变，必须与用于初始化变量的类型一致。

如果你是个纯粹主义者，此刻可能正咬牙切齿，纳闷 C# 这样一门精巧语言的设计师为什么要允许 var 这样的功能混入。毕竟，这听起来像是程序员极度懒惰的借口，会让理解程序在做什么或追踪 bug 变得更加困难（甚至还可能轻易地在你的代码中引入新的 bug）。然而，var 在 C# 中有其非常合理的用途，随着你阅读后面的许多章节，就会明白这一点。不过，目前我们将继续使用显式类型变量，除非隐式类型成为必需。

### 总结

在本章中，你学习了如何创建和使用变量，并了解了 C# 中可用于变量的一些常见数据类型。你还学习了标识符。此外，你使用了多个运算符来构建表达式，并了解了运算符的优先级和结合性如何决定表达式的求值方式。





- 如果要继续学习下一章，请保持 Visual Studio 2022 运行，然后转到第 3 章。

- 如果要立即退出 Visual Studio 2022，在“文件”菜单上，选择“退出”。如果看到“保存”对话框，请选择“是”并保存项目。

### 快速参考

| 要执行的操作 | 操作方法 |
| :--- | :--- |
| 声明变量 | 写入数据类型的名称，后跟变量名，后跟分号。例如：`int outcome;` |
| 声明变量并赋予初始值 | 写入数据类型的名称，后跟变量名，后跟赋值运算符和初始值。以分号结束。例如：`int outcome = 99;` |
| 更改变量的值 | 在左侧写入变量名，后跟赋值运算符，后跟计算新值的表达式，后跟分号。例如：`outcome = 42;` |
| 生成变量中值的字符串表示形式 | 调用变量的 `ToString` 方法。例如：`int intVar = 42; string stringVar = intVar.ToString();` |
| 将字符串转换为 int | 调用 `System.Int32.Parse` 方法。例如：`string stringVar = "42"; int intVar = System.Int32.Parse(stringVar);` |
| 重写运算符优先级 | 在表达式中使用括号以强制求值顺序。例如：`(3 + 4) * 5` |
| 将相同值赋给多个变量 | 使用列出所有变量的赋值语句。例如：`myInt4 = myInt3 = myInt2 = myInt = 10;` |
| 递增或递减变量 | 使用 `+=` 或 `-=` 运算符。例如：`count++;` |

## 编写方法和应用作用域

完成本章后，您将能够：

- 声明方法，向方法传递信息，并从方法返回信息。
- 调用方法。
- 定义局部作用域和类作用域。
- 使用集成调试器在方法运行时进入和退出方法。
- 将可选参数和命名参数与方法一起使用。

在第 2 章“使用变量、运算符和表达式”中，您学习了如何声明变量、如何使用运算符创建表达式，以及优先级和结合性如何控制包含多个运算符的表达式的求值方式。在本章中，您将了解方法。您将看到如何声明和调用方法，如何使用参数和自变量向方法传递信息，以及如何使用 return 语句从方法返回信息。您还将看到如何使用 Microsoft Visual Studio 2022 集成调试器进入和退出方法。当您需要跟踪方法的执行（因为方法的运行结果不完全符合您的预期）时，此信息很有用。最后，您将学习如何声明接受可选参数的方法，以及如何使用命名参数调用方法。

### 创建方法

方法是一组命名的语句。如果您以前使用过 C、C++ 或 Microsoft Visual Basic 等语言进行编程，您会发现方法类似于函数或子程序。

方法具有名称和主体。方法名称应是一个有意义的标识符，用于指示方法的总体目的（例如 calculateIncomeTax）。方法主体包含调用方法时要运行的实际语句。此外，方法可以接收一些用于处理的数据，并可以返回信息，这通常是处理的结果。方法是一种基本且强大的机制。

### 声明方法

声明 C# 方法的语法如下：

```
returnType methodName( parameterList )
{
    // method body statements go here
}
```

以下是构成声明的各个元素的说明：

- **returnType** 是类型的名称，指定方法作为其处理结果返回的信息类型。这可以是任何类型，例如 `int` 或 `string`。如果您编写的方法不返回值，则必须使用关键字 `void` 代替返回类型。

- **methodName** 是用于调用方法的名称。方法名称遵循与变量名称相同的标识符规则。例如，`addValues` 是有效的方法名，而 `addValues` 不是。目前，您应遵循方法名称的 CamelCase 约定——例如，`displayCustomer`。

- **parameterList** 是可选的，描述您可以传递给方法进行处理的信息的类型和名称。您在开括号和闭括号 `( )` 之间编写参数，就像声明变量一样，先写类型名，后写参数名。如果您编写的方法有两个或更多参数，则必须用逗号将它们分隔开。

方法主体语句是调用方法时运行的代码行。它们位于开括号和闭括号 `{ }` 之间。

> **重要** 如果您使用 C、C++ 或 Visual Basic 进行编程，应注意 C# 不支持全局方法。您必须将所有方法编写在类中；否则，您的代码将无法编译。

以下是名为 `addValues` 的方法的定义，它返回 `int` 结果，并带有两个 `int` 参数 `leftHandSide` 和 `rightHandSide`：

```
int addValues(int leftHandSide, int rightHandSide)
{
    // ...

    // method body statements go here
    // ...
}
```

> **注意** 必须显式指定任何参数的类型和方法的返回类型。不能使用 `var` 关键字。

以下是名为 showResult 的方法的定义，它不返回值，并带有一个名为 answer 的单个 int 参数：

```
void showResult(int answer)
{
    // ...
}
```

请注意使用 void 关键字来指示该方法不返回任何内容。

> **重要** 如果您熟悉 Visual Basic，请注意 C# 不使用不同的关键字来区分返回值的方法（函数）和不返回值的方法（过程或子程序）。您必须始终指定返回类型或 void。

### 从方法返回数据

如果希望方法返回信息（即，其返回类型不是 void），则必须在方法主体的处理末尾包含 return 语句。return 语句由关键字 return 后跟指定返回值的表达式和分号组成。表达式的类型必须与方法声明中指定的类型相同。例如，如果方法返回 int，则 return 语句必须返回 int；否则，程序将无法编译。以下是带有 return 语句的方法示例：

```
int addValues(int leftHandSide, int rightHandSide)
{
    // ...
    return leftHandSide + rightHandSide;
}
```

return 语句通常位于方法末尾，因为它会导致方法结束并将控制权返回到调用方法的语句（如本章后面所述）。return 语句之后出现的任何语句都不会执行。（如果在 return 语句后放置语句，编译器会警告您。）

如果不希望方法返回信息（即，其返回类型为 void），可以使用 return 语句的变体来立即退出方法。编写关键字 return，后面紧跟分号。例如：

```
void showResult(int answer)
{
    // display the answer
    Console.WriteLine("The answer is {answer}");
    return;
}
```

如果方法不返回任何内容，也可以省略 return 语句，因为当执行到达方法末尾的闭括号时，方法会自动结束。虽然这种做法很常见，但并不总是被视为良好风格。

### 使用表达式主体方法

有些方法可以非常简单，只执行单个任务或返回计算结果，而不涉及任何其他逻辑。C# 支持由单个表达式组成的方法的简化形式。这些方法仍然可以接受参数并返回值，其操作方式与您迄今所见的方法相同。以下代码示例展示了作为表达式主体方法编写的 addValues 和 showResult 方法的简化版本：

```
int addValues(int leftHandSide, int rightHandSide) => leftHandSide + rightHandSide;
void showResult(int answer) => Console.WriteLine($"The answer is {answer}");
```

主要区别在于使用 => 运算符来引用构成方法主体的表达式，并且没有 return 语句。表达式的值用作返回值；如果表达式不返回值，则该方法为 void。

使用普通方法和表达式主体方法在功能上实际上没有区别；表达式主体方法仅仅是一种语法便利。然而，您将在本书后面看到一些示例，其中表达式主体方法可以通过删除大量多余的 { 和 } 字符来澄清程序，使代码更易于阅读。

在以下练习中，您将检查第 2 章的 MathOperators 项目的另一个版本。此版本通过仔细使用一些小方法进行了改进。以这种方式划分代码有助于使其更易于理解和维护。

### 检查方法定义

1. 如果 Visual Studio 2022 未运行，请启动它。

2. 打开 Methods 解决方案，它位于“文档”文件夹中的 \Microsoft Press\VCSBS\Chapter 3\Methods 文件夹中。

3. 在“调试”菜单上，选择“开始调试”。

Visual Studio 2022 生成并运行应用程序。它应该与第 2 章的应用程序看起来相同。

4. 重新熟悉应用程序及其工作原理，然后返回 Visual Studio。

5. 在“调试”菜单上，选择“停止调试”。

6. 在“代码和文本编辑器”窗口中显示 MainPage.xaml.cs 的代码（在“解决方案资源管理器”中，展开 MainPage.xaml 文件，然后双击 MainPage.xaml.cs）。

7. 在“代码和文本编辑器”窗口中，找到 addValues 方法，它如下所示：

```
private int addValues(int leftHandSide, int rightHandSide)
{
    expression.Text = $"({leftHandSide} + {rightHandSide})";
    return leftHandSide + rightHandSide;
}
```





> 注意 目前，请不要担心此方法定义开头的 private 关键字。你将在第 7 章“创建和管理类和对象”中了解此关键字的含义。

addValues 方法包含两条语句。

- 第一条语句在窗体的表达式框中显示正在执行的计算。
- 第二条语句使用 int 版本的 + 运算符来添加 leftHandSide 和 rightHandSide int 变量的值，然后返回此操作的结果。请记住，将两个 int 值相加会创建另一个 int 值，因此 addValues 方法的返回类型是 int。

如果你查看 subtractValues、multiplyValues、divideValues 和 remainderValues 方法，你会发现它们遵循类似的模式。

- 8. 在“代码和文本编辑器”窗口中，找到 showResult 方法，它如下所示：

```
private void showResult(int answer) => result.Text = answer.ToString();
```

这是一个表达式主体方法，它在结果框中显示 answer 参数的字符串表示形式。它不返回值，因此此方法的类型是 void。

> 提示 方法没有最小长度。如果方法有助于避免重复并使程序更易于理解，那么无论方法多小，它都是有用的。
>
> 方法也没有最大长度，但通常你希望保持方法代码足够小以完成工作。如果方法超过一屏的长度，请考虑将其拆分为更小的方法以提高可读性。

### 调用方法

方法存在就是为了被调用！你按名称调用方法来请求它执行任务。如果方法需要信息（由其参数指定），则必须提供所请求的信息。如果方法返回信息（由其返回类型指定），则应以某种方式捕获此信息。

### 指定方法调用语法

C# 方法调用的语法如下：

```
result = methodName( argumentList )
```

以下是构成方法调用的元素的描述：

- **methodName** 必须与你要调用的方法的名称完全匹配。请记住，C# 是区分大小写的语言。
- **result =** 子句是可选的。如果指定了该子句，则由 **result** 标识的变量包含方法返回的值。如果方法是 **void**（即不返回值），则必须省略语句的 **result =** 子句。如果你不指定 **result =** 子句且方法确实返回值，则方法会运行，但返回值会被丢弃。
- **argumentList** 提供方法接受的信息。你必须为每个参数提供一个参数，并且每个参数的值必须与其对应参数的类型兼容。如果你要调用的方法有两个或更多参数，则必须用逗号分隔参数。

> **重要** 你必须在每个方法调用中包含括号，即使在调用没有参数的方法时也是如此。

为澄清这些点，请再次查看 **addValues** 方法：

```
int addValues(int leftHandSide, int rightHandSide)
{
    // ...
}
```

**addValues** 方法有两个 **int** 参数，因此你必须用两个用逗号分隔的 **int** 参数来调用它，例如：

```
addValues(39, 3); // okay
```

你也可以用 **int** 变量的名称来替换文字值 39 和 3。这些变量中的值随后作为参数传递给方法，如下所示：

```
int arg1 = 99;
int arg2 = 1;
addValues(arg1, arg2);
```

如果你尝试以其他方式调用 **addValues**，由于以下示例中描述的原因，你可能不会成功：

```
addValues; // compile-time error, no parentheses
addValues(); // compile-time error, not enough arguments
addValues(39); // compile-time error, not enough arguments
addValues("39", "3"); // compile-time error, wrong types for arguments
```

**addValues** 方法返回一个 **int** 值。你可以在任何可以使用 **int** 值的地方使用此 **int** 值。请参考以下示例：

```
int result = addValues(39, 3); // on right-hand side of an assignment
showResult(addValues(39, 3)); // as argument to another method call
```

以下练习继续使用 Methods 应用程序。这次，你将检查一些方法调用。

- 1. 返回到 Methods 项目。（如果你是从上一个练习继续，则此项目已在 Visual Studio 2022 中打开。如果不是，请从 **Documents** 文件夹中的 **Microsoft Press\\VCSBS\\ Chapter 3\\Methods** 文件夹打开它。）
- 2. 在“代码和文本编辑器”窗口中显示 MainPage.xaml.cs 的代码。
- 3. 在“代码和文本编辑器”窗口中找到 calculateClick 方法。查看此方法在 try 语句和左大括号之后的前两条语句。（你将在第 6 章“管理错误和异常”中了解 try 语句。）

这些语句如下所示：

```
int leftHandSide = System.Int32.Parse(lhsOperand.Text);
int rightHandSide = System.Int32.Parse(rhsOperand.Text);
```

这两条语句声明了两个 int 变量：leftHandSide 和 rightHandSide。请注意变量的初始化方式。在两种情况下，都会调用 System.Int32 结构的 Parse 方法。（System 是一个命名空间，Int32 是该命名空间中结构的名称。你将在第 9 章“使用枚举和结构创建值类型”中了解结构。）你以前见过此方法；它接受单个 string 参数并将其转换为 int 值。这两行代码获取用户在窗体的 lhsOperand 和 rhsOperand 框中输入的内容，并将其转换为 int 类型。

- 4. 查看 calculateClick 方法中的第四条语句（在 if 语句和另一个左大括号之后）：

```
calculatedValue = addValues(leftHandSide, rightHandSide);
```

此语句调用 addValues 方法，将 leftHandSide 和 rightHandSide 变量的值作为其参数传递。addValues 方法返回的值存储在 calculatedValue 变量中。

- 5. 查看下一条语句：

```
showResult(calculatedValue);
```

此语句调用 showResult 方法，将 calculatedValue 变量中的值作为其参数传递。showResult 方法不返回值。

- 6. 在“代码和文本编辑器”窗口中，找到你之前查看的 showResult 方法。

此方法的唯一语句如下：

```
result.Text = answer.ToString();
```

请注意，ToString 方法调用使用括号，即使没有参数。

> 提示 你可以通过在方法前加上对象名称来调用属于其他对象的方法。在前面的示例中，表达式 answer.ToString() 调用属于名为 answer 的对象的名为 ToString 的方法。

### 从方法返回多个值

在某些情况下，你可能希望从方法返回多个值。例如，在 Methods 项目中，你可能希望将 divideValues 和 remainderValues 操作的效果合并到一个方法中，该方法返回两个操作数相除的结果以及余数。你可以通过返回元组来实现这一点。

元组只是一小组值（严格来说，元组包含两个值，但 C# 元组可以包含更大的集合）。你通过在方法定义中指定类型列表（每个返回值一个类型）来指示方法返回元组。方法中的 return 语句返回一组值，如以下示例所示：

```csharp
(int, int) returnMultipleValues(...)
{
    int val1;
    int val2;
    ... // Calculate values for val1 and val2
    return(val1, val2);
}
```

当你调用方法时，需要提供一个等效的变量列表来保存结果：

```csharp
int retVal1, retVal2;
(retVal1, retVal2) = returnMultipleValues(...);
```

如果你只对返回值中的一个感兴趣，可以使用丢弃符。（丢弃符在第 1 章“欢迎使用 C#”中介绍。）以下代码显示了一个示例。在这种情况下，程序只关心元组中的第二个值，并丢弃第一个值：

```csharp
int retVal2;
(_, retVal2) = returnMultipleValues(...);
```

下一个练习演示了如何创建和调用返回元组的方法。

### 创建和调用返回元组的方法

- 1. 返回到 Methods 项目，并在“代码和文本编辑器”窗口中显示 MainPage.xaml.cs 的代码。
- 2. 找到 divideValues 和 remainderValues 方法并将其删除。
- 3. 使用以下方法定义替换你刚刚删除的方法：
   ```csharp
   private (int, int) divide(int leftHandSide, int rightHandSide)
   {
   }
   ```





此方法返回一个包含两个值的元组。这些值包含将 leftHandSide 变量除以 rightHandSide 变量的结果，以及余数。

- 4. 在方法体中，添加此处以粗体显示的代码。此代码执行计算并返回包含结果的元组：

```
private (int, int) divide(int leftHandSide, int rightHandSide)
{
    expression.Text = $"{leftHandSide} / {rightHandSide}";
    int division = leftHandSide / rightHandSide;
    int remainder = leftHandSide % rightHandSide;
    return (division, remainder);
}
```

- 5. 向上滚动到 calculateClick 方法，在方法末尾附近找到以下代码：

```
else if (division.IsChecked.HasValue && division.IsChecked.Value)
{
    calculatedValue = divideValues(leftHandSide, rightHandSide);
    showResult(calculatedValue);
}
else if (remainder.IsChecked.HasValue && remainder.IsChecked.Value)
{
    calculatedValue = remainderValues(leftHandSide, rightHandSide);
    showResult(calculatedValue);
}
```

- 6. 删除此代码。divideValues 和 remainderValues 方法不再存在，已被单个 divide 方法取代。

- 7. 在你刚刚删除的代码位置添加以下语句：

```
else if (division.IsChecked.HasValue && division.IsChecked.Value)
{
    int division, remainder;
    (division, remainder) = divide(leftHandSide, rightHandSide);
    result.Text = $"{division} remainder {remainder}";
}
```

此代码调用 divide 方法。返回的值在 Result 文本块控件中显示。

- 8. 在解决方案资源管理器中，双击 MainPage.xaml 文件以在设计视图窗口中显示窗体。

- 9. 选择“% Remainder”单选按钮。然后按 Delete 将其从窗体中删除。此单选按钮不再需要。

- 10. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。

- 11. 在“左操作数”框中输入 59；在“右操作数”框中输入 13；选择“除法”，然后选择“计算”。

- 12. 验证“结果”框是否包含消息 "4 remainder 7."。

![](img/9e8943a8ec32fe260d556824a524bdf0_114_0.png)

- 13. 返回到 Visual Studio。在 **“调试”** 菜单上，选择 **“停止调试”**。

### 应用作用域

你创建变量来保存值。你可以在应用程序的各个位置创建变量。例如，Methods 项目中的 `calculateClick` 方法创建一个名为 `calculatedValue` 的 `int` 变量，并将其初始值设置为 0，如下所示：

```
private void calculateClick(object sender, RoutedEventArgs e)
{
    int calculatedValue = 0;
    ...
}
```

该变量在定义处开始存在，`calculateClick` 方法中的后续语句可以使用它。这是一个重要点：变量只能在创建后才能使用。当方法结束时，此变量消失，不能在其他地方使用。

当程序中某个位置可以访问变量时，该变量在该位置被认为处于 *作用域* 中。`calculatedValue` 变量具有方法作用域；它可以在整个 `calculateClick` 方法中访问，但不能在该方法之外访问。你也可以定义具有不同作用域的变量——例如，你可以在方法之外但类之内定义一个变量，该类中的任何方法都可以访问此变量。这样的变量被认为具有 *类作用域*。

换句话说，变量的作用域仅仅是该变量可用的程序区域。作用域既适用于方法，也适用于变量。标识符（变量或方法）的作用域与引入该标识符的声明在程序中的位置相关联，如你接下来将学到的。

### 定义局部作用域

构成方法体的左花括号和右花括号定义了方法的作用域。你在方法体内声明的任何变量都属于该方法的作用域；当方法结束时，这些变量消失，并且只能由在该方法中运行的代码访问。这些变量称为局部变量，因为它们局限于声明它们的方法；它们不在任何其他方法的作用域内。

局部变量的作用域意味着你不能使用它们在方法之间共享信息。考虑此示例：

```
class Example
{
    void firstMethod()
    {
        int myVar;
        ...
    }

    void anotherMethod()
    {
        myVar = 42; // error - variable not in scope
        ...
    }
}
```

此代码无法编译，因为 anotherMethod 正在尝试使用不在作用域内的变量 myVar。变量 myVar 仅可供 firstMethod 中在声明 myVar 的代码行之后出现的语句使用。

### 定义类作用域

构成类体的左花括号和右花括号定义了该类的作用域。你在类体内（但不在方法内）声明的任何变量都属于该类的作用域。由类定义的变量的正确 C# 术语是字段。如前所述，与局部变量不同，你可以使用字段在方法之间共享信息。以下是一个示例：

```
class Example
{
    void firstMethod()
    {
        myField = 42; // ok
        ...
    }

    void anotherMethod()
    {
        myField++; // ok
        ...
    }

    int myField = 0;
}
```

变量 myField 在类中定义，但在 firstMethod 和 anotherMethod 方法之外。因此，myField 具有类作用域，并可供该类中的所有方法使用。

关于此示例还有一点需要注意。在方法中，必须先声明变量才能使用它。字段略有不同。方法可以在定义字段的语句之前使用该字段；C# 编译器会为你处理细节。尽管编译器具有此功能，但大多数程序员认为在类的开头（在使用它们的方法之前）声明字段是良好做法；这有助于理解方法正在使用的数据。

### 重载方法

如果两个标识符具有相同的名称并在同一作用域中声明，则它们被认为是重载的。通常，重载的标识符是一个会被编译时错误捕获的 bug。例如，如果在同一方法中声明两个同名的局部变量，编译器会报告错误。同样，如果在同一个类中声明两个同名的字段或两个相同的方法，你也会得到编译时错误。鉴于编译器会捕获这些错误，这个事实似乎不值得一提。但是，有一种方法可以为方法重载标识符，这既有用又重要。

考虑 Console 类的 WriteLine 方法。你已经使用此方法将字符串写入屏幕。但是，在编写 C# 代码时，当你在“代码和文本编辑器”窗口中键入 WriteLine 时，请注意 Microsoft IntelliSense 会为你提供 18 个不同的选项！

WriteLine 方法的每个版本都采用不同的参数集。一个版本不采用参数，只输出一个空行。另一个版本采用 bool 参数并输出其值的字符串表示形式（True 或 False）。另一个实现采用 decimal 参数并将其作为字符串输出，以此类推。在编译时，编译器查看你传入的参数类型，然后安排你的应用程序调用具有匹配参数集的方法版本。以下是一个示例：

```
static void Main()
{
    Console.WriteLine("The answer is ");
    Console.WriteLine(42);
}
```

重载主要在你需要对不同数据类型或不同信息组执行相同操作时很有用。当不同实现具有不同的参数集时，你可以重载方法——也就是说，当它们具有相同的名称但参数数量不同或参数类型不同时。当你调用方法时，你提供一个逗号分隔的参数列表，编译器使用参数的数量和类型来选择其中一个重载方法。但是，请记住，虽然你可以重载方法的参数，但不能重载方法的返回类型。换句话说，你不能声明两个名称相同且仅返回类型不同的方法。（编译器很聪明，但也没那么聪明。）





### 编写方法

在以下练习中，你将创建一个方法，用于计算顾问在固定日薪下，按给定的咨询天数应收取的费用。你将先开发应用程序的逻辑，然后使用“生成方法存根向导”来帮助编写该逻辑所用的方法。接下来，你将在控制台应用程序中运行这些方法，以熟悉该程序。最后，你将使用 Visual Studio 2022 调试器，在方法运行时逐行进入和退出方法调用。

### 开发应用程序逻辑

- 1. 使用 Visual Studio 2022，打开 DailyRate 项目，该项目位于你“文档”文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 3\\DailyRate 文件夹中。

- 2. 在“解决方案资源管理器”中，在 DailyRate 项目下，双击文件 Program.cs，在“代码和文本编辑器”窗口中显示程序代码。

此程序只是一个测试框架，供你试用自己的代码。当应用程序开始运行时，它会调用 run 方法。你要尝试的代码添加到 run 方法中。（方法的调用方式需要了解类，你将在第 7 章中学习。）

- 3. 将下面以粗体显示的语句添加到 run 方法体中，位于左花括号和右花括号之间：

```
void run()
{
    double dailyRate = readDouble("Enter your daily rate: ");
    int noOfDays = readInt("Enter the number of days: ");
    writeFee(calculateFee(dailyRate, noOfDays));
}
```

你刚刚添加到 run 方法中的这段代码会调用 readDouble 方法（你将很快编写该方法），以询问用户顾问的日薪。下一条语句会调用 readInt 方法（你也将编写该方法），以获取天数。最后，会调用 writeFee 方法（同样由你编写），以在屏幕上显示结果。请注意，传递给 writeFee 的值是 calculateFee 方法返回的值，该方法接受日薪和天数，并计算应支付的总费用。

> 注意 你尚未编写 readDouble、readInt、writeFee 和 calculateFee 方法，因此在键入此代码时，IntelliSense 不会显示这些方法。暂时不要尝试生成应用程序，因为生成会失败。

- 1. 在“代码和文本编辑器”窗口中，在 run 方法里，右键单击 readDouble 方法调用。

将出现一个快捷菜单，其中包含用于生成和编辑代码的有用命令。

![](img/9e8943a8ec32fe260d556824a524bdf0_118_0.png)

- 2. 在快捷菜单上，选择“快速操作和重构”。

Visual Studio 会验证 readDouble 方法不存在，并显示一个向导，使你能够为此方法生成存根。Visual Studio 会检查对 readDouble 方法的调用，确定其参数和返回值的类型，并建议默认实现。

![](img/9e8943a8ec32fe260d556824a524bdf0_118_1.png)

- 3. 选择“生成方法 'Program.readDouble'”。Visual Studio 会将以下方法添加到你的代码中：

```
private double readDouble(string v)
{
    throw new NotImplementedException();
}
```

新方法使用 private 修饰符创建（将在第 7 章中介绍）。方法体目前只是抛出 NotImplementedException 异常。（异常将在第 6 章中介绍。）你将在下一步中用自己的代码替换方法体。

- 4. 从 readDouble 方法中删除 throw new NotImplementedException(); 语句，并用以下以粗体显示的代码行替换它：

```
private double readDouble(string v)
{
    Console.Write(v);
    string line = Console.ReadLine();
    return double.Parse(line);
}
```

这段代码会在屏幕上显示变量 v 中的字符串。该变量是调用方法时传入的字符串参数；它包含提示用户输入日薪的消息。

![](img/9e8943a8ec32fe260d556824a524bdf0_119_0.png)

> **注意** Console.Write 方法与你在之前的练习中使用的 Console.WriteLine 语句类似，区别在于它在消息后不输出换行符。

用户输入一个值，该值使用 ReadLine 方法读入字符串，并使用 double.Parse 方法转换为 double。结果作为方法调用的返回值传回。

![](img/9e8943a8ec32fe260d556824a524bdf0_119_1.png)

> **注意** ReadLine 方法是 WriteLine 的配套方法；它从键盘读取用户输入，直到用户按下 Enter 键为止。用户键入的文本作为返回值传回。该文本以字符串值返回。

- 5. 在 run 方法中，右键单击对 readInt 方法的调用，选择“快速操作和重构”，然后选择“生成方法 'Program.readInt'”。

readInt 方法生成如下：

```
private int readInt(string v)
{
    throw new NotImplementedException();
}
```

- 6. 将 readInt 方法体中的 throw new NotImplementedException(); 语句替换为以下以粗体显示的代码：

```
private int readInt(string v)
{
    Console.Write(v);
    string line = Console.ReadLine();
    return int.Parse(line);
}
```

这段代码与 readDouble 方法的代码类似。唯一的区别是该方法返回 int 值，因此用户键入的字符串使用 int.Parse 方法转换为数字。

- 7. 在 run 方法中，右键单击对 calculateFee 方法的调用，选择“快速操作和重构”，然后选择“生成方法 'Program.calculateFee'”。

calculateFee 方法生成如下：

```
private object calculateFee(double dailyRate, int noOfDays)
{
    throw new NotImplementedException();
}
```

请注意，在此情况下，Visual Studio 使用传入的参数名称来生成参数名称。（当然，如果参数名称不合适，你可以更改它们。更有趣的是，该方法返回的类型是 object。Visual Studio 无法从调用方法的上下文中确定该方法应返回的确切值类型。object 类型仅表示“东西”，你应在向方法添加代码时将其更改为所需的类型。第 7 章将更详细地介绍 object 类型。）

- 8. 更改 calculateFee 方法的定义，使其返回 double，如下面以粗体显示：

```
private double calculateFee(double dailyRate, int noOfDays)
{
    throw new NotImplementedException();
}
```

- 9. 替换 calculateFee 方法的主体，并将其更改为表达式主体方法，使用以下以粗体显示的表达式：删除花括号，并使用 => 来指示定义方法主体的表达式。此语句通过将两个参数相乘来计算应支付的费用：

```
private double calculateFee(double dailyRate, int noOfDays) => dailyRate * noOfDays;
```

- 10. 在 run 方法中，右键单击对 writeFee 方法的调用，选择“快速操作和重构”，然后选择“生成方法 'Program.writeFee'”。

请注意，Visual Studio 使用 writeFee 方法的定义来确定其参数应为 double。此外，方法调用不使用返回值，因此该方法的类型为 void：

```
private void writeFee(double v)
{
    ...
}
```

> **提示** 如果你对语法足够熟悉，也可以直接在“代码和文本编辑器”窗口中键入方法来编写方法。你不必始终使用“生成”菜单选项。

- 11. 将 writeFee 方法主体中的代码替换为以下语句，该语句计算费用并添加 10% 的佣金，然后显示结果。同样请注意，这现在是一个表达式主体方法：

```
private void writeFee(double v) => Console.WriteLine($"The consultant's fee is: {v * 1.1}");
```

- 12. 在“生成”菜单上，选择“生成解决方案”。

### 测试程序

- 1. 在“调试”菜单上，选择“启动但不调试”。

Visual Studio 2022 生成程序并运行它。将出现一个控制台窗口。

- 2. 在“Enter Your Daily Rate”提示符处，键入 525。然后按 Enter。

- 3. 在“Enter The Number of Days”提示符处，键入 17。然后按 Enter。

程序将以下消息写入控制台窗口：
The consultant's fee is: 9817.5

- 4. 按 Enter 键关闭应用程序并返回到 Visual Studio 2022。

### 使用 Visual Studio 调试器逐行执行方法

Visual Studio 提供了强大的调试功能，使你能够以逐行的方式查看应用程序的执行情况。当你需要了解程序为何未按预期运行，或想查看另一位开发人员编写的应用程序逻辑如何通过各个方法时，这非常有用。





在下一个练习中，你将使用 Visual Studio 2022 调试器以慢动作运行你的程序。你将看到每个方法何时被调用（这被称为进入方法），然后看到每个 return 语句如何将控制权转移回调用者（也称为退出方法）。在进入和退出方法时，你可以使用“调试”工具栏上的工具。但是，当应用程序在调试模式下运行时，相同的命令也可在“调试”菜单中使用。

### 使用 Visual Studio 2022 调试器逐步执行方法

- 1. 在“代码和文本编辑器”窗口中，找到 run 方法。

- 2. 将光标移动到 run 方法中的第一条语句：
  double dailyRate = readDouble("Enter your daily rate: ");

- 3. 在该行的任意位置右键单击，然后选择“运行到光标”。

![](img/9e8943a8ec32fe260d556824a524bdf0_122_0.png)

程序启动，运行直到到达 run 方法中的第一条语句，然后暂停。“代码和文本编辑器”窗口左边距中的黄色箭头指示当前语句，该语句本身带有黄色背景高亮显示。

![](img/9e8943a8ec32fe260d556824a524bdf0_123_0.png)

- 4. 在“视图”菜单上，指向“工具栏”，然后确保已选中“调试”工具栏。如果它之前不可见，“调试”工具栏将打开。它可能与其他工具栏停靠在一起。如果你看不到工具栏，请尝试使用“视图”菜单上的“工具栏”命令将其隐藏，并查看哪些按钮消失了。然后，再次显示该工具栏。“调试”工具栏如下所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_123_1.png)

- 5. 在“调试”工具栏上，选择“逐语句进入”按钮。（这是“调试”工具栏上从左数的第五个按钮。）调试器将进入正在调用的方法。黄色光标将跳转到 readDouble 方法开始处的左大括号。

- 6. 再次选择“逐语句进入”，将光标推进到第一条语句：Console.Write(v);

> 提示 你可以按 F11，而不是在“调试”工具栏上选择“逐语句进入”。

- 7. 在“调试”工具栏上，选择“逐过程过”。（这是从左数的第六个按钮。）

该方法执行下一条语句而不对其进行调试（即不进入该方法）。如果语句调用了某个方法，但你不想逐条执行该方法中的每条语句，则此操作非常有用。黄色光标将移动到方法中的第二条语句，程序会在控制台窗口中显示“Enter your daily rate”提示，然后返回到 Visual Studio 2022。（控制台窗口可能隐藏在 Visual Studio 后面）

> 提示 你可以按 F10，而不是在“调试”工具栏上选择“逐过程过”。

- 8. 在“调试”工具栏上，再次选择“逐过程过”。

这一次，黄色光标消失，控制台窗口获得焦点，因为程序正在执行 Console.ReadLine 方法，并正在等待你输入内容。

- 9. 在控制台窗口中键入 525。然后按 Enter。

控制权返回到 Visual Studio 2022。黄色光标出现在方法的第三行。

- 10. 将光标悬停在方法第二行或第三行中 line1 变量的引用上。（两者皆可。）

将出现一个屏幕提示，显示 line1 变量的当前值（“525”）。你可以使用此功能，在逐步执行方法时确保变量已设置为预期值。

![](img/9e8943a8ec32fe260d556824a524bdf0_124_0.png)

- 11. 在“调试”工具栏上，选择“逐语句退出”。（这是从左数的第七个按钮。）

当前方法将不间断地继续运行直到结束。readDouble 方法完成，黄色光标被放回到 run 方法的第一条语句处。该语句现已运行完毕。

> 提示 你可以按 Shift+F11，而不是在“调试”工具栏上选择“逐语句退出”。

- 12. 在“调试”工具栏上，选择“逐语句进入”。

黄色箭头（和高亮显示）移动到 run 方法中的第二条语句：

```
int noOfDays = readInt("Enter the number of days: ");
```

- 13. 在“调试”工具栏上，选择“逐过程过”。

这一次，你选择运行该方法而不逐条执行它。控制台窗口再次出现，提示你输入天数。

- 14. 在控制台窗口中，键入 **17**。然后按 **Enter**。

控制权返回到 Visual Studio 2022。（你可能需要将 Visual Studio 置于前台。）
黄色光标移动到 run 方法中的第三条语句：

`writeFee(calculateFee(dailyRate, noOfDays));`

- 15. 在“调试”工具栏上，选择 **逐语句进入**。

黄色光标跳转到定义 `calculateFee` 方法主体的表达式。此方法首先被调用，在 `writeFee` 之前，因为此方法返回的值被用作 `writeFee` 的参数。

- 16. 在“调试”工具栏上，选择 **逐语句退出**。

`calculateFee` 方法调用完成，黄色箭头跳回到 run 方法中的第三条语句。

- 17. 在“调试”工具栏上，再次选择 **逐语句进入**。

这一次，黄色箭头跳转到定义 `writeFee` 方法主体的语句。

- 18. 将鼠标悬停在方法定义中的 `v` 参数上。

`v` 的值 8925 显示在屏幕提示中。

- 19. 在“调试”工具栏上，选择 **逐语句退出**。

消息“The consultant’s fee is: 9817.5”在控制台窗口中显示。（如果控制台窗口隐藏在 Visual Studio 2022 后面，你可能需要将其置于前台才能显示它。）黄色箭头返回到 run 方法中的第三条语句。

- 20. 在工具栏上，选择 **继续** 以继续运行程序，而不在每个后续语句处停止。

> 提示 如果“继续”按钮不可见，请选择“调试”工具栏末尾出现的“添加或删除按钮”下拉菜单，然后选择“继续”。“继续”按钮现在应该出现。或者，你可以按 F5 以不进行调试的情况下继续运行应用程序。

应用程序完成并停止运行。请注意，当应用程序结束时，“调试”工具栏会消失；默认情况下，“调试”工具栏仅在你以调试模式运行应用程序时显示。

调试器的另一个强大功能是在调试时修改正在运行的代码；也就是说，你不需要停止应用程序并重新启动它。这种方法可以大幅减少调试应用程序所需的时间。在下一个练习中，你将看到此技术的一个简单示例。

### 在调试会话期间修改代码

- 1. 在“代码和文本编辑器”窗口中，找到 readDouble 方法。

- 2. 右键单击 Console.Write(v); 语句，指向“断点”，然后选择“插入断点”。当你以调试模式运行应用程序时，应用程序将在到达此语句时停止并进入调试器。

![](img/9e8943a8ec32fe260d556824a524bdf0_126_0.png)

添加断点后，该语句在“代码和文本编辑器”窗口中显示为高亮显示，边距中有一个大红点。

![](img/9e8943a8ec32fe260d556824a524bdf0_126_1.png)

- 3. 在 Visual Studio 工具栏上，在 **调试** 菜单中，选择 **开始调试**。

应用程序启动，但在到达标记为断点的语句时停止。

- 4. 在“调试”工具栏上，选择 **逐过程过** 以允许执行此语句。

- 5. 切换到应用程序的控制台窗口。它应该显示消息 "Enter your daily rate"，并提示用户在同一行上输入一个值。

你决定要更改此消息的显示方式。你希望在消息后添加一个换行符。

- 6. 切换回当前正在以调试模式运行应用程序的 Visual Studio。

- 7. 在不停止应用程序的情况下，将语句 `Console.Write(v);` 更改为 `Console.WriteLine(v);`。

- 8. 右键单击已修改的语句，然后选择 **设置下一条语句**。

![](img/9e8943a8ec32fe260d556824a524bdf0_127_0.png)





此操作会导致调试器返回到该语句，因此当你选择“逐过程”时，该语句将被重复。

注意 如果你正在构建 UWP 应用（而非控制台应用），也可以在调试会话期间修改用户界面的 XAML 布局。为此，请在应用在断点处挂起时对 XAML 描述进行必要的更改。然后，在 Visual Studio 工具栏中，选择“应用代码更改”按钮。该按钮带有火焰图标，以指示它会导致 UI 的热重载。

![](img/9e8943a8ec32fe260d556824a524bdf0_128_0.png)

- 9. 在“调试”工具栏上，选择“逐过程”。修改后的语句现在应运行。

- 10. 切换回应用程序的控制台窗口。它仍将显示原始消息，随后再次显示“Enter your daily rate:”。但是，等待用户输入的光标现在位于下一行，因为 Console.WriteLine 语句已添加换行符。

![](img/9e8943a8ec32fe260d556824a524bdf0_128_1.png)

- 11. 返回 Visual Studio，并在工具栏中选择“继续”。

- 12. 输入先前使用的相同值，并允许应用程序运行至完成。结果应与之前相同。

- 13. 在“调试”菜单上，选择“删除所有断点”以从 readDouble 方法中移除断点。

- 14. 在出现的 Visual Studio 消息框中，选择“是”以确认要移除断点。

### 重构代码

Visual Studio 2022 的一项非常有用的功能是能够重构代码。这可以通过将代码拆分为更小、定义明确的片段，使你的代码更易读且更易于维护。

偶尔，你会发现自己在应用程序的多个位置编写了相同（或相似）的代码。发生这种情况时，可以突出显示并右键单击刚刚输入的代码块，选择“快速操作和重构”，然后选择“提取方法”。所选代码将移动到名为 NewMethod 的新方法中。

“提取方法”向导可以确定该方法是否应接受任何参数并返回值。生成方法后，你应将其名称更改为有意义的名称，并更改生成的以新名称调用此方法的语句。

![](img/9e8943a8ec32fe260d556824a524bdf0_129_0.png)

### 嵌套方法

除了重构之外，有时你希望将大方法分解为更小的片段。你可以将每个片段实现为独立的辅助方法。这有助于你测试执行复杂过程的方法，并在将它们组合在一起之前验证大方法的每个部分都按预期工作。这也有助于可读性，并使大方法更易于维护。

> 注意 大方法和辅助方法这两个术语并非 C# 的官方词汇。我在本讨论中使用它们，以区分被分解为更小片段的方法（大方法）和实现这些更小片段的方法（辅助方法）。

默认情况下，方法（大方法和辅助方法）可在定义它们的类中访问，并可从该类中的任何其他方法调用。对于仅由一个大方法使用的辅助方法，将这些方法保留在运行它们的大方法的局部范围内可能是有意义的。这种方法可以确保为在特定上下文中运行而设计的辅助方法不会被另一个未为其设计的方法意外调用。这也是实现封装的良好做法；大方法的内部工作原理，包括它调用的辅助方法，可以与其他方法保持分离。这种做法减少了大方法之间的任何依赖关系；你可以安全地更改大方法及其调用的辅助方法的实现，而不会意外影响应用程序的其他元素。

你可以通过将辅助方法嵌套在使用它们的大方法内部来创建辅助方法，如下一练习所示。此练习计算阶乘。你可以使用阶乘来确定可以排列给定数量项目的方式数。正整数 n 的阶乘以递归方式定义为 n * factorial(n - 1)，其中 1 的阶乘为 1。例如，3 的阶乘是 3 * factorial(2)，而 3 * factorial(2) 又是 2 * factorial(1)，即 1。此计算结果为 3 * 2 * 1，也就是 6。如果集合中有三个项目，你可以以六种不同的方式排列它们。同样，如果有 4 个项目，可以以 24 种不同的方式排列它们（4 * factorial(3)），如果有 5 个项目，可以以 120 种不同的方式排列它们（5 * factorial(4)）。

### 计算阶乘

- 1. 如果 Visual Studio 2022 未运行，请启动它。

- 2. 打开 Factorial 解决方案，它位于你“文档”文件夹中的 \Microsoft Press\VCSBS\Chapter 3\Factorial 文件夹中。

- 3. 在“解决方案资源管理器”的 Factorials 项目中，双击文件 Program.cs 以在“代码和文本编辑器”窗口中显示程序代码。

- 4. 将以下以粗体显示的语句添加到 run 方法体中，位于开括号和闭括号之间：

```
void run()
{
    Console.Write("Please enter a positive integer: ");
    string inputValue = Console.ReadLine();
    long factorialValue = CalculateFactorial(inputValue);
    Console.WriteLine($"Factorial({inputValue}) is {factorialValue}");
}
```

此代码提示用户输入数值，然后使用此值调用 CalculateFactorial 函数（你将在下一步编写），再显示结果。

- 5. 在 run 方法下方添加一个名为 CalculateFactorial 的新方法。此方法应接受名为 input 的字符串参数并返回 long 整数值，如下所示：

```
long CalculateFactorial(string input)
{
}
```

- 6. 在 CalculateFactorial 方法中，在初始开括号之后，添加此处以粗体显示的语句：

```
long CalculateFactorial(string input)
{
    int inputValue = int.Parse(input);
}
```

- 7. 此语句将作为参数传递的字符串值转换为整数。（代码当前不检查用户是否输入了有效整数；你将在第 6 章中了解如何执行此操作。）

- 8. 向 CalculateFactorial 函数添加一个名为 factorial 的嵌套方法。factorial 方法应接受 int 值并返回 long。你将使用此方法来计算输入参数的阶乘：

```csharp
long CalculateFactorial(string input)
{
    int inputValue = int.Parse(input);
    long factorial(int dataValue)
    {
    }
}
```

- 9. 在 factorial 方法体中，添加此处以粗体显示的语句。此代码使用前面描述的递归算法计算输入参数的阶乘：

```csharp
long CalculateFactorial(string input)
{
    int inputValue = int.Parse(input);
    long factorial(int dataValue)
    {
        if (dataValue == 1)
        {
            return 1;
        }
        else
        {
            return dataValue * factorial(dataValue - 1);
        }
    }
}
```

- 10. 在 CalculateFactorial 方法中，使用作为输入提供的整数值调用 factorial 方法并返回结果：

```csharp
long CalculateFactorial(string input)
{
    int inputValue = int.Parse(input);
    long factorial(int dataValue)
    {
        if (dataValue == 1)
        {
            return 1;
        }
        else
        {
            return dataValue * factorial(dataValue - 1);
        }
    }

    long factorialValue = factorial(inputValue);
    return factorialValue;
}
```

- 11. 在“调试”菜单上，选择“启动但不调试”。

Visual Studio 2022 生成程序并运行它。将出现一个控制台窗口。

- 12. 在“Please Enter a Positive Integer”提示符处，键入 4，然后按 Enter。

程序将以下消息写入控制台窗口：
Factorial(4) is 24

- 13. 按 Enter 键关闭应用程序并返回到 Visual Studio 2022。

- 14. 运行应用程序并在提示时输入值 5。这次，应用程序应显示以下消息：
Factorial(5) is 120

- 15. 尝试其他值。请注意，如果输入的值过大（例如尝试 60），结果将超出 long 整数可存储的范围，你将得到错误的结果——最可能是由于数值溢出生成的负数。你将在第 6 章中了解如何使用 checked 异常来处理这种情况。

### 使用可选参数和命名参数

通过定义重载方法，你可以实现接受不同参数的方法的不同版本。当你构建使用重载方法的应用程序时，编译器将确定应使用每个方法的哪个特定实例来满足每个方法调用。这是许多面向对象语言（而不仅仅是 C#）的常见功能。

但是，开发人员可以使用其他语言和技术来构建不遵循这些规则的 Windows 应用程序和组件。C# 及其他为 .NET 设计的语言的一项关键功能是能够与使用其他技术编写的应用程序和组件进行互操作。支撑许多在 .NET 环境外运行的 Windows 应用程序和服务的主要技术之一是组件对象模型 (COM)。事实上，.NET 使用的公共语言运行库 (CLR) 也高度依赖于 COM，就像 Windows 的 Windows 运行库一样。COM 不支持重载方法；相反，它使用可以接受可选参数的方法。为了更轻松地将 COM 库和组件纳入 C# 解决方案，C# 支持可选参数。

可选参数在其他情况下也很有用。当参数类型变化不足以使编译器能够区分实现时，无法使用重载，可选参数提供了一种紧凑且简单的解决方案。例如，请考虑以下方法：

```
public void DoWorkWithData(int intData, float floatData, int moreIntData) {
} ...
```





DoWorkWithData 方法接受三个参数：两个 int 和一个 float。现在假设你想提供一个仅接受两个参数的 DoWorkWithData 实现：intData 和 floatData。你可以像这样重载该方法：

```
public void DoWorkWithData(int intData, float floatData)
{
    ...
}
```

如果你编写调用 DoWorkWithData 方法的语句，可以提供两个或三个适当类型的参数，编译器将使用类型信息来确定调用哪个重载：

```
int arg1 = 99;
float arg2 = 100.0F;
int arg3 = 101;
DoWorkWithData(arg1, arg2, arg3); // Call overload with three parameters
DoWorkWithData(arg1, arg2);       // Call overload with two parameters
```

然而，假设你想实现两个额外的 DoWorkWithData 版本，它们仅接受第一个参数和第三个参数。你可能会尝试这样做：

```
public void DoWorkWithData(int intData)
{
    ...
}
public void DoWorkWithData(int moreIntData)
{
    ...
}
```

这里的问题是，这两个重载在编译器看来是相同的。你的代码将无法编译，而是生成错误 "Type 'typename' already defines a member called 'DoWorkWithData' with the same parameter types"。要理解为什么会这样，请思考如果这段代码合法会发生什么。请考虑以下语句：

```
int arg1 = 99;
int arg3 = 101;
DoWorkWithData(arg1);
DoWorkWithData(arg3);
```

对 DoWorkWithData 的调用将调用哪个重载或哪些重载？使用可选参数和命名参数可以帮助解决这个问题。

### 定义可选参数

在定义方法时，为参数提供默认值即可指定该参数为可选参数。使用赋值运算符指示默认值。在接下来显示的 optMethod 方法中，第一个参数是必需的，因为它未指定默认值，但第二个和第三个参数是可选的：

```
void optMethod(int first, double second = 0.0, string third = "Hello") {
    ...
}
```

必须在任何可选参数之前指定所有必需参数。

调用接受可选参数的方法与调用任何其他方法的方式相同。你指定方法名并提供所需的参数。接受可选参数的方法的区别在于，你可以省略相应的参数，方法在运行时将使用默认值。在以下示例中，对 optMethod 方法的第一次调用为所有三个参数提供了值。第二次调用仅指定两个参数，这些值应用于第一个和第二个参数。当方法运行时，第三个参数将接收默认值 "Hello"。

```
optMethod(99, 123.45, "World"); // Arguments provided for all three parameters
optMethod(100, 54.321); // Arguments provided for first two parameters only
```

### 传递命名参数

默认情况下，C# 使用方法调用中每个参数的位置来确定该参数适用于哪个参数。因此，前一节中显示的 OptMethod 方法的第二个示例将两个参数传递给方法中的第一个和第二个参数，因为这是它们在方法声明中出现的顺序。

使用 C#，你也可以按名称指定参数。此功能允许你以不同的顺序传递参数。要将参数作为命名参数传递，请指定参数名称，后跟冒号和要使用的值。以下示例执行与前一节中显示的相同的功能，只是参数是按名称指定的：

```
optMethod(first : 99, second : 123.45, third : "World");
optMethod(first : 100, second : 54.321);
```

命名参数使你能够以任何顺序传递参数。你可以像这里所示那样重写调用 optMethod 方法的代码：

```
optMethod(third : "World", second : 123.45, first : 100);
optMethod(second : 54.321, first : 100);
optMethod(third : "World", second : 34.321, first : 100);
```

此功能还使你能够省略参数。例如，你可以调用 optMethod 方法，仅为第一个和第三个参数指定值，并为第二个参数使用默认值，如下所示：

```
optMethod(first : 99, third : "World");
```

此外，你可以混合使用位置参数和命名参数。但是，如果使用此技术，必须在第一个命名参数之前指定所有位置参数。

```
optMethod(99, third : "World"); // First argument is positional
```

### 使用可选参数和命名参数消除歧义

使用可选参数和命名参数可能会在代码中产生一些可能的歧义。你必须了解编译器如何解决这些歧义；否则，你可能会发现应用程序以意外的方式运行。

假设你将 optMethod 方法定义为重载方法，如以下示例所示：

```
void optMethod(int first, double second = 0.0, string third = "Hello")
{
    ...
}

void optMethod(int first, double second = 1.0, string third = "Goodbye", int fourth = 100 )
{
    ...
}
```

这是完全合法的 C# 代码，遵循重载方法的规则。编译器可以区分这些方法，因为它们具有不同的参数列表。但是，如以下示例所示，如果你尝试调用 optMethod 方法并省略一个或多个可选参数对应的某些参数，可能会出现问题：

```
optMethod(1, 2.5, "World");
```

同样，这是完全合法的代码，但它运行 optMethod 方法的哪个版本？答案是与方法调用最匹配的版本，因此代码调用接受三个参数的方法，而不是接受四个参数的版本。这很合理，那么请考虑这个：

```
optMethod(1, fourth : 101);
```

在此代码中，对 optMethod 的调用省略了第二个和第三个参数的参数，但按名称指定了第四个参数。只有一个版本的 optMethod 匹配此调用，因此这不是问题。不过，下一个示例会让你思考：

```
optMethod(1, 2.5);
```

这一次，optMethod 方法的两个版本都不完全匹配提供的参数列表。optMethod 方法的两个版本都为第二个、第三个和第四个参数提供了可选参数。那么，此语句是调用接受三个参数的 optMethod 版本并为第三个参数使用默认值，还是调用接受四个参数的 optMethod 版本并为第三个和第四个参数使用默认值？答案是两者都不是。这是一个无法解决的歧义，编译器不允许你编译应用程序。

如果你尝试调用 optMethod 方法，如以下任何语句所示，也会出现同样的情况并产生相同的结果：

```
optMethod(1, third : "World");
optMethod(1);
optMethod(second : 2.5, first : 1);
```

在本章的最后一个练习中，你将重新访问 DailyRate 项目，并练习实现接受可选参数的方法以及使用命名参数调用它们。你还将测试 C# 编译器解决涉及可选参数和命名参数的方法调用的常见示例。

### 定义和调用接受可选参数的方法

- 1. 使用 Visual Studio 2022，打开 DailyRate 解决方案，它位于你的文档文件夹中的 \\Microsoft Press\\ VSCS\(Chapter 3)\\DailyRate Using Optional Parameters 文件夹中。

- 2. 在解决方案资源管理器中，在 DailyRate 项目中，双击文件 Program.cs 以在代码和文本编辑器窗口中显示程序的代码。

此版本的应用程序除了 Main 方法和 run 方法的骨架版本外为空。

- 3. 在 Program 类中，在 run 方法之后添加 calculateFee 方法。这是你在上一组练习中实现的同一版本的方法，只是它接受带有默认值的两个可选参数。该方法还会打印一条消息，指示调用了 calculateFee 方法的哪个版本。（你将在以下步骤中添加此方法的重载实现）：

```
private double calculateFee(double dailyRate = 500.0, int noOfDays = 1)
{
    Console.WriteLine("calculateFee using two optional parameters");
    return dailyRate * noOfDays;
}
```

- 4. 向 Program 类添加 calculateFee 方法的另一个实现，如以下代码所示。此版本接受一个名为 dailyRate 的可选参数，类型为 double。方法体计算并仅返回单天的费用。

```
private double calculateFee(double dailyRate = 500.0)
{
    Console.WriteLine("calculateFee using one optional parameter");
    int defaultNoOfDays = 1;
    return dailyRate * defaultNoOfDays;
}
```





- 5. 向 Program 类添加 calculateFee 方法的第三个实现。此版本不接受任何参数，并为日费率和天数使用硬编码值。

```csharp
private double calculateFee()
{
    Console.WriteLine("calculateFee using hardcoded values");
    double defaultDailyRate = 400.0;
    int defaultNoOfDays = 1;
    return defaultDailyRate * defaultNoOfDays;
}
```

- 6. 在 run 方法开头，添加以下加粗的语句，这些语句调用 calculateFee 并显示结果：

```csharp
public void run()
{
    double fee = calculateFee();
    Console.WriteLine("Fee is {fee}");
}
```

> 提示 你可以从调用方法的语句中快速查看方法的定义。为此，右键单击方法调用，然后选择“查看定义”。以下图像显示了 calculateFee 方法的“查看定义”窗口。如果你的代码分散在多个文件中，或者即使在同一文件中但文件非常长，此功能都非常有用。

![](img/9e8943a8ec32fe260d556824a524bdf0_137_0.png)

- 7. 在 **调试** 菜单上，选择 **不启动调试** 以生成并运行程序。

程序在控制台窗口中运行并显示以下消息：

```
calculateFee using hardcoded values
Fee is 400
```

run 方法调用了不接受参数的 calculateFee 版本，而不是接受可选参数的任何实现，因为该版本与方法调用最匹配。

按任意键关闭控制台窗口并返回到 Visual Studio。

- 8. 在 run 方法中，修改调用 calculateFee 的语句，使其与此处显示的加粗代码匹配：

```csharp
public void run()
{
    double fee = calculateFee(650.0);
    Console.WriteLine("Fee is {fee}");
}
```

- 9. 在 **调试** 菜单上，选择 **不启动调试** 以生成并运行程序。

程序显示以下消息：

```
calculateFee using one optional parameter
Fee is 650
```

这次，run 方法调用了接受一个可选参数的 calculateFee 版本。与之前一样，这是与方法调用最匹配的版本。

- 10. 按任意键关闭控制台窗口并返回到 Visual Studio。

- 11. 在 run 方法中，再次修改调用 calculateFee 的语句，如以下加粗代码所示：

```csharp
public void run()
{
    double fee = calculateFee(500.0, 3);
    Console.WriteLine("Fee is {fee}");
}
```

- 12. 在 **调试** 菜单上，选择 **不启动调试** 以生成并运行程序。

程序显示以下消息：

```
calculateFee using two optional parameters
Fee is 1300
```

如你从前两个案例中可能预期的那样，run 方法调用了接受两个可选参数的 calculateFee 版本。

- 13. 按任意键关闭控制台窗口并返回到 Visual Studio。

- 14. 在 run 方法中，修改调用 calculateFee 的语句并按名称指定 dailyRate 参数：

```csharp
public void run()
{
    double fee = calculateFee(dailyRate : 375.0);
    Console.WriteLine("Fee is {fee}");
}
```

- 15. 在调试菜单上，选择不启动调试以生成并运行程序。

程序显示以下消息：

```
calculateFee using one optional parameter
Fee is 375
```

与之前一样，run 方法调用了接受一个可选参数的 calculateFee 版本。将代码更改为使用命名参数不会更改编译器在此示例中解析方法调用的方式。

- 16. 按任意键关闭控制台窗口并返回到 Visual Studio。

- 17. 在 run 方法中，修改调用 calculateFee 的语句并按名称指定 noOfDays 参数。

```csharp
public void run()
{
    double fee = calculateFee(noOfDays : 4);
    Console.WriteLine("Fee is {fee}");
}
```

- 18. 在调试菜单上，选择不启动调试以生成并运行程序。

程序显示以下消息：

```
calculateFee using two optional parameters
Fee is 2000
```

这次，run 方法调用了接受两个可选参数的 calculateFee 版本。方法调用省略了第一个参数（dailyRate）并按名称指定了第二个参数。接受两个可选参数的 calculateFee 方法版本是唯一与调用匹配的版本。

- 19. 按任意键关闭控制台窗口并返回到 Visual Studio。

- 20. 修改接受两个可选参数的 calculateFee 方法的实现。将第一个参数的名称更改为 theDailyRate，并更新 return 语句以匹配以下代码中显示的加粗内容：

```csharp
private double calculateFee(double theDailyRate = 500.0, int noOfDays = 1)
{
    Console.WriteLine("calculateFee using two optional parameters");
    return theDailyRate * noOfDays;
}
```

- 21. 在 run 方法中，修改调用 calculateFee 的语句并按名称指定 theDailyRate 参数。

```csharp
public void run()
{
    double fee = calculateFee(theDailyRate : 375.0);
    Console.WriteLine("Fee is {fee}");
}
```

- 22. 在 **调试** 菜单上，选择 **不启动调试** 以生成并运行程序。

程序显示以下消息：

```
calculateFee using two optional parameters
Fee is 375
```

上次你指定了费用但未指定日费率（步骤 14），run 方法调用了接受一个可选参数的 calculateFee 版本。这次，run 方法调用了接受两个可选参数的 calculateFee 版本。在此情况下，使用命名参数更改了编译器解析方法调用的方式。如果你指定命名参数，编译器会将参数名称与方法声明中指定的参数名称进行比较，并选择具有匹配名称的参数的方法。如果你在调用 calculateFee 方法时将参数指定为 aDailyRate : 375.0，程序将无法编译，因为没有任何版本的方法具有与该名称匹配的参数。

- 23. 按任意键关闭控制台窗口并返回到 Visual Studio。

### 摘要

在本章中，你学习了如何定义方法来实现命名代码块。你了解了如何将参数传递给方法以及如何从方法返回数据。你还了解了如何调用方法、传递参数并获取返回值。你学习了如何定义具有不同参数列表的重载方法，并了解了变量的作用域如何确定其可访问位置。然后，你使用 Visual Studio 2022 调试器逐行执行代码。最后，你学习了如何编写接受可选参数的方法以及如何使用命名参数调用方法。

- 如果你想继续学习下一章，请保持 Visual Studio 2022 运行并转到第 4 章，“使用决策语句”。
- 如果你想现在退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到保存对话框，请选择“是”并保存项目。

### 快速参考

| 要执行的操作 | 操作方法 |
|---|---|
| 声明方法 | 在类中编写方法。指定方法名称、参数列表和返回类型，后跟大括号之间的方法体。例如：int addValues(int leftHandSide, int rightHandSide) { ... } |
| 从方法内返回值 | 在方法内编写 return 语句。例如：return leftHandSide + rightHandSide; |
| 从方法内返回多个值 | 编写返回元组的 return 语句。例如：return (division, remainder); |
| 在方法结束前从方法返回 | 在方法内编写 return 语句。例如：return; |
| 定义表达式主体方法 | 使用 => 序列，后跟定义方法主体的表达式和一个分号。例如：double calculateFee(double dailyRate, int noOfDays) => dailyRate * noOfDays; |
| 调用方法 | 编写方法名称，后跟括号内的任何参数。例如：addValues(39, 3); |
| 调用返回元组的方法 | 按前面所示调用方法，但将结果赋给括号内的一组变量。返回元组的每个值应有一个变量。例如：int division, remainder; (division, remainder) = divide(leftHandSide, rightHandSide); |
| 使用生成方法存根向导 | 右键单击对方法的调用，然后选择“生成方法存根”。 |
| 创建嵌套方法 | 在另一个方法的主体内定义方法。例如：long CalculateFactorial(string input) { ... long factorial (int dataValue) { if (dataValue == 1) { return 1; } else return dataValue * factorial(dataValue - 1); } ... } |
| 显示调试工具栏 | 在“视图”菜单上，指向“工具栏”，然后选择“调试”。 |
| 逐过程进入方法 | 在调试工具栏上，选择“逐过程进入”。或者在“调试”菜单上，选择“逐过程进入”。 |
| 逐过程退出方法 | 在调试工具栏上，选择“逐过程退出”。或者在“调试”菜单上，选择“逐过程退出”。 |
| 为方法指定可选参数 | 在方法声明中为参数提供默认值。例如：void octMethod(int first, double second = 0.0, string third = "Hello") { ... } |
| 将方法参数作为命名参数传递 | 在方法调用中指定参数名称。例如：octMethod(first : 100, third : "world"); |





## 使用决策语句

- 声明布尔变量。
- 使用布尔运算符创建结果为 true 或 false 的表达式。
- 编写 if 语句，根据布尔表达式的结果做出决策。
- 编写 switch 语句，做出更复杂的决策。

第 3 章“编写方法和应用作用域”介绍了如何将相关语句分组到方法中。它还演示了如何使用参数将信息传递给方法，以及如何使用 return 语句将信息从方法传出。

将程序划分为一组离散的方法，每个方法都旨在执行特定任务或计算，这是一种必要的设计策略。许多程序需要解决大型且复杂的问题。将程序拆分为方法有助于你理解这些问题，并一次专注于解决其中一部分。

第 3 章中的方法非常简单直接，每条语句在前一条语句完成后按顺序执行。但是，要解决许多现实世界中的问题，你还必须能够编写有选择地执行不同操作的代码，并根据情况在方法中采取不同的路径。在本章中，你将学习如何完成此任务。

### 声明布尔变量

在 C# 编程的世界里（与现实世界不同），一切都是非黑即白、非对即错、非真即假。例如，如果你创建一个名为 x 的整数变量，将值 99 赋给它，然后询问 x 是否包含值 99，答案肯定是 true。如果你询问 x 是否小于 10，答案肯定是 false。这些是布尔表达式的示例。布尔表达式的求值结果始终是 true 或 false。

> 注意 这些问题的答案不一定对所有其他编程语言都具有确定性。未赋值的变量具有未定义的值，例如，你不能说它肯定小于 10。此类问题是 C 和 C++ 程序中错误的常见来源。Microsoft Visual C# 编译器通过确保你在检查变量之前始终为其赋值来解决此问题。如果你尝试检查未赋值变量的内容，你的程序将无法编译。

Visual C# 提供了一种名为 bool 的数据类型。bool 变量可以保存两个值之一：true 或 false。例如，以下三条语句声明一个名为 areYouReady 的 bool 变量，将 true 赋给该变量，然后将其值写入控制台：

```
bool areYouReady;
areYouReady = true;
Console.WriteLine(areYouReady); // writes True to the console
```

### 使用布尔运算符

布尔运算符执行的计算结果为 true 或 false。C# 有几个非常有用的布尔运算符，其中最简单的是 NOT 运算符，由感叹号 (!) 表示。! 运算符对布尔值取反，得到与该值相反的值。在前面的示例中，如果变量 areYouReady 的值为 true，则表达式 !areYouReady 的值为 false。

### 理解相等和关系运算符

你将频繁使用的两个布尔运算符是相等 (==) 和不等 (!=)。这些是二元运算符，可用于确定一个值是否与同一类型的另一个值相同，并返回布尔结果。下表总结了这些运算符的工作原理，以名为 age 的 int 变量为例：

| 运算符 | 含义 | 示例 | age 为 42 时的结果 |
|---|---|---|---|
| == | 等于 | age == 100 | false |
| != | 不等于 | age != 0 | true |

不要将相等运算符 == 与赋值运算符 = 混淆。表达式 x==y 将 x 与 y 进行比较，如果值相同，则其值为 true。表达式 x=y 将 y 的值赋给 x，并将 y 的值作为其结果返回。

与 == 和 != 密切相关的是关系运算符。你使用这些运算符来确定一个值是否小于或大于同一类型的另一个值。下表展示了如何使用这些运算符：

| 运算符 | 含义 | 示例 | age 为 42 时的结果 |
| :--- | :--- | :--- | :--- |
| < | 小于 | age < 21 | false |
| <= | 小于或等于 | age <= 18 | false |
| > | 大于 | age > 16 | true |
| >= | 大于或等于 | age >= 42 | true |

### 理解条件逻辑运算符

C# 提供了另外两个二元布尔运算符：逻辑 AND 运算符，由 && 符号表示，以及逻辑 OR 运算符，由 || 符号表示。统称为条件逻辑运算符。它们的目的是将两个布尔表达式或值组合成单个布尔结果。这些运算符与相等和关系运算符相似，因为它们出现的表达式的值为 true 或 false，但不同之处在于它们操作的值也必须是 true 或 false。

当且仅当 && 运算符正在求值的两个布尔表达式都为 true 时，其结果才为 true。以下示例摘自才艺比赛的评判标准。参赛者的舞蹈和歌唱能力都会接受评估。评委会为每项能力打 0 分（毫无天赋）到 10 分（应该成为专业人士）之间的分数。只要参赛者每项能力得分都达到 7 分或以上，就能进入比赛的下一阶段：

```
int dancingAbility = ...; // Value assigned by judge
int singingAbility = ...; // Value assigned by judge
bool canMoveToNextStage;
canMoveToNextStage = (dancingAbility >= 7) && (singingAbility >= 7);
```

> 提示 此示例中的括号实际上是多余的，但它们有助于澄清表达式的目的。

当 || 运算符求值的任一布尔表达式为 true 时，其结果为 true。你使用 || 运算符来确定组合布尔表达式中是否有任意一个为 true。例如，如果 dancingAbility 的值小于 7 或 singingAbility 的值小于 7，则以下语句将值 true 赋给 eliminateContestant：

```
bool eliminateContestant;
eliminateContestant = (dancingAbility < 7) || (singingAbility < 7);
```

### 短路求值

&& 和 || 运算符都表现出一种称为短路求值的特性。短路求值描述的是在确定条件逻辑表达式的结果时，不需要对两个操作数都进行求值的情况。例如，如果 && 运算符的左操作数求值为 false，则无论右操作数的值如何，整个表达式的结果都必须为 false。同样，如果 || 运算符的左操作数求值为 true，则无论右操作数的值如何，整个表达式的结果都必须为 true。在这些情况下，&& 和 || 运算符会跳过对右操作数的求值。请考虑前面显示的第一个示例：

```
(dancingAbility > 7) && (singingAbility > 7);
```

在这个表达式中，如果 dancingAbility 的值小于 7，则 && 左侧的布尔表达式求值为 false。这意味着整个表达式的结果必须为 false，并且不会对 && 运算符右侧的布尔表达式进行求值。

现在考虑第二个示例：

```
(dancingAbility < 7) || (singingAbility < 7);
```

在这里，如果 dancingAbility 的值小于 7，则 || 左侧的布尔表达式求值为 true。这意味着整个表达式的结果必须为 true，并且不会对 || 运算符右侧的布尔表达式进行求值。

如果你仔细设计使用条件逻辑运算符的表达式，可以通过避免不必要的工作来提升代码性能。将可以轻松求值的简单布尔表达式放在条件逻辑运算符的左侧，将更复杂的表达式放在右侧。在许多情况下，你会发现程序不需要对更复杂的表达式进行求值。

> 注意 布尔表达式可以调用返回 true/false 值的布尔方法。请注意，在使用短路求值的布尔表达式中，该方法可能并不总是会运行。

### 总结运算符优先级和结合性

下表总结了你迄今所学的所有运算符的优先级和结合性。同一类别中的运算符具有相同的优先级。表中位置较高的类别中的运算符优先级高于位置较低的类别中的运算符。

| 类别 | 运算符 | 描述 | 结合性 |
| :--- | :--- | :--- | :--- |
| 主要 | () ++ -- | 优先级覆盖 后置递增 后置递减 | 左 |
| 一元 | ! + - ++ -- | 逻辑 NOT 返回操作数不变的值 返回操作数取反的值 前置递增 前置递减 | 左 |





| 类别 | 运算符 | 说明 | 结合性 |
|---|---|---|---|
| 乘法 | * / % | 乘法<br>除法<br>求余（取模） | 左 |
| 加法 | + - | 加法<br>减法 | 左 |
| 关系 | < <= > >= | 小于<br>小于或等于<br>大于<br>大于或等于 | 左 |
| 相等 | == != | 等于<br>不等于 | 左 |
| 条件 AND | && | 条件 AND | 左 |
| 条件 OR | || | 条件 OR | 左 |
| 赋值 | = | 将右操作数赋给左操作数并返回所赋的值 | 右 |

请注意，&& 运算符和 || 运算符的优先级不同：&& 高于 ||。

### 模式匹配

C# 8.0 包含新的模式匹配功能。模式扩展了许多 C# 语句的决策功能。它们还可以使您的代码比以前更加简洁易读。

模式匹配使用 is 运算符。解释布尔表达式模式匹配的最简单方法是通过另一个示例。以下语句仅当 percent 变量的值大于或等于 0 且 percent 的值小于或等于 100 时，才将值 true 赋给布尔变量 validPercentage：

```
bool validPercentage;
int percent = ... ;
validPercentage = (percent >= 0) && (percent <= 100);
```

模式匹配使您能够将表达式简化为：

```
validPercentage = (percent is >= 0 and <= 100);
```

is 运算符与布尔运算符 and（称为合取模式运算符）和布尔运算符 or（称为析取模式运算符）一起使用。您不能将 && 或 || 与 is 一起使用。此外，模式匹配仅将单个变量与模式匹配。例如，以下代码尝试对两个变量 dancingAbility 和 singingAbility 进行求值，但无法工作（无法编译）：

```
canMoveToNextStage = (dancingAbility is >= 7 and singingAbility is >= 7);
```

C# 模式匹配还提供 not 运算符用于与 is 一起使用。它类似于 ! 运算符，但仅适用于模式。以下代码显示了确定 percent 变量中的值是否在 0 到 100 范围内的另一种方法：

```
validPercentage = (percent is not < 0 and not > 100);
```

### 使用 if 语句进行决策

在方法中，当您希望根据布尔表达式的结果在执行两个不同语句之间进行选择时，可以使用 if 语句。

### 了解 if 语句语法

if 语句的语法如下（if 和 else 是 C# 关键字）：

```
if ( booleanExpression )
    statement-1;
else
    statement-2;
```

如果 booleanExpression 的值为 true，则运行 statement-1；否则，运行 statement-2。else 关键字及其后的 statement-2 是可选的。如果没有 else 子句且布尔表达式的值为 false，则执行继续执行 if 语句后面的任何代码。

注意 布尔表达式必须用括号括起来。否则，代码将无法编译。

例如，以下是一个 if 语句，用于递增表示秒表秒针的变量。（目前忽略分钟。）如果 seconds 变量的值为 59，则将其重置为 0；否则，使用 ++ 运算符将其递增：

```
int seconds;
...
if (seconds == 59)
    seconds = 0;
else
    seconds++;
```

### 仅限布尔表达式！

if 语句中的表达式必须用括号括起来。此外，表达式必须是布尔表达式。在某些其他语言（尤其是 C 和 C++）中，您可以编写整数表达式，编译器会静默地将整数值转换为 true（非零）或 false（0）。C# 不支持此行为，如果您编写此类表达式，编译器会报告错误。

如果您在 if 语句中意外指定赋值运算符 (=) 而不是相等性测试运算符 (==)，则 C# 编译器会识别您的错误并拒绝编译您的代码，如以下示例所示：

```
int seconds;
...
if (seconds = 59) // compile-time error
...
if (seconds == 59) // ok
```

意外赋值是 C 和 C++ 程序中另一种常见的错误来源，它们会静默地将所赋的值（59）转换为布尔表达式（任何非零值都被视为 true），结果是 if 语句后面的代码每次都会执行。顺便说一句，您可以将布尔变量用作 if 语句的表达式，尽管它仍必须用括号括起来，如以下示例所示：

```
bool inWord;
...
if (inWord == true) // ok, but not commonly used
...
if (inWord) // more common and considered better style
```

### 使用块对语句进行分组

请注意，前面所示的 if 语句语法在 if ( booleanExpression ) 后指定一个语句，在 else 关键字后指定一个语句。但是，有时您希望在布尔表达式为 true 时执行多个语句。

您可以将语句分组到新方法中，然后调用新方法，但更简单的解决方案是将语句分组到块中。块只是一组位于左花括号和右花括号之间的语句序列。

在以下示例中，两个将 seconds 变量重置为 0 并递增 minutes 变量的语句被分组到块中，如果 seconds 的值等于 59，则整个块将执行：

```
int seconds = 0;
int minutes = 0;
...
if (seconds == 59)
{
    seconds = 0;
    minutes++;
}
else
{
    seconds++;
}
```

> 重要 如果省略花括号，C# 编译器仅将第一个语句（seconds = 0;）与 if 语句关联。编译程序编译程序时，后续语句（minutes++;）不会被编译器识别为 if 语句的一部分。此外，当编译器到达 else 关键字时，它不会将其与前面的 if 语句关联，而是会报告语法错误。因此，最佳实践是始终在块中定义 if 语句每个分支的语句，即使块只包含一个语句。如果您以后想要添加更多代码，这可能会为您省去一些麻烦。

块还会启动一个新作用域。您可以在块内定义变量，但它们将在块结束时消失。以下代码片段说明了这一点：

```
if (...) {
    int myVar = 0;
    // ... // myVar can be used here
} // myVar disappears here
else
{
    // myVar cannot be used here
    ...
} // myVar cannot be used here
```

### 级联 if 语句

您可以将 if 语句嵌套在其他 if 语句中。这样，您可以将一系列布尔表达式链接在一起，它们会逐个测试，直到其中一个的值为 true。

在以下示例中，如果 day 的值为 0，则第一个测试的值为 true，并且 dayName 被赋值为字符串 "Sunday"。如果 day 的值不是 0，则第一个测试失败，控制权传递到 else 子句，该子句运行第二个 if 语句并将 day 的值与 1 进行比较。第二个 if 语句仅在第一个测试为 false 时执行。同样，第三个 if 语句仅在第一个和第二个测试均为 false 时执行，依此类推。

```
if (day == 0)
{
    dayName = "Sunday";
}
else if (day == 1)
{
    dayName = "Monday";
}
else if (day == 2)
{
    dayName = "Tuesday";
}
else if (day == 3)
{
    dayName = "Wednesday";
}
else if (day == 4)
{
    dayName = "Thursday";
}
else if (day == 5)
{
    dayName = "Friday";
}
else if (day == 6)
{
    dayName = "Saturday";
}
else
{
    dayName = "unknown";
}
```

在以下练习中，您将编写一个使用级联 if 语句来比较两个日期的方法。

### 编写 if 语句

- 1. 启动 Microsoft Visual Studio 2022，如果它尚未运行。
- 2. 打开选择解决方案，它位于您的文档文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 4\\ Selection 文件夹中。
- 3. 在“调试”菜单上，选择“开始调试”。

Visual Studio 2022 生成并运行应用程序。窗体显示两个名为 firstDate 和 secondDate 的 DatePicker 控件。它们分别标记为 First 和 Second。

![](img/9e8943a8ec32fe260d556824a524bdf0_150_0.png)

- 4. 选择“比较”。

窗口下半部分的框中会出现以下文本：

```
firstDate == secondDate : False
firstDate <= secondDate : True
firstDate < secondDate : False
firstDate >= secondDate : False
firstDate > secondDate : False
firstDate == secondDate : True
```





布尔表达式 firstDate == secondDate 应该为 true，因为 firstDate 和 secondDate 均设置为当前日期。但实际上，只有小于运算符和大于或等于运算符似乎工作正常。

- 5. 返回到 Visual Studio 2022。在“调试”菜单上，选择“停止调试”。
- 6. 在“代码和文本编辑器”窗口中显示 MainPage.xaml.cs 文件的代码。
- 7. 找到 compareClick 方法，其外观应如下所示：

```csharp
private void compareClick(object sender, RoutedEventArgs e)
{
    int diff = dateCompare(firstDate.Date.LocalDateTime, secondDate.Date.LocalDateTime);
    info.Text = "";
    show("FirstDate == secondDate", diff == 0);
    show("FirstDate <= secondDate", diff <= 0);
    show("FirstDate < secondDate", diff < 0);
    show("FirstDate >= secondDate", diff >= 0);
    show("FirstDate > secondDate", diff > 0);
    show("FirstDate != secondDate", diff != 0);
}
```

此方法在用户在窗体上选择“比较”按钮时运行。表达式 firstDate.Date.LocalDateTime 和 secondDate.Date.LocalDateTime 包含 DateTime 值；它们表示应用程序其他位置中 firstDate 和 secondDate 控件上显示的日期。DateTime 数据类型只是另一种数据类型，如 int 或 float，只不过它包含子元素，可用于访问日期的各个部分，例如年、月或日。

compareClick 方法将两个 DateTime 值传递给 dateCompare 方法。此方法的目的是比较日期，如果日期相同则返回 int 值 0，如果第一个日期小于第二个日期则返回 –1，如果第一个日期大于第二个日期则返回 +1。如果一个日期在时间上晚于另一个日期，则认为它大于另一个日期。您将在下一步中检查 dateCompare 方法。

show 方法在窗体下半部分的 info 框中显示比较结果。

- 8. 找到 dateCompare 方法，其外观应如下所示：

```csharp
private int dateCompare(DateTime leftHandSide, DateTime rightHandSide)
{
    // TO DO
    return 42;
}
```

此方法当前在每次调用时都返回相同的值，而不是 0、1 或 +1，无论其参数的值如何。这解释了为什么应用程序未按预期工作。您必须在此方法中实现逻辑，以正确比较两个日期。

- 9. 从 dateCompare 方法中删除 // TO DO 注释和 return 语句。

- 10. 将以下以粗体显示的语句添加到 dateCompare 方法的主体中：

```csharp
private int dateCompare(DateTime leftHandSide, DateTime rightHandSide)
{
    int result = 0;

    if (leftHandSide.Year < rightHandSide.Year)
    {
        result = -1;
    }
    else if (leftHandSide.Year > rightHandSide.Year)
    {
        result = 1;
    }
}
```

> 注意：暂不要尝试生成应用程序。dateCompare 方法尚未完成，生成将失败。

如果表达式 leftHandSide.Year < rightHandSide.Year 为 true，则 leftHandSide 中的日期必须早于 rightHandSide 中的日期，因此程序将 result 变量设置为 -1。否则，如果表达式 leftHandSide.Year > rightHandSide.Year 为 true，则 leftHandSide 中的日期必须晚于 rightHandSide 中的日期，并且程序将 result 变量设置为 1。

如果表达式 leftHandSide.Year < rightHandSide.Year 为 false 且表达式 leftHandSide.Year > rightHandSide.Year 也为 false，则两个日期的 Year 属性必须相同，因此程序需要比较每个日期中的月份。

- 11. 将以下以粗体显示的语句添加到 dateCompare 方法的主体中。在前一步输入的代码后立即键入它们：

```csharp
private int dateCompare(DateTime leftHandSide, DateTime rightHandSide)
{
    ...
    else if (leftHandSide.Month < rightHandSide.Month)
    {
        result = -1;
    }
    else if (leftHandSide.Month > rightHandSide.Month)
    {
        result = 1;
    }
}
```

这些语句比较月份，遵循与前一步中用于比较年份类似的逻辑。

如果表达式 leftHandSide.Month < rightHandSide.Month 为 false 且表达式 leftHandSide.Month > rightHandSide.Month 也为 false，则两个日期的 Month 属性必须相同，因此程序最终需要比较每个日期中的日期（天）。

- 12. 将以下以粗体显示的语句添加到 dateCompare 方法的主体中，位置在前两步输入的代码之后。同时，删除先前添加的 return 42 语句：

```csharp
private int dateCompare(DateTime leftHandSide, DateTime rightHandSide)
{
    ...
    else if (leftHandSide.Day < rightHandSide.Day)
    {
        result = -1;
    }
    else if (leftHandSide.Day > rightHandSide.Day)
    {
        result = 1;
    }
    else
    {
        result = 0;
    }
    return result;
}
```

到现在您应该能识别出这种逻辑的形式。

如果 leftHandSide.Day < rightHandSide.Day 和 leftHandSide.Day > rightHandSide.Day 均为 false，则两个变量的 Day 属性中的值必须相同。Month 值和 Year 值也必须分别相同，程序逻辑才能到达此点。因此，两个日期必须相同，所以程序将 result 的值设置为 0。

最后一条语句返回 result 变量中存储的值。

- 13. 在“调试”菜单上，选择“开始调试”以重新生成并运行应用程序。
- 14. 选择“比较”。

以下文本出现在框中：

```
firstDate == secondDate : True
firstDate <= secondDate : False
firstDate < secondDate : False
firstDate <= secondDate : True
firstDate > secondDate : False
```

这些是相同日期的正确结果。

- 15. 选择 DatePicker 控件为第二个日期选择一个较晚的日期（选择控件底部的勾选标记以确认选择）。然后选择“比较”。

![](img/9e8943a8ec32fe260d556824a524bdf0_154_0.png)

以下文本出现在框中：

```
firstDate == secondDate: False
firstDate <= secondDate: True
firstDate < secondDate: True
firstDate >= secondDate: False
firstDate > secondDate: False
firstDate != secondDate: False
```

同样，当第一个日期早于第二个日期时，这些是正确的结果。

- 16. 测试其他一些日期并验证结果是否符合您的预期。
- 17. 完成后返回到 Visual Studio 2022 并停止调试。

### 在实际应用程序中比较日期

现在您已经了解了如何使用相当长且复杂的一系列 if 和 else 语句，我应该指出，这不是您在实际应用程序中用来比较日期的技术。如果您查看前一练习中的 dateCompare 方法，您会发现两个参数 leftHandSide 和 rightHandSide 是 DateTime 值。您编写的逻辑仅比较这些参数的日期部分，但它们还包含您未考虑（或未显示）的时间元素。要使两个 DateTime 值被视为相等，它们不仅应具有相同的日期，还应具有相同的时间。比较日期和时间是如此常见的操作，以至于 DateTime 类型实际上有一个名为 Compare 的内置方法来完成此操作：它比较两个 DateTime 参数并返回一个值，该值指示第一个参数是否小于第二个参数。如果是，结果将为负数；如果不是，结果将为正数。如果两个参数表示相同的日期和时间，结果将为 0。

### 使用 switch 语句

有时，当您编写级联 if 语句时，每个 if 语句看起来都很相似，因为它们都计算相同的表达式。唯一的区别是，每个 if 都将表达式的结果与不同的值进行比较。

例如，请考虑以下使用 if 语句来检查 day 变量中的值并确定是星期几的代码块：

```
if (day == 0)
{
    dayName = "Sunday";
}
else if (day == 1)
{
    dayName = "Monday";
}
else if (day == 2)
{
    dayName = "Tuesday";
}
else if (day == 3)
{
    ...
}
else
{
    dayName = "Unknown";
}
```

在许多此类情况下，您可以将级联 if 语句重写为 switch 语句，以使程序更高效且更易读。

### 了解 switch 语句语法

switch 语句的语法如下（switch、case 和 default 是关键字）：

```
switch ( controllingExpression )
{
    case constantExpression :
        statements
        break;
    case constantExpression :
        statements
        break;
    ...
    default :
        statements
        break;
}
```

controllingExpression 必须括在括号中，且仅计算一次。控制权随后跳转到由 constantExpression 标识的代码块，其值等于 controllingExpression 的结果。（constantExpression 标识符也称为 case 标签。）





执行会一直运行到 break 语句，此时 switch 语句结束，程序继续执行 switch 语句右花括号之后的第一条语句。如果没有任何常量表达式值等于控制表达式的值，则可选 default 标签下方的语句将运行。

> 注意 每个常量表达式值必须唯一，以便控制表达式只能匹配其中一个。如果控制表达式的值不匹配任何常量表达式值且没有 default 标签，程序执行将继续执行 switch 语句右花括号之后的第一条语句。

因此，你可以将之前的级联 if 语句重写为以下 switch 语句：

```
switch (day)
{
    case 0 :
        dayName = "Sunday";
        break;
    case 1 :
        dayName = "Monday";
        break;
    case 2 :
        dayName = "Tuesday";
        break;
    ...
    default :
        dayName = "Unknown";
        break;
}
```

### 遵循 switch 语句规则

基本的 switch 语句非常有用，但你编写的任何 switch 语句都必须遵守以下规则：

- 只能在某些数据类型上使用 switch，例如 int、char 或 string。对于其他任何类型，必须使用 if 语句。

> 注意 可以将 switch 与 float 和 double 数据类型一起使用，但这样做可能没有意义。这是因为浮点值被存储为近似值（尽管非常准确的近似值），而不是确定值。只有 int、long 和 decimal 等数值类型才有保证的值。

- case 标签必须是常量表达式，例如，如果 switch 数据类型是 int，则为 42；如果是 char，则为 '42'；如果是 string，则为 "42"。如果需要在运行时计算 case 标签值，则必须使用 if 语句。

- case 标签必须是唯一的表达式。换句话说，两个 case 标签不能具有相同的值。

- 可以通过提供一组 case 标签且中间没有任何语句，来指定要为多个值运行相同的语句。在这种情况下，列表中最后一个标签的代码将针对该列表中的所有情况执行。但是，如果一个标签有一个或多个关联语句，则执行不能穿透到后续标签；在这种情况下，编译器会生成错误。以下代码片段说明了这些要点：

```
switch (trumps)
{
    case "Hearts" :
    case "Diamonds" : // Fall-through allowed - no code between labels
        color = "Red"; // Code executed for Hearts and Diamonds
        break;
    case "Clubs" :
        color = "Black";
    case "Spades": // Error - code between labels
        color = "Black";
        break;
}
```

> 注意 break 语句是停止穿透的最常见方式，但也可以使用 return 语句退出包含 switch 语句的方法，或使用 throw 语句生成异常并中止 switch 语句。throw 语句在第 6 章“管理错误和异常”中有所描述。

### switch 穿透规则

如果中间有任何代码，你就不能意外地从一个 case 标签穿透到下一个，因此可以自由重新排列 switch 语句的各个部分而不影响其含义（包括 default 标签，按惯例通常放在最后，但不必如此）。

C 和 C++ 程序员应注意，switch 语句中的每个 case（甚至 default 标签的 case）都必须使用 break 语句。这一要求是一件好事，因为在 C 或 C++ 程序中忘记编写 break 语句很常见，这会导致执行穿透到下一个标签，从而产生难以发现的错误。

如果你真的想这样做，可以在 C# 中使用 goto 语句模拟 C/C++ 的穿透，跳转到下一个 case 或 default 标签。不过，通常不推荐使用 goto，本书也不会演示如何操作。

在以下练习中，你将完成一个程序，该程序读取字符串的字符并将每个字符映射到其 XML 表示形式。例如，左尖括号字符 (<) 在 XML 中具有特殊含义（用于形成元素）。如果数据中包含此字符，则必须将其翻译为文本实体 &lt;，以便 XML 处理器知道它是数据而不是 XML 指令的一部分。类似规则适用于右尖括号 (>)、和号 (&)、单引号 (') 和双引号 (") 字符。在此，你将编写一个 switch 语句来测试字符的值，并将特殊 XML 字符作为 case 标签捕获。

### 编写 switch 语句

- 1. 如果 Visual Studio 2022 未在运行，请启动它。

- 2. 打开 SwitchStatement 解决方案，它位于你的“文档”文件夹中的 \\Microsoft Press\\VCSBS\\ Chapter 4\\SwitchStatement 文件夹中。

- 3. 在“调试”菜单上，选择“开始调试”。

Visual Studio 2022 生成并运行应用程序。该应用程序显示一个包含两个框的窗体，两个框之间由一个“复制”按钮分隔。

- 4. 将以下示例文本键入上方框中：

```
inRange = (lo <= number) && (hi >= number);
```

- 5. 选择“复制”。

该语句会原样复制到下方框中，且不对 <、& 或 > 字符进行任何翻译。

![](img/9e8943a8ec32fe260d556824a524bdf0_158_0.png)

- 6. 返回 Visual Studio 2022 并停止调试。

- 7. 在“代码和文本编辑器”窗口中显示 MainPage.xaml.cs 的代码并找到 copyOne 方法。它目前如下所示：

```csharp
private void copyOne(char current)
{
    switch (current)
    {
        default:
            target.Text += current;
            break;
    }
}
```

copyOne 方法将指定为其输入参数的字符复制到下方框中显示的文本末尾。目前，copyOne 包含一个只有一个 default 操作的 switch 语句。在接下来的几个步骤中，你将修改此 switch 语句，以将在 XML 中具有重要意义的字符转换为其 XML 映射。例如，< 字符将转换为字符串 &lt;。

- 8. 将以下以粗体显示的语句添加到 switch 语句中，位于语句的左花括号之后且直接位于 default 标签之前：

```csharp
switch (current)
{
    case '<':
        target.Text += "&lt;";
        break;
    default:
        target.Text += current;
        break;
}
```

如果正在复制的当前字符是左尖括号 (<)，则前面的代码会将字符串 "&lt;" 追加到正在输出的文本中，以代替该字符。

- 9. 将以下以粗体显示的 case 添加到 switch 语句中，位于你刚刚添加的 break 语句之后，但在 default 标签之上：

```csharp
case '<':
    target.Text += "&lt;";
    break;
case '>':
    target.Text += "&gt;";
    break;
case '&':
    target.Text += "&amp;";
    break;
case '"':
    target.Text += "&quot;";
    break;
case '\'':
    target.Text += "&apos;";
    break;
default:
    target.Text += current;
    break;
```

> 注意 单引号 (') 和双引号 (") 在 C# 中具有特殊含义。它们用于分隔字符和字符串常量。最后两个 case 标签中的反斜杠 (\\) 是转义字符，它导致 C# 编译器将这些字符视为文本而非分隔符。

- 10. 在“调试”菜单上，选择“开始调试”。

- 11. 将以下文本键入上方框中：
- inRange = (lo <= number) && (hi >= number);

- 12. 选择“复制”。
- 该语句会复制到下方框中。这一次，每个字符都会经过 switch 语句中实现的 XML 映射。目标框显示以下文本：
- inRange = (lo &lt;= number) &&amp;&amp; (hi &gt;= number);

- 13. 使用其他字符串进行实验，并验证所有特殊字符 (<, >, ", 和 ') 均已正确处理。

- 14. 返回 Visual Studio 并停止调试。

### 将 switch 表达式与模式匹配配合使用

switch 语句是一个强大的构造，但有时可能有点冗长且难以跟踪。switch 表达式与 switch 语句类似，区别在于它会产生一个值。这听起来像是一个微小的区别，但其用处远比听起来的要大。

C# 中表达式的模式匹配功能有时会使使用 switch 表达式比使用 switch 语句更合理。示例包括复杂的验证规则和数据分类。假设你想确定名为 measurement 的变量属于哪个值范围。可能的范围可能是负数 (<0)、零、singleDigit (介于 1 和 9 之间)、doubleDigit (介于 10 和 99 之间) 和 large (100 或更多)。以下代码显示如何执行此分类。结果存储在 range 字符串变量中：

```
int measurement = ....;
string range = measurement switch
{
    < 0 => "negative",
    0 => "zero",
    >= 1 and <= 9 => "singleDigit",
    >= 10 and <= 99 => "doubleDigit",
    >= 100 => "large"
};
```





### 需要注意的语法要点：

- switch 关键字充当运算符。示例中的测量变量和模式匹配块（花括号之间的代码）是操作数。
- 模式匹配块中的每一行包含一个模式和一个用于求值的表达式。字符序列 => 分隔这两个元素。
- 每个模式/表达式对之间用逗号分隔。没有 break 语句。
- 模式遵循前面描述的 if 语句中模式的相同语法。
- 如果模式与 switch 运算符的第一个操作数匹配，则计算 => 右侧的表达式。
- switch 表达式必须捕获第一个操作数中可能出现的每个值。在运行时，如果操作数没有匹配的模式，您将收到错误消息 "The switch expression does not handle all possible values of its input type (it is not exhaustive)"。您可以使用下划线字符作为兜底，以匹配先前未处理的任何情况。

switch 表达式还支持 switch 语句不提供的一系列情况。随着您继续阅读本书，将看到许多这类示例。

### 使用 switch 表达式

1. 返回上一练习中使用的 SwitchStatement 解决方案。
2. 找到 CopyOne 方法。它当前如下所示：

```
private void CopyOne(char current)
{
    switch (current)
    {
        case '<':
            target.Text += "&lt;";
            break;
        case '>':
            target.Text += "&gt;";
            break;
        case '&':
            target.Text += "&amp;";
            break;
        case '"':
            target.Text += "&quot;";
            break;
        case '\'':
            target.Text += "&#39;";
            break;
        default:
            target.Text += current;
            break;
    }
}
```

3. 删除整个 switch 语句，并用以下代码中以粗体显示的 switch 表达式替换它：

```
private void CopyOne(char current)
{
    target.Text += current switch
    {
        '<' => "&lt;",
        '>' => "&gt;",
        '&' => "&amp;",
        '"' => "&quot;",
        '\'' => "&#39;",
        '\\' => "&#92;",
        _ => current
    };
}
```

此 switch 表达式执行模式匹配，以确定要追加到屏幕上显示的输出的值。请注意，末尾的兜底情况使用下划线字符 (_) 作为匹配模式。另外，不要忘记在语句末尾添加分号。

此表达式比先前使用的 switch 语句更简洁、更易读。

4. 在“调试”菜单上，选择“开始调试”。
5. 在上方框中键入以下文本：

```
inRange = (lo <= number) && (hi >= number);
```

6. 选择“复制”。然后验证程序的功能与之前完全相同。
7. 返回 Visual Studio 并停止调试。

### 摘要

在本章中，您了解了布尔表达式和变量。您了解了如何在程序中使用 if 和 switch 语句中的布尔表达式来做出决策，并使用布尔运算符组合了布尔表达式。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行，并转到第 5 章“使用复合赋值和迭代语句”。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果出现保存对话框，请选择“是”并保存项目。

### 快速参考

| 要 | 执行此操作 |
| :--- | :--- |
| 确定两个值是否等效 | 使用 == 运算符或 != 运算符。例如：answer == 42 |
| 比较两个表达式的值 | 使用 <、<=、> 或 >= 运算符。例如：age >= 21 |
| 声明布尔变量 | 使用 bool 关键字作为变量的类型。例如：bool inRange; |
| 创建仅在两个条件均为 true 时才为 true 的布尔表达式 | 使用 && 运算符。例如：inRange = (lo <= number) && (number <= hi); |
| 创建在两个条件中任一为 true 时为 true 的布尔表达式 | 使用 || 运算符。例如：outOfRange = (number < lo) || (hi < number); |
| 如果条件为 true，则运行语句 | 使用 if 语句。例如：if (inRange) process(); |
| 如果条件为 true，则运行多个语句 | 使用 if 语句和块。例如：if (seconds == 59) { seconds = 0; minutes++; } |
| 将不同语句与控制表达式的不同值关联 | 使用 switch 语句。例如：switch (current) { case 0: ... break; case 1: ... break; default : ... break; } |
| 根据控制表达式的不同值向变量赋值 | 使用 switch 表达式。例如：string result = current switch { < 0 => "below zero", 0 => "zero", > 0 and < 100 => "between zero and a hundred", _ => "greater than a hundred" }; |

## 使用复合赋值和迭代语句

完成本章后，您将能够：

- 使用复合赋值运算符更新变量的值。
- 编写 while、for 和 do 迭代语句。
- 逐步执行 do 语句，并观察变量值的变化。

第 4 章“使用决策语句”演示了如何使用 if 和 switch 构造有选择地运行语句。在本章中，您将了解如何使用各种迭代（或循环）语句反复运行一个或多个语句。

编写迭代语句时，通常需要控制要执行的迭代次数。可以通过使用变量、在每次迭代时更新其值，并在变量达到特定值时停止过程来实现此目的。为帮助简化此过程，您将首先了解在这些情况下应使用的特殊赋值运算符，以更新变量的值。

### 使用复合赋值运算符

您已经了解了如何使用算术运算符创建新值。例如，以下语句使用加号运算符 (+) 向控制台显示比变量 answer 大 42 的值：

```
Console.WriteLine(answer + 42);
```

您还了解了如何使用赋值语句更改变量的值。以下语句使用赋值运算符 (=) 将 answer 的值更改为 42：

```
answer = 42;
```

如果要将 42 添加到变量的值，可以组合赋值运算符和加号运算符。例如，以下语句将 42 添加到 answer。运行此语句后，answer 的值比之前大 42：

```
answer = answer + 42;
```

虽然此语句有效，但您可能永远看不到经验丰富的程序员编写这样的代码。将值添加到变量非常常见，因此 C# 提供了一种使用 += 运算符以简写方式执行此任务的方法。因此，例如，要将 42 添加到 answer，可以编写以下语句：

```
answer += 42;
```

您可以使用此表示法将任何算术运算符与赋值运算符组合，如下表所示。这些运算符统称为复合赋值运算符。

| 不要这样写 | 这样写 |
|---|---|
| variable = variable * number; | variable *= number; |
| variable = variable / number; | variable /= number; |
| variable = variable % number; | variable %= number; |
| variable = variable + number; | variable += number; |
| variable = variable - number; | variable -= number; |

> 提示 复合赋值运算符与简单赋值运算符 (=) 共享相同的优先级和右结合性。

+= 运算符也适用于字符串；它将一个字符串追加到另一个字符串的末尾。例如，以下代码在控制台上显示 "Hello John"：

```
string name = "John";
string greeting = "Hello " ;
greeting += name;
Console.WriteLine(greeting);
```

不能在字符串上使用任何其他复合赋值运算符。

> 提示 递增或递减变量值 1 时，请使用递增 (++) 和递减 (--) 运算符，而不是复合赋值运算符。例如，将 count += 1; 替换为 count++;。





### 编写 while 语句

你使用 while 语句，只要某个条件为 true，就反复运行一条语句。while 语句的语法如下：

```
while ( booleanExpression )
statement
```

对布尔表达式（必须用括号括起来）进行求值。如果其值为 true，则运行该语句，并再次对布尔表达式求值。如果表达式仍为 true，则重复运行该语句，并再次对布尔表达式求值。此过程持续进行，直到布尔表达式的值为 false，此时 while 语句退出。然后执行继续于 while 语句之后的第一条语句。

while 语句与 if 语句具有以下语法相似之处（实际上，语法完全相同，仅关键字不同）：

- 表达式必须是布尔表达式。
- 布尔表达式必须写在括号内。
- 如果布尔表达式在首次求值时为 false，则不运行该语句。
- 如果要在 while 语句的控制下执行两条或多条语句，必须使用大括号将这些语句分组为一个块。

下面是一个将 0 到 9 的值写入控制台的 while 语句示例。请注意，一旦变量 i 达到值 10，while 语句就会结束，语句块中的代码将不再运行：

```
int i = 0;
while (i < 10)
{
    Console.WriteLine(i);
    i++;
}
```

所有 while 语句都应该在某个时刻终止。初学者常见的错误是忘记包含一条语句，以使布尔表达式最终求值为 false 并终止循环，这会导致程序永远运行。在示例中，语句 i++; 执行此作用。

> 注意 while 循环中的变量 i 控制循环执行的迭代次数。这是一种常见惯用法，执行此作用的变量有时称为哨兵变量。你也可以创建嵌套循环（一个循环内嵌套另一个循环）。在这些情况下，通常将此命名模式扩展为使用字母 j、k，甚至 l 作为用于控制这些循环中迭代的哨兵变量的名称。

提示。与 `if` 语句一样，建议你始终将 `while` 语句与块一起使用，即使该块只包含一条语句。这样，如果你稍后决定向 `while` 构造的主体添加更多语句，就清楚应该将它们添加到块中。如果不这样做，只有 `while` 构造中紧随布尔表达式之后的第一条语句会作为循环的一部分执行，这会导致难以发现的错误，例如：

```
int i = 0;
while (i < 10)
{
    Console.WriteLine(i);
}
    i++;
```

这段代码会无限循环，显示无限多个零，因为只有 `Console.WriteLine` 语句而非 `i++;` 语句作为 `while` 构造的一部分被执行。

在以下练习中，你将编写一个 `while` 循环，逐行遍历文本文件的内容，并将每一行写入窗体中的一个框。

#### 编写 while 语句

- 1. 使用 Microsoft Visual Studio 2022，打开 **WhileStatement** 解决方案，该解决方案位于你 **Documents** 文件夹中的 **\Microsoft Press\VCSBS\Chapter 5\WhileStatement\** 文件夹内。

- 2. 在 **Debug** 菜单上，选择 **Start Debugging**。

Visual Studio 2022 生成并运行应用程序。该应用程序是一个简单的文本文件查看器，你可以使用它来选择文本文件并显示其内容。

![](img/9e8943a8ec32fe260d556824a524bdf0_167_0.png)

- 3. 选择 Open File。

打开对话框将打开并显示 Documents 文件夹中的文件。（你计算机上的文件和文件夹列表可能与此处显示的不同。）你可以使用此对话框移动到文件夹并选择要显示的文件。

![](img/9e8943a8ec32fe260d556824a524bdf0_168_0.png)

- 4. 移动到你 Documents 文件夹中的 \Microsoft Press\VCSBS\Chapter 5\WhileStatement\WhileStatement 文件夹。

- 5. 选择文件 MainPage.xaml.cs，然后选择 Open。

文件名 MainPage.xaml.cs 出现在窗体顶部的框中，但文件内容不会出现在大框中。这是因为你尚未实现读取文件内容并显示它的代码。你将在以下步骤中添加此功能。

- 6. 返回 Visual Studio 2022 并停止调试。

- 7. 在代码和文本编辑器窗口中显示文件 MainPage.xaml.cs 的代码，并找到 openFileClick 方法。

当用户选择 Open 按钮以在打开对话框中选择文件时，此方法会运行。此时你无需了解此方法工作原理的精确细节；只需接受此方法会提示用户选择文件（使用 FileOpenPicker 对象）并打开所选文件以进行读取即可。

但是，openFileClick 方法中的最后两条语句很重要。它们如下所示：

```
TextReader reader = new StreamReader(InputStream.AsStreamForRead());
displayData(reader);
```

第一条语句声明一个名为 reader 的 TextReader 变量。TextReader 是 .NET 库提供的一个类。你可以使用此类从文件等源读取字符流。它位于 System.IO 命名空间中。此语句使 FileOpenPicker 对象中用户指定的文件中的数据可供 TextReader 对象使用，然后可以使用该对象从文件中读取数据。

最后一条语句调用名为 displayData 的方法，将 reader 作为参数传递给此方法。displayData 方法使用 reader 对象读取数据并将其显示在屏幕上（或者，一旦你编写完成此任务的代码，它就会这样做）。

- 8. 检查 displayData 方法。它目前如下所示：

  ```
  private void displayData(TextReader reader)
  {
      // TODO: add while loop here
  }
  ```

你可以看到，除了注释之外，此方法目前是空的。你需要在此处添加代码来获取和显示数据。

- 9. 将注释 // TODO: add while loop here 替换为以下语句：

  ```
  source.Text = "";
  ```

source 变量引用窗体上的大框。将其 Text 属性设置为空字符串 ("") 会清除此框中当前显示的任何文本。

- 10. 在你刚刚添加到 displayData 方法中的上一行之后添加以下语句：

  ```
  string line = reader.ReadLine();
  ```

此语句声明一个名为 line 的字符串变量，并调用 reader.ReadLine 方法将文件中的第一行读入此变量。当没有更多行可读时，此方法返回文件中的下一行文本或名为 null 的特殊值。

- 11. 在你刚刚输入的代码之后，向 displayData 方法添加以下语句：

  ```
  while (line is not null)
  {
      source.Text += line + '\n';
      line = reader.ReadLine();
  }
  ```

这是一个 while 循环，它逐行遍历文件，直到没有更多行可用。

while 循环开头的布尔表达式检查 `line` 变量中的值。如果它不是 null，则循环体将当前行文本连同换行符（`\n`）追加到 source 框的 Text 属性中来显示当前行文本。（TextReader 对象的 ReadLine 方法在读取每一行时会去除换行符，因此代码需要将其重新添加。）然后 while 循环在执行下一次迭代之前读取下一行文本。当文件中没有更多文本可读且 ReadLine 方法返回 null 值时，while 循环结束。

> 注意 你也可以使用 `!= null` 来测试 null 值。但是，表达式 `is not null` 更易读。

- 12. 在 while 循环末尾的右大括号之后键入以下语句：

  `reader.Dispose();`

  此语句释放与文件关联的资源并关闭它。这是一种良好做法，因为它允许其他应用程序使用该文件，并且释放用于访问文件的任何内存和其他资源。

- 13. 在 Debug 菜单上，选择 Start Debugging。

- 14. 当窗体出现时，选择 Open File。

- 15. 在打开对话框中，移动到你 Documents 文件夹中的 \Microsoft Press\VCSBS\Chapter 5\WhileStatement\WhileStatement\ 文件夹，选择文件 MainPage.xaml.cs，然后选择 Open。

> 注意 不要尝试打开不包含文本的文件。例如，如果你尝试打开可执行程序或图形文件，应用程序将只显示文件中二进制信息的文本表示形式。如果文件很大，可能会导致应用程序挂起，需要你强行终止它。





此时，所选文件的内容会出现在框中；你应该能认出自己一直在编辑的代码。以下图片显示了应用程序运行的情况：

![](img/9e8943a8ec32fe260d556824a524bdf0_171_0.png)

- 16. 滚动框中的文本并找到 displayData 方法。验证该方法是否包含你刚刚添加的代码。
- 17. 返回 Visual Studio 并停止调试。

### 编写 for 语句

在 C# 中，大多数 while 语句具有以下一般结构：

```
initialization
while (Boolean expression)
{
    statement
    update control variable
}
```

C# 中的 for 语句通过将初始化、布尔表达式和更新控制变量的代码合并在一起，提供了此类结构的更正式版本。你会发现 for 语句很有用，因为在 for 语句中，意外遗漏初始化或更新控制变量的代码要困难得多，因此你不太可能编写出永远循环的代码。以下是 for 语句的语法：

```
for (initialization; Boolean expression; update control variable) statement
```

构成 for 结构主体的语句可以是单行代码，也可以是用花括号括起来的代码块。

你可以将前面显示 0 到 9 整数的 while 循环改写为以下 for 循环：

```
for (int i = 0; i < 10; i++)
{
    Console.WriteLine(i);
}
```

初始化仅在循环开始时发生一次。然后，如果布尔表达式求值为 true，语句将运行。控制变量更新发生，然后布尔表达式被重新求值。如果条件仍然求值为 true，语句将再次执行，控制变量被更新，布尔表达式再次求值，依此类推。

请注意，初始化只发生一次，循环主体中的语句始终在更新发生之前执行，并且更新发生在布尔表达式重新求值之前。

提示 与 while 语句一样，即使 for 循环的主体只包含一条语句，始终使用代码块也被视为良好做法。如果你稍后向 for 循环的主体添加更多语句，这种方法将有助于确保你的代码始终作为每次迭代的一部分执行。

你可以省略 for 语句中的任何三个部分。如果省略布尔表达式，它默认为 true，因此以下 for 语句将永远运行：

```
for (int i = 0; ; i++)
{
    Console.WriteLine("somebody stop me!");
}
```

如果省略初始化和更新部分，你会得到一个拼写奇怪的 while 循环：

```
int i = 0;
for (; i < 10; )
{
    Console.WriteLine(i);
    i++;
}
```

注意 for 语句中的初始化、布尔表达式和更新控制变量部分必须始终用分号分隔，即使它们被省略时也是如此。

你还可以在 for 循环中提供多个初始化和多个更新。（不过，只能有一个布尔表达式。）要实现这一点，请用逗号分隔各个初始化和更新，如以下示例所示：

```
for (int i = 0, j = 10; i < j; i++, j--)
{
    ...
}
```

作为最后一个示例，以下是将前面练习中的 while 循环改写为 for 循环：

```
for (string line = reader.ReadLine(); line is not null; line = reader.ReadLine())
{
    source.Text += line + '\n';
}
```

### 理解 for 语句作用域

你可能已经注意到，可以在 for 语句的初始化部分声明变量。该变量的作用域限于 for 语句的主体，并在 for 语句结束时消失。此规则有两个重要后果。首先，你不能在 for 语句结束后使用该变量，因为它已不在作用域内。以下是一个示例：

```
for (int i = 0; i < 10; i++)
{
    ...
}
Console.WriteLine(i); // compile-time error
```

其次，你可以编写两条或多条重用同一变量名的语句，因为每个变量都在不同的作用域中，如以下代码所示：

```
for (int i = 0; i < 10; i++) { ... } for (int i = 0; i < 20; i += 2) // okay { ... }
for (int i = 0; i < 10; i++)
{
    ...
}
for (int i = 0; i < 20; i += 2) // okay
{
    ...
}
```

### 编写 do 语句

while 和 for 语句都在循环开始时测试其布尔表达式。这意味着如果表达式在第一次测试时求值为 false，则循环主体不会运行（甚至一次都不会运行）。do 语句不同：其布尔表达式在每次迭代后求值，因此主体至少执行一次。

do 语句的语法如下（不要忘记最后的分号）：

```
do
    statement
while (booleanExpression);
```

如果循环主体包含多条语句，则必须使用语句块。（如果不这样做，编译器将报告语法错误）。以下是使用 do 语句编写的示例版本，这次将 0 到 9 的值写入控制台：

```
int i = 0;
do
{
    Console.WriteLine(i);
    i++;
}
while (i < 10);
```

### break 和 continue 语句

在第 4 章中，你学习了如何使用 break 语句跳出 switch 语句。你也可以使用 break 语句跳出迭代语句的主体。当你跳出循环时，循环会立即退出，执行继续在循环后的第一条语句处进行。循环的更新部分和继续条件都不会重新运行。

相比之下，continue 语句会导致程序立即执行循环的下一次迭代（在重新求值布尔表达式之后）。以下是另一个版本，这次使用 break 和 continue 语句将 0 到 9 的值写入控制台：

```
int i = 0;
while (true)
{
    Console.WriteLine(i);
    i++;
    if (i < 10)
        continue;
    else
        break;
}
```

这段代码非常糟糕。许多编程指南建议谨慎使用 continue 或根本不使用，因为它通常与难以理解的代码相关联。continue 的行为也相当微妙。例如，如果你在 for 语句内部执行 continue 语句，更新部分会在执行循环的下一次迭代之前运行。

在以下练习中，你将编写一个 do 语句，将正十进制整数转换为其八进制表示法的字符串形式。该程序基于以下算法，该算法遵循一项著名的数学过程：

将十进制数存储在变量 dec 中
执行以下操作
    将 dec 除以 8 并存储余数
    将 dec 设置为上一步的商
当 dec 不等于零时
按逆序组合每次计算中存储的余数值

例如，假设你想将十进制数 999 转换为八进制。你执行以下步骤：

- 1. 999 除以 8。商是 124，余数是 7。
- 2. 124 除以 8。商是 15，余数是 4。
- 3. 15 除以 8。商是 1，余数是 7。
- 4. 1 除以 8。商是 0，余数是 1。
- 5. 按逆序组合每个步骤中计算出的余数值。结果是 1747。这是十进制值 999 的八进制表示。

### 编写 do 语句

- 1. 使用 Visual Studio 2022，打开 DoStatement 解决方案，该解决方案位于你的文档文件夹中的 \Microsoft Press\VCBS\Chapter 5\DoStatement 文件夹中。
- 2. 在设计视图窗口中显示 MainPage.xaml 窗体。

该窗体包含一个名为 number 的框，你可以在其中输入十进制数。当你选择“显示步骤”按钮时，将生成输入数字的八进制表示。右侧名为 steps 的框显示计算每个阶段的结果。

![](img/9e8943a8ec32fe260d556824a524bdf0_175_0.png)





- 3. 在显示 MainPage.xaml.cs 文件的“代码和文本编辑器”窗口中，将光标移动到 showStepsClick 方法的第一条语句：

此方法在用户在窗体上选择“显示步骤”按钮时运行。目前，该方法为空。

- 4. 将以下加粗的语句添加到 showStepsClick 方法中：

```
private void showStepsClick(object sender, RoutedEventArgs e)
{
    int amount = int.Parse(number.Text);
    steps.Text = "";
    string current = "";
}
```

第一条语句使用 int 类型的 Parse 方法，将数字框 Text 属性中的字符串值转换为 int，并将其存储在名为 amount 的局部变量中。

第二条语句通过将其 Text 属性设置为空字符串，清除下方框中显示的文本。

第三条语句声明一个名为 current 的字符串变量，并将其初始化为空字符串。你将使用此字符串来存储用于将十进制数转换为其八进制表示的循环中每次迭代生成的数字。

- 5. 将以下 do 语句（显示为粗体）添加到 showStepsClick 方法中：

```
private void showStepsClick(object sender, RoutedEventArgs e)
{
    int amount = int.Parse(number.Text);
    steps.Text = "";
    string current = "";

    do
    {
        int nextDigit = amount % 8;
        amount /= 8;
        int digitCode = '0' + nextDigit;
        char digit = Convert.ToChar(digitCode);
        current = digit + current;
        steps.Text += current + "\n";
    }
    while (amount != 0);
}
```

此处使用的算法反复执行整数运算，将 amount 变量除以 8 并确定余数。每次连续除法后的余数构成正在构建的字符串中的下一位数字。最终，当 amount 减少到 0 时，循环结束。

请注意，循环体必须至少运行一次。这种行为正是所需要的，因为即使是数字 0 也有一个八进制数字。

更仔细地查看代码；你会发现 do 循环执行的第一条语句是：

```
int nextDigit = amount % 8;
```

此语句声明一个名为 `nextDigit` 的 `int` 变量，并将其初始化为将 `amount` 中的值除以 8 后的余数。这将是 0 到 7 之间的一个数字。

do 循环中的下一条语句是：

```
amount /= 8;
```

这是一个复合赋值语句，等同于编写 `amount = amount / 8;`。如果 `amount` 的值为 999，则此语句运行后 `amount` 的值为 124。

下一条语句是：

```
int digitCode = '0' + nextDigit;
```

此语句需要稍作解释。字符根据操作系统使用的字符集具有一个唯一代码。在 Windows 操作系统常用的字符集中，字符 '0' 的代码具有整数值 48。字符 '1' 的代码是 49，字符 '2' 的代码是 50，依此类推，直到字符 '9' 的代码，其整数值为 57。

使用 `C#` 时，可以将字符视为整数并对其进行算术运算，但这样做时，`C#` 使用字符的代码作为值。因此，表达式 `'0' + nextDigit` 实际上会产生 48 到 55 之间的值（请记住 `nextDigit` 将在 0 到 7 之间），对应于等效八进制数字的代码。

do 循环中的第四条语句是：

```
char digit = Convert.ToChar(digitCode);
```

此语句声明一个名为 `digit` 的 `char` 变量，并将其初始化为 `Convert.ToChar(digitCode)` 方法调用的结果。`Convert.ToChar` 方法接受一个持有字符代码的整数，并返回相应的字符。例如，如果 `digitCode` 的值为 54，则 `Convert.ToChar(digitCode)` 返回字符 '6'。

总结一下，do 循环中的前四条语句已确定表示用户输入的数字对应的最低有效位（最右侧）八进制数字的字符。下一项任务是将此数字前置到要输出的字符串中，如下所示：

```
current = digit + current;
```

do 循环中的下一条语句是：

```
steps.Text += current + "\n";
```

此语句将包含迄今为止为数字的八进制表示生成的数字的字符串添加到 `Steps` 框中。它还追加一个换行符，以便转换的每个阶段在框中显示在单独的行上。

最后，对循环末尾 `while` 子句中的条件进行求值：

```
while (amount != 0);
```

因为 `amount` 的值尚未为 0，所以循环执行另一次迭代。

在本章的最后一个练习中，你将使用 Visual Studio 2022 调试器逐语句执行前面的 do 语句，以帮助你了解其工作原理。

### 逐语句执行 do 语句

- 1. 在显示 MainPage.xaml.cs 文件的“代码和文本编辑器”窗口中，将光标移动到 showStepsClick 方法的第一条语句：
  `int amount = int.Parse(number.Text);`

- 2. 在第一条语句的任意位置右键单击，然后选择“运行到光标”。

- 3. 当窗体出现时，在左侧的“数字”框中键入 999，然后选择“显示步骤”。程序将停止，你将进入 Visual Studio 2022 调试模式。代码和文本编辑器窗口左边距中的黄色箭头和代码上的黄色高亮显示指示当前语句。

- 4. 在代码和文本编辑器窗口下方的窗口中，选择“局部变量”选项卡，如以下图像中突出显示所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_178_0.png)

“局部变量”窗口显示当前方法中局部变量的名称、值和类型，包括 amount 局部变量。请注意，amount 的当前值为 0。

- 5. 如果调试工具栏不可见，请将其显示。（在“视图”菜单上，指向“工具栏”，然后选择“调试”。）

注意：调试工具栏上的命令也可在菜单栏上显示的“调试”菜单中找到。

- 6. 在调试工具栏上，选择“逐语句进入”按钮。

```
int amount = int.Parse(number.Text);
```

“局部变量”窗口中 amount 的值变为 999，黄色箭头移动到下一条语句。

- 7. 再次选择“逐语句进入”。

```
steps.Text = "";
```

此语句不影响“局部变量”窗口，因为 steps 是窗体上的控件，而不是局部变量。黄色箭头移动到下一条语句。

- 8. 选择“逐语句进入”。

```
string current = "";
```

黄色箭头移动到 do 循环开始处的左花括号。do 循环包含三个局部变量：nextDigit、digitCode 和 digit。请注意，这些局部变量现在出现在“局部变量”窗口中。这三个变量的值最初均设置为 0。

- 9. 选择“逐语句进入”。

黄色箭头移动到 do 循环内的第一条语句。

- 10. 选择“逐语句进入”。

```
int nextDigit = amount % 8;
```

“局部变量”窗口中 nextDigit 的值变为 7。这是 999 除以 8 后的余数。

- 11. 选择“逐语句进入”。

```
amount /= 8;
```

“局部变量”窗口中 amount 的值变为 124。

- 12. 选择“逐语句进入”。

```
int digitCode = '0' + nextDigit;
```

“局部变量”窗口中 digitCode 的值变为 55。这是字符 '7' 的字符代码（48 + 7）。

- 13. 选择“逐语句进入”。

```
char digit = Convert.ToChar(digitCode);
```

“局部变量”窗口中 digit 的值变为 '7’。该窗口同时使用基础数值（在此例中为 55）和字符表示形式（'7'）来显示 char 值。

请注意，在“局部变量”窗口中，current 变量的值仍为 ""。

- 14. 选择“逐语句进入”。

```
current = current + digit;
```

“局部变量”窗口中 current 的值变为 '7'。

- 15. 选择“逐语句进入”。

```
steps.Text += current + "\n";
```

此语句在“步骤”框中显示文本 7，后跟一个换行符，以便后续输出在框中显示在下一行。（窗体目前隐藏在 Visual Studio 后面，因此你无法看到它。）光标移动到 do 循环末尾的右花括号。

- 16. 选择“逐语句进入”。

黄色箭头移动到 while 语句，以求值 do 循环是否已完成或是否应继续执行另一次迭代。

- 17. 选择“逐语句进入”。

```
while (amount != 0);
```

amount 的值为 124，表达式 124 != 0 求值为 true，因此 do 循环执行另一次迭代。黄色箭头跳回 do 循环开始处的左花括号。





#### 18. 选择“逐语句进入”。

黄色箭头再次移动到 do 循环内的第一条语句。

#### 19. 反复选择“逐语句进入”以逐个执行 do 循环的接下来三次迭代，并观察“局部变量”窗口中变量值的变化。

#### 20. 在循环的第四次迭代结束时，amount 的值为 0，current 的值为“1747”。黄色箭头位于 do 循环末尾的 while 条件上：

```
while (amount == 0);
```

由于 amount 的值现在为 0，表达式 amount != 0 的计算结果为 false，do 循环终止。

#### 21. 选择“逐语句进入”。

调试器计算 while 语句。

如预期，do 循环结束，黄色箭头移动到 showStepsCtrl 单击方法末尾的右花括号处。

#### 22. 在“调试”菜单上，选择“继续”。

窗体出现，显示用于创建 999 的八进制表示的四个步骤：7、47、747 和 1747。

![](img/9e8943a8ec32fe260d556824a524bdf0_181_0.png)

#### 23. 返回到 Visual Studio 2022。在“调试”菜单上，选择“停止调试”。

### 摘要

在本章中，你学习了如何使用复合赋值运算符来更新数值变量并将一个字符串追加到另一个字符串。你了解了如何使用 while、for 和 do 语句在某个布尔条件为真时重复执行代码。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行，并转到第 6 章，“管理错误和异常”。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果出现“保存”对话框，请选择“是”并保存项目。

### 快速参考

| 要 | 执行以下操作 |
| :--- | :--- |
| 将一个数值添加到变量 | 使用复合加法运算符。例如：<br>variable += amount; |
| 从变量中减去一个数值 | 使用复合减法运算符。例如：<br>variable -= amount; |
| 在条件为真时运行一条或多条语句零次或多次 | 使用 while 语句。例如：<br>int i = 0; while (i < 10)<br>{<br>    Console.WriteLine(i);<br>    i++;<br>}<br>或者，使用 for 语句。例如：<br>for (int i = 0; i < 10; i++)<br>{<br>    Console.WriteLine(i);<br>} |
| 重复执行语句一条或多次 | 使用 do 语句。例如：<br>int i = 0;<br>do<br>{<br>    Console.WriteLine(i);<br>    i++;<br>}<br>while (i < 10); |

## 管理错误和异常

完成本章后，你将能够：

- 使用 try、catch 和 finally 语句处理异常。
- 使用 checked 和 unchecked 关键字控制整数溢出。
- 使用 throw 关键字从自己的方法中引发异常。
- 使用 finally 块确保代码始终运行，即使在发生异常后也是如此。

你现在已经了解了执行常见任务所需的核心 C# 语句，例如编写方法、声明变量、使用运算符创建值、编写 if 和 switch 语句以有选择地运行代码，以及编写 while、for 和 do 语句以重复运行代码。但是，之前的章节没有考虑事情可能出错的可能性（或概率）。

生活中的事实是，坏事有时会发生。轮胎会被扎瘪，电池会耗尽，螺丝刀从不在你放下的地方，而你的应用程序的用户行为也难以预测。在计算机世界中，硬盘会损坏，与你的程序运行在同一台计算机上的其他应用程序会失控并耗尽所有可用内存，无线网络连接会在最尴尬的时刻消失。即使是附近的雷击等自然现象，如果导致停电或网络故障，也可能产生影响。程序运行时几乎在任何阶段都可能发生错误，而且许多错误可能并非你的应用程序的责任。那么，你如何检测它们并尝试恢复呢？

多年来，已经发展出几种机制。旧系统（如 UNIX）采用的典型方法是安排操作系统在方法失败时设置一个特殊的全局变量。然后，在每次调用方法后，你检查全局变量以查看方法是否成功。C# 和大多数其他现代面向对象语言不以这种方式处理错误；这太痛苦了。相反，它们使用异常。如果你想编写健壮的 C# 程序，你需要了解异常。

在第一部分的最后一章中，你将学习 C# 如何使用异常来指示发生了错误，以及如何使用 try、catch 和 finally 语句来捕获和处理这些异常所代表的错误。到本章结束时，你将对 C# 的所有基本元素有扎实的基础，并将在第二部分在此基础上继续构建。

### 尝试代码和捕获异常

很难确保一段代码始终按预期工作。失败可能由于多种原因发生，其中许多原因作为程序员超出了你的控制范围。你编写的任何应用程序都必须能够检测失败并优雅地处理它们，要么采取适当的纠正措施，要么，如果不可能，以最清晰的方式向用户报告失败的原因。

错误可能随时发生。使用传统技术在每条语句周围手动添加错误检测代码既笨拙又耗时，并且本身也容易出错。如果每条语句都需要扭曲的错误处理逻辑来管理每个阶段可能发生的每个可能错误，你也可能会忽略应用程序的主流程。

幸运的是，C# 使得使用异常和异常处理程序将错误处理代码与实现程序主要逻辑的代码分开变得容易。要编写异常感知程序，你需要做两件事：

- 将代码编写在 try 块中（try 是 C# 关键字）。当代码运行时，它会尝试执行 try 块中的所有语句，如果没有任何语句生成异常，它们都会一个接一个地运行到完成。但是，如果发生错误条件，执行会跳出 try 块并进入另一段旨在捕获和处理异常的代码：catch 处理程序。

- 在 try 块后立即编写一个或多个 catch 处理程序（catch 是另一个 C# 关键字）来处理任何可能的错误条件。catch 处理程序旨在捕获和处理特定类型的异常。你可以在 try 块后拥有多个 catch 处理程序，每个都旨在捕获和处理特定异常。这使你能够为 try 块中可能出现的不同错误提供不同的处理程序。如果 try 块中的任何语句导致错误，运行时会引发异常。然后，运行时会检查 try 块后的 catch 处理程序，并将控制权直接转移到第一个匹配的处理程序。

下面是一个 try 块的示例，该块包含尝试将用户在窗体上的一些框中输入的字符串转换为整数值的代码。然后，代码调用一个方法来计算一个值，并将结果写入另一个框。将字符串转换为整数要求字符串包含一组有效的数字，而不是任意字符序列。如果字符串包含无效字符，int.Parse 方法会引发 FormatException，执行将转移到相应的 catch 处理程序。当 catch 处理程序完成后，程序将继续执行处理程序之后的第一条语句。（如果没有处理程序与异常对应，则该异常被认为是未处理的；这种情况将在稍后描述。）

```
try
{
    int leftHandSide = int.Parse(lhsOperand.Text);
    int rightHandSide = int.Parse(rhsOperand.Text);
    int answer = doCalculate(leftHandSide, rightHandSide);
    result.Text = answer.ToString();
}
catch (FormatException fEx)
{
    // Handle the exception
    ...
}
```

catch 处理程序采用类似于方法参数的语法来指定要捕获的异常。在前面的示例中，当引发 FormatException 时，fEx 变量将填充包含异常详细信息的对象。

FormatException 类型具有多个属性，你可以检查这些属性以确定异常的确切原因。其中许多属性对所有异常都是通用的。例如，Message 属性包含导致异常的错误的文本描述。你可以在处理异常时使用此信息，也许将详细信息记录到日志文件中，或向用户显示有意义的消息，然后要求用户重试。

### 未处理的异常

如果 try 块引发异常且没有相应的 catch 处理程序，会发生什么？在前面的示例中，lhsOperand 框可能包含有效整数的字符串表示形式，但它表示的整数超出了 C# 支持的有效整数范围（例如，“2147483648”）。在这种情况下，int.Parse 语句会引发 OverflowException，而 FormatException catch 处理程序不会捕获它。如果发生这种情况且 try 块是方法的一部分，则该方法会立即退出，执行返回到调用方法。如果调用方法使用 try 块，运行时会尝试查找并执行此 try 块的匹配 catch 处理程序。如果调用方法不使用 try 块或没有匹配的 catch 处理程序，则调用方法会立即退出，执行返回到其调用方，在此处重复该过程。如果最终找到匹配的 catch 处理程序，则该处理程序将运行，执行将继续在捕获方法中 catch 处理程序之后的第一条语句。

> **重要** 在捕获异常后，执行将继续在包含捕获异常的 catch 块的方法中。如果异常发生在包含 catch 处理程序的方法以外的方法中，控制权不会返回到导致异常的方法。

如果在通过调用方法列表逐级回溯后，运行时无法找到匹配的 catch 处理程序，程序将因未处理的异常而终止。

你可以轻松检查应用程序生成的异常。如果你在 Microsoft Visual Studio 2022 的调试模式下运行应用程序（即，在“调试”菜单上，你选择了“开始调试”来运行应用程序）并且发生异常，将出现类似于此处所示的对话框，应用程序将暂停，帮助你确定异常的原因。





![](img/9e8943a8ec32fe260d556824a524bdf0_186_0.png)

The application stops at the statement that caused the exception and drops you into the debugger. There you can examine the values of variables, change the values of variables, and step through your code from the point at which the exception occurred by using the Debug toolbar and the various debug windows.

### Using multiple catch handlers

The previous discussion highlighted how different errors throw different kinds of exceptions to represent different kinds of failures. To cope with these situations, you can supply multiple catch handlers, one after the other, such as in the following:

```
try
{
    int leftHandSide = int.Parse(lhsOperand.Text);
    int rightHandSide = int.Parse(rhsOperand.Text);
    int answer = doCalculation(leftHandSide, rightHandSide);
    result.Text = answer.ToString();
}
catch (FormatException fEx)
{
    //...
}
catch (OverflowException oEx)
{
    //...
}
```

If the code in the try block throws a FormatException exception, the statements in the catch block for the FormatException exception run. If the code throws an OverflowException exception, the catch block for the OverflowException exception runs.

> Note If the code in the FormatException catch block generates an OverflowException exception, it does not cause the adjacent OverflowException catch block to run. Instead, the exception propagates to the method that invoked this code, as described earlier in this section.

### Catching multiple exceptions

The exception-catching mechanism provided by C# and .NET is quite comprehensive. The .NET libraries define many types of exceptions, and any programs you write can throw most of them.

It's highly unlikely that you'll want to write catch handlers for every possible exception that your code can throw. Remember, your application must be able to handle exceptions that you never even considered when you wrote it! So, how do you ensure that your programs catch and handle all possible exceptions?

The answer to this question lies in the way the different exceptions are related to one another. Exceptions are organized in families called inheritance hierarchies. (You'll learn about inheritance in Chapter 12, “Working with inheritance.”) FormatException and OverflowException both belong to a family called SystemException, as do a number of other exceptions. SystemException is itself a member of a wider family simply called Exception, and this is the great-granddaddy of all exceptions. If you catch Exception, the handler traps every possible exception that can occur.

> Note The Exception family includes a wide variety of exceptions, many of which are intended for use by various parts of .NET. Some of these exceptions are somewhat esoteric, but it's still useful to understand how to catch them.

The next example shows how to catch all possible exceptions:

```
try
{
    int leftHandSide = int.Parse(lhsOperand.Text);
    int rightHandSide = int.Parse(rhsOperand.Text);
    int answer = doCalculation(leftHandSide, rightHandSide);
    result.Text = answer.ToString();
}
catch (Exception ex) // this is a general catch handler
{
    //...
}
```

> Note If you want to catch Exception, you can actually omit its name from the catch handler because it is the default exception:

```
catch
 {
 // ...
}
```

However, this is not recommended. The exception object passed to the catch handler can contain useful information concerning the exception, which is not easily accessible when using this version of the catch construct.

There's one final question you should be asking at this point: What happens if the same exception matches multiple catch handlers at the end of a try block? For example, if you catch FormatException and Exception in two different handlers, which one will run? (Or will both execute?)

When an exception occurs, the runtime uses the first handler it finds that matches the exception, and the others are ignored. So, if you place a handler for Exception before a handler for FormatException, the FormatException handler will never run. Therefore, you should place more specific catch handlers above a general catch handler after a try block. If none of the specific catch handlers matches the exception, the general catch handler will run.

### Filtering exceptions

You can filter the exceptions that are matched against catch handlers to ensure that a catch handler is triggered only when additional conditions are met. These conditions take the form of a Boolean expression prefixed by the when keyword. The following example illustrates the syntax:

```
bool catchErrors = ...;
try
{
 ...
}
catch (Exception ex) when (catchErrors == true)
{
 // Handle exceptions only if the catchErrors variable is true
}
```

This example catches all exceptions (the Exception type) depending on the value of the catchErrors Boolean variable. If this variable is false, then no exception handling occurs, and the default exception handling mechanism for the application is used. If catchErrors is true, then the code in the catch block runs to handle the exception.

In the following exercises, you'll see what happens when an application throws an unhandled exception, and then you'll write a try block to catch and handle an exception.

### To observe how the application reports unhandled exceptions

- 1. Start Visual Studio 2022, if it is not already running.

- 2. Open the MathOperators solution, which is located in the \\Microsoft Press\\VCSBS\\ Chapter 6\\MathOperators folder in your Documents folder.

This is a version of the program from Chapter 2, “Working with variables, operators, and expressions,” that demonstrates the different arithmetic operators.

- 3. On the Debug menu, select Start Without Debugging.

> Note For this exercise, ensure that you actually run the application without debugging.

The form appears. You will now enter some text in the Left Operand box that will cause an exception. This operation will demonstrate the lack of robustness in this current version of the program.

- 4. In the Left Operand box, type John, and in the Right Operand box, type 2.

- 5. Select the + Addition button, and then select Calculate.

This input triggers Windows default exception handling. The application simply terminates, and you are returned to the desktop without any explanation of what went wrong!

Now that you have seen how the application behaves when an unhandled exception occurs, the next step is to make the application more robust by handling invalid input and preventing unhandled exceptions from arising.

### To write a try/catch statement block

- 1. Return to Visual Studio 2022.

- 2. On the Debug menu, select Start Debugging.

> Note This time, make sure you run the application in debug mode.

- 3. When the form appears, in the Left Operand box, type John, and in the Right Operand box, type 2.

- 4. Select the + Addition button, and then select Calculate.

This input should cause the same exception that occurred in the previous exercise, except now you're running in debug mode, so Visual Studio traps the exception and reports it.

Visual Studio displays your code and highlights the statement that caused the exception. It also displays a dialog that describes the exception, which in this case is “Input string was not in a correct format.”

![](img/9e8943a8ec32fe260d556824a524bdf0_190_0.png)

You can see that a FormatException was thrown by the call to int.Parse inside the addValues method. The problem is that this method is unable to parse the text John into a valid number.

- 5. In the Exception dialog, select View Details.

The QuickWatch dialog opens, in which you can view more details about the exception.

![](img/9e8943a8ec32fe260d556824a524bdf0_191_0.png)

> Tip Some exceptions are the result of other exceptions raised earlier. The exception reported by Visual Studio is just the final exception in this chain, but it’s usually the earlier exceptions that highlight the real cause of the problem. You can drill into these earlier exceptions by expanding the InnerException property in the View Detail dialog. Inner exceptions might have further inner exceptions, so you should keep digging down until you find an exception with the InnerException property set to null (as shown in the previous image). At this point, you have reached the initial exception, and this exception typically highlights the problem that you need to address.

- 6. Select Close in the QuickWatch dialog.

- 7. In Visual Studio, on the Debug menu, select Stop Debugging.

- 8. Display the code for the file MainPage.xaml.cs in the Code and Text Editor window, and locate the addValues method.





- 9. 在此方法内的语句周围添加一个 try 块（包括花括号），并为 FormatException 异常添加一个 catch 处理程序，如下面的粗体所示：

```
try
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;

    outcome = lhs + rhs;
    expression.Text = $"{lhs} + {rhs}";
    result.Text = outcome.ToString();
}
catch (FormatException fEx)
{
    result.Text = fEx.Message;
}
```

现在，如果发生 FormatException 异常，catch 处理程序会在窗体底部的 Result 框中显示异常的 Message 属性所持有的文本。

- 10. 在“调试”菜单上，选择“开始调试”。

- 11. 当窗体出现时，在“左操作数”框中键入 John，在“右操作数”框中键入 2。

- 12. 选择“+ 加法”按钮，然后选择“计算”。

catch 处理程序成功捕获了 FormatException，并将消息“输入字符串的格式不正确”写入到 Result 框中。应用程序现在更加健壮了。

![](img/9e8943a8ec32fe260d556824a524bdf0_192_0.png)

- 13. 在“左操作数”框中，将 John 替换为数字 10。在“右操作数”框中，键入 Sharp。然后选择“计算”。

try 块围绕解析两个框的语句，因此同一个异常处理程序处理两个框中的用户输入错误。

- 14. 在“右操作数”框中，将 Sharp 替换为 20，选择“+ 加法”按钮，然后选择“计算”。

应用程序现在按预期工作，并在 Result 框中显示值 30。

- 15. 在“左操作数”框中，将 10 替换为 John，选择“– 减法”按钮，然后选择“计算”。

Visual Studio 进入调试器，并再次报告 FormatException 异常。这次，错误发生在 subtractValues 方法中，该方法不包含必要的 try/catch 处理。您将很快修复此问题。

- 16. 在“调试”菜单上，选择“停止调试”。

### 传播异常

向 addValues 方法添加 try/catch 块使该方法更加健壮，但您需要将相同的异常处理应用到其他方法：subtractValues、multiplyValues、divideValues 和 remainderValues。这些异常处理程序的代码可能非常相似，导致您在每个方法中编写相同的代码。

当用户选择“计算”按钮时，这些方法中的每一个都由 calculateClick 方法调用。因此，为了避免异常处理代码的重复，将其移动到 calculateClick 方法是合理的。如果在 subtractValues、multiplyValues、divideValues 或 remainderValues 方法中发生 FormatException，它将被传播回 calculateClick 方法进行处理，如本章前面“未处理的异常”部分中所述。

#### 将异常传播回调用方法

- 1. 在“代码和文本编辑器”窗口中显示文件 MainPage.xaml.cs 的代码，并找到 addValues 方法。

- 2. 从 addValues 方法中删除 try 块和 catch 处理程序，并将其恢复到原始状态，如下面的代码所示：

```
private void addValues()
{
    int leftHandSide = int.Parse(lhsOperand.Text);
    int rightHandSide = int.Parse(rhsOperand.Text);
    int outcome = 0;

    outcome = lhs + rhs;
    expression.Text = lhsOperand.Text + " + " + rhsOperand.Text;
    result.Text = outcome.ToString();
}
```

- 3. 找到 calculateClick 方法。向此方法添加下面示例中以粗体显示的 try 块和 catch 处理程序：

```
private void calculateClick(object sender, RoutedEventArgs e)
{
    try
    {
        if ((bool)addition.IsChecked)
        {
            addValues();
        }
        else if ((bool)subtraction.IsChecked)
        {
            subtractValues();
        }
        else if ((bool)multiplication.IsChecked)
        {
            multiplyValues();
        }
        else if ((bool)division.IsChecked)
        {
            divideValues();
        }
        else if ((bool)remainder.IsChecked)
        {
            remainderValues();
        }
    }
    catch (FormatException fEx)
    {
        result.Text = fEx.Message;
    }
}
```

- 4. 在“调试”菜单上，选择“开始调试”。

- 5. 当窗体出现时，在“左操作数”框中键入 John，在“右操作数”框中键入 2。

- 6. 选择“+ 加法”按钮，然后选择“计算”。

与之前一样，catch 处理程序成功捕获了 FormatException，并将消息“输入字符串的格式不正确”写入到 Result 框中。但是，尽管异常是在 addValues 方法中抛出的，但处理程序是在 calculateClick 方法中捕获的。

- 7. 选择“– 减法”按钮，然后选择“计算”。

这次，subtractValues 方法导致异常，但它被传播回 calculateClick 方法，并以与之前相同的方式进行处理。

- 8. 选择“* 乘法”、“/ 除法”和“% 余数”按钮，并验证 FormatException 异常是否被正确捕获和处理。

- 9. 返回 Visual Studio 并停止调试。

注意 是否在方法中显式捕获未处理的异常取决于您正在构建的应用程序的性质。在某些情况下，将异常捕获得尽可能靠近其发生点是有意义的。在其他情况下，让异常传播回调用抛出异常的例程的方法并在该处处理错误更有用。

### 使用 checked 和 unchecked 整数算术

第 2 章讨论了如何在 int 和 double 等原始数据类型上使用 + 和 * 等二元算术运算符。您还应该记得，原始数据类型具有固定大小。例如，C# int 是 32 位。因为 int 具有固定大小，所以您确切知道它可以容纳的值范围：–2147483648 到 2147483647。

提示 如果要在代码中引用 int 的最小值或最大值，可以使用 int.MinValue 或 int.MaxValue 属性。

int 类型的固定大小会产生一个问题。例如，如果将 1 加到当前值为 2147483647 的 int 上，会发生什么？答案取决于应用程序的编译方式。默认情况下，C# 编译器生成允许计算静默溢出的代码，您会得到错误的答案。（实际上，计算会绕回到最大负整数值，生成的结果是 –2147483648。）这种行为的原因是性能：整数算术是几乎每个程序中的常见操作，为每个整数表达式添加溢出检查的开销可能导致性能非常差。在大多数情况下，风险是可以接受的，因为您知道（或希望！）您的 int 值不会达到其限制。如果您不喜欢这种方法，可以打开溢出检查。

提示 您可以通过设置项目属性在 Visual Studio 2022 中打开和关闭溢出检查。在“解决方案资源管理器”中，选择 YourProject（其中 YourProject 是项目的实际名称）。在“项目”菜单上，选择 YourProject 属性。在“项目属性”对话框中，选择“生成”选项卡。在页面右下角选择“高级”按钮。最后，在“高级生成设置”对话框中，选择或清除“检查算术上溢/下溢”复选框。

无论您如何编译应用程序，都可以使用 checked 和 unchecked 关键字在应用程序中您认为需要（或不需要）的部分打开和关闭整数算术溢出检查。这些关键字会替代为项目指定的编译器选项。

### 编写 checked 语句

checked 语句是由 checked 关键字前置的块。如果 checked 语句中的整数计算溢出，则块中的所有整数算术始终会引发 OverflowException，如本示例所示：

```
int number = int.MaxValue;
checked
{
    int willThrow = number++;
    Console.WriteLine("This will not be reached");
}
```

> **重要** 只有 checked 块内直接进行的整数算术才受溢出检查约束。例如，如果 checked 语句之一是方法调用，则检查不适用于在被调用方法中运行的代码。

您也可以使用 unchecked 关键字创建 unchecked 块语句。unchecked 块中的所有整数算术都不检查且永远不会引发 OverflowException。例如：

```
int number = int.MaxValue;
unchecked
{
    int wontThrow = number++;
    Console.WriteLine("This will be reached");
}
```

### 编写 checked 表达式

您也可以使用 checked 和 unchecked 关键字来控制整数表达式的溢出检查，只需在单个带括号的表达式前加上 checked 或 unchecked 关键字即可，如下面的示例所示：

```
int wontThrow = unchecked(int.MaxValue + 1);
int willThrow = checked(int.MaxValue + 1);
```

复合运算符（如 += 和 -=）以及递增（++）和递减（--）运算符是算术运算符，可以使用 checked 和 unchecked 关键字进行控制。请记住，x += y 与 x = x + y 相同。

> **重要** 您不能使用 checked 和 unchecked 关键字来控制浮点（非整数）算术。checked 和 unchecked 关键字仅适用于使用 int 和 long 等数据类型的整数算术。浮点算术永远不会引发 OverflowException 异常——即使除以 0.0 也是如此。（请记住，从第 2 章可知，.NET 有一种用于无穷大的特殊浮点表示。）

在以下练习中，您将了解如何在使用 Visual Studio 2022 时执行 checked 算术。





### 使用检查表达式

- 1. 返回到 Visual Studio 2022。

- 2. 在“调试”菜单上，选择“开始调试”。

你现在将尝试相乘两个大值。

- 3. 在“左操作数”框中，键入 9876543。在“右操作数”框中，键入 9876543。

- 4. 选择 * 乘法 按钮，然后选择“计算”。

值 –1955595903 出现在窗体的“结果”框中。这是一个负值，不可能是正确的。这个值是乘法运算的结果，该运算静默溢出了 int 类型的 32 位限制。

- 5. 返回到 Visual Studio 并停止调试。

- 6. 在显示 MainPage.xaml.cs 的“代码和文本编辑器”窗口中，找到 multiplyValues 方法，它应该如下所示：

```
private void multiplyValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;

    outcome = lhs * rhs;
    expression.Text = $" {lhs} * {rhs}";
    result.Text = outcome.ToString();
}
```

语句 outcome = lhs * rhs; 包含正在静默溢出的乘法运算。

- 7. 编辑此语句，使计算值被检查，如下所示：

```
outcome = checked(lhs * rhs);
```

现在已对乘法进行检查，它将引发 OverflowException，而不是静默返回错误答案。

- 8. 在“调试”菜单上，选择“开始调试”。

- 9. 在“左操作数”框中，键入 9876543。在“右操作数”框中，键入 9876543。

- 10. 选择 * 乘法 按钮，然后选择“计算”。

这次，Visual Studio 将进入调试器并报告乘法导致了 OverflowException 异常。你必须添加一个处理程序来捕获此异常，并以比仅仅出错更优雅的方式处理它。

- 11. 在“调试”菜单上，选择“停止调试”。

- 12. 在显示 MainPage.xaml.cs 文件的“代码和文本编辑器”窗口中，找到 calculateClick 方法。

- 13. 将以下 catch 处理程序（以粗体显示）立即添加到此方法中现有的 FormatException catch 处理程序之后：

```
private void calculateClick(object sender, RoutedEventArgs e)
{
    try
    {
        ...
    }
    catch (FormatException fEx)
    {
        result.Text = fEx.Message;
    }
    catch (OverflowException oEx)
    {
        result.Text = oEx.Message;
    }
}
```

此 catch 处理程序的逻辑与 FormatException catch 处理程序的逻辑相同。但是，将这些处理程序保持分开而不是简单地编写一个通用的 Exception catch 处理程序仍然是有价值的；在将来，你可能决定以不同的方式处理这些异常。

- 14. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。

- 15. 在“左操作数”框中，键入 9876543。在“右操作数”框中，键入 9876543。

- 16. 选择 * 乘法 按钮，然后选择“计算”。

第二个 catch 处理程序成功捕获了 OverflowException，并在“结果”框中显示消息“算术运算导致溢出”。

- 17. 返回到 Visual Studio 并停止调试。

### 异常处理和 Visual Studio 调试器

默认情况下，Visual Studio 调试器仅停止正在调试的应用程序并报告未处理的异常。但是，有时调试异常处理程序本身很有用。在这种情况下，你需要能够在应用程序抛出异常（在捕获之前）跟踪异常。你可以轻松做到这一点：

- 1. 在“调试”菜单上，选择“窗口”，然后选择“异常设置”。“异常设置”窗格将出现在“代码和文本编辑器”窗口下方。

![](img/9e8943a8ec32fe260d556824a524bdf0_199_0.png)

- 2. 在“异常设置”窗格中，展开“公共语言运行时异常”，向下滚动，然后选择 System.OverflowException。

![](img/9e8943a8ec32fe260d556824a524bdf0_199_1.png)

现在，当发生 OverflowException 之类的异常时，Visual Studio 将进入调试器，你可以使用调试工具栏上的“逐语句”按钮进入 catch 处理程序。

### 抛出异常

假设你正在实现一个名为 monthName 的方法，它接受一个 int 参数并返回相应月份的名称。例如，monthName(1) 返回 "January"，monthName(2) 返回 "February"，依此类推。问题是，如果整数参数小于 1 或大于 12，该方法应该返回什么？最好的答案是该方法根本不应该返回任何东西。相反，它应该抛出一个异常。

.NET 类库包含许多专门为这种情况设计的异常类。大多数情况下，你会发现其中一个类描述了你的异常条件。如果没有，你可以轻松创建自己的异常类，但在这样做之前，你需要多了解一些 C# 语言知识。

在这种情况下，现有的 .NET ArgumentOutOfRangeException 类非常合适。你可以使用 throw 语句抛出异常。以下示例使用了此技术。monthName 方法使用 switch 表达式将月份数字转换为月份名称：

```
public string monthName(int month) => month switch {
    1 => "January",
    2 => "February",
    ..
    12 => "December",
    _ => throw new ArgumentOutOfRangeException("Bad month")
};
```

throw 语句需要一个要抛出的异常对象。此对象包含异常的详细信息，包括任何错误消息。此示例使用一个表达式来创建一个新的 ArgumentOutOfRangeException 对象。该对象使用构造函数初始化为一个字符串，该字符串填充其 Message 属性。构造函数在第 7 章“创建和管理类和对象”中详细介绍。

在以下练习中，你将修改 MathOperators 项目，以便在用户尝试在未为运算符选择选项按钮的情况下执行计算时抛出异常。

![](img/9e8943a8ec32fe260d556824a524bdf0_200_0.png)

> 注意 此练习有些人为，因为任何良好的应用程序设计最初都会选择一个默认选项按钮，但此应用程序旨在说明一个问题。

### 抛出异常

- 1. 返回到 Visual Studio 2022。

- 2. 在“调试”菜单上，选择“开始调试”。

- 3. 在“左操作数”框中，键入 24。在“右操作数”框中，键入 36。然后选择“计算”。

“表达式”和“结果”框中没有任何内容。你没有选择运算符选项这一事实并不立即明显。在“结果”框中写入诊断消息会很有用。

- 4. 返回到 Visual Studio 并停止调试。

- 5. 在显示 MainPage.xaml.cs 的“代码和文本编辑器”窗口中，找到并检查 calculateClick 方法，它当前应该如下所示：

```csharp
private int calculateClick(object sender, RoutedEventArgs e)
{
    try
    {
        if ((bool)addition.IsChecked)
        {
            addValues();
        }
        else if ((bool)subtraction.IsChecked)
        {
            subtractValues();
        }
        else if ((bool)multiplication.IsChecked)
        {
            multiplyValues();
        }
        else if ((bool)division.IsChecked)
        {
            divideValues();
        }
        else if ((bool)remainder.IsChecked)
        {
            remainderValues();
        }
    }
    catch (FormatException fEx)
    {
        result.Text = fEx.Message;
    }
    catch (OverflowException oEx)
    {
        result.Text = oEx.Message;
    }
}
```

addition、subtraction、multiplication、division 和 remainder 字段是窗体上出现的按钮。每个按钮都有一个名为 IsChecked 的属性，指示用户是否已选择它。IsChecked 属性是可空布尔值，如果按钮被选中，则值为 true，否则为 false。（你将在第 8 章“了解值和引用”中了解更多有关可空值的信息。）级联 if 语句逐个检查每个按钮，以找到选中的按钮。（选项按钮是互斥的，因此用户只能选择一个选项按钮。）如果没有按钮被选中，则没有任何 if 语句为 true，也不会调用任何计算方法。

你可以尝试通过向 if–else 级联添加另一个 else 语句来解决问题，以在窗体的“结果”框中写入消息，但更好的解决方案是将错误的检测和信号发送与捕获和处理该错误分开。





### 捕获异常

- 6. 将另一个 else 语句添加到 if–else 语句列表的末尾，并抛出 InvalidOperationException，如以下代码中加粗所示：

```csharp
if ((bool)addition.IsChecked)
{
    addValues();
}
...
else if ((bool)remainder.IsChecked)
{
    remainderValues();
}
else
{
    throw new InvalidOperationException("No operator selected");
}
```

- 7. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。

- 8. 在“左操作数”框中，键入 24。在“右操作数”框中，键入 36。然后选择“计算”。Visual Studio 检测到您的应用程序已抛出 InvalidOperationException，并打开“异常”对话框。您的应用程序已抛出异常，但代码尚未捕获它。

- 9. 在“调试”菜单上，选择“停止调试”。既然您已编写 throw 语句并验证它会抛出异常，现在将编写 catch 处理程序来处理此异常。

- 1. 在显示 MainPage.xaml.cs 的“代码和文本编辑器”窗口中，在 calculateClick 方法中现有的两个 catch 处理程序下方立即添加以下加粗的 catch 处理程序：

```csharp
...
catch (FormatException fEx)
{
    result.Text = fEx.Message;
}
catch (OverflowException oEx)
{
    result.Text = oEx.Message;
}
catch (InvalidOperationException ioEx)
{
    result.Text = ioEx.Message;
}
```

此代码捕获在用户未选择运算符选项按钮时抛出的 InvalidOperationException。

- 2. 在“调试”菜单上，选择“开始调试”。

- 3. 在“左操作数”框中，键入 24。在“右操作数”框中，键入 36。然后选择“计算”。

消息“无运算符已选择”将出现在“结果”框中。

> 注意 如果您的应用程序进入 Visual Studio 调试器，您可能已启用 Visual Studio 在抛出时捕获所有公共语言运行时 (CLR) 异常。如果发生这种情况，在“调试”菜单上，选择“继续”。请记住，在完成此练习后，禁用 Visual Studio 在抛出时捕获 CLR 异常！

- 4. 返回 Visual Studio 并停止调试。

应用程序现在更加健壮了。但是，仍可能出现几个未捕获的异常，这些异常会导致应用程序失败。例如，如果您尝试除以 0，将抛出未处理的 DivideByZeroException 异常。（整数除以 0 确实会抛出异常，而浮点数除以 0 则不会。）解决此问题的一种方法是在 calculateClick 方法中编写越来越多的 catch 处理程序。另一种解决方案是在 catch 处理程序列表的末尾添加一个捕获 Exception 的常规 catch 处理程序。这将捕获您可能遗忘的所有意外异常，或可能由真正异常的情况引起的异常。

> 注意 使用捕获所有处理程序来捕获 Exception 异常并不是省略捕获特定异常的借口。您在异常处理中越精确，就越容易维护代码并发现任何潜在或经常重复问题的原因。仅在真正……嗯，异常的情况下使用 Exception 异常。在以下练习中，“除以零”异常属于此类。但是，既然已确定在专业应用程序中这种异常是一种明确的可能性，最佳做法是向应用程序添加 DivideByZeroException 异常的处理程序。

### 捕获未处理的异常

- 1. 在显示 MainPage.xaml.cs 的“代码和文本编辑器”窗口中，将以下 catch 处理程序添加到 calculateClick 方法中 catch 处理程序列表的末尾：

```csharp
catch (Exception ex)
{
    result.Text = ex.Message;
}
```

此 catch 处理程序将捕获所有尚未处理的异常，无论其特定类型如何。

注意：请务必将此处理程序添加到列表末尾。如果将其放在开头，它将掩盖其他异常处理程序。

- 2. 在“调试”菜单上，选择“开始调试”。
- 您现在将尝试执行一些已知会导致异常的计算，并确认它们都已正确处理。

- 3. 在“左操作数”框中，键入 24。在“右操作数”框中，键入 36。

- 4. 选择“计算”。

  确认诊断消息“无运算符已选择”仍出现在“结果”框中。此消息由 InvalidOperationException 处理程序生成。

- 5. 在“左操作数”框中，键入 John，选择“+ 加法”按钮，然后选择“计算”。

  确认诊断消息“输入字符串的格式不正确”出现在“结果”框中。此消息由 FormatException 处理程序生成。

- 6. 在“左操作数”框中，键入 24。在“右操作数”框中，键入 0。选择“/ 除法”按钮，然后选择“计算”。

  确认诊断消息“尝试除以零”出现在“结果”框中。此消息由常规 Exception 处理程序生成。

- 7. 尝试其他值组合，并验证异常情况在不导致应用程序停止的情况下得到处理。

- 8. 完成后，返回 Visual Studio 并停止调试。

### 使用 throw 表达式

throw 表达式在语义上与 throw 语句类似，区别在于它可以在任何可以使用表达式的地方使用。例如，假设您要将字符串变量 name 设置为窗体中 nameField 框输入的值，但仅当用户实际在该字段中输入了值时才设置；否则，您要抛出“缺少输入”异常。您可以使用以下代码：

```csharp
string name;
if (nameField.Text == "")
{
    name = nameField.Text;
}
else
{
    throw new Exception("Missing input"); // this is a throw statement
}
```

虽然这段代码可以完成任务，但有点笨拙且冗长。您可以使用 throw 表达式与另一个称为条件（或 ?:）的运算符来简化此块。条件运算符对表达式充当内联 if...else 语句。它是一个三元运算符，接受以下三个操作数：一个布尔表达式、如果布尔表达式为 true 则要计算并返回的表达式，以及如果布尔表达式为 false 则要计算并返回的另一个表达式。您可以像这样将其与 throw 表达式一起使用：

```csharp
string name = nameField.Text == ""
    ? throw new Exception("Missing input")
    : nameField.Text; // this is a throw expression
```

在此示例中，如果 nameField 框不为空，则 Text 属性的值将存储在 name 变量中。否则，将计算 throw 表达式，进而抛出异常。此代码比前一个示例更加简洁。

### 使用 finally 块

当抛出异常时，它会更改程序中的执行流。因此，您无法保证语句在上一语句完成后始终运行，因为上一语句可能会抛出异常。在此情况下，catch 处理程序运行后，控制流将恢复到包含此处理程序的块中的下一语句，而不是引发异常的代码后面紧跟的语句。

请参阅以下示例，该示例改编自第 5 章“使用复合赋值和迭代语句”中的代码。很容易假设 reader.Dispose 的调用在 while 循环完成后始终会发生。毕竟，代码就在那里。

```csharp
TextReader reader = ...;
...
string line = reader.ReadLine();
while (line is not null)
{
    ...
    line = reader.ReadLine();
}
reader.Dispose();
```

有时，某个特定语句不运行不是问题，但在许多情况下这可能是一个大问题。如果该语句释放了在先前语句中获取的资源，则未执行此语句会导致资源被保留。此示例正是这种情况：当您打开文件进行读取时，此操作会获取资源（文件句柄），您必须确保调用 reader.Dispose 来释放资源。如果不这样做，迟早您将耗尽文件句柄而无法打开更多文件。（如果您觉得文件句柄太微不足道，可以考虑数据库连接。）




确保语句始终运行（无论是否抛出异常）的方法是将该语句写在 finally 块中。finally 块紧跟在 try 块之后，或紧跟在 try 块之后的最后一个 catch 处理程序之后。只要程序进入与 finally 块关联的 try 块，finally 块就会始终运行，即使发生异常。如果抛出异常并在本地捕获，则异常处理程序先执行，随后执行 finally 块。如果异常未在本地捕获（即运行时需要搜索调用方法列表以查找处理程序），则 finally 块先运行。重要的是，finally 块始终执行。

reader.Dispose 问题的解决方案如下：

```
TextReader reader = ...;
try
{
    string line = reader.ReadLine();
    while (line is not null)
    {
        ...
        line = reader.ReadLine();
    }
}
finally
{
    if (reader is not null)
        reader.Dispose();
}
```

即使在读取文件时发生异常，finally 块也能确保 reader.Dispose 语句始终执行。您将在第 14 章“使用垃圾回收和资源管理”中了解另一种处理此情况的方法。

### 摘要

在本章中，您学习了如何使用 try 和 catch 构造来捕获和处理异常。您了解了如何使用 checked 和 unchecked 关键字打开和关闭整数溢出检查。您学习了如果代码检测到异常情况如何抛出异常，并了解了如何使用 finally 块来确保关键代码始终运行，即使发生异常。

- 如果要继续下一章，请保持 Visual Studio 2022 运行并转到第 7 章。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到“保存”对话框，请选择“是”并保存项目。

### 快速参考

| 要 | 这样做 |
| :--- | :--- |
| 捕获特定异常 | 编写捕获特定异常类的 catch 处理程序。例如：
try
{
...
}
catch (FormatException fEx)
{
...
} |
| 确保始终检查整数运算是否溢出 | 使用 checked 关键字。例如：
int number = Int32.MaxValue;
checked { number++; } |
| 抛出异常 | 使用 throw 语句。例如：
throw new FormatException(source); |
| 在单个 catch 处理程序中捕获所有异常 | 编写捕获 Exception 的 catch 处理程序。例如：
try
{
...
}
catch (Exception ex)
{
...
} |
| 确保某些代码始终运行，即使抛出异常 | 将代码写在 finally 块中。例如：
try
{
...
}
finally
{ // 始终运行
} |

# 第二部分

## 了解 C# 对象模型

- 第 7 章 创建和管理类和对象 ....... 181
- 第 8 章 了解值和引用 ....... 205
- 第 9 章 使用枚举和结构创建值类型 ....... 231
- 第 10 章 使用数组 ....... 251
- 第 11 章 了解参数数组 ....... 277
- 第 12 章 使用继承 ....... 289
- 第 13 章 创建接口和定义抽象类 ....... 311
- 第 14 章 使用垃圾回收和资源管理 ....... 339

在第一部分中，您学习了如何声明变量、使用运算符创建值、调用方法以及实现方法时需要编写的许多语句。您现在已掌握足够的知识，可以进入下一阶段：将方法和数据组合成您自己的功能性数据结构。第二部分的章节将向您展示如何做到这一点。

在第二部分中，您将了解类和结构，这是用于建模典型 C# 应用程序中实体和其他项目的两种基本类型。特别是，您将了解 C# 如何根据类和结构的定义创建对象和值类型，以及 .NET 如何管理这些项目的生命周期。您将了解如何使用继承创建类族，并学习如何使用数组聚合项目。

## 创建和管理类和对象

完成本章后，您将能够：

- 了解分类和封装的概念。
- 定义包含相关方法和数据项集合的类。
- 使用 public 和 private 关键字控制成员的可访问性。
- 编写和调用自己的构造函数。
- 使用 static 关键字创建可由同一类的所有实例共享的方法和数据。
- 创建匿名类。

类为建模应用程序操作的实体提供了一种便捷的机制。实体可以表示特定项目（例如客户），也可以表示更抽象的事物（例如事务）。任何系统的设计过程的一部分都集中在确定对系统实现的进程至关重要的实体，然后进行分析，以查看这些实体需要保存哪些信息以及应执行哪些操作。您将类持有的信息存储为字段，并使用方法来实现类可以执行的操作。

> 注意 .NET 大量使用类。.NET 库包含数千个类。您已经使用过其中几个，包括 Console 和 Exception。

### 了解分类

类是“分类”一词的根源词。设计类时，您会将信息和行为系统地组织成一个有意义的实体。这种组织是一种分类行为，是每个人都会做的事情，而不仅仅是程序员。例如，所有汽车都共享常见行为（可以转向、停止、加速等）和常见属性（有方向盘、发动机等）。人们使用 _汽车_ 一词来表示共享这些常见行为和属性的对象。只要每个人都对词义达成一致，这种系统就能很好地工作，您可以用简洁的形式表达复杂但精确的想法。没有分类，很难想象人们如何思考或沟通。

鉴于分类已深深植根于我们的思维和沟通方式，因此尝试通过对问题及其解决方案中固有的不同概念进行分类，然后在编程语言中对这些类进行建模来编写程序是有意义的。这正是您可以使用面向对象编程语言（包括 Microsoft Visual C#）所做的事。

### 封装的目的

定义类时，封装是一项重要原则。其理念是，使用类的程序不必考虑该类在内部实际如何工作；程序只需创建类的实例并调用该类的方法。只要这些方法按设计运行，程序就不需要知道其实现方式。例如，调用 Console.WriteLine 方法时，您不希望被 Console 类如何在物理上安排数据写入屏幕的所有复杂细节所困扰。类可能需要维护各种内部状态信息来执行其各种方法。这些额外的状态信息和活动对使用该类的程序是隐藏的。因此，封装有时也称为信息隐藏。封装实际上有两个目的：

- 将方法和数据组合在类中——换句话说，是为了支持分类
- 控制方法和数据的可访问性——换句话说，是为了控制类的使用

### 定义和使用类

在 C# 中，您使用 class 关键字定义新类。类的数据和方法出现在类体的一对花括号之间。以下是一个名为 Circle 的 C# 类，它包含一个方法（用于计算圆的面积）和一个数据（圆的半径）：

```
class Circle
{
    int radius;
    double Area()
    {
        return Math.PI * radius * radius;
    }
}
```




> 注意 Math 类包含用于执行数学计算的方法以及包含数学常数的字段。Math.PI 字段包含值 3.14159265358979，该值近似于圆周率的值。

类的主体包含普通方法（例如 Area）和字段（例如 radius）。
请回顾，类中的变量称为字段。第 2 章“使用变量、运算符和表达式”展示了如何声明变量，第 3 章“编写方法和应用作用域”演示了如何编写方法，因此这里几乎没有新语法。

您可以像使用已遇到的其他类型一样使用 Circle 类。创建一个指定 Circle 为其类型的变量，然后用一些有效数据初始化该变量。示例如下：

```
Circle c; // Create a Circle variable
c = new Circle(); // Initialize it
```

此代码中值得强调的一点是 new 关键字的用法。以前，在初始化 int 或 float 等变量时，您只需为其赋值：

```
int i;
i = 42;
```

不能对类类型的变量做同样的操作。原因之一是 C# 根本不提供将类字面量赋值给变量的语法。您无法编写这样的语句：

```
Circle c;
c = 42;
```

毕竟，42 的 Circle 等价物是什么？另一个原因涉及运行时分配和管理类类型变量内存的方式。这将在第 8 章“理解值和引用”中进一步讨论。目前，只需接受 new 关键字创建类的新实例（更常称为对象）。

不过，您可以直接将类的实例赋给同类型的另一个变量，如下所示：

```
Circle c;
c = new Circle();
Circle d;
d = c;
```

然而，这并不像乍看起来那么简单，原因将在第 8 章中说明。

> 重要 不要混淆类和对象这两个术语。类是类型的定义。对象是程序运行时创建的该类型的实例。多个不同的对象可以是同一个类的实例。

## 类型推断和 new 运算符

在正文中显示的示例中，new 表达式中的类名 Circle 实际上是多余的。您可以简单地写：

```
Circle c;
c = new();
```

C# 编译器理解 c 是 Circle 变量，因此默认会创建一个新的 Circle 对象。是否在 new 表达式中包含或省略类型通常是个人偏好的问题，但有时您需要在 new 表达式中指定类型。（您稍后会看到一些示例。）

另一方面，如果将声明和初始化合并为一条语句，省略类型可以使代码更简洁。例如：

```
Circle c = new();
```

或者，您可以将 c 变量声明为 var 并为 new 运算符指定类型（这是我偏好的风格）：

```
var c = new Circle();
```

## 控制可访问性

令人惊讶的是，Circle 类目前没有实际用途。默认情况下，当您将方法和数据封装在类中时，类会形成与外部世界的边界。在类中定义的字段（例如 radius）和方法（例如 Area）只能由类内部的其他方法使用，不能由外部世界使用；它们对类是私有的。因此，虽然您可以在程序中创建 Circle 对象，但无法访问其 radius 字段或调用其 Area 方法，这就是为什么该类目前还不太有用！但是，您可以使用 public 和 private 关键字修改字段或方法的定义，以控制其是否可从外部访问：

- 如果方法或字段仅可从类内部访问，则它是私有的。要声明方法或字段为私有，请在其声明前写上关键字 private。如前所述，这实际上是默认值，但明确说明字段和方法是私有的是良好做法，以避免任何混淆。

- 如果方法或字段既可从类内部也可从外部访问，则它是公共的。要声明方法或字段为公共，请在其声明前添加关键字 public。

下面是 Circle 类的再次展示。这次，Area 被声明为公共方法，radius 被声明为私有字段：

```
class Circle
{
    private int radius;
    public double Area()
    {
       return Math.PI * radius * radius;
    }
}
```

> **注意** 如果您是 C++ 程序员，请注意 public 和 private 关键字后面没有冒号。您必须为每个字段和方法声明重复该关键字。

虽然 radius 被声明为私有字段且不可从类外部访问，但在 Circle 类内部可以访问 radius。Area 方法位于 Circle 类内部，因此 Area 的主体可以访问 radius。但是，该类仍然价值有限，因为没有方法初始化 radius 字段。要解决此问题，可以使用构造函数。

> **提示** 方法中声明的变量默认不会被初始化。但是，类中的字段会根据其类型自动初始化为 0、false 或 null。尽管如此，提供显式的字段初始化方式仍然是良好做法。

## 命名和可访问性

许多组织都有自己的内部风格，要求开发人员编写代码时遵循。这种风格通常涉及命名标识符的规则。通常，这些规则的目的是使代码更易于维护。以下建议相当常见，并涉及基于类成员可访问性的字段和方法命名约定。但是，C# 不强制执行这些规则：

- 公共标识符应以大写字母开头。例如，Area 以 A（而非 a）开头，因为它是公共的。这种系统称为 PascalCase 命名方案（因为它最初在 Pascal 语言中使用）。

- 非公共标识符（包括局部变量）应以小写字母开头。例如，radius 以 r（而非 R）开头，因为它是私有的。这种系统称为 camelCase 命名方案。

> **注意** 某些组织仅将 camelCase 方案用于方法，并采用以下约定：私有字段以下划线字符开头命名，例如 _radius。但是，本书中的示例对私有方法和字段使用 camelCase 命名。

此规则只有一个例外：类名应以大写字母开头，构造函数必须与其类名完全匹配；因此，私有构造函数必须以大写字母开头。

重要 不要声明名称仅区分大小写的两个公共类成员。如果这样做，使用不区分大小写的其他语言（例如 Microsoft Visual Basic）的开发人员可能无法将您的类集成到他们的解决方案中。

## 使用构造函数

当您使用 new 关键字创建对象时，运行时需要使用类的定义来构造该对象。运行时必须从操作系统获取一块内存，用类定义的字段填充它，然后调用构造函数以执行所需的任何初始化。

构造函数是一种特殊方法，在创建类的实例时会自动运行。它与类同名，可以接受参数，但不能返回值（甚至不能返回 void）。每个类都必须有一个构造函数。如果您不编写构造函数，编译器会自动为您生成一个默认构造函数（尽管编译器生成的默认构造函数实际上什么也不做）。

您可以非常轻松地编写自己的默认构造函数。只需添加一个不返回值的公共方法，并使其与类同名。以下示例展示了带有默认构造函数的 `Circle` 类，该构造函数将 radius 字段初始化为 0：

```
class Circle
{
    private int radius;
    public Circle() // default constructor
    {
        radius = 0;
    }

    public double Area()
    {
        return Math.PI * radius * radius;
    }
}
```

注意 在 C# 术语中，默认构造函数是不接受任何参数的构造函数。无论默认构造函数是由编译器生成还是由您自己编写，不接受任何参数的构造函数仍然是默认构造函数。您还可以编写非默认构造函数（接受参数的构造函数），如下一节“重载构造函数”中所示。

在此示例中，构造函数被标记为 public。如果省略此关键字，构造函数将是私有的（就像任何其他方法或字段一样）。如果构造函数是私有的，则不能在类外部使用它，这将阻止您从不属于 `Circle` 类的方法中创建 `Circle` 对象。因此，您可能会认为私有构造函数不那么有价值。它们确实有用，但超出了当前讨论的范围。





添加公共构造函数后，你现在可以使用 Circle 类并调用其 Area 方法。注意如何使用点表示法在 Circle 对象上调用 Area 方法：

```
Circle c;
c = new Circle();
double areaOfCircle = c.Area();
```

## 重载构造函数

你现在可以声明一个 Circle 变量，用它来引用新创建的 Circle 对象，然后调用其 Area 方法。但是，还有一个最后的问题：所有 Circle 对象的面积始终为 0，因为默认构造函数将半径设置为 0。此外，半径字段是私有的，初始化后没有简单的方法来更改其值。

构造函数只是一种特殊的方法，和所有方法一样，它可以被重载。正如 Console.WriteLine 方法有多个版本，每个版本接受不同的参数一样，你可以编写不同版本的构造函数。因此，你可以向 Circle 类添加另一个带参数的构造函数，用于指定要使用的半径，如下所示：

```
class Circle
{
 private int radius;
 public Circle() // default constructor
 {
 radius = 0;
 }
 public Circle(int initialRadius) // overloaded constructor
 {
 radius = initialRadius;
 }
 public double Area()
 {
 return Math.PI * radius * radius;
 }
}
```

![](img/9e8943a8ec32fe260d556824a524bdf0_216_0.png)

> 注意。类中构造函数的顺序无关紧要；你可以按照自己最舒服的顺序定义构造函数。

创建新 Circle 对象时，你可以使用此构造函数，如下所示：

```
var c = new Circle(45);
```

生成应用程序时，编译器根据你传递给 new 运算符的参数来确定应调用哪个构造函数。在此示例中，你传递了一个 int，因此编译器生成代码来调用接受 int 参数的构造函数。

## 部分类

你应该了解 C# 语言的一个重要特性：如果你为类编写自己的构造函数，编译器不会生成默认构造函数。因此，如果你编写了接受一个或多个参数的构造函数，并且还需要默认构造函数，则必须自己编写默认构造函数。

类可以包含许多方法、字段和构造函数，以及后续章节中讨论的其他项目。因此，功能丰富的类可能会变得非常庞大。使用 C#，你可以将类的源代码拆分到单独的文件中，以便将大型类的定义组织成更小、更易于管理的片段。Visual Studio 2022 用于通用 Windows 平台 (UWP) 应用使用了此功能，它将开发者可以编辑的源代码与 Visual Studio 在窗体布局更改时生成的代码保存在单独的文件中。

当将类拆分到多个文件中时，你在每个文件中使用 partial 关键字来定义类的各个部分。例如，如果 Circle 类拆分为两个名为 circ1.cs（包含构造函数）和 circ2.cs（包含方法和字段）的文件，则 circ1.cs 的内容如下所示：

```
partial class Circle
{
    public Circle() // default constructor
    {
        this.radius = 0;
    }
    public Circle(int initialRadius) // overloaded constructor
    {
        this.radius = initialRadius;
    }
}
```

至于 circ2.cs 的内容，如下所示：

```
partial class Circle
{
    private int radius;
    public double Area()
    {
        return Math.PI * this.radius * this.radius;
    }
}
```

编译拆分到单独文件中的类时，必须向编译器提供所有文件。

## 编写构造函数并创建对象

在以下练习中，你将声明一个模拟二维空间中点的类。该类将包含两个私有字段，用于保存点的 x 坐标和 y 坐标，并提供用于初始化这些字段的构造函数。你将使用 new 关键字并调用构造函数来创建类的实例。

- 1. 启动 Visual Studio 2022，如果它尚未运行。
- 2. 打开 Classes 解决方案，它位于你 **Documents** 文件夹中的 **\\Microsoft Press\\VCSBS\\Chapter 7\\ Classes** 文件夹中。
- 3. 在解决方案资源管理器中，双击 Program.cs 文件以在代码和文本编辑器窗口中显示它。
- 4. 在 Program 类中，找到 Main 方法。

Main 方法调用 doWork 方法，该方法包含在 try 块中，后跟 catch 处理程序。使用此 try/catch 块，你可以将通常放在 Main 内部的代码改为编写在 doWork 方法中，并且可以放心，因为它会捕获并处理任何异常。doWork 方法当前仅包含一个 // TODO: 注释。

```
class Program
{
    static void doWork()
    {
        // TODO: Test the Point class:
    }

    static void Main(string[] args)
    {
        try
        {
            doWork();
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
        }
    }
}
```

## // TODO: 注释

开发人员经常添加 // TODO: 注释，以提醒自己重新查看一段代码。这些注释通常包含要执行的工作描述，例如 // TODO: 实现 doWork 方法。

Visual Studio 识别这种形式的注释，你可以使用任务列表窗口快速在应用程序中的任何位置找到它们。要显示此窗口，在“视图”菜单上，选择“任务列表”。任务列表窗口默认在代码和文本编辑器窗口下方打开。将列出所有 TODO 注释。然后，你可以双击其中任何注释，直接转到相应的代码，该代码将在代码和文本编辑器窗口中显示。

![](img/9e8943a8ec32fe260d556824a524bdf0_219_0.png)

- 5. 在代码和文本编辑器窗口中显示 Point.cs 文件。

此文件定义了一个名为 Point 的类，你将使用它来表示二维空间中点的位置，该位置由一对 x 坐标和 y 坐标定义。Point 类当前为空，仅包含另一个 // TODO: 注释。

- 6. 返回到 Program.cs 文件。在 Program 类中，编辑 doWork 方法的主体，并用以下语句替换 // TODO: 注释：

var origin = new Point();

此语句创建 Point 类的新实例并调用其默认构造函数。

- 7. 在“生成”菜单上，选择“生成解决方案”。

代码可以无错误生成，因为编译器会自动为 Point 类生成默认构造函数的代码。但是，你无法看到此构造函数的 C# 代码，因为编译器不会生成任何源代码语句。

- 8. 返回到 Point.cs 文件中的 Point 类。用一个公共构造函数替换 // TODO: 注释，该构造函数接受两个名为 x 和 y 的 int 参数，并调用 Console.WriteLine 方法将这些参数的值显示到控制台，如以下代码示例中粗体所示：

```
class Point
{
    public Point(int x, int y)
    {
        Console.WriteLine("x:{0}, y:{1}");
    }
}
```

- 9. 在“生成”菜单上，选择“生成解决方案”。

编译器现在报告一个错误：

> 没有参数与所需的形式参数 'x' 对应
> 'Point.Point(int, int)'

这个相当冗长的消息的意思是，doWork 方法中对默认构造函数的调用现在无效，因为不再存在默认构造函数。你为 Point 类编写了自己的构造函数，因此编译器不会生成默认构造函数。你现在将通过编写自己的默认构造函数来修复此问题。

- 10. 编辑 Point 类，添加一个公共默认构造函数，该构造函数调用 Console.WriteLine 将字符串 "Default constructor called" 写入控制台，如以下示例中的粗体所示。Point 类现在应如下所示：

```csharp
class Point
{
    public Point()
    {
        Console.WriteLine("Default constructor called");
    }
    public Point(int x, int y)
    {
        Console.WriteLine($"x: {x}, y: {y}");
    }
}
```

- 11. 在“生成”菜单上，选择“生成解决方案”。

程序现在应能成功生成。

- 12. 在 Program.cs 文件中，编辑 doWork 方法的主体。声明一个名为 bottomRight 的 Point 类型变量，并使用带有两个参数的构造函数将其初始化为新的 Point 对象，如以下代码中的粗体所示。提供值 2496 和 1664，表示基于分辨率 2496 × 1664 的屏幕右下角的坐标（适用于带有 15 英寸屏幕的 Microsoft Surface 3 笔记本电脑的分辨率）。doWork 方法现在应如下所示：

```csharp
static void doWork()
{
    var origin = new Point();
    var bottomRight = new Point(2496, 1664);
}
```

- 13. 在“调试”菜单上，选择“启动但不调试”。

程序生成并运行，在控制台上显示以下消息：

```
Default constructor called
x:2496, y:1664
```

- 14. 按 Enter 键结束程序并返回到 Visual Studio 2022。

你现在将向 Point 类添加两个 int 字段，用于表示点的 x 坐标和 y 坐标，并将修改构造函数以初始化这些字段。

- 15. 编辑 Point.cs 文件中的 Point 类，添加两个名为 x 和 y 的 int 类型私有字段，如以下代码中的粗体所示。Point 类现在应如下所示：

```csharp
class Point
{
    private int x, y;
```



public Point()
{
    Console.WriteLine("default constructor called");
}

public Point(int x, int y)
{
    Console.WriteLine($"x: {x}, y: {y}");
}
}

你将修改第二个 Point 构造函数，以将 x 和 y 字段初始化为 x 和 y 参数的值。但是，这样做时存在一个潜在陷阱：如果不小心，构造函数可能如下所示：

```
public Point(int x, int y) // Don't type this!
{
    x = x;
    y = y;
}
```

尽管这段代码可以编译，但这些语句看起来是歧义的。编译器如何知道在语句 `x = x;` 中，第一个 `x` 是字段而第二个 `x` 是参数？答案是：它不知道！与字段同名的方法参数会在方法的所有语句中隐藏该字段。这段代码实际所做的只是将参数赋值给它们自己；它根本没有修改字段。这显然不是你想要的。

解决方案是使用 `this` 关键字来限定哪些变量是参数，哪些是字段。在变量前加上 `this` 前缀表示“此对象中的字段。”

- 16. 修改带有两个参数的 Point 构造函数，用以下粗体显示的代码替换 Console.WriteLine 语句：

```
public Point(int x, int y)
{
    this.x = x;
    this.y = y;
}
```

- 17. 编辑默认的 Point 构造函数，将 x 和 y 字段初始化为 –1，如以下粗体所示。请注意，虽然没有参数会引起混淆（并且 Visual Studio 会弹出提示，说明你不需要使用 `this`），但以这种方式限定字段引用仍然是良好的做法：

```
public Point()
{
    this.x = -1;
    this.y = -1;
}
```

- 18. 在“生成”菜单上，选择“生成解决方案”。确认代码可以无错误或警告地编译。（你可以运行它，但目前它不会产生任何输出。）

## 编写和调用实例方法

属于类且操作特定类实例所属数据的方法称为实例方法。（你将在本章后面了解其他类型的方法。）在以下练习中，你将为 Point 类编写一个名为 DistanceTo 的实例方法，用于计算两点之间的距离。

- 1. 在 Visual Studio 2022 的 Classes 项目中，在构造函数之后向 Point 类添加以下名为 DistanceTo 的公共实例方法。该方法接受一个名为 other 的 Point 参数，并返回一个 double。

DistanceTo 方法应如下所示：

```
class Point
{
 ...
 public double DistanceTo(Point other)
 {
 }
 }
```

- 2. 在 DistanceTo 方法中，声明一个名为 xDiff 的局部 int 变量，并用 this.x 与 other.x 之间的差值对其进行初始化，如以下粗体所示：

```
public double DistanceTo(Point other)
{
    int xDiff = this.x - other.x;
}
```

- 3. 声明另一个名为 yDiff 的局部 int 变量，并用 this.y 与 other.y 之间的差值对其进行初始化，如以下粗体所示：

```
public double DistanceTo(Point other)
{
    int xDiff = this.x - other.x;
    int yDiff = this.y - other.y;
}
```

> 注：虽然 x 和 y 字段是私有的，但同一类的其他实例仍然可以访问它们。重要的是要理解，private 术语在类级别上运行，而不是在对象级别上；同一类的两个实例对象可以访问彼此的私有数据，但另一类的实例对象不能。

要计算距离，可以使用勾股定理，计算 xDiff 的平方与 yDiff 的平方之和的平方根。System.Math 类提供了 Sqrt 方法，可用于计算平方根。

- 4. 声明一个名为 distance 的 double 类型变量，并用它来保存刚才描述的计算结果。

```
public double DistanceTo(Point other)
{
    int xDiff = this.x - other.x;
    int yDiff = this.y - other.y;
    double distance = Math.Sqrt((xDiff * xDiff) + (yDiff * yDiff));
}
```

- 5. 在 DistanceTo 方法末尾添加一个 return 语句，并返回 distance 变量中的值：

```
public double DistanceTo(Point other)
{
    int xDiff = this.x - other.x;
    int yDiff = this.y - other.y;
    double distance = Math.Sqrt((xDiff * xDiff) + (yDiff * yDiff));
    return distance;
}
```

你现在将测试 DistanceTo 方法。

- 6. 返回 Program 类中的 doWork 方法。在声明并初始化 origin 和 bottomRight Point 变量的语句之后，声明一个名为 distance 的 double 类型变量。

- 7. 使用在 origin 对象上调用 DistanceTo 方法并将 bottomRight 对象作为参数传递给它时获得的结果来初始化 double 变量。

doWork 方法现在应如下所示：

```
static void doWork()
{
    Point origin = new Point();
    Point bottomRight = new Point(2496, 1664);
    double distance = origin.DistanceTo(bottomRight);
}
```

> 注：在 origin 后键入句点字符时，Microsoft IntelliSense 应该会显示 DistanceTo 方法。

- 8. 向 doWork 方法添加另一条语句，使用 Console.WriteLine 方法将 distance 变量的值写入控制台。

完成的 doWork 方法应如下所示：

```
static void doWork()
{
    Point origin = new Point();
    Point bottomRight = new Point(2496, 1664);
    double distance = origin.DistanceTo(bottomRight);
    Console.WriteLine($"Distance is: {distance}");
}
```

- 9. 在“调试”菜单上，选择“启动但不调试”。

- 10. 确认值 1568.4546534726467 写入控制台窗口，然后按 Enter 关闭应用程序并返回到 Visual Studio 2022。

## 解构对象

你使用构造函数来创建和初始化对象，通常是通过填充它包含的任何字段。解构函数使你能够检查对象并提取其字段的值。以前一个练习中的 Point 类为例，你可以实现一个解构函数来检索 x 和 y 字段的值，如下所示：

```
class Point
{
    private int x, y;
    ...
    public void Deconstruct(out int x, out int y)
    {
        x = this.x;
        y = this.y;
    }
}
```

关于解构函数，你应注意以下几点：

- 它始终命名为 Deconstruct。
- 它必须是一个 void 方法。
- 它必须接受一个或多个参数。这些参数将用对象中的字段值进行填充。
- 参数标记有 out 修饰符。这意味着如果你给它们赋值，这些值将传回给调用者。（你将在第 8 章了解更多关于 out 修饰符的内容。）
- 方法体中的代码将要返回的值赋给参数。

调用解构函数的方式与调用返回元组的方法类似（如第 3 章所述）。你只需创建一个元组并将对象赋值给它，如下所示：

```
Point origin = new Point();
... 
(int xVal, int yVal) = origin;
```

在幕后，C# 运行解构函数，并将元组中定义的变量作为参数传递给它。解构函数中的代码会填充这些变量。假设你没有修改 Point 类的默认构造函数，则 xVal 和 yVal 变量都应包含值 -1。

> 注：除了解构函数之外，还有其他方法可以检索对象字段中保存的值。第 15 章“实现属性以访问字段”描述了另一种非常常见的策略。

## 了解静态方法和数据

在前一个练习中，你使用了 Math 类的 Sqrt 方法。同样，在查看 Circle 类时，你读取了 Math 类的 PI 字段。如果你仔细想想，调用 Sqrt 方法或读取 PI 字段的方式有点奇怪。你是在类本身上调用方法或读取字段，而不是在 Math 类型的对象上。这就像在前一个练习中添加的代码里尝试编写 Point.DistanceTo 而不是 origin.DistanceTo 一样。那么，发生了什么，这是如何工作的呢？

并非所有方法都自然属于类的实例。它们是实用方法；它们提供与任何特定类实例无关的有用功能。本书中广泛使用的 Console 类的 WriteLine 方法是一个常见示例。Sqrt 方法是另一个示例：如果 Sqrt 是 Math 的实例方法，你将不得不创建一个 Math 对象来调用 Sqrt：

```
Math m = new Math();
double d = m.Sqrt(42.24);
```

这会很麻烦。Math 对象在平方根计算中不会发挥任何作用。Sqrt 所需的所有输入数据都在参数列表中提供，结果通过方法的返回值传回给调用者。这里实际上不需要对象，因此强行将 Sqrt 放入实例束缚中并不是个好主意。

> 注：除了包含 Sqrt 方法和 PI 字段之外，Math 类还包含许多其他数学实用方法，例如 Sin、Cos、Tan 和 Log。





在 C# 中，所有方法都必须在类中声明。但是，如果将方法或字段声明为 static，则可以使用类名来调用方法或访问字段。不需要实例。Math 类的 Sqrt 方法的声明如下：

```
class Math
{
    public static double Sqrt(double d)
    {
        ...
    }
    ...
}
```

可以这样调用 Sqrt 方法：

```
double d = Math.Sqrt(42.24);
```

静态方法不依赖于类的实例，并且不能访问类中定义的任何实例字段或实例方法；它只能使用标记为 static 的字段和其他方法。

## 创建共享字段

将字段定义为 static 可以创建一个由单个类创建的所有对象共享的字段单个实例。（非静态字段局限于对象的每个实例。）在以下示例中，Circle 类中的静态字段 NumCircles 在每次创建新 Circle 对象时由 Circle 构造函数递增：

```
class Circle
{
    private int radius;
    public static int NumCircles = 0;

    public Circle() // default constructor
    {
        radius = 0;
        NumCircles++;
    }

    public Circle(int initialRadius) // overloaded constructor
    {
        radius = initialRadius;
        NumCircles++;
    }
}
```

所有 Circle 对象共享 NumCircles 字段的同一实例，因此每次创建新实例时，语句 NumCircles++; 都会递增相同的数据。请注意，不能使用 this 关键字作为 NumCircles 的前缀，因为 NumCircles 不属于特定对象。

可以通过指定 Circle 类而不是 Circle 对象，从类外部访问 NumCircles 字段，如以下示例所示：

```
Console.WriteLine("Number of Circle objects: {0}", Circle.NumCircles);
```

> 注意 静态方法也称为类方法。但是，静态字段通常不称为类字段；它们只是称为静态字段（有时也称为静态变量）。

## 使用 const 关键字创建静态字段

通过在字段前加上 const 关键字，可以声明该字段为 static，但其值永远不会更改。关键字 const 是 constant 的缩写。const 字段在声明中不使用 static 关键字，但仍然是静态的。但是，由于超出了本书的范围，只有当字段是数值类型（如 int 或 double）、字符串或枚举时，才能将字段声明为 const。（您将在第 9 章“使用枚举和结构创建值类型”中了解枚举。）例如，以下是 Math 类将 PI 声明为 const 字段的方式：

```
class Math
{
    ...
    public const double PI = 3.14159265358979;
}
```

## 了解静态类

C# 语言的另一个功能是能够将类声明为 static。静态类只能包含静态成员。（使用该类创建的所有对象共享这些成员的单个副本。）

静态类的目的纯粹是作为实用方法和字段的容器。静态类不能包含任何实例数据或方法，并且尝试使用 new 运算符从静态类创建对象没有意义。事实上，即使您想使用 new 从静态类创建对象实例，也无法实际这样做。（如果您尝试，编译器会报告错误。）如果需要执行任何初始化，静态类可以有一个默认构造函数，只要它也声明为 static 即可。任何其他类型的构造函数都是非法的，并将由编译器报告。

如果您要定义自己的 Math 类版本，该版本仅包含静态成员，则可能如下所示：

```
public static class Math
{
    public static double Sin(double x) {...}
    public static double Cos(double x) {...}
    public static double Sqrt(double x) {...}
    ...
}
```

> 注意 实际的 Math 类不是这样定义的，因为它确实有一些实例方法。

## 静态 using 语句

每当调用静态方法或引用静态字段时，都必须指定方法或字段所属的类，例如 Math.Sqrt 或 Console.WriteLine。静态 using 语句使您能够将类引入作用域，并在访问静态成员时省略类名。它们的工作方式与将命名空间引入作用域的普通 using 语句非常相似。以下示例说明如何使用它们：

```
using static System.Math;
using static System.Console;
...
var root = Sqrt(99.9);
WriteLine($"The square root of 99.9 is {root}");
```

请注意 using 语句中 static 关键字的用法。该示例将 System.Math 和 System.Console 类的静态方法引入作用域。（必须使用命名空间完全限定类。）然后可以简单地调用 Sqrt 和 WriteLine 方法。编译器确定每个方法所属的类。

这里存在潜在的维护问题。虽然您输入的代码更少，但必须权衡他人维护您的代码时所需的额外工作，因为不再清楚每个方法属于哪个类。Visual Studio 中的 IntelliSense 在一定程度上有所帮助，但对于阅读代码并试图查找错误原因的开发人员来说，这可能会使问题变得模糊。因此，请谨慎使用静态 using 语句。（我偏好的风格是不使用它们，尽管您可以自由做出自己的选择！）

在本章的最后一个练习中，您将向 Point 类添加一个私有静态字段并将其初始化为 0。您将在两个构造函数中递增此计数。最后，您将编写一个公共静态方法来返回此私有静态字段的值。使用此字段，您可以发现已创建了多少个 Point 对象。

## 编写静态成员并调用静态方法

- 1. 在 Visual Studio 2022 中，在代码和文本编辑器窗口中显示 Point 类。

- 2. 在 Point 类的第一个构造函数之前立即添加一个名为 objectCount 的私有静态字段，类型为 int，并对其进行初始化，如下所示：

```
class Point
{
    private int x, y;
    private static int objectCount = 0;

    public Point()
    {
        ...
    } ...
} ...
```

注意 声明 objectCount 之类的字段时，可以按任意顺序编写 private 和 static 关键字。但是，首选顺序是 private 在前，static 在后。

- 3. 向两个 Point 构造函数添加一条语句来递增 objectCount 字段，如以下代码示例中以粗体显示。

Point 类现在应如下所示：

```
class Point
{
    private int x, y;
    private static int objectCount = 0;

    public Point()
    {
        this.x = -1;
        this.y = -1;
        objectCount++;
    }

    public Point(int x, int y)
    {
        this.x = x;
        this.y = y;
        objectCount++;
    }
    ...
}
```

每次创建对象时，都会调用其构造函数。只要在每个构造函数（包括默认构造函数）中递增 objectCount，objectCount 就会保存迄今为止创建的对象数量。此策略之所以有效，仅仅是因为 objectCount 是共享静态字段。如果 objectCount 是实例字段，则每个对象都会有自己的 objectCount 字段，其值将设置为 1。

现在的问题是：Point 类的用户如何得知已创建了多少个 Point 对象？目前，objectCount 字段是私有的，在类外部不可用。一个糟糕的解决方案是将 objectCount 字段设为公共。此策略将破坏类的封装性，并且您无法保证 objectCount 字段的值正确，因为任何人都可以更改字段中的值。一个更好的主意是提供一个公共静态方法来返回 objectCount 字段的值。您现在将执行此操作。

- 4. 在 Point 类末尾添加一个名为 ObjectCount 的公共静态方法，该方法返回 int 但不接受任何参数。此方法应返回 objectCount 字段的值，如下面以粗体显示：

```
class Point
{
    ...
    public static int ObjectCount() => objectCount;
}
```



- 5. 在“代码和文本编辑器”窗口中显示 Program 类。向 doWork 方法添加一条语句，将 Point 类的 ObjectCount 方法返回的值写入屏幕，如以下代码示例中加粗所示：

```
static void doWork()
{
    Point origin = new Point();
    Point bottomRight = new Point(2496, 1664);
    double distance = origin.distanceTo(bottomRight);
    Console.WriteLine("Distance is: {0}", distance);
    Console.WriteLine("Number of Point objects: {0}", Point.ObjectCount());
}
```

ObjectCount 方法是通过引用 Point（即类名）来调用的，而不是引用 Point 变量的名称（例如 origin 或 bottomRight）。在调用 ObjectCount 时，已创建了两个 Point 对象，因此该方法应返回值 2。

- 6. 在“调试”菜单上，选择“启动但不调试”。

确认消息 "Number of Point objects: 2 " 写入控制台窗口（在显示 distance 变量值的消息之后）。

- 7. 按 Enter 键关闭程序并返回到 Visual Studio 2022。

### 匿名类

匿名类没有名称。这听起来很奇怪，但实际上在本书后面你将看到的一些场景中非常有用，尤其是在使用查询表达式时。（你将在第 20 章“解耦应用程序逻辑和处理事件”中了解查询表达式。）目前，你只需相信它们很有用。

创建匿名类非常简单，只需使用 new 关键字和一对定义类所包含字段和值的花括号，如下所示：

```
myAnonymousObject = new { Name = "John ", Age = 47 };
```

此类包含名为 Name（初始化为字符串 "John"）和 Age（初始化为整数 47）的公共字段。编译器会根据你指定的用于初始化字段的数据类型推断字段的类型。

定义匿名类时，编译器会为类合成自己的名称，但不会告诉你是什么。因此，匿名类引发了一个潜在的有趣难题：如果你不知道类的名称，如何创建适当类型的对象并将类的实例分配给它？在前面所示的代码示例中，变量 myAnonymousObject 的类型应该是什么？答案是你不知道，这正是匿名类的要点！但是，如果你使用 var 关键字将 myAnonymousObject 声明为隐式类型变量，则这不是问题，如下所示：

```
var myAnonymousObject = new { Name = "John ", Age = 47 };
```

请记住，var 关键字会导致编译器创建与用于初始化它的表达式具有相同类型的变量。在此示例中，表达式的类型就是编译器为匿名类生成的名称。

你可以使用熟悉的点表示法访问对象中的字段，如下所示：

```
Console.WriteLine($"Name: {myAnonymousObject.Name} Age: {myAnonymousObject.Age}");
```

你甚至可以创建同一匿名类的其他实例，但使用不同的值，如下所示：

```
var anotherAnonymousObject = new { Name = "Diana ", Age = 53 };
```

C# 编译器使用字段的名称、类型、数量和顺序来确定两个匿名类实例是否具有相同的类型。在此示例中，变量 myAnonymousObject 和 anotherAnonymousObject 具有相同数量的字段，且名称、类型和顺序均相同，因此两个变量都是同一匿名类的实例。这意味着你可以执行诸如以下的赋值语句：

```
anotherAnonymousObject = myAnonymousObject;
```

> **注意** 警告：此赋值语句可能无法实现你的预期！
> 你将在第 8 章中了解有关分配对象变量的更多信息。

对匿名类的内容有很多限制。例如，匿名类只能包含公共字段，所有字段都必须初始化，字段不能是静态的，并且不能为它们定义任何方法。你将在本书中不定期地使用匿名类，并在使用过程中了解更多有关它们的信息。

### 摘要

在本章中，你学习了如何定义新类。你了解到，默认情况下，类的字段和方法是私有的，类外部的代码无法访问，但你可以使用 public 关键字将字段和方法公开给外部。你学习了如何使用 new 关键字创建类的新实例以及如何定义可初始化类实例的构造函数。最后，你学习了如何实现静态字段和方法，以提供与任何特定类实例无关的数据和操作。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行并转到第 8 章。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果出现“保存”对话框，请选择“是”并保存项目。

### 快速参考

| 要执行的操作 | 操作方法 |
| :--- | :--- |
| 声明类 | 写入关键字 `class`，后跟类名，后跟一对开括号和闭括号。类的方法和字段在开括号和闭括号之间声明。例如：
```
class Point
{
    ...
}
``` |
| 声明构造函数 | 编写一个名称与类名相同且没有返回类型（甚至不包括 `void`）的方法。例如：
```
class Point
{
    public Point(int x, int y)
    {
        ...
    }
}
``` |
| 调用构造函数 | 使用 `new` 关键字并指定带有适当参数集的构造函数。例如：
`Point origin = new Point(0, 0);` |
| 声明静态方法 | 在方法声明之前写入关键字 `static`。例如：
```
class Point
{
    public static int ObjectCount()
    {
        ...
    }
}
``` |
| 调用静态方法 | 写入类名，后跟句点，后跟方法名。例如：
`int pointsCreatedSoFar = Point.ObjectCount();` |
| 声明静态字段 | 在字段类型之前使用关键字 `static`。例如：
```
class Point
{
    ...
    private static int objectCount;
}
``` |
| 声明 const 字段 | 在字段声明之前写入关键字 `const` 并省略 `static` 关键字。例如：
```
class Math
{
    ...
    public const double PI = ...;
}
``` |
| 访问静态字段 | 写入类名，后跟句点，后跟静态字段名。例如：
`double area = Math.PI * radius * radius;` |

## 了解值和引用

完成本章后，你将能够：

- 解释值类型和引用类型之间的区别。
- 了解 null 值以及可空类型的工作原理。
- 使用 ref 和 out 关键字修改参数作为方法参数传递的方式。
- 描述计算机内存如何组织以支持值类型和引用类型。
- 使用装箱将值转换为引用。
- 使用拆箱和强制转换将引用转换回值。

第 7 章“创建和管理类和对象”演示了如何声明自己的类以及如何使用 new 关键字创建对象。该章还展示了如何使用构造函数初始化对象。在本章中，你将学习 int、double 和 char 等原始类型的特征与类类型的特征有何不同。

### 复制值类型变量和类

C# 内置的大多数原始类型（例如 int、float、double 和 char，但 string 除外，原因将在稍后说明）统称为值类型。这些类型具有固定大小，当你将变量声明为值类型时，编译器会生成代码来分配足够大的内存块以容纳相应的值。例如，声明 int 变量会导致编译器分配 4 字节内存（32 位）来容纳整数值。将值（例如 42）赋给 int 的语句会导致该值被复制到此内存块中。

Circle 等类类型（在第 7 章中描述）的处理方式不同。当你声明 Circle 变量时，编译器不会生成代码来分配足够大的内存块以容纳 Circle 对象。它所做的只是分配一小块内存，该内存可能包含另一块内存的地址（或对包含 Circle 对象的另一块内存的引用）。（地址指定内存中项目的位置。）仅在使用 new 关键字创建对象时，才会分配实际 Circle 对象的内存。





类是*引用类型*的一个示例。引用类型持有内存块的引用。要编写高效的 C# 代码，你必须理解值类型和引用类型之间的区别。

> **注意** C# 中的 string 类型实际上是一个类。这是因为字符串没有标准大小（不同的字符串可以包含不同数量的字符），并且在程序运行时动态为字符串分配内存，远比在编译时静态分配内存高效。本章中关于类等引用类型的描述同样适用于 string 类型。事实上，C# 中的 string 关键字只是 System.String 类的别名。

考虑这样一种情况：你声明一个名为 i 的 int 变量并将其赋值为 42。如果你声明另一个名为 copyi 的 int 变量，然后将 i 赋值给 copyi，则 copyi 将持有与 i 相同的值（42）。但是，即使 copyi 和 i 碰巧持有相同的值，也有两个内存块包含值 42：一个用于 i，另一个用于 copyi。如果你修改 i 的值，copyi 的值不会改变。让我们在代码中看看这一点：

```
int i = 42; // declare and initialize i
int copyi = i; // copyi contains a copy of the data in i;
// i and copyi both contain the value 42 */
i++;
// i now contains 43, but copyi still contains 42 */
```

将变量声明为类类型（例如 Circle）的效果则截然不同。当你将 c 声明为 Circle 时，c 可以引用一个 Circle 对象；c 实际持有的值是内存中 Circle 对象的地址。如果你声明一个名为 refc 的其他变量（同样为 Circle 对象），并将 c 赋值给 refc，则 refc 将拥有与 c 相同地址的副本。换句话说，只有一个 Circle 对象，refc 和 c 现在都引用它。以下是代码示例：

```
var c = new Circle(42);
Circle refc = c;
```

以下插图展示了这两个示例。Circle 对象中的 at 符号（@）表示持有内存地址的引用。

![](img/9e8943a8ec32fe260d556824a524bdf0_235_0.png)

![](img/9e8943a8ec32fe260d556824a524bdf0_235_1.png)

这种差异非常重要。这意味着方法参数的行为取决于它们是值类型还是引用类型。你将在下一个练习中探索这种差异。

## 复制引用类型和数据隐私

如果你确实想将 `Circle` 对象 `c` 的内容复制到另一个 `Circle` 对象 `refc` 中，而不仅仅是复制引用，则必须使 `refc` 引用 `Circle` 类的新实例，然后逐个字段地将数据从 `c` 复制到 `refc`，如下所示：

```
var refc = new Circle();
refc.radius = c.radius; // Don't try this
```

但是，如果 `Circle` 类的任何成员是私有的（例如 `radius` 字段），则你将无法复制此数据。相反，你可以通过将私有字段公开为属性来使其数据可访问，然后使用这些属性从 `c` 读取数据并将其复制到 `refc`。你将在第 15 章“实现属性以访问字段”中学习如何执行此操作。

或者，一个类可以提供一个 `Clone` 方法，该方法返回同一类的另一个实例，但填充了相同的数据。`Clone` 方法可以访问对象中的私有数据，并可以将此数据直接复制到同一类的另一个实例。例如，`Circle` 类的 `Clone` 方法可以如下定义：

```
class Circle
{
    private int radius;
    // Constructors and other methods omitted
    ...
    public Circle Clone()
    {
        // Create a new Circle object
        Circle clone = new Circle();

        // Copy private data from this to clone
        clone.radius = this.radius;

        // Return the new Circle object containing the copied data
        return clone;
    }
}
```

如果所有私有数据都由值组成，则这种方法很简单；但是，如果一个或多个字段本身是引用类型（例如，如果 `Circle` 类被扩展为包含来自第 7 章的 `Point` 对象，以指示 `Circle` 在图表上的位置），则这些引用类型也需要提供 `Clone` 方法；否则，`Circle` 类的 `Clone` 方法将仅复制这些字段的引用。此过程称为 _深拷贝_。另一种方法（即 `Clone` 方法仅复制引用）称为 _浅拷贝_。

前面的代码示例还提出了一个有趣的问题：私有数据有多私有？之前，你了解到 `private` 关键字使字段或方法无法从类外部访问。但是，这并不意味着它只能由单个对象访问。如果你创建同一类的两个对象，它们可以在该类的代码中相互访问对方的私有数据。

这听起来很奇怪，但实际上，Clone 等方法依赖于此功能。例如，语句 Clone.radius = this.radius; 之所以有效，仅仅是因为 Clone 对象中的私有 radius 字段可以从 Circle 类的当前实例中访问。因此，private 实际上是指相对于类的私有，而不是相对于对象的私有。但是，不要将 private 与 static 混淆。如果你仅将字段声明为 private，则类的每个实例都会获得其自己的数据。如果字段声明为 static，则类的每个实例都共享相同的数据。

## 使用值参数和引用参数

- 1. 启动 Microsoft Visual Studio 2022，如果它尚未运行。

- 2. 打开 Parameters 解决方案，它位于你的文档文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 8\\ Parameters 文件夹中。

该项目包含三个 C# 代码文件：Pass.cs、Program.cs 和 WrappedInt.cs。

- 3. 在“代码和文本编辑器”窗口中显示 Pass.cs 文件。

此文件定义了一个名为 Pass 的类，该类目前为空，仅包含一个 // TODO: 注释。

> 提示 你可以使用“任务列表”窗口来定位解决方案中所有 // TODO: 注释。

- 4. 将名为 Value 的公共静态方法添加到 Pass 类中，替换 // TODO: 注释。此方法应接受一个名为 param 的单个 int 参数（值类型），并具有 void 返回类型。Value 方法的主体应简单地将值 42 赋给 param，如以下代码示例中以粗体显示：

namespace Parameters
{
    class Pass
    {
        public static void Value(int param)
        {
            param = 42;
        }
    }
}

> 注意 你使用 static 关键字定义此方法是为了保持练习简单。你可以直接在 Pass 类上调用 Value 方法，而无需先创建新的 Pass 对象。本练习中阐明的原则同样适用于实例方法。

- 5. 在“代码和文本编辑器”窗口中显示 Program.cs 文件，然后找到 Program 类的 doWork 方法。

当程序开始运行时，doWork 方法由 Main 方法调用。如第 7 章中所述，方法调用被包装在 try 块中，后跟 catch 处理程序。

- 6. 向 doWork 方法添加四条语句以执行以下任务：
  - 声明一个名为 i 的局部 int 变量并将其初始化为 0。
  - 使用 Console.WriteLine 将 i 的值写入控制台。
  - 调用 Pass.Value，将 i 作为参数传递。
  - 再次将 i 的值写入控制台。

通过在调用 Pass.Value 之前和之后运行 Console.WriteLine，你可以查看 Pass.Value 方法是否实际修改了 i 的值。完成的 doWork 方法应完全如下所示：

```csharp
static void doWork()
{
    int i = 0;
    Console.WriteLine(i);
    Pass.Value(i);
    Console.WriteLine(i);
}
```

- 7. 在“调试”菜单上，选择“启动但不调试”以生成并运行程序。

- 8. 确认值 0 在控制台窗口中写入两次。

Pass.Value 方法中用于更新参数并将其设置为 42 的赋值语句使用的是传入参数的副本，原始参数 i 完全不受影响。

- 9. 按 Enter 关闭应用程序。

现在你将看到当将包装在类中的 int 参数传递时会发生什么。

- 10. 在“代码和文本编辑器”窗口中显示 WrappedInt.cs 文件。此文件包含 WrappedInt 类，该类目前为空，仅包含一个 // TODO: 注释。

- 11. 将名为 Number 的公共 int 类型实例字段添加到 WrappedInt 类中，如以下代码中以粗体显示：

```csharp
namespace Parameters
{
    class WrappedInt
    {
        public int Number;
    }
}





- 12. 在“代码和文本编辑器”窗口中显示 Pass.cs 文件。向 Pass 类添加一个名为 Reference 的公共静态方法。该方法应接受一个名为 param 的 WrappedInt 参数，返回类型为 void。Reference 方法的主体应将 42 赋值给 param.Number，如下所示：

```
public static void Reference(WrappedInt param)
{
    param.Number = 42;
}
```

- 13. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。注释掉 doWork 方法中的现有代码，并添加四条更多语句以执行以下任务：

  - 声明一个名为 wi 的局部 WrappedInt 变量，并通过调用默认构造函数将其初始化为新的 WrappedInt 对象。
  - 将 wi.Number 的值写入控制台。
  - 调用 Pass.Reference 方法，将 wi 作为参数传递。
  - 再次将 wi.Number 的值写入控制台。

与之前一样，通过 Console.WriteLine 的调用，您可以查看对 Pass.Reference 的调用是否修改了 wi.Number 的值。doWork 方法现在应完全如下所示（新语句为粗体）：

```
static void doWork()
{
    // int i = 0;
    // Console.WriteLine(i);
    // Pass.Value(i);
    // Console.WriteLine(i);
    var wi = new WrappedInt();
    Console.WriteLine(wi.Number);
    Pass.Reference(wi);
    Console.WriteLine(wi.Number);
}
```

- 14. 在“调试”菜单上，选择“启动但不调试”以生成并运行应用程序。

这次，控制台窗口中显示的两个值分别对应调用 Pass.Reference 方法之前和之后的 wi.Number 值。您应该看到显示的值为 0 和 42。

- 15. 按 Enter 关闭应用程序并返回到 Visual Studio 2022。

为了解释前面的练习所显示的内容，wi.Number 的值由编译器生成的默认构造函数初始化为 0。wi 变量包含对新创建的 WrappedInt 对象（其中包含一个 int）的引用。然后将 wi 变量作为参数复制到 Pass.Reference 方法。因为 WrappedInt 是一个类（引用类型），所以 wi 和 param 都引用同一个 WrappedInt 对象。通过 Pass.Reference 方法中的 param 变量对对象内容所做的任何更改，在方法完成后都可以通过使用 wi 变量来查看。下图说明了当 `WrappedInt` 对象作为参数传递给 `Pass.Reference` 方法时会发生什么。

![](img/9e8943a8ec32fe260d556824a524bdf0_240_0.png)

## 了解 null 值和可空类型

声明变量时，初始化它始终是个好主意。对于值类型，常见的代码如下：

```
int i = 0;
double d = 0.0;
```

要初始化类等引用变量，可以创建类的新实例并将引用变量赋给新对象，如下所示：

```
var c = new Circle(42);
```

这固然很好，但如果您实际上不想创建新对象怎么办？也许变量的目的只是在程序的某个稍后时间存储对现有对象的引用。在以下代码示例中，`Circle` 变量 `copy` 已初始化，但后来它被赋予对 `Circle` 类另一个实例的引用：

```
var c = new Circle(42);
var copy = new Circle(99); // Some random value for initializing copy
...
copy = c; // copy and c refer to the same object
```

将 `c` 赋给 `copy` 后，用于初始化 `copy` 的原始半径为 99 的 `Circle` 对象会发生什么？不再有任何内容引用它。在这种情况下，运行时可以通过执行称为 *垃圾回收* 的操作来回收内存，您将在第 14 章“使用垃圾回收和资源管理”中了解更多相关信息。目前需要了解的重要一点是，垃圾回收是一项可能耗时的操作，您不应创建永远不会使用的对象，因为这样做是浪费时间和资源。

您可能会争辩说，如果变量将在程序的某个时间点被赋予对另一个对象的引用，那么初始化它就没有意义。然而，这是糟糕的编程实践，可能会导致代码出现问题。例如，您不可避免地会遇到这样的情况：您希望仅在变量不包含引用时才将变量引用到对象，如以下代码示例所示：

```
var c = new Circle(42); // Uninitialized !!!
Circle copy;
...
if (copy == // only assign to copy if it is uninitialized, but what goes here?)
{
    copy = c; // copy and c refer to the same object
    ...
}
```

if 语句的目的是测试 copy 变量以查看它是否已初始化，但应该将此变量与哪个值进行比较呢？答案是使用一个称为 null 的特殊值。

在 C# 中，可以将 null 值赋给任何引用变量。null 值仅表示该变量不引用内存中的对象。您可以这样使用它：

```
Circle c = new Circle(42);
Circle copy = null; // Initialized
...
if (copy is null)
{
    copy = c; // copy and c refer to the same object
    ...
}
```

> 注意：您也可以使用 == null 来检查 null 引用。但是，is null 读起来更自然。同样，您可以使用 is not null 以及 != null 来检查非 null 引用。

## null 条件运算符和 null 合并运算符

null 条件运算符使您能够非常简洁地测试 null 值。要使用 null 条件运算符，请在变量名称后追加问号 (?)。

例如，假设您尝试在 Circle 对象为 null 值时对 Circle 对象调用 Area 方法：

```
Circle c = null;
Console.WriteLine($"The area of circle c is {c.Area()}");
```

在这种情况下，Circle.Area 方法会引发 NullReferenceException，这很合理，因为您无法计算不存在的圆的面积。

为避免此异常，您可以在尝试调用 Circle.Area 方法之前测试 Circle 对象是否为 null：

```
if (c is not null)
{
    Console.WriteLine($"The area of circle c is {c.Area()}");
}
```

在这种情况下，如果 c 为 null，则不会向命令窗口写入任何内容。或者，您可以在尝试调用 Circle.Area 方法之前对 Circle 对象使用 null 条件运算符：

```
Console.WriteLine($"The area of circle c is {c?.Area()}");
```

null 条件运算符告诉 C# 运行时，如果应用了运算符的变量为 null，则忽略当前语句。在这种情况下，命令窗口将显示以下文本：

圆 c 的面积是

这两种方法都有效，可能在不同场景下满足您的需求。null 条件运算符可以帮助您保持代码简洁，尤其是在处理可能全部为 null 值的嵌套引用类型的复杂属性时。

除了 null 条件运算符，C# 还提供两个 null 合并运算符。第一个是 ??，它是一个二元运算符，如果左操作数不是 null，则返回左操作数的值；否则，返回右操作数的值。在以下示例中，如果 c 不是 null，则变量 c2 被赋予对 c 的引用；否则，它被赋予对新 Circle 对象的引用：

```
Circle c = ...; // might be null, might be a new Circle object
...
var c2 = c ?? new Circle(42);
```

null 合并赋值运算符 ??= 仅在左操作数为 null 时，才将右操作数的值赋给左操作数。如果左操作数引用其他值，则保持不变。

```
Circle c = ...; // might be null, might be a new Circle object
Circle c3 = ...; // might be null, might be a new Circle object
...
c3 ??= c; // Only assign c3 if it is null, otherwise leave unchanged;
```

## 使用可空类型

null 值对于初始化引用类型非常有用。但是，有时您需要值类型的等效值。null 本身是一个引用，因此不能将其赋给值类型。因此，以下语句在 C# 中是非法的：

```
int i = null; // illegal
```

但是，C# 定义了一个修饰符，您可以使用它来声明变量是可空值类型。可空值类型的行为与原始值类型类似，但您可以将 null 值赋给它。您使用问号 (?) 来指示值类型是可空的，如下所示：

```
int? i = null; // legal
```

您可以以与测试引用类型相同的方式测试可空变量，以确定它是否包含 null。

```
if (i is null)
...
```





你可以将适当值类型的表达式直接赋值给可空变量。以下示例均合法：

```csharp
int? i = null;
int j = 99;
i = 100; // Copy a value type constant to a nullable type
i = j; // Copy a value type variable to a nullable type
```

应当注意的是，反之则不成立。你不能将可空变量赋值给普通值类型变量。因此，基于前一示例中变量 i 和 j 的定义，以下语句不被允许：

```csharp
j = i; // Illegal
```

考虑到变量 i 可能包含 null，而 j 是不能包含 null 的值类型，这很合理。这也意味着，你不能将可空变量作为参数传递给期望普通值类型的方法。如果你还记得，前一练习中的 Pass.Value 方法期望一个普通 int 参数，因此以下方法调用无法编译：

```csharp
int? i = 99;
Pass.Value(i); // Compiler error
```

> 注意 请注意不要将可空类型与 null 条件运算符混淆。可空类型通过在类型名称后附加问号来表示，而 null 条件运算符则附加到变量名。

## 了解可空类型的属性

可空类型公开一对属性，你可以使用它们来确定该类型是否实际包含非 null 值以及该值是什么。HasValue 属性指示可空类型是包含值还是为 null。你可以通过读取 Value 属性来检索非 null 可空类型的值，如下所示：

```csharp
int? i = null;
if (i.HasValue)
{
    // If i is null, then assign it the value 99
    i = 99;
}
else
{
    // If i is not null, then display its value
    Console.WriteLine(i.Value);
}
```

在第 4 章“使用决策语句”中，你了解到 NOT 运算符 (!) 会对布尔值取反。前面的代码片段测试可空变量 i，如果它没有值（即为 null），则将其赋值为 99；否则，显示变量的值。在此示例中，使用 HasValue 属性并不比直接测试 null 值更有优势。此外，读取 Value 属性是读取变量内容的一种冗长方式。然而，这些表面上的不足之处是因为 int? 是一种非常简单的可空类型。你可以创建更复杂的值类型，并使用它们来声明可空变量，此时使用 HasValue 和 Value 属性的优势会更加明显。你将在第 9 章“使用枚举和结构创建值类型”中看到一些示例。

> 注意 可空类型的 Value 属性是只读的。你可以使用此属性读取变量的值，但不能修改它。要更新可空变量，请使用普通赋值语句。

## 使用 ref 和 out 参数

通常，当你将参数传递给方法时，对应的参数会使用参数的副本进行初始化。无论参数是值类型（如 int）、可空类型（如 int?）还是引用类型（如 WrappedInt），此规则均适用。这种安排意味着，对参数的任何更改都不可能影响传入的参数的值。例如，在以下代码中，输出到控制台的值是 42，而不是 43。doIncrement 方法递增的是参数 (arg) 的副本，而不是原始参数，如下所示：

```csharp
static void doIncrement(int param)
{
    param++;
}

static void Main()
{
    int arg = 42;
    doIncrement(arg);
    Console.WriteLine(arg); // writes 42, not 43
}
```

在前一练习中，你了解到，如果方法的参数是引用类型，则使用该参数所做的任何更改都会更改传入参数所引用的数据。关键点在于：尽管被引用的数据发生了变化，但作为参数传入的参数本身并未改变。它仍然引用同一个对象。换句话说，虽然可以通过参数修改参数所引用的对象，但无法修改参数本身——例如，将其设置为引用完全不同的对象。大多数情况下，这种保证非常有用，有助于减少程序中的错误数量。不过，偶尔你可能希望编写一个确实需要修改参数的方法。C# 提供了 ref 和 out 关键字，以便你可以执行此操作。

## 创建 ref 参数

如果在参数前加上 ref 关键字，C# 编译器将生成代码，传递实际参数的引用，而不是参数的副本。使用 ref 参数时，你对参数所做的任何操作也会作用于原始参数，因为参数和参数引用相同的数据。

当将参数作为 ref 参数传递时，你也必须在参数前加上 ref 关键字。这种语法为程序员提供了有用的视觉提示，表明参数可能会更改。以下是前面的示例，这次已修改为使用 ref 关键字：

```csharp
static void DoIncrement(ref int param) // using ref
{
    param++;
}
```

```csharp
static void Main()
{
    int arg = 42;
    DoIncrement(ref arg); // using ref
    Console.WriteLine(arg); // writes 43
}
```

这次，DoIncrement 方法接收的是原始参数的引用，而不是副本，因此方法使用此引用所做的任何更改都会实际更改原始值。这就是为什么控制台上显示的值是 43。

请记住，C# 强制执行一项规则：在读取变量之前，必须先为其赋值。此规则也适用于方法参数；即使参数定义为 ref 参数，也不能将未初始化的值作为参数传递给方法。例如，在以下示例中，arg 未初始化，因此此代码无法编译。这种失败的原因是，DoIncrement 方法中的语句 param++; 实际上是语句 arg++; 的别名，而此操作仅在 arg 具有定义值时才允许：

```csharp
static void DoIncrement(ref int param)
{
    param++;
}
```

```csharp
static void Main()
{
    int arg; // not initialized
    DoIncrement(ref arg);
    Console.WriteLine(arg);
}
```

## 创建 out 参数

编译器会检查 ref 参数在调用方法之前是否已赋值。不过，有时你可能希望方法本身来初始化参数。你可以使用 out 关键字来实现这一点。

out 关键字在语法上与 ref 关键字相似。你可以在参数前加上 out 关键字，使参数成为参数的别名。与使用 ref 时一样，你对参数所做的任何操作也会作用于原始参数。当将参数传递给 out 参数时，你也必须在参数前加上 out 关键字。

关键字 out 是 output 的缩写。当将 out 参数传递给方法时，方法必须在完成或返回之前为其赋值，如以下示例所示：

```csharp
static void doInitialize(out int param)
{
    param = 42; // Initialize param before finishing
}
```

以下示例无法编译，因为 doInitialize 未为 param 赋值：

```csharp
static void doInitialize(out int param)
{
    // Do nothing
}
```

由于 out 参数必须由方法赋值，因此你可以在不初始化其参数的情况下调用方法。例如，以下代码调用 doInitialize 来初始化变量 arg，然后在控制台上显示它：

```csharp
static void doInitialize(out int param)
{
    param = 42;
}

static void Main()
{
    int arg; // not initialized
    doInitialize(out arg); // legal
    Console.WriteLine(arg); // writes 42
}
```

注意 你可以将 out 变量的声明与其作为参数的使用合并，而不是分别执行这些任务。例如，你可以将前一示例中 Main 方法的前两条语句替换为这一行代码：doInitialize(out int arg);

在下一练习中，你将练习使用 ref 参数。

## 使用 ref 参数

- 1. 返回 Visual Studio 2022 中的 Parameters 项目。
- 2. 在“代码和文本编辑器”窗口中显示 Pass.cs 文件。





- 3. 修改 Value 方法以接受其参数作为 ref 参数。

The Value method should look like this:

```
class Pass
{
    public static void Value(ref int param)
    {
        param = 42;
    }
    ...
}
```

- 4. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。

- 5. 取消前四条语句的注释。

请注意，doWork 方法的第三条语句 Pass.Value(i) 指示一个错误。该错误发生是因为 Value 方法现在期望一个 ref 参数。

- 6. 编辑此语句，使 Pass.Value 方法调用将其参数作为 ref 参数传递。

> > 注意 保留创建和测试 WrappedInt 对象的四条语句，保持原样。

The doWork method should now look like this:

```
class Program
{
    static void doWork()
    {
        int i = 0;
        Console.WriteLine(i);
        Pass.Value(ref i);
        Console.WriteLine(i);
        ...
    }
}
```

- 7. 在“调试”菜单上，选择“启动但不调试”以生成并运行程序。

这次，写入控制台窗口的前两个值是 0 和 42。此结果表明对 Pass.Value 方法的调用已成功修改了实参 i。

- 8. 按 Enter 关闭应用程序并返回到 Visual Studio 2022。

> > 注意 可以在引用类型参数和值类型参数上使用 ref 和 out 修饰符。效果相同：参数成为实参的别名。

## 计算机内存的组织方式

计算机使用内存来保存正在执行的程序以及这些程序使用的数据。要理解值类型和引用类型之间的差异，了解内存中数据的组织方式很有帮助。

C# 所使用的操作系统和语言运行时经常将用于保存数据的内存划分为两个独立区域，每个区域以不同的方式进行管理。这两个内存区域传统上称为栈和堆。栈和堆服务于不同的目的：

- 调用方法时，其参数和局部变量所需的内存从栈中获取。当方法完成（因为它返回或引发异常）时，为参数和局部变量获取的内存会自动释放回栈，以便在调用另一个方法时再次可用。栈上的方法参数和局部变量具有明确定义的生命周期：它们在方法开始时创建，并在方法完成后立即消失。

相同的生命周期适用于由大括号括起来的任何代码块中定义的变量。在以下代码示例中，变量 i 在 while 循环体开始时创建，但在 while 循环完成后消失，执行继续在右大括号之后：

```
while (...)
{
    int i = ...; // i is created on the stack here
    ...
}
// i disappears from the stack here
```

- 使用 new 关键字创建对象（类的实例）时，构建对象所需的内存从堆中获取。您已了解，可以使用引用变量从多个位置引用同一个对象。当对象的最后一个引用消失时，对象使用的内存会再次可用（尽管可能不会立即回收）。因此，在堆上创建的对象具有更不确定的生命周期；对象通过 new 关键字创建，但在删除对象的最后一个引用后的一段时间才会消失。第 14 章将更详细地讨论如何回收堆内存。

> **注意** 所有值类型都在栈上创建。默认情况下，引用类型（对象）在堆上创建，尽管引用本身在栈上。（此规则有一些例外，您将在后面的章节中了解。）可空对象实际上是引用类型，并且在堆上创建。

*栈* 和 *堆* 的名称来源于运行时管理内存的方式：

- 栈内存的组织方式就像整齐堆叠在一起的盒子。调用方法时，每个参数都放在一个盒子中，该盒子被添加到栈顶。每个局部变量也同样分配一个盒子，并放在栈上已有的盒子顶部。当方法完成时，可以将其视为从栈中移除一个盒子。
- 堆内存就像房间里散落的一大堆盒子，而不是整齐地堆叠在一起。每个盒子都有一个标签，指示它是否正在使用。创建新对象时，运行时会搜索空盒子并将其分配给对象。对象的引用存储在栈上的局部变量中。运行时会跟踪每个盒子的引用数量。（请记住：两个变量可以引用同一个对象。）当最后一个引用消失时，运行时会将盒子标记为未使用；在将来的某个时间点，它会清空盒子并使其可用。

### 使用栈和堆

现在让我们来看看当名为 Method 的方法被调用时会发生什么：

```
void Method(int param)
{
    Circle c;
    c = new Circle(param);
    ...
}
```

假设传递给 *param* 的实参是值 42。调用方法时，从栈中分配一块内存（仅足够容纳一个 *int*）并用值 42 进行初始化。当执行移动到方法内部时，从栈中分配另一块足够容纳引用（内存地址）的内存，但保持未初始化。这是针对 `Circle` 变量 c 的。接下来，从堆中分配另一块足够容纳 `Circle` 对象的内存。这就是 new 关键字所做的。`Circle` 构造函数运行以将此原始堆内存转换为 `Circle` 对象。对该 `Circle` 对象的引用存储在变量 c 中。以下插图显示了此过程：

![](img/9e8943a8ec32fe260d556824a524bdf0_249_0.png)

此时，您应注意两点：

- 虽然对象存储在堆上，但对对象的引用（变量 c）存储在栈上。
- 堆内存不是无限的。如果堆内存耗尽，new 运算符将引发 OutOfMemoryException 异常，并且不会创建对象。

> 注意 Circle 构造函数也可能引发异常。如果发生这种情况，分配给 Circle 对象的内存将被回收，构造函数返回的值将为 null。

当方法结束时，参数和局部变量超出作用域。为 c 和 param 获取的内存会自动释放回栈。运行时会注意到 Circle 对象不再被引用，并在将来的某个时间点安排由堆回收其内存。（参见第 14 章。）

## System.Object 类

.NET 中最重要的引用类型之一是 System 命名空间中的 Object 类。要充分理解 System.Object 类的重要性，您必须了解继承，这在第 12 章“使用继承”中有所描述。目前，只需接受所有类都是 System.Object 的专用类型，并且可以使用 System.Object 创建可以引用任何引用类型的变量即可。System.Object 是一个非常重要的类，以至于 C# 提供了 object 关键字作为 System.Object 的别名。在代码中，可以使用 object，也可以编写 System.Object。它们的含义相同。

> 提示 使用 object 关键字而不是 System.Object。它更直接，并且与其他作为类同义词的关键字保持一致，例如 string 是 System.String 的同义词，以及第 9 章中介绍的其他关键字。

在以下示例中，变量 c 和 o 都引用同一个 Circle 对象。c 的类型是 Circle，o 的类型是 object（System.Object 的别名）这一事实，实际上为内存中的同一项提供了两种不同的视图。

```
Circle c;
c = new Circle(42);
object o;
o = c;
```

以下图示说明变量 c 和 o 如何引用堆上的同一项：

![](img/9e8943a8ec32fe260d556824a524bdf0_250_0.png)





## 装箱

正如你刚才所见，`object` 类型的变量可以引用任何引用类型的任何项。但是，`object` 类型的变量也可以引用值类型。例如，下面两条语句将变量 i（`int` 类型，一种值类型）初始化为 42，然后将变量 o（`object` 类型，一种引用类型）初始化为 i：

```
int i = 42;
object o = i;
```

第二条语句需要稍加解释，以便理解实际发生了什么。请记住，i 是值类型，且存储在栈上。如果 o 内部的引用直接指向 i，那么该引用将指向栈。但是，引用应该指向堆上的对象。创建指向栈上项的不受控制的引用可能会严重影响运行时的健壮性，并可能产生安全漏洞，因此不允许这样做。因此，运行时从堆上分配一块内存，将整数 i 的值复制到这块内存中，然后让对象 o 引用这个副本。从栈到堆自动复制一项的过程称为装箱。下图显示了结果：

![](img/9e8943a8ec32fe260d556824a524bdf0_251_0.png)

> 重要 如果修改变量 i 的原始值，通过 o 引用的堆上的值不会改变。同样，如果修改堆上的值，变量的原始值也不会改变。

## 拆箱

因为 `object` 类型的变量可以引用值的装箱副本，所以允许你通过该变量访问该装箱值是合理的。你可能希望能够使用简单的赋值语句来访问变量 o 引用的装箱 `int` 值，如下所示：

```
int i = o;
```

但是，如果你尝试这种语法，会得到编译时错误。仔细想想，不能使用 `int i = o;` 语法是相当合理的。毕竟，o 可能引用任何东西，而不仅仅是 `int`。考虑一下如果允许这条语句，下面的代码会发生什么：

```
Circle c = new Circle();
int i = 42;
object o;
o = c; // o refers to a circle
i = o; // what is stored in i?
```

要获取装箱副本的值，必须使用所谓的 *强制类型转换*。这是一种操作，在实际进行复制之前，检查将一种类型的项转换为另一种类型是否安全。

你在对象变量前加上括号内的类型名称，如下例所示：

```
int i = 42;
object o = i; // boxes
i = (int)o; // compiles okay
```

这种强制类型转换的效果很微妙。编译器注意到你在强制类型转换中指定了 `int` 类型。

接下来，编译器生成代码以检查 o 在运行时实际引用的内容。它可能是任何东西。仅仅因为你的强制类型转换说 o 引用一个 `int`，并不意味着它实际上确实如此。如果它确实引用一个装箱的 `int` 且一切匹配，强制类型转换成功，编译器生成的代码从装箱的 `int` 中提取值并将其复制到 i。（在此示例中，装箱的值随后存储在 i 中。）这称为 *拆箱*。下图显示了正在发生的情况：

![](img/9e8943a8ec32fe260d556824a524bdf0_252_0.png)

另一方面，如果 o 不引用装箱的 `int`，则会发生类型不匹配，导致强制类型转换失败。编译器生成的代码在运行时抛出 InvalidCastException 异常。下面是一个失败的拆箱强制类型转换示例：

```
Circle c = new Circle(42);
object o = c; // doesn't box because Circle is a reference variable
int i = (int)o; // compiles okay but throws an exception at runtime
```

下图说明了这种情况：

![](img/9e8943a8ec32fe260d556824a524bdf0_252_1.png)

你将在后续练习中使用装箱和拆箱。请记住，装箱和拆箱是昂贵的操作，因为需要进行大量检查，并且需要分配额外的堆内存。装箱有其用途，但使用不当会严重影响程序的性能。你将在第 17 章“泛型介绍”中看到装箱的替代方案。

## 安全地进行强制类型转换

通过使用强制类型转换，你可以指定，据你认为，对象引用的数据具有特定类型，并且使用该类型引用对象是安全的。这里的关键短语是“据你认为”。C# 编译器不会检查是否如此，但运行时会检查。如果内存中对象的类型与强制类型转换不匹配，运行时将抛出 InvalidCastException，如前一节所述。你应该做好准备，在发生这种情况时捕获此异常并适当处理。

但是，如果对象的类型不是你预期的类型，捕获异常并尝试恢复是一种相当笨拙的方法。C# 提供了另外两个非常有用的运算符，可以帮助你以更优雅的方式执行强制类型转换：is 和 as 运算符。

### is 运算符

你之前在检查 null 值时见过 is 运算符，但它实际上允许你检查任何引用对象的类型。你可以使用 is 运算符来验证对象的类型是否符合你的预期，如下所示：

```
var wi = new WrappedInt();
...
object o = wi;
if (o is WrappedInt)
{
    WrappedInt temp = (WrappedInt)o; // This is safe; o is a WrappedInt
    ...
}
```

is 运算符有两个操作数：左侧是对对象的引用，右侧是类型名称（或 null）。如果左侧引用的对象类型与 is 运算符指定的类型匹配，则结果为 true；否则，结果为 false。前面的代码仅在知道强制类型转换会成功时，才尝试将对象变量 o 的引用进行强制类型转换。

is 运算符的另一种形式允许你通过合并类型检查和赋值来缩写此代码，如下所示：

```
WrappedInt wi = new WrappedInt();
...
object o = wi;
...
if (o is WrappedInt temp)
{
    ... // Use temp here
}
```

在此示例中，如果 WrappedInt 类型的测试成功，is 运算符会创建一个新的引用变量（名为 temp），并将其赋值为指向 WrappedInt 对象的引用。

### as 运算符

as 运算符的作用与 is 类似，但方式稍有删减。你使用 as 运算符如下：

```
WrappedInt wi = new WrappedInt();
...
object o = wi;
WrappedInt temp = o as WrappedInt;
if (temp is not null)
{
    ... // Cast was successful
}
```

与 is 运算符一样，as 运算符以对象和类型作为其操作数。运行时尝试将对象强制类型转换为指定类型。如果强制类型转换成功，则返回结果，在此示例中，结果被赋值给 WrappedInt 变量 temp。如果强制类型转换不成功，as 运算符的结果为 null 值，并将其赋值给 temp。

> 注意 关于 is 和 as 运算符的内容不仅限于此；第 12 章将更详细地讨论它们。

### 再谈 switch 语句

如果你需要将引用与多种类型进行比较，可以使用一系列 if...else 语句配合 is 运算符。下面的示例假设你已定义 Circle、Square 和 Triangle 类。构造函数以几何图形的半径（radius）或边长（side）作为参数：

```
var c = new Circle(42);    // Circle of radius 42
var s = new Square(55);    // Square of side 55
var t = new Triangle(33);  // Equilateral triangle of side 33
...
object o = s;
if (o is Circle myCircle)
{
    ... // o is a Circle, a reference is available in myCircle
}
else if (o is Square mySquare)
{
    ... // o is a Square, a reference is available in mySquare
}
else if (o is Triangle myTriangle)
{
    ... // o is a Triangle, a reference is available in myTriangle
}
```

与任何冗长的 if...else 语句集一样，这种方法很快会变得笨拙且难以阅读。幸运的是，你可以在这种情况下使用 switch 语句，如下所示：

```
switch (o)
{
    case Circle myCircle:
        ... // o is a Circle, a reference is available in myCircle
        break;

    case Square mySquare:
        ... // o is a Square, a reference is available in mySquare
        break;

    case Triangle myTriangle:
        ... // o is a Triangle, a reference is available in myTriangle
        break;

    default:
        throw new ArgumentException("variable is not a recognized shape");
        break;
}
```

在两个示例中（使用 is 运算符和 switch 语句），创建的变量（myCircle、mySquare 和 myTriangle）的作用域限于相应的 if 块或 case 块内的代码。

switch 语句中的 case 选择器也支持 when 表达式，你可以使用它来进一步限定选择 case 的情况。例如，下面的 switch 语句显示匹配不同大小几何图形的 case 选择器：

```
switch (o)
{
    case Circle myCircle when myCircle.Radius > 10:
        ...
        break;

    case Square mySquare when mySquare.SideLength == 100:
        ...
        ...
}
```



## 指针和不安全代码

此侧边栏仅供您参考，面向熟悉 C 或 C++ 的开发人员。如果您是编程新手，可以随意忽略此信息。

如果您已经使用 C 或 C++ 等语言编写过程序，那么本章中关于对象引用的大部分讨论可能会让您感到熟悉，因为这两种语言都有一种提供类似功能的构造：指针。指针是一个变量，它保存内存中（在堆或栈上）某个项的地址或对该项的引用。

使用特殊语法将变量标识为指针。例如，以下语句将变量 pi 声明为指向整数的指针：

```
int *pi;
```

虽然变量 pi 被声明为指针，但在初始化之前它实际上并不指向任何位置。例如，要使用 pi 指向整数变量 i，可以使用以下语句和取地址运算符 (&)，该运算符返回变量的地址：

```
int *pi;
int i = 99;
...
pi = &i;
```

您可以像这样通过指针变量 pi 访问和修改变量 i 中保存的值：

```
*pi = 100;
```

此代码将变量 i 的值更新为 100，因为 pi 指向与变量 i 相同的内存位置。

开发人员在学习 C 和 C++ 时遇到的主要问题之一是理解指针使用的语法。* 运算符至少有两种含义（除了作为算术乘法运算符之外），并且关于何时使用 & 而不是 * 往往存在很大混淆。

指针的另一个问题是，很容易指向无效位置，或者根本忘记指向任何位置，然后尝试引用所指向的数据。结果要么是垃圾数据，要么是程序因错误而失败，因为操作系统检测到尝试访问内存中的非法地址。

最后，许多现有系统中存在几种由指针管理不当导致的安全缺陷。某些环境（非 Windows）未能强制执行检查，即指针不得引用属于另一个进程的内存，这为机密数据可能被泄露打开了可能性。

引用变量被添加到 C# 中以避免所有这些问题。如果您确实想这样做，可以继续在 C# 中使用指针，但必须将代码标记为 unsafe。unsafe 关键字可用于标记一段代码或整个方法，如下所示：

```
public static void Main(string [] args)
{
    int x = 99, y = 100;
    unsafe
    {
        swap(&x, &y);
    }
    Console.WriteLine($"x is now {x}, y is now {y}");
}
```

```
public static unsafe void swap(int *a, int *b)
{
    int temp;
    temp = *a;
    *a = *b;
    *b = temp;
}
```

编译包含不安全代码的程序时，必须在生成项目时指定 Allow Unsafe Code 选项。为此，请在解决方案资源管理器中右键单击项目，然后选择“属性”。在“属性”窗口中，选择“生成”选项卡，选择“允许不安全代码”，然后在“文件”菜单上选择“全部保存”。

![](img/9e8943a8ec32fe260d556824a524bdf0_257_0.png)

不安全代码也会影响内存的管理方式。在不安全代码中创建的对象被称为非托管对象。虽然需要以这种方式访问内存的情况并不常见，但您可能会遇到此类情况，尤其是在编写需要执行某些低级 Windows 操作的代码时。

您将在第 14 章中详细了解使用访问非托管内存的代码的影响。

## 摘要

在本章中，您了解了直接在栈上保存其值的值类型与间接引用堆上其对象的引用类型之间的一些重要区别。您还了解了如何在方法参数上使用 ref 和 out 关键字来访问参数。您了解了将值（例如 int 42）赋给 System.Object 类的变量会在堆上创建该值的装箱副本，并导致 System.Object 变量引用此装箱副本。您还了解了将值类型变量（例如 int）从 System.Object 类的变量赋值会将 System.Object 类中的值从 int 使用的内存中复制（或取消装箱）。

- 如果您想继续学习下一章，请保持 Visual Studio 2022 运行并转到第 9 章。
- 如果您想现在退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到“保存”对话框，请选择“是”并保存项目。

## 快速参考

| 要执行的操作 | 操作方法 |
| --- | --- |
| 复制值类型变量 | 直接复制即可。因为变量是值类型，您将拥有相同值的两个副本。例如：
int i = 42;
int copy1 = i; |
| 复制引用类型变量 | 直接复制即可。因为变量是引用类型，您将拥有指向同一对象的两个引用。例如：
Circle c = new Circle(42);
Circle refc = c; |
| 声明可以保存值类型或 null 值的变量 | 使用类型的 ? 修饰符声明变量。例如：
int? i = null; |
| 将参数传递给 ref 参数 | 在参数前加上 ref 关键字。这会使参数成为实际参数的别名，而不是参数的副本。方法可以更改参数的值，此更改会应用于实际参数，而不是应用于参数的本地副本。
static void Main()
{
    int arg = 42;
    dowork(ref arg);
    Console.WriteLine(arg);
} |
| 将参数传递给 out 参数 | 在参数前加上 out 关键字。这会使参数成为实际参数的别名，而不是参数的副本。方法必须为参数赋值，此值会应用于实际参数。例如：
static void Main()
{
    int arg;
    dowork(out arg);
    Console.WriteLine(arg);
} |
| 装箱值 | 使用值初始化或赋给 object 类型的变量。例如：
object o = 42; |
| 取消装箱值 | 将引用装箱值的对象引用强制转换为值变量的类型。
例如：
int i = (int)o; |
| 安全地强制转换对象 | 使用 is 运算符测试强制转换是否有效。例如：
WrappedInt wi = new WrappedInt();
...
object o = wi;
if (o is WrappedInt temp)
{
    ...
}
或者，使用 as 运算符执行强制转换，并测试结果是否为 null。
例如：
WrappedInt wi = new WrappedInt();
...
object o = wi;
WrappedInt temp = o as WrappedInt;
if (temp != null)
{
... |

## 使用枚举和结构创建值类型

完成本章后，您将能够：

- 声明枚举类型并创建枚举变量。
- 声明结构类型并创建结构变量。
- 解释结构与类之间的行为差异。

第 8 章“了解值和引用”介绍了 Microsoft Visual C# 中存在的两种基本类型：值类型和引用类型。请回顾，值类型变量直接在栈上保存其值，而引用类型变量保存对堆上对象的引用。第 7 章“创建和管理类和对象”演示了如何通过定义类来创建自己的引用类型。在本章中，您将学习如何创建自己的值类型。

C# 支持两种值类型：枚举和结构。我们将逐一介绍它们。

## 使用枚举

假设您想在程序中表示一年四季。您可以使用整数 0、1、2 和 3 分别表示春季、夏季、秋季和冬季。这种系统可行，但不够直观。如果在代码中使用整数值 0，则不明显某个特定的 0 代表春季。这也不是一个非常健壮的解决方案。例如，如果您声明一个名为 season 的 int 变量，没有什么能阻止您将其赋为 0、1、2 或 3 集合之外的任何合法整数值。C# 提供了一个更好的解决方案：您可以创建一个枚举（有时称为 enum 类型），其值限于一组符号名称。

## 声明枚举

您使用 enum 关键字后跟一组用大括号括起来的符号来定义枚举，这些符号标识类型可以具有的合法值。以下是如何声明名为 Season 的枚举，其字面值限于名称 Spring、Summer、Fall 和 Winter：

```
enum Season { Spring, Summer, Fall, Winter }
```





## 使用枚举

声明枚举后，可以像使用任何其他类型一样使用它。如果枚举名为 Season，则可以创建类型为 Season 的变量、类型为 Season 的字段和类型为 Season 的参数，如本示例所示：

```
enum Season { Spring, Summer, Fall, Winter }
class Example
{
    public void Method(Season parameter) // method parameter example
    {
        Season localVariable; // local variable example
        ...
    }
    private Season currentSeason; // field example
}
```

在读取枚举变量的值之前，必须为其赋值。只能将枚举定义的值赋给枚举变量，如下所示：

```
Season colorful = Season.Fall;
Console.WriteLine(colorful); // writes out 'Fall'
```

> Note 与所有值类型一样，可以使用 ? 修饰符创建枚举变量的可空版本。然后可以将 null 值以及枚举定义的值赋给该变量：
> Season? colorful = null;

请注意，必须编写 Season.Fall 而不能只写 Fall。所有枚举字面量名称都由其枚举类型限定，这样不同的枚举就可以包含同名的字面量。

另外，请注意，使用 Console.WriteLine 显示枚举变量时，编译器会生成代码，输出与变量值匹配的字面量的名称。如果需要，可以使用所有枚举都自动包含的内置 ToString 方法，将枚举变量显式转换为表示其当前值的字符串，如下示例所示：

```
string name = colorful.ToString();
Console.WriteLine(name); // also writes out 'Fall'
```

可以在枚举变量上使用许多用于整数变量的标准运算符（按位运算符和移位运算符除外，这些内容在第 16 章“处理二进制数据和使用索引”中介绍）。例如，可以使用相等运算符 (==) 比较同类型的两个枚举变量是否相等，甚至可以对枚举变量进行算术运算——尽管结果可能并不总是有意义！

## 选择枚举字面量值

在内部，枚举类型将整数值与枚举的每个元素关联。默认情况下，编号从第一个元素的 0 开始，并以 1 为步长递增。

可以获取枚举变量的基础整数值。为此，必须将其强制转换为其基础类型。第 8 章关于拆箱的讨论说明，只要转换有效且有意义，强制转换类型就会将数据从一种类型转换为另一种类型。

以下代码示例输出值 2 而不是单词 Fall（请记住，在 Season 枚举中，Spring 是 0，Summer 是 1，Fall 是 2，Winter 是 3）：

```
enum Season { Spring, Summer, Fall, Winter }
...
Season colorful = Season.Fall;
Console.WriteLine((int)colorful); // writes out '2'
```

如果愿意，可以将特定整数常量（例如 1）与枚举字面量（例如 Spring）关联，如下示例所示：

```
enum Season { Spring = 1, Summer, Fall, Winter }
```

> **重要** 用于初始化枚举字面量的整数值必须是编译时常量值（例如 1）。

如果没有显式为枚举字面量指定常量整数值，编译器会将其赋值为比前一个枚举字面量的值大 1 的值，但第一个枚举字面量除外，编译器会为其赋予默认值 0。在前面的示例中，Spring、Summer、Fall 和 Winter 的基础值现在分别为 1、2、3 和 4。

允许为多个枚举字面量指定相同的基础值。例如，在英国，fall 被称为 autumn。可以按以下方式同时兼顾两种文化：

```
enum Season { Spring, Summer, Fall, Autumn = Fall, Winter }
```

## 选择枚举的基础类型

声明枚举时，枚举字面量会被赋予 int 类型的值。也可以选择将枚举基于不同的基础整数类型。例如，要声明 Season 的基础类型为 short 而非 int，可以这样写：

```
enum Season : short { Spring, Summer, Fall, Winter }
```

使用 short 的主要原因是节省内存；int 占用的内存比 short 多，如果不需要 int 提供的完整值范围，使用较小的数据类型是有意义的。

可以将枚举基于八种整数类型中的任意一种：byte、sbyte、short、ushort、int、uint、long 或 ulong。所有枚举字面量的值都必须在所选基础类型的范围内。例如，如果将枚举基于 byte 数据类型，最多可以有 256 个字面量（从 0 开始）。

既然你知道如何声明枚举，下一步就是使用它。在以下练习中，你将使用控制台应用程序来声明和使用表示一年中月份的枚举。

## 创建和使用枚举

- 1. 如果 Microsoft Visual Studio 2022 未在运行，请启动它。
- 2. 打开 **StructsAndEnums** 解决方案，该解决方案位于 **Documents** 文件夹中的 **\\Microsoft Press\\VCBS\\Chapter 9\\StructsAndEnums** 文件夹中。
- 3. 在“代码和文本编辑器”窗口中，显示 Month.cs 文件。除名为 StructsAndEnums 的命名空间的声明和一个 // TODO: 注释外，源文件为空。
- 4. 将 // TODO: 注释替换为 StructsAndEnums 命名空间内名为 Month 的枚举，如以下代码所示。此枚举模拟一年中的月份。Month 的 12 个枚举字面量为 January 到 December。

```
namespace StructsAndEnums
{
    enum Month
    {
        January, February, March, April,
        May, June, July, August,
        September, October, November, December
    }
}
```

- 5. 在“代码和文本编辑器”窗口中，显示 Program.cs 文件。与前几章的练习一样，Main 方法调用 dowork 方法并捕获发生的任何异常。
- 6. 在“代码和文本编辑器”窗口中，向 dowork 方法添加一条语句，声明名为 first 且类型为 Month 的变量，并将其初始化为 Month.January。再添加一条语句，将 first 变量的值写入控制台。dowork 方法应如下所示：

```
static void dowork()
{
    Month first = Month.January;
    Console.WriteLine(first);
}
```

注意 在键入 Month 后面的句点时，Microsoft IntelliSense 会自动显示 Month 枚举中的所有值。

- 7. 在 **“调试”** 菜单上，选择 **“启动但不调试”**。

Visual Studio 2022 生成并运行程序。确认控制台中写出了单词 January。

- 8. 按 **Enter** 键关闭程序并返回到 Visual Studio 2022 编程环境。
- 9. 向 dowork 方法添加两条语句，以递增 first 变量并将其新值显示到控制台，如下所示：

```csharp
static void dowork()
{
    Month first = Month.January;
    Console.WriteLine(first);
    first++;
    Console.WriteLine(first);
}
```

- 10. 在 **“调试”** 菜单上，选择 **“启动但不调试”**。

Visual Studio 2022 生成并运行程序。确认控制台中写出了单词 January 和 February。

请注意，对枚举变量执行数学运算（例如递增运算）会更改变量的内部整数值。当将变量写入控制台时，会显示相应的枚举值。

- 11. 按 **Enter** 键关闭程序并返回到 Visual Studio 2022 编程环境。
- 12. 修改 dowork 方法中的第一条语句，以将 first 变量初始化为 Month.December，如下所示：

```csharp
static void dowork()
{
    Month first = Month.December;
    Console.WriteLine(first);
    first--;
    Console.WriteLine(first);
}
```

- 13. 在 **“调试”** 菜单上，选择 **“启动但不调试”**。

Visual Studio 2022 生成并运行程序。这次，控制台中写出了单词 December，后跟数字 12。





虽然可以对枚举进行算术运算，但如果运算结果超出枚举定义的值范围，运行时所能做的就是将变量的值解释为相应的整数值。

- 14. 按 Enter 关闭程序并返回到 Visual Studio 2022 编程环境。

## 使用结构体

第 8 章说明，类定义的引用类型始终在堆上创建。在某些情况下，类包含的数据如此之少，以至于管理堆的开销变得不成比例。在这些情况下，最好将类型定义为结构体。结构体是值类型。因为结构体存储在栈上，只要结构体大小合理，内存管理开销通常会降低。与类一样，结构体可以拥有自己的字段、方法和构造函数（本章后面将讨论一个重要例外）。

## 常见结构体类型

你可能没有意识到，但你已经在本书的前面练习中使用过结构体了。例如，元组实际上是 System.ValueTuple 结构体的示例。更有趣的是，在 C# 中，基本数值类型 int、long 和 float 分别是结构体 System.Int32、System.Int64 和 System.Single 的别名。这些结构体拥有字段和方法，你实际上可以在这些类型的变量和字面量上调用方法。例如，所有这些结构体都提供一个 ToString 方法，可将数值转换为其字符串表示形式。以下语句在 C# 中都是合法的：

```
int i = 55;
Console.WriteLine(i.ToString());
Console.WriteLine(55.ToString());

float f = 98.765F;
Console.WriteLine(f.ToString());
Console.WriteLine(98.765F.ToString());

Console.WriteLine((500, 600).ToString()); // (500, 600) is a constant tuple
```

你不常看到这种 ToString 方法的用法，因为 Console.WriteLine 方法会在需要时自动调用它。更常见的是使用这些结构体公开的一些静态方法。例如，在前面的章节中，你使用过静态 int.Parse 方法将字符串转换为相应的整数值。你实际做的是调用 Int32 结构体的 Parse 方法：

```
string s = "42";
int i = int.Parse(s); // exactly the same as Int32.Parse
```

这些结构体还包含一些有用的静态字段。例如，Int32.MaxValue 是 int 可以容纳的最大值，Int32.MinValue 是可以存储在 int 中的最小值。

下表显示了 C# 中的基本类型及其在 .NET 中的等效类型。请注意，string 和 object 类型是类（引用类型），而不是结构体。

| 关键字 | 等效类型 | 类或结构体 |
|---|---|---|
| bool | System.Boolean | 结构体 |
| byte | System.Byte | 结构体 |
| decimal | System.Decimal | 结构体 |
| double | System.Double | 结构体 |
| float | System.Single | 结构体 |
| int | System.Int32 | 结构体 |
| long | System.Int64 | 结构体 |
| object | System.Object | 类 |
| sbyte | System.SByte | 结构体 |
| short | System.Int16 | 结构体 |
| string | System.String | 类 |
| uint | System.UInt32 | 结构体 |
| ulong | System.UInt64 | 结构体 |
| ushort | System.UInt16 | 结构体 |

## 声明结构体

要声明自己的结构体类型，请使用 struct 关键字，后跟类型名称，然后将结构体主体括在开括号和闭括号之间。从语法上讲，此过程与声明类类似。例如，下面是一个名为 Time 的结构体，它包含三个名为 hours、minutes 和 seconds 的公共 int 字段：

```
struct Time
{
    public int hours, minutes, seconds;
}
```

与类一样，在大多数情况下，不建议将结构体的字段设为公共；无法控制公共字段中保存的值。例如，任何人都可以将 minutes 或 seconds 的值设置为大于 60 的值。更好的做法是将字段设为私有，并为结构体提供构造函数和方法来初始化和操作这些字段，如本示例所示：

```
struct Time
{
    private int hours, minutes, seconds;
    ...
    public Time(int hh, int mm, int ss)
    {
        this.hours = hh % 24;
        this.minutes = mm % 60;
        this.seconds = ss % 60;
    }
}

public int Hours()
{
    return this.hours;
}
}
```

**注意** 默认情况下，你不能在自己的结构体类型上使用许多常用运算符。例如，不能使用相等运算符 (==) 或不等运算符 (!=) 来比较结构体类型变量。但是，可以使用所有结构体公开的内置 Equals() 方法来比较结构体类型变量。你也可以为自己的结构体类型显式声明和实现运算符。第 21 章“使用查询表达式查询内存中的数据”中介绍了此语法。

当你复制值类型变量时，会得到值的两个副本。相比之下，当你复制引用类型变量时，会得到指向同一对象的两个引用。总之，对于小型数据值，如果复制值的效率与复制地址一样或几乎一样高效，则使用结构体；对于太大而无法高效复制的更复杂数据，则使用类。

**提示** 使用结构体来实现简单概念，其主要特征是其值而非所提供的功能。

## 了解结构体与类之间的差异

结构体和类在语法上相似，但存在一些重要差异。让我们来看看其中的一些差异：

- 不能为结构体声明默认构造函数（无参数的构造函数）。如果 Time 是类，以下示例可以编译，但因为 Time 是结构体，所以不能：

```
struct Time
{
    public Time() { ... } // compile-time error
    ...
}
```

你不能为结构体声明自己的默认构造函数，因为编译器 *始终* 会生成一个。在类中，编译器仅在你自己未编写构造函数时才合成默认构造函数。编译器为结构体生成的默认构造函数始终将字段设置为 0、false 或 null——与类一样。因此，你应确保由默认构造函数创建的结构体值行为合理，并且这些默认值说得通。这有一些影响，你将在下一个练习中探讨。

你可以通过提供非默认构造函数将字段初始化为不同的值。但是，这样做时，你的非默认构造函数必须显式初始化结构体中的所有字段；默认初始化不再发生。如果未这样做，你会得到编译时错误。例如，如果 Time 是类，以下示例可以编译并悄悄将 seconds 初始化为 0，但因为 Time 是结构体，所以编译失败：

```
struct Time
{
    private int hours, minutes, seconds;

    public Time(int hh, int mm)
    {
        ...
        this.hours = hh;
        this.minutes = mm;
    } // compile-time error: seconds not initialized
}
```

- 在类中，可以在声明处初始化实例字段；在结构体中，不能。如果 Time 是类，以下示例可以编译，但因为 Time 是结构体，所以会导致编译时错误：

```
struct Time
{
    private int hours = 0; // compile-time error
    private int minutes; private int seconds;
    ...
}
```

下表总结了结构体与类之间的主要差异：

| 问题 | 结构体 | 类 |
| :--- | :--- | :--- |
| 它是值类型还是引用类型？ | 结构体是值类型。 | 类是引用类型。 |
| 实例位于栈上还是堆上？ | 结构体实例称为 *值*，通常位于栈上（请参阅以下注释）。 | 类实例称为 *对象*，通常位于堆上。 |
| 可以声明默认构造函数吗？ | 否 | 是 |
| 如果声明自己的构造函数，编译器是否仍会生成默认构造函数？ | 是 | 否 |
| 如果在自己的构造函数中未初始化字段，编译器是否会自动为你初始化它？ | 否 | 是 |
| 是否允许在声明处初始化实例字段？ | 否 | 是 |





> 注意 有些情况下，结构体会在堆上而非栈上创建。这种情况最常见于类声明的字段为结构体类型时。当创建此类类的对象时，结构体的内存作为对象的一部分在堆上分配，而不是单独在栈上分配。

类与结构体在继承方面还有其他差异。这些差异在第 12 章“使用继承”中介绍。

## 声明结构体变量

定义结构体类型后，可以像使用其他任何类型一样使用它。例如，如果已定义 Time 结构体，则可以创建 Time 类型的变量、字段和参数，如本示例所示：

```
struct Time
{
    private int hours, minutes, seconds;
    ...
}

class Example
{
    private Time currentTime;

    public void Method(Time parameter)
    {
        Time localVariable;
        ...
    }
}
```

> 注意 与枚举一样，可以使用 ? 修饰符创建结构体变量的可空版本。然后可以将 null 值赋给该变量，如下所示：

```
Time? currentTime = null;
```

## 了解结构体初始化

本章前面介绍了如何使用构造函数初始化结构体中的字段。如果调用构造函数，前面描述的各项规则可保证结构体中的所有字段都已初始化：

```
var now = new Time();
```

下图描绘了此结构体中字段的状态：

![](img/9e8943a8ec32fe260d556824a524bdf0_270_0.png)

但是，由于结构体是值类型，也可以不调用构造函数创建结构体变量，如下示例所示：

```
Time now;
```

这次，变量已创建，但其字段保持未初始化状态。下图描绘了 now 变量中字段的状态。任何尝试读取结构体或访问这些字段中值的操作都会导致编译器错误“Use of unassigned local variable。”

![](img/9e8943a8ec32fe260d556824a524bdf0_270_1.png)

> 在两种情况下，now 变量都在栈上创建。

如果编写了自己的结构体构造函数，也可以使用它来初始化结构体变量。如前面在本章中所述，结构体构造函数必须始终显式初始化其所有字段。例如：

```
struct Time
{
    private int hours, minutes, seconds;
    ...
    public Time(int hh, int mm)
    {
        hours = hh;
        minutes = mm;
        seconds = 0;
    }
}
```

下示例通过调用用户定义的构造函数来初始化 now：

```
Time now = new Time(12, 30);
```

![](img/9e8943a8ec32fe260d556824a524bdf0_271_0.png)

是时候将这些知识付诸实践了。在下面的练习中，你将创建并使用一个结构体来表示日期。

## 创建和使用结构体类型

- 1. 在 StructsAndEnums 项目中，在“代码和文本编辑器”窗口中显示 Date.cs 文件。
- 2. 将 StructsAndEnums 命名空间内的 // TODO: 注释替换为名为 Date 的结构体。

此结构体应包含三个私有字段：一个名为 year 且类型为 int 的字段，一个名为 month 且类型为 Month 的字段（使用前面练习中创建的枚举），以及一个名为 day 且类型为 int 的字段。Date 结构体应完全如下所示：

```
struct Date
{
    private int year;
    private Month month;
    private int day;
}
```

考虑编译器将为 Date 生成的默认构造函数。此构造函数将 year 设置为 0，将 month 设置为 0（1 月的值），将 day 设置为 0。年份值 0 无效（因为不存在公元 0 年），日值 0 也无效（因为每个月从第 1 天开始）。解决此问题的一种方法是通过实现 Date 结构体来转换年份和日值，使得当 year 字段持有值 Y 时，该值表示年份 Y + 1900（如果你愿意，可以选择不同的世纪，但我生命中大多数重要事件都发生在上个世纪），而当 day 字段持有值 D 时，该值表示日期 D + 1。然后，默认构造函数将把三个字段设置为表示日期 1900 年 1 月 1 日的值。

如果可以重写默认构造函数并编写自己的构造函数，这将不是问题，因为你可以直接将 year 和 day 字段初始化为有效值。但是，你无法这样做，因此必须在结构体中实现逻辑，将编译器生成的默认值转换为问题域中有意义的值。

虽然无法重写默认构造函数，但定义非默认构造函数仍然是良好做法，以允许用户显式将结构体中的字段初始化为有意义的非默认值。

- 3. 向 Date 结构体添加一个公共构造函数。此构造函数应接受三个参数：一个名为 ccyy 的 int 用于年份，一个名为 mm 的 Month 用于月份，以及一个名为 dd 的 int 用于日期。使用这三个参数初始化相应的字段。值为 Y 的 year 字段表示年份 Y + 1900，因此必须将 year 字段初始化为 ccyy - 1900。值为 D 的 day 字段表示日期 D + 1，因此需要将 day 字段初始化为 dd - 1。

Date 结构体现在应如下所示（构造函数以粗体显示）：

```
struct Date
{
    private int year;
    private Month month;
    private int day;

    public Date(int ccyy, Month mm, int dd)
    {
        this.year = ccyy - 1900;
        this.month = mm;
        this.day = dd - 1;
    }
}
```

- 4. 在构造函数之后向 Date 结构体添加一个名为 ToString 的公共方法。此方法不接受参数，并返回日期的字符串表示形式。请记住，year 字段的值表示年份 + 1900，day 字段的值表示日期 + 1。

> 注意 ToString 方法与你迄今所见的方法略有不同。每种类型（包括你定义的结构体和类）都会自动拥有一个 ToString 方法，无论你是否需要。其默认行为是将变量中的数据转换为该数据的字符串表示形式。有时默认行为有意义，有时则不然。例如，为 Date 结构体生成的 ToString 方法的默认行为仅生成字符串 StructsAndEnums.Date。引用 Douglas Adams 所著《The Restaurant at the End of the Universe》（Pan Macmillan, 1980）中 Zaphod Beeblebrox 的话，这是“精明，但乏味”。你需要使用 override 关键字定义此方法的新版本，以重写默认行为。重写方法的主题将在第 12 章中更详细地讨论。

ToString 方法应如下所示：

```
struct Date
{
    ...

    public override string ToString()
    {
        string data = $"{this.month} {this.day + 1} {this.year + 1900}";
        return data;
    }
}
```

在此方法中，你将使用 month 字段值的文本表示形式、表达式 this.day + 1 和表达式 this.year + 1900 构建格式化字符串。ToString 方法将格式化字符串作为其结果返回。

- 5. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。
- 6. 在 doWork 方法中，注释掉四条现有语句。
- 7. 向 doWork 方法添加语句，声明名为 defaultDate 的局部变量，并使用默认 Date 构造函数将其初始化为 Date 值。再向 doWork 添加一条语句，通过调用 Console.WriteLine 在控制台上显示 defaultDate 变量。

![](img/9e8943a8ec32fe260d556824a524bdf0_273_0.png)

> 注意 Console.WriteLine 方法会自动调用其参数的 ToString 方法，以将参数格式化为字符串。

doWork 方法现在应如下所示：

```
static void doWork()
{
    ...
    var defaultDate = new Date();
    Console.WriteLine(defaultDate);
}
```

![](img/9e8943a8ec32fe260d556824a524bdf0_273_1.png)

> 注意 当你键入 new Date( 时，IntelliSense 会自动检测到 Date 类型有两个可用构造函数。

- 8. 在“调试”菜单上，选择“启动但不调试”以生成并运行程序。验证日期 1900 年 1 月 1 日是否写入控制台。
- 9. 按 Enter 键返回到 Visual Studio 2022 编程环境。
- 10. 在“代码和文本编辑器”窗口中，返回到 doWork 方法并添加两条更多语句。在第一条语句中，声明名为 weddingAnniversary 的局部变量，并将其初始化为 2021 年 7 月 4 日。（我确实在美国独立日结婚，尽管那是很多年前在英国发生的。）在第二条语句中，将 weddingAnniversary 的值写入控制台。

doWork 方法现在应如下所示：

```
static void doWork()
{
    ...
    Date weddingAnniversary = new Date(2021, Month.July, 4);
    Console.WriteLine(weddingAnniversary);
}
```





- 11. 在 **调试** 菜单上，选择 **不启动调试即开始**，然后确认日期 2021 年 7 月 4 日被写入到先前信息下方的控制台中。

- 12. 按 **回车** 关闭程序并返回到 Visual Studio 2022。

## 复制结构变量

你可以将一个结构变量初始化或赋值给另一个结构变量，但前提是右侧的结构变量已完全初始化（即，其所有字段都填充了有效数据，而不是未定义的值）。以下示例可以编译，因为 now 已完全初始化。该插图显示执行此类赋值的结果。

```
Date now = new Date(2012, Month.March, 19);
Date copy = now;
```

![](img/9e8943a8ec32fe260d556824a524bdf0_274_0.png)

以下示例无法编译，因为 now 未初始化：

```
Date now;
Date copy = now; // compile-time error: now has not been assigned
```

当你复制结构变量时，左侧的每个字段都直接使用右侧对应的字段进行初始化。此复制作为单个快速操作完成，它会复制整个结构的内容，并且永远不会抛出异常。将此行为与如果 Time 是类时的等效操作进行比较，在这种情况下，两个变量（now 和 copy）最终都将引用堆上的同一个对象。

> **注意** 如果你是 C++ 程序员，请注意，此复制行为无法自定义。

在下一个练习中，你将对比结构的复制行为与类的复制行为。

## 对比结构和类的行为

- 1. 在 StructsAndEnums 项目中，在代码和文本编辑器窗口中显示 Date.cs 文件。

- 2. 将以下方法添加到 Date 结构中。此方法将结构中的日期向前移动一个月。如果在推进月份后，月份字段的值已超过 12 月，则代码将月份重置为 1 月，并将年份字段的值加 1。

```csharp
struct Date
{
    ...
    public void AdvanceMonth()
    {
        this.month++;
        if (this.month == Month.December + 1)
        {
            this.month = Month.January;
            this.year++;
        }
    }
}
```

- 3. 在代码和文本编辑器窗口中显示 Program.cs 文件。

- 4. 在 doWork 方法中，注释掉创建并显示 defaultDate 变量值的前两条未注释语句。

- 5. 将以下以粗体显示的代码添加到 doWork 方法的末尾。此代码创建名为 weddingAnniversaryCopy 的 weddingAnniversary 变量的副本，并打印此新变量的值。

```csharp
static void doWork()
{
    ...
    Date weddingAnniversaryCopy = weddingAnniversary;
    Console.WriteLine("Value of copy is {weddingAnniversaryCopy}");
}
```

- 6. 将以下以粗体显示的语句添加到 doWork 方法的末尾。这些语句调用 weddingAnniversary 变量的 AdvanceMonth 方法，然后显示 weddingAnniversary 和 weddingAnniversaryCopy 变量的值：

```csharp
static void doWork()
{
    ...
    weddingAnniversary.AdvanceMonth();
    Console.WriteLine("New value of weddingAnniversary is {weddingAnniversary}");
    Console.WriteLine("Value of copy is still {weddingAnniversaryCopy}");
}
```

- 7. 在 **调试** 菜单上，选择 **不启动调试即开始** 以生成并运行应用程序。验证控制台窗口是否显示以下消息：

```
July 4 2021
Value of copy is July 4 2021
New value of weddingAnniversary is August 4 2021
Value of copy is still July 4 2021
```

第一条消息显示 weddingAnniversary 变量的初始值（2021 年 7 月 4 日）。第二条消息显示 weddingAnniversaryCopy 变量的值。你可以看到，它包含 weddingAnniversary 变量中持有的相同日期（2021 年 7 月 4 日）。第三条消息显示将月份更改为 8 月后 weddingAnniversary 变量的值（2021 年 8 月 4 日）。最后一条语句显示 weddingAnniversaryCopy 变量的值。请注意，它未从其原始值 2021 年 7 月 4 日更改。

如果 Date 是类，则创建副本将引用内存中与原始实例相同的对象。因此，更改原始实例中的月份也会更改通过副本引用的日期。你将在以下步骤中验证此断言。

- 8. 按 **回车** 并返回到 Visual Studio 2022。

- 9. 在代码和文本编辑器窗口中显示 Date.cs 文件。

- 10. 将 Date 结构更改为类，如以下代码示例中以粗体显示：

```
class Date
{
    ...
}
```

- 11. 在 **调试** 菜单上，选择 **不启动调试即开始** 以再次生成并运行应用程序。验证控制台窗口是否显示以下消息：

```
July 4 2021
Value of copy is July 4 2021
New value of weddingAnniversary is August 4 2021
Value of copy is still August 4 2021
```

前三条消息与之前相同。但是，第四条消息显示 weddingAnniversaryCopy 变量的值已更改为 2021 年 8 月 4 日。

- 12. 按 **回车** 并返回到 Visual Studio 2022。

## 处理大型结构

虽然大多数结构的大小都很小，但你可以创建包含许多字段和/或其他结构类型的结构。当你将此类型的变量作为参数传递给方法时，整个结构（包括任何子结构）都将被复制到堆栈中。如果应用程序经常执行此操作，这可能会影响其性能。

为应对此问题，请使用 ref 修饰符按引用传递结构，如第 8 章中所述。但是，请注意，对结构中字段持有的值所做的更改现在将是永久性的；它们不是针对本地副本进行的。以下代码显示一个示例：

```
struct BigStruct
{
    // Many, many fields here!
    ...
}
...
var myData = new BigStruct();
ProcessData(ref myData);
...
void ProcessData(ref BigStruct data)
{
    // data is a reference to myData, not a copy
}
```

## 摘要

在本章中，你学习了如何创建和使用枚举和结构。你了解了结构与类之间的一些相似点和差异，并学习了如何定义构造函数以初始化结构中的字段。你还学习了如何通过重写 ToString 方法将结构表示为字符串。

- 如果你想继续学习下一章，请保持 Visual Studio 2022 运行并转到第 10 章，“使用数组”。
- 如果你想立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到保存对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行此操作 |
| :--- | :--- |
| 声明枚举 | 写入关键字 `enum`，后跟类型名称，后跟一对包含逗号分隔的枚举字面量名称列表的花括号。例如：`enum Season { Spring, Summer, Fall, Winter }` |
| 声明枚举变量 | 在左侧写入枚举名称，后跟变量名称，后跟分号。例如：`Season currentSeason;` |
| 将枚举变量赋值为某个值 | 写入枚举字面量的名称，并与其所属的枚举名称组合。例如：`currentSeason = Season.Spring; // correct` 但请注意：`currentSeason = Spring; // error` |
| 声明结构类型 | 写入关键字 `struct`，后跟结构类型名称，后跟结构体（构造函数、方法和字段）。例如：`struct Time { public Time(int hh, int mm, int ss) { ... } ... private int hours, minutes, seconds; }` |
| 声明结构变量 | 写入结构类型名称，后跟变量名称，后跟分号。例如：`Time now;` |
| 将结构变量初始化为某个值 | 将变量初始化为通过调用结构构造函数创建的结构值。例如：`Time lunch = new Time(12, 30, 0);` |





## 使用数组

完成本章后，您将能够：

- 声明数组变量。
- 创建数组实例。
- 用一组数据项填充数组并访问这些项。
- 复制数组。
- 创建和使用多维数组。

您已经了解如何创建和使用多种不同类型的变量。但是，您迄今所见的所有变量示例都有一个共同点：它们保存关于单个项目的信息（int、float、Circle、Date 等等）。但是，如果您需要操作一组项目，该怎么办？

一个解决方案是为集合中的每个项目创建一个变量，但这会引出一些进一步的问题：

- 您需要多少个变量？
- 应该如何命名它们？
- 如果您需要对集合中的每个项目执行相同的操作（例如，对一组整数中的每个变量递增），如何避免非常重复的代码？

此外，为单独的项目使用变量假设您在编写程序时知道需要多少个项目。但这种情况有多常见？例如，如果您正在编写一个从数据库读取和处理记录的应用程序，数据库中有多少条记录，这个数字变化的可能性有多大？

数组提供了一种有助于解决这些问题的机制。数组是项目的无序序列。与结构或类中可以具有不同类型的字段不同，数组中的所有项目都具有相同的类型。此外，与结构或类中按名称访问的字段不同，数组中的项目位于连续的内存块中，并通过使用索引来访问。

### 声明数组变量

声明数组变量时，需指定元素类型的名称，后跟一对方括号，再后跟变量名。方括号表示该变量是一个数组。例如，要声明一个名为 pins（用于保存一组个人识别号）的 int 变量数组，可以编写如下内容：

```
int[] pins; // Personal Identification Numbers
```

> 注意 如果您是 Microsoft Visual Basic 程序员，请注意声明使用方括号，而不是括号。如果您熟悉 C 和 C++，还要注意数组的大小不是声明的一部分。此外，方括号必须放在变量名之前。

您不局限于将原始类型用作数组元素。您还可以创建结构、枚举和类的数组。例如，可以像这样创建一个 Date 结构的数组：

```
Date[] dates;
```

> 提示 为数组变量赋予复数名称通常很有用，例如 places（其中每个元素是 Place）、people（其中每个元素是 Person）或 times（其中每个元素是 Time）。

### 创建数组实例

数组是引用类型，无论其元素的类型如何。这意味着数组变量引用堆上保存数组元素的连续内存块，就像类变量引用堆上的对象一样。（有关值和引用以及堆和栈之间差异的说明，请参见第 8 章“了解值和引用”。）此规则适用于数组中数据项的任何类型。即使数组包含 int 等值类型，内存仍将分配在堆上；这是值类型不分配在栈上的唯一情况。

请记住，声明类变量时，直到使用 new 关键字创建实例时才会为对象分配内存。数组遵循相同的模式：声明数组变量时，不会声明其大小，也不会分配内存（除了在栈上保存引用所需的内存）。只有在创建实例时才会为数组分配内存；这也是指定数组大小的时刻。

要创建数组实例，请使用 new 关键字，后跟元素类型，再后跟方括号内的正在创建的数组大小。创建数组还会使用熟悉的默认值（0、null 或 false，具体取决于类型是数值、引用还是布尔值）来初始化其元素。例如，要为先前声明的 pins 变量创建并初始化一个包含四个整数的新数组，请编写以下内容：

```
pins = new int[4];
```

以下插图显示了声明数组时以及稍后创建数组实例时发生的情况：

![](img/9e8943a8ec32fe260d556824a524bdf0_281_0.png)

由于数组实例的内存是动态分配的，因此数组的大小不必是常量；它可以在运行时计算，如以下示例所示：

```
int size = int.Parse(Console.ReadLine());
int[] pins = new int[size];
```

您还可以创建大小为 0 的数组。这听起来可能很奇怪，但在数组大小动态确定且可能为 0 的情况下很有用。大小为 0 的数组不是 null 数组；它是包含零个元素的数组。

### 填充和使用数组

创建数组实例时，数组的所有元素都将根据其类型初始化为默认值。例如，所有数值默认为 0，对象初始化为 null，DateTime 值设置为日期和时间 '01/01/0001 00:00:00'，字符串初始化为 null。

如果您愿意，可以修改此行为并将数组元素初始化为特定值。方法是在一对花括号之间提供逗号分隔的值列表。例如，要将 pins 初始化为值为 9、3、7 和 2 的四个 int 变量的数组，请编写以下内容：

```
int[] pins = new int[4] { 9, 3, 7, 2 };
```

花括号中的值不必是常量；它们可以是在运行时计算的值，如以下示例所示，该示例用四个随机数填充 pins 数组：

```
Random r = new Random();
int[] pins = new int[4] { r.Next() % 10, r.Next() % 10, r.Next() % 10, r.Next() % 10 };
```

> 注意 System.Random 类是伪随机数生成器。Next 方法默认返回 0 到 Int32.MaxValue 范围内的非负随机整数。Next 方法是重载的，其他版本允许您指定范围的最小值和最大值。Random 类的默认构造函数使用与时间相关的值为随机数生成器播种，这降低了该类重复随机数序列的可能性。使用构造函数的重载版本，您可以提供自己的种子值。这样，您可以为测试目的生成可重复的随机数序列。

花括号中的值的数量必须与正在创建的数组实例的大小完全匹配：

```
int[] pins = new int[3] { 9, 3, 7, 2 }; // compile-time error
int[] pins = new int[4] { 9, 3, 7 }; // compile-time error
int[] pins = new int[4] { 9, 3, 7, 2 }; // OK
```

以这种方式初始化数组变量时，实际上可以省略 new 表达式和数组的大小。在这种情况下，编译器会根据初始值的数量计算大小，并生成代码来创建数组，如以下示例所示：

```
int[] pins = { 9, 3, 7, 2 };
```

如果创建结构或对象的数组，可以通过调用结构或类构造函数来初始化数组中的每个结构，如以下示例所示：

```
Time[] schedule = { new Time(12, 30), new Time(5, 30) };
```

### 创建隐式类型数组

声明数组时，元素类型必须与您尝试存储在数组中的元素类型匹配。例如，如果您将 pins 声明为 int 数组（如前面的示例所示），则不能在此数组中存储 double、string、struct 或任何非 int 的内容。

声明数组时指定初始值列表，可以让 C# 编译器推断数组中元素的实际类型，如下所示：

```
var names = new[] { "John", "Diana", "James", "Francesca" };
```

在此示例中，C# 编译器确定 names 变量是一个字符串数组。值得指出的是，此声明中有几个语法特点：

- 您从类型中省略了方括号；此示例中的 names 变量仅声明为 var，而不是 var[]。
- 您必须在初始值列表之前指定 new 运算符和方括号。

如果使用此语法，必须确保所有初始值都具有相同的类型。下一个示例会导致编译时错误“未找到隐式类型数组的最佳类型”：

```
var bad = new[] { "John", "Diana", 99, 100 };
```

但是，在某些情况下，如果这样做合理，编译器会将元素转换为不同的类型。在以下代码中，numbers 数组是 double 数组，因为常量 3.5 和 99.999 都是 double，C# 编译器可以将整数值 1 和 2 转换为 double 值：

```
var numbers = new[] { 1, 2, 3.5, 99.999 };
```

> 注意 通常，最好避免混合类型，指望编译器为您转换它们。





隐式类型数组在使用匿名类型时最有用，如第7章“创建和管理类和对象”中所述。以下代码创建一个匿名对象数组，每个对象包含两个字段，分别指定我家庭成员的姓名和年龄。（匿名类型中的字段在数组的每个元素中必须相同）

```
var names = new[] { new { Name = "John", Age = 57 },
            new { Name = "Diana", Age = 57 },
            new { Name = "James", Age = 30 },
            new { Name = "Francesca", Age = 26 } };
```

## 访问单个数组元素

要访问单个数组元素，必须提供一个指示所需元素的索引。数组索引从零开始；因此，数组的初始元素位于索引0，而不是索引1。索引值1访问第二个元素。例如，可以使用以下代码将pins数组中元素2（第三个元素）的内容读入int变量：

```
int myPin;
myPin = pins[2];
```

同样，可以通过为索引元素赋值来更改数组的内容：

```
myPin = 1645;
pins[2] = myPin;
```

所有数组元素访问都会进行边界检查。如果指定的索引小于0或大于等于数组的长度，编译器会抛出IndexOutOfRangeException异常，如以下示例所示：

```
try
{
    int[] pins = { 9, 3, 7, 2 };
    Console.WriteLine(pins[4]); // error, the fourth and last element is at index 3
}
catch (IndexOutOfRangeException ex)
{
    ...
}
```

## 访问一系列数组元素

C#允许你使用形式为x..y的索引从数组中检索一组连续的元素。从元素x开始到元素y结束的序列将被返回——但这很重要——不包括y。结果是另一个包含检索到的元素的数组。在以下示例中，数组子集包含names数组中的元素0和1：

```
var names = new[] { new { Name = "John", Age = 57 },
            new { Name = "Diana", Age = 57 },
            new { Name = "James", Age = 30 },
            new { Name = "Francesca", Age = 26 } };
```

```
var subset = names[0..2];
```

子集数组将包含John和Diana的值（元素0和1）。范围的第一个数字必须小于或等于第二个数字；否则，你将获得System.ArgumentOutOfRangeException异常。如果范围中的第一个数字和第二个数字相同，结果是一个长度为零的数组。

你还可以将形式为^x的表达式指定为起始元素。在这种情况下，将从元素x开始向后检索y – 1个元素（不过，元素仍然是按正向顺序检索的）。在以下语句中，子集数组包含Diana、James和Francesca的值（从元素3开始向后，即4 – 1个元素）：

```
var subset = names[^3..^4];
```

## 遍历数组

所有数组实际上都是.NET库中System.Array类的实例，该类定义了一些有用的属性和方法。例如，可以查询Length属性来发现数组包含多少个元素，并使用for语句遍历数组的所有元素。以下示例代码将pins数组的元素值写入控制台：

```
int[] pins = { 9, 3, 7, 2 };
for (int index = 0; index < pins.Length; index++)
{
    int pin = pins[index];
    Console.WriteLine(pin);
}
```

**注意** Length是一个属性而不是方法，这就是为什么调用它时不使用括号的原因。你将在第15章“实现属性以访问字段”中了解属性。

新程序员通常会忘记数组从元素0开始，且最后一个元素的编号是Length – 1。幸运的是，C#提供了foreach语句，使用它可以遍历数组的元素而无需担心这些问题。例如，以下是将前面的for语句改写为等效foreach语句的示例：

```
int[] pins = { 9, 3, 7, 2 };
foreach (int pin in pins)
{
    Console.WriteLine(pin);
}
```

foreach语句声明一个迭代变量（在此示例中为int pin），它会自动获取数组中每个元素的值。该变量的类型必须与数组中元素的类型匹配。foreach语句是遍历数组的首选方式；

它直接表达代码的意图，并且所有for循环的样板代码都消失了。但是，在少数情况下，你会发现必须回到使用for语句：

- foreach语句始终遍历整个数组。如果只想遍历数组的已知部分（例如，前半部分）或跳过某些元素（例如，每第三个元素），使用for语句更容易。
- foreach语句始终从索引0遍历到索引Length – 1。如果想要反向遍历或以其他序列遍历，使用for语句更容易。
- 如果循环体需要知道元素的索引而不仅仅是元素的值，则必须使用for语句。
- 如果需要修改数组的元素，则必须使用for语句。这是因为foreach语句的迭代变量是数组中每个元素的只读副本。

提示 使用foreach语句尝试遍历长度为零的数组是完全安全的。

你可以将迭代变量声明为var，并让C#编译器根据数组中元素的类型确定变量的类型。如果你实际上不知道数组中元素的类型，这尤其有用，例如当数组包含匿名对象时。以下示例演示了如何遍历前面所示的家庭成员数组：

```
var names = new[] { new { Name = "John", Age = 57 },
    new { Name = "Diana", Age = 57 },
    new { Name = "James", Age = 30 },
    new { Name = "Francesca", Age = 26 } };

foreach (var familyMember in names)
{
    Console.WriteLine($"Name: {familyMember.Name}, Age: {familyMember.Age}");
}
```

## 将数组作为方法的参数或返回值传递

你可以定义接受数组作为参数或将数组作为返回值传回的方法。

将数组作为参数传递的语法与声明数组的语法大致相同。例如，以下代码示例定义了一个名为ProcessData的方法，该方法接受一个整数数组作为参数。方法体遍历数组并对每个元素执行某些未指定的处理：

```
public void ProcessData(int[] data)
{
    foreach (int i in data)
    {
        ...
    }
}
```

数组是引用对象，因此如果在ProcessData等方法内部修改作为参数传递的数组的内容，则该修改对数组的所有引用都可见，包括作为参数传递的原始参数。

要从方法返回数组，请将数组的类型指定为返回类型。在方法中，创建并填充数组。以下示例提示用户输入数组的大小，然后输入每个元素的数据。该方法创建的数组作为返回值传回。

```
public int[] ReadData()
{
    Console.WriteLine("How many elements?");
    string reply = Console.ReadLine();
    int numElements = int.Parse(reply);

    int[] data = new int[numElements];
    for (int i = 0; i < numElements; i++)
    {
        Console.WriteLine("Enter data for element {0}");
        reply = Console.ReadLine();
        int elementData = int.Parse(reply);
        data[i] = elementData;
    }

    return data;
}
```

可以这样调用ReadData方法：

```
int[] data = ReadData();
```

## 数组参数和Main方法

你可能已经注意到，应用程序的Main方法接受一个字符串数组作为参数：

```
static void Main(string[] args)
```

...

请记住，当程序开始运行时会调用Main方法；它是应用程序的入口点。如果从命令行启动应用程序，可以指定其他命令行参数。Windows操作系统将这些参数传递给公共语言运行库（CLR），CLR随后将它们作为参数传递给Main方法。这种机制提供了一种简单的方法，允许用户在应用程序启动时提供信息，而不是交互式地提示用户。如果你想构建可以从自动化脚本运行的实用程序，这种方法很有用。





以下示例摘录自名为 MyFileUtil 的实用程序应用程序，该应用程序用于处理文件。它期望在命令行上接收一组文件名，并调用 ProcessFile 方法（未显示）来处理指定的每个文件：

```csharp
static void Main(string[] args)
{
    foreach (string filename in args)
    {
        ProcessFile(filename);
    }
}
```

用户可以从命令行运行 MyFileUtil 应用程序，如下所示：

```csharp
MyFileUtil C:\Temp\TestData.dat C:\Users\John\Documents\MyDoc.txt
```

每个命令行参数之间用空格分隔。由 MyFileUtil 应用程序负责验证这些参数是否有效。

## 复制数组

数组是引用类型。（请记住，数组是 System.Array 类的一个实例。）数组变量包含对数组实例的引用。这意味着，当你复制数组变量时，实际上会得到两个指向同一数组实例的引用，如以下示例所示：

```csharp
int[] pins = { 9, 3, 7, 2 };
int[] alias = pins; // alias and pins refer to the same array instance
```

在此示例中，如果修改 pins[1] 的值，则通过读取 alias[1] 也能看到该更改。

如果要复制数组变量所引用的数组实例（堆上的数据），必须执行两步：

- 1. 创建一个与要复制的数组具有相同类型和相同长度的新数组实例。
- 2. 将原始数组中的数据逐个元素复制到新数组中，如以下示例所示：

```csharp
int[] pins = { 9, 3, 7, 2 };
int[] copy = new int[pins.Length];
for (int i = 0; i < pins.Length; i++)
{
    copy[i] = pins[i];
}
```

请注意，此代码使用原始数组的 Length 属性来指定新数组的大小。

复制数组实际上是许多应用程序的常见需求，以至于 System.Array 类提供了一些有用的方法，你可以使用这些方法来复制数组。例如，CopyTo 方法在给定起始索引的情况下，将一个数组的内容复制到另一个数组中。以下示例将 pins 数组中的所有元素从元素 0 开始复制到 copy 数组：

```csharp
int[] pins = { 9, 3, 7, 7, 2 };
int[] copy = new int[pins.Length];
pins.CopyTo(copy, 0);
```

复制值的另一种方法是使用名为 Copy 的 System.Array 静态方法。与 CopyTo 类似，在调用 Copy 之前必须初始化目标数组：

```csharp
int[] pins = { 9, 3, 7, 7, 2 };
int[] copy = new int[pins.Length];
Array.Copy(pins, copy, copy.Length);
```

注意：请务必为 Array.Copy 方法的 length 参数指定有效值。如果提供负值，该方法将引发 ArgumentOutOfRangeException 异常。如果指定的值大于源数组中的元素数量，该方法将引发 ArgumentException 异常。

另一种替代方法是使用名为 Clone 的 System.Array 实例方法。你可以调用此方法一次性创建整个数组并将其复制：

```csharp
int[] pins = { 9, 3, 7, 7, 2 };
int[] copy = (int[])pins.Clone();
```

注意：在第 8 章中介绍了 Clone 方法。Array 类的 Clone 方法返回一个对象而不是数组，这就是为什么在使用它时必须将其强制转换为适当类型的数组。此外，Clone、CopyTo 和 Copy 方法都会创建数组的浅表副本。（浅表复制和深表复制也在第 8 章中介绍。）如果要复制的数组中的元素包含引用，Clone 方法只会复制引用，而不是复制被引用的对象。复制后，两个数组都引用同一组对象。如果需要为这样的数组创建深表副本，必须在 for 循环中使用适当的代码。

## 使用多维数组

目前为止所示的数组都只包含一个维度，你可以将它们视为简单的值列表。但是，你可以创建具有多个维度的数组。例如，要创建二维数组，需要指定一个需要两个整数索引的数组。以下代码创建一个名为 items 的包含 24 个整数的二维数组：

```csharp
int[,] items = new int[4, 6];
```

> 提示：如果有帮助，你可以将数组视为表格，第一个维度指定行数，第二个维度指定列数。

要访问数组中的元素，需要提供两个索引值来指定存放该元素的“单元格”（行与列的交点）。以下代码展示了使用 items 数组的一些示例：

```csharp
items[2, 3] = 99; // set the element at cell(2,3) to 99
items[2, 4] = items[2, 3]; // copy the element in cell(2, 3) to cell(2, 4)
items[2, 4]++; // increment the integer value at cell(2, 4)
```

你可以为数组指定的维度数量没有限制。下一个代码示例创建并使用一个名为 cube 的三维数组。请注意，访问数组中的每个元素都必须指定三个索引。

```csharp
int[,,] cube = new int[5, 5, 5];
cube[1, 2, 1] = 101;
cube[1, 2, 2] = cube[1, 2, 1] * 3;
```

此时，关于创建超过三个维度的数组，值得提醒你注意。具体来说，数组可能会占用大量内存。cube 数组包含 125 个元素（5 * 5 * 5）。每个维度大小为 5 的四维数组包含 625 个元素。如果开始创建三个或更多维度的数组，很快可能会耗尽内存。因此，使用多维数组时，应始终做好捕获和处理 OutOfMemoryException 异常的准备。

## 创建交错数组

在 C# 中，普通多维数组有时被称为矩形数组。每个维度都有规则的形状。例如，在下面这个表格形式的二维 items 数组中，每一行都有一个包含 40 个元素的列，总共有 160 个元素：

```csharp
int[,] items = new int[4, 40];
```

如前所述，多维数组可能会占用大量内存。如果应用程序只使用每列中的部分数据，则为未使用的元素分配内存是一种浪费。在这种情况下，可以使用交错数组，其中每列的长度可以不同，如下所示：

```csharp
int[][] items = new int[4][];
int[] columnForRow0 = new int[3];
int[] columnForRow1 = new int[10];
int[] columnForRow2 = new int[40];
int[] columnForRow3 = new int[25];
items[0] = columnForRow0;
items[1] = columnForRow1;
items[2] = columnForRow2;
items[3] = columnForRow3;
...
```

在此示例中，应用程序只需要第一列包含 3 个元素、第二列包含 10 个元素、第三列包含 40 个元素、最后一列包含 25 个元素。这段代码说明了一个数组的数组：items 不是二维数组，而只有一个维度，但该维度中的元素本身也是数组。此外，items 数组的总大小为 78 个元素而不是 160 个；不会为应用程序不会使用的元素分配空间。

值得强调一下此示例中的语法。以下声明指定 items 是一个 int 的数组的数组：

```csharp
int[][] items;
```

以下语句将 items 初始化为包含四个元素，每个元素都是长度不确定的数组：

```csharp
items = new int[4][];
```

数组 columnForRow0 到 columnForRow3 都是单维 int 数组，已初始化为包含每列所需的数据量。

最后，将每个列数组分配给 items 数组中的相应元素，如下所示：

```csharp
items[0] = columnForRow0;
```

请记住，数组是引用对象，因此此语句只是将 columnForRow0 的引用添加到 items 数组的第一个元素中；它并不实际复制任何数据。你可以通过为 columnForRow0 中的索引元素赋值，或通过 items 数组引用它来填充此列中的数据。以下语句是等价的：

```csharp
columnForRow0[1] = 99;
items[0][1] = 99;
```

如果你想创建数组的数组的数组，而不是矩形三维数组，可以进一步扩展这一思路，以此类推。

> 注意：如果你使用 Java 编写过代码，应该对这个概念很熟悉。Java 没有多维数组；相反，你可以像刚才描述的那样创建数组的数组。

在以下练习中，你将使用数组来实现一个应用程序，该应用程序作为纸牌游戏的一部分来发牌。该应用程序显示一个表单，其中包含从一副标准（52 张）纸牌中随机发出的四手牌。你将完成为每手牌发牌的代码。

## 使用数组实现纸牌游戏

- 1. 启动 Microsoft Visual Studio 2022（如果尚未运行）。
- 2. 打开 Cards 解决方案，它位于你的文档文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 10\\Cards 文件夹中。





- 3. 在 **调试** 菜单上，选择 **开始调试** 以生成并运行应用程序。

将出现一个标题为 Card Game 的窗体，其中包含四个分别标记为 North、South、East 和 West 的文本框。底部是一个带有省略号 (...) 的命令栏。

- 4. 选择省略号以展开命令栏。将出现一个标题为 Deal 的按钮。

![](img/9e8943a8ec32fe260d556824a524bdf0_291_0.png)

> **注意** 此处使用的技术是在通用 Windows 平台 (UWP) 应用中定位命令按钮的首选机制。从现在起，本书中介绍的所有 UWP 应用都将遵循此样式。

- 5. 选择 **Deal**。

没有任何反应。你尚未实现发牌的代码，这正是你将在本练习中完成的工作。

- 6. 返回到 Visual Studio 2022。在 **调试** 菜单上，选择 **停止调试**。

- 7. 在解决方案资源管理器中，找到 **Value.cs** 文件，并在代码和文本编辑器窗口中打开它。

此文件包含名为 **Value** 的枚举，表示卡片可以具有的不同值，按升序排列：

```
enum Value { Two, Three, Four, Five, Six, Seven, Eight, Nine, Ten, Jack, Queen, King, Ace }
```

- 8. 在代码和文本编辑器窗口中打开 Suit.cs 文件。

此文件包含名为 Suit 的枚举，表示一副标准牌中的花色：

```
enum Suit { Clubs, Diamonds, Hearts, Spades }
```

- 9. 在代码和文本编辑器窗口中打开 PlayingCard.cs 文件。

此文件包含 PlayingCard 类。该类模拟一张单独的扑克牌。

```
class PlayingCard
{
    private readonly Suit suit;
    private readonly Value value;

    public PlayingCard(Suit s, Value v)
    {
        this.suit = s;
        this.value = v;
    }

    public override string ToString()
    {
        string result = $"{this.value} of {this.suit}";
        return result;
    }

    public Suit CardSuit()
    {
        return this.suit;
    }

    public Value CardValue()
    {
        return this.value;
    }
}
```

此类包含两个只读字段，分别表示卡片的值和花色。构造函数初始化这些字段。

> **注意** 只读字段适用于建模初始化后不应更改的数据。你可以在声明只读字段时使用初始值设定项，或在构造函数中为其赋值，但此后无法对其进行修改。

该类包含一对方法 CardValue 和 CardSuit，用于返回此信息，并重写 ToString 方法以返回卡片的字符串表示形式。

> **注意** CardValue 和 CardSuit 方法实际上最好实现为属性，你将在第 15 章中了解相关内容。

- 10. 在代码和文本编辑器窗口中打开 Pack.cs 文件。

此文件包含 Pack 类，该类模拟一副扑克牌。在 Pack 类的顶部有两个名为 NumSuits 和 CardsPerSuit 的 public const int 字段。这两个字段分别指定一副牌中的花色数量和每种花色中的卡片数量。

私有 cardPack 变量是一个 PlayingCard 对象的二维数组。你将使用第一个维度来指定花色，使用第二个维度来指定该花色中卡片的值。

randomCardSelector 变量是基于 Random 类生成的随机数。你将使用 randomCardSelector 变量在将卡片发给每手牌之前帮助洗牌。

```
class Pack
{
    public const int NumSuits = 4;
    public const int CardsPerSuit = 13;
    private PlayingCard[,] cardPack;
    private Random randomCardSelector = new Random();
    ...
}
```

- 11. 找到 Pack 类的默认构造函数。目前，此构造函数为空，仅包含一个 // TODO: 注释。删除该注释，并添加以下以粗体显示的语句，以使用每个维度的适当值实例化 cardPack 数组：

```
public Pack()
{
    this.cardPack = new PlayingCard[NumSuits, CardsPerSuit];
}
```

- 12. 将以下以粗体显示的代码添加到 Pack 构造函数中。这些语句将用一副完整且已排序的卡片填充 cardPack 数组。

```
public Pack()
{
    this.cardPack = new PlayingCard[NumSuits, CardsPerSuit];
    for (var suit = Suit.Clubs; suit <= Suit.Spades; suit++)
    {
        for (var value = Value.Two; value <= Value.Ace; value++)
        {
            this.cardPack[(int)suit, (int)value] = new PlayingCard(suit, value);
        }
    }
}
```

外层 for 循环遍历 Suit 枚举中的值列表，内层 for 循环遍历每种花色中每张卡片可以具有的值。内层 for 循环还会创建一个具有指定花色和值的新 PlayingCard 对象，并将其添加到 cardPack 数组的相应元素中。

> **注意** 必须使用整数类型之一作为数组的索引。suit 和 value 变量是枚举变量。但是，枚举基于整数类型，因此如代码所示，将它们强制转换为 int 是安全的。

- 13. 在 Pack 类中查找 DealCardFromPack 方法。此方法的目的是从牌组中随机选取一张卡片，从牌组中移除该卡片以防止其被再次选取，然后将其作为方法的返回值传回。

此方法的第一个任务是随机选取一个花色。删除此方法中的注释和抛出 NotImplementedException 异常的语句，并用以下以粗体显示的语句替换它们：

```
public PlayingCard DealCardFromPack()
{
    var suit = (Suit)randomCardSelector.Next(NumSuits);
}
```

此语句使用 randomCardSelector 对象的 Next 方法返回与花色对应的随机数。Next 方法的参数指定要使用的范围的独占上界；选定的值介于 0 和该值减 1 之间。请注意，返回的值是 int，因此在将其赋给 Suit 变量之前必须先进行强制转换。

总有可能所选花色中没有剩余卡片。你需要处理这种情况，并在必要时选取另一个花色。

- 14. 在随机选取花色的代码之后，添加以下 while 循环（以粗体显示）：

```
public PlayingCard DealCardFromPack()
{
    var suit = (Suit)randomCardSelector.Next(NumSuits);
    while (this.IsSuitEmpty(suit))
        suit = (Suit)randomCardSelector.Next(NumSuits);
}
```

此循环调用 IsSuitEmpty 方法来确定牌组中是否还剩下指定花色的卡片。（你将很快实现此方法的逻辑。）如果没有，它会随机选取另一个花色——或者可能会再次选取同一个花色——然后再次检查。循环会重复此过程，直到找到至少剩余一张卡片的花色。

你现在已随机选取了至少剩余一张卡片的花色。下一个任务是在此花色中随机选取一张卡片。你可以使用随机数生成器来选取卡片值，但与之前一样，无法保证所选值的卡片尚未被发出。不过，你可以使用与之前相同的惯用法：调用 IsCardAlreadyDealt 方法（你将稍后检查并完成该方法）。你使用此方法来确定卡片是否已被发出，如果是，则随机选取另一张卡片并再次尝试——重复此过程，直到找到一张卡片。

- 15. 将以下以粗体显示的语句添加到 DealCardFromPack 方法中，位于现有代码之后，以调用 IsCardAlreadyDealt 方法：

```
public PlayingCard DealCardFromPack()
{
    ...
    var value = (Value)randomCardSelector.Next(CardsPerSuit);
    while (this.IsCardAlreadyDealt(suit, value))
    {
        value = (Value)randomCardSelector.Next(CardsPerSuit);
    }
}
```

- 16. 你现在已选取了一张之前未被发出的随机扑克牌。将以下代码添加到 DealCardFromPack 方法的末尾，以返回此卡片并将 cardPack 数组中的相应元素设置为 null：

```
public PlayingCard DealCardFromPack()
{
    ...
    var card = this.cardPack[(int)suit, (int)value];
    this.cardPack[(int)suit, (int)value] = null;
    return card;
}
```

- 17. 找到 IsSuitEmpty 方法。请记住，此方法的目的是接受一个 Suit 参数，并返回一个布尔值，以指示牌组中是否还剩下此花色的卡片。从此方法中删除注释和抛出 NotImplementedException 异常的语句，然后添加以下以粗体显示的代码：

```
private bool IsSuitEmpty(Suit suit)
{
    bool result = true;
    for (var value = Value.Two; value <= Value.Ace; value++)
    {
        if (!IsCardAlreadyDealt(suit, value))
        {
            result = false;
            break;
        }
    }
    return result;
}
```

此代码遍历可能的卡片值，并使用 IsCardAlreadyDealt 方法（你将在下一步中完成该方法）来确定 cardPack 数组中是否还剩下具有指定花色和值的卡片。如果循环找到一张卡片，则将 result 变量中的值设置为 false，break 语句会导致循环终止。如果循环在未找到卡片的情况下完成，则 result 变量保持其初始值 true。result 变量的值将作为方法的返回值传回。





- 18. 查找 IsCardAlreadyDealt 方法。此方法的用途是确定具有指定花色和值的卡牌是否已被发出并从牌组中移除。稍后您将看到，当 DealCardFromPack 方法发出一张卡牌时，它会将该卡牌从 cardPack 数组中移除，并将相应元素设置为 null。用粗体显示的代码替换此方法的方法体：

```
private bool IsCardAlreadyDealt(Suit suit, Value value)
=> (this.cardPack[(int)suit, (int)value] == null);
```

如果 cardPack 数组中与花色和值对应的元素为 null，则此方法返回 true；否则返回 false。

- 19. 下一步是将选定的游戏卡牌添加到一手牌中。打开 Hand.cs 文件并在“代码和文本编辑器”窗口中显示它。此文件包含 Hand 类，该类实现一手牌（即发给一名玩家的所有卡牌）。

此文件包含一个名为 HandSize 的 public const int 字段，其值设置为一手牌的大小（13）。它还包含一个 PlayingCard 对象数组，该数组使用 HandSize 常量进行初始化。您的代码将使用 playingCardCount 字段来跟踪在填充过程中当前手中包含多少张卡牌。

```
class Hand
{
    public const int HandSize = 13;
    private PlayingCard[] cards = new PlayingCard[HandSize];
    private int playingCardCount = 0;
    ...
}
```

ToString 方法生成手中卡牌的字符串表示形式。它使用 foreach 循环遍历 cards 数组中的项，并对找到的每个 PlayingCard 对象调用 ToString 方法。这些字符串之间用换行符连接（使用 Environment.NewLine 常量指定换行符）以进行格式化。

```
public override string ToString()
{
    string result = "";
    foreach (PlayingCard card in this.cards)
    {
        result += $"{card.ToString()}{Environment.NewLine}";
    }
    return result;
}
```

- 20. 在 Hand 类中找到 AddCardToHand 方法。此方法的用途是将指定为参数的游戏卡牌添加到手中。删除注释，然后将以下粗体显示的语句添加到此方法中：

```
public void AddCardToHand(PlayingCard cardDealt)
{
    if (this.playingCardCount >= HandSize)
    {
        throw new ArgumentException("Too many cards");
    }
    this.cards[this.playingCardCount] = cardDealt;
    this.playingCardCount++;
}
```

此代码检查以确保手牌未已满。如果手牌已满，则它会引发 ArgumentException 异常。（这种情况不应发生，但出于安全起见，检查一下是良好的做法。）否则，卡牌会按 playingCardCount 变量指定的索引添加到 cards 数组中，然后递增该变量。

- 21. 在“解决方案资源管理器”中，展开 MainPage.xaml 节点，然后在“代码和文本编辑器”窗口中打开 MainPage.xaml.cs 文件。

这是卡牌游戏窗口的代码。

- 22. 找到 dealClick 方法。当用户选择 Deal 按钮时，此方法会运行。目前，它包含一个空的 try 块和一个异常处理程序，如果发生异常，该处理程序会显示一条消息。

- 23. 删除注释，然后将以下粗体显示的语句添加到 try 块中：

```
private void dealClick(object sender, RoutedEventArgs e)
{
    try
    {
        pack = new Pack();
    }
    catch (Exception ex)
    {
        ...
    }
}
```

此语句仅创建一副新的卡牌。您之前看到，此类包含一个二维数组，用于存放牌组中的卡牌，构造函数使用每张卡牌的详细信息填充此数组。您现在需要从这副牌组中创建四手牌。

- 24. 将以下粗体显示的语句添加到 try 块中：

```
try
{
    pack = new Pack();
    for (var handNum = 0; handNum < NumHands; handNum++)
    {
        hands[handNum] = new Hand();
    }
}
catch (Exception ex)
{
    ...
}
```

此 for 循环从卡牌牌组中创建四手牌，并将它们存储在名为 hands 的数组中。每手牌最初都是空的，因此您需要将牌组中的卡牌发给每手牌。

- 25. 将以下粗体显示的代码添加到 for 循环中：

```
try
{
    ...
    for (var handNum = 0; handNum < NumHands; handNum++)
    {
        hands[handNum] = new Hand();
        for (var numCards = 0; numCards < Hand.HandSize; numCards++)
        {
            var cardDealt = pack.DealCardFromPack();
            hands[handNum].AddCardToHand(cardDealt);
        }
    }
}
catch (Exception ex)
{
    ...
}
```

内部 for 循环使用 DealCardFromPack 方法从牌组中随机检索一张卡牌，并使用 AddCardToHand 方法将此卡牌添加到一手牌中，从而填充每手牌。

- 26. 在外部 for 循环之后添加以下粗体显示的代码：

```
try
{
    ...
    for (int handNum = 0; handNum < NumHands; handNum++)
    {
        ...
    }
    north.Text = hands[0].ToString();
    south.Text = hands[1].ToString();
    east.Text = hands[2].ToString();
    west.Text = hands[3].ToString();
}
catch (Exception ex)
{
    ...
}
```

当所有卡牌都已发出后，此代码会在窗体上的文本框中显示每手牌。这些文本框分别名为 north、south、east 和 west。代码使用每手牌的 ToString 方法来格式化输出。

如果在任何点发生异常，catch 处理程序会显示一个包含异常错误消息的消息框。

- 27. 在“调试”菜单上，选择“开始调试”。当卡牌游戏窗口出现时，展开命令栏并选择 Deal。

牌组中的卡牌应随机发给每手牌，每手牌中的卡牌应显示在窗体上，类似于以下图片所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_299_0.png)

- 28. 再次选择 Deal。验证是否发出了一组新的手牌，并且每手牌中的卡牌都会发生变化。

- 29. 返回 Visual Studio 并停止调试。

## 访问包含值类型的数组

您可以将数组视为按索引排序的简单数据集合。如果知道索引，可以轻松检索某个项，但如果要基于其他属性查找数据，则通常需要实现一个辅助方法来执行搜索并返回所需项的索引。

例如，请考虑以下代码，该代码创建一个 Person 对象数组，其中 Person 是一个类：

```
class Person
{
    public string Name;
    public int Age;

    public Person(string name, int age)
    {
        this.Name = name;
        this.Age = age;
    }
}
...
var names = new[] { new { Name = "John", Age = 57 },
    new { Name = "Diana", Age = 57 },
    new { Name = "James", Age = 30 },
    new { Name = "Francesca", Age = 26 } };

```

您想在 Person 数组中找到家庭中最年轻的成员，因此编写了以下方法：

```
Person findYoungest()
{
    int youngest = 0;
    for (int i = 1; i < family.Length; i++)
    {
        if (family[i].Age < family[youngest].Age)
            youngest = i;
    }
    return family[youngest];
}
```

然后，您可以以以下方式调用此方法并显示结果：

```
var mostYouthful = findYoungest();
Console.WriteLine("Name: {0}, Age: {1}", mostYouthful.Name, mostYouthful.Age);
```

希望，这会显示以下结果：

姓名: Francesca, 年龄: 26

这一切都非常令人满意并且运行良好。接下来，您决定要更新最年轻家庭成员的年龄（Francesca 刚过完生日，现在 27 岁），因此编写了以下语句：

```
mostYouthful.Age++;
```

最后，为了确认一切已正确更改，您使用以下语句遍历 family 数组并显示其内容：

```
foreach (Person familyMember in family)
{
    Console.WriteLine($"Name: {familyMember.Name}, Age: {familyMember.Age}");
}
```

您很高兴地观察到结果正确，Francesca 的年龄已被修改：

姓名: John, 年龄: 57
姓名: Diana, 年龄: 57
姓名: James, 年龄: 30
姓名: Francesca, 年龄: 27

此时，您重新考虑 Person 类，并决定它实际上应该是一个 struct，因此将其更改为：

```
struct Person
{
    public string Name;
    public int Age;

    public Person(string name, int age)
    {
        this.Name = name;
        this.Age = age;
    }
}
```

您的代码可以编译和运行，但您注意到 Francesca 的年龄不再被更新；foreach 循环的输出如下：

姓名: John, 年龄: 57
姓名: Diana, 年龄: 57
姓名: James, 年龄: 30
姓名: Francesca, 年龄: 27

问题在于，您已将引用类型转换为值类型。family 数组中的数据已从堆上对象的一组引用更改为堆栈上的数据副本。findYoungest 方法返回的值最初是对 Person 对象的引用，通过该引用对 Age 字段执行的递增操作更新了堆上的原始对象。现在 family 数组包含值类型，findYoungest 方法返回的值是数组中项的副本而不是引用。因此，在对 Age 字段执行递增操作时，此操作会更新 Person 的副本，而不是存储在 family 数组中的项。





要处理这种情况，你可以修改 findYoungest 方法，使其显式返回对值类型的引用，而不是返回副本。你可以通过使用 ref 关键字来实现这一点，如下所示：

```csharp
ref Person findYoungest()
{
    int youngest = 0;
    for (int i = 1; i < family.Length; i++)
    {
        if (family[i].Age < family[youngest].Age)
            youngest = i;
    }
    return ref family[youngest];
}
```

请注意，大部分代码保持不变。方法的返回类型已更改为 ref Person（对 Person 的引用），返回语句同样说明它将返回 family 数组中最年轻项的引用。

调用该方法时，必须做一些相应的更改：

```csharp
ref var mostYouthful = ref findYoungest();
```

这些修改表明 mostYouthful 是 family 数组中某项的引用。你访问该项中的字段的方式与之前相同；C# 编译器知道应通过该变量引用该数据。结果是，以下递增语句更新的是数组中的数据，而不是副本：

```csharp
mostYouthful.Age++;
```

当你打印数组内容时，Francesca 的年龄已更改：

```csharp
foreach (Person familyMember in family)
{
    Console.WriteLine($"Name: {familyMember.Name}, Age: {familyMember.Age}");
}
```

```
Name: John, Age: 57
Name: Diana, Age: 57
Name: James, Age: 30
Name: Francesca, Age: 27
```

以这种方式从方法返回引用数据是一种强大的技术，但你必须谨慎对待。你只能返回在方法执行完毕后仍然存在的数据的引用，例如数组中的元素。例如，你不能返回对方法在堆栈上创建的局部变量的引用：

```csharp
// Don't try this; it won't compile
ref int danglingReference()
{
    int i;
    ... // Calculate a value using i
    return ref i;
}
```

## 摘要

在本章中，你学习了如何创建和使用数组来操作数据集。你了解了如何声明和初始化数组、访问数组中保存的数据、将数组作为参数传递给方法以及从方法返回数组。你还学习了如何创建多维数组以及如何使用数组的数组。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行并转到第 11 章，“了解参数数组”。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到保存对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 操作 |
| :--- | :--- |
| 声明数组变量 | 写入元素类型的名称，后跟方括号，后跟变量名，后跟分号。例如：<br>`bool[] flags;` |
| 创建数组实例 | 写入关键字 new，后跟元素类型的名称，后跟方括号内的数组大小。例如：<br>`bool[] flags = new bool[10];` |
| 将数组元素初始化为特定值 | 对于数组，请在花括号内的逗号分隔列表中写入特定值。例如：<br>`bool[] flags = { true, false, true, false };` |
| 查找数组中的元素数量 | 使用 Length 属性。例如：<br>`bool[] flags = ...;`<br>`int noOfElements = flags.Length;` |
| 访问单个数组元素 | 写入数组变量名，后跟方括号内的元素整数索引。请记住，数组索引从 0 开始，而不是 1。例如：<br>`bool initialElement = flags[0];` |
| 遍历数组元素 | 使用 for 语句或 foreach 语句。例如：<br>`for (int i = 0; i < flags.Length; i++)`<br>`{`<br>`    Console.WriteLine(flags[i]);`<br>`}`<br>`foreach (bool flag in flags)`<br>`{`<br>`    Console.WriteLine(flag);`<br>`}` |
| 声明多维数组变量 | 写入元素类型的名称，后跟一组带有逗号分隔符的方括号以指示维度数量，后跟变量名，后跟分号。例如，使用以下内容创建名为 table 的二维数组并将其初始化为容纳四行六列：int[,] table; table = new int[4, 6]; |
| 声明交错数组变量 | 将变量声明为数组的数组。你可以将每个嵌套数组初始化为不同长度。例如，使用以下内容创建名为 items 的交错数组并初始化每个嵌套数组：int[][] items; items = new int[4][]; items[0] = new int[3]; items[1] = new int[5]; items[2] = new int[40]; items[3] = new int[25]; |

## 了解参数数组

完成本章后，你将能够：

- 使用 params 关键字编写可接受任意数量参数的方法。
- 使用 params 关键字结合 object 类型编写可接受任意数量任意类型参数的方法。
- 解释采用参数数组的方法与采用可选参数的方法之间的区别。

如果你希望编写可接受任意数量参数（可能为不同类型）的方法，则参数数组非常有用。如果你熟悉面向对象概念，可能会对上一句感到沮丧而咬牙切齿。毕竟，面向对象解决问题的方法是定义重载方法。但是，重载并不总是最合适的方法。如果你需要创建一个可接受真正可变数量参数的方法，且每个参数的类型在每次调用方法时都可能不同，则尤其如此。本章描述了如何使用参数数组来处理此类情况。

### 重载：回顾

重载是在同一作用域中声明两个或多个同名方法的技术术语。当你想要对不同类型的参数执行相同操作时，重载方法非常有用。

Microsoft Visual C# 中重载的经典示例是 Console.WriteLine 方法。该方法被重载多次，以便你可以传递任何原始类型参数。以下代码示例说明了 WriteLine 方法在 Console 类中的一些定义方式：

```csharp
class Console
{
    public static void WriteLine(Int32 value)
    public static void WriteLine(Double value)
    public static void WriteLine(Decimal value)
    public static void WriteLine(Boolean value)
    public static void WriteLine(String value)
    ...
}
```

> 注意 WriteLine 方法的文档为其参数使用 System 命名空间中定义的结构类型，而不是 C# 别名。例如，用于打印 int 值的重载实际上将 Int32 作为参数。有关结构类型及其与这些类型的 C# 别名的映射列表，请参阅第 9 章，“使用枚举和结构创建值类型”。

尽管重载很有用，但它无法涵盖所有情况。特别是，重载不易处理参数类型不变但参数数量变化的情况。例如，如果你想将许多值写入控制台，该怎么办？你是否必须提供可接受两个各种组合参数的 Console.WriteLine 版本、其他可接受三个参数的版本，以此类推？这很快就会变得乏味。而且，这些重载方法的大量重复难道不会让你担心吗？应该会。

幸运的是，有一种方法可以编写接受可变数量参数（可变参数方法）的方法：你可以使用参数数组，该数组通过使用 params 关键字声明。要了解参数数组如何解决此问题，首先了解普通数组的用途和不足之处会有所帮助。

### 使用数组参数

假设你想编写一个方法来确定作为参数传递的一组值中的最小值。一种方法是使用数组。例如，要查找多个 int 值中的最小值，你可以编写一个名为 Min 的静态方法，带有一个表示 int 值数组的单个参数：

```csharp
class Util
{
    public static int Min(int[] paramList)
    {
        // Verify that the caller has provided at least one parameter.
        // If not, throw an ArgumentException exception – it is not possible
        // to find the smallest value in an empty list.
        if (paramList == null || paramList.Length == 0)
        {
            throw new ArgumentException("Util.Min: not enough arguments");
        }

        // Set the current minimum value found in the list of parameters to the first item.
        int currentMin = paramList[0];

        // Iterate through the list of parameters, searching to see whether any of them
        // are smaller than the value held in currentMin.
        foreach (int i in paramList)
        {
            // If the loop finds an item that is smaller than the value held in
            // currentMin, then set currentMin to this value.
            if (i < currentMin)
            {
```





currentMin = i;
}
// At the end of the loop, currentMin holds the value of the smallest
// item in the list of parameters, so return this value.
return currentMin;
}

> 注意 ArgumentException 类专门设计用于在方法提供的参数不满足方法要求时由方法抛出。

To use the Min method to find the minimum of two int variables named first and second, you can write this:

```
int[] array = new int[2];
array[0] = first;
array[1] = second;
int min = Utils.Min(array);
```

And to use the Min method to find the minimum of three int variables (named first, second, and third), you can write this:

```
int[] array = new int[3];
array[0] = first;
array[1] = second;
array[2] = third;
int min = Utils.Min(array);
```

You can see that this solution avoids the need for a large number of overloads, but it does so at a price: you must write additional code to populate the array that you pass in. You can, of course, use an anonymous array if you prefer, like this:

```
int min = Utils.Min(new int[] {first, second, third});
```

However, the point is that you still need to create and populate an array, and the syntax can get a little confusing. The solution is to get the compiler to write some of this code for you by using a params array as the parameter to the Min method.

## 声明 params 数组

Using a params array, you can pass a variable number of arguments to a method. You indicate a params array by using the params keyword as an array parameter modifier when you define the method parameters. For example, here’s Min again—this time with its array parameter declared as a params array:

```
class Utils
{
    public static int Min(params int[] paramList)
    {
        // code exactly as before
    }
}
```

The effect of the params keyword on the Min method is that it enables you to call the method by using any number of integer arguments without worrying about creating an array. For example, to find the minimum of two integer values, you can simply write this:

```
int min = Utils.Min(first, second);
```

The compiler translates this call into code similar to this:

```
int[] array = new int[2];
array[0] = first;
array[1] = second;
int min = Utils.Min(array);
```

To find the minimum of three integer values, you write the code shown here, which is also converted by the compiler to the corresponding code that uses an array:

```
int min = Utils.Min(first, second, third);
```

Both calls to Min (one call with two arguments and the other with three arguments) resolve to the same Min method with the params keyword. And, as you can probably guess, you can call this Min method with any number of int arguments. The compiler just counts the number of int arguments, creates an int array of that size, fills the array with the arguments, and then calls the method by passing the single array parameter.

> **注意** If you're a C or C++ programmer, you might recognize params as a type-safe equivalent of the varargs macros from the stdarg.h header file. Java also has a varargs facility that operates similarly.

There are several points worth noting about params arrays:

- You can't use the params keyword with multidimensional arrays. For example, the code in the following example will not compile:

```
// compile-time error
public static int Min(params int[,] table)
...
```

- You can't overload a method based solely on the params keyword. The params keyword does not form part of a method's signature, as shown in this example. Here, the compiler would not be able to distinguish between these methods in code that calls them:

```
// compile-time error: duplicate declaration
public static int Min(int[] paramList)
...
public static int Min(params int[] paramList)
...
```

- You're not allowed to specify the ref or out modifier with params arrays, as shown in this example:

```
// compile-time errors
public static int Min(ref params int[] paramList)
public static int Min(out params int[] paramList)
...
```

- A params array must be the last parameter. (This means you can have only one params array per method.) Consider this example:

```
// compile-time error
public static int Min(params int[] paramList, int i)
...
```

- A non-params method always takes priority over a params method. This means you can still create an overloaded version of a method for the common cases, such as in the following example:

```
public static int Min(int leftHandSide, int rightHandSide)
...
public static int Min(params int[] paramList)
...
```

The first version of the Min method is used when it's called using two int arguments. The second version is used if any other number of int arguments is supplied. This includes the case in which the method is called with no arguments. Adding the non-params array method might be a useful optimization technique because the compiler won't have to create and populate so many arrays.

## 使用 params object[]

A parameter array of type int is very useful. With it, you can pass any number of int arguments in a method call. However, what if not only the number of arguments varies, but also the argument type? C# has a way to solve this problem, too. The technique is based on the facts that object is the root of all classes and that the compiler can generate code that converts value types (things that aren't classes) to objects by using boxing, as described in Chapter 8, “Understanding values and references.”

You can use a parameters array of type object to declare a method that accepts any number of object arguments, allowing the arguments passed in to be of any type. Look at this example:

```
class Black
{
public static void Hole(params object[] paramList)
...
}
```

I call this method Black.Hole because no argument can escape from it:

- You can pass the method no arguments at all, in which case the compiler will pass an object array whose length is 0:

  Black.Hole(); // converted to Black.Hole(new object[0]);

- You can call the Black.Hole method by passing null as the argument. An array is a reference type, so you're allowed to initialize an array with null:

  Black.Hole(null);

- You can pass the Black.Hole method an actual array. In other words, you can manually create the array normally generated by the compiler:

  object[] array = new object[2];
  array[0] = "forty two";
  array[1] = 42;
  Black.Hole(array);

- You can pass the Black.Hole method arguments of different types, and these arguments will automatically be wrapped inside an object array:

  Black.Hole("forty two", 42);
  //converted to Black.Hole(new object[]{"forty two", 42});

## Console.WriteLine 方法

The Console class contains many overloads for the WriteLine method. One of these overloads looks like this:

```
public static void WriteLine(string format, params object[] arg);
```

Although string interpolation has very nearly made this version of the WriteLine method redundant, this overload was frequently used in previous editions of the C# language. This overload enables the WriteLine method to support a format string argument that contains numeric placeholders, each of which can be replaced at runtime with a variable of any type that is specified as a list of parameters (placeholder {i} is replaced with the ith variable in the list that follows).

Here's an example of a call to this method (the variables fname and lname are strings, mi is a char, and age is an int):

```
Console.WriteLine("First name:{0}, Middle Initial:{1}, Last name:{2}, Age:{3}",
fname, mi, lname, age);
```

The compiler resolves this call to the following:

```
Console.WriteLine("First name:{0}, Middle Initial:{1}, Last name:{2}, Age:{3}",
new object[]{fname, mi, lname, age});
```

## 使用 params 数组

In the following exercise, you'll implement and test a static method named Sum. The purpose of this method is to calculate the sum of a variable number of int arguments passed to it, returning the result as an int. You'll do this by writing Sum to take a params int[] parameter. You'll implement two checks on the params parameter to ensure that the Sum method is completely robust. You will then call the Sum method with a variety of different arguments to test it.

### To write a params array method

- 1. Start Microsoft Visual Studio 2022, if it is not already running.

- 2. Open the **ParamsArray** solution, which is located in the **\\Microsoft Press\\VCSBS\\Chapter 11\\ ParamsArray** folder in your **Documents** folder.

The ParamsArray project contains the Program class in the Program.cs file, including the doWork method framework you've seen in previous chapters. You'll implement the Sum method as a static method of another class called Utils (short for utility), which you'll add to the project.

- 3. In Solution Explorer, right-click the ParamsArray project in the ParamsArray solution, point to **Add**, and then select **Class**.

- 4. In the **Add New Item ParamsArray** dialog, in the middle pane, select the **Class** template. In the **Name** box, type **Utils.cs**, and then select **Add**.

The Utils.cs file is created and added to the project. It contains an empty class named Utils in the ParamsArray namespace.

- 5. Add a public static method named **Sum** to the **Utils** class. This method should return an **int** and accept a params array of int values named **paramList**. It should look like this:

```
public static int Sum(params int[] paramList)
{
}
```

The first step in implementing the Sum method is to check the paramList parameter. This parameter can contain a valid set of integers, can be null, or can be an array of zero length. In the latter two cases, it's difficult to calculate the sum, so the best option is to throw an ArgumentException exception. (You could argue that the sum of the integers in a zero-length array is 0, but you'll treat this situation as an exception in this example.)

- 6. Add the following code shown in bold to **Sum**. This code throws an **ArgumentException** exception if **paramList** is **null**. The **Sum** method should now look like this:

```
public static int Sum(params int[] paramList)
{
    if (paramList == null)
    {
        throw new ArgumentException("Utils.Sum: null parameter list");
    }
}





7. 向 Sum 方法添加代码，如果参数列表数组的长度为 0，则引发 ArgumentException 异常，如下面粗体所示：

```csharp
public static int Sum(params int[] paramList)
{
    if (paramList is null)
    {
        throw new ArgumentException("Utils.Sum: null parameter list");
    }

    if (paramList.Length == 0)
    {
        throw new ArgumentException("Utils.Sum: empty parameter list");
    }
}
```

如果数组通过这两项测试，下一步是将数组内的所有元素相加。可以使用 foreach 语句来完成此操作，并且需要一个局部变量来保存运行总计。

8. 在前一步的代码之后直接声明一个名为 sumTotal 的整数变量并将其初始化为 0。

```csharp
public static int Sum(params int[] paramList)
{
    ...
    if (paramList.Length == 0)
    {
        throw new ArgumentException("Utils.Sum: empty parameter list");
    }

    int sumTotal = 0;
}
```

9. 向 Sum 方法添加一个 foreach 语句以遍历 paramList 数组。此 foreach 循环的主体应将数组中的每个元素添加到 sumTotal。在方法末尾，使用 return 语句返回 sumTotal 的值，如下面粗体所示：

```csharp
public static int Sum(params int[] paramList)
{
    ...
    int sumTotal = 0;
    foreach (int i in paramList)
    {
        sumTotal += i;
    }
    return sumTotal;
}
```

10. 在“生成”菜单上，选择“生成解决方案”，然后确认解决方案没有任何错误生成。

## 测试 Utils.Sum 方法

- 1. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。
- 2. 在“代码和文本编辑器”窗口中，删除 // TODO: 注释，并向 doWork 方法添加以下语句：
   Console.WriteLine(Utils.Sum(null));
- 3. 在“调试”菜单上，选择“启动但不调试”。
   程序生成并运行，向控制台写入以下消息：
   Exception: Utils.Sum: null parameter list
   这确认了方法中的第一个检查有效。
- 4. 按 Enter 关闭程序并返回到 Visual Studio 2022。
- 5. 在“代码和文本编辑器”窗口中，按如下所示更改 doWork 中对 Console.WriteLine 的调用：
   Console.WriteLine(Utils.Sum());
   这次，不带任何参数调用该方法。编译器将空参数列表转换为空数组。
- 6. 在“调试”菜单上，选择“启动但不调试”。
   程序生成并运行，向控制台写入以下消息：
   Exception: Utils.Sum: empty parameter list
   这确认了方法中的第二个检查有效。
- 7. 按 Enter 关闭程序并返回到 Visual Studio 2022。
- 8. 按如下所示更改 doWork 中对 Console.WriteLine 的调用：
   Console.WriteLine(Utils.Sum(10, 9, 8, 7, 6, 5, 4, 3, 2, 1));
- 9. 在“调试”菜单上，选择“启动但不调试”。
   验证程序生成、运行，并向控制台写入值 55。
- 10. 按 Enter 关闭应用程序并返回到 Visual Studio 2022。

## 比较参数数组和可选参数

第 3 章“编写方法和应用作用域”说明了如何定义接受可选参数的方法。乍一看，使用参数数组的方法和接受可选参数的方法之间似乎存在一定的重叠。然而，它们之间存在根本差异：

- 接受可选参数的方法仍然具有固定的参数列表，并且不能传递任意参数列表。编译器生成代码，在方法运行前为任何缺失的参数将默认值插入堆栈，并且该方法不知道哪些参数是由调用方提供的，哪些是编译器生成的默认值。
- 使用参数数组的方法实际上具有完全任意的参数列表，并且它们都没有默认值。此外，该方法可以准确确定调用方提供了多少个参数。

通常，对于可以接受任意数量参数（包括没有参数）的方法，使用参数数组；而在不方便强制调用方为每个参数提供参数的情况下，才使用可选参数。

还有一种情况值得深思。如果定义一个接受参数列表的方法，并提供一个接受可选参数的重载，那么如果调用语句中的参数列表同时匹配两个方法签名，并不总是立即清楚会调用哪个版本的方法。你将在本章的最后一个练习中调查此场景。

### 比较 params 数组和可选参数

- 1. 返回到 Visual Studio 2022 中的 ParamsArray 解决方案，并在“代码和文本编辑器”窗口中显示 Utils.cs 文件。
- 2. 向 Utils 类中的 Sum 方法开头添加如下粗体所示的 Console.WriteLine 语句：

```csharp
public static int Sum(params int[] paramList)
{
    Console.WriteLine("Using parameter list");
    ...
}
```

- 3. 向 Utils 类添加另一个 Sum 方法实现。此版本应接受四个可选 int 参数，每个参数的默认值均为 0。在方法主体中，输出消息“Using optional parameters”。然后计算并返回四个参数的和。完成的方法应如下面粗体所示的代码：

```csharp
class Utils
{
    ... public static int Sum(int param1 = 0, int param2 = 0, int param3 = 0, int param4 = 0)
    {
        Console.WriteLine("Using optional parameters");
        int sumTotal = param1 + param2 + param3 + param4;
        return sumTotal;
    }
}
```

- 4. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。
- 5. 在 doWork 方法中，注释掉现有代码，然后添加以下语句：

```
Console.WriteLine(Utils.Sum(2, 4, 6, 8));
```

此语句调用 Sum 方法，传递四个 int 参数。此调用同时匹配 Sum 方法的两个重载。
- 6. 在“调试”菜单上，选择“启动但不调试”以生成并运行应用程序。

当应用程序运行时，它显示以下消息：
Using optional parameters
20

在这种情况下，编译器生成了调用接受四个可选参数的方法的代码。这是与方法调用最匹配的方法版本。
- 7. 按 Enter 并返回到 Visual Studio。
- 8. 在 doWork 方法中，更改调用 Sum 方法的语句并删除最后一个参数 (8)，如下所示：

```
Console.WriteLine(Utils.Sum(2, 4, 6));
```

- 9. 在“调试”菜单上，选择“启动但不调试”以生成并运行应用程序。

当应用程序运行时，它显示以下消息：
Using optional parameters
12

编译器仍然生成了调用接受可选参数的方法的代码，即使方法签名与调用不完全匹配。在接受可选参数的方法和接受参数列表的方法之间进行选择时，C# 编译器将使用接受可选参数的方法。

- 10. 按 Enter 并返回到 Visual Studio。
- 11. 在 doWork 方法中，再次更改调用 Sum 方法的语句并添加两个更多参数（如下面粗体所示）：

```
Console.WriteLine(Utils.Sum(2, 4, 6, 8, 10));
```

- 12. 在“调试”菜单上，选择“启动但不调试”以生成并运行应用程序。

当应用程序运行时，它显示以下消息：

Using parameter list
30

这次，提供的参数比接受可选参数的方法指定的更多，因此编译器生成了调用接受参数数组的方法的代码。
- 13. 按 Enter 并返回到 Visual Studio。

## 摘要

在本章中，你学习了如何使用 params 数组定义可以接受任意数量参数的方法。你还了解了如何使用 object 类型的 params 数组创建接受任意数量任意类型参数的方法。最后，你了解了当编译器在调用接受参数数组的方法和接受可选参数的方法之间有选择时，它如何解析方法调用。

- 如果要继续下一章，请保持 Visual Studio 2022 运行并转到第 12 章“使用继承”。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到“保存”对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行此操作 |
|---|---|
| 编写接受给定类型任意数量参数的方法 | 编写参数为给定类型 params 数组的方法。例如，接受任意数量 bool 参数的方法声明如下：`someType Method(params bool[] flags) { ... }` |
| 编写接受任意类型任意数量参数的方法 | 编写参数为元素类型为 object 的 params 数组的方法。例如：`someType Method(params object[] paramList) { ... }` |





## 使用继承

完成本章后，您将能够：

- 了解什么是继承及其工作原理。
- 创建从基类继承特性的派生类。
- 使用 new、virtual 和 override 关键字控制方法隐藏和重写。
- 使用 protected 关键字限制继承层次结构中的可访问性。
- 定义扩展方法作为使用继承的替代机制。

继承是面向对象编程世界中的一个关键概念。您可以使用继承作为工具，在定义具有某些共同特征且彼此明显相关的不同类时避免重复。

假设您正在编写一个模拟工厂的应用程序，并希望指定经理和体力工人具有某些相似特征，但也有其他不同特征。例如，两者都分配有员工参考编号，但各自执行不同的任务。

继承在此处证明很有用。通过继承，您可以创建三个不同的类——经理、体力工人和所有员工——其中经理和体力工人类从所有员工类继承某些特征。本章正是关于此内容。

## 什么是继承？

如果您向几位经验丰富的程序员询问继承一词的含义，您通常会得到不同且相互冲突的答案。部分困惑源于继承一词本身有几个微妙不同的含义。如果有人在遗嘱中将某物遗赠给您，据说您继承了它。同样，我们说您从母亲那里继承了一半的基因，从父亲那里继承了一半的基因。这两个词的用法与编程中的继承关系不大。

编程中的继承全在于对类进行分类，或者更准确地说，是类之间的关系。例如，当您在学校时，您可能学习过哺乳动物，并且知道马和鲸鱼是哺乳动物的例子。两者都具有哺乳动物的所有属性（它呼吸空气，它哺育幼崽，它是恒温动物，等等），但两者也各自有自己的特殊功能（马有蹄，但鲸鱼有鳍肢和尾鳍）。

您如何在程序中建模马和鲸鱼？一种方法是创建两个名为 Horse 和 Whale 的不同类。两者都可以实现该类型哺乳动物特有的行为，例如 Trot（用于马）或 Swim（用于鲸鱼），各有其方式。但是马和鲸鱼共有的行为呢，例如 Breathe 和 SuckleYoung？虽然您可以将这些名称的重复方法添加到两个类中，但这种情况会成为维护噩梦，尤其是如果您还决定开始建模其他类型的哺乳动物，例如 Human 和 Aardvark。

在 C# 中，您可以使用类继承来解决这些问题。马、鲸鱼、人类和土豚都是哺乳动物的类型，因此您可以创建一个名为 Mammal 的类，为这些类型提供常见功能。然后，您可以声明 Horse、Whale、Human 和 Aardvark 类都继承自 Mammal。这些类自动包含 Mammal 类的功能（Breathe、SuckleYoung 等），以及特定类型哺乳动物的功能（例如，Horse 类的 Trot 方法和 Whale 类的 Swim 方法）。然后，如果您需要修改常见方法（例如 Breathe）的工作方式，只需在一个地方更改它：Mammal 类。

## 使用继承

您使用以下语法声明一个类继承自另一个类：

```
class DerivedClass : BaseClass
{
    ...
}
```

派生类继承自基类，基类中的方法成为派生类的一部分。

在 C# 中，一个类最多只能派生自一个基类；一个类不能派生自两个或多个类。但是，除非 DerivedClass 被声明为 sealed，否则您可以使用相同的语法派生其他继承自 DerivedClass 的类。（您将在第 13 章“创建接口和定义抽象类”中了解密封类。）

```
class DerivedSubClass : DerivedClass
{
    ...
}
```

继续前面描述的示例，您可以按如下方式声明 Mammal 类。Breathe 和 SuckleYoung 方法是所有哺乳动物共有的。

```
class Mammal
{
    public void Breathe()
    {
        ...
    }

    public void SuckleYoung()
    {
        ...
    }

    ...
}
```

然后，您可以为每种不同类型的哺乳动物定义类，根据需要添加更多方法，如以下示例所示：

```
class Horse : Mammal
{
    ...
    public void Trot()
    {
        ...
    }
    ...
}
```

```
class Whale : Mammal
{
    ...
    public void Swim()
    {
        ...
    }
    ...
}
```

> 注意 如果您是 C++ 程序员，请注意，您无法也不能显式指定继承是 public、private 还是 protected。C# 继承始终是隐式 public。如果您熟悉 Java，请注意冒号的使用以及没有 extends 关键字。

如果您在应用程序中创建一个 Horse 对象，您可以调用 Trot、Breathe 和 SuckleYoung 方法：

```
Horse myHorse = new Horse();
myHorse.Trot();
myHorse.Breathe();
myHorse.SuckleYoung();
```

同样，您可以创建一个 Whale 对象，但这次您可以调用 Swim、Breathe 和 SuckleYoung 方法；Trot 不可用，因为它仅在 Horse 类中定义。

重要 继承仅适用于类，不适用于结构。您不能使用结构定义自己的继承层次结构，也不能定义从类或另一个结构派生的结构。

所有结构实际上都继承自名为 System.ValueType 的抽象类。（第 13 章探讨抽象类。）这纯粹是 Microsoft .NET 库定义基于堆栈的值类型的常见行为的实现细节；您不太可能在自己的应用程序中直接使用 ValueType。

## 再探 System.Object 类

System.Object 类是所有类的根类。所有类都隐式派生自 System.Object。因此，C# 编译器会悄悄地将 Mammal 类重写为以下代码（如果您真的想要，可以显式编写）：

```
class Mammal : System.Object
{
    ...
}
```

System.Object 类中的任何方法都会自动沿继承链传递给从 Mammal 派生的类，例如 Horse 和 Whale。从实际角度来看，这意味着您定义的所有类都会自动继承 System.Object 类的所有功能。这包括 ToString 等方法（在第 2 章“使用变量、运算符和表达式”中讨论），该方法用于将对象转换为字符串，通常用于显示目的。

## 调用基类构造函数

除了继承的方法外，派生类还自动包含基类中的所有字段。创建对象时，这些字段通常需要初始化。您通常在构造函数中执行此类初始化。请记住，所有类至少有一个构造函数。（如果您不提供一个，编译器会为您生成一个默认构造函数。）

派生类中的构造函数在初始化过程中调用其基类的构造函数是一种良好做法，这使基类构造函数能够执行其所需的任何其他初始化。定义继承类的构造函数时，可以使用 base 关键字来调用基类构造函数，如以下示例所示：

```
class Mammal // base class
{
    public Mammal(string name) // constructor for base class
    {
        ...
    }
    ...
}
```

```
class Horse : Mammal // derived class
{
    public Horse(string name)
        : base(name) // calls Mammal(name)
    {
        ...
    }
}
```

如果您在派生类构造函数中没有显式调用基类构造函数，编译器会尝试在执行派生类构造函数中的代码之前，悄悄插入对基类默认构造函数的调用。以先前的示例为例，编译器将其重写如下：

```
class Horse : Mammal
{
    public Horse(string name)
    {
        ...
    }
    ...
}
```

为：

```
class Horse : Mammal
{
    public Horse(string name)
        : base()
    {
        ...
    }
    ...
}
```

如果 Mammal 有一个公共默认构造函数，则此方法有效。但是，并非所有类都有公共默认构造函数。例如，请记住，编译器仅在您未编写任何非默认构造函数时才生成默认构造函数。在这种情况下，忘记调用正确的基类构造函数会导致编译时错误。

## 类的赋值

本书之前的示例展示了如何使用类类型声明变量以及如何使用 new 关键字创建对象。还有示例说明 C# 的类型检查规则如何阻止您将一个类型的对象分配给声明为另一个类型的变量。例如，给定此处显示的 Mammal、Horse 和 Whale 类的定义，这些定义后面的代码是非法的：

```
class Mammal
{
    ...
}
```




class Horse : Mammal
{
    ...
}

class Whale : Mammal
{
    ...
}
...
Horse myHorse = new Horse(...);
Whale myWhale = myHorse; // error - different types

但是，只要所使用的类型是继承层次结构中更高层的类，就可以使用不同类型的变量来引用对象。因此，以下语句是合法的：

```
Horse myHorse = new Horse(...);
Mammal myMammal = myHorse; // legal, Mammal is the base class of Horse
```

从逻辑上思考，所有的马都是哺乳动物，因此可以安全地将类型为 Horse 的对象赋值给类型为 Mammal 的变量。继承层次结构意味着，你可以将 Horse 对象简单地视为一种特殊的 Mammal 对象；它拥有 Mammal 对象的所有内容，再加上你在 Horse 类中添加的任何方法和字段所定义的少量额外内容。你也可以让 Mammal 变量引用 Whale 对象。

但是，有一个重大限制：当使用 Mammal 变量引用 Horse 或 Whale 对象时，只能访问由 Mammal 类定义的方法和字段。Horse 或 Whale 类定义的任何其他方法都不通过 Mammal 类可见。

```
Horse myHorse = new Horse(...);
Mammal myMammal = myHorse;
myMammal.Breathe(); // OK - Breathe is part of the Mammal class
myMammal.Trot(); // error - Trot is not part of the Mammal class
```

> 注意 前面的讨论解释了为什么你可以将几乎任何内容赋值给对象变量。请记住，object 是 System.Object 的别名，所有类都直接或间接地继承自 System.Object。

请注意，相反的情况并不成立。你不能毫无保留地将 Mammal 对象赋值给 Horse 变量：

```
Mammal myMammal = new Mammal(...);
Horse myHorse = myMammal; // error
```

这看起来像是一个奇怪的限制，但请记住，并非所有 Mammal 对象都是 Horse 对象。有些可能是 Whale 对象。只要你先检查 Mammal 对象确实是 Horse 对象，就可以将 Mammal 对象赋值给 Horse 对象，方法是使用 as 或 is 运算符，或者使用强制转换。（第 7 章“创建和管理类和对象”讨论了 is 和 as 运算符以及强制转换。）

接下来的代码示例使用 as 运算符来检查 myMammal 是否引用 Horse 对象，如果是，则对 myHorseAgain 的赋值会导致 myHorseAgain 引用同一个 Horse 对象。如果 myMammal 引用 Mammal 类中的其他类型的对象，则 as 运算符返回 null：

```
Horse myHorse = new Horse(...);
Mammal myMammal = myHorse; // myMammal refers to a Horse
...
Horse myHorseAgain = myMammal as Horse; // OK - myMammal was a Horse
...
Whale myWhale = new Whale(...);
myMammal = myWhale;
...
myHorseAgain = myMammal as Horse; // returns null - myMammal was a Whale
```

## 声明新方法

在计算机编程领域，最困难的任务之一是为标识符构思独特且有意义的名称。如果你正在为一个类定义方法，而该类是继承层次结构的一部分，迟早你会尝试重用层次结构中更高层某个类已经使用的名称。如果基类和派生类恰好声明了两个具有相同签名的方法，编译应用程序时你会收到一条警告。

> 注意 方法签名是指方法的名称及其参数的数量和类型，但不包括返回类型。两个名称相同且接受相同参数列表的方法具有相同的签名，即使它们返回的类型不同。

派生类中的方法会掩盖（或隐藏）基类中具有相同签名的方法。例如，如果你编译以下代码，编译器会生成一条警告消息，告知你 Horse.Talk 隐藏了继承的方法 Mammal.Talk：

```
class Mammal
{
...
public void Talk() // assume that all mammals can talk
{
... 
}
}

class Horse : Mammal
{
...
public void Talk() // horses talk in a different way from other mammals!
{
... 
}
}
```

虽然你的代码可以编译和运行，但你应该认真对待此警告。如果另一个类从 Horse 派生并调用 Talk 方法，它可能期望调用 Mammal 类中实现的方法。但是，Horse 类中的 Talk 方法隐藏了 Mammal 类中的 Talk 方法，因此会改为调用 Horse.Talk 方法。

大多数情况下，这种巧合最多只是造成混淆，你应该考虑重命名方法以避免冲突。但是，如果你确定希望两个方法具有相同的签名，从而隐藏 Mammal.Talk 方法，可以通过使用 new 关键字来禁用警告，如下所示：

```
class Mammal
{
    ...
    public void Talk()
    {
        ...
    }
}
```

```
class Horse : Mammal
{
    ...
    new public void Talk()
    {
        ...
    }
}
```

像这样使用 new 关键字并不会改变两个方法完全无关且仍然存在隐藏这一事实。它只是关闭了警告。实际上，new 关键字的意思是：“我知道我在做什么，所以不要再显示这些警告了。”

## 声明虚方法

有时，你确实想要隐藏基类中方法的实现方式。例如，考虑 System.Object 中的 ToString 方法。ToString 的目的是将对象转换为其字符串表示形式。由于此方法非常有用，它是 System.Object 类的成员，从而自动为所有类提供一个 ToString 方法。但是，System.Object 实现的 ToString 版本如何知道如何将派生类的实例转换为字符串呢？派生类可能包含任意数量的字段，这些字段具有有趣的值，应该成为字符串的一部分。答案是，System.Object 中的 ToString 实现实际上有点简单。它所能做的全部就是将对象转换为包含其类型名称的字符串，例如“Mammal”或“Horse”。归根结底，这并不十分有用。那么，为什么要提供一个如此无用的方法呢？回答这个第二个问题需要仔细思考。

显然，ToString 在概念上是个好主意，所有类都应该提供一个可用于将对象转换为字符串以供显示或调试的方法。只是其实现需要关注。事实上，你不应该调用 System.Object 定义的 ToString 方法；它只是一个占位符。相反，你可能会发现，在定义的每个类中提供自己的 ToString 版本，覆盖 System.Object 中的默认实现更有用。System.Object 中的版本仅作为安全网存在，以防某个类没有实现或不需要其自己的特定版本的 ToString 方法。

> 注意 你应该清楚覆盖方法和隐藏方法之间的区别。覆盖方法是为同一方法提供不同实现的机制；这些方法都是相关的，因为它们旨在执行相同的任务，但以类特定的方式。隐藏方法是用另一个方法替换一个方法的手段；这些方法通常无关，可能执行完全不同的任务。覆盖方法是一个有用的编程概念；隐藏方法通常是一个错误。

一个旨在被覆盖的方法称为虚方法。你可以使用 virtual 关键字将方法标记为虚方法。例如，System.Object 类中的 ToString 方法定义如下：

```
namespace System
{
    class Object
    {
        public virtual string ToString()
        {
            ...
        }
        ...
    }
    ...
}
```

> 注意 如果你有 Java 开发经验，应该注意 C# 方法默认不是虚方法。

## 声明覆盖方法

如果基类声明某个方法是虚方法，派生类可以使用 override 关键字声明该方法的另一个实现，如下所示：

```
class Horse : Mammal
{
    ...
    public override string ToString()
    {
        ...
    }
}
```

派生类中方法的新实现可以使用 base 关键字调用基类中方法的原始实现，如下所示：

```
public override string ToString()
{
    string temp = base.ToString();
    ...
}
```




当你使用 virtual 和 override 关键字声明多态方法时，必须遵循一些重要规则（将在即将到来的侧边栏“虚方法和多态”中讨论）。

- 虚方法不能是私有的；它旨在通过继承向其他类公开。同样，重写方法也不能是私有的，因为一个类不能更改其继承的方法的保护级别。但是，重写方法可以具有称为受保护访问的特殊隐私形式，如下一节所述。

- 虚方法和重写方法的签名必须相同；它们必须具有相同的名称、参数数量和参数类型。此外，两种方法都必须返回相同的类型。

- 只能重写虚方法。如果基类方法不是虚方法且你尝试重写它，将会出现编译时错误。这是合理的；应该由基类的设计者决定其方法是否可以被重写。

- 如果派生类没有使用 override 关键字声明该方法，则它不会重写基类方法；它会隐藏该方法。换句话说，它变成了一个恰好具有相同名称的完全不同方法的实现。与之前一样，这会导致编译时警告，你可以通过使用 new 关键字（如前所述）来禁用该警告。

- 重写方法是隐式虚方法，并且可以在更深层的派生类中被重写。但是，不允许使用 virtual 关键字显式声明重写方法是虚方法。

## 虚方法和多态

使用虚方法，你可以根据在运行时动态确定的对象类型，调用同一方法的不同版本。考虑以下定义前面所述 Mammal 层次结构变体的类示例：

```csharp
class Mammal
{
    ...
    public virtual string GetTypeName()
    {
        return "This is a mammal";
    }
}

class Horse : Mammal
{
    ...
    public override string GetTypeName()
    {
        return "This is a horse";
    }
}

class Whale : Mammal
{
    ...
    public override string GetTypeName()
    {
        return "This is a whale";
    }
}

class Aardvark : Mammal
{
    ...
}
```

有两点需要注意：首先，Horse 和 Whale 类中 GetTypeName 方法使用的 override 关键字；其次，Aardvark 类没有 GetTypeName 方法。

现在检查以下代码块：

```csharp
Mammal myMammal;
Horse myHorse = new Horse(...);
Whale myWhale = new Whale(...);
Aardvark myAardvark = new Aardvark(...);

myMammal = myHorse;
Console.WriteLine(myMammal.GetTypeName()); // Horse
myMammal = myWhale;
Console.WriteLine(myMammal.GetTypeName()); // whale
myMammal = myAardvark;
Console.WriteLine(myMammal.GetTypeName()); // Aardvark
```

三个不同的 Console.WriteLine 语句将输出什么？乍一看，你会期望它们都打印 "这是一只哺乳动物"，因为每个语句都在 myMammal 变量（是一个 Mammal 对象）上调用 GetTypeName 方法。但是，在第一种情况下，你可以看到 myMammal 实际上是对 Horse 对象的引用。（请记住，你可以将 Horse 对象分配给 Mammal 变量，因为 Horse 类继承自 Mammal 类。）由于 GetTypeName 方法定义为虚方法，运行时确定应调用 Horse.GetTypeName 方法，因此该语句实际打印消息 "这是一匹马"。相同的逻辑适用于第二个 Console.WriteLine 语句，它输出消息 "这是一头鲸鱼"。第三个语句在 Aardvark 对象上调用 Console.WriteLine。但是，Aardvark 类没有 GetTypeName 方法，因此会调用 Mammal 类中的默认方法，返回字符串 "这是一只哺乳动物"。

同一语句根据其上下文调用不同方法的这种现象称为多态，字面意思是“多种形式”。

## 理解受保护访问

public 和 private 关键字创建两种可访问性的极端：

- 类的公共字段和方法对所有人可访问。

- 类的私有字段和方法仅对类本身可访问。

在孤立地考虑类时，这两种极端是足够的。但是，正如所有经验丰富的面向对象程序员所知，孤立的类无法解决复杂问题。

继承是连接类的一种强大方式，派生类与其基类之间显然存在特殊而紧密的关系。通常，基类允许派生类访问其某些成员，同时将这些成员对不属于继承层次结构的类隐藏，这很有用。在这种情况下，你可以使用 protected 关键字标记成员。

其工作原理如下：

- 如果类 A 派生自类 B，则它可以访问类 B 的受保护类成员。换句话说，在派生类 A 内部，类 B 的受保护成员实际上是公共的。

- 如果类 A 不派生自类 B，则它不能访问类 B 的任何受保护成员。因此，在类 A 内部，类 B 的受保护成员实际上是私有的。

C# 为程序员提供了将方法和字段声明为受保护的完全自由。但是，大多数面向对象编程指南建议你尽可能将字段严格保持私有，仅在必要时放宽这些限制。公共字段违反封装，因为类的所有用户都对字段具有直接、不受限制的访问权限。受保护字段对类的用户保持封装，对于这些用户，受保护字段不可访问。但是，受保护字段仍然允许继承自基类的其他类违反封装。

注意：你不仅可以在派生类中访问受保护的基类成员，还可以在从派生类派生的类中访问。

在以下练习中，你将定义一个简单的类层次结构来建模不同类型的车辆。你将定义一个名为 Vehicle 的基类和名为 Airplane 和 Car 的派生类。你将在 Vehicle 类中定义名为 StartEngine 和 StopEngine 的公共方法，并将一些特定于这些类的方法添加到两个派生类中。最后，你将向 Vehicle 类添加一个名为 Drive 的虚方法，并在两个派生类中重写此方法的默认实现。

## 创建类层次结构

- 1. 启动 Microsoft Visual Studio 2022（如果尚未运行）。

- 2. 打开 Vehicles 解决方案，它位于你的文档文件夹中的 **\Microsoft Press\VCSBS\第 12 章\ Vehicles** 文件夹中。

Vehicles 项目包含文件 Program.cs，该文件定义了 Program 类，其中包含你在以前练习中见过的 Main 和 doWork 方法。

- 3. 在解决方案资源管理器中，右键单击 Vehicles 项目，指向“添加”，然后选择“类”。

将打开“添加新项目 – Vehicles”对话框。

- 4. 在“添加新项目 – Vehicles”对话框中，验证“类”模板已被突出显示。在“名称”框中，键入 Vehicle.cs，然后选择“添加”。

将创建文件 Vehicle.cs 并将其添加到项目中，它将出现在“代码和文本编辑器”窗口中。该文件包含名为 Vehicle 的空类的定义。

- 5. 将 StartEngine 和 StopEngine 方法添加到 Vehicle 类中，如下面的粗体所示：

```csharp
class Vehicle
{
    public void StartEngine(string noiseToMakeWhenStarting)
    {
        Console.WriteLine($"Starting engine: {noiseToMakeWhenStarting}");
    }

    public void StopEngine(string noiseToMakeWhenStopping)
    {
        Console.WriteLine($"Stopping engine: {noiseToMakeWhenStopping}");
    }
}
```

所有从 Vehicle 类派生的类都将继承这些方法。noiseToMakeWhenStarting 和 noiseToMakeWhenStopping 参数的值对于每种类型的车辆都将不同，并将帮助你稍后识别正在启动和停止哪辆车。

- 6. 在“项目”菜单上，选择“添加类”。

“添加新项目 – Vehicles”对话框将再次打开。

- 7. 在“名称”框中，键入 Airplane.cs，然后选择“添加”。

将一个包含名为 Airplane 的类的新文件添加到项目中，它将出现在“代码和文本编辑器”窗口中。

- 8. 在“代码和文本编辑器”窗口中，修改 Airplane 类的定义，使其继承自 Vehicle 类，如下面的粗体所示：

```csharp
class Airplane : Vehicle
{
}
```





- 9. 将 TakeOff 和 Land 方法添加到 Airplane 类中，如以下代码中粗体所示：

```csharp
class Airplane : Vehicle
{
    public void TakeOff()
    {
        Console.WriteLine("Taking off");
    }

    public void Land()
    {
        Console.WriteLine("Landing");
    }
}
```

- 10. 在“项目”菜单上，选择“添加类”。将再次打开“添加新项目 – 车辆”对话框。

- 11. 在“名称”文本框中，键入 Car.cs，然后选择“添加”。一个包含名为 Car 的类的新文件将添加到项目中，并在“代码和文本编辑器”窗口中出现。

- 12. 在“代码和文本编辑器”窗口中，修改 Car 类的定义，使其从 Vehicle 类派生，如这里粗体所示：

```csharp
class Car : Vehicle
{
}
```

- 13. 将 Accelerate 和 Brake 方法添加到 Car 类中，如以下代码中粗体所示：

```csharp
class Car : Vehicle
{
    public void Accelerate()
    {
        Console.WriteLine("Accelerating");
    }

    public void Brake()
    {
        Console.WriteLine("Braking");
    }
}
```

- 14. 在“代码和文本编辑器”窗口中显示 Vehicle.cs 文件。

- 15. 将 virtual Drive 方法添加到 Vehicle 类中，如这里粗体所示：

```csharp
class Vehicle
{
    ...
    public virtual void Drive()
    {
        Console.WriteLine("Default implementation of the Drive method");
    }
}
```

- 16. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。

- 17. 在 doWork 方法中，删除 // TODO: 注释，并添加粗体所示的代码，以创建 Airplane 类的实例并通过模拟快速飞机之旅来测试其方法，如下所示：

```
static void doWork()
{
    Console.WriteLine("Journey by airplane:");
    Airplane myPlane = new Airplane();
    myPlane.StartEngine("Contact");
    myPlane.TakeOff();
    myPlane.Drive();
    myPlane.Land();
    myPlane.StopEngine("Whirr");
}
```

- 18. 将以下语句（粗体所示）添加到刚刚编写的代码之后的 doWork 方法中。这些语句创建 Car 类的实例并测试其方法。

```
static void doWork()
{
    ...
    Console.WriteLine();
    Console.WriteLine("Journey by car:");
    Car myCar = new Car();
    myCar.StartEngine("Brrm brm");
    myCar.Accelerate();
    myCar.Drive();
    myCar.Brake();
    myCar.StopEngine("Phut phut");
}
```

- 19. 在“调试”菜单上，选择“启动不调试”。

在控制台窗口中，验证程序输出模拟飞机和汽车旅程不同阶段的消息，如以下图像所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_331_0.png)

请注意，两种交通方式都调用 virtual Drive 方法的默认实现，因为目前没有任何类重写此方法。

- 20. 按 Enter 关闭应用程序并返回到 Visual Studio 2022。

- 21. 在“代码和文本编辑器”窗口中显示 Airplane 类。按以下粗体所示重写 Airplane 类中的 Drive 方法：

```
class Airplane : Vehicle
{
    ...
    public override void Drive()
    {
        Console.WriteLine("Flying");
    }
}
```

请注意，IntelliSense 将显示可用 virtual 方法的列表。如果从 IntelliSense 列表中选择 Drive 方法，Visual Studio 会自动在代码中插入调用基方法的语句。如果发生这种情况，请删除该语句，因为此练习不需要它。

- 22. 在“代码和文本编辑器”窗口中显示 Car 类。按以下粗体所示重写 Car 类中的 Drive 方法：

```
class Car : Vehicle
{
    ...
    public override void Drive()
    {
        Console.WriteLine("Motoring");
    }
}
```

- 23. 在“调试”菜单上，选择“启动不调试”。

在控制台窗口中，当应用程序调用 Drive 方法时，Airplane 对象现在显示消息 Flying，Car 对象显示消息 Motoring：

![](img/9e8943a8ec32fe260d556824a524bdf0_332_0.png)

- 24. 按 **Enter** 关闭应用程序并返回到 Visual Studio 2022。

- 25. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。

- 26. 将此处粗体所示的语句添加到 doWork 方法的末尾：

```
static void doWork()
{
    ...
    Console.WriteLine("\nTesting polymorphism");
    Vehicle v = myCar;
    v.Drive();
    v = myPlane;
    v.Drive();
}
```

此代码测试 virtual Drive 方法提供的多态性。代码使用 Vehicle 变量创建对 Car 对象的引用（这是安全的，因为所有 Car 对象都是 Vehicle 对象），然后使用此 Vehicle 变量调用 Drive 方法。最后两条语句将 Vehicle 变量指向 Airplane 对象，并再次调用看似相同的 Drive 方法。

- 27. 在“调试”菜单上，选择 **启动不调试**。

- 28. 在控制台窗口中，验证是否出现与之前相同的消息，后跟以下文本：

```
Testing polymorphism
Motoring
Flying
```

Drive 方法是 virtual 的，因此运行时（而非编译器）会根据此变量引用的对象的实际类型，确定通过 Vehicle 变量调用 Drive 方法时应调用哪个版本。在第一种情况下，Vehicle 对象引用 Car 对象，因此应用程序调用 Car Drive 方法。在第二种情况下，Vehicle 对象引用 Airplane 对象，因此应用程序调用 Airplane Drive 方法。

- 29. 按 **Enter** 关闭应用程序并返回到 Visual Studio 2022。

## 创建扩展方法

继承是一项强大的功能，它使你能够通过创建从中派生的新类来扩展类的功能。但是，有时使用继承不是添加新行为的最合适机制，尤其是当你需要在不影响现有代码的情况下快速扩展类型时。

例如，假设你想向 int 类型添加一个新功能，例如一个名为 Negate 的方法，该方法返回整数当前包含的负等效值。（当然，你可以简单地使用一元减运算符 `[-]` 来执行相同的任务，但请耐心等待...）实现此目的的一种方法是定义一个名为 NegInt32 的新类型，它继承自 System.Int32（int 是 System.Int32 的别名）并添加 Negate 方法：

```csharp
class NegInt32 : System.Int32
{
    public int Negate()
    {
        ...
    }
}
```

理论上，NegInt32 将继承与 System.Int32 类型关联的所有功能，此外还包含 Negate 方法。但是，你可能不想采用这种方法，原因有二：

- 此方法仅适用于 NegInt32 类型。如果要在代码中将其与现有 int 变量一起使用，必须将每个 int 变量的定义更改为 NegInt32 类型。
- System.Int32 类型实际上是结构而不是类，不能对结构使用继承。

扩展方法正是在这种情况下非常有用。使用扩展方法，你可以用额外的静态方法扩展现有类型（类或结构）。这些静态方法将立即可用于引用正在扩展的类型数据的任何语句中。

你在静态类中定义扩展方法，并将方法适用的类型作为第一个参数指定给该方法，同时使用 this 关键字。以下示例展示了如何为 int 类型实现 Negate 扩展方法：

```csharp
static class Utils
{
    public static int Negate(this int i)
    {
        return -i;
    }
}
```

语法看起来有点奇怪，但正是 this 关键字作为 Negate 参数的前缀将其标识为扩展方法，而且 this 前缀的参数是 int，这意味着你正在扩展 int 类型。

要使用扩展方法，请将 Utils 类引入作用域。（如果需要，添加指定 Utils 类所属命名空间的 using 语句，或指定 Utils 类本身的 using static 语句。）然后，你可以简单地使用点表示法 (.) 来引用该方法，如下所示：

```csharp
int x = 591;
Console.WriteLine($"x.Negate ({x.Negate()})");
```

请注意，在调用 Negate 方法的语句中，无需在任何位置引用 Utils 类。C# 编译器会自动检测作用域内所有静态类中给定类型的所有扩展方法。





你也可以通过将 int 作为参数传递来调用 Utils.Negate 方法，使用你之前见过的常规语法，尽管这种用法使定义该方法为扩展方法的目的变得多余：

```
int x = 591; Console.WriteLine($"x.Negate {Utils.Negate(x)}");
```

在以下练习中，你将向 int 类型添加一个扩展方法。使用此扩展方法，你可以将 int 变量中的值从基数 10 转换为该值在不同进制下的表示。

## 创建扩展方法

- 1. 在 Visual Studio 2022 中，打开 ExtensionMethod 解决方案，该解决方案位于你的文档文件夹中的 Microsoft Press\VCSBS\Chapter 12\ExtensionMethod 文件夹中。

- 2. 在代码和文本编辑器窗口中显示 Utils.cs 文件。

此文件在名为 Extensions 的命名空间中包含一个名为 Utils 的静态类。请记住，必须在静态类中定义扩展方法。该类除 // TODO: 注释外为空。

- 3. 删除注释，并在 Utils 类中声明一个名为 ConvertToBase 的公共静态方法。该方法应采用两个参数：

- • 一个名为 i 的 int 参数，前面加上 this 关键字以指示该方法是 int 类型的扩展方法

- • 另一个名为 baseToConvertTo 的普通 int 参数

该方法将把 i 中的值转换为 baseToConvertTo 指示的进制。该方法应返回一个包含转换后值的 int。

ConvertToBase 方法应如下所示：

```
static class Utils
{
    public static int ConvertToBase(this int i, int baseToConvertTo)
    {
    }
}
```

- 4. 向 ConvertToBase 方法添加一个 if 语句，以检查 baseToConvertTo 参数的值是否在 2 到 10 之间。

此练习使用的参数在此值范围之外无法可靠工作。如果 baseToConvertTo 的值在此范围之外，请引发带有合适消息的 ArgumentException 异常。

ConvertToBase 方法应如下所示：

```
public static int ConvertToBase(this int i, int baseToConvertTo)
{
    if (baseToConvertTo < 2 || baseToConvertTo > 10)
    {
        throw new ArgumentException("Value cannot be converted to base " +
            baseToConvertTo.ToString());
    }
}
```

- 5. 将以下加粗的语句添加到 ConvertToBase 方法中，位于引发 ArgumentException 异常的语句块之后。

```
public static int ConvertToBase(this int i, int baseToConvertTo)
{
    ...
    int result = 0;
    int iterations = 0;
    do
    {
        int nextDigit = i % baseToConvertTo;
        i /= baseToConvertTo;
        result += nextDigit * (int)Math.Pow(10, iterations);
        iterations++;
    }
    while (i != 0);
    return result;
}
```

此代码实现了一个将数字从基数 10 转换为不同进制的著名算法。（第 5 章“使用复合赋值和迭代语句”介绍了将十进制数转换为八进制的该算法版本。）

- 6. 在代码和文本编辑器窗口中显示 Program.cs 文件。

- 7. 在文件顶部的 using System; 指令之后添加以下 using 指令：

```
using Extensions;
```

此语句将包含 Utils 类的命名空间带入作用域。编译器可能会显示警告“using directive is unnecessary”；但是，如果不执行此任务，ConvertToBase 扩展方法将在 Program.cs 文件中不可见。

- 8. 将以下加粗的语句添加到 Program 类的 doWork 方法中，替换 // TODO: 注释：

```
static void doWork()
{
    int x = 591;
    for (int i = 2; i <= 10; i++)
    {
        Console.WriteLine("{0} in base {1} is {2}.", x, i, x.ConvertToBase(i));
    }
}
```

此代码创建一个名为 x 的 int 并将其设置为值 591。（你可以选择任何想要的整数值。）然后代码使用循环打印出 2 到 10 之间所有进制下的值 591。

请注意，在 Console.WriteLine 语句中在 x 后键入句点 (.) 时，ConvertToBase 将显示为 IntelliSense 中的扩展方法。

![](img/9e8943a8ec32fe260d556824a524bdf0_337_0.png)

9. 在“调试”菜单上，选择“启动但不调试”。确认程序向控制台显示消息，显示不同进制下的值 591，如下所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_337_1.png)

10. 按 Enter 关闭程序并返回到 Visual Studio 2022。

## 摘要

在本章中，你学习了如何使用继承来定义类层次结构，并且现在应该了解如何重写继承的方法和实现虚方法。你还学习了如何向现有类型添加扩展方法。

- 如果你想继续学习下一章，请保持 Visual Studio 2022 运行并转到第 13 章。
- 如果你想现在退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到保存对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行此操作 |
|---|---|
| 从基类创建派生类 | 声明新类名，后跟冒号和基类名称。例如：<br>`class DerivedClass : BaseClass`<br>{<br>&nbsp;&nbsp;...<br>} |
| 在继承类的构造函数中调用基类构造函数 | 在构造函数定义后加上对 base 的调用，位于派生类构造函数体之前，并向基类构造函数提供任何必要参数。例如：<br>`class DerivedClass : BaseClass`<br>{<br>&nbsp;&nbsp;public DerivedClass(int x) : base(x)<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;...<br>&nbsp;&nbsp;}<br>&nbsp;&nbsp;...<br>} |
| 声明虚方法 | 声明方法时使用 virtual 关键字。例如：<br>`class Mammal`<br>{<br>&nbsp;&nbsp;public virtual void Breathe()<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;...<br>&nbsp;&nbsp;}<br>&nbsp;&nbsp;...<br>} |
| 在派生类中实现重写继承虚方法的方法 | 在派生类中声明方法时使用 override 关键字。例如：<br>`class Whale : Mammal`<br>{<br>&nbsp;&nbsp;public override void Breathe()<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;...<br>&nbsp;&nbsp;}<br>&nbsp;&nbsp;...<br>} |
| 为类型定义扩展方法 | 向静态类添加静态公共方法。第一个参数必须是正在扩展的类型，前面加上 this 关键字。例如：<br>`static class Utils`<br>{<br>&nbsp;&nbsp;public static int Negate(this int i)<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;return -i;<br>&nbsp;&nbsp;}<br>} |

## 创建接口和定义抽象类

完成本章后，你将能够：

- 定义指定方法签名和返回类型的接口。
- 在结构或类中实现接口。
- 通过接口引用类。
- 在抽象类中捕获常见实现细节。
- 实现不能用于派生新类的密封类。

从类继承是一种强大的机制，但继承的真正威力来自从接口继承。接口不包含任何代码或数据；它只是指定从接口继承的类必须提供的方法和属性。通过使用接口，你可以完全分离类的方法名称和签名与方法实现。

抽象类在许多方面与接口相似，不同之处在于抽象类可以包含代码和数据。但是，你可以将抽象类的某些方法指定为虚方法，以便继承自抽象类的类可以可选地提供这些方法的自己的实现。

抽象类经常与接口一起使用。它们共同提供了一种关键技术，可用于构建可扩展的编程框架，你将在本章中发现这一点。

## 理解接口

假设你想定义一个新类，用于存储对象集合，有点像使用数组。但是，与数组不同，你想提供一个名为 RetrieveInOrder 的方法，以便应用程序可以按取决于集合所包含对象类型的顺序检索对象。（对于普通数组，你可以遍历其内容，默认情况下按索引检索项。）例如，如果集合包含字符串等字母数字对象，则集合应允许应用程序按照计算机的排序规则按顺序检索这些字符串；如果集合包含整数等数值对象，则集合应使应用程序能够按数值顺序检索对象。





当你定义集合类时，不希望限制它可以持有的对象类型。（这些对象甚至可以是类或结构类型。）因此，你不知道如何对这些对象进行排序。那么，在实际编写集合类时，如何为集合类提供一个对未知类型对象进行排序的方法呢？

乍一看，这个问题似乎与第 12 章“使用继承”中描述的 ToString 问题相似，该问题可以通过声明集合类的子类可以重写的虚方法来解决。然而，任何相似之处都具有误导性。集合类与它持有的对象之间不存在继承关系，因此虚方法用处不大。

仔细想一想，问题在于集合中对象的排序方式取决于集合中对象的类型，而不是集本身。解决方案是要求所有对象都提供一个方法，例如下例中所示的 CompareTo 方法，以便集合的 RetrieveInOrder 方法可以调用，从而使集合能够将这些对象相互比较：

```
int CompareTo(object obj)
{
    // return 0 if this instance is equal to obj
    // return < 0 if this instance is less than obj
    // return > 0 if this instance is greater than obj
    ...
}
```

你可以为可收集对象定义一个包含 CompareTo 方法的接口，并指定集合类只能包含实现此接口的类。这样一来，接口类似于一个契约。如果一个类实现了接口，则接口保证该类包含接口中指定的所有方法。这种机制确保你能够在集合中的所有对象上调用 CompareTo 方法并对其进行排序。

使用接口，你可以真正将“做什么”与“怎么做”分开。接口只提供方法的名称、返回类型和参数。方法具体如何实现不是接口关心的问题。接口描述了类应该提供的功能，而不是如何实现该功能。

## 定义接口

在语法上，定义接口与定义类类似，只不过使用 interface 关键字而不是 class 关键字。在接口中，你声明方法与在类或结构中完全相同，只不过永远不指定访问修饰符（public、private 或 protected）。此外，接口中的方法没有实现；它们只是声明，所有实现该接口的类型都必须提供自己的实现。因此，你用分号替换方法体。示例如下：

```
interface IComparable
{
    int CompareTo(object obj);
}
```

> Tip Microsoft .NET 文档建议你在接口名称前加上大写字母 I。这一约定是 C# 中匈牙利命名法的最后残余。顺便说一句，System 命名空间已经定义了如上所示的 IComparable 接口。

> Important 接口不能包含任何数据；你不能向接口添加字段（即使是私有字段也不行）。

## 实现接口

要实现接口，你需要声明一个从接口继承并实现接口指定的所有方法的类或结构。这并非真正的继承，尽管语法相同，并且本章后面你将看到的一些语义具有继承的许多特征。

> Note 与类继承不同，结构可以实现接口。

例如，假设你正在定义第 12 章中描述的 Mammal 层次结构，但你需要指定陆生哺乳动物提供一个名为 NumberOfLegs 的方法，该方法以 int 类型返回哺乳动物的腿的数量。（海生哺乳动物不实现此接口。）你可以按如下方式定义包含此方法的 ILandBound 接口：

```
interface ILandBound
{
    int NumberOfLegs();
}
```

然后，你可以在 Horse 类中实现此接口。你从接口继承并提供接口定义的每个方法的实现（在此例中，只有一个方法，即 NumberOfLegs）。

```
class Horse : ILandBound
{
    ...
    public int NumberOfLegs()
    {
        return 4;
    }
}
```

实现接口时，必须确保每个方法与其对应的接口方法完全匹配，遵循以下规则：

- 方法名称和返回类型完全匹配。
- 任何参数（包括 ref 和 out 关键字修饰符）完全匹配。

实现接口的所有方法都必须公开可访问。但是，如果你使用显式接口实现，则方法不应具有访问限定符。

如果接口定义与其声明的实现之间存在任何差异，则类将无法编译。

> Tip Microsoft Visual Studio 集成开发环境 (IDE) 可以帮助减少因未实现接口中的方法而导致的编码错误。实现接口向导可以为类实现的接口中的每个项目生成存根。然后你可以用相应的代码填充这些存根。你将在本章后面的练习中了解如何使用此向导。

一个类可以同时继承另一个类并实现接口。在这种情况下，C# 不会像 Java 那样使用特定关键字来区分基类和接口。相反，C# 使用位置表示法。基类始终首先命名，后跟逗号，然后是接口。以下示例将 Horse 定义为一个既是 Mammal 又额外实现 ILandBound 接口的类：

```
interface ILandBound
{
    ...
}

class Mammal
{
    ...
}

class Horse : Mammal, ILandBound
{
    ...
}
```

> Note 接口（例如 InterfaceA）可以继承另一个接口（InterfaceB）。从技术上讲，这称为接口扩展而非继承。在这种情况下，任何实现 InterfaceA 的类或结构都必须提供 InterfaceB 和 InterfaceA 中所有方法的实现。

## 通过接口引用类

与使用定义为层次结构中更高层类的变量来引用对象的方式相同，你可以使用定义为对象类所实现的接口的变量来引用对象。沿用前面的示例，你可以使用 ILandBound 变量来引用 Horse 对象，如下所示：

```
Horse myHorse = new Horse(...);
ILandBound myHorse = myHorse; // legal
```

之所以可行，是因为所有马都是陆生哺乳动物。然而，反之则不成立；你不能在不先进行强制转换以验证其确实引用 Horse 对象（而不是其他碰巧实现 ILandBound 接口的类）的情况下，将 ILandBound 对象分配给马变量。

通过接口引用对象的技术很有用，因为你可以用它来定义接受不同类型作为参数的方法——只要这些类型实现了指定的接口即可。例如，此处所示的 FindLandSpeed 方法可以接受任何实现 ILandBound 接口的参数：

```
int FindLandSpeed(ILandBound landBoundMammal)
{
    ...
}
```

你可以使用 is 运算符验证对象是否是实现特定接口的类的实例，该运算符在第 8 章“理解值和引用”中有演示。你使用 is 运算符来确定对象是否具有指定类型，它适用于接口，也适用于类和结构。例如，以下代码块在尝试将变量 myHorse 分配给 ILandBound 变量之前，会先检查其实际是否实现了 ILandBound 接口：

```
if (myHorse is ILandBound)
{
    ILandBound iLandBoundAnimal = myHorse;
}
```

> Note 通过接口引用对象时，只能调用通过接口可见的方法。

## 使用多个接口

一个类最多只能有一个基类，但可以实现无限数量的接口。类必须实现这些接口声明的所有方法。

如果结构或类实现多个接口，则将接口指定为逗号分隔的列表。如果类也有基类，则接口列在基类之后。例如，假设你定义了另一个名为 IGrazable 的接口，其中包含所有食草动物的 ChewGrass 方法。你可以这样定义 Horse 类：

```
class Horse : Mammal, ILandBound, IGrazable
{
    ...
}
```





## 显式实现接口

迄今所示的示例均展示了隐式实现接口的类。如果重新查看 ILandBound 接口和 Horse 类（如下所示），你会发现，尽管 Horse 类实现了 ILandBound 接口，但 Horse 类中 NumberOfLegs 方法的实现中并未表明它属于 ILandBound 接口：

```
interface ILandBound
{
    int NumberOfLegs();
}
```

```
class Horse : ILandBound
{
    ...
    public int NumberOfLegs()
    {
        return 4;
    }
}
```

在简单情况下这可能不是问题，但假设 Horse 类实现了多个接口。没有什么能阻止多个接口指定同名方法，尽管它们可能具有不同的语义。例如，假设你想要实现一个基于马车的运输系统。一段漫长的旅程可能被分解为多个阶段，或称为“程段”（legs）。如果你想跟踪每匹马拉车拉了多少个程段，你可能会定义以下接口：

```
interface IJourney
{
    int NumberOfLegs();
}
```

现在，如果在 Horse 类中实现此接口，你会遇到一个有趣的问题：

```
class Horse : ILandBound, IJourney
{
    ...
    public int NumberOfLegs()
    {
        return 4;
    }
}
```

这是合法代码，但马是有四条腿，还是拉车拉了四个旅程程段？就 C# 而言，答案是两者皆是！默认情况下，C# 不区分方法实现的是哪个接口，因此同一个方法实际上同时实现了两个接口。

为解决此问题并消除哪个方法属于哪个接口实现的歧义，你可以显式实现接口。为此，在实现方法时指定该方法所属的接口，如下所示：

```
class Horse : ILandBound, IJourney
{
    ...
    int ILandBound.NumberOfLegs()
    {
        return 4;
    }

    int IJourney.NumberOfLegs()
    {
        return 3;
    }
}
```

现在你可以看到，马有四条腿，并且拉车拉了三个旅程程段。

除了在方法名前加上接口名称外，此语法还有一个微妙的差别：方法未标记为 public。你无法指定显式接口实现中方法的访问权限。这会导致另一个有趣的现象。如果在代码中创建 Horse 变量，你实际上无法调用任何一个 NumberOfLegs 方法，因为它们不可见。就 Horse 类而言，它们都是私有的。事实上，这很合理。如果这些方法通过 Horse 类可见，那么以下代码实际上会调用哪个方法，是 ILandBound 接口的方法还是 IJourney 接口的方法？

```
Horse horse = new Horse();

// The following statement will not compile
int legs = horse.NumberOfLegs();
```

那么，如何访问这些方法呢？答案是通过相应的接口引用 Horse 对象，如下所示：

```
Horse horse = new Horse();
...
IJourney journeyHorse = horse;
int legsInJourney = journeyHorse.NumberOfLegs();
ILandBound landBoundHorse = horse;
int legsOnHorse = landBoundHorse.NumberOfLegs();
```

提示 我建议在可能的情况下显式实现接口。

## 使用接口处理版本控制

接口是定义类“形状”的绝佳工具，能够让多个开发人员更轻松地协作开发复杂项目，并为系统添加可扩展性。例如，一旦开发人员通过接口规定了可用的方法和操作，其他开发人员就可以将此定义作为规范在其应用中使用，而无需担心实现该接口的类实际如何工作。此外，多种类型可能实现同一接口。这些类型本质上变得可互换。通过接口调用方法的应用可以实例化任何实现该接口的类型，并期望其无缝工作。

然而，从历史上看，接口在处理版本控制方面并不擅长。接口曾被视为类型的不可变定义。一旦接口达成一致，修改它就会变得困难，因为这要求所有引用该接口的应用也必须进行修改。考虑以下场景。

你定义以下简单接口：

```csharp
public interface IMyInterface
{
    public void DoSomeWork();
}
```

稍后，另一位开发人员创建了一个实现此同一接口的类：

```csharp
public class myClass : IMyInterface
{
    void IMyInterface.DoSomeWork()
    {
        // Implementation
        ...
    }
}
```

又过了一段时间，你决定扩展接口并添加另一个方法：

```csharp
public interface IMyInterface
{
    public void DoSomeWork();
    public void DoAdditionalWork();
}
```

此更改将导致所有使用原始接口的现有应用中断，因为它们未实现 DoAdditionalWork 方法。

解决此问题的传统方法是创建一个扩展现有接口的新接口，如下所示：

```csharp
public interface IMyExtendedInterface : IMyInterface
{
    public void DoAdditionalWork();
}
```

使用原始接口的现有应用将继续正常运行，而新应用可以实现 myExtendedInterface。

不幸的是，随着接口随时间演变，这种方法可能会变得混乱，导致难以跟踪和维护的复杂接口链。Visual C# 9 通过允许你在接口中提供方法的默认实现来解决此问题，如下所示：

```csharp
public interface IMyInterface
{
    public void DoSomeWork();
    public void DoAdditionalWork()
    {
        throw new NotImplementedException();
    }
}
```

任何实现该接口但未创建 DoAdditionalWork 方法自身版本的类型都将自动使用此默认实现。

你可以在默认方法实现中处理任何喜欢的 C# 操作；它是一个常规 C# 方法。然而，我的偏好是如前所示，只需抛出 NotImplementedException 异常。现有应用不会调用此方法，而任何使用扩展版本接口的新应用都应提供此方法的自身实现。为此，类只需创建一个具有相同签名的方法。不要使用 override 关键字，就像从类继承时那样：

```csharp
public class myNewClass : IMyInterface
{
    void IMyInterface.DoSomeWork()
    {
        // Implementation
    }
    ...

    void IMyInterface.DoAdditionalWork()
    {
        // Implementation
    }
    ...
}
```

## 接口限制

保持方法默认实现简单还有另一个原因。本质上，接口不是类，你不应将其视为类。请记住，接口是类型形状的定义，而不是类型的实现。以下限制是此理念的自然结果：

- 在接口中不允许定义任何字段，甚至包括静态字段。字段是类或结构的实现细节。
- 在接口中不允许定义任何构造函数。构造函数也被视为类或结构的实现细节。
- 在接口中不允许定义析构函数。析构函数包含用于销毁对象实例的语句。（析构函数在第 14 章“使用垃圾回收和资源管理”中描述。）
- 不能为任何方法指定访问修饰符。接口中的所有方法均隐式为 public。
- 不能在接口内嵌套任何类型（如枚举、结构、类或接口）。
- 接口不允许从结构、记录或类继承，尽管接口可以从另一个接口继承。结构、记录和类包含实现细节；如果允许接口从这些类型中的任何一个继承，它将继承某些实现细节。

## 定义和使用接口

在以下练习中，你将定义并实现构成简单图形绘图包一部分的接口。你将定义两个接口，分别名为 IDraw 和 IColor，然后定义实现它们的类。每个类将定义可在窗体上的画布上绘制的形状。（画布是可用于在屏幕上绘制线条、文本和形状的控件。）

IDraw 接口定义以下方法：

- **SetLocation** 使用此方法，可以指定形状在画布上左上角的位置，作为 x 和 y 坐标。
- **Draw** 此方法实际上会在使用 SetLocation 方法指定的位置在画布上绘制形状。

IColor 接口定义以下方法：

- **SetColor** 使用此方法指定形状的颜色。当形状在画布上绘制时，将以此颜色显示。

### 定义 IDraw 和 IColor 接口

- 1. 启动 Microsoft Visual Studio 2022（如果尚未运行）。
- 2. 打开 **Drawing** 解决方案，它位于 **Documents** 文件夹中的 **\\Microsoft Press\\VCSBS\\Chapter 13\\ Drawing** 文件夹中。

Drawing 项目是一个图形应用程序。它包含一个名为 DrawingPad 的窗体。此窗体包含一个名为 drawingCanvas 的画布控件。你将使用此窗体和画布来测试你的代码。

- 3. 在“解决方案资源管理器”中，选择 **Drawing** 项目。在 **“项目”** 菜单上，选择 **“添加新项”**。





- 4. 在“添加新项目 – 绘图”对话框的左侧窗格中，选择 Visual C#，然后选择“代码”。在中间窗格中，选择“接口”模板。在“名称”框中，键入 IDraw.cs，然后选择“添加”。

Visual Studio 将创建 IDraw.cs 文件并将其添加到你的项目中。IDraw.cs 文件将出现在“代码和文本编辑器”窗口中，并应如下所示：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Drawing
{
    interface IDraw
    {
    }
}
```

- 5. 在 IDraw.cs 文件中，将以下 using 指令添加到文件顶部的列表中：

```
using Windows.UI.Xaml.Controls;
```

你将在此接口中引用 Canvas 类。Canvas 类位于适用于通用 Windows 平台 (UWP) 应用的 Windows.UI.Xaml.Controls 命名空间中。

- 6. 将此处以粗体显示的方法添加到 IDraw 接口：

```
interface IDraw
{
    void SetLocation(int xCoord, int yCoord);
    void Draw(Canvas canvas);
}
```

- 7. 在“项目”菜单上，再次选择“添加新项目”。

- 8. 在“添加新项目 – 绘图”对话框中，在中间窗格中选择“接口”模板。在“名称”框中，键入 IColor.cs，然后选择“添加”。

Visual Studio 将创建 IColor.cs 文件并将其添加到你的项目中。IColor.cs 文件将出现在“代码和文本编辑器”窗口中。

- 9. 在 IColor.cs 文件中，在文件顶部，将以下 using 指令添加到列表中：

```
using Windows.UI;
```

你将在此接口中引用 Color 类，该类位于适用于 UWP 应用的 Windows.UI 命名空间中。

- 10. 将此处以粗体显示的方法添加到 IColor 接口定义中：

```
interface IColor
{
    void SetColor(Color color);
}
```

## 创建 Square 和 Circle 类并实现接口

你现在已定义 IDraw 和 IColor 接口。下一步是创建实现它们的一些类。在以下练习中，你将创建两个名为 Square 和 Circle 的新形状类。这些类将实现这两个接口。

- 1. 在“项目”菜单上，选择“添加类”。

- 2. 在“添加新项目 – 绘图”对话框中，在中间窗格中，验证是否已选择“类”模板。在“名称”框中，键入 Square.cs，然后选择“添加”。

Visual Studio 将创建 Square.cs 文件并在“代码和文本编辑器”窗口中显示它。

- 3. 在 Square.cs 文件顶部，将以下 using 指令添加到列表中：

```
using Windows.UI;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Shapes;
using Windows.UI.Xaml.Controls;
```

- 4. 修改 Square 类的定义，使其实现 IDraw 和 IColor 接口，如此处以粗体显示：

```
class Square : IDraw, IColor
{
}
```

- 5. 将此处以粗体显示的以下私有变量添加到 Square 类：

```
class Square : IDraw, IColor
{
    private int sideLength;
    private int locX = 0, locY = 0;
    private Rectangle rect = null;
}
```

这些变量将保存画布上 Square 对象的位置和大小。Rectangle 类位于适用于 UWP 应用的 Windows.UI.Xaml.Shapes 命名空间中。你将使用此类来绘制正方形。

- 6. 将此处以粗体显示的以下构造函数添加到 Square 类：

```
class Square : IDraw, IColor
{
    ...
    public Square(int sideLength)
    {
        this.sideLength = sideLength;
    }
}
```

此构造函数初始化 sideLength 字段并指定正方形每条边的长度。

- 7. 在 Square 类的定义中，将鼠标悬停在 IDraw 接口上。选择出现的灯泡上下文菜单，然后选择“显式实现所有成员”，如此处所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_351_0.png)

此功能会导致 Visual Studio 生成 IDraw 接口中方法的默认实现。如果你愿意，也可以手动将方法添加到 Square 类。以下示例显示 Visual Studio 生成的代码：

```
void IDraw.Draw(Canvas canvas)
{
    throw new NotImplementedException();
}

void IDraw.SetLocation(int xCoord, int yCoord)
{
    throw new NotImplementedException();
}
```

这些方法当前均会引发 NotImplementedException 异常。你需要使用自己的代码替换这些方法的主体。

- 8. 在 IDraw.SetLocation 方法中，将引发 NotImplementedException 异常的现有代码替换为此处以粗体显示的以下语句：

```
void IDraw.SetLocation(int xCoord, int yCoord)
{
    this.locX = xCoord;
    this.locY = yCoord;
}
```

此代码将通过参数传递的值存储在 Square 对象的 locX 和 locY 字段中。

- 9. 将 IDraw.Draw 方法中生成的异常代码替换为此处以粗体显示的语句：

```
void IDraw.Draw(Canvas canvas)
{
    this.rect = new Rectangle();
    this.rect.Height = this.sideLength;
    this.rect.Width = this.sideLength;
    Canvas.SetTop(this.rect, this.locY);
    Canvas.SetLeft(this.rect, this.locX);
    canvas.Children.Add(this.rect);
}
```

此方法通过在画布上绘制 Rectangle 形状来呈现 Square 对象。（正方形只是所有四条边长度相同的矩形。）Rectangle 的高度和宽度是通过使用 sideLength 字段的值来设置的。Rectangle 形状在画布上的位置是通过使用 Canvas 类的静态 SetTop 和 SetLeft 方法来设置的，然后将 Rectangle 形状添加到画布中。（这会导致其显示。）

- 10. 将 IColor 接口中的 SetColor 方法添加到 Square 类中，如此处所示：

```
void IColor.SetColor(Color color)
{
    if (this.rect is not null)
    {
        SolidColorBrush brush = new SolidColorBrush(color);
        this.rect.Fill = brush;
    }
}
```

此方法检查 Square 对象是否已实际显示。（如果尚未呈现，rect 字段将为 null。）该代码使用 SolidColorBrush 对象将指定颜色设置为 rect 字段的 Fill 属性。（SolidColorBrush 类的工作原理超出了本讨论的范围。）

- 11. 在“项目”菜单上，选择“添加类”。

- 12. 在“添加新项目 – 绘图”对话框中，在“名称”框中，键入 Circle.cs，然后选择“添加”。Visual Studio 将创建 Circle.cs 文件并在“代码和文本编辑器”窗口中显示它。

- 13. 在 Circle.cs 文件顶部，将以下 using 指令添加到列表中：

```
using Windows.UI;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Shapes;
using Windows.UI.Xaml.Controls;
```

- 14. 修改 Circle 类的定义，使其实现 IDraw 和 IColor 接口，如此处以粗体显示：

```
class Circle : IDraw, IColor
{
}
```

- 15. 将此处以粗体显示的以下私有变量添加到 Circle 类：

```
class Circle : IDraw, IColor
{
    private int diameter;
    private int locX = 0, locY = 0;
    private Ellipse circle = null;
}
```

这些变量将保存画布上 Circle 对象的位置和大小。Ellipse 类提供了你将用来绘制圆形的功能。

- 16. 将此处以粗体显示的构造函数添加到 Circle 类：

```
class Circle : IDraw, IColor
{
    ...
    public Circle(int diameter)
    {
        this.diameter = diameter;
    }
}
```

此构造函数初始化 diameter 字段。

- 17. 将 IDraw 接口中的以下 SetLocation 方法添加到 Circle 类：

```
void IDraw.SetLocation(int xCoord, int yCoord)
{
    this.locX = xCoord;
    this.locY = yCoord;
}
```

> 注意 此方法与 Square 类中的方法相同。你将在本章后面看到如何重构代码以避免这种重复。

- 18. 将此处所示的 Draw 方法添加到 Circle 类：

```
void IDraw.Draw(Canvas canvas)
{
    this.circle = new Ellipse();
    this.circle.Height = this.diameter;
    this.circle.Width = this.diameter;
    Canvas.SetTop(this.circle, this.locY);
    Canvas.SetLeft(this.circle, this.locX);
    canvas.Children.Add(this.circle);
}
```

此方法也是 IDraw 接口的一部分。它与 Square 类中的 Draw 方法类似，只是它通过在画布上绘制 Ellipse 形状来呈现 Circle 对象。（圆形是宽度和高度相同的椭圆。）与 SetLocation 方法一样，你将在本章后面看到如何重构此代码以减少任何重复。





- 19. 向 Circle 类添加以下 SetColor 方法：

```
void ICircle.SetColor(Color color)
{
    if (this.circle is not null)
    {
        SolidColorBrush brush = new SolidColorBrush(color);
        this.circle.Fill = brush;
    }
}
```

此方法是 ICircle 接口的一部分。此方法与 Square 类中的方法类似。

您已完成 Square 和 Circle 类。现在可以使用窗体对其进行测试。

## 测试 Square 和 Circle 类

- 1. 在设计视图窗口中显示 DrawingPad.xaml 文件。

- 2. 在窗体上，选择大型阴影区域。

窗体的阴影区域是 Canvas 对象。选择此区域是为了将焦点设置到该对象。

- 3. 在“属性”窗口中，选择“事件处理程序”按钮。（此按钮带有一个形似闪电的图标。）

- 4. 在事件列表中，找到 Tapped 事件，然后双击 Tapped 框。

Visual Studio 为 DrawingPad 类创建一个名为 drawingCanvas_Tapped 的方法，并在“代码和文本编辑器”窗口中显示它。这是一个事件处理程序，当用户用手指轻触画布或在画布上单击鼠标左键时运行。您可以在第 20 章“解耦应用程序逻辑和处理事件”中了解有关事件处理程序的更多信息。

- 5. 在 DrawingPad.xaml.cs 文件顶部，将以下 using 指令添加到列表中：

```
using Windows.UI;
```

Windows.UI 命名空间包含 Colors 类的定义，在绘制图形并设置其颜色时会用到它。

- 6. 将以下粗体显示的代码添加到 drawingCanvas_Tapped 方法中：

```
private void drawingCanvas_Tapped(object sender, TappedRoutedEventArgs e)
{
    Point mouseLocation = e.GetPosition(this.drawingCanvas);
    Square mySquare = new Square(100);
    if (mySquare is IDraw)
    {
        IDraw drawSquare = mySquare;
        drawSquare.SetLocation((int)mouseLocation.X, (int)mouseLocation.Y);
        drawSquare.Draw(drawingCanvas);
    }
}
```

此方法中的 TappedRoutedEventArgs 参数提供了关于鼠标位置的有用信息。特别是，GetPosition 方法返回一个 Point 结构，该结构包含鼠标的 x 和 y 坐标。您添加的代码会创建一个新的 Square 对象。然后它会检查该对象是否实现了 IDraw 接口。（这是一种良好做法，有助于确保如果您尝试通过对象未实现的接口来引用该对象，代码不会在运行时失败。）接下来，它使用此接口创建对该对象的引用。请记住，当您显式实现接口时，接口定义的方法只有通过创建对该接口的引用才可用。（SetLocation 和 Draw 方法对 Square 类是私有的，仅可通过 IDraw 接口使用。）然后，代码将 Square 图形的位置设置为用户手指或鼠标的位置。请注意，Point 结构中的 x 和 y 坐标实际上是 double 值，因此此代码将它们转换为 int。最后，代码调用 Draw 方法来显示 Square 对象。

- 7. 在 drawingCanvas_Tapped 方法末尾，添加以下粗体显示的代码：

```
private void drawingCanvas_Tapped(object sender, TappedRoutedEventArgs e)
{
    ...
    if (mySquare is IColor)
    {
        IColor colorSquare = mySquare;
        colorSquare.SetColor(Colors.BlueViolet);
    }
}
```

此代码测试 Square 类以验证其是否实现了 IColor 接口。如果是，代码会通过此接口创建对 Square 类的引用，并调用 SetColor 方法将 Square 对象的颜色设置为 Colors.BlueViolet。

> Important 您必须先调用 Draw，再调用 SetColor，因为 SetColor 方法仅在 Square 已呈现时才会设置其颜色。如果在 Draw 之前调用 SetColor，颜色将不会被设置，Square 对象也不会显示。

- 8. 返回设计视图窗口中的 DrawingPad.xaml 文件，然后选择 Canvas 对象。

- 9. 在事件列表中，找到 RightTapped 事件，然后双击 RightTapped 框。当用户使用手指在画布上轻触、按住然后释放，或在画布上右键单击时，会发生此事件。

- 10. 将以下粗体显示的代码添加到 drawingCanvas_RightTapped 方法中：

```
private void drawingCanvas_RightTapped(object sender, RightTappedRoutedEventArgs e)
{
    Point mouseLocation = e.GetPosition(this.drawingCanvas);
    Circle myCircle = new Circle(100);
    if (myCircle is IDraw)
    {
        IDraw drawCircle = myCircle;
        drawCircle.SetLocation((int)mouseLocation.X, (int)mouseLocation.Y);
        drawCircle.Draw(drawingCanvas);
    }

    if (myCircle is IColor)
    {
        IColor colorCircle = myCircle;
        colorCircle.SetColor(Colors.HotPink);
    }
}
```

此代码中的逻辑与 drawingCanvas_Tapped 方法中的逻辑类似，区别在于此代码绘制并填充的是圆形而非正方形。

- 11. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。

- 12. 当“绘图垫”窗口打开时，在窗口中显示的画布上任意位置轻触或单击。应会出现一个紫色正方形。

- 13. 在画布上任意位置轻触、按住并释放，或右键单击。应会出现一个粉色圆形。您可以单击鼠标左键和右键任意次；每次单击都会在鼠标位置绘制一个正方形或圆形。

![](img/9e8943a8ec32fe260d556824a524bdf0_356_0.png)

- 14. 返回 Visual Studio 并停止调试。

## 抽象类

您可以在许多不同的类中实现前一组练习中讨论过的 ILandBound 和 IGrazable 接口，具体取决于您希望在 C# 应用程序中建模多少种不同类型的哺乳动物。在这种情况下，派生类的部分共享常见实现是典型的。例如，以下两个类中的重复非常明显：

```
class Horse : Mammal, ILandBound, IGrazable
{
    ...
    void IGrazable.ChewGrass()
    {
        Console.WriteLine("Chewing grass ");
        // code for chewing grass
    }
}
```

```
class Sheep : Mammal, ILandBound, IGrazable
{
    ...
    void IGrazable.ChewGrass()
    {
        Console.WriteLine("Chewing grass ");
        // same code as horse for chewing grass
    }
}
```

代码中的重复是一个警示信号。如果可能，您应该重构代码以避免重复并降低相关的维护成本。实现此重构的一种方法是将常见实现放入专门为此目的创建的新类中。实际上，您可以将新类插入到类层次结构中，如以下代码示例所示：

```
class GrazingMammal : Mammal, IGrazable
{
    ...
    void IGrazable.ChewGrass()
    {
        // common code for chewing grass
        Console.WriteLine("Chewing grass ");
    }
}
```

```
class Horse : GrazingMammal, ILandBound
{
    ...
}
```

```
class Sheep : GrazingMammal, ILandBound
{
    ...
}
```

这是一个好解决方案，但仍有一点不太对劲：您实际上可以创建 GrazingMammal 类的实例（Mammal 类也是如此）。这说不通。GrazingMammal 类的存在是为了提供常见的默认实现。它的唯一目的是作为可继承的类。GrazingMammal 类是常见功能的抽象，而非独立的实体。

要声明不允许创建类的实例，可以使用 abstract 关键字将类声明为抽象类，如以下示例所示：

```
abstract class GrazingMammal : Mammal, IGrazable
{
    ...
}
```

如果您现在尝试实例化 GrazingMammal 对象，代码将无法编译：

```
GrazingMammal myGrazingMammal = new GrazingMammal(...); // illegal
```

## 抽象方法

抽象类可以包含抽象方法。抽象方法在原则上与虚拟方法（在第 12 章中介绍）类似，但它不包含方法体。派生类必须重写此方法。抽象方法不能是私有的。以下示例将 GrazingMammal 类中的 DigestGrass 方法定义为抽象方法；食草哺乳动物可能使用相同的代码来咀嚼草，但必须为 DigestGrass 方法提供自己的实现。如果在抽象类中提供默认实现说不通，但您希望确保继承类为该方法提供自己的实现，那么抽象方法很有用。

```
abstract class GrazingMammal : Mammal, IGrazable
{
    public abstract void DigestGrass();
    ...
}
```

> Note 乍一看，抽象类和带有默认方法实现的接口可能看起来相似，但它们本质上完全不同。抽象类可以包含字段、构造函数、析构函数、私有方法以及您通常在任何类中会找到的其他成员。接口只是对类应该是什么样子的规范。

## 密封类

使用继承并不总是容易，需要预先考虑。如果您创建接口或抽象类，就是在明确编写将来会被继承的内容。问题是，预测未来是一件困难的事。通过实践和经验，您可以培养出构建灵活、易于使用的接口、抽象类和类层次结构的技能，但这需要付出努力，并且需要对您正在建模的问题有深入的理解。换句话说，除非你



有意识地设计一个类，意图将其用作基类，它极不可能作为基类发挥良好作用。

使用 C#，如果你决定某个类不应作为基类，可以使用 sealed 关键字防止其被用作基类。例如，在以下代码中，如果任何类尝试将 Horse 用作基类，将生成编译时错误：

```
sealed class Horse : GrazingMammal, ILandBound
{
    ...
}
```

> 注意 密封类不能声明任何虚方法。抽象类不能被密封。

## 密封方法

你还可以使用 sealed 关键字声明非密封类中的某个方法是密封的。这意味着派生类不能重写此方法。你只能密封使用 override 关键字声明的方法，并将方法声明为 sealed override。你可以这样理解 interface、virtual、override 和 sealed 关键字：

- 接口引入方法的名称。
- 虚方法是方法的第一个实现。
- 重写方法是方法的另一个实现。
- 密封方法是方法的最终实现。

## 实现和使用抽象类

以下练习使用抽象类来整理你在上一个练习中开发的部分代码。Square 和 Circle 类包含大量重复代码。将这些代码提取到名为 DrawingShape 的抽象类中是合理的，因为这将有助于未来简化 Square 和 Circle 类的维护。

## 创建 DrawingShape 抽象类

- 1. 返回 Visual Studio 中的 Drawing 项目。
- 2. 在“解决方案资源管理器”中，选择 Drawing 解决方案中的 Drawing 项目。在“项目”菜单上，选择“添加类”。

  “添加新项 – Drawing”对话框打开。
- 3. 在“名称”框中，键入 DrawingShape.cs，然后选择“添加”。

  Visual Studio 创建该类并在“代码和文本编辑器”窗口中显示它。
- 4. 在 DrawingShape.cs 文件中，在文件顶部的列表处，添加以下 using 指令：

```
using Windows.UI;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Shapes;
using Windows.UI.Xaml.Controls;
```

此类的目的是包含 Circle 和 Square 类共有的代码。程序不应能够直接实例化 DrawingShape 对象。
- 5. 修改 DrawingShape 类的定义以将其声明为 abstract，如下面粗体所示：

```
abstract class DrawingShape
{
}
```
- 6. 将以下 protected 变量添加到 DrawingShape 类中，如下面粗体所示：

```
abstract class DrawingShape
{
    protected int size;
    protected int locX = 0, locY = 0;
    protected Shape shape = null;
}
```

Square 和 Circle 类都使用 locX 和 locY 字段来指定对象在画布上的位置，因此你可以将这些字段移至抽象类。同样，Square 和 Circle 类都使用一个字段来指示对象呈现时的大小。尽管在每个类中它的名称不同（sideLength 和 diameter），但从语义上讲，该字段在两个类中执行相同的任务。size 这个名称是对该字段用途的良好抽象。

在内部，Square 类使用 Rectangle 对象在画布上呈现自身，而 Circle 类使用 Ellipse 对象。这两个类都属于基于 .NET 中抽象 Shape 类的层次结构。DrawingShape 类使用 Shape 字段来表示这两种类型。
- 7. 将以下构造函数添加到 DrawingShape 类中：

```
abstract class DrawingShape
{
    ...
    public DrawingShape(int size)
    {
        this.size = size;
    }
}
```

此代码初始化 DrawingShape 对象中的 size 字段。
- 8. 将 SetLocation 和 SetColor 方法添加到 DrawingShape 类中，如下面代码中的粗体所示。这些方法提供由所有从 DrawingShape 类派生的类继承的实现。请注意，它们未标记为 virtual，且不希望派生类重写它们。此外，DrawingShape 类未声明实现 IDraw 或 IColor 接口（接口实现是 Square 和 Circle 类的特性，而非此抽象类的特性），因此这些方法仅声明为 public。

```
abstract class DrawingShape
{
    ...
    public void SetLocation(int xCoord, int yCoord)
    {
        this.locX = xCoord;
        this.locY = yCoord;
    }

    public void SetColor(Color color)
    {
        if (this.shape is not null)
        {
            SolidColorBrush brush = new SolidColorBrush(color);
            this.shape.Fill = brush;
        }
    }
}
```
- 9. 将 Draw 方法添加到 DrawingShape 类中。与前面的方法不同，此方法声明为 virtual，任何派生类都应重写它以扩展功能。此方法中的代码验证 shape 字段不为 null，然后将其绘制在画布上。继承此方法的类必须提供自己的代码来实例化 shape 对象。（请记住，Square 类创建 Rectangle 对象，而 Circle 类创建 Ellipse 对象）

```
abstract class DrawingShape
{
    ...
    public virtual void Draw(Canvas canvas)
    {
        if (this.shape is null)
        {
            throw new InvalidOperationException("Shape is null");
        }

        this.shape.Height = this.size;
        this.shape.Width = this.size;
        Canvas.SetTop(this.shape, this.locY);
        Canvas.SetLeft(this.shape, this.locX);
        canvas.Children.Add(this.shape);
    }
}
```

你现在已完成 DrawingShape 抽象类。下一步是修改 Square 和 Circle 类，使其继承自此类，然后从 Square 和 Circle 类中删除重复代码。

## 修改 Square 和 Circle 类以继承自 DrawingShape 类

- 1. 在“代码和文本编辑器”窗口中显示 Square 类的代码。
- 2. 修改 Square 类的定义，使其在实现 IDraw 和 IColor 接口的同时继承自 DrawingShape 类。

```
class Square : DrawingShape, IDraw, IColor
{
    ...
}
```

请注意，必须在任何实现的接口之前指定 Square 类继承的类。
- 3. 在 Square 类中，删除 sideLength、rect、locX 和 locY 字段的定义。这些字段不再必要，因为它们现在由 DrawingShape 类提供。
- 4. 用以下粗体所示的代码替换现有构造函数，该代码调用基类中的构造函数：

```
class Square : DrawingShape, IDraw, IColor
{
    public Square(int sideLength)
        : base(sideLength)
    {
    }
    ...
}
```

请注意，此构造函数的主体为空，因为基类构造函数执行所有所需的初始化。
- 5. 从 Square 类中删除 IDraw.SetLocation 和 IColor.SetColor 方法。DrawingShape 类提供这些方法的实现。
- 6. 修改 Draw 方法的定义。使用 public override 声明它，并删除对 IDraw 接口的引用。同样，DrawingShape 类已为此方法提供基础功能，但你将使用 Square 类所需的特定代码对其进行扩展。

```
public override void Draw(Canvas canvas)
{
    ...
}
```
- 7. 用此处粗体所示的代码替换 Draw 方法的主体：

```
public override void Draw(Canvas canvas)
{
    if (this.shape is not null)
    {
        canvas.Children.Remove(this.shape);
    }
    else
    {
        this.shape = new Rectangle();
    }
    base.Draw(canvas);
}
```

这些语句将从 DrawingShape 类继承的 shape 字段实例化为 Rectangle 类的新实例（如果尚未实例化）。然后它们调用 DrawingShape 类中的 Draw 方法。
- 8. 对 Circle 类重复步骤 2 到 7，但构造函数应命名为 Circle 并带有一个名为 diameter 的参数，并且在 Draw 方法中，你应将 shape 字段实例化为新的 Ellipse 对象。Circle 类的完整代码应如下所示：

```
class Circle : DrawingShape, IDraw, IColor
{
    public Circle(int diameter)
        : base(diameter)
    {
    }

    public override void Draw(Canvas canvas)
    {
        if (this.shape is not null)
        {
            canvas.Children.Remove(this.shape);
        }
        else
        {
            this.shape = new Ellipse();
        }
        base.Draw(canvas);
    }
}
```
- 9. 在“调试”菜单上，选择“开始调试”。
- 10. 当“Drawing Pad”窗口打开时，验证在窗口中左键单击时会出现 Square 对象，右键单击时会出现 Circle 对象。应用程序的行为应与之前相同。
- 11. 返回 Visual Studio 并停止调试。




## 重新审视与 Windows 运行时的兼容性

第 9 章“使用枚举和结构创建值类型”描述了从 Windows 8 开始的 Windows 平台如何将 Windows 运行时 (WinRT) 作为原生 Windows API 之上的层来实现，为构建非托管应用程序的开发人员提供简化的编程接口。（非托管应用程序是指不使用 .NET 运行的应用程序；你使用 C++ 等语言而非 C# 来构建它们。）托管应用程序使用公共语言运行时 (CLR) 来运行 .NET 应用程序。

.NET 提供了一组广泛的库和功能。在 Windows 7 及更早版本中，CLR 使用原生 Windows API 实现这些功能。如果你在 Windows 11 上构建桌面或企业应用程序和服务，则此同一功能集仍然可用（尽管 .NET 本身已升级到版本 6），任何在 Windows 7 上运行的 C# 应用程序都应在 Windows 11 上保持不变地运行。

在 Windows 11 上，UWP 应用始终使用 WinRT 运行。这意味着，如果你使用 C# 等托管语言构建 UWP 应用，CLR 实际上会调用 WinRT 而不是原生 Windows API。Microsoft 在 CLR 和 WinRT 之间提供了一个映射层，可以透明地将创建 .NET 对象和调用 .NET 方法的请求转换为 WinRT 中的等效对象请求和方法调用。例如，当你创建 .NET T:Int32 值（C# 中的 int）时，此代码会被转换为使用等效 WinRT 数据类型创建值。

尽管 CLR 和 WinRT 有大量重叠的功能，但 .NET 的并非所有功能在 WinRT 中都有对应功能。因此，UWP 应用只能访问 .NET 提供的类型和方法的缩减子集。（在使用 C# 构建 UWP 应用时，Visual Studio 2022 中的 IntelliSense 会自动显示可用功能的受限视图，省略 WinRT 中不可用的类型和方法。）

相反，WinRT 提供了一组重要的功能和类型，这些功能和类型在 .NET 中没有直接等效项，或者与 .NET 中的相应功能运行方式截然不同，因此无法轻松转换。WinRT 通过一个映射层将这些功能提供给 CLR，该映射层使它们看起来像 .NET 类型和方法，你可以直接从托管代码调用它们。

因此，CLR 和 WinRT 实现的集成使 CLR 能够透明地使用 WinRT 类型，但它还支持反向互操作性：只要这些类型符合 WinRT 的预期，你就可以使用托管代码定义类型，并使其可供非托管应用程序使用。第 9 章重点介绍了结构在这方面的要求。（结构中的实例方法和静态方法无法通过 WinRT 使用，且不支持私有字段。）

如果你构建类的目的是让它们通过 WinRT 被非托管应用程序使用，则你的类必须遵循以下规则：

- 任何公共字段，以及任何公共方法的参数和返回值，必须是 WinRT 类型或可由 WinRT 透明转换为 WinRT 类型的 .NET 类型。

支持的 .NET 类型示例包括符合要求的值类型（如结构和枚举）以及与 C# 原始类型（int、long、float、double、string 等）对应的类型。类中支持私有字段，它们可以是 .NET 中可用的任何类型；它们不必符合 WinRT 要求。

- 类可以重写 System.Object 中除 ToString 以外的方法，且不能声明受保护的构造函数。
- 定义类的命名空间必须与实现该类的程序集名称相同。此外，命名空间名称（因此也是程序集名称）不能以 Windows 开头。
- 你不能通过 WinRT 在非托管应用程序中继承托管类型。因此，所有公共类都必须是密封的。如果需要实现多态性，可以创建一个公共接口，并在必须具有多态性的类上实现该接口。
- 你可以抛出 UWP 应用可用的 .NET 子集中包含的任何异常类型；但是，不能创建自定义异常类。如果你的代码在从非托管应用程序调用时抛出未处理的异常，WinRT 会在非托管代码中引发等效异常。

WinRT 对本书后面将介绍的 C# 代码功能还有其他要求。在介绍每个功能时，都会重点说明这些要求。

## 摘要

在本章中，你学习了如何定义和实现接口和抽象类。下表总结了在为接口、类和结构定义方法时的各种有效（是）和无效（否）关键字组合。

| 关键字 | 接口 | 抽象类 | 类 | 密封类 | 结构 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| abstract | 否 | 是 | 否 | 否 | 否 |
| new | 是¹ | 是 | 是 | 是 | 否² |
| override | 否 | 是 | 是 | 是 | 否³ |
| private | 否 | 是 | 是 | 是 | 是 |
| protected | 否 | 是 | 是 | 是 | 否⁴ |
| public | 否 | 是 | 是 | 是 | 是 |
| sealed | 否 | 是 | 是 | 是 | 否 |
| virtual | 否 | 是 | 是 | 否 | 否 |

1. 接口可以扩展另一个接口并引入具有相同签名的新方法。
2. 结构不支持继承，因此它们不能隐藏方法。
3. 结构不支持继承，因此它们不能重写方法。
4. 结构不支持继承，结构是隐式密封的，不能被派生。

## 快速参考

| 要 | 执行此操作 |
|---|---|
| 声明接口 | 使用 interface 关键字。例如：
interface IDemo
{
    string GetName();
    string GetDescription();
} |
| 实现接口 | 使用与类继承相同的语法声明类，然后实现接口的所有成员函数。例如：
class Test : IDemo
{
    public string IDemo.GetName()
    {
        ...
    }
    public string IDemo.GetDescription()
    {
        ...
    }
} |
| 创建只能用作基类且包含抽象方法的抽象类 | 使用 abstract 关键字声明类。对于每个抽象方法，使用 abstract 关键字声明方法且不带方法体。例如：
abstract class GrazingMammal
{
    abstract void DigestGrass();
    ...
} |
| 创建不能用作基类的密封类 | 使用 sealed 关键字声明类。例如：
sealed class Horse
{
    ...
} |

## 使用垃圾回收和资源管理

完成本章后，你将能够：

- 解释垃圾回收器的目的及其工作原理。
- 使用垃圾回收管理系统资源。
- 通过编写 try/finally 语句在已知时间点以异常安全方式释放资源。
- 通过编写 using 语句在已知时间点以异常安全方式释放资源。
- 实现 IDisposable 和 IAsyncDisposable 接口以支持类中的异常安全释放。

你在前面的章节中已经了解了如何创建变量和对象，并且应该理解创建变量和对象时如何分配内存。（以防你不记得，值类型在堆栈上创建，引用类型从堆中分配内存。）计算机没有无限的内存，因此当变量或对象不再需要内存时，必须回收内存。值类型在超出作用域时会被销毁并回收其内存。这是简单的部分。但是引用类型呢？你使用 new 关键字创建对象，但是对象如何以及何时被销毁？这就是本章要讨论的内容。

## 对象的生命周期

首先，让我们回顾创建对象时会发生什么。你使用 new 运算符创建对象。下面的示例创建第 13 章“创建接口和定义抽象类”中讨论的 Square 类的新实例。

```
int sizeOfSquare = 99;
Square mySquare = new Square(sizeOfSquare); // Square is a reference type
```




从你的角度来看，new 操作是一个单步操作，但底层，对象创建实际上是一个两阶段过程：

- 1. new 操作从堆中分配一块原始内存。你无法控制对象创建的这一阶段。
- 2. new 操作将一块原始内存转换为对象，以便对象可以被初始化。你可以通过使用构造函数来控制这一阶段。

> 注意 如果你是 C++ 程序员，应当注意在 C# 中，你不能重载 new 操作来控制分配。

创建对象后，可以使用点运算符 (.) 访问其成员。例如，Square 类包含一个名为 Draw 的方法，你可以调用它：

```
mySquare.Draw();
```

> 注意 此代码基于 Square 类的版本，该版本继承自 DrawingShape 抽象类且未显式实现 IDraw 接口。有关详细信息，请参阅第 13 章。

当 mySquare 变量超出作用域时，Square 对象不再被主动引用。因此，可以销毁 Square 对象，并回收其使用的内存。（不过，这可能不会立即发生，稍后你将了解。）

与对象创建类似，对象销毁也是一个两阶段过程。销毁的两个阶段与创建的两个阶段完全对应：

- 1. .NET 运行时通过释放与对象关联的资源来执行一些清理工作。你可以通过编写终结器来控制此过程。
- 2. .NET 运行时将先前属于对象的内存返回到堆中。对象所占用的内存必须被释放。你无法控制此阶段。

销毁对象并将内存返回到堆的过程称为垃圾回收。

> 注意 如果你使用 C++ 编程，请记住 C# 没有 delete 运算符。.NET 运行时控制何时销毁对象。

## 编写终结器

你可以使用终结器在对象被垃圾回收时执行所需的任何清理工作。终结器是一种特殊方法，有点类似于构造函数，但区别在于 .NET 运行时在对象的最后一个引用消失后调用它。.NET 运行时会自动清理对象使用的任何托管资源，因此在许多情况下，编写终结器是不必要的。但是，如果托管资源很大（例如多维数组），则将对象对该资源的任何引用设置为 null，以便立即释放该资源，这可能是有意义的。此外，如果对象直接或间接引用非托管资源，终结器可能很有用。

> 注意 间接非托管资源相当常见。示例包括文件流、网络连接、数据库连接以及 Windows 管理的其他资源。例如，如果你在方法中打开文件，可能希望添加一个在对象销毁时关闭文件的终结器。但是，根据类中代码的结构，可能有更好、更及时的方式来关闭文件。（有关详细信息，请参阅本章后面关于 using 语句的讨论。）

编写终结器的语法是波浪号 (~) 后跟类名。例如，下面是一个简单的类，它在构造函数中打开文件以供读取，并在终结器中关闭文件。（请注意，这只是一个示例；我不建议你始终遵循此模式来打开和关闭文件。）

```
class FileProcessor
{
    FileStream file = null;

    public FileProcessor(string fileName)
    {
        this.file = File.OpenRead(fileName); // open file for reading
    }

    ~FileProcessor()
    {
        this.file.Close(); // close file
    }
}
```

终结器有一些非常重要的限制：

- 终结器仅适用于引用类型。你不能在值类型（例如 struct）中声明终结器：
  ```
  struct MyStruct
  {
      ~MyStruct() { ... } // compile-time error
  }
  ```
- 不能为终结器指定访问修饰符（例如 public）。你永远不会在自己的代码中调用终结器；.NET 运行时的一部分（称为垃圾回收器）会为你执行此操作。
  ```
  public ~FileProcessor() { ... } // compile-time error
  ```
- 终结器不能接受任何参数。同样，这是因为你永远不会自己调用终结器。
  ```
  ~FileProcessor(int parameter) { ... } // compile-time error
  ```

你无法依赖终结器运行的时间，甚至无法依赖它是否会运行。当应用程序结束时，任何未终结的对象可能会被简单地丢弃，其终结器不会运行。你可以强制垃圾回收器在代码中执行终结器，但这绝对不推荐。因此，终结化代码应仅关注释放资源。永远不要在终结器中包含任何关键应用程序逻辑。

> **重要** C# 终结器不是 C++ 析构函数，你不应期望它们表现得如此。

在内部，C# 编译器会自动将终结器转换为 Object.Finalize 方法的重写。编译器将此终结器：

```
class FileProcessor
{
    ~FileProcessor()
    {
        // your code goes here
    }
}
```

转换为：

```
class FileProcessor
{
    protected override void Finalize()
    {
        try
        {
            // your code goes here
        }
        finally
        {
            base.Finalize();
        }
    }
}
```

编译器生成的 Finalize 方法在 try 块中包含终结器主体，随后是一个 finally 块，用于调用基类中的 Finalize 方法。（try 和 finally 关键字在第 6 章“管理错误和异常”中描述。）这确保了终结器始终调用其基类终结器，即使在终结器代码期间发生异常也是如此。

> **重要** 只有编译器可以进行此转换。你不能编写自己的方法来重写 Finalize，也不能自己调用 Finalize。

## 为何使用垃圾回收器？

在回答这个问题之前，请考虑可以让多个引用变量引用同一个对象。在以下代码示例中，变量 myFp 和 referenceToMyFp 指向同一个 FileProcessor 对象：

```
FileProcessor myFp = new FileProcessor();
FileProcessor referenceToMyFp = myFp;
```

你可以创建多少个对象引用？随你便！只有一个问题：.NET 运行时必须跟踪所有这些引用。如果变量 myFp 消失（超出作用域），其他变量（例如 referenceToMyFp）可能仍然存在，并且 FileProcessor 对象使用的资源无法被回收（不应关闭文件）。因此，对象的生存期不能绑定到特定的引用变量。只有当对对象的所有引用都消失时，才能销毁对象并使其内存可供重用。

> 重要 你永远不能使用 C# 代码自己销毁对象。根本没有这样的语法。相反，.NET 运行时会在其选择的时间为你执行此操作。

管理对象的生存期很复杂，这就是 C# 设计者决定阻止你的代码承担此责任的原因。如果销毁对象是你的责任，迟早会出现以下情况之一：

- 你会忘记销毁对象。这意味着对象的终结器（如果有的话）不会运行，清理工作不会发生，内存也不会返回到堆中。你很容易就会耗尽内存。
- 你会尝试销毁一个活动对象，而有一个或多个变量持有对其的引用——这称为悬空引用。悬空引用指向未使用的内存，或者指向现在占据同一块内存的完全不同的对象。无论哪种情况，使用悬空引用的结果最好是未定义的，最坏是安全风险。一切都不可预测。
- 你会尝试多次销毁同一个对象。这可能是灾难性的，也可能不是，具体取决于终结器中的代码。

在 C# 这样的语言中，这些问题是不可接受的，C# 将健壮性和安全性列为高优先级的设计目标。因此，垃圾回收器会为你销毁对象。垃圾回收器提供以下保证：

- 每个对象都会被销毁。当程序结束时，所有未处理的对象都会被销毁。但是，在程序结束时尚未运行的任何终结器可能根本不会运行。
- 每个对象最多只会被销毁一次。
- 每个对象仅在变为不可访问时才会被销毁——也就是说，当运行应用程序的进程中没有对该对象的引用时。





这些保证非常有用，它们让你，程序员，从容易出错的繁琐维护杂务中解脱出来。它们让你有幸专注于程序本身的逻辑，并提高生产力。

垃圾回收何时发生？这似乎是一个奇怪的问题。毕竟，垃圾回收肯定发生在对象不再被需要时。嗯，它确实会发生——但不一定立即发生。垃圾回收可能是一个昂贵的过程，因此 .NET 运行时仅在需要时才收集垃圾——例如，当可用内存不足或堆的大小超过了系统定义的阈值时——然后它会尽可能多地收集。进行几次大规模的内存清扫比进行大量小规模清理更高效。

> 注意 你可以在程序中使用 System 命名空间中的 GC 静态类来调用垃圾回收器。该类实现了几个静态方法，你可以使用这些方法控制垃圾回收器执行的一些操作。
>
> 你可以通过调用 GC 类的静态方法 Collect 来触发垃圾回收。但是，除少数情况外，不建议这样做。GC.Collect 方法启动垃圾回收器，但该过程是异步运行的——也就是说，GC.Collect 方法在返回前不会等待垃圾回收完成，因此你仍然不知道你的对象是否已被销毁。
>
> 你还可以使用 GC.WaitForPendingFinalizers 方法强制应用程序等待所有对象的终结器运行。同样，不建议这样做，因为这会鼓励开发者在终结化过程中引入依赖。一般来说，让 .NET 运行时决定何时收集垃圾最为合适。

垃圾回收器的一个特点是，你不知道——也不应依赖——对象被销毁的顺序。需要理解的最后一点，或许也是最重要的一点：终结器不会在对象被垃圾回收之前运行，并且如前所述，可能根本不会运行。因此，你绝不应该编写依赖于终结器按特定顺序或在应用程序中的特定时间点运行的代码。

## 垃圾回收器如何工作？

垃圾回收器在其自身线程中运行，并且只能在特定时间执行——通常是在你的应用程序到达方法末尾时。在它运行期间，应用程序中运行的其他线程将暂时停止，因为垃圾回收器可能需要移动对象并更新对象引用，而它无法在对象正在使用时执行此操作。

> 注意 线程是应用程序中的一条独立执行路径。Windows 使用线程使应用程序能够并发执行多个操作。

垃圾回收器是一款复杂的软件，它具有自动调优功能，并实现了一些优化，以尝试在保持内存可用的需求与维持应用程序性能的要求之间取得平衡。垃圾回收器使用的内部算法和结构的细节超出了本书的范围（并且 Microsoft 不断改进垃圾回收器执行工作的方式），但从高层次来看，垃圾回收器采取的步骤如下：

- 1. 它构建所有可达对象的映射。它通过反复跟踪对象内部的引用字段来完成此操作。垃圾回收器非常仔细地构建此映射，并确保循环引用不会导致无限递归。此映射中不存在的任何对象都被视为不可达。
- 2. 它检查任何不可达对象是否具有需要运行的终结器（该过程称为终结化）。任何需要终结化的不可达对象都会被放入一个称为 freachable 队列（发音为 F-reachable）的特殊队列中。
- 3. 它通过将可达对象向下移动堆来释放剩余不可达对象（那些不需要终结化的对象），从而对堆进行碎片整理并释放其顶部的内存。当垃圾回收器移动可达对象时，它也会更新对该对象的任何引用。
- 4. 它允许所有其他线程恢复，然后在其自身线程上运行 Finalize 方法来终结需要终结化的不可达对象（现在位于 freachable 队列中）。

## 建议

编写包含终结器的类会为你的代码和垃圾回收过程增加复杂性，从而使程序运行得更慢。如果你的程序不包含任何终结器，垃圾回收器就不需要将不可达对象放入 freachable 队列并对其进行终结化。显然，不做某事比做某事更快。因此，除非你确实需要终结器来回收非托管资源，否则应避免使用终结器。（你可以考虑改用 using 语句，如本章后面所述。）

编写终结器时要非常小心。特别是，要意识到如果你的终结器调用其他对象，那些其他对象的终结器可能已经被垃圾回收器调用过了。请记住，终结化的顺序不保证。因此，确保终结器之间不相互依赖或重叠。例如，不要有两个尝试释放同一资源的终结器。

## 资源管理

有时在终结器中释放资源是不明智的。有些资源太宝贵了，不能闲置等待任意长的时间直到垃圾回收器释放它们。

内存、数据库连接和文件句柄等稀缺资源需要被释放，并且需要尽快释放。在这种情况下，你唯一的选择是自己释放资源。你可以通过创建一个释放方法来实现这一点——即显式释放资源的方法。如果类具有释放方法，你可以调用它并控制资源何时被释放。

注意 释放方法一词指的是方法的目的而非其名称。释放方法可以使用任何有效的 C# 标识符来命名。

## 释放方法

实现释放方法的类的一个示例是 System.IO 命名空间中的 TextReader 类。该类提供了一种从顺序输入流中读取字符的机制。TextReader 类包含一个名为 Close 的虚方法，用于关闭流。StreamReader 类（从流中读取字符，例如打开的文件）和 StringReader 类（从字符串中读取字符）都派生自 TextReader，并且都重写了 Close 方法。

下面是一个示例，它使用 StreamReader 类从文件中读取文本行，然后在屏幕上显示它们：

```
TextReader reader = new StreamReader(filename);
string line;
while ((line = reader.ReadLine()) is not null)
{
    Console.WriteLine(line);
}
reader.Close();
```

ReadLine 方法将流中的下一行文本读入字符串。如果流中没有剩余内容，ReadLine 方法返回 null。在使用完 reader 后调用 Close 非常重要，以释放文件句柄和相关资源。但是，此示例存在一个问题：它不是异常安全的。如果对 ReadLine 或 WriteLine 的调用抛出异常，则对 Close 的调用不会发生；它会被跳过。如果这种情况发生得足够频繁，你将耗尽文件句柄且无法再打开任何文件。

## 异常安全的释放

确保释放方法（例如 Close）始终被调用（无论是否发生异常）的一种方法是在 finally 块中调用释放方法。下面是使用此技术调整后的前一个示例：

```
TextReader reader = new StreamReader(filename);
try
{
    string line;
    while ((line = reader.ReadLine()) is not null)
    {
        Console.WriteLine(line);
    }
}
finally
{
    reader.Close();
}
```

像这样使用 finally 块是可行的，但它有几个缺点，使其成为一种不太理想的解决方案：

- 如果需要释放多个资源，它很快就会变得难以处理。（你最终会得到嵌套的 try 和 finally 块。）
- 在某些情况下，你可能需要修改代码以使其符合这种习惯用法。例如，你可能需要重新排序资源引用的声明，记住将引用初始化为 null，并记住在 finally 块中检查引用是否不为 null。
- 它无法创建解决方案的抽象。这意味着解决方案难以理解，并且你必须在需要此功能的每个地方重复代码。
- 资源引用在 finally 块之后仍然在作用域内。这意味着你可能会在资源释放后意外尝试使用它。

using 语句旨在解决所有这些问题。

## using 语句和 IDisposable 接口

using 语句提供了一种控制资源生命周期的清晰机制。你可以创建一个对象，当 using 语句块结束时，该对象将被销毁。

> 重要 不要将本节中显示的 using 语句与将命名空间引入作用域的 using 指令混淆。遗憾的是，同一个关键字有两种不同的含义。

using 语句的语法如下：

```
using ( type variable = initialization )
{
    StatementBlock
}
```

确保代码始终对 TextReader 调用 Close 的最佳方法如下：

```
using (TextReader reader = new StreamReader(filename))
{
    string line;
    while ((line = reader.ReadLine()) is not null)
    {
        Console.WriteLine(line);
    }
}
```

这个 using 语句等效于以下转换：

```
{
    TextReader reader = new StreamReader(filename);
    try
{



string line;
while ((line = reader.ReadLine()) is not null)
{
    Console.WriteLine(line);
}
finally
{
    if (reader is not null)
    {
        ((IDisposable)reader).Dispose();
    }
}
}

> 注意 using 语句引入了自己的块用于作用域目的。这意味着你在 using 语句中声明的变量会在嵌入语句结束时自动超出作用域，你不能意外地尝试访问已释放的资源。

你在 using 语句中声明的变量必须是实现 IDisposable 接口的类型。IDisposable 接口位于 System 命名空间中，且只包含一个名为 Dispose 的方法：

```
namespace System
{
    interface IDisposable
    {
        void Dispose();
    }
}
```

Dispose 方法的目的是释放对象所使用的资源。巧合的是，StreamReader 类实现了 IDisposable 接口，其 Dispose 方法会调用 Close 来关闭流。你可以使用 using 语句作为一种干净、异常安全且可靠的方式，以确保资源始终被释放。这种方法解决了手动 try/finally 方案中存在的所有问题。你现在拥有一个能够执行以下操作的解决方案：

- 如果需要释放多个资源，扩展性良好。
- 不会扭曲程序代码的逻辑。
- 抽象化问题并避免重复。
- 实现可靠性。你不能意外引用 using 语句中声明的变量（在此例中为 reader），因为在 using 语句结束后它已不在作用域内；你会得到编译时错误。

## 从终结器调用 Dispose 方法

编写自己的类时，是否应该编写终结器？或者应该实现 IDisposable 接口，以便你的类的实例可以由 using 语句管理？

对终结器的调用可能发生也可能不发生，即使发生，你也不知道它何时会运行。另一方面，你确切知道对 Dispose 方法的调用何时发生。但是，你不能确定它是否真的会发生，因为这取决于使用你类的程序员是否记得编写 using 语句或直接调用 Dispose 方法。

但是，可以通过从终结器调用 Dispose 方法来确保 Dispose 方法始终运行。这充当了一个有用的备份。你可能会忘记调用 Dispose 方法，但至少可以确定它会被调用——即使只是在程序关闭时。

你将在本章末尾的练习中详细探讨此功能，但以下是你可能实现 IDisposable 接口的示例：

```
class Example : IDisposable
{
    private Resource scarce; // scarce resource to manage and dispose
    private bool disposed = false; // flag to indicate whether the resource
    // has already been disposed

    ...

    // Example()
    {
        this.Dispose(false);
    }

    public virtual void Dispose()
    {
        this.Dispose(true);
        GC.SuppressFinalize(this);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (!this.disposed)
        {
            if (disposing)
            {
                // release large, managed resource here
            }

            // release unmanaged resources here

            ...

            this.disposed = true;
        }
    }
}
```

```
public void SomeBehavior() // example method
{
    checkIfDisposed();
}
...
private void checkIfDisposed()
{
    if (this.disposed)
    {
        throw new ObjectDisposedException("Example: object has been disposed");
    }
}
}
```

## 注意 Example 类的以下特性：

- 该类实现 IDisposable 接口。
- 公共 Dispose 方法可以随时由你的应用程序代码调用。
- 公共 Dispose 方法调用受保护且重载的 Dispose 方法版本，该版本接受一个布尔参数（将在即将到来的列表项中描述），并将值 true 作为参数传递。此方法实际执行资源释放。
- 终结器调用受保护且重载的 Dispose 方法版本，该版本接受一个布尔参数，并将值 false 作为参数传递。终结器仅在垃圾回收器正在终结你的对象时由垃圾回收器调用。
- 可以安全地多次调用受保护的 Dispose 方法。disposed 变量指示该方法是否已运行，是一种安全功能，用于防止在并发调用时方法尝试多次释放资源。（你的应用程序可以调用 Dispose，但在方法完成之前，你的对象可能会被垃圾回收，并且 Dispose 方法可能会由 .NET 运行时从终结器再次运行）。资源仅在该方法首次运行时释放。
- 受保护的 Dispose 方法支持托管资源（例如大型数组）和非托管资源（例如文件句柄）的释放。如果 disposing 参数为 true，则此方法必须是从公共 Dispose 方法调用的。在这种情况下，托管和非托管资源都会被释放。如果 disposing 参数为 false，则此方法必须是从终结器调用的，且垃圾回收器正在终结对象。在这种情况下，没有必要（或不是异常安全的）释放托管资源，因为它们将由垃圾回收器处理，或者可能已经被处理，因此仅释放非托管资源。
- 公共 Dispose 方法调用静态 GC.SuppressFinalize 方法。此方法阻止垃圾回收器对此对象调用终结器，因为该对象已经被终结。
- 类的所有常规方法（例如 SomeBehavior）都会检查对象是否已被丢弃。如果已丢弃，它们会抛出异常。

## 实现异常安全的资源释放

在以下练习中，你将探讨 using 语句如何帮助确保应用程序中对象使用的资源能够及时释放，即使应用程序代码中发生异常。首先，你将实现一个实现终结器的简单类，并探讨此终结器何时由垃圾回收器调用。

> 注意 在这些练习中创建的 Calculator 类仅用于说明垃圾回收的基本原理。该类实际上并不消耗任何重要的托管或非托管资源。你通常不会为如此简单的类创建终结器或实现 IDisposable 接口。

### 创建使用终结器的简单类

- 1. 启动 Microsoft Visual Studio 2022，如果它尚未运行。
- 2. 打开 GarbageCollection 解决方案，它位于你的文档文件夹中的 \\Microsoft Press\\VCSBS\\ Chapter 14\\GarbageCollection 文件夹中。
- 3. 打开 Program.cs 文件。此文件包含你在以前章节中见过的相同测试框架。
- 4. 在“项目”菜单上，选择“添加类”。
- 5. 在“添加新项目 – GarbageCollection”对话框中，确保选择了“类”模板。在“名称”框中，键入 Calculator.cs，然后选择“添加”。
- 6. 将以下公共 Divide 方法（以粗体显示）添加到 Calculator 类：

```
class Calculator
{
    public int Divide(int first, int second)
    {
        return first / second;
    }
}
```

这是一个非常直接的方法，它将第一个参数除以第二个参数并返回结果。它仅用于添加一些可由应用程序调用的功能。

- 7. 在 Divide 方法之前，添加以下代码中以粗体显示的公共构造函数：

```
class Calculator
{
    public Calculator()
    {
        Console.WriteLine("Calculator being created");
    }
    ...
}
```

此构造函数的目的是使你能够验证 Calculator 对象是否已成功创建。

- 8. 在构造函数之后，添加以下代码中以粗体显示的终结器：

```
class Calculator
{
    ...
    ~Calculator()
    {
        Console.WriteLine("Calculator being finalized");
    }
    ...
}
```

此终结器仅显示一条消息，以便你可以看到垃圾回收器何时运行并终结此类的实例。在为实际应用程序编写类时，你通常不会在终结器中输出文本。

- 9. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。

- 10. 在 doWork 方法中，将 // TODO: 注释替换为以下以粗体显示的语句：

```
static void doWork()
{
    var calculator = new Calculator();
    Console.WriteLine($"120 / 15 = {calculator.Divide(120, 15)}");
    calculator = null;
    Console.WriteLine("Program finishing");
}
```

此代码创建一个 Calculator 对象，调用该对象的 Divide 方法并显示结果，然后在方法和程序结束时输出一条消息。

- 11. 在“调试”菜单上，选择“启动但不调试”。验证程序是否显示以下一系列消息：

```
Calculator being created
120 / 15 = 8
Program finishing
```

请注意，Calculator 对象的终结器不会运行——消息 Calculator being finalized 永远不会出现。

- 12. 在控制台窗口中，按 Enter 并返回到 Visual Studio 2022。

.NET 运行时保证你的应用程序创建的所有对象都将受到垃圾回收，但你不能总是确定任何终结器都会运行。在该练习中，程序生命周期非常短，当 .NET 运行时在程序结束时超时时，无需运行终结器。





- 13. 在 Program.cs 文件中，将显示为粗体的语句添加到 Main 函数的末尾：

```csharp
static void Main(string[] args)
{
    try
    {
        doWork();
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
    GC.Collect();
    GC.WaitForPendingFinalizers();
}
```

这两条语句强制垃圾回收器运行，并等待所有终结器完成。

- 14. 在“调试”菜单上，选择 **不启动调试**。验证程序是否显示以下一系列消息：

```
Calculator being created
120 / 15 = 8
Program finishing
Calculator being finalized
```

在更复杂且运行时间较长的应用程序中，您将看到垃圾回收定期发生，并且终结器会自动运行。但是，本练习的要点是，并非所有对象都必然在应用程序终止前被终结。

在包含消耗稀缺资源的类的应用程序中，您的应用程序创建的对象可能会保留其资源，直到应用程序结束，除非您提供一种释放资源的方式。如果资源是文件，这可能会阻止其他用户访问该文件；如果资源是数据库连接，您的应用程序可能会阻止其他用户连接到同一个数据库。理想情况下，您希望在使用完资源后立即释放它们，而不是等待应用程序终止。您需要一种更具确定性的资源管理方法。

在下一个练习中，您将在 Calculator 类中实现 IDisposable 接口，并使程序能够在其选择的时间终结 Calculator 对象。

## 实现 IDisposable 接口

- 1. 在“代码和文本编辑器”窗口中显示 Calculator.cs 文件。

- 2. 修改 Calculator 类的定义，使其实现 IDisposable 接口，如下面粗体所示：

```csharp
class Calculator : IDisposable
{
    ...
}
```

- 3. 将下面粗体所示的名为 Dispose 的方法添加到 Calculator 类的末尾。该方法由 IDisposable 接口要求：

```csharp
class Calculator : IDisposable
{
    ...
    public void Dispose()
    {
        Console.WriteLine("Calculator being disposed");
    }
}
```

通常，您会在 Dispose 方法中添加代码以释放对象持有的资源。在此示例中没有此类资源，而此方法中 Console.WriteLine 语句的目的只是让您看到 Dispose 方法何时运行。但是，在实际应用程序中，终结器和 Dispose 方法之间可能会存在一些代码重复。为消除这种重复，您通常会将代码放在一个位置，并从另一个位置调用它。但是，由于您无法从 Dispose 方法显式调用终结器，因此更合理的做法是在终结器中调用 Dispose 方法，并将释放资源的逻辑放在 Dispose 方法中。

- 4. 修改终结器，使其调用 Dispose 方法，如下面代码中的粗体所示。（保留终结器中显示消息的语句，以便您可以看到垃圾回收器何时运行它。）

```csharp
~Calculator()
{
    Console.WriteLine("Calculator being finalized");
    this.Dispose();
}
```

当您想要在应用程序中销毁 Calculator 对象时，Dispose 方法不会自动运行。您的代码必须显式调用它（例如使用 calculator.Dispose() 语句），或者在 using 语句中创建 Calculator 对象。在您的程序中，您将采用后一种方法。

- 5. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。修改 doWork 方法中创建 Calculator 对象并调用 Divide 方法的语句，如下面粗体所示：

```csharp
static void doWork()
{
    using (Calculator calculator = new Calculator())
    {
        Console.WriteLine($"120 / 15 = {calculator.Divide(120, 15)}");
    }
    Console.WriteLine("Program finishing");
}
```

- 6. 在 Main 方法中，注释掉调用垃圾回收器并等待终结器完成的语句：

```csharp
static void Main(string[] args)
{
    ...
    // GC.Collect();
    // GC.WaitForPendingFinalizers();
}
```

- 7. 在“调试”菜单上，选择不启动调试。验证程序现在是否显示以下一系列消息：

```
Calculator being created
120 / 15 = 8
Calculator being disposed
Program finishing
```

using 语句会导致 Dispose 方法在显示“Program finishing”消息的语句之前运行。

- 8. 在控制台窗口中，按 Enter 键并返回到 Visual Studio 2022。

- 9. 在 Main 方法中，取消注释对垃圾回收器的两个调用以恢复它们。这将模拟在更长寿命的应用程序中可能发生的一系列事件，该应用程序会在某个时刻运行垃圾回收器。

- 10. 在“调试”菜单上，选择不启动调试。您现在应该看到以下一组消息：

```
Calculator being created
120 / 15 = 8
Calculator being disposed
Program finishing
Calculator being finalized
Calculator being disposed
```

您可以看到，当 Calculator 对象的终结器运行时，它会再次调用 Dispose 方法。这显然是处理浪费。多次释放对象持有的资源可能灾难性，也可能不是，但这绝对不是好做法。解决此问题的推荐方法是向类添加一个私有布尔字段，以指示 Dispose 方法是否已被调用，然后在 Dispose 方法中检查此字段。

- 11. 在控制台窗口中，按 Enter 键并返回到 Visual Studio 2022。

## 防止对象被多次释放

- 1. 在“代码和文本编辑器”窗口中显示 Calculator.cs 文件。

- 2. 向 Calculator 类的开头添加一个名为 disposed 的私有布尔字段。将此字段的值初始化为 false，如下面代码中的粗体所示：

```csharp
class Calculator : IDisposable
{
   private bool disposed = false;
   ...
}
```

此字段的目的是跟踪此对象的状态，并指示是否已调用 Dispose 方法。

- 3. 修改 Dispose 方法中的代码，仅当 disposed 字段为 false 时才显示消息。显示消息后，将 disposed 字段设置为 true，如下面粗体所示：

```csharp
public void Dispose()
{
   if (!this.disposed)
   {
      Console.WriteLine("Calculator being disposed");
   }
   this.disposed = true;
}
```

- 4. 在“调试”菜单上，选择不启动调试。注意程序显示以下一系列消息：

```
Calculator being created
120 / 15 = 8
Calculator being disposed
Program finishing
Calculator being finalized
```

Calculator 对象现在只被丢弃一次，但终结器仍在运行。同样，这是一种浪费；为已经释放其资源的对象运行终结器几乎没有意义。

- 5. 在控制台窗口中，按 Enter 键并返回到 Visual Studio 2022。

- 6. 在 Calculator 类中，将下面粗体所示的语句添加到 Dispose 方法的末尾：

```csharp
public void Dispose()
{
   if (!this.disposed)
   {
      Console.WriteLine("Calculator being disposed");
   }
   this.disposed = true;
   GC.SuppressFinalize(this);
}
```

使用 GC 类的 SuppressFinalize 方法，您可以指示垃圾回收器不应对指定对象执行终结。

重要：GC 类公开了几个可用于配置垃圾回收器的方法。但是，如前所述，通常最好让 .NET 运行时自行管理垃圾回收器，因为如果您不加判断地调用这些方法，可能会严重影响应用程序的性能。

- 7. 在“调试”菜单上，选择不启动调试。注意程序显示以下一系列消息：

```
Calculator being created
120 / 15 = 8
Calculator being disposed
Program finishing
```

您可以看到，终结器不再运行，因为 Calculator 对象在程序结束前已被释放。

- 8. 在控制台窗口中，按 Enter 键并返回到 Visual Studio 2022。

## 线程安全和 Dispose 方法

使用 disposed 字段防止对象被多次丢弃的示例在大多数情况下效果良好，但请记住，您无法控制终结器何时运行。在本章的练习中，它始终在程序结束时执行，但情况不一定总是如此；它可以在对象的最后一个引用消失后的任何时间运行。因此，终结器可能实际上会由垃圾回收器在其自身线程上调用，而此时 Dispose 方法正在运行，尤其是当 Dispose 方法需要执行大量工作时。

您可以通过将设置 disposed 字段为 true 的语句移近 Dispose 方法的开头来减少资源被多次释放的可能性，但在这种情况下，如果在设置该变量后但在释放资源之前发生异常，则存在根本无法释放资源的风险。

为消除两个并发线程同时释放同一对象中相同资源的可能性，您可以通过将代码嵌入 C# lock 语句来以线程安全的方式编写代码，如下所示：

```csharp
public void Dispose()
{
    lock(this)
    {
        if (!disposed)
        {
            Console.WriteLine("Calculator being disposed");
        }
    }
}
```




this.disposed = true;
GC.SuppressFinalize(this);
}
}

lock 语句的目的是防止同一块代码在不同线程上同时运行。lock 语句的参数（前面示例中的 this）应为对象的引用。花括号之间的代码定义了 lock 语句的作用域。当执行到达 lock 语句时，如果指定对象当前已被锁定，请求锁的线程会被阻塞，代码在此处挂起。当当前持有锁的线程到达 lock 语句的右花括号时，锁会被释放，从而允许被阻塞的线程自行获取锁并继续。然而，到那时，disposed 字段已被设置为 true，因此第二个线程不会尝试执行 if (!disposed) 块中的代码。

以这种方式使用锁是安全的，但可能会影响性能。替代方法是使用本章前面描述的策略，即仅禁止重复释放托管资源。（多次释放托管资源不是异常安全的；这不会危及计算机的安全，但如果您尝试释放不再存在的托管对象，可能会影响应用程序的逻辑完整性。）该策略实现了 Dispose 方法的重载版本；using 语句调用 Dispose()，进而运行 Dispose(true) 语句，而终结器调用 Dispose(false)。只有当传递给 Dispose 方法重载版本的参数为 true 时，才会释放托管资源。有关详细信息，请参阅“从终结器调用 Dispose 方法”部分中的示例。

using 语句的目的是确保对象始终被释放，即使在使用过程中发生异常也是如此。在本章的最后一个练习中，您将通过在 using 块中间生成异常来验证这一点。

## 验证对象在异常后是否已被释放

- 1. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。
- 2. 修改调用 Calculator 对象 Divide 方法的语句，如粗体所示：

```
static void doWork()
{
    using (Calculator calculator = new Calculator())
    {
        Console.WriteLine($"120 / 0 = {calculator.Divide(120, 0)}");
    }
    Console.WriteLine("Program finishing");
}
```

修改后的语句尝试将 120 除以 0。

- 3. 在 Main 方法中，将 catch 语句更改为捕获 InvalidOperationException 异常：

```csharp
static void Main(string[] args)
{
    try
    {
        doWork();
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine(ex.Message);
    }

    GC.Collect();
    GC.WaitForPendingFinalizers();
}
```

此修改允许 doWork 方法抛出的 DivideByZeroException 异常保持未处理状态，以便您可以查看这种情况对垃圾回收器的影响。

- 4. 在“调试”菜单上，选择“启动但不调试”。

如您可能预料到的那样，应用程序会抛出 DivideByZeroException 异常。

- 5. 验证程序终止时，在控制台窗口中未处理的异常后是否出现消息“Calculator being disposed”。垃圾回收仍然已发生。

![](img/9e8943a8ec32fe260d556824a524bdf0_387_0.png)

- 6. 在控制台窗口中，按 Enter 键并返回到 Visual Studio 2022。

## 处理异步释放

IDisposable 接口的 Dispose 方法是同步的。如果资源释放需要花费大量时间，调用 Dispose 方法的线程将被阻塞，直到释放完成。如果这是处理用户界面的线程，那么您的应用程序可能会变得无响应且令人沮丧。您可以实现异步释放。

若要指示对象应异步释放，请将 await 运算符与创建资源的 using 语句配合使用，如下所示：

```
await using (BigDisposableType myObject = new BigDisposableType())
{
    ...
}
```

在释放对象时，在 using 块结束处，当前线程将被释放以执行其他工作。释放完成后，线程可以切换回右花括号后的第一条语句。

> 注意 您将在第 24 章“通过执行异步操作来提高响应时间”中详细了解 await 运算符和异步操作，以及如何确保应用程序保持响应。

若要支持异步释放，类必须实现 IAsyncDisposable 接口。该接口公开一个方法：DisposeAsync。该方法的目的与 IDisposable 接口中的 Dispose 方法类似；您使用它来释放对象创建的资源。DisposeAsync 方法的常见实现模式是将大型资源的异步释放委托给另一个方法（通常名为 DisposeAsyncCore），然后使用 IDisposable 接口的 Dispose 方法来释放任何其他对象：

```
class BigDisposableType : IDisposable, IAsyncDisposable
{
    private bool disposed = false;
    ...

    public void Dispose()
    {
        if (!(this.disposed))
        {
            // Perform synchronous disposal logic
            ...
        }

        this.disposed = true;
        GC.SuppressFinalize(this);
    }

    public async ValueTask DisposeAsync()
    {
        await this.DisposeAsyncCore();
        this.Dispose();
    }

    private Task DisposeAsyncCore()
    {
        // Dispose of large objects asynchronously
        ...
    }
}
```

第 24 章将更详细地介绍异步操作的方方面面。

## 摘要

在本章中，您了解了垃圾回收器的工作原理以及 .NET 如何使用它来释放对象和回收内存。您学习了如何编写终结器，以在垃圾回收器回收内存时清理对象使用的资源。您还了解了如何使用 using 语句来实现异常安全的资源释放，以及如何实现 IDisposable 接口以支持这种形式的对象释放。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行并转到第 15 章“实现属性以访问字段”。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果出现“保存”对话框，请选择“是”并保存项目。

## 快速参考

| 要执行的操作 | 操作方法 |
|---|---|
| 编写终结器 | 编写一个方法，其名称与类名相同，并以波浪号 (~) 前缀开头。该方法不能具有访问修饰符（例如 public），且不能有任何参数或返回值。例如：<br>class Example<br>{<br>    ~Example()<br>    {<br>        ...<br>    }<br>} |
| 调用终结器 | 您不能调用终结器。只有垃圾回收器可以调用终结器。 |
| 强制垃圾回收（不推荐） | 调用 GC.Collect。 |
| 在已知时间点释放资源（但如果异常中断执行，存在资源泄露的风险） | 编写释放方法（释放资源的方法），并从程序中显式调用它。例如：<br>class TextReader<br>{<br>    ...<br>    public virtual void Close()<br>    {<br>        ...<br>    }<br>}<br>class Example<br>{<br>    void Use()<br>    {<br>        TextReader reader = ...;<br>        // use reader<br>        reader.Close();<br>    }<br>} |
| 在类中支持异常安全的释放 | 实现 IDisposable 接口。例如：<br>class SafeResource : IDisposable<br>{<br>    public void Dispose()<br>    {<br>        // Dispose resources here<br>    }<br>} |
| 为实现 IDisposable 接口的对象实现异常安全的释放 | 在 using 语句中创建对象。例如：<br>using (SafeResource resource = new SafeResource())<br>{<br>    // Use SafeResource here<br>    ...<br>} |




# PART III

## 了解 C# 对象模型

- 第 15 章 实现属性以访问字段 ....... 365
- 第 16 章 处理二进制数据和使用索引器 ....... 395
- 第 17 章 泛型简介 ........................... 413
- 第 18 章 使用集合 .............................. 445
- 第 19 章 枚举集合 ........................ 469
- 第 20 章 解耦应用程序逻辑和处理事件 .... 483
- 第 21 章 使用查询表达式查询内存中的数据 .... 513
- 第 22 章 运算符重载 ........................... 537

第一部分和第二部分向您介绍了 C# 语言的核心语法，并演示了如何使用结构、枚举和类构建新类型。您还了解到，当程序运行时，公共语言运行时 (CLR) 如何管理变量和对象使用的内存，并且您现在应该了解 C# 对象的生命周期。第三部分的章节在此信息的基础上展开，向您展示如何使用 C# 创建可扩展组件——高度功能性的数据类型，您可以在许多应用程序中重复使用这些类型。

在第三部分中，您将了解 C# 的更多高级功能，例如属性、索引器、泛型和集合类。您将了解如何使用事件构建响应式系统，以及如何使用委托从一个类调用另一个类的应用程序逻辑，而无需紧密耦合类——这是一种强大的技术，使您能够构建高度可扩展的系统。您还将了解语言集成查询 (LINQ)，它使您能够以清晰自然的方式对对象集合执行复杂查询。您还将了解如何重载运算符，以自定义常见 C# 运算符在您自己的类和结构上的工作方式。

## 实现属性以访问字段

- 完成本章后，您将能够：
  - 使用属性封装逻辑字段。
  - 通过声明 get 访问器和 set 访问器来控制对属性的读写访问。
  - 解释属性的限制。
  - 创建声明属性的接口。
  - 使用结构和类实现包含属性的接口。
  - 根据字段定义自动生成属性。
  - 使用属性初始化对象。
  - 根据属性值实现记录。

本章探讨如何定义和使用属性来封装类中的字段和数据。前面的章节强调，您应该将类中的字段设为私有，并提供方法来存储其中的值和检索它们的值。这种方法确保对字段的安全和受控访问。

您也可以使用这种方法来封装有关允许值的其他逻辑和规则。但是，以这种方式访问字段的语法不自然。当您想要读取或写入变量时，通常使用赋值语句，因此调用方法来对字段（毕竟只是一个变量）实现相同效果感觉有点笨拙。属性旨在缓解这种尴尬。

### 使用方法实现封装

首先，让我们回顾一下使用方法隐藏字段的原始动机。请考虑以下结构，它表示计算机屏幕上的一个位置，作为一对坐标：x 和 y。假设 x 坐标的有效值范围在 0 到 1279 之间，y 坐标的有效值范围在 0 到 1023 之间。

```
struct ScreenPosition
{
    public int X;
    public int Y;

    public ScreenPosition(int x, int y)
    {
        this.X = rangeCheckedX(x);
        this.Y = rangeCheckedY(y);
    }

    private static int rangeCheckedX(int x)
    {
        if (x < 0 || x > 1279)
        {
            throw new ArgumentOutOfRangeException("X");
        }
        return x;
    }

    private static int rangeCheckedY(int y)
    {
        if (y < 0 || y > 1023)
        {
            throw new ArgumentOutOfRangeException("Y");
        }
        return y;
    }
}
```

这种结构的一个问题是它不遵循封装的黄金法则——它不保持其数据私有。公共数据通常是个坏主意，因为类无法控制应用程序指定的值。例如，ScreenPosition 构造函数会检查其参数以确保它们在指定范围内，但无法对公共字段的“原始”访问进行此类检查。迟早（可能是迟早），使用此类的开发人员在应用程序中出现的错误或误解可能导致 X 或 Y 超出此范围：

```
ScreenPosition origin = new ScreenPosition(0, 0);
...
int xpos = origin.X;
origin.Y = -100; // oops
```

解决此问题的常见方法是将字段设为私有，并添加访问器方法和修改器方法，分别读取和写入每个私有字段的值。然后，修改器方法可以检查新字段值的范围。例如，以下代码包含 X 字段的访问器 (GetX) 和修改器 (SetX)。请注意，SetX 检查传入的参数。

```
struct ScreenPosition
{
    private int X;
    private int Y;
    ...
    public int GetX()
    {
        return this.x;
    }

    public void SetX(int newX)
    {
        this.x = rangeCheckedX(newX);
    }
    ...
    private static int rangeCheckedX(int x) { ... }
    private static int rangeCheckedY(int y) { ... }
    private int x, y;
}
```

该代码现在成功强制执行范围约束，这很好。但是，为此有价值的保证付出了代价：ScreenPosition 不再具有自然的字段类似语法。它改用笨拙的基于方法的语法。

以下示例将 X 的值增加 10。为此，它必须使用 GetX 访问器方法读取 X 的值，然后使用 SetX 修改器方法写入 X 的值。

```
int xpos = origin.GetX();
origin.SetX(xpos + 10);
```

将此与 X 字段为公共时的等效代码进行比较：

```
origin.X += 10;
```

毫无疑问，在这种情况下，使用公共字段在语法上更清晰、更短、更容易。不幸的是，使用公共字段会破坏封装。通过使用属性，您可以兼得两全其美——字段和方法——在保留封装的同时提供字段类似的语法。

### 什么是属性？

属性是字段和方法的混合体——它看起来像字段，但充当方法。您使用与访问字段相同的语法来访问属性。但是，编译器会自动将这种字段类似的语法转换为对访问器方法的调用（有时称为属性 getter 和属性 setter）。

属性声明的语法如下：

```
AccessModifier Type PropertyName
{
    get
    {
        // read accessor code
    }
    set
    {
        // write accessor code
    }
}
```

属性可以包含两个代码块，分别以 get 和 set 关键字开头。get 块包含读取属性时执行的语句，set 块包含写入属性时运行的语句。属性的类型指定 get 和 set 访问器读取和写入的数据类型。

下一个代码示例展示了使用属性重写后的 ScreenPosition 结构。查看此代码时，请注意以下几点：

- 小写 _x 和 _y 是私有字段。
- 大写 X 和 Y 是公共属性。
- 所有 set 访问器都通过名为 value 的隐藏内置参数传递要写入的数据。

```
struct ScreenPosition
{
    private int _x, _y;

    public ScreenPosition(int X, int Y)
    {
        this._x = rangeChecked(X);
        this._y = rangeChecked(Y);
    }

    public int X
    {
        get { return this._x; }
        set { this._x = rangeChecked(value); }
    }

    public int Y
    {
        get { return this._y; }
        set { this._y = rangeChecked(value); }
    }

    private static int rangeChecked(int x) { ... }
    private static int rangeChecked(int y) { ... }
}
```




在此示例中，私有字段直接实现每个属性，但这只是实现属性的一种方式。所需要的只是让 get 访问器返回指定类型的值。这样的值可以轻松地动态计算，而不仅仅是从存储的数据中检索，在这种情况下可能不需要物理字段。

> 注意 虽然本章中的示例展示了如何为结构定义属性，但属性同样适用于类；语法相同。

对于简单属性，可以使用表达式主体成员，而不是为 get 和 set 访问器使用完整的方法语法。例如，可以像这样简化前面示例中显示的 X 和 Y 属性：

```
public int X
{
    get => this._x;
    set => this._x = rangeCheckedX(value);
}

public int Y
{
    get => this._y;
    set => this._y = rangeCheckedY(value);
}
```

请注意，您不需要为 get 访问器指定 return 关键字；只需提供一个在每次读取属性时都会求值的表达式即可。这种语法更简洁，且可以说更自然，尽管从功能上讲，属性执行的任务相同。使用哪种是个人偏好问题，但对于简单属性，我建议采用表达式主体语法。当然，您可以混合使用；可以将简单的 get 访问器实现为表达式主体成员，但更复杂的 set 访问器仍可使用方法语法。

> ## 属性和字段名称：警告
> 
> 第 2 章“使用变量、运算符和表达式”中的“命名变量”部分提供了命名变量的建议。特别是，它指出应避免以下划线开头标识符。但是，您可以看到 ScreenPosition 结构并未完全遵循此指导；它包含名为 _x 和 _y 的字段。
> 
> 这种异常有充分的理由。第 7 章“创建和管理类和对象”中的侧边栏“命名和可访问性”描述了通常使用以大写字母开头的标识符来命名公共可访问的方法和字段，并使用以小写字母开头的标识符来命名私有方法和字段。将这两种做法结合起来，可能会导致您为属性和私有字段命名，两者仅在首字母的大小写上有所不同，许多组织确实如此。

如果您的组织遵循这种方法，则应了解一个重要缺点。请查看以下代码，它实现了一个名为 Employee 的类。employeeID 字段是私有的，但 EmployeeID 属性提供对此字段的公共访问。

```
class Employee
{
    private int employeeID;
    public int EmployeeID
    {
        get => this.EmployeeID;
        set => this.EmployeeID = value;
    }
}
```

此代码可以完美编译，但每当访问 EmployeeID 属性时，程序都会引发 StackOverflowException 异常。异常的原因是 get 和 set 访问器引用的是属性（大写 E）而不是私有字段（小写 e），这会触发无限递归循环，最终导致进程耗尽可用内存。这种类型的错误非常难以发现！出于这个原因，本书中的示例将用于为属性提供数据的私有字段命名为带前导下划线的名称；这使它们与属性名称更容易区分。所有其他私有字段将继续使用不带前导下划线的 camelCase 标识符。

# 使用属性

在表达式中使用属性时，可以在读取上下文（检索其值时）和写入上下文（修改其值时）使用它。以下示例展示了如何读取 ScreenPosition 结构的 X 和 Y 属性的值：

```
ScreenPosition origin = new ScreenPosition(0, 0);
int xpos = origin.X; // calls origin.X.get
int ypos = origin.Y; // calls origin.Y.get
```

请注意，访问属性和字段使用相同的语法。在读取上下文中使用属性时，编译器会自动将类似字段的代码转换为对该属性 get 访问器的调用。同样，如果在写入上下文中使用属性，编译器会自动将类似字段的代码转换为对该属性 set 访问器的调用。

```
origin.X = 40; // calls origin.X.set, with value set to 40
origin.Y = 100; // calls origin.Y.set, with value set to 100
```

正在赋值的值通过 value 变量传递到 set 访问器，如前一节所述。运行时会自动执行此操作。

还可以在读/写上下文中使用属性。在这种情况下，get 访问器和 set 访问器都会被使用。例如，编译器会自动将以下语句转换为对 get 和 set 访问器的调用：

```
origin.X += 10;
```

提示。可以以与声明静态字段和方法相同的方式声明静态属性。可以使用类或结构的名称（而不是类或结构的实例）来访问静态属性。

# 只读属性

可以声明仅包含 get 访问器的属性。在这种情况下，只能在读取上下文中使用该属性。例如，以下是将 ScreenPosition 结构的 X 属性声明为只读属性：

```
struct ScreenPosition
{
    private int _x;
    ...
    public int X
    {
        get => this._x;
    }
}
```

X 属性不包含 set 访问器；因此，任何尝试在写入上下文中使用 X 的操作都会失败，如以下示例所示：

```
origin.X = 140; // compile-time error
```

# 只写属性

同样，可以声明仅包含 set 访问器的属性。在这种情况下，只能在写入上下文中使用该属性。例如，以下是将 ScreenPosition 结构的 X 属性声明为只写属性：

```
struct ScreenPosition
{
    private int _x;
    ...
    public int X
    {
        set => this._x = RangeCheckedX(value);
    }
}
```

X 属性不包含 get 访问器；因此，任何尝试在读取上下文中使用 X 的操作都会失败，如下所示：

```
Console.WriteLine(origin.X); // compile-time error
origin.X = 200; // compiles OK
origin.X += 10; // compile-time error
```

注意：只写属性对于密码等安全数据很有用。理想情况下，实现安全性的应用程序应允许您设置密码，但绝不允许您读取它。当用户尝试登录时，用户可以提供密码。登录方法可以将此密码与存储的密码进行比较，并仅返回是否匹配的指示。

# 属性可访问性

声明属性时，可以指定属性的可访问性（使用 public、private 或 protected 关键字）。但是，可以在属性声明中为 get 和 set 访问器重写属性的可访问性。例如，以下代码中所示的 ScreenPosition 结构版本将 X 和 Y 属性的 set 访问器定义为私有。（get 访问器是公共的，因为属性是公共的。）

```
struct ScreenPosition
{
    private int _x, y;
    ...
    public int X
    {
        get => this._x;
        private set => this._x = rangeCheckedX(value);
    }

    public int Y
    {
        get => this._y;
        private set => this._y = rangeCheckedY(value);
    }
    ...
}
```

定义彼此具有不同可访问性的访问器时，必须遵守一些规则。

- 定义访问器时，只能更改其中一个访问器的可访问性。将属性定义为公共，然后再将两个访问器的可访问性都更改为私有，这没有多大意义。
- 修饰符不得指定比属性本身限制性更低的可访问性。例如，如果属性声明为私有，则不能将读取访问器指定为公共。（相反，您会将属性设为公共，并将写入访问器设为私有。）




## 了解属性限制

属性在外观、行为和感觉上都像字段，当你使用它们读取或写入数据时也是如此。但是，它们不是真正的字段，且适用某些限制：

- 只有在结构体或类初始化之后，才能通过其属性赋值。以下代码示例是非法的，因为 `location` 变量未初始化（未使用 `new`）：

```
ScreenPosition location;
location.X = 40; // compile-time error: location variable not initialized
```

> 注意
> 这可能看起来微不足道，但如果 X 是字段而非属性，则代码是合法的。出于此原因，你应从一开始就使用属性而非字段来定义结构体和类，而非日后再将字段迁移到属性。在将字段更改为属性后，使用你的类和结构体的代码可能不再工作。你将在本章后面的“生成自动属性”部分再次讨论此主题。

- 不能将属性用作方法的 ref 或 out 参数（尽管可以将可写字段用作 ref 或 out 参数）。这很合理，因为属性并不真正指向内存位置；相反，它指向访问器方法，如以下示例所示：

```
MyMethod(ref location.X); // compile-time error
```

- 属性最多只能包含一个 get 访问器和一个 set 访问器。属性不能包含其他方法、字段或属性。

- get 和 set 访问器不能接受任何参数。正在赋值的数据会自动通过 `value` 变量传递给 set 访问器。

- 不能使用 `const` 声明属性，如下所示：

```
const int X
{
    get => ...
    set => ...
} // compile-time error
```

## 适当使用属性

属性是一项强大的功能。使用得当，它们可以帮助使代码更易于理解和维护。但是，它们不能替代仔细的面向对象设计，后者应关注对象的行为而非对象的属性。

仅通过常规方法或属性访问私有字段，本身并不能使你的代码设计良好。例如，银行账户持有余额，指示账户中可用的资金。因此，你可能会想在 BankAccount 类上创建一个 Balance 属性，如下所示：

```
class BankAccount
{
    private decimal _balance;
    ...
    public decimal Balance
    {
        get => this._balance;
        set => this._balance = value;
    }
}
```

这是一种糟糕的设计，因为它无法表示有人从账户取款或存款时所需的功能。（如果你知道有哪家银行允许你在不实际向账户存入资金的情况下直接增加账户余额，请告诉我！）

编程时，尝试在解决方案中表达你正在解决的问题，不要在大量低级语法中迷失。如以下示例所示，为 BankAccount 类提供 Deposit 和 withdraw 方法，而不是属性设置器：

```
class BankAccount
{
    private decimal _balance;
    ...
    public decimal Balance { get => this._balance; }
    public void Deposit(decimal amount) { ... }
    public bool Withdraw(decimal amount) { ... }
}
```

## 声明接口属性

你在第 13 章“创建接口和定义抽象类”中接触过接口。你可以使用接口定义属性以及方法。为此，你指定 get 或 set 关键字或两者皆指定，但将 get 或 set 访问器的主体替换为分号，如下所示：

```
interface IScreenPosition
{
    int X { get; set; }
    int Y { get; set; }
}
```

任何实现此接口的类或结构体都必须使用 get 和 set 访问器方法（或表达式体成员）实现 X 和 Y 属性。

```
struct ScreenPosition : IScreenPosition
{
    ...
    public int X
    {
        get { ... } // or get => ...
        set { ... } // or set => ...
    }
    public int Y
    {
        get { ... }
        set { ... }
    }
    ...
}
```

如果在类中实现接口属性，可以将属性实现声明为 virtual，这使派生类能够重写这些实现。

```
class ScreenPosition : IScreenPosition
{
    ...
    public virtual int X
    {
        get { ... }
        set { ... }
    }
    public virtual int Y
    {
        get { ... }
        set { ... }
    }
    ...
}
```

> **注意** 此示例显示一个类。请记住，在创建结构体时 virtual 关键字无效，因为结构体不支持继承。

你还可以选择使用第 13 章中介绍的显式接口实现语法来实现属性。属性的显式实现是非公共和非 virtual 的（且不能被重写）。

```
```csharp
struct ScreenPosition : IScreenPosition
{
    ...
    int IScreenPosition.X
    {
        get { ... }
        set { ... }
    }

    int IScreenPosition.Y
    {
        get { ... }
        set { ... }
    }

    ...
}
```
```

## 用属性替换方法

第 13 章教你如何创建一个绘图应用程序，用户可以在窗口的画布上放置圆形和正方形。在该章的练习中，你将 Circle 和 Square 类的共同功能提取到一个名为 DrawingShape 的抽象类中。DrawingShape 类提供 SetLocation 和 SetColor 方法，应用程序使用这些方法来指定屏幕上图形的位置和颜色。在以下练习中，你将修改 DrawingShape 类，以将图形的位置和颜色公开为属性。

### 使用属性

- 1. 如果 Visual Studio 2022 未运行，请启动它。

- 2. 打开 Drawing 解决方案，它位于你的“文档”文件夹中的 \Microsoft Press\VCSBS\Chapter 15\ Drawing Using Properties 文件夹中。

- 3. 在代码和文本编辑器窗口中显示 DrawingShape.cs 文件。

此文件包含第 13 章中的 DrawingShape 类，只不过，按照本章前面描述的建议，size 字段已重命名为 _size，x 和 y 字段已重命名为 _x 和 _y。

```
```csharp
abstract class DrawingShape
{
    protected int _size;
    protected int _x = 0, _y = 0;
    ...
}
```
```

- 4. 在代码和文本编辑器窗口中打开 Drawing 项目的 IDraw.cs 文件。

此接口指定 SetLocation 方法，如下所示：

```
interface IDraw
{
    void SetLocation(int xCoord, int yCoord);
    ...
}
```

此方法的目的是将传入的值设置为 DrawingShape 对象的 _x 和 _y 字段。此方法可以替换为一对属性。

- 5. 删除此方法，并用名为 X 和 Y 的一对属性定义替换它，如下所示：

```
interface IDraw
{
    int X { get; set; }
    int Y { get; set; }
    ...
}
```

- 6. 在 DrawingShape 类中，删除 SetLocation 方法，并用以下 X 和 Y 属性的实现替换它：

```
public int X
{
    get => this._x;
    set => this._x = value;
}

public int Y
{
    get => this._y;
    set => this._y = value;
}
```

- 7. 在代码和文本编辑器窗口中显示 DrawingPad.xaml.cs 文件并找到 drawingCanvas_Tapped 方法。

当用户点按屏幕或单击鼠标左键时，此方法将运行。它会在用户点按或单击的位置在屏幕上绘制一个正方形。

- 8. 找到调用 SetLocation 方法以设置屏幕上正方形位置的语句。它位于 if 语句块中，如以下所示：

```
if (mySquare is IDraw)
{
    IDraw drawSquare = mySquare;
    drawSquare.SetLocation((int)mouseLocation.X, (int)mouseLocation.Y);
    drawSquare.Draw(drawingCanvas);
}
```





9. 将此语句替换为设置 Square 对象 X 和 Y 属性的代码，如以下代码中粗体所示：

```csharp
if (myShape is IDraw)
{
    IDraw drawSquare = mySquare;
    drawSquare.X = (int)mouseLocation.X;
    drawSquare.Y = (int)mouseLocation.Y;
    drawSquare.Draw(drawingCanvas);
}
```

10. 找到 drawingCanvas_RightTapped 方法。

当用户在屏幕上点击并按住手指或单击鼠标右键时，此方法将运行。它会在用户点击并按住或右键单击的位置绘制一个圆。

11. 在此方法中，替换调用 Circle 对象 SetLocation 方法的语句，改为设置 X 和 Y 属性，如以下示例中粗体所示：

```csharp
if (myCircle is IDraw)
{
    IDraw drawCircle = myCircle;
    drawCircle.X = (int)mouseLocation.X;
    drawCircle.Y = (int)mouseLocation.Y;
    drawCircle.Draw(drawingCanvas);
}
```

12. 在“代码和文本编辑器”窗口中打开 Drawing 项目的 IColor.cs 文件。此接口指定 SetColor 方法，如下所示：

```csharp
interface IColor
{
    void SetColor(Color color);
}
```

13. 删除此方法，并用名为 Color 的属性定义替换它，如下所示：

```csharp
interface IColor
{
    Color Color { set; }
}
```

> **注意** 属性与类型同名是常见做法（本示例中的 Color）。

14. 返回“代码和文本编辑器”窗口中的 DrawingShape 类。用此处所示的 Color 属性替换此类中的 SetColor 方法：

```
public Color Color
{
    set
    {
        if (this.shape is not null)
        {
            SolidColorBrush brush = new SolidColorBrush(value);
            this.shape.Fill = brush;
        }
    }
}
```

> **注意** set 访问器的代码与原始 SetColor 方法几乎相同，只是创建 SolidColorBrush 对象的语句传递了 value 参数。此外，这是一个方法语法比使用表达式体成员更合适的示例。

15. 返回“代码和文本编辑器”窗口中的 DrawingPad.xaml.cs 文件。在 drawingCanvas_Tapped 方法中，修改设置 Square 对象颜色的语句，使其与以下粗体代码匹配：

```
if (mySquare is IColor)
{
    IColor colorSquare = mySquare;
    colorSquare.Color = Colors.BlueViolet;
}
```

16. 同样，在 drawingCanvas_RightTapped 方法中，按粗体所示修改设置 Circle 对象颜色的语句。

```
if (myCircle is IColor)
{
    IColor colorCircle = myCircle;
    colorCircle.Color = Colors.HotPink;
}
```

17. 在“调试”菜单上，选择“开始调试”以生成并运行项目。

18. 验证应用程序的运行方式与之前相同。如果在屏幕上轻触或在画布上单击鼠标左键，应用程序应绘制一个正方形；如果点击并按住或单击鼠标右键，应用程序应绘制一个圆：

![](img/9e8943a8ec32fe260d556824a524bdf0_408_0.png)

19. 返回 Visual Studio 2022 编程环境并停止调试。

## 使用属性进行模式匹配

C# 包含可利用类型中属性值的模式匹配功能。例如，假设你正在应用程序中建模银行账户。你定义了以下接口：

```
interface IBankAccount
{
    decimal Balance { get; }
    decimal OverdraftLimit { get; }
    void Deposit(decimal amount);
    decimal Withdraw(decimal amount);
}
```

你实现了多种类型的银行账户，每种都有不同的限制和利率：

```
class CurrentAccount : IBankAccount
{
    // Implementation details not shown
}
...
class DepositAccount : IBankAccount
{
    // Implementation details not shown
}
...
class HighInterestSavingsAccount : IBankAccount
{
    // Implementation details not shown
}
...
```

你想编写一个方法，用于计算任何这些类型账户的应收利息。支付的利息金额取决于余额和账户类型。switch 语句使你能够基于模式匹配功能快速轻松地执行一组复杂规则，这些功能使你能够确定对象的类型及其属性的值。以下代码显示了 CalculateInterest 方法：

```
public static decimal CalculateInterest(IBankAccount acc) =>
    acc switch
    {
        CurrentAccount ca when ca.Balance < 500 => 0.05m,
        CurrentAccount ca when ca.Balance > 500 && ca.Balance < 5000 => 0.5m,
        CurrentAccount ca when ca.Balance > 5000 => 0.75m,
        DepositAccount da when da.Balance > 2000 => 0.75m,
        DepositAccount da when da.Balance <= 2000 => 0.5m,
        HighInterestSavingsAccount hisa when hisa.Balance >= 5000 => 2.0m,
        HighInterestSavingsAccount => 1.2m,
        _ => throw new ArgumentException($"Unknown account type")
    };
```

每个 switch 表达式的 when 子句都会检查 Balance 属性。这种方法清晰简洁；它读起来更像是关于如何计算利息的用户规范，而不是一段 C# 代码。

## 生成自动属性

如前本章所述，属性的主要目的是向外部隐藏字段的实现。如果属性确实执行一些有用的工作，这没问题；但如果 get 和 set 访问器仅封装读取或向字段赋值的操作，你可能会质疑这种方法的价值。

即使在这种情况下，你也应该定义属性而不是将数据公开为公共字段，原因至少有两个：

- 与应用程序的兼容性 字段和属性在程序集中使用不同的元数据来公开自身。如果你开发一个类并决定使用公共字段，那么任何使用该类的应用程序都会将这些项引用为字段。虽然你读写字段时使用的 C# 语法与读写属性时相同，但编译后的代码实际上有很大不同——C# 编译器只是向你隐藏了这些差异。如果你后来决定确实需要将这些字段更改为属性（也许业务需求已更改，在赋值时需要执行其他逻辑），则现有应用程序将无法在不重新编译的情况下使用更新后的类版本。如果你已在组织中大量设备上部署了应用程序，这会很尴尬。有绕过此问题的方法，但通常最好从一开始就避免陷入这种情况。

- 与接口的兼容性 如果你正在实现一个接口，而该接口将某项定义为属性，则必须编写与接口规范匹配的属性，即使该属性只是读写私有字段中的数据。你不能仅通过公开同名的公共字段来实现属性。

C# 语言的设计者认识到程序员很忙，不应该浪费时间编写不必要的代码。为此，C# 编译器可以自动生成属性代码，如下所示：

```
class Circle
{
    public int Radius { get; set; }
    ...
}
```

在此示例中，Circle 类包含名为 Radius 的属性。除了属性的类型外，你未指定该属性的工作方式——get 和 set 访问器为空。C# 编译器将此定义转换为一个私有字段和一个默认实现，其外观类似于以下内容：

```
class Circle
{
    private int _radius;
    public int Radius{
        get
        {
            return this._radius;
        }
        set
        {
            this._radius = value;
        }
    }
    ...
}
```

因此，只需付出很少的努力，你就可以使用自动生成的代码实现一个简单的属性。如果以后需要包含其他逻辑，可以在不破坏任何现有应用程序的情况下进行。

> **注意** 定义自动属性的语法与在接口中定义属性的语法几乎相同。例外情况是，自动属性可以指定访问修饰符，如 private、public 或 protected。

你可以通过在属性声明中省略空的 set 访问器来创建只读自动属性，如下所示：

```
class Circle
{
    public DateTime CircleCreatedDate { get; }
    ...
}
```

这在你想要创建不可变属性（即在对象构造时设置且随后无法更改的属性）的场景中很有用。例如，你可能想要设置对象的创建日期或创建它的用户名，或者想要为对象生成唯一标识符值。这些通常是你希望只设置一次并防止其被修改的值。考虑到这一点，C# 允许你初始化



有两种方式可以创建只读自动属性。你可以从构造函数中初始化属性，如下所示：

```
class Circle
{
    public Circle()
    {
        CircleCreatedDate = DateTime.Now;
    }

    public DateTime CircleCreatedDate { get; }
    ...
}
```

或者，你可以在声明属性时直接初始化它，如下所示：

```
class Circle
{
    public DateTime CircleCreatedDate { get; } = DateTime.Now;
    ...
}
```

请注意，如果以这种方式初始化属性，同时又在构造函数中设置其值，则构造函数提供的值将覆盖属性初始化器指定的值。请二选一，不要同时使用！

> 注意 你无法创建只写自动属性。如果尝试创建没有 get 访问器的自动属性，将会出现编译时错误。

## 使用属性初始化对象

在第 7 章中，你学习了如何定义构造函数来初始化对象。一个对象可以有多个构造函数，你可以定义带有不同参数的构造函数来初始化对象中的不同元素。例如，你可以定义一个模拟三角形的类，如下所示：

```
public class Triangle
{
    private int side1length;
    private int side2length;
    private int side3length;

    // default constructor - default values for all sides
    public Triangle()
    {
        this.side1length = this.side2length = this.side3length = 10;
    }

    // specify length for side1length, default values for the others
    public Triangle(int length1)
    {
        this.side1length = length1;
        this.side2Length = this.side3Length = 0;
    }

    // specify length for side1Length and side2Length,
    // default value for side3Length
    public Triangle(int length1, int length2)
    {
        this.side1Length = length1;
        this.side2Length = length2;
        this.side3Length = 10;
    }

    // specify length for all sides
    public Triangle(int length1, int length2, int length3)
    {
        this.side1Length = length1;
        this.side2Length = length2;
        this.side3Length = length3;
    }
}
```

根据类包含的字段数量以及你希望为初始化字段启用的各种组合，你最终可能需要编写大量构造函数。如果许多字段具有相同类型，也存在潜在问题：你可能无法为所有字段组合编写唯一的构造函数。例如，在前面的 Triangle 类中，你无法轻松添加一个仅初始化 side1Length 和 side3Length 字段的构造函数，因为它不会具有唯一签名；它将采用两个 int 参数，而初始化 side1Length 和 side2Length 的构造函数已经具有此签名。

一种可能的解决方案是定义一个接受可选参数的构造函数，并在创建 Triangle 对象时使用命名参数指定参数值。然而，更好的、更透明的解决方案是将私有字段初始化为一组默认值，并将其作为属性公开，如下所示：

```
public class Triangle
{
    private int side1Length = 10;
    private int side2Length = 10;
    private int side3Length = 10;

    public int Side1Length
    {
        set => this.side1Length = value;
    }

    public int Side2Length
    {
        set => this.side2Length = value;
    }

    public int Side3Length
    {
        set => this.side3Length = value;
    }
}
```

创建类的实例时，可以通过指定任何带有 set 访问器的公共属性的名称和值来对其进行初始化。例如，你可以创建 Triangle 对象并初始化三个边的任意组合，如下所示：

```
Triangle tr1 = new Triangle { Side3Length = 15 };
Triangle tr2 = new Triangle { Side1Length = 15, Side3Length = 20 };
Triangle tr3 = new Triangle { Side2Length = 12, Side1Length = 17 };
Triangle tr4 = new Triangle { Side1Length = 9, Side2Length = 12, Side3Length = 15 };
```

这种语法称为对象初始化器。以这种方式调用对象初始化器时，C# 编译器会生成代码，先调用默认构造函数，然后调用每个命名属性的 set 访问器，使用指定的值对其进行初始化。你也可以将对象初始化器与非默认构造函数结合使用。例如，如果 Triangle 类还提供了一个接受单个字符串参数（描述三角形类型）的构造函数，你可以调用此构造函数并初始化其他属性，如下所示：

```
Triangle tri5 = new Triangle("Equilateral triangle")
{
    Side1Length = 3,
    Side2Length = 3,
    Side3Length = 3
};
```

需要记住的重要一点是，构造函数先运行，随后设置属性。如果构造函数将对象中的字段设置为特定值，而你指定的属性会更改这些值，那么理解这种顺序非常重要。

## 自动属性和不可变性

自动属性的一个缺点是，它们必须是可变的，才能让初始化器正常工作。请回顾，对象初始化过程的工作方式是先使用构造函数实例化对象，然后在对象创建后将值写入指定的属性。如果属性是只读的（它有 get 访问器但没有 set 访问器），那么在对象实例化后尝试更改属性值将会失败，即使使用对象初始化语法也是如此。

幸运的是，C# 9.0 及更高版本提供了自动仅初始化属性来处理这种情况。你可以使用 init 访问器创建仅初始化属性。以下示例显示了一个用于捕获学校学生成绩信息的类：

```
class Grade
{
    public int StudentID { get; init; }
    public string Subject { get; init; }
    public char SubjectGrade { get; init; }
}
```

你可以创建一个新的 Grade 对象并像以前一样初始化其值：

```
var grade1 = new Grade() { StudentID = 1, Subject = "Math", SubjectGrade = 'A' };
```

但是，任何尝试修改对象中字段的操作都会导致编译器错误：

```
grade1.SubjectGrade = 'B'; // Causes the compiler error:
// Init-only property or indexer 'Grade.SubjectGrade'
// can only be assigned in an object initializer
```

在下一个练习中，你将定义一个用于建模正多边形的类，该类包含自动属性，用于提供关于多边形包含的边数和这些边长度的信息。在此练习中，你将实现 get 和 set 访问器。你将在本章最后一部分看到 init 访问器的实际应用。

## 定义自动属性并使用对象初始化器

- 1. 在 Visual Studio 2022 中，打开 AutomaticProperties 解决方案，该解决方案位于你的文档文件夹中的 \Microsoft Press\CSBS\Chapter 15\AutomaticProperties 文件夹中。AutomaticProperties 项目包含 Program.cs 文件，该文件定义了 Program 类及其 Main 和 doWork 方法，你在以前的练习中见过它们。

- 2. 在“解决方案资源管理器”中，右键单击 AutomaticProperties 项目，指向“添加”，然后选择“类”以打开“添加新项 - AutomaticProperties”对话框。

- 3. 在“名称”框中，键入 Polygon.cs，然后选择“添加”。包含 Polygon 类的 Polygon.cs 文件将被创建并添加到项目中，并在“代码和文本编辑器”窗口中显示。

- 4. 将自动属性 NumSides 和 SideLength 添加到 Polygon 类中，如下面的粗体所示：
```
class Polygon
{
    public int NumSides { get; set; }
    public double SideLength { get; set; }
}
```

- 5. 将以下显示为粗体的默认构造函数添加到 Polygon 类中：
```
class Polygon
{
    ...
    public Polygon()
    {
        this.NumSides = 4;
        this.SideLength = 10.0;
    }
}
```

此构造函数使用默认值初始化 NumSides 和 SideLength 字段。在此练习中，默认多边形是边长为 10 个单位的正方形。





6. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。

7. 将此处以粗体显示的语句添加到 doWork 方法中，替换 // TODO: 注释：

```
static void doWork()
{
    Polygon square = new Polygon();
    Polygon triangle = new Polygon { NumSides = 3 };
    Polygon pentagon = new Polygon { SideLength = 15.5, NumSides = 5 };
}
```

这些语句创建 Polygon 对象。square 变量通过使用默认构造函数进行初始化。triangle 和 pentagon 变量也通过使用默认构造函数进行初始化，然后此代码更改 Polygon 类公开的属性的值。对于 triangle 变量，NumSides 属性设置为 3，但 SideLength 属性保留其默认值 10.0。对于 pentagon 变量，代码更改 SideLength 和 NumSides 属性的值。

8. 将此处以粗体显示的以下代码添加到 doWork 方法的末尾：

```
static void doWork()
{
    ...
    Console.WriteLine("Square: number of sides is {square.NumSides}, length of each side is {square.SideLength}");
    Console.WriteLine("Triangle: number of sides is {triangle.NumSides}, length of each side is {triangle.SideLength}");
    Console.WriteLine("Pentagon: number of sides is {pentagon.NumSides}, length of each side is {pentagon.SideLength}");
}
```

这些语句显示每个 Polygon 对象的 NumSides 和 SideLength 属性的值。

9. 在“调试”菜单上，选择“启动但不调试”。

验证程序生成并运行，将此处所示消息写入控制台窗口。

![](img/9e8943a8ec32fe260d556824a524bdf0_415_0.png)

10. 按 Enter 关闭应用程序并返回到 Visual Studio 2022。

## 使用带属性的记录实现轻量级结构

你创建结构和类来建模实体。实体中的字段表示实体的状态。在许多情况下，此状态可能会随时间变化。但是，可能会出现你希望实体不可变的情况。

你已经了解如何创建带有只读和 init-only 属性的结构和类以提供这种不可变性。但是，创建此类类型的语法可能有点冗长。当你定义不可变对象时，你实际上只想指定其字段的名称和类型，并让编译器生成提供实现的代码。C# 9.0 引入的记录提供了此功能。

将记录视为轻量级结构。记录是值类型，具有内置功能以支持不可变性。记录的另一个特性是其相等性概念。当你比较两个对象的相等性时，你实际上在做什么？对于类，相等性验证对象是否实际上是对堆中同一项的引用。对于结构，相等性基于值：如果两个结构包含相同数据的字段，则它们相等。但是，结构的默认相等性实现是通过从 ValueType 继承的 Equals 方法。此实现使用反射查询正在比较的结构中的字段，然后对两个结构进行逐字段检查。

此方法非常通用，虽然有效，但效率不高。你可以重写 Equals 方法以提供自己的版本，但如果这样做，也应该重写 GetHashCode 方法。.NET 库中的各种方法会调用此方法来确定对象的 ID，结构的两个实例不应返回相同值。总体结果是，一个看似简单的结构可能会膨胀，以提供使用结构所需的必要编码基础架构。

![](img/9e8943a8ec32fe260d556824a524bdf0_416_0.png)

> 注意 在通用 Windows 平台 (UWP) 应用程序和 UWP 类库中创建的结构实际上并不基于 ValueType 基类型。UWP 应用使用不同的运行时，该运行时生成这些方法的默认实现。

回到前面的学生成绩示例，你可以像这样将 Grade 类型实现为结构（某些详细信息已省略）：

```
struct Grade
{
    public int StudentID { get; init; }
    public string Subject { get; init; }
    public char SubjectGrade { get; init; }
    public override bool Equals(object obj)
    {
        ...
    }
    public override int GetHashCode()
    {
        ...
    }
}
```

你可以像以前一样使用对象初始化实例化 Grade 结构的新实例，并且可以在实例之间复制数据：

```
var grade1 = new Grade() { StudentID = 1, Subject = "Math", SubjectGrade = 'A' };
var grade2 = new Grade() { StudentID = 1, Subject = "French", SubjectGrade = 'C' };
var grade3 = grade1; // Copy the grade1 instance
```

你可以尝试显示 Grade 结构的内容：

```
Console.WriteLine(grade1);
Console.WriteLine(grade2);
Console.WriteLine(grade3);
```

问题是，除非你像本书前面所述那样重写了结构的 ToString 方法，否则输出仅如下所示：

```
Grade
Grade
Grade
```

要测试相等性，请使用结构提供的 Equals 方法。

```
Console.WriteLine($"grade1.Equals(grade3):");
```

此语句的输出为：

```
True
```

学生成绩类型是记录的天然候选者。你可以使用与结构非常相似的语法定义记录：

```
record Grade
{
    public int StudentID { get; init; }
    public string Subject { get; init; }
    public char SubjectGrade { get; init; }
}
```

但是，记录提供了一种简洁的快捷语法来实现相同的目的。你可以简单地定义相同的记录类型，如下所示：

```
record Grade(int StudentID, string Subject, char SubjectGrade);
```

每个字段都生成带有 get 访问器和 init 访问器。此外，还会创建一个构造函数，使你能够为每个字段指定值。你可以创建 Grade 记录的实例并复制 Grade 实例，如下所示：

```
var grade1 = new Grade(1, "Math", 'A');
var grade2 = new Grade(1, "French", 'C');
var grade3 = grade1; // Copy the grade1 instance
```

如果你觉得此语法过于简洁，可以为构造函数提供的每个参数命名：
var grade1 = new Grade(StudentID: 1, Subject: "Math", SubjectGrade: 'A');

记录的真正乐趣在于，当你发现它们具有 ToString 方法的内置实现，可以自动显示记录内容时。以下语句：

```
Console.WriteLine(grade1);
Console.WriteLine(grade2);
Console.WriteLine(grade3);
```

显示此处所示的输出：
```
Grade { StudentID = 1, Subject = Math, SubjectGrade = A }
Grade { StudentID = 1, Subject = French, SubjectGrade = C }
Grade { StudentID = 1, Subject = Math, SubjectGrade = A }
```

此外，记录类型重写了相等运算符 ==，使你能够编写如下语句，该语句显示值 True：
Console.WriteLine($"grade1 == grade3");

> 注意 第 22 章“运算符重载”描述了如何在你自己的类型中重载运算符。

记录提供的另一个技巧是能够将数据从一个记录部分复制到另一个记录。如果你想创建另一个 Grade 记录，其 Math 为 A 但针对不同的学生，可以使用以下代码：
var grade4 = grade1 with { StudentID = 2 };

记录类型支持解构，以便你能够快速从记录中检索字段值。你创建一个与每个字段匹配的变量元组，然后将记录分配给元组。编译器可以自动推断元组中每个变量的类型。在 Grade 示例中，你可以使用元组解构记录并显示字段值，如下所示：
var (studentID, subjectName, grade) = grade1;
Console.WriteLine($"({studentID}, {subjectName}, {grade})");

在本章的最后一个练习中，你将创建一个记录类型，用于在学生报名参加学校课程时捕获学生注册信息。

## 定义和使用记录类型

- 1. 在 Visual Studio 2022 中，打开 StudentEnrollment 解决方案，该解决方案位于你的“文档”文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 15\\StudentEnrollment 文件夹中。此项目包含 Program.cs 文件，其中包含你以前见过的 Main 和 doWork 测试方法。

- 2. 在“解决方案资源管理器”中，右键单击 StudentEnrollment 项目，指向“添加”，然后选择“类”以打开“添加新项 - StudentEnrollment”对话框。





- 3. 在“名称”框中，键入 Enrollment.cs，然后选择“添加”。

注意 目前 Visual Studio 未提供 Record 项模板，因此你将使用 Class 模板并对其进行更改。

- 4. 在 Enrollment.cs 文件中，将 Enrollment 类替换为以下 record 定义：

```csharp
record Enrollment(int StudentID, string CourseName, DateOnly DateEnrolled);
```

仅需执行这些操作。编译器将为每个字段生成 init-only 属性、一个用于填充每个字段的构造函数（连同相等运算符）以及一个重写的 ToString 方法，用于显示记录中的字段。

- 5. 在“代码和文本编辑器”窗口中打开 Program.cs 文件。

- 6. 在 dowork 方法中，将 // TODO: 注释替换为以下代码，该代码创建一个包含四个 Enrollment 记录的数组。第三个记录是第一个记录的副本。第四个记录是第一个记录的副本，但学生 ID 不同：

```csharp
static void dowork()
{
    var Enrollments = new Enrollment[4];
    Enrollments[0] = new Enrollment(StudentID: 1, CourseName: "Physics",
        DateEnrolled: new DateOnly(2021, 07, 20));
    Enrollments[1] = new Enrollment(StudentID: 1, CourseName: "Chemistry",
        DateEnrolled: new DateOnly(2021, 07, 20));
    Enrollments[2] = Enrollments[0];
    Enrollments[3] = Enrollments[0] with { StudentID = 2 };
}
```

- 7. 将以下加粗语句添加到 dowork 方法末尾。这些语句显示每个 Enrollment 记录的内容：

```csharp
static void dowork()
{
    ...
    foreach (var Enrollment in Enrollments)
    {
        Console.WriteLine($"Enrollment");
    }
}
```

- 8. 将以下加粗代码追加到 dowork 方法末尾。这些语句将 Enrollments 数组中的第一个 Enrollment 记录与其他三个记录进行比较，并显示比较结果：

```csharp
static void dowork()
{
    ...
    var firstEnrollment = Enrollments[0];
    foreach (var Enrollment in Enrollments[1..4])
    {
        Console.WriteLine($"firstEnrollment == Enrollment");
    }
}
```

- 9. 不调试启动解决方案。验证结果是否如下所示：

Enrollment ( StudentID = 1, CourseName = Physics, DateEnrolled = 20/07/2021 )
Enrollment ( StudentID = 1, CourseName = Chemistry, DateEnrolled = 20/07/2021 )
Enrollment ( StudentID = 1, CourseName = Physics, DateEnrolled = 20/07/2021 )
Enrollment ( StudentID = 2, CourseName = Physics, DateEnrolled = 20/07/2021 )
False
True
False

比较显示 Enrollments[0] 与 Enrollments[2] 匹配，但不与 Enrollments[1] 或 Enrollments[3] 匹配。请记住，records 是值类型，因此比较基于记录的内容。它们不是同一物理记录。

- 10. 返回 Visual Studio。

- 11. 要测试这些 records 的不可变性，请向 dowork 方法添加以下语句：

static void doWork()
{
    ...
    Enrollments[0].DateEnrolled = new DateOnly(2021, 08, 15);
}

- 12. 在“生成”菜单上，选择“重新生成解决方案”。生成应失败，并显示以下消息：

Init-only property or indexer 'Enrollment.DateEnrolled' can only be assigned in an object initializer, or on 'this' or 'base' in an instance constructor or an 'init' accessor.

- 13. 删除该语句并重新生成项目。项目应再次成功生成。

## 摘要

在本章中，你了解了如何创建和使用属性以便对对象中的数据提供受控访问。你还了解了如何创建自动属性以及如何在初始化对象时使用属性。最后，你学习了如何将 init-only 属性与 records 配合使用以创建不可变值类型。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行，并转到第 16 章“处理二进制数据和使用索引器”。

- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果出现“保存”对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行的操作 |
|---|---|
| 为结构或类声明读/写属性 | 声明属性的类型、名称、get 访问器和 set 访问器。例如：
struct ScreenPosition
{
 ...
 public int X
 {
 get { ... } // or get => ...
 set { ... } // or set => ...
 }
 ...
} |
| 为结构或类声明只读属性 | 声明仅包含 get 访问器的属性。例如：
struct ScreenPosition
{
 ...
 public int X
 {
 get { ... } // or get => ...
 }
 ...
} |
| 为结构或类声明只写属性 | 声明仅包含 set 访问器的属性。例如：
struct ScreenPosition
{
 ...
 public int X
 {
 set { ... } // or set => ...
 }
 ...
} |
| 在接口中声明属性 | 声明带有 get 或 set 关键字（或两者）的属性。例如：
interface IScreenPosition
{
 int X { get; set; } // no body
 int Y { get; set; } // no body
} |
| 在结构或类中实现接口属性 | 在实现接口的类或结构中，声明属性并实现访问器。例如：
struct ScreenPosition : IScreenPosition
{
 public int X
 {
 get { ... }
 set { ... }
 }
 public int Y
 {
 get { ... }
 set { ... }
 }
} |

| 要 | 执行的操作 |
| :--- | :--- |
| 创建自动属性 | 在包含属性的类或结构中，使用空 get 和 set 访问器定义属性。例如：class Polygon { public int NumSides { get; set; } } 如果属性是只读的，则在对象构造函数中或定义属性时初始化该属性。例如：class Circle { public DateTime CircleCreatedDate { get; } = DateTime.Now; } ... |
| 使用属性初始化对象 | 在构造对象时，以大括号括起来的列表形式指定属性及其值。例如：Triangle tri1 = new Triangle { Side2length = 12, Side3length = 17 }; |
| 创建不可变类型 | 定义 init-only 属性。例如：class Grade { public int StudentID { get; init; } public string Subject { get; init; } public char SubjectGrade { get; init; } } |
| 实例化不可变类型 | 使用对象初始化语法，并为每个 init-only 属性指定值。例如：var grade1 = new Grade() { StudentID = 1, Subject = "Math", SubjectGrade = "A" }; |
| 定义和使用不可变 record 类型 | 定义 record 并指定其属性。默认情况下，属性将是不可变的。例如：record Enrollment(int StudentID, string CourseName, DateOnly DateEnrolled); 使用为 record 生成的默认构造函数创建新记录。例如：var Enrollments = new Enrollment(StudentID: 1, CourseName: "Physics", DateEnrolled: new DateOnly(2021, 07, 20)); |
| 从 record 类型中检索字段值 | 使用元组解构 record。例如：var (studentID, subjectName, grade) = grade1; |

## 处理二进制数据和使用索引器

完成本章后，你将能够：

- 解释索引器的用途，并创建和使用索引器来封装对对象的类似数组的逻辑访问。
- 通过声明访问器来控制对索引器的读取和写入访问。
- 创建声明索引器的接口。
- 在继承自接口的结构和类中实现索引器。

第 15 章“实现属性以访问字段”描述了如何实现和使用属性，以便对类中的字段提供受控访问。属性对于镜像包含单个值的字段很有用。但是，如果你想要访问包含多个值的项目，并且想要使用自然且熟悉的语法来执行此操作，则索引器非常有价值。

## 什么是索引器？

你可以将索引器视为智能数组，就像你可以将属性视为智能字段一样。属性在类中封装单个值，而索引器封装一组值。你用于索引器的语法与用于数组的语法相同。

了解索引器的最佳方法是通过示例进行操作。首先，你将考虑一个问题并检查不使用索引器的解决方案。然后，你将处理同一个问题，并查看使用索引器的更好的解决方案。该问题涉及整数，或者更准确地说，是 int 类型。该示例使用 C# 整数来存储和查询作为二进制数据存储的数据，因此了解如何在 C# 中使用整数类型来存储和操作二进制值很有帮助。我们将先讨论这一点。





## 存储二进制值

你通常使用 `int` 来保存整数值。在内部，`int` 将其值存储为32位的序列，其中每位可以是0或1。大多数时候，你不关心这种内部二进制表示，只是将 `int` 类型作为容器来保存整数值。然而，有时程序员会将 `int` 类型用于其他目的。例如，某些程序将 `int` 用作一组二进制标志，并操作 `int` 中的各个位。如果你和我一样是个老派的C程序员，接下来的内容应该会觉得非常熟悉。

> 注意。一些较旧的程序使用 `int` 类型来节省内存。此类程序通常可以追溯到计算机内存大小以千字节而非如今可用的千兆字节来衡量，且内存成本极其昂贵的时代。一个 `int` 包含32位，每位可以是1或0。在某些情况下，程序员将1分配给表示值true，将0分配给表示值false，然后将 `int` 用作一组布尔值。

为了让处理你想作为二进制值集合来处理的数据变得更容易一些，C# 允许你使用二进制表示法来指定整数常量。你通过在常量前加上 `0b` 前缀来指示该常量应被视为二进制表示。例如，以下代码将二进制值 `1111`（十进制中的15）赋值给一个变量：

```
uint binData = 0b1111;
```

请注意，这是一个4位值，但整数占用32位。未指定的任何位都将初始化为0。你还应该注意，当你将整数指定为二进制值时，最好将结果存储为无符号整数（`uint`）。事实上，如果你提供一个完整的32位二进制值，C# 编译器将坚持要求你使用 `uint`。

为了帮助处理长位字符串，你还可以将下划线（`_`）字符作为数字块之间的分隔符插入，如下所示：

```
uint moreBinData = 0b_1111_0000_01011010_11001100_00001111;
```

在此示例中，`_` 分隔符用于标记字节边界（32位等于4个字节）。你可以在二进制常量中的任何位置使用 `_` 分隔符（不仅限于字节边界）；C# 编译器会忽略它，它仅用于帮助提高代码的可读性。

如果你觉得二进制字符串有点冗长，可以选择使用带 `0x` 前缀的十六进制（基数16）表示法来指定值。以下两条语句将前一个示例中显示的相同值赋给另一对变量。同样，你可以使用 `_` 字符作为分隔符，使值更易于阅读：

```
uint hexData = 0x0F;
uint moreHexData = 0xF0_5A_CC_0F;
```

## 显示二进制值

如果你需要显示整数的二进制表示，可以使用 Convert.ToString 方法。Convert.ToString 是一个重载丰富的方法，可以生成不同类型中所持一系列数据值的字符串表示。如果你正在转换整数数据，还可以指定数值基数（2、8、10或16），该方法将使用类似于你在前面几章中看到的一些练习的算法将整数转换为该基数。以下示例打印 moreHexData 变量的二进制值：

```
uint moreHexData = 0xF0_5A_CC_0F;
Console.WriteLine($"{Convert.ToString(moreHexData, 2)}");
// displays 11110000010110101100110000001111
```

## 操作二进制值

C# 提供了一组运算符，你可以使用它们来访问和操作 uint 中的各个位。这些运算符如下：

- NOT (~) 运算符 这是一个一元运算符，执行按位取补。例如，如果将 ~ 运算符应用于8位值 0b0_11001100（十进制204），你将得到结果 0b0_00110011（十进制51）。原始值中的所有1都变为0，所有0都变为1。

> 注意 此处显示的示例仅用于说明，且仅精确到8位。在 C# 中，int 类型为32位，因此如果你在 C# 应用程序中尝试这些示例中的任何一个，你将得到一个32位结果，它可能与此列表中显示的不同。例如，在32位中，204 是 0b0_00000000_00000000_00000000_11001100，因此在 C# 中，~204 是 0b_11111111_11111111_11111111_00110011（这实际上是 C# 中 –205 的 int 表示）。

- 左移 (<<) 运算符 这是一个二元运算符，执行左移。8位表达式 204 << 2 返回值48。（在二进制中，十进制204是 0b0_11001100，将其向左移动两位会产生 0b0_00110000，即十进制48。）最左边的位被丢弃，并从右侧引入0。有一个相应的右移运算符 (>>)。

- OR (|) 运算符 这是一个二元运算符，执行按位或操作，返回一个值，在任一操作数中有1的每个位置都包含1。例如，8位表达式 204 | 24 的值为220（204 是 0b0_11001100，24 是 0b0_00011000，220 是 0b0_11011100）。

- AND (&) 运算符 该运算符执行按位与操作。AND 与按位或运算符类似，但它返回一个值，在两个操作数都有1的每个位置都包含1。因此，8位表达式 204 & 24 是 8（204 是 0b0_11001100，24 是 0b0_00011000，8 是 0b0_00001000）。

- XOR (^) 运算符 该运算符执行按位异或操作，在一个操作数中有1而另一个没有1的每个位返回1。（两个1产生0；这是运算符的“异或”部分。）因此，8位表达式 204 ^ 24 是 212（`0b0_11001100 ^ 0b0_00011000 is 0b0_11010100`）。

你可以一起使用这些运算符来确定 `int` 中各个位的值。例如，以下表达式使用左移 (`<<`) 和按位 `AND` (`&`) 运算符来确定名为 `bits` 的字节变量中从右数第六位是设置为0还是1：

```
(bits & (1 << 5)) == 0
```

> 注意 按位运算符从右到左计算位的位置，且位从0开始编号。因此，位0是最右边的位，位置5的位是从右数第六位。

假设 `bits` 变量包含十进制值42。在二进制中，这是 `0b0_00101010`。十进制值1在二进制中是 `0b0_00000001`，表达式 `1 << 5` 的值为 `0b0_00100000`；第六位是1。在二进制中，表达式 `bits & (1 << 5)` 是 `0b0_00101010 & 0b0_00100000`，该表达式的值为 `0b0_00100000`，它是非零的。如果变量 `bits` 包含值65，即 `0b0_01000001`，则该表达式的值为 `0b0_00100000 & 0b0_00100000`，结果为 `0b0_00000000`，即0。

这是一个相当复杂的示例，但与以下表达式相比微不足道，该表达式使用复合赋值运算符 `&=` 将位置6的位设置为0：

```
bits &= ~(1 << 5)
```

同样，如果你想将位置6的位设置为1，可以使用按位 `OR` (`|`) 运算符。

以下复杂表达式基于复合赋值运算符 `|=`：

```
bits |= (1 << 5)
```

这些示例的问题是，虽然它们有效，但极难理解。它们很复杂，而且解决方案非常底层：它未能为所解决的问题创建抽象，因此维护执行此类操作的代码非常困难。

## 使用索引器解决相同问题

让我们暂时从前面的底层解决方案中抽身，回顾一下问题是什么：你希望将 `int` 不作为 `int` 使用，而是作为位数组使用。因此，解决此问题的最佳方法是将 `int` 当作位数组来使用。例如，要访问并向 `bits` 变量中从右数的任意六个位置之一写入二进制值，请使用如下表达式（请记住数组从索引0开始）：

```
bits[5];
```



而且，要将从右边数第四位的位设置为 true，你希望能够这样写：

```
bits[3] = true; // currently invalid code
```

> 注意 对于资深 C 开发人员来说，布尔值 true 与二进制值 1 同义，布尔值 false 与二进制值 0 同义。因此，在 C 中，表达式 bits[3] = true 的意思是“将 bits 变量中从右边数第四位的位设置为 1。”

不幸的是，你不能在 int 上使用方括号表示法；它只能用于数组或表现得像数组的类型。因此，解决此问题的方法是创建一个新类型，该类型的行为、感觉和用法都像 bool 变量的数组，但其内部是使用 int 实现的。你可以通过定义索引器来实现这一目标。

我们将此新类型命名为 IntBits。IntBits 将包含一个 int 值（在其构造函数中初始化），但其理念是你将把 IntBits 用作 bool 变量的数组。

> 提示 IntBits 类型小巧轻量，因此将其创建为结构而非类更为合适。

```
struct IntBits
{
    private int bits;

    // Simple constructor, implemented as an expression-bodied method
    public IntBits(int initialBitValue) => bits = initialBitValue;

    // indexer to be written here
}
```

要定义索引器，你需要使用一种介于属性和数组之间的表示法。你使用 this 关键字引入索引器，指定索引器返回的值的类型，并在方括号中指定用作索引器索引的值的类型。IntBits 结构的索引器使用整数作为其索引类型，并返回布尔值。它看起来像这样：

```
struct IntBits
{
    ...
    public bool this [ int index ]
    {
        get => (bits & (1 << index)) != 0;

        set
        {
            if (value) // turn the bit on if value is true; otherwise, turn it off
                bits |= (1 << index);
            else
                bits &= ~(1 << index);
        }
    }
}
```

请注意以下几点：

- 索引器不是方法。它没有包含参数的圆括号，但有用于指定索引的方括号。此索引用于指定正在访问的元素。
- 所有索引器都使用 this 关键字。类或结构最多可定义一个索引器（尽管你可以对其进行重载并拥有多个实现），并且它始终命名为 this。
- 索引器包含 get 和 set 访问器，就像属性一样。在此示例中，get 和 set 访问器包含之前讨论过的复杂位运算表达式。
- 索引器声明中指定的索引会在调用索引器时用指定的索引值填充。get 和 set 访问器方法可以读取此参数，以确定应访问哪个元素。

> **注意** 你应该在索引器中对索引值进行范围检查，以防止在索引器代码中发生任何意外异常。

为该结构提供一种显示数据的方法也是一种良好做法。你可以通过重写 ToString 方法并将结构中持有的值转换为包含其二进制表示的字符串来实现此目的，如下所示：

```
struct IntBits
{
    ...
    public override string ToString()
    {
        return Convert.ToString(bits, 2);
    }
}
```

创建索引器后，你可以使用 IntBits 类型的变量来代替 int，并应用方括号表示法，如下一个示例所示：

```
int adapted = 0b_01111010;
IntBits bits = new IntBits(adapted);
bool peek = bits[6]; // retrieve bool at index 6; peek should be true (1)
bits[0] = true; // set the bit at index 0 to true (1)
bits[3] = false; // set the bit at index 3 to false (0)
Console.WriteLine("{0}"); // displays 1101111 (0b0_01111011)
```

这种语法当然更容易理解。它直接而简洁地捕捉了问题的本质。

## 了解索引器访问器

当你读取索引器时，编译器会自动将你的类数组代码转换为对该索引器的 get 访问器的调用。请考虑以下示例：

```
bool peek = bits[6];
```

此语句将转换为对 bits 的 get 访问器的调用，并且索引参数设置为 6。

同样，如果你向索引器写入值，编译器会自动将你的类数组代码转换为对该索引器的 set 访问器的调用，并将索引参数设置为方括号中括起的值，如下所示：

```
bits[3] = true;
```

此语句将转换为对 bits 的 set 访问器的调用，其中 index 为 3。与普通属性一样，你写入索引器的数据（在此例中为 true）通过使用 value 关键字在 set 访问器内部可用。value 的类型与索引器本身的类型相同（在此例中为 bool）。

还可以在组合读/写上下文中使用索引器。在这种情况下，get 和 set 访问器都会被使用。请看以下语句，它使用 XOR 运算符 (^) 来反转 bits 变量中索引 6 处的位的值：

```
bits[6] ^= true;
```

此代码会自动转换为以下内容：

```
bits[6] = bits[6] ^ true;
```

此代码之所以有效，是因为索引器同时声明了 get 和 set 访问器。

> 注意 你可以声明仅包含 get 访问器（只读索引器）或仅包含 set 访问器（只写索引器）的索引器。

## 比较索引器和数组

使用索引器时，语法刻意非常类似数组。但是，索引器和数组之间存在一些重要区别：

- 索引器可以使用非数字下标，例如字符串（如下一个示例所示），而数组只能使用整数下标。
  ```
  public int this [ string name ] { ... } // OK
  ```

- 索引器可以重载（就像方法一样），而数组不能。
  ```
  public Name this [ PhoneNumber number ] { ... }
  public PhoneNumber this [ string name ] { ... }
  ```

- 索引器不能用作 ref 或 out 参数，而数组元素可以。
  ```
  IntBits bits; // bits contains an indexer
  Method(ref bits[1]); // compile-time error
  ```

## 属性、数组和索引器

属性可以返回数组，但请记住，数组是引用类型，因此将数组作为属性公开可能会导致意外覆盖大量数据。请看以下公开了名为 Data 的数组属性的结构：

```
struct Wrapper
{
    private int[] data;
    ...
    public int[] Data
    {
        get => this.data;
        set => this.data = value;
    }
}
```

现在请考虑使用此属性的以下代码：

```
Wrapper wrap = new Wrapper();
...
int[] myData = wrap.Data;
myData[0]++;
myData[1]++;
```

这一序列看起来相当无害。但是，因为数组是引用类型，变量 myData 引用与 Wrapper 结构中的私有 data 变量相同的对象。你对 myData 中元素所做的任何更改都会作用于 data 数组；表达式 myData[0]++ 的效果与 data[0]++ 完全相同。

如果这不是你的意图，你应该在 Data 属性的 get 和 set 访问器中使用 Clone 方法来返回 data 数组的副本，或对要设置的值进行副本，如下面的代码所示。（第 8 章“了解值和引用”讨论了用于复制数组的 Clone 方法。）请注意，Clone 方法返回一个对象，你必须将其强制转换为整数数组。

```
struct Wrapper
{
    private int[] data;
    ...
    public int[] Data
    {
        get { return this.data.Clone() as int[]; }
        set { this.data = value.Clone() as int[]; }
    }
}
```

这种方法在内存使用方面可能会变得非常混乱且代价高昂。索引器为这个问题提供了一个自然的解决方案。也就是说，不要将整个数组作为属性公开，而只是通过索引器使其各个元素可用：

```
struct Wrapper
{
    private int[] data;
    ...
    public int this [int i]
    {
        get => this.data[i];
        set => this.data[i] = value;
    }
}
```

以下代码以与先前显示的属性类似的方式使用索引器：

```
Wrapper wrap = new Wrapper();
...
int[] myData = new int[2];
myData[0] = wrap[0];
myData[1] = wrap[1];
myData[0]++;
myData[1]++;
```

这次，递增 myData 数组中的值不会影响 Wrapper 对象中的原始数组。如果你确实想要修改 Wrapper 对象中的数据，必须编写诸如以下的语句：

```
wrap[0]++;
```

这要清晰且安全得多！

## 接口中的索引器

你可以在接口中声明索引器。为此，请指定 get 关键字、set 关键字或两者，但将 get 或 set 访问器的主体替换为分号。任何实现该接口的类或结构都必须实现接口中声明的索引器访问器，如下所示：

```
interface IRawInt
{
    bool this [ int index ] { get; set; }
}

struct RawInt : IRawInt
{
    ...
    public bool this [ int index ]
    {



```csharp
get { ... }
set { ... }
}
... 
}
```

如果在类中实现 `indexer`，可以将索引器实现声明为 virtual。这允许进一步派生的类重写 get 和 set 访问器，如下所示：

```csharp
class RawInt : IRawInt
{
    ...
    public virtual bool this[int index]
    {
        get { ... }
        set { ... }
    }
    ...
}
```

你也可以选择使用第 13 章“创建接口和定义抽象类”中介绍的显式接口实现语法来实现索引器。索引器的显式实现是非公共且非 virtual 的（因此无法被重写），如本示例所示：

```csharp
struct RawInt : IRawInt
{
    ...
    bool IRawInt.this[int index]
    {
        get { ... }
        set { ... }
    }
    ...
}
```

## 在 Windows 应用程序中使用索引器

在以下练习中，你将检查一个简单的电话簿应用程序并完成其实现。你将在 PhoneBook 类中编写两个索引器：一个接受 Name 参数并返回 PhoneNumber 对象，另一个接受 PhoneNumber 参数并返回 Name 对象。（Name 和 PhoneNumber 结构体已编写完成。）你还需要在程序的正确位置调用这些索引器。

## 熟悉应用程序

- 1. 启动 Microsoft Visual Studio 2022，如果它尚未运行。

- 2. 打开 Indexers 解决方案，它位于你文档文件夹中的 \Microsoft Press\VCSBS\Chapter 16\ Indexers 文件夹中。

使用此图形应用程序，用户可以搜索联系人的电话号码，也可以查找与给定电话号码匹配的联系人姓名。

- 3. 在“调试”菜单上，选择“开始调试”。

项目生成并运行。将出现一个窗体，显示两个标记为 Name 和 Phone Number 的空框。窗体最初显示两个文本框：一个用于在给定姓名时查找电话号码，另一个用于在给定电话号码时查找姓名。

展开窗体底部的命令栏会显示一个额外的 Add 按钮，该按钮将把姓名/电话号码对添加到应用程序保存的姓名和电话号码列表中。所有按钮（包括命令栏中的 Add 按钮）当前均无操作。应用程序如下所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_433_0.png)

你的任务是完成应用程序，使按钮能够工作。

- 4. 返回 Visual Studio 2022 并停止调试。

- 5. 在代码和文本编辑器窗口中显示 Indexers 项目的 Name.cs 文件。然后检查 Name 结构体。其目的是充当名称容器。

名称作为字符串提供给构造函数。可以使用名为 Text 的只读字符串属性来检索名称。（Equals 和 GetHashCode 方法用于在搜索 Name 值数组时比较 Name 对象。暂时可以忽略它们。）

- 6. 在代码和文本编辑器窗口中显示 PhoneNumber.cs 文件，并检查 PhoneNumber 结构体。它与 Name 结构体类似。

- 7. 在代码和文本编辑器窗口中显示 PhoneBook.cs 文件，并检查 PhoneBook 类。

该类包含两个私有数组：一个名为 names 的 Name 值数组，和一个名为 phoneNumbers 的 PhoneNumber 值数组。PhoneBook 类还包含一个 Add 方法，用于向电话簿添加电话号码和姓名。当用户在窗体上选择 Add 按钮时，将调用此方法。

enlargeIfFull 方法由 Add 调用，以检查当用户添加另一条目时数组是否已满。该方法创建两个新的、更大的数组，将现有数组的内容复制到其中，然后丢弃旧数组。

Add 方法故意保持简单，不检查姓名或电话号码是否已添加到电话簿中。

PhoneBook 类目前不提供用户查找姓名或电话号码的任何功能；你将在下一个练习中添加两个索引器以提供此功能。

## 编写索引器

- 1. 在 PhoneBook.cs 文件中，删除注释 // TODO: write 1st indexer here，并用以下代码中以粗体显示的 PhoneBook 类的公共只读索引器替换它。该索引器应返回 Name 对象，并以 PhoneNumber 项作为其索引。将 get 访问器的主体留空。

索引器应如下所示：

```csharp
sealed class PhoneBook
{
    ...
    public Name this[PhoneNumber number]
    {
        get
        {
        }
    }
    ...
}
```

- 2. 按照以下代码中以粗体显示的内容实现 get 访问器：

```csharp
sealed class PhoneBook
{
    ...
    public Name this[PhoneNumber number]
    {
        get
        {
            int i = Array.IndexOf(this.phoneNumbers, number);
            if (i != -1)
            {
                return this.names[i];
            }
            else
            {
                return new Name();
            }
        }
    }
    ...
}
```

访问器的目的是查找与指定电话号码匹配的名称。为此，你需要调用 Array 类的静态 IndexOf 方法。IndexOf 方法搜索数组并返回数组中与指定值匹配的第一个项的索引。传递给 IndexOf 的第一个参数是要搜索的数组 (phoneNumbers)。传递给 IndexOf 的第二个参数是要搜索的项。如果找到元素，IndexOf 返回元素的整数索引；否则，返回 -1。如果索引器找到电话号码，则应返回相应的名称；否则，应返回一个空 Name 值。（请注意，Name 是结构体，因此默认构造函数将其私有 Name 字段设置为 null）

- 3. 删除注释 // TODO: write 2nd indexer here，并用以下代码中以粗体显示的 PhoneBook 类的第二个公共只读索引器替换它，该索引器返回 PhoneNumber 并接受单个 Name 参数。以与第一个索引器相同的方式实现此索引器，如以下代码中以粗体显示。（再次注意，PhoneNumber 是结构体，因此始终具有默认构造函数。）第二个索引器应如下所示：

```csharp
sealed class PhoneBook
{
    ...
    public PhoneNumber this[Name name]
    {
        get
        {
            int i = Array.IndexOf(this.names, name);
            if (i == -1)
            {
                return this.phoneNumbers[i];
            }
            else
            {
                return new PhoneNumber();
            }
        }
    }
    ...
}
```

请注意，这些重载索引器可以共存，因为它们索引的值类型不同，这意味着它们的签名不同。如果将 Name 和 PhoneNumber 结构体替换为简单字符串（它们封装的内容），则重载将具有相同的签名，类将无法编译。

- 4. 在“生成”菜单上，选择“生成解决方案”，更正任何语法错误，然后在必要时重新生成解决方案。

## 调用索引器

- 1. 在代码和文本编辑器窗口中显示 MainPage.xaml.cs 文件，然后找到 findByNameClick 方法。

当选择“按姓名查找”按钮时，将调用此方法。此方法当前为空。

- 2. 将 // TODO: 注释替换为以下示例中以粗体显示的代码：

```csharp
private void findByNameClick(object sender, RoutedEventArgs e)
{
    string text = Name.Text;
    if (!String.IsNullOrEmpty(text))
    {
        Name personsName = new Name(text);
        PhoneNumber personsPhoneNumber = this.phoneBook[personsName];
        phoneNumber.Text =
            String.IsNullOrEmpty(personsPhoneNumber.Text) ?
            "Not Found" : personsPhoneNumber.Text;
    }
}
```

此代码执行以下任务：

- 它从窗体的姓名框中读取 Text 属性的值。这是一个字符串，包含用户键入的联系人姓名。
- 如果字符串不为空，代码将使用索引器在 PhoneBook 对象中搜索与该名称对应的电话号码。（请注意，MainPage 类包含名为 phoneBook 的私有 PhoneBook 字段。）它从字符串构造一个 Name 对象，并将其作为参数传递给 PhoneBook 索引器。
- 如果索引器返回的 PhoneNumber 结构体的 Text 属性不为 null 或空，代码将此属性的值写入窗体上的 phoneNumber 框；否则，显示文本 Not Found。

除了访问索引器的语句外，此代码中还有两个值得注意的地方：

- 使用静态 String 方法 IsNullOrEmpty 来确定字符串是否为空或包含 null 值。这是测试字符串是否包含值的首选方法。如果字符串包含 null 值或为空字符串，则返回 true；否则，返回 false。
- ? 运算符由用于填充窗体上 PhoneNumber 框的 Text 属性的语句使用。请记住，此运算符对表达式充当内联 if...else 语句。在前面的代码中，如果表达式 String.IsNullOrEmpty(personsPhoneNumber.Text) 为 true，则表示在电话簿中未找到匹配项，窗体上将显示文本 Not Found；否则，将显示 personsPhoneNumber 变量的 Text 属性中保存的值。

- 3. 在 MainPage.xaml.cs 文件中找到 findByPhoneNumberClick 方法。它位于 findByNameClick 方法之后。

当选择“按电话号码查找”按钮时，将调用 findByPhoneNumberClick 方法。此方法当前为空，仅包含一个 // TODO: 注释。





4. 要实现 findByPhoneNumberClick，请输入以下粗体显示的代码：

```
private void findByPhoneNumberClick(object sender, RoutedEventArgs e)
{
    string text = phoneNumber.Text;
    if (!String.IsNullOrEmpty(text))
    {
        PhoneNumber personsPhoneNumber = new PhoneNumber(text);
        Name personsName = this.phoneBook[personsPhoneNumber];
        name.Text = String.IsNullOrEmpty(personsName.Name.Text) ?
            "Not Found" : personsName.Name.Text;
    }
}
```

此代码执行以下任务：

- 它从窗体上的 phoneNumber 框读取 Text 属性的值。这是一个包含用户键入的电话号码的字符串。
- 如果字符串不为空，它将使用索引器在 PhoneBook 对象中搜索与该电话号码对应的名称。
- 它将索引器返回的 Name 结构的 Text 属性写入窗体上的 name 框。

5. 在“生成”菜单上，选择“生成解决方案”，然后更正出现的任何错误。

## 测试应用程序

1. 在“调试”菜单上，选择“开始调试”。

2. 在相应的框中键入您的姓名和电话号码，然后展开命令栏并选择“添加”。（您可以通过选择省略号来展开命令栏。）

当您选择“添加”按钮时，Add 方法会将信息存储在电话簿中并清空框，以便它们准备好执行搜索。

3. 使用一些不同的姓名和电话号码重复步骤 2 几次，以便电话簿包含一系列条目。请注意，应用程序不会检查您输入的姓名和电话号码，您可以多次输入相同的姓名和电话号码。出于此演示的目的，为避免混淆，请确保提供不同的姓名和电话号码。

4. 将步骤 3 中使用的姓名键入“姓名”框，然后选择“按姓名查找”。

您在步骤 3 中输入的姓名的联系人所添加的电话号码将从电话簿中检索并显示在“电话号码”框中。

5. 在“电话号码”框中键入不同联系人的电话号码，然后选择“按电话号码查找”。

联系人姓名将从电话簿中检索并显示在“姓名”框中。

6. 将您未在电话簿中输入的姓名键入“姓名”框，然后选择“按姓名查找”。

这次，“电话号码”框将显示消息“未找到”。

7. 关闭窗体并返回到 Visual Studio 2022。

## 摘要

在本章中，您了解了如何使用索引器为类中的数据提供类似数组的访问。您学习了如何创建可以获取索引并通过 get 访问器定义的逻辑返回相应值的索引器，并了解了如何使用带有索引的 set 访问器在索引器中填充值。

- 如果要继续下一章，请保持 Visual Studio 2022 运行并转到第 17 章，“泛型简介”。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到保存对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行此操作 |
|---|---|
| 使用二进制或十六进制表示法指定整数值 | 使用 0b（用于二进制值）或 0x（用于十六进制值）前缀。为二进制值包含分隔符以便于阅读。例如：`int moreData = 0b_0000_1111_0000_0010_0101_1010_1100_0011; uint moreData = 0x0_F0_5A_CC_CF;` |
| 以其二进制或十六进制表示形式显示整数值 | 使用 Convert.ToString 方法，并将 2（用于二进制）或 16（用于十六进制）指定为数字基数。例如：`uint moreHexData = 0xF0_5A_CC_CF; Console.WriteLine($"Convert.ToString(moreHexData, 2)"); // displays 111100000101101011001100001111` |
| 为类或结构创建索引器 | 声明索引器的类型，后跟关键字 this，然后是方括号中的索引器参数。索引器的主体可以包含 get 和/或 set 访问器。例如：`struct RawInt { ... public bool this [ int index ] { get { ... } set { ... } } ... }` |
| 在接口中定义索引器 | 使用 get 和/或 set 关键字定义索引器。例如：`interface IRawInt { bool this [ int index ] { get; set; } }` |
| 在类或结构中实现接口索引器 | 在实现接口的类或结构中，定义索引器并实现访问器。例如：<br>`struct RawInt : IRawInt`<br>`{`<br>`    ...`<br>`    public bool this [ int index ]`<br>`    {`<br>`        get { ... }`<br>`        set { ... }`<br>`    }`<br>`    ... }` |
| 在类或结构中使用显式接口实现实现由接口定义的索引器 | 在实现接口的类或结构中，指定接口但不指定索引器可访问性。例如：<br>`struct RawInt : IRawInt`<br>`{`<br>`    ...`<br>`    bool IRawInt.this [ int index ]`<br>`    {`<br>`        get { ... }`<br>`        set { ... }`<br>`    }`<br>`    ... }` |

## 泛型简介

完成本章后，您将能够：

- 解释泛型的目的。
- 使用泛型定义类型安全的类，并根据指定为类型参数的类型创建泛型类的实例。
- 定义实现与其操作的数据类型无关的算法的泛型方法。
- 创建并实现泛型接口。

第 8 章，“了解值和引用”，向您展示了如何使用 object 类型引用任何类的实例。您可以使用 object 类型存储任何类型的值，并且在需要将任何类型的值传递给方法时，可以使用 object 类型定义参数。方法还可以通过将 object 指定为返回类型来返回任何类型的值。虽然此做法非常灵活，但它让程序员负责记住实际使用的是什么类型的数据。如果程序员犯错，这可能导致运行时错误。在本章中，您将了解泛型，这是一项旨在帮助您防止此类错误的功能。

## 问题：object 类型的问题

要了解泛型，值得详细查看它们旨在解决的问题。

假设您需要建模先进先出结构（例如队列）。您可以创建如下类：

```
class Queue
{
    private const int DEFAULTQUEUESIZE = 100;
    private int[] data;
    private int head = 0, tail = 0;
    private int numElements = 0;

    public Queue()
    {
        this.data = new int[DEFAULTQUEUESIZE];
    }

    public Queue(int size)
    {
        if (size > 0)
        {
            this.data = new int[size];
        }
        else
        {
            throw new ArgumentOutOfRangeException("size", "Must be greater than zero");
        }
    }

    public void Enqueue(int item)
    {
        if (this.numElements == this.data.Length)
        {
            throw new Exception("Queue full");
        }
        this.data[this.head] = item;
        this.head++;
        this.head %= this.data.Length;
        this.numElements++;
    }

    public int Dequeue()
    {
        if (this.numElements == 0)
        {
            throw new Exception("Queue empty");
        }
        int queueItem = this.data[this.tail];
        this.tail++;
        this.tail %= this.data.Length;
        this.numElements--;
        return queueItem;
    }
}
```

此类使用数组为保存数据提供循环缓冲区。此数组的大小由构造函数指定。应用程序使用 Enqueue 方法将项添加到队列，并使用 Dequeue 方法从队列中提取项。私有 head 和 tail 字段跟踪向数组中插入项的位置以及从数组中检索项的位置。numElements 字段指示数组中有多少项。Enqueue 和 Dequeue 方法使用这些字段来确定存储或检索项的位置，并执行一些基本的错误检查。

应用程序可以创建 Queue 对象并调用这些方法，如以下代码示例所示。请注意，出队项的顺序与入队项的顺序相同：

```
Queue queue = new Queue(); // Create a new Queue
queue.Enqueue(100);
queue.Enqueue(-25);
queue.Enqueue(33);
Console.WriteLine($"{queue.Dequeue()}"); // Displays 100
Console.WriteLine($"{queue.Dequeue()}"); // Displays -25
Console.WriteLine($"{queue.Dequeue()}"); // Displays 33
```





现在，Queue 类对 int 队列工作良好，但如果你想创建字符串、浮点数，甚至更复杂类型（如 Circle（参见第 7 章“创建和管理类和对象”）、Horse 或 Whale（参见第 12 章“使用继承”））的队列，该怎么办？问题是，Queue 类的实现方式将其限制为 int 类型的项，如果你尝试将 Horse 对象入队，将会出现编译时错误。

```
Queue queue = new Queue();
Horse myhorse = new Horse();
queue.Enqueue(myhorse); // Compile-time error: Cannot convert from Horse to int
```

绕过此限制的一种方法是指定 Queue 类中的数组包含 object 类型的项，更新构造函数，并修改 Enqueue 和 Dequeue 方法以接受 object 参数并返回 object，如下所示：

```
class Queue
{
    ...
    private object[] data;
    ...
    public Queue()
    {
        this.data = new object[DEFAULTQUEUESIZE];
    }

    public Queue(int size)
    {
        ...
        this.data = new object[size];
        ...
    }

    public void Enqueue(object item)
    {
        ...
    }

    public object Dequeue()
    {
        ...
        object queueItem = this.data[this.tail];
        ...
        return queueItem;
    }
}
```

请记住，可以使用 object 类型来引用任何类型的值或变量。所有引用类型都会自动继承（直接或间接）来自 Microsoft .NET 的 System.Object 类（在 C# 中，object 是 System.Object 的别名）。现在，由于 Enqueue 和 Dequeue 方法操作对象，你可以对 Circle 对象、Horse 对象、Whale 对象或本书中你见过的任何其他类的对象队列进行操作。但是，必须将 Dequeue 方法返回的值强制转换为适当的类型，因为编译器不会自动执行从 object 类型的转换。

```
Queue queue = new Queue();
Horse myHorse = new Horse();
queue.Enqueue(myHorse); // Now legal - Horse is an object
...
Horse dequeuedHorse = (Horse)queue.Dequeue(); // Need to cast object back to a Horse
```

如果不强制转换返回的值，你会得到编译器错误 Cannot implicitly convert type 'object' to 'Horse.'。

执行显式强制转换的这一要求在很大程度上削弱了 object 类型提供的灵活性。此外，很容易编写如下代码：

```
Queue queue = new Queue();
Horse myHorse = new Horse();
queue.Enqueue(myHorse);
Circle myCircle = (Circle)queue.Dequeue(); // runtime error
```

虽然这段代码可以编译，但它无效，并在运行时抛出 System.InvalidCastException 异常。错误的原因是，在出队时尝试将对 horse 对象的引用存储在 Circle 变量中，而这两种类型不兼容。此错误直到运行时才会被发现，因为编译器没有足够的信息在编译时执行此检查。被出队对象的实际类型只有在代码运行时才会显现出来。

使用 object 方法创建泛化类和方法的另一个缺点是，如果运行时需要将对象转换为值类型再转换回来，可能会消耗额外的内存和处理器时间。请考虑以下操作 int 值队列的代码片段：

```
Queue queue = new Queue();
int myInt = 99;
queue.Enqueue(myInt); // box the int to an object
...
myInt = (int)queue.Dequeue(); // unbox the object to an int
```

Queue 数据类型期望其持有的项为对象，而 object 是引用类型。入队值类型（例如 int）需要将其装箱以转换为引用类型。同样，出队到 int 需要将项拆箱以将其转换回值类型。（有关详细信息，请参见第 8 章中的“装箱”和“拆箱”部分）。虽然装箱和拆箱是透明发生的，但它们会增加性能开销，因为涉及动态内存分配。每个项的开销很小，但当程序创建大量值类型的队列时，开销会累积。

## 泛型解决方案

C# 提供泛型，以消除对强制转换的需求、提高类型安全性、减少所需的装箱量，并使创建泛化类和方法更加容易。泛型类和方法接受类型参数，用于指定其操作的对象类型。在 C# 中，通过在尖括号中提供类型参数来指示类是泛型的，如下所示：

```
class Queue<T>
{
 ...
}
```

此示例中的 T 在编译时充当实际类型的占位符。当你编写代码来实例化泛型 Queue 类时，你提供应替换为 T 的类型（Circle、Horse、int 等等）。当你在类中定义字段和方法时，使用相同的占位符来指示这些项的类型，如下所示：

```
class Queue<T>
{
 ...
 private T[] data; // array is of type 'T' where 'T' is the type parameter
 ...
 public Queue()
 {
 this.data = new T[DEFAULTQUEUESIZE]; // use 'T' as the data type
 }
 public Queue(int size)
 {
 ...
 this.data = new T[size];
 ...
 }
 public void Enqueue(T item) // use 'T' as the type of the method parameter
 {
 ...
 }
 public T Dequeue() // use 'T' as the type of the return value
 {
 ...
 T queueItem = this.data[this.tail]; // the data in the array is of type 'T'
 ...
 return queueItem;
 }
}
```

类型参数 T 可以是任何合法的 C# 标识符，尽管通常使用单个字符 T。它会被你创建 Queue 对象时指定的类型替换。以下示例创建一个 int 队列和一个 Horse 队列。

```
Queue<int> intQueue = new Queue<int>();
Queue<Horse> horseQueue = new Queue<Horse>();
```

此外，编译器现在有足够的信息在生成应用程序时执行严格的类型检查。调用 Dequeue 方法时，不再需要对数据进行强制转换，编译器可以尽早捕获任何类型不匹配错误：

```
intQueue.Enqueue(99);
int myInt = intQueue.Dequeue(); // no casting necessary
Horse myHorse = intQueue.Dequeue(); // compiler error: cannot implicitly convert type 'int'
to 'Horse'
```

你应该注意，这种将 T 替换为指定类型的过程并非简单的文本替换机制。相反，编译器执行完整的语义替换，以便你可以为 T 指定任何有效类型。以下是更多示例：

```
struct Person
{
    ...
}
...
Queue<int> intQueue = new Queue<int>();
Queue<Person> personQueue = new Queue<Person>();
```

第一个示例创建一个整数队列，而第二个示例创建一个 Person 值队列。编译器还为每个队列生成 Enqueue 和 Dequeue 方法的版本。对于 intQueue 队列，这些方法如下所示：

```
public void Enqueue(int item);
public int Dequeue();
```

对于 personQueue 队列，这些方法如下所示：

```
public void Enqueue(Person item);
public Person Dequeue();
```

将这些定义与前一节中所示的基于 object 的 Queue 类版本进行对比。在从泛型类派生的方法中，传递给 Enqueue 的 item 参数作为不需要装箱的值类型传递。同样，Dequeue 返回的值也是不需要拆箱的值类型。为其他两个队列生成类似的一组方法。

> 注 .NET 类库中的 System.Collections.Generic 命名空间提供了一个与刚才描述的类运行方式类似的 Queue 类实现。该命名空间还包含几个其他集合类。这些内容将在第 18 章“使用集合”中详细介绍。

类型参数不必是简单的类或值类型。例如，你可以创建一个整数队列的队列（如果你确实需要的话），如下所示：

```
Queue<Queue<int>> queueQueue = new Queue<Queue<int>>();
```

泛型类可以有多个类型参数。例如，.NET 类库中 System.Collections.Generic 命名空间定义的泛型 Dictionary 类期望两个类型参数：一种用于键，另一种用于值。（此类将在第 18 章中详细介绍。）





注意 你也可以使用与泛型类相同的类型参数语法来定义泛型结构和接口。

## 泛型与泛化类

使用类型参数的泛型类与设计用于接受可转换为不同类型的参数的 *泛化类* 不同。例如，前面所示的基于对象的 Queue 类版本是一个泛化类。该类只有一种实现，其方法采用 object 参数并返回 object 类型。你可以将此类与 int、string 以及许多其他类型一起使用，但在每种情况下，你使用的都是同一个类的实例，并且必须将所用的数据转换为 object 类型并从中转换回来。

将此与 Queue<T> 类进行比较。每次使用带有类型参数的此类（例如 Queue<int> 或 Queue<horse>）时，都会导致编译器生成一个全新的类，该类碰巧具有由泛型类定义的功能。这意味着 Queue<int> 与 Queue<horse> 是完全不同的类型，但它们碰巧具有相同的行为。

你可以将泛型类视为定义模板的类，编译器随后按需使用该模板生成新的类型特定类。泛型类的类型特定版本（Queue<int>、Queue<horse> 等）称为 *构造类型*，你应将它们视为截然不同的类型（尽管它们具有一组相似的方法和属性）。

## 泛型与约束

偶尔，你会希望确保泛型类使用的类型参数标识的类型提供某些方法。例如，如果你正在定义 PrintableCollection 类，可能希望确保存储在该类中的所有对象都具有 Print 方法。你可以使用 *约束* 来指定此条件。

通过使用约束，你可以将泛型类的类型参数限制为实现特定接口集并因此提供这些接口定义的方法的类型。例如，如果 IPrintable 接口定义了 Print 方法，则可以这样创建 PrintableCollection 类：

```
public class PrintableCollection<T> where T : IPrintable
```

使用类型参数生成此类时，编译器会检查用于 T 的类型是否实际实现了 IPrintable 接口；如果没有，则会停止并报告编译错误。

你还可以使用 struct 约束强制类型参数为结构值类型而不是类：

```
public class StructCollection<T> where T : struct
```

class 约束类似，只不过它确保类型参数为引用类型（类）。

### 创建泛型类

.NET 类库的 System.Collections.Generic 命名空间包含一些可直接使用的泛型类。你也可以定义自己的泛型类，这正是本节将要做的。在这样做之前，让我们先介绍一些背景理论。

### 二叉树理论

在接下来的练习中，你将定义并使用表示二叉树的类。二叉树是一种数据结构，可用于各种操作，包括非常快速地对数据进行排序和搜索。

> 注意 关于二叉树的细节已有大量著作，但本书的目的并非详细介绍此主题。相反，你将只了解相关事实。如果有兴趣了解更多，请参阅 Donald E. Knuth 编著的《计算机程序设计艺术》第 3 卷：排序与搜索，第 2 版（Addison-Wesley Professional，1998）。尽管年代久远，但这仍是排序和搜索算法领域公认的开创性著作。

二叉树是一种递归（自引用）数据结构，可以为空，也可以包含三个元素：一个数据项（通常称为节点）和两个子树（它们本身也是二叉树）。这两个子树通常分别称为左子树和右子树，因为它们通常分别位于节点的左侧和右侧。每个左子树或右子树要么为空，要么包含一个节点和其他子树。从理论上讲，整个结构可以无限延续。下图显示了一个小型二叉树的结构：

![](img/9e8943a8ec32fe260d556824a524bdf0_447_0.png)

二叉树的真正威力在用于对数据进行排序时才显而易见。如果你从同一类型的无序对象序列开始，可以构建一个有序二叉树，然后遍历树以按顺序访问每个节点。将项目 I 插入有序二叉树 B 的算法如下：

```
If the tree, B, is empty
Then
Construct a new tree B with the new item I as the node, and empty left and right subtrees
Else
Examine the value of the current node, N, of the tree, B
If the value of N is greater than that of the new item, I
Then
If the left subtree of B is empty
Then
Construct a new left subtree of B with the item I as the node, and empty left and right subtrees
Else
Insert I into the left subtree of B
End If
Else If
If the right subtree of B is empty
Then
Construct a new right subtree of B with the item I as the node, and empty left and right subtrees
Else
Insert I into the right subtree of B
End If
End If
End If
```

请注意，此算法是递归的，它会根据项目值与树中当前节点的比较结果，调用自身将项目插入左子树或右子树。

> 注意：_大于_ 表达式的定义取决于项目和节点中的数据类型。对于数值数据，大于可以是简单的算术比较；对于文本数据，它可以是字符串比较。但是，你必须为其他形式的数据提供自己的值比较方式。当你在下一节中实现二叉树时，将了解更多相关内容。

如果你从空二叉树和无序对象序列开始，可以遍历无序序列，使用此算法将每个对象插入二叉树，从而得到一棵有序树。下图显示了从一组五个整数构建树的步骤。

| 步骤 | 内容 |
| :--- | :--- |
| 1 | 数据：1, 5, -2, 1, 6 树：（空） |
| 2 | 数据：5, -2, 1, 6 |
| 3 | 数据：-2, 1, 6 |
| 4 | 数据：1, 6 |
| 5 | 数据：6 |
| 6 | 数据： |

构建有序二叉树后，可以按顺序访问每个节点并打印找到的值，以显示其内容。实现此任务的算法也是递归的：

```
If the left subtree is not empty
Then
    Display the contents of the left subtree
End If
Display the value of the node
If the right subtree is not empty
Then
    Display the contents of the right subtree
End If
```

下图显示了输出树的步骤。请注意，整数现在按升序显示。

![](img/9e8943a8ec32fe260d556824a524bdf0_450_0.png)

## 使用泛型构建二叉树类

在接下来的练习中，你将使用泛型定义一个能够容纳几乎任何类型数据的二叉树类。唯一的限制是，数据类型必须提供一种在不同实例之间比较值的方法。

你可能会发现二叉树类在许多不同的应用中很有用。因此，你将将其实现为类库，而不是作为独立的应用程序。然后，你可以在其他地方使用此类，而无需复制源代码并重新编译。类库是存储在程序集中的一组已编译的类（以及结构和委托等其他类型）。程序集是通常带有 .dll 后缀的文件。其他项目和应用程序可以通过向程序集添加引用，然后使用 using 指令将其命名空间引入作用域，来使用类库中的项。你将在测试二叉树类时执行此操作。




## System.IComparable 和 System.IComparable<T> 接口

将节点插入二叉树的算法要求你将要插入的节点的值与树中已有的节点进行比较。如果你使用的是数值类型，例如 int，可以使用 <、> 和 == 运算符。但是，如果你使用的是其他类型，例如前面章节中描述的 Mammal 或 Circle，该如何比较对象呢？

如果你需要创建一个类，该类需要能够按照某种自然（或可能不自然）的顺序比较值，则应实现 IComparable 接口。该接口包含一个名为 CompareTo 的方法，该方法接受一个指定要与当前实例进行比较的对象的参数，并返回一个指示比较结果的整数，如下表所示：

| 值 | 含义 |
| --- | --- |
| 小于 0 | 当前实例小于参数的值。 |
| 0 | 当前实例等于参数的值。 |
| 大于 0 | 当前实例大于参数的值。 |

例如，请考虑第 7 章中描述的 Circle 类。让我们在此再次查看它：

```
class Circle
{
    public Circle(int initialRadius)
    {
        radius = initialRadius;
    }

    public double Area()
    {
        return Math.PI * radius * radius;
    }

    private double radius;
}
```

通过实现 System.IComparable 接口并提供 CompareTo 方法，可以使 Circle 类成为“可比较”的。在此示例中，CompareTo 方法根据 Circle 对象的面积进行比较。面积较大的 Circle 被视为大于面积较小的 Circle。

```
class Circle : System.IComparable
{
    ...

    public int CompareTo(object obj)
    {
        Circle cirObj = (Circle)obj; // cast the parameter to its real type
        if (this.Area() == cirObj.Area())
            return 0;
        if (this.Area() > cirObj.Area())
            return 1;
        return -1;
    }
}
```

如果你检查 System.IComparable 接口，会发现其参数定义为 object。但是，这种方法不是类型安全的。要理解原因，请考虑如果尝试将不是 Circle 对象的内容传递给 CompareTo 方法会发生什么。System.IComparable 接口要求使用强制转换来访问 Area 方法。如果参数不是 Circle 而是其他类型的对象，此强制转换将失败。但是，System 命名空间还定义了泛型 IComparable<T> 接口，该接口包含以下方法：

```
int CompareTo(T other);
```

请注意，此方法采用类型参数 (T) 而不是 object，因此比该接口的非泛型版本安全得多。以下代码演示了如何在 Circle 类中实现此接口：

```
class Circle : System.IComparable<Circle>
{
    ...

    public int CompareTo(Circle other)
    {
        if (this.Area() == other.Area())
            return 0;
        if (this.Area() > other.Area())
            return 1;
        return -1;
    }
}
```

CompareTo 方法的参数必须与接口 IComparable<Circle> 中指定的类型匹配。通常，最好实现 System.IComparable<T> 接口，而不是 System.IComparable 接口。你也可以同时实现两者，.NET 中的许多类型都是这样做的。

## 创建 Tree<TItem> 类

- 1. 启动 Microsoft Visual Studio 2022（如果尚未运行）。
- 2. 在“文件”菜单上，指向“新建”，然后选择“项目”。
- 3. 在“创建新项目”对话框中，将“语言”下拉列表框设置为 C#，将“平台”下拉列表框设置为 Windows，将“项目类型”下拉列表框设置为“所有项目类型”。选择“类库”模板，然后选择“下一步”：

![](img/9e8943a8ec32fe260d556824a524bdf0_453_0.png)

- 4. 在“配置新项目”对话框中，在“项目名称”框中键入 BinaryTree。在“位置”框中，指定你的“文档”文件夹中的 \Microsoft Press\VCSBS\Chapter 17。然后选择“下一步”。
- 5. 在“其他信息”对话框中，将框架设置为 .NET 6.0，然后选择“创建”。

使用“类库”模板，可以创建可被不同应用程序重用的程序集。若要在应用程序中使用类库中的类，必须先将包含类库已编译代码的程序集复制到计算机上（如果你不是自己创建的），然后添加对该程序集的引用。

- 6. 在“解决方案资源管理器”中，右键单击 Class1.cs，选择“重命名”，并将文件名更改为 Tree.cs。出现提示时，允许 Visual Studio 同时更改类名和文件名。
- 7. 在“代码和文本编辑器”窗口中，将 Tree 类的定义更改为 Tree<TItem>，如以下代码中加粗所示：

```
public class Tree<TItem>
{
}
```

- 8. 在“代码和文本编辑器”窗口中，修改 Tree<TItem> 类的定义，以指定类型参数 TItem 必须表示实现泛型 IComparable<TItem> 接口的类型。修改后的 Tree<TItem> 类定义应如下所示（更改内容已加粗）：

```
public class Tree<TItem> where TItem : IComparable<TItem>
{
}
```

- 9. 向 Tree<TItem> 类添加三个公共自动属性：一个名为 NodeData 的 TItem 属性，以及名为 LeftTree 和 RightTree 的 Tree<TItem> 属性，如以下代码示例中加粗所示。请注意，LeftTree 和 RightTree 属性均显式声明为可为 null 的类型。

```
public class Tree<TItem> where TItem : IComparable<TItem>
{
    public TItem NodeData { get; set; }
    public Tree<TItem>? LeftTree { get; set; }
    public Tree<TItem>? RightTree { get; set; }
}
```

- 10. 向 Tree<TItem> 类添加一个构造函数，该构造函数接受一个名为 nodeValue 的 TItem 参数。在构造函数中，将 NodeData 属性设置为 nodeValue，并将 LeftTree 和 RightTree 属性初始化为 null，如以下代码中加粗所示：

```
public class Tree<TItem> where TItem : IComparable<TItem>
{
    ...
    public Tree(TItem nodeValue)
    {
        this.NodeData = nodeValue;
        this.LeftTree = null;
        this.RightTree = null;
    }
}
```

> 注意 构造函数的名称不包含类型参数；它称为 Tree，而不是 Tree<TItem>。

- 11. 向 Tree<TItem> 类添加一个名为 Insert 的公共方法，如以下代码中加粗所示。此方法将向树中插入一个 TItem 值（完成后）。方法定义应如下所示：

```
public class Tree<TItem> where TItem: IComparable<TItem>
{
 ...
 public void Insert(TItem newItem)
 {
 }
}
```

你将实现前面描述的用于创建有序二叉树的递归算法。构造函数创建树的初始节点，因此 Insert 方法可以假设树不为空。以下代码是检查树是否为空后运行的算法部分。此处重现此代码，以帮助你理解在以下步骤中要为 Insert 方法编写的代码：

```
...
Examine the value of the node, N, of the tree, B
If the value of N is greater than that of the new item, I
Then
 If the left subtree of B is empty
 Then
 Construct a new left subtree of B with the item I as the node, and empty
 left and right subtrees
 Else
 Insert I into the left subtree of B
 End If
...
```

- 12. 在 Insert 方法中，添加一条语句来声明类型为 TItem、名为 currentNodeValue 的局部变量。将此变量初始化为树的 NodeData 属性的值，如以下示例中加粗所示：

```
public void Insert(TItem newItem)
{
 TItem currentNodeValue = this.NodeData;
}
```

- 13. 将以下代码中加粗的 if...else 语句添加到 Insert 方法中，位置在 currentNodeValue 变量定义之后。此语句使用 IComparable<T> 接口的 CompareTo 方法来确定当前节点的值是否大于新项的值：

```
public void Insert(TItem newItem)
{
 TItem currentNodeValue = this.NodeData;
 if (currentNodeValue.CompareTo(newItem) > 0)
 {
 // Insert the new item into the left subtree
 }
 else
{
```




```
// Insert the new item into the right subtree
}
}
```

- 14. 在代码的 if 部分中，在注释 // Insert the new item into the left subtree 之后立即添加以下语句：

```
if (this.LeftTree is null)
{
    this.LeftTree = new Tree<TItem>(newItem);
}
else
{
    this.LeftTree.Insert(newItem);
}
```

这些语句检查左子树是否为空。如果是，则使用新项创建一棵新树，并将其作为当前节点的左子树附加；否则，通过递归调用 Insert 方法将新项插入现有的左子树中。

- 15. 在最外层 if...else 语句的 else 部分中，在注释 // Insert the new item into the right subtree 之后立即添加将新节点插入右子树的等效代码：

```
if (this.RightTree is null)
{
    this.RightTree = new Tree<TItem>(newItem);
}
else
{
    this.RightTree.Insert(newItem);
}
```

- 16. 在 Insert 方法之后，向 Tree<TItem> 类添加另一个名为 WalkTree 的公共方法。该方法遍历树，按顺序访问每个节点，并生成树所包含数据的字符串表示形式。方法定义应如下所示：

```
public string WalkTree()
{
}
```

- 17. 将以下代码中以粗体显示的语句添加到 WalkTree 方法中。这些语句实现了前面描述的用于遍历二叉树的算法。每访问一个节点，节点值就会追加到方法返回的字符串中：

```
public string WalkTree()
{
    string result = "";
    if (this.LeftTree is not null)
    {
        result = this.LeftTree.WalkTree();
    }
    result += $" ({this.NodeData.ToString()}) ";
    if (this.RightTree is not null)
    {
        result += this.RightTree.WalkTree();
    }
    return result;
}
```

- 18. 在“生成”菜单上，选择“生成解决方案”。类应该可以干净地编译，但请纠正报告的任何错误，并在必要时重新生成解决方案。

在下一个练习中，你将通过创建整数和字符串的二叉树来测试 Tree<TItem> 类。

## 测试 Tree<TItem> 类

- 1. 在“解决方案资源管理器”中，右键单击 BinaryTree 解决方案，指向“添加”，然后选择“新建项目”。

> **注意** 请确保你右键单击的是 BinaryTree 解决方案，而不是 BinaryTree 项目。

- 2. 使用“控制台应用程序”模板添加新项目。将项目命名为 BinaryTreeTest。将位置设置为你“文档”文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 17，并选择 .NET 6.0 框架。

> **注意** Visual Studio 2022 解决方案可以包含多个项目。你正在使用此功能向 BinaryTree 解决方案添加第二个项目，以测试 Tree<TItem> 类。

- 3. 在“解决方案资源管理器”中，右键单击 BinaryTreeTest 项目，然后选择“设为启动项目”。BinaryTreeTest 项目在“解决方案资源管理器”中被突出显示。运行应用程序时，将实际执行的就是这个项目。

- 4. 在“解决方案资源管理器”中，右键单击 BinaryTreeTest 项目，指向“添加”，然后选择“项目引用”。将出现“引用管理器”对话框。你使用此对话框添加对程序集的引用。这样，你就可以在代码中使用该程序集实现的类和其他类型。

- 5. 在“引用管理器 BinaryTreeTest”对话框的左侧窗格中，展开“项目”，然后选择“解决方案”。在中间窗格中，选择 BinaryTree 项目（请务必选择复选框，而不要单击或轻触程序集），然后选择“确定”。

![](img/9e8943a8ec32fe260d556824a524bdf0_458_0.png)

此步骤将 BinaryTree 程序集添加到“解决方案资源管理器”中 BinaryTreeTest 项目的引用列表中。如果你检查“解决方案资源管理器”中 BinaryTreeTest 项目的“引用”文件夹，应该会看到 BinaryTree 程序集列在顶部。现在，你将能够在 BinaryTreeTest 项目中创建 Tree<TItem> 对象。

> **注意** 如果类库项目不属于使用它的项目所在的同一解决方案，则必须添加对程序集（DLL 文件）的引用，而不是添加对类库项目的引用。你可以通过在“引用管理器”对话框中浏览程序集来执行此操作。你将在本章的最后一组练习中使用此技术。

- 6. 在显示 Program.cs 文件中 Program 类的“代码和文本编辑器”窗口中，将以下 using 指令添加到类顶部的列表中：

```
using BinaryTree;
```

- 7. 使用此处以粗体显示的代码替换 Main 方法中的现有语句：

```
static void Main(string[] args)
{
    Tree<int> tree1 = new Tree<int>(10);
    tree1.Insert(5);
    tree1.Insert(11);
    tree1.Insert(5);
    tree1.Insert(-12);
    tree1.Insert(15);
    tree1.Insert(0);
    tree1.Insert(14);
    tree1.Insert(-8);
    tree1.Insert(10);
    tree1.Insert(8);
    tree1.Insert(8);
    string sortedData = tree1.WalkTree();
    Console.WriteLine($"Sorted data is: {sortedData}");
}
```

这些语句创建一个用于存储 int 的新二叉树。构造函数创建一个包含值 10 的初始节点。Insert 语句向树中添加节点，WalkTree 方法生成表示树内容的字符串，显示该字符串时，内容应按升序排列。

> **注意** 请记住，C# 中的 int 关键字只是 System.Int32 类型的别名。每当你声明 int 变量时，实际上是在声明类型为 System.Int32 的结构体变量。System.Int32 类型实现了 IComparable 和 IComparable<T> 接口，这就是为什么你可以创建 Tree<int> 对象的原因。同样，string 关键字是 System.String 的别名，后者也实现了 IComparable 和 IComparable<T> 接口。

- 8. 在“生成”菜单上，选择“生成解决方案”。如有必要，纠正任何错误。

- 9. 在“调试”菜单上，选择“启动但不调试”。

验证程序运行并按以下序列显示值：

-12 -8 0 5 8 8 10 10 11 14 15

- 10. 按 Enter 键返回到 Visual Studio 2022。

- 11. 将以下以粗体显示的语句添加到 Program 类的 Main 方法末尾，在现有代码之后：

```
static void Main(string[] args)
{
    ...
    string tree2 = new Tree<string>("Hello");
    tree2.Insert("World");
    tree2.Insert("How");
    tree2.Insert("Are");
    tree2.Insert("You");
    tree2.Insert("Today");
    tree2.Insert("!");
    tree2.Insert("Hope");
    tree2.Insert("You");
    tree2.Insert("Are");
    tree2.Insert("Feeling");
    tree2.Insert("Great");
    tree2.Insert("!!!");
    string sortedData = tree2.WalkTree();
    Console.WriteLine($"Sorted data is: {sortedData}");
}
```

这些语句创建另一个用于存储字符串的二叉树，用一些测试数据填充它，然后打印该树。这次，数据应按字母顺序排序。System.String 类（string 是 System.String 的别名）实现了 IComparable 和 IComparable<string> 接口。

- 12. 在“生成”菜单上，选择“生成解决方案”，并验证解决方案是否编译通过。如有必要，纠正任何错误。

- 13. 在“调试”菜单上，选择“启动但不调试”。

- 14. 验证程序运行并像之前一样显示整数值，然后按以下序列显示字符串：
! Are Are Feeling Hello Hope How I Today We'll World You You

- 15. 按 Enter 键返回到 Visual Studio 2022。

## 创建泛型方法

除了定义泛型类之外，你还可以创建泛型方法。使用泛型方法，可以使用类似于定义泛型类时所用的类型参数来指定参数和返回类型的类型。这样一来，你可以定义类型安全的通用方法，并避免强制转换（在某些情况下还包括装箱）的开销。泛型方法经常与泛型类一起使用；对于将泛型类型作为参数或具有泛型类型作为返回类型的方法，你需要它们。

你使用与创建泛型类时相同的类型参数语法来定义泛型方法。（你也可以指定约束。）例如，以下代码中的泛型 Swap<T> 方法交换其参数中的值。由于无论交换的数据类型如何，此功能都很有用，因此将其定义为泛型方法很有帮助：

```
static void Swap<T>(ref T first, ref T second)
{
    T temp = first;
    first = second;
    second = temp;
}
```

你通过为类型参数指定适当的类型来调用该方法。以下示例演示了如何调用 Swap<T> 方法来交换两个 int 和两个字符串：

```
int a = 1, b = 2;
Swap<int>(ref a, ref b);
...
string s1 = "Hello", s2 = "World";
Swap<string>(ref s1, ref s2);
```





> 注意 正如使用不同类型参数实例化泛型类会导致编译器生成不同类型一样，对 `Swap<T>` 方法的每个不同用法都会导致编译器生成该方法的不同版本。`Swap<int>` 与 `Swap<string>` 并非同一方法——这两个方法只是碰巧从同一个泛型模板生成，因此它们表现出相同的行为，尽管作用于不同的类型。

## 定义用于构建二叉树的泛型方法

在上一练习中，你创建了一个用于实现二叉树的泛型类。`Tree<TItem>` 类提供了 `Insert` 方法，用于向树中添加数据项。但是，如果要添加大量项目，则反复调用 `Insert` 方法并不十分方便。在以下练习中，你将定义一个名为 `InsertIntoTree` 的泛型方法，可以使用该方法通过单次方法调用将一组数据项插入到树中。你将通过使用该方法将一组字符插入到字符树中来测试此方法。

### 编写 InsertIntoTree 方法

- 1. 在 Visual Studio 2022 中，在“文件”菜单上，选择“关闭解决方案”。如果出现提示，请保存解决方案。
- 2. 使用“控制台应用程序”模板创建新项目。将项目命名为 BuildTree。将位置设置为“文档”文件夹中的 \Microsoft Press\VCSBS\Chapter 17，并选择 .NET 6.0 框架。
- 3. 在“项目”菜单上，选择“添加项目引用”。
- 4. 在“引用管理器 – BuildTree”对话框中，选择“浏览”按钮（而不是左侧窗格中的“浏览”选项卡）。
- 5. 在“选择要引用的文件”对话框中，浏览到“文档”文件夹中的 \Microsoft Press\VCSBS\Chapter 17\BinaryTree\BinaryTree\bin\Debug\net6.0 文件夹，选择 BinaryTree.dll，然后选择“添加”。
- 6. 在“引用管理器 – BuildTree”对话框中，验证 BinaryTree.dll 程序集已列出且该程序集的复选框已选中，然后选择“确定”。
- 7. 在“解决方案资源管理器”窗口中，展开 **依赖项**，然后展开 **程序集**。验证 BinaryTree 程序集已添加到项目的引用列表中。

![](img/9e8943a8ec32fe260d556824a524bdf0_462_0.png)

- 8. 在显示 Program.cs 文件的“代码和文本编辑器”窗口中，将以下 using 指令添加到 Program.cs 文件的顶部：

```
using BinaryTree;
```

请记住，此命名空间包含 `Tree<TItem>` 类。

- 9. 在 Program 类的 Main 方法之后，添加一个名为 InsertIntoTree 的方法。此方法应声明为静态 void 方法，接受一个 Tree<TItem> 参数和一个名为 data 的 TItem 元素 params 数组。tree 参数应按引用传递，原因将在后续步骤中说明。

方法定义应如下所示：

```
static void InsertIntoTree<TItem>(ref Tree<TItem> tree, params TItem[] data)
{
}
```

- 10. 用于向二叉树插入元素的 TItem 类型必须实现 IComparable<TItem> 接口。修改 InsertIntoTree 方法的定义，并添加以下代码中以粗体显示的 where 子句：

```
static void InsertIntoTree<TItem>(ref Tree<TItem> tree, params TItem[] data)
    where TItem : IComparable<TItem>
{
}
```

- 11. 将以下示例中以粗体显示的语句添加到 InsertIntoTree 方法中。

这些语句遍历 params 列表，使用 Insert 方法将每个项添加到树中。如果 tree 参数指定的值最初为 null，则会创建一个新的 Tree<TItem>；这就是 tree 参数按引用传递的原因。

```
static void InsertIntoTree<TItem>(ref Tree<TItem> tree, params TItem[] data)
{
    foreach (TItem datum in data)
    {
        if (tree is null)
        {
            tree = new Tree<TItem>(datum);
        }
        else
        {
            tree.Insert(datum);
        }
    }
}
```

### 测试 InsertIntoTree 方法

- 1. 在 Program 类的 Main 方法中，替换现有代码并添加以下以粗体显示的语句。此代码创建一个用于保存字符数据的新 Tree，使用 InsertIntoTree 方法用一些示例数据填充它，然后使用 Tree 的 WalkTree 方法显示它。

```
static void Main(string[] args)
{
    Tree<char> charTree = null;
    InsertIntoTree<char>(ref charTree, 'M', 'X', 'A', 'N', 'M', 'Z', 'Z', 'N');
    string sortedData = charTree.WalkTree();
    Console.WriteLine($"Sorted data is: {sortedData}");
}
```

- 2. 在“生成”菜单上，选择“生成解决方案”，验证解决方案是否编译通过，然后根据需要更正任何错误。
- 3. 在“调试”菜单上，选择“启动但不调试”。
- 4. 验证程序运行并按以下顺序显示字符值：
A M M N X Z

- 5. 按 Enter 键返回到 Visual Studio 2022。

## 再探指针和内存管理

如果你不是从 C 或 C++ 转向 C# 的程序员，可以跳过此边栏！

第 8 章包含一个边栏，描述了如何编写直接使用指针访问对象而非使用类型安全引用的 C# 代码。此机制背后的原理是优化对数据的访问。这种方法的缺点是它不安全；你必须显式地将代码标记为不安全代码，以使 .NET 免受因应用程序盲乱跨越内存块而可能出现的任何问题。

自 C# 和 .NET Framework 发布以来的多年中，Microsoft 向 .NET 库添加了一些新类型，旨在消除编写不安全代码的需求。这些类型就是泛型 Span<T> 和 Memory<T>。

Span<T> 类型表示一块连续的内存。它有点像数组，不同之处在于它是创建在堆栈上的 ref struct 类型。你可以像使用快速托管数组一样使用 Span<T> 对象。Span<T> 类型具有多个有用的扩展方法，可让你对内存中的项目进行排序和搜索。请考虑以下用于模拟 Person 结构的结构定义。该结构实现了泛型 IComparable<Person> 接口，该接口提供 CompareTo 方法，用于通过 Name 字段的值将一个 Person 对象与另一个 Person 对象进行比较：

```
struct Person : IComparable<Person>
{
    public string Name;

    public int CompareTo(Person other)
    {
        return this.Name.CompareTo(other.Name);
    }
}
```

你可以像这样创建并填充堆栈上的 Person 结构数组：

```
var personList = new Span<Person>(new Person[10]);
personList[0] = new Person() { Name = "John" };
personList[1] = new Person() { Name = "Diana" };
...
```

然后你可以像这样对数据进行排序和搜索：

```
personList.Sort(); // performs an in-situ sort of the data in the Span<T> object
int item = personList.BinarySearch(new Person() { Name = "Diana" });
```

item 变量中的值将是找到的第一个 Name 字段值为 Diana 的 Person 结构的索引。Sort 和 BinarySearch 方法都使用 CompareTo 方法来完成工作。如果你有大量数据，Microsoft 进行的基准测试表明，使用 Span<T> 结构对数据进行排序和搜索比使用常规数组快得多。

除了基于特定数据类型（例如 Person）创建 Span<T> 结构外，你还可以使用它来创建一块无定形的安全内存——即防止你意外超出分配时指定边界的内存。你可以使用 C# stackalloc 运算符来实现这一点。以下示例在堆栈上分配一块 1,000 字节的内存：

```
Span<byte> chunk = stackalloc byte[1000];
```

如果你需要对该块中保存的字节值进行快速求和，可以编写如下方法：

```
public static int Sum(Span<byte> block)
{
    int sum = 0;
    foreach(byte b in block)
    {
        sum += b;
    }
    return sum;
}
```

此代码安全地遍历内存块。在不引发异常的情况下，你无法超出其边界。这种方法提供了使用不安全代码直接访问内存的许多速度优势，同时省去了许多缺点。

Span<T> 类型还有一个只读版本，称为 ReadOnlySpan<T>。你可以在创建 ReadOnlySpan<T> 对象时初始化其中的数据，但此后无法修改它。

最后，还有 Span<T> 和 ReadOnlySpan<T> 的基于堆的类似物。这些类型称为 Memory<T> 和 ReadOnlyMemory<T>。它们直接从托管堆分配内存。有关这些类型的更多信息，请参阅 Visual Studio 2022 提供的文档。

## 协变和逆变与泛型接口

第 8 章演示了你可以使用 object 类型来保存任何其他类型的值或引用。例如，以下代码完全合法：

```
string myString = "Hello";
object myObject = myString;
```

请记住，从继承关系来看，String 类派生自 Object 类，因此所有字符串都是对象。





现在考虑以下泛型接口和类：

```
interface IWrapper<T>
{
    void SetData(T data);
    T GetData();
}

class Wrapper<T> : IWrapper<T>
{
    private T storedData;

    void IWrapper<T>.SetData(T data)
    {
        this.storedData = data;
    }

    T IWrapper<T>.GetData()
    {
        return this.storedData;
    }
}
```

Wrapper<T> 类围绕指定类型提供了一个简单的包装器。IWrapper 接口定义了 Wrapper<T> 类用于存储数据的 SetData 方法和用于检索数据的 GetData 方法。你可以创建此类的实例，并使用它来包装一个字符串，如下所示：

```
Wrapper<string> stringWrapper = new Wrapper<string>();
IWrapper<string> storedStringWrapper = stringWrapper;
storedStringWrapper.SetData("Hello");
Console.WriteLine($"Stored value is {storedStringWrapper.GetData()}");
```

该代码创建 Wrapper<string> 类型的实例。它通过 IWrapper<string> 接口引用该对象以调用 SetData 方法。（Wrapper<T> 类型显式实现其接口，因此必须通过适当的接口引用来调用方法。）该代码还通过 IWrapper<string> 接口调用 GetData 方法。如果运行此代码，它将输出消息“Stored value is Hello”。

查看以下代码行：

```
IWrapper<object> storedObjectWrapper = stringWrapper;
```

此语句与前一个示例中创建 IWrapper<string> 引用的语句类似，区别在于类型参数是 object 而非 string。此代码合法吗？请记住，所有字符串都是对象（如前所示，你可以将字符串值赋给对象引用），因此从理论上讲，此语句看起来很有希望。但是，如果你尝试，该语句将无法编译，并显示消息 Cannot implicitly convert type 'Wrapper<string>' to 'IWrapper<object>'。

你可以尝试这样的显式转换：

```
IWrapper<object> storedObjectWrapper = (IWrapper<object>)stringWrapper;
```

此代码可以编译，但在运行时会因 InvalidCastException 异常而失败。问题在于，虽然所有字符串都是对象，但反之不成立。如果允许此语句，你可以编写如下代码，这最终试图将 Circle 对象存储在字符串字段中：

```
IWrapper<object> storedObjectWrapper = (IWrapper<object>)stringWrapper;
Circle myCircle = new Circle();
storedObjectWrapper.SetData(myCircle);
```

IWrapper<T> 接口据说是不变的。你不能将 IWrapper<A> 对象赋给类型为 IWrapper<B> 的引用，即使类型 A 派生自类型 B。默认情况下，C# 实现此限制以确保代码的类型安全。

## 协变接口

假设你定义了以下示例中所示的 IStoreWrapper<T> 和 IRetrieveWrapper<T> 接口，以替代 IWrapper<T>，并在 Wrapper<T> 类中实现这些接口，如下所示：

```
interface IStoreWrapper<T>
{
    void SetData(T data);
}

interface IRetrieveWrapper<T>
{
    T GetData();
}

class Wrapper<T> : IStoreWrapper<T>, IRetrieveWrapper<T>
{
    private T storedData;

    void IStoreWrapper<T>.SetData(T data)
    {
        this.storedData = data;
    }

    T IRetrieveWrapper<T>.GetData()
    {
        return this.storedData;
    }
}
```

从功能上讲，Wrapper<T> 类与之前相同，只是你通过不同的接口访问 SetData 和 GetData 方法。

```
Wrapper<string> stringWrapper = new Wrapper<string>();
IStoreWrapper<string> storedStringWrapper = stringWrapper;
storedStringWrapper.SetData("Hello");
IRetrieveWrapper<string> retrievedStringWrapper = stringWrapper;
Console.WriteLine("Stored value is {0}", retrievedStringWrapper.GetData());
```

那么，以下代码合法吗？

```
IRetrieveWrapper<object> retrievedObjectWrapper = stringWrapper;
```

快速答案是否定的，它会像之前一样编译失败。但如果你仔细思考，虽然 C# 编译器认为该语句不类型安全，但做出此假设的理由不再有效。IRetrieveWrapper<T> 接口仅允许你使用 GetData 方法读取 Wrapper<T> 对象中保存的数据，并且不提供任何更改数据的方式。在这种情况下，类型参数仅作为泛型接口中方法的返回值出现，你可以告知编译器某些隐式转换是合法的，并且它不必强制执行严格的类型安全。你可以在声明类型参数时指定 out 关键字来实现这一点，如下所示：

```
interface IRetrieveWrapper<out T>
{
    T GetData();
}
```

此功能称为协变。只要类型 A 到类型 B 存在有效转换，或类型 A 派生自类型 B，你就可以将 IRetrieveWrapper<A> 对象赋给 IRetrieveWrapper<B> 引用。以下代码现在可以编译并按预期运行：

```
// string derives from object, so this is now legal
IRetrieveWrapper<object> retrievedObjectWrapper = stringWrapper;
```

只有当类型参数作为方法的返回类型出现时，才能为类型参数指定 out 修饰符。如果使用类型参数指定任何方法参数的类型，则 out 修饰符是非法的，代码将无法编译。此外，协变仅适用于引用类型。这是因为值类型不能形成继承层次结构。因此，以下代码无法编译，因为 int 是值类型：

```
Wrapper<int> intWrapper = new Wrapper<int>();
IStore<int> storedIntWrapper = intWrapper; // this is legal
...
// the following statement is not legal
// ints are not objects
IRetrieveWrapper<object> retrievedObjectWrapper = intWrapper;
```

> 注意 只有接口和委托类型（在第 18 章中介绍）可以声明为协变。你不为泛型类指定 out 修饰符。

## 逆变接口

逆变遵循与协变类似的原理，只是方向相反。也就是说，只要类型 B 派生自类型 A，它就允许你使用泛型接口通过类型 A 的引用来引用类型 B 的对象。这听起来很复杂，因此值得查看 .NET 类库中的一个示例。

.NET 中的 System.Collections.Generic 命名空间提供了一个名为 IComparer 的接口，如下所示：

```
public interface IComparer<in T>
{
    int Compare(T x, T y);
}
```

实现此接口的类必须定义 Compare 方法，该方法用于比较 T 类型参数指定的类型的两个对象。Compare 方法预期返回一个整数值：如果参数 x 和 y 具有相同的值，则返回 0；如果 x 小于 y，则返回负数；如果 x 大于 y，则返回正数。

以下代码展示了一个按哈希代码对对象进行排序的示例。（GetHashCode 方法由 Object 类实现。它只是返回一个标识对象的整数值。所有引用类型都继承此方法，并可以使用自己的实现对其进行重写。）

```
class ObjectComparer : IComparer<object>
{
    int IComparer<object>.Compare(Object x, Object y)
    {
        int xHash = x.GetHashCode();
        int yHash = y.GetHashCode();
        if (xHash == yHash) return 0;
        if (xHash < yHash)
            return -1;
        return 1;
    }
}
```

你可以创建一个 ObjectComparer 对象，并通过 IComparer<object> 接口调用 Compare 方法来比较两个对象，如下所示：

```
Object x = ...;
Object y = ...;
ObjectComparer objectComparer = new ObjectComparer();
IComparer<object> objectComparator = objectComparer;
int result = objectComparator.Compare(x, y);
```

这是无聊的部分。更有趣的是，你可以通过比较字符串的 IComparer 接口版本来引用同一个对象，如下所示：

```
IComparer<string> stringComparator = objectComparator;
```

乍一看，此语句似乎违反了你所能想象的每一条类型安全规则。但是，如果你思考 IComparer<T> 接口的作用，这种方法就很合理。Compare 方法的目的是根据传入参数之间的比较返回一个值。如果你可以比较对象，那么你当然也应该能够比较字符串，字符串只是对象的专门类型。毕竟，字符串应该能够执行对象能够做的任何事情——这就是继承的目的。





不过，这听起来还是有点武断。C# 编译器如何知道你不会在 Compare 方法的代码中执行任何特定于类型的操作，这些操作如果通过基于不同类型的接口调用该方法可能会失败？如果你重新查看 IComparer 接口的定义，可以看到类型参数前的 `in` 限定符：

```
public interface IComparer<T>
{
    int Compare(T x, T y);
}
```

`in` 关键字告诉 C# 编译器，你可以将类型 T 作为参数类型传递给方法，也可以传递任何从 T 派生的类型。你不能将 T 用作任何方法的返回类型。本质上，这使得你可以通过基于对象类型的泛型接口，或通过基于从对象类型派生的类型的泛型接口来引用对象。基本上，如果类型 A 公开某些操作、属性或字段，并且类型 B 从类型 A 派生，那么类型 B 也必须公开相同的操作（如果已被重写，其行为可能不同）、属性和字段。因此，用类型 B 的对象替换类型 A 的对象应该是安全的。

协变和逆变在泛型世界中可能看起来像是边缘话题，但它们很有用。例如，List<T> 泛型集合类（在 System.Collections.Generic 命名空间中）使用 IComparer<T> 对象来实现 Sort 和 BinarySearch 方法。List<object> 对象可以包含任何类型的对象集合，因此 Sort 和 BinarySearch 方法需要能够对任何类型的对象进行排序。如果不使用逆变，Sort 和 BinarySearch 方法将需要包含确定正在排序或搜索的项目的实际类型的逻辑，然后实现特定于类型的排序或搜索机制。但是，除非你是数学家，否则很难回忆起协变和逆变实际上的作用。根据本节中的示例，我记住的方法如下：

- **协变示例** 如果泛型接口中的方法可以返回字符串，它们也可以返回对象。（所有字符串都是对象。）
- **逆变示例** 如果泛型接口中的方法可以接受 object 参数，它们也可以接受 string 参数。（如果你可以使用对象执行某个操作，你也可以使用字符串执行相同的操作，因为所有字符串都是对象。）

> 注意 与协变一样，只有接口和委托类型可以声明为逆变。你不能在泛型类中指定 `in` 修饰符。

## 摘要

在本章中，你学习了如何使用泛型创建类型安全的类。你了解了如何通过指定类型参数来实例化泛型类型。你还了解了如何实现泛型接口并定义泛型方法。最后，你学习了如何定义可以与类型层次结构一起使用的协变和逆变泛型接口。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行并转到第 18 章。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到“保存”对话框，请选择“是”并保存项目。

## 快速参考

| 要执行的操作 | 操作方法 |
|---|---|
| 使用泛型类型实例化对象 | 指定适当的泛型类型参数。例如：<br>Queue<int> myQueue = new Queue<int>(); |
| 创建新的泛型类型 | 使用类型参数定义类。例如：<br>public class Tree<TItem><br>{<br>    ...<br>} |
| 限制可替换为泛型类型参数的类型 | 在定义类时使用 where 子句指定约束。例如：<br>public class Tree<TItem><br>where Item : IComparable<TItem><br>{<br>    ...<br>} |
| 定义泛型方法 | 使用类型参数定义方法。例如：<br>static void InsertIntoTree<TItem><br>(Tree<TItem> tree, params TItem[] data)<br>{<br>    ...<br>} |
| 调用泛型方法 | 为每个类型参数提供类型。例如：<br>InsertIntoTree<char>('charTree', 'Z', 'X'); |
| 定义协变接口 | 为协变类型参数指定 out 限定符。仅将协变类型参数作为方法的返回类型引用，而不作为方法参数的类型：<br>interface IEnumerable<out T><br>{<br>    T GetData();<br>} |
| 定义逆变接口 | 为逆变类型参数指定 in 限定符。仅将逆变类型参数作为方法参数的类型引用，而不作为返回类型：<br>public interface IComparer<in T><br>{<br>    int Compare(T x, T y);<br>} |

## 使用集合

完成本章后，你将能够：

- 解释 .NET 中提供的不同集合类提供的功能，并了解如何使用它们。
- 使用集合初始化器填充集合。
- 在集合中搜索以查找匹配的数据。
- 了解集合和数组之间的区别。

第 10 章“使用数组”介绍了用于保存数据集的数组。在这方面，数组非常有用，但它们也有缺点。数组仅提供有限的功能；例如，不容易增加或减少数组的大小，对数组中保存的数据进行排序也并非易事。此外，数组实际上只提供一种访问数据的方式：使用整数索引。如果你的应用程序需要使用其他机制来存储和检索数据，例如第 17 章“泛型简介”中描述的先进先出队列机制，那么数组可能不是最合适的数据结构。这时集合就能派上用场了。

## 什么是集合类？

Microsoft .NET 提供了多个类，用于将元素聚集在一起，以便应用程序可以以专门的方式访问这些元素。这些就是第 17 章中提到的集合类，它们位于 System.Collections.Generic 命名空间中。

正如命名空间所暗示的，这些集合是泛型类型；它们期望你提供一个类型参数，指示你的应用程序将在其中存储的数据类型。每个集合类都针对特定的数据存储和访问形式进行了优化，并且每个都提供支持此功能的专用方法。例如，Stack<T> 类实现了后进先出模型，你使用 Push 方法将项目添加到栈顶，并使用 Pop 方法从栈顶获取项目。Pop 方法始终检索最近压入的项目并将其从栈中移除。相比之下，Queue<T> 类型提供了在第 17 章中描述的 Enqueue 和 Dequeue 方法。Enqueue 方法将项目添加到队列，而 Dequeue 方法以相同的顺序从队列中检索项目，实现先进先出模型。还有多种其他集合类可用；下表总结了最常用的集合类。

| 集合 | 说明 |
| :--- | :--- |
| List<T> | 可按索引访问的对象列表（类似于数组），但附加了用于搜索列表和对列表内容进行排序的方法。 |
| Queue<T> | 先进先出数据结构，包含用于向队列一端添加项目、从另一端移除项目以及在不移除的情况下检查项目的方法。 |
| PriorityQueue<TElement, TPriority> | 按优先级对数据进行排序的队列。较高优先级的元素会在较低优先级的元素之前出队。优先级相同的元素按其入队顺序出队。 |
| Stack<T> | 后进先出数据结构，包含用于将项目压入栈顶、从栈顶弹出项目以及在不移除的情况下检查栈顶项目的方法。 |
| LinkedList<T> | 双端有序列表，针对在任一端进行插入和移除进行了优化。此集合可以充当队列或栈，但也支持像列表一样的随机访问。 |
| HashSet<T> | 针对快速数据检索进行了优化的无序值集合。它提供面向集合的方法，用于确定其持有的项目是否是另一个 HashSet<T> 对象中项目的子集，以及计算 HashSet<T> 对象的交集和并集。 |
| Dictionary<TKey, TValue> | 可使用键（而非索引）来标识和检索值的集合。 |
| SortedList<TKey, TValue> | 键/值对的排序列表。键必须实现 IComparable<T> 接口。 |

以下各部分简要介绍了这些集合类。有关每个类的更多详细信息，请参阅 .NET 类库文档。

## .NET 类库集合类型

.NET 类库在 System.Collections 命名空间中提供了另一组集合类型。这些是非泛型集合，它们是在 C# 支持泛型类型之前设计的。（泛型是为开发用于 .NET 2.0 版本的 C# 而添加的）除一个例外外，这些类型都存储对象引用，并且在存储和检索项目时，你需要执行适当的强制转换。这些类包含在内是为了与现有应用程序保持向后兼容性，不建议在构建新解决方案时使用它们。事实上，如果你正在构建通用 Windows 平台 (UWP) 应用，则这些类不可用。

唯一不存储对象引用的类是 BitArray 类。该类使用 int 实现了一个紧凑的布尔值数组；每个位指示 true (1) 或 false (0)。如果这听起来很熟悉，那应该很熟悉；这与你在第 16 章“处理二进制数据和使用索引”中看到的 IntBits 结构非常相似。BitArray 类可用于 UWP 应用。

还有一组重要的集合可用，它们定义在 System.Collections.Concurrent 命名空间中。这些是线程安全的集合类，你可以在构建多线程应用程序时使用它们。第 24 章“通过执行异步操作来提高响应时间”提供了有关这些类的更多信息。





## List<T> 集合类

泛型 `List<T>` 类是集合类中最简单的一种。你可以像使用数组一样使用它。你可以使用普通的数组表示法（即方括号和元素索引）来引用 `List<T>` 集合中的现有元素，但不能使用数组表示法添加新元素。不过，总体而言，`List<T>` 类比数组提供了更多灵活性，旨在克服数组表现出的以下限制：

- 如果要调整数组大小，必须创建一个新数组，复制元素（如果新数组更小，则省略一些元素），然后更新对原始数组的所有引用，使其指向新数组。
- 如果要从数组中删除一个元素，必须将所有后续元素向前移动一位。即使这样做也并不完全可行，因为最终会得到最后一个元素的两个副本。
- 如果要向数组中插入一个元素，必须将元素向后移动一位以腾出空位。不过，这样会丢失数组的最后一个元素！

`List<T>` 集合类的以下功能解决了这些限制：

- 创建 `List<T>` 集合时无需指定其容量；它会随元素的添加而动态增长和缩小。这种动态行为会带来一定的开销，如果需要，可以指定初始大小。不过，如果超出此大小，`List<T>` 集合会根据需要自行增长。
- 可以使用 Remove 方法从 `List<T>` 集合中删除指定元素。`List<T>` 集合会自动重新排序其元素并关闭空隙。你也可以使用 RemoveAt 方法删除 `List<T>` 集合中指定位置的项。
- 可以使用 Add 方法将元素添加到 `List<T>` 集合的末尾。你需要提供要添加的元素。`List<T>` 集合会自动调整自身大小。
- 可以使用 Insert 方法将元素插入 `List<T>` 集合的中间。同样，`List<T>` 集合会自动调整自身大小。
- 可以通过调用 Sort 方法轻松对 `List<T>` 对象中的数据进行排序。

> **注意** 与数组一样，如果使用 foreach 遍历 `List<T>` 集合，则不能使用迭代变量修改集合的内容。此外，不能在遍历 `List<T>` 集合的 foreach 循环中调用 Remove、Add 或 Insert 方法；任何此类尝试都会导致 `InvalidOperationException` 异常。

下面的示例展示了如何创建、操作和遍历 `List<int>` 集合的内容：

```
using System;
using System.Collections.Generic;
...
List<int> numbers = new List<int>();
// Fill the List<int> by using the Add method
foreach (int number in new int[]{10, 9, 8, 7, 6, 5, 4, 3, 2, 1})
{
    numbers.Add(number);
}

// Insert an element in the penultimate position in the list, and move the last item up
// The first parameter is the position; the second parameter is the value being inserted
numbers.Insert(numbers.Count-1, 99);

// Remove the first element whose value is 7 (the 4th element, index 3)
numbers.Remove(7);

// Remove the element that's now the 7th element
numbers.RemoveAt(6);

// Iterate the remaining 11 elements using a for statement
Console.WriteLine("Iterating using a for statement:");
for (int i = 0; i < numbers.Count; i++)
{
    int number = numbers[i]; // Note the use of array syntax
    Console.WriteLine(number);
}

// Iterate the same 11 elements using a foreach statement
Console.WriteLine("\nIterating using a foreach statement:");
foreach (int number in numbers)
{
    Console.WriteLine(number);
}
```

此代码的输出如下：

```
Iterating using a for statement:
10
9
8
7
6
5
4
3
2
99
1
Iterating using a foreach statement:
10
9
8
7
6
5
4
3
2
99
1
```

> 注意 确定 `List<T>` 集合中元素数量的方式与查询数组中的项数不同。使用 `List<T>` 集合时，检查 `Count` 属性；使用数组时，检查 `Length` 属性。

## LinkedList<T> 集合类

`LinkedList<T>` 集合类实现了双向链表。列表中的每个项都保存该项的值，以及对列表中下一项（`Next` 属性）和前一项（`Previous` 属性）的引用。列表开头的项的 `Previous` 属性设置为 `null`，列表末尾的项的 `Next` 属性设置为 `null`。

与 `List<T>` 类不同，`LinkedList<T>` 不支持使用数组表示法来插入或检查元素。相反，你可以使用 `AddFirst` 方法在列表开头插入元素，将之前的第一个项向后移动，并将其 `Previous` 属性设置为引用新项。同样，你可以使用 `AddLast` 方法在列表末尾插入元素，将之前最后一个项的 `Next` 属性设置为引用新项。你还可以使用 `AddBefore` 和 `AddAfter` 方法在列表中指定项之前或之后插入元素。（必须先检索该项。）

可以通过查询 `First` 属性来查找 `LinkedList<T>` 集合中的第一个项，查询 `Last` 属性将返回列表中最后一项的引用。要遍历链表，可以从一端开始，逐个检查 `Next` 或 `Previous` 引用，直到找到该属性值为 `null` 的项为止。或者，可以使用 `foreach` 语句，它会正向遍历 `LinkedList<T>` 对象并在末尾自动停止。可以使用 `Remove`、`RemoveFirst` 和 `RemoveLast` 方法从 `LinkedList<T>` 集合中删除项。

下面的示例展示了 `LinkedList<T>` 集合的实际运行情况。请注意，使用 `for` 语句遍历列表的代码会逐个检查 `Next`（或 `Previous`）引用，仅在到达表示列表末尾的 `null` 引用时停止：

```
using System;
using System.Collections.Generic;
...
LinkedList<int> numbers = new LinkedList<int>();
// Fill the List<int> by using the AddFirst method
foreach (int number in new int[] { 10, 8, 6, 4, 2 })
{
    numbers.AddFirst(number);
}
// Iterate using a for statement
Console.WriteLine("Iterating using a for statement:");
for (LinkedListNode<int> node = numbers.First; node is not null; node = node.Next)
{
    int number = node.Value;
    Console.WriteLine(number);
}
// Iterate using a foreach statement
Console.WriteLine("\nIterating using a foreach statement:");
foreach (int number in numbers)
{
    Console.WriteLine(number);
}

// Iterate backward
Console.WriteLine("\nIterating list in reverse order:");
for (LinkedListNode<int> node = numbers.Last; node is not null; node = node.Previous)
{
    int number = node.Value;
    Console.WriteLine(number);
}
```

此代码生成的输出如下：

```
Iterating using a for statement:
2
4
6
8
10
Iterating using a foreach statement:
2
4
6
8
10
Iterating list in reverse order:
10
8
6
4
2
```

## Queue<T> 集合类

`Queue<T>` 类实现了先进先出（FIFO）机制。元素在队列尾部插入（Enqueue 操作），并在队列头部移除（Dequeue 操作）。

下面的代码展示了 `Queue<int>` 集合及其常见操作的示例：

```
using System;
using System.Collections.Generic;
...
// fill the queue
Console.WriteLine("Populating the queue:");
foreach (int number in new int[]{9, 3, 7, 2})
{
    numbers.Enqueue(number);
    Console.WriteLine($"{number} has joined the queue");
}
// iterate through the queue
Console.WriteLine("\n The queue contains the following items:");
foreach (int number in numbers)
{
    Console.WriteLine(number);
}

// empty the queue
Console.WriteLine("\n Draining the queue:");
while (numbers.Count > 0)
{
    int number = numbers.Dequeue();
    Console.WriteLine($"{number} has left the queue");
}
```

此代码的输出如下：

Populating the queue:
9 已加入队列
3 已加入队列
7 已加入队列
2 已加入队列
The queue contains the following items:
9
3
7
2
Draining the queue:
9 已离开队列
3 已离开队列
7 已离开队列
2 已离开队列

## PriorityQueue<TElement, TPriority> 集合类

`PriorityQueue<TElement, TPriority>` 类扩展了 `Queue<T>` 类的概念，为每个排队元素关联一个优先级。该类接受两个类型参数：第一个是排队元素的类型，第二个指示优先级的类型（通常是 int，但可以是任何可比较类型）。元素在队列尾部入队，但如果其优先级高于那些元素，则可以比存活时间更长的元素更早出队。所有具有相同优先级的元素都按与普通队列相同的顺序入队和出队。

下面的代码展示了一个示例，说明不同优先级的元素如何入队和出队。优先级值较低的元素具有更高的优先级（优先级为 1 的元素会在优先级为 2 的元素之前出队）：

```
using System;
using System.Collections.Generic;
...
// Create the queue
// The data items are strings. The second type parameter (an int) indicates the priority
// PriorityQueue<string, int> messages = new PriorityQueue<string, int>();

// Add messages with different priorities to the queue
messages.Enqueue("Twos", 1);
```





```
messages.Enqueue("Brillig", 1);
messages.Enqueue("and", 2);
messages.Enqueue("the", 3);
messages.Enqueue("Slithy", 2);
messages.Enqueue("Toves", 3);
```

```
// Retrieve the messages in priority and queue order
while (messages.TryDequeue(out string item, out int priority))
{
    Console.WriteLine($"Dequeued Item : {item} Priority Was : {priority}");
}
```

在输出中，优先级为 1 的消息首先出现，接着是优先级为 2 的消息，最后是优先级为 3 的消息。

```
Popped Item : Twas. Priority Was : 1
Popped Item : Brillig. Priority Was : 1
Popped Item : Slithy. Priority Was : 2
Popped Item : and. Priority Was : 2
Popped Item : the. Priority Was : 3
Popped Item : Toves. Priority Was : 3
```

## Stack<T> 集合类

Stack<T> 类实现了后进先出（LIFO）机制。元素从栈顶入栈（push 操作），也从栈顶出栈（pop 操作）。为了形象理解这一点，可以想象一叠盘子。新盘子放在顶部，盘子也从顶部取走，因此最后放入栈的盘子会最先被取出。（底部的盘子很少使用，而且在你往上面放任何食物之前，它不可避免地需要先清洗，因为上面会覆盖着污垢！）下面是一个示例；请注意 foreach 循环列出项目的顺序：

```
using System;
using System.Collections.Generic;
...
Stack<int> numbers = new Stack<int>();
```

```
// fill the stack
Console.WriteLine("Pushing items onto the stack:");
foreach (int number in new int[] { 9, 3, 7, 2 })
{
    numbers.Push(number);
    Console.WriteLine($"number has been pushed on the stack");
}
```

```
// iterate through the stack
Console.WriteLine("\n The stack now contains:");
foreach (int number in numbers)
{
    Console.WriteLine(number);
}
```

```
// empty the stack
Console.WriteLine("\n Popping items from the stack:");
while (numbers.Count > 0)
{
    int number = numbers.Pop();
    Console.WriteLine("{0} has been popped off the stack");
}
```

```
Pushing items onto the stack:
9 has been pushed on the stack
3 has been pushed on the stack
7 has been pushed on the stack
2 has been pushed on the stack
The stack now contains:
2
7
3
9
Popping items from the stack:
2 has been popped off the stack
7 has been popped off the stack
3 has been popped off the stack
9 has been popped off the stack
```

## Dictionary<TKey, TValue> 集合类

数组和 List<T> 类型提供了一种将整数索引映射到元素的方式。你在方括号内指定一个整数索引（例如 [4]），然后获取索引 4 处的元素，这实际上是第五个元素）。但是，有时你可能希望实现一种映射，其中映射源的类型不是 int，而是其他类型，例如 string、double 或 Time。在其他语言中，这通常称为关联数组。

Dictionary<TKey, TValue> 类通过在内部维护两个数组来实现此功能——一个用于你要从中映射的键，另一个用于你要映射到的值。当你将键/值对插入到 Dictionary<TKey, TValue> 集合中时，它会自动跟踪哪个键属于哪个值，并使你能够快速轻松地检索与指定键关联的值。

Dictionary<TKey, TValue> 类的设计有一些重要后果：

- Dictionary<TKey, TValue> 集合不能包含重复的键。如果你调用 Add 方法来添加键数组中已存在的键，将会引发异常。但是，你可以使用方括号表示法添加键/值对（如下一个示例所示），即使该键已添加，也不会有异常风险；任何具有相同键的现有值都将被新值覆盖。你可以使用 ContainsKey 方法来测试 Dictionary<TKey, TValue> 集合是否已包含特定键。

- 在内部，Dictionary<TKey, TValue> 集合是一种稀疏数据结构，在拥有充足内存可用时效率最高。随着插入更多元素，Dictionary<TKey, TValue> 集合在内存中的大小可能会相当快地增长。

当你使用 foreach 语句遍历 `Dictionary<TKey, TValue>` 集合时，你会得到一个 `KeyValuePair<TKey, TValue>` 项。这是一个结构，包含 `Dictionary<TKey, TValue>` 集合中某个项的键和值元素的副本，你可以通过 `Key` 属性和 `Value` 属性访问每个元素。这些元素是只读的；你不能使用它们来修改 `Dictionary<TKey, TValue>` 集合中的数据。

下面是一个示例，它将我家庭成员的年龄与他们的姓名关联起来，然后打印信息：

```
using System;
using System.Collections.Generic;
...
Dictionary<string, int> ages = new Dictionary<string, int>();
// fill the Dictionary
ages.Add("John", 57); // using the Add method
ages.Add("Diana", 57);
ages["James"] = 30; // using array notation
ages["Francesca"] = 27;
// iterate using a foreach statement
// the iterator generates a KeyValuePair item
Console.WriteLine("The Dictionary contains:");
foreach (KeyValuePair<string, int> element in ages)
{
    string name = element.Key;
    int age = element.Value;
    Console.WriteLine("Name: {0}, Age: {1}", name, age);
}
```

此程序的输出如下：

```
The Dictionary contains:
Name: John, Age: 57
Name: Diana, Age: 57
Name: James, Age: 30
Name: Francesca, Age: 27
```

> 注意 System.Collections.Generic 命名空间还包括 SortedDictionary<TKey, TValue> 集合类型。此类按键对集合进行排序以维护顺序。

## SortedList<TKey, TValue> 集合类

SortedList<TKey, TValue> 类与 Dictionary<TKey, TValue> 类非常相似，你可以使用它将键与值关联。主要区别在于键数组始终是排序的（毕竟它被称为 SortedList）！在大多数情况下，将数据插入 SortedList<TKey, TValue> 对象所需的时间比插入 SortedDictionary<TKey, TValue> 对象更长，但数据检索通常更快（或至少同样快），并且 SortedList<TKey, TValue> 类使用的内存更少。

当你将键/值对插入到 SortedList<TKey, TValue> 集合中时，键会被插入到键数组的正确索引处，以保持键数组排序。然后，值会被插入到值数组的相同索引处。SortedList<TKey, TValue> 类会自动确保键和值保持同步，即使在添加和删除元素时也是如此。这意味着你可以按任何顺序将键/值对插入到 SortedList<TKey, TValue> 中；它们始终根据键的值进行排序。

与 Dictionary<TKey, TValue> 类一样，SortedList<TKey, TValue> 集合不能包含重复的键。当你使用 foreach 语句遍历 SortedList<TKey, TValue> 时，你会收到一个 KeyValuePair<TKey, TValue> 项。但是，KeyValuePair<TKey, TValue> 项将按 Key 属性排序后返回。

下面是同一个示例，它将我家庭成员的年龄与他们的姓名关联起来，然后打印信息，但此版本已调整为使用 SortedList<TKey, TValue> 对象，而不是 Dictionary<TKey, TValue> 集合：

```
using System;
using System.Collections.Generic;
...
SortedList<string, int> ages = new SortedList<string, int>();
// fill the SortedList
ages.Add("John", 57); // using the Add method
ages.Add("Diana", 57);
ages["James"] = 30; // using array notation
ages["Francesca"] = 27;
// iterate using a foreach statement
// the iterator generates a KeyValuePair item
Console.WriteLine("The SortedList contains:");
foreach (KeyValuePair<string, int> element in ages)
{
    string name = element.Key;
    int age = element.Value;
    Console.WriteLine("Name: {0}, Age: {1}", name, age);
}
```

此程序的输出按我家庭成员的姓名字母顺序排序：

```
The SortedList contains:
Name: Diana, Age: 57
Name: Francesca, Age: 27
Name: James, Age: 30
Name: John, Age: 57
```

## HashSet<T> 集合类

HashSet<T> 类经过优化，用于执行集合操作，例如确定集合成员资格以及生成集合的并集和交集。

你使用 Add 方法将项插入到 HashSet<T> 集合中，并使用 Remove 方法删除项。但是，HashSet<T> 类的真正威力由 IntersectWith、UnionWith 和 ExceptWith 方法提供。这些方法修改 HashSet<T>



collection 以生成一个新集合，该集合要么与指定的 HashSet<T> 集合相交，要么与其并集，要么不包含其中的项。这些操作具有破坏性，因为它们会用新数据集覆盖原始 HashSet<T> 对象的内容。

你还可以使用 IsSubsetOf、IsSupersetOf、IsProperSubsetOf 和 IsProperSupersetOf 方法，确定一个 HashSet<T> 集合中的数据是否是另一个集合的超集或子集。这些方法返回一个布尔值，并且是非破坏性的。

在内部，HashSet<T> 集合作为哈希表存储，从而实现对项的快速查找。但是，大型 HashSet<T> 集合可能需要大量内存才能快速运行。

以下示例演示了如何填充 HashSet<T> 集合，并说明了如何使用 IntersectWith 方法查找两个集合中重叠的数据：

```
using System;
using System.Collections.Generic;
...
HashSet<string> employees = new HashSet<string>(new string[] { "Fred", "Bert", "Harry", "John" });
HashSet<string> customers = new HashSet<string>(new string[] { "John", "Sid", "Harry", "Diana" });

employees.Add("James");
customers.Add("Francesca");

Console.WriteLine("Employees:");
foreach (string name in employees)
{
    Console.WriteLine(name);
}

Console.WriteLine("");
Console.WriteLine("Customers:");
foreach (string name in customers)
{
    Console.WriteLine(name);
}

Console.WriteLine("\nCustomers who are also employees:");
customers.IntersectWith(employees);
foreach (string name in customers)
{
    Console.WriteLine(name);
}
}
```

此代码生成以下输出：

Employees:
Fred
Bert
Harry
John
James

Customers:
John
Sid
Harry
Diana
Francesca
Customers who are also employees:
John
Harry

注意 System.Collections.Generic 命名空间还提供 SortedSet<T> 集合类型，其操作方式与 HashSet<T> 类类似。正如名称所暗示的，主要区别在于数据按排序顺序维护。SortedSet<T> 和 HashSet<T> 类可以互操作；例如，你可以对 SortedSet<T> 集合与 HashSet<T> 集合取并集。

## 使用集合初始化器

前一部分的示例已向你展示了如何使用最适合该集合的方法向集合中添加单个元素（List<T> 集合的 Add、Queue<T> 集合的 Enqueue、Stack<T> 集合的 Push，等等）。你还可以在声明集合类型时使用类似于数组支持的语法对其进行初始化。例如，以下语句创建并初始化前面所示的 numbers List<int> 对象，演示了反复调用 Add 方法的替代方案：

```
List<int> numbers = new List<int>(){10, 9, 8, 7, 7, 6, 5, 10, 4, 3, 2, 1};
```

在内部，C# 编译器将此初始化转换为对 Add 方法的一系列调用。因此，你只能对实际支持 Add 方法的集合使用此语法。（Stack<T> 和 Queue<T> 类不支持。）

对于采用键/值对的更复杂集合（例如 Dictionary<TKey, TValue> 类），你可以使用索引器表示法为每个键指定一个值，如下所示：

```
Dictionary<string, int> ages = new Dictionary<string, int>()
{
    ["John"] = 53,
    ["Diana"] = 53,
    ["James"] = 26,
    ["Francesca"] = 23
};
```

如果你愿意，也可以在初始化器列表中将每个键/值对指定为匿名类型，如下所示：

```
Dictionary<string, int> ages = new Dictionary<string, int>()
{
    {"John", 53},
    {"Diana", 53},
    {"James", 26},
    {"Francesca", 23}
};
```

在这种情况下，每对中的第一项是键，第二项是值。为了使代码尽可能易读，我建议在初始化字典类型时尽可能使用索引器表示法。

## 查找方法、谓词和 Lambda 表达式

使用面向字典的集合（Dictionary<TKey, TValue>、SortedDictionary<TKey, TValue> 和 SortedList<TKey, TValue>），你可以通过指定要查找的键来快速查找值，并可以使用数组表示法访问该值，如前面的示例所示。其他支持非键随机访问的集合（例如 List<T> 和 LinkedList<T> 类）不支持数组表示法，而是提供 Find 方法来定位项。

对于这些类，Find 方法的参数是一个谓词，用于指定要使用的搜索条件。谓词的形式是一个方法，它检查集合中的每个项，并返回一个布尔值，指示该项是否匹配。在 Find 方法的情况下，一旦找到第一个匹配项，就会返回相应的项。请注意，List<T> 和 LinkedList<T> 类还支持其他方法，例如 FindLast（返回最后一个匹配对象），而 List<T> 类还提供 FindAll 方法（返回所有匹配对象的 List<T> 集合）。

指定谓词的最简单方法是使用 Lambda 表达式。Lambda 表达式是返回方法的表达式。这听起来有点奇怪，因为迄今为止你在 C# 中遇到的大多数表达式实际上都返回一个值。如果你熟悉 Haskell 等函数式编程语言，那么你可能对这个概念很熟悉。如果你不熟悉，也不用担心。Lambda 表达式并不特别复杂，在你习惯了新的语法后，你会发现它们非常有用。

> 注意 如果你想了解有关使用 Haskell 进行函数式编程的更多信息，请访问 Haskell 编程语言网站 http://www.haskell.org/haskellwiki/Haskell。

第 3 章“编写方法和应用作用域”解释了，典型的方法由四个元素组成：返回类型、方法名、参数列表和方法体。Lambda 表达式包含其中两个元素：参数列表和方法体。Lambda 表达式不定义方法名，返回类型（如果有）是根据使用 Lambda 表达式的上下文推断的。在 Find 方法的情况下，谓词依次处理集合中的每个项；谓词的主体必须检查该项，并根据其是否匹配搜索条件返回 true 或 false。以下示例演示了 List<Person> 集合上的 Find 方法（以粗体突出显示），其中 Person 是一个结构体。Find 方法返回列表中 ID 属性设置为 3 的第一个项：

```
struct Person
{
    public int ID { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
}
...
// Create and populate the personnel list
List<Person> personnel = new List<Person>()
{
    new Person() { ID = 1, Name = "John", Age = 53 },
    new Person() { ID = 2, Name = "Sid", Age = 28 },
    new Person() { ID = 3, Name = "Fred", Age = 34 },
    new Person() { ID = 4, Name = "Paul", Age = 22 },
};
```

```
// Find the member of the list that has an ID of 3
Person match = personnel.Find((Person p) => { return p.ID == 3; });
Console.WriteLine("ID: {0}; Name: {1}; Age: {2}", match.ID, match.Name, match.Age);
```

此代码生成的输出如下：

ID: 3
Name: Fred
Age: 34

在对 Find 方法的调用中，`(Person p) => { return p.ID == 3; }` 参数是实际执行工作的 Lambda 表达式。它包含以下语法项：

- **用括号括起来的参数列表** 与常规方法一样，如果你定义的方法（如前面的示例所示）不接受参数，仍然必须提供括号。在 Find 方法的情况下，谓词会依次获得集合中的每个项，并将该项作为参数传递给 Lambda 表达式。
- **=> 运算符** 这向 C# 编译器指示这是一个 Lambda 表达式。
- **方法体** 此处所示的示例非常简单，只包含一条语句，该语句返回一个布尔值，指示参数中指定的项是否匹配搜索条件。但是，Lambda 表达式可以包含多条语句，你可以按照自己觉得最易读的方式对其进行格式化。只需记住在每条语句后添加分号，就像在普通方法中一样。

> **重要** 你还在第 3 章中了解到，`=>` 运算符用于定义表达式体方法。令人困惑的是，这是 `=>` 运算符的一种重载用法。尽管存在一些概念上的相似之处，但表达式体方法和 Lambda 表达式在语义（和功能）上截然不同；你不应将它们混淆。

严格来说，Lambda 表达式的主体可以是包含多条语句的方法体，也可以是单个表达式。如果 Lambda 表达式的主体仅包含单个表达式，则可以省略大括号和分号（但仍需要分号来完成整个语句）。此外，如果表达式只接受一个参数，则可以省略围绕参数的括号。最后，在许多情况下，你实际上可以省略参数的类型



因为编译器可以从调用 lambda 表达式的上下文中推断出这些信息。之前所示的 Find 语句的简化形式如下（这更易于阅读和理解）：

```
Person match = personnes.Find(p => p.ID == 3);
```

> 注意 Stack<T>、Queue<T> 和 HashSet<T> 集合类不支持搜索，尽管你可以通过使用 Contains 方法来测试哈希集中是否包含某个项目。

## Lambda 表达式的形式

Lambda 表达式是非常强大的构造，随着你深入 C# 编程，你会越来越频繁地遇到它们。这些表达式本身可以采用一些微妙不同的形式。Lambda 表达式最初是一种称为 lambda 演算的数学记法的一部分，它提供了一种描述函数的记法。（你可以将函数视为返回值的方法。）尽管 C# 在其实现 lambda 表达式时扩展了 lambda 演算的语法和语义，但许多原始原则仍然适用。以下是一些示例，展示了 C# 中可用的不同形式的 Lambda 表达式：

```
x => x * x // A simple expression that returns the square of its parameter
// The type of parameter x is inferred from the context.

x => { return x * x ; } // Semantically the same as the preceding
// expression, but using a C# statement block as
// a body rather than a simple expression.

(int x) => x / 2 // A simple expression that returns the value of the
// parameter divided by 2.
// The type of parameter x is stated explicitly.

() => folder.StopFolding(0) // Calling a method
// The expression takes no parameters.
// The expression might or might not
// return a value.

(x, y) => { x++; return x / y; } // Multiple parameters; the compiler
// infers the parameter types.
// The parameter x is passed by value, so
// the effect of the ++ operation is
// local to the expression.

(ref int x, int y) => { x++; return x / y; } // Multiple parameters
// with explicit types.
// Parameter x is passed by
// reference, so the effect of
// the ++ operation is permanent.
```

总结一下，以下是你应该了解的 Lambda 表达式的一些特性：

- 如果 Lambda 表达式带有参数，则在 `=>` 运算符左侧的括号中指定它们。如果省略参数类型，C# 编译器将从 Lambda 表达式的上下文中推断其类型。如果希望 Lambda 表达式能够在本地以外更改参数值，可以按引用传递参数（使用 `ref` 关键字），但不建议这样做。

- Lambda 表达式可以返回值，但返回类型必须与相应的委托匹配。

- Lambda 表达式的主体可以是简单表达式，也可以是由多个语句、方法调用、变量定义和其他代码项组成的 C# 代码块。

- 在 Lambda 表达式方法中定义的变量在方法结束时会超出作用域。

- Lambda 表达式可以访问和修改在定义 Lambda 表达式时处于作用域内的 Lambda 表达式外部的所有变量。使用此功能时要非常小心！

## Lambda 表达式和匿名方法

Lambda 表达式在 C# 3.0 版中添加到 C# 语言。C# 2.0 版引入了匿名方法，它们可以执行类似的任务，但不够灵活。添加匿名方法主要是为了让你可以定义委托而无需创建命名方法；你只需在方法名称的位置提供方法主体的定义，如下所示：

```
this.stopMachinery += delegate { folder.StopFolding(0); };
```

你也可以将匿名方法作为参数传递，代替委托，如下所示：

```
control.Add(delegate { folder.StopFolding(0); });
```

每当引入匿名方法时，必须使用 `delegate` 关键字作为前缀。此外，所需的任何参数都在 `delegate` 关键字后面的括号中指定，如以下示例所示：

```
control.Add(delegate(int param1, string param2)
{
    /* code that uses param1 and param2 */ ...
});
```

与匿名方法相比，Lambda 表达式提供了更简洁、更自然的语法，并且它们贯穿于 C# 的许多更高级的方面，如本书后续章节中所示。一般来说，你应该在代码中使用 Lambda 表达式而不是匿名方法。

## 比较数组和集合

以下是数组和集合之间重要差异的摘要：

- 数组实例具有固定大小，不能增长或缩小。集合可以根据需要动态调整自身大小。
- 数组可以有多个维度。集合是线性的。但是，集合中的项本身可以是集合，因此你可以将集合的集合模拟为多维数组。
- 你使用索引在数组中存储和检索项。并非所有集合都支持此表示法。例如，要在 List<T> 集合中存储项，请使用 Add 或 Insert 方法，并使用 Find 方法检索项。
- 许多集合类提供 ToArray 方法，该方法创建并填充包含集合中项的数组。项被复制到数组中，但不会从集合中删除。此外，这些集合提供可以直接从数组填充集合的构造函数。

在下一个练习中，你将把第 10 章开发的卡牌游戏转换为使用集合而不是数组。

## 使用集合实现卡牌游戏

- 1. 启动 Microsoft Visual Studio 2022（如果尚未运行）。
- 2. 打开 Cards 解决方案，它位于你的文档文件夹中的 \Microsoft Press\VCSBS\Chapter 18\Cards 文件夹中。

  此项目包含第 10 章项目的更新版本，该版本使用数组发放一手手牌。PlayingCard 类已修改为将卡片的值和花色作为只读属性公开。
- 3. 在代码和文本编辑器窗口中显示 Pack.cs 文件。将以下 using 指令添加到文件顶部。

  using System.Collections.Generic;
- 4. 在 Pack 类中，将 cardPack 二维数组的定义更改为 Dictionary<Suit, List<PlayingCard>> 对象，如下所示（粗体部分）：

  class Pack
  {
      ...
      private Dictionary<Suit, List<PlayingCard>> cardPack;
      ...
  }

原始应用程序使用二维数组表示一副牌。此代码使用 Dictionary 集合替换数组，其中键指定花色，值是该花色中的卡片列表。

- 5. 找到 Pack 构造函数。修改此构造函数中的第一条语句，以将 cardPack 变量实例化为新的 Dictionary 集合而不是数组，如下所示（粗体部分）：

```
public Pack()
{
    this.cardPack = new Dictionary<Suit, List<PlayingCard>>(NumSuits);
    ...
}
```

虽然 Dictionary 集合在添加项时会自动调整大小，但如果集合不太可能改变大小，则可以在实例化时指定初始大小。这有助于优化内存分配（尽管如果超过此大小，Dictionary 集合仍然可以增长）。在此示例中，Dictionary 集合将包含四个列表的集合（每个花色一个列表），因此分配了四个项的空间（NumSuits 是值为 4 的常量）。

- 6. 在外层 for 循环中，声明一个名为 cardsInSuit 的 List<PlayingCard> 集合对象，其大小足以容纳每个花色中的卡片数量（使用 CardsPerSuit 常量），如下所示（粗体部分）：

```
public Pack()
{
    this.cardPack = new Dictionary<Suit, List<PlayingCard>>(NumSuits);
    for (Suit suit = Suit.Clubs; suit <= Suit.Spades; suit++)
    {
        List<PlayingCard> cardsInSuit = new List<PlayingCard>(CardsPerSuit);
        for (Value value = Value.Two; value <= Value.Ace; value++)
        {
            ...
        }
    }
}
```

- 7. 更改内层 for 循环中的代码，以将新的 PlayingCard 对象添加到此集合而不是数组中，如以下代码中所示（粗体部分）：

```
for (Suit suit = Suit.Clubs; suit <= Suit.Spades; suit++)
{
    List<PlayingCard> cardsInSuit = new List<PlayingCard>(CardsPerSuit);
    for (Value value = Value.Two; value <= Value.Ace; value++)
    {
        cardsInSuit.Add(new PlayingCard(suit, value));
    }
}
```





8. 在内部 for 循环之后，将 List 对象添加到 cardPack Dictionary 集合中，将 suit 变量的值指定为此项的键：

```
for (Suit suit = Suit.Clubs; suit <= Suit.Spades; suit++)
{
    List<PlayingCard> cardsInSuit = new List<PlayingCard>(CardsPerSuit);
    for (Value value = Value.Two; value <= Value.Ace; value++)
    {
        cardsInSuit.Add(new PlayingCard(suit, value));
    }
    this.cardPack.Add(suit, cardsInSuit);
}
```

9. 查找 DealCardFromPack 方法。

此方法从牌组中随机选取一张牌，将其从牌组中移除，并返回该牌。选择牌的逻辑无需更改，但方法末尾从数组中检索牌的语句必须更新为改用 Dictionary 集合。此外，必须修改从数组中移除牌的代码（该牌现已发出）；您需要在列表中查找该牌，然后将其从列表中移除。要定位该牌，请使用 Find 方法并指定一个谓词，该谓词用于查找具有匹配值的牌。谓词的参数应为 PlayingCard 对象（列表包含 PlayingCard 项）。

更新后的语句出现在第二个 while 循环的右大括号之后，如以下代码中加粗所示：

```
public PlayingCard DealCardFromPack()
{
    Suit suit = (Suit)randomCardSelector.Next(NumSuits);
    while (this.IsSuitEmpty(suit))
    {
        suit = (Suit)randomCardSelector.Next(NumSuits);
    }
    Value value = (Value)randomCardSelector.Next(CardsPerSuit);
    while (this.IsCardAlreadyDealt(suit, value))
    {
        value = (Value)randomCardSelector.Next(CardsPerSuit);
    }
    List<PlayingCard> cardsInSuit = this.cardPack[suit];
    PlayingCard card = cardsInSuit.Find(c => c.CardValue == value);
    cardsInSuit.Remove(card);
    return card;
}
```

10. 定位 IsCardAlreadyDealt 方法。

此方法通过检查数组中的相应元素是否已设置为 null 来确定牌是否已发出。您需要修改此方法，以确定具有指定值的牌是否存在于 cardPack Dictionary 集合中特定花色的列表中。

要确定 List<T> 集合中是否存在某项，请使用 Exists 方法。此方法与 Find 类似，它将谓词作为参数。谓词会依次接收集合中的每一项，如果项匹配某些指定条件，则应返回 true，否则返回 false。在此示例中，List<T> 集合包含 PlayingCard 对象，Exists 谓词的条件应在传入具有与传递给 IsCardAlreadyDealt 方法的参数匹配的花色和值的 PlayingCard 项时返回 true。

按以下示例中加粗所示更新该方法：

```
private bool IsCardAlreadyDealt(Suit suit, Value value)
{
    List<PlayingCard> cardsInSuit = this.cardPack[suit];
    return (cardsInSuit.Exists(c => c.CardSuit == suit && c.CardValue == value));
}
```

- 11. 在“代码和文本编辑器”窗口中显示 Hand.cs 文件。将以下 using 指令添加到文件顶部的列表中：

```
using System.Collections.Generic;
```

- 12. Hand 类当前使用名为 cards 的数组来保存手牌中的扑克牌。将 cards 变量的定义修改为 List<PlayingCard> 集合，并注释掉定义 playingCardCount 变量的语句，如下所示（加粗部分）：

```
class Hand
{
    public const int HandSize = 13;
    private List<PlayingCard> cards = new List<PlayingCard>(HandSize);
    // private int playingCardCount = 0;
    ...
}
```

playingCardCount 变量之前用作手牌数组的索引。此变量现在已不再需要。

- 13. 查找 AddCardToHand 方法。

此方法当前检查手牌是否已满；如果未满，则将参数提供的牌添加到 playingCardCount 变量指定的索引处的 cards 数组中。更新此方法以改用 List<PlayingCard> 集合的 Add 方法。

此更改还消除了显式跟踪集合中包含多少张牌的需求，因为您可以改用 cards 集合的 Count 属性。因此，从类中删除 playingCardCount 变量，并修改检查手牌是否已满的 if 语句，使其引用 cards 集合的 Count 属性。

完成的方法应如下所示，更改部分已加粗突出显示：

```
public void AddCardToHand(PlayingCard cardDealt)
{
    if (this.cards.Count >= HandSize)
    {
        throw new ArgumentException("Too many cards");
    }
    this.cards.Add(cardDealt);
}
```

- 14. 在 **“调试”** 菜单上，选择 **“开始调试”** 以生成并运行应用程序。

- 15. 当“卡牌游戏”窗体出现时，选择 **“发牌”**。

> **注意** “发牌”按钮位于命令栏上。您可能需要展开命令栏才能显示该按钮。

- 16. 验证牌是否已发出，并且已填充的手牌与之前显示的一样。然后再次选择 **“发牌”** 以生成另一组随机手牌。以下图片显示了正在运行的应用程序：

![](img/9e8943a8ec32fe260d556824a524bdf0_493_0.png)

- 17. 返回 Visual Studio 2022 并停止调试。

## 摘要

在本章中，您学习了如何使用一些常用的集合类来存储和访问数据。特别是，您学习了如何使用泛型集合类来创建类型安全的集合。您还学习了如何创建 lambda 表达式以在集合中查找特定项。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行，并转到第 19 章，“枚举集合”。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到保存对话框，请选择“是”并保存项目。

## 快速参考

| 要执行的操作 | 操作方法 |
| :--- | :--- |
| 创建新集合 | 使用集合类的构造函数。例如：<br>`List<PlayingCard> cards = new List<PlayingCard>();` |
| 向集合添加项 | 对于列表、哈希集和面向字典的集合，根据需要使用 Add 或 Insert 方法。对于 Queue<T> 集合，使用 Enqueue 方法。对于 Stack<T> 集合，使用 Push 方法。例如：<br>`HashSet<string> employees = new HashSet<string>(); employees.Add("John");`<br>`LinkedList<int> data = new LinkedList<int>(); data.AddFirst(101);`<br>`Stack<int> numbers = new Stack<int>(); numbers.Push(99);` |
| 从集合中移除项 | 对于列表、哈希集和面向字典的集合，使用 Remove 方法。对于 Queue<T> 集合，使用 Dequeue 方法。对于 Stack<T> 集合，使用 Pop 方法。例如：<br>`HashSet<string> employees = new HashSet<string>(); employees.Remove("John");`<br>`LinkedList<int> data = new LinkedList<int>(); data.Remove(101);`<br>`Stack<int> numbers = new Stack<int>(); int item = numbers.Pop();` |
| 查找集合中的元素数量 | 使用 Count 属性。例如：<br>`List<PlayingCard> cards = new List<PlayingCard>(); ... int nofCards = cards.Count;` |
| 在集合中定位项 | 对于面向字典的集合，使用数组表示法。对于列表，使用 Find 方法。例如：<br>`Dictionary<string, int> ages = new Dictionary<string, int>(); ages.Add("John", 47); int johnAge = ages["John"];`<br>`List<Person> personnel = new List<Person>(); Person match = personnel.Find(p => p.ID == 3);` |
| 遍历集合中的元素 | 使用 for 语句或 foreach 语句。例如：<br>`LinkedList<int> numbers = new LinkedList<int>(); for (LinkedListNode<int> node = numbers.First; node is not null; node = node.Next) { int number = node.Value; Console.WriteLine(number); }`<br>`foreach (int number in numbers) { Console.WriteLine(number); }` |

## 枚举集合

完成本章后，您将能够：

- 手动定义可用于遍历集合中元素的枚举器。
- 通过创建迭代器自动实现枚举器。
- 提供其他迭代器，以不同顺序遍历集合中的元素。

第 10 章，“使用数组”和第 18 章，“使用集合”展示了如何使用数组和集合类来保存数据序列或集合。第 10 章还详细介绍了 foreach 语句，您可以使用该语句逐个访问（遍历）集合中的元素。在前几章中，您使用 foreach 语句作为访问数组或集合内容的快速便捷方式，但现在是时候深入了解该语句的实际工作原理了。当您定义自己的集合类时，此主题变得很重要，本章将介绍如何使集合可枚举。

### 遍历集合中的元素

第 10 章介绍了使用 foreach 语句列出简单数组中项的示例。

```
int[] pins = { 9, 3, 7, 2 };
foreach (int pin in pins)
{
    Console.WriteLine(pin);
}
```

foreach 构造提供了一种优雅的机制，可大大简化您需要编写的代码，但仅在特定情况下可用：您只能使用 foreach 遍历可枚举集合。什么是可枚举集合？简短的回答是：它是实现 System.Collections.IEnumerable 接口的集合。

> **注意** 请记住，C# 中的所有数组都是 System.Array 类的实例。System.Array 类是实现 IEnumerable 接口的集合类。





IEnumerable 接口包含一个名为 GetEnumerator 的单一方法：
IEnumerator GetEnumerator();

GetEnumerator 方法应返回实现 System.Collections.IEnumerator 接口的枚举器对象。枚举器对象用于逐个访问（枚举）集合中的元素。IEnumerator 接口指定了以下属性和方法：

```
object Current { get; }
bool MoveNext();
void Reset();
```

将枚举器视为指向列表中元素的指针。最初，指针指向第一个元素之前。你调用 MoveNext 方法将指针移动到列表中的下一个（第一个）项。如果还有另一项，MoveNext 方法返回 true；否则返回 false。你使用 Current 属性来访问当前指向的项，并使用 Reset 方法将指针返回到列表中第一个项之前。通过使用集合的 GetEnumerator 方法创建枚举器，反复调用 MoveNext 方法，并使用枚举器检索 Current 属性的值，你可以一次一个地向前遍历集合中的元素。foreach 语句所做的正是此操作。因此，如果你想创建自己的可枚举集合类，必须在集合类中实现 IEnumerable 接口，并提供由集合类的 GetEnumerator 方法返回的 IEnumerator 接口实现。

> Important 乍一看，很容易混淆 IEnumerable 和 IEnumerator 接口，因为它们的名称非常相似。请务必不要混淆它们。

你可能已经注意到，IEnumerator 接口的 Current 属性表现出非类型安全的行为，因为它返回的是 object 而不是特定类型。不过，你应该会很高兴地知道，Microsoft .NET 类库还提供了泛型 IEnumerator<T> 接口，其 Current 属性返回的是 T 而不是 object。同样，还有一个 IEnumerable<T> 接口，包含一个返回 Enumerator<T> 对象的 GetEnumerator 方法。这两个接口都定义在 System.Collections.Generic 命名空间中。如果你要为 .NET 2.0 或更高版本构建应用程序，在定义可枚举集合时，应使用这些泛型接口，而不是非泛型版本。

## 手动实现枚举器

在以下练习中，你将定义一个实现泛型 IEnumerator<T> 接口的类，并为第 17 章“泛型简介”中演示的二叉树类创建一个枚举器。

第 17 章说明了遍历二叉树并显示其内容是多么容易。因此，你可能会认为定义一个以相同顺序检索二叉树中每个元素的枚举器是一件简单的事。遗憾的是，你会弄错。主要问题是，在定义枚举器时，你必须记住当前在结构中的位置，以便后续对 MoveNext 方法的调用可以适当更新位置。递归算法（例如遍历二叉树时使用的算法）不适合以易于访问的方式在方法调用之间维护状态信息。出于这个原因，你将首先将二叉树中的数据预处理为更合适的数据结构（队列），并枚举该数据结构。当然，这种技巧对遍历二叉树元素的用户是隐藏的！

## 创建 TreeEnumerator 类

- 1. 启动 Microsoft Visual Studio 2022（如果尚未运行）。

- 2. 打开 BinaryTree 解决方案，它位于你文档文件夹中的 \Microsoft Press\VCSBS\Chapter 19\ BinaryTree 文件夹中。此解决方案包含你在第 17 章中创建的 BinaryTree 项目的工作副本。你将向此项目添加一个新类，用于为 BinaryTree 类实现枚举器。

- 3. 在“解决方案资源管理器”中，选择 BinaryTree 项目。然后，打开“项目”菜单并选择“添加类”以打开“添加新项 — BinaryTree”对话框。

- 4. 在中间窗格中，选择“类”模板，在“名称”框中键入 TreeEnumerator.cs，然后选择“添加”。

TreeEnumerator 类将为 Tree<TItem> 对象生成枚举器。为确保类是类型安全的，你必须提供类型参数并实现 IEnumerator<T> 接口。此外，类型参数必须是该类枚举的 Tree<TItem> 对象的有效类型，因此必须约束为实现 IComparable<TItem> 接口。（BinaryTree 类要求树中的项目提供用于排序比较的手段。）

- 5. 在显示 TreeEnumerator.cs 文件的“代码和文本编辑器”窗口中，修改 TreeEnumerator 类的定义以满足这些要求，如以下示例中的粗体所示：

```
class TreeEnumerator<TItem> : IEnumerator<TItem> where TItem : IComparable<TItem>
{
}
```

> Note Visual Studio 将显示一些警告和错误消息，因为 IEnumerator 接口期望你实现尚未添加的某些方法和属性。你将很快定义这些项，因此可以忽略这些消息。

- 6. 将以下代码中粗体显示的三个私有变量添加到 TreeEnumerator<TItem> 类中：

```
class TreeEnumerator<TItem> : IEnumerator<TItem> where TItem : IComparable<TItem>
{
    private Tree<TItem> currentData = null!;
    private TItem currentItem = default(TItem)!;
    private Queue<TItem> enumData = null!;
}
```

currentData 变量将用于保存对正在枚举的树的引用，currentItem 变量将保存 Current 属性返回的值。你将用从树节点中提取的值填充 enumData 队列，MoveNext 方法将依次从此队列中返回每个项。

> Note default 关键字将在本节稍后标题为“初始化使用类型参数定义的变量”的侧边栏中解释。

- 7. 向 TreeEnumerator<TItem> 类添加一个接受名为 data 的 Tree<TItem> 参数的构造函数。在构造函数体中，添加将 currentData 变量初始化为 data 的语句，如以下粗体所示：

```
class TreeEnumerator<TItem> : IEnumerator<TItem> where TItem : IComparable<TItem>
{
    ...
    public TreeEnumerator(Tree<TItem> data)
    {
        this.currentData = data;
    }
}
```

- 8. 向 TreeEnumerator<TItem> 类添加名为 populate 的以下私有方法，紧跟在构造函数之后：

```
class TreeEnumerator<TItem> : IEnumerator<TItem> where TItem : IComparable<TItem>
{
    ...
    public TreeEnumerator(Tree<TItem> data)
    {
        this.currentData = data;
    }

    private void populate(Queue<TItem> enumQueue, Tree<TItem> tree)
    {
        if (tree.LeftTree is not null)
        {
            populate(enumQueue, tree.LeftTree);
        }

        enumQueue.Enqueue(tree.NodeData);

        if (tree.RightTree is not null)
        {
            populate(enumQueue, tree.RightTree);
        }
    }
}
```

此方法遍历二叉树，将其中包含的数据添加到队列中。使用的算法与第 17 章中描述的 Tree<TItem> 类中的 WalkTree 方法使用的算法类似。主要区别在于，该方法不是将 NodeData 值追加到字符串，而是将这些值存储在队列中。

- 9. 返回到 TreeEnumerator<TItem> 类的定义。在类声明中，将鼠标悬停在文本 IEnumerator<TItem> 上。在出现的下拉上下文菜单中（带有灯泡图标），选择“显式实现所有成员”。这将为 IEnumerator<TItem> 接口和 IEnumerator 接口中的方法生成存根，并将其添加到类的末尾。它还为 IDisposable 接口生成 Dispose 方法。

> Note IEnumerator<TItem> 接口继承自 IEnumerable 和 IDisposable 接口，这就是为什么它们的方法也会出现。事实上，仅属于 IEnumerator<TItem> 接口的项是泛型 Current 属性。MoveNext 和 Reset 方法属于非泛型 IEnumerator 接口。第 14 章“使用垃圾回收和资源管理”描述了 IDisposable 接口。

- 10. 检查已生成的代码。属性和方法的主体包含一个默认实现，仅抛出 NotImplementedException 异常。你将在以下步骤中替换此代码。

- 11. 更新 MoveNext 方法的主体，并用此处粗体显示的代码替换 throw new NotImplementedException() 语句：

```
bool IEnumerator.MoveNext()
{
    if (this.enumData is null)
    {
        this.enumData = new Queue<TItem>();
        populate(this.enumData, this.currentData);
    }

    if (this.enumData.Count > 0)
    {
        this.currentItem = this.enumData.Dequeue();
        return true;
    }

    return false;
}
```

枚举器的 MoveNext 方法的目的有两方面。第一次调用时，它初始化枚举器使用的数据并推进到要返回的第一个数据。（在第一次调用 MoveNext 之前，Current 属性返回的值是未定义的，并且



应该导致异常）。在此情况下，初始化过程包括实例化队列，然后调用 populate 方法以填充从树中提取的数据的队列。

对 MoveNext 方法的后续调用会遍历数据项，直到不再有数据项，将项出队直到队列为空，如本示例所示。请记住，MoveNext 并不实际返回数据项；这是 Current 属性的目的。MoveNext 所做的只是更新枚举器中的内部状态（即，currentItem 变量的值被设置为从队列中提取的数据项），以供 Current 属性使用，如果有下一个值则返回 true，否则返回 false。

- 12. 修改泛型 Current 属性的 get 访问器的定义，并用以下粗体显示的代码替换表达式体成员：

```
Item IEnumerator<TItem>.Current
{
    get
    {
        if (this.enumData is null)
        {
            throw new InvalidOperationException("Use MoveNext before calling Current");
        }
        return this.currentItem;
    }
}
```

> Important 请确保将代码添加到 Current 属性的正确实现中。保留非泛型版本 System.Collections.IEnumerator.Current，使用其默认实现，该实现会引发 NotImplementedException 异常。

Current 属性会检查 enumData 变量，以确保已调用 MoveNext。（在首次调用 MoveNext 之前，此变量将为 null。）如果不是这种情况，该属性会引发 InvalidOperationException。这是 .NET 应用程序用来指示当前状态无法执行操作的常规机制。如果已调用 MoveNext，则它会更新 currentItem 变量，因此 Current 属性只需返回该变量中的值即可。

- 13. 找到 IDisposable.Dispose 方法。将以下代码中粗体显示的 throw new NotImplementedException(); 语句注释掉。枚举器不使用任何需要显式释放的资源，因此此方法不需要执行任何操作。但是，它仍必须存在。有关 Dispose 方法的详细信息，请参阅第 14 章。

```
void IDisposable.Dispose()
{
    // throw new NotImplementedException();
}
```

- 14. 生成解决方案，如果报告任何错误，请更正它们。

## 初始化使用类型参数定义的变量

你应该已经注意到，定义并初始化 currentItem 变量的语句使用了 default 关键字：

```
private TItem currentItem = default(TItem);
```

currentItem 变量是使用类型参数 TItem 定义的。在编写和编译程序时，可能不知道将替换 TItem 的实际类型；此问题仅在执行代码时才得到解决。这使得很难指定应如何初始化变量。

诱惑是将其设置为 null。但是，如果替换 TItem 的类型是值类型，则这是非法赋值。（不能将值类型设置为 null，只能将引用类型设置为 null。）同样，如果你将其设置为 0，期望类型是数值类型，那么如果实际使用的类型是引用类型，这也是非法的。

还有其他可能性。例如，TItem 可以是 Boolean。default 关键字解决了此问题。用于初始化变量的值将在执行语句时确定。如果 TItem 是引用类型，default(TItem) 返回 null；如果 TItem 是数值类型，default(TItem) 返回 0；如果 TItem 是 Boolean，default(TItem) 返回 false。如果 TItem 是结构，则结构中的各个字段将以相同的方式初始化。（引用字段设置为 null，数值字段设置为 0，布尔字段设置为 false。）

## 实现 IEnumerable 接口

在以下练习中，你将修改二叉树类以实现 IEnumerable<T> 接口。GetEnumerator 方法将返回 TreeEnumerator<TItem> 对象。

### 在 Tree<TItem> 类中实现 IEnumerable<TItem> 接口

- 1. 在“解决方案资源管理器”中，双击文件 Tree.cs，在“代码和文本编辑器”窗口中显示 Tree<TItem> 类。

- 2. 修改 Tree<TItem> 类的定义，使其实现 IEnumerable<TItem> 接口，如以下代码中粗体所示：

```
public class Tree<TItem> : IEnumerable<TItem> where TItem : IComparable<TItem>
```

请注意，约束始终放在类定义的末尾。

> Note 与 TreeEnumerator 类一样，你会收到一些错误消息和警告，因为 IEnumerable 接口期望某些你尚未定义的方法和属性。暂时可以忽略这些消息。

- 3. 将鼠标悬停在类定义中的 IEnumerable<TItem> 接口上。在出现的下拉上下文菜单中，选择“显式实现所有成员”。这将生成 IEnumerable<TItem>.GetEnumerator 和 IEnumerable.GetEnumerator 方法的实现，并将其添加到类中。（实现非泛型 IEnumerable 接口方法是因为泛型 IEnumerable<TItem> 接口继承自 IEnumerable。）

- 4. 在类的末尾附近找到泛型 IEnumerable<TItem>.GetEnumerator 方法。修改 GetEnumerator() 方法的主体，替换现有的 throw 语句，如以下示例中粗体所示：

```
IEnumerable<TItem> IEnumerable<TItem>.GetEnumerator()
{
    return new TreeEnumerator<TItem>(this);
}
```

GetEnumerator 方法的目的是构建用于遍历集合的枚举器对象。在此情况下，你只需使用树中的数据构建一个新的 TreeEnumerator<TItem> 对象即可。

> Note 请确保保留非泛型 GetEnumerator 方法及其默认实现。

- 5. 生成解决方案。更正报告的任何错误，并在必要时重新生成解决方案。你将使用 foreach 语句遍历二叉树并显示其内容来测试修改后的 Tree<TItem> 类。

## 测试枚举器

- 1. 在“解决方案资源管理器”中，右键单击 BinaryTree 解决方案，指向“添加”，然后选择“新建项目”。

- 2. 选择“控制台应用程序”模板，将项目命名为 EnumeratorTest，并将位置设置为“文档”文件夹中的 \\Microsoft Visual C#\\Step by Step\\Chapter 19\\BinaryTree。然后选择 .NET 6.0 框架，并选择“创建”。

- 3. 在“解决方案资源管理器”中右键单击 EnumeratorTest 项目，然后选择“设为启动项目”。

- 4. 在“项目”菜单上，选择“添加项目引用”。

- 5. 在“引用管理器 – EnumeratorTest”对话框的左窗格中，展开“项目”节点并选择“解决方案”。在中间窗格中，选择 BinaryTree 项目。然后选择“确定”。

BinaryTree 程序集将出现在“解决方案资源管理器”中 EnumeratorTest 项目的依赖项列表中，位于“依赖项”节点下的“项目”文件夹中。

- 6. 在显示 Program 类的“代码和文本编辑器”窗口中，将以下 using 指令添加到文件顶部：

```
using BinaryTree;
```

- 7. 将以下代码中粗体显示的语句添加到 Main 方法，以替换此方法中的现有代码。这些语句将创建并填充一个整数二叉树：

```
static void Main(string[] args)
{
    Tree<int> tree = new Tree<int>(10);
    tree.Insert(5);
    tree.Insert(11);
    tree.Insert(3);
    tree.Insert(-12);
    tree.Insert(22);
    tree.Insert(0);
    tree.Insert(-4);
    tree.Insert(-8);
    tree.Insert(10);
}
```

- 8. 添加一个 foreach 语句，如以下粗体所示，用于枚举树的内容并显示结果：

```
static void Main(string[] args)
{
    ...
    foreach (int item in tree)
    {
        Console.WriteLine(item);
    }
}
```

- 9. 在“调试”菜单上，选择“启动但不调试”。

  程序运行并按以下序列显示值：

```
-12, -8, 0, 5, 5, 10, 10, 11, 14, 15
```

- 10. 按 Enter 键返回到 Visual Studio 2022。

## 使用迭代器实现枚举器

如你所见，使集合可枚举的过程可能会变得复杂，并且可能容易出错。为了简化操作，C# 提供了迭代器，可以自动完成此过程中的大部分工作。

迭代器是生成有序值序列的代码块。迭代器实际上不是可枚举类的成员；相反，它指定枚举器应使用的返回值序列。换句话说，迭代器只是枚举序列的描述，C# 编译器可以使用该描述来创建自己的枚举器。这个概念需要稍加思考才能正确理解，因此请考虑以下简单示例。





## 简单迭代器

以下 BasicCollection<T> 类说明了实现迭代器的原则。该类使用 List<T> 对象来保存数据，并提供 FillList 方法来填充此列表。还要注意，BasicCollection<T> 类实现了 IEnumerable<T> 接口。GetEnumerator 方法是通过使用迭代器实现的：

```
using System;
using System.Collections.Generic;
using System.Collections;

class BasicCollection<T> : IEnumerable<T>
{
    private List<T> data = new List<T>();

    public void FillList(params T[] items)
    {
        foreach (var datum in items)
        {
            data.Add(datum);
        }
    }

    IEnumerable<T> IEnumerable<T>.GetEnumerator()
    {
        foreach (var datum in data)
        {
            yield return datum;
        }
    }

    IEnumerator IEnumerable.GetEnumerator()
    {
        // Not implemented in this example
        throw new NotImplementedException();
    }
}
```

GetEnumerator 方法看似简单直接，但值得仔细审视。首先要注意的是，它似乎并不返回 IEnumerator<T> 类型。相反，它遍历 data 数组中的项，逐一返回每个项。关键点在于使用 yield 关键字。该关键字指示每次迭代应返回的值。如果有帮助，你可以将 yield 语句视为暂时停止方法，并将值传回给调用方。当调用方需要下一个值时，GetEnumerator 方法将从中断处继续，循环并产生下一个值。最终，数据耗尽，循环结束，GetEnumerator 方法终止。此时，迭代完成。

请记住，这并非通常意义上的普通方法。GetEnumerator 方法中的代码定义了一个迭代器。编译器使用此代码生成 IEnumerator<T> 类的实现，其中包含 Current 方法和 MoveNext 方法。此实现与 GetEnumerator 方法指定的功能完全匹配。你实际上看不到此生成的代码（除非反编译包含已编译代码的程序集），但为了所带来的便利性和减少需要编写的代码，这是一笔小小的代价。你可以以通常方式调用迭代器生成的枚举器，如以下代码块所示，该代码块显示刘易斯·卡罗尔的诗歌《荒诞诗》第一行中的单词：

```
BasicCollection<string> bc = new BasicCollection<string>();
bc.FillList("Twas", "brillig", "and", "the", "slithy", "toves");
foreach (string word in bc)
{
    Console.WriteLine(word);
}
```

此代码仅按以下顺序输出 bc 对象的内容：

Twas, brillig, and, the, slithy, toves

如果你想提供替代的迭代机制以不同顺序呈现数据，可以实现额外的属性，这些属性实现 IEnumerable 接口并使用迭代器来返回数据。例如，此处所示的 BasicCollection<T> 类的 Reverse 属性，以逆序发出列表中的数据：

```
class BasicCollection<T> : IEnumerable<T>
{
    ...
    public IEnumerable<T> Reverse
    get
    {
        for (int i = data.Count - 1; i >= 0; i--)
        {
            yield return data[i];
        }
    }
}
```

可以按以下方式调用此属性：

```
BasicCollection<string> bc = new BasicCollection<string>();
bc.FillList("Twas", "brillig", "and", "the", "slithy", "toves");
foreach (string word in bc.Reverse)
{
    Console.WriteLine(word);
}
```

此代码以逆序输出 bc 对象的内容：

toves, slithy, the, and, brillig, Twas

## 使用迭代器为 Tree<TItem> 类定义枚举器

在下一个练习中，你将使用迭代器实现 Tree<TItem> 类的枚举器。与前一组练习不同，前一组练习要求 MoveNext 方法将树中的数据预处理为队列，而在此处，你可以定义一个使用更自然的递归机制来遍历树的迭代器，类似于第 17 章中讨论的 WalkTree 方法。

## 向 Tree<TItem> 类添加枚举器

- 1. 使用 Visual Studio 2022，打开位于文档文件夹中 \\Microsoft Press\\CSBS\\Chapter 19\\IterateBinaryTree 文件夹的 BinaryTree 解决方案。此解决方案包含你在第 17 章中创建的 BinaryTree 项目的另一份副本。

- 2. 在代码和文本编辑器窗口中打开 Tree.cs 文件。然后修改 Tree<TItem> 类的定义，使其实现 IEnumerable<TItem> 接口，如此处加粗所示：

```
public class Tree<TItem> : IEnumerable<TItem> where TItem : IComparable<TItem>
{
    ...
}
```

- 3. 将鼠标悬停在类定义中的 IEnumerable<TItem> 接口上。在出现的下拉上下文菜单中，选择“显式实现所有成员”以将 IEnumerable<TItem>.GetEnumerator 和 IEnumerable.GetEnumerator 方法添加到类的末尾。

- 4. 找到泛型 IEnumerable<TItem>.GetEnumerator 方法。按以下代码中加粗所示替换 GetEnumerator 方法的内容：

```
IEnumerator<TItem> IEnumerable<TItem>.GetEnumerator()
{
    if (this.LeftTree is not null)
    {
        foreach (TItem item in this.LeftTree)
        {
            yield return item;
        }
    }

    yield return this.NodeData;

    if (this.RightTree is not null)
    {
        foreach (TItem item in this.RightTree)
        {
            yield return item;
        }
    }
}
```

乍一看可能并不明显，但此代码遵循与你在第 17 章中用于列出二叉树内容的相同递归算法。如果 LeftTree 不为空，第一个 foreach 语句会隐式对其调用 GetEnumerator 方法（即你当前正在定义的方法）。此过程将持续，直到找到没有左子树的节点。此时，NodeData 属性中的值会被 yield，并且以同样的方式检查右子树。当右子树耗尽时，过程会回溯到父节点，输出父节点的 NodeData 属性并检查父节点的右子树。此操作将持续，直到整个树都被枚举且所有节点都已输出。

## 测试新的枚举器

- 1. 在解决方案资源管理器中，右键单击 BinaryTree 解决方案，指向“添加”，然后选择“现有项目”。

- 2. 在“添加现有项目”对话框中，移到 \\Microsoft Press\\VCSBS\\Chapter 19\\BinaryTree\\EnumeratorTest 文件夹，选择 EnumeratorTest 项目文件，然后选择“打开”。这是你之前在本章中为测试手动开发的枚举器而创建的项目。

- 3. 在解决方案资源管理器中右键单击 EnumeratorTest 项目，然后选择“设为启动项目”。

- 4. 在解决方案资源管理器中，展开 EnumeratorTest 项目的 Dependencies 文件夹，然后展开 Projects 文件夹。右键单击 BinaryTree 引用，然后选择“删除”。

- 5. 在“项目”菜单上，选择“添加项目引用”。

- 6. 在“引用管理器 – EnumeratorTest”对话框的左窗格中，展开 Projects 节点并选择 Solution。在中间窗格中，选择 BinaryTree 项目。然后选择“确定”。

> 注意 这三个步骤可确保 EnumeratorTest 项目引用正确版本的 BinaryTree 程序集。它应使用通过迭代器实现枚举器的程序集，而不是本章前一组练习中创建的版本。

- 7. 在代码和文本编辑器窗口中显示 EnumeratorTest 项目的 Program.cs 文件。

- 8. 审查 Program.cs 文件中的 Main 方法。回顾测试早期枚举器时，此方法会实例化一个 Tree<int> 对象，向其中填充一些数据，然后使用 foreach 语句显示其内容。

- 9. 生成解决方案，并在必要时更正任何错误。

- 10. 在“调试”菜单上，选择“启动但不调试”。程序将运行并以与之前相同的顺序显示值：-12, -8, 0, 5, 5, 10, 10, 11, 14, 15

- 11. 按 Enter 键并返回到 Visual Studio 2022。





## 摘要

在本章中，你了解了如何使用集合类实现 IEnumerable<T> 和 IEnumerator<T> 接口，以使应用程序能够遍历集合中的项。你还了解了如何使用迭代器实现枚举器。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行，并转到第 20 章，“解耦应用程序逻辑和处理事件”。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果出现保存对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行此操作 |
| :--- | :--- |
| 使集合类可枚举，从而支持 foreach 构造 | 实现 IEnumerable 接口并提供返回 IEnumerator 对象的 GetEnumerator 方法。例如：
public class Tree<TItem> : IEnumerable<TItem>
{
    ...
    IEnumerator<TItem> GetEnumerator()
    {
        ...
    }
} |
| 不使用迭代器实现枚举器 | 定义实现 IEnumerator 接口并提供 Current 属性和 MoveNext 方法（以及可选的 Reset 方法）的枚举器类。例如：
public class TreeEnumerator<TItem> : IEnumerator<TItem>
{
    ...
    Item Current
    {
        get
        {
            ...
        }
    }
    bool MoveNext()
    {
        ...
    }
} |
| 使用迭代器定义枚举器 | 实现枚举器以指示应返回哪些项（使用 yield 语句）以及以什么顺序返回。例如：
IEnumerator<TItem> GetEnumerator()
{
    for (...)
    {
        yield return ...
    }
} |

## 解耦应用程序逻辑和处理事件

完成本章后，你将能够：

- 声明委托类型以创建方法签名的抽象，并通过委托调用方法。
- 定义 lambda 表达式以指定委托要执行的代码。
- 使用事件启用通知。
- 了解 Windows 用户界面如何利用事件处理用户交互。
- 使用委托处理事件。

本书中的许多示例和练习都非常强调仔细定义类和结构以强制实施封装。这样一来，这些类型中方法的实现可以更改，而不会过度影响使用它们的应用程序。然而，有时不可能或不希望封装类型的全部功能。例如，类中方法的逻辑可能取决于哪个组件或应用程序调用该方法，而该组件或应用程序可能需要在其操作中执行一些特定于应用程序或组件的处理。但是，在构建此类类并实现其方法时，你可能不知道哪些应用程序和组件会使用它，并且需要避免在代码中引入可能限制类使用的依赖项。委托提供了理想的解决方案，使你能够完全将方法中的应用程序逻辑与调用它们的应用程序解耦。

C# 中的事件支持相关场景。你在本书练习中编写的大部分代码都假设语句按顺序执行。虽然这是最常见的情况，但你会发现有时需要中断正常的执行流程来执行另一项更重要的任务。完成该任务后，程序可以从中断处继续执行。

这种程序风格的经典示例是你在图形应用程序练习中一直在使用的通用 Windows 平台 (UWP) 窗体。窗体显示按钮和框等控件。当你单击按钮或在框中键入文本时，你期望窗体立即响应——这意味着应用程序必须暂时停止当前操作来处理你的输入。这种操作模式不仅适用于图形用户界面 (GUI)，也适用于任何必须紧急执行操作的应用程序——例如，如果核电站反应堆过热，则关闭反应堆。

为了处理这种类型的处理，运行时必须提供两件事：指示发生紧急情况的方法，以及在紧急事件发生时应运行的代码的指定方式。事件与委托结合，为你提供了可以用来实现遵循此方法的系统的基础结构。

## 理解委托

委托是对方法的引用。委托之所以得名，是因为它们在被调用时会将处理“委托”给引用的方法。委托是一个非常简单的概念，但具有极其强大的含义。让我来解释一下。

通常，当你编写调用方法的语句时，你会指定方法的名称（以及可能属于该方法的对象或结构）。从你的代码中可以清楚地看出你正在运行哪个方法以及何时运行它。请看下面调用 Processor 对象的 performCalculation 方法的简单示例（此方法的作用或 Processor 类的定义方式与此讨论无关）：

```
Processor p = new Processor();
p.performCalculation();
```

你可以将对方法的引用分配给委托，就像将 int 值分配给 int 变量一样。下一个示例创建一个名为 performCalculationDelegate 的委托，它引用 Processor 对象的 performCalculation 方法。我故意省略了声明委托的语句中的一些元素，因为理解概念比担心语法更重要。（你很快就会看到完整的语法。）

```
Processor p = new Processor();
delegate ... performCalculationDelegate ...;
performCalculationDelegate = p.performCalculation;
```

请记住，将方法引用分配给委托的语句不会在那个点运行该方法；方法名称后面没有括号，并且你不指定任何参数（如果方法接受参数的话）。这只是一个赋值语句。

将 Processor 对象的 performCalculation 方法的引用存储在委托中后，应用程序随后可以通过委托调用该方法，如下所示：

```
performCalculationDelegate();
```

这看起来像普通的方法调用。如果你不知道其他情况，看起来你可能实际上正在运行名为 performCalculationDelegate 的方法。但是，公共语言运行时 (CLR) 知道这是一个委托，因此它会检索委托引用的方法并运行它，而不是运行委托本身。稍后，你可以更改委托引用的方法，因此调用委托的语句每次执行时可能实际上会运行不同的方法。此外，委托一次可以引用多个方法（可以将其视为方法引用的集合）。当你调用委托时，它引用的所有方法都将运行。

注意 如果你熟悉 C++，委托类似于函数指针。但是，与函数指针不同，委托是完全类型安全的。你可以使委托仅引用与委托签名匹配的方法，并且不能调用不引用有效方法的委托。

## .NET 类库中的委托示例

Microsoft .NET 类库为其许多类型大量使用委托。两个示例在第 18 章“使用集合”中：List<T> 类的查找方法和存在方法。如你可能记得，这些方法搜索 List<T> 集合，要么返回匹配项，要么测试匹配项的存在。当 List<T> 类的设计者实现它时，他们完全不知道你的应用程序代码中什么实际上构成匹配，因此他们让你通过以谓词形式提供自己的代码来定义该匹配。谓词实际上只是一个恰好返回布尔值的委托。

以下代码应该帮助你回忆如何使用查找方法（以粗体显示）：

```
struct Person
{
    public int ID { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
}

List<Person> personnel = new List<Person>()
{
    new Person() { ID = 1, Name = "John", Age = 53 },
    new Person() { ID = 2, Name = "Sid", Age = 28 },
    new Person() { ID = 3, Name = "Fred", Age = 34 },
    new Person() { ID = 4, Name = "Paul", Age = 22 }
};

...

// Find the member of the List that has an ID of 3
Person match = personnel.Find(p => p.ID == 3);
```

List<T> 类公开的其他使用委托执行其操作的方法示例包括 Average、Max、Min、Count 和 Sum。这些方法将 Func 委托作为参数。Func 委托引用返回值（函数）的方法。在以下示例中，Average 方法用于计算 personnel 集合中项的平均年龄（Func<T> 委托只是返回集合中每个项的 Age 字段中的值），Max 方法用于确定 ID 最高的项，Count 方法计算 Age 值在 30 到 39 之间（包含）的项数。

```
double averageAge = personnel.Average(p => p.Age);
Console.WriteLine($"Average age is {averageAge}");
...
```





```
int id = personnel.Max(p => p.ID);
Console.WriteLine("Highest ID is {0}");
...
int thirties = personnel.Count(p => p.Age >= 30 && p.Age <= 39);
Console.WriteLine("Number of people in their thirties is {0}", thirties);
```

这段代码生成以下输出：

```
Average age is 34.25
Person with highest ID is 4
Number of people in their thirties is 1
```

在本书余下的章节中，你将遇到许多这些及其他由 .NET 类库使用的委托类型的示例。你也可以定义自己的委托。要充分理解何时以及为何可能想要这样做，最好的方法是看到它们实际运行，因此接下来，你将通过一个示例进行实践。

## Func<T, ...> 和 Action<T, ...> 委托类型

List<T> 类的 Average、Max、Count 及其他方法所采用的参数实际上是一个 Func<T, TResult> 委托。类型参数指的是传递给委托的参数的类型和返回值的类型。对于文中所示的 List<Person> 类的 Average、Max 和 Count 方法，第一个类型参数 T 是列表中数据的类型（Person 结构体），而 TResult 类型参数则由委托使用的上下文决定。在以下示例中，TResult 的类型是 int，因为 Count 方法返回的值应为整数：

```
int thirties = personnel.Count(p => p.Age >= 30 && p.Age <= 39);
```

因此，在此示例中，Count 方法所期望的委托类型是 Func<Person, int>。

这一点可能看起来有些学术化，因为编译器会根据 List<T> 的类型自动生成委托，但值得熟悉这种惯用法，因为它在 .NET 类库中反复出现。事实上，System 命名空间定义了一整套 Func 委托类型，从用于不接受参数的函数的 Func<TResult> 到用于接受 16 个参数的函数的 Func<T1, T2, T3, T4, ..., T16, TResult>。如果你发现自己正在创建与这种模式匹配的自定义委托类型，则应考虑改用合适的 Func 委托类型。你将在第 21 章“使用查询表达式查询内存中数据”中再次遇到 Func 委托类型。

与 Func 一起，System 命名空间还定义了一系列 Action 委托类型。Action 委托用于引用执行操作而不返回值（void 方法）的方法。同样，提供了一系列 Action 委托类型，范围从 Action<T>（指定接受单个参数的委托）到 Action<T1, T2, T3, T4, ..., T16>。

## 自动化工厂场景

假设你正在为自动化工厂编写控制系统。工厂包含众多不同的机器，每台机器在工厂制造的产品生产中执行不同的任务——成型和折叠金属板、将板材焊接在一起、给板材喷漆，等等。每台机器均由专业供应商构建和安装。所有机器均由计算机控制，每个供应商都提供了一组可用于控制其机器的函数。你的任务是将机器使用的不同系统集成到单个控制程序中。你决定专注的一个方面是提供一种关闭所有机器的方法——如果需要，可以快速关闭！

每台机器都有其自身独特的计算机控制过程（及函数）用于安全关闭，如下所示：

- StopFolding(); // Folding and shaping machine
- FinishWelding(); // Welding machine
- PaintOff(); // Painting machine

## 不使用委托实现工厂控制系统

在控制程序中实现关闭功能的一种简单方法如下：

```
class Controller
{
    // Fields representing the different machines
    private FoldingMachine folder;
    private WeldingMachine welder;
    private PaintingMachine painter;
    ...
    public void ShutDown()
    {
        folder.StopFolding();
        welder.FinishWelding();
        painter.PaintOff();
    }
    ...
}
```

虽然这种方法可行，但其可扩展性和灵活性不高。如果工厂购买新机器，你必须修改此代码，因为 Controller 类和管理机器的代码是紧密耦合的。

## 使用委托实现工厂

虽然每个方法的名称不同，但它们都具有相同的“形状”：不接受参数，也不返回值。（稍后你将考虑如果不是这种情况会发生什么，所以请耐心等待。）每个方法的一般格式如下：

```
void methodName();
```

这时委托就派上用场了。你可以使用与这种形状匹配的委托来引用任何机器关闭方法。你可以这样声明委托：

```csharp
delegate void stopMachineryDelegate();
```

请注意以下几点：

- 你使用 delegate 关键字。
- 你指定返回类型（本示例中为 void）、委托名称（stopMachineryDelegate）以及任何参数（此例中没有参数）。

声明委托后，你可以创建其实例，并使用 += 复合赋值运算符使其引用匹配的方法。你在控制器类的构造函数中执行此操作，如下所示：

```csharp
class Controller
{
    delegate void stopMachineryDelegate(); // the delegate type
    private stopMachineryDelegate stopMachinery; // an instance of the delegate
    ...
    public Controller()
    {
        this.stopMachinery += folder.StopFolding;
    }
    ...
}
```

需要花些时间才能习惯这种语法。你将方法添加到委托中——请记住，此时你并未实际调用该方法。+ 运算符在与委托一起使用时被重载以具有这种新含义。（你将在第 22 章“运算符重载”中了解更多关于运算符重载的内容。）请注意，你只需指定方法名称，不包括任何括号或参数。

在未初始化的委托上使用 += 运算符是安全的。它会自动初始化。或者，你可以使用 new 关键字显式用单个特定方法初始化委托，如下所示：

```csharp
this.stopMachinery = new stopMachineryDelegate(folder.StopFolding);
```

你可以通过调用委托来调用该方法，如下所示：

```csharp
public void ShutDown()
{
    this.stopMachinery();
    ...
}
```

调用委托所使用的语法与调用方法相同。如果委托引用的方法接受任何参数，你应此时在括号之间指定它们。

注意 如果你尝试调用未初始化且未引用任何方法的委托，将会引发 NullReferenceException 异常。

使用委托的一个重要优势是它可以同时引用多个方法。你只需使用 += 运算符将方法添加到委托中，如下所示：

```
public Controller()
{
    this.stopMachinery += folder.StopFolding;
    this.stopMachinery += welder.FinishWelding;
    this.stopMachinery += painter.PaintOff;
}
```

在 Controller 类的 Shutdown 方法中调用 this.stopMachinery() 会自动依次调用每个方法。Shutdown 方法不需要知道有多少台机器或方法名称是什么。

你可以使用 – 复合赋值运算符从委托中删除方法，如下所示：

```
this.stopMachinery -= folder.StopFolding;
```

当前方案在 Controller 构造函数中将机器方法添加到委托中。要使 Controller 类完全独立于各种机器，你需要将 stopMachineryDelegate 类型设为公共，并提供一种方法，使 Controller 外部的类能够向委托添加方法。你有几种选择：

- 将 stopMachinery 委托变量设为公共：
  public stopMachineryDelegate stopMachinery;

- 将 stopMachinery 委托变量保持私有，但创建读/写属性以提供对它的访问：
  private stopMachineryDelegate stopMachinery;
  ...
  public stopMachineryDelegate StopMachinery
  {
      get => this.stopMachinery;
      set => this.stopMachinery = value;
  }

- 通过实现单独的 Add 和 Remove 方法来提供完全封装。Add 方法将方法作为参数并将其添加到委托中，而 Remove 方法从委托中删除指定的方法。（请注意，你通过使用委托类型将方法作为参数指定。）
  public void Add(stopMachineryDelegate stopMethod) => this.stopMachinery += stopMethod;
  public void Remove(stopMachineryDelegate stopMethod) => this.stopMachinery -= stopMethod;





面向对象纯粹主义者可能会选择添加/移除方法。但是，其他方法也是可行的替代方案，并且经常使用，这就是为什么它们在这里展示。

无论你选择哪种技术，都应该从 Controller 构造函数中删除将机器方法添加到委托的代码。然后你可以像这样实例化 Controller 和表示其他机器的对象（此示例使用添加/移除方法）：

```
Controller control = new Controller();
FolderMachine folder = new FolderMachine();
WeldingMachine welder = new WeldingMachine();
PaintingMachine painter = new PaintingMachine();
...
control.Add(folder.StopFolding);
control.Add(welder.FinishWelding);
control.Add(painter.PaintOff);
...
control.ShutDown();
...
```

## 声明和使用委托

在接下来的练习中，你将完成一个应用程序，它是名为 Wide World Importers 的公司系统的一部分，该公司进口和销售建筑材料和工具。你将要处理的应用程序让客户能够浏览 Wide World Importers 当前库存的商品并为这些商品下订单。该应用程序包含一个表单，显示当前可用的商品，以及一个列出客户已选商品的窗格。当客户想要下订单时，她可以在表单上选择 Checkout 按钮。然后处理订单，并清空窗格。

目前，当客户下订单时，会发生多个操作：

- 向客户请求付款。
- 检查订单中的商品，如果其中任何商品受年龄限制（例如电动工具），则会审计和跟踪订单详细信息。
- 为运输目的生成发货单。此发货单包含订单摘要。

审计和运输流程的逻辑与结账逻辑独立，尽管这些流程发生的顺序无关紧要。此外，未来其中任何元素都可能被修改，并且随着业务情况或法规要求的变化，结账操作可能需要额外的处理。因此，将付款和结账逻辑与审计和运输流程解耦是可取的，以便使维护和升级更加容易。

你将首先检查应用程序，了解它目前如何未能实现此目标。然后你将修改应用程序的结构，以消除结账逻辑与审计和运输逻辑之间的依赖关系。

## 检查 Wide World Importers 应用程序

- 如果 Microsoft Visual Studio 2022 未运行，请启动它。
- 打开 Delegates 解决方案，它位于你的文档文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 20\\ Delegates 文件夹中。
- 在“调试”菜单上，选择“开始调试”

项目生成并运行。将出现一个表单，显示可用商品，以及一个显示订单详细信息的面板（初始为空）。该应用在可水平滚动的 GridView 控件中显示商品。

- 选择一个或多个商品，然后选择 Add 将其添加到购物篮中。请务必至少选择一个受年龄限制的商品。

当你添加商品时，它会出现在右侧的 Order Details 窗格中。如果多次添加相同商品，数量会每次递增。（此版本的应用程序未实现从购物篮中移除商品的功能。）应用程序使用的货币取决于你的区域设置。我位于英国，因此以下图像中显示的值为英镑。但是，如果你位于美国，则会看到美元值。

![](img/9e8943a8ec32fe260d556824a524bdf0_517_0.png)

- 在 Order Details 窗格中，选择 Checkout。

将出现一条消息，指示订单已下单。订单会获得一个唯一 ID，并且该 ID 与订单价值一起显示。

![](img/9e8943a8ec32fe260d556824a524bdf0_518_0.png)

- 选择 Close 以关闭消息。然后返回到 Visual Studio 2022 环境并停止调试。
- 在“解决方案资源管理器”中，展开 Delegates 项目节点，然后打开 Package.appxmanifest 文件。

包清单编辑器将出现。

- 在包清单编辑器中，选择“打包”选项卡。

注意 Package Name 字段中的值。它采用全局唯一标识符 (GUID) 的形式。

- 使用文件资源管理器，浏览到 %USERPROFILE%\AppData\Local\Packages\yyy\LocalState，其中 yyy 是以你在上一步中记下的 GUID 开头的标识符值。这是 Wide World Importers 应用程序的本地文件夹。你应该会看到两个文件：
  - audit-nnnnnn.xml（其中 nnnnnn 是先前显示的订单 ID）此文件由应用的审计组件生成。
  - dispatch-nnnnnn.txt（同样，nnnnnn 是先前显示的订单 ID）此文件是由运输组件生成的发货单。

> 注意 如果没有 audit-nnnnnn.xml 文件，则表示你下订单时未选择任何受年龄限制的商品。在这种情况下，请切换回应用程序并创建一个包含一个或多个受年龄限制商品的新订单。

- 在 Visual Studio 中打开 audit-nnnnnn.xml 文件。此文件包含订单中受年龄限制商品的列表，以及订单编号和日期。该文件采用 XML 格式，应类似于此：

![](img/9e8943a8ec32fe260d556824a524bdf0_518_1.png)

- 检查列表，然后在 Visual Studio 中关闭文件。
- 在记事本中打开 dispatch-nnnnnn.txt 文件。此文件包含订单摘要，列出订单 ID 和值。这是一个普通文本文件，应类似于此：

![](img/9e8943a8ec32fe260d556824a524bdf0_519_0.png)

- 关闭记事本，返回到 Visual Studio 2022，并停止调试。
- 在 Visual Studio 中，请注意解决方案包含以下项目：
  - **委托** 此项目包含应用程序本身。MainPage.xaml 文件定义用户界面，应用程序逻辑包含在 MainPage.xaml.cs 文件中。
  - **审计服务** 此项目包含实现审计流程的组件。它打包为类库，包含一个名为 Auditor 的单一类。该类公开一个名为 AuditToOrder 的公共方法，用于检查订单，如果订单包含任何受年龄限制的商品，则生成 audit-nnnnnn.xml 文件。
  - **交付服务** 此项目包含执行运输逻辑的组件，打包为类库。运输功能包含在 Shipper 类中，它提供一个名为 ShipOrder 的公共方法，用于处理运输流程并生成发货单。

> 注意 你可以查看 Auditor 和 Shipper 类中的代码，但在此应用程序中没有必要完全理解这些组件的内部工作原理。

  - **数据类型** 此项目包含其他项目使用的数据类型。Product 类定义应用程序显示的产品详细信息，产品数据保存在 ProductsDataSource 类中。（应用程序当前使用一小组硬编码的产品。在生产系统中，此信息将从数据库或 Web 服务中检索。）Order 和 OrderItem 类实现订单的结构；每个订单包含一个或多个订单项。

- 在 Delegates 项目中，在“代码和文本编辑器”窗口中显示 MainPage.xaml.cs 文件，并检查此文件中的私有字段和 MainPage 构造函数。重要元素如下：

```
...
private Auditor auditor = null;
private Shipper shipper = null;

public MainPage()
{
    ...
    this.auditor = new Auditor();
    this.shipper = new Shipper();
}
```

auditor 和 shipper 字段包含对 Auditor 和 Shipper 类实例的引用，构造函数实例化这些对象。

- 找到 CheckoutButtonClicked 方法。当用户选择 Checkout 按钮下订单时，此方法将运行。前几行如下：

```
private void CheckoutButtonClicked(object sender, RoutedEventArgs e)
{
    try
    {
        // Perform the checkout processing
        if (this.requestPayment())
        {
            this.auditor.AuditOrder(this.order);
            this.shipper.ShipOrder(this.order);
        }
        ...
    }
    ...
}
```

此方法实现结账处理。它向客户请求付款，然后调用 auditor 对象的 AuditOrder 方法，接着调用 shipper 对象的 ShipOrder 方法。将来所需的任何其他业务逻辑都可以在此处添加。

此方法中其余的代码（if 语句之后）涉及管理用户界面：向用户显示消息框并清空 Order Details 窗格。

> 注意 为简单起见，此应用程序中的 requestPayment 方法目前仅返回 true 以指示已收到付款。在现实世界中，此方法将执行完整的付款处理和验证。

尽管该应用程序按广告所述运行，但 Auditor 和 Shipper 组件与结账处理紧密集成。如果这些组件更改，则需要更新应用程序。同样，如果你需要将其他逻辑纳入结账流程（可能由其他组件执行），则需要修改应用程序的这部分。





在下一个练习中，你将了解如何将结账操作的业务处理与应用程序解耦。结账处理仍然需要调用 Auditor 和 Shipper 组件，但必须足够可扩展，以便轻松添加其他组件。你将通过创建名为 CheckoutController 的组件来实现这一点。CheckoutController 组件将实现结账流程的业务逻辑，并公开一个委托，使应用程序能够指定哪些组件和方法应包含在此流程中。CheckoutController 组件将使用该委托调用这些方法。

## 创建 CheckoutController 组件

- 1. 在“解决方案资源管理器”中，右键单击 Delegates 解决方案，指向“添加”，然后选择“新建项目”。

注意 请确保选择 Delegates 解决方案，而不是 Delegates 项目。

- 2. 在“添加新项目”对话框中，将模板选择器设置为 C#、Windows 和 UWP。选择“类库(通用 Windows)”模板，然后选择“下一步”。

![](img/9e8943a8ec32fe260d556824a524bdf0_521_0.png)

- 3. 在“配置新项目”对话框中，在 **“项目名称”** 框中键入 **CheckoutService**。将 **“位置”** 设置为文档文件夹下的 **\\Microsoft Press\\VCS\\S\\Chapter 20\\Delegates** 文件夹，然后选择 **“创建”**。

- 4. 在“新建通用 Windows 平台项目”对话框中，接受 **“目标版本”** 和 **“最低版本”** 的默认值，然后选择 **“确定”**。

- 5. 在“解决方案资源管理器”中，展开 **CheckoutService** 项目，右键单击文件 **Class1.cs**，然后选择 **“重命名”**。将文件名更改为 **CheckoutController.cs**，然后按 **Enter**。出现提示时，允许 Visual Studio 将所有对 **Class1** 的引用重命名为 **CheckoutController**。

- 6. 右键单击 **CheckoutService** 项目中的 **“引用”** 节点，然后选择 **“添加引用”**。

- 7. 在“引用管理器 – CheckoutService”对话框的左侧窗格中，选择 **“解决方案”**。在中间窗格中，选择 **DataTypes** 项目。然后选择 **“确定”**。

**CheckoutController** 类将使用在 **DataTypes** 项目中定义的 **Order** 类。

- 8. 在显示 CheckoutController.cs 文件的“代码和文本编辑器”窗口中，将以下 using 指令添加到文件顶部的列表中：

```
using DataTypes;
```

- 9. 将名为 CheckoutDelegate 的公共委托类型添加到 CheckoutController 类中，如下面的粗体所示：

```
public class CheckoutController
{
    public delegate void CheckoutDelegate(Order order);
}
```

你可以使用此委托类型来引用接受 Order 参数且不返回结果的方法。这恰好与 Auditor 和 Shipper 类的 AuditOrder 和 ShipOrder 方法的签名匹配。

- 10. 基于此委托类型添加名为 CheckoutProcessing 的公共委托，如下所示：

```
public class CheckoutController
{
    public delegate void CheckoutDelegate(Order order);
    public CheckoutDelegate CheckoutProcessing = null;
}
```

- 11. 在“代码和文本编辑器”窗口中显示 Delegates 项目的 MainPage.xaml.cs 文件，并找到 requestPayment 方法（位于文件末尾）。从 MainPage 类中剪切此方法。

- 12. 返回到 CheckoutController.cs 文件，并将 requestPayment 方法粘贴到 CheckoutController 类中，如下面的粗体所示：

```csharp
public class CheckoutController
{
    public delegate void CheckoutDelegate(Order order);
    public CheckoutDelegate CheckoutProcessing = null;

    private bool requestPayment()
    {
        // Payment processing goes here
        // Payment logic is not implemented in this example
        // Simply return true to indicate payment has been received
        return true;
    }
}
```

- 13. 将此处粗体显示的 StartCheckoutProcessing 方法添加到 CheckoutController 类中：

```csharp
public class CheckoutController
{
    public delegate void CheckoutDelegate(Order order);
    public CheckoutDelegate CheckoutProcessing = null;

    private bool requestPayment()
    {
        ...
    }

    public void StartCheckoutProcessing(Order order)
    {
        // Perform the checkout processing
        if (this.requestPayment())
        {
            if (this.CheckoutProcessing is not null)
                this.CheckoutProcessing(order);
        }
    }
}
```

此方法提供了之前由 MainPage 类的 CheckoutButtonClicked 方法实现的结账功能。它请求付款，然后检查 CheckoutProcessing 委托。如果此委托不为 null（它引用一个或多个方法），则它会调用该委托。此委托引用的任何方法都将在此点运行。

- 14. 在“解决方案资源管理器”中，在 Delegates 项目中，右键单击“引用”节点，然后选择“添加引用”。

- 15. 在“引用管理器 – Delegates”对话框的左侧窗格中，选择“解决方案”。在中间窗格中，选择 CheckoutService 项目。（保持其他项目也处于选中状态。）然后选择“确定”。

- 16. 返回到 Delegates 项目的 MainPage.xaml.cs 文件，并将以下 using 指令添加到文件顶部的列表中：

```
using CheckoutService;
```

- 17. 将名为 checkoutController 的类型为 CheckoutController 的私有变量添加到 MainPage 类，并将其初始化为 null，如下面的粗体所示：

```
public ... class MainPage : ...
{
    ...
    private Auditor auditor = null;
    private Shipper shipper = null;
    private CheckoutController checkoutController = null;
    ...
}
```

- 18. 找到 MainPage 构造函数。在创建 Auditor 和 Shipper 组件的语句之后，实例化 CheckoutController 组件，如下面的粗体所示：

```
public MainPage()
{
    ...
    this.auditor = new Auditor();
    this.shipper = new Shipper();
    this.checkoutController = new CheckoutController();
}
```

- 19. 在你刚刚输入的语句之后，将以下粗体显示的语句添加到构造函数中：

```
public MainPage()
{
    ...
    this.checkoutController = new CheckoutController();
    this.checkoutController.CheckoutProcessing += this.auditor.AuditOrder;
    this.checkoutController.CheckoutProcessing += this.shipper.ShipOrder;
}
```

此代码将 Auditor 和 Shipper 对象的 AuditOrder 和 ShipOrder 方法的引用添加到 CheckoutController 对象的 CheckoutProcessing 委托中。

- 20. 找到 CheckoutButtonClicked 方法。在 try 块中，将执行结账处理的代码（if 语句块）替换为此处粗体显示的语句：

```
private void CheckoutButtonClicked(object sender, RoutedEventArgs e)
{
    try
    {
        // Perform the checkout processing
        this.checkoutController.StartCheckoutProcessing(this.order);
        // Display a summary of the order
    }
    ...
}
```

你现在已将结账逻辑与此结账流程使用的组件解耦。MainPage 类中的业务逻辑指定了 CheckoutController 应该使用哪些组件。

## 测试应用程序

- 1. 在 **“调试”** 菜单上，选择 **“开始调试”** 以生成并运行应用程序。

- 2. 当 Wide World Importers 窗体出现时，选择一些项目（包括至少一个年龄受限项目），然后选择 **“结账”**。

- 3. 当“订单已下”消息出现时，记下订单号，然后选择 **“关闭”**。

- 4. 切换到“文件资源管理器”，移动到 **%USERPROFILE%\\AppData\\Local\\Packages\\yyy\\LocalState** 文件夹，其中 *yyy* 是以前记下的应用程序 GUID 开头的标识符值。

- 5. 验证是否已创建新的 audit-*nnnnn*.xml 文件和 dispatch-*nnnnn*.txt 文件，其中 *nnnnn* 是标识新订单的数字。检查这些文件并验证它们是否包含订单的详细信息。

- 6. 返回到 Visual Studio 2022 并停止调试。

## Lambda 表达式和委托

到目前为止，你所看到的所有将方法添加到委托的示例都使用方法的名称。例如，在前面描述的自动化工厂场景中，你将 folder 对象的 StopFolding 方法添加到 stopMachinery 委托，如下所示：

```
this.stopMachinery += folder.StopFolding;
```

如果存在与委托签名匹配的便捷方法，这种方法非常有用。但是，如果 StopFolding 方法实际上具有以下签名，该怎么办：

```
void StopFolding(int shutDownTime); // Shut down in the specified number of seconds
```

此签名现在与 FinishWelding 和 PaintOff 方法的签名不同，因此不能使用同一委托来处理所有三个方法。该怎么办？解决此问题的一种方法是创建另一个调用 StopFolding 的方法，但该方法本身不采用任何参数，如下所示：

```
void FinishFolding()
{
    folder.StopFolding(0); // Shut down immediately
}
```





然后可以使用与之前相同的语法，将 FinishFolding 方法添加到 stopMachinery 委托中，以替代 StopFolding 方法：

```
this.stopMachinery += folder.FinishFolding;
```

当调用 stopMachinery 委托时，它会调用 FinishFolding，而 FinishFolding 又会调用 StopFolding 方法，并传入参数 0。

> 注意 FinishFolding 方法是适配器的经典示例——适配器是一种转换（或适配）方法以使其具有不同签名的方法。此模式非常常见，是 Erich Gamma、Richard Helm、Ralph Johnson 和 John Vlissides 所著书籍《设计模式：可复用面向对象软件的基础》（Addison-Wesley Professional，1994 年）中记录的一组模式之一。

在许多情况下，像这样的适配器方法很小，很容易在大量方法中淹没，尤其是在大型类中。此外，该方法不太可能被调用，除非是为了将 StopFolding 方法适配为委托使用。C# 为这种情况提供了 lambda 表达式。lambda 表达式在第 18 章中有所描述，本章前面也有更多示例。在工厂场景中，可以使用以下 lambda 表达式：

```
this.stopMachinery += () => folder.StopFolding(0);
```

当调用 stopMachinery 委托时，它会运行 lambda 表达式定义的代码，而该代码又会使用适当的参数调用 StopFolding 方法。

## 使用事件启用通知

你现在已经了解了如何声明委托类型、调用委托和创建委托实例。然而，这只是故事的一半。虽然可以使用委托间接调用任意数量的方法，但你仍然必须显式调用委托。

在许多情况下，当发生重大事件时，让委托自动运行会很有用。例如，在自动化工厂场景中，如果系统检测到机器过热，能够调用 stopMachinery 委托并停止设备可能至关重要。

.NET 库提供了事件，你可以使用事件来定义和捕获重要操作，并安排委托来处理情况。.NET 中的大多数类都公开了事件。UWP 应用中可放置在窗体上的大多数控件，以及 Windows 类本身，都使用事件来运行代码，例如，当用户选择按钮或在框中输入内容时。你也可以声明自己的事件。

## 声明事件

你在打算充当事件源的类中声明事件。_事件源_ 通常是监视其环境并在发生重大事件时引发事件的类。

在自动化工厂中，事件源可以是监视每台机器温度的类。如果温度监视类检测到机器已超过其热辐射边界（即变得过热），则会引发“机器过热”事件。

事件维护一个在引发时要调用的方法列表。这些方法有时称为订阅者。回到自动化工厂示例，这些方法应准备好处理“机器过热”事件并采取必要的纠正措施：关闭机器。

声明事件与声明字段类似。但是，因为事件旨在与委托一起使用，所以事件的类型必须是委托，并且必须在声明前加上 event 关键字。使用以下语法声明事件：

```
event delegateTypeName eventName;
```

作为示例，以下是来自自动化工厂场景的 StopMachineryDelegate 委托。它已重新定位到名为 TemperatureMonitor 的类，该类提供了与监视设备温度的各种电子探测器交互的接口。（与 Controller 类相比，这是事件更合理的位置。）

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    ...
}
```

可以像这样定义 MachineOverheating 事件，它将调用 stopMachineryDelegate：

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    public event StopMachineryDelegate MachineOverheating;
    ...
}
```

TemperatureMonitor 类中的逻辑（未显示）会根据需要引发 MachineOverheating 事件。（你将在即将到来的部分中了解如何引发事件。）此外，你是将方法添加到事件（这一过程称为订阅事件），而不是添加到事件所基于的委托。你将在下一部分了解事件的这一方面。

## 订阅事件

与委托类似，事件自带 += 运算符，你使用此运算符来订阅事件。在自动化工厂示例中，控制每台机器的软件可以安排在引发 MachineOverheating 事件时调用关闭方法，如下所示：

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    public event StopMachineryDelegate MachineOverheating;
    ...
}

TemperatureMonitor tempMonitor = new TemperatureMonitor();
...
tempMonitor.MachineOverheating += () => { folder.StopFolding(0); };
tempMonitor.MachineOverheating = welder.FinishWelding;
tempMonitor.MachineOverheating = painter.RainOff;
```

请注意，语法与向委托添加方法相同。你甚至可以使用 lambda 表达式进行订阅。当 tempMonitor.MachineOverheating 事件运行时，它将调用所有订阅的方法并关闭机器。

## 取消订阅事件

知道使用 += 运算符将委托附加到事件，你可能可以猜到使用 -= 运算符将委托从事件分离。调用 -= 运算符会从事件的内部委托集合中删除该方法。此操作通常称为取消订阅事件。

## 引发事件

可以通过像调用方法一样调用事件来引发事件。引发事件时，所有附加的委托都会按顺序被调用。例如，以下是带有私有 Notify 方法的 TemperatureMonitor 类，该方法引发 MachineOverheating 事件：

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    public event StopMachineryDelegate MachineOverheating;
    ...
    private void Notify()
    {
        if (this.MachineOverheating is not null)
        {
            this.MachineOverheating();
        }
    }
    ...
}
```

这是一种常见惯用法。`null` 检查是必要的，因为事件字段隐式为 null，只有在方法使用 `+=` 运算符订阅它时才会变为非 null。如果尝试引发 `null` 事件，你将得到 `NullReferenceException` 异常。如果定义事件的委托期望任何参数，则在引发事件时必须提供相应的参数。你将在稍后看到一些示例。

> 重要 事件具有一个非常有用的内置安全功能。公共事件（例如 `MouseOverEnter`）只能由定义它的类中的方法（即 `TemperatureMonitor` 类）引发。在类外部尝试引发事件会导致编译器错误。

## 了解用户界面事件

如前所述，用于构建 GUI 的 .NET 类和控件大量使用事件。例如，Button 类派生自 ButtonBase 类，继承了名为 `Click` 的公共事件，类型为 `RoutedEventHandler`。RoutedEventHandler 委托期望两个参数：引发事件的对象的引用，以及包含有关事件的其他信息的 RoutedEventArgs 对象：

```
public delegate void RoutedEventHandler(Object sender, RoutedEventArgs e);
```

Button 类如下所示：

```
public class ButtonBase:
{
    public event RoutedEventHandler Click;
    ...
}
```

```
public class Button: ButtonBase
{
    ...
}
```

当你在屏幕上选择按钮时，Button 类会自动引发 Click 事件。这种安排使为所选方法创建委托并将该委托附加到所需事件变得容易。

以下示例显示了包含名为 okay 的按钮的 UWP 窗体的代码，以及将 okay 按钮的 Click 事件连接到 okayClick 方法的代码：

```
partial class MainPage :
global::Windows.UI.Xaml.Controls.Page,
global::Windows.UI.Xaml.Controls.IComponentConnector,
global::Windows.UI.Xaml.Markup.IComponentConnector2
{
    ...
    public void Connect(int connectionId, object target)
```





```
{
    switch(connectionId)
    {
        case 1:
        {
            this.okay = (global::Windows.UI.Xaml.Controls.Button)(target);
            ...
            ((global::Windows.UI.Xaml.Controls.Button)this.okay).Click += this.okayClick;
            ...
        }
        break;
        default:
        break;
    }
    this._contentLoaded = true;
}
```

这段代码通常对你是隐藏的。当你在 Visual Studio 2022 中使用设计视图窗口，并在窗体的可扩展应用程序标记语言 (XAML) 描述中将 okay 按钮的 Click 属性设置为 okayClick 时，Visual Studio 2022 会为你生成这段代码。你所要做的就是在你可以访问的代码部分（在此示例中为 MainPage.xaml.cs 文件）的事件处理方法 okayClick 中编写应用程序逻辑：

```
public sealed partial class MainPage : Page
{
    ...
    private void okayClick(object sender, RoutedEventArgs e)
    {
        // your code to handle the Click event
    }
}
```

各种 GUI 控件生成的事件始终遵循相同的模式。事件是委托类型，其签名具有 void 返回类型和两个参数。第一个参数始终是事件的发送方（源），第二个参数始终是 EventArgs 参数（或派生自 EventArgs 的类）。

使用 sender 参数，你可以为多个事件复用单个方法。委托方法可以检查 sender 参数并相应地响应。例如，你可以使用同一方法来订阅两个按钮的 Click 事件。（将同一方法添加到两个不同的事件。）当事件引发时，方法中的代码可以检查 sender 参数以确定选择了哪个按钮。

## 使用事件

在上一个练习中，你修改了 Wide World Importers 应用程序，以将审核和发货逻辑与结账过程解耦。你构建的 CheckoutController 类使用委托调用审核和发货组件，并且对这些组件或正在运行的方法一无所知；这是创建 CheckoutController 对象并向委托添加适当引用的应用程序的责任。但是，组件在完成处理时能够提醒应用程序，并使应用程序能够执行任何必要的清理工作，这可能很有用。

起初，这可能听起来有点奇怪。当然，当应用程序调用 CheckoutController 对象中的委托时，该委托引用的方法会运行，并且应用程序仅在这些方法完成后才继续执行下一条语句。但情况不一定如此！第 24 章“通过执行异步操作来改善响应时间”演示了方法可以异步运行，当你调用一个方法时，它可能在执行继续到下一条语句之前尚未完成。这在 UWP 应用中尤其正确，因为长时间运行的操作在后台线程上执行，以使用户界面保持响应。

在 Wide World Importers 应用程序中，在 CheckoutButtonClicked 方法中，调用委托的代码后面跟着一条语句，该语句显示一个带有消息的对话框，指示订单已下单：

```
private void CheckoutButtonClicked(object sender, RoutedEventArgs e)
{
    try
    {
        // Perform the checkout processing
        this.checkoutController.StartCheckoutProcessing(this.order);

        // Display a summary of the order
        MessageDialog dlg = new MessageDialog(...);
        dlg.ShowAsync();
    }
    ...
}
```

实际上，无法保证委托方法执行的处理在对话框出现时已完成，因此该消息可能具有误导性。这时事件就非常有价值了。Auditor 和 Shipper 组件都可以发布应用程序订阅的事件。只有在组件完成处理时，才由组件引发此事件。当应用程序收到此事件时，它可以显示消息，并确信该消息现在是准确的。

在以下练习中，你将修改 Auditor 和 Shipper 类，以引发在它们完成处理时发生的事件。应用程序将为每个组件订阅该事件，并在事件发生时显示适当的消息。

## 向 CheckoutController 类添加事件

- 1. 返回 Visual Studio 2022 并显示 Delegates 解决方案。

- 2. 在 AuditService 项目中，在代码和文本编辑器窗口中打开 Auditor.cs 文件。

- 3. 向 Auditor 类添加名为 AuditingCompleteDelegate 的公共委托。此委托应指定一个方法，该方法接受名为 message 的 string 参数并返回 void。以下示例中粗体代码显示了此委托的定义：

```csharp
public class Auditor
{
    public delegate void AuditingCompleteDelegate(string message);
    ...
}
```

- 4. 在 Auditor 类的 AuditingCompleteDelegate 委托之后添加名为 AuditProcessingComplete 的公共事件。此事件应基于 AuditingCompleteDelegate 委托，如以下代码中粗体所示：

```csharp
public class Auditor
{
    public delegate void AuditingCompleteDelegate(string message);
    public event AuditingCompleteDelegate AuditProcessingComplete;
    ...
}
```

- 5. 找到 AuditOrder 方法。这是使用 CheckoutController 对象中的委托运行的方法。它调用另一个名为 doAuditing 的私有方法来实际执行审核操作。该方法如下所示：

```csharp
public void AuditOrder(Order order)
{
    this.doAuditing(order);
}
```

- 6. 向下滚动到 doAuditing 方法。此方法中的代码包含在 try/catch 块中；它使用 .NET 类库的 XML API 生成正在审核的订单的 XML 表示形式并将其保存到文件中。（此工作原理的确切细节超出了本书的范围）。

- 7. 在 catch 块之后，添加一个引发 AuditProcessingComplete 事件的 finally 块，如以下粗体所示：

```csharp
private async void doAuditing(Order order)
{
    List<OrderItem> ageRestrictedItems = findAgeRestrictedItems(order);
    if (ageRestrictedItems.Count > 0)
    {
        try
        {
            ...
        }
        catch (Exception ex)
        {
            ...
        }
        finally
        {
            if (this.AuditProcessingComplete is not null)
            {
                this.AuditProcessingComplete($"Audit record written for Order {order.OrderID}");
            }
        }
    }
}
```

- 8. 在 DeliveryService 项目中，在代码和文本编辑器窗口中打开 Shipper.cs 文件。

- 9. 向 Shipper 类添加名为 ShippingCompleteDelegate 的公共委托。此委托应指定一个方法，该方法接受名为 message 的 string 参数并返回 void。以下示例中粗体代码显示了此委托的定义：

```csharp
public class Shipper
{
    public delegate void ShippingCompleteDelegate(string message);
    ...
}
```

- 10. 向 Shipper 类添加名为 ShipProcessingComplete 的公共事件，该事件基于 ShippingCompleteDelegate 委托，如以下代码中粗体所示：

```csharp
public class Shipper
{
    public delegate void ShippingCompleteDelegate(string message);
    public event ShippingCompleteDelegate ShipProcessingComplete;
    ...
}
```

- 11. 找到 doShipping 方法，该方法执行发货逻辑。在方法中，在 catch 块之后，添加一个引发 ShipProcessingComplete 事件的 finally 块，如这里粗体所示：

```csharp
private async void doShipping(Order order)
{
    try
    {
        ...
    }
    catch (Exception ex)
    {
        ...
    }
    finally
    {
        if (this.ShipProcessingComplete is not null)
        {
            this.ShipProcessingComplete($"Dispatch note generated for Order {order.OrderID}");
        }
    }
}
```





- 12. 在 Delegates 项目中，在设计视图窗口中显示 MainPage.xaml 文件的布局。然后，在 XAML 窗格中，向下滚动到第一组 RowDefinition 项。XAML 代码如下：

```
<Grid Background="{StaticResource ApplicationPageBackgroundThemeBrush}">
    <Grid Margin="12,12,0,0" Loaded="MainPageLoaded">
        <Grid.RowDefinitions>
            <RowDefinition Height="auto"/>
            <RowDefinition Height="2*"/>
            <RowDefinition Height="auto"/>
            <RowDefinition Height="10*"/>
            <RowDefinition Height="auto"/>
            <RowDefinition Height="auto"/>
        </Grid.RowDefinitions>
    </Grid>
</Grid>
```

- 13. 将最后一个 RowDefinition 项的 Height 属性更改为 2*，如以下代码中粗体所示：

```
<Grid.RowDefinitions>
    ...
    <RowDefinition Height="10*"/>
    <RowDefinition Height="2*"/>
</Grid.RowDefinitions>
```

此布局更改在表单底部留出了一点空间。当 Auditor 和 Shipper 组件引发事件时，你将使用此空间显示从它们接收的消息。第 25 章“为通用 Windows 平台应用实现用户界面”详细介绍了如何使用 Grid 控件布局用户界面。

- 14. 向下滚动到 XAML 窗格底部，在倒数第二个 </Grid> 标记之前添加以下 ScrollViewer 和 TextBlock 元素（如粗体所示）：

```
...
<Grid>
    <ScrollViewer Grid.Row="4" VerticalScrollBarVisibility="Visible">
        <TextBlock x:Name="messageBar" FontSize="18" />
    </ScrollViewer>
</Grid>
</Page>
```

此标记在屏幕底部区域添加了名为 messageBar 的 TextBlock 控件。你将使用此控件显示来自 Auditor 和 Shipper 对象的消息。同样，你将在第 25 章中了解更多有关网格布局的内容。

- 15. 在代码和文本编辑器窗口中显示 MainPage.xaml.cs 文件。然后找到 CheckoutButtonClicked 方法并删除显示订单摘要的代码。删除代码后，try 块应如下所示：

```
private void CheckoutButtonClicked(object sender, RoutedEventArgs e)
{
    try
    {
        // Perform the checkout processing
        this.checkoutController.StartCheckoutProcessing(this.order);

// Deleted code was here

// Clear out the order details so the user can start again with a new order
this.order = new Order
{
    Date = DateTime.Now,
    Items = new List<OrderItem>(),
    OrderId = Guid.NewGuid(),
    TotalValue = 0
};
this.orderDetails.DataContext = null;
this.orderValue.Text = $"({order.TotalValue:C})";
this.listViewHeader.Visibility = Visibility.Collapsed;
this.checkout.IsEnabled = false;
}
catch (Exception ex)
{
    ...
}
}
```

- 16. 向 MainPage 类添加一个名为 displayMessage 的私有方法。该方法应接受一个名为 message 的 string 参数，并返回 void。在此方法的主体中，添加一条语句，将 message 参数中的值追加到 messageText TextBlock 控件的 Text 属性，后跟一个换行符，如下面粗体所示：

```
private void displayMessage(string message)
{
    this.messageBar.Text += $"{message}{Environment.NewLine}";
}
```

此代码会导致消息出现在表单底部的消息区域中。

- 17. 找到 MainPage 类的构造函数并添加此处粗体所示的代码：

```
public MainPage()
{
    ...
    this.auditor = new Auditor();
    this.shipper = new Shipper();
    this.checkoutController = new CheckoutController();
    this.checkoutController.CheckoutProcessing += this.auditor.AuditOrder;
    this.checkoutController.CheckoutProcessing += this.shipper.ShipOrder;
    this.auditor.AuditProcessingComplete += this.displayMessage;
    this.shipper.ShipProcessingComplete += this.displayMessage;
}
```

这些语句订阅 Auditor 和 Shipper 对象公开的事件。引发事件时，displayMessage 方法将运行。请注意，同一方法处理这两个事件。

- 18. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。

- 19. 当“Wide World Importers”表单出现时，选择一些项目（包括至少一个年龄受限项目），然后选择“结账”。

- 20. 验证“Audit record written”消息是否出现在表单底部区域，随后出现“Dispatch note generated”消息。

![](img/9e8943a8ec32fe260d556824a524bdf0_536_0.png)

审核记录已写入订单 24975199-cddf-4521-850d-2547ccde3dda
派送单已生成订单 24975199-cddf-4521-850d-2547ccde3dda

- 21. 继续下更多订单，并注意每次选择“结账”时出现的新消息。当消息区域填满时，你可能需要向下滚动才能看到它们。

- 22. 完成后，返回 Visual Studio 2022 并停止调试。

## 摘要

在本章中，你学习了如何使用委托引用方法并调用这些方法。你还了解了如何定义可通过委托运行的 lambda 表达式。最后，你学习了如何定义和使用事件来触发方法的执行。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行并转到第 21 章。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果出现保存对话框，请选择“是”并保存项目。

## 快速参考

| 执行操作 | 操作方法 |
|---|---|
| 声明委托类型 | 写入关键字 delegate，后跟返回类型，后跟委托的名称，后跟任何参数类型。例如：<br>delegate void MyDelegate(); |
| 创建用单个特定方法初始化的委托实例 | 使用与类或结构相同的语法：写入关键字 new，后跟类型名称（委托的名称），后跟括号之间的参数。参数必须是签名与委托签名完全匹配的方法。<br>private void MyMethod() { ... }<br>MyDelegate del1 = new MyDelegate(this.myMethod); |
| 调用委托 | 使用与方法调用相同的语法。例如：<br>myDelegate del1;<br>del(); |
| 声明事件 | 写入关键字 event，后跟类型名称（类型必须是委托类型），后跟事件的名称。例如：<br>class MyClass<br>{<br>    public delegate void MyDelegate();<br>    ...<br>    public event MyDelegate MyEvent;<br>} |
| 订阅事件 | 创建委托实例（与事件类型相同），并使用 += 运算符将委托实例附加到事件。例如：<br>class MyEventHandlingClass<br>{<br>    private MyClass myClass = new MyClass();<br>    ...<br>    public void Start()<br>    {<br>        myClass.MyEvent +=<br>            new MyClass.MyDelegate(this.eventHandlingMethod);<br>    }<br>    private void eventHandlingMethod()<br>    {<br>        ...<br>    }<br>}<br>你也可以通过指定订阅方法来让编译器自动生成新委托：<br>public void Start()<br>{<br>    myClass.MyEvent +=<br>        this.eventHandlingMethod;<br>} |
| 取消订阅事件 | 创建委托实例（与事件类型相同），并使用 `-` 运算符将其从事件中分离。例如：<br><br>class MyEventHandlingClass<br>{<br>    private MyClass myClass = new MyClass();<br><br>    public void Stop()<br>    {<br>        myClass.MyEvent -= new MyClass.MyDelegate (this.eventHandlingMethod);<br>    }<br>    ...<br>}<br><br>或者：<br><br>public void Stop()<br>{<br>    myClass.MyEvent -= this.eventHandlingMethod;<br>} |
| 引发事件 | 使用与方法调用相同的语法。必须提供与事件引用的委托所期望的参数类型匹配的参数。不要忘记检查事件是否为 null。例如：<br><br>class MyClass<br>{<br>    public event MyDelegate MyEvent;<br>    ...<br>    private void RaiseEvent()<br>    {<br>        if (this.MyEvent is not null)<br>            this.MyEvent();<br>    }<br>    ...<br>} |





## 使用查询表达式查询内存中的数据

After completing this chapter, you will be able to:

- Define Language-Integrated Query (LINQ) queries to examine the contents of enumerable collections.
- Use LINQ extension methods and query operators.
- Explain how LINQ defers evaluation of a query and how you can force immediate execution and cache the results of a LINQ query.

You've now met most of the features of the C# language. However, so far I have glossed over one important aspect of the language that will likely be used by many applications: the support that C# provides for querying data.

You've seen that you can define structures and classes to model data and that you can use collections and arrays to temporarily store data in memory. However, how do you perform common tasks such as searching for items in a collection that match a specific set of criteria? For example, if you have a collection of Customer objects, how do you find all customers that are located in New York, or which town has the most customers who have procured your services? You can write your own code to iterate through a collection and examine the fields in each object, but these types of tasks occur so often that the designers of C# decided to include features in the language to minimize the amount of code you need to write. In this chapter, you'll learn how to use these advanced C# language features to query and manipulate data.

### What is LINQ?

All but the most trivial of applications need to process data. Historically, most applications provided their own logic for performing these operations. However, this strategy can lead to the code in an application becoming very tightly coupled with the structure of the data that it processes. If the data structures change, you might need to make a significant number of changes to the code that handles the data.

The designers of the Microsoft .NET Framework thought long and hard about this issue. They ultimately decided to make the life of an application developer easier by providing features that abstract the mechanism that applications use to query data from application code itself. These features are collectively called Language-Integrated Query, or LINQ.

The creators of LINQ took an unabashed look at how relational database management systems such as Microsoft SQL Server separate the language used to query a database from the internal format of the data in the database. Developers accessing a SQL Server database issue Structured Query Language (SQL) statements to the database management system. SQL provides a high-level description of the data that the developer wants to retrieve but does not indicate exactly how the database management system should retrieve it. These details are controlled by the database management system itself. Consequently, an application that invokes SQL statements does not care how the database management system physically stores or retrieves data. The format used by the database management system can change (for example, if a new version is released) without the application developer needing to modify the SQL statements used by the application.

LINQ provides syntax and semantics very reminiscent of SQL and with many of the same advantages. You can change the underlying structure of the data being queried without needing to change the code that actually performs the queries. But although LINQ looks similar to SQL, it is far more flexible and can handle a wider variety of logical data structures. For example, LINQ can handle data organized hierarchically, such as that found in an XML document. However, this chapter concentrates on using LINQ in a relational manner.

### Using LINQ in a C# application

Perhaps the easiest way to explain how to use the C# features that support LINQ is to work through some simple examples based on the following sets of customer and address information:

#### Customer Information

| 客户 ID | 名 | 姓 | 公司名称 |
|---|---|---|---|
| 1 | Kim | Abercrombie | Alpine Ski House |
| 2 | Jeff | Hay | Coho Winery |
| 3 | Charlie | Herb | Alpine Ski House |
| 4 | Chris | Preston | Trey Research |
| 5 | Dave | Barnett | Wingtiptoys |
| 6 | Ann | Beebe | Coho Winery |
| 7 | John | Kane | Wingtip Toys |
| 8 | David | Simpson | Trey Research |
| 9 | Greg | Chapman | Wingtiptoys |
| 10 | Tim | Litton | Wide World Importers |

#### Address Information

| 公司名称 | 城市 | 国家 |
|---|---|---|
| Alpine Ski House | Berne | Switzerland |
| Coho Winery | San Francisco | United States |
| Trey Research | New York | United States |
| Wingtip Toys | London | United Kingdom |
| Wide World Importers | Tetbury | United Kingdom |

LINQ requires data to be stored in a data structure that implements the IEnumerable or IEnumerable<T> interface, as described in Chapter 19, “Enumerating collections.” It doesn’t matter what structure you use (an array, a HashSet<T>, a Queue<T>, or any other collection type, or even one that you define yourself) as long as it is enumerable. However, to keep things straightforward, the examples in this chapter assume that the customer and address information is held in the customers and addresses arrays shown in the following code example.

> **注意** 在实际应用程序中，你将通过从文件或数据库读取数据来填充这些数组。

```
var customers = new[] {
    new { CustomerID = 1, FirstName = "Kim", LastName = "Abercrombie",
        CompanyName = "Alpine Ski House" },
    new { CustomerID = 2, FirstName = "Jeff", LastName = "Hay",
        CompanyName = "Coho Winery" },
    new { CustomerID = 3, FirstName = "Charlie", LastName = "Herb",
        CompanyName = "Alpine Ski House" },
    new { CustomerID = 4, FirstName = "Chris", LastName = "Preston",
        CompanyName = "Trey Research" },
    new { CustomerID = 5, FirstName = "Dave", LastName = "Barnett",
        CompanyName = "Wingtip Toys" },
    new { CustomerID = 6, FirstName = "Eva", LastName = "Berrett",
        CompanyName = "Coho Winery" },
    new { CustomerID = 7, FirstName = "Finn", LastName = "Beebe",
        CompanyName = "Coho Winery" },
    new { CustomerID = 8, FirstName = "John", LastName = "Kane",
        CompanyName = "Wingtip Toys" },
    new { CustomerID = 9, FirstName = "Greg", LastName = "Chapman",
        CompanyName = "First Research" },
    new { CustomerID = 10, FirstName = "Tim", LastName = "Linton",
        CompanyName = "Wide World Importers" }
};

var addresses = new[] {
    new { CompanyName = "Alpine Ski House", City = "Berne",
        Country = "Switzerland" },
    new { CompanyName = "Coho Winery", City = "San Francisco",
        Country = "United States" },
    new { CompanyName = "Trey Research", City = "New York",
        Country = "United States" },
    new { CompanyName = "Wingtip Toys", City = "London",
        Country = "United Kingdom" },
    new { CompanyName = "Wide World Importers", City = "Tetbury",
        Country = "United Kingdom" }
};
```

> **注意** 接下来的“选择数据”、“筛选数据”、“排序、分组和聚合数据”以及“联接数据”部分将向你展示使用 LINQ 方法查询数据的基本功能和语法。语法有时可能有点复杂，但当你到达“使用查询运算符”部分时，你会发现你实际上不需要记住它是如何工作的。但是，至少浏览一下这些部分对你很有用，这样你可以充分理解 C# 提供的查询运算符如何执行其任务。

#### Selecting data

Suppose that you want to display a list consisting of the first name of each customer in the customers array. You can achieve this task with the following code:

```
IEnumerable<string> customerFirstNames =
customers.Select(cust => cust.FirstName);
foreach (string name in customerFirstNames)
{
    Console.WriteLine(name);
}
```

> **注意** 本节所示示例的代码可在 LINQSamples 解决方案中找到，该解决方案位于你的文档文件夹中的 \Microsoft Press\VCSBS\Chapter 21\LINQSamples 文件夹中。

Although this block of code is quite short, it does a lot, and it requires a degree of explanation—starting with the use of the Select method of the customers array.

Using the Select method, you can retrieve specific data from the array—in this case, the value in the FirstName field of each item in the array. How does it work? The parameter to the Select method is actually another method that takes a row from the customers array and returns the selected data from that row.

You can define your own custom method to perform this task, but the simplest mechanism is to use a lambda expression to define an anonymous method, as shown in the preceding example. There are three important things that you must understand at this point:

- The variable cust is the parameter passed into the method. You can think of cust as an alias for each row in the customers array. The compiler deduces this from the fact that you’re calling the Select method on the customers array. You can use any legal C# identifier in place of cust.
- The Select method doesn’t actually retrieve the data at this time; it simply returns an enumerable object that will fetch the data identified by the Select method when you iterate in it later. We’ll return to this aspect of LINQ in the section “LINQ and deferred evaluation” later in this chapter.





Select 方法实际上并不是 Array 类型的方法；它是 Enumerable 类的扩展方法。Enumerable 类位于 System.Linq 命名空间中，为查询实现泛型 IEnumerable<T> 接口的对象提供了一大组静态方法。

前面的示例使用 customers 数组的 Select 方法生成一个名为 customerFirstNames 的 IEnumerable<string> 对象。（它是 IEnumerable<string> 类型，因为 Select 方法返回一个包含客户名的可枚举集合，这些名是字符串。）foreach 语句遍历这个字符串集合，按以下顺序打印每个客户的名：

```
Kim
Jeff
Charlie
Chris
Dave
Ann
John
David
Greg
Tim
```

现在你可以显示每个客户的名。不过，获取每个客户的姓和名稍微复杂一些。如果你查看 Microsoft Visual Studio 2022 附带的文档中 System.Linq 命名空间下 Enumerable.Select 方法的定义，你会发现它如下所示：

```
public static IEnumerable<TResult> Select<TSource, TResult> (
    this IEnumerable<TSource> source,
    Func<TSource, TResult> selector
)
```

这实际上说明 Select 是一个泛型方法，接受两个名为 TSource 和 TResult 的类型参数，以及两个名为 source 和 selector 的普通参数。TSource 是你要为其生成可枚举结果集的集合的类型（本示例中的客户对象），TResult 是可枚举结果集中数据的类型（本示例中的字符串对象）。请记住 Select 是扩展方法，因此 source 参数实际上是对被扩展类型的引用（示例中实现 IEnumerable 接口的客户对象泛型集合）。selector 参数指定一个泛型方法，用于标识要检索的字段。（回顾，Func 是 .NET Framework 中泛型委托类型的名称，可用于封装返回结果的泛型方法。）selector 参数所引用的方法接受一个 TSource 参数（本例中为 customer）并产生一个 TResult 对象（本例中为 string）。Select 方法返回的值是一个 TResult（再次为 string）对象的可枚举集合。

> 注意 第 12 章“使用继承”解释了扩展方法的工作原理以及扩展方法中第一个参数的作用。

需要理解的重要一点是，Select 方法返回基于单一类型的可枚举集合。如果你希望枚举器返回多个数据项，例如每个客户的姓和名，你至少有两种选择：

- 你可以在 Select 方法中将姓和名连接成一个字符串，如下所示：

```
IEnumerable<string> customerNames =
    customers.Select(cust => $"{cust.FirstName} {cust.LastName}");
```

- 你可以定义一个封装姓和名的新类型，并使用 Select 方法构造此类型的实例，如下所示：

```
class FullName
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}
...
IEnumerable<FullName> customersFullNames =
    customers.Select(cust => new FullName
    {
        FirstName = cust.FirstName,
        LastName = cust.LastName
    });
```

第二种选择或许更可取，但如果你的应用程序只在某个地方使用 Names 类型，你可能更愿意使用匿名类型，如下面的代码所示，而不是专门为单个操作定义一个新类型：

```
var customerFullNames =
    customers.Select(cust => new
    {
        FirstName = cust.FirstName,
        LastName = cust.LastName
    });
```

请注意此处使用 var 关键字来定义可枚举集合的类型。集合中对象的类型是匿名的，因此你不知道集合中对象的具体类型。

## 筛选数据

使用 Select 方法，你可以指定（或投影）要包含在可枚举集合中的字段。不过，你可能还想限制可枚举集合包含的行。例如，假设你只想列出 addresses 数组中位于美国的公司名称。为此，你可以使用 Where 方法，如下所示：

```
IEnumerable<string> usCompanies = addresses
    .Where(addr => addr.State.Equals("United States"))
    .Select(usComp => usComp.CompanyName);
```

```
foreach (string name in usCompanies)
{
    Console.WriteLine(name);
}
```

从语法上讲，Where 方法与 Select 类似。它期望一个参数，该参数定义一个根据你指定的任何条件筛选数据的方法。此示例使用另一个 lambda 表达式。变量 addr 是 addresses 数组中某行的别名，lambda 表达式返回 Country 字段与字符串 United States 匹配的所有行。Where 方法返回包含原始集合中每个字段的行的可枚举集合。然后将 Select 方法应用于这些行，从该可枚举集合中仅投影 CompanyName 字段，以返回另一个字符串对象的可枚举集合。（变量 usComp 是 Where 方法返回的可枚举集合中每行类型的别名。）因此，此完整表达式的结果类型为 IEnumerable<string>。理解这一操作序列非常重要——先应用 Where 方法筛选行，再应用 Select 方法指定字段。遍历此集合的 foreach 语句显示以下公司：

```
Coho Winery
Trey Research
```

## 排序、分组和聚合数据

如果你熟悉 SQL，就会知道它可以让你执行超出简单投影和筛选的各种关系操作。例如，你可以指定希望按特定顺序返回数据，根据一个或多个键字段对返回的行进行分组，并根据每组中的行计算汇总值。LINQ 提供了相同的功能。

若要按特定顺序检索数据，可以使用 OrderBy 方法。与 Select 和 Where 方法类似，OrderBy 期望将一个方法作为其参数。此方法标识你想要用于排序数据的表达式。例如，你可以按升序显示 addresses 数组中每个公司的名称，如下所示：

```
IEnumerable<string> companyNames = addresses
    .OrderBy(addr => addr.CompanyName)
    .Select(comp => comp.CompanyName);
```

```
foreach (string name in companyNames)
{
    Console.WriteLine(name);
}
```

这段代码按字母顺序显示 addresses 表中的公司。

```
Alpine Ski House
Coho Winery
Trey Research
Wide World Importers
WingTip Toys
```

如果你想按降序枚举数据，可以改用 OrderByDescending 方法。如果你想按多个键值排序，可以使用 ThenBy 或 ThenByDescending 方法。

若要根据一个或多个字段中的共同值对数据进行分组，可以使用 GroupBy 方法。以下示例展示如何按国家对 addresses 数组中的公司进行分组：

```
var companiesGroupedByCountry = addresses
    .GroupBy(addr => addr.Country);
```

```
foreach (var companiesPerCountry in companiesGroupedByCountry)
{
    Console.WriteLine(
    $"{companiesPerCountry.Key}\t({companiesPerCountry.Count()}) companies");
    foreach (var companies in companiesPerCountry)
    {
    Console.WriteLine($"\t{companies.CompanyName}");
    }
}
```

到现在，你应该已经识别出这种模式。GroupBy 方法期望一个指定按哪些字段分组的方法。不过，GroupBy 方法与你迄今看到的其他方法之间存在一些细微差别。

主要要点是，你不需要使用 Select 方法将字段投影到结果中。GroupBy 返回的可枚举集合包含原始源集合中的所有字段，但行会根据 GroupBy 指定的方法所标识的字段，被组织成一组可枚举集合。换句话说，GroupBy 方法的结果是一组组的可枚举集合，每个组本身是一组行的可枚举集合。

在刚才所示的示例中，可枚举集合 companiesGroupedByCountry 是一组国家。此集合中的项本身是可枚举集合，依次包含每个国家的公司。显示每个国家公司的代码使用一个 foreach 循环遍历 companiesGroupedByCountry 集合，依次生成并显示每个国家，然后使用嵌套的 foreach 循环遍历每个国家中的公司集合。

请注意，在外层 foreach 循环中，你可以使用每个项的 Key 字段访问正在分组的值。你还可以使用 Count、Max、Min 等方法为每个组计算汇总数据。代码示例生成的输出如下所示：

```
Country: Switzerland 1 companies
Alpine Ski House
Country: United States 2 companies
Coho Winery
Trey Research
Country: United Kingdom 2 companies
WingTip Toys
Wide World Importers
```

你可以直接在 Select 方法的结果上使用许多汇总方法，例如 Count、Max 和 Min。例如，如果你想知道 addresses 数组中有多少家公司，可以使用如下代码块：

```
int numberOfCompanies = addresses
    .Select(addr => addr.CompanyName).Count();
Console.WriteLine($"Number of companies: {numberOfCompanies}");
```



请注意，这些方法的结果是单个标量值，而非可枚举集合。前面代码块的输出如下：

Number of companies: 5

此处我需提醒您注意。这些汇总方法不会区分底层集合中在您投影的字段包含重复值的行。这意味着，严格来说，前面的示例仅显示 addresses 数组中有多少行在 CompanyName 字段包含值。如果您想了解此表中提到了多少个不同的国家，可能会尝试这样做：

```
int numberOfCountries = addresses
    .Select(addr => addr.Country).Count();
Console.WriteLine($"Number of countries: {numberOfCountries}");
```

输出如下：

Number of countries: 5

实际上，addresses 数组中仅包含三个不同的国家；只是碰巧 United States 和 United Kingdom 各出现两次。您可以使用 Distinct 方法从计算中消除重复项，如下所示：

```
int numberOfDistinctCountries = addresses
    .Select(addr => addr.Country).Distinct().Count();
Console.WriteLine($"Number of distinct countries: {numberOfDistinctCountries}");
```

Console.WriteLine 语句现在输出预期结果：

Number of countries: 3

## 合并数据

与 SQL 类似，LINQ 使您能够基于一个或多个公共键字段合并多个数据集。以下示例演示如何显示每个客户的名和姓，以及客户所在国家的名称：

```
var companiesAndCustomers = customers
    .Select(c => new { c.FirstName, c.LastName, c.CompanyName })
    .Join(addresses, custs => custs.CompanyName, addrs => addrs.CompanyName,
    (custs, addrs) => new { custs.FirstName, custs.LastName, addrs.Country });
foreach (var row in companiesAndCustomers)
{
    Console.WriteLine(row);
}
```

客户的名和姓可在 customers 数组中找到，但客户所在公司所在的国家存储在 addresses 数组中。customers 数组与 addresses 数组之间的公共键是公司名称（CompanyName）。Select 方法指定 customers 数组中感兴趣的字段（FirstName 和 LastName）以及包含公共键的字段（CompanyName）。

您使用 Join 方法将 Select 方法识别的数据与另一个可枚举集合合并。Join 方法的参数如下：

- 要合并的可枚举集合
- 用于识别 Select 方法识别的数据中的公共键字段的方法
- 用于识别用于合并所选数据的公共键字段的方法
- 用于指定 Join 方法返回的可枚举结果集中所需列的方法

在此示例中，Join 方法将包含 customers 数组中 FirstName、LastName 和 CompanyName 字段的可枚举集合与 addresses 数组中的行合并。当 customers 数组中 CompanyName 字段的值与 addresses 数组中 CompanyName 字段的值匹配时，将合并这两组数据。结果集包含来自 customers 数组的 FirstName 和 LastName 字段以及来自 addresses 数组的 Country 字段的行。输出 companiesAndCustomers 集合中数据的代码显示以下信息：

```
{ FirstName = Kim, LastName = Abercrombie, Country = Switzerland }
{ FirstName = Jeff, LastName = Hay, Country = United States }
{ FirstName = Charlie, LastName = Herb, Country = Switzerland }
{ FirstName = Chris, LastName = Preston, Country = United States }
{ FirstName = Dave, LastName = Barnett, Country = United Kingdom }
{ FirstName = Ann, LastName = Beebe, Country = United States }
{ FirstName = John, LastName = Kane, Country = United Kingdom }
{ FirstName = David, LastName = Simpson, Country = United States }
{ FirstName = Greg, LastName = Chapman, Country = United Kingdom }
{ FirstName = Tim, LastName = Litton, Country = United Kingdom }
```

> **注意** 内存中的集合与关系数据库中的表不同，其中包含的数据也不受相同的数据完整性约束。在关系数据库中，可以假设每个客户都有对应的公司，且每个公司都有其唯一地址。集合不强制执行相同级别的数据完整性，这意味着您很容易出现客户引用不存在于 addresses 数组中的公司的情况，甚至可能出现同一家公司在 addresses 数组中出现多次的情况。在这些情况下，您获得的结果可能准确但出乎意料。当您完全了解正在合并的数据之间的关系时，Join 操作效果最佳。

## 使用查询运算符

前面的部分已向您展示了许多使用 System.Linq 命名空间中定义的 Enumerable 类的扩展方法查询内存中数据的功能。该语法使用了多种高级 C# 语言特性，生成的代码有时可能很难理解和维护。为减轻您的部分负担，C# 设计师向语言中添加了查询运算符，使您可以使用更类似 SQL 的语法来使用 LINQ 功能。

如您在本章前面的示例中所见，可以这样检索每个客户的名：

```
IEnumerable<string> customerFirstNames = customers
    .Select(cust => cust.FirstName);
```

您可以使用 From 和 select 查询运算符重新表述此语句，如下所示：

```
var customerFirstNames = from cust in customers
    select cust.FirstName;
```

在编译时，C# 编译器将此表达式解析为相应的 Select 方法。from 运算符为源集合定义别名，select 运算符指定使用此别名要检索的字段。结果是一个客户名的可枚举集合。如果您熟悉 SQL，请注意 from 运算符出现在 select 运算符之前。

同样，要检索每个客户的名和姓，可以使用以下语句。（您可能希望参考基于 Select 扩展方法的同一语句的前面示例。）

```
var customerNames = from cust in customers
    select new { cust.FirstName, cust.LastName };
```

您使用 where 运算符筛选数据。以下示例演示如何从 addresses 数组返回位于 United States 的公司名称：

```
var usCompanies = from a in addresses
    where String.Equals(a.Country,"United States")
    select a.CompanyName;
```

要对数据排序，请使用 orderby 运算符，如下所示：

```
var companyNames = from a in addresses
    orderby a.CompanyName
    select a.CompanyName;
```

您可以使用 group 运算符以如下方式对数据分组：

```
var companiesGroupedByCountry = from a in addresses
    group a by a.Country;
```

请注意，与前面展示如何对数据分组的示例一样，您未提供 select 运算符。您可以使用与前面示例相同的代码遍历结果，如下所示：

```
foreach (var companiesPerCountry in companiesGroupedByCountry)
{
    Console.WriteLine(
        $"Country: {companiesPerCountry.Key}\t({companiesPerCountry.Count()} companies)");
    foreach (var companies in companiesPerCountry)
    {
        Console.WriteLine($"\"{companies.CompanyName}\"");
    }
}
```

您可以在可枚举集合返回的集合上调用 Count 等汇总函数，如下所示：

```
int numberOfCompanies = (from a in addresses
    select a.CompanyName).Count();
```

请注意，您需要将表达式括在括号中。如果要忽略重复值，请使用 Distinct 方法：

```
int numberOfCountries = (from a in addresses
    select a.Country).Distinct().Count();
```

![](img/9e8943a8ec32fe260d556824a524bdf0_550_0.png)

> 提示 在许多情况下，您可能只想计算集合中的行数，而不是计算集合中所有行中某个字段的值的数量。在这种情况下，您可以直接在原始集合上调用 Count 方法，如下所示：
> int numberOfCompanies = addresses.Count();

您可以使用 join 运算符跨公共键合并两个集合。以下示例显示了基于各集合中 CompanyName 列返回客户和地址的查询，这次使用 join 运算符重新表述。您使用 on 子句和 equals 运算符来指定两个集合的关联方式。

![](img/9e8943a8ec32fe260d556824a524bdf0_550_1.png)

> 注意 LINQ 当前仅支持等值连接（基于相等的连接）。如果您是习惯使用 SQL 的数据库开发人员，可能熟悉基于其他运算符（例如 > 和 <）的连接，但 LINQ 不提供这些功能。

```
var countriesAndCustomers = from a in addresses
    join c in customers
    on a.CompanyName equals c.CompanyName
    select new { c.FirstName, c.LastName, a.Country };
```

![](img/9e8943a8ec32fe260d556824a524bdf0_550_2.png)

> 注意 与 SQL 不同，LINQ 表达式中 on 子句内表达式的顺序很重要。您必须将正在从中连接的项（引用 from 子句中集合中的数据）放在 equals 运算符左侧，将正在与之连接的项（引用 join 子句中集合中的数据）放在右侧。

LINQ 提供了许多其他方法，用于汇总信息以及合并、分组和搜索数据。本节仅介绍了最常见的功能。例如，LINQ 提供了 Intersect 和 Union 方法，您可以使用它们执行集合范围的操作。它还提供 Any 和 All 等方法，您可以使用它们来确定集合中至少一项或每一项是否匹配指定的谓词。您可以使用 Take 和 Skip 方法对可枚举集合中的值进行分区。有关详细信息，请参阅 Visual Studio 2022 随附文档中 LINQ 部分的材料。





## 查询 Tree<TItem> 对象中的数据

本章迄今你看到的示例展示了如何查询数组中的数据。你可以对任何实现泛型 IEnumerable<T> 接口的集合类使用相同的技术。在以下练习中，你将定义一个用于建模公司员工的新类。你将创建一个包含 Employee 对象集合的 BinaryTree 对象，然后使用 LINQ 查询此信息。你最初将直接调用 LINQ 扩展方法，但随后将修改代码以使用查询运算符。

### 使用扩展方法从 BinaryTree 检索数据

- 1. 启动 Visual Studio 2022，如果它尚未运行。

- 2. 打开 QueryBinaryTree 解决方案，它位于你的文档文件夹中的 \\Microsoft Press\\VCBS\\Chapter 21\\QueryBinaryTree 文件夹中。

解决方案中的项目包含 Program.cs 文件，该文件定义了你在以前练习中见过的带有 Main 和 doWork 方法的 Program 类。该解决方案还包括你在以前章节中见过的 BinaryTree 项目的副本。

- 3. 在解决方案资源管理器中，右键单击 QueryBinaryTree 项目，指向 Add，然后选择 Class。

- 4. 在“添加新项 - Query BinaryTree”对话框中，在 Name 框中键入 Employee.cs，然后选择 Add。

- 5. 将以下代码中以粗体显示的自动属性添加到 Employee 类：

```
class Employee
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Department { get; set; }
    public int Id { get; set; }
}
```

- 6. 将以下代码中以粗体显示的 ToString 方法添加到 Employee 类。.NET Framework 中的类型在将对象转换为字符串表示形式时使用此方法，例如在使用 Console.WriteLine 语句显示对象时。

```
class Employee
{
    ...
    public override string ToString() =>
        $"Id: {this.Id}, Name: {this.FirstName} {this.LastName}, Dept: {this.Department}";
}
```

- 7. 修改 Employee 类的定义以实现 IComparable<Employee> 接口，如下所示：

```
class Employee : IComparable<Employee>
{
}
```

此步骤是必要的，因为 BinaryTree 类指定其元素必须是“可比较的”。

- 8. 将鼠标悬停在类定义中的 IComparable<Employee> 接口上，选择出现的灯泡图标，然后在上下文菜单中选择 **显式实现所有成员**。

这将生成 CompareTo 方法的默认实现。请记住，当 BinaryTree 类需要在将元素插入树中时比较元素，它会调用此方法。

- 9. 将以下以粗体显示的代码替换为 CompareTo 方法的主体。CompareTo 方法的此实现基于 ID 字段的值比较 Employee 对象。

```
int IComparable<Employee>.CompareTo(Employee other)
{
    if (other is null)
    {
        return 1;
    }

    if (this.Id > other.Id)
    {
        return 1;
    }

    if (this.Id < other.Id)
    {
        return -1;
    }

    return 0;
}
```

> 注意 有关 IComparable<T> 接口的说明，请参阅第 19 章。

- 10. 在代码和文本编辑器窗口中显示 QueryBinaryTree 项目的 Program.cs 文件。然后将以下 using 指令添加到文件顶部：

```
using System.Linq;
using BinaryTree;
```

- 11. 在 Program 类的 doWork 方法中，删除 // TODO: 注释，并添加以下以粗体显示的语句来构建和填充 BinaryTree 类的实例：

```
static void doWork()
{
    Tree<Employee> empTree = new Tree<Employee>(
        new Employee { Id = 1, FirstName = "Kim", LastName = "Abercrombie", Department = "IT"
    });

    empTree.Insert(
        new Employee { Id = 2, FirstName = "Jeff", LastName = "Hay", Department = "Marketing"
    });
    empTree.Insert(
        new Employee { Id = 4, FirstName = "Charlie", LastName = "Herb", Department = "IT" }
    );
    empTree.Insert(
        new Employee { Id = 6, FirstName = "Chris", LastName = "Preston", Department = "Sales" }
    );
    empTree.Insert(
        new Employee { Id = 3, FirstName = "Dave", LastName = "Barnett", Department = "Sales" }
    );
    empTree.Insert(
        new Employee { Id = 5, FirstName = "Tim", LastName = "Litton", Department = "Marketing" }
    );
});
```

- 12. 将以下以粗体显示的语句添加到 doWork 方法的末尾。此代码调用 Select 方法来列出二叉树中找到的部门。

```
static void doWork()
{
    ...
    Console.WriteLine("List of departments");
    var depts = empTree.Select(d => d.Department);
    foreach (var dept in depts)
    {
        Console.WriteLine($"Department: {dept}");
    }
}
```

- 13. 在 **调试** 菜单上，选择 **不启动调试**。

应用程序应输出以下部门列表：

```
List of departments
Department: IT
Department: Marketing
Department: Sales
Department: IT
Department: Marketing
Department: Sales
```

每个部门出现两次，因为每个部门都有两名员工。部门的顺序由 Employee 类的 CompareTo 方法确定，该方法使用每个员工的 ID 属性对数据进行排序。第一个部门是 Id 值为 1 的员工的部门，第二个部门是 Id 值为 2 的员工的部门，以此类推。

- 14. 按 **Enter** 返回到 Visual Studio 2022。

- 15. 在 Program 类的 doWork 方法中，修改创建部门可枚举集合的语句，如以下示例中以粗体显示：

```
var depts = empTree.Select(d => d.Department).Distinct();
```

Distinct 方法从可枚举集合中删除重复行。

- 16. 在 **调试** 菜单上，选择 **不启动调试**。然后验证应用程序现在仅显示每个部门一次，如下所示：

```
List of departments
Department: IT
Department: Marketing
Department: Sales
```

- 17. 按 **Enter** 返回到 Visual Studio 2022。

- 18. 将以下以粗体显示的语句添加到 doWork 方法的末尾。此代码块使用 Where 方法筛选员工并仅返回 IT 部门的员工。Select 方法返回整行，而不是投影特定列。

```
static void doWork()
{
    ...
    Console.WriteLine();
    Console.WriteLine("Employees in the IT department");
    var ITEmployees =
        empTree.Where(e => String.Equals(e.Department, "IT"))
        .Select(emp => emp);
    foreach (var emp in ITEmployees)
    {
        Console.WriteLine(emp);
    }
}
```

- 19. 在前一步的代码之后，将以下以粗体显示的代码添加到 doWork 方法的末尾。此代码使用 GroupBy 方法按部门对二叉树中找到的员工进行分组。外部 foreach 语句遍历每个组，显示部门名称。内部 foreach 语句显示每个部门中员工的名称。

```
static void doWork()
{
    ...
    Console.WriteLine("");
    Console.WriteLine("All employees grouped by department");
    var employeesByDept = empTree.GroupBy(e => e.Department);
    foreach (var dept in employeesByDept)
    {
        Console.WriteLine($"Department: {dept.Key}");
        foreach (var emp in dept)
        {
            Console.WriteLine($"\t{emp.FirstName} {emp.LastName}");
        }
    }
}
```

- 20. 在 **调试** 菜单上，选择 **不启动调试**。验证应用程序的输出如下所示：

```
List of departments
Department: IT
Department: Marketing
Department: Sales

Employees in the IT department
Id: 1, Name: Kim Abercrombie, Dept: IT
Id: 4, Name: Charlie Herb, Dept: IT

All employees grouped by department
Department: IT
Kim Abercrombie
Charlie Herb
Department: Marketing
Jeff Hay
Tim Litton
Department: Sales
Dave Barnett
Chris Preston
```

- 21. 按 **Enter** 返回到 Visual Studio 2022。

### 使用查询运算符从 BinaryTree 检索数据

- 1. 在 **doWork** 方法中，注释掉生成部门可枚举集合的语句，并使用 **from** 和 **select** 查询运算符将其替换为以下以粗体显示的等效语句：

```
// var depts = empTree.Select(d => d.Department).Distinct();
var depts = from d in empTree
            select d.Department).Distinct();
```

- 2. 注释掉生成 IT 部门员工可枚举集合的语句，并将其替换为以下以粗体显示的代码：

```
// var ITEmployees =
//     empTree.Where(e => String.Equals(e.Department, "IT"))
//         .Select(emp => emp);
var ITEmployees = from emp in empTree
              where String.Equals(e.Department, "IT")
              select e;
```

- 3. 注释掉按部门对员工进行分组的可枚举集合生成语句，并将其替换为以下代码中以粗体显示的语句：

```
// var employeesByDept = empTree.GroupBy(e => e.Department);
var employeesByDept = from e in empTree
                      group e by e.Department;
```



- 4. 在“调试”菜单上，选择“启动但不调试”。然后验证程序显示的结果与之前相同。

```
List of departments
Department: IT
Department: Marketing
Department: Sales
Employees in the IT department
Id: 1, Name: Kim Abercrombie, Dept: IT
Id: 4, Name: Charlie Herb, Dept: IT
All employees grouped by department
Department: IT
Kim Abercrombie
Charlie Herb
Department: Marketing
Jeff Manning
Tim Litton
Department: Sales
Dave Barnett
Chris Preston
```

- 5. 按 Enter 键返回到 Visual Studio 2022。

## LINQ 和延迟求值

使用 LINQ 定义可枚举集合时，无论是使用 LINQ 扩展方法还是使用查询运算符，都要记住，应用程序不会在执行 LINQ 扩展方法时实际构建集合；相反，只有在遍历集合时才会对其进行枚举。这意味着，在执行 LINQ 查询与检索查询所标识的数据之间，原始集合中的数据可能会发生变化。但是，您始终会获取最新的数据。例如，以下查询（您之前见过）定义了美国公司的可枚举集合：

```
var usCompanies = from a in addresses
where String.Equals(a.Country, "United States")
select a.CompanyName;
```

addresses 数组中的数据不会被检索，Where 筛选器中指定的任何条件也不会被求值，直到您遍历 usCompanies 集合：

```
foreach (string name in usCompanies)
{
    Console.WriteLine(name);
}
```

如果在定义 usCompanies 集合与遍历集合之间修改了 addresses 数组中的数据（例如，如果您添加了一家总部位于美国的新公司），您将看到这些新数据。此策略称为延迟求值。

您可以在定义 LINQ 查询时强制对其求值，并生成一个静态、缓存的集合。此集合是原始数据的副本，如果集合中的数据发生更改，它不会更改。LINQ 提供了 ToList 方法，用于构建包含数据缓存副本的静态 List 对象。使用方法如下：

```
var usCompanies = from a in addresses.ToList()
 where String.Equals(a.Country, "United States")
 select a.CompanyName;
```

这一次，创建查询时公司列表就固定了。如果您向 addresses 数组添加更多美国公司，遍历 usCompanies 集合时将看不到它们。LINQ 还提供了 ToArray 方法，用于将缓存的集合存储为数组。

在本章的最后一个练习中，您将比较使用 LINQ 查询的延迟求值与生成缓存集合的效果。

## 检查 LINQ 查询的延迟求值和缓存求值的效果

- 1. 返回到 Visual Studio 2022，显示 QueryBinaryTree 项目，然后编辑 Program.cs 文件。

- 2. 注释掉 doWork 方法的内容，但构建 empTree 二叉树的语句除外，如下所示：

```
static void doWork()
{
 Tree<Employee> empTree = new Tree<Employee>(
 new Employee { Id = 1, FirstName = "Kim", LastName = "Abercrombie", Department = "IT"
 });
 ...
 empTree.Insert(
 new Employee { Id = 5, FirstName = "Tim", LastName = "Litton", Department = "Marketing"
 });
 /* comment out the rest of the method
 ...
 */
}
```

提示 您可以通过在“代码和文本编辑器”窗口中选择整个代码块，然后选择工具栏上的“注释选定行”按钮来注释掉一段代码。

- 3. 将以下加粗的语句添加到 doWork 方法中，位于创建并填充 empTree 二叉树的代码之后：

```
static void doWork()
{
    ...
    Console.WriteLine("All employees");
    var allEmployees = from e in empTree
                       select e;

    foreach (var emp in allEmployees)
    {
        Console.WriteLine(emp);
    }
    ...
}
```

此代码生成名为 allEmployees 的员工可枚举集合，然后遍历该集合，显示每个员工的详细信息。

- 4. 在上一步输入的语句之后立即添加以下代码：

```
static void doWork()
{
    ...
    empTree.Insert(new Employee
    {
        Id = 7,
        FirstName = "David",
        LastName = "Simpson",
        Department = "IT"
    });

    Console.WriteLine();
    Console.WriteLine("Employee added");

    Console.WriteLine("All employees");
    foreach (var emp in allEmployees)
    {
        Console.WriteLine(emp);
    }
    ...
}
```

这些语句向 empTree 树添加一个新员工，然后再次遍历 allEmployees 集合。

- 5. 在“调试”菜单上，选择“启动但不调试”。然后验证应用程序的输出如下：

```
All employees
Id: 1, Name: Kim Abercrombie, Dept: IT
Id: 2, Name: Jeff Hay, Dept: Marketing
Id: 3, Name: Dave Barnett, Dept: Sales
Id: 4, Name: Charlie Herb, Dept: IT
Id: 5, Name: Tim Litton, Dept: Marketing
Id: 6, Name: Chris Preston, Dept: Sales
Employee added
All employees
Id: 1, Name: Kim Abercrombie, Dept: IT
Id: 2, Name: Jeff Hay, Dept: Marketing
Id: 3, Name: Dave Barnett, Dept: Sales
Id: 4, Name: Charlie Herb, Dept: IT
Id: 5, Name: Tim Litton, Dept: Marketing
Id: 6, Name: Chris Preston, Dept: Sales
Id: 7, Name: David Simpson, Dept: IT
```

请注意，当应用程序第二次遍历 allEmployees 集合时，显示的列表中包含 David Simpson，尽管此员工是在定义 allEmployees 集合之后才添加的。

- 6. 按 Enter 键返回到 Visual Studio 2022。

- 7. 在 doWork 方法中，更改生成 allEmployees 集合的语句，以立即识别并缓存数据，如下所示（加粗部分）：

```
var allEmployees = from e in empTree.ToList<Employee>()
select e;
```

LINQ 为 ToList 和 ToArray 方法提供了泛型和非泛型版本。如果可能，最好使用这些方法的泛型版本，以确保结果的类型安全。select 运算符返回的数据是 Employee 对象，此步骤中显示的代码将 allEmployees 生成为泛型 List<Employee> 集合。

- 8. 在“调试”菜单上，选择“启动但不调试”。然后验证应用程序的输出如下：

```
All employees
Id: 1, Name: Kim Abercrombie, Dept: IT
Id: 2, Name: Jeff Hay, Dept: Marketing
Id: 3, Name: Dave Barnett, Dept: Sales
Id: 4, Name: Charlie Herb, Dept: IT
Id: 5, Name: Tim Litton, Dept: Marketing
Id: 6, Name: Chris Preston, Dept: Sales
Employee added
All employees
Id: 1, Name: Kim Abercrombie, Dept: IT
Id: 2, Name: Jeff Hay, Dept: Marketing
Id: 3, Name: Dave Barnett, Dept: Sales
Id: 4, Name: Charlie Herb, Dept: IT
Id: 5, Name: Tim Litton, Dept: Marketing
Id: 6, Name: Chris Preston, Dept: Sales
```

请注意，当应用程序第二次遍历 allEmployees 集合时，显示的列表中不包含 David Simpson。在此情况下，查询在 David Simpson 被添加到 empTree 二叉树之前即被求值，并且结果被缓存。

- 9. 按 Enter 键返回到 Visual Studio 2022。

## 摘要

在本章中，您了解了 LINQ 如何使用 IEnumerable<T> 接口和扩展方法来提供查询数据的机制。您还了解了这些功能如何支持 C# 中的查询表达式语法。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行，并转到第 22 章，“运算符重载”。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到“保存”对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行此操作 |
|---|---|
| 从可枚举集合中投影指定字段 | 使用 Select 方法并指定标识要投影字段的 Lambda 表达式。例如：<br>var customerFirstNames =<br>customers.Select(cust => cust.FirstName);<br>或使用 from 和 select 查询运算符。例如：<br>var customerFirstNames =<br>from c in customers<br>select c.FirstName; |
| 从可枚举集合中筛选行 | 使用 where 方法并指定包含行应匹配的条件的 Lambda 表达式。例如：<br>var usCompanies = addresses<br>.Where(addr =><br>String.Equals(addr.Country, "United States"))<br>.Select(addr => addr.CompanyName);<br>或使用 where 查询运算符。例如：<br>var usCompanies = addresses<br>.Where(addr =><br>String.Equals(addr.Country, "United States"))<br>.Select(usComp => usComp.CompanyName); |
| 按特定顺序枚举数据 | 使用 OrderBy 方法并指定标识用于对行进行排序的字段的 Lambda 表达式。例如：<br>var companyNames = addresses<br>.OrderBy(addr => addr.CompanyName)<br>.Select(addr => addr.CompanyName);<br>或使用 orderby 查询运算符。例如：<br>var companyNames =<br>from a in addresses<br>orderby a.CompanyName<br>select a.CompanyName; |
| 按字段中的值对数据进行分组 | 使用 GroupBy 方法并指定标识用于对行进行分组的字段的 Lambda 表达式。例如：<br>var companiesGroupedByCountry =<br>addresses.GroupBy(addr => addr.Country);<br>或使用 group by 查询运算符。例如：<br>var companiesGroupedByCountry =<br>from a in addresses<br>group a by a.Country; |





| Join data held in two different collections | Use the Join method, specifying the collection with which to join, the join criteria, and the fields for the result. For example:<br>var citiesAndCustomers = customers<br>    .Join(<br>        custs => custs.CompanyName,<br>        addrs => addrs.CompanyName,<br>        (custs, addrs) => new { custs.FirstName,<br>            custs.LastName, addrs.Country });<br>Or, use the join query operator. For example:<br>var countriesAndCustomers =<br>    from c in customers<br>    join a in addresses<br>    on c.CompanyName equals a.CompanyName<br>    select new { c.FirstName, c.LastName, a.Country<br>    }; |
| Force immediate generation of the results for a LINQ query | Use the ToList or ToArray method to generate a list or an array containing the results. For example:<br>var allEmployees =<br>    from e in empTree.ToList<Employee>()<br>    select e; |

## Operator overloading

After completing this chapter, you will be able to:

- Explain how operator overloading works.
- Write increment and decrement operators for your own types.
- Understand the nuances of operators in structs and classes.
- Explain the need to implement some operators as pairs.
- Override operators in a struct, and implement custom equality operators.
- Implement implicit and explicit conversion operators for your own types.

The examples throughout this book make great use of the standard operator symbols (such as + and -) to perform standard operations (such as addition and subtraction) on types (such as int and double). Many of the built-in types come with their own predefined behaviors for each operator. You can also define how operators should behave in your own structures and classes, which is the subject of this chapter.

### Understanding operators

It's worth recapping some of the fundamental aspects of operators before delving into the details of how they work and how you can overload them. The following list summarizes these aspects:

- You use operators to combine operands into expressions. Each operator has its own semantics, which are dependent on the type it works with. For example, the addition (+) operator means add when you use it with numeric types or concatenate when you use it with strings.
- Each operator has a precedence. For example, the multiplication (*) operator has a higher precedence than the + operator. This means that the expression a + b * c is the same as a + (b * c).
- Each operator has an *associativity* that defines whether it evaluates from left to right or from right to left. For example, the equals (=) operator is right-associative (it evaluates from right to left), so `a = b = c` is the same as `a = (b = c)`.
- A *unary operator* is an operator that has just one operand. For example, the increment operator (++) is a unary operator.
- A *binary operator* is an operator that has two operands. For example, the * operator is a binary operator.

### Operator constraints

This book presents many examples of how you can overload methods when defining your own types. With C#, you can also overload many of the existing operator symbols for your own types, although the syntax is slightly different. When you do this, the operators you implement automatically fall into a well-defined framework with the following rules:

- You can't change the precedence or associativity of an operator. Precedence and associativity are based on the operator symbol (for example, +) and not on the type (for example, int) on which the operator symbol is being used. So, the expression `a + b * c` is always the same as `a + (b * c)` regardless of the types of a, b, and c.
- You can't change the multiplicity (the number of operands) of an operator. For example, * (the symbol for multiplication) is a binary operator. If you declare a * operator for your own type, it must be a binary operator.
- You can't invent new operator symbols. For example, you can't create an operator symbol such as ** for raising one number to the power of another number. You'd have to define a method to do that.
- You can't change the meaning of operators when they are applied to built-in types. For example, the expression `1 + 2` has a predefined meaning, and you're not allowed to override this meaning. If you could do this, things would be too complicated.
- You can't overload some operator symbols. For example, you can't overload the dot (.) operator, which indicates access to a class member. Again, if you could do this, it would lead to unnecessary complexity.

> Tip: You can use indexers to simulate [ ] as an operator. Similarly, you can use properties to simulate assignment (=) as an operator, and you can use delegates to mimic a function call as an operator.

### Overloaded operators

To define your own operator behavior, you must overload a selected operator. You use method-like syntax with return type and parameters, but the name of the method is the keyword operator together with the operator symbol that you’re declaring. For example, the following code shows a user-defined structure named Hour that defines a binary + operator to add together two instances of Hour.

```
struct Hour
{
    public Hour(int initialValue) => this.value = initialValue;

    public static Hour operator +(Hour lhs, Hour rhs) => new Hour(lhs.value + rhs.value);
    ...
    private int value;
}
```

Notice the following:

- The operator is public. All operators *must* be public.
- The operator is static. All operators *must* be static. Operators are never polymorphic and cannot use the `virtual`, `abstract`, `override`, or `sealed` modifiers.
- A binary operator (such as the + operator shown in this example) has two explicit arguments, and a unary operator has one explicit argument. (C++ programmers should note that operators never have a hidden `this` parameter.)

> **Tip** When you declare highly stylized functionality (such as operators), it’s useful to adopt a naming convention for the parameters. For example, developers often use `lhs` and `rhs` (acronyms for left-hand side and right-hand side, respectively) for binary operators.

When you use the + operator on two expressions of type Hour, the C# compiler automatically converts your code to a call to your operator + method. The C# compiler transforms this code

```
Hour Example(Hour a, Hour b) => a + b;
```

to this:

```
Hour Example(Hour a, Hour b) => Hour.operator +(a, b); // pseudocode
```

Note, however, that this syntax is pseudocode and not valid C#. You can use a binary operator only in its standard infix notation (with the symbol between the operands).

There is one final rule that you must follow when declaring an operator: At least one parameter must be of the containing type. In the preceding + example for the Hour class, one of the parameters, a or b, must be an Hour object. In this example, both parameters are Hour objects. However, suppose, for example, that you want to define additional implementations of operator + that add an integer (a number of hours) to an Hour object. In that case, the first parameter could be Hour, and the second parameter could be the integer. This rule makes it easier for the compiler to know where to look when trying to resolve an operator invocation, and it also ensures that you can't change the meaning of the built-in operators.

### Creating symmetric operators

In the preceding section, you saw how to declare a binary + operator to add together two instances of type Hour. The Hour structure also has a constructor that creates an Hour from an int. This means that you can add together an Hour and an int; you just have to first use the Hour constructor to convert the int to an Hour, as in the following example:

```
Hour a = ...;
int b = ...;
Hour later = a + new Hour(b);
```

This is certainly valid code, but it isn't as clear and concise as adding an Hour and an int directly, like this:

```
Hour a = ...;
int b = ...;
Hour later = a + b;
```

To make the expression a + b valid, you must specify what it means to add together an Hour (a, on the left) and an int (b, on the right). In other words, you must declare a binary + operator whose first parameter is an Hour and whose second parameter is an int. The following code shows the recommended approach:

```
struct Hour
{
    public Hour(int initialValue) => this.value = initialValue;
    ...
    public static Hour operator +(Hour lhs, Hour rhs) => new Hour(lhs.value + rhs.value);
    public static Hour operator +(Hour lhs, int rhs) => lhs + new Hour(rhs);
    ...
    private int value;
}
```

Notice that all the second version of the operator does is construct an Hour from its int argument and then call the first version. In this way, the real logic behind the operator is held in a single place. The point is that the extra operator + simply makes existing functionality easier to use. Also, notice that you should not provide many different versions of this operator, each with a different second parameter type; instead, cater to the common and meaningful cases only, and let the user of the class take any additional steps if an unusual case is required.

This operator + declares how to add together an Hour as the left operand and an int as the right operand. It does not declare how to add together an int as the left operand and an Hour as the right operand:

```
int a = ...;
Hour b = ...;
Hour later = a + b; // compile-time error
```





这违反直觉。如果你能写出表达式 `a + b`，你也期望能写出 `b + a`。因此，你应该为运算符 `+` 提供另一个重载：

```
struct Hour
{
    public Hour(int initialValue) => this.value = initialValue;
    ...
    public static Hour operator +(Hour lhs, int rhs) => lhs + new Hour(rhs);
    public static Hour operator +(int lhs, Hour rhs) => new Hour(lhs) + rhs;
    ...
    private int value;
}
```

> 注意 C++ 程序员应注意，你必须自己提供重载。编译器不会为你写重载，也不会悄悄交换两个操作数的顺序来查找匹配的运算符。

## 理解复合赋值求值

复合赋值运算符（如 `+=`）始终根据其关联的简单运算符（如 `+`）进行求值。换句话说，语句

```
a += b;
```

会自动求值如下：

```
a = a + b;
```

一般来说，表达式 `a @= b`（其中 `@` 表示任何有效运算符）始终求值为 `a = a @ b`。如果你重载了适当的简单运算符，那么当你使用其关联的复合赋值运算符时，重载版本会被自动调用，如下例所示：

```
Hour a = ....;
int b = ....;
a += a; // same as a = a + a
a += b; // same as a = a + b
```

第一个复合赋值表达式（`a += a`）是有效的，因为 `a` 是 `Hour` 类型，且 `Hour` 类型声明了一个参数均为 `Hour` 的二元运算符 `+`。同样，第二个复合赋值表达式（`a += b`）也是有效的，因为 `a` 是 `Hour` 类型且 `b` 是 `int` 类型。`Hour` 类型还声明了一个二元运算符 `+`，其第一个参数是 `Hour`，第二个参数是 `int`。但是请注意，你不能写出表达式 `b += a`，因为这等同于 `b = b + a`。虽然加法是有效的，但赋值无效，因为无法将 `Hour` 赋值给内置的 `int` 类型。

## 声明递增和递减运算符

在 C# 中，你可以声明递增（++）和递减（--）运算符的自定义版本。声明这些运算符时适用常规规则：它们必须是 public，必须是 static，并且必须是一元运算符（只能接受单个参数）。以下是 Hour 结构体的递增运算符：

```
struct Hour
{
    ...
    public static Hour operator ++(Hour arg)
    {
        arg.value++;
        return arg;
    }
    ...
    private int value;
}
```

递增和递减运算符的独特之处在于它们可以用于前缀和后缀形式。C# 明确为前缀和后缀版本使用相同的单个运算符。后缀表达式的结果是表达式发生 _之前_ 操作数的值。换句话说，编译器实际上将代码

```
Hour now = new Hour(9);
Hour postfix = now++;
```

转换为：

```
Hour now = new Hour(9);
Hour postfix = now;
now = Hour.operator ++(now); // pseudocode, not valid C#
```

前缀表达式的结果是运算符的返回值，因此 C# 编译器实际上将代码

```
Hour now = new Hour(9);
Hour prefix = ++now;
```

转换为：

```
Hour now = new Hour(9);
now = Hour.operator ++(now); // pseudocode, not valid in C#
Hour prefix = now;
```

这种等价性意味着递增和递减运算符的返回类型必须与参数类型相同。

## 比较结构体和类中的运算符

Hour 结构体中递增运算符的实现之所以有效，仅仅是因为 Hour 是结构体。如果将 Hour 改为类但保持其递增运算符实现不变，后缀转换将无法给出正确答案。如果你记住类是引用类型，并重新审视前面解释的编译器转换，你可以在下面的示例中看到为什么 Hour 类的运算符不再按预期工作：

```
Hour now = new Hour(9);
Hour postfix = now;
now = Hour.operator ++(now); // pseudocode, not valid C#
```

如果 Hour 是类，赋值语句 postfix = now 会使变量 postfix 引用与 now 相同的对象。更新 now 会自动更新 postfix！如果 Hour 是结构体，赋值语句会在 postfix 中创建 now 的副本，对 now 的任何更改都不会影响 postfix，这正是你想要的。

当 Hour 是类时，递增运算符的正确实现如下：

```
class Hour
{
    public Hour(int initialValue) => this.value = initialValue;
    ...
    public static Hour operator ++(Hour arg) => new Hour(arg.value + 1);
    ...
    private int value;
}
```

请注意，运算符 ++ 现在基于原始数据创建一个新对象。新对象中的数据被递增，但原始数据保持不变。虽然这样可行，但递增运算符的编译器转换会导致每次使用时都创建一个新对象。在内存使用和垃圾回收开销方面，这可能代价高昂。因此，建议在定义类型时限制运算符重载。此建议适用于所有运算符，而不仅仅是递增运算符。

## 定义运算符对

某些运算符天然成对出现。例如，如果你可以使用 != 运算符比较两个 Hour 值，你也期望能使用 == 运算符比较两个 Hour 值。C# 编译器强制执行这一非常合理的预期：如果你定义了运算符 == 或运算符 != 中的任意一个，就必须两者都定义。这一“两者定义或都不定义”的规则也适用于 < 和 > 运算符以及 <= 和 >= 运算符。C# 编译器不会为你编写这些运算符的任何对应项。无论它们看起来多么明显，你都必须亲自显式编写它们。以下是 Hour 结构体的 == 和 != 运算符：

```
struct Hour
{
    public Hour(int initialValue) => this.value = initialValue;
    ...
    public static bool operator ==(Hour lhs, Hour rhs) => lhs.value == rhs.value;
    public static bool operator !=(Hour lhs, Hour rhs) => lhs.value != rhs.value;
    ...
    private int value;
}
```

这些运算符的返回类型实际上不必是布尔值。但是，如果你使用其他类型，应该有非常充分的理由，否则这些运算符可能会变得非常令人困惑。

## 实现运算符

复数有两个元素：实部和虚部。通常，复数表示为 (x + iy) 的形式，其中 x 是实部，iy 是虚部。x 和 y 的值是普通整数，i 表示 -1 的平方根（这就是为什么 iy 是虚数的原因）。

尽管复数感觉相当晦涩和理论化，但它们在电子学、应用数学、物理学以及工程的许多方面都有众多用途。如果你想了解复数有用的方式和原因，Wikipedia 提供了一篇有用且信息丰富的文章；搜索“复数”。

> 注意 Microsoft .NET 4.0 及更高版本在 System.Numerics 命名空间中包含一个名为 Complex 的结构体，用于实现复数，因此不再真正需要定义此类型的自定义版本。但是，了解如何为此类型实现一些常见运算符仍然很有启发性。

在以下练习中，你将开发一个模拟复数的类型。你将实现复数，表示为一对整数，分别代表实部和虚部的系数 x 和 y。你还将实现使用复数进行简单算术运算所需的运算符。下表总结了如何对一对复数 (a + bi) 和 (c + di) 执行四种主要算术运算：

| 操作 | 计算 |
|---|---|
| (a + bi) + (c + di) | ((a + c) + (b + d)i) |
| (a + bi) - (c + di) | ((a - c) + (b - d)i) |
| (a + bi) * (c + di) | ((a * c - b * d) + (b * c + a * d)i) |
| (a + bi) / (c + di) | (((a * c + b * d) / (c * c + d * d)) + ((b * c - a * d) / (c * c + d * d))i) |

## 创建 Complex 结构体并实现算术运算符

- 1. 启动 Visual Studio 2022，如果它尚未运行。
- 2. 打开 ComplexNumbers 解决方案，它位于你文档文件夹中的 Microsoft Press\VCSBS\ Chapter 22\ComplexNumbers 文件夹中。这是一个控制台应用程序，你将使用它来生成和测试代码。Program.cs 文件包含熟悉的 doWork 方法。




- 3. 在“解决方案资源管理器”中，选择 **ComplexNumbers** 项目。

- 4. 在 **“项目”** 菜单上，选择 **“添加类”**。

- 5. 在“添加新项目 – ComplexNumbers”对话框中，在 **“名称”** 框中键入 **Complex.cs**。然后选择 **“添加”**。

Visual Studio 创建 `Complex` `struct` 并在“代码和文本编辑器”窗口中打开 Complex.cs 文件。

- 6. 将自动整数属性 `Real` 和 `Imaginary` 添加到 `Complex` `struct` 中，如以下加粗代码所示：

```csharp
struct Complex
{
    public int Real { get; set; }
    public int Imaginary { get; set; }
}
```

这些属性将保存复数的实部和虚部。

- 7. 将此处显示的构造函数添加到 `Complex` `struct` 中：

```csharp
struct Complex
{
    ...
    public Complex (int real, int imaginary)
    {
        this.Real = real;
        this.Imaginary = imaginary;
    }
}
```

此构造函数采用两个 `int` 参数，并使用它们来填充 `Real` 和 `Imaginary` 属性。

- 8. 如以下加粗所示，重写 ToString 方法：

```csharp
struct Complex
{
    ...
    public override string ToString() => $"({this.Real} + {this.Imaginary}) ";
}
```

此方法返回表示复数的字符串，形式为 (x + yi)。

- 9. 将重载的 + 运算符添加到 `Complex` `struct` 中，如以下代码中的加粗所示：

```csharp
struct Complex
{
    ...
    public static Complex operator +(Complex lhs, Complex rhs) =>
        new Complex(lhs.Real + rhs.Real, lhs.Imaginary + rhs.Imaginary);
}
```

这是二元加法运算符。它通过执行练习前表中所示的计算，将两个 Complex 对象相加。该运算符返回包含此计算结果的新 Complex 对象。

- 10. 将重载的 - 运算符添加到 Complex struct。

```csharp
struct Complex
{
    ...
    public static Complex operator -(Complex lhs, Complex rhs) =>
        new Complex(lhs.Real - rhs.Real, lhs.Imaginary - rhs.Imaginary);
}
```

此运算符遵循与重载 + 运算符相同的形式。

- 11. 通过将加粗代码添加到 Complex struct 来实现 * 运算符和 / 运算符。

```csharp
struct Complex
{
    ...
    public static Complex operator *(Complex lhs, Complex rhs) =>
        new Complex(lhs.Real * rhs.Real - lhs.Imaginary * rhs.Imaginary,
            lhs.Imaginary * rhs.Real + lhs.Real * rhs.Imaginary);
    public static Complex operator /(Complex lhs, Complex rhs)
    {
        int realElement = (lhs.Real * rhs.Real + lhs.Imaginary * rhs.Imaginary) /
            (rhs.Real * rhs.Real + rhs.Imaginary * rhs.Imaginary);
        int imaginaryElement = (lhs.Imaginary * rhs.Real - lhs.Real * rhs.Imaginary) /
            (rhs.Real * rhs.Real + rhs.Imaginary * rhs.Imaginary);
        return new Complex(realElement, imaginaryElement);
    }
}
```

这些运算符遵循与前两个运算符相同的形式，尽管计算稍微复杂一些。（/ 运算符的计算已分解为两个步骤，以避免代码行过长。）

- 12. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。然后将以下加粗语句添加到 Program 类的 doWork 方法中，并删除 // TODO: 注释：

```csharp
static void doWork()
{
    Complex first = new Complex(10, 4);
    Complex second = new Complex(5, 2);
    Console.WriteLine("First is {first}");
    Console.WriteLine("Second is {second}");

    Complex temp = first + second;
    Console.WriteLine("Add: result is {temp}");
    temp = first - second;
    Console.WriteLine("Subtract: result is {temp}");
    temp = first * second;
    Console.WriteLine("Multiply: result is {temp}");
    temp = first / second;
    Console.WriteLine("Divide: result is {temp}");
}
```

此代码创建表示复数值 (10 + 4i) 和 (5 + 2i) 的两个 Complex 对象。代码显示它们，然后测试刚刚定义的每个运算符，并在每种情况下显示结果。

- 13. 在“调试”菜单上，选择“启动但不调试”。

验证应用程序是否显示以下图像中所示的结果：

![](img/9e8943a8ec32fe260d556824a524bdf0_572_0.png)

- 14. 关闭应用程序，并返回到 Visual Studio 2022 编程环境。

你现在已创建一个模拟复数并支持基本算术运算的类型。

## 重写相等运算符

对于类，相等运算符的默认实现会查看内存中类的地址。如果两个类实例具有相同的地址（即引用同一对象），则认为它们相等。如果要基于类中字段的内容来测试相等性，可以重写 == 和 != 运算符。

对于结构体，== 和 != 运算符会检查字段的内容。如果两个结构体实例的字段具有相同的值，则认为它们相等。这是引用类型（如类）与值类型之间的根本区别之一。

对于结构体，== 和 != 运算符的默认实现使用一种称为反射的通用技术来发现字段，以便比较其内容。虽然此过程适用于任何结构体，并且该实现在 .NET 的各个版本中不断改进，但可能会很慢——尤其是在集合中比较成千上万个结构体时。出于此原因，你可能希望为 == 和 != 运算符提供自己的自定义优化版本。

在这两种情况下（对于结构体和类），如果定义 operator == 和 operator !=，还应重写从 System.Object（如果创建结构体，则为 System.ValueType）继承的 Equals 和 GetHashCode 方法。Equals 方法应表现出与 operator == 相同的行为。（应相互定义其中一个。）GetHashCode 方法由 Microsoft .NET 库中的其他类使用。例如，当将对象用作哈希表中的键时，会在对象上调用 GetHashCode 方法以帮助计算哈希值。（有关详细信息，请参阅 Visual Studio 2022 附带的 .NET 参考文档。）此方法只需返回一个区分性的整数值。但是，不要从所有对象的 GetHashCode 方法返回相同的整数，因为这将使哈希算法失效。

最后，如果创建记录类型，请勿重写 operator == 和 operator != 的默认实现。记录会自动实现值相等性；这是使用记录的主要原因之一。当类型模拟数据并应实现值相等性时，请考虑定义记录而不是结构体。

在下一个练习中，你将扩展 Complex struct 并提供相等运算符 == 和 !=

## 实现相等运算符

- 1. 在 Visual Studio 2022 中，在“代码和文本编辑器”窗口中显示 Complex.cs 文件。

- 2. 将 == 和 != 运算符添加到 Complex struct 中，如以下示例中的加粗所示：

```csharp
struct Complex
{
    ...
    public static bool operator ==(Complex lhs, Complex rhs) => lhs.Equals(rhs);
    public static bool operator !=(Complex lhs, Complex rhs) => !(lhs.Equals(rhs));
}
```

请注意，这两个运算符都使用 Equals 方法。此方法将类的一个实例与作为参数指定的另一个实例进行比较。如果它们具有等效值，则返回 true；否则返回 false。如所述，必须为此方法提供自己的实现，以便相等运算符按预期工作。

- 3. 通过添加以下加粗代码来重写 Complex struct 中的 Equals 方法：

```csharp
struct Complex
{
    ...
    public override bool Equals(Object obj)
    {
        if (obj is Complex)
        {
            Complex compare = (Complex)obj;
            return (this.Real == compare.Real) &&
                   (this.Imaginary == compare.Imaginary);
        }
        else
        {
            return false;
        }
    }
}
```

Equals 方法将 Object 作为参数。此代码验证参数的类型是否确实是 Complex 对象。如果是，此代码会比较当前实例和传入参数中 Real 和 Imaginary 属性的值。如果相同，则该方法返回 true；否则返回 false。如果传入的参数不是 Complex 对象，则该方法返回 false。

- 4. 在“生成”菜单上，选择“重新生成解决方案”。

“错误列表”窗口显示以下警告消息：

> 'ComplexNumbers.Complex' 重写了 Object.Equals(object o) 但未重写 Object.GetHashCode()
> 'ComplexNumbers.Complex' 定义了 operator == 或 operator != 但未重写 Object.GetHashCode()

如果定义 != 和 == 运算符，还应重写从 System.Object 继承的 GetHashCode 方法。

> 注意 如果“错误列表”窗口不可见，请在“视图”菜单上选择“错误列表”。

- 5. 通过添加以下加粗代码，将 GetHashCode 方法重写到 Complex struct 中。此实现只是调用从 Object 类继承的方法，但如果你愿意，可以提供自己的机制来为对象生成哈希代码。

```csharp
struct Complex
{
    ...
    public override int GetHashCode()
    {
        return base.GetHashCode();
    }
}
```

- 6. 在“生成”菜单上，选择“重新生成解决方案”。

验证解决方案现在可以生成且不报告任何警告。




- 7. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。然后将以粗体显示的以下代码添加到 doWork 方法的末尾：

```
static void doWork()
{
    ...
    if (temp == first)
    {
        Console.WriteLine("Comparison: temp == first");
    }
    else
    {
        Console.WriteLine("Comparison: temp != first");
    }

    if (temp == temp)
    {
        Console.WriteLine("Comparison: temp == temp");
    }
    else
    {
        Console.WriteLine("Comparison: temp != temp");
    }
}
```

> 注意 表达式 temp == temp 会生成警告消息“对同一变量进行比较；您是否想与其他内容进行比较？” 在这种情况下，您可以忽略该警告，因为此比较是故意的；它是为了验证 == 运算符是否按预期工作。

- 8. 在“调试”菜单上，选择“启动但不调试”。然后验证显示的最后两条消息是这些：
- 比较: temp != first
- 比较: temp == temp

- 9. 关闭应用程序，然后返回到 Visual Studio 2022。

## 了解转换运算符

有时，您需要将一种类型的表达式转换为另一种类型。例如，以下方法使用单个 double 参数进行声明：

```
class Example
{
    public static void MyDoubleMethod(double parameter)
    {
        ...
    }
}
```

您可能合理地期望，当代码调用 MyDoubleMethod 时，只能使用 double 类型的值作为参数，但事实并非如此。C# 编译器也允许使用其他类型的参数调用 MyDoubleMethod，但前提是参数的值可以转换为 double。例如，如果您提供一个 int 参数，编译器会生成代码，在调用方法时将参数的值转换为 double。

## 提供内置转换

内置类型具有一些内置转换。例如，如前所述，int 可以隐式转换为 double。隐式转换不需要特殊语法，并且永远不会引发异常。

```
Example: MyDoubleMethod(42); // implicit int-to-double conversion
```

隐式转换有时也称为扩大转换，因为结果比原始值更宽——它至少包含与原始值一样多的信息，且不会丢失任何信息。在 int 和 double 的情况下，double 的范围大于 int，所有 int 值都有等效的 double 值。但是，反之不成立，double 值不能隐式转换为 int：

```
class Example
{
    public static void MyMethod(int parameter)
    {
        ...
    }
}
...
Example.MyMethod(42.0); // compile-time error
```

当将 double 转换为 int 时，存在丢失信息的风险，因此转换不会自动执行。（考虑如果 MyMethod 的参数是 42.5 会发生什么。这应如何转换？）double 可以转换为 int，但转换需要显式表示法（强制转换）：

```
Example: MyMethod((int)42.0);
```

显式转换有时也称为缩小转换，因为结果比原始值更窄（即，它可以包含更少的信息），并且如果结果值超出目标类型的范围，则可能引发 OverflowException 异常。在 C# 中，您可以为自定义用户定义类型创建转换运算符，以控制将值转换为其他类型是否合理，并且还可以指定这些转换是隐式还是显式。

## 实现用户定义的转换运算符

声明用户定义转换运算符的语法与声明重载运算符的语法类似，但存在一些重要差异。以下是一个允许 Hour 对象隐式转换为 int 的转换运算符：

```
struct Hour
{
    ...
    public static implicit operator int(Hour from)
    {
        return from.value;
    }

    private int value;
}
```

转换运算符必须是 public，并且也必须是 static。您要转换的源类型声明为参数（在此例中为 Hour），您要转换的目标类型在关键字 operator 之后声明为类型名（在此例中为 int）。在关键字 operator 之前不指定返回类型。

声明自己的转换运算符时，必须指定它们是隐式转换运算符还是显式转换运算符。为此，请使用 implicit 和 explicit 关键字。前面示例中所示的 Hour 到 int 转换运算符是隐式的，这意味着 C# 编译器可以使用它而无需强制转换。

```
class Example
{
    public static void MyOtherMethod(int parameter) { ... }
    public static void Main()
    {
        Hour lunch = new Hour(12);
        Example.MyOtherMethod(lunch); // implicit Hour to int conversion
    }
}
```

如果转换运算符是用 explicit 声明的，则前面的示例将无法编译，因为显式转换运算符需要强制转换。

```
Example.MyOtherMethod((int)lunch); // explicit Hour to int conversion
```

何时应将转换运算符声明为 explicit 或 implicit？如果转换始终安全、不会冒丢失信息的风险且不会引发异常，则可以将其定义为隐式转换。否则，应将其声明为显式转换。从 Hour 转换为 int 始终是安全的——每个 Hour 都有对应的 int 值——因此将其设为隐式是合理的。将 string 转换为 Hour 的运算符应为显式，因为并非所有字符串都表示有效的 Hour。（字符串 7 没问题，但您如何将字符串 Hello, World 转换为 Hour 呢？）

## 重新探讨创建对称运算符

转换运算符提供了解决提供对称运算符问题的替代方法。例如，与如前面所示为 Hour 结构提供三个版本的 operator +（Hour + Hour、Hour + int 和 int + Hour）不同，您可以提供一个版本的 operator +（接受两个 Hour 参数）和一个隐式 int 到 Hour 转换，如下所示：

```
struct Hour
{
    public Hour(int initialValue) => this.value = initialValue;
    public static Hour operator +(Hour lhs, Hour rhs) => new Hour(lhs.value + rhs.value);
    public static implicit operator Hour(int from) => new Hour(from);
    ...
    private int value;
}
```

如果将 Hour 与 int 相加（无论顺序如何），C# 编译器会自动将 int 转换为 Hour，然后使用两个 Hour 参数调用 operator +，如下所示：

```
void Example(Hour a, int b)
{
    Hour eg1 = a + b; // b converted to an Hour
    Hour eg2 = b + a; // b converted to an Hour
}
```

## 编写转换运算符

在本章的最后一个练习中，您将向 Complex 结构体添加转换运算符。您将从编写一对转换运算符开始，这些运算符在 int 类型和 Complex 类型之间进行转换。将 int 转换为 Complex 对象始终是安全的且永远不会丢失信息（因为 int 实际上只是没有虚部的复数）。您将实现此操作作为隐式转换运算符。但是，反之不成立——要将 Complex 对象转换为 int，必须舍弃虚部。因此，您将实现此转换运算符为显式。

### 实现转换运算符

- 1. 返回到 Visual Studio 2022，并在“代码和文本编辑器”窗口中显示 Complex.cs 文件。
- 2. 将以下代码中以粗体显示的构造函数添加到 Complex 结构体中，位置紧跟在现有构造函数之后且在 ToString 方法之前。此新构造函数接受单个 int 参数，并使用它来初始化 Real 属性。Imaginary 属性设置为 0。

```
struct Complex
{
    ...
    public Complex(int real)
    {
```



this.Real = real;
this.Imaginary = 0;
}
}
...

- 3. 将下面以粗体显示的隐式转换运算符添加到 Complex 结构体中：

```
struct Complex
{
    ...
    public static implicit operator Complex(int from) => new Complex(from);
    ...
}
```

此运算符通过返回使用你在上一步中创建的构造函数构建的 Complex 结构体的新实例，将 int 转换为 Complex 对象。

- 4. 将下面以粗体显示的显式转换运算符添加到 Complex 结构体中：

```
struct Complex
{
    ...
    public static explicit operator int(Complex from) => from.Real;
    ...
}
```

此运算符接受一个 Complex 对象并返回 Real 属性的值。此转换会丢弃复数的虚部。

- 5. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。然后将下面以粗体显示的代码添加到 doWork 方法的末尾：

```
static void doWork()
{
    ...
    Console.WriteLine("Current value of temp is {temp}");
    if (temp == 2)
    {
        Console.WriteLine("Comparison after conversion: temp == 2");
    }
    else
    {
        Console.WriteLine("Comparison after conversion: temp != 2");
    }
    temp += 2;
    Console.WriteLine("Value after adding 2: temp = {temp}");
}
```

这些语句测试将 int 转换为 Complex 对象的隐式运算符。if 语句将 Complex 对象与 int 进行比较。编译器生成的代码会先将 int 转换为 Complex 对象，然后调用 Complex 结构体的 == 运算符。向 temp 变量添加 2 的语句会将 int 值 2 转换为 Complex 对象，然后使用 Complex 结构体的 + 运算符。

- 6. 将下面以粗体显示的语句添加到 doWork 方法的末尾：

```
static void doWork()
{
    ...
    int tempInt = temp;
    Console.WriteLine("Int value after conversion: tempInt == {tempInt}");
}
```

第一条语句尝试将 Complex 对象赋值给 int 变量。第二条语句显示结果。

- 7. 在“生成”菜单上，选择“重新生成解决方案”。

解决方案生成失败，编译器在“错误列表”窗口中报告以下错误：

```
Cannot implicitly convert type 'ComplexNumbers.Complex' to 'int'. An explicit conversion exists (are you missing a cast?)
```

将 Complex 对象转换为 int 的运算符是显式转换运算符，因此你必须指定强制转换。

- 8. 修改尝试将 Complex 值存储在 int 变量中的语句以使用强制转换，如下所示：

```
int tempInt = (int)temp;
```

- 9. 在“调试”菜单上，选择“启动但不调试”。然后验证解决方案是否生成成功，并且显示的最后四条消息如下所示：

```
Current value of temp is (2 + 0i)
Comparison after conversion: temp == 2
Value after adding 2: temp = (4 + 0i)
Int value after conversion: tempInt == 4
```

- 10. 关闭应用程序，然后返回到 Visual Studio 2022。

## 摘要

在本章中，你学习了如何重载运算符以及提供特定于类或结构体的功能。你实现了几个常见的算术运算符，并创建了可用于比较类实例的运算符。最后，你学习了如何创建隐式和显式转换运算符。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行，并转到第 23 章“使用任务提高吞吐量”。

- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果出现保存对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行此操作 |
| --- | --- |
| 实现运算符 | 编写关键字 public 和 static，后跟返回类型，后跟关键字 operator，后跟正在声明的运算符符号，后跟括号内的适当参数。在方法体中实现运算符的逻辑。例如：`public static Complex { public static bool operator==(Complex lhs, Complex rhs) { ... // Implement logic for == operator } ... }` |
| 定义转换运算符 | 编写关键字 public 和 static，后跟关键字 implicit 或 explicit，后跟关键字 operator，后跟数据正在转换为的类型，后跟作为括号内单个参数的数据正在转换自的类型。例如：`struct Complex { ... public static implicit operator Complex(int from) { ... // code to convert from an int } ... }` |

# 第四部分

## 使用 C# 生成通用 Windows 平台应用程序

- 第 23 章 使用任务提高吞吐量 .... 559
- 第 24 章 通过执行异步操作提高响应时间 .... 599
- 第 25 章 为通用 Windows 平台应用实现用户界面 .... 641
- 第 26 章 在通用 Windows 平台应用中显示和搜索数据 .... 687
- 第 27 章 从通用 Windows 平台应用访问远程数据库 .... 717

到目前为止，你已对 C# 语言的语法和语义有了深入的掌握。现在是时候探讨如何利用这些知识来充分利用 Windows 11 提供的功能，构建可在从台式机到智能手机等各种设备上不加修改地运行的应用程序。你可以使用通用 Windows 平台 (UWP) 应用程序框架构建在不同环境中运行的应用程序。UWP 应用程序可以检测并适应其运行所在的硬件。它们可以通过触摸屏或语音命令接收输入，并且 UWP 应用可以设计为感知其运行所在设备的位置和方向。你还可以构建云连接的应用程序；这些应用程序不绑定到特定计算机，而是可以在用户登录到另一台设备时跟随用户。简而言之，Visual Studio 2022 提供了开发高度移动、高度图形化、高度连接的应用程序所需的工具，这些应用程序几乎可以在任何地方运行。

第四部分将向你介绍构建 UWP 应用程序的要求。你将看到作为 .NET 一部分开发的异步编程模型示例。你还将学习如何构建连接到云以以自然且易于导航的方式检索和呈现复杂信息的 UWP 应用程序。

## 使用任务提高吞吐量

完成本章后，你将能够：

- 描述在应用程序中实现并行操作的好处。
- 解释并行化与可用处理器核心数量之间的关系。
- 使用 Task 类和 Parallel 类在应用程序中创建和运行并行操作。
- 取消长时间运行的任务并处理并行操作引发的异常。

在本书的大部分内容中，你学习了如何使用 C# 编写以单线程方式运行的程序。所谓单线程，是指在任一时刻，程序执行一条指令。然而，这并不总是应用程序采用的最高效方法。如果你拥有合适的处理资源，将某些应用程序划分为可并发运行的并行执行路径，可能会使其运行得更快。

本章旨在通过最大限度地利用可用处理能力来提高应用程序的吞吐量。具体而言，你将学习如何使用 Task 对象将有效的多任务处理应用于计算密集型应用程序。

### 为什么使用并行处理执行多任务？

在应用程序中执行多任务主要有两个原因：

- **提高响应能力** 长时间运行的操作可能涉及不需要处理器时间的任务。常见示例包括读取或写入本地磁盘以及跨网络发送和接收数据等 I/O 密集型操作。在这两种情况下，程序在等待操作完成时浪费 CPU 周期是没有意义的，因为程序本可以做更有用的事情，例如响应用户输入。大多数移动设备用户都将这种响应能力视为理所当然，例如，他们不希望平板电脑在发送和接收电子邮件时简单地停止。第 24 章“通过执行异步操作提高响应时间”将更详细地讨论此主题。





要提高可伸缩性，如果某个操作是 CPU 密集型的，你可以通过高效利用可用的处理资源，并使用这些资源来缩短执行操作所需的时间，从而提高可伸缩性。开发人员可以确定哪些操作包含可以并行执行的任务，并安排这些元素并发运行。随着添加更多计算资源，可以并行运行更多此类任务的实例。直到最近，此模型仅适用于科学和工程系统，这些系统要么拥有多个 CPU，要么可以将处理分布在网络连接的不同计算机上。然而，大多数现代计算设备现在都包含能够支持真正多任务处理的强大 CPU，许多操作系统提供原语，使你可以非常轻松地并行化任务。

## 多核处理器的兴起

21世纪初，一台不错的个人电脑价格在800到1,500美元之间。如今，一台不错的个人电脑价格仍然差不多——即使在20年的价格通胀之后。

如今典型计算机的规格可能包括运行速度在3 GHz到5 GHz之间的处理器、超过1,000 GB的硬盘存储（可能使用固态技术以提高速度）、8 GB到16 GB的RAM、高速高分辨率图形、快速网络接口和可重写DVD驱动器。相比之下，17年前典型机器的处理器速度在500 MHz到1 GHz之间。80 GB是一个大硬盘，Windows在256 MB或更少的RAM下运行得相当不错，可重写CD驱动器价格远超100美元，可重写DVD驱动器罕见且极其昂贵。这就是技术进步的乐趣：硬件越来越快、越来越强大，价格却越来越便宜。

这不是新趋势。1965年，Intel联合创始人Gordon E. Moore撰写了一篇题为“Cramming More Components onto Integrated Circuits”的论文，讨论了组件日益微型化如何使更多晶体管能够嵌入硅芯片，以及随着技术变得更加普及和生产成本下降，经济学将规定到1975年需要在单个芯片上挤入多达65,000个组件。Moore的观察导致了常被称为_摩尔定律_的格言，该格言指出可以廉价地放置在集成电路上的晶体管数量将呈指数增长，大约每两年翻一番。（实际上，Moore最初比这更乐观，假设晶体管数量可能每年翻一番，但他后来修改了计算。）

能够将晶体管紧密排列在一起，使得数据在它们之间传递得更快。这意味着我们可以期望芯片制造商以几乎不间断的速度生产更快、更强大的微处理器，使软件开发人员能够编写更复杂、运行更快的软件。

关于电子元件微型化的摩尔定律，即使半个世纪后仍然成立。然而，物理学开始介入。当无论晶体管多么小或多么密集地排列，都无法在单个芯片上的晶体管之间以更快的速度传输信号时，就会出现极限。对软件开发人员来说，这种限制最明显的结果是处理器不再以相同的速度变快。十五年前，快速处理器的运行速度为3 GHz。今天，快速处理器的运行速度为5 GHz。这仍然是速度的显著提升，但规模不如摩尔定律。

处理器在组件之间传输数据速度的极限，促使芯片公司寻找增加处理器可完成工作量的替代机制。结果是，大多数现代处理器现在都有两个或多个处理器核心。实际上，芯片制造商在同一芯片上放置了多个处理器，并添加了必要的逻辑，使它们能够相互通信和协调。四核（四个核心）和八核处理器现在很常见，拥有16、32和64个核心的芯片也可用。此外，双核和四核处理器的价格现在足够低，以至于它们成为笔记本电脑、平板电脑和智能手机的预期元素。因此，虽然处理器不再提速，但你现在可以期望在单个芯片上获得更多处理器。

这对C#开发人员意味着什么？在多核处理器出现之前，你可以通过在更快的处理器上运行单线程应用程序来简单地加速它。使用多核处理器后，情况不再如此。单线程应用程序在单核、双核或四核处理器上运行速度相同，前提是它们都具有相同的时钟频率。区别在于，在双核处理器上，就你的应用程序而言，一个处理器核心将处于空闲状态，而在四核处理器上，三个核心将只是滴答作响，等待工作。为了充分利用多核处理器，你必须编写能够利用多任务处理的应用程序。

## 使用Microsoft .NET实现多任务处理

多任务处理是同时做多件事的能力。这是那些容易描述但直到最近才难以实现的概念之一。

在最佳场景中，运行在多核处理器上的应用程序执行的并发任务数量与可用处理器核心数量一样多，使每个核心都保持忙碌。然而，要实现并发，你必须考虑许多问题，包括以下问题：

- 如何将应用程序划分为一组并发操作？
- 如何安排一组操作在多个处理器上并发执行？
- 如何确保尝试执行的并发操作数量不超过可用处理器的数量？
- 如果某个操作被阻塞（例如在等待I/O完成时），如何检测到这一点，并安排处理器运行不同的操作，而不是空闲等待？
- 如何确定一个或多个并发操作何时完成？

对应用程序开发人员来说，第一个问题是应用程序设计的问题。其余问题取决于编程基础设施。Microsoft在System.Threading.Tasks命名空间中提供Task类和一组相关类型，以帮助解决这些问题。

重要：应用程序设计这一点是根本性的。如果应用程序在设计时没有考虑多任务处理，那么无论你给它多少处理器核心，它都不会比在单核机器上运行得更快。

### 任务、线程和线程池

Task类是并发操作的抽象。你创建Task对象来运行一段代码。如果有足够的处理器或处理器核心，你可以实例化多个Task对象并并行运行它们。

注意：从现在起，我将使用“处理器”一词来指代单核处理器或多核处理器上的单个处理器核心。

在内部，Windows运行时(WinRT)使用Thread对象和ThreadPool类实现任务并为其调度执行。多线程和线程池自.NET 1.0版本起就作为.NET的一部分提供。如果你正在构建传统桌面应用程序，可以在代码中直接使用System.Threading命名空间中的Thread类。但是，Thread类不适用于通用Windows平台(UWP)应用。相反，你使用Task类。

Task类为线程提供了一个强大的抽象，你可以轻松区分应用程序中的并行化程度（任务）和并行化单元（线程）。在单处理器计算机上，这些项目通常是相同的。但是，在具有多个处理器或多核处理器的计算机上，它们是不同的。

如果你直接基于线程设计程序，你会发现你的应用程序可能无法很好地伸缩。程序将使用你显式创建的线程数量，操作系统只会调度该数量的线程。如果线程数量远远超过可用处理器的数量，这可能导致过载和响应时间差。如果线程数量少于处理器数量，也可能导致效率低下和吞吐量差。

WinRT优化实现一组并发任务所需的线程数量，并根据可用处理器的数量高效调度它们。它实现了一个排队机制，将工作负载分配给分配给线程池（使用ThreadPool对象实现）的一组线程。当程序创建Task对象时，任务会被添加到全局队列中。当线程可用时，任务会从全局队列中移除并由该线程执行。ThreadPool类实现了许多优化，并使用工作窃取算法来确保线程被高效调度。

创建用于处理任务的线程数量不一定与处理器数量相同。取决于工作负载的性质，一个或多个处理器可能正在为其他应用程序和服务执行高优先级工作。因此，你的应用程序的最佳线程数量可能少于机器中的处理器数量。或者，



应用程序中的一个或多个线程可能正在等待长时间运行的内存访问、I/O 或网络操作完成，从而使相应的处理器空闲。在这种情况下，最佳线程数可能多于可用处理器的数量。WinRT 遵循一种称为 _爬山算法_ 的迭代策略，以动态确定当前工作负载的理想线程数。

关键点是，你在代码中所要做的就是将应用程序划分为可并行运行的任务，即 _分区_。WinRT 根据计算机的处理器架构和工作负载，负责创建适当数量的线程，将你的任务与这些线程关联，并安排它们高效运行。

![](img/9e8943a8ec32fe260d556824a524bdf0_588_0.png)

> **注意** 将工作划分为过多任务并无妨，因为 WinRT 会尝试只运行尽可能实际的并发线程数量。事实上，我们鼓励你 _过度分区_ 你的工作，因为这有助于确保当你将应用程序移至拥有更多可用处理器的计算机时，应用程序能够进行扩展。

## 创建、运行和控制任务

你可以使用 Task 构造函数创建 Task 对象。此构造函数已重载，但所有版本都要求你提供 Action 委托作为参数。第 20 章“解耦应用程序逻辑和处理事件”说明，Action 委托引用不返回值的方法。Task 对象在计划运行时会调用此委托。以下示例创建一个使用委托运行名为 doWork 的方法的 Task 对象：

```
Task task = new Task(doWork);
...
private void doWork()
{
    // The task runs this code when it is started
    ...
}
```

![](img/9e8943a8ec32fe260d556824a524bdf0_588_1.png)

> **提示** 默认 Action 类型引用不接受参数的方法。Task 构造函数的其他重载接受 Action<object> 参数，该参数表示引用接受单个对象参数的方法的委托。使用这些重载，你可以将数据传递给任务运行的方法。以下代码显示一个示例：

```
Action<object> action;
action = doWorkWithObject;
object parameterData = ...;
Task task = new Task(action, parameterData);
...
private void doWorkWithObject(object o)
{
    ...
}
```

创建 Task 对象后，可以使用 Start 方法运行它，如下所示：

```
Task task = new Task(...);
task.Start();
```

Start 方法已重载，你可以选择性地指定 TaskCreationOptions 对象，以提供关于如何计划和运行任务的提示。

> **详细信息**。有关 TaskCreationOptions 枚举的更多信息，请查阅描述 Visual Studio 附带的 .NET 类库的文档。

创建和运行任务是一个非常常见的过程，Task 类提供了静态 Run 方法，可用于合并这些操作。Run 方法接受一个 Action 委托，指定要执行的操作（类似于 Task 构造函数），但会立即运行任务。它返回对 Task 对象的引用。你可以这样使用它：

```
Task task = Task.Run(() => doWork());
```

任务运行的方法完成后，任务结束，用于运行任务的线程可以回收以执行另一个任务。

任务完成后，你可以通过创建延续来安排立即计划另一个任务。为此，请调用 Task 对象的 ContinueWith 方法。当 Task 对象执行的操作完成时，计划程序会自动创建一个新 Task 对象来运行 ContinueWith 方法指定的操作。延续指定的方法期望一个 Task 参数，计划程序会将已完成任务的引用传递给该方法。ContinueWith 返回的值是对新 Task 对象的引用。以下代码示例创建一个运行 doWork 方法的 Task 对象，并指定一个延续，在第一个任务完成时在新任务中运行 doMoreWork 方法：

```
Task task = new Task(doWork);
task.Start();
Task newTask = task.ContinueWith(doMoreWork);
...
private void doWork()
{
    // The task runs this code when it is started
    ...
}
private void doMoreWork(Task task)
{
    // The continuation runs this code when doWork completes
    ...
}
```

ContinueWith 方法有大量重载，你可以提供指定其他项的参数，包括 TaskContinuationOptions 值。TaskContinuationOptions 类型是一个枚举，包含 TaskCreationOptions 枚举中的值的超集。可用的其他值包括以下内容：

- **NotOnCanceled 和 OnlyOnCanceled** NotOnCanceled 选项指定，仅在先前操作完成且未取消时才运行延续。OnlyOnCanceled 选项指定，仅在先前操作被取消时才运行延续。本章后面的“取消任务和处理异常”部分介绍了如何取消任务。

- **NotOnFaulted 和 OnlyOnFaulted** NotOnFaulted 选项指示，仅在先前操作完成且未引发未处理异常时才运行延续。OnlyOnFaulted 选项导致延续仅在先前操作引发未处理异常时运行。“取消任务和处理异常”部分提供了有关如何在任务中管理取消的更多信息。

- **NotOnRanToCompletion 和 OnlyOnRanToCompletion** NotOnRanToCompletion 选项指定，仅在先前操作未成功完成时才运行延续；它必须要么被取消，要么引发异常。OnlyOnRanToCompletion 导致延续仅在先前操作成功完成时运行。

以下代码示例演示如何向任务添加延续，该延续仅在初始操作未引发未处理异常时运行：

```
Task task2 = ...
task2.Start();
...
task2.Wait(); // Wait at this point until task2 completes
```

调用并行操作的应用程序的一个常见要求是同步任务。Task 类提供 Wait 方法，该方法实现了简单的任务协调机制。使用此方法，你可以挂起当前线程的执行，直到指定任务完成，如下所示：

```
Task task2 = ... task2.Start(); ... task2.Wait(); // Wait at this point until task2 completes
```

你可以使用 Task 类的静态 WaitAll 和 WaitAny 方法等待一组任务。这两个方法都接受一个包含一组 Task 对象的 params 数组。WaitAll 方法会一直等待，直到所有指定任务均已完成；WaitAny 会一直等待，直到至少一个指定任务完成。你可以这样使用它们：

```
Task.WaitAll(task1, task2); // Wait for both task and task2 to complete
Task.WaitAny(task1, task2); // Wait for either task or task2 to complete
```

## 使用 Task 类实现并行

在下一个练习中，你将使用 Task 类将应用程序中处理器密集型代码并行化，并了解这种并行化如何通过将计算分布到多个处理器核心来缩短应用程序的运行时间。名为 GraphDemo 的应用程序由一个使用 Image 控件显示图表的页面组成。该应用程序通过执行复杂计算来绘制图表的点。

> 注意。本章中的练习旨在在具有多核处理器的计算机上运行。如果你使用的是单核 CPU，则不会观察到相同的效果。此外，你将在调试模式下运行应用。此模式未针对最大性能进行优化，但它提供了在发布模式下不可用的性能信息。只要你使用此应用以相同模式运行所有测试，结果就能提供有效的性能比较。在练习之间不应启动任何其他程序或服务，因为这些可能会影响你看到的结果。

## 检查并运行 GraphDemo 单线程应用程序

- 1. 启动 Microsoft Visual Studio 2022（如果尚未运行）。

- 2. 打开 GraphDemo 解决方案，该解决方案位于你的“文档”文件夹中的 \\Microsoft Press\\VCBS\\Chapter 23\\ GraphDemo 文件夹中。这是一个 UWP 应用。

- 3. 在“解决方案资源管理器”中，在 GraphDemo 项目中，双击 MainPage.xaml 以在设计视图窗口中显示窗体。

除了定义布局的 Grid 控件之外，窗体还包含以下重要控件：

- **名为 graphImage 的 Image 控件** 此图像控件显示应用程序呈现的图表。

- **名为 plotButton 的 Button 控件** 用户选择此按钮以生成图表数据并在 graphImage 控件中显示它。

> 注意。为了保持本练习中应用程序操作的简单性，它在页面上显示按钮。在生产 UWP 应用中，此类按钮应位于命令栏上。

- **名为 duration 的 TextBlock 控件** 应用程序在此标签中显示生成和呈现图表数据所花费的时间。





- 4. 在“解决方案资源管理器”中，展开 **MainPage.xaml** 文件，然后双击 **MainPage.xaml.cs** 以在“代码和文本编辑器”窗口中显示窗体的代码。

窗体使用名为 graphBitmap 的 WriteableBitmap 位图（定义于 Windows.UI.Xaml.Media.Imaging 命名空间）来渲染图形。plotButton_Click 方法中的代码创建此对象，但类实例变量 pixelWidth 和 pixelHeight 分别指定 WriteableBitmap 对象的水平和垂直分辨率：

```
public partial class MainPage : Window
{
    // Reduce pixelWidth and pixelHeight if there is insufficient memory available
    private int pixelWidth = 10000;
    private int pixelHeight = 5000;
    ...
}
```

> **注意** 此应用程序是在配备 8 GB 内存的台式计算机上开发和测试的。（它也在 4 GB 计算机上进行了测试。）如果计算机可用内存少于此值，可能需要降低 pixelWidth 和 pixelHeight 变量中的值；否则，应用程序可能会生成 OutOfMemoryException 异常，导致应用程序无提示地终止。
> 
> 如果计算机性能更强，请不要尝试增加这些值；UWP 模型对应用程序可使用的内存量有限制——即使在台式计算机上，目前也限制在约 2 GB 左右。如果超过此值，应用程序可能会无提示地终止。此限制背后的理由是，运行 UWP 应用程序的许多设备内存受限，且不应允许单个应用耗尽所有可用内存资源，从而损害其他应用。

- 5. 检查 plotButton_Click 方法的代码：

```
private void plotButton_Click(object sender, RoutedEventArgs e)
{
    ...
    Random rand = new Random();
    redValue = (byte)rand.Next(0xFF);
    greenValue = (byte)rand.Next(0xFF);
    blueValue = (byte)rand.Next(0xFF);

    int dataSize = bytesPerPixel * pixelWidth * pixelHeight;
    byte[] data = new byte[dataSize];

    Stopwatch watch = Stopwatch.StartNew();
    generateGraphData(data);
    duration.Text = String.Format("Duration (ms): {watch.ElapsedMilliseconds}");
    WriteableBitmap graphBitmap = new WriteableBitmap(pixelWidth, pixelHeight);
    using (Stream pixelStream = graphBitmap.PixelBuffer.AsStream())
    {
        pixelStream.Seek(0, SeekOrigin.Begin);
        pixelStream.Write(data, 0, data.Length);
        graphBitmap.Invalidate();
        graphImage.Source = graphBitmap;
    }
    ...
}
```

当用户选择 plotButton 按钮时，将运行此方法。在后续练习中，您将多次选择此按钮，从而可以看到每次此方法为要绘制的红、绿、蓝点生成一组随机强度值时，都会绘制出新版本的图形。（每次选择此按钮时，图形的颜色都会不同。）

接下来的两行代码将实例化一个字节数组，用于存储图形数据。该数组的大小取决于 WriteableBitmap 对象的分辨率，由 pixelWidth 和 pixelHeight 字段确定。此大小必须按渲染每个像素所需的内存量进行缩放。WriteableBitmap 类为每个像素使用 4 个字节，用于指定每个像素的相对红、绿、蓝强度和 Alpha 混合值。（Alpha 混合值决定像素的透明度和亮度。）

watch 变量是一个 System.Diagnostics.Stopwatch 对象。Stopwatch 类型用于计时操作，非常有用。Stopwatch 类型的静态 StartNew 方法创建一个 Stopwatch 对象的新实例并启动它。可以通过检查 ElapsedMilliseconds 属性来查询 Stopwatch 对象的运行时间。

generateGraphData 方法使用要由 WriteableBitmap 对象显示的图形数据填充 data 数组。您将在下一步中检查此方法。

当 generateGraphData 方法完成后，经过的时间（以毫秒为单位）将显示在 duration TextBox 控件中。

最后一块代码创建 graphBitmap WriteableBitmap 对象。data 数组中保存的信息将被复制到此对象中以进行渲染。最简单的技术是创建一个内存流，可用于填充 WriteableBitmap 对象的 PixelBuffer 属性。然后，可以使用此流的 Write 方法将 data 数组的内容复制到此缓冲区。WriteableBitmap 类的 Invalidate 方法请求操作系统使用缓冲区中保存的信息重新绘制位图。Image 控件的 Source 属性指定 Image 控件应显示的数据。最后一条语句将 Source 属性设置为 WriteableBitmap 对象。

- 6. 检查此处显示的 generateGraphData 方法的代码：

```
private void generateGraphData(byte[] data)
{
    double a = pixelWidth / 2;
    double b = a * a;
    double c = pixelHeight / 2;
    for (double x = 0; x < a; x++)
    {
        double s = x * x;
        double p = Math.Sqrt(b - s);
        for (double j = -p; j < p; j += 3)
        {
            double r = Math.Sqrt(s + j * j) / a;
            double q = (r - 1) * Math.Sin(24 * r);
            double y = j / 3 + (q * c);
            plotXY(data, (int)(x + pixelWidth / 2), (int)(y + (pixelHeight / 2)));
            plotXY(data, (int)(x + pixelWidth / 2), (int)(y + (pixelHeight / 2)));
        }
    }
}
```

此方法执行一系列计算，以绘制相当复杂图形的点。（实际计算不重要；它只是生成一个外观吸引人的图形。）在计算每个点时，它会调用 plotXY 方法，以设置 data 数组中与这些点对应的适当字节。图形的点围绕 x 轴反射，因此每次计算都会调用 plotXY 方法两次：一次用于 x 坐标的正值，一次用于负值。

- 7. 检查 plotXY 方法：

```
private void plotXY(byte[] data, int x, int y)
{
    int pixelIndex = (x + y * pixelWidth) * bytesPerPixel;
    data[pixelIndex] = blueValue;
    data[pixelIndex + 1] = greenValue;
    data[pixelIndex + 2] = redValue;
    data[pixelIndex + 3] = 0xBF;
}
```

此方法设置 data 数组中与作为参数传递的 x 坐标和 y 坐标对应的适当字节。每个绘制的点对应一个像素，每个像素由 4 个字节组成，如前所述。任何未设置的像素都显示为黑色。Alpha 混合字节的值 0xBF 表示相应的像素应以中等强度显示。如果降低此值，像素将变得更暗。将值设置为 0xFF（字节的最大值）将以最亮强度显示像素。

- 8. 在 Visual Studio 工具栏中，确保平台设置为 x64。然后，在“调试”菜单上，选择“开始调试”以生成并运行应用程序。

> **重要** 如果平台设置为 x86，应用程序在运行时可能会因内存资源不足而崩溃。x64 应用程序可访问的内存远比 x86 应用程序多，而此应用程序使用大量内存！

- 9. 当“Graph Demo”窗口出现时，选择“Plot Graph”，然后等待。

请耐心等待。应用程序通常需要几秒钟来生成和显示图形，在此期间应用程序无响应。（第 24 章解释了原因，以及如何避免此行为。）

以下图像显示了图形。请注意 Duration (ms) 标签中的值。在此示例中，应用程序花费了 1,213 毫秒 (ms) 来生成数据。（这不包括实际渲染图形的时间，可能还需要几秒钟。）

> Note 此应用程序在运行 3.10 GHz 多核处理器的计算机上运行。如果您使用的是核心数不同的较慢或更快的处理器，您的时间可能会有所不同。

![](img/9e8943a8ec32fe260d556824a524bdf0_595_0.png)





- 10. 再次选择“绘制图表”，并记录重新绘制图表所需的时间。重复此操作多次以获取平均值。

> 注意 你可能会偶尔发现图表出现所需的时间更长。这种情况通常发生在你的计算机内存接近容量上限，而 Windows 需要在内存和磁盘之间分页数据时。如果遇到此问题，请丢弃该时间，并在计算平均值时不予计入。

- 11. 返回 Visual Studio 并停止调试。

你现在已获得应用程序性能的基准值。在下一个练习中，你将使用 Visual Studio 中的性能分析器工具来检查应用运行时的 CPU 使用情况。

## 使用性能分析器运行应用

- 1. 在 Visual Studio 中，在“调试”菜单上，选择“性能分析器”：

![](img/9e8943a8ec32fe260d556824a524bdf0_596_0.png)

- 2. 在“分析目标”窗口中，选择 **更改目标**，并选择 **启动项目**。

- 3. 在窗口的 **可用工具** 部分中，选择 **CPU 使用情况**。然后选择 **启动** 以使用性能分析器运行应用程序。

![](img/9e8943a8ec32fe260d556824a524bdf0_597_0.png)

- 4. 当“图表演示”应用程序启动时，选择 **绘制图表**。

- 5. 等待几秒钟，然后再次选择 **绘制图表**。

- 6. 重复步骤 4 多次，每次选择之间等待几秒钟。

- 7. 重新运行应用程序并返回 Visual Studio。

性能分析器生成一份报告，显示 CPU 的使用情况。报告顶部的图表应显示若干个平顶峰值。这些峰值将对应于你每次选择“绘制图表”的时间。

- 8. 将鼠标悬停在其中一个峰值上以查看该点的 CPU 使用情况。在下图中，最大 CPU 使用率约为 25%。在我的情况中，应用程序运行在四核计算机上，但看起来该应用仅使用单个处理器：

![](img/9e8943a8ec32fe260d556824a524bdf0_598_0.png)

- 9. 不保存报告直接关闭它。

从性能分析器显示的 CPU 使用情况可以清楚地看出，该应用程序没有充分利用可用的处理资源。在双核计算机上，它仅使用了略多于一半的 CPU 算力；在四核计算机上，它使用了略多于四分之一的 CPU。这是因为该应用程序是单线程的，在 Windows 应用程序中，单个线程只能在多核处理器上使用单个核心。要将负载分散到所有可用核心上，你必须将应用程序划分为任务，并安排每个任务由单独的线程执行——每个线程在不同的核心上。接下来你将执行此操作。

## 修改 GraphDemo 应用程序以使用 Task 对象

- 1. 返回 Visual Studio 2022，如果 MainPage.xaml.cs 文件尚未打开，请在“代码和文本编辑器”窗口中显示它。

- 2. 检查 generateGraphData 方法。此方法的目的是填充数据数组中的项。它使用基于 x 循环控制变量的外部 for 循环遍历数组，此处以粗体突出显示：

```csharp
private void generateGraphData(byte[] data)
{
    double a = pixelWidth / 2;
    double b = a * a;
    double c = pixelHeight / 2;
    for (double x = 0; x < a; x++)
    {
        double s = x * x;
        double p = Math.Sqrt(b - s);
        for (double i = -p; i < p; i += 3)
        {
            double r = Math.Sqrt(s + i * i) / a;
            double q = (r - 1) * Math.Sin(24 * r);
            double y = i / 3 + (q * c);
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        }
    }
}
```

此循环一次迭代执行的计算与其他迭代执行的计算独立。因此，将此循环执行的工作进行分区，并在单独的处理器上运行不同的迭代是有意义的。

- 3. 修改 generateGraphData 方法的定义，使其接受两个名为 partitionStart 和 partitionEnd 的其他 int 参数，如以下示例中以粗体显示：

```csharp
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd)
{
... 
}
```

- 4. 在 generateGraphData 方法中，将外部 for 循环更改为在 partitionStart 和 partitionEnd 的值之间进行迭代，如下面以粗体显示：

```csharp
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd)
{
... 
for (int x = partitionStart; x < partitionEnd; x++)
{ ... } 
}
```

- 5. 在“代码和文本编辑器”窗口中，将以下 using 指令添加到 MainPage.xaml.cs 文件顶部的列表中：

```csharp
using System.Threading.Tasks;
```

- 6. 在 plotButton_Click 方法中，注释掉调用 generateGraphData 方法的语句，并添加以下代码中以粗体显示的语句。此新语句创建一个 Task 对象并启动其运行：

```csharp
...
Stopwatch watch = Stopwatch.StartNew();
// generateGraphData(data);
Task first = Task.Run(() => generateGraphData(data, 0, pixelWidth / 4));
...
```

该任务运行 lambda 表达式指定的代码。partitionStart 和 partitionEnd 参数的值指示 Task 对象计算图表前半部分的数据。（完整图表的数据由 0 到 pixelWidth / 2 之间的值绘制的点组成）

- 7. 添加另一条语句，在另一个线程上创建并运行第二个 Task 对象，如以下粗体代码所示：

```csharp
...
Task first = Task.Run(() => generateGraphData(data, 0, pixelWidth / 4));
Task second = Task.Run(() => generateGraphData(data, pixelWidth / 4, pixelWidth / 2));
...
```

此 Task 对象调用 generateGraphData 方法，并计算 pixelWidth / 4 到 pixelWidth / 2 之间的值的数据。

- 8. 添加以下语句，在继续之前等待两个 Task 对象完成工作：

```csharp
...
Task second = Task.Run(() => generateGraphData(data, pixelWidth / 4, pixelWidth / 2));
Task.WaitAll(first, second);
...
```

- 9. 在“调试”菜单上，选择“启动但不调试”以生成并运行应用程序。

- 10. 在“图表演示”窗口中，选择“绘制图表”并记录操作持续时间。

- 11. 重复此步骤多次以获取平均值。你应该会发现应用程序运行速度比以前快得多。在我的计算机上，典型时间下降到了 654 毫秒，时间减少了约 45%。

在大多数情况下，执行计算所需的时间将减少近一半。但是，该应用程序仍有一些单线程元素，例如在生成数据后实际显示图表的逻辑。这就是为什么总时间仍比应用程序之前版本所花时间多于一半的原因。

- 12. 停止应用程序并返回 Visual Studio。

- 13. 在“调试”菜单上，选择“重新启动性能分析器”。性能分析器将使用你之前指定的性能设置启动。

- 14. 多次选择“绘制图表”，每次选择之间等待几秒钟。请注意，由于性能分析器的影响，性能会略有下降。

- 15. 关闭应用并等待性能分析器生成报告。

在 CPU 使用情况图表中，你应该会发现该应用程序使用的 CPU 资源比以前更多。在我的四核计算机上，每次选择“绘制图表”时，CPU 使用率都会达到约 50% 的峰值。这是因为两个任务分别在不同的核心上运行，而剩余的两个核心则处于空闲状态。如果你使用的是双核计算机，那么每次生成图表时，你可能会看到处理器使用率短暂超过 90%。

![](img/9e8943a8ec32fe260d556824a524bdf0_600_0.png)

> 注意 如果你拥有四核计算机，可以通过在 plotButton_Click 方法中添加两个额外的 Task 对象并将工作分为四个部分来提高 CPU 使用率并进一步缩短时间，如下面以粗体显示：

```csharp
... first = Task.Run(() => generateGraphData(data, 0, pixelWidth / 8));
Task second = Task.Run(() => generateGraphData(data, pixelWidth / 8,
pixelWidth / 4));
Task third = Task.Run(() => generateGraphData(data, pixelWidth / 4,
pixelWidth * 3 / 8));
Task fourth = Task.Run(() => generateGraphData(data, pixelWidth * 3 / 8,
pixelWidth / 2));
Task.WaitAll(first, second, third, fourth);
...
```

如果你只有双核处理器，仍可以尝试此修改，并且应该会注意到时间上有微小的有益影响。这主要是因为 CLR 使用的算法优化了每个任务线程的调度方式。

## 使用 Parallel 类对任务进行抽象

使用 Task 类可以完全控制应用程序创建的任务数量。但是，你不得不修改应用程序的设计以适应 Task 对象的使用。你还必须添加代码来同步操作；只有在所有任务都完成后，应用程序才能呈现图表。在复杂的应用程序中，任务同步可能成为一个非平凡的过程，容易出错。

使用 Parallel 类，你无需重新设计应用程序即可将一些常见的编程结构并行化。在内部，Parallel 类会创建自己的 Task 对象集，并在任务完成后自动同步这些任务。

Parallel 类位于 System.Threading.Tasks 命名空间中，并提供一小组静态方法，你可以使用这些方法指示在可能时应并行运行代码。这些方法如下：

- Parallel.For。你可以使用此方法来替代 C# for 语句。它定义了一个循环，其中迭代可以使用任务并行运行。此方法重载很多，但每个重载的一般原则相同：你指定一个起始值、一个结束值以及一个接受整数参数的方法引用。该方法在指定的起始值到结束值减一之间的每个值上执行，参数将填充为指定当前值的整数。例如，考虑以下按顺序执行每次迭代的简单 for 循环：

```csharp
for (int x = 0; x < 100; x++)
{
    // Perform loop processing
}
```





取决于循环体执行的处理，您可能能够用 `Parallel.For` 循环替换此循环。可并行执行迭代的构造示例如下：

```
Parallel.For(0, 100, performLoopProcessing);
...
private void performLoopProcessing(int x)
{
    // Perform loop processing
}
```

使用 `Parallel.For` 方法的重载，您可以提供每个线程私有的本地数据，为 `For` 方法运行的任务指定各种选项，并创建一个 `ParallelLoopState` 对象，该对象可用于将状态信息传递给循环的其他并发迭代。（有关使用 `ParallelLoopState` 对象的内容，将在本章后面的“取消任务和处理异常”部分中介绍。）

### Parallel.ForEach<T>

您可以使用此方法来替代 C# `foreach` 语句。与 `For` 方法类似，`ForEach` 定义了一个循环，其中的迭代可以并行运行。您需要指定一个实现 `IEnumerable<T>` 泛型接口的集合，以及一个引用，该引用指向接受类型 `T` 的单个参数的方法。该方法会为集合中的每个项执行，并将该项作为参数传递给该方法。可用的重载允许您提供私有的本地线程数据，并为 `ForEach` 方法运行的任务指定选项。

### Parallel.Invoke

您可以使用此方法将一组无参数方法调用作为并行任务执行。您需要指定一组委托方法调用（或 Lambda 表达式），这些方法不接受参数且不返回值。每个方法调用可以在单独的线程上运行，顺序不限。例如，以下代码进行了一系列方法调用：

```
doWork();
doMoreWork();
doYetMoreWork();
```

您可以使用以下代码替换这些语句，该代码通过一系列任务调用这些方法：

```
Parallel.Invoke(
    doWork,
    doMoreWork,
    doYetMoreWork
);
```

`Parallel` 类会根据计算机的环境和工作负载确定适当的并行程度。例如，如果您使用 `Parallel.For` 实现一个执行 1,000 次迭代的循环，`Parallel` 类不一定会创建 1,000 个并发任务（除非您拥有具有 1,000 个内核的异常强大的处理器）。相反，`Parallel` 类会考虑其认为的最佳任务数量，以在可用资源与保持处理器忙碌的要求之间取得平衡。单个任务可能执行多次迭代，任务之间会相互协调以确定每个任务执行哪些迭代。这的一个重要后果是，您无法保证迭代执行的顺序，因此必须确保迭代之间没有依赖关系；否则，您可能会遇到意外结果，如本章后面所述。

在下一个练习中，您将返回到 GraphDemo 应用程序的原始版本，并使用 Parallel.ForEach 类并发执行操作。

## 使用 Parallel 类并行化 GraphDemo 应用程序中的操作

- 1. 使用 Visual Studio 2022，打开 GraphDemo 解决方案，该解决方案位于您的“文档”文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 23\\Parallel GraphDemo 文件夹中。这是原始 GraphDemo 应用程序的副本。它尚未使用任务。

- 2. 在“解决方案资源管理器”中的 GraphDemo 项目下，展开 MainPage.xaml 节点，然后双击 MainPage.xaml.cs 以在“代码和文本编辑器”窗口中显示窗体的代码。

- 3. 将以下 using 指令添加到文件顶部的列表中：

```
using System.Threading.Tasks;
```

- 4. 找到 generateGraphData 方法。它如下所示：

```
private void generateGraphData(byte[] data)
{
    double a = pixelWidth / 2;
    double b = a * a;
    double c = pixelHeight / 2;
    for (double x = 0; x < a; x++)
    {
        double s = x * x;
        double p = Math.Sqrt(b - s);
        for (double i = -p; i < p; i += 3)
        {
            double r = Math.Sqrt(s + i * i) / a;
            double q = (r - 1) * Math.Sin(24 * r);
            double y = q / 3 * (q * c);
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        }
    }
}
```

遍历变量 x 值的外层 for 循环是并行化的首选候选项。您也可以考虑基于变量 i 的内层循环。但是，如果您有像这段代码中出现的嵌套循环，最好先并行化外层循环，然后测试应用程序的性能是否足够。如果不足，请逐层处理嵌套循环，从外层循环开始向内层循环并行化，并在修改每个循环后测试性能。您会发现，在许多情况下，并行化外层循环对性能影响最大，而修改内层循环的影响相对较小。

- 5. 剪切局部变量定义和 for 循环体中的代码，并使用此代码创建一个名为 calculateData 的新 private void 方法。calculateData 方法应接受名为 x 的 int 参数和名为 data 的字节数组。此外，将声明局部变量 a、b 和 c 的语句从 generateGraphData 方法移动到 calculateData 方法的开头。以下代码显示了移除此代码并添加 calculateData 方法后的 generateGraphData 方法（暂时不要尝试编译此代码）：

```
private void generateGraphData(byte[] data)
{
    for (double x = 0; x < a; ++x)
    {
    }
}

private void calculateData(int x, byte[] data)
{
    double a = pixelWidth / 2;
    double b = a * a;
    double c = pixelHeight / 2;
    double s = x * x;
    double p = Math.Sqrt(b - s);
    for (double i = -p; i < p; i += 3)
    {
        double r = Math.Sqrt(s + i * i) / a;
        double q = (r - 1) * Math.Sin(24 * r);
        double y = q / 3 * (q * c);
        plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
    }
}
```

- 6. 在 generateGraphData 方法中，使用以下加粗显示的语句替换 for 循环，该语句调用静态 Parallel.For 方法：

```
private void generateGraphData(byte[] data)
{
    Parallel.For(0, pixelWidth / 2, x => calculateData(x, data));
}
```

此代码是原始 for 循环的并行等效代码。它遍历从 0 到 pixelWidth / 2 - 1（包含）的值。每次调用都使用任务运行，每个任务可能运行多次迭代。Parallel.For 方法仅在其创建的所有任务完成工作后才结束。请记住，Parallel.For 方法期望最后一个参数是一个接受单个整数参数的方法。它会将当前循环索引作为参数调用此方法。在此示例中，calculateData 方法不匹配所需的签名，因为它接受两个参数：一个整数和一个字节数组。出于此原因，代码使用一个充当适配器的 Lambda 表达式，以适当的参数调用 calculateData 方法。

- 7. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。

- 8. 在“Graph Demo”窗口中，选择“Plot Graph”。当图形出现在“Graph Demo”窗口中时，记录生成图形所需的时间。重复此操作多次以获取平均值。

您应该注意到，该应用程序的运行速度至少与之前使用 Task 对象的版本一样快，并且可能更快，具体取决于您可用的 CPU 数量。

关闭 GraphDemo 应用程序并返回到 Visual Studio。

- 9. 在“调试”菜单上，选择“重新启动性能分析器”。应用程序将再次启动，并使用性能分析器跟踪 CPU 使用情况。

- 10. 多次选择“Plot Graph”，每次选择之间等待几秒钟。

- 11. 关闭应用程序并返回到 Visual Studio。

- 12. 在 CPU 使用率图中，检查 CPU 使用情况。每次选择“Plot Graph”时，CPU 使用率都应达到 100% 的峰值。这是因为 Parallel.For 构造会自动利用所有可用的处理器。因此，在双核机器上，它将使用两个处理器内核；在四核机器上，它将使用四个处理器内核；以此类推。您无需以任何方式修改代码即可在处理器架构之间进行扩展。

![](img/9e8943a8ec32fe260d556824a524bdf0_605_0.png)

## 不应使用 Parallel 类的情况

尽管外观如此，并且 Microsoft .NET 开发团队尽了最大努力，Parallel 类也并非魔法。您不能不加考虑地使用它，就期望应用程序突然运行得快得多并产生相同的结果。Parallel 类的目的是并行化代码中 CPU 密集且独立的区域。

如果您运行的不是 CPU 密集型代码，并行化可能无法提高性能。在这种情况下，创建任务、在单独的线程上运行该任务并等待任务完成的开销，可能大于直接运行该方法的成本。额外的开销每次调用方法可能只有几毫秒，但您应牢记方法运行的次数。如果方法调用位于嵌套循环中并被执行数千次，所有这些微小的开销都会累积。一般规则是仅在值得时才使用 Parallel.Invoke。您应将 Parallel.Invoke 保留用于计算密集型操作；否则，创建和管理任务的开销实际上可能会减慢应用程序。

使用 Parallel 类的另一个关键考虑因素是，并行操作应该相互独立。例如，如果您尝试使用 Parallel.For 并行化一个迭代之间存在依赖关系的循环，结果将是不可预测的。要了解我的意思，请看



查看以下代码。（你可以在 ParallelLoop 解决方案中找到此示例，该解决方案位于你的文档文件夹中的 \\Microsoft Press\\VCS\\BS\\Chapter 23\\ParallelLoop 文件夹中。）

```
using System;
using System.Threading;
using System.Threading.Tasks;
namespace ParallelLoop
{
    class Program
    {
        private static int accumulator = 0;

        static void Main(string[] args)
        {
            for (int i = 0; i < 100; i++)
            {
                AddToAccumulator(i);
            }
            Console.WriteLine("Accumulator is {accumulator}");
        }

        private static void AddToAccumulator(int data)
        {
            if ((accumulator % 2) == 0)
            {
                accumulator += data;
            }
            else
            {
                accumulator -= data;
            }
        }
    }
}
```

此程序遍历 0 到 99 的值，并依次使用每个值调用 AddToAccumulator 方法。AddToAccumulator 方法检查 accumulator 变量的当前值。如果它是偶数，则将参数的值添加到 accumulator 变量；否则，从 accumulator 变量中减去参数的值。程序结束时，将显示结果。如果运行此程序，输出的值应为 -100。

要提高此简单应用程序的并行程度，你可能会想将 Main 方法中的 for 循环替换为 Parallel.For，如下面以粗体所示：

```
static void Main(string[] args)
{
    Parallel.For(0, 100, AddToAccumulator);
    Console.WriteLine("Accumulator is {accumulator}");
}
```

但是，无法保证为运行 AddToAccumulator 方法的各种调用而创建的任务会按任何特定顺序执行。（该代码也不是线程安全的，因为运行任务的多个线程可能会尝试同时修改 accumulator 变量。）AddToAccumulator 方法计算的值取决于保持的顺序，因此此修改的结果是应用程序每次运行时可能会生成不同的值。在此简单情况下，你可能实际上看不到计算值有任何差异，因为 AddToAccumulator 方法运行速度非常快，.NET 可能会选择使用同一线程按顺序运行每个调用。但是，如果对 AddToAccumulator 方法进行下面以粗体所示的更改，你将得到不同的结果：

```
private static void AddToAccumulator(int data)
{
    if ((accumulator % 2) == 0)
    {
        accumulator += data;
        Thread.Sleep(10); // wait for 10 milliseconds
    }
    else
        accumulator -= data;
}
```

Thread.Sleep 方法只是导致当前线程等待指定的时间段。此修改模拟在线程上执行其他处理。它还影响 Parallel 类调度任务的方式，这些任务现在在不同线程上运行，从而产生计算不同值的不同序列。如果多次运行该应用，每次都会得到不同的结果。

一般规则是：只有在能保证循环的每次迭代都是独立的，并且已彻底测试代码的情况下，才使用 Parallel.For 和 Parallel.ForEach。类似的注意事项也适用于 Parallel.Invoke：只有在方法调用相互独立且应用程序不依赖于它们按特定顺序运行时，才使用此构造进行方法调用。

## 取消任务和处理异常

执行长时间运行操作的应用程序的常见要求是：在必要时能够停止这些操作。但是，你不应该简单地中止任务，因为这可能会使应用程序中的数据处于不确定状态。相反，Task 类实现了协作式取消策略。协作式取消使任务能够选择一个合适的点来停止处理，并在必要时撤销取消前执行的任何工作。

## 协作式取消的机制

协作式取消基于取消令牌的概念。取消令牌是一个结构，表示取消一个或多个任务的请求。

任务运行的方法应包含 System.Threading.CancellationToken 参数。想要取消任务的应用程序将此参数的布尔型 IsCancellationRequested 属性设置为 true。任务中运行的方法可以在处理过程中的各个点查询此属性。如果在任何点将此属性设置为 true，则它知道应用程序已请求取消该任务。此外，该方法知道到目前为止已完成的工作，因此可以在必要时撤销任何更改，然后结束。或者，该方法可以简单地忽略请求并继续运行。

> 提示。你应该经常检查任务的取消令牌，但不要过于频繁以免对任务性能产生不利影响。如果可能，应至少每 10 毫秒检查一次取消，但不要超过每毫秒一次。

应用程序通过创建 System.Threading.CancellationTokenSource 对象并查询其 Token 属性来获取 CancellationToken。然后，应用程序可以将此 CancellationToken 对象作为参数传递给它创建和运行的任务所启动的任何方法。如果应用程序需要取消任务，它会调用 CancellationTokenSource 对象的 Cancel 方法。此方法会设置传递给所有任务的 CancellationToken 的 IsCancellationRequested 属性。

以下代码示例演示如何创建取消令牌并使用它来取消任务。initiateTasks 方法实例化 cancellationTokenSource 变量，并获取通过该变量可用的 CancellationToken 对象的引用。然后，代码创建并运行一个执行 doWork 方法的任务。稍后，代码调用取消令牌源的 Cancel 方法，该方法设置取消令牌。doWork 方法查询取消令牌的 IsCancellationRequested 属性。如果设置了该属性，则方法终止；否则，它继续运行。

```
public class MyApplication
{
    ...
    // Method that creates and manages a task
    private void initiateTasks()
    {
        // Create the cancellation token source and obtain a cancellation token
        CancellationTokenSource cancellationTokenSource = new CancellationTokenSource();
        CancellationToken cancellationToken = cancellationTokenSource.Token;
        // Create a task and start it running the doWork method
        Task myTask = Task.Run(() => doWork(cancellationToken));
        ...
        if (...)
        {
            // Cancel the task
            cancellationTokenSource.Cancel();
        }
        ...
    }

    // Method run by the task
    private void doWork(CancellationToken token)
    {
        ...
        // If the application has set the cancellation token, finish processing
        // (token.IsCancellationRequested)
        if (...)
        {
            // Tidy up and finish
            ...
            return;
        }
        // If the task hasn't been canceled, continue running as normal
        ...
    }
}
```

除了对取消处理提供高度控制之外，这种方法还可针对任意数量的任务进行扩展。你可以启动多个任务，并将相同的 CancellationToken 对象传递给每个任务。如果对 CancellationTokenSource 对象调用 Cancel，则每个任务都会检查 IsCancellationRequested 属性是否已设置，并相应地继续。

你还可以使用 Register 方法将回调方法（以 Action 委托的形式）注册到取消令牌。当应用程序调用相应 CancellationTokenSource 对象的 Cancel 方法时，此回调会运行。但是，你无法保证此方法何时执行。它可能在任务执行其自身取消处理之前或之后运行，甚至在该过程中运行。

```
...
cancellationToken.Register(doAdditionalWork);
...
private void doAdditionalWork()
{
    // Perform additional cancellation processing
}
```

在下一个练习中，你将向 GraphDemo 应用程序添加取消功能。

## 向 GraphDemo 应用程序添加取消功能

- 1. 使用 Visual Studio 2022 打开 GraphDemo 解决方案，该解决方案位于你的文档文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 23\\GraphDemo With Cancellation 文件夹中。

这是前一个练习中 GraphDemo 应用程序的完整副本，该应用程序使用任务来提高处理吞吐量。用户界面还包含一个取消按钮，用户可以选择该按钮来停止计算图表数据的任务。此按钮运行 cancelButton_Click 方法。此外，已增大 pixelWidth 和 pixelHeight 变量的大小，以便以更高分辨率绘制图表并延长生成图表数据所需的时间。（如果计算机上可用内存少于 8 GB，可能需要降低这些变量的值。）

> 重要 由于内存要求增加，在尝试运行此应用程序之前，请确保已在 Visual Studio 工具栏中选择 x64 平台。





- 在“解决方案资源管理器”中，在 GraphDemo 项目中，双击 MainPage.xaml 以在“设计视图”窗口中显示窗体。注意窗体左侧窗格中出现的“取消”按钮。

- 在“代码和文本编辑器”窗口中打开 MainPage.xaml.cs 文件，并找到 CancelButton_Click 方法。当用户选择“取消”时，此方法将运行。它当前为空。

- 将以下 using 指令添加到文件顶部的列表中：

```
using System.Threading;
```

协作式取消使用的类型位于此命名空间中。

- 将名为 tokenSource 的 CancellationTokenSource 字段添加到 MainPage 类，并将其初始化为 null，如以下加粗代码所示：

```
public sealed partial class MainPage : Page
{
    ...
    private byte redValue, greenValue, blueValue;
    private CancellationTokenSource tokenSource = null;
    ...
}
```

- 找到 generateGraphData 方法，并向方法定义添加名为 token 的 CancellationToken 参数，如下所示：

```
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd,
    CancellationToken token)
{
    ...
}
```

- 在 generateGraphData 方法中，在内部 for 循环开始处，添加以下代码以检查是否已请求取消。如果是，则从方法返回；否则，继续计算值并绘制图形。

```
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd,
    CancellationToken token)
{
    double a = pixelWidth / 2;
    double b = a;
    double c = pixelHeight / 2;
    for (double x = partitionStart; x < partitionEnd; x++)
    {
        double s = x * x;
        double p = Math.Sqrt(b - s);
        for (double i = -p; i < p; i += 3)
        {
            if (token.IsCancellationRequested)
            {
                return;
            }
            double r = Math.Sqrt(s + i * i) / a;
            double q = (r - 1) * Math.Sin(24 * r);
            double y = i / 3 + (q * c);
            plotXY(data, (int)(-x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        }
    }
}
```

- 在 plotButton_Click 方法中，添加以下语句以实例化 tokenSource 变量，并将 CancellationToken 对象检索到名为 token 的变量中：

```
private void plotButton_Click(object sender, RoutedEventArgs e)
{
    Random rand = new Random();
    redValue = (byte)rand.Next(0xFF);
    greenValue = (byte)rand.Next(0xFF);
    blueValue = (byte)rand.Next(0xFF);

    tokenSource = new CancellationTokenSource();
    CancellationToken token = tokenSource.Token;
    ...
}
```

- 修改 plotButton_Click 方法中创建和运行两个任务的语句，并将 token 变量作为最终参数传递给 generateGraphData 方法，如下所示：

```
...
Task first = Task.Run(() => generateGraphData(data, 0, pixelWidth / 4, token));
Task second = Task.Run(() => generateGraphData(data, pixelWidth / 4,
    pixelWidth / 2, token));
...
```

- 编辑 plotButton_Click 方法的定义，并添加 async 修饰符，如下所示：

```
private async void plotButton_Click(object sender, RoutedEventArgs e)
{
    ...
}
```

- 在 plotButton_Click 方法的主体中，注释掉等待任务完成的 Task.WaitAll 语句，并用以下使用 await 运算符的语句替换它：

```
...
// Task.WaitAll(first, second);
await first;
await second;

duration.Text = "-";
...
```

进行这两个步骤中的更改是必要的，因为 Windows 用户界面具有单线程特性。在正常情况下，当按钮等用户界面组件的事件处理程序开始运行时，其他用户界面组件的事件处理程序会被阻塞，直到第一个事件处理程序完成（即使事件处理程序正在使用任务）。在此示例中，使用 Task.WaitAll 方法等待任务完成会使“取消”按钮变得无用，因为“取消”按钮的事件处理程序将在“绘制图形”按钮的处理程序完成之前不运行，在这种情况下，尝试取消操作没有意义。事实上，如前所述，当你选择“绘制图形”按钮时，用户界面在图形出现且 plotButton_Click 方法完成之前完全无响应。

await 运算符旨在处理此类情况。你只能在标记为 async 的方法内使用此运算符。其目的是释放当前线程并在后台等待任务完成。当该任务完成时，控制权将返回到方法，该方法将继续执行下一条语句。在此示例中，两个 await 语句仅允许每个任务在后台完成。第二个任务完成后，方法将继续，在 duration TextBlock 中显示这些任务完成所花费的时间。请注意，等待已完成的任务并不是错误；await 运算符将立即返回并将控制权传递给以下语句。

更多信息 第 24 章详细讨论了 async 修饰符和 await 运算符。

- 找到 cancelButton_Click 方法。然后将以下代码添加到此方法中：

```
private void cancelButton_Click(object sender, RoutedEventArgs e)
{
    if (tokenSource is not null)
    {
        tokenSource.Cancel();
    }
}
```

此代码检查 tokenSource 变量是否已实例化。如果是，则代码会对此变量调用 Cancel 方法。

- 在“调试”菜单上，选择“启动但不调试”以生成并运行应用程序。

- 在 GraphDemo 窗口中，选择“绘制图形”，并验证图形是否与之前一样出现。请注意，生成图形所需的时间更长。这是因为 generateGraphData 方法执行的迭代次数增加。

- 再次选择“绘制图形”，然后快速选择“取消”。

如果你动作迅速，在生成图形数据之前选择“取消”，此操作会导致任务正在运行的方法返回。数据不完整，因此图形会出现空洞，如下图所示。空洞的大小取决于你选择“取消”的速度。

![](img/9e8943a8ec32fe260d556824a524bdf0_613_0.png)

- 关闭 GraphDemo 应用程序并返回到 Visual Studio。

你可以通过检查 Task 对象的 Status 属性来确定任务是否已完成或已取消。Status 属性包含来自 System.Threading.Tasks.TaskStatus 枚举的值。以下列表描述了你可能会遇到的一些常见状态值（还有其他值）：

- **Created** 这是任务的初始状态。它已被创建，但尚未计划运行。
- **WaitingToRun** 任务已计划，但尚未开始运行。
- **Running** 任务当前正由线程执行。
- **RanToCompletion** 任务已成功完成，没有未经处理的异常。
- **Canceled** 任务在开始运行之前已被取消，或者它已确认取消并在未引发异常的情况下完成。
- **Faulted** 任务因异常而终止。

在下一个练习中，你将报告每个任务的状态，以便你可以查看它们何时完成或已被取消。

## 取消 Parallel For 或 ForEach 循环

Parallel.For 和 Parallel.ForEach 方法不提供对已创建的 Task 对象的直接访问。你甚至不知道有多少个任务在运行。.NET 运行时使用其自身的启发式方法，根据可用资源和计算机的当前工作负载来确定要使用的最佳数量。

如果你想提前停止 Parallel.For 或 Parallel.ForEach 方法，则必须使用 ParallelLoopState 对象。你指定为循环主体的方法必须包含一个额外的 ParallelLoopState 参数。Parallel 类创建一个 ParallelLoopState 对象，并将其作为该参数传递到方法中。Parallel 类使用此对象来保存每个方法调用的信息。该方法可以调用此对象的 Stop 方法，以指示 Parallel 类不应尝试执行已开始和完成的迭代之外的任何迭代。

以下示例显示 Parallel.For 方法为每个迭代调用 doLoopWork 方法。doLoopWork 方法检查迭代变量。如果它大于 600，则该方法调用 ParallelLoopState 参数的 Stop 方法。这会导致 Parallel.For 方法停止运行循环的进一步迭代。（当前正在运行的迭代可能会继续运行至完成。）

> **注意** 请记住，Parallel.For 循环中的迭代不是按特定顺序运行的。因此，当迭代变量的值为 600 时取消循环，并不能保证之前的 599 个迭代已经运行。同样，一些大于 600 的迭代可能已经完成。

```
Parallel.For(0, 1000, doLoopWork);
...
private void doLoopWork(int i, ParallelLoopState p)
{
    ...
    if (i > 600)
    {
        p.Stop();
    }
}
```





## 显示每个任务的状态

- 1. 在 Visual Studio 中，在设计视图窗口中显示 MainPage.xaml 文件。

- 2. 在 XAML 窗格中，将以下标记添加到 MainPage 窗体定义中，位于最终闭合 </Grid> 标记之前，如以下代码中粗体所示：

```
<Image x:Name="graphImage" Grid.Column="1" Stretch="Fill" />
</Grid>
<TextBlock x:Name="messages" Grid.Row="4" FontSize="18"
           HorizontalAlignment="Left"/>
</Grid>
```

- 3. 在代码和文本编辑器窗口中显示 MainPage.xaml.cs 文件，并找到 plotButton_Click 方法。

- 4. 将接下来显示的粗体代码添加到此方法中。这些语句生成一个包含每个任务运行完成后状态的字符串，然后在窗体底部的 messages TextBlock 控件中显示该字符串。

```
private async void plotButton_Click(object sender, RoutedEventArgs e)
{
   ...
   await first;
   await second;
   duration.Text = $"Duration (ms): {watch.ElapsedMilliseconds}";
   string message = $"Status of tasks is {first.Status}, {second.Status}";
   messages.Text = message;
   ...
}
```

- 5. 在“调试”菜单上，选择“启动但不调试”。

- 6. 在 GraphDemo 窗口中，选择“绘制图形”，但不要选择“取消”。验证显示的消息报告任务状态为 RanToCompletion（两次）。

- 7. 在 GraphDemo 窗口中，再次选择“绘制图形”，然后快速选择“取消”。

惊人的是，出现的消息仍然报告每个任务的状态为 RanToCompletion，尽管图形上出现了空洞。之所以会发生这种情况，是因为虽然你使用取消令牌向每个任务发送了取消请求，但它们正在运行的方法只是返回了。.NET 运行时不知道任务是否实际被取消，还是被允许运行完成，它只是忽略了取消请求。

![](img/9e8943a8ec32fe260d556824a524bdf0_616_0.png)

- 8. 关闭 GraphDemo 应用程序并返回到 Visual Studio。

那么，如何指示任务已被取消，而不是被允许运行完成呢？答案在于作为参数传递给任务正在运行的方法的 CancellationToken 对象。

CancellationToken 类提供了一个名为 ThrowIfCancellationRequested 的方法。该方法测试取消令牌的 IsCancellationRequested 属性。如果为 true，则该方法会抛出 OperationCanceledException 异常，并在任务正在运行时中止该方法。

启动线程的应用程序应准备好捕获和处理此异常，但这又带来另一个两难：如果任务通过抛出异常来终止，它实际上会恢复到 Faulted 状态。即使异常是 OperationCanceledException 异常，情况也是如此。只有当任务在不抛出异常的情况下被取消时，它才会进入 Canceled 状态。那么，任务如何抛出 OperationCanceledException 而不将其视为异常呢？

这一次，答案在于任务本身。为了让任务识别出 OperationCanceledException 异常是以受控方式取消任务的结果，而不仅仅是由其他情况引起的异常，它必须知道操作已实际被取消。只有当它能够检查取消令牌时，才能做到这一点。你将此令牌作为参数传递给任务运行的方法，但任务实际上并未检查这些参数。相反，你在创建和运行任务时指定取消令牌。以下代码基于 GraphDemo 应用程序展示了一个示例。请注意，token 参数如何传递给 generateGraphData 方法（与之前一样），同时也作为单独的参数传递给 Run 方法。

```
tokenSource = new CancellationTokenSource();
CancellationToken token = tokenSource.Token;
...
Task first = Task.Run(() => generateGraphData(data, 0, pixelWidth / 4, token), token);
```

## 确认取消并处理 OperationCanceledException 异常

- 1. 在 Visual Studio 中，返回到显示 MainPage.xaml.cs 文件的代码和文本编辑器窗口。然后，在 plotButton_Click 方法中，修改创建和运行任务的语句，将 CancellationToken 对象指定为 Run 方法的第二个参数（同时也作为 generateGraphData 方法的参数），如以下代码中粗体所示：

```
private async void plotButton_Click(object sender, RoutedEventArgs e)
{
    ...
    tokenSource = new CancellationTokenSource();
    CancellationToken token = tokenSource.Token;
    ...
    Task first = Task.Run(() => generateGraphData(data, 0, pixelWidth / 4, token), token);
    Task second = Task.Run(() => generateGraphData(data, pixelWidth / 4,
        pixelWidth / 2, token), token);
    ...
}
```

- 2. 在运行任务、等待其完成并显示耗时的语句周围添加一个 try 块。然后添加一个处理 OperationCanceledException 异常的 catch 块。在此异常处理程序中，在 duration TextBlock 控件中显示异常对象的 Message 属性中报告的异常原因。以下粗体代码突出显示了你应做的更改：

```
private async void plotButton_Click(object sender, RoutedEventArgs e)
{
    ...
    try
    {
        await first;
        await second;
        duration.Text = $"Duration (ms): {watch.ElapsedMilliseconds}";
    }
    catch (OperationCanceledException oce)
    {
        duration.Text = oce.Message;
        string message = $"Status of tasks is ({first.Status}, {second.Status})";
        ...
    }
}
```

- 3. 在 generateGraphData 方法中，注释掉检查 CancellationToken 对象的 IsCancellationRequested 属性的 if 语句，并添加一个调用 ThrowIfCancellationRequested 方法的语句，如下面粗体所示：

```
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd, CancellationToken token)
{
    ...
    for (int x = partitionStart; x < partitionEnd; x++)
    {
        ...
        for (double i = -p; i < p; i += 3)
        {
            ...
            //if (token.IsCancellationRequested)
            //{
            //    return;
            //}
            token.ThrowIfCancellationRequested();
            ...
        }
    }
    ...
}
```

- 4. 在“调试”菜单上，选择“启动但不调试”。

- 5. 在 GraphDemo 窗口中，选择“绘制图形”，等待图形出现，并验证两个任务的状态都报告为 RanToCompletion，且图形已生成。

- 6. 再次选择“绘制图形”，然后快速选择“取消”。

如果你足够快，一个或两个任务的状态应报告为 Canceled，duration TextBlock 控件应显示文本“操作已取消”，且图形应带有空洞显示。如果你不够快，请重复此步骤再试一次。在以下图像中，一个任务实际完成了，而另一个被取消了。如果你足够快，应该能看到两个任务都被取消。

![](img/9e8943a8ec32fe260d556824a524bdf0_619_0.png)

- 7. 关闭 GraphDemo 应用程序并返回到 Visual Studio。

## 使用 AggregateException 类处理任务异常

在本书中，你已经看到异常处理是任何商业应用程序的重要组成部分。你迄今遇到的异常处理结构很简单，如果你小心使用，捕获异常并确定是哪段代码引发了异常是一件简单的事。

当你开始将工作划分为多个并发任务时，跟踪和处理异常会变得更加复杂。之前的练习展示了如何捕获取消任务时抛出的 OperationCanceledException 异常。但是，还可能发生许多其他异常，不同的任务可能各自生成自己的异常。因此，你需要一种方法来捕获和处理可能同时抛出的多个异常。

如果你使用 Task 等待方法之一来等待多个任务完成（使用实例 Wait 方法或静态 Task.WaitAll 和 Task.WaitAny 方法），这些任务正在运行的方法抛出的任何异常都会被收集到一个称为 AggregateException 的单个异常中。AggregateException 异常充当异常集合的包装器。集合中的每个异常可能由不同的任务抛出。





在您的应用程序中，可以捕获 AggregateException 异常，然后遍历此集合并执行任何必要的处理。

为帮助您，AggregateException 类提供了 Handle 方法。Handle 方法接受一个 Func<Exception, bool> 委托，该委托引用一个以 Exception 对象为参数并返回布尔值的方法。当您调用 Handle 时，引用的方法会针对 AggregateException 对象集合中的每个异常运行。引用的方法可以检查异常并采取适当操作。如果引用的方法处理了异常，则应返回 true。否则，应返回 false。当 Handle 方法完成时，任何未处理的异常将被捆绑到一个新的 AggregateException 异常中，并抛出该异常。随后的外部异常处理程序可以捕获此异常并对其进行处理。

以下代码片段展示了一个可以注册到 AggregateException 异常处理程序的方法示例。如果检测到 DivideByZeroException 异常，此方法仅显示消息 "Division by zero occurred"；如果发生 IndexOutOfRangeException 异常，则显示消息 "Array index out of bounds"。任何其他异常均保持未处理状态。

```
private bool handleException(Exception e)
{
    if (e is DivideByZeroException)
    {
        displayErrorMessage("Division by zero occurred");
        return true;
    }
    if (e is IndexOutOfRangeException)
    {
        displayErrorMessage("Array index out of bounds");
        return true;
    }
    return false;
}
```

当您使用 Task 等待方法之一时，可以捕获 AggregateException 异常并注册 handleException 方法，如下所示：

```
try
{
    Task first = Task.Run(...);
    Task second = Task.Run(...);
    Task.WaitAll(first, second);
}
catch (AggregateException ae)
{
    ae.Handle(handleException);
}
```

如果任何任务生成 DivideByZeroException 或 IndexOutOfRangeException 异常，handleException 方法将显示适当消息并将异常确认为已处理。任何其他异常均被归类为未处理，并将以常规方式从 AggregateException 异常处理程序中传播出去。

## 将延续与已取消和出错的任务配合使用

如果在任务被取消或引发未处理异常时必须执行额外工作，可以使用 ContinueWith 方法并指定适当的 TaskContinuationOptions 值。例如，以下代码创建一个运行 doWork 方法的任务。如果任务被取消，ContinueWith 方法指定应创建并运行另一个任务来执行 doCancellationWork 方法。该方法可以执行一些简单的日志记录或清理工作。如果任务未被取消，则延续不会运行。

```
Task task = new Task(doWork);
task.ContinueWith(doCancellationWork, TaskContinuationOptions.OnlyOnCanceled);
task.Start();
...
private void doWork()
{
    // The task runs this code when it is started
    ...
}
...
private void doCancellationWork(Task task)
{
    // The task runs this code when doWork completes
    ...
}
```

同样，您可以指定 TaskContinuationOptions.OnlyOnFaulted 值，以指定在任务运行的原始方法引发未处理异常时运行的延续。

## 摘要

- 如果要继续下一章，请保持 Visual Studio 2022 运行并转到第 24 章。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到保存对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行操作 |
| :--- | :--- |
| 创建任务并运行它 | 使用 Task 类的静态 Run 方法在单个步骤中创建并运行任务。例如：Task task = Task.Run(() => doWork()); private void doWork() { ... // The task runs this code when it is started } 或者，创建一个引用要运行方法的新 Task 对象并调用 Start 方法。例如：Task task = new Task(doWork); Task.Start(); |
| 等待任务完成 | 调用 Task 对象的 Wait() 方法。例如：... Task.Wait(); 或者使用 await 运算符（仅在异步方法中）。例如：await task; |
| 等待多个任务完成 | 调用 Task 类的静态 WaitAll 方法，并指定要等待的任务。例如：Task task1 = ...; Task task2 = ...; Task task3 = ...; Task task4 = ...; Task.WaitAll(task1, task2, task3, task4); |
| 指定在任务完成时在新任务中运行的方法 | 调用任务的 ContinueWith 方法并将方法指定为延续。例如：Task task = new Task(doWork); task.ContinueWith(doMoreWork, TaskContinuationOptions.NotOnFaulted); |
| 使用并行任务执行循环迭代和语句序列 | 使用 Parallel.For 和 Parallel.ForEach 方法通过任务执行循环迭代。例如：Parallel.For(0, 100, performLoopProcessing); ... private void performLoopProcessing(int x) { // Perform loop processing } 或者使用 Parallel.Invoke 方法通过单独的任务执行并发方法调用。例如：Parallel.Invoke( doWork, doMoreWork, doYetMoreWork ); |
| 处理一个或多个任务引发的异常 | 捕获 AggregateException 异常。使用 Handle 方法指定可以处理 AggregateException 对象中每个异常的方法。如果异常处理方法处理了异常，则返回 true；否则，返回 false。例如：try { Task task = Task.Run(...); task.Wait(); ... } catch (AggregateException ae) { ae.Handle(handleException); ... } private bool handleException(Exception e) { if (e is TaskCanceledException) { ... return true; } else { return false; } } |
| 在任务中启用取消 | 通过创建 CancellationTokenSource 对象并在任务运行的方法中使用 CancellationToken 参数来实现协作式取消。在任务方法中，调用 CancellationToken 参数的 ThrowIfCancellationRequested 方法以抛出 OperationCanceledException 异常并终止任务。例如：private void generateGraphData(..., CancellationToken token) { ... token.ThrowIfCancellationRequested(); ... } |

## 通过执行异步操作来改善响应时间

完成本章后，您将能够：

- 定义并使用异步方法，以改善执行长时间运行和 I/O 密集型操作的应用程序的交互式响应时间。
- 解释如何通过并行化来减少执行复杂 LINQ 查询所需的时间。
- 使用并发集合类在并行任务之间安全地共享数据。

第 23 章“使用任务提高吞吐量”演示了如何使用 Task 类并行执行操作并提高计算密集型应用程序的吞吐量。但是，尽管最大化应用程序可用的处理能力可以使其运行得更快，但响应能力也很重要。请记住，Windows 用户界面使用单个执行线程运行，但用户期望应用程序在选择窗体上的按钮时做出响应——即使应用程序当前正在执行大型复杂计算。此外，即使任务不是计算密集型，也可能需要相当长的时间才能运行——例如，I/O 密集型任务正在等待从远程网站通过网络接收信息——而在等待可能需要不确定时间才能发生的事件时阻止用户交互显然不是良好的设计实践。解决这两个问题的方案相同：异步执行任务，并让用户界面线程空闲以处理用户交互。

响应时间问题不仅限于用户界面。例如，第 21 章“使用查询表达式查询内存中数据”展示了如何使用语言集成查询 (LINQ) 以声明方式访问内存中保存的数据。典型的 LINQ 查询生成可枚举的结果集，您可以串行遍历此集合以检索数据。如果用于生成结果集的数据源很大，运行 LINQ 查询可能需要很长时间。许多面临查询优化问题的数据库管理系统通过使用算法来解决此问题，这些算法将识别查询数据的过程分解为一系列任务。然后它们并行运行这些任务，并在任务完成时合并结果以生成完整的结果集。.NET 的设计者决定为 LINQ 提供类似的设施，结果就是并行 LINQ (PLINQ)。您将在本章第二部分学习 PLINQ。





## 异步性和可扩展性

异步性是一个强大的概念，如果你正在构建大型解决方案（例如企业 Web 应用程序和服务），则需要理解它。Web 服务器通常拥有有限的资源来处理来自潜在庞大受众的请求，受众中的每个成员都期望其请求能够快速处理。在许多情况下，用户请求可以调用一系列操作，这些操作单独执行可能需要相当长的时间（也许长达一两秒）。例如，考虑一个电子商务系统，其中用户正在查询产品目录或下订单。这两项操作通常涉及读取和写入存储在数据库中的数据，该数据库可能由远程于 Web 服务器的数据库服务器管理。许多 Web 服务器只能支持有限数量的并发连接，如果与连接关联的线程正在等待 I/O 操作完成，则该连接实际上被阻塞。如果线程创建一个单独的任务来异步处理 I/O，则可以释放该线程并将连接回收给另一位用户。这种方法比同步实现此类操作具有更好的可扩展性。

有关示例以及为什么在这种情况下执行同步 I/O 不好的详细说明，请阅读公共 Microsoft Patterns & Practices Git 存储库中关于同步 I/O 反模式的内容，网址为 https://github.com/mspnp/performance-optimization/tree/master/SynchronousIO。

## 实现异步方法

异步方法是指不阻塞其启动运行所在的当前线程的方法。当应用程序调用异步方法时，隐含的契约期望该方法能够很快将控制权返回给调用环境，并在单独的线程上执行其工作。退出的定义不是一个数学定义的量，但期望是，如果异步方法执行可能对调用者造成明显延迟的操作，则应使用后台线程来执行，从而使调用者能够继续在当前线程上运行。这个过程听起来很复杂，在早期版本的 .NET 中确实如此。但是，C# 现在提供了 async 方法修饰符和 await 运算符，将大部分这种复杂性抽象给编译器——这意味着（大多数时候）你不再需要关心多线程的复杂细节。

## 定义异步方法：问题

你已经了解如何使用 Task 对象实现并发操作。快速回顾一下，当你使用 Task 类型的 Start 或 Run 方法启动任务时，公共语言运行库 (CLR) 会使用其自身的调度算法将任务分配给线程，并在操作系统方便且有足够资源时运行该线程。这种方法使你的代码摆脱了识别和管理计算机工作负载的要求。如果你需要在特定任务完成时执行另一项操作，则有以下选择：

- 你可以使用 Task 类型公开的某个 Wait 方法手动等待任务完成，然后启动新操作，可能通过定义另一个任务来实现。
- 你可以定义一个继续项。继续项只是指定在给定任务完成时要执行的操作。.NET 运行库会在原始任务完成时自动将继续项作为任务调度执行。继续项会复用原始任务的同一线程。

但是，尽管 Task 类型为操作提供了方便的概括，你仍然经常需要编写极其笨拙的代码来解决开发人员在使用后台线程时遇到的一些常见问题。例如，假设你定义了以下方法，该方法执行一系列必须串行运行的长时间运行操作，然后在屏幕上的 TextBox 控件中显示一条消息：

```
private void slowMethod()
{
    doFirstLongRunningOperation();
    doSecondLongRunningOperation();
    doThirdLongRunningOperation();
    message.Text = "Processing Completed";
}
```

```
private void doFirstLongRunningOperation()
{
    ...
}
```

```
private void doSecondLongRunningOperation()
{
    ...
}
```

```
private void doThirdLongRunningOperation()
{
    ...
}
```

如果从用户界面代码（例如按钮控件的 Click 事件处理程序）调用 slowMethod，则用户界面将在该方法完成之前无响应。你可以通过使用 Task 对象运行 doFirstLongRunningOperation 方法，并为同一 Task 定义继续项来依次运行 doSecondLongRunningOperation 和 doThirdLongRunningOperation 方法，从而使 slowMethod 方法更具响应性，如下所示：

```
private void slowMethod()
{
    Task task = new Task(doFirstLongRunningOperation);
    task.ContinueWith(doSecondLongRunningOperation);
    task.ContinueWith(doThirdLongRunningOperation);
    task.Start();
    message.Text = "Processing Completed"; // When does this message appear?
}
```

```
private void doFirstLongRunningOperation()
{
    ...
}
private void doSecondLongRunningOperation(Task t)
{
    ...
}
private void doThirdLongRunningOperation(Task t)
{
    ...
}
```

虽然此重构看起来相当简单，但你应注意几点。具体来说，doSecondLongRunningOperation 和 doThirdLongRunningOperation 方法的签名已更改，以满足继续项的要求。（引发继续项的 Task 对象作为参数传递给继续项方法。）更重要的是，你需要问自己：“消息何时在 TextBox 控件中显示？”第二点的问题是，尽管 Start 方法启动了 Task 操作，但它不会等待其完成，因此消息会在处理进行时出现，而不是在处理完成后出现。

这是一个有些简单的示例，但一般原则很重要，并且至少有两种解决方案。第一种是在显示消息之前等待 Task 操作完成，如下所示：

```
private void slowMethod()
{
    Task task = new Task(doFirstLongRunningOperation);
    task.ContinueWith(doSecondLongRunningOperation);
    task.ContinueWith(doThirdLongRunningOperation);
    task.Start();
    task.Wait();
    message.Text = "Processing Completed";
}
```

但是，对 Wait 方法的调用现在会阻塞执行 slowMethod 方法的线程，从而抵消了最初使用 Task 操作的目的。

> **重要** 一般而言，你绝不应直接在用户界面线程中调用 Wait 方法。

更好的解决方案是定义一个显示消息的继续项，并安排其仅在 doThirdLongRunningOperation 方法完成时运行，这样你就可以删除对 Wait 方法的调用。你可能会想按照以下代码中以粗体显示的方式将此继续项实现为委托（请记住，继续项会将 Task 对象作为参数传递；这就是委托中 t 参数的目的）：

```
private void slowMethod()
{
    Task task = new Task(doFirstLongRunningOperation);
    task.ContinueWith(doSecondLongRunningOperation);
    task.ContinueWith(doThirdLongRunningOperation);
    task.ContinueWith(t => message.Text = "Processing Complete");
    task.Start();
}
```

不幸的是，这种方法又暴露了一个问题。如果你尝试在调试模式下运行此代码，会发现最终的继续项会生成一个 System.Exception 异常，其相当晦涩的消息为：The application called an interface that was marshalled for a different thread。这里的问题是，只有用户界面线程可以操作用户界面控件，而现在你正尝试从另一个线程（即用于运行 Task 操作的线程）向 TextBox 控件写入内容。

你可以通过使用 Dispatcher 对象来解决此问题。Dispatcher 对象是用户界面基础结构的一个组件，你可以通过调用其 RunAsync 方法向其发送请求，以便在用户界面线程上执行工作。此方法接受一个 Action 委托，用于指定要运行的代码。Dispatcher 对象和 RunAsync 方法的详细信息超出了本书的范围，但以下示例展示了如何从继续项中使用它们来显示 slowMethod 方法所需的消息：

```
private void slowMethod()
{
    Task task = new Task(doFirstLongRunningOperation);
    task.ContinueWith(doSecondLongRunningOperation);
    task.ContinueWith(doThirdLongRunningOperation);
    task.ContinueWith(t => this.Dispatcher.RunAsync(
        CoreDispatcherPriority.Normal,
        () => message.Text = "Processing Complete"));
    task.Start();
}
```

这可行，但混乱且难以维护。你现在有一个委托（继续项）来指定另一个委托（由 RunAsync 运行的代码）。

![](img/9e8943a8ec32fe260d556824a524bdf0_628_0.png)

## 定义异步方法：解决方案

C# 中 async 和 await 关键字的目的是使你能够定义和调用可以异步运行的方法。这意味着你不必关心指定继续项或安排代码在 Dispatcher 对象上运行，以确保数据在正确的线程上被操作。简单来说：

- async 修饰符指示方法包含可以异步运行的功能。
- await 运算符指定应执行此异步功能的点。





以下代码示例展示了 `SlowMethod` 方法，该方法使用 `async` 修饰符和 `await` 运算符实现为异步方法：

```
private async void SlowMethod()
{
    await doFirstLongRunningOperation();
    await doSecondLongRunningOperation();
    await doThirdLongRunningOperation();
    message.Text = "Processing Complete";
}
```

此方法现在与原始版本非常相似，这就是 `async` 和 `await` 的强大之处。事实上，这种魔法无非是 C# 编译器对你的代码进行重写的一种练习。当 C# 编译器在 `async` 方法中遇到 `await` 运算符时，它实际上会将该运算符后面的操作数重新格式化为在与 `async` 方法相同的线程上运行的任务。其余代码将转换为在任务完成时运行的延续，同样在同一线程上运行。现在，由于运行 `async` 方法的线程是运行用户界面的线程，因此它可以直接访问窗口中的控件，这意味着它可以直接更新它们，而无需通过 `Dispatcher` 对象进行路由。

虽然这种方法乍一看相当简单，但请牢记以下几点，以避免一些可能的误解：

- `async` 修饰符并不表示方法在单独的线程上异步运行。它所做的只是指定方法中的代码可以分为一个或多个延续。当这些延续运行时，它们在与原始方法调用相同的线程上执行。

- `await` 运算符指定了 C# 编译器可以将代码拆分为延续的点。`await` 运算符本身期望其操作数是一个可等待对象。可等待对象是提供 `GetAwaiter` 方法的类型，该方法返回一个对象，进而提供用于运行代码并等待其完成的方法。C# 编译器将你的代码转换为使用这些方法来创建适当延续的语句。

**重要** 你只能在标记为 `async` 的方法中使用 `await` 运算符。在 `async` 方法之外，`await` 关键字被视为普通标识符。（你甚至可以创建一个名为 `await` 的变量，尽管不建议这样做。）

**注意** 在 C# 7.1 之前，`Main` 方法不能标记为 `async`。此限制现已消失。如果你运行的是 .NET 6.0 或更高版本，可以将 `Main` 标记为 `async`，并使用 `await` 运算符运行异步方法。`Main` 方法仅在异步方法完成时才终止。

在 `await` 运算符的当前实现中，它期望你指定为操作数的可等待对象是一个 `Task` 对象。这意味着你必须对 `doFirstLongRunningOperation`、`doSecondLongRunningOperation` 和 `doThirdLongRunningOperation` 方法进行一些修改。具体来说，每个方法现在必须创建并运行一个 `Task` 对象来执行其工作，并返回对该 Task 的引用。以下示例展示了 doFirstLongRunningOperation 方法的修订版本：

```
private Task doFirstLongRunningOperation()
{
    Task t = Task.Run(() => /* original code for this method goes here */);
    return t;
}
```

还值得考虑是否有机会将 doFirstLongRunningOperation 方法完成的工作拆分为一系列并行操作。如果是，你可以将工作划分为一组 Task 操作，如第 23 章所述。但是，你应该将哪个 Task 对象作为方法的结果返回？

```
private Task doFirstLongRunningOperation()
{
    Task first = Task.Run(() => /* code for first operation */);
    Task second = Task.Run(() => /* code for second operation */);
    return ...; // Do you return first or second?
}
```

如果方法返回 first，SlowMethod 中的 await 运算符将只等待该 Task 操作完成，而不会等待第二个。如果方法返回 second，则逻辑类似。解决方案是使用 async 定义 doFirstLongRunningOperation 方法，并 await 每个 Task 操作，如下所示：

```
private async Task doFirstLongRunningOperation()
{
    Task first = Task.Run(() => /* code for first operation */);
    Task second = Task.Run(() => /* code for second operation */);
    await first;
    await second;
}
```

请记住，当编译器遇到 await 运算符时，它会生成代码，等待参数指定的项目完成，并带有一个运行后续语句的延续。你可以将异步方法返回的值视为运行此延续的 Task 操作的引用。（此描述并不完全准确，但对于本章的目的来说，这是一个足够好的模型。）因此，doFirstLongRunningOperation 方法创建并启动并行运行的 first 和 second 任务，编译器将 await 语句重新格式化为等待 first 完成，然后是等待 second 完成的延续的代码，而 async 修饰符导致编译器返回对该延续的引用。请注意，由于编译器现在确定方法的返回值，你不再自己指定返回值。（事实上，如果你尝试返回值，在这种情况下，你的代码将无法编译。）

> **注意** 如果在异步方法中没有包含 await 语句，该方法只是对执行方法体中代码的 Task 操作的引用。因此，当你调用该方法时，它实际上不会异步运行。在这种情况下，编译器会显示消息“This async method lacks await operators and will run synchronously.”来警告你。

提示。你可以使用 async 修饰符作为前缀修饰委托，从而可以创建使用 await 运算符包含异步处理的委托。

在以下练习中，你将修改第 23 章中的 GraphDemo 应用程序，以使用异步方法生成图表的数据。

## 修改 GraphDemo 应用程序以使用异步方法

- 1. 使用 Microsoft Visual Studio 2022，打开 GraphDemo 解决方案，该解决方案位于你的文档文件夹中的 \Microsoft Press\VCSBS\Chapter 24\GraphDemo 文件夹中。

- 2. 在“解决方案资源管理器”中，展开 MainPage.xaml 节点，并在“代码和文本编辑器”窗口中打开 MainPage.xaml.cs 文件。

- 3. 在 MainPage 类中，找到 plotButton_Click 方法。该方法中的代码如下：

```
private void plotButton_Click(object sender, RoutedEventArgs e)
{
    try
    {
        Random rand = new Random();
        redValue = (byte)rand.Next(0xFF);
        greenValue = (byte)rand.Next(0xFF);
        blueValue = (byte)rand.Next(0xFF);
        tokenSource = new CancellationTokenSource();
        CancellationToken token = tokenSource.Token;

        int dataSize = bytesPerPixel * pixelWidth * pixelHeight;
        byte[] data = new byte[dataSize];

        Stopwatch watch = Stopwatch.StartNew();

        try
        {
            generateGraphData(data, 0, pixelWidth / 2, token);
            duration.Text = $"Duration (ms): {watch.ElapsedMilliseconds}";
        }
        catch (OperationCanceledException oce)
        {
            duration.Text = oce.Message;
        }
        duration.Text = $"Duration (ms): {watch.ElapsedMilliseconds}";

        WriteableBitmap graphBitmap = new WriteableBitmap(pixelWidth, pixelHeight);
        using (Stream pixelStream = graphBitmap.PixelBuffer.AsStream())
        {
            pixelStream.Seek(0, SeekOrigin.Begin);
            pixelStream.Write(data, 0, data.Length);
            graphBitmap.Invalidate();
        }
        graphImage.Source = graphBitmap;
    }
    catch (Exception ex)
    {
        MessageDialog msg = new MessageDialog("Exception", ex.Message);
        msg.ShowAsync();
    }
}
```

这是上一章应用程序的简化版本。它直接从用户界面线程调用 generateGraphData 方法，并且不使用 Task 对象并行生成图表的数据。

> **注意** 如果你在第 23 章的练习中减小了 pixelWidth 和 pixelHeight 字段的大小以节省内存，请在本版本中再次执行此操作，然后再进行下一步。

- 4. 在 Visual Studio 工具栏中，确保平台设置为 **x64**。然后，在“调试”菜单上，选择“启动但不调试”。

- 5. 在 GraphDemo 窗口中，选择“绘制图表”。在生成数据期间，选择“取消”。

请注意，在生成和显示图表期间，用户界面完全没有响应。这是因为 plotButton_Click 方法同步执行其所有工作，包括生成图表的数据。

- 6. 关闭 GraphDemo 应用程序并返回到 Visual Studio。

- 7. 在显示 MainPage 类的“代码和文本编辑器”窗口中，在 generateGraphData 方法上方添加一个名为 generateGraphDataAsync 的新私有方法。该方法应采用与 generateGraphData 方法相同的参数列表，但应返回 Task 对象而不是 void。该方法还应标记为 async，并且应如下所示：

```
private async Task generateGraphDataAsync(byte[] data,
    int partitionStart, int partitionEnd,
    CancellationToken token)
{
}
```

> **注意** 建议为异步方法命名时使用 Async 后缀。

- 8. 在 generateGraphDataAsync 方法中，添加此处以粗体显示的语句。

```
private async Task generateGraphDataAsync(byte[] data, int partitionStart, int partitionEnd, CancellationToken token)
{
    Task task = Task.Run(() =>
        generateGraphData(data, partitionStart, partitionEnd, token));
    await task;
}
```





这段代码创建一个运行 generateGraphData 方法的 Task 对象，并使用 await 运算符等待 Task 操作完成。编译器生成的 Task 对象（作为 await 运算符的结果）是该方法返回的值。

- 9. 返回到 PlotButton_Click 方法，并更改该方法的定义以包含 async 修饰符，如以下代码中粗体所示：

```csharp
private async void PlotButton_Click(object sender, RoutedEventArgs e)
{
    ...
}
```

- 10. 在 PlotButton_Click 方法的内部 try 块中，修改生成图表数据的语句，以异步调用 generateGraphDataAsync 方法，如下面粗体所示：

```csharp
try
{
    await generateGraphDataAsync(data, 0, pixelWidth / 2, token);
    duration.Text = $"Duration (ms): {watch.ElapsedMilliseconds}";
}
...
```

- 11. 在“调试”菜单上，选择“启动但不调试”。

- 12. 在 GraphDemo 窗口中，选择“绘制图表”，并验证应用程序是否正确生成图表。

- 13. 再次选择“绘制图表”。然后，在数据生成过程中，选择“取消”。

这一次，用户界面应该保持响应。只应生成图表的一部分。

![](img/9e8943a8ec32fe260d556824a524bdf0_633_0.png)

- 14. 关闭 GraphDemo 应用程序并返回到 Visual Studio。

## 定义返回值的异步方法

到目前为止，你所看到的所有示例都使用 Task 对象来执行不返回值的工作。但是，你也可以使用任务来运行计算结果的方法。为此，你使用泛型 Task<TResult> 类，其中类型参数 TResult 指定结果的类型。

创建和启动 Task<TResult> 对象的方式与创建和启动普通 Task 对象大致相同。主要区别在于，你执行的代码应返回一个值。例如，以下代码示例中名为 calculateValue 的方法生成一个整数结果。若要使用任务调用此方法，你需要创建并运行一个 Task<int> 对象。你可以通过查询 Task<int> 对象的 Result 属性来获取该方法返回的值。如果任务尚未完成方法的运行且结果尚未可用，则 Result 属性会阻止调用方。这意味着你不需要自行执行任何同步，并且你知道当 Result 属性返回值时，任务已完成其工作。

```csharp
Task<int> calculateValueTask = Task.Run(() => calculateValue(...));
int calculatedData = calculateValueTask.Result; // Block until calculateValueTask completes
...
private int calculateValue(...)
{
    int someValue;
    // Perform calculation and populate someValue
    ...
    return someValue;
}
```

泛型 Task<TResult> 类型也是定义返回值的异步方法的机制基础。在之前的示例中，你了解到可以通过返回 Task 来实现异步 void 方法。如果异步方法实际生成结果，则应返回 Task<TResult> 对象。以下示例演示了这一点，该示例创建了 calculateValue 方法的异步版本：

```csharp
private async Task<int> calculateValueAsync(...)
{
    // Invoke calculateValue using a Task
    Task<int> generateResultTask = Task.Run(() => calculateValue(...));
    await generateResultTask;
    return generateResultTask.Result;
}
```

此方法看起来略显混乱，因为返回类型指定为 Task<int>，但 return 语句实际返回的是 int。请记住，当你定义 async 方法时，编译器会对你的代码进行一些重构，它本质上返回对 Task 的引用，该 Task 运行语句 return generateResultTask.Result; 的延续。此延续返回的表达式类型为 int，因此该方法的返回类型为 Task<int>。

若要调用返回值的异步方法，请使用 await 运算符，如下所示：

```csharp
int result = await calculateValueAsync(...);
```

await 运算符从 calculateValueAsync 方法返回的 Task 对象中提取值，在此示例中将其分配给 result 变量。

## 异步方法陷阱

async 和 await 运算符长期以来一直让程序员感到困惑。重要的是要理解：

- 将方法标记为 async 并不意味着它以异步方式运行。这意味着该方法可以包含可能以异步方式运行的语句。

- await 运算符指示应由单独的任务运行方法，并且调用代码在方法调用完成前处于挂起状态。调用代码使用的线程会被释放并可重复使用。如果该线程是用户界面线程，这一点非常重要，因为它使得用户界面能够保持响应。

- 使用 await 运算符与使用任务的 Wait 方法不同。Wait 方法始终会阻止当前线程，并且在任务完成前不允许其重复使用。

- 默认情况下，在 await 运算符之后，恢复执行的代码会尝试获取用于调用异步方法调用的原始线程。如果该线程繁忙，代码将被阻止。你可以使用 ConfigureAwait(false) 方法来指定该操作可以在任何可用线程上恢复，并减少阻止的可能性。这对于可能需要处理成千上万个并发请求的 Web 应用程序和服务尤其有用。

- 如果 await 运算符之后运行的代码必须在原始线程上执行，则不应使用 ConfigureAwait(false)。如前面示例所示，为每个 await 操作添加 ConfigureAwait(false) 会导致编译器生成的延续可能在单独的线程上运行。这包括尝试为 message 设置 Text 属性的延续，从而导致显示以下消息：The application called an interface that was marshaled for a different thread。

```csharp
private async void slowMethod()
{
    await doFirstLongRunningOperation().ConfigureAwait(false);
    await doSecondLongRunningOperation().ConfigureAwait(false);
    await doThirdLongRunningOperation().ConfigureAwait(false);
    message.Text = "Processing Complete";
}
```

- 不谨慎使用在用户界面线程上运行并返回结果的异步方法可能会导致死锁，从而导致应用程序冻结。请考虑以下示例：

```csharp
private async void myMethod()
{
    var data = generateResult();
    ...
    message.Text = $"Result: {data.Result}";
}

private async Task<string> generateResult()
{
    string result;
    ...
    result = ...;
    return result;
}
```

在此代码中，generateResult 方法返回一个字符串值。但是，myMethod 方法在尝试访问 data.Result 属性之前，不会实际启动运行 generateResult 方法的任务。data 对象是对该任务的引用，如果因为任务尚未运行而 Result 属性不可用，则访问此属性将阻止当前线程，直到 generateResult 方法完成。此外，用于运行 generateResult 方法的任务在方法完成时会尝试恢复调用该方法的线程（用户界面线程），但该线程现在已被阻止。结果是，myMethod 方法无法在 generateResult 方法完成之前结束，而 generateResult 方法无法在 myMethod 方法完成之前结束。解决此问题的方法是 await 运行 generateResult 方法的任务。你可以按如下方式执行此操作：

```csharp
private async void MyMethod()
{
    var data = generateResult();
    ...
    message.Text = $"result: {await data}";
}
```

## 异步方法与 Windows 运行时 API

Windows 8 及更高版本的设计者希望确保应用程序尽可能响应迅速，因此在实现 Windows 运行时 (WinRT) 时，他们决定任何可能需要超过 50 毫秒才能执行的操作都应仅通过异步 API 提供。你可能已经在这本书中注意到这种方法的一两个实例。例如，要向用户显示消息，可以使用 MessageDialog 对象。但是，在显示此消息时，必须使用 ShowAsync 方法，如下所示：

```csharp
using Windows.UI.Popups;
...
MessageDialog dlg = new MessageDialog("Message to user");
await dlg.ShowAsync();
```

MessageDialog 对象显示消息，并等待用户选择作为对话框一部分出现的“关闭”按钮。任何形式的用户交互都可能需要不确定的时间长度——用户在选择“关闭”之前可能已经去吃午饭了——在显示对话框时，通常很重要的是不要阻止应用程序或阻止其执行其他操作（例如响应事件）。MessageDialog 类不提供 ShowAsync 方法的同步版本，但如果你需要同步显示对话框，可以简单地调用 dlg.ShowAsync() 而不使用 await 运算符。

另一个常见的异步处理示例涉及 FileOpenPicker 类，你在第 5 章“使用复合赋值和迭代语句”中见过它。FileOpenPicker 类显示用户可以从中选择的文件列表。与 MessageDialog 类一样，用户可能需要花费相当长的时间来浏览和选择文件，因此此操作不应阻止



应用程序。以下示例演示了如何使用 FileOpenPicker 类显示用户文档文件夹中的文件，并等待用户从此列表中选择单个文件：

```
using Windows.Storage;
using Windows.Storage.Pickers;
...
FileOpenPicker fp = new FileOpenPicker();
fp.SuggestedStartLocation = PickerLocationId.DocumentsLibrary;
fp.ViewMode = PickerViewMode.List;
fp.FileTypeFilter.Add(".*");
StorageFile file = await fp.PickSingleFileAsync();
```

关键语句是调用 PickSingleFileAsync 方法的那一行。这是显示文件列表并允许用户在文件系统中导航并选择文件的方法。（FileOpenPicker 类还提供 PickMultipleFilesAsync 方法，用户可通过该方法选择多个文件。）此方法返回的值为 Task<StorageFile>，await 运算符从结果中提取 StorageFile 对象。StorageFile 类提供了对硬盘上文件的抽象，通过使用此类，你可以打开文件并从中读取或向其中写入。

> 注意 严格来说，PickSingleFileAsync 方法返回 IAsyncOperation<StorageFile> 类型的对象。WinRT 使用其自身的异步操作抽象，并将 .NET Task 对象映射到此抽象；Task 类实现了 IAsyncOperation 接口。如果你使用 C# 进行编程，你的代码不受此转换的影响，你可以简单地使用 Task 对象，而无需关心它们如何映射到 WinRT 异步操作。

文件输入/输出（I/O）是另一种可能导致缓慢操作的来源。StorageFile 类实现了多个异步方法，可通过这些方法执行这些操作而不影响应用程序的响应能力。例如，在第 5 章中，用户使用 FileOpenPicker 对象选择文件后，代码会异步打开此文件以进行读取：

```
StorageFile file = await fp.PickSingleFileAsync();
...
var fileStream = await file.OpenAsync(FileAccessMode.Read);
```

最后一个示例与你在本章和前一章中看到的练习直接相关，涉及向流写入数据。你可能已经注意到，虽然生成图表数据所报告的时间只有几秒钟，但图表实际出现可能需要长达两倍的时间。这是因为数据写入位图的方式。位图将缓冲区中保存的数据作为 WriteableBitmap 对象的一部分进行呈现，而 AsStream 扩展方法为该缓冲区提供 Stream 接口。数据通过此流使用 Write 方法写入缓冲区，如下所示：

```
...
Stream pixelStream = graphBitmap.PixelBuffer.AsStream();
pixelStream.Seek(0, SeekOrigin.Begin);
pixelStream.Write(data, 0, data.Length);
...
```

除非你已将 pixelWidth 和 pixelHeight 字段的值减小以节省内存，否则写入缓冲区的数据量略超过 570 MB（15,000 * 10,000 * 4 字节），因此此 Write 操作可能需要几秒钟。为改善响应时间，你可以使用 WriteAsync 方法异步执行此操作：

```
await pixelStream.WriteAsync(data, 0, data.Length);
```

总结，在为 Windows 构建应用程序时，你应尽可能在各处利用异步性。

## 任务、内存分配与效率

仅因为某个方法标记为 async，并不意味着它总会异步执行。请考虑以下方法：

```
public async Task<int> FindValueAsync(string key)
{
    bool foundLocally = GetCachedValue(key, out int result);
    if (foundLocally)
    return result;

    result = await RetrieveValue(key); // possibly takes a long time
    AddItemToLocalCache(key, result);
    return result;
}
```

此方法的目的是查找与字符串键关联的整数值。例如，你可能正在根据客户姓名查找客户 ID，或者你可能正在根据包含加密键的字符串检索一段数据。FindValueAsync 方法实现了 Cache-Aside 模式（有关此模式的详细讨论，请参阅 https://docs.microsoft.com/en-us/azure/architecture/patterns/cache-aside），即在执行可能耗时的计算或查找操作时，将结果本地缓存，以防近期需要再次使用。如果将相同的键值传递给 FindValueAsync 的后续调用，则可以检索缓存的数据。

Cache-Aside 模式使用以下辅助方法（未显示这些方法的实现）：

- **GetCachedValue** 此方法检查缓存中是否存在带有指定键的项，如果该项在 out 参数中可用，则将其返回。如果在缓存中找到了数据，则该方法的返回值为 true，否则为 false。

- **RetrieveValue** 如果未在缓存中找到该项，则运行此方法。它执行查找数据所需的计算或查找操作并返回数据。此方法运行可能需要相当长的时间，因此以异步方式执行。

- **AddItemToLocalCache** 此方法将指定项添加到本地缓存，以防再次请求。这将使应用程序免于再次执行昂贵的 RetrieveValue 操作。

在理想情况下，缓存将占应用程序生命周期内请求数据的绝大部分，并且需要调用 RetrieveValue 的次数应变得微乎其微。

现在考虑每次代码调用 FindValueAsync 方法时会发生什么。在大多数情况下，工作将同步执行。（它在缓存中找到数据。）数据是一个整数，但它被封装在 Task<int> 对象中返回。创建和填充此对象，并在方法返回时从此对象中检索数据，所需的处理能力和内存分配比直接返回 int 更多。为应对这种情况，提供了 ValueTask 泛型类型。你使用它来指定异步方法的返回类型，但返回值作为值类型在堆栈上封送，而不是作为堆上的引用：

```
public async ValueTask<int> FindValueAsync(string key)
{
    bool foundLocally = GetCachedValue(key, out int result);
    if (foundLocally)
    {
        return result;
    }

    result = await RetrieveValue(key); // possibly takes a long time
    AddItemToLocalCache(key, result);
    return result;
}
```

这并不意味着你应该始终使用 ValueTask 而不是 Task。如果异步方法实际上执行了 await 操作，那么使用 ValueTask 可能会显著降低代码效率，原因我在此无暇详述。因此，一般来说，只有当异步方法的绝大多数调用可能以同步方式执行时，才考虑返回 ValueTask 对象；否则，请继续使用 Task 类型。

> 注意 若要使用 ValueTask 类型，必须使用 NuGet 包管理器将 System.Threading.Tasks.Extensions 包添加到项目中。

## .NET 早期版本中的 IAsyncResult 设计模式

异步性长期以来一直被认为是使用 .NET 构建响应式应用程序的关键要素，该概念早于 .NET Framework 4.0 版中 Task 类的引入。Microsoft 基于 AsyncCallback 委托类型引入了 IAsyncResult 设计模式来处理这些情况。

此模式的具体工作原理超出了本书的范围，但从程序员的角度来看，该模式的实现意味着 .NET 类库中的许多类型以两种方式公开了长时间运行的操作：

- 由单个方法组成的同步形式
- 使用一对名为 BeginOperationName 和 EndOperationName 的方法的异步形式，其中 OperationName 指定正在执行的操作



例如，System.IO 命名空间中的 MemoryStream 类提供了 Write 方法，用于将数据同步写入内存中的流，但它也提供了 BeginWrite 和 EndWrite 方法来异步执行相同的操作。BeginWrite 方法在新线程上启动写入操作。BeginWrite 方法要求程序员提供一个回调方法的引用，该回调方法在写入操作完成时运行；此引用采用 AsyncCallback 委托的形式。在此方法中，程序员应实现任何适当的清理工作，并调用 EndWrite 方法以表示操作已完成。以下代码示例展示了此模式的实际应用：

```
...
Byte[] buffer = ...; // populated with data to write to the MemoryStream
MemoryStream ms = new MemoryStream();
AsyncCallback callBack = new AsyncCallback(handleWriteCompleted);
ms.BeginWrite(buffer, 0, buffer.Length, callBack, ms);
...
private void handleWriteCompleted(IAsyncResult ar)
{
    MemoryStream ms = ar.AsyncState as MemoryStream;
    ...// Perform any appropriate tidying up
    ms.EndWrite(ar);
}
```

传递给回调方法（handleWriteCompleted）的参数是一个 IAsyncResult 对象，其中包含有关异步操作状态以及任何其他状态信息的信息。您可以通过此参数将用户定义的信息传递给回调；提供给 BeginOperationName 方法的最终参数被封装到此参数中。在此示例中，回调接收对 MemoryStream 的引用。

虽然此序列可行，但它是一种混乱的范式，会模糊您正在执行的操作。操作的代码被拆分为两个方法，如果您需要维护此代码，很容易丢失这两个方法之间的逻辑联系。如果您使用 Task 对象，可以通过调用 TaskFactory 类的静态 FromAsync 方法来简化此模型。此方法采用 BeginOperationName 和 EndOperationName 方法，并将它们封装为使用 Task 对象执行的代码。无需创建 AsyncCallback 委托，因为这是由 FromAsync 方法在幕后生成的。因此，您可以像下面这样执行前一个示例中所示的相同操作：

```
...
Byte[] buffer = ...;
MemoryStream s = new MemoryStream();
Task t = Task<int>.Factory.FromAsync(
    s.BeginWrite, s.EndWrite, buffer, 0, buffer.Length, null);
t.Start();
...
await t;
...
```

如果您需要访问由早期版本 .NET 中开发的类型公开的异步功能，此技术非常有用。

## 使用 PLINQ 并行化声明性数据访问

数据访问是另一个响应时间很重要的领域，尤其是当您构建必须搜索冗长数据结构的应用程序时。在早期章节中，您了解了 LINQ 在从可枚举数据结构检索数据方面有多么强大，但所示示例本质上是单线程的。并行 LINQ (PLINQ) 提供了一组基于 Task 对象的 LINQ 扩展，可以帮助您提升性能并并行化某些查询操作。

PLINQ 通过将数据集划分为分区，然后为每个分区并行使用任务来检索与查询指定的条件匹配的数据。任务完成后，每个分区检索到的结果将合并为单个可枚举结果集。PLINQ 适用于涉及大量元素的数据集，或者匹配数据的指定条件涉及复杂且计算开销大的操作的场景。

PLINQ 的一个重要目标是尽可能非侵入式。要将 LINQ 查询转换为 PLINQ 查询，请使用 AsParallel<T> 扩展方法。AsParallel<T> 方法返回一个 Parallel<T>Query 对象，其行为与原始可枚举对象类似，只不过它为许多 LINQ 运算符（例如 Join 和 Where）提供了并行实现。这些 LINQ 运算符的实现基于任务，并使用各种算法尝试在可能的情况下并行运行 LINQ 查询的部分。然而，如同并行计算领域的常态一样，AsParallel<T> 方法并非魔法。您无法保证代码会加速；这完全取决于 LINQ 查询的性质以及它们执行的任务是否适合并行化。

要了解 PLINQ 的工作原理及其适用场景，查看一些示例会有所帮助。以下各部分中的练习演示了一对简单的场景。

## 使用 PLINQ 在遍历集合时提升性能

第一个场景很简单。考虑一个遍历集合并基于处理器密集型计算从集合中检索元素的 LINQ 查询。只要计算相互独立，这种形式的查询就可以从并行执行中受益。集合中的元素可以划分为若干个分区；确切数量取决于计算机的当前负载和可用 CPU 的数量。每个分区中的元素可以由单独的线程处理。处理完所有分区后，可以合并结果。任何支持通过索引访问元素的集合（例如数组或实现 IList<T> 接口的集合）都可以以这种方式管理。

### 对简单集合上的 LINQ 查询进行并行化

- 1. 使用 Visual Studio 2022，打开位于文档文件夹中 \\Microsoft Press\\VCSBS\Chapter 24\PLINQ 文件夹的 PLINQ 解决方案。
- 2. 在解决方案资源管理器中，双击 PLINQ 项目中的 Program.cs，在代码和文本编辑器窗口中显示该文件。

这是一个控制台应用程序。应用程序的骨架结构已为您创建。Program 类包含名为 Test1 和 Test2 的方法，用于说明一对常见场景。Main 方法依次调用每个测试方法。

两个测试方法具有相同的一般结构：它们创建一个 LINQ 查询（您将在本组练习的后面添加执行此操作的代码），运行它，并显示所用时间。每个方法的代码几乎完全与实际创建和运行查询的语句分开。

- 3. 将以下 using 指令添加到文件顶部的列表中：

```
using System.Linq;
```

LINQ 使用的运算符在此命名空间中实现为扩展方法。

- 4. 检查 Test1 方法。此方法创建一个大型整数数组，并用 0 到 200 之间的一组随机数填充它。随机数生成器已设置种子，因此每次运行应用程序时都应获得相同的结果。

- 5. 在此方法的第一个 // TO DO: 注释后立即，添加此处以粗体显示的 LINQ 查询：

```
// TO DO: Create a LINQ query that retrieves all numbers greater than 100
var over100 = from n in numbers
where TestIfTrue(n > 100)
select n;
```

此 LINQ 查询检索 numbers 数组中值大于 100 的所有项。测试 n > 100 本身计算密集程度不足，无法显示并行化此查询的好处，因此代码调用名为 TestIfTrue 的方法，该方法通过执行 SpinWait 操作稍微减慢速度。SpinWait 方法导致处理器在短时间内连续执行特殊“无操作”指令循环，使处理器保持忙碌但不实际执行任何工作。（这称为自旋。）TestIfTrue 方法如下所示：

```
public static bool TestIfTrue(bool expr)
{
    Thread.SpinWait(100);
    return expr;
}
```

- 6. 在 Test1 方法的第二个 // TO DO: 注释后，添加此处以粗体显示的以下代码：

```
// TO DO: Run the LINQ query, and save the results in a List<int> object
List<int> numbersOver100 = new List<int>(over100);
```

请记住，LINQ 查询使用延迟执行，因此在从中检索结果之前不会运行。此语句创建一个 List<int> 对象，并用运行 over100 查询的结果填充它。





- 7. 在 Test1 方法中的第三个 // TODO: 注释之后，添加以粗体显示的以下语句：

```
```
// TODO: Display the results
Console.WriteLine($"There are {numbersOver100.Count} numbers over 100");
```
```

- 8. 在“调试”菜单上，选择“启动但不调试”。记录运行 Test 1 所需的时间以及数组中大于 100 的项数。

- 9. 多次运行应用程序并计算平均时间。验证每次大于 100 的项数是否相同。（应用程序每次运行时都使用相同的随机数种子，以确保测试的可重复性。）完成后返回 Visual Studio。

- 10. LINQ 查询返回的每个项的选择逻辑与所有其他项的选择逻辑独立，因此此查询非常适合进行分区。修改定义 LINQ 查询的语句，并为 numbers 数组指定 AsParallel<T> 扩展方法，如下面粗体所示：

```
var over100 = from n in numbers.AsParallel()
where Test1.True(n > 100)
select n;
```

> **注意** 如果选择逻辑或计算需要访问共享数据，则必须同步并行运行的任务。否则，结果可能不可预测。但是，同步可能会带来开销，并可能抵消并行化查询的好处。

- 11. 在“调试”菜单上，选择“启动但不调试”。验证 Test1 报告的项数与之前相同，但执行测试所需的时间已显著减少。多次运行测试并计算测试所需时间的平均值。

如果在双核处理器或双处理器计算机上运行，您应该看到时间减少 40% 到 45%。如果拥有更多处理器核心，减少幅度应该更加显著。在我的四核机器上，处理时间从 9.5 秒下降到 3.3 秒。

- 12. 关闭应用程序并返回 Visual Studio。

前面的练习展示了通过对 LINQ 查询进行小幅更改即可获得的性能提升。但是，请记住，只有当查询执行的计算需要一定时间时，才会看到这样的结果。我通过空转处理器稍微作弊了一下。如果没有这种开销，查询的并行版本实际上比串行版本更慢。在下一个练习中，您将看到一个在内存中连接两个数组的 LINQ 查询。这次，练习使用了更真实的数据量，因此无需人为减慢查询速度。

## 并行化连接两个集合的 LINQ 查询

- 1. 在“解决方案资源管理器”中，在“代码和文本编辑器”窗口中打开 Data.cs 文件并找到 CustomersInMemory 类。

此类包含一个名为 Customers 的公共字符串数组。Customers 数组中的每个字符串都包含单个客户的数据，字段之间用逗号分隔。这种格式典型地代表了应用程序可能从使用逗号分隔字段的文本文件中读取的数据。第一个字段包含客户 ID，第二个字段包含客户所代表的公司名称，其余字段包含地址、城市、国家或地区以及邮政编码。

- 2. 找到 OrdersInMemory 类。此类与 CustomersInMemory 类类似，但包含一个名为 Orders 的字符串数组。每个字符串中的第一个字段是订单号，第二个字段是客户 ID，第三个字段是下订单的日期。

- 3. 找到 OrderInfo 类。此类包含四个字段：客户 ID、公司名称、订单 ID 和订单日期。您将使用 LINQ 查询从 Customers 和 Orders 数组的数据填充 OrderInfo 对象的集合。

- 4. 在“代码和文本编辑器”窗口中显示 Program.cs 文件，并找到 Program 类中的 Test2 方法。在此方法中，您将创建一个 LINQ 查询，该查询使用客户 ID 连接 Customers 和 Orders 数组，以返回客户列表以及每个客户在 1997 年下的所有订单。（这是古老的数据！）查询将把结果的每一行存储在 OrderInfo 对象中。

- 5. 在此方法的 try 块中，在第一个 // TO DO: 注释之后，添加下面粗体显示的代码。

```
```
// TO DO: Create a LINQ query that retrieves customers and orders from arrays
// Store each row returned in an OrderInfo object
var ordersInfoQuery =
    from c in CustomersInMemory.Customers.AsParallel()
    join o in OrdersInMemory.Orders.AsParallel()
    on c.Split(',')[0] equals o.Split(',')[1]
    where Convert.ToDateTime(o.Split(',')[2], new CultureInfo("en-US"))
        >= new DateTime(1997, 1, 1) &&
        Convert.ToDateTime(o.Split(',')[2], new CultureInfo("en-US"))
        < new DateTime(1998, 1, 1)
    select new OrderInfo
    {
        CustomerID = c.Split(',')[0],
        CompanyName = c.Split(',')[1],
        OrderID = Convert.ToInt32(o.Split(',')[0]),
        OrderDate = Convert.ToDateTime(o.Split(',')[2],
            new CultureInfo("en-US"))
    };
```

此语句定义 LINQ 查询。请注意，它使用 String 类的 Split 方法将每个字符串拆分为字符串数组。字符串按逗号字符拆分。（逗号被删除。）

一个复杂之处是，数组中的日期采用美国英语格式，因此将它们转换为 DateTime 对象的代码指定了美国英语格式化程序。如果使用区域设置的默认格式化程序，日期可能无法正确解析。总的来说，此查询为每个项生成数据需要执行大量工作。

- 6. 在 Test2 方法中，在第二个 // TODO: 语句之后，添加下面粗体显示的代码。

```
// TODO: Run the LINQ query, and save the results in a List<OrderInfo> object
List<OrderInfo> orderInfo = new List<OrderInfo>(orderInfoQuery);
```

此语句运行查询并填充 orderInfo 集合。

- 7. 在第三个 // TODO: 语句之后，添加此处粗体显示的语句。

```
// TODO: Display the results
Console.WriteLine($"There are {orderInfo.Count} orders");
```

- 8. 在 Main 方法中，注释掉调用 Test1 方法的语句，并取消注释调用 Test2 方法的语句，如下面粗体所示的代码：

```
static void Main(string[] args)
{
    // Test1();
    Test2();
}
```

- 9. 在“调试”菜单上，选择“启动但不调试”。

- 10. 验证 Test2 检索了 3,672 个订单，并记录测试持续时间。

- 11. 多次运行应用程序以获取平均持续时间，然后返回 Visual Studio。

- 12. 在 Test2 方法中，修改 LINQ 查询，为 Customers 和 Orders 数组添加 AsParallel 扩展方法，如下面粗体所示：

```
var orderInfo =
    from c in CustomersInMemory.Customers.AsParallel()
    join o in OrdersInMemory.Orders.AsParallel()
    on c.Split(',')[0] equals o.Split(',')[1]
    where Convert.ToDateTime(o.Split(',')[2], new CultureInfo("en-US"))
        >= new DateTime(1997, 1, 1)
    && Convert.ToDateTime(o.Split(',')[2], new CultureInfo("en-US"))
        < new DateTime(1998, 1, 1)
    select new OrderInfo
    {
        CustomerID = c.Split(',')[0],
        CompanyName = c.Split(',')[1],
        OrderID = Convert.ToInt32(o.Split(',')[0]),
        OrderDate = Convert.ToDateTime(o.Split(',')[2],
            new CultureInfo("en-US"))
    };
```

警告 以这种方式连接两个数据源时，它们都必须是 IEnumerable 对象或 ParallelQuery 对象。这意味着，如果为一个源指定 AsParallel 方法，则也应为另一个源指定 AsParallel。如果不这样做，代码将无法运行，并会停止并报错。

- 13. 多次运行应用程序。请注意，Test2 所需的时间应该比之前显著减少。在我的系统上，时间从平均 440 ms 下降到 250 ms。PLINQ 可以使用多个线程通过并行获取连接每个部分的数据来优化连接操作。

- 14. 关闭应用程序并返回 Visual Studio。

这两个简单的练习向您展示了 AsParallel 扩展方法和 PLINQ 的强大功能。请注意，PLINQ 是一项不断发展的技术，其内部实现随着时间的推移很可能会发生变化。此外，查询中的数据量和执行的处理量会影响 PLINQ 的实用性。对于少量数据，PLINQ 实际上可能会带来显著开销。因此，您不应将这些练习视为应始终遵循的固定规则。相反，它们说明了这样一个观点：您应仔细衡量和评估在自己的环境中使用自己的数据时，使用 PLINQ 可能带来的性能或其他优势。

## 取消 PLINQ 查询

与普通 LINQ 查询不同，您可以取消 PLINQ 查询。为此，您需要从 CancellationTokenSource 对象指定一个 CancellationToken 对象，并使用 ParallelQuery 的 WithCancellation 扩展方法。

```
CancellationToken tok = ...;
var orderInfoQuery =
    from c in
    CustomersInMemory.Customers.AsParallel().WithCancellation(tok)
    join o in OrdersInMemory.Orders.AsParallel()
    on ...
```

在查询中只需指定一次 WithCancellation。取消操作适用于查询中的所有源。如果用于生成 CancellationToken 的 CancellationTokenSource 对象被取消，查询将停止并引发 OperationCanceledException 异常。

## 同步对数据的并发访问

PLINQ 不总是应用程序中最合适的技术。如果手动创建自己的任务，则需要确保这些任务正确协调其活动。.NET 类库提供可用于等待任务完成的方法，您可以使用这些方法在非常粗糙的级别上协调任务。但是，请考虑如果两个任务尝试访问和修改相同的数据会发生什么。如果两个任务同时运行，它们的重叠操作



可能会损坏数据。这种情况可能导致难以纠正的错误，主要是因为其不可预测性。

Task 类提供了一个强大的框架，可用于设计和构建利用多个 CPU 核心并行执行任务的应用程序。但是，在构建执行并发操作的解决方案时，您需要小心，尤其是当这些操作共享对数据的访问时。您对并行操作的调度方式（甚至操作系统可能为使用任务构建的应用程序提供的并行程度）几乎没有控制权。这些决策留给运行时考虑，并取决于运行应用程序的计算机的工作负载和硬件能力。

这种抽象级别是 Microsoft 开发团队的一个刻意设计决策，它消除了在构建需要并发任务的应用程序时理解低级线程和调度细节的必要性。但是，这种抽象是有代价的。虽然一切看起来都像魔法一样运作，但您必须花些精力来理解代码的运行方式；否则，您可能会得到表现出不可预测（且错误）行为的应用程序，如以下示例所示。（此示例可在 ParallelTest 项目中找到，位于包含本章代码的文件夹中。）

```
using System;
using System.Threading;

class Program
{
    private const int NUMELEMENTS = 10;
    static void Main(string[] args)
    {
        SerialTest();
    }

    static void SerialTest()
    {
        int[] data = new int[NUMELEMENTS];
        int j = 0;
        for (int i = 0; i < NUMELEMENTS; i++)
        {
            j = i;
            doAdditionalProcessing();
            data[j] = j;
            doMoreAdditionalProcessing();
        }
        for (int i = 0; i < NUMELEMENTS; i++)
        {
            Console.WriteLine($"Element {i} has value {data[i]}");
        }
    }

    static void doAdditionalProcessing()
    {
        Thread.Sleep(10);
    }

    static void doMoreAdditionalProcessing()
    {
        Thread.Sleep(10);
    }
}
```

SerialTest 方法用一组值填充整数数组（方式有些啰嗦），然后遍历此列表，打印数组中每个项目的索引及其对应项的值。doAdditionalProcessing 和 doMoreAdditionalProcessing 方法只是模拟长时间运行操作的性能，作为处理的一部分，可能会导致运行时让出处理器控制权。程序方法的输出如下所示：

```
Element 0 has value 0
Element 1 has value 1
Element 2 has value 2
Element 3 has value 3
Element 4 has value 4
Element 5 has value 5
Element 6 has value 6
Element 7 has value 7
Element 8 has value 8
Element 9 has value 9
```

现在考虑接下来显示的 ParallelTest 方法。此方法与 SerialTest 方法相同，只是它使用 Parallel.For 构造通过运行并发任务来填充 data 数组。每个任务运行的 lambda 表达式中的代码与 SerialTest 方法中初始 for 循环中的代码相同。

```
using System.Threading.Tasks;
...
static void ParallelTest()
{
    int[] data = new int[NUMELEMENTS];
    int j = 0;
    Parallel.For(0, NUMELEMENTS, (i) =>
    {
        j = i;
        doAdditionalProcessing();
        data[j] = j;
        doMoreAdditionalProcessing();
    });
    for (int i = 0; i < NUMELEMENTS; i++)
    {
        Console.WriteLine($"Element {i} has value {data[i]}");
    }
}
```

ParallelTest 方法的意图是执行与 SerialTest 方法相同的操作，只是使用并发任务，并且（运气好的话）因此运行得快一些。问题是它可能并不总是按预期工作。ParallelTest 方法生成的一些示例输出如下所示：

```
Element 0 has value 2
Element 1 has value 1
Element 2 has value 6
Element 3 has value 1
Element 4 has value 8
Element 5 has value 9
Element 6 has value 8
Element 7 has value 9
Element 8 has value 8
Element 9 has value 9
```

分配给 data 数组中每个项的值并不总是与使用 SerialTest 方法生成的值相同。此外，ParallelTest 方法的进一步运行可能会生成不同的结果集。

如果检查 ParallelTest 方法中的逻辑，您应该能看出问题所在。lambda 表达式包含以下语句：

```
j = i;
doAdditionalProcessing();
data[j] = j;
doMoreAdditionalProcessing();
```

这段代码看起来足够无害。它将变量 i（标识正在运行哪个循环迭代的索引变量）的当前值复制到变量 j，随后将 j 的值存储在由 i 索引的 data 数组元素中。如果 i 包含 5，则 j 被赋值为 5，随后 j 的值被存储在 data[5] 中。但是，在将值赋给 j 然后再读取它之间，代码会执行更多工作：它会调用 doAdditionalProcessing 方法。如果此方法执行时间较长，运行时可能会挂起线程并调度另一个任务。运行 ParallelTest 方法中另一次迭代的并发任务的 For 构造可能会运行并为 j 赋予新值。因此，当原始任务恢复时，分配给 data[5] 的 j 的值不是它存储的值，结果就是数据损坏。更麻烦的是，有时这段代码可能按预期运行并产生正确结果，而有时则不然；这全取决于计算机的繁忙程度以及各种任务的调度时间。因此，这类错误可能在测试期间处于休眠状态，然后在生产环境中突然显现。

变量 j 由所有并发任务共享。如果任务在 j 中存储一个值并随后读取它，则必须确保在此期间没有其他任务修改 j。这需要同步所有可访问该变量的并发任务对其的访问。实现同步访问的一种方法是锁定数据。

## 锁定数据

C# 语言通过 lock 关键字提供锁定语义，您可以使用它来保证对资源的独占访问。使用 lock 关键字的方式如下：

```
object myLockObject = new object();
...
lock (myLockObject)
{
    // Code that requires exclusive access to a shared resource
    ...
}
```

lock 语句尝试获取指定对象上的互斥锁（实际上可以使用任何引用类型，而不仅仅是 object），如果同一对象当前已被另一个线程锁定，则它会阻止执行。当线程获取锁后，lock 语句后面块中的代码将运行。在块结束时，锁会被释放。如果另一个线程正在等待锁而被阻止，则它可以获取锁并继续处理。

## 用于协调任务的同步基元

lock 关键字适用于许多简单场景，但在某些情况下，您可能有更复杂的要求。System.Threading 命名空间包含一些可用于解决这些情况的其他同步基元。这些同步基元是专为任务设计的类；它们公开锁定机制，在任务持有锁时限制对资源的访问。

这些基元支持多种锁定技术，可用于实现不同风格的并发访问，从简单的独占锁（单个任务独占访问资源），到信号量（多个任务可以同时访问资源，但以受控方式访问），再到读写锁（允许不同任务共享资源的只读访问，同时保证需要修改资源的线程独占访问）。以下各节总结了其中一些基元。有关更多信息和示例，请参阅 Visual Studio 2022 提供的文档。

注意 .NET Framework 自初始版本起就包含了一套相当不错的同步基元。以下列表仅描述 System.Threading 命名空间中包含的较新基元。新基元与先前提供的基元之间存在一些重叠。当存在重叠功能时，应使用较新的替代方案，因为它们已针对多 CPU 计算机进行了设计和优化。

讨论构建多线程应用程序所需的所有可能同步机制的理论超出了本书的范围。有关多线程和同步一般理论的更多信息，请参阅 Visual Studio 2022 提供的文档中的主题“Synchronizing Data for Multithreading”。





## ManualResetEventSlim

ManualResetEventSlim 类提供了一种功能，使一个或多个任务可以等待一个事件。ManualResetEventSlim 对象可以处于两种状态之一：已发信号（true）和未发信号（false）。任务创建 ManualResetEventSlim 对象并指定其初始状态。其他任务可以通过调用 Wait 方法等待 ManualResetEventSlim 对象发出信号。如果 ManualResetEventSlim 对象处于未发信号状态，Wait 方法将阻塞任务。另一个任务可以通过调用 Set 方法将 ManualResetEventSlim 对象的状态更改为已发信号。此操作会释放所有正在等待 ManualResetEventSlim 对象的任务，这些任务随后可以恢复运行。Reset 方法将 ManualResetEventSlim 对象的状态重新更改为未发信号。

## SemaphoreSlim

可以使用 SemaphoreSlim 类来控制对资源池的访问。SemaphoreSlim 对象具有一个初始值（非负整数）和一个可选的最大值。通常，SemaphoreSlim 对象的初始值为资源池中的资源数量。访问资源池中资源的任务首先调用 Wait 方法。该方法尝试递减 SemaphoreSlim 对象的值。如果结果非零，则允许线程继续，并可以从资源池中获取一个资源。完成后，任务应在 SemaphoreSlim 对象上调用 Release 方法。此操作会递增 SemaphoreSlim 对象的值。

如果任务调用 Wait 方法，且递减 SemaphoreSlim 对象的值会导致负值，则任务将等待，直到另一个任务调用 Release。

SemaphoreSlim 类还提供 CurrentCount 属性，您可以使用该属性来确定 Wait 操作是否可能立即成功，或者是否会导致阻塞。

## CountdownEvent

可以将 CountdownEvent 类视为信号量的逆运算与手动重置事件的结合体。当任务创建 CountdownEvent 对象时，它会指定一个初始值（非负整数）。一个或多个任务可以调用 CountdownEvent 对象的 Wait 方法，如果其值非零，则任务会被阻塞。Wait 方法不会递减 CountdownEvent 对象的值；相反，其他任务可以调用 Signal 方法来降低该值。当 CountdownEvent 对象的值达到 0 时，所有被阻塞的任务都会收到信号并可以恢复运行。

任务可以使用 Reset 方法将 CountdownEvent 对象的值重新设置为构造函数中指定的值，并且任务可以通过调用 AddCount 方法来增加该值。您可以通过检查 CurrentCount 属性来确定对 Wait 的调用是否可能会阻塞。

## ReaderWriterLockSlim

ReaderWriterLockSlim 类是一种高级同步原语，支持单个写入器和多个读取器。其理念是修改（写入）资源需要独占访问权限，但读取资源不需要。多个读取器可以同时访问同一资源，但不能与写入器同时访问。

想要读取资源的任务会调用 ReaderWriterLockSlim 对象的 EnterReadLock 方法。此操作会对该对象获取读取锁。当任务完成对资源的使用后，它会调用 ExitReadLock 方法，该方法会释放读取锁。多个任务可以同时读取同一资源，并且每个任务都会获取其自己的读取锁。

当任务修改资源时，它可以调用同一 ReaderWriterLockSlim 对象的 EnterWriteLock 方法来获取写入锁。如果当前有一个或多个任务持有该对象的读取锁，则 EnterWriteLock 方法会阻塞，直到所有读取锁都被释放。任务获得写入锁后，可以修改资源并调用 ExitWriteLock 方法来释放锁。

ReaderWriterLockSlim 对象只有一个写入锁。如果另一个任务尝试获取写入锁，它会被阻塞，直到第一个任务释放该写入锁。为确保写入任务不会无限期阻塞，一旦任务请求写入锁，其他任务随后对 EnterReadLock 的所有调用都会被阻塞，直到写入锁被获取并释放。

## Barrier

使用 Barrier 类，您可以暂时停止应用程序中一组任务在特定点的执行，并且只有在所有任务都到达该点后才能继续。它对于需要同步执行一系列并发操作的任务很有用。

当任务创建 Barrier 对象时，它会指定将被同步的任务集合中的任务数量。您可以将此值视为 Barrier 类内部维护的任务计数器。稍后可以通过调用 AddParticipant 或 RemoveParticipant 方法来修改此值。当任务到达同步点时，它会调用 Barrier 对象的 SignalAndWait 方法，该方法会递减 Barrier 对象内部的线程计数器。如果此计数器大于 0，则任务会被阻塞。只有当计数器达到 0 时，所有正在等待 Barrier 对象的任务才会被释放，并且只有在那之后它们才能继续运行。

Barrier 类提供 ParticipantCount 属性，该属性指定其同步的任务数量，以及 ParticipantsRemaining 属性，该属性指示在屏障释放且被阻塞的任务可以继续运行之前，需要有多少个任务调用 SignalAndWait。

您还可以在 Barrier 构造函数中指定一个委托。该委托可以引用一个方法，当所有任务都到达屏障时，该方法将运行。屏障对象作为参数传递给此方法。在该方法完成之前，屏障不会释放，任务也不会被释放。

## 取消同步

ManualResetEventSlim、SemaphoreSlim、CountdownEvent 和 Barrier 类都支持取消，遵循第 23 章中描述的取消模型。这些类中的每个等待操作都可以接受一个可选的 CancellationToken 参数，该参数从 CancellationTokenSource 对象获取。如果您调用 CancellationTokenSource 对象的 Cancel 方法，则每个引用从此源生成的 CancellationToken 的等待操作都会中止并抛出 OperationCanceledException 异常（可能会包装在 AggregateException 异常中，具体取决于等待操作的上下文）。

以下代码展示了如何调用 SemaphoreSlim 对象的 Wait 方法并指定取消令牌。如果等待操作被取消，则会运行 OperationCanceledException catch 处理程序。

```
CancellationTokenSource = new CancellationTokenSource();
CancellationToken = cancellationTokenSource.Token;
...
// Semaphore that protects a pool of 3 resources.
SemaphoreSlim semaphoreSlim = new SemaphoreSlim(3);
...
// Wait on the semaphore, and catch the OperationCanceledException if
// another thread calls Cancel on cancellationTokenSource
try
{
    semaphoreSlim.Wait(cancellationToken);
}
catch (OperationCanceledException e)
{
    ...
}
```

## 并发集合类

许多多线程应用程序的常见需求是在集合中存储和检索数据。.NET 提供的标准集合类默认不是线程安全的，尽管您可以使用前面描述的同步原语来封装向集合中添加、查询和删除元素的代码。但是，此过程可能容易出错且扩展性不佳，因此 .NET 类库在 System.Collections.Concurrent 命名空间中包含了一小组专为任务设计的线程安全集合类和接口。以下列表简要总结了此命名空间中的关键类型：

- **ConcurrentBag<T>** 这是一个用于保存无序项集合的通用类。它包括用于插入（Add）、移除（TryTake）和检查（TryPeek）集合中项的方法。这些方法是线程安全的。该集合也是可枚举的，因此您可以使用 foreach 语句遍历其内容。

- **ConcurrentDictionary<TKey, TValue>** 此类实现了第 18 章“使用集合”中描述的泛型 Dictionary<TKey, TValue> 集合类的线程安全版本。它提供了 TryAdd、ContainsKey、TryGetValue、TryRemove 和 TryUpdate 方法，您可以使用这些方法在字典中添加、查询、移除和修改项。

- **ConcurrentQueue<T>** 此类提供了第 18 章中描述的泛型 Queue<T> 类的线程安全版本。它包括 Enqueue、TryDequeue 和 TryPeek 方法，您可以使用这些方法在队列中添加、移除和查询项。

- **ConcurrentStack<T>** 这是第 18 章中也描述过的泛型 Stack<T> 类的线程安全实现。它提供了 Push、TryPop 和 TryPeek 等方法，您可以使用这些方法在堆栈上推入、弹出和查询项。





注意 为集合类中的方法添加线程安全性会带来额外的运行时开销，因此这些类的速度不如常规集合类。在决定是否并行化一组需要访问共享集合的操作时，请牢记这一点。

## 使用并发集合和锁实现线程安全的数据访问

在接下来的一组练习中，你将实现一个应用程序，使用几何近似法计算圆周率 pi。最初，你将以单线程方式执行计算；然后你将更改代码，使用并行任务执行计算。在此过程中，你会发现一些数据同步问题，你将使用并发集合类和锁来解决这些问题，以确保任务正确协调其活动。

你将实现的算法基于一些简单的数学和统计采样来计算圆周率 pi。如果你绘制一个半径为 r 的圆，并绘制一个与圆相切的正方形，则正方形的边长为 2 * r，如下图所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_654_0.png)

你可以这样计算正方形的面积 S：

```
S = (2 * r) * (2 * r)
```

或

```
S = 4 * r * r
```

圆的面积 C 计算如下：

```
C = pi * r * r
```

重排这些公式，你可以看到：

```
r * r = C / pi
```

和

$r * r = S / 4$

联合这些方程，你得到：

$S / 4 = C / \pi$

因此：

$\pi = 4 * C / S$

关键在于确定圆面积 C 相对于正方形面积 S 的比率值。统计采样就派上用场了。你可以生成一组位于正方形内的随机点，并计算其中有多少个点也落在圆内。如果你生成一个足够大且随机的样本，位于圆内的点与位于正方形内（且也在圆内）的点的比率，近似于两个图形的面积比 C / S。你只需要计数即可。

如何确定一个点是否位于圆内？为了帮助可视化解决方案，在方格纸上绘制正方形，使正方形中心位于原点，即点 (0,0)。然后你可以生成位于范围 (-r, -r) 到 (+r, +r) 之间的值对，即坐标。你可以通过应用毕达哥拉斯定理来确定这些坐标到原点的距离 d，从而判断任何坐标 (x, y) 是否位于圆内。你可以将 d 计算为 ((x * x) + (y * y)) 的平方根。如果 d 小于或等于圆的半径 r，则坐标 (x, y) 指定圆内的一个点，如下图所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_655_0.png)

你可以进一步简化问题，只生成位于图表右上角象限的坐标，这样你只需生成 0 到 r 之间的随机数对。这就是你在练习中将采用的方法。

注意 以下练习旨在在具有多核处理器的计算机上运行。如果你只有单核 CPU，则不会观察到相同的效果。另外，在练习之间不应启动任何其他程序或服务，因为这些可能会影响你看到的结果。

### 使用单线程计算圆周率

- 1. 启动 Visual Studio 2022，如果它尚未运行。

- 2. 打开 CalculatePi 解决方案，它位于你的文档文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 24\\ CalculatePi 文件夹中。

- 3. 在解决方案资源管理器中，在 CalculatePi 项目中，双击 Program.cs 以在代码和文本编辑器窗口中显示该文件。这是一个控制台应用程序。应用程序的骨架结构已为你创建。

- 4. 滚动到文件底部并检查 Main 方法。它如下所示：

```csharp
static void Main(string[] args)
{
    double pi = SerialPI();
    Console.WriteLine("Geometric approximation of PI calculated serially: {0}");
    Console.WriteLine();
    // pi = ParallelPI();
    // Console.WriteLine("Geometric approximation of PI calculated in parallel: {0}");
}
```

此代码调用 SerialPI 方法，该方法使用本练习之前描述的几何算法计算圆周率。该值作为 double 返回并显示。当前被注释掉的代码调用 ParallelPI 方法，该方法执行相同的计算，但使用并发任务。显示的结果应与 SerialPI 方法返回的结果相同。

- 5. 检查 SerialPI 方法。

```csharp
static double SerialPI()
{
    List<double> pointsList = new List<double>();
    Random random = new Random(SEED);
    int numPointsInCircle = 0;
    Stopwatch timer = new Stopwatch();
    timer.Start();
    try
    {
        // TO DO: Implement the geometric approximation of PI
        return 0;
    }
    finally
    {
        long milliseconds = timer.ElapsedMilliseconds;
        Console.WriteLine("SerialPI complete: Duration: {0} ms", milliseconds);
        Console.WriteLine("{0} Points in pointslist: {pointsList.Count}. Points within circle: {numPointsInCircle}");
    }
}
```

此方法生成一大组坐标，并计算每组坐标到原点的距离。该集合的大小由 Program 类顶部的常量 NUMPOINTS 指定。此值越大，坐标集合越大，此方法计算的圆周率值越准确。如果你的计算机内存充足，可以增加 NUMPOINTS 的值。同样，如果你发现运行应用程序时抛出 OutOfMemoryException 异常，可以降低此值。

你将每个点到原点的距离存储在 pointsList List<double> 集合中。坐标数据是使用 random 变量生成的。这是一个 Random 对象，使用常量作为种子，以便每次运行程序时生成相同的随机数集。（这有助于你确定程序运行正确。）如果你想使用不同的值为随机数生成器设置种子，可以更改 Program 类顶部的 SEED 常量。

你使用 numPointsInCircle 变量来计算 pointsList 集合中位于圆边界内的点数。圆的半径由 Program 类顶部的 RADIUS 常量指定。

为了帮助你比较此方法与 Parallel PI 方法之间的性能，代码创建一个名为 timer 的 Stopwatch 变量并启动它。finally 块确定计算耗时并显示结果。出于稍后将描述的原因，finally 块还显示 pointsList 集合中的项数以及它找到的位于圆内的点数。

你将在接下来的几个步骤中将实际执行计算的代码添加到 try 块中。

- 6. 在 try 块中，删除注释并移除 return 语句。（此语句仅用于确保代码编译。）然后将以下代码中以粗体显示的 for 块和语句添加到 try 块中：

```
try
{
   for (int points = 0; points < NUMPOINTS; points++)
   {
      int xCoord = random.Next(RADIUS);
      int yCoord = random.Next(RADIUS);
      double distanceFromOrigin = Math.Sqrt(xCoord * xCoord + yCoord * yCoord);
      pointsList.Add(distanceFromOrigin);
      doAdditionalProcessing();
   }
}
```

此代码块生成一对位于 0 到 RADIUS 范围内的坐标值，并将它们存储在 xCoord 和 yCoord 变量中。然后代码使用毕达哥拉斯定理计算这些坐标到原点的距离，并将结果添加到 pointsList 集合中。





注意 虽然这段代码只执行少量计算工作，但在实际的科学应用程序中，你可能会包含更复杂的计算，这些计算会让处理器忙碌更长时间。为了模拟这种情况，这段代码会调用另一个方法 doAdditionalProcessing。这个方法所做的就是占用若干个 CPU 周期，如下面的代码示例所示。我选择采用这种方法，是为了更好地演示多个任务的数据同步要求，而不是让你编写一个执行高度复杂计算（例如快速傅里叶变换 FFT）的应用程序来让 CPU 保持忙碌。

```
private static void doAdditionalProcessing()
{
    Thread.SpinWait(SPINWAITS);
}
```

SPINWAITS 是 Program 类顶部定义的另一个常量。

- 在 SerialPi 方法中，在 try 块中，在 for 块之后，添加下面示例中以粗体显示的 foreach 语句：

```
try
{
    for (int points = 0; points < NUMPOINTS; points++)
    {
        ...
    }

    foreach (double datum in pointsList)
    {
        if (datum <= RADIUS)
        {
            numPointsInCircle++;
        }
    }
}
```

这段代码遍历 pointsList 集合并依次检查每个值。如果该值小于或等于圆的半径，则递增 numPointsInCircle 变量。循环结束时，numPointsInCircle 应包含落在圆范围内的坐标总数。

- 在 foreach 语句之后，向 try 块添加以下以粗体显示的语句：

```
try
{
    for (int points = 0; points < NUMPOINTS; points++)
    {
        ...
    }

    foreach (double datum in pointsList)
    {
        ...
    }

    double pi = 4.0 * numPointsInCircle / NUMPOINTS;
    return pi;
}
```

第一条语句根据落在圆内的点数与总点数的比率计算 pi，使用前面描述的公式。该值作为方法的结果返回。

- 在“调试”菜单上，选择“启动但不调试”。

程序运行并显示其 pi 的近似值，如下图所示。（在我的计算机上花费了超过 44 秒，所以请做好稍等片刻的准备。）计算结果所需的时间也会显示出来。

![](img/9e8943a8ec32fe260d556824a524bdf0_659_0.png)

> 注意 除了计时之外，你的结果应该与所示相同，即 3.1414888，除非你更改了 NUMPOINTS、RADIUS 或 SEED 常量。

- 关闭控制台窗口并返回到 Visual Studio。

在 SerialPi 方法中，for 循环中生成点并计算其到原点距离的代码是一个明显的可并行化区域。你将在下一个练习中执行此操作。

## 使用并行任务计算 pi

- 在“解决方案资源管理器”中，双击 Program.cs 在代码和文本编辑器窗口中显示该文件（如果尚未打开）。

- 找到 ParallelPi 方法。它包含与 SerialPi 方法初始版本相同的代码，即在你向 try 块添加计算 pi 的代码之前的版本。

- 在 try 块中，删除注释并移除 return 语句。然后将此处以粗体显示的 Parallel.For 语句添加到 try 块中：

```
try
{
    Parallel.For<0, NUMPOINTS, (x) =>
    {
        int xCoord = random.Next(RADIUS);
        int yCoord = random.Next(RADIUS);
        double distanceFromOrigin = Math.Sqrt(xCoord * xCoord + yCoord * yCoord);
        pointsList.Add(distanceFromOrigin);
        doAdditionalProcessing();
    });
}
```

此构造是 SerialPi 方法中 for 循环代码的并行等价物。原始 for 循环的主体被包装在 lambda 表达式中。请记住，循环的每次迭代都是使用任务执行的，任务可以并行运行。并行程度取决于计算机上可用的处理器核心数和其他资源。

- 将以下以粗体显示的代码添加到 try 块中，位于 Parallel.For 语句之后。此代码与 SerialPi 方法中的相应语句相同。

```
try
{
    Parallel.For (... 
    {
        ...
    });
    foreach (double datum in pointsList)
    {
        if (datum <= RADIUS)
        {
            numPointsInCircle++;
        }
    }
    double pi = 4.0 * numPointsInCircle / NUMPOINTS;
    return pi;
}
```

- 在 Program.cs 文件末尾附近的 Main 方法中，取消注释调用 ParallelPi 方法的代码以及显示结果的 Console.WriteLine 语句。

- 在“调试”菜单上，选择“启动但不调试”。

程序运行。下图显示典型输出。（你的计时可能不同。我使用的是四核处理器）

```
Microsoft Visual Studio Debug Console

SerialPi complete. Duration: 40969 ms
Points in parallel: 100000000. Points within circle: 7853722
Geometric approximation of Pi calculated serially: 3.1414888

ParallelPi complete. Duration: 18727 ms
Points in parallel: 95249599. Points within circle: 5968861
Geometric approximation of Pi calculated in parallel: 3.8035444

C:\Users\student\Documents\Microsoft Press\Visual C#\Chapter 24\CalculatePI -
MPI.exe (process 9688) exited with code 0.
Press any key to close this window . . .
```

ParallelPi 方法的运行速度比 SerialPi 方法快得多。但是，虽然 SerialPi 方法计算的值应该与之前完全相同，但 ParallelPi 方法的结果 3.8035444 看起来有点可疑。随机数生成器使用与 SerialPi 方法相同的值作为种子，因此它应该生成相同的随机数序列，得到相同的结果和相同的圆内点数。此外，如果你再次运行应用程序，SerialPi 方法的 pi 值应该相同，但 ParallelPi 方法计算的值可能会不同（并且仍然不准确）。另一个值得注意的点是，ParallelPi 方法中的 pointsList 集合似乎包含的点比 SerialPi 方法中的同一集合少。

![](img/9e8943a8ec32fe260d556824a524bdf0_661_0.png)

> **注意** 如果 pointsList 集合实际上包含预期数量的项，请再次运行应用程序。你会发现，在大多数（但不一定是所有）运行中，它包含的项少于预期。

- 关闭控制台窗口并返回到 Visual Studio。

并行计算出了什么问题？一个好的起点是 pointsList 集合中的项数。此集合是一个泛型 List<double> 对象。但是，此类型不是线程安全的。Parallel.For 语句中的代码调用 Add 方法将值追加到集合，但请记住，此代码是以并发线程运行的任务执行的。因此，考虑到正在添加到集合的项数，某些 Add 调用相互干扰并导致损坏的可能性很高。一个解决方案是使用 System.Collections.Concurrent 命名空间中的集合，因为这些集合是线程安全的。此命名空间中的泛型 ConcurrentBag<T> 类可能是本示例中最合适的集合。

## 使用线程安全的集合

- 在“解决方案资源管理器”中，双击 Program.cs 在代码和文本编辑器窗口中显示该文件（如果尚未打开）。

- 将以下 using 指令添加到文件顶部的列表中：

```
using System.Collections.Concurrent;
```

- 找到 ParallelPi 方法。在此方法开头，将实例化 List<double> 集合的语句替换为创建 ConcurrentBag<double> 集合的代码，如下面代码示例中以粗体显示的那样：

```
static double ParallelPi()
{
    ConcurrentBag<double> pointsList = new ConcurrentBag<double>();
    Random random = ...;
    ...
}
```





请注意，您无法为此类指定默认容量，因此构造函数不接受参数。

您无需更改此方法中的任何其他代码；您通过使用 Add 方法将项添加到 `ConcurrentBag<T>` 集合，这与您将项添加到 `List<T>` 集合所使用的机制相同。

- 4. 在“调试”菜单上，选择“启动但不调试”。

程序运行并使用 SerialPI 和 ParallelPI 方法显示其圆周率近似值。以下图像显示典型输出：

![](img/9e8943a8ec32fe260d556824a524bdf0_662_0.png)

此次，ParallelPI 方法中的 pointsList 集合包含正确数量的点，但圆内的点数（9997111）似乎非常高。它应该与 SerialPI 方法报告的相同。

另请注意，与上一练习相比，ParallelPI 方法所花费的时间有所增加。这是因为 ConcurrentBag<T> 类中的方法必须锁定和解锁数据以保证线程安全，而此过程会增加调用这些方法的开销。在考虑是否适合并行化某个操作时，请牢记这一点。

- 5. 关闭控制台窗口，并返回到 Visual Studio。

您目前在 pointsList 集合中拥有正确数量的点，但现在记录的每个点的值值得怀疑。Parallel.For 构造中的代码调用 Random 对象的 Next 方法，但与泛型 List<T> 类中的方法一样，此方法不是线程安全的。遗憾的是，Random 类没有并发版本，因此您必须采用替代技术来序列化对 Next 方法的调用。由于每次调用都相对简短，使用简单的 lock 来保护对此方法的调用是合理的。

- 1. 在“解决方案资源管理器”中，双击 **Program.cs** 以在代码和文本编辑器窗口中显示该文件（如果尚未打开）。

- 2. 找到 `ParallelPI` 方法。然后修改 `Parallel.For` 语句中 lambda 表达式内的代码，以保护对 `random` 的调用。接下来使用 `lock` 语句。将 pointsList 集合指定为 lock 的主体，如下面加粗所示：

```
static double ParallelPI()
{
    ...
    Parallel.For(0, NUMPOINTS, (x) =>
    {
        int xCoord;
        int yCoord;
        lock(pointsList)
        {
            xCoord = random.Next(RADIUS);
            yCoord = random.Next(RADIUS);
        }
        double distanceFromOrigin = Math.Sqrt(xCoord * xCoord + yCoord * yCoord);
        pointsList.Add(distanceFromOrigin);
        doAdditionalProcessing();
    });
    ...
}
```

请注意，xCoord 和 yCoord 变量在 lock 语句之外声明。这样做是因为 lock 语句定义了其自己的作用域，在指定 lock 语句作用域的块中定义的任何变量在构造退出时都会消失。

- 3. 在 **调试** 菜单上，选择 **启动但不调试**。

此次，由 `SerialPI` 和 `ParallelPI` 方法计算的圆周率值相同。唯一的区别是 `ParallelPI` 方法运行速度快得多。

![](img/9e8943a8ec32fe260d556824a524bdf0_663_0.png)

- 4. 关闭控制台窗口，并返回到 Visual Studio。

## 摘要

在本章中，您了解了如何使用 async 修饰符和 await 运算符定义异步方法。异步方法基于任务，await 运算符指定任务可用于执行异步处理的点。

您还了解了一些有关 PLINQ 的知识，以及如何使用 AsParallel<T> 扩展方法来并行化某些 LINQ 查询。但是，PLINQ 本身是一个庞大的主题，本章仅向您展示了入门方法。有关详细信息，请参阅 Visual Studio 随附文档中的主题“并行 LINQ (PLINQ)”。

本章还向您展示了如何使用为任务提供的同步基元来同步并发任务中的数据访问。您了解了如何使用并发集合类以线程安全的方式维护数据集合。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行，并转到第 25 章，“实现通用 Windows 平台应用的用户界面”。

- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果出现保存对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行此操作 |
|---|---|
| 实现异步方法 | 使用 async 修饰符定义方法，并更改方法返回类型以返回 Task 对象（或 void）。在方法体中，使用 await 运算符指定可执行异步处理的点。例如：private async Task<int> calculateValueAsync(...) { // Invoke calculateValue using a Task<int> = getResultTask = calculateValue(...); await generateResultTask(...); await generateResultTask(...); return generateResultTask.Result; } |
| 并行化 LINQ 查询 | 在查询中使用数据源指定 AsParallel 扩展方法。例如：var over100 = from n in numbers.AsParallel() where ... select n; |
| 在 PLINQ 查询中启用取消 | 在 PLINQ 查询中使用 ParallelQuery 类的 WithCancellation 方法并指定取消令牌。例如：CancellationToken tok = ...; var orderInfoQuery = from c in Customers.InMemory.Customers.AsParallel().WithCancellation(tok) join o in OrdersInMemory.Orders.AsParallel() on ... |
| 同步一个或多个任务以实现对共享数据的线程安全独占访问 | 使用 lock 语句保证对数据的独占访问。例如：<br>object myLockObject = new object();<br>lock (myLockObject)<br>{<br>    // Code that requires exclusive access<br>    to a shared resource<br>    ...<br>} |
| 同步线程并使其等待事件 | 使用 ManualResetEventSlim 对象同步不确定数量的线程。使用 CountdownEvent 对象等待事件被指示指定次数。使用 Barrier 对象协调指定数量的线程，并在操作的特定点同步它们。 |
| 同步对共享资源池的访问 | 使用 SemaphoreSlim 对象。在构造函数中指定池中共享的项数。调用 Wait 方法以获取资源的优先权。在使用完资源后，调用 Release 方法。例如：<br>SemaphoreSlim semaphore = new SemaphoreSlim(3);<br>semaphore.Wait();<br>// Access a resource from the pool<br>semaphore.Release(); |
| 提供对资源的独占写入访问权限但共享读取访问权限 | 使用 ReaderWriterLockSlim 对象。在读取共享资源之前，调用 EnterReadLock 方法。读取完成后，调用 ExitReadLock 方法。在写入共享资源之前，调用 EnterWriteLock 方法。完成写入操作后，调用 ExitWriteLock 方法。例如：<br>ReaderWriterLockSlim readerWriterLock = new ReaderWriterLockSlim();<br>Task readerTask = Task.Factory.StartNew(() => {<br>    readerWriterLock.EnterReadLock();<br>    // Read shared resource<br>    readerWriterLock.ExitReadLock();<br>});<br>Task writerTask = Task.Factory.StartNew(() => {<br>    readerWriterLock.EnterWriteLock();<br>    // Write to shared resource<br>    readerWriterLock.ExitWriteLock();<br>}); |
| 取消阻塞等待操作 | 从 CancellationTokenSource 对象创建取消令牌，并将此令牌指定为等待操作的参数。要取消等待操作，请调用 CancellationTokenSource 对象的 Cancel 方法。例如：<br>CancellationTokenSource<br>cancellationTokenSource = new<br>CancellationToken();<br>CancellationToken token =<br>cancellationTokenSource.Token;<br>// semaphore that protects a pool of 3 resources<br>SemaphoreSlim = new SemaphoreSlim(3);<br>// Wait on the semaphore, and throw an<br>// OperationCanceledException if<br>// another thread calls Cancel on<br>// cancellationTokenSource<br>semaphore.Wait(cancellationToken); |





## 实现通用 Windows 平台应用的用户界面

完成本章后，您将能够：

- 描述典型通用 Windows 平台 (UWP) 应用的功能。
- 使用空白应用模板作为通用 Windows 平台应用的基础。
- 实现可适应不同外形规格和设备方向的可缩放通用 Windows 平台应用用户界面。
- 创建并应用通用 Windows 平台应用的样式。

Windows 提供了一个用于构建和运行高度交互式应用程序的平台，这些应用程序具有持续连接的、触控驱动的用户界面，并支持嵌入式设备传感器。此平台称为 Windows 运行时 (WinRT)。WinRT 为底层 Windows 操作系统提供编程接口，使您能够构建可访问和控制 Windows 资源的应用程序。

您可以使用 Visual Studio 构建可适应各种设备外形规格（从手持平板电脑到配备大型高分辨率屏幕的台式机）的 WinRT 应用程序。使用 Windows 11 和 Visual Studio 2022，您还可以将这些应用程序作为 Microsoft Store 应用发布到 Microsoft Store。

不同设备提供一系列功能和图形用户界面 (GUI) 布局选项。Microsoft 开发了通用 Windows 平台 (UWP)，它运行在 WinRT 之上，作为抽象层，使您能够构建可在各种硬件上运行而无需修改代码的 GUI 应用程序。在本书中，您一直在构建和运行 UWP 应用程序；大部分差异隐藏在用户可以在其设备上设置的配置选项中。

使用 UWP，您可以构建可在最广泛的 Windows 设备上运行的应用程序，而无需维护单独的代码库。除了许多平板电脑、笔记本电脑和台式计算机外，UWP 还可在 Xbox 上使用。

> 注：UWP 定义了一组核心功能和特性。UWP 将设备划分为设备系列：桌面设备系列、移动设备系列、Xbox 设备系列等。每个设备系列定义了一组 API 以及实现这些 API 的设备。此外，UWP 设备系列定义了一组在所有设备系列中均可用的核心功能和特性。每个设备系列可用的库包括条件方法，使应用能够测试当前正在运行的设备系列。

本章的目的是简要介绍支撑 UWP 的概念，并帮助您开始使用 Visual Studio 2022 构建在此环境中运行的应用程序。在本章中，您将了解 Visual Studio 2022 用于构建 UWP 应用程序的一些功能和工具，并将构建一个符合 Windows 11 外观和体验的应用程序。您将专注于学习如何实现可缩放并适应不同设备分辨率和外形规格的用户界面 (UI)，以及如何应用样式以使应用具有独特的外观和体验。后续章节将侧重于应用程序的功能和其他特性。

您可能还记得第 1 章“欢迎使用 C#”中提到，Windows 支持多种用于构建 GUI 应用的平台，从 Windows Forms 和 WPF 到 MAUI 和 WinUI 3.0。WinUI 3.0 可以运行基于 WinRT 的 UWP 代码，但也可以使用 Win32 API 构建本机 Windows 应用程序。预计 WinUI 3.0 将成为在 Windows 上构建 GUI 应用的首选 API，尽管在撰写本文时它尚未完全可用。但是，学习 UWP 的时间并未浪费，因为您学到的关于 UWP 的几乎所有内容都可以应用到 WinUI 3.0。以下图像显示了 WinUI 3.0 与 UWP（和 WinRT）以及 Win32 API 的关系：

| WinUI 3.0 | | | | |
|---|---|---|---|---|
| UWP | Win32 | | | |
| WinRT | | | | |
| 设备 IoT | HoloLens | Surface | Xbox | Windows PC |

> 注：本书篇幅有限，无法提供关于构建 UWP 应用的全面论述。相反，这些最后几章专注于构建使用 Windows UI 的交互式应用的基本原则。有关编写 UWP 应用的详细信息，请访问 Microsoft 网站上的“什么是通用 Windows 平台 (UWP) 应用？”页面 https://docs.microsoft.com/windows/uwp/get-started/universal-application-platform-guide。

### 通用 Windows 平台应用的功能

许多现代手持设备和平板设备使用户能够使用触摸与应用进行交互。您应基于这种用户体验 (UX) 风格设计 UWP 应用。

Windows 11 包含大量基于触摸的控件，这些控件也可与鼠标和键盘一起使用。您无需在应用中分离触摸和鼠标功能；只需为触摸设计应用，用户如果偏好或使用不支持触摸交互的设备，仍可使用鼠标和键盘操作它们。

GUI 响应手势并向用户提供反馈的方式可以大大提升应用的专业感。Visual Studio 2022 随附的 UWP 应用模板包含一个动画库，您可以在应用中使用该库来标准化此反馈，并与 Microsoft 提供的操作系统和软件无缝融合。

> 注：手势一词是指用户可以执行的面向触摸的手动操作。例如，用户可以用手指轻点某个项目，应用程序通常会以与响应鼠标单击或轻点相同的方式响应此手势。但是，手势的表现力远超使用鼠标可以捕获的简单操作。例如，旋转手势涉及用户将两个手指放在屏幕上并沿圆弧移动；在典型的 Windows 11 应用中，此手势应导致 UI 按用户手指移动指示的方向旋转所选对象。其他手势包括分开/捏合手指以放大或缩小项目以显示更多或更少细节，按住以显示有关项目的其他信息（类似于鼠标右键单击），以及滑动以选择项目并将其拖过屏幕。

UWP 旨在在具有不同屏幕尺寸和分辨率的广泛设备上运行。因此，在实现 UWP 应用时，您需要构建软件以使其适应运行环境——自动缩放到设备的屏幕尺寸和方向。这种方法使您的软件面向日益广泛的市场。此外，许多现代设备可以通过内置传感器和加速度计检测其方向以及用户更改方向的速度。UWP 应用可以在用户倾斜或旋转设备时调整其布局，使用户能够以最舒适的模式工作。

您还应了解，移动性是许多现代应用的关键要求。使用 UWP 应用，用户可以漫游，其数据可以通过云迁移到他们在特定时刻正在运行您的应用的任何设备。

UWP 应用的生命周期与传统桌面应用有些不同。您应设计可在平板电脑等设备上运行的应用，在用户将焦点切换到另一个应用时挂起执行，并在焦点返回时恢复运行。这种方法有助于在资源受限的设备上节省资源和电池寿命。Windows 实际上可能会决定关闭挂起的应用，如果它确定需要释放内存等系统资源。当应用下次运行时，它应能够从中断处继续。这意味着您需要准备好在代码中管理应用状态信息，将其保存到硬盘，并在适当的时间点恢复它。





注意 您可以在 Microsoft 网站的“启动、恢复和后台任务”页面上找到有关如何管理 UWP 应用生命周期的更多信息，网址为 https://docs.microsoft.com/windows/uwp/launch-resume/。

当您生成新的 UWP 应用时，可以使用 Visual Studio 2022 提供的工具对其进行打包，并将其上传到 Windows 应用商店。其他用户随后可以连接到应用商店，下载您的应用并安装它。您可以为应用收取费用，也可以免费提供。这种分发和部署机制取决于您的应用是否可信且符合 Microsoft 指定的安全策略。

当您将应用上传到 Windows 应用商店时，它会经过多项检查，以验证其不包含恶意代码且符合 UWP 应用的安全要求。这些安全约束决定了您的应用如何访问其安装所在计算机上的资源。例如，默认情况下，UWP 应用无法直接写入文件系统或监听来自网络的传入请求——这两种行为是病毒和其他恶意软件常见的表现。

如果您的应用需要执行受限操作，可以将其指定为 Package.appxmanifest 文件中应用清单数据的功能。此信息记录在应用的元数据中，并向 Microsoft 发出信号，要求其执行额外测试以验证您的应用是否使用这些功能。Package.appxmanifest 文件是一个 XML 文档，但您可以在 Visual Studio 中使用清单设计器对其进行编辑。以下图片显示了一个示例。在此处，正在使用“功能”选项卡来指定应用程序可以执行的受限操作。

![](img/9e8943a8ec32fe260d556824a524bdf0_669_0.png)

在此示例中，应用程序声明其需要：

- 从 Internet 接收传入数据，但不能充当服务器且无法访问本地网络。
- 访问提供设备位置信息的 GPS 信息。
- 读取和写入用户“图片”文件夹中保存的文件。

用户会了解这些要求，并在所有情况下在安装应用后都可以禁用这些设置。应用程序必须检测到这种情况发生，并准备好回退到替代方案或禁用需要这些功能的功能。

> 注意 您可以在 Microsoft 网站的“应用功能声明”页面上找到有关 UWP 应用支持的功能的更多信息，网址为 https://docs.microsoft.com/windows/uwp/packaging/app-capability-declarations。

理论到此为止；让我们开始构建 UWP 应用吧。

## 使用空白应用模板构建通用 Windows 平台应用

构建 UWP 应用的最简单方法是使用 Windows 11 上 Visual Studio 2022 包含的 UWP 应用模板。前面章节中实现的许多基于 GUI 的应用程序都使用了空白应用模板，这是一个很好的起点。

### 创建 Adventure Works 客户应用

- 1. 如果 Visual Studio 2022 未在运行，请启动它，然后选择“创建新项目”。如果 Visual Studio 2022 已打开，在“文件”菜单上，指向“新建”，然后选择“项目”。

- 2. 在“创建新项目”对话框中，将“语言”下拉列表框设置为 **C#**，将“平台”下拉列表框设置为 **Windows**，将“项目类型”下拉列表框设置为 **UWP**。然后选择 **空白应用(通用 Windows)** 模板，并选择 **下一步**。

![](img/9e8943a8ec32fe260d556824a524bdf0_671_0.png)

- 3. 在“配置新项目”对话框中，在“项目名称”字段中键入 **客户**。在“位置”字段中，在您的“文档”文件夹下键入 **Microsoft Press\\VCSBS\\Chapter 25**。然后选择 **创建**。

- 4. 在“新建通用 Windows 项目”对话框中，接受“目标版本”和“最低版本”下拉列表框中的默认值，然后选择 **确定**。

新应用已创建，并显示“概述”页面。此页面包含可用于开始创建、配置和部署 UWP 应用的信息链接。

![](img/9e8943a8ec32fe260d556824a524bdf0_672_0.png)

- 5. 在“解决方案资源管理器”中，双击 **MainPage.xaml**。

“设计视图”窗口将出现并显示一个空白页。您可以从“工具箱”拖动控件以添加应用所需的各种控件，如第 1 章所示。但是，对于此练习，更有教益的是专注于定义窗体布局的 XAML 标记。如果您检查此标记，它应该如下所示：

```
<Page
    x:Class="Customers.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:Customers"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">

    <Grid>

    </Grid>
</Page>
```

窗体以 XAML <Page> 标记开始，以关闭的 </Page> 标记结束。这些标记之间的所有内容都定义了页面的内容。

<Page> 标记的属性包含多个形式为 xmlns:id="..." 的声明。这些是 XAML 命名空间声明，其操作方式类似于 C# using 指令，因为它们将项带入作用域。您可以添加到页面中的许多控件和其他项都定义在这些 XAML 命名空间中，您可以忽略其中的大部分声明。但是，有一个看起来相当奇怪的声明您应该注意：

```
xmlns:local="using:Customers"
```

此声明将 C# 客户命名空间中的项带入作用域。您可以在 XAML 代码中通过将 local 作为前缀来引用此命名空间中的类和其他类型。客户命名空间是为应用中的代码生成的命名空间。

- 6. 在“解决方案资源管理器”中，展开 MainPage.xaml，然后双击 MainPage.xaml.cs 以在“代码和文本编辑器”窗口中显示它。

回想本书前面练习中提到的，这是包含窗体应用逻辑和事件处理程序的 C# 文件。它如下所示（为了节省空间，已省略文件顶部的 using 指令）：

```
// The Blank Page item template is documented at http://go.microsoft.com/fwlink/?LinkId=402352&clcid=0x409
namespace Customers
{
    /// <summary>
    /// An empty page that can be used on its own or navigated to within a Frame.
    /// </summary>
    public sealed partial class MainPage : Page
    {
        public MainPage()
        {
            this.InitializeComponent();
        }
    }
}
```

此文件定义了客户命名空间中的类型。该页面由名为 MainPage 的类实现，并继承自 Page 类。Page 类实现了 UWP 应用中 XAML 页面的默认功能，因此您只需在 MainPage 类中编写定义应用特定逻辑的代码即可。

- 7. 返回“设计视图”窗口中的 MainPage.xaml 文件。如果您查看页面的 XAML 标记，应注意 <Page> 标记包含以下属性：

```
x:Class="Customers.MainPage"
```

此属性将定义页面布局的 XAML 标记与提供页面背后逻辑的 MainPage 类相连接。

这就是简单 UWP 应用的基本管道。当然，使图形应用有价值的在于它向您呈现信息的方式。这并不总是听起来那么简单。设计一个吸引人且易于使用的 GUI 需要并非所有开发人员都具备的专业技能。（我知道，因为我自己就缺乏这些技能。）但是，许多具备这些技能的平面设计师并不是程序员，因此，尽管他们可能能够设计出精彩的用户界面，但可能无法实现使其有用所需的逻辑。幸运的是，Visual Studio 2022 使您能够将用户界面设计与业务逻辑分离，以便平面设计师和开发人员可以合作构建一个外观非常酷且运行良好的应用。开发人员只需专注于应用的基本布局，并让平面设计师提供样式即可。

## 实现可缩放的用户界面

构建 UWP 应用用户界面布局的关键是了解如何使其缩放并适应用户可能运行应用的设备上可用的不同外形规格。在以下练习中，您将探讨如何实现此缩放。

### 为客户应用布局页面

- 1. 打开“设计视图”窗口顶部工具栏左侧的下拉列表框。

下拉列表框使您能够选择设计图面的分辨率和外形规格。还有一对按钮，可用于为支持旋转的设备选择方向（纵向或横向）。（许多平板电脑和其他手持设备支持旋转，但台式机、Xbox、Surface Hub、IoT 设备和 HoloLens 设备不支持。）其目的是使您能够选择不同选项，以快速查看用户界面在不同设备上的显示效果。

![](img/9e8943a8ec32fe260d556824a524bdf0_674_0.png)





> 注意 默认布局适用于横向方向的 13.5 英寸屏幕 Surface Book。此外形规格不支持竖屏模式。

- 2. 在下拉列表框中，选择 **8 英寸平板电脑 (1280 x 800)**。这是支持旋转的平板设备的外形规格。横屏和竖屏模式均可用。

- 3. 选择 **13.3 英寸桌面电脑**。这是你将用于 Customers 应用程序的外形规格。此外形规格默认为横屏方向。

> 注意 你可能会发现设计视图窗口中的页面布局显示得太小或太大。你可以使用设计视图窗口左下角的缩放下拉列表框进行放大和缩小。

- 4. 查看 MainPage 页面的 XAML 标记。该页面包含一个 Grid 控件：

```
<Grid>
</Grid>
```

了解 Grid 控件的工作原理是构建可缩放且灵活的用户界面的基础。Page 元素只能包含单个项。如果需要，你可以将 Grid 控件替换为 Button，如以下示例所示。

> 注意 不要键入以下代码。它仅用于说明目的。

```
<Page
    x:Class="Customers.MainPage"
    ... >
    <Button Content="Click Me"/>
</Page>
```

然而，生成的应用程序可能不太有用；一个只包含按钮且不显示其他内容的表单不太可能获得“世界最佳应用”奖项。如果你尝试向页面添加第二个控件（例如 TextBox 控件），你的代码将无法编译，并会出现以下图像中显示的错误。

![](img/9e8943a8ec32fe260d556824a524bdf0_676_0.png)

Grid 控件的目的是便于向页面添加多个项。Grid 控件是容器控件的一个示例；它可以包含多个其他控件，你可以指定这些其他控件在网格中的位置。还有其他容器控件可用。例如，StackPanel 控件会自动将其包含的控件垂直排列，每个控件都直接位于其紧邻的前一个控件下方。

在此应用中，你将使用 Grid 来保存用户输入和查看客户数据所需的控件。

- 5. 向页面添加 TextBlock 控件，可以从工具箱的 **常用 XAML 控件** 选项卡中拖动它，也可以将文本 `<TextBlock />` 直接键入到 XAML 窗格中 `<Grid>` 开始标记后的空白行上，如下所示：

```
<Grid>
    <TextBlock />
</Grid>
```

> 提示。如果未显示工具箱，请在“视图”菜单上选择“工具箱”，它应该会出现在左侧工具栏中。选择“常用 XAML 控件”以显示工具箱的内容。另外，请注意，你可以将控件的代码直接键入到页面的 XAML 窗口中；不必从工具箱拖动控件。

此 TextBlock 将提供页面的标题。

- 6. 使用以下表格中的值设置 TextBlock 控件的属性：

| 属性 | 值 |
| :--- | :--- |
| HorizontalAlignment | Left |
| Margin | 400,90,0,0 |
| TextWrapping | Wrap |
| Text | Adventure Works Customers |
| VerticalAlignment | Top |
| FontSize | 50 |

你可以使用“属性”窗口设置这些属性，也可以将等效的 XAML 标记键入到 XAML 窗口中，如下所示：

```
<TextBlock HorizontalAlignment="Left" Margin="400,90,0,0" TextWrapping="Wrap" Text="Adventure Works Customers" VerticalAlignment="Top" FontSize="50"/>
```

生成的文本应出现在设计视图窗口中。

![](img/9e8943a8ec32fe260d556824a524bdf0_677_0.png)

当你从工具箱将控件拖动到窗体时，会出现连接器，用于指定控件两侧与其所在容器控件边缘的距离。在前面的示例中，TextBlock 控件的连接器标记的值为 400（距网格左边缘）和 90（距网格顶边缘）。在运行时，如果 Grid 控件大小发生更改，TextBlock 将移动以保留这些距离，在此示例中，这可能导致 TextBlock 距网格右边缘和底边缘的像素距离发生变化。

你可以通过设置 HorizontalAlignment 和 VerticalAlignment 属性来指定控件锚定到的边或边缘。Margin 属性指定距锚定边缘的距离。同样，在此示例中，TextBlock 的 HorizontalAlignment 属性设置为 Left，VerticalAlignment 属性设置为 Top，这就是控件锚定到网格左边缘和顶边缘的原因。Margin 属性包含四个值，按顺序指定控件左侧、顶部、右侧和底部与容器对应边缘的距离。如果控件的一侧未锚定到容器的边缘，则可以将 Margin 属性中对应的值设置为 0。

- 7. 向页面添加四个 TextBlock 控件。这些控件将用作标签，帮助用户识别页面上显示的数据。使用以下表格中的值设置这些控件的属性：

| 控件 | 属性 | 值 |
|---|---|---|
| 第一个标签 | HorizontalAlignment | Left |
| | Margin | 330,190,0,0 |
| | TextWrapping | Wrap |
| | Text | ID |
| | VerticalAlignment | Top |
| | FontSize | 20 |
| 第二个标签 | HorizontalAlignment | Left |
| | Margin | 460,190,0,0 |
| | TextWrapping | Wrap |
| | Text | Title |
| | VerticalAlignment | Top |
| | FontSize | 20 |
| 第三个标签 | HorizontalAlignment | Left |
| | Margin | 620,190,0,0 |
| | TextWrapping | Wrap |
| | Text | First Name |
| | VerticalAlignment | Top |
| | FontSize | 20 |

| 控件 | 属性 | 值 |
|---|---|---|
| 第四个标签 | HorizontalAlignment | Left |
| 第四个标签 | Margin | 975,190,0,0 |
| 第四个标签 | TextWrapping | Wrap |
| 第四个标签 | Text | Last Name |
| 第四个标签 | VerticalAlignment | Top |
| 第四个标签 | FontSize | 20 |

与之前一样，你可以从工具箱拖动控件并使用“属性”窗口设置其属性，也可以将以下 XAML 标记键入到 XAML 窗格中，位于现有 TextBlock 控件之后、`</Grid>` 结束标记之前：

```
<TextBlock HorizontalAlignment="Left" Margin="330,190,0,0" TextWrapping="Wrap"
Text="ID" VerticalAlignment="Top" FontSize="20"/>
<TextBlock HorizontalAlignment="Left" Margin="460,190,0,0" TextWrapping="Wrap"
Text="Title" VerticalAlignment="Top" FontSize="20"/>
<TextBlock HorizontalAlignment="Left" Margin="620,190,0,0" TextWrapping="Wrap"
Text="First Name" VerticalAlignment="Top" FontSize="20"/>
<TextBlock HorizontalAlignment="Left" Margin="975,190,0,0" TextWrapping="Wrap"
Text="Last Name" VerticalAlignment="Top" FontSize="20"/>
```

- 8. 在 TextBlock 控件下方，添加三个 TextBox 控件以显示文本 ID、First Name 和 Last Name。使用以下表格设置这些控件的值。请注意，Text 属性应设置为空字符串 ("")。还要注意，id TextBox 控件标记为只读。这是因为客户 ID 将在你稍后添加的代码中自动生成：

| 控件 | 属性 | 值 |
|---|---|---|
| 第一个文本框 | x:Name | id |
| 第一个文本框 | HorizontalAlignment | Left |
| 第一个文本框 | Margin | 300,240,0,0 |
| 第一个文本框 | TextWrapping | Wrap |
| 第一个文本框 | Text | |
| 第一个文本框 | VerticalAlignment | Top |
| 第一个文本框 | FontSize | 20 |
| 第一个文本框 | IsReadOnly | True |
| 第二个文本框 | x:Name | firstName |
| 第二个文本框 | HorizontalAlignment | Left |
| 第二个文本框 | Margin | 550,240,0,0 |
| 第二个文本框 | TextWrapping | Wrap |
| 第二个文本框 | Text | |
| 第二个文本框 | VerticalAlignment | Top |
| 第二个文本框 | FontSize | 20 |

| 控件 | 属性 | 值 |
|---|---|---|
| 第三个文本框 | x:Name | LastName |
| | HorizontalAlignment | Left |
| | Margin | 875,240,0,0 |
| | TextWrapping | Wrap |
| | Text | |
| | VerticalAlignment | Top |
| | FontSize | 20 |

以下代码显示了这些控件的等效 XAML 标记：

```
<TextBox x:Name="id" HorizontalAlignment="Left" Margin="350,240,0,0" TextWrapping="Wrap"
Text="" VerticalAlignment="Top" FontSize="20" IsReadOnly="True"/>
<TextBox x:Name="firstName" HorizontalAlignment="Left" Margin="550,240,0,0"
TextWrapping="Wrap" Text="" VerticalAlignment="Top" Width="300" FontSize="20"/>
<TextBox x:Name="lastName" HorizontalAlignment="Left" Margin="875,240,0,0"
TextWrapping="Wrap" Text="" VerticalAlignment="Top" Width="300" FontSize="20"/>
```

Name 属性对控件不是必需的，但如果你想在应用的 C# 代码中引用该控件，则很有用。请注意，Name 属性带有 x: 前缀。这是对 XAML 标记顶部 Page 特性中指定的 XML 命名空间 http://schemas.microsoft.com/winfx/2006/xaml 的引用。该命名空间为所有控件定义了 Name 属性。

![](img/9e8943a8ec32fe260d556824a524bdf0_680_0.png)

> 注意 没有必要了解 Name 属性以这种方式定义的原因，
> 但如需更多信息，你可以阅读文章“x:Name 指令”，网址为 https://docs.microsoft.com/dotnet/desktop/xml-services/xaml/xname-directive。

Width 属性指定控件的宽度，TextWrapping 属性指示当用户尝试输入超出控件宽度的信息时会发生什么。在此示例中，所有 TextBox 控件都会将文本换行到相同宽度的另一行（控件将垂直扩展）。替代值 NoWrap 会导致用户输入时文本水平滚动。

- 9. 向窗体添加 ComboBox 控件，将其放置在 Title TextBlock 控件下方，位于 id 和 firstName TextBox 控件之间。按如下方式设置此控件的属性：

| 属性 | 值 |
|---|---|
| x:Name | title |
| HorizontalAlignment | Left |
| Margin | 420,240,0,0 |
| VerticalAlignment | Top |
| Width | 100 |
| FontSize | 20 |





此控件的等效 XAML 标记如下：

```
<ComboBox x:Name="title" HorizontalAlignment="Left" Margin="420,240,0,0" VerticalAlignment="Top" Width="100" FontSize="20"/>
```

使用 ComboBox 控件显示用户可从中选择的一组值。

- 10. 在 XAML 窗格中，替换 ComboBox 控件的定义并添加四个 ComboBoxItem 控件，具体方法如下（以粗体显示）：

```
<ComboBox x:Name="title" HorizontalAlignment="Left" Margin="420,240,0,0" VerticalAlignment="Top" Width="75" FontSize="20"/>
<ComboBoxItem Content="Mr"/>
<ComboBoxItem Content="Mrs"/>
<ComboBoxItem Content="Ms"/>
<ComboBoxItem Content="Miss"/>
</ComboBox>
```

应用运行时，ComboBoxItem 元素会显示在下拉列表中，用户可以从中选择一项。

此代码中有一个重要的语法点需要注意：ComboBox 标记已拆分为开始 <ComboBox> 标记和结束 </ComboBox> 标记。你将 ComboBoxItem 控件放置在这两个标记之间。

> 注意 ComboBox 控件可以显示简单元素（例如显示文本的一组 ComboBoxItem 控件），但也可以包含更复杂的元素（例如按钮、复选框和单选按钮）。如果要添加简单的 ComboBoxItem 控件，手动键入 XAML 标记可能更简单；但如果要添加更复杂的控件，属性窗口中提供的对象集合编辑器（Object Collection Editor）可能非常有用。不过，应避免在组合框中过于花哨；最好的应用是提供最直观 UI 的应用，在组合框中嵌入复杂控件可能会让用户感到困惑。

- 11. 向窗体添加两个 TextBox 控件和两个 TextBlock 控件。在 TextBox 控件中，用户可以输入客户的电子邮件地址和电话号码。TextBlock 控件为文本框提供标签。使用下表中的值设置控件的属性：

| 控件 | 属性 | 值 |
|---|---|---|
| 第一个文本块 | HorizontalAlignment | Left |
| 第一个文本块 | Margin | 300, 390, 0, 0 |
| 第一个文本块 | TextWrapping | Wrap |
| 第一个文本块 | Text | Email |
| 第一个文本块 | VerticalAlignment | Top |
| 第一个文本块 | FontSize | 20 |
| 第一个文本框 | x:Name | email |
| 第一个文本框 | HorizontalAlignment | Left |
| 第一个文本框 | Margin | 450,390,0,0 |
| 第一个文本框 | TextWrapping | Wrap |
| 第一个文本框 | Text | Leave Empty |
| 第一个文本框 | VerticalAlignment | Top |
| 第一个文本框 | Width | 400 |
| 第一个文本框 | FontSize | 20 |
| 第二个文本块 | HorizontalAlignment | Left |
| 第二个文本块 | Margin | 300,540,0,0 |
| 第二个文本块 | TextWrapping | Wrap |
| 第二个文本块 | Text | Phone |
| 第二个文本块 | VerticalAlignment | Top |
| 第二个文本块 | FontSize | 20 |
| 第二个文本框 | x:Name | phone |
| 第二个文本框 | HorizontalAlignment | Left |
| 第二个文本框 | Margin | 450,540,0,0 |
| 第二个文本框 | TextWrapping | Wrap |
| 第二个文本框 | Text | Leave Empty |
| 第二个文本框 | VerticalAlignment | Top |
| 第二个文本框 | Width | 200 |
| 第二个文本框 | FontSize | 20 |

这些控件的 XAML 标记应如下所示：

```
<TextBlock HorizontalAlignment="Left" Margin="300,390,0,0" TextWrapping="Wrap"
Text="Email" VerticalAlignment="Top" FontSize="20"/>
<TextBox x:Name="email" HorizontalAlignment="Left" Margin="450,390,0,0"
TextWrapping="Wrap" Text="" VerticalAlignment="Top" Width="400" FontSize="20"/>
<TextBlock HorizontalAlignment="Left" Margin="300,540,0,0" TextWrapping="Wrap"
Text="Phone" VerticalAlignment="Top" FontSize="20"/>
<TextBox x:Name="phone" HorizontalAlignment="Left" Margin="450,540,0,0"
TextWrapping="Wrap" Text="" VerticalAlignment="Top" Width="200" FontSize="20"/>
```

设计视图窗口中完成的窗体应如下图所示。

![](img/9e8943a8ec32fe260d556824a524bdf0_683_0.png)

- 12. 在“调试”菜单上，选择“启动调试”以生成并运行应用。

应用启动并显示窗体。你可以向窗体输入数据并从组合框中选择标题，但暂时无法做更多操作。然而，更大的问题是，取决于屏幕分辨率，窗体看起来很糟糕。（如果窗体看起来正常，请拖动右侧边缘使其变窄。）设计的右侧已被截断，大部分文本已换行，且“姓”文本框已被截断。

![](img/9e8943a8ec32fe260d556824a524bdf0_683_1.png)

- 13. 选择并拖动窗口右侧以扩展显示，使文本和控件的显示方式与它们在 Visual Studio 的设计视图窗口中出现时一致。这是按设计意图确定的窗体最佳尺寸。

- 14. 将显示 Customers 应用的窗口调整为最小宽度。这次，窗体的大部分消失了。部分 TextBlock 内容会换行，但在这种视图下窗体显然无法使用。

- 15. 返回 Visual Studio，并在 **调试** 菜单上选择 **停止调试**。

这是一个关于如何谨慎布局应用的深刻教训。尽管应用在与设计视图窗口大小相同的窗口中运行时看起来没问题，但一旦将窗口调整为更窄的视图，它就会变得不那么有用（甚至完全无用）。此外，该应用假设用户将在横向方向的设备上查看屏幕。如果暂时将设计视图窗口切换到 12 英寸平板电脑外形规格并选择纵向方向按钮，你可以看到如果用户在支持不同方向的平板电脑上运行应用并将设备旋转为纵向模式时，窗体会是什么样子。（之后不要忘记切换回 13.3 英寸台式机外形规格。）

迄今所示的布局技术的问题是，它无法缩放并适应不同的外形规格和方向。幸运的是，你可以使用 Grid 控件的属性以及名为可视状态管理器（Visual State Manager）的另一项功能来解决这些问题。

## 使用 Grid 控件实现表格布局

可以使用 Grid 控件实现表格布局。Grid 控件包含行和列，你可以指定其他控件应放置在哪些行和列中。

Grid 控件的优点在于，你可以将其包含的行和列的大小指定为相对值。这样，如果网格收缩或扩展以适应用户可能切换到的不同外形规格和方向，则行和列可以按比例随网格收缩和扩展。网格中行和列的交点定义一个单元格，如果将控件定位在单元格中，它们会随行和列的收缩和扩展而移动。因此，实现可缩放 UI 的关键是将其分解为一组单元格，并将相关元素放置在同一单元格中。单元格甚至可以包含另一个网格，从而使你能够精确调整每个元素的位置。

如果考虑 Customers 应用，你可以看到 UI 分解为两个主要区域：包含标题的标题区域和包含客户详细信息的主体区域。在考虑这些区域之间的间距以及窗体底部的边距后，你可以为每个区域分配相对大小，如下图所示。

| | ID | 标题 | 名 | 姓 |
|---|---|---|---|---|
| | | | | |
| 电子邮件 | | | | |
| 电话 | | | | |

该图仅显示大致近似值，但标题行的高度是其下方间隔行的两倍。主体行的高度是间隔行的 10 倍，底部边距是间隔行高度的两倍。

要容纳每个区域中的元素，可以定义一个包含四行的网格，并在每行中放置相应的项目。但是，窗体的主体可以由另一个更复杂的网格描述，如下图所示：

| | ID | | 标题 | | 名 | | 姓 | | y |
|---|---|---|---|---|---|---|---|---|---|---|
| | [ ] | | [ ] | | [ ] | | [ ] | | y |
| | | | | | | | | | 2y |
| 电子邮件 | | [ ] | | | | | | | y |
| | | | | | | | | | 2y |
| 电话 | | [ ] | | | | | | | y |
| | | | | | | | | | 4y |
| z | z | z | | 2z | | 2z | z | | |

同样，每行的高度以相对值指定，每列的宽度也是如此。此外，你可以清楚地看到，用于电子邮件和电话的 TextBox 元素并不完全符合此网格模式。





如果你吹毛求疵，你可能会选择在表单主体内定义更多网格，以使这些项目适配。但是，你应该牢记这个网格的目的：定义元素的相对位置和间距。因此，元素超出网格布局中单元格边界是可以接受的。

在下一个练习中，你将修改 Customers 应用的布局，以使用这种网格格式来定位控件。

## 修改布局以适应不同的外形规格和方向

- 1. 在 Customers 应用的 XAML 窗格中，在现有 Grid 控件内部、第一个 TextBlock 控件之前添加另一个 Grid。为这个新 Grid 控件设置边距：距父 Grid 控件左侧和右侧边缘 10 像素，距顶部和底部 20 像素，如以下代码中加粗所示：

```
<Grid>
    <Grid Margin="10,20,10,20">
    </Grid>
    <TextBlock HorizontalAlignment="Left" TextWrapping="Wrap"
    Text="Adventure Works Customers" ... />
    ...
</Grid>
```

> 注意 你可以将行和列定义为现有 Grid 控件的一部分，但为了与其他 UWP 应用保持一致的外观和体验，你应该在页面的左侧和顶部留出一些空白空间。

- 2. 将以下加粗的 `<Grid.RowDefinitions>` 部分添加到新 Grid 控件中：

```
<Grid Margin="10,20,10,20">
<Grid.RowDefinitions>
    <RowDefinition Height="2*"/>
    <RowDefinition Height="auto"/>
    <RowDefinition Height="10*"/>
    <RowDefinition Height="2*"/>
    <RowDefinition Height="72*"/>
</Grid.RowDefinitions>
</Grid>
```

`<Grid.RowDefinitions>` 部分定义了网格的行。在此示例中，你已定义了四行。你可以将行大小指定为像素中的绝对值，也可以使用 * 运算符来指示大小是相对的，并且 Windows 应在应用运行时根据屏幕的外形规格和分辨率计算行大小。此示例中使用的值对应于前面图中所示的 Customers 表单的标题、主体、间距和底部边距的相对行大小。

- 3. 将包含文本 "Adventure Works Customers" 的 TextBlock 控件移动到 Grid 控件中，位置在 `</Grid.RowDefinitions>` 闭合标签之后、`</Grid>` 闭合标签之前。

- 4. 为 TextBlock 控件添加 Grid.Row 属性并将值设置为 0。

```
<Grid Margin="10,20,10,20">
    <Grid.RowDefinitions>
    </Grid.RowDefinitions>
    <TextBlock Grid.Row="0" ... Text="Adventure Works Customers" ... />
    ...
</Grid>
```

这表示 TextBlock 元素应定位在 Grid 控件的第一行中。（Grid 控件的行和列编号从 0 开始）

> 注意 Grid.Row 属性是附加属性的一个示例。附加属性是控件从其所在的容器控件中接收的属性。在网格之外，TextBlock 控件没有 Row 属性，因为这将毫无意义。但是，当定位在网格中时，Row 属性会附加到 TextBlock 控件，TextBlock 控件可以为其赋值。然后，Grid 控件使用此值来确定在哪里显示 TextBlock 控件。附加属性很容易识别，因为它们采用 ContainerType.PropertyName 的形式。

- 5. 删除 TextBlock 控件的 Margin 属性，并将 HorizontalAlignment 和 VerticalAlignment 属性设置为 Center。这将导致 TextBlock 在行中居中显示。Grid 和 TextBlock 控件的 XAML 标记应如下所示（对 TextBlock 控件的更改已加粗突出显示）：

```
<Grid Margin="10,20,10,20">
    ...
    <TextBlock Grid.Row="0" HorizontalAlignment="Center" TextWrapping="Wrap" Text="Adventure Works Customers" VerticalAlignment="Center" FontSize="50"/>
    ...
</Grid>
```

- 6. 在 TextBlock 控件之后，添加另一个嵌套 Grid 控件。此 Grid 控件将用于布局表单主体中的控件。它应出现在外部 Grid 控件的第三行中（大小为 10* 的行），因此将 Grid.Row 属性设置为 2，如以下代码中加粗所示：

```
<Grid Margin="10,20,10,20">
    <Grid.RowDefinitions>
        <RowDefinition Height="2*"/>
        <RowDefinition Height="auto"/>
        <RowDefinition Height="10*"/>
        <RowDefinition Height="2*"/>
    </Grid.RowDefinitions>
    <TextBlock Grid.Row="0" HorizontalAlignment="Center" ... />
    <Grid Grid.Row="2">
    ...
    </Grid>
</Grid>
```

- 7. 将以下 `<Grid.RowDefinitions>` 和 `<Grid.ColumnDefinitions>` 部分添加到新 Grid 控件中：

```
<Grid.RowDefinitions>
    <RowDefinition Height="40*"/>
    <RowDefinition Height="7*"/>
    <RowDefinition Height="12*"/>
    <RowDefinition Height="4*"/>
    <RowDefinition Height="12*"/>
    <RowDefinition Height="7*"/>
    <RowDefinition Height="40*"/>
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
    <ColumnDefinition Width="1*"/>
    <ColumnDefinition Width="16*"/>
    <ColumnDefinition Width="20*"/>
    <ColumnDefinition Width="4*"/>
    <ColumnDefinition Width="16*"/>
    <ColumnDefinition Width="20*"/>
    <ColumnDefinition Width="4*"/>
    <ColumnDefinition Width="16*"/>
    <ColumnDefinition Width="20*"/>
    <ColumnDefinition Width="4*"/>
    <ColumnDefinition Width="16*"/>
</Grid.ColumnDefinitions>
</Grid>
```

这些行和列定义指定了前面描绘表单主体结构的图中所示的每行和每列的高度和宽度。将容纳控件的每列之间有 20 像素的小间距。

- 8. 将显示 ID、标题、名和姓标签的 TextBlock 控件移动到嵌套 Grid 控件内部，位置紧跟在 `</Grid.ColumnDefinitions>` 闭合标签之后。

- 9. 将每个 TextBlock 控件的 Grid.Row 属性设置为 0（这些标签将出现在网格的第一行中）。然后，将 ID 标签的 Grid.Column 属性设置为 1，将标题标签的 Grid.Column 属性设置为 3，将名标签的 Grid.Column 属性设置为 5，将姓标签的 Grid.Column 属性设置为 7。

- 10. 从每个 TextBlock 控件中删除 Margin 属性，并将 HorizontalAlignment 和 VerticalAlignment 属性设置为 Center。这些控件的 XAML 标记应如下所示（更改已加粗突出显示）：

```
<Grid.RowDefinitions>
...
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
...
</Grid.ColumnDefinitions>
<TextBlock Grid.Row="0" Grid.Column="1" HorizontalAlignment="Center"
TextWrapping="Wrap" Text="ID" VerticalAlignment="Center" FontSize="20"/>
<TextBlock Grid.Row="0" Grid.Column="3" HorizontalAlignment="Center"
TextWrapping="Wrap" Text="Title" VerticalAlignment="Center" FontSize="20"/>
<TextBlock Grid.Row="0" Grid.Column="5" HorizontalAlignment="Center"
TextWrapping="Wrap" Text="First Name" VerticalAlignment="Center" FontSize="20"/>
<TextBlock Grid.Row="0" Grid.Column="7" HorizontalAlignment="Center"
TextWrapping="Wrap" Text="Last Name" VerticalAlignment="Center" FontSize="20"/>
```

- 11. 将 id、firstName 和 lastName TextBox 控件以及 title ComboBox 控件移动到嵌套 Grid 控件内部，位置紧跟在 Last Name TextBlock 控件之后。将这些控件放置在 Grid 控件的第 1 行中。将 id 控件放在列 1，title 控件放在列 3，firstName 控件放在列 5，lastName 控件放在列 7。

- 12. 删除每个控件的 Margin，并将 VerticalAlignment 属性设置为 Center。删除 Width 属性，并将 HorizontalAlignment 属性设置为 Stretch。这会导致控件在显示时占据整个单元格，并且控件会随单元格大小的变化而缩小或增大。

这些控件的完整 XAML 标记应如下所示，更改已加粗突出显示：

```
<Grid Grid.Row="2">
    <Grid.RowDefinitions>
        ...
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        ...
    </Grid.ColumnDefinitions>
    <TextBox Grid.Row="1" Grid.Column="1" x:Name="id" HorizontalAlignment="Stretch" TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20" IsReadOnly="True"/>
    <TextBox Grid.Row="1" Grid.Column="5" x:Name="firstName" HorizontalAlignment="Stretch" TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20"/>
    <TextBox Grid.Row="1" Grid.Column="7" x:Name="lastName" HorizontalAlignment="Stretch" TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20"/>
    <ComboBox Grid.Row="1" Grid.Column="3" x:Name="title" HorizontalAlignment="Stretch" VerticalAlignment="Center" FontSize="20">
    <ComboBoxItem Content="Mr"/>
    <ComboBoxItem Content="Ms"/>
    <ComboBoxItem Content="Miss"/>
    </ComboBox>
</Grid>
```

- 13. 将 Email 标签的 TextBlock 控件和 email TextBox 控件移动到嵌套 Grid 控件中，位置紧跟在 title ComboBox 控件的闭合标签之后。将这些控件放置在 Grid 控件的第 3 行中。将 email 标签放在列 1，email TextBox 控件放在列 3。此外，将 email TextBox 控件的 Grid.ColumnSpan 属性设置为 5；这样，该列可以跨越五列，延伸到其 width 属性指定的值，如前面的图所示。

- 14. 将 Email 标签控件的 HorizontalAlignment 属性设置为 Center，但保持 email TextBox 控件的 HorizontalAlignment 属性设置为 Left。该控件应保持相对于其跨越的第一列左对齐，而不是在所有列中居中。





- 15. 将 Email 标签和 email TextBox 控件的 VerticalAlignment 属性设置为 Center。然后删除这两个控件的 Margin 属性。

The following XAML markup shows the completed definitions of these controls:

以下 XAML 标记显示了这些控件的完整定义：

```xml
<Grid Grid.Row="2">
<Grid.RowDefinitions>
<Grid.RowDefinition />
<Grid.RowDefinition />
...
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<Grid.ColumnDefinition />
...
</Grid.ColumnDefinitions>
...
<ComboBox Grid.Row="1" Grid.Column="3" x:Name="title" ... />
...
<ComboBox>
<TextBlock Grid.Row="3" Grid.Column="1" HorizontalAlignment="Center"
TextWrapping="Wrap" Text="Email" VerticalAlignment="Center" FontSize="20"/>
<TextBlock Grid.Row="3" Grid.Column="3" Grid.ColumnSpan="5" x:Name="email"
HorizontalAlignment="Left" TextWrapping="Wrap" Text="" VerticalAlignment="Center"
Width="400" FontSize="20"/>
</Grid>
```

- 16. 将 Phone 标签的 TextBlock 控件和 phone TextBox 控件移动到嵌套 Grid 控件中，紧跟在 email TextBox 控件之后。将这些控件放置在 Grid 控件的第 5 行中。将 Phone 标签放在第 1 列，将 phone TextBox 控件放在第 3 列。将 phone TextBox 控件的 Grid.ColumnSpan 属性设置为 3。

- 17. 将 Phone 标签控件的 HorizontalAlignment 属性设置为 Center，并保持 phone TextBox 的 HorizontalAlignment 属性设置为 Left。然后将两个控件的 VerticalAlignment 属性设置为 Center，并删除 Margin 属性。

The following XAML markup shows the completed definitions of these controls:

以下 XAML 标记显示了这些控件的完整定义：

```xml
<Grid Grid.Row="2">
<Grid.RowDefinitions>
...
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
...
</Grid.ColumnDefinitions>
<TextBlock ... x:Name="email" ... />
<TextBlock Grid.Row="5" Grid.Column="1" HorizontalAlignment="Center"
TextWrapping="Wrap" Text="Phone" VerticalAlignment="Center" FontSize="20"/>
<TextBlock Grid.Row="5" Grid.Column="3" Grid.ColumnSpan="3" x:Name="phone"
HorizontalAlignment="Left" TextWrapping="Wrap" Text="" VerticalAlignment="Center"
Width="200" FontSize="20"/>
</Grid>
```

In the next exercise, you'll run the app to see how the layout adapts to different resolutions and form factors.

在下一个练习中，你将运行应用以查看布局如何适应不同的分辨率和外形规格。

- 1. On the **Debug** menu, select **Start Debugging**. The app should look similar to the image that follows:

- 1. 在 **调试** 菜单上，选择 **开始调试**。应用应该与以下图像类似：

![](img/9e8943a8ec32fe260d556824a524bdf0_691_0.png)

- 2. Resize the window to make it narrower. The controls should adjust their positions and sizes. However, at some point, the window will become too narrow to display the text and the fixed-width controls (email and phone) correctly, causing text wrapping and truncation. This is how the app might appear on a small tablet or phone.

- 2. 调整窗口大小使其变窄。控件应调整其位置和大小。但是，到了某个点，窗口将变得太窄，无法正确显示文本和固定宽度控件（email 和 phone），导致文本换行和截断。应用在小型平板电脑或手机上可能呈现此样子。

![](img/9e8943a8ec32fe260d556824a524bdf0_691_1.png)

- 3. Return to Visual Studio and stop debugging.

- 3. 返回 Visual Studio 并停止调试。

- 4. In the dropdown list box at the top of the Design View window, select the 6” Phone layout.
The Design View window adjusts the display and confirms how the app might appear on a phone device.

- 4. 在设计视图窗口顶部的下拉列表框中，选择 6 英寸手机布局。
设计视图窗口将调整显示并确认应用在手机设备上可能呈现的样子。

![](img/9e8943a8ec32fe260d556824a524bdf0_692_0.png)

- 5. Experiment with the other device sizes and orientations. Notice how the grid causes the controls to adapt their positions.

- 5. 尝试其他设备大小和方向。注意网格如何导致控件调整其位置。

- 6. Switch back to the 13.3” Desktop layout before continuing.

- 6. 在继续之前，切换回 13.3 英寸桌面布局。

## Adapting the layout by using the Visual State Manager

## 使用可视状态管理器调整布局

The user interface for the Customers app scales for different resolutions and form factors, but it still doesn’t work well if you reduce the width of the view, and it probably wouldn’t look too good on a phone or other narrow device. If you think about it, the solution to the problem in these cases is not so much a matter of scaling the controls as actually laying them out in a different way. For example, it would make better sense if the Customers form looked like the following image in a narrow view.

Customers 应用的用户界面可针对不同分辨率和外形规格进行缩放，但如果缩小视图宽度，它仍然无法正常工作，并且在手机或其他窄型设备上可能看起来也不太好。仔细想一想，在这些情况下，问题的解决方案与其说是缩放控件，不如说是以不同的方式实际布局它们。例如，如果 Customers 窗体在窄视图中如下图所示，则更合理。

![](img/9e8943a8ec32fe260d556824a524bdf0_693_0.png)

You can achieve this effect in several ways:

可以通过多种方式实现此效果：

- **By creating several versions of the MainPage.xaml file, one for each device family** Each of these XAML files can be linked to the same underlying code (MainPage.xaml.cs) so that they all run the same code. For example, to create an XAML file for a smartphone, add a folder named DeviceFamily-Mobile (this name is important!) to the project and then use the Add New Item menu command to add a new XAML view named MainPage.xaml to the folder. Lay out the controls on this page folder as they should be displayed on a smartphone. The XAML view will be linked automatically to the existing MainPage.xaml.cs file. At runtime, the UWP will select the appropriate view based on the type of device that the app is running on.

- **通过为每个设备系列创建 MainPage.xaml 文件的多个版本** 每个 XAML 文件都可以链接到相同的基础代码 (MainPage.xaml.cs)，以便它们都运行相同的代码。例如，要为智能手机创建 XAML 文件，请向项目中添加名为 DeviceFamily-Mobile 的文件夹（此名称很重要！），然后使用“添加新项”菜单命令向文件夹中添加名为 MainPage.xaml 的新 XAML 视图。按应在智能手机上显示的方式在此页面文件夹上布局控件。XAML 视图将自动链接到现有的 MainPage.xaml.cs 文件。在运行时，UWP 将根据应用运行所在的设备类型选择相应的视图。

- **By using the Visual State Manager to modify the layout of the page at runtime** All UWP apps implement a Visual State Manager that tracks the visual state of an app. It can detect when the height and width of the window changes, and you can add XAML markup that positions controls depending on the size of the window. This markup can move controls around or display and hide controls.

- **在运行时使用可视状态管理器修改页面布局** 所有 UWP 应用都实现了可视状态管理器，用于跟踪应用的可视状态。它可以检测窗口高度和宽度何时更改，并且你可以添加 XAML 标记，根据窗口大小定位控件。此标记可以移动控件或显示和隐藏控件。

- **By using the Visual State Manager to switch between views based on the height and width of the window** This approach is a hybrid of the first two options described here, but it’s the least messy (you don’t have to write lots of tricky code to calculate the best position for each control) and the most flexible (it will work if the window is narrowed on the same device).

- **根据窗口高度和宽度使用可视状态管理器在视图之间切换** 此方法是这里描述的前两个选项的混合体，但它是最不凌乱的（你不必编写大量棘手的代码来计算每个控件的最佳位置）且最灵活的（如果在同一设备上缩小窗口，它仍然有效）。

You’ll use the third approach in the next exercises. The first step is to define a layout for the customers’ data that should appear in a narrow view.

你将在下一个练习中使用第三种方法。第一步是定义应在窄视图中显示的客户数据布局。

## To define a layout for the narrow view

## 定义窄视图布局

- 1. In the XAML pane for the Customers app, add the x:Name and Visibility properties shown here in bold to the first nested Grid control:

- 1. 在 Customers 应用的 XAML 窗格中，将此处以粗体显示的 x:Name 和 Visibility 属性添加到第一个嵌套 Grid 控件：

```xml
<Grid>
    <Grid x:Name="customersTabularView" Margin="10,20,10,20" Visibility="Collapsed">
    ...
    </Grid>
</Grid>
```

This Grid control will hold the default view of the form. You'll reference this Grid control in other XAML markup later in this set of exercises—thus the requirement to give it a name. The Visibility property specifies whether the control is displayed (Visible) or hidden (Collapsed). The default value is Visible, but for the time being, you'll hide this Grid control while you define another one to display the data in a columnar format.

此 Grid 控件将保存窗体的默认视图。你将在本组练习的后面部分在其他 XAML 标记中引用此 Grid 控件——因此需要为其命名。Visibility 属性指定控件是显示 (Visible) 还是隐藏 (Collapsed)。默认值为 Visible，但目前，你将隐藏此 Grid 控件，同时定义另一个 Grid 控件以列格式显示数据。

- 2. After the closing </Grid> tag for the customersTabularView Grid control, add another Grid control. Set the x:Name property to customersColumnarView, set the Margin property to 10, 20, 10, 20, and set the Visibility property to Visible.

- 2. 在 customersTabularView Grid 控件的结束 </Grid> 标记之后，添加另一个 Grid 控件。将 x:Name 属性设置为 customersColumnarView，将 Margin 属性设置为 10, 20, 10, 20，并将 Visibility 属性设置为 Visible。

Tip You can expand and contract elements in the XAML pane of the Design View window and make the structure easier to read by selecting the + and – signs that appear down the left edge of the XAML markup.

提示 你可以在设计视图窗口的 XAML 窗格中展开和折叠元素，并通过选择 XAML 标记左侧边缘出现的 + 和 – 符号来使结构更易于阅读。

```xml
<Grid>
    <Grid x:Name="customersTabularView" Margin="10,20,10,20" Visibility="Collapsed">
    ...
    </Grid>
    <Grid x:Name="customersColumnarView" Margin="10,20,10,20" Visibility="Visible">
    </Grid>
</Grid>
```

This Grid control will hold the “narrow” view of the form. The fields in this grid will be laid out in a columnar manner as described earlier.

此 Grid 控件将保存窗体的“窄”视图。此网格中的字段将如前面所述以列方式布局。

- 3. In the customersColumnarView control, add the following row definitions:

- 3. 在 customersColumnarView 控件中，添加以下行定义：

```xml
<Grid x:Name="customersColumnarView" Margin="10,20,10,20" Visibility="Visible">
    <Grid.RowDefinitions>
        <RowDefinition Height="*"/>
        <RowDefinition Height="10"/>
    </Grid.RowDefinitions>
</Grid>
```

You'll use the top row to display the title and the second, much larger row to display the controls in which users enter data.

你将使用顶行显示标题，并使用第二个（大得多）行显示用户输入数据的控件。

- 4. Immediately after the row definitions, add the TextBlock control shown here in bold. This control displays a truncated title, Customers, in the first row of the Grid control. Set FontSize to 30.

- 4. 在行定义之后立即添加此处以粗体显示的 TextBlock 控件。此控件在 Grid 控件的第一行中显示截断的标题 Customers。将 FontSize 设置为 30。

```xml
<Grid x:Name="customersColumnarView" Margin="10,20,10,20" Visibility="Visible">
    <Grid.RowDefinitions>
    ...
    </Grid.RowDefinitions>
    <TextBlock Grid.Row="0" HorizontalAlignment="Center" TextWrapping="Wrap"
        Text="Customers" VerticalAlignment="Center" FontSize="30"/>
</Grid>
```

- 5. Add another Grid control to row 1 of the customersColumnarView Grid control, directly after the TextBlock control that contains the Customers title. This Grid control will display the labels and data-entry controls in two columns, so add the row and columns definitions shown in bold in the following code example to this Grid control:

- 5. 将另一个 Grid 控件添加到 customersColumnarView Grid 控件的第 1 行中，紧跟在包含 Customers 标题的 TextBlock 控件之后。此 Grid 控件将在两列中显示标签和数据输入控件，因此请将以下代码示例中以粗体显示的行和列定义添加到此 Grid 控件：

```xml
<TextBlock Grid.Row="0" ... />
<Grid Grid.Row="1">
    <Grid.ColumnDefinitions>
        <ColumnDefinition/>
        <ColumnDefinition/>
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition/>
        <RowDefinition/>
        <RowDefinition/>
        <RowDefinition/>
        <RowDefinition/>
    </Grid.RowDefinitions>
</Grid>
```

> Note If all the rows or columns in a set have the same height or width, you don't need to specify their size.

> 注意 如果一组中的所有行或列都具有相同的高度或宽度，则无需指定其大小。

- 6. Copy the XAML markup for the ID, Title, First Name, and Last Name TextBlock controls from the customersTabularView Grid control to the new Grid control, immediately after the row definitions that you just added. Put the ID control in row 0, the Title control in row 1, the First Name control in row 2, and the Last Name control in row 3. Place all controls in column 0.

- 6. 将 ID、Title、First Name 和 Last Name TextBlock 控件的 XAML 标记从 customersTabularView Grid 控件复制到新 Grid 控件中，紧跟在你刚刚添加的行定义之后。将 ID 控件放在第 0 行，将 Title 控件放在第 1 行，将 First Name 控件放在第 2 行，将 Last Name 控件放在第 3 行。将所有控件都放在第 0 列。

```xml
<Grid.RowDefinitions>
    ...
</Grid.RowDefinitions>
...
<TextBlock Grid.Row="0" Grid.Column="0" HorizontalAlignment="Center"
    TextWrapping="Wrap" Text="ID" VerticalAlignment="Center" FontSize="20"/>
<TextBlock Grid.Row="1" Grid.Column="0" HorizontalAlignment="Center"
    TextWrapping="Wrap" Text="Title" VerticalAlignment="Center" FontSize="20"/>
<TextBlock Grid.Row="2" Grid.Column="0" HorizontalAlignment="Center"
    TextWrapping="Wrap" Text="First Name" VerticalAlignment="Center" FontSize="20"/>
<TextBlock Grid.Row="3" Grid.Column="0" HorizontalAlignment="Center"
    TextWrapping="Wrap" Text="Last Name" VerticalAlignment="Center" FontSize="20"/>
```





- 7. 将 customersTabularView Grid 控件中 id、title、firstName 和 lastName TextBox 及 ComboBox 控件的 XAML 标记复制到新的 Grid 控件中，紧跟在 TextBox 控件之后。将 id 控件放在第 0 行，title 控件放在第 1 行，firstName 控件放在第 2 行，lastName 控件放在第 3 行。将所有四个控件放在第 1 列。另外，通过在控件名称前加上字母 c（表示 column）来更改控件名称。此最终更改是必要的，以避免与 customersTabularView Grid 控件中现有控件的名称冲突。

```
<TextBlock Grid.Row="3" Grid.Column="0" HorizontalAlignment="Center"
    TextWrapping="Wrap" Text="Last Name" .../>
<TextBox Grid.Row="0" Grid.Column="..." x:Name="cId" HorizontalAlignment="Stretch"
    TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20" IsReadOnly="True"/>
<TextBox Grid.Row="2" Grid.Column="1" x:Name="cFirstName" HorizontalAlignment="Stretch"
    TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20"/>
<TextBox Grid.Row="3" Grid.Column="1" x:Name="cLastName" HorizontalAlignment="Stretch"
    TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20"/>
<ComboBox Grid.Row="1" Grid.Column="1" x:Name="cTitle" HorizontalAlignment="Stretch"
    VerticalAlignment="Center" FontSize="20">
    <ComboBoxItem Content="Mrs"/>
    <ComboBoxItem Content="Ms"/>
    <ComboBoxItem Content="Miss"/>
    <ComboBoxItem Content="Mrs"/>
</ComboBox>
```

- 8. 将 customersTabularView Grid 控件中电子邮件地址和电话号码的 TextBlock 和 TextBox 控件复制到新的 Grid 控件中，将它们放在 cTitle ComboBox 控件之后。将 TextBlock 控件放在第 0 列、第 4 行和第 5 行，将 TextBox 控件放在第 1 列、第 4 行和第 5 行。将电子邮件 TextBox 控件的名称更改为 cEmail，将电话 TextBox 控件的名称更改为 cPhone。删除 cEmail 和 cPhone 控件的 Width 属性，并将其 HorizontalAlignment 属性设置为 Stretch。

```
<ComboBox ...>
...
</ComboBox>
<TextBlock Grid.Row="4" Grid.Column="0" HorizontalAlignment="Center" TextWrapping="Wrap"
    Text="Email" VerticalAlignment="Center" FontSize="20"/>
<TextBox Grid.Row="4" Grid.Column="1" x:Name="cEmail" HorizontalAlignment="Stretch"
    TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20"/>
<TextBlock Grid.Row="5" Grid.Column="0" HorizontalAlignment="Center"
    TextWrapping="Wrap" Text="Phone" VerticalAlignment="Center" FontSize="20"/>
<TextBox Grid.Row="5" Grid.Column="1" x:Name="cPhone" HorizontalAlignment="Stretch"
    TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20"/>
```

设计视图窗口应显示如下的列式布局：

![](img/9e8943a8ec32fe260d556824a524bdf0_697_0.png)

- 9. 返回 customersTabularView Grid 控件的 XAML 标记，并按如下方式将 Visibility 属性设置为 Visible：

```
<Grid x:Name="customersTabularView" Margin="10,20,10,20" Visibility="Visible">
```

- 10. 在 customersColumnarView Grid 控件的 XAML 标记中，按如下方式将 Visibility 属性设置为 Collapsed：

```
<Grid x:Name="customersColumnarView" Margin="10,20,10,20" Visibility="Collapsed">
```

设计视图窗口应显示 Customers 窗体的原始表格布局。这是应用将使用的默认视图。

您现在已定义将在窄视图中出现的布局。您可能会担心，本质上您所做的只是复制了许多控件并以不同的方式对其进行布局。如果运行窗体并在视图之间切换，一个视图中的数据将如何传输到另一个视图？例如，如果在应用全屏运行时输入客户详细信息，然后切换到窄视图，新显示的控件将不会包含您刚刚输入的相同数据。UWP 应用通过使用数据绑定来解决此问题。这是一种可将同一数据片段关联到多个控件的技术。随着数据的变化，所有控件都会显示更新后的信息。您将在第 26 章“在通用 Windows 平台应用中显示和搜索数据”中了解此工作原理。目前，您只需考虑如何在视图更改时使用可视状态管理器在布局之间切换。您可以使用触发器，当显示的某个方面（例如高度或宽度）发生变化时，这些触发器会提醒可视状态管理器。您可以在应用的 XAML 标记中定义这些触发器执行的可视状态转换。您将在下一个练习中执行此操作。

## 使用可视状态管理器修改布局

- 1. 在 Customers 页面的 XAML 窗格中，在 customersColumnarView Grid 控件的结束 </Grid> 标记之后，添加以下以粗体显示的标记：

```
<Grid x:Name="CustomersColumnView" Margin="10,20,10,20" Visibility="Visible">
...
</Grid>
<VisualStateManager.VisualStateGroups>
<VisualStateGroup>
<VisualState x:Name="TabularLayout">
<VisualState>
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

通过实现一个或多个可视状态组来定义可视状态转换。每个可视状态组指定当可视状态管理器切换到此状态时应发生的转换。每个状态都应赋予有意义的名称，以帮助您识别其目的。

- 2. 将以下以粗体显示的可视状态触发器添加到可视状态组中：

```
<VisualStateManager.VisualStateGroups>
<VisualStateGroup>
<VisualState x:Name="TabularLayout">
<VisualState.StateTriggers>
<AdaptiveTrigger MinWindowWidth="660"/>
</VisualState.StateTriggers>
</VisualState>
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

当窗口宽度低于 660 像素时，此触发器将触发。这是 Customers 页面上的控件和标签开始换行且难以使用的宽度。

- 3. 在触发器定义之后，将以下以粗体显示的代码添加到 XAML 标记中：

```
<VisualStateManager.VisualStateGroups>
<VisualStateGroup>
<VisualState x:Name="TabularLayout">
<VisualState.StateTriggers>
<AdaptiveTrigger MinWindowWidth="660"/>
</VisualState.StateTriggers>
<VisualState.Setters>
<Setter Target="CustomersTabularView.Visibility" Value="Visible"/>
<Setter Target="CustomersColumnView.Visibility" Value="Collapsed"/>
</VisualState.Setters>
</VisualState>
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

此代码指定触发器触发时发生的操作。在此示例中，操作是通过使用 Setter 元素定义的。Setter 元素指定要设置的属性以及属性应设置的值。对于此视图，Setter 命令会更改指定属性的值。customersTabularView Grid 控件将变为可见，而 customersColumnarView Grid 控件将折叠（变为不可见）。

- 4. 在 TabularLayout 可视状态定义之后，添加以下标记，该标记定义切换到列式视图的等效功能：

```
<VisualStateManager.VisualStateGroups>
    <VisualStateGroup>
        <VisualState x:Name="TabularLayout">
            ...
        </VisualState>
        <VisualState x:Name="ColumnarLayout">
            <VisualState.StateTriggers>
                <AdaptiveTrigger MinWindowWidth="0"/>
            </VisualState.StateTriggers>
            <VisualState.Setters>
                <Setter Target="customersTabularView.Visibility" Value="Collapsed"/>
                <Setter Target="customersColumnarView.Visibility" Value="Visible"/>
            </VisualState.Setters>
        </VisualState>
    </VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

当窗口宽度低于 660 像素时，应用将切换到 ColumnarLayout 状态；customersTabularView Grid 控件将折叠，而 customersColumnarView Grid 控件将变为可见。

- 5. 在“调试”菜单上，选择“开始调试”。应用将启动并全屏显示 Customers 窗体。数据将使用表格布局显示。

- 6. 调整 Customers 应用窗口的大小以窄视图显示窗体。当窗口宽度低于 660 像素时，显示将切换到列式布局。

- 7. 调整 Customers 应用窗口的大小使其宽于 660 像素（或将其最大化为全屏）。Customers 窗体将恢复为表格布局。

- 8. 返回 Visual Studio 并停止调试。

## 将样式应用于 UI

既然您已解决应用基本布局的机制，下一步是应用一些样式，使 UI 看起来更具吸引力。

UWP 应用中的控件具有多种属性，可用于更改元素的字体、颜色、大小和其他属性等功能。您可以设置这些属性



## 为 Customers 窗体定义样式

individually for each control, but this approach can become cumbersome and repetitive if your app contains lots of controls. Also, the best apps apply a consistent styling across the UI, and it's difficult to maintain consistency if you have to repeatedly set the same properties and values as you add or change controls. The more times you have to do the same thing, the greater the chances are that you will get it wrong at least once!

为每个控件单独定义样式，但如果应用包含大量控件，这种方法可能会变得繁琐且重复。此外，最好的应用会在整个 UI 中应用一致的样式，如果在添加或更改控件时需要反复设置相同的属性和值，则很难保持一致性。你重复做同一件事的次数越多，至少出错一次的可能性就越大！

With UWP apps, you can define reusable styles. You can implement them as app-wide resources by creating a resource dictionary to make them available to all controls in all pages in an app. You can also define local resources that apply to only a single page in the XAML markup for that page.

对于 UWP 应用，你可以定义可重用的样式。你可以通过创建资源字典将它们实现为应用范围的资源，以便在应用的所有页面中对所有控件可用。你还可以定义仅适用于该页面 XAML 标记中单个页面的本地资源。

In the following exercise, you'll define some simple styles for the Customers app and apply these styles to the Controls form.

在以下练习中，你将为 Customers 应用定义一些简单的样式，并将这些样式应用到 Controls 窗体。

- 1. In Solution Explorer, right-click the Customers project, point to Add, and then select New Item.

- 1. 在“解决方案资源管理器”中，右键单击 Customers 项目，指向“添加”，然后选择“新建项”。

- 2. In the left pane of the Add New Item – Customers dialog, select Visual C#. In the middle pane, select Resource Dictionary. In the Name box, type AppStyles.xaml, and then select Add.

- 2. 在“添加新项 – Customers”对话框的左窗格中，选择 Visual C#。在中间窗格中，选择“资源字典”。在“名称”框中，键入 AppStyles.xaml，然后选择“添加”。

![](img/9e8943a8ec32fe260d556824a524bdf0_700_0.png)

The AppStyles.xaml file appears in the Code and Text Editor window. A resource dictionary is an XAML file that contains resources that the app can use. The AppStyles.xaml file looks like this:

AppStyles.xaml 文件将出现在“代码和文本编辑器”窗口中。资源字典是一个 XAML 文件，包含应用可以使用的资源。AppStyles.xaml 文件如下所示：

```
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
</ResourceDictionary>
```

Styles are one example of a resource, but you can also add other items. In fact, the first resource that you will add is not actually a style but an ImageBrush resource that will be used to paint the background of the outermost Grid control on the Customers form.

样式是资源的一个示例，但你也可以添加其他项。事实上，你将添加的第一个资源实际上不是样式，而是一个 ImageBrush 资源，它将用于绘制 Customers 窗体上最外层 Grid 控件的背景。

- 3. In Solution Explorer, right-click the Customers project, point to Add, and then select New Folder. Then change the name of the new folder to Images.

- 3. 在“解决方案资源管理器”中，右键单击 Customers 项目，指向“添加”，然后选择“新建文件夹”。然后将新文件夹的名称更改为 Images。

- 4. Right-click the Images folder, point to Add, and then select Existing Item.

- 4. 右键单击 Images 文件夹，指向“添加”，然后选择“现有项”。

- 5. In the Add Existing Item – Customers dialog, browse to the \\Microsoft Press\\VCSBS\\ Chapter 25\\Resources folder in your Documents folder, select wood.jpg, and then select Add.

- 5. 在“添加现有项 – Customers”对话框中，浏览到“文档”文件夹中的 \\Microsoft Press\\VCSBS\\ Chapter 25\\Resources 文件夹，选择 wood.jpg，然后选择“添加”。

The wood.jpg file is added to the Images folder in the Customers project. This file contains an image of a tasteful wooden background that you’ll use for the Customers form.

wood.jpg 文件已添加到 Customers 项目的 Images 文件夹中。该文件包含一张雅致的木质背景图像，你将使用它作为 Customers 窗体的背景。

- 6. In the Code and Text Editor window displaying the AppStyles.xaml file, add the following XAML markup shown in bold:

- 6. 在显示 AppStyles.xaml 文件的“代码和文本编辑器”窗口中，添加以下以粗体显示的 XAML 标记：

```
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <ImageBrush x:Key="WoodBrush" ImageSource="Images/wood.jpg"/>
</ResourceDictionary>
```

This markup creates an ImageBrush resource called WoodBrush that’s based on the wood.jpg file. You can use this image brush to set the background of a control, and it will display the image in the wood.jpg file.

此标记创建一个名为 WoodBrush 的 ImageBrush 资源，该资源基于 wood.jpg 文件。你可以使用此图像画笔设置控件的背景，它将显示 wood.jpg 文件中的图像。

- 7. Underneath the ImageBrush resource, add the following style shown in bold to the AppStyles.xaml file:

- 7. 在 ImageBrush 资源下方，将以下以粗体显示的样式添加到 AppStyles.xaml 文件中：

```
<ResourceDictionary ...>
    <ImageBrush x:Key="WoodBrush" ImageSource="Images/wood.jpg"/>
    <Style x:Key="PageStyle" TargetType="Page">
        <Setter Property="Background" Value="{StaticResource WoodBrush}"/>
    </Style>
</ResourceDictionary>
```

This markup shows how to define a style. A Style element should have a name (a key that enables it to be referenced elsewhere in the app), and it should specify the type of control that the style can be applied to. You’ll use this style with the Page control.

此标记演示了如何定义样式。Style 元素应有一个名称（一个用于在应用其他位置引用它的键），并且应指定样式可应用到的控件类型。你将使用此样式配合 Page 控件。

The body of a style consists of one or more Setter elements. In this example, the Background property is set to the WoodBrush ImageBrush resource. The syntax is a little curious, though. In a value, you can either reference one of the appropriate system-defined values for the property (such as Red if you want to set the background to a solid red color) or specify a resource that you have defined elsewhere. To reference a resource defined elsewhere, you use the StaticResource keyword and then place the entire expression in curly braces.

样式的主体由一个或多个 Setter 元素组成。在此示例中，Background 属性设置为 WoodBrush ImageBrush 资源。不过，语法有点特别。在值中，你可以引用属性的适当系统定义值之一（例如，如果要将背景设置为纯红色，则为 Red），也可以指定在其他位置定义的资源。要引用在其他位置定义的资源，请使用 StaticResource 关键字，然后将整个表达式放在花括号中。

Before you can use this style, you must update the global resource dictionary for the app in the App.xaml file by adding a reference to the AppStyles.xaml file.

在使用此样式之前，必须通过添加对 AppStyles.xaml 文件的引用来更新 App.xaml 文件中的应用全局资源字典。

- 8. In Solution Explorer, double-click App.xaml to display it in the Code and Text Editor window. The App.xaml file looks like this:

- 8. 在“解决方案资源管理器”中，双击 App.xaml 在“代码和文本编辑器”窗口中显示它。App.xaml 文件如下所示：

```
<Application
    x:Class="Customers.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:Customers">
</Application>
```

Currently, the App.xaml file defines only the app object and brings a few namespaces into scope. The global resource dictionary is empty.

目前，App.xaml 文件仅定义应用对象并将几个命名空间引入作用域。全局资源字典为空。

- 9. Add to the App.xaml file the code shown here in bold:

- 9. 将此处以粗体显示的代码添加到 App.xaml 文件中：

```
<Application
    x:Class="Customers.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:Customers" >

    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="AppStyles.xaml"/>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```

This markup adds the resources defined in the AppStyles.xaml file to the list of resources available in the global resource dictionary. These resources are now available for use throughout the app.

此标记将 AppStyles.xaml 文件中定义的资源添加到全局资源字典中可用资源列表中。这些资源现在可在整个应用中使用。

- 10. Switch to the MainPage.xaml file displaying the UI for the Customers form. In the XAML pane, examine the markup for the Page control:

- 10. 切换到显示 Customers 窗体 UI 的 MainPage.xaml 文件。在 XAML 窗格中，检查 Page 控件的标记：

```
<Page
    x:Class="Customers.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:lc="using:Customers"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
```

- 11. In the XAML markup for this control, replace the Background property with a Style property that references the PageStyle style, as shown in bold in the following code:

- 11. 在此控件的 XAML 标记中，将 Background 属性替换为引用 PageStyle 样式的 Style 属性，如以下代码中以粗体显示：

```
<Page
    x:Class="Customers.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:lc="using:Customers"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    Style="{StaticResource PageStyle}">
```

- 12. On the Build menu, select Rebuild Solution.

- 12. 在“生成”菜单上，选择“重新生成解决方案”。

The background of the Grid control in the Design View window should switch and display a wooden panel, like this:

“设计视图”窗口中 Grid 控件的背景应切换并显示木质面板，如下所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_703_0.png)

> Note Ideally, you should ensure that any background image that you apply to a page or control maintains its aesthetics as the device form factor and orientation change. An image that looks cool on a 30-inch monitor might appear distorted and squashed on a tablet. It might be necessary to provide alternative backgrounds for different views and orientations and use the Visual State Manager to modify the Background property of a control to switch between them as the visual state changes.

> 注意 理想情况下，你应确保应用到页面或控件的任何背景图像在设备外形规格和方向变化时仍能保持其美观。在 30 英寸显示器上看起来很酷的图像，在平板电脑上可能会显得扭曲和压缩。可能需要为不同的视图和方向提供替代背景，并使用可视状态管理器修改控件的 Background 属性，以便在可视状态更改时在这些背景之间切换。

- 13. Return to AppStyles.xaml in the Code and Text Editor window and add the following FontStyle style after the PageStyle style:

- 13. 返回“代码和文本编辑器”窗口中的 AppStyles.xaml，在 PageStyle 样式之后添加以下 FontStyle 样式：

```
<Style x:Key="PageStyle" TargetType="Page">
    ...
</Style>
<Style x:Key="FontStyle" TargetType="TextBlock">
    <Setter Property="FontFamily" Value="Segoe Print"/>
</Style>
```

This style applies to TextBlock elements and changes the font to Segoe Print. This font resembles a handwriting style.

此样式适用于 TextBlock 元素并将字体更改为 Segoe Print。这种字体类似于手写体。

At this stage, it would be possible to reference the FontStyle style in every TextBlock control that required this font, but this approach wouldn't provide any advantage over simply setting the FontFamily directly in the markup for each control. The real power of styles occurs when you combine multiple properties, as you'll see in the next few steps.

此时，可以在每个需要此字体的 TextBlock 控件中引用 FontStyle 样式，但这种方法并不比直接在每个控件的标记中设置 FontFamily 更具优势。样式的真正威力在于组合多个属性，你将在接下来的几个步骤中看到这一点。

- 14. Add the HeaderStyle style shown here in bold to the AppStyles.xaml file:

- 14. 将此处以粗体显示的 HeaderStyle 样式添加到 AppStyles.xaml 文件中：

```
<Style x:Key="FontStyle" TargetType="TextBlock">
    ...
</Style>
<Style x:Key="HeaderStyle" TargetType="TextBlock" BasedOn="{StaticResource FontStyle}">
    <Setter Property="HorizontalAlignment" Value="Center"/>
    <Setter Property="TextWrapping" Value="Wrap"/>
    <Setter Property="VerticalAlignment" Value="Center"/>
    <Setter Property="Foreground" Value="SteelBlue"/>
</Style>
```

This is a composite style that sets the HorizontalAlignment, TextWrapping, VerticalAlignment, and Foreground properties of a TextBlock object. Additionally, the HeaderStyle style references the FontStyle style by using the BasedOn property. The BasedOn property provides a simple form of inheritance for styles.

这是一个组合样式，用于设置 TextBlock 对象的 HorizontalAlignment、TextWrapping、VerticalAlignment 和 Foreground 属性。此外，HeaderStyle 样式通过使用 BasedOn 属性引用 FontStyle 样式。BasedOn 属性为样式提供了一种简单的继承形式。

You'll use this style to format the labels that appear at the top of the customers TabularView and customers ColumnarView controls. However, these headings have different font sizes (the heading for the tabular layout is bigger than that of the columnar layout), so you'll create two more styles that extend the HeaderStyle style.

你将使用此样式来格式化出现在 customers TabularView 和 customers ColumnarView 控件顶部的标签。但是，这些标题的字体大小不同（表格布局的标题比列式布局的标题大），因此你将创建两个扩展 HeaderStyle 样式的其他样式。





15. 将此处以粗体显示的样式添加到 AppStyles.xaml 文件中：

```
<Style x:Key="HeaderStyle" TargetType="TextBlock" BasedOn="{StaticResource FontStyle}">
    ...
</Style>
<Style x:Key="TabularHeaderStyle" TargetType="TextBlock"
    BasedOn="{StaticResource HeaderStyle}">
    <Setter Property="FontSize" Value="40"/>
</Style>
<Style x:Key="ColumnHeaderStyle" TargetType="TextBlock"
    BasedOn="{StaticResource HeaderStyle}">
    <Setter Property="FontSize" Value="30"/>
</Style>
```

请注意，这些样式的字体大小略小于 Grid 控件中标题当前使用的字体大小。这是因为 Segoe Print 字体比默认字体大。

16. 切换回 MainPage.xaml 文件，查找 customersTabularView Grid 控件中 Adventure Works Customers 标签的 TextBlock 控件的 XAML 标记：

```
<TextBlock Grid.Row="0" HorizontalAlignment="Center" TextWrapping="Wrap"
    Text="Adventure Works Customers" VerticalAlignment="Center" FontSize="50"/>
```

17. 将此控件的属性更改为引用 TabularHeaderStyle 样式，如以下代码中以粗体显示：

```
<TextBlock Grid.Row="0" Style="{StaticResource TabularHeaderStyle}"
    Text="Adventure Works Customers"/>
```

Design View 窗口中显示的标题应更改颜色、大小和字体，并应如下所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_705_0.png)

18. 查找 customersColumnViewGrid 控件中 Customers 标签的 TextBlock 控件的 XAML 标记：

```
<TextBlock Grid.Row="0" HorizontalAlignment="Center" TextWrapping="Wrap" Text="Customers" VerticalAlignment="Center" FontSize="30"/>
```

修改此控件的标记以引用 ColumnHeaderStyle 样式，如此处以粗体显示：

```
<TextBlock Grid.Row="0" Style="{StaticResource ColumnHeaderStyle}" Text="Customers"/>
```

请注意，由于 customersColumnView Grid 控件默认处于折叠状态，您不会在 Design View 窗口中看到此更改。但是，您将在本练习稍后运行应用时看到此更改的效果。

19. 返回 Code and Text Editor 窗口中的 AppStyles.xaml 文件。使用以下示例中以粗体显示的其他 Setter 元素修改 HeaderStyle 样式：

```
<Style x:Key="HeaderStyle" TargetType="TextBlock" BasedOn="{StaticResource FontStyle}">
    <Setter Property="HorizontalAlignment" Value="Center"/>
    <Setter Property="TextWrapping" Value="Wrap"/>
    <Setter Property="VerticalAlignment" Value="Center"/>
    <Setter Property="Foreground" Value="SteelBlue"/>
    <Setter Property="RenderTransformOrigin" Value="0.5,0.5"/>
    <Setter Property="RenderTransform">
        <Setter.Value>
            <CompositeTransform Rotation="-5"/>
        </Setter.Value>
    </Setter>
</Style>
```

这些元素使用变换将标题中显示的文本围其中点旋转 5 度。

**注意** 此示例显示了一个简单的变换。使用 RenderTransform 属性，您可以对项目执行各种其他变换，并且可以组合多个变换。例如，您可以在 x 轴和 y 轴上平移（移动）项目、倾斜项目（使其倾斜）以及缩放元素。
您还应注意，RenderTransform 属性的值本身就是另一个属性/值对（属性为 Rotation，值为 -5）。在这种情况下，您使用 `<Setter.Value>` 标记指定值。

### 20. 重新生成解决方案。

21. 切换到 MainPage.xaml 文件。在 Design View 窗口中，标题现在应以倾斜的角度显示。（在应用更新的样式之前，您可能需要先重新生成应用程序）。

![](img/9e8943a8ec32fe260d556824a524bdf0_707_0.png)

22. 在 AppStyles.xaml 文件中，添加以下样式：

```
<Style x:Key="LabelStyle" TargetType="TextBlock" BasedOn="{StaticResource FontStyle}">
    <Setter Property="FontSize" Value="20"/>
    <Setter Property="HorizontalAlignment" Value="Center"/>
    <Setter Property="TextWrapping" Value="Wrap"/>
    <Setter Property="VerticalAlignment" Value="Center"/>
    <Setter Property="Foreground" Value="AntiqueWhite"/>
</Style>
```

您将把此样式应用于为用户输入客户信息所使用的各种 TextBox 和 ComboBox 控件提供标签的 TextBlock 控件。该样式引用与标题相同的字体样式，但将其他属性设置为更适合标签的值。

23. 返回 MainPage.xaml 文件。在 XAML 窗格中，修改 customersTabularView 和 customersColumnarView Grid 控件中每个标签的 TextBlock 控件的标记。删除 HorizontalAlignment、TextWrapping、VerticalAlignment 和 FontSize 属性，并引用 LabelStyle 样式，如此处以粗体显示：

```
<Grid x:Name="customersTabularView" Margin="10,20,10,20" Visibility="Visible">
    <Grid Grid.Row="2">
        ...
        <TextBlock Grid.Row="0" Grid.Column="1" Style="{StaticResource LabelStyle}" Text="ID"/>
        <TextBlock Grid.Row="0" Grid.Column="3" Style="{StaticResource LabelStyle}" Text="Title"/>
        <TextBlock Grid.Row="0" Grid.Column="5" Style="{StaticResource LabelStyle}" Text="First Name"/>
        <TextBlock Grid.Row="0" Grid.Column="7" Style="{StaticResource LabelStyle}" Text="Last Name"/>
        ...
        <TextBlock Grid.Row="3" Grid.Column="1" Style="{StaticResource LabelStyle}" Text="Email"/>
        ...
        <TextBlock Grid.Row="5" Grid.Column="1" Style="{StaticResource LabelStyle}"
Text="Phone"/>
        ...
    </Grid>
</Grid>
<Grid x:Name="customersColumnView" Margin="10,20,10,20" Visibility="Collapsed">
<Grid Grid.Row="1">
...
<TextBlock Grid.Row="0" Grid.Column="0" Style="{StaticResource LabelStyle}"
Text="ID"/>
</TextBlock>
<TextBlock Grid.Row="1" Grid.Column="0" Style="{StaticResource LabelStyle}"
Text="Title"/>
</TextBlock>
<TextBlock Grid.Row="2" Grid.Column="0" Style="{StaticResource LabelStyle}"
Text="First Name"/>
</TextBlock>
<TextBlock Grid.Row="3" Grid.Column="0" Style="{StaticResource LabelStyle}"
Text="Last Name"/>
</TextBlock>
...
<TextBlock Grid.Row="4" Grid.Column="0" Style="{StaticResource LabelStyle}"
Text="Email"/>
</TextBlock>
...
<TextBlock Grid.Row="5" Grid.Column="0" Style="{StaticResource LabelStyle}"
Text="Phone"/>
</Grid>
</Grid>
```

窗体上的标签应更改为 Segoe Print 字体，并以白色显示，字体大小为 30 像素：

![](img/9e8943a8ec32fe260d556824a524bdf0_708_0.png)

- 24. 在“调试”菜单上，选择“开始调试”以生成并运行应用。

Customers 窗体应出现，并以与在 Visual Studio 的 Design View 窗口中显示的相同方式进行样式设置。请注意，如果您在窗体的各个字段中输入任何文本，它们将使用 TextBox 控件的默认字体和样式。

> **注意** 虽然 Segoe Print 字体适合标签和标题，但不建议将其用作数据输入字段的字体，因为某些字符可能难以相互区分。例如，小写字母 l 与数字 1 非常相似，大写字母 O 与数字 0 几乎无法区分。因此，坚持为 TextBox 控件使用默认字体是合理的。

- 25. 调整窗口大小使其更窄，并验证样式已应用于客户窗体网格中的控件。窗体应如下图所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_709_0.png)

> > **注意** 如果您在宽视图中向窗体输入了任何文本，该文本目前不会转移到窄视图。您将在下一章中了解原因并修复它。

### 26. 返回 Visual Studio 并停止调试。

您可以看到，通过使用样式，您可以轻松实现各种非常酷的效果。此外，谨慎使用样式会使您的代码比在单个控件上设置属性时更易于维护。例如，如果您想要切换 Customers 应用中标签和标题使用的字体，只需对 FontStyle 样式进行单一更改即可。

一般来说，您应尽可能使用样式。除了有助于维护之外，使用样式还可以帮助保持窗体的 XAML 标记整洁且不杂乱，窗体的 XAML 只需指定控件和布局，而无需指定控件在窗体上应如何显示。

> > **提示** 您可以使用 Microsoft Blend for Visual Studio 2022 定义可集成到应用中的复杂样式。专业图形艺术家经常使用 Blend 开发自定义样式，并以 XAML 标记的形式将这些样式提供给构建应用的开发人员。开发人员只需向用户界面元素添加相应的 Style 标记以引用相应的样式即可。

## 摘要

在本章中，您学习了如何使用 Grid 控件实现可适应不同设备外形和方向的用户界面。您还学习了如何使用 Visual State Manager 在用户更改显示应用的窗口大小时调整控件的布局。最后，您学习了如何创建自定义样式并将其应用于窗体上的控件。现在您已定义用户界面，下一个挑战是向应用添加功能，使用户能够显示和更新数据，这将是您在最后几章中要做的事情。

- 如果您想继续学习下一章，请保持 Visual Studio 2022 运行并转到第 26 章。

- 如果您现在想退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到保存对话框，请选择“是”并保存项目。





## 快速参考

| To | Do this |
| :--- | :--- |
| 创建新的 UWP 应用 | 使用 Visual Studio 2022 中的 UWP 模板之一，例如“空白应用”模板。 |
| 实现可适应不同设备外形规格和方向的用户界面 | 使用 Grid 控件。将 Grid 控件划分为行和列，并将控件放置在这些行和列中，而不是指定相对于 Grid 边缘的绝对位置。 |
| 实现可适应不同显示宽度的用户界面 | 为每个视图创建不同的布局，以适当的方式显示控件。使用可视状态管理器在可视状态更改时选择要显示的布局。 |
| 创建自定义样式 | 向应用添加资源字典。使用 <Style> 元素在此字典中定义样式，并指定每个样式更改的属性。例如：<Style x:Key="PageStyle" TargetType="Page"> <Setter Property="Background" Value="{StaticResource Woodbrush}" /> </Style> |
| 将自定义样式应用于控件 | 设置控件的 Style 属性并按名称引用该样式。例如：<Grid Style="{StaticResource PageStyle}"/> |

## 在通用 Windows 平台应用中显示和搜索数据

完成本章后，您将能够：

- 解释如何使用模型-视图-视图模型模式来实现通用 Windows 平台应用的逻辑。
- 使用数据绑定在视图中显示和修改数据。
- 创建一个视图模型，视图可通过该模型与模型进行交互。

第 25 章“实现通用 Windows 平台应用的用户界面”演示了如何设计可适应用户运行应用时可能采用的不同设备外形规格、方向和视图的用户界面 (UI)。该章开发的示例应用是一个简单的应用，用于显示和编辑客户详细信息。

在本章中，您将了解如何在 UI 中显示数据，并了解可用于在应用中搜索数据的 Windows 11 功能。在执行这些任务时，您还将了解构建通用 Windows 平台 (UWP) 应用的最佳方式。本章内容涉及面广。特别是，您将了解如何使用数据绑定将 UI 与其显示的数据连接起来，以及如何创建视图模型以将用户界面逻辑与应用的数据模型和业务逻辑分开。

## 实现模型-视图-视图模型模式

结构良好的图形应用将 UI 设计与应用使用的数据以及构成应用功能的业务逻辑分开。这种分离有助于消除各组件之间的依赖关系，从而无需更改业务逻辑或底层数据模型即可实现数据的不同呈现方式。这种方法还为具备相应专业技能的个人设计和实现不同元素铺平了道路。例如，平面设计师可以专注于设计吸引人且直观的 UI，数据库专家可以专注于实现用于存储和访问数据的优化数据结构集，而 C# 开发人员可以将精力投入到实现应用的业务逻辑中。这一共同目标一直是许多开发方法（不仅限于 UWP 应用）的目标，在过去几年中，人们提出了许多技术来帮助以这种方式构建应用。

可以说，最流行的方法是遵循模型-视图-视图模型 (MVVM) 设计模式。在此设计模式中，模型提供应用使用的数据，视图表示数据在 UI 中显示的方式。视图模型包含连接两者的逻辑，将用户输入转换为对模型执行业务操作的命令，并按视图预期的方式格式化来自模型的数据。

以下关系图显示了 MVVM 模式元素之间的简化关系。请注意，应用可能会提供同一数据的多个视图。例如，在 UWP 应用中，您可以实现不同的视图状态，这些状态可以使用不同的屏幕布局来呈现信息。视图模型的一项工作是确保来自同一模型的数据可以由许多不同的视图显示和操作。在 UWP 应用中，视图可以使用数据绑定连接到视图模型呈现的数据。此外，视图可以请求视图模型更新模型中的数据，或通过调用视图模型实现的命令来执行业务任务。

![](img/9e8943a8ec32fe260d556824a524bdf0_713_0.png)

## 使用数据绑定显示数据

在为客户应用实现视图模型之前，了解有关数据绑定的更多信息以及如何将其应用于在 UI 中显示数据会很有帮助。使用数据绑定，您可以将控件的属性链接到对象的属性；然后，如果对象的指定属性值更改，链接到该对象的控件中的属性也会更改。

此外，数据绑定可以是双向的。如果使用数据绑定的控件中的属性值更改，则该修改会传播到控件链接到的对象。以下练习简要介绍了如何使用数据绑定显示数据。它基于第 25 章中的客户应用。

## 使用数据绑定显示客户信息

- 1. 启动 Visual Studio 2022（如果尚未运行）。

- 2. 打开 Customers 解决方案，该解决方案位于“文档”文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 26\\DataBinding 文件夹中。这是第 25 章中开发的客户应用的一个版本，但 UI 布局已稍作修改；控件显示在蓝色背景上，这使它们更加突出。

注意 蓝色背景是通过使用 Rectangle 控件创建的，该控件跨越与显示标题和数据的 TextBlock 和 TextBox 控件相同的行和列。矩形使用 LinearGradientBrush 填充，该画笔逐渐将矩形的颜色从顶部的中等蓝色更改为底部的非常深的蓝色。显示在 customersTabularView Grid 控件中的 Rectangle 控件的 XAML 标记如下。(customersColumnarView Grid 控件的 XAML 标记包含类似的 Rectangle 控件，跨越该布局使用的行和列。)

```xml
<Rectangle Grid.Row="0" Grid.RowSpan="6" Grid.Column="1" Grid.ColumnSpan="7" ...>
    <Rectangle.Fill>
        <LinearGradientBrush EndPoint="0.5,1" StartPoint="0.5,0">
            <GradientStop Color="#FF0E3895"/>
            <GradientStop Color="#FF144145" Offset="0.929"/>
        </LinearGradientBrush>
    </Rectangle.Fill>
</Rectangle>
```

- 3. 在“解决方案资源管理器”中，右键单击 Customers 项目，指向“添加”，然后选择“类”。

- 4. 在“添加新项目 – Customers”对话框中，确保已选中“类”模板。在“名称”框中，键入 Customer.cs。然后选择“添加”。

您将使用此类实现 Customer 数据类型，然后实现数据绑定以在 UI 中显示 Customer 对象的详细信息。

- 5. 在显示 Customer.cs 文件的“代码和文本编辑器”窗口中，将 Customer 类设置为公共，并添加以下以粗体显示的私有字段和公共属性：

```csharp
public class Customer
{
    private int _customerID;
    public int CustomerID
    {
        get => this._customerID;
        set
        { this._customerID = value; }
    }

    private string _title;
    public string Title
    {
        get => this._title;
        set
        {
            this._title = value;
        }
    }

    private string _firstName;
    public string FirstName
    {
        get => this._firstName;
        set
        {
            this._firstName = value;
        }
    }

    private string _lastName;
    public string LastName
    {
        get => this._lastName;
        set
        {
            this._lastName = value;
        }
    }

    private string _emailAddress;
    public string EmailAddress
    {
        get => this._emailAddress;
        set
        {
            this._emailAddress = value;
        }
    }

    private string _phone;
    public string Phone
    {
        get => this._phone;
        set
        {
            this._phone = value;
        }
    }
}
```

您可能会想知道，为什么该类不直接定义自动属性，或者为什么属性设置器未实现为表达式主体成员，因为它们所做的只是将值设置在私有字段中。这两个问题的答案都是，您将在以后的练习中向这些属性添加代码。




- 6. 在“解决方案资源管理器”中，在 Customers 项目中，双击 MainPage.xaml 文件以在“设计视图”窗口中显示应用程序的用户界面。

- 7. 在 XAML 窗格中，找到 id TextBox 控件的标记。按此处所示的粗体修改设置此控件 Text 属性的 XAML 标记：

```
<TextBox Grid.Row="1" Grid.Column="1" x:Name="id" ... Text="{Binding CustomerID}" ... />
```

Text="{Binding Path}" 语法指定，Text 属性的值将在运行时由 Path 表达式的值提供。在此示例中，Path 设置为 CustomerID，因此此控件将显示 CustomerID 表达式所持有的值。但是，您需要提供更多信息，以指示 CustomerID 实际上是 Customer 对象的一个属性。为此，您需要设置控件的 DataContext 属性，稍后将介绍此操作。

- 8. 为窗体上的每个其他文本控件添加以下绑定表达式。对 CustomersTabularView 和 customers ColumnView Grid 控件中的 TextBox 控件应用数据绑定，如以下代码中粗体所示。（ComboBox 控件需要略有不同的处理，您将在本章后面的“将数据绑定与 ComboBox 控件配合使用”部分中处理。）

```
<Grid x:Name="customersTabularView" ...>
...
<TextBox Grid.Row="1" Grid.Column="5" x:Name="firstName" ... Text="{Binding FirstName}" ... />
<TextBox Grid.Row="1" Grid.Column="7" x:Name="lastName" ... Text="{Binding LastName}" ... />
...
<TextBox Grid.Row="3" Grid.Column="3" Grid.ColumnSpan="5" x:Name="email" ... Text="{Binding EmailAddress}" ... />
...
<TextBox Grid.Row="5" Grid.Column="3" Grid.ColumnSpan="3" x:Name="phone" ... Text="{Binding Phone}" ... />
...
<Grid x:Name="customersColumnarView" Margin="10,20,10,20" Visibility="Collapsed">
...
<TextBox Grid.Row="0" Grid.Column="1" x:Name="cid" ... Text="{Binding CustomerID}" ... />
<TextBox Grid.Row="2" Grid.Column="1" x:Name="firstName" ... Text="{Binding FirstName}" ... />
<TextBox Grid.Row="3" Grid.Column="1" x:Name="lastName" ... Text="{Binding LastName}" ... />
...
<TextBox Grid.Row="4" Grid.Column="1" x:Name="cEmail" ... Text="{Binding EmailAddress}" ... />
...
<TextBox Grid.Row="5" Grid.Column="1" x:Name="cPhone" ... Text="{Binding Phone}" ... />
...
</Grid>
```

请注意，同一绑定表达式可以用于多个控件。例如，表达式 {Binding Customer} 被 Id 和 Cid TextBox 控件引用，这会导致两个控件显示相同的数据。

- 9. 在“解决方案资源管理器”中，展开 MainPage.xaml 文件，然后双击 MainPage.xaml.cs 文件以在“代码和文本编辑器”窗口中显示 MainPage.xaml 窗体的代码。

- 10. 将此处所示的粗体语句添加到 MainPage 构造函数中：

```
public MainPage()
{
    this.InitializeComponent();
    Customer customer = new Customer
    {
        CustomerID = 1,
        Title = "Mr.",
        FirstName = "John",
        LastName = "Sharp",
        EmailAddress = "john@contoso.com",
        Phone = "111-1111"
    };
}
```

此代码创建 Customer 类的新实例，并用一些示例数据填充它。

- 11. 在创建新 Customer 对象的代码之后，添加以下此处所示的粗体语句：

```
Customer customer = new Customer
{
    ...
};
this.DataContext = customer;
```

此语句指定 MainPage 窗体上的控件应绑定到的对象。在每个控件中，XAML 标记 Text="{Binding Path}" 将针对此对象进行解析。例如，Id TextBox 和 Cid TextBox 控件均指定 Text="{Binding CustomerID}"，因此它们将显示窗体绑定到的 Customer 对象的 CustomerID 属性中找到的值。

> 注意 在此示例中，您已设置窗体的 DataContext 属性，因此相同的数据绑定会自动应用于窗体上的所有控件。如果需要将特定控件绑定到不同的对象，也可以为单个控件设置 DataContext 属性。

- 12. 在 **“调试”** 菜单上，选择 **“启动调试”** 以生成并运行应用。

验证窗体是否占据全屏并显示客户 John Sharp 的详细信息，如以下图像所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_718_0.png)

- 13. 调整应用窗口大小以显示窄视图。验证它是否显示相同的数据，如图所示：

![](img/9e8943a8ec32fe260d556824a524bdf0_718_1.png)

窄视图中显示的控件与全屏视图中显示的控件绑定到相同的数据。

- 14. 在窄视图中，将电子邮件地址更改为 john@treyresearch.com。

- 15. 扩展应用窗口以切换到宽视图。请注意，此视图中显示的电子邮件地址未更改。

- 16. 返回 Visual Studio 并停止调试。

- 17. 在 Visual Studio 中，在“代码和文本编辑器”窗口中显示 Customer 类的代码，并在 EmailAddress 属性的 set 属性访问器中设置断点。

- 18. 在“调试”菜单上，选择“启动调试”以再次生成并运行应用程序。

- 19. 当调试器第一次到达断点时，按 F5 继续运行应用。

- 20. 当 Customers 应用的 UI 出现时，调整应用程序窗口大小以显示窄视图，并将电子邮件地址更改为 john@treyresearch.com。

- 21. 将应用窗口扩展回宽视图。

调试器不会到达 EmailAddress 属性 set 访问器中的断点。当电子邮件 TextBox 失去焦点时，更新的值不会写回 Customer 对象。

- 22. 返回 Visual Studio 并停止调试。

- 23. 删除 Customer 类中 EmailAddress 属性 set 访问器中的断点。

## 使用数据绑定修改数据

在上一个练习中，您了解了使用数据绑定显示对象中的数据是多么容易。但是，数据绑定默认是单向操作，您对显示数据所做的任何更改都不会复制回数据源。在练习中，您在更改窄视图中显示的电子邮件地址时看到了这一点；当您切换回宽视图时，数据未更改。

您可以通过修改控件 XAML 标记中 Binding 规范的 Mode 参数来实现双向数据绑定。Mode 参数指示数据绑定是单向还是双向。您将在接下来的操作中执行此操作。

- 1. 在“设计视图”窗口中显示 MainPage.xaml 文件，并按以下代码中粗体所示修改每个 TextBox 控件的 XAML 标记：

```
<Grid x:Name="customersTabularView" ...>
    ...
    <TextBox Grid.Row="1" Grid.Column="1" x:Name="id" ...
        Text="{Binding CustomerID, Mode=TwoWay}" .../>
    ...
    <TextBox Grid.Row="1" Grid.Column="5" x:Name="firstName" ...
        Text="{Binding FirstName, Mode=TwoWay}" .../>
    <TextBox Grid.Row="1" Grid.Column="7" x:Name="lastName" ...
        Text="{Binding LastName, Mode=TwoWay}" .../>
    ...
    <TextBox Grid.Row="3" Grid.Column="3" Grid.ColumnSpan="5"
        x:Name="email" ... Text="{Binding EmailAddress, Mode=TwoWay}" .../>
    ...
    <TextBox Grid.Row="5" Grid.Column="3" Grid.ColumnSpan="3"
        x:Name="phone" ... Text="{Binding Phone, Mode=TwoWay}" .../>
</Grid>
<Grid x:Name="customersColumnarView" Margin="10,20,10,20" ...>
    ...
    <TextBox Grid.Row="0" Grid.Column="1" x:Name="cid" ...
        Text="{Binding CustomerID, Mode=TwoWay}" .../>
    ...
    <TextBox Grid.Row="2" Grid.Column="1" x:Name="cfirstName" ...
        Text="{Binding FirstName, Mode=TwoWay}" .../>
    <TextBox Grid.Row="3" Grid.Column="1" x:Name="clastName" ...
        Text="{Binding LastName, Mode=TwoWay}" .../>
    ...
    <TextBox Grid.Row="4" Grid.Column="1" x:Name="cEmail" ...
        Text="{Binding EmailAddress, Mode=TwoWay}" .../>
    ...
    <TextBox Grid.Row="5" Grid.Column="1" x:Name="cPhone" ...
        Text="{Binding Phone, Mode=TwoWay}" .../>
</Grid>
```

Binding 规范的 Mode 参数指示数据绑定是单向（默认）还是双向。将 Mode 设置为 TwoWay 会导致用户所做的任何更改都传回控件绑定到的对象。

- 2. 在“调试”菜单上，选择“启动调试”以再次生成并运行应用。

- 3. 在宽视图下运行应用时，将电子邮件地址更改为 john@treyresearch.com，然后调整窗口大小以在窄视图中显示应用。

尽管已将数据绑定更改为双向模式，但窄视图中显示的电子邮件地址尚未更新；它仍然是 john@contoso.com。

- 4. 返回 Visual Studio 并停止调试。




显然，有些地方出了问题！现在的问题并非数据未被更新，而是视图未显示数据的最新版本。（如果你在 Customer 类的 EmailAddress 属性的 set 访问器中重新设置断点，并在调试器中运行应用，你会发现每当更改电子邮件地址的值并将焦点从 TextBox 控件移开时，调试器都会命中断点）尽管表面上看起来如此，数据绑定过程并非魔法，数据绑定也不知道其绑定的数据何时发生了更改。对象需要通过向 UI 发送 PropertyChanged 事件来告知数据绑定任何修改。此事件是名为 INotifyPropertyChanged 的接口的一部分，所有支持双向数据绑定的对象都应实现此接口。你将在下一个练习中实现此接口。

## 在 Customer 类中实现 INotifyPropertyChanged 接口

- 1. 在 Visual Studio 中，在代码和文本编辑器窗口中显示 Customer.cs 文件。

- 2. 将以下 using 指令添加到文件顶部的列表中：
   
   using System.ComponentModel;
   
   INotifyPropertyChanged 接口在此命名空间中定义。

- 3. 修改 Customer 类的定义，以指定其实现 INotifyPropertyChanged 接口，如下所示：
   
   public class Customer : INotifyPropertyChanged
   {
       ...
   }

- 4. 在 Customer 类末尾的 Phone 属性之后，添加以下代码中所示的 PropertyChanged 事件：
   
   public class Customer : INotifyPropertyChanged
   {
       ...
       private string _phone;
       public string Phone
       {
           get => this._phone;
           set { this._phone = value; }
       }
       public event PropertyChangedEventHandler PropertyChanged;
   }

此事件是 INotifyPropertyChanged 接口定义的唯一项。所有实现此接口的对象都必须提供此事件，并且每当它们想要向外部世界通知属性值更改时，都应引发此事件。

- 5. 将以下 OnPropertyChanged 方法添加到 Customer 类中，位于 PropertyChanged 事件之后：

```
class Customer : INotifyPropertyChanged
{
    ...
    public event PropertyChangedEventHandler PropertyChanged;
    protected virtual void OnPropertyChanged(string propertyName)
    {
        if (PropertyChanged is not null)
        {
            PropertyChanged(this,
                new PropertyChangedEventArgs(propertyName));
        }
    }
}
```

OnPropertyChanged 方法引发 PropertyChanged 事件。传递给 PropertyChanged 事件的 PropertyChangedEventArgs 参数应指定已更改的属性名称。此值作为参数传递给 OnPropertyChanged 方法。

> 注意 你可以使用 null 条件运算符 (?.) 和 Invoke 方法，将 OnPropertyChanged 方法中的代码减少到一条语句，如下所示：
> PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
> 但是，我个人更倾向于可读性胜过简洁代码，因为更好的可读性使维护应用程序变得更加容易。

- 6. 修改 Customer 类中每个属性的 set 访问器，以便在其包含的值被修改时调用 OnPropertyChanged 方法，如下所示：

```
public class Customer : INotifyPropertyChanged
{
    private int _customerID;
    public int CustomerID
    {
        get => this._customerID;
        set
        {
            this._customerID = value;
            this.OnPropertyChanged(nameof(CustomerID));
        }
    }
}
```

```
private string _title;
public string Title
{
    get => this._title;
    set
    {
        this._title = value;
        this.OnPropertyChanged(nameof(Title));
    }
}

private string _firstName;
public string FirstName
{
    get => this._firstName;
    set
    {
        this._firstName = value;
        this.OnPropertyChanged(nameof(FirstName));
    }
}

private string _lastName;
public string LastName
{
    get => this._lastName;
    set
    {
        this._lastName = value;
        this.OnPropertyChanged(nameof(LastName));
    }
}

private string _emailAddress;
public string EmailAddress
{
    get => this._emailAddress;
    set
    {
        this._emailAddress = value;
        this.OnPropertyChanged(nameof(EmailAddress));
    }
}

private string _phone;
public string Phone
{
    get => this._phone;
    set
    {
        this._phone = value;
        this.OnPropertyChanged(nameof(Phone));
    }
}
...
```

## nameof 运算符

Customer 类中演示的 nameof 运算符是 C# 中一个鲜有使用但很有价值的功能，适用于此类代码。它将作为参数传递的变量名称作为字符串返回。如果不使用 nameof 运算符，你将不得不使用硬编码的字符串值。例如：

```
public int CustomerID
{
    get { return this._customerID; }
    set
    {
        this._customerID = value;
        this.OnPropertyChanged("CustomerID");
    }
}
```

虽然使用字符串值需要敲击的键更少，但请考虑如果将来需要更改属性名称会发生什么。使用字符串方法，你还需要修改字符串值。如果不这样做，代码仍然可以编译和运行，但运行时对属性值所做的任何更改都不会收到通知，从而导致难以查找的 bug。使用 nameof 运算符，如果你更改了属性名称但忘记更改 nameof 的参数，代码将无法编译，从而立即提醒你一个应该快速且容易修复的错误。

- 7. 在“调试”菜单上，选择“开始调试”以重新生成并运行应用。

- 8. 当 Customers 窗体出现时，将电子邮件地址更改为 john@treyresearch.com，并将电话号码更改为 222-2222。

- 9. 调整窗口大小以在窄视图中显示应用，并验证电子邮件地址和电话号码是否已更改。

- 10. 将名更改为 James，展开窗口以显示宽视图，并验证名是否已更改。

- 11. 返回 Visual Studio 并停止调试。

## 将数据绑定与 ComboBox 控件配合使用

将数据绑定与 TextBox 或 TextBlock 等控件配合使用相对简单。另一方面，ComboBox 控件需要多加注意。问题在于 ComboBox 控件实际上显示两样东西：

- 用户可从中选择一项的下拉列表中的值列表
- 当前选定项的值

如果你实现数据绑定以在 ComboBox 控件的下拉列表中显示项目列表，则用户选择的值必须是此列表的成员。在 Customers 应用中，你可以通过设置 SelectedValue 属性来配置 title ComboBox 控件中所选值的数据绑定，如下所示：

```
<ComboBox ... x:Name="title" ... SelectedValue="{Binding Title}" ... />
```

但是，请记住下拉列表的值列表是硬编码到 XAML 标记中的，如下所示：

```
<ComboBox ... x:Name="title" ... >
    <ComboBoxItem Content="Mr"/>
    <ComboBoxItem Content="Mrs"/>
    <ComboBoxItem Content="Ms"/>
    <ComboBoxItem Content="Miss"/>
</ComboBox>
```

此标记在控件创建之前不会应用，因此数据绑定指定的值在列表中找不到，因为在构建数据绑定时列表尚不存在。结果是该值不显示。如果你愿意，可以尝试此操作——按刚才所示配置 SelectedValue 属性的绑定并运行应用。title ComboBox 在初次显示时将为空，尽管客户的头衔是 Mr。

解决此问题有多种方法，但最简单的是创建一个包含有效值列表的数据源，然后指定 ComboBox 控件应使用此列表作为其下拉列表的值集。此外，你需要在应用 ComboBox 控件的数据绑定之前执行此操作。

## 为 title ComboBox 控件实现数据绑定

- 1. 在 Visual Studio 中，在代码和文本编辑器窗口中显示 MainPage.xaml.cs 文件。

- 2. 将以下代码添加到 MainPage 构造函数中：

```
public MainPage()
{
    this.InitializeComponent();

    List<string> titles = new List<string>
    {
        "Mr", "Mrs", "Ms", "Miss"
    };
    this.title.ItemsSource = titles;
    this.cTitle.ItemsSource = titles;

    Customer customer = new Customer
    {
        ...
    };
    this.DataContext = customer;
}
```





这段代码创建一个字符串列表，包含客户可以拥有的有效头衔。然后代码将两个标题 ComboBox 控件的 ItemsSource 属性设置为引用此列表。（请记住，每个视图都有一个 ComboBox 控件。）

![](img/9e8943a8ec32fe260d556824a524bdf0_726_0.png)

> 注意 在商业应用中，您最有可能从数据库或其他数据源（而不是像本示例中那样的硬编码列表）检索 ComboBox 控件显示的值列表。

此代码的位置很重要。它必须在设置 MainPage 窗体 DataContext 属性的语句之前运行，因为正是该语句触发窗体上控件的数据绑定。

- 3. 在设计视图窗口中显示 MainPage.xaml 文件。
- 4. 修改标题和 cTitle ComboBox 控件的 XAML 标记，如下所示（粗体部分）：

```
<Grid x:Name="customersTabularView" ...>
    ...
    <ComboBox Grid.Row="1" Grid.Column="3" x:Name="title" ...
        SelectedValue="{Binding Title, Mode=TwoWay}">
    </ComboBox>
    ...
</Grid>
<Grid x:Name="customersColumnarView" ...>
    ...
    <ComboBox Grid.Row="1" Grid.Column="1" x:Name="cTitle" ...
        SelectedValue="{Binding Title, Mode=TwoWay}">
    </ComboBox>
</Grid>
```

请注意，每个控件的 ComboBoxItem 元素列表已被删除，并且 SelectedValue 属性已配置为使用与 Customer 对象中的 Title 字段进行数据绑定。

- 5. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。
- 6. 验证客户头衔的值是否显示正确（应为 Mr）。选择 ComboBox 控件的下拉箭头，并验证其是否包含 Mr、Mrs、Ms 和 Miss 的值。
- 7. 调整窗口大小以在窄视图中显示应用程序，并执行相同的检查。请注意，您可以更改头衔，当切换回宽视图时，将显示新头衔。
- 8. 返回 Visual Studio 并停止调试。

## 创建 ViewModel

您现在已了解如何配置数据绑定以将数据源连接到用户界面中的控件，但您一直使用的数据源非常简单，仅包含单个客户。在现实世界中，数据源可能要复杂得多，包含不同类型对象的集合。

请记住，在 MVVM 术语中，数据源通常由模型提供，UI（视图）仅通过 ViewModel 对象间接与模型通信。这种方法的原理是，模型和显示模型提供的数据的视图应该相互独立；如果修改了用户界面，您不应该更改模型，同样，如果底层模型发生更改，也不应该调整 UI。

ViewModel 在视图和模型之间提供连接，还为应用程序实现业务逻辑。同样，此业务逻辑应与视图和模型相互独立。ViewModel 通过实现命令集合将业务逻辑公开给视图。UI 可以根据用户在应用程序中的导航方式触发这些命令。

在以下练习中，您将通过实现包含 Customer 对象列表的模型以及创建提供命令的 ViewModel 来扩展 Customers 应用程序，用户可以使用这些命令在视图中在客户之间移动。

## 创建用于管理客户信息的 ViewModel

- 1. 打开 Customers 解决方案，它位于您的“文档”文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 26\\ViewModel 文件夹中。此项目包含上一组练习中 Customers 应用程序的完成版本；如果您愿意，可以继续使用自己的项目版本。
- 2. 在“解决方案资源管理器”中，右键单击 Customers 项目，指向“添加”，然后选择“类”。
- 3. 在“添加新项 – Customers”对话框中，在“名称”框中键入 ViewModel.cs，然后选择“添加”。

您将使用此类提供一个包含 Customer 对象集合的基本 ViewModel。用户界面将绑定到此 ViewModel 公开的数据。

- 4. 在显示 ViewModel.cs 文件的“代码和文本编辑器”窗口中，将类标记为 public，并将以下示例中粗体显示的代码添加到 ViewModel 类中：

```
public class ViewModel
{
    private List<Customer> customers;

    public ViewModel()
    {
        this.customers = new List<Customer>()
        new Customer
        {
            CustomerID = 1,
            Title = "Mr.",
            FirstName="John",
            LastName="Sharp",
            EmailAddress="john@contoso.com",
            Phone="111-1111"
        },
        new Customer
        {
            CustomerID = 2,
            Title = "Mrs.",
            FirstName="Diana",
            LastName="Sharp",
            EmailAddress="diana@contoso.com",
            Phone="111-1112"
        },
        new Customer
        {
            CustomerID = 3,
            Title = "Ms.",
            FirstName="Francesca",
            LastName="Sharp",
            EmailAddress="frankie@contoso.com",
            Phone="111-1113"
        }
    }
}
```

ViewModel 类使用 List<Customer> 对象作为其模型，构造函数用一些示例数据填充此列表。严格来说，此数据应保存在单独的 Model 类中，但为了本练习的目的，我们将使用这些示例数据。

- 5. 将以下代码中粗体显示的私有变量 currentCustomer 添加到 ViewModel 类，并在构造函数中将此变量初始化为零：

```
class ViewModel
{
    private List<Customer> customers;
    private int currentCustomer;

    public ViewModel()
    {
        this.currentCustomer = 0;
        this.customers = new List<Customer>
        {
            ...
        }
    }
}
```

ViewModel 类将使用此变量来跟踪视图当前正在显示哪个 Customer 对象。

- 6. 将此处粗体显示的 Current 属性添加到 ViewModel 类中，位于构造函数之后：

```
class ViewModel
{
    ...
    public ViewModel()
    {
        ...
    }

    public Customer Current
    {
        get => this.customers.Count > 0 ? this.customers[currentCustomer] : null;
    }
}
```

Current 属性提供对模型中当前 Customer 对象的访问。如果没有客户，它将返回 null 对象。

> 注意 提供对数据模型的受控访问是良好做法；只有 ViewModel 应该能够修改模型。但是，此限制并不妨碍视图更新 ViewModel 呈现的数据；它只是无法切换模型并使其引用不同的数据源。

- 7. 在“代码和文本编辑器”窗口中打开 MainPage.xaml.cs 文件。
- 8. 在 MainPage 构造函数中，删除创建 Customer 对象的代码，并将其替换为创建 ViewModel 类实例的语句。更改设置 MainPage 对象 DataContext 属性的语句，使其引用新的 ViewModel 对象，如下所示（粗体部分）：

```
public MainPage()
{
    ...
    this.Title.ItemsSource = titles;
    ViewModel = new ViewModel();
    this.DataContext = viewModel;
}
```

- 9. 在设计视图窗口中打开 MainPage.xaml 文件。
- 10. 在 XAML 窗格中，修改 TextBox 和 ComboBox 控件的数据绑定，以通过 ViewModel 呈现的 Current 对象引用属性，如以下代码中粗体所示：

```
<Grid x:Name="customersTabularView" ...>
    <TextBox Grid.Row="1" Grid.Column="1" x:Name="id" ...
        Text="{Binding Current.CustomerID, Mode=TwoWay}" .../>
    <TextBox Grid.Row="1" Grid.Column="5" x:Name="firstName" ...
        Text="{Binding Current.FirstName, Mode=TwoWay}" .../>
    <TextBox Grid.Row="1" Grid.Column="7" x:Name="lastName" ...
        Text="{Binding Current.LastName, Mode=TwoWay}" ... />
    <ComboBox Grid.Row="1" Grid.Column="3" x:Name="title" ...
        SelectedValue="{Binding Current.Title, Mode=TwoWay}" />
    ...
    <TextBox Grid.Row="3" Grid.Column="3" ... x:Name="email" ...
        Text="{Binding Current.EmailAddress, Mode=TwoWay}" ... />
    ...
    <TextBox Grid.Row="5" Grid.Column="3" ... x:Name="phone" ...
        Text="{Binding Current.Phone, Mode=TwoWay}" ... />
</Grid>
```

```
<Grid x:Name="customersColumnarView" Margin="20,10,20,10" ...>
    <TextBox Grid.Row="0" Grid.Column="1" x:Name="cid" ...
        Text="{Binding Current.CustomerID, Mode=TwoWay}" ... />
    <TextBox Grid.Row="2" Grid.Column="1" x:Name="firstName" ...
        Text="{Binding Current.FirstName, Mode=TwoWay}" ... />
    <TextBox Grid.Row="3" Grid.Column="1" x:Name="lastName" ...
        Text="{Binding Current.LastName, Mode=TwoWay}" ... />
    <ComboBox Grid.Row="1" Grid.Column="1" x:Name="title" ...
        SelectedValue="{Binding Current.Title, Mode=TwoWay}" />
    ...
    <TextBox Grid.Row="4" Grid.Column="1" ... x:Name="email" ...
        Text="{Binding Current.EmailAddress, Mode=TwoWay}" ... />
    ...
    <TextBox Grid.Row="5" Grid.Column="1" ... x:Name="phone" ...
        Text="{Binding Current.Phone, Mode=TwoWay}" ... />
</Grid>
```

- 11. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。
- 12. 验证应用程序是否显示 John Sharp（客户列表中的第一个客户）的详细信息。更改客户的详细信息并在视图之间切换，以证明数据绑定仍然正常工作。
- 13. 返回 Visual Studio 并停止调试。

ViewModel 通过 Current 属性提供对客户信息的访问，但目前，它不提供在客户之间导航的方式。您可以实现递增和递减 currentCustomer 变量的方法，以便 Current 属性检索不同的客户，但应以不将视图与 ViewModel 绑定的方式执行此操作。

最常被接受的技术是使用命令模式。在此模式中，ViewModel 以命令形式公开视图可以调用的方法。诀窍是避免在视图的代码中显式按名称引用这些方法。为此，XAML 使您能够以声明方式将命令绑定到 UI 中控件触发的操作，您将在下一节的练习中看到这一点。





## 将命令添加到 ViewModel 中

用于将控件的操作绑定到命令的 XAML 标记要求 ViewModel 公开的命令实现 ICommand 接口。该接口定义以下项目：

- CanExecute 此方法返回一个布尔值，指示命令是否可以运行。使用此方法，ViewModel 可以根据上下文启用或禁用命令。例如，从列表中获取下一个客户的命令只有在存在下一个客户可获取时才能运行；如果没有更多客户，则应禁用该命令。

- Execute 此方法在调用命令时运行。

- CanExecuteChanged 当 ViewModel 的状态发生变化时触发此事件。在这种情况下，以前可以运行的命令现在可能被禁用，反之亦然。例如，如果 UI 调用一个从列表中获取下一个客户的命令，而该客户是最后一个客户，那么后续对 CanExecute 的调用应返回 false。在这种情况下，应触发 CanExecuteChanged 事件以指示命令已被禁用。

在下一个练习中，你将创建一个实现 ICommand 接口的泛型类。

## 实现 Command 类

- 1. 在 Visual Studio 中，右键单击 Customers 项目，指向 Add，然后选择 Class。

- 2. 在 Add New Item – Customers 对话框中，选择 Class 模板。在 Name 框中，键入 Command.cs，然后选择 Add。

- 3. 在显示 Command.cs 文件的代码和文本编辑器窗口中，将以下 using 指令添加到文件顶部的列表中：

```
using System.Windows.Input;
```

ICommand 接口在此命名空间中定义。

- 4. 将 Command 类设为公共，并指定它实现 ICommand 接口，如下所示（粗体）：

```
public class Command : ICommand
{
}
```

- 5. 将以下私有字段添加到 Command 类：

```
public class Command : ICommand
{
    private Action methodToExecute = null;
    private Func<bool> methodToDetectCanExecute = null;
}
```

Action 和 Func 类型在第 20 章“解耦应用程序逻辑和处理事件”中简要描述。Action 类型是一个委托，可用于引用不采用参数且不返回值的方法。Func<T> 类型也是一个委托，可引用不采用参数但返回类型参数 T 指定的类型的值的方法。

在此类中，你将使用 methodToExecute 字段引用 Command 对象在由视图调用时将运行的代码。methodToDetectCanExecute 字段将用于引用检测命令是否可以运行的方法。（可能出于某些原因被禁用，具体取决于应用或数据的状态）

- 6. 向 Command 类添加构造函数。此构造函数应采用两个参数：一个 Action 对象和一个 Func<T> 对象。将这些参数分配给 methodToExecute 和 methodToDetectCanExecute 字段，如下所示（粗体）：

```
public class Command : ICommand
{
    ...
    public Command(Action methodToExecute, Func<bool> methodToDetectCanExecute)
    {
        this.methodToExecute = methodToExecute;
        this.methodToDetectCanExecute = methodToDetectCanExecute;
    }
}
```

ViewModel 将为每个命令创建此类的一个实例。ViewModel 在调用构造函数时将提供运行命令的方法以及检测命令是否应启用的方法。

- 7. 通过使用 methodToExecute 和 methodToDetectCanExecute 字段引用的方法，实现 Command 类的 Execute 和 CanExecute 方法，如下所示：

```
public class Command : ICommand
{
    ...
    public Command(Action methodToExecute,
        Func<bool> methodToDetectCanExecute)
    {
        ...
    }

    public void Execute(object parameter)
    {
        this.methodToExecute();
    }

    public bool CanExecute(object parameter)
    {
        if (this.methodToDetectCanExecute is null)
        {
            return true;
        }
        else
        {
            return this.methodToDetectCanExecute();
        }
    }
}
```

请注意，如果 ViewModel 为构造函数的 methodToDetectCanExecute 参数提供 null 引用，则默认操作是假设命令可以运行，并且 CanExecute 方法返回 true。

- 8. 向 Command 类添加公共 CanExecuteChanged 事件：

```
public class Command : ICommand
{
    ...
    public bool CanExecute(object parameter)
    {
        ...
    }

    public event EventHandler CanExecuteChanged;
}
```

当将命令绑定到控件时，控件会自动订阅此事件。如果 ViewModel 的状态已更新且 CanExecute 方法返回的值发生更改，则应由 Command 对象引发此事件。最简单的策略是使用定时器大约每秒引发一次 CanExecuteChanged 事件。然后，控件可以调用 CanExecute 以确定命令是否仍可执行，并根据结果采取措施启用或禁用自身。

- 9. 将以下 using 指令添加到文件顶部的列表旁：

```
using Windows.UI.Xaml;
```

- 10. 在构造函数之前，将以下字段（粗体）添加到 Command 类：

```
public class Command : ICommand
{
    ...
    private Func<bool> methodToDetectCanExecute = null!;
    private DispatcherTimer canExecuteChangedEventTimer = null!;

    public Command(Action methodToExecute, Func<bool> methodToDetectCanExecute)
    {
        ...
    }
}
```

DispatcherTimer 类在 Windows.UI.Xaml 命名空间中定义，实现了可在指定间隔引发事件的定时器。你将使用 canExecuteChangedEventTimer 字段以一秒间隔触发 CanExecuteChanged 事件。

- 11. 将以下代码中显示的 canExecuteChangedEventTimer_Tick 方法（粗体）添加到 Command 类的末尾：

```
public class Command : ICommand
{
    ...
    public event EventHandler CanExecuteChanged;

    void canExecuteChangedEventTimer_Tick(object sender, object e)
    {
        if (this.CanExecuteChanged is not null)
        {
            this.CanExecuteChanged(this, EventArgs.Empty);
        }
    }
}
```

此方法仅在至少有一个控件绑定到命令时引发 CanExecuteChanged 事件。严格来说，此方法在引发事件前还应检查对象的状态是否已更改。但是，你将定时器间隔设置为较长的周期（按处理术语），以最大限度地减少不检查状态更改所带来的任何低效。

- 12. 在 Command 构造函数中，添加以下语句（粗体）：

```
public class Command : ICommand
{
    ...
    public Command(Action methodToExecute, Func<bool> methodToDetectCanExecute)
    {
        this.methodToExecute = methodToExecute;
        this.methodToDetectCanExecute = methodToDetectCanExecute;

        this.canExecuteChangedEventTimer = new DispatcherTimer();
        this.canExecuteChangedEventTimer.Tick +=
            canExecuteChangedEventTimer_Tick;
        this.canExecuteChangedEventTimer.Interval = new TimeSpan(0, 0, 1);
        this.canExecuteChangedEventTimer.Start();
    }
    ...
}
```

此代码初始化 DispatcherTimer 对象，并在启动定时器运行之前将定时器事件的间隔设置为一秒。

- 13. 在生成菜单上，选择生成解决方案，并确保应用无错误生成。

现在，你可以使用 Command 类向 ViewModel 类添加命令。在下一个练习中，你将定义命令，以使用户能够在视图中在客户之间移动。

## 向 ViewModel 类添加 NextCustomer 和 PreviousCustomer 命令

- 1. 在 Visual Studio 中，在代码和文本编辑器窗口中打开 ViewModel.cs 文件。

- 2. 将以下 using 指令添加到文件顶部，并修改 ViewModel 类的定义以实现 INotifyPropertyChanged 接口：

```
using System.ComponentModel;
namespace Customers
{
    public class ViewModel : INotifyPropertyChanged
    {
        ...
    }
}
```

- 3. 将 PropertyChanged 事件和 OnPropertyChanged 方法添加到 ViewModel 类的末尾。这是你在 Customer 类中包含的相同代码。

```
public class ViewModel : INotifyPropertyChanged
{
    ...
    public event PropertyChangedEventHandler PropertyChanged;
    protected virtual void OnPropertyChanged(string propertyName)
    {
        if (PropertyChanged is not null)
        {
            PropertyChanged(this,
                new PropertyChangedEventArgs(propertyName));
        }
    }
}
```

请记住，视图通过其包含的各种控件的数据绑定表达式中的 Current 属性引用数据。当 ViewModel 类移动到不同的客户时，它必须引发 PropertyChanged 事件以通知视图要显示的数据已更改。

- 4. 在构造函数之后立即将以下字段和属性添加到 ViewModel 类：

```
public class ViewModel : INotifyPropertyChanged
{
    ...
    public ViewModel()
    {
        ...
    }

    private bool _isAtStart;
    public bool IsAtStart
    {
        get => this._isAtStart;
        set
        {
            ...
        }
    }
```





this._isAtStart = value;
            this.OnPropertyChanged(nameof(IsAtStart));
        }
    }

    private bool _isAtEnd;
    public bool IsAtEnd
    {
        get => this._isAtEnd;
        set
        {
            this._isAtEnd = value;
            this.OnPropertyChanged(nameof(IsAtEnd));
        }
    }
    ...

你将使用这两个属性来跟踪 ViewModel 的状态。当 ViewModel 中的 currentCustomer 字段位于 customers 集合的开头时，IsAtStart 属性将设置为 true；当 ViewModel 位于 customers 集合的末尾时，IsAtEnd 属性将设置为 true。

- 5. 修改构造函数以设置 IsAtStart 和 IsAtEnd 属性，如下面粗体所示：

```
public ViewModel()
    {
        this.currentCustomer = 0;
        this.IsAtStart = true;
        this.IsAtEnd = false;
        this.customers = new List<Customer>
        {
            ...
        };
    }
```

- 6. 在 Current 属性之后，将下面粗体所示的 Next 和 Previous 私有方法添加到 ViewModel 类中：

```
public class ViewModel : INotifyPropertyChanged
    {
        ...
        public Customer Current
        {
            ...
        }

        private void Next()
        {
            if (this.customers.Count - 1 > this.currentCustomer)
            {
                this.currentCustomer++;
                this.OnPropertyChanged(nameof(Current));
                this.IsAtStart = false;
                this.IsAtEnd = (this.customers.Count - 1 == this.currentCustomer);
            }
        }
    }
```

private void Previous()
{
    if (this.currentCustomer > 0)
    {
        this.currentCustomer--;
        this.OnPropertyChanged(nameof(Current));
        this.IsAtEnd = false;
        this.IsAtStart = (this.currentCustomer == 0);
    }
    ...
}

> **注意** Count 属性返回集合中的项数，但请记住，集合中的项是从 0 编号到 Count - 1。

这些方法会更新 currentCustomer 变量，使其引用 customers 列表中的下一个（或上一个）客户。请注意，这些方法会维护 IsAtStart 和 IsAtEnd 属性的值，并通过为 Current 属性引发 PropertyChanged 事件来指示当前客户已更改。这些方法是私有的，因为它们不应从 ViewModel 类外部访问。外部类将通过使用命令来运行这些方法，你将在以下步骤中添加这些命令。

- 7. 将 NextCustomer 和 PreviousCustomer 自动属性添加到 ViewModel 类中，如下面粗体所示：

```
public class ViewModel : INotifyPropertyChanged
{
    private List<Customer> customers;
    private int currentCustomer;
    public Command NextCustomer { get; private set; }
    public Command PreviousCustomer { get; private set; }
    ...
}
```

视图将绑定到这些 Command 对象，以便用户可以在客户之间导航。

- 8. 在 ViewModel 构造函数中，将 NextCustomer 和 PreviousCustomer 属性设置为引用新的 Command 对象，如下所示：

```
public ViewModel()
{
    this.currentCustomer = 0;
    this.IsAtStart = true;
    this.IsAtEnd = false;
    this.NextCustomer = new Command(this.Next, () =>
    this.customers.Count > 1 && !this.IsAtEnd);
    this.PreviousCustomer = new Command(this.Previous, () =>
    this.customers.Count > 0 && !this.IsAtStart);
    this.customers = new List<Customer>
    {
    ...
    }; ...
}
```

NextCustomer Command 对象指定在调用 Execute 方法时要执行的操作为 Next 方法。lambda 表达式 () => { return this.customers.Count > 1 && !this.IsAtEnd; } 指定为 CanExecute 方法运行时要调用的函数。

只要 customers 列表包含多于一个客户且 ViewModel 未定位于列表中的最后一个客户，此表达式即返回 true。PreviousCustomer Command 对象遵循相同模式：它调用 Previous 方法从列表中检索上一个客户。CanExecute 方法返回表达式 () => { return this.customers.Count > 0 && !this.IsAtStart; }，只要 customers 列表包含至少一个客户且 ViewModel 未定位于列表中的第一个客户，该表达式即返回 true。

- 9. 在 **生成** 菜单上，选择 **生成解决方案** 并验证应用仍可无错误生成。

现在你已将 NextCustomer 和 PreviousCustomer 命令添加到 ViewModel，可以将这些命令绑定到视图中的按钮。当用户选择某个按钮时，相应的命令将运行。

Microsoft 发布了有关在 UWP 应用视图中添加按钮的指南。一般建议是，调用命令的按钮应放置在命令栏上。UWP 应用提供两个命令栏：一个位于窗体顶部，另一个位于底部。用于在应用或数据中导航的按钮通常放置在顶部命令栏上；你将在下一个练习中采用此方法。

> **注意** 可以在 https://docs.microsoft.com/windows/apps/design/controls/command-bar 上找到 Microsoft 关于实现命令栏的指南。

## 向 Customers 窗体添加 Next 和 Previous 按钮

- 1. 在设计视图窗口中打开 MainPage.xaml 文件。

- 2. 向下滚动到 **XAML** 窗格底部，在最终 `</Grid>` 标记之后但 `</Page>` 闭合标记之前立即添加下面粗体所示的标记：

```
...
</Grid>
<Page.TopAppBar>
<CommandBar>
<AppBarButton x:Name="previousCustomer" Icon="Previous"
Label="Previous" Command="{Binding Path=PreviousCustomer}"/>
<AppBarButton x:Name="nextCustomer" Icon="Next"
Label="Next" Command="{Binding Path=NextCustomer}"/>
</CommandBar>
</Page.TopAppBar>
</Page>
```

在此 XAML 标记片段中，有几点需要注意：

- 默认情况下，命令栏出现在屏幕顶部并显示其包含的按钮的图标。只有当用户选择命令栏右侧出现的更多 (...) 按钮时，才会显示每个按钮的标签。但是，如果你正在设计可能在多个国家或文化中使用的应用程序，则不应为标签提供硬编码值。相反，应将这些标签的文本存储在特定于文化的资源文件中，并在应用程序运行时动态绑定 Label 属性。

- CommandBar 控件只能包含有限的一组控件（实现 ICommandBarElement 接口的控件）。这包括 AppBarButton、AppBarToggleButton 和 AppBarSeparator 控件。这些控件专为在 CommandBar 控件内运行而设计。如果你尝试将按钮之类的控件添加到命令栏，将收到错误消息：指定的值无法分配给集合。

- UWP 应用模板包含多种系统图标（如前面示例代码中所示的 Previous 和 Next），你可以在 AppBarButton 控件上显示这些图标。你还可以定义自己的图标和位图。

- 每个按钮都有一个 Command 属性，这是可以绑定到实现 ICommand 接口的对象的属性。在此应用程序中，你已将按钮绑定到 ViewModel 类中的 PreviousCustomer 和 NextCustomer 命令。当用户在运行时选择其中任何一个按钮时，相应的命令将运行。

- 3. 在调试菜单上，选择启动调试。Customers 窗体应出现并显示 John Sharp 的详细信息。命令栏应显示在窗体顶部，并包含下一步和上一步按钮，如下图右上角突出显示：

![](img/9e8943a8ec32fe260d556824a524bdf0_739_0.png)

请注意，上一步按钮不可用。这是因为 ViewModel 的 IsAtStart 属性为 true，并且上一步按钮引用的 Command 对象的 CanExecute 方法指示该命令无法运行。

- 4. 在命令栏上选择省略号按钮。按钮的标签应出现。这些标签将显示，直到你在命令栏上选择其中一个按钮。

- 5. 在命令栏上，选择 **下一步**。

客户 2（Diana Sharp）的详细信息应出现，并在短延迟（最多一秒）后，上一步按钮应变为可用。IsAtStart 属性不再为 true，因此命令的 CanExecute 方法返回 true。但是，直到命令中的计时器对象过期并触发 CanExecuteChanged 事件时，按钮才会收到此状态更改的通知，这可能需要长达一秒的时间。

> **注意** 如果你需要对命令状态的变化做出更即时的响应，可以安排 Command 类中的计时器更频繁地过期。但是，避免减少太多时间；过于频繁地引发 CanExecuteChanged 事件可能会影响 UI 的性能。

- 6. 在命令栏上，再次选择 **下一步**。

- 7. 客户 3（Francesca Sharp）的详细信息应出现，并在最多一秒的短延迟后，下一步按钮不再可用。这一次，ViewModel 的 IsAtEnd 属性为 true，因此下一步按钮的 Command 对象的 CanExecute 方法返回 false，命令被禁用。

- 8. 调整窗口大小以在窄视图中显示应用，并验证应用继续正常运行。下一步和上一步按钮应在客户列表中向前和向后移动。

- 9. 返回 Visual Studio 并停止调试。

## 摘要

在本章中，你学习了如何使用数据绑定在窗体上显示数据。你了解了如何为窗体设置数据上下文，以及如何通过实现 INotifyPropertyChanged 接口来创建支持数据绑定的数据源。你还学习了如何使用 Model-View-ViewModel 模式创建 UWP 应用，并了解了如何创建 ViewModel，以便视图可以通过命令与数据源进行交互。





## 快速参考

| 要 | 操作 |
| :--- | :--- |
| 将控件的属性绑定到对象的属性 | 在控件的 XAML 标记中使用数据绑定表达式。例如：`<TextBox ... Text="{Binding FirstName}" .../>` |
| 使对象能够在数据值发生变化时通知绑定 | 在定义对象的类中实现 `INotifyPropertyChanged` 接口，并在每次属性值更改时引发 `PropertyChanged` 事件。例如：`class Customer : INotifyPropertyChanged { ... public event PropertyChangedEventHandler PropertyChanged; protected virtual void OnPropertyChanged( string propertyName) { if (PropertyChanged is not null) { PropertyChanged(this, new PropertyChangedEventArgs(propertyName)); } } }` |
| 使使用数据绑定的控件能够更新其绑定属性的值 | 将数据绑定配置为双向。例如：`<TextBox ... Text="{Binding FirstName, Mode=TwoWay}" .../>` |
| 将用户选择 Button 控件时运行的业务逻辑与包含 Button 控件的用户界面分离 | 使用提供通过 `ICommand` 接口实现的命令的 ViewModel，并将 Button 控件绑定到其中一个命令。例如：`<Button x:Name="nextCustomer" ... Command="{Binding Path=NextCustomer}"/>` |

## 从通用 Windows 平台应用访问远程数据库

完成本章后，你将能够：

- 通过创建提供通过实体模型对数据库进行 REST 访问的 Representational State Transfer (REST) Web 服务，从数据库检索数据。
- 从 UWP 应用连接到 REST Web 服务。
- 使用 REST Web 服务从远程数据库获取数据。
- 使用 REST Web 服务在远程数据库中插入、更新和删除数据。

第 26 章“在通用 Windows 平台应用中显示和搜索数据”介绍了如何实现模型-视图-视图模型 (MVVM) 模式。它还解释了如何通过使用 ViewModel 类将应用的业务逻辑与用户界面 (UI) 分离，该 ViewModel 类提供对模型中数据的访问，并实现 UI 可用于调用应用逻辑的命令。第 26 章还说明了如何使用数据绑定显示 ViewModel 呈现的数据，以及 UI 如何更新这些数据。所有这些都构成了一个功能齐全的通用 Windows 平台 (UWP) 应用。在本章中，你将把注意力转向 MVVM 模式的模型方面。特别是，你将看到如何实现一个 UWP 应用可用于检索和更新远程数据库中数据的模型。

## 从数据库检索数据

迄今为止，你使用的数据一直局限于嵌入在应用 ViewModel 中的简单集合。在现实世界中，应用显示和维护的数据更可能存储在关系数据库等数据源中。

UWP 应用无法直接使用 Microsoft 提供的技术访问关系数据库（尽管有一些第三方数据库解决方案可用）。这听起来可能是一项严厉的限制，但存在这种限制有合理的原因。首先，它消除了 UWP 应用可能对外部资源的依赖，使应用成为一个独立项目，可以轻松打包并从 Windows Store 下载，而无需用户在其计算机上安装和配置数据库管理系统。此外，许多 Windows 10 设备资源受限，没有可用的内存或磁盘空间来运行本地数据库管理系统。但是，许多业务应用仍然需要访问数据库。为解决此方案，你可以使用 Web 服务。

Web 服务可以实现各种功能，但一种常见的方案是提供一个接口，应用可以通过该接口连接到远程数据源以检索和更新数据。Web 服务可以位于几乎任何地方——从运行应用的计算机到托管在不同大洲计算机上的 Web 服务器。只要你能连接到 Web 服务，就可以使用它来提供对信息存储库的访问。

Microsoft Visual Studio 提供模板和工具，可让你快速轻松地构建 Web 服务。最简单的策略是基于使用 Entity Framework 生成的实体模型来构建 Web 服务，如下图所示。Entity Framework 是一种强大的技术，可用于连接到关系数据库。它可以减少向应用添加数据访问功能所需的代码量。

![](img/9e8943a8ec32fe260d556824a524bdf0_743_0.png)

> **注意** 本书篇幅有限，无法详细介绍如何使用 Entity Framework，本节中的练习仅引导你完成入门所需的最基本步骤。如果需要更多信息，请参阅 Microsoft 网站上的文章“Entity Framework 6”，网址为 https://docs.microsoft.com/ef/ef6/。

在本章中，你将继续使用前两章中使用的同一个 UWP 应用，名为 Customers，面向一家名为 Adventure Works 的虚构公司。首先，你将设置 AdventureWorks 数据库，其中包含 Adventure Works 客户的详细信息。为使方案更加真实，本章中的练习演示了如何使用 Microsoft Azure SQL Database 在云中创建数据库，以及如何将 Web 服务部署到 Azure。这种架构在许多商业应用中很常见，包括电子商务应用、移动银行服务甚至视频流系统。

> **注意** 本章中的练习要求你拥有 Azure 帐户和订阅。如果你还没有 Azure 帐户，可以在 https://azure.microsoft.com/pricing/free-trial/ 注册免费试用帐户。此外，Azure 要求你拥有一个有效的 Microsoft 帐户，以便关联你的 Azure 帐户。你可以在 https://signup.live.com/ 注册 Microsoft 帐户。

## 创建 Azure SQL Database 服务器并安装 AdventureWorks 示例数据库

1. 使用 Web 浏览器连接到 https://portal.azure.com 的 Azure 门户，并使用 Microsoft 帐户登录。

![](img/9e8943a8ec32fe260d556824a524bdf0_744_0.png)

2. 在门户顶部的工具栏中，选择 **创建资源**。

![](img/9e8943a8ec32fe260d556824a524bdf0_744_1.png)

3. 在“创建资源”页面上的“搜索服务和市场”框中，键入 **SQL 数据库**，并在出现的下拉列表中选择 **SQL 数据库**。

4. 在“SQL 数据库”页面上，选择“创建”。

5. 在“创建 SQL 数据库”页面的“基本信息”选项卡上，执行以下任务：

   - 将“订阅”框保留为你的 Azure 订阅名称。
   - 在“资源组”框下，选择“新建”，并键入 awgroup。
   - 在“数据库名称”框中，键入 AdventureWorks。
   - 在“服务器”框下，选择“新建”。然后，在“新建服务器”窗格中，为你的服务器键入一个唯一名称。使用你的公司名称甚至你自己的名称；我使用了 charstep-bystep2022。（如果你输入的名称已被他人使用，你会收到提示，在这种情况下请输入另一个名称。）为管理员登录输入名称和密码（请记下这些项目；我使用了 JohnSharp，但我不会告诉你我的密码），选择离你最近的位置，然后选择“确定”返回到“SQL 数据库”窗格。
   - 对于“是否使用 SQL 弹性池”，选择“否”。
   - 对于定价层，选择“配置数据库”。在“配置”页面上，在“服务层”下拉列表框中，选择“基本”（这是最便宜的选项），然后选择“应用”。

> **重要** 除“基本”之外不要选择任何定价层，并且除非你希望月底收到可能高昂的账单，否则不要启用 SQL 弹性池。有关 SQL 数据库定价的信息，请参阅 https://azure.microsoft.com/pricing/details/sql-database/。

   - 在“备份存储冗余”下，选择“异地冗余备份存储”（这是默认选项）。





6. 在页面底部，选择“下一步：网络”。

![](img/9e8943a8ec32fe260d556824a524bdf0_746_0.png)

7. 在“创建 SQL 数据库”页面的“网络”选项卡上，接受默认设置并选择“下一步：安全”。

8. 在“创建 SQL 数据库”页面的“安全”选项卡上，接受默认设置并选择“下一步：其他设置”。

9. 在“创建 SQL 数据库”页面的“其他设置”选项卡上，在 **使用现有数据** 下，选择 **示例**。这将创建 AdventureWorksLT 数据库，包含示例客户和其他数据。然后选择 **查看 + 创建**。

10. 在最终的“创建 SQL 数据库”页面上，选择 **创建**。等待数据库服务器创建和数据库部署完成。

11. 部署完成后，选择 **转到资源**。

![](img/9e8943a8ec32fe260d556824a524bdf0_747_0.png)

12. 在 AdventureWorks 数据库页面上，在页面顶部的工具栏中，选择 **设置服务器防火墙**。

![](img/9e8943a8ec32fe260d556824a524bdf0_747_1.png)

13. 在“防火墙设置”页面上，选择 **添加客户端 IP**，并选择 **允许 Azure 服务和资源访问此服务器**。这些设置使你可以从计算机访问数据库，同时允许你创建的 Web 服务连接到数据库。

![](img/9e8943a8ec32fe260d556824a524bdf0_748_0.png)

14. 选择“保存”。验证是否出现消息“已成功更新服务器防火墙规则”，然后选择“确定”。

> 注意：这些步骤很重要。如果没有这些步骤，你将无法从运行在计算机上的应用程序连接到数据库。如果你需要开放对一组计算机的访问，也可以创建跨一系列 IP 地址的防火墙。

示例 AdventureWorks 数据库包含 SalesLT 架构中名为 Customer 的表。此表包含 Customers UWP 应用呈现的数据以及其他几个数据的列。使用 Entity Framework，你可以选择忽略不相关的列，但如果你忽略的任何列不允许空值且没有默认值，则无法创建新客户。在 Customer 表中，此限制适用于 NameStyle、PasswordHash 和 PasswordSalt 列（用于加密用户密码）以及 rowguid 和 ModifiedDate 列（由引用此表的其他 Microsoft 示例应用使用）。为避免复杂情况并使你能够专注于应用本身的功能，在下一个练习中，你将从 Customer 表中删除这些列。

## 从 AdventureWorks 数据库中删除不需要的列

- 1. 在 Azure 门户中，选择左上角的导航菜单，选择“所有资源”，然后选择 AdventureWorks 数据库。

![](img/9e8943a8ec32fe260d556824a524bdf0_749_0.png)

- 2. 在 AdventureWorks SQL Database 窗格上方的工具栏中，选择“连接方式”，然后选择 Visual Studio。

![](img/9e8943a8ec32fe260d556824a524bdf0_749_1.png)

- 3. 在“在 Visual Studio 中打开”页面上，选择“在 Visual Studio 中打开”。

![](img/9e8943a8ec32fe260d556824a524bdf0_750_0.png)

- 4. 如果出现提示，请选择“打开 Microsoft Visual Studio Web 协议处理程序选择器”。

Visual Studio 将启动并提示你连接到数据库。

- 5. 在“连接”对话框中，输入之前指定的管理员密码，然后选择“连接”。

![](img/9e8943a8ec32fe260d556824a524bdf0_751_0.png)

Visual Studio 将连接到数据库，该数据库将出现在 Visual Studio IDE 左侧的 SQL Server 对象资源管理器窗口中。

![](img/9e8943a8ec32fe260d556824a524bdf0_751_1.png)

- 6. 在 SQL Server 对象资源管理器窗格中，展开 AdventureWorks 数据库，展开“表”，展开 SalesLT.Customer，然后展开“列”。

将列出表中的列。必须删除应用程序未使用且不允许空值的列。

- 7. 选择 NameStyle 列，按住 Ctrl 键，然后选择 PasswordHash、PasswordSalt、rowguid 和 ModifiedDate 列。

- 8. 右键单击所选列中的任意一列，然后选择“删除”。

![](img/9e8943a8ec32fe260d556824a524bdf0_752_0.png)

Visual Studio 将分析这些列。在“预览数据库更新”对话框中，它将显示如果删除列可能出现的警告和其他问题列表。

![](img/9e8943a8ec32fe260d556824a524bdf0_753_0.png)

- 9. 在“预览数据库更新”对话框中，选择 **更新数据库**。

- 10. 删除列后，关闭 SQL Server 对象资源管理器窗格，但保持 Visual Studio 2022 打开。

## 创建实体模型

既然你已在云中创建了 AdventureWorks 数据库，现在可以使用 Entity Framework 创建一个实体模型，应用可使用该模型来查询和更新此数据库中的信息。如果你过去使用过数据库，可能熟悉 ADO.NET 等技术，它提供了一组类库，可用于连接到数据库并运行 SQL 命令。ADO.NET 很有用，但需要较好的 SQL 理解，而且如果不小心，它可能会迫使你围绕执行 SQL 命令所需的逻辑来构建代码，而不是专注于应用的业务操作。Entity Framework 提供了一层抽象，可减少应用对 SQL 的依赖。

本质上，Entity Framework 在关系数据库和你的应用之间实现了一个映射层。它生成一个实体模型，该模型由应用可以像使用任何其他集合一样使用的对象集合组成。集合通常对应数据库中的表，表中的每一行对应集合中的一个项。你通过遍历集合中的项来执行查询，通常使用语言集成查询 (LINQ)。在幕后，实体模型将你的查询转换为 SQL SELECT 命令以获取数据。你可以修改集合中的数据，然后可以安排实体模型生成并执行适当的 SQL INSERT、UPDATE 和 DELETE 命令，以在数据库中执行等效操作。简而言之，Entity Framework 是连接到数据库、检索和管理数据的绝佳载体，无需在代码中嵌入 SQL 命令。

在以下练习中，你将创建一个 Web API 项目，用于提供对 AdventureWorks 数据库中 Customer 表的实体模型的访问。

## 创建 AdventureWorks Web API 项目

- 1. 在 Visual Studio 中，打开 **Customers** 解决方案，该解决方案位于 **Documents** 文件夹中的 **\\Microsoft Press\\VCSBS\\Chapter 27\\Web Service** 文件夹中。

此项目包含第 26 章中 Customers 应用的修改版本。ViewModel 实现了其他命令，允许用户导航到客户集合中的第一个或最后一个客户，命令栏包含调用这些命令的“第一个”和“最后一个”按钮。ViewModel 中构造函数创建的示例数据已被删除。

- 2. 在解决方案资源管理器中，右键单击 **Customers** 解决方案（不是 Customers 项目），指向 **添加**，然后选择 **新建项目**。

- 3. 在 **添加新项目** 对话框中，在 **语言** 下拉列表框中选择 **C#**，在 **平台** 下拉列表框中选择 **Windows**，在 **项目类型** 下拉列表框中选择 **Web**，向下滚动并选择 **ASP.NET Core Web API** 模板，然后选择 **下一步**。

> 注意：确保你不意外选择 ASP.NET Core Web 应用模板。

![](img/9e8943a8ec32fe260d556824a524bdf0_754_0.png)

- 4. 在“配置新项目”对话框中，将 **项目名称** 设置为 **AdventureWorksService**。接受默认位置，然后选择 **下一步**。

- 5. 在“其他信息”对话框中，选择 **.NET 6.0** 框架。将其余选项保留为默认值，然后选择 **创建**。

Visual Studio 将创建新项目并将其添加到 Customers 解决方案中。

- 6. 默认 Web API 项目包含此应用程序不需要的示例代码。在解决方案资源管理器中，选择 **WeatherForecast.cs** 文件并将其删除。然后展开 **Controllers** 文件夹，选择 **WeatherForecastController.cs** 文件并将其也删除。

- 7. 在 **生成** 菜单上，选择 **重新生成解决方案**。此过程将确保删除项目中对刚刚删除的项目的任何缓存引用。

如前所述，你无法直接从 UWP 应用访问关系数据库。相反，你已创建一个 Web API 项目（这不是 UWP 应用），它将托管你在应用中创建的实体模型。Web API 模板使你能够构建可在 Azure 上托管的 Web 服务，以便客户端应用程序快速轻松地连接。此 Web 服务将为 Customers UWP 应用提供对实体模型的远程访问。Visual Studio 提供其他向导和工具，可用于快速创建 Web 服务的代码。

## 创建 Customers 实体模型

- 1. 在解决方案资源管理器中，右键单击 **AdventureWorksService** 项目，指向 **添加**，然后选择 **新建文件夹**。将新文件夹命名为 **Models**。

- 2. 在解决方案资源管理器中，右键单击 **Models** 文件夹，指向 **添加**，然后选择 **类**。

- 3. 在“添加新项 – AdventureWorksService”对话框中，在 **名称** 框中键入 **CustomerModel.cs**，然后选择 **添加**。

- 4. 在显示 CustomerModel.cs 文件的代码和文本编辑器窗口中，删除文件顶部的现有 using 指令，并用此处所示的指令替换它们：

```
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
```

- 5. 使用此处所示的 Table 特性对 CustomerModel 类进行注释：

```
[Table("Customer", Schema = "SalesLT")]
public class CustomerModel
{
}
```





在 C# 中，你使用特性将元数据附加到类和其他对象上。Table 特性由 Entity Framework 使用，用于将类与数据库中指定的表和架构关联——在此示例中，即 SalesLT 架构中的 Customer 表。Entity Framework 使用此信息在生成和运行应用程序时生成适当的 SQL SELECT、INSERT、UPDATE 和 DELETE 语句。

> 注意 有关 Entity Framework 使用的特性的详细说明，请阅读 https://docs.microsoft.com/ef/ef6/modeling/code-first/data-annotations 中的“代码优先数据注释”。

- 6. 将以下以粗体显示的自动属性添加到 CustomerModel 类中。Key 特性指定 CustomerID 列是数据库中表的主键。

```
[Table("Customer", Schema = "SalesLT")]
public class CustomerModel
{
    [Key]
    public int CustomerID { get; set; }
    public string Title { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string EmailAddress { get; set; }
    public string Phone { get; set; }
}
```

- 7. 在“解决方案资源管理器”中，右键单击 AdventureWorksService 项目，然后选择“管理 NuGet 包”。

- 8. 在“NuGet 包管理器”窗口中，在“浏览”选项卡的“搜索”框中键入 Microsoft.EntityFrameworkCore。选择 Microsoft.EntityFrameworkCore 包，然后选择“安装”以将包添加到项目中。

> 重要 确保安装的版本为 6.0.0 或更高版本。撰写本文时，Entity Framework 的 .NET 6 版本仅作为预发布包提供。如有必要，选择“包括预发布”复选框，并安装该包的最新预发布版本。

![](img/9e8943a8ec32fe260d556824a524bdf0_757_0.png)

- 9. 在“预览更改”对话框中，选择 **确定** 以确认包安装。在“许可证接受”对话框中，选择 **我接受**。

- 10. 返回“NuGet 包管理器”的“浏览”选项卡，选择 **Microsoft.EntityFrameworkCore.SqlServer** 包，然后选择 **安装** 以将包添加到项目中。

- 11. 在“预览更改”对话框中，选择 **确定** 以确认包安装。在“许可证接受”对话框中，选择 **我接受**。

- 12. 在“解决方案资源管理器”中，右键单击 **Models** 文件夹，指向 **添加**，然后选择 **类**。将类命名为 CustomerContext.cs。

- 13. 在“代码和文本编辑器”窗口中，将 CustomerContext.cs 文件顶部的 using 指令替换为此处所示的指令：

    using Microsoft.EntityFrameworkCore;

- 14. 修改 CustomerContext 类的定义，使其继承自 DbContext 类。

    public class CustomerContext : DbContext
    {
    }

DbContext 类是 Entity Framework 的一部分。此类提供必要的管道和其他代码片段，用于将 C# 类映射到数据库中的表。

- 15. 将以下代码中所示的构造函数和 Customers 自动属性添加到 CustomerContext 类中：

```
public class CustomerContext : DbContext
{
    public CustomerContext(DbContextOptions<CustomerContext> options)
        : base(options)
    {
    }

    public DbSet<CustomerModel> Customers { get; set; }
}
```

构造函数只是在创建 CustomerContext 类的新实例时，调用基 DbContext 类的构造函数以设置所需的基础结构。Customers 属性提供应用程序代码中一组 Customers 对象与数据库中 Customer 表行之间的映射。

> 注意 有关详细信息，请参阅 https://docs.microsoft.com/ef/ef6/modeling/code-first/dbsets 中的“定义 DbSets”。

- 16. 在“解决方案资源管理器”中，选择 AdventureWorks 项目的 Startup.cs 文件，在“代码和文本编辑器”窗口中打开它。

- 17. 将以下 using 指令添加到文件顶部的列表中：

    using Microsoft.EntityFrameworkCore;

- 18. 查找 ConfigureServices 方法。当 Web 服务开始运行时，此方法会运行。你使用此方法来设置 Web 服务运行所需的各种项目，包括创建用于连接到数据库的 DbContext 对象。

- 19. 将以下代码中以粗体显示的语句添加到 ConfigureServices 方法中。此语句创建一个 DbContext 以连接到 AdventureWorks 数据库。连接详细信息将存储在配置文件中，并可使用键 AdventureWorksSDB 访问。

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddDbContext<CustomerContext>(optionsBuilder =>
        optionsBuilder.UseSqlServer(Configuration.GetConnectionString("AdventureWorksSDB")));

    services.AddControllers();
    services.AddSwaggerGen(c =>
    {
        c.SwaggerDoc("v1", new OpenApiInfo { Title = "AdventureWorksService", Version = "v1"
        }});
    });
}
```

> 注意 ConfigureServices 方法设置的 Swagger 生成器会部署一个有用的测试工具，你可以使用它来验证在 Web 服务中实现的操作是否正常工作。你将在以后使用此功能。

- 20. 在“解决方案资源管理器”中，选择 appsettings.json 文件，在“代码和文本编辑器”窗口中打开它。

- 21. 将以下代码中以粗体显示的连接字符串添加到文件中。此字符串包含连接到 AdventureWorks 数据库所需的参数。在此字符串中，将服务器名称 csharpstepbystep2022 替换为在 Azure 中创建数据库时设置的服务器名称。将 JohnSharp 替换为你的用户名，将 YourPassword 替换为你的密码。

```json
{
    "ConnectionStrings": {
        "AdventureWorksDB": "Server=tcp:csharpstepbystep2022.database.windows.net,1433;Initial Catalog=AdventureWorks;Persist Security Info=False;User ID=JohnSharp;Password=YourPassword; MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;"
    },
    "Logging": {
        "LogLevel": {
            "Default": "Information",
            "Microsoft": "Warning",
            "Microsoft.Hosting.Lifetime": "Information"
        }
    },
    "AllowedHosts": "*"
}
```

> 注意 在实际环境中，你绝不应该以这种方式保存密码。相反，你应该通过以加密格式存储密码来保护密码。

- 22. 在“生成”菜单上，选择“重新生成解决方案”。解决方案应能够无错误地生成。

## 创建和使用 REST Web 服务

你已创建可用于检索和维护客户信息的实体模型。下一步是实现 Web 服务，以便 UWP 应用可以访问实体模型。

使用 Visual Studio 2022，你可以在基于 Entity Framework 生成的实体模型的 ASP.NET Core Web API 项目中创建 Web 服务。Web 服务使用实体模型从数据库检索数据并更新数据库。

Web 服务使用一个或多个控制器将操作公开到 Internet。控制器与 Web 服务中的地址相关联，你通过此地址访问资源。ASP.NET Core Web API 项目创建实现 REST 模型的 Web 服务控制器。REST 使用导航方案通过网络表示业务对象和服务，并使用 HTTP 协议传输访问这些对象和服务的请求。

访问资源的客户端应用以 URL 形式提交请求，Web 服务对其进行解析和处理。例如，Adventure Works 可能会发布客户信息，使用类似于以下方案的方案将每个客户的详细信息作为单个资源公开：

```
http://Adventure-Works.com/DataService/Customers/1
```

访问此 URL 会导致 Web 服务检索客户 1 的数据。此数据可以以多种格式返回，但为了可移植性，最常见的格式包括 XML 和 JavaScript 对象表示法 (JSON)。通过发出上述请求的 REST Web 服务请求生成的典型 JSON 响应如下：

```
{
    "CustomerID":1,
    "Title":"Mr",
    "FirstName":"Orlando",
    "LastName":"Gee",
    "EmailAddress":"orlando@Adventure-works.com",
    "Phone":"245-555-0173"
}
```

REST 模型依赖于访问数据的应用，在访问数据的请求中发送相应的 HTTP 动词。例如，之前所示的简单请求应向 Web 服务发送 HTTP GET 请求。HTTP 还支持其他动词，例如 POST、PUT 和 DELETE，你可以分别使用它们来创建、修改和删除资源。编写生成相应 HTTP 请求并解析 REST Web 服务返回的响应的代码听起来相当复杂。幸运的是，ASP.NET Core Web API 提供了可以为你处理大部分复杂性的库。

在以下练习中，你将实现 AdventureWorks 实体模型的 REST Web 服务操作。此 Web 服务将使客户端应用能够查询和维护客户信息。





- 1. 在 Visual Studio 中，在 AdventureWorksService 项目中，右键单击 **控制器** 文件夹，指向 **添加**，然后选择 **控制器**。

![](img/9e8943a8ec32fe260d556824a524bdf0_761_0.png)

- 2. 在“添加新的脚手架项”对话框中，在左侧窗格中选择 API。在中间窗格中，选择使用 Entity Framework 模板的带操作的 API 控制器。然后选择添加。

![](img/9e8943a8ec32fe260d556824a524bdf0_762_0.png)

- 3. 在“添加 API 控制器”对话框中，在“模型类”下拉列表中，选择 CustomerModel (AdventureWorksService.Models)。在“数据上下文类”下拉列表中，选择 CustomerContext (AdventureWorksService.Models)。将控制器名称更改为 CustomersController，然后选择添加。

![](img/9e8943a8ec32fe260d556824a524bdf0_762_1.png)

使用 ASP.NET Web API 模板创建的 Web 服务中，所有传入的 Web 请求均由一个或多个控制器类处理，每个控制器类公开的方法映射到该控制器公开的每个资源的不同类型的 REST 请求。由脚手架向导生成的 CustomersController 类如下：

```
[Route("api/[Controller]")]
[ApiController]
public class CustomersController : ControllerBase
{
    private readonly CustomerContext _context;

    public CustomersController(CustomerContext context)
    {
        _context = context;
    }

    // GET: api/Customers
    [HttpGet]
    public async Task<ActionResult<IEnumerable<CustomerModel>>> GetCustomers()
    {
        return await _context.Customers.ToListAsync();
    }

    // GET: api/Customers/5
    [HttpGet("{id}")]
    public async Task<ActionResult<CustomerModel>> GetCustomer(int id)
    {
        var customerModel = await _context.Customers.FindAsync(id);
        if (customerModel == null)
        {
            return NotFound();
        }

        return customerModel;
    }

    // PUT: api/Customers/5
    // To protect from overposting attacks, see https://go.microsoft.com/fwlink/?linkid=2123754
    [HttpPut("{id}")]
    public async Task<IActionResult> PutCustomer(int id,
        CustomerModel customerModel)
    {
        if (id != customerModel.CustomerID)
        {
            return BadRequest();
        }

        _context.Entry(customerModel).State = EntityState.Modified;

        try
        {
            await _context.SaveChangesAsync();
        }
        catch (DbUpdateConcurrencyException)
        {
            if (!CustomerExists(id))
            {
                return NotFound();
            }
            else
            {
                throw;
            }
        }
        return NoContent();
    }

    // POST: api/Customers
    // To protect from overposting attacks, see https://go.microsoft.com/fwlink/?linkid=2123754
    [HttpPost]
    public async Task<ActionResult<CustomerModel>> PostCustomer(
        CustomerModel customerModel)
    {
        _context.Customers.Add(customerModel);
        await _context.SaveChangesAsync();

        return CreatedAtAction("GetCustomerModel",
            new { id = customerModel.CustomerID }, customerModel);
    }

    // DELETE: api/Customers/5
    [HttpDelete("{id}")]
    public async Task<ActionResult> DeleteCustomer(int id)
    {
        var customerModel = await _context.Customers.FindAsync(id);
        if (customerModel == null)
        {
            return NotFound();
        }

        _context.Customers.Remove(customerModel);
        await _context.SaveChangesAsync();

        return NoContent();
    }

    private bool CustomerExists(int id)
    {
        return _context.Customers.Any(e => e.CustomerID == id);
    }
}
```

GetCustomers 方法处理检索所有客户的请求。它通过简单返回之前创建的 Entity Framework 数据模型中的整个 Customers 集合 (DbSet) 来满足这些请求。在幕后，Entity Framework 从数据库中获取所有客户，并使用此信息填充 Customers 集合。如果应用向此 Web 服务的 api/Customers URL 发送 HTTP GET 请求，则会调用此方法。

GetCustomer 方法（不要与 GetCustomers 混淆）接受一个整数参数。该参数指定特定客户的 CustomerID，该方法在返回之前使用 Entity Framework 查找此客户的详细信息。当应用向 api/Customers/n URL 发送 HTTP GET 请求时，将运行 GetCustomer，其中 n 是要检索的客户的 ID。

当应用向 Web 服务发送 HTTP PUT 请求时，将运行 PutCustomer 方法。请求指定客户 ID 和客户的详细信息，此方法中的代码使用 Entity Framework 使用详细信息更新指定的客户。

PostCustomer 方法响应 HTTP POST 请求，并将客户的详细信息作为其参数。此方法将带有这些详细信息的新客户添加到数据库中（前面的代码示例中未显示详细信息）。

最后，DeleteCustomer 方法处理 HTTP DELETE 请求并删除具有指定客户 ID 的客户。

请注意，所有这些方法都是异步的。通过 Internet 连接到 Web 服务并从数据库获取数据可能需要几秒钟，在处理期间您不希望占用 Web 服务中的线程。

> 注意 Web API 模板生成的代码乐观地假设它始终能够连接到数据库。然而，在分布式系统中，数据库和 Web 服务位于不同的服务器上，情况可能并非总是如此。网络容易出现瞬态错误和超时；连接尝试可能会因为临时故障而失败，但如果稍后重试，可能会成功。将临时故障作为错误报告给客户端会让用户感到沮丧。如果可能，只要重试次数不过多，最好静默重试失败的操作。（如果数据库确实不可用，您不希望 Web 服务冻结。）有关此策略的详细信息，请参阅“云服务基础知识 数据访问层：瞬态故障处理”，网址为 http://social.technet.microsoft.com/wiki/contents/articles/18665.cloud-service-fundamentals-data-access-layer-transient-fault-handling.aspx。

ASP.NET Web API 模板会自动生成代码，将请求定向到控制器类中的相应方法。如果需要管理其他资源（例如产品或订单），可以添加更多控制器类。

您还可以使用与 CustomersController 类所示相同的模式手动创建控制器类——您不必使用 Entity Framework 从数据库中获取和存储数据。ASP.NET Core Web API 模板在 ValuesController.cs 文件中包含一个示例控制器，您可以复制它并用自己的代码进行扩展。

- 4. 在解决方案资源管理器中，右键单击 **AdventureWorksService** 项目，指向 **调试**，然后选择 **启动新实例**。

此操作将启动 IISExpress Web 服务器，该服务器托管 Web 服务。

- 5. 如果出现“信任 ASP.NET Core SSL 证书”消息框，请选择 **是**，并允许 Visual Studio 安装证书。IISExpress 使用此证书来支持 SSL 连接的本地测试。

调试控制台窗口将打开，显示诊断信息。Web 浏览器也应打开并显示类似于以下图像的页面。这是 Swagger 测试页。它显示 Web 服务提供的操作，并使您能够对其进行测试。

![](img/9e8943a8ec32fe260d556824a524bdf0_766_0.png)

- 6. 选择 /api/Customers 操作的 GET 按钮。（请记住，此操作检索每个客户的详细信息）选择“试用”，然后选择“执行”以查看结果。该操作应返回包含客户信息的 JSON 数组的响应正文。您可以滚动查看结果。

![](img/9e8943a8ec32fe260d556824a524bdf0_767_0.png)

- 7. 在 Swagger 页面上，向下滚动到 /api/Customers/{id} 操作的 **GET** 按钮。此操作返回单个客户的详细信息。选择 **GET**，然后选择 **试用**。在 **参数** 部分，指定 **id** 为 **55**，然后选择 **执行**。应显示 Eric Lang 的详细信息。

![](img/9e8943a8ec32fe260d556824a524bdf0_768_0.png)





- 8. POST、PUT 和 DELETE 按钮允许你针对 Web 服务测试插入、更新和删除操作。随意尝试这些按钮。

- 9. 完成后，关闭 Web 浏览器，关闭“调试控制台”窗口，然后返回到 Visual Studio。

即便如此，虽然 Web API 功能完全正常，但它并不是最具可扩展性的服务。例如，如果你的数据库包含数千个客户，你真的希望 GET 操作检索所有客户吗？这可能需要时间并消耗大量资源。在这种情况下，大多数现代应用程序会每次分块检索数据，每块大约 100 行。用户仍然可以根据需要获取和浏览每一行，但如果他们真的只对前几十行感兴趣，那么检索每个客户就是一种浪费。

此外，Web API 允许用户使用客户 ID 搜索客户，但在许多情况下，按其他属性（例如姓名甚至电子邮件地址）检索客户会更有用。在接下来的练习中，你将修改 Web API 以满足这些要求。

## 检索客户数据块

- 1. 在 CustomersController.cs 文件中，查找 GetCustomers 方法。

- 2. 将此方法的签名更改为接受两个参数：偏移量和计数。该方法将从数据库中偏移量行开始检索 count 个客户。

```
[HttpGet]
public async Task<ActionResult<IEnumerable<CustomerModel>>> GetCustomers(
    int offset, int count)
{
    ...
}
```

- 3. 如下所示，修改方法体中的代码（加粗部分）：

```
[HttpGet]
public async Task<ActionResult<IEnumerable<CustomerModel>>> GetCustomers(
    int offset, int count)
{
    if (offset < 0 || count < 0)
    {
        return BadRequest();
    }

    return await context.Customers.
        OrderBy(r => r.CustomerID).
        Skip(offset).
        Take(count).ToListAsync();
}
```

这段代码会快速检查偏移量和计数值是否为负数。如果参数有效，该方法将使用 Entity Framework 检索数据。Skip 方法会跳过指定的行数，而 Take 方法会获取所需的行。关系型数据库（例如 SQL Server）中行的存储顺序不一定有保障，因此从位置 offset 开始检索 count 行可能会返回一组随机的客户。为解决此问题，OrderBy 方法会先确保数据按 CustomerID 排序。

## 实现增强搜索

- 1. 在 CustomersController 类中创建另一个名为 FindCustomers 的方法。该方法应返回客户列表，并接受一组定义搜索条件的参数。该方法将返回匹配这些条件的所有客户。搜索条件的默认值为 %。此字符是 SQL 通配符字符。如果用户省略任何参数，则将其视为匹配任何值。

```
// GET: api/Customers/find
[HttpGet("find")]
public async Task<ActionResult<IEnumerable<CustomerModel>>> FindCustomers(
    string title = "%", string firstName = "%", string lastName = "%",
    string email = "%", string phone = "%")
{
```

请注意，该函数具有相对 URL 为 "find" 的 HttpGet 特性。用户通过在 Web 服务中使用 api/Customers/find 地址来调用此函数。

- 2. 将以下加粗代码添加到 FindCustomers 方法的方法体中：

```
public async Task<ActionResult<IEnumerable<CustomerModel>>> FindCustomers(
    string title = "%", string firstName = "%", string lastName = "%",
    string email = "%", string phone = "%")
{
    var query = from c in context.Customers
                where EF.Functions.Like(c.Title, title) &&
                EF.Functions.Like(c.FirstName, firstName) &&
                EF.Functions.Like(c.LastName, lastName) &&
                EF.Functions.Like(c.EmailAddress, email) &&
                EF.Functions.Like(c.Phone, phone)
                select c;
    return await query.ToListAsync();
}
```

这段代码运行一个 LINQ 查询，该查询使用 Entity Framework 库提供的静态 Like 函数来查找与作为参数传递的条件匹配的所有行。Like 函数是 Entity Framework 库中静态 EF 类的一部分。

- 3. 在“生成”菜单上，选择“重新生成解决方案”。验证 Web 服务在没有任何错误或警告的情况下重新生成。

- 4. 在“解决方案资源管理器”中，右键单击 AdventureWorksService 项目，指向“调试”，然后选择“启动新实例”。

- 5. 当 Swagger 页面出现时，选择 /api/Customers 操作的 GET 按钮，然后选择“试用”。

- 6. 将 offset 参数设置为 10，将 count 参数设置为 5。然后选择 **执行**。该操作应返回五个客户。

- 7. 向下滚动 Swagger 页面，为 /api/Customers/find 操作选择 **GET**，然后选择 **试用**。

- 8. 在 firstName 字段中键入 **O%**，在 lastName 字段中键入 **%a%**，将其他字段保留在默认值 (%)，然后选择 **执行**。此搜索应返回所有名字以 O 开头且姓氏中某处包含 **a** 的客户。该查询应返回三个客户，其 ID 为 348、452 和 29511。

- 9. 尝试更多你自己的搜索。完成后，关闭 Web 浏览器，关闭“调试控制台”窗口，然后返回到 Visual Studio。

Web API 目前正在你的计算机上使用 IISExpress 运行。要使其可供其他用户使用，你应该将其部署到 Azure。你可以使用 Visual Studio 2022 中提供的发布向导来执行此操作，如下一个练习中所述。

## 将 Web 服务部署到云端

- 1. 在“解决方案资源管理器”中，右键单击 **AdventureWorksService** 项目，然后选择 **发布**。

- 2. 在发布向导的“目标”页面上，选择 **Azure**，然后选择 **下一步**。

![](img/9e8943a8ec32fe260d556824a524bdf0_771_0.png)

- 3. 在“特定目标”页面上，选择 **Azure 应用服务 (Windows)**。然后选择 **下一步**。

![](img/9e8943a8ec32fe260d556824a524bdf0_772_0.png)

- 4. 在“应用服务”页面上，如果提示，请登录到你的 Azure 帐户。然后选择你的 Azure 订阅。在 **“应用服务实例”** 框上方，选择加号图标 (+) 以创建新的 Azure 应用服务。

![](img/9e8943a8ec32fe260d556824a524bdf0_772_1.png)

- 5. 在“应用服务 (Windows)”对话框中，接受默认应用名称，选择你的订阅，并将资源组设置为 **awgroup**（你之前已使用 Azure 门户创建此资源组）。然后接受默认托管计划名称，并选择 **创建**。

![](img/9e8943a8ec32fe260d556824a524bdf0_773_0.png)

应用服务为你的 Web 服务提供托管环境。在幕后，Microsoft 将你的 API 应用托管在 Web 服务器上。

- 6. 返回发布向导，验证 **“应用服务实例”** 框是否列出了你的新应用服务实例，然后选择 **下一步**。

![](img/9e8943a8ec32fe260d556824a524bdf0_774_0.png)

- 7. 在“API 管理”页面上，选择“跳过此步骤”，然后选择“完成”。

![](img/9e8943a8ec32fe260d556824a524bdf0_774_1.png)

- 8. 等待向导完成。然后，在 Visual Studio 的“发布”页面上，选择 **发布**。

![](img/9e8943a8ec32fe260d556824a524bdf0_775_0.png)

Web 服务部署完成后，你的 Web 浏览器将启动，并且很可能会显示类似于下图所示的错误页面。此错误的原因是 Web 服务的默认地址上没有可用资源；你通过 api/Customers URI 访问所有数据。

![](img/9e8943a8ec32fe260d556824a524bdf0_775_1.png)

- 9. 在 Web 浏览器的地址栏中，追加文本 /api/Customers/5，然后按 Enter。这会向 Web 服务发送 GET 请求，以检索客户 ID 为 5 的客户数据。结果将显示为 JSON 字符串：

![](img/9e8943a8ec32fe260d556824a524bdf0_776_0.png)

- 10. 在地址栏中，将 URI 更改为 /api/Customers/?offset=20&count=15 并按 Enter。此 URI 会向接受 offset 和 count 参数的方法发送 GET 请求。结果应为 15 行数据，从数据库中找到的第 20 个客户开始（该客户的实际客户 ID 为 29）。

![](img/9e8943a8ec32fe260d556824a524bdf0_776_1.png)

- 11. 关闭 Web 浏览器并返回到 Visual Studio。





## 将 UWP 应用程序更新为使用 Web 服务

此旅程的下一阶段是从 Customers UWP 应用连接到 Web 服务，然后使用 Web 服务获取一些数据。在执行此操作之前，你将更新 Customers 项目中的 UI。向 Web 服务发送请求可能是一项长时间运行的操作，你需要确保用户在发生此情况时知道有事情正在进行。此外，通过网络发送请求本质上是容易出错的操作；网络会定期失败和超时，还可能发生其他错误。因此，你还将为 UI 添加向用户显示错误消息的功能。

### 为启用 UI 支持长时间运行的操作和错误报告

- 1. 在“解决方案资源管理器”中，展开 Customers 项目，并在“代码和文本编辑器”窗口中打开 ViewModel.cs 文件。

- 2. 将以下字段和属性添加到 ViewModel 类中，位于构造函数之后：

```
private bool _isBusy;
public bool IsBusy
{
    get => this._isBusy;
    set
    {
        this._isBusy = value;
        this.OnPropertyChanged(nameof(IsBusy));
    }
}

private string _lastError = null;
public string LastError
{
    get => this._lastError;
    private set
    {
        this._lastError = value;
        this.OnPropertyChanged(nameof(LastError));
    }
}
```

- 3. 将下一行所示的粗体属性添加到 ViewModel 类的开头。（未加粗的字段应已存在）。应用将使用这些属性指示当前由 UI 显示的哪条记录。

```
private List<Customer> customers;
public int CustomerListCount { get => customers is null ? 0 : customers.Count; }
private int currentCustomer;
public int CurrentCustomerIndex { get => currentCustomer + 1; }
```

- 4. 更新 Next、Previous、First 和 Last 方法的代码，以指示当用户在客户之间导航时当前记录已更改，如下文加粗所示：

```
private void Next()
{
    if (this.customers.Count - 1 > this.currentCustomer)
    {
        this.currentCustomer++;
        this.OnPropertyChanged(nameof(Current));
        this.OnPropertyChanged(nameof(CurrentCustomerIndex));
        ...
    }
}
```

```
private void Previous()
{
    if (this.currentCustomer > 0)
    {
        this.currentCustomer--;
        this.OnPropertyChanged(nameof(Current));
        this.OnPropertyChanged(nameof(CurrentCustomerIndex));
        ...
    }
}
```

```
private void First()
{
    this.currentCustomer = 0;
    this.OnPropertyChanged(nameof(Current));
    this.OnPropertyChanged(nameof(CurrentCustomerIndex));
    ...
}
```

```
private void Last()
{
    this.currentCustomer = this.customers.Count - 1;
    this.OnPropertyChanged(nameof(Current));
    this.OnPropertyChanged(nameof(CurrentCustomerIndex));
    ...
}
```

- 5. 在“设计视图”窗口中打开 MainPage.xaml 文件。

- 6. 在顶级 Grid 控件旁边添加所示的 ProgressRing 控件：

```
<Page
    ...
    Style="{StaticResource PageStyle}">
<Grid
    <ProgressRing HorizontalAlignment="Center" VerticalAlignment="Center"
    Foreground="AntiqueWhite" Height="100" Width="100"
    IsActive="{Binding IsBusy}" Canvas.ZIndex="1"/>
    <Grid x:Name="customersTabularView" Margin="10,20,10,20" Visibility="Visible">
    ...
```

ProgressRing 控件显示应用程序忙时你可能见过的活动旋转环。此控件向用户指示存在活动——换句话说，应用程序未冻结。仅当 ViewModel 的 IsBusy 属性为 true 时，该控件才处于活动状态。将 Canvas.ZIndex 属性设置为 1 可确保进度环在活动时出现在页面上所有其他控件前面。

- 7. 在 customersTabularView Grid 控件末尾旁边添加所示的 TextBlock 控件，位于显示客户电话号码的控件之后。此控件将显示 ViewModel 的 LastError 属性中保存的消息。

```
...
<Grid x:Name="customersTabularView" Margin="40,54,0,0" Visibility="Visible">
    ...
    <Grid Grid.Row="2">
        <TextBlock Grid.Row="5" Grid.Column="3" Grid.ColumnSpan="3" x:Name="phone" .../>
        <TextBlock Grid.Row="6" Grid.Column="3" Grid.ColumnSpan="7"
            Style="{StaticResource ErrorMessageStyle}" Text="{Binding LastError}"/>
    </Grid>
</Grid>
...
```

- 8. 找到 customersColumnarView Grid 控件。按如下方式向嵌套在 customersColumnarView Grid 控件内部的 Grid 控件添加第六个 RowDefinition 控件：

```
...
<Grid x:Name="customersColumnarView" Margin="10,20,10,20" Visibility="Collapsed">
    ...
    <Grid Grid.Row="1">
        ...
        <Grid.RowDefinitions>
            <RowDefinition/>
            <RowDefinition/>
            <RowDefinition/>
            <RowDefinition/>
            <RowDefinition/>
            <RowDefinition/>
        </Grid.RowDefinitions>
    </Grid>
...
```

- 9. 在嵌套 Grid 控件的末尾，添加一个 TextBlock 控件，用于显示 ViewModel 类 LastError 属性中的消息：

```
...
<TextBox Grid.Row="5" Grid.Column="1" x:Name="cPhone" .../>
<TextBlock Grid.Row="6" Grid.Column="0" Grid.ColumnSpan="2"
    Style="{StaticResource ErrorMessageStyle}" Text="{Binding LastError}"/>
</Grid>
```

- 10. 在“解决方案资源管理器”中，打开 AppStyles.xaml 文件。

- 11. 将以下样式添加到资源字典的末尾。错误消息 TextBlock 控件使用此样式：

```
<Style x:Key="ErrorMessageStyle" TargetType="TextBlock">
    <Setter Property="HorizontalAlignment" Value="Left"/>
    <Setter Property="TextWrapping" Value="wrap"/>
    <Setter Property="VerticalAlignment" Value="Top"/>
    <Setter Property="FontSize" Value="20"/>
    <Setter Property="Foreground" Value="White"/>
</Style>
```

- 12. 将以下 Page.BottomAppBar 控件添加到页面末尾，紧跟在关闭 </Page> 元素之前。此控件在页面底部显示命令栏，并指示当前显示哪条记录。TextBlock 控件的 Run 元素使你能够将多个文本项显示为同一控件的一部分。

```
<Page.BottomAppBar>
    <CommandBar>
        <AppBarElementContainer VerticalAlignment="Center">
            <TextBlock Padding="0, 0, 20, 0">
                <Run Text="Binding Path=CurrentCustomerIndex"/>
                <Run Text=" of "/>
                <Run Text="Binding Path=CustomerList.Count"/>
            </TextBlock>
        </AppBarElementContainer>
    </CommandBar>
</Page.BottomAppBar>
```

现在可以更新 ViewModel 类以调用 Web 服务来获取客户数据。

## 从 AdventureWorks Web 服务获取数据

- 1. 在“解决方案资源管理器”中，右键单击 Customers 项目，然后选择“管理 NuGet 包”。

- 2. 在“NuGet 包管理器”窗口的“浏览”选项卡上，键入 System.Text.Json。

- 3. 选择 System.Text.Json 包（确保版本为 6.0.0 或更高版本），然后选择“安装”。接着，在“预览更改”对话框中，选择“确定”。

System.Text.Json 包包含用于序列化和反序列化 JSON 文本并将其转换为应用程序中对象的实用工具。

- 4. 在“代码和文本编辑器”窗口中打开 ViewModel.cs 文件。

- 5. 将以下 using 指令添加到文件顶部的列表中：

```
using System.Net.Http;
using System.Text.Json;
```

- 6. 在 ViewModel 类中，将以下私有字段添加到构造函数正上方。在初始化 ServerUrl 变量的语句中，将字符串 https://yourwebservice.azurewebsites.net/ 替换为你在上一练习中部署的 Web 服务的 URL。（在我的示例中，URL 为 https://adventureworksservice20210729160556.azurewebsites.net/。）

```csharp
public class ViewModel : INotifyPropertyChanged
{
    ...
    public Command LastCustomer { get; private set; }

    private const string ServerUrl = "https://yourwebservice.azurewebsites.net/";
    private int offset = 0;
    private int count = 0;
    private HttpClient _client = null;
    private JsonSerializerOptions options = new()
    {
        PropertyNameCaseInsensitive = true
    };

    public ViewModel()
    {
        ...
    }
    ...
}
```

- 7. 将以下代码添加到构造函数末尾：

```csharp
public ViewModel()
{
    ...
    this._client = new HttpClient();
    this._client.BaseAddress = new Uri(ServerUrl);
    this._client.DefaultRequestHeaders.Accept.Add(
        new MediaTypeWithQualityHeaderValue("application/json"));
}
```

这些语句创建并初始化一个新的 HttpClient 对象。应用程序使用 HttpClient 对象类型向 Web 服务发送 HTTP 请求并获取 Web 服务返回的任何响应。你在 BaseAddress 属性中指定 Web 服务的地址，并通过设置 DefaultRequestHeaders 属性来指示发送和接收的数据类型。在此应用程序中，你将发送和接收格式化为 JSON 字符串的消息。

- 8. 将此处所示的 GetDataAsync 方法添加到 ViewModel 类中，位于构造函数之后：

```csharp
public async Task GetDataAsync(int offset, int count)
{
}
```





这是一个异步方法，将向 Web 服务的 GET 操作发送请求，该操作接受 offset 和 count 参数。此方法的目的是检索一组客户并将其添加到 Customers 列表中。

- 9. 在 GetDataAsync 方法中，实现使用 Web 服务检索客户信息的逻辑，如下面粗体所示：

```csharp
public async Task GetDataAsync(int offset, int count)
{
    this.offset = offset;
    this.count = count;
    try
    {
        this.IsBusy = true;
        var response = await this.client.GetAsync($"api/customers?offset={offset}&count={count}");
        if (response.IsSuccessStatusCode)
        {
            var customersJsonString = await response.Content.ReadAsStringAsync();
            var customersData = JsonSerializer.Deserialize<List<Customer>>(customersJsonString, options);
            if (this.customers is null)
            {
                this.customers = customersData;
                this.customers.First();
            }
            else
            {
                this.customers.AddRange(customersData);
            }
        }
        else
        {
            this.LastError = response.ReasonPhrase;
        }
    }
    catch (Exception e)
    {
        this.LastError = e.Message;
    }
    finally
    {
        this.OnPropertyChanged(nameof(CustomerListCount));
        this.IsBusy = false;
    }
}
```

此代码的关键点如下：

- 将 ViewModel 类的状态设置为 Busy。此操作会导致页面显示 ProgressRing 控件。
- client 对象的 GetAsync 方法向 Web 服务发送 HTTP GET 请求。请求发送到 api/customers 终结点。请求的 offset 和 count 参数使用传递给 GetDataAsync 方法的值填充。
- 如果 client 对象的 GetAsync 方法成功，则 Web 服务返回的数据将从 JSON 字符串反序列化为 Customer 对象集合。
- 如果 customers 集合当前为 null，则将其分配为此 Customer 对象集合；否则，将此集合中的数据追加到 customers 集合。
- 如果发生错误，则将错误消息分配给 LastError 属性，该属性将在页面上显示。
- 在 finally 块中，重置 Busy 状态（ProgressRing 控件将消失），并更新记录计数以在页面底部应用栏中显示。

- 10. 在“代码和文本编辑器”窗口中打开 MainPage.xaml.cs 文件。
- 11. 在 MainPage 类旁边添加 BatchSize 常量。此值将用于指示每次从 Web 服务检索多少行。

```csharp
public sealed partial class MainPage : Page
{
    internal const int BatchSize = 100;
}
```

- 12. 在 MainPage 构造函数中，通过调用 GetDataAsync 方法填充 ViewModel 对象。将 offset 参数设置为 0（从开头开始），将 count 参数设置为 BatchSize。

```csharp
public MainPage()
{
    ...
    ViewModel viewModel = new ViewModel();
    ...
    = viewModel.GetDataAsync(0, BatchSize);
    this.DataContext = viewModel;
}
```

- 13. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。应用程序启动时，在检索数据期间，您应短暂地看到 ProgressRing 控件，然后第一个客户应出现。
- 14. 选择顶部应用栏中的按钮以在客户之间移动。请注意，底部应用栏中的计数指示您当前所在的行。

![](img/9e8943a8ec32fe260d556824a524bdf0_784_0.png)

- 15. 浏览完数据后，关闭应用并返回到 Visual Studio。

Customers 应用获取并显示前 100 个客户，但如果您想查看更多客户怎么办？在下一个练习中，您将向应用添加此功能。您可以使用 GetDataAsync 方法来实现此目的，并提供适当的 offset 来获取下一组客户。您还需要更新 UI 并添加一个 More 按钮。

## 显示更多客户并添加 More 按钮

- 1. 在“代码和文本编辑器”窗口中打开 ViewModel.cs 文件。
- 2. 将下面粗体显示的 MoreCustomers 和 Reset 命令添加到 ViewModel 类的命令列表中：

```csharp
public class ViewModel : INotifyPropertyChanged
{
    ...
    public Command LastCustomer { get; private set; }
    public Command MoreCustomers { get; private set; }
    public Command Reset { get; private set; }
    ...
}
```

- 3. 将下面显示的 More 方法添加到 ViewModel 类中，位于 Last 方法之后。此方法使用 GetDataAsync 方法从当前块记录的末尾获取下一组 count 条记录。该代码更新 ViewModel 对象的状态，以确保导航按钮继续正确运行：

```csharp
private async Task More()
{
    await this.GetDataAsync(this.offset + this.count, this.count);
    this.currentCustomer = this.customers.Count > offset ? offset : this.customers.Count - 1;
    this.OnPropertyChanged(nameof(Current));
    this.IsStart = this.currentCustomer == 0;
    this.IsAtEnd = (this.customers.Count == 0) || this.customers.Count - 1 == this.currentCustomer;
}
```

- 4. 在 ViewModel 构造函数中，初始化 MoreCustomers 命令以运行 More 方法。仅当有可用于检索数据的有效 HttpClient 对象时，才启用该命令。

```csharp
public ViewModel()
{
    ...
    this.LastCustomer = new Command(this.Last, ...);
    this.MoreCustomers = new Command(async () => await this.More(),
        () => this.client is not null);
    ...
}
```

- 5. 同样，初始化 Reset 命令以丢弃 Customers 集合中的现有数据，并再次获取第一组客户：

```csharp
public ViewModel()
{
    ...
    this.MoreCustomers = new Command(...);
    this.Reset = new Command(async () =>
    {
        this.customers = null!;
        await this.GetDataAsync(0, MainPage.BatchSize);
    }, () => this.client is not null);
    ...
}
```

- 6. 在“设计视图”窗口中打开 MainPage.xaml 文件。然后将以下 AppBarSeparator 和 AppBarButton 控件添加到 TopAppBar 控件的末尾。用户可以单击或轻触按钮以获取下一组客户，或将页面重置为原始状态。AppBarSeparator 将应用栏中的控件分组。

```xml
<Page.TopAppBar>
    <CommandBar>
        <AppBarButton x:Name="lastCustomer" .../>
        <AppBarSeparator/>
        <AppBarButton x:Name="more" Icon="More" Label="More"
            Command="{Binding Path=MoreCustomers}"/>
        <AppBarButton x:Name="reset" Icon="Rotate" Label="Reset"
            Command="{Binding Path=Reset}"/>
    </CommandBar>
</Page.TopAppBar>
```

- 7. 在调试模式下生成并运行应用程序。

顶部应用栏现在应包含 More 和 Reset 按钮。每次选择 More 时，将检索额外的 100 行。如果选择 Reset，则会丢弃现有的客户列表，并再次检索前 100 行。请注意，每次选择 More 时，底部应用栏中的计数都会更新以指示已检索了多少行。

![](img/9e8943a8ec32fe260d556824a524bdf0_786_0.png)

- 8. 返回到 Visual Studio 并停止调试。

## 在 Customers 应用中搜索数据

Customers 应用允许您浏览客户记录，但有时您需要更精细的功能来定位特定客户或一组客户。许多应用实现查询窗体（QBF）功能来满足此要求。使用 QBF，您在页面上的字段中输入搜索条件，然后选择“查找”按钮来查找所有匹配的行。AdventureWorks Web 服务通过您之前创建的 api/customers/find 终结点支持 QBF。在本节中，您将了解如何在 Customers 应用中实现 QBF。

最初，应用用于浏览数据。我将此称为 *浏览模式*。但是，QBF 要求您将应用置于另一种模式，为了讨论方便，我将其称为 *搜索模式*。在此模式下，页面数据会被清除，用户需要输入指示搜索条件的值。例如，用户可能在页面上的 FirstName 字段中输入 0%。当用户完成搜索条件的输入后，应用程序可以调用 Web 服务中的 api/customers/find 终结点来检索匹配客户列表，客户随后可以浏览该列表。

为了支持搜索，您需要添加指示页面处于浏览模式还是搜索模式的属性。在浏览模式下，用户可以使用 Next、Previous、First、Last、More 和 Reset 按钮在 customers 集合中导航。用户也可以请求进入搜索模式。在搜索模式下，页面会被清除。然后，用户可以输入用于查找匹配客户的数据，并选择“查找”按钮来实际查找数据。此时，应用返回到浏览模式，以允许用户检查数据。在以下练习中，您将实现浏览和搜索模式，并添加使用户能够搜索数据的按钮。

## 在 ViewModel 中实现浏览和搜索模式

- 1. 在 Customers 项目中，在“代码和文本编辑器”窗口中打开 ViewModel 类。
- 2. 将下面粗体显示的以下 Command 对象添加到 ViewModel 类顶部的列表中。这些命令将使用户能够进入浏览模式、运行查询并返回浏览模式，或者只是取消搜索模式：

```csharp
public int CurrentCustomerIndex { get => currentCustomer + 1; }
public Command SearchCustomers { get; private set; }
public Command RunQuery { get; private set; }
public Command CancelSearch { get; private set; }
public Command NextCustomer { get; private set; }
```

- 3. 在 Move 方法之后，添加下面显示的枚举和字段。枚举指定 ViewModel 支持的模式，EditMode 字段将指示当前模式：

```csharp
private enum EditMode { Browsing, Searching };
private EditMode editMode;
```

- 4. 在 EditMode 字段之后，添加以下 IsBrowsing 和 IsSearching 属性。这些属性获取和设置 ViewModel 的模式：

```csharp
public bool IsBrowsing
{
    get => this.editMode == EditMode.Browsing;
    private set
    {
        if (value)
        {
            this.editMode = EditMode.Browsing;
        }
        this.OnPropertyChanged(nameof(IsBrowsing));
        this.OnPropertyChanged(nameof(IsSearching));
    }
}
```



```csharp
public bool IsSearching
{
    get => this.editMode == EditMode.Searching;
    private set
    {
        if (value)
        {
            this.editMode = EditMode.Searching;
        }
        this.OnPropertyChanged(nameof(IsBrowsing));
        this.OnPropertyChanged(nameof(IsSearching));
    }
}
```

- 5. 在 IsSearching 属性之后，添加接下来所示的 CanBrowse 和 CanSearch 属性。这些属性检查 ViewModel 的模式以及 Customers 集合是否有效：

```csharp
public bool CanBrowse
{
    get => this.IsBrowsing &&
           this.client is not null;
}

private bool CanSearch
{
    get => this.IsSearching;
}
```

> 注意 严格来说，CanSearch 属性是多余的，因为它只是返回 IsSearching 属性返回的值。但是，保持 ViewModel 中的属性正交是良好的做法，因为这有助于在以后维护代码时使意图更加清晰。

- 6. 在 ViewModel 构造函数中，初始化 SearchCustomers、RunQuery 和 CancelSearch 命令。Search、View 和 Cancel 是你将要创建的方法。请注意，只有当 ViewModel 处于适当模式时，命令才会启用。

```csharp
public ViewModel()
{
    ...this.IsAtEnd = false;
    this.SearchCustomers = new Command(this.Search,
        () => this.CanBrowse);
    this.RunQuery = new Command(this.View,
        () => this.CanSearch);
    this.CancelSearch = new Command(this.Cancel,
        () => this.CanSearch);
    this.NextCustomer = new Command(this.Next,
        () => this.customers is not null && this.customers.Count > 1 && this.IsAtEnd);
    ...
}
```

- 7. 更新 NextCustomer、PreviousCustomer、FirstCustomer、LastCustomer、MoreCustomers 和 Reset 命令，使它们仅在 ViewModel 处于浏览模式时启用：

```csharp
this.NextCustomer = new Command(this.Next,
    () => this.CanBrowse &&
    this.customers is not null && this.customers.Count > 1 && this.IsAtEnd);
this.PreviousCustomer = new Command(this.Previous,
    () => this.CanBrowse &&
    this.customers is not null && this.customers.Count > 0 && this.IsAtStart);
this.FirstCustomer = new Command(this.First,
    () => this.CanBrowse &&
    this.customers is not null && this.customers.Count > 0 && this.IsAtStart);
this.LastCustomer = new Command(this.Last,
    () => this.CanBrowse &&
    this.customers is not null && this.customers.Count > 0 && this.IsAtEnd);
this.MoreCustomers = new Command(async () => await this.More(),
    () => this.CanBrowse && this.client is not null);
this.ResetCommand = new Command(async () =>
{
    this.customers = null!;
    await this.GetDataAsync(0, MainPage.BatchSize);
}, () => this.CanBrowse && this.client is not null);
```

- 8. 创建接下来所示的 FindCustomersAsync 方法。将此方法添加到 ViewModel 类中，位于构造函数之后：

```csharp
public async Task FindCustomersAsync(Customer pattern)
{
    try
    {
        this.IsBusy = true;
        var response = await this.client.GetAsync(
            $"api/customers/find?title={pattern.Title ?? \"\"}" +
            $"&firstName={pattern.FirstName ?? \"\"}&lastName={pattern.LastName ?? \"\"}" +
            $"&email={pattern.EmailAddress ?? \"\"}&phone={pattern.Phone ?? \"\"}");
        if (response.IsSuccessStatusCode)
        {
            var customersJsonString = await response.Content.ReadAsStringAsync();
            customers = JsonSerializer.Deserialize<List<Customer>>(customersJsonString,
            options);
            this.First();
        }
        else
        {
            this.LastError = response.ReasonPhrase;
        }
    }
    catch (Exception e)
    {
        this.LastError = e.Message;
    }
    finally
    {
        this.OnPropertyChanged(nameof(CustomerListCount));
    }
}
```

此方法与您之前实现的 GetDataAsync 方法类似。主要区别如下：

- 此方法将 Customer 对象作为其参数。该对象将包含用户提供的搜索条件。

- 代码调用 HttpClient 对象的 GetAsync 方法，向 Web 服务的 /api/customers/find 终结点发送请求。传递给请求的参数从 Customer 对象中检索。如果任何字段为 null，则改为发送通配符字符 %。

- 9. 在 FindCustomersAsync 方法之后，按如下定义 Search 方法：

```csharp
private void Search()
{
    Customer searchPattern = new Customer { CustomerID = 0 };
    this.customers.Insert(currentCustomer, searchPattern);
    this.IsSearching = true;
    this.OnPropertyChanged(nameof(Current));
}
```

此方法创建一个新的 Customer 对象，并在将 ViewModel 置于搜索模式之前将其设为 Customers 列表中的当前客户。此操作会导致客户在页面上显示。然后，用户可以使用页面提供值并填充 Customer 对象。

- 10. 在 Search 方法之后，创建接下来所示的 View 方法：

```csharp
private void View()
{
    _ = FindCustomersAsync(Current);
    this.IsBrowsing = true;
    this.LastError = String.Empty;
}
```

此代码使用用户在其中输入搜索条件的 Customer 对象调用 FindCustomersAsync 方法。然后，ViewModel 重新置于浏览模式，以使用户能够查看结果。

- 11. 在 View 方法之后添加 Cancel 方法：

```csharp
private void Cancel()
{
    this.customers.Remove(this.Current);
    this.OnPropertyChanged(nameof(Current));
    this.IsBrowsing = true;
    this.LastError = String.Empty;
}
```

Cancel 方法从 Customers 集合中删除正在用于输入搜索条件的 Customer 对象，并将 ViewModel 重新置于浏览模式。

- 12. 重新生成解决方案。它应该在没有任何错误或警告的情况下编译。

最后阶段是更新用户界面，并在应用栏中添加按钮，以在搜索模式和浏览模式之间切换。

## 更新用户界面

- 1. 在设计视图窗口中打开 MainPage.xaml 文件，并移动到页面末尾附近的 Page.TopAppBar 控件。

- 2. 将接下来所示的 AppBarButton 控件和 AppBarSeparator 添加到 CommandBar 控件的开头。AppBarButton 控件连接到 ViewModel 对象中的 Command 对象。

```xml
<Page.TopAppBar>
<CommandBar>
<AppBarButton x:Name="searchCustomers" Icon="Find"
Label="Search" Command="{Binding Path=SearchCustomers}" />
<AppBarButton x:Name="runQuery" Icon="View"
Label="View Results" Command="{Binding Path=RunQuery}" />
<AppBarButton x:Name="cancelSearch" Icon="Cancel"
Label="Cancel" Command="{Binding Path=CancelSearch}" />
<AppBarSeparator />
<...>
</CommandBar>
</Page.TopAppBar>
```

- 3. 在“调试”菜单上，选择“开始调试”。

- 4. 当应用启动时，在顶部应用栏中，选择“搜索”按钮（带有放大镜图标的那个）。请注意，除了“查看结果”和“取消”按钮外，所有按钮都已禁用。

![](img/9e8943a8ec32fe260d556824a524bdf0_791_0.png)

- 5. 在“名”字段中，键入 o%。此模式匹配名中第二个字母为 o 的所有客户。

- 6. 按 Tab 键切换到“姓”字段。然后，在应用栏中，选择“搜索”按钮。查询应返回 136 行。您可以使用“下一条”、“上一条”、“第一条”和“最后一条”按钮浏览匹配的客户。

![](img/9e8943a8ec32fe260d556824a524bdf0_792_0.png)

> 注意 在选择“搜索”之前，从“名”字段切换焦点非常重要。如果不离开该字段，页面不会将文本注册为已更改，查询将改为搜索所有记录，返回 840 行。但是，有方法可以绕过此功能。例如，您可以使用 TextChanging 事件捕获字段中发生的每次按键。但是，此技术超出了本章的范围。

- 7. 再次选择“搜索”，并在多个字段中输入搜索条件。当您选择“查看结果”时，只会返回匹配所有字段的记录。

- 8. 再次选择“搜索”，然后选择“取消”。页面应返回到浏览模式。

- 9. 完成后，关闭应用并返回到 Visual Studio。

## 通过 REST Web 服务插入、更新和删除数据

除了让用户能够查询和显示数据之外，许多应用还允许用户插入、更新和删除信息。ASP.NET Web API 实现了一个模型，该模型通过使用 HTTP PUT、POST 和 DELETE 请求来支持这些操作。通常，PUT 请求



修改 Web 服务中的现有资源，而 POST 请求创建资源的新实例。DELETE 请求删除资源。ASP.NET Web API 模板中的“添加新脚手架项”向导生成的代码遵循这些约定。

## REST Web 服务中的幂等性

在 REST Web 服务中，PUT 请求应当是幂等的，这意味着如果你重复执行相同的更新，结果应当始终相同。以 AdventureWorksService 示例为例，如果你修改客户记录并将电话号码设置为 888-888-8888，那么无论执行此操作多少次，效果都将相同。

这可能显而易见，但你应当牢记这一要求来设计 REST Web 服务。采用这种设计方法，Web 服务在面对并发请求甚至网络故障时都能保持健壮。（如果客户端应用与 Web 服务的连接中断，它可以简单地尝试重新连接并再次执行相同的请求，而无需关心之前的请求是否成功。）因此，你应当将 REST Web 服务视为存储和检索数据的手段，而不应试图实现特定于业务的操作。

例如，如果你正在构建银行系统，可能会想提供一个 CreditToAccount 方法，将金额添加到客户账户的余额中，并将此方法作为 PUT 操作公开。但是，每次调用此操作时，结果都是对账户的增量贷记。因此，有必要跟踪对该操作的调用是否成功。如果你的应用认为之前的调用失败或超时，则不能反复调用此操作，因为结果可能是向同一账户重复贷记多次。

有关在云应用程序中管理数据一致性的更多信息，请参阅“数据一致性入门” @ https://msdn.microsoft.com/library/dn589800.aspx。

许多现代应用程序不提供删除某些类型数据的功能。例如，在 Customers 应用中，你可能希望确保有与 AdventureWorks 组织有过业务往来的所有客户的记录，这可能出于审计目的而需要。此外，即使客户长期未活跃，也有可能在未来的某个时间点下订单。事实上，商业应用程序从不删除数据，而只是执行某种更新来将数据标记为已删除并阻止其显示，这种做法越来越普遍。这主要是出于保持完整数据记录的要求，通常是为了满足监管要求。

遗憾的是，时间和空间不允许详细讨论如何在 Customers 应用中实现插入和编辑功能。简而言之，你需要在 ViewModel 中实现额外的模式（添加和编辑），并创建调用 Web 服务中相关方法的命令。但是，随本书提供的示例代码中包含一个可用的完整应用程序版本，使用户能够创建和更新客户。请在你的文档文件夹中查找 \\Microsoft Press\\VCSBS\\Chapter 27Web Service\\Customers with Insert and Update Features 文件夹。

## 摘要

在本章中，你学习了如何使用 Entity Framework 创建可用于连接到 SQL Server 数据库的实体模型。数据库可以在本地或云中运行。你还了解了如何创建 REST 服务，UWP 应用可以通过该实体模型使用该服务来查询和更新数据库中的数据。最后，你学习了如何将调用 Web 服务的代码集成到 ViewModel 中。

你现在已完成本书中的所有练习。我希望你已精通 C# 语言，并了解如何使用 Visual Studio 2022 为 Windows 11 构建专业应用。然而，这并非故事的结束。你已跨过第一道门槛，但最优秀的 C# 程序员通过持续的经验来学习——而这种经验只能通过构建 C# 应用来获得。在此过程中，你将发现使用 C# 语言的新方法，以及 Visual Studio 2022 中本书未详述的许多功能。

请注意，C# 是一门不断发展的语言：

- 2001 年，当我编写本书第一版时，C# 引入了构建使用 Microsoft .NET Framework 1.0 的应用所需的语法和语义。
- 2003 年，Visual Studio 和 .NET Framework 1.1 中添加了一些增强功能。
- 2005 年，C# 2.0 问世，支持泛型和 .NET Framework 2.0。
- C# 3.0 添加了许多功能，例如匿名类型、lambda 表达式，以及最重要的是 LINQ。
- C# 4.0 进一步扩展了语言，支持命名参数、可选参数、逆变和协变接口，以及与动态语言的集成。
- C# 5.0 通过 async 关键字和 await 运算符为异步处理提供了完整支持。
- C# 6.0 对语言进行了进一步微调，例如表达式主体方法、字符串插值、nameof 运算符、异常筛选器以及许多其他功能。
- C# 7 和 C# 8 包含许多其他功能，例如元组、方法中的局部函数、属性和其他场景中表达式主体成员的支持、switch 语句中的模式匹配、以新方式处理和抛出异常的能力、定义数值文本的增强语法，以及定义和使用 out 变量的方式的一般整理。
- 最新的版本，C# 9 和 C# 10，提高了标准，添加了更多语法功能，可用于使代码更简洁易读，还添加了 Record 类型。

随着 C# 编程语言的发展，自本书第一版以来，Windows 操作系统也发生了相当大的变化。可以说，从 Windows 8 开始的变化是这一时期最具颠覆性的。熟悉早期 Windows 版本的开发人员现在面临着为 Windows 11 提供的现代、以触摸为中心、移动平台构建应用的激动人心的新挑战。此外，现代业务应用正在超出组织边界扩展到云端，要求你实现高度可扩展的解决方案，这些解决方案可能需要支持成千上万甚至数百万并发用户。Visual Studio 2022 与 Azure 和 C# 结合，无疑将在帮助你应对这些挑战方面发挥关键作用。

## 快速参考

| 目标 | 操作 |
| :--- | :--- |
| 使用 Entity Framework 创建实体模型 | 向项目中添加新类，并为数据库表中的每个列定义属性。使用 Table 特性标注类，并使用 Key 特性标识充当主键的列。创建应用可用于将模型连接到数据库的 DbContext 类。 |
| 创建通过实体模型提供对数据库远程访问的 REST Web 服务 | 使用 ASP.NET Core Web 应用程序模板创建 Azure API 应用。运行“添加脚手架”向导并选择“带操作的 API 控制器”。使用 Entity Framework，将实体模型中适当的实体类名称指定为模型类，将实体模型的数据上下文类指定为数据上下文类。 |
| 将 REST Web 服务部署到云作为 Azure API 应用 | 在 Visual Studio 中，连接到你的 Azure 订阅。然后使用“发布”向导将 Web 服务发布为 Azure API 应用。指定适当的服务计划，以支持 Web 服务预计要处理的流量量。 |
| 在 UWP 应用程序中使用作为 Azure API 应用发布的 REST Web 服务 | 在 UWP 应用程序中创建 HttpClient 对象。将 HttpClient 对象连接到 Web 服务的 URL——例如：
```
HttpClient client = null;
string yourwebservice_azurewebsites_net = "https://yourwebsite.azurewebsites.net/";
client = new HttpClient();
client.BaseAddress = new Uri(ServerUrl);
``` |
| 在 UWP 应用中从 REST Web 服务检索数据 | 调用连接到 REST Web 服务的 HttpClient 对象的相应 Get 方法——例如：
```
var serializedData = await client.GetAsync($"/api/customers/{id}");
```
数据作为 JSON 字符串返回，你可以将其反序列化为对象：
```
var customer = JsonSerializer.Deserialize<Customer>(serializedData);
``` |
| 从 UWP 应用向 REST Web 服务添加新数据项 | 使用连接到 REST Web 服务的 HttpClient 对象的相应 Post 方法。将数据序列化为 JSON 字符串，并将此字符串连同 REST Web 服务中的相应 URI 一起作为参数传递给此方法。返回值是 HttpResponseMessage 类型的对象——例如：
```
var serializedData = JsonSerializer.Serialize(myData);
StringContent content = new StringContent(serializedData, Encoding.UTF8, "text/json");
var response = await client.PostAsync("api/customers", content);
if (response.IsSuccessStatusCode)
{
    // Post was successful
}
else
{
    // Handle the failure
}
``` |
| 从 UWP 应用更新 REST Web 服务中的现有项 | 使用连接到 REST Web 服务的 HttpClient 对象的相应 Put 方法。将键和修改后的数据作为参数传递。例如：
```
var serializedData = JsonSerializer.Serialize(myData);
string path = $"api/customers/{key}";
var response = await client.PutAsync(path, serializedData);
``` |





## Index

### SYMBOLS
- &= 复合赋值运算符，398
- ? 修饰符
  - 与枚举变量一起使用，232
  - 与结构变量一起使用，240
- += 运算符，与字符串一起使用，134
- == 和 != 运算符，与结构体，547
- +（加法）运算符，60，133
- &（AND）运算符，397-398
- 文件名后的 *（星号），Visual Studio 2022，19
- @（at 符号），与 Circle 对象一起使用，206
- \（反斜杠），129
- }（花括号）
  - 匹配，17
  - 术语，68
- --（递减）运算符，69，134，542
- /（除法）运算符，59
- $（美元符号）符号，与字符串一起使用，60
- "（双引号），129
- [] 省略号字符，41
- =（等号）赋值运算符，49，112-113
- ==（等于）运算符，112-113
- //（正斜杠），用于注释，24，39
- >（大于）运算符，113
- >=（大于或等于）运算符，113
- ++（递增）一元运算符，69-70，134
- =>（lambda）运算符，459
- <（小于）运算符，113
- <=（小于或等于）运算符，113
- <<（左移）运算符，397-398
- &&（逻辑 AND）运算符，113-114
- *（乘法）运算符，59
- ~（NOT）运算符，397
- !（NOT）运算符，112，114，215
- !=（不等于）运算符，112-113
- |（OR）运算符，397
- ||（OR）运算符，113-114
- ()（圆括号）
  - 匹配，17
  - 术语，68
- 在其中包装表达式，524
- +（加号），在本书中的含义，xxix
- ;（分号），与 do 语句一起使用，142
- '（单引号），129
- -（减法）运算符，59
- []（方括号）
  - 术语，68
  - 与数组一起使用，252
- ~（波浪号），与终结器一起使用，341
- // TODO: 注释，190，208，307-308，617，619-620
- ^（XOR）运算符，398

### A
- 抽象类。另请参阅 classes
  - 实现和使用，331-335
  - 与方法，329-330，338
- abstract 关键字，337
- 可访问性，控制，184-186
- Action 类型，与任务一起使用，563
- Action<T...> 和 Func<T...> 委托类型，486
- 适配器方法，500
- AddCardToHand 方法，465
- AddItemToLocalCache 辅助方法，
  - 缓存旁路模式，613
- 加法（+）运算符，60，133
- 地址和客户，LINQ 示例，
  - 514–516
- AddToAccumulator 方法，581–582
- addValues 方法，65，74，77–78
- ADO.NET，728
- Adventure Works Customers 应用，645–649，
  - 718。另请参阅 UWP 应用
- AdventureWorks 数据库
  - 客户表，723
  - 安装，719–724
  - 删除未命名列，724–728
  - 设置，719–724
- AdventureWorks API 项目，729–730
- AdventureWorksService
  - 从中获取数据，755–759
  - 修改客户记录，768
  - NuGet 包管理器，731
  - 操作，736–744
- AggregateException 类，任务异常，
  - 594–596
- 聚合数据，519–521
- Alt 键。另请参阅键盘快捷方式
- AND（&）运算符，397–398
- AND（&&）运算符，113–114
- 匿名类，202–203。另请参阅 classes
- App.config。解决方案资源管理器，14
- 应用程序逻辑，开发，85
- 应用程序
  - 生成，44
  - 在调试模式下运行，476–476
  - 在不调试的情况下运行，19，44
- AppStyles.xaml 文件，显示，676，679，
  - 681–682
- App.xaml 源文件，解决方案资源管理器窗格，
  - 38–39，677
- ArgumentException 类，279
- 方法调用中的 argumentList，78
- 参数，传递到方法，215。另请参阅
  - 命名参数和参数
- 算术运算符
  - 赋值运算符，68–69
  - 结合性，68–69
  - 与赋值运算符组合，134
  - 控制优先级，67–68
  - 求值表达式，68
  - 检查，61–67
  - 实现，544–547
  - 数值类型和无限值，61
  - 余数，60
  - 字符串插值，60
  - 与类型，59–61
- 数组参数，使用，278–279
- 数组元素
  - 访问，255–256，275
  - 遍历，275
- 数组实例，创建，252–253
- 数组变量，声明，252，275
- 数组。另请参阅参数数组
  - 访问元素，255–256
  - 与集合比较，462–466
  - 包含值类型，272–275
  - 复制，259–260
  - 创建实例，275
  - 查找元素数量，275
  - foreach 语句，256–257
  - 隐式类型，254–255
  - 与索引相比，395，401–403
  - 初始化元素，275
  - 锯齿数组，261–271，276
  - 多维数组，260–271，276
  - 命名，252
  - Main 方法中的参数，258
  - 方法的参数或返回值，
    - 257–259
  - 作为参数传递，256–257
  - 填充和使用，253–254
  - 属性和索引器，402
  - 作为引用类型，259
  - 从方法返回，258
  - System.Array 类，469
  - 使用方括号 ([]) 与之，252
  - 用于实现卡牌游戏，262–271
  - 与变量相比，251
- 《计算机程序设计艺术》，420
- as 运算符，225
- ASP.NET Core SSL 证书，741
- ASP.NET Core Web API 项目，创建 Web
  - 服务在其中，735，738
- ASP.NET Web API，740–741，767–768
- 赋值运算符。另请参阅复合
  - 赋值运算符，68–69
- 与算术运算符组合，134
- 等号 (=)，49
- 结合性
  - 与赋值运算符，68–69
  - 运算符的，538
  - 用于求值表达式，68
- 程序集，与命名空间，23
- 文件名后的星号 (*)，Visual Studio 2022，19
- async 关键字，603
- async 修饰符，与委托一起使用，606
- async 修饰符，与可伸缩性一起使用，600
- 异步释放，359–360。
  - 另请参阅 Dispose 方法；异常安全释放
- 异步方法。另请参阅 PLINQ
  - （Parallel LINQ）；线程
- ConfigureAwait(false)，610
- 定义和调用，603
- 定义以返回值，609
- 效率，613–614
- IAsyncResult 设计模式，614
- 实现，639
- 内存分配，5
- 命名，607
- 陷阱，610–611
- 问题，600–603
- 解决方案，603–608
- 任务，613–614
- 与 Windows 运行时 API，611–613
- 异步操作，概述，599–600
- at 符号 (@)，与 Circle 对象一起使用，206
- audit-nnnnn.xml 文件，打开，492
- Auditor 类，506
- AuditOrder 方法，494
- AuditService 项目，493
- 自动化工厂场景，487–490
- 自动属性。另请参阅属性
  - 创建，394
  - 定义，386–387
  - 生成，381–383
  - 与不可变性，385–387
- await 关键字，603
- await 运算符，异步操作，360，
  - 587，604–605，609
- Azure 帐户，注册，719
- Azure API 应用，REST Web 服务发布为，
  - 770
- Azure SQL 数据库服务器
  - 创建，719–724
  - 防火墙设置，723

### B
- 背景图像，应用，679
- 反斜杠 (\)，129
- BankAccount 类，374
- Barrier 类，627
- 基类，314
- 基类构造函数，调用，292–293，310。
  - 另请参阅构造函数
- BasicCollection<T> 类，478
- 二进制表示法，将整数值指定为，410
- 二元运算符，538
- 二叉树类，使用泛型构建，
  - 423，426–433
- 二叉树
  - 使用泛型方法构建，434–436
  - 大于表达式，421
  - 理论，420–423
- 二进制值
  - 显示，397
  - 操作，397–398
  - 存储，396
- BinaryTree，从中检索数据，525–529
- 绑定控件和对象的属性，716
- BitArray 类，446
- bits 变量，使用，398–399
- 位运算符，398
- Black-Hole 方法，282
- 空白应用模板，Adventure Works
  - Customers 应用，645–649
- 阻塞等待操作，取消，640
- 块
  - 用于分组语句，117–118
  - 与 while 语句一起使用，136
- 粗体文本，解释，xxix
- 书
  - 受众和起点，xxvii–xxviii
  - 约定，xxviii–xxix
  - 勘误和支持，xxiv
- bool 数据类型，50，112
- bool 关键字，类型和结构，237
- 布尔表达式
  - 创建，132
  - do 语句，142–143
  - while 和 for 语句，142
  - while 循环，139
  - while 语句，135
- 布尔运算符
  - 加法类别，115
  - 赋值类别，115
  - 条件 AND 类别，115
  - 条件逻辑运算符，113
  - 条件 OR 类别，115
  - 相等和关系运算符，112–113
  - 相等类别，115
  - 乘法类别，115
  - 运算符优先级和结合性，114–115
  - 模式匹配，115
  - 主要类别，114
  - 关系类别，115
  - 短路，114
  - 一元类别，114
- 布尔值
  - 否定，112，114
  - true，399
- 布尔变量
  - catchErrors，158
  - 声明，111–112，132
- 装箱和拆箱，222–223
- 装箱值，230
- 大括号 ({})，术语，68
- break
  - 与 continue 语句，143
  - 与 switch 语句，126
- 断点，使用 Visual Studio 调试器插入，94
- 浏览和搜索模式，ViewModel，762–766
- 生成解决方案，选择，18
- 内置转换，提供，551
- Button 类，503
- Button 控件。另请参阅 More button 列出事件名称，40
- 分离业务逻辑，716
- Button 元素，41
- 按钮，添加到 UWP 应用的视图中，713
- byte 关键字，类型和结构，237

### C
- C#
  - 区分大小写，14，46
  - 作为自由格式语言，46
  - 历史，xxvi–xxvii
- C# 代码，编译，18
- C# 程序。另请参阅 programs
- 缓存旁路模式，613–614
- 缓存和延迟求值，LINQ 查询，531–532
- calculateClick 方法，79，81，163–164，171
- CalculateFactorial 函数，99
- CalculateInterest 方法，381
- Calculator 类，352，356
- 驼峰表示法，48，185
- CanBrowse 属性，763
- Cancel 方法，添加，765
- 已取消的任务，使用延续与之，596。另请参阅协作式取消；任务
- 取消功能，添加到 GraphDemo，584–589
- 任务取消，确定，588–589，592–594
- 取消令牌，582–584
- 取消 Parallel.For 和 Parallel.ForEach，589
- CanExecute 方法，ViewModel，706–708
- CanExecuteChanged 方法，ViewModel，706
- CanSearch 属性，763
- 卡牌游戏应用程序，263，271
- 卡牌游戏
  - 使用集合实现，462–466
  - 使用数组实现，262–271
- 级联 if 语句，118–123





- 使用 switch 语句的 case 标签，125–126

- 安全转换数据，224–226

- 安全转换对象，230

- catch 块，506

- 使用 catch 处理程序，154–157

- 使用捕获所有处理程序，173

- catchErrors 布尔变量，158

- 捕获异常，50, 155, 157–158, 173–174, 177。另请参阅 try/catch 语句块

- char 数据类型，50

- 匹配字符对，17

- 从字符串读取字符，126–129

- 编写 checked 表达式，166–168。另请参阅 表达式

- 编写 checked 语句，166

- CheckoutButtonClicked 方法，494, 498

- 向 CheckoutController 类添加事件，505–510

- 创建 CheckoutController 组件，495–499

- 计算圆的面积，629–630

- Circle 和 Square 类
  - 修改，334–335
  - 与接口一起使用，322–328

- Circle 类，182–188, 198, 382–383

- 将 at 符号 (@) 与 Circle 对象一起使用，206

- 类图标，IntelliSense，17

- 使用 class 关键字，182–184

- 将类库拆分为程序集，23

- 类方法。另请参阅 静态方法和数据

- 定义类作用域，83–84

- 类类型
  - 将变量声明为，206
  - 处理，205–206

- 类。另请参阅 抽象类; 匿名类; 派生类; 接口; 部分类; 密封类
  - 与程序集，23
  - 赋值，293–295
  - 与基类，314
  - 复制，205–211
  - 创建层次结构，300–305
  - 定义，204
  - 定义和使用，182–184
  - 与封装，182
  - 字段，185
  - 在其中查找方法，56
  - 与对象的比较，183
  - 作为引用类型，206
  - 与结构的比较，238–240
  - 使用终结器，351–353
  - 与命名空间一起使用，22
  - 为其编写构造函数，188

- 比较类和结构的行为，246–247

- 理解分类，181–182

- CLI（命令行界面），3

- Click 特性，41

- Clone 方法
  - 与数组一起使用，260
  - 与类一起使用，207–208

- 云
  - 向云部署 Web 服务，746–751
  - 重要性，xxvii

- CLR（公共语言运行时），336, 600

- 代码
  - 避免重复，329
  - 注释掉代码块，531
  - 尝试，154–165

- 代码和文本编辑器窗口
  - 打开，54
  - 与图形应用程序一起使用，24–36
  - Visual Studio 2022，13

- 使用代码示例，xxx–xxxv

- 集合类。另请参阅 并发集合类; 线程安全集合
  - 向其中的方法添加线程安全性，629
  - 定义，311–312
  - Dictionary<TKey, TValue>，453–454
  - HashSet<T>，455–457
  - LinkedList<T>，449–450
  - List<T>，447–449
  - 使其可枚举，482
  - 概述，445–446
  - PriorityQueue<TElement, TPriority>，451–452
  - SortedList<TKey, TValue>，454–455
  - Stack<T>，452–453

- 使用集合初始化器，457–458

- 集合。另请参阅 枚举集合
  - 向其中添加项，467
  - 与数组比较，462–466
  - 创建，467
  - 查找元素数量，467
  - 遍历元素，467
  - 在其中查找项，467
  - 在内存中，522
  - 从中移除项，467
  - 用于实现卡牌游戏，462–466

- COM（组件对象模型），100

- ComboBox 控件
  - 与数据绑定，699–701
  - 数据绑定，704–705
  - UWP 应用，655–656

- 命令栏的资源，713

- 实现 Command 类，706–709

- 命令行界面 (CLI)，3

- 命令
  - dir，5, 7
  - dotnet run，6
  - run，6

- 注释代码，24。另请参阅 正斜杠 (//); // TODO: 注释

- 注释掉代码块，531

- 公共语言运行时 (CLR)，336, 600

- compareClick 方法，120

- CompareTo 方法，312, 526

- 编译 C# 代码，18

- Complex 结构体，System.Numerics 命名空间，544–547

- 使用复合赋值运算符，133–134, 398, 541。另请参阅 赋值运算符

- 计算机内存。另请参阅 内存分配和效率
  - 装箱，222
  - 组织，219–220
  - 栈和堆，220–221
  - System.Object 类，221
  - 拆箱，222–223

- 并发集合类。另请参阅 集合类
  - 添加线程安全性，629–638
  - 与锁，629–638
  - 类型，628

- 使用并发操作时需谨慎，622

- 条件逻辑运算符，113

- ConfigureAwait(false)，异步方法，610

- 控制台应用程序模板，Visual Studio 2022，12–13

- 控制台应用程序
  - 使用 .NET CLI 创建，44
  - 在 Visual Studio 2022 中创建，10–14
  - 说明，3
  - 实例方法，194–196
  - 与 UWP（通用 Windows 平台）应用的比较，96

- Console 类，16, 277–278

- Console.Write 方法，87

- Console.WriteLine 方法
  - 数据管理，521
  - 参数数组，277–278, 282

- Console.Write(v) 语句，94

- 声明 const 字段，204

- 使用 const 关键字，199

- 构造函数。另请参阅 基类构造函数; 析构函数
  - 调用，201
  - 声明和调用，204
  - 解构对象，196–197
  - 默认值，186
  - 定义，384
  - 重载，187–189
  - 概述，186–187
  - 部分类，188
  - 编写，188–194

- 使用任务的延续，565, 596, 601–603

- continue 和 break 语句，143

- Continue 按钮，Visual Studio 调试器，93

- ContinueWith 方法，564–566

- 定义逆变接口，441–444

- 向 REST Web 服务添加控制器，736–737

- 创建控制器类，740–741

- 控件
  - 在窗体上拖动，33
  - 启用数据绑定，716
  - 使用数据绑定启用，716

- 转换运算符
  - 定义，550–555
  - 编写，553–555

- 定义转换运算符，556。另请参阅 运算符

- 协作式取消，582–594。另请参阅 已取消的任务; 任务

- 复制
  - 数组，259–260
  - 类，205–211
  - 引用类型变量，229
  - 引用类型，207–208
  - 结构变量，245–248
  - 值类型变量，205–211, 229

- 调用 Count 函数，524

- Count 属性，712

- CountDownEvent 类，626

- 定义协变接口，440–441, 443–444

- 提高 Task 对象的 CPU 使用率，576

- CPU 密集型代码和 Parallel 类，580

- .cs 后缀，5

- Ctrl 键。另请参阅 键盘快捷方式

- 匹配花括号 ({})，17

- Current 属性，704

- Customer 类，INotifyPropertyChanged 接口，696–699

- 客户信息
  - 显示，689–694
  - 使用双向数据绑定修改，694–699
  - 视图模型，702–705

- 客户
  - 显示，759–761
  - 检索块，744–745

- 客户和地址，LINQ 示例，514–516

- Customers 应用
  - 扩展，768
  - 可缩放用户界面，649–659
  - 在其中搜索数据，761–767

- 创建 Customers 实体模型，730–734

- Customers 窗体
  - 定义样式，675–685
  - 下一步和上一步按钮，713–715

- CustomersController 类，Scaffold 向导，738–739

### D

- 数据
  - 聚合，519–521
  - 安全转换，224–226
  - 通过 REST Web 服务删除，767–768
  - 按顺序枚举，519, 534
  - 筛选，518–519, 523
  - 分组，519–521, 523, 534
  - 通过 REST Web 服务插入，767–768
  - 连接，521–522, 535
  - 锁定，625
  - 排序，519–521, 523
  - 检索，519, 717–719
  - 搜索和排序，437
  - 为 LINQ 选择，516–518
  - LINQ 中的存储，515
  - 同步并发访问，621–624
  - 通过 REST Web 服务更新，767–768

- 数据访问。另请参阅 PLINQ（并行 LINQ）

- 数据绑定
  - ComboBox 控件，704–705
  - 控件和对象，716
  - 启用控件，716
  - 为标题 ComboBox 控件实现，700–701
  - 概述，688
  - TextBox 控件，704–705
  - 用于修改数据，694–699
  - 与 ComboBox 控件一起使用，699–701
  - 用于显示客户信息，689–694
  - UWP 应用，672

- “数据一致性入门”，768

- 数据隐私和复制引用类型，207–208

- 数据类型。另请参阅 原始数据类型

- 数据库
  - 从中删除列，724–728
  - 从中检索数据，717–719





- 决策语句
  - 布尔运算符，112–115
  - 布尔变量，111–112
  - if 语句，116–123
  - 带模式匹配的 switch 表达式，129–131
  - switch 语句，124–129
- 析构函数，实现，196–197。另请参阅 构造函数
- 递减 (--) 运算符，69, 134, 542
- 递减和递增，134
- 递减变量，69–70, 72
- default 关键字，与 TreeEnumerator 类一起使用，472
- 延迟和缓存求值，LINQ 查询，531–532
- 委托图标，IntelliSense，17
- 委托类型，声明，511
- 委托
  - 自动化工厂场景，487–490
  - CheckoutController 组件，495–499
  - 创建实例，511
  - 声明和使用，490
  - Func<T,...> 和 Action<T,...>，486
  - 与函数指针相比，485
  - 调用，511
  - 与 Lambda 表达式，499–500
  - 在 .NET 类库中，485–486
  - 目的，483
  - 理解，484–485
  - 与 async 修饰符一起使用，606
  - Wide World Importers 应用程序，491–495
  - Delegates 项目，493–494
- DELETE 按钮，UWP 应用，744
- DELETE 请求，768
- DeleteCustomer 方法，740
- 删除
  - 通过 REST Web 服务删除数据，767–768
  - 从数据库中删除不需要的列，727
- DeliveryService 项目，493
- Dequeue 方法，416
- 派生类。另请参阅 类
  - 从基类创建，310
  - 中的方法，295
- 《设计模式：可复用面向对象软件的基础》，500
- 设计视图窗口
  - 在其中显示窗体，41
  - Visual Studio 2022，27–36, 672
  - 放大和缩小，54
- 析构函数与终结器，342
- 开发者模式，启用，xxx
- 开发者模式，与图形应用程序一起使用，26
- Dictionary<TKey, TValue> 集合类，446, 453–454
- dir 命令，运行，5, 7
- Dispatcher 对象，603–604
- dispatch-nnnnn.txt 文件，打开，493
- 调用 dispatch 方法，346–347
- Dispose 方法。另请参阅 异步释放
  - 从终结器中调用，349–350
  - 目的，348
  - 与线程安全，357–358
- DistanceTo 方法，194
- Distinct 方法，524
- divideValues 方法，66
- 除算 (/) 运算符，59
- DLL（动态链接库），5。另请参阅 System.Runtime.dll 程序集
- do 语句，编写，142–150
- doAdditionalProcessing 方法，623, 633
- doAuditing 方法，506
- 文档大纲窗口，显示，63
- doFirstLongRunningOperation 方法，605
- 美元符号 ($)，与字符串一起使用，60
- doMoreAdditionalProcessing 方法，623
- doShipping 方法，507
- dotnet run 命令，使用，6
- double 数据类型，50
- double 关键字，类型和结构，237
- 双引号 ("), 129
- double 变量，初始化，195
- doWork 方法，244, 526
- DoWorkWithData 方法，101
- 绘图板窗口，打开，328, 380
- DrawingShape 抽象类，331–335
- 代码中的重复，避免，329

## E

- 省略号字符，41
- else 语句，116, 123
- 封装
  - 使用方法实现，366–367
  - 目的，182
- Entity Framework，732
  - DbContext 类，732
  - 映射层，728
  - SQL SELECT 命令，728
  - 使用，770
  - 与关系数据库一起使用，718
  - 版本可用性，731
- 实体模型，创建，728–734, 770
- 枚举图标，IntelliSense，17
- Enumerable 类，System.Linq 命名空间，522–523
- 可枚举集合
  - 从中筛选行，534
  - 从中投影字段，534
- 枚举集合，469–470。另请参阅 集合
- 枚举变量
  - 分配给变量，249
  - 声明，249
  - 可空版本，232
- 枚举
  - 选择文本值，233
  - 选择基础类型，233–236
  - 创建和使用，234–236
  - 声明，231, 249
  - 使用，232
- 枚举器。另请参阅 IEnumerable 接口
  - 添加到 Tree<TItem> 类，480–481
  - 为 Tree<TItem> 类定义，479–480
  - 实现，470–474, 477–482
  - 作为指针，470
  - 测试，476–477, 481
- Equality 方法，548
- 等号 (=) 赋值运算符，49, 112
- 等于 (==) 运算符，112–113
- 相等和关系运算符，112–113
- 相等运算符，重写，547–550
- 等值连接，LINQ 中的支持，524
- 错误列表窗口，显示，19, 548
- 错误，发生，154
- 错误和异常，概述，153
- 事件图标，IntelliSense，17
- EventArgs 参数，504
- 事件
  - 添加到 CheckoutController 类，505–510
  - 声明，501, 511
  - 引发，502–503, 512
  - 订阅，502, 511
  - 取消订阅，502, 512
  - 用户界面，503–504
  - 使用，504–510
  - 使用以启用通知，500–503
- 示例类
  - 定义类作用域，83
  - 与 IDisposable 接口，350
  - 使用枚举，232
- 异常家族，157
- 异常处理，Visual Studio 调试器，169
- 异常。另请参阅 OperationCanceledException 异常
  - 捕获，154–155, 157–158, 177
  - 筛选，158–163
  - 传播，163–164
  - 由任务引发，598
  - 抛出，170–175, 177
- 异常安全释放。另请参阅 异步释放
  - 带终结器的类，351–353
  - finally 块，346–347
  - 实现 IDisposable 接口，353–355, 362
  - 防止对象被释放，356–358
  - 验证对象释放，358–359
- Execute 方法，ViewModel，706–708
- Exists 方法，485
- 显式转换，551–552
- 表达式主体方法，定义，76–77, 109
- 表达式。另请参阅 检查的表达式
  - 捕获，172–173
  - 比较值，132
  - 使用结合性求值，68–69
- 可扩展应用程序标记语言 (XAML)。另请参阅 XAML (可扩展应用程序标记语言)
- 扩展方法。另请参阅 方法
  - 创建，305–309
  - 为类型定义，310
  - 图标，17
  - 与 LINQ，517
  - 与 BinaryTree 一起使用，525–529
- 提取方法向导，97。另请参阅 方法

## F

- 阶乘，计算，98–100
- 工厂场景。另请参阅 自动化工厂场景
- 失败的操作，重试，740
- 贯穿，停止，126
- 故障任务，与继续一起使用，596。另请参阅 任务
- FFT (傅里叶变换)，633
- 字段名和属性，369
- 字段。另请参阅 共享字段
  - 使用方法隐藏，366–367
  - 从可枚举集合投影，534
  - 使用 Select 方法投影，518
  - 与变量，83–84
- 文件 I/O，612。另请参阅 I/O 操作
- FileOpenPicker 类，612
- FileProcessor 类，341–342
- 文件
  - 创建，5
  - 打开，137
- 筛选数据，523
- 终结器
  - 从中调用 Dispose 方法，349–350
  - 与析构函数相比，342
  - 建议，345
  - 与类一起使用，351–353
- 编写终结器，340–342, 361
- finally 块
  - 使用，175–177, 506
  - 与异常安全释放一起使用，346–347
- 查找和替换命令，55
- Find 方法，459, 485
- FindCustomerAsync 方法，764–765
- FindCustomers 方法，745
- FinishFolding 方法，500
- 防火墙设置，Azure SQL 数据库服务器，723
- 先进先出结构，413–414
- float 数据类型，50
- float 关键字，类型和结构，237
- 文件夹，创建，714–719
- for 语句，编写，140–142
- foreach 循环，与分组数据一起使用，520
- foreach 语句
  - 计算 pi，633
  - 从 BinaryTree 检索数据，528
  - 与数组一起使用，256–257, 469
  - 与迭代器一起使用，479
  - 与 List<T> 集合一起使用，447
- 窗体术语，与应用程序一起使用，28
- FormatException 类型，155, 157, 160
- 窗体。另请参阅 Windows Forms 应用
  - 在设计视图中显示，41
  - 在其中拖动控件，33
- Fortran，更新，xxv
- 正斜杠 (//)，用于注释，24, 39。另请参阅 注释代码
- 傅里叶变换 (FFT)，633
- Frame 对象，创建，39
- C# 作为自由形式语言，46
- Func<T, ...> 和 Action<T, ...> 委托类型，486
- 函数指针与委托，485
- 函数与方法，4

## G

- Gamma, Erich，500
- 垃圾回收。另请参阅 对象
  - 强制，361
  - 功能，344–345
  - 使用，343–344, 351
  - GC 类，357
  - 生成图方法存根向导，使用，86–89, 109。另请参阅 方法
- generateGraphDataAsync 方法，569, 573–574, 578–579, 585, 593
- generateGraphDataAsync 方法，607–608
- 泛型类
  - 二叉树，420–423
  - Tree<TItem>，426–433
- 泛型接口和变体
  - 逆变接口，441–443
  - 协变接口，440–441
  - 概述，438–440
- 泛型方法。另请参阅 方法
  - 创建，433–434, 444
  - InsertIntoTree，434–436
- 泛型类型，使用，444
- 泛型
  - 与约束，419
  - 与泛化类相比，419
  - 与 object 类型的问题，413–416
  - 解决方案，417–418
  - 用于构建二叉树类，423, 426–433
- 手势，UWP 应用，643
- get 访问器，实现，406–407
- get 和 set 关键字，与属性一起使用，368
- GetCachedValue 辅助方法，缓存旁路模式，613
- GetCustomers 方法，739–740
- GetDataAsync 方法，756–757, 765
- GetEnumerator 方法，470, 478
- GetHashCode 方法，重写，548
- 全局唯一标识符 (GUID)，492
- Grade 类，385
- Grade 结构，388–389
- GraphDemo 单线程应用程序，566–571
  - 异步方法，606–608
  - 取消功能，584–589
  - 修改为使用 Task 对象，573–576
- 图形应用程序
  - 添加代码，40–43
  - 创建，24–36
  - .NET MAUI (多平台应用程序用户界面)，43
  - UWP (通用 Windows 平台) 应用，37–39
  - Windows Forms 应用，43
  - WinUI3，42
  - WPF (Windows Presentation Foundation)，43
- 图形用户界面 (GUI)，3
- 大于 (>) 运算符，113
- 大于或等于 (>=) 运算符，113
- Grid 控件
  - 用于实现表格布局，659–667
  - 与 Visual State Manager 一起使用，669–670
  - Grid.Row 属性，添加到 TextBlock 控件，662
- GroupBy 方法，520, 528
- 分组数据，519–521, 523
- GUI (图形用户界面)，3
- GUID (全局唯一标识符)，492

## H

- 硬盘空间要求，xxix
- HashSet<T> 集合类，455–457
- Haskell 编程语言，458
- HeaderStyle，添加，679
- 堆和栈，使用，219–221
- "Hello World" 应用程序
  - 构建，3–6
  - 使用 .NET CLI 工具，6–9
- Hello YourName! 消息，显示，14–21
- HelloUWP 命名空间，38–39
- HelloWorld2.csproj 文件，8
- Helm, Richard，500
- 辅助方法，97–100
- 十六进制表示法，将整数值指定为，410
- 山爬算法，Windows 运行时 (WinRT)，563
- Horse 类，329
- Hour 结构，539–540, 542–543, 552
- HTTP DELETE 请求，处理，740
- HTTP POST 请求，响应，740
- HTTP PUT 请求，发送，740
- HttpClient 对象，创建和初始化，756





## I

- IAsyncOperation 接口, 612

- IAsyncResult 设计模式, 614–615

- IColor 接口, 定义, 320–322

- ICommand 接口, ViewModel, 706

- IComparable<T> 接口, 471–472, 475, 480, 526

- IDE (交互式开发环境), 3

- REST Web 服务中的幂等性, 768

- 标识符, 使用, 45–46

- IDisposable 接口
  - 实现, 353–355
  - 与 using 语句, 347–350

- IDraw 接口, 定义, 320–322

- IEnumerable 接口。另请参阅枚举
  - 与 IEnumerator 的比较, 470
  - 实现, 470, 475–477
  - 与 LINQ, 515

- IEnumerator<T> 接口, 473

- if 语句
  - 意外赋值, 117
  - 嵌套, 118–123
  - 使用, 116–123, 132, 136
  - 编写, 119–123

- 不可变属性, 创建, 382

- 不可变类型, 创建和实例化, 394

- 隐式转换, 551

- 隐式类型的局部变量, 声明, 70–71。另请参阅变量

- 重要项目, 说明, xxviii

- 递增运算符, 声明, 542

- 递增和递减, 134

- 递增变量, 69–70, 72

- 索引访问器, 400–401

- 索引器。另请参阅接口索引器
  - 与数组的比较, 395, 401–403
  - 二进制值, 396–398
  - 调用, 407–409
  - 为类创建, 410
  - 为结构创建, 410
  - 在接口中定义, 410
  - 特性, 400
  - 实现, 411
  - 在接口中, 403–404
  - 与运算符, 538
  - 概述, 395
  - 属性和数组, 402
  - 解决问题, 398–400
  - 在 Windows 应用程序中使用, 404–410
  - 编写, 406–407

- 不等（`!=`）运算符, 112–113

- 无穷大值, 61

- 继承
  - 类赋值, 293–295
  - 调用基类构造函数, 292–293
  - 调用基类构造函数, 310
  - 声明方法, 295–296
  - 声明重写方法, 297–298, 310
  - 声明虚方法, 296–297, 310
  - 扩展方法, 305–310
  - 类层次结构, 301–305
  - 与接口, 330
  - 概述, 289–290
  - 受保护访问, 300–305
  - System.Object 类, 292
  - 使用, 290–292
  - 虚方法和多态, 298–299

- 初始化变量, 211

- INotifyPropertyChanged 接口, Customer 类, 696–699

- InsertIntoTree 方法
  - 测试, 436
  - 编写, 434–436

- 实例方法, 编写和调用, 194–196

- `int`, 引用最小值, 165

- `int` 数据类型, 50

- `int` 关键字, 类型和结构, 237

- `int` 类型, 396

- `int` 变量类型, 49。另请参阅长整型

- Int32 方法, .NET 库, 59

- Int32 结构, 399–400

- 整数运算, 检查和未检查, 165–168, 177

- 整数值, 以二进制或十六进制显示, 410

- Intel, 560

- IntelliSense, 15–17, 195

- 交互式开发环境 (IDE), 3

- 接口图标, IntelliSense, 17

- 接口索引器, 实现, 411。另请参阅索引器

- 接口属性。另请参阅属性
  - 声明, 375–381
  - 实现, 393

- 接口。另请参阅类
  - 声明, 338
  - 在其中声明属性, 393
  - 定义, 312–313, 318, 320–328
  - 显式实现, 316–317
  - 扩展, 318
  - 使用其处理版本控制, 318–319
  - 匈牙利命名法, 313
  - IDraw 和 IColor, 320–322
  - 实现, 313–314, 338
  - 其中的索引器, 403–404
  - 与继承, 330
  - 从中继承, 314
  - 概述, 311–312
  - 减少编码错误, 314
  - 通过其引用类, 314–315
  - 限制, 313, 319–320
  - Square 和 Circle 类, 322–328
  - 使用, 315

- Internet 连接要求, xxx

- InvalidOperationException, 172

- I/O 操作, 等待完成, 600。另请参阅文件 I/O

- `is` 运算符
  - 使用, 224
  - 在模式匹配中使用, 115

- IsCardAlreadyDealt 方法, 464

- IsSearching 属性, 763

- IStoreWrapper<T> 接口, 440

- 迭代器, 使用以实现枚举器, 477–481

- IWrapper<T> 接口, 439–440

## J

- 交错数组, 创建, 261–271, 276

- Johnson, Ralph, 500

- `join` 运算符, 使用, 524

- 连接数据, 521–522

## K

- 键盘快捷键
  - 快速查找对话框, 55
  - Visual Studio 调试器, 91–92
  - 在设计视图中缩放, 54

- 关键字, 识别, 46–47

- Knuth, Donald E., 420

## L

- Lambda 表达式
  - 与匿名方法, 461
  - 主体, 459–460
  - 与委托, 499–500
  - 形式, 460–461
  - Lambda (`=>`) 运算符, 459

- 语言集成查询 (LINQ)。另请参阅 PLINQ (并行 LINQ)
  - 聚合数据, 519–521
  - 注释掉代码块, 531
  - 数据存储, 515
  - 与延迟求值, 530–533
  - 等值连接, 524
  - on 子句中的表达式, 524
  - 筛选数据, 518–519
  - 分组数据, 519–521
  - 连接数据, 521–522
  - 排序数据, 519–521
  - 概述, 513–514
  - 查询运算符, 522–524
  - 在 Tree<TItem> 对象中查询数据, 525–530
  - 选择数据, 516–518
  - 汇总信息, 524
  - 在 C# 应用程序中使用, 514–516

- 大型方法, 97–100

- 布局, 使用 Visual State Manager 进行调整, 667–674

- 左移 (`<<`) 运算符, 397–398

- Length 属性, 与数组一起使用, 256

- 小于 (`<`) 运算符, 113

- 小于或等于 (`<=`) 运算符, 113

- 轻量级结构, 实现, 388–392

- LinkedList<T> 集合类, 446, 449–450

- LINQ 查询
  - 强制结果, 535
  - 并行化, 639
  - 对集合并行化, 616–618
  - 并行化以连接集合, 619–621

- List<T> 集合类, 446–449, 485

- 字面量值, 49

- 局部作用域, 定义, 83

- 局部变量。另请参阅未赋值的局部变量

- 锁定数据, 625

- 锁
  - 线程安全和 Dispose 方法, 357–358
  - 用于序列化方法调用, 638

- 逻辑 AND (`&&`) 运算符, 113–114

- 逻辑 OR (`||`) 运算符, 113–114

- `long` 数据类型, 50

- 长整型, 50。另请参阅 `int` 变量类型

- `long` 关键字, 类型和结构, 237

- 循环, 嵌套, 135

## M

- Main 方法
  - 数组参数, 258
  - 与异步方法, 604
  - 调用 doWork 方法, 189
  - 使用, 9

- MainPage 类, 509

- MainPage 构造函数, 704

- MainPage 窗体, 显示和激活, 39

- MainPage.xaml.cs, 显示, 37

- Mammal 类, 291–299

- ManualResetEventSlim 类, 626

- Math 类, 183, 197, 199

- MathOperators 应用程序, 在其中执行计算, 63–66

- MathOperators 应用程序, 61–62, 67

- 内存分配和效率, 613–614。另请参阅计算机内存

- 方法调用, 使用锁序列化, 638

- 方法定义, 查看, 105

- 方法图标, IntelliSense, 17

- 方法签名, 说明, 295

- methodName, 74, 78

- 方法。另请参阅抽象类; 扩展方法; 提取方法向导; 生成方法存根向导; 泛型方法; 重写方法; 语句; 摘要方法; 虚方法; Visual Studio 调试器
  - 接受参数, 288
  - 调用语法, 77–80
  - 调用, 109
  - 构造函数作为方法, 186–187
  - 声明, 74–75, 109, 295–296
  - 在派生类中, 295
  - 与封装, 366–367
  - 说明, 73
  - 表达式主体方法, 76–77
  - 查找, 458–460
  - 与函数的比较, 4
  - 在类中定位, 56
  - 嵌套, 97–100
  - 带可选参数, 104–108
  - 重写, 84
  - 重写与隐藏的比较, 297
  - 传递参数, 215
  - 用属性替换, 376–380
  - 返回类型和 void, 74
  - 从中返回数组, 258
  - 从中返回数据, 75
  - 从中返回值, 80–82, 109
  - 指定调用语法, 77–80
  - 为任务指定, 597
  - 逐过程和跳出, 109
  - 语法, 74
  - 元组, 80–82
  - 与 `var` 关键字, 74
  - 其中的变量, 185
  - 编写, 85–89

- Microsoft IntelliSense, Visual Studio 2022, 15–17, 195

- Microsoft .NET 和多任务。另请参阅任务
  - 概述, 561
  - 任务, 线程和线程池, 562–563

- Microsoft Press, 联系, xxv

- Microsoft Windows 平台, 重要性, xxvi

- Min 方法, 与 params 数组一起使用, 279–280

- 模型和视图, 之间的通信, 702

- 模型-视图-视图模型 (MVVM) 模式, 实现, 687–688

- Moore, Gordon E., 560

- 摩尔定律, 560–561

- More 按钮, 添加, 759–761。另请参阅按钮控件

- 更多信息项目, 说明, xxviii

- MoveNext 方法, 473–474

- 多核处理器, 兴起, 560–561

- 多维数组, 使用, 260–271

- 乘法 (`*`) 运算符, 59

- multiplyValues 方法, 66

- 多任务和并行处理, 559–560

- 使用 Microsoft .NET 进行多任务。另请参阅任务
  - 概述, 561
  - 任务, 线程和线程池, 562–563

- MVVM (模型-视图-视图模型) 模式, 实现, 687–688

- MyFileUtil 应用程序, 259

- 命名空间
  - 与程序集, 23
  - 使用, 21–22

- NaN (非数字) 值, 61

- 缩小转换, 551

- 嵌套循环, 创建, 135

- 嵌套方法, 创建, 109

- 嵌套
  - if 语句, 118–123
  - 方法, 97–100

- .NET 类库
  - 集合类型, 446
  - 异常类, 170

- .NET CLI (命令行界面)
  - 生成和运行项目, 6–9
  - 创建控制台应用程序, 44

- .NET Framework, 11, 23, 625

- .NET 库
  - 与功能, 336
  - Int32 方法, 59

- .NET MAUI (多平台应用程序用户界面), 43

- `new` 关键字, 337

- 下一步和上一步按钮, ViewModel, 713–715

- NextCustomer 命令, ViewModel, 710–715

- NOT (`~`) 运算符, 397

- NOT (`!`) 运算符, 112, 114, 215

- 不等于 (`!=`) 运算符, 112–113

- 非数字 (NaN) 值, 61

- 记事本, 访问, 4

- 注释, 说明, xxviii

- 通知, 使用事件启用, 500–503

- NuGet 包管理器, AdventureWorksService, 731

- null 值和可空类型, 211–215, 229

- 可空类型, 属性, 214–215

- null 合并运算符, 213

- null 条件运算符, 212–214

- NullReferenceException 异常, 489

- 数字生成器, System.Random 类, 252

- 数值类型和无限值, 61

- 数值, 指定, 49–50。另请参阅值

## N

- 命名参数和参数, 100–108。另请参阅参数

- 命名运算符, 699

- 命名空间图标, IntelliSense, 17





## O

- 对象初始化器，使用，386–387
- object 关键字，221, 237
- 对象类型和泛型，413–416, 438
- ObjectComparer 对象，442
- 对象。另请参阅垃圾回收
  - 绑定和数据值，716
  - 将控件属性绑定到，716
  - 安全转换，230
  - 与类相比，183
  - 创建，189–194, 201, 339
  - 创建对...的引用，343
  - 解构，196–197
  - 启用以通知绑定，716
  - 垃圾回收器，343–345
  - 使用属性进行初始化，383–387, 394
  - 使用泛型类型实例化，444
  - 管理...的生存期，343
  - 防止被释放，356–358
  - 建议，345
  - 验证...的释放，358–359
  - 编写终结器，340–342
- 确定按钮，编写代码，40–42
- okClick 方法，添加到 MainPage 类，40–41
- OnPropertyChanged 方法，697
- 打开文件，137
- OperationCanceledException 异常，592–594。另请参阅异常
- 运算符对，定义，543–544
- 运算符优先级和结合性，总结，114–115
- 运算符。另请参阅转换运算符；对称运算符
  - 结合性，538
  - 在结构和类中比较，542–543
  - 复合赋值求值，541
  - 约束，538
  - 实现，544–547, 556
  - 自增和自减，542
  - 与索引器，538
  - 重载，539–540
  - 优先级，537
  - 语义，537
  - 对称，540–541
  - 理解，537–538
- 可选参数，使用，100–108
- optMethod 方法，103
- OR (|) 运算符，397
- OR (||) 运算符，113–114
- OrderingByDescending 方法，519
- 对数据排序，519–521, 523
- out 和 ref 参数，使用，215–218
- out 参数
  - 创建，216–218
  - 将参数传递给，229
- 溢出检查，Visual Studio 2022，165
- OverflowException，出现，169, 551
- 重载运算符，539–540
- 重载
  - 方法，84
  - 与参数数组，277–278
- override 关键字，337
- 重写方法，声明，297–298, 310。另请参阅方法

## P

- Parallel 类
  - 避免使用，580–581
  - 用于抽象任务，576–580
- Parallel LINQ (PLINQ)。另请参阅异步方法；LINQ (Language Integrated Query)
  - 取消查询，621
  - 与声明性数据访问，616
  - 性能和集合，616–621
- 并行处理和多任务，559–560
- 并行任务。另请参阅任务
  - 计算圆周率，634–636
  - 循环迭代，597
  - 语句序列，597
- Parallel.For 和 Parallel.ForEach，取消，589
- 并行性
  - 使用 Task 类实现，566–576
  - 增加，580
- 并行化
  - 声明性数据访问，616–621
  - LINQ 查询，639
- ParallelPI 方法，636
- ParallelTest 方法，624–632
- 参数数组。另请参阅数组
  - 数组参数，278–279
  - 与 Console.WriteLine 方法，282
  - 与可选参数相比，286–288
  - 与重载，277–278
  - 使用，277
- 方法声明中的 parameterList，74
- 参数
  - 包含类型的，539
  - 与命名参数，100–109
  - 命名参数，539
  - 按名称指定，102
- Parameters 解决方案，打开，208
- params 数组
  - 声明，279–281
  - 使用，283–285
  - 编写，283–284
- params object[]，使用，281–282
- 圆括号 (())
  - 匹配，17
  - 术语，68
  - 用...括起表达式，524
- 分部类，188。另请参阅类
- Pass.Reference 方法，211
- 密码，保护，734
- 模式匹配
  - 与属性，380–381
  - 将 switch 表达式与...一起使用，129–131
  - 使用，115
- 性能和 LINQ，616–621
- 性能分析器，Graph Demo 单线程应用程序，571–573
- Person 类，272
- Person 对象，数组，272
- Person 结构体，437, 458–459, 485
- 电话簿应用程序，405
- 圆周率，计算，629–636
- Math 类中的 Pi 字段，197
- PickMultipleFileAsync 方法，612
- PickSingleFileAsync 方法，612
- 像素 (px) 后缀，32
- PlayingCard 类，264
- PLINQ (Parallel LINQ)。另请参阅异步方法；LINQ (Language-Integrated Query)
  - 取消查询，621
  - 与声明性数据访问，616
  - 性能和集合，616–621
- PLINQ 查询
  - 取消，621
  - 在...中启用取消，639
- plotButton_Click 方法，567, 574, 586, 606, 608
- plotXY 方法，569
- 加号 (+)，在书中的含义，xxix
- Point 类，191–192, 196, 200
- 指针
  - 作为枚举器，470
  - 与内存管理，437–438
  - Span<T> 类型，437–438
  - 与不安全代码，227–228
- pointsList 集合，636–637
- Polygon 类，386
- 多态性和虚方法，298–299
- POST 按钮，744
- POST 请求，768
- PostCustomer 方法，740
- 运算符优先级，67–68, 72, 537–538
- 谓词，查找，458–460
- 前缀和后缀，70
- 上一页和下一页按钮，视图模型，713–715
- PreviousCustomer 命令，ViewModel，710–715
- 原始数据类型
  - 显示值，51–58
  - 概述，50, 205
  - 未赋值的局部变量，51
  - 在代码中使用，53–58
- PriorityQueue<TElement, TPriority> 集合类，446, 451–452
- private 和 static 关键字，编写，201
- 私有字段，实例方法，194
- private 关键字，337
- 处理器要求，xxix
- Program 类，189
- Program.cs，解决方案资源管理器，8–9, 14, 209–210
- 编程语言，更新，xxv
- 程序
  - 使用 Visual Studio 2022，14–21
  - 编写，3–9
- 项目文件，示例，5
- 项目
  - 添加，495
  - 使用 .NET CLI 生成和运行，6–9
  - 在...中定位项，55
  - 打开，52
- 属性。另请参阅自动属性；接口属性；只读属性；带属性的记录；只写属性
  - 可访问性，372
  - 数组和索引器，402
  - 声明，368
  - 在接口中声明，393
  - 表达式体成员，369
  - 与字段名，369
  - getter 和 setter，367–368
  - 实现，376
  - 修改 set 访问器，697
  - 概述，367–370
  - 与...模式匹配，380–381
  - 与公共字段，381
  - 只读，371
  - 读写，370, 393
  - 用...替换方法，376–380
  - 限制，373
  - 模拟赋值 (=) 运算符，538
  - 在解决方案资源管理器中，14
  - 与类型，378
  - 使用，370, 374, 376–380
  - 用于初始化对象，383–387, 394
  - 只写，371–372, 393
- 控件属性，绑定到对象属性，716
- 受保护访问，300–305
- protected 关键字，337
- public 和 private 关键字，使用，184–186, 300
- 公共构造函数，使用，186–187
- 公共字段和属性，381
- public 关键字，337
- PUT 按钮，744
- PUT 请求，768
- PutCustomer 方法，740
- 像素 (px) 后缀，32
- 勾股定理，使用，195

## Q

- QBF (Query By Forms)，761–762
- 查询运算符
  - 使用，522–524
  - 与 BinaryTree 一起使用，529–530
- 在 Tree<TItem> 对象中查询数据，525–530
- Queue 类，413–417
- Queue<T> 集合类，446, 450–451
- 快速查找对话框，显示，55
- 快速监视对话框，访问，161

## R

- 半径，声明为私有字段，184–185
- RAM 要求，xxix
- 读取访问，共享，640
- ReaderWriterLockSlim 类，626–627
- ReadLine 方法，87
- 只读属性，371。另请参阅属性
- 声明读写属性，370, 393
- 记录类型，定义和使用，390–392
- 带属性的记录，实现轻量级结构，388–392。另请参阅属性
- ref 和 out 参数，使用，215–218
- ref 参数
  - 创建，216
  - 将参数传递给，229
  - 使用，208–211, 217–218
- 引用类型变量，复制，229
- 引用类型
  - 作为数组，259
  - 作为类，206
  - 复制，207–208
- 引用变量，初始化，211
- 引用，解决方案资源管理器，14
- 反射和相等运算符，547
- 关系和相等运算符，112–113
- 关系数据库
  - ...中的表，522
  - 与 Web 服务，718
- 余数运算符，60
- remainderValues 方法，66
- RenderTransform 属性，681
- requestPayment 方法，494
- 资源管理
  - 释放方法，346
  - Dispose 方法和终结器，349–350
  - 异常安全释放，346–347
  - 概述，345
  - using 语句和 IDisposable 接口，347–348
- 资源，释放，361
- 响应时间，问题，599
- 响应能力，改进，559
- REST Web 服务。另请参阅 UWP 应用；Web 服务
  - 访问 URL，735
  - 添加控制器，736–737
  - 向...添加数据项，770
  - 创建和使用，770
  - 创建和使用，735–744
  - 数据管理，767–768
  - 删除数据，767–768
  - 与实体模型，770
  - HTTP 协议，735
  - ...中的幂等性，768
  - 插入数据，767–768
  - 发布为 Azure API 应用，770
  - PUT 请求，768
  - 远程访问，770
  - 从...检索数据，770
  - 更新数据，767–768, 770
- 方法调用中的 result = 子句，78
- RetrieveInOrder 方法，与类一起使用，311
- RetrieveValue 辅助方法，Cache-Aside 模式，613
- return 语句
  - 添加到 DistanceTo 方法，195
  - 与方法一起使用，74
  - 与 switch 语句，126
- 方法声明中的 returnType，74
- 行，从可枚举集合筛选，534
- 使用 run 命令，6
- 与 do 语句一起使用 运行到光标，147
- 运行语句，151




- ShowAsync() 方法，41
- showStepsClick 方法，145
- 单引号 ('), 129
- .sln 后缀，52
- slow 方法，601, 604
- 解决方案资源管理器窗格，Visual Studio 2022，13–14
- 解决方案 'TestHello'，解决方案资源管理器，13
- 解决方案，加载，52
- SortedList<TKey, TValue> 集合类，446, 454–455
- 排序和搜索数据，437
- Span<T> 类型，437–438
- SQL（结构化查询语言），514
- SQL SELECT 命令，Entity Framework，728
- 正方形，计算面积，629–630
- Square 和 Circle 类
  - 访问成员，340
  - 修改，334–335
  - 测试，326–328
  - 与接口一起使用，322–326
- 方括号 ([])
  - 术语，68
  - 与数组一起使用，252
- 堆栈和堆，使用，219–221
- Stack<T> 集合类，446, 452–453
- 语句作用域，理解，142
- 语句。另请参阅 方法
  - 与不同值关联，132
  - break，143
  - continue，143
  - do，142–150
  - 执行，151
  - for，140–142
  - 使用块分组，117–118
  - 概述，45–46
  - 运行，151
  - while，135–140
- 静态类，理解，199
- 静态字段，声明和访问，204
- static 关键字，用于定义方法，208
- 静态成员，编写，200–202
- 静态方法和数据
  - 概述，197–198
  - 共享字段，198
  - 静态类，199
  - 静态字段，199
  - static using 语句，200–202
  - 静态方法，调用，200–202, 204
- 静态属性，声明，371
- static using 语句，200–202
- 逐语句执行，与 do 语句一起使用，148–150
- 逐过程执行方法。另请参阅 Visual Studio 调试器
- 显示步骤，147
- Stopwatch 类型，568
- string 数据类型，50
- 字符串插值，60, 72
- string 关键字，类型和类，237
- string 类型，206
- 字符串，读取字符，126–129
- Struct 图标，IntelliSense，17
- struct 关键字，使用，237, 240
- 结构，== 和 != 运算符，547
- 结构类型
  - 创建和使用，242–245
  - 声明，249
- 结构变量
  - 复制，245–247
  - 声明，240, 249
  - 初始化为值，249
  - 可空版本，240
- 结构化查询语言 (SQL)，514
- 结构
  - 与类相比，238–240
  - 声明，237–238
  - 处理大型结构，248
  - 初始化，240–245
  - 与运算符，238
  - 类型，236–237
  - 使用，238
- 结构和类，比较行为，246–247
- 样式，应用到 UI，674–685
- 减 (-) 运算符，59
- subtractValues 方法，66
- 汇总函数，调用，524
- 汇总方法，与 Select 方法一起使用，520–521。另请参阅 方法
- 支持和勘误表，xxxv
- Swagger 生成器，733–734

## T

- switch 表达式，与模式匹配一起使用，129–131
- switch 语句，使用，124–129, 225–226
- 对称运算符，创建，540–541, 553。另请参阅 运算符
- 同步，取消，627–628
- 同步基元，协调任务，625–627
- 同步
  - 访问共享资源池，640
  - 并发访问数据，621–624
  - 任务和实现线程安全访问，640
  - 线程等待事件，640
- 同步 I/O 反模式，600
- 语法，定义，46
- System 命名空间，22
- 系统要求，xxi–xxx
- System.Array 类，256, 469
- System.Collections.Generic 命名空间，418, 442, 445
- System.Console 类，23
- System.Diagnostics.Stopwatch 对象，watch 变量，568
- System.IComparable 和 System.IComparable<T> 接口，424–425
- System.Linq 命名空间，Enumerable 类，522–523
- System.Numerics 命名空间，Complex 结构，544–547
- System.Object 类，221, 292
- System.Random 类，252
- System.Runtime.dll 程序集，23。另请参阅 DLL（动态链接库）
- System.Threading 命名空间，625
- 表格布局，使用 Grid 控件实现，659–667
- TabularHeaderStyle 样式，680
- Task 类
  - 功能，562
  - 用于实现并行性，566–576, 622
- 任务异常，使用 AggregateException 类处理，594–596
- 任务列表窗口，使用，208
- Task 对象
  - 增加 CPU 使用率，576
  - 与 GraphDemo 应用程序一起使用，573–576
- Task 类型，使用，601
- Task<Result> 类，609
- TaskContinuationOptions 类型，565
- TaskCreationOptions 枚举，564–565
- 任务。另请参阅 已取消的任务；协作式取消；出错的任务；多任务处理
  - 使用 Microsoft .NET；并行任务
  - 使用 Parallel 类取消，576–580
  - 取消令牌，582–584
  - 确认取消，588–589
  - 控制，563–565
  - 协作式取消，582–594
  - 创建，563–565
  - 创建和运行，597
  - 创建延续，564
  - 显示状态，590–592
  - 启用取消，598
  - 处理异常，598
  - 内存分配和效率，613–614
  - 运行，563–565
  - 调度，564
  - 指定方法，597
  - 用于协调的同步基元，625–627
  - 用于线程安全访问的同步，640
  - 线程和 ThreadPool，562–563
  - 等待完成，597
- TemperatureMonitor 类，502
- TestHello，解决方案资源管理器，14, 22
- 文本文件查看器，创建，136
- TextBlock 控件
  - Grid 行属性，662
  - 与 TextBox 控件相比，30, 32, 34
  - 与可视状态管理器一起使用，671
- TextBox 控件
  - 数据绑定，704–705
  - 使用，601
  - 与可视状态管理器一起使用，671
- UWP 应用，651–657

## U

- 线程安全
  - 添加到集合类中的方法，629
  - 与 Dispose 方法，357–358
- 线程。另请参阅 异步方法
  - 与垃圾回收，344–345
  - 使等待事件，640
  - 同步，640
  - 与 ThreadPool，562–563
  - 用于计算 pi，631–634
- 线程安全集合，636。另请参阅 集合类
- Thread.Sleep 方法，582
- throw 和 switch 语句，126
- 抛出异常，使用，174–175
- 波浪号 (~)，与终结器一起使用，341
- Time 结构，238–241
- 提示，说明，xxviii
- 标题 ComboBox 控件，实现数据绑定，700–701
- // TODO: 注释，190, 208, 307–308, 617, 619–620。另请参阅 注释代码
- 工具箱，显示和隐藏，31
- ToString 方法，243–244, 268, 296, 312, 390, 525
- Tree<TItem> 类
  - 添加枚举器，480–481
  - 创建，426–430
  - IEnumerable<TItem> 接口，475–476
  - 测试，430–433
  - 与迭代器一起使用，479–481
- Tree<TItem> 对象，查询其中的数据，525–530
- TreeEnumerator 类，创建，470–474
- 三角形，建模，383–385
- Triangle 公共类，383–384
- try 块
  - 计算 pi，632–633
  - 编写，154–155, 592–593
- try/catch 语句块，159–163, 506。另请参阅 捕获异常
- 元组和方法，80–82
- 类型推断和 new 运算符，184
- UI（用户界面）
  - 应用样式，674–685
  - 创建，29–36
  - 错误报告，752–755
  - 长时间运行的操作，752–755
  - 更新，766–767
  - 为 ViewModel 更新，766–767
  - 窗口，28
- uint 关键字，类型和结构，237
- 通用 Windows 平台 (UWP)
  - 设备系列，642
  - WinUI 3.0 和 Win32 API，642
- ulong 关键字，类型和结构，237
- 一元运算符，69, 538
- 未赋值的局部变量，51
- 未处理的异常，155–156, 159–163, 173–174
- 用户界面 (UI)
  - 应用样式，674–685
  - 创建，29–36
  - 错误报告，752–755
  - 长时间运行的操作，752–755
  - 更新，766–767
  - 为 ViewModel 更新，766–767
  - 窗口，28
- 用户定义的转换运算符，552
- 用户界面事件，503–504
- ushort 关键字，类型和结构，237
- using 指令
  - 说明，22–23
  - 与 IDisposable 接口，347–348
  - static 关键字，200–202
  - 线程安全和 Dispose 方法，358
- ViewModel，708
- Util 类，279
- Utils.Sum 方法，测试，285
- UWP（通用 Windows 平台）
  - 设备系列，642
  - WinUI 3.0 和 Win32 API，642
- UWP 应用。另请参阅 Adventure Works Customers 应用；REST Web 服务；Web 服务
  - 调整布局，667–674
  - 向视图添加按钮，713
  - 向 ViewModel 添加命令，706–715
  - 添加 More 按钮，759–761
  - AdventureWorks REST Web 服务操作，736–744
  - AdventureWorks Web API 项目，729–730
  - 向 UI 应用样式，674–685
  - Azure SQL 数据库服务器，719–724
  - 使用空白应用模板构建，645–649
  - 支持的功能，645
  - 连接到，719–723
  - 与控制台应用相比，96
  - 创建，44, 686
  - 创建实体模型，728–734
  - 创建 ViewModel，702–706
  - 自定义样式，686
  - Customers 实体模型，730–734
  - 数据绑定，672, 688–694, 699–701
  - 将 Web 服务部署到云，746–751
  - 显示客户，759–761
  - 显示数据，688–694
  - 增强搜索，745–746
  - 检查，37–39
  - 功能，xxvi, 643–645
  - 表单因素和方向，661–665
  - 手势，643
  - 实现增强搜索，745–746
  - 生命周期，643–644
  - 模型-视图-视图模型模式，687–688
  - nameof 运算符，699
  - 概述，641–642
  - Package.appxmanifest 文件，644
  - 打包，644
  - 页面，28
  - 部分类，188
  - 删除不需要的列，724–728
  - REST Web 服务，735–751
  - 受限操作，644
  - 检索客户块，744–745
  - 从数据库检索数据，717–728
  - 在调试模式下运行，36
  - 可缩放用户界面，649–659, 686
  - 搜索数据，761–767
  - 在其中创建的结构，388
  - 使用 Grid 控件的表格布局，659–667
  - 测试，666–667
  - 上传以使用 Web 服务，752–761
  - 上传到 Windows Store，644
  - 用户界面，686
  - Visual Studio 管理器，667–674
  - Windows 运行时，336

## V

- 值参数，使用，208–211
- 值类型变量，复制，205–211, 229
- 值类型，说明，205
- 值。另请参阅 数值
  - 分配给变量，132, 216
  - 装箱和取消装箱，230
  - 更改变量的值，133–134
  - 用于表达式的比较，132
  - 确定等效性，132
  - 从方法返回，80–82, 109
  - 在变量中，48, 72
- ValueTask 泛型类型，614
- var 关键字
  - 与方法，74
  - 与 LINQ 一起使用，518
- 变量。另请参阅 隐式类型的局部变量
  - 向其中添加金额，151
  - 与数组相比，251
  - 分配值，72, 132, 216
  - 驼峰命名法，48
  - 更改值，72, 133–134
  - 声明，48–49, 72, 206
  - 与字段，83–84
  - 标识为指针，227
  - 递增和递减，69–70, 72
  - 初始化，211
  - 在方法中，185
  - 命名，48, 369
  - 与作用域，82
  - 指定数值，49–50
  - 从中减去金额，151
  - 使用类型参数定义的变量，初始化，475
- Variant 类型，71
- Vehicles 解决方案，打开，301




- 显卡要求, xxx
- View 方法, 创建, 765
- ViewModel
  - 添加命令, 706–715
  - 浏览和搜索模式, 762–766
  - Command 类, 706–709
  - 控件, 702–709
  - 下一步和上一步按钮, 713–715
  - NextCustomer 命令, 710–715
  - PreviousCustomer 命令, 710–715
  - XAML 标记, 706
- 视图
  - 添加按钮, 713
  - 与模型, 702
  - virtual 关键字, 337, 375
  - virtual 方法, 另见 方法
    - 声明, 296–297, 310
    - 与多态, 298–299
  - Visual State Manager, 使用以适应布局, 667–674
  - Visual Studio 2022
    - 文件名后的星号 (*), 19
    - 生成和运行控制台应用程序, 18–21
    - 代码和文本编辑器窗口, 13
    - 配置项目对话框, 11–12
    - 控制台应用程序模板, 12–13
    - 控制台应用程序, 10–14
    - 控制台应用程序, 44
    - 设计视图窗口, 27
    - 错误列表窗口, 19
    - 图形应用程序, 25–28
    - Microsoft IntelliSense, 15–17
    - 溢出检查, 165
    - 概述, 9–14
    - 解决方案资源管理器窗格, 13–14, 20–21
    - 开始调试命令, 19
    - 用户界面, 29–36
    - UWP 应用, 44
    - 编写程序, 14–21
- Visual Studio Community 2022 要求, xxix
- Visual Studio 调试器. 另见 调试菜单; 方法
  - 修改代码, 94–96
  - 断点, 94
  - 计算阶乘, 98–100
  - 继续按钮, 93
  - 嵌套方法, 97–100
  - 重构代码, 96–97
  - 逐步执行方法, 89–93
  - Visual Studio 调试器, 使用进行异常处理, 169
- Vlissides, John, 500

## W

- Wait 方法, 与任务一起使用, 594, 602
- 等待操作, 取消, 640
- 监视变量, System.Diagnostics.Stopwatch 对象, 568
- Web 服务. 另见 REST Web 服务; UWP 应用
  - 生成, 718
  - 在 ASP.NET Core Web API 项目中创建, 735
  - DELETE 请求, 768
  - 部署到云, 746–751
  - POST 请求, 768
  - 与关系数据库, 718
  - 为其更新 UWP 应用, 752–761
  - 为其更新 UWP 应用, 752–761
- Where 方法, 与 LINQ 一起使用, 518–519
- where 运算符, 用于筛选数据, 523
- while 循环
  - 创建, 138–139
  - 改写为 for 循环, 141
  - 变量 if in, 135
- while 语句
  - 结构, 140
  - 编写, 135–140
- Wide World Importers 应用程序, 491–495
- 扩大转换, 551
- Windows 10 要求, xxix
- Windows 应用程序, 在其中使用索引器, 404–410
- Windows Forms 应用, 43. 另见 窗体
- Windows Presentation Foundation (WPF) 图形应用, 43
- Windows Runtime API, 异步方法, 611–613

## Windows Runtime (WinRT)

- Windows Runtime (WinRT)
- 兼容性, 336–337
- 山爬算法, 563
- 迭代策略, 563
- 概述, 641
- 任务和计划, 562
- WinUI3 图形应用程序, 42
- WPF (Windows Presentation Foundation)
  - 图形应用, 43
- WrappedInt 对象, 211
- Wrapper 结构, 402–403
- 写访问, 设为独占, 640
- WriteLine 函数, 4
- WriteLine 方法, 16–17
- 只写属性, 371–372, 378, 383, 393
  - 另见 属性
- 编写
  - 以及调用实例方法, 194–196
  - 检查表达式, 166–168
  - 检查语句, 166
  - 构造函数, 188–194
  - 转换运算符, 553–555
  - 以及创建对象, 189–194
  - do 语句, 142–150
  - 终结器, 340–342, 361
  - if 语句, 119–123
  - 索引器, 406–407
  - InsertIntoTree 方法, 434–436
  - 方法, 85–89
  - params 数组方法, 283–284
  - private 和 static 关键字, 201
  - for 语句, 140–142
  - 静态成员, 200–202
  - try 块, 592–593
  - try/catch 语句块, 159–163
  - while 语句, 135–140

## X

- XAML (可扩展应用程序标记语言), 28–29, 31, 33, 96
- XAML 标记
  - 下一步和上一步按钮, 714
  - UWP 应用, 647–648, 650, 652, 654–657, 662–665, 668–673, 675–676, 678–681, 685
  - ViewModel, 706
- XML 表示, 将字符映射到, 126–129
- XOR (^) 运算符, 398

