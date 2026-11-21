# Visual C# 2010 从入门到精通







What do you think of this book? We want to hear from you!

Microsoft is interested in hearing your feedback so we can continually improve our books and learning resources for you. To participate in a brief online survey, please visit:

www.microsoft.com/learning/booksurvey/

## 致谢

一个反复讲述的寓言是，负责涂刷福斯铁路桥（一座横跨爱丁堡以北福斯湾的大型维多利亚式悬臂桥）的工人们拥有终身工作。根据这个神话，他们需要花费数年时间才能从一端涂到另一端，涂完后又得重新开始。我不确定这是由于苏格兰天气的恶劣，还是所用油漆的敏感性，尽管我女儿坚持说，这仅仅是因为爱丁堡市议会成员尚未为桥梁决定他们真正喜欢的配色方案。我有时觉得这本书也有类似的特点。我刚完成一个版本并看到它出版，微软就会宣布另一个 Visual Studio 和 C# 的酷炫更新，我微软出版社的朋友就会联系我说：“你对下一版有什么计划？”然而，与涂刷福斯铁路桥不同，撰写这本书的新版本始终是一项愉快的任务，其创造性远比想出新的握刷方式要多。总有新奇的事物可学，创新的技术可探索。在本版中，我介绍了 C# 4.0 和 .NET Framework 4.0 的新功能，开发者会发现这些功能对于构建能够利用日益强大的硬件的应用程序非常宝贵。因此，尽管这项工作看起来是永无止境的，但它总是富有成果且令人愉快的。

参与这样一个项目的乐趣很大一部分在于，有机会与微软出版社内一群积极进取的有才华的人、开发 Visual Studio 2010 的微软开发人员，以及审阅每一章并提出各种改进建议的人合作。我特别想感谢 Rosemary Caperton 和 Stephen Sagman，他们不知疲倦地确保项目按计划进行；感谢 Per Blomqvist，他审阅（并纠正）了每一章；感谢 Roger LeBlanc，他承担了不讨好的校稿工作，将我的散文转化为英语。我还必须特别提到 Michael Blome，他提供了软件的早期访问权限，并回答了我关于任务并行库的诸多问题。Content Master 的几位成员一直忙于审阅和测试练习的代码——感谢 Mike Sumsion、Chris Cully、James Millar 和 Louisa Perry。当然，我还必须感谢 Jon Jagger，他与我于 2001 年合著了本书的第一版。

最后但同样重要的是，我必须感谢我的家人。我的妻子 Diana 是灵感的绝佳来源。在撰写第 28 章（关于任务并行库）时，我曾陷入思维僵局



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




## 代码示例

本书随附的光盘中包含了你在执行练习时将使用的代码示例。使用代码示例，你无需浪费时间创建与练习无关的文件。课程中的文件和逐步说明也能让你通过实践来学习，这是一种获取和记住新技能的简便有效方法。

### 安装代码示例

按照以下步骤在计算机上安装代码示例和所需软件，以便你可以将其与练习配合使用。

- 1. 从本书内部包装中取出随书光盘，并将其插入 CD-ROM 驱动器。

> **注意：** 最终用户许可协议应会自动打开。如果未显示此协议，请在桌面或“开始”菜单中打开“我的电脑”，双击 CD-ROM 驱动器图标，然后双击 StartCD.exe。

- 2. 查看最终用户许可协议。如果接受条款，请选择接受选项，然后单击“下一步”。

将显示一个包含与本书相关选项的菜单。

- 3. 单击“安装代码示例”。

- 4. 按照出现的说明操作。

代码示例将安装到计算机上的以下位置：

*Documents\Microsoft Press\Visual C# Step By Step*

### 使用代码示例

本书中的每个章节都说明了何时以及如何使用该章节的代码示例。到了使用代码示例的时候，本书会列出如何打开文件的说明。

对于那些喜欢了解所有细节的读者，以下是代码示例 Visual Studio 2010 项目和解决方案的列表，按你可以找到它们的文件夹分组。在许多情况下，练习提供入门文件和同一项目的已完成版本，你可以将其作为参考。已完成的项目存储在带有后缀“– Complete”的文件夹中。

| 项目 | 说明 |
| :--- | :--- |
| **第 1 章** | |
| TextHello | 此项目可帮助你入门。它将逐步演示创建一个显示文本问候语的简单程序。 |
| WPFHello | 此项目使用 Windows Presentation Foundation 在窗口中显示问候语。 |
| **第 2 章** | |
| PrimitiveDataTypes | 此项目演示如何使用每种原始类型声明变量、为这些变量赋值，以及在窗口中显示它们的值。 |
| MathsOperators | 此程序介绍算术运算符（+ – * / %）。 |
| **第 3 章** | |
| Methods | 在此项目中，你将重新检查上一个项目中的代码，并探究它如何使用方法来构建代码。 |
| DailyRate | 此项目将指导你编写自己的方法、运行方法，并使用 Visual Studio 2010 调试器逐步执行方法调用。 |
| DailyRate Using Optional Parameters | 此项目演示如何定义带有可选参数的方法，并使用命名参数调用该方法。 |
| **第 4 章** | |
| Selection | 此项目演示如何使用级联 if 语句实现复杂逻辑，例如比较两个日期的等效性。 |
| SwitchStatement | 此简单程序使用 switch 语句将字符转换为其 XML 表示形式。 |
| **第 5 章** | |
| WhileStatement | 此项目演示 while 语句，该语句一次读取源文件的一行内容，并在窗体上的文本框中显示每一行。 |
| DoStatement | 此项目使用 do 语句将十进制数转换为其八进制表示形式。 |

| 项目 | 说明 |
| --- | --- |
| Chapter 6 MathsOperators | 此项目重新探讨第 2 章“使用变量、运算符和表达式”中的 MathsOperators 项目，并展示各种未处理的异常如何导致程序失败。try 和 catch 关键字随后使应用程序更加健壮，因此它不再会失败。 |
| Chapter 7 Classes | 此项目涵盖定义自己的类的基础知识，包括公共构造函数、方法和私有字段。它还展示了如何使用 new 关键字创建类实例，以及如何定义静态方法和字段。 |
| Chapter 8 Parameters | 此程序探讨值参数和引用参数之间的区别。它演示了如何使用 ref 和 out 关键字。 |
| Chapter 9 StructsAndEnums | 此项目定义结构体类型以表示日历日期。 |
| Chapter 10 Cards Using Arrays | 此项目演示如何使用数组来建模纸牌游戏中的手牌。 |
| Cards Using Collections | 此项目演示如何重构纸牌游戏程序以使用集合而非数组。 |
| Chapter 11 ParamsArrays | 此项目演示如何使用 params 关键字创建一个可接受任意数量 int 参数的单一方法。 |
| Chapter 12 Vehicles | 此项目使用继承创建简单的车辆类层次结构。它还演示了如何定义虚方法。 |
| ExtensionMethod | 此项目演示如何为 int 类型创建扩展方法，提供一个将整数值从基数 10 转换为不同进制的方法。 |

| 项目 | 说明 |
| :--- | :--- |
| **第 13 章** | |
| Drawing Using Interfaces | 此项目实现图形绘制包的一部分。该项目使用接口来定义绘图形状公开和实现的方法。 |
| Drawing | 此项目扩展了“使用接口绘图”项目，将形状对象的常见功能提取到抽象类中。 |
| **第 14 章** | |
| UsingStatement | 此项目重新探讨第 5 章“使用复合赋值和迭代语句”中的一小段代码，并揭示它不是异常安全的。它向你展示了如何使用 using 语句使代码成为异常安全的。 |
| **第 15 章** | |
| WindowProperties | 此项目展示一个简单的 Windows 应用程序，该应用程序使用多个属性来显示其主窗口的大小。当用户调整窗口大小时，显示会自动更新。 |
| AutomaticProperties | 此项目演示如何为类创建自动属性，并使用它们来初始化类的实例。 |
| **第 16 章** | |
| Indexers | 此项目使用两个索引器：一个用于在给定姓名时查找某人的电话号码，另一个用于在给定电话号码时查找某人的姓名。 |
| **第 17 章** | |
| Clock Using Delegates | 此项目显示世界时钟，显示本地时间以及伦敦、纽约和东京的时间。该应用程序使用委托来启动和停止时钟显示。 |
| Clock Using Events | 此世界时钟应用程序的版本使用事件来启动和停止时钟显示。 |
| **第 18 章** | |
| BinaryTree | 此解决方案向你展示如何使用泛型构建类型安全的结构，该结构可以包含任何类型的元素。 |
| BuildTree | 此项目演示如何使用泛型实现类型安全的方法，该方法可以接受任何类型的参数。 |
| BinaryTreeTest | 此项目是测试程序，用于创建 BinaryTree 项目中定义的 Tree 类型的实例。 |

| 项目 | 说明 |
| --- | --- |
| **第 19 章**<br>BinaryTree | 此项目向你展示如何实现泛型 `IEnumerator<T>` 接口，为泛型 `Tree` 类创建枚举器。 |
| IteratorBinaryTree | 此解决方案使用迭代器为泛型 `Tree` 类生成枚举器。 |
| EnumeratorTest | 此项目是测试程序，用于测试 `Tree` 类的枚举器和迭代器。 |
| **第 20 章**<br>QueryBinaryTree | 此项目展示如何使用 LINQ 查询从二叉树对象中检索数据。 |
| **第 21 章**<br>ComplexNumbers | 此项目定义一种新类型来建模复数，并为该类型实现常见运算符。 |
| **第 22 章**<br>BellRingers | 此项目是 Windows Presentation Foundation 应用程序，演示如何定义样式和使用基本 WPF 控件。 |
| **第 23 章**<br>BellRingers | 此项目是第 22 章“Windows Presentation Foundation 简介”中创建的应用程序的扩展，但在用户界面中添加了下拉菜单和弹出菜单。 |
| **第 24 章**<br>OrderTickets | 此项目演示如何在 WPF 应用程序中实现用于验证用户输入的业务规则，以客户订单信息为例。 |
| **第 25 章**<br>ReportOrders | 此项目展示如何使用 ADO.NET 代码访问数据库。该应用程序从 Northwind 数据库的 Orders 表中检索信息。 |
| LINQOrders | 此项目展示如何使用 LINQ to SQL 访问数据库并从 Northwind 数据库的 Orders 表中检索信息。 |




| 项目 | 说明 |
| --- | --- |
| **第 26 章**<br>供应商 | 此项目演示如何在 WPF 应用程序中使用数据绑定，以在 WPF 窗体上的控件中显示和格式化从数据库检索的数据。该应用程序还允许用户修改 Northwind 数据库中“产品”表的信息。 |
| **第 27 章**<br>GraphDemo | 此项目在 WPF 窗体上生成并显示复杂图形。它使用单线程执行计算。 |
| GraphDemo 使用任务 | 此版本的 GraphDemo 项目创建多个任务，以并行执行图形的计算。 |
| GraphDemo 使用返回结果的任务 | 这是 GraphDemo 使用任务项目的扩展版本，演示如何从任务返回数据。 |
| GraphDemo 使用 Parallel 类 | 此版本的 GraphDemo 项目使用 Parallel 类来抽象创建和管理任务的过程。 |
| GraphDemo 取消任务 | 此项目演示如何实现取消，以便在任务完成前以受控方式停止任务。 |
| ParallelLoop | 此应用程序提供了一个示例，说明在什么情况下不应使用 Parallel 类来创建和运行任务。 |
| **第 28 章**<br>CalculatePi | 此项目使用统计采样算法计算 PI 的近似值。它使用并行任务。 |
| PLINQ | 此项目展示了使用 PLINQ 通过并行任务查询数据的一些示例。 |
| 第 29 章 | |
| ProductInformationService | 此项目实现了使用 WCF 构建的 SOAP Web 服务。Web 服务公开一个方法，用于返回来自 Northwind 数据库中产品的定价信息。 |
| ProductDetailsService | 此项目实现了使用 WCF 构建的 REST Web 服务。Web 服务提供一个方法，用于返回来自 Northwind 数据库中指定产品的详细信息。 |
| ProductDetailsContracts | 此项目包含 ProductDetailsService Web 服务实现的服务和数据协定。 |
| ProductClient | 此项目演示如何创建使用 Web 服务的 WPF 应用程序。它演示如何调用 ProductInformationService 和 ProductDetailsService Web 服务中的 Web 方法。 |

### 卸载代码示例

- 1. 在“控制面板”中的“程序”下，单击“卸载程序”。
- 2. 从当前已安装的程序列表中，选择“Microsoft Visual C# 2010 Step By Step”。
- 3. 单击“卸载”。
- 4. 按照出现的说明删除代码示例。

## 在线查找其他内容

当有新材料或更新材料可补充您的图书时，将在 Microsoft Press Online 开发人员工具网站上发布。您可能找到的材料类型包括图书内容更新、文章、配套内容链接、勘误表、示例章节等。该网站地址为 www.microsoft.com/learning/books/online/developer，并会定期更新。

> 面向数字图书读者的数字内容：如果您购买了仅数字版的图书，可以享受印刷版配套光盘中的部分内容。访问 http://go.microsoft.com/fwlink/?LinkId=184386 获取可下载内容。此内容始终保持最新，所有读者均可使用。

## 图书支持

已竭力确保本书及配套光盘内容的准确性。收集到的更正或更改将添加到 Microsoft 知识库文章中。

Microsoft Press 在以下网站提供图书和配套光盘支持：http://www.microsoft.com/learning/support/books/。

## 问题和意见

如果您对本书或配套光盘有意见、问题或建议，或上述网站未解答您的问题，请通过电子邮件将其发送至 mspinput@microsoft.com 的 Microsoft Press。

请注意，上述地址不提供 Microsoft 软件产品支持。

# 部分 I

## 介绍 Microsoft Visual C# 和 Microsoft Visual Studio 2010

- 本部分内容：
  - 欢迎使用 C# .................................... 3
  - 使用变量、运算符和表达式 ............ 27
  - 编写方法和应用作用域 ............................ 47
  - 使用决策语句 ..................................... 73
  - 使用复合赋值和迭代语句............. 91
  - 管理错误和异常 ................................ 109

## 欢迎使用 C#

完成本章后，您将能够：

- 使用 Microsoft Visual Studio 2010 编程环境。
- 创建 C# 控制台应用程序。
- 解释命名空间的用途。
- 创建简单的图形 C# 应用程序。

Microsoft Visual C# 是 Microsoft 功能强大的面向组件的语言。C# 在 Microsoft .NET Framework 的体系结构中发挥着重要作用，有些人将其比作 C 语言在 UNIX 开发中所起的作用。如果您已经了解 C、C++ 或 Java 等语言，会发现 C# 的语法非常熟悉。如果您习惯使用其他语言进行编程，很快就能掌握 C# 的语法和风格；您只需学习将大括号和分号放在正确的位置。我希望这本书能帮到您！

在部分 I 中，您将学习 C# 的基础知识。您将了解如何声明变量，以及如何使用加号 (+) 和减号 (-) 等算术运算符来操作变量中的值。您将看到如何编写方法并向方法传递参数。您还将学习如何使用 if 等选择语句和 while 等迭代语句。最后，您将了解 C# 如何使用异常以优雅、易于使用的方式处理错误。这些主题构成了 C# 的核心，从这个坚实的基础出发，您将在部分 II 到部分 VI 中学习更高级的功能。

## 使用 Visual Studio 2010 环境进行编程入门

Visual Studio 2010 是一个功能丰富的编程环境，包含您创建大型或小型 C# 项目所需的功能。您甚至可以构建无缝组合使用 C++、Visual Basic 和 F# 等不同编程语言编写的模块的项目。在第一个练习中，您将打开 Visual Studio 2010 编程环境并学习如何创建控制台应用程序。

注意 控制台应用程序是在命令提示符窗口中运行而非提供图形用户界面的应用程序。

## 在 Visual Studio 2010 中创建控制台应用程序

- 如果您使用的是 Visual Studio 2010 标准版或 Visual Studio 2010 专业版，请执行以下操作启动 Visual Studio 2010：
  - 1. 在 Microsoft Windows 任务栏上，单击“开始”按钮，指向“所有程序”，然后指向 Microsoft Visual Studio 2010 程序组。
  - 2. 在 Microsoft Visual Studio 2010 程序组中，单击 Microsoft Visual Studio 2010。

Visual Studio 2010 启动，如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_34_0.png)

> > **注意** 如果您是第一次运行 Visual Studio 2010，可能会看到一个对话框，提示您选择默认开发环境设置。Visual Studio 2010 可根据您偏好的开发语言自行调整。集成开发环境 (IDE) 中的各种对话框和工具将针对您选择的语言设置默认选项。从列表中选择 **Visual C# 开发设置**，然后单击 **启动 Visual Studio** 按钮。稍等片刻，Visual Studio 2010 IDE 将出现。

- 如果您使用的是 Visual C# 2010 Express，在 Microsoft Windows 任务栏上，单击“开始”按钮，指向“所有程序”，然后单击 Microsoft Visual C# 2010 Express。

Visual C# 2010 Express 启动，如下所示：



![](img/463ad6792591f4a313df4fe3bda5f9d3_35_0.png)

> **注意** 如果这是您第一次运行 Visual C# 2010 Express，可能会看到一个对话框，提示您选择默认的开发环境设置。从列表中选择“专家设置”，然后单击“启动 Visual Studio”按钮。稍等片刻，Visual C# 2010 IDE 将出现。

> **注意** 为避免重复，在本书中，当您需要打开 Visual Studio 2010 Standard、Visual Studio 2010 Professional 或 Visual C# 2010 Express 时，我只需说明“启动 Visual Studio”。此外，除非明确说明，所有对 Visual Studio 2010 的引用均适用于 Visual Studio 2010 Standard、Visual Studio 2010 Professional 和 Visual C# 2010 Express。

- 如果您使用的是 Visual Studio 2010 Standard 或 Visual Studio 2010 Professional，请执行以下任务以创建新的控制台应用程序：

- 1. 在“文件”菜单上，指向“新建”，然后单击“项目”。

  “新建项目”对话框将打开。此对话框列出了可用作构建应用程序起点的模板。该对话框根据您使用的编程语言和应用程序类型对模板进行分类。

- 2. 在左侧窗格中，在“已安装的模板”下单击 Visual C#。在中间窗格中，验证窗格顶部的组合框是否显示文本 .NET Framework 4.0，然后单击“控制台应用程序”图标。您可能需要滚动中间窗格才能看到“控制台应用程序”图标。

![](img/463ad6792591f4a313df4fe3bda5f9d3_36_0.png)

- 3. 在“位置”字段中，如果您使用的是 Windows Vista，请键入 C:\Users\YourName\Documents\Microsoft Press\Visual C# Step by Step\Chapter 1。如果您使用的是 Windows 7，请键入 C:\Users\YourName\My Documents\Microsoft Press\Visual C# Step by Step\Chapter 1。将这些路径中的文本 YourName 替换为您的 Windows 用户名。

> 注意 为节省本书余下部分的篇幅，我将简单地将路径 "C:\Users\YourName\Documents" 或 "C:\Users\YourName\My Documents" 称为您的“文档”文件夹。

> 提示 如果您指定的文件夹不存在，Visual Studio 2010 将为您创建它。

- 4. 在“名称”字段中，键入 TextHello。

- 5. 确保已选中“为解决方案创建目录”复选框，然后单击“确定”。

- 如果您使用的是 Visual C# 2010 Express，请执行以下任务以创建新的控制台应用程序：

- 1. 在“文件”菜单上，单击“新建项目”。

- 2. 在“新建项目”对话框中，在中间窗格中单击“控制台应用程序”图标。

- 3. 在“名称”字段中，键入 TextHello。

- 4. 单击“确定”。

Visual C# 2010 Express 默认将解决方案保存到 C:\Users\YourName\AppData\Local\Temporary Projects 文件夹。您可以在保存解决方案时指定备用位置。

- 5. 在“文件”菜单上，单击“另存 TextHello 为”。

- 6. 在“保存项目”对话框中，在“位置”字段中指定您的“文档”文件夹下的 **Microsoft Press\Visual C# Step by Step\Chapter 1** 文件夹。

- 7. 单击“保存”。

Visual Studio 将使用“控制台应用程序”模板创建项目，并显示项目的起始代码，如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_37_0.png)

屏幕顶部的菜单栏提供对编程环境中您将使用的功能的访问。您可以使用键盘或鼠标访问菜单和命令，就像在所有基于 Windows 的程序中一样。工具栏位于菜单栏下方，提供运行最常用命令的按钮快捷方式。

占据 IDE 主要部分的“代码和文本编辑器”窗格显示源文件的内容。在多文件项目中，当您编辑多个文件时，每个源文件都有自己的选项卡，选项卡上标记有源文件的名称。您可以单击选项卡，将命名的源文件带到“代码和文本编辑器”窗口的前台。“解决方案资源管理器”窗格（位于对话框右侧）显示与项目关联的文件名称等其他项目。您也可以双击“解决方案资源管理器”窗格中的文件名，将该源文件带到“代码和文本编辑器”窗口的前台。

在编写代码之前，请查看 Visual Studio 2010 作为项目的一部分创建并在“解决方案资源管理器”中列出的文件：

- “TextHello”解决方案 这是顶级解决方案文件，每个应用程序只有一个。如果您使用 Windows 资源管理器查看 Documents\Microsoft Press\Visual C# Step by Step\Chapter 1\TextHello 文件夹，您会发现此文件的实际名称是 TextHello.sln。每个解决方案文件包含对一个或多个项目文件的引用。

- TextHello 这是 C# 项目文件。每个项目文件引用一个或多个包含项目源代码和其他项的文件。单个项目中的所有源代码必须使用相同的编程语言编写。在 Windows 资源管理器中，此文件实际上称为 TextHello.csproj，并且存储在您的“文档”文件夹下的 \Microsoft Press\Visual C# Step by Step\Chapter 1\TextHello\TextHello 文件夹中。

- Properties 这是 TextHello 项目中的一个文件夹。如果您展开它，将看到它包含一个名为 AssemblyInfo.cs 的文件。AssemblyInfo.cs 是一个特殊文件，您可以使用它向程序添加属性，例如作者名称、程序编写日期等。您可以指定其他属性以修改程序的运行方式。学习如何使用这些属性超出了本书的范围。

- References 这是一个包含应用程序可使用的已编译代码引用的文件夹。当代码被编译时，它会被转换为一个程序集并赋予唯一名称。开发人员组装实用程序以打包他们编写的有用代码片段，以便分发给可能希望在其应用程序中使用该代码的其他开发人员。您在使用本书编写应用程序时将使用的许多功能都使用了 Microsoft 与 Visual Studio 2010 一起提供的程序集。

- App.config 这是应用程序配置文件。您可以指定应用程序在运行时可用于修改其行为的设置，例如用于运行应用程序的 .NET Framework 版本。您将在本书后面的章节中了解有关此文件的更多信息。

- Program.cs 这是一个 C# 源文件，是在首次创建项目时当前显示在“代码和文本编辑器”窗口中的文件。您将在此文件中编写控制台应用程序的代码。它还包含 Visual Studio 2010 自动提供的一些代码，您将稍后对其进行检查。

## 编写您的第一个程序

Program.cs 文件定义了一个名为 Program 的类，该类包含一个名为 Main 的方法。所有方法都必须定义在类内部。您将在第 7 章“创建和管理类和对象”中了解有关类的更多信息。Main 方法很特殊——它指定程序的入口点。它必须是一个静态方法。（您将在第 3 章“编写方法和应用作用域”中详细了解方法，第 7 章描述了静态方法。）

> **重要** C# 是区分大小写的语言。您必须将 Main 拼写为大写 M。

在以下练习中，您将编写代码以在控制台中显示消息“Hello World”；构建并运行您的 Hello World 控制台应用程序；并了解如何使用命名空间对代码元素进行分区。

## 使用 Microsoft IntelliSense 编写代码

- 1. 在显示 Program.cs 文件的“代码和文本编辑器”窗口中，将光标放在 Main 方法的左大括号 { 后面，然后按 Enter 键创建新行。在新行上，键入单词 **Console**，这是内置类的名称。当您键入单词 **Console** 的开头字母 C 时，将出现一个 IntelliSense 列表。此列表包含在此上下文中有效的所有 C# 关键字和数据类型。您可以继续键入，也可以滚动列表并用鼠标双击 **Console** 项。或者，在键入 Con 后，IntelliSense 列表会自动定位到 **Console** 项，您可以按 Tab 或 Enter 键选择它。

Main 应如下所示：

```
static void Main(string[] args)
{
    Console
}
```

> **注意** Console 是一个内置类，包含用于在屏幕上显示消息和从键盘获取输入的方法。

- 2. 在 Console 后立即键入一个句号。将出现另一个 IntelliSense 列表，显示 Console 类的方法、属性和字段。

- 3. 在列表中向下滚动，选择 WriteLine，然后按 Enter 键。或者，您可以继续键入字符 W、r、i、t、e、L，直到选中 WriteLine，然后按 Enter 键。

IntelliSense 列表将关闭，单词 WriteLine 将添加到源文件中。Main 现在应如下所示：

```
static void Main(string[] args)
{
    Console.WriteLine
}
```

- 4. 键入左括号。 ( 将出现另一个 IntelliSense 提示。此提示显示 WriteLine 方法可以接受的参数。事实上，WriteLine 是一个重载方法，这意味着 Console 类包含不止一个方法



名为 WriteLine—它实际上提供了此方法的 19 个不同版本。WriteLine 方法的每个版本都可用于输出不同类型的数据。（第 3 章将更详细地介绍重载方法。）Main 现在应如下所示：

```
static void Main(string[] args)
{
    Console.WriteLine(
}
```

> 提示 你可以单击提示中的上下箭头，浏览 WriteLine 的不同重载。

- 5. 输入右括号 )，后跟分号 ;。

Main 现在应如下所示：

```
static void Main(string[] args)
{
    Console.WriteLine();
}
```

- 6. 移动光标，在 WriteLine 方法后面的左括号和右括号之间输入字符串“Hello World”，包括引号。

Main 现在应如下所示：

```
static void Main(string[] args)
{
    Console.WriteLine("Hello World");
}
```

> 提示 养成先输入成对字符（如 ( 和 ) 以及 { 和 }），再填充其内容的习惯。如果在输入内容后才补充闭合字符，很容易忘记。

## IntelliSense 图标

在类名后键入句点时，IntelliSense 将显示该类的每个成员的名称。每个成员名称左侧都有一个表示成员类型的图标。常见图标及其类型如下：

| 图标 | 含义 |
| :--- | :--- |
| ![icon] | 方法（在第 3 章中讨论） |
| ![icon] | 属性（在第 15 章“实现属性以访问字段”中讨论） |
| 类图标 | 类（在第 7 章中讨论） |
| 结构图标 | 结构（在第 9 章“使用枚举和结构创建值类型”中讨论） |
| 枚举图标 | 枚举（在第 9 章中讨论） |
| 接口图标 | 接口（在第 13 章“创建接口和定义抽象类”中讨论） |
| 委托图标 | 委托（在第 17 章“中断程序流和处理事件”中讨论） |
| 扩展方法图标 | 扩展方法（在第 12 章“使用继承”中讨论） |

在不同上下文中键入代码时，你还会看到其他 IntelliSense 图标出现。

> **注意** 你经常会看到包含两个正斜杠后跟普通文本的代码行。这些是注释。编译器会忽略它们，但对开发者非常有用，因为它们有助于记录程序实际在做什么。例如：
> Console.ReadLine(); // 等待用户按 Enter 键
> 编译器会跳过从两个斜杠到行尾的所有文本。你也可以添加以正斜杠后跟星号（/*）开头的多行注释。编译器会跳过所有内容，直到找到星号后跟正斜杠序列（*/），这可能位于许多行下方。我们积极鼓励你根据需要用尽可能多的有意义的注释来记录代码。

## 生成并运行控制台应用程序

- 1. 在“生成”菜单上，单击“生成解决方案”。

此操作将编译 C# 代码，生成可运行的程序。输出窗口将出现在代码和文本编辑器窗口下方。

> **提示** 如果输出窗口未出现，在“视图”菜单上，单击“输出”以显示它。

在输出窗口中，你应该会看到类似下面的消息，指示程序正在如何编译：

```
---- Build started: Project: TextHello, Configuration: Debug x86 ----
CopyFilesToOutputDirectory:
TextHello -> C:\Users\John\My Documents\Microsoft Press\Visual CSharp Step By Step\
Chapter 1\TextHello\TextHello\bin\Debug\TextHello.exe
---- Build: 1 succeeded, or up-to-date, 0 failed, 0 skipped ----
```

如果你犯了一些错误，它们将出现在错误列表窗口中。下图显示如果你在 WriteLine 语句中忘记在文本 Hello World 后键入右引号会发生什么。请注意，一个错误有时会导致多个编译器错误。

![](img/463ad6792591f4a313df4fe3bda5f9d3_42_0.png)

> 提示 你可以双击错误列表窗口中的某个项，光标将被放置在导致错误的行上。你还应该注意，当你输入无法编译的代码行时，Visual Studio 会在其下方显示红色波浪线。

如果你仔细遵循了前面的说明，则不应有任何错误或警告，并且程序应生成成功。

> 提示 生成之前无需显式保存文件，因为生成解决方案命令会自动保存文件。

代码和文本编辑器窗口上方选项卡中文件名后的星号表示该文件自上次保存以来已更改。

- 2. 在“调试”菜单上，单击“启动但不调试”。

将打开一个命令窗口，程序将运行。消息“Hello World”将出现，然后程序将等待你按任意键，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_43_0.png)

> **注意** 提示“按任意键继续 . . .”由 Visual Studio 生成：你并未编写任何代码来执行此操作。如果使用“调试”菜单上的“启动调试”命令运行程序，应用程序将运行，但命令窗口会立即关闭，而不会等待你按键。

- 3. 确保显示程序输出的命令窗口拥有焦点，然后按 Enter。

命令窗口将关闭，你将返回到 Visual Studio 2010 编程环境。

- 4. 在解决方案资源管理器中，单击 TextHello 项目（不是解决方案），然后单击解决方案资源管理器工具栏上的“显示所有文件”工具栏按钮——这是解决方案资源管理器窗口中工具栏上的最左侧按钮。

显示所有文件

![](img/463ad6792591f4a313df4fe3bda5f9d3_43_1.png)

名为 bin 和 obj 的条目将出现在 Program.cs 文件上方。这些条目直接对应项目文件夹（Microsoft Press\Visual CSharp Step by Step\Chapter 1\TextHello\TextHello）中名为 bin 和 obj 的文件夹。生成应用程序时，Visual Studio 会创建这些文件夹，它们包含程序的可执行版本以及用于生成和调试应用程序的一些其他文件。

- 5. 在解决方案资源管理器中，展开 bin 条目。

将出现另一个名为 Debug 的文件夹。

> **注意** 你可能还会看到名为 Release 的文件夹。

- 6. 在解决方案资源管理器中，展开 Debug 文件夹。

将出现四个更多项，名为 TextHello.exe、TextHello.pdb、TextHello.vshost.exe 和 TextHello.vshost.exe.manifest。

文件 TextHello.exe 是编译后的程序，当你在“调试”菜单上单击“启动但不调试”时运行的就是此文件。其他文件包含 Visual Studio 2010 在以调试模式运行程序时（当你在“调试”菜单上单击“启动调试”时）使用的信息。

## 使用命名空间

迄今为止你所见的示例是一个非常小的程序。然而，小程序很快就会发展成更大的程序。随着程序的增长，会出现两个问题。首先，理解和维护大型程序比理解和维护小型程序更困难。其次，更多代码通常意味着更多名称、更多方法和更多类。随着名称数量的增加，项目生成失败的可能性也随之增加，因为两个或多个名称可能发生冲突（尤其是当程序还使用由其他开发者编写的第三方库时，这些开发者也使用了各种名称）。

在过去，程序员尝试通过在名称前加上某种限定符（或一组限定符）来解决名称冲突问题。这个解决方案不好，因为它不可扩展；名称会变得更长，你花在编写软件上的时间会减少，而花在输入（这两者有区别）以及阅读和反复阅读难以理解的过长名称上的时间会增加。

命名空间通过为其他标识符（例如类）创建命名容器来帮助解决此问题。如果同名的两个类位于不同的命名空间中，则不会相互混淆。你可以在名为 TextHello 的命名空间内创建一个名为 Greeting 的类，如下所示：

```
namespace TextHello
{
    class Greeting
    {
        ...
    }
}
```

然后你可以在程序中将 Greeting 类称为 TextHello.Greeting。如果另一位开发者在不同的命名空间（例如 NewNamespace）中也创建了一个 Greeting 类，并将其安装在你的计算机上，你的程序仍将按预期工作，因为它们使用的是 TextHello.Greeting 类。如果你想引用另一位开发者的 Greeting 类，则必须将其指定为 NewNamespace.Greeting。





定义所有类时，最好都将其放在命名空间中，Visual Studio 2010 环境遵循此建议，使用项目名称作为顶级命名空间。.NET Framework 类库也遵循此建议；.NET Framework 中的每个类都位于某个命名空间内。例如，Console 类位于 System 命名空间内。这意味着它的全名实际上是 System.Console。

当然，如果每次使用类时都要写出其全名，那情况与添加限定词前缀，甚至直接给类命名为 SystemConsole 这类全局唯一名称而不使用命名空间相比，也好不到哪里去。幸运的是，你可以在程序中使用 using 指令来解决这个问题。如果你回到 Visual Studio 2010 中的 TextHello 程序，并在“代码和文本编辑器”窗口中查看 Program.cs 文件，你会注意到文件顶部有以下语句：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
```

using 语句将命名空间引入作用域。在同一文件的后续代码中，你不再需要显式地使用对象所属的命名空间来限定对象。所示的四个命名空间包含使用频率极高的类，因此 Visual Studio 2010 在每次创建新项目时都会自动添加这些 using 语句。你可以在源文件顶部添加更多 using 指令。

以下练习将更深入地演示命名空间的概念。

## 尝试使用全名

- 1. 在显示 Program.cs 文件的“代码和文本编辑器”窗口中，将文件顶部的第一个 using 指令注释掉，如下所示：

  //using System;

- 2. 在“生成”菜单上，单击“生成解决方案”。

  生成失败，且“错误列表”窗口显示以下错误消息：

  The name 'Console' does not exist in the current context.

- 3. 在“错误列表”窗口中，双击错误消息。

  导致错误的标识符将在 Program.cs 源文件中被突出显示。

- 4. 在“代码和文本编辑器”窗口中，编辑 Main 方法以使用全限定名 System.Console。

  Main 应如下所示：

  static void Main(string[] args)
  {
      System.Console.WriteLine("Hello World");
  }

> **注意** 当你键入 System 时，IntelliSense 会显示 System 命名空间中所有项的名称。

- 5. 在“生成”菜单上，单击“生成解决方案”。

这次生成应该会成功。如果不成功，请确保 Main 与前面代码中显示的完全一致，然后再次尝试生成。

- 6. 通过在“调试”菜单上单击“启动但不调试”来运行应用程序，以确保它仍然可以正常工作。

## 命名空间和程序集

using 语句只是将命名空间中的项引入作用域，并使你无需在代码中完全限定类名。类被编译到程序集中。程序集是通常具有 .dll 文件扩展名的文件，尽管严格而言，具有 .exe 文件扩展名的可执行程序也是程序集。

一个程序集可以包含许多类。.NET Framework 类库包含的类（例如 System.Console）提供在与 Visual Studio 一起安装在你的计算机上的程序集中。你会发现 .NET Framework 类库包含成千上万个类。如果它们都放在同一个程序集中，该程序集将非常庞大且难以维护。（如果 Microsoft 更新了单个类中的单个方法，则必须将整个类库分发给所有开发人员！）

出于此原因，.NET Framework 类库被拆分为多个程序集，按其包含的类所关联的功能区域进行划分。例如，有一个“核心”程序集包含所有常用类（如 System.Console），还有其他程序集包含用于操作数据库、访问 Web 服务、构建图形用户界面等的类。如果要使用程序集中的某个类，必须向项目添加对该程序集的引用。然后，你可以在代码中添加 using 语句，将该程序集中命名空间的项引入作用域。

应当注意，程序集与命名空间之间不一定存在一对一的对应关系；单个程序集可以包含多个命名空间中的类，单个命名空间也可以跨越多个程序集。这一切起初听起来非常令人困惑，但你很快就会习惯。

使用 Visual Studio 创建应用程序时，你选择的模板会自动包含对相应程序集的引用。例如，在 TextHello 项目的“解决方案资源管理器”中，展开“引用”文件夹。你会发现，控制台应用程序会自动包含对名为 Microsoft.CSharp、System、System.Core、System.Data、System.Data.DataExtensions、System.Xml 和 System.Xml.Linq 的程序集的引用。你可以通过右键单击“引用”文件夹并单击“添加引用”来向项目添加其他程序集的引用——你将在后续练习中执行此任务。

### 创建图形应用程序

到目前为止，你已使用 Visual Studio 2010 创建并运行了一个基本的控制台应用程序。Visual Studio 2010 编程环境还包含创建基于 Windows 的图形应用程序所需的一切。你可以交互式设计 Windows 应用程序的窗体式用户界面。然后，Visual Studio 2010 会生成程序语句来实现你设计的用户界面。

Visual Studio 2010 为图形应用程序提供两种视图：设计视图和代码视图。你使用“代码和文本编辑器”窗口来修改和维护图形应用程序的代码和逻辑，并使用“设计视图”窗口来布局用户界面。你可以随时在两个视图之间切换。

在接下来的一组练习中，你将学习如何使用 Visual Studio 2010 创建图形应用程序。此程序将显示一个简单的窗体，其中包含一个可用于输入姓名的文本框，以及一个按钮，单击该按钮时会在消息框中显示个性化的问候语。

> > **注意** Visual Studio 2010 提供两个用于构建图形应用程序的模板——Windows 窗体应用程序模板和 WPF 应用程序模板。Windows 窗体是随 .NET Framework 1.0 版首次出现的技术。WPF（即 Windows Presentation Foundation）是随 .NET Framework 3.0 版首次出现的增强型技术。它在 Windows 窗体基础上提供了许多附加功能和功能，对于所有新开发，你应考虑优先使用 WPF 而非 Windows 窗体。

### 在 Visual Studio 2010 中创建图形应用程序

- 如果你使用的是 Visual Studio 2010 Standard 或 Visual Studio 2010 Professional，请执行以下操作来创建新的图形应用程序：

  - 1. 在“文件”菜单上，指向“新建”，然后单击“项目”。

  “新建项目”对话框将打开。

- 2. 在左窗格的“已安装的模板”下，单击 Visual C#。
- 3. 在中间窗格中，单击 WPF 应用程序图标。
- 4. 确保“位置”字段指向你的“文档”文件夹下的 \Microsoft Press\Visual CSharp Step By Step\Chapter 1 文件夹。
- 5. 在“名称”字段中，键入 WPFHello。

- 6. 在“解决方案”字段中，确保选中“创建新解决方案”。

此操作将创建用于保存项目的新解决方案。另一种选择“添加到解决方案”会将项目添加到 TextHello 解决方案中。

- 7. 单击“确定”。

- 如果你使用的是 Visual C# 2010 Express，请执行以下任务来创建新的图形应用程序：

  - 1. 在“文件”菜单上，单击“新建项目”。
  - 2. 如果出现“新建项目”消息框，请单击“保存”以保存对 TextHello 项目的更改。在“保存项目”对话框中，验证“位置”字段是否设置为你的“文档”文件夹下的 Microsoft Press\Visual CSharp Step By Step\Chapter 1，然后单击“保存”。
  - 3. 在“新建项目”对话框中，单击 WPF 应用程序图标。
  - 4. 在“名称”字段中，键入 WPFHello。
  - 5. 单击“确定”。

Visual Studio 2010 将关闭当前应用程序并创建新的 WPF 应用程序。它将在“设计视图”窗口中显示一个空的 WPF 窗体，以及另一个包含窗体 XAML 描述的窗口，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_48_0.png)





> 提示 关闭“输出”和“错误列表”窗口，以便为显示设计视图窗口提供更多空间。

XAML 是 Extensible Application Markup Language（可扩展应用程序标记语言）的缩写，是一种类 XML 语言，WPF 应用程序使用它来定义窗体及其内容的布局。如果你了解 XML，WPF 应用程序应该会让你觉得熟悉。如果你不喜欢使用 Visual Studio 的设计视图窗口，或者无法使用 Visual Studio，你实际上可以通过编写 XAML 描述来完全定义 WPF 窗体；Microsoft 提供了一款名为 XAMLPad 的 XAML 编辑器，该编辑器随 Windows 软件开发工具包 (SDK) 一起安装。

在以下练习中，你将使用设计视图窗口向 Windows 窗体添加三个控件，并检查 Visual Studio 2010 自动生成的用于实现这些控件的部分 C# 代码。

## 创建用户界面

- 1. 单击设计视图窗口中窗体左侧出现的“工具箱”选项卡。“工具箱”将出现，部分遮挡窗体，并显示你可以放置在 Windows 窗体上的各种组件和控件。展开“常见 WPF 控件”部分。该部分显示大多数 WPF 应用程序使用的控件列表。该部分显示更广泛的控件列表。

- 2. 在“常见 WPF 控件”部分，单击 Label，然后将标签控件拖动到窗体的可见部分。标签控件将被添加到窗体上（你稍后会将其移动到正确位置），“工具箱”将从视图中消失。

> 提示 如果你希望“工具箱”保持可见但又不遮挡窗体的任何部分，请单击“工具箱”标题栏右侧的“自动隐藏”按钮。（它看起来像一个图钉。）“工具箱”将永久显示在 Visual Studio 2010 窗口的左侧，设计视图窗口将缩小以容纳它。（如果你使用的是低分辨率屏幕，这可能会占用大量空间。）再次单击“自动隐藏”按钮会导致“工具箱”再次消失。

- 3. 窗体上的标签控件可能不在你想要的位置。你可以单击并拖动添加到窗体上的控件以重新定位它们。使用此技术，将标签控件移动到靠近窗体左上角的位置。（对于此应用程序，精确位置并不关键。）

> 注意 下方窗格中窗体的 XAML 描述现在包括标签控件，以及诸如其在窗体上的位置等属性，这些位置由 Margin 属性控制。Margin 属性由四个数字组成，指示标签各边与窗体各边之间的距离。如果你在窗体上移动控件，Margin 属性的值会发生变化。如果调整窗体大小，则锚定到窗体边缘并移动的控件会调整大小以保留其边距值。你可以通过将 Margin 值设置为零来防止这种情况。你将在第 22 章“Windows Presentation Foundation 简介”中了解有关 WPF 控件的 Margin 以及 Height 和 Width 属性的更多信息。

- 4. 在“视图”菜单上，单击“属性”窗口。

如果尚未显示，“属性”窗口将出现在屏幕右下方的“解决方案资源管理器”下方。你可以使用设计视图窗口下方的 XAML 窗格来指定控件的属性。但是，“属性”窗口为你提供了一种更方便的方式来修改窗体上项目以及项目中其他项目的属性。它是上下文相关的，即显示当前选定项目的属性。如果你单击设计视图窗口中显示的窗体的标题栏，你可以看到“属性”窗口显示窗体本身的属性。如果你单击标签控件，窗口将改为显示标签的属性。如果你单击窗体上的任何其他位置，“属性”窗口将显示名为 Grid 的神秘项目的属性。Grid 充当 WPF 窗体上项目的容器，你可以使用 Grid（此外）来指示窗体上的项目应如何对齐和分组。

- 5. 单击窗体上的标签控件。在“属性”窗口中，找到 FontSize 属性。将 FontSize 属性更改为 20，然后在设计视图窗口中单击窗体的标题栏。

标签中的文本大小将发生变化。

- 6. 在设计视图窗口下方的 XAML 窗格中，检查定义标签控件的文本。如果你滚动到行尾，应该会看到文本 FontSize="20"。使用“属性”窗口所做的任何更改都会自动反映在 XAML 定义中，反之亦然。

在 XAML 窗格中覆盖 FontSize 属性的值，并将其改回 12。设计视图窗口中标签的文本大小将恢复原状。

- 7. 在 XAML 窗格中，检查标签控件的其他属性。

XAML 窗格中列出的属性仅是那些没有默认值的属性。如果你使用“属性”窗口修改任何属性值，它们将作为标签定义的一部分出现在 XAML 窗格中。

- 8. 将 Content 属性的值从 Label 更改为 Please enter your name。

请注意，窗体上标签中显示的文本会发生变化，尽管标签太小，无法正确显示它。

- 9. 在设计视图窗口中，单击标签控件。将鼠标悬停在标签控件的右边缘上。它应变为双向箭头，以指示你可以使用鼠标调整控件大小。单击鼠标并将标签控件的右边缘向右拖动，直到可以看到标签的完整文本。

- 10. 在设计视图窗口中单击窗体，然后再次显示“工具箱”。

- 11. 在“工具箱”中，单击并拖动 TextBox 控件到窗体上。将文本框控件移动到标签控件的正下方。

> 提示 当你在窗体上拖动控件时，当控件与其他控件垂直或水平对齐时，对齐指示器会自动出现。这为你提供了一个快速的视觉提示，以确保控件整齐排列。

- 12. 在文本框控件被选中的情况下，在“属性”窗口中，将窗口顶部显示的 Name 属性的值更改为 userName。

> 注意 你将在第 2 章“使用变量、运算符和表达式”中了解有关控件和变量命名约定的更多信息。

- 13. 再次显示“工具箱”，然后单击并拖动一个 Button 控件到窗体上。将按钮控件放置在窗体上文本框控件的右侧，使按钮底部与文本框底部水平对齐。

- 14. 使用“属性”窗口，将按钮控件的 Name 属性更改为 ok。并将 Content 属性从 Button 更改为 OK。验证窗体上按钮控件的标题是否发生变化。

- 15. 在设计视图窗口中单击 MainWindow.xaml 窗体的标题栏。在“属性”窗口中，将 Title 属性更改为 Hello。

- 16. 在设计视图窗口中，请注意，当窗体被选中时，调整大小句柄（一个小正方形）会出现在窗体的右下角。将鼠标指针移动到调整大小句柄上。当指针变为对角线双向箭头时，单击并拖动指针以调整窗体大小。当控件周围的间距大致相等时，停止拖动并释放鼠标按钮。

> 重要 在调整窗体大小之前，请单击窗体的标题栏，而不是窗体内部 Grid 的轮廓。如果你选择了 Grid，你将修改窗体上控件的布局，而不是窗体本身的大小。

窗体现在应与下图类似。

![](img/463ad6792591f4a313df4fe3bda5f9d3_52_0.png)

- 17. 在“生成”菜单上，单击“生成解决方案”，并验证项目是否成功生成。

- 18. 在“调试”菜单上，单击“启动但不调试”。

应用程序应运行并显示你的窗体。你可以在文本框中输入姓名并单击 OK，但目前还没有任何反应。你需要添加一些代码来处理 OK 按钮的 Click 事件，这正是你接下来要做的。

- 19. 单击关闭按钮（窗体右上角的 X）以关闭窗体并返回到 Visual Studio。

你已经成功创建了一个图形应用程序，而无需编写一行 C# 代码。它目前功能不多（你很快就需要编写一些代码），但 Visual Studio 实际上为你生成了大量代码，用于处理所有图形应用程序都必须执行的常规任务，例如启动和显示窗体。在向应用程序添加自己的代码之前，了解 Visual Studio 为你生成了什么会很有帮助。

在“解决方案资源管理器”中，展开 MainWindow.xaml 节点。将出现文件 MainWindow.xaml.cs。双击文件 MainWindow.xaml.cs。窗体的代码将显示在“代码和文本编辑器”窗口中。它如下所示：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
```





```csharp
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Navigation;
using System.Windows.Shapes;

namespace WPFHello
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
    }
}
```

除了大量将一些大多数 WPF 应用程序使用的命名空间引入作用域的 using 语句之外，该文件还包含名为 MainWindow 的类的定义，但除此之外别无他物。MainWindow 类中有一点称为构造函数的代码，它会调用名为 InitializeComponent 的方法，但仅此而已。（构造函数是与类同名的特殊方法。在创建类的实例时执行，可以包含用于初始化实例的代码。您将在第 7 章了解构造函数。）实际上，该应用程序包含大量代码，但其中大部分是根据窗体的 XAML 描述自动生成的，并且对您隐藏。这些隐藏代码执行诸如创建和显示窗体，以及在窗体上创建和定位各种控件等操作。

您可以在此类中看到的代码的目的是让您可以添加自己的方法来处理应用程序的逻辑，例如确定用户单击确定按钮时发生什么。

![](img/463ad6792591f4a313df4fe3bda5f9d3_53_0.png)

**提示** 您也可以通过在设计视图窗口中右键单击任意位置，然后单击“查看代码”来显示 WPF 窗体的 C# 代码文件。

此时，您可能想知道 Main 方法在哪里，以及应用程序运行时窗体如何显示；请记住，Main 定义程序的起始点。在解决方案资源管理器中，您应该注意到另一个名为 App.xaml 的源文件。如果双击此文件，将显示此项的 XAML 描述。XAML 代码中有一个名为 StartupUri 的属性，它引用 MainWindow.xaml 文件，如以下代码示例中加粗所示：

```
<Application x:Class="WPFHello.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    StartupUri="MainWindow.xaml">
<Application.Resources>
</Application.Resources>
</Application>
```

如果单击 XAML 窗格底部的“设计”选项卡，App.xaml 的设计视图窗口将出现并显示文本“故意留空。可视设计器不支持文档根元素”。之所以会发生这种情况，是因为您无法使用设计视图窗口修改 App.xaml 文件。单击 XAML 选项卡以返回到 XAML 窗格。

如果在解决方案资源管理器中展开 App.xaml 节点，您将看到还有一个 Application.xaml.cs 文件。如果双击此文件，您会发现它包含以下代码：

```
using System;
using System.Collections.Generic;
using System.Configuration;
using System.Data;
using System.Linq;
using System.Windows;

namespace WPFHello
{
    /// <summary>
    /// Interaction logic for App.xaml
    /// </summary>
    public partial class App : Application
    {
    }
}
```

再次，有许多 using 语句，但除此之外别无他物，甚至没有 Main 方法。实际上，Main 方法存在，但它也是隐藏的。Main 的代码是根据 App.xaml 文件中的设置生成的；特别是，Main 将创建并显示由 StartupUri 属性指定的窗体。如果要显示不同的窗体，请编辑 App.xaml 文件。

是时候为自己编写一些代码了！

## 为确定按钮编写代码

- 1. 单击代码和文本编辑器窗口上方的 MainWindow.xaml 选项卡，以在设计视图窗口中显示 MainWindow。

- 2. 双击窗体上的确定按钮。

MainWindow.xaml.cs 文件将在 **代码和文本编辑器** 窗口中出现，但已添加一个名为 `ok_Click` 的新方法。Visual Studio 会自动生成代码，以便在用户单击 **确定** 按钮时调用此方法。这是一个事件的示例。随着您阅读本书的进展，将了解事件工作原理的更多内容。

- 3. 将以下加粗显示的代码添加到 `ok_Click` 方法中：

```
void ok_Click(object sender, RoutedEventArgs e)
{
     MessageBox.Show("Hello " + userName.Text);
}
```

这是用户单击 **确定** 按钮时将运行的代码。暂时不必过分担心此代码的语法（只需确保完全按所示复制即可），因为您将在第 3 章了解有关方法的所有内容。有趣的是 `MessageBox.Show` 语句。该语句显示一条消息，其中包含文本“Hello”以及用户在追加窗体上的用户名文本框中键入的任何名称。

- 4. 单击代码和文本编辑器窗口上方的 `MainWindow.xaml` 选项卡，以再次在 **设计视图** 窗口中显示 `MainWindow`。

- 5. 在显示窗体 XAML 描述的下方窗格中，检查 **按钮** 元素，但要小心不要更改任何内容。请注意，它包含一个名为 **单击** 的元素，该元素引用 `ok_Click` 方法：
  `<Button Height="23" ... Click="ok_Click" />`

- 6. 在 **调试** 菜单上，单击 **启动不调试**。

- 7. 当窗体出现时，在文本框中键入您的姓名，然后单击 **确定**。将出现一条消息框，以您的姓名欢迎您：

![](img/463ad6792591f4a313df4fe3bda5f9d3_55_0.png)

- 8. 在消息框中单击 **确定**。

消息框将关闭。

- 9. 关闭窗体。

在本章中，您已了解如何使用 Visual Studio 2010 创建、生成和运行应用程序。您已创建一个在控制台窗口中显示其输出的控制台应用程序，并且已创建一个带有简单图形用户界面的 WPF 应用程序。

- 如果要继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 2 章。
- 如果要立即退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到保存对话框，请单击“是”并保存项目。

## 第 1 快速参考

| 要 | 操作 |
| :--- | :--- |
| 使用 Visual Studio 2010 标准版或专业版创建新的控制台应用程序 | 在“文件”菜单上，指向“新建”，然后单击“项目”以打开“新建项目”对话框。在左窗格中，在“已安装的模板”下，单击 Visual C#。在中间窗格中，单击“控制台应用程序”。在“位置”框中为项目文件指定目录。键入项目名称。单击“确定”。 |
| 使用 Visual C# 2010 Express 创建新的控制台应用程序 | 在“文件”菜单上，单击“新建项目”以打开“新建项目”对话框。对于模板，选择“控制台应用程序”。为项目选择名称。单击“确定”。 |
| 使用 Visual Studio 2010 标准版或专业版创建新的图形应用程序 | 在“文件”菜单上，指向“新建”，然后单击“项目”以打开“新建项目”对话框。在左窗格中，在“已安装的模板”下，单击 Visual C#。在中间窗格中，单击“WPF 应用程序”。在“位置”框中为项目文件指定目录。键入项目名称。单击“确定”。 |
| 使用 Visual C# 2010 Express 创建新的图形应用程序 | 在“文件”菜单上，单击“新建项目”以打开“新建项目”对话框。对于模板，选择“WPF 应用程序”。为项目选择名称。单击“确定”。 |
| 生成应用程序 | 在“生成”菜单上，单击“生成解决方案”。 |
| 运行应用程序 | 在“调试”菜单上，单击“启动不调试”。 |

## 第 2 章 使用变量、运算符和表达式

完成本章后，您将能够：

- 了解语句、标识符和关键字。
- 使用变量存储信息。
- 使用原始数据类型。
- 使用算术运算符，例如加号 (+) 和减号 (-)。
- 递增和递减变量。

在第 1 章“欢迎使用 C#”中，您了解了如何使用 Microsoft Visual Studio 2010 编程环境生成和运行控制台程序和 Windows Presentation Foundation (WPF) 应用程序。本章将向您介绍 Microsoft Visual C# 语法和语义的元素，包括语句、关键字和标识符。您将学习内置于 C# 语言中的原始类型以及每种类型所持有的值的特征。您还将了解如何声明和使用局部变量（仅在方法或其他小代码段中存在的变量）、了解 C# 提供的算术运算符、了解如何使用运算符操作值，以及了解如何控制包含两个或多个运算符的表达式。

### 了解语句

语句是执行操作的命令。您将语句组合起来以创建方法。您将在第 3 章“编写方法和应用作用域”中了解更多有关方法的信息，但目前，请将方法视为命名的语句序列。在上一章中介绍的 Main 是一个方法的示例。C# 中的语句遵循一组定义良好的规则，用于描述其格式和构造。这些规则统称为语法：（相比之下，语句的功能规范统称为语义）。最简单且最重要的 C# 语法规则之一规定，必须用分号终止所有语句。例如，如果没有终止分号，以下语句将无法编译：

```
Console.WriteLine("Hello World");
```




> **提示** C# 是一种“自由格式”语言，这意味着空白字符（例如空格字符或换行符）除了作为分隔符外没有意义。换句话说，你可以随意选择任何样式来布局你的语句。但是，你应该采用一种简单、一致的布局样式并坚持使用，以使你的程序更易于阅读和理解。

在任何语言中编写优秀程序的诀窍是学习该语言的语法和语义，然后以自然、惯用的方式使用该语言。这种方法使你的程序更易于维护。在本书的各章中，你将看到最重要的 C# 语句示例。

## 使用标识符

标识符是你用来标识程序中元素的名称，例如命名空间、类、方法和变量。（你很快将了解变量。）在 C# 中，选择标识符时必须遵循以下语法规则：

- 只能使用字母（大写和小写）、数字和下划线字符。
- 标识符必须以字母或下划线开头。

例如，result、_score、footballTeam 和 plan9 都是有效的标识符，而 result%、footballTeam$ 和 9plan 则不是。

> **提示** C# 是区分大小写的语言：footballTeam 和 FootballTeam 不是同一个标识符。

## 识别关键字

C# 语言保留 77 个标识符供其自身使用，你不能将这些标识符用于自己的目的。这些标识符称为关键字，每个都有特定含义。关键字示例包括 class、namespace 和 using。随着你阅读本书，将了解大多数 C# 关键字的含义。关键字列在下表中。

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

> **提示** 在 Visual Studio 2010 代码和文本编辑器窗口中，键入关键字时，它们会显示为蓝色。

C# 还使用以下标识符。这些标识符未被 C# 保留，这意味着你可以将这些名称用作自己的方法、变量和类的标识符，但如果可能，你应当尽量避免这样做。

| dynamic | join | set |
| --- | --- | --- |
| from | let | value |
| get | orderby | var |
| group | partial | where |
| into | select | yield |

## 使用变量

变量是存储值的存储位置。你可以将变量视为计算机内存中保存临时信息的一个盒子。你必须为程序中的每个变量赋予一个明确的名称，以便在其使用的上下文中唯一地标识它。你使用变量的名称来引用它所持有的值。例如，如果要存储商店中某件商品的成本值，可以创建一个名为 cost 的变量，并将商品的成本存储在该变量中。稍后，如果你引用 cost 变量，检索到的值将是你之前存储在那里的商品成本。

### 命名变量

你应当为变量采用命名约定，以帮助避免对已定义变量的混淆。以下是一些一般建议：

- 不要以下划线开头命名标识符。
- 不要创建仅大小写不同的标识符。例如，不要同时创建一个名为 myVariable 和另一个名为 MyVariable 的变量，因为很容易将它们混淆。

> **注意** 使用仅大小写不同的标识符可能会限制在使用其他不区分大小写的语言（例如 Microsoft Visual Basic）开发的应用程序中重用类的能力。

- 名称应以小写字母开头。
- 在多单词标识符中，第二个及每个后续单词应以大写字母开头。（这称为 camelCase 表示法。）
- 不要使用匈牙利命名法。（阅读本书的 Microsoft Visual C++ 开发者可能熟悉匈牙利命名法。如果你不知道什么是匈牙利命名法，不用担心！）

> **重要** 应将前两条建议视为强制性要求，因为它们涉及公共语言规范（CLS）合规性。如果你想编写可与其他语言（例如 Microsoft Visual Basic）互操作的程序，则必须遵守这些建议。

例如，score、footballTeam、_score 和 FootballTeam 都是有效的变量名，但仅推荐使用前两个。

### 声明变量

变量持有值。C# 可以存储和处理多种不同类型的值——例如整数、浮点数和字符串。声明变量时，必须指定它将持有的数据类型。

你在声明语句中声明变量的类型和名称。例如，以下语句声明名为 age 的变量持有 int（整数）值。与往常一样，语句必须以分号结束。

```
int age;
```

变量类型 int 是原始 C# 类型之一的名称，即整数，是一个完整的数字。（你将在本章后面了解几种原始数据类型。）

> **注意** Microsoft Visual Basic 程序员应注意，C# 不允许隐式变量声明。在使用变量之前，必须显式声明所有变量。

声明变量后，可以为其赋值。以下语句将值 42 赋给 age。同样，你会看到分号是必需的。

```
age = 42;
```

等号（=）是赋值运算符，它将右侧的值赋给左侧的变量。此次赋值后，age 变量可在代码中用于引用其持有的值。下一条语句将 age 变量的值 42 写入控制台：

```
Console.WriteLine(age);
```

> **提示** 如果将鼠标指针悬停在 Visual Studio 2010 代码和文本编辑器窗口中的变量上，将出现一个屏幕提示，告知你变量的类型。

### 使用原始数据类型

C# 有一些称为原始数据类型的内置类型。下表列出了 C# 中最常用的原始数据类型以及可以在每种类型中存储的值的范围。

| 数据类型 | 描述 | 大小（位） | 范围 | 示例用法 |
| :--- | :--- | :--- | :--- | :--- |
| int | 整数 | 32 | –2^31 到 2^31 – 1 | int count; count = 42; |
| long | 整数（范围更大） | 64 | –2^63 到 2^63 – 1 | long wait; wait = 42L; |
| float | 浮点数 | 32 | ±1.5 × 10^-45 到 ±3.4 × 10^38 | float away; away = 0.42F; |
| double | 双精度（更准确）浮点数 | 64 | ±5.0 × 10^-324 到 ±1.7 × 10^308 | double trouble; trouble = 0.42; |
| decimal | 货币值 | 128 | 28 位有效数字 | decimal coin; coin = 0.42M; |
| string | 字符序列 | 每个字符 16 位 | 不适用 | string vest; vest = "fortytwo"; |
| char | 单个字符 | 16 | 0 到 2^16 - 1 | char grill; grill = 'x'; |
| bool | 布尔型 | 8 | True 或 false | bool teeth; teeth = false; |

### 未赋值的局部变量

声明变量时，在为其赋值之前，它包含一个随机值。这种行为曾是 C 和 C++ 程序中错误的丰富来源，那些程序创建了一个变量，并在赋值前意外将其用作信息来源。C# 不允许使用未赋值的变量。在使用变量之前，必须为其赋值；否则，程序可能无法编译。此要求称为确定赋值规则。例如，以下语句会生成编译时错误，因为 age 未赋值：

```
int age;
Console.WriteLine(age); // compile-time error
```

### 显示原始数据类型值

在以下练习中，你将使用名为 PrimitiveDataTypes 的 C# 程序来演示几种原始数据类型的工作原理。

### 显示原始数据类型值

- 1. 如果 Visual Studio 2010 未运行，请启动它。
- 2. 如果你使用的是 Visual Studio 2010 标准版或 Visual Studio 2010 专业版，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。如果你使用的是 Visual C# 2010 Express，在“文件”菜单上，单击“打开项目”。将出现“打开项目”对话框。
- 3. 转到你“我的文档”文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 2\\PrimitiveDataTypes 文件夹。选择 PrimitiveDataTypes 解决方案文件，然后单击“打开”。解决方案将加载，且“解决方案资源管理器”将显示 PrimitiveDataTypes 项目。




> 注意 解决方案文件名带有 .sln 后缀，例如 PrimitiveDataTypes.sln。一个解决方案可以包含一个或多个项目。项目文件带有 .csproj 后缀。如果你打开的是项目而不是解决方案，Visual Studio 2010 会自动为其创建一个新的解决方案文件。如果你生成解决方案，Visual Studio 2010 会自动保存任何新文件或更新的文件，因此系统会提示你为新的解决方案文件提供名称和位置。

- 4. 在“调试”菜单上，单击“启动但不调试”。

你可能会在 Visual Studio 中看到一些警告。你可以安全地忽略它们。（你将在下一个练习中更正它们。）将出现以下应用程序窗口：

![](img/463ad6792591f4a313df4fe3bda5f9d3_63_0.png)

- 5. 在“选择数据类型”列表中，单击“字符串”类型。

值“forty two”出现在“示例值”框中。

- 6. 在列表中单击“int”类型。

值“to do”出现在“示例值”框中，这表明显示 int 值的语句仍需编写。

- 7. 单击列表中的每个数据类型。确认 double 和 bool 类型的代码尚未实现。

- 8. 单击“退出”以关闭窗口并停止程序。

控制权返回到 Visual Studio 2010 编程环境。

## 在代码中使用基本数据类型

- 1. 在“解决方案资源管理器”中，双击 MainWindow.xaml。

应用程序的 WPF 窗体出现在“设计视图”窗口中。

- 2. 在显示 MainWindow.xaml 窗体的“设计视图”窗口中任意位置右键单击，然后单击“查看代码”。

“代码和文本编辑器”窗口打开，显示 MainWindow.xaml.cs 文件。

> > 注意 请记住，您也可以使用“解决方案资源管理器”访问代码；单击 MainWindow.xaml 文件左侧的加号 +，然后双击 MainWindow.xaml.cs。

- 3. 在“代码和文本编辑器”窗口中，找到 showFloatValue 方法。

> > 提示 若要在项目中定位某项，在“编辑”菜单上，指向“查找和替换”，然后单击“快速查找”。将打开一个对话框，询问您要查找的内容。键入要查找的项的名称，然后单击“查找下一项”。默认情况下，搜索不区分大小写。如果要执行区分大小写的搜索，请单击“查找选项”标签旁边的加号按钮 + 以显示其他选项，并选中“区分大小写”复选框。如果您有时间，也可以尝试其他选项。您也可以按 Ctrl+F（按住 Control 键，然后按 F）来显示“快速查找”对话框，而不使用“编辑”菜单。同样，您可以按 Ctrl+H 来显示“快速替换”对话框。作为使用“快速查找”功能的替代方法，您还可以使用“代码和文本编辑器”窗口上方右侧的类下拉列表框来定位类中的方法。类成员下拉列表框显示类中的所有方法，以及类包含的变量和其他项目。（您将在后续章节中了解更多有关这些项目的信息。）在下拉列表框中，单击 showFloatValue()，光标将直接移动到类中的 showFloatValue 方法。

当您在列表框中单击 float 类型时，showFloatValue 方法将运行。此方法包含以下三条语句：

```
float variable;
variable = 0.42F;
value.Text = "0.42F";
```

第一条语句声明一个名为 variable 的 float 类型变量。

第二条语句将变量 variable 赋值为 0.42F。（F 是类型后缀，指定 0.42 应被视为 float 值。如果忘记 F，则值 0.42 将被视为 double，您的程序将无法编译，因为在不编写额外代码的情况下，不能将一种类型的值赋给另一种类型的变量——在这方面 C# 非常严格。）

第三条语句在窗体上的值文本框中显示此变量的值。此语句需要您稍加注意。在文本框中显示项的方法是设置其 Text 属性。请注意，您访问对象属性时使用的“点”表示法，与运行方法时看到的相同。（还记得第 1 章中的 Console.WriteLine 吗？）您放入 Text 属性中的数据必须是字符串（由双引号括起来的字符序列），而不是数字。如果您尝试将数字赋给 Text 属性，您的程序将无法编译。在此程序中，该语句只是在文本框中显示文本“0.42”。在实际应用程序中，您会添加语句来将变量 variable 的值转换为字符串，然后将其放入 Text 属性中，但在这样做之前，您需要了解更多有关 C# 和 Microsoft .NET Framework 的知识。（第 11 章“了解参数数组”和第 21 章“运算符重载”涵盖数据类型转换。）

- 4. 在“代码和文本编辑器”窗口中，找到 showIntValue 方法。它如下所示：

```csharp
private void showIntValue()
{
    value.Text = "to do";
}
```

当您在列表框中单击 int 类型时，将调用 showIntValue 方法。

- 5. 在 showIntValue 方法开头处的两条语句之后，在左大括号后的新行上添加语句，如下面代码所示：

```csharp
private void showIntValue()
{
    int variable;
    variable = 42;
    value.Text = "to do";
}
```

- 6. 在此方法的原始语句中，将字符串“to do”更改为“42”。

该方法现在应完全如下所示：

```csharp
private void showIntValue()
{
    int variable;
    variable = 42;
    value.Text = "42";
}
```

> > **注意** 如果您有以前的编程经验，可能会想将第三条语句更改为
> >
> > value.Text = variable;
> >
> > 这看起来似乎应该在窗体上的值文本框中显示 variable 的值。但是，C# 执行严格的类型检查：文本框只能显示字符串值，而 variable 是 int，因此此语句无法编译。您将在本章后面看到一些在数值和字符串值之间转换的简单技术。

- 7. 在“调试”菜单上，单击“启动但不调试”。

窗体再次出现。

- 8. 在“选择数据类型”列表中选择 int 类型。确认值 42 显示在“示例值”文本框中。

- 9. 单击“退出”以关闭窗口并返回到 Visual Studio。

- 10. 在“代码和文本编辑器”窗口中，找到 showDoubleValue 方法。

- 11. 按照下面代码中所示，精确编辑 showDoubleValue 方法：

```csharp
private void showDoubleValue()
{
    double variable;
    variable = 0.42;
    value.Text = "0.42";
}
```

- 12. 在“代码和文本编辑器”窗口中，找到 showBoolValue 方法。

- 13. 按照以下方式编辑 showBoolValue 方法：

```csharp
private void showBoolValue()
{
    bool variable;
    variable = false;
    value.Text = "false";
}
```

- 14. 在“调试”菜单上，单击“启动但不调试”。

- 15. 在“选择数据类型”列表中，选择 int、double 和 bool 类型。在每种情况下，验证“示例值”文本框中是否显示了正确的值。

- 16. 单击“退出”以停止程序。

## 使用算术运算符

C# 支持您在童年学过的常规算术运算：加号 (+) 用于加法，减号 (-) 用于减法，星号 (*) 用于乘法，正斜杠 (/) 用于除法。符号 +、-、* 和 / 称为运算符，因为它们对值进行“操作”以创建新值。在以下示例中，变量 moneyPaidToConsultant 最终将保存 750（日费率）和 20（顾问受雇的天数）的乘积：

```csharp
long moneyPaidToConsultant;
moneyPaidToConsultant = 750 * 20;
```

> 注意 运算符操作的值称为操作数。在表达式 750 * 20 中，* 是运算符，750 和 20 是操作数。





## 运算符和类型

并非所有运算符都适用于所有数据类型。你可以对某个值使用的运算符取决于该值的类型。例如，你可以对 char、int、long、float、double 或 decimal 类型的值使用所有算术运算符。但是，除了加号运算符 + 之外，你不能对 string 或 bool 类型的值使用算术运算符。因此，以下语句是不允许的，因为 string 类型不支持减号运算符（因此，用一个字符串减去另一个字符串是没有意义的）：

```
// compile-time error
Console.WriteLine("Gilligham" - "Forest Green Rovers");
```

你可以使用 + 运算符来连接字符串值。你需要小心，因为这可能会产生你意想不到的结果。例如，以下语句向控制台写入 "431"（而不是 "44"）：

```
Console.WriteLine("43" + "1");
```

> **Tip** .NET Framework 提供了一个名为 int.Parse 的方法，如果你需要对作为字符串保存的值执行算术计算，可以使用它将字符串值转换为整数。

你还应该注意，算术运算结果的类型取决于所用操作数的类型。例如，表达式 5.0/2.0 的值为 2.5；两个操作数的类型都是 double，因此结果的类型也是 double。（在 C# 中，带小数点的文本数字始终是 double 而不是 float，以尽可能保持精度。）但是，表达式 5/2 的值为 2。在这种情况下，两个操作数的类型都是 int，因此结果的类型也是 int。在类似情况下，C# 始终向下舍入值。如果混合使用操作数类型，情况会稍微复杂一些。例如，表达式 5/2.0 由一个 int 和一个 double 组成。C# 编译器会检测到这种不匹配，并生成代码在执行操作之前将 int 转换为 double。因此，操作的结果是 double（2.5）。但是，虽然这样可行，但以这种方式混合类型被视为不良实践。

C# 还支持一个不太熟悉的算术运算符：余数（或模）运算符，由百分号 (%) 表示。x % y 的结果是 x 除以 y 后的余数。例如，9 % 2 是 1，因为 9 除以 2 等于 4，余 1。

## 数值类型和无限值

C# 中的数字还有一两个你应该注意的特性。例如，将任何数字除以零的结果是无穷大，这超出了 int、long 和 decimal 类型的范围；因此，计算 5/0 这样的表达式会导致错误。但是，double 和 float 类型实际上有一个可以表示无穷大的特殊值，表达式 5.0/0.0 的值是 Infinity。这条规则的唯一例外是表达式 0.0/0.0 的值。通常，如果用零除以任何数，结果是零，但如果用任何数除以零，结果是无穷大。表达式 0.0/0.0 会导致一个悖论——该值必须同时为零和无穷大。C# 为这种情况有另一个特殊值，称为 NaN，代表“不是一个数字”。因此，如果计算 0.0/0.0，结果是 NaN。NaN 和 Infinity 会在表达式中传播。如果计算 10 + NaN，结果是 NaN；如果计算 10 + Infinity，结果是 Infinity。这条规则的唯一例外是将 Infinity 乘以 0 的情况。表达式 Infinity * 0 的值是 0，尽管 NaN * 0 的值是 NaN。

> **Note** 如果你熟悉 C 或 C++，你就会知道在这些语言中不能对 float 或 double 值使用余数运算符。但是，C# 放宽了这条规则。余数运算符适用于所有数值类型，结果不一定是整数。例如，表达式 7.0 % 2.4 的结果是 2.2。

### 检查算术运算符

以下练习演示了如何在 int 值上使用算术运算符。

### 使用算术运算符

- 1. 打开 MathsOperators 项目，该项目位于你的文档文件夹中的 \Microsoft Press\Visual CSharp Step by Step\Chapter 2\MathsOperators 文件夹中。

- 2. 在“调试”菜单上，单击“启动但不调试”。
  屏幕上会出现一个 WPF 窗体。

- 3. 在左操作数文本框中键入 54。

- 4. 在右操作数文本框中键入 13。
  现在你可以将任何运算符应用于文本框中的值。

- 5. 单击“– 减法”按钮，然后单击“计算”。

  “表达式”文本框中的文本将更改为 54 – 13，值 41 将出现在“结果”框中，如下图所示：

  ![](img/463ad6792591f4a313df4fe3bda5f9d3_69_0.png)

- 6. 单击“/ 除法”按钮，然后单击“计算”。

  “表达式”文本框中的文本将更改为 54/13，值 4 将出现在“结果”文本框中。在现实生活中，54/13 是 4.153846 循环小数，但这不是现实生活；这是 C# 执行整数除法——当你用一个整数除以另一个整数时，得到的结果是一个整数，如前面所述。

- 7. 单击“% 余数”按钮，然后单击“计算”。

  “表达式”文本框中的文本将更改为 54 % 13，值 2 将出现在“结果”文本框中。这是因为 54 除以 13 后的余数是 2。（如果你进行算术运算，并在每个阶段向下舍入到整数，则 (54 – ((54/13) * 13)) 为 2——如果告诉我上学时的老数学老师 (54/13) * 13 不等于 54，他会震惊的！）

- 8. 测试数字和运算符的其他组合。完成后，单击“退出”以返回到 Visual Studio 2010 编程环境。

在下一个练习中，你将查看 MathsOperators 程序代码。

## 检查 MathsOperators 程序代码

- 1. 在“设计视图”窗口中显示 MainWindow.xaml 窗体。（在“解决方案资源管理器”中双击文件 MainWindow.xaml。）

- 2. 在“视图”菜单上，指向“其他窗口”，然后单击“文档大纲”。

  “文档大纲”窗口将出现，显示窗体上控件的名称和类型。“文档大纲”窗口提供了一种在复杂 WPF 窗体上查找和选择控件的简单方法。控件按层次结构排列，从构成 WPF 窗体的 Window 开始。如前一章中所述，WPF 窗体实际上包含一个 Grid 控件，其他控件都放置在这个 Grid 中。如果在“文档大纲”窗口中展开 Grid 节点，则会显示其他控件。当你单击窗体上的每个控件时，控件的名称会在“文档大纲”窗口中高亮显示。同样，如果你在“文档大纲”窗口中选择一个控件，则会在“设计视图”窗口中进行相应的选择。如果你将鼠标悬停在“文档大纲”窗口中的某个控件上，将出现该控件（以及该控件包含的任何子控件）的图像。

- 3. 在窗体上，单击用户用于输入数字的两个 TextBox 控件。在“文档大纲”窗口中，验证它们是否命名为 lhsOperand 和 rhsOperand。（你可以在控件右侧的括号中看到控件的名称。）

  当窗体运行时，这些控件中每个控件的 Text 属性都保存用户输入的值。

- 4. 在窗体底部附近，验证用于显示正在求值的表达式的 TextBox 控件是否命名为 expression，以及用于显示计算结果的 TextBox 控件是否命名为 result。

- 5. 关闭“文档大纲”窗口。

- 6. 在“代码和文本编辑器”窗口中显示 MainWindow.xaml.cs 文件的代码。

- 7. 在“代码和文本编辑器”窗口中，找到 subtractValues 方法。它如下所示：

```
private void subtractValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome;
    outcome = lhs - rhs;
    expression.Text = lhsOperand.Text + " - " + rhsOperand.Text;
    result.Text = outcome.ToString();
}
```

  此方法中的第一条语句声明一个名为 lhs 的 int 变量，并使用用户在 lhsOperand 文本框中键入的值对应的整数对其进行初始化。请记住，文本框控件的 Text 属性包含一个字符串，因此在将其赋值给 int 变量之前，必须先将此字符串转换为整数。int 数据类型提供 int.Parse 方法，它正是用于此目的。

  第二条语句声明一个名为 rhs 的 int 变量，并在将其转换为 int 后，将其初始化为 rhsOperand 文本框中的值。

  第三条语句声明一个名为 outcome 的 int 变量。

  第四条语句从 lhs 变量的值中减去 rhs 变量的值，并将结果赋给 outcome。

  第五条语句连接三个字符串以指示正在执行的计算（使用加号运算符 +），并将结果赋给 expression.Text 属性。这会导致字符串出现在窗体上的 expression 文本框中。





最终语句通过将计算结果赋值给结果文本框的 Text 属性来显示计算结果。请记住，Text 属性是字符串，而计算结果是 int，因此在将其赋值给 Text 属性之前，必须先将字符串转换为 int。int 类型的 ToString 方法正是用来完成此操作的。

## ToString 方法

.NET Framework 中的每个类都有一个 ToString 方法。ToString 的用途是将对象转换为其字符串表示形式。在前面的示例中，整数对象 outcome 的 ToString 方法用于将 outcome 的整数值转换为等效的字符串值。此转换是必要的，因为该值显示在结果文本框的 Text 属性中——Text 属性只能包含字符串。当你创建自己的类时，可以定义 ToString 方法的自己的实现，以指定类应如何表示为字符串。有关创建自己的类的更多信息，请参见第 7 章“创建和管理类和对象”。

## 控制优先级

优先级控制表达式中运算符求值的顺序。请考虑使用 + 和 * 运算符的以下表达式：

```
2 + 3 * 4
```

此表达式可能存在歧义；是先执行加法还是先执行乘法？运算顺序很重要，因为它会改变结果：

- 如果先执行加法，然后执行乘法，则加法的结果 (2 + 3) 构成 * 运算符的左操作数，整个表达式的结果是 5 * 4，即 20。

- 如果先执行乘法，然后执行加法，则乘法的结果 (3 * 4) 构成 + 运算符的右操作数，整个表达式的结果是 2 + 12，即 14。

在 C# 中，乘法运算符 (*, /, 和 %) 的优先级高于加法运算符 (+ 和 –)，因此在诸如 2 + 3 * 4 之类的表达式中，先执行乘法，然后执行加法。因此，2 + 3 * 4 的答案是 14。

你可以使用括号来覆盖优先级，并强制操作数以不同的方式绑定到运算符。例如，在以下表达式中，括号强制 2 和 3 绑定到 + 运算符（得到 5），此加法的结果构成 * 运算符的左操作数，从而生成值 20：

```
(2 + 3) * 4
```

> **注意** 括号或圆括号指的是 ()。花括号或大括号指的是 {}。方括号指的是 []。

### 使用结合性求值表达式

运算符优先级只是故事的一半。当表达式包含不同但优先级相同的运算符时会发生什么？这时结合性就变得很重要了。结合性是对运算符的操作数求值的方向（左或右）。请考虑使用 / 和 * 运算符的以下表达式：

```
4 / 2 * 6
```

此表达式仍然可能存在歧义。是先执行除法还是先执行乘法？两个运算符的优先级相同（它们都是乘法运算符），但表达式的求值顺序很重要，因为会得到两种可能结果之一：

- 如果先执行除法，则除法的结果 (4/2) 构成 * 运算符的左操作数，整个表达式的结果是 (4/2) * 6，即 12。

- 如果先执行乘法，则乘法的结果 (2 * 6) 构成 / 运算符的右操作数，整个表达式的结果是 4/(2 * 6)，即 4/12。

在这种情况下，运算符的结合性决定了表达式的求值方式。* 和 / 运算符都是左结合的，这意味着操作数从左到右求值。在这种情况下，4/2 会在乘以 6 之前求值，结果为 12。

> **注意** 在后续章节中介绍每个新运算符时，也会涵盖其结合性。

### 结合性与赋值运算符

在 C# 中，等号 = 是一个运算符。所有运算符都根据其操作数返回一个值。赋值运算符 = 也不例外。它接受两个操作数；先对其右侧的操作数求值，然后将其存储在左侧的操作数中。赋值运算符的值是赋给左操作数的值。例如，在以下赋值语句中，赋值运算符返回的值是 10，这也是赋给变量 myInt 的值：

```
int myInt;
myInt = 10; // value of assignment expression is 10
```

到此，你可能会觉得这一切都很精妙且深奥，但那又如何呢？嗯，因为赋值运算符返回一个值，你可以将此同一值与另一个赋值语句结合使用，如下所示：

```
int myInt;
int myInt2;
myInt2 = myInt = 10;
```

赋给变量 myInt2 的值是赋给 myInt 的值。该赋值语句将相同的值赋给两个变量。如果要将多个变量初始化为相同的值，此技术非常有用。它可以让任何阅读你代码的人都非常清楚，所有变量都必须具有相同的值：

```
myInt5 = myInt4 = myInt3 = myInt2 = myInt1 = 10;
```

从这段讨论中，你可能可以推断出，赋值运算符从右向左结合。最右侧的赋值首先发生，所赋的值从右向左通过变量传播。如果任何变量之前有值，它将被正在赋的值覆盖。

不过，你应该对这种结构稍加谨慎。新 C# 程序员常犯的一个错误是尝试将这种赋值运算符的用法与变量声明结合起来，如下所示：

```
int myInt, myInt2, myInt3 = 10;
```

这是合法的 C# 代码（因为它可以编译）。它的作用是声明变量 myInt、myInt2 和 myInt3，并将 myInt3 初始化为值 10。但是，它不会初始化 myInt 或 myInt2。如果你尝试在诸如以下这样的表达式中使用 myInt 或 myInt2

```
myInt1 = myInt / myInt2;
```

编译器会生成以下错误：

```
Use of unassigned local variable 'myInt'
Use of unassigned local variable 'myInt2'.
```

## 递增和递减变量

如果要向变量添加 1，可以使用 + 运算符：

```
count = count + 1;
```

但是，向变量添加 1 非常常见，因此 C# 提供了专门用于此目的的运算符：++ 运算符。要使变量 count 加 1，可以编写以下语句：

```
count++;
```

同样，C# 提供了 -- 运算符，可用于从变量减去 1，如下所示：

```
count--;
```

++ 和 -- 运算符是一元运算符，意味着它们只接受一个操作数。它们与 ! 一元运算符共享相同的优先级和左结合性，后者在第 4 章“使用决策语句”中讨论。

## 前缀和后缀

递增运算符 ++ 和递减运算符 -- 很不寻常，因为你可以将它们放在变量之前或之后。将运算符符号放在变量之前称为运算符的前缀形式，将运算符符号放在变量之后称为运算符的后缀形式。以下是示例：

```
count++; // postfix increment
++count; // prefix increment
count--; // postfix decrement
--count; // prefix decrement
```

无论你使用 ++ 或 -- 运算符的前缀形式还是后缀形式，对被递增或递减的变量都没有区别。例如，如果你写 count++，则 count 的值增加 1；如果你写 ++count，则 count 的值也增加 1。知道这一点，你可能会好奇为什么要有两种写法来表达同一件事。要理解答案，你必须记住 ++ 和 -- 是运算符，而所有运算符都用于求值一个具有值的表达式。count++ 返回的值是递增发生前 count 的值，而 ++count 返回的值是递增发生后 count 的值。以下是示例：

```
int x;
x = 42;
Console.WriteLine(x++); // x is now 43, 42 written out
x = 42;
Console.WriteLine(++x); // x is now 43, 43 written out
```

记住哪个操作数起什么作用的方法是查看前缀或后缀表达式中元素（操作数和运算符）的顺序。在表达式 x++ 中，变量 x 首先出现，因此在 x 递增之前，其值被用作表达式的值。在表达式 ++x 中，运算符首先出现，因此在将 x 的值求值为结果之前，先执行其操作。

这些运算符最常用于 while 和 do 语句，后者在第 5 章“使用复合赋值和迭代语句”中介绍。如果你是单独使用递增和递减运算符，请坚持使用后缀形式并保持一致。





## 声明隐式类型的局部变量

Earlier in this chapter, you saw that you declare a variable by specifying a data type and an identifier, like this:

```
int myInt;
```

It was also mentioned that you should assign a value to a variable before you attempt to use it. You can declare and initialize a variable in the same statement, like this:

```
int myInt = 99;
```

Or you can even do it like this, assuming that myOtherInt is an initialized integer variable:

```
int myInt = myOtherInt * 99;
```

Now, remember that the value you assign to a variable must be of the same type as the variable. For example, you can assign an int value only to an int variable. The C# compiler can quickly work out the type of an expression used to initialize a variable and tell you if it does not match the type of the variable. You can also ask the C# compiler to infer the type of a variable from an expression and use this type when declaring the variable by using the var keyword in place of the type, like this:

```
var myVariable = 99;
var myOtherVariable = "Hello";
```

Variables myVariable and myOtherVariable are referred to as implicitly typed variables. The var keyword causes the compiler to deduce the type of the variables from the types of the expressions used to initialize them. In these examples, myVariable is an int, and myOtherVariable is a string. Understand that this is a convenience for declaring variables only and that after a variable has been declared, you can assign only values of the inferred type to it—you cannot assign float, double, or string values to myVariable at a later point in your program, for example. You should also understand that you can use the var keyword only when you supply an expression to initialize a variable. The following declaration is illegal and causes a compilation error:

```
var yetAnotherVariable; // Error - compiler cannot infer type
```

> **重要** 如果你过去使用过 Visual Basic 进行编程，你可能熟悉 Variant 类型，可以使用它在变量中存储任何类型的值。我在此强调，你应该忘记在使用 Visual Basic 编程时关于 Variant 变量所学的一切。虽然关键字看起来相似，但 var 和 Variant 意味着完全不同的东西。当你在 C# 中使用 var 关键字声明变量时，分配给变量的值的类型不能更改为与初始化变量时所用的类型不同。

If you are a purist, you are probably gritting your teeth at this point and wondering why on earth the designers of a neat language such as C# should allow a feature such as var to creep in. After all, it sounds like an excuse for extreme laziness on the part of programmers and can make it more difficult to understand what a program is doing or track down bugs (and it can even easily introduce new bugs into your code). However, trust me that var has a very valid place in C#, as you will see when you work through many of the following chapters. However, for the time being, we will stick to using explicitly typed variables except for when implicit typing becomes a necessity.

In this chapter, you have seen how to create and use variables, and you have learned about some of the common data types available for variables in C#. You have learned about identifiers. You have used a number of operators to build expressions, and you have learned how the precedence and associativity of operators determine how expressions are evaluated.

- If you want to continue to the next chapter
  Keep Visual Studio 2010 running, and turn to Chapter 3.
- If you want to exit Visual Studio 2010 now
  On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

## 第 2 章快速参考

| 操作 | 步骤 |
| --- | --- |
| Declare a variable | Write the name of the data type, followed by the name of the variable, followed by a semicolon. For example:<br>int outcome; |
| Change the value of a variable | Write the name of the variable on the left, followed by the assignment operator, followed by the expression calculating the new value, followed by a semicolon. For example:<br>outcome = 42; |
| Convert a string to an int | Call the System.Int32.Parse method. For example:<br>System.Int32.Parse("42"); |
| Override the precedence of an operator | Use parentheses in the expression to force the order of evaluation. For example:<br>(3 + 4) * 5 |
| Assign the same value to several variables | Use an assignment statement that lists all the variables. For example:<br>myInt4 = myInt3 = myInt2 = myInt = 10; |
| Increment or decrement a variable | Use the ++ or -- operator. For example:<br>count++; |

## 第 3 章
编写方法和应用作用域

After completing this chapter, you will be able to:

- Declare and call methods.
- Pass information to a method.
- Return information from a method.
- Define local and class scope.
- Use the integrated debugger to step in and out of methods as they run.

In Chapter 2, "Working with Variables, Operators, and Expressions," you learned how to declare variables, how to create expressions using operators, and how precedence and associativity control how expressions containing multiple operators are evaluated. In this chapter, you'll learn about methods. You'll also learn how to use arguments and parameters to pass information to a method and how to return information from a method by using return statements. Finally, you'll see how to step in and out of methods by using the Microsoft Visual Studio 2010 integrated debugger. This information is useful when you need to trace the execution of your methods if they do not work quite as you expected.

## 创建方法

A method is a named sequence of statements. If you have previously programmed using languages such as C or Microsoft Visual Basic, you will see that a method is similar to a function or a subroutine. A method has a name and a body. The method name should be a meaningful identifier that indicates the overall purpose of the method (calculatedIncomeTax, for example). The method body contains the actual statements to be run when the method is called. Additionally, methods can be given some data for processing and can return information, which is usually the result of the processing. Methods are a fundamental and powerful mechanism.

## 声明方法

The syntax for declaring a C# method is as follows:

```
returnType methodName ( parameterList )
{
 // method body statements go here
}
```

- The returnType is the name of a type and specifies the kind of information the method returns as a result of its processing. This can be any type, such as int or string. If you're writing a method that does not return a value, you must use the keyword void in place of the return type.
- The methodName is the name used to call the method. Method names follow the same identifier rules as variable names. For example, addValues is a valid method name, whereas add$Values is not. For now, you should follow the camelCase convention for method names—for example, displayCustomer.
- The parameterList is optional and describes the types and names of the information that you can pass into the method for it to process. You write the parameters between the opening and closing parentheses as though you're declaring variables, with the name of the type followed by the name of the parameter. If the method you're writing has two or more parameters, you must separate them with commas.
- The method body statements are the lines of code that are run when the method is called. They are enclosed between opening and closing braces { }.

> **重要** C, C++, and Microsoft Visual Basic programmers should note that C# does not support global methods. You must write all your methods inside a class, or your code will not compile.

Here's the definition of a method called addValues that returns an int result and has two int parameters, called leftHandSide and rightHandSide:

```
int addValues(int leftHandSide, int rightHandSide)
{
 // ...
 // method body statements go here
 // ...
}
```

> **注意** You must explicitly specify the types of any parameters and the return type of a method. You cannot use the var keyword.





这里是名为 `showResult` 的方法的定义，该方法不返回值，并且有一个名为 `answer` 的单个 `int` 参数：

```
void showResult(int answer)
{
    // ...
}
```

注意使用关键字 `void` 来指示该方法不返回任何内容。

Important Visual Basic 程序员应注意，C# 不使用不同的关键字来区分返回值的方法（函数）和不返回值的方法（过程或子程序）。您必须始终指定返回类型或 `void`。

## 从方法返回数据

如果您希望方法返回信息（即，其返回类型不是 `void`），则必须在方法体的处理末尾包含一个 return 语句。return 语句由关键字 `return` 后跟指定返回值的表达式以及一个分号组成。表达式的类型必须与方法声明中指定的类型相同。例如，如果方法返回 `int`，则 `return` 语句必须返回 `int`；否则，您的程序将无法编译。以下是带有 `return` 语句的方法示例：

```
int addValues(int leftHandSide, int rightHandSide)
{
    // ...
    return leftHandSide + rightHandSide;
}
```

`return` 语句通常位于方法末尾，因为它会导致方法结束，控制权返回到调用该方法的语句，如本章后面所述。`return` 语句之后出现的任何语句都不会执行（尽管如果您在 `return` 语句后放置语句，编译器会警告您此问题）。

如果您不希望方法返回信息（即，其返回类型是 `void`），可以使用 `return` 语句的变体来立即退出方法。您编写关键字 `return`，后面紧跟一个分号。例如：

```
void showResult(int answer)
{
    // display the answer
    ...
    return;
}
```

如果您的方法不返回任何内容，也可以省略 return 语句，因为当执行到达方法末尾的右大括号时，方法会自动结束。虽然这种做法很常见，但并不总是被视为良好风格。

在以下练习中，您将检查第 2 章中 MathsOperators 项目的另一个版本。该版本通过仔细使用一些小方法进行了改进。

## 检查方法定义

- 1. 如果 Visual Studio 2010 未运行，请启动它。
- 2. 在文档文件夹的 \Microsoft Press\Visual CSharp Step By Step\Chapter 3\Methods 文件夹中打开 Methods 项目。
- 3. 在“调试”菜单上，单击“不启动调试”。

Visual Studio 2010 生成并运行应用程序。

- 4. 重新熟悉应用程序及其工作原理，然后单击“退出”。
- 5. 在“代码和文本编辑器”窗口中显示 MainWindow.xaml.cs 的代码。
- 6. 在“代码和文本编辑器”窗口中，找到 addValues 方法。

该方法如下所示：

```
private int addValues(int leftHandSide, int rightHandSide)
{
    expression.Text = leftHandSide.ToString() + " + " + rightHandSide.ToString();
    return leftHandSide + rightHandSide;
}
```

addValues 方法包含两条语句。第一条语句在窗体上的 expression 文本框中显示正在执行的计算。参数 leftHandSide 和 rightHandSide 的值被转换为字符串（使用您在第 2 章中遇到的 ToString 方法），并与中间的加号运算符 (+) 的字符串表示形式连接在一起。

第二条语句使用 + 运算符将 leftHandSide 和 rightHandSide int 变量的值相加，并返回此操作的结果。请记住，将两个 int 值相加会创建另一个 int 值，因此 addValues 方法的返回类型是 int。

如果您查看 int subtractValues、multiplyValues、divideValues 和 remainderValues 方法，您会发现它们遵循类似的模式。

- 7. 在“代码和文本编辑器”窗口中，找到 showResult 方法。

showResult 方法如下所示：

```
private void showResult(int answer)
{
    result.Text = answer.ToString();
}
```

此方法包含一条语句，该语句在 result 文本框中显示 answer 参数的字符串表示形式。它不返回值，因此此方法的类型是 void。

Tip 方法没有最小长度。如果方法有助于避免重复并使程序更易于理解，那么无论方法多么小，它都是有用的。方法也没有最大长度，但通常您希望保持方法代码足够小以完成工作。如果方法超过一屏的长度，请考虑将其拆分为更小的方法以提高可读性。

## 调用方法

方法存在就是为了被调用！您按名称调用方法来请求它执行其任务。如果方法需要信息（由其参数指定），则必须提供所请求的信息。如果方法返回信息（由其返回类型指定），则应以某种方式捕获此信息。

## 指定方法调用语法

C# 方法调用的语法如下：

```
result = methodName ( argumentList )
```

- methodName 必须与您要调用的方法的名称完全匹配。请记住，C# 是区分大小写的语言。
- result = 子句是可选的。如果指定，由 result 标识的变量包含方法返回的值。如果方法是 void（即，它不返回值），则必须省略语句中的 result = 子句。如果您不指定 result = 子句且方法确实返回值，则方法运行但返回值被丢弃。
- argumentList 提供方法接受的可选信息。您必须为每个参数提供一个参数，并且每个参数的值必须与其对应参数的类型兼容。如果您要调用的方法有两个或更多参数，则必须用逗号分隔参数。

Important 您必须在每个方法调用中包含括号，即使在调用没有参数的方法时也是如此。

为了澄清这些点，请再看一遍 addValues 方法：

```
int addValues(int leftHandSide, int rightHandSide)
{
    // ...
}
```

addValues 方法有两个 int 参数，因此您必须用两个用逗号分隔的 int 参数调用它：

```
addValues(39, 3); // okay
```

您也可以用 int 变量的名称替换文字值 39 和 3。这些变量中的值随后作为参数传递给方法，如下所示：

```
int arg1 = 99;
int arg2 = 1;
addValues(arg1, arg2);
```

如果您以其他方式尝试调用 addValues，由于以下示例中描述的原因，您可能不会成功：

```
addValues; // compile-time error, no parentheses
addValues(); // compile-time error, not enough arguments
addValues(39); // compile-time error, not enough arguments
addValues("39", "3"); // compile-time error, wrong types
```

addValues 方法返回一个 int 值。此 int 值可以在任何可以使用 int 值的地方使用。请考虑这些示例：

```
int result = addValues(39, 3); // on right-hand side of an assignment
showResult(addValues(39, 31)); // as argument to another method call
```

以下练习继续查看 Methods 应用程序。这次您将检查一些方法调用。

## 检查方法调用

- 1. 返回到 Methods 项目。（如果您是从上一个练习继续，则此项目已在 Visual Studio 2010 中打开。如果不是，请从文档文件夹的 \Microsoft Press\Visual CSharp Step By Step\Chapter 3\Methods 文件夹中打开它。）
- 2. 在“代码和文本编辑器”窗口中显示 MainWindow.xaml.cs 的代码。
- 3. 找到 calculateClick 方法，并查看该方法在 try 语句和左大括号之后的前两条语句。（我们将在第 6 章“管理错误和异常”中介绍 try 语句的用途。）

语句如下：

```
int leftHandSide = System.Int32.Parse(lhsOperand.Text);
int rightHandSide = System.Int32.Parse(rhsOperand.Text);
```





这两条语句声明了两个名为 leftHandSide 和 rightHandSide 的 int 变量。然而，有趣的部分在于变量的初始化方式。在这两种情况下，都会调用 System.Int32 类的 Parse 方法。（System 是一个命名空间，Int32 是该命名空间中的类名。）你以前见过这个方法；它接受一个字符串参数并将其转换为 int 值。这两行代码会获取用户在窗体上的 lhsOperand 和 rhsOperand 文本框控件中输入的任何内容，并将其转换为 int 值。

- 4. 查看 calculatedClick 方法中的第四条语句（在 if 语句和另一个左花括号之后）：

```
calculatedValue = addValues(leftHandSide, rightHandSide);
```

这条语句调用 addValues 方法，将 leftHandSide 和 rightHandSide 变量的值作为参数传递。addValues 方法返回的值存储在 calculatedValue 变量中。

- 5. 查看下一条语句：

```
showResult(calculatedValue);
```

这条语句调用 showResult 方法，将 calculatedValue 变量中的值作为参数传递。showResult 方法不返回值。

- 6. 在“代码和文本编辑器”窗口中，找到你之前查看过的 showResult 方法。该方法的唯一语句如下：

```
result.Text = answer.ToString();
```

请注意，ToString 方法调用使用了括号，即使没有参数。

> 提示 你可以通过在方法名前加上对象名称来调用属于其他对象的方法。在前面的示例中，表达式 answer.ToString() 调用属于名为 answer 的对象的名为 ToString 的方法。

## 应用作用域

在一些示例中，你可以看到可以在方法内创建变量。这些变量在定义处开始存在，同一方法中的后续语句随后可以使用这些变量；变量只能在创建后才能使用。当方法结束时，这些变量会消失。

如果变量可以在程序的特定位置使用，则该变量在该位置处于作用域内。换句话说，变量的作用域仅仅是该变量可用的程序区域。作用域既适用于方法，也适用于变量。标识符（变量或方法）的作用域与引入该标识符的声明在程序中的位置相关联，你将在后面了解这一点。

## 定义局部作用域

构成方法体的左花括号和右花括号定义了一个作用域。你在方法体内声明的任何变量都属于该方法的作用域；当方法结束时，这些变量会消失，并且只能由在该方法中运行的代码访问。这些变量称为局部变量，因为它们局限于声明它们的方法；它们不在任何其他方法的作用域内。这种安排意味着你不能使用局部变量在方法之间共享信息。请看这个示例：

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

此代码无法编译，因为 anotherMethod 正在尝试使用不在作用域内的变量 myVar。变量 myVar 仅可用于 firstMethod 中且出现在声明 myVar 的代码行之后的语句。

## 定义类作用域

构成类体的左花括号和右花括号也会创建一个作用域。你在类体内（但不在方法内）声明的任何变量都属于该类的作用域。类定义的变量的正确 C# 名称是字段。与局部变量不同，你可以使用字段在方法之间共享信息。请看这个示例：

```
class Example
{
    void firstMethod()
    {
        myField = 42; // ok
        ...
    }
}
```

```
void anotherMethod()
{
    myField++; // ok
    ...
}
int myField = 0;
}
```

变量 myField 在类中定义，但在方法 firstMethod 和 anotherMethod 之外。因此，myField 具有类作用域，可供类中所有方法使用。

关于这个示例还有一点需要注意。在方法中，必须先声明变量才能使用它。字段则略有不同。方法可以在定义字段的语句之前使用该字段——编译器会为你处理这些细节！

## 重载方法

如果两个标识符名称相同且在同一作用域中声明，则它们被重载。通常，重载的标识符是一个会被捕获为编译时错误的 bug。例如，如果在同一方法中声明两个同名的局部变量，编译器会报告错误。同样，如果在同一个类中声明两个同名的字段或两个相同的方法，也会得到编译时错误。考虑到到目前为止的所有内容都证明是编译时错误，这个事实似乎不值得一提。但是，有一种方法可以重载标识符，而这种方法既有用又重要。

请考虑 Console 类的 WriteLine 方法。你已经使用此方法将字符串写入屏幕。但是，在编写 C# 代码时在“代码和文本编辑器”窗口中键入 WriteLine 时，你会注意到 Microsoft IntelliSense 会给出 19 个不同的选项！WriteLine 方法的每个版本都采用不同的参数集；一个版本不采用参数并仅输出一个空行，另一个版本采用 bool 参数并输出其值的字符串表示形式（True 或 False），另一个实现采用 decimal 参数并将其作为字符串输出，依此类推。在编译时，编译器会查看你传入的参数的类型，然后调用具有匹配参数集的方法版本。请看这个示例：

```
static void Main()
{
    Console.WriteLine("The answer is ");
    Console.WriteLine(42);
}
```

重载主要在需要对不同数据类型执行相同操作时很有用。当不同的实现具有不同的参数集时，你可以重载方法；也就是说，它们名称相同但参数数量不同，或参数类型不同。允许此功能是为了在调用方法时，你可以提供一个逗号分隔的参数列表，编译器使用参数的数量和类型来选择其中一个重载方法。但是，请注意，虽然你可以重载方法的参数，但不能重载方法的返回类型。换句话说，你不能声明两个名称相同且仅在返回类型上不同的方法。（编译器很聪明，但也没那么聪明。）

## 编写方法

在以下练习中，你将创建一个方法，用于计算顾问按固定日费率在给定的咨询天数内应收取的费用。你将先开发应用程序的逻辑，然后使用“生成方法存根向导”来帮助你编写此逻辑使用的方法。接下来，你将在控制台应用程序中运行这些方法以了解程序。最后，你将使用 Visual Studio 2010 调试器在方法调用运行时逐过程进入和退出。

## 开发应用程序的逻辑

- 1. 使用 Visual Studio 2010，打开“文档”文件夹中 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 3\\DailyRate 文件夹下的 DailyRate 项目。

- 2. 在“解决方案资源管理器”中，双击文件 Program.cs 以在“代码和文本编辑器”窗口中显示程序的代码。

- 3. 将以下语句添加到 run 方法体中，位于左花括号和右花括号之间：

```
double dailyRate = readDouble("Enter your daily rate: ");
int noOfDays = readInt("Enter the number of days: ");
writeFee(calculateFee(dailyRate, noOfDays));
```

当应用程序启动时，run 方法由 Main 方法调用。（调用它的方式需要了解类，我们将在第 7 章“创建和管理类和对象”中介绍。）

你刚刚添加到 run 方法的代码块会调用 readDouble 方法（你将很快编写该方法）以询问用户顾问的日费率。下一条语句调用 readInt 方法（你也将编写该方法）以获取天数。最后，调用 writeFee 方法（待编写）以在屏幕上显示结果。请注意，传递给 writeFee 的值是 calculateFee 方法（你需要编写的最后一个方法）返回的值，该方法采用日费率和天数并计算应支付的总费用。





> 注意 你尚未编写 readDouble、readInt、writeFee 或 calculateFee 方法，因此在键入此代码时，IntelliSense 不会显示这些方法。暂时不要尝试生成应用程序，因为生成会失败。

## 使用“生成方法存根”向导编写方法

- 1. 在“代码和文本编辑器”窗口中，右键单击 run 方法中的 readDouble 方法调用。

将出现包含用于生成和编辑代码的有用命令的快捷菜单，如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_87_0.png)

- 2. 在快捷菜单上，指向“生成”，然后单击“方法存根”。

Visual Studio 会检查 readDouble 方法的调用，确定其参数和返回值的类型，并生成带有默认实现的方法，如下所示：

```
private double readDouble(string p)
{
    throw new NotImplementedException();
}
```

新方法仅包含一个 throw 限定符（在第 7 章中介绍）。方法体当前只是抛出 NotImplementedException。（异常在第 6 章中介绍。）你将在下一步中使用自己的代码替换方法体。

- 3. 从 readDouble 方法中删除 throw new NotImplementedException(); 语句，并用以下代码行替换它：

```
Console.Write(p);
string line = Console.ReadLine();
return double.Parse(line);
```

此代码块将变量 p 中的字符串显示到屏幕上。该变量是调用方法时传入的字符串参数，其中包含提示用户输入每日费率的消息。

> 注意 Console.Write 方法与你在以前的练习中使用过的 Console.WriteLine 语句类似，区别在于它在消息后不输出换行符。

用户键入一个值，该值通过 ReadLine 方法读入字符串，并通过 double.Parse 方法转换为 double。结果作为方法调用的返回值传回。

> 注意 ReadLine 方法是 WriteLine 的配套方法；它从键盘读取用户输入，在用户按 Enter 键时结束。用户键入的文本作为返回值传回。文本作为字符串值返回。

- 4. 在 run 方法中，右键单击 run 方法中的 readInt 方法调用，指向“生成”，然后单击“方法存根”以生成 readInt 方法。

将生成 readInt 方法，如下所示：

```
private int readInt(string p)
{
    throw new NotImplementedException();
}
```

- 5. 将 readInt 方法体中的 throw new NotImplementedException(); 语句替换为以下代码：

```
Console.Write(p);
string line = Console.ReadLine();
return int.Parse(line);
```

此代码块与 readDouble 方法的代码类似。唯一的区别是该方法返回 int 值，因此使用 int.Parse 方法将用户键入的字符串转换为数字。

- 6. 右键单击 run 方法中的 calculateFee 方法调用，指向“生成”，然后单击“方法存根”。

将生成 calculateFee 方法，如下所示：

```
private object calculateFee(double dailyRate, int noOfDays)
{
    throw new NotImplementedException();
}
```

请注意，在此情况下，Visual Studio 使用传入的参数名称来生成参数名称。（如果不合适，你当然可以更改参数名称。）更引人注目的是方法返回的类型，即 object。Visual Studio 无法从方法被调用的上下文中确定方法应返回的确切值类型。object 类型仅表示“东西”，当你向方法添加代码时，应将其更改为所需的类型。你将在第 7 章中了解有关 object 类型的更多信息。

- 7. 更改 calculateFee 方法的定义，使其返回 double，如下面的粗体所示：

```
private double calculateFee(double dailyRate, int noOfDays)
{
    throw new NotImplementedException();
}
```

- 8. 将 calculateFee 方法的主体替换为以下语句，该语句通过将两个参数相乘来计算应付费用，然后返回它：

```
return dailyRate * noOfDays;
```

- 9. 右键单击 run 方法中的 writeFee 方法调用，然后单击“生成方法存根”。

请注意，Visual Studio 使用 calculateFee 方法的定义来确定其参数应为 double。此外，方法调用不使用返回值，因此方法的类型为 void：

```
private void writeFee(double p)
{
    ...
}
```

![](img/463ad6792591f4a313df4fe3bda5f9d3_89_0.png)

提示 如果你对语法足够熟悉，也可以直接在“代码和文本编辑器”窗口中键入方法来编写方法。你不必始终使用“生成”菜单选项。

## 10. 在 writeFee 方法中键入以下语句：

```
Console.WriteLine("The consultant's fee is: {0}", p * 1.1);
```

> 注意 此版本的 WriteLine 方法演示了格式字符串的用法。作为 WriteLine 方法第一个参数使用的字符串中的文本 {0} 是一个占位符，在运行时对字符串后面的表达式 (p * 1.1) 求值时，该占位符将被替换为该表达式的值。使用此技术优于替代方案，例如将表达式 p * 1.1 的值转换为字符串并使用 + 运算符将其与消息连接。

## 11. 在“生成”菜单上，单击“生成解决方案”。

## 重构代码

Visual Studio 2010 的一项非常有用的功能是能够重构代码。

偶尔，你会发现自己在应用程序的多个位置编写了相同（或相似）的代码。发生这种情况时，请选中刚键入的代码块，在“重构”菜单上单击“提取方法”。将出现“提取方法”对话框，提示你输入要创建的新方法的名称（该方法将包含此代码）。键入名称，然后单击“确定”。将创建包含你代码的新方法，并且你键入的代码将被替换为对该方法的调用。“提取方法”还足够智能，可以确定方法是否应接受任何参数并返回值。

## 测试程序

- 1. 在“调试”菜单上，单击“启动不调试”。

Visual Studio 2010 生成程序并运行它。将出现一个控制台窗口。

- 2. 在“输入你的每日费率”提示处，键入 525 然后按 Enter。

- 3. 在“输入天数”提示处，键入 17 然后按 Enter。

程序将以下消息写入控制台窗口：

```
The consultant's fee is: 9817.5
```

- 4. 按 Enter 键关闭应用程序并返回到 Visual Studio 2010 编程环境。

在下一个练习中，你将使用 Visual Studio 2010 调试器以慢动作运行程序。你将看到每个方法何时被调用（称为逐入方法），然后看到每个 return 语句如何将控制权转移回调用方（也称为逐出方法）。在逐入和逐出方法时，你将使用“调试”工具栏上的工具。但是，当应用程序在调试模式下运行时，相同的命令也可在“调试”菜单上使用。

## 使用 Visual Studio 2010 调试器逐过程执行方法

- 1. 在“代码和文本编辑器”窗口中，找到 run 方法。

- 2. 将鼠标移动到 run 方法中的第一条语句：

```
double dailyRate = readDouble("Enter your daily rate: ");
```

- 3. 在该行上的任意位置右键单击，在快捷菜单上单击“运行到光标处”。

程序启动并运行，直到到达 run 方法中的第一条语句，然后暂停。“代码和文本编辑器”窗口左边距中的黄色箭头指示当前语句，该语句也带有黄色背景突出显示。

- 4. 在“视图”菜单上，指向“工具栏”，然后确保已选中“调试”工具栏。

如果“调试”工具栏不可见，则将打开它。它可能与其他工具栏一起停靠。如果看不到工具栏，请尝试使用“视图”菜单上的“工具栏”命令将其隐藏，并注意哪些按钮消失了。然后再次显示工具栏。“调试”工具栏如下所示（尽管 Visual Studio 2010 与 Microsoft Visual C# 2010 Express 之间的工具栏略有不同——它右侧不包含“断点”按钮）：

![](img/463ad6792591f4a313df4fe3bda5f9d3_91_0.png)

> 提示 若要使“调试”工具栏在其自己的窗口中显示，请使用工具栏左端的句柄将其拖到“代码和文本编辑器”窗口上方。

- 5. 在“调试”工具栏上，单击“逐入”按钮。（这是从左数的第六个按钮。）

此操作会导致调试器逐入正在调用的方法。黄色光标将跳转到 readDouble 方法开头处的左大括号。





- 6. 再次单击“逐语句”。光标移至第一条语句：

  Console.Write(p);

> 提示 你也可以按 F11 键，而无需在“调试”工具栏上反复单击“逐语句”。

- 7. 在“调试”工具栏上，单击“单步过程”。（这是从左数的第七个按钮。）

  此操作会导致方法执行下一条语句而不对其进行调试（即不步入该语句）。黄色光标移动到方法的第二条语句，程序在控制台窗口中显示“Enter your daily rate”提示，然后返回到 Visual Studio 2010。（控制台窗口可能隐藏在 Visual Studio 后面。）

> 提示 你也可以按 F10 键，而无需在“调试”工具栏上单击“单步过程”。

- 8. 在“调试”工具栏上，单击“单步过程”。

  这一次，黄色光标消失，控制台窗口获得焦点，因为程序正在执行 Console.ReadLine 方法，并正在等待你输入内容。

- 9. 在控制台窗口中键入 525，然后按 Enter 键。

  控制权返回到 Visual Studio 2010。黄色光标出现在方法的第三行。

- 10. 将鼠标悬停在方法第二行或第三行的 line 变量引用上。（两者皆可。）

  将出现一个屏幕提示，显示 line 变量的当前值（“525”）。在逐语句执行方法时，你可以使用此功能来确保变量已设置为预期值。

- 11. 在“调试”工具栏上，单击“单步退出”。（这是从左数的第八个按钮。）

  此操作会导致当前方法不间断地继续运行至结束。readDouble 方法完成，黄色光标重新放置在 run 方法的第一条语句处。

> 提示 你也可以按 Shift+F11 键，而无需在“调试”工具栏上单击“单步退出”。

- 12. 在“调试”工具栏上，单击“逐语句”。

黄色光标移动到 run 方法的第二条语句：

```
int noOfDays = readInt("Enter the number of days: ");
```

- 13. 在“调试”工具栏上，单击“单步过程”。

这一次，你选择运行该方法而不逐语句执行。控制台窗口再次出现，提示你输入天数。

- 14. 在控制台窗口中键入 17，然后按 Enter 键。

控制权返回到 Visual Studio 2010。黄色光标移动到 run 方法的第三条语句：

```
writeFee(calculateFee(dailyRate, noOfDays));
```

- 15. 在“调试”工具栏上，单击“逐语句”。

黄色光标跳转到 calculateFee 方法起始处的左花括号。此方法首先被调用，在 writeFee 之前调用，因为此方法返回的值被用作 writeFee 的参数。

- 16. 在“调试”工具栏上，单击“单步过程”。

黄色光标跳回到 run 方法的第三条语句。

- 17. 在“调试”工具栏上，单击“逐语句”。

这一次，黄色光标跳转到 writeFee 方法起始处的左花括号。

- 18. 将鼠标放在方法定义中的 p 变量上。

p 的值 8925.0 将在屏幕提示中显示。

- 19. 在“调试”工具栏上，单击“单步退出”。

消息“The consultant's fee is: 9817.5”在控制台窗口中显示。（如果控制台窗口隐藏在 Visual Studio 2010 后面，你可能需要将其置于前台才能显示。）黄色光标返回到 run 方法中的第三条语句。

- 20. 在“调试”工具栏上，单击“继续”（工具栏上的第一个按钮），以使程序继续运行而不在每条语句处停止。

**提示** 你也可以按 F5 键在调试器中继续执行。

应用程序完成并停止运行。

## 使用可选参数和命名参数

你已经了解，通过定义重载方法，可以实现采用不同参数的方法的不同版本。在构建使用重载方法的应用程序时，编译器将确定应使用每个方法的哪个特定实例来满足每个方法调用。这是许多面向对象语言的常见功能，而不仅仅是 C#。

但是，开发人员可用于构建 Windows 应用程序和组件的其他语言和技术并不遵循这些规则。C# 及其他为 .NET Framework 设计的语言的一个关键功能是能够与使用其他技术编写的应用程序和组件进行互操作。Microsoft Windows 使用的主要技术之一是组件对象模型（COM）。COM 不支持重载方法，而是使用可以采用可选参数的方法。为了更轻松地将 COM 库和组件纳入 C# 解决方案，C# 也支持可选参数。

可选参数在其他情况下也很有用。当参数类型变化不足以使编译器区分实现时，无法使用重载，可选参数提供了一种紧凑且简单的解决方案。例如，请考虑以下方法：

```csharp
public void DoWorkWithData(int intData, float floatData, int moreIntData)
{
    ...
}
```

DoWorkWithData 方法采用三个参数：两个 int 和一个 float。现在假设你想提供仅采用两个参数（intData 和 floatData）的 DoWorkWithData 实现。你可以像这样重载该方法：

```csharp
public void DoWorkWithData(int intData, float floatData)
{
    ...
}
```

如果你编写调用 DoWorkWithData 方法的语句，可以提供两个或三个适当类型的参数，编译器将使用类型信息来确定调用哪个重载：

```csharp
int arg1 = 99;
float arg2 = 100.0F;
int arg3 = 101;

DoWorkWithData(arg1, arg2, arg3); // Call overload with three parameters
DoWorkWithData(arg1, arg2); // Call overload with two parameters
```

但是，假设你想实现仅采用第一个参数和第三个参数的两个其他版本的 DoWorkWithData。你可能会尝试这样做：

```csharp
public void DoWorkWithData(int intData)
{
    ...
}
```

```csharp
public void DoWorkWithData(int moreIntData)
{
    ...
}
```

问题在于，对编译器而言，这两个重载看起来相同，你的代码将无法编译，并改为生成错误“类型“typename”已定义名为“DoWorkWithData”且具有相同参数类型的成员。”要理解原因，如果此代码合法，请考虑以下语句：

```csharp
int arg1 = 99;
int arg3 = 101;

DoWorkWithData(arg1);
DoWorkWithData(arg3);
```

对 DoWorkWithData 的调用将调用哪个重载或哪些重载？使用可选参数和命名参数可以帮助解决此问题。

## 定义可选参数

定义方法时，通过为参数提供默认值来指定该参数是可选的。你使用赋值运算符指示默认值。在接下来显示的 optMethod 方法中，第一个参数是必需的，因为它未指定默认值，但第二个和第三个参数是可选的：

```csharp
void optMethod(int first, double second = 0.0, string third = "Hello")
{
    ...
}
```

必须在任何可选参数之前指定所有必需参数。

调用采用可选参数的方法与调用任何其他方法的方式相同；你指定方法名并提供任何必要的参数。采用可选参数的方法的区别在于，你可以省略相应的参数，方法在运行时将使用默认值。在以下示例代码中，对 optMethod 方法的第一个调用为所有三个参数提供值。第二个调用仅指定两个参数，这些值应用于第一个和第二个参数。第三个参数在方法运行时接收默认值“Hello”。

```csharp
optMethod(99, 123.45, "World"); // Arguments provided for all three parameters
optMethod(100, 54.321); // Arguments provided for 1st two parameters only
```

## 传递命名参数

默认情况下，C# 使用方法调用中每个参数的位置来确定它们应用于哪个参数。因此，前一部分显示的第二个示例方法将两个参数传递给 optMethod 方法的第一个和第二个参数，因为这是它们在方法声明中出现的顺序。C# 还允许你按名称指定参数，此功能让你可以按不同顺序传递参数。要将参数作为命名参数传递，请提供参数名称、冒号以及要使用的值。以下示例执行与前一部分所示相同的功能，只是参数按名称指定：

```csharp
optMethod(first : 99, second : 123.45, third : "World");
optMethod(first : 100, second : 54.321);
```

命名参数让你可以按任何顺序传递参数。你可以像这样重写调用 optMethod 方法的代码：

```csharp
optMethod(third : "World", second : 123.45, first : 99);
optMethod(second : 54.321, first : 100);
```

此功能还允许你省略参数。例如，你可以调用 optMethod 方法，仅为第一个和第三个参数指定值，并为第二个参数使用默认值，如下所示：

```csharp
optMethod(first : 99, third : "World");
```

此外，你可以混合使用位置参数和命名参数。但是，如果使用此技术，必须在第一个命名参数之前指定所有位置参数：

```csharp
optMethod(99, third : "World"); // First argument is positional
```

## 使用可选参数和命名参数解决歧义

使用可选参数和命名参数可能会在代码中导致一些可能的歧义。你需要了解编译器如何解决这些歧义；否则，你可能会发现应用程序的行为出乎意料。假设你将 optMethod 方法定义为重载方法，如以下示例所示：



```
void optMethod(int first, double second = 0.0, string third = "Hello")
{
    ...
}
```

```
void optMethod(int first, double second = 1.0, string third = "Goodbye", int fourth = 100)
{
    ...
}
```

这是完全合法的 C# 代码，遵循重载方法的规则。编译器可以区分这些方法，因为它们具有不同的参数列表。但是，如果您尝试调用 optMethod 方法并省略一个或多个可选参数对应的某些参数，则可能会出现问题：

```
optMethod(1, 2.5, "World");
```

同样，这是完全合法的代码，但它运行的是 optMethod 方法的哪个版本？答案是，它运行与方法调用最匹配的版本，因此它调用接受三个参数的方法，而不是接受四个参数的版本。这很合理，那么请考虑这个例子：

```
optMethod(1, fourth: 101);
```

在这段代码中，optMethod 的调用省略了第二个和第三个参数的参数，但按名称指定了第四个参数。只有一个版本的 optMethod 匹配此调用，因此这不是问题。不过，下一个例子会让你思考！

```
optMethod(1, 2.5);
```

这一次，optMethod 方法的两个版本都不完全匹配提供的参数列表。optMethod 方法的两个版本都为第二个、第三个和第四个参数提供了可选参数。那么，这条语句是调用接受三个参数的 optMethod 版本并使用第三个参数的默认值，还是调用接受四个参数的 optMethod 版本并使用第三个和第四个参数的默认值？答案是两者都不是。编译器判定这是一个歧义的方法调用，不允许您编译应用程序。如果您尝试按以下任何语句所示调用 optMethod 方法，也会出现相同的情况并产生相同的结果：

```
optMethod(1, third: "World");
optMethod(1);
optMethod(second: 2.5, first: 1);
```

在本章的最后一个练习中，您将练习实现接受可选参数的方法，并使用命名参数调用它们。您还将测试常见示例，了解 C# 编译器如何解析涉及可选参数和命名参数的方法调用。

## 定义和调用接受可选参数的方法

- 1. 使用 Visual Studio 2010，打开文档文件夹中 \\Microsoft Press\\Visual CSharp Step by Step\\Chapter 3\\DailyRate Using Optional Parameters 文件夹下的 DailyRate 项目。

- 2. 在解决方案资源管理器中，双击 Program.cs 文件，在代码和文本编辑器窗口中显示程序的代码。

- 3. 在 Program 类中，在 run 方法下方添加 calculateFee 方法。这是您在上一组练习中实现的同一版本的方法，只不过它带有两个具有默认值的可选参数。该方法还会打印一条消息，指示调用了 calculateFee 方法的哪个版本。（您将在后续步骤中添加此方法的重载实现。）

```csharp
private double calculateFee(double dailyRate = 500.0, int noOfDays = 1)
{
    Console.WriteLine("calculateFee using two optional parameters");
    return dailyRate * noOfDays;
}
```

- 4. 向 Program 类添加 calculateFee 方法的另一个实现，如下所示。此版本接受一个名为 dailyRate 的可选参数，类型为 double。方法体计算并返回单天的费用。

```csharp
private double calculateFee(double dailyRate = 500.0)
{
    Console.WriteLine("calculateFee using one optional parameter");
    int defaultNoOfDays = 1;
    return dailyRate * defaultNoOfDays;
}
```

- 5. 向 Program 类添加 calculateFee 方法的第三个实现。此版本不接受参数，并为日费率和天数使用硬编码值。

```csharp
private double calculateFee()
{
    Console.WriteLine("calculateFee using hardcoded values");
    double defaultDailyRate = 400.0;
    int defaultNoOfDays = 1;
    return defaultDailyRate * defaultNoOfDays;
}
```

- 6. 在 run 方法中，添加以下调用 calculateFee 并显示结果的语句：

```csharp
public void run()
{
    double fee = calculateFee();
    Console.WriteLine("Fee is {0}", fee);
}
```

- 7. 在“调试”菜单上，单击“不启动调试”以生成并运行程序。程序在控制台窗口中运行并显示以下消息：

```
calculateFee using hardcoded values
Fee is 400
```

run 方法调用了不接受参数的 calculateFee 版本，而不是接受可选参数的任一实现。这是因为这是与方法调用最匹配的版本。

按任意键关闭控制台窗口并返回 Visual Studio。

- 8. 在 run 方法中，修改调用 calculateFee 的语句，如本代码示例中以粗体显示的内容所示：

```csharp
public void run()
{
    double fee = calculateFee(650.0);
    Console.WriteLine("Fee is {0}", fee);
}
```

- 9. 在“调试”菜单上，单击“不启动调试”以生成并运行程序。程序显示以下消息：

```
calculateFee using one optional parameter
Fee is 650
```

这一次，run 方法调用了接受一个可选参数的 calculateFee 版本。与之前一样，这是因为这是与方法调用最匹配的版本。

按任意键关闭控制台窗口并返回 Visual Studio。

- 10. 在 run 方法中，再次修改调用 calculateFee 的语句：

```csharp
public void run()
{
    double fee = calculateFee(500.0, 3);
    Console.WriteLine("Fee is {0}", fee);
}
```

- 11. 在“调试”菜单上，单击“不启动调试”以生成并运行程序。程序显示以下消息：

```
calculateFee using two optional parameters
Fee is 1500
```

正如您从前两个案例中可能预期的那样，run 方法调用了接受两个可选参数的 calculateFee 版本。

按任意键关闭控制台窗口并返回 Visual Studio。

- 12. 在 run 方法中，修改调用 calculateFee 的语句并按名称指定 dailyRate 参数：

```csharp
public void run()
{
    double fee = calculateFee(dailyRate: 375.0);
    Console.WriteLine("Fee is {0}", fee);
}
```

- 13. 在“调试”菜单上，单击“不启动调试”以生成并运行程序。程序显示以下消息：

```
calculateFee using one optional parameter
Fee is 375
```

与之前一样，run 方法调用了接受一个可选参数的 calculateFee 版本。将代码更改为使用命名参数不会更改编译器在此示例中解析方法调用的方式。按任意键关闭控制台窗口并返回 Visual Studio。

- 14. 在 run 方法中，修改调用 calculateFee 的语句并按名称指定 noOfDays 参数：

```csharp
public void run()
{
    double fee = calculateFee(noOfDays: 4);
    Console.WriteLine("Fee is {0}", fee);
}
```

- 15. 在“调试”菜单上，单击“不启动调试”以生成并运行程序。程序显示以下消息：

```
calculateFee using two optional parameters
Fee is 2000
```

这一次，run 方法调用了接受两个可选参数的 calculateFee 版本。方法调用省略了第一个参数 (dailyRate) 并按名称指定了第二个参数。这是与调用匹配的唯一 calculateFee 方法版本。按任意键关闭控制台窗口并返回 Visual Studio。

- 16. 修改接受两个可选参数的 calculateFee 方法的实现。将第一个参数的名称更改为 theDailyRate 并更新 return 语句，如以下代码中以粗体显示的内容所示：

```csharp
private double calculateFee(double theDailyRate = 500.0, int noOfDays = 5)
{
    Console.WriteLine("calculateFee using two optional parameters");
    return theDailyRate * noOfDays;
}
```


- 17. 在 run 方法中，修改调用 calculateFee 的语句，并按名称指定 theDailyRate 参数：

```
public void run()
{
    double fee = calculateFee(theDailyRate : 375);
    Console.WriteLine("Fee is {0}", fee);
}
```

- 18. 在“调试”菜单上，单击“不启动调试”以生成并运行程序。

程序将显示以下消息：

```
calculateFee using two optional parameters
Fee is 1875
```

上次你指定了费用但未指定每日费率（步骤 13）时，run 方法调用了接受一个可选参数的 calculateFee 版本。此次 run 方法调用了接受两个可选参数的 calculateFee 版本。在这种情况下，使用命名参数改变了编译器解析方法调用的方式。如果指定命名参数，编译器会将参数名称与方法声明中指定的参数名称进行比较，并选择具有匹配名称的参数的方法。

按任意键以关闭控制台窗口并返回到 Visual Studio。

在本章中，你学习了如何定义方法来实现命名代码块。你了解了如何将参数传递到方法中以及如何从方法返回数据。你还了解了如何调用方法、传递参数以及获取返回值。你学习了如何定义具有不同参数列表的重载方法，并了解了变量的作用域如何确定其可访问位置。随后，你使用 Visual Studio 2010 调试器逐行执行代码。最后，你学习了如何编写接受可选参数的方法以及如何使用命名参数调用方法。

- 如果要继续学习下一章
- 保持 Visual Studio 2010 运行，并转到第 4 章。

- 如果要立即退出 Visual Studio 2010

在“文件”菜单上，单击“退出”。如果出现保存对话框，请单击“是”并保存项目。

## 第 3 章 快速参考

| 要 | 执行操作 |
| --- | --- |
| 声明方法 | 在类中编写方法。例如：
int addValues(int leftHandSide, int rightHandSide)
{
... |
| 从方法内部返回值 | 在方法内部编写 return 语句。例如：
return leftHandSide + rightHandSide; |
| 在方法结束前从方法返回 | 在方法内部编写 return 语句。例如：
return; |
| 调用方法 | 编写方法名称，以及括号内的任何参数。例如：
addValues(39, 33); |
| 使用生成方法存根向导 | 右键单击对方法的调用，然后在快捷菜单上单击“生成方法存根”。 |
| 显示调试工具栏 | 在“视图”菜单上，指向“工具栏”，然后单击“调试”。 |
| 逐语句进入方法 | 在调试工具栏上，单击“逐语句进入”。
或
在“调试”菜单上，单击“逐语句进入”。 |
| 逐过程退出方法 | 在调试工具栏上，单击“逐过程退出”。
或
在“调试”菜单上，单击“逐过程退出”。 |
| 为方法指定可选参数 | 在方法声明中为参数提供默认值。例如：
void optMethod(int first, double second = 0.0,
string third = "Hello")
{
... |
| 将方法参数作为命名参数传递 | 在方法调用中指定参数名称。例如：
optMethod(first : 100, third : "World"); |

## 第 4 章

### 使用决策语句

完成本章后，你将能够：

- 声明布尔变量。
- 使用布尔运算符创建结果为 true 或 false 的表达式。
- 编写 if 语句，根据布尔表达式的结果做出决策。
- 编写 switch 语句，做出更复杂的决策。

在第 3 章“编写方法和应用作用域”中，你学习了如何将相关语句分组到方法中。你还学习了如何使用参数将信息传递给方法，以及如何使用 return 语句将信息从方法传递出去。将程序划分为一组离散方法（每个方法都旨在执行特定任务或计算）是一种必要的设计策略。许多程序需要解决大型且复杂的问题。将程序拆分为方法有助于你理解这些问题，并一次专注于解决一个部分。你还需要能够编写方法，根据情况有选择地执行不同操作。在本章中，你将了解如何完成此任务。

### 声明布尔变量

在 C# 编程世界中（与现实世界不同），一切都非黑即白、非对即错、非真即假。例如，如果你创建一个名为 x 的整数变量，将值 99 赋给 x，然后问“x 是否包含值 99？”，答案肯定是 true。如果你问“x 是否小于 10？”，答案肯定是 false。这些是布尔表达式的示例。布尔表达式的求值结果始终是 true 或 false。

> **注意** 对这些问题的答案不一定对所有其他编程语言都具有决定性。未赋值的变量具有未定义的值，例如，你不能说它肯定小于 10。此类问题是 C 和 C++ 程序中错误的常见来源。Microsoft Visual C# 编译器通过确保你在检查变量之前始终为其赋值来解决此问题。如果你尝试检查未赋值变量的内容，你的程序将无法编译。

Microsoft Visual C# 提供名为 **bool** 的数据类型。**bool** 变量可以保存两个值之一：**true** 或 **false**。例如，以下三条语句声明一个名为 `areYouReady` 的 **bool** 变量，将 **true** 赋给该变量，然后将其值写入控制台：

```
bool areYouReady;
areYouReady = true;
Console.WriteLine(areYouReady); // writes True to the console
```

### 使用布尔运算符

布尔运算符是执行计算且结果为 true 或 false 的运算符。C# 有几个非常有用的布尔运算符，最简单的是 **NOT** 运算符，由感叹号 ! 表示。! 运算符对布尔值取反，生成相反的值。在前面的示例中，如果变量 `areYouReady` 的值为 true，则表达式 `!areYouReady` 的值为 false。

### 了解相等和关系运算符

你将频繁使用的两个布尔运算符是相等运算符 == 和不等运算符 !=。你使用这些二元运算符来查找一个值是否与同一类型的另一个值相同。下表总结了这些运算符的工作原理，以名为 `age` 的 **int** 变量为例。

| 运算符 | 含义 | 示例 | age 为 42 时的结果 |
|---|---|---|---|
| == | 等于 | age == 100 | false |
| != | 不等于 | age != 0 | true |

与这两个运算符密切相关的是 **关系运算符**。你使用这些运算符来查找一个值是否小于或大于同一类型的另一个值。下表显示了如何使用这些运算符。

| 运算符 | 含义 | 示例 | age 为 42 时的结果 |
|---|---|---|---|
| < | 小于 | age < 21 | false |
| <= | 小于或等于 | age <= 18 | false |
| > | 大于 | age > 16 | true |
| >= | 大于或等于 | age >= 30 | true |

不要将相等运算符 == 与 **赋值运算符** = 混淆。表达式 `x==y` 将 `x` 与 `y` 进行比较，如果值相同，则其值为 **true**。表达式 `x=y` 将 `y` 的值赋给 `x`，并将 `y` 的值作为其结果返回。

### 了解条件逻辑运算符

C# 还提供另外两个布尔运算符：逻辑 AND 运算符（由 && 符号表示）和逻辑 OR 运算符（由 || 符号表示）。统称为条件逻辑运算符。它们的目的是将两个布尔表达式或值组合成单个布尔结果。这些二元运算符与相等和关系运算符相似，因为它们出现的表达式的值为 true 或 false，但不同之处在于它们操作的值必须是 true 或 false。

&& 运算符的结果为 true，当且仅当它操作的两个布尔表达式均为 true。例如，以下语句将 true 赋给 validPercentage，当且仅当 percent 的值大于或等于 0 且 percent 的值小于或等于 100：

```
```csharp
bool validPercentage;
validPercentage = (percent >= 0) && (percent <= 100);
```
```

> **提示** 初学者常见的错误是尝试只命名一次 `percent` 变量来合并两个测试，如下所示：
> `percent >= 0 && <= 100 // 此语句无法编译`
> 使用括号有助于避免此类错误，并且还能澄清表达式的目的。例如，比较以下两个表达式：
> `validPercentage = percent >= 0 && percent <= 100`
> 和
> `validPercentage = (percent >= 0) && (percent <= 100)`
> 两个表达式返回相同的值，因为 `&&` 运算符的优先级低于 `>>` 和 `<<`。但是，第二个表达式以更易读的方式传达了其目的。

|| 运算符的结果为 true，当它操作的任一布尔表达式为 true 时。你使用 || 运算符来确定组合中的任何一个布尔表达式是否为 true。例如，以下语句将 true 赋给 invalidPercentage，如果 percent 的值小于 0 或 percent 的值大于 100：

```
```csharp
bool invalidPercentage;
invalidPercentage = (percent < 0) || (percent > 100);
```
```




## 短路求值

&& 和 || 运算符都表现出一种称为短路求值的特性。在确定条件逻辑表达式的结果时，有时不需要对两个操作数都进行求值。例如，如果 && 运算符的左操作数求值为 false，那么无论右操作数的值如何，整个表达式的结果都必须为 false。同样，如果 || 运算符的左操作数求值为 true，那么无论右操作数的值如何，整个表达式的结果都必须为 true。在这些情况下，&& 和 || 运算符会跳过对右操作数的求值。下面是一些示例：

```
(percent >= 0) && (percent < 100)
```

在这个表达式中，如果 percent 的值小于 0，&& 左侧的布尔表达式求值为 false。这意味着整个表达式的结果必须为 false，且 && 运算符右侧的布尔表达式不会被求值。

```
(percent < 0) || (percent > 100)
```

在这个表达式中，如果 percent 的值小于 0，|| 左侧的布尔表达式求值为 true。这意味着整个表达式的结果必须为 true，且 || 运算符右侧的布尔表达式不会被求值。

如果你仔细设计使用条件逻辑运算符的表达式，可以通过避免不必要的工作来提升代码性能。将易于求值的简单布尔表达式放在条件逻辑运算符的左侧，将更复杂的表达式放在右侧。在许多情况下，你会发现程序不需要求值那些更复杂的表达式。

## 总结运算符优先级和结合性

下表总结了你迄今所学习的所有运算符的优先级和结合性。同一类别中的运算符具有相同的优先级。表中位置较高的类别中的运算符优先于位置较低的类别中的运算符。

| 类别 | 运算符 | 描述 | 结合性 |
|---|---|---|---|
| 主要 | ( ) | 优先级覆盖 | 左 |
| | ++ | 后置递增 | |
| | -- | 后置递减 | |
| 一元 | ! | 逻辑非 | 左 |
| | + | 加法 | |
| | - | 减法 | |
| | ++ | 前置递增 | |
| | -- | 前置递减 | |
| 乘法 | * / % | 乘法 除法 取余数（模） | 左 |
| 加法 | + - | 加法 减法 | 左 |
| 关系 | < <= > >= | 小于 小于或等于 大于 大于或等于 | 左 |
| 相等 | == != | 等于 不等于 | 左 |
| 条件 AND | && | 逻辑 AND | 左 |
| 条件 OR | || | 逻辑 OR | 左 |
| 赋值 | = | | 右 |

## 使用 if 语句进行决策

当你希望根据布尔表达式的结果在执行两个不同代码块之间进行选择时，可以使用 if 语句。

## 理解 if 语句语法

if 语句的语法如下（if 和 else 是 C# 关键字）：

```
if ( booleanExpression )
    statement-1;
else
    statement-2;
```

如果 booleanExpression 求值为 true，则运行 statement-1；否则，运行 statement-2。else 关键字及其后面的 statement-2 是可选的。如果没有 else 子句且 booleanExpression 为 false，则执行继续执行 if 语句后面的任何代码。

例如，下面是一个 if 语句，用于递增表示秒表秒针的变量。（目前忽略分钟。）如果 seconds 变量的值为 59，则将其重置为 0；否则，使用 ++ 运算符对其递增：

```
int seconds;
...
if (seconds == 59)
    seconds = 0;
else
    seconds++;
```

## 仅限布尔表达式！

if 语句中的表达式必须用括号括起来。此外，表达式必须是布尔表达式。在某些其他语言（尤其是 C 和 C++）中，你可以编写整数表达式，编译器会静默地将整数值转换为 true（非零）或 false（0）。C# 不支持此行为，如果你编写这样的表达式，编译器会报告错误。

如果你在 if 语句中不小心将赋值运算符 = 指定为相等测试运算符 ==，C# 编译器会识别你的错误并拒绝编译你的代码。例如：

```
int seconds;
...
if (seconds = 59) // compile-time error
...
if (seconds == 59) // ok
...
```

意外赋值是 C 和 C++ 程序中另一种常见的错误来源，它们会静默地将赋值的值（59）转换为布尔表达式（任何非零值都被视为 true），结果是 if 语句后面的代码每次都会执行。

顺便说一句，你可以使用布尔变量作为 if 语句的表达式，尽管它仍然必须用括号括起来，如下例所示：

```
bool inWord;
...
if (inWord == true) // ok, but not commonly used
...
if (inWord) // more common and considered better style
...
```

## 使用块对语句进行分组

请注意，前面所示的 if 语句语法在 if (booleanExpression) 后指定一个语句，在 else 关键字后指定一个语句。有时，当布尔表达式为 true 时，你希望执行多个语句。你可以将语句分组到一个新方法中，然后调用该新方法，但更简单的解决方案是将语句分组到一个块中。块只是一组位于左大括号和右大括号之间的语句。块还会启动一个新作用域。你可以在块中定义变量，但它们会在块结束时消失。

在下面的示例中，两个语句（将 seconds 变量重置为 0 并递增 minutes 变量）被分组到一个块中，如果 seconds 的值等于 59，则整个块会执行：

```
int seconds = 0;
int minutes = 0;
if (seconds == 59)
{
    seconds = 0;
    minutes++;
}
else
    seconds++;
```

> 重要 如果你省略大括号，C# 编译器仅将第一个语句（seconds = 0;）与 if 语句关联。后续语句（minutes++;）在程序编译时不会被编译器识别为 if 语句的一部分。此外，当编译器到达 else 关键字时，它不会将其与前面的 if 语句关联，而是会报告语法错误。

## 级联 if 语句

你可以将 if 语句嵌套在其他 if 语句中。这样，你可以将一系列布尔表达式链接在一起，它们一个接一个地进行测试，直到其中一个求值为 true。在下面的示例中，如果 day 的值为 0，则第一个测试求值为 true，并且 dayName 被赋值为字符串 "Sunday"。如果 day 的值不是 0，则第一个测试失败，控制权传递到 else 子句，该子句运行第二个 if 语句并将 day 的值与 1 进行比较。只有在第一个测试为 false 时，才会到达第二个 if 语句。同样，只有在第一个和第二个测试都为 false 时，才会到达第三个 if 语句。

```
if (day == 0)
    dayName = "Sunday";
else if (day == 1)
    dayName = "Monday";
else if (day == 2)
    dayName = "Tuesday";
else if (day == 3)
    dayName = "Wednesday";
else if (day == 4)
    dayName = "Thursday";
else if (day == 5)
    dayName = "Friday";
else if (day == 6)
    dayName = "Saturday";
else
    dayName = "unknown";
```

在下面的练习中，你将编写一个使用级联 if 语句来比较两个日期的方法。

## 编写 if 语句

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。

- 2. 打开 Selection 项目，位于你的文档文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step (Chapter 4)\\Selection 文件夹中。

- 3. 在“调试”菜单上，单击“不启动调试”。

Visual Studio 2010 生成并运行应用程序。窗体包含名为 first 和 second 的两个 DateTimePicker 控件。这些控件显示一个日历，当你单击图标时可以选择日期。两个控件最初都设置为当前日期。

- 4. 单击“比较”。

以下文本出现在文本框中：

```
first == second : False
first != second : True
first < second : False
first <= second : False
first > second : True
first >= second : True
```

布尔表达式 first == second 应该为 true，因为 first 和 second 都设置为当前日期。事实上，只有小于运算符和大于或等于运算符似乎工作正常。

![](img/463ad6792591f4a313df4fe3bda5f9d3_110_0.png)

- 5. 单击“退出”以返回到 Visual Studio 2010 编程环境。

- 6. 在“代码和文本编辑器”窗口中显示 MainWindow.xaml.cs 的代码。





- 7. 找到 compareClick 方法。它如下所示：

```
private int compareClick(object sender, RoutedEventArgs e)
{
    int diff = dateCompare(first.SelectedDate.Value, second.SelectedDate.Value);
    info.Text = "";
    show("first == second", diff == 0);
    show("first <= second", diff <= 0);
    show("first < second", diff < 0);
    show("first >= second", diff >= 0);
    show("first > second", diff > 0);
    show("first <> second", diff != 0);
}
```

此方法在用户单击窗体上的 Compare 按钮时运行。它检索窗体上第一个和第二个 DateTimePicker 控件中显示的日期值。用户在每个 DateTimePicker 控件中选择的日期可在 SelectedDate 属性中获得。您通过使用此属性的 Value 属性来检索日期。（您将在第 15 章“实现属性以访问字段”中了解更多有关属性的信息。）此属性的类型是 DateTime。DateTime 数据类型只是另一种数据类型，如 int 或 float，只不过它包含子元素，使您能够访问日期的各个部分，例如年、月或日。

compareClick 方法将两个 DateTime 值传递给 dateCompare 方法，由该方法进行比较。您将在下一步中检查 dateCompare 方法。

show 方法在窗体上的 info 文本框控件中汇总比较结果。

- 8. 找到 dateCompare 方法。它如下所示：

```
private int dateCompare(DateTime leftHandSide, DateTime rightHandSide)
{
    // TO DO
    return 42;
}
```

此方法当前在每次调用时都返回相同的值——而不是根据其参数的值返回 0、-1 或 +1。这解释了为什么应用程序未按预期工作！

此方法的目的是检查其参数并根据它们的相对值返回一个整数值；如果它们的值相同，则应返回 0；如果第一个参数的值小于第二个参数的值，则应返回 -1；如果第一个参数的值大于第二个参数的值，则应返回 +1。（如果一个日期在时间上晚于另一个日期，则认为它大于另一个日期。）您需要在此方法中实现逻辑，以正确比较两个日期。

- 9. 从 dateCompare 方法中删除 // TO DO 注释和 return 语句。

- 10. 将以下以粗体显示的语句添加到 dateCompare 方法的主体中：

```
private int dateCompare(DateTime leftHandSide, DateTime rightHandSide)
{
    int result;

    if (leftHandSide.Year < rightHandSide.Year)
        result = -1;
    else if (leftHandSide.Year > rightHandSide.Year)
        result = 1;
}
```

如果表达式 leftHandSide.Year < rightHandSide.Year 为 true，则 leftHandSide 中的日期必须早于 rightHandSide 中的日期，因此程序将 result 变量设置为 -1。否则，如果表达式 leftHandSide.Year > rightHandSide.Year 为 true，则 leftHandSide 中的日期必须晚于 rightHandSide 中的日期，并且程序将 result 变量设置为 1。

如果表达式 leftHandSide.Year < rightHandSide.Year 为 false 且表达式 leftHandSide.Year > rightHandSide.Year 也为 false，则两个日期的 Year 属性必须相同，因此程序需要比较每个日期中的月份。

- 11. 将以下以粗体显示的语句添加到 dateCompare 方法的主体中，位于您在上一步中输入的代码之后：

```
private int dateCompare(DateTime leftHandSide, DateTime rightHandSide)
{
    ...

    else if (leftHandSide.Month < rightHandSide.Month)
        result = -1;
    else if (leftHandSide.Month > rightHandSide.Month)
        result = 1;
}
```

这些语句遵循与上一步中用于比较年份相似的逻辑来比较月份。

如果表达式 leftHandSide.Month < rightHandSide.Month 为 false 且表达式 leftHandSide.Month > rightHandSide.Month 也为 false，则两个日期的 Month 属性必须相同，因此程序最终需要比较每个日期中的天数。

- 12. 将以下语句添加到 dateCompare 方法的主体中，位于您在前两步中输入的代码之后：

```
private int dateCompare(DateTime leftHandSide, DateTime rightHandSide)
{
    ...

    else if (leftHandSide.Day < rightHandSide.Day)
        result = -1;
    else if (leftHandSide.Day > rightHandSide.Day)
        result = 1;
    else
        result = 0;
    return result;
}
```

到现在您应该能识别此逻辑中的模式了。

如果 leftHandSide.Day < rightHandSide.Day 和 leftHandSide.Day > rightHandSide.Day 都为 false，则两个变量的 Day 属性中的值必须相同。Month 值和 Year 值也必须分别相同，程序逻辑才能运行至此，因此两个日期必须相同，并且程序将 result 的值设置为 0。

最后一条语句返回 result 变量中存储的值。

- 13. 在“调试”菜单上，单击“启动但不调试”。

应用程序将重新生成并重新启动。再次，两个 DateTimePicker 控件 first 和 second 都设置为当前日期。

- 14. 单击 Compare。

以下文本出现在文本框中：

```
first = second : True
first <> second : False
first < second : False
first <= second : True
first > second : False
first >= second : True
```

这些是相同日期的正确结果。

- 15. 单击第二个 DateTimePicker 控件的图标，然后在出现的日历中单击明天的日期。

- 16. 单击 Compare。

以下文本出现在文本框中：

```
first = second : False
first <> second : True
first < second : True
first <= second : True
first > second : False
first >= second : False
```

同样，当第一个日期早于第二个日期时，这些是正确的结果。

- 17. 测试一些其他日期，并验证结果是否符合您的预期。完成后单击 Quit。

## 在实际应用程序中比较日期

现在您已经了解了如何使用相当长且复杂的一系列 `if` 和 `else` 语句，我应该提到，这不是您在实际应用程序中比较日期所使用的技术。在 Microsoft .NET Framework 类库中，日期使用一种名为 `DateTime` 的特殊类型来保存。如果您查看前一练习中编写的 `dateCompare` 方法，您会发现两个参数 `leftHandSide` 和 `rightHandSide` 是 `DateTime` 值。您编写的逻辑仅比较这些变量的日期部分——还有一个时间元素。要使两个 `DateTime` 值被视为相等，它们不仅应具有相同的日期，还应具有相同的时间。比较日期和时间是如此常见的操作，以至于 `DateTime` 类型有一个名为 `Compare` 的内置方法专门用于此目的。`Compare` 方法接受两个 `DateTime` 参数并比较它们，返回一个值，指示第一个参数是否小于第二个参数（在这种情况下结果为负数）；第一个参数是否大于第二个参数（在这种情况下结果为正数）；或者两个参数是否表示相同的日期和时间（在这种情况下结果为 0）。

## 使用 switch 语句

有时，当您编写级联 `if` 语句时，所有 `if` 语句看起来都很相似，因为它们都计算相同的表达式。唯一的区别是，每个 `if` 都将表达式的结果与不同的值进行比较。例如，请考虑以下使用 `if` 语句检查 `day` 变量中的值并确定是星期几的代码块：

```
if (day == 0)
    dayName = "Sunday";
else if (day == 1)
    dayName = "Monday";
else if (day == 2)
    dayName = "Tuesday";
else if (day == 3)
    dayName = "Wednesday";
...
else
    dayName = "Unknown";
```

在这些情况下，您通常可以将级联 `if` 语句重写为 `switch` 语句，以使您的程序更高效且更易读。





## 了解 switch 语句语法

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

对控制表达式求值一次。然后控制权跳转到由常量表达式标识的代码块，该常量表达式的值等于控制表达式的结果。（该标识符称为 case 标签。）执行一直运行到 break 语句，此时 switch 语句结束，程序继续执行 switch 语句右花括号后的第一条语句。如果没有任何常量表达式的值等于控制表达式的值，则可选 default 标签下方的语句将运行。

> 注意 每个常量表达式值必须唯一，因此控制表达式只能与其中一个匹配。如果控制表达式的值与任何常量表达式值都不匹配且没有 default 标签，则程序执行将继续执行 switch 语句右花括号后的第一条语句。

例如，可以将前面的级联 if 语句重写为以下 switch 语句：

```
switch ( day )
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

## 遵循 switch 语句规则

switch 语句非常有用，但不幸的是，你并不总能在想要的时候使用它。你编写的任何 switch 语句都必须遵循以下规则：

- 只能在原始数据类型（如 int 或 string）上使用 switch。对于任何其他类型（包括 float 和 double），必须使用 if 语句。
- case 标签必须是常量表达式，例如 42 或 “42”。如果需要在运行时计算 case 标签值，必须使用 if 语句。
- case 标签必须是唯一的表达式。换句话说，两个 case 标签不能具有相同的值。
- 可以通过提供一系列 case 标签且中间没有语句来指定要为多个值运行相同的语句，在这种情况下，列表中最后一个标签的代码将为该列表中的所有情况执行。但是，如果标签有一个或多个关联语句，则执行不能穿透到后续标签，编译器会生成错误。例如：

```csharp
switch (trumps)
{
    case Hearts :
    case Diamonds :    // Fall-through allowed – no code between labels
        color = "Red";    // Code executed for Hearts and Diamonds
        break;
    case Clubs :
        color = "Black";
    case Spades :    // Error – code between labels
        color = "Black";
        break;
}
```

注意 break 语句是停止穿透的最常见方式，但也可以使用 return 语句或 throw 语句。throw 语句在第 6 章“管理错误和异常”中描述。

### switch 穿透规则

因为如果中间有任何代码，就不能意外地从一个 case 标签穿透到下一个，所以可以自由重新排列 switch 语句的各个部分而不影响其含义（包括 default 标签，按照惯例通常放在最后一个标签，但不必如此）。

C 和 C++ 程序员应注意，switch 语句中的每个 case（甚至 default case）都必须使用 break 语句。这是一项很好的要求；在 C 或 C++ 程序中，忘记使用 break 语句是很常见的，这会导致执行穿透到下一个标签并引起难以发现的错误。

如果你真的想这样做，可以在 C# 中使用 goto 语句跳转到下一个 case 或 default 标签来模拟 C/C++ 的穿透行为。不过，通常不建议使用 goto，本书也不会向你展示如何操作！

在接下来的练习中，你将完成一个程序，该程序读取字符串的字符并将每个字符映射到其 XML 表示形式。例如，左尖括号字符 < 在 XML 中具有特殊含义。（它用于形成元素。）如果数据包含此字符，则必须将其翻译为文本 “&lt;”，以便 XML 处理器知道它是数据而不是 XML 指令的一部分。右尖括号 (>)、和号 (&)、单引号 (’) 和双引号 (”) 字符也适用类似规则。你将编写一个 switch 语句来测试字符的值，并将特殊的 XML 字符作为 case 标签捕获。

## 编写 switch 语句

1. 如果 Visual Studio 2010 未运行，请启动它。
2. 打开 SwitchStatement 项目，位于你的文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter 4\SwitchStatement 文件夹中。
3. 在“调试”菜单上，单击“启动但不调试”。

Visual Studio 2010 生成并运行应用程序。应用程序显示一个包含两个文本框的窗体，两个文本框之间由一个 Copy 按钮分隔。

![](img/463ad6792591f4a313df4fe3bda5f9d3_117_0.png)

4. 将以下示例文本键入上方文本框：

`inRange = (lo <= number) && (hi > number);`

5. 单击 Copy。

该语句会原样复制到下方文本框中，且不会对 <、& 或 > 字符进行翻译。

6. 关闭窗体，返回到 Visual Studio 2010。

7. 在“代码和文本编辑器”窗口中显示 MainWindow.xaml.cs 的代码，并找到 copyOne 方法。

copyOne 方法将指定为其输入参数的字符复制到下方文本框中显示的文本末尾。目前，copyOne 包含一个带有单个 default 操作的 switch 语句。在接下来的几个步骤中，你将修改此 switch 语句，以将在 XML 中具有重要意义的字符转换为其 XML 映射。例如，“<”字符将转换为字符串“&lt;”。

8. 将以下语句添加到 switch 语句的左花括号之后，直接位于 default 标签之前：

```
case '<':
    target.Text += "&lt;";
    break;
```

如果当前正在复制的字符是 <，此代码会将字符串“&lt;”追加到输出文本中以替代它。

9. 将以下语句添加到 switch 语句中，位于你刚刚添加的 break 语句之后，default 标签之上：

```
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
```

> 注意 单引号 (') 和双引号 (") 在 C# 和 XML 中都有特殊含义——它们用于界定字符和字符串常量。最后两个 case 标签中的反斜杠 (\) 是转义字符，会导致 C# 编译器将这些字符视为文本而非界定符。

10. 在“调试”菜单上，单击“启动但不调试”。
11. 将以下文本键入上方文本框：

```
inRange = (lo <= number) && (hi >= number);
```

12. 单击 Copy。

该语句被复制到下方文本框中。这次，每个字符都会经过 switch 语句中实现的 XML 映射。目标文本框显示以下文本：

```
inRange = (lo &lt;= number) &&amp;&amp; (hi &gt;= number);
```

13. 尝试其他字符串，并验证所有特殊字符（<、>、&、" 和 '）都能正确处理。

14. 关闭窗体。

在本章中，你学习了布尔表达式和变量。你了解了如何在程序中使用 if 和 switch 语句配合布尔表达式进行决策，并使用布尔运算符组合布尔表达式。

- 如果你想继续学习下一章。保持 Visual Studio 2010 运行，并翻到第 5 章。
- 如果你想现在退出 Visual Studio 2010。在“文件”菜单上，单击 Exit。如果看到保存对话框，请单击 Yes 并保存项目。

## 第 4 章快速参考

| 要执行的操作 | 执行方法 | 示例 |
|---|---|---|
| 确定两个值是否相等 | 使用 == 或 != 运算符。 | answer == 42 |
| 比较两个表达式的值 | 使用 <、<=、> 或 >= 运算符。 | age >= 21 |
| 声明布尔变量 | 使用 bool 关键字作为变量的类型。 | bool inRange; |
| 创建仅在两个其他条件都为真时为真的布尔表达式 | 使用 && 运算符。 | inRange = (lo <= number) && (number <= hi); |
| 创建在两个其他条件中任一为真时为真的布尔表达式 | 使用 || 运算符。 | outOfRange = (number < to) || (hi < number); |
| 如果条件为真则运行语句 | 使用 if 语句。 | if (inRange) process(); |





| 要 | 执行此操作 | 示例 |
| :--- | :--- | :--- |
| 如果条件为真，则运行多个语句 | 使用 if 语句和块。 | `if (seconds == 59)
{
    seconds = 0;
    minutes++;
}` |
| 将不同语句与控制表达式的不同值关联 | 使用 switch 语句。 | `switch (current)
{
    case 0:
        ...
        break;
    case 1:
        ...
        break;
    default :
        ...
        break;
}` |

## 使用复合赋值和迭代语句

完成本章后，你将能够：

- 使用复合赋值运算符更新变量的值。
- 编写 while、for 和 do 迭代语句。
- 逐步执行 do 语句并观察变量值的变化。

在第 4 章“使用决策语句”中，你学习了如何使用 if 和 switch 构造有选择地运行语句。在本章中，你将了解如何使用各种迭代（或循环）语句反复运行一个或多个语句。编写迭代语句时，你通常需要控制执行的迭代次数。你可以通过使用变量、在每次迭代时更新其值，并在变量达到特定值时停止过程来实现这一点。你还将了解在这些情况下应使用的特殊赋值运算符，以更新变量的值。

### 使用复合赋值运算符

你已经了解如何使用算术运算符创建新值。例如，以下语句使用加法运算符 (+) 向控制台显示比变量 answer 大 42 的值：

```
Console.WriteLine(answer + 42);
```

你还了解如何使用赋值语句更改变量的值。以下语句使用赋值运算符将 answer 的值更改为 42：

```
answer = 42;
```

如果要向变量的值添加 42，可以组合赋值运算符和加法运算符。例如，以下语句向 answer 添加 42。该语句运行后，answer 的值比之前大 42：

```
answer = answer + 42;
```

虽然此语句有效，但你可能永远看不到经验丰富的程序员这样编写代码。向变量添加值非常常见，以至于 C# 允许你使用运算符 += 以快捷方式执行此任务。要向 answer 添加 42，可以编写以下语句：

```
answer += 42;
```

你可以使用此快捷方式将任何算术运算符与赋值运算符组合，如下表所示。这些运算符统称为复合赋值运算符。

| 不要这样写 | 这样写 |
|---|---|
| variable = variable * number; | variable *= number; |
| variable = variable / number; | variable /= number; |
| variable = variable % number; | variable %= number; |
| variable = variable + number; | variable += number; |
| variable = variable - number; | variable -= number; |

> **提示** 复合赋值运算符与简单赋值运算符共享相同的优先级和右结合性。

+= 运算符也适用于字符串；它将一个字符串追加到另一个字符串的末尾。例如，以下代码在控制台上显示“Hello John”：

```
string name = "John";
string greeting = "Hello ";
greeting += name;
Console.WriteLine(greeting);
```

不能在字符串上使用任何其他复合赋值运算符。

> **注意** 当变量递增或递减 1 时，请使用递增 (++) 和递减 (--) 运算符，而不是复合赋值运算符。例如，将 count += 1; 替换为 count++;

### 编写 while 语句

你使用 while 语句在某个条件为真时反复运行语句。while 语句的语法如下：

```
while ( booleanExpression )
    statement
```

将对布尔表达式求值，如果为真，则运行语句，然后再次对布尔表达式求值。如果表达式仍为真，则重复语句，然后再次对布尔表达式求值。此过程将持续到布尔表达式的求值结果为 false，此时 while 语句退出。执行随后继续执行 while 语句后的第一个语句。while 语句与 if 语句有许多语法相似之处（实际上，语法相同，仅关键字不同）：

- 表达式必须是布尔表达式。
- 布尔表达式必须写在括号内。
- 如果首次求值时布尔表达式的结果为 false，则语句不运行。
- 如果要在 while 语句的控制下执行两个或多个语句，必须使用大括号将这些语句分组为一个块。

以下是一个 while 语句，它将 0 到 9 的值写入控制台：

```
int i = 0;
while (i < 10)
{
    Console.WriteLine(i);
    i++;
}
```

所有 while 语句都应在某个点终止。初学者常见的错误是忘记包含一条语句，以使布尔表达式最终求值为 false 并终止循环，这会导致程序永远运行。在示例中，i++ 语句执行此角色。

> 注意 while 循环中的变量 i 控制其执行的迭代次数。这是一种常见习语，执行此角色的变量有时称为哨兵变量。

在以下练习中，你将编写一个 while 循环，以一次一行地遍历文本文件的内容，并将每一行写入窗体中的文本框。

### 编写 while 语句

- 1. 使用 Microsoft Visual Studio 2010，打开 WhileStatement 项目，该项目位于你的文档文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step(Chapter 5)\\WhileStatement 文件夹中。
- 2. 在“调试”菜单上，单击“启动但不调试”。

Visual Studio 2010 生成并运行应用程序。该应用程序是一个简单的文本文件查看器，你可以使用它选择文本文件并显示其内容。

- 3. 单击“打开文件”。
  “打开”对话框将打开。

- 4. 移动到你的文档文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 5\\WhileStatement\\ WhileStatement 文件夹。

- 5. 选择文件 MainWindow.xaml.cs，然后单击“打开”。
  文件名 MainWindow.xaml.cs 将出现在窗体上的小文本框中，但文件 MainWindow.xaml.cs 的内容不会出现在大文本框中。这是因为你尚未实现读取文件内容并显示它的代码。你将在以下步骤中添加此功能。

- 6. 关闭窗体并返回到 Visual Studio 2010。

- 7. 在“代码和文本编辑器”窗口中显示文件 MainWindow.xaml.cs 的代码，并找到 openFileDialogFileOk 方法。
  当用户在“打开”对话框中选择文件后单击“打开”按钮时，此方法将运行。该方法的当前实现如下：

```
private void openFileDialogFileOk(object sender, System.ComponentModel.CancelEventArgs e)
{
    string fullPathname = openFileDialog.FileName;
    FileInfo src = new FileInfo(fullPathname);
    filename.Text = src.Name;

    // add while loop here
}
```

第一条语句声明一个名为 fullPathname 的字符串变量，并将其初始化为 openFileDialog 对象的 FileName 属性。该属性包含用户在“打开”对话框中选择的源文件的完整名称（包括文件夹）。

> 注意 openFileDialog 对象是 OpenFileDialog 类的实例。该类提供可用于显示标准 Windows“打开”对话框、选择文件以及检索所选文件的名称和路径的方法。这是 .NET Framework 类库中提供的众多类之一，你可以使用这些类来执行要求用户选择文件的常见任务。这些类统称为常用对话框类。你将在第 23 章“收集用户输入”中了解更多有关它们的信息。

第二条语句声明一个名为 src 的 FileInfo 变量，并将其初始化为表示在“打开”对话框中选择的文件的对象。（FileInfo 是由 Microsoft .NET Framework 提供的类，你可以使用它来操作文件。）

第三条语句将 filename 控件的 Text 属性分配给 src 变量的 Name 属性。src 变量的 Name 属性保存名称



所选文件（在“打开”对话框中），但不包含文件夹名称。该语句在窗体上的文本框中显示文件名。

- 8. 将 // add while loop here 注释替换为以下语句：

```
source.Text = "";
```

source 变量指的是窗体上的大文本框。将其 Text 属性设置为空字符串 ("") 会清除当前在此文本框中显示的任何文本。

- 9. 在刚刚添加到 openFileDialogFileOk 方法中的行之后，键入以下语句：

```
TextReader reader = src.OpenText();
```

该语句声明一个名为 reader 的 TextReader 变量。TextReader 是 .NET Framework 提供的另一个类，可用于从文件等源读取字符流。它位于 System.IO 命名空间中。FileInfo 类提供 OpenText 方法用于打开文件以进行读取。该语句打开用户在“打开”对话框中选择的文件，以便 reader 变量可以读取该文件的内容。

- 10. 在之前添加到 openFileDialogFileOk 方法中的行之后，添加以下语句：

```
string line = reader.ReadLine();
```

该语句声明一个名为 line 的字符串变量，并调用 reader.ReadLine 方法将文件的第一行读入此变量。如果没有更多行可读，该方法将返回下一行文本或名为 null 的特殊值。（如果最初没有行，则文件必须为空。）

- 11. 在刚刚输入的代码之后，向 openFileDialogFileOk 方法添加以下语句：

```
while (line != null)
{
    source.Text += line + "\n";
    line = reader.ReadLine();
}
```

这是一个 while 循环，它一次迭代文件的一行，直到没有更多行可用。

while 循环开头的布尔表达式检查 line 变量中的值。如果它不是 null，则循环体通过将当前行文本追加到 source 文本框的 Text 属性（连同换行符 "\n"——TextReader 对象的 ReadLine 方法在读取每行时会去除换行符，因此代码需要将其重新添加）来显示当前行文本。然后，while 循环在执行下一次迭代之前读取下一行文本。当文件中不再有文本且 ReadLine 方法返回 null 值时，while 循环结束。

- 12. 在 while 循环末尾的右花括号之后，添加以下语句：

```
reader.Close();
```

该语句关闭文件。在使用完文件后关闭正在使用的任何文件是良好做法；这使其他应用程序可以使用该文件，并释放读取文件所需的任何内存和其他资源。

- 13. 在“调试”菜单上，单击“启动但不调试”。

- 14. 当窗体出现时，单击“打开文件”。

- 15. 在“打开文件”对话框中，转到“文档”文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step\\ Chapter 5\\WhileStatement\\WhileStatement 文件夹。选择文件 MainWindow.xaml.cs，然后单击“打开”。

这次，所选文件的内容将出现在文本框中——你应该能认出你刚才编辑的代码：

![](img/463ad6792591f4a313df4fe3bda5f9d3_126_0.png)

- 16. 浏览文本框中的文本，找到 openFileDialogFileOk 方法。验证该方法是否包含你刚才添加的代码。

- 17. 关闭窗体并返回到 Visual Studio 2010 编程环境。

## 编写 for 语句

大多数 while 语句都具有以下一般结构：

```
initialization
while (Boolean expression)
{
statement
update control variable
}
```

使用 for 语句，可以通过组合初始化、布尔表达式和更新控制变量的代码，以更正式的方式编写此类结构。你会发现 for 语句很有用，因为不太可能遗漏三个部分中的任何一个。for 语句的语法如下：

```
for (initialization; Boolean expression; update control variable)
statement
```

你可以将前面显示 0 到 9 整数的 while 循环改写为以下 for 循环：

```
for (int i = 0; i < 10; i++)
{
Console.WriteLine(i);
}
```

初始化在循环开始时只发生一次。然后，如果布尔表达式的值为 true，语句将运行。控制变量更新发生，然后重新计算布尔表达式。如果条件仍为 true，则再次执行语句，更新控制变量，再次计算布尔表达式，以此类推。

请注意，初始化只发生一次，循环体中的语句始终在更新发生之前执行，并且更新发生在布尔表达式重新计算之前。

可以省略 for 语句中的任何三个部分。如果省略布尔表达式，则默认为 true。以下 for 语句将永远运行：

```
for (int i = 0; ; i++)
{
Console.WriteLine("somebody stop me!");
}
```

如果省略初始化和更新部分，你将得到一个拼写奇怪的 while 循环：

```
int i = 0;
for (; i < 10; )
{
    Console.WriteLine(i);
    i++;
}
```

注意：for 语句的初始化、布尔表达式和更新控制变量部分必须始终用分号分隔，即使它们被省略。

如果需要，可以在 for 循环中提供多个初始化和多个更新。（只能有一个布尔表达式。）为此，请用逗号分隔各个初始化和更新，如以下示例所示：

```
for (int i = 0, j = 10; i <= j; i++, j--)
{
    ...
}
```

作为最后一个示例，以下是将前面练习中的 while 循环改写为 for 循环：

```
for (string line = reader.ReadLine(); line != null; line = reader.ReadLine())
{
    source.Text += line + '\n';
}
```

提示：即使块只包含一条语句，使用花括号明确划定 if、while 和 for 语句主体的语句块也被视为良好风格。编写块可以方便日后向块中添加语句。如果没有块，要添加另一条语句，你必须记住同时添加额外的语句和花括号，而且很容易忘记花括号。

### 了解 for 语句作用域

你可能已经注意到，可以在 for 语句的初始化部分声明变量。该变量的作用域限于 for 语句的主体，并在 for 语句结束时消失。此规则有两个重要后果。首先，for 语句结束后不能再使用该变量，因为它已不在作用域内。以下是一个示例：

```
for (int i = 0; i < 10; i++)
{
    ...
}
Console.WriteLine(i); // compile-time error
```

其次，可以将两个或多个重复使用相同变量名的 `for` 语句写在一起，因为每个变量都在不同的作用域中，如以下代码所示：

```
for (int i = 0; i < 10; i++)
{
    ...
}
```

```
for (int i = 0; i < 20; i += 2) // okay
{
    ...
}
```

### 编写 do 语句

`while` 和 `for` 语句都在循环开始时测试其布尔表达式。这意味着，如果表达式在第一次测试时的值为 `false`，则循环体不会运行，甚至一次都不会。`do` 语句不同；其布尔表达式在每次迭代后计算，因此主体始终至少执行一次。

`do` 语句的语法如下（不要忘记最后的分号）：

```
do
    statement
while (BooleanExpression);
```

如果循环主体包含多条语句，则必须使用语句块。

以下是使用 `do` 语句构建的示例版本，用于将 0 到 9 的值写入控制台：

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

在第 4 章中，你已看到 `break` 语句用于跳出 `switch` 语句。你也可以使用 `break` 语句跳出迭代语句的主体。当跳出循环时，循环会立即退出，执行继续在循环后的第一条语句处进行。循环的更新和继续条件都不会重新运行。





相比之下，continue 语句会导致程序立即执行循环的下一次迭代（在重新求值布尔表达式之后）。下面是另一个示例版本，这次使用 break 和 continue 语句，将 0 到 9 的值写入控制台：

```csharp
int i = 0;
while (true)
{
    Console.WriteLine("continue " + i);
    i++;
    if (i < 10)
        continue;
    else
        break;
}
```

这段代码糟糕透顶。许多编程指南建议谨慎使用 continue，或者根本不使用，因为它通常与难以理解的代码相关联。continue 的行为也相当微妙。例如，如果你在 for 语句内部执行 continue 语句，更新部分会在执行循环的下一次迭代之前运行。

在以下练习中，你将编写一个 do 语句，将正十进制整数转换为其八进制表示法的字符串形式。该程序基于以下算法，该算法基于一项著名的数学过程：

```
store the decimal number in the variable dec
do the following
    divide dec by 8 and store the remainder
    set dec to the quotient from the previous step
while dec is not equal to zero
combine the values stored for the remainder for each calculation in reverse order
```

例如，假设你要将十进制数 999 转换为八进制。执行以下步骤：

- 1. 将 999 除以 8。商为 124，余数为 7。
- 2. 将 124 除以 8。商为 15，余数为 4。
- 3. 将 15 除以 8。商为 1，余数为 7。
- 4. 将 1 除以 8。商为 0，余数为 1。
- 5. 按逆序组合每个步骤中计算得到的余数值。结果为 1747。这是十进制值 999 的八进制表示。

## 编写 do 语句

- 1. 使用 Visual Studio 2010，打开 DoStatement 项目，该项目位于你的文档文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 5\\DoStatement 文件夹中。

- 2. 在设计视图窗口中显示 WPF 窗体 MainWindow.xaml。

  该窗体包含一个名为 number 的文本框，用户可以在其中输入十进制数。当用户单击 Show Steps 按钮时，将生成输入数字的八进制表示。下方名为 steps 的文本框显示计算每个阶段的结果。

- 3. 在代码和文本编辑器窗口中显示 MainWindow.xaml.cs 的代码。找到 showStepsClick 方法。当用户单击窗体上的 Show Steps 按钮时，此方法会运行。目前它是空的。

- 4. 将以下以**粗体**显示的语句添加到 showStepsClick 方法中：

```csharp
private void showStepsClick(object sender, RoutedEventArgs e)
{
    int amount = int.Parse(number.Text);
    steps.Text = "";
    string current = "";
}
```

第一条语句使用 int 类型的 Parse 方法，将 number 文本框 Text 属性中的字符串值转换为 int，并将其存储在名为 amount 的局部变量中。

第二条语句通过将其 Text 属性设置为空字符串，清除下方文本框中显示的文本。

第三条语句声明一个名为 current 的字符串变量，并将其初始化为空字符串。你使用此字符串来存储用于将十进制数转换为其八进制表示的循环每次迭代中生成的数字。

- 5. 将以下以**粗体**显示的 do 语句添加到 showStepsClick 方法中：

```csharp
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

该算法反复执行整数运算，将 *amount* 变量除以 8 并确定余数；每次连续除法后的余数都构成正在构建的字符串中的下一位数字。最终，当 *amount* 减少到 0 时，循环结束。请注意，循环体必须至少运行一次。这种行为正是所需要的，因为即使是数字 0 也有一个八进制数字。

仔细查看代码，你会发现 *do* 循环内的第一条语句是：

```csharp
int nextDigit = amount % 8;
```

此语句声明一个名为 *nextDigit* 的 *int* 变量，并将其初始化为将 *amount* 中的值除以 8 后的余数。这将是 0 到 7 之间的一个数字。

*do* 循环内的下一条语句是

```csharp
amount /= 8;
```

这是一个复合赋值语句，等同于编写 *amount* = *amount* / 8；如果 *amount* 的值为 999，则此语句运行后 *amount* 的值为 124。

下一条语句是

```csharp
int digitCode = '0' + nextDigit;
```

此语句需要稍作解释！字符根据操作系统使用的字符集具有一个唯一代码。在 Microsoft Windows 操作系统常用的字符集中，字符 '0' 的代码具有整数值 48。字符 '1' 的代码是 49，字符 '2' 的代码是 50，依此类推，直到字符 '9' 的代码，其整数值为 57。C# 允许你将字符视为整数并对其进行算术运算，但这样做时，C# 使用字符的代码作为值。因此，表达式 '0' + *nextDigit* 实际上会产生 48 到 55 之间的值（请记住 *nextDigit* 将在 0 到 7 之间），对应于等效八进制数字的代码。

*do* 循环内的第四条语句是

```csharp
char digit = Convert.ToChar(digitCode);
```

此语句声明一个名为 *digit* 的 *char* 变量，并将其初始化为 *Convert.ToChar(digitCode)* 方法调用的结果。*Convert.ToChar* 方法接受一个持有字符代码的整数并返回相应的字符。例如，如果 digitCode 的值为 54，Convert.ToChar(digitCode) 将返回字符 ‘6’。

总而言之，do 循环中的前四条语句已确定代表用户输入的数字对应的最低位（最右侧）八进制数字的字符。下一项任务是将此数字前置到正在输出的字符串中，如下所示：

```csharp
current = digit + current;
```

do 循环内的下一条语句是

```csharp
steps.Text += current + "\n";
```

此语句向 Steps 文本框添加包含迄今为止为数字的八进制表示生成的数字的字符串。它还追加一个换行符，以便转换的每个阶段在文本框中占据单独一行。

最后，对循环末尾 while 子句中的条件进行求值：

```csharp
while (amount != 0)
```

因为 amount 的值尚未为 0，循环将执行另一次迭代。

在最后一个练习中，你将使用 Visual Studio 2010 调试器逐句执行前面的 do 语句，以帮助你了解其工作原理。

## 逐句执行 do 语句

- 1. 在显示 MainWindow.xaml.cs 文件的代码和文本编辑器窗口中，将光标移动到 showStepsClick 方法的第一条语句：

```csharp
int amount = int.Parse(number.Text);
```

- 2. 在第一条语句的任意位置右键单击，然后单击“运行到光标”。

- 3. 窗体出现后，在上方文本框中键入 999，然后单击 Show Steps。

程序停止，你将进入 Visual Studio 2010 调试模式。代码和文本编辑器窗口左边距中的黄色箭头指示当前语句。

- 4. 如果调试工具栏不可见，请将其显示出来。（在“视图”菜单上，指向“工具栏”，然后单击“调试”。）

- 5. 如果你使用的是 Visual Studio 2010 Professional 或 Visual Studio 2010 Standard，在调试工具栏上，单击“中断点”下拉箭头。

如果你使用的是 Visual C# 2010 Express，在调试工具栏上，单击“输出”下拉箭头。





> 注意 中断点或输出下拉箭头是调试工具栏中最右侧的图标。

将显示以下图片中的菜单：

![](img/463ad6792591f4a313df4fe3bda5f9d3_134_0.png)

> 注意 如果你使用的是 Microsoft Visual C# 2010 Express，则“输出”下拉菜单包含此图中显示内容的子集。

- 6. 在下拉菜单上，单击“局部变量”。

“局部变量”窗口将出现（如果尚未打开）。此窗口显示当前方法中局部变量的名称、值和类型，包括 amount 局部变量。请注意，amount 的当前值为 0：

![](img/463ad6792591f4a313df4fe3bda5f9d3_134_1.png)

- 7. 在“调试”工具栏上，单击“逐语句”按钮。

调试器运行该语句

```
int amount = int.Parse(number.Text);
```

“局部变量”窗口中 amount 的值变为 999，黄色箭头移动到下一条语句。

- 8. 再次单击“逐语句”。

调试器运行该语句

```
steps.Text = "";
```

该语句不影响“局部变量”窗口，因为 steps 是窗体上的控件，而不是局部变量。黄色箭头移动到下一条语句。

- 9. 单击“逐语句”。

调试器运行该语句

```
string current = "";
```

黄色箭头移动到 do 循环开始处的左花括号。do 循环包含三个局部变量：nextDigit、digitCode 和 digit。请注意，这些局部变量出现在“局部变量”窗口中，且这三个变量的值均为 0。

- 10. 单击“逐语句”。

黄色箭头移动到 do 循环内的第一条语句。

- 11. 单击“逐语句”。

调试器运行该语句

```
int nextDigit = amount % 8;
```

“局部变量”窗口中 nextDigit 的值变为 7。这是 999 除以 8 后的余数。

- 12. 单击“逐语句”。

调试器运行该语句

```
amount /= 8;
```

“局部变量”窗口中 amount 的值变为 124。

- 13. 单击“逐语句”。

调试器运行该语句

```
int digitCode = '0' + nextDigit;
```

“局部变量”窗口中 digitCode 的值变为 55。这是字符 '7' 的字符代码（48 + 7）。

- 14. 单击“逐语句”。

调试器运行该语句

```
char digit = Convert.ToChar(digitCode);
```

“局部变量”窗口中 digit 的值变为 '7'。该窗口同时使用底层数值（在此例中为 55）和字符表示形式（'7'）来显示 char 值。

请注意，在“局部变量”窗口中，current 变量的值仍为 ""。

- 15. 单击“逐语句”。

调试器运行该语句

```
current = current + digit;
```

“局部变量”窗口中 current 的值变为 "7"。

- 16. 单击“逐语句”。

调试器运行该语句

```
steps.Text += current + "\n";
```

该语句在 steps 文本框中显示文本 "7"，后跟一个换行符，以便后续输出在文本框的下一行显示。（窗体目前隐藏在 Visual Studio 后面，因此你无法看到它。）光标移动到 do 循环末尾的右花括号处。

- 17. 单击“逐语句”。

黄色箭头移动到 while 语句，以评估 do 循环是否已完成，或者是否应继续进行下一次迭代。

- 18. 单击“逐语句”。

调试器运行该语句

```
while (amount != 0);
```

amount 的值为 124，表达式 124 != 0 的计算结果为 true，因此 do 循环执行另一次迭代。黄色箭头跳回 do 循环开始处的左花括号。

- 19. 单击“逐语句”。

黄色箭头再次移动到 do 循环内的第一条语句。

- 20. 反复单击“逐语句”以逐步执行 do 循环的接下来三次迭代，并观察“局部变量”窗口中变量值的变化。

- 21. 在循环的第四次迭代结束时，*amount* 的值现在为 0，*current* 的值为 "1747"。黄色箭头位于 do 循环末尾的 *while* 条件上：

```
while (amount != 0);
```

*amount* 的值现在为 0，因此表达式 *amount* != 0 的计算结果为 *假*，*do* 循环应终止。

- 22. 单击“*逐语句*”。

调试器运行该语句

```
while (amount != 0);
```

如预期，*do* 循环终止，黄色箭头移动到 *showStepsClick* 方法末尾的右花括号处。

- 23. 单击“*调试*”工具栏上的“*继续*”按钮。

窗体将出现，显示用于创建 999 的八进制表示的四个步骤：7、47、747 和 1747。

![](img/463ad6792591f4a313df4fe3bda5f9d3_137_0.png)

- 24. 关闭窗体以返回到 Visual Studio 2010 编程环境。

在本章中，你学习了如何使用复合赋值运算符来更新数值变量。你了解了如何使用 *while*、*for* 和 *do* 语句在某个布尔条件为 *真* 时重复执行代码。

- 如果要继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 6 章。
- 如果要立即退出 Visual Studio 2010
  在“*文件*”菜单上，单击“*退出*”。如果看到“*保存*”对话框，请单击“*是*”并保存项目。

## 第 5 章快速参考

| 要执行的操作 | 操作方法 |
|---|---|
| 向变量添加一个数值 | 使用复合加法运算符。例如：variable += amount; |
| 从变量减去一个数值 | 使用复合减法运算符。例如：variable -= amount; |
| 在条件为 true 时运行一条或多条语句零次或多次 | 使用 while 语句。例如：int i = 0; while (i < 10) { Console.WriteLine(i); i++; } 或者，使用 for 语句。例如：for (int i = 0; i < 10; i++) { Console.WriteLine(i); } |
| 重复执行语句一条或多次 | 使用 do 语句。例如：int i = 0; do { Console.WriteLine(i); i++; } while (i < 10); |

## 管理错误和异常

完成本章后，你将能够：

- 使用 try、catch 和 finally 语句处理异常。
- 使用 checked 和 unchecked 关键字控制整数溢出。
- 使用 throw 关键字从你自己的方法中引发异常。
- 使用 finally 块确保代码始终运行，即使在发生异常后也是如此。

你现在已经了解了编写方法、声明变量、使用运算符创建值、编写 if 和 switch 语句以有选择地运行代码，以及编写 while、for 和 do 语句以重复运行代码所需的核心 Microsoft Visual C# 语句。然而，前面的章节没有考虑事情出错的可能性（或概率）。要确保一段代码始终按预期工作非常困难。失败可能出于大量原因，其中许多原因作为程序员超出了你的控制范围。你编写的任何应用程序都必须能够检测失败并以优雅的方式处理它们。在第一部分“介绍 Microsoft Visual C# 和 Microsoft Visual Studio 2010”的最后一章中，你将学习 C# 如何使用异常来指示发生了错误，以及如何使用 try、catch 和 finally 语句来捕获和处理这些异常所代表的错误。在本章结束时，你将在 C# 上打下坚实的基础，并在第二部分“了解 C# 语言”中在此基础上进行构建。

### 应对错误

坏事时有发生，这是生活常态。轮胎会被扎瘪，电池会耗尽，螺丝刀从来不在你放下的地方，而你的应用程序的用户行为也难以预测。在计算机世界中，磁盘会损坏，与你的程序运行在同一台计算机上的其他应用程序会失控并耗尽所有可用内存，网络会在最不合时宜的时候断开连接。程序运行过程中几乎在任何阶段都可能发生错误，那么你如何检测这些错误并尝试恢复呢？

多年来，出现了许多机制。UNIX 等旧系统采用的典型方法是安排操作系统在方法失败时设置一个特殊的全局变量。然后，在每次调用方法后，你检查该全局变量以查看方法是否成功。C# 和大多数其他现代面向对象语言不以这种方式处理错误。这太痛苦了。它们改用异常。如果你想编写健壮的 C# 程序，你需要了解异常。





## 尝试代码和捕获异常

错误随时可能发生，使用传统技术在每条语句周围手动添加错误检测代码既繁琐又耗时，而且本身也容易出错。如果每条语句都需要使用复杂的错误处理逻辑来管理每个阶段可能出现的每种可能错误，你也可能会忽略应用程序的主流程。幸运的是，C# 使你能够通过使用异常和异常处理程序，轻松将错误处理代码与实现程序主流程的代码分开。要编写感知异常的程序，需要做两件事：

- 1. 将代码写在 try 块中（try 是 C# 关键字）。当代码运行时，它会尝试执行 try 块内的所有语句，如果没有任何语句生成异常，则这些语句会依次全部运行完成。但是，如果发生错误条件，执行会跳出 try 块并进入另一段旨在捕获和处理异常的代码——即 catch 处理程序。

- 2. 在 try 块后立即编写一个或多个 catch 处理程序（catch 是另一个 C# 关键字），以处理任何可能的错误条件。catch 处理程序旨在捕获和处理特定类型的异常，你可以在 try 块后设置多个 catch 处理程序，每个都旨在捕获和处理特定异常，以便你可以为 try 块中可能出现的不同错误提供不同的处理程序。如果 try 块内的任何语句导致错误，运行时会生成并抛出异常。然后运行时会检查 try 块后的 catch 处理程序，并将控制权直接转移给第一个匹配的处理程序。

下面是 try 块中代码的示例，该代码尝试将用户在窗体上某些文本框中输入的字符串转换为整数值，调用方法计算一个值，并将结果写入另一个文本框。将字符串转换为整数要求字符串包含一组有效数字，而不是任意字符序列。如果字符串包含无效字符，int.Parse 方法会自动抛出 FormatException，执行将转移到相应的 catch 处理程序。当 catch 处理程序完成后，程序将继续执行处理程序后的第一条语句：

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
    // Handle the exception
    ...
}
```

catch 处理程序使用与方法参数类似的语法来指定要捕获的异常。在前面的示例中，当抛出 FormatException 时，ex 变量会填充包含异常详细信息的对象。FormatException 类型具有多个属性，你可以检查这些属性来确定异常的确切原因。其中许多属性对所有异常都是通用的。例如，Message 属性包含导致异常的错误的文本描述。在处理异常时，你可以使用这些信息，也许将详细信息记录到日志文件，或向用户显示有意义的消息，然后要求用户重试。

## 未处理的异常

如果 try 块抛出异常但没有相应的 catch 处理程序，会发生什么情况？在前面的示例中，Int32.Parse 文本框可能包含有效整数的字符串表示形式，但它表示的整数超出了 C# 支持的有效整数范围（例如，“2147483648”）。在这种情况下，int.Parse 语句会抛出 OverflowException，FormatException catch 处理程序不会捕获它。如果发生这种情况，如果 try 块是方法的一部分，则该方法会立即退出，执行返回到调用方法。如果调用方法使用 try 块，运行时会尝试在调用方法的 try 块后定位匹配的 catch 处理程序并执行它。如果调用方法不使用 try 块或没有匹配的 catch 处理程序，则调用方法会立即退出，执行返回到其调用方，在此处重复该过程。如果最终找到匹配的 catch 处理程序，则该处理程序会运行，执行将继续在捕获方法的 catch 处理程序后的第一条语句处进行。

> **重要** 捕获异常后，执行将继续在包含捕获异常的 catch 块的方法中。如果异常发生在包含 catch 处理程序的方法以外的方法中，控制权不会返回到导致异常的方法。

如果在沿调用方法列表逐级回溯后，运行时仍无法找到匹配的 catch 处理程序，程序将因未处理的异常而终止。

你可以轻松检查应用程序生成的异常。如果你在 Microsoft Visual Studio 2010 的调试模式下运行应用程序（即，你在“调试”菜单上选择了“开始调试”来运行应用程序），并且发生异常，则会出现类似于下图所示的对话框，并且应用程序暂停，这有助于你确定异常的原因：

![](img/463ad6792591f4a313df4fe3bda5f9d3_142_0.png)

应用程序会在导致异常的语句处停止，并且你会进入调试器。你可以检查变量的值，可以更改变量的值，并且可以使用“调试”工具栏和各种调试窗口从异常发生的点开始逐步执行代码。

## 使用多个 catch 处理程序

前面的讨论强调了不同的错误会抛出不同类型的异常以表示不同类型的故障。为应对这些情况，你可以提供多个 catch 处理程序，一个接一个，如下所示：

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

如果 try 块中的代码抛出 FormatException 异常，则 FormatException 异常的 catch 块中的语句会运行。如果代码抛出 OverflowException 异常，则 OverflowException 异常的 catch 块会运行。

> 注意 如果 FormatException catch 块中的代码生成 OverflowException 异常，它不会导致相邻的 OverflowException catch 块运行。相反，异常会传播到调用此代码的方法，如前面本节所述。

## 捕获多个异常

C# 和 Microsoft .NET Framework 提供的异常捕获机制非常全面。.NET Framework 定义了许多类型的异常，你编写的任何程序都可以抛出其中大部分异常。你不太可能想要为代码可能抛出的每种可能异常编写 catch 处理程序。那么，如何确保你的程序捕获并处理所有可能的异常呢？

这个问题的答案在于不同异常之间的关系。异常被组织成称为继承层次结构的家族。（你将在第 12 章“使用继承”中了解继承。）FormatException 和 OverflowException 都属于名为 SystemException 的家族，许多其他异常也是如此。SystemException 本身是更广泛家族（名为 Exception）的成员，Exception 是所有异常的始祖。如果你捕获 Exception，处理程序将捕获可能发生的每种异常。

> 注意 Exception 家族包含多种多样的异常，其中许多是供 .NET Framework 各个部分使用的。其中一些比较深奥，但了解如何捕获它们仍然很有用。

下一个示例展示了如何捕获所有可能的异常：

```csharp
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





提示 如果你想要捕获异常，实际上可以从 catch 处理程序中省略其名称，因为它是默认异常：

```
catch
{
    // ...
}
```

但是，这并非总是推荐的。传递给 catch 处理程序的异常对象可能包含有关异常的有用信息，使用此版本的 catch 构造时无法访问这些信息。

此时你应该提出的最后一个问题是：如果同一个异常在 try 块末尾匹配多个 catch 处理程序，会发生什么情况？如果你在两个不同的处理程序中捕获 FormatException 和 Exception，哪一个会运行（或者两者都会执行吗）？

当发生异常时，运行时找到的第一个与异常匹配的处理程序将被使用，其他处理程序将被忽略。这意味着，如果你在 FormatException 处理程序之前放置 Exception 处理程序，则 FormatException 处理程序将永远不会运行。因此，你应该在 try 块之后将更具体的 catch 处理程序放在常规 catch 处理程序之上。如果没有任何特定的 catch 处理程序与异常匹配，则常规 catch 处理程序将处理。

在以下练习中，你将编写一个 try 块并捕获异常。

## 编写 try/catch 语句块

- 1. 如果 Visual Studio 2010 未运行，请启动它。

- 2. 打开位于你的文档文件夹中 \Microsoft Press\Visual CSharp Step by Step(Chapter 6)\MathsOperators 文件夹下的 MathsOperators 解决方案。

这是你在第 2 章“使用变量、运算符和表达式”中首次看到的程序的一个变体。它用于演示不同的算术运算符。

- 3. 在“调试”菜单上，单击“启动但不调试”。

窗体将出现。你现在将在左操作数文本框中输入一些故意无效的文本。此操作将演示当前程序版本缺乏健壮性。

- 4. 在左操作数文本框中键入 John，然后单击“计算”。

此输入将触发 Windows 错误处理，并出现以下对话框：

![](img/463ad6792591f4a313df4fe3bda5f9d3_145_0.png)

随后出现另一个报告未处理异常的对话框：

![](img/463ad6792591f4a313df4fe3bda5f9d3_145_1.png)

注意 如果你使用的是 Visual C# 2010 Express，则“调试”按钮不会出现。

你可能会看到此对话框的不同版本，具体取决于你在控制面板中如何配置问题报告。

![](img/463ad6792591f4a313df4fe3bda5f9d3_145_2.png)

如果出现此对话框，请单击“关闭程序”，然后继续执行下面步骤 6 的第二句话。

此外，你可能会看到一条显示消息“要发送有关问题的信息吗？”的对话框。Windows 可以收集有关失败应用程序的信息并将此信息发送到 Microsoft。如果出现此对话框，请单击“取消”，然后继续执行步骤 6 的第二句话。

- 5. 如果你使用的是 Visual Studio 2010 Professional 或 Visual Studio 2010 Standard，请单击“调试”。在 Visual Studio 即时调试器对话框中，在可能的调试器列表框中，选择 MathsOperators – Microsoft Visual Studio: Visual Studio 2010，然后单击“是”：

![](img/463ad6792591f4a313df4fe3bda5f9d3_146_0.png)

- 6. 如果你使用的是 Visual C# 2010 Express，请单击“关闭程序”。在“调试”菜单上，单击“开始调试”。在左操作数文本框中键入 John，然后单击“计算”。

- 7. Visual Studio 2010 将显示你的代码，并突出显示导致异常的语句，同时显示一个描述异常的对话框。在此例中，消息为“输入字符串的格式不正确。”你可以看到，异常是由 calculateClick 方法中对 int.Parse 的调用抛出的。问题在于，该方法无法将文本“John”解析为有效数字。

> > **注意** 只有在计算机上实际有源代码可用时，才能查看导致异常的代码。

- 8. 在调试工具栏上，单击“停止调试”按钮。程序终止。

- 9. 在代码和文本编辑器窗口中显示文件 Window1.xaml.cs 的代码，并找到 calculateClick 方法。

- 10. 在此方法内的四条语句周围添加一个 try 块（包括大括号），如下面的粗体所示：

```
try
{
    int leftHandSide = int.Parse(lhsOperand.Text);
    int rightHandSide = int.Parse(rhsOperand.Text);
    int answer = doCalculate(leftHandSide, rightHandSide);
    result.Text = answer.ToString();
}
```

- 11. 在此新 try 块的右大括号后立即添加一个 catch 块，如下所示：

```
catch (FormatException fEx)
{
    result.Text = fEx.Message;
}
```

此 catch 处理程序捕获由 int.Parse 抛出的 FormatException，然后在窗体底部的结果文本框中显示异常 Message 属性中的文本。

- 12. 在“调试”菜单上，单击“启动但不调试”。

- 13. 在左操作数文本框中键入 John，然后单击“计算”。

catch 处理程序成功捕获 FormatException，并将消息“输入字符串的格式不正确。”写入结果文本框。应用程序现在更加健壮了。

![](img/463ad6792591f4a313df4fe3bda5f9d3_147_0.png)

- 14. 将 John 替换为数字 10，在右操作数文本框中键入 Sharp，然后单击“计算”。

try 块围绕解析两个文本框的语句，因此同一个异常处理程序处理两个文本框中的用户输入错误。

- 15. 将右操作数文本框中的 Sharp 替换为 20，单击“加法”按钮，然后单击“计算”。

应用程序按预期工作，并在结果文本框中显示值 30。

- 16. 单击“退出”以返回到 Visual Studio 2010 编程环境。

## 使用检查和未检查的整数算术

在第 2 章中，你学习了如何在 int 和 double 等原始数据类型上使用 + 和 * 等二元算术运算符。你了解到原始数据类型具有固定大小。例如，C# int 是 32 位。因为 int 具有固定大小，所以你确切知道它可以容纳的值范围：它是 –2147483648 到 2147483647。

![](img/463ad6792591f4a313df4fe3bda5f9d3_148_0.png)

> 提示 如果你想在代码中引用 int 的最小值或最大值，可以使用 int.MinValue 或 int.MaxValue 属性。

int 类型的固定大小会造成一个问题。例如，如果将 1 加到当前值为 2147483647 的 int 上，会发生什么情况？答案是这取决于应用程序的编译方式。默认情况下，C# 编译器生成允许计算静默溢出的代码，你会得到错误的答案。（事实上，计算会绕回到最大负整数值，生成的结果是 –2147483648。）这种行为的原因是性能：整数算术是几乎每个程序中常见的操作，为每个整数表达式添加溢出检查的开销可能导致性能非常差。在许多情况下，风险是可以接受的，因为你知道（或希望）你的 int 值不会达到其限制。如果你不喜欢这种方法，可以打开溢出检查。

![](img/463ad6792591f4a313df4fe3bda5f9d3_148_1.png)

> 提示 你可以通过设置项目属性在 Visual Studio 2010 中启用和禁用溢出检查。在解决方案资源管理器中，单击 YourProject（其中 YourProject 是你的项目的名称）。在“项目”菜单上，单击 YourProject 属性。在项目属性对话框中，单击“生成”选项卡。单击页面右下角的“高级”按钮。在高级生成设置对话框中，选择或清除“检查算术溢出/下溢”复选框。

无论你如何编译应用程序，都可以使用 checked 和 unchecked 关键字，在你认为需要的应用程序部分中有选择地打开和关闭整数算术溢出检查。这些关键字会替代为项目指定的编译器选项。

## 编写检查语句

检查语句是由 checked 关键字前置的块。在检查语句中，如果块中的整数计算溢出，则所有整数算术始终会抛出 OverflowException，如本示例所示：

```
int number = int.MaxValue;
checked
{
    int willThrow = number++;
    Console.WriteLine("this won't be reached");
}
```





> **重要** 直接位于 _checked_ 块内的整数运算才会受到溢出检查。例如，如果某个 checked 语句是方法调用，则检查不适用于在被调用方法中运行的代码。

还可以使用 _unchecked_ 关键字创建 _unchecked_ 块语句。_unchecked_ 块中的所有整数运算均不受检查，并且永远不会引发 _OverflowException_。例如：

```
int number = int.MaxValue;
unchecked
{
    int wontThrow = number++;
    Console.WriteLine("this will be reached");
}
```

## 编写 checked 表达式

还可以使用 _checked_ 和 _unchecked_ 关键字控制整数表达式的溢出检查，方法是在单个带括号的表达式前加上 _checked_ 或 _unchecked_ 关键字，如本示例所示：

```
int wontThrow = unchecked(int.MaxValue + 1);
int willThrow = checked(int.MaxValue + 1);
```

复合运算符（如 += 和 -=）以及递增 ++ 和递减 -- 运算符是算术运算符，可以使用 _checked_ 和 _unchecked_ 关键字进行控制。请记住，x += y; 与 x = x + y 相同。

> **重要** 不能使用 _checked_ 和 _unchecked_ 关键字控制浮点（非整数）运算。_checked_ 和 _unchecked_ 关键字仅适用于使用 _int_ 和 _long_ 等数据类型的整数运算。浮点运算永远不会引发 _OverflowException_——即使除以 0.0 也是如此。（.NET Framework 具有无穷大的表示形式。）

在以下练习中，您将了解在使用 Visual Studio 2010 时如何执行 checked 算术。

## 使用 checked 表达式

- 1. 返回 Visual Studio 2010。
- 2. 在 _调试_ 菜单上，单击 _不启动调试_。

您现在将尝试相乘两个大值。

- 3. 在左操作数文本框中键入 9876543，在右操作数文本框中键入 9876543，单击乘法按钮，然后单击计算。

值 -1195595903 将出现在窗体的结果文本框中。这是一个负值，不可能是正确的。这个值是乘法运算的结果，该运算静默溢出了 int 类型的 32 位限制。

- 4. 单击退出，然后返回到 Visual Studio 2010 编程环境。

- 5. 在显示 Window1.xaml.cs 的代码和文本编辑器窗口中，找到 multiplyValues 方法。它如下所示：

```
private int multiplyValues(int leftHandSide, int rightHandSide)
{
    string Text = leftHandSide.ToString() + " * " + rightHandSide.ToString();
    return leftHandSide * rightHandSide;
}
```

return 语句包含正在静默溢出的乘法运算。

- 6. 编辑 return 语句，以检查返回值，如下所示：

```
return checked(leftHandSide * rightHandSide);
```

现在已对乘法进行检查，它将引发 OverflowException，而不是静默返回错误答案。

- 7. 找到 calculateClick 方法。

- 8. 在 calculateClick 方法中，将以下 catch 处理程序添加到现有 FormatException catch 处理程序之后：

```
catch (OverflowException oEx)
{
    result.Text = oEx.Message;
}
```

提示 此 catch 处理程序的逻辑与 FormatException catch 处理程序的逻辑相同。但是，仍然值得将这些处理程序分开，而不只是编写一个通用的 Exception catch 处理程序，因为您将来可能决定以不同方式处理这些异常。

- 9. 在调试菜单上，单击不启动调试以生成并运行应用程序。

- 10. 在左操作数文本框中键入 9876543，在右操作数文本框中键入 9876543，单击乘法按钮，然后单击计算。

第二个 catch 处理程序成功捕获 OverflowException，并在结果文本框中显示消息“算术运算导致溢出”。

- 11. 单击退出以返回到 Visual Studio 2010 编程环境。

## 引发异常

假设您正在实现一个名为 monthName 的方法，该方法接受单个 int 参数并返回相应月份的名称。例如，monthName(1) 返回 "January"，monthName(2) 返回 "February"，以此类推。问题是：如果整数参数小于 1 或大于 12，该方法应返回什么？最佳答案是该方法根本不应返回任何内容；它应引发异常。.NET Framework 类库包含许多专为这种情况设计的异常类。大多数时候，您会发现其中一个类描述了您的异常情况。（如果没有，您可以轻松创建自己的异常类，但在这样做之前，您需要了解更多有关 C# 语言的知识。）在此示例中，现有的 .NET Framework ArgumentOutOfRangeException 类非常合适。您可以使用 throw 语句引发异常，如以下示例所示：

```
public static string monthName(int month)
{
    switch (month)
    {
        case 1 :
            return "January";
        case 2 :
            return "February";
        ...
        case 12 :
            return "December";
        default :
            throw new ArgumentOutOfRangeException("Bad month");
    }
}
```

throw 语句需要一个要引发的异常对象。该对象包含异常的详细信息，包括任何错误消息。本示例使用一个表达式来创建新的 ArgumentOutOfRangeException 对象。该对象使用构造函数初始化为一个字符串，该字符串填充其 Message 属性。构造函数在第 7 章“创建和管理类和对象”中详细介绍。

在以下练习中，您将修改 MathsOperators 项目，以便在用户尝试执行计算但未指定要执行的操作时引发异常。

## 引发异常

- 1. 返回 Visual Studio 2010。
- 2. 在调试菜单上，单击不启动调试。
- 3. 在左操作数文本框中键入 24，在右操作数文本框中键入 36，然后单击计算。

值 0 将出现在结果文本框中。您未选择操作选项这一事实并不明显。在结果文本框中写入诊断消息会很有用。

- 4. 单击退出以返回到 Visual Studio 2010 编程环境。

- 5. 在显示 Window1.xaml.cs 的代码和文本编辑器窗口中，找到并检查 doCalculation 方法。它如下所示：

```
private int doCalculation(int leftHandSide, int rightHandSide) {
    int result = 0;

    if (addition.IsChecked.HasValue && addition.IsChecked.Value)
        result = addValues(leftHandSide, rightHandSide);
    else if (subtraction.IsChecked.HasValue && subtraction.IsChecked.Value)
        result = subtractValues(leftHandSide, rightHandSide);
    else if (multiplication.IsChecked.HasValue && multiplication.IsChecked.Value)
        result = multiplyValues(leftHandSide, rightHandSide);
    else if (division.IsChecked.HasValue && division.IsChecked.Value)
        result = divideValues(leftHandSide, rightHandSide);
    else if (remainder.IsChecked.HasValue && remainder.IsChecked.Value)
        result = remainderValues(leftHandSide, rightHandSide);

    return result;
}
```

addition、subtraction、multiplication、division 和 remainder 字段是窗体上出现的按钮。每个按钮都有一个名为 IsChecked 的属性，用于指示用户是否已选择它。IsChecked 属性是可空值的示例，这意味着它可以包含特定值，也可以处于未定义状态。（有关可空值的详细信息，请参见第 8 章“了解值和引用”。）IsChecked.HasValue 属性指示按钮是否处于定义状态，如果是，IsChecked.Value 属性指示该状态是什么。IsChecked.Value 属性是一个布尔值，如果按钮被选中，则其值为 true，否则为 false。级联 if 语句逐个检查每个按钮，以找到选中的按钮。（单选按钮是互斥的，因此用户最多只能选择一个单选按钮。）如果未选择任何按钮，则没有任何 if 语句为 true，result 变量将保持其初始值（0）。此变量保存方法返回的值。

您可以尝试通过向 if-else 级联中添加另一个 else 语句来解决问题，以向窗体上的结果文本框写入消息。但是，这个解决方案不是好主意，因为输出消息并非此方法的真正目的。最好将错误的检测和信号发送与错误的捕获和处理分开。

- 6. 向 if-else 语句列表中添加另一个 else 语句（在 return 语句之前），并按如下所示引发 InvalidOperationException：

```
else
    throw new InvalidOperationException("No operator selected");
```

- 7. 在调试菜单上，单击不启动调试以生成并运行应用程序。

- 8. 在左操作数文本框中键入 24，在右操作数文本框中键入 36，然后单击计算。




Windows 检测到你的应用程序已抛出异常，异常对话框随即出现。应用程序已抛出异常，但你的代码尚未捕获它。

- 9. 单击“关闭程序”。

应用程序终止，你将返回到 Visual Studio 2010。

既然你已编写 throw 语句并验证它会抛出异常，现在将编写 catch 处理程序来处理此异常。

### 捕获异常

- 1. 在显示 Window1.xaml.cs 的代码和文本编辑器窗口中，找到 calculateClick 方法。

- 2. 在 calculateClick 方法中，将以下 catch 处理程序添加到现有两个 catch 处理程序的正下方：

```
catch (InvalidOperationException ioEx)
{
    result.Text = ioEx.Message;
}
```

此代码捕获在未选择任何运算符按钮时抛出的 InvalidOperationException。

- 3. 在“调试”菜单上，单击“启动但不调试”。

- 4. 在左操作数文本框中键入 24，在右操作数文本框中键入 36，然后单击“计算”。

消息“无运算符已选中”将出现在“结果”文本框中。

- 5. 单击“退出”。

应用程序现在比以前健壮得多。不过，仍可能出现多个未捕获的异常，导致应用程序失败。例如，如果你尝试除以 0，将抛出未处理的 DivideByZeroException。（整数除以 0 确实会抛出异常，而浮点数除以 0 则不会。）解决此问题的一种方法是在 calculateClick 方法中编写越来越多的 catch 处理程序。不过，更好的解决方案是在 catch 处理程序列表末尾添加一个捕获 Exception 的通用 catch 处理程序。这将捕获所有未处理的异常。

> 提示 是否在方法中显式捕获所有未处理异常，取决于你构建的应用程序的性质。在某些情况下，将异常捕获得尽可能靠近其发生点是有意义的。在其他情况下，让异常传播回调用抛出异常的例程的方法并在该处处理错误更有用。

### 捕获未处理的异常

- 1. 在显示 Window1.xaml.cs 的代码和文本编辑器窗口中，找到 calculateClick 方法。

- 2. 将以下 catch 处理程序添加到现有 catch 处理程序列表的末尾：

```
catch (Exception ex)
{
    result.Text = ex.Message;
}
```

此 catch 处理程序将捕获迄今为止所有未处理的异常，无论其具体类型如何。

- 3. 在“调试”菜单上，单击“启动但不调试”。
- 你现在将尝试执行一些已知会导致异常的计算，并确认它们都已正确处理。

- 4. 在左操作数文本框中键入 24，在右操作数文本框中键入 36，然后单击“计算”。
- 确认消息“无运算符已选中”仍出现在“结果”文本框中。此消息由 InvalidOperationException 处理程序生成。

- 5. 在左操作数文本框中键入 John，然后单击“计算”。
- 确认消息“输入字符串的格式不正确”出现在“结果”文本框中。此消息由 FormatException 处理程序生成。

- 6. 在左操作数文本框中键入 24，在右操作数文本框中键入 0，单击“除法”按钮，然后单击“计算”。
- 确认消息“尝试除以零”出现在“结果”文本框中。此消息由通用 Exception 处理程序生成。

- 7. 单击“退出”。

### 使用 finally 块

切记，当抛出异常时，它会改变程序的执行流程。这意味着你无法保证语句在上一语句完成后总会运行，因为上一语句可能会抛出异常。请看下面的示例。很容易假设 reader.Close 的调用在 while 循环完成后总会发生。毕竟，代码就在那里：

```
TextReader reader = src.OpenText();
string line;
while ((line = reader.ReadLine()) != null)
{
    source.Text += line + "\n";
}
reader.Close();
```

有时某个特定语句不运行并不是问题，但在许多情况下这可能是个大问题。如果该语句释放了在先前语句中获取的资源，则不执行该语句会导致资源被保留。这个示例正是这种情况：如果 src.OpenText 的调用成功，它会获取一个资源（文件句柄），你必须确保调用 reader.Close 来释放该资源。如果不这样做，迟早你会耗尽文件句柄而无法打开更多文件。（如果你觉得文件句柄太琐碎，可以考虑数据库连接。）

确保语句始终运行（无论是否抛出异常）的方法是将该语句写在 finally 块中。finally 块紧跟在 try 块之后，或紧跟在 try 块之后的最后一个 catch 处理程序之后。只要程序进入与 finally 块关联的 try 块，finally 块就会始终运行，即使发生异常也是如此。如果抛出异常并在本地捕获，则异常处理程序先执行，随后执行 finally 块。如果异常未在本地捕获（即运行时需要搜索调用方法列表以查找处理程序），则 finally 块先运行。无论如何，finally 块始终会执行。

reader.Close 问题的解决方案如下：

```
TextReader reader = null;
try
{
    reader = src.OpenText();
    string line;
    while ((line = reader.ReadLine()) != null)
    {
        source.Text += line + "\n";
    }
}
finally
{
    if (reader != null)
    {
        reader.Close();
    }
}
```

即使抛出异常，finally 块也能确保 reader.Close 语句始终执行。你将在第 14 章“使用垃圾回收和资源管理”中了解解决此问题的另一种方法。

在本章中，你学习了如何使用 try 和 catch 构造来捕获和处理异常。你了解了如何使用 checked 和 unchecked 关键字启用和禁用整数溢出检查。你学习了如果代码检测到异常情况如何抛出异常，并了解了如何使用 finally 块来确保关键代码始终运行，即使发生异常也是如此。

- 如果你想继续学习下一章，请保持 Visual Studio 2010 运行，并转到第 7 章。
- 如果你想现在退出 Visual Studio 2010，请在“文件”菜单上单击“退出”。如果出现“保存”对话框，请单击“是”并保存项目。

## 第 6 章快速参考

| 要 | 执行操作 |
| --- | --- |
| 捕获特定异常 | 编写捕获特定异常类的 catch 处理程序。例如：
try
{
    ...
}
catch (FormatException fEx)
{
    ...
} |
| 确保始终检查整数运算溢出 | 使用 checked 关键字。例如：
int number = Int32.MaxValue;
checked
{
    number++;
} |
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
| 确保某些代码始终运行（即使抛出异常） | 将代码写在 finally 块中。例如：
try
{
    ...
}
finally
{
    // always run
} |

# 第二部分

## 了解 C# 语言

- 本部分包括：
- 创建和管理类和对象 ......... 129
- 了解值和引用 ......... 151
- 使用枚举和结构创建值类型 ......... 173
- 使用数组和集合 ......... 191
- 了解参数数组 ......... 219
- 使用继承 ......... 231
- 创建接口和定义抽象类 ......... 253
- 使用垃圾回收和资源管理 ......... 279





## 创建和管理类和对象

完成本章后，你将能够：

- 定义一个包含相关方法和数据项的类。
- 使用 `public` 和 `private` 关键字控制成员的可访问性。
- 使用 `new` 关键字调用构造函数来创建对象。
- 编写和调用你自己的构造函数。
- 使用 `static` 关键字创建可由同一类的所有实例共享的方法和数据。
- 解释如何创建匿名类。

在第一部分“介绍 Microsoft Visual C# 和 Microsoft Visual Studio 2010”中，你学习了如何声明变量、使用运算符创建值、调用方法以及编写实现方法时需要的许多语句。你现在已掌握足够的知识，可以进入下一阶段——将方法和数据组合到你自己的类中。

Microsoft .NET Framework 包含成千上万个类，你已经使用过其中不少，包括 `Console` 和 `Exception`。类为建模应用程序所操作的实体提供了一种便捷的机制。实体可以表示特定项目，例如客户，也可以表示更抽象的事物，例如事务。任何系统的设计过程的一部分都涉及确定系统实现的进程中重要的实体，然后进行分析，了解这些实体需要保存哪些信息以及应执行哪些操作。你将类所持有的信息存储为字段，并使用方法来实现类可以执行的操作。

第二部分“理解 C# 语言”的章节为你提供了创建自己的类所需的所有知识。

### 理解分类

类是术语 *分类* 的根词。当你设计一个类时，你会系统地将信息和行为组织成一个有意义的实体。这种组织是一种分类行为，是每个人都会做的事——不仅仅是程序员。例如，所有汽车都有共同的行为（可以转向、停止、加速等等）和共同的属性（有方向盘、发动机等等）。人们使用“car”一词来表示共享这些共同行为和属性的对象。只要每个人都对词义达成一致，这个系统就能很好地工作，你就可以以简洁的形式表达复杂但精确的想法。没有分类，很难想象人们如何思考或沟通。

鉴于分类深深植根于我们的思维和沟通方式，通过对问题及其解决方案中固有的不同概念进行分类，然后在编程语言中对这些类进行建模来编写程序是合理的。这正是你可以使用现代面向对象编程语言（例如 Microsoft Visual C#）所能做到的。

### 封装的目的

定义类时，封装是一个重要原则。其理念是，使用某个类的程序不必担心该类在内部实际如何工作；程序只需创建该类的一个实例并调用该类的方法。只要这些方法按承诺执行，程序就不关心其实现方式。例如，当你调用 Console.WriteLine 方法时，你不希望被 Console 类如何在物理上安排数据写入屏幕的所有复杂细节所困扰。一个类可能需要维护各种内部状态信息来执行其各种方法。这些额外的状态信息和活动对使用该类的程序是隐藏的。因此，封装有时也被称为信息隐藏。封装实际上有两个目的：

- 将方法和数据组合在类中；换句话说，支持分类
- 控制方法和数据的可访问性；换句话说，控制类的使用

### 定义和使用类

在 C# 中，你使用 class 关键字来定义一个新类。类的数据和方法出现在类体的一对花括号之间。下面是一个名为 Circle 的 C# 类，它包含一个方法（用于计算圆的面积）和一个数据（圆的半径）：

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

注意 Math 类包含用于执行数学计算的方法和包含数学常数的字段。Math.PI 字段包含值 3.14159265358979323846，这是圆周率值的近似值。

类体包含普通方法（例如 Area）和字段（例如 radius）——请记住，类中的变量称为字段。你已经在第 2 章“使用变量、运算符和表达式”中学习了如何声明变量，在第 3 章“编写方法和应用作用域”中学习了如何编写方法，因此这里几乎没有新语法。

你可以使用 Circle 类，方式与使用已遇到的其他类型类似；你创建一个指定 Circle 为其类型的变量，然后用一些有效数据初始化该变量。下面是一个示例：

```
Circle c; // Create a Circle variable
c = new Circle(); // Initialize it
```

这段代码值得强调的一点是 new 关键字的使用。以前，当你初始化 int 或 float 之类的变量时，只需为其赋值：

```
int i;
i = 42;
```

对于类类型的变量，你不能这样做。原因之一是 C# 根本不提供将类字面量赋值给变量的语法。你不能写这样的语句：

```
Circle c;
c = 42;
```

毕竟，42 的 Circle 等价物是什么？另一个原因涉及运行时为类类型变量分配和管理内存的方式——这将在第 8 章“理解值和引用”中进一步讨论。目前，只需接受 new 关键字创建一个类的新实例，更常被称为对象。

但是，你可以直接将类的一个实例赋值给同一类型的另一个变量，如下所示：

```
Circle c;
c = new Circle();
Circle d;
d = c;
```

然而，这并不像乍看起来那么简单，原因将在第 8 章中说明。

> 重要 不要混淆类和对象这两个术语。类是类型的定义。对象是该类型的一个实例，在程序运行时创建。

### 控制可访问性

令人惊讶的是，Circle 类目前没有实际用途。当你将方法和数据封装在类中时，类就形成了与外部世界的边界。在类中定义的字段（例如 radius）和方法（例如 Area）可以被类内部的其他方法看到，但外部世界看不到——它们对类是私有的。因此，虽然你可以在程序中创建 Circle 对象，但无法访问其 radius 字段或调用其 Area 方法，这就是为什么该类目前没什么用处！但是，你可以使用 public 和 private 关键字修改字段或方法的定义，以控制其是否可从外部访问：

- 如果方法或字段仅可从类内部访问，则它是私有的。要声明方法或字段为私有，请在其声明前写上关键字 private。这实际上是默认设置，但明确说明字段和方法是私有的是一种良好做法，以避免任何混淆。
- 如果方法或字段可从类内部和外部访问，则它是公共的。要声明方法或字段为公共，请在其声明前写上关键字 public。

下面是 Circle 类的另一个版本。这次 Area 被声明为公共方法，radius 被声明为私有字段：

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

> 注意 C++ 程序员应注意，public 和 private 关键字后面没有冒号。你必须为每个字段和方法声明重复关键字。

虽然 radius 被声明为私有字段且不可从类外部访问，但 radius 可从 Circle 类内部访问。Area 方法位于 Circle 类内部，因此 Area 的主体可以访问 radius。然而，该类的价值仍然有限，因为没有初始化 radius 字段的方法。要解决此问题，你可以使用构造函数。





> Tip 与方法中声明的变量不同（默认情况下未初始化），类中的字段会根据其类型自动初始化为 0、false 或 null。不过，提供显式的字段初始化方式仍然是良好的做法。

## 命名和可访问性

以下建议涉及基于类成员可访问性的字段和方法命名约定：

- 公开的标识符应以大写字母开头。例如，Area 以“A”（而非“a”）开头，因为它是公开的。这种系统称为 PascalCase 命名方案（因为它最初用于 Pascal 语言）。
- 非公开的标识符（包括局部变量）应以小写字母开头。例如，radius 以“r”（而非“R”）开头，因为它是私有的。这种系统称为 camelCase 命名方案。

此规则只有一个例外：类名应以大写字母开头，构造函数必须与其类名完全匹配；因此，私有构造函数必须以大写字母开头。

> 重要 不要声明两个仅大小写不同的公共类成员。如果这样做，使用不区分大小写的其他语言（例如 Microsoft Visual Basic）的开发人员将无法使用你的类。

## 使用构造函数

当使用 new 关键字创建对象时，运行时必须使用类的定义来构造该对象。运行时需要从操作系统获取一块内存，用类定义的字段填充它，然后调用构造函数以执行所需的任何初始化。

构造函数是一种特殊方法，在创建类的实例时会自动运行。它与类同名，可以接受参数，但不能返回值（甚至不能返回 void）。每个类都必须有一个构造函数。如果你不编写构造函数，编译器会自动为你生成一个默认构造函数。（但是，编译器生成的默认构造函数实际上什么也不做）。你可以很容易地编写自己的默认构造函数——只需添加一个与类同名且不返回值的公共方法。以下示例展示了 Circle 类，其中包含一个将 radius 字段初始化为 0 的默认构造函数：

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

> 注解 在 C# 术语中，默认构造函数是不接受任何参数的构造函数。无论是由编译器生成还是由你编写，它仍然是默认构造函数。你也可以编写非默认构造函数（接受参数的构造函数），如即将到来的“重载构造函数”部分所示。

在此示例中，构造函数被标记为 public。如果省略此关键字，构造函数将是私有的（就像任何其他方法和字段一样）。如果构造函数是私有的，则不能在类外部使用它，这会阻止你从不属于 Circle 类的方法中创建 Circle 对象。因此，你可能会认为私有构造函数不那么有价值。然而，它们确实有用，但超出了当前讨论的范围。

现在你可以使用 Circle 类并调用其 Area 方法。请注意如何使用点表示法在 Circle 对象上调用 Area 方法：

```
Circle c;
c = new Circle();
double areaOfCircle = c.Area();
```

## 重载构造函数

你几乎完成了，但还没有完全完成。现在你可以声明一个 Circle 变量，将其指向新创建的 Circle 对象，然后调用其 Area 方法。然而，还有一个最后的问题。所有 Circle 对象的面积将始终为 0，因为默认构造函数将 radius 设置为 0，并且它保持为 0；radius 字段是私有的，初始化后没有简单的方法更改其值。然而，你应该意识到构造函数只是一种特殊的方法，并且它——像所有方法一样——可以重载。正如存在多个版本的 Console.WriteLine 方法，每个版本接受不同的参数一样，你也可以编写不同版本的构造函数。你可以向 Circle 类添加一个以 radius 为参数的构造函数，如下所示：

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

> 注解 类中构造函数的顺序无关紧要：你可以按照自己最舒适的顺序定义构造函数。

然后在创建新的 Circle 对象时可以使用此构造函数，如下所示：

```
Circle c;
c = new Circle(45);
```

生成应用程序时，编译器会根据你传递给 new 运算符的参数确定应调用哪个构造函数。在此示例中，你传递了一个 int，因此编译器生成调用接受 int 参数的构造函数的代码。

你应该了解 C# 语言的一个特性：如果你为类编写自己的构造函数，编译器不会生成默认构造函数。因此，如果你编写了接受一个或多个参数的构造函数，并且还需要默认构造函数，则必须自己编写默认构造函数。

## 部分类

类可以包含多个方法、字段和构造函数，以及后续章节中讨论的其他项。功能强大的类可能会变得非常大。使用 C#，你可以将类的源代码拆分到单独的文件中，以便将大型类的定义组织成更小、更易于管理的部分。Microsoft Visual Studio 2010 在 Windows Presentation Foundation (WPF) 应用程序中使用此功能，开发人员可编辑的源代码保存在单独的文件中，而 Visual Studio 在窗体布局更改时生成的代码则保存在另一个文件中。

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

circ2.cs 的内容如下所示：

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

> **注解** 可以以同样的方式定义部分接口和结构。

在以下练习中，你将声明一个模拟二维空间中点的类。该类将包含两个用于保存点的 x 和 y 坐标的私有字段，并提供用于初始化这些字段的构造函数。你将使用 new 关键字创建类的实例并调用构造函数。

## 编写构造函数并创建对象

- 1. 如果 Visual Studio 2010 未运行，请启动它。
- 2. 打开位于“文档”文件夹中 \Microsoft Press\Visual CSharp Step By Step\Chapter 7\Classes 文件夹下的 Classes 项目。
- 3. 在“解决方案资源管理器”中，双击文件 Program.cs 以在“代码和文本编辑器”窗口中显示它。
- 4. 在 Program 类中找到 Main 方法。
   Main 方法调用 DoWork 方法，该调用包装在 try 块中，后跟 catch 处理程序。使用此 try/catch 块，你可以将通常放在 Main 内部的代码改为编写在 DoWork 方法中，并确信它会捕获并处理任何异常。
- 5. 在“代码和文本编辑器”窗口中显示文件 Point.cs。
   此文件定义了一个名为 Point 的类，你将使用它来表示由一对 x 和 y 坐标定义的点的位置。Point 类当前为空。
- 6. 返回 Program.cs 文件，找到 Program 类的 DoWork 方法。编辑 DoWork 方法的主体，并将 // to do 注释替换为以下语句：
   Point origin = new Point();
- 7. 在“生成”菜单上，单击“生成解决方案”。
   代码可以无错误生成，因为编译器会自动为 Point 类生成默认构造函数的代码。但是，你无法看到此构造函数的 C# 代码，因为编译器不会生成任何源代码语句。
- 8. 返回 Point.cs 文件中的 Point 类。将 // to do 注释替换为一个公共构造函数，该构造函数接受名为 x 和 y 的两个 int 参数，并调用 Console.WriteLine 方法将这些参数的值显示到控制台，如以下代码示例中以粗体显示。Point 类应如下所示：
    ```csharp
    class Point
    {
        public Point(int x, int y)
        {
            Console.WriteLine("x:{0}, y:{1}", x, y);
        }
    }
    ```





> 注意 请记住，Console.WriteLine 方法使用 {0} 和 {1} 作为占位符。在所示语句中，{0} 将被替换为 x 的值，{1} 将被替换为 y 的值，当程序运行时。

- 9. 在“生成”菜单上，单击“生成解决方案”。

编译器现在报告一个错误：

```
'Classes.Point' does not contain a constructor that takes '0' arguments
```

DoWork 中对默认构造函数的调用不再有效，因为不再存在默认构造函数。你已为 Point 类编写了自己的构造函数，因此编译器不再生成默认构造函数。你现在将通过编写自己的默认构造函数来修复此问题。

- 10. 编辑 Point 类，添加一个公共默认构造函数，该构造函数调用 Console.WriteLine 将字符串“default constructor called”写入控制台，如以下代码示例中加粗所示。Point 类现在应如下所示：

```
class Point
{
    public Point()
    {
        Console.WriteLine("Default constructor called");
    }

    public Point(int x, int y)
    {
        Console.WriteLine("x:{0}, y:{1}", x, y);
    }
}
```

- 11. 在“生成”菜单上，单击“生成解决方案”。

程序现在应能成功生成。

- 12. 在 Program.cs 文件中，编辑 DoWork 方法的方法体。声明一个名为 bottomRight 的 Point 类型变量，并使用带有两个参数的构造函数将其初始化为新的 Point 对象，如以下代码中加粗所示。提供值 1024 和 1280，表示基于分辨率 1024 × 1280 的屏幕右下角坐标。DoWork 方法现在应如下所示：

```
static void DoWork()
{
    Point origin = new Point();
    Point bottomRight = new Point(1024, 1280);
}
```

- 13. 在“调试”菜单上，单击“启动不调试”。

程序生成并运行，在控制台显示以下消息：

Default constructor called
x:1024, y:1280

- 14. 按 Enter 键结束程序并返回到 Visual Studio 2010。

你现在将向 Point 类添加两个 int 字段，以表示点的 x 和 y 坐标，并将修改构造函数以初始化这些字段。

- 15. 编辑 Point.cs 文件中的 Point 类，添加两个名为 x 和 y 的 int 类型私有实例字段，如以下代码中加粗所示。Point 类现在应如下所示：

```
class Point
{
    private int x, y;

    public Point()
    {
        Console.WriteLine("default constructor called");
    }

    public Point(int x, int y)
    {
        Console.WriteLine("x:{0}, y:{1}", x, y);
    }
}
```

你现在将编辑第二个 Point 构造函数，以将 x 和 y 字段初始化为 x 和 y 参数的值。这样做时存在一个潜在陷阱。如果不小心，构造函数将如下所示：

```
public Point(int x, int y) // Don't type this!
{
    x = x;
    y = y;
}
```

虽然此代码会编译，但这些语句看起来存在歧义。编译器如何知道在语句 x = x; 中，第一个 x 是字段而第二个 x 是参数？答案是：它不知道！与字段同名的方法参数会隐藏方法中所有语句的字段。此代码实际所做的只是将参数赋值给它们自身；它根本不会修改字段。这显然不是你想要的。

解决方案是使用 this 关键字来限定哪些变量是参数、哪些是字段。在变量前加上 this 表示“此对象中的字段”。

- 16. 修改带有两个参数的 Point 构造函数，并用以下加粗所示的代码替换 Console.WriteLine 语句：

```csharp
public Point(int x, int y)
{
    this.x = x;
    this.y = y;
}
```

- 17. 编辑默认 Point 构造函数，以将 x 和 y 字段初始化为 -1，如以下加粗所示。请注意，虽然没有参数会引起混淆，但使用 this 限定字段引用仍然是良好做法：

```csharp
public Point()
{
    this.x = -1;
    this.y = -1;
}
```

- 18. 在“生成”菜单上，单击“生成解决方案”。确认代码可以无错误或警告地编译。（你可以运行它，但目前它不会产生任何输出。）

属于某个类且操作属于该类特定实例的数据的方法称为实例方法。（本章后面你将遇到其他类型的方法。）在以下练习中，你将为 Point 类编写一个名为 DistanceTo 的实例方法，用于计算两点之间的距离。

## 编写和调用实例方法

- 1. 在 Visual Studio 2010 的 Classes 项目中，在构造函数之后向 Point 类添加以下名为 DistanceTo 的公共实例方法。该方法接受一个名为 other 的 Point 参数，并返回 double 类型值。

DistanceTo 方法应如下所示：

```csharp
class Point
{
    ...

    public double DistanceTo(Point other)
    {
    }
}
```

在以下步骤中，你将向 DistanceTo 实例方法的方法体添加代码，以计算并返回用于调用的 Point 对象与作为参数传递的 Point 对象之间的距离。为此，你必须计算 x 坐标和 y 坐标之间的差值。

- 2. 在 DistanceTo 方法中，声明一个名为 xDiff 的局部 int 变量，并将其初始化为 this.x 与 other.x 之间的差值，如这里加粗所示：

```
public double DistanceTo(Point other)
{
 int xDiff = this.x - other.x;
}
```

- 3. 声明另一个名为 yDiff 的局部 int 变量，并将其初始化为 this.y 与 other.y 之间的差值，如这里加粗所示：

```
public double DistanceTo(Point other)
{
 int xDiff = this.x - other.x;
 int yDiff = this.y - other.y;
}
```

要计算距离，可以使用勾股定理，计算 xDiff 的平方与 yDiff 的平方之和的平方根。System.Math 类提供了可用于计算平方根的 Sqrt 方法。

- 4. 将以下代码中加粗所示的 return 语句添加到 DistanceTo 方法的末尾以执行计算：

```
public double DistanceTo(Point other)
{
 int xDiff = this.x - other.x;
 int yDiff = this.y - other.y;
 return Math.Sqrt((xDiff * xDiff) + (yDiff * yDiff));
}
```

你现在将测试 DistanceTo 方法。

- 5. 返回 Program 类中的 DoWork 方法。在声明并初始化 origin 和 bottomRight Point 变量的语句之后，声明一个名为 distance 的 double 类型变量。将此 double 变量初始化为在 origin 对象上调用 DistanceTo 方法并将 bottomRight 对象作为参数传递给它时获得的结果。

DoWork 方法现在应如下所示：

```
static void DoWork()
{
 Point origin = new Point();
 Point bottomRight = new Point(1024, 1280);
 double distance = origin.DistanceTo(bottomRight);
}
```

![](img/463ad6792591f4a313df4fe3bda5f9d3_171_0.png)

注意 在键入 origin 后的句点字符时，Microsoft IntelliSense 应显示 DistanceTo 方法。

- 6. 向 DoWork 方法添加另一条语句，使用 Console.WriteLine 方法将 distance 变量的值写入控制台。

完成的 DoWork 方法应如下所示：

```csharp
static void DoWork()
{
    Point origin = new Point();
    Point bottomRight = new Point(1024, 1280);
    double distance = origin.DistanceTo(bottomRight);
    Console.WriteLine("Distance is: {0}", distance);
}
```

- 7. 在“调试”菜单上，单击“启动不调试”。

- 8. 确认值 1640.60537607311 写入控制台窗口。

- 9. 按 Enter 键关闭应用程序并返回到 Visual Studio 2010。

## 了解静态方法和数据

在前面的练习中，你使用了 Math 类的 Sqrt 方法；同样，在查看 Circle 类时，你读取了 Math 类的 PI 字段。仔细想一下，你调用 Sqrt 方法或读取 PI 字段的方式略显奇怪。你是在类本身上调用方法或读取字段，而不是在 Math 类型的对象上。这就像在前面练习中添加的代码中尝试编写 Point.DistanceTo 而不是 origin.DistanceTo 一样。那么发生了什么，这是如何工作的呢？

你通常会发现，并非所有方法都自然属于类的实例；它们是实用方法，因为它们提供了与任何特定类实例无关的有用功能。Sqrt 方法就是一个这样的示例。如果 Sqrt 是 Math 的实例方法，你将不得不创建一个 Math 对象来调用 Sqrt：

```csharp
Math m = new Math();
double d = m.Sqrt(42.24);
```

这将很麻烦。Math 对象在平方根计算中不会发挥任何作用。Sqrt 需要的所有输入数据都在参数列表中提供，结果通过方法的返回值传回给调用者。这里并不真正需要对象，因此将 Sqrt 强制塞入实例束缚中并不是个好主意。Math 类除了包含 Sqrt 方法和 PI 字段外，还包含许多其他数学实用方法，例如 Sin、Cos、Tan 和 Log。





在 C# 中，所有方法都必须在类内部声明。但是，如果将方法或字段声明为 static，则可以使用类名来调用该方法或访问该字段。不需要实例。这是真实 Math 类中 Sqrt 方法的声明方式：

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

定义静态方法时，它无法访问类中定义的任何实例字段；它只能使用标记为 static 的字段。此外，它只能直接调用类中标记为 static 的其他方法；非静态（实例）方法要求你先创建一个对象，然后才能在其上调用它们。

## 创建共享字段

如前一节所述，定义字段时也可以使用 static 关键字。利用此功能，你可以创建一个由单个类创建的所有对象共享的单个字段。（非静态字段局限于对象的每个实例。）在以下示例中，Circle 类中的静态字段 NumCircles 在每次创建新 Circle 对象时都会由 Circle 构造函数递增：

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

所有 Circle 对象共享同一个 NumCircles 字段，因此语句 NumCircles++; 在每次创建新实例时都会递增相同的数据。你通过指定 Circle 类而不是 Circle 对象来访问 NumCircles 字段。例如：

```
Console.WriteLine("Number of Circle objects: {0}", Circle.NumCircles);
```

> **提示** 请记住，静态方法也称为类方法。但是，静态字段通常不称为类字段；它们只是称为静态字段（有时也称为静态变量）。

## 使用 const 关键字创建静态字段

通过在字段前加上 const 关键字，你可以声明一个字段为 static，但其值永远不会更改。const 是 "constant" 的缩写。const 字段在其声明中不使用 static 关键字，但仍然是静态的。但是，由于超出本书范围的原因，只有当字段是枚举、int 或 double 等数值类型或字符串时，才能将字段声明为 const。（你将在第 9 章“使用枚举和结构体创建值类型”中了解枚举。）例如，以下是 Math 类将 PI 声明为 const 字段的方式：

```
class Math
{
    ...
    public const double PI = 3.14159265358979323846;
}
```

## 静态类

C# 语言的另一项功能是能够将类声明为 static。静态类只能包含静态成员。（使用该类创建的所有对象共享这些成员的单个副本。）静态类的目的纯粹是作为实用方法和字段的容器。静态类不能包含任何实例数据或方法，并且尝试使用 new 运算符从静态类创建对象没有意义。事实上，即使你想，也无法使用 new 通过静态类实际创建对象实例。（如果你尝试，编译器会报告错误。）如果需要执行任何初始化，静态类可以有一个默认构造函数，只要它也声明为 static 即可。任何其他类型的构造函数都是非法的，并将由编译器报告。

如果你要定义自己的 Math 类版本，一个仅包含静态成员的类，它可能如下所示：

```
public static class Math
{
    public static double Sin(double x) {...}
    public static double Cos(double x) {...}
    public static double Sqrt(double x) {...}
    ...
}
```

> **注意** 真实的 Math 类不是这样定义的，因为它实际上确实有一些实例方法。

在本章的最后一个练习中，你将向 Point 类添加一个私有静态字段，并将该字段初始化为 0。你将在两个构造函数中递增此计数。最后，你将编写一个公共静态方法来返回此私有静态字段的值。使用此字段，你可以查明已创建了多少个 Point 对象。

## 编写静态成员并调用静态方法

- 1. 使用 Visual Studio 2010，在代码和文本编辑器窗口中显示 Point 类。

- 2. 在构造函数之前，向 Point 类添加一个名为 objectCount 的私有静态字段，类型为 int。在声明时将其初始化为 0，如下所示：

```
class Point
{
    ...
    private static int objectCount = 0;
    ...
}
```

> **注意** 你可以按任意顺序编写关键字 private 和 static。首选顺序是 private 在前，static 在后。

- 3. 向两个 Point 构造函数添加一条语句来递增 objectCount 字段，如以下代码示例中加粗所示。

每次创建对象时，都会调用其构造函数。只要你在每个构造函数（包括默认构造函数）中递增 objectCount，objectCount 就会保存迄今创建的对象数量。此策略之所以有效，仅仅是因为 objectCount 是一个共享静态字段。如果 objectCount 是实例字段，则每个对象都会有自己的个人 objectCount 字段，并且该字段将被设置为 1。

Point 类现在应该如下所示：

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

    public double DistanceTo(Point other)
    {
        int xDiff = this.x - other.x;
        int yDiff = this.y - other.y;
        return Math.Sqrt((xDiff * xDiff) + (yDiff * yDiff));
    }
}
```

请注意，你不能用 this 关键字作为静态字段和方法的前缀，因为它们不属于类的当前实例。（它们实际上不属于任何实例。）

现在的问题是：Point 类的用户如何查明已创建了多少个 Point 对象？目前，objectCount 字段是私有的，在类外部不可用。一个糟糕的解决方案是将 objectCount 字段设为公共可访问。此策略将破坏类的封装；你将无法保证其值正确，因为任何人都可以更改字段中的值。一个好得多的主意是提供一个公共静态方法来返回 objectCount 字段的值。这就是你现在要做的。

- 4. 向 Point 类添加一个名为 ObjectCount 的公共静态方法，该方法返回 int 但不接受任何参数。在此方法中，返回 objectCount 字段的值，如下所示（加粗）：

```
class Point
{
    ...
    public static int ObjectCount()
    {
        return objectCount;
    }
}
```

- 5. 在代码和文本编辑器窗口中显示 Program 类，并找到 DoWork 方法。

- 6. 向 DoWork 方法添加一条语句，将 Point 类的 ObjectCount 方法返回的值写入屏幕，如以下代码示例中加粗所示。DoWork 方法应如下所示：

```
static void DoWork()
{
    Point origin = new Point();
    Point bottomRight = new Point(600, 800);
    double distance = origin.DistanceTo(bottomRight);
    Console.WriteLine("Distance is: {0}", distance);
    Console.WriteLine("No of Point objects: {0}", Point.ObjectCount());
}
```

ObjectCount 方法是通过引用 Point（类名）来调用的，而不是引用 Point 变量的名称（例如 origin 或 bottomRight）。因为在调用 ObjectCount 时已经创建了两个 Point 对象，该方法应返回值 2。

- 7. 在“调试”菜单上，单击“启动但不调试”。

确认值 2 被写入控制台窗口（在显示 distance 变量值的消息之后）。

- 8. 按 Enter 键结束程序并返回到 Visual Studio 2010。

## 匿名类

匿名类是没有名称的类。这听起来很奇怪，但实际上在本书后面你将看到的某些情况下非常有用，尤其是在使用查询表达式时。（你将在第 20 章“使用查询表达式查询内存中数据”中了解查询表达式。）目前，只需接受它们很有用这一事实即可。

你只需使用 new 关键字和一对定义类所包含字段和值的花括号来创建匿名类，如下所示：

```
myAnonymousObject = new { Name = "John", Age = 44 };
```

此类包含两个名为 Name（初始化为字符串“John”）和 Age（初始化为整数 42）的公共字段。编译器根据你指定的用于初始化字段的数据类型推断字段的类型。

当你定义匿名类时，编译器会为类生成自己的名称，但不会告诉你是什么。因此，匿名类引发了一个潜在的有趣难题。如果你不知道类的名称，如何创建适当类型的对象并将类的实例分配给它？在前面所示的代码示例中，


变量 myAnonymousObject 的类型应该是什么？答案是你不知道——这就是匿名类的要点！但是，如果你使用 var 关键字将 myAnonymousObject 声明为隐式类型变量，这就不是问题，如下所示：

```
var myAnonymousObject = new { Name = "John", Age = 44 };
```

请记住，var 关键字会导致编译器创建与用于初始化它的表达式具有相同类型的变量。在此示例中，表达式的类型是编译器为匿名类生成的任何名称。

你可以使用熟悉的点表示法访问对象中的字段，如下所示：

```
Console.WriteLine("Name: {0} Age: {1}", myAnonymousObject.Name, myAnonymousObject.Age);
```

你甚至可以创建同一匿名类的其他实例，但使用不同的值：

```
var anotherAnonymousObject = new { Name = "Diana", Age = 45 };
```

C# 编译器使用字段的名称、类型和顺序来确定两个匿名类实例是否具有相同的类型。在此示例中，变量 myAnonymousObject 和 anotherAnonymousObject 具有相同数量的字段，且名称、类型和顺序均相同，因此这两个变量都是同一匿名类的实例。这意味着你可以执行诸如以下的赋值语句：

```
anotherAnonymousObject = myAnonymousObject;
```

> 注意：此赋值语句可能无法实现你预期的效果。你将在第 8 章中了解有关分配对象变量的更多信息。

匿名类的内容有很多限制。匿名类只能包含公共字段，所有字段都必须初始化，字段不能是静态的，并且不能指定任何方法。

在本章中，你学习了如何定义新类。你了解到，默认情况下类的字段和方法是私有的，类外部的代码无法访问它们，但你可以使用 public 关键字将字段和方法公开给外部世界。你学习了如何使用 new 关键字创建类的新实例，以及如何定义可初始化类实例的构造函数。最后，你学习了如何实现静态字段和方法，以提供与任何特定类实例无关的数据和操作。

- 如果要继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 8 章。
- 如果要立即退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到“保存”对话框，请单击“是”并保存项目。

## 第 7 章快速参考

| 操作 | 操作方法 |
| :--- | :--- |
| 声明类 | 编写关键字 `class`，后跟类名，后跟一对开括号和闭括号。类的方法和字段在开括号和闭括号之间声明。例如：
```
class Point
{
  ...
}
``` |
| 声明构造函数 | 编写一个方法，其名称与类名相同，且没有返回类型（甚至不是 `void`）。例如：
```
class Point
{
  public Point(int x, int y)
  {
    ...
  }
}
``` |
| 调用构造函数 | 使用 `new` 关键字，并指定带有适当参数集的构造函数。例如：
```
Point origin = new Point(0, 0);
``` |
| 声明静态方法 | 在方法声明前编写关键字 `static`。例如：
```
class Point
{
  public static int ObjectCount()
  {
    ...
  }
}
``` |
| 调用静态方法 | 编写类名，后跟句号，后跟方法名。例如：
```
int pointsCreatedSoFar = Point.ObjectCount();
``` |
| 声明静态字段 | 在字段声明前编写关键字 `static`。例如：
```
class Point
{
  ...
  private static int objectCount;
}
``` |
| 声明 const 字段 | 在字段声明前编写关键字 `const`，并省略 `static` 关键字。例如：
```
class Math
{
...
public const double PI = ...;
}
``` |
| 访问静态字段 | 编写类名，后跟句号，后跟 `static` 字段的名称。例如：
```
double area = Math.PI * radius * radius;
``` |

## 第 8 章

### 了解值和引用

完成本章后，你将能够：

- 解释值类型和引用类型之间的区别。
- 通过使用 ref 和 out 关键字修改将参数作为方法参数传递的方式。
- 通过初始化或分配类型为 object 的变量来装箱值。
- 通过转换指向装箱值的对象引用来取消装箱值。

在第 7 章“创建和管理类和对象”中，你学习了如何声明自己的类以及如何使用 new 关键字创建对象。你还了解了如何使用构造函数初始化对象。在本章中，你将了解原始类型（例如 int、double 和 char）的特征与类类型的特征有何不同。

### 复制值类型变量和类

统称为值类型的类型包括 int、float、double 和 char。当你将变量声明为值类型时，编译器会生成代码，分配足够大的内存块来容纳相应的值。例如，声明 int 变量会导致编译器分配 4 字节的内存（32 位）。将值（例如 42）赋给 int 的语句会将该值复制到此内存块中。

类类型（例如第 7 章中描述的 Circle）的处理方式不同。当你声明 Circle 变量时，编译器不会生成分配足够大的内存块来容纳 Circle 的代码；它所做的只是分配一小块内存，该内存可能包含指向包含 Circle 的另一个内存块的地址（或引用）。（地址指定内存中项目的位置。）仅在使用 new 关键字创建对象时，才会分配实际 Circle 对象的内存。类是引用类型的一个示例。引用类型持有内存块的引用。要编写充分利用 Microsoft .NET Framework 的有效 C# 程序，你需要了解值类型和引用类型之间的区别。

**注意** C# 语言的大多数内置类型都是值类型，string 除外，string 是引用类型。本章中关于类等引用类型的描述同样适用于 string 类型。事实上，C# 中的 string 关键字只是 System.String 类的别名。

考虑以下情况：将名为 i 的变量声明为 int 并为其赋值 42。如果将另一个名为 copyi 的变量声明为 int，然后将 i 赋给 copyi，则 copyi 将保存与 i 相同的值（42）。但是，尽管 copyi 和 i 碰巧保存相同的值，但包含值 42 的内存块有两个：一个用于 i，另一个用于 copyi。如果修改 i 的值，copyi 的值不会更改。让我们在代码中看看：

```
int i = 42; // declare and initialize i
int copyi = i; // copyi contains a copy of the data in i
i++; // incrementing i has no effect on copyi
```

将变量 c 声明为 Circle（类名）的效果则大不相同。当你将 c 声明为 Circle 时，c 可以引用 Circle 对象。如果将 refc 声明为另一个 Circle，它也可以引用 Circle 对象。如果将 c 赋给 refc，则 refc 将引用与 c 相同的 Circle 对象；只有一个 Circle 对象，refc 和 c 都引用它。这里发生的情况是，编译器分配了两个内存块，一个用于 c，一个用于 refc，但每个块中包含的地址都指向存储实际 Circle 对象的同一内存位置。让我们在代码中看看：

```
Circle c = new Circle(42);
Circle refc = c;
```

下图说明了这两个示例。Circle 对象中的 at 符号 (@) 表示对内存地址的引用：

![](img/463ad6792591f4a313df4fe3bda5f9d3_182_0.png)




这种差异非常重要。特别是，这意味着方法参数的行为取决于它们是值类型还是引用类型。你将在下一个练习中探索这种差异。

> 注意 如果你确实想将 c 变量的内容复制到 refc 中，而不仅仅是复制引用，则必须让 refc 引用 Circle 类的新实例，然后按字段从 c 逐个字段复制数据到 refc，如下所示：
> Circle refc = new Circle();
> refc.radius = c.radius; // Don't try this
> 但是，如果 Circle 类中的任何成员都是私有的（如 radius 字段），则你将无法复制此数据。相反，你应该通过将私有字段公开为属性来使其数据可访问。你将在第 15 章“实现属性以访问字段”中学习如何执行此操作。

## 使用值参数和引用参数

- 1. 如果 Microsoft Visual Studio 2010 未在运行，请启动它。

- 2. 打开位于你的文档文件夹中的 (Microsoft Press\Visual CSharp Step By Step\Chapter 8)\Parameters 文件夹中的 Parameters 项目。

该项目包含三个名为 Pass.cs、Program.cs 和 WrappedInt.cs 的 C# 代码文件。

- 3. 在代码和文本编辑器窗口中显示 Pass.cs 文件。向 Pass 类添加一个名为 Value 的公共静态方法，替换 // to do 注释，如以下代码示例中以粗体显示。该方法应接受一个名为 param 的单个 int 参数（值类型），返回类型为 void。Value 方法的主体应简单地将 42 赋值给 param。

```csharp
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
```

- 4. 在代码和文本编辑器窗口中显示 Program.cs 文件，然后找到 Program 类的 DoWork 方法。

当程序开始运行时，DoWork 方法由 Main 方法调用。如第 7 章所述，方法调用被包装在 try 块中，后跟 catch 处理程序。

- 5. 向 DoWork 方法添加四条语句以执行以下任务：

- 1. 声明一个名为 i 的局部 int 变量，并将其初始化为 0。
- 2. 使用 Console.WriteLine 将 i 的值写入控制台。
- 3. 调用 Pass.Value，将 i 作为参数传递。
- 4. 再次将 i 的值写入控制台。

通过在调用 Pass.Value 之前和之后调用 Console.WriteLine，你可以查看调用 Pass.Value 是否实际修改了 i 的值。完成的 DoWork 方法应完全如下所示：

```csharp
static void DoWork()
{
    int i = 0;
    Console.WriteLine(i);
    Pass.Value(i);
    Console.WriteLine(i);
}
```

- 6. 在“调试”菜单上，单击“启动但不调试”以生成并运行程序。

- 7. 确认值 0 在控制台窗口中写入两次。

Pass.Value 方法中用于更新参数并将其设置为 42 的赋值语句使用的是传入参数的副本，原始参数 i 完全不受影响。

- 8. 按 Enter 键关闭应用程序。

你现在将看到当你传递一个包装在类内部的 int 参数时会发生什么。

- 9. 在代码和文本编辑器窗口中显示 WrappedInt.cs 文件。向 WrappedInt 类添加一个名为 Number 的公共实例字段，类型为 int，如这里以粗体显示：

```csharp
namespace Parameters
{
    class WrappedInt
    {
        public int Number;
    }
}
```

- 10. 在代码和文本编辑器窗口中显示 Pass.cs 文件。向 Pass 类添加一个名为 Reference 的公共静态方法。该方法应接受一个名为 param 的单个 WrappedInt 参数，返回类型为 void。Reference 方法的主体应将 42 赋值给 param.Number，如下所示：

```csharp
public static void Reference(WrappedInt param)
{
    param.Number = 42;
}
```

- 11. 在代码和文本编辑器窗口中显示 Program.cs 文件。注释掉 DoWork 方法中的现有代码，并添加四条更多语句以执行以下任务：

- a. 声明一个名为 wi 的局部 WrappedInt 变量，并通过调用默认构造函数将其初始化为新的 WrappedInt 对象。
- b. 将 wi.Number 的值写入控制台。
- c. 调用 Pass.Reference 方法，将 wi 作为参数传递。
- d. 再次将 wi.Number 的值写入控制台。

与之前一样，通过 Console.WriteLine 的调用，你可以查看调用 Pass.Reference 是否修改了 wi.Number 的值。DoWork 方法现在应完全如下所示（新语句以粗体显示）：

```csharp
static void DoWork()
{
    // int i = 0;
    // Console.WriteLine(i);
    // Pass.Value(i);
    // Console.WriteLine(i);

    WrappedInt wi = new WrappedInt();
    Console.WriteLine(wi.Number);
    Pass.Reference(wi);
    Console.WriteLine(wi.Number);
}
```

- 12. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

这次，控制台窗口中显示的两个值分别对应 Pass.Reference 之前和之后的 wi.Number 值。你应该看到输出值 0 和 42。

- 13. 按 Enter 键关闭应用程序并返回到 Visual Studio 2010。

为了解释前面的练习所显示的内容，wi.Number 的值由编译器生成的默认构造函数初始化为 0。wi 变量包含对新创建的 WrappedInt 对象（包含一个 int）的引用。然后将 wi 变量作为参数复制到 Pass.Reference 方法。因为 WrappedInt 是一个类（引用类型），wi 和 param 都引用同一个 WrappedInt 对象。通过 Pass.Reference 方法中的 param 变量对对象内容所做的任何更改，在方法完成时都可以使用 wi 变量查看。以下图示说明了当 WrappedInt 对象作为参数传递给 Pass.Reference 方法时会发生什么：

![](img/463ad6792591f4a313df4fe3bda5f9d3_186_0.png)

## 了解 null 值和可空类型

声明变量时，初始化它始终是个好主意。对于值类型，常见的代码如下：

```csharp
int i = 0;
double d = 0.0;
```

请记住，要初始化类等引用变量，可以创建类的新实例并将引用变量赋值给新对象，如下所示：

```csharp
Circle c = new Circle(42);
```

这很好，但如果你实际上不想创建新对象——也许变量的目的仅仅是存储对现有对象的引用，该怎么办？在以下代码示例中，Circle 变量 copy 已初始化，但后来它被赋值为 Circle 类另一个实例的引用：

```csharp
Circle c = new Circle(42);
Circle copy = new Circle(99); // Some random value, for initializing copy
...
copy = c; // copy and c refer to the same object
```

将 c 赋值给 copy 后，你用来初始化 copy 的那个半径为 99 的原始 Circle 对象会发生什么？不再有任何东西引用它。在这种情况下，运行时可以通过执行称为垃圾回收的操作来回收内存，你将在第 14 章“使用垃圾回收和资源管理”中了解更多相关信息。目前需要理解的重要一点是，垃圾回收是一项可能耗时的操作。

你可能会争辩说，如果变量在程序的某个点将被赋值为对另一个对象的引用，那么初始化它就没有意义。但这是糟糕的编程实践，可能会导致代码中的问题。例如，你不可避免地会遇到这种情况：你只希望在变量不包含引用时才将其引用到对象，如以下代码示例所示：

```csharp
Circle c = new Circle(42);
Circle copy;    // Uninitialized !!!
...
if (copy == // what goes here?)
    copy = c;   // copy and c refer to the same object
```

if 语句的目的是测试 copy 变量以查看它是否已初始化，但应该将此变量与哪个值进行比较呢？答案是使用一个称为 null 的特殊值。

在 C# 中，你可以将 null 值赋给任何引用变量。null 值仅表示该变量不引用内存中的对象。你可以这样使用它：

```csharp
Circle c = new Circle(42);
Circle copy = null; // Initialized
...
if (copy == null)
    copy = c; // copy and c refer to the same object
```

### 使用可空类型

null 值对于初始化引用类型很有用，但 null 本身是一个引用，你不能将其赋给值类型。因此，以下语句在 C# 中是非法的：

```csharp
int i = null; // illegal
```

但是，C# 定义了一个修饰符，你可以使用它来声明变量是可空值类型。可空值类型的行为与原始值类型类似，但你可以将 null 值赋给它。你使用问号 (?) 来指示值类型是可空的，如下所示：

```csharp
int? i = null; // legal
```

你可以通过以与引用类型相同的方式测试可空变量来确定它是否包含 null：

```csharp
if (i == null)
...
```





你可以将适当值类型的表达式直接赋值给可空变量。以下示例都是合法的：

```
int? i = null;
int j = 99;
i = 100; // Copy a value type constant to a nullable type
i = j; // Copy a value type variable to a nullable type
```

你应该注意，反之不成立。你不能将可空值赋给普通值类型变量。因此，根据前一示例中变量 i 和 j 的定义，以下语句不被允许：

```
j = i; // Illegal
```

如果你考虑到变量 i 可能包含 null，而 j 是不能包含 null 的值类型，那么这很合理。这也意味着，你不能将可空变量作为参数传递给期望普通值类型的方法。如果你还记得，前一练习中的 Pass.Value 方法期望一个普通 int 参数，因此以下方法调用无法编译：

```
int? i = 99;
Pass.Value(i); // Compiler error
```

## 了解可空类型的属性

可空类型公开了一对可用的属性，你在 Chapter 6，“管理错误和异常”中已经接触过它们。HasValue 属性指示可空类型是包含值还是为 null，你可以通过读取 Value 属性来检索非空可空类型的值，如下所示：

```
int? i = null;
...
if (i.HasValue)
{
    i = 99;
}
else
{
    Console.WriteLine(i.Value);
}
```

回顾 Chapter 4，“使用决策语句”中提到的，NOT 运算符 (!) 会对布尔值取反。这段代码片段测试可空变量 i，如果它没有值（即为 null），则赋值为 99；否则，显示变量的值。在此示例中，使用 HasValue 属性并不比直接测试 null 值更有优势。此外，读取 Value 属性是读取变量内容的一种冗长方式。然而，这些表面上的不足之处是因为 int? 是一种非常简单的可空类型。你可以创建更复杂的值类型，并用它们来声明可空变量，此时使用 HasValue 和 Value 属性的优势会更加明显。你将在 Chapter 9，“使用枚举和结构体创建值类型”中看到一些示例。

注意 可空类型的 Value 属性是只读的。你可以使用此属性读取变量的值，但不能修改它。要更新可空变量，请使用普通赋值语句。

## 使用 ref 和 out 参数

通常，当你将参数传递给方法时，对应的参数会使用参数的副本进行初始化。无论参数是值类型（如 int）、可空类型（如 int?）还是引用类型（如 WrappedInt），情况均如此。这种安排意味着，对参数的任何更改都不可能影响传入的参数值。例如，在以下代码中，输出到控制台的值是 42 而不是 43。DoIncrement 方法递增的是参数（arg）的副本，而不是原始参数。

```
static void DoIncrement(int param)
{
    param++;
}

static void Main()
{
    int arg = 42;
    DoIncrement(arg);
    Console.WriteLine(arg); // writes 42, not 43
}
```

在前一练习中，你已经看到，如果方法的参数是引用类型，则使用该参数所做的任何更改都会更改传入参数所引用的数据。关键点在于，虽然被引用的数据发生了变化，但作为参数传递的参数本身没有变化——它仍然引用同一个对象。换句话说，虽然可以通过参数修改参数所引用的对象，但无法修改参数本身（例如，将其设置为引用完全不同的对象）。大多数情况下，这种保证非常有用，有助于减少程序中的错误数量。不过，偶尔你可能希望编写一个确实需要修改参数的方法。C# 提供了 ref 和 out 关键字，以便你可以执行此操作。

## 创建 ref 参数

如果在参数前加上 ref 关键字，则该参数将成为实际参数的别名（或引用），而不是参数的副本。使用 ref 参数时，你对参数所做的任何操作也会作用于原始参数，因为参数和参数都引用同一个对象。当将参数作为 ref 参数传递时，你也必须在参数前加上 `ref` 关键字。这种语法为程序员提供了一个有用的视觉提示，表明参数可能会更改。以下是前一示例的再次展示，这次已修改为使用 `ref` 关键字：

```
static void DoIncrement(ref int param) // using ref
{
    param++;
}

static void Main()
{
    int arg = 42;
    DoIncrement(ref arg); // using ref
    Console.WriteLine(arg); // writes 43
}
```

这次，你将原始参数的引用（而不是原始参数的副本）传递给 `DoIncrement` 方法，因此该方法使用此引用所做的任何更改也会更改原始参数。这就是为什么控制台上显示的值是 43。

在使用变量之前必须先为其赋值的规则仍然适用于 `ref` 参数。例如，在以下示例中，`arg` 未初始化，因此此代码无法编译。这种失败的原因是 `DoIncrement` 内部的 `param++` 实际上是 `arg++`，而 `arg++` 仅在 `arg` 具有定义值时才被允许：

```
static void DoIncrement(ref int param)
{
    param++;
}

static void Main()
{
    int arg; // not initialized
    DoIncrement(ref arg);
    Console.WriteLine(arg);
}
```

## 创建 out 参数

编译器会检查 `ref` 参数在调用方法之前是否已赋值。但是，有时你可能希望方法来初始化参数。你可以使用 `out` 关键字来实现这一点。

`out` 关键字与 `ref` 关键字类似。你可以在参数前加上 `out` 关键字，使该参数成为参数的别名。与使用 `ref` 时一样，你对参数所做的任何操作也会作用于原始参数。当将参数传递给 `out` 参数时，你也必须在参数前加上 `out` 关键字。

关键字 out 是 output 的缩写。当将 out 参数传递给方法时，方法必须为其赋值。以下示例无法编译，因为 DoInitialize 未为 param 赋值：

```
static void DoInitialize(out int param)
{
    // Do nothing
}
```

但是，以下示例可以编译，因为 DoInitialize 现在为 param 赋值了：

```
static void DoInitialize(out int param)
{
    param = 42;
}
```

因为 out 参数必须由方法赋值，所以你可以在不初始化其参数的情况下调用方法。例如，以下代码调用 DoInitialize 来初始化变量 arg，然后在控制台上显示它：

```
static void DoInitialize(out int param)
{
    param = 42;
}

static void Main()
{
    int arg; // not initialized
    DoInitialize(out arg);
    Console.WriteLine(arg); // writes 42
}
```

你将在下一练习中检查 ref 参数。

## 使用 ref 参数

- 1. 返回 Visual Studio 2010 中的 Parameters 项目。
- 2. 在代码和文本编辑器窗口中显示 Pass.cs 文件。
- 3. 编辑 Value 方法，使其将参数作为 ref 参数接受。

Value 方法应如下所示：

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

- 4. 在代码和文本编辑器窗口中显示 Program.cs 文件。
- 5. 取消前四条语句的注释。编辑 DoWork 方法的第三条语句，使 Pass.Value 方法调用将其参数作为 ref 参数传递。

> 注意 保留创建和测试 WrappedInt 对象的四条语句不变。

DoWork 方法现在应如下所示：

```
class Application
{
    static void DoWork()
    {
        int i = 0;
        Console.WriteLine(i);
        Pass.Value(ref i);
        Console.WriteLine(i);
        ...
    }
}
```

- 6. 在“调试”菜单上，单击“启动但不调试”以生成并运行程序。

这次，写入控制台窗口的前两个值是 0 和 42。此结果表明对 Pass.Value 方法的调用已成功修改了参数 i。

- 7. 按 Enter 键关闭应用程序并返回到 Visual Studio 2010。

> 注意 你可以在引用类型参数和值类型参数上使用 ref 和 out 修饰符。效果完全相同。参数成为参数的别名。如果将参数重新赋值给新构造的对象，则也会实际将参数重新赋值给新构造的对象。

## 计算机内存的组织方式

计算机使用内存来保存正在执行的程序以及这些程序使用的数据。要了解值类型和引用类型之间的差异，了解数据在内存中的组织方式很有帮助。





像 C# 所使用的操作系统和语言运行时经常将用于存储数据的内存分为两个独立的块，每个块以不同的方式管理。这两块内存传统上被称为 *栈* 和 *堆*。栈和堆的用途截然不同：

- 当你调用方法时，其参数和局部变量所需的内存始终从栈中获取。当方法结束时（无论是返回还是抛出异常），为参数和局部变量获取的内存会自动释放回栈，并在调用另一个方法时可供重用。

- 当你使用 new 关键字创建对象（类的实例）时，构建对象所需的内存始终从堆中获取。你已经看到，可以使用引用变量从多个位置引用同一个对象。当对象的最后一个引用消失时，该对象使用的内存即可供重用（尽管可能不会立即被回收）。第 14 章详细讨论了堆内存的回收方式。

> **注意** 所有值类型都在栈上创建。所有引用类型（对象）都在堆上创建（尽管引用本身在栈上）。可空类型实际上是引用类型，并且在堆上创建。

*栈* 和 *堆* 这两个名称来源于运行时管理内存的方式：

- 栈内存的组织方式就像一叠堆放在一起的盒子。调用方法时，每个参数都放在一个盒子里，该盒子放在栈顶。每个局部变量也会分配一个盒子，并放在栈上已有盒子的顶部。当方法结束时，其所有盒子都会从栈中移除。

- 堆内存就像房间里散乱堆放的一大堆盒子，而不是整齐地叠在一起。每个盒子都有一个标签，指示它是否正在使用。创建新对象时，运行时会搜索空盒子或将其分配给对象。对象的引用存储在栈上的局部变量中。运行时会跟踪每个盒子的引用数量。（请记住，两个变量可以引用同一个对象。）当最后一个引用消失时，运行时会将盒子标记为未使用，并在将来的某个时刻清空盒子并使其可供重用。

## 使用栈和堆

现在让我们来看看调用以下方法 Method 时会发生什么：

```
void Method(int param)
{
    Circle c;
    c = new Circle(param);
    ...
}
```

假设传递给 param 的参数是值 42。调用方法时，会从栈中分配一块内存（刚好够一个 int 使用），并用值 42 进行初始化。当执行进入方法内部时，还会从栈中分配另一块足够大的内存来保存引用（一个内存地址），但保持未初始化状态。（这是针对 Circle 变量 c 的。）接下来，会从堆中分配另一块足够大的内存来容纳一个 Circle 对象。这就是 new 关键字所做的操作。Circle 构造函数运行以将这块原始堆内存转换为 Circle 对象。对该 Circle 对象的引用存储在变量 c 中。下图说明了这种情况：

![](img/463ad6792591f4a313df4fe3bda5f9d3_194_0.png)

此时，你应该注意两点：

- 虽然对象存储在堆上，但对对象的引用（变量 c）存储在栈上。
- 堆内存不是无限的。如果堆内存耗尽，new 运算符将抛出 OutOfMemoryException，并且对象不会被创建。

> **注意** Circle 构造函数也可能抛出异常。如果发生这种情况，分配给 Circle 对象的内存将被回收，构造函数返回的值将为 null。

当方法结束时，参数和局部变量超出作用域。为 c 和 param 获取的内存会自动释放回栈。运行时会注意到 Circle 对象不再被引用，并在将来的某个时刻安排由堆回收其内存。（参见第 14 章）

## System.Object 类

Microsoft .NET Framework 中最重要的引用类型之一是 System 命名空间中的 Object 类。要充分理解 System.Object 类的重要性，你需要了解继承，这在第 12 章“使用继承”中有所描述。目前，只需接受所有类都是 System.Object 的专用类型，并且可以使用 System.Object 创建可以引用任何引用类型的变量即可。System.Object 是一个非常重要的类，以至于 C# 提供了 object 关键字作为 System.Object 的别名。在代码中，你可以使用 object，也可以编写 System.Object；两者含义完全相同。

**提示** 优先使用 object 关键字而非 System.Object。它更直接，并且与其他作为类同义词的关键字保持一致（例如 string 对应 System.String，以及你将在第 9 章中发现的其他一些关键字）。

在以下示例中，变量 c 和 o 都引用同一个 Circle 对象。c 的类型是 Circle，而 o 的类型是 object（System.Object 的别名），这实际上为内存中的同一项提供了两种不同的视图：

```
Circle c;
c = new Circle(42);
object o;
o = c;
```

![](img/463ad6792591f4a313df4fe3bda5f9d3_195_0.png)

## 装箱

正如你刚才所见，object 类型的变量可以引用任何引用类型的对象。但是，object 类型的变量也可以引用值类型。例如，以下两条语句将值类型 int 变量 i 初始化为 42，然后将引用类型 object 变量 o 初始化为 i：

```
int i = 42;
object o = i;
```

第二条语句需要稍作解释，以便理解实际发生了什么。请记住，i 是值类型，并且存储在栈上。如果 o 内部的引用直接指向 i，那么该引用将指向栈。但是，所有引用都必须指向堆上的对象；创建指向栈上项目的引用可能会严重影响运行时的稳健性并产生潜在的安全缺陷，因此不允许这样做。因此，运行时从堆中分配一块内存，将整数 i 的值复制到这块内存中，然后让对象 o 引用这个副本。这种从栈到堆的自动复制称为装箱。下图显示了结果：

![](img/463ad6792591f4a313df4fe3bda5f9d3_196_0.png)

> **重要** 如果修改变量的原始值，堆上的值不会改变。同样，如果修改堆上的值，变量的原始值也不会改变。

## 拆箱

因为 object 类型的变量可以引用值的装箱副本，所以允许你通过该变量访问该装箱值是合理的。你可能希望能够使用类似这样的简单赋值语句来访问变量 o 引用的装箱 int 值：

```
int i = o;
```

但是，如果尝试这种语法，你会得到编译时错误。仔细想想，不能使用 int i = o; 语法是很合理的。毕竟，o 可能引用绝对任何东西，而不仅仅是 int。考虑如果允许这条语句，以下代码会发生什么：

```
Circle c = new Circle();
int i = 42;
object o;

o = c; // o refers to a circle
i = o; // what is stored in i?
```

要获取装箱副本的值，必须使用所谓的强制转换。这是一种在执行转换之前检查是否可以安全地将一种类型转换为另一种类型的操作。你在对象变量前加上括号中的类型名称，如以下示例所示：

```
int i = 42;
object o = i; // boxes
i = (int)o; // compiles okay
```

这种强制转换的效果很微妙。编译器注意到你在强制转换中指定了 int 类型。接下来，编译器生成代码以检查 o 在运行时实际引用的内容。它可能是绝对任何东西。仅仅因为你的强制转换说 o 引用一个 int，并不意味着它实际上确实如此。如果 o 确实引用一个装箱 int 且一切匹配，则强制转换成功，编译器生成的代码会从装箱 int 中提取值并将其复制到 i。（在此示例中，装箱值随后存储在 i 中。）这称为拆箱。下图显示了正在发生的情况：

![](img/463ad6792591f4a313df4fe3bda5f9d3_197_0.png)

但是，如果 o 不引用装箱 int，则会发生类型不匹配，导致强制转换失败。编译器生成的代码会在运行时抛出 InvalidCastException。以下是一个失败的拆箱强制转换示例：

```
Circle c = new Circle(42);
object o = c; // doesn't box because Circle is a reference variable
int i = (int)o; // compiles okay but throws an exception at run time
```

你将在后续练习中看到装箱和拆箱。请记住，装箱和拆箱是代价高昂的操作，因为需要进行大量检查并且需要分配额外的堆内存。装箱有其用途，但不当使用会严重影响程序的性能。你将在第 18 章“泛型介绍”中看到装箱的替代方案。





![](img/463ad6792591f4a313df4fe3bda5f9d3_198_0.png)

## 安全地转换数据

通过使用转换，你可以指定，据你认为，对象引用的数据具有特定类型，并且可以安全地使用该类型引用对象。这里的关键短语是“据你认为”。C# 编译器在构建应用程序时会信任你，但运行时更加怀疑，并且在应用程序运行时会实际检查是否确实如此。如果内存中对象的类型与转换不匹配，运行时将抛出 InvalidCastException，如前一节所述。你应该做好准备来捕获此异常，并在发生时适当地处理它。

但是，在对象的类型不是你所期望的类型时捕获异常并尝试恢复是一种相当笨拙的方法。C# 提供了另外两个非常有用的运算符，可以帮助你以更优雅的方式执行转换：is 和 as 运算符。

### is 运算符

你可以使用 is 运算符来验证对象的类型是否符合你的预期，如下所示：

```
WrappedInt wi = new WrappedInt();
...
object o = wi;
if (o is WrappedInt)
{
    WrappedInt temp = (WrappedInt)o; // This is safe; o is a WrappedInt
}
...
```

is 运算符有两个操作数：左侧是对对象的引用，右侧是类型名称。如果堆上引用的对象具有指定类型，is 求值为 true；否则，求值为 false。前面的代码仅在知道转换会成功时才尝试将对象变量 o 的引用进行转换。

### as 运算符

as 运算符与 is 运算符的作用类似，但方式稍微有所截短。你可以这样使用 as 运算符：

```
WrappedInt w1 = new WrappedInt();
...
object o = w1;
WrappedInt temp = o as WrappedInt;
if (temp != null)
... // Cast was successful
```

与 is 运算符一样，as 运算符以对象和类型作为其操作数。运行时尝试将对象转换为指定类型。如果转换成功，则返回结果，并且在此示例中，它被赋给 WrappedInt 变量 temp。如果转换不成功，as 运算符求值为 null 值，并将其赋给 temp。

这里对 is 和 as 运算符的描述还不够全面，你将在第 12 章中再次遇到它们。

## 指针和非安全代码

本节仅供你参考，面向熟悉 C 或 C++ 的开发人员。如果你是编程新手，请随意跳过本节！

如果你已经使用 C 或 C++ 等语言编写过程序，那么本章中关于对象引用的大部分讨论可能会让你感到熟悉。虽然 C 和 C++ 都没有显式引用类型，但这两种语言都有一种提供类似功能的构造——指针。

指针是一个变量，它保存内存中（在堆上或栈上）某个项的地址或引用。使用特殊语法来标识变量为指针。例如，以下语句将变量 pi 声明为指向整数的指针：

```
int *pi;
```

虽然变量 pi 被声明为指针，但在你对其进行初始化之前，它实际上并不指向任何位置。例如，要使用 pi 指向整数变量 i，你可以使用以下语句和地址运算符 (&)，该运算符返回变量的地址：

```
int *pi;
int i = 99;
pi = &i;
```

你可以像这样通过指针变量 pi 访问和修改变量 i 中保存的值：

```
*pi = 100;
```

这段代码将变量 i 的值更新为 100，因为 pi 指向与变量 i 相同的内存位置。

学习 C 和 C++ 的开发人员面临的主要问题之一是理解指针使用的语法。`*` 运算符至少有两种含义（除了作为算术乘法运算符之外），并且关于何时使用 `&` 而不是 `*` 往往存在很大混淆。指针的另一个问题是，很容易指向无效位置，或者根本忘记指向任何位置，然后尝试引用所指向的数据。结果要么是垃圾数据，要么是程序因错误而失败，因为操作系统检测到尝试访问内存中的非法地址。许多现有系统中还存在一系列因指针管理不当而导致的安全缺陷；某些环境（不是 Microsoft Windows）无法强制执行检查，以确保指针不引用属于另一个进程的内存，从而打开了可能泄露机密数据的大门。

引用变量被添加到 C# 中以避免所有这些问题。如果你真的想，可以继续在 C# 中使用指针，但必须将代码标记为 `unsafe`。`unsafe` 关键字可以用来标记一段代码块或整个方法，如下所示：

```
public static void Main(string[] args)
{
    int x = 99, y = 100;
    unsafe
    {
        swap (&x, &y);
    }
    Console.WriteLine("x is now {0}, y is now {1}", x, y);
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

当你编译包含非安全代码的程序时，必须指定 `/unsafe` 选项。

非安全代码也影响内存的管理方式；在非安全代码中创建的对象被称为非托管对象。我们将在第 14 章中更详细地讨论此问题。

在本章中，你学习了直接在栈上保存其值的值类型与间接引用堆上其对象的引用类型之间的一些重要区别。你还学习了如何在方法参数上使用 ref 和 out 关键字来访问参数。你看到，将值（例如 int 42）赋给 System.Object 类的变量会在堆上创建该值的装箱副本，然后导致 System.Object 变量引用此装箱副本。你还看到，将值类型变量（例如 int）赋给 System.Object 类的变量会将值（或拆箱）复制到 System.Object 类中使用的内存。

- **如果你想继续下一章**  
  保持 Visual Studio 2010 运行，并转到第 9 章。

- **如果你想现在退出 Visual Studio 2010**  
  在“文件”菜单上，单击“退出”。如果你看到“保存”对话框，请单击“是”并保存项目。

## 第 8 章速查

| 要 | 执行此操作 |
|---|---|
| 复制值类型变量 | 直接复制即可。因为变量是值类型，你将拥有相同值的两个副本。例如：<br>int i = 42;<br>int copy1 = i; |
| 复制引用类型变量 | 直接复制即可。因为变量是引用类型，你将拥有指向同一对象的两个引用。例如：<br>Circle c = new Circle(42);<br>Circle refc = c; |
| 声明可以保存值类型或 null 值的变量 | 使用 ? 修饰符与类型一起声明变量。例如：<br>int? i = null; |
| 将参数传递给 ref 参数 | 在参数前加上 ref 关键字。这使参数成为实际参数的别名，而不是参数的副本。方法可以更改参数的值，并且此更改是针对实际参数而不是本地副本进行的。例如：<br>static void Main()<br>{<br>    int arg = 42;<br>    DoWork(ref arg);<br>    Console.WriteLine(arg);<br>} |
| 将参数传递给 out 参数 | 在参数前加上 out 关键字。这使参数成为实际参数的别名，而不是参数的副本。方法**必须**为参数赋值，并且此值是针对实际参数进行的。例如：<br>static void Main()<br>{<br>    int arg = 42;<br>    DoWork(out arg);<br>    Console.WriteLine(arg);<br>} |
| 装箱值 | 将 object 类型的变量初始化或赋值为该值。例如：<br>object o = 42; |
| 拆箱值 | 将引用装箱值的对象引用转换为值变量的类型。例如：<br>int i = (int)o; |
| 安全地转换对象 | 使用 is 运算符测试转换是否有效。例如：<br>WrappedInt wi = new WrappedInt();<br>...<br>object o = wi;<br>if (o is WrappedInt)<br>{<br>    WrappedInt temp = (WrappedInt)o;<br>    ...<br>}<br><br>或者，使用 as 运算符执行转换，并测试结果是否为 null。例如：<br>WrappedInt wi = new WrappedInt();<br>...<br>object o = wi;<br>WrappedInt temp = o as WrappedInt;<br>if (temp != null)<br>... |





## 使用枚举和结构创建值类型

完成本章后，你将能够：

- 声明枚举类型。
- 创建和使用枚举类型。
- 声明结构类型。
- 创建和使用结构类型。
- 解释结构与类之间行为差异。

在第8章“理解值和引用”中，你了解了Microsoft Visual C#中存在的两种基本类型：值类型和引用类型。值类型变量直接在栈上保存其值，而引用类型变量保存对堆上对象的引用。在第7章“创建和管理类和对象”中，你学习了如何通过定义类来创建自己的引用类型。在本章中，你将学习如何创建自己的值类型。

C#支持两种值类型：枚举和结构。我们将逐一介绍它们。

### 使用枚举

假设你想在程序中表示一年四季。你可以使用整数0、1、2和3分别代表春季、夏季、秋季和冬季。这种系统可行，但不够直观。如果在代码中使用整数值0，并不明显某个特定的0代表春季。这也不是一个非常健壮的解决方案。例如，如果你声明一个名为season的int变量，没有任何东西能阻止你将其赋为0、1、2或3之外的任何合法整数值。C#提供了一个更好的解决方案。你可以创建一个枚举（有时称为枚举类型），其值限于一组符号名称。

### 声明枚举

你通过使用enum关键字，后跟一组标识类型可拥有的合法值的符号（括在花括号之间）来定义枚举。以下是如何声明名为Season的枚举，其字面值限于符号名称Spring、Summer、Fall和Winter：

```
enum Season { Spring, Summer, Fall, Winter }
```

### 使用枚举

声明枚举后，你可以像使用任何其他类型一样使用它。如果你的枚举名为Season，你可以创建类型为Season的变量、类型为Season的字段和类型为Season的参数，如本示例所示：

```
enum Season { Spring, Summer, Fall, Winter }
```

```
class Example
{
    public void Method(Season parameter)
    {
        Season localVariable;
        ...
    }

    private Season currentSeason;
}
```

在读取枚举变量的值之前，必须为其赋值。你只能将枚举定义的值赋给枚举变量。例如：

```
Season colorful = Season.Fall;
Console.WriteLine(colorful); // writes out 'Fall'
```

> **注意** 与所有值类型一样，你可以使用?修饰符创建枚举变量的可空版本。然后可以将null值以及枚举定义的值赋给变量：
> Season? colorful = null;

请注意，你必须写Season.Fall，而不能只写Fall。所有枚举字面名称都由其枚举类型限定范围。这很有用，因为它允许不同的枚举巧合地包含同名的字面量。

另外，请注意，当使用Console.WriteLine显示枚举变量时，编译器生成的代码会写出与变量值匹配的字面量的名称。如果需要，你可以使用所有枚举自动包含的内置ToString方法，将枚举变量显式转换为表示其当前值的字符串。例如：

```
string name = colorful.ToString();
Console.WriteLine(name); // also writes out 'Fall'
```

许多可用于整数变量的标准运算符也可用于枚举变量（按位运算和移位运算符除外，这些将在第16章“使用索引器”中介绍）。例如，你可以使用相等运算符(==)比较同一类型的两个枚举变量是否相等，甚至可以对枚举变量进行算术运算（尽管结果可能并不总是有意义）。

### 选择枚举字面值

在内部，枚举类型将整数值与枚举的每个元素关联。默认情况下，编号从第一个元素的0开始，以1为步长递增。可以检索枚举变量的基础整数值。为此，必须将其强制转换为其基础类型。请记住，在第8章关于装箱/拆箱的讨论中，类型转换在转换有效且有意义的情况下，将数据从一种类型转换为另一种类型。以下代码示例写出值2，而不是单词Fall（在Season枚举中，Spring为0，Summer为1，Fall为2，Winter为3）：

```
enum Season { Spring, Summer, Fall, Winter }
...
Console.WriteLine((int)colorful); // writes out '2'
```

如果你愿意，可以将特定整数常量（例如1）与枚举字面量（例如Spring）关联，如以下示例所示：

```
enum Season { Spring = 1, Summer, Fall, Winter }
```

> **重要** 用于初始化枚举字面量的整数值必须是编译时常量值（例如1）。

如果你没有显式地为枚举字面量赋予常量整数值，编译器会给它赋一个比前一个枚举字面量的值大1的值（第一个枚举字面量除外，编译器为其赋予默认值0）。在前面的示例中，Spring、Summer、Fall和Winter的基础值现在分别为1、2、3和4。

你可以允许多个枚举字面量具有相同的基础值。例如，在英国，Fall被称为Autumn。你可以如下兼顾两种文化：

```
enum Season { Spring, Summer, Fall, Autumn = Fall, Winter }
```

### 选择枚举的基础类型

声明枚举时，枚举字面量被赋予int类型的值。你也可以选择将枚举基于不同的基础整数类型。例如，要声明Season的基础类型是short而不是int，可以这样写：

```
enum Season : short { Spring, Summer, Fall, Winter }
```

这样做的主要原因是节省内存；int占用的内存比short多，如果你不需要int可用的整个值范围，使用较小的数据类型是有意义的。

你可以将枚举基于八种整数类型中的任意一种：byte、sbyte、short、ushort、int、uint、long或ulong。所有枚举字面量的值必须落在所选基础类型的范围内。例如，如果将枚举基于byte数据类型，最多可以有256个字面量（从0开始）。

既然你知道如何声明枚举，下一步就是使用它。在以下练习中，你将使用控制台应用程序来声明和使用表示一年月份的枚举。

### 创建和使用枚举

- 1. 如果Microsoft Visual Studio 2010未运行，请启动它。
- 2. 打开StructsAndEnums项目，位于你的文档文件夹中的\Microsoft Press\Visual CSharp Step By Step\Chapter 9\StructsAndEnums文件夹中。
- 3. 在代码和文本编辑器窗口中，显示Month.cs文件。源文件包含一个名为StructsAndEnums的空命名空间。
- 4. 在StructsAndEnums命名空间内添加一个名为Month的枚举，用于建模一年中的月份，如下面加粗所示。Month的12个枚举字面量从January到December。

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

- 5. 在代码和文本编辑器窗口中，显示Program.cs文件。

   与前几章的练习一样，Main方法调用DoWork方法并捕获发生的任何异常。

- 6. 在代码和文本编辑器窗口中，向DoWork方法添加一条语句，声明一个名为first的Month类型变量并将其初始化为Month.January。添加另一条语句，将first变量的值写入控制台。

   DoWork方法应如下所示：

```
static void DoWork()
{
    Month first = Month.January;
    Console.WriteLine(first);
}
```

> **注意** 当你键入Month后面的句点时，Microsoft IntelliSense将自动显示Month枚举中的所有值。

- 7. 在“调试”菜单上，单击“启动不调试”。

   Visual Studio 2010生成并运行程序。确认单词January写入控制台。

- 8. 按Enter关闭程序并返回到Visual Studio 2010编程环境。

- 9. 向DoWork方法添加两条更多语句，以递增first变量并将其新值显示到控制台，如下面加粗所示：

```
static void DoWork()
{
    Month first = Month.January;
    Console.WriteLine(first);
    first++;
    Console.WriteLine(first);
}
```

- 10. 在“调试”菜单上，单击“启动不调试”。

   Visual Studio 2010生成并运行程序。确认单词January和February写入控制台。

请注意，对枚举变量执行数学运算（例如递增运算）会更改变量的内部整数值。当变量写入控制台时，将显示相应的枚举值。





- 11. 按 Enter 关闭程序并返回到 Visual Studio 2010 编程环境。

- 12. 修改 DoWork 方法中的第一条语句，将第一个变量初始化为 Month.December，如下面的粗体所示：

```
static void DoWork()
{
    Month first = Month.December;
    Console.WriteLine(first);
    first++;
    Console.WriteLine(first);
}
```

- 13. 在“调试”菜单上，单击“不启动调试”。

Visual Studio 2010 生成并运行程序。这次，单词 December 会写入控制台，后跟数字 12。虽然可以对枚举进行算术运算，但如果运算结果超出枚举器定义的值范围，运行时所能做的就是将变量的值解释为相应的整数值。

- 14. 按 Enter 关闭程序并返回到 Visual Studio 2010 编程环境。

## 使用结构

在第 8 章中，你了解到类定义的引用类型始终在堆上创建。在某些情况下，类包含的数据非常少，以至于管理堆的开销变得不成比例。在这种情况下，最好将类型定义为结构。结构是值类型。因为结构存储在栈上，只要结构大小合理，内存管理开销通常会降低。

与类一样，结构可以拥有自己的字段、方法和构造函数（本章后面将讨论一个重要例外）。

## 常见结构类型

你可能没有意识到，但你已经在本书的前面练习中使用过结构了。在 C# 中，原始数值类型 int、long 和 float 分别是结构 System.Int32、System.Int64 和 System.Single 的别名。这些结构拥有字段和方法，你实际上可以在这些类型的变量和常量上调用方法。例如，所有这些结构都提供一个 ToString 方法，可将数值转换为其字符串表示形式。下面的语句在 C# 中都是合法语句：

```
int i = 99;
Console.WriteLine(i.ToString());
Console.WriteLine(55.ToString());
float f = 98.765F;
Console.WriteLine(f.ToString());
Console.WriteLine(98.765F.ToString());
```

你不常看到这种 ToString 方法的用法，因为 Console.WriteLine 方法在需要时会自动调用它。使用这些结构公开的静态方法要常见得多。例如，在前面的章节中，你使用了静态 int.Parse 方法将字符串转换为相应的整数值。你实际做的是调用 Int32 结构的 Parse 方法。

```
string s = "42";
int i = int.Parse(s); // exactly the same as Int32.Parse
```

这些结构还包含一些有用的静态字段。例如，Int32.MaxValue 是 int 可以容纳的最大值，Int32.MinValue 是可以存储在 int 中的最小值。

下表显示了 C# 中的原始类型及其在 Microsoft .NET Framework 中的等效类型。请注意，string 和 object 类型是类（引用类型）而不是结构。

| 关键字 | 等效类型 | 类或结构 |
|---|---|---|
| bool | System.Boolean | 结构 |
| byte | System.Byte | 结构 |
| decimal | System.Decimal | 结构 |
| double | System.Double | 结构 |
| float | System.Single | 结构 |
| int | System.Int32 | 结构 |
| long | System.Int64 | 结构 |
| object | System.Object | 类 |
| sbyte | System.SByte | 结构 |
| short | System.Int16 | 结构 |
| string | System.String | 类 |
| uint | System.UInt32 | 结构 |
| ulong | System.UInt64 | 结构 |
| ushort | System.UInt16 | 结构 |

## 声明结构

若要声明自己的结构类型，请使用 struct 关键字，后跟类型名称，再后跟位于大括号之间的结构体。例如，下面是一个名为 Time 的结构，包含三个名为 hours、minutes 和 seconds 的公共 int 字段：

```
struct Time
{
    public int hours, minutes, seconds;
}
```

与类一样，在大多数情况下，不建议将结构的字段设为公共；无法控制公共字段中保存的值。例如，任何人都可以将 minutes 或 seconds 的值设置为大于 60 的值。更好的做法是将字段设为私有，并为结构提供构造函数和方法来初始化和操作这些字段，如本示例所示：

```
struct Time
{
    public Time(int hh, int mm, int ss)
    {
        hours = hh % 24;
        minutes = mm % 60;
        seconds = ss % 60;
    }

    public int Hours()
    {
        return hours;
    }
    ...
    private int hours, minutes, seconds;
}
```

> 注意 默认情况下，你不能在自己的结构类型上使用许多常用运算符。例如，你不能在自己的结构类型变量上使用相等运算符 (==) 和不等运算符 (!=) 等运算符。但是，你可以为自己的结构类型显式声明和实现运算符。此语法在第 21 章“运算符重载”中介绍。

使用结构来实现以值为主要特征的简单概念。当你复制值类型变量时，会得到两个值的副本。相比之下，当你复制引用类型变量时，会得到指向同一对象的两个引用。总之，对于小型数据值，如果复制值的效率与复制地址一样高或几乎一样高，则使用结构；对于太大而无法高效复制的更复杂数据，则使用类。

## 了解结构和类的区别

结构和类在语法上相似，但存在一些重要区别。让我们来看看其中的一些区别：

- 不能为结构声明默认构造函数（无参数的构造函数）。如果 Time 是类，下面的示例可以编译，但因为 Time 是结构，所以不能：

```
struct Time
{
    public Time() { ... } // compile-time error
    ...
}
```

之所以不能为结构声明自己的默认构造函数，是因为编译器始终会生成一个。在类中，编译器仅在你自己未编写构造函数时才生成默认构造函数。编译器为结构生成的默认构造函数始终将字段设置为 0、false 或 null——与类相同。因此，你应确保由默认构造函数创建的结构值在使用这些默认值时表现合理且合乎逻辑。如果不想使用这些默认值，可以通过提供非默认构造函数将字段初始化为不同值。但是，如果在非默认结构构造函数中未初始化某个字段，编译器不会为你初始化它。这意味着，你必须在所有非默认结构构造函数中显式初始化所有字段，否则会出现编译时错误。例如，如果 Time 是类，下面的示例可以编译并静默地将 seconds 初始化为 0，但因为 Time 是结构，所以编译失败：

```
struct Time
{
    private int hours, minutes, seconds;
    ...
    public Time(int hh, int mm)
    {
        this.hours = hh;
        this.minutes = mm;
    } // compile-time error: seconds not initialized
}
```

- 在类中，可以在声明处初始化实例字段。在结构中，不能。如果 Time 是类，下面的示例可以编译，但因为 Time 是结构，所以会导致编译时错误：

```
struct Time
{
    private int hours = 0; // compile-time error
    private int minutes;
    private int seconds;
    ...
}
```

下表总结了结构和类之间的主要区别。

| 问题 | 结构 | 类 |
| :--- | :--- | :--- |
| 这是值类型还是引用类型？ | 结构是值类型。 | 类是引用类型。 |
| 实例位于栈上还是堆上？ | 结构实例称为值，位于栈上。 | 类实例称为对象，位于堆上。 |
| 可以声明默认构造函数吗？ | 否 | 是 |
| 如果声明了自己的构造函数，编译器是否仍会生成默认构造函数？ | 是 | 否 |
| 如果在自己的构造函数中未初始化某个字段，编译器是否会自动为你初始化它？ | 否 | 是 |
| 是否允许在声明处初始化实例字段？ | 否 | 是 |

关于继承，类和结构之间还有其他区别。这些区别在第 12 章中介绍。

## 声明结构变量

定义结构类型后，可以像使用任何其他类型一样使用它。例如，如果已定义 `Time` 结构，则可以创建类型为 `Time` 的变量、字段和参数，如本示例所示：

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

> 注意 可以使用 ? 修饰符创建结构变量的可空版本。然后可以将 null 值赋给变量：

```
Time? currentTime = null;
```





## 了解结构初始化

本章前面，你已了解如何使用构造函数初始化结构中的字段。如果调用构造函数，前面描述的各种规则保证结构中的所有字段都会被初始化：

```
Time now = new Time();
```

下图描绘了该结构中字段的状态：

![](img/463ad6792591f4a313df4fe3bda5f9d3_213_0.png)

但是，由于结构是值类型，你可以不调用构造函数就创建结构变量，如下例所示：

```
Time now;
```

这一次，变量被创建，但其字段保持未初始化状态。下图描绘了 now 变量中字段的状态。任何尝试访问这些字段中值的操作都会导致编译器错误：

![](img/463ad6792591f4a313df4fe3bda5f9d3_213_1.png)

请注意，在这两种情况下，Time 变量都在堆栈上创建。

如果你编写了自己的结构构造函数，也可以使用它来初始化结构变量。如前面在本章中解释的，结构构造函数必须始终显式初始化其所有字段。例如：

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
```

下例通过调用用户定义的构造函数来初始化 now：

```
Time now = new Time(12, 30);
```

下图显示了此示例的效果：

![](img/463ad6792591f4a313df4fe3bda5f9d3_214_0.png)

是时候将这些知识付诸实践了。在下面的练习中，你将创建并使用一个结构来表示日期。

## 创建和使用结构类型

- 1. 在 StructsAndEnums 项目中，在“代码和文本编辑器”窗口中显示 Date.cs 文件。

- 2. 在 StructsAndEnums 命名空间中添加一个名为 Date 的结构。

此结构应包含三个私有字段：一个名为 year 的 int 类型字段，一个名为 month 的 Month 类型字段（使用你在前一个练习中创建的枚举），以及一个名为 day 的 int 类型字段。Date 结构应完全如下所示：

```
struct Date
{
    private int year;
    private Month month;
    private int day;
}
```

考虑编译器为 Date 生成的默认构造函数。此构造函数将 year 设置为 0，将 month 设置为 0（一月的值），将 day 设置为 0。年份值 0 无效（因为不存在公元0年），日值 0 也无效（因为每个月从第1天开始）。解决此问题的一种方法是通过实现 Date 结构来转换年份和日值，使得当 year 字段持有值 Y 时，该值表示年份 Y + 1900（或者如果你愿意，可以选择不同的世纪），当 day 字段持有值 D 时，该值表示日期 D + 1。默认构造函数随后将把三个字段设置为表示日期 1900年1月1日 的值。

- 3. 向 Date 结构添加一个公共构造函数。此构造函数应接受三个参数：一个名为 cyyy 的 int 用于年份，一个名为 mm 的 Month 用于月份，以及一个名为 dd 的 int 用于日期。使用这三个参数初始化相应的字段。值为 Y 的 year 字段表示年份 Y + 1900，因此你需要将 year 字段初始化为 cyyy – 1900。值为 D 的 day 字段表示日期 D + 1，因此你需要将 day 字段初始化为 dd – 1。

Date 结构现在应如下所示（构造函数以粗体显示）：

```
struct Date
{
    private int year;
    private Month month;
    private int day;

    public Date(int cyyy, Month mm, int dd)
    {
        this.year = cyyy - 1900;
        this.month = mm;
        this.day = dd - 1;
    }
}
```

- 4. 在构造函数之后向 Date 结构添加一个名为 ToString 的公共方法。此方法不接受参数，并返回日期的字符串表示形式。请记住，year 字段的值表示年份 + 1900，day 字段的值表示日期 + 1。

> 注意 ToString 方法与你迄今所见的方法略有不同。每种类型（包括你定义的结构和类）都会自动拥有一个 ToString 方法，无论你是否需要。其默认行为是将变量中的数据转换为该数据的字符串表示形式。有时默认行为有意义；有时则不然。例如，为 Date 类生成的 ToString 方法的默认行为仅生成字符串 "StructsAndEnums.Date"。引用道格拉斯·亚当斯（Douglas Adams）所著《宇宙尽头的餐馆》（The Restaurant at the End of the Universe，Pan Macmillan 1980）中扎福德·比布尔布罗克斯（Zaphod Beeblebrox）的话：“这很奇怪。”但很乏味！你需要定义此方法的新版本，使用 override 关键字覆盖默认行为。覆盖方法在第12章中有更详细的讨论。

ToString 方法应如下所示：

```
public override string ToString()
{
    string data = String.Format("{0} {1} {2}", this.month, this.day + 1, this.year + 1900);
    return data;
}
```

String 类的 Format 方法使你能够格式化数据。其操作方式与 Console.WriteLine 方法类似，只不过它不是将数据显示到控制台，而是将格式化结果作为字符串返回。在此示例中，位置参数被替换为 month 字段的值、表达式 this.day + 1 以及表达式 this.year + 1900 的文本表示形式。ToString 方法将格式化字符串作为其结果返回。

- 5. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。

- 6. 在 DoWork 方法中，注释掉现有的四条语句。向 DoWork 方法添加代码以声明一个名为 defaultDate 的局部变量，并使用默认 Date 构造函数构造的 Date 值对其进行初始化。向 DoWork 添加另一条语句，通过调用 Console.WriteLine 将 defaultDate 变量写入控制台。

注意 Console.WriteLine 方法会自动调用其参数的 ToString 方法，以将参数格式化为字符串。

DoWork 方法现在应如下所示：

```
static void DoWork()
{
    ...
    Date defaultDate = new Date();
    Console.WriteLine(defaultDate);
}
```

- 7. 在“调试”菜单上，单击“启动但不调试”以生成并运行程序。验证控制台是否写入了日期 1900年1月1日。

- 8. 按 Enter 键返回到 Visual Studio 2010 编程环境。

- 9. 在“代码和文本编辑器”窗口中，返回到 DoWork 方法，并添加两条更多语句。在第一条语句中，声明一个名为 weddingAnniversary 的局部变量，并将其初始化为 2010年7月4日。（作为一种极端的讽刺示例，我确实是在独立日结婚的，因此失去了我的独立！）在第二条语句中，将 weddingAnniversary 的值写入控制台。

DoWork 方法现在应如下所示：

```
static void DoWork()
{
    ...
    Date weddingAnniversary = new Date(2010, Month.July, 4);
    Console.WriteLine(weddingAnniversary);
}
```

注意 当你键入 new 关键字时，IntelliSense 会自动检测到 Date 类型有两个可用的构造函数。

- 10. 在“调试”菜单上，单击“启动但不调试”。确认日期 2010年7月4日写入到控制台中先前信息的下方。

- 11. 按 Enter 键关闭程序。

## 复制结构变量

你可以将一个结构变量初始化或赋值给另一个结构变量，但前提是右侧的结构变量已完全初始化（即，其所有字段都填充了有效数据，而不是未定义的值）。下例可以编译，因为 now 已完全初始化。图显示了执行赋值的结果。

```
Time now = new Time(12, 30);
Time copy = now;
```

![](img/463ad6792591f4a313df4fe3bda5f9d3_217_0.png)

下例无法编译，因为 now 未初始化：

```
Time now;
Time copy = now; // compile-time error: now has not been assigned
```

当你复制结构变量时，左侧的每个字段都直接从右侧对应的字段设置。此复制作为快速的单一操作执行，它复制整个结构的内容，并且永远不会抛出异常。将此行为与如果 Time 是类时的等效操作进行比较，在这种情况下，两个变量（now 和 copy）最终都将引用堆上的同一个对象。

> > **注意** C++程序员应注意，此复制行为无法自定义。





在本章的最后一个练习中，你将对比结构体与类的复制行为。

## 对比结构体和类的行为

- 1. 在 StructsAndEnums 项目中，在“代码和文本编辑器”窗口中显示 Date.cs 文件。

- 2. 将以下方法添加到 Date 结构体中。此方法将结构体中的日期推迟一个月。如果推迟月份后，月份字段的值已超过 12 月，则此代码将月份重置为 1 月，并将年份字段的值加 1。

```
public void AdvanceMonth()
{
    this.month++;
    if (this.month == Month.December + 1)
    {
        this.month = Month.January;
        this.year++;
    }
}
```

- 3. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。

- 4. 在 DoWork 方法中，注释掉创建并显示 defaultDate 变量值的前两条语句。

- 5. 将以下以粗体显示的代码添加到 DoWork 方法的末尾。此代码创建名为 weddingAnniversaryCopy 的 weddingAnniversary 变量的副本，并打印出此新变量的值。

```
static void DoWork()
{
    ... weddingAnniversaryCopy = weddingAnniversary;
    Console.WriteLine("Value of copy is {0}", weddingAnniversaryCopy);
}
```

- 6. 将以下语句添加到 DoWork 方法的末尾，以调用 weddingAnniversary 变量的 AdvanceMonth 方法，然后显示 weddingAnniversary 和 weddingAnniversaryCopy 变量的值：

```
static void DoWork()
{
    ... weddingAnniversaryCopy.AdvanceMonth();
    Console.WriteLine("New value of weddingAnniversary is {0}", weddingAnniversary);
    Console.WriteLine("Value of copy is {0}", weddingAnniversaryCopy);
}
```

- 7. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。验证控制台窗口是否显示以下消息：

```
July 4 2010
Value of copy is July 4 2010
New value of weddingAnniversary is July 4 2010
Value of copy is August 4 2010
```

第一条消息显示 weddingAnniversary 变量的初始值（2010 年 7 月 4 日）。第二条消息显示 weddingAnniversaryCopy 变量的值。你可以看到，它包含 weddingAnniversary 变量中保存的日期的副本（2010 年 7 月 4 日）。第三条消息显示在将 weddingAnniversaryCopy 变量的月份更改为 2010 年 8 月 4 日后，weddingAnniversary 变量的值。请注意，它未从其原始值 2010 年 7 月 4 日更改。最后一条消息显示 weddingAnniversaryCopy 变量的值。你可以看到，它已更改为 2010 年 8 月 4 日。

- 8. 按 Enter 键并返回到 Visual Studio 2010。

- 9. 在“代码和文本编辑器”窗口中显示 Date.cs 文件。

- 10. 将 Date 结构体更改为类，如以下代码示例中以粗体显示所示：

```
class Date
{
    ...
}
```

- 11. 在“调试”菜单上，单击“不启动调试”以再次生成并运行应用程序。验证控制台窗口是否显示以下消息：

```
July 4 2010
Value of copy is July 4 2010
New value of weddingAnniversary is August 4 2010
Value of copy is August 4 2010
```

前两条消息和第四条消息与之前相同。但是，第三条消息显示 weddingAnniversary 变量的值已更改为 2010 年 8 月 4 日。请记住，结构体是值类型，当你复制值类型变量时，你会复制变量中的所有数据。但是，类是引用类型，当你复制引用类型变量时，你会复制对原始变量的引用。如果类变量中的数据更改，所有对此变量的引用都会看到更改。

- 12. 按 Enter 键并返回到 Visual Studio 2010。

在本章中，你已了解如何创建和使用枚举和结构体。你了解了结构体和类之间的一些相似点和差异，并了解了如何定义构造函数以初始化结构体中的字段。你还了解了如何通过重写 ToString 方法将结构体表示为字符串。

- 如果你想继续学习下一章
  - 保持 Visual Studio 2010 运行，并转到第 10 章。
- 如果你想现在退出 Visual Studio 2010
  - 在“文件”菜单上，单击“退出”。如果你看到保存对话框，请单击“是”并保存项目。

## 第 9 章快速参考

| 要 | 执行此操作 |
|---|---|
| 声明枚举 | 写关键字 `enum`，后跟类型名称，后跟包含逗号分隔的枚举字面量名称列表的一对大括号。例如：<br>`enum Season { Spring, Summer, Fall, Winter }` |
| 声明枚举变量 | 写枚举名称，后跟变量名，后跟分号。例如：<br>`Season currentSeason;` |
| 将枚举变量赋值 | 写枚举字面量名称与其所属枚举名称的组合。例如：<br>`currentSeason = Spring; // 错误`<br>`currentSeason = Season.Spring; // 正确` |
| 声明结构体类型 | 写关键字 `struct`，后跟结构体类型名称，后跟结构体主体（构造函数、方法和字段）。例如：<br>`struct Time`<br>{<br>    public Time(int hh, int mm, int ss)<br>    { ... }<br>    ...<br>    private int hours, minutes, seconds;<br>} |
| 声明结构体变量 | 写结构体类型名称，后跟变量名，后跟分号。例如：<br>`Time now;` |
| 将结构体变量初始化为值 | 将变量初始化为通过调用结构体构造函数创建的结构体值。例如：<br>`Time lunch = new Time(12, 30, 0);` |

## 第 10 章

### 使用数组和集合

完成本章后，你将能够：

- 声明、初始化和使用数组变量。
- 声明、初始化和使用各种集合类型的变量。

你已经了解了如何创建和使用多种不同类型的变量。但是，你迄今所见的所有变量示例都有一个共同点——它们保存关于单个项目的信息（int、float、Circle、Date 等等）。如果你需要操作一组项目，会发生什么？一种解决方案是为集合中的每个项目创建一个变量，但这会引发进一步的问题：你需要多少个变量？应该如何命名它们？如果你需要对集合中的每个项目执行相同的操作（例如，对一组整数中的每个变量加 1），你如何避免非常重复的代码？这种解决方案假设你在编写程序时就知道需要多少个项目，但这种情况有多常见？例如，如果你正在编写一个从数据库读取和处理记录的应用程序，数据库中有多少条记录，以及这种情况变化的可能性有多大？

数组和集合提供了解决这些问题所提出的问题的机制。

### 什么是数组？

数组是元素的无序序列。数组中的所有元素都具有相同的类型（与结构体或类中的字段不同，后者可以具有不同类型）。数组的元素存储在连续的内存块中，并通过整数索引访问（与结构体或类中的字段不同，后者按名称访问）。

### 声明数组变量

你可以通过指定元素类型的名称，后跟一对方括号，后跟变量名来声明数组变量。方括号表示该变量是数组。例如，要声明名为 pins 的 int 变量数组，你写

```
int[] pins; // Personal Identification Numbers
```

Microsoft Visual Basic 程序员应注意，你使用方括号而不是括号。C 和 C++ 程序员应注意，数组的大小不是



声明。Java程序员应注意，必须将方括号放在*变量名之前*。

> **注意** 作为数组元素，你并不局限于基本类型。你还可以创建结构、枚举和类的数组。例如，你可以像这样创建一个 `Time` 结构的数组：
> `Time[] times;`

> **提示** 为数组变量使用复数名称通常很有用，例如 *places*（其中每个元素是一个 *Place*）、*people*（其中每个元素是一个 *Person*）或 *times*（其中每个元素是一个 *Time*）。

## 创建数组实例

数组是引用类型，无论其元素的类型如何。这意味着数组变量 *引用* 堆上存放数组元素的连续内存块，就像类变量引用堆上的对象一样，并且这个连续内存块不会像结构那样直接在栈上存放其数组元素。（要回顾值和引用以及栈和堆之间的区别，请参见第8章，“理解值和引用”。）请记住，当你声明类变量时，直到使用 *new* 创建实例之前，不会为对象分配内存。数组遵循相同的规则——当你声明数组变量时，不会声明其大小。只有在实际创建数组实例时，才指定数组的大小。

要创建数组实例，请使用 *new* 关键字，后跟元素类型，再后跟方括号中你要创建的数组的大小。创建数组还会使用现在熟悉的默认值（0、*null* 或 *false*，具体取决于类型是数值、引用还是布尔值）来初始化其元素。例如，要为先前声明的 *pins* 变量创建并初始化一个包含四个整数的新数组，请编写以下内容：

```
pins = new int[4];
```

下图说明了此语句的效果：

![](img/463ad6792591f4a313df4fe3bda5f9d3_222_0.png)

数组实例的大小不必是常量；它可以在运行时计算，如以下示例所示：

```csharp
int size = int.Parse(Console.ReadLine());
int[] pins = new int[size];
```

你可以创建大小为0的数组。这听起来可能很奇怪，但在数组大小动态确定且可能为0的情况下很有用。大小为0的数组不是null数组。

## 初始化数组变量

创建数组实例时，数组实例的所有元素都会根据其类型初始化为默认值。如果你愿意，可以修改此行为，并将数组元素初始化为特定值。你可以通过在一对花括号之间提供逗号分隔的值列表来实现这一点。例如，要将 pins 初始化为包含四个 int 变量的数组，其值分别为 9、3、7 和 2，请编写以下内容：

```csharp
int[] pins = new int[4] { 9, 3, 7, 2 };
```

花括号之间的值不必是常量。它们可以是运行时计算的值，如以下示例所示：

```csharp
Random r = new Random();
int[] pins = new int[4] { r.Next() % 10, r.Next() % 10,
r.Next() % 10, r.Next() % 10 };
```

注意 System.Random 类是一个伪随机数生成器。Next 方法默认返回 0 到 Int32.MaxValue 范围内的非负随机整数。Next 方法被重载，其他版本允许你指定范围的最小值和最大值。Random 类的默认构造函数使用基于时间的种子值为随机数生成器播种，这减少了该类重复随机数序列的可能性。构造函数的重载版本允许你提供自己的种子值。这样，你可以为测试目的生成可重复的随机数序列。

花括号之间的值的数量必须与所创建的数组实例的大小完全匹配：

```csharp
int[] pins = new int[3] { 9, 3, 7, 2 }; // compile-time error
int[] pins = new int[4] { 9, 3, 7 }; // compile-time error
int[] pins = new int[4] { 9, 3, 7, 2 }; // OK
```

初始化数组变量时，你实际上可以省略 new 表达式和数组的大小。编译器会根据初始值的数量计算大小，并生成代码来创建数组。例如：

```
int[] pins = { 9, 3, 7, 2 };
```

如果创建结构数组，可以通过调用结构构造函数来初始化数组中的每个结构，如以下示例所示：

```
Time[] schedule = { new Time(12,30), new Time(5,30) };
```

## 创建隐式类型数组

声明数组时，元素类型必须与你尝试存储在数组中的元素类型匹配。例如，如果你将 pins 声明为 int 数组，如前面的示例所示，则不能在该数组中存储 double、string、struct 或任何不是 int 的内容。如果在声明数组时指定初始值列表，可以让 C# 编译器为你推断数组中元素的实际类型，如下所示：

```
var names = new[]{"John", "Diana", "James", "Francesca"};
```

在此示例中，C# 编译器确定 names 变量是一个字符串数组。值得指出此声明中的几个语法特点。首先，你从类型中省略了方括号；此示例中的 names 变量仅声明为 var，而不是 var[]。其次，你必须在初始值列表之前指定 new 运算符和方括号。

如果使用此语法，必须确保所有初始值都具有相同的类型。下一个示例会导致编译时错误“未找到隐式类型数组的最佳类型”：

```
var bad = new[]{"John", "Diana", 99, 100};
```

但是，在某些情况下，如果这样做合理，编译器会将元素转换为不同的类型。在以下代码中，numbers 数组是 double 数组，因为常量 3.5 和 99.999 都是 double，C# 编译器可以将整数值 1 和 2 转换为 double 值：

```
var numbers = new[]{1, 2, 3.5, 99.999};
```

通常，最好避免混合类型并指望编译器为你转换它们。

隐式类型数组在使用匿名类型时最有用，匿名类型在第7章“创建和管理类和对象”中有所描述。以下代码

```csharp
var names = new[] { new { Name = "John", Age = 44 },
    new { Name = "Diana", Age = 45 },
    new { Name = "James", Age = 17 },
    new { Name = "Francesca", Age = 15 } };
```

匿名类型中的字段必须对数组的每个元素相同。

## 访问单个数组元素

要访问单个数组元素，必须提供指示所需元素的索引。例如，可以使用以下代码将 pins 数组中索引为2的元素的内容读入 int 变量：

```
int myPin;
myPin = pins[2];
```

同样，可以通过向索引元素赋值来更改数组的内容：

```
myPin = 1645;
pins[2] = myPin;
```

数组索引从0开始。数组的第一个元素位于索引0而不是索引1。索引值1访问第二个元素。

所有数组元素访问都会进行边界检查。如果指定的索引小于0或大于等于数组长度，编译器会抛出 IndexOutOfRangeException，如以下示例所示：

```
try
{
    int[] pins = { 9, 3, 7, 2 };
    Console.WriteLine(pins[4]); // error, the 4th and last element is at index 3
}
catch (IndexOutOfRangeException ex)
{
    ...
}
```

## 遍历数组

所有数组都是 Microsoft .NET Framework 中 System.Array 类的实例，该类定义了许多有用的属性和方法。例如，可以查询 Length 属性以发现数组包含多少个元素，并遍历所有



使用 `for` 语句遍历数组的元素。以下示例代码将 `pins` 数组的元素值写入控制台：

```
int[] pins = { 9, 3, 7, 2 };
for (int index = 0; index < pins.Length; index++)
{
    int pin = pins[index];
    Console.WriteLine(pin);
}
```

> 注意 Length 是属性而非方法，因此调用它时不需要括号。你将在第 15 章“实现属性以访问字段”中了解属性。

新程序员常常会忘记数组从元素 0 开始，且最后一个元素的编号是 Length - 1。C# 提供了 foreach 语句，使你可以遍历数组的元素而无需担心这些问题。例如，以下是将前面的 for 语句改写为等效 foreach 语句的示例：

```
int[] pins = { 9, 3, 7, 2 };
foreach (int pin in pins)
{
    Console.WriteLine(pin);
}
```

foreach 语句声明一个迭代变量（本示例中为 int pin），该变量会自动获取数组中每个元素的值。该变量的类型必须与数组中元素的类型匹配。foreach 语句是遍历数组的首选方式；它能直接表达代码意图，并且所有 for 循环的样板代码都不再需要。不过，在少数情况下，你会发现必须改用 for 语句：

- foreach 语句始终遍历整个数组。如果只想遍历数组的已知部分（例如，前半部分）或跳过某些元素（例如，每第三个元素），使用 for 语句更简单。
- foreach 语句始终从索引 0 遍历到索引 Length - 1。如果想逆序遍历或按其他序列遍历，使用 for 语句更简单。
- 如果循环体需要知道元素的索引而不仅仅是元素的值，则必须使用 for 语句。
- 如果需要修改数组的元素，则必须使用 for 语句。这是因为 foreach 语句的迭代变量是数组中每个元素的只读副本。

你可以将迭代变量声明为 var，并让 C# 编译器根据数组中元素的类型推断变量的类型。如果你实际上不知道数组中元素的类型（例如，数组包含匿名对象时），这尤其有用。以下示例演示了如何遍历前面显示的家庭成员数组：

```
var names = new[] { new { Name = "John", Age = 44 },
    new { Name = "Diana", Age = 45 },
    new { Name = "James", Age = 17 },
    new { Name = "Francesca", Age = 15 } };
foreach (var familyMember in names)
{
    Console.WriteLine("Name: {0}, Age: {1}", familyMember.Name, familyMember.Age);
}
```

## 复制数组

数组是引用类型（请记住，数组是 System.Array 类的一个实例）。数组变量包含对数组实例的引用。这意味着当你复制数组变量时，实际上会得到两个指向同一数组实例的引用——例如：

```
int[] pins = { 9, 3, 7, 2 };
int[] alias = pins; // alias and pins refer to the same array instance
```

在此示例中，如果修改 pins[1] 的值，则通过读取 alias[1] 也能看到该更改。

如果要复制数组变量所引用的数组实例（堆上的数据），需要执行两步操作。首先，需要创建一个与要复制的数组具有相同类型和相同长度的新数组实例，然后将原始数组的数据逐个元素复制到新数组中，如以下示例所示：

```
int[] pins = { 9, 3, 7, 2 };
int[] copy = new int[pins.Length];
for (int i = 0; i < copy.Length; i++)
{
    copy[i] = pins[i];
}
```

请注意，此代码使用原始数组的 Length 属性来指定新数组的大小。

复制数组实际上是许多应用程序的常见需求，以至于 System.Array 类提供了一些有用的方法，你可以使用这些方法来复制数组，而无需编写自己的代码。例如，CopyTo 方法在给定起始索引的情况下，将一个数组的内容复制到另一个数组中：

```
int[] pins = { 9, 3, 7, 2 };
int[] copy = new int[pins.Length];
pins.CopyTo(copy, 0);
```

复制值的另一种方法是使用名为 Copy 的 System.Array 静态方法。与 CopyTo 类似，在调用 Copy 之前必须初始化目标数组：

```csharp
int[] pins = { 9, 3, 7, 2 };
int[] copy = new int[pins.Length];
Array.Copy(pins, copy, copy.Length);
```

另一种选择是使用名为 Clone 的 System.Array 实例方法。你可以调用此方法一次性创建整个数组并将其复制：

```csharp
int[] pins = { 9, 3, 7, 2 };
int[] copy = (int[])pins.Clone();
```

> 注意 Clone 方法实际上返回一个对象，这就是为什么在使用它时必须将其强制转换为适当类型的数组。此外，前面展示的所有四种复制方式都会创建数组的浅表副本——如果被复制数组中的元素包含引用，则编写的 for 循环和前三种方法都只是复制引用，而不是复制被引用的对象。复制后，两个数组都引用同一组对象。如果需要为这样的数组创建深表副本，则必须在 for 循环中使用适当的代码。

## 使用多维数组

迄今所示的数组都只包含一个维度，你可以将它们视为简单的值列表。你可以创建具有多个维度的数组。例如，要创建二维数组，需要指定一个需要两个整数索引的数组。以下代码创建一个名为 items 的包含 24 个整数的二维数组。如果有助于理解，你可以将二维数组可视化为一个表格，其中第一个维度指定行数，第二个维度指定列数。

```csharp
int[,] items = new int[4, 6];
```

要访问数组中的元素，需要提供两个索引值来指定持有该元素的“单元格”。（单元格是行和列的交点。）以下代码展示了使用 items 数组的一些示例：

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

此时，有必要就创建超过三个维度的数组发出一句警告。具体来说，数组可能非常耗内存。cube 数组包含 125 个元素（5 * 5 * 5）。一个每个维度大小为 5 的四维数组包含 625 个元素。通常，在使用多维数组时，你应始终准备好捕获和处理 OutOfMemoryException 异常。

## 使用数组玩纸牌

在以下练习中，你将使用数组实现一个应用程序，作为纸牌游戏的一部分来发放纸牌。该应用程序显示一个 Windows Presentation Foundation (WPF) 窗体，其中包含从一副标准（52 张）纸牌中随机发出的四手牌。你将完成为每手牌发牌的代码。

- 使用数组实现纸牌游戏

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。

- 2. 打开 Cards 项目，位于你的文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter 10\Cards Using Arrays 文件夹中。

- 3. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。

将出现一个 WPF 窗体，标题为“Card Game”，包含四个文本框（分别标记为 North、South、East 和 West）以及一个标题为“Deal”的按钮。

- 4. 单击 Deal。

将出现一个消息框，文本为 "DealCardFromPack - TBD"。你尚未实现发牌的代码。

- 5. 单击 OK，然后关闭 Card Game 窗口以返回到 Visual Studio 2010。

- 6. 在“代码和文本编辑器”窗口中，显示 Value.cs 文件。

此文件包含一个名为 Value 的枚举，表示卡片可以具有的不同值，按升序排列：

```
enum Value { Two, Three, Four, Five, Six, Seven, Eight, Nine, Ten, Jack, Queen, King, Ace }
```

- 7. 在“代码和文本编辑器”窗口中显示 Suit.cs 文件。

此文件包含一个名为 Suit 的枚举，表示一副标准纸牌中的花色：

```
enum Suit { Clubs, Diamonds, Hearts, Spades }
```

- 8. 在“代码和文本编辑器”窗口中显示 PlayingCard.cs 文件。

此文件包含 PlayingCard 类。该类模拟一张单独的纸牌。





```csharp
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
        string result = string.Format("{0} of {1}", this.value, this.suit);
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

此类包含两个只读字段，分别表示卡片的值和花色。构造函数用于初始化这些字段。

> **注意** 只读字段用于建模初始化后不应更改的数据。你可以在声明时使用初始化器，或在构造函数中为只读字段赋值，但之后便无法再更改它。

该类包含一对名为 CardValue 和 CardSuit 的方法，用于返回此信息，并且它重写了 ToString 方法以返回卡片的字符串表示。

> **注意** CardValue 和 CardSuit 方法实际上最好实现为属性。你将在第 15 章“实现属性以访问字段”中学习如何执行此操作。

- 9. 在“代码和文本编辑器”窗口中打开 Pack.cs 文件。

此文件包含 Pack 类，用于建模一副扑克牌。在 Pack 类的顶部有两个名为 NumSuits 和 CardsPerSuit 的 public const int 字段。这两个字段分别指定一副牌中的花色数量和每种花色中的卡片数量。私有 cardPack 变量是 PlayingCard 对象的二维数组。（你将使用第一个维度来指定花色，使用第二个维度来指定该花色中卡片的值。）randomCardSelector 变量是一个 Random 对象。Random 类是一个随机数生成器，你将使用 randomCardSelector 在将卡片发给每手牌之前对其进行洗牌。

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

- 10. 找到 Pack 类的默认构造函数。目前，此构造函数除一个待办注释外为空。删除该注释，并添加以粗体显示的语句，以正确数量的元素实例化 cardPack 数组：

```
public Pack()
{
    this.cardPack = new PlayingCard[NumSuits, CardsPerSuit];
}
```

- 11. 将以下以粗体显示的代码添加到 Pack 构造函数中。外部 for 循环遍历 Suit 枚举中的值列表，内部循环遍历每种花色中每张卡片可以具有的值。内部循环创建一个具有指定花色和值的新 PlayingCard 对象，并将其添加到 cardPack 数组的相应元素中。

```
for (Suit suit = Suit.Clubs; suit <= Suit.Spades; suit++)
{
    for (Value value = Value.Two; value <= Value.Ace; value++)
    {
        this.cardPack[(int)suit, (int)value] = new PlayingCard(suit, value);
    }
}
```

> 注意 必须使用整数类型之一作为数组的索引。suit 和 value 变量是枚举变量。但是，枚举基于整数类型，因此如代码所示，将它们强制转换为 int 是安全的。

- 12. 在 Pack 类中查找 DealCardFromPack 方法。此方法的目的是从牌组中随机选取一张卡片，返回它，然后从牌组中删除该卡片以防止其被再次选中。

此方法中的第一个任务是随机选取一种花色。从此方法中删除注释和抛出 NotImplementedException 异常的语句，并用以下以粗体显示的语句替换它：

```
public PlayingCard DealCardFromPack()
{
    Suit suit = (Suit)randomCardSelector.Next(NumSuits);
}
```

此语句使用 randomCardSelector 随机数生成器对象的 Next 方法来返回与花色对应的随机数。Next 方法的参数指定要使用的范围的独占上限；所选值介于 0 和该值减一之间。请注意，返回的值是 int，因此在将其赋给 Suit 变量之前必须先进行强制转换。

所选花色的牌组中可能不再有卡片。你需要处理这种情况，并在必要时选取另一种花色。

- 13. 查找 IsSuitEmpty 方法。此方法的目的是接受一个 Suit 参数，并返回一个布尔值，指示牌组中是否还有此花色的卡片。从此方法中删除注释和抛出 NotImplementedException 异常的语句，并添加以下以粗体显示的代码：

```
private bool IsSuitEmpty(Suit suit)
{
    bool result = true;

    for (Value value = Value.Two; value <= Value.Ace; value++)
    {
        if (IsCardAlreadyDealt(suit, value))
        {
            result = false;
            break;
        }
    }

    return result;
}
```

此代码遍历可能的卡片值，并通过使用 IsCardAlreadyDealt 方法（你将在下一步中完成该方法）来确定 cardPack 数组中是否还有具有指定花色和值的卡片。如果循环找到一张卡片，则 result 变量的值设置为 false，break 语句导致循环终止。如果循环在未找到卡片的情况下完成，则 result 变量保持其初始值 true。result 变量的值作为方法的返回值传回。

- 14. 查找 IsCardAlreadyDealt 方法。此方法的目的是确定具有指定花色和值的卡片是否已经被发出并从牌组中移除。你将在后面看到，当 DealFromPack 方法发出一张卡片时，它会将其从 cardPack 数组中移除并将相应元素设置为 null。用以下以粗体显示的代码替换此方法中的注释和抛出 NotImplementedException 异常的语句：

```
private bool IsCardAlreadyDealt(Suit suit, Value value)
{
    return (this.cardPack[(int)suit, (int)value] == null);
}
```

如果 cardPack 数组中与花色和值对应的元素为 null，则此语句返回 true；否则返回 false。

- 15. 返回到 DealCardFromPack 方法。在随机选取花色的代码之后，添加以下 while 循环。此循环调用 IsSuitEmpty 方法来确定牌组中是否还有指定花色的卡片。如果没有，它会随机选取另一种花色（可能实际上会再次选取相同的花色）并再次检查。循环重复此过程，直到找到至少还剩一张卡片的花色。

```
public PlayingCard DealCardFromPack()
{
    Suit suit = (Suit)randomCardSelector.Next(NumSuits);
    while (this.IsSuitEmpty(suit))
    {
        suit = (Suit)randomCardSelector.Next(NumSuits);
    }
}
```

- 16. 你现在已经随机选取了至少还剩一张卡片的花色。下一个任务是在此花色中随机选取一张卡片。你可以使用随机数生成器来选取卡片值，但与之前一样，无法保证所选值的卡片尚未被发出。不过，你可以使用与之前相同的惯用法；调用 IsCardAlreadyDealt 方法来确定卡片是否已被发出，如果是，则随机选取另一张卡片并重试，重复此过程直到找到一张卡片。将以下语句添加到 DealCardFromPack 方法中以执行此操作：

```
public PlayingCard DealCardFromPack()
{
    ...
    Value value = (Value)randomCardSelector.Next(CardsPerSuit);
    while (this.IsCardAlreadyDealt(suit, value))
    {
        value = (Value)randomCardSelector.Next(CardsPerSuit);
    }
}
```

- 17. 你现在已经选取了一张之前未被发出的随机扑克牌。添加以下代码以返回此卡片，并将 cardPack 数组中的相应元素设置为 null：

```
public PlayingCard DealCardFromPack()
{
    ...
    PlayingCard card = this.cardPack[(int)suit, (int)value];
    this.cardPack[(int)suit, (int)value] = null;
    return card;
}
```

- 18. 下一步是将选定的扑克牌添加到一手牌中。打开 Hand.cs 文件，并在“代码和文本编辑器”窗口中显示它。此文件包含 Hand 类，用于实现一手牌（即发给一名玩家的所有卡片）。

此文件包含一个名为 HandSize 的 public const int 字段，其值设置为一手牌的大小（13）。它还包含一个 PlayingCard 对象数组，该数组使用 HandSize 常量进行初始化。playingCardCount 字段由你的代码用于跟踪在填充过程中当前手牌中包含多少张卡片。

```
class Hand
{
    public const int HandSize = 13;
    private PlayingCard[] cards = new PlayingCard[HandSize];
    private int playingCardCount = 0;
    ...
}
```

ToString 方法生成手牌中卡片的字符串表示。它使用 foreach 循环遍历 cards 数组中的项，并对找到的每个 PlayingCard 对象调用 ToString 方法。这些字符串之间用换行符（"\n" 字符）连接在一起，以供格式化使用。

```
public override string ToString()
{
    string result = "";
    foreach (PlayingCard card in this.cards)
        result += card.ToString() + "\n";

    return result;
}
```





19. 在 Hand 类中找到 AddCardToHand 方法。此方法的目的是将参数中指定的扑克牌添加到手牌中。将以粗体显示的语句添加到此方法中：

```
public void AddCardToHand(PlayingCard cardDealt)
{
    if (this.playingCardCount >= HandSize)
        throw new ArgumentException("Too many cards");
    this.cards[this.playingCardCount] = cardDealt;
    this.playingCardCount++;
}
```

此代码首先检查手牌是否已满，如果已满则抛出 ArgumentException 异常。否则，将扑克牌添加到 playingCardCount 变量指定的索引处的 cards 数组中，然后递增该变量。

20. 在解决方案资源管理器中，展开 Game.xml 节点，然后在代码和文本编辑器窗口中打开 Game.xaml.cs 文件。这是 Card Game 窗口的代码。找到 dealClick 方法。当用户单击 Deal 按钮时，此方法将运行。代码如下：

```
private void dealClick(object sender, RoutedEventArgs e)
{
    try
    {
        Pack pack = new Pack();
        for (int handNum = 0; handNum < NumHands; handNum++)
        {
            hands[handNum] = new Hand();
            for (int numCards = 0; numCards < Hand.HandSize; numCards++)
            {
                PlayingCard cardDealt = pack.DealCardFromPack();
                hands[handNum].AddCardToHand(cardDealt);
            }
        }
        north.Text = hands[0].ToString();
        south.Text = hands[1].ToString();
        east.Text = hands[2].ToString();
        west.Text = hands[3].ToString();
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message, "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

try 块中的第一条语句创建一副新牌。外部 for 循环从这一副牌中创建四个手牌，并将它们存储在名为 hands 的数组中。内部 for 循环使用 DealCardFromPack 方法从牌组中随机检索一张扑克牌，并使用 AddCardToHand 方法将此扑克牌添加到一个手牌中。

当所有扑克牌都发完后，每个手牌都会在窗体上的文本框中显示。这些文本框分别名为 north、south、east 和 west。代码使用每个手牌的 ToString 方法来格式化输出。

如果在任何点发生异常，catch 处理程序将显示一个带有异常错误消息的消息框。

- 21. 在调试菜单上，单击“启动但不调试”。当 Card Game 窗口出现时，单击 Deal。牌组中的扑克牌应该随机发给每个手牌，并且每个手牌中的扑克牌应该如下图所示显示在窗体上：

![](img/463ad6792591f4a313df4fe3bda5f9d3_236_0.png)

- 22. 再次单击 Deal。将发出一组新的手牌，并且每个手牌中的扑克牌会发生变化。

- 23. 关闭 Card Game 窗口并返回到 Visual Studio。

## 集合类是什么？

数组很有用，但它们有局限性——最明显的一点是，你必须使用整数索引来访问数组中的元素。幸运的是，数组只是收集同类型元素的一种方式。Microsoft .NET Framework 提供了几个类，也以其他专门的方式收集元素。这些就是集合类，它们位于 System.Collections 命名空间及其子命名空间中。

除了索引问题之外，数组和集合之间还有一个根本区别。数组可以存储值类型。基本集合类以 object 类型接受、存储和返回其元素——也就是说，集合类的元素类型是 object。为了理解这意味着什么，将 int 变量数组（int 是值类型）与 object 数组（object 是引用类型）进行对比很有帮助。因为 int 是值类型，int 变量数组直接存储其 int 值，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_237_0.png)

现在考虑当数组是 object 数组时的效果。你仍然可以向此数组添加整数值。（事实上，你可以向其中添加任何类型的值。）当添加整数值时，它会自动装箱，数组元素（一个 object 引用）指向装箱后的整数值副本。同样，当从 object 数组中移除一个值时，必须使用强制转换将其拆箱。（关于装箱的复习，请参阅第 8 章。）下图显示了一个填充了整数值的 object 数组：

![](img/463ad6792591f4a313df4fe3bda5f9d3_237_1.png)

以下各部分将对四个最有用的集合类进行非常简要的概述。有关每个类的更多详细信息，请参阅 Microsoft .NET Framework 类库文档。

> **注意** 还有其他集合类，它们不总是使用 object 作为元素类型，并且可以存储值类型和引用，但在学习它们之前，你需要对 C# 多了解一些。你将在第 18 章“泛型简介”中遇到这些集合类。

## ArrayList 集合类

ArrayList 是一个用于在数组中移动元素的有用类。在某些情况下，普通数组可能过于限制：

- 如果要调整数组大小，必须创建一个新数组，复制元素（如果新数组较小，则省略一些），然后更新对原始数组的所有引用，使其指向新数组。
- 如果要从数组中移除一个元素，必须将所有后续元素向前移动一位。即使这样做也不完全有效，因为你最终会得到最后一个元素的两个副本。
- 如果要向数组中插入一个元素，必须将元素向后移动一位以腾出空位。但是，你会丢失数组的最后一个元素！

ArrayList 集合类提供了以下功能来帮助克服这些限制：

- 可以使用 ArrayList 的 Remove 方法从 ArrayList 中移除一个元素。ArrayList 会自动重新排序其元素。
- 可以使用 ArrayList 的 Add 方法将一个元素添加到 ArrayList 的末尾。你提供要添加的元素。如果有必要，ArrayList 会自动调整自身大小。
- 可以使用 ArrayList 的 Insert 方法将一个元素插入到 ArrayList 的中间。同样，如果有必要，ArrayList 会自动调整自身大小。
- 可以使用普通的数组表示法（带有方括号和元素索引）来引用 ArrayList 对象中的现有元素。

> **注意** 与数组一样，如果使用 foreach 遍历 ArrayList，则不能使用迭代变量来修改 ArrayList 的内容。此外，不能在遍历 ArrayList 的 foreach 循环中调用 Remove、Add 或 Insert 方法。

下面的示例展示了如何创建、操作和遍历 ArrayList 的内容：

```
using System;
using System.Collections;
...
ArrayList numbers = new ArrayList();
// fill the ArrayList
foreach (int number in new int[]{10, 9, 8, 7, 6, 5, 4, 3, 2, 1})
    numbers.Add(number);
...
// insert an element in the penultimate position in the list, and move the last item up
// (the first parameter is the position;
// the second parameter is the value being inserted)
numbers.Insert(numbers.Count - 1, 99);
// remove first element whose value is 7 (the 4th element, index 3)
numbers.Remove(7);
// remove the element that's now the 7th element, index 6 (10)
numbers.RemoveAt(6);
...
// iterate remaining 10 elements using a for statement
for (int i = 0; i < numbers.Count; i++)
{
    int number = (int)numbers[i]; // notice the cast, which unboxes the value
    Console.WriteLine(number);
}
...
// iterate remaining 10 using a foreach statement
foreach (int number in numbers) // no cast needed
{
    Console.WriteLine(number);
}
```

此代码的输出如下所示：

```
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

> **注意** 确定 `ArrayList` 元素数量的方式与查询数组中的项目数量不同。使用 `ArrayList` 时，检查 `Count` 属性；使用数组时，检查 `Length` 属性。





## 队列集合类

Queue类实现先进先出（FIFO）机制。元素在队尾插入队列（入队操作），并在队头从队列中移除（出队操作）。

下面是队列及其操作的示例：

```
using System;
using System.Collections;

// Queue numbers = new Queue();

// ... fill the queue
foreach (int number in new int[]{9, 3, 7, 2})
{
    numbers.Enqueue(number);
    Console.WriteLine(number + " has joined the queue");
}

// ... iterate through the queue
foreach (int number in numbers)
{
    Console.WriteLine(number);
}

// ... empty the queue
while (numbers.Count > 0)
{
    int number = (int)numbers.Dequeue(); // cast required to unbox the value
    Console.WriteLine(number + " has left the queue");
}
}
```

此代码的输出如下：

9 已加入队列
3 已加入队列
7 已加入队列
2 已加入队列
9
3
7
2
9 已离开队列
3 已离开队列
7 已离开队列
2 已离开队列

## 栈集合类

Stack类实现后进先出（LIFO）机制。元素在栈顶加入栈（压栈操作）并在栈顶离开栈（弹出操作）。为了可视化这一点，想象一堆盘子：新盘子添加到顶部，盘子从顶部移除，因此最后放在栈上的盘子是第一个被移除的。（底部的盘子很少使用，并且在你能把任何食物放在上面之前，不可避免地需要先清洗它，因为它会被覆盖污垢）下面是一个示例：

```
using System;
using System.Collections;
...
Stack numbers = new Stack();
...
// fill the stack
// foreach (int number in new int[4]{9, 3, 7, 2})
{
    numbers.Push(number);
    Console.WriteLine(number + " has been pushed on the stack");
}

// iterate through the stack
foreach (int number in numbers)
{
    Console.WriteLine(number);
}
...
// empty the stack
while (numbers.Count > 0)
{
    int number = (int)numbers.Pop();
    Console.WriteLine(number + " has been popped off the stack");
}
```

此程序的输出如下：

```
9 has been pushed on the stack
3 has been pushed on the stack
7 has been pushed on the stack
2 has been pushed on the stack
2
7
3
9
2 has been popped off the stack
9 has been popped off the stack
7 has been popped off the stack
3 has been popped off the stack
9 has been popped off the stack
```

## 哈希表集合类

数组和ArrayList类型提供了一种将整数索引映射到元素的方法。你在方括号内提供一个整数索引（例如，[4]），然后获取索引4处的元素（这实际上是第五个元素）。但是，有时你可能希望提供一种映射，其中你要从中映射的类型不是int，而是其他类型，例如string、double或Time。在其他语言中，这通常被称为关联数组。Hashtable类通过在内部维护两个对象数组来提供此功能，一个用于你要从中映射的键，另一个用于你要映射到的值。当你将键/值对插入Hashtable时，它会自动跟踪哪个键属于哪个值，并使你能够快速轻松地检索与指定键关联的值。Hashtable类的设计有一些重要后果：

- 哈希表不能包含重复键。如果你调用Add方法来添加已经存在于键数组中的键，你会得到一个异常。但是，你可以使用方括号表示法来添加键/值对（如下一个示例所示），而不会有异常的危险，即使键已经添加过。你可以使用ContainsKey方法来测试哈希表是否已经包含特定键。
- 在内部，哈希表是一种稀疏数据结构，在有足够内存可用时效果最好。随着你插入更多元素，哈希表在内存中的大小可能会相当快地增长。
- 当你使用foreach语句遍历哈希表时，你会得到一个DictionaryEntry。DictionaryEntry类通过Key属性和Value属性提供对两个数组中键和值元素的访问。

下面是一个示例，它将我家庭成员的年龄与他们的姓名关联起来，然后打印信息：

```
using System;
using System.Collections;
...
Hashtable ages = new Hashtable();
...
// fill the Hashtable
ages["John"] = 44;
ages["Diana"] = 45;
ages["James"] = 17;
ages["Francesca"] = 15;
...
// iterate using a foreach statement
// the iterator generates a DictionaryEntry object containing a key/value pair
foreach (DictionaryEntry element in ages)
{
    string name = (string)element.Key;
    int age = (int)element.Value;
    Console.WriteLine("Names: {0}, Age: {1}", name, age);
}
```

此程序的输出如下：

姓名：Diana，年龄：45
姓名：James，年龄：17
姓名：Francesca，年龄：15
姓名：John，年龄：44

## 排序列表集合类

SortedList类与Hashtable类非常相似，因为它使你能够将键与值关联起来。主要区别在于键数组始终是排序的。（毕竟，它被称为SortedList。）

当你将键/值对插入SortedList时，键会被插入到键数组中的正确索引处，以保持键数组排序。然后，值会被插入到值数组中的相同索引处。SortedList类会自动确保键和值保持同步，即使在添加和删除元素时也是如此。这意味着你可以按任何顺序将键/值对插入SortedList；它们始终根据键的值进行排序。

与Hashtable类类似，SortedList不能包含重复键。当你使用foreach语句遍历SortedList时，你会得到一个DictionaryEntry。但是，返回的DictionaryEntry对象将按Key属性排序。

下面是同一个示例，它将我家庭成员的年龄与他们的姓名关联起来，然后打印信息，但此版本已调整为使用SortedList而不是Hashtable：

```
using System;
using System.Collections;

...
SortedList ages = new SortedList();
...
// fill the SortedList
ages["John"] = 44;
ages["Diana"] = 45;
ages["James"] = 17;
ages["Francesca"] = 15;
...
// iterate using a foreach statement
// the iterator generates a DictionaryEntry object containing a key/value pair
foreach (DictionaryEntry element in ages)
{
    string name = (string)element.Key;
    int age = (int)element.Value;
    Console.WriteLine("Name: {0}, Age: {1}", name, age);
}
```

此程序的输出按我家庭成员的姓名字母顺序排序：

```
Name: Diana, Age: 45
Name: Francesca, Age: 15
Name: James, Age: 17
Name: John, Age: 44
```

## 使用集合初始化器

前面小节中的示例向你展示了如何使用最适合该集合的方法（ArrayList的Add、Queue的Enqueue、Stack的Push等）将单个元素添加到集合中。你也可以在声明集合类型时对其进行初始化，使用类似于数组所支持的语法。例如，下面的语句创建并初始化前面所示的numbers ArrayList对象，演示了反复调用Add方法的替代技术：

```
`ArrayList numbers = new ArrayList(){10, 9, 8, 7, 7, 6, 5, 10, 4, 3, 2, 1};`
```

在内部，C#编译器实际上将此初始化转换为一系列对Add方法的调用。因此，你实际上只能对真正支持Add方法的集合使用此语法。（Stack和Queue类不支持。）

对于更复杂的集合（例如采用键/值对的Hashtable），你可以在初始化器列表中将每个键/值对指定为匿名类型，如下所示：

```
`Hashtable ages = new Hashtable(){("John", 44), ("Diana", 45), ("James", 17), ("Francesca", 15)};`
```

每对中的第一个项是键，第二个项是值。

## 比较数组和集合

下面是数组和集合之间重要差异的摘要：

- 数组声明其持有的元素类型，而集合不声明。这是因为集合将其元素存储为对象。
- 数组实例具有固定大小，不能增长或缩小。集合可以根据需要动态调整自身大小。
- 数组可以有多个维度。集合是线性的。但是，集合中的项本身可以是集合，因此你可以将多维数组模拟为集合的集合。

## 使用集合类玩纸牌

在下一个练习中，你将把在上一个练习中开发的纸牌游戏转换为使用集合而不是数组。

> 使用集合实现纸牌游戏

- 1. 返回上一个练习中的Cards项目。





> 注意 上一节练习的完整项目版本可在你的“文档”文件夹中的 \Microsoft Press\Visual C# Step By Step\Chapter 10\Cards Using Arrays – Complete 文件夹中找到。

- 2. 在“代码和文本编辑器”窗口中显示 Pack.cs 文件。注意文件顶部附近的以下 using 语句：

```csharp
using System.Collections;
```

集合类位于此命名空间中。

- 3. 在 Pack 类中，将 cardPack 二维数组的定义更改为 Hashtable 对象，如下面的粗体所示：

```csharp
class Pack
{
    ...
    private Hashtable cardPack;
    ...
}
```

请记住，Hashtable 类定义了一组对象类型，并且你不指定 PlayingCard 类型。此外，原始数组有两个维度，而 Hashtable 只有一个。你将通过使用 SortedList 集合对象作为 Hashtable 中的元素来模拟二维数组。

- 4. 找到 Pack 构造函数。修改此构造函数中的第一条语句，以将 cardPack 变量实例化为新的 Hashtable 对象，而不是数组，如下面的粗体所示。

```csharp
public Pack()
{
    this.cardPack = new Hashtable();
    ...
}
```

- 5. 在外层 for 循环中，声明一个名为 cardsInSuit 的 SortedList 集合对象。更改内层 for 循环中的代码，以将新的 PlayingCard 对象添加到此集合中，而不是数组。在内层 for 循环之后，将 SortedList 对象添加到 cardPack Hashtable 中，并将 suit 变量的值指定为此项的键。（SortedList 包含指定花牌的所有卡片，而 Hashtable 包含这些 SortedList 对象的集合。）

以下代码显示了突出显示更改（以粗体显示）的完成后的构造函数：

```csharp
public Pack()
{
    this.cardPack = new Hashtable();
    for (Suit suit = Suit.Clubs; suit <= Suit.Spades; suit++)
    {
        SortedList cardsInSuit = new SortedList();
        for (Value value = Value.Two; value <= Value.Ace; value++)
        {
            cardsInSuit.Add(value, new PlayingCard(suit, value));
            this.cardPack.Add(suit, cardsInSuit);
        }
    }
}
```

- 6. 找到 DealCardFromPack 方法。请回顾，此方法从牌组中随机选取一张卡片，从牌组中移除该卡片，并返回该卡片。选择卡片的逻辑不需要任何更改，但方法末尾用于检索卡片并将其从数组中移除的语句必须更新为改用 Hashtable 集合。

按以下粗体所示的代码，修改第二个 while 循环右大括号之后的代码。

```csharp
public PlayingCard DealCardFromPack()
{
    Suit suit = (Suit)randomCardSelector.Next(NumSuits);
    while (this.IsSuitEmpty(suit))
    suit = (Suit)randomCardSelector.Next(NumSuits);
    }

    Value value = (Value)randomCardSelector.Next(CardsPerSuit);
    while (this.IsCardAlreadyDealt(suit, value))
    {
    value = (Value)randomCardSelector.Next(CardsPerSuit);
    }

    SortedList cardsInSuit = (SortedList) this.cardPack[suit];
    PlayingCard card = (PlayingCard)cardsInSuit[value];
    cardsInSuit.Remove(value);
    return card;
}
```

Hashtable 包含一组 SortedList 对象，每种花牌各一个。此新代码从 Hashtable 中检索随机选定的花牌的 SortedList，然后从此 SortedList 中检索选定值的卡片。最后一条新语句从 SortedList 中移除该卡片。

- 7. 找到 IsCardAlreadyDealt 方法。此方法通过查看数组中的相应元素是否已设置为 null 来确定卡片是否已发出。你需要修改此方法，以确定带有指定值的卡片是否存在于 cardPack Hashtable 中该花牌的 SortedList 中。按下面的粗体所示更新该方法：

```csharp
private bool IsCardAlreadyDealt(Suit suit, Value value)
{
    SortedList cardsInSuit = (SortedList)this.cardPack[suit];
    return (cardsInSuit.ContainsKey(value));
}
```

- 8. 在“代码和文本编辑器”窗口中显示 Hand.cs 文件。此类使用数组来保存手牌中的扑克牌。按下面的粗体所示，修改 cards 数组的定义以使用 ArrayList 集合：

```csharp
class Hand
{
    private const int HandSize = 13;
    public ArrayList cards = new ArrayList();
    ...
}
```

- 9. 找到 AddCardToHand 方法。此方法当前检查手牌是否已满，如果未满，则将作为参数提供的卡片添加到 cards 数组中，索引由 playingCardCount 变量指定。

更新此方法以改用 ArrayList 类的 Add 方法。此更改还消除了显式跟踪集合中有多少张卡片的需要，因为你可以改用 Count 属性。修改检查手牌是否已满的 if 语句以引用此属性，并从类中删除 playingCardCount 变量。

完成后的方法应如下所示。

```csharp
public void AddCardToHand(PlayingCard cardDealt)
{
    if (this.cards.Count >= HandSize)
    {
        throw new ArgumentException("Too many cards");
    }
    this.cards.Add(cardDealt);
}
```

- 10. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

- 11. 当“卡牌游戏”窗口出现时，单击“发牌”。验证卡片是否已发出，并且填充的手牌是否与以前一样出现。再次单击“发牌”以生成另一组随机手牌。

- 12. 关闭窗体并返回到 Visual Studio 2010。

在本章中，你学习了如何创建和使用数组来操作数据集。你还了解了如何使用一些常见的集合类来存储和访问数据。

- ■ 如果你想继续学习下一章

保持 Visual Studio 2010 运行，并转到第 11 章。

- ■ 如果你想现在退出 Visual Studio 2010

在“文件”菜单上，单击“退出”。如果你看到“保存”对话框，请单击“是”并保存项目。

## 第 10 章快速参考

| 要 | 做法 |
|---|---|
| 声明数组变量 | 写入元素类型的名称，后跟方括号，后跟变量名，后跟分号。例如：bool[] flags; |
| 创建数组实例 | 写入关键字 new，后跟元素类型的名称，后跟用方括号括起来的数组大小。例如：bool[] flags = new bool[10]; |
| 将数组元素（或支持 Add 方法的集合的元素）初始化为特定值 | 对于数组，写入用逗号分隔并用花括号括起来的特定值列表。例如：bool[] flags = { true, false, true, false }; 对于集合，使用 new 运算符和集合类型，并带有用逗号分隔并用花括号括起来的特定值。例如：ArrayList numbers = new ArrayList() { 10, 9, 8, 7, 6, 5 }; |
| 查找数组中的元素数量 | 使用 Length 属性。例如：int[] flags = ...; int noOfElements = flags.Length; |
| 查找集合中的元素数量 | 使用 Count 属性。例如：ArrayList flags = new ArrayList(); ... int noOfElements = flags.Count; |
| 访问单个数组元素 | 写入数组变量的名称，后跟用方括号括起来的元素的整数索引。请记住，数组索引从 0 开始，而不是 1。例如：bool initialElement = flags[0]; |
| 遍历数组或集合中的元素 | 使用 for 语句或 foreach 语句。例如：bool[] flags = { true, false, true, false }; for (int i = 0; i < flags.Length; i++) { Console.WriteLine(flags[i]); } foreach (bool flag in flags) { Console.WriteLine(flag); } |

## 了解参数数组

完成本章后，你将能够：

- 使用 `params` 关键字编写可接受任意数量参数的方法。
- 使用 `params` 关键字结合 `object` 类型编写可接受任意数量任意类型参数的方法。
- 解释采用参数数组的方法与采用可选参数的方法之间的区别。

如果你想编写可以接受任意数量参数（可能为不同类型）的方法，则参数数组很有用。如果你熟悉面向对象概念，看到这句话可能会感到沮丧。毕竟，解决此问题的面向对象方法是定义重载方法。

重载是在同一作用域中声明两个或多个同名方法的技术术语。能够重载方法在你想对不同类型的参数执行相同操作的情况下非常有用。Microsoft Visual C# 中重载的经典示例是 `Console.WriteLine`。`WriteLine` 方法被重载了多次，以便你可以传递任何基本类型参数。

```csharp
class Console
{
    public static void WriteLine(int parameter)

    public static void WriteLine(double parameter)

    ...

    public static void WriteLine(decimal parameter)

    ...
}
```

尽管重载很有用，但它不能覆盖每种情况。特别是，重载不易处理参数类型不变但参数数量变化的情况。例如，如果你想向控制台写入许多值，该怎么办？你是否必须提供可接受两个参数的 `Console.WriteLine` 版本、其他可接受三个参数的版本，等等？这很快就会变得乏味。而且，所有这些重载方法的大量重复难道不让你担心吗？应该会。幸运的是，有一种方法可以编写接受可变数量参数（可变参数方法）的方法；你可以使用参数数组（使用 `params` 关键字声明的参数）。

要了解 `params` 数组如何解决此问题，首先了解普通数组的用途和不足之处会有所帮助。





## 使用数组参数

假设你想编写一个方法来确定作为参数传递的一组值中的最小值。一种方法是使用数组。例如，要查找多个 int 值中的最小值，你可以编写一个名为 Min 的静态方法，其单个参数表示一个 int 值数组：

```csharp
class Util
{
    public static int Min(int[] paramList)
    {
        if (paramList == null || paramList.Length == 0)
            throw new ArgumentException("Util.Min: not enough arguments");
        int currentMin = paramList[0];
        foreach (int i in paramList)
        {
            if (i < currentMin)
                currentMin = i;
        }
        return currentMin;
    }
}
```

> 注意 ArgumentException 类专门设计为当方法提供的参数不满足方法要求时由方法抛出。

要使用 Min 方法查找两个 int 值中的最小值，请编写以下代码：

```csharp
int[] array = new int[2];
array[0] = first;
array[1] = second;
int min = Util.Min(array);
```

要使用 Min 方法查找三个 int 值中的最小值，请编写以下代码：

```csharp
int[] array = new int[3];
array[0] = first;
array[1] = second;
array[2] = third;
int min = Util.Min(array);
```

可以看出，这种解决方案避免了大量重载的需求，但代价是：你需要编写额外代码来填充传入的数组。不过，可以通过使用 params 关键字声明 params 数组，让编译器为你编写部分代码。

### 声明 params 数组

你将 params 关键字用作数组参数修饰符。例如，下面是 Min 的另一种形式——这次将其数组参数声明为 params 数组：

```csharp
class Util
{
    public static int Min(params int[] paramList)
    {
        // code exactly as before
    }
}
```

params 关键字对 Min 方法的影响是允许你使用任意数量的整数参数来调用它。例如，要查找两个整数值中的最小值，请编写以下代码：

```csharp
int min = Util.Min(first, second);
```

编译器将此调用转换为类似于以下内容的代码：

```csharp
int[] array = new int[2];
array[0] = first;
array[1] = second;
int min = Util.Min(array);
```

要查找三个整数值中的最小值，请编写此处所示的代码，编译器也会将其转换为使用数组的相应代码：

```csharp
int min = Util.Min(first, second, third);
```

对 Min 的两次调用（一次带两个参数，另一次带三个参数）都解析为带 params 关键字的同一个 Min 方法。而且你可能已经猜到，你可以使用任意数量的 int 参数调用此 Min 方法。编译器只需计算 int 参数的数量，创建该大小的 int 数组，用参数填充数组，然后通过传递单个数组参数来调用该方法。

![](img/463ad6792591f4a313df4fe3bda5f9d3_251_0.png)

> **注意** C 和 C++ 程序员可能会将 params 识别为头文件 stdarg.h 中 varargs 宏的类型安全等效项。

关于 params 数组，有几点值得注意：

- 不能在多维数组上使用 params 关键字。以下示例中的代码无法编译：

```csharp
// compile-time error
public static int Min(params int[,] table)
...
```

不能仅根据 `params` 关键字重载方法。`params` 关键字不构成方法签名的一部分，如以下示例所示：

```csharp
// compile-time error: duplicate declaration
public static int Min(int[] paramList)
...
public static int Min(params int[] paramList)
...
```

不允许在 `params` 数组上指定 `ref` 或 `out` 修饰符，如以下示例所示：

```csharp
// compile-time errors
public static int Min(ref params int[] paramList)
...
public static int Min(out params int[] paramList)
...
```

`params` 数组必须是最后一个参数。（这意味着每个方法只能有一个 `params` 数组。）请考虑以下示例：

```csharp
// compile-time error
public static int Min(params int[] paramList, int i)
...
```

非 `params` 方法始终优先于 `params` 方法。这意味着如果需要，你仍然可以为常见情况创建方法的重载版本。例如：

```csharp
public static int Min(int leftHandSide, int rightHandSide)
...
public static int Min(params int[] paramList)
...
```

当使用两个 `int` 参数调用时，将使用 `Min` 方法的第一个版本。如果提供任何其他数量的 `int` 参数，将使用第二个版本。这包括不带参数调用方法的情况。

添加非 `params` 数组方法可能不是一种有用的优化技术，因为编译器不必创建和填充如此多的数组。

编译器会检测并拒绝任何可能存在歧义的重载。例如，以下两个 `Min` 方法存在歧义；如果传递两个 `int` 参数，不清楚应该调用哪一个：

```csharp
// compile-time error
public static int Min(params int[] paramList)
...
public static int Min(int, params int[] paramList)
...
```

## 使用 params object[]

int 类型的参数数组非常有用，因为它允许你在方法调用中传递任意数量的 int 参数。但是，如果不仅参数数量变化，参数类型也变化，该怎么办呢？C# 也有解决此问题的方法。该技术基于以下事实：object 是所有类的根，且编译器可以生成代码，通过装箱将值类型（非类的内容）转换为对象，如第 8 章“理解值和引用”中所述。你可以使用 object 类型的参数数组来声明接受任意数量 object 参数的方法，从而允许传入的参数为任何类型。请看以下示例：

```csharp
class Black
{
    public static void Hole(params object[] paramList)
    {
        ...
}
```

我将此方法命名为 Black.Hole，因为没有参数能从中逃脱：

- 可以不向该方法传递任何参数，在这种情况下，编译器将传递长度为 0 的 object 数组：

```csharp
Black.Hole();
// converted to Black.Hole(new object[0]);
```

> 提示 使用 foreach 语句尝试遍历长度为零的数组是完全安全的。

- 可以通过将 null 作为参数传递来调用 Black.Hole 方法。数组是引用类型，因此允许使用 null 初始化数组：

```csharp
Black.Hole(null);
```

- 可以将实际数组传递给 Black.Hole 方法。换句话说，你可以手动创建编译器通常创建的数组：

```csharp
object[] array = new object[2];
array[0] = "forty two";
array[1] = 42;
Black.Hole(array);
```

- 可以将任何其他不同类型的参数传递给 Black.Hole 方法，这些参数将自动包装在 object 数组中：

```csharp
Black.Hole("forty two", 42);
// converted to Black.Hole(new object[]{"forty two", 42});
```

## Console.WriteLine 方法

Console 类包含许多 WriteLine 方法的重载。其中一个重载如下所示：

```csharp
public static void WriteLine(string format, params object[] arg);
```

此重载使 WriteLine 方法能够支持包含占位符的格式字符串参数，每个占位符在运行时都可以替换为任何类型的变量。以下是调用此方法的示例：

```csharp
Console.WriteLine("Forename:{0}, Middle Initial:{1}, Last name:{2}, Age:{3}", fname, mI, lname, age);
```

编译器将此调用解析为以下内容：

```csharp
Console.WriteLine("Forename:{0}, Middle Initial:{1}, Last name:{2}, Age:{3}", new object[4] { fname, mI, lname, age });
```

## 使用 params 数组

在以下练习中，你将实现并测试一个名为 Util.Sum 的静态方法。此方法的目的是计算传递给它的可变数量的 int 参数的总和，并将结果作为 int 返回。你将通过编写接受 params int[] 参数的 Util.Sum 来实现此功能。你将对 params 参数实现两个检查，以确保 Util.Sum 方法完全健壮。然后，你将使用各种不同的参数调用 Util.Sum 方法进行测试。

### 编写 params 数组方法

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。

- 2. 打开 ParamsArray 项目，位于你的文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step(Chapter 11)\ParamArrays 文件夹中。

- 3. 在代码和文本编辑器窗口中显示 Util.cs 文件。

Util.cs 文件包含 ParamsArray 命名空间中名为 Util 的空类。

- 4. 向 Util 类添加名为 Sum 的公共静态方法。

Sum 方法返回一个 int 并接受一个 int 值的 params 数组。Sum 方法应如下所示：

```csharp
public static int Sum(params int[] paramList)
{
}
```

实现 Sum 方法的第一步是检查 paramList 参数。除了包含一组有效的整数外，它还可以是 null 或长度为零的数组。在这两种情况下，计算总和都比较困难，因此最佳选择是抛出 ArgumentException。（你可能会争辩说长度为零的数组中整数的总和为 0，但在此示例中，我们将此情况视为异常。）





- 5. 向 Sum 添加代码，如果 paramList 为 null，则引发 ArgumentException。
- Sum 方法现在应如下所示：

```csharp
public static int Sum(params int[] paramList)
{
    if (paramList == null)
    {
        throw new ArgumentException("Util.Sum: null parameter list");
    }
}
```

- 6. 向 Sum 方法添加代码，如果数组长度为 0，则引发 ArgumentException，如下面加粗所示：

```csharp
public static int Sum(params int[] paramList)
{
    if (paramList == null)
    {
        throw new ArgumentException("Util.Sum: null parameter list");
    }

    if (paramList.Length == 0)
    {
        throw new ArgumentException("Util.Sum: empty parameter list");
    }
}
```

如果数组通过这两项测试，下一步是将数组内的所有元素相加。

- 7. 可以使用 foreach 语句将所有元素相加。需要一个局部变量来保存运行总计。声明一个名为 sumTotal 的整数变量，并将其初始化为 0，位置紧承上一步的代码。向 Sum 方法添加一个 foreach 语句以遍历 paramList 数组。此 foreach 循环体应将数组中的每个元素加到 sumTotal。在方法末尾，使用 return 语句返回 sumTotal 的值，如下面加粗所示：

```csharp
class Util
{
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
}
```

- 8. 在“生成”菜单上，单击“生成解决方案”。确认解决方案无任何错误生成。

## 测试 Util.Sum 方法

- 1. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。
- 2. 在“代码和文本编辑器”窗口中，找到 Program 类中的 DoWork 方法。
- 3. 向 DoWork 方法添加以下语句：
    Console.WriteLine(Util.Sum(null));
- 4. 在“调试”菜单上，单击“启动但不调试”。
    程序生成并运行，向控制台写入以下消息：
    Exception: Util.Sum: null parameter list
    这确认了方法中的第一个检查正常工作。
- 5. 按 Enter 键关闭程序并返回到 Visual Studio 2010。
- 6. 在“代码和文本编辑器”窗口中，按如下所示更改 DoWork 中对 Console.WriteLine 的调用：
    Console.WriteLine(Util.Sum());
    此次不带任何参数调用该方法。编译器将空参数列表转换为空数组。
- 7. 在“调试”菜单上，单击“启动但不调试”。
    程序生成并运行，向控制台写入以下消息：
    Exception: Util.Sum: empty parameter list
    这确认了方法中的第二个检查正常工作。
- 8. 按 Enter 键关闭程序并返回到 Visual Studio 2010。
- 9. 按如下所示更改 DoWork 中对 Console.WriteLine 的调用：
    Console.WriteLine(Util.Sum(10, 9, 8, 7, 6, 5, 4, 3, 2, 1));
- 10. 在“调试”菜单上，单击“启动但不调试”。
    验证程序生成、运行，并向控制台写入值 55。
- 11. 按 Enter 键关闭应用程序并返回到 Visual Studio 2010。

## 比较参数数组和可选参数

在第 3 章“编写方法和应用作用域”中，你了解了如何定义接受可选参数的方法。乍一看，使用参数数组的方法与接受可选参数的方法之间似乎存在一定的重叠。然而，两者之间存在根本差异：

- 接受可选参数的方法仍然具有固定参数列表，你无法传递任意参数列表。编译器生成代码，在方法运行前为任何缺失的参数向堆栈插入默认值，且该方法不知道调用者提供了哪些参数、哪些是编译器生成的默认值。
- 使用参数数组的方法实际上具有完全任意的参数列表，且没有任何参数带有默认值。此外，该方法可以确定调用者确切提供了多少个参数。

通常，对于可以接受任意数量参数（包括零个）的方法，你使用参数数组；而在不便于强制调用者为每个参数提供参数的情况下，才使用可选参数。

还有一个值得深思的最终问题。如果你定义一个接受参数列表的方法，并提供一个接受可选参数的重载，当调用语句中的参数列表同时匹配两个方法签名时，并不总是立即清楚会调用哪个版本的方法。你将在本章的最后一个练习中调查此场景。

## 比较 params 数组和可选参数

- 1. 返回到 Visual Studio 2010 中的 ParamsArray 解决方案，并在“代码和文本编辑器”窗口中显示 Util.cs 文件。
- 2. 向 Util 类中 Sum 方法的开头添加以下加粗显示的 Console.WriteLine 语句：

```csharp
public static int Sum(params int[] paramList)
{
    Console.WriteLine("Using parameter list");
    ...
}
```

- 3. 向 Util 类添加另一个 Sum 方法实现。此版本应接受四个默认值为 0 的可选 int 参数。在方法体中，输出消息“Using optional parameters”，然后计算并返回四个参数的和。完成的方法应如下所示：

```csharp
public static int Sum(int param1 = 0, int param2 = 0, int param3 = 0, int param4 = 0)
{
    Console.WriteLine("Using optional parameters");
    int sumTotal = param1 + param2 + param3 + param4;
    return sumTotal;
}
```

- 4. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。
- 5. 在 DoWork 方法中，注释掉现有代码并添加以下语句：

```csharp
Console.WriteLine(Util.Sum(2, 4, 6, 8));
```

此语句调用 Sum 方法，传递四个 int 参数。此调用同时匹配 Sum 方法的两个重载。

- 6. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。应用程序运行时，将显示以下消息：

```
Using optional parameters
20
```

- 7. 按 Enter 键并返回到 Visual Studio。
- 8. 在 DoWork 方法中，按如下所示更改调用 Sum 方法的语句：

```csharp
Console.WriteLine(Util.Sum(2, 4, 6));
```

- 9. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。应用程序运行时，将显示以下消息：

```
Using optional parameters
12
```

尽管方法签名与调用不完全匹配，编译器仍然生成了调用接受可选参数的方法的代码。在接受可选参数的方法与接受参数列表的方法之间进行选择时，C# 编译器将使用接受可选参数的方法。

- 10. 按 Enter 键并返回到 Visual Studio。
- 11. 在 DoWork 方法中，再次更改调用 Sum 方法的语句。

```csharp
Console.WriteLine(Util.Sum(2, 4, 6, 8, 10));
```

- 12. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。应用程序运行时，将显示以下消息：

```
Using parameter list
30
```

此次，参数数量多于接受可选参数的方法所指定的数量，因此编译器生成了调用接受参数数组的方法的代码。

- 13. 按 Enter 键并返回到 Visual Studio。

在本章中，你已学习如何使用 params 数组定义可以接受任意数量参数的方法。你还了解了如何使用 object 类型的 params 数组创建接受任意类型任意数量参数的方法。你还了解了如何



the compiler resolves method calls when it has a choice between calling a method that takes a parameter array and a method that takes optional parameters.

- 如果要继续学习下一章

保持 Visual Studio 2010 运行，并转到第 12 章。

- 如果要立即退出 Visual Studio 2010

在“文件”菜单上，单击“退出”。如果显示“保存”对话框，单击“是”并保存项目。

## 第 11 章 快速参考

| 要 | 操作 |
| :--- | :--- |
| 编写接受给定类型任意数量参数的方法 | 编写一个方法，其参数为给定类型的 `params` 数组。例如，接受任意数量 `bool` 参数的方法声明如下：<br>`someType Method(params bool[] flags)`<br>`{`<br>`   ...`<br>`}` |
| 编写接受任意类型任意数量参数的方法 | 编写一个方法，其参数为元素类型为 `object` 的 `params` 数组。例如：<br>`someType Method(params object[] paramList)`<br>`{`<br>`   ...`<br>`}` |

## 第 12 章

### 使用继承

完成本章后，你将能够：

- 创建从基类继承特性的派生类。
- 使用 new、virtual 和 override 关键字控制方法隐藏和重写。
- 使用 protected 关键字限制继承层次结构中的可访问性。
- 定义扩展方法作为使用继承的替代机制。

继承是面向对象世界中的一个关键概念。当定义多个具有若干共同特征且彼此明显相关的不同类时，可以使用继承作为避免重复的工具。也许它们是同一类型的不同类，各自具有独特的特征——例如，经理、体力劳动者和工厂的所有员工。如果你正在编写一个模拟工厂的应用程序，你将如何指定经理和体力劳动者具有若干相同的特征，但也具有其他不同的特征？例如，他们都有员工参考编号，但经理的责任和执行的任务与体力劳动者不同。

继承正是在此处证明其有用。

### 什么是继承？

如果你向几位经验丰富的程序员询问他们对“继承”这一术语的理解，通常会得到不同且相互矛盾的答案。部分困惑源于“继承”一词本身有几种微妙不同的含义。如果有人在遗嘱中将某物遗赠给你，则说你继承了它。同样，我们说你从母亲那里继承了一半的基因，从父亲那里继承了一半的基因。这两种“继承”一词的用法与编程中的继承关系甚微。

编程中的继承全在于分类——它是类之间的关系。例如，在上学时，你可能学习过哺乳动物，并了解到马和鲸鱼是哺乳动物的例子。每种都具有哺乳动物的所有属性（它呼吸空气，它哺育幼崽，它是恒温动物，等等），但每种也有其自身的特殊特征（马有蹄，鲸鱼有鳍肢和尾鳍）。

在程序中如何建模马和鲸鱼？一种方法是创建名为 Horse 和 Whale 的两个不同类。每个类都可以以自己的方式实现该类型哺乳动物特有的行为，例如 Trot（适用于马）或 Swim（适用于鲸鱼）。你如何处理马和鲸鱼共有的行为，例如 Breathe 或 SuckleYoung？你可以将这些名称的重复方法添加到两个类中，但这种情况会变成维护噩梦，尤其是如果你还决定开始建模其他类型的哺乳动物，例如 Human 或 Aardvark。

在 C# 中，可以使用类继承来解决这些问题。马、鲸鱼、人和 Aardvark 都是哺乳动物的类型，因此创建一个名为 Mammal 的类，为这些类型提供共同的功能。然后可以声明 Horse、Whale、Human 和 Aardvark 类都继承自 Mammal。这些类会自动提供 Mammal 类的功能（Breathe、SuckleYoung 等），但你也可以将特定类型哺乳动物特有的功能添加到相应的类中——Horse 类的 Trot 方法和 Whale 类的 Swim 方法。如果需要修改 Breathe 等常用方法的工作方式，只需在一个位置（即 Mammal 类）中更改它。

### 使用继承

声明一个类继承自另一个类，使用以下语法：

```
class DerivedClass : BaseClass {
 ...
}
```

派生类继承自基类，基类中的方法也成为派生类的一部分。在 C# 中，一个类最多只能从一个基类派生；一个类不允许从两个或多个类派生。但是，除非 DerivedClass 被声明为 sealed，否则可以使用相同的语法创建进一步继承自 DerivedClass 的派生类。（你将在第 13 章“创建接口和定义抽象类”中了解密封类和类。）

```
class DerivedSubClass : DerivedClass {
 ...
}
```

> **重要** 所有结构都继承自名为 System.ValueType 的抽象类。（你将在第 13 章了解抽象类。）这纯粹是 .NET Framework 定义基于栈的值类型的常见行为的实现细节。你不能使用结构定义自己的继承层次结构——也不能定义从类或另一个结构派生的结构。

如前面示例中所述，可以按如下方式声明 `Mammal` 类。方法 `Breathe` 和 `SuckleYoung` 是所有哺乳动物共有的。

```csharp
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

然后可以为每种不同类型的哺乳动物定义类，并根据需要添加更多方法。例如：

```csharp
class Horse : Mammal
{
    ...
    public void Trot()
    {
        ...
    }

    ...
}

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

> **注意** C++ 程序员应注意，你不能也无法显式指定继承是 public、private 还是 protected。C# 继承始终是隐式 public 的。Java 程序员应注意冒号的使用，并且没有 `extends` 关键字。

请记住，`System.Object` 类是所有类的根类。所有类都隐式派生自 `System.Object` 类。因此，C# 编译器会悄悄将 `Mammal` 类重写为以下代码（如果你真的想要，可以显式编写）：

```csharp
class Mammal : System.Object
{
    ...
}
```

System.Object 类中的任何方法都会自动通过继承链传递给从 Mammal 派生的类，例如 Horse 和 Whale。从实际意义上讲，这意味着你定义的所有类都会自动继承 System.Object 类的所有功能。这包括 ToString 等方法（首次在第 2 章“使用变量、运算符和表达式”中讨论），该方法用于将对象转换为字符串，通常用于显示目的。

### 调用基类构造函数

除了继承的方法之外，派生类还自动包含基类中的所有字段。创建对象时，这些字段通常需要初始化。你通常在构造函数中执行此类初始化。请记住，所有类至少有一个构造函数。（如果你不提供一个，编译器会为你生成一个默认构造函数。）派生类中的构造函数在初始化过程中调用其基类的构造函数是一种良好做法。定义继承类的构造函数时，可以指定 base 关键字来调用基类构造函数，如本示例所示：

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
    {
        : base(name) // calls Mammal(name)
        ...
    }
    ...
}
```

如果你没有在派生类构造函数中显式调用基类构造函数，编译器会尝试在执行派生类构造函数中的代码之前，悄悄插入对基类默认构造函数的调用。以先前的示例为例，编译器会将此重写为：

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



如下所示：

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

如果 Mammal 具有公共默认构造函数，则此代码可正常工作。但是，并非所有类都有公共默认构造函数（例如，请记住，如果你不编写任何非默认构造函数，编译器只会生成一个默认构造函数），在这种情况下，忘记调用正确的基类构造函数会导致编译时错误。

## 类的赋值

在本书的前面示例中，你已经了解如何使用类类型声明变量，然后如何使用 new 关键字创建对象。你还了解 C# 的类型检查规则如何阻止你将一种类型的对象赋值给声明为另一种类型的变量。例如，给定此处显示的 Mammal、Horse 和 Whale 类的定义，这些定义后面的代码是非法的：

```
class Mammal
{
    ...
}
class Horse : Mammal
{
    ...
}

class Whale : Mammal
{
    ...
}
...
Horse myHorse = new Horse("Neddy"); // constructor shown earlier expects a name!
Whale myWhale = myHorse; // error - different types
```

但是，只要使用的类位于继承层次结构中更高的位置，就可以从不同类型的变量引用对象。因此，以下语句是合法的：

```
Horse myHorse = new Horse("Neddy");
Mammal myMammal = myHorse; // legal, Mammal is the base class of Horse
```

从逻辑上思考，所有 Horse 都是 Mammal，因此你可以安全地将 Horse 类型的对象赋值给 Mammal 类型的变量。继承层次结构意味着你可以将 Horse 简单视为 Mammal 的一种特殊类型；它拥有 Mammal 的所有内容，再加上你在 Horse 类中定义的任何方法和字段所定义的少量额外内容。你也可以让 Mammal 变量引用 Whale 对象。但是，有一个重大限制——当使用 Mammal 变量引用 Horse 或 Whale 对象时，你只能访问由 Mammal 类定义的方法和字段。Horse 或 Whale 类定义的任何其他方法都不通过 Mammal 类可见：

```
Horse myHorse = new Horse("Neddy");
Mammal myMammal = myHorse;
myMammal.Breathe(); // OK - Breathe is part of the Mammal class
myMammal.Trot(); // error - Trot is not part of the Mammal class
```

注意：这解释了为什么你可以将几乎任何东西赋值给 object 变量。请记住，object 是 System.Object 的别名，所有类都直接或间接继承自 System.Object。

请注意，相反的情况不成立。你不能无条件地将 Mammal 对象赋值给 Horse 变量：

```
Mammal myMammal = new Mammal("Mammalia");
Horse myHorse = myMammal; // error
```

这看起来像是一个奇怪的限制，但请记住，并非所有 Mammal 对象都是 Horse——有些可能是 Whale。只要你先检查 Mammal 确实是 Horse，就可以将 Mammal 对象赋值给 Horse 变量，方法是使用 as 或 is 运算符，或者使用强制转换。以下代码示例使用 as 运算符检查 myMammal 是否引用 Horse，如果是，则赋值给 myHorseAgain 会使 myHorseAgain 引用同一个对象。如果 myMammal 引用其他类型的 Mammal，则 as 运算符改为返回 null。

```
Horse myHorse = new Horse("Neddy");
Mammal myMammal = myHorse; // myMammal refers to a Horse
...
myHorseAgain = myMammal as Horse; // OK - myMammal was a Horse
...
myWhale = new Whale("Moby Dick");
myMammal = myWhale;
...
myHorseAgain = myMammal as Horse; // returns null - myMammal was a whale
```

## 声明新方法

计算机编程领域最棘手的问题之一，就是为标识符构思独特且有意义的名称。如果你正在为类定义方法，而该类属于继承层次结构，迟早你会尝试重用层次结构中更高位置的某个类已经使用的名称。如果基类和派生类恰好声明了具有相同签名的两个方法，编译应用程序时你会收到一条警告。

> **注意** 方法签名是指方法的名称及其参数的数量和类型，但不包括返回类型。两个名称相同且采用相同参数列表的方法具有相同的签名，即使它们返回的类型不同。

派生类中的方法会掩盖（或隐藏）基类中具有相同签名的方法。例如，如果你编译以下代码，编译器会生成一条警告消息，告诉你 `Horse.Talk` 隐藏了继承的方法 `Mammal.Talk`：

```csharp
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

虽然你的代码会编译并运行，但你应该认真对待此警告。如果另一个类从 Horse 派生并调用 Talk 方法，它可能期望调用 Mammal 类中实现的方法。但是，Horse 类中的 Talk 方法隐藏了 Mammal 类中的 Talk 方法，因此将改为调用 Horse.Talk 方法。大多数情况下，这种巧合最多只是混淆的根源，你应该考虑重命名方法以避免冲突。但是，如果你确定希望两个方法具有相同的签名，从而隐藏 Mammal.Talk 方法，则可以按如下所示使用 new 关键字来禁用此警告：

```csharp
class Mammal
{
    ...
    public void Talk()
    {
        ...
    }
}

class Horse : Mammal
{
    ...
    new public void Talk()
    {
        ...
    }
}
```

像这样使用 new 关键字并不会改变两个方法完全无关且仍然发生隐藏这一事实。它只是关闭了警告。实际上，new 关键字的意思是：“我知道我在做什么，所以不要再显示这些警告了。”

## 声明虚方法

有时你确实希望隐藏基类中方法的实现方式。例如，考虑 System.Object 中的 ToString 方法。ToString 的目的是将对象转换为其字符串表示形式。由于此方法非常有用，它是 System.Object 类的成员，从而自动为所有类提供一个 ToString 方法。但是，System.Object 实现的 ToString 版本如何知道如何将派生类的实例转换为字符串？派生类可能包含任意数量的字段，这些字段具有应作为字符串一部分的有趣值。答案是，System.Object 中的 ToString 实现实际上有点简单。它所能做的全部就是将对象转换为包含其类型名称的字符串，例如“Mammal”或“Horse”。归根结底，这并不十分有用。那么，为什么要提供一个如此无用的方法呢？回答这个第二个问题需要仔细思考。

显然，ToString 在概念上是个好主意，所有类都应该提供一个可用于将对象转换为字符串以供显示或调试的方法。问题仅在于其实现。事实上，你不应该调用 System.Object 定义的 ToString 方法——它只是一个占位符。相反，你应该在定义的每个类中提供自己的 ToString 方法版本，以重写 System.Object 中的默认实现。System.Object 中的版本仅作为安全网存在，以防某个类没有实现自己的 ToString 方法。这样一来，你可以放心地在任何对象上调用 ToString，该方法将返回一个包含某些内容的字符串。

旨在被重写的方法称为虚方法。你应该清楚重写方法与隐藏方法之间的区别。重写方法是一种为同一方法提供不同实现的机制——这些方法都相关，因为它们旨在执行相同的任务，但以类特定的方式。隐藏方法是用另一个方法替换一个方法的手段——这些方法通常无关，可能执行完全不同的任务。重写方法是一个有用的编程概念；隐藏方法通常是一个错误。

你可以使用 virtual 关键字将方法标记为虚方法。例如，System.Object 类中的 ToString 方法定义如下：

```csharp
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

> Java 开发者应注意，C# 方法默认不是虚方法。

## 声明重写方法

如果基类声明某个方法是虚方法，派生类可以使用 override 关键字声明该方法的另一个实现。例如：

```csharp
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

```csharp
public override string ToString()
{
    base.ToString();
    ...
}
```





在使用 virtual 和 override 关键字声明多态方法时，必须遵循一些重要规则（如下侧边栏“虚方法和多态”所述）：

- 使用 virtual 或 override 关键字时，不允许声明私有方法。如果尝试，将会出现编译时错误。私有确实就是私有。
- 两个方法签名必须相同——也就是说，它们必须具有相同的名称、参数数量和参数类型。此外，两个方法必须返回相同的类型。
- 两个方法必须具有相同的访问级别。例如，如果两个方法中的一个是 public，另一个也必须是 public。（方法也可以是 protected，如你将在下一节中了解。）
- 只能重写 virtual 方法。如果基类方法不是 virtual 且你尝试重写它，只会得到一个编译时错误。这是合理的；应该由基类的设计者决定其方法是否可以被重写。
- 如果派生类未使用 override 关键字声明该方法，则它不会重写基类方法。换句话说，它变成了一个碰巧具有相同名称的完全不同方法的实现。与之前一样，这将导致一个编译时隐藏警告，你可以通过使用之前描述过的 new 关键字来禁用该警告。
- override 方法是隐式 virtual 的，并且本身可以在更深层的派生类中被重写。但是，不允许使用 virtual 关键字显式声明 override 方法是 virtual 的。

## 虚方法和多态

虚方法使你能够根据运行时动态确定的对象类型，调用同一方法的不同版本。请考虑以下示例类，它们定义了前面描述的 Mammal 层次结构的一个变体：

```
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
```

```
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

请注意两点：首先，Horse 和 Whale 类中 GetTypeName 方法使用的 override 关键字；其次，Aardvark 类没有 GetTypeName 方法。

现在请查看以下代码块：

```
Mammal myMammal;
Horse myHorse = new Horse(...);
Whale myWhale = new Whale(...);
Aardvark myAardvark = new Aardvark(...);
```

```
myMammal = myHorse;
Console.WriteLine(myMammal.GetTypeName()); // Horse
myMammal = myWhale;
Console.WriteLine(myMammal.GetTypeName()); // Whale
myMammal = myAardvark;
Console.WriteLine(myMammal.GetTypeName()); // Aardvark
```

三个不同的 Console.WriteLine 语句将输出什么？乍一看，你可能期望它们都打印 "This is a mammal"，因为每条语句都在 myMammal 变量上调用 GetTypeName 方法，而该变量是 Mammal 类型。然而，在第一种情况下，你可以看到 myMammal 实际上是对 Horse 的引用。（请记住，你可以将 Horse 赋值给 Mammal 变量，因为 Horse 类继承自 Mammal 类。）由于 GetTypeName 方法定义为 virtual，运行时会确定应调用 Horse.GetTypeName 方法，因此该语句实际打印消息 "This is a horse"。相同的逻辑适用于第二个 Console.WriteLine 语句，它输出消息 "This is a whale"。第三条语句在 Aardvark 对象上调用 Console.WriteLine。但是，Aardvark 类没有 GetTypeName 方法，因此会调用 Mammal 类中的默认方法，返回字符串 "This is a mammal"。

同一语句根据其上下文调用不同方法的这种现象称为多态，字面意思是“多种形式”。

## 了解 protected 访问

public 和 private 访问关键字创造了两种可访问性的极端：类的公共字段和方法对所有人可访问，而类的私有字段和方法仅对类本身可访问。

在孤立地考虑类时，这两种极端是足够的。然而，正如所有经验丰富的面向对象程序员所知，孤立的类无法解决复杂问题。继承是连接类的一种强大方式，派生类与其基类之间显然存在一种特殊而紧密的关系。通常，基类允许派生类访问其某些成员，同时将这些成员对不属于该层次结构的类隐藏，这很有用。在这种情况下，可以使用 protected 关键字标记成员：

- 如果类 A 派生自另一个类 B，则它可以访问类 B 的 protected 类成员。换句话说，在派生类 A 内部，类 B 的 protected 成员实际上是公共的。
- 如果类 A 未派生自另一个类 B，则它不能访问类 B 的任何 protected 成员。换句话说，在类 A 内部，类 B 的 protected 成员实际上是私有的。

C# 为程序员提供了将方法和字段声明为 protected 的完全自由。然而，大多数面向对象编程指南建议将字段严格保持私有。公共字段违反了封装，因为类的所有用户都可以直接、无限制地访问字段。protected 字段对类的用户保持了封装，对于这些用户，protected 字段不可访问。但是，protected 字段仍然允许继承自该类的类违反封装。

![](img/463ad6792591f4a313df4fe3bda5f9d3_272_0.png)

> 注意 你不仅可以在派生类中访问受保护的基类成员，还可以在从派生类进一步派生的类中访问。受保护的基类成员在派生类中保持其 protected 可访问性，并可被进一步派生的类访问。

在以下练习中，你将定义一个简单的类层次结构来建模不同类型的车辆。你将定义一个名为 Vehicle 的基类和名为 Airplane 和 Car 的派生类。你将在 Vehicle 类中定义名为 StartEngine 和 StopEngine 的公共方法，并将一些特定于这些类的方法添加到两个派生类中。最后，你将向 Vehicle 类添加一个名为 Drive 的 virtual 方法，并在两个派生类中重写此方法的默认实现。

## 创建类层次结构

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。
- 2. 打开 Vehicles 项目，位于你的文档文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 12\\Vehicles 文件夹中。

Vehicles 项目包含文件 Program.cs，该文件定义了 Program 类，其中包含你在之前练习中见过的 Main 和 DoWork 方法。

- 3. 在“解决方案资源管理器”中，右键单击 Vehicles 项目，指向 Add，然后单击 Class。

“添加新项目—Vehicles”对话框将出现，使你能够向项目添加定义类的新文件。

- 4. 在“添加新项目—Vehicles”对话框中，验证中间窗格中是否已突出显示 Class 模板，在 Name 框中键入 Vehicle.cs，然后单击 Add。

文件 Vehicle.cs 将被创建并添加到项目中，并在“代码和文本编辑器”窗口中显示。该文件包含名为 Vehicle 的空类的定义。

- 5. 如下面所示，将 StartEngine 和 StopEngine 方法添加到 Vehicle 类中（显示为粗体）：

```
class Vehicle
{
    public void StartEngine(string noiseToMakeWhenStarting)
    {
        Console.WriteLine("Starting engine: {0}", noiseToMakeWhenStarting);
    }

    public void StopEngine(string noiseToMakeWhenStopping)
    {
        Console.WriteLine("Stopping engine: {0}", noiseToMakeWhenStopping);
    }
}
```

所有从 Vehicle 类派生的类都将继承这些方法。noiseToMakeWhenStarting 和 noiseToMakeWhenStopping 参数的值对于每种不同类型的车辆都会不同，并将帮助你稍后识别正在启动和停止哪辆车。

- 6. 在“项目”菜单上，单击 Add Class。

“添加新项目—Vehicles”对话框将再次出现。

- 7. 在 Name 框中键入 Airplane.cs，然后单击 Add。

包含名为 Airplane 的类的新文件将被添加到项目中，并在“代码和文本编辑器”窗口中显示。

- 8. 在“代码和文本编辑器”窗口中，修改 Airplane 类的定义，使其继承自 Vehicle 类，如下面粗体所示：

```
class Airplane : Vehicle
{
}
```





- 9. 将 TakeOff 和 Land 方法添加到 Airplane 类中，如下面的粗体所示：

```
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

- 10. 在“项目”菜单上，单击“添加类”。
“添加新项目—Vehicles”对话框再次出现。

- 11. 在“名称”框中，键入 Car.cs，然后单击“添加”。
一个包含名为 Car 的类的新文件被添加到项目中，并在“代码和文本编辑器”窗口中出现。

- 12. 在“代码和文本编辑器”窗口中，修改 Car 类的定义，使其从 Vehicle 类派生，如下面的粗体所示：

```
class Car : Vehicle
{
}
```

- 13. 将 Accelerate 和 Brake 方法添加到 Car 类中，如下面的粗体所示：

```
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

- 15. 将 virtual Drive 方法添加到 Vehicle 类中，如下面的粗体所示：

```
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

- 17. 在 DoWork 方法中，创建 Airplane 类的实例，并通过模拟一次快速飞机旅行来测试其方法，如下所示：

```
static void DoWork()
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

- 18. 将下面粗体所示的语句添加到刚刚编写的代码之后的 DoWork 方法中。这些语句创建 Car 类的实例并测试其方法。

```
static void DoWork()
{
    ...
    Console.WriteLine("\nJourney by car:");
    Car myCar = new Car();
    myCar.StartEngine("Brm brm");
    myCar.Accelerate();
    myCar.Drive();
    myCar.Brake();
    myCar.StopEngine("Phut phut");
}
```

- 19. 在“调试”菜单上，单击“启动但不调试”。

在控制台窗口中，验证程序是否输出模拟飞机和汽车旅行不同阶段的消息，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_275_0.png)

请注意，两种交通方式都调用 virtual Drive 方法的默认实现，因为目前两个类都未重写此方法。

- 20. 按 Enter 键关闭应用程序并返回到 Visual Studio 2010。

- 21. 在“代码和文本编辑器”窗口中显示 Airplane 类。在 Airplane 类中重写 Drive 方法，如下所示：

```
public override void Drive()
{
    Console.WriteLine("Flying");
}
```

> 注意 IntelliSense 显示可用虚拟方法的列表。如果从 IntelliSense 列表中选择 Drive 方法，Visual Studio 会自动在代码中插入一条调用 base.Drive 方法的语句。如果发生这种情况，请删除该语句，因为本练习不需要它。

- 22. 在“代码和文本编辑器”窗口中显示 Car 类。在 Car 类中重写 Drive 方法，如下所示：

```
public override void Drive()
{
    Console.WriteLine("Motoring");
}
```

- 23. 在“调试”菜单上，单击“启动但不调试”。

在控制台窗口中，请注意，当应用程序调用 Drive 方法时，Airplane 对象现在显示消息 Flying，Car 对象显示消息 Motoring。

- 24. 按 Enter 键关闭应用程序并返回到 Visual Studio 2010。

- 25. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。

- 26. 将此处粗体所示的语句添加到 DoWork 方法的末尾：

```
static void DoWork()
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

- 27. 在“调试”菜单上，单击“启动但不调试”。

在控制台窗口中，验证是否出现与之前相同的消息，后跟以下文本：

Testing polymorphism
Motoring
Flying

Drive 方法是 virtual 的，因此运行时（而不是编译器）会根据此变量所引用对象的实际类型，确定通过 Vehicle 变量调用 Drive 方法时应调用哪个版本。在第一种情况下，Vehicle 对象引用一个 Car，因此应用程序调用 Car.Drive 方法。在第二种情况下，Vehicle 对象引用一个 Airplane，因此应用程序调用 Airplane.Drive 方法。

- 28. 按 Enter 键关闭应用程序并返回到 Visual Studio 2010。

## 了解扩展方法

继承是一项强大的功能，它使你能够通过创建从中派生的新类来扩展类的功能。但是，有时使用继承不是添加新行为的最合适机制，尤其是当你需要在不影响现有代码的情况下快速扩展类型时。

例如，假设你想为 int 类型添加一个新功能——一个名为 Negate 的方法，它返回整数当前包含的负等效值。（我知道你可以简单地使用一元减运算符 [-] 来执行相同的任务，但请耐心等一下。）实现这一点的一种方法是定义一个名为 NegInt32 的新类型，它继承自 System.Int32（int 是 System.Int32 的别名）并添加 Negate 方法：

```
class NegInt32 : System.Int32 // don't try this!
{
 public int Negate()
 {
 ...
 }
}
```

理论是，NegInt32 将继承与 System.Int32 类型关联的所有功能，此外还拥有 Negate 方法。你可能不想采用这种方法的原因有两个：

- 此方法仅适用于 NegInt32 类型，如果你想在代码中将其与现有 int 变量一起使用，则必须将每个 int 变量的定义更改为 NegInt32 类型。

- System.Int32 类型实际上是一个结构，而不是类，不能对结构使用继承。

这时扩展方法就非常有用了。

扩展方法使你能够使用其他静态方法扩展现有类型（类或结构）。这些静态方法在引用被扩展类型数据的任何语句中都可立即供你的代码使用。

你在静态类中定义扩展方法，并将方法适用的类型作为第一个参数指定给方法，同时使用 this 关键字。下面的示例展示了如何为 int 类型实现 Negate 扩展方法：

```
static class Util
{
    public static int Negate(this int i)
    {
        return -i;
    }
}
```

语法看起来有点奇怪，但正是 Negate 参数前的 this 关键字将其标识为扩展方法，而 this 前缀的参数是 int 这一事实意味着你正在扩展 int 类型。

要使用扩展方法，请将 Util 类引入作用域。（如果需要，添加一条指定 Util 类所属命名空间的 using 语句。）然后，你可以简单地使用“.”表示法来引用该方法，如下所示：

```
int x = 591;
Console.WriteLine("x.Negate()", x.Negate());
```

请注意，在调用 Negate 方法的语句中，你不需要在任何地方引用 Util 类。C# 编译器会自动从作用域中的所有静态类检测给定类型的所有扩展方法。你也可以使用之前见过的常规语法调用 Util.Negate 方法并将 int 作为参数传递，尽管这种用法违背了将方法定义为扩展方法的初衷：

```
int x = 591;
Console.WriteLine("x.Negate()", Util.Negate(x));
```

在以下练习中，你将向 int 类型添加一个扩展方法。此扩展方法使你能够将 int 变量包含的值从基数 10 转换为该值在不同进制下的表示形式。

### 创建扩展方法

- 1. 在 Visual Studio 2010 中，打开位于“文档”文件夹中 \Microsoft Press\Visual CSharp Step By Step\Chapter 12\ExtensionMethod 文件夹的 ExtensionMethod 项目。





- 2. 在“代码和文本编辑器”窗口中显示 Util.cs 文件。

此文件在名为 Extensions 的命名空间中包含一个名为 Util 的静态类。除 // to do 注释外，该类为空。请记住，必须在静态类内定义扩展方法。

- 3. 向 Util 类添加一个名为 ConvertToBase 的公共静态方法。该方法应采用两个参数：一个名为 i 的 int 参数，前面加上 this 关键字以指示该方法是 int 类型的扩展方法，以及另一个名为 baseToConvertTo 的普通 int 参数。该方法应将 i 中的值转换为 baseToConvertTo 指示的进制。该方法应返回一个包含转换后值的 int。

ConvertToBase 方法应如下所示：

```
static class Util
{
    public static int ConvertToBase(this int i, int baseToConvertTo)
    {
    }
}
```

- 4. 向 ConvertToBase 方法添加一个 if 语句，用于检查 baseToConvertTo 参数的值是否在 2 到 10 之间。本练习使用的算法在此范围之外的值上不可靠。如果 baseToConvertTo 的值不在此范围内，请抛出带有合适消息的 ArgumentException。

ConvertToBase 方法应如下所示：

```
public static int ConvertToBase(this int i, int baseToConvertTo)
{
    if (baseToConvertTo < 2 || baseToConvertTo > 10)
        throw new ArgumentException("Value cannot be converted to base " +
            baseToConvertTo.ToString());
}
```

- 5. 将以下加粗的语句添加到 ConvertToBase 方法中，位于抛出 ArgumentException 的语句之后。此代码实现了一个众所周知的算法，用于将十进制数转换为不同的进制。（你在第 5 章“使用复合赋值和迭代语句”中见过将十进制数转换为八进制的此算法版本。）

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

- 6. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。

- 7. 在文件顶部的 using System; 语句之后添加以下 using 语句：

using Extensions;

此语句将包含 Util 类的命名空间带入作用域。如果不执行此任务，ConvertToBase 扩展方法将在 Program.cs 文件中不可见。

- 8. 向 Program 类的 DoWork 方法添加以下语句：

int x = 591;
for (int i = 2; i <= 10; i++)
{
    Console.WriteLine("0 in base {1} is {2}", x, i, x.ConvertToBase(i));
}

此代码创建一个名为 x 的 int 并将其设置为值 591。（你可以选择任何想要的整数值。）然后代码使用循环打印 591 在 2 到 10 之间的所有进制中的值。请注意，在 Console.WriteLine 语句中在 x 后键入句点 (.) 时，ConvertToBase 将显示为 IntelliSense 中的扩展方法。

- 9. 在“调试”菜单上，单击“启动但不调试”。确认程序向控制台显示显示 591 在不同进制中的值的消息，如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_280_0.png)

- 10. 按 Enter 关闭程序。

在本章中，你已了解如何使用继承定义类层次结构，现在应理解如何重写继承的方法并实现虚方法。你还了解了如何向现有类型添加扩展方法。

- 如果你想继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 13 章。

- 如果你想现在退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到“保存”对话框，请单击“是”并保存项目。

## 第 12 章快速参考

| 要执行的操作 | 执行方法 |
|---|---|
| 从基类创建派生类 | 声明新类名，后跟冒号和基类名称。例如：
class Derived : Base
{
    ...
} |
| 作为继承类构造函数的一部分调用基类构造函数 | 在派生类构造函数体之前提供构造函数参数列表。例如：
class Derived : Base
{
    ...
    public Derived(int x) : Base(x)
    {
        ...
    }
    ...
} |
| 声明虚方法 | 声明方法时使用 virtual 关键字。例如：
class Mammal
{
    public virtual void Breathe()
    {
        ...
    }
    ...
} |
| 在派生类中实现重写继承虚方法的方法 | 在派生类中声明方法时使用 override 关键字。例如：
class Whale : Mammal
{
    public override void Breathe()
    {
        ...
    }
    ...
} |
| 为类型定义扩展方法 | 向静态类添加静态公共方法。第一个参数必须是正在扩展的类型，并前面加上 this 关键字。例如：
static class Util
{
    public static int Negate(this int i)
    {
        return -i;
    }
} |

## 第 13 章
创建接口和定义抽象类

完成本章后，你将能够：

- 定义指定方法签名和返回类型的接口。
- 在结构或类中实现接口。
- 通过接口引用类。
- 在抽象类中捕获常见实现细节。
- 实现不能用于派生新类的密封类。

从类继承是一种强大的机制，但继承的真正威力来自从接口继承。接口不包含任何代码或数据；它只是指定从接口继承的类必须提供的方法和属性。使用接口使你能够完全分离类的方法名称和签名与方法的实现。

抽象类在许多方面与接口相似，不同之处在于它们可以包含代码和数据。但是，你可以指定抽象类的某些方法是虚方法，以便从抽象类继承的类必须为这些方法提供自己的实现。你经常将抽象类与接口一起使用，它们共同提供了一种关键技术，使你能够构建可扩展的编程框架，你将在本章中发现这一点。

### 了解接口

假设你想定义一个新的集合类，使应用程序能够按集合所包含对象的类型决定的顺序存储对象。例如，如果集合包含字符串等字母数字对象，则集合应根据计算机的排序序列对对象进行排序；如果集合包含整数等数值对象，则集合应按数值对对象进行排序。

定义集合类时，你不希望限制其可以持有的对象类型（对象甚至可以是类或结构类型），因此你不知道如何对这些对象进行排序。问题是，如何在集合类中提供一个方法来对编写集合类时类型未知的对象进行排序？乍一看，此问题似乎与第 12 章“使用继承”中描述的 ToString 问题类似，可以通过声明集合类的子类可以重写的虚方法来解决。然而，情况并非如此。集合类与其持有的对象之间通常不存在任何继承关系，因此虚方法用处不大。稍加思考可知，问题在于集合中对象的排序方式取决于对象本身的类型，而不取决于集合。因此，解决方案是要求所有对象都提供一个类似于此处所示的 `CompareTo` 方法，以便集合可以调用该方法，从而比较这些对象：

```
int CompareTo(object obj)
{
    // return 0 if this instance is equal to obj
    // return < 0 if this instance is less than obj
    // return > 0 if this instance is greater than obj
    ...
}
```

集合类可以利用此方法对其包含的对象进行排序。

你可以为可收集对象定义一个包含 `CompareTo` 方法的接口，并指定集合类只能收集实现此接口的类。在这方面，接口类似于合同。如果类实现接口，则接口保证该类包含接口中指定的所有方法。此机制确保你能够在集合中的所有对象上调用 `CompareTo` 方法并对其进行排序。

接口使你能够真正将“什么”与“如何”分开。接口仅告诉你方法的名称、返回类型和参数。方法具体如何实现不是接口关心的问题。接口描述类应实现的功能，但不描述如何实现此功能。

### 定义接口

要定义接口，请使用 `interface` 关键字，而不是 `class` 或 `struct` 关键字。在接口内，声明方法与在类或结构中完全相同，只不过永远不指定访问修饰符（`public`、`private` 或 `protected`），并将方法体替换为分号。示例如下：

```
interface IComparable
{
    int CompareTo(object obj);
}
```





> 提示 Microsoft .NET Framework 文档建议你将接口名称以大写字母 I 开头。这一惯例是 C# 中匈牙利命名法的最后残留。顺便说一下，System 命名空间已经定义了上面所示的 IComparable 接口。

## 实现接口

要实现接口，你需要声明一个继承自该接口并实现接口所指定所有方法的类或结构。例如，假设你正在定义第 12 章中描述的 Mammal 层次结构，但你需要指定陆生哺乳动物提供一个名为 NumberOfLegs 的方法，该方法返回一个 int，即哺乳动物的腿的数量。（海生哺乳动物不实现此接口。）你可以按如下方式定义包含此方法的 ILandBound 接口：

```
interface ILandBound
{
    int NumberOfLegs();
}
```

然后你可以在 Horse 类中实现此接口。你继承自该接口，并提供接口所定义的每个方法的实现。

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

实现接口时，必须确保每个方法都与其对应的接口方法完全匹配，遵循以下规则：

- 方法名称和返回类型必须完全匹配。
- 任何参数（包括 ref 和 out 关键字修饰符）必须完全匹配。
- 方法名称前加上接口名称。这称为显式接口实现，是值得培养的好习惯。
- 实现接口的所有方法都必须是公共可访问的。但是，如果你使用显式接口实现，则方法不应带有访问修饰符。

如果接口定义与其声明的实现之间存在任何差异，该类将无法编译。

一个类可以同时扩展另一个类并实现一个接口。在这种情况下，C# 不会像 Java 那样使用特定关键字来表示基类和接口。相反，C# 使用位置表示法。首先命名基类，后跟逗号，然后是接口。以下示例将 Horse 定义为一个既是 Mammal 又另外实现 ILandBound 接口的类：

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

## 通过接口引用类

与使用定义为层次结构中更高层类的变量来引用对象的方式相同，你可以使用定义为其实现的接口的变量来引用对象。沿用前面的示例，你可以使用 ILandBound 变量来引用 Horse 对象，如下所示：

```
Horse myHorse = new Horse(...);
ILandBound iMyHorse = myHorse; // legal
```

之所以可行，是因为所有马都是陆生哺乳动物，但反之不成立，你不能在不先进行强制转换以验证其确实引用的是 Horse 对象而非其他碰巧实现 ILandBound 接口的类的情况下，将 ILandBound 对象赋值给 Horse 变量。

通过接口引用对象的技术很有用，因为它使你能够定义可以接受不同类型作为参数的方法，只要这些类型实现了指定的接口即可。例如，此处所示的 FindLandSpeed 方法可以接受任何实现 ILandBound 接口的参数：

```
int FindLandSpeed(ILandBound iLandBoundMammal)
{
    ...
}
```

请注意，通过接口引用对象时，只能调用通过接口可见的方法。

## 使用多个接口

一个类最多只能有一个基类，但可以实现无限数量的接口。类仍必须实现其从所有接口继承的所有方法。

如果接口、结构或类从多个接口继承，则使用逗号分隔的列表来编写这些接口。如果类也有基类，则接口列在基类之后。例如，假设你定义了另一个名为 IGrazable 的接口，其中包含所有食草动物的 ChewGrass 方法。你可以这样定义 Horse 类：

```
class Horse : Mammal, ILandBound, IGrazable
{
    ...
}
```

## 显式实现接口

迄今为止你所看到的示例展示了隐式实现接口的类。如果你修订 ILandBound 接口和 Horse 类（如下所示），虽然 Horse 类实现了 ILandBound 接口，但 Horse 类中 NumberOfLegs 方法的实现中没有任何内容表明它属于 ILandBound 接口：

```
interface ILandBound
{
    int NumberOfLegs();
}

class Horse : ILandBound
{
    ...
    public int NumberOfLegs()
    {
        return 4;
    }
}
```

在简单情况下这可能不是问题，但假设 Horse 类实现了多个接口。没有什么能阻止多个接口指定同名方法，尽管它们可能具有不同的语义。例如，假设你想要实现一个基于马车的运输系统。漫长的旅程可能会被分解为几个阶段，或称为“程段”。如果你想跟踪每匹马拉车拉了多少个程段，你可以定义以下接口：

```
interface IJourney
{
    int NumberOfLegs();
}
```

现在，如果你在 Horse 类中实现此接口，你会遇到一个有趣的问题：

```csharp
class Horse : ILandBound, IJourney
{
    ...
    public int NumberOfLegs()
    {
        return 4;
    }
}
```

这是合法代码，但马是有四条腿，还是拉车拉了四个行程段？就 C# 而言，答案是两者都是！默认情况下，C# 不区分方法实现的是哪个接口，因此同一个方法实际上实现了两个接口。

为了解决此问题并消除哪个方法属于哪个接口实现的歧义，你可以显式实现接口。为此，你在实现方法时指定该方法属于哪个接口，如下所示：

```csharp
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

现在你可以看到，马有四条腿，并且拉车拉了三个行程段。

除了在方法名称前加上接口名称之外，这种语法还有一个微妙的区别；方法未标记为 public。你不能为显式接口实现的一部分方法指定保护级别。这会导致另一个有趣的现象。如果你在代码中创建一个 Horse 变量，则实际上无法调用任何一个 NumberOfLegs 方法，因为它们不可见。就 Horse 类而言，它们都是私有的。事实上，这很合理。如果这些方法通过 Horse 类可见，那么以下代码实际上会调用哪个方法——是 ILandBound 接口的方法还是 IJourney 接口的方法？

```csharp
Horse horse = new Horse();
...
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

我建议在可能的情况下显式实现接口。

## 接口限制

需要记住的核心思想是，接口从不包含任何实现。以下限制是这一思想的自然结果：

- 不允许在接口中定义任何字段，甚至包括静态字段。字段是类或结构的实现细节。
- 不允许在接口中定义任何构造函数。构造函数也被视为类或结构的实现细节。
- 不允许在接口中定义析构函数。析构函数包含用于销毁对象实例的语句。（析构函数在第 14 章“使用垃圾回收和资源管理”中描述。）
- 不能为任何方法指定访问修饰符。接口中的所有方法均隐式为 public。
- 不能在接口内嵌套任何类型（如枚举、结构、类或接口）。
- 接口不允许从结构或类继承，尽管接口可以从另一个接口继承。结构和类包含实现；如果允许接口从其中任何一个继承，它将继承一些实现。

## 定义和使用接口

在以下练习中，你将定义并实现构成简单图形绘图包一部分的接口。你将定义名为 IDraw 和 IColor 的两个接口，并定义实现它们的类。每个类将定义一个可以在画布上绘制的形状，该画布使你能够绘制线条、文本和形状。（画布是一个 WPF 控件，使你能够绘制线条、文本和形状。）





IDraw 接口定义了以下方法：

- SetLocation 此方法可让你指定形状在画布上的位置，作为 X 和 Y 坐标。

- Draw 此方法实际上会在画布上使用 SetLocation 方法指定的位置绘制形状。

IColor 接口定义了以下方法：

- SetColor 此方法可让你指定形状的颜色。当形状在画布上绘制时，它将以这种颜色显示。

## 定义 IDraw 和 IColor 接口

- 1. 如果 Microsoft Visual Studio 2010 未在运行，请启动它。

- 2. 打开 Drawing 项目，该项目位于你的文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter 13\Drawing 文件夹中。

Drawing 项目是一个 WPF 应用程序。它包含一个名为 DrawingPad 的 WPF 窗体。此窗体包含一个名为 drawingCanvas 的画布控件。你将使用此窗体和画布来测试你的代码。

- 3. 在“项目”菜单上，单击“添加新项”。

将出现“添加新项 – Drawing”对话框。

- 4. 在“添加新项 – Drawing”对话框的左侧窗格中，单击 Visual C#。如果你使用的是 Visual Studio 2010 Professional 或 Visual Studio 2010 Standard，请单击 Code。（Visual C# 2010 Express 的模板较少，且不以与 Visual Studio 相同的方式将其分组。）在中间窗格中，单击 Interface 模板。在 Name 文本框中，键入 IDraw.cs，然后单击 Add。

Visual Studio 将创建 IDraw.cs 文件并将其添加到你的项目中。IDraw.cs 文件将出现在“代码和文本编辑器”窗口中。它应如下所示：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Drawing
{
    interface IDraw
    {
    }
}
```

- 5. 在 IDraw.cs 文件中，将以下 using 语句添加到文件顶部的列表中：

using System.Windows.Controls;

你将在此接口中引用 Canvas 类。Canvas 类位于 System.Windows.Controls 命名空间中。

- 6. 将此处显示的方法添加到 IDraw 接口中：

interface IDraw
{
    void SetLocation(int xCoord, int yCoord);
    void Draw(Canvas canvas);
}

- 7. 在“项目”菜单上，再次单击“添加新项”。

- 8. 在“添加新项 – Drawing”对话框的中间窗格中，单击 Interface 模板。在 Name 文本框中，键入 IColor.cs，然后单击 Add。

Visual Studio 将创建 IColor.cs 文件并将其添加到你的项目中。IColor.cs 文件将出现在“代码和文本编辑器”窗口中。

- 9. 在 IColor.cs 文件中，将以下 using 语句添加到文件顶部的列表中：

using System.Windows.Media;

你将在此接口中引用 Color 类，该类位于 System.Windows.Media 命名空间中。

- 10. 将以下方法添加到 IColor 接口定义中：

interface IColor
{
    void SetColor(Color color);
}

你现在已定义 IDraw 和 IColor 接口。下一步是创建实现它们的一些类。在以下练习中，你将创建两个名为 Square 和 Circle 的新形状类。这些类将实现这两个接口。

## 创建 Square 和 Circle 类，并实现接口

- 1. 在“项目”菜单上，单击“添加类”。

- 2. 在“添加新项 – Drawing”对话框中，验证中间窗格中是否选中了 Class 模板，在 Name 文本框中键入 Square.cs，然后单击 Add。

Visual Studio 将创建 Square.cs 文件并在“代码和文本编辑器”窗口中显示它。

- 3. 将以下 using 语句添加到 Square.cs 文件顶部的列表中：

```
using System.Windows;
using System.Windows.Media;
using System.Windows.Shapes;
using System.Windows.Controls;
```

- 4. 修改 Square 类的定义，使其实现 IDraw 和 IColor 接口，如下所示：

```
class Square : IDraw, IColor
{
}
```

- 5. 将以下私有变量添加到 Square 类中。这些变量将保存 Square 对象在画布上的位置和大小。Rectangle 类是位于 System.Windows.Shapes 命名空间中的 WPF 类。你将使用此类来绘制正方形：

```
class Square : IDraw, IColor
{
    private int sideLength;
    private int locX = 0, locY = 0;
    private Rectangle rect = null;
}
```

- 6. 将以下构造函数添加到 Square 类中。此构造函数初始化 sideLength 字段并指定正方形每条边的长度。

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

- 7. 在 Square 类的定义中，右键单击 IDraw 接口。将出现快捷菜单。在快捷菜单中，指向“实现接口”，然后单击“显式实现接口”，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_293_0.png)

此功能会导致 Visual Studio 为 IDraw 接口中的方法生成默认实现。如果你愿意，也可以手动将方法添加到 Square 类中。以下示例显示了 Visual Studio 生成的代码：

```
void IDraw.SetLocation(int xCoord, int yCoord)
{
    throw new NotImplementedException();
}

void IDraw.Draw(Canvas canvas)
{
    throw new NotImplementedException();
}
```

这些方法当前均会引发 NotImplementedException 异常。你需要使用自己的代码替换这些方法的主体。

- 8. 在 SetLocation 方法中，使用此处显示的语句替换现有代码。此代码将通过参数传递的值存储在 Square 对象的 locX 和 locY 字段中。

```
void IDraw.SetLocation(int xCoord, int yCoord)
{
    this.locX = xCoord;
    this.locY = yCoord;
}
```

- 9. 使用此处显示的语句替换 Draw 方法中的代码：

```
void IDraw.Draw(Canvas canvas)
{
    if (this.rect != null)
    {
        canvas.Children.Remove(this.rect);
    }
    else
    {
        this.rect = new Rectangle();
    }

    this.rect.Height = this.sideLength;
    this.rect.Width = this.sideLength;
    Canvas.SetTop(this.rect, this.locY);
    Canvas.SetLeft(this.rect, this.locX);
    canvas.Children.Add(rect);
}
```

此方法通过在画布上绘制 Rectangle 形状来呈现 Square 对象。（正方形只是一个四条边长度相同的矩形。）如果之前已绘制过 Rectangle（可能位于不同位置且颜色不同），则将其从画布中移除。Rectangle 的高度和宽度是使用 sideLength 字段的值设置的。Rectangle 在画布上的位置是使用 Canvas 类的静态 SetTop 和 SetLeft 方法设置的，然后将 Rectangle 添加到画布中。（这会使其显示出来。）

- 10. 将 IColor 接口中的 SetColor 方法添加到 Square 类中，如下所示：

```
void IColor.SetColor(Color color)
{
    if (rect != null)
    {
        SolidColorBrush brush = new SolidColorBrush(color);
        rect.Fill = brush;
    }
}
```

此方法检查 Square 对象是否已实际显示。（如果尚未呈现，rect 字段将为 null）。该代码使用 SolidColorBrush 对象将指定颜色设置为 rect 字段的 Fill 属性。（SolidColorBrush 类的详细信息超出了本讨论的范围。）

- 11. 在“项目”菜单上，单击“添加新项”。在“添加新项 – Drawing”对话框中，在 Name 文本框中键入 Circle.cs，然后单击 Add。

Visual Studio 将创建 Circle.cs 文件并在“代码和文本编辑器”窗口中显示它。

- 12. 将以下 using 语句添加到 Circle.cs 文件顶部的列表中：

```
using System.Windows;
using System.Windows.Media;
using System.Windows.Shapes;
using System.Windows.Controls;
```

- 13. 修改 Circle 类的定义，使其实现 IDraw 和 IColor 接口，如下所示：

```
class Circle : IDraw, IColor
{
}
```

- 14. 将以下私有变量添加到 Circle 类中。这些变量将保存 Circle 对象在画布上的位置和大小。Ellipse 类是另一个 WPF 类，你将使用它来绘制圆形。

```
class Circle : IDraw, IColor
{
    private int radius;
    private int locX = 0, locY = 0;
    private Ellipse circle = null;
}
```

- 15. 将以下构造函数添加到 Circle 类中。此构造函数初始化 radius 字段。

```
class Circle : IDraw, IColor
{
    ...
    public Circle(int radius)
    {
        this.radius = radius;
    }
}
```

- 16. 将以下 SetLocation 方法添加到 Circle 类中。此方法实现 IDraw 接口的一部分，代码与 Square 类中的代码完全相同。

```
void IDraw.SetLocation(int xCoord, int yCoord)
{
    this.locX = xCoord;
    this.locY = yCoord;
}
```





17. 将下面所示的 Draw 方法添加到 Circle 类中。此方法也是 IDraw 接口的一部分。

```
void IDraw.Draw(Canvas canvas)
{
    if (this.circle != null)
    {
        canvas.Children.Remove(this.circle);
    }
    else
    {
        this.circle = new Ellipse();
    }

    this.circle.Height = this.radius;
    this.circle.Width = this.radius;
    Canvas.SetTop(this.circle, this.locY);
    Canvas.SetLeft(this.circle, this.locX);
    canvas.Children.Add(this.circle);
}
```

此方法与 Square 类中的 Draw 方法类似，不同之处在于它通过在画布上绘制 Ellipse 形状来呈现 Circle 对象。（圆是宽度和高度相同的椭圆。）

18. 将 SetColor 方法添加到 Circle 类中。此方法是 IColor 接口的一部分。与之前一样，此方法与 Square 类中的方法类似。

```
void IColor.SetColor(Color color)
{
    if (circle != null)
    {
        SolidColorBrush brush = new SolidColorBrush(color);
        circle.Fill = brush;
    }
}
```

您已完成 Square 和 Circle 类。现在可以使用 WPF 窗体来测试它们。

## 测试 Square 和 Circle 类

- 1. 在设计视图窗口中显示 DrawingPad.xaml 文件。

- 2. 单击 WPF 窗体中间的阴影区域。

  窗体的阴影区域是 Canvas 对象，此操作会将焦点设置到该对象。

- 3. 在“属性”窗口中，单击“事件”按钮。（此按钮有一个看起来像闪电的图标。）

- 4. 在事件列表中，找到 MouseLeftButtonDown 事件，然后双击它。

Visual Studio 为实现 WPF 窗体的 DrawingPadWindow 类创建了一个名为 drawingCanvas_MouseLeftButtonDown 的方法，并在“代码和文本编辑器”窗口中显示它。这是一个事件处理程序，当用户在画布上单击鼠标左键时运行。（您将在第 17 章“拦截程序流和处理事件”中了解更多有关事件处理程序的信息。）

- 5. 将显示为粗体的代码添加到 drawingCanvas_MouseLeftButtonDown 方法中：

```
private void drawingCanvas_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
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

此方法的 MouseButtonEventArgs 参数 e 提供了关于鼠标位置的有用信息。特别是，GetPosition 方法返回一个包含鼠标 X 和 Y 坐标的 Point 结构。您添加的代码创建一个新的 Square 对象。然后它检查以验证该对象是否实现了 IDraw 接口（这是良好的做法），并通过使用 IDraw 接口创建对该对象的引用。请记住，当您显式实现接口时，接口定义的方法只有通过创建对该接口的引用才可用。（SetLocation 和 Draw 方法是 Square 类私有的，并且仅通过 IDraw 接口可用。）然后代码将 Square 的位置设置为鼠标的位置。请注意，Point 结构中的 X 和 Y 坐标实际上是 double 值，因此此代码将它们强制转换为 int。然后代码调用 Draw 方法来显示 Square 对象。

- 6. 将以下显示为粗体的代码添加到 drawingCanvas_MouseLeftButtonDown 方法的末尾：

```
private void drawingCanvas_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    ...

    if (mySquare is IColor)
    {
        IColor colorSquare = mySquare;
        colorSquare.SetColor(Colors.BlueViolet);
    }
}
```

此代码测试 Square 类以验证它是否实现了 IColor 接口；如果是，它通过此接口创建对 Square 类的引用，并调用 SetColor 方法将 Square 对象的颜色设置为 Colors.BlueViolet。（Colors 枚举作为 .NET Framework 的一部分提供。）

> 重要 您必须在调用 SetColor 之前调用 Draw。这是因为 SetColor 方法仅在 Square 已呈现时才设置其颜色。如果在 Draw 之前调用 SetColor，颜色将不会被设置，Square 对象也不会出现。

- 7. 返回设计视图窗口中的 DrawingPad.xaml 文件，并单击窗体中间的 Canvas 对象。在“属性”窗口的事件列表中，双击 MouseRightButtonDown 事件。Visual Studio 会创建另一个名为 drawingCanvas_MouseRightButtonDown 的方法。当用户在画布上单击鼠标右键时，此方法将运行。

- 8. 将接下来显示为粗体的代码添加到 drawingCanvas_MouseRightButtonDown 方法中。此代码中的逻辑与处理鼠标左键的方法类似，不同之处在于它以 HotPink 显示 Circle 对象。

```
private void drawingCanvas_MouseRightButtonDown(object sender, MouseButtonEventArgs e)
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

- 9. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。

- 10. 当 Drawing Pad 窗口出现时，在窗口中任意位置左键单击。应该会出现一个紫色正方形。

- 11. 在窗口中任意位置右键单击。应该会出现一个粉色圆形。您可以单击鼠标左键和右键任意次数，每次单击都会在鼠标位置绘制一个正方形或圆形，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_299_0.png)

- 12. 关闭窗口并返回到 Visual Studio。

## 抽象类

您可以在前一节讨论的 ILandBound 和 IGrazable 接口中，根据要在 C# 应用程序中建模的哺乳动物类型数量，在许多不同的类中实现它们。在这种情况下，派生类的部分共享常见实现是非常常见的。例如，以下两类中的重复是显而易见的：

```
class Horse : Mammal, ILandBound, IGrazable
{
    ...
    void IGrazable.ChewGrass()
    {
        Console.WriteLine("Chewing grass");
        // code for chewing grass
    }
}

class Sheep : Mammal, ILandBound, IGrazable
{
    ...
    void IGrazable.ChewGrass()
    {
        Console.WriteLine("Chewing grass");
        // same code as horse for chewing grass
    }
}
```

代码中的重复是一个警告信号。如果可能，您应该重构代码以避免这种重复并降低任何维护成本。实现此重构的一种方法是将常见实现放入专门为此目的创建的新类中。实际上，您可以将新类插入到类层次结构中。例如：

```
class GrazingMammal : Mammal, IGrazable
{
    ...
    void IGrazable.ChewGrass()
    {
        Console.WriteLine("Chewing grass");
        // common code for chewing grass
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

这是一个不错的解决方案，但仍有一点不太对劲：您实际上可以创建 GrazingMammal 类的实例（Mammal 类也是如此）。这说不通。GrazingMammal 类的存在是为了提供常见的默认实现。其唯一目的是被继承。GrazingMammal 类是常见功能的抽象，而非其本身的实体。

要声明不允许创建类的实例，必须使用 abstract 关键字显式声明该类为抽象类。例如：

```
abstract class GrazingMammal : Mammal, IGrazable
{
    ...
}
```

如果尝试实例化 GrazingMammal 对象，代码将无法编译：

```
GrazingMammal myGrazingMammal = new GrazingMammal(...); // illegal
```

## 抽象方法

抽象类可以包含抽象方法。抽象方法在原则上与虚方法（您在第 12 章中遇到过）类似，不同之处在于它不包含方法体。





派生类 *必须* 重写此方法。以下示例将 *GrazingMammal* 类中的 *DigestGrass* 方法定义为抽象方法：食草哺乳动物必须使用相同的代码来咀嚼草料，但它们必须提供 *DigestGrass* 方法的自己的实现。如果在抽象类中提供默认实现没有意义，并且你想确保继承类为该方法提供自己的实现，那么抽象方法很有用。

```
abstract class GrazingMammal : Mammal, IGrazable
{
    abstract void DigestGrass();
    ...
}
```

## 密封类

使用继承并不总是容易，需要预先考虑。如果你创建一个接口或抽象类，你就是在明知将来会被继承的情况下编写代码。问题是，预测未来是一件困难的事情。通过实践和经验，你可以培养创建灵活、易于使用的接口、抽象类和类层次结构的技能，但这需要付出努力，并且你还需要对所建模的问题有扎实的理解。换句话说，除非你有意设计一个类并打算将其用作基类，否则它作为基类的功能表现非常好的可能性极低。C# 允许你使用 *sealed* 关键字来防止类被用作基类，如果你决定不应该这样做。例如：

```
sealed class Horse : GrazingMammal, ILandBound
{
    ...
}
```

如果任何类尝试将 *Horse* 用作基类，将生成编译时错误。请注意，密封类不能声明任何虚方法，且抽象类不能被密封。

**注意** 结构是隐式密封的。你永远不能从结构派生。

## 密封方法

你也可以使用 *sealed* 关键字来声明非密封类中的某个方法是密封的。这意味着派生类随后不能重写该密封方法。你只能密封重写方法，并将方法声明为 sealed override，这意味着你不能密封直接实现接口中方法的方法。（你不能重写直接从接口继承的方法，只能从类继承。）你可以这样理解 interface、virtual、override 和 sealed 关键字：

- 接口引入方法的名称。
- 虚方法是方法的第一个实现。
- 重写方法是方法的另一个实现。
- 密封方法是方法的最后一个实现。

## 实现和使用抽象类

以下练习使用抽象类来整理你在上一个练习中开发的部分代码。Square 和 Circle 类包含大量重复代码。将这些代码提取到名为 DrawingShape 的抽象类中是合理的，因为这将简化未来对 Square 和 Circle 类的维护。

### 创建 DrawingShape 抽象类

- 1. 返回 Visual Studio 中的 Drawing 项目。

> 注意 上一个练习的完成副本可在你的文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step(Chapter 13)\Drawing Using Interfaces - Complete 文件夹中的 Drawing 项目找到。

- 2. 在“项目”菜单上，单击“添加类”。将出现“添加新项目 – Drawing”对话框。

- 3. 在“名称”文本框中，键入 DrawingShape.cs，然后单击“添加”。Visual Studio 将创建文件并在“代码和文本编辑器”窗口中显示它。

- 4. 在 DrawingShape.cs 文件中，将以下 using 语句添加到顶部的列表中：

```
using System.Windows;
using System.Windows.Media;
using System.Windows.Shapes;
using System.Windows.Controls;
```

- 5. 此类的目的是包含 Circle 和 Square 类共有的代码。程序不应能够直接实例化 DrawingShape 对象。修改 DrawingShape 类的定义，并将其声明为 abstract，如下面粗体所示：

```
abstract class DrawingShape
{
}
```

- 6. 将下面粗体所示的私有变量添加到 DrawingShape 类中：

```
abstract class DrawingShape
{
 protected int size;
 protected int locX = 0, locY = 0;
 protected Shape shape = null;
}
```

Square 和 Circle 类都使用 locX 和 locY 字段来指定对象在画布上的位置，因此你可以将这些字段移动到抽象类中。同样，Square 和 Circle 类都使用一个字段来指示对象呈现时的大小；尽管在每个类中名称不同（sideLength 和 radius），但从语义上讲，该字段在两个类中执行相同的任务。“size”名称是对该字段用途的良好抽象。

在内部，Square 类使用 Rectangle 对象在画布上呈现自身，而 Circle 类使用 Ellipse 对象。这两个类都属于基于 .NET Framework 中抽象类 Shape 的层次结构。DrawingShape 类使用 Shape 字段来表示这两种类型。

- 7. 将以下构造函数添加到 DrawingShape 类中：

```
public DrawingShape(int size)
{
 this.size = size;
}
```

此代码初始化 DrawingShape 对象中的 size 字段。

- 8. 将 SetLocation 和 SetColor 方法添加到 DrawingShape 类中，如下面粗体所示。这些方法提供由所有从 DrawingShape 类派生的类继承的实现。请注意，它们未标记为 virtual，且不希望派生类重写它们。此外，DrawingShape 类未声明实现 IDraw 或 IColor 接口（接口实现是 Square 和 Circle 类的功能，而非此抽象类的功能），因此这些方法仅声明为 public。

```
abstract class DrawingShape
{
 ...
 public void SetLocation(int xCoord, int yCoord)
 {
 this.locX = xCoord;
 this.locY = yCoord;
 }
}
```

```
public void SetColor(Color color)
{
    if (shape != null)
    {
        SolidColorBrush brush = new SolidColorBrush(color);
        shape.Fill = brush;
    }
}
```

- 9. 将 Draw 方法添加到 DrawingShape 类中。与前面的方法不同，此方法声明为 virtual，任何派生类都应重写它以扩展功能。此方法中的代码验证 shape 字段不为 null，然后将其绘制在画布上。继承此方法的类必须提供自己的代码来实例化 shape 对象。（请记住，Square 类创建 Rectangle 对象，而 Circle 类创建 Ellipse 对象。）

```
abstract class DrawingShape
{
    ...
    public virtual void Draw(Canvas canvas)
    {
        if (this.shape == null)
        {
            throw new ApplicationException("Shape is null");
        }
        this.shape.Height = this.size;
        this.shape.Width = this.size;
        Canvas.SetTop(this.shape, this.locY);
        Canvas.SetLeft(this.shape, this.locX);
        canvas.Children.Add(shape);
    }
}
```

你现在已完成 DrawingShape 抽象类。下一步是更改 Square 和 Circle 类，使其继承自此类，并从 Square 和 Circle 类中删除重复代码。

### 修改 Square 和 Circle 类以继承自 DrawingShape 类

- 1. 在“代码和文本编辑器”窗口中显示 Square 类的代码。修改 Square 类的定义，使其继承自 DrawingShape 类并实现 IDraw 和 IColor 接口。

```
class Square : DrawingShape, IDraw, IColor
{
    ...
}
```

请注意，必须在任何接口之前指定 `Square` 类继承的类。

- 2. 在 `Square` 类中，删除 `sideLength`、`rect`、`locX` 和 `locY` 字段的定义。

- 3. 使用以下代码替换现有构造函数，该代码调用基类中的构造函数。请注意，此构造函数的主体为空，因为基类构造函数执行所需的所有初始化。

```
class Square : DrawingShape, IDraw, IColor
{
    public Square(int sideLength) : base(sideLength)
    {
    }
    ...
}
```

- 4. 从 `Square` 类中删除 `SetLocation` 和 `SetColor` 方法。`DrawingShape` 类现在提供这些方法的实现。

- 5. 修改 `Draw` 方法的定义。将其声明为 `public override`，并删除对 `IDraw` 接口的引用。同样，`DrawingShape` 类已为此方法提供基础功能，但你将使用 `Square` 类所需的特定代码对其进行扩展。

```
public override void Draw(Canvas canvas)
{
    ...
}
```

- 6. 使用下面粗体所示的代码替换 `Draw` 方法的主体。这些语句将从 `DrawingShape` 类继承的 `shape` 字段实例化为 `Rectangle` 类的新实例（如果尚未实例化），然后调用 `DrawingShape` 类中的 `Draw` 方法。

```
public override void Draw(Canvas canvas)
{
    if (this.shape == null)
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

- 7. 对 `Circle` 类重复步骤 2 到 6，但构造函数应命名为 `Circle` 并带有一个名为 `radius` 的参数，并且在 `Draw` 方法中你应


将 shape 字段实例化为新的 Ellipse 对象。Circle 类的完整代码应如下所示：

```
class Circle : DrawingShape, IDraw, IColor
{
    public Circle(int radius) : base(radius)
    {
    }

    public override void Draw(Canvas canvas)
    {
        if (this.shape != null)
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

- 8. 在“调试”菜单上，单击“启动但不调试”。当“绘图垫”窗口出现时，验证当你在窗口中左键单击时会出现 Square 对象，当你在窗口中右键单击时会出现 Circle 对象。

- 9. 关闭“绘图垫”窗口，然后返回到 Visual Studio。

在本章中，你已了解如何定义和实现接口及抽象类。下表总结了在为接口和类定义方法时，各种有效（是）、无效（否）和必需（必需）关键字组合。

| 关键字 | 接口 | 抽象类 | 类 | 密封类 | 结构体 |
|---|---|---|---|---|---|
| abstract | 否 | 是 | 否 | 否 | 否 |
| new | 是¹ | 是 | 是 | 是 | 否² |
| override | 否 | 是 | 是 | 是 | 否³ |
| private | 否 | 是 | 是 | 是 | 是 |
| protected | 否 | 是 | 是 | 是 | 否⁴ |
| public | 否 | 是 | 是 | 是 | 是 |
| sealed | 否 | 是 | 是 | 必需 | 否 |
| virtual | 否 | 是 | 是 | 否 | 否 |

¹ 接口可以扩展另一个接口，并引入具有相同签名的新方法。
² 结构体隐式派生自 System.Object，其中包含结构体可以隐藏的方法。
³ 结构体隐式派生自 System.Object，其中不包含虚方法。
⁴ 结构体是隐式密封的，不能被派生。

- 如果你想继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 14 章。
- 如果你想现在退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到“保存”对话框，单击“是”并保存项目。

## 第 13 章速查

| 要 | 执行操作 |
|---|---|
| 声明接口 | 使用 `interface` 关键字。例如：<br>interface IDemo<br>{<br>    string Name();<br>    string Description();<br>}<br> |
| 实现接口 | 使用与类继承相同的语法声明类，然后实现接口的所有成员函数。例如：<br>class Test : IDemo<br>{<br>    public string IDemo.Name()<br>    {<br>        ...<br>    }<br>    public string IDemo.Description()<br>    {<br>        ...<br>    }<br>}<br> |
| 创建仅可用作基类且包含抽象方法的抽象类 | 使用 `abstract` 关键字声明类。对于每个抽象方法，使用 `abstract` 关键字声明方法且不带方法体。例如：<br>abstract class GrazingMammal<br>{<br>    abstract void DigestGrass();<br>    ...<br>}<br> |
| 创建不可用作基类的密封类 | 使用 `sealed` 关键字声明类。例如：<br>sealed class Horse<br>{<br>    ...<br>}<br> |

## 第 14 章

### 使用垃圾回收和资源管理

完成本章后，你将能够：

- 通过使用垃圾回收来管理系统资源。
- 通过使用析构函数编写在对象被终结时运行的代码。
- 通过编写 try/finally 语句，以异常安全的方式在已知时间点释放资源。
- 通过编写 using 语句，以异常安全的方式在已知时间点释放资源。

你在前面的章节中已了解如何创建变量和对象，并且应当理解在创建变量和对象时内存是如何分配的。（以防你不记得，值类型在栈上创建，引用类型从堆中分配内存。）计算机的内存不是无限的，因此当变量或对象不再需要时，必须回收内存。值类型在超出作用域时会被销毁并回收其内存。这是简单的部分。引用类型呢？你使用 new 关键字创建对象，但对象如何以及何时被销毁？本章正是要讨论这个问题。

### 对象的生存期

首先，让我们回顾一下创建对象时会发生什么。

你使用 new 运算符创建对象。下面的示例创建你在第 13 章“创建接口和定义抽象类”中遇到的 Square 类的新实例：

```
Square mySquare = new Square(); // Square is a reference type
```

从你的角度来看，new 操作是原子的，但实际上，对象创建是一个两阶段过程：

- 1. new 操作从堆中分配一块原始内存。你无法控制对象创建的这一阶段。
- 2. new 操作将原始内存块转换为对象；它必须初始化对象。你可以通过使用构造函数来控制这一阶段。

> **注意** C++ 程序员应注意，在 C# 中，你不能重载 `new` 以控制分配。

创建对象后，你可以使用点运算符 (.) 访问其成员。例如，`Square` 类包含一个名为 `Draw` 的方法，你可以运行它：

```
mySquare.Draw();
```

> **注意** 此代码基于 `Square` 类的版本，该版本继承自 `DrawingShape` 抽象类且未显式实现 `IDraw` 接口。有关详细信息，请返回第 13 章查看。

你可以让其他引用变量引用同一个对象：

```
Square referenceToMySquare = mySquare;
```

你可以创建多少个对对象的引用？随你便！这会影响对象的生存期。运行时必须跟踪所有这些引用。如果变量 `mySquare` 消失（超出作用域），其他变量（如 `referenceToMySquare`）可能仍然存在。对象的生存期不能绑定到特定的引用变量。只有当对它的 *所有* 引用都消失时，才能销毁对象并回收其内存。

与对象创建一样，对象销毁也是一个两阶段过程。销毁的两个阶段正好镜像创建的两个阶段：

- 1. 运行时必须执行一些清理工作。你可以通过编写析构函数来控制此过程。
- 2. 运行时必须将先前属于对象的内存返回到堆中；对象所占用的内存必须被释放。你无法控制此阶段。

销毁对象并将内存返回到堆的过程称为 *垃圾回收*。

> **注意** C++ 程序员应注意，C# 没有 delete 运算符。运行时控制对象何时被销毁。

### 编写析构函数

你可以使用析构函数在对象被垃圾回收时执行所需的任何清理工作。析构函数是一种特殊方法，有点像构造函数，只不过运行时会在对象的最后一个引用消失后调用它。编写析构函数的语法是波浪号 (~) 后跟类名。例如，下面是一个简单的类，它在构造函数中递增静态变量、在析构函数中递减同一静态变量，以此来统计现有实例的数量：

```
class Tally
{
    public Tally()
    {
        this.instanceCount++;
    }

    ~Tally()
    {
        this.instanceCount--;
    }

    public static int InstanceCount()
    {
        return this.instanceCount;
    }

    ...

    private static int instanceCount = 0;
}
```

析构函数有一些非常重要的限制：

- 析构函数仅适用于引用类型。你不能在值类型（如 struct）中声明析构函数。

```
struct Tally
{
    ~Tally() { ... } // compile-time error
}
```

- 你不能为析构函数指定访问修饰符（如 public）。你永远不会在自己的代码中调用析构函数——运行时的一部分（即垃圾回收器）会为你执行此操作。

```
public ~Tally() { ... } // compile-time error
```

- 析构函数不能接受任何参数。同样，这是因为你永远不会自己调用析构函数。

```
~Tally(int parameter) { ... } // compile-time error
```

在内部，C# 编译器会自动将析构函数转换为 Object.Finalize 方法的重写。编译器将以下析构函数转换为：

```
class Tally
{
    ~Tally() { // your code goes here }
}
```




如下：

```
class Tally
{
    protected override void Finalize()
    {
        try { // your code goes here }
        finally { base.Finalize(); }
    }
}
```

编译器生成的 Finalize 方法将析构函数体放在 try 块内，随后是一个调用基类 Finalize 方法的 finally 块。（try 和 finally 关键字在第 6 章“管理错误和异常”中有描述。）这确保了析构函数始终会调用其基类析构函数，即使在析构函数代码中发生异常也是如此。

重要的是要明白，只有编译器可以进行这种转换。你不能编写自己的方法来重写 Finalize，也不能自己调用 Finalize。

## 为什么使用垃圾回收器？

你现在应该明白，使用 C# 代码永远无法亲自销毁对象。根本没有这样的语法。运行时会为你完成此操作，C# 设计者决定阻止你这样做是有充分理由的。如果销毁对象是你的责任，迟早会出现以下情况之一：

- 你可能会忘记销毁对象。这意味着对象的析构函数（如果有的话）不会运行，清理工作不会发生，内存也不会释放回堆。你很容易就会耗尽内存。
- 你可能会尝试销毁一个活动对象。请记住，对象是通过引用访问的。如果一个类持有已销毁对象的引用，那将是一个悬空引用。悬空引用最终可能指向未使用的内存，或者可能指向同一块内存中的完全不同的对象。无论哪种情况，使用悬空引用的结果最好是未定义的，最坏则是安全风险。一切都不可预期。
- 你可能会尝试多次销毁同一个对象。这可能是灾难性的，也可能不是，这取决于析构函数中的代码。

在 C# 这样的语言中，这些问题是不可接受的，C# 将健壮性和安全性列为高优先级的设计目标。相反，垃圾回收器负责为你销毁对象。垃圾回收器做出以下保证：

- 每个对象都会被销毁，并且其析构函数会被运行。当程序结束时，所有未处理的对象都会被销毁。
- 每个对象都会被销毁恰好一次。
- 每个对象只会在变为不可达时才被销毁——也就是说，当运行你应用程序的进程中不存在指向该对象的引用时。

这些保证非常有用，使你（程序员）摆脱了容易出错的繁琐家务工作。它们让你能够专注于程序本身的逻辑，并提高生产力。

垃圾回收何时发生？这似乎是一个奇怪的问题。毕竟，垃圾回收当然会在对象不再需要时发生。确实如此，但不一定会立即发生。垃圾回收可能是一个代价高昂的过程，因此运行时仅在需要时才回收垃圾（当它认为可用内存开始不足时），然后尽可能多地回收。进行几次大规模的内存清扫比进行大量小规模的除尘更高效！

> **注意** 你可以在程序中通过调用位于 `System` 命名空间的 GC 类的静态方法 `Collect` 来调用垃圾回收器。但是，除少数情况外，不建议这样做。`System.GC.Collect` 方法启动垃圾回收器，但该过程是异步运行的；`System.GC.Collect` 方法在返回之前不会等待垃圾回收完成，因此你仍然不知道你的对象是否已被销毁。让运行时决定何时回收垃圾最为合适！

垃圾回收器的一个特点是，你不知道，也不应依赖对象被销毁的顺序。需要理解的最后一点，或许也是最重要的一点：析构函数在对象被垃圾回收之前不会运行。如果你编写了一个析构函数，你知道它会被执行，但你不知道何时执行。因此，你绝不应该编写依赖于析构函数按特定顺序运行或在应用程序中特定时间点运行的代码。

## 垃圾回收器如何工作？

垃圾回收器在其自己的线程中运行，并且只能在特定时间执行——通常是当你的应用程序到达方法末尾时。在它运行期间，应用程序中运行的其他线程将暂时停止。这是因为垃圾回收器可能需要移动对象并更新对象引用；在对象使用期间，它无法执行此操作。

> **注意** 线程是应用程序中的一条独立执行路径。Windows 使用线程来使应用程序能够并发执行多个操作。

垃圾回收器采取的步骤如下：

- 1. 它构建所有可达对象的映射。它通过反复跟踪对象内部的引用字段来完成此操作。垃圾回收器非常仔细地构建此映射，并确保循环引用不会导致无限递归。不在此映射中的任何对象都被视为不可达。
- 2. 它检查不可达对象中是否有需要运行的析构函数（这一过程称为 *终结化*）。任何需要终结化的不可达对象都会被放入一个称为 *freachable 队列*（发音为“F-reachable”）的特殊队列中。
- 3. 它通过将 *可达* 对象向下移动堆来释放剩余不可达对象（那些不需要终结化的对象）的内存，从而对堆进行碎片整理并释放堆顶的内存。当垃圾回收器移动可达对象时，它也会更新指向该对象的任何引用。
- 4. 此时，它允许其他线程恢复。
- 5. 它通过自己的线程终结化需要终结化的不可达对象（现在位于 *freachable* 队列中）。

## 建议

编写包含析构函数的类会增加代码和垃圾回收过程的复杂性，并使程序运行得更慢。如果你的程序不包含任何析构函数，垃圾回收器就不需要将不可达对象放入 *freachable* 队列并对其进行终结化。显然，不做某事比做某事更快。因此，除非你真的需要，否则请尽量避免使用析构函数。例如，考虑改用 `using` 语句。（参见本章后面的“using 语句”部分。）

编写析构函数时需要非常小心。特别是，你需要意识到，如果你的析构函数调用其他对象，那些其他对象的析构函数可能已经由垃圾回收器调用过了。请记住，终结化的顺序不保证。因此，确保析构函数之间不相互依赖或重叠。（例如，不要有两个尝试释放同一资源的析构函数。）

## 资源管理

有时在析构函数中释放资源是不明智的；有些资源太宝贵，不能闲置等待任意长的时间，直到垃圾回收器实际释放它们。稀缺资源需要被释放，并且需要尽快释放。在这种情况下，你唯一的选择是亲自释放资源。你可以通过创建一个处置方法来实现这一点。处置方法是显式释放资源的方法。如果一个类具有处置方法，你可以调用它并控制资源何时被释放。

注意 处置方法一词指的是方法的目的而非其名称。处置方法可以使用任何有效的 C# 标识符来命名。

## 处置方法

实现处置方法的类示例是 System.IO 命名空间中的 TextReader 类。该类提供了一种从顺序输入流中读取字符的机制。TextReader 类包含一个名为 Close 的虚方法，用于关闭流。StreamReader 类（从流中读取字符，例如打开的文件）和 StringReader 类（从字符串中读取字符）都派生自 TextReader，并且都重写了 Close 方法。下面是一个使用 StreamReader 类从文件中读取文本行并将其显示在屏幕上的示例：

```
TextReader reader = new StreamReader(filename);
string line;
while ((line = reader.ReadLine()) != null)
{
    Console.WriteLine(line);
}
reader.Close();
```

ReadLine 方法将流中的下一行文本读入字符串。如果流中没有剩余内容，ReadLine 方法返回 null。在使用完 reader 后调用 Close 很重要，以释放文件句柄和相关资源。但是，此示例存在一个问题：它不是异常安全的。如果对 ReadLine 或 WriteLine 的调用抛出异常，Close 的调用将不会发生；它会被跳过。如果这种情况发生得足够频繁，你将耗尽文件句柄，无法再打开任何文件。

## 异常安全的处置

确保处置方法（例如 Close）始终被调用（无论是否有异常）的一种方法是，在 finally 块内调用处置方法。下面是使用此技术编写的前一个示例：

```
TextReader reader = new StreamReader(filename);
try
{
    string line;
    while ((line = reader.ReadLine()) != null)
```





{
    Console.WriteLine(line);
}
}
finally
{
    reader.Close();
}

像这样使用 finally 块虽然可行，但存在多个缺点，使其远非理想方案：

- 如果需要释放多个资源，它很快就会变得难以管理。（你最终会得到嵌套的 try 和 finally 块。）
- 在某些情况下，你可能需要修改代码。（例如，你可能需要重新排序资源引用的声明，记住将引用初始化为 null，并记住在 finally 块中检查引用是否不为 null。）
- 它无法为解决方案创建抽象。这意味着该解决方案难以理解，并且你必须在每个需要此功能的地方重复代码。
- 资源的引用在 finally 块之后仍保持在作用域内。这意味着你可能会在资源释放后意外尝试使用它。

using 语句旨在解决所有这些问题。

## using 语句

using 语句提供了一种控制资源生存期的简洁机制。你可以创建一个对象，当 using 语句块结束时，该对象将被销毁。

> **重要** 不要混淆本节所示的 using 语句与将命名空间引入作用域的 using 指令。遗憾的是，同一个关键字有两种不同的含义。

using 语句的语法如下：

```
using ( type variable = initialization )
{
    StatementBlock
}
```

以下是确保代码始终对 `TextReader` 调用 `Close` 的最佳方法：

```
using (TextReader reader = new StreamReader(filename))
{
    string line;
    while ((line = reader.ReadLine()) != null)
    {
        Console.WriteLine(line);
    }
}
```

这个 `using` 语句与以下转换完全等价：

```
{
    TextReader reader = new StreamReader(filename);
    try
    {
        string line;
        while ((line = reader.ReadLine()) != null)
        {
            Console.WriteLine(line);
        }
    }
    finally
    {
        if (reader != null)
        {
            ((IDisposable)reader).Dispose();
        }
    }
}
```

在 `using` 语句中声明的变量必须是实现 `IDisposable` 接口的类型。

**注意** `using` 语句为作用域目的引入了自己的块。这种安排意味着，在 `using` 语句中声明的变量会在嵌入语句结束时自动超出作用域，你不会意外尝试访问已释放的资源。

`IDisposable` 接口位于 `System` 命名空间中，仅包含一个名为 `Dispose` 的方法：

```
namespace System
{
    interface IDisposable
    {
        void Dispose();
    }
}
```

巧合的是，StreamReader 类实现了 IDisposable 接口，其 Dispose 方法会对流调用 Close。你可以使用 using 语句作为一种简洁、异常安全且可靠的方式，确保资源始终被释放。这种方法解决了手动 try/finally 方案中存在的所有问题。现在你拥有一个能够

- 在需要释放多个资源时表现良好。
- 不会扭曲程序代码的逻辑。
- 抽象化问题并避免重复。
- 具有可靠性。using 语句结束后，你不能再使用其中声明的变量（在此例中为 reader），因为它已不在作用域内——你会得到编译时错误。

## 从析构函数调用 Dispose 方法

编写类时，应该编写析构函数还是实现 IDisposable 接口？析构函数的调用一定会发生，但你不知道何时发生。另一方面，你知道 Dispose 方法调用的确切时间，但无法确定它是否真的会发生，因为这取决于程序员是否记得编写 using 语句。不过，可以通过从析构函数调用它来确保 Dispose 方法始终运行。这充当了一个有用的备份。你可能会忘记调用 Dispose 方法，但至少可以确保它会被调用，即使只是在程序关闭时。

以下是实现此目的的示例：

```
class Example : IDisposable
{
    private Resource scarce; // scarce resource to manage and dispose of
    private bool disposed = false; // flag to indicate whether the resource
    // has already been disposed of
    ...
    Example()
    {
        Dispose();
    }
    public virtual void Dispose()
    {
        if (this.disposed)
        {
            try
            {
                // release scarce resource here
            }
            finally
            {
                this.disposed = true;
                GC.SuppressFinalize(this);
            }
        }
    }
}
```

```
public void SomeBehavior() // example method
{
    checkIfDisposed();
    ...
}
...
private void checkIfDisposed()
{
    if (this.disposed)
        throw new ObjectDisposedException("Example: object has been disposed of");
    }
}
```

请注意 Example 类的以下特点：

- 该类实现 IDisposable 接口。
- 析构函数调用 Dispose。
- Dispose 方法是公共的，可以随时调用。
- Dispose 方法可以安全地多次调用。变量 disposed 指示该方法是否已运行。稀缺资源仅在该方法首次运行时释放。
- Dispose 方法调用静态 GC.SuppressFinalize 方法。该方法阻止垃圾回收器对此对象调用析构函数，因为该对象现已完成终结。
- 类的所有常规方法（如 SomeBehavior）都会检查对象是否已被释放。如果已释放，它们会抛出异常。

## 实现异常安全的资源释放

在以下练习中，你将重写一小段代码以使其异常安全。该代码打开一个文本文件，逐行读取其内容，将这些行写入屏幕上窗体的文本框中，然后关闭文本文件。但是，如果在读取文件或将行写入文本框时发生异常，关闭文本文件的调用将被跳过。你将重写代码以使用 using 语句，确保代码是异常安全的。

> 编写 using 语句

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。
- 2. 打开 UsingStatement 项目，位于你文档文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 14\\UsingStatement 文件夹。
- 3. 在“调试”菜单上，单击“启动不调试”。

将出现一个 Windows Presentation Foundation (WPF) 窗体。

- 4. 在窗体上，单击“打开文件”。

- 5. 在“打开”对话框中，转到你文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step\ Chapter 14\UsingStatement\UsingStatement 文件夹，并选择 MainWindow.xaml.cs 源文件。

这是应用程序本身的源文件。

- 6. 单击“打开”。

文件内容将显示在窗体中，如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_320_0.png)

- 7. 关闭窗体以返回到 Visual Studio 2010。

- 8. 在“代码和文本编辑器”窗口中打开 MainWindow.xaml.cs 文件，然后找到 openFileDialog1FileOk 方法。

该方法如下所示：

```
private void openFileDialog1FileOk(object sender,
    System.ComponentModel.CancelEventArgs e)
{
    string fullPathname = openFileDialog1.FileName;
    FileInfo src = new FileInfo(fullPathname);
    fileName.Text = src.Name;
    source.Clear();

    TextReader reader = new StreamReader(fullPathname);
    string line;
    while ((line = reader.ReadLine()) != null)
    {
        source.Text += line + "\n";
        reader.Close();
    }
}
```

变量 fileName、openFileDialog 和 source 是 MainWindow 类的三个私有字段。此代码使用名为 reader 的 TextReader 对象打开用户指定的文件。（用户选择文件的详细信息在第 23 章“收集用户输入”中描述。）while 语句包含此方法的关键功能；它通过使用 reader 对象的 ReadLine 方法逐行遍历文件，并通过将每行追加到窗体上 Source 文本字段的 Text 属性来显示每行。当 ReadLine 方法返回 null 时，文件中不再有剩余数据，while 循环结束，reader 对象的 Close 方法关闭文件。

- 9. 修改 openFileDialog1FileOk 方法，并使用 using 语句（包括开括号和闭括号，如下面粗体所示）包装处理文件的代码。删除关闭 TextReader 对象的语句。

```
private void openFileDialog1FileOk(object sender,
    System.ComponentModel.CancelEventArgs e)
{
    string fullPathname = openFileDialog1.FileName;
    FileInfo src = new FileInfo(fullPathname);
    fileName.Text = src.Name;
    source.Clear();
    using (TextReader reader = new StreamReader(fullPathname))
    {
        string line;
        while ((line = reader.ReadLine()) != null)
        {
            source.Text += line + "\n";
        }
    }
}
```

你不再需要调用 reader.Close，因为当 using 语句完成时，它将由 StreamReader 类的 Dispose 方法自动调用。无论 using 语句是正常结束还是因异常而终止，此规则均适用。

- 10. 在“调试”菜单上，单击“启动不调试”。

- 11. 验证应用程序仍按之前一样工作，然后关闭窗体。





在本章中，你了解了垃圾回收器的工作原理以及 .NET Framework 如何使用它来处置对象和回收内存。你学习了如何编写析构函数，以便在垃圾回收器回收内存时清理对象使用的资源。你还了解了如何使用 `using` 语句来实现异常安全的资源处置。

- 如果你想继续学习下一章
  - 保持 Visual Studio 2010 运行，转到第 15 章。
- 如果你想现在退出 Visual Studio 2010
  - 在“文件”菜单上，单击“退出”。如果看到“保存”对话框，单击“是”并保存项目。

## 第 14 章 快速参考

| 要 | 执行操作 |
| :--- | :--- |
| 编写析构函数 | 编写一个方法，其名称与类名相同，并以波浪号 (~) 作为前缀。该方法不能具有访问修饰符（例如 public），且不能有任何参数或返回值。例如：
```
class Example
{
    ~Example()
    {
        ...
    }
}
``` |
| 调用析构函数 | 你不能调用析构函数。只有垃圾回收器可以调用析构函数。 |
| 强制垃圾回收（不推荐） | 调用 System.GC.Collect。 |
| 在已知时间点释放资源（但如果异常中断执行，存在内存泄漏风险） | 编写一个处置方法（用于处置资源的方法），并从程序中显式调用它。例如：
```
class TextReader
{
    ...
    public virtual void Close()
    {
        ...
    }
}

class Example
{
    void Use()
    {
        TextReader reader = ...;
        // use reader
        reader.Close();
    }
}
``` |

# 第三部分

## 创建组件

- 在本部分中：
- 使用属性访问字段 ........................ 295
- 使用索引器 .................................................... 315
- 中断程序流和处理事件 .................... 329
- 泛型简介 .............................................. 353
- 枚举集合 ........................................... 381
- 使用查询表达式查询内存中数据 ............... 395
- 运算符重载 .............................................. 419

## 第 15 章

### 使用属性访问字段

完成本章后，你将能够：

- 使用属性封装逻辑字段。
- 通过声明 `get` 访问器控制对属性的读取访问。
- 通过声明 `set` 访问器控制对属性的写入访问。
- 创建声明属性的接口。
- 使用结构和类实现包含属性的接口。
- 根据字段定义自动生成属性。
- 使用属性初始化对象。

本书的前两部分介绍了 C# 语言的核心语法，并演示了如何使用 C# 通过结构、枚举和类构建新类型。你还了解了运行时在程序运行时如何管理变量和对象使用的内存，现在你了解 C# 对象的生命周期。第三部分“创建组件”中的章程在此信息的基础上展开，向你展示了如何使用 C# 创建可重用组件——可在多种不同应用程序中重用的功能类。

本章将探讨如何定义和使用属性来封装类中的字段和数据。前几章强调，你应该将类中的字段设为私有，并提供方法来存储其中的值和检索它们的值。这种方法提供了对字段的安全、受控访问，并使你能够封装有关允许值的其他逻辑和规则。然而，以这种方式访问字段的语法不够自然。当你想要读取或写入变量时，通常会使用赋值语句，因此调用方法来对字段（毕竟只是一个变量）实现相同效果感觉有点笨拙。属性旨在缓解这种尴尬。

### 使用方法实现封装

首先，让我们回顾一下使用方法隐藏字段的最初动机。

请考虑以下结构，它表示计算机屏幕上的一个位置，由一对坐标 `x` 和 `y` 表示。假设 `x` 坐标的有效值范围在 0 到 1280 之间，`y` 坐标的有效值范围在 0 到 1024 之间：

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
        if (x < 0 || x > 1280)
        {
            throw new ArgumentOutOfRangeException("X");
        }
        return x;
    }

    private static int rangeCheckedY(int y)
    {
        if (y < 0 || y > 1024)
        {
            throw new ArgumentOutOfRangeException("Y");
        }
        return y;
    }
}
```

该结构的一个问题是它不遵循封装的黄金法则——也就是说，它没有将其数据保持为私有。公共数据通常不是个好主意，因为类无法控制应用程序指定的值。例如，`ScreenPosition` 构造函数会对其参数进行范围检查，以确保它们在指定范围内，但对公共字段的“原始”访问无法进行此类检查。迟早（可能是迟早），开发人员在应用程序中使用此类时出现的错误或误解可能导致 `X` 或 `Y` 超出此范围：

```
ScreenPosition origin = new ScreenPosition(0, 0);
...
int xpos = origin.X;
origin.Y = -100; // oops
```

解决此问题的常见方法是将字段设为私有，并添加访问器方法和修改器方法，分别用于读取和写入每个私有字段的值。然后，修改器方法可以对新字段值进行范围检查。例如，以下代码包含 `X` 字段的访问器 (`GetX`) 和修改器 (`SetX`)。请注意，`SetX` 会检查其参数值。

```
struct ScreenPosition
{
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

代码现在成功强制执行范围约束，这很好。然而，为了获得这一宝贵保证，需要付出代价——`ScreenPosition` 不再具有自然的字段类似语法，而是使用笨拙的基于方法的语法。以下示例将 `X` 的值增加 10。为此，它必须使用 `GetX` 访问器方法读取 `X` 的值，然后使用 `SetX` 修改器方法写入 `X` 的值。

```
int xpos = origin.GetX();
origin.SetX(xpos + 10);
```

将此与如果 `X` 字段为公共时的等效代码进行比较：

```
origin.X += 10;
```

毫无疑问，在这种情况下，使用公共字段在语法上更简洁、更短、更容易。不幸的是，使用公共字段会破坏封装。属性使你能够兼得两全其美（字段和方法），在保留封装的同时提供字段类似的语法。

### 什么是属性？

属性是字段和方法的混合体——它看起来像字段，但行为像方法。你访问属性时使用的语法与访问字段时完全相同。但是，编译器会自动将这种字段类似的语法转换为对访问器方法的调用。

属性声明的语法如下：

```
AccessModifier Type PropertyName
{
    get
    { // read accessor code
    }
    set
    { // write accessor code
    }
}
```

属性可以包含两个代码块，分别以 `get` 和 `set` 关键字开头。`get` 块包含读取属性时执行的语句，`set` 块包含写入属性时运行的语句。属性的类型指定 `get` 和 `set` 访问器读取和写入的数据类型。

下一个代码示例展示了使用属性重写后的 `ScreenPosition` 结构。阅读此代码时，请注意以下几点：

- 小写的 `x` 和 `y` 是 `private` 字段。
- 大写的 `X` 和 `Y` 是 `public` 属性。
- 所有 `set` 访问器都通过名为 `value` 的隐藏内置参数接收要写入的数据。

> **提示** 字段和属性遵循标准 Microsoft Visual C# `private`/`public` 命名约定。公共字段和属性应以大写字母开头，但私有字段和属性应以小写字母开头。

```
struct ScreenPosition
{
    private int x, y;
    public ScreenPosition(int X, int Y)
    {
        this.x = rangeCheckedX(X);
        this.y = rangeCheckedY(Y);
    }
    public int X
    {
        get { return this.x; }
        set { this.x = rangeCheckedX(value); }
    }
```



public int Y
{
    get { return this.y; }
    set { this.y = rangeCheckedY(value); }
}

private static int rangeCheckedX(int x) { ... }
private static int rangeCheckedY(int y) { ... }
}

在此示例中，私有字段直接实现每个属性，但这只是实现属性的一种方式。所需的只是 get 访问器返回指定类型的值。这样的值可以轻松动态计算，而不仅仅是从存储的数据中检索，在这种情况下，就不需要物理字段了。

**注意** 本章中的示例展示了如何为结构体定义属性，但它们同样适用于类；语法相同。

## 使用属性

当你在表达式中使用属性时，可以在读取上下文（读取其值时）和写入上下文（修改其值时）使用它。以下示例展示了如何读取 `ScreenPosition` 结构体的 X 和 Y 属性的值：

```
ScreenPosition origin = new ScreenPosition(0, 0);
int xpos = origin.X; // calls origin.X.get
int ypos = origin.Y; // calls origin.Y.get
```

请注意，你访问属性和字段使用相同的语法。当你在读取上下文中使用属性时，编译器会自动将类似字段的代码转换为对该属性 `get` 访问器的调用。同样，如果你在写入上下文中使用属性，编译器会自动将类似字段的代码转换为对该属性 `set` 访问器的调用：

```
origin.X = 40; // calls origin.X.set, with value set to 40
origin.Y = 100; // calls origin.Y.set, with value set to 100
```

正在赋值的值通过 `value` 变量传递给 `set` 访问器，如前一节所述。运行时会自动完成此操作。

也可以在读/写上下文中使用属性。在这种情况下，`get` 访问器和 `set` 访问器都会被使用。例如，编译器会自动将诸如以下的语句转换为对 `get` 和 `set` 访问器的调用：

```
origin.X += 10;
```

> > **提示** 可以以声明 `static` 字段和方法的相同方式声明 `static` 属性。静态属性通过使用类或结构体的名称（而不是类或结构体的实例）来访问。

## 只读属性

可以声明仅包含 `get` 访问器的属性。在这种情况下，只能在读取上下文中使用该属性。例如，以下是将 `ScreenPosition` 结构体的 `X` 属性声明为只读属性：

```csharp
struct ScreenPosition
{
    ...
    public int X
    {
        get { return this.x; }
    }
}
```

`X` 属性不包含 `set` 访问器；因此，任何尝试在写入上下文中使用 `X` 的操作都会失败。例如：

```csharp
origin.X = 140; // compile-time error
```

## 只写属性

同样，可以声明仅包含 `set` 访问器的属性。在这种情况下，只能在写入上下文中使用该属性。例如，以下是将 `ScreenPosition` 结构体的 `X` 属性声明为只写属性：

```csharp
struct ScreenPosition
{
    ...
    public int X
    {
        set { this.x = rangeCheckedX(value); }
    }
}
```

`X` 属性不包含 `get` 访问器；任何尝试在读取上下文中使用 `X` 的操作都会失败。例如：

```csharp
Console.WriteLine(origin.X); // compile-time error
origin.X = 200; // compiles OK
origin.X += 10; // compile-time error
```

> 注意 只写属性对于密码等安全数据很有用。理想情况下，实现安全性的应用程序应允许你设置密码，但绝不应允许你读取它。当用户尝试登录时，他可以提供密码。登录方法可以将此密码与存储的密码进行比较，并仅返回一个指示它们是否匹配的结果。

## 属性可访问性

声明属性时，可以指定属性的可访问性（public、private 或 protected）。但是，可以在属性声明中为 get 和 set 访问器重写属性可访问性。例如，此处显示的 ScreenPosition 结构体版本将 X 和 Y 属性的 set 访问器定义为私有。（get 访问器是公共的，因为属性是公共的。）

```csharp
struct ScreenPosition
{
    ...
    public int X
    {
        get { return this.x; }
        private set { this.x = rangeCheckedX(value); }
    }

    public int Y
    {
        get { return this.y; }
        private set { this.y = rangeCheckedY(value); }
    }

    ...
    private int x, y;
}
```

定义彼此具有不同可访问性的访问器时，必须遵守一些规则：

- 定义访问器时，只能更改其中一个访问器的可访问性。将属性定义为 public，然后又将两个访问器的可访问性都更改为 private，这没什么意义！
- 修饰符不能指定比属性本身限制性更低的可访问性。例如，如果属性声明为 private，则不能将读取访问器指定为 public。（相反，你会将属性设为 public，并将写入访问器设为 private。）

## 属性和字段名称：警告

虽然将属性和私有字段命名为仅首字母大小写不同的相同名称是一种普遍接受的做法，但你应该了解一个缺点。请检查以下代码，它实现了一个名为 Employee 的类。employeeID 字段是私有的，但 EmployeeID 属性提供对此字段的公共访问。

```csharp
class Employee
{
    private int employeeID;

    public int EmployeeID
    {
        get { return this.EmployeeID; }
        set { this.EmployeeID = value; }
    }
}
```

这段代码可以完美编译，但会导致每次访问 EmployeeID 属性时程序引发 StackOverflowException。这是因为 get 和 set 访问器引用的是属性（大写 E）而不是私有字段（小写 e），这会导致无限递归循环，最终导致进程耗尽可用内存。这种错误非常难以发现！

## 了解属性限制

属性看起来、表现和感觉都像字段。但是，它们不是真正的字段，并且对它们适用某些限制：

- 只有在结构体或类初始化后，才能通过属性为结构体或类赋值。以下代码示例是非法的，因为 location 变量未初始化（通过使用 new）：

```csharp
ScreenPosition location;
location.X = 40; // compile-time error, location not assigned
```

![](img/463ad6792591f4a313df4fe3bda5f9d3_332_0.png)

> > 注意 这可能看起来微不足道，但如果 X 是字段而不是属性，则代码是合法的。这实际上意味着字段和属性之间存在一些差异。你应该从一开始就使用属性定义结构体和类，而不是先使用字段然后再迁移到属性——在将字段更改为属性后，使用你的类和结构体的代码可能不再有效。我们将在本章后面的“生成自动属性”部分再次讨论此事项。

- 不能将属性用作方法的 ref 或 out 参数（尽管可以将可写字段用作 ref 或 out 参数）。这很合理，因为属性并不真正指向内存位置，而是指向访问器方法。例如：

```csharp
MyMethod(ref location.X); // compile-time error
```

- 属性最多只能包含一个 get 访问器和一个 set 访问器。属性不能包含其他方法、字段或属性。

- get 和 set 访问器不能接受任何参数。正在赋值的数据会自动通过 value 变量传递给 set 访问器。

- 不能声明 const 属性。例如：

```csharp
const int X { get { ... } set { ... } } // compile-time error
```

## 适当使用属性

属性是一个强大的功能，如果使用得当，可以帮助使代码更易于理解和维护。但是，它们不能替代专注于对象行为而非对象属性的仔细面向对象设计。通过常规方法或属性访问私有字段本身并不能使你的代码设计良好。例如，银行账户持有余额。因此，你可能会想在 BankAccount 类上创建一个 Balance 属性，如下所示：

```csharp
class BankAccount
{
   ...
   public money Balance
   {
      get { ... }
      set { ... }
   }

   private money balance;
}
```

这是一种糟糕的设计。它无法表示从账户中取款和向账户存款所需的功能。（如果你知道有哪家银行允许你在不存款的情况下直接更改账户余额，请告诉我！）在编程时，尝试在解决方案中表达你正在解决的问题，而不要在大量低级语法中迷失：

```csharp
class BankAccount
{
   ...
   public money Balance { get { ... } }
   public void Deposit(money amount) { ... }
   public bool Withdraw(money amount) { ... }
   private money balance;
}
```





## 声明接口属性

你在第13章“创建接口和定义抽象类”中接触过接口。接口可以定义属性以及方法。要做到这一点，你需要指定 get 或 set 关键字，或两者皆指定，但用分号替换 get 或 set 访问器的主体。例如：

```
interface IScreenPosition
{
    int X { get; set; }
    int Y { get; set; }
}
```

任何实现此接口的类或结构都必须使用 get 和 set 访问器方法实现 X 和 Y 属性。例如：

```
struct ScreenPosition : IScreenPosition
{
    ...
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
    ...
}
```

如果在类中实现接口属性，可以将属性实现声明为 virtual，这使派生类能够重写这些实现。例如：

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

注意 此示例显示一个类。请记住，在创建结构时 virtual 关键字无效，因为结构是隐式密封的。

你也可以选择使用第13章中介绍的显式接口实现语法来实现属性。属性的显式实现是非公共且非 virtual 的（且不能被重写）。例如：

```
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
    private int x, y;
}
```

## 在Windows应用程序中使用属性

当你使用 Microsoft Visual Studio 2010 中的“属性”窗口设置 TextBox 控件、窗口和 Button 控件等对象的属性值时，你实际上是在生成代码，这些代码在运行时设置这些属性的值。某些组件拥有大量属性，尽管有些属性比其他属性更常用。你可以编写自己的代码，在运行时使用本章中所见的相同语法来修改其中的许多属性。

在以下练习中，你将使用 TextBox 控件和 Window 类的一些预定义属性来创建一个简单的应用程序，该应用程序将持续显示其主窗口的大小，即使在调整窗口大小时也是如此。

- 使用属性
- 1. 如果 Visual Studio 2010 未运行，请启动它。
- 2. 打开 WindowProperties 项目，位于你的文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter 15\WindowProperties 文件夹中。
- 3. 在“调试”菜单上，单击“启动但不调试”。

项目生成并运行。出现一个 Windows Presentation Foundation (WPF) 窗体，显示两个标记为 Width 和 Height 的空文本框。

在程序中，文本框控件名为 width 和 height。它们当前为空。你将向应用程序添加代码，以显示窗口的当前大小，并在调整窗口大小时更新这些文本框中的值。

- 4. 关闭窗体，返回到 Visual Studio 2010 编程环境。

- 5. 在“代码和文本编辑器”窗口中显示 MainWindow.xaml.cs 文件，并找到 sizeChanged 方法。

此方法由 MainWindow 构造函数调用。你将使用它在 width 和 height 文本框中显示窗体的当前大小。你将使用 Window 类的 ActualWidth 和 ActualHeight 属性。这些属性以 double 值返回窗体的当前宽度和高度。

- 6. 向 sizeChanged 方法添加两条语句以显示窗体的大小。第一条语句应读取窗体的 ActualWidth 属性的值，将其转换为字符串，并将此值分配给 width 文本框的 Text 属性。第二条语句应读取窗体的 ActualHeight 属性的值，将其转换为字符串，并将此值分配给 height 文本框的 Text 属性。

sizeChanged 方法应如下所示：

```
private void sizeChanged()
{
    width.Text = this.ActualWidth.ToString();
    height.Text = this.ActualHeight.ToString();
}
```

- 7. 找到 mainWindowSizeChanged 方法。

当应用程序运行时，每当窗口大小发生变化，此方法就会运行。请注意，此方法调用 sizeChanged 方法以在文本框中显示窗口的新大小。

- 8. 在“调试”菜单上，单击“启动但不调试”以生成并运行项目。

窗体显示包含值 305 和 155 的两个文本框。这些是在设计窗体时指定的窗体默认尺寸。

- 9. 调整窗体大小。请注意，文本框中的文本会更改以反映新大小。

- 10. 关闭窗体，返回到 Visual Studio 2010 编程环境。

## 生成自动属性

本章前面提到过，属性的主要目的是向外部世界隐藏字段的实现。如果你的属性确实执行一些有用的工作，这没问题；但是，如果 get 和 set 访问器只是封装读取字段或向字段赋值的操作，你可能会质疑这种方法的价值。有至少两个充分的理由说明你应该定义属性，而不是将数据作为公共字段公开：

- **与应用程序的兼容性** 字段和属性在程序集中使用不同的元数据来公开自身。如果你开发一个类并决定使用公共字段，那么任何使用此类的应用程序都会将这些项作为字段来引用。尽管你读写字段时使用的 C# 语法与读写属性时相同，但编译后的代码实际上有很大不同——C# 编译器只是向你隐藏了这些差异。如果你后来决定确实需要将这些字段更改为属性（也许业务需求已更改，你需要在赋值时执行其他逻辑），那么现有应用程序在不重新编译的情况下将无法使用该类的更新版本。如果你已在整个组织的大量用户桌面上部署了应用程序，这会很尴尬。有绕过此问题的方法，但通常最好从一开始就避免陷入这种情况。

- **与接口的兼容性** 如果你正在实现一个接口，并且该接口将某项定义为属性，那么你必须编写一个与接口规范匹配的属性，即使该属性只是读取和写入私有字段中的数据。你不能仅通过公开同名的公共字段来实现属性。

C# 语言的设计者认识到程序员是忙碌的人，不应该浪费时间编写不必要的代码。为此，C# 编译器可以为你自动生成属性的代码，如下所示：

```
class Circle
{
    public int Radius { get; set; }
    ...
}
```

在此示例中，Circle 类包含一个名为 Radius 的属性。除了此属性的类型之外，你未指定该属性的工作方式——get 和 set 访问器为空。C# 编译器将此定义转换为一个私有字段和一个默认实现，其外观类似于以下内容：

```
class Circle
{
    private int _radius;
    public int Radius
    {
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

因此，只需付出很少的努力，你就可以使用自动生成的代码来实现一个简单的属性，如果你以后需要包含其他逻辑，也可以在不破坏任何现有应用程序的情况下这样做。但是，你应该注意，使用自动生成的属性时必须同时指定 get 和 set 访问器——自动属性不能是只读或只写的。

> **注意** 定义自动属性的语法与在接口中定义属性的语法几乎相同。例外情况是，自动属性可以指定访问修饰符，如 *private*、*public* 或 *protected*。

## 使用属性初始化对象

在第7章“创建和管理类和对象”中，你学习了如何定义构造函数来初始化对象。一个对象可以有多个构造函数，你可以定义带有不同参数的构造函数来初始化对象中的不同元素。

例如，你可以像这样定义一个模拟三角形的类：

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
}
```




```csharp
// specify length for side1Length, default values for the others
public Triangle(int length1)
{
    this.side1Length = length1;
    this.side2Length = this.side3Length = 10;
}
```

```csharp
// specify length for side1Length and side2Length,
// default value for side3Length
public Triangle(int length1, int length2)
{
    this.side1Length = length1;
    this.side2Length = length2;
    this.side3Length = 10;
}
```

```csharp
// specify length for all sides
public Triangle(int length1, int length2, int length3)
{
    this.side1Length = length1;
    this.side2Length = length2;
    this.side3Length = length3;
}
```

取决于类包含多少字段以及您希望为初始化字段启用的各种组合，您最终可能需要编写大量构造函数。如果许多字段具有相同类型，也存在潜在问题：您可能无法为所有字段组合编写唯一的构造函数。例如，在前面的 `Triangle` 类中，您无法轻松添加仅初始化 `side1Length` 和 `side3Length` 字段的构造函数，因为它将没有唯一签名；它将采用两个 `int` 参数，而初始化 `side1Length` 和 `side2Length` 的构造函数已经具有此签名。一种可能的解决方案是定义采用可选参数的构造函数，并在创建 `Triangle` 对象时以命名参数的形式指定参数值。但是，更好的、更透明的解决方案是将私有字段初始化为其默认值并定义属性，如下所示：

```csharp
public class Triangle
{
    private int side1Length = 10;
    private int side2Length = 10;
    private int side3Length = 10;

    public int Side1Length
    {
        set { this.side1Length = value; }
    }

    public int Side2Length
    {
        set { this.side2Length = value; }
    }

    public int Side3Length
    {
        set { this.side3Length = value; }
    }
}
```

创建类的实例时，可以通过为任何带有 set 访问器的公共属性指定值来对其进行初始化。这意味着您可以创建 `Triangle` 对象并初始化三边的任何组合，如下所示：

```csharp
Triangle tr1 = new Triangle { Side3Length = 15 };
Triangle tr2 = new Triangle { Side1Length = 15, Side3Length = 20 };
Triangle tr3 = new Triangle { Side2Length = 12, Side3Length = 17 };
Triangle tr4 = new Triangle { Side1Length = 9, Side2Length = 12,
    Side3Length = 19 };
```

此语法称为对象初始化器。以这种方式调用对象初始化器时，C# 编译器会生成代码，先调用默认构造函数，然后调用每个命名属性的 set 访问器以使用指定的值对其进行初始化。您还可以将对象初始化器与非默认构造函数结合使用。例如，如果 `Triangle` 类还提供了一个采用单个字符串参数（描述三角形类型）的构造函数，则可以调用此构造函数并初始化其他属性，如下所示：

```csharp
Triangle tr5 = new Triangle("Equilateral triangle") { Side1Length = 3,
    Side2Length = 3,
    Side3Length = 3 };
```

需要记住的重要一点是，构造函数先运行，随后设置属性。如果构造函数将对象中的字段设置为特定值，而您指定的属性会更改这些值，那么理解此顺序非常重要。

您还可以将对象初始化器与自动属性结合使用，如下一练习中所示。在此练习中，您将定义一个用于建模正多边形的类，该类包含自动属性，用于提供对多边形包含的边数和这些边长度的信息的访问。

## 定义自动属性，并使用对象初始化器

- 1. 在 Visual Studio 2010 中，打开 AutomaticProperties 项目，该项目位于您的“文档”文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter 15\AutomaticProperties 文件夹中。

AutomaticProperties 项目包含 Program.cs 文件，该文件定义了您在以前练习中见过的带有 Main 和 DoWork 方法的 Program 类。

- 2. 在“解决方案资源管理器”中，右键单击 AutomaticProperties 项目，指向“添加”，然后单击“类”。在“添加新项目—AutomaticProperties”对话框中，在“名称”文本框中键入 Polygon.cs，然后单击“添加”。

将创建包含 Polygon 类的 Polygon.cs 文件，并将其添加到项目中，它将出现在“代码和文本编辑器”窗口中。

- 3. 将自动属性 NumSides 和 SideLength（此处以粗体显示）添加到 Polygon 类中：

```csharp
class Polygon
{
    public int NumSides { get; set; }
    public double SideLength { get; set; }
}
```

- 4. 将以下默认构造函数添加到 Polygon 类中：

```csharp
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

在此练习中，默认多边形是边长为 10 个单位的正方形。

- 5. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。

- 6. 将此处以粗体显示的语句添加到 DoWork 方法中：

```csharp
static void DoWork()
{
    Polygon square = new Polygon();
    Polygon triangle = new Polygon { NumSides = 3 };
    Polygon pentagon = new Polygon { SideLength = 15.5, NumSides = 5 };
}
```

这些语句创建 Polygon 对象。square 变量通过使用默认构造函数进行初始化。triangle 和 pentagon 变量也通过使用默认构造函数进行初始化，然后此代码会更改 Polygon 类公开的属性的值。对于 triangle 变量，NumSides 属性设置为 3，但 SideLength 属性保留其默认值 10.0。对于 pentagon 变量，代码会更改 SideLength 和 NumSides 属性的值。

- 7. 将以下代码添加到 DoWork 方法的末尾：

```csharp
static void DoWork()
{
    ...
    Console.WriteLine("Square: number of sides is {0}, length of each side is {1}",
        square.NumSides, square.SideLength);
    Console.WriteLine("Triangle: number of sides is {0}, length of each side is {1}",
        triangle.NumSides, triangle.SideLength);
    Console.WriteLine("Pentagon: number of sides is {0}, length of each side is {1}",
        pentagon.NumSides, pentagon.SideLength);
}
```

这些语句显示每个 Polygon 对象的 NumSides 和 SideLength 属性的值。

- 8. 在“调试”菜单上，单击“启动但不调试”。

验证程序生成并运行，将此处所示的消息写入控制台：

![](img/463ad6792591f4a313df4fe3bda5f9d3_342_0.png)

- 9. 按 Enter 键关闭应用程序并返回到 Visual Studio 2010。

在本章中，您了解了如何创建和使用属性以对对象中的数据提供受控访问。您还了解了如何创建自动属性以及如何在初始化对象时使用属性。

- 如果要继续学习下一章
- 保持 Visual Studio 2010 运行，并转到第 16 章。
- 如果要立即退出 Visual Studio 2010
- 在“文件”菜单上，单击“退出”。如果看到“保存”对话框，请单击“是”并保存项目。

## 第 15 章快速参考

| 要 | 执行此操作 |
| :--- | :--- |
| 为结构或类声明读/写属性 | 声明属性的类型、名称、get 访问器和 set 访问器。例如：
struct ScreenPosition
{
    ...
    public int X
    {
        get { ... }
        set { ... }
    }
    ...
} |
| 为结构或类声明只读属性 | 声明仅带有 get 访问器的属性。例如：
struct ScreenPosition
{
    ...
    public int X
    {
        get { ... }
    }
    ...
} |
| 为结构或类声明只写属性 | 声明仅带有 set 访问器的属性。例如：
struct ScreenPosition
{
    ...
    public int X
    {
        set { ... }
    }
    ...
} |
| 在接口中声明属性 | 声明仅带有 get 或 set 关键字，或两者兼有的属性。例如：
interface IScreenPosition
{
    int X { get; set; } // no body
    int Y { get; set; } // no body
} |



| To | Do this |
|---|---|
| 在结构体或类中实现接口属性 | 在实现接口的类或结构体中，声明属性并实现访问器。例如：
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
| 创建自动属性 | 在包含属性的类或结构体中，使用空的 get 和 set 访问器定义属性。例如：
class Polygon
{
    public int NumSides { get; set; }
} |
| 使用属性初始化对象 | 构造对象时，以花括号括起来的列表形式指定属性及其值。例如：
Triangle tri3 =
    new Triangle { Side2Length = 12, Side3Length = 17 }; |

## 第 16 章

## 使用索引器

完成本章后，您将能够：

- 通过使用索引器封装对对象的逻辑数组式访问。
- 通过声明 get 访问器控制对索引器的读取访问。
- 通过声明 set 访问器控制对索引器的写入访问。
- 创建声明索引器的接口。
- 在从接口继承的结构体和类中实现索引器。

上一章介绍了如何实现和使用属性，以便对类中的字段进行受控访问。属性对于镜像包含单个值的字段很有用。但是，如果您想使用自然且熟悉的语法来访问包含多个值的项，则索引器非常宝贵。

### 什么是索引器？

您可以将索引器视为智能数组，就像您可以将属性视为智能字段一样。属性封装类中的单个值，而索引器封装一组值。您用于索引器的语法与用于数组的语法完全相同。

理解索引器的最佳方法是通过示例进行学习。首先，我们将研究一个问题并研究一个不使用索引器的解决方案。然后，我们将处理同一个问题，并研究一个使用索引器的更好的解决方案。该问题涉及整数，或者更准确地说，是 int 类型。

### 不使用索引器的示例

您通常使用 int 来保存整数值。在内部，int 将其值存储为 32 位的序列，每个位可以是 0 或 1。大多数时候，您不关心这种内部二进制表示；您只是将 int 类型用作保存整数值的容器。但是，有时程序员会将 int 类型用于其他目的：有些程序将 int 用作一组二进制标志并操作 int 中的各个位。如果您和我一样是老 C 程序员，接下来的内容应该会让您感到非常熟悉！

注意 有些旧程序使用 int 类型来尝试节省内存。此类程序通常可以追溯到计算机内存大小以千字节而非如今可用的千兆字节来衡量，且内存极其宝贵的时代。单个 int 包含 32 位，每个位可以是 1 或 0。在某些情况下，程序员将 1 分配给表示 true 的值，将 0 分配给表示 false 的值，然后将 int 用作一组布尔值。

C# 提供了一组运算符，您可以使用这些运算符来访问和操作 int 中的各个位。这些运算符是

- -**按位非 (~) 运算符** 这是一元运算符，执行按位取补。例如，如果您取 8 位值 11001100（十进制 204）并对其应用 ~ 运算符，则得到的结果是 00110011（十进制 51）——原始值中的所有 1 都变为 0，所有 0 都变为 1。

- -**左移 (<<) 运算符** 这是一个二元运算符，执行左移操作。表达式 204 << 2 返回值 48。（在二进制中，十进制 204 是 11001100，左移两位会得到 00110000，即十进制 48。）最左边的位被丢弃，并从右侧引入零。有相应的右移运算符 >>。

- -**按位或 (|) 运算符** 这是一个二元运算符，执行按位或操作，返回一个值，在任一操作数具有 1 的每个位置都包含 1。例如，表达式 204 | 24 的值为 220（204 是 11001100，24 是 00011000，220 是 11011100）。

- -**按位与 (&) 运算符** 该运算符执行按位与操作。与按位或运算符类似，不同之处在于它返回一个值，在两个操作数都具有 1 的每个位置都包含 1。因此 204 & 24 是 8（204 是 11001100，24 是 00011000，8 是 00001000）。

- -**按位异或 (^) 运算符** 该运算符执行按位异或操作，在一个操作数具有 1 而另一个没有的每个位中返回 1。（两个 0 得 0——这是运算符的“异或”部分。）因此 204 ^ 24 是 212（11001100 ^ 00011000 是 11010100）。

您可以一起使用这些运算符来确定 int 中各个位的值。例如，以下表达式使用左移 (<<) 和按位与 (&) 运算符来确定名为 bits 的 int 的第六位是设置为 0 还是 1：

```
(bits & (1 << 6)) != 0
```

假设 bits 变量包含十进制值 42。在二进制中，这是 00101010。十进制值 1 在二进制中是 00000001，因此表达式 1 << 6 的值为 00100000。在二进制中，表达式 bits & (1 << 6) 是 00101010 & 00100000，该表达式的值为二进制 00100000，即非零。如果变量 bits 包含值 65，即二进制 01000001，则表达式的值为 01000001 & 00100000，产生的二进制结果是 00000000，即零。

这是一个相当复杂的示例，但与以下表达式相比微不足道，该表达式使用复合赋值运算符 &= 将位置 4 的位设置为 0：

```
bits &= ~(1 << 4)
```

> 注意 按位运算符从右到左计算位的位置，因此位 0 是最右边的位，位置 6 的位是从右边数第六位。

同样，如果您想将位置 4 的位设置为 1，可以使用按位或 (|) 运算符。

以下复杂表达式基于复合赋值运算符 |=：

```
bits |= (1 << 4)
```

这些示例的问题是，虽然它们有效，但极难理解。它们很复杂，而且解决方案非常底层：它未能为其解决的问题创建抽象。

### 使用索引器的相同示例

让我们暂时从前面的低级解决方案中抽离出来，停下来提醒自己问题是什么。我们希望将 int 不用作 int，而是用作一组位的数组。因此，解决此问题的最佳方法是将 int 当作位数组来使用！换句话说，我们希望能够编写类似这样的内容来访问 bits 变量中索引 6 处的位：

```
bits[6]
```

并且要将索引 4 处的位设置为 true，我们希望能够编写：

```
bits[4] = true
```

> 注意 对于经验丰富的 C 开发人员，布尔值 true 与二进制值 1 同义，布尔值 false 与二进制值 0 同义。因此，表达式 bits[4] = true 意为“将 bits 变量的位 4 设置为 1”。

不幸的是，您不能在 int 上使用方括号表示法——它仅适用于数组或表现得像数组的类型。因此，解决此问题的办法是创建一个新类型，该类型的行为、感觉和用法都像 bool 变量的数组，但使用 int 实现。您可以通过定义索引器来实现这一壮举。让我们将这个新类型称为 IntBits。IntBits 将包含一个 int 值（在其构造函数中初始化），但其理念是我们将使用 IntBits 作为 bool 变量的数组。

> 提示 IntBits 类型小巧轻量，因此将其创建为结构体而不是类是合理的。





struct IntBits
{
    public IntBits(int initialBitValue)
    {
        bits = initialBitValue;
    }

    // indexer to be written here

    private int bits;
}

要定义索引器，你使用一种介于属性和数组之间的表示法。你使用 `this` 关键字来引入索引器，指定索引器返回的值的类型，并指定用作索引器索引的值的类型（放在方括号之间）。`IntBits` 结构的索引器使用整数作为其索引类型，并返回一个布尔值。它如下所示：

```csharp
struct IntBits
{
    ...

    public bool this[int index]
    {
        get
        {
            return (bits & (1 << index)) != 0;
        }

        set
        {
            if (value) // turn the bit on if value is true; otherwise, turn it off
                bits |= (1 << index);
            else
                bits &= ~(1 << index);
        }
    }

    ...
}
```

请注意以下几点：

- 索引器不是方法——没有包含参数的圆括号，但有指定索引的方括号。此索引用于指定正在访问哪个元素。
- 所有索引器都使用 `this` 关键字。类或结构最多可定义一个索引器，并且它始终命名为 this。
- 索引器包含 `get` 和 `set` 访问器，就像属性一样。在此示例中，`get` 和 `set` 访问器包含之前讨论过的复杂位运算表达式。
- 索引器声明中指定的索引会用调用索引器时指定的索引值填充。`get` 和 `set` 访问器方法可以读取此参数以确定应访问哪个元素。

> **Note** 应在索引器中对索引值进行范围检查，以防止在索引器代码中发生任何意外异常。

声明索引器后，可以使用 IntBits 类型的变量代替 int 并应用方括号表示法，如下一个示例所示：

```csharp
int adapted = 62;    // 62 has the binary representation 111110
IntBits bits = new IntBits(adapted);
bool peek = bits[6];    // retrieve bool at index 6; should be true (1)
bits[0] = true;    // set the bit at index 0 to true (1)
bits[3] = false;   // set the bit at index 3 to false (0)
                   // the value in adapted is now 111011, or 59 in decimal
```

这种语法当然更容易理解。它直接而简洁地捕捉了问题的本质。

## 理解索引器访问器

读取索引器时，编译器会自动将类似数组的代码转换为对该索引器 get 访问器的调用。请考虑以下示例：

```csharp
bool peek = bits[6];
```

此语句转换为对 bits 的 get 访问器的调用，并将索引参数设置为 6。

同样，如果写入索引器，编译器会自动将类似数组的代码转换为对该索引器 set 访问器的调用，并将索引参数设置为方括号内的值。例如：

```csharp
bits[4] = true;
```

此语句转换为对 bits 的 set 访问器的调用，其中 index 为 4。与普通属性一样，写入索引器的数据（在此例中为 true）通过使用 `value` 关键字在 set 访问器内可用。value 的类型与索引器本身的类型相同（在此例中为 bool）。

也可以在组合读/写上下文中使用索引器。在此情况下，get 和 set 访问器都会被使用。请看以下语句，它使用 XOR 运算符 (^) 反转 bits 变量中位 6 的值：

```csharp
bits[6] ^= true;
```

此代码会自动转换为以下内容：

```csharp
bits[6] = bits[6] ^ true;
```

此代码之所以有效，是因为索引器同时声明了 get 和 set 访问器。

> **Note** 可以声明仅包含 *get* 访问器（只读索引器）或仅包含 *set* 访问器（只写访问器）的索引器。

## 比较索引器和数组

使用索引器时，语法故意非常类似数组。但是，索引器和数组之间存在一些重要区别：

- 索引器可以使用非数字下标，例如字符串，如以下示例所示。数组只能使用整数下标：

```csharp
public int this[string name] { ... } // OK
```

> **Tip** 许多集合类（例如 `Hashtable`）基于键/值对实现关联查找，它们实现索引器以提供使用 `Add` 方法添加新值的便捷替代方案，以及遍历 `Values` 属性以在代码中查找值的替代方案。例如，不使用以下代码：

```csharp
Hashtable ages = new Hashtable();
ages.Add("John", 42);
```

你可以使用以下代码：

```csharp
Hashtable ages = new Hashtable();
ages["John"] = 42;
```

- 索引器可以重载（就像方法一样），而数组不能：

```csharp
public Name this[PhoneNumber number] { ... }
public PhoneNumber this[Name name] { ... }
```

- 索引器不能用作 *ref* 或 *out* 参数，而数组元素可以：

```csharp
IntBits bits; // bits contains an indexer
Method(ref bits[1]); // compile-time error
```

### 属性、数组和索引器

属性可以返回数组，但请记住数组是引用类型，因此将数组作为属性公开可能会导致意外覆盖大量数据。请看以下公开名为 `Data` 的数组属性的结构：

```csharp
struct Wrapper
{
   private int[] data;
   ...
   public int[] Data
   {
   }

get { return this.data; }
set { this.data = value; }
}
}
```

现在考虑使用此属性的以下代码：

```csharp
Wrapper wrap = new Wrapper();
...
int[] myData = wrap.Data;
myData[0]++;
myData[1]++;
```

这看起来很无害。但是，因为数组是引用类型，变量 myData 引用与 Wrapper 结构中的私有 data 变量相同的对象。对 myData 中元素所做的任何更改都会应用到 data 数组；表达式 myData[0]++ 的效果与 data[0]++ 完全相同。如果这不是你的意图，则应在 Data 属性的 get 和 set 访问器中使用 Clone 方法返回 data 数组的副本，或对正在设置的值进行副本处理，如下所示。（Clone 方法返回一个对象，你必须将其强制转换为整数数组。）

```csharp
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

但是，这种方法在内存使用方面可能变得非常混乱且昂贵。索引器为这个问题提供了自然的解决方案——不要将整个数组作为属性公开，而只是通过索引器使其各个元素可用：

```csharp
struct Wrapper
{
 private int[] data;
 ...
 public int this[int i]
 {
 get { return this.data[i]; }
 set { this.data[i] = value; }
 }
}
```

以下代码以类似于前面所示属性的方式使用索引器：

```csharp
Wrapper wrap = new Wrapper();
...
int[] myData = new int[2];
myData[0] = wrap[0];
myData[1] = wrap[1];
myData[0]++;
myData[1]++;
```

这次，递增 myData 数组中的值不会对 Wrapper 对象中的原始数组产生任何影响。如果确实想要修改 Wrapper 对象中的数据，则必须编写类似于以下内容的语句：

```csharp
wrap[0]++;
```

这更清晰，也更安全！

## 接口中的索引器

可以在接口中声明索引器。为此，请指定 get 关键字、set 关键字或两者，但将 get 或 set 访问器的主体替换为分号。实现接口的任何类或结构都必须实现接口中声明的索引器访问器。例如：

```csharp
interface IRawInt
{
    bool this[int index] { get; set; }
}
```

```csharp
struct RawInt : IRawInt
{
    ...
    public bool this[int index]
    {
        get { ... }
        set { ... }
    }
    ...
}
```

如果在类中实现接口索引器，可以将索引器实现声明为 virtual。这允许进一步派生的类重写 get 和 set 访问器。例如：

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





你也可以选择使用第 12 章“使用继承”中介绍的显式接口实现语法来实现索引器。索引器的显式实现是非公共且非虚拟的（因此不能被重写）。例如：

```
struct RawInt : IRawInt
{
    ...
    bool IRawInt.this [ int index ]
    {
        get { ... }
        set { ... }
    }
    ...
}
```

## 在 Windows 应用程序中使用索引器

在以下练习中，你将检查一个简单的电话簿应用程序并完成其实现。你将在 PhoneBook 类中编写两个索引器：一个接受 Name 参数并返回 PhoneNumber，另一个接受 PhoneNumber 参数并返回 Name。（Name 和 PhoneNumber 结构已经编写完成。）你还需要从程序的正确位置调用这些索引器。

### 熟悉应用程序

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。

- 2. 打开 Indexers 项目，该项目位于你的文档文件夹中的 (Microsoft Press)\Visual CSharp Step By Step\ Chapter 16)\Indexers 文件夹中。

这是一个 Windows Presentation Foundation (WPF) 应用程序，使用户能够搜索联系人的电话号码，并查找与给定电话号码匹配的联系人姓名。

- 3. 在“调试”菜单上，单击“不启动调试”。

项目生成并运行。将出现一个窗体，显示两个标记为 Name 和 Phone Number 的空文本框。窗体还包含三个按钮——一个用于将姓名/电话号码对添加到应用程序持有的姓名和电话号码列表中，一个用于在给定姓名时查找电话号码，另一个用于在给定电话号码时查找姓名。这些按钮当前没有任何功能。你的任务是完成应用程序，使这些按钮能够工作。

- 4. 关闭窗体，并返回到 Visual Studio 2010。

- 5. 在“代码和文本编辑器”窗口中显示 Name.cs 文件。检查 Name 结构。其目的是充当名称的容器。

名称作为字符串提供给构造函数。可以使用名为 Text 的只读字符串属性来检索名称。（Equals 和 GetHashCode 方法用于在搜索 Name 值数组时比较名称——目前你可以忽略它们。）

- 6. 在“代码和文本编辑器”窗口中显示 PhoneNumber.cs 文件，并检查 PhoneNumber 结构。它与 Name 结构类似。

- 7. 在“代码和文本编辑器”窗口中显示 PhoneBook.cs 文件，并检查 PhoneBook 类。

此类包含两个私有数组：一个名为 names 的 Name 值数组，以及一个名为 phoneNumbers 的 PhoneNumber 值数组。PhoneBook 类还包含一个 Add 方法，用于将电话号码和姓名添加到电话簿中。当用户单击窗体上的 Add 按钮时，将调用此方法。enlargeIfFull 方法由 Add 调用，以检查当用户添加另一个条目时数组是否已满。该方法创建两个更大的新数组，将现有数组的内容复制到其中，然后丢弃旧数组。

## 编写索引器

- 1. 在 PhoneBook.cs 文件中，将一个公共只读索引器添加到 PhoneBook 类，如以下代码中以粗体显示。索引器应返回 Name，并以 PhoneNumber 项作为其索引。将 get 访问器的主体留空。

索引器应如下所示：

```
sealed class PhoneBook
{
    ...
    public Name this [PhoneNumber number]
    {
        get
        {
        }
        ...
    }
}
```

- 2. 按照以下代码中以粗体显示的方式实现 get 访问器。访问器的目的是查找与指定电话号码匹配的名称。为此，你需要调用 Array 类的静态 IndexOf 方法。IndexOf 方法在数组中执行搜索，返回数组中与指定值匹配的第一个项的索引。IndexOf 的第一个参数是要搜索的数组（phoneNumbers）。IndexOf 的第二个参数是你要搜索的项。如果找到元素，IndexOf 返回元素的整数索引；否则，IndexOf 返回 -1。如果索引器找到电话号码，则应返回它；否则，应返回一个空的 Name 值。（请注意，Name 是一个结构，因此默认构造函数将其私有 name 字段设置为 null。）

```
sealed class PhoneBook
{
...
public Name this [PhoneNumber number]
{
get
{
int i = Array.IndexOf(this.phoneNumbers, number);
if (i == -1)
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
```

- 3. 向 PhoneBook 类添加第二个公共只读索引器，该索引器返回 PhoneNumber 并接受单个 Name 参数。以与第一个相同的方式实现此索引器。（再次注意，PhoneNumber 是一个结构，因此始终具有默认构造函数。）

第二个索引器应如下所示：

```
sealed class PhoneBook
{
...
public PhoneNumber this [Name name]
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
```

请注意，这些重载索引器可以共存，因为它们返回不同的类型，这意味着它们的签名不同。如果将 Name 和 PhoneNumber 结构替换为简单字符串（它们封装的内容），则重载将具有相同的签名，类将无法编译。

- 4. 在“生成”菜单上，单击“生成解决方案”。更正任何语法错误，然后在必要时重新生成。

## 调用索引器

- 1. 在“代码和文本编辑器”窗口中显示 MainWindow.xaml.cs 文件，然后找到 findPhoneClick 方法。

当单击“按姓名搜索”按钮时，将调用此方法。此方法当前为空。添加以下示例中以粗体显示的代码以执行这些任务：

- 1.1. 从窗体上的名称文本框读取 Text 属性的值。这是一个字符串，包含用户键入的联系人姓名。

- 1.2. 如果字符串不为空，请使用索引器在 PhoneBook 中搜索与该名称对应的电话号码。（请注意，MainWindow 类包含一个名为 phoneBook 的私有 PhoneBook 字段。）从字符串构造一个 Name 对象，并将其作为参数传递给 PhoneBook 索引器。

- 1.3. 将索引器返回的 PhoneNumber 结构的 Text 属性写入窗体上的 phoneNumber 文本框。

findPhoneClick 方法应如下所示：

```
private void findPhoneClick(object sender, RoutedEventArgs e)
{
    string text = name.Text;
    if (!String.IsNullOrEmpty(text))
    {
        Name personsName = new Name(text);
        PhoneNumber personsPhoneNumber = this.phoneBook[personsName];
        phoneNumber.Text = personsPhoneNumber.Text;
    }
}
```

> 提示 注意使用静态 String 方法 IsNullOrEmpty 来确定字符串是否为空或包含 null 值。这是测试字符串是否包含值的首选方法。如果字符串具有非 null 值，则返回 true；否则返回 false。

- 2. 在 MainWindow.xaml.cs 文件中找到 findNameClick 方法。它位于 findPhoneClick 方法下方。

当单击“按电话搜索”按钮时，将调用 findName_Click 方法。此方法当前为空，因此你需要按以下方式实现它。（代码在以下示例中以粗体显示。）

- 2.1. 从窗体上的 phoneNumber 文本框读取 Text 属性的值。这是一个字符串，包含用户键入的电话号码。

- 2.2. 如果字符串不为空，请使用索引器在 PhoneBook 中搜索与该电话号码对应的名称。

- 2.3. 将索引器返回的 Name 结构的 Text 属性写入窗体上的 name 文本框。

完成的方法应如下所示：

```
private void findNameClick(object sender, RoutedEventArgs e)
{
    string text = phoneNumber.Text;
    if (!String.IsNullOrEmpty(text))
    {
        PhoneNumber personsPhoneNumber = new PhoneNumber(text);
        Name personsName = this.phoneBook[personsPhoneNumber];
        name.Text = personsName.Text;
    }
}
```

- 3. 在“生成”菜单上，单击“生成解决方案”。更正发生的任何错误。

## 运行应用程序

- 1. 在“调试”菜单上，单击“不启动调试”。

- 2. 在文本框中键入你的姓名和电话号码，然后单击 Add。

当你单击 Add 按钮时，Add 方法将信息存储在电话簿中并清除文本框，以便它们准备执行搜索。

- 3. 使用一些不同的姓名和电话号码多次重复步骤 2，以便电话簿包含一系列条目。请注意，该应用程序不会检查你输入的姓名和电话号码，并且你可以多次输入相同的姓名和电话号码。为避免混淆，请确保提供不同的姓名和电话号码。

- 4. 在 Name 文本框中键入步骤 2 中使用的姓名，然后单击“按姓名搜索”。

步骤 2 中为该联系人添加的电话号码将从电话簿中检索并显示在 Phone Number 文本框中。

- 5. 在 Phone Number 文本框中键入不同联系人的电话号码，然后单击“按电话搜索”。

联系人姓名将从电话簿中检索并显示在 Name 文本框中。

- 6. 在 Name 文本框中键入未在电话簿中输入的姓名，然后单击“按姓名搜索”。

这次 Phone Number 文本框为空，指示在电话簿中找不到该姓名。

- 7. 关闭窗体，并返回到 Visual Studio 2010。

在本章中，你已了解如何使用索引器为类中的数据提供类似数组的访问。你已学习如何创建可以接受索引并使用 get 访问器定义的逻辑返回相应值的索引器，并且你已了解如何使用带索引的 set 访问器在索引器中填充值。





- 如果您想继续学习下一章
- 保持 Visual Studio 2010 运行，然后转到第 17 章。
- 如果您想立即退出 Visual Studio 2010
- 在“文件”菜单上，单击“退出”。如果看到“保存”对话框，请单击“是”并保存项目。

## 第 16 章 快速参考

| 要 | 执行以下操作 |
|---|---|
| 为类或结构创建索引器 | 声明索引器的类型，后跟关键字 `this`，然后是方括号中的索引器参数。索引器的主体可以包含 `get` 和/或 `set` 访问器。例如：<br>struct RawInt<br>{<br>    ...<br>    public bool this[int index]<br>    {<br>        get { ... }<br>        set { ... }<br>    }<br>    ...<br>} |
| 在接口中定义索引器 | 使用 `get` 和/或 `set` 关键字定义索引器。例如：<br>interface IRawInt<br>{<br>    bool this[int index] { get; set; }<br>} |
| 在类或结构中实现接口索引器 | 在实现接口的类或结构中，定义索引器并实现访问器。例如：<br>struct RawInt : IRawInt<br>{<br>    ...<br>    public bool this[int index]<br>    {<br>        get { ... }<br>        set { ... }<br>    }<br>    ...<br>} |
| 在类或结构中使用显式接口实现来实现接口定义的索引器 | 在实现接口的类或结构中，指定接口，但不指定索引器的可访问性。例如：<br>struct RawInt : IRawInt<br>{<br>    ...<br>    bool IRawInt.this[int index]<br>    {<br>        get { ... }<br>        set { ... }<br>    }<br>    ...<br>} |

## 中断程序流和处理事件

完成本章后，您将能够：

- 声明委托类型以创建方法签名的抽象。
- 创建委托实例以引用特定方法。
- 通过委托调用方法。
- 定义 lambda 表达式以指定委托的代码。
- 声明事件字段。
- 使用委托处理事件。
- 引发事件。

本书各练习中编写的大量代码都假设语句按顺序执行。虽然这是常见场景，但您会发现有时需要中断当前执行流并执行另一项更重要的任务。任务完成后，程序可以从中断处继续。这种程序风格的经典示例是 Microsoft Windows Presentation Foundation (WPF) 窗体。WPF 窗体显示按钮和文本框等控件。单击按钮或在文本框中输入文本时，您期望窗体立即响应。应用程序必须暂时停止当前操作并处理您的输入。这种操作模式不仅适用于图形用户界面，还适用于任何必须紧急执行操作的应用程序——例如，如果核电站反应堆过热，则关闭反应堆。

要处理此类应用程序，运行时需要提供两件事：指示发生紧急情况的方法，以及指定发生时应运行的代码的方法。这就是事件和委托的目的。

我们先来看看委托。

### 声明和使用委托

委托是指向方法的指针。您可以通过指定委托名称来通过委托调用方法。当您调用委托时，运行时实际上会执行委托所引用的方法。您可以动态更改委托引用的方法，因此调用委托的代码每次执行时可能实际上会运行不同的方法。理解委托的最佳方法是观察它们的实际运行，因此让我们通过一个示例来学习。

> 注意 如果您熟悉 C++，委托类似于函数指针。但是，委托是类型安全的；您可以使委托仅引用与委托签名匹配的方法，并且不能调用未引用有效方法的委托。

### 自动化工厂场景

假设您正在为自动化工厂编写控制系统。工厂包含大量不同的机器，每台机器在工厂制造的产品生产中执行不同的任务——成型和折叠金属板、将板材焊接在一起、涂漆板材等等。每台机器均由专业供应商构建和安装。所有机器均由计算机控制，每个供应商都提供了一组 API，您可以使用这些 API 控制其机器。您的任务是将机器使用的不同系统集成到单个控制程序中。您决定专注的一个方面是提供一种关闭所有机器的方法，如果需要，可以快速关闭！

> 注意 API 是应用程序编程接口的缩写。它是一段软件公开的方法或一组方法，您可以使用这些方法来控制该软件。您可以将 Microsoft .NET Framework 视为一组 API，因为它提供了可用于控制 .NET 公共语言运行时和 Microsoft Windows 操作系统的方法。

每台机器都有自己独特的计算机控制（和 API）安全关闭过程。这些过程总结如下：

```
StopFolding(); // Folding and shaping machine
FinishWelding(); // Welding machine
PaintOff(); // Painting machine
```

### 不使用委托实现工厂

在控制程序中实现关闭功能的简单方法如下：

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
}
...
```

虽然此方法有效，但其可扩展性和灵活性不高。如果工厂购买新机器，则必须修改此代码；`Controller` 类和管理机器的代码紧密耦合。

### 使用委托实现工厂

虽然每个方法的名称不同，但它们都具有相同的“形状”：不接受参数，也不返回值。（如果不是这种情况，我们稍后会讨论，请耐心等待！）因此，每个方法的一般格式如下：

```
void methodName();
```

这时委托就很有用了。与该形状匹配的委托可用于引用任何机器关闭方法。您可以这样声明委托：

```
delegate void stopMachineryDelegate();
```

请注意以下几点：

- 声明委托时使用 `delegate` 关键字。
- 委托定义了它可以引用的方法的形状。您指定返回类型（本示例中为 `void`）、委托名称（`stopMachineryDelegate`）以及任何参数。（此示例中没有参数。）

定义委托后，您可以创建实例并使用 `+=` 复合赋值运算符使其引用匹配的方法。您可以在控制器类的构造函数中这样做：

```
class Controller
{
    delegate void stopMachineryDelegate();
    private stopMachineryDelegate stopMachinery; // an instance of the delegate
    ...
    public Controller()
    {
        this.stopMachinery += folder.StopFolding;
    }
    ...
}
```

这种语法需要一点时间来适应。您是将方法“添加”到委托；此时并未实际调用该方法。当与委托一起使用时，`+` 运算符被重载为具有这种新含义。（您将在第 21 章“运算符重载”中了解更多有关运算符重载的信息。）请注意，您只需指定方法名称，而不包含任何括号或参数。

在未初始化的委托上使用 `+=` 运算符是安全的。它会自动初始化。或者，您也可以使用 `new` 关键字显式使用单个特定方法初始化委托，如下所示：

```
this.stopMachinery = new stopMachineryDelegate(folder.StopFolding);
```





你可以通过调用委托来调用方法，如下所示：

```csharp
public void Shutdown()
{
    this.stopMachinery();
    ...
}
```

调用委托所使用的语法与进行方法调用时所用的语法相同。如果委托所引用的方法带有任何参数，则应在此时（在括号之间）指定这些参数。

> **注意** 如果你尝试调用未初始化且未引用任何方法的委托，将会得到 NullReferenceException。

使用委托的主要优势在于它可以引用多个方法；你只需使用 += 运算符将方法添加到委托中，如下所示：

```csharp
public Controller()
{
    this.stopMachinery += folder.StopFolding;
    this.stopMachinery += welder.FinishWelding;
    this.stopMachinery += painter.PaintOff;
}
```

在 Controller 类的 Shutdown 方法中调用 this.stopMachinery() 会自动依次调用每个方法。Shutdown 方法不需要知道有多少台机器，也不需要知道方法名称是什么。

你可以使用 -= 复合赋值运算符从委托中移除一个方法：

```csharp
this.stopMachinery -= folder.StopFolding;
```

当前方案在 Controller 构造函数中将机器方法添加到委托中。要使 Controller 类完全独立于各种机器，你需要将 stopMachineryDelegate 类型设为公共，并提供一种方式，使 Controller 类外部的类能够向委托添加方法。你有多种选择：

- 将委托变量 stopMachinery 设为公共：

```csharp
public stopMachineryDelegate stopMachinery;
```

- 将 stopMachinery 委托变量保持为私有，但提供一个读/写属性来访问它：

```csharp
public delegate void stopMachineryDelegate();
...
public stopMachineryDelegate StopMachinery
{
    get
    {
        return this.stopMachinery;
    }
    set
    {
        this.stopMachinery = value;
    }
}
```

- 通过实现单独的 Add 和 Remove 方法来提供完全封装。Add 方法将一个方法作为参数并将其添加到委托中，而 Remove 方法则从委托中移除指定的方法（请注意，你是通过使用委托类型将方法作为参数指定的）：

```csharp
public void Add(stopMachineryDelegate stopMethod)
{
    this.stopMachinery += stopMethod;
}
public void Remove(stopMachineryDelegate stopMethod)
{
    this.stopMachinery -= stopMethod;
}
```

如果你是面向对象的纯粹主义者，可能会选择 Add/Remove 方法。然而，其他方法也是可行的替代方案，且经常被使用，这就是它们在此展示的原因。

无论你选择哪种技术，都应该从 Controller 构造函数中删除将机器方法添加到委托的代码。然后你可以像这样实例化 Controller 和代表其他机器的对象（此示例使用 Add/Remove 方法）：

```csharp
Controller control = new Controller();
FoldingMachine folder = new FoldingMachine();
WeldingMachine welder = new WeldingMachine();
PaintingMachine painter = new PaintingMachine();
...
control.Add(folder.StopFolding);
control.Add(painter.PaintOff);
...
control.Shutdown();
...
```

## 使用委托

在以下练习中，你将完成一个实现世界时钟的应用程序。该应用程序包含一个 WPF 窗体，用于显示本地时间以及伦敦、纽约和东京的当前时间。每个显示都由一个时钟对象控制。每个时钟的实现方式不同，以模拟之前控制工厂中一组独立机器运行的场景。但是，每个时钟都公开一对方法，用于启动和停止时钟。当你启动一个时钟时，其显示会每秒更新一次时间。当你停止一个时钟时，显示将不再更新。你将向应用程序添加功能，通过使用委托来启动和停止时钟。

## 完成世界时钟应用程序

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。

- 2. 打开位于你的文档文件夹中 \Microsoft Press\Visual CSharp Step By Step\ Chapter 17\Clock 文件夹中的 clock 项目。

- 3. 在“调试”菜单上，单击“启动但不调试”。

项目将生成并运行。将出现一个窗体，显示本地时间以及伦敦、纽约和东京的时间。时钟将当前时间显示为“00:00:00”。

- 4. 单击“启动”以启动时钟。

没有任何事情发生。Start 方法尚未编写，并且 Stop 按钮默认处于禁用状态。你的任务是实现这些按钮背后的代码。

- 5. 关闭窗体，返回到 Visual Studio 2010 环境。

- 6. 查看解决方案资源管理器中的文件列表。该项目包含多个文件，包括 AmericanClock.cs、EuropeanClock.cs、JapaneseClock.cs 和 LocalClock.cs。这些文件包含实现不同时钟的类。你目前不需要关心这些时钟的工作原理（尽管你可以查看代码）。然而，你需要知道的关键信息是每种时钟类型的启动和停止方法的名称。以下列表按时钟类型汇总了它们（它们都非常相似）：

- AmericanClock。启动方法名为 StartAmericanClock，停止方法名为 StopAmericanClock。这两个方法都不带任何参数，并且两种方法的返回类型均为 void。

- EuropeanClock。启动方法名为 StartEuropeanClock，停止方法名为 StopEuropeanClock。这两个方法都不带任何参数，并且两种方法的返回类型均为 void。

- JapaneseClock。启动方法名为 StartJapaneseClock，停止方法名为 StopJapaneseClock。这两个方法都不带任何参数，并且两种方法的返回类型均为 void。

- LocalClock。启动方法名为 StartLocalClock，停止方法名为 StopLocalClock。这两个方法都不带任何参数，并且两种方法的返回类型均为 void。

- 7. 在“代码和文本编辑器”窗口中打开 ClockWindow.xaml.cs 文件。这是 WPF 窗体的代码，其外观如下：

```csharp
public partial class ClockWindow : Window
{
    private LocalClock localClock = null;
    private EuropeanClock londonClock = null;
    private AmericanClock newYorkClock = null;
    private JapaneseClock tokyoClock = null;

    public ClockWindow()
    {
        InitializeComponent();
        localClock = new LocalClock(localTimeDisplay);
        londonClock = new EuropeanClock(londonTimeDisplay);
        newYorkClock = new AmericanClock(newYorkTimeDisplay);
        tokyoClock = new JapaneseClock(tokyoTimeDisplay);
    }

    private void startClick(object sender, RoutedEventArgs e)
    {
    }

    private void stopClick(object sender, RoutedEventArgs e)
    {
    }
}
```

四个私有字段代表应用程序使用的四个时钟对象。构造函数初始化每个时钟对象。在每种情况下，传递给构造函数的参数指定了时钟对象在开始运行时将更新的窗体上的文本字段。startClick 方法在用户单击窗体上的“启动”按钮时运行，其目的是启动每个时钟。同样，stopClick 方法在用户单击“停止”按钮时运行，旨在停止时钟。你可以看到这两个方法目前都是空的。

一种天真的方法是简单地在 startClick 方法中为每个时钟调用相应的启动方法，在 stopClick 方法中为每个时钟调用停止方法。然而，如前面章节中所见，这种方法将应用程序与每个时钟的实现方式紧密耦合，且扩展性不佳。相反，你将创建一个 Controller 对象来启动和停止时钟，并将使用一对委托来指定 Controller 对象应使用的方法。

- 8. 在“项目”菜单上，单击“添加类”。在“添加新项 - 委托”对话框中，在“名称”文本框中键入 Controller.cs，然后单击“添加”。

Visual Studio 将创建 Controller 类，并在“代码和文本编辑器”窗口中显示 Controller.cs 文件。





9. 在 Controller 类中，添加委托类型 startClocksDelegate 和 stopClocksDelegate，如下所示（加粗部分）。这些委托类型可以引用不带参数且返回类型为 void 的方法。此签名和返回类型与时钟类的各种启动和停止方法匹配。

```
class Controller
{
    public delegate void StartClocksDelegate();
    public delegate void StopClocksDelegate();
}
```

10. 使用这些委托类型，向 Controller 类添加两个名为 StartClocks 和 StopClocks 的公共委托，如下所示（加粗部分）。

```
class Controller
{
    public delegate void StartClocksDelegate();
    public delegate void StopClocksDelegate();
    public StartClocksDelegate StartClocks;
    public StopClocksDelegate StopClocks;
}
```

11. 向 Controller 类添加 StartClocksRunning 方法。该方法仅调用 StartClocks 委托。任何附加到此委托的方法都将运行。

```
class Controller
{
    ...
    public void StartClocksRunning()
    {
        this.StartClocks();
    }
}
```

12. 向 Controller 类添加 StopClocksRunning 方法。该方法与 StartClocksRunning 方法类似，只不过它调用 StopClocks 委托。

```
class Controller
{
    ...
    public void StopClocksRunning()
    {
        this.StopClocks();
    }
}
```

13. 返回“代码和文本编辑器”窗口中的 ClockWindow.xaml.cs 文件。向 ClockWindow 类添加一个名为 controller 的私有 Controller 变量并实例化它，如下所示：

```
public partial class ClockWindow : Window
{
    ...
    private Controller controller = new Controller();
    ...
}
```

14. 在 ClockWindow 构造函数中，添加如下所示（加粗部分）的语句。这些语句将启动和停止时钟的方法添加到 Controller 类公开的委托中。

```
public ClockWindow()
{
    InitializeComponent();
    localClock = new ClockClock(localTimeDisplay);
    londonClock = new EuropeanClock(londonTimeDisplay);
    newYorkClock = new AmericanClock(newYorkTimeDisplay);
    tokyoClock = new JapaneseClock(tokyoTimeDisplay);

    controller.StartClocks += localClock.StartLocalClock;
    controller.StartClocks += londonClock.StartEuropeanClock;
    controller.StartClocks += newYorkClock.StartAmericanClock;
    controller.StartClocks += tokyoClock.StartJapaneseClock;

    controller.StopClocks += localClock.StopLocalClock;
    controller.StopClocks += londonClock.StopEuropeanClock;
    controller.StopClocks += newYorkClock.StopAmericanClock;
    controller.StopClocks += tokyoClock.StopJapaneseClock;
}
```

15. 在 startClick 方法中，调用 controller 对象的 StartClocks 委托，禁用 Start 按钮，并启用 Stop 按钮，如下所示：

```
private void startClick(object sender, RoutedEventArgs e)
{
    controller.StartClocks();
    start.IsEnabled = false;
    stop.IsEnabled = true;
}
```

请记住，调用委托时，附加到该委托的所有方法都会运行。在此示例中，对 StartClocks 的调用将调用每个时钟的启动方法。

许多 WPF 控件公开名为 IsEnabled 的布尔属性。默认情况下，将控件添加到窗体时，控件处于启用状态。这意味着您可以单击它们，它们会执行某些操作。但是，在此应用程序中，Stop 按钮的 IsEnabled 属性设置为 false，因为在时钟启动之前尝试停止时钟没有意义。此方法中的最后两条语句禁用 Start 按钮并启用 Stop 按钮。

16. 在 stopClick 方法中，调用 controller 对象的 StopClocks 委托，启用 Start 按钮，并禁用 Stop 按钮：

```
private void stopClick(object sender, RoutedEventArgs e)
{
    controller.StopClocks();
    start.IsEnabled = true;
    stop.IsEnabled = false;
}
```

17. 在“调试”菜单上，单击“启动但不调试”。

18. 在 WPF 窗体上，单击“Start”。

窗体现在显示正确的时间，并每秒更新一次，如下图所示。（我位于英国，因此我的本地时间与伦敦时间相同。）

![](img/463ad6792591f4a313df4fe3bda5f9d3_368_0.png)

19. 单击“Stop”。

显示将停止更新时钟。

20. 再次单击“Start”。

显示将恢复处理，纠正时间，并每秒更新一次时间。

21. 关闭窗体，并返回到 Visual Studio 2010。

## Lambda 表达式和委托

到目前为止，您看到的所有将方法添加到委托的示例都使用方法的名称。例如，返回到前面描述的自动化工厂场景，您将 folder 对象的 StopFolding 方法添加到 stopMachinery 委托，如下所示：

```
this.stopMachinery += folder.StopFolding;
```

如果存在与委托签名匹配的便捷方法，此方法非常有用，但如果不是这种情况呢？假设 StopFolding 方法实际上具有以下签名：

```
void StopFolding(int shutDownTime); // Shut down in the specified number of seconds
```

此签名现在与 FinishWelding 和 PaintOff 方法的签名不同，因此您无法使用同一个委托来处理所有三个方法。那么，您该怎么办？

## 创建方法适配器

解决此问题的一种方法是创建另一个方法来调用 StopFolding，但该方法本身不带参数，如下所示：

```
void FinishFolding()
{
    folder.StopFolding(0); // Shut down immediately
}
```

然后，您可以使用与之前相同的语法，将 FinishFolding 方法添加到 stopMachinery 委托中，以替代 StopFolding 方法：

```
this.stopMachinery += folder.FinishFolding;
```

调用 stopMachinery 委托时，它会调用 FinishFolding，而 FinishFolding 反过来会调用 StopFolding 方法，并传入参数 0。

![](img/463ad6792591f4a313df4fe3bda5f9d3_369_0.png)

注意 FinishFolding 方法是适配器的经典示例：一种转换（或适配）方法以使其具有不同签名的方法。此模式非常常见，是 Gamma、Helm、Johnson 和 Vlissides 所著《设计模式：可复用面向对象软件的基础》（Addison-Wesley Professional，1994 年）中记录的一组模式之一。

在许多情况下，此类适配器方法很小，很容易在方法的大海中丢失，尤其是在大型类中。此外，除了用于将 StopFolding 方法调整为供委托使用之外，它不太可能在其他地方被调用。C# 提供了 lambda 表达式来处理此类情况。

### 将 Lambda 表达式用作适配器

Lambda 表达式是返回方法的表达式。这听起来有点奇怪，因为您迄今在 C# 中遇到的大多数表达式实际上都返回一个值。如果您熟悉 Haskell 等函数式编程语言，那么您可能对这个概念很熟悉。对于其余的人，请放心：Lambda 表达式并不特别复杂，一旦您习惯了新的语法，就会发现它们非常有用。

您在第 3 章“编写方法和应用作用域”中了解到，典型的方法包含四个元素：返回类型、方法名、参数列表和方法体。Lambda 表达式包含其中两个元素：参数列表和方法体。Lambda 表达式不定义方法名，返回类型（如果有）是从使用 Lambda 表达式的上下文中推断出来的。在 FoldingMachine 类的 StopFolding 方法中，问题在于该方法现在带有一个参数，因此您需要创建一个不带参数的适配器，以便可以将其添加到 stopMachinery 委托。您可以使用以下语句来实现此目的：

```
this.stopMachinery += (() => { folder.StopFolding(0); });
```

+= 运算符右侧的所有文本都是 Lambda 表达式，它定义了要添加到 stopMachinery 委托的方法。它具有以下语法项目：

- 用括号括起来的参数列表。与常规方法一样，如果您定义的方法（如前面的示例所示）不带参数，仍然必须提供括号。
- => 运算符，它向 C# 编译器指示这是一个 Lambda 表达式。
- 方法体。此处所示的示例非常简单，只包含一条语句。但是，Lambda 表达式可以包含多条语句，您可以按照自己觉得最易读的方式对其进行格式化。只需记住在每条语句后添加分号，就像在常规方法中一样。

严格来说，Lambda 表达式的主体可以是包含多条语句的方法体，也可以是单个表达式。如果 Lambda 表达式的主体只包含一个表达式，则可以省略花括号和分号（但仍需要一个分号来完成整个语句），如下所示：

```
this.stopMachinery += () => folder.StopFolding(0);
```

调用 stopMachinery 委托时，它将运行 Lambda 表达式定义的代码。

### Lambda 表达式的形式

Lambda 表达式可以采用多种略有不同的形式。Lambda 表达式最初是一种称为 Lambda 演算的数学记法的一部分，它提供了一种描述函数的记法。（您可以将函数视为返回值的方法。）尽管 C# 语言在其实现 Lambda 表达式时扩展了 Lambda 演算的语法和语义，但许多原始原则仍然适用。以下是一些示例，展示了 C# 中可用的不同形式的 Lambda 表达式：

```
x => x * x // A simple expression that returns the square of its parameter
// The type of parameter x is inferred from the context.

x => { return x * x ; } // Semantically the same as the preceding
expression, but using a C# statement block as
a body rather than a simple expression

(int x) => x / 2 // A simple expression that returns the value of the
// parameter divided by 2
// The type of parameter x is stated explicitly.

() => folder.StopFolding(0) // Calling a method
// The expression takes no parameters.
// The expression might or might not
// return a value.
```





(x, y) => { x++; return x / y; } // Multiple parameters;
// infers the parameter types.
// The parameter x is passed by value, so
// the effect of the ++ operation is
// local to the expression.

(ref int x, int y) => { x++; return x / y; } // Multiple parameters
// with explicit types
// Parameter x is passed by
// reference, so the effect of
// the ++ operation is permanent.

总结一下，你应该了解 Lambda 表达式的以下一些特性：

- 如果 Lambda 表达式带有参数，则在 => 运算符左侧的括号中指定它们。可以省略参数的类型，C# 编译器将从 Lambda 表达式的上下文中推断其类型。如果希望 Lambda 表达式能够在局部之外更改参数值，可以按引用传递参数（使用 ref 关键字），但不推荐这样做。

- Lambda 表达式可以返回值，但返回类型必须与它们被添加到的委托的类型匹配。

- Lambda 表达式的主体可以是简单表达式，也可以是由多个语句、方法调用、变量定义和其他代码项组成的 C# 代码块。

- 在 Lambda 表达式方法中定义的变量在方法结束时超出作用域。

- Lambda 表达式可以访问和修改在定义 Lambda 表达式时处于作用域内的 Lambda 表达式外部的所有变量。使用此功能时要非常小心！

你将在本书后面的章节中了解更多关于 Lambda 表达式的内容，并看到接受参数并返回值的更多示例。

## Lambda 表达式和匿名方法

Lambda 表达式是 C# 语言 3.0 版本中新增的功能。C# 2.0 版本引入了匿名方法，可执行类似任务，但灵活性不如前者。引入匿名方法主要是为了让你无需创建命名方法即可定义委托；你只需在方法名称的位置提供方法体的定义，如下所示：

```
this.stopMachinery += delegate { folder.StopFolding(0); };
```

你还可以将匿名方法作为参数传递，以替代委托，如下所示：

```
control.Add(delegate { folder.StopFolding(0); });
```

请注意，每当引入匿名方法时，都必须使用 delegate 关键字作为前缀。此外，所需的任何参数都在 delegate 关键字后面的花括号中指定。例如：

```
control.Add(delegate(int param1, string param2) { /* code that uses param1 and param2 */ ... });
```

习惯之后，你会发现 Lambda 表达式提供的语法比匿名方法更简洁，并且它们贯穿于 C# 的许多高级方面，如本书后面所述。一般而言，你应该在代码中使用 Lambda 表达式，而不是匿名方法。

## 使用事件启用通知

你现在已经了解了如何声明委托类型、调用委托以及创建委托实例。然而，这只是故事的一半。虽然使用委托可以间接调用任意数量的方法，但你仍然需要显式调用委托。在许多情况下，当发生重要事件时，让委托自动运行会很有用。例如，在自动化工厂场景中，如果系统检测到机器过热，能够调用 stopMachinery 委托并停止设备可能至关重要。

.NET Framework 提供了事件，你可以使用事件来定义和捕获重要操作，并安排调用委托来处理情况。.NET Framework 中的许多类公开了事件。大多数可放置在 WPF 窗体上的控件，以及 Windows 类本身，都使用事件，以便在例如用户单击按钮或在字段中输入内容时运行代码。你也可以声明自己的事件。

## 声明事件

你在旨在充当事件源的类中声明事件。事件源通常是监视其环境并在发生重要事件时引发事件的类。在自动化工厂中，事件源可以是监视每台机器温度的类。如果温度监视类检测到机器已超过其热辐射边界（即变得过热），则会引发“机器过热”事件。事件维护一个在引发时要调用的方法列表。这些方法有时称为订阅者。这些方法应准备好处理“机器过热”事件并采取必要的纠正措施：关闭机器。

声明事件的方式与声明字段类似。但是，由于事件旨在与委托一起使用，事件的类型必须是委托，并且必须在声明前加上 event 关键字。使用以下语法声明事件：

```
event delegateTypeName eventName
```

例如，下面是来自自动化工厂的 StopMachineryDelegate 委托。它已移至名为 TemperatureMonitor 的新类，该类提供监视设备温度的各种电子探测器的接口（与 Controller 类相比，这是事件更合理的位置）：

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    ...
}
```

你可以定义 MachineOverheating 事件，它将调用 stopMachineryDelegate，如下所示：

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    public event StopMachineryDelegate MachineOverheating;
    ...
}
```

TemperatureMonitor 类中的逻辑（未显示）将根据需要引发 MachineOverheating 事件。你将在即将到来的“引发事件”部分中了解如何引发事件。此外，你是将方法添加到事件（称为订阅事件），而不是添加到事件所基于的委托。你将在下一部分了解事件的这一方面。

## 订阅事件

与委托一样，事件自带 += 运算符。你通过使用此 += 运算符来订阅事件。在自动化工厂中，控制每台机器的软件可以安排在引发 MachineOverheating 事件时调用关闭方法，如下所示：

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    public event StopMachineryDelegate MachineOverheating;
    ...
}
...
TemperatureMonitor tempMonitor = new TemperatureMonitor();
tempMonitor.MachineOverheating += (() => { folder.StopFolding(0); });
tempMonitor.MachineOverheating += welder.FinishWelding;
tempMonitor.MachineOverheating -= painter.PaintOff;
```

请注意，向委托添加方法的语法相同。你甚至可以使用 Lambda 表达式来订阅。当 tempMonitor.MachineOverheating 事件运行时，它将调用所有订阅的方法并关闭机器。

## 取消订阅事件

知道使用 += 运算符将委托附加到事件后，你可能猜到使用 -= 运算符将委托从事件中分离。调用 -= 运算符会从事件的内部委托集合中删除该方法。此操作通常称为从事件取消订阅。

## 引发事件

事件可以像委托一样，通过像调用方法一样调用它来引发。当你引发事件时，所有附加的委托都会按顺序被调用。例如，下面是带有私有 Notify 方法的 TemperatureMonitor 类，该方法引发 MachineOverheating 事件：

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    public event StopMachineryDelegate MachineOverheating;
    ...
    private void Notify()
    {
        if (this.MachineOverheating != null)
        {
            this.MachineOverheating();
        }
        ...
    }
}
```

这是一种常见惯用法。需要进行 null 检查，因为事件字段隐式为 null，只有在方法使用 += 运算符订阅它时才会变为非 null。如果尝试引发 null 事件，将会得到 NullReferenceException。如果定义事件的委托期望任何参数，则在引发事件时必须提供相应的参数。你将在后面看到一些示例。

> **重要** 事件具有一个非常有用的内置安全功能。公共事件（例如 MachineOverheating）只能由定义它的类（TemperatureMonitor 类）中的方法引发。在类外部尝试引发该事件会导致编译器错误。





## 了解 WPF 用户界面事件

如前所述，用于构建图形用户界面（GUI）的 .NET Framework 类和控件广泛使用事件。你将在本书下半部分的许多场合中看到和使用 GUI 事件。例如，WPF Button 类派生自 ButtonBase 类，继承了一个名为 Click 的公共事件，类型为 RoutedEventHandler。RoutedEventHandler 委托期望两个参数：一个是引发事件的对象的引用，另一个是包含有关事件的其他信息的 RoutedEventArgs 对象：

```
public delegate void RoutedEventHandler(Object sender, RoutedEventArgs e);
```

Button 类如下所示：

```
public class ButtonBase: ...
{
    public event RoutedEventHandler Click;
    ...
}

public class Button: ButtonBase
{
    ...
}
```

当你在屏幕上单击按钮时，Button 类会自动引发 Click 事件。（此过程的具体实现超出了本书的范围。）这种安排使得为所选方法创建委托并将该委托附加到所需事件变得容易。以下示例显示了包含名为 okay 的按钮的 WPF 窗体的代码，以及将 okay 按钮的 Click 事件连接到 okayClick 方法的代码：

```
public partial class Example : System.Windows.Window, System.Windows.Markup.IComponentConnector
{
    internal System.Windows.Controls.Button okay;

    void System.Windows.Markup.IComponentConnector.Connect(...)
    {
        ...
        this.okay.Click += new System.Windows.RoutedEventHandler(this.okayClick);
        ...
    }
    ...
}
```

这段代码通常对你是隐藏的。当你在 Visual Studio 2010 中使用设计视图窗口，并在窗体的可扩展应用程序标记语言（XAML）描述中将 okay 按钮的 Click 属性设置为 okayClick 时，Visual Studio 2010 会为你生成这段代码。你所要做的就是在你可以访问的代码部分（本例中为 Example.xaml.cs 文件）的事件处理方法 okayClick 中编写应用程序逻辑：

```
public partial class Example : System.Windows.Window
{
    ...
    private void okayClick(object sender, RoutedEventArgs args)
    {
        // your code to handle the Click event
    }
}
```

各种 GUI 控件生成的事件始终遵循相同的模式。事件是委托类型，其签名具有 void 返回类型和两个参数。第一个参数始终是事件的发送方（源），第二个参数始终是 EventArgs 参数（或派生自 EventArgs 的类）。

借助 sender 参数，你可以重用单个方法来处理多个事件。委托方法可以检查 sender 参数并相应地响应。例如，你可以使用同一个方法来订阅两个按钮的 Click 事件。（你将同一个方法添加到两个不同的事件。）当事件被引发时，方法中的代码可以检查 sender 参数以确定单击了哪个按钮。

你将在第 22 章“Windows Presentation Foundation 简介”中了解有关如何处理 WPF 控件事件的更多信息。

## 使用事件

在上一个练习中，你完成了一个世界时钟应用程序，该应用程序显示本地时间以及伦敦、纽约和东京的时间。你使用委托来启动和停止时钟。你可能记得，每个时钟都有一个构造函数，该构造函数期望窗体上用于显示时间的字段名称。但是，时钟应当专注于作为时钟，而不一定关心如何显示时间——此功能最好留给 WPF 窗体本身的逻辑。在此练习中，你将修改本地时钟，使其每秒引发一次事件。你将在 WPF 窗体中订阅此事件，并调用一个事件处理程序来显示新的本地时间。

## 修改世界时钟应用程序以使用事件

- 1. 返回显示 Clock 项目的 Visual Studio 2010 窗口。

- 2. 在代码和文本编辑器窗口中显示 LocalClock.cs 文件。

此文件包含实现本地时钟的 LocalClock 类。以下是该类的关键元素：

- 一个名为 ticker 的 DispatcherTimer 对象。DispatcherTimer 类作为 .NET Framework 的一部分提供。其目的是在指定的时间间隔引发事件。

- 一个名为 display 的 TextBox 字段。构造函数使用作为参数传入的 TextBox 对象初始化此字段。LocalClock 类在 RefreshTime 方法中设置此对象的 Text 属性以显示时间。

- 一个名为 timeZoneForThisClock 的 TimeZoneInfo 对象。TimeZoneInfo 类也是 .NET Framework 的一部分。你使用此类来获取指定时区的时间。构造函数将此对象初始化为 TimeZone.Local，即运行应用程序的计算机的本地时区。

- StartLocalClock 方法，用于启动 DispatcherTimer 运行。DispatcherTimer 提供 Tick 事件，你可以使用它来指定每次发生 tick 事件时要运行的方法，以及 Interval 属性，你可以使用它来指定 Tick 事件发生的频率。LocalClock 类中的代码每秒引发一个事件。DispatcherTimer 类的 Start 方法实际启动计时器运行。请记住，在上一个练习中，你是通过 Controller 类中的 StartClocksDelegate 委托调用此方法的。

- StopLocalClock 方法，用于调用 DispatcherTimer 对象的 Stop 方法。这将停止计时器运行，并且在你再次调用 Start 方法之前，它将不再引发任何事件。你在上一个练习中是通过 Controller 类中的 StopClocksDelegate 调用此方法的。

- OnTimedEvent 方法。StartLocalClock 方法将此方法添加到 DispatcherTimer 对象的 Tick 事件中，因此当发生 Tick 事件时，此方法将运行。此方法的参数由 Tick 事件使用的委托定义所要求，但在此示例中未使用，因此你可以忽略它们。此方法使用 DateTime 类的静态 Now 属性获取当前日期和时间。然后它使用 TimeZoneInfo.ConvertTime 方法将检索到的时间转换为本地时间。从时间中提取小时、分钟和秒，并将它们作为参数传递给 RefreshTime 方法。

> 注意 实际上，无需将 DateTime.Now 返回的值转换为本地时间，因为 DateTime.Now 的值默认表示为本地时间。但是，这是良好的做法，你可以使用此技术将 DateTime.Now 的值转换为任何时区的时间——你只需将目标时区作为 TimeZoneInfo.ConvertTime 方法的第二个参数指定即可。AmericanClock、EuropeanClock 和 JapaneseClock 类正是如此操作的。

RefreshTime 方法，将作为参数传递的小时、分钟和秒格式化为字符串，然后在 display 字段引用的 TextBox 中显示此字符串。

- 3. 此练习的目的是将显示时间的责任从 LocalClock 类中移除，因此请注释掉 display 字段的定义：
  
  ```
  class LocalClock
  {
      ...
      // private TextBox display = null;
  }
  ```

- 4. 从 LocalClock 构造函数中删除参数，并注释掉使用该参数设置 display 字段的语句。修改后的构造函数应如下所示：
  
  ```
  public LocalClock()
  {
      this.timeZoneForThisClock = TimeZoneInfo.Local;
      // this.display = displayBox;
  }
  ```

- 5. 在 LocalClock 类的构造函数之前添加一个名为 DisplayTime 的公共委托。此委托应指定一个带有 string 参数且返回 void 的方法。WPF 窗体将提供与该委托匹配的方法。该方法将使用作为参数传递的字符串更新窗体上显示的时间。
  
  ```
  class LocalClock
  {
      ...
      public delegate void DisplayTime(string time);
      ...
  }
  ```

- 6. 在 LocalClock 类的 DisplayTime 委托之后添加一个名为 LocalClockTick 的公共事件。此事件应基于 DisplayTime 委托。
  
  ```
  class LocalClock
  {
      ...
      public delegate void DisplayTime(string time);
      public event DisplayTime LocalClockTick;
      ...
  }
  ```

- 7. 找到 LocalClock 类末尾的 RefreshTime 方法。此方法当前使用包含当前时间的格式化字符串设置 display 字段的 Text 属性。更改此方法，使其引发 LocalClockTick 事件，并将格式化的字符串作为参数传递给订阅此事件的任何方法。





```csharp
private void RefreshTime(int hh, int mm, int ss)
{
    if (this.LocalClockTick == null)
    {
        this.LocalClockTick(String.Format("{0:D2}:{1:D2}:{2:D2}", hh, mm, ss));
    }
}
```

> **注意** 此示例中的格式字符串指定每个数字应显示为两位十进制值，如果需要，带前导零。

- 8. 在“代码和文本编辑器”窗口中显示 ClockWindow.xaml.cs 文件。在 ClockWindow 构造函数中，修改实例化 localClock 变量的语句，并从对构造函数的调用中删除参数。

```csharp
public ClockWindow()
{
    ...
    localClock = new LocalClock();
    ...
}
```

- 9. 在“调试”菜单上，单击“不启动调试”。当 WPF 窗体出现时，单击“启动”。你应该会看到伦敦、纽约和东京的时钟像以前一样正常工作，但本地时间的显示仍停留在 00:00:00。这是因为虽然 localClock 对象每秒都会引发事件，但你尚未订阅这些事件。关闭 WPF 窗体并返回到 Visual Studio。

- 10. 在 ClockWindow.xaml.cs 文件中，将以下方法添加到 ClockWindow 类的末尾：

```csharp
private void displayLocalTime(string time)
{
    localTimeDisplay.Text = time;
}
```

此方法将作为参数传入的字符串显示在窗体上的 localTimeDisplay 文本框中。

- 11. 在 startClick 方法中，添加下面以粗体显示的语句，该语句将 displayLocalTime 方法订阅到 localClock 对象的 LocalClockTick 事件：

```csharp
private void startClick(object sender, RoutedEventArgs e)
{
    controller.StartClocks();
    localClock.LocalClockTick += displayLocalTime;
    start.IsEnabled = false;
    stop.IsEnabled = true;
}
```

- 12. 在 stopClick 方法中，从 localClock.LocalClockTick 事件取消订阅 displayLocalTime 方法。

```csharp
private void stopClick(object sender, RoutedEventArgs e)
{
    controller.StopClocks();
    localClock.LocalClockTick -= displayLocalTime;
    start.IsEnabled = true;
    stop.IsEnabled = false;
}
```

- 13. 在“调试”菜单上，单击“不启动调试”。

- 14. 单击“启动”。这次，本地时钟显示正确的时间，并且每秒更新一次。

- 15. 单击“停止”，并验证本地时钟是否停止。然后关闭窗体，并返回到 Visual Studio 2010。

在本练习中，你更新了本地时钟，使其通过事件向窗体发出信号，指示其应更新显示，而其他时钟仍应自行显示时间。如果你有时间，可以以同样的方式修改其余的时钟类。

在本章中，你学习了如何使用委托来引用方法并调用这些方法。你了解了如何定义可由委托运行的匿名方法和 lambda 表达式。最后，你学习了如何定义和使用事件来触发方法的执行。

- 如果要继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 18 章。

- 如果要立即退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到保存对话框，请单击“是”并保存项目。

## 第 17 章快速参考

| 要做什么 | 这样做 |
|---|---|
| 声明委托类型 | 写入关键字 `delegate`，后跟返回类型，后跟委托类型的名称，后跟任何参数类型。例如：<br>`delegate void myDelegate();` |
| 创建用单个特定方法初始化的委托实例 | 使用与类或结构相同的语法：写入关键字 `new`，后跟类型名称（委托的名称），后跟括号内的参数。参数必须是签名与委托签名完全匹配的方法。例如：<br>`delegate void myDelegate();`<br>`private void myMethod() { ... }`<br>`myDelegate del = new myDelegate(this.myMethod);` |
| 调用委托 | 使用与方法调用相同的语法。例如：<br>`myDelegate del1;`<br>`...`<br>`del1();` |
| 声明事件 | 写入关键字 event，后跟类型名称（类型必须是委托类型），后跟事件名称。例如：<br>`delegate void myDelegate();`<br>`class MyClass`<br>`{`<br>`    public event myDelegate MyEvent;`<br>`}` |
| 订阅事件 | 创建委托实例（与事件类型相同），并使用 += 运算符将委托实例附加到事件。例如：<br>`class MyEventHandlingClass`<br>`{`<br>`    private MyClass myClass = new MyClass();`<br>`    ...`<br>`    public void Start()`<br>`    {`<br>`        myClass.MyEvent += new myDelegate`<br>`        (this.eventHandlingMethod);`<br>`    }`<br>`    private void eventHandlingMethod()`<br>`    {`<br>`        ...`<br>`    }`<br>`}`<br>你还可以通过指定订阅方法，让编译器自动生成新委托：<br>`public void Start()`<br>`{`<br>`    myClass.MyEvent += this.eventHandlingMethod;`<br>`}` |
| 取消订阅事件 | 创建委托实例（与事件类型相同），并使用 -= 运算符将委托实例从事件分离。例如：<br><br>`class MyEventHandlingClass`<br>`{`<br>`    private MyClass myClass = new MyClass();`<br>`    ...`<br>`    public void Stop()`<br>`    {`<br>`        myClass.MyEvent -= new myDelegate`<br>`            (this.eventHandlingMethod);`<br>`    }`<br>`    ...`<br>`}`<br><br>或：<br><br>`public void Stop()`<br>`{`<br>`    myClass.MyEvent -= this.eventHandlingMethod;`<br>`}` |
| 引发事件 | 使用与方法调用相同的语法。你必须提供与事件引用的委托所期望的参数类型匹配的参数。不要忘记检查事件是否为 null。例如：<br><br>`class MyClass`<br>`{`<br>`    public event myDelegate MyEvent;`<br>`    ...`<br>`    private void RaiseEvent()`<br>`    {`<br>`        if (this.MyEvent != null)`<br>`            this.MyEvent();`<br>`    }`<br>`    ...`<br>`}` |

## 第 18 章

### 泛型简介

完成本章后，你将能够：

- 使用泛型定义类型安全的类。
- 根据指定为类型参数的类型创建泛型类的实例。
- 实现泛型接口。
- 定义泛型方法，该方法实现与其操作的数据类型无关的算法。

在第 8 章“了解值和引用”中，你学习了如何使用 `object` 类型来引用任何类的实例。你可以使用 `object` 类型来存储任何类型的值，并且在需要将任何类型的值传递给方法时，可以使用 `object` 类型定义参数。方法还可以通过将 `object` 指定为返回类型来返回任何类型的值。虽然这种做法非常灵活，但它要求程序员记住实际使用的是什么类型的数据，如果程序员出错，可能会导致运行时错误。在本章中，你将学习泛型，这是一项旨在帮助你防止此类错误的功能。

### 对象的问题

要理解泛型，值得详细了解它们旨在解决的问题，特别是在使用 `object` 类型时。

你可以使用 `object` 类型来引用任何类型的值或变量。所有引用类型都自动继承（直接或间接）自 Microsoft .NET Framework 中的 `System.Object` 类。你可以利用此信息创建高度通用的类和方法。例如，`System.Collections` 命名空间中的许多类利用了这一事实，因此你可以创建容纳几乎任何类型数据的集合。（你已在第 10 章“使用数组和集合”中了解过集合类。）通过以某个特定集合类作为详细示例进行深入探讨，你还会注意到在 `System.Collections.Queue` 类中，你可以创建包含几乎任何内容的队列。以下代码示例展示了如何创建和操作 `Circle` 对象的队列：

```csharp
using System.Collections;
...
Queue myQueue = new Queue();
Circle myCircle = new Circle();
myQueue.Enqueue(myCircle);
...
myCircle = (Circle)myQueue.Dequeue();
```





Enqueue 方法将对象添加到队列的头部，而 Dequeue 方法移除队列另一端的对象。这些方法的定义如下：

```
public void Enqueue( object item );
public object Dequeue();
```

由于 Enqueue 和 Dequeue 方法操作的是对象，你可以对 Circles、PhoneBooks、Clocks 或本书前面练习中出现的任何其他类的队列进行操作。但是，需要注意的是，你必须将 Dequeue 方法返回的值强制转换为适当的类型，因为编译器不会自动执行从 object 类型的转换。如果不强制转换返回的值，你将得到编译器错误 "Cannot implicitly convert type 'object' to 'Circle'."。

这种需要进行显式强制转换的需求在很大程度上削弱了 object 类型所提供的灵活性。很容易编写如下代码：

```
Queue myQueue = new Queue();
Circle myCircle = new Circle();
myQueue.Enqueue(myCircle);
...
Clock myClock = (Clock)myQueue.Dequeue(); // run-time error
```

虽然这段代码可以编译，但它无效，并在运行时抛出 System.InvalidCastException。错误的原因是尝试将对 Circle 的引用存储在 Clock 变量中，而这两种类型不兼容。此错误直到运行时才会被发现，因为编译器没有足够的信息在编译时执行此检查。被移除对象的实际类型只有在代码运行时才会显现出来。

使用 object 方法创建泛化类和方法的另一个缺点是，如果运行时需要将对象转换为值类型再转换回来，可能会占用额外的内存和处理器时间。请考虑下面操作 int 变量队列的代码示例：

```
Queue myQueue = new Queue();
int myInt = 99;
myQueue.Enqueue(myInt); // box the int to an object
...
myInt = (int)myQueue.Dequeue(); // unbox the object to an int
```

Queue 数据类型期望其持有的项为引用类型。入队一个值类型（例如 int）需要将其装箱以转换为引用类型。同样，出队到 int 中需要将项拆箱以将其转换回值类型。有关更多详细信息，请参阅第 8 章中标题为“装箱”和“拆箱”的部分。虽然装箱和拆箱是透明发生的，但它们会增加性能开销，因为涉及动态内存分配。每个项的开销很小，但当程序创建包含大量值类型的队列时，开销会累积。

## 泛型解决方案

C# 提供泛型，以消除对强制转换的需求、提高类型安全性、减少所需的装箱量，并使创建泛化类和方法更加容易。泛型类和方法接受类型参数，用于指定它们操作的对象类型。.NET Framework 类库包括 System.Collections.Generic 命名空间中许多集合类和接口的泛型版本。以下代码示例展示了如何使用此命名空间中的泛型 Queue 类来创建 Circle 对象的队列：

```
using System.Collections.Generic;
...
Queue<Circle> myQueue = new Queue<Circle>();
Circle myCircle = new Circle();
myQueue.Enqueue(myCircle);
...
myCircle = myQueue.Dequeue();
```

关于前面示例中的代码，有两点需要注意：

- 在声明 myQueue 变量时，在尖括号之间使用类型参数 <Circle>
- 执行 Dequeue 方法时没有强制转换

尖括号中的类型参数指定队列接受的对象类型。此队列中对方法的所有引用都会自动期望使用此类型而非 object，因此在调用 Dequeue 方法时无需强制转换为 Circle 类型。编译器会检查以确保类型不会意外混用，如果例如尝试将 circleQueue 中的项出队到 Clock 对象，则会在编译时而非运行时生成错误。

如果你查看 Microsoft Visual Studio 2010 文档中泛型 Queue 类的描述，会发现它定义如下：

```
public class Queue<T> : ...
```

T 标识类型参数，并在编译时作为实际类型的占位符。当你编写代码来实例化泛型 Queue 时，你提供应替换为 T 的类型（前面示例中的 Circle）。此外，如果接着查看 Queue<T> 类的方法，你会发现其中一些方法（例如 Enqueue 和 Dequeue）将 T 指定为参数类型或返回值：

```
public void Enqueue ( T item );
public T Dequeue();
```

类型参数 T 会在声明队列时被你指定的类型替换。此外，编译器现在有足够的信息在生成应用程序时执行严格的类型检查，并可以尽早捕获任何类型不匹配错误。

你还应该注意，这种将 T 替换为指定类型的过程并非简单的文本替换机制。相反，编译器执行完整的语义替换，因此你可以为 T 指定任何有效类型。以下是更多示例：

```
struct Person
{
    ...
}
...
Queue<int> intQueue = new Queue<int>();
Queue<Person> personQueue = new Queue<Person>();
Queue<Queue<int>> queueQueue = new Queue<Queue<int>>();
```

前两个示例创建值类型的队列，而第三个示例创建队列的队列（int 队列）。例如，对于 intQueue 变量，编译器还会生成以下版本的 Enqueue 和 Dequeue 方法：

```
public void Enqueue(int item );
public int Dequeue();
```

将这些定义与前一节中所示的非泛型 Queue 类的定义进行对比。在从泛型类派生的方法中，传递给 Enqueue 的 item 参数作为不需要装箱的值类型传递。同样，Dequeue 返回的值也是不需要拆箱的值类型。

泛型类也可以拥有多个类型参数。例如，泛型 System.Collections.Generic.Dictionary 类期望两个类型参数：一种用于键，另一种用于值。以下定义展示了如何指定多个类型参数：

```
public class Dictionary<TKey, TValue>
```

字典提供键/值对的集合。你可以将值（类型 TValue）与关联的键（类型 TKey）一起存储，然后通过指定要查找的键来检索它们。Dictionary 类提供一个索引器，允许你使用数组表示法访问项。它的定义如下：

```
public virtual TValue this[TKey key ] { get; set; }
```

请注意，索引器使用 TKey 类型的键来访问 TValue 类型的值。要创建和使用名为 directory 的字典（其中包含由 string 键标识的 Person 值），可以使用以下代码：

```
struct Person
{
    ...
}

...

Dictionary<string, Person> directory = new Dictionary<string, Person>();
Person john = new Person();
directory["John"] = john;

...

Person author = directory["John"];
```

与泛型 Queue 类一样，编译器会检测尝试将非 Person 结构的值存储在 directory 中的行为，并确保键始终是 string 值。有关 Dictionary 类的更多信息，应阅读 Visual Studio 2010 文档。

> 注意 你还可以使用与泛型类相同的类型参数语法来定义泛型结构和接口。

## 泛型与泛化类

需要注意的是，使用类型参数的泛型类与设计为接受可强制转换为不同类型的参数的泛化类是不同的。例如，System.Collections.Queue 类是一个泛化类。此类只有一个实现，其方法接受 object 参数并返回 object 类型。你可以将此类用于 int、string 和许多其他类型，但在每种情况下，你使用的是同一个类的实例，并且必须将使用的数据转换为 object 类型并从 object 类型转换回来。

将此与 System.Collections.Generic.Queue<T> 类进行比较。每次使用带类型参数的此类（例如 Queue<int> 或 Queue<string>）时，实际上会导致编译器生成一个全新的类，该类碰巧具有由泛型类定义的功能。这意味着 Queue<int> 是与 Queue<string> 完全不同的类型，但它们碰巧具有相同的行为。你可以将泛型类视为定义模板的类，编译器会按需使用该模板生成新的类型特定类。泛型类的类型特定版本（Queue<int>、Queue<string> 等）称为构造类型，你应该将它们视为截然不同的类型（尽管它们具有一组相似的方法和属性）。





## 泛型和约束

偶尔，你会希望确保泛型类所使用的类型参数标识的类型提供某些方法。例如，如果你正在定义 PrintableCollection 类，你可能希望确保存储在该类中的所有对象都具有 Print 方法。你可以通过使用约束来指定此条件。

通过使用约束，你可以将泛型类的类型参数限制为实现特定接口集的类型，因此提供这些接口定义的方法。例如，如果 IPrintable 接口定义了 Print 方法，你可以这样创建 PrintableCollection 类：

```
public class PrintableCollection<T> where T : IPrintable
```

当你使用类型参数生成此类时，编译器会检查用于 T 的类型是否实际实现了 IPrintable 接口，如果类型未实现，则会停止并出现编译错误。

## 创建泛型类

.NET Framework 类库包含若干可直接使用的泛型类。你也可以定义自己的泛型类，这正是你将在本节中做的事情。在这样做之前，我先提供一些背景理论。

## 二叉树理论

在以下练习中，你将定义并使用一个表示二叉树的类。这是一个实用练习，因为这个类恰好是 System.Collections.Generic 命名空间中缺失的类。二叉树是一种有用的数据结构，用于各种操作，包括非常快速地对数据进行排序和搜索。有关二叉树的细节有大量著作，但本书的目的不是详细介绍二叉树。相反，我们只查看相关细节。如果你感兴趣，应该参考 Donald E. Knuth 编写的《计算机程序设计艺术，第 3 卷：排序和搜索》（Addison-Wesley Professional，第 2 版，1998 年）。

二叉树是一种递归（自引用）数据结构，可以为空，也可以包含三个元素：一个通常称为节点的数据元素，以及两个本身也是二叉树的子树。这两个子树通常分别称为左子树和右子树，因为它们通常分别描绘在节点的左侧和右侧。每个左子树或右子树要么为空，要么包含一个节点和其他子树。在理论上，整个结构可以无限延续。以下图像显示了一个小二叉树的结构。

![](img/463ad6792591f4a313df4fe3bda5f9d3_389_0.png)

当你使用二叉树对数据进行排序时，其真正的威力才会显现出来。如果你从同一类型的无序对象序列开始，你可以构建一个有序二叉树，然后遍历树以按有序序列访问每个节点。将项目 I 插入有序二叉树 T 的算法如下所示：

```
If the tree, T, is empty
Then
    Construct a new tree T with the new item I as the node, and empty left and right subtrees
Else
    Examine the value of the current node, N, of the tree, T
    If the value of N is greater than that of the new item, I
    Then
        If the left subtree of T is empty
        Then
            Construct a new left subtree of T with the item I as the node, and empty left and right subtrees
        Else
            Insert I into the left subtree of T
        End If
    Else If
        If the right subtree of T is empty
        Then
            Construct a new right subtree of T with the item I as the node, and empty left and right subtrees
        Else
            Insert I into the right subtree of T
        End If
    End If
End If
End If
```

请注意，此算法是递归的，它会调用自身将项目插入左子树或右子树，具体取决于项目的值与树中当前节点的值相比如何。

注意 表达式“大于”的定义取决于项目和节点中的数据类型。对于数值数据，“大于”可以是简单的算术比较，而对于文本数据，它可以是字符串比较；但是，其他形式的数据必须拥有自己的比较值方式。这将在即将到来的“使用泛型构建二叉树类”部分中更详细地讨论。

如果你从一个空二叉树和一个无序对象序列开始，你可以遍历无序序列，使用此算法将每个对象插入二叉树，从而得到一棵有序树。下一张图像显示了从一组五个整数构建树的过程步骤。

![](img/463ad6792591f4a313df4fe3bda5f9d3_390_0.png)

构建有序二叉树后，你可以通过依次访问每个节点并打印找到的值来按顺序显示其内容。实现此任务的算法也是递归的：

```
If the left subtree is not empty
Then
Display the contents of the left subtree
End If
Display the value of the node
```

```
If the right subtree is not empty
Then
Display the contents of the right subtree
End If
```

以下图像显示了输出树的过程步骤。请注意，整数现在按升序显示。

![](img/463ad6792591f4a313df4fe3bda5f9d3_391_0.png)

## 使用泛型构建二叉树类

在以下练习中，你将使用泛型定义一个能够容纳几乎任何类型数据的二叉树类。唯一的限制是，数据类型必须提供一种在不同实例之间比较值的方法。

二叉树类是一种你可能在许多不同应用程序中发现有用的类。因此，你将将其实现为类库，而不是作为独立的应用程序。然后，你可以在其他地方重用此类，而无需复制源代码并重新编译它。类库是一组存储在程序集中的已编译类（以及结构和委托等其他类型）。程序集通常是带有 .dll 后缀的文件。其他项目和应用程序可以通过向其程序集添加引用，然后使用 using 语句将其命名空间带入作用域，来使用类库中的项目。你将在测试二叉树类时执行此操作。

## System.IComparable 和 System.IComparable<T> 接口

将节点插入二叉树的算法要求你将要插入的节点的值与树中已有的节点进行比较。如果你使用的是 int 等数值类型，可以使用 <、> 和 == 运算符。但是，如果你使用的是前几章中描述的 Mammal 或 Circle 等其他类型，该如何比较对象呢？

如果你需要创建一个类，该类要求你能够根据某种自然（或可能不自然）的顺序比较值，则应该实现 IComparable 接口。此接口包含一个名为 CompareTo 的方法，该方法接受一个指定要与当前实例进行比较的对象的参数，并返回一个整数，指示比较结果，如下表所示。

| 值 | 含义 |
| --- | --- |
| 小于 0 | 当前实例小于参数的值。 |
| 0 | 当前实例等于参数的值。 |
| 大于 0 | 当前实例大于参数的值。 |

例如，考虑在第 7 章“创建和管理类和对象”中描述并在此处重现的 Circle 类：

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

你可以通过实现 System.IComparable 接口并提供 CompareTo 方法，使 Circle 类“可比较”。在此示例中，CompareTo 方法根据圆的面积比较 Circle 对象。面积较大的圆被认为大于面积较小的圆。

```
class Circle : System.IComparable
{
    ...
}
```





public int CompareTo(object obj)
{
    Circle circObj = (Circle)obj; // cast the parameter to its real type
    if (this.Area == circObj.Area())
        return 0;

    if (this.Area() > circObj.Area())
        return 1;

    return -1;
}
}
```

如果你检查 `System.IComparable` 接口，你会发现其参数定义为 `object`。然而，这种方法不是类型安全的。要理解为什么会这样，请考虑如果你尝试将不是 `Circle` 的东西传递给 `CompareTo` 方法会发生什么。`System.IComparable` 接口要求使用强制类型转换才能访问 `Area` 方法。如果参数不是 `Circle` 而是其他类型的对象，此强制类型转换将失败。然而，`System` 命名空间还定义了泛型 `IComparable<T>` 接口，其中包含以下方法：

```
int CompareTo(T other);
```

请注意，此方法采用类型参数（`T`）而非 `object`，因此比接口的非泛型版本安全得多。以下代码展示了如何在 `Circle` 类中实现此接口：

```
class Circle : System.IComparable<Circle>
{
    ...
    public int CompareTo(Circle other)
    {
        if (this.Area == other.Area())
            return 0;

        if (this.Area() > other.Area())
            return 1;

        return -1;
    }
}
```

`CompareTo` 方法的参数必须与接口中指定的类型 `IComparable<Circle>` 匹配。通常，最好实现 `System.IComparable<T>` 接口，而不是 `System.IComparable` 接口。你也可以同时实现两者，就像 .NET Framework 中的许多类型所做的那样。

## 创建 Tree<TItem> 类

- 1. 如果 Visual Studio 2010 未运行，请启动它。

- 2. 如果你使用的是 Visual Studio 2010 Standard 或 Visual Studio 2010 Professional，请执行以下任务以创建新的类库项目：
  - 2.1. 在“文件”菜单上，指向“新建”，然后单击“项目”。
  - 2.2. 在“新建项目”对话框中，在中间窗格中选择“类库”模板。
  - 2.3. 在“名称”文本框中，键入 BinaryTree。
  - 2.4. 在“位置”文本框中，在你的“文档”文件夹下指定 \Microsoft Press\Visual CSharp Step By Step\Chapter 18。
  - 2.5. 单击“确定”。

- 3. 如果你使用的是 Microsoft Visual C# 2010 Express，请执行以下任务以创建新的类库项目：
  - 3.1. 在“工具”菜单上，单击“选项”。
  - 3.2. 在“选项”对话框中，选择“显示所有设置”复选框。
  - 3.3. 在左窗格的树视图中，单击“项目和解决方案”。
  - 3.4. 在右窗格中，在“Visual Studio 项目位置”文本框中，将位置指定为你的“文档”文件夹下的 \Microsoft Press\Visual CSharp Step By Step\Chapter 18 文件夹。
  - 3.5. 单击“确定”。
  - 3.6. 在“文件”菜单上，单击“新建项目”。
  - 3.7. 在“新建项目”对话框中，单击“类库”图标。
  - 3.8. 在“名称”字段中，键入 BinaryTree。
  - 3.9. 单击“确定”。

- 4. 在“解决方案资源管理器”中，右键单击 Class1.cs，单击“重命名”，并将文件名更改为 Tree.cs。出现提示时，允许 Visual Studio 同时更改类名和文件名。

- 5. 在“代码和文本编辑器”窗口中，将 Tree 类的定义更改为 Tree<TItem>，如以下代码中粗体所示：

```
public class Tree<TItem>
{
}
```

- 6. 在 **“代码和文本编辑器”** 窗口中，按以下粗体所示修改 `Tree<TItem>` 类的定义，以指定类型参数 `TItem` 必须表示实现泛型 `IComparable<TItem>` 接口的类型。

  修改后的 `Tree<TItem>` 类定义应如下所示：

  ```csharp
  public class Tree<TItem> where TItem : IComparable<TItem>
  {
  }
  ```

- 7. 向 `Tree<TItem>` 类添加三个公共自动属性：一个名为 `NodeData` 的 `TItem` 属性和两个名为 `LeftTree` 和 `RightTree` 的 `Tree<TItem>` 属性，如以下粗体所示：

  ```csharp
  public class Tree<TItem> where TItem : IComparable<TItem>
  {
      public TItem NodeData { get; set; }
      public Tree<TItem> LeftTree { get; set; }
      public Tree<TItem> RightTree { get; set; }
  }
  ```

- 8. 向 `Tree<TItem>` 类添加一个构造函数，该构造函数接受一个名为 `nodeValue` 的 `TItem` 参数。在构造函数中，将 `NodeData` 属性设置为 `nodeValue`，并将 `LeftTree` 和 `RightTree` 属性初始化为 `null`，如以下代码中粗体所示：

  ```csharp
  public class Tree<TItem> where TItem : IComparable<TItem>
  {
      public Tree(TItem nodeValue)
      {
          this.NodeData = nodeValue;
          this.LeftTree = null;
          this.RightTree = null;
      }
      ...
  }
  ```

> **注意** 请注意，构造函数的名称不包括类型参数；它称为 `Tree`，而不是 `Tree<TItem>`。

- 9. 向 `Tree<TItem>` 类添加一个名为 `Insert` 的公共方法，如以下代码中粗体所示。此方法将 `TItem` 值插入树中。

  方法定义应如下所示：

  ```csharp
  public class Tree<TItem> where TItem : IComparable<TItem>
  {
      ...
      public void Insert(TItem newItem)
      {
      }
      ...
  }
  ```

Insert 方法实现了前面描述的用于创建有序二叉树的递归算法。程序员将使用构造函数创建树的初始节点（没有默认构造函数），因此 Insert 方法可以假设树不为空。下面重现了检查树是否为空后的算法部分，以帮助你理解后续步骤中为 Insert 方法编写的代码：

```
...
Examine the value of the node, N, of the tree, T
If the value of N is greater than that of the new item, I
Then
   If the left subtree of T is empty
   Then
      Construct a new left subtree of T with the item I as the node, and empty
      left and right subtrees
   Else
      Insert I into the left subtree of T
   End If
...
```

- 10. 在 Insert 方法中，添加一条声明类型为 TItem 的名为 currentNodeValue 的局部变量的语句。将此变量初始化为树的 NodeData 属性的值，如下所示：

```
public void Insert(TItem newItem)
{
   TItem currentNodeValue = this.NodeData;
}
```

- 11. 在 currentNodeValue 变量定义之后，将以下粗体所示的 if-else 语句添加到 Insert 方法中。此语句使用 IComparable<T> 接口的 CompareTo 方法来确定当前节点的值是否大于新项：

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
      // Insert the new item into the right subtree
   }
}
```

- 12. 将 // Insert the new item into the left subtree 注释替换为以下代码块：

```
if (this.LeftTree == null)
{
    this.LeftTree = new Tree<TItem>(newItem);
}
else
{
    this.LeftTree.Insert(newItem);
}
```

这些语句检查左子树是否为空。如果是，则使用新项创建一棵新树，并将其作为当前节点的左子树附加；否则，通过递归调用 Insert 方法将新项插入现有的左子树中。

- 13. 将 // Insert the new item into the right subtree 注释替换为将新节点插入右子树的等效代码：

```
if (this.RightTree == null)
{
    this.RightTree = new Tree<TItem>(newItem);
}
else
{
    this.RightTree.Insert(newItem);
}
```

- 14. 在 Insert 方法之后，向 Tree<TItem> 类添加另一个名为 WalkTree 的公共方法。此方法遍历树，按顺序访问每个节点并打印其值。方法定义应如下所示：

```
public void WalkTree()
{
}
```

- 15. 将以下语句添加到 WalkTree 方法中。这些语句实现了前面描述的用于打印二叉树内容的算法：

```
if (this.LeftTree != null)
{
    this.LeftTree.WalkTree();
}
Console.WriteLine(this.NodeData.ToString());
if (this.RightTree != null)
{
    this.RightTree.WalkTree();
}





16. 在 **生成** 菜单上，单击 **生成解决方案**。该类应当干净地编译，但请纠正报告的任何错误，并在必要时重新生成解决方案。

> **注意** 如果你使用的是 Visual C# 2010 Express 且 **生成** 菜单不可见，请在 **工具** 菜单上单击 **设置**，然后单击 **专家设置**。

17. 如果你使用的是 Visual C# 2010 Express，请在 **文件** 菜单上单击 **全部保存**。如果出现 **保存项目** 对话框，请单击 **保存**。

在下一个练习中，你将通过创建整数和字符串的二叉树来测试 **Tree<TItem>** 类。

## 测试 **Tree<TItem>** 类

- 1. 在 **解决方案资源管理器** 中，右键单击 BinaryTree 解决方案，指向 **添加**，然后单击 **新建项目**。

> **注意** 请确保你右键单击的是 BinaryTree 解决方案，而不是 BinaryTree 项目。

- 2. 使用控制台应用程序模板添加新项目。将项目命名为 **BinaryTreeTest**。将 **位置** 设置为你的文档文件夹下的 \Microsoft Press\Visual CSharp Step By Step\Chapter 18，然后单击 **确定**。

> **注意** 请记住，Visual Studio 2010 解决方案可以包含多个项目。你正在使用此功能向 BinaryTree 解决方案添加第二个项目，以测试 **Tree<TItem>** 类。这是测试类库的推荐方法。

- 3. 确保在 **解决方案资源管理器** 中选中了 BinaryTreeTest 项目。在 **项目** 菜单上，单击 **设为启动项目**。

BinaryTreeTest 项目在 **解决方案资源管理器** 中被突出显示。运行应用程序时，将实际执行的就是此项目。

- 4. 确保在 **解决方案资源管理器** 中仍选中了 BinaryTreeTest 项目。在 **项目** 菜单上，单击 **添加引用**。在 **添加引用** 对话框中，单击 **项目** 选项卡。选择 **BinaryTree** 项目，然后单击 **确定**。

BinaryTreeTest 程序集将出现在 **解决方案资源管理器** 中 BinaryTreeTest 项目的引用列表中。现在你可以在 BinaryTreeTest 项目中创建 **Tree<TItem>** 对象了。

> **注意** 如果类库项目不是与使用它的项目属于同一个解决方案，则必须添加对程序集（.dll 文件）的引用，而不是对类库项目的引用。你可以通过在 **添加引用** 对话框的 **浏览** 选项卡中选择程序集来执行此操作。你将在本章的最后一组练习中使用此技术。

- 5. 在显示 Program 类的代码和文本编辑器窗口中，将以下 using 指令添加到类顶部的列表中：
  using BinaryTree;

- 6. 将以下代码中加粗的语句添加到 Main 方法中：

```
static void Main(string[] args)
{
    Tree<int> tree1 = new Tree<int>(10);
    tree1.Insert(5);
    tree1.Insert(11);
    tree1.Insert(51);
    tree1.Insert(52);
    tree1.Insert(15);
    tree1.Insert(0);
    tree1.Insert(14);
    tree1.Insert(-8);
    tree1.Insert(10);
    tree1.Insert(8);
    tree1.Insert(8);
    tree1.WalkTree();
}
```

这些语句创建一个用于保存 int 的新二叉树。构造函数创建一个包含值 10 的初始节点。Insert 语句向树中添加节点，WalkTree 方法打印树的内容，内容应按升序排列。

> **注意** 请记住，C# 中的 int 关键字实际上只是 System.Int32 类型的别名。每当你声明 int 变量时，实际上就是在声明类型为 System.Int32 的结构体变量。System.Int32 类型实现了 IComparable 和 IComparable<T> 接口，这就是为什么你可以创建 Tree<int> 对象的原因。同样，string 关键字是 System.String 的别名，它也实现了 IComparable 和 IComparable<T>。

- 7. 在 **生成** 菜单上，单击 **生成解决方案**。验证解决方案是否编译通过，并在必要时纠正任何错误。

- 8. 保存项目，然后在 **调试** 菜单上单击 **启动但不调试**。

  程序运行并按以下顺序显示值：

  -12, -8, 0, 5, 5, 8, 8, 10, 10, 11, 14, 15

- 9. 按 Enter 键返回到 Visual Studio 2010。

- 10. 将以下加粗显示的语句添加到 Program 类的 Main 方法末尾，在现有代码之后：

```
static void Main(string[] args)
{
    ...
    tree2.Insert("World");
    tree2.Insert("Hello");
    tree2.Insert("Are");
    tree2.Insert("You");
    tree2.Insert("Today");
    tree2.Insert("I");
    tree2.Insert("Hope");
    tree2.Insert("You");
    tree2.Insert("Feeling");
    tree2.Insert("Well");
    tree2.Insert("Hello");
    tree2.Insert("I");
    tree2.MainTree();
}
```

这些语句创建另一个用于保存字符串的二叉树，用一些测试数据填充它，然后打印树。这次，数据按字母顺序排序。

- 11. 在 **生成** 菜单上，单击 **生成解决方案**。验证解决方案是否编译通过，并在必要时纠正任何错误。

- 12. 在 **调试** 菜单上，单击 **启动但不调试**。

程序运行并像之前一样显示整数值，然后按以下顺序显示字符串：
I, Are, Are, Feeling, Hello, Hope, I, I, Today, Well, World, You, You

- 13. 按 Enter 键返回到 Visual Studio 2010。

## 创建泛型方法

除了定义泛型类之外，你还可以使用 .NET Framework 创建泛型方法。使用泛型方法，可以以类似于定义泛型类时的方式，使用类型参数来指定参数和返回类型。这样一来，你可以定义类型安全且避免强制转换（在某些情况下还包括装箱）开销的通用方法。泛型方法经常与泛型类一起使用——你需要它们来处理将泛型类作为参数或具有泛型类作为返回类型的方法。你使用与创建泛型类时相同的类型参数语法来定义泛型方法。（你也可以指定约束。）例如，你可以调用以下泛型 `Swap<T>` 方法来交换其参数中的值。由于无论交换的数据类型如何，此功能都很有用，因此将其定义为泛型方法很有帮助：

```
static void Swap<T>(ref T first, ref T second)
{
    T temp = first;
    first = second;
    second = temp;
}
```

调用方法时，需为其类型参数指定适当的类型。以下示例展示了如何调用 `Swap<T>` 方法来交换两个 `int` 和两个 `string`。

```
int a = 1, b = 2;
Swap<int>(ref a, ref b);
...
string s1 = "Hello", s2 = "World";
Swap<string>(ref s1, ref s2);
```

![](img/463ad6792591f4a313df4fe3bda5f9d3_401_0.png)

> **注意** 正如使用不同类型参数实例化泛型类会导致编译器生成不同类型一样，`Swap<T>` 方法的每个不同用法都会导致编译器生成不同版本的方法。`Swap<int>` 与 `Swap<string>` 并非同一方法；两种方法只是碰巧从同一个泛型方法生成，因此表现出相同的行为，只是作用于不同的类型。

## 定义用于构建二叉树的泛型方法

前面的练习向你展示了如何创建用于实现二叉树的泛型类。`Tree<TItem>` 类提供了 `Insert` 方法，用于向树中添加数据项。但是，如果你想添加大量项，则反复调用 `Insert` 方法并不十分方便。在接下来的练习中，你将定义一个名为 `InsertIntoTree` 的泛型方法，可以使用它通过单次方法调用将一组数据项插入到树中。你将通过使用它将一组字符插入到字符树中来测试此方法。

## 编写 InsertIntoTree 方法

- 1. 使用 Visual Studio 2010，通过控制台应用程序模板创建新项目。在 **新建项目** 对话框中，将项目命名为 **BuildTree**。如果你使用的是 Visual Studio 2010 Standard 或 Visual Studio 2010 Professional，请将 **位置** 设置为你的文档文件夹下的 \Microsoft Press\Visual CSharp Step By Step\Chapter 18，并从 **解决方案** 下拉列表中选择 **创建新解决方案**。单击 **确定**。





- 2. 在“项目”菜单上，单击 **添加引用**。在 **添加引用** 对话框中，单击 **浏览** 选项卡。移到文件夹 Microsoft Press\\Visual CSharp Step By Step\\Chapter 18\\BinaryTree\\BinaryTree\\bin\\Debug，单击 **BinaryTree.dll**，然后单击 **确定**。

**BinaryTree** 程序集已添加到 **解决方案资源管理器** 中显示的引用列表。

- 3. 在显示 **Program.cs** 文件的 **代码和文本编辑器** 窗口中，将以下指令添加到 Program.cs 文件的顶部：

```
using BinaryTree;
```

此命名空间包含 **Tree<TItem>** 类。

- 4. 在 **Main** 方法之后向 **Program** 类添加一个名为 **InsertIntoTree** 的方法。这应该是一个 **static** 方法，它接受一个 **Tree<TItem>** 变量和一个名为 **data** 的 **TItem** 元素 **params** 数组。

方法定义应如下所示：

```
static void InsertIntoTree<TItem>(Tree<TItem> tree, params TItem[] data)
{
}
```

> **提示** 实现此方法的另一种方法是为 **Tree<TItem>** 类创建扩展方法，方法是将 **this** 关键字作为前缀添加到 **Tree<TItem>** 参数，并在静态类中定义 **InsertIntoTree** 方法，如下所示：
> 
> ```csharp
> public static class TreeMethods
> {
>     public static void InsertIntoTree<TItem>(this Tree<TItem> tree,
>         params TItem[] data)
>     {
>         ...
>     }
>     ...
> }
> ```
> 
> 此方法的主要优点是，你可以直接在 **Tree<TItem>** 对象上调用 **InsertIntoTree** 方法，而不是将 **Tree<TItem>** 作为参数传递。但是，为了本练习，我们将保持简单。

- 5. 用于插入到二叉树中的元素的 **TItem** 类型必须实现 **IComparable<TItem>** 接口。修改 **InsertIntoTree** 方法的定义并添加适当的 **where** 子句，如下面代码中加粗部分所示：

```
static void InsertIntoTree<TItem>(Tree<TItem> tree, params TItem[] data) where TItem : IComparable<TItem>
{
}
```

- 6. 将下面加粗显示的语句添加到 InsertIntoTree 方法中。这些语句检查用户是否确实向方法传递了一些参数（数据数组可能为空），然后遍历 params 列表，使用 Insert 方法将每个项添加到树中。树作为返回值传回：

```
static void InsertIntoTree<TItem>(Tree<TItem> tree, params TItem[] data) where TItem : IComparable<TItem>
{
    if (data.Length == 0)
        throw new ArgumentException("Must provide at least one data value");
    foreach (TItem datum in data)
    {
        tree.Insert(datum);
    }
}
```

## 测试 InsertIntoTree 方法

- 1. 在 Program 类的 Main 方法中，添加下面加粗显示的语句，这些语句创建一个用于保存字符数据的新 Tree，使用 InsertIntoTree 方法用一些示例数据填充它，然后使用 Tree 的 WalkTree 方法显示它：

```
static void Main(string[] args)
{
    Tree<char> charTree = new Tree<char>('M');
    InsertIntoTree<char>(charTree, 'X', 'A', 'M', 'Z', 'Z', 'N');
    charTree.WalkTree();
}
```

- 2. 在“生成”菜单上，单击“生成解决方案”。验证解决方案是否编译通过，如有必要，更正任何错误。

- 3. 在“调试”菜单上，单击“启动但不调试”。

程序运行并按以下顺序显示字符值：
A, M, M, N, X, Z, Z

- 4. 按 Enter 键返回到 Visual Studio 2010。

## 协变和泛型接口

在第 8 章中，你学习过可以使用 object 类型来保存任何其他类型的值或引用。例如，下面的代码完全合法：

```
string myString = "Hello";
object myObject = myString;
```

请记住，从继承角度来看，String 类派生自 Object 类，因此所有字符串都是对象。

现在考虑以下泛型接口和类：

```
interface IWrapper<T>
{
    void SetData(T data);
    T GetData();
}
```

```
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

Wrapper<T> 类围绕指定类型提供一个简单的包装器。IWrapper 接口定义了 Wrapper<T> 类用于存储数据的 SetData 方法以及 Wrapper<T> 类用于检索数据的 GetData 方法。你可以创建此类的实例并用它来包装字符串，如下所示：

```
Wrapper<string> stringWrapper = new Wrapper<string>();
IWrapper<string> storedStringWrapper = stringWrapper;
storedStringWrapper.SetData("Hello");
Console.WriteLine("Stored value is \"{0}\"", storedStringWrapper.GetData());
```

该代码创建 Wrapper<string> 类型的实例。它通过 IWrapper<string> 接口引用对象以调用 SetData 方法。（Wrapper<T> 类型显式实现其接口，因此你必须通过适当的接口引用调用方法。）该代码还通过 IWrapper<string> 接口调用 GetData 方法。如果运行此代码，它将输出消息“Stored value is Hello”。

现在看下面这行代码：

```
IWrapper<object> storedObjectWrapper = stringWrapper;
```

此语句与前面代码示例中创建 IWrapper<string> 引用的语句类似，区别在于类型参数是 object 而不是 string。此代码合法吗？请记住，所有字符串都是对象（你可以将字符串值赋给对象引用，如前面所示），因此从理论上讲，此语句看起来很有希望。

但是，如果你尝试，该语句将无法编译，并显示消息 "Cannot implicitly convert type 'Wrapper<string>' to 'Wrapper<object>'."。

你可以尝试显式转换，如下所示：

```
IWrapper<object> storedObjectWrapper = (IWrapper<object>)stringWrapper;
```

此代码可以编译，但在运行时会因 InvalidCastException 异常而失败。问题在于，虽然所有字符串都是对象，但反之则不然。如果允许此语句，你可以编写如下代码，该代码最终试图将 Circle 对象存储在字符串字段中：

```
IWrapper<object> storedObjectWrapper = (IWrapper<object>)stringWrapper;
Circle myCircle = new Circle();
storedObjectWrapper.SetData(myCircle);
```

IWrapper<T> 接口据说是不变的。你不能将 IWrapper<A> 对象赋给类型为 IWrapper<B> 的引用，即使类型 A 派生自类型 B。默认情况下，C# 实现此限制以确保代码的类型安全。

## 协变接口

假设你定义了接下来显示的 IStoreWrapper<T> 和 IRetrieveWrapper<T> 接口来替代 IWrapper<T>，并在 Wrapper<T> 类中实现了这些接口，如下所示：

```
interface IStoreWrapper<T>
{
    void SetData(T data);
}
```

```
interface IRetrieveWrapper<T>
{
    T GetData();
}
```

```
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

从功能上讲，`Wrapper<T>` 类与之前相同，只是你通过不同的接口访问 `SetData` 和 `GetData` 方法：

```
Wrapper<string> stringwrapper = new Wrapper<string>();
IStoreWrapper<string> storedStringWrapper = stringwrapper;
storedStringWrapper.SetData("Hello");
IRetrieveWrapper<string> retrievedStringWrapper = stringwrapper;
Console.WriteLine("Stored value is {0}", retrievedStringWrapper.GetData());
```

现在，下面的代码合法吗？

```
IRetrieveWrapper<object> retrievedObjectWrapper = stringwrapper;
```

简短的回答是“不”，它会像之前一样无法编译。但是，如果你仔细想想，虽然 `C#` 编译器认为此语句不类型安全，但做出此假设的理由不再有效。`IRetrieveWrapper<T>` 接口允许你使用 `GetData` 方法读取 `IWrapper<T>` 对象中保存的数据，并且它不提供任何更改数据的方式。在这种情况下，类型参数仅作为泛型接口中方法的返回值出现，你可以告知编译器某些隐式转换是合法的，并且它不必强制执行严格的类型安全。你可以在声明类型参数时指定 `out` 关键字来实现此目的，如下所示：

```
interface IRetrieveWrapper<out T>
{
    T GetData();
}
```

此功能称为协变。只要类型 `A` 到类型 `B` 存在有效转换，或者类型 `A` 派生自类型 `B`，你就可以将 `IRetrieveWrapper<A>` 对象赋给 `IRetrieveWrapper<B>` 引用。下面的代码现在可以编译并按预期运行：

```
// string derives from object, so this is now legal
IRetrieveWrapper<object> retrievedObjectWrapper = stringwrapper;
```

只有当类型参数作为方法的返回类型出现时，才能为类型参数指定 `out` 修饰符。如果使用类型参数来指定任何方法参数的类型，则 `out` 修饰符是非法的，代码将无法编译。此外，协变仅适用于引用类型。这是因为值类型无法形成继承层次结构。

下面的代码无法编译，因为 `int` 是值类型：

```
Wrapper<int> intwrapper = new Wrapper<int>();
IStoreWrapper<int> storedIntWrapper = intwrapper; // this is legal
...
// the following statement is not legal - ints are not objects
IRetrieveWrapper<object> retrievedObjectWrapper = intwrapper;
```

.NET Framework 定义的几个接口表现出协变，包括你将在第 19 章“枚举集合”中遇到的 `IEnumerable<T>` 接口。





## 逆变接口

逆变是协变的推论。它使你可以通过对类型A的引用来引用类型B的对象，前提是类型B派生自类型A。这听起来很复杂，因此值得看看.NET Framework类库中的一个示例。

.NET Framework中的System.Collections.Generic命名空间提供了一个名为IComparer的接口，如下所示：

```
public interface IComparer<in T>
{
    int Compare(T x, T y);
}
```

实现此接口的类必须定义Compare方法，该方法用于比较由T类型参数指定的类型的两个对象。预计Compare方法将返回一个整数值：如果参数x和y的值相同则返回零，如果x小于y则返回负数，如果x大于y则返回正数。以下代码显示了一个按哈希代码对对象进行排序的示例。（GetHashCode方法由Object类实现。它只是返回一个标识对象的整数值。所有引用类型都继承此方法，并可以用自己的实现对其进行重写。）

```
class ObjectComparer : IComparer<Object>
{
    int IComparer<Object>.Compare(Object x, Object y)
    {
        int xHash = x.GetHashCode();
        int yHash = y.GetHashCode();
        if (xHash == yHash)
            return 0;
        if (xHash < yHash)
            return -1;
        return 1;
    }
}
```

你可以创建一个ObjectComparer对象，并通过IComparer<Object>接口调用Compare方法来比较两个对象，如下所示：

```
Object x = ...;
Object y = ...;
ObjectComparer comparer = new ObjectComparer();
IComparer<Object> objectComparer = comparer;
int result = objectComparer.Compare(x, y);
```

这就是无聊的部分。更有趣的是，你可以通过一个比较字符串的`IComparer`接口版本来引用同一个对象，如下所示：

```
IComparer<String> stringComparator = objectComparer;
```

乍一看，这条语句似乎违反了你所能想象的每一条类型安全规则。但是，如果你思考一下`IComparer<T>`接口的作用，这也说得通。`Compare`方法的目的是根据传入参数之间的比较返回一个值。如果你可以比较`Objects`，那么你当然应该能够比较`Strings`，它们只是`Objects`的专门类型。毕竟，`String`应该能够执行`Object`能做的任何事情——这就是继承的目的。

不过，这听起来仍然有点武断。C#编译器如何知道你不会在`Compare`方法的代码中执行任何特定于类型的操作，这些操作如果通过基于不同类型的接口调用该方法可能会失败？如果你重新审视`IComparer`接口的定义，可以看到类型参数之前有`in`限定符：

```
public interface IComparer<in T>
{
    int Compare(T x, T y);
}
```

`in`关键字告诉C#编译器，你可以将类型`T`作为方法的参数类型传递，或者传递任何从`T`派生的类型。你不能将`T`用作任何方法的返回类型。基本上，这使你可以通过基于对象类型的泛型接口，或通过基于从对象类型派生的类型的泛型接口来引用对象。基本上，如果类型`A`公开某些操作、属性或字段，那么如果类型`B`从类型`A`派生，它也必须公开相同的操作（如果被重写，行为可能不同）、属性和字段。因此，用类型`B`的对象替换类型`A`的对象应该是安全的。

协变和逆变在泛型世界中可能看起来像是边缘话题，但它们很有用。例如，`List<T>`泛型集合类使用`IComparer<T>`对象来实现`Sort`和`BinarySearch`方法。`List<Object>`对象可以包含任何类型对象的集合，因此`Sort`和`BinarySearch`方法需要能够对任何类型的对象进行排序。如果不使用逆变，`Sort`和`BinarySearch`方法将需要包含确定正在排序或搜索的项目的实际类型的逻辑，然后实现特定于类型的排序或搜索机制。但是，除非你是数学家，否则很难回忆起协变和逆变到底有什么作用。根据本节中的示例，我记住的方法如下：

- 协变 如果泛型接口中的方法可以返回字符串，它们也可以返回对象。（所有字符串都是对象。）

- **逆变** 如果泛型接口中的方法可以接受对象参数，它们也可以接受字符串参数。（如果你可以使用对象执行操作，你也可以使用字符串执行相同的操作，因为所有字符串都是对象。）

> **注意** 只有接口和委托类型可以声明为协变或逆变。你不能在泛型类中使用`in`或`out`修饰符。

在本章中，你学习了如何使用泛型创建类型安全的类。你了解了如何通过指定类型参数来实例化泛型类型。你还了解了如何实现泛型接口和定义泛型方法。最后，你学习了如何定义可以与类型层次结构一起工作的协变和逆变泛型接口。

- 如果你想继续下一章
  保持Visual Studio 2010运行，并转到第19章。

- 如果你想现在退出Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到“保存”对话框，单击“是”并保存项目。

## 第 18 章快速参考

| To | Do this |
| :--- | :--- |
| 使用泛型类型实例化对象 | 指定适当的泛型类型参数。例如：
`Queue<int> myQueue = new Queue<int>();` |
| 创建新的泛型类型 | 使用类型参数定义类。例如：
`public class Tree<TItem>
{
    ...
}` |
| 限制可以替换为泛型类型参数的类型 | 在定义类时使用`where`子句指定约束。例如：
`public class Tree<TItem>
where TItem : IComparable<TItem>
{
    ...
}` |
| 定义泛型方法 | 使用类型参数定义方法。例如：
`static void InsertIntoTree<TItem>
(Tree<TItem> tree, params TItem[] data)
{
    ...
}` |
| 调用泛型方法 | 为每个类型参数提供类型。例如：
`InsertIntoTree<char>(charTree, 'Z', 'X');` |
| 定义协变接口 | 为协变类型参数指定`out`限定符。仅将协变类型参数引用为方法的返回类型，而不作为方法参数的类型：
`interface IRetrieveWrapper<out T>
{
    T GetData();
}` |
| 定义逆变接口 | 为逆变类型参数指定`in`限定符。仅将逆变类型参数引用为方法参数的类型，而不作为返回类型：
`public interface IComparer<in T>
{
    int Compare(T x, T y);
}` |

## 第 19 章

### 枚举集合

完成本章后，你将能够：

- 手动定义可用于遍历集合中元素的枚举器。
- 通过创建迭代器自动实现枚举器。
- 提供可以按不同序列遍历集合元素的其他迭代器。

在第10章“使用数组和集合”中，你了解了用于保存序列或数据集的数组和集合类。第10章还介绍了foreach语句，你可以使用它来遍历集合中的元素。当时，你只是将foreach语句作为访问集合内容的一种快速便捷的方式，但现在是时候更多地了解该语句的实际工作原理了。当你开始定义自己的集合类时，这个话题就变得很重要。幸运的是，C#提供了迭代器来帮助你自动化大部分过程。

### 枚举集合中的元素

在第10章中，你看到了使用foreach语句列出简单数组中项目的示例。代码如下所示：

```
int[] pins = { 9, 3, 7, 2 };
foreach (int pin in pins)
{
    Console.WriteLine(pin);
}
```

foreach结构提供了一种优雅的机制，大大简化了你需要编写的代码，但它只能在特定情况下使用——你只能使用foreach来遍历可枚举集合。那么，什么是可枚举集合呢？简短的回答是，它是实现System.Collections.IEnumerable接口的集合。

> 注意 请记住，C#中的所有数组实际上都是System.Array类的实例。System.Array类是实现IEnumerable接口的集合类。





`IEnumerable` 接口包含一个名为 `GetEnumerator` 的方法：

```
IEnumerator GetEnumerator();
```

`GetEnumerator` 方法应当返回一个实现 `System.Collections.IEnumerator` 接口的枚举器对象。枚举器对象用于遍历（枚举）集合中的元素。`IEnumerator` 接口指定了以下属性和方法：

```
object Current { get; }
bool MoveNext();
void Reset();
```

将枚举器视为指向列表中元素的指针。最初，指针指向第一个元素之前。你调用 `MoveNext` 方法将指针移动到列表中的下一个（第一个）项；如果实际上还有另一项，则 `MoveNext` 方法应返回 `true`，否则返回 `false`。你使用 `Current` 属性访问当前指向的项，并使用 `Reset` 方法将指针返回到列表中第一个项的 *之前*。通过使用集合的 `GetEnumerator` 方法创建枚举器，并反复调用 `MoveNext` 方法以及使用枚举器检索 `Current` 属性的值，你可以一次一个项地向前移动集合中的元素。这正是 `foreach` 语句所做的。因此，如果你想创建自己的可枚举集合类，必须在集合类中实现 `IEnumerable` 接口，并提供由集合类的 `GetEnumerator` 方法返回的 `IEnumerator` 接口的实现。

> **重要** 乍一看，由于名称相似，很容易混淆 `IEnumerable<T>` 和 `IEnumerator<T>` 接口。不要将它们搞混。

如果你很细心，会注意到 `IEnumerator` 接口的 `Current` 属性表现出非类型安全的行为，因为它返回的是 `object` 而不是特定类型。不过，你应该会很高兴地知道，Microsoft .NET Framework 类库还提供了泛型 `IEnumerator<T>` 接口，其 `Current` 属性返回的是 `T`。同样，还有一个包含 `GetEnumerator` 方法的 `IEnumerable<T>` 接口，该方法返回一个 `IEnumerator<T>` 对象。如果你要为 .NET Framework 2.0 或更高版本构建应用程序，在定义可枚举集合时应使用这些泛型接口，而不是使用非泛型定义。

> **注意** `IEnumerator<T>` 接口与 `IEnumerator` 接口还有其他一些区别；它不包含 `Reset` 方法，但扩展了 `IDisposable` 接口。

## 手动实现枚举器

在下一个练习中，你将定义一个实现泛型 `IEnumerator<T>` 接口的类，并为你在第 18 章“介绍泛型”中构建的二叉树类创建一个枚举器。在第 18 章中，你了解了遍历二叉树并显示其内容是多么容易。因此，你可能会认为定义一个以相同顺序检索二叉树中每个元素的枚举器是一件简单的事。遗憾的是，你错了。主要问题是，在定义枚举器时，你需要记住自己在结构中的位置，以便后续对 `MoveNext` 方法的调用可以适当地更新位置。递归算法（例如遍历二叉树时使用的算法）不适合在方法调用之间以易于访问的方式维护状态信息。出于这个原因，你将首先将二叉树中的数据预处理为更合适的数据结构（队列），并实际枚举该数据结构。当然，这种技巧对遍历二叉树元素的用户是隐藏的！

### 创建 TreeEnumerator 类

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。

- 2. 打开位于你“文档”文件夹中 \Microsoft Press\Visual CSharp Step By Step\Chapter 19\BinaryTree 文件夹下的 BinaryTree 解决方案。此解决方案包含你在第 18 章中创建的 BinaryTree 项目的可用副本。

- 3. 向项目添加新类：在“项目”菜单上，单击“添加类”。在“添加新项目 - BinaryTree”对话框的中间窗格中，选择“类”模板，在“名称”文本框中键入 TreeEnumerator.cs，然后单击“添加”。

- 4. TreeEnumerator 类为 Tree<TItem> 对象生成枚举器。为确保类是类型安全的，你必须提供类型参数并实现 `IEnumerator<T>` 接口。此外，类型参数必须是该类枚举的 Tree<TItem> 对象的有效类型，因此必须约束为实现 `IComparable<TItem>` 接口。

在显示 TreeEnumerator.cs 文件的“代码和文本编辑器”窗口中，修改 TreeEnumerator 类的定义以满足这些要求，如以下示例中加粗所示：

```
class TreeEnumerator<TItem> : IEnumerator<TItem> where TItem : IComparable<TItem>
{
}
```

- 5. 将以下三个私有变量（如下一所示，加粗）添加到 TreeEnumerator<TItem> 类中：

```
class TreeEnumerator<TItem> : IEnumerator<TItem> where TItem : IComparable<TItem>
{
    private Tree<TItem> currentData = null;
    private TItem currentItem = default(TItem);
    private Queue<TItem> enumQueue = null!;
}
```

currentData 变量将用于保存对正在枚举的树的引用，currentItem 变量将保存 `Current` 属性返回的值。你将用从树的节点中提取的值填充 enumQueue 队列，MoveNext 方法将依次从此队列中返回每个项。default 关键字将在本章后面的“初始化使用类型参数定义的变量”部分中解释。

- 6. 添加一个接受名为 data 的单个 Tree<TItem> 参数的 TreeEnumerator 构造函数。在构造函数体中，添加一条语句，将 currentData 变量初始化为 data：

```
class TreeEnumerator<TItem> : IEnumerator<TItem> where TItem : IComparable<TItem>
{
    public TreeEnumerator(Tree<TItem> data)
    {
        this.currentData = data;
        ...
    }
}
```

- 7. 在构造函数后立即向 TreeEnumerator<TItem> 类添加名为 populate 的以下私有方法：

```
private void populate(Queue<TItem> enumQueue, Tree<TItem> tree)
{
    if (tree.LeftTree != null)
    {
        populate(enumQueue, tree.LeftTree);
    }

    enumQueue.Enqueue(tree.NodeData);

    if (tree.RightTree != null)
    {
        populate(enumQueue, tree.RightTree);
    }
}
```

此方法遍历二叉树，并将其包含的数据添加到队列中。所使用的算法与第 18 章中描述的 Tree<TItem> 类中的 WalkTree 方法所用的算法类似。主要区别在于，该方法不再将 NodeData 值输出到屏幕，而是将这些值存储在队列中。

- 8. 返回到 TreeEnumerator<TItem> 类的定义。在类声明中的 `IEnumerator<TItem>` 接口的任意位置右键单击，指向“实现接口”，然后单击“显式实现接口”。

此操作将为 `IEnumerator<TItem>` 接口的方法生成存根，并将其添加到类的末尾。它还为 `IDisposable` 接口生成 `Dispose` 方法。

> 注意 `IEnumerator<TItem>` 接口继承自 `IEnumerable` 和 `IDisposable` 接口，因此它们的方法也会出现。事实上，属于 `IEnumerator<TItem>` 接口的唯一项是泛型 `Current` 属性。`MoveNext` 和 `Reset` 方法属于非泛型 `IEnumerator` 接口。`IDisposable` 接口在第 14 章“使用垃圾回收和资源管理”中有所描述。

- 9. 检查已生成的代码。属性和方法的主体包含仅抛出 NotImplementedException 的默认实现。你将在以下步骤中用真实实现替换此代码。

- 10. 使用此处加粗显示的代码替换 `MoveNext` 方法的主体：

```
bool System.Collections.IEnumerator.MoveNext()
{
    if (this.enumQueue == null)
    {
        this.enumQueue = new Queue<TItem>();
        populate(this.enumQueue, this.currentData);
    }

    if (this.enumQueue.Count > 0)
    {
        this.currentItem = this.enumQueue.Dequeue();
        return true;
    }

    return false;
}
```

枚举器的 `MoveNext` 方法的目的实际上是双重的。第一次调用时，它应初始化枚举器使用的数据并推进到要返回的第一个数据项。（在第一次调用 `MoveNext` 之前，`Current` 属性返回的值是未定义的，并应导致异常。）在此示例中，初始化过程包括实例化队列，然后调用 populate 方法以用从树中提取的数据填充队列。

对 `MoveNext` 方法的后续调用应只是遍历数据项，直到不再有剩余项，在此示例中从队列中出队项直到队列为空。请务必牢记，`MoveNext` 并不实际返回数据项——那是 `Current` 属性的目的。`MoveNext` 所做的全部工作就是更新



the internal state in the enumerator (that is, the value of the currentItem variable is set to the data item extracted from the queue) for use by the Current property, returning true if there is a next value and false otherwise.

- 11. Modify the definition of the get accessor of the generic Current property as follows:

```csharp
IEnumerator<TItem>.Current
{
    get
    {
        if (this.enumData == null)
            throw new InvalidOperationException("Use MoveNext before calling Current");
        return this.currentItem;
    }
}
```

> **Important** Be sure to add the code to the correct implementation of the Current property. Leave the nongeneric version, System.Collections.IEnumerator.Current, with its default implementation.

The Current property examines the enumData variable to ensure that MoveNext has been called. (This variable will be null prior to the first call to MoveNext.) If this is not the case, the property throws an InvalidOperationException—this is the conventional mechanism used by .NET Framework applications to indicate that an operation cannot be performed in the current state. If MoveNext has been called beforehand, it will have updated the currentItem variable, so all the Current property needs to do is return the value in this variable.

- 12. Locate the IDisposable.Dispose method. Comment out the throw new NotImplementedException(); statement as follows in bold below. The enumerator does not use any resources that require explicit disposal, so this method does not need to do anything. It must still be present, however. For more information about the Dispose method, refer to Chapter 14.

```csharp
void IDisposable.Dispose()
{
    // throw new NotImplementedException();
}
```

- 13. Build the solution, and fix any errors that are reported.

## Initializing a Variable Defined with a Type Parameter

You should have noticed that the statement that defines and initializes the `currentItem` variable uses the `default` keyword. The `currentItem` variable is defined by using the type parameter `TItem`. When the program is written and compiled, the actual type that will be substituted for `TItem` might not be known—this issue is resolved only when the code is executed. This makes it difficult to specify how the variable should be initialized. The temptation is to set it to `null`. However, if the type substituted for `TItem` is a value type, this is an illegal assignment. (You cannot set value types to `null`, only reference types.) Similarly, if you set it to `0` in the exception that the type will be numeric, this will be illegal if the type used is actually a reference type. There are other possibilities as well—`TItem` could be a `boolean`, for example. The `default` keyword solves this problem. The value used to initialize the variable will be determined when the statement is executed; if `TItem` is a reference type, `default(TItem)` returns `null`; if `TItem` is numeric, `default(TItem)` returns `0`; if `TItem` is a `boolean`, `default(TItem)` returns `false`. If `TItem` is a `struct`, the individual fields in the `struct` are initialized in the same way. (Reference fields are set to `null`, numeric fields are set to `0`, and `boolean` fields are set to `false`.)

## Implementing the IEnumerable Interface

In the following exercise, you will modify the binary tree class to implement the `IEnumerable` interface. The `GetEnumerator` method will return a `TreeEnumerator<TItem>` object.

Implement the `IEnumerable<TItem>` interface in the `Tree<TItem>` class

- 1. In Solution Explorer, double-click the file Tree.cs to display the `Tree<TItem>` class in the Code and Text Editor window.
- 2. Modify the definition of the `Tree<TItem>` class so that it implements the `IEnumerable<TItem>` interface, as shown in bold in the following code:

```csharp
public class Tree<TItem> : IEnumerable<TItem> where TItem : IComparable<TItem>
```

Notice that constraints are always placed at the end of the class definition.

- 3. Right-click the `IEnumerable<TItem>` interface in the class definition, point to Implement Interface, and then click Implement Explicitly.

This action generates implementations of the `IEnumerable<TItem>.GetEnumerator` and `IEnumerable.GetEnumerator` methods and adds them to the class. The non-generic `IEnumerable` interface method is implemented because the generic `IEnumerable<TItem>` interface inherits from `IEnumerable`.

- 4. Locate the generic `IEnumerable<TItem>.GetEnumerator` method near the end of the class. Modify the body of the `GetEnumerator()` method, replacing the existing `throw` statement as shown in bold here:

```csharp
IEnumerable<TItem> IEnumerable<TItem>.GetEnumerator()
{
    return new TreeEnumerator<TItem>(this);
}
```

The purpose of the `GetEnumerator` method is to construct an enumerator object for iterating through the collection. In this case, all you need to do is build a new `TreeEnumerator<TItem>` object by using the data in the tree.

- 5. Build the solution.
The project should compile cleanly, but correct any errors that are reported and rebuild the solution if necessary.

You will now test the modified `Tree<TItem>` class by using a `foreach` statement to iterate through a binary tree and display its contents.

## Test the enumerator

- 1. In Solution Explorer, right-click the BinaryTree solution, point to Add, and then click New Project. Add a new project by using the Console Application template. Name the project EnumeratorTest, set the Location to (Microsoft Visual CSharp Step By Step)\Chapter 19 in your Documents folder, and then click OK.
- 2. Right-click the EnumeratorTest project in Solution Explorer, and then click Set as Startup Project.
- 3. On the Project menu, click Add Reference. In the Add Reference dialog box, click the Projects tab. Select the BinaryTree project, and then click OK.
The BinaryTree assembly appears in the list of references for the EnumeratorTest project in Solution Explorer.
- 4. In the Code and Text Editor window displaying the Program class, add the following using directive to the list at the top of the file:
`using BinaryTree;`
- 5. Add to the Main method the following statements shown in bold that create and populate a binary tree of integers:

```csharp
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
}
```

- 6. Add a foreach statement, as follows in bold, that enumerates the contents of the tree and displays the results:

```csharp
static void Main(string[] args)
{
    ...
    foreach (int item in tree1)
        Console.WriteLine(item);
}
```

- 7. Build the solution, correcting any errors if necessary.
- 8. On the Debug menu, click Start Without Debugging.

The program runs and displays the values in the following sequence:

-12, -8, 0, 5, 5, 10, 10, 11, 14, 15

- 9. Press Enter to return to Visual Studio 2010.

## Implementing an Enumerator by Using an Iterator

As you can see, the process of making a collection enumerable can become complex and potentially error prone. To make life easier, C# includes iterators that can automate much of this process.

An iterator is a block of code that yields an ordered sequence of values. Additionally, an iterator is not actually a member of an enumerable class. Rather, it specifies the sequence that an enumerator should use for returning its values. In other words, an iterator is just a description of the enumeration sequence that the C# compiler can use for creating its own enumerator. This concept requires a little thought to understand it properly, so consider a basic example before returning to binary trees and recursion.

## A Simple Iterator

The following BasicCollection<T> class illustrates the principles of implementing an iterator. The class uses a List<T> object for holding data and provides the FillList method



for populating this list. Notice also that the BasicCollection<T> class implements the IEnumerable<T> interface. The GetEnumerator method is implemented by using an iterator:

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
            data.Add(datum);
    }

    IEnumerable<T> IEnumerable<T>.GetEnumerator()
    {
        foreach (var datum in data)
            yield return datum;
    }

    IEnumerator IEnumerable.GetEnumerator()
    {
        // Not implemented in this example
    }
}
```

The GetEnumerator method appears to be straightforward, but it warrants closer examination. The first thing you should notice is that it doesn't appear to return an IEnumerator<T> type. Instead, it loops through the items in the data array, returning each item in turn. The key point is the use of the yield keyword. The yield keyword indicates the value that should be returned by each iteration. If it helps, you can think of the yield statement as calling a temporary halt to the method, passing back a value to the caller. When the caller needs the next value, the GetEnumerator method continues at the point it left off, looping around and then yielding the next value. Eventually, the data is exhausted, the loop finishes, and the GetEnumerator method terminates. At this point, the iteration is complete.

Remember that this is not a normal method in the usual sense. The code in the GetEnumerator method defines an iterator. The compiler uses this code to generate an implementation of the IEnumerator<T> class containing a Current method and a MoveNext method. This implementation exactly matches the functionality specified by the GetEnumerator method. You don't actually get to see this generated code (unless you decompile the assembly containing the compiled code), but that is a small price to pay for the convenience and reduction in code that you need to write. You can invoke the enumerator generated by the iterator in the usual manner, as shown in this block of code:

```
BasicCollection<string> bc = new BasicCollection<string>();
bc.FillList("Was", "brilliantly", "and", "the", "slithy", "toves");
foreach (string word in bc)
    Console.WriteLine(word);
```

This code simply outputs the contents of the bc object in this order:

Twas, brilig, and, the, slithy, toves

If you want to provide alternative iteration mechanisms presenting the data in a different sequence, you can implement additional properties that implement the IEnumerable interface and that use an iterator for returning data. For example, the Reverse property of the BasicCollection<T> class, shown here, emits the data in the list in reverse order:

```
public IEnumerable<T> Reverse
{
    get
    {
        for (int i = data.Count - 1; i >= 0; i--)
        yield return data[i];
    }
}
```

You can invoke this property as follows:

```
BasicCollection<string> bc = new BasicCollection<string>();
bc.FillList("Twas", "brilig", "and", "the", "slithy", "toves");
foreach (string word in bc.Reverse)
    Console.WriteLine(word);
```

This code outputs the contents of the bc object in reverse order:

toves, slithy, the, and, brilig, Twas

## Defining an Enumerator for the Tree<TItem> Class by Using an Iterator

In the next exercise, you will implement the enumerator for the Tree<TItem> class by using an iterator. Unlike the preceding set of exercises, which required the data in the tree to be preprocessed into a queue by the MoveNext method, you can define an iterator that traverses the tree by using the more natural recursive mechanism, similar to the WalkTree method discussed in Chapter 18.

### Add an enumerator to the Tree<TItem> class

- 1. Using Visual Studio 2010, open the BinaryTree solution located in the \\Microsoft Press\\ Visual CSharp Step By Step(Chapter 19)Iterator\\BinaryTree folder in your Documents folder. This solution contains another copy of the BinaryTree project you created in Chapter 18.

- 2. Display the file Tree.cs in the Code and Text Editor window. Modify the definition of the Tree<TItem> class so that it implements the IEnumerable<TItem> interface, as shown in bold here:

```
public class Tree<TItem> : IEnumerable<TItem> where TItem : IComparable<TItem>
{
    ...
}
```

- 3. Right-click the IEnumerable<TItem> interface in the class definition, point to Implement Interface, and then click Implement Interface Explicitly.

The IEnumerable<TItem>.GetEnumerator and IEnumerable.GetEnumerator methods are added to the class.

- 4. Locate the generic IEnumerable<TItem>.GetEnumerator method. Replace the contents of the GetEnumerator method as shown in bold in the following code:

```
IEnumerator<TItem> IEnumerable<TItem>.GetEnumerator()
{
    if (this.LeftTree != null)
    {
        foreach (TItem item in this.LeftTree)
        {
            yield return item;
        }
    }

    yield return this.NodeData;

    if (this.RightTree != null)
    {
        foreach (TItem item in this.RightTree)
        {
            yield return item;
        }
    }
}
```

It might not look like it at first glance, but this code follows the same recursive algorithm that you used in Chapter 18 for printing the contents of a binary tree. If LeftTree is not empty, the first foreach statement implicitly calls the GetEnumerator method (which you are currently defining) over. This process continues until a node is found that has no left subtree. At this point, the value in the NodeData property is yielded, and the right subtree is examined in the same way. When the right subtree is exhausted, the process unwinds to the parent node, outputting the parent's NodeData property and examining the right subtree of the parent. This course of action continues until the entire tree has been enumerated and all the nodes have been output.

### Test the new enumerator

- 1. In Solution Explorer, right-click the BinaryTree solution, point to Add, and then click Existing Project. In the Add Existing Project dialog box, move to the folder \Microsoft Press\Visual CSharp Step By Step\Chapter 19\EnumeratorTest, select the EnumeratorTest project file, and then click Open.

This is the project that you created to test the enumerator you developed manually earlier in this chapter.

- 2. Right-click the EnumeratorTest project in Solution Explorer, and then click Set as Startup Project.

- 3. Expand the References node for the EnumeratorTest project in Solution Explorer. Right-click the BinaryTree assembly, and then click Remove.

This action removes the reference to the old BinaryTree assembly (from Chapter 18) from the project.

- 4. On the Project menu, click Add Reference. In the Add Reference dialog box, click the Projects tab. Select the BinaryTree project, and then click OK.

The new BinaryTree assembly appears in the list of references for the EnumeratorTest project in Solution Explorer.

Note These two steps ensure that the EnumeratorTest project references the version of the BinaryTree assembly that uses the iterator to create its enumerator rather than the earlier version.

- 5. Display the Program.cs file for the EnumeratorTest project in the Code and Text Editor window. Review the Main method in the Program.cs file. Recall from testing the earlier enumerator that this method instantiates a Tree<int> object, fills it with some data, and then uses a foreach statement to display its contents.

- 6. Build the solution, correcting any errors if necessary.

- 7. On the Debug menu, click Start Without Debugging.

The program runs and displays the values in the same sequence as before:

-12, -8, 0, 5, 5, 10, 10, 11, 14, 15

- 8. Press Enter and return to Visual Studio 2010.

In this chapter, you saw how to implement the IEnumerable and IEnumerator interfaces with a collection class to enable applications to iterate through the items in the collection. You also saw how to implement an enumerator by using an iterator.





- 如果要继续学习下一章。保持 Visual Studio 2010 运行，转到第 20 章。
- 如果要立即退出 Visual Studio 2010。在“文件”菜单上，单击“退出”。如果看到“保存”对话框，单击“是”并保存项目。

## 第 19 章 快速参考

| 要 | 执行此操作 |
| :--- | :--- |
| 使类可枚举，以便支持 foreach 构造 | 实现 `IEnumerable` 接口，并提供返回 `IEnumerator` 对象的 `GetEnumerator` 方法。例如：
```
public class Tree<TItem> : IEnumerable<TItem>
{
    ...
    IEnumerator<TItem> GetEnumerator()
    {
        ...
    }
}
``` |
| 不使用迭代器实现枚举器 | 定义实现 `IEnumerator` 接口的枚举器类，并提供 `Current` 属性和 `MoveNext` 方法（以及可选的 `Reset` 方法）。例如：
```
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
}
``` |
| 使用迭代器定义枚举器 | 实现枚举器以指示应返回哪些项目（使用 `yield` 语句）以及返回顺序。例如：
```
IEnumerator<TItem> GetEnumerator()
{
    for (...)
        yield return ...
}
``` |

## 使用查询表达式查询内存中的数据

完成本章后，你将能够：

- 定义语言集成查询 (LINQ) 查询以检查可枚举集合的内容。
- 使用 LINQ 扩展方法和查询运算符。
- 解释 LINQ 如何延迟查询求值，以及如何强制立即执行并缓存 LINQ 查询的结果。

你现在已经了解了 C# 语言的大多数功能。但是，我们略过了语言的一个重要方面——许多应用程序可能会用到的方面——即 C# 提供的用于查询数据的支持。你已经了解，可以定义结构和类来建模数据，并可以使用集合和数组在内存中临时存储数据。但是，如何执行常见任务，例如搜索集合中符合特定条件的项目？例如，如果你有一组 Customer 对象，如何查找位于伦敦的所有客户，或者如何找出哪个城镇的客户最多？你可以编写自己的代码来遍历集合并检查每个对象中的字段，但这类任务出现的频率如此之高，以至于 C# 的设计者决定包含功能，以最大限度地减少你需要编写的代码量。在本章中，你将学习如何使用这些高级 C# 语言功能来查询和操作数据。

## 什么是语言集成查询？

除最简单的应用程序外，所有应用程序都需要处理数据。从历史上看，大多数应用程序都提供了执行这些操作的自身逻辑。但是，这种策略可能导致应用程序中的代码与其处理的数据结构变得非常紧密耦合；如果数据结构发生更改，你可能需要对处理数据的代码进行大量更改。Microsoft .NET Framework 的设计者长期仔细考虑了这些问题，并决定通过提供功能来简化应用程序开发人员的工作，这些功能将应用程序用于查询数据的机制与应用程序代码本身抽象化。这些功能称为语言集成查询，或 LINQ。

LINQ 的设计者直截了当地研究了关系数据库管理系统（例如 Microsoft SQL Server）将用于查询数据库的语言与数据库中数据的内部格式分离的方式。访问 SQL Server 数据库的开发人员向数据库管理系统发出结构化查询语言 (SQL) 语句。SQL 提供开发人员想要检索的数据的高级描述，但不指示数据库管理系统应如何检索这些数据。这些细节由数据库管理系统本身控制。因此，调用 SQL 语句的应用程序不关心数据库管理系统如何物理存储或检索数据。数据库管理系统使用的格式可以更改（例如，如果发布新版本），而应用程序开发人员无需修改应用程序使用的 SQL 语句。

LINQ 提供与 SQL 非常相似的语法和语义，并具有许多相同的优点。你可以更改正在查询的数据的底层结构，而无需更改实际执行查询的代码。你应该知道，尽管 LINQ 看起来与 SQL 类似，但它要灵活得多，可以处理更广泛的逻辑数据结构。例如，LINQ 可以处理以层次结构组织的数据，例如 XML 文档中包含的数据。但是，本章专注于以关系方式使用 LINQ。

## 在 C# 应用程序中使用 LINQ

解释如何使用支持 LINQ 的 C# 功能的最简单方法可能是基于以下客户和地址信息集合来处理一些简单示例：

**客户信息**

| 客户 ID | 名 | 姓 | 公司名称 |
| :--- | :--- | :--- | :--- |
| 1 | Orlando | Gee | A Bike Store |
| 2 | Keith | Harris | Bike World |
| 3 | Donna | Carreras | A Bike Store |
| 4 | Janet | Gates | Fitness Hotel |
| 5 | Lucy | Harrington | Grand Industries |
| 6 | David | Liu | Bike World |
| 7 | Donald | Blanton | Grand Industries |
| 8 | Jackie | Blackwell | Fitness Hotel |
| 9 | Elsa | Leavitt | Grand Industries |
| 10 | Eric | Lang | Distant Inn |

### 地址信息

| 公司名称 | 城市 | 国家/地区 |
|---|---|---|
| A Bike Store | New York | United States |
| Bike World | Chicago | United States |
| Fitness Hotel | Ottawa | Canada |
| Grand Industries | London | United Kingdom |
| Distant Inn | Tetbury | United Kingdom |

LINQ 要求数据存储在实现 IEnumerable 接口的数据结构中，如第 19 章“枚举集合”中所述。你使用的结构无关紧要（可以是数组、哈希表、队列或任何其他集合类型，甚至是你自己定义的类型），只要它是可枚举的即可。但是，为了保持简单，本章中的示例假设客户和地址信息存储在以下代码示例所示的 customers 和 addresses 数组中。

> 注意 在实际应用程序中，你将通过从文件或数据库读取数据来填充这些数组。你将在本书第 V 部分“管理数据”中了解 .NET Framework 提供的用于从数据库检索信息的更多功能。

```
var customers = new[] {
    new { CustomerID = 1, FirstName = "Orlando", LastName = "Gee",
        CompanyName = "A Bike Store" },
    new { CustomerID = 2, FirstName = "Keith", LastName = "Harris",
        CompanyName = "Bike World" },
    new { CustomerID = 3, FirstName = "Donna", LastName = "Carreras",
        CompanyName = "A Bike Store" },
    new { CustomerID = 3, FirstName = "Janet", LastName = "Gates",
        CompanyName = "Fitness Hotel" },
    new { CustomerID = 4, FirstName = "Lucy", LastName = "Harrington",
        CompanyName = "Grand Industries" },
    new { CustomerID = 5, FirstName = "David", LastName = "Liu",
        CompanyName = "Grand Industries" },
    new { CustomerID = 6, FirstName = "Donald", LastName = "Blanton",
        CompanyName = "Bike World" },
    new { CustomerID = 7, FirstName = "Jackie", LastName = "Blackwell",
        CompanyName = "Grand Industries" },
    new { CustomerID = 8, FirstName = "Elsa", LastName = "Leavitt",
        CompanyName = "Fitness Hotel" },
    new { CustomerID = 9, FirstName = "Eric", LastName = "Lang",
        CompanyName = "Grand Industries" },
    new { CustomerID = 10, FirstName = "Eric", LastName = "Lang",
        CompanyName = "Distant Inn" }
};
```

```
var addresses = new[] {
    new { CompanyName = "A Bike Store", City = "New York", Country = "United States" },
    new { CompanyName = "Bike World", City = "Chicago", Country = "United States" },
    new { CompanyName = "Fitness Hotel", City = "Ottawa", Country = "Canada" },
};
```





```
new { CompanyName = "Grand Industries", City = "London",
 Country = "United Kingdom" },
 new { CompanyName = "Distant Inn", City = "Tetbury", Country = "United Kingdom" }
 };
```

> **注意** 以下部分——“选择数据”、“筛选数据”、“排序、分组和聚合数据”以及“联接数据”——将向你展示使用 LINQ 方法查询数据的基本功能和语法。语法有时会变得有些复杂，当你到达“使用查询运算符”部分时，你会发现其实不需要记住语法的所有工作原理。不过，至少浏览一下以下部分是有用的，这样你才能充分理解 C# 提供的查询运算符如何执行它们的任务。

## 选择数据

假设你想显示一个列表，其中包含 customers 数组中每个客户的名。你可以使用以下代码来完成此任务：

```
IEnumerable<string> customerFirstNames =
 customers.Select(cust => cust.FirstName);
 foreach (string name in customerFirstNames)
 {
 Console.WriteLine(name);
 }
```

尽管这段代码相当简短，但它完成了大量工作，并且需要一定的解释，从使用 customers 数组的 Select 方法开始。

Select 方法使你能够从数组中检索特定数据——在这里，只是数组中每个项的 FirstName 字段的值。它是如何工作的？传递给 Select 方法的参数实际上是另一个方法，它从 customers 数组中获取一行，并返回该行中选定的数据。你可以定义自己的自定义方法来执行此任务，但最简单的机制是使用 lambda 表达式来定义匿名方法，如前面的示例所示。此时，你需要了解三个重要事项：

- 变量 cust 是传递给方法的参数。你可以将 cust 视为 customers 数组中每一行的别名。编译器根据你在 customers 数组上调用 Select 方法这一事实推断出这一点。你可以使用任何 C# 标识符来替代 cust。

- Select 方法并不会在此刻实际检索数据；它只是返回一个可枚举对象，当你稍后对其进行迭代时，该对象将获取 Select 方法所标识的数据。我们将在本章后面的“LINQ 和延迟求值”部分再次讨论 LINQ 的这一方面。

Select 方法实际上并不是 Array 类型的方法。它是 Enumerable 类的扩展方法。Enumerable 类位于 System.Linq 命名空间中，并为查询实现泛型 IEnumerable<T> 接口的对象提供了一组大量的静态方法。

前面的示例使用 customers 数组的 Select 方法生成一个名为 customerFirstNames 的 IEnumerable<string> 对象。（它是 IEnumerable<string> 类型，因为 Select 方法返回一个包含客户名的可枚举集合，这些名是字符串。）foreach 语句遍历此字符串集合，按以下顺序打印每个客户的名：

- Orlando
- Keith
- Donna
- Janet
- Lucy
- David
- Donald
- Jackie
- Elsa
- Eric

现在你可以显示每个客户的名了。如何获取每个客户的名和姓？这项任务稍微棘手一些。如果你查看随 Microsoft Visual Studio 2010 提供的文档中 System.Linq 命名空间内 Enumerable.Select 方法的定义，你会发现它如下所示：

```
public static IEnumerable<TResult> Select<TSource, TResult>(
    IEnumerable<TSource> source,
    Func<TSource, TResult> selector
)
```

这实际上表明，Select 是一个泛型方法，接受两个名为 TSource 和 TResult 的类型参数，以及两个名为 source 和 selector 的普通参数。TSource 是你为其生成可枚举结果集的集合的类型（在我们的示例中是客户对象），TResult 是可枚举结果集中数据的类型（在我们的示例中是字符串对象）。请记住，Select 是一个扩展方法，因此 source 参数实际上是对被扩展类型的引用（在我们的示例中是实现 IEnumerable 接口的客户对象的泛型集合）。selector 参数指定一个泛型方法，用于标识要检索的字段。（Func 是 .NET Framework 中泛型委托的名称，你可以使用它来封装泛型方法。）selector 参数所引用的方法接受一个 TSource（在此例中为 customer）参数，并生成一个 TResult（在此例中为 string）对象的集合。Select 方法返回的值是一个 TResult（再次为 string）对象的可枚举集合。

> 注意 如果你需要回顾扩展方法的工作原理以及扩展方法中第一个参数的作用，请重新阅读第 12 章“使用继承”。

从前一段需要理解的重要一点是，Select 方法基于单一类型返回一个可枚举集合。如果你希望枚举器返回多个数据项，例如每个客户的名和姓，你至少有两种选择：

- 你可以在 Select 方法中将名和姓连接成一个字符串，如下所示：

```
IEnumerable<string> customerFullName = customers.Select(cust => cust.FirstName + " " + cust.LastName);
```

- 你可以定义一个新类型来封装名和姓，并使用 Select 方法构造此类型的实例，如下所示：

```
class Names
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}
...
IEnumerable<Names> customerNames = customers.Select(cust => new Names
{
    FirstName = cust.FirstName,
    LastName = cust.LastName
});
```

第二种选择或许更可取，但如果你的应用程序仅在此处使用 Names 类型，你可能更愿意使用匿名类型，而不是专门为单一操作定义一个新类型，如下所示：

```
var customerName = customers.Select(cust => new { FirstName = cust.FirstName, LastName = cust.LastName });
```

请注意此处使用 var 关键字来定义可枚举集合的类型。集合中对象的类型是匿名的，因此你不知道集合中对象的具体类型。

## 筛选数据

Select 方法使你能够指定（或投影）要包含在可枚举集合中的字段。但是，你可能还想限制可枚举集合包含的行。例如，假设你想列出 addresses 数组中仅位于美国的所有公司的名称。为此，你可以使用 Where 方法，如下所示：

```
IEnumerable<string> usCompanies =
    addresses.Where(addr => String.Equals(addr.Country, "United States"))
    .Select(comp => comp.CompanyName);
```

```
foreach (string name in usCompanies)
{
    Console.WriteLine(name);
}
```

从语法上讲，Where 方法与 Select 类似。它期望一个参数，该参数定义一个根据你指定的任何条件筛选数据的方法。此示例使用了另一个 lambda 表达式。类型 addr 是 addresses 数组中一行的别名，lambda 表达式返回 Country 字段与字符串“United States”匹配的所有行。Where 方法返回一个包含原始集合中每个字段的行的可枚举集合。然后将 Select 方法应用于这些行，从该可枚举集合中仅投影 CompanyName 字段，以返回另一个字符串对象的可枚举集合。（类型 usComp 是 Where 方法返回的可枚举集合中每一行的类型别名。）因此，此完整表达式的结果类型是 IEnumerable<string>。理解这一操作序列非常重要——先应用 Where 方法来筛选行，然后应用 Select 方法来指定字段。遍历此集合的 foreach 语句显示以下公司：

A Bike Store
Bike World

## 排序、分组和聚合数据

如果你熟悉 SQL，那么你就会知道，除了简单的投影和筛选之外，SQL 还使你能够执行各种关系操作。例如，你可以指定希望按特定顺序返回数据，可以根据一个或多个键字段对返回的行进行分组，并可以根据每个组中的行计算汇总值。LINQ 提供了相同的功能。

若要按特定顺序检索数据，可以使用 OrderBy 方法。与 Select 和 Where 方法类似，OrderBy 期望一个方法作为其参数。此方法标识你想要用于对数据进行排序的表达式。例如，你可以按升序显示 addresses 数组中每个公司的名称，如下所示：

```
IEnumerable<string> companyNames =
    addresses.OrderBy(addr => addr.CompanyName).Select(comp => comp.CompanyName);
```

```
foreach (string name in companyNames)
{
    Console.WriteLine(name);
}
```





这段代码按字母顺序显示 addresses 表中的公司：

```
A Bike Store
Bike World
Distant Inn
Fitness Hotel
Grand Industries
```

如果要按降序枚举数据，可以改用 OrderByDescending 方法。如果要按多个键值排序，可以在 OrderBy 或 OrderByDescending 之后使用 ThenBy 或 ThenByDescending 方法。

要根据一个或多个字段中的共同值对数据进行分组，可以使用 GroupBy 方法。下一个示例展示如何按国家对 addresses 数组中的公司进行分组：

```
var companiesGroupedByCountry =
    addresses.GroupBy(addr => addr.Country);

foreach (var companiesPerCountry in companiesGroupedByCountry)
{
    Console.WriteLine("Country: {0}\t{1} companies",
        companiesPerCountry.Key, companiesPerCountry.Count());
    foreach (var companies in companiesPerCountry)
    {
        Console.WriteLine("\t{0}", companies.CompanyName);
    }
}
```

到现在，你应该已经识别出这种模式！GroupBy 方法需要一个指定用于分组数据的字段的方法。不过，GroupBy 方法与你迄今所见的其他方法之间存在一些细微差别。

主要注意的是，你不需要使用 Select 方法将字段投影到结果中。GroupBy 返回的可枚举集包含原始源集合中的所有字段，但行会根据 GroupBy 指定的方法所识别的字段，被组织成一组可枚举集合。换句话说，GroupBy 方法的结果是一组组的可枚举集，每个组本身都是一组行的可枚举集。在刚才所示的示例中，可枚举集 companiesGroupedByCountry 是一组国家。该集合中的每个项本身都是一个可枚举集合，依次包含每个国家的公司。显示每个国家公司的代码使用 foreach 循环遍历 companiesGroupedByCountry 集合以依次生成和显示每个国家，然后使用嵌套的 foreach 循环遍历每个国家中的公司集合。请注意，在外层 foreach 循环中，你可以使用每个项的 Key 字段访问正在分组的值，还可以使用 Count、Max、Min 等方法为每个组计算汇总数据。

示例代码生成的输出如下：

Country: United States  2 companies
A Bike Store
Bike World
Country: Canada 1 companies
Fitness Hotel
Country: United Kingdom  2 companies
Grand Industries
Distant Inn

你可以直接在 Select 方法的结果上使用 Count、Max 和 Min 等许多汇总方法。如果想知道 addresses 数组中有多少家公司，可以使用如下代码块：

```
int numberOfCompanies = addresses.Select(addr => addr.CompanyName).Count();
Console.WriteLine("Number of companies: {0}", numberOfCompanies);
```

请注意，这些方法的结果是单个标量值，而不是可枚举集合。此代码块的输出如下：

Number of companies: 5

在这一点上，我需要提醒你一声。这些汇总方法不会区分底层集合中在你投影的字段包含重复值的行。也就是说，严格来说，前面的示例显示的是 addresses 数组中有多少行在 CompanyName 字段包含一个值。如果你想找出此表中提到了多少个不同的国家，你可能会想尝试如下操作：

```
int numberOfCountries = addresses.Select(addr => addr.Country).Count();
Console.WriteLine("Number of countries: {0}", numberOfCountries);
```

输出如下：

Number of countries: 5

实际上，addresses 数组中只有三个不同的国家；只是碰巧 United States 和 United Kingdom 各出现了两次。你可以使用 Distinct 方法从计算中消除重复项，如下所示：

```
int numberOfCountries = addresses.Select(addr => addr.Country).Distinct().Count();
Console.WriteLine("Number of companies: {0}", numberOfCompanies);
```

Console.WriteLine 语句现在将输出预期结果：

Number of countries: 3

## 连接数据

与 SQL 一样，LINQ 使你能够通过一个或多个共同键字段将多组数据连接在一起。以下示例展示如何显示每个客户的名和姓，以及他们所在国家的名称：

```
var citiesAndCustomers = customers
.Select(c => new { c.FirstName, c.LastName, c.CompanyName })
.Join(addresses, custs => custs.CompanyName, addrs => addrs.CompanyName,
(custs, addrs) => new { custs.FirstName, custs.LastName, addrs.Country });
foreach (var row in citiesAndCustomers)
{
    Console.WriteLine(row);
}
```

客户的名和姓在 customers 数组中可用，但客户所在公司的国家存储在 addresses 数组中。customers 数组和 addresses 数组之间的共同键是公司名称。Select 方法指定 customers 数组中感兴趣的字段（FirstName 和 LastName，以及包含共同键的字段 CompanyName）。你使用 Join 方法将 Select 方法识别的数据与另一个可枚举集合连接起来。Join 方法的参数如下：

- 要与之连接的可枚举集合
- 一个方法，用于识别 Select 方法识别的数据中的共同键字段
- 一个方法，用于识别用于连接所选数据的共同键字段
- 一个方法，用于指定 Join 方法返回的可枚举结果集中所需的列

在此示例中，Join 方法将包含 customers 数组中 FirstName、LastName 和 CompanyName 字段的可枚举集合与 addresses 数组中的行进行连接。当客户数组中 CompanyName 字段的值与 addresses 数组中 CompanyName 字段的值匹配时，这两组数据会被连接。结果集包含来自 customers 数组的 FirstName 和 LastName 字段以及来自 addresses 数组的 Country 字段的行。输出 citiesAndCustomers 集合中数据的代码显示以下信息：

```
{ FirstName = Orlando, LastName = Gee, Country = United States }
{ FirstName = Keith, LastName = Harris, Country = United States }
{ FirstName = Donna, LastName = Carreras, Country = United States }
{ FirstName = Janet, LastName = Gates, Country = Canada }
{ FirstName = Lucy, LastName = Harrington, Country = United Kingdom }
{ FirstName = David, LastName = Liu, Country = United States }
{ FirstName = Donald, LastName = Blanton, Country = United Kingdom }
```

```
{ FirstName = Jackie, LastName = Blackwell, Country = Canada }
{ FirstName = Elsa, LastName = Leavitt, Country = United Kingdom }
{ FirstName = Eric, LastName = Lang, Country = United Kingdom }
```

> **注意** 请记住，内存中的集合与关系数据库中的表不同，其中包含的数据也不受相同的数据完整性约束。在关系数据库中，可以假设每个客户都有对应的公司，且每个公司都有其唯一地址。集合不强制执行相同级别的数据完整性，这意味着你很容易会有客户引用 `addresses` 数组中不存在的公司，甚至可能在 `addresses` 数组中出现多次相同的公司。在这些情况下，你获得的结果可能是准确的，但出乎意料。当你充分理解正在连接的数据之间的关系时，连接操作效果最佳。

## 使用查询运算符

前面的各节已向你展示了许多使用 `System.Linq` 命名空间中定义的 `Enumerable` 类的扩展方法来查询内存中数据的可用功能。该语法使用了多种高级 C# 语言特性，生成的代码有时可能相当难以理解和维护。为了减轻你的部分负担，C# 设计师向语言中添加了查询运算符，使你能够使用更类似 SQL 的语法来使用 LINQ 功能。

如你在本章前面所示的示例中所见，可以这样检索每个客户的名：

```
IEnumerable<string> customerFirstNames =
    customers.Select(cust => cust.FirstName);
```

你可以使用 `from` 和 `select` 查询运算符重新表述此语句，如下所示：

```
var customerFirstNames = from cust in customers
                         select cust.FirstName;
```

在编译时，C# 编译器将此表达式解析为相应的 `Select` 方法。`from` 运算符为源集合定义别名，`select` 运算符指定使用此别名要检索的字段。结果是客户名的可枚举集合。如果你熟悉 SQL，请注意 `from` 运算符出现在 `select` 运算符之前。

沿着同样的思路，要检索每个客户的名和姓，可以使用以下语句。（你可能希望参考基于 `Select` 扩展方法的同一语句的前面示例。）

```
var customerNames = from cust in customers
                    select new { cust.FirstName, cust.LastName };
```




你使用 where 运算符来筛选数据。以下示例演示如何从 addresses 数组中返回位于美国的公司名称：

```
var usCompanies = from a in addresses
                  where String.Equals(a.Country, "United States")
                  select a.CompanyName;
```

要对数据排序，请使用 orderby 运算符，如下所示：

```
var companyNames = from a in addresses
                   orderby a.CompanyName
                   select a.CompanyName;
```

你可以使用 group 运算符对数据进行分组：

```
var companiesGroupedByCountry = from a in addresses
                                group a by a.Country;
```

请注意，与前面演示如何分组数据的示例一样，你不提供 select 运算符，并且可以使用与前面示例完全相同的代码来遍历结果，如下所示：

```
foreach (var companiesPerCountry in companiesGroupedByCountry)
{
    Console.WriteLine("Country: {0}({1}) companies",
                      companiesPerCountry.Key, companiesPerCountry.Count());
    foreach (var companies in companiesPerCountry)
    {
        Console.WriteLine("\t{0}", companies.CompanyName);
    }
}
```

你可以在可枚举集合返回的集合上调用汇总函数（例如 Count），如下所示：

```
int numberOfCompanies = (from a in addresses
                         select a.CompanyName).Count();
```

请注意，你需要将表达式括在括号中。如果要忽略重复值，请使用 Distinct 方法，如下所示：

```
int numberOfCountries = (from a in addresses
                         select a.Country).Distinct().Count();
```

> **提示** 在许多情况下，你可能只想计算集合中的行数，而不是集合中所有行中某个字段的值的数量。在这种情况下，你可以直接在原始集合上调用 Count 方法，如下所示：
> 
> int numberOfCompanies = addresses.Count();

你可以使用 join 运算符通过共同键合并两个集合。以下示例演示了使用 join 运算符重新表述的查询，该查询返回每个集合中 CompanyName 列上的客户和地址。你使用 on 子句和 equals 运算符来指定两个集合的关联方式。（LINQ 目前仅支持等值连接）

```
var citiesAndCustomers = from c in addresses
                         join c in customers
                         on c.CompanyName equals c.CompanyName
                         select new { c.FirstName, c.LastName, a.Country };
```

注意：与 SQL 不同，LINQ 表达式中 on 子句内表达式的顺序很重要。你必须将要从中连接的项（引用 from 子句中集合的数据）放在 equals 运算符的左侧，将要与之连接的项（引用 join 子句中集合的数据）放在右侧。

LINQ 提供了大量其他方法，用于汇总信息、连接、分组和搜索数据；本节仅介绍了最常见的功能。例如，LINQ 提供了 Intersect 和 Union 方法，你可以使用它们执行集运算。它还提供 Any 和 All 等方法，你可以使用这些方法来确定集合中是否至少有一个项或所有项都匹配指定的谓词。你可以使用 Take 和 Skip 方法对可枚举集合中的值进行分区。有关详细信息，请参阅 Visual Studio 2010 随附的文档。

## 查询 Tree<TItem> 对象中的数据

本章迄今你看到的示例演示了如何查询数组中的数据。你可以对任何实现 IEnumerable 接口的集合类使用完全相同的技术。在以下练习中，你将定义一个新类来建模公司员工。你将创建一个包含 Employee 对象集合的 BinaryTree 对象，然后使用 LINQ 查询此信息。你最初将直接调用 LINQ 扩展方法，但随后将修改代码以使用查询运算符。

## 使用扩展方法从 BinaryTree 检索数据

- 1. 如果 Visual Studio 2010 未运行，请启动它。

- 2. 打开 QueryBinaryTree 解决方案，该解决方案位于你的文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter 20\QueryBinaryTree 文件夹中。该项目包含 Program.cs 文件，该文件定义了 Program 类及其 Main 和 DoWork 方法（你在之前的练习中见过）。

- 3. 在解决方案资源管理器中，右键单击 QueryBinaryTree 项目，指向“添加”，然后单击“类”。在“添加新项—Query BinaryTree”对话框中，在名称框中键入 Employee.cs，然后单击“添加”。

- 4. 将此处以粗体显示的自动属性添加到 Employee 类中：

```
class Employee
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Department { get; set; }
    public int Id { get; set; }
}
```

- 5. 将此处以粗体显示的 ToString 方法添加到 Employee 类中。.NET Framework 中的类在将对象转换为字符串表示形式时使用此方法，例如使用 Console.WriteLine 语句显示对象时。

```
class Employee
{
    ...
    public override string ToString()
    {
        return String.Format("Id: {0}, Name: {1} {2}, Dept: {3}",
            this.Id, this.FirstName, this.LastName,
            this.Department);
    }
}
```

- 6. 修改 Employee.cs 文件中 Employee 类的定义以实现 IComparable<Employee> 接口，如下所示：

```
class Employee : IComparable<Employee>
{
}
```

此步骤是必需的，因为 BinaryTree 类指定其元素必须是“可比较的”。

- 7. 在类定义中右键单击 IComparable<Employee> 接口，指向“实现接口”，然后单击“显式实现接口”。

此操作将生成 CompareTo 方法的默认实现。请记住，当 BinaryTree 类需要在将元素插入树中时比较元素，会调用此方法。

- 8. 将此处以粗体显示的代码替换为 CompareTo 方法的主体。CompareTo 方法的此实现基于 Id 字段的值比较 Employee 对象。

```
int IComparable<Employee>.CompareTo(Employee other)
{
    if (other == null)
        return 1;

    if (this.Id > other.Id)
        return 1;

    if (this.Id < other.Id)
        return -1;

    return 0;
}
```

> **注意** 有关 `IComparable` 接口的说明，请参阅第 18 章“泛型简介”。

- 9. 在解决方案资源管理器中，右键单击 QueryBinaryTree 解决方案，指向“添加”，然后单击“现有项目”。在“添加现有项目”对话框中，转到你的文档文件夹中的 Microsoft Press\Visual CSharp Step By Step\Chapter 20\BinaryTree 文件夹，单击 BinaryTree 项目，然后单击“打开”。BinaryTree 项目包含你在第 19 章中实现的可枚举 BinaryTree 类的副本。

- 10. 在解决方案资源管理器中，右键单击 QueryBinaryTree 项目，然后单击“添加引用”。在“添加引用”对话框中，单击“项目”选项卡，选择 BinaryTree 项目，然后单击“确定”。

- 11. 在代码和文本编辑器窗口中显示 QueryBinaryTree 项目的 Program.cs 文件，并验证文件顶部的 using 语句列表中是否包含以下代码行：
  using System.Linq;

- 12. 将以下 using 语句添加到 Program.cs 文件顶部的列表中，以使 BinaryTree 命名空间进入作用域：
  using BinaryTree;

- 13. 在 Program 类的 DoWork 方法中，添加以下以粗体显示的语句，以构建并填充 BinaryTree 类的实例：

```
static void DoWork()
{
    Tree<Employee> empTree = new Tree<Employee>(new Employee
    { Id = 1, FirstName = "Janet", LastName = "Gates", Department = "IT" });
    empTree.Insert(new Employee
    { Id = 2, FirstName = "Orlando", LastName = "Gee", Department = "Marketing" });
    empTree.Insert(new Employee
    { Id = 3, FirstName = "Keith", LastName = "Harris", Department = "IT" });
    empTree.Insert(new Employee
    { Id = 4, FirstName = "Lucy", LastName = "Harrington", Department = "Sales" });
}
```




```
empTree.Insert(new Employee
{
    Id = 3, FirstName = "Eric", LastName = "Lang", Department = "Sales" });
empTree.Insert(new Employee
{
    Id = 5, FirstName = "David", LastName = "Liu", Department = "Marketing" });
}
```

- 14. 将显示为粗体的以下语句添加到 DoWork 方法的末尾。此代码调用 Select 方法列出二叉树中找到的部门。

```
static void DoWork()
{
    ...
    Console.WriteLine("List of departments");
    var depts = empTree.Select(d => d.Department);
    foreach (var dept in depts)
    {
        Console.WriteLine("Department: {0}", dept);
    }
}
```

- 15. 在“调试”菜单上，单击“启动但不调试”。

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

每个部门出现两次，因为每个部门都有两名员工。部门的顺序由 Employee 类的 CompareTo 方法确定，该方法使用每个员工的 Id 属性对数据进行排序。第一个部门是 Id 值为 1 的员工的部门，第二个部门是 Id 值为 2 的员工的部门，以此类推。

- 16. 按 Enter 键返回到 Visual Studio 2010。

- 17. 修改创建部门可枚举集合的语句，如下所示（粗体）：

```
var depts = empTree.Select(d => d.Department).Distinct();
```

Distinct 方法从可枚举集合中删除重复行。

- 18. 在“调试”菜单上，单击“启动但不调试”。

验证应用程序现在仅显示每个部门一次，如下所示：

```
List of departments
Department: IT
Department: Marketing
Department: Sales
```

- 19. 按 Enter 键返回到 Visual Studio 2010。

- 20. 将以下语句添加到 DoWork 方法的末尾。此代码块使用 Where 方法筛选员工，仅返回 IT 部门的员工。Select 方法返回整行，而不是投影特定列。

```
Console.WriteLine("\nAll employees in the IT department");
var ITEmployees =
    empTree.Where(e => String.Equals(e.Department, "IT"))
    .Select(emp => emp);

foreach (var emp in ITEmployees)
{
    Console.WriteLine(emp);
}
```

- 21. 将显示在 DoWork 方法末尾的代码添加到上一步代码之后。此代码使用 GroupBy 方法按部门对二叉树中找到的员工进行分组。外部 foreach 语句遍历每个组，显示部门名称。内部 foreach 语句显示每个部门中员工的姓名。

```
Console.WriteLine("\nAll employees grouped by department");
var employeesByDept = empTree.GroupBy(e => e.Department);

foreach (var dept in employeesByDept)
{
    Console.WriteLine("Department: {0}", dept.Key);
    foreach (var emp in dept)
    {
        Console.WriteLine("\t{0} {1}", emp.FirstName, emp.LastName);
    }
}
```

- 22. 在“调试”菜单上，单击“启动但不调试”。验证应用程序的输出如下所示：

```
List of departments
Department: IT
Department: Marketing
Department: Sales

Employees in the IT department
Id: 1, Name: Janet Gates, Dept: IT
Id: 4, Name: Keith Harris, Dept: IT

All employees grouped by department
Department: IT
Janet Gates
Keith Harris
Department: Marketing
Orlando Gee
David Liu
```

- 23. 按 Enter 键返回到 Visual Studio 2010。

## 使用查询运算符从 BinaryTree 检索数据

- 1. 在 DoWork 方法中，注释掉生成部门可枚举集合的语句，并用以下基于 from 和 select 查询运算符的语句（显示为粗体）替换它：

```
//var depts = empTree.Select(d => d.Department).Distinct();
// var depts = (from d in empTree
//              select d.Department).Distinct();
```

- 2. 注释掉生成 IT 部门员工可枚举集合的语句，并用以下显示为粗体的代码替换它：

```
//var ITEmployees =
//    empTree.Where(e => String.Equals(e.Department, "IT"))
//    .Select(emp => emp);
// var ITEmployees = from e in empTree
//                   where String.Equals(e.Department, "IT")
//                   select e;
```

- 3. 注释掉按部门对员工进行分组的可枚举集合生成语句，并用这里显示为粗体的语句替换它：

```
//var employeesByDept = empTree.GroupBy(e => e.Department);
// var employeesByDept = from e in empTree
//                       group e by e.Department;
```

- 4. 在“调试”菜单上，单击“启动但不调试”。验证应用程序的输出与之前相同。

- 5. 按 Enter 键返回到 Visual Studio 2010。

## LINQ 和延迟求值

使用 LINQ 定义可枚举集合时，无论是使用 LINQ 扩展方法还是使用查询运算符，都应记住，应用程序在执行 LINQ 扩展方法时并不会实际构建集合；只有在遍历集合时才会对其进行枚举。这意味着，在执行 LINQ 查询和检索查询识别的数据之间，原始集合中的数据可能会发生变化；您将始终获取最新数据。例如，以下查询（您之前见过）定义了一个美国公司的可枚举集合：

```
var usCompanies =
    from a in addresses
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

如果在定义 usCompanies 集合和遍历集合之间修改 addresses 数组中的数据（例如，如果您添加一家位于美国的新公司），您将看到此新数据。此策略称为延迟求值。

您可以强制求值 LINQ 查询并生成静态缓存集合。此集合是原始数据的副本，如果集合中的数据发生更改，它不会更改。LINQ 提供 ToList 方法来构建包含缓存数据副本的静态 List 对象。用法如下：

```
var usCompanies = from a in addresses.ToList()
 where String.Equals(a.Country, "United States")
 select a.CompanyName;
```

这次，在定义查询时公司列表是固定的。如果向 addresses 数组添加更多美国公司，遍历 usCompanies 集合时将看不到它们。LINQ 还提供 ToArray 方法，将缓存集合存储为数组。

在本章的最后一个练习中，您将比较使用 LINQ 查询的延迟求值与生成缓存集合的效果。

## 检查 LINQ 查询延迟求值和缓存求值的效果

- 1. 返回到 Visual Studio 2010，显示 QueryBinaryTree 项目，并编辑 Program.cs 文件。

- 2. 注释掉 DoWork 方法的内容，但构建 empTree 二叉树的语句除外，如下所示：

```
static void DoWork()
{
 Tree<Employee> empTree = new Tree<Employee>(new Employee
 {
 Id = 1, FirstName = "Janet", LastName = "Gates", Department = "IT" });
 empTree.Insert(new Employee
 {
 Id = 2, FirstName = "Orlando", LastName = "Gee", Department = "Marketing" });
 empTree.Insert(new Employee
 {
 Id = 4, FirstName = "Keith", LastName = "Harris", Department = "IT" });
 empTree.Insert(new Employee
 {
 Id = 6, FirstName = "Lucy", LastName = "Harrington", Department = "Sales" });
 empTree.Insert(new Employee
 {
 Id = 3, FirstName = "Eric", LastName = "Lang", Department = "Sales" });
```



```
empTree.Insert(new Employee
{ Id = 5, FirstName = "David", LastName = "Liu", Department = "Marketing" });
// comment out the rest of the method
...
}
```

**提示** 你可以通过在“代码和文本编辑器”窗口中选择整个代码块，然后单击工具栏上的“注释选定行”按钮，或者按 Ctrl+E 然后再按 C，来注释掉一段代码。

- **3.** 将以下语句添加到 `DoWork` 方法中，在构建 `empTree` 二叉树之后：

```
Console.WriteLine("All employees");
var allEmployees = from e in empTree
select e;
foreach (var emp in allEmployees)
{
    Console.WriteLine(emp);
}
```

此代码生成名为 `allEmployees` 的员工可枚举集合，然后遍历该集合，显示每个员工的详细信息。

- **4.** 在你在上一步中键入的语句后立即添加以下代码：

```
empTree.Insert(new Employee
{
    Id = 7,
    FirstName = "Donald",
    LastName = "Blanton",
    Department = "IT"
});
Console.WriteLine("\nEmployee added");
Console.WriteLine("All employees");
foreach (var emp in allEmployees)
    Console.WriteLine(emp);
}
```

这些语句将新员工添加到 `empTree` 树中，然后再次遍历 `allEmployees` 集合。

- **5.** 在“调试”菜单上，单击“启动但不调试”。验证应用程序的输出如下：

```
All employees
Id: 1, Name: Janet Gates, Dept: IT
Id: 2; Name: Orlando Gee, Dept: Marketing
Id: 3; Name: Eric Lang, Dept: Sales
Id: 4; Name: Keith Harris, Dept: IT
Id: 5; Name: David Liu, Dept: Marketing
Id: 6; Name: Lucy Harrington, Dept: Sales

Employee added
All employees
Id: 1; Name: Janet Gates, Dept: IT
Id: 2; Name: Orlando Gee, Dept: Marketing
Id: 3; Name: Eric Lang, Dept: Sales
Id: 4; Name: Keith Harris, Dept: IT
Id: 5; Name: David Liu, Dept: Marketing
Id: 6; Name: Lucy Harrington, Dept: Sales
```

请注意，当应用程序第二次遍历 allEmployees 集合时，显示的列表中包含 Donald Blanton，尽管该员工是在定义 allEmployees 集合之后才添加的。

- **6.** 按 Enter 键返回到 Visual Studio 2010。

- **7.** 在 `DoWork` 方法中，更改生成 allEmployees 集合的语句，以立即识别并缓存数据，如下面的粗体所示：

```
var allEmployees = from e in empTree.ToList<Employee>()
select e;
```

LINQ 提供了 ToList 和 ToArray 方法的泛型和非泛型版本。如果可能，最好使用这些方法的泛型版本，以确保结果的类型安全。select 运算符返回的数据是 Employee 对象，此步骤中显示的代码将 allEmployees 生成为泛型 List<Employee> 集合。如果你指定非泛型 ToList 方法，则 allEmployees 集合将是 object 类型的 List。

- **8.** 在“调试”菜单上，单击“启动但不调试”。验证应用程序的输出如下：

```
All employees
Id: 1; Name: Janet Gates, Dept: IT
Id: 2; Name: Orlando Gee, Dept: Marketing
Id: 3; Name: Eric Lang, Dept: Sales
Id: 4; Name: Keith Harris, Dept: IT
Id: 5; Name: David Liu, Dept: Marketing
Id: 6; Name: Lucy Harrington, Dept: Sales

Employee added
All employees
Id: 1; Name: Janet Gates, Dept: IT
Id: 2; Name: Orlando Gee, Dept: Marketing
Id: 3; Name: Eric Lang, Dept: Sales
Id: 4; Name: Keith Harris, Dept: IT
Id: 5; Name: David Liu, Dept: Marketing
Id: 6; Name: Lucy Harrington, Dept: Sales
```

请注意，这次，当应用程序第二次遍历 `allEmployees` 集合时，显示的列表中不包含 Donald Blanton。这是因为在 Donald Blanton 被添加到 `empTree` 二叉树之前，查询已被求值并缓存了结果。

- **9.** 按 Enter 键返回到 Visual Studio 2010。

在本章中，你学习了 LINQ 如何使用 `IEnumerable<T>` 接口和扩展方法来提供查询数据的机制。你还了解了这些功能如何支持 C# 中的查询表达式语法。

- 如果你想继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 21 章。
- 如果你想现在退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到保存对话框，请单击“是”并保存项目。

## 第 20 章速查表

| 目标 | 操作 |
|---|---|
| 从可枚举集合中投影指定字段 | 使用 Select 方法，并指定标识要投影字段的 lambda 表达式。例如：<br>`var customerFirstNames = customers.Select(cust => cust.FirstName);`<br>或使用 `from` 和 `select` 查询运算符。例如：<br>`var customerFirstNames = from cust in customers select cust.FirstName;` |
| 筛选可枚举集合中的行 | 使用 `Where` 方法，并指定包含行应匹配条件的 lambda 表达式。例如：<br>`var usCompanies = addresses.Where(addr => String.Equals(addr.Country, "United States")).Select(usComp => usComp.CompanyName);`<br>或使用 `where` 查询运算符。例如：<br>`var usCompanies = from a in addresses where String.Equals(a.Country, "United States") select a.CompanyName;` |
| 按特定顺序枚举数据 | 使用 OrderBy 方法，并指定标识用于对行进行排序的字段的 lambda 表达式。例如：<br><br>var companyNames =<br>addresses.OrderBy(addr => addr.CompanyName)<br>.Select(comp => comp.CompanyName);<br><br>或使用 orderby 查询运算符。例如：<br><br>var companyNames =<br>from a in addresses<br>orderby a.CompanyName<br>select a.CompanyName; |
| 按字段中的值对数据进行分组 | 使用 GroupBy 方法，并指定标识用于对行进行分组的字段的 lambda 表达式。例如：<br><br>var companiesGroupedByCountry =<br>addresses.GroupBy(addr => addr.Country);<br><br>或使用 group by 查询运算符。例如：<br><br>var companiesGroupedByCountry =<br>from a in addresses<br>group a by a.Country; |
| 连接两个不同集合中保存的数据 | 使用 Join 方法，指定要连接的集合、连接条件和结果字段。例如：<br><br>var citiesAndCustomers =<br>customers.<br>.Select(c => new { c.FirstName, c.LastName, c.CompanyName }).<br>Join(addresses, custs => custs.CompanyName,<br>addr => addr.CompanyName,<br>(custs, addr) => new {custs.FirstName, custs.LastName,<br>addr.Country});<br><br>或使用 join 查询运算符。例如：<br><br>var citiesAndCustomers =<br>from c in customers<br>join a in addresses<br>on c.CompanyName equals a.CompanyName<br>select new { c.FirstName, c.LastName, a.Country }; |
| 强制立即生成 LINQ 查询的结果 | 使用 ToList 或 ToArray 方法生成包含结果的列表或数组。例如：<br><br>var allEmployees =<br>from e in empTree.ToList<Employee>()<br>select e; |

## 第 21 章
运算符重载

完成本章后，你将能够：

- 为自己的类型实现二元运算符。
- 为自己的类型实现一元运算符。
- 为自己的类型编写递增和递减运算符。
- 了解需要将某些运算符成对实现的必要性。
- 为自己的类型实现隐式转换运算符。
- 为自己的类型实现显式转换运算符。

你已大量使用标准运算符符号（如 + 和 ->）对类型（如 int 和 double）执行标准操作（如加法和减法）。许多内置类型都为每个运算符提供了预定义的行为。你还可以定义运算符对自己的结构和类的行为，这是本章的主题。

## 了解运算符

在深入探讨运算符的工作原理以及如何重载它们之前，有必要回顾一下运算符的一些基本方面。总结如下：

- 你使用运算符将操作数组合成表达式。每个运算符都有其自身的语义，具体取决于它所处理的类型。例如，+ 运算符在用于数值类型时表示“加”，在用于字符串时表示“连接”。

- 每个运算符都有优先级。例如，* 运算符的优先级高于 + 运算符。这意味着表达式 a + b * c 与 a + (b * c) 相同。

- 每个运算符还具有结合性，用于定义运算符是从左到右还是从右到左求值。例如，= 运算符是右结合的（它从右到左求值），因此 a = b = c 与 a = (b = c) 相同。

- 一元运算符是只有一个操作数的运算符。例如，递增运算符 (++) 是一元运算符。

- 二元运算符是有两个操作数的运算符。例如，乘法运算符 (*) 是二元运算符。





## 运算符约束

在本书中，你已经看到 C# 允许你在定义自己的类型时重载方法。C# 还允许你为自己的类型重载许多现有的运算符符号，尽管语法略有不同。当你这样做时，你实现的运算符会自动归入一个定义明确的框架，遵循以下规则：

- 你不能更改运算符的优先级和结合性。优先级和结合性基于运算符符号（例如 +），而不是基于使用运算符符号的类型（例如 int）。因此，表达式 a + b * c 始终等同于 a + (b * c)，无论 a、b 和 c 的类型如何。

- 你不能更改运算符的多重性（操作数的数量）。例如，*（乘法符号）是一个二元运算符。如果你为自己的类型声明 * 运算符，它必须是一个二元运算符。

- 你不能发明新的运算符符号。例如，你不能创建一个新的运算符符号，例如 ** 用于将一个数字提升到另一个数字的幂。你必须为此创建一个方法。

- 你不能更改运算符应用于内置类型时的含义。例如，表达式 1 + 2 具有预定义的含义，你不允许覆盖此含义。如果你能这样做，事情就会太复杂了！

- 有些运算符符号你无法重载。例如，你不能重载点（.）运算符，它表示访问类成员。同样，如果你能这样做，会导致不必要的复杂性。

> **提示** 你可以使用索引器来模拟 [] 作为运算符。同样，你可以使用属性来模拟赋值（=）作为运算符，并可以使用委托来模拟函数调用作为运算符。

## 重载的运算符

要定义自己的运算符行为，必须重载所选运算符。你使用类似方法的语法，带有返回类型和参数，但方法的名称是关键字 operator 与你正在声明的运算符符号组合在一起。例如，以下代码显示了一个名为 Hour 的用户定义结构，它定义了一个二元 + 运算符来相加两个 Hour 实例：

```
struct Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }
    public static Hour operator +(Hour lhs, Hour rhs)
    {
        return new Hour(lhs.value + rhs.value);
    }
    ...
    private int value;
}
```

请注意以下几点：

- 运算符是 public 的。所有运算符都必须是 public。
- 运算符是 static 的。所有运算符都必须是 static。运算符从来不是多态的，不能使用 virtual、abstract、override 或 sealed 修饰符。
- 二元运算符（如前面所示的 + 运算符）有两个显式参数，一元运算符有一个显式参数。（C++ 程序员应注意，运算符从来没有隐藏的 this 参数。）

> **提示** 在声明高度样式化的功能（例如运算符）时，为参数采用命名约定很有用。例如，开发人员通常为二元运算符使用 `lhs` 和 `rhs`（分别是 left-hand side 和 right-hand side 的缩写）。

当你对两个 Hour 类型的表达式使用 + 运算符时，C# 编译器会自动将你的代码转换为对 operator+ 方法的调用。C# 编译器将代码

```
Hour Example(Hour a, Hour b)
{
    return a + b;
}
```

转换为：

```
Hour Example(Hour a, Hour b)
{
    return Hour.operator +(a, b); // pseudocode
}
```

但是请注意，此语法是伪代码，不是有效的 C#。你只能在标准的中缀表示法中使用二元运算符（符号位于操作数之间）。

在声明运算符时，还有一条最终规则必须遵守（否则，你的代码将无法编译）：至少一个参数必须始终是包含类型。在前面针对 Hour 类的 operator+ 示例中，参数 a 或 b 中至少一个必须是 Hour 对象。在此示例中，两个参数都是 Hour 对象。但是，有时你可能希望定义 `operator+` 的其他实现，例如将整数（小时数）添加到 `Hour` 对象——第一个参数可以是 `Hour`，第二个参数可以是整数。这条规则使编译器在尝试解析运算符调用时更容易知道在哪里查找，并且还确保你不能更改内置运算符的含义。

## 创建对称运算符

在前一节中，你学习了如何声明二元 `+` 运算符来相加两个 `Hour` 类型的实例。`Hour` 结构还有一个构造函数，可从 `int` 创建 `Hour`。这意味着你可以将 `Hour` 和 `int` 相加——你只需先使用 `Hour` 构造函数将 `int` 转换为 `Hour`。例如：

```
Hour a = ...;
int b = ...;
Hour sum = a + new Hour(b);
```

这当然是有效的代码，但不如直接将 `Hour` 和 `int` 相加那样清晰简洁，例如：

```
Hour a = ...;
int b = ...;
Hour sum = a + b;
```

要使表达式 `(a + b)` 有效，你必须指定将 `Hour`（`a`，在左侧）和 `int`（`b`，在右侧）相加的含义。换句话说，你必须声明一个二元 `+` 运算符，其第一个参数是 `Hour`，第二个参数是 `int`。以下代码显示了推荐的方法：

```
struct Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }
    ...
    public static Hour operator +(Hour lhs, Hour rhs)
    {
        return new Hour(lhs.value + rhs.value);
    }

    public static Hour operator +(Hour lhs, int rhs)
    {
        return lhs + new Hour(rhs);
    }
    ...
    private int value;
}
```

请注意，运算符的第二个版本所做的只是从其 int 参数构造一个 Hour，然后调用第一个版本。这样一来，运算符背后的真实逻辑就保存在一个地方。要点是，额外的 operator + 只是让现有功能更易于使用。另外，请注意，你不应该为该运算符提供许多不同的版本，每个版本都有不同的第二个参数类型——相反，只处理常见且有意义的情况，如果需要不寻常的情况，让类的用户自行采取额外步骤。

此 operator+ 声明了如何将 Hour 作为左操作数和 int 作为右操作数相加。它不声明如何将 int 作为左操作数和 Hour 作为右操作数相加：

```
int a = ...;
Hour b = ...;
Hour sum = a + b; // compile-time error
```

这违反直觉。如果你可以写出表达式 a + b，你也期望能写出 b + a。因此，你应该提供 operator+ 的另一个重载：

```
struct Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }
    ...
    public static Hour operator +(Hour lhs, int rhs)
    {
        return lhs + new Hour(rhs);
    }

    public static Hour operator +(int lhs, Hour rhs)
    {
        return new Hour(lhs) + rhs;
    }
    ...
    private int value;
}
```

> **注意** C++ 程序员应注意，你必须自己提供重载。编译器不会为你编写重载，也不会悄悄交换两个操作数的顺序来查找匹配的运算符。

## 运算符与语言互操作性

并非所有使用公共语言运行时 (CLR) 执行的语言都支持或理解运算符重载。如果你正在创建希望从其他语言使用的类，如果你重载了运算符，则应提供支持相同功能的替代机制。例如，假设你为 Hour 结构实现了 operator+：

```
public static Hour operator +(Hour lhs, int rhs)
{
    ...
}
```

如果你需要从 Visual Basic 应用程序使用你的类，还应提供一个实现相同功能的 Add 方法：

```
public static Hour Add(Hour lhs, int rhs)
{
    ...
}
```

## 理解复合赋值求值

复合赋值运算符（例如 +=）始终根据其关联运算符（例如 +）进行求值。换句话说，语句

```
a += b;
```

会自动求值为：

```
a = a + b;
```

一般来说，表达式 a @= b（其中 @ 表示任何有效运算符）始终求值为 a = a @ b。如果你重载了适当的简单运算符，那么在使用其关联复合赋值运算符时，会自动调用重载版本。例如：

```
Hour a = ...;
int b = ...;
a += b; // same as a = a + b
a = a + b; // same as a = a + b
```

第一个复合赋值表达式（a += a）是有效的，因为 a 是 Hour 类型，而 Hour 类型声明了一个二元 operator+，其两个参数都是 Hour。同样，第二个复合赋值表达式（a += b）也是有效的，因为 a 是 Hour 类型且 b 是 int 类型。Hour 类型还声明了一个二元 operator+，其第一个参数是 Hour，第二个参数是 int。但是请注意，你不能写出表达式 b += a，因为这等同于 b = b + a。虽然加法是有效的，但赋值无效，因为无法将 Hour 赋值给内置的 int 类型。





## 声明递增和递减运算符

C# 允许你声明自己的递增 (++) 和递减 (--) 运算符版本。声明这些运算符时适用常规规则：它们必须是 public，必须是 static，并且必须是一元运算符（只能接受单个参数）。以下是 Hour 结构体的递增运算符：

```csharp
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

递增和递减运算符的独特之处在于它们可以用于前缀和后缀形式。C# 巧妙地为前缀和后缀版本使用相同的运算符。后缀表达式的结果是表达式发生前运算符的值。换句话说，编译器实际上将代码

```csharp
Hour now = new Hour(9);
Hour postfix = now++;
```

转换为：

```csharp
Hour now = new Hour(9);
Hour postfix = now;
now = Hour.operator ++(now); // pseudocode, not valid C#
```

前缀表达式的结果是运算符的返回值。C# 编译器实际上将代码

```csharp
Hour now = new Hour(9);
Hour prefix = ++now;
```

转换为：

```csharp
Hour now = new Hour(9);
Hour prefix = Hour.operator ++(now); // pseudocode, not valid C#
```

这种等价性意味着递增和递减运算符的返回类型必须与参数类型相同。

### 比较结构体和类中的运算符

请注意，`Hour` 结构体中递增运算符的实现之所以有效，仅仅是因为 `Hour` 是一个结构体。如果将 `Hour` 改为类，但保留其递增运算符的实现不变，你会发现后缀转换无法给出正确答案。如果你记得类是引用类型，并重新审视前面解释的编译器转换，就能明白为什么会出现这种情况：

```csharp
Hour now = new Hour(9);
Hour postfix = now;
now = Hour.operator++(now); // pseudocode, not valid C#
```

如果 `Hour` 是类，赋值语句 `postfix = now` 会使变量 `postfix` 引用与 `now` 相同的对象。更新 `now` 会自动更新 `postfix`。如果 `Hour` 是结构体，赋值语句会在 `postfix` 中创建 `now` 的副本，对 `now` 的任何更改都不会影响 `postfix`，这正是我们想要的。

当 `Hour` 是类时，递增运算符的正确实现如下：

```csharp
class Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }
    ...
    public static Hour operator ++(Hour arg)
    {
        return new Hour(arg.value + 1);
    }
    ...
    private int value;
}
```

请注意，`operator ++` 现在基于原始数据创建一个新对象。新对象中的数据被递增，但原始数据保持不变。虽然这样可行，但递增运算符的编译器转换会导致每次使用时都创建一个新对象。这在内存使用和垃圾回收开销方面可能代价高昂。因此，建议在定义类型时限制运算符重载。此建议适用于所有运算符，而不仅仅是递增运算符。

### 定义运算符对

某些运算符天然成对出现。例如，如果你可以使用 `!=` 运算符比较两个 `Hour` 值，那么你会期望也能使用 `==` 运算符比较两个 `Hour` 值。C# 编译器强制执行这一非常合理的期望：如果你定义了 `operator ==` 或 `operator !=` 之一，则必须同时定义两者。这一“非此即彼”规则也适用于 < 和 > 运算符以及 <= 和 >= 运算符。C# 编译器不会为你编写这些运算符的任何对应项。无论它们看起来多么明显，你都必须亲自显式地编写它们。以下是 Hour 结构体的 == 和 != 运算符：

```csharp
struct Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }

    ...

    public static bool operator ==(Hour lhs, Hour rhs)
    {
        return lhs.value == rhs.value;
    }

    public static bool operator !=(Hour lhs, Hour rhs)
    {
        return lhs.value != rhs.value;
    }

    ...

    private int value;
}
```

这些运算符的返回类型实际上不必是布尔值。但是，如果你使用其他类型，必须有非常充分的理由，否则这些运算符可能会非常令人困惑！

> **注意** 如果在类中定义 operator == 和 operator !=，并且你正在创建结构体，则还应重写从 System.Object 或 System.ValueType 继承的 Equals 和 GetHashCode 方法。Equals 方法应表现出与 operator == 完全相同的行为。（你应该以另一个为基础来定义其中一个。）GetHashCode 方法由 Microsoft .NET Framework 中的其他类使用。（例如，当你将对象用作哈希表中的键时，会在对象上调用 GetHashCode 方法来帮助计算哈希值。有关详细信息，请参阅随 Visual Studio 2010 提供的 .NET Framework 参考文档。）此方法只需返回一个区别性的整数值。（但是，不要从所有对象的 GetHashCode 方法返回相同的整数，因为这会使哈希算法失效。）

## 实现运算符

在以下练习中，你将开发一个模拟复数的类。

复数有两个元素：实部和虚部。通常，复数表示为 (x + yi) 的形式，其中 x 是实部，yi 是虚部。x 和 y 的值是普通整数，i 表示 –1 的平方根（这就是 yi 是虚部的原因）。尽管复数感觉相当晦涩和理论化，但在电子学、应用数学、物理学以及工程的许多方面都有大量用途。

> 注意 .NET Framework 4.0 现在在 System.Numerics 命名空间中包含一个名为 Complex 的类型，用于实现复数，因此不再真正需要定义自己的实现。但是，了解如何为该类型实现一些常见运算符仍然很有指导意义。

你将实现复数，表示为一对整数，分别代表实部和虚部的系数 x 和 y。你还将实现使用复数进行简单算术运算所需的运算符。下表总结了如何对一对复数 (a + bi) 和 (c + di) 执行四种主要算术运算。

| 操作 | 计算 |
|---|---|
| (a + bi) + (c + di) | ((a + c) + (b + d)i) |
| (a + bi) – (c + di) | ((a – c) + (b – d)i) |
| (a + bi) * (c + di) | ((a * c – b * d) + (b * c + a * d)i) |
| (a + bi) / (c + di) | (((a * c + b * d) / (c * c + d * d)) + (b * c – a * d) / (c * c + d * d))i) |

### 创建 Complex 类，并实现算术运算符

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。
- 2. 打开 ComplexNumbers 项目，位于你的文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter21\ComplexNumbers 文件夹中。这是一个控制台应用程序，你将使用它来生成和测试代码。Program.cs 文件包含熟悉的 DoWork 方法。
- 3. 在“项目”菜单上，单击“添加类”。在“添加新项 – 复数”对话框中，在“名称”文本框中键入 Complex.cs，然后单击“添加”。Visual Studio 将创建 Complex 类，并在“代码和文本编辑器”窗口中打开 Complex.cs 文件。
- 4. 将自动整数属性 Real 和 Imaginary 添加到 Complex 类中，如下面所示。你将使用这两个属性来保存复数的实部和虚部。

```csharp
class Complex
{
    public int Real { get; set; }
    public int Imaginary { get; set; }
}
```





- 5. 将下一行显示为粗体的构造函数添加到 Complex 类中。此构造函数接受两个 int 参数，并使用它们来填充 Real 和 Imaginary 属性。

```
class Complex
{
    ...
    public Complex(int real, int imaginary)
    {
        this.Real = real;
        this.Imaginary = imaginary;
    }
}
```

- 6. 重写如下所示为粗体的 ToString 方法。此方法返回表示复数的字符串，形式为 (x + yi)。

```
class Complex
{
    ...
    public override string ToString()
    {
        return String.Format("({0} + {1}i)", this.Real, this.Imaginary);
    }
}
```

- 7. 将如下所示为粗体的重载 + 运算符添加到 Complex 类中。这是二元加法运算符。它接受两个 Complex 对象，通过执行练习开头表格中显示的计算将它们相加。该运算符返回一个包含此计算结果的新 Complex 对象。

```
class Complex
{
    ...
    public static Complex operator +(Complex lhs, Complex rhs)
    {
        return new Complex(lhs.Real + rhs.Real, lhs.Imaginary + rhs.Imaginary);
    }
}
```

- 8. 将重载 – 运算符添加到 Complex 类中。此运算符遵循与重载 + 运算符相同的形式。

```
class Complex
{
    ...
    public static Complex operator -(Complex lhs, Complex rhs)
    {
        return new Complex(lhs.Real - rhs.Real, lhs.Imaginary - rhs.Imaginary);
    }
}
```

- 9. 实现 * 运算符和 / 运算符。这两个运算符遵循与前两个运算符相同的形式，尽管计算稍微复杂一些。

(/ 运算符的计算已分解为两个步骤，以避免代码行过长。)

```
class Complex
{
    ...
    public static Complex operator *(Complex lhs, Complex rhs)
    {
        return new Complex(lhs.Real * rhs.Real - lhs.Imaginary * rhs.Real,
            lhs.Imaginary * rhs.Imaginary + lhs.Real * rhs.Imaginary);
    }
}
```

```
public static Complex operator /(Complex lhs, Complex rhs)
{
    int realElement = (lhs.Real * rhs.Real + lhs.Imaginary * rhs.Imaginary) /
        (rhs.Real * rhs.Real + rhs.Imaginary * rhs.Imaginary);
    int imaginaryElement = (lhs.Imaginary * rhs.Real - lhs.Real * rhs.Imaginary) /
        (rhs.Real * rhs.Real + rhs.Imaginary * rhs.Imaginary);
    return new Complex(realElement, imaginaryElement);
}
```

## 10. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。将以下显示为粗体的语句添加到 Program 类的 DoWork 方法中：

```
static void DoWork()
{
    Complex first = new Complex(10, 4);
    Complex second = new Complex(5, 2);

    Console.WriteLine("first is {0}", first);
    Console.WriteLine("second is {0}", second);

    Complex temp = first + second;
    Console.WriteLine("Add: result is {0}", temp);

    temp = first - second;
    Console.WriteLine("Subtract: result is {0}", temp);

    temp = first * second;
    Console.WriteLine("Multiply: result is {0}", temp);

    temp = first / second;
    Console.WriteLine("Divide: result is {0}", temp);
}
```

此代码创建表示复数值 (10 + 4i) 和 (5 + 2i) 的两个 Complex 对象。代码显示它们，然后测试您刚刚定义的每个运算符，并在每种情况下显示结果。

## 11. 在“调试”菜单上，单击“启动但不调试”。

验证应用程序是否显示以下图像中所示的结果。

![](img/463ad6792591f4a313df4fe3bda5f9d3_461_0.png)

- 12. 关闭应用程序，并返回到 Visual Studio 2010 编程环境。

您现在已创建一个模拟复数并支持基本算术运算的类型。在下一个练习中，您将扩展 Complex 类并提供相等运算符 == 和 !=。请记住，如果实现这些运算符，还应重写类从 Object 类型继承的 Equals 和 GetHashCode 方法。

## 实现相等运算符

- 1. 在 Visual Studio 2010 中，在“代码和文本编辑器”窗口中显示 Complex.cs 文件。

- 2. 将如下所示为粗体的 == 和 != 运算符添加到 Complex 类中。请注意，这两个运算符都使用 Equals 方法。Equals 方法将类的一个实例与作为参数指定的另一个实例进行比较。如果相等，则返回 true，否则返回 false。

```
class Complex
{
    ...
    public static bool operator ==(Complex lhs, Complex rhs)
    {
        return lhs.Equals(rhs);
    }

    public static bool operator !=(Complex lhs, Complex rhs)
    {
        return !(lhs.Equals(rhs));
    }
}
```

- 3. 在“生成”菜单上，单击“重新生成解决方案”。

“错误列表”窗口显示以下警告消息：

```
'ComplexNumbers.Complex' defines operator == or operator != but does not override Object.GetHashCode()
'ComplexNumbers.Complex' defines operator == or operator != but does not override Object.Equals(object o)
```

如果定义 == 和 != 运算符，还应重写从 System.Object 继承的 Equals 和 GetHashCode 方法。

注意 如果未显示“错误列表”窗口，请在“视图”菜单上单击“错误列表”。

## 4. 在 Complex 类中重写如下所示为粗体的 Equals 方法：

```
class Complex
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

Equals 方法将 Object 作为参数。此代码验证参数的类型是否实际上是 Complex 对象。如果是，此代码将比较当前实例和传入参数中的 Real 和 Imaginary 属性的值。如果相同，则该方法返回 true，否则返回 false。如果传入的参数不是 Complex 对象，则该方法返回 false。

重要 很想这样编写 Equals 方法：

```
public override bool Equals(Object obj)
{
    Complex compare = obj as Complex;
    if (compare != null)
    {
        return (this.Real == compare.Real) &&
               (this.Imaginary == compare.Imaginary);
    }
    else
    {
        return false;
    }
}
```

但是，表达式 compare != null 会调用 Complex 类的 != 运算符，该运算符会再次调用 Equals 方法，从而导致无限递归循环。

- 5. 重写 GetHashCode 方法。此实现仅调用从 Object 类继承的方法，但如果您愿意，可以提供自己的机制来为对象生成哈希代码。

```
class Complex
{
    ...
    public override int GetHashCode()
    {
        return base.GetHashCode();
    }
}
```

- 6. 在“生成”菜单上，单击“重新生成解决方案”。

验证解决方案现在生成时不报告任何警告。

- 7. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。将以下代码添加到 DoWork 方法的末尾：

```
static void DoWork()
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

> 注意 表达式 temp == temp 会生成一条警告消息“对同一变量进行比较；是否想比较其他内容？”在这种情况下，可以忽略该警告，因为此比较是故意的；其目的是验证 == 运算符是否按预期工作。

- 8. 在“调试”菜单上，单击“启动但不调试”。验证显示的最后两条消息是这些：

```
Comparison: temp == first
Comparison: temp == temp
```

- 9. 关闭应用程序，并返回到 Visual Studio 2010。





## 理解转换运算符

有时您需要将一种类型的表达式转换为另一种类型。例如，下面的方法声明了一个单个 double 参数：

```csharp
class Example
{
    public static void MyDoubleMethod(double parameter)
    {
        ...
    }
}
```

您可能合理地期望，调用 MyDoubleMethod 时只能使用 double 类型的值作为参数，但事实并非如此。C# 编译器也允许使用非 double 类型的参数调用 MyDoubleMethod，但前提是该值可以转换为 double。例如，您可以提供一个 int 参数。在这种情况下，编译器会生成代码，在调用方法时将参数从 int 转换为 double。

### 提供内置转换

内置类型具有一些内置转换。例如，如前所述，int 可以隐式转换为 double。隐式转换不需要特殊语法，并且永远不会抛出异常：

```csharp
Example.MyDoubleMethod(42); // implicit int-to-double conversion
```

隐式转换有时也称为扩大转换，因为结果比原始值更宽——它至少包含与原始值一样多的信息，且不会丢失任何信息。

另一方面，double 不能隐式转换为 int：

```csharp
class Example
{
    public static void MyIntMethod(int parameter)
    {
        ...
    }
}
...
... MyIntMethod(42.0); // compile-time error
```

当将 double 转换为 int 时，存在丢失信息的风险，因此转换不会自动执行。（考虑一下如果 MyIntMethod 的参数是 42.5 会发生什么——应该如何转换？）double 可以转换为 int，但转换需要显式表示法（强制转换）：

```csharp
Example.MyIntMethod((int)42.0);
```

显式转换有时也称为 _收窄转换_，因为结果比原始值更窄（即，它可能包含较少的信息）并且可能抛出 _OverflowException_。C# 允许您为自定义用户定义类型提供转换运算符，以控制将值转换为其他类型是否合理，以及这些转换是隐式还是显式。

### 实现用户定义的转换运算符

声明用户定义转换运算符的语法与声明重载运算符的语法类似。转换运算符必须是 `public`，并且也必须是 `static`。下面是一个转换运算符，它允许 `Hour` 对象隐式转换为 `int`：

```csharp
struct Hour
{
    ...
    public static implicit operator int (Hour from)
    {
        return this.value;
    }

    private int value;
}
```

正在转换的源类型声明为单个参数（在此例中为 `Hour`），正在转换的目标类型声明为关键字 `operator` 后面的类型名（在此例中为 `int`）。在关键字 `operator` 之前不指定返回类型。

在声明自己的转换运算符时，必须指定它们是隐式转换运算符还是显式转换运算符。为此，请使用 `implicit` 和 `explicit` 关键字。例如，前面提到的 `Hour` 到 `int` 转换运算符是隐式的，这意味着 C# 编译器可以隐式使用它（而不需要强制转换）：

```csharp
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

如果转换运算符被声明为 `explicit`，则前面的示例将无法编译，因为显式转换运算符需要显式强制转换：

```csharp
Example.MyOtherMethod((int)lunch); // explicit Hour to int conversion
```

### 重新探讨创建对称运算符

转换运算符为您提供了解决提供对称运算符问题的替代方法。例如，与如前面所示为 Hour 结构提供三个版本的 operator+（Hour + Hour、Hour + int 和 int + Hour）不同，您可以提供一个版本的 operator+（接受两个 Hour 参数）和一个隐式 int 到 Hour 转换，如下所示：

```csharp
struct Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }

    public static Hour operator +(Hour lhs, Hour rhs)
    {
        return new Hour(lhs.value + rhs.value);
    }

    public static implicit operator Hour(int from)
    {
        return new Hour (from);
    }

    ...
    private int value;
}
```

如果将 Hour 与 int 相加（无论顺序如何），C# 编译器会自动将 int 转换为 Hour，然后使用两个 Hour 参数调用 operator+：

```csharp
void Example(Hour a, int b)
{
    Hour eg1 = a + b; // b converted to an Hour
    Hour eg2 = b + a; // b converted to an Hour
}
```

### 编写转换运算符

在以下练习中，您将向 Complex 类添加更多运算符。您将从编写一对转换运算符开始，这些运算符在 int 类型和 Complex 类型之间进行转换。将 int 转换为 Complex 对象始终是安全的过程，并且永远不会丢失信息（因为 int 实际上只是没有虚部的复数）。因此，您将实现此操作作为隐式转换运算符。然而，反之则不成立，要将 Complex 对象转换为 int，您必须丢弃虚部。因此，您将实现此转换运算符为显式。

### 实现转换运算符

- 1. 返回 Visual Studio 2010，在“代码和文本编辑器”窗口中显示 Complex.cs 文件。向 Complex 类添加下一行所示的粗体构造函数。此构造函数接受一个 int 参数，并使用它来初始化 Real 属性。虚部属性设置为 0。

```csharp
class Complex
{
    ...
    public Complex(int real)
    {
        this.Real = real;
        this.Imaginary = 0;
    }
    ...
}
```

- 2. 向 Complex 类添加以下隐式转换运算符。此运算符通过使用您在上一步中创建的构造函数返回 Complex 类的新实例，从 int 转换为 Complex 对象。

```csharp
class Complex
{
    ...
    public static implicit operator Complex(int from)
    {
        return new Complex(from);
    }
    ...
}
```

- 3. 向 Complex 类添加下一行所示的显式转换运算符。此运算符接受一个 Complex 对象并返回 Real 属性的值。此转换会丢弃复数的虚部。

```csharp
class Complex
{
    ...
    public static explicit operator int(Complex from)
    {
        return from.Real;
    }
}
```

- 4. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。将以下代码添加到 DoWork 方法的末尾：

```csharp
static void DoWork()
{
    ...
    Console.WriteLine("Current value of temp is {0}", temp);
    if (temp == 2)
    {
        Console.WriteLine("Comparison after conversion: temp == 2");
    }
    else
    {
        Console.WriteLine("Comparison after conversion: temp != 2");
    }
    temp += 2;
    Console.WriteLine("Value after adding 2: temp = {0}", temp);
}
```

这些语句测试将 int 转换为 Complex 对象的隐式运算符。if 语句将 Complex 对象与 int 进行比较。编译器生成代码，先将 int 转换为 Complex 对象，然后调用 Complex 类的 == 运算符。向 temp 变量添加 2 的语句将 int 值 2 转换为 Complex 对象，然后使用 Complex 类的 + 运算符。

- 5. 将以下语句添加到 DoWork 方法的末尾：

```csharp
static void DoWork()
{
    ...
    int tempInt = temp;
    Console.WriteLine("Int value after conversion: tempInt = {0}", tempInt);
}
```

第一条语句尝试将 Complex 对象赋值给 int 变量。





- 6. 在“生成”菜单上，单击“重新生成解决方案”。

解决方案生成失败，编译器在“错误列表”窗口中报告以下错误：

```
Cannot implicitly convert type 'ComplexNumbers.Complex' to 'int'. An explicit conversion exists (are you missing a cast?)
```

将 Complex 对象转换为 int 的运算符是显式转换运算符，因此必须指定强制转换。

- 7. 修改尝试将 Complex 值存储在 int 变量中的语句以使用强制转换，如下所示：

```
int tempInt = (int)temp;
```

- 8. 在“调试”菜单上，单击“启动但不调试”。验证解决方案现在已生成，并且最后四条语句的输出如下：

```
Current value of temp is (2 + 0i)
Comparison after conversion: temp == 2
Value after adding 2: temp = (4 + 0i)
Int value after conversion: tempInt = 4
```

- 9. 关闭应用程序，并返回到 Visual Studio 2010。

在本章中，你学习了如何重载运算符以及提供特定于类或结构的功能。你实现了一些常见的算术运算符，还创建了可用于比较类实例的运算符。最后，你学习了如何创建隐式和显式转换运算符。

- 如果要继续学习下一章

保持 Visual Studio 2010 运行，并转到第 22 章。

- 如果要立即退出 Visual Studio 2010

在“文件”菜单上，单击“退出”。如果看到“保存”对话框，请单击“是”并保存项目。

## 第 21 章快速参考

| 实现运算符 | 编写关键字 public 和 static，后跟返回类型，后跟运算符关键字，后跟正在声明的运算符符号，后跟括号内的相应参数。在方法体中实现运算符的逻辑。例如：<br>class Complex<br>{<br>...<br>public static bool operator ==(Complex lhs, Complex rhs)<br>{<br>... // 实现 == 运算符的逻辑<br>}<br>...<br>} |
|---|---|
| 定义转换运算符 | 编写关键字 public 和 static，后跟关键字 implicit 或 explicit，后跟运算符关键字，后跟正在转换为的类型，后跟作为单个参数的括号内的正在转换的类型。例如：<br>class Complex<br>{<br>...<br>public static implicit operator Complex(int from)<br>{<br>... // 将 int 转换的代码<br>}<br>...<br>} |

## 第四部分

## 生成 Windows Presentation Foundation 应用程序

- 在此部分中：
- Windows Presentation Foundation 简介 .................... 443
- 获取用户输入 ............................................ 477
- 执行验证 ........................................... 509

## 第 22 章 Windows Presentation Foundation 简介

完成本章后，你将能够：

- 创建 Microsoft Windows Presentation Foundation (WPF) 应用程序。
- 使用常见的 WPF 控件，例如标签、文本框和按钮。
- 为 WPF 控件定义样式。
- 在设计时和运行时通过代码更改 WPF 窗体和控件的属性。
- 处理 WPF 窗体和控件公开的事件。

既然你已完成本书前三部分中的练习并研究了示例，那么你应该已精通 C# 语言。你已学习如何使用 Microsoft C# 编写程序和创建组件，并且应该了解该语言的许多细微之处，例如扩展方法、lambda 表达式以及值类型和引用类型之间的区别。你现在已掌握基本语言技能，在第四部分中，你将在此基础上扩展它们，并使用 C# 利用作为 Microsoft .NET Framework 一部分提供的图形用户界面 (GUI) 库。特别是，你将了解如何使用 System.Windows 命名空间中的对象来创建 WPF 应用程序。

在本章中，你将学习如何使用大多数 GUI 应用程序都具有的常见组件来生成基本 WPF 应用程序。你将了解如何使用“设计视图”和“属性”窗口，以及使用可扩展应用程序标记语言（即 XAML）来设置 WPF 窗体和控件的属性。你还将学习如何使用 WPF 样式来构建可轻松调整以符合组织演示标准的用户界面。最后，你将学习如何拦截和处理 WPF 窗体和控件公开的一些事件。

### 创建 WPF 应用程序

例如，你将创建一个应用程序，用户可使用该应用程序输入和显示 Middleshire Bell Ringers Association（一群最优秀的钟声演奏者组成的受人尊敬的团体）成员的详细信息。最初，你将保持应用程序非常简单，专注于布局窗体并确保一切正常。在此过程中，你将了解 WPF 提供的一些用于构建高度适应性用户界面的功能。在后续章节中，你将提供菜单并学习如何实现验证，以确保输入的数据有意义。以下图形显示了完成应用程序后的外观。（你可以通过生成并运行文档文件夹中 Microsoft Press\Visual CSharp Step By Step\Chapter 22\BellRingers - Complete 文件夹内的 BellRingers 项目来查看已完成的版本。）

![](img/463ad6792591f4a313df4fe3bda5f9d3_474_0.png)

### 生成 WPF 应用程序

在本练习中，你将通过创建新项目、布局窗体并向窗体添加控件，开始生成 Middleshire Bell Ringers Association 应用程序。你在之前的章节中已在 Microsoft Visual Studio 2010 中使用过现有的 WPF 应用程序，因此前几个练习的大部分内容对你来说将是复习。

- 创建 Middleshire Bell Ringers Association 项目

- 1. 如果 Visual Studio 2010 未运行，请启动它。

- 2. 如果你使用的是 Visual Studio 2010 标准版或 Visual Studio 2010 专业版，请执行以下操作来创建新的 WPF 应用程序：

- 2.1. 在“文件”菜单上，指向“新建”，然后单击“项目”。

“新建项目”对话框打开。

- 2.2. 在左窗格中，展开“已安装的模板”（如果尚未展开），展开 Visual C#，然后单击“Windows”。

- 2.3. 在中间窗格中，单击“WPF 应用程序”图标。

- 2.4. 在“位置”字段中，在“文档”文件夹下键入 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 22。
- 2.5. 在“名称”字段中，键入 BellRingers。
- 2.6. 单击“确定”。

- 3. 如果你使用的是 Microsoft Visual C# 2010 Express，请执行以下任务来创建新的图形应用程序：
- 3.1. 在“文件”菜单上，单击“新建项目”。
- 3.2. 在“新建项目”对话框中，在左窗格的“已安装的模板”下，单击 Visual C#：
- 3.3. 在中间窗格中，单击“WPF 应用程序”；在“名称”字段中，键入 BellRingers；然后单击“确定”。
- 3.4. Visual Studio 创建项目后，在“文件”菜单上单击“全部保存”。
- 3.5. 在“保存项目”对话框中，在“位置”字段中指定“文档”文件夹下的位置 Microsoft Press\\Visual CSharp Step By Step\\Chapter 22，然后单击“保存”。

新项目已创建，包含一个名为 MainWindow 的空白窗体。

### 检查窗体和 Grid 布局

- 1. 在“设计视图”窗口下方的 XAML 窗格中检查窗体。请注意，窗体的 XAML 定义如下：

```
<Window x:Class="BellRingers.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="350" Width="525">
    <Grid>
    </Grid>
</Window>
```

Class 特性指定实现窗体的类的完全限定名称。在此示例中，该类名为 BellRingers 命名空间中的 MainWindow。WPF 应用程序模板使用应用程序的名称作为窗体的默认命名空间。xmlns 特性指定定义 WPF 使用的架构的 XML 命名空间；你可以纳入 WPF 应用程序的所有控件和其他项目的定义都位于这些命名空间中。（如果你不熟悉 XML 命名空间，可以暂时忽略这些 xmlns 特性。）Title 特性指定显示在窗体标题栏中的文本，Height 和 Width 特性指定窗体的默认高度和宽度。你可以通过在 XAML 窗格中更改这些值或使用“属性”窗口来修改这些值。你还可以



通过编写在窗体运行时执行的 C# 代码，动态更改这些及许多其他属性的值。

- 2. 在“设计视图”窗口中单击 MainWindow 窗体。在“属性”窗口中，找到并单击 Title 属性，键入 Middleshire Bell Ringers Association – Members，然后按 Enter 键更改窗体标题栏中的文本。

请注意，窗体 Title 特性的值会在 XAML 窗格中更改，新标题会显示在“设计视图”窗口中窗体的标题栏上。

> **注意** MainWindow 窗体包含一个子控件，您将在下一步中对其进行检查。如果“属性”窗口显示的是 System.Windows.Controls.Grid 控件的属性，请单击 MainWindow 窗体上的 MainWindow 文本。此操作会选择窗体而不是网格，随后“属性”窗口将显示 System.Windows.Window 控件的属性。

- 3. 在 XAML 窗格中，请注意 Window 元素包含一个名为 Grid 的子元素。

在 WPF 应用程序中，您将按钮、文本框和标签等控件放置在窗体上的面板中。面板管理其包含的控件的布局。WPF 应用程序模板添加的默认面板是 Grid，您可以使用它在设计时精确指定控件的位置。还有其他类型的面板可用，可提供不同的布局样式。例如，StackPanel 会自动将控件垂直排列，每个控件都直接位于其前一个控件的下方。另一个示例是 WrapPanel，它从左到右在一行中排列控件，然后在当前行填满时将内容换行到下一行。布局面板的主要目的是控制用户在运行时调整窗口大小时控件的定位方式；控件会根据面板的类型自动调整大小和重新定位。

> **注意** Grid 面板灵活但复杂。默认情况下，您可以将 Grid 面板视为定义一个单元格，您可以将控件拖入其中并设置其位置。但是，您可以设置 Grid 面板的属性来定义多个行和列（因此得名），并可以将控件拖入这些行和列定义的每个单元格中。在本章中，我们保持简单，仅使用一个单元格。

- 4. 在“设计视图”窗口中，单击 MainWindow 窗体，然后单击“工具箱”选项卡。

- 5. 在工具箱的“常用 WPF 控件”部分中，单击 Button，然后在窗体的右上部分单击。

将一个按钮控件添加到窗体中，该控件显示两个连接器，将其锚定到窗体的顶部和左侧边缘，如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_477_0.png)

虽然您单击了窗体，但 Button 控件会被添加到窗体中包含的 Grid 控件中。网格占据整个窗体，顶部标题栏除外。连接器显示按钮已锚定到网格的顶部和右侧边缘。在运行时，如果您调整窗体大小，按钮会移动以保持这些连接，并使按钮与已连接边缘保持相同距离。您可以通过单击控件的锚点或更改按钮的 HorizontalAlignment 和 VerticalAlignment 属性，将按钮锚定到窗体的不同边缘，如下一步所述。

- 6. 检查 XAML 窗格中的代码。Grid 元素及其内容现在应类似于以下内容（尽管您的 Margin 属性值可能有所不同）：

```
<Grid>
    <Button Content="Button" HorizontalAlignment="Left"
            Margin="10,84,34,0" Name="button1" Width="75" Height="23"
            VerticalAlignment="Top"/>
</Grid>
```

> **注意** 在本章中，XAML 窗格中的行会被拆分并缩进，以便适合打印页面。

当您将控件放置在网格上时，可以将任何或所有锚点连接到网格的相应边缘。如果您移动控件，它将保持连接到相同的边缘，直到您更改控件的对齐属性。

按钮的 HorizontalAlignment 和 VerticalAlignment 属性指示按钮当前连接到的边缘，而 Margin 属性指示到这些边缘的距离。回顾第 1 章“欢迎使用 C#”中提到，Margin 属性包含四个值，分别指定距网格左侧、顶部、右侧和底部边缘的距离。在刚才显示的 XAML 片段中，按钮距网格顶部边缘 84 个单位，距右侧边缘 34 个单位。（每个单位为 1/96 英寸。）Margin 值为 0 表示按钮未连接到相应的边缘。如前一步所述，当您运行应用程序时，WPF 运行时会努力保持这些距离，即使您调整窗体大小也是如此。

- 7. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

- 8. 当窗体出现时，依次单击并拖动每个边缘来调整窗口大小。请注意，当您拖动窗体边缘时，按钮距窗体顶部和左侧边缘的距离保持不变。

- 9. 关闭窗体，然后返回到 Visual Studio 2010。

- 10. 在“设计视图”窗口中，单击按钮控件，然后单击右侧锚点将控件附加到窗体的右侧边缘，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_478_0.png)

在 XAML 窗格中，请注意不再指定 HorizontalAlignment 属性。HorizontalAlignment 和 VerticalAlignment 属性的默认值是一个名为 Stretch 的值，它指示控件已锚定到两个相对的边缘。还请注意，Margin 属性现在为左边距指定了非零值。

> **注意** 您也可以单击已连接到网格边缘的锚点以删除连接。

- 11. 在“调试”菜单上，单击“启动但不调试”以再次生成并运行应用程序。

- 12. 当窗体出现时，尝试将窗体变窄或变宽。请注意，按钮不再向左或向右移动，因为它已锚定到窗体的左侧和右侧边缘。相反，随着边缘移动，按钮会变宽或变窄。

- 13. 关闭窗体，然后返回到 Visual Studio 2010。

- 14. 在“设计视图”窗口中，从工具箱向窗体添加第二个 Button 控件，并将其定位在窗体中间附近。

- 15. 在 XAML 窗格中，将 Margin 属性设置为 0,0,0,0；删除 VerticalAlignment 和 HorizontalAlignment 属性；并设置 Width 和 Height 属性，如下所示：

```
<Button Content="Button" Margin="0,0,0,0" Name="button2" Width="75" Height="23"/>
```

提示 您也可以使用“属性”窗口设置控件的许多属性，例如 Margin。但是，有时直接在 XAML 窗格中键入值更简单，只要您小心输入值即可。

注意 如果您不设置按钮控件的 Width 和 Height 属性，则按钮将填充整个窗体。

- 16. 在“调试”菜单上，单击“启动但不调试”以再次生成并运行应用程序。

- 17. 当窗体出现时，调整窗体大小。请注意，随着窗体缩小或增大，新按钮会重新定位自身，以尝试保持其相对于窗体所有四侧的相对位置（即，它试图保持在窗体中心）。如果您缩小窗体的高度，新按钮控件甚至会移动到第一个按钮控件的上方。

- 18. 关闭窗体，然后返回到 Visual Studio 2010。

只要您方法一致，通过使用布局窗格（例如 Grid），您就可以构建外观正确的窗体，而无需考虑用户的屏幕分辨率，也不必编写复杂代码来确定用户何时调整了窗口大小。此外，使用 WPF，您可以修改应用程序使用的控件的外观和感觉——同样，无需编写大量复杂代码。利用这些功能，您可以构建易于自定义以符合组织所需任何内部样式的应用程序。您将在以下练习中检查其中一些功能。

## 向窗体添加背景图像

- 1. 在“设计视图”窗口中，单击 MainWindow 窗体。

- 2. 在工具箱的“常用 WPF 控件”部分中，单击 Image，然后在窗体上的任意位置单击。您将使用此图像控件在窗体背景上显示图像。





你可以使用许多其他技术在 Grid 的背景中显示图像。本练习中所示的方法可能是最简单的，尽管其他策略可以提供更多灵活性。

- 3. 在 XAML 窗格中，设置图像控件的 Margin 属性，并删除 Name 以外的任何其他属性值，如下所示：

```
<Image Margin="0,0,0,0" Name="image1"/>
```

图像控件会扩展以占据整个网格；两个按钮控件仍然可见。

- 4. 在“解决方案资源管理器”中，右键单击 BellRingers 项目，指向“添加”，然后单击“现有项”。在“添加现有项 – BellRingers”对话框中，移动到你的“文档”文件夹下的 Microsoft Press\Visual CSharp Step By Step\Chapter 22 文件夹。在“文件名”文本框旁边的下拉列表框中，选择“所有文件 (*.*)”。选择文件 bell.gif，然后单击“添加”。

此操作将图像文件 bell.gif 作为资源添加到你的应用程序中。bell.gif 文件包含一个敲响铃铛的草图。

- 5. 在 XAML 窗格中，按此处所示的粗体修改图像控件的定义。Image.Source 属性是包含一个或多个子元素的复合属性的示例。请注意，你必须将图像控件的闭合标签分隔符（/>）替换为普通标签分隔符字符（>），并添加闭合 </Image> 标签来封装 Image.Source 属性：

```
<Image Margin="0,0,0,0" Name="image1" >
    <Image.Source>
        <BitmapImage UriSource="bell.gif" />
    </Image.Source>
</Image>
```

图像控件的用途是显示图像。你可以以多种方式指定图像的源。此处所示的示例从你刚刚作为资源添加到项目的文件 bell.gif 加载图像。

图像现在应该出现在窗体上，如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_480_0.png)

然而，存在一个问题。问题不在于背景，它完全遮挡了两个按钮控件。问题在于，除非你另有指定，否则放置在布局面板上的所有控件都有一个隐含的 z-order，它会将 XAML 描述中位置较靠下的控件呈现在先前添加的控件之上。

> 注意 z-order 术语是指三维空间中 z 轴上项目的相对深度位置（y 轴为垂直，x 轴为水平）。z-order 值较高的项目出现在 z-order 值较低的项目前面。

你可以采用至少两种方法将图像控件移到按钮后面。第一种是移动按钮的 XAML 定义，使它们出现在图像控件之后；第二种是为控件显式指定 ZIndex 属性的值。ZIndex 值较高的控件出现在同一面板上 ZIndex 值较低的控件前面。如果两个控件具有相同的 ZIndex 值，则它们的相对优先级由它们在 XAML 描述中出现的顺序决定，与之前相同。

- 6. 在 XAML 窗格中，按以下代码中所示的粗体设置按钮和图像控件的 ZIndex 属性：

```
<Button Panel.ZIndex="1" Content="Button" Margin="379,84,49,0"
Name="button1" Height="23" VerticalAlignment="Top" />
<Button Panel.ZIndex="1" Content="Button" Height="23" Margin="0,0,0,0"
Name="button2" Width="75" />
<Image Panel.ZIndex="0" Margin="0,0,0,0" Name="image1" >
<Image.Source>
<BitmapImage UriSource="Bell.gif" />
</Image.Source>
</Image>
```

两个按钮现在应该重新出现在图像前面。

使用 WPF，你可以创建样式来修改按钮、文本框和标签等控件在窗体上的呈现方式。你将在下一个练习中探索此功能。

## 创建样式以管理窗体上控件的外观和感觉

- 1. 在 XAML 窗格中，按以下代码中所示的粗体修改窗体上第一个按钮的定义。Button.Resources 属性是复合属性的另一个示例，你必须修改 Button 元素的定义来封装此属性——通过将按钮控件的闭合标签分隔符（/）替换为普通标签分隔符字符（>）并添加闭合 </Button> 标签来实现。请注意，将包含 Button.Resources 等复合子属性值的控件的 XAML 描述拆分为多行是一种良好做法，以使代码更易于阅读和维护：

```
<Button Panel.ZIndex="1" Content="Button" Margin="169,84,34,0"
Name="button1" Height="23" VerticalAlignment="Top">
<Button.Resources>
<Style x:Key="buttonStyle">
<Setter Property="Button.Background" Value="Gray"/>
<Setter Property="Button.Foreground" Value="White"/>
<Setter Property="Button.FontFamily" Value="Comic Sans MS"/>
</Style>
</Button.Resources>
</Button>
```

此示例指定了按钮的背景色和前景色以及按钮上文本使用的字体的值。样式是资源，你将它们添加到控件的 Resources 元素中。你可以使用 Key 为每个样式指定一个唯一名称。

> 注意 编译 WPF 窗口时，Visual Studio 会将包含在窗口中的任何资源添加到与窗口关联的集合中。严格来说，Key 属性不指定样式的名称，而是指定此集合中资源的标识符。如果你想在 C# 代码中操作资源，也可以指定 Name 属性，但控件是通过指定该资源的 Key 值来引用资源的。你添加到窗体上的控件和其他项目应设置其 Name 属性，因为与资源一样，这是你在代码中引用这些项目的方式。

尽管你已将样式定义为按钮定义的一部分，但按钮的外观未发生变化。你使用 Style 属性来指定要应用于控件的样式。

- 2. 修改按钮的定义以引用 buttonStyle 样式，如此处所示的粗体：

```
<Button Style="{DynamicResource buttonStyle}" Panel.ZIndex="1"
Content="Button" Margin="169,84,34,0" Name="button1" Height="23"
VerticalAlignment="Top">
<Button.Resources>
<Style x:Key="buttonStyle">
...
</Style>
</Button.Resources>
</Button>
```

语法 {DynamicResource buttonStyle} 基于命名样式创建一个新样式对象，Style 属性将此样式应用于按钮。窗体上按钮的外观现在应该发生变化。

样式具有作用域。如果你尝试从窗体上的第二个按钮引用 buttonStyle 样式，则它将无效。一种解决方案是创建此样式的副本并将其添加到第二个按钮的 Resources 元素中，然后引用它，如下所示：

```
<Grid>
    <Button Style="{DynamicResource buttonStyle}" Content="Button"
    Panel.ZIndex="1" Margin="169,84,34,0" Name="button1" Height="23"
    VerticalAlignment="Top">
    <Button.Resources>
    <Style x:Key="buttonStyle">
    <Setter Property="Button.Background" Value="Gray"/>
    <Setter Property="Button.Foreground" Value="White"/>
    <Setter Property="Button.FontFamily" Value="Comic Sans MS"/>
    </Style>
    </Button.Resources>
    </Button>
    <Button Style="{DynamicResource buttonStyle}" Content="Button"
    Panel.ZIndex="1" Height="23" Margin="0,0,0,0" Name="button2"
    Width="76">
    <Button.Resources>
    <Style x:Key="buttonStyle">
    <Setter Property="Button.Background" Value="Gray"/>
    <Setter Property="Button.Foreground" Value="White"/>
    <Setter Property="Button.FontFamily" Value="Comic Sans MS"/>
    </Style>
    </Button.Resources>
    </Button>
    ...
```

然而，这种方法可能会变得非常重复，如果你需要更改按钮的样式，它将成为维护噩梦。一种更好的策略是将样式定义为窗口的资源，然后你可以从该窗口中的所有控件引用它。

- 3. 在 XAML 窗格中，在网格上方添加 <Window.Resources> 元素，将 buttonStyle 样式的定义移动到此新元素中，然后从第一个按钮中删除 <Button.Resources> 元素。添加或修改两个按钮的 Style 属性以引用此样式。窗体整个 XAML 描述的更新代码如下，资源定义和对资源的引用以粗体显示：

```
<Window x:Class="BellRingers.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Midlands Bell Ringers Association - Members"
    Height="350" Width="525">
    <Window.Resources>
    <Style x:Key="buttonStyle">
    <Setter Property="Button.Background" Value="Gray"/>
    <Setter Property="Button.Foreground" Value="White"/>
```





```xml
<Setter Property="Button.FontFamily" Value="Comic Sans MS"/>
</Style>
<Window.Resources>
<Grid
Style="{StaticResource buttonStyle}" Panel.ZIndex="1"
Content="Button" Margin="169,84,34,0" Name="button1" Height="23"
VerticalAlignment="Top">
<Button Style="{StaticResource buttonStyle}" Panel.ZIndex="1"
Content="Button" Height="23" Margin="0,0,0,0" Name="button2"
Width="76" />
<Image Panel.ZIndex="0" Margin="0,0,0,0" Name="image1">
<Image.Source>
<BitmapImage UriSource="Bell.gif" />
</Image.Source>
</Image>
</Grid>
</Window>
```

两个按钮现在都在设计视图窗口中使用相同的样式出现。

你刚才输入的代码使用 StaticResource 关键字而非 DynamicResource 关键字来引用按钮样式。静态资源的作用域规则类似于 C#，即要求你在引用资源之前先定义它。在本练习的步骤 1 中，你在定义该样式的 XAML 代码上方引用了 buttonStyle 样式，因此该样式名称实际上不在作用域内。这种超出作用域的引用之所以有效，是因为使用 DynamicResource 会将资源引用的解析时间推迟到运行时，到那时资源应该已经被创建。

一般而言，静态资源比动态资源更高效，因为它们在应用程序生成时即被解析，但动态资源提供了更大的灵活性。例如，如果资源本身在应用程序执行过程中发生更改（你可以编写代码在运行时更改样式），则任何使用 StaticResource 引用该样式的控件都不会更新，但任何使用 DynamicResource 引用该样式的控件都会更新。

> **注意** 静态资源与动态资源的行为存在许多其他差异，并且关于何时可以动态引用资源也有相关限制。有关详细信息，请参阅 Visual Studio 2010 附带的 .NET Framework 文档。

样式定义中仍存在少量重复；每个属性（背景、前景和字体系列）都明确说明它们是按钮属性。你可以通过在 Style 标记中指定 TargetType 属性来消除这种重复。

- 4. 修改样式定义以指定 TargetType 属性，并从每个属性中删除 Button 引用，如下所示：

```xml
<Style x:Key="buttonStyle" TargetType="Button">
    <Setter Property="Background" Value="Gray"/>
    <Setter Property="Foreground" Value="white"/>
    <Setter Property="FontFamily" Value="Comic Sans MS"/>
</Style>
```

你可以向窗体添加任意数量的按钮，并使用 buttonStyle 样式对它们全部进行样式设置。但是其他控件（例如标签和文本框）呢？

- 5. 在设计视图中，单击 MainWindow 窗体，然后单击“工具箱”选项卡。在“常规”部分中，单击 TextBox，然后在窗体下半部分的任意位置单击。

TextBox 控件已添加到窗体。

- 6. 在 XAML 窗格中，更改文本框控件的定义，并指定以下示例中以粗体显示的 Style 属性，尝试应用 buttonStyle 样式：

```xml
<TextBox Style="{StaticResource buttonStyle}" Height="21"
    Margin="114,0,44,58" Name="textBox1" VerticalAlignment="Bottom" />
```

毫不奇怪，尝试将文本框的样式设置为用于按钮的样式会失败。XAML 窗格会在 TextBox 控件中对样式引用的下方显示蓝色下划线。如果将鼠标悬停在此元素上，将出现一个工具提示并显示消息 "Button" TargetType does not match type of element "TextBox"。如果尝试生成应用程序，也会显示相同的错误消息并失败。

- 7. 要修复此错误，请在 XAML 窗格中将样式定义中的 TargetType 更改为 Control，并将 Key 属性更改为 bellRingersStyle（一个更有意义的名称），然后按此处以粗体显示的方式修改按钮和文本框控件中对样式的引用：

```xml
<Window x:Class="BellRingers.MainWindow"
    ...>
    <Window.Resources>
        <Style x:Key="bellRingersStyle" TargetType="Control">
            <Setter Property="Background" Value="Gray"/>
            <Setter Property="Foreground" Value="white"/>
            <Setter Property="FontFamily" Value="Comic Sans MS"/>
        </Style>
    </Window.Resources>
    <Grid>
        <Button Style="{StaticResource bellRingersStyle}" ...>
        ...
        <Button Style="{StaticResource bellRingersStyle}" ... />
        ...
        <TextBox ... Style="{StaticResource bellRingersStyle}" ... />
    </Grid>
</Window>
```

将样式的 TargetType 属性设置为 Control 指定该样式可以应用于任何从 Control 类继承的控件。在 WPF 模型中，包括文本框和按钮在内的多种不同类型的控件都继承自 Control 类。但是，你只能为明确属于 Control 类的属性提供 Setter 元素。（按钮具有一些不属于 Control 类的其他属性；如果指定任何这些仅限按钮的属性，则无法将 TargetType 设置为 Control。）

- 8. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。在文本框中键入一些文本，并验证它是否使用 Comic Sans MS 字体以白色显示。

不幸的是，所选颜色使得在单击文本框并键入文本时，文本插入符稍微难以看清。你将在后续步骤中修复此问题。

- 9. 关闭窗体，然后返回到 Visual Studio 2010。

- 10. 在 XAML 窗格中，编辑 bellRingersStyle 样式并添加以下代码中以粗体显示的 <Style.Triggers> 元素。（如果收到 TriggerCollection 已密封的错误消息，只需重新生成解决方案。）

```xml
<Style x:Key="bellRingersStyle" TargetType="Control">
    <Setter Property="Background" Value="Gray" />
    <Setter Property="Foreground" Value="White" />
    <Setter Property="FontFamily" Value="Comic Sans MS" />
    <Style.Triggers>
        <Trigger Property="IsMouseOver" Value="True" >
            <Setter Property="Background" Value="Blue" />
        </Trigger>
    </Style.Triggers>
</Style>
```

触发器指定在属性值更改时要执行的操作。bellRingersStyle 样式检测 IsMouseOver 属性的更改，以暂时修改鼠标悬停控件的背景颜色。

> **注意** 不要将触发器与事件混淆。触发器响应属性值的暂时性更改。当触发属性的值恢复到其原始值时，触发的操作将被撤销。在先前所示的示例中，当控件的 IsMouseOver 属性不再为 true 时，Background 属性将恢复到其原始值。事件指定在应用程序中发生重大事件（例如用户单击按钮）时要执行的操作；事件执行的操作在事件结束时不会被撤销。

- 11. 在“调试”菜单上，单击“启动但不调试”以再次生成并运行应用程序。这次，当你将鼠标移到文本框上方时，它会变为蓝色，以便你更轻松地看到文本插入符。当你将鼠标移开时，文本框会恢复其原始灰色。请注意，按钮的行为并不完全相同。按钮控件已实现此功能，当你将鼠标悬停在其上方时，它们会变为较浅的蓝色。这种默认行为会替代样式中指定的触发器。

- 12. 关闭窗体，然后返回到 Visual Studio 2010。

> **注意** 将字体全局应用到窗体上所有控件的另一种方法是设置承载控件的窗口的文本属性。这些属性包括 FontFamily、FontSize 和 FontWeight。但是，样式提供了其他设施（例如触发器），并且你不局限于设置与字体相关的属性。如果你为窗口指定文本属性并将样式应用于窗口中的控件，则控件的样式优先于窗口的文本属性。

## WPF 应用程序的运行方式

WPF 应用程序可以包含任意数量的窗体——你可以通过在 Visual Studio 2010 的“项目”菜单上使用“添加窗口”命令向应用程序添加窗体。应用程序如何知道在启动时显示哪个窗体？如果你还记得第 1 章的内容，这就是 App.xaml 文件的用途。如果你打开 BellRingers 项目的 App.xaml 文件，将看到它如下所示：

```xml
<Application x:Class="BellRingers.App"
       xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
       xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
       StartupUri="MainWindow.xaml">
<Application.Resources>
</Application.Resources>
</Application>
```

生成 WPF 应用程序时，编译器将此 XAML 定义转换为 Application 对象。Application 对象控制应用程序的生存期，并负责创建应用程序显示的初始窗体。你可以将 Application 对象视为为应用程序提供 Main 方法。关键属性是 StartupUri，它指定 Application 对象应创建的窗口的 XAML 文件。生成应用程序时，此属性将转换为创建并打开指定 WPF 窗体的代码。如果要显示其他窗体，只需更改 StartupUri 属性的值即可。

重要的是要意识到，StartupUri 属性指的是 XAML 文件的名称，而不是此 XAML 文件中实现窗口的类。如果将类从默认名称（MainWindow）重命名，文件名不会更改。（它仍然是 MainWindow.xaml。）同样，如果更改文件名，此文件中定义的窗口类名称也不会更改。如果窗口类和 XAML 文件的名称不同，可能会产生混淆，因此如果确实想要重命名内容，请保持一致，同时更改文件名和窗口类名称。





## 向窗体添加控件

到目前为止，您已创建窗体、设置一些属性、添加几个控件并定义样式。要使窗体有用，您需要添加更多控件并编写自己的代码来实现一些有意义的功能。

WPF 库包含多种多样的控件。有些控件的用途显而易见——例如 TextBox、ListBox、CheckBox 和 ComboBox——而其他更强大的控件可能不太熟悉。

### 使用 WPF 控件

在下一个练习中，您将向窗体添加控件，用户可使用这些控件输入关于敲钟者协会成员的详细信息。您将使用各种控件，每种控件都适合特定类型的数据输入。

您将使用 TextBox 控件来输入成员的名和姓。每个成员属于一个“钟楼”（悬挂钟楼的地方）。Middleshire 地区有几个钟楼，但列表是静态的——新钟楼建得不多，希望旧钟楼也不会经常倒塌。处理此类数据的理想控件是 ComboBox。窗体还记录成员是否为钟楼“队长”（负责钟楼并指挥其他敲钟者的人）。CheckBox 是此用途的最佳控件类型；它可以是选中（True）或未选中（False）。

> 提示 如果 IsThreeState 属性设置为 True，CheckBox 控件实际上可以有三种状态。这三种状态为 true、false 和 null。如果您显示的是从关系数据库中检索的信息，这些状态非常有用。数据库表中的某些列允许 null 值，表示所持值未定义或未知。

该应用程序还会收集关于成员加入协会的时间以及他们拥有多少敲钟经验的统计信息（最多 1 年、1 到 4 年、5 到 9 年、10 年或更长时间）。您可以使用一组选项（即单选按钮）来指示成员的经验——单选按钮提供一组互斥的值。WPF 提供 DateTimePicker 控件用于选择和显示日期，该控件非常适合指示成员加入协会的日期。

最后，该应用程序记录成员能敲的曲调——令人困惑的是，敲钟者行将这些曲调称为“方法”。虽然敲钟者一次只敲一口钟，但在钟楼队长的指挥下，一组敲钟者可以按不同顺序敲响钟声并演奏简单的音乐。有多种敲钟方法，它们的名称听起来相当古雅，例如 Plain Bob、Reverse Canterbury、Grandsire、Stedman、Kent Treble Bob 和 Old Oxford Delight。新方法以惊人的频率被编写，因此方法列表会随时间而变化。在实际应用程序中，您会将此列表存储在数据库中。在本应用程序中，您将使用一小部分希望硬编码到窗体中的方法。（您将在第五部分“管理数据”中了解如何访问和检索数据库中的数据。）显示此信息并指示成员是否能敲某种方法的一个好控件是包含 CheckBox 控件列表的 ListBox。

当用户输入完成员详细信息后，Add 按钮将验证并存储数据。用户可以单击 Clear 以重置窗体上的控件并取消任何已输入的数据。

### 向窗体添加控件

- 1. 确保 MainWindow.xaml 在设计视图窗口中显示。从窗体中删除两个按钮控件和文本框控件。

> 提示 要从窗体中删除控件，请单击该控件，然后按 Delete 键。

- 2. 在 XAML 窗格中，将窗体的 Height 属性更改为 470，Width 属性更改为 600，如下面加粗所示：

```
<window x:Class="BellRingers.MainWindow"
    ...
    Title="..." Height="470" Width="600">
    ...
</window>
```

- 3. 在设计视图窗口中，单击 MainWindow 窗体。从工具箱中，将 Label 控件拖动到窗体上，并将其放置在左上角附近。无需担心精确定位和调整标签大小，因为您稍后将为多个控件执行此任务。

- 4. 在 XAML 窗格中，将标签的文本更改为 First Name，如下面加粗所示：

```
<Label Content="First Name" ... />
```

> 提示 您也可以通过在“属性”窗口中设置 Content 属性来更改标签和许多其他控件显示的文本。

- 5. 在设计视图窗口中，单击 MainWindow 窗体。从工具箱中，将 TextBox 控件拖动到窗体上，并将其放置在标签的右侧。

> 提示 您可以使用设计视图窗口显示的辅助线来帮助对齐控件。（将控件放置到窗体上后，将显示辅助线。）

- 6. 在 XAML 窗格中，将文本框的 Name 属性更改为 firstName，如下面加粗所示：

```
<TextBox ... Name="firstName" .../>
```

- 7. 向窗体添加第二个 Label 控件。将其放置在 firstName 文本框的右侧。在 XAML 窗格中，修改 Content 属性以将标签的文本更改为 Last Name。

- 8. 向窗体添加另一个 TextBox 控件，并将其定位在 Last Name 标签的右侧。在 XAML 窗格中，将此文本框的 Name 属性更改为 lastName。

- 9. 向窗体添加第三个 Label 控件，并将其直接放置在 First Name 标签下方。在 XAML 窗格中，将标签的文本更改为 Tower。

- 10. 向窗体添加 ComboBox 控件。将其放置在 firstName 文本框下方且 Tower 标签右侧。在 XAML 窗格中，将此组合框的 Name 属性更改为 towerNames。

- 11. 向窗体添加 CheckBox 控件。将其放置在 lastName 文本框下方且 towerNames 组合框右侧。在 XAML 窗格中，将复选框的 Name 属性更改为 isCaptain，并将此复选框显示的文本更改为 Captain。

- 12. 向窗体添加第四个 Label 控件，并将其放置在 Tower 标签下方。在 XAML 窗格中，将此标签的文本更改为 Member Since。

- 13. 在工具箱中，展开 Controls 部分。向窗体添加 DatePicker 控件，并将其放置在 towerNames 组合框下方。将此控件的 Name 属性更改为 memberSince。

- 14. 从工具箱的 Controls 部分向窗体添加 GroupBox 控件，并将其放置在 Member Since 标签下方。在 XAML 窗格中，将组框的 Name 属性更改为 yearsExperience，并将 Header 属性更改为 Experience。Header 属性会更改窗体上组框显示的标签。将 Height 属性设置为 200。

- 15. 向窗体添加 StackPanel 控件。在 XAML 窗格中，将此控件的 Margin 属性设置为 "0,0,0,0"。除 Name 属性外，删除所有其他属性的值。StackPanel 控件的代码应如下所示：

```
<StackPanel Margin="0,0,0,0" Name="stackPanel1" />
```

- 16. 在 XAML 窗格中，更改 yearsExperience GroupBox 控件的定义并删除 <Grid></Grid> 元素。将 StackPanel 控件的定义移动到 GroupBox 控件的 XAML 代码中，如下所示：

```
<GroupBox Header="Experience" ... Name="yearsExperience" ... >
  <StackPanel Name="stackPanel1" Margin="0,0,0,0" Name="stackPanel1" />
</GroupBox>
```

- 17. 向窗体添加 RadioButton 控件，并将其放置在 StackPanel 控件内部的顶部。向 StackPanel 控件添加三个更多 RadioButton 控件。它们应自动垂直排列。

- 18. 在 XAML 窗格中，更改每个单选按钮的 Name 属性及其在 Content 属性中显示的文本，如下面加粗所示：

```
<GroupBox ...>
  <StackPanel ...>
    <RadioButton ... Content="Up to 1 year" ... Name="novice" ... />
    <RadioButton ... Content="1 to 4 years" ... Name="intermediate" ... />
    <RadioButton ... Content="5 to 9 years" ... Name="experienced" ... />
    <RadioButton ... Content="10 or more years" ... Name="accomplished" ... />
  </StackPanel>
</GroupBox>
```

- 19. 向窗体添加 ListBox 控件，并将其放置在 GroupBox 控件的右侧。在 XAML 窗格中，将列表框的 Name 属性更改为 methods。

- 20. 向窗体添加 Button 控件，并将其放置在窗体底部左下方、GroupBox 控件下方附近。在 XAML 窗格中，将此按钮的 Name 属性更改为 add，并将 Content 属性显示的文本更改为 Add。

- 21. 向窗体添加另一个 Button 控件，并将其放置在底部 Add 按钮的右侧附近。在 XAML 窗格中，将此按钮的 Name 属性更改为 clear，并将 Content 属性显示的文本更改为 Clear。

您现在已将所有所需控件添加到窗体。下一步是整理布局。下表列出了应分配给每个控件的布局属性和值。在设计视图窗口中，依次单击每个控件，然后使用“属性”窗口进行这些更改。控件的边距和对齐方式旨在使用户调整窗体大小时保持控件位置不变。另请注意，为单选按钮指定的边距值是相对于包含它们的 StackPanel 控件中每个前一项的；第一个单选按钮距 StackPanel 控件顶部 10 个单位，其余单选按钮之间垂直方向间隔 20 个单位。





| 控件 | 属性 | 值 |
| --- | --- | --- |
| label1 | Height | 28 |
| | Margin | 29, 25, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 75 |
| firstName | Height | 23 |
| | Margin | 121, 25, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 175 |
| label2 | Height | 28 |
| | Margin | 305, 25, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 75 |
| lastName | Height | 23 |
| | Margin | 380, 25, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 175 |
| label3 | Height | 28 |
| | Margin | 29, 72, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 75 |
| towerNames | Height | 23 |
| | Margin | 121, 72, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 275 |
| isCaptain | Height | 23 |
| | Margin | 420, 72, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| label4 | Width | 75 |
| label4 | Height | 28 |
| label4 | Margin | 29, 134, 0, 0 |
| label4 | VerticalAlignment | Top |
| label4 | HorizontalAlignment | Left |
| memberSince | Width | 90 |
| memberSince | Height | 23 |
| memberSince | Margin | 121, 134, 0, 0 |
| memberSince | VerticalAlignment | Top |
| memberSince | HorizontalAlignment | Left |
| yearsExperience | Width | 275 |
| yearsExperience | Height | 200 |
| yearsExperience | Margin | 29, 174, 0, 0 |
| yearsExperience | VerticalAlignment | Top |
| yearsExperience | HorizontalAlignment | Left |
| stackPanel1 | Width | 258 |
| stackPanel1 | Margin | 0, 0, 0, 0 |
| novice | Height | 16 |
| novice | Margin | 0, 10, 0, 0 |
| novice | Width | 120 |
| intermediate | Height | 16 |
| intermediate | Margin | 0, 20, 0, 0 |
| intermediate | Width | 120 |
| experienced | Height | 16 |
| experienced | Margin | 0, 20, 0, 0 |
| experienced | Width | 120 |
| accomplished | Height | 16 |
| accomplished | Margin | 0, 20, 0, 0 |
| accomplished | Width | 120 |
| methods | Height | 200 |
| methods | Margin | 310, 174, 0, 0 |
| methods | VerticalAlignment | Top |
| methods | HorizontalAlignment | Left |
| methods | Width | 245 |
| add | Height | 23 |
| | Margin | 188, 388, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 75 |
| clear | Height | 23 |
| | Margin | 313, 388, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 75 |

作为收尾工作，您接下来将为控件应用样式。您可以对按钮和文本框等控件使用 bellRingersStyle 样式，但标签、组合框、组框和单选按钮可能不应显示在灰色背景上。

## 为控件应用样式并测试窗体

- 1. 在 XAML 窗格中，将以下代码中以粗体显示的 bellRingersFontStyle 样式添加到 <Window.Resources> 元素。保留现有的 bellRingersStyle 样式。请注意，此新样式仅更改字体。

```
<Window.Resources>
<Style x:Key="bellRingersFontStyle" TargetType="Control">
    <Setter Property="FontFamily" Value="Comic Sans MS"/>
</Style>
<Style x:Key="bellRingersStyle" TargetType="Control">
</Style>
</Window.Resources>
```

- 2. 在窗体上，单击显示文本 "First Name" 的 label1 标签控件。在“属性”窗口中，找到此控件的 Style 属性。单击该属性值显示的 Resource... 标签。窗体中可用作资源的样式列表将如下图所示出现。

![](img/463ad6792591f4a313df4fe3bda5f9d3_495_0.png)

- 3. 验证列表框右下角的下拉列表已设置为 Static，然后双击 bellRingersFontStyle。

- 4. 在 XAML 窗格中，验证 bellRingersFontStyle 样式已应用到 label1 控件，如下面以粗体显示：

```
<Label Content="First Name" ... Style="{StaticResource bellRingersFontStyle}"/>
```

- 5. 将相同的样式应用到以下控件。您可以使用属性资源编辑器，也可以通过编辑 XAML 定义手动将样式添加到每个控件：
  - label2
  - label3
  - isCaptain
  - towerNames
  - label4
  - yearsExperience
  - methods

> 注意 将样式应用到 yearsExperience 组框和 methods 列表框后，这些控件中显示的项目将自动使用该样式。

- 6. 将 bellRingersStyle 样式应用到以下控件：
  - firstName
  - lastName
  - add
  - clear

- 7. 在“调试”菜单上，单击“启动但不调试”。窗体运行后，应如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_496_0.png)

请注意，methods 列表框当前为空。您将在后续练习中添加代码对其进行填充。

- 8. 单击 Tower 组合框中的下拉箭头。塔列表当前为空。同样，您将在后续练习中编写代码来填充此组合框。

- 9. 关闭窗体，然后返回到 Visual Studio 2010。

## 动态更改属性

您一直在使用“设计视图”窗口、“属性”窗口和 XAML 窗格来静态设置属性。窗体运行时，将每个控件的值重置为初始默认值会很有用。为此，您需要编写一些代码（终于要写代码了）。在以下练习中，您将创建一个名为 Reset 的私有方法。稍后，您将在窗体首次启动时以及用户单击 Clear 按钮时调用 Reset 方法。

> 创建 Reset 方法

- 1. 在“设计视图”窗口中，右键单击窗体，然后单击“查看代码”。代码和文本编辑器窗口将打开并显示 MainWindow.xaml.cs 文件，以便您可以向窗体添加 C# 代码。

- 2. 将以下以粗体显示的 Reset 方法添加到 MainWindow 类：

```
public partial class MainWindow : Window
{
    ...
    public void Reset()
    {
        firstName.Text = String.Empty;
        lastName.Text = String.Empty;
    }
}
```

此方法中的这两条语句通过向 firstName 和 lastName 文本框的 Text 属性分配空字符串，确保它们为空。

您还需要初始化窗体上其余控件的属性，并填充 towerNames 组合框和 methods 列表框。

如果您记得，towerName 组合框将包含 Midlands 地区所有钟楼的列表。此信息通常存储在数据库中，您将编写代码来检索塔列表并填充 ComboBox。对于此示例，应用程序将使用硬编码集合。ComboBox 具有一个名为 Items 的属性，其中包含要显示的数据列表。

- 3. 将以下名为 towers 的字符串数组（以粗体显示）添加到 MainWindow 类中，其中包含硬编码的塔名称列表：

```
public partial class MainWindow : Window
{
    private string[] towers = { "Great Shevington", "Little Mudford",
        "Upper Guntrée", "Dowley Hatch" };
    ...
}
```

- 4. 将以下以粗体显示的语句添加到 Reset 方法的末尾。此代码清除 towerNames 组合框（这一点很重要，否则列表中可能会出现许多重复值），并添加 towers 数组中找到的塔。组合框包含一个名为 Items 的属性，其中包含要显示的项集合。foreach 循环后面的语句会使第一个塔显示为默认值：

```
public void Reset()
{
    ...
    towerNames.Items.Clear();
    foreach (string towerName in towers)
    {
        towerNames.Items.Add(towerName);
    }
    towerNames.Text = towerNames.Items[0] as string;
}
```

注意 您也可以在设计时在组合框的 XAML 描述中指定硬编码值，如下所示：

```
<ComboBox Text="OwnerNames">
<ComboBox.Items>
<ComboBoxItem>
Great Shevington
</ComboBoxItem>
<ComboBoxItem>
Little Mudford
</ComboBoxItem>
<ComboBoxItem>
Upper Gumtree
</ComboBoxItem>
<ComboBoxItem>
Downley Hatch
</ComboBoxItem>
</ComboBox.Items>
</ComboBox>
```

- 5. 您必须使用一组敲钟方法填充 methods 列表框。与组合框一样，列表框具有一个名为 Items 的属性，其中包含要显示的值集合。同样，与 ComboBox 一样，它可以从数据库填充。但是，与之前一样，您可能需要为此示例提供一些硬编码值。将以下以粗体显示的字符串数组（其中包含方法列表）添加到 MainWindow 类中：

```
public partial class MainWindow : Window
{
    ...
    private string[] ringingMethods = { "Plain Bob", "Reverse Canterbury",
    "Grandsire", "Stedman", "Kent Treble Bob", "Old Oxford Delight",
    "Winchendon Place", "Norwich Surprise", "Crayford Little Court" };
    ...
}
```

- 6. 为了使用户能够指定成员可以敲响的方法，methods 列表框应显示复选框列表，而不是普通文本字符串。借助 WPF 模型的灵活性，您可以为列表框和组合框等控件指定不同类型的内容。将以下以粗体显示的代码添加到 Reset 方法，以使用 ringingMethods 数组中的方法填充 methods 列表框。请注意，这次每个项都是一个复选框。您可以通过设置其 Content 属性来指定复选框显示的文本，并可以通过设置 Margin 属性来指定列表中项之间的间距；此代码在每个项后插入 10 个单位的间距：

```
public void Reset()
{
    ...
    methods.Items.Clear();
```



```csharp
CheckBox method = null;
foreach (string methodName in ringingMethods)
{
    method = new CheckBox();
    method.Margin = new Thickness(0, 0, 0, 10);
    method.Content = methodName;
    methods.Items.Add(method);
}
}
```

> **注意** 大多数 WPF 控件都有一个 Content 属性，你可以使用它来设置和读取该控件显示的值。这个属性实际上是一个对象，因此你可以将其设置为几乎任何类型，只要显示它是有意义的即可！

- isCaptain 复选框应默认为 false。为此，你需要设置 IsChecked 属性。将以下以粗体显示的语句添加到 Reset 方法中：

```csharp
public void Reset()
{
    ...
    isCaptain.IsChecked = false;
}
```

- 窗体包含四个单选按钮，用于指示成员的敲钟经验年数。单选按钮与 CheckBox 类似，因为它可以包含 true 或 false 值。但是，当将单选按钮放在 GroupBox 中时，其功能会更加强大。在这种情况下，单选按钮形成一个互斥集合——在一个组中，最多只能选择一个单选按钮（设置为 true），所有其他按钮都会自动清除（设置为 false）。默认情况下，没有按钮会被选中。你应该通过设置 novice 单选按钮的 IsChecked 属性来纠正这一点。将以下以粗体显示的语句添加到 Reset 方法中：

```csharp
public void Reset()
{
    ...
    novice.IsChecked = true;
}
```

- 你应该确保 memberSince DatePicker 控件默认为当前日期。你可以通过设置控件的 Text 属性来实现这一点。你可以从 DateTime 类的静态 Today 方法获取当前日期。将以下以粗体显示的代码添加到 Reset 方法中，以初始化 DatePicker 控件：

```csharp
public void Reset()
{
    ...
    memberSince.Text = DateTime.Today.ToString();
}
```

- 最后，你需要安排在首次显示窗体时调用 Reset 方法。一个好的位置是在 MainWindow 构造函数中。在调用 InitializeComponent 方法的语句之后插入对 Reset 方法的调用，如下面以粗体显示的内容所示：

```csharp
public MainWindow()
{
    InitializeComponent();
    this.Reset();
}
```

- 在“调试”菜单上，单击“启动但不调试”以验证项目生成和运行。

- 打开窗体后，单击 Tower 组合框。你将看到钟楼列表，并可以从中选择一个。

- 单击 Member Since 日期/时间选择器右侧的图标。你将看到一个日期日历。默认值将是当前日期。你可以单击一个日期，并使用箭头选择月份。你也可以单击月份名称以列表形式显示月份，也可以单击年份以显示年份列表。

- 单击 Experience 组框中的每个单选按钮。请注意，一次不能选择多个单选按钮。

- 在 Methods 列表框中，单击一些方法以选择相应的复选框。如果你第二次单击某个方法，它将清除相应的复选框，这与你预期的一样。

- 单击 Add 和 Clear 按钮。目前，这些按钮没有任何功能。你将在本章的最后一组练习中添加此功能。

- 关闭窗体，并返回到 Visual Studio 2010。

## 在 WPF 窗体中处理事件

如果你熟悉 Microsoft Visual Basic、Microsoft Foundation Classes (MFC) 或任何其他可用于为 Windows 构建 GUI 应用程序的工具，那么你应该知道 Windows 使用事件驱动模型来确定何时执行代码。在第 17 章“中断程序流和处理事件”中，你学习了如何发布自己的事件并订阅它们。WPF 窗体和控件具有自己的预定义事件，你可以订阅这些事件，这些事件应该足以处理大多数用户界面的要求。

## 在 Windows 窗体中处理事件

开发人员的任务是捕获与应用程序相关的事件，并编写响应这些事件的代码。一个熟悉的示例是 Button 控件，当用户用鼠标单击它或在按钮获得焦点时按 Enter 键时，它会引发“有人单击了我”事件。如果你希望按钮执行某些操作，则需要编写响应此事件的代码。你将在下一个练习中执行此操作。

### 处理 Clear 和 Add 按钮的 Click 事件

- 在设计视图窗口中显示 MainWindow.xaml 文件。双击窗体上的 Clear 按钮。

> **注意** 当你修改 WPF 窗体的代码隐藏文件并生成应用程序时，下次在设计视图窗口中显示窗体时，窗口顶部可能会显示以下消息：“某个程序集或相关文档已更新，需要重新加载设计器。单击此处以重新加载。”如果发生这种情况，请单击该消息并允许重新加载窗体。

代码和文本编辑器窗口将出现并创建一个名为 clear_Click 的方法。这是一个事件方法，当用户单击 Clear 按钮时将调用它。请注意，该事件方法采用两个参数：sender 参数（一个对象）和附加参数参数（一个 RoutedEventArgs 对象）。WPF 运行时将使用有关事件源的信息以及处理事件时可能有用的任何其他信息填充这些参数。在本练习中，你不会使用这些参数。

WPF 控件可以引发各种事件。当你在设计视图窗口中双击控件或窗体时，Visual Studio 会为控件的默认事件生成事件方法存根；对于按钮，默认事件是 Click 事件。（如果你双击文本框控件，Visual Studio 会为处理 TextChanged 事件生成事件方法存根。）

- 当用户单击 Clear 按钮时，你希望将窗体重置为默认值。在 clear_Click 方法的主体中，调用 Reset 方法，如下面以粗体显示的内容所示：

```csharp
private void clear_Click(object sender, RoutedEventArgs e)
{
    this.Reset();
}
```

当用户填写完成员的所有数据并想要存储信息时，将单击 Add 按钮。Add 按钮的 Click 事件应验证输入的信息，以确保其合理（例如，你是否应该允许钟楼队长拥有不到一年的经验？如果没问题，则安排将数据发送到数据库或其他持久化存储。你将在后面的章节中了解更多有关验证和存储数据的内容。目前，Add 按钮 Click 事件的代码将仅显示一个消息框，回显输入的数据。

- 返回显示 MainWindow.xaml 窗体的设计视图窗口。在 XAML 窗格中，找到定义 Add 按钮的元素，并开始输入以下以粗体显示的代码：

```xaml
<Button Content="Add" ... Click= />
```

请注意，当你键入 = 字符时，将出现一个快捷菜单，显示两个项目：<新建事件处理程序> 和 clear_Click。如果两个按钮执行相同的操作，则可以在它们之间共享同一个事件处理程序方法，例如 clear_Click。如果你想生成完全新的事件处理程序方法，则可以改为选择 <新建事件处理程序> 命令。

- 在快捷菜单上，双击 <新建事件处理程序> 命令。

文本 add_Click 将出现在按钮的 XAML 代码中。

> **注意** 你不仅限于处理按钮的 Click 事件。当你编辑控件的 XAML 代码时，IntelliSense 列表会显示控件的属性和事件。若要处理 Click 事件以外的事件，只需键入事件名称，然后选择或键入要用于处理该事件的方法名称。有关每个控件支持的事件的完整列表，请参阅 Visual Studio 2010 文档。

- 切换到显示 MainWindow.xaml.cs 文件的代码和文本编辑器窗口。请注意，add_Click 方法已添加到 MainWindow 类中。

> **提示** 你不必使用 Visual Studio 2010 为事件处理程序方法生成的默认名称。与其在快捷菜单上单击 <新建事件处理程序> 命令，不如直接键入方法名称。但是，你必须随后手动将该方法添加到窗口类中。该方法必须具有正确的签名；它应返回 void 并采用两个参数——一个 object 参数和一个 RoutedEventArgs 参数。

> **重要** 如果你后来决定从 MainWindow.xaml.cs 文件中删除 add_Click 之类的事件方法，则还必须编辑相应控件的 XAML 定义并删除对该事件的 Click="add_Click" 引用；否则，你的应用程序将无法编译。





- 6. 将以下以粗体显示的代码添加到 add_Click 方法中：

```
private void add_Click(object sender, RoutedEventArgs e)
{
    string nameAndTower = String.Format(
        "Member name: {0} {1} from the tower at {2} rings the following methods:",
        FirstName.Text, LastName.Text, towerNames.Text);
    StringBuilder details = new StringBuilder();
    details.AppendLine(nameAndTower);
    foreach (CheckBox cb in methods.Items)
    {
        if (cb.IsChecked.Value)
            details.AppendLine(cb.Content.ToString());
    }
    MessageBox.Show(details.ToString(), "Member Information");
}
```

这段代码创建一个名为 nameAndTower 的字符串变量，并用成员的姓名及其所属钟楼填充它。

注意代码如何访问文本框和组合框控件的 Text 属性以读取这些控件的当前值。此外，代码使用静态 String.Format 方法来格式化结果。String.Format 方法的操作方式与 Console.WriteLine 方法类似，只不过它将格式化后的字符串作为结果返回，而不是在屏幕上显示它。

代码随后创建一个名为 details 的 StringBuilder 对象。该方法使用此 StringBuilder 对象构建要显示的信息的字符串表示形式。nameAndTower 字符串中的文本用于最初填充 details 对象。代码随后遍历 methods 列表框中的 Items 集合。如您所记得，此列表框包含复选框控件。依次检查每个复选框，如果用户已选中它，则将复选框的 Content 属性中的文本追加到 details StringBuilder 对象中。这里有一个小特别之处。请记住，CheckBox 可以设置为 true、false 或 null。IsChecked 属性实际上返回可空的 bool? 值。您通过 Value 属性访问 IsChecked 属性的布尔值。

最后，MessageBox 类提供用于在屏幕上显示对话框的静态方法。此处使用的 Show 方法将 details 字符串的内容显示在消息框正文中，并将文本“Member Information”放在标题栏中。Show 是一个重载方法，还有其他变体可用于指定要在消息框中显示的图标和按钮。

注意 您可以使用普通字符串连接而不是 StringBuilder 对象，但 StringBuilder 类高效得多，是执行此代码所需任务的推荐方法。在 .NET Framework 和 C# 中，string 数据类型是不可变的；当您修改字符串中的值时，运行时实际上会创建一个包含修改后值的新字符串，然后丢弃旧字符串。反复修改字符串会导致代码变得低效，因为每次更改都必须在内存中创建一个新字符串。（旧字符串最终将被垃圾回收。）System.Text 命名空间中的 StringBuilder 类旨在避免这种低效。您可以使用 Append、Insert 和 Remove 方法向 StringBuilder 对象添加和删除字符，而无需每次都创建新对象。

- 7. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。

- 8. 为成员的名和姓输入一些示例数据，选择一个钟楼，并选择几种方法。单击“添加”按钮，并验证“成员信息”消息框是否出现，显示新成员的详细信息以及他可以敲响的方法。在“成员信息”消息框中，单击“确定”。

- 9. 单击“清除”按钮，并验证窗体上的控件是否重置为正确的默认值。

- 10. 关闭窗体，并返回到 Visual Studio 2010。

在本章的最后一个练习中，您将添加一个事件处理程序来处理窗口的 Closing 事件，以便用户可以确认他们确实想要退出应用程序。当用户尝试关闭窗体但窗体尚未实际关闭时，会引发 Closing 事件。您可以使用此事件提示用户保存任何未保存的数据，甚至询问用户是否真的想要关闭窗体——如果不是，您可以在事件处理程序中取消该事件并防止窗体关闭。

## 处理窗体的 Closing 事件

- 1. 在“设计视图”窗口的 XAML 窗格中，开始将以下以粗体显示的代码输入到 MainWindow 窗口的 XAML 描述中：

```
<Window x:Class="BellRingers.MainWindow"
    Title="..." ... Closing>
```

- 2. 在键入 = 字符后出现快捷菜单时，双击 <新建事件处理程序> 命令。

Visual Studio 生成一个名为 Window_Closing 的事件方法，并将其与窗体的 Closing 事件关联，如下所示：

```
<Window x:Class="BellRingers.MainWindow"
    ...
    Title="..." ... Closing="Window_Closing">
```

- 3. 切换到显示 MainWindow.xaml.cs 文件的“代码和文本编辑器”窗口。

MainWindow 类中已添加 Window_Closing 事件方法的存根：

```
private void Window_Closing(object sender, System.ComponentModel.CancelEventArgs e)
{
}
```

请注意，此方法的第二个参数的类型为 CancelEventArgs。CancelEventArgs 类具有一个名为 Cancel 的布尔属性。如果在事件处理程序中将 Cancel 设置为 true，则窗体不会关闭。如果将 Cancel 设置为 false（默认值），则在事件处理程序完成后窗体将关闭。

- 4. 将以下以粗体显示的语句添加到 Window_Closing 方法中：

```
private void Window_Closing(object sender, System.ComponentModel.CancelEventArgs e)
{
    MessageBoxResult key = MessageBox.Show(
        "Are you sure you want to quit?",
        "Confirm",
        MessageBoxButton.YesNo,
        MessageBoxImage.Question,
        MessageBoxResult.No);
    e.Cancel = (key == MessageBoxResult.No);
}
```

这些语句显示一个消息框，询问用户是否确认退出应用程序。消息框将包含“是”和“否”按钮以及一个问号图标。最后一个参数 MessageBoxResult.No 指示如果用户只是按 Enter 键时的默认按钮——假设用户不想退出应用程序比冒意外丢失用户刚刚输入的详细信息的风险更安全。当用户单击任一按钮时，消息框将关闭，单击的按钮将作为方法的值返回（作为 MessageBoxResult——一个标识单击了哪个按钮的枚举）。如果用户单击“否”，第二条语句将把 CancelEventArgs 参数 (e) 的 Cancel 属性设置为 true，从而防止窗体关闭。

- 5. 在“调试”菜单上，单击“不启动调试”以运行应用程序。

- 6. 尝试关闭窗体。在出现的消息框中，单击“否”。

窗体应继续运行。

- 7. 再次尝试关闭窗体。这次，在消息框中，单击“是”。

窗体关闭，应用程序结束。

在本章中，您了解了如何使用 WPF 的基本功能来构建功能性用户界面。WPF 包含比这里所能介绍的更多功能，尤其是关于其处理二维和三维图形及动画的一些非常酷的功能。如果您想了解更多有关 WPF 的信息，可以参考 Charles Petzold 编写的《应用程序 = 代码 + 标记：Microsoft Windows Presentation Foundation 指南》（Applications = Code + Markup: A Guide to the Microsoft Windows Presentation Foundation，Microsoft Press, 2006）等书籍。

- 如果您想继续学习下一章

保持 Visual Studio 2010 运行，并转到第 23 章。

- 如果您想现在退出 Visual Studio 2010

在“文件”菜单上，单击“退出”。如果看到保存对话框，请单击“是”并保存项目。

## 第 22 章快速参考

| 要执行的操作 | 操作方法 |
| :--- | :--- |
| 创建 WPF 应用程序 | 使用 WPF 应用程序模板。 |
| 向窗体添加控件 | 从“工具箱”将控件拖动到窗体上。 |
| 更改窗体或控件的属性 | 在“设计视图”窗口中单击窗体或控件。然后执行以下操作之一：<br> - 在“属性”窗口中，选择要更改的属性并输入新值。<br> - 在 XAML 窗格中，在 `<Window>` 元素或定义控件的元素中指定属性和值。 |
| 查看窗体背后的代码 | 执行以下操作之一：<br> - 在“视图”菜单上，单击“代码”。<br> - 在“设计视图”窗口中右键单击，然后单击“查看代码”。<br> - 在“解决方案资源管理器”中，展开与窗体的 .xaml 文件对应的文件夹，然后双击出现的 .xaml.cs 文件。 |
| 定义一组互斥的单选按钮。 | 向窗体添加一个面板控件，例如 `StackPanel`。将单选按钮添加到面板中。同一面板中的所有单选按钮都是互斥的。 |
| 使用 C# 代码填充组合框或列表框 | 使用 `Items` 属性的 `Add` 方法。例如：<br> `towerNames.Items.Add("Upper Guttre");`<br> 根据您是否希望保留列表的现有内容，可能需要先清除 `Items` 属性。例如：<br> `towerNames.Items.Clear();` |
| 初始化复选框或单选按钮控件 | 将 `IsChecked` 属性设置为 `true` 或 `false`。例如：<br> `novice.IsChecked = true;` |
| 处理控件或窗体的事件 | 在 XAML 窗格中添加代码以指定事件，然后从出现的快捷菜单中选择现有方法（具有适当签名）或单击 `<添加新事件>` 命令，然后在创建的事件方法中编写处理事件的代码。 |





## 第 23 章
### 收集用户输入

完成本章后，你将能够：

- 使用 Menu 和 MenuItem 类为 Microsoft Windows Presentation Foundation (WPF) 应用程序创建菜单。
- 当用户单击菜单命令时，响应菜单事件执行处理。
- 使用 ContextMenu 类创建上下文相关的弹出菜单。
- 通过代码操作菜单，并创建动态菜单。
- 在应用程序中使用 Windows 通用对话框提示用户输入文件名。
- 构建可利用多线程提高响应能力的 WPF 应用程序。

在第 23 章“Windows Presentation Foundation 简介”中，你了解了如何创建由一系列控件和事件组成的简单 WPF 应用程序。许多专业的基于 Microsoft Windows 的应用程序也提供包含命令和选项的菜单，使用户能够执行与应用程序相关的各种任务。在本章中，你将学习如何使用 Menu 控件创建菜单并将其添加到窗体。你将了解当用户单击菜单上的命令时如何响应。你将学习如何创建内容随当前上下文而变化的弹出菜单。最后，你将了解作为 WPF 库一部分提供的通用对话框类。使用这些对话框类，你可以以快速、简便且熟悉的方式提示用户输入常用项目，例如文件和打印机。

## 菜单指南和样式

如果你查看大多数基于 Windows 的应用程序，你会注意到菜单栏上的某些项目往往反复出现在同一位置，并且这些项目的内容通常是可预测的。例如，“文件”菜单通常是菜单条上的第一个项目，在这个菜单上你通常会找到创建新文档、打开现有文档、保存文档、打印文档以及退出应用程序的命令。

> **注意** *文档* 一词是指应用程序操作的数据。在 Microsoft Office Excel 中，它是工作表；在你在第 22 章中创建的 Bellringers 应用程序中，它可能是新成员的详细信息。

这些命令出现的顺序在不同应用程序中通常是相同的；例如，“退出”命令始终是“文件”菜单上的最后一个命令。“文件”菜单上可能还有其他特定于应用程序的命令。

应用程序通常有一个“编辑”菜单，其中包含“剪切”、“粘贴”、“清除”和“查找”等命令。菜单栏上通常还有一些其他特定于应用程序的菜单，但同样，惯例规定最后一个菜单是“帮助”菜单，其中包含访问应用程序帮助系统的入口以及“关于”信息（包含应用程序的版权和许可详细信息）。在设计良好的应用程序中，大多数菜单都是可预测的，并有助于确保应用程序易于学习和使用。

> **提示** Microsoft 在其网站 http://msdn2.microsoft.com/en-us/library/Aa286531.aspx 上发布了一整套构建直观用户界面的指南（包括菜单设计）。

## 菜单和菜单事件

WPF 提供 Menu 控件作为菜单项的容器。Menu 控件为定义菜单提供了基本外壳。与 WPF 的大多数方面一样，Menu 控件非常灵活，因此你可以定义由几乎任何类型的 WPF 控件组成的菜单结构。你可能熟悉包含可单击以执行命令的文本项的菜单。WPF 菜单还可以包含按钮、文本框、组合框等等。你可以使用设计视图窗口中的 XAML 窗格定义菜单，也可以使用 Microsoft Visual C# 代码在运行时构建菜单。布局菜单只是故事的一半。当用户单击菜单上的命令时，用户期望有所作为！你的应用程序通过捕获菜单事件并执行代码来响应命令，这与处理控件事件的方式大致相同。

## 创建菜单

在以下练习中，你将使用 XAML 窗格为 Middleshire Bell Ringers Association 应用程序创建菜单。你将在本章后面学习如何通过代码操作和创建菜单。

## 创建应用程序菜单

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。

- 2. 打开位于你的文档文件夹中 \Microsoft Press\Visual CSharp Step By Step (Chapter 23)\BellRingers 文件夹中的 BellRingers 解决方案。这是你在第 22 章中构建的应用程序的副本。

- 3. 在设计视图窗口中显示 MainWindow.xaml 文件。

- 4. 从工具箱中，将“所有 WPF 控件”部分的 DockPanel 控件拖到窗体上的任意位置。（确保将其放在窗体上，而不是窗体上的某个控件上。）在属性窗口中，将 DockPanel 的 Width 属性设置为 Auto，将 HorizontalAlignment 属性设置为 Stretch，将 VerticalAlignment 属性设置为 Top，并将 Margin 属性设置为 0。

注意 将 Margin 属性设置为 0 与将其设置为 0, 0, 0, 0 相同。

DockPanel 控件应出现在窗体顶部，占据窗体的全部宽度。（它将覆盖“名”、“姓”、“钟楼”和“队长”用户界面元素。）

DockPanel 控件是一种面板控件，用于控制放置在其上的其他控件（例如你在第 22 章中遇到的 Grid 和 StackPanel 控件）的排列。你可以将菜单直接添加到窗体，但最好将其放在 DockPanel 上，因为这样可以更轻松地操作菜单及其在窗体上的位置。例如，如果你想将菜单放在底部或一侧，可以通过在设计时或运行时通过代码移动面板，轻松将整个菜单重新定位到窗体的其他位置。

- 5. 从工具箱中，将“所有 WPF 控件”部分的 Menu 控件拖到 DockPanel 控件上。在属性窗口中，将 DockPanel.Dock 属性设置为 Top，将 Width 属性设置为 Auto，将 HorizontalAlignment 属性设置为 Stretch，并将 VerticalAlignment 属性设置为 Top。

Menu 控件显示为 DockPanel 顶部的一条灰色条。如果你在 XAML 窗格中查看 DockPanel 和 Menu 控件的代码，它们应该如下所示：

```
<DockPanel Height="100" HorizontalAlignment="Stretch" Margin="0"
Name="dockPanel1" VerticalAlignment="Top" Width="Auto">
<Menu Height="23" Name="menu1" Width="Auto" DockPanel.Dock="Top"
VerticalAlignment="Top">
</DockPanel>
```

HorizontalAlignment 属性不会出现在 XAML 代码中，因为值 "Stretch" 是此属性的默认值。

注意 本章中，XAML 窗格中的行会拆分并缩进，以便适应打印页面。

- 6. 单击窗体上的 Menu 控件。在属性窗口中，找到 Items 属性。此属性的值显示为 (Collection)。Menu 控件包含一组 MenuItem 元素。当前，菜单没有菜单项，因此该集合为空。单击值旁边的省略号按钮 (...)。

将出现“集合编辑器: 项”对话框，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_510_0.png)

- 7. 在“集合编辑器: 项”对话框中，单击 Add。将创建一个新的 MenuItem 元素并显示在对话框中。在属性窗格中，将 Header 属性设置为 _File（包括前导下划线）。

MenuItem 元素的 Header 特性指定菜单项显示的文本。字母前面的下划线 (_) 在用户按下 Alt 键和下划线后面的字母时，可快速访问该菜单项（在此示例中，按 Alt+F 即可访问“文件”）。这是另一种常见约定。在运行时，当用户按下 Alt 键时，File 开头的 F 会显示下划线。不要在任何菜单上多次使用同一访问键，因为这会让用户（可能还有应用程序）感到困惑。

- 8. 再次单击 Add。在属性窗格中，将第二个 MenuItem 元素的 Header 属性设置为 _Help，然后单击 OK 关闭对话框。

- 9. 在 XAML 窗格中，查看 Menu 控件的定义。它应该如下所示（新项目以粗体显示）：

```
<Menu Height="22" Name="menu1" Width="Auto" DockPanel.Dock="Top" VerticalAlignment="Top" HorizontalAlignment="Stretch" >
<MenuItem Header="_File" />
<MenuItem Header="_Help" />
</Menu>
```



注意 MenuItem 元素显示为 Menu 控件的子项。如果您愿意，可以直接在 XAML 窗格中键入代码来创建菜单项，而无需使用集合编辑器对话框。

- 10. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

当窗体出现时，您应该能在窗口顶部标题栏下方看到菜单。按 Alt 键；菜单应获得焦点，“文件”中的“F”和“帮助”中的“H”都应带下划线，如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_511_0.png)

如果您单击任一菜单项，目前什么也不会发生，因为您尚未定义每个菜单项将包含的子菜单。

- 11. 关闭窗体，并返回到 Visual Studio 2010。

- 12. 在 XAML 窗格中，修改 _File 菜单项的定义，从标记末尾移除 “/” 字符，并添加子菜单项以及结束 </MenuItem> 元素，如下所示（**粗体**）：

```
<MenuItem Header="_File" >
    <MenuItem Header="_New Member" Name="newMember" />
    <MenuItem Header="_Save Member Details" Name="saveMember" />
    <Separator/>
    <MenuItem Header="E_xit" Name="exit" />
</MenuItem>
```

此 XAML 代码将 New Member、Save Member Details 和 Exit 添加为“文件”菜单的命令。<Separator/> 元素在显示菜单时显示为一条栏，通常用于对相关菜单项进行分组。除分隔符外，每个菜单项还会赋予一个名称，因为您稍后将在应用程序中引用它们。

> 提示 您也可以通过使用集合编辑器: 项目对话框向 MenuItem 元素添加子菜单项。与 Menu 控件类似，每个 MenuItem 元素都有一个名为 Items 的属性，它是 MenuItem 元素的集合。您可以单击 MenuItem 元素属性窗格中 Items 属性处出现的省略号按钮，以打开集合编辑器: 项目对话框的另一个实例。您添加的任何项都将显示为 MenuItem 元素的子项。

- 13. 修改 _Help 菜单项的定义，并添加如下所示（**粗体**）的子菜单项：

```
<MenuItem Header="_Help" >
    <MenuItem Header="_About Middleshire Bell Ringers" Name="about" />
</MenuItem>
```

- 14. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。当窗体出现时，单击“文件”菜单。您应该能看到子菜单项，如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_512_0.png)

您也可以单击“帮助”菜单以显示“关于米德尔夏郡敲钟者”子菜单项。

不过，单击子菜单项时它们目前都没有任何操作。您将在下一节中了解如何将菜单项与操作关联。

- 15. 关闭窗体，并返回到 Visual Studio 2010。

- 16. 在解决方案资源管理器中，右键单击 BellRingers 项目，指向“添加”，然后单击“现有项”。在“添加现有项 – BellRingers”对话框中，移动到 Microsoft Press\Visual CSharp Step by Step 文件夹（位于您的文档文件夹下的第 23 章）。在“文件名”文本框旁的下拉列表框中，选择“所有文件 (*.*)”。选择 Face.bmp、Note.bmp 和 Ring.bmp 文件，然后单击“添加”。此操作将三个图像文件作为资源添加到您的应用程序中。

- 17. 在 XAML 窗格中，修改 newMember、saveMember 和 about 菜单项的定义，并添加 MenuItem.Icon 子元素，这些子元素引用您在上一步中添加到项目的三个图标文件，如下一部分所示（**粗体**）。请注意，您还需要从每个 MenuItem 元素的结束标记中移除 " 字符，并添加 </MenuItem> 标记：

```
<Menu Height="22" Name="menu1" ... >
<MenuItem Header="_File" >
<MenuItem Header="New Member" Name="newMember" >
<MenuItem.Icon>
<Image Source="Face.bmp"/>
</MenuItem.Icon>
</MenuItem>
<MenuItem Header="Save Member Details" Name="saveMember" >
<MenuItem.Icon>
<Image Source="Note.bmp"/>
</MenuItem.Icon>
</MenuItem>
<Separator/>
<MenuItem Header="_Exit" Name="exit"/>
</MenuItem>
<MenuItem Header="_Help">
    <MenuItem Header="_About Middleshire Bell Ringers" Name="about" >
        <MenuItem.Icon>
            <Image Source="Ring.bmp"/>
        </MenuItem.Icon>
    </MenuItem>
</MenuItem>
</Menu>
```

- 18. 最后的调整是确保菜单项的文本与窗体其余部分的样式保持一致。在 XAML 窗格中，编辑顶级 menu1 元素的定义，并将 Style 属性设置为 BellRingersFontStyle 样式，如下所示（**粗体**）：
`<Menu Style="{StaticResource bellRingersFontStyle}" ... Name="menu1" ... >`
请注意，子菜单项会自动从包含它们的顶级菜单项继承样式。

- 19. 在“调试”菜单上，单击“启动但不调试”以再次生成并运行应用程序。当窗体出现时，单击“文件”菜单。您现在应该能看到菜单项的文本以正确字体显示，并且图标随子菜单项一起出现，如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_513_0.png)

- 20. 关闭窗体，并返回到 Visual Studio 2010。

## 菜单项类型

您一直在使用 MenuItem 元素向 Menu 控件添加子菜单项。您已了解可以将顶级菜单中的项指定为 MenuItem 元素，然后添加嵌套 MenuItem 元素来定义菜单结构。如果您想要创建级联菜单，嵌套 MenuItem 元素本身还可以包含进一步嵌套的 MenuItem 元素。理论上，您可以将此过程继续到非常深的层次，但在实践中，您可能不应超过两个嵌套层级。

但是，您并不局限于使用 MenuItem 元素。您还可以将组合框、文本框以及大多数其他类型的控件添加到 WPF 菜单中。例如，以下菜单结构包含一个按钮和一个组合框：

```
<Menu ...>
  <MenuItem Header="Miscellaneous">
    <Button Content="Add new member" />
    <ComboBox>
      <ComboBox.Items>
        <ComboBoxItem>
          Great Shevington
        </ComboBoxItem>
        <ComboBoxItem>
          Little Mufford
        </ComboBoxItem>
        <ComboBoxItem>
          Upper Gumtree
        </ComboBoxItem>
      </ComboBox.Items>
      <ComboBoxItem>
        Downley Hatch
      </ComboBoxItem>
    </ComboBox.Items>
  </ComboBox>
</MenuItem>
</Menu>
```

在运行时，菜单结构如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_514_0.png)

尽管在设计菜单时您拥有很大的自由度，但应努力保持简单，不要过于复杂。这样的菜单并不直观！

## 处理菜单事件

您迄今构建的菜单看起来非常漂亮，但单击菜单项时它们都没有任何操作。要使其功能化，您必须编写代码来处理各种菜单事件。当用户选择菜单项时，可能会发生多种不同的事件。有些事件比其他事件更有用。最常用的事件是 Click 事件，它在用户单击菜单项时发生。您通常会捕获此事件以执行与菜单项关联的任务。

在以下练习中，您将了解更多有关菜单事件及其处理方法的信息。您将为 newMember 和 exit 菜单项创建 Click 事件。

New Member 命令的目的是让用户可以输入新成员的详细信息。因此，在用户单击 New Member 之前，窗体上的所有字段都应被禁用，Save Member Details 命令也应被禁用。当用户单击 New Member 命令时，您希望启用所有字段，重置窗体内容以便用户可以开始添加有关新成员的信息，并启用 Save Member Details 命令。

## 处理 New Member 和 Exit 菜单项事件

- 1. 在 XAML 窗格中，单击 firstName 文本框的定义。在属性窗口中，清除 IsEnabled 属性。（此操作会在 XAML 定义中将 IsEnabled 设置为 False。）

对 lastName、towerNames、isCaptain、memberSince、yearsExperience、methods 和 clear 控件以及 saveMember 菜单项重复此过程。

- 2. 在设计视图窗口的 XAML 窗格中，开始在 _New Member 菜单项的 XAML 描述中输入如下所示（**粗体**）的代码：

```
<MenuItem Header="_New Member" Name="newMember" Click="
```

- 3. 键入 = 字符后出现快捷菜单时，双击 <新建事件处理程序> 命令。

Visual Studio 会生成名为 newMember_Click 的事件方法，并将其与菜单项的 Click 事件关联。

> 提示 如果您打算为菜单项定义事件方法，请始终为其赋予有意义的名称。如果不这样做，Visual Studio 会为 Click 事件生成名为 MenuItem_Click 的事件方法。如果您随后为其他也没有名称的菜单项创建 Click 事件方法，它们将分别命名为 MenuItem_Click_1、MenuItem_Click_2，依此类推。如果您有多个此类事件方法，可能很难确定哪个事件方法属于哪个菜单项。

- 4. 切换到显示 MainWindow.xaml.cs 文件的代码和文本编辑器窗口。（在“视图”菜单上，单击“代码”。）





newMember_Click 事件方法将已添加到 MainWindow 类定义的底部：

```csharp
private void newMember_Click(object sender, RoutedEventArgs e)
{
}
```

- 5. 将以下以粗体显示的语句添加到 newMember_Click 方法中：

```csharp
private void newMember_Click(object sender, RoutedEventArgs e)
{
    this.Reset();
    saveMember.IsEnabled = true;
    firstName.IsEnabled = true;
    lastName.IsEnabled = true;
    towerNames.IsEnabled = true;
    isCaptain.IsEnabled = true;
    memberSince.IsEnabled = true;
    yearsRinging.IsEnabled = true;
    methods.IsEnabled = true;
    clear.IsEnabled = true;
}
```

此代码调用 Reset 方法，然后启用所有控件。回顾第 22 章，Reset 方法将窗体上的控件重置为默认值。（如果不记得 Reset 方法的工作原理，请滚动“代码和文本编辑器”窗口以显示该方法并刷新您的记忆。）

接下来，您需要为 Exit 命令创建一个 Click 事件方法。该方法应导致窗体关闭。

- 6. 返回显示 MainWindow.xaml 文件的“设计视图”窗口。使用您在步骤 2 中遵循的技术，为名为 exit_Click 的退出菜单项创建 Click 事件方法。（这是选择 <新建事件处理程序> 生成的默认名称。）

- 7. 切换到“代码和文本编辑器”窗口。在 exit_Click 方法的主体中，键入以下代码中以粗体显示的语句：

```csharp
private void exit_Click(object sender, RoutedEventArgs e)
{
    this.Close();
}
```

窗体的 Close 方法尝试关闭窗体。请记住，如果窗体拦截 Closing 事件，它可以阻止窗体关闭。Middleshire Bell Ringers Association 应用程序正是如此，它会询问用户是否要退出。如果用户回答否，窗体不会关闭，应用程序将继续运行。

下一步是处理 saveMember 菜单项。当用户单击此菜单项时，窗体上的数据应保存到文件中。暂时，您将把信息保存到当前文件夹中名为 Members.txt 的普通文本文件。稍后，您将修改代码，以便用户可以选择备用文件名和位置。

## 处理“保存会员详细信息”菜单项事件

- 1. 返回显示 MainWindow.xaml 文件的“设计视图”窗口。在 XAML 窗格中，找到 saveMember 菜单项的定义，并使用 <新建事件处理程序> 命令生成名为 saveMember_Click 的 Click 事件方法。（这是选择 <新建事件处理程序> 生成的默认名称。）

- 2. 在显示 MainWindow.xaml.cs 文件的“代码和文本编辑器”窗口中，滚动到文件顶部，并将以下 using 语句添加到列表中：
using System.IO;

- 3. 找到文件末尾的 saveMember_Click 事件方法。将以下以粗体显示的语句添加到方法主体中：

```csharp
private void saveMember_Click(object sender, RoutedEventArgs e)
{
    using (StreamWriter writer = new StreamWriter("Members.txt"))
    {
        writer.WriteLine("First Name: {0}", firstName.Text);
        writer.WriteLine("Last Name: {0}", lastName.Text);
        writer.WriteLine("Tower: {0}", towerNames.Text);
        writer.WriteLine("Captain: {0}", captain.IsChecked.ToString());
        writer.WriteLine("Member Since: {0}", memberSince.Text);
        writer.WriteLine("Methods: ");
        foreach (CheckBox cb in methods.Items)
        {
            if (cb.IsChecked.Value)
            {
                writer.WriteLine(cb.Content.ToString());
            }
        }
    }
    MessageBox.Show("Member details saved", "Saved");
}
```

此代码块创建一个 StreamWriter 对象，该方法使用它将文本写入 Members.txt 文件。使用 StreamWriter 类类似于使用 Console 对象在控制台应用程序中显示文本——您可以直接使用 WriteLine 方法。

将所有详细信息写出后，将显示一个消息框，向用户提供一些反馈（这始终是个好主意）。

- 4. Add 按钮及其关联的事件方法现已过时，因此在“设计视图”窗口中删除 Add 按钮。在“代码和文本编辑器”窗口中，注释掉 add_Click 方法。

剩余的菜单项是 about 菜单项，它应显示一个对话框，提供有关应用程序版本、发布者以及任何其他有用信息的信息。您将在下一个练习中添加一个事件方法来处理此事件。

## 处理“关于 Middleshire Bell Ringers”菜单项事件

- 1. 在“项目”菜单上，单击“添加窗口”。

- 2. 在“添加新项 – BellRingers”对话框中，在中间窗格中单击“Window (WPF)”。在“名称”文本框中键入 About.xaml，然后单击“添加”。

添加适当的控件后，当用户单击“帮助”菜单上的“关于 Middleshire Bell Ringers”命令时，将显示此窗口。

> 注意 Visual Studio 提供“关于框”Windows 模板。但是，此模板生成的是 Windows 窗体窗口，而不是 WPF 窗口。

- 3. 在“设计视图”窗口中，单击 About.xaml 窗体。在“属性”窗口中，将 Title 属性更改为“About Middleshire Bell Ringers”，将 Width 属性设置为 300，将 Height 属性设置为 156。将 ResizeMode 属性设置为 NoResize，以防止用户在窗口出现时更改其大小。（这是此类对话框的惯例。）

- 4. 在“属性”窗口顶部的“名称”框中，键入 AboutBellRingers。

- 5. 从“工具箱”向窗体添加两个标签控件和一个按钮控件。在 XAML 窗格中，修改这三个控件的属性，如下一所示（以粗体显示）（或者，如果您愿意，可以更改 buildDate 标签显示的文本）：

```xml
<Window x:Class="BellRingers.About"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="About Middleshire Bell Ringers" Height="156" Width="300"
    Name="AboutBellRingers" ResizeMode="NoResize">
    <Grid>
        <Label Content="Version 1.0" Height="28" HorizontalAlignment="Left"
            Margin="80,20,0,0" Name="version" VerticalAlignment="Top"
            Width="75" />
        <Label Content="Build date: September 2009" Height="28"
            HorizontalAlignment="Left" Margin="80,50,0,0" Name="buildDate"
            VerticalAlignment="Top" Width="160" />
        <Button Content="OK" Height="23" HorizontalAlignment="Left"
            Margin="100,85,0,0" Name="ok" VerticalAlignment="Top"
            Width="78" />
    </Grid>
</Window>
```

完成的窗体应如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_519_0.png)

- 6. 在“设计视图”窗口中，双击“确定”按钮。
Visual Studio 为按钮的 Click 事件生成名为 ok_Click 的事件方法，并将此方法添加到 About.xaml.cs 文件中。

- 7. 在显示 About.xaml.cs 文件的“代码和文本编辑器”窗口中，将以粗体显示的语句添加到 ok_Click 方法中：

```csharp
private void ok_Click(object sender, RoutedEventArgs e)
{
    this.Close();
}
```

当用户单击“确定”按钮时，“关于 Middleshire Bell Ringers”窗口将关闭。

- 8. 返回显示 MainWindow.xaml 文件的“设计视图”窗口。在 XAML 窗格中，找到 About 菜单项的定义，并使用 <新建事件处理程序> 命令指定名为 about_Click 的 Click 事件方法。（这是默认名称。）

- 9. 在显示 MainWindow.xaml.cs 文件的“代码和文本编辑器”窗口中，将以下以粗体显示的语句添加到 about_Click 方法中：

```csharp
private void about_Click(object sender, RoutedEventArgs e)
{
    About aboutWindow = new About();
    aboutWindow.ShowDialog();
}
```

WPF 窗体实际上只是继承自 System.Windows.Window 类的类。
您可以像创建任何其他类一样创建 WPF 窗体的实例。此代码
创建 About 窗口的新实例，然后调用 ShowDialog 方法以
显示它。ShowDialog 方法从 Window 类继承，并在屏幕上显示
WPF 窗体。ShowDialog 方法在 About 窗口关闭之前不会返回（当用户单击“确定”按钮时）。

## 测试菜单事件

- 1. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。
- 请注意，窗体上的所有字段均已禁用。





- 2. 单击“文件”菜单。
“保存成员详细信息”命令已禁用。

- 3. 在“文件”菜单上，单击“新建成员”。
窗体上的字段现在可用。

- 4. 为新成员输入一些详细信息。

- 5. 再次单击“文件”菜单。
“保存成员详细信息”命令现在可用。

- 6. 在“文件”菜单上，单击“保存成员详细信息”。
短暂延迟后，将出现消息“成员详细信息已保存”。在该消息框中单击“确定”。

- 7. 使用 Windows 资源管理器，移动到你“文档”文件夹下的 \Microsoft Press\Visual CSharp Step By Step\Chapter 23\BellRingers\BellRingers\bin\Debug 文件夹。
你应该在该文件夹中看到一个名为 Members.txt 的文件。

- 8. 双击 Members.txt 使用记事本显示其内容。
此文件应包含新成员的详细信息。以下文本显示一个示例：

```
First Name: John
Last Name: Sharp
Tower: Little Muford
Captain: False
Member Since: 15/01/2000
Methods:
Plain Bob
Reverse Canterbury
Grandsire
Stedman
Kent Treble Bob
Old Oxford Delight
Winchendon Place
```

- 9. 关闭记事本，然后返回到 Middleshire Bell Ringers 应用程序。

- 10. 在“帮助”菜单上，单击“关于 Middleshire Bell Ringers”。
“关于”窗口将出现。请注意，你无法调整此窗口的大小，并且在“关于”窗口仍然可见时，无法单击“成员”窗体上的任何项目。

- 11. 单击“确定”以返回到“成员”窗体。

- 12. 在“文件”菜单上，单击“退出”。
窗体尝试关闭。系统会询问你是否确定要关闭窗体。如果你单击“否”，窗体将保持打开；如果你单击“是”，窗体将关闭并且应用程序将结束。

- 13. 单击“是”以关闭窗体。

## 快捷菜单

许多基于 Windows 的应用程序使用在右键单击窗体或控件时出现的弹出菜单。这些菜单通常是上下文相关的，并且仅显示适用于当前具有焦点的控件或窗体的命令。它们通常称为上下文菜单或快捷菜单。你可以通过使用 ContextMenu 类轻松将快捷菜单添加到 WPF 应用程序中。

### 创建快捷菜单

在以下练习中，你将创建两个快捷菜单。第一个快捷菜单附加到 firstName 和 lastName 文本框控件，允许用户清除这些控件。第二个快捷菜单附加到窗体，并包含用于保存当前显示的成员信息以及清除窗体的命令。

![](img/463ad6792591f4a313df4fe3bda5f9d3_521_0.png)

> **注意** TextBox 控件与默认快捷菜单相关联，该菜单提供用于执行文本编辑的“剪切”、“复制”和“粘贴”命令。你将在以下练习中定义的快捷菜单将替代此默认菜单。

### 创建 firstName 和 lastName 快捷菜单

- 1. 在显示 MainWindow.xaml 的设计视图窗口中，将以下以粗体显示的 ContextMenu 元素添加到 XAML 窗格中样式定义之后的窗口资源末尾：

```xml
<Window.Resources>
    ...
    <ContextMenu x:Key="textBoxMenu" Style="{StaticResource bellRingersFontStyle}" >
    </ContextMenu>
</Window.Resources>
```

此快捷菜单将由 firstName 和 lastName 文本框共享。将快捷菜单添加到窗口资源中，使其可用于窗口中的任何控件。

- 2. 将以下以粗体显示的 MenuItem 元素添加到 textBoxMenu 快捷菜单：

```xml
<Window.Resources>
    ...
    <ContextMenu x:Key="textBoxMenu" Style="{StaticResource bellRingersFontStyle}" >
    <MenuItem Header="Clear Name" Name="clearName" />
    </ContextMenu>
</Window.Resources>
```

此代码向快捷菜单添加了名为 clearName 的菜单项，其标题为“清除名称”。

- 3. 在 XAML 窗格中，修改 firstName 和 LastName 文本框控件的定义，并添加 ContextMenu 属性，如下所示（以粗体显示）：

`<TextBox ... Name="firstName" ContextMenu="{StaticResource textBoxMenu}" ... />`
...
`<TextBox ... Name="lastName" ContextMenu="{StaticResource textBoxMenu}" ... />`

ContextMenu 属性确定当用户右键单击控件时将显示哪个菜单（如果有）。

- 4. 返回 textBoxMenu 样式的定义，并向 clearName 菜单项添加名为 clearName_Click 的 Click 事件方法。（这是由 `<New Event Handler>` 命令生成的默认名称。）

`<MenuItem Header="Clear Name" Name="clearName" Click="clearName_Click" />`

- 5. 在显示 MainWindow.xaml.cs 的代码和文本编辑器窗口中，将以下语句添加到由 `<New Event Handler>` 命令生成的 clearName_Click 事件方法中：

```
firstName.Clear();
lastName.Clear();
```

当用户在快捷菜单上单击“清除名称”命令时，此代码将清除两个文本框。

- 6. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。当窗体出现时，单击“文件”，然后单击“新建成员”。

- 7. 在“名”和“姓”文本框中输入一个名称。右键单击“名”文本框。在快捷菜单上，单击“清除名称”命令，并验证两个文本框都已清除。

- 8. 在“名”和“姓”文本框中输入一个名称。这次，右键单击“姓”文本框。在快捷菜单上，单击“清除名称”命令，并再次验证两个文本框都已清除。

- 9. 右键单击“成员自”控件以外的任何控件。右键单击窗体中“名”和“姓”文本框外的任何位置。

除“成员自”控件外，只有“名”和“姓”文本框具有快捷菜单，因此其他任何位置都不应出现弹出菜单。

> **注意** “成员自”控件将显示带有“剪切”、“复制”和“粘贴”命令的弹出菜单。此功能默认内置于 DatePicker 控件中。

- 10. 关闭窗体，然后返回到 Visual Studio 2010。

现在你可以添加第二个快捷菜单，该菜单包含用户可用于保存成员信息和清除窗体字段的命令。为了提供一些变化，并向你展示创建动态快捷菜单有多么容易，在以下练习中，你将使用代码创建快捷菜单。放置此代码的最佳位置是在窗体的构造函数中。然后，你将添加代码，以便在用户创建新成员时为窗口启用快捷菜单。

### 创建窗口快捷菜单

- 1. 切换到显示 MainWindow.xaml.cs 文件的代码和文本编辑器窗口。

- 2. 将以下以粗体显示的私有变量添加到 MainWindow 类：

```
public partial class MainWindow : Window
{
    ...
    private ContextMenu windowContextMenu = null;
    ...
}
```

- 3. 找到 MainWindow 类的构造函数。这实际上是类中的第一个方法，名为 MainWindow。在调用 Reset 方法的代码之后，添加以下以粗体显示的语句，以创建用于保存成员详细信息的菜单项：

```
public MainWindow()
{
    InitializeComponent();
    this.Reset();

    MenuItem saveMemberMenuItem = new MenuItem();
    saveMemberMenuItem.Header = "Save Member Details";
    saveMemberMenuItem.Click += new RoutedEventHandler(saveMember_Click);
}
```

此代码为菜单项设置 Header 属性，然后指定 Click 事件应调用 saveMember_Click 事件方法；这是你在本章前面练习中编写的相同方法。RoutedEventHandler 类型是一个委托，表示用于处理许多 WPF 控件引发的事件的方法。（有关委托和事件的更多信息，请参阅第 17 章，“中断程序流和处理事件”。）

- 4. 在 MainWindow 构造函数中，添加以下以粗体显示的语句，以创建用于清除窗体字段并将其重置为默认值的菜单项：

```
public MainWindow()
{
    ...

    MenuItem clearFormMenuItem = new MenuItem();
    clearFormMenuItem.Header = "Clear Form";
    clearFormMenuItem.Click += new RoutedEventHandler(clear_Click);
}
```

当用户单击此菜单项时，将调用 clear_Click 事件方法。





- 5. 在 MainWindow 构造函数中，添加以下以粗体显示的语句，以构建快捷菜单并用您刚刚创建的两个菜单项填充它：

```
public MainWindow()
{
    ...
    windowContextMenu = new ContextMenu();
    windowContextMenu.Items.Add(saveMemberMenuItem);
    windowContextMenu.Items.Add(clearFormMenuItem);
}
```

ContextMenu 类型包含一个名为 Items 的集合，用于保存菜单项。

- 6. 在 newMember_Click 事件方法的末尾，添加以下以粗体显示的语句，以将上下文菜单与窗体关联：

```
private void newMember_Click(object sender, RoutedEventArgs e)
{
    ...
    this.ContextMenu = windowContextMenu;
}
```

请注意，应用程序仅在新成员功能可用时才将快捷菜单与窗体关联。如果您在构造函数中设置窗体的 ContextMenu 属性，那么即使窗体上的控件被禁用，“保存成员详细信息”和“清除详细信息”快捷菜单项也将可用，这不是您希望此应用程序表现的方式。

> 提示 您可以通过将窗体的 ContextMenu 属性设置为 null 来取消快捷菜单与窗体的关联。

- 7. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

- 8. 当窗体出现时，右键单击窗体并验证快捷菜单未出现。

- 9. 在“文件”菜单上，单击“新建成员”，然后输入新成员的一些详细信息。

- 10. 右键单击窗体。在快捷菜单上，单击“清除窗体”并验证窗体上的字段已重置为其默认值。

- 11. 输入更多成员详细信息。右键单击窗体。在快捷菜单上，单击“保存成员详细信息”。验证“成员详细信息已保存”消息框出现，然后单击“确定”。

- 12. 关闭窗体，然后返回到 Visual Studio 2010。

## Windows 常用对话框

BellRingers 应用程序现在允许您保存成员信息，但它始终将数据保存到同一文件中，覆盖已有的任何内容。现在是时候解决这个问题了。

许多日常任务都要求用户指定相同的信息，无论用户正在运行的应用程序具有何种功能。例如，如果用户想要打开或保存文件，通常会询问用户打开哪个文件或将其保存在哪里。您可能已经注意到，许多不同的应用程序都使用相同的对话框。这并非应用程序开发人员缺乏想象力的结果；只是这种功能非常常见，以至于 Microsoft 已将其标准化，并作为“常用对话框”提供出来——这是一个随 Microsoft Windows 操作系统提供的组件，您可以在自己的应用程序中使用它。Microsoft .NET Framework 类库提供了 OpenFileDialog 和 SaveFileDialog 类，它们充当这些常用对话框的包装器。

## 使用 SaveFileDialog 类

在以下练习中，您将使用 SaveFileDialog 类。在 BellRingers 应用程序中，当用户将详细信息保存到文件时，您将通过显示“保存文件”常用对话框来提示用户输入文件名和位置。

### 使用 SaveFileDialog 类

- 1. 在显示 MainWindow.xaml.cs 的代码和文本编辑器窗口中，将以下 using 语句添加到文件顶部的列表中：

```
using Microsoft.Win32;
```

SaveFileDialog 类位于 Microsoft.Win32 命名空间中（即使在 64 位版本的 Windows 操作系统上也是如此）。

- 2. 找到 saveMember_Click 方法，并将以粗体显示的代码添加到此方法的开头，将 YourName 替换为您计算机上的帐户名：

```
private void saveMember_Click(object sender, RoutedEventArgs e)
{
    SaveFileDialog saveDialog = new SaveFileDialog();
    saveDialog.DefaultExt = ".txt";
    saveDialog.AddExtension = true;
    saveDialog.FileName = "Members";
    saveDialog.InitialDirectory = @"C:\Users\YourName\Documents\";
    saveDialog.OverwritePrompt = true;
    saveDialog.Title = "Bell Ringers";
    saveDialog.ValidateNames = true;
    ...}
```

此代码创建 SaveFileDialog 类的新实例并设置其属性。下表描述了这些属性的用途。

| 属性 | 说明 |
| :--- | :--- |
| DefaultExt | 如果用户在提供文件名时未指定扩展名，则使用的默认文件名扩展名。 |
| AddExtension | 如果用户省略了扩展名，则启用对话框将 DefaultExt 属性指示的文件名扩展名添加到用户指定的文件名。 |
| FileName | 当前选定文件的名称。您可以填充此属性以指定默认文件名，或者如果不需要默认文件名，则将其清除。 |
| InitialDirectory | 对话框要使用的默认目录。 |
| OverwritePrompt | 当尝试用同名文件覆盖现有文件时，导致对话框警告用户。要使此功能正常工作，ValidateNames 属性也必须设置为 true。 |
| Title | 显示在对话框标题栏上的字符串。 |
| ValidateNames | 指示是否验证文件名。它由一些其他属性使用，例如 OverwritePrompt。如果 ValidateNames 属性设置为 true，则对话框还会检查用户键入的任何文件名是否仅包含有效字符。 |

- 3. 将以下以粗体显示的 if 语句（及右大括号）添加到 saveMember_Click 方法中。此语句将之前创建 StreamWriter 对象并将成员详细信息写入文件的代码括起来：

```
if (saveDialog.ShowDialog().Value)
{
    using (StreamWriter writer = new StreamWriter("Members.txt"))
    {
        // existing code
        ...
    }
}
```

ShowDialog 方法显示“保存文件”对话框。“保存文件”对话框是模态的，这意味着用户无法继续使用应用程序中的任何其他窗体，直到用户通过单击其中一个按钮关闭此对话框为止。“保存文件”对话框有一个“保存”按钮和一个“取消”按钮。如果用户单击“保存”，则 ShowDialog 方法返回的值为 true；否则，为 false。

ShowDialog 方法提示用户输入要保存到的文件的名称，但并不实际执行任何保存操作——您仍需自行提供该代码。它所做的只是提供用户在 FileName 属性中选择的文件名。

- 4. 在 saveMember_Click 方法中，按此处以粗体显示的方式修改创建 StreamWriter 对象的语句：

```
using (StreamWriter writer = new StreamWriter(saveDialog.FileName))
{
    ...
}
```

saveMember_Click 方法现在将写入用户指定的文件，而不是 Members.txt。

- 5. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

- 6. 在“文件”菜单上，单击“新建成员”，然后添加新成员的一些详细信息。

- 7. 在“文件”菜单上，单击“保存成员详细信息”。
“保存文件”对话框应出现，标题为“Bell Ringers”。默认文件夹应为您的“文档”文件夹，默认文件名应为 Members，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_527_0.png)

如果省略文件名扩展名，保存文件时会自动添加 .txt。如果选择现有文件，对话框在关闭前会警告您。

- 8. 将“文件名”文本框中的值更改为 TestMember，然后单击“保存”。

- 9. 在 BellRingers 应用程序中，验证“成员详细信息已保存”消息出现，单击“确定”，然后关闭应用程序。

- 10. 使用 Windows 资源管理器，移动到您的“文档”文件夹。
验证 TestMember.txt 文件已创建。

- 11. 双击该文件，并验证它包含您添加的成员的详细信息。完成后关闭记事本。

您可以使用类似的技术打开文件：创建 OpenFileDialog 对象，使用 ShowDialog 方法激活它，并在方法返回时（如果用户单击了“打开”按钮）检索 FileName 属性。然后，您可以打开文件、读取其内容，并填充屏幕上的字段。有关使用 OpenFileDialog 类的更多详细信息，请参阅 Visual Studio 2010 的 MSDN 库。

## 提高 WPF 应用程序的响应能力

WPF 库的目的是为构建提供图形用户界面的应用程序奠定基础。因此，WPF 应用程序本质上是交互式的。当用户运行 WPF 应用程序时，她可能几乎以任何顺序访问构成用户界面的控件。您已经看到，您的应用程序通过在触发相应事件时运行的代码来响应用户执行的操作，例如单击按钮、在框中键入文本或选择菜单项。但是，如果响应事件的代码运行时间很长，会发生什么情况？例如，假设 BellRingers 应用程序将其数据保存到位于 Internet 某处的远程数据库中。实际传输这些数据并存储它们可能需要几秒钟。这种延迟会对您的应用程序的可用性产生什么影响？

在下一个练习中，您将模拟此场景并查看结果。

### 在 WPF 应用程序中模拟长时间运行的事件处理程序

- 1. 在 Visual Studio 中，切换到显示 MainWindow.xaml.cs 文件的代码和文本编辑器窗口。

- 2. 将以下 using 语句添加到文件顶部的列表中。

```
using System.Threading;
```

- 3. 将以下以粗体显示的语句添加到将成员数据写入用户指定文件的 using 语句中：

```
private void saveMember_Click(object sender, RoutedEventArgs e)
{
    ...
    if (saveDialog.ShowDialog().Value)
    {
        using (StreamWriter writer = new StreamWriter(saveDialog.FileName))
        {
            ...
            Thread.Sleep(10000);
            MessageBox.Show("Member details saved", "Saved");
        }
    }
}
```





System.Threading 命名空间中 Thread 类的静态 Sleep 方法会导致应用程序中的当前线程在指定时间段内停止响应。此时间以毫秒为单位指定，因此此代码会导致线程停止 10 秒钟。

> 注意 线程是应用程序中的执行路径。所有应用程序至少有一个线程，你可以创建使用多个线程的应用程序。如果计算机有多个 CPU 或多核处理器，它可以同时执行多个线程。如果创建的线程多于可用 CPU 或处理器核心数，操作系统会为每个线程分配 CPU 时间片，以营造同时执行的假象。你将在第 27 章“任务并行库简介”中了解更多有关线程和并行执行操作的内容。

- 4. 在“调试”菜单上，单击“启动但不调试”。
- 5. 当 WPF 窗体出现时，在“文件”菜单上单击“新建成员”，并输入新成员的一些详细信息。
- 6. 在“文件”菜单上，单击“保存成员详细信息”。在“敲钟者”对话框中，接受默认文件名，然后单击“保存”（如果提示，则覆盖文件）。
- 7. 当“敲钟者”对话框关闭时，尝试单击 WPF 窗体上的任何控件。注意窗体无法响应。（窗体可能显示为空白，标题栏可能显示文本“无响应”。）
- 8. 当“已保存”对话框出现时，单击“确定”。
- 9. 现在单击 WPF 窗体上的任何控件。窗体现在能正确响应。
- 10. 关闭窗体，并返回到 Visual Studio 2010。

默认情况下，WPF 应用程序是单线程的。因此，长时间运行的事件处理程序可能导致应用程序停止响应。在专业程序中，这显然是不可接受的。但是，.NET Framework 使你能够创建多个线程。然后可以在这些线程上执行长时间运行的任务。但是，你应该注意，在 WPF 应用程序中，这些线程存在一些限制，如下一个练习中所示。

## 在新线程上执行长时间运行的操作

- 1. 在 Visual Studio 中，在“代码和文本编辑器”窗口中显示 MainWindow.xaml.cs 文件。
- 2. 向 MainWindow 类添加一个名为 saveData 的新私有方法。此方法应接受一个指定文件名的 string 参数，且不应返回值，如下所示：

```
private void saveData(string fileName)
{
}
```

- 3. 找到 saveMember_Click 方法。将此方法中的 using 语句和封闭代码块复制到 saveData 方法中。saveData 方法应如下所示：

```
private void saveData(string fileName)
{
    using (StreamWriter writer = new StreamWriter(saveDialog.FileName))
    {
        writer.WriteLine("First Name: {0}", firstName.Text);
        writer.WriteLine("Last Name: {0}", lastName.Text);
        writer.WriteLine("Tower: {0}", towerNames.Text);
        writer.WriteLine("Captain: {0}", isCaptain.IsChecked.ToString());
        writer.WriteLine("Member Since: {0}", memberSince.Text);
        writer.WriteLine("Methods: ");
        foreach (CheckBox cb in methods.Items)
        {
            if (cb.IsChecked.Value)
            {
                writer.WriteLine(cb.Content.ToString());
            }
        }
        Thread.Sleep(10000);
        MessageBox.Show("Member details saved", "Saved");
    }
}
```

- 4. 在 using 语句中，更改调用 StreamWriter 对象构造函数的代码，并将对 saveDialog.FileName 的引用替换为 fileName 参数，如下面的粗体所示：

```
using (StreamWriter writer = new StreamWriter(fileName))
{
    ...
}
```

- 5. 在 saveMember_Click 方法中，删除 using 语句和封闭代码块，并用下面粗体所示的语句替换它：

```
private void saveMember_Click(object sender, RoutedEventArgs e)
{
    ...
    if (saveDialog.ShowDialog().Value)
    {
        Thread workerThread = new Thread(
            () => this.saveData(saveDialog.FileName));
        workerThread.Start();
    }
}
```

此代码创建名为 workerThread 的新 Thread 对象。Thread 类的构造函数期望一个委托，该委托引用线程执行时要运行的方法。此示例使用 lambda 表达式创建一个匿名委托，以调用 saveData 方法。

Thread 类的 Start 方法启动线程运行。线程异步执行——Start 方法不会等待线程运行的方法完成。

- 6. 在“调试”菜单上，单击“开始调试”。

> 重要 不要在不调试的情况下运行应用程序。

- 7. 当 WPF 窗体出现时，在“文件”菜单上单击“新建成员”，为新成员提供一些数据，然后单击“保存成员详细信息”。在“敲钟者”对话框中，选择 Members.txt 文件，然后单击“保存”（如果提示，则覆盖文件）。

应用程序在 saveData 方法中停止，并报告以下图像中显示的异常“未处理的 InvalidOperationException”。

![](img/463ad6792591f4a313df4fe3bda5f9d3_531_0.png)

异常文本为“调用线程无法访问此对象，因为该对象由其他线程拥有”，高亮显示的行是从 firstName 文本框读取数据的代码。

- 8. 在“调试”菜单上，单击“停止调试”并返回到 Visual Studio 2010。

你已尝试使用线程在后台执行长时间运行的任务。这是一种合理的方法。问题是，WPF 实现的安全模型阻止除了创建用户界面对象（例如控件）的线程以外的任何线程访问该对象。此限制阻止两个或多个线程尝试控制用户输入或修改屏幕上的数据，因为这可能导致数据损坏。

你可以通过多种方法绕过此限制，但最简单的解决方案是将要保存的数据收集到用户界面线程运行的方法中的结构体中，然后将此结构体传递给后台线程运行的方法。你将在下一个练习中执行此操作。

## 将数据从用户界面线程复制到后台线程

- 1. 在 Visual Studio 中，在“项目”菜单上单击“添加新项”。

- 2. 在“添加新项 – 敲钟者”对话框中，在左窗格中展开 Visual C#，然后单击“代码”。在中间窗格中，单击“代码文件”。在“名称”文本框中，键入 Member.cs，然后单击“添加”。

Visual Studio 将名为 Member.cs 的空白代码文件添加到你的项目中，并在“代码和文本编辑器”窗口中显示它。

- 3. 将以下 using 语句添加到 Member.cs 文件的顶部：

```
using System;
using System.Collections.Generic;
```

- 4. 在 Member.cs 文件中，按如下所示定义 Member 结构体。此结构包含与窗体上每个字段对应的公共属性。成员可以敲响的方法（曲调）列表作为 List<string> 集合保存（而不是属性）。

```
struct Member
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string TowerName { get; set; }
    public bool IsCaptain { get; set; }
    public DateTime Membership { get; set; }
    public List<string> Methods;
}
```

- 5. 返回到“代码和文本编辑器”窗口中的 MainWindow.xaml.cs 文件。

- 6. 修改 saveData 方法，使其将 Member 结构体作为第二个参数。在 saveData 方法的主体中，更改代码以从此结构体读取成员数据，而不是从 WPF 窗体上的字段读取。以下代码示例显示了完成的方法。请注意，for 循环遍历 List<string> 集合，而不是窗体上的复选框：

```
private void saveData(string fileName, Member member)
{
    using (StreamWriter writer = new StreamWriter(fileName))
    {
        writer.WriteLine("First Name: {0}", member.FirstName);
        writer.WriteLine("Last Name: {0}", member.LastName);
        writer.WriteLine("Tower: {0}", member.TowerName);
        writer.WriteLine("Captain: {0}", member.IsCaptain.ToString());
        writer.WriteLine("Member Since: {0}", member.MemberSince.ToString());
        writer.WriteLine("Methods: ");
        foreach (string method in member.Methods)
        {
            writer.WriteLine(method);
        }
    }
    Thread.Sleep(10000);
    MessageBox.Show("Member details saved", "Saved");
}
```

- 7. 在 saveMember_Click 方法中，在启动后台线程的 if 语句块内，创建一个 Member 变量并使用窗体中的数据填充它。将此 Member 变量作为第二个参数传递给由后台线程运行的 saveData 方法。下面的粗体代码显示了你需要进行的更改：

```
private void saveMember_Click(object sender, RoutedEventArgs e)
{
    ...
    if (saveDialog.ShowDialog().Value)
    {
        Member member = new Member();
        member.FirstName = firstName.Text;
        member.LastName = lastName.Text;
        member.TowerName = towerNames.Text;
        member.IsCaptain = isCaptain.IsChecked.Value;
        member.MemberSince = memberSince.SelectedDate.Value;
        member.Methods = new List<string>();
        foreach (CheckBox cb in methods.Items)
        {
            if (cb.IsChecked.Value)
            {
                member.Methods.Add(cb.Content.ToString());
            }
        }
    }
    Thread workerThread = new Thread(
        () => this.saveData(saveDialog.FileName, member));
    workerThread.Start();
}
```





注意 窗体上的 IsCaptain 控件是 CheckBox 控件，且 IsChecked 属性可为 null，因此通过检查 Value 属性来确定控件是否被选中。同样，DatePicker 控件的 SelectedDate 属性也可为 null，因此代码使用 Value 属性来检索与成员相关的数据。

- 8. 在“调试”菜单上，单击“不启动调试”。在“文件”菜单上，单击“新建成员”并添加一些数据。然后，在“文件”菜单上，单击“保存成员详细信息”。在“敲钟者”对话框中，指定默认文件名，然后单击“保存”。

注意 WPF 窗体现在能正确运行——单击任何字段或尝试输入数据时，它都会响应。

- 9. 10 秒后，将出现“已保存”消息框，指示数据已保存。单击“确定”，关闭 WPF 窗体，并返回到 Visual Studio 2010。

## 线程和 BackgroundWorker 类

前一练习中显示的示例创建了一个 Thread 对象，以在新线程上运行方法。另一种方法是创建 BackgroundWorker 对象。BackgroundWorker 类位于 System.ComponentModel 命名空间中，并为线程提供了一个封装。以下代码演示了如何使用 BackgroundWorker 对象运行 saveData 方法。

```
BackgroundWorker workerThread = new BackgroundWorker();
workerThread.DoWork += (x, y) => this.saveData(saveDialog.FileName, member);
workerThread.RunWorkerAsync();
```

通过订阅 DoWork 事件来指定 BackgroundWorker 对象运行的方法。DoWork 事件要求你提供一个 DoWorkEventHandler 委托（在本示例中指定为 Lambda 表达式）。DoWorkEventHandler 委托指向一个接受两个参数的方法：一个 object 参数，指示调用 BackgroundWorker 对象的项；以及一个 DoWorkEventArgs 参数，包含传递给 BackgroundWorker 以执行工作的特定信息。所示示例代码未使用这两个参数。

通过调用 BackgroundWorker 对象的 RunWorkerAsync 方法来启动线程运行。

对于在后台执行简单操作，Thread 类非常理想。但是，在更复杂的场景中，BackgroundWorker 类相对于 Thread 类具有一些优势。具体来说，它提供了 ProgressChanged 事件，线程可以使用该事件报告长时间运行任务的进度；还提供了 RunWorkerCompleted 事件，线程可以使用该事件指示其工作已完成。

有关 BackgroundWorker 类的更多信息，请参阅 Visual Studio 提供的文档。

通过使用单独的线程执行长时间运行的操作，并将该线程所需的数据作为参数传递，你已使应用程序更加响应迅速。但是，还有一个最终的怪癖需要解决。当用户保存成员数据时，“已保存”消息框会出现并确认数据已正确保存。最初，当保存操作运行速度快且用户无法同时执行任何其他任务时，这没问题。但是现在，此消息框可能在用户为另一个成员输入数据时出现，并可能成为一种烦扰，因为消息框会抢占焦点。用户必须先确认消息框，才能继续输入数据，此操作可能会打断用户的注意力，导致输入错误。更好的解决方案是在窗体底部的状态栏中显示消息。这提供了一种不打扰用户的方式，来告知用户保存操作已完成。

但是，这种方法存在一个问题；状态栏是由用户界面线程创建和拥有的控件。后台线程如何访问此控件并显示消息？答案在于 WPF Dispatcher 对象。

可以使用 Dispatcher 对象请求用户界面线程代表另一个线程运行方法。Dispatcher 对象将这些请求排队，并在适当的时间点在用户界面线程上运行它们——例如，可以为请求分配优先级，指示 Dispatcher 对象仅在用户界面线程空闲时运行该请求。可以通过 WPF 窗体上任何控件（包括窗体本身）的 Dispatcher 属性访问 Dispatcher 对象。

通过调用 Invoke 方法向 Dispatcher 对象发送请求。该方法被重载，但所有重载都期望一个 Delegate 对象，该对象封装对 Dispatcher 对象应运行的方法的引用。

在本章的最后一个练习中，你将修改 BellRingers 应用程序，以使用 Dispatcher 对象在窗体底部的状态栏中显示保存操作的状态。

## 使用 Dispatcher 对象显示状态消息

- 1. 在 Visual Studio 中，在设计视图窗口中显示 MainWindow.xaml 文件。

- 2. 在工具箱中，选择“控件”部分下的 StatusBar 控件，并将其添加到 WPF 窗体底部。

- 3. 在“属性”窗口中，将 StatusBar 控件的属性设置为下表列出的值。

| 属性 | 值 |
|---|---|
| Name | status |
| Height | 23 |
| HorizontalAlignment | Stretch |
| Margin | 0, 0, 0, 0 |
| Style | {StaticResource bellRingersFontStyle} |
| VerticalAlignment | Bottom |
| Width | Auto |

这些属性会导致状态栏占据窗体底部的一行。

- 4. 清除按钮部分被状态栏遮挡，因此需要移动。在“属性”窗口中，将清除按钮的 Margin 属性更改为 313,378,0,0。

- 5. 在代码和文本编辑器窗口中显示 MainWindow.xaml.cs 文件。

- 6. 将以下 using 语句添加到文件顶部的列表中：

```
using System.Windows.Threading;
```

- 7. 在 saveData 方法中，将显示消息框的语句替换为此处以粗体显示的代码：

```
private void saveData(string fileName, Member member)
{
    using (StreamWriter writer = new StreamWriter(fileName))
    {
        ...
        Thread.Sleep(10000);
        Action action = new Action(() => {
            status.Items.Add("Member details saved");
        });
        this.Dispatcher.Invoke(action, DispatcherPriority.ApplicationIdle);
    }
}
```

Dispatcher 对象的 Invoke 方法期望一个 Delegate 参数形式的请求，该参数引用要运行的方法。但是，Delegate 是抽象类。System 命名空间中的 Action 类是 Delegate 类的具体实现，用于引用不接受参数且不返回结果的方法。（换句话说，该方法只是执行一个操作。）

![](img/463ad6792591f4a313df4fe3bda5f9d3_536_0.png)

注意 你在第 20 章“使用查询表达式查询内存中数据”中简要接触过的 Func<T> 泛型是 Delegate 类的另一个实现。Func<T> 对象引用返回类型 T 对象的方法，如果你需要通过委托调用返回值的方法，则它很有用。

此处显示的代码使用 Lambda 表达式定义一个匿名方法，该方法在状态栏中显示消息“Member details saved”。StatusBar 对象可以显示多个信息项，要显示一个项，请将其添加到 Items 集合中。

此处所示的 Invoke 方法示例通过使用窗体的 Dispatcher 属性获取对 Dispatcher 对象的引用。传递给 Invoke 方法的第二个参数指定 Dispatcher 对象应分配给请求的优先级。这是 System.Windows.Threading 命名空间中 DispatcherPriority 枚举的一个值。值 ApplicationIdle 会导致 Dispatcher 对象在应用程序未执行任何其他工作时运行请求。

- 8. 在“调试”菜单上，单击“不启动调试”。当 WPF 窗体出现时，在“文件”菜单上单击“新建成员”并添加一些成员详细信息。然后，在“文件”菜单上，单击“保存成员详细信息”。在“敲钟者”对话框中，指定默认文件名，然后单击“保存”。

验证后台线程运行时，WPF 窗体仍然响应。

- 9. 10 秒后，验证“成员详细信息已保存”消息是否出现在窗体底部的状态栏中。

- 10. 关闭 WPF 窗体，并返回到 Visual Studio 2010。

线程对于保持用户界面的响应能力非常有价值。但是，有时线程可能难以有效管理；如果需要在继续进程之前等待一个或多个线程完成，则同步并发操作可能很困难，如果创建太多线程，计算机可能会过载并变慢。.NET Framework 提供了一种称为 Tasks 的线程抽象，你可以使用它以可管理的方式创建和控制线程。你将在第 27 章了解有关 Tasks 的更多信息。

在本章中，你学习了如何创建菜单以使用户能够在应用程序中执行操作，还创建了在用户右键单击控件或窗体时出现的快捷菜单。你学习了如何使用常用对话框类提示用户输入文件的名称和位置。最后，你了解了 WPF 应用程序使用的线程模型，以及如何使用线程使应用程序更加响应迅速。

- 如果要继续学习下一章

保持 Visual Studio 2010 运行，并转到第 24 章。

- 如果要立即退出 Visual Studio 2010

在“文件”菜单上，单击“退出”。如果看到“保存”对话框，请单击“是”并保存项目。




## 第 23 章 快速参考

| 要 | 执行此操作 |
| :--- | :--- |
| 为窗体创建菜单 | 添加 DockPanel 控件，并将其置于窗体顶部。将 Menu 控件添加到 DockPanel 控件中。 |
| 向菜单添加菜单项 | 向 Menu 控件添加 MenuItem 元素。通过设置 Header 属性来指定菜单项的文本，并通过指定 Name 属性为每个菜单项命名。您可以选择性地指定属性，以便显示图标和子菜单等功能。您可以通过在相应字母前加下划线字符来为菜单项添加访问键。 |
| 在菜单中创建分隔栏 | 向菜单添加 Separator 元素。 |
| 启用或禁用菜单项 | 在设计时，在“属性”窗口中将 IsEnabled 属性设置为 True 或 False，或编写代码在运行时将菜单项的 IsEnabled 属性设置为 true 或 false。 |
| 当用户单击菜单项时执行操作 | 选择菜单项，并为 Click 事件指定事件方法。将代码添加到事件方法中。 |
| 创建快捷菜单 | 向窗口资源添加 ContextMenu。向快捷菜单添加项，就像向普通菜单添加项一样。 |
| 将快捷菜单与窗体或控件关联 | 将窗体或控件的 ContextMenu 属性设置为引用快捷菜单。 |
| 动态创建快捷菜单 | 创建 ContextMenu 对象。使用定义每个菜单项的 MenuItem 对象填充此对象的 Items 集合。将窗体或控件的 ContextMenu 属性设置为引用快捷菜单。 |
| 提示用户输入要保存的文件名 | 使用 SaveFileDialog 类。使用 ShowDialog 方法显示对话框。当对话框关闭时，SaveFileDialog 实例的 FileName 属性包含用户选择的文件名。 |
| 在后台线程上执行操作 | 创建引用要运行的方法的 Thread 对象。调用 Thread 对象的 Start 方法来调用该方法。例如：<br>Thread workerThread = new Thread(() => doWork(...));<br>workerThread.Start(); |
| 使后台线程能够访问由用户界面线程管理的控件 | 创建引用访问控件的方法的 Action 委托。使用 Dispatcher 对象的 Invoke 方法运行该方法，并可选择性地指定优先级。例如：<br>Action action = new Action(() => {<br>    status.Items.Add("Member details added");<br>});<br>this.Dispatcher.Invoke(action,<br>    DispatcherPriority.ApplicationIdle); |

## 执行验证

完成本章后，您将能够：

- 验证用户输入的信息，确保其不违反任何应用程序或业务规则。
- 将窗体上一个控件的属性绑定到其他控件的属性。
- 使用数据绑定验证规则验证用户输入的信息。
- 有效但不显眼地执行验证。

在前两章中，您了解了如何创建使用各种控件进行数据输入的 Microsoft Windows Presentation Foundation (WPF) 应用程序。您创建了菜单以使应用程序更易于使用。您学习了如何捕获菜单、窗体和控件引发的事件，以便您的应用程序不仅仅是好看，还能实际执行操作。您还使用了线程来使应用程序响应迅速。

虽然精心设计窗体并适当使用控件有助于确保用户输入的信息有意义，但您通常需要执行其他检查。在本章中，您将学习如何验证运行应用程序的用户输入的数据，以确保其与应用程序要求中指定的任何业务规则匹配。

### 验证数据

输入验证的概念很简单，但并不总是容易实现，尤其是当验证涉及交叉检查用户在两个或多个控件中输入的数据时。底层业务规则可能相对简单，但验证往往在不合适的时间执行，使窗体难以使用（而且令人恼火）。

### 验证用户输入的策略

您可以采用多种策略来验证应用程序用户输入的信息。许多熟悉早期版本 Microsoft .NET Framework 的 Microsoft Windows 开发人员使用的一种常见技术是处理控件的 LostFocus 事件。当用户离开控件时，会引发 LostFocus 事件。您可以向此事件添加代码，以检查用户正在离开的控件中的数据，并在允许光标移开之前确保其符合应用程序的要求。这种策略的问题是，您通常需要将一个控件中输入的数据与其他控件中的值进行交叉检查，验证逻辑可能变得相当复杂；您经常最终在多个控件的 LostFocus 事件处理程序中重复类似的逻辑。此外，您无法控制用户在控件之间移动的顺序。用户可以按任何顺序在窗体的控件之间移动，因此如果您将某个特定控件与窗体上的其他控件进行交叉检查，则不能始终假设每个控件都包含有效值。

这种策略的另一个根本问题是，它可能将应用程序表示元素的验证逻辑与业务逻辑过于紧密地绑定在一起。如果业务要求发生变化，您可能需要修改验证逻辑，维护可能会变得复杂。

使用 WPF，您可以将验证规则定义为应用程序使用的业务模型的一部分。然后，您可以从用户界面的可扩展应用程序标记语言 (XAML) 描述中引用这些规则。为此，您定义业务模型所需的类，然后将用户界面控件的属性绑定到这些类公开的属性。在运行时，WPF 可以创建这些类的实例。当您修改控件中的数据时，数据可以自动复制回相应业务模型类实例中的指定属性并进行验证。您将在第 V 部分“管理数据”中了解更多数据绑定知识。就本章而言，我将专注于您可以与数据绑定关联的验证规则。

### 示例—为活动订票

考虑一个简单的场景。有人要求您构建一个使客户能够为活动订票的应用程序。应用程序的一部分需要使客户能够输入其详细信息、指定活动并选择所需票数。客户拥有特权级别（标准、高级、执行或高级执行），级别越高，客户可订购的票数越多。（标准客户最多可为活动订购两张票，高级客户可订购四张票，执行客户可订购八张票，高级执行客户可订购十张票。）您决定创建一个如下图所示的原型窗体。

![](img/463ad6792591f4a313df4fe3bda5f9d3_540_0.png)

您需要确保用户的输入有效且一致。具体而言，客户必须执行以下操作：

- 选择活动。原型应用程序使用硬编码的活动集。在生产应用程序中，您将活动集存储在数据库中，并使用数据绑定来检索和显示这些活动。您将在第 26 章“使用实体框架和数据绑定显示和编辑数据”中了解如何执行此操作。
- 输入客户参考编号。原型应用程序不验证此参考编号。
- 指定特权级别。同样，原型应用程序不验证客户是否实际拥有此特权级别。
- 选择大于 0 且小于或等于客户特权级别允许值的票数。

当用户完成数据输入后，用户单击“文件”菜单中的“购买”项。真实应用程序将用户带到一个屏幕，使用户能够输入其付款详细信息。在此原型应用程序中，所发生的只是应用程序显示一个消息框来确认用户的输入。

### 使用数据绑定执行验证

在以下练习中，您将检查订票应用程序，并使用数据绑定添加验证规则。作为一个警示步骤，其中一个练习将向您展示验证时机出错是多么容易，以及这会使应用程序几乎无法使用！

### 检查订票窗体

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。
- 2. 打开 OrderTickets 项目，位于您的“文档”文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter 24\OrderTickets 文件夹中。
- 3. 在“调试”菜单上，单击“开始执行(不调试)”以生成并运行应用程序。
- 4. 当窗体出现时，不要输入任何数据，但立即在“文件”菜单上单击“购买”。
   应用程序显示带有文本“Purchasing 0 tickets for customer: for event!”的消息框。该应用程序当前允许用户在不指定票务对象、活动，甚至所需票数的情况下购买票。
- 5. 单击“确定”并返回到订票窗体。
- 6. 在“活动”组合框中，单击“Little Mudford Festival”。




- 7. 在“客户引用”框中，键入 C1234。

- 8. 在“特权级别”组合框中，单击“高级”。

- 9. 使用“票数”滑块控件，单击滑块并将其拖动到控件右侧。这指定了 10 张票。

- 10. 在“文件”菜单上，单击“购买”。

应用程序将显示一个包含文本“正在为高级客户 C1234 购买 10 张票，活动：Little Mudford Festival”的消息框。请注意，应用程序不会检查票数是否超过客户特权级别允许的数量。

- 11. 单击“确定”，然后关闭窗体并返回到 Visual Studio 2010。

目前，此窗体不太有用。它不验证用户输入的数据，且滑块控件使用户在单击“购买”按钮之前难以确切确定选择了多少张票。（您需要数一下控件下方的刻度。）解决第二个问题最容易，因此您将从该问题入手。在下一个练习中，您将向窗体添加一个文本框控件，并使用数据绑定在该控件中显示滑块的当前值。

## 使用数据绑定显示请求的票数

- 1. 在解决方案资源管理器中，双击 TicketForm.xaml 文件。

- 2. 从工具箱向窗体添加一个文本框控件，并将其放置在滑块控件的右侧。在“属性”窗口中，将此控件的属性设置为下表中显示的值。

| 属性 | 值 |
| :--- | :--- |
| Name | tickets |
| Height | 23 |
| Width | 25 |
| Margin | 380, 170, 0, 0 |
| IsReadOnly | True (选定) |
| TextAlignment | 右 |
| HorizontalAlignment | 左 |
| VerticalAlignment | 上 |

- 3. 在 XAML 窗格中，编辑 tickets 文本框控件的定义。按下一行所示的粗体添加 TextBox.Text 子元素，确保将文本框控件的闭合分隔符标签（ /> ）替换为普通分隔符（ > ），并添加闭合 </TextBox> 标签：

```
<TextBox Height="23" HorizontalAlignment="Left" Margin="380,170,0,0"
       Name="tickets" VerticalAlignment="Top" Width="25" TextAlignment="Right"
       IsReadOnly="True" IsTabStop="True">
  <TextBox.Text>
  </TextBox.Text>
</TextBox>
```

- 4. 在 TextBox.Text 子元素中，添加此处所示的粗体 Binding 元素：

```
<TextBox ... >
  <TextBox.Text>
    <Binding ElementName="numberOfTickets" Path="Value" />
  </TextBox.Text>
</TextBox>
```

此 Binding 元素将文本框控件的 Text 属性与滑块控件的 Value 属性关联。（滑块控件名为 numberOfTickets。）当用户更改此值时，文本框将自动更新。请注意，文本框控件在“设计视图”窗口中显示值 0——这是滑块控件的默认值。

- 5. 在“调试”菜单上，单击“启动但不调试”。

- 6. 当窗体出现时，拖动滑块控件上的滑块，并验证票数是否出现在右侧的文本框控件中。

- 7. 关闭窗体并返回到 Visual Studio。

您现在可以将注意力转移到验证用户输入的数据上。您可以采用多种方法，但在类似情况下，推荐的方法是创建一个可为您输入数据的实体建模的类。您可以将验证逻辑添加到此类中，然后将类中的属性绑定到窗体上的各个字段。如果在窗体上输入无效数据，类中的验证规则可以引发可捕获并在窗体上显示的异常。

您将首先创建一个用于建模客户订单的类，然后学习如何使用此类来确保用户始终指定一个活动并为客户输入参考编号。

## 创建具有验证逻辑的 TicketOrder 类，用于指定活动并强制输入客户参考编号

- 1. 在解决方案资源管理器中，右键单击 OrderTickets 项目，指向“添加”，然后单击“类”。

- 2. 在“添加新项 – OrderTickets”对话框中，在“名称”文本框中键入 TicketOrder.cs，然后单击“添加”。

- 3. 在显示 TicketOrder.cs 文件的“代码和文本编辑器”窗口中，将此处所示的粗体 private eventName 和 customerReference 字段添加到 TicketOrder 类中：

```
class TicketOrder
{
    private string eventName;
    private string customerReference;
}
```

- 4. 根据上一步中添加的 eventName 字段，将此处所示的粗体公共 EventName 属性添加到 TicketOrder 类中：

```
class TicketOrder
{
    ...
    public string EventName
    {
        get { return this.eventName; }
        set
        {
            if (String.IsNullOrEmpty(value))
            {
                throw new ApplicationException
                ("Specify an event");
            }
            else
            {
                this.eventName = value;
            }
        }
    }
}
```

属性的 set 访问器会检查提供的事件名称值，如果为空，则会引发带有适当消息的异常。

- 5. 将此处所示的粗体公共 CustomerReference 属性添加到 TicketOrder 类中：

```
class TicketOrder
{
    ...
    public string CustomerReference
    {
        get { return this.customerReference; }
        set
        {
            if (String.IsNullOrEmpty(value))
            {
                throw new ApplicationException
                ("Specify the customer reference number");
            }
            else
            {
                this.customerReference = value;
            }
        }
    }
}
```

此属性与 EventName 属性类似。属性的 set 访问器会检查提供的客户参考编号值，如果为空，则会引发异常。

现在您已创建 TicketOrder 类，下一步是将窗体上的 customerReference 文本框绑定到该类的 CustomerReference 属性。

## 将窗体上的文本框控件绑定到 TicketOrder 类中的属性

- 1. 在解决方案资源管理器中，双击 TicketForm.xaml 文件以在“设计视图”窗口中显示窗体。

- 2. 在 XAML 窗格中，将此处所示的粗体 XML 命名空间声明添加到 Window 定义中：

```
<Window x:Class="OrderTickets.TicketForm"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:ticketOrders="clr-namespace:OrderTickets"
Title="Ticket Orders" Height="250" Width="480" ResizeMode="NoResize">
...
```

此声明类似于 Microsoft C# 代码中的 using 语句。它使您能够在窗口的 XAML 代码中引用 OrderTickets 命名空间中的类型。

- 3. 将此处所示的粗体 Window.Resources 元素添加到窗口中：

```
<Window x:Class="OrderTickets.TicketForm"
... .ResizeMode="NoResize">
<Window.Resources>
<ticketOrders:TicketOrder x:Key="orderData" />
</Window.Resources>
<Grid>
...
```

此资源创建 TicketOrder 类的新实例。您可以在窗口 XAML 定义的其他位置使用键值 orderData 引用此实例。

- 4. 在 XAML 窗格中查找 customerReference 文本框的定义，并按此处所示的粗体进行修改，确保将文本框控件的闭合分隔符标签（/>) 替换为普通分隔符（>），并添加闭合 </TextBox> 标签：

```
<TextBox Height="23" HorizontalAlignment="Left" Margin="156,78,0,0"
 Name="customerReference" VerticalAlignment="Top" Width="205">
 <TextBox.Text>
 <Binding Source="{StaticResource orderData}"
 Path="CustomerReference" />
 </TextBox.Text>
 </TextBox>
```

此代码将此文本框 Text 属性中显示的数据绑定到 orderData 对象的 CustomerReference 属性中的值。如果用户更新窗体上 customerReference 文本框中的值，则新数据会自动复制到 orderData 对象。请记住，TicketOrder 类中的 CustomerReference 属性会检查用户是否实际指定了一个值。

- 5. 修改上一步中添加的绑定的定义，并按此处所示的粗体添加 Binding.ValidationRules 子元素：

```
<TextBox Height="23" HorizontalAlignment="Left" Margin="156,78,0,0"
 Name="customerReference" VerticalAlignment="Top" Width="205">
 <TextBox.Text>
 <Binding Source="{StaticResource orderData}"
 Path="CustomerReference">
 <Binding.ValidationRules>
 <ExceptionValidationRule />
 </Binding.ValidationRules>
 </Binding>
 </TextBox.Text>
 </TextBox>
```

绑定的 ValidationRules 元素使您能够指定应用程序在用户在此控件中输入数据时应执行的验证。ExceptionValidationRule 元素是一个内置规则，用于检查当此控件中的数据更改时应用程序引发的任何异常。如果检测到任何异常，它会突出显示该控件，以便用户可以看到输入存在问题。




- 6. 将等效的绑定和绑定规则添加到 eventList 组合框的 Text 属性，将其与 orderData 对象的 EventName 属性关联，如下面加粗所示：

```xml
<ComboBox Height="23" HorizontalAlignment="Left" Margin="156,29,0,0"
Name="eventList" VerticalAlignment="Top" Width="205" >
<ComboBox.Text>
<Binding Source="{StaticResource orderData}" Path="EventName" >
<Binding.ValidationRules>
<ExceptionValidationRule/>
</Binding.ValidationRules>
</Binding>
</ComboBox.Text>
</ComboBox>
```

- 7. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。

- 8. 当窗体出现时，在“文件”菜单上单击“购买”，但不输入任何数据。
将显示消息“正在为客户购买 0 张票，活动为：”。

- 9. 单击“确定”。

- 10. 在“票务订单”窗体上，从“事件”组合框中选择“小默德福节”，在 customerReference 文本框中键入 C1234，然后在“特权级别”组合框中选择“高级”。

不应发生任何值得注意的事情。

- 11. 单击 customerReference 文本框，删除您输入的参考编号，然后再次单击“特权级别”组合框。

这一次，customerReference 文本框带有红色边框高亮显示。当绑定尝试将用户输入的值复制到 TicketOrder 对象时，该值为空字符串，因此 CustomerReference 属性引发 ApplicationException 异常。在这种情况下，使用绑定的控件通过显示红色边框来指示已发生异常。

- 12. 在 customerReference 文本框中再次键入 C1234，然后单击“特权级别”组合框。

customerReference 文本框周围的红色框消失。

- 13. 再次删除 customerReference 文本框中的值。在“文件”菜单上，单击“购买”。

出人意料的是，customerReference 文本框周围没有出现红色边框。

- 14. 在消息框中，单击“确定”，然后单击“特权级别”组合框。

customerReference 文本框周围现在出现了红色边框。

- 15. 关闭窗体，然后返回到 Visual Studio 2010。

此时，您至少应该问自己两个问题：

- 窗体为什么不总能检测到用户是否忘记在文本框中输入值？答案是，验证仅在文本框失去焦点时发生。而这反过来仅在用户将焦点移动到窗体上的另一个控件时才会发生。菜单实际上不被视为窗体的一部分。（它们的处理方式不同。）当您选择菜单项时，您并没有移动到窗体上的另一个控件；因此，文本框尚未失去焦点。只有当您单击“特权级别”组合框（或其他控件）时，焦点才会移动并且验证才会发生。此外，customerReference 文本框和“事件”组合框最初为空。如果您在未选择或输入任何内容的情况下离开其中任何一个控件，则不会执行验证。只有在您选择或输入某内容然后将其删除时，验证才会运行。您将在本章后面解决这些问题。

- 我如何才能让窗体显示有意义的错误消息，而不仅仅是突出显示控件中的输入有问题？您可以捕获异常生成的消息，并在窗体上的其他位置显示它。您将在下一个练习中了解如何执行此操作。

下一个练习回答了这些问题。

## 添加样式以显示异常消息

- 1. 在显示 TicketForm.xaml 文件的“设计视图”窗口中，在 XAML 窗格中，将下面以粗体显示的样式添加到 Window.Resources 元素：

```xml
<Window.Resources>
    <t:TicketOrder:Customer x:Key="orderData" />
    <Style x:Key="errorStyle" TargetType="Control">
        <Style.Triggers>
            <Trigger Property="Validation.HasError" Value="True">
                <Setter Property="ToolTip"
                    Value="{Binding RelativeSource={x:Static RelativeSource.Self},
                    Path=(Validation.Errors)[0].ErrorContent}" />
            </Trigger>
        </Style.Triggers>
    </Style>
</Window.Resources>
```

此样式包含一个触发器，用于检测控件的 Validation.HasError 属性何时设置为 true。如果控件的绑定验证规则生成异常，则会发生这种情况。该触发器将当前控件的 ToolTip 属性设置为显示异常文本。此处显示的绑定语法的详细解释超出了本书的范围，但绑定源 {Binding RelativeSource={x:Static RelativeSource.Self} 是对当前控件的引用，而绑定路径 (Validation.Errors) [0].ErrorContent 将在此绑定源中找到的第一个异常消息与 ToolTip 属性相关联。（异常可能会引发进一步的异常，所有这些异常都会生成自己的消息。不过，第一条消息通常是最重要的。）

- 2. 将 errorStyle 样式应用到 eventList 和 customerReference 控件，如下面以粗体显示：

```xml
<ComboBox Style="{StaticResource errorStyle}" ... Name="eventList" ... >
    ...
</ComboBox>
<TextBox Style="{StaticResource errorStyle}" ... Name="customerReference" ... >
    ...
</TextBox>
```

- 3. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。

- 4. 当窗体出现时，在“事件”组合框中选择“小默德福节”，在 customerReference 文本框中键入 C1234，然后单击“特权级别”组合框。

- 5. 单击 customerReference 文本框，删除您输入的参考编号，然后再次单击“特权级别”组合框。

customerReference 文本框带有红色边框高亮显示。

注意 请确保您实际删除 foreName 文本框的内容，而不仅仅是用空格覆盖文本。

- 6. 将鼠标指针悬停在 customerReference 文本框上。应出现一个屏幕提示，显示消息“指定客户参考编号”，如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_549_0.png)

这是 TicketOrder 类中 CustomerReference 属性引发的 ApplicationException 异常的消息。

- 7. 关闭窗体，然后返回到 Visual Studio 2010。

仍有一些问题需要修复，但在您了解如何验证特权级别和票务数量并确保它们一致后，将再处理这些问题。

## 添加属性以验证特权级别和票务数量

- 1. 切换到显示 TicketOrder.cs 文件的“代码和文本编辑器”窗口。

- 2. 将下面以粗体显示的 PrivilegeLevel 枚举添加到 TicketOrder 类：

```csharp
enum PrivilegeLevel { Standard, Premium, Executive, PremiumExecutive }
class TicketOrder
{
    ...
}
```

您将使用此枚举来指定 TicketOrder 类中 PrivilegeLevel 属性的类型。

- 3. 将 privilegeLevel 和 numberOfTickets 私有字段添加到 TicketOrder 类，如下面以粗体显示：

```csharp
class TicketOrder
{
    private string eventName;
    private string customerReference;
    private PrivilegeLevel privilegeLevel;
    private short numberOfTickets;
    ...
}
```

- 4. 将私有 checkPrivilegeAndNumberOfTickets 布尔方法添加到 TicketOrder 类，如下面以粗体显示：

```csharp
class TicketOrder
{
    ...
    private bool checkPrivilegeAndNumberOfTickets(
        PrivilegeLevel proposedPrivilegeLevel,
        short proposedNumberOfTickets)
    {
        bool retVal = false;
        switch (proposedPrivilegeLevel)
        {
            case PrivilegeLevel.Standard:
                retVal = (proposedNumberOfTickets <= 2);
                break;
            case PrivilegeLevel.Premium:
                retVal = (proposedNumberOfTickets <= 4);
                break;
            case PrivilegeLevel.Executive:
                retVal = (proposedNumberOfTickets <= 8);
                break;
        }
    }
}
```





case PrivilegeLevel.PremiumExecutive:
    retVal = (proposedNumberOfTickets <= 10);
    break;
}
return retVal;
}

此方法检查 proposedPrivilegeLevel 和 proposedNumberOfTickets 参数中的值，并根据本章前面描述的业务规则对它们进行一致性测试。如果值一致，则此方法返回 true；否则，返回 false。

- 5. 将下一段所示的公共 PrivilegeLevel 和 NumberOfTickets 属性以粗体形式添加到 TicketOrder 类中。请注意，PrivilegeLevel 属性的类型是 PrivilegeLevel 枚举：

```
class Customer
{
    ...
    public PrivilegeLevel PrivilegeLevel
    {
        get { return this.privilegeLevel; }
        set
        {
            this.privilegeLevel = value;
            if ((this.checkPrivilegeAndNumberOfTickets(value, this.numberOfTickets))
            {
                throw new ApplicationException(
                "Privilege level too low for this number of tickets");
            }
        }
    }

    public short NumberOfTickets
    {
        get { return this.numberOfTickets; }
        set
        {
            this.numberOfTickets = value;
            if ((this.checkPrivilegeAndNumberOfTickets(this.privilegeLevel, value))
            throw new ApplicationException(
            "Too many tickets for this privilege level");
        }

        if (this.numberOfTickets <=0)
        {
            throw new ApplicationException(
            "You must buy at least one ticket");
        }
    }
}
```

这些属性的 set 访问器会调用 CheckPrivilegeAndNumberOfTickets 方法来验证 privilegeLevel 和 numberOfTickets 字段是否匹配，如果字段不匹配，则会引发异常。

此外，NumberOfTickets 属性的 set 访问器会验证用户是否指定了至少一张票。您不需要验证用户是否为 PrivilegeLevel 属性指定了值，因为它默认为 Standard（PrivilegeLevel 枚举中的第一个项）。

- 6. 将下一段所示的 ToString 方法以粗体形式添加到 TicketOrder 类中：

```
class TicketOrder
{
    ...
    public override string ToString()
    {
        string formattedString = String.Format("Event: {0}\tCustomer: {1}\tPrivilege:
        {2}\tTickets: {3}",
            this.eventName, this.customerReference,
            this.privilegeLevel.ToString(), this.numberOfTickets.ToString());
        return formattedString;
    }
}
```

您将使用此方法显示票务订单的详细信息，以验证数据是否正确。

下一步是将窗体上的 privilegeLevel 组合框和 numberOfTickets 滑块控件绑定到这些新属性。但是，如果您停下来思考片刻，就会意识到 PrivilegeLevel 属性存在一个小问题。您需要将窗体创建的 TicketOrder 对象的 PrivilegeLevel 属性绑定到 privilegeLevel 组合框的 Text 属性。Text 属性的类型是 string。PrivilegeLevel 属性的类型是 PrivilegeLevel（一个枚举）。为了使绑定正常工作，您必须在 string 和 PrivilegeLevel 值之间进行转换。幸运的是，借助 WPF 实现的绑定机制，您可以指定一个转换器类来执行此类操作。

> 注意 如果字符串值与枚举中每个元素的名称相同，WPF 绑定可以自动在枚举和字符串之间进行转换。在 Ticket Order 应用程序中，privilegeLevel 组合框中的前三项（Standard、Premium 和 Executive）直接对应 PrivilegeLevel 枚举中同名的元素。但是，组合框中的最后一项是 Premium Executive（带空格），而枚举中的相应元素名为 PremiumExecutive（不带空格）。WPF 绑定无法在这两个值之间进行转换，因此需要一个转换器类。

转换器方法位于必须实现 IValueConverter 接口的各自类中。该接口定义了两个方法：Convert，用于将提供绑定数据的类中的属性所使用的类型转换为窗体上显示的类型；ConvertBack，用于将窗体上显示的类型转换为类所需的类型。

## 创建转换器类和方法

- 1. 在 TicketOrder.cs 文件中，将以下 using 语句添加到文件顶部的列表中：

```
using System.Windows.Data;
```

IValueConverter 接口定义在此命名空间中。

- 2. 将下一段所示的 PrivilegeLevelConverter 类添加到文件末尾，位于 Customer 类之后：

```
[ValueConversion(typeof(string), typeof(PrivilegeLevel))]
public class PrivilegeLevelConverter : IValueConverter
{
}
```

类上方方括号中的文本是特性的一个示例。特性为类提供描述性元数据。ValueConversion 特性由诸如设计视图窗口中的 WPF 设计器等工具使用，以验证您在引用该类时是否正确应用了该类。ValueConversion 特性的参数指定窗体显示的值的类型（string）和类中相应属性的值的类型（PrivilegeLevel）。您将在本书后面的章节中看到更多特性示例。

- 3. 在 PrivilegeLevelConverter 类中，添加此处以粗体显示的 Convert 方法：

```
[ValueConversion(typeof(string), typeof(PrivilegeLevel))]
public class PrivilegeLevelConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter,
        System.Globalization.CultureInfo culture)
    {
        PrivilegeLevel privilegeLevel = (PrivilegeLevel)value;
        string convertedPrivilegeLevel = String.Empty;

        switch (privilegeLevel)
        {
            case PrivilegeLevel.Standard:
                convertedPrivilegeLevel = "Standard";
                break;

            case PrivilegeLevel.Premium:
                convertedPrivilegeLevel = "Premium";
                break;

            case PrivilegeLevel.Executive:
                convertedPrivilegeLevel = "Executive";
                break;

            case PrivilegeLevel.PremiumExecutive:
                convertedPrivilegeLevel = "Premium Executive";
                break;
        }
        return convertedPrivilegeLevel;
    }
}
```

Convert 方法的签名由 IValueConverter 接口定义。value 参数是您要从中转换的类中的值。（目前可以忽略其他参数。）此方法的返回值是绑定到窗体上属性的数据。在此示例中，Convert 方法将 PrivilegeLevel 值转换为字符串。请注意，value 参数作为 object 传入，因此在尝试使用它之前，需要将其强制转换为适当的类型。

- 4. 将下一段以粗体显示的 ConvertBack 方法添加到 PrivilegeLevelConverter 类中：

```
[ValueConversion(typeof(string), typeof(PrivilegeLevel))]
public class PrivilegeLevelConverter: IValueConverter
{
    ...
    public object ConvertBack(object value, Type targetType, object parameter,
        System.Globalization.CultureInfo culture)
    {
        PrivilegeLevel privilegeLevel = PrivilegeLevel.Standard;
        switch ((string)value)
        {
            case "Standard":
                privilegeLevel = PrivilegeLevel.Standard;
                break;
            case "Premium":
                privilegeLevel = PrivilegeLevel.Premium;
                break;
            case "Executive":
                privilegeLevel = PrivilegeLevel.Executive;
                break;
            case "Premium Executive":
                privilegeLevel = PrivilegeLevel.PremiumExecutive;
                break;
        }
        return privilegeLevel;
    }
}
```

ConvertBack 方法也是 IValueConverter 接口的一部分。在 ConvertBack 方法中，value 参数现在是来自窗体的值，您


正在转换回适合该类的适当类型的值。在此示例中，ConvertBack 方法将数据从字符串（在组合框的 Text 属性中显示）转换为相应的 Title 值。

- 5. 在“生成”菜单上，单击“生成解决方案”。验证解决方案是否正确编译，如有必要，更正任何错误并重新生成解决方案。

将窗体上的组合框和滑块控件绑定到 TicketOrder 类中的属性。

- 1. 返回显示 TicketForm.xaml 文件的设计视图窗口。

- 2. 在 XAML 窗格中，将 PrivilegeLevelConverter 对象作为资源添加到窗口，并指定键值为 privilegeLevelConverter，如下面的粗体所示：

```
<Window.Resources>
    <ticketOrder:TicketOrder x:Key="orderData" />
    <ticketOrder:PrivilegeLevelConverter x:Key="privilegeLevelConverter" />
</Window.Resources>
```

- 3. 找到 privilegeLevel 组合框控件的定义，并使用 errorStyle 样式对控件进行样式设置。在组合框项列表之后，添加下面所示的粗体 XAML 代码，以将组合框的 Text 属性绑定到 orderData 对象中的 Title 属性，并将 titleConverter 资源指定为提供转换器方法的对象：

```
<ComboBox Style="{StaticResource errorStyle}" ... Name="privilegeLevel" ...>
    <ComboBox.Text>
        <Binding Source="{StaticResource orderData}" Path="PrivilegeLevel"
            Converter="{StaticResource privilegeLevelConverter}" >
            <Binding.ValidationRules>
                <ExceptionValidationRule />
            </Binding.ValidationRules>
        </Binding>
    </ComboBox.Text>
    ...
</ComboBox>
```

- 4. 修改 numberOfTickets 滑块控件的定义。应用 errorStyle 样式，并将 Value 属性绑定到 orderData 对象的 NumberOfTickets 属性，如下面的粗体所示：

```
<Slider Style="{StaticResource errorStyle}" Height="22"
HorizontalAlignment="Left" Margin="156,171,0,0", Name="numberOfTickets"
VerticalAlignment="Top" Width="205" SmallChange="1"
TickPlacement="BottomRight" Maximum="10" IsSnapToTickEnabled="True" >
    <Slider.Value>
        <Binding Source="{StaticResource orderData}" Path="NumberOfTickets">
            <Binding.ValidationRules>
                <ExceptionValidationRule />
            </Binding.ValidationRules>
        </Binding>
    </Slider.Value>
</Slider>
```

- 5. 在“视图”菜单上，单击 **代码** 以切换到显示 TicketForm.xaml.cs 文件的 **代码和文本编辑器** 窗口。

- 6. 更改 `purchaseTickets_Click` 方法中的代码，如下面的粗体所示：

```
private void purchaseTickets_Click(object sender, RoutedEventArgs e)
{
    Binding ticketOrderBinding =
        BindingOperations.GetBinding(PrivilegeLevel, ComboBox.TextProperty);
    TicketOrder ticketOrder = ticketOrderBinding.Source as TicketOrder;
    MessageBox.Show(ticketOrder.ToString(), "Purchased");
}
```

此代码在消息框中显示订单的详细信息。（它仍然不会实际将票据订单保存到任何位置。）`BindingOperations` 类的静态 `GetBinding` 方法返回对指定属性绑定的对象的引用。在此示例中，`GetBinding` 方法检索绑定到标题组合框 `Text` 属性的对象。这应该是 `orderData` 资源所引用的同一对象。事实上，代码可以查询 `eventList`、`customerReference`、`privilegeLevel` 或 `numberOfTickets` 控件的任何绑定属性来检索相同的引用。该引用作为 `Binding` 对象返回。然后，代码在显示其详细信息之前将此 `Binding` 对象强制转换为 `TicketOrder` 对象。

现在可以再次运行应用程序，查看验证的执行情况。

## 运行应用程序并测试验证

- 1. 在 **调试** 菜单上，单击 **启动但不调试** 以生成并运行应用程序。

- 2. 在 **特权级别** 组合框中，单击 **高级**。

- 3. 将 **票数** 滑块设置为 5。

`TicketOrder` 类中的 `CheckPrivilegeAndNumberOfTickets` 方法生成一个异常，因为特权级别和票数不匹配。**票数** 滑块带有红色边框突出显示。将鼠标指针放在 **票数** 滑块上，并验证屏幕提示文本“此特权级别的票数过多”是否出现。

- 4. 在 **特权级别** 组合框中，单击 **执行级**。

尽管特权级别现在足以让客户订购 5 张票，但滑块仍然保持突出显示。

- 5. 将 **票数** 滑块设置为 6。

验证红色突出显示是否消失。验证仅在更改控件中的值时发生，而不是在更改其他控件的值时发生。

- 6. 在特权级别组合框中，单击 **标准**。

组合框被突出显示。如果将鼠标光标悬停在组合框上，它应显示消息“票数的特权级别过低”。

- 7. 将票数滑块设置为 5。

滑块控件现在也被突出显示。

- 8. 在“文件”菜单上，单击“购买”。

将出现一个消息框，显示订单的特权级别（标准）和票数（5）：此外，事件和客户参考均为空白。尽管窗体包含错误和缺失的数据，您仍然可以进行购买！

- 9. 单击“确定”，然后在 customerReference 文本框中键入 C1234，但不要单击此文本框以外的位置。

- 10. 在“文件”菜单上，再次单击“购买”。

消息框不包含客户参考。这是因为窗体上的 customerReference 文本框未失去焦点。请记住，如前所述，文本框的数据绑定验证仅在用户单击窗体上的另一个控件时才发生。数据本身也是如此：默认情况下，仅当文本框失去焦点时，数据才会复制到 orderData 对象。事实上，正是将数据从窗体复制到 orderData 对象的操作触发了验证。

- 11. 单击“确定”，然后单击事件组合框并选择 Little Mudford Festival。

- 12. 在“文件”菜单上，单击“购买”。

这次，消息框显示窗体中的所有详细信息。

- 13. 单击“确定”，关闭应用程序，然后返回到 Visual Studio 2010。

从本练习可以看出，尽管验证成功交叉检查了特权级别和票数控件，但在应用程序可用之前，仍有更多工作要做。

## 更改验证发生的时间点

该应用程序的问题是验证发生的时间不正确、应用不一致，并且实际上无法防止用户提供不一致的数据。您只需要一种处理验证的替代方法。解决方案是仅在用户尝试购买时检查用户的输入。这样，您可以确保用户已完成所有数据的输入并且数据是一致的。如果有任何问题，您可以显示错误消息，并在问题更正之前防止使用数据。在以下练习中，您将修改应用程序，将验证推迟到用户尝试购买票据时。

## 显式验证数据

- 1. 返回显示 TicketForm.xaml 的设计视图窗口。在 XAML 窗格中，修改 privilegeLevel 组合框的绑定，并将 UpdateSourceTrigger 属性设置为“Explicit”，如下面的粗体所示：

```
<ComboBox ... Name="privilegeLevel" ... >
    ...
    <ComboBox.Text>
        <Binding Source="{StaticResource orderData}" Path="PrivilegeLevel"
            Converter="{StaticResource privilegeLevelConverter}">
        UpdateSourceTrigger="Explicit" >
        </Binding>
    </ComboBox.Text>
</ComboBox>
```

UpdateSourceTrigger 属性控制用户输入的信息何时发送回底层 TicketOrder 对象并进行验证。将此属性设置为“Explicit”会推迟此同步，直到应用程序使用代码显式执行它为止。

- 2. 修改 eventList、customerReference 和 numberOfTickets 控件的绑定，以将 UpdateSourceTrigger 属性设置为“Explicit”：

```
<ComboBox ... Name="eventList" ... >
    <ComboBox.Text>
        <Binding Source="{StaticResource orderData}" Path="EventName"
            UpdateSourceTrigger="Explicit" >
        </Binding>
    </ComboBox.Text>
</ComboBox>
...
```

```
<TextBox ... Name="customerReference" ... >
    <TextBox.Text>
        <Binding Source="{StaticResource orderData}" Path="CustomerReference"
            UpdateSourceTrigger="Explicit" >
        </Binding>
    </TextBox.Text>
</TextBox>
...
```

```
<Slider ... Name="numberOfTickets" ... >
    <Slider.Value>
        <Binding Source="{StaticResource orderData}" Path="NumberOfTickets"
            UpdateSourceTrigger="Explicit" >
```




- 3. 在“代码和文本编辑器”窗口中显示 TicketForm.xaml.cs 文件。在 purchaseTickets_Click 方法中，将接下来以粗体显示的语句添加到方法的开头：

```
private void purchaseTickets_Click(object sender, RoutedEventArgs e)
{
    BindingExpression eventBe =
        eventList.GetBindingExpression(ComboBox.TextProperty);
    BindingExpression customerReferenceBe =
        customerReference.GetBindingExpression(TextBox.TextProperty);
    BindingExpression privilegeLevelBe =
        privilegeLevel.GetBindingExpression(ComboBox.TextProperty);
    BindingExpression numberOfTicketsBe =
        numberOfTickets.GetBindingExpression(Slider.ValueProperty);
}
```

这些语句为四个控件中的每一个创建带有绑定验证规则的 BindingExpression 对象。您将在下一步使用这些对象，将窗体上的值传播到 TicketOrder 对象并触发验证规则。

- 4. 将接下来以粗体显示的语句添加到 purchaseTickets_Click 方法中，位于您在上一步中添加的代码之后：

```
private void purchaseTickets_Click(object sender, RoutedEventArgs e)
{
    ...
    eventBe.UpdateSource();
    customerReferenceBe.UpdateSource();
    privilegeLevelBe.UpdateSource();
    numberOfTicketsBe.UpdateSource();
    ...
}
```

BindingExpression 类的 UpdateSource 方法将对象中的数据与通过绑定引用该对象的控件同步。它将窗体上控件的绑定属性中的值发送回 TicketOrder 对象。发生这种情况时，数据也会被验证。

您在此步骤中添加的语句使用用户在窗体上输入的值更新 TicketOrder 对象中的属性，并在执行此操作时验证数据。BindingExpression 类提供一个名为 HasError 的属性，用于指示 UpdateSource 方法是否成功或是否导致异常。

- 5. 将接下来以粗体显示的代码添加到 `purchaseTickets_Click` 方法中，以测试每个 `BindingExpression` 对象的 `HasError` 属性，并在验证失败时显示消息。将显示客户详细信息的原始代码移动到 `if` 语句的 `else` 部分。

```
private void purchaseTickets_Click(object sender, RoutedEventArgs e)
{
    ...
    if (eventBe.HasError || customerReferenceBe.HasError ||
        privilegeLevelBe.HasError || numberOfTicketsBe.HasError)
    {
        MessageBox.Show("Please correct errors", "Purchase aborted");
    }
    else
    {
        Binding ticketOrderBinding =
            BindingOperations.GetBinding(privilegeLevel, ComboBox.TextProperty);
        TicketOrder ticketOrder = ticketOrderBinding.Source as TicketOrder;
        MessageBox.Show(ticketOrder.ToString(), "Purchased");
    }
}
```

## 再次测试应用程序

- 1. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

- 2. 当“订票”窗体出现时，在“文件”菜单上单击“购买”。
  验证是否出现带有文本“请更正错误”的“购买中止”消息框，并且“事件”、“客户参考”和“票数”控件已突出显示。

> 注意 特权级别未突出显示，因为它默认为标准，如前一章所述。

- 3. 单击“确定”并返回到“订票”窗体。依次将鼠标光标悬停在每个突出显示的控件上，并验证基础 TicketOrder 对象中每个属性的 ApplicationException 异常抛出的消息是否作为工具提示出现。

- 4. 在“事件”组合框中选择“Little Mudford Festival”。在“客户参考”文本框中键入 C1234。在“特权级别”组合框中选择“Premium”。将“票数”滑块设置为 8，然后在“文件”菜单上单击“购买”。
  验证“购买中止”消息框再次出现，但这次只有“票数”滑块被突出显示。

- 5. 单击“确定”，并将鼠标光标悬停在“票数”控件上。
  验证工具提示是否显示消息“此特权级别的票数过多”。

- 6. 在“特权级别”组合框中选择“Premium Executive”，然后在“文件”菜单上单击“购买”。

验证现在是否出现显示文本“事件: Little Mudford Festival 客户: C1234 特权: PremiumExecutive 票数: 8”的“已购买”消息框，并且窗体上没有任何控件被突出显示。数据现在已完整且一致。

- 7. 尝试其他值的组合，并验证验证是否按预期工作。完成后，关闭窗体并返回到 Visual Studio。

在本章中，您了解了如何使用数据绑定提供的默认异常验证规则处理来执行基本验证。如果您想执行更复杂的检查，还学习了如何定义自己的自定义验证规则。

- - 如果要继续学习下一章，请保持 Visual Studio 2010 运行，并转到第 25 章。
- - 如果要立即退出 Visual Studio 2010，请在“文件”菜单上单击“退出”。如果出现“保存”对话框，请单击“是”并保存项目。

## 第 24 章快速参考

| To | Do this |
| --- | --- |
| 使用数据绑定将窗体上控件的属性绑定到同一窗体上另一个控件的属性 | 在控件属性的 XAML 代码中，创建绑定。使用 ElementName 标记引用包含要绑定到的属性的控件，并使用 Path 标记引用要绑定到的属性。例如：<br><TextBox ...><br>&nbsp;&nbsp;<TextBox.Text><br>&nbsp;&nbsp;&nbsp;&nbsp;<Binding ElementName="numberOfTickets" Path="Value" /><br>&nbsp;&nbsp;</TextBox.Text><br></TextBox> |
| 使用数据绑定将窗体上控件的属性绑定到对象的属性 | 在控件属性的 XAML 代码中，指定绑定源，标识对象以及对象中要绑定到的属性的名称。例如：<br><TextBox ...><br>&nbsp;&nbsp;<TextBox.Text><br>&nbsp;&nbsp;&nbsp;&nbsp;<Binding Source="{StaticResource orderData}" Path="ForeName" /><br>&nbsp;&nbsp;</TextBox.Text><br></TextBox> |
| 启用数据绑定以验证用户输入的数据 | 将 Binding.ValidationRules 元素作为绑定的一部分指定。例如：<Binding Source="{StaticResource orderData}" Path="Forename" > <Binding.ValidationRules> <ExceptionValidationRule/> </Binding.ValidationRules> </Binding> |
| 以非侵入式方式显示错误信息 | 定义一个样式，用于检测控件 Validation.HasError 属性的变化，然后将控件的 ToolTip 属性设置为异常返回的消息。将此样式应用于所有需要验证的控件。例如：<Style x:Key="errorStyle" TargetType="Control"> <Style.Triggers> <Trigger Property="Validation.HasError" Value="True"> <Setter Property="ToolTip" Value="{Binding RelativeSource= {x:Static RelativeSource.Self}, Path=(Validation.Errors)[0].ErrorContent}" /> </Trigger> </Style.Triggers> </Style> |
| 在程序控制下验证窗体上的所有控件，而不是在用户在控件之间移动时验证 | 在绑定的 XAML 代码中，将绑定的 UpdateSourceTrigger 属性设置为 'Explicit'，以推迟验证直到应用程序请求它。要验证所有控件的数据，请为每个控件的每个绑定属性创建一个 BindingExpression 对象并调用 UpdateSource 方法。检查每个 BindingExpression 对象的 HasError 属性。如果该属性为 true，则验证失败。 |

# 第 V 部分

## 管理数据

- 在本部分中：
- 查询数据库中的信息 ........................ 535
- 使用实体框架和数据绑定显示和编辑数据........................ 565

## 查询数据库中的信息

完成本章后，您将能够：

- 使用 Microsoft ADO.NET 从 Microsoft SQL Server 数据库获取并显示数据。
- 定义用于保存从数据库检索的数据的实体类。
- 使用 LINQ to SQL 查询数据库并填充实体类的实例。
- 创建自定义 DataContext 类以类型安全的方式访问数据库。

在本书第 IV 部分“生成 Windows Presentation Foundation 应用程序”中，您学习了如何使用 Microsoft Visual C# 生成用户界面并展示和验证信息。在第 V 部分，您将学习如何使用 Microsoft Visual Studio 2010 和 Microsoft .NET Framework 中提供的数据访问功能来管理数据。本书这一部分的章节介绍了 ADO.NET，这是一组专门设计用于简化编写使用数据库的应用程序的对象库。在本章中，您还将学习如何使用 LINQ to SQL（基于 ADO.NET 的 LINQ 扩展，专为从数据库检索数据而设计）来查询数据。在第 26 章“使用实体框架和数据绑定显示和编辑数据”中，您将了解有关使用 ADO.NET 和 LINQ to SQL 更新数据的更多信息。

> **重要** 若要执行本章中的练习，必须已安装 Microsoft SQL Server 2008 Express。此软件随 Microsoft Visual Studio 2010 和 Visual C# 2010 Express 的零售 DVD 提供，且默认已安装。

> **重要** 建议使用具有管理员权限的帐户来执行本章及本书其余部分中的练习。

### 使用 ADO.NET 查询数据库

ADO.NET 类库包含一个全面的框架，用于构建需要检索和更新关系数据库中保存的数据的应用程序。ADO.NET 定义的模型基于数据提供程序的概念。每个数据库管理系统（例如 SQL Server、Oracle、IBM DB2 等）都有自己的数据提供程序，用于实现连接到数据库、发出查询和更新数据的机制的抽象。通过使用这些抽象，您可以编写可移植代码，该代码独立于 the



底层数据库管理系统。在本章中，您将连接到由 SQL Server 2008 Express 管理的数据库，但您将学习的技术在使用不同的数据库管理系统时同样适用。

## 北风数据库

北风贸易公司是一家虚构公司，销售名称奇特的食品。北风数据库包含多个表，其中存储了关于北风贸易公司销售的商品、其销售对象的客户、客户下达的订单、北风贸易公司用于进货转售的供应商、其用于向客户发货的承运商以及为北风贸易公司工作的员工等信息。下图显示了北风数据库中的所有表及其相互关系。本章中您将使用的表是 Orders 和 Products。

![](img/463ad6792591f4a313df4fe3bda5f9d3_566_0.png)

## 创建数据库

在继续之前，您需要创建北风数据库。

### 创建北风数据库

- 1. 在 Windows“开始”菜单上，单击“所有程序”，单击“附件”，右键单击“命令提示符”，然后单击“以管理员身份运行”。

如果您使用拥有管理员权限的帐户登录，则在“用户帐户控制”对话框中，单击“是”。

如果您使用不具有管理员权限的帐户登录，则在“用户帐户控制”对话框中输入管理员密码，然后单击“是”。

命令提示符窗口将以管理员身份出现。

- 2. 在命令提示符窗口中，键入以下命令：

```
sqlcmd -S .\SQLEXPRESS -E
```

此命令启动 sqlcmd 实用程序以连接到本地 SQL Server 2008 Express 实例。应出现“1>”提示符。

> **提示** 在尝试运行 sqlcmd 实用程序之前，请确保 SQL Server 2008 Express 正在运行。（默认情况下，它设置为自动启动。如果在执行 sqlcmd 命令时未启动，您将只会收到一条错误消息。）您可以使用 Microsoft SQL Server 2008 程序组中 Configuration Tools 文件夹内提供的 SQL 配置管理器工具来检查 SQL Server 2008 Express 的状态，并在必要时将其启动。

- 3. 在 1> 提示符处，键入包含方括号的以下命令，然后按 Enter。将 computer 替换为计算机名称，将 login 替换为用于登录 Windows 的帐户名称。

```
CREATE LOGIN [computer\login] FROM WINDOWS
```

```
A “2>” prompt should appear.
```

- 4. 在 2> 提示符处，键入 GO 然后按 Enter。

SQL Server 将尝试为您的用户帐户创建登录名，以便您可以创建北风数据库。如果命令成功，则“1>”提示符应重新出现。如果命令显示消息“The server principal ‘computer\login’ already exists.”，则您已有 SQL Server 登录名，可以忽略该消息。如果命令显示任何其他消息，请检查 computer 和 login 是否指定了正确的值，并重复步骤 3 和 4。

- 5. 在 1> 提示符处，键入以下命令然后按 Enter（与之前一样，将 computer 替换为计算机名称，将 login 替换为用于登录 Windows 的帐户名称）：

```
GRANT CREATE DATABASE TO [computer\login]
```

- 6. 在 2> 提示符处，键入 GO 然后按 Enter。

- 7. 在 1> 提示符处，键入 EXIT 然后按 Enter。

此命令退出 sqlcmd 实用程序，并返回到 Windows 命令提示符。

- 8. 关闭命令提示符窗口。

- 9. 在 Windows“开始”菜单上，单击“所有程序”，单击“附件”，然后单击“命令提示符”。

此操作将使用您自己的凭据（而非管理员凭据）打开命令提示符窗口。

- 10. 在命令提示符窗口中，键入以下命令以转到“文档”文件夹下的 \Microsoft Press\Visual C# Step By Step\Chapter 25 文件夹。将 Name 替换为您的用户名。

```
cd "\Users\Name\Documents\Microsoft Press\Visual C# Step By Step\Chapter 25"
```

- 11. 在命令提示符窗口中，键入以下命令：

```
sqlcmd -S .\SQLEXPRESS -E -i instnwnd.sql
```

此命令使用 sqlcmd 实用程序运行 instnwnd.sql 脚本。该脚本包含创建北风贸易公司数据库及其中表的 SQL 命令，并用一些示例数据填充它们。

- 12. 脚本运行完成后，关闭命令提示符窗口。

> **注意** 如果需要重置北风贸易公司数据库，可以随时运行步骤 11 中执行的命令。instnwnd.sql 脚本会在数据库存在时自动将其删除，然后重新生成。有关详细信息，请参见第 26 章。

## 使用 ADO.NET 查询订单信息

在接下来的一组练习中，您将编写代码以访问北风数据库并在简单的控制台应用程序中显示信息。练习的目的是帮助您更多地了解 ADO.NET 并理解其实现的对象模型。在后续练习中，您将使用 LINQ to SQL 查询数据库。在第 26 章中，您将了解如何使用 Visual Studio 2010 包含的向导生成代码，这些代码可以检索和更新数据，并在 Windows Presentation Foundation (WPF) 应用程序中以图形方式显示数据。

您将要创建的第一个应用程序将生成一份简单报告，显示有关客户订单的信息。程序将提示用户输入客户 ID，然后显示该客户的订单。

## 连接到数据库

- 1. 如果 Visual Studio 2010 未运行，请启动它。

- 2. 使用“控制台应用程序”模板创建名为 ReportOrders 的新项目。将其保存在“文档”文件夹下的 \Microsoft Press\Visual C# Step By Step\Chapter 25 文件夹中。

注意 请记住，如果您使用的是 Visual C# 2010 Express，可以在使用“文件”菜单上的“保存 ReportOrders”时指定保存项目的位置。

- 3. 在“解决方案资源管理器”中，右键单击文件 Program.cs 并将其重命名为 Report.cs。在 Microsoft Visual Studio 消息中，单击“是”以将 Program 类的所有引用更改为 Report。

- 4. 在“代码和文本编辑器”窗口中，将以下 using 语句添加到 Report.cs 文件顶部的列表中：

```
using System.Data;
using System.Data.SqlClient;
```

System.Data 命名空间包含 ADO.NET 使用的许多类型。System.Data.SqlClient 命名空间包含 ADO.NET 的 SQL Server 数据提供程序类。这些类是 ADO.NET 类的专用版本，针对使用 SQL Server 进行了优化。

- 5. 在 Report 类的 Main 方法中，添加以粗体显示的以下语句，该语句创建一个 SqlConnection 对象：

```
static void Main(string[] args)
{
    SqlConnection dataConnection = new SqlConnection();
}
```

SqlConnection 是名为 Connection 的 ADO.NET 类的子类。它旨在处理与 SQL Server 数据库的连接。

- 6. 在变量声明之后，将如下粗体所示的 try/catch 块添加到 Main 方法中。您将为访问数据库而编写的所有代码都放在此块的 try 部分中。在 catch 块中，添加一个简单的处理程序来捕获 SqlException 异常。

```
static void Main(string[] args)
{
    ...
    try
    {
        // You will add your code here in a moment
    }
    catch (SqlException e)
    {
        Console.WriteLine("Error accessing the database: {0}", e.Message);
    }
}
```

如果在访问 SQL Server 数据库时发生错误，则会引发 SqlException。

- 7. 将 try 块中的注释替换为此处粗体显示的代码：

```
try
{
    SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder();
    builder.DataSource = ".\\SQLEXPRESS";
    builder.InitialCatalog = "Northwind";
    builder.IntegratedSecurity = true;
    dataConnection.ConnectionString = builder.ConnectionString;
}
```

要连接到 SQL Server 数据库，必须构建一个连接字符串，该字符串指定要连接的数据库、托管该数据库的 SQL Server 实例以及应用程序如何向 SQL Server 标识自身为数据库的有效用户。执行此操作的最简单方法是使用 SqlConnectionStringBuilder 对象。SqlConnectionStringBuilder 类为连接字符串的每个元素公开属性。然后，您可以从 ConnectionString 属性读取一个完整的连接字符串，该字符串将所有这些元素以正确格式组合在一起。

此代码使用 SqlConnectionStringBuilder 对象为访问运行在计算机上的 SQL Server Express 实例上的北风数据库构建连接字符串。该代码指定连接将使用 Windows 身份验证连接到数据库。这是首选的访问方法，因为您无需提示用户输入任何形式的用户名或密码，也不会被诱惑将用户名和密码硬编码到应用程序中。

连接字符串存储在 SqlConnection 对象的 ConnectionString 属性中，您将在下一步中使用它。

您还可以使用 SqlConnectionStringBuilder 类在连接字符串中编码许多其他元素——此示例中显示的属性是一个最小但足够的集合。有关详细信息，请参见随 Visual Studio 2010 提供的文档。

- 8. 将以下粗体显示的语句添加到 try 块中的代码：

```
try
{
    ...
    dataConnection.Open();
}
```

此语句使用 dataConnection 对象的 ConnectionString 属性指定的连接字符串打开到数据库的连接。如果连接成功，您可以使用 dataConnection 对象执行数据库命令和查询。如果连接不成功，该语句将引发 SqlException 异常。





## 使用 SQL Server 身份验证

Windows 身份验证适用于对所有属于 Windows 域的用户进行身份验证。但是，访问数据库的用户可能没有 Windows 帐户的情况——例如，如果您正在构建一个旨在通过 Internet 供远程用户访问的应用程序。在这些情况下，您可以改用 User ID 和 Password 参数，如下所示：

```
string userName = ...;
string password = ...;
// Prompt the user for his name and password, and fill these variables

string connString = String.Format(
    "User ID={0};Password={1};Initial Catalog=Northwind;" +
    "Data Source=YourComputer\\SQLExpress", userName, password);

myConnection.ConnectionString = connString;
```

此时，我应该提醒您一句：切勿将用户名和密码硬编码到应用程序中。任何人只要获得源代码副本（或对编译后的代码进行逆向工程），都可以看到这些信息，这也就使安全性的整个意义荡然无存。

下一步是提示用户输入客户 ID，然后查询数据库以查找该客户的所有订单。

## 查询 Orders 表

- 1. 将此处以粗体显示的语句添加到 dataConnection.Open(); 语句之后的 try 块中：

```
try
{
    ...
    Console.Write("Please enter a customer ID (5 characters): ");
    string customerId = Console.ReadLine();
}
```

这些语句提示用户输入客户 ID，并在字符串变量 customerId 中读取用户的响应。

- 2. 在您刚刚输入的代码之后，键入此处以粗体显示的以下语句：

```
try
{
    ...
    SqlCommand dataCommand = new SqlCommand();
    dataCommand.Connection = dataConnection;
    dataCommand.CommandType = CommandType.Text;
    dataCommand.CommandText =
        "SELECT OrderID, OrderDate, ShippedDate, ShipName, ShipAddress, " +
        "ShipCity, ShipCountry " +
        "FROM Orders WHERE CustomerID = @CustomerIDParam";
}
```

第一条语句创建一个 SqlCommand 对象。与 SqlConnection 类似，这是专为针对 SQL Server 数据库执行查询而设计的 ADO.NET 类 Command 的专用版本。ADO.NET Command 对象用于针对数据源执行命令。对于关系数据库，命令的文本是一条 SQL 语句。

第二行代码将 SqlCommand 对象的 Connection 属性设置为您在前一个练习中打开的数据库连接。接下来的两条语句指定 SqlCommand 对象包含 SQL 语句的文本（您也可以指定存储过程的名称或数据库中单个表的名称），并使用从 Orders 表检索具有指定 CustomerID 的所有订单信息的 SQL SELECT 语句填充 CommandText 属性。文本 @CustomerIDParam 是 SQL 参数的占位符。（@ 符号向数据提供程序指示这是一个参数，而不是数据库中列的名称。）CustomerID 的值将在下一步作为 SqlParameter 对象传递。

- 3. 将此处以粗体显示的以下语句添加到 try 块中，位于您在上一步中输入的代码之后：

```
try
{
    ...
    SqlParameter param = new SqlParameter("@CustomerIDParam", SqlDbType.Char, 5);
    param.Value = customerId;
    dataCommand.Parameters.Add(param);
}
```

这些语句创建一个 SqlParameter 对象，在执行 SqlCommand 对象时可以用它替换 @CustomerIDParam。该参数被标记为数据库 Char 类型（SQL Server 中固定长度字符串的等效类型），并且此字符串的长度指定为 5 个字符。SqlParameter 使用 customerId 变量中用户输入的字符串填充，然后添加到 SqlCommand 的 Parameter 集合中。当 SQL Server 运行此命令时，它将检查命令的 Parameters 集合中是否有一个名为 @CustomerIDParam 的参数，然后将此参数的值替换到 SQL 语句的文本中。

### 重要

如果您是构建数据库应用程序的新手，可能会想知道为什么代码要创建一个 SqlParameter 对象，而不只是构建一个简单的 SQL 语句来嵌入 customerId 变量的值，如下所示：

```
dataCommand.CommandText =
"SELECT OrderID, OrderDate, ShippedDate, ShipName, ShipAddress, " +
"ShipCity, ShipCountry " +
"FROM Orders WHERE CustomerID = " + customerId + "";
```

这种方法是非常糟糕的做法，因为它会使您的应用程序易受 SQL 注入攻击。请勿在生产应用程序中编写此类代码。有关什么是 SQL 注入攻击及其危险性的描述，请参阅 SQL Server 联机丛书中的 SQL 注入主题，网址为 http://msdn2.microsoft.com/en-us/library/ms161953.aspx。

- 4. 在您刚刚输入的代码之后，添加此处以粗体显示的以下语句：

```
try
{
    ...
    Console.WriteLine("About to find orders for customer {0}\n", customerId);
    SqlDataReader dataReader = dataCommand.ExecuteReader();
}
```

SqlCommand 对象的 ExecuteReader 方法构建一个 SqlDataReader 对象，您可以使用它来获取 SQL 语句标识的行。SqlDataReader 类提供了从 SQL Server 检索数据的最快机制（速度取决于您的网络）。

下一项任务是遍历所有订单（如果有的话）并显示它们。

## 获取数据并显示订单

- 1. 在 Report.cs 文件中，在创建 SqlDataReader 对象的语句之后，添加此处以粗体显示的 while 循环：

```
try
{
    ...
    while (dataReader.Read())
    { // Code to display the current row
    }
}
```

SqlDataReader 类的 Read 方法从数据库中获取下一行。如果成功检索到另一行，则返回 true；否则返回 false，通常是因为没有更多行了。您刚刚输入的 while 循环会不断从 dataReader 变量中读取行，直到没有更多行可用为止。

- 2. 将此处以粗体显示的语句添加到您在上一步中创建的 while 循环体中：

```
while (dataReader.Read())
{
    int orderId = dataReader.GetInt32(0);
    DateTime orderDate = dataReader.GetDateTime(1);
    DateTime shipDate = dataReader.GetDateTime(2);
    string shipName = dataReader.GetString(3);
    string shipAddress = dataReader.GetString(4);
    string shipCity = dataReader.GetString(5);
    string shipCountry = dataReader.GetString(6);
    Console.WriteLine(
        "Order: {0}\nPlaced: {1}\nShipped: {2}\n"
        "To Address: {3}\n{4}\n{5}\n{6}\n{7}\n",
        orderId, orderDate,
        shipDate, shipName, shipAddress, shipCity, shipCountry);
}
```

这段代码展示了如何使用 SqlDataReader 对象从数据库中读取数据。SqlDataReader 对象包含从数据库中检索到的最新行。您可以使用 GetXXX 方法提取行中每个列的信息——每种常见数据类型都有一个 GetXXX 方法。例如，要读取 int 值，请使用 GetInt32 方法；要读取字符串，请使用 GetString 方法；您可能可以猜到如何读取 DateTime 值。GetXXX 方法接受一个指示要读取哪个列的参数：0 是第一列，1 是第二列，依此类推。前面的代码从当前 Orders 行中读取各个列，将值存储在一组变量中，然后打印出这些变量的值。

## 消防水带光标

多用户数据库应用程序的主要缺点之一是数据被锁定。不幸的是，应用程序从数据库检索行并保持这些行被锁定，以防止另一用户在应用程序使用数据时更改数据，这种情况很常见。在某些极端情况下，应用程序甚至可以阻止其他用户读取它锁定的数据。如果应用程序检索大量行，它将锁定表的很大一部分。如果有许多用户同时运行同一应用程序，他们最终可能会互相等待释放锁，这会导致运行缓慢且令人沮丧的局面。

SqlDataReader 类的设计旨在消除这一缺点。它一次获取一行，并在检索行后不保留对该行的任何锁。它非常适合提高应用程序的并发性。SqlDataReader 类有时被称为消防水带光标，因为它以尽可能快的速度输出数据。（术语 cursor 是首字母缩写，代表“当前行集”。）





使用完数据库后，关闭连接并释放正在使用的任何资源是良好的做法。

## 断开数据库连接并测试应用程序

- 1. 在 try 块的 while 循环后添加下一行所示的**粗体**语句：

```
try
{
    ...
    while(dataReader.Read())
    {
        ...
    }
    dataReader.Close();
}
```

此语句关闭 SqlDataReader 对象。使用完 SqlDataReader 对象后应始终将其关闭，因为在关闭之前，无法使用当前的 SqlConnection 对象运行更多命令。即使接下来的操作只是关闭 SqlConnection，这样做也被视为良好的做法。

> **注意** 如果使用 SQL Server 2008 激活多个活动结果集 (MARS)，则可以针对同一 SqlConnection 对象打开多个 SqlDataReader 对象并处理多组数据。MARS 默认处于禁用状态。要了解有关 MARS 以及如何激活和使用它的更多信息，请参阅 SQL Server 2008 联机丛书。

- 2. 在 catch 块之后添加以下 finally 块：

```
catch(SqlException e)
{
    ...
}
finally
{
    dataConnection.Close();
}
```

数据库连接是稀缺资源。需要确保在使用完它们后将其关闭。将此语句放在 finally 块中可保证即使发生异常，SqlConnection 也会被关闭；请记住，finally 块中的代码将在 catch 处理程序完成后执行。

提示 使用 finally 块的替代方法是将创建 SqlConnection 对象的代码包装在 using 语句中，如下面的代码所示。在 using 语句定义的块结束时，SqlConnection 对象会自动关闭，即使发生异常也是如此：

```
using (SqlConnection dataConnection = new SqlConnection())
{
    try
    {
        SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder();
        ...
    }
    catch (SqlException e)
    {
        Console.WriteLine("Error accessing the database: {0}", e.Message);
    }
}
```

- 3. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

- 4. 在客户 ID 提示符处，键入客户 ID VINET，然后按 Enter。

SQL SELECT 语句将出现，随后显示该客户的订单，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_576_0.png)

可以在控制台窗口中向上滚动以查看所有数据。完成后，按 Enter 键关闭控制台窗口。

- 5. 以非调试模式运行应用程序，然后在提示输入客户 ID 时键入 BONAP。

将出现一些行，但随后会发生错误，并显示一条消息为 "ReportOrders has stopped working" 的消息框。如果出现消息 "Do you want to send more information about the problem?"，请单击“取消”。

控制台窗口中将出现一条包含文本 "Unhandled Exception: System.Data.SqlTypes.SqlNullValueException: Data is Null. This method or property cannot be called on Null values" 的错误消息。

问题在于关系数据库允许某些列包含 null 值。null 值有点像 C# 中的 null 变量：它没有值，但如果尝试读取它，就会出错。在 Orders 表中，如果订单尚未发货，ShippedDate 列可以包含 null 值。还应注意，这是 SqlNullValueException，因此不会被 SqlException 处理程序捕获。

- 6. 按 Enter 关闭控制台窗口并返回到 Visual Studio 2010。

## 关闭连接

在许多旧应用程序中，可能会注意到一种趋势：应用程序启动时打开连接，并在应用程序终止之前不关闭连接。采用此策略的理由是，打开和关闭数据库连接是昂贵且耗时的操作。此策略影响了应用程序的可扩展性，因为运行应用程序的每个用户在应用程序运行期间都有一个打开的数据库连接，即使用户出去吃几个小时的午饭也是如此。大多数数据库限制它们允许的并发连接数量。（有时这是因为许可，但通常是因为每个连接都会消耗数据库服务器上并非无限的资源。）最终，数据库将达到可同时操作的用户数量限制。

大多数 .NET Framework 数据提供程序（包括 SQL Server 提供程序）都实现了连接池。数据库连接在池中创建并保留。当应用程序需要连接时，数据访问提供程序从池中提取下一个可用连接。当应用程序关闭连接时，它会返回到池中，并供下一个想要连接的应用程序使用。这意味着打开和关闭数据库连接不再是昂贵的操作。关闭连接并不会断开与数据库的连接；它只是将连接返回到池中。打开连接只是从池中获取一个已打开的连接。因此，不应比需要的时间更长地保持连接——需要时打开连接，使用完后立即关闭。

应注意，SqlCommand 类的 ExecuteReader 方法（用于创建 SqlDataReader）是重载的。可以指定 System.Data.CommandBehavior 参数，以便在关闭 SqlDataReader 时自动关闭 SqlDataReader 使用的连接，如下所示：

```
SqlDataReader dataReader =
dataCommand.ExecuteReader(System.Data.CommandBehavior.CloseConnection);
```

从 SqlDataReader 对象读取数据时，应检查正在读取的数据是否为 null。接下来将看到如何执行此操作。

## 处理 null 数据库值

- 1. 在 Report 类的 Main 方法中，将 while 循环体中的代码更改为包含 if ... else 块，如下面**粗体**所示：

```
while (dataReader.Read())
{
    int orderId = dataReader.GetInt32(0);
    if (dataReader.IsDBNull(2))
    {
        Console.WriteLine("Order {0} not yet shipped\n", orderId);
    }
    else
    {
        DateTime orderDate = dataReader.GetDateTime(1);
        DateTime shipDate = dataReader.GetDateTime(2);
        string shipName = dataReader.GetString(3);
        string shipAddress = dataReader.GetString(4);
        string shipCity = dataReader.GetString(5);
        string shipCountry = dataReader.GetString(6);
        Console.WriteLine(
            "Order {0}\nPlaced {1}\nShipped{2}\n" +
            "To Address {3}\n{4}\n{5}\n{6}\n\n", orderId, orderDate,
            shipDate, shipName, shipAddress, shipCity, shipCountry);
    }
}
```

if 语句使用 IsDBNull 方法来确定 ShippedDate 列（表中的第 2 列）是否为 null。如果为 null，则不会尝试获取它（或任何其他列，如果没有 ShippedDate 值，这些列也应为 null）；否则，将像以前一样读取并打印列。

- 2. 重新生成并运行应用程序。

- 3. 在提示时为客户 ID 键入 BONAP。

这次不会出现任何错误，但会收到一个包含尚未发货的订单的列表。

- 4. 应用程序完成后，按 Enter 并返回到 Visual Studio 2010。

## 使用 LINQ to SQL 查询数据库

在第 20 章“使用查询表达式查询内存中数据”中，你了解了如何使用 LINQ 检查内存中可枚举集合的内容。LINQ 提供查询表达式，这些表达式使用类似 SQL 的语法来执行查询并生成可逐步查看的结果集。不足为奇的是，你可以使用 LINQ 的扩展形式（称为 LINQ to SQL）来查询和操作数据库的内容。LINQ to SQL 构建在 ADO.NET 之上。LINQ to SQL 提供高度抽象，消除了你需要担心构建 ADO.NET Command 对象的详细信息、遍历 DataReader 对象返回的结果集或使用各种 GetXXX 方法逐列获取数据的必要。

## 定义实体类

在第 20 章中，你了解到使用 LINQ 要求要查询的对象必须是可枚举的；它们必须是实现 IEnumerable 接口的集合。LINQ to SQL 可以根据你定义的类（这些类直接映射到数据库中的表）创建其自身的对象可枚举集合。这些类称为实体类。连接到数据库并执行查询时，LINQ to SQL 可以检索查询识别的数据，并为每个获取的行创建一个实体类实例。

解释 LINQ to SQL 的最佳方法是查看示例。Northwind 数据库中的 Products 表包含有关 Northwind Traders 销售的各种产品的不同方面的信息。你在本章第一个练习中运行的 instnwnd.sql 脚本包含一个 CREATE TABLE 语句，其外观类似于此（已省略一些列、约束和其他详细信息）：

```
CREATE TABLE "Products" (
"ProductID" "int" NOT NULL ,
"ProductName" nvarchar (40 ) NOT NULL ,
"SupplierID" "int" NULL ,
"UnitPrice" "money" NULL,
CONSTRAINT "PK_Products" PRIMARY KEY CLUSTERED ("ProductID"),
CONSTRAINT "FK_Products_Suppliers" FOREIGN KEY ("SupplierID")
REFERENCES "dbo"."Suppliers" ("SupplierID")
)
```

可以像这样定义与 Products 表对应的实体类：

```
[Table(Name = "Products")]
public class Product
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int ProductID { get; set; }

    [Column(CanBeNull = false)]
    public string ProductName { get; set; }
```



[Column]
public int? SupplierID { get; set; }

[Column(DbType = "money")]
public decimal? UnitPrice { get; set; }
}

Product 类包含您在 Products 表中感兴趣的每个列的属性。您不必指定基础表中的每个列，但任何省略的列在基于此实体类执行查询时都不会被检索。需要注意的重要点是 Table 和 Column 特性。

Table 特性将此类标识为实体类。Name 参数指定数据库中相应表的名称。如果省略 Name 参数，LINQ to SQL 假设实体类名称与数据库中相应表的名称相同。

Column 特性描述 Products 表中的列如何映射到 Product 类中的属性。Column 特性可以接受多个参数。本示例中显示并在以下列表中描述的参数是最常用的：

- IsPrimaryKey 参数指定该属性构成主键的一部分。（如果表具有跨越多个列的复合主键，则应为实体类中每个相应的属性指定 IsPrimaryKey 参数。）

- DbType 参数指定数据库中基础列的类型。在许多情况下，LINQ to SQL 可以检测并转换数据库中列的数据，以匹配实体类中相应属性的类型，但在某些情况下，您需要自己指定数据类型映射。例如，Products 表中的 UnitPrice 列使用 SQL Server money 类型。实体类将相应属性指定为 decimal 值。

> Note SQL Server 中 money 数据的默认映射是实体类中的 decimal 类型，因此此处显示的 DbType 参数实际上是多余的。但是，我想向您展示语法。

- CanBeNull 参数指示数据库中的列是否可以包含 null 值。CanBeNull 参数的默认值为 true。请注意，Product 类中对应于数据库中允许 null 值的列（SupplierID 和 UnitPrice）的两个属性在实体类中定义为可空类型。

> Note 您还可以使用 LINQ to SQL 根据实体类的定义创建新数据库和表，方法是使用 DataContext 对象的 CreateDatabase 方法。LINQ to SQL 使用 DbType 参数的定义来指定列是否应允许 null 值。如果您使用 LINQ to SQL 创建新数据库，则应在 DbType 参数中指定每个表中每个列的可空性，如下所示：
>
> [Column(DbType = "NVarChar(40) NOT NULL", CanBeNull = false)]
> public string ProductName { get; set; }
> ...
> [Column(DbType = "Int NULL", CanBeNull = true)]
> public int? SupplierID { get; set; }
>
> 与 Table 特性一样，Column 特性提供 Name 参数，您可以使用它来指定数据库中基础列的名称。如果省略此参数，LINQ to SQL 假设列的名称与实体类中属性的名称相同。

## 创建和运行 LINQ to SQL 查询

定义实体类后，您可以使用它从 Products 表中获取并显示数据。以下代码显示执行此任务的基本步骤：

```
SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder();
builder.DataSource = ".\\SQLEXPRESS";
builder.InitialCatalog = "Northwind";
builder.IntegratedSecurity = true;

DataContext db = new DataContext(builder.ConnectionString);

Table<Product> products = db.GetTable<Product>();
var productsQuery = from p in products
                    select p;

foreach (var product in productsQuery)
{
    Console.WriteLine("ID: {0}, Name: {1}, Price: {3:C}",
        product.ProductID, product.ProductName,
        product.SupplierID, product.UnitPrice);
}
```

> Note 请记住，在此上下文中，from、in 和 select 关键字是 C# 标识符，而不是 SQL 语法的元素。您必须将它们键入为小写。

DataContext 类负责管理实体类与数据库中表之间的关系。您使用它来建立与数据库的连接并创建实体类的集合。DataContext 构造函数期望一个连接字符串作为参数，指定您要使用的数据库。此连接字符串与您通过 ADO.NET Connection 对象连接时使用的连接字符串完全相同。（DataContext 类实际上在幕后创建一个 ADO.NET 连接。）

DataContext 类的泛型 GetTable<TEntity> 方法期望一个实体类作为其 TEntity 类型参数。此方法基于此类型构建一个可枚举集合，并将集合作为 Table<TEntity> 类型返回。您可以在此集合上执行 LINQ to SQL 查询。本示例中显示的查询仅从 Products 表中检索每个对象。

> Note 如果您需要回顾 LINQ 查询表达式的知识，请返回第 20 章。

foreach 语句遍历此查询的结果并显示每个产品的详细信息。以下图像显示运行此代码的结果。（显示的价格是每箱的价格，而不是每个单独商品的价格。）

![](img/463ad6792591f4a313df4fe3bda5f9d3_582_0.png)

DataContext 对象自动控制数据库连接；它在 foreach 语句获取第一行数据之前立即打开连接，并在检索最后一行后关闭连接。

前面示例中显示的 LINQ to SQL 查询检索 Products 表中每一行的每个列。在此情况下，您实际上可以直接遍历 products 集合，如下所示：

```
Table<Product> products = db.GetTable<Product>();
foreach (Product product in products)
{
    ...
}
```

当 `foreach` 语句运行时，`DataContext` 对象构建一个 `SQL SELECT` 语句，该语句仅从 `Products` 表中检索所有数据。如果您要检索 `Products` 表中的单行，可以调用 `Products` 实体类的 `Single` 方法。`Single` 是一个扩展方法，它本身接受一个标识您要查找的行的方法，并将此行作为实体类的实例返回（而不是 `Table` 集合中的行集合）。您可以将方法参数指定为 Lambda 表达式。如果 Lambda 表达式未标识恰好一行，则 `Single` 方法返回 `InvalidOperationException`。以下代码示例查询 Northwind 数据库中 `ProductID` 值为 27 的产品。返回的值是 `Product` 类的实例，`Console.WriteLine` 语句打印产品的名称。与之前一样，数据库连接由 `DataContext` 对象自动打开和关闭。

```
Product singleProduct = products.Single(p => p.ProductID == 27);
Console.WriteLine("Name: {0}", singleProduct.ProductName);
```

## 延迟获取和立即获取

需要强调的重要一点是，默认情况下，LINQ to SQL 仅在您请求数据时才从数据库检索数据，而不是在定义 LINQ to SQL 查询或创建 `Table` 集合时检索。这称为 *延迟获取*。在前面显示的显示 `Products` 表中所有产品的示例中，`productsQuery` 集合仅在 `foreach` 循环运行时填充。这种操作模式与 LINQ 查询内存对象时的模式相同；您始终会看到数据的最新版本，即使在创建 `productsQuery` 可枚举集合的语句运行后数据发生了更改。

当 `foreach` 循环开始时，LINQ to SQL 创建并运行从 LINQ to SQL 查询派生的 SQL `SELECT` 语句，以创建 ADO.NET `DataReader` 对象。`foreach` 循环的每次迭代都执行必要的 `GetXXX` 方法来获取该行的数据。在 `foreach` 循环获取并处理最后一行后，LINQ to SQL 关闭数据库连接。

延迟获取确保仅检索应用程序实际使用的数据。但是，如果您访问的是运行在远程 SQL Server 实例上的数据库，则逐行获取数据并不能充分利用网络带宽。在此场景中，您可以通过强制立即求值 LINQ to SQL 查询，在单个网络请求中获取并缓存所有数据。您可以通过调用 `ToList` 或 `ToArray` 扩展方法来实现此目的，这些方法在定义 LINQ to SQL 查询时将数据获取到列表或数组中，如下所示：

```
var productsQuery = from p in products.ToList()
                      select p;
```





在此代码示例中，productsQuery 现在是一个可枚举列表，其中填充了来自 Products 表的信息。当你遍历数据时，LINQ to SQL 将从此列表中检索数据，而不是向数据库发送获取请求。

## 连接表并创建关系

LINQ to SQL 支持 join 查询运算符，用于合并和检索存储在多个表中的相关数据。例如，Northwind 数据库中的 Products 表保存了每个产品的供应商 ID。如果你想了解每个供应商的名称，则需要查询 Suppliers 表。Suppliers 表包含 CompanyName 列，该列指定供应商公司的名称，以及 ContactName 列，该列包含处理 Northwind Traders 订单的供应商公司联系人的姓名。你可以像这样定义包含相关订单信息的实体类（数据库中的 SupplierName 列是必填的，但 ContactName 允许 null 值）：

```
[Table(Name = "Suppliers")]
public class Supplier
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int SupplierID { get; set; }

    [Column(CanBeNull = false)]
    public string CompanyName { get; set; }

    [Column]
    public string ContactName { get; set; }
}
```

然后，你可以实例化 Table<Product> 和 Table<Supplier> 集合，并定义一个 LINQ to SQL 查询来连接这些表，如下所示：

```
DataContext db = new DataContext(...);
Table<Product> products = db.GetTable<Product>();
Table<Supplier> suppliers = db.GetTable<Supplier>();
var productsAndSuppliers =
    from p in products
    join s in suppliers
    on p.SupplierID equals s.SupplierID
    select new { p.ProductName, s.CompanyName, s.ContactName };
```

当你遍历 productsAndSuppliers 集合时，LINQ to SQL 将执行一个 SQL SELECT 语句，该语句基于两个表中的 SupplierID 列连接数据库中的 Products 和 Suppliers 表，并获取数据。

但是，使用 LINQ to SQL 时，你可以将表之间的关系作为实体类定义的一部分来指定。LINQ to SQL 随后可以自动获取每个产品的供应商信息，而无需你构建可能复杂且容易出错的连接语句。回到产品和供应商示例，这些表在 Northwind 数据库中具有多对一关系：每个产品由单个供应商提供，但单个供应商可以提供多个产品。换一种方式表述这种关系，Products 表中的一行可以通过两个表中的 SupplierID 列引用 Suppliers 表中的单一行，但 Suppliers 表中的一行可以引用 Products 表中的一整组行。LINQ to SQL 提供 EntityRef<TEntity> 和 EntitySet<TEntity> 泛型类型来建模这种类型的关系。首先以 Product 实体类为例，你可以使用 EntityRef<Supplier> 类型定义与 Supplier 实体类之间关系的“一”端，如下所示：

```
[Table(Name = "Products")]
public class Product
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int ProductID { get; set; }
    ...
    [Column]
    public int? SupplierID { get; set; }
    ...
    private EntityRef<Supplier> supplier;
    [Association(Storage = "supplier", ThisKey = "SupplierID", OtherKey = "SupplierID")]
    public Supplier Supplier
    {
        get { return this.supplier.Entity; }
        set { this.supplier.Entity = value; }
    }
}
```

私有 supplier 字段是对 Supplier 实体类实例的引用。公共 Supplier 属性提供对该引用的访问。Association 特性指定 LINQ to SQL 如何定位并填充此属性的数据。Storage 参数标识用于存储对 Supplier 对象引用的私有字段。ThisKey 参数指示 LINQ to SQL 应使用 Product 实体类中的哪个属性来定位要为此产品引用的 Supplier，而 OtherKey 参数指定 LINQ to SQL 应将 Supplier 表中的哪个属性与 ThisKey 参数的值进行匹配。在此示例中，Product 和 Supplier 表通过两个实体中的 SupplierID 属性进行连接。

> 注意 Storage 参数实际上是可选的。如果指定它，LINQ to SQL 在填充时会直接访问相应的数据成员，而不是通过 set 访问器。set 访问器对于手动填充或更改 EntityRef<TEntity> 属性所引用的实体对象的应用程序是必需的。尽管在此示例中 Storage 参数实际上是多余的，但建议将其包含在内。

Supplier 属性中的 get 访问器通过使用 EntityRef<Supplier> 类型的 Entity 属性返回对 Supplier 实体的引用。set 访问器用对 Supplier 实体的引用填充此属性。

你可以使用 EntitySet<Product> 类型在 Supplier 类中定义关系的“多”端，如下所示：

```
[Table(Name = "Suppliers")]
public class Supplier
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int SupplierID { get; set; }
    ...
    private EntitySet<Product> products = null;
    [Association(Storage = "products", OtherKey = "SupplierID", ThisKey = "SupplierID")]
    public EntitySet<Product> Products
    {
        get { return this.products; }
        set { this.products.Assign(value); }
    }
}
```

提示 惯例是为实体类及其属性的名称使用单数名词。此规则的例外是 EntitySet<TEntity> 属性通常采用复数形式，因为它们表示集合而非单个实体。

这次，请注意 Association 特性的 Storage 参数指定了私有 EntitySet<Product> 字段。EntitySet<TEntity> 对象保存对实体的引用集合。公共 Products 属性的 get 访问器返回此集合。set 访问器使用 EntitySet<Product> 类的 Assign 方法来填充此集合。

因此，通过使用 EntityRef<TEntity> 和 EntitySet<TEntity> 类型，你可以定义可以建模一对多关系的属性，但如何实际用数据填充这些属性呢？答案是，当 LINQ to SQL 获取数据时，它会为你填充这些属性。以下代码创建 Table<Product> 类的实例，并发出 LINQ to SQL 查询以获取所有产品的详细信息。此代码与你之前看到的第一个 LINQ to SQL 示例类似。区别在于显示数据的 foreach 循环。

```
DataContext db = new DataContext(...);
Table<Product> products = db.GetTable<Product>();
var productsAndSuppliers = from p in products
                           select p;
foreach (var product in productsAndSuppliers)
{
    Console.WriteLine("{0} supplied by {1}",
        product.ProductName, product.Supplier.CompanyName);
}
```

Console.WriteLine 语句与之前一样读取产品实体中 ProductName 属性的值，但它还会访问 Supplier 实体并显示该实体中的 CompanyName 属性。如果你运行此代码，输出如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_587_0.png)

当代码获取每个供应商实体时，LINQ to SQL 会执行第二个延迟查询以检索该产品的供应商详细信息，从而根据 Product 实体类中该属性的 Association 特性所指定的关系来填充 Supplier 属性。

当你将 Product 和 Supplier 实体定义为一对多关系时，如果在 Table<Supplier> 集合上执行 LINQ to SQL 查询，则适用类似的逻辑，如下所示：

```
DataContext db = new DataContext(...);
Table<Supplier> suppliers = db.GetTable<Supplier>();
var suppliersAndProducts = from s in suppliers
                           select s;
foreach (var supplier in suppliersAndProducts)
{
    Console.WriteLine("Supplier name: {0}", supplier.CompanyName);
    Console.WriteLine("Products supplied:");
    foreach (var product in supplier.Products)
    {
        Console.WriteLine("\t{0}", product.ProductName);
    }
    Console.WriteLine();
}
```

在此示例中，当 foreach 循环获取一个供应商时，它会运行第二个查询（同样是延迟的）以检索该供应商的所有产品并填充 Products 属性。不过，这次该属性是一个集合（EntitySet<Product>），因此你可以编写一个嵌套



foreach 语句用于遍历集合，显示每个产品的名称。此代码的输出如下：

![](img/463ad6792591f4a313df4fe3bda5f9d3_588_0.png)

## 再探延迟和立即获取

本章前面，我提到过 LINQ to SQL 会推迟获取数据，直到实际请求数据时才获取，但你可以应用 ToList 或 ToArray 扩展方法来立即检索数据。此技术不适用于作为 EntitySet<TEntity> 或 EntityRef<TEntity> 属性引用的数据；即使使用 ToList 或 ToArray，数据也仅在访问时才会获取。如果你想强制 LINQ to SQL 立即查询并获取引用的数据，可以按如下方式设置 DataContext 对象的 LoadOptions 属性：

```csharp
DataContext db = new DataContext(...);
Table<Suppliers> suppliers = db.GetTable<Suppliers>();
DataLoadOptions options = new DataLoadOptions();
options.LoadWith<Supplier>(s => s.Products);
db.LoadOptions = options;
var suppliersAndProducts = from s in suppliers
                           select s;
```

DataLoadOptions 类提供泛型 LoadWith 方法。使用此方法，你可以指定在填充实例时是否应加载实例中的 EntitySet<TEntity> 属性。LoadWith 方法的参数是一个 lambda 表达式，用于标识在获取表数据时要检索的相关数据。此处所示示例会导致每个 Supplier 实体的 Products 属性在获取每个 Product 实体的数据时立即填充，而不是推迟。如果你将 DataContext 对象的 LoadOptions 属性与 Table 集合的 ToList 或 ToArray 扩展方法一起指定，则在计算 LINQ to SQL 查询时，LINQ to SQL 会将整个集合以及该集合中实体的引用属性数据加载到内存中。

提示 如果你有多个 EntitySet<TEntity> 属性，可以多次调用同一 LoadOptions 对象的 LoadWith 方法，每次指定要加载的 EntitySet<TEntity>。

## 定义自定义 DataContext 类

DataContext 类提供用于管理数据库和数据库连接、创建实体类以及执行命令以检索和更新数据库中数据的功能。虽然你可以使用 .NET Framework 提供的原始 DataContext 类，但更好的做法是使用继承并定义自己的专用版本，将各种 Table<TEntity> 集合声明为公共成员。例如，以下是一个专用的 DataContext 类，它将 Products 和 Suppliers Table 集合作为公共成员公开：

```csharp
public class Northwind : DataContext
{
    public Table<Products> Products;
    public Table<Supplier> Suppliers;

    public Northwind(string connectionInfo) : base(connectionInfo)
    {
    }
}
```

请注意，Northwind 类还提供一个接受连接字符串作为参数的构造函数。你可以创建 Northwind 类的新实例，然后像这样定义并运行针对其公开的 Table 集合类的 LINQ to SQL 查询：

```csharp
Northwind nwindDB = new Northwind(...);
var suppliersQuery = from s in nwindDB.Suppliers
                     select s;
foreach (var supplier in suppliersQuery)
{
    ...
}
```

此做法使你的代码更易于维护。使用普通 DataContext 对象时，你可以使用 GetTable 方法实例化任何实体类，而不考虑 DataContext 对象连接到哪个数据库。只有在运行时尝试检索数据时，你才会发现使用了错误的 DataContext 对象并连接到了错误的数据库。使用自定义 DataContext 类时，你通过 DataContext 对象引用 Table 集合。（基 DataContext 构造函数使用一种称为反射的机制来检查其成员，并自动实例化任何为 Table 集合的成员——反射的工作原理超出了本书的范围。）

很明显，你需要连接到哪个数据库才能检索特定表的数据；如果在定义 LINQ to SQL 查询时 IntelliSense 未显示你的表，则说明你选择了错误的 DataContext 类，你的代码将无法编译。

## 使用 LINQ to SQL 查询订单信息

在以下练习中，你将编写前一练习中开发的控制台应用程序的一个版本，该版本会提示用户输入客户 ID，并显示该客户下的任何订单的详细信息。你将使用 LINQ to SQL 检索数据。然后，你将能够将 LINQ to SQL 与使用 ADO.NET 编写的等效代码进行比较。

### 定义 Order 实体类

- 1. 使用 Visual Studio 2010，使用控制台应用程序模板创建名为 LINQOrders 的新项目。将其保存在你的文档文件夹下的 \Microsoft Press\Visual CSharp Step By Step\Chapter 25 文件夹中。

- 2. 在解决方案资源管理器中，将文件 Program.cs 的名称更改为 LINQReport.cs。在 Microsoft Visual Studio 消息框中，单击“是”以将 Program 类的所有引用更改为 LINQReport。

- 3. 在“项目”菜单上，单击“添加引用”。在“添加引用”对话框中，单击“.NET”选项卡，选择 System.Data.Linq 程序集，然后单击“确定”。此程序集包含 LINQ to SQL 类型和特性。

- 4. 在代码和文本编辑器窗口中，将以下 using 语句添加到文件顶部的列表中：

```csharp
using System.Data.Linq;
using System.Data.Linq.Mapping;
using System.Data.SqlClient;
```

- 5. 将 Order 实体类添加到 LINQReport.cs 文件中 LINQReport 类之后。如下所示，使用 Table 特性标记 Order 类：

```csharp
[Table(Name = "Orders")]
public class Order
{
}
```

在 Northwind 数据库中，该表名为 Orders。请记住，使用单数名词作为实体类名称是常见做法，因为实体对象表示数据库中的一行。

- 6. 将此处以粗体显示的属性添加到 Order 类：

```csharp
[Table(Name = "Orders")]
public class Order
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int OrderID { get; set; }
}
```

OrderID 列是 Northwind 数据库中此表的主键。

- 7. 将以下以粗体显示的属性添加到 Order 类：

```csharp
[Table(Name = "Orders")]
public class Order
{
    ...
    [Column]
    public string CustomerID { get; set; }

    [Column]
    public DateTime? OrderDate { get; set; }

    [Column]
    public DateTime? ShippedDate { get; set; }

    [Column]
    public string ShipName { get; set; }

    [Column]
    public string ShipAddress { get; set; }

    [Column]
    public string ShipCity { get; set; }

    [Column]
    public string ShipCountry { get; set; }
}
```

这些属性保存订单的客户 ID、订单日期和运输信息。在数据库中，所有这些列都允许空值，因此为 OrderDate 和 ShippedDate 属性使用 DateTime 类型的可空版本非常重要。（请注意，string 是引用类型，会自动允许空值。）请注意，LINQ to SQL 会自动将 SQL Server NVarChar 类型映射到 .NET Framework string 类型，并将 SQL Server dateTime 类型映射到 .NET Framework DateTime 类型。

- 8. 将以下 Northwind 类添加到 LINQReport.cs 文件中 Order 实体类之后：

```csharp
public class Northwind : DataContext
{
    public Table<Order> Orders;

    public Northwind(string connectionInfo)
    : base (connectionInfo)
    {
    }
}
```

Northwind 类是一个 DataContext 类，它基于 Order 实体类公开一个 Table 属性。在下一个练习中，你将使用此专用版本的 DataContext 类来访问数据库中的 Orders 表。

### 使用 LINQ to SQL 查询检索订单信息

- 1. 在 LINQReport 类的 Main 方法中，添加下一处以粗体显示的代码，该代码创建一个 Northwind 对象：

```csharp
static void Main(string[] args)
{
    SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder();
    builder.DataSource = @".\\SQLEXPRESS";
    builder.InitialCatalog = "Northwind";
    builder.IntegratedSecurity = true;

    Northwind northwindDB = new Northwind(builder.ConnectionString);
}
```

使用 SqlConnectionStringBuilder 对象构建的连接字符串与前一练习中完全相同。northwindDB 对象使用此字符串连接到 Northwind 数据库。

- 2. 在上一步添加的代码之后，向 Main 方法添加 try/catch 块：

```csharp
static void Main(string[] args)
{
    ...
    try
    {
        // You will add your code here in a moment
    }
    catch (SqlException e)
    {
        Console.WriteLine("Error accessing the database: {0}", e.Message);
    }
}
```

与使用普通 ADO.NET 代码时一样，如果在访问 SQL Server 数据库时发生错误，LINQ to SQL 会引发 SqlException。

- 3. 将 try 块中的注释替换为以下以粗体显示的代码：

```csharp
try
{
    Console.Write("Please enter a customer ID (5 characters): ");
    string customerId = Console.ReadLine();
}
```

这些语句提示用户输入客户 ID，并将用户的响应保存在字符串变量 customerId 中。





4. 在您刚刚输入的代码后，键入此处所示的粗体语句：

```
try
{
    ...
    var ordersQuery = from o in northwindDB.Orders
                      where Shipping.Equals(o.CustomerID, customerId)
                      select o;
}
```

此语句定义了用于检索指定客户订单的 LINQ to SQL 查询。

5. 在您上一步添加的代码后，添加此处所示的粗体 foreach 语句和 if..else 块：

```
try
{
    ...
    foreach (var order in ordersQuery)
    {
        if (order.ShippedDate == null)
        {
            Console.WriteLine("Order {0} not yet shipped\n", order.OrderID);
        }
        else
        {
            // Display the order details
        }
    }
}
```

foreach 语句遍历该客户的订单。如果数据库中 ShippedDate 列的值为 null，则 Order 实体对象中的相应属性也为 null，随后 if 语句会输出一条合适的消息。

6. 将您在上一步添加的 if 语句的 else 部分中的注释替换为此处所示的粗体代码：

```
if (order.ShippedDate == null)
{
    ...
}
else
{
    Console.WriteLine("Order: {0}\nPlaced: {1}\nShipped: {2}\n" +
        "To Address: {3}\n{4}\n{5}\n{6}\n{7}\n", order.OrderID,
        order.OrderDate, order.ShippedDate,
        order.ShipAddress, order.ShipCity,
        order.ShipName, order.ShipCountry);
}
```

7. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

8. 在显示消息“请输入客户 ID（5 个字符）；”的控制台窗口中，键入 VINET。

应用程序应显示该客户的订单列表。应用程序运行完毕后，按 Enter 键返回到 Visual Studio 2010。

9. 再次运行应用程序。这次在提示输入客户 ID 时，键入 BONAP。

该客户的最后一笔订单尚未发货，并且 ShippedDate 列包含 null 值。验证应用程序是否检测并处理了此 null 值。

应用程序运行完毕后，按 Enter 键返回到 Visual Studio 2010。

在本章中，您已了解 LINQ to SQL 用于从数据库查询信息所提供的基本元素。LINQ to SQL 还有许多更多功能可用于您的应用程序，包括修改数据和更新数据库的功能。您将在下一章中简要了解 LINQ to SQL 的这些方面。

- 如果要继续学习下一章
    保持 Visual Studio 2010 运行，并转到第 26 章。
- 如果要立即退出 Visual Studio 2010
    在“文件”菜单上，单击“退出”。如果看到保存对话框，请单击“是”并保存项目。

## 第 25 章快速参考

| To | Do this |
|---|---|
| 使用 ADO.NET 连接到 SQL Server 数据库 | 创建 SqlConnection 对象，使用指定要使用的数据库的详细信息设置其 ConnectionString 属性，并调用 Open 方法。 |
| 使用 ADO.NET 创建并执行数据库查询 | 创建 SqlCommand 对象。将其 Connection 属性设置为有效的 SqlConnection 对象。将其 CommandText 属性设置为有效的 SELECT 语句。调用 ExecuteReader 方法运行查询，并创建 SqlDataReader 对象。 |
| 使用 ADO.NET SqlDataReader 对象获取数据 | 使用 IsDBNull 方法确保数据不为 null。如果数据不为 null，请使用相应的 GetXxx 方法（例如 GetString 或 GetInt32）检索数据。 |
| 定义实体类 | 定义一个类，为每个列提供公共属性。在类定义前加上 Table 特性，指定基础数据库中表的名称。在每个属性前加上 Column 特性，并指定参数，指示数据库中相应列的名称、类型和可空性。 |
| 使用 LINQ to SQL 创建并执行查询 | 创建 DataContext 对象，并为数据库指定连接字符串。基于要查询的表对应的实体类创建 Table 集合。定义一个 LINQ to SQL 查询，用于标识要从数据库检索的数据并返回实体的可枚举集合。遍历可枚举集合以检索每行的数据并处理结果。 |

## 第 26 章
### 使用实体框架和数据绑定显示和编辑数据

完成本章后，您将能够：

- 使用 ADO.NET 实体框架生成实体类。
- 在 Microsoft Windows Presentation Foundation (WPF) 应用程序中使用数据绑定来显示和维护从数据库检索的数据。
- 使用实体框架更新数据库。
- 检测并解决多个用户所做的冲突更新。

在第 25 章“查询数据库中的信息”中，您学习了使用 Microsoft ADO.NET 和 LINQ to SQL 对数据库执行查询的基本知识。LINQ to SQL 的主要目的是为 Microsoft SQL Server 提供 LINQ 接口。但是，LINQ to SQL 使用的基础模型是可扩展的，一些第三方供应商已构建可访问不同数据库管理系统的数据提供程序。

Visual Studio 2010 还提供了一种名为实体框架的技术，可用于查询和操作数据库。但是，与 LINQ to SQL 生成与数据库结构高度相似的代码不同，您可以使用实体框架生成名为实体数据模型的数据库逻辑模型，并针对该逻辑模型编写代码。通过使用实体框架，您可以构建将逻辑模型（或实体）中的项映射到数据库物理表的类。此映射层可帮助您的应用程序免受日后可能发生的数据库结构变更的影响，还可用于提供一定程度的独立性，摆脱用于实现数据库的技术。例如，您可以构建一个使用实体框架访问 Oracle 数据库中数据的应用程序，随后将数据库迁移到 SQL Server。您的应用程序中的逻辑不应需要更改；您只需更新逻辑实体在映射层中的实现方式即可。

实体框架可以与一种名为 *LINQ to Entities* 的 LINQ 变体一起使用。通过使用 LINQ to Entities，您可以通过实体对象模型使用 LINQ 语法来查询和操作数据。

在本章中，您将学习如何使用实体框架生成逻辑数据模型，然后编写使用数据绑定来通过该模型显示和修改数据的应用程序。

**注意** 本章仅简要介绍实体框架和 LINQ to Entities。有关详细信息，请参阅 Microsoft Visual Studio 2010 随附的文档，或访问 Microsoft 网站上的 ADO.NET 实体框架页面 http://msdn.microsoft.com/en-us/library/bb399572(VS.100).aspx。

## 将数据绑定与实体框架配合使用

您首次在 WPF 应用程序中接触数据绑定的概念是在第 24 章“执行验证”中，当时您使用此技术将 WPF 窗体上控件的属性与类实例中的属性相关联。您可以采用类似策略，将控件属性绑定到实体对象，以便使用图形用户界面显示和维护数据库中保存的数据。但是，首先，您需要定义映射到数据库表的实体类。

在第 25 章中，您使用 LINQ to SQL 构建了一系列实体类和上下文类。实体框架的运行方式类似但更广泛，您在第 25 章中学习的许多概念仍然适用。实体框架提供 ADO.NET 实体数据模型模板和向导，可从数据库生成实体类。（您也可以手动定义实体模型并使用它来创建数据库。）实体框架还会生成自定义上下文类，您可以使用该类访问实体并连接到数据库。

在第一个练习中，您将使用 ADO.NET 实体数据模型模板为 Northwind 数据库中管理产品和供应商的数据生成数据模型。

**重要** 本章中的练习假设您已创建并填充了 Northwind 数据库。有关详细信息，请参阅第 25 章“创建数据库”部分中的练习。





## 授予对 SQL Server 2008 数据库文件的访问权限—Visual C# 2010 Express Edition

如果你使用的是 Microsoft Visual C# 2010 Express Edition，在为实体向导定义 Microsoft SQL Server 数据库连接时，你将直接连接到 SQL Server 数据库文件。Visual C# 2010 Express Edition 会启动其自身的 SQL Server Express 实例（称为用户实例）来访问数据库。用户实例使用执行应用程序的用户凭据运行。如果你使用的是 Visual C# 2010 Express Edition，则必须将数据库从 SQL Server Express 默认实例分离，因为它不允许用户实例连接到当前正在使用的数据库。以下过程介绍了如何执行这些任务。

## 分离 Northwind 数据库

- 1. 在 Windows“开始”菜单上，单击“所有程序”，单击“附件”，然后单击“命令提示符”以打开命令提示符窗口。
- 2. 在命令提示符窗口中，键入以下命令以切换到你“文档”文件夹下的 Microsoft Press\Visual CSharp Step By Step\Chapter 26 文件夹。将 Name 替换为你的用户名。

```
cd "C:\Users\Name\Documents\Microsoft Press\Visual CSharp Step By Step\Chapter 26"
```

- 3. 在命令提示符窗口中，键入以下命令：

```
sqlcmd -S.\SQLExpress -E -idetach.sql
```

> 注意 detach.sql 脚本包含以下 SQL Server 命令，该命令将 Northwind 数据库从 SQL Server 实例分离：
> sp_detach_db 'Northwind'

- 4. 脚本运行完毕后，关闭命令提示符窗口。

> 注意 如果你需要重新生成 Northwind 数据库，可以按照第 25 章的说明运行 instnwnd.sql 脚本。但是，如果你已分离 Northwind 数据库，则必须先删除 C:\Program Files\Microsoft SQL Server\MSSQL10.SQLEXPRESS\MSSQL\DATA 文件夹中的 Northwind.mdf 和 Northwind_log.ldf 文件。否则，脚本将失败。

将数据库从 SQL Server 分离后，你必须授予你的登录帐户对存放数据库的文件夹的访问权限，并授予对数据库文件本身的完全控制权限。下一过程演示了如何执行此操作。

## 授予对 Northwind 数据库文件的访问权限

- 1. 使用具有管理员访问权限的帐户登录到你的计算机。
- 2. 使用 Windows 资源管理器，切换到文件夹 C:\Program Files\Microsoft SQL Server\MSSQL10.SQLEXPRESS\MSSQL。

> 注意 如果你使用的是 Windows Vista 或 Windows 7 的 64 位版本，请将这些说明中对 C:\Program Files 文件夹的所有引用替换为 C:\Program Files (x86)。

- 3. 如果出现显示消息“你当前没有权限访问此文件夹”的消息框，请单击“继续”。在随后出现的用户帐户控制消息中，再次单击“继续”。
- 4. 切换到 DATA 文件夹，右键单击 Northwind 文件，然后单击“属性”。
- 5. 在 Northwind 属性对话框中，单击“安全”选项卡。
- 6. 如果“安全”页包含消息“你要继续吗？”，请单击“继续”。在用户帐户控制消息框中，单击“继续”。如果“安全”页包含消息“要更改权限，请单击编辑”，请单击“编辑”。如果出现用户帐户控制消息框，请单击“继续”。
- 7. 如果你的用户帐户未列在“组或用户名”列表框中，请在“Northwind 的权限”对话框中单击“添加”。在“选择用户或组”对话框中，输入你的用户帐户名称，然后单击“确定”。
- 8. 在“Northwind 的权限”对话框中，在“组或用户名”列表框中，单击你的用户帐户。
- 9. 在“Account 的权限”列表框中（其中 Account 是你的用户帐户名称），为“完全控制”条目选择“允许”复选框，然后单击“确定”。
- 10. 在 Northwind 属性对话框中，单击“确定”。
- 11. 对 DATA 文件夹中的 Northwind_Log 文件重复步骤 4 到 10。

## 为 Suppliers 和 Products 表生成实体数据模型

- 1. 如果 Visual Studio 2010 未运行，请启动它。
- 2. 使用 WPF 应用程序模板创建新项目。将项目命名为 Suppliers，并将其保存在你“文档”文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter 26 文件夹中。

> 注意 如果你使用的是 Visual C# 2010 Express Edition，可以在“文件”菜单上单击“保存 Suppliers”时指定项目保存位置。

- 3. 在“解决方案资源管理器”中，右键单击 Suppliers 项目，指向“添加”，然后单击“新建项”。
- 4. 在“添加新项 – Suppliers”对话框中，在左窗格中展开 Visual C#（如果尚未展开）。在中间窗格中，向下滚动并单击 ADO.NET 实体数据模型模板，在名称框中键入 Northwind.edmx，然后单击“添加”。

“实体数据模型向导”对话框将出现。你可以使用此窗口指定要为其创建实体类的 Northwind 数据库中的表，选择要包含的列，并定义它们之间的关系。

- 5. 在“实体数据模型向导”对话框中，选择“从数据库生成”，然后单击“下一步”。

“实体数据模型向导”要求你配置到数据库的连接，此时将出现“选择数据连接”页。

- 6. 如果你使用的是 Visual Studio 2010 标准版或 Visual Studio 2010 专业版，请执行以下任务：

  - 6.1. 单击“新建连接”。

如果出现“选择数据源”对话框，请在“数据源”列表框中单击 Microsoft SQL Server。在“数据提供程序”下拉列表框中，如果尚未选择 .NET Framework Data Provider for SQL Server，请将其选中，然后单击“继续”。

> 注意 如果你之前已创建数据库连接，则此对话框可能不会出现，而是显示“连接属性”对话框。在这种情况下，请单击“数据源”文本框旁边的“更改”按钮。将出现“更改数据源”对话框，它与“选择数据源”对话框相同，只是“继续”按钮的图例为“确定”。

  - 6.2. 在“连接属性”对话框中，在“服务器名称”组合框中键入 .\SQLExpress。在对话框的“登录到服务器”部分中，选择“使用 Windows 身份验证”单选按钮。在“连接到数据库”部分中，在“选择或输入数据库名称”组合框中键入 Northwind，然后单击“确定”。

- 7. 如果你使用的是 Visual C# 2010 Express Edition，请执行以下任务：

  - 7.1. 单击“新建连接”。

如果出现“选择数据源”对话框，请在“数据源”列表框中单击 Microsoft SQL Server 数据库文件。在“数据提供程序”下拉列表框中，如果尚未选择 .NET Framework Data Provider for SQL Server，请将其选中，然后单击“继续”。

> 注意 如果你之前已创建数据库连接，则此对话框可能不会出现，而是显示“连接属性”对话框。在这种情况下，请单击“数据源”文本框旁边的“更改”按钮。将出现“更改数据源”对话框，它与“选择数据源”对话框相同，只是“继续”按钮的图例为“确定”。

  - 7.2. 在“连接属性”对话框中，在“数据库文件名”文本框中单击“浏览”。
  - 7.3. 在“选择 SQL Server 数据库文件”对话框中，切换到文件夹 C:\Program Files\Microsoft SQL Server\MSSQL10.SQLEXPRESS\MSSQL\DATA，单击 Northwind 数据库文件，然后单击“打开”。
  - 7.4. 在对话框的“登录到服务器”部分中，选择“使用 Windows 身份验证”单选按钮，然后单击“确定”。

- 8. 在“实体数据模型向导”的“选择数据连接”页上，选择“将实体连接设置保存在 App.Config 中”复选框，键入 NorthwindEntities（这是默认名称），然后单击“下一步”。

如果你使用的是 Visual C# 2010 Express Edition，将出现一个消息框，询问你是否要将数据库文件添加到项目中。单击“否”。

- 9. 在“选择数据库对象”页上，验证“将生成的对象名称复数化或单数化”和“在模型中包含外键列”复选框均已选中。在“要在模型中包含哪些数据库对象？”列表框中，展开“表”，然后单击 Products (dbo) 和 Suppliers (dbo) 表。在“模型命名空间”文本框中，键入 NorthwindModel（这是默认命名空间）。以下图像显示了完成的页。





![](img/463ad6792591f4a313df4fe3bda5f9d3_601_0.png)

- 10. 单击“完成”。

实体数据模型向导基于 Suppliers 和 Products 表生成名为 Supplier 和 Product 的实体类，并为表中的每个列提供属性字段，如下图所示。数据模型还定义了导航属性，用于关联这两个实体并维护它们之间的关系。在此示例中，单个 Supplier 实体可以关联多个 Product 实体。

![](img/463ad6792591f4a313df4fe3bda5f9d3_601_1.png)

可以通过选择实体类并在“属性”窗口中更改属性值来修改实体类的属性。还可以使用窗口底部出现的“映射详细信息”窗格来选择和编辑实体类中出现的字段。这就是如何将实体中的逻辑属性映射到表中的物理列。

> 重要 此练习假设您使用的是数据库中为 Suppliers 和 Products 表生成的默认实体类，因此请勿更改任何内容！

- 11. 在“解决方案资源管理器”中，展开 Northwind.edmx 文件夹，然后双击 Northwind.designer.cs。

> 提示 如果“解决方案资源管理器”不可见，在“视图”菜单上单击“解决方案资源管理器”。

实体数据模型向导生成的代码出现在“代码和文本编辑器”窗口中。如果展开“上下文”区域，将看到它包含一个名为 NorthwindEntities 的类，该类派生自 ObjectContext 类。在 Entity Framework 中，ObjectContext 类的作用类似于 LINQ to SQL 中的 DataContext 类，可用于连接到数据库。NorthwindEntities 类扩展了 ObjectContext 类，添加了用于连接到 Northwind 数据库以及填充 Supplier 和 Product 实体的逻辑（就像 LINQ to SQL 中的自定义 DataContext 类一样）。

在创建两个实体类之前指定的连接信息保存在应用程序配置文件中。将连接字符串存储在配置文件中，使您无需重新生成应用程序即可修改连接字符串；只需编辑应用程序配置文件即可。如果您预计将来可能需要移动或重命名数据库，或从使用本地开发数据库切换到使用具有相同表集的生产数据库，您会发现这很有用。

两个实体类的代码位于文件的“实体”区域中。这些实体类比您在第 25 章中手动创建的类稍微复杂一些，但一般原理相似。额外的复杂性源于实体类间接实现了 INotifyPropertyChanging 和 INotifyPropertyChanged 接口，以及用于关联相关实体的导航属性。INotifyPropertyChanging 和 INotifyPropertyChanged 接口定义了实体类在其属性值更改时引发的事件。WPF 库中的各种用户界面控件订阅这些事件，以检测数据的任何更改并确保 WPF 窗体上显示的信息是最新的。

> 注意 实体类继承自 System.Data.Objects.DataClasses.EntityObject 类，而该类又继承自 System.Data.Objects.DataClasses.StructuralObject 类。StructuralObject 类实现了 INotifyPropertyChanging 和 INotifyPropertyChanged 接口。

## 使用应用程序配置文件

应用程序配置文件提供了一种有用的机制，使用户无需重新生成应用程序本身即可修改应用程序使用的某些资源。用于连接到数据库的连接字符串就是此类资源的一个示例。

使用实体数据模型向导生成实体类时，会向项目中添加一个名为 App.config 的新文件。这是应用程序配置文件的源文件，并在“解决方案资源管理器”窗口中显示。可以通过双击它来查看 App.config 文件的内容。您会发现它是一个 XML 文件，如下所示（文本已重新格式化以适应打印页面）：

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
<connectionStrings>
<add name="NorthwindEntities" connectionString="metadata=res://*/Northwind.csdl|res://*/Northwind.ssdl|res://*/Northwind.msl;provider=System.Data.SqlClient;provider connection string="Data Source=.\SQLEXPRESS;Initial Catalog=Northwind;Integrated Security=True;MultipleActiveResultSets=True;" providerName="System.Data.EntityClient" />
</connectionStrings>
</configuration>
```

连接字符串保存在文件的 <connectionStrings> 元素中。该字符串包含一组 property=value 形式的元素。元素之间由分号字符分隔。关键属性是 Data Source、Initial Catalog 和 Integrated Security 元素，您应该从之前的练习中认识它们。

生成应用程序时，C# 编译器会将 app.config 文件复制到存放编译代码的文件夹，并将其重命名为 application.exe.config，其中 application 是应用程序的名称。当应用程序连接到数据库时，应从配置文件中读取连接字符串值，而不是使用 C# 代码中硬编码的值。您将在本章后面使用生成的实体类时了解如何执行此操作。

应随应用程序的可执行代码一起部署应用程序配置文件（application.exe.config 文件）。如果需要连接到其他数据库，可以使用文本编辑器修改 <connectionStrings> 元素的 <connectionString> 属性来编辑配置文件。应用程序运行时，将自动使用新值。

请注意，应采取措施保护应用程序配置文件，防止用户进行不当更改。

既然已为应用程序创建了实体模型，现在可以生成用户界面，以显示通过数据绑定检索的信息。

## 为 Suppliers 应用程序创建用户界面

- 1. 在“解决方案资源管理器”中，右键单击 MainWindow.xaml 文件，单击“重命名”，并将文件重命名为 SupplierInfo.xaml。

- 2. 双击 App.xaml 文件以在“设计视图”窗口中显示它。在 XAML 窗格中，将 StartupUri 元素更改为“SupplierInfo.xaml”，如下一行所示（以粗体显示）：

```
<Application x:Class="Suppliers.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    StartupUri="SupplierInfo.xaml">
    </Application>
```

- 3. 在“解决方案资源管理器”中，双击 SupplierInfo.xaml 文件以在“设计视图”窗口中显示它。在 XAML 窗格中，如以下代码片段中以粗体显示，将 x:Class 元素的值更改为“Suppliers.SupplierInfo”，将 Title 设置为“Supplier Information”，将 Height 设置为“362”，并将 Width 设置为“614”：

```
<Window x:Class="Suppliers.SupplierInfo"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Supplier Information" Height="362" Width="614">
    ...
</Window>
```

- 4. 在“代码和文本编辑器”窗口中显示 SupplierInfo.xaml.cs 文件。将 MainWindow 类的名称更改为 SupplierInfo，并更改构造函数的名称，如下一行所示（以粗体显示）：

```
public partial class SupplierInfo : Window
{
    public SupplierInfo()
    {
        InitializeComponent();
    }
}
```

- 5. 在“解决方案资源管理器”中，双击 SupplierInfo.xaml 文件以在“设计视图”窗口中显示它。从工具箱的“常用 WPF 控件”部分向窗体添加 ComboBox 控件和 Button 控件。（可将它们放置在窗体上的任何位置。）从工具箱的“所有 WPF 控件”部分向窗体添加 ListView 控件。

- 6. 使用“属性”窗口，将这些控件的属性设置为下表中指定的值。





| 控件 | 属性 | 值 |
| :--- | :--- | :--- |
| comboBox1 | Name | suppliersList |
| | Height | 23 |
| | Width | Auto |
| | Margin | 40,16,42,0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Stretch |
| listView1 | Name | productsList |
| | Height | Auto |
| | Width | Auto |
| | Margin | 40,44,40,60 |
| | VerticalAlignment | Stretch |
| | HorizontalAlignment | Stretch |
| button1 | Name | saveChanges |
| | Content | 保存更改 |
| | IsEnabled | False (清除复选框) |
| | Height | 23 |
| | Width | 90 |
| | Margin | 40,0,0,10 |
| | VerticalAlignment | Bottom |
| | HorizontalAlignment | Left |

供应商信息窗体在设计视图窗口中应如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_605_0.png)

- 7. 在 XAML 窗格中，将下一行以粗体显示的 Window.Resources 元素添加到 Window 元素中，位置在 Grid 元素之上：

```
<Window x:Class="Suppliers.SupplierInfo"
    ...
    <Window.Resources>
        <DataTemplate x:Key="SuppliersTemplate">
            <StackPanel Orientation="Horizontal">
                <TextBlock Text="{Binding Path=SupplierID}" />
                <TextBlock Text="." />
                <TextBlock Text="{Binding Path=CompanyName}" />
                <TextBlock Text="." />
                <TextBlock Text="{Binding Path=ContactName}" />
            </StackPanel>
        </DataTemplate>
    </Window.Resources>
    <Grid>
    ...
    </Grid>
</Window>
```

您可以使用 DataTemplate 来指定在控件中如何显示数据。您将在下一步将此模板应用到 suppliersList 组合框。此模板包含五个通过 StackPanel 水平排列的 TextBlock 控件。第一个、第三个和第五个 TextBlock 控件将分别显示您稍后将绑定到的 Supplier 实体对象的 SupplierID、CompanyName 和 ContactName 属性中的数据。其他 TextBlock 控件仅显示一个“.”分隔符。

- 8. 在 XAML 窗格中，修改 suppliersList 组合框的定义，并指定 IsSynchronizedWithCurrentItem、ItemsSource 和 ItemTemplate 属性，如下一行以粗体显示：

```
<ComboBox ... Name="suppliersList" IsSynchronizedWithCurrentItem="True"
    ItemsSource="{Binding}" ItemTemplate="{StaticResource SuppliersTemplate}" />
```

> **提示** 如果您愿意，也可以使用 suppliersList 组合框的“属性”窗口设置这些属性。

您将在 suppliersList 控件中显示每个供应商的数据。回顾第 25 章，LINQ to SQL 使用 Table<T> 集合类来保存表的行。Entity Framework 采用类似方法，但它使用 ObjectSet<T> 集合类来保存行。设置 IsSynchronizedWithCurrentItem 属性可确保控件的 SelectedItem 属性与集合中的当前项保持同步。如果不将此属性设置为 True，则在应用程序启动并与集合建立绑定时，组合框不会自动显示此集合中的第一个项。

ItemsSource 当前具有空绑定。在第 24 章中，您定义了一个类的实例作为静态资源，并将该资源指定为绑定源。如果不指定绑定源，WPF 将绑定到控件 DataContext 属性中指定的对象。（请勿将控件的 DataContext 属性与 LINQ to SQL 用于与数据库通信的 DataContext 对象混淆；遗憾的是它们碰巧同名。）您将在代码中将控件的 DataContext 属性设置为 ObjectSet<Supplier> 集合对象。

ItemTemplate 属性指定用于显示从绑定源检索的数据的模板。在此示例中，suppliersList 控件将显示绑定源中的 SupplierID、CompanyName 和 ContactName 字段。

- 9. 修改 productsList ListView 的定义，并指定 IsSynchronizedWithCurrentItem 和 ItemsSource 属性：

```
<ListView ... Name="productsList" IsSynchronizedWithCurrentItem="True" ItemsSource="{Binding}" />
```

Supplier 实体类包含一个 EntityCollection<Product> 属性，用于引用供应商可提供的产品。（EntityCollection<T> 类与 LINQ to SQL 中的 EntitySet<T> 类非常相似。）您将在代码中将 productsList 控件的 DataContext 属性设置为当前选定的 Supplier 对象的 Products 属性。在后续练习中，您还将提供使用户能够添加和删除产品的功能。此代码将修改充当绑定源的产品列表。将 IsSynchronizedWithCurrentItem 属性设置为 True 可确保在用户添加新产品时列表中选中新创建的产品，或在用户删除产品时选中现有项。（如果将此属性设置为 False，则在删除产品后，列表中将没有任何项被选中，如果您的代码尝试访问当前选定的项，这可能会在您的应用程序中引起问题。）

- 10. 将下一行以粗体显示的 ListView.View 子元素（其中包含 GridView 和列定义）添加到 productsList 控件。请务必将 ListView 元素的闭合分隔符 (>) 替换为普通分隔符 (> ) 并添加终止 </ListView> 元素。

```
<ListView ... Name="productsList" ... >
    <ListView.View>
        <GridView>
            <GridViewColumns>
                <GridViewColumn Width="75" Header="Product ID">
                    <DisplayMemberBinding="{Binding Path=ProductID}" />
                </GridViewColumn>
                <GridViewColumn Width="225" Header="Name">
                    <DisplayMemberBinding="{Binding Path=ProductName}" />
                </GridViewColumn>
                <GridViewColumn Width="135" Header="Quantity Per Unit">
                    <DisplayMemberBinding="{Binding Path=QuantityPerUnit}" />
                </GridViewColumn>
                <GridViewColumn Width="75" Header="Unit Price">
                    <DisplayMemberBinding="{Binding Path=UnitPrice}" />
                </GridViewColumn>
            </GridViewColumns>
        </GridView>
    </ListView.View>
</ListView>
```

您可以通过设置 View 属性使 ListView 控件以各种格式显示数据。此 Extensible Application Markup Language (XAML) 代码使用 GridView 组件。GridView 以表格格式显示数据；表中的每一行都有一组由 GridViewColumn 属性定义的固定列。每个列都有自己的标题，用于显示列名。每个列的 DisplayMemberBinding 属性指定列应从绑定源显示的数据。

UnitPrice 列的数据是 Product 实体类中的 Decimal 属性。WPF 将此信息转换为字符串并应用默认数字格式。理想情况下，此列中的数据应显示为货币值。您可以通过创建转换器类来重新格式化 GridView 列中的数据。您在第 24 章中首次遇到转换器类，当时用于将枚举转换为字符串。此次，转换器类将把 decimal? 值转换为包含货币值表示形式的字符串。

- 11. 切换到显示 SupplierInfo.xaml.cs 文件的代码和文本编辑器窗口。在 SupplierInfo 类之后向此文件添加所示的 PriceConverter 类：

```
[ValueConversion(typeof(string), typeof(Decimal))]
class PriceConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter,
        System.Globalization.CultureInfo culture)
    {
        if (value != null)
            return String.Format("{0:C}", value);
        else
            return "";
    }

    public object ConvertBack(object value, Type targetType, object parameter,
        System.Globalization.CultureInfo culture)
    {
        throw new NotImplementedException();
    }
}
```

Convert 方法调用 String.Format 方法来创建使用计算机本地货币格式的字符串。用户不会实际修改列表视图中的单价，因此无需实现 ConvertBack 方法将字符串转换回 Decimal 值。

- 12. 返回显示 SupplierInfo.xaml 窗体的设计视图窗口。将以下 XML 命名空间声明添加到 Window 元素，并将 PriceConverter 类的实例定义为 Window 资源，如下一行以粗体显示：

```
<Window x:Class="Suppliers.SupplierInfo"
    ...
    xmlns:clr="clr-namespace:Suppliers"
    ...>
    <Window.Resources>
        <clr:PriceConverter x:Key="priceConverter" />
```



```
</Window.Resources>
...
</Window>
```

> **注意** 设计视图窗口会缓存控件和其他用户界面项的定义，并且不一定会立即识别添加到窗体的新命名空间。如果这种情况在设计视图窗口中导致错误，请在“生成”菜单上单击“生成解决方案”。这将刷新 WPF 缓存并应清除错误。

- 13. 修改单价 GridViewColumn 的定义，并将转换器类应用于绑定，如下文以粗体显示：

```
<GridViewColumn ... Header="Unit Price" DisplayMemberBinding="{Binding Path=UnitPrice, Converter={StaticResource priceConverter}}" />
```

您现在已完成窗体布局。接下来，您需要编写一些代码来检索窗体显示的数据，并且必须设置 suppliersList 和 productsList 控件的 DataContext 属性，以便绑定能够正确运行。

## 编写代码以检索供应商信息并建立数据绑定

- 1. 在 SupplierInfo.xaml 文件中，更改 Window 元素的定义并添加名为 Window_Loaded 的 Loaded 事件方法。（这是此方法的默认名称，在单击 <新建事件处理程序> 时生成。）Window 元素的 XAML 代码应如下所示：

```
<Window x:Class="Suppliers.SupplierInfo"
...
Title="Supplier Information" ... Loaded="Window_Loaded">
</Window>
```

- 2. 在显示 SupplierInfo.xaml.cs 文件的“代码和文本编辑器”窗口中，将以下 using 语句添加到文件顶部的列表中：

```
using System.ComponentModel;
using System.Collections;
```

- 3. 将下文以粗体显示的三个私有字段添加到 SupplierInfo 类中：

```
public partial class SupplierInfo : Window
{
 private NorthwindEntities northwindContext = null;
 private Supplier supplier = null;
 private IList productsInfo = null;
 ...
}
```

您将使用 northwindContext 变量连接到 Northwind 数据库并从 Suppliers 表中检索数据。supplier 变量保存 suppliersList 控件中显示的当前供应商的数据。productsInfo 变量保存当前显示的供应商提供的产品。它将绑定到 productsList 控件。

您可能会对 productsInfo 变量的此定义感到疑惑；毕竟，您在上一个练习中了解到，Supplier 类具有一个 EntityCollection<Product> 属性，您可以使用该属性访问供应商提供的产品。您实际上可以将此 EntityCollection<Product> 属性绑定到 productsList 控件，但这种方法有一个重要问题。我之前提到过，Supplier 和 Product 实体类通过 EntityObject 和 StructuralObject 类间接实现 INotifyPropertyChanging 和 INotifyPropertyChanged 接口。当将 WPF 控件绑定到数据源时，控件会自动订阅这些接口公开的事件，以便在数据更改时更新显示。但是，EntityCollection<Product> 类不实现这些接口，因此如果向供应商添加或从中删除任何产品，列表视图控件将不会更新。（但是，如果现有产品发生更改，则会更新，因为 EntityCollection<Product> 中的每个项都是 Product 对象，它会向其绑定的 WPF 控件发送相应的通知。）

- 4. 将下文以粗体显示的代码添加到 Window_Loaded 方法中：

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    this.northwindContext = new NorthwindEntities();
    suppliersList.DataContext = this.northwindContext.Suppliers;
}
```

当应用程序启动并加载窗口时，此代码会创建一个连接到 Northwind 数据库的 NorthwindEntities 变量。请记住，实体数据模型向导之前已创建此类。此类的默认构造函数从应用程序配置文件中读取数据库连接字符串。然后，该方法将 suppliersList 组合框的 DataContext 属性设置为 northwindContext 变量的 Suppliers ObjectSet 集合属性。此操作将解析组合框的绑定，并且该组合框使用的数据模板将显示集合中每个 Supplier 对象的 SupplierID、CompanyName 和 ContactName 值。

> 注意 如果控件是另一个控件的子控件（例如 ListView 中的 GridViewColumn），则只需设置父控件的 DataContext 属性。如果未设置子控件的 DataContext 属性，WPF 运行时将改用父控件的 DataContext。此技术使您可以在多个子控件和父控件之间共享数据上下文。
>
> 如果直接父控件没有数据上下文，WPF 运行时将检查祖父控件，依此类推，一直到定义窗体的 Window 控件。如果没有可用的数据上下文，则控件的任何数据绑定都将被忽略。

- 5. 返回到设计视图窗口。双击 suppliersList 组合框。此操作将创建 suppliersList_SelectionChanged 事件方法，该方法在用户在组合框中选择不同项时运行。

- 6. 在“代码和文本编辑器”窗口中，将下文以粗体显示的语句添加到 suppliersList_SelectionChanged 方法中：

```
private void suppliersList_SelectionChanged(object sender,
    SelectionChangedEventArgs e)
{
    this.supplier = suppliersList.SelectedItem as Supplier;
    this.northwindContext.LoadProperty<Supplier>(this.supplier, s => s.Products);
    this.productsInfo = ((IListSource)supplier.Products).GetList();
    productsList.DataContext = this.productsInfo;
}
```

此方法从组合框中获取当前选定的供应商，并将该供应商的 EntityCollection<Product> 属性中的数据复制到 productsInfo 变量。EntityCollection<Product> 类实现 IListSource 接口，该接口提供 GetList 方法，用于将实体集中的数据复制到 IList 对象。与 LINQ to SQL 类似，实例化实体时不会自动检索与实体相关的任何数据。在此情况下，这意味着每当应用程序从数据库获取 Supplier 实体的数据时，它不会自动检索与该供应商相关的产品数据。您在第 25 章中了解到，LINQ to SQL 提供 DataLoadOptions 类的 LoadWith 方法，用于指定从数据库读取行时应检索的相关数据。实体框架提供 ObjectContext 类的泛型 LoadProperty<T> 方法，该方法执行基本相同的任务。前面代码中的第二条语句会导致实体框架在每次获取供应商时检索与该供应商关联的产品。

最后，该代码将 productsList 控件的 DataContext 属性设置为此产品列表。此语句使 productsList 控件能够显示产品列表中的项。

- 7. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。窗体运行时，应显示第一个供应商（Exotic Liquids）的产品。窗体应如下图所示。

![](img/463ad6792591f4a313df4fe3bda5f9d3_612_0.png)

- 8. 从组合框中选择不同的供应商，并验证列表视图是否显示该供应商的产品。浏览完数据后，关闭窗体并返回到 Visual Studio 2010。

## 使用 LINQ to Entities 查询数据

上一个练习使用数据绑定通过实体框架获取和显示信息，而不是显式创建和运行 LINQ 查询。但是，如前所述，您也可以使用 LINQ to Entities 从使用实体框架构建的数据模型中检索信息。语法与 LINQ to SQL 类似，主要区别在于，LINQ to Entities 查询基于 ObjectQuery<T> 对象，其中 T 是 EntityType 类型。

例如，您可以从前面示例中所示的 NorthwindEntities ObjectContext 的 Products ObjectSet 中检索产品名称列表，并按如下方式显示：

```
NorthwindEntities northwindContext = new NorthwindEntities();
ObjectQuery<Product> products = northwindContext.Products;
var productNames = from p in products
                   select p.ProductName;
foreach (var name in productNames)
{
    Console.WriteLine("Product name: {0}", name);
}
```

> > 注意 严格来说，NorthwindEntities 类的 Products 属性的类型为 ObjectSet<Product>。但是，ObjectSet<T> 类型继承自 ObjectQuery<T>，因此您可以安全地将 Products 属性分配给 ObjectQuery<Product> 变量。





LINQ to Entities 支持大多数标准 LINQ 查询运算符，尽管 Visual Studio 2010 随附的文档中描述了少数例外。您可以联接来自多个表的数据，对结果进行排序，并执行分组数据和计算聚合值等操作。有关更多信息，请参阅第 20 章，“使用查询表达式查询内存中数据”。

Suppliers 应用程序的下一步是提供功能，使用户能够修改产品详细信息、删除产品和创建新产品。在执行这些操作之前，您需要了解如何使用 Entity Framework 更新数据。

## 使用数据绑定修改数据

Entity Framework 与数据库提供双向通信通道。您已了解如何将数据绑定与 Entity Framework 配合使用以获取数据，但您也可以修改已检索的信息，并将这些更改发送回数据库。

### 更新现有数据

使用 ObjectContext 对象检索数据时，从此数据创建的对象将保存在应用程序内的内存缓存中。您可以像更改任何普通对象的值一样（通过设置其属性）更改此缓存中对象的值。但是，在内存中更新对象不会更新数据库。要将更改持久化到数据库，您需要生成适当的 SQL UPDATE 命令，并安排由数据库服务器执行这些命令。使用 Entity Framework 可以非常轻松地完成此操作。以下代码片段显示了一个 LINQ to Entities 查询，用于获取产品编号 14。然后，代码将产品名称更改为“Bean Curd”（在 Northwind 数据库中，产品 14 原名为“Tofu”），并将更改发送回数据库：

```
NorthwindEntities northwindContext = new NorthwindEntities();
Product product = northwindContext.Products.Single(p => p.ProductID == 14);
product.ProductName = "Bean Curd";
northwindContext.SaveChanges();
```

此代码示例中的关键语句是对 ObjectContext 对象的 SaveChanges 方法的调用。（请记住，NorthwindEntities 继承自 ObjectContext。）当您修改通过运行查询填充的实体对象中的信息时，管理用于运行原始查询的连接的 ObjectContext 对象会跟踪您对数据所做的更改。SaveChanges 方法将这些更改传播回数据库。在幕后，ObjectContext 对象构造并执行 SQL UPDATE 语句。

如果获取并修改多个产品，则只需在最后一次修改后调用一次 SaveChanges。SaveChanges 方法将所有更新合并在一起。ObjectContext 对象创建一个数据库事务，并在该事务中执行所有 SQL UPDATE 语句。如果任何更新失败，则事务中止，SaveChanges 方法所做的所有更改在数据库中回滚，并且 SaveChanges 方法引发异常。如果所有更新都成功，则事务提交，更改在数据库中变为永久。您应当注意，如果 SaveChanges 方法失败，只有数据库会回滚；您的更改仍然存在于内存中的实体对象中。SaveChanges 方法失败时引发的异常提供了一些有关失败原因的信息。您可以尝试纠正问题并再次调用 SaveChanges。

ObjectContext 类还提供 Refresh 方法。使用此方法，您可以从数据库重新填充缓存中的 EntityObject 集合，并丢弃所做的任何更改。使用方法如下：

```
northwindContext.Refresh(RefreshMode.StoreWins, northwindContext.Products);
```

第一个参数是 System.Data.Objects.RefreshMode 枚举的成员。指定 RefreshMode.StoreWins 值将强制从数据库刷新数据。第二个参数是要刷新的缓存中的实体。

> 提示：更改跟踪是 ObjectContext 对象可能执行的开销较大的操作。如果您知道不会修改数据（例如，您的应用程序生成只读报告），则可以通过将 MergeOption 属性设置为 MergeOption.NoTracking 来禁用 EntityObject 对象的更改跟踪，如下所示：
> northwindContext.Suppliers.MergeOption = MergeOption.NoTracking;
> 您可以对禁用更改跟踪的实体进行更改，但调用 SaveChanges 时不会保存这些更改，并且应用程序退出时这些更改将丢失。

## 处理冲突更新

更新操作失败可能有多种原因，但最常见的原因之一是两个用户同时尝试更新相同数据时发生冲突。如果您考虑运行使用 Entity Framework 的应用程序时会发生什么，就可以看出冲突的可能性很大。当您通过 ObjectContext 对象检索数据时，数据会缓存在应用程序的内存中。另一个用户可以执行相同的查询并检索相同的数据。如果您们都修改了数据，然后都调用 SaveChanges 方法，那么其中一人将在数据库中覆盖另一人所做的更改。这种现象称为丢失更新。

这种现象发生的原因是 Entity Framework 实现了乐观并发控制。换句话说，当它从数据库获取数据时，不会在数据库中锁定该数据。这种并发形式允许其他用户同时访问相同数据，但假设两个用户更改相同数据的概率很小（因此称为乐观并发控制）

乐观并发控制的对立面是悲观并发控制。在此方案中，数据在获取时会在数据库中锁定，其他并发用户无法访问它。这种方法保证您不会丢失任何更改，但它有些极端。

Entity Framework 不直接支持悲观并发控制。相反，它提供了一种中间方案。EntityObject 类中的每个项都有一个名为 Concurrency Mode（并发模式）的属性。默认情况下，Concurrency Mode 设置为 None，但您可以使用 Entity Framework 设计器将其更改为 Fixed。以下图像显示了您之前构建的实体模型。用户已单击 Product 实体中的 ProductName 项，并在“属性”窗口中将 Concurrency Mode 属性更改为 Fixed。

![](img/463ad6792591f4a313df4fe3bda5f9d3_615_0.png)

当应用程序修改 Products EntityObject 类实例中 ProductName 属性的值时，Entity Framework 会在缓存中保留此属性原始值的副本。为属性设置 Concurrency Mode 时，当应用程序调用 ObjectContext 对象的 SaveChanges 方法时，Entity Framework 使用缓存中的原始值副本来验证数据库中相应行的列自获取以来未被另一用户更改。如果未更改，则更新该行。如果列已更改，SaveChanges 方法将停止并引发 OptimisticConcurrencyException 异常。发生这种情况时，SaveChanges 方法在数据库中所做的所有更改都将撤销，尽管更改仍保留在应用程序的缓存中。

当出现 OptimisticConcurrencyException 异常时，可以通过检查异常对象的 StateEntries 属性来确定哪个实体导致了冲突。此属性包含 ObjectStateEntry 对象的集合。ObjectStateEntry 类本身包含多个属性。最重要的是 Entity 属性（包含导致冲突的实体的引用）、CurrentValues 属性（包含实体的修改后数据）和 OriginalValues 属性（包含最初从数据库检索的实体数据）。

解决冲突的推荐方法是使用 Refresh 方法从数据库重新加载缓存，然后再次调用 SaveChanges。Refresh 方法使用数据库中的最新值重新填充指定实体（作为第二个参数传递）的原始值。如果用户进行了大量更改，您可能不希望强制用户重新输入。幸运的是，Refresh 方法的 RefreshMode 参数使您能够处理这种情况。RefreshMode 枚举定义了两个值：

- **StoreWins** 实体的当前值将被数据库中的最新值覆盖。用户对实体所做的任何更改都将丢失。
- **ClientWins** 实体的当前值不会被数据库中的值覆盖。用户对实体所做的任何更改都将保留在缓存中，并在下次调用 SaveChanges 时传播到数据库。

以下代码显示了一个示例，该示例尝试修改 ProductID 为 14 的 Products ObjectSet 中产品的名称，然后将此更改保存到数据库。如果另一用户已修改相同数据，则 OptimisticConcurrencyException 处理程序将刷新缓存中的原始值，但保留缓存中当前值中的修改后数据，然后再次调用 SaveChanges。

```
NorthwindEntities northwindContext = new NorthwindEntities();

try
{
    Product product = northwindContext.Products.Single(p => p.ProductID == 14);
    product.ProductName = "Bean Curd";
    northwindContext.SaveChanges();
}
catch (OptimisticConcurrencyException ex)
{
    northwindContext.Refresh(RefreshMode.ClientWins, northwindContext.Products);
    northwindContext.SaveChanges();
}
```





## 添加和删除数据

> 重要 当实体框架检测到第一个冲突时，它会停止并引发 OptimisticConcurrencyException 异常。如果您已更改多行，后续对 SaveChanges 方法的调用可能会检测到更多冲突。此外，在 OptimisticConcurrencyException 异常处理程序中，Refresh 和 SaveChanges 调用之间，另一用户可能更改了数据的可能性很小。在商业应用程序中，您还应准备好捕获此异常。

除了修改现有数据外，实体框架还使您能够向 ObjectSet 集合添加新项，并从 ObjectSet 集合中删除项。

使用实体框架生成实体模型时，每个实体的定义都包含一个名为 CreateXXX 的工厂方法（其中 XXX 是实体类的名称），您可以使用该方法创建新实体。此方法要求您为底层数据库中的每个强制性（非 NULL）列提供参数。您可以使用实体类公开的属性设置其他列的值。您可以使用 AddObject 方法将新实体添加到 ObjectSet 集合中。要将新实体保存到数据库，请在 ObjectContext 对象上调用 SaveChanges 方法。

以下代码示例创建一个新的 Product 实体，并将其添加到由 NorthwindEntities 上下文对象维护的集合中的产品列表中。该代码还将新对象的引用添加到 SupplierID 为 1 的供应商。（Add 方法由实体框架提供，用于帮助维护实体之间的关系。）SaveChanges 方法将新产品插入数据库。

```csharp
NorthwindEntities northwindContext = new NorthwindEntities();
Product newProduct = Product.CreateProduct(0, "Fried Bread", false);
newProduct.UnitPrice = 55;
newProduct.QuantityPerUnit = "10 boxes";
ObjectSet<Product> products = northwindContext.Products;
products.AddObject(newProduct);
Supplier supplier = northwindContext.Suppliers.Single(s => s.SupplierID == 1);
supplier.Products.Add(newProduct);
northwindContext.SaveChanges();
```

> 注意 在此示例中，CreateProduct 方法的第一个参数是 ProductID。在 Northwind 数据库中，ProductID 是 IDENTITY 列。当您调用 SaveChanges 时，SQL Server 会为该列生成其自己的唯一值并丢弃您指定的值。

从 ObjectSet 集合中删除实体对象非常简单。您调用 DeleteObject 方法并指定要删除的实体。以下代码删除 ProductID 大于或等于 79 的所有产品。当 SaveChanges 方法运行时，产品将从数据库中删除。

```csharp
NorthwindEntities northwindContext = new NorthwindEntities();
var productList = from p in northwindContext.Products
where p.ProductID >= 79
select p;
ObjectSet<Product> products = northwindContext.Products;
foreach (var product in productList)
{
    products.DeleteObject(product);
}
northwindContext.SaveChanges();
```

删除与其他表具有关系的表中的行时要小心，因为此类删除在更新数据库时可能导致引用完整性错误。例如，在 Northwind 数据库中，如果您尝试删除当前正在供应产品的供应商，更新将失败。您必须先从供应商中删除所有产品。您可以通过使用 Supplier 类的 Remove 方法来实现这一点。（与 Add 方法一样，Remove 方法也由实体框架提供。）

在添加或删除数据后保存更改时如果发生错误，SaveChanges 方法会引发 UpdateException 异常。您应准备好捕获此异常。

您现在拥有足够的知识来完成 Suppliers 应用程序。

## 编写代码以修改、删除和创建产品

- 1. 返回 Visual Studio 2010 中的 Suppliers 应用程序，并在设计视图窗口中显示 SupplierInfo.xaml 文件。

- 2. 在 XAML 窗格中，修改 productsList 控件的定义以捕获 KeyDown 事件并调用名为 productsList_KeyDown 的事件方法。（这是事件方法的默认名称。）

- 3. 在代码和文本编辑器窗口中，将以下以粗体显示的代码添加到 productsList_KeyDown 方法中：

```csharp
private void productsList_KeyDown(object sender, KeyEventArgs e)
{
    switch (e.Key)
    {
        case Key.Enter: editProduct(this.productsList.SelectedItem as Product);
            break;
        case Key.Insert: addNewProduct();
            break;
        case Key.Delete: deleteProduct(this.productsList.SelectedItem as Product);
            break;
    }
}
```

此方法检查用户按下的键。如果用户按下 Enter 键，代码会调用 editProduct 方法，并将产品详细信息作为参数传递。如果用户按下 Insert 键，代码会调用 addNewProduct 方法为当前供应商创建并添加新产品到列表中；如果用户按下 Delete 键，代码会调用 deleteProduct 方法删除产品。您将在接下来的几个步骤中编写 editProduct、addNewProduct 和 deleteProduct 方法。

- 4. 返回设计视图窗口。在 XAML 窗格中，修改 productsList 控件的定义以捕获 MouseDoubleClick 事件并调用名为 productsList_MouseDoubleClick 的事件方法。（同样，这是事件方法的默认名称。）

- 5. 在代码和文本编辑器窗口中，将以下以粗体显示的语句添加到 productsList_MouseDoubleClick 方法中：

```csharp
private void productsList_MouseDoubleClick(object sender, KeyEventArgs e)
{
    editProduct(this.productsList.SelectedItem as Product);
}
```

此方法只是调用 editProduct 方法。这是为用户提供的便利，用户自然期望通过双击来编辑数据。

- 6. 将 deleteProduct 方法添加到 SupplierInfo 类中，如下所示：

```csharp
private void deleteProduct(Product product)
{
    MessageBoxResult response = MessageBox.Show(
        String.Format("Delete {0}?", product.ProductName),
        "Confirm", MessageBoxButton.YesNo,
        MessageBoxImage.Question,
        MessageBoxResult.No);
    if (response == MessageBoxResult.Yes)
    {
        this.northwindContext.Products.DeleteObject(product);
        saveChanges.IsEnabled = true;
    }
}
```

此方法提示用户确认是否确实要删除当前选定的产品。if 语句调用 Products ObjectSet 集合的 DeleteObject 方法。最后，该方法激活 saveChanges 按钮。在后续步骤中，您将为此按钮添加功能，以将对 Products ObjectSet 集合所做的更改发送回数据库。

- 7. 在“项目”菜单上，单击“添加类”。在“添加新项 – Suppliers”对话框中，选择“窗口 (WPF)”模板，在“名称”框中键入 ProductForm.xaml，然后单击“添加”。

添加和编辑产品有多种方法。ListView 控件中的列是只读文本项，但您可以创建包含文本框或其他可启用用户输入的控件的自定义列表视图。然而，最简单的策略是创建另一个表单，使用户能够编辑或添加产品的详细信息。

- 8. 在设计视图窗口中，单击 ProductForm 表单，并在“属性”窗口中，将 ResizeMode 属性设置为 NoResize，将 Height 属性设置为 225，将 Width 属性设置为 515。

- 9. 在表单上的任意位置添加三个 Label 控件、三个 TextBox 控件和两个 Button 控件。使用“属性”窗口，将这些控件的属性设置为下表中显示的值。

| 控件 | 属性 | 值 |
|---|---|---|
| label1 | Content | 产品名称 |
| label1 | Height | 23 |
| label1 | Width | 120 |
| label1 | Margin | 17,20,0,0 |
| label1 | VerticalAlignment | 顶部 |
| label1 | HorizontalAlignment | 左侧 |
| label2 | Content | 每单位数量 |
| label2 | Height | 23 |
| label2 | Width | 120 |
| label2 | Margin | 17,60,0,0 |
| label2 | VerticalAlignment | 顶部 |
| label2 | HorizontalAlignment | 左侧 |
| label3 | Content | 单价 |
| label3 | Height | 23 |
| label3 | Width | 120 |
| label3 | Margin | 17,100,0,0 |
| label3 | VerticalAlignment | 顶部 |
| label3 | HorizontalAlignment | 左侧 |
| textBox1 | Name | productName |
| textBox1 | Height | 21 |
| textBox1 | Width | 340 |
| textBox1 | Margin | 130,24,0,0 |





| 控件 | 属性 | 值 |
|---|---|---|
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| textBox2 | Name | quantityPerUnit |
| | Height | 21 |
| | Width | 340 |
| | Margin | 130,64,0,0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| textBox3 | Name | unitPrice |
| | Height | 21 |
| | Width | 120 |
| | Margin | 130,104,0,0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| button1 | Name | ok |
| | Content | 确定 |
| | Height | 23 |
| | Width | 75 |
| | Margin | 130,150,0,0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| button2 | Name | cancel |
| | Content | 取消 |
| | Height | 23 |
| | Width | 75 |
| | Margin | 300,150,0,0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |

窗体在设计视图窗口中应如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_622_0.png)

## 10. 双击“确定”按钮以创建单击事件的事件处理程序。在显示 ProductForm.xaml.cs 文件的代码和文本编辑器窗口中，添加以下代码：

```csharp
private void ok_Click(object sender, RoutedEventArgs e)
{
    if (String.IsNullOrEmpty(this.productName.Text))
    {
        MessageBox.Show("The product must have a name", "Error",
            MessageBoxButton.OK, MessageBoxImage.Error);
        return;
    }

    decimal result;
    if (!Decimal.TryParse(this.unitPrice.Text, out result))
    {
        MessageBox.Show("The price must be a valid number", "Error",
            MessageBoxButton.OK, MessageBoxImage.Error);
        return;
    }

    if (result < 0)
    {
        MessageBox.Show("The price must not be less than zero", "Error",
            MessageBoxButton.OK, MessageBoxImage.Error);
        return;
    }

    this.DialogResult = true;
}
```

应用程序将通过调用 ShowDialog 方法显示此窗体。此方法以模式对话框的形式显示窗体。当用户单击窗体上的按钮时，如果单击事件的代码设置了 DialogResult 属性，则窗体会自动关闭。如果用户单击“确定”，此方法将对用户输入的信息执行一些简单验证。数据库中的“数量/单位”列接受 null 值，因此用户可以将窗体上的此字段留空。如果用户输入有效的产品名称和价格，该方法将窗体的 DialogResult 属性设置为 true。此值将传回给 ShowDialog 方法调用。

- 11. 返回显示 ProductForm.xaml 文件的设计视图窗口。选择“取消”按钮，并在属性窗口中将 IsCancel 属性设置为 true。（选择复选框。）

如果用户单击“取消”按钮，它会自动关闭窗体，并向 ShowDialog 方法返回 DialogResult 值 false。

- 12. 切换到显示 SupplierInfo.xaml.cs 文件的代码和文本编辑器窗口。将此处显示的 addNewProduct 方法添加到 SupplierInfo 类中：

```csharp
private void addNewProduct()
{
    ProductForm pf = new ProductForm();
    pf.Title = "New Product for " + supplier.CompanyName;
    if (pf.ShowDialog() == true)
    {
        Product newProd = new Product();
        newProd.ProductName = pf.productName.Text;
        newProd.QuantityPerUnit = pf.quantityPerUnit.Text;
        newProd.UnitPrice = Decimal.Parse(pf.unitPrice.Text);
        this.supplier.Products.Add(newProd);
        this.productInfo.Add(newProd);
        saveChanges.IsEnabled = true;
    }
}
```

addNewProduct 方法创建 ProductForm 窗体的新实例，将此窗体的 Title 属性设置为包含供应商的名称，然后调用 ShowDialog 方法以模式对话框形式显示窗体。如果用户输入一些有效数据并单击窗体上的“确定”按钮，则 if 块中的代码会创建一个新的 Product 对象，并使用 ProductForm 实例中的信息对其填充。然后，该方法将其添加到当前供应商的 Products 集合中，并将其添加到窗体上列表视图控件显示的列表中。最后，代码激活“保存更改”按钮。在后续步骤中，您将向此按钮的单击事件处理程序添加代码，以便用户可以将更改保存回数据库。

- 13. 将此处显示的 editProduct 方法添加到 SupplierInfo 类中：

```csharp
private void editProduct(Product product)
{
    ProductForm pf = new ProductForm();
    pf.Title = "Edit Product Details";
    pf.productName.Text = product.ProductName;
    pf.quantityPerUnit.Text = product.QuantityPerUnit;
    pf.unitPrice.Text = product.UnitPrice.ToString();
    if (pf.ShowDialog() == true)
    {
        product.ProductName = pf.productName.Text;
        product.QuantityPerUnit = pf.quantityPerUnit.Text;
        product.UnitPrice = Decimal.Parse(pf.unitPrice.Text);
        saveChanges.IsEnabled = true;
    }
}
```

editProduct 方法也会创建 ProductForm 窗体的一个实例。这次，除了设置 Title 属性外，代码还会使用当前选定产品的信息填充窗体上的字段。显示窗体后，用户可以编辑这些值。如果用户单击“确定”按钮关闭窗体，则 if 块中的代码会在激活“保存更改”按钮之前，将新值复制回当前选定的产品。请注意，这次您不需要手动更新产品列表信息中的当前项，因为 Product 类会自动将其数据的更改通知列表视图控件。

- 14. 返回显示 SupplierInfo.xaml 文件的设计视图窗口。双击“保存更改”按钮以创建单击事件处理程序方法。

- 15. 在代码和文本编辑器窗口中，将以下 using 语句添加到文件顶部的列表中：

```csharp
using System.Data;
using System.Data.Objects;
```

这些命名空间包含 Entity Framework 使用的许多类型。

- 16. 查找 saveChanges_Click 方法，并将此处以粗体显示的代码添加到此方法中：

```csharp
private void saveChanges_Click(object sender, RoutedEventArgs e)
{
    try
    {
        this.northwindContext.SaveChanges();
        saveChanges.IsEnabled = false;
    }
    catch (OptimisticConcurrencyException)
    {
        this.northwindContext.Refresh(RefreshMode.ClientWins,
            this.northwindContext.Products);
        this.northwindContext.SaveChanges();
    }
    catch (UpdateException uEx)
    {
        MessageBox.Show(uEx.InnerException.Message, "Error saving changes");
        this.northwindContext.Refresh(RefreshMode.StoreWins,
            northwindContext.Products);
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message, "Error saving changes");
        this.northwindContext.Refresh(RefreshMode.StoreWins,
            this.northwindContext.Products);
    }
}
```

此方法调用 ObjectContext 对象的 SaveChanges 方法，将所有更改发送回数据库。异常处理程序会捕获可能发生的任何异常。OptimisticConcurrencyException 处理程序使用前面描述的策略来刷新缓存并再次保存更改。UpdateException 处理程序向用户报告错误，然后通过指定 RefreshMode.StoreWins 参数从数据库刷新缓存。（这会导致用户所做的更改被丢弃。）请注意，此异常最有意义的数据保存在异常的 InnerException 属性中（尽管您可能不希望向用户显示此类信息！）。如果发生任何其他类型的异常，Exception 处理程序会显示一条简单消息，并从数据库刷新缓存。

## 测试 Suppliers 应用程序

- 1. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。当显示由 Exotic Liquids 供应的产品的窗体出现时，单击产品 3（茴香糖浆），然后按 Enter 或双击该行。“编辑产品详细信息”窗体应出现。将“单价”字段的值更改为 12.5，然后单击“确定”。验证新价格是否已复制回列表视图。

- 2. 按 Insert 键。“Exotic Liquids 的新产品”窗体应出现。输入产品名称、每单位数量和价格，然后单击“确定”。验证新产品是否已添加到列表视图。产品 ID 列中的值应为 0。此值是数据库中的标识列，因此在保存更改时，SQL Server 将为该列生成其自身的唯一值。

- 3. 单击“保存更改”。保存数据后，新产品的 ID 将显示在列表视图中。

- 4. 单击新产品，然后按 Delete 键。在“确认”对话框中，单击“是”。验证产品是否从窗体中消失。再次单击“保存更改”，并验证操作是否在没有任何错误的情况下完成。随意尝试为其他供应商添加、删除和编辑产品。在单击“保存更改”之前，您可以进行多次修改——SubmitChanges 方法会保存自检索数据或上次保存以来所做的所有更改。

**提示** 如果您意外删除了或覆盖了想要保留的产品的数据，请在不单击“保存更改”的情况下关闭应用程序。请注意，按原样编写的应用程序在用户尝试在先保存更改之前退出时，不会向用户发出警告。或者，您可以向应用程序添加一个“放弃更改”按钮，该按钮调用 northwindContext ObjectContext 对象的 Refresh 方法以从数据库重新填充其表，如上一练习中的异常处理程序所示。

- 5. 关闭窗体，然后返回到 Visual Studio 2010。





在本章中，你学习了如何使用 Entity Framework 为数据库生成实体模型。你了解了如何在 WPF 应用程序中通过将控件绑定到实体集合来使用实体模型。你还了解了如何使用 LINQ to Entities 通过实体模型访问数据。

- 如果要继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 27 章。
- 如果要立即退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到“保存”对话框，单击“是”并保存项目。

## 第 26 章 快速参考

| 目的 | 操作 |
|---|---|
| 使用 Entity Framework 创建实体类 | 使用 ADO.NET 实体数据模型模板向项目添加新类。使用实体模型向导连接到包含要建模的表的数据库，并选择所需的表。 |
| 在 WPF 控件中显示实体对象或集合中的数据 | 为控件的相应属性定义绑定。如果控件显示对象列表，请将控件的 DataContext 属性设置为实体对象集合。如果控件显示单个对象的数据，请将控件的 DataContext 属性设置为实体对象，并在绑定的 Path 属性中指定要显示的实体对象属性。 |
| 使用 Entity Framework 修改数据库中的信息 | 首先执行以下操作之一：
* 要更新数据库表中的某一行，请将该行的数据提取到实体对象中，并将新值分配给实体对象的相应属性。
* 要向数据库表中插入新行，请使用为此实体类生成的 CreateXXX 工厂方法（其中 XXX 是实体名称）创建相应实体对象的新实例。设置其属性，然后调用相应 ObjectSet 集合的 AddObject 方法，将新实体对象作为参数指定。
* 要从数据库表中删除某一行，请调用相应 ObjectSet 集合的 DeleteObject 方法，将要删除的实体对象作为参数指定。
然后，在完成所有更改后，调用 ObjectContext 对象的 SaveChanges 方法，将修改传播到数据库。 |
| 使用 Entity Framework 更新数据库时处理冲突 | 为 OptimisticConcurrencyException 提供处理程序。在异常处理程序中，调用 ObjectContext 对象的 Refresh 方法从数据库中检索缓存中原始值的最新数据，然后再次调用 SaveChanges。 |

# 第 VI 部分
使用 Visual Studio 2010 构建专业解决方案

- 在本部分中：
- 任务并行库简介 ........................ 599
- 执行并行数据访问 ............................ 649
- 创建和使用 Web 服务 ........................... 683

## 任务并行库简介

完成本章后，你将能够

- 描述在应用程序中实现并行操作所带来的好处。
- 解释任务并行库如何为实现可利用多处理器内核的应用程序提供最佳平台。
- 使用 Task 类在应用程序中创建和运行并行操作。
- 使用 Parallel 类将一些常见的编程结构并行化。
- 在图形用户界面 (GUI) 应用程序中将任务与线程结合使用，以提高响应能力和吞吐量。
- 取消长时间运行的任务，并处理并行操作引发的异常。

你现在已经了解了如何使用 Microsoft Visual C# 构建提供图形用户界面并能够管理数据库中数据的应用程序。这些是大多数现代系统的常见功能。然而，随着技术的进步，用户的要求也在提高，使他们能够执行日常操作的应用程序需要提供越来越复杂的解决方案。在本书的最后一部分，你将了解 .NET Framework 4.0 引入的一些高级功能。特别是，在本章中，你将了解如何通过使用任务并行库来提高应用程序中的并发性。在下一章中，你将了解如何将 .NET Framework 提供的并行扩展与语言集成查询 (LINQ) 结合使用，以提高数据访问操作的吞吐量。在最后一章中，你将了解 Windows 通信基础，用于构建可以包含在多台计算机上运行的服务的分布式解决方案。作为附加内容，附录（随光盘提供）描述了如何使用动态语言运行时构建 C# 应用程序和组件，这些应用程序和组件可以与使用其他语言构建的服务进行互操作，这些语言在 .NET Framework 提供的结构之外运行，例如 Python 和 Ruby。

在本书前面的大部分章节中，你学习了如何使用 C# 编写以单线程方式运行的程序。所谓“单线程”，是指在任一时间点，程序一直在执行单条指令。这并不总是应用程序采用的最高效方法。例如，你在第 23 章“收集用户输入”中了解到，如果你的程序正在等待用户单击 Windows Presentation Foundation (WPF) 窗体上的按钮，那么在等待期间它可能可以执行其他工作。但是，如果单线程程序必须执行耗时且占用处理器密集的计算，它无法响应用户在窗体中输入数据或单击菜单项。对用户来说，应用程序似乎已冻结。只有在计算完成后，用户界面才会重新响应。能够同时执行多个任务的应用程序可以更好地利用计算机上可用的资源，运行速度更快，并且响应能力更强。此外，如果你能将某些单独任务划分为可以并发运行的并行执行路径，这些任务可能运行得更快。在第 23 章中，你了解了 WPF 如何利用线程来提高图形用户界面的响应能力。在本章中，你将学习如何使用任务并行库在程序中实现更通用的多任务形式，该形式适用于计算密集型应用程序，而不仅仅是那些涉及管理用户界面的应用程序。

## 为何使用并行处理来执行多任务？

如前所述，你可能希望在应用程序中执行多任务的两个主要原因是：

- **提高响应能力** 你可以通过将程序划分为并发执行线程，并允许每个线程依次运行一小段时间，来让应用程序的用户觉得程序正在同时执行多个任务。这是许多经验丰富的 Windows 开发者熟悉的传统协作模型。然而，这并非真正的多任务处理，因为处理器在线程之间共享，而且这种方法的协作性质要求每个线程执行的代码表现得当。如果一个线程以牺牲其他线程为代价主导 CPU 和可用资源，那么这种方法的优势就会丧失。要编写始终如一地遵循此模型的行为良好的应用程序，有时是困难的。

- **提高可伸缩性** 你可以通过高效利用可用的处理资源，并使用这些资源来缩短执行应用程序部分所需的时间，从而提高可伸缩性。开发人员可以确定应用程序的哪些部分可以并行执行，并安排它们并发运行。随着更多计算资源的添加，可以并行运行更多任务。直到最近，此模型仅适用于要么拥有多个 CPU、要么能够将处理分布到联网在一起的不同计算机上的系统。在这两种情况下，你都必须使用一种安排并行任务之间协调的模型。Microsoft 提供了一种名为高性能计算 (HPC) Server 2008 的专用 Windows 版本，它使组织能够构建可以分布并行执行任务的服务器群集。开发人员可以使用 Microsoft 实现的消息传递接口 (MPI)（一种众所周知的与语言无关的通信协议）来构建基于并行任务的应用程序，这些任务通过发送消息相互协调和协作。基于 Windows HPC Server 2008 和 MPI 的解决方案非常适合大型计算密集型工程和科学应用程序，但对于较小规模的桌面系统来说，它们成本高昂。





根据这些描述，你可能会得出结论，为桌面应用程序构建多任务解决方案最具成本效益的方法是使用协作式多线程方法。然而，多线程方法最初只是作为一种提供响应能力的机制而设计的——为了使单处理器计算机能够确保每个任务都能公平地获得处理器时间。它不太适合多处理器机器，因为它并未设计为在处理器之间分配负载，因此扩展性不佳。在多处理器桌面机器价格昂贵（因此相对罕见）的时代，这并不是问题。然而，这种情况正在发生变化，我将简要说明。

## 多核处理器的兴起

十年前，一台像样的个人电脑价格在500美元到1000美元之间。今天，即使在十年的价格通胀之后，一台像样的个人电脑价格仍然差不多。如今典型PC的规格可能包括运行速度在2 GHz到3 GHz之间的处理器、500 GB硬盘存储、4 GB内存、高速高分辨率图形以及可重写DVD驱动器。十年前，典型机器的处理器速度在500 MHz到1 GHz之间，80 GB是大容量硬盘，Windows在256 MB或更少内存下也能运行得相当不错，而可重写CD驱动器的价格远超100美元。（可重写DVD驱动器罕见且极其昂贵。）这就是技术进步的乐趣：硬件越来越快、越来越强大，价格却越来越便宜。

这并非新趋势。1965年，Intel联合创始人Gordon E. Moore撰写了一篇题为“Cramming more components onto integrated circuits”的论文，讨论了元件日益微型化如何使更多晶体管能够嵌入硅芯片，以及随着技术变得更易获得，生产成本下降将如何导致经济学原则要求在1975年前将多达65,000个元件集成到单个芯片上。Moore的观察促成了通常被称为“Moore’s Law”的格言，其基本含义是：可以廉价地放置在集成电路上的晶体管数量将呈指数级增长，大约每两年翻一番。（实际上，Gordon Moore最初比这更乐观，曾假设晶体管数量可能每年翻一番，但他后来修正了计算。）将晶体管紧密排列的能力，带来了在它们之间更快速传递数据的能力。这意味着我们可以期待芯片制造商以几乎不间断的速度生产出更快、更强大的微处理器，使软件开发人员能够编写越来越复杂、运行速度更快的软件。

关于电子元件微型化的Moore’s Law，即使在40多年后仍然成立。然而，物理学开始介入。当晶体管在单个芯片上无论多小或多么密集地排列，都无法再更快地传输信号时，就会达到一个极限。对软件开发人员来说，这一限制最明显的结果是处理器不再变快了。六年前，快速处理器的运行速度为3 GHz。今天，快速处理器的运行速度仍为3 GHz。

处理器在组件之间传输数据的速度受到限制，这促使芯片公司寻找增加处理器工作量的替代机制。结果是，大多数现代处理器现在都有两个或更多处理器核心。实际上，芯片制造商已将多个处理器放在同一芯片上，并添加了必要的逻辑以使它们能够相互通信和协调。双核处理器（两个核心）和四核处理器（四个核心）现在很常见。拥有8、16、32和64个核心的芯片已可用，并且预计这些芯片的价格在不久的将来将大幅下降。因此，尽管处理器不再提速，但你现在可以期望在单个芯片上获得更多处理器。

这对编写C#应用程序的开发人员意味着什么？

在多核处理器出现之前，单线程应用程序只需在更快的处理器上运行即可提速。使用多核处理器后，情况不再如此。单线程应用程序在具有相同时钟频率的单核、双核或四核处理器上运行速度相同。区别在于，在双核处理器上，一个处理器核心将处于空闲状态，而在四核处理器上，三个核心将只是空转等待工作。为了充分利用多核处理器，你需要编写能够利用多任务的应用程序。

## 在桌面应用程序中实现多任务

多任务是指同时做多件事的能力。这是一个容易描述但直到最近才难以实现的概念之一。

在理想场景中，运行在多核处理器上的应用程序会执行与可用处理器核心数量相同的并发任务，使每个核心都保持忙碌。然而，要实现并发，你需要考虑许多问题，包括以下几点：

- 如何将应用程序划分为一组并发操作？
- 如何安排一组操作在多个处理器上并发执行？
- 如何确保只尝试执行与可用处理器数量相同的并发操作？
- 如果某个操作被阻塞（例如正在等待I/O完成），如何检测到这一点，并安排处理器运行不同的操作，而不是空闲等待？
- 如何确定一个或多个并发操作何时完成？
- 如何同步对共享数据的访问，以确保两个或多个并发操作不会意外损坏彼此的数据？

对应用程序开发人员来说，第一个问题是应用程序设计的问题。其余问题取决于编程基础设施——Microsoft提供了任务并行库（TPL）来帮助解决这些问题。

在第28章“执行并行数据访问”中，你将看到一些面向查询的问题具有天然的并行解决方案，以及如何使用PLINQ的ParallelEnumerable类型来并行化查询操作。然而，有时你需要更具命令式的方法来处理更通用的情况。TPL包含一系列类型和操作，使你能够更明确地指定如何将应用程序划分为一组并行任务。

### 任务、线程和线程池

TPL中最重要的类型是Task类。Task类是并发操作的抽象。你创建Task对象来运行一段代码。如果有足够的处理器或处理器核心可用，你可以实例化多个Task对象并让它们并行运行。

> 注：从现在开始，我将使用“processor”一词来指代单核处理器或多核处理器上的单个处理器核心。

在内部，TPL使用Thread对象和ThreadPool类来实现任务并调度其执行。多线程和线程池自.NET Framework 1.0版本起即可用，你可以直接在代码中使用System.Threading命名空间中的Thread类。然而，TPL提供了额外的抽象层级，使你能够轻松区分应用程序中的并行化程度（任务）和并行化单元（线程）。在单处理器计算机上，这些项目通常是相同的。然而，在拥有多个处理器或多核处理器的计算机上，它们是不同的。如果你直接基于线程设计程序，你会发现你的应用程序可能扩展性不佳；程序将使用你显式创建的线程数量，操作系统只会调度该数量的线程。如果线程数量远远超过可用处理器数量，这可能导致过载和响应时间差；如果线程数量少于处理器数量，则会导致效率低下和吞吐量差。

TPL优化实现一组并发任务所需的线程数量，并根据可用处理器的数量高效地对其进行调度。TPL使用.NET Framework提供的一组线程，称为ThreadPool，并实现



一种排队机制，用于将工作负载分发到这些线程中。当程序创建 Task 对象时，该任务会被添加到全局队列中。当某个线程可用时，任务会从全局队列中移除，并由该线程执行。ThreadPool 实现了多种优化，并使用工作窃取算法来确保线程被高效调度。

注意 ThreadPool 在 .NET Framework 的早期版本中即可用，但在 .NET Framework 4.0 中得到了显著增强，以支持 Tasks。

你应该注意，.NET Framework 为处理你的任务而创建的线程数量不一定与处理器数量相同。取决于工作负载的性质，一个或多个处理器可能正忙于为其他应用程序和服务执行高优先级工作。因此，你的应用程序的最佳线程数量可能少于机器中的处理器数量。或者，应用程序中的一个或多个线程可能正在等待长时间运行的内存访问、I/O 或网络操作完成，从而使相应的处理器空闲。在这种情况下，最佳线程数量可能多于可用处理器的数量。.NET Framework 遵循一种称为爬山算法的迭代策略，以动态确定当前工作负载的理想线程数量。

重要的是，你在代码中所要做的只是将应用程序划分为可以并行运行的任务。.NET Framework 负责根据你计算机的处理器架构和工作负载创建适当数量的线程，将你的任务与这些线程关联，并安排它们高效运行。将工作划分为过多任务并无妨，因为 .NET Framework 会尝试只运行尽可能实际的并发线程数量；事实上，我们鼓励你过度划分工作，因为这有助于确保当你将应用程序移植到拥有更多可用处理器的计算机上时，该应用程序能够进行规模扩展。

## 创建、运行和控制任务

Task 对象和 TPL 中的其他类型位于 System.Threading.Tasks 命名空间中。你可以使用 Task 构造函数创建 Task 对象。Task 构造函数是重载的，但所有版本都要求你提供一个 Action 委托作为参数。请记住第 23 章中提到的，Action 委托引用不返回值的方法。任务对象使用此委托在调度时运行该方法。以下示例创建一个 Task 对象，它使用委托运行名为 doWork 的方法（你也可以使用匿名方法或 lambda 表达式，如注释中的代码所示）：

```
Task task = new Task(new Action(doWork));
// Task task = new Task(delegate { this.doWork(); });
// Task task = new Task(() => { this.doWork(); });
...
private void doWork()
{
    // The task runs this code when it is started
    ...
}
```

> **注意** 在许多情况下，你可以让编译器自行推断 Action 委托类型，只需指定要运行的方法。例如，你可以将刚才显示的第一个示例改写如下：
> Task task = new Task(doWork);
> 编译器实现的委托规则不仅适用于 Action 类型，而且适用于任何可以使用委托的地方。你将在本书余下部分看到更多示例。

默认的 Action 类型引用不带参数的方法。Task 构造函数的其他重载接受 Action<object> 参数，表示引用接受单个对象参数的方法的委托。这些重载使你能够将数据传递给任务运行的方法。以下代码显示一个示例：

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

创建 Task 对象后，你可以使用 Start 方法将其运行，如下所示：

```
Task task = new Task(...);
task.Start();
```

Start 方法也是重载的，你可以选择性地指定 TaskScheduler 对象来控制并发程度和其他调度选项。建议使用 .NET Framework 内置的默认 TaskScheduler 对象，或者如果你想更多地控制任务排队和调度的方式，可以定义自己的自定义 TaskScheduler 类。具体操作方法超出了本书的范围，但如果你需要更多信息，请查看 Visual Studio 随附的 .NET Framework 类库文档中关于 TaskScheduler 抽象类的说明。

你可以通过 TaskScheduler 类的静态 Default 属性获取默认 TaskScheduler 对象的引用。TaskScheduler 类还提供静态 Current 属性，返回当前使用的 TaskScheduler 对象的引用。（如果你未显式指定调度程序，则使用此 TaskScheduler 对象。）如果你在 Task 构造函数中指定 TaskCreationOptions 枚举的值，任务可以向默认 TaskScheduler 提供关于如何调度和运行任务的提示。有关 TaskCreationOptions 枚举的更多信息，请查阅 Visual Studio 随附的 .NET Framework 类库文档。

任务运行的方法完成后，任务结束，用于运行任务的线程可以被回收以执行另一个任务。

通常，调度程序会尽可能安排任务并行执行，但你也可以通过创建延续来安排任务串行调度。你可以通过调用 Task 对象的 ContinueWith 方法来创建延续。当 Task 对象执行的操作完成后，调度程序会自动创建一个新的 Task 对象来运行 ContinueWith 方法指定的操作。延续指定的方法期望一个 Task 参数，调度程序会将已完成任务的引用传递给该方法。ContinueWith 返回的值是新 Task 对象的引用。以下代码示例创建一个运行 doWork 方法的 Task 对象，并指定一个延续，在第一个任务完成时在新任务中运行 DoMoreWork 方法：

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
...
private void DoMoreWork(Task task)
{
    // The continuation runs this code when doWork completes
    ...
}
```

ContinueWith 方法有大量重载，你可以提供多个参数来指定其他项目，例如要使用的 TaskScheduler 和 TaskContinuationOptions 值。TaskContinuationOptions 类型是一个枚举，包含 TaskCreationOptions 枚举中值的超集。其他可用值包括

- **NotOnCanceled 和 OnlyOnCanceled** NotOnCanceled 选项指定仅当前一个操作完成且未被取消时才运行延续，而 OnlyOnCanceled 选项指定仅当前一个操作被取消时才运行延续。本章后面的“取消任务和处理异常”部分描述了如何取消任务。

- **NotOnFaulted 和 OnlyOnFaulted** NotOnFaulted 选项指示仅当前一个操作完成且未抛出未处理异常时才运行延续。OnlyOnFaulted 选项导致仅当前一个操作抛出未处理异常时才运行延续。“取消任务和处理异常”部分提供了有关如何在任务中管理异常的更多信息。

- **NotOnRanToCompletion 和 OnlyOnRanToCompletion** NotOnRanToCompletion 选项指定仅当前一个操作未成功完成时才运行延续；它必须要么被取消，要么抛出异常。OnlyOnRanToCompletion 导致仅当前一个操作成功完成时才运行延续。

以下代码示例展示了如何向任务添加延续，该延续仅在初始操作未抛出未处理异常时运行：

```
Task task = new Task(doWork);
task.ContinueWith(doMoreWork, TaskContinuationOptions.NotOnFaulted);
task.Start();
```

如果你经常使用同一组 TaskCreationOptions 值和同一 TaskScheduler 对象，可以使用 TaskFactory 对象在一步中创建并运行任务。TaskFactory 类的构造函数使你能够指定此工厂构建的任务应使用的任务调度程序、任务创建选项和任务延续选项。TaskFactory 类提供 StartNew 方法来创建并运行 Task 对象。与 Task 类的 Start 方法类似，StartNew 方法也是重载的，但所有重载都期望一个任务应运行的方法的引用。

以下代码显示了一个示例，使用同一任务工厂创建并运行两个任务：

```
TaskScheduler scheduler = TaskScheduler.Current;
TaskFactory taskFactory = new TaskFactory(scheduler, TaskCreationOptions.None,
    TaskContinuationOptions.NotOnFaulted);
Task task1 = taskFactory.StartNew(doWork);
Task task2 = taskFactory.StartNew(doMoreWork);
```



即使您当前未指定任何特定的任务创建选项并且使用默认任务计划程序，也应考虑使用 TaskFactory 对象；它可确保一致性，并且如果您将来需要自定义此过程，则需要修改的代码更少，以确保所有任务以相同方式运行。Task 类通过静态 Factory 属性公开了 TPL 使用的默认 TaskFactory。您可以这样使用它：

```
Task task = Task.Factory.StartNew(doWork);
```

调用并行操作的应用程序的常见要求是同步任务。Task 类提供 Wait 方法，该方法实现简单的任务协调方式。它使您能够挂起当前线程的执行，直到指定的任务完成，如下所示：

```
task2.Wait(); // Wait at this point until task2 completes
```

您可以使用 Task 类的静态 WaitAll 和 WaitAny 方法等待一组任务。这两个方法都接受一个包含一组 Task 对象的 params 数组。WaitAll 方法会一直等待，直到所有指定的任务均已完成；WaitAny 方法会一直等待，直到至少有一个指定的任务完成。您可以这样使用它们：

```
Task.WaitAll(task, task2); // Wait for both task and task2 to complete
Task.WaitAny(task, task2); // Wait for either of task or task2 to complete
```

## 使用 Task 类实现并行

在下一个练习中，您将使用 Task 类将应用程序中处理器密集型代码并行化，并将看到这种并行化如何通过将计算分布到多个处理器内核来缩短应用程序的运行时间。

名为 GraphDemo 的应用程序包含一个 WPF 窗体，该窗体使用 Image 控件显示图表。该应用程序通过执行复杂计算来绘制图表的点。

> 注意 本章中的练习旨在在具有多核处理器的计算机上运行。如果您只有单核 CPU，则不会观察到相同的效果。此外，在练习之间不应启动任何其他程序或服务，因为这些可能会影响您看到的结果。

## 检查并运行 GraphDemo 单线程应用程序

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。
- 2. 打开 GraphDemo 解决方案，该解决方案位于您的“文档”文件夹中的 Microsoft Press\Visual CSharp Step By Step\Chapter 27\GraphDemo 文件夹中。
- 3. 在“解决方案资源管理器”中，在 GraphDemo 项目中，双击文件 GraphWindow.xaml 以在“设计视图”窗口中显示窗体。

窗体包含以下控件：

- 名为 graphImage 的 Image 控件。此图像控件显示应用程序呈现的图表。
- 名为 plotButton 的 Button 控件。用户单击此按钮以生成图表的数据并在 graphImage 控件中显示它。
- 名为 duration 的 Label 控件。应用程序在此标签中显示生成和呈现图表数据所需的时间。
- 4. 在“解决方案资源管理器”中，展开 GraphWindow.xaml，然后双击 GraphWindow.xaml.cs 以在“代码和文本编辑器”窗口中显示窗体的代码。

窗体使用名为 graphBitmap 的 System.Windows.Media.Imaging.WriteableBitmap 对象来呈现图表。变量 pixelWidth 和 pixelHeight 分别指定 WriteableBitmap 对象的水平和垂直分辨率，变量 dpiX 和 dpiY 分别指定图像的水平和垂直密度（以每英寸点数为单位）：

```
public partial class GraphWindow : Window
{
    private static long availableMemorySize = 0;
    private int pixelWidth = 0;
    private int pixelHeight = 0;
    private double dpiX = 96.0;
    private double dpiY = 96.0;
    private WriteableBitmap graphBitmap = null;
    ...
}
```

- 5. 检查 GraphWindow 构造函数。它如下所示：

```
public GraphWindow()
{
    InitializeComponent();
    PerformanceCounter memCounter = new PerformanceCounter("Memory", "Available Bytes");
    availableMemorySize = Convert.ToInt64(memCounter.NextValue());
    this.pixelWidth = (int)availableMemorySize / 20000;
    if (this.pixelWidth < 0 || this.pixelWidth > 15000)
    this.pixelWidth = 15000;
    this.pixelHeight = (int)availableMemorySize / 40000;
    if (this.pixelHeight < 0 || this.pixelHeight > 7500)
    this.pixelHeight = 7500;
}
```

为避免向您展示会耗尽计算机可用内存并生成 OutOfMemory 异常的代码，此应用程序创建一个 PerformanceCounter 对象来查询计算机上的可用物理内存量。然后，它使用此信息来确定 pixelWidth 和 pixelHeight 变量的适当值。计算机上的可用内存越多，为 pixelWidth 和 pixelHeight 生成的值就越大（这些变量各自的限制分别为 15,000 和 7,500），并且随着本章练习的进行，您将越多地看到使用 TPL 的好处。但是，如果您发现应用程序仍然生成 OutOfMemory 异常，请增加用于生成 pixelWidth 和 pixelHeight 值的除数（20,000 和 40,000）。如果内存很多，计算出的 pixelWidth 和 pixelHeight 值可能会溢出。在这种情况下，它们将包含负值，并且应用程序稍后将因异常而失败。构造函数中的代码会检查这种情况，并将 pixelWidth 和 pixelHeight 字段设置为一对有用的值，以便应用程序在此情况下能够正确运行。

- 6. 检查 plotButton_Click 方法的代码：

```
private void plotButton_Click(object sender, RoutedEventArgs e)
{
if (graphBitmap == null)
{
graphBitmap = new WriteableBitmap(pixelWidth, pixelHeight, dpiX, dpiY,
PixelFormats.Gray8, null);
}
int bytesPerPixel = (graphBitmap.Format.BitsPerPixel + 7) / 8;
int stride = bytesPerPixel * graphBitmap.PixelWidth;
int dataSize = stride * graphBitmap.PixelHeight;
byte[] data = new byte[dataSize];
Stopwatch watch = Stopwatch.StartNew();
generateGraphData(data);
duration.Content = string.Format("Duration (ms): {0}", watch.ElapsedMilliseconds);
graphBitmap.WritePixels(
new Int32Rect(0, 0, graphBitmap.PixelWidth, graphBitmap.PixelHeight),
data, stride, 0);
graphImage.Source = graphBitmap;
}
```

当用户单击 plotButton 按钮时，此方法将运行。如果用户之前未通过单击 plotButton 按钮创建 graphBitmap 对象，则代码将实例化该对象，并指定每个像素表示一种灰色阴影，每像素 8 位。此方法使用以下变量和方法：

- bytesPerPixel 变量计算保存每个像素所需的字节数。（WriteableBitmap 类型支持一系列像素格式，全彩色图像每像素最多可达 128 位。）
- stride 变量包含 WriteableBitmap 对象中相邻像素之间的垂直距离（以字节为单位）。
- dataSize 变量计算保存 WriteableBitmap 对象数据所需的字节数。此变量用于以适当大小初始化 data 数组。
- data 字节数组保存图表的数据。
- watch 变量是一个 System.Diagnostics.Stopwatch 对象。Stopwatch 类型适用于计时操作。Stopwatch 类型的静态 StartNew 方法创建一个 Stopwatch 对象的新实例并启动它。您可以通过检查 ElapsedMilliseconds 属性来查询 Stopwatch 对象的运行时间。
- generateGraphData 方法使用要由 WriteableBitmap 对象显示的图表数据填充 data 数组。您将在下一步中检查此方法。
- WriteableBitmap 类的 WritePixels 方法将数据从字节数组复制到位图以进行呈现。此方法接受一个 Int32Rect 参数，该参数指定要在 WriteableBitmap 对象中填充的区域、要用于复制到 WriteableBitmap 对象的数据、WriteableBitmap 对象中相邻像素之间的垂直距离，以及开始将数据写入 WriteableBitmap 对象的偏移量。

> 注意 您可以使用 WritePixels 方法有选择地覆盖 WriteableBitmap 对象中的信息。在此示例中，代码会覆盖整个内容。有关 WriteableBitmap 类的更多信息，请查阅 Visual Studio 2010 随附的 .NET Framework 类库文档。

- Image 控件的 Source 属性指定 Image 控件应呈现的数据。此示例将 Source 属性设置为 WriteableBitmap 对象。





## 7. 检查 generateGraphData 方法的代码：

```csharp
private void generateGraphData(byte[] data)
{
    int a = pixelWidth / 2;
    int b = a * a;
    int c = pixelHeight / 2;

    for (int x = 0; x < a; x++)
    {
        int s = x * x;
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

此方法执行一系列计算来绘制相当复杂图表的点。（实际计算不重要——它只是生成一个看起来吸引人的图表。）在计算每个点时，它会调用 plotXY 方法来设置数据数组中与这些点对应的相应字节。图表的点沿 X 轴反射，因此对每个计算会调用 plotXY 方法两次：一次用于 X 坐标的正值，一次用于负值。

## 8. 检查 plotXY 方法：

```csharp
private void plotXY(byte[] data, int x, int y)
{
    data[x + y * pixelWidth] = 0xFF;
}
```

这是一个简单的方法，用于设置数据数组中与作为参数传入的 X 和 Y 坐标对应的相应字节。值 0xFF 表示在呈现图表时，相应像素应设置为白色。任何未设置的像素都显示为黑色。

- 9. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。

- 10. 当“图表演示”窗口出现时，单击“绘制图表”，然后等待。

请耐心等待。应用程序需要几秒钟来生成和显示图表。下图显示了图表。请注意下图中“持续时间(ms)”标签中的值。在此示例中，应用程序花费了 4478 毫秒 (ms) 来绘制图表。

> 注意 该应用程序在具有 2 GB 内存且运行速度为 2.40 GHz 的 Intel® Core 2 Duo 台式机处理器 E6600 的计算机上运行。如果您使用的是不同的处理器或不同的内存大小，您的时间可能会有所不同。此外，您可能会注意到，最初显示图表似乎比报告的时间要长。这是因为初始化实际显示图表所需的数据结构所花费的时间，这些结构是作为 graphBitmap 控件的 WritePixels 方法的一部分，而不是计算图表数据所花费的时间。后续运行没有这种开销。

![](img/463ad6792591f4a313df4fe3bda5f9d3_643_0.png)

- 11. 再次单击“绘制图表”，并记录所花费的时间。重复此操作多次以获取平均值。

- 12. 在桌面上，右键单击任务栏的空白区域，然后在弹出菜单中单击“启动任务管理器”。

> 注意 在 Windows Vista 下，弹出菜单中的命令称为“任务管理器”。

- 13. 在 Windows 任务管理器中，单击“性能”选项卡。

- 14. 返回“图表演示”窗口，然后单击“绘制图表”。

- 15. 在 Windows 任务管理器中，记录生成图表时的 CPU 使用率最大值。您的结果会有所不同，但在双核处理器上，CPU 利用率可能会在 50–55% 左右，如下图所示。在四核机器上，CPU 利用率可能会低于 30%。

![](img/463ad6792591f4a313df4fe3bda5f9d3_644_0.png)

- 16. 返回“图表演示”窗口，再次单击“绘制图表”。记录 Windows 任务管理器中的 CPU 使用率值。重复此操作多次以获取平均值。

- 17. 关闭“图表演示”窗口，并最小化 Windows 任务管理器。

您现在已拥有应用程序执行计算所需时间的基准。但是，从 Windows 任务管理器显示的 CPU 使用率可以清楚地看出，该应用程序没有充分利用可用的处理资源。在双核机器上，它仅使用了略超过一半的 CPU 处理能力，而在四核机器上，它仅使用了略超过四分之一的 CPU。这种现象发生的原因是该应用程序是单线程的，在 Windows 应用程序中，单个线程只能占用多核处理器上的一个核心。为了将负载分散到所有可用核心，您需要将应用程序划分为任务，并安排每个任务在不同核心上运行的单独线程中执行。

## 修改 GraphDemo 应用程序以使用并行线程

- 1. 返回 Visual Studio 2010，并在“代码和文本编辑器”窗口中显示 GraphWindow.xaml.cs 文件（如果尚未打开）。

- 2. 检查 generateGraphData 方法。

如果仔细考虑，此方法的目的是填充数据数组中的项。它使用基于 x 循环控制变量的外部 for 循环遍历数组，此处以粗体突出显示：

```csharp
private void generateGraphData(byte[] data)
{
    int a = pixelWidth / 2;
    int b = a * a;
    int c = pixelHeight / 2;

    for (int x = 0; x < a; x++)
    {
        int s = x * x;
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

此循环一次迭代执行的计算与其他迭代执行的计算无关。因此，将此循环执行的工作进行分区并在单独的处理器上运行不同的迭代是有意义的。

- 3. 修改 generateGraphData 方法的定义，添加两个名为 partitionStart 和 partitionEnd 的其他 int 参数，如下面的粗体所示：

```csharp
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd)
{
    ...
}
```

- 4. 在 generateGraphData 方法中，将外部 for 循环更改为在 partitionStart 和 partitionEnd 的值之间迭代，如下面的粗体所示：

```csharp
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd)
{
    ...
    for (int x = partitionStart; x < partitionEnd; x++)
    {
        ...
    }
}
```

- 5. 在“代码和文本编辑器”窗口中，将以下 using 语句添加到 GraphWindow.xaml.cs 文件顶部的列表中：

```csharp
using System.Threading.Tasks;
```

- 6. 在 plotButton_Click 方法中，注释掉调用 generateGraphData 方法的语句，并添加下面以粗体显示的语句，该语句使用默认 TaskFactory 对象创建 Task 对象并启动其运行：

```csharp
...
Stopwatch watch = Stopwatch.StartNew();
// generateGraphData(data);
Task first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 4));
...
```

该任务运行由 lambda 表达式指定的代码。partitionStart 和 partitionEnd 参数的值指示 Task 对象计算图表前半部分的数据。（完整图表的数据由 0 到 pixelWidth / 2 之间的值绘制的点组成）

- 7. 添加另一条语句，在另一个线程上创建并运行第二个 Task 对象，如下面的粗体所示：

```csharp
...
Task first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 4));
Task second = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 4, pixelWidth / 2));
...
```

此 Task 对象调用 generateGraph 方法，并计算 pixelWidth / 4 到 pixelWidth / 2 之间的值的数据。

- 8. 添加以下语句，在继续之前等待两个 Task 对象完成工作：

```csharp
Task.WaitAll(first, second);
```

- 9. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。

- 10. 显示 Windows 任务管理器，如果当前未显示，请单击“性能”选项卡。

- 11. 返回“图表演示”窗口，并单击“绘制图表”。在 Windows 任务管理器中，记录生成图表时的 CPU 使用率最大值。当图表出现在“图表演示”窗口中时，记录生成图表所花费的时间。重复此操作多次以获取平均值。

- 12. 关闭“图表演示”窗口，并最小化 Windows 任务管理器。

这次您应该会发现应用程序运行速度比以前快得多。在我的计算机上，时间下降到 2682 毫秒，时间减少了约 40%。此外，您应该会发现应用程序使用了更多核心的



CPU。在双核机器上，CPU 使用率峰值达到 100%。如果你使用四核计算机，CPU 利用率不会那么高。这是因为有两个核心不会被占用。为纠正此问题并进一步缩短时间，在 plotButton_Click 方法中添加两个额外的 Task 对象，并将工作分为四个部分，如下面的粗体所示：

```
...
Task first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 8));
Task second = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 8, pixelWidth / 4));
Task third = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 4, pixelWidth * 3 / 8));
Task fourth = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth * 3 / 8,
pixelWidth / 2));
Task.WaitAll(first, second, third, fourth);
...
```

如果你只有双核处理器，仍然可以尝试此修改，并且仍然应该注意到对时间有有益的影响。这主要是因为 TPL 和 .NET Framework 中的算法在优化每个任务的线程调度方式。

## 使用 Parallel 类抽象任务

使用 Task 类，你可以完全控制应用程序创建的任务数量。但是，你必须修改应用程序的设计以适应 Task 对象的使用。你还必须添加代码来同步操作；只有在所有任务都完成后，应用程序才能呈现图形。在复杂的应用程序中，任务同步可能变成一个非平凡的过程，并且很容易出错。

TPL 中的 Parallel 类使你能够并行化一些常见的编程构造，而无需重新设计应用程序。在内部，Parallel 类会创建其自己的 Task 对象集，并在任务完成后自动同步这些任务。Parallel 类位于 System.Threading.Tasks 命名空间中，并提供一小组静态方法，你可以使用这些方法指示如果可能，代码应以并行方式运行。这些方法如下：

- Parallel.For 你可以使用此方法来替代 C# for 语句。它定义了一个循环，其中迭代可以使用任务并行运行。此方法重载严重（有九种变体），但每种变体的一般原理相同：你指定一个起始值、一个结束值，以及一个接受整数参数的方法的引用。该方法在指定的起始值和结束值减一之间的每个值上执行，并且参数被填充为指定当前值的整数。例如，考虑以下按顺序执行每个迭代的简单 for 循环：

```
for (int x = 0; x < 100; x++)
{
    // Perform loop processing
}
```

取决于循环体执行的处理，你可能能够用 `Parallel.For` 构造替换此循环，以并行方式执行迭代，如下所示：

```
Parallel.For(0, 100, performLoopProcessing);
...
private void performLoopProcessing(int x)
{
    // Perform loop processing
}
```

`Parallel.For` 方法的重载使你能够提供每个线程私有的本地数据，指定 `For` 方法运行的任务的各种选项，并创建一个 `ParallelLoopState` 对象，该对象可用于将状态信息传递给循环的其他并发迭代。（使用 `ParallelLoopState` 对象将在本章后面介绍。）

- `Parallel.ForEach<T>` 你可以使用此方法来替代 C# `foreach` 语句。与 `For` 方法类似，`ForEach` 定义了一个循环，其中迭代可以并行运行。你指定一个实现 `IEnumerable<T>` 泛型接口的集合，以及一个接受类型 `T` 的单个参数的方法的引用。该方法针对集合中的每个项执行，并且该项作为参数传递给该方法。提供了重载，使你能够提供私有本地线程数据并指定为 `ForEach` 方法创建的任务的选项。

- `Parallel.Invoke` 你可以使用此方法将一组无参数方法调用作为并行任务执行。你指定一组委托方法调用（或 lambda 表达式），它们不接受参数且不返回值。每个方法调用可以在单独的线程上运行，顺序任意。例如，以下代码进行一系列方法调用：

```
doWork();
doMoreWork();
doYetMoreWork();
```

你可以用以下代码替换这些语句，该代码使用一系列任务调用这些方法：

```
Parallel.Invoke(
    doWork,
    doMoreWork,
    doYetMoreWork
);
```

你应该牢记，.NET Framework 会确定适合计算机环境和工作负载的实际并行度。例如，如果你使用 Parallel.For 实现执行 1000 次迭代的循环，.NET Framework 不一定会创建 1000 个并发任务（除非你拥有具有 1000 个核心的异常强大的处理器）。相反，.NET Framework 会创建其认为的最佳任务数量，以平衡可用资源与保持处理器忙碌的要求。单个任务可能执行多个迭代，并且任务相互协调以确定每个任务将执行哪些迭代。这的一个重要后果是，你无法保证迭代执行的顺序，因此必须确保迭代之间没有依赖关系；否则，你可能会得到意外结果，如本章后面所示。

在下一个练习中，你将返回到 GraphData 应用程序的原始版本，并使用 Parallel 类并发执行操作。

## 在 GraphData 应用程序中使用 Parallel 类并行化操作

- 1. 使用 Visual Studio 2010，打开 GraphDemo 解决方案，位于你的文档文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 27\\GraphDemo Using the Parallel Class 文件夹中。

这是原始 GraphDemo 应用程序的副本。它尚未使用任务。

- 2. 在解决方案资源管理器中，在 GraphDemo 项目中，展开 GraphWindow.xaml 节点，然后双击 GraphWindow.xaml.cs 以在代码和文本编辑器窗口中显示窗体的代码。

- 3. 将以下 using 语句添加到文件顶部的列表中：

```
using System.Threading.Tasks;
```

- 4. 找到 generateGraphData 方法。它如下所示：

```
private void generateGraphData(byte[] data)
{
    int a = pixelWidth / 2;
    int b = a * a;
    int c = pixelHeight / 2;
    for (int x = 0; x < a; x++)
    {
        int s = x * x;
        double p = Math.Sqrt(b - s);
        for (double i = -p; i < p; i += 3)
        {
            double r = Math.Sqrt(s + i * i) / a;
            double q = (r - 3) * Math.Sin(24 * r);
            double y = 1 / 3 + (q * c);
            plotX(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        }
    }
}
```

遍历整数变量 x 值的外层 for 循环是并行化的首选候选项。你也可以考虑基于变量 i 的内层循环，但由于 i 的类型，此循环并行化起来需要更多精力。（Parallel 类中的方法期望控制变量为整数）此外，如果你有像此代码中那样的嵌套循环，最好先并行化外层循环，然后测试应用程序的性能是否足够。如果不足，则逐个处理嵌套循环，从外层到内层并行化它们，并在修改每个循环后测试性能。你会发现，在许多情况下，并行化外层循环对性能影响最大，而修改内层循环的影响变得更加边际。

- 5. 将 for 循环体中的代码移动出来，并使用此代码创建一个名为 calculateData 的新 private void 方法。calculateData 方法应接受名为 x 的整数参数和名为 data 的字节数组。此外，将 generateGraphData 方法中声明局部变量 a、b 和 c 的语句移动到 calculateData 方法的开头。以下代码显示了移除了此代码的 generateGraphData 方法和 calculateData 方法（暂时不要尝试编译此代码）：

```
```csharp
private void generateGraphData(byte[] data)
{
    for (int x = 0; x < a; x++)
    {
    }
}

private void calculateData(int x, byte[] data)
{
    int a = pixelWidth / 2;
    int b = a * a;
    int c = pixelHeight / 2;

    int s = x * x;
    double p = Math.Sqrt(b - s);
    for (double i = -p; i < p; i += 3)
    {
        double r = Math.Sqrt(s + i * i) / a;
        double q = (r - 3) * Math.Sin(24 * r);
        double y = 1 / 3 + (q * c);
        plotX(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
    }
}
```
```

- 6. 在 generateGraphData 方法中，将 for 循环更改为调用静态 Parallel.For 方法的语句，如下面的粗体所示：

```
```csharp
private void generateGraphData(byte[] data)
{
    Parallel.For(0, pixelWidth / 2, (int x) => { calculateData(x, data); });
}
```
```





这段代码是原始 for 循环的并行等价物。它遍历从 0 到 pixelWidth / 2 – 1（包含）的值。每次调用都使用任务运行。（每个任务可能运行多个迭代。）Parallel.For 方法只有在其创建的所有任务都完成工作后才会结束。请记住，Parallel.For 方法期望最后一个参数是一个接受单个整数参数的方法。它调用此方法并将当前循环索引作为参数传递。在此示例中，calculateData 方法不匹配所需的签名，因为它接受两个参数：一个整数和一个字节数组。出于此原因，代码使用 lambda 表达式定义一个具有适当签名的匿名方法，该方法充当适配器，使用正确的参数调用 calculateData 方法。

- 7. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

- 8. 显示 Windows 任务管理器，如果当前未显示性能选项卡，请单击性能选项卡。

- 9. 返回“图形演示”窗口，并单击“绘制图形”。在 Windows 任务管理器中，记录生成图形时的 CPU 使用率最大值。当图形出现在“图形演示”窗口中时，记录生成图形所需的时间。重复此操作多次以获取平均值。

- 10. 关闭“图形演示”窗口，并最小化 Windows 任务管理器。

您应该注意到，该应用程序的运行速度与使用 Task 对象的先前版本相当（可能略快一些，具体取决于您可用的 CPU 数量），并且 CPU 使用率峰值为 100%。

## 何时不使用 Parallel 类

您应该意识到，尽管表面上如此，并且 Microsoft 的 Visual Studio 开发团队尽了最大努力，但 Parallel 类并非魔法；您不能不加考虑地使用它，只期望您的应用程序突然运行得快得多并产生相同的结果。Parallel 类的目的是并行化代码中计算密集且独立的区域。

上一段中的关键短语是“计算密集”和“独立”。如果您的代码不是计算密集型，并行化它可能不会提高性能。下一个练习表明，您在确定何时使用 Parallel.Invoke 构造来并行执行方法调用时应当小心。

## 确定何时使用 Parallel.Invoke

- 1. 返回 Visual Studio 2010，如果 GraphWindow.xaml.cs 文件尚未打开，请在“代码和文本编辑器”窗口中显示它。

- 2. 检查 calculateData 方法。

内部 for 循环包含以下语句：

```
plotXY(data, (int)(-x + (pixelWidth / 2)), (int)(y + (pixelWidth / 2)));
plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelWidth / 2)));
```

这两条语句设置 data 数组中对应于传入的两个参数所指定的点的字节。请记住，图形的点围绕 X 轴反射，因此 plotXY 方法既针对 X 坐标的正值也针对负值被调用。这两条语句看起来是并行化的良好候选者，因为不论哪个先运行都无关紧要，并且它们在 data 数组中设置不同的字节。

- 3. 修改这两条语句，并将它们包装在 Parallel.Invoke 方法调用中，如下所示。请注意，两个调用现在都包装在 lambda 表达式中，并且第一个对 plotXY 的调用末尾的分号已替换为逗号，第二个对 plotXY 的调用末尾的分号已被删除，因为这些语句现在是参数列表：

```
Parallel.Invoke(
    () => plotXY(data, (int)(-x + (pixelWidth / 2)), (int)(y + (pixelWidth / 2))),
    () => plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelWidth / 2)))
);
```

- 4. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

- 5. 在“图形演示”窗口中，单击“绘制图形”。记录生成图形所需的时间。重复此操作多次以获取平均值。

您可能会发现，出乎意料的是，应用程序运行时间要长得多。它可能比之前慢多达 20 倍。

- 6. 关闭“图形演示”窗口。

此时您可能会问：“哪里出了问题？为什么应用程序变慢了这么多？”答案在于 plotXY 方法。如果您再次查看此方法，会发现它非常简单：

```
private void plotXY(byte[] data, int x, int y)
{
    data[x + y * pixelWidth] = 0xFF;
}
```

此方法中几乎没有任何耗时的操作，它绝对不是计算密集型代码。事实上，它如此简单，以至于创建任务、在单独的线程上运行该任务并等待任务完成的开销，远大于直接运行此方法的成本。额外的开销每次调用方法可能仅占几毫秒，但您应该牢记该方法运行的次数；该方法调用位于嵌套循环中并被执行成千上万次，因此所有这些微小的开销成本都会累积。一般规则是仅在值得时才使用 Parallel.Invoke。将 Parallel.Invoke 保留用于计算密集型操作。

如前所述，使用 Parallel 类时的另一个关键考虑因素是操作应当相互独立。例如，如果您尝试使用 Parallel.For 来并行化迭代不独立的循环，结果将是不可预测的。要了解我的意思，请查看以下程序：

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
            Console.WriteLine("Accumulator is {0}", accumulator);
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

该程序遍历 0 到 99 的值，并依次使用每个值调用 AddToAccumulator 方法。AddToAccumulator 方法检查 accumulator 变量的当前值，如果它是偶数，则将参数的值添加到 accumulator 变量；否则，它减去参数的值。在程序结束时，将显示结果。您可以在文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter 27\ParallelLoop 文件夹的 ParallelLoop 解决方案中找到此应用程序。如果运行此程序，输出的值应为 –100。

为了提高此简单应用程序的并行程度，您可能会想用 Parallel.For 替换 Main 方法中的 for 循环，如下所示：

```
static void Main(string[] args)
{
    Parallel.For(0, 100, AddToAccumulator);
    Console.WriteLine("Accumulator is {0}", accumulator);
}
```

但是，无法保证为运行 AddToAccumulator 方法的各种调用而创建的任务会按任何特定顺序执行。（该代码也不是线程安全的，因为运行任务的多个线程可能会尝试同时修改 accumulator 变量。）AddToAccumulator 方法计算的值取决于保持的顺序，因此此修改的结果是应用程序每次运行时可能会生成不同的值。在此简单情况下，您可能实际上看不到计算值有任何差异，因为 AddToAccumulator 方法运行非常快，.NET Framework 可能会选择使用同一线程顺序运行每个调用。但是，如果对 AddToAccumulator 方法进行以下以粗体显示的更改，您将获得不同的结果：

```
private static void AddToAccumulator(int data)
{
    if ((accumulator % 2) == 0)
    {
        accumulator += data;
        Thread.Sleep(10); // wait for 10 milliseconds
    }
    else
    {
        accumulator -= data;
    }
}
```

Thread.Sleep 方法只是导致当前线程等待指定的时间段。此修改模拟线程执行额外处理，并影响 .NET Framework 调度任务的方式，这些任务现在在不同的线程上运行，从而导致不同的顺序。

一般规则是仅在能保证循环的每次迭代都相互独立且彻底测试代码时才使用 Parallel.For 和 Parallel.ForEach。类似的考虑也适用于 Parallel.Invoke；仅在方法调用相互独立且应用程序不依赖于它们按特定顺序运行时，才使用此构造来进行方法调用。

## 从任务返回值

到目前为止，您看到的所有示例都使用 Task 对象来运行执行某项工作但不返回值的代码。但是，您可能还想要运行一个返回值的方法



计算一个结果。TPL 包含 Task 类的泛型变体 Task<TResult>，你可以为此目的使用它。

你创建和运行 Task<TResult> 对象的方式与 Task 对象类似。主要区别在于 Task<TResult> 对象运行的方法返回一个值，并且你将此返回值的类型指定为 Task 对象的类型参数 T。例如，以下代码示例中显示的 calculateValue 方法返回一个整数值。若要使用任务调用此方法，请创建 Task<int> 对象，然后调用 Start 方法。你通过查询 Task<int> 对象的 Result 属性来获取该方法返回的值。如果任务尚未完成方法的运行且结果尚不可用，则 Result 属性会阻止调用者。这意味着你不必自行执行任何同步，并且你知道当 Result 属性返回一个值时，任务已完成其工作。

```csharp
Task<int> calculateValueTask = new Task<int>(() => calculateValue(...));
calculateValueTask.Start(); // Invoke the calculateValue method
...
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

当然，你也可以使用 TaskFactory 对象的 StartNew 方法来创建 Task<TResult> 对象并启动其运行。下一个代码示例演示了如何为 Task<int> 对象使用默认 TaskFactory 来创建和运行调用 calculateValue 方法的任务：

```csharp
Task<int> calculateValueTask = Task<int>.Factory.StartNew(() => calculateValue(...));
...
```

为了稍微简化你的代码（并支持返回匿名类型的任务），TaskFactory 类提供了 StartNew 方法的泛型重载，并可以推断任务运行的方法返回的类型。此外，Task<TResult> 类继承自 Task 类。这意味着你可以像这样重写前面的示例：

```csharp
Task calculateValueTask = Task.Factory.StartNew(() => calculateValue(...));
...
```

下一个练习提供了更详细的示例。在此练习中，你将重构 GraphDemo 应用程序以使用 Task<TResult> 对象。虽然此练习似乎有点学术化，但你可能会发现它演示的技术在许多现实世界场景中很有用。

## 修改 GraphDemo 应用程序以使用 Task<TResult> 对象

- 1. 使用 Visual Studio 2010，打开 GraphDemo 解决方案，该解决方案位于你的文档文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 27\\GraphDemo Using Tasks that Return Results 文件夹中。

这是 GraphDemo 应用程序的副本，它创建了一组你在之前的练习中见过的四个任务。

- 2. 在解决方案资源管理器中，在 GraphDemo 项目中，展开 GraphWindow.xaml 节点，然后双击 GraphWindow.xaml.cs 以在代码和文本编辑器窗口中显示窗体的代码。

- 3. 找到 plotButton_Click 方法。这是用户在窗体上单击“绘制图形”按钮时运行的方法。目前，它创建一组 Task 对象来执行所需的各种计算并生成图形的数据，并且在窗体的 Image 控件中显示结果之前，它会等待这些 Task 对象完成。

- 4. 在 plotButton_Click 方法下方，添加一个名为 getDataForGraph 的新方法。此方法应接受名为 dataSize 的整数参数并返回一个字节数组，如以下代码所示：

```csharp
private byte[] getDataForGraph(int dataSize)
{
}
```

你将向此方法添加代码，以在字节数组中生成图形的数据并将此数组返回给调用者。dataSize 参数指定数组的大小。

- 5. 将从 plotButton_Click 方法创建数据数组的语句移动到 getDataForGraph 方法，如下面加粗所示：

```csharp
private byte[] getDataForGraph(int dataSize)
{
    byte[] data = new byte[dataSize];
}
```

- 6. 将从 plotButton_Click 方法创建、运行并等待填充数据数组的 Task 对象的代码移动到 getDataForGraph 方法，并在方法末尾添加一个 return 语句，将数据数组传回给调用者。getDataForGraph 方法的完整代码应如下所示：

```csharp
private byte[] getDataForGraph(int dataSize)
{
    byte[] data = new byte[dataSize];
    Task first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 8));
    Task second = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 8, pixelWidth / 4));
    Task third = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 4, pixelWidth * 3 / 8));
    Task fourth = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth * 3 / 8, pixelWidth / 2));
    Task.WaitAll(first, second, third, fourth);
    return data;
}
```

> **提示** 你可以使用以下 Parallel.Invoke 构造来替代创建任务并等待其完成的代码：
> 
> Parallel.Invoke(
> () => Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 8)),
> () => Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 8, pixelWidth / 4)),
> () => Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 4, pixelWidth * 3 / 8)),
> () => Task.Factory.StartNew(() => generateGraphData(data, pixelWidth * 3 / 8, pixelWidth / 2));
> )

- 7. 在 plotButton_Click 方法中，在创建用于计时任务的 Stopwatch 变量的语句之后，添加接下来所示的语句，该语句创建名为 getDataTask 的 Task<byte[]> 对象，并使用该对象运行 getDataForGraph 方法。此方法返回一个字节数组，因此任务的类型是 Task<byte[]>。StartNew 方法调用引用了一个 lambda 表达式，该表达式调用 getDataForGraph 方法并将 dataSize 变量作为参数传递给此方法。

```csharp
private void plotButton_Click(object sender, RoutedEventArgs e)
{
...
Stopwatch watch = Stopwatch.StartNew();
Task<byte[]> getDataTask = Task<byte[]>.Factory.StartNew(() =>
getDataForGraph(dataSize));
...
}
```

- 8. 在创建并启动 Task<byte[]> 对象之后，添加以下所示的语句，这些语句检查 Result 属性，以将 getDataForGraph 方法返回的数据数组检索到名为 data 的局部字节数组变量中。请记住，Result 属性会阻止调用者，直到任务完成，因此你不需要显式等待任务结束。

```csharp
private void plotButton_Click(object sender, RoutedEventArgs e)
{
...
getDataTask = Task<byte[]>.Factory.StartNew(() =>
getDataForGraph(dataSize));
byte[] data = getDataTask.Result;
...
}
```

> **注意** 创建一个任务然后立即等待它完成再做其他任何事情可能看起来有点奇怪，因为这只会给应用程序增加开销。但是，在下一节中，你将了解采用这种方法的原因。

- 9. 验证 plotButton_Click 方法的完整代码是否如下所示：

```csharp
private void plotButton_Click(object sender, RoutedEventArgs e)
{
    if (graphBitmap == null)
    {
        graphBitmap = new WriteableBitmap(pixelWidth, pixelHeight, dpiX, dpiY,
        PixelFormats.Gray8, null);
    }
    int bytesPerPixel = (graphBitmap.Format.BitsPerPixel + 7) / 8;
    int stride = bytesPerPixel * pixelWidth;
    int dataSize = stride * pixelHeight;
    Stopwatch watch = Stopwatch.StartNew();
    Task<byte[]> getDataTask = Task<byte[]>.Factory.StartNew(() =>
    getDataForGraph(dataSize));
    byte[] data = getDataTask.Result;
    duration.Content = string.Format("Duration (ms): {0}", watch.ElapsedMilliseconds);
    graphBitmap.WritePixels(new Int32Rect(0, 0, pixelWidth, pixelHeight), data,
    stride, 0);
    graphImage.Source = graphBitmap;
}
```

- 10. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

- 11. 在“图形演示”窗口中，单击“绘制图形”。验证图形是否与之前一样生成，并且所花时间与之前看到的相似。（报告的时间可能会稍慢一些，因为数据数组现在由任务创建，而以前是在任务开始运行之前创建的。）

- 12. 关闭“图形演示”窗口。

## 将任务与用户界面线程一起使用

本章开头的“为何使用并行处理来执行多任务？”一节强调了在应用程序中使用多任务的两个主要原因——提高吞吐量和提高响应能力。TPL 当然可以帮助提高吞吐量，但你需要意识到，仅使用 TPL 并不是提高响应能力的完整解决方案，尤其是在提供图形用户界面的应用程序中。在本章练习所基于的 GraphDemo 应用程序中，尽管通过有效使用任务减少了生成图形数据所需的时间，但应用程序本身表现出许多执行处理器密集型计算的 GUI 的典型症状——在执行这些计算期间，它对用户输入没有响应



正在执行。例如，如果你运行上一练习中的 GraphDemo 应用程序，单击 Plot Graph，然后尝试通过单击并拖动标题栏来移动 Graph Demo 窗口，你会发现它在用于生成图形的各种任务完成并显示图形之前都不会移动。

在专业应用程序中，你应确保即使应用程序的某些部分正忙于执行其他任务，用户仍然可以使用你的应用程序。这就是你需要同时使用线程和任务的地方。

在第 23 章中，你了解到 WPF 应用程序中构成图形用户界面的项目都在同一个用户界面 (UI) 线程上运行。这是为了确保一致性和安全性，并防止两个或多个线程可能损坏 WPF 用于呈现用户界面的内部数据结构。请记住，你可以使用 WPF Dispatcher 对象为 UI 线程排队请求，这些请求可以更新用户界面。下一个练习将重新介绍 Dispatcher 对象，并展示如何将其与任务结合使用以实现响应式解决方案，同时确保最佳可用吞吐量。

## 提高 GraphDemo 应用程序的响应能力

- 1. 返回 Visual Studio 2010，如果 GraphWindow.xaml.cs 文件尚未打开，请在“代码和文本编辑器”窗口中显示它。

- 2. 在 plotButton_Click 方法下方添加一个名为 doPlotButtonWork 的新方法。该方法不应采用任何参数且不应返回结果。在接下来的几个步骤中，你将创建和运行用于生成图形数据的任务的代码移动到此方法中，并在单独的线程上运行此方法，从而让 UI 线程空闲下来以管理用户输入。

```csharp
private void doPlotButtonWork()
{
}
```

- 3. 将 plotButton_Click 方法中创建 graphBitmap 对象的 if 语句之外的所有代码移动到 doPlotButtonWork 方法中。请注意，其中一些语句尝试访问用户界面项目；你将在本练习的后面修改这些语句以使用 Dispatcher 对象。plotButton_Click 和 doPlotButtonWork 方法应如下所示：

```csharp
private void plotButton_Click(object sender, RoutedEventArgs e)
{
    if (graphBitmap == null)
    {
        graphBitmap = new WriteableBitmap(pixelWidth, pixelHeight, dpiX, dpiY,
        PixelFormats.Gray8, null);
    }
}
```

```csharp
private void doPlotBitmap()
{
    int bytesPerPixel = (graphBitmap.Format.BitsPerPixel + 7) / 8;
    int stride = bytesPerPixel * pixelWidth;
    int dataSize = stride * pixelHeight;

    Stopwatch watch = Stopwatch.StartNew();
    Task<byte[]> getDataTask = Task<byte[]>.Factory.StartNew(() =>
        getDataForGraph(dataSize));
    byte[] data = getDataTask.Result;

    duration.Content = string.Format("Duration (ms): {0}", watch.ElapsedMilliseconds);
    graphBitmap.WritePixels(new Int32Rect(0, 0, pixelWidth, pixelHeight), data,
        stride, 0);
    graphImage.Source = graphBitmap;
}
```

- 4. 在 plotButton_Click 方法中，在 if 块之后，创建一个名为 doPlotButtonWorkAction 的 Action 委托，该委托引用 doPlotButtonWork 方法，如下面的粗体所示：

```csharp
private void plotButton_Click(object sender, RoutedEventArgs e)
{
    ...
    Action doPlotButtonWorkAction = new Action(doPlotButtonWork);
}
```

- 5. 在 doPlotButtonWorkAction 委托上调用 BeginInvoke 方法。Action 类型的 BeginInvoke 方法在新线程上执行与委托关联的方法（在此示例中为 doPlotButtonWork 方法）。

> 注意 Action 类型还提供 Invoke 方法，该方法在当前线程上运行委托的方法。在这种情况下，这不是我们想要的行为，因为它会阻塞用户界面，并阻止其在方法运行期间做出响应。

BeginInvoke 方法采用参数，你可以使用这些参数在方法完成时安排通知，以及要传递给委托方法的任何数据。在此示例中，你不需要在方法完成时收到通知，且该方法不采用任何参数，因此请为这些参数指定 null 值，如下面的粗体所示：

```csharp
private void plotButton_Click(object sender, RoutedEventArgs e)
{
    ...
    Action doPlotButtonWorkAction = new Action(doPlotButtonWork);
    doPlotButtonWorkAction.BeginInvoke(null, null);
}
```

此时代码将编译通过，但如果你尝试运行它，单击 Plot Graph 时它将无法正确工作。这是因为 doPlotButtonWork 方法中的多个语句尝试访问用户界面项目，而该方法不在 UI 线程上运行。你在第 23 章中遇到过此问题，并且当时也看到了解决方案——使用 UI 线程的 Dispatcher 对象来访问 UI 元素。以下步骤将修改这些语句，以便从正确的线程使用 Dispatcher 对象访问用户界面项目。

- 6. 将以下 using 语句添加到文件顶部的列表中：

```csharp
using System.Windows.Threading;
```

DispatcherPriority 枚举位于此命名空间中。当你使用 Dispatcher 对象安排代码在 UI 线程上运行时，将使用此枚举。

- 7. 在 doPlotButtonWork 方法开头，检查初始化 bytesPerPixel 变量的语句：

```csharp
private void doPlotButtonWork()
{
    int bytesPerPixel = 0;
    plotButton.Dispatcher.Invoke(new Action(() =>
    {
        bytesPerPixel = (graphBitmap.Format.BitsPerPixel + 7) / 8;
    }), DispatcherPriority.ApplicationIdle);
}
```

请回顾第 23 章的内容，你可以通过任何 UI 元素的 Dispatcher 属性访问 Dispatcher 对象。此代码使用 plotButton 按钮。Invoke 方法需要一个委托和一个可选的调度程序优先级。在此示例中，委托引用一个 lambda 表达式。该表达式中的代码在 UI 线程上运行。DispatcherPriority 参数指示此语句应仅在应用程序空闲且用户界面中没有其他更重要的活动（例如用户单击按钮、键入文本或移动窗口）时才运行。

- 8. 检查 `doPlotButtonWork` 方法中的最后三条语句。它们如下所示：

```csharp
private void doPlotButtonWork()
{
    ...
    duration.Content = string.Format("Duration (ms): {0}", watch.ElapsedMilliseconds);
    graphBitmap.WritePixels(new Int32Rect(0, 0, pixelWidth, pixelHeight), data,
        stride, 0);
    graphImage.Source = graphBitmap;
}
```

- 9. 修改这些语句，并使用 `Dispatcher.Invoke` 方法运行它们，如下面的粗体所示：

```csharp
private void doPlotButtonWork()
{
    ...
    plotButton.Dispatcher.Invoke(new Action(() =>
    {
        duration.Content = string.Format("Duration (ms): {0}", watch.ElapsedMilliseconds);
        graphBitmap.WritePixels(new Int32Rect(0, 0, pixelWidth, pixelHeight), data,
        stride, 0);
        graphImage.Source = graphBitmap;
    }), DispatcherPriority.ApplicationIdle);
}
```

此代码将这些语句转换为封装在 `Action` 委托中的 lambda 表达式，然后使用 `Dispatcher` 对象调用此委托。

- 10. 在 **“调试”** 菜单上，单击 **“启动不调试”** 以生成并运行应用程序。

- 11. 在 Graph Demo 窗口中，单击 **“绘制图形”**，在图形出现之前快速将窗口拖动到屏幕上的另一个位置。你会发现窗口会立即响应，而不会等待图形先出现。

- 12. 关闭 Graph Demo 窗口。

## 取消任务和处理异常

执行长时间运行操作的应用程序的另一常见要求是，在必要时能够停止这些操作。但是，你不应简单地中止任务，因为这可能会使应用程序中的数据处于不确定状态。相反，TPL 实现了一种协作式取消策略。协作式取消使任务能够



选择一个方便的点来停止处理，并且在必要时还能撤销取消前已执行的任何工作。

## 协作取消的机制

协作取消基于取消令牌的概念。取消令牌是一个表示取消一个或多个任务请求的结构。任务运行的方法应包含 System.Threading.CancellationToken 参数。想要取消任务的应用程序将此参数的布尔型 IsCancellationRequested 属性设置为 true。任务中运行的方法可以在处理过程中的各个点查询此属性。如果在任何点将此属性设置为 true，则它知道应用程序已请求取消该任务。此外，该方法知道迄今为止已完成的工作，因此可以在必要时撤销任何更改，然后结束。或者，如果该方法不想取消任务，可以简单地忽略该请求并继续运行。

> 提示 你应该在任务中频繁检查取消令牌，但不要频繁到对任务性能产生不利影响。如果可能，你应至少每 10 毫秒检查一次取消，但不要比每 1 毫秒更频繁。

应用程序通过创建 System.Threading.CancellationTokenSource 对象并查询该对象的 Token 属性来获取 CancellationToken。然后，应用程序可以将此 CancellationToken 对象作为参数传递给它创建和运行的任务所启动的任何方法。如果应用程序需要取消任务，它会调用 CancellationTokenSource 对象的 Cancel 方法。此方法会设置传递给所有任务的 CancellationToken 的 IsCancellationRequested 属性。

以下代码示例演示如何创建取消令牌并使用它来取消任务。initiateTasks 方法实例化 cancellationTokenSource 变量，并获取通过该变量可用的 CancellationToken 对象的引用。然后，代码创建并运行一个执行 doWork 方法的任务。稍后，代码调用取消令牌源的 Cancel 方法，该方法设置取消令牌。doWork 方法查询取消令牌的 IsCancellationRequested 属性。如果设置了该属性，则该方法终止；否则，它继续运行。

```csharp
public class MyApplication
{
    ...
    // Method that creates and manages a task
    private void initiateTasks()
    {
        // Create the cancellation token source and obtain a cancellation token
        CancellationTokenSource cancellationTokenSource = new CancellationTokenSource();
        CancellationToken cancellationToken = cancellationToken.Token;

        // Create a task and start it running the doWork method
        Task myTask = Task.Factory.StartNew(() => doWork(cancellationToken));
        ...
        if (...)
        {
            // Cancel the task
            cancellationTokenSource.Cancel();
        }
        ...
    }
}
```

```csharp
// Method run by the task
private void doWork(CancellationToken token)
{
    ...
    // If the application has set the cancellation token, finish processing
    if (token.IsCancellationRequested)
    {
        // Tidy up and finish
        ...
        return;
    }
    // If the task has not been canceled, continue running as normal
    ...
}
```

这种方法不仅对取消处理提供了高度控制，而且可以扩展到任意数量的任务。你可以启动多个任务，并将相同的 CancellationToken 对象传递给每个任务。如果在 CancellationTokenSource 对象上调用 Cancel，每个任务都会看到 IsCancellationRequested 属性已被设置，并可以相应地做出反应。

你还可以使用 Register 方法向取消令牌注册回调方法。当应用程序调用相应 CancellationTokenSource 对象的 Cancel 方法时，此回调会运行。但是，你无法保证此方法何时执行；它可能在任务执行其自身取消处理之前或之后执行，甚至在该过程中执行。

```csharp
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

- 1. 使用 Visual Studio 2010，打开位于你文档文件夹中 \\Microsoft Press\\Visual CSharp Step By Step(Chapter 27)\\GraphDemo Canceling Tasks 文件夹的 GraphDemo 解决方案。这是上一个练习中 GraphDemo 应用程序的已完成副本，它使用任务和线程来提高响应能力。

- 2. 在解决方案资源管理器中，在 GraphDemo 项目中，双击 GraphWindow.xaml 以在设计视图窗口中显示窗体。

- 3. 从工具箱中，将 Button 控件添加到窗体中 duration 标签下方。使按钮与 plotButton 按钮水平对齐。在属性窗口中，将新按钮的 Name 属性更改为 cancelButton，并将 Content 属性更改为 Cancel。修改后的窗体应如下图所示。

![](img/463ad6792591f4a313df4fe3bda5f9d3_665_0.png)

- 4. 双击 Cancel 按钮以创建名为 cancelButton_Click 的 Click 事件处理方法。

- 5. 在 GraphWindow.xaml.cs 文件中，找到 getDataForGraph 方法。此方法创建应用程序使用的任务并等待它们完成。将 Task 变量的声明移动到 GraphWindow 类的类级别，如以下代码中粗体所示，然后修改 getDataForGraph 方法以实例化这些变量：

```csharp
public partial class GraphWindow : Window
{
    ...
    private Task first, second, third, fourth;
    ...
    private byte[] getDataForGraph(int dataSize)
    {
        byte[] data = new byte[dataSize];
        first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth /
        8));
        second = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 8,
        pixelWidth / 4));
        third = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 4,
        pixelWidth * 3 / 8));
        fourth = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth * 3 /
        8, pixelWidth / 2));
        Task.WaitAll(first, second, third, fourth);
        return data;
    }
}
```

- 6. 将以下 using 语句添加到文件顶部的列表中：

```csharp
using System.Threading;
```

协作取消使用的类型位于此命名空间中。

- 7. 向 GraphWindow 类添加名为 tokenSource 的 CancellationTokenSource 成员，并将其初始化为 null，如这里粗体所示：

```csharp
public partial class GraphWindow : Window
{
    ...
    private Task first, second, third, fourth;
    private CancellationTokenSource tokenSource = null;
    ...
}
```

- 8. 找到 generateGraphData 方法，并向方法定义添加名为 token 的 CancellationToken 参数：

```csharp
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd,
CancellationToken token)
{
    ...
}
```

- 9. 在 generateGraphData 方法中，在内部 for 循环开始处，添加接下来粗体所示的代码以检查是否请求了取消。如果是，则从方法返回；否则，继续计算值并绘制图形。

```csharp
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd,
CancellationToken token)
{
    int a = pixelWidth / 2;
    int b = a * a;
    int c = pixelHeight / 2;

    for (int x = partitionStart; x < partitionEnd; x++)
    {
        int s = x * x;
        double p = Math.Sqrt(b - 4 * a * c);
        for (double i = -p; i < p; i += 3)
        {
            if (token.IsCancellationRequested)
            {
                return;
            }
        }

        double r = Math.Sqrt(s + i * i) / a;
        double q = (r - 1) * Math.Sin(24 * r);
        double y = i / 3 + (q * c);
        plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
    }
}
```

- 10. 在 getDataForGraph 方法中，添加以下粗体所示的语句，这些语句实例化 tokenSource 变量并将 CancellationToken 对象检索到名为 token 的变量中：

```csharp
private byte[] getDataForGraph(int dataSize)
{
    byte[] data = new byte[dataSize];
    tokenSource = new CancellationTokenSource();
    CancellationToken token = tokenSource.Token;
    ...
}
```

- 11. 修改创建和运行四个任务的语句，并将 token 变量作为最终参数传递给 generateGraphData 方法：

```csharp
first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 8,
    token));
second = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 8,
    pixelWidth / 4, token));
third = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 4, pixelWidth
    * 3 / 8, token));
fourth = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth * 3 / 8,
    pixelWidth / 2, token));
```

- 12. 在 cancelButton_Click 方法中，添加这里粗体所示的代码：

```csharp
private void cancelButton_Click(object sender, RoutedEventArgs e)
{
    if (tokenSource != null)
    {
        tokenSource.Cancel();
    }
}
```

此代码检查 tokenSource 变量是否已实例化；如果已实例化，则代码在此变量上调用 Cancel 方法。

- 13. 在“调试”菜单上，单击“开始执行(不调试)”以生成并运行应用程序。





14. 在 GraphDemo 窗口中，单击 **绘制图形**，并验证图表的显示与之前相同。

15. 再次单击 **绘制图形**，然后快速单击 **取消**。

如果你操作足够快，在生成图表数据之前单击 **取消**，此操作会导致任务正在运行的方法返回。由于数据不完整，图表将出现空洞，如下图所示。（空洞的大小取决于你单击 **取消** 的速度。）

![](img/463ad6792591f4a313df4fe3bda5f9d3_668_0.png)

16. 关闭 GraphDemo 窗口，并返回到 Visual Studio。

你可以通过检查 **任务** 对象的 **状态** 属性来确定任务是否已完成或已取消。**状态** 属性包含来自 **System.Threading.Tasks.TaskStatus** 枚举的值。以下列表描述了你可能会遇到的一些状态值（还有其他值）：

- **已创建** 这是任务的初始状态。它已被创建，但尚未计划运行。
- **等待运行** 任务已计划，但尚未开始运行。
- **正在运行** 任务当前正由某个线程执行。
- **已运行至完成** 任务已成功完成，没有任何未处理的异常。
- **已取消** 任务在开始运行前已被取消，或者它确认了取消并在未引发异常的情况下完成。
- **已出错** 任务因异常而终止。

在下一个练习中，你将尝试报告每个任务的状态，以便你可以看到它们何时完成或已取消。

## 取消 Parallel For 或 ForEach 循环

Parallel.For 和 Parallel.ForEach 方法不提供对已创建 Task 对象的直接访问。事实上，你甚至不知道有多少个任务在运行—.NET Framework 会根据可用资源和计算机当前工作负载，使用其自身的启发式算法来确定最佳任务数量。如果你想提前停止 Parallel.For 或 Parallel.ForEach 方法，必须使用 ParallelLoopState 对象。你指定为循环体的方法必须包含一个额外的 ParallelLoopState 参数。TPL 会创建一个 ParallelLoopState 对象，并将其作为该参数传递给方法。TPL 使用此对象来保存每个方法调用的信息。该方法可以调用此对象的 Stop 方法，以指示 TPL 不应尝试执行已开始并完成的迭代之后的任何迭代。以下示例显示 Parallel.For 方法为每次迭代调用 doLoopWork 方法。doLoopWork 方法检查迭代变量；如果其值大于 600，则该方法调用 ParallelLoopState 参数的 Stop 方法。这会导致 Parallel.For 方法停止运行循环的进一步迭代。（当前正在运行的迭代可能会继续执行至完成。）

> **注意** 请记住，Parallel.For 循环中的迭代并非按特定顺序运行。因此，当迭代变量的值为 600 时取消循环，并不能保证之前的 599 次迭代已经运行。同样，一些值大于 600 的迭代可能已经完成。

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

1. 在 Visual Studio 中，在代码和文本编辑器窗口中，找到 getDataForGraph 方法。

2. 将以下粗体显示的代码添加到此方法中。这些语句生成一个包含每个任务在运行完成后状态的字符串，并显示一个包含此字符串的消息框。

```
private byte[] getDataForGraph(int dataSize)
{
    ...
    Task.WaitAll(first, second, third, fourth);

    String message = String.Format("Status of tasks is {0}, {1}, {2}, {3}",
        first.Status, second.Status, third.Status, fourth.Status);
    MessageBox.Show(message);

    return data;
}
```

3. 在“调试”菜单上，单击“启动但不调试”。

4. 在 GraphDemo 窗口中，单击“绘制图形”但不要单击“取消”。验证是否出现以下消息框，该框报告任务的状态为 RanToCompletion（四次），然后单击“确定”。请注意，只有在单击“确定”后，图表才会出现。

![](img/463ad6792591f4a313df4fe3bda5f9d3_670_0.png)

5. 在 GraphDemo 窗口中，再次单击“绘制图形”，然后快速单击“取消”。

令人惊讶的是，出现的消息框仍然报告每个任务的状态为 RanToCompletion，尽管图表出现了空洞。这是因为，虽然你使用取消令牌向每个任务发送了取消请求，但它们正在运行的方法只是返回了。.NET Framework 运行时不知道任务是否实际被取消，还是被允许运行至完成并简单地忽略了取消请求。

6. 关闭 GraphDemo 窗口，并返回到 Visual Studio。

那么，如何指示任务已被取消，而不是被允许运行至完成呢？答案在于作为参数传递给任务正在运行的方法的 CancellationToken 对象。CancellationToken 类提供一个名为 ThrowIfCancellationRequested 的方法。该方法测试取消令牌的 IsCancellationRequested 属性；如果为 true，则该方法会引发 OperationCanceledException 异常并中止任务正在运行的方法。

启动线程的应用程序应做好捕获和处理此异常的准备，但这引出了另一个问题。如果任务通过引发异常来终止，它实际上会恢复到 Faulted 状态。即使异常是 OperationCanceledException 异常，情况也是如此。只有当任务在不引发异常的情况下被取消时，它才会进入 Canceled 状态。那么，任务如何引发 OperationCanceledException 而不将其视为异常呢？

答案在于任务本身。要使任务认识到 OperationCanceledException 是以受控方式取消任务的结果，而不仅仅是由其他情况引起的异常，它必须知道操作实际上已被取消。只有当它能够检查取消令牌时，才能做到这一点。你已将此令牌作为参数传递给任务运行的方法，但任务实际上并未查看这些参数。（它认为这些是方法的事务，不予关注。）相反，你在创建任务时指定取消令牌，可以作为 Task 构造函数的参数，也作为你用来创建和运行任务的 TaskFactory 对象的 StartNew 方法的参数。以下代码显示基于 GraphDemo 应用程序的示例。请注意，token 参数既作为单独的参数传递给 generateGraphData 方法（与之前一样），也作为 StartNew 方法的参数：

```
Task first = null;
tokenSource = new CancellationTokenSource();
CancellationToken token = tokenSource.Token;
...
first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 8, token),
token);
```

现在，当任务正在运行的方法引发 OperationCanceledException 异常时，任务背后的基础结构会检查 CancellationToken。如果它指示任务已被取消，则基础结构会处理 OperationCanceledException 异常，确认取消，并将任务状态设置为 Canceled。然后基础结构会引发 TaskCanceledException，你的应用程序应做好捕获它的准备。这正是你在下一个练习中将要做的，但在此之前，你需要多了解一些有关任务如何引发异常以及应如何处理这些异常的信息。

## 使用 AggregateException 类处理任务异常

在本书中，你已经了解到异常处理是任何商业应用程序的重要组成部分。你迄今遇到的异常处理构造使用简单，如果仔细使用，捕获异常并确定引发异常的代码片段是一件简单的事。但是，当你开始将工作划分为多个



concurrent tasks, tracking and handling exceptions becomes a more complex problem. The issue is that different tasks might each generate their own exceptions, and you need a way to catch and handle multiple exceptions that might be thrown concurrently. This is where the AggregateException class comes in.

并发任务时，跟踪和处理异常会变得更加复杂。问题是不同的任务可能各自生成自己的异常，你需要一种方法来捕获和处理可能并发抛出的多个异常。AggregateException 类正是为此而设。

An AggregateException acts as a wrapper for a collection of exceptions. Each of the exceptions in the collection might be thrown by different tasks. In your application, you can catch the AggregateException exception and then iterate through this collection and perform any necessary processing. To help you, the AggregateException class provides the Handle method. The Handle method takes a Func<Exception, bool> delegate that references a method. The referenced method takes an Exception object as its parameter and returns a Boolean value. When you call Handle, the referenced method runs for each exception in the collection in the AggregateException object. The referenced method can examine the exception and take the appropriate action. If the referenced method handles the exception, it should return true. If not, it should return false. When the Handle method completes, any unhandled exceptions are bundled together into a new AggregateException and this exception is thrown; a subsequent outer exception handler can then catch this exception and process it.

AggregateException 类充当异常集合的包装器。集合中的每个异常可能由不同的任务抛出。在应用程序中，你可以捕获 AggregateException 异常，然后遍历此集合并执行任何必要的处理。为了帮助你，AggregateException 类提供了 Handle 方法。Handle 方法接受一个引用方法的 Func<Exception, bool> 委托。引用的方法将 Exception 对象作为其参数并返回布尔值。当你调用 Handle 时，引用的方法会针对 AggregateException 对象中的集合中的每个异常运行。引用的方法可以检查异常并采取适当的操作。如果引用的方法处理了异常，则应返回 true。否则，应返回 false。当 Handle 方法完成时，任何未处理的异常都会捆绑到一个新的 AggregateException 中并抛出此异常；随后的外部异常处理程序可以捕获此异常并对其进行处理。

In the next exercise, you will see how to catch an AggregateException and use it to handle the TaskCanceledException exception thrown when a task is canceled.

在下一个练习中，你将看到如何捕获 AggregateException 并使用它来处理任务取消时抛出的 TaskCanceledException 异常。

## Acknowledge cancellation, and handle the AggregateException exception

## 确认取消，并处理 AggregateException 异常

- 1. In Visual Studio, display the GraphWindow.xaml file in the Design View window.

- 1. 在 Visual Studio 中，在设计视图窗口中显示 GraphWindow.xaml 文件。

- 2. From the Toolbox, add a Label control to the form underneath the cancelButton button. Align the left edge of the Label control with the left edge of the cancelButton button.

- 2. 从工具箱中，将 Label 控件添加到窗体上 cancelButton 按钮下方。将 Label 控件的左边缘与 cancelButton 按钮的左边缘对齐。

- 3. Using the Properties window, change the Name property of the Label control to status, and remove the value in the Content property.

- 3. 使用属性窗口，将 Label 控件的 Name 属性更改为 status，并删除 Content 属性中的值。

- 4. Return to the Code and Text Editor window displaying the GraphWindow.xaml.cs file, and add the following method below the getDataForGraph method:

- 4. 返回显示 GraphWindow.xaml.cs 文件的代码和文本编辑器窗口，在 getDataForGraph 方法下方添加以下方法：

```
private bool handleException(Exception e)
{
    if (e is TaskCanceledException)
    {
        plotButton.Dispatcher.Invoke(new Action(() =>
        {
            plotButton.Content = "Tasks Canceled";
        }), DispatcherPriority.ApplicationIdle);
        return true;
    }
    else
    {
        return false;
    }
}
```

This method examines the Exception object passed in as a parameter; if it is a TaskCanceledException object, the method displays the text "Tasks Canceled" in the status label on the form and returns true to indicate that it has handled the exception; otherwise, it returns false.

此方法检查作为参数传入的 Exception 对象；如果它是 TaskCanceledException 对象，则该方法在窗体上的 status 标签中显示文本 "Tasks Canceled" 并返回 true 以指示已处理异常；否则，返回 false。

- 5. In the getDataForGraph method, modify the statements that create and run the tasks and specify the CancellationToken object as the second parameter to the StartNew method, as shown in bold in the following code:

- 5. 在 getDataForGraph 方法中，修改创建和运行任务的语句，并将 CancellationToken 对象指定为 StartNew 方法的第二个参数，如以下代码中粗体所示：

```
private byte[] getDataForGraph(int dataSize)
{
    byte[] data = new byte[dataSize];
    tokenSource = new CancellationTokenSource();
    CancellationToken token = tokenSource.Token;

    ...
    first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 8,
        token), token);
    second = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 8,
        pixelWidth / 4, token), token);
    third = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 4,
        pixelWidth * 3 / 8, token), token);
    fourth = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth * 3 / 8,
        pixelWidth / 2, token), token);
    Task.WaitAll(first, second, third, fourth);
    ...
}
```

- 6. Add a try block around the statements that create and run the tasks, and wait for them to complete. If the wait is successful, display the text "Tasks Completed" in the status label on the form by using the Dispatcher.Invoke method. Add a catch block that handles the AggregateException exception. In this exception handler, call the Handle method of the AggregateException object and pass a reference to the handleException method. The code shown next in bold highlights the changes you should make:

- 6. 在创建和运行任务的语句周围添加 try 块，并等待它们完成。如果等待成功，请使用 Dispatcher.Invoke 方法在窗体上的 status 标签中显示文本 "Tasks Completed"。添加一个处理 AggregateException 异常的 catch 块。在此异常处理程序中，调用 AggregateException 对象的 Handle 方法并传递 handleException 方法的引用。接下来显示的粗体代码突出了你应进行的更改：

```
private byte[] getDataForGraph(int dataSize)
{
    byte[] data = new byte[dataSize];
    tokenSource = new CancellationTokenSource();
    CancellationToken token = tokenSource.Token;

    try
    {
        first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 8,
            token), token);
        second = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 8,
            pixelWidth / 4, token), token);
        third = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 4,
            pixelWidth * 3 / 8, token), token);
        fourth = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth * 3 / 8,
            pixelWidth / 2, token), token);
        Task.WaitAll(first, second, third, fourth);
        plotButton.Dispatcher.Invoke(new Action(() =>
        {
            status.Content = "Tasks Completed";
        }), DispatcherPriority.ApplicationIdle);
    }
    catch (AggregateException ae)
    {
        ae.Handle(handleException);
    }

    String message = String.Format("Status of tasks is {0}, {1}, {2}, {3}",
        first.Status, second.Status, third.Status, fourth.Status);
    MessageBox.Show(message);
    return data;
}
```

- 7. In the generateDataForGraph method, replace the if statement that examines the IsCancellationProperty of the CancellationToken object with code that calls the ThrowIfCancellationRequested method, as shown here in bold:

- 7. 在 generateDataForGraph 方法中，替换检查 CancellationToken 对象的 IsCancellationProperty 的 if 语句，改为调用 ThrowIfCancellationRequested 方法的代码，如下面粗体所示：

```
private void generateDataForGraph(byte[] data, int partitionStart,
    int partitionEnd, CancellationToken token)
{
    ...
    for (int x = partitionStart; x < partitionEnd; x++)
    {
        ...
        for (double i = -p; i < p; i += 3)
        {
            token.ThrowIfCancellationRequested();
            ...
        }
    }
    ...
}
```

- 8. On the Debug menu, click Start Without Debugging.

- 8. 在“调试”菜单上，单击“启动但不调试”。

- 9. In the Graph Demo window, click Plot Graph and verify that the status of every task is reported as RanToCompletion, the graph is generated, and the status label displays the message “Tasks Completed”.

- 9. 在“图形演示”窗口中，单击“绘制图形”，并验证每个任务的状态都报告为 RanToCompletion，图形已生成，且状态标签显示消息“Tasks Completed”。

- 10. Click Plot Graph again, and then quickly click Cancel. If you are quick, the status of one or more tasks should be reported as Canceled, the status label should display the text “Tasks Canceled,” and the graph should be displayed with holes. If you are not quick enough, repeat this step to try again!

- 10. 再次单击“绘制图形”，然后快速单击“取消”。如果你足够快，一个或多个任务的状态应报告为 Canceled，状态标签应显示文本“Tasks Canceled”，并且图形应带有空洞显示。如果你不够快，请重复此步骤再试一次！

- 11. Close the Graph Demo window, and return to Visual Studio.

- 11. 关闭“图形演示”窗口，并返回到 Visual Studio。

## Using Continuations with Canceled and Faulted Tasks

## 将延续与已取消和出错的任务配合使用

If you need to perform additional work when a task is canceled or raises an unhandled exception, remember that you can use the ContinueWith method with the appropriate TaskContinuationOptions value. For example, the following code creates a task that runs the method doWork. If the task is canceled, the ContinueWith method specifies that another task should be created and run the method doCancellationWork. This method can perform some simple logging or tidying up. If the task is not canceled, the continuation does not run.

如果在任务被取消或引发未处理异常时需要执行其他工作，请记住，你可以使用适当的 TaskContinuationOptions 值配合 ContinueWith 方法。例如，以下代码创建一个运行 doWork 方法的任务。如果任务被取消，ContinueWith 方法指定应创建并运行 doCancellationWork 方法的另一个任务。该方法可以执行一些简单的日志记录或清理工作。如果任务未被取消，则延续不会运行。

```
Task task = new Task(doWork);
task.ContinueWith(doCancellationWork, TaskContinuationOptions.OnlyOnCanceled);
task.Start();
...
private void doWork()
{
    // The task runs this code when it is started
}
...
private void doCancellationWork(Task task)
{
    // The task runs this code when doWork completes
    ...
}
```

Similarly, you can specify the value TaskContinuationOptions.OnlyOnFaulted to specify a continuation that runs if the original method run by the task raises an unhandled exception.

同样，你可以指定 TaskContinuationOptions.OnlyOnFaulted 值，以指定在任务运行的原始方法引发未处理异常时运行的延续。

In this chapter, you learned why it is important to write applications that can scale across multiple processors and processor cores. You saw how to use the Task Parallel Library to run operations in parallel, and how to synchronize concurrent operations and wait for them to complete. You learned how to use the Parallel class to parallelize some common programming constructs, and you also saw when it is inappropriate to parallelize code. You used tasks and threads together in a graphical user interface to improve responsiveness and throughput, and you saw how to cancel tasks in a clean and controlled manner.

在本章中，你了解了编写可跨多个处理器和处理器核心扩展的应用程序的重要性。你了解了如何使用任务并行库并行运行操作，以及如何同步并发操作并等待它们完成。你学习了如何使用 Parallel 类来并行化一些常见的编程结构，并且还了解了何时不宜并行化代码。你在图形用户界面中一起使用了任务和线程以提高响应能力和吞吐量，并且了解了如何以干净且受控的方式取消任务。

- If you want to continue to the next chapter
  Keep Visual Studio 2010 running, and turn to Chapter 28.
- If you want to exit Visual Studio 2010 now
  On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

- 如果要继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 28 章。
- 如果要立即退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到“保存”对话框，请单击“是”并保存项目。





## 第 27 章 快速参考

| 要 | 执行此操作 |
| :--- | :--- |
| 创建任务并运行它 | 可以使用 `TaskFactory` 对象的 `StartNew` 方法在单个步骤中创建并运行任务：<br>`Task task = TaskFactory.StartNew(doWork);`<br>`...`<br>`private void doWork()`<br>`{`<br>`    // The task runs this code when it is started`<br>`    ...`<br>`}`<br>或者创建引用要运行方法的新 `Task` 对象并调用 `Start` 方法：<br>`Task task = new Task(doWork);`<br>`task.Start();` |
| 等待任务完成 | 调用 `Task` 对象的 `Wait` 方法：<br>`Task task = ...;`<br>`...`<br>`task.Wait();` |
| 等待多个任务完成 | 调用 `Task` 类的静态 `WaitAll` 方法，并指定要等待的任务：<br>`Task task1 = ...;`<br>`Task task2 = ...;`<br>`Task task3 = ...;`<br>`Task task4 = ...;`<br>`...`<br>`Task.WaitAll(task1, task2, task3, task4);` |
| 指定任务完成后在新任务中运行的方法 | 调用任务的 `ContinueWith` 方法，并将方法指定为延续：<br>`Task task = new Task(doWork);`<br>`task.ContinueWith(doMoreWork);`<br>`TaskContinuationOptions.NotOnFaulted);` |
| 从任务返回值 | 使用 `Task<TResult>` 对象运行方法，其中类型参数 `T` 指定方法返回值的类型。使用任务的 `Result` 属性等待任务完成并返回值：<br>`Task<int> calculateValueTask = new Task<int>(() =>`<br>`calculateValue(...));`<br>`calculateValueTask.Start(); // Invoke the calculateValue method`<br>`...`<br>`int calculatedData = calculateValueTask.Result; // Block until`<br>`calculateValueTask completes` |
| 使用并行任务执行循环迭代和语句序列 | 使用 Parallel.For 和 Parallel.ForEach 方法通过任务执行循环迭代：<br>Parallel.For(0, 100, performLoopProcessing);<br>...<br>private void performLoopProcessing(int x)<br>{<br>    // Perform loop processing<br>}<br>使用 Parallel.Invoke 方法通过单独任务执行并发方法调用：<br>Parallel.Invoke(<br>    doWork,<br>    doMoreWork,<br>    doYetMoreWork<br>); |
| 处理一个或多个任务引发的异常 | 捕获 AggregateException 异常。使用 Handle 方法指定可处理 AggregateException 对象中每个异常的方法。如果异常处理方法处理了异常，则返回 true；否则，返回 false。<br>try<br>{<br>    Task task = Task.Factory.StartNew(...);<br>    ...<br>}<br>catch (AggregateException ae)<br>{<br>    ae.Handle(new Func<Exception, bool>(handleException));<br>}<br>...<br>private bool handleException(Exception e)<br>{<br>    if (e is TaskCanceledException)<br>    {<br>        ...<br>        return true;<br>    }<br>    else<br>    {<br>        return false;<br>    }<br>} |
| 在任务中支持取消 | 通过创建 CancellationTokenSource 对象并在任务运行的方法中使用 CancellationToken 参数来实现协作式取消。在任务方法中，调用 CancellationToken 参数的 ThrowIfCancellationRequested 方法以引发 OperationCanceledException 异常并终止任务：<br><br>private void generateGraphData(..., CancellationToken token)<br>{<br>    ...<br>    token.ThrowIfCancellationRequested();<br>    ...<br>} |

## 执行并行数据访问

**完成本章后，您将能够：**

- 使用 PLINQ 并行化耗时的 LINQ 查询。
- 使用并行并发集合类以线程安全的方式维护数据集合。
- 使用并行同步基元协调并发任务操作的数据访问。

在第 27 章“任务并行库简介”中，您了解了如何利用 .NET Framework 的新功能并行执行操作。前面的章节还向您展示了如何使用语言集成查询 (LINQ) 以声明方式访问数据。典型的 LINQ 查询生成可枚举的结果集，您可以串行遍历此集合以检索数据。如果用于生成结果集的数据源很大，运行 LINQ 查询可能需要很长时间。许多面临查询优化问题的数据库管理系统通过使用将识别查询数据的过程分解为一系列任务的算法来解决此问题，然后并行运行这些任务，并在任务完成后合并结果以生成完成的结果集。任务并行库 (TPL) 的设计者决定为 LINQ 提供类似的设施，其结果是并行 LINQ，即 PLINQ。您将在本章的第一部分学习 PLINQ。

但是，PLINQ 并不总是应用程序中最合适的技术。如果您手动创建自己的任务，则需要确保运行任务的并发线程正确协调其活动。TPL 提供可让您等待任务完成的方法，您可以使用这些方法在非常粗糙的级别上协调任务。但请考虑如果两个任务尝试访问和修改相同数据会发生什么。如果两个任务同时运行，它们的重叠操作可能会损坏数据。这种情况可能导致难以纠正的错误，主要是因为其不可预测性。自版本 1.0 起，Microsoft .NET Framework 就提供了可用于锁定数据和协调线程的基元，但要有效地使用它们，您必须很好地了解线程交互的方式。TPL 包含这些基元的多种变体，并包含可跨任务同步数据访问的专用集合类。这些类隐藏了协调数据访问所涉及的大部分复杂性。您将在本章的后半部分了解如何使用其中一些新的同步基元和集合类。

## 使用 PLINQ 并行化声明式数据访问

在前面的章节中，您了解了 LINQ 从可枚举数据结构检索数据有多么强大。在 .NET Framework 4.0 中，LINQ 通过使用 TPL 的一部分技术进行了扩展，以帮助您提高性能并并行化某些查询操作。这些扩展就是 PLINQ。

PLINQ 通过将数据集划分为分区，然后使用任务并行检索每个分区中与查询指定条件匹配的数据来工作。任务完成后，每个分区检索到的结果将合并为单个可枚举的结果集。PLINQ 适用于涉及大量元素的数据集的场景，或者如果指定的匹配数据条件涉及复杂且昂贵的操作。

PLINQ 的主要目标是尽可能不具侵入性。如果您有大量现有的 LINQ 查询，则不希望修改代码以使其能够与最新版本的 .NET Framework 一起运行。为了实现这一点，.NET Framework 包含可与可枚举对象一起使用的扩展方法 AsParallel。AsParallel 方法返回一个 ParallelQuery 对象，其行为与原始可枚举对象类似，只不过它为许多 LINQ 运算符（例如 join 和 where）提供了并行实现。这些 LINQ 运算符的新实现基于 TPL，并使用各种算法尽可能并行运行 LINQ 查询的部分内容。

与并行计算世界中的其他情况一样，AsParallel 方法并非魔法。您无法保证代码会加速；这完全取决于 LINQ 查询的性质以及它们执行的任务是否适合并行化。要了解 PLINQ 的工作原理及其有用的情况，查看一些示例会有所帮助。以下部分中的练习演示了一对简单的场景。

## 使用 PLINQ 在遍历集合时提高性能

第一个场景很简单。考虑一个遍历集合并基于处理器密集型计算从集合中检索元素的 LINQ 查询。只要计算相互独立，这种形式的查询就可以从并行执行中受益。集合中的元素可以划分为若干个分区；确切数量取决于计算机的当前负载和可用 CPU 的数量。每个分区中的元素可以由单独的线程处理。处理完所有分区后，可以合并结果。任何支持通过索引访问元素的集合（例如数组或实现 IList<T> 接口的集合）都可以以这种方式管理。





> 注意 如果计算需要访问共享数据，则必须同步线程。这可能会带来开销，并可能抵消并行化查询的好处。

## 并行化简单集合上的 LINQ 查询

- 1. 使用 Microsoft Visual Studio 2010，打开 PLINQ 解决方案，该解决方案位于你的文档文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 28\\PLINQ 文件夹中。

- 2. 在解决方案资源管理器中，双击 Program.cs 以在代码和文本编辑器窗口中显示该文件。

这是一个控制台应用程序。应用程序的骨架结构已为你创建。Program 类包含名为 Test1 和 Test2 的两个方法，用于说明一对常见场景。Main 方法依次调用每个测试方法。

两个测试方法具有相同的一般结构；它们创建一个 LINQ 查询，运行它，并显示所用时间。每个方法的代码几乎与实际创建和运行查询的语句完全分离。你将在完成这一组练习的过程中添加这些语句。

- 3. 找到 Test1 方法。该方法创建一个大型整数数组，并用 0 到 200 之间的一组随机数填充它。随机数生成器已设置种子，因此每次运行应用程序时都应该获得相同的结果。你将添加一个 LINQ 查询，用于检索该数组中所有大于 100 的数字。

- 4. 在该方法的第一个 TODO 注释之后，添加此处以粗体显示的 LINQ 查询：

```csharp
// TO DO: Create a LINQ query that retrieves all numbers that are greater than 100
var over100 = from n in numbers
              where TestIfTrue(n > 100)
              select n;
```

单独的测试 n > 100 计算密集程度不足，无法显示并行化此查询的好处，因此代码会调用名为 TestIfTrue 的方法，该方法通过执行 SpinWait 操作稍微减慢速度。SpinWait 方法会导致处理器在短时间内不断执行特殊“无操作”指令循环，使处理器保持忙碌但不实际执行任何工作。（这称为旋转。）TestIfTrue 方法如下所示：

```csharp
public static bool TestIfTrue(bool expr)
{
    Thread.SpinWait(1000);
    return expr;
}
```

- 5. 在 Test1 方法的第二个 TODO 注释之后，添加此处以粗体显示的以下代码：

```csharp
// TODO: Run the LINQ query, and save the results in a List<int> object
List<int> numbersOver100 = new List<int>(over100);
```

请记住，LINQ 查询使用延迟执行，因此在从中检索结果之前不会运行。此语句创建一个 List<int> 对象，并使用运行 over100 查询的结果填充它。

- 6. 在 Test1 方法的第三个 TODO 注释之后，添加此处以粗体显示的以下语句：

```csharp
// TODO: Display the results
Console.WriteLine("There are {0} numbers over 100.", numbersOver100.Count);
```

- 7. 在“调试”菜单上，单击“启动但不调试”。记录运行 Test 1 所用的时间以及数组中大于 100 的项目数量。

- 8. 多次运行应用程序，并计算时间的平均值。验证大于 100 的项目数量每次都相同。完成后返回 Microsoft Visual Studio。

- 9. LINQ 查询返回的每个项目都与所有其他行独立，因此此查询非常适合分区。修改定义 LINQ 查询的语句，并为 numbers 数组指定 AsParallel 扩展方法，如此处以粗体显示：

```csharp
var over100 = from n in numbers.AsParallel()
      where n > 100
      select n;
```

- 10. 在“调试”菜单上，单击“启动但不调试”。验证 Test 1 报告的项目数量与之前相同，但执行测试所用的时间已显著减少。多次运行测试，并计算测试所需时间的平均值。如果在双核处理器（或双处理器计算机）上运行，你应该看到时间减少了 40% 到 45%。如果拥有更多处理器内核，减少幅度应更加显著。

- 11. 关闭应用程序，并返回到 Visual Studio。

前面的练习表明，通过对 LINQ 查询进行小改动，你可以获得性能提升。但是，请记住，只有当查询执行的计算需要大量 CPU 时间时，才会看到这样的结果。我通过旋转处理器稍微作弊了一下。如果没有这种开销，查询的并行版本实际上比串行版本更慢。在下一个练习中，你将看到一个在内存中连接两个数组的 LINQ 查询。这一次，练习使用更现实的数据量，因此无需人为减慢查询速度。

## 并行化连接两个集合的 LINQ 查询

- 1. 在代码和文本编辑器窗口中，找到 CustomersInMemory 类。

此类包含一个名为 Customers 的公共字符串数组。Customers 数组中的每个字符串都保存单个客户的数据，字段之间用逗号分隔；这种格式典型地代表应用程序可能从使用逗号分隔字段的文本文件中读取的数据。第一个字段包含客户 ID，第二个字段是客户所代表的公司名称，其余字段保存地址、城市、国家和邮政编码。

- 2. 找到 OrdersInMemory 类。

此类与 CustomersInMemory 类类似，但包含一个名为 Orders 的字符串数组。每个字符串中的第一个字段是订单号，第二个字段是客户 ID，第三个字段是下订单的日期。

- 3. 找到 OrderInfo 类。此类包含四个字段，用于保存订单的客户 ID、公司名称、订单 ID 和订单日期。你将使用 LINQ 查询从 Customers 和 Orders 数组中的数据填充 OrderInfo 对象的集合。

- 4. 在 Program 类中找到 Test2 方法。在此方法中，你将创建一个 LINQ 查询，该查询通过客户 ID 连接 Customers 和 Orders 数组。该查询将结果的每一行存储在 OrderInfo 对象中。

- 5. 在此方法的 try 块中，在第一个 TODO 注释之后添加此处以粗体显示的代码。

```csharp
// TO DO: Create a LINQ query that retrieves customers and orders from arrays
// Store each row returned in an OrderInfo object
var orderInfoQuery = from c in CustomersInMemory.Customers
                     join o in OrdersInMemory.Orders
                     on c.Split(',')[0] equals o.Split(',')[1]
                     select new OrderInfo
                     {
                         CustomerID = c.Split(',')[0],
                         CompanyName = c.Split(',')[1],
                         OrderID = Convert.ToInt32(o.Split(',')[0]),
                         OrderDate = Convert.ToDateTime(o.Split(',')[2], new CultureInfo("en-US"))
                     };
```

此语句定义 LINQ 查询。请注意，它使用 String 类的 Split 方法将每个字符串拆分为字符串数组。字符串按逗号字符拆分。（逗号会被删除。）一个复杂之处是，数组中的日期采用美国英语格式保存，因此将它们转换为 OrderInfo 对象中的 DateTime 对象的代码指定了美国英语格式化程序。如果你使用区域设置的默认格式化程序，日期可能无法正确解析。

- 6. 在 Test2 方法中，在第二个 TODO 语句之后添加此处以粗体显示的以下代码：

```csharp
// TODO: Run the LINQ query, and save the results in a List<OrderInfo> object
List<OrderInfo> orderInfo = new List<OrderInfo>(orderInfoQuery);
```

此语句运行查询并填充 orderInfo 集合。

- 7. 在第三个 TODO 语句之后添加此处以粗体显示的语句：

```csharp
// TODO: Display the results
Console.WriteLine("There are {0} orders", orderInfo.Count);
```

- 8. 在“调试”菜单上，单击“启动但不调试”。

验证 Test 2 检索了 830 个订单，并记录测试的持续时间。多次运行应用程序以获取平均持续时间，然后返回到 Visual Studio。

- 9. 在 Test2 方法中，修改 LINQ 查询，并将 AsParallel 扩展方法添加到 Customers 和 Orders 数组，如此处以粗体显示：

```csharp
var orderInfoQuery = from c in CustomersInMemory.Customers.AsParallel()
                     join o in OrdersInMemory.Orders.AsParallel()
                     on c.Split(',')[0] equals o.Split(',')[1]
                     select new OrderInfo
                     {
                         CustomerID = c.Split(',')[0],
                         CompanyName = c.Split(',')[1],
                         OrderID = Convert.ToInt32(o.Split(',')[0]),
                         OrderDate = Convert.ToDateTime(o.Split(',')[2], new CultureInfo("en-US"))
                     };
```

> 注意 以这种方式连接两个数据源时，它们都必须是 IEnumerable 对象或 ParallelQuery 对象。这意味着，如果为一个源指定了 AsParallel 方法，则也应为另一个源指定 AsParallel。如果未这样做，运行时不会并行化查询，你也不会获得任何好处。

- 10. 再次多次运行应用程序。请注意，Test 2 所用的时间应显著少于之前。PLINQ 可以利用多个线程来优化连接操作，通过并行获取连接每个部分的数据。

- 11. 关闭应用程序，并返回到 Visual Studio。

这两个简单的练习向你展示了 AsParallel 扩展方法和 PLINQ 的强大功能。但是，PLINQ 是一项不断发展的技术，其内部实现随着时间的推移很可能会发生变化。此外，查询中的数据量和执行的处理量也会影响使用 PLINQ 的效果。因此，你不应将这些练习视为定义你应始终遵循的固定规则。





follow. Rather, they illustrate the point that you should carefully measure and assess the likely performance or other benefits of using PLINQ with your own data in your own environment.

## 为 PLINQ 查询指定选项

The ParallelEnumerable object returned by the AsParallel method exposes a number of methods you can use to influence the way in which a query is parallelized. For example, you can specify the number of tasks that you feel is optimal and override any decisions made by the runtime by using the WithDegreeOfParallelism method, like this:

```
var orderInfoQuery =
    from c in CustomersInMemory.Customers.AsParallel().WithDegreeOfParallelism(4)
    join o in OrdersInMemory.Orders.AsParallel()
    on ...
```

The value you specify applies across the entire query. Consequently, you should specify WithDegreeOfParallelism only once in a query. In the example just shown, the degree of parallelism applies to the Customers and the Orders objects.

On occasion, there might be instances when the runtime decides, by using its own heuristics, that parallelizing a query might be of little benefit. If you are certain this is not the case, you can use the WithExecutionMode method of the ParallelQuery class and force the runtime to parallelize the query. The following code shows an example:

```
var orderInfoQuery =
    from c in CustomersInMemory.Customers.AsParallel().WithExecutionMode(ParallelExecutionMode.ForceParallelism)
    join o in OrdersInMemory.Orders.AsParallel()
    on ...
```

Again, you can use WithExecutionMode only once in a query.

When you parallelize queries, you might affect the sequence in which data is returned. If ordering is important, you can specify the AsOrdered extension method of the ParallelQuery class. For example, if you want to return only the first few results from a query, it might be important to preserve the order to ensure that the query returns consistent results each time it runs, as shown in the following example, which uses the Take method to return the first 10 matching items from a data set:

```
var over100 = from n in numbers.AsParallel().AsOrdered().Take(10)
           where ...
           select n;
```

This will likely slow down the query, and you need to consider the tradeoffs between performance and ordering when implementing queries such as this.

## 取消 PLINQ 查询

Unlike ordinary LINQ queries, a PLINQ query can be canceled. To do this, you specify a CancellationToken object from a CancellationTokenSource and use the WithCancellation extension method of the ParallelQuery.

```
CancellationToken tok = ...;
...
var orderInfoQuery =
    from c in CustomersInMemory.Customers.AsParallel().WithCancellation(tok)
    join o in OrdersInMemory.Orders.AsParallel()
    on ...
```

You should use WithCancellation only once in a query. Cancellation applies to all sources in the query. If the CancellationTokenSource object used to generate the CancellationToken is canceled, the query stops with an OperationCanceledException exception.

## 同步并发命令式数据访问

The TPL supplies a powerful framework that enables you to design and build applications that can take advantage of multiple CPU cores to perform tasks in parallel. However, as I alluded to in the introduction to this chapter, you need to be careful when building solutions that perform concurrent operations, especially if those operations share access to the same data.

The issue is that you have little control over how parallel operations are scheduled, or even the degree of parallelism that the operating system might provide to an application constructed by using the TPL. These decisions are left as run-time considerations and depend on the workload and hardware capabilities of the computer running your application. This level of abstraction was a deliberate design decision on the part of the development team within Microsoft, and it removes the need for you to understand the low-level threading and scheduling details when you build applications that require concurrent tasks. But this abstraction comes at a cost. Although it all appears to work magically, you must make some effort to understand how your code runs; otherwise, you can end up with applications that exhibit unpredictable (and erroneous) behavior, as shown in the following example:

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
}

static void SerialTest()
{
    int[] data = new int[NUMELEMENTS];
    int j = 0;
    for (int i = 0; i < NUMELEMENTS; i++)
    {
        j = i;
        doAdditionalProcessing();
        data[i] = j;
        doMoreAdditionalProcessing();
    }

    for (int i = 0; i < NUMELEMENTS; i++)
    {
        Console.WriteLine("Element {0} has value {1}", i, data[i]);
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
```

The SerialTest method populates an integer array with a set of values (in a rather long-winded way), and then iterates through this list, printing the index of each item in the array together with the value of the corresponding item. The doAdditionalProcessing and doMoreAdditionalProcessing methods simply simulate performing long-running operations as part of the processing method that might cause the runtime to yield control of the processor. The output of the processing method is shown here:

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

Now consider the ParallelTest method shown next. This method is the same as the SerialTest method except that it uses the Parallel.For construct to populate the data array by running concurrent tasks. The code in the lambda expression run by each task is identical to that in the initial for loop in the SerialTest method.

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
data[i] = j;
doMoreAdditionalProcessing();
}));
for (int i = 0; i < NUMELEMENTS; i++)
{
Console.WriteLine("Element {0} has value {1}", i, data[i]);
}
}
```

The intention is for the ParallelTest method to perform the same operation as the SerialTest method, except that it uses concurrent tasks and (hopefully) runs a little faster as a result. The problem is that it might not always work as expected. Some sample output generated by the ParallelTest method is shown here:

```
Element 0 has value 1
Element 1 has value 1
Element 2 has value 4
Element 3 has value 8
Element 4 has value 4
Element 5 has value 1
Element 6 has value 4
Element 7 has value 8
Element 8 has value 8
Element 9 has value 9
```

The values assigned to each item in the data array are not always the same as the values generated by using the SerialTest method. Additionally, further runs of the ParallelTest method can produce different sets of results.

If you examine the logic in the Parallel.For construct, you should see where the problem lies. The lambda expression contains the following statements:

```
j = i;
doAdditionalProcessing();
data[i] = j;
doMoreAdditionalProcessing();
```

The code looks innocuous enough. It copies the current value of the variable i (the index variable identifying which iteration of the loop is running) into the variable j, and later on it stores the value of j in the element of the data array indexed by i. If i contains 5, then j is assigned the value 5, and later on the value of j is stored in data[5]. The problem is that between assigning the value to j and then reading it back, the code does more work; it calls the doAdditionalProcessing method. If this method takes a long time to execute, the runtime might suspend the thread and schedule another task. A concurrent task running another iteration of the Parallel.For construct might run and assign a new value to j. Consequently, when the original task resumes, the value of j it assigns to data[5] is not the value it stored, and the result is data corruption. More troublesome is that sometimes this code might run as expected and produce the correct results, and at other times it does not; it all depends on how busy the computer is and when the various tasks are scheduled. Consequently, these types of bugs can lie dormant during testing and then suddenly manifest themselves in a production environment.

The variable j is shared by all the concurrent tasks. If a task stores a value in j and later reads it back, it has to ensure that no other task has modified j in the meantime. This requires synchronizing access to the variable across all concurrent tasks that can access it. One way in which you can achieve synchronized access is to lock data.

## 锁定数据

The C# language provides locking semantics through the lock keyword, which you can use to guarantee exclusive access to resources. You use the lock keyword like this:

```
object myLockObject = new object();
...
lock (myLockObject)
{
    // Code that requires exclusive access to a shared resource
    ...
}
```

The lock statement attempts to obtain a mutual-exclusion lock over the specified object (you can actually use any reference type, not just object), and it blocks if this same object is currently locked by another thread. When the thread obtains the lock, the code in the block following the lock statement runs. At the end of this block, the lock is released. If another thread is blocked waiting for the lock, it can then grab the lock and continue its processing.

If an object is locked, what should a thread do while waiting for the lock to be released? There are at least two answers. The thread can be put to sleep until the lock becomes available. This requires the runtime to perform a significant amount of work, including saving



线程的状态，并在锁可用时将线程排队以便稍后执行。如果锁仅持有很短时间，则挂起、重新调度和恢复线程的开销可能会超过锁变为可用所需的时间，进而影响应用程序的性能。另一种策略是让线程旋转处理器（类似于本章前面看到的 Thread.SpinWait 方法），直到锁被释放，此时它可以快速获取锁并继续。这种机制避免了挂起和恢复线程的开销；但是，如果等待时间较长，此操作会占用处理器并消耗资源，而不执行任何有用工作，这也会影响应用程序的性能。

在内部，lock 语句使用 System.Threading.Monitor 类来锁定指定对象。Monitor 遵循智能算法，以最大限度地减少与锁定对象和等待锁释放相关的潜在开销。当线程请求锁时，如果同一对象当前已被另一个线程锁定，则等待线程会旋转处理器少量迭代。如果在此期间未获取锁，则线程将进入睡眠并被挂起。当锁释放时，线程将恢复。这样，短时间等待非常响应，而较长的等待不会过于剧烈地影响其他线程的性能。

lock 关键字适用于许多简单场景，但存在你可能有更复杂要求的情况。TPL 包含一些可用于解决这些情况的其他同步原语。以下部分总结了其中一些原语。这些原语的设计不仅可与 TPL 一起使用，也可与任何多线程代码一起使用。它们都位于 System.Threading 命名空间中。

> **注意** .NET Framework 自初始版本起就包含一组良好的同步原语。以下部分仅描述作为 TPL 一部分添加的新原语。新原语与先前提供的原语之间存在一些重叠。当存在重叠功能时，应使用 TPL 中的原语，因为它们已针对多 CPU 计算机进行了设计和优化。有关构建多线程应用程序所用所有可能同步机制的理论的详细讨论超出了本书的范围。有关多线程和同步一般理论的更多信息，请参阅随 Visual Studio 2010 提供的文档中的 .NET Framework 开发人员指南中的主题“同步多线程的数据”。

> **重要** 不应将锁定和同步原语用作良好设计或正确编程实践的替代品。.NET Framework 提供了许多其他机制，可用于在最大限度地提高并行性的同时减少与锁定数据相关的潜在开销。例如，如果多个任务必须更新集合中的常用信息，可以使用线程本地存储 (TLS) 来保存运行每个任务的线程使用的数据。要在 TLS 中创建变量，请将变量声明为静态类成员，然后用 ThreadStatic 特性为其加前缀，如下所示：

```
[ThreadStatic]
static Hashtable privateDataForThread;
```

虽然 Hashtable 变量声明为 static，但它并不由定义它的类的所有实例共享。相反，静态变量的副本保存在 TLS 中。如果两个并发任务访问此变量，它们各自在 TLS 中获得自己的副本。任务完成后，可以返回其静态数据的副本，并可将这些结果聚合在一起。有关 TLS 的详细讨论超出了本书的范围，但有关更多信息，请参阅随 Visual Studio 2010 提供的文档。

## 任务并行库中的同步原语

大多数同步原语采用锁定机制的形式，在线程持有锁时限制对资源的访问。TPL 支持多种锁定技术，可用于实现不同风格的并发访问，从简单的独占锁（单个线程独占访问资源）到信号量（多个线程可以同时访问资源，但以受控方式）再到读取器/写入器锁（允许不同线程共享对资源的只读访问，同时保证需要修改资源的线程独占访问）。

## ManualResetEventSlim 类

ManualResetEventSlim 类提供了一种功能，使一个或多个线程可以等待事件。ManualResetEventSlim 对象可以处于两种状态之一：已信号 (true) 和未信号 (false)。线程创建 ManualResetEventSlim 对象并指定其初始状态。其他线程可以通过调用 Wait 方法等待 ManualResetEventSlim 对象变为已信号状态。如果 ManualResetEventSlim 对象处于未信号状态，Wait 方法将阻塞线程。另一个线程可以通过调用 Set 方法将 ManualResetEventSlim 对象的状态更改为已信号。此操作将释放所有正在等待 ManualResetEventSlim 对象的线程，这些线程随后可以恢复运行。Reset 方法将 ManualResetEventSlim 对象的状态更改回未信号。

当线程等待事件时，它会旋转。但是，如果等待超过一定数量的旋转周期，则线程将被挂起并让出处理器，方式与前面描述的 Monitor 类类似。可以在 ManualResetEventSlim 对象的构造函数中指定在挂起线程之前发生的旋转周期数，并可以通过查询 SpinCount 属性来确定在线程被挂起之前将执行多少个旋转周期。可以通过检查布尔型 IsSet 属性来确定 ManualResetEventSlim 对象的状态。

以下示例创建两个访问整数变量 i 的任务。第一个任务使用 do/while 循环重复显示 i 的值并对其递增，直到 i 的值达到 10。第二个任务等待第一个任务完成对 i 的更新；然后它读取 i 的值并显示它。这些任务使用 ManualResetEventSlim 对象来协调其活动。ManualResetEventSlim 对象初始化为未信号状态 (false)，并指定等待此对象的线程可以旋转 100 次，然后才被挂起。第一个任务在循环结束时向 ManualResetEventSlim 对象发送信号。第二个任务等待 ManualResetEventSlim 对象变为已信号状态。这样，第二个任务仅在 i 达到 10 时才读取 i。

```
ManualResetEventSlim resetEvent = new ManualResetEventSlim(false, 100);
int i = 0;

Task t1 = Task.Factory.StartNew(() =>
{
    do
    {
        Console.WriteLine("Task t1. i is {0}", i);
        i++;
    } while (i < 10);
    resetEvent.Set();
});

Task t2 = Task.Factory.StartNew(() =>
{
    resetEvent.Wait();
    Console.WriteLine("Task t2. i is {0}", i);
});

Task.WaitAll(t1, t2);
```

此代码的输出如下：

```
Task t1. i is 0
Task t1. i is 1
Task t1. i is 2
Task t1. i is 3
Task t1. i is 4
Task t1. i is 5
Task t1. i is 6
Task t1. i is 7
Task t1. i is 8
Task t1. i is 9
Task t2. i is 10
```

## SemaphoreSlim 类

可以使用 `SemaphoreSlim` 类来控制对资源池的访问。`SemaphoreSlim` 对象具有一个初始值（非负整数）和一个可选的最大值。通常，`SemaphoreSlim` 对象的初始值是池中的资源数。访问池中资源的线程首先调用 `Wait` 方法。该方法尝试递减 `SemaphoreSlim` 对象的值，如果结果非零，则允许线程继续并可以从池中获取一个资源。完成后，线程应在 `SemaphoreSlim` 对象上调用 `Release` 方法。此操作递增 `Semaphore` 的值。

如果线程调用 `Wait` 方法，并且递减 `SemaphoreSlim` 对象的值会导致负值，则线程将等待，直到另一个线程调用 `Release`。线程最初会旋转，但如果等待时间过长，则线程将被挂起。

`SemaphoreSlim` 类还提供 `CurrentCount` 属性，可用于确定 `Wait` 操作是否可能立即成功或会导致阻塞。以下示例展示了如何创建 `SemaphoreSlim` 对象以保护三个共享资源的池。并发任务可以在从池中获取资源之前调用 `Wait` 方法，并在完成时调用 `Release` 方法。这样，任何时候最多只有三个任务可以使用资源——第四个任务将被阻塞，直到前三个任务中的一个调用 `Release`。

```csharp
// SemaphoreSlim object shared by threads
SemaphoreSlim semaphore = new SemaphoreSlim(3);
...
Task t1 = Task.Factory.StartNew(() =>
{
    semaphore.Wait();
    // Access a resource from the pool
    semaphore.Release();
});

Task t2 = Task.Factory.StartNew(() =>
{
    semaphore.Wait();
    // Access a resource from the pool
    semaphore.Release();
});

Task t3 = Task.Factory.StartNew(() =>
{
    semaphore.Wait();
    // Access a resource from the pool
    semaphore.Release();
});
```



```
Task t4 = Task.Factory.StartNew(() =>
{
    // This task will be blocked until one of the previous three calls Release
    semaphore.Wait();
    // Access a resource from the pool
    semaphore.Release();
});
Task.WaitAll(t1, t2, t3, t4);
```

## CountdownEvent 类

可以将 CountdownEvent 类视为信号量逆操作与手动重置事件的结合体。当线程创建 CountdownEvent 对象时，它会指定一个初始值（非负整数）。一个或多个线程可以调用 CountdownEvent 对象的 Wait 方法，如果其值非零，则线程会被阻塞。（线程最初会自旋，然后被挂起。）Wait 方法不会递减 CountdownEvent 对象的值；相反，其他线程可以调用 Signal 方法来降低该值。当 CountdownEvent 对象的值达到零时，所有被阻塞的线程都会收到信号并可以恢复运行。

线程可以使用 Reset 方法将 CountdownEvent 对象的值重置回构造函数中指定的值，并且线程可以通过调用 AddCount 方法来增加该值。可以通过检查 CurrentCount 属性来查询 CountdownEvent 对象的值，并确定调用 Wait 是否可能会阻塞。以下代码创建了一个 CountdownEvent 对象，该对象必须被发出信号五次，阻塞等待的线程才能继续。countDownWaitTask 在此对象上等待，而任务 countDownSignalTask 会向其发出五次信号。

```
CountdownEvent countDown = new CountdownEvent(5);
```

```
Task countDownWaitTask = Task.Factory.StartNew(() =>
{
    countDown.Wait();
    Console.WriteLine("CountdownEvent has been signaled 5 times");
});
```

```
Task countDownSignalTask = Task.Factory.StartNew(() =>
{
    for (int i = 0; i < 5; i++)
    {
        Console.WriteLine("Signaling CountdownEvent");
        countDown.Signal();
    }
});
```

```
Task.WaitAll(countDownWaitTask, countDownSignalTask);
```

此代码的输出如下：

```
Signaling CountdownEvent
Signaling CountdownEvent
Signaling CountdownEvent
Signaling CountdownEvent
Signaling CountdownEvent
CountdownEvent has been signaled 5 times
```

## ReaderWriterLockSlim 类

ReaderWriterLockSlim 类是一个高级同步原语，支持单个写入器和多个读取器。其理念是：修改（写入）资源需要独占访问，但读取资源不需要；多个读取器可以同时访问同一资源。

想要读取资源的线程会调用 ReaderWriterLockSlim 对象的 EnterReadLock 方法。此操作会在对象上获取一个读取锁。当线程使用完资源后，它会调用 ExitReadLock 方法，该方法释放读取锁。多个线程可以同时读取同一资源，并且每个线程都会获取自己的读取锁。

如果线程想要修改资源，它会调用同一 ReaderWriterLockSlim 对象的 EnterWriteLock 方法来获取写入锁。如果当前有一个或多个线程持有该对象的读取锁，则 EnterWriteLock 方法会阻塞，直到它们全部释放。然后线程可以修改资源并调用 ExitWriteLock 方法来释放写入锁。ReaderWriterLockSlim 对象只有一个写入锁。如果另一个线程尝试获取写入锁，它会被阻塞，直到第一个线程释放写入锁。

为确保写入线程不会无限期被阻塞，一旦线程请求写入锁，所有后续对 EnterReadLock 的调用都会被阻塞，直到写入锁被获取并释放。

阻塞机制与本节中描述的其他原语使用的机制类似；它会让处理器自旋若干周期，如果线程仍然被阻塞，则将其挂起。

以下代码创建了一个 ReaderWriterLockSlim 对象来保护共享资源，然后创建三个任务。其中两个任务在对象上获取读取锁，第三个任务获取写入锁。两个任务 readerTask1 和 readerTask2 可以同时访问共享资源，但任务 writerTask 只有在 readerTask1 和 readerTask2 都释放了它们的读取锁后才能访问该资源。

```
ReaderWriterLockSlim readerWriterLock = new ReaderWriterLockSlim();

Task readerTask1 = Task.Factory.StartNew(() =>
{
    readerWriterLock.EnterReadLock();
    // Read shared resource
    readerWriterLock.ExitReadLock();
});

Task readerTask2 = Task.Factory.StartNew(() =>
{
    readerWriterLock.EnterReadLock();
    // Read shared resource
    readerWriterLock.ExitReadLock();
});

Task writerTask = Task.Factory.StartNew(() =>
{
    readerWriterLock.EnterWriteLock();
    // Write to shared resource
    readerWriterLock.ExitWriteLock();
});

Task.WaitAll(readerTask1, readerTask2, writerTask);
```

## Barrier 类

Barrier 类允许你在应用程序的特定点暂时停止一组线程的执行，并且只有在所有线程都到达该点后才能继续。它对于需要同步执行一系列并发操作的线程很有用。

当线程创建 Barrier 对象时，它会指定将被同步的线程集合中的线程数量。可以将此值视为 Barrier 类内部维护的线程计数器。此值可以通过调用 AddParticipant 或 RemoveParticipant 方法在以后进行修改。当线程到达同步点时，它会调用 Barrier 对象的 SignalAndWait 方法，该方法递减 Barrier 对象内部的线程计数器。如果此计数器大于零，则线程会被阻塞。只有当计数器达到零时，等待 Barrier 对象的所有线程才会被释放，并且只有在那时它们才能继续运行。

Barrier 类提供了 ParticipantCount 属性，该属性指定它同步的线程数量，以及 ParticipantsRemaining 属性，该属性指示在屏障释放且被阻塞的线程可以继续运行之前，需要有多少个线程调用 SignalAndWait。

你还可以在 Barrier 构造函数中指定一个委托。此委托可以引用一个方法，该方法在所有线程都到达屏障时运行。Barrier 对象作为参数传递给此方法。在该方法完成之前，屏障不会释放，线程也不会被释放。

以下示例创建了一个同步三个线程的 Barrier 对象，并提供了一个在 Barrier 被发出信号时运行的 lambda 表达式。任务 t1、t2 和 t3 都会在此屏障上调用 SignalAndWait。只有当这三个任务都已向屏障发出信号且 Barrier 对象指定的委托已完成时，任务才能继续。

```
Barrier barrier = new Barrier(3, (x) =>
{
    Console.WriteLine("All tasks have reached the barrier");
});
```

```
Task t1 = Task.Factory.StartNew(() =>
{
    Console.WriteLine("Task t1 starting");
    barrier.SignalAndWait();
    Console.WriteLine("Task t1 continuing after the barrier");
});
```

```
Task t2 = Task.Factory.StartNew(() =>
{
    Console.WriteLine("Task t2 starting");
    barrier.SignalAndWait();
    Console.WriteLine("Task t2 continuing after the barrier");
});
```

```
Task t3 = Task.Factory.StartNew(() =>
{
    Console.WriteLine("Task t3 starting");
    barrier.SignalAndWait();
    Console.WriteLine("Task t3 continuing after the barrier");
});
```

```
Task.WaitAll(t1, t2, t3);
```

此代码的输出如下（任务启动以及在屏障释放后恢复的顺序可能会有所不同）：

```
Task t1 starting
Task t2 starting
Task t3 starting
All tasks have reached the barrier
Task t3 continuing after the barrier
Task t1 continuing after the barrier
Task t2 continuing after the barrier
```

## 取消和同步原语

ManualResetEventSlim、SemaphoreSlim、CountdownEvent 和 Barrier 类都支持取消，遵循第 27 章中描述的取消模型。这些类中的每个类的等待操作都可以接受一个可选的 CancellationToken 参数，该参数从 CancellationTokenSource 对象获取。如果你调用 CancellationTokenSource 对象的 Cancel 方法，则每个引用从此源生成的 CancellationToken 的等待操作都会因 OperationCanceledException 异常而中止。

> 注意 如果等待操作由任务执行，OperationCanceledException 会被包装在 AggregateException 中，如第 27 章中所述。

以下代码展示了如何调用 SemaphoreSlim 对象的 Wait 方法并指定取消令牌。如果等待操作被取消，则会运行 OperationCanceledException catch 处理程序。

```csharp
CancellationTokenSource cancellationTokenSource = new CancellationTokenSource();
CancellationToken cancellationToken = cancellationTokenSource.Token;

// Semaphore that protects a pool of 3 resources
SemaphoreSlim semaphoreSlim = new SemaphoreSlim(3);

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

许多多线程应用程序的常见需求是在集合中存储和检索数据。.NET Framework 提供的标准集合类默认不是线程安全的，尽管你可以使用上一节中描述的同步原语来包装向集合中添加、查询和删除元素的代码。但是，此过程可能容易出错且可扩展性不高，因此 .NET Framework 4.0 类库在 System.Collections.Concurrent 命名空间中包含了一小组专门为 TPL 设计的线程安全集合类和接口。下表简要总结了这些类型。





| Class | Description |
| :--- | :--- |
| `ConcurrentBag<T>` | 这是一个用于保存无序项集合的通用类。它包括用于插入（`Add`）、移除（`TryTake`）和检查（`TryPeek`）集合中项的方法。这些方法是线程安全的。该集合也是可枚举的，因此你可以使用 `foreach` 语句遍历其内容。 |
| `ConcurrentDictionary<TKey, TValue>` | 此类实现了第 18 章“泛型介绍”中描述的泛型 `Dictionary<TKey, TValue>` 集合类的线程安全版本。它提供了 `TryAdd`、`ContainsKey`、`TryGetValue`、`TryRemove` 和 `TryUpdate` 方法，你可以使用这些方法在字典中添加、查询、移除和修改项。 |
| `ConcurrentQueue<T>` | 此类提供了第 18 章中描述的泛型 `Queue<T>` 类的线程安全版本。它包括 `Enqueue`、`TryDequeue` 和 `TryPeek` 方法，你可以使用这些方法在队列中添加、移除和查询项。 |
| `ConcurrentStack<T>` | 这是第 18 章中也描述过的泛型 `Stack<T>` 类的线程安全实现。它提供了 `Push`、`TryPop` 和 `TryPeek` 等方法，你可以使用这些方法在堆栈中推入、弹出和查询项。 |
| `IProducerConsumerCollection<T>` | 此接口定义用于实现表现出生产者/消费者行为的类的方法。生产者向集合添加项，消费者从同一集合读取（并可能移除）项。它常用于定义与本表中接下来描述的 `BlockingCollection<T>` 类协同工作的类型。<br><br>`IProducerConsumerCollection` 接口定义用于向集合添加（`TryAdd`）项、从集合移除（`TryTake`）项以及获取枚举器（`GetEnumerator`）的方法，以使应用程序能够遍历集合。（该接口还定义其他方法和属性。）你可以实现此接口并创建自己的自定义并发集合类。`ConcurrentBag<T>`、`ConcurrentQueue<T>` 和 `ConcurrentStack<T>` 类都实现了此接口。 |
| `BlockingCollection<T>` | 此类适用于构建基于生产者和消费者访问同一集合的应用程序。类型参数引用实现 `IProducerConsumerCollection<T>` 接口并为其添加阻塞功能的类型。<br><br>它通过充当线程安全适配器来实现这一功能；它提供 `Add` 和 `Take` 等方法，这些方法使用前面描述的创建和使用同步原语的代码，对底层集合中的 `TryAdd` 和 `TryTake` 方法进行调用封装。`BlockingCollection<T>` 类还可以限制底层集合中保存的项数。 |

The following code shows how to use a BlockingCollection<T> object to wrap an instance of a user-defined type called MyCollection<T> that implements the IProducerConsumerCollection interface. It limits the number of items in the underlying collection to 1000.

```
class MyCollection<T> : IProducerConsumerCollection<T>
{
    // Implementation details not shown
}
...
// Create an instance of MyCollection<T>,
// and wrap it in a BlockingCollection<T> object
MyCollection<int> intCollection = new MyCollection<int>();
BlockingCollection<int> collection = new BlockingCollection<int>(myCollection, 1000);
```

> **注意** 你也可以在不指定集合类的情况下实例化 BlockingCollection<T> 对象。在这种情况下，BlockingCollection<T> 对象会在内部创建一个 ConcurrentQueue<T> 对象。

Adding thread-safety to the methods in a collection class imposes additional runtime overhead, so these classes are not as fast as the regular collection classes. You need to bear this fact in mind when deciding whether to parallelize a set of operations that require access to a shared collection.

## Using a Concurrent Collection and a Lock to Implement Thread-Safe Data Access

In the following set of exercises, you will implement an application that calculates PI by using a geometric approximation. Initially, you will perform the calculation in a single-threaded manner; then you will change the code to perform the calculation by using parallel tasks. In the process, you will uncover some data synchronization issues you need to address and that you will solve by using a concurrent collection class and a lock to ensure that the tasks coordinate their activities correctly.

The algorithm you will implement calculates PI based on some simple mathematics and statistical sampling. If you draw a circle of radius r and draw a square with sides that touch the circle, the sides of the square are 2 * r in length as shown in the following image:

![](img/463ad6792591f4a313df4fe3bda5f9d3_701_0.png)

The area of the square, S, is calculated as follows:

(2 * r) * (2 * r)

or

4 * r * r

The area of the circle, C, is calculated as follows:

PI * r * r

Using these areas, you can calculate PI as follows:

4 * C / S

The trick is to determine the value of the ratio C / S. This is where the statistical sampling comes in.

To do this, generate a set of random points that lie within the square and count how many of these points also fall within the circle. If you have generated a sufficiently large and random sample, the ratio of points that lie within the circle to the points that lie within the square (and also in the circle) approximates the ratio of the areas of the two shapes, C / S. All you have to do is count them.

How do you determine whether a point lies within the circle? To help visualize the solution, draw the square on a piece of graph paper with the center of the square at origin point (0, 0). You can then generate pairs of values, or coordinates, that lie within the range (-r, -r) to (+r, +r). You can determine whether any set of coordinates (x, y) lie within the circle by applying Pythagoras' theorem to determine the distance d of these coordinates from the origin.

You can calculate d as the square root of ((x * x) + (y * y)). If d is less than or equal to r, the radius of the circle, then the coordinates (x, y) specify a point within the circle, as shown in the following diagram:

![](img/463ad6792591f4a313df4fe3bda5f9d3_702_0.png)

You can simplify matters further by generating only coordinates that lie in the upper right quadrant of the graph so that you only have to generate pairs of random numbers between 0 and r. This is the approach you will take in the exercises.

> **Note** The exercises in this chapter are intended to run on a computer with a multicore processor. If you have only a single-core CPU, you will not observe the same effects. Also, you should not start any additional programs or services between exercises because these might affect the results you see.

## Calculate Pi by using a single thread

- 1. Start Microsoft Visual Studio 2010 if it is not already running.
- 2. Open the CalculatePI solution, located in the \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 28\\CalculatePI folder in your Documents folder.
- 3. In Solution Explorer, double-click Program.cs to display the file in the Code and Text Editor window.

This is a console application. The skeleton structure of the application has already been created for you.

- 4. Scroll to the bottom of the file, and examine the Main method. It looks like this:

```
static void Main(string[] args)
{
    double pi = SerialPI();
    Console.WriteLine("Geometric approximation of PI calculated serially: {0}", pi);

    Console.WriteLine();

    pi = ParallelPI();
    Console.WriteLine("Geometric approximation of PI calculated in parallel: {0}", pi);
}
```

This code calls the SerialPI method, which will calculate PI by using the geometric algorithm described before this exercise. The value is returned as a double and displayed. The code then calls the ParallelPI method, which will perform the same calculation but by using concurrent tasks. The result displayed should be exactly the same as that returned by the SerialPI method.

- 5. Examine the SerialPI method.

```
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
        Console.WriteLine("Points in pointsList: {0}. Points within circle: {1}", pointsList.Count, numPointsInCircle);
    }
}
```

This method will generate a large set of coordinates and calculates the distances of each set of coordinates from the origin. The size of the set is specified by the constant NUMPOINTS at the top of the Program class. The bigger this value is, the greater the set of coordinates and the more accurate is the value of PI calculated by this method. If you have sufficient memory, you can increase the value of NUMPOINTS. Similarly, if you find that the application throws OutOfMemoryException exceptions when you run it, you can reduce this value.





你将每个点到原点的距离存储在 `pointsList<List<double>>` 集合中。坐标数据是通过使用 `random` 变量生成的。这是一个 `Random` 对象，使用常量作为种子，以便每次运行程序时生成同一组随机数。（这有助于你确定程序运行正确。）如果你想使用不同的值来为随机数生成器播种，可以更改 `Program` 类顶部的 `SEED` 常量。

你使用 `numPointsInCircle` 变量来统计 `pointsList` 集合中位于圆范围内的点的数量。圆的半径由 `Program` 类顶部的 `RADIUS` 常量指定。

为了帮助你比较此方法与 `ParallelPI` 方法之间的性能，代码创建了一个名为 `timer` 的 `Stopwatch` 变量并启动它。`finally` 块确定计算耗时并显示结果。出于稍后将要描述的原因，finally 块还显示 `pointsList` 集合中的项目数以及它找到的位于圆内的点的数量。

你将在接下来的几个步骤中将实际执行计算的代码添加到 `try` 块中。

- 6. 在 `try` 块中，删除注释并移除 `return` 语句。（此语句仅提供用于确保代码能够编译。）将接下来以粗体显示的 `for` 块和语句添加到 `try` 块中：

```csharp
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

此代码块生成一对位于 0 到 `RADIUS` 范围内的坐标值，并将它们存储在 `xCoord` 和 `yCoord` 变量中。然后，代码使用勾股定理计算这些坐标到原点的距离，并将结果添加到 `pointsList` 集合中。

> **注意** 虽然此代码块执行的计算工作量不大，但在实际科学应用中，你可能会包含更复杂的计算，这些计算会让处理器忙碌更长时间。为了模拟这种情况，此代码块会调用另一个方法 `doAdditionalProcessing`。此方法所做的全部工作就是占用若干个 CPU 周期，如以下代码示例所示。我选择采用这种方法，以更好地演示多任务的数据同步要求，而不是让你编写一个执行高度复杂计算（例如快速傅里叶变换）的应用程序来占用 CPU：

```csharp
private static void doAdditionalProcessing()
{
    Thread.SpinWait(SPINWAITS);
}
```

SPINWAITS 是 Program 类顶部定义的另一个常量。

- 7. 在 SerialPi 方法中，在 try 块中，将接下来以粗体显示的 foreach 语句添加到 for 块之后：

```csharp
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

此代码遍历 pointsList 集合并依次检查每个值。如果该值小于或等于圆的半径，则递增 numPointsInCircle 变量。循环结束时，numPointsInCircle 应包含发现位于圆范围内的坐标的总数。

- 8. 将接下来以粗体显示的语句添加到 try 块中，位于 foreach 块之后：

```csharp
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

这些语句基于位于圆内的点数与总点数的比率计算圆周率，使用前面描述的公式。该值作为方法的结果返回。

- 9. 在“调试”菜单上，单击“启动但不调试”。

程序运行并显示其圆周率的近似值，如以下图像所示。（在我的计算机上用时刚过 46 秒，因此请做好稍等片刻的准备。）计算结果所需的时间也会显示。（你可以忽略 ParallelPI 方法的结果，因为你尚未编写此方法的代码。）

![](img/463ad6792591f4a313df4fe3bda5f9d3_706_0.png)

> **注意** 除了计时之外，除非你更改了 NUMPOINTS、RADIUS 或 SEED 常量，否则你的结果应该相同。

- 10. 关闭控制台窗口，然后返回到 Visual Studio。

在 SerialPi 方法中，for 循环中生成点并计算其到原点距离的代码是一个明显可并行化的区域。你将在下一个练习中执行此操作。

## 使用并行任务计算圆周率

- 1. 在“解决方案资源管理器”中，双击 Program.cs 在代码和文本编辑器窗口中显示该文件（如果尚未打开）。

- 2. 找到 ParallelPI 方法。它包含与 SerialPi 方法初始版本完全相同的代码，即在你向 try 块添加计算圆周率的代码之前的版本。

- 3. 在 try 块中，删除注释并移除 return 语句。将接下来以粗体显示的 Parallel.For 语句添加到 try 块中：

```csharp
try
{
    Parallel.For (0, NUMPOINTS, (x) =>
    {
        int xCoord = random.Next(RADIUS);
        int yCoord = random.Next(RADIUS);
        double distanceFromOrigin = Math.Sqrt(xCoord * xCoord + yCoord * yCoord);
        pointsList.Add(distanceFromOrigin);
        doAdditionalProcessing();
    });
}
```

此构造是 SerialPi 方法中 for 循环代码的并行模拟。原始 for 循环的主体被包装在 lambda 表达式中。

- 4. 将接下来以粗体显示的代码添加到 try 块中，位于 Parallel.For 语句之后。此代码与 SerialPi 方法中的相应语句完全相同。

```csharp
try
{
    Parallel.For(...);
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

- 5. 在“调试”菜单上，单击“启动但不调试”。

程序运行。以下图像显示典型输出：

![](img/463ad6792591f4a313df4fe3bda5f9d3_707_0.png)

SerialPi 方法计算的值应与之前完全相同。然而，ParallelPI 方法的结果看起来有些可疑。随机数生成器使用与 SerialPi 方法相同的值作为种子，因此它应该生成相同的随机数序列，得到相同的结果和相同数量的圆内点。另一个值得注意的点是，ParallelPi 方法中的点列表集合似乎包含的点比 SerialPi 方法中的同一集合少。

> **注意** 如果 pointsList 集合实际上包含预期数量的项目，请再次运行应用程序。你应该会发现，在大多数（但不一定是所有）运行中，它包含的项目少于预期数量。

- 6. 关闭控制台窗口，然后返回到 Visual Studio。

那么并行计算哪里出了问题？一个好的起点是检查 pointsList 集合中的项目数量。此集合是一个泛型 List<double> 对象。但是，此类型不是线程安全的。Parallel.For 语句中的代码调用 Add 方法将值追加到集合，但请记住，此代码由作为并发线程运行的任务执行。因此，考虑到正在添加到集合的项目数量，对 Add 的某些调用很可能会相互干扰并导致一些损坏。一个解决方案是使用 System.Collections.Concurrent 命名空间中的集合之一，因为这些集合是线程安全的。此命名空间中的泛型 ConcurrentBag<T> 类可能是此示例中最合适的集合。

## 使用线程安全的集合

- 1. 在“解决方案资源管理器”中，双击 Program.cs 在代码和文本编辑器窗口中显示该文件（如果尚未打开）。

- 2. 找到 ParallelPi 方法。在此方法开头，将实例化 List<double> 集合的语句替换为创建 ConcurrentBag<double> 集合的代码，如这里以粗体显示：

```csharp
static double ParallelPI()
{
    ConcurrentBag<double> pointsList = new ConcurrentBag<double>();
    Random random = ...;
    ...
}
```

- 3. 在“调试”菜单上，单击“启动但不调试”。

程序运行并使用 SerialPi 和 ParallelPi 方法显示其圆周率的近似值。以下图像显示典型输出。





![](img/463ad6792591f4a313df4fe3bda5f9d3_709_0.png)

这一次，ParallelPI 方法中的 pointsList 集合包含正确数量的点，但圆内的点数仍然看起来非常高；它应该与 SerialPI 方法报告的相同。

还应注意，ParallelPI 方法耗时显著增加。这是因为 ConcurrentBag<T> 类中的方法必须锁定和解锁数据以保证线程安全，而此过程会增加调用这些方法的开销。在考虑是否适合并行化某个操作时，需要牢记这一点。

- 4. 关闭控制台窗口，并返回到 Visual Studio。

现在 pointsList 集合中有正确数量的点，但这些点的值现在值得怀疑。Parallel.For 构造中的代码调用 Random 对象的 Next 方法，但与泛型 List<T> 类中的方法一样，此方法不是线程安全的。遗憾的是，Random 类没有并发版本，因此必须采用替代技术来序列化对 Next 方法的调用。由于每次调用都相对简短，使用锁来保护对该方法的调用是合理的。

### 使用锁来序列化方法调用

- 1. 在解决方案资源管理器中，双击 Program.cs 以在代码和文本编辑器窗口中显示该文件（如果尚未打开）。

- 2. 找到 ParallelPI 方法。使用 lock 语句保护对 random.Next 的调用，以修改 Parallel.For 语句中 lambda 表达式里的代码。将 pointsList 集合指定为锁的对象，如下面粗体所示：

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

        double DistanceFromOrigin = Math.Sqrt(xCoord * xCoord + yCoord * yCoord);
        pointsList.Add(DistanceFromOrigin);
        doAdditionalProcessing();
    }}
    ...
```

- 3. 在“调试”菜单上，单击“启动但不调试”。

这一次，SerialPI 和 ParallelPI 方法计算的 PI 值相同。唯一的区别是 ParallelPI 方法运行更快。

![](img/463ad6792591f4a313df4fe3bda5f9d3_710_0.png)

- 4. 关闭控制台窗口，并返回到 Visual Studio。

在本章中，你了解了一些关于 PLINQ 的知识，以及如何使用 AsParallel 扩展方法来并行化某些 LINQ 查询。但是，PLINQ 本身是一个庞大的主题，本章仅向你展示了如何入门。有关详细信息，请参阅 Visual Studio 提供的文档中的主题“并行 LINQ (PLINQ)”。

本章还展示了如何使用 TPL 提供的同步原语来同步并发任务中的数据访问。你还了解了如何使用并发集合类以线程安全的方式维护数据集合。

- 如果要继续学习下一章

保持 Visual Studio 2010 运行，并转到第 29 章。

- 如果要立即退出 Visual Studio 2010

在“文件”菜单上，单击“退出”。如果看到“保存”对话框，请单击“是”并保存项目。

## 第 28 章 快速参考

| 要 | 执行此操作 |
|---|---|
| 并行化 LINQ 查询 | 在查询中指定数据源的 AsParallel 扩展方法。例如：var over100 = from n in numbers.AsParallel() where ... select n; |
| 启用 PLINQ 查询中的取消功能 | 在 PLINQ 查询中使用 ParallelQuery 类的 WithCancellation 方法，并指定取消令牌。例如：CancellationToken tok = ...; var orderInfoQuery = from c in CustomersInMemory.Customers.AsParallel().WithCancellation(tok) join o in OrdersInMemory.Orders.AsParallel() on ...; |
| 同步一个或多个任务，以实现对共享数据的线程安全独占访问 | 使用 lock 语句保证对数据的独占访问。例如：object myLockObject = new object(); ... lock (myLockObject) { // 访问共享资源需要独占访问的代码 } |
| 同步线程，并使其等待事件 | 使用 ManualResetEventSlim 对象同步不确定数量的线程。使用 CountdownEvent 对象等待事件被指示特定次数。使用 Barrier 对象协调特定数量的线程，并在操作的特定点同步它们。 |
| 同步对共享资源池的访问 | 使用 SemaphoreSlim 对象。在构造函数中指定池中的项数。在访问共享池中的资源之前调用 Wait 方法。在使用完资源后调用 Release 方法。例如：SemaphoreSlim semaphore = new SemaphoreSlim(3); semaphore.Wait(); // 从池中访问资源 ... semaphore.Release(); |
| 提供对资源的独占写入访问，但共享读取访问 | 使用 ReaderWriterLockSlim 对象。在读取共享资源之前，调用 EnterReadLock 方法。在使用完毕后调用 ExitReadLock 方法。在写入共享资源之前，调用 EnterWriteLock 方法。在完成写入操作后调用 ExitWriteLock 方法。例如：<br>ReaderWriterLockSlim readerWriterLock = new ReaderWriterLockSlim();<br>Task readerTask = Task.Factory.StartNew(() =&gt; {<br>&nbsp;&nbsp;readerWriterLock.EnterReadLock();<br>&nbsp;&nbsp;// 读取共享资源。<br>&nbsp;&nbsp;readerWriterLock.ExitReadLock();<br>});<br>Task writerTask = Task.Factory.StartNew(() =&gt; {<br>&nbsp;&nbsp;readerWriterLock.EnterWriteLock();<br>&nbsp;&nbsp;// 写入共享资源。<br>&nbsp;&nbsp;readerWriterLock.ExitWriteLock();<br>}); |
| 取消阻塞等待操作 | 从 CancellationTokenSource 对象创建取消令牌，并将此令牌指定为等待操作的参数。要取消等待操作，请调用 CancellationTokenSource 对象的 Cancel 方法。例如：<br>CancellationTokenSource cancellationTokenSource = new CancellationTokenSource();<br>CancellationToken cancellationToken = cancellationTokenSource.Token;<br>...<br>// 保护 3 个资源池的信号量<br>SemaphoreSlim semaphoreSlim = new SemaphoreSlim(3);<br>...<br>// 等待信号量，如果另一个线程在 cancellationTokenSource 上调用 Cancel，则引发 OperationCanceledException<br>semaphoreSlim.Wait(cancellationToken); |
| 创建线程安全的集合对象 | 根据集合所需的功能，使用 System.Collections.Concurrent 命名空间中的某个类（ConcurrentBag<T>、ConcurrentDictionary<TKey, TValue>、ConcurrentQueue<T> 或 ConcurrentStack<T>），或创建实现 IProducerConsumerCollection<T> 接口的自定义类，并将该类型的实例包装在 BlockingCollection<T> 对象中。例如：<br>class MyCollection<T> : IProducerConsumerCollection<T><br>{<br>&nbsp;&nbsp;// 实现详细信息未显示<br>}<br>...<br>// 创建 MyCollection<T> 的实例，<br>// 并将其包装在 BlockingCollection<T> 对象中。<br>MyCollection<int> intCollection = new MyCollection<int>;<br>BlockingCollection<int> collection = new BlockingCollection<int>(myCollection, 1000); |

## 第 29 章
创建和使用 Web 服务

完成本章后，你将能够：

- 创建公开简单 Web 方法的 SOAP 和 REST Web 服务。
- 使用 Internet Explorer 显示 SOAP Web 服务的说明。
- 设计可以作为 Web 方法参数传递并从 Web 方法返回的类。
- 在客户端应用程序中为 SOAP 和 REST Web 服务创建代理。
- 使用 Internet Explorer 调用 REST Web 方法。
- 从客户端应用程序调用 Web 方法。

前几章向你展示了如何构建可以执行各种任务的桌面应用程序。但是，在当今时代，很少有系统是孤立运行的。组织执行业务操作，因此通常拥有支持此类业务功能的现有应用程序。越来越常见的需求是构建可以重用大部分此类功能并保护组织在构建或购买底层软件组件方面所做投资的新解决方案。这些组件和服务可能使用各种技术和编程语言构建，并在通过网络连接在一起的计算机集合上运行。此外，既然我们已进入互联网时代，组织可以选择构建包含各种第三方服务的解决方案。挑战在于建立如何将这些部分组合起来，以使它们能够以无缝的方式进行通信和协作。

Web 服务提供了一种可能的解决方案。通过使用 Web 服务，你可以构建分布式系统，其元素分布在互联网上——数据库、业务服务等等。组件和服务由 Web 服务器托管，该服务器接收来自客户端应用程序的请求，对其进行解析，并将相应的命令发送到组件或服务。响应通过 Web 服务器路由回客户端应用程序。

本章的目的是向你展示如何设计、构建和测试可以通过互联网访问并集成到分布式应用程序中的 Web 服务。你还将学习如何构建使用 Web 服务公开的方法的客户端应用程序。

> 注意 本章的目的是提供 Web 服务和 Microsoft Windows Communication Foundation (WCF) 的基本介绍。如果你想了解有关 WCF 工作原理以及如何使用 WCF 构建安全服务的详细信息，应参阅类似于 Microsoft Windows Communication Foundation Step by Step (Microsoft Press, 2007) 的图书。





## 什么是 Web 服务？

A Web service is a business component that provides some useful, reusable functionality to clients or consumers. A Web service can be thought of as a component with truly global accessibility—if you have the appropriate access rights, you can make use of a Web service from anywhere in the world as long as your computer is connected to the Internet. Web services use a standard, accepted, and well-understood protocol—Hypertext Transfer Protocol (HTTP)—to transmit data and a portable data format that is based on XML. HTTP and XML are both standardized technologies that can be used by other programming environments outside the Microsoft .NET Framework. With Microsoft Visual Studio 2010, you can build Web services by using Microsoft Visual C++, Microsoft Visual C#, or Microsoft Visual Basic. However, as far as a client application is concerned, the language used to create the Web service, and even how the Web service performs its tasks, is not important. Client applications running in a totally different environment, such as Java, can use them. The reverse is also true: you can build Web services by using Java and write client applications in C#.

## Windows Communication Foundation 的作用

Windows Communication Foundation, or WCF, emerged as part of version 3.0 of the .NET Framework. Visual Studio provides a set of templates you can use for building Web services by using WCF. However, Web services are just one technology you can use to create distributed applications for the Windows operating systems. Others include Enterprise Services, .NET Framework Remoting, and Microsoft Message Queue (MSMQ). If you are building a distributed application for Windows, which technology should you use, and how difficult will it be to switch later if you need to? The purpose of WCF is to provide a unified programming model for many of these technologies so that you can build applications that are as independent as possible from the underlying mechanism being used to connect services and applications. (Note that WCF applies as much to services operating in non-Web environments as it does to the World Wide Web.) It is very difficult, if not impossible, to completely divorce the programmatic structure of an application or service from its communications infrastructure, but WCF lets you come very close to achieving this aim much of the time.

To summarize, if you are considering building distributed applications and services for Windows, you should use WCF. The exercises in this chapter will show you how.

## Web 服务架构

There are two common architectures that organizations use for implementing Web services; services based on the Simple Object Access Protocol (SOAP), and services based on the Representational State Transfer (REST) model. Both architectures rely on the ubiquitous HTTP protocol (the protocol used by the Web to send and receive HTML pages) and the addressing scheme used by the Internet, but they use it in different ways. If you are building solutions that incorporate Web services hosted by third-party organizations, they might implement these Web services by using either of these models, so it helps to have a good understanding of both. The following sections briefly describe these architectures.

## SOAP Web 服务

A SOAP Web service exposes functionality by using the traditional procedural model; the principal difference from an ordinary desktop application is that the procedures run remotely on the Web server. A client application’s view of a Web service is of an interface that exposes a number of well-defined methods, known as Web methods. The client application sends requests to these Web methods by using standard Internet protocols, passing parameters in an XML format and receiving responses also in an XML format. SOAP Web methods can query and modify data.

## SOAP 的作用

SOAP is the protocol used by client applications for sending requests to and receiving responses from Web services. SOAP is built on top of HTTP. SOAP defines an XML grammar for specifying the names of Web methods that a consumer can invoke on a Web service, for defining the parameters and return values, and for describing the types of parameters and return values. When a client calls a Web service, it must specify the method and parameters by using this XML grammar.

SOAP is an industry standard. Its function is to improve cross-platform interoperability. The strength of SOAP is its simplicity and also the fact that it is based on other industry-standard technologies, such as HTTP and XML. The SOAP specification defines a number of things. The most important are the following:

- The format of a SOAP message
- How data should be encoded
- How to send messages
- How to process replies

Descriptions of the exact details of how SOAP works and the internal format of a SOAP message are beyond the scope of this book. It is highly unlikely you will ever need to create and format SOAP messages manually because many development tools, including Visual Studio 2010, automate this process, presenting a programmer-friendly API to developers building Web services and client applications.

## 什么是 Web 服务描述语言？

The body of a SOAP message is an XML document. When a client application invokes a Web method, the Web server expects the client to use a particular set of tags for encoding the parameters for the method. How does a client know which tags, or XML schema, to use? The answer is that, when asked, a Web service is expected to supply a description of itself. The Web service response is another XML document that describes the Web service. Unsurprisingly, this document is known as the Web Service Description. The XML schema used for this document has been standardized and is called Web Services Description Language (WSDL). This description provides enough information for a client application to construct a SOAP request in a format that the Web server should understand. Again, the details of WSDL are beyond the scope of this book, but Visual Studio 2010 contains tools that can parse the WSDL for a Web service in a mechanical manner. Visual Studio 2010 then uses the information to define a proxy class that a client application can use to convert ordinary method calls on this proxy class to SOAP requests that the proxy sends over the Web. This is the approach you will use in the exercises in this chapter.

## Web 服务的非功能性需求

The initial efforts to define Web services and their associated standards concentrated on the functional aspects of sending and receiving SOAP messages. Not long after Web services became a mainstream technology for integrating distributed services, it became apparent that there were issues that SOAP and HTTP alone could not address. These issues concern many nonfunctional requirements that are important in any distributed environment, but much more so when using the Internet as the basis for a distributed solution. They include the following items:

- **Security** How do you ensure that SOAP messages that flow between a Web service and a consumer have not been intercepted and changed on their way across the Internet? How can you be sure that a SOAP message has actually been sent by the consumer or Web service that claims to have sent it, and not some “spoof” site that is trying to obtain information fraudulently? How can you restrict access to a Web service to specific users? These are matters of message integrity, confidentiality, and authentication and are fundamental concerns if you are building distributed applications that make use of the Internet.

In the early 1990s, a number of vendors supplying tools for building distributed systems formed an organization that later became known as the Organization for the Advancement of Structured Information Standards (OASIS). As the shortcomings of the early Web services infrastructure became apparent, members of OASIS pondered these problems (and other Web services issues) and produced what became known as the WS-Security specification. The WS-Security specification describes how to protect the messages sent by Web services. Vendors that subscribe to WS-Security provide their own implementations that meet this specification, typically by using technologies such as encryption and certificates.





### Policy

虽然 WS-Security 规范定义了如何提供增强安全性，但开发人员仍需编写代码来实现它。不同开发人员创建的 Web 服务在其选择实施的安全机制的严格程度上往往有所不同。例如，Web 服务可能仅使用一种相对较弱且易于被破解的加密形式。向此 Web 服务发送高度机密信息的消费者可能会坚持要求更高级别的安全性。这是策略的一个示例。其他示例包括 Web 服务的服务质量和可靠性。Web 服务可以实施不同程度的安全性、服务质量和可靠性，并相应地向客户端应用程序收费。客户端应用程序和 Web 服务可以根据要求和成本协商使用哪个服务级别。但是，这种协商要求客户端和 Web 服务对可用策略有共同的理解。WS-Policy 规范提供了一种通用模型及相应语法，用于描述和传达 Web 服务实施的策略。

### Routing and addressing

Web 服务能够将 Web 服务请求重新路由到托管服务实例的多台计算机之一，这很有用。例如，许多可扩展系统使用负载平衡，其中发送到 Web 服务器的请求实际上会由该服务器重定向到其他计算机，以将负载分散到这些计算机上。服务器可以使用任意数量的算法来尝试平衡负载。重要的是，这种重定向对发出 Web 服务请求的客户端是透明的，而最终处理请求的服务器必须知道将其生成的任何响应发送到哪里。如果管理员需要关闭计算机以执行维护，重定向 Web 服务请求也很有用。原本会发送到此计算机的请求可以重新路由到其对等计算机之一。WS-Addressing 规范描述了用于路由 Web 服务请求的框架。

> **注意** 开发人员将 WS-Security、WS-Policy、WS-Addressing 和其他“WS-”规范统称为 WS-* 规范。

## REST Web Services

与 SOAP Web 服务相比，REST Web 服务模型使用导航方案来表示网络上的业务对象和资源。例如，组织可能会提供对员工信息的访问，通过使用类似于以下方案的方式，将每个员工的详细信息作为单个资源公开：

```
http://northwind.com/employees/7
```

访问此 URL 会导致 Web 服务检索员工 7 的数据。此数据可以以多种格式返回，但为了可移植性，最常见的格式包括 XML（有时称为“Plain Old XML”或 POX）和 JavaScript Object Notation（或 JSON）。如果 Northwind Traders 组织选择使用 POX，则查询前面显示的 URL 所返回的结果可能类似于以下内容：

```
<Employee>
  <EmployeeID>
    7
  </EmployeeID>
  <LastName>
    King
  </LastName>
  <FirstName>
    Robert
  </FirstName>
  <Title>
    Sales Representative
  </Title>
</Employee>
```

设计基于 REST 的解决方案的关键是了解如何将业务模型划分为一组资源。在某些情况下（例如员工），这可能很简单，但在其他情况下，这可能更具挑战性。

REST 模型依赖于访问数据的应用程序作为用于访问数据的请求的一部分发送适当的 HTTP 动词。例如，前面显示的简单请求应向 Web 服务发送 HTTP GET 请求。HTTP 还支持其他动词，例如 POST、PUT 和 DELETE，您可以分别使用它们来创建、修改和删除资源。使用 REST 模型，您可以利用这些动词并构建可以更新数据的 Web 服务。

与 SOAP 相比，使用 REST 模型发送和接收的消息通常要紧凑得多。这主要是因为 REST 不提供 WS-* 规范所提供的相同路由、策略或安全设施，您必须依赖 Web 服务器提供的基础架构来保护 REST Web 服务。但是，这种极简主义方法意味着，REST Web 服务在传输和接收消息时通常比等效的 SOAP Web 服务高效得多。

## Building Web Services

使用 WCF，您可以构建遵循 REST 或 SOAP 模型的 Web 服务。但是，使用 WCF 实现的两种方案中，SOAP 机制更为直接，因此您将在本章的初始练习中专注于此模型。本章稍后，您将了解如何构建 REST Web 服务。

在本章中，您将创建两个 Web 服务：

- ProductInformation Web 服务。这是一个 SOAP Web 服务，使用户能够计算购买 Northwind 数据库中特定产品指定数量的成本
- ProductDetails Web 服务。这是一个 REST Web 服务，使用户能够查询 Northwind 数据库中产品的详细信息。

## Creating the ProductInformation SOAP Web Service

在第一个练习中，您将创建 ProductInformation Web 服务，并检查每次使用 Visual Studio 2010 创建新 WCF 服务项目时生成的示例代码。在后续练习中，您将定义并实现 HowMuchWillItCost Web 方法，然后测试 Web 方法以确保其按预期工作。

> **重要** 您不能使用 Microsoft Visual C# 2010 Express 构建 Web 服务。相反，您应使用 Microsoft Visual Web Developer 2010 Express。您可以从 Microsoft 网站免费下载 Visual Web Developer 2010 Express。

## Create the SOAP Web service, and examine the sample code

- 1. 如果 Visual Studio 2010 未在运行，请启动它，或启动 Visual Web Developer 2010 Express。
- 2. 如果您使用的是 Visual Studio 2010 Professional 或 Enterprise，在 File 菜单上，指向 New，然后单击 Web Site。
- 3. 如果您使用的是 Visual Web Developer 2010 Express，在 File 菜单上，单击 New Web Site。确保在左窗格的 Installed Templates 下选择 Visual C#。
- 4. 在 New Web Site 对话框中，单击 WCF Service 模板。在 Location 下拉列表框中选择 File System，指定您 Documents 文件夹下的 (Microsoft Press\Visual CSharp Step By Step\Chapter 29\ProductInformationWeb Service 文件夹，然后单击 OK。

Visual Studio 2010 生成一个使用 Visual Studio 和 Visual Web Developer 提供的 Development Web Server 托管的 Web 站点。如果您有 Microsoft Internet Information Services (IIS)，也可以使用它来托管 Web 服务，尽管执行此操作的详细信息超出了本章的范围。该 Web 站点包含名为 App_Code 和 App_Data 的文件夹、名为 Service.svc 的文件以及名为 Web.config 的配置文件。示例 Web 服务的代码在 Service 类中定义，存储在 App_Code 文件夹中的 Service.cs 文件中，并在 Code and Text Editor 窗口中显示。Service 类实现名为 IService 的示例接口，存储在 App_Code 文件夹中的 IService.cs 文件中。

> **注意** Web 站点项目的解决方案文件位于您 Documents 文件夹下的 Visual Studio 2010\ Projects 文件夹中，而不是包含 Web 站点文件的文件夹中。您可以通过查找并打开相应的解决方案文件，或使用 File 菜单上的 Open Web Site 命令并指定包含 Web 站点文件的文件夹，来打开现有的 Web 站点项目。您也可以将 Web 站点的解决方案文件复制到保存 Web 站点文件的文件夹中，但出于安全目的，不建议在生产环境中这样做。

- 5. 单击 C:\...\ProductInformationService\ 项目。在 Properties 窗口中，将 Use dynamic ports 属性设置为 False，并将 Port number 属性设置为 4500。

> **注意** 将 Use dynamic ports 属性设置为 False 后，您可能需要等待几秒钟才能设置 Port number 属性。

端口指定 Web 服务器用于侦听来自客户端应用程序的传入请求的位置。默认情况下，Development Web Server 会随机选择一个端口，以减少与计算机上运行的其他网络服务使用的其他端口冲突的可能性。如果您在开发环境中构建和测试 Web 站点（而不是 Web 服务），然后再将其复制到 IIS 等生产服务器，此功能很有用。但是，在构建 Web 服务时，使用固定端口号更有用，因为客户端应用程序需要能够连接到它。

> **注意** 当您使用 Visual Studio 或 Visual Web Developer 关闭 Web 站点并重新打开它时，Use dynamic ports 属性经常会恢复为 True，并且 Port number 属性会设置为随机端口。在这种情况下，将这些属性重置为本步骤中描述的值。

- 6. 在 Solution Explorer 中，如果 App_Code 文件夹尚未打开，请将其展开，右键单击 Service.cs 文件，然后单击 Rename。将文件名更改为 ProductInformation.cs。

- 7. 使用相同的技术，将 IService.cs 文件的名称更改为 IProductInformation.cs。

- 8. 双击 IProductInformation.cs 文件以在 Code and Text Editor 窗口中显示它。

此文件包含名为 IService 的接口的定义。在 IProductInformation.cs 文件的顶部，您将找到引用 System、System.Collections.Generic 和 System.Text 命名空间（您以前遇到过）的 using 语句，以及三个引用 System.ServiceModel、System.ServiceModel.Web 和 System.Runtime.Serialization 命名空间的其他语句。





System.ServiceModel 和 System.ServiceModel.Web 命名空间包含 WCF 用于定义服务及其操作的类。WCF 使用 System.Runtime.Serialization 命名空间中的类将对象转换为可通过网络传输的数据流（这一过程称为序列化），并将从网络接收到的数据流转换回对象（反序列化）。本章后面你将了解 WCF 如何序列化和反序列化对象。

IProductInformation 文件的主要内容是 IService 接口和一个名为 CompositeType 的类。IService 接口带有 ServiceContract 特性，而 CompositeType 类带有 DataContract 特性。由于 WCF 服务的结构，你可以采用“契约优先”方法进行开发。在执行契约优先开发时，你定义服务将实现的接口（即契约），然后构建符合这些契约的服务。这不是一种新技术，你在本书中已多次看到这种策略的示例。采用契约优先开发的要点在于，你可以专注于服务的设计。如果有必要，可以在进行过多开发之前快速审查设计，以确保其不引入对特定硬件或软件的依赖；请记住，在许多情况下，客户端应用程序可能并非使用 WCF 构建，甚至可能未运行在 Windows 上。

ServiceContract 特性将接口标记为定义将由实现 Web 服务的类公开为 Web 方法的方法。方法本身带有 OperationContract 特性。Visual Studio 2010 提供的工具使用这些特性来帮助为服务生成相应的 WSDL 文档。接口中未标记 OperationContract 特性的任何方法都不会包含在 WSDL 文档中，因此无法由使用 Web 服务的客户端应用程序访问。

如果 Web 方法接受参数或返回值，则这些参数和值的数据必须转换为可通过网络传输的格式，然后再转换回对象——这就是前面提到的序列化和反序列化过程。各种 Web 服务标准定义了用于指定简单数据类型（例如数字和字符串）的序列化格式的机制，这些格式作为 Web 服务 WSDL 描述的一部分。不过，你也可以基于类和结构定义自己的复杂数据类型。如果在 Web 服务中使用这些类型，则必须提供如何序列化和反序列化它们的信息。如果查看 IService 接口中 GetDataUsingDataContract 方法的定义，可以看到它期望一个 CompositeType 类型的参数。CompositeType 类带有 DataContract 特性，该特性指定该类必须定义一种可作为 SOAP 请求或响应消息一部分以 XML 流形式序列化和反序列化的类型。要包含在通过网络发送的序列化流中的每个成员都必须带有 DataMember 特性。

- 9. 双击 ProductInformation.cs 文件以在“代码和文本编辑器”窗口中显示它。

此文件包含一个名为 Service 的类，该类实现 IService 接口并提供该接口定义的 GetData 和 GetDataUsingDataContract 方法。此类即 Web 服务。当客户端应用程序调用此 Web 服务中的 Web 方法时，它会生成一个 SOAP 请求消息并将其发送到托管 Web 服务的 Web 服务器。Web 服务器创建此类的实例并运行相应的方法。当方法完成时，Web 服务器构建一个 SOAP 响应消息并将其发送回客户端应用程序。

- 10. 双击 Service.svc 文件以在“代码和文本编辑器”窗口中显示它。

这是 Web 服务的服务文件；宿主环境（在此情况下为 IIS）使用它来确定在从客户端应用程序接收到请求时应加载哪个类。

@ServiceHost 指令的 Service 属性指定 Web 服务类的名称，CodeBehind 属性指定此类源代码的位置。

> 提示 如果不想将 WCF 服务的源代码部署到 Web 服务器，可以改为提供已编译的程序集。然后可以使用 @Assembly 指令指定此程序集的名称和位置。有关详细信息，请在 Visual Studio 2010 提供的文档中搜索“@ Assembly”。

现在你已了解 WCF 服务的结构，可以定义指定 ProductInformation Web 服务服务契约的接口，然后创建实现此服务契约的类。

## 为 ProductInformation Web 服务定义契约

- 1. 在“代码和文本编辑器”窗口中显示 IProductInformation.cs 文件。

- 2. 在定义 IService 接口的代码行中，双击名称 IService 将其突出显示。在“重构”菜单上，单击“重命名”。在“重命名”对话框中，在“新名称”文本框中键入 IProductInformation，取消选择“预览引用更改”复选框，然后单击“确定”。

此操作将接口名称从 IService 更改为 IProductInformation，并将项目中所有文件中对 IService 的所有引用更改为 IProductInformation。“代码和文本编辑器”窗口中定义接口的行应如下所示：

```
public interface IProductInformation
{
    ...
}
```

- 3. 在 `IProductInformation` 接口中，删除 `GetData` 和 `GetDataUsingDataContract` 方法的定义，并用接下来以粗体显示的 `HowMuchWillItCost` 方法替换它们。确保在 Web 方法中保留 `OperationContract` 特性。

```
[ServiceContract]
public interface IProductInformation
{
    [OperationContract]
    decimal HowMuchWillItCost(int productID, int howMany);
}
```

`HowMuchWillItCost` 方法接受产品 ID 和数量，并返回一个十进制值，指定该数量的费用。

- 4. 从 `IProductInformation.cs` 文件中删除 `CompositeType` 类（包括 `DataContract` 特性）。该文件应仅包含 `IProductInformation` 接口的定义。

下一阶段是定义 `ProductInformation` 类，该类实现 `IProductInformation` 接口。此类中的 `HowMuchWillItCost` 方法将通过执行简单的 ADO.NET 查询从数据库中检索产品价格。

> 注意 本章中构建的 Web 服务需要访问 Northwind 数据库。如果尚未创建，可以按照第 25 章“查询数据库中的信息”中的“创建数据库”部分的步骤创建此数据库。

## 实现 `IProductInformation` 接口

- 1. 在 **“代码和文本编辑器”** 窗口中显示 `ProductInformation.cs` 文件的代码。

- 2. 将以下 `using` 语句添加到文件顶部的列表中：

```
using System.Data;
using System.Data.SqlClient;
```

你应当回想第 25 章的内容，这些命名空间包含访问 Microsoft SQL Server 数据库并查询数据所需的类型。

- 3. 在定义 `Service` 类的代码行中，双击名称 `Service` 将其突出显示。在 **“重构”** 菜单上，单击 **“重命名”**。在 **“重命名”** 对话框中，在 **“新名称”** 文本框中键入 **ProductInformation**，然后单击 **“确定”**。

与上一练习一样，此操作将类名称从 `Service` 更改为 `ProductInformation`，并将项目中所有文件中对 `Service` 的所有引用更改为 `ProductInformation`。“代码和文本编辑器”窗口中定义类的行应如下所示：

```
public class ProductInformation : IProductInformation
{
    ...
}
```

- 4. 从 ProductInformation 类中删除 GetData 和 GetDataUsingDataContract 方法。

- 5. 将 HowMuchWillItCost 方法添加到 ProductInformation 类中，如下所示（以粗体显示）：

```
public class ProductInformation : IProductInformation
{
    public decimal HowMuchWillItCost(int productID, int howMany)
    {
        SqlConnection dataConnection = new SqlConnection();
        decimal totalCost = 0;
        try
        {
            SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder();
            builder.DataSource = @"\\SQLEXPRESS";
            builder.InitialCatalog = "Northwind";
            builder.IntegratedSecurity = true;
            dataConnection.ConnectionString = builder.ConnectionString;
            dataConnection.Open();

            SqlCommand dataCommand = new SqlCommand();
            dataCommand.Connection = dataConnection;
            dataCommand.CommandType = CommandType.Text;
            dataCommand.CommandText = "SELECT UnitPrice FROM Products WHERE ProductID = @ProductID";

            SqlParameter productIDParameter = new SqlParameter("@ProductID", SqlDbType.Int);
            productIDParameter.Value = productID;
            dataCommand.Parameters.Add(productIDParameter);

            decimal? price = dataCommand.ExecuteScalar() as decimal?;
            if (price.HasValue)
            {
                totalCost = price.Value * howMany;
            }
        }
        finally
        {
            dataConnection.Close();
        }
        return totalCost;
    }
}





此方法连接到数据库并执行 ADO.NET 查询，以从 Northwind 数据库中检索与提供的产品 ID 匹配的产品价格。如果返回的价格不为 null，则该方法计算请求的总成本并返回它；否则，该方法返回值 0。代码与第 25 章中所示的代码类似，只不过它使用 ExecuteScalar 方法从数据库中读取 UnitPrice 列的值。ExecuteScalar 方法提供了一种非常高效的机制来运行返回单个标量值的查询（并且比打开游标并从游标中读取数据高效得多）。ExecuteScalar 返回的值是一个对象，因此在使用之前必须将其强制转换为适当的类型。

> **重要** 此方法不对输入参数执行任何验证。例如，您可以为 howMany 参数指定负值。在生产 Web 服务中，您会捕获此类错误，将其记录下来，并返回异常。但是，将异常的有意义原因传回客户端应用程序在 WCF 服务中存在安全影响。详细信息超出了本书的范围。有关更多信息，请参阅 Microsoft Windows Communication Foundation Step by Step。

在使用 Web 服务之前，必须更新 Service.svc 文件中的配置，以引用 ProductInformation.cs 文件中的 ProductInformation 类。Web 服务器使用与项目一起创建的 Web.config 文件中的信息来存储有关如何发布服务并使其可供客户端应用程序使用的信息。您必须修改 Web.config 文件并添加 Web 服务的详细信息。

## 配置 Web 服务

- 1. 在“解决方案资源管理器”中，双击 Service.svc 文件以在“代码和文本编辑器”窗口中显示它。更新 ServiceHost 指令的 Service 和 CodeBehind 属性，如下所示（加粗部分）：

```
<%@ ServiceHost Language="C#" Debug="true" Service="ProductInformation" CodeBehind="~/App_Code/ProductInformation.cs" %>
```

- 2. 在“解决方案资源管理器”中，双击 Web.config 文件。在“代码和文本编辑器”窗口中，找到 <system.serviceModel> 元素。使用此元素来指定 WCF 服务的配置。此元素当前包含一个 <behaviors> 元素，您可以暂时忽略它。

- 3. 在 Web.config 文件中，将下一行所示的 <services> 元素及其子元素（加粗部分）添加到 <system.serviceModel> 元素中，位于 <behaviors> 元素之前：

```
<system.serviceModel>
  <services>
    <service name="ProductInformation">
      <endpoint address="" binding="wsHttpBinding" contract="IProductInformation"/>
    </service>
  </services>
```

```
<services>
<behaviors>
...
</behaviors>
</system.serviceModel>
```

此配置指定实现 Web 服务的类的名称（ProductInformation）。WCF 使用终结点概念将网络地址与特定的 Web 服务关联。如果使用 IIS 或开发服务器 Web 服务来托管 Web 服务，则应将终结点的 address 属性留空，因为这些服务器会监听由其自身配置信息指定的地址上的传入请求。如果不想使用 IIS 或开发服务器，可以构建自己的自定义主机应用程序。在这些情况下，必须将服务的地址作为终结点定义的一部分来指定。binding 参数指示服务器用于接收请求和传输响应的网络协议。

有关终结点、自定义主机和绑定的更多信息，请参阅 Microsoft Windows Communication Foundation Step by Step（由 Microsoft Press 出版）。

- 4. 在“文件”菜单上，单击“全部保存”。

- 5. 在“解决方案资源管理器”中，右键单击 Service.svc，然后单击“在浏览器中查看”。

Internet Explorer 启动并显示以下页面，确认您已成功创建和部署 Web 服务，并提供有关如何创建可访问 Web 服务的简单客户端应用程序的有用信息。

![](img/463ad6792591f4a313df4fe3bda5f9d3_726_0.png)

注意 如果单击网页上显示的链接 (http://localhost:4500/ProductInformationService/Service.svc?wsdl)，Internet Explorer 将显示包含 Web 服务 WSDL 描述的页面。这是一段长而复杂的 XML，但 Visual Studio 2010 可以获取此描述中的信息，并使用它来生成客户端应用程序可用于与 Web 服务通信的类。

- 6. 关闭 Internet Explorer，然后返回到 Visual Studio 2010。

## SOAP Web 服务、客户端和代理

SOAP Web 服务使用 SOAP 协议在客户端应用程序和服务之间传输数据。SOAP 使用 XML 格式化正在传输的数据，这些数据基于 Web 服务器和浏览器使用的 HTTP 协议。这正是 Web 服务如此强大的原因——SOAP、HTTP 和 XML 都有充分的理解（至少在理论上），并且是多个标准委员会的研究对象。任何“会说”SOAP 的客户端应用程序都可以与 Web 服务通信。那么客户端如何“会说”SOAP 呢？有两种方式：困难方式和简单方式。

## 使用 SOAP 通信：困难方式

在困难方式中，客户端应用程序执行多个步骤。它必须执行以下操作：

- 1. 确定运行 Web 方法的 Web 服务的 URL。
- 2. 使用 URL 执行 Web 服务描述语言 (WSDL) 查询，以获取可用 Web 方法、所用参数和返回值的描述。您在前面的练习中了解了如何使用 Internet Explorer 执行此操作。
- 3. 解析 WSDL 文档，将每个操作转换为 Web 请求，并将每个参数序列化为 WSDL 文档中描述的格式。
- 4. 使用 HTTP 将请求连同序列化的数据一起提交到 URL。
- 5. 等待 Web 服务响应。
- 6. 使用 WSDL 文档指定的格式，将 Web 服务返回的数据反序列化为应用程序可以处理的有意义的值。

仅为了调用一个方法，这就需要大量工作，而且可能容易出错。

## 使用 SOAP 通信：简单方式

坏消息是，使用 SOAP 的简单方式与困难方式差别不大。好消息是，该过程可以自动化，因为它在很大程度上是机械的。如前所述，包括 Microsoft 在内的许多供应商提供可以根据 WSDL 描述生成代理类的工具。代理隐藏了使用 SOAP 的复杂性，并公开基于 Web 服务发布的方法的简单编程接口。客户端应用程序通过调用代理中同名的方法来调用 Web 方法。代理将这些本地方法调用转换为 SOAP 请求并将其发送到 Web 服务。代理等待响应，反序列化数据，然后将其传回客户端，就像任何简单方法调用的返回值一样。这就是您将在本节的练习中采用的方法。

## 使用 ProductInformation SOAP Web 服务

您已创建一个公开名为 HowMuchWillItCost 的 Web 方法的 SOAP Web 服务调用，用于确定从 Northwind Traders 购买 n 个产品 x 的成本。在以下练习中，您将使用此 Web 服务并创建一个使用此方法的应用程序。

## 打开 Web 服务客户端应用程序

- 1. 启动另一个 Visual Studio 2010 实例。这很重要。用于托管 Web 服务的开发服务器在您关闭 ProductInformationService Web 服务项目时会停止，这意味着您将无法从客户端访问它。（如果您运行的是 Visual Studio 2010 而不是 Visual Web Developer 2010 Express，可采用的替代方法是将客户端应用程序作为与 Web 服务相同解决方案中的项目来创建）在使用 IIS 在生产环境中托管 Web 服务时，不会出现此问题，因为 IIS 独立于 Visual Studio 2010 运行。

> **重要** 如果您一直在使用 Visual Web Developer 2010 Express 进行本书此部分的练习，请启动 Visual C# 2010 Express，而不是第二个 Visual Web Developer 2010 Express 实例。（保持 Visual Web Developer 2010 Express 运行。）

- 2. 在第二个 Microsoft Visual Studio 2010 实例中，打开文档文件夹中 \Microsoft Press\Visual C# Step By Step (第 29 章)\ProductClient 文件夹下的 ProductClient 解决方案。

- 3. 在“解决方案资源管理器”中，双击文件 ProductClient.xaml 以在“设计视图”窗口中显示窗体。窗体如下所示：



![](img/463ad6792591f4a313df4fe3bda5f9d3_729_0.png)

该表单使用户能够指定产品 ID，并从 Northwind 数据库中检索产品详细信息。（您将在后续练习中使用 REST Web 服务实现此功能。）用户还可以提供数量，并检索购买该数量产品的价格。目前，表单上的按钮均无任何操作。在以下步骤中，您将添加必要的代码来调用 ProductInformation Web 服务的 HowMuchWillItCost 方法以获取成本，然后显示它。

## 在客户端应用程序中添加调用 Web 服务的代码

- 1. 在“项目”菜单上，单击“添加服务引用”。

“添加服务引用”对话框打开。在此对话框中，您可以浏览 Web 服务并查看它们提供的 Web 方法。

- 2. 在“地址”文本框中，键入 http://localhost:4500/ProductInformationService/Service.svc，然后单击“启动”。

ProductInformation 服务出现在“服务”框中。

- 3. 展开 ProductInformation 服务，然后单击出现的 IProductInformation 接口。在“操作”列表框中，验证操作 HowMuchWillItCost 是否出现，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_730_0.png)

- 4. 将“命名空间”文本框中的值更改为 ProductInformationService，然后单击“确定”。

“解决方案资源管理器”中将出现一个名为“服务引用”的新文件夹。该文件夹包含一个名为 ProductInformationService 的项。

- 5. 单击“解决方案资源管理器”工具栏上的“显示所有文件”按钮。展开 ProductInformationService 文件夹，然后展开 Reference.svcmap 文件夹。双击 Reference.cs 文件，并在“代码和文本编辑器”窗口中查看其内容。

此文件包含多个类和接口，其中包括一个名为 ProductInformationClient 的类，位于名为 ProductClient.ProductInformationService 的命名空间中。ProductInformationClient 类是 Visual Studio 2010 根据 ProductInformation Web 服务的 WSDL 描述生成的代理类。它包含多个构造函数，以及一个名为 HowMuchWillItCost 的方法。以下代码显示了此文件的一些亮点，并进行了格式化以使其稍微更易于阅读：

```
namespace ProductClient.ProductInformationService {
...
[System.ServiceModel.ServiceContractAttribute(...)]
public interface IProductInformation {
[System.ServiceModel.OperationContractAttribute(...)]
decimal HowMuchWillItCost(int productID, int howMany);
...
public partial class ProductInformationClient :
    System.ServiceModel.ClientBase<ProductInformation>.ProductInformationService.
    IProductInformation,
    ProductInformationService.IProductInformation {
    public ProductInformationClient() {
    }
    public ProductInformationClient(string endpointConfigurationName) :
        base(endpointConfigurationName) {
    }
    public ProductInformationClient(string endpointConfigurationName, string
        remoteAddress) :
        base(endpointConfigurationName, remoteAddress) {
    }
    public ProductInformationClient(string endpointConfigurationName,
        System.ServiceModel.EndpointAddress remoteAddress) :
        base(endpointConfigurationName, remoteAddress) {
    }
    public ProductInformationClient(System.ServiceModel.Channels.Binding binding,
        System.ServiceModel.EndpointAddress remoteAddress) :
        base(binding, remoteAddress) {
    }
    public decimal HowMuchWillItCost(int productID, int howMany) {
        return base.Channel.HowMuchWillItCost(productID, howMany);
    }
}
```

IProductInformation 接口与您在 Web 服务中定义的接口类似，只不过某些属性指定了其他参数。（这些参数的用途超出了本章的范围）ProductInformation 类实现此接口，并从泛型 ClientBase 类继承。System.ServiceModel 命名空间中的 ClientBase 类提供了客户端应用程序与 Web 服务通信所需的基本通信功能。类型参数指定类实现的接口。ClientBase 类提供 Channel 属性，该属性封装到 Web 服务的 HTTP 连接。ProductInformationClient 类的各种构造函数配置通道，以将其连接到 Web 服务正在侦听的终结点。

客户端应用程序可以实例化 ProductInformationClient 类，指定要连接的终结点，然后调用 HowMuchWillItCost 方法。发生这种情况时，底层 ClientBase 类中的通道会将作为参数提供的信息封装到 SOAP 消息中，并将其传输到 Web 服务。当 Web 服务回复时，返回的信息会从 SOAP 响应中解包，并传回客户端应用程序。这样一来，客户端应用程序调用 Web 服务中的方法的方式，与调用本地方法完全相同。

> 注意 您可能已经注意到，该接口标记为 ServiceContractAttribute，而不仅仅是 ServiceContract，操作标记为 OperationContractAttribute，而不仅仅是 OperationContract。实际上，所有属性的名称都带有 Attribute 后缀。C# 编译器识别此命名约定，因此允许您在自己的代码中省略 Attribute 后缀。

- 6. 在“设计视图”窗口中显示 ProductClient.xaml 表单。双击“计算成本”按钮，为该按钮生成 calcCost_Click 事件处理程序方法。

- 7. 在“代码和文本编辑器”窗口中，将以下 using 语句添加到 ProductClient.xaml.cs 文件顶部的列表中：

```
using ProductClient.ProductInformationService;
using System.ServiceModel;
```

- 8. 在 calcCost_Click 方法中，添加以下以粗体显示的代码：

```
private void calcCost_Click(object sender, RoutedEventArgs e)
{
    ProductInformationClient proxy = new ProductInformationClient();
}
```

此语句创建 ProductInformationClient 类的一个实例，您的代码将使用该实例来调用 HowMuchWillItCost Web 方法。

- 9. 将接下来以粗体显示的代码添加到 calcCost_Click 方法中。此代码从表单的“数量”文本框中提取产品 ID 和所需数量，使用代理对象执行 HowMuchWillItCost Web 方法，然后在 totalCost 标签中显示结果。

```
private void calcCost_Click(object sender, RoutedEventArgs e)
{
    ProductInformationClient proxy = new ProductInformationClient();
    try
    {
        int prodID = Int32.Parse(productID.Text);
        int numberRequired = Int32.Parse(howMany.Text);
        decimal cost = proxy.HowMuchWillItCost(prodID, numberRequired);
        totalCost.Content = String.Format("{0:C}", cost);
    }
    catch (Exception ex)
    {
        MessageBox.Show("Error obtaining cost: " + ex.Message,
            "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
finally
{
    if (proxy.State == CommunicationState.Faulted)
        proxy.Abort();
    else
        proxy.Close();
}
```

您可能知道网络有多么不可预测，这一点在互联网上更是如此。try/catch 块可确保客户端应用程序捕获可能发生的任何网络异常。此外，用户可能不会在表单的 ProductID 文本框中输入有效的整数。try/catch 块也会处理此异常。

finally 块会检查代理对象的状态。如果 Web 服务中发生异常（例如，用户提供了不存在的产品 ID），则代理将处于 Faulted 状态。在这种情况下，finally 块会调用代理的 Abort 方法以确认异常并关闭连接；否则，它会调用 Close 方法。Abort 和 Close 方法都会关闭与 Web 服务的通信通道，并释放与此 ProductInformationClient 对象实例关联的资源。

## 测试应用程序

- 1. 在“调试”菜单上，单击“启动但不调试”。
- 2. 当“产品详细信息”表单出现时，在“产品 ID”文本框中键入 3，在“数量”文本框中键入 5，然后单击“计算成本”。

客户端实例化代理并构建包含产品 ID 的 SOAP 请求后，会有短暂延迟，随后代理将请求发送到 Web 服务。Web 服务反序列化 SOAP 请求以提取产品 ID，从数据库中读取产品的单价，计算总成本，将其作为 XML 包装在 SOAP 响应消息中，然后将此响应消息发送回代理。代理反序列化 XML 数据，然后将其传递给 calcCost_Click 方法中的代码。产品 3 的 5 个单位的成本将显示在表单上（50 货币单位）。

> **提示** 如果收到带有消息“Error obtaining cost: There was no endpoint listening at http://localhost:4500/ProductInformationService/Service.svc that could accept the message.”的异常，则开发服务器可能已停止运行。（如果闲置一段时间，它将关闭。）要重新启动它，请切换到 ProductInformation Web 服务的 Visual Studio 2010 实例，在“解决方案资源管理器”中右键单击 Service.svc，然后单击“在浏览器中查看”。当 Internet Explorer 出现时将其关闭。





- 3. 通过键入其他产品的 ID 进行实验。请注意，如果输入不存在产品的 ID，Web 服务将总成本返回值为 0。

- 4. 完成后，关闭窗体并返回到 Visual Studio。

## 创建 ProductDetails REST Web 服务

在上一节中，你构建并使用了 SOAP Web 服务来实现一小段过程性功能。在接下来的一组练习中，你将构建 ProductDetails Web 服务，使用户能够检索产品详细信息。这种形式的 Web 服务天生具有导航性，因此你将使用 REST 模型来实现它。你将首先创建一个数据协议，用于在网络上传输 Product 对象。

你可以从客户端应用程序以类似于访问 SOAP Web 服务的方式访问 REST Web 服务——即使用代理对象，向客户端应用程序隐藏通过网络发送消息的复杂性。但是，Visual Studio 目前不支持自动为 REST Web 服务生成代理类，因此你将手动创建代理类。另外，在 Web 服务和客户端之间复制服务协议等代码不一定是良好做法，因为这会使维护变得困难。出于这些原因，你将采用略有不同的方法来构建 Web 服务。

### 为 REST Web 服务创建数据协议

- 1. 如果你使用的是 Visual Studio 2010 Standard 或 Visual Studio 2010 Professional，请执行以下任务以创建新的类库项目：
  - 1.1. 在用于编辑客户端应用程序的 Visual Studio 实例中，在“文件”菜单上，指向“新建”，然后单击“项目”。
  - 1.2. 在“新建项目”对话框中，在左侧窗格中，在 Visual C# 下，单击 Windows。
  - 1.3. 在中间窗格中，选择“类库”模板。
  - 1.4. 在“名称”文本框中，键入 ProductDetailsContracts。
  - 1.5. 在“位置”文本框中，指定你的“文档”文件夹下的 [Microsoft Press]\Visual CSharp Step By Step\Chapter 29 文件夹。
  - 1.6. 单击“确定”。
- 2. 如果你使用的是 Microsoft Visual C# 2010 Express，请执行以下任务以创建新的类库项目：
  - 2.1. 如果 Visual C# 2010 Express 未运行，请启动它。
  - 2.2. 在“文件”菜单上，单击“新建项目”。
  - 2.3. 在“新建项目”对话框中，在中间窗格中选择“类库”模板。
  - 2.4. 在“名称”文本框中，键入 ProductDetailsContracts。
  - 2.5. 单击“确定”。
  - 2.6. 在“文件”菜单上，单击“保存 ProductDetailsContracts”。
  - 2.7. 在“保存项目”对话框中，在“位置”文本框中指定你的“文档”文件夹下的 \Microsoft Press\Visual CSharp Step By Step\Chapter 29 文件夹。
  - 2.8. 单击“保存”。
- 3. 在“项目”菜单上，单击“添加引用”。
- 4. 在“添加引用”对话框中，单击“.NET”选项卡。选择 System.Data.Linq、System.ServiceModel、System.ServiceModel.Web 和 System.Runtime.Serialization 程序集，然后单击“确定”。
- 5. 在“解决方案资源管理器”中，右键单击 Class1.cs 文件，然后单击“重命名”。将文件名更改为 Product.cs。出现提示时，允许 Visual Studio 将所有对 Class1 的引用更改为 Product。
- 6. 双击 Product.cs 文件以在“代码和文本编辑器”窗口中显示它（如果尚未打开）。
- 7. 在 Product.cs 文件中，将以下 using 语句添加到顶部的列表中：

```
using System.Runtime.Serialization;
using System.Data.Linq.Mapping;
```

- 8. 为 Product 类添加 Table 和 DataContract 特性，如下面的粗体所示：

```
[Table(Name="Products")]
[DataContract]
public class Product
{
}
```

你将使用 LINQ to SQL 从 Northwind 数据库中检索数据。回顾第 25 章，Table 特性将类标记为实体类。在 Northwind 数据库中，该表名为 Products。

- 9. 将下面粗体所示的属性添加到 Product 类。确保为每个属性添加 Column 和 DataMember 特性。请注意，其中一些属性可为 null。

```
[DataContract]
public class Product
{
 [Column]
 [DataMember]
 public int ProductID { get; set; }

 [Column]
 [DataMember]
 public string ProductName { get; set; }

 [Column]
 [DataMember]
 public int? SupplierID { get; set; }

 [Column]
 [DataMember]
 public int? CategoryID { get; set; }

 [Column]
 [DataMember]
 public string QuantityPerUnit { get; set; }

 [Column]
 [DataMember]
 public decimal? UnitPrice { get; set; }

 [Column]
 [DataMember]
 public short? UnitsInStock { get; set; }

 [Column]
 [DataMember]
 public short? UnitsOnOrder { get; set; }

 [Column]
 [DataMember]
 public short? ReorderLevel { get; set; }

 [Column]
 [DataMember]
 public bool Discontinued { get; set; }
}
```

下一步是为 ProductDetails Web 服务定义服务协议。

### 为 REST Web 服务创建服务协议

- 1. 在“项目”菜单上，单击“添加类”。
- 2. 在“添加类”对话框中，在中间窗格中选择“类”模板。在“名称”文本框中，键入 IProductDetails.cs，然后单击“添加”。
- 3. 在显示 IProductDetails.cs 文件的“代码和文本编辑器”窗口中，将以下 using 语句添加到文件顶部的列表中：

```
using System.ServiceModel;
using System.ServiceModel.Web;
```

- 4. 将 `IProductDetails` 类更改为公共接口，并为其添加 `ServiceContract` 特性，如下面的粗体所示：

```
[ServiceContract]
public interface IProductDetails
{
}
```

- 5. 将下面粗体所示的 `GetProduct` 方法定义添加到 `IProductDetails` 接口：

```
[ServiceContract]
public interface IProductDetails
{
    [OperationContract]
    [WebGet(UriTemplate = "products/{productID}")]
    Product GetProduct(string productID);
}
```

`GetProduct` 方法采用产品 ID，并将返回具有该 ID 的产品的 `Product` 对象。`OperationContract` 特性指示应将此方法公开为 Web 方法。（如果省略 `OperationContract` 特性，则客户端应用程序无法访问该方法。）`WebGet` 特性指示这是一个逻辑检索操作，而 `UriTemplate` 参数指定用于调用此操作的 URL 格式，相对于 Web 服务的基地址。在此示例中，你可以指定以下 URL 来检索 `productID` 为 7 的产品：

```
http://host/service/products/7
```

术语 `host` 和 `service` 表示 Web 服务器的地址和 Web 服务的名称。`UriTemplate` 中花括号内的元素表示作为参数传递给 `GetProduct` 方法的数据。花括号中的标识符必须与参数名称匹配。

- 6. 在 **生成** 菜单上，单击 **生成解决方案** 并验证类库能够无错误地编译。该项目将创建名为 ProductDetailsContracts.dll 的程序集。

现在，你已生成定义 Web 服务数据协议和服务协议的程序集，可以构建 Web 服务本身了。

### 创建 REST Web 服务

- 1. 打开另一个 Visual Studio 或 Visual Web Developer Express 实例。

> **重要** 不要使用创建 SOAP Web 服务时所用的实例，因为此 Visual Studio 副本必须保持运行，以便承载 SOAP Web 服务的开发 Web 服务器保持打开状态。

- 2. 如果你使用的是 Visual Studio 2010 Professional 或 Enterprise，在 **文件** 菜单上，指向 **新建**，然后单击 **网站**。
- 3. 如果你使用的是 Visual Web Developer 2010 Express，在 **文件** 菜单上，单击 **新建网站**。
- 4. 在 **新建网站** 对话框中，单击 **WCF 服务** 模板。在 **位置** 下拉列表框中选择 **文件系统**，并指定你的 **文档** 文件夹下的 `\\Microsoft Press\\Visual CSharp Step By Step\\Chapter 29\\ProductDetailsService` 文件夹，然后单击 **确定**。
- 5. 单击 `C:\\...\\ProductDetailsService\\` 项目。在 **属性** 窗口中，将 **使用动态端口** 属性设置为 **False**，并将 **端口号** 属性设置为 **4600**。

> **注意** 指定与 ProductInformationService Web 服务不同的端口非常重要；否则，两个 Web 服务将发生冲突。

- 6. 在 **网站** 菜单上，单击 **添加引用**。在 **添加引用** 对话框中，单击 **浏览** 选项卡。在工具栏上，单击 **上一级** 按钮，浏览到 **ProductDetails.Contracts\\ProductDetails.Contracts\\bin\\Debug** 文件夹，选择 **ProductDetailsContracts.dll** 程序集，然后单击 **确定**。
- 7. 在 **解决方案资源管理器** 中，如果 **App_Code** 文件夹尚未打开，请将其展开，右键单击 **Service.cs** 文件，然后单击 **重命名**。将文件名更改为 **ProductDetails.cs**。
- 8. 在 **App_Code** 文件夹中，删除文件 **IService.cs**。Web 服务不需要此文件。
- 9. 双击 **ProductDetails.cs** 文件以在 **代码和文本编辑器** 窗口中显示它。
- 10. 将以下 **using** 语句添加到文件顶部的列表中：

```
using System.Data.Linq;
using System.Data.SqlClient;
using ProductDetails.Contracts;
```

- 11. 修改 **Service** 类的定义，将名称更改为 **ProductDetails**，并指定它实现 **IProductDetails** 接口，如下面的粗体所示。从 **ProductDetails** 类中删除 **GetData** 和 **GetDataUsingDataContract** 方法：

```
public class ProductDetails : IProductDetails
{
}
```

- 12. 将下面粗体所示的 **GetProduct** 方法添加到 **ProductDetails** 类：

```
public class ProductDetails : IProductDetails
{
    public Product GetProduct(string productID)
```





{
int ID = Int32.Parse(productID);

SqlConnectionStringBuilder builder =
    new SqlConnectionStringBuilder();
builder.DataSource = @".\\SQLEXPRESS";
builder.InitialCatalog = "Northwind";
builder.IntegratedSecurity = true;
builder.PersistSecurityInfo = true;
new DataContext(builder.ConnectionString);

Product product = (from p in ProductsContext.GetTable<Product>()
                   where p.ProductID == ID
                   select p).First();

return product;
}

产品 ID 作为字符串传递给方法，因此第一条语句将其转换为整数并将结果存储在变量 ID 中。然后代码创建一个连接到 Northwind 数据库的 DataContext 对象。LINQ 查询检索所有具有与 ID 变量中的值匹配的产品 ID 的行。最多应只有一个匹配的产品。通常，您必须遍历 LINQ to SQL 查询的结果以逐个获取每一行，但如果只有一行，则可以使用 First 扩展方法立即检索数据。查询检索的 Product 对象作为方法的结果返回。

下一步是配置 REST Web 服务，以提供 ProductDetailsContract 程序集用于连接数据库的连接字符串，然后指定客户端应用程序可用于与 Web 服务通信的协议和终结点。

## 配置 Web 服务

- 1. 在“解决方案资源管理器”中，双击 Web.config 文件以在“代码和文本编辑器”窗口中显示它。
- 2. 将下一行所示的粗体 <services> 元素及其子元素添加到 <system.serviceModel> 元素中，位于 <behaviors> 元素之前。同时，将也以粗体显示的 <endpointBehaviors> 元素作为 <behaviors> 元素的子元素添加。请注意，必须使用 ProductDetailsContracts 命名空间完全限定提供服务协定的接口名称。

```
<?xml version="1.0"?>
<configuration>
<system.web>
<compilation debug="false" targetFramework="4.0" />
</system.web>
<system.serviceModel>
<services>
<service name="ProductDetails">
    <endpoint address="" binding="webHttpBinding"
        contract="ProductDetailsContracts.IProductDetails"
        behaviorConfiguration="WebBehavior"/>
</service>
</services>
<behaviors>
    <endpointBehaviors>
        <behavior name="WebBehavior">
            <webHttp/>
        </behavior>
    </endpointBehaviors>
    <serviceBehaviors>
        <behavior>
            <!-- To avoid disclosing metadata information, set the value below
            to false and remove the metadata endpoint above before deployment -->
            <serviceMetadata httpGetEnabled="true"/>
            <!-- To receive exception details in faults for debugging purposes, set the value below to true. Set to false before deployment
            to disclosing exception information -->
            <serviceDebug includeExceptionDetailInFaults="false"/>
        </behavior>
    </serviceBehaviors>
</behaviors>
</system.serviceModel>
</configuration>
```

此 Web 服务使用与 ProductInformation Web 服务不同的绑定——webHttpBinding。webHttpBinding 绑定和 WebBehavior 行为指示 Web 服务期望请求按照 REST 样式发送，在 URL 中编码，并且应将响应消息作为纯 XML (POX) 返回。

- 3. 在“解决方案资源管理器”中，双击 Service.svc 文件以在“代码和文本编辑器”窗口中显示它。更新 Service 和 CodeBehind 元素以引用 ProductDetails.cs 文件中的 ProductsDetails 类，如下面粗体所示：

```
<%@ ServiceHost Language="C#" Debug="true" Service="ProductDetails" CodeBehind="~/App_Code/ProductDetails.cs" %>
```

- 4. 在“生成”菜单上，单击“生成网站”。
- 5. 在“解决方案资源管理器”中，右键单击 Service.svc，然后单击“在浏览器中查看”。

Internet Explorer 将显示 ProductDetails 服务的页面。

- 6. 在地址栏中，指定以下 URL 并按 Enter：

```
http://localhost:4600/ProductDetailsService/Service.svc/products/5
```

此 URL 调用 ProductDetails Web 服务中的 GetProduct 方法并指定产品 5。GetProduct 方法从 Northwind 数据库获取产品 5 的数据，并将信息作为 Product 对象返回，序列化为 XML。Internet Explorer 应显示此产品的 XML 表示形式。

![](img/463ad6792591f4a313df4fe3bda5f9d3_741_0.png)

- 7. 关闭 Internet Explorer。

## 使用 ProductDetails REST Web 服务

您已经看到，可以通过在 Web 浏览器中指定适当的 URL 来非常轻松地调用 REST Web 服务。要从应用程序调用 REST Web 服务中的方法，可以构建一个代理类，类似于连接到 SOAP Web 服务的客户端应用程序所使用的代理类。如前所述，Visual Studio 不提供可为 REST Web 服务生成代理类的功能。幸运的是，手动创建一个简单的 REST 代理类并不困难；您可以使用 SOAP 代理类所用的相同泛型 ClientBase 类。

在最后的练习中，您将返回到 ProductClient 应用程序，并添加功能以调用 REST Web 服务中的 GetProduct 方法。

## 从客户端应用程序调用 REST Web 服务

- 1. 返回用于为 REST Web 服务创建服务协定的 Visual Studio 或 Visual C# Express 实例。
- 2. 在“文档”文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 29\\ProductClient 文件夹中打开 ProductClient 解决方案。这是本章前面用于测试 SOAP Web 服务的客户端应用程序。

- 3. 在“项目”菜单上，单击“添加引用”。在“添加引用”对话框中，单击“浏览”选项卡。在工具栏中，单击两次“上一级”按钮，浏览到 ProductDetailsContracts\ProductDetailsContracts\bin\Debug 文件夹，选择 ProductDetailsContracts 程序集，然后单击“确定”。

- 4. 在“项目”菜单上，再次单击“添加引用”。在“添加引用”对话框中，单击“.NET”选项卡。选择 System.Data.Linq 程序集，然后单击“确定”。

- 5. 在“项目”菜单上，单击“添加类”。在“添加新项 - ProductClient”对话框中，在中间窗格中单击“类”模板。在“名称”文本框中，键入 ProductClientProxy.cs，然后单击“添加”。

- 6. 在显示 ProductClientProxy.cs 文件的“代码和文本编辑器”窗口中，将以下 using 语句添加到文件顶部的列表中：

```
using System.ServiceModel;
using ProductDetails.Contracts;
```

- 7. 修改 ProductClientProxy 类的定义，使其继承自泛型 ClientBase 类并实现 IProductDetails 接口。将 IProductDetails 接口指定为 ClientBase 类的类型参数。ProductClientProxy 类应如下面的代码示例所示：

```
class ProductClientProxy : ClientBase<IProductDetails>, IProductDetails
{
}
```

- 8. 将下一行所示的粗体 GetProduct 方法添加到 ProductClientProxy 类中。此方法遵循与本章前面所示的 SOAP 代理相同的模式；它将请求从客户端转发到通信通道。

```
class ProductClientProxy : ClientBase<IProductDetails>, IProductDetails
{
    public Product GetProduct(string productID)
    {
        return this.Channel.GetProduct(productID);
    }
}
```

- 9. 在“设计视图”窗口中显示 ProductClient.xaml 文件。
- 10. 双击“获取产品”按钮，为该按钮生成 getProduct_Click 事件处理程序方法。
- 11. 在“代码和文本编辑器”窗口中，将以下 using 语句添加到 ProductClient.xaml.cs 文件顶部的列表中：

```
using ProductDetails.Contracts;
```

- 12. 在 getProduct_Click 方法中，添加下面粗体所示的代码：

```
private void getProduct_Click(object sender, RoutedEventArgs e)
{
    ProductClientProxy proxy = new ProductClientProxy();
    try
    {
        Product product = proxy.GetProduct(productID.Text);
        productName.Content = product.ProductName;
        supplierID.Content = product.SupplierID.Value;
        categoryID.Content = product.CategoryID.Value;
        quantityPerUnit.Content = product.QuantityPerUnit;
        unitPrice.Content = String.Format("{0:C}", product.UnitPrice.Value);
        unitsInStock.Content = product.UnitsInStock.Value;
        unitsOnOrder.Content = product.UnitsOnOrder.Value;
        reorderLevel.Content = product.ReorderLevel.Value;
        discontinued.IsChecked = product.Discontinued;
    }
    catch (Exception ex)
    {
        MessageBox.Show("Error fetching product details: " + ex.Message,
            "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
    finally
    {
        if (proxy.State == CommunicationState.Faulted)
        {
            proxy.Abort();
        }
        else
        {
            proxy.Close();
        }
    }
}
```

此代码创建 ProductClientProxy 类的实例，并使用它来调用 REST Web 服务中的 GetProduct 方法。返回的 Product 对象中的数据将显示在窗体上的标签中。

- 13. 在“解决方案资源管理器”中，双击 app.config 文件。这是应用程序的配置文件。它是在您在前面的练习中创建 SOAP Web 服务代理时自动生成的。它包含一个 <system.serviceModel> 元素，用于描述 SOAP Web 服务的终结点，包括应用程序应连接到的 URL。

- 14. 找到 <client> 元素，并将此处粗体所示的 <endpoint> 元素添加到现有 <endpoint> 部分上方：

```
<client>
    <endpoint address="http://localhost:4600/ProductDetailsService/Service.svc"
        binding="webHttpBinding" contract="ProductDetailsContracts.IProductDetails"
        behaviorConfiguration="WebBehavior">
</endpoint>
```





```
<endpoint address="http://localhost:4500/ProductInformationService/Service.svc"
 binding="wsHttpBinding" bindingConfiguration="WsHttpBinding_IProductInformation"
 contract="ProductInformationService.IProductInformation"
 name="WsHttpBinding_IProductInformation">
 <identity>
 <usePrincipalName value="YourComputer\YourName" />
 </identity>
 </endpoint>
 </client>
```

- 15. 在闭合 `</client>` 标记后，添加此处以粗体显示的 `<behaviors>` 部分：

```
<client>
   ...
   </client>
   <behaviors>
   <endpointBehaviors>
   <behavior name="WebBehavior">
   <webHttp />
   </behavior>
   </endpointBehaviors>
   </behaviors>
   </client>
```

此代码定义了客户端终结点引用的 WebBehavior 行为。它指定客户端应使用 REST Web 服务所期望的 webHttp 行为连接到 Web 服务。

- 16. 在“调试”菜单上，单击“启动但不调试”。

- 17. 当“产品详细信息”窗体出现时，在“产品 ID”文本框中键入 10；在“数量”文本框中键入 5；然后单击“计算成本”。应显示总成本（155 货币单位）。这验证了 SOAP Web 服务仍在正常工作。

- 18. 单击“获取产品”。Ikura 的详细信息应显示在窗体上的标签中，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_744_0.png)

- 19. 尝试其他产品 ID。请注意，如果指定的产品 ID 不存在，Web 服务将返回“错误请求”异常。

- 20. 完成后关闭“产品详细信息”窗体。

在本章中，你学习了如何使用 Visual Studio 构建两种不同风格的 Web 服务：SOAP 和 REST。你还学习了如何构建可以使用这些不同风格 Web 服务的客户端应用程序。

你现在已完成本书中的所有练习。希望你已精通 C# 语言，并了解如何使用 Visual Studio 2010 构建专业应用程序。然而，这并非故事的结束。你已跨越第一道门槛，但最优秀的 C# 程序员通过持续的经验来学习，而你只有通过构建 C# 应用程序才能获得这种经验。在此过程中，你将发现使用 C# 语言的新方法，以及 Visual Studio 2010 中许多本书未有篇幅介绍的功能。另外，请记住 C# 是一种不断发展的语言。早在 2001 年，当我们编写本书第一版时，C# 引入了构建使用 .NET Framework 1.0 的应用程序所需的语法和语义。2003 年，Visual Studio 和 .NET Framework 1.1 添加了一些增强功能，随后在 2005 年，C# 2.0 问世，支持泛型和 .NET Framework 2.0。C# 3.0 添加了许多功能，例如匿名类型、lambda 表达式，最重要的是 LINQ。而现在，C# 4.0 通过支持命名参数、可选参数、逆变和协变接口以及与动态语言的集成，进一步扩展了该语言。下一版 C# 将带来什么？拭目以待！

## 第 29 章 快速参考

| 要 | 执行操作 |
|---|---|
| 创建 SOAP Web 服务 | 使用 WCF 服务模板。通过创建带有 `ServiceContract` 特性的接口来定义服务协议，该协议指定 Web 服务公开的 Web 方法。为每个方法添加 `OperationContract` 特性。创建实现此接口的类。配置服务以使用 `wsHttpBinding` 绑定。 |
| 创建 REST Web 服务 | 使用 WCF 服务模板。通过创建带有 `ServiceContract` 特性的接口来定义服务协议，该协议指定 Web 服务公开的 Web 方法。为每个方法添加 `OperationContract` 特性和 `WebGet` 特性，后者指定调用该方法的 URI 模板。创建实现此接口的类。配置服务以使用 `webHttpBinding`，并为服务终结点指定 `webHttp` 行为。 |
| 显示 SOAP Web 服务的说明 | 在解决方案资源管理器中右键单击 .svc 文件，然后单击“在浏览器中查看”。Internet Explorer 将运行，转到 Web 服务 URL，并显示描述如何创建可访问 Web 服务的客户端应用程序的页面。单击 WSDL 链接以显示 Web 服务的 WSDL 说明。 |
| 将复杂数据作为 Web 方法参数和返回值传递 | 定义一个用于保存数据的类，并为其添加 DataContract 特性。确保每个数据项可作为公共字段访问，或通过提供 get 和 set 访问的公共属性访问。确保该类具有默认构造函数（可能为空）。 |
| 在客户端应用程序中为 SOAP Web 服务创建代理类 | 在“项目”菜单上，单击“添加服务引用”。在对话框顶部的“地址”文本框中键入 Web 服务的 URL，然后单击“转到”。指定代理类的命名空间，然后单击“确定”。 |
| 在客户端应用程序中为 REST Web 服务创建代理类 | 创建一个继承自 ClientBase 泛型类的类，并将定义服务协议的接口指定为类型参数。实现此接口，并使用从 ClientBase 类继承的 Channel 属性向 Web 服务发送请求。 |
| 调用 Web 方法 | 创建代理类的实例。使用代理类调用 Web 方法。 |

## 附录

### 与动态语言互操作

完成本章后，你将能够：

- 解释动态语言运行库的用途。
- 使用 `dynamic` 关键字引用使用动态语言实现的对象，并对这些对象调用方法。

使用托管语言编写的代码之间的互操作性一直是 Microsoft .NET Framework 从诞生之初的关键特性。其理念是，你可以使用所选语言构建组件，将其编译为程序集，从应用程序引用该程序集，然后从应用程序中的代码访问该组件。你的应用程序可能使用与组件不同的语言构建，但这并不重要。每种托管语言（Visual C#、Visual Basic、Visual C++、Visual F# 等）的编译器都会将使用这些语言编写的代码转换为另一种称为 MSIL（Microsoft 中间语言）的语言。运行应用程序时，.NET Framework 运行时将 MSIL 代码转换为机器指令并运行它们。结果是，.NET Framework 实际上不知道，甚至不关心你最初使用了什么语言。如果你真的想这样做，可以使用 MSIL 而不是 C# 编写应用程序，但这实在太可惜了！

然而，并非所有现代计算机语言都是编译型的。目前使用的解释型脚本语言有大量。在 Microsoft 领域之外出现的最常见的两个示例是 Ruby 和 Python。在早期版本的 .NET Framework 中，将使用此类语言编写的代码纳入托管应用程序从来都不是一件简单的事，结果通常是难以理解和维护的应用程序。.NET Framework 4.0 通过动态语言运行库解决了这个问题，而这正是本简短附录的主题。

> **注意** 本附录假设你熟悉 Ruby 或 Python 之一。它不试图教你这些语言。此外，本附录不包含任何练习。如果你想运行本章中显示的代码，必须从 CodePlex 网站 `http://www.codeplex.com` 下载并安装 IronRuby 或 IronPython 的最新生成版本。IronPython 和 IronRuby 是 Python 和 Ruby 语言的完整实现，包含使其能够实例化在 .NET Framework 中定义的对象的扩展。它们与这些语言的最新开源版本完全兼容，你可以使用它们运行现有的 Python 和 Ruby 脚本，无需进行任何更改。





### 什么是动态语言运行库？

C# 是一种强类型语言。创建变量时，需要指定该变量的类型，只能调用该类型定义的方法和访问其成员。如果尝试调用类型未实现的方法，代码将无法编译。这很好，因为它可以在运行代码之前尽早捕获大量可能的错误。

但是，如果要创建由 Ruby 和 Python 等解释型（而非编译型）语言定义的对象，这种强类型就会成为问题。C# 编译器很难（甚至不可能）验证 C# 代码中访问的任何成员是否实际上存在于这些对象中。此外，如果在 Ruby 或 Python 对象上调用方法，C# 编译器无法检查是否传递了正确数量的参数，以及每个参数是否为适当类型。

还有一个问题。C# 和 .NET Framework 定义的类型在内部表示上与 Ruby 和 Python 使用的类型在很大程度上有所不同。例如，如果调用返回整数的 Ruby 方法，则必须以某种方式将此整数从 Ruby 使用的表示形式转换为 C# 期望的表示形式。如果从 C# 应用程序将整数作为参数传递给 Ruby 方法，也会出现类似问题；整数必须从 C# 表示形式转换为 Ruby 的表示形式。

在格式之间转换数据的过程称为封送处理，这是一个老生常谈的问题，曾经不得不构建调用 COM 组件的应用程序的开发人员对此深有体会。解决方案是使用中间层。在 .NET Framework 4.0 中，这个中间层称为动态语言运行库，或 DLR。

除了在语言之间封送处理数据外，DLR 还提供了使用强类型语言时编译器提供的许多服务。例如，在 Ruby 或 Python 对象上调用方法时，DLR 会检查此方法调用是否有效。

DLR 不绑定到特定的一组语言；它实现了基于语言绑定器的架构，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_748_0.png)

语言绑定器是插入 DLR 的组件，它了解如何在指定语言中调用方法，以及如何在语言期望的格式与 .NET Framework 之间封送处理和反封送处理数据。绑定器还会执行一定量的检查，例如验证对象是否确实公开了正在调用的方法，以及参数和返回类型是否有效。

.NET Framework 4.0 为 IronPython、IronRuby、COM（可用于访问 COM 组件，例如 Microsoft Office 中的组件）和 JScript 以及 .NET Framework 本身提供了绑定器。此外，.NET Framework 4.0 使你能够使用 System.Dynamic 命名空间中的类型和接口为其他语言编写自己的绑定器。（如何执行此操作的详细信息超出了本附录的范围。）另外，IronPython 和 IronRuby 本身可以使用 DLR 访问使用其他技术和语言构建的对象。

DLR 在运行时执行其工作。这意味着通过 DLR 引用的对象的任何类型检查都会推迟到应用程序执行时。如何在 C# 应用程序中指示应以这种方式推迟对象的类型检查？答案在于 dynamic 关键字。

### dynamic 关键字

dynamic 关键字是 C# 4.0 中的新增内容。使用方式与使用类型完全相同。例如，以下语句使用 dynamic 类型创建名为 rubyObject 的变量：

```
dynamic rubyObject;
```

实际上，C# 中并不存在 dynamic 类型。此语句所做的只是创建一个类型为 object 的变量，但将类型检查推迟到运行时。可以向此变量赋值并使用它调用方法。在运行时，DLR 使用相应的绑定器来验证代码、实例化对象和调用方法。DLR 的内部细节可能会更改，因此讨论其工作原理超出了本附录的范围。只需知道，DLR 知道如何调用绑定器来创建对象、调用方法以及封送处理和反封送处理数据。

有一个小注意事项。由于类型检查被推迟到运行时，Visual Studio IntelliSense 无法通过提供动态对象引用公开的成员名称来帮助你。如果尝试调用无效方法或引用动态对象中不存在的字段，则直到运行时才会知道，届时它将引发 RuntimeBinderException 异常。

### 示例：IronPython

以下示例显示名为 CustomerDB.py 的 Python 脚本。此脚本包含四个项目：

- 一个名为 Customer 的类。此类包含三个字段，分别包含客户的 ID、名称和电话号码。构造函数使用作为参数传递的值初始化这些字段。`__str__` 方法将类中的数据格式化为字符串，以便可以输出。

- 一个名为 CustomerDB 的类。此类包含名为 customerDatabase 的字典。storeCustomer 方法将客户添加到此字典中，getCustomer 方法在给定客户 ID 时检索客户。`__str__` 方法遍历字典中的客户并将其格式化为字符串。为简单起见，这些方法均不包含任何形式的错误检查。

- 一个名为 GetNewCustomer 的函数。这是一个工厂方法，使用传入的参数构造 Customer 对象，然后返回此对象。

- 一个名为 GetCustomerDB 的函数。这是另一个工厂方法，构造 CustomerDB 对象并返回它。

```
class Customer:
    def __init__(self, id, name, telephone):
        self.custID = id
        self.custName = name
        self.custTelephone = telephone

    def __str__(self):
        return str.format("ID: {0}\tName: {1}\tTelephone: {2}",
                          self.custID, self.custName, self.custTelephone)
```

```
class CustomerDB:
    def __init__(self):
        self.customerDatabase = {}

    def storeCustomer(self, customer):
        self.customerDatabase[customer.custID] = customer

    def getCustomer(self, id):
        return self.customerDatabase[id]

    def __str__(self):
        list = "Customers\n"
        for id, cust in self.customerDatabase.iteritems():
            list += str.format("{0}", cust) + "\n"
        return list
```

```
def GetNewCustomer(id, name, telephone):
    return Customer(id, name, telephone)
```

```
def GetCustomerDB():
    return CustomerDB()
```

以下代码示例显示一个用于测试这些项目的简单 C# 控制台应用程序。可以在“文档”文件夹下的 \Microsoft Press\Visual CSharp Step By Step\Appendix\PythonInteroperability 文件夹中找到此应用程序。它引用了 IronPython 程序集，这些程序集为 Python 提供语言绑定。这些程序集随 IronPython 下载一起提供，并不属于 .NET Framework 类库。

> 注意 本示例应用程序使用的是图书付印时当前的 IronPython 版本。如果你有更高版本的 IronPython，应使用 IronPython 安装提供的程序集替换此应用程序中对 IronPython 和 Microsoft.Scripting 程序集的引用。

Python 类的静态 CreateRuntime 方法创建 Python 运行时的实例。Python 运行时的 UseFile 方法打开包含 Python 代码的脚本，并使该脚本中的项目可访问。

> 注意 在此示例中，脚本 CustomerDB.py 位于 Appendix 文件夹中，但可执行文件是在 Appendix\PythonInteroperability\PythonInteroperability\bin\Debug 文件夹下生成的，这解释了传递给 UseFile 方法的参数中所示的 CustomerDB.py 脚本路径。

在此代码中，请注意 pythonCustomer 和 pythonCustomerDB 变量引用 Python 类型，因此将其声明为 dynamic。用于调用 GetNewCustomer 和 GetCustomerDB 函数的 python 变量也声明为 dynamic。实际上，UseFile 方法返回的类型是 Microsoft.Scripting.Hosting.ScriptScope 对象。但是，如果使用 ScriptScope 类型声明 python 变量，代码将无法生成，因为编译器（完全正确地）发现 ScriptScope 类型不包含 GetNewCustomer 和 GetCustomerDB 方法的定义。指定 dynamic 会导致编译器将其检查推迟到运行时的 DLR，此时 python 变量引用 Python 脚本的实例，该实例确实包含这些函数。

代码调用 GetNewCustomer Python 函数来创建带有 Fred 详细信息的新 Customer 对象。然后调用 GetCustomerDB 来创建 CustomerDB 对象，并调用 storeCustomer 方法将 Fred 添加到 CustomerDB 对象中的字典。代码为名为 Sid 的客户创建另一个 Customer 对象，并将此客户也添加到 CustomerDB 对象中。最后，代码显示 CustomerDB 对象。Console.WriteLine 方法期望 CustomerDB 对象的字符串表示形式。





因此，Python 运行时调用 __str__ 方法来生成此表示形式，WriteLine 语句显示在 Python 字典中找到的客户列表。

```csharp
using System;
using IronPython.Hosting;

namespace PythonInteroperability
{
    class Program
    {
        static void Main(String[] args)
        {
            // Creating IronPython objects
            Console.WriteLine("Testing Python");
            dynamic pythonRuntime = Python.CreateRuntime();
            Python.CreateRuntime().UseFile(@"...\\...\\...\\CustomerDB.py");
            dynamic pythonCustomer = python.GetNewCustomer(100, "Fred", "888");
            dynamic pythonCustomerDB = python.GetCustomerDB();
            pythonCustomerDB.storeCustomer(pythonCustomer);
            pythonCustomer = python.GetNewCustomer(101, "Sid", "999");
            pythonCustomerDB.storeCustomer(pythonCustomer);
            Console.WriteLine("{0}", pythonCustomerDB);
        }
    }
}
```

![](img/463ad6792591f4a313df4fe3bda5f9d3_752_0.png)

### 示例：IronRuby

为完整起见，以下代码展示了一个名为 CustomerDB.rb 的 Ruby 脚本，其中包含的类和函数具有与先前演示的 Python 脚本中类似的功能。

> 注意 Ruby 类中的 to_s 方法返回对象的字符串表示形式，就像 Python 类中的 __str__ 方法一样。

```ruby
class Customer
  attr_reader :custID
  attr_accessor :custName
  attr_accessor :custTelephone

  def initialize(id, name, telephone)
    @custID = id
    @custName = name
    @custTelephone = telephone
  end

  def to_s
    return "ID: #{@custID}\tName: #{@custName}\tTelephone: #{@custTelephone}"
  end
end

class CustomerDB
  attr_reader :customerDatabase

  def initialize
    @customerDatabase = {}
  end

  def storeCustomer(customer)
    @customerDatabase[customer.custID] = customer
  end

  def getCustomer(id)
    return CustomerDatabase[id]
  end

  def to_s
    list = "Customers\n"
    @customerDatabase.each {
      |key, value|
      list = list + "#{value}" + "\n"
    }
    return list
  end
end

def GetNewCustomer(id, name, telephone)
  return Customer.new(id, name, telephone)
end

def GetCustomerDB
  return CustomerDB.new
end
```

以下 C# 程序使用此 Ruby 脚本创建两个 Customer 对象，将它们存储在 CustomerDB 对象中，然后打印 CustomerDB 对象的内容。它以与前一节中描述的 Python 互操作性应用程序相同的方式运行，并使用 dynamic 类型来定义 Ruby 脚本和 Ruby 对象的变量。你可以在文档文件夹下的 \\Microsoft Press\\Visual CSharp Step By Step\\Appendix\\RubyInteroperability 文件夹中找到此应用程序。它引用了 IronRuby 程序集，这些程序集为 Ruby 提供语言绑定。这些程序集是 IronRuby 下载的一部分。

> 注意 此示例应用程序使用的是图书付印时当前的 IronRuby 版本。如果你拥有较新的 IronRuby 生成版本，应将此应用程序中对 IronRuby、IronRuby.Libraries 和 Microsoft.Scripting 程序集的引用替换为 IronRuby 安装中提供的程序集。

```csharp
using System;
using IronRuby;

namespace RubyInteroperability
{
    class Program
    {
        static void Main(string[] args)
        {
            // Creating IronRuby objects
            Console.WriteLine("Testing Ruby");
            dynamic ruby = Ruby.CreateRuntime().UseFile(@"...\\...\\CustomerDB.rb");
            dynamic rubyCustomer = ruby.GetNewCustomer(100, "Fred", "888");
            dynamic rubyCustomerDB = ruby.GetCustomerDB();
            rubyCustomerDB.storeCustomer(rubyCustomer);
            rubyCustomer = ruby.GetNewCustomer(101, "Sid", "999");
            rubyCustomerDB.storeCustomer(rubyCustomer);
            Console.WriteLine("{0}", rubyCustomerDB);
            Console.WriteLine();
        }
    }
}
```

以下图像显示了此程序的输出：

![](img/463ad6792591f4a313df4fe3bda5f9d3_755_0.png)

### 摘要

本附录简要介绍了如何使用 DLR 将用 Ruby 和 Python 等脚本语言编写的代码集成到 C# 应用程序中。DLR 提供了一个可扩展模型，可支持任何带有绑定器的语言或技术。你可以使用 System.Dynamic 命名空间中的类型编写绑定器。

C# 语言包含 dynamic 类型。当你将变量声明为 dynamic 时，C# 会对此变量禁用类型检查。DLR 在运行时执行类型检查，分发方法调用，并封送数据。

## 索引

### 符号

- += 复合赋值运算符，92, 332, 344
- ++ 复合赋值运算符，92, 331, 343
- ? 修饰符，15, 171, 174
- -- 运算符，47, 92
- *= 运算符，36, 170
- *= 运算符，92
- /= 运算符，92
- %= 运算符，37, 92
- ++ 运算符，43, 425

### A

- About Box 窗口模板，488
- 关于事件方法，488-489
- 抽象类，232, 253, 269-271
  - 创建，272-274, 277
  - abstract 关键字，270, 276, 277
  - 抽象方法，270-271, 277
- 访问，protected，242
- 访问字段和方法，132-133
  - 属性的，301
- 菜单项的访问键，480
- 访问器，get 和 set，298
- Action 委托，604-605
  - 创建，508
  - 调用，632
- Action 类型，630
- Add Click 方法，472
- AddCount 方法，664
- AddCount 属性，496
- 加法运算符，36
  - 优先级，41, 77
- Add 方法，208, 214, 217, 587
- <添加新事件> 命令，476
- AddObject 方法，596
- AddParticipant 方法，666
- addValues 方法，50, 52
- 添加窗口命令，457
- 管理员权限，用于练习，535-537
- ADO.NET，535
  - 使用它连接数据库，564
  - LINQ to SQL 和，549
  - 使用它查询数据库，535-548, 561
- ADO.NET 类库，535
- ADO.NET 实体数据模型，566, 569, 596
- ADO.NET 实体框架，566-583
- AggregateException 类，642-644
  - Handle 方法，642
- AggregateException 异常，647
- AggregateException 处理程序，642-644
- 控件的锚点，447-448
- AND (&) 运算符，316
- 匿名类，147-148
- 匿名方法，341
- 数组中的匿名类型，194-195
- API，300
- App.config 应用程序配置文件，8, 573
  - 连接字符串，存储在其中，572, 573
- ApplicationException 异常，517
- Application 对象，457
- 应用程序编程接口，330
- 应用程序生成，26
  - 其中的多任务处理，602-628
  - 其中的并行化，603
  - 响应能力，498-507
  - 运行，26
- Application.xml.cs 文件，24
- App.xml 文件，其中的代码，24
- ArgumentException 类，220
- ArgumentOutOfRangeException 异常，205, 225
- 参数，51
- ArgumentOutOfRangeException 类，121
- 方法中的参数，52
  - 修改，159-162
  - 命名的，与之存在歧义，66-71
  - 省略，66
  - 传递到方法，159
  - 位置的，66
- 算术运算，36-43
  - 结果类型，37
- 算术运算符，checked 和 unchecked，119
  - 优先级，41-42
  - 使用，38-41
- 数组参数，220-226
- 访问数组元素，195, 218
  - 类型，192
- 数组索引，195, 218
  - 用于它们的整数类型，201
- 数组初始化，197-198
  - 创建，192-193, 218
- ArrayList 类，208-209, 217
  - 其中的元素数量，209
- 数组，191-206
  - 关联数组，212
  - 纸牌游戏应用程序，199-206
  - 其中的单元格，198
  - 与集合相比，214
  - 协变，197-198
  - 隐式类型，194-195
  - 初始化其中的元素，218
  - 插入元素，208
  - int 变量的数组，207
  - 遍历，195-197, 218
  - 数组，212, 213
  - 其中的键长度，218
  - 多维数组，198-199
  - 对象的数组，207
  - params 数组，219-220
  - 从中移除元素，208
  - 调整大小，208
  - 大小，192-193
  - 零长度数组，223
- 声明数组变量，191-192, 218
  - 初始化，193-194
  - 命名约定，192
- as 运算符，169, 236
- AsOrdered 方法，655
- AsParallel 方法，650, 681
  - 指定，652
- 程序集，361
  - 定义，16
  - 命名空间和，16
  - 用途，8





## A

- AssemblyInfo.cs 文件
- 程序集运算符 (=)，31, 74, 91
  - 优先级和结合性，42, 77
- 赋值运算符
  - 复合，91–98
- 赋值语句，91
  - 用于明显的类，148
- Attribute 特性，555
- 关联数组，212
- 结合性，42
  - 赋值运算符的，42
  - 布尔运算符的，76–77
- 星号 (*) 运算符，36
- at (@) 符号，542
- 特性，类，523
- 自动属性，307, 310

## B

- 后台线程
  - 对控件的访问，508
  - 向其中复制数据，502–504
  - 用于长时间运行的操作，499–502
  - 在其上执行操作，508
- BackgroundWorker 类，504
- 反斜杠 (\)，88
- Barrier 类，666–667
  - Barrier 构造函数，为其指定委托，667
- Barrier 对象，681
- 调用基类构造函数，234–235, 251
- 基类，232–234。另请参阅 继承
  - 作为受保护类使用，271–272, 277
  - 其受保护类成员，242
- base 关键字，234, 239
- BeginInvoke 方法，630
- BellRingers 项目，444–476
  - 应用程序 GUI，444
- 二元运算符，419
- 二叉树
  - 使用泛型，361
  - 创建泛型类，371
  - 数据，358
  - 枚举器，383
  - IComparable 接口，362
  - 插入节点，362
  - 节点，358
  - 排序数据，359
  - 子树，358
  - 理论，358
  - TreeEnumerator 类，383
  - 遍历，384
- 绑定
  - 元素，384
  - 将 BindingExpression 控件属性与控件属性绑定，513
- BindingExpression 类
  - HasError 属性，529–530, 532
  - UpdateSource 方法，529
- BindingExpression 对象，532
  - 创建，529
- Binding 对象，526
  - BindingExpression 类 GetBinding 方法，526
- 绑定路径，519
- 绑定源，518
  - 指定，531, 577
- BindingValidationRules 元素，532
  - 子元素，516
- Binding.ValidationRule，13
- Block_Hole 方法，223
- BlockingCollection<T> 类，669
- BlockingCollection<T> 对象，670
- 同步原语的阻塞机制，663–665
- 语句块，78–79
- 花括号，在 98, 78–79
- bool 数据类型，32, 74
- 布尔表达式
  - 创建，89
  - 声明，73–74
  - 在 if 语句中，78
  - 在 while 语句中，93
- 布尔运算符，74–77
  - 优先级和结合性，76–77
  - 短路，76
- 布尔变量，声明，89
- bool 关键字，89
- 绑定对象，对其的引用，526
- 绑定属性，其 BindingExpression 对象，532

- 装箱，165–166
- 花括号
  - 在类定义中，130
  - 用于分组语句，78–79, 93, 98
- 断点图标，103
- break 语句，85
  - 用于跳出循环，99
  - 防止贯穿，86
  - 在 switch 语句中，87
- 生成解决方案命令，11, 12
- ButtonBase 类，345
- Button 类，345
- 按钮控件
  - 添加，21
  - 固定，447
  - Click 事件处理程序，471–474
  - 鼠标悬停行为，456–457
  - Width 和 Height 属性，449
- Button.Resources 属性，451–452

## C

- C#
  - 区分大小写，9
  - COM 互操作性，64
  - 编译代码，11
  - 与 IntelliSense，9
  - 布局样式，28
  - 匹配的字符对，10
  - 在 .NET 中的作用，3
- calculateClick 方法，52–53
- 注册回调方法，344
- camelCase，30, 133
  - 用于方法名，48
- CanBeNull 参数，550
- 已取消任务状态，638, 641
- CancelEventArgs 类，475
- 取消，632–645
  - PLINQ 查询的取消，656
  - 同步原语与，668
- CancellationToken 对象，633
  - 指定，643, 656
- ThrowIfCancellationRequested 方法，640–641
- 取消令牌，633
  - 创建，633–634
  - 检查，641
  - 取消令牌（续）
    - 指定，668, 681
    - 用于等待操作，668
  - CancellationTokenSource 对象
    - Cancel 方法，668
- 级联 if 语句，79–80
- case
  - 在标识符名称中使用，30
- case 关键字，85
- case 标签，85
  - 与贯穿，86
  - 使用规则，86
- 强制转换数据，167–171, 175
- catch 处理程序，110
  - 多个，112–113
  - 执行顺序，114
  - 语法，111
  - 抛出，117, 126
- catch 块，110
- 数组中的单元格，198
- 更改数据源对话框，569–570
- 更改跟踪，584
- 字符代码，102
- 字符
  - 读取字符流，95
- char 数据类型，32, 542
- 复选框控件，458
  - 添加，460
  - 初始化，476
  - IsChecked 属性，473
- 检查表达式，119–120
- checked 关键字，126
- 检查语句，118
- CheckBox 数据源对话框，568–570
- Circle 类，130–131
- 循环字段，143–144
- C# 关键字。另请参阅 关键字
  - IntelliSense 列表中的，9
  - .NET 等效项，179
- Class 特性，445
- 类，129
  - 抽象，232, 269–274
  - 字段和方法的可访问性，132–142
  - 命名约定，147–148
  - 在程序集中，16
  - 特性，523
  - 基类，232–234
  - 类体，131
  - 分类与，129–130
  - 集合类，206–217, 668–670
  - 构造函数，133–134。另请参阅 构造函数
  - 声明，149
  - 定义，130–132
  - 已定义的类，232–234
  - 泛型类，在，130
  - 泛型类，358–370
  - 从接口继承，255–256
  - 分配其实例，131
  - 接口，实现，261–266
  - 方法关键字组合，276
  - 方法，具有实体，513–515
  - 具有多个接口，257
  - 命名约定，133
  - 新建，添加，243
  - 部分类，136
  - 通过接口引用，256–257
  - 密封类，232, 271–277
  - 静态类，144–145
  - 与结构体相比，181–182, 188–190
  - 测试，266–269
- 定义类层次结构，242–247
- 分类，129–130
  - 继承与，231–232
- class 关键字，130, 149
- 类库，361
- 类成员下拉列表框，34
- 类方法，144
- 定义类作用域，54–55
- 复制类类型，151–156
- clear_Click 方法，471
- clearName_Click 方法，471
- Click 事件处理程序，471–474
  - 用于菜单项，485–487
- Click 事件，245
- 客户端代码，185
- Closing 事件处理程序，474–476
- CLS（公共语言规范），30
- 代码。另请参阅 执行流
  - 已编译，8, 14
  - 编译，11
- 计算密集型，621–623
- 错误处理，分离，110
- 异常安全，289–292
- 重构，60, 270
- 尝试，110–117
- 在 WPF 窗体中查看，476
- 颜色和文本编辑器窗格，7 键，29
- 代码重复，269–270
- 代码视图，17
- 集合类，206–217
  - ArrayList 类，208–209
  - 纸牌游戏实现，214–217
  - Queue 类，210
  - SortedList 类，213
  - Stack 类，210–211
  - 线程安全，668–670
- 集合编辑器：项目对话框，480, 481
- 集合初始化器，214
- 集合与数组相比，214
- 计算行数，406
- 可枚举，381
- 枚举元素，381–389
- GetEnumerator 方法，382
- IEnumerable 接口，382
  - 遍历，218, 650–655
- 迭代器，389
- join 运算符，407
- 限定其中的项数，669–670
- 其中的项数，218
- 生产者和消费者，669
- 线程安全，678–679
- 无序项的，669
- Collect 方法，283
- Columns 枚举，268
- Column 特性，550, 564
- 组合框控件，458
  - 添加，460
- ComboBox 控件，476
- Command 类，542
- Command 对象，542
- 打开命令提示符窗口，538
- CommandText 属性，542, 564

- 注释掉一段代码，414
- 注释，11
  - 多行注释，11
- 常用对话框，495–498
  - 模态，496
  - SaveFileDialog 类，495–498
- 公共语言规范 (CLS)，30
- Compare 方法，84, 377
- CompareTo 方法，362
- 比较字符串，378
- 比较两个对象，377
- 已编译代码，14
  - 对其的引用，8
- 编译器
  - 编译器选项，11
  - 方法调用解析，66–71, 226–228
- 编译器错误，12–13
- 编译代码，11, 14
- 复数，428
- Complex 对象，432
- 组件对象模型 (COM) 与 C# 互操作性，64
- ComponentType 类，691
- 复合加法运算符，108
- 复合赋值运算符，91–92, 424
- 复合减法运算符，108
- 计算机内存。另请参阅 内存
- 并发模式属性，585
- ConcurrentBag<T> 类，669, 678–679
  - 开销，679
- ConcurrentDictionary<TKey, TValue> 类，669
- 并发命令式数据访问，656–680
- ConcurrentQueue<T> 类，669
- ConcurrentStack<T> 类，669
- 并发编程
  - 同步对资源的访问，659
- 不可预测的性能，656–659
- 并发线程，600。另请参阅 多任务; 线程
- 条件 AND 运算符，优先级和结合性，77
- 条件逻辑运算符，75
  - 短路，76
- 条件 OR 运算符，优先级，77
  - 结合性，77
- Connection 属性，539
- 连接池，547
- 连接属性对话框，569–570
- Connection 属性，564
- ConnectionString 属性，540, 564
- 连接字符串，559, 562, 564
  - 构建，540
  - 用于 DataContext 构造函数，551–552
  - 存储，572
- 控制台应用程序图标，5, 6
- 控制台应用程序
  - 其中的程序集引用，16
  - 创建，8–14, 26
  - 定义，3
  - Visual Studio 创建的文件，8–9
- 控制台应用程序模板，7
- Console 类，9
- Console.WriteLine 方法，186, 219, 224
  - 调用，137–138
- Console.Write 方法，58
- const 关键字，144
- 构造，与泛型，358
- 受约束类型，357
- 构造函数约束，134
  - 基类构造函数，234–235
  - 调用，149
  - 声明，149
  - 默认，133–134, 135
  - 定义，23
  - 使用其初始化字段，139
  - 使用其初始化对象，279
  - 初始化顺序，135
  - 重载，134–135
  - 私有，134
  - 其中的快捷菜单代码，493–494
  - 用于结构体，183, 185
  - 编写，137–140
- 消费者，669
- Content 属性，20, 459, 469
- ContextMenu 元素，491
  - 添加，508
- ContextMenu 属性，494
- 上下文菜单。另请参阅 快捷菜单
- 通知
- 上下文，606–608, 645, 646
- 继续按钮 (调试工具栏)，63
- continue 语句，100
- ContinueWith 方法，606, 645, 646
- 逆变，377
- Control 类 Setter 元素，456
- 控件
  - 添加到窗体，459–461, 476
  - 对齐，460
  - 对齐指示器，21
  - 锚点，447
  - Content 属性，469
  - 显示，40
  - 焦点、验证和，509, 518, 527
  - IsEnabled 属性，476
  - 其标记属性，461–464
  - Name 属性，452
  - 属性，修改，20
  - 属性，设置，449, 476
  - 从窗体中移除，459
  - 重新定位，19
  - 重置为默认值，466–470
  - 调整大小，21
  - Resize 元素，452
  - 样式，451–457, 464–466
  - TargetType 特性，454–456
  - 文本属性，457
  - 其 ToolTip 属性，532
- WPF 控件，458–459
  - Z 顺序，451
- 转换运算符，434, 435
  - 编写，437
- Convert 类，523, 524
- 转换方法，578
  - 创建，523–525
  - 用于数据绑定，522
- 转换器方法，522–523
  - 创建，523–525
- Convert 方法，578





## 协作式取消, 632-637
## 复制和值类型引用变量, 189
## 结构变量, 187
## Copy 方法, 198
## CopyTo 方法, 197
## CopyToArray 项目, 681
## Count 方法, 403
## Count 属性, 209, 218
## 协变, 376
## 协变接口, 375
## C# 项目文件, 8
## CreateDatabase 方法, 551
## 已创建任务状态, 638
## CREATE TABLE 语句, 549
## CreateXmlReader 方法, 509, 546
## 交叉检查数据, 509-510
## 跨平台互操作性, 685
## C# 源文件 (Program.cs), 8
## .csproj 后缀, 33
## CurrentCount 属性, 663
## 游标 (当前行集), 544
## 悬空引用, 282
## 数据
- 聚合, 401
- 计算行数, 406
- Count 方法, 403
- Distinct 方法, 406
- 封装, 130
- 筛选, 400
- GroupBy 方法, 402
- GroupJoin 方法, 401
- group 运算符, 406
- 连接, 404
- 锁定, 659-661
- Max 方法, 403
- Min 方法, 403
- OrderBy, 402
- OrderByDescending, 402
- orderby 运算符, 406
- 查询, 395-417
- select, 398
- ThenByDescending, 402
- 验证, 509-532
- 访问
  - 并发命令式, 656-680
  - 线程安全, 670-682

## 数据库应用程序
- 数据绑定, 建立, 579-582
- 检索信息, 579-582
- 用户界面, 574-579

## 数据库连接
- 关闭, 545-547, 553
- 连接池, 547
- 创建, 569-570
- 逻辑, 572
- 打开, 540

## 数据库查询
- ADO.NET 用于, 564
- 定义, 557-558
- 立即求值, 553-554
- 遍历, 552
- LINQ to Entities 用于, 582-583
- LINQ to SQL 用于, 564

## 数据库
- 访问错误, 539
- 添加和删除数据, 587-594, 596
- 并发连接, 547
- 连接到, 538-540, 564
- 数据映射, 558
- 数据类型映射, 550
- 断开连接, 545-547
- 实体数据模型, 565
- 获取和显示数据, 543-544, 551-553
- 授予访问权限, 567-568
- 锁定的数据, 544
- 映射层, 565
- 新建, 创建, 531
- 空值, 547, 550, 564
- 提示用户提供信息, 541-543, 562
- 查询, 541-543
- 查询, 使用 ADO.NET, 535-548
- 查询, 使用 LINQ to SQL, 549-564
- 参照完整性错误, 588
- 保存更改, 584-586, 594-596
- 保存用户信息, 562
- 更新数据, 583-596
- Windows 身份验证访问, 540, 541

## 数据库表
- Column 特性, 550
- 删除行, 588, 596
- 实体类, 之间的关系, 551-552
- 实体数据模型, 567-572
- 连接, 554-558
- 多对一关系, 555-556
- 修改信息, 596
- 新建, 创建, 551
- 空值, 550
- 一对多关系, 556-558
- 主键, 550
- 检索数据, 579-582
- 检索多行, 553
- Table 特性, 550
- 列的基础类型, 550

## 数据绑定
- 将控件属性绑定到控件属性, 513, 525-526, 531
- 将控件属性绑定到业务对象, 531
- 将控件绑定到类属性, 515
- 绑定源, 518, 531
- 将 WPF 控件绑定到数据源, 580
- 转换器类, 522-525
- Entity Framework, 与...一起使用, 579-582
- 外部数据, 使用...更新, 583-584
- 使用...获取和显示数据, 579-583
- 使用...修改数据, 583-596
- 用于验证, 511-527

## DataContext 类, 551-552
- 使用...访问数据库表, 562-564
- 自定义, 539-560
- DataContext 项目, 551-553
  - 创建, 564
- DataContext 属性, 577, 596
  - 父控件的, 580

## DataContract 特性, 691
## DataLoadOptions 类
- LoadWith 方法, 558
## DataMember 特性, 691
## 数据提供程序, 535-536
## 数据集, 分区, 650
## 数据源, 连接, 654
## DataTemplate, 576
## 数据类型
- Boolean 数据类型, 32, 74
- Char 数据类型, 32, 542
- 数据类型映射, 550
- DateTime 数据类型, 81, 84
- decimal 数据类型, 31
- double 数据类型, 31
- 枚举的, 176
- float 数据类型, 31
- IntelliSense 列表, 9
- long 数据类型, 31
- 运算符和, 37-38
- 原始数据类型, 31-36, 86, 118
- Queue 数据类型, 354
- 线程安全, 678
## 数据验证, 509-532
## DateCompare 方法, 81, 82
## DatePicker 控件
- 添加, 460
- 默认快捷菜单, 492
- 数据绑定, 80-83, 84
## DateTime 数据类型, 81, 84
## DateTimePicker 控件, 458
- SelectedDate 属性, 81
## DbType 参数, 550
## Debug 文件夹, 13
## 调试器
- 逐句执行方法, 61-63
- 监视, 检查值, 62-63
## 调试工具栏, 61
## 显示, 61, 72
## decimal 数据类型, 31
## 声明语句, 30-31
## 递减运算符, 425
## -- 运算符, 44
## + 运算符, 92
## 默认构造函数, 133-135
- 在结构中, 144
- 结构和, 181, 184-185
- 编写, 138
## DefaultExt 属性, 496
## default 关键字, 85
## 延迟提取, 553-554, 558-559
## 定义运算符对, 426
## 定义赋值规则, 32
## Delegate 类, 506
## 委托, 329
- 优点, 332
- 附加到事件, 345
- 异步调用, 342
- 同步调用, 331
- 定义, 331
- DoWorkEventHandler 委托, 504
- 使用单个特定方法初始化, 331
- 调用, 332
- Lambda 表达式, 338
- 匹配形状, 331
- 使用场景, 330
- 使用, 333
## DelegateObject 方法, 589, 596
## 委派, 88
## Dequeue 方法, 354
## 派生类, 232-234. 另请参阅 继承
- 调用基类构造函数, 234-235, 251
- 创建, 251
## 反序列化, 591
## 设计视图, 17
## Desktop 文件夹, 19
- 缓存的图像, 579
- 在其中工作, 19-22
- WPF 窗体, 44
## 桌面应用程序
- 多任务, 602-628
## 析构函数, 292
- 调用, 292
- 从中调用 Dispose 方法, 288-289
- 建议, 284
- 执行时机, 283
- 编写, 280-282, 292
## detach.sql 脚本, 567
## 对话框, 常见, 495-498
## 字典, 创建, 669
## Dictionary 类, 356
## 字典类, 212, 213
## Dictionary<TKey, TValue> 集合类
- 线程安全版本, 669
## Dispatcher.Invoke 方法, 632
## Dispatcher 对象, 505-507
- Invoke 方法, 506
- 响应能力, 使用...改进, 629, 631-632
## DispatcherPriority 枚举, 507, 631
## 处置方法, 285
- 异常安全, 285-286, 289-292
- 编写, 292
## Dispatcher 对象, 287
- 从析构函数中调用, 288-289
## Distinct 方法, 406
## DivideByZeroException 异常, 123
## 除法运算符, 36
- 优先级, 41
## .dll 文件扩展名, 16
## DockPanel 控件, 添加, 479, 508
## 记录代码, 11
## 文档大纲窗口, 39-40
## 文档, 定义, 477
## Documents 文件夹, 6
## do 语句, 99-108
- 逐句执行, 103-107
- 语法, 99
## 点运算符, 134
## 点语法 (.), 280
## double 数据类型, 31
## double.Parse 方法, 58
## 双引号 ("), 88
## DoWork 事件, 订阅, 504
## DoWorkEventHandler 委托, 504
## 绘图
- MouseLeftButtonDown 方法, 267
- DrawingCanvas, MouseRightButtonDown 方法, 268
- DrawingPadWindow 类, 267
- 绘图项目, 260-262
## 双核处理器, 602
## 代码重复, 269-270
## DynamicResource 关键字, 454
## ElementName 标记, 531
## else 关键字, 77, 78
## 封装
- 黄金法则, 296
- 公共字段, 297
- 违反, 242
## Enqueue 方法, 354
## 企业服务, 684
## EnterReadLock 方法, 665
## EnterWriteLock 方法, 665
## 实体
- 添加, 587
- 删除, 588
- 建模, 129
## 实体类
- 代码, 572
- 使用 Entity Framework 创建, 596
- 框架, 596
- 数据库表, 之间的关系, 551-552
- 删除, 549-551, 560-562, 564
- EntityCollection<TEntity> Property 属性, 577
- 生成, 571
- 从...继承, 572
- 修改属性, 571-572
- 命名约定, 556
- 表和关系, 在..., 554-555
- EntityCollection<TEntity> Property 属性, 577, 580
## 实体数据模型, 565
- 生成, 568-572
- 实体数据模型向导, 569-571
## Entity Framework
- 使用...添加和删除数据, 587-588, 596
- 应用程序用户界面, 创建, 574-579
- 数据绑定, 使用...进行, 566-583
- 实体类, 创建, 596
- 获取和显示数据, 579-582
- LoadProperty<T> 方法, 581
- 映射层和, 565
- 操作和并发, 584-585
- 使用...从表中检索数据, 581
- 使用...更新数据, 583-596
## EntityObject 类 ConcurrencyMode 属性, 585
## 实体对象
- 将控件属性绑定到, 566-583
- 从...显示数据, 596
- 修改, 583
## EntityRef<TEntity> 类型, 555-556
## EntitySet<TEntity> 类型, 556
## EntityState<TEntity> 类型, 555-556
## 可枚举集合, 381
## 枚举集合, 381
## 枚举, 173-178
- 转换为字符串, 522
- 声明, 173-174, 176-178, 190
- 整数值, 175
- 文字名称, 174
- 文字值, 175
- 可空版本, 174
- 语法, 173-174
- 基础类型, 176
- 使用, 174-175
## 枚举变量, 174
- 赋值, 190
- 转换为字符串, 174
- 声明, 190
- 数学运算, 177-178
## 枚举器对象, 382
## 枚举器
- Current 属性, 382
- 迭代器, 388
- 手动实现, 383
- MoveNext 方法, 382
- Reset 方法, 382
- yield 关键字, 380
## enum 类型, 173-190
## 相等 (==) 运算符, 74
- 优先级和结合性, 77
## Equal 方法, 431
## 等号 (=) 运算符, 42. 另请参阅 赋值运算符 (=)
## Error 方法, 432
## 错误信息, 显示, 518-519, 532
## 错误列表窗口, 12
## 错误
- 处理, 109
- 异常。另请参阅 异常
- 标记, 12
- 文本描述, 111
## errorStyle 样式, 525
## 转义字符 (\), 88
## EventArgs 参数, 346
## 事件处理程序
- 关于事件, 488
- Closing 事件, 474-476
- 菜单操作, 508
- 长时间运行, 模拟, 对于新事件, 485-486
- 保存事件, 487-488
- 测试, 489-490
- 在 WPF 应用程序中, 470-476
## 事件方法, 471
- 菜单项, 508
- 命名, 472
- 移除, 472
- 编写, 476
## eventArgs 参数, 344
- 附加委托, 345
- 声明, 342
- EventArgs 参数, 346
- 处理菜单事件, 484-491
- null 检查, 344
- 引发, 344
- sender 参数, 346
- 源, 342
- 订阅, 342
- 订阅, 343
- 与触发器相比, 456
- 取消订阅, 344
- 使用单个方法, 346
- 等待, 661, 681
- WPF 用户界面, 345
## 事件源, 342
## Example 类, 289
## 示例代码, 109-110
- 任务, 641-644
## 异常继承层次结构, 113
- 捕获, 126, 121
## 异常对象, 121
## 检查, 111-112, 642-643
## 异常, 109
- AggregateException 类, 647
- ApplicationException 异常, 517
- ArgumentException 异常, 205, 225
- 捕获, 110-117, 126
- 捕获所有, 123, 124, 126
- DivideByZeroException 异常, 123
- 检查, 111-112




异常（续）
执行流和，111, 113, 124
FormatException异常，110, 111
处理程序执行顺序，114
处理，110
继承层次结构，113
InvalidCastException异常，167
InvalidOperationException异常，122, 501, 553
NotImplementedException异常，202, 263
NullReferenceException异常，344
OperationCanceledException异常，641, 648
OperationCanceledException特定的并发异常，586, 587
OutOfMemoryException异常，164, 199
OverflowException异常，111, 118, 120
SqlExceptions异常，539–540, 563
抛出，121–126
未处理的异常，111–112, 115, 124–125
UpdateException异常，验证规则，检测，516–519
查看导致的代码，116
异常安全代码，289–292
ExceptionHandlingRule元素，516
独占锁，661
ExecuteReader方法，543 调用，564 重载，548
执行多任务，602–628
并行处理，600–601, 608–617, 676–678
单线程，599
执行流，异常和，111, 113, 124
Exit命令，Click事件处理程序用于，486
ExitReadLock方法，665
ExitWriteLock方法，665

表达式，比较值的，89
可扩展应用程序标记语言 (XAML)，19–20, 445
构建可扩展编程框架，253
扩展方法，247–251
创建，248–250
Single方法，553
语法，248
提取方法命令，60

## F

F5键，63
F10键，62
F11键，62
故障。另请参阅错误；异常
false关键字，停止，86
故障任务状态，638, 641
提取，543–545
- 延迟，553–554, 558
- 立即，558
- 与SqlDataReader对象，564
字段，54–55, 129
- 确定性，131
- 继承，234–235
- 初始化，133, 139, 140
- 命名约定，133
- 共享字段，143–144
- 静态和非静态，143–144
FileInfo类，94
- OpenText方法，95
fileName参数，500
FileName属性，496
文件。另请参阅程序集；命名空间
- 关闭，96
终结，284
- 顺序，283, 284
Finalize方法，编译器生成，282
finally块，124–126
- 数据库连接关闭语句在其中，545
- 处置方法在其中，285–286
firehose游标，542
先进先出 (FIFO) 机制，210
float数据类型，31

浮点运算，119
控件焦点，验证和，509, 518, 527
FontFamily属性，457
FontSize属性，20, 457
FontWeight属性，457
foreach语句，196, 581
for循环，查询查询，533, 556–558
- 使用它迭代数组，204
- 使用它迭代数据库查询，552
- 使用它迭代数据库表，563
- 使用它迭代参数数组，225
- 使用它迭代零长度数组，223
FormatException catch处理程序，110–113, 120
FormatException异常，110, 111
Format方法，186
格式字符串，60
窗体。另请参见WPF窗体
- 调整大小句柄，21
for语句，97–99, 108
- 使用它迭代数组，196
- 控制变量，97–98
- 作用域，98–99
- 语法，97
正斜杠 (/) 运算符，36
freachable队列，284
F类型后缀，34
完全限定名，15
Func<T>泛型类型，506

## G

垃圾回收，156–157, 280
- 析构函数，280–282
- 保证，282–283
- 调用，283, 292
- 时机，283
垃圾回收器，功能，283–284
GC类
- Collect方法，283
- SuppressFinalize方法，289
泛化类，357
生成方法存根向导，57–60, 72
泛型类，358–370
泛型接口
- 逆变，377
- 协变，375
- 变体，373–379
泛型方法，370–373
- 约束，371
- 参数，371
泛型类型，355–380
- 二叉树，358
- 二叉树，构建，361
- 约束，358
- 创建，358–370
- 多个类型参数，356
- 目的，353
- 类型参数，356
- 与泛化类相比，357
几何算法，670–672
get访问器，299
- 用于数据库查询，555–556
GetBinding方法，526
get块，298
GetEnumerator方法，382
GetInt32方法，544
GetPosition方法，267
GetString方法，544
GetValue<TEntity>方法，552
GetValue<T>方法，444, 564
全局方法，48
goto语句，87
图形应用程序
- 创建，17–26
- 视图，17
Grid控件，在WPF窗体中，40
Grid面板，446
- 控件，放置，447
- 在WPF应用程序中，446
ViewBox控件，显示特征，578
GroupBox控件，469
- 添加，460
GroupBy方法，402
group运算符，406

## H

Handle方法，642, 647
HasError属性，529
- 测试，530
Hashable类，215
Hashable对象
- 中的SortedList集合对象，215
HasValue属性，158
Header特性，480

堆内存，163–164
- 来自的分配，279
- 将内存返回，280
隐藏方法，237–238
高性能计算 (HPC) Server 2008，600
山爬算法，604
Horner方法改进属性，447–448
匈牙利命名法，30
超文本传输协议 (HTTP)，684

## I

IColor接口，260–261
- 实现，261–266
IComparable接口，255, 362
标识符，28–29
- 命名，237–238
- 重载，55–65
- 保留字，28
- 作用域，54
IDisposable接口，287
IDraw接口，260–261
- 实现，261–266
IEnumerable接口，382, 549
- 实现，387
IEnumerable对象
- 连接，654
if语句，77–84, 89
- 块语句，78–79
- 布尔表达式在其中，78
- 级联，79–80, 84
- 语法，77–78
成像，80–83
图像控件，添加，494–495
Image.Source属性，450
显式实现接口命令，262–263
隐式类型变量，45–46
递增 (++) 运算符，44, 92, 425
索引器，315–322
- 访问器，319
- 与数组相比，320
- 调用，326
- 在索引读/写上下文中，319
- 定义，318
- 有和没有的示例，315
- 显式接口实现语法，323
- 在接口中，322
- 与int的运算符，316
- 语法，315
- 虚拟实现，322
- 在Windows应用程序中，323
- 编写，324
递增 (++) 运算符，74
继承，231–232
- 抽象类和，269–271
- 基类构造函数，调用，234–235, 251
- 类，赋值，235–236
- 类层次结构，创建，242–247
- 实现，274–276
- 隐式公共，233
- 方法，483
- new方法，声明，237–238
- 重写方法，声明，239–240
- 受保护访问，242
- 使用，232–247
- 虚拟方法，声明，235–239
InitialCapacity属性，496
初始化
- 数组变量的，193–194
- 派生类的，234–235
- 字段的，133, 139, 140
- 结构的，183–184
InitializeComponent方法，23
INotifyPropertyChanged接口，572
INotifyPropertyChanging接口，572
输入验证，509–510
Insert方法，208, 366
Insert方法，定义，140
实例方法
- 编写和调用，140–142
实例，赋值，131
- 类的，319
- WPF窗体的，489
指令集，358, 549, 567
Int32.Parse方法，37
int参数，求和，224–226
整数运算，检查和未检查，118–120, 126

## J

JavaScript对象表示法 (JSON)，688
Join方法，404
- 参数，404
连接，404, 554–558
- 数据源的，654
JSON (JavaScript对象表示法)，688

## K

按键，检查，588–589
Key属性，213
键数组，212
- 排序的，213
键/值对，356
- 作为匿名类型，214
- 在Hashtable中，212
- 在SortedList中，213
关键字，28–29
- abstract关键字，270, 276, 277
- base关键字，234, 239
- bool关键字，89
- case关键字，85
- catch关键字，110
- checked关键字，126
- class关键字，130, 149
- const关键字，144
- default关键字，85
- DynamicResource关键字，454
- else关键字，77, 78
- enum关键字，173, 190
- get和set关键字，298
IntelliSense列表中的，9
- interface关键字，254, 272, 277
- lock关键字，659
- 方法关键字组合，276
- .NET等效项，179
- new关键字，131, 218, 238, 276
- object关键字，165
- out关键字，160–161, 376
- override关键字，239, 240, 272, 276
- params关键字，219, 221, 222
- partial关键字，136
- private关键字，132, 145, 242, 276
- protected关键字，242, 276
- public关键字，132, 242, 276
- ref关键字，159
- return关键字，49
- sealed关键字，271, 272, 276, 277
- set关键字，298
- static关键字，143, 145, 149
- StringResource关键字，454
- string关键字，152
- struct关键字，180, 190
- this关键字，139–140, 146, 248
- try关键字，110
- unchecked关键字，118–119
- unsafe关键字，170
- var关键字，45, 148
- virtual关键字，239, 240, 251, 272, 276
- void关键字，48, 49, 51
- yield关键字，390
Knuth, Donald E，358

## L

标签控件
- 添加，19, 459
- 属性，修改，20
Lambda演算，340
Lambda表达式
- 与匿名方法，338–342
- 用于匿名委托，501, 507
- 匿名方法，341
- 作为适配器，339
- 主体，341
整数运算算法，102
整数除法，39
整数，将字符串值转换为，40到，46
整数类型，基于的枚举，176
IntegerKey属性，110
图标，10, 11
- 提示，滚动浏览，10
接口键盘，254, 272, 277
接口属性，304
接口，253–269
- 声明，277
- 定义，254–255, 260–261
- 显式实现，257–259
- 实现，255–256, 261–266, 277
- 继承自，253, 255–256
- 方法关键字组合，276
- 多个，257
- 命名约定，255
- 通过引用类，256–257
- 成员，259
- 使用规则，255
int.MaxValue属性，118
int.MinValue属性，118
int参数，传递，154
int.Parse方法，40, 110, 116, 179
int类型，31
- 固定大小，118
int?类型，158
int值
- 算术运算，38–41
- 最小值，查找，220–221
int变量类型，31
InvalidCastException异常，167
InvalidOperationException catch处理程序，123
InvalidOperationException异常，122, 501, 553
无效接口，375
Invoke方法，506–508
- 调用，505
IProducerConsumerCollection<T>类，669
IScrollProvider属性，473, 476
- 可空性，504

IsDBNull方法，548, 564
is运算符，168–169
IsPrimaryKey参数，550
IsSynchronizedWithCurrentItem属性，576, 577
IsThreeState属性 (CheckBox控件)，458
ItemsSource属性，577
迭代语句，91
迭代器，389
IValueConverter接口，522–523
- ConvertBack方法，524–525
- Convert方法，524




### lambda 表达式（续）
- 形式, 340
- 作为方法参数指定, 553
- 语法, 340
- 变量, 341

### 语言集成查询 (LINQ), 395
- All(), 407
- Any 方法, 407
- BinaryTree 对象, 407
- 延迟求值, 412
- 定义可枚举集合, 412
- 等值连接, 407
- 扩展方法, 412
- 筛选数据, 400
- 泛型与非泛型方法, 415
- Intersect 方法, 407
- 连接数据, 404
- Join 方法, 404
- OrderBy 方法, 401
- 查询运算符, 405
- 选择数据, 398
- Select 方法, 398
- Skip 方法, 407
- Take 方法, 407
- Union 方法, 407
- 使用, 396
- Where 方法, 401

### 后进先出 (LIFO)
- 机制, 210-211

### 布局面板, 446
- 控件的 Z 顺序, 451

### 左移 (<<) 运算符, 316

### Length 属性, 195-196, 218

### LINQ. 另请参阅 语言集成查询 (LINQ)

### LINQ 查询, 649
- 并行化, 651-655, 681

### LINQ to Entities, 566
- 使用它查询数据, 573-574

### LINQ to SQL, 553, 549-564
- DataContext 类, 自定义, 559-560
- 数据快照, 561
- 延迟获取, 553-554, 558-559
- 扩展, 565
- 连接, 554-558
- 创建新数据库和表, 551
- 使用它查询数据库, 551-553, 560-564
- 表关系, 554-558

### 列表框控件, 459
- 添加, 461
- 填充, 476

### List<T> 对象, 378

### ListView 泛型集合类, 378

### ListView 控件
- 用于接受用户输入, 590
- 显示选项, 578
- View 元素, 577

### LoadProperty<T> 方法, 581

### LoadWith 方法, 558-559

### 定义本地作用域, 54

### 局部变量窗口, 104-106

### 局部变量, 54
- 显示有关信息, 104

### 锁定, 659-661. 另请参阅 同步基元
- 开销, 661
- 使用它序列化方法调用, 679-680

### lock 关键字, 659

### lock 语句, 659-661, 681

### 逻辑运算符
- 逻辑 AND 运算符 (&&), 75, 89
- 逻辑 OR 运算符 (||), 75, 89
- 短路求值, 76

### long 数据类型, 31

### 长时间运行的操作
- 取消, 632-645
- 划分为并行任务, 614-617
- 测量处理时间, 612-614
- 使用 Parallel 类并行化, 619-621
- 响应能力, 使用 Dispatcher 对象改进, 629-632

### 长时间运行的任务
- 在多个线程上执行, 499-502
- 模拟, 498-499

### 循环语句, 108
- 跳出, 99
- 继续, 100
- do 语句, 99-107
- for 语句, 97-99
- while 语句, 92-96, 97-99

### 循环
- 独立迭代, 624
- 并行化, 618-621, 623, 647

### LostFocus 事件, 509

### 处理菜单事件, 484–491

### MenuItem_Click 方法, 485

### MenuItem 元素, 480, 481
- Header 特性, 480
- 嵌套, 483

### MenuItem 对象, 508

### 菜单项
- 添加, 480–489
- 默认项, 488–489
- 访问键, 480
- 子项, 481
- Click 事件, 485–487
- 命名, 481, 485
- 文本样式, 483
- 类型, 483–484
- 作为 WPF 控件, 484

### 菜单, 477–478
- 级联, 478
- 创建, 478–484, 508
- 向 DockPanel 控件添加, 479
- 分隔条, 481, 508
- 快捷菜单, 491–494

### MergeOption 属性, 584

### MessageBox.Show 语句, 25

### 消息传递接口 (MPI), 600

### Message 属性, 111, 117

### MessageQueue 属性, 339

### 方法调用
- 检查, 52–53
- 所需方法, 163
- 可选参数与参数列表, 227–229
- 并行化, 618
- 括号, 51
- 分析树, 579–580
- 序列化, 51–53

### 方法完成通知, 630

### methodName, 48, 51

### 方法, 129
- 抽象方法, 270–271
- 匿名方法, 341
- 参数, 32. 另请参阅 参数
- 方法体, 47
- 调用, 51, 53, 72
- 构造函数, 134–135
- 创建, 47–53
- 声明, 48–49, 72
- 封装, 130
- 事件方法, 471
- 检查, 50–51
- 退出, 49
- 扩展方法, 247–251
- 全局, 48
- 硬编码值, 468
- 隐藏, 237–238
- 实现, 239–241
- 在接口中, 254–255
- 关键字组合, 276
- 长度, 51
- 命名, 47, 133
- 可选参数, 65–66, 68–72, 226
- 重载方法, 9
- 重载, 55–56, 219
- 重写方法, 239–240
- 重写, 272
- 参数数组, 227, 229
- 读取数据, 49–51, 72
- 返回类型, 48, 72
- 作用域, 54–55
- 密封方法, 271–272
- 之间共享信息, 54–55
- 语句, 27
- 静态 (非实例) 方法, 142. 另请参阅 静态方法
- 逐过程执行, 61–63, 72
- 虚方法, 238–239, 240–241
- 向导生成, 57–60
- 编写, 56–63

### 方法签名, 237

### Microsoft 消息队列 (MSMQ), 684

### Microsoft .NET Framework. 另请参阅 .NET Framework

### Microsoft SQL Server 2008 Express, 535. 另请参阅 SQL Server

### Microsoft Visual C#. 另请参阅 C#

### Microsoft Win32 命名空间, 495

### Microsoft Windows Presentation Foundation. 另请参阅 WPF 应用程序

### Min 方法, 220, 221

### 减号 (–) 运算符, 36

### 模式对话框, 496

### Monitor 类, 660

### Moore, Gordon E., 601

### 摩尔定律, 601

### MouseButtonEventArgs 参数, 267

### MoveNext 方法, 382

### MPI (消息传递接口), 600

### MSMQ (Microsoft 消息队列), 684

### 多核处理器, 601–602

### 多维数组, 198–199
- params 关键字, 221

### 多行注释, 11

### 多个活动结果集 (MARS), 545

### 乘法运算符, 36
- 优先级, 41, 77

### 多任务
- 注意事项, 602–603
- 定义, 602
- 实现, 602–628
- 原因, 600–601

### 多线程方法, 600–601

## N

### 名称冲突问题, 14

### “当前上下文中不存在名称 'Console'”错误, 15

### 命名参数, 66
- 歧义, 66–71

### 命名参数, 72
- 传递, 66

### Name 属性, 550

### Name 属性, 21, 452

### 命名空间, 14–17
- 程序集和, 16
- 引入作用域, 15

### 命名约定
- 数组变量, 192
- 实体类, 556
- 字段和方法, 133
- 标识符, 237–238
- 接口, 255
- 非公共标识符, 133

### 收窄转换, 435

### .NET Framework 语言运行时, 330

### .NET Framework, 330
- 山地爬行算法, 604
- LINQ 扩展, 650
- 多线程, 603
- 确定并行性, 604, 617–619, 624, 639

### .NET Framework（续）
- 同步基元, 660
- TaskScheduler 对象, 605
- 线程池, 603–604

### .NET Framework 类库
- 类, 16
- 命名空间, 15

### .NET Framework 远程处理, 684

### <新建事件处理程序> 命令, 472, 485, 492

### new 关键字, 131, 218, 238, 276
- 用于匿名类, 147
- 用于数组实例, 192
- 用于构造函数, 149

### 换行符 ("\n"), 95

### 声明 new 方法, 237–238

### new 运算符
- 功能, 279–280

### 新建项目对话框, 5, 6

### System.Random 的 Next 方法, 193

### 非默认构造函数, 134

### 非公共标识符, 133

### Northwind 数据库, 536
- 创建, 536–538
- 从用户实例删除, 567–568
- Orders 表, 560–562
- 重新测试, 538
- Suppliers 应用程序, 575, 582–584, 595–596
- Suppliers 表, 554

### Northwind Traders, 536

### 方法完成通知, 630

### NotImplementedException 异常, 202, 263

### NotOnCanceled 选项, 607

### NotOnFaulted 选项, 607

### NotOnRanToCompletion 选项, 607

### NOT (~) 运算符, 316

### NOT 运算符 (!), 74

### 可空类型, 156–159
- 属性, 158–159
- 与值类型相比, 158–159

### 可空值, 122

### 可空变量
- 赋予表达式, 158
- 测试, 157
- 更新, 159

### NullReferenceException 异常, 344

### null 值, 156–159, 171
- 在数据库中, 547, 548, 564
- 在数据库表列中, 550

### 数字, 转换为字符串, 100–103

### NumCircles 字段, 143–144

## O

### OASIS (结构化信息标准促进进展组织), 686

### ObjectContext 类, 572
- Refresh 方法, 584

### ObjectContext 对象
- 数据缓存, 583
- 更改跟踪, 584

### ObjectMaterialized 事件, 145

### ObjectQuery 类, 164
- 重写, 281–282

### 对象初始化器, 310

### object 关键字, 165

### ObjectQuery<T> 对象, 基于的数据库查询, 582–583

### 对象
- 赋值, 235–236
- 绑定到属性, 531
- 创建, 131, 137–140, 279–280
- 定义, 132
- 销毁, 280, 282–283
- 缺点, 353
- 使用属性初始化, 308
- 生命周期, 279–284
- 锁定, 659–661
- 成员访问, 280
- 在内存中更新, 583–584
- 内存, 163
- 可达和不可达, 284
- 引用, 280
- 通过接口引用, 256

### ObjectSet 集合
- AddObject 方法, 596
- DeleteObject 方法, 596
- 从中删除实体, 588

### ObjectSet<T> 集合类, 576

### ObjectStateEntry 类, 586

### object 类型, 59, 207

### obj 文件夹, 13

### 八进制表示法, 转换数字为, 100–103

### okayClick 方法, 345

### ok_Click 方法, 25

### OnlyOnCanceled 选项, 607

### OnlyOnFaulted 选项, 607

### OnlyOnRanToCompletion 选项, 607

### 打开对话框, 94

### 打开文件对话框, 498

### OpenFileDialog 类, 94, 495

### openFileDialogFileOk 方法, 94

### openFileDialog 对象, 94

### Open 方法, 调用, 564

### OpenRead 方法, 95

### 运算符, 36

### OperationCanceledException 异常, 641, 668

### OperationContract 特性, 691

### 独立操作, 623–624

### 长时间运行的操作, 取消, 632–645
- 划分为并行任务, 614–617
- 测量处理时间, 612–614
- 使用 Parallel 类并行化, 619–621
- 响应能力, 使用 Dispatcher 对象改进, 629–631

### 运算符
- ~= 运算符, 42, 332, 344
- + 运算符, 419
- += 运算符, 43, 44, 92, 425
- ++ 运算符, 92, 331, 343
- -= 运算符, 92, 331, 343
- *= 运算符, 92
- /= 运算符, 92
- 赋值运算符 (=), 31, 42, 74, 77, 91–98
- 结合性, 38–42, 119
- AND (&) 运算符, 316
- 加法运算符, 36, 41, 77
- 星号 (*) 运算符, 36, 170
- 二元运算符, 419





- 运算符（续）
- 位运算, 317
- 布尔运算符, 74-77
- 在结构和类中比较, 426
- 复数, 428
- 复合加法运算符, 108
- 复合赋值运算符, 91-92, 424
- 复合减法运算符, 108
- 条件逻辑运算符, 75-77
- 约束, 420
- 转换运算符, 434, 435, 437
- 数据类型和, 37-38
- 元素运算符, 44, 92, 425
- 除法运算符, 36, 41
- 点运算符 (.), 280, 420
- 相等 (==) 运算符, 74, 77, 431
- 正斜杠 (/) 运算符, 36
- 基础, 419-424
- 分组运算符, 406
- 分组运算符, 427-433
- 自增 (++) 运算符, 43, 44, 92, 425
- 不等 (!=) 运算符, 74
- is 运算符, 168-169
- 连接运算符, 407
- 语言互操作性, 424
- 左移 (<<) 运算符, 316
- 逻辑与运算符 (&&), 75, 79
- 逻辑或运算符 (||), 85, 89
- 乘法运算符, 36, 41, 77, 419
- 多重性, 420
- new 运算符, 279-280
- NOT (-) 运算符, 316
- 非运算符 (!), 74
- 操作数, 420
- 运算符配对, 426
- 运算符优先级, 423
- 或运算符 (|), 316
- orderby 运算符, 406
- 溢出, 420
- 百分号 (%) 运算符, 37, 92
- 后缀形式, 44-45
- 优先级, 41-42, 419
- 前缀形式, 44-45
- 主运算符, 76
- 公共运算符, 421
- 查询运算符, 405
- 关系运算符, 74, 77
- 余数 (取模) 运算符, 37
- 短路求值, 76
- 模拟 [ ], 420
- 静态运算符, 421
- 对称运算符, 422, 436
- 一元运算符, 44, 76, 419
- 用户定义的转换, 435
- 异或 (^) 运算符, 316
- 乐观并发, 584-585
- OptimisticConcurrencyException 异常, 586, 587
- OptimizationException 异常, 594
- 可选参数, 596
- 可选参数, 64-65
- 与可选参数的歧义, 66-71
- 定义, 65-66, 68-69, 72
- 与参数数组相比, 226-229
- OrderByDescending 方法, 402
- OrderBy 方法, 401
- 有序方法, 406
- 结构化信息标准促进组织 (OASIS), 866
- 方法的原始实现, 239-241
- 或运算符 (|), 316
- OtherKey 参数, 555
- out 关键字, 160-161, 376
- 输出说明符，params 数组和, 222
- OutOfMemoryException 异常, 164
- 多维数组和, 199
- out 参数, 159-162
- 输出图标, 103, 104
- 输出窗口 (Visual Studio 2010), 11
- 溢出检查, 118, 119
- OverflowException 处理程序, 120
- OverflowException 异常, 111, 118, 120
- 重载方法, 9, 55-56
- 溢出, 219
- 歧义, 222
- 构造函数, 134-135
- 可选参数和, 64-65
- override 关键字, 239, 240, 272, 276
- 声明重写方法, 239-240
- 重写方法, 239
- 密封方法和, 271-272
- WriteLinePrompt 属性, 496

## P

- 面板控件
- DockPanel 控件, 479, 481, 508
- Grid 面板, 446, 447
- 布局面板, 446
- StackPanel, 446, 460, 476
- WrapPanel, 446
- LINQ 查询的并行化, 650-656
- Parallel 类
- 使用它抽象任务, 617-624
- 用于独立操作, 621, 623-624
- Parallel.ForEach<T> 方法, 618
- Parallel.For 方法, 617, 618, 620-621, 624, 626, 647
- Parallel.Invoke 方法, 618, 621-624, 627
- ParallelLockState 对象, 618, 639
- 并行操作
- 调度, 656
- 不可预测的性能, 656-659
- 并行处理, 676–678
- 优点, 600–601
- 使用 Task 类实现, 608–617
- ParallelQuery 类
- AsOrdered 方法, 655
- WithCancellation 方法, 656, 681
- WithExecutionMode 方法, 655
- ParallelQuery 对象, 650, 654
- 并行任务, 600, 647
- 参数数组, 219, 221–222
- 声明, 221–222
- 与可选参数相比, 226–229
- 类型, 222–223, 229
- 编写, 224–226
- params 关键字, 48
- 参数
- 参数别名, 159–160
- 默认值, 65–69
- 方法类型, 152
- 命名, 72
- 命名, 59
- 可选, 64–65, 72
- 可选参数的歧义, 66–71
- 可选，定义, 65–66
- 传递, 66
- 引用类型, 152–156, 159
- 指定类型, 48
- params 数组。另见 参数数组
- params 关键字, 219, 221
- 重载方法和, 222
- params 方法的优先级, 222
- params object [], 223
- 括号
- 在布尔表达式中, 75, 93
- 在 if 语句中, 78
- 运算符优先级和, 41
- Parse 方法, 53, 101
- 部分类, 135
- 部分方法, 136
- partial 关键字, 136
- 部分结构, 136
- ParticipantCount 属性, 666
- ParticipantsRemaining 属性, 666
- 数据分区, 650
- PascalCase 命名方案, 133
- Pass.Value 方法, 154–155
- Password 参数, 541
- Path 标记, 531
- 百分号 (%) 运算符, 37
- 性能
- 并发集合类的性能, 670
- 使用 PLINQ 改进, 650–655
- 挂起和恢复线程与, 660
- 悲观并发, 585
- 物理内存。另见 内存
- 查询数量, 610
- 简单旧式 XML (POX), 688
- PLINQ (并行 LINQ), 649
- 使用它提高性能, 650–655
- PLINQ 查询
- 取消, 681
- 并行性选项, 655–656
- 加号 (+) 运算符, 36
- 指针, 169–170
- 多态方法的使用规则, 240
- 多态性
- 测试, 246
- 虚方法和, 240–241
- 弹出菜单。另见 快捷菜单
- 后缀形式，运算符, 44–45
- POX (简单旧式 XML), 688
- 优先级, 419
- 布尔运算符的优先级, 76–77
- 重载, 41–42
- 前缀形式，运算符, 44–45
- 按任意键继续提示的前缀, 13
- 主键，数据库表, 550
- 主运算符，优先级和结合性, 76
- 基本类型, 31–36
- 显示值, 32–33
- 固定大小, 118
- switch 语句, 86
- 在代码中使用, 33–34
- 私有字段, 132–133, 242, 298
- 添加, 139
- private 关键字, 132, 145, 242, 276
- 私有方法, 132–133
- 私有限定符, 58
- 编写私有静态字段, 145
- PrivilegeLevel 枚举, 521
- 添加, 520
- 配置问题报告, 115
- 处理器
- 多核, 601–602
- 四核, 602
- 自旋, 651
- 生产者, 669
- Program 类, 8
- Program.cs 文件, 8
- 程序入口点, 8
- ProgressChanged 事件, 804
- 添加项目属性, 8
- 项目文件, 8
- 设置项目属性, 118
- 项目
- 在其中搜索, 34
- 属性, 297–314
- 可访问性, 301
- 自动属性, 307, 310
- 绑定到控件属性, 525–526, 531
- 绑定到对象属性, 531
- 属性, 297–314
- 声明, 298
- 声明语法, 297
- 显式实现, 305
- get 和 set 关键字, 298
- get 块, 297
- 初始化对象, 308
- 接口, 304
- 对象初始化器, 310
- 私有, 301
- 属性, 301
- 公共, 298
- 读取上下文, 299
- 只读, 300
- 读/写上下文, 299
- 定义原因, 307
- 限制, 302
- 安全性, 301
- set 块, 297
- 静态, 299
- 适当使用, 303
- 虚拟实现, 304
- Windows 应用程序, 305
- 写入上下文, 299
- 只写, 300
- Properties 文件夹, 8
- 属性窗口, 449
- 显示, 20
- 属性声明语法, 297
- 受保护访问, 242
- 受保护类成员的访问, 242
- protected 关键字, 242, 276
- 后缀数字运算符, 191
- 生成器, 193
- 公共字段, 132-133, 242
- 公共标识符的命名约定, 133
- public 关键字, 132, 242, 276
- 公共方法, 132-133
- 公共运算符, 421
- 公共/私有命名约定, 298
- 公共属性, 298
- 编写公共静态方法, 146

## Q

- 四核处理器, 602
- 查询数据, 395-417
- 查询运算符, 405
- 用于 null 值的问号 (?) 修饰符, 157
- Queue 类, 410
- Queue 数据类型, 354
- 队列, 353
- 创建, 669
- Queue<T> 类，线程安全版本, 669
- 快速查找命令, 34

## R

- 单选按钮控件, 469
- 添加, 461
- 初始化, 476
- 互斥, 461, 476
- 运行至完成任务状态, 438
- reader:ReadLine 方法, 95
- ReaderWriterLockSlim 类, 665-682
- 读取资源, 665-666
- ReadLine 方法, 58
- 读取锁, 661, 665
- ReadOnly 方法, 543
- 只读字段, 200
- 只读属性, 300
- 递归数据结构, 358
- 重构代码, 60, 270
- 引用参数
- out 和 ref 修饰符, 162
- 使用, 153-156
- 添加引用, 16
- References 文件夹, 8
- 引用类型, 151
- 数组。另见 数组
- 声明, 81
- 堆，在其中创建, 163
- Object 类, 165
- 引用变量, 280
- 复制, 171, 189
- 初始化, 156-157
- null 值, 157
- 参照完整性错误, 588
- ref 关键字, 159
- ref 修饰符，params 数组和, 222
- ref 参数, 159-162
- 向其传递参数, 171
- Refresh 方法, 584, 596
- 调用, 586
- RefreezeMode 枚举, 586
- Register 方法, 634
- 关系数据库。另见 数据库
- 全文搜索, 547
- 关系运算符, 401
- 关系运算符, 74
- 优先级和结合性, 77
- Release 文件夹, 14
- Release 方法, 681
- 余数 (取模) 运算符, 37
- 有效性, 38
- Remove 方法, 208
- RemoveParticipant 方法, 666
- 表述性状态转移 (REST), 66, 688
- 对 Dispatcher 对象的请求, 505-507
- 调整大小句柄, 21
- Reset 方法, 466-470
- 调用, 436
- 资源管理, 284-289
- 数据库连接, 545
- 多任务和, 600
- 释放资源, 292
- 资源池，访问控制, 663-664
- 资源
- 读取, 665-666
- 写入, 665-666
- Resources 元素, 452
- 应用程序响应能力
- 改进, 600
- 另见 多任务
- 使用 Dispatcher 对象改进, 629-632
- 线程管理, 507, 507
- REST 方法, 684, 688
- result = 子句, 51
- Result 属性, 648
- 结果，返回顺序, 655
- 结果文本框, 117
- return 关键字, 49
- return 语句, 49-50, 141
- 使用它防止贯穿, 66
- 返回类型, 48
- RoutedEventArgs 对象, 345
- RoutedEventHandler, 345
- 以管理员身份运行命令, 536
- run 方法, 56
- 运行中任务状态, 638
- 运行时任务状态，运行时并行化, 655
- 运行光标命令, 61, 103
- RunWorkerAsync 方法, 504
- RunWorkerCompleted 事件, 504

## S

- saveChanges_Click 方法, 594
- SaveChanges 方法, 587
- 调用, 583-584, 596
- 失败, 584
- 保存事件处理程序, 487
- 保存文件对话框, 496, 497
- SaveFileDialog 类, 495-498, 508
- 保存操作，状态栏
- 更新, 505-509
- 可扩展性，改进, 600。另见 多任务
- 作用域
- 应用, 53-56
- 定义, 54
- for 语句的作用域, 98-99
- 静态资源的作用域, 454
- 样式的作用域, 453
- 屏幕提示
- 在调试器中, 62



## S

- 屏幕提示（续）
  - 针对变量，31
  - 密封类，232, 271–277
    - 创建，277
  - sealed 关键字，271, 272, 276–277
  - 密封方法，271–272
  - 安全性，硬编码用户名和密码及，541
  - SelectedDate 属性，81
    - 可空性，504
  - Select 方法，398
    - 类型参数，399
  - 语义，27
  - 信号量，661
  - SemaphoreSlim 类，663–682
  - SemaphoreSlim 对象，681
  - 信号量
    - 在 do 语句中，99
    - 在 for 语句中，98
    - 语法规则，27
  - 分隔符元素，481, 508
  - 序列化，691
    - 方法调用的，679–680
  - ServiceContract 特性，691
  - set 访问器，298, 299
    - 针对属性，295
  - set 关键字，298, 295–296
  - Setter 元素，456
  - Shape 类，273
  - 共享字段，143–144
  - 共享资源，独占访问，681
  - Shift+F11（逐出），62
  - 短路，76
  - 短方法，491–494
    - 跟踪代码，493–494
    - 与窗体和控件关联，493–494, 508
    - 创建，491–495, 508
    - 动态创建，508
    - 针对 DatePicker 控件，492
    - 与 WPF 窗体取消关联，494
    - 针对文本控件，491–492
  - 显示所有 FoxPro 命令（解决方案资源管理器），13
  - ShowDialog 方法，489, 496, 592
  - showDoubleValue 方法，36
  - showFloatValue 方法，34
  - showIntValue 方法，35
  - showResult 方法，50, 53
  - SignalAndWait 方法，666
  - 简单对象访问协议。另请参见 SOAP（简单对象访问协议），684
  - Single 方法，553
  - 单引号 (‘)，88
  - 单线程执行，599
    - 另请参见多线程
  - 同时操作，672–676
  - sleep 方法，499
  - .sln 后缀，33
  - SOAP（简单对象访问协议），684–688
    - 角色，685
    - 安全性，686
    - 通信方法，697
    - Web 服务，685
  - 解决方案资源管理器，在其中访问代码，34
  - 解决方案资源管理器窗格，7
  - 解决方案文件
    - 文件名，33
    - 顶级，8
  - SortedList 类，213
  - Hashtable 中的 SortedList 集合对象，215
  - 使用二叉树对数据排序，359
  - 源代码，8
  - 源文件，查看，7
  - Source 属性，611
  - 自旋，651, 660
    - 线程，661
  - SpinWait 操作，651
  - Split 方法，653
  - split 实用工具，537
  - 拆分
    - 创建 SQL Server 对象，542, 564
  - SQL 配置管理器工具，537
  - 创建 SqlConnection 对象，539, 564
  - SqlConnectionStringBuilder 类，540
  - SqlConnectionStringBuilder 对象，540, 562
  - SqlDataReader 类，543, 544
  - SqlDataReader 对象，543
    - 关闭，545
    - 创建，564
    - 使用其获取数据，564
    - 使用其读取数据，544
  - SqlException 异常，539–540, 562
  - SQL 注入攻击，543
  - SqlParameter 对象，542–543
  - SQL SELECT 语句，546, 553
  - SQL Server
    - 登录，537
    - 多个活动结果集，545
    - 启动，537
  - SQL Server 身份验证，541
  - SQL Server 数据库。另请参见数据库
    - 授予访问权限，567–568
  - SQL Server Express 用户实例，567
  - SQL UPDATE 命令，383–384
  - Sqrt 方法，141, 142
    - 声明，143
  - 数组声明中的方括号，191
  - Stack 类，210–211
  - 堆栈内存，163–164
    - 在其中推入、弹出和查询项，669
    - 其上的结构，178
  - StackOverflowException，446, 476
    - 添加，460
  - Stack<T> 类，线程安全版本，669
  - 开始调试命令，13
  - Start 方法，501, 605
  - StartNew 方法，625, 646
  - StartupIn 属性，24–25, 457
  - 开始执行（不调试）命令，13
  - 语句，13
    - 继续属性，586
  - 语句，27–28
    - 运行其迭代，108。另请参见循环语句
    - 语义，27
    - 语法，27
  - 语句序列
    - 执行，647
  - 静态类，144–145, 248
  - 静态字段，143–144
    - 针对其的 const 关键字，144
    - 声明，149
    - 编写，145
  - static 关键字，143, 145, 149
  - 静态方法，142–148
    - 调用，149
    - 声明，149
  - 静态方法（续）
    - 静态方法，248
    - 扩展方法，248
    - 编写，146
  - 静态属性，421
  - 静态属性，300
  - StaticResource 关键字，454
  - 静态源，作用域规则，454
  - 静态变量，144
  - 状态栏，在其中显示保存操作状态，505–507
  - StatusBar 控件，添加，505
  - Status 属性，638
  - 逐语句进入按钮（调试工具栏），61–63
  - 逐出按钮（调试工具栏），62–63
  - 逐过程跳过按钮（调试工具栏），62–63
  - 逐语句进入方法，61–63
  - 逐出方法，61–63
  - StopWatch 类型，611
  - Storage 参数，555
  - 创建 StreamWriter 对象，487
  - StringBuilder 对象，473, 474
  - String 类 Split 方法，653
  - String.Format 方法，473, 578
  - 字符串
    - 关键字，132
    - 追加到其他字符串，92
    - 将枚举转换为，174–175
    - 转换为枚举，522
    - 定义，34
    - 格式化字符串，60
    - 将参数格式化为，186
    - 拆分为数组，653
  - 字符串类型，32, 152, 474
  - 字符串值
    - 串联，37, 40
    - 转换为整数，46
    - 转换为 int 值，101
  - 字符串变量，在其中存储数据，101
  - struct 关键字，180, 190
  - StructsAndEnums 命名空间，176
  - 结构构造函数，183
  - 结构，178–190
    - 其数组，194
    - 与类相比，181–182, 188–190
    - 声明，180
    - 其继承层次结构，232
    - 从接口继承，255–256
    - 初始化，183–187
    - 其中的实例字段，181–182
    - 其运算符，180
    - 其中的私有字段，180
    - 其私有字段，271
    - 其类型，178–179
    - 使用，184–187
  - 结构类型，声明，190
  - 结构变量
    - 复制，187
    - 声明，182, 190
    - 初始化，190
    - 其可空版本，182
  - Style 属性，452
  - 样式，453
    - 作用域，451
    - WPF 窗体控件的，451–457, 464–466
  - Style 标记 TargetType 特性，454–456
  - <Style.Triggers> 元素，456
  - 订阅者，342
  - 减法运算符，36
    - 优先级，41
  - switch 语句，84–89
    - 其中的 break 语句，87
    - 贯穿规则，86–87
    - 使用规则，86–87
    - 语法，85
    - 编写，87–89
  - 对称运算符，422, 436
  - 线程同步，666
  - 同步原语，取消和，668；在 TPL 中，661–667
  - 同步访问，659
  - 语法规则，27
    - 针对标识符，28
    - 针对语句，27
  - System.Array 类，195
  - System.Collections.Concurrent 命名空间，668
  - System.Collections.Generic 命名空间，377
  - System.Collections.IEnumerable 接口，381
  - System.Collections 命名空间，206
  - System.ComponentModel 命名空间，504
  - System.Data.Linq 程序集，560
  - System.Data 命名空间，539
  - System.Data.Objects 命名空间，539
    - DataClasses.EntityObject 类，572
  - System.Data.Objects.DataClasses.StructuralObject 类，572
  - System.Data.SqlClient 命名空间，539
  - System.Exception 继承层次结构，113
  - System.GC.Collect 方法，283, 292
  - System.IComparable 接口，362
  - System.Math 类 Sqrt 方法，141
  - System.Object 类，165
    - 从中派生的类，233–234
  - System.Random 类，193
  - System.Runtime.Serialization 命名空间，691
  - System.ServiceModel 命名空间，691
  - System.ServiceModel.Web 命名空间，691
  - System.Threading 命名空间，CancellationToken 参数，633
  - System.Threading.Monitor 类，660
  - System.Threading 命名空间，603；其中的同步原语，660
  - System.Threading.Tasks 命名空间，604, 617
  - System.ValueType 类，232
  - System.Windows.Data 命名空间，523
  - System.Windows 命名空间，443

## T

- 创建 Task<byte[]> 对象，627
- Task 类，603
  - 使用其实现并行性，608–617
  - WaitAll 方法，646
  - Wait 方法，608
  - WaitAll 方法，604–605
  - 构造，605
  - TaskContinuationOptions 类型，606–607, 645
  - TaskCreationOptions 枚举，606
  - TaskFactory 类，607–608
  - TaskFactory 对象，607–608
  - StartNew 方法，625, 646
  - 使用方法继续的 Task 对象，606
  - 继续多个，604–605, 616, 646
  - 多个，603
  - 运行，605–606
  - Start 方法，646
  - Start 属性，638
  - Wait 方法，646
- 任务并行库。另请参见 TPL（任务并行库）任务，603–604
  - 取消，632
  - 抽象，617–624
  - 取消，632–645
  - 取消标记，633
  - 其延续，606–608, 645, 646
  - 协调，649
  - 创建、运行、控制，604–608, 646
  - 异常处理，641–644, 647
  - 并行，600, 647
  - 从中返回值，624–628, 646
  - 调度，606–607
  - 状态，638, 640, 644
  - 同步，608, 615–617
  - 与用户界面线程，628–632
  - WaitAll，616, 646
  - Wait 方法，646
- 任务，507
- TaskScheduler 类，606
- TaskScheduler 对象，605
- Task<TResult> 对象，625–628, 646
- TEntity 类型参数，552
- TestIfTrue 方法，651
- 文本框控件
  - 添加，21, 455, 459–460
  - 绑定到类属性，515–518
  - 默认快捷菜单，491
  - 快捷菜单，491–492
- 文本框
  - 清除，101
  - 删除其中的项，34–35
  - 文本编辑，快捷菜单，491
- Text 属性，设置，34–35
- TextReader 类，95
  - 其处置方法，285
- 文本字符串。另请参见字符串
  - 转换为整数，40
- ThenByDescending 方法，402
- 线程亲和性，408, 358, 385
- ThreadKey 参数，555
- this 关键字，139–140, 146, 248
  - 与索引器一起使用，318
- Thread 类，499
  - Start 方法，501
- 线程本地存储 (TLS)，661
- Thread 对象，603
  - 创建新，501
  - 在其中抛出的异常，508
- ThreadPool 类，603
- 线程池，603
- 线程，603–604
  - 阻塞线程，502–504
  - 阻塞，663–664
  - 并发，600
  - 定义，283, 499
  - 停止其执行，666–667
  - 锁定数据，599–661
  - 多个，499–500
  - 对象访问限制，502
  - 最佳数量，604
  - 并行，614–617
  - 读取资源，665
  - 资源池，访问，663–664
  - 睡眠，603–604
  - sleep 方法，599–600
  - 处理器自旋，660
  - 挂起，661–662
  - 同步，651, 666, 681
  - 等待事件，661–662
  - 其包装器，504
  - 写入资源，665
- 线程安全的集合类，668–670
- Thread.Sleep 方法，624
- Thread.SpinWait 方法，660
- ThreadStatic 特性，661
- Throw/CancellationRequested 方法，640–641
- throw 语句，126
  - 使用其防止贯穿，86
  - 编写，122
- 票务订购应用程序
  - 将文本框控件绑定到类属性，515–518
  - 创建转换器类和方法，523–525
  - 显示票数，512–514
  - 检查优先级级别和票数，验证，520–522
  - 具有验证逻辑的 TicketOrder 控件，514–515
- 波形符 (~) 修饰符，281, 292
- Tilde 属性，21, 496
- TKey，357
- ToArray 方法，用于检索数据，553–554, 558
- ToList 方法，用于检索数据，553–554, 558–559
- 工具箱
  - 所有控件部分，19
  - 常见 WPF 控件部分，19
  - 显示，19
- ToolTip 属性，作为错误消息，518–519, 532
- 顶级命名空间，15
- 顶级解决方案文件，8
- ToString 方法，41, 175, 185
  - 其实现，238–239
  - 结构的，178–179
- TPL（任务并行库），603
  - 取消策略，632–645
  - 锁定技术，661
  - Parallel 类，617–624
  - 其中的同步原语，661–667
  - 任务，603。另请参见 Task 类
  - 线程安全的集合类和接口，668
  - 线程调度，603–604
- TResult 类型参数，399
- 触发器，456



## T
- try 块
  - 编写，116
- try/catch 语句块，110
  - 编写，114–118
- try 关键字，110
- TSource 类型参数，399
- TValue，357
- 类型检查，继承和，335
- 类型参数，356
  - out 关键字，376
- 类型，扩展，248
- 泛型类的类型特定版本，355
- “类型”typename”已定义名为 X 的具有相同参数类型的成员”错误，65

## U
- 一元运算符，44, 419
  - 优先级和结合性，76
- 未赋值的变量，32, 73
- 装箱，166–168
- unchecked 块语句，119
- unchecked 表达式，119
- unchecked 关键字，118–119
- 下划线，语法规则，28, 30
- 未处理的异常，111–112, 123
  - 捕获，124–125
  - 报告，115
- 不安全代码，170
- unsafe 关键字，170
- UpdateException 异常，588
- UpdateException 处理程序，594–595
- 数据库更新操作
  - 冲突更新，584–587, 596
  - 执行，583–584
- UpdateSource 方法，529
  - 调用，532
- UpdateSourceTrigger 属性，528
  - 使用它延迟验证，532
- 使用动态端口属性，690
- 用户数据，验证，509–532
- 用户 ID 参数，541
- 用户输入
  - 按键，588–589
  - 对其响应性，628–629
- SQL Server Express 用户实例，567
  - 从中分离，567–568
- Microsoft 用户界面
  - 其用户界面，478
- 用户界面线程
  - 从中复制数据，502–505
  - 代表其他线程运行方法，505–507
  - 任务和，628–632
- using 指令，286
- using 语句，15, 16
  - 其中的数据连接关闭语句，546
  - 资源管理，286–288
  - 语法，286
  - 编写，289–292
- 实用方法，142

## V
- ValidateNames 属性，496
- 验证
  - 与数据绑定，511–532
  - 显式，528–531
  - 输入验证，509–510
  - 以编程方式控制，532
  - 测试，526–527, 530–531
  - 时机，518, 527–531
- Validation.HasError 属性
  - 检测其变化，532
  - 其触发器，518
- 验证错误，510
- 验证，511–518
  - 检测其例外，518–519
  - 指定，516
- ValidationRules 元素，516
- ValueConversion 特性，523
- 值参数
  - out 和 ref 修饰符，162
  - 使用，153–156
- Value 属性，138, 159
  - 装箱，165–166
  - 比较，89
  - 从任务返回，625–628
  - 拆箱，166–168
- 值数组，212
- 值类型，171
  - 复制，151–156
  - 销毁，279
  - 可空，157–158
  - 数字，173–178
  - 堆栈，创建，163–164
  - 字符串，178–190
- 值类型变量，299
  - 复制，171, 189
- 变量，29–31
  - 为其赋值，31
  - 在调试器中检查值，62–63
  - 类类型的，131
  - 将内容复制到引用类型中，153
  - 声明，46
  - 默认值，43–44, 46, 92, 108
  - 隐式类型，45–46, 148
  - 递增，43–44, 46, 92, 108
  - 初始化，53
  - 初始化为相同值，46，在方法中，53
  - 命名，29, 30
  - 命名约定，30
  - 限定参数，139–140
  - 作用域，53
  - 屏幕提示，31
  - 类型推断，45
  - 未赋值，32, 73
  - 更改其值，46
  - 分配给其的值，45
  - 值类型，171, 188, 299
- Variant 类型，429
- Variant 类型，45
- var 关键字，45
  - 用于隐式类型变量，148
- VerticalAlignment 属性，447–448
- 查看代码命令，33, 476
- ViewModel 命令，239, 240, 251, 272, 276
- 虚方法
  - 声明，238–239, 251
  - 多态性和，240–241
- 虚属性
  - 实现，304
- Visual C# 2010 Express，4
  - 另请参阅 Visual Studio 2010
  - 创建控制台应用程序，6–8
  - 默认开发环境设置，5
  - 创建图形应用程序，18
  - 保存，4
  - 指定，539
  - 启动，4
- Visual Studio，4
- Visual Studio 2010
  - 自动生成的代码，22–23
  - 代码和文本编辑器窗格，7
  - 编码错误显示，12
  - 默认显示环境设置，4
  - Entity Framework，565。另请参阅 Entity Framework
  - 错误列表窗口，8–9
  - 创建的错误文件，8–9
  - 菜单栏，7
  - 输出窗口，11
  - 编程环境，3–8
  - 解决方案资源管理器窗格，7
  - 启动，4
  - 工具栏，7
- Visual Studio 2010 Professional，4
  - 另请参阅 Visual Studio 2010
  - 创建控制台应用程序，5–6
  - 创建图形应用程序，17
- Visual Studio 2010 Standard，4
  - 另请参阅 Visual Studio 2010
  - 创建控制台应用程序，5–6
  - 创建图形应用程序，17
- Visual Studio 即时调试器对话框，115
- void 关键字，48, 49, 51

## W
- WCF (Windows 通信基础)，684
- Web 方法，685
- Web 服务体系结构，684
- Web 服务，683–716
  - 寻址，687
  - 体系结构，684
  - 构建，684
  - 控制台，711
  - 使用 REST 创建，704
  - 使用 SOAP 创建，689
  - 定义，684
  - 调用，711
  - 负载平衡，687
  - 非功能性需求，686
  - 策略，687
  - 表述性状态转移 (REST)，684, 687
  - 路由，687
  - 安全性，686
  - Service.svc 文件，695
  - 简单对象访问协议 (SOAP)，684, 685
  - SOAP 与 REST，688
  - Web.config 文件，695
  - Web 服务描述语言 (WSDL)，686
- Windows 通信基础，684
- WS-Addressing 规范，687
- WS-Policy 规范，687
- WS-Security，686
- 语言，401
- while 语句，92–96, 108
  - 语法，92–93
  - 终止，93
  - 编写，93–96
- 宽空格，286
- 扩大转换，434
- Window_Closing 方法，474–476
- Window_Loaded 方法，579
- window.Resources，添加到快捷菜单，491
- Windows.Resources 元素，453–454, 515
- 数据库访问的 Windows 身份验证，540, 541
- Windows 通用对话框，495–498
- Windows 通信基础 (WCF)，684
- Windows 窗体，17
- Windows 窗体应用程序模板，17
- 显示 Windows 打开对话框，94
- Windows 演示基础 (WPF)，17
  - 另请参阅 WPF 应用程序；WPF 控件；WPF 窗体
- WithCancellation 方法，656, 681
- WithDegreeOfParallelism 方法，655
- WithExecutionMode 方法，655
- 环回，最佳线程数，604
- WPF 应用程序
  - 控件的锚点，447–448
  - 添加背景图像，448–451
  - 构建，444–458
  - 关闭事件，474–476
  - 查看代码，476
  - 添加控件，458–470
  - 将控件重置为默认值，466–470
  - 创建，443–445, 476
  - 在其中显示数据库信息，574–579
  - 处理事件，470–476, 476
  - 添加字体，457
  - 功能，457–460
  - Grid 面板，446
  - 布局面板，446
  - 模拟长时间运行的事件处理程序，498–499
  - 菜单控件，477–508
  - 动态更改属性，466–470
  - 设置属性，476
  - 改善响应性，498–507
  - 控件的样式，451–457
  - 文本属性，457
  - 线程安全性，502

## WPF 应用程序 (续)
- WPF 应用程序 (续)，471
- 更新和重新加载窗体，471
- 验证规则，510
- XAML 定义，445
- WPF 应用程序模板，17, 445, 476
- 刷新 WPF 缓存，579
- WPF 控件
  - 另请参阅 控件
  - 绑定到数据源，580
  - 在其中显示实体数据，596
  - 作为菜单项，484
  - 快捷菜单，491
- WPF 窗体，457
  - 显示代码，23
  - 显示，489, 592
  - 文档大纲窗口，39–40
  - 布局，489
  - 快捷菜单，39–40
- WPF 用户界面事件，345
- 编译 WPF 窗口，452
- WrapPanel，446
- WrappedInk 类，156
- 作为参数传递 WrappedInk 对象，154–156
- 声明 WrappedInk 变量，135
- WriteableBitmap 类，611
- WriteableBitmapMap 类型，611
- WriteLine 方法，9, 219
  - 重载，55–56
  - 重载，224
- 写锁，661, 665
- 只写属性，300
- 向资源写入，665–666
- WS-Addressing 规范，687
- WSDL Web 服务描述语言，686
  - 另请参阅 SOAP (简单对象访问协议)
- WS-Policy 规范，687
- WS-Security 规范，686
- WS-* 规范，687

## X
- WPF 窗体中的 XAML (可扩展应用程序标记语言)，19–20, 445
- XML，684
- XML 命名空间声明，513
- XML 命名空间，515
- XML 命名空间，445
- xmlns 特性，445
- XOR (^) 运算符，316

## Y
- yield 关键字，390

## Z
- ZIndex 属性，451
- 控件的 Z 顺序，451





## 关于作者

![](img/463ad6792591f4a313df4fe3bda5f9d3_779_0.png)

John Sharp 是 Content Master（隶属于 CM Group Ltd 技术撰写和咨询公司）的首席技术专家。John 精通使用 Microsoft .NET Framework 和其他技术开发应用程序，他在分布式系统、SOA 和 Web 服务、C# 语言以及互操作性问题等方面制作了大量教程、白皮书和演示文稿。John 曾帮助开发了大量 Microsoft Training 课程（他为其合著了第一门 C# 编程课程），他还是几本畅销书的作者，包括 Microsoft Windows Communication Foundation Step by Step。

## 你对这本书有什么看法？

我们想听听您的意见！
要参与简短的在线调查，请访问：

microsoft.com/learning/booksurvey

告诉我们这本书在多大程度上满足您的需求——哪些方面效果良好，我们还可以改进什么。您的反馈将帮助我们不断改进我们的图书和学习资源，以造福于您。

事先感谢您的反馈！

![](img/463ad6792591f4a313df4fe3bda5f9d3_780_0.png)

## 保持联系！

要订阅 Microsoft Press* 图书连接通讯简报——获取即将出版的图书、活动和特别优惠的新闻——请访问：

microsoft.com/learning/books/newsletter

