# C# 10 和 .NET 6 高性能企业级应用：实战生产就绪干净代码、模式匹配、基准测试、响应式 UI 和性能调优工具






## 献给

*我亲爱的家人：*

**Elmarie, Michaela, Winton, 和 Björn**

## 关于作者

奥克特·J·迪普雷兹在编程行业有 20 多年的经验，多年来撰写了数百篇开发者文章，详细描述了他的编程探索和冒险。这些文章可在 CodeGuru、Developer.com 和 Database Journal 上找到。

他精通广泛的开发语言，包括：C++、C#、VB.NET、JavaScript 和 HTML。

他撰写了以下书籍：

- Visual Studio 2019 In-Depth (BPB 出版社)
- JavaScript for Gurus (BPB 出版社)
- 使用 Visual Studio Code 构建跨平台现代应用 (VS Code)

他曾担任以下书籍的技术编辑

- Professional C++，第 5 版，Marc Gregoire 著
- 面向 Windows 程序员的 C++ 软件互操作性，Adam Gladstone 著

他曾是 .NET 的微软最有价值专家（MVP）（2008–2017 年）。

## 关于审稿人

"理查德·纽康布在大数据分析方面拥有 25 年经验，在 Visual Studio 应用程序开发及其他软件包方面有着坚实的背景。他还在众多领域学习过。软件开发始终是他最强的成就。拥有大量历史和当前系统及软件书籍的收藏，审阅只是下一步。"

## 致谢

我想感谢我的家人，感谢他们的所有支持、对我的信任和支持。

我也要感谢 BPB 出版社团队在撰写本书过程中的耐心和支持。

## 前言

作为开发者，您在应用程序中会遇到瓶颈或许多其他与性能相关的问题。本书旨在帮助您编写预防性代码，并使用适当的分析技术，确保这种情况不再发生。

本书采用实用的方法，帮助指导开发者构建性能更好的应用程序。

本书分为 **12 章**。具体内容如下。

**第 1 章** 向读者介绍 .NET 的历史。它涵盖了 .NET 如何诞生以及它发展到了什么程度。

**第 2 章** 解释了 C# 的起源，并区分了 C# 的各个版本。

**第 3 章** 深入探讨了 C# 9 的特性，如记录（Records）、新的互操作（InterOp）特性和仅初始化设置器（Init-only setters）。

**第 4 章** 解释了 C# 语言的改进，如模式匹配和源生成器。

**第 5 章** 阐述了高性能代码的必要性。它涵盖了应用程序性能的相关内容，探讨了为什么要进行性能调优，并解释了优化的层次。

**第 6 章** 解释了为正确目的使用正确数据类型的重要性。

**第 7 章** 更详细地介绍了模式匹配，涵盖了类型模式、合取“AND”模式、析取“OR”模式和关系模式。

**第 8 章** 解释了开发者应为正确目的使用正确集合的原因。它涵盖了装箱情况、线程安全和适当的集合准则。

**第 9 章** 关于使用分析器、诊断器和基准测试识别性能问题。

**第 10 章** 实际使用一些基准测试工具。

Chapter 11 详细介绍了内存缓存、其工作原理及其重要性

Chapter 12 详细介绍了大对象堆及其对应用程序性能的影响。

Appendix A 列出了更多关于基准测试和性能工具的资源。

## 代码包和彩色图片

请访问以下链接下载本书的代码包和彩色图片：

https://rebrand.ly/h2i7yhh

本书的代码包也托管在 GitHub 上：https://github.com/bpbpublications/High-Performance-Enterprise-Apps-Using-C-10-and-NET-6。如果代码有更新，将在现有的 GitHub 仓库中更新。

我们在 https://github.com/bpbpublications 提供来自丰富图书和视频目录的代码包。请查看！

## 勘误

我们在 BPB 出版社对自己的工作深感自豪，并遵循最佳实践以确保内容的准确性，为订阅者提供引人入胜的阅读体验。我们的读者是我们的镜子，我们利用他们的反馈来反思和改进在出版过程中可能发生的任何人为错误。为了保持质量并帮助任何可能因不可预见的错误而遇到困难的读者，请写信至 errata@bpbonline.com。

BPB 出版社团队高度感谢您的支持、建议和反馈。

> 您知道吗？BPB 为每本出版的书提供电子书版本，有 PDF 和 ePub 文件可供下载。您可以在 www.bpbonline.com 升级到电子书版本，与印刷书一起购买。客户，您有权享受电子书副本的折扣。如需更多详情，请联系我们：business@bpbonline.com。

在 www.bpbonline.com，您还可以阅读一系列免费技术文章，订阅各种免费通讯，并获得 BPB 图书和电子书的独家折扣和�惠。

## 盗版

如果您在互联网上发现我们作品的任何非法副本，我们将不胜感激如果您能向我们提供位置地址或网站名称。请通过 [联系我们](mailto:business@bpbonline.com) 联系我们，并附上材料链接。

## 如果您有兴趣成为作者

如果您在某个主题上有专长，并有兴趣撰写或参与编写书籍，请访问 [BPB 官方网站](http://www.bpbonline.com)。我们已与成千上万像您一样的开发者和技术专业人士合作，帮助他们将见解分享给全球技术社区。您可以提交通用申请，申请我们正在招募作者的特定热门主题，或提交您自己的想法。

## 评论

请留下评论。读完并使用本书后，为什么不在您购买的网站上留下评论呢？这样潜在读者就可以看到并使用您公正的意见来做出购买决定。我们在 BPB 可以了解您对我们产品的看法，我们的作者也可以看到他们书籍上的反馈。谢谢！

有关 BPB 的更多信息，请访问 [BPB 官方网站](http://www.bpbonline.com)。





## 第 I 部分

代码性能与 C# 简介

## 第 1 章

### 高性能代码的必要性

### 简介

任何应用程序都可能存在问题，有些应用程序的问题可能更多。提到应用程序问题时，开发人员和用户往往只想到错误。虽然错误在应用程序性能中起着巨大作用，但它们并非影响应用程序性能的全部因素。一切都始于规划。开发大型企业应用程序时，需要在性能方面投入大量思考。例如，当应用程序运行缓慢并出现超时错误，并且这些错误持续发生时，存在本可预防的问题。在本章中，我们将学习在开发应用程序时需要检查和规划的所有性能指标。

### 结构

本章将涵盖以下主题：

- 应用程序性能
- 性能调优的缺点
- 优化级别

### 目标

本章结束时，读者将了解什么是应用程序性能以及需要测试的不同指标。然后我们将了解性能调优的缺点。最后，他们将了解不同的优化级别，这说明优化应从何处开始以及应在何处结束。

### 应用程序性能

程序是否曾经无响应过？是的，我们大多数人都不得不处理运行不正常的程序。执行一个简单的过程需要很长时间。进行计算需要更长时间。有时应用程序前一天运行良好，但突然之间，在另一天运行不佳。

为了发现这些及更多性能问题，首先，我们将简要了解应用程序性能监控。

### 应用程序性能监控

应用程序性能监控或应用程序性能管理确保应用程序以预期的方式和范围处理和执行。应用程序性能监控持续识别、测量和评估应用程序的性能，然后提供一种隔离和修复任何异常或不足的方法。

这些由性能指标来衡量。性能指标被定义为代表组织行为、能力和整体质量的数字和数据。需要检查的一些最重要指标如下。让我们快速浏览每个指标：

- **CPU 使用率**：此指标包括 CPU 使用率、内存需求以及磁盘读写速度。如果 CPU 压力较大，即打开了许多应用程序且内存不足，可能会影响磁盘读写速度。CPU 较小或内存不足可能会导致应用程序表现不佳并锁定或挂起，存在丢失数据的很大可能性。

- **实例数量**：很容易陷入多次重新打开应用程序的陷阱。例如，对于记事本这样的小程序，这不是什么大问题，但对于 Adobe Photoshop 或 CorelDraw 这样的大型应用程序，拥有多个实例可能会导致应用程序混乱。通过测试此指标，可以轻松确定打开了多少个应用程序实例以及它们如何影响内存和 CPU 处理。

- **请求率**：请求率指标决定应用程序接收的流量量。在应用程序运行期间，由于用户更多，请求率较高的时期



在工作高峰期使用该应用程序。其他时候，由于许多并发用户未使用该应用程序，其请求率较低。

- **应用程序可用性或正常运行时间**：测试应用程序当前是否可用始终是个好主意。如果应用程序未运行，那么肯定有问题：服务器可能已崩溃，甚至可能是网络相关问题。

- **垃圾回收**：虽然垃圾回收对整体应用程序性能有诸多好处，但它也可能在清理资源方面过度；从而创建潜在的死锁和性能问题。垃圾回收不仅应谨慎使用，即仅在必要时使用，还应由性能监视器进行监控。

- **Apdex 分数**：Apdex（**应用程序性能指数**）是一种开放标准，可用于报告速率或对应用程序响应时间进行基准测试。它将用户体验报告为零到一的分数。

- **吞吐量**：吞吐量是处理某事物的速率，或通信信道上成功消息传递的速率。如果吞吐量缓慢，可能存在网络或分配给应用程序的资源方面的问题。

- **队列时间**：队列时间可以如下等式计算：应用程序中的事务数等于吞吐量乘以应用程序中的平均响应时间。有关帮助计算队列时间的 Little 法则，请参阅本章末尾的参考文献部分。

- **第 95 百分位响应时间**：在查看应用程序响应时间时，百分位响应时间是非常重要的指标。一般来说，百分位响应时间显示大多数用户将遇到的响应时间，排除主要异常值。平均值、最小值和最大值很有用，但不能提供清晰的图景。平均响应时间非常具有误导性，因为它只会显示一半用户将体验到的响应时间。最小值和最大值很有用；但是，它们可能包含一次性响应时间。

- **错误率**：监控错误率是一项关键的性能指标。错误决定着任何应用程序的成败。这就是需要进行适当的错误处理和适当的现实世界测试的地方。不幸的是，仍可能有一些错误潜入；因此，监控错误率至关重要。可测试的错误率包括应用程序中未处理和已记录的错误数量、已抛出的所有异常数量、以错误结束的 Web 请求数量，以及隐藏或被吞掉的应用程序异常。有关被吞掉异常的更多信息，请参阅本章末尾的参考文献部分。

- 内存：大多数编程语言分配内存的方式不同；了解开发者选择的语言如何以及何时分配和清理内存对于扩展至关重要。

### 性能调优的缺点

看到本节标题：性能调优的缺点，可能会觉得奇怪。显然，性能调优是一项很棒且必要的技能；有什么缺点或不利之处呢？以下是几个缺点：

- 强迫性调优障碍：当开发者或团队不断调整应用程序以使其性能越来越好，即使它已经是最优状态时，就会发生这种情况。很容易陷入这个陷阱，尤其是对于经验不足的开发者。

- 时间和金钱：有一句古老的格言说：时间就是金钱。正确进行性能调优需要时间。设置测试用例，甚至可能学习性能调优工具都需要时间和精力。

- 为时已晚：这对开发者往往事后补救的做法是一个非常贴切的描述。还有一句格言说：为时已晚。当开发者将性能调优留到为时已晚时，这毫无帮助。整个性能测试过程变得仓促，没有正确完成和测试，这实际上违背了性能调优的整个目的。

- 知识：可能有时经验不足的开发者需要进行性能调优。这回到了前一点（时间和金钱）。当开发者不知道使用哪些工具以及如何使用提供的工具时，这可能会导致产品发布严重延迟。再说一遍，时间就是金钱。

- **过度优化**：当应用程序性能被调优过度时，就会发生过度优化，导致应用程序仍然无法正确运行，甚至情况更糟。开发者倾向于过度优化代码，因为要么这是他们学到的新术语，要么他们太害怕应用程序性能表现不佳。

### 优化级别

优化通常在多个级别进行。级别越高，影响越大。接近项目完成时，更高级别更难更改，因为这需要大量的更改甚至重写。这就是为什么优化应该从更高级别到更低级别进行。在整个项目中应考虑效率。运行时间较长的项目通常包含优化周期，其中改进一个领域会显示另一个领域的局限性。

我们可以将优化级别细分如下：

- 设计级别
- 算法和数据结构
- 源代码级别
- 构建级别
- 编译级别
- 汇编级别
- 运行时
- 平台相关和平台无关的优化

让我们详细了解每个级别：

| 级别 | 描述 |
|---|---|
| 设计级别 | 这是最高级别。在此级别，应优化设计，以充分利用资源（图像、声音等）、目标、任何约束和预期负载。设计的组织方式极大地影响项目的性能。 |
| 算法和数据结构 | 在设计级别之后，项目中使用的算法和数据结构可能比程序的任何其他方面更影响效率，因为这些在以后更改起来更加困难。 |
| 源代码级别 | 源代码级别取决于源语言、目标机器语言和编译器。因此，它有点难以预测，且语言在不断变化。 |
| 构建级别 | 此级别嵌套在源代码级别和编译级别之间。由于构建级别，指令和构建标志可分别用于在源代码和编译器中调优性能。 |
| 编译级别 | 在编译级别，最好使用优化编译器，以确保可执行程序针对目标系统得到正确优化。 |
| 汇编级别 | 汇编级别是最低级别的优化。如今编写的大多数代码旨在尽可能多地运行在各种机器上，因为编写低级汇编代码并非真正常见的做法，涉及的时间和成本较高。汇编编写的代码有助于完美理解所编写的平台，因为它专门针对特定处理器和机器指令进行调优。开发者不使用汇编代码，而是使用反汇编器来分析编译器输出。 |
| 运行时 | 使用即时编译器时，编译器会基于运行时数据生成定制机器代码，代价是编译开销。 |
| 平台相关和平台无关的优化 | 可能需要为不同处理器编写相同代码的不同版本。 |

表 1.1：优化级别

### 结论

在本章中，我们了解了应用程序性能的一般情况。我们了解了理解性能指标如何工作以及在检查性能问题时潜在陷阱所在的重要性。最后，我们了解了各种优化级别，并发现设计级别是最关键的。在即将到来的章节中，我们将提升 C# 技能。

### 要点

- 应用程序性能管理确保应用程序以预期的方式和范围进行处理和运行。






- 强迫性调优障碍是指开发者或团队不断调整应用程序以使其性能越来越好，即使它已经是最优的。
- 性能指标被定义为代表组织行为、能力和整体质量的数字和数据。

### 问题

1. 列出三个需要监控的性能指标。
2. 列出优化级别。

### 答案

1. 以下任意：CPU 使用率、实例数量、请求率、应用程序可用性、垃圾回收、Apdex 得分、吞吐量、队列时间、95 分位响应时间、错误率和内存。
2. 设计、算法、源代码、构建、编译、汇编和运行时。

### 关键术语

- 应用程序性能指标
- Apdex 得分
- CPU 使用率
- 请求率
- 队列时间
- 95 分位响应时间
- 优化周期
- 优化级别

### 参考资料

- 小定律：https://toggl.com/track/littles-law/
- 吞下（隐藏）的异常：https://stackify.com/hidden-exceptions-prefix/
- Visual Studio 深度指南：https://www.amazon.com/Visual-Studio-2019-Depth-applications-product-reviews/9389328322/ref=em_cr_dp_d_show_all_btm?ie=UTF8&reviewerType=all_reviews

## 第 2 章 C# 概述

### 简介

C# 语言已经存在很长时间了。多年来，它不断演进。如今，随着 IoT 等新技术的出现，该语言必须适应并发展，以适配新的平台。

但是，为了适应 C# 语言，我们必须首先确保了解该语言的基础知识，其次，了解所有新功能的作用。本章将探讨 C# 语言，并介绍其新功能。

### 结构

本节将涵盖以下主题：

- C# 的起源
- 变量和常量
- 数据类型
- 创建/声明变量
- 命名约定
- 数组和集合
- 队列
- 栈
- 哈希表
- 枚举
- 选择语句
- 迭代语句

### 目标

本章的目标是通过回顾 C# 语言的起源，然后深入了解 C# 语言的内部工作原理，确保您的 C# 技能与时俱进。

### C# 的起源

自 2000 年随 .NET Framework 第一个版本发布以来，C# 已经走过了漫长的道路。最初名为 Cool（C 类面向对象语言），C# 已发展成为世界上最流行、最强大的编程语言之一。

在能够高效使用该语言之前，我们需要了解是什么驱动该语言运作。让我们来探讨常见的语言概念。

### 变量和常量

在编程术语中，变量是一个命名的内存位置，用于存储信息。这些信息可以是单词（字符串）、整数、小数（浮点数）、日期、是/否值（布尔值）等等。我们将稍后详细介绍数据类型。

变量通过称为赋值的过程获得其值，其形式如下所示：

```
VariableName1 = Value;
```

更好的示例如下：

```
VariableName2 = 2;
```

```
VariableName3 = "Hello!";
```

**VariableName2** 现在包含值 2，**VariableName3** 包含字符串 `Hello!` 变量中存储的值可以随时更改。例如，**VariableName2** 变量中的值可以更改为 50、100，甚至 10,000。

常量在被赋值后其值不能更改。常量的完美示例如下：

| 常量 | 值 |
|---|---|
| 一年中的月份数 | 12 |
| 一小时中的分钟数 | 60 |
| 一小时中的秒数 | 3,600 |
| 一周中的天数 | 7 |
| 一年中的季节数 | 4 |

表 2.1：常量

每当代码中可能重复出现某个值时，将该值转换为常量总是个好主意。

### 数据类型

顾名思义，数据类型描述了可以存储在变量或常量中的数据类型。如果不指定数据类型，则无法创建变量。数据类型还决定为变量或常量预留多少内存空间。本章前面，我们讨论过字符串、布尔值、整数和浮点数。这些只是 C# 语言拥有的少数几种数据类型。

下表说明了可以存储的值类型，以及变量或常量将占用的内存大小和范围：

| 数据类型 | 内存大小 | 值 |
|---|---|---|
| Boolean | 取决于实现平台 | True 或 False |
| Byte | 1 字节 | 0 到 255 |
| Char | 2 字节 | 代码点 0 到 65535 |
| Date | 8 字节 | 0001 年 1 月 1 日 0:00:00 AM 到 9999 年 12 月 31 日 11:59:59 PM |
| Decimal | 16 字节 | 0 到 +/- 79,228,162,514,264,337,593,543,950,335（+/-7.9...E+28），无小数点。0 到 +/- 7.9228162514264337593543950335，小数点右侧有 28 位 |
| Double（双精度浮点数） | 8 字节 | 负值为 -1.79769313486231570E+308 到 -4.94065645841246544E-324。正值为 4.94065645841246544E-324 到 1.79769313486231570E+308 |
| Integer | 4 字节 | -2,147,483,648 到 2,147,483,647 |
| Long integer（long） | 8 字节 | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
| Object | 32 位平台上为 4 字节。64 位平台上为 8 字节 | 任何类型都可以存储在类型为 object 的变量中 |
| SByte | 1 字节 | -128 到 127 |
| Short integer（short） | 2 字节 | -32,768 到 32,767 |
| Single precision（单精度浮点数） | 4 字节 | 负值为 -3.4028235E+38 到 -1.401298E-45。正值为 1.401298E-45 到 3.4028235E+38 |
| String（可变长度） | 取决于实现平台 | 0 到约 20 亿个 Unicode 字符 |
| UInteger | 4 字节 | 0 到 4,294,967,295 |
| ULong | 8 字节 | 0 到 18,446,744,073,709,551,615 |
| UShort | 2 字节 | 0 到 65,535 |

表 2.2：数据类型

### 创建/声明变量

为了创建变量或常量并为其提供必要的内存空间，我们需要声明它。我们先提供数据类型，然后是一个合适的名称，最后是可选的初始值（称为初始化变量或常量）。以下是一个示例：

```
int Age;
```

前面的代码创建一个名为 Age 的整数变量。让我们进一步看这个示例：

```
int Age = 40;
```

前面的代码创建相同的变量，但也为其赋予起始值 40。Age 是一个变量，因为其值可以更改。但是，当我们创建常量时，其值在程序运行期间不能更改。以下是一个示例：

```
const string FirstName = "Ockert";
```

```
const string LastName = "du Preez";
```

前面的代码段中创建了两个常量，并为其赋值。这些值在程序运行期间不能更改。一旦尝试为常量赋予新值，将抛出错误。

### 命名约定

命名对象时，请记住不允许在对象名称中使用特殊字符或符号。同样请记住，名称不能以数字开头。一般来说，名称大小写有两条规则，如下所示：

- camelCase
- PascalCase

使用 camelCase 时，对象、变量或常量的第一个字母以小写开头，名称中每个后续单词的首字母大写。使用 PascalCase 时，名称以大写字母开头，每个后续单词也首字母大写。不用说：名称不允许包含空格。

### 数组和集合

数组和集合被称为分组结构。数组和集合都能容纳多个值；区别在于我们如何使用这些值以及如何引用它们。

### 数组

数组可以容纳多个相同类型的变量。这些变量之间应在逻辑上相互关联。数组的各个项目称为元素。每个数组元素都有一个索引，从 0 开始，到最高元素索引值结束。示例如下。

声明一个一维数组并为其赋值：

```
int[] ArrayName1 = new int[5];
ArrayName1[0] = 0;
```



```
ArrayName1[1] = 1;
ArrayName1[2] = 1;
ArrayName1[3] = 2;
ArrayName1[4] = 3;
```

声明并设置数组元素值，填充前 5 个斐波那契数

```
int[] ArrayName2 = new int[] { 0, 1, 1, 2, 3 };
```

设置数组元素值的替代语法，使用前 10 个斐波那契数

```
int[] ArrayName3 = { 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55 };
```

在数学中，斐波那契数列是指下一个数等于前两个数之和的数列。

> 锯齿数组和多维数组超出了本书的范围。

### 集合

管理一组相似信息的另一种方法是使用集合。数组通常是创建和处理固定数量强类型对象的最佳选择。集合更加灵活。集合可以随着应用程序需求的变化动态增长和缩小。对于最常见的集合（例如 Hashtable 类），我们可以为放入集合中的任何对象分配一个键，以便可以通过键快速检索该对象。

以下类属于 Collections 命名空间：

- ArrayList
- BitArray
- CaseInsensitiveComparer
- CaseInsensitiveHashCodeProvider
- CollectionBase
- Comparer
- DictionaryBase
- Hashtable
- Queue
- ReadOnlyCollectionBase
- SortedList
- Stack
- StructuralComparisons

### 队列

当去银行、杂货店或快餐外卖店时，我们需要排队等候服务。.NET `Queue` 类在内存中复制这种行为。`Queue` 类被称为 **先进先出列表**（**先进先出，后进先出列表**）。这意味着队列中的第一个人会先得到服务，最后一个人会最后得到服务。对于 `Queue` 中的项目，队列中的第一个项目会先被处理，最后一个项目会最后被处理。

通过创建 `Queue` 对象并使用其 **入队** 方法，将值存储在 `Queue` 中，如下所示：

```
private Queue MyQueue = new Queue();
private void Button1_Click(object sender, EventArgs e)
{
    MyQueue.Enqueue("Item 1");
    MyQueue.Enqueue("Item 2");
    MyQueue.Enqueue("Item 3");
}
```

通过循环遍历 `Queue` 对象并使用其 **出队** 方法，从 `Queue` 中移除项目：

```
private void Button1_Click(object sender, EventArgs e)
{
    while (MyQueue.Count > 0) {
    object obj = MyQueue.Dequeue();
    Console.WriteLine("from Queue: {0}", obj);
    }
}
```

### 栈

.NET Stack 类可以比作办公桌上叠放的黑胶唱片、书籍或文件。Stack 先处理最后一个项目，栈中的第一个项目最后被处理。这使其成为后进先出（LIFO，last in, first out）列表。

通过创建 Stack 对象并使用其压栈方法，将值存储在 Stack 中：

```
private Stack MyStack = new Stack();
private void Button2_Click(object sender, EventArgs e)
{
    MyStack.Push("Item 1");
    MyStack.Push("Item 2");
    MyStack.Push("Item 3");
}
```

通过循环遍历 Stack 对象并使用其弹出方法，从 Stack 中移除项目：

```
private void Button2_Click(object sender, EventArgs e)
{
    while (MyStack.Count > 0) {
    object obj = MyStack.Pop();
    Console.WriteLine("from Stack: {0}", obj);
    }
}
```

### 哈希表

Hashtable 集合类使我们能够存储与某个键相关的信息集合。它是一组基于每个键的哈希码组织的键值对集合。

通过创建 Hashtable 对象并为每个项目赋值，将值存储在 Hashtable 中：

```
private Hashtable MyHashtable = new Hashtable();
private void Button3_Click(object sender, EventArgs e)
{
    MyHashtable["0"] = "Item 1";
    MyHashtable["1"] = "Item 2";
    MyHashtable["2"] = "Item 3";
}
```

通过遍历 `Hashtable` 中的每个 `DictionaryEntry` 对象来循环遍历 `Hashtable`：

```
private void Button3_Click(object sender, EventArgs e)
{
    foreach (DictionaryEntry entry in MyHashtable)
    {
        Console.WriteLine("{0} = {1}", entry.Key, entry.Value);
    }
}
```

其他集合类型超出了本书的范围。

### 枚举

枚举是一组命名常量的列表。使用以下所示的 `enum` 关键字创建枚举：

```
enum Day {
    Sunday = 0,
    Monday = 1,
    Tuesday = 2,
    Wednesday = 3,
    Thursday = 4,
    Friday = 5,
    Saturday = 6
};
```

使用 `enum` 时，可以可选地创建一个新变量并将其设置为所需的 `Enum` 项。同时，确保使用正确的数据类型和必要的转换；否则，将发生错误。在以下代码段中，变量 `FirstDay` 被设置为 Day 枚举中 `Sunday` 的值。这等于 `0`。`LastDay` 等于 `6`。由于这里处理的是整数，我们必须将枚举值转换为正确的数据类型，以便存储在变量中。

将变量转换为正确数据类型的示例如下：

```
private void Button4_Click(object sender, EventArgs e)
{
    int FirstDay = (int)Day.Sunday;
    int LastDay = (int)Day.Saturday;
}
```

```
Console.WriteLine("Sunday = {0}", x);
Console.WriteLine("Saturday = {0}", y);
}
```

### 选择语句

选择语句会根据某个条件是否为真或假而改变程序控制流。条件是我们要测试的值。我们将简要考察 `if` 语句和 `switch` 语句。

### If 语句

If 语句根据布尔（真/假）表达式的值来确定运行哪条语句。

在以下示例中，If 语句测试 `Age` 变量的值。如果 `Age` 等于或大于 40，将显示一条消息，内容为 `Old!`。如果值小于 40，将显示一条消息，内容为 `Young!`：

```
int Age = 40;
if (Age >= 40)
{
    MessageBox.Show("Old!");
}
else
{
    MessageBox.Show("Young!");
}
```

在下一个示例中，我们测试多个条件——即 `Password`，程序可以以多种不同的方式分支。`else if` 语句中提供的所有密码都是有效的，并将允许入场，而如果 `Password` 变量不包含这些值中的任何一个，则 `else` 子句将生效并拒绝入场：

```
string Password = "BpB";
if (Password == "VB.NET")
{
    MessageBox.Show("Welcome!");
}
else if (Password == "C#")
{
    MessageBox.Show("Welcome!");
}
else if (Password == ".NET")
{
    MessageBox.Show("Welcome!");
}
else if (Password == "BpB")
{
    MessageBox.Show("Welcome!");
}
else if (Password == "OJ")
{
    MessageBox.Show("Welcome!");
}
else
{
    MessageBox.Show("No Entry!");
}
```

### Switch 语句

下一个选择语句是 **Switch** 语句。原则上，它的工作原理与带有多个 else **If** 子句的 **If** 语句相同，但它更简单、更易于编写。这里是与前面相同的示例，但仅使用 **Switch** 语句：

```
string Password = "BpB";
switch (Password)
{
    case "VB.NET":
        MessageBox.Show("Welcome!");
        break;
    case "C#":
        MessageBox.Show("Welcome!");
        break;
    case ".NET":
        MessageBox.Show("Welcome!");
        break;
    case "BpB":
        MessageBox.Show("Welcome!");
        break;
    case "OJ":
        MessageBox.Show("Welcome!");
        break;
    default:
        MessageBox.Show("No Entry!");
        break;
}
```

输入量大大减少！根据有效密码，将允许入场。

如果没有任何 case 匹配变量的值，default 子句将介入并显示 **禁止入场** 消息。我们可以使其更加简单！

鉴于如果提供有效密码，则必须运行相同的语句，我们可以这样做：

```
switch (Password)
{
    case "VB.NET":
    case "C#":
    case ".NET":
    case "BpB":
    case "OJ":
    MessageBox.Show("Welcome!");
    break;
default:
    MessageBox.Show("No Entry!");
    break;
}
```

这节省了更多时间，因为我们可以提供所有条件，然后运行通用语句。

### 迭代语句





迭代语句（循环）允许循环内的语句重复执行若干次，或直到某个条件变为无效。我们可以通过明确指定（如 for 循环所做的那样）来设置循环应重复的次数，也可以让条件决定循环应重复的次数（如 while 循环所做的那样）。

### for 循环

The `for` 语句会按 `for` 循环块条件部分中指定的次数执行其内部语句。示例如下：

```
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(i);
}
```

在前面的示例中，`for` 循环提供了一个初始化器、一个条件和一个迭代器。初始化器是循环的起点。如前面的示例所示，名为 `i` 的整数变量被设置为 0。条件用于测试 `i` 是否小于 5。如果 `i` 是 0 到 4 之间的任何数字，循环将执行 `for` 块内的语句或语句。迭代器是最后一部分，其中 `i` 通过使用 `++` 运算符递增 1。

`for` 循环（也称为计数器循环）不能循环超过指定的次数，但借助 `continue`、`break` 和 `throw` 语句，我们可以提前退出它。

### foreach 循环

foreach 语句会为实现 `System.Collections.IEnumerable` 或 `System.Collections.Generic.IEnumerable<T>` 接口的类型实例中的每个元素执行语句（例如我们之前提到的 `Hashtable`）。它听起来比实际更复杂。以下是一个小示例：

```
var lstFibonacci = new List<int> { 0, 1, 1, 2, 3, 5, 8, 13,
21, 34, 55 };
foreach (int element in lstFibonacci)
{
    Console.WriteLine($"Element: {element}");
}
```

将创建一个斐波那契数字列表，并使用 foreach 循环遍历列表的每个元素，以在控制台窗口中显示它们。

### do 循环

do 循环在指定条件为真或直到指定条件变为假时执行语句。do 循环的每次迭代后都会重新计算条件。非常重要的是要记住，do-while 循环无论检查的条件为真还是假，至少执行一次。以下是一个示例：

```
int i = 0;
do
{
    Console.WriteLine(i);
    i++;
} while (i < 5);
```

将创建一个整数变量。在 do 循环内，i 的值将在控制台窗口中打印。在每次迭代中，i 的值将增加 1。最后，while 条件测试 i 的值。小心不要创建无限循环。无限循环是一个不存在的循环。为什么？嗯，因为被测试的值永远不会改变。如果我们删除了 i 递增的部分，这个 do 循环将永远不会退出。

要退出 do-while 循环，可以使用 goto、return 或 throw 语句。

### while 循环

while 循环在指定条件计算结果为真时执行语句。条件在每次执行 while 循环之前都会被计算，导致它执行零次或多次。示例如下：

```
int i = 0;
while (i < 5)
{
    Console.WriteLine(i);
    i++;
}
```

将创建一个名为 *i* 的整数变量。条件测试启动 *while* 循环。如果条件为真，则执行循环内的语句。如果条件最初为假（*i* 等于或大于 5），则 *while* 循环将永远不会执行。

我们可以使用 *goto*、*return* 或 *throw* 语句退出 *while* 循环。

### 结论

在本章中，我们复习了 C# 技能。我们学习了变量、数据类型和常量。我们查看了集合和数组以及像循环和条件语句这样的分支语句。

在即将到来的章节中，我们将探索 C# 9 的新功能和改进功能，并突出 C# 10 的即将到来的变化。

### 要点

- 选择语句会根据某个条件为真还是假来更改程序控制流。
- 迭代语句（循环）允许循环内的语句重复执行若干次，或直到某个条件变为无效。
- 数组可以容纳多个相同类型的变量。
- 常量的值在被赋值后不能更改。

### 问题

- 1. 定义术语：选择语句。
- 2. 定义术语：迭代语句。
- 3. 枚举是什么？
- 4. Hashtable 是如何工作的？

### 答案

- 1. 选择语句会根据某个条件为真还是假来更改程序控制流。
- 2. 迭代语句（循环）允许循环内的语句重复执行若干次，或直到某个条件变为无效。
- 3. 枚举是一组命名常量的列表。
- 4. Hashtable 集合类使我们能够存储与某个键相关的信息集合。

### 关键术语

- 变量
- 数据类型
- 常量
- 集合
- 数组
- 迭代语句
- 选择语句
- Cool（类 C 面向对象语言）

### 参考资料

- Visual Studio 深度指南: https://www.amazon.com/Visual-Studio-2019-Depth-applications/product-reviews/9389328322/ref=cm_cr_dp_d_show_all_btm?ie=UTF8&reviewerType=all_reviews

### C# 中的新功能和改进功能

### 简介

多年来，看到 C# 的发展真是令人惊叹。随着 .NET 的每一次迭代，C# 语言变得更加强大和智能。C# 是真正的一大进步。C# 语言不断现代化和重塑自我，以便跟上越来越多的现代应用程序。

### 结构

将涵盖以下主题：

- 记录
- 仅初始化设置器
- 顶级语句
- 新互操作功能
- 完善功能
- 模式匹配增强

### 目标

在本章中，我们将学习 C# 语言的新功能和改进功能。这些更改和更新将帮助开发人员不断改进代码性能以及编写企业应用程序。本章的重点包括新的记录功能、新的完善功能以及对模式匹配的增强。

### 记录

C# 引入了记录类型。关键字 record 定义了一种引用类型，它提供用于封装数据的内置功能。记录类型可以通过使用位置参数或使用标准属性语法来创建具有不可变属性的记录，语法如下：

### 位置参数示例

```
public record Student(string FirstName, string LastName, int Age);
```

### 标准属性语法示例

```
public record Student
{
    public string FirstName { get; init; }
    public string LastName { get; init; }
    public int Age { get; init; }
};
```

### 可变属性语法示例

```
public record Student
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public int Age { get; set; }
};
```

请记住，尽管记录可以是可变的，如前面的示例所示，但它们旨在用于不可变数据模型。

### 位置属性定义语法示例

```
public record Student(string FirstName, string LastName, int Age);
public static void Main()
{
    Student student = new("Ockert", "du Preez", 43);
    Console.WriteLine(student);
    // output: Student{ FirstName = Ockert, LastName = du Preez, Age = 43 }
}
```

前面的示例中使用位置参数来声明记录的属性，并在创建实例时初始化值。有关不可变和可变之间差异的更多信息，请参阅本章末尾的参考资料部分。

让我们看看另一个示例，这次演示 *值* 相等：

```
public record Student(string FirstName, string LastName,
string[] Subjects);
public static void Main()
{
    var subjects = new string[3];
    Student student1 = new("Ockert", "du Preez", subjects);
    Student student2 = new("Ockert", "du Preez", subjects);
    Console.WriteLine(student1 == student2); //True
    student1.Subjects[0] = "High Performance Enterprise Apps using C# and .NET";
    Console.WriteLine(student1 == student2); //True
    Console.WriteLine(ReferenceEquals(student1, student2));
    //False
}
```

这里发生了什么？让我们仔细看看。

在前面的代码段中，我们检查值相等。这意味着如果记录类型的两个变量的类型、所有属性值和字段值都匹配，则它们始终相等。

第一个检查结果为 true，因为 **FirstName**、**LastName** 和字符串数组的值也相同。第二个检查结果为 true。最后一个检查结果为 false，因为 student1 对象包含 student2 对象没有的科目。

### 关于记录的最后一个示例

让我们看看以下代码段：

```
public abstract record Student(string FirstName, string
LastName);
public record Instructor(string FirstName, string LastName,
string Subject)
    : Student(FirstName, LastName);
public static void Main()
{



### 仅初始化设置器

在前面的示例中，`Instructor` 记录继承自 `Student` 记录。记录不能从类继承，反之亦然。前面代码的输出是 `Instructor { FirstName = Ockert, LastName = du Preez, Subject = High Performance Enterprise Apps using C# and .NET }`。

仅初始化设置器提供一致的语法来初始化对象的成员。使用 C#，我们可以为属性和索引器创建 `init` 访问器，而不是 set 访问器。调用者随后可以使用属性初始化器语法在创建表达式中设置这些值。构造完成后，这些属性将变为只读。

这里是一个小示例：

```
public struct Student
{
    public string FirstName { get; init; }
    public string LastName { get; init; }
    public int Age { get; init; }
    public override string ToString() =>
        $"Name: {FirstName} Surname: {LastName} Age: {Age}";
}
```

声明之后，让我们设置它的值：

```
var student = new Student
{
    FirstName = "Ockert",
    LastName = "du Preez",
    Age = 43
};
```

现在这些值已被初始化和设置。这意味着我们无法在应用程序中稍后更改这些值，否则会导致错误。

### 顶级语句

顶级语句移除的不是不必要的代码，而是更多地从应用程序中隐藏不必要的代码。让我们仔细看一下。

大多数应用程序都有一个包含应用程序 `Main` 方法的 `Program.cs` 文件。它通常如下所示：

```
using System;
namespace NameOfNamespace
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello BpB!");
        }
    }
}
```

当我们仔细观察这段代码时，似乎有很多 *什么也不做* 的样板代码，因为这里唯一真正有价值的代码行是：`Console.WriteLine("Hello BpB!");`。

使用顶级语句，我们可以用以下内容替换所有样板代码：

```
using System;
Console.WriteLine("Hello World!");
```

我们甚至可以通过排除 using 指令来使其更短：

```
System.Console.WriteLine("Hello World!");
```

这里的缺点是，应用程序中只有一个文件可以使用顶级语句。

### 新的 Interop 功能

新的 Interop 功能（将在 *第 12 章：克服 InterOp 挑战* 中详细介绍）包括以下内容：

- 原生大小整数
- 函数指针
- 省略 localsinit 标志

让我们深入了解。

### 原生大小整数

原生大小整数是一种大小特定于平台的整数。在 32 位硬件上，它是 32 位；在 64 位硬件上，它是 64 位。`nint`（由 `System.IntPtr` 表示）和 `nuint`（由 `System.UIntPtr` 表示）是表示原生有符号和原生无符号整数的新关键字。有符号整数可以包含负整数，而无符号整数只能包含非负整数。

### 函数指针

函数指针提供了一种简便的语法来访问 **中间语言 (IL)** 操作码、IL 指令 `ldftn` 和 `calli`。`ldftn` 将指向本机代码的非托管指针压入栈中。`call` 调用求值栈上指示的方法。您可以使用新的 `delegate*` 语法声明函数指针。

有关非安全代码的更多信息，请参阅本章末尾的 *参考资料* 部分。

### 省略 localsinit 标志

通过添加 `System.Runtime.CompilerServices.SkipLocalsInitAttribute` 特性，我们可以告诉编译器不要生成 `localsinit` 标志。该标志告诉 **公共语言运行时 (CLR)** 将所有局部变量初始化为 0。将所有局部变量初始化为 0 在某些场景中会对性能产生影响，例如使用 `stackalloc`（在堆栈上分配一块内存）。

### 完善与收尾功能

使用完善与收尾功能，当创建对象的类型已知时，可以省略 new 表达式内部的类型。让我们看一个示例：

```
private List<Subjects> subjects = new();
```

在这里，C# 已经知道 subjects 是 **学科** 的列表，因此无需将其声明为：

```
private List<Subjects> subjects = new List<Subjects>();
```

接下来，让我们在下一个示例中查看目标类型的 new：

```
public Student GetGrades(int Year, Subjects subjects)
//Signature of GetGrades method
var grades = student.GetGrades(2021, new()); //Call
```

在这里，类型 **学科** 是已知的，无需包含类型表达式。我们还可以将此功能与 `init` 仅属性结合起来，如下所示初始化新对象：

```
Student student = new() { FirstName = "Ockert" };
```

### 模式匹配增强

模式匹配是一种技术，用于测试表达式以确定其是否具有某些特征。这些特征包括以下内容：

- 空检查
- 类型测试
- 特定值

每个特征的示例和说明如下。

### 空检查

我们执行空检查以确保值不是 null（空、无）。这是一个简短的示例：

```
int? Age = 43;
if (Age is int number)
{
    Console.WriteLine($"The nullable int 'Age' has the value {number}");
}
else
{
    Console.WriteLine("The nullable int 'Age' doesn't hold a value");
}
```

在这种声明模式中，我们测试变量 Age 的类型并将其分配给新变量 number。这是另一个示例：

```
string? Subject = "High Performance Enterprise Apps using C# and .NET";
if (Subject is not null)
{
    Console.WriteLine(Subject);
}
```

在前面的示例中，我们使用 is not null 检查。这意味着如果 subject 包含值，则将其写入控制台；否则，不会。

### 类型测试

类型测试用于测试变量是否匹配给定类型。例如：

```
public static T Subjects<T>(IEnumerable<T> subjects)
{
    if (subjects is IList<T> subs)
    {
        return subs[subs.Count];
    }
    else if (subjects is null)
    {
        throw new ArgumentNullException(nameof(subjects),
            "Subjects can't be null.");
    }
    else
    {
        int NumberOfSubjects = subjects.Count();
        return subjects.First();
    }
}
```

前面的代码段检查变量 subjects 是否非空并实现 System.Collections.Generic.IList<T>。如果测试成功，它将使用 ICollection<T> 的 Count 方法返回 subjects 的数量。

### 特定值

我们可以测试变量是否匹配特定值，例如：

```
public Subject GetSubjects(string sub) =>
sub switch
{
    "High Performance Enterprise Apps using C# and .NET" =>
    CalcGradesForSubjectHigh(),
    "Building Cross-Platform Modern Apps using Visual Studio Code (VS Code)" => CalcGradesForSubjectBuilding(),
    "JavaScript for Gurus" => CalcGradesForSubjectJavaScript(),
    "Visual Studio 2019 In-Depth" =>
    CalcGradesForSubjectVisual(),
    _ => throw new ArgumentException("Invalid string value for sub", nameof(sub)),
};
```

在这个测试中，我们检查名为 sub 的参数的值，并根据其值调用不同的方法。

### C# 模式匹配增强

C# 包含相当多的增强功能。它们包括以下内容：

- 带括号的模式
- 合取 and 模式
- 析取 or 模式
- 否定 not 模式
- 关系模式

让我们仔细看看它们。

### 带括号的模式

模式内的括号丰富了模式语法并使条件更清晰。请看下面的语句：

```
public static string Grade(float percentage) =>
    percentage is >= 50 and < 74 or >= 75 and <= 100;
```

这是一个用于测试 percentage 值的小测试。如果 percentage 在 50 到 74 之间或 75 到 100 之间，则必须发生某些事情。但这读起来比较困难，所以让我们使用括号来使其读起来更好：

```
public static string Grade(float percentage) =>
    percentage is (>= 50 and <= 74) or (>= 75 and <= 100);
```

现在，清楚地知道测试什么了。

### 合取 and 模式

当两个模式都匹配表达式时，此模式匹配该表达式。例如：

```
Console.WriteLine(Grades(10)); //Between 0 and 14
Console.WriteLine(Grades(41)); //Between 40 and 59
Console.WriteLine(Grades(72)); //Between 60 and 100
static string Grades(float percentage) => percentage switch
{
    < 0 => " 0",
    >= 0 and < 15 => "Between 0 and 14",
    >= 15 and < 30 => "Between 15 and 29",
    >= 40 and < 60 => "Between 40 and 59",
    >= 60 and <= 100 => "Between 60 and 100",
    double.NaN => "Not a Number",
};
```

在这个示例中，我们检查给定数字是否在某个范围内，例如，大于或等于 15 **且** 小于 30。

### 析取 or 模式

当任一模式匹配表达式时，此模式匹配该表达式，例如：

```
Console.WriteLine(GetFoodType("Tomato")); //Fruit
Console.WriteLine(GetFoodType("Beef")); //Meat
```





Console.WriteLine(GetFoodType("Cabbage")); //Vegetable
static string GetFoodType(string food) => food switch
{
    "Orange" or "Apple" or "Tomato" => "Fruit",
    "Pork" or "Beef" or "Mutton" => "Meat",
    "Cabbage" or "Carrot" or "Pumpkin" => "Vegetable",
    _ => throw new ArgumentOutOfRangeException(nameof(food),
    $"food must contain a value."),
};

如果输入的是 Orange、Apple 或 Tomato，则输出为 Fruit。如果输入的是 Pork、Beef 或 Mutton，则输出 Meat，Vegetable 同理。

### 否定 not 模式

这是一种模式，当否定模式与表达式不匹配时，它会匹配该表达式。示例如下：

```
if (Subject is not null)
{
    //Does something only if Subject is not null
}
```

### 关系模式

此模式将表达式结果与常量进行匹配。例如：

```
Console.WriteLine(Grades(100)); //Greater than or equals to 100
Console.WriteLine(Grades(77)); // Less than or equals to 99
static string Grade(float percentage) => percentage switch
{
    >= 100 => "Greater than or equals to 100",
    <= 99 => "Less than or equals to 99",
    >= 60 and < 100 => "Between 60 and 100",
    double.NaN => "Not a Number",
};
```

在此示例中，我们使用关系运算符 <、>、<= 或 >= 来测试给定数字的值。

### 结论

在本章中，我们探讨了 C# 的激动人心的新增和增强功能。我们介绍了 records，records 定义了一种引用类型，提供用于封装数据的内置功能。我们还研究了顶层语句，以消除不必要的开销。最后，我们查看了整数的 Interop 更改和模式增强功能。

在即将到来的章节中，我们将开始代码性能部分，并直接深入探讨数据类型及其对构建高性能应用程序的重要性。

### 要点

- 关系模式匹配生成常量的表达式。
- 模式内的括号丰富了模式语法，并使条件更清晰。
- 类型测试用于测试变量是否匹配给定类型。
- 原生大小整数是特定于平台大小的整数。

### 问题

- 1. Init only 设置符有什么作用？
- 2. 定义位置参数一词。
- 3. localsinit 标志的用途是什么？
- 4. 解释 Fit and Finish 功能的目的。

### 答案

- 1. Init only 设置符提供一致的语法来初始化对象的成员。
- 2. 位置参数在前面的示例中用于声明 record 的属性，并在创建实例时初始化值。
- 3. 此标志告诉公共语言运行库 (CLR) 将所有局部变量初始化为 0。
- 4. 借助 fit and finish 功能，当创建对象的类型已知时，可以省略 new 表达式内的类型。

### 关键术语

- 函数指针
- 空检查
- 合取 and 模式
- 析取 or 模式
- 否定 not 模式

### 参考资料

- [不可变与可变](https://www.infoworld.com/article/3564161/how-to-use-immutability-in-csharp.html)
- [不安全代码](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code)

## 第 4 章

## 使用数据类型

### 简介

了解数据类型的正确用法至关重要，尤其是在大型应用程序中。了解每个变量在内存中占用的大小可以帮助相应地规划程序。如果数据类型使用不当，可能会导致瓶颈（瓶颈是指应用程序或计算机的容量受限于单个组件的情况），从而降低性能，并导致程序中所有指令的吞吐量最低，或者产生错误结果。这将导致程序失败，最终导致用户采用失败。

### 结构

将涵盖以下主题：

- 数据类型定义
- 为正确目的选择正确的数据类型

### 目标

我们将学习什么是数据类型。我们还将研究每种数据类型的取值范围及其在内存中占用的空间。

### 数据类型定义

数据类型是与数据片段相关联的属性，用于告诉计算机系统如何解释其值。数据类型对于确保所需对象包含正确值是必要的，因此从某种意义上说，它描述了需要放入对象的信息以及可以对其执行的操作。

这一点至关重要，因为在场景中使用错误的数据类型可能会导致大量异常。例如，当对象需要数值时，我们不能尝试放入字符串（字符集）值，因为这会产生错误。同样，当对象期望整数（整数）时，我们却尝试放入小数值。这将导致错误结果，甚至可能引发异常。

C# 数据类型有两大类，如下所示：

- 值类型
- 引用类型

让我们来看看它们的区别。

### 值类型

值类型的变量直接包含其数据。这意味着每个值类型变量都有自己的数据副本，对一个值类型变量的任何操作都不会影响其他值类型变量。当赋值、将参数传递给方法以及方法返回结果时，值类型变量会被复制到另一个值类型变量中。

下面是一个展示值类型变量实际运行的简短示例：

```
using System;
public struct MonthsAndYearsStruct
{
    public int Months;
    public int Years;
    public ChangeValue(int m, int y) => (Months, Years) = (m,
    y);
    public override string ToString() => $"({Months},
    {Years})";
}
public class Program
{
    public static void Main()
    {
    var months = new MonthsAndYearsStruct(7, 1978);
    var years = months;
    MonthsAndYearsStruct.Years = 2021;
    Console.WriteLine($"nameof(months) after
    {nameof(years)} is modified: {months}");
    Console.WriteLine($"nameof(years): {years}");
    Display(years);
    Console.WriteLine($"nameof(years) after passing to a
    method: {years}");
    }
    private static void Display(MonthsAndYearsStruct my)
    {
    my.Months = 12;
    Console.WriteLine($"Months mutated in a method: {my}");
    }
}
// Expected output:
// months after years is modified: (7, 1978)
// years: (7, 2021)
// Months mutated in a method: (12, 1978)
// years after passing to a method: (7, 2021)
```

在此，我们在不同场景下不断更改整数变量的值，彼此互不影响。下表显示了 C# 值类型：

| C# 类型关键字 | 类型 | 描述 |
|---|---|---|
| bool | System.Boolean | 值可以是 true 或 false。 |
| byte | System.Byte | 值可以是 0 到 255 之间的任何数字 |
| sbyte | System.SByte | 值可以是 -128 到 127 之间的任何数字 |
| char | System.Char | 值可以包含 Unicode UTF-16 字符。如果您不熟悉 Unicode 或 UTF，请参阅本章末尾的参考资料部分。 |
| decimal | System.Decimal | 值可以是 ±1.0 × 10–28 到 ±7.9228 × 10^28 之间的任何数字 |
| double | System.Double | 值可以是 ±5.0 × 10–324 到 ±1.7 × 10^308 之间的任何数字 |
| float | System.Single | 值可以是 ±1.5 × 10–45 到 ±3.4 × 10^38 之间的任何数字 |
| int | System.Int32 | 值可以是 -2,147,483,648 到 2,147,483,647 之间的任何数字 |
| uint | System.UInt32 | 值可以是 0 到 4,294,967,295 之间的任何数字 |
| nint | System.IntPtr | 请参阅第 3 章：C# 中的新增和改进功能 |
| nuint | System.UIntPtr | |
| long | System.Int64 | 值可以是 -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 之间的任何数字 |
| ulong | System.UInt64 | 值可以是 0 到 18,446,744,073,709,551,615 之间的任何数字 |
| short | System.Int16 | 值可以是 -32,768 到 32,767 之间的任何数字 |
| ushort | System.UInt16 | 值可以是 0 到 65,535 之间的任何数字 |

表 4.1：值数据类型

现在，让我们来看看引用类型。

### 引用类型

引用类型的变量存储对其数据的引用。这意味着它们不实际持有值，只持有一个引用。作为引用类型，两个变量可以引用同一个对象，对一个变量的操作可能会影响另一个变量引用的对象。

下面是一些展示引用类型变量实际运行的简短示例：

### 对象类型示例

下面的示例演示了对象类型的用法及其一些最流行的内置方法：

```
using System;
// The Point class is derived from System.Object.
class Point
{
    public int ptX, ptY;
    public Point(int x, int y)
    {
        this.ptX = x;
```





```csharp
this.ptY = y;
} //Point Class is Derived (inherited) from System.Object
public override bool Equals(object objToTest) //Test if
Objects are the same
{
if (objToTest.GetType() != this.GetType()) return false;
var objXY = (Point) objToTest;
return (this.ptX == objXY.ptX) && (this.ptY == objXY.ptY);
}
// Return the XOR of the x and y fields.
public override int GetXOR()
{
return ptX ^ ptY; // XOR ptX and ptY
}
public override string ToString() //Object's value as
String
{
return $"({ptX}, {ptY})";
}
public Point Copy()
{
return (Point) this.MemberwiseClone(); //Define a
ShallowCopy
}
}
public sealed class MyApplication
{
static void Main()
{
var ptPoint1 = new Point(78, 7);
var ptPoint2 = ptPoint1.Copy();
var ptPoint3 = ptPoint1;
Console.WriteLine(Object.ReferenceEquals(ptPoint1,
ptPoint2));
Console.WriteLine(Object.Equals(ptPoint1, ptPoint2));
Console.WriteLine(Object.ReferenceEquals(ptPoint1,
ptPoint3));
Console.WriteLine($"ptPoint1's value is: {ptPoint1.ToString()}");
}
// Expected output:
//
// False
// True
// True
// ptPoint1's value is: (78, 7)
//
```

接下来，让我们看看字符串类型

### 字符串类型示例

以下示例利用 **字符串** 对象的 **长度** 属性来确定字符串的长度。此示例展示了三种不同的实现方式：

```
string strTemp = "Ockert du Preez"; //15
Console.WriteLine("\n1) The length of '{0}' is {1}", strTemp,
strTemp.Length);
Console.WriteLine("\n2) The length of '{0}' is {1}", "Ockert",
"Ockert".Length); //6
int intLength = strTemp.Length;
Console.WriteLine("\n3) The length of '{0}' is {1}", strTemp,
intLength);
// Expected output:
// 1) The length of 'Ockert du Preez' is 15
// 2) The length of 'Ockert' is 6
// 3) The length of 'Ockert du Preez' is 15
```

我们将稍后深入探讨每种类型。下表显示了 C# 引用类型：

| C# 类型关键字 |
|---|
| class |
| interface |
| delegate |
| record |
| dynamic |
| object |
| string |

表 4.2：引用类型

### 为正确目的选择正确的数据类型

为正确目的选择正确的数据类型不仅涉及了解每种数据类型能做什么和能容纳什么，还涉及通过选择正确目的可以节省多少内存。这一点尤其适用于值类型。开发人员（和初学者）可能是懒惰的生物，仅仅为了完成当前模块或问题，就会简单地选择一种数值数据类型，而不一定是正确的类型。

这会导致正在编写的应用程序、服务或网站使用比应该多得多的资源。让我们看看如何可能克服这一点。首先，让我们看看每种数据类型占用的内存。下表显示了值类型及其占用的内存空间：

| C# 类型关键字 | .NET 类型 | 内存空间 |
|---|---|---|
| bool | System.Boolean | 2 字节 |
| byte | System.Byte | 1 字节 |
| sbyte | System.SByte | 1 字节 |
| char | System.Char | 2 字节 |
| decimal | System.Decimal | 16 字节 |
| double | System.Double | 8 字节 |
| float | System.Single | 4 字节 |
| int | System.Int32 | 4 字节 |
| uint | System.UInt32 | 4 字节 |
| long | System.Int64 | 8 字节 |
| ulong | System.UInt64 | 8 字节 |
| short | System.Int16 | 2 字节 |
| ushort | System.UInt16 | 2 字节 |

表 4.3：值类型的内存空间

表 4.3 清楚地展示了变量创建时分配了多少内存空间。在非常小的应用程序中，这不应该有太大区别，因为应用程序本身很小，但这取决于系统资源。

在较大的应用程序中，内存肯定会成为一个问题。有工具和分析器可以帮助检测这些问题，我们将在本书过程中介绍。让我们看一个小示例：

```
using System;
public class FactorialExample
{
    public static void Main(string[] args)
    {
        int i;
        int Factorial = 1;
        int InputNumber;
        Console.Write("Enter a Number: ");
        InputNumber = int.Parse(Console.ReadLine());
        for(i = 1; i <= InputNumber; i++)
        {
            Factorial = Factorial * i;
        }
        Console.Write("Factorial of " + InputNumber + " is: " +
        Factorial);
    }
}
```

在前一个示例中，我们处理阶乘。阶乘是小于或等于给定正整数的所有正整数的乘积。例如：

- 例如：4!（阶乘）= 4 * 3 * 2 * 1 = 24
- 6!（阶乘）= 6 * 5 * 4 * 3 * 2 * 1 = 720
- 7!（阶乘）= 7 * 6 * 5 * 4 * 3 * 2 * 1 = 5040

78!（阶乘）= 1132428117 8206297831 14575211587 3204622873 1749579488 2519900489 6282566883 5325234200 7662450862 1317734400 0000000000 000000

对于不超过 5 的较小数字，byte 非常合适。8 的阶乘适合 short，但 9 的阶乘必须是整数数据类型。然后，看看 78 的阶乘。那是一个有 116 位数字的巨大数字！

在类似前面的示例中，限制用户可以输入的内容很重要。如果用户可以输入任何数字，程序将抛出异常。此外，取决于用户 PC 的资源，计算像 78 阶乘这样的大数字将花费大量处理时间、CPU 和内存资源。

让我们看看另一个简单的示例：

```
using System;
public class FactorialExample
{
    public static void Main(string[] args)
    {
        long Age;
        int Months;
        Console.Write("Enter an Age: ");
        Age = long.Parse(Console.ReadLine());
        Console.Write("Enter a Month: ");
        Months = int.Parse(Console.ReadLine());
        Console.Write("Month = " + Months + " Age = " + Age);
    }
}
```

### 这里有什么问题？

变量 Age 声明为 long，变量 Month 声明为 integer。这些是错误的数据类型。如表 4.1 所示，long 和 int 的范围远大于输入内容。此外，如表 4.3 所示，long 和 integer 在内存中的大小分别为 8 字节和 4 字节。如果我们将数据类型更改为 byte，在这种情况下，两个变量将共同占用 2 字节内存，而它们目前占用 12 字节内存。现在，节省 10 字节似乎不多；现在，想象这个程序有一百个不同的类，每个类都使用了错误的数据类型，使用正确的数据类型可能节省数百字节！

### 转换

当一种数据类型的值转换为另一种时，会发生类型转换或强制转换。例如，在转换数值数据类型时，C# 会执行自动类型转换。如果两个值的数据类型不可比较，则应发生显式类型转换；也就是说，需要显式转换它们。

接下来是隐式类型转换示例：

```
using System;
namespace ImplicitCastingEx{
class CastImplicitly {
public static void Main(String []args)
{
int intAge = 43;
long lngAge = intAge; //This works because int is smaller
as long and fits nicely in it
float fltAge = lngAge; //Also works nicely as long and
fits nicely in float
Console.WriteLine("Int value " + intAge);
Console.WriteLine("Long value " + lngAge);
Console.WriteLine("Float value " + fltAge) ;
}
}
}
//Expected Output:
//Int value 78
//Long value 78
//Float value 78
```

接下来是显式类型转换示例：

```
using System;
namespace ExplicitCastingEx{
class CastImplicitly {
public static void Main(String []args)
{
    double dblPie = 3.14159265359;
    int intPie = (int)dblPie; //Explicit Conversions with
    (int)
    Console.WriteLine("Value of intPie is " + intPie);
    }
}
//Expected Output:
//Int value 3, because casting from double to integer removes
the decimal
```

### 结论

在本章中，我们探讨了数据类型。我们了解了为什么大小很重要，尤其是在内存中，以及每种数据类型的范围是什么。我们还快速了解了数据类型的转换过程：隐式强制转换和显式强制转换。

在即将到来的章节中，我们将从第 3 章：C# 的改进功能中断开的地方继续，并专注于模式匹配。

### 要点

- 数据类型有不同的范围以满足任何需求。
- 数据类型在内存中占用不同的空间。
- 当两种数据类型兼容时，会发生自动类型转换。
- 当两种数据类型不兼容时，会发生自动类型转换。

### 问题

- 1. 列举三种值数据类型。
- 2. 引用数据类型和值数据类型有什么区别？
- 3. 定义 uint 术语？





### Answers

- 1. 请参阅表 4.1
- 2. 值类型的变量直接包含其数据，而引用类型的变量存储对其数据的引用。
- 3. 值可以是 0 到 4,294,967,295 之间的任意数字

### Key terms

- 值类型
- 引用类型
- 隐式转换
- 显式转换

### References

- Unicode: https://docs.microsoft.com/en-us/dotnet/standard/base-types/character-encoding-introduction
- 浅拷贝: https://www.c-sharpcorner.com/UploadFile/56fb14/shallow-copy-and-deep-copy-of-instance-using-C-Sharp/
- 按位和移位运算符: https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/bitwise-and-shift-operators

## 第 5 章

## Enhancing Pattern Matching

### Introduction

使用代码时，精确了解特定语言能做什么以及具有哪些功能至关重要。C# 一直能够进行良好的模式匹配，但 C# 已将模式匹配提升到了一个新水平。

### Structure

将涵盖以下主题：

- 带括号的模式
- 合取 and 模式
- 析取 or 模式
- 否定 not 模式
- 关系模式

### Objective

本章的目标是介绍 C# 中的模式匹配。我们将查看各种模式，包括带括号的、关系模式以及“and、or 和 not”模式。

### Parenthesized patterns

模式内的括号丰富了模式的语法，并使条件更清晰。请查看以下语句：

```
public static string Grade(float percentage) =>
percentage is >= 50 and <= 74 or >= 75 and <= 100;
```

这是一个用于测试百分比值的小测试。如果百分比在 50 到 74 之间或 75 到 100 之间，则必须发生某些事情。但这读起来比较困难，因此让我们使用括号来使其读起来更好：

```
public static string Grade(float percentage) =>
percentage is (>= 50 and <= 74) or (>= 75 and <= 100);
```

现在，清楚地知道正在测试什么了。

### Conjunctive and patterns

当两个模式都匹配表达式时，此模式匹配该表达式。
For example:

```
Console.WriteLine(Grades(10)); //Between 0 and 14
Console.WriteLine(Grades(41)); //Between 40 and 59
Console.WriteLine(Grades(72)); //Between 60 and 100
```

```
static string Grades(float percentage) => percentage switch
{
    < 0 => "0",
    >= 0 and < 15 => "Between 0 and 14",
    >= 15 and < 30 => "Between 15 and 29",
    >= 40 and < 60 => "Between 40 and 59",
    >= 60 and <= 100 => "Between 60 and 100",
    double.NaN => "Not a Number",
};
```

在此示例中，我们检查给定数字是否在某个范围内，例如，大于或等于 15 且小于 30。

### Disjunctive or patterns

当任一模式匹配表达式时，此模式匹配该表达式，例如：

```
Console.WriteLine(GetFoodType("Tomato")); //Fruit
Console.WriteLine(GetFoodType("Beef")); //Meat
Console.WriteLine(GetFoodType("Cabbage")); //Vegetable
```

```
static string GetFoodType(string food) => food switch
{
    "Orange" or "Apple" or "Tomato" => "Fruit",
    "Pork" or "Beef" or "Mutton" => "Meat",
    "Cabbage" or "Carrot" or "Pumpkin" => "Vegetable",
    _ => throw new ArgumentOutOfRangeException(nameof(food),
    $"food must contain a value."),
};
```

如果输入了 Orange、Apple 或 Tomato 之一，则输出将为 Fruit。如果输入了 Pork、Beef 或 Mutton 之一，则输出将为 Meat，Vegetable 也是同样的原理。

### Negated not patterns

这是一种模式，当否定的模式不匹配表达式时匹配该表达式。这是一个示例：

```
if (Subject is not null)
{
    //Does something only if Subject is not null
}
```

### Relational patterns

此模式将表达式结果与常量匹配。例如：

```
Console.WriteLine(Grades(100)); //Greater than or equals to 100
Console.WriteLine(Grades(77)); // Less than or equals to 99
static string Grade(float percentage) => percentage switch
{
    >= 100 => "Greater than or equals to 100",
    <= 99 => "Less than or equals to 99",
    >= 60 and <= 100 => "Between 60 and 100",
    double.NaN => "Not a Number",
};
```

在此示例中，我们使用关系运算符：<、>、<= 或 >= 来检查给定数字的值。

### Practical

让我们实际应用所有这些内容。我们将先创建一个控制台应用程序，然后将每个部分的代码添加到其中。请按照以下步骤操作：

- 1. 打开 Visual Studio 2019。
- 2. 创建新项目，如下图 5.1 所示：

![](img/edfb5378285ba909749703ad118a8778_74_0.png)

图 5.1：创建新项目

- 3. 将新项目命名为 Pattern_Ex。
- 4. 编辑 Program.cs 文件，使其类似于以下代码：

```
using System;

namespace Pattern_Ex
{
    class Program
    {
        static void Main(string[] args)
        {
            char c = 't';
            if ((c is >= 'a' and <= 'z') or (>= 'A' and <= 'Z')))
                Console.WriteLine("Alphabetical Letter");
        }
    }
}
```

由于我们使用 .NET 5 或更高版本以与 C# 兼容，可能会出现错误。要修复此问题，请按照以下步骤操作：

- 1. 通过单击 Project | 项目名称（在本例中为 Pattern_Ex）| Properties 打开项目的属性页。
- 2. 确保选中了 Application 选项卡。
- 3. 单击目标框架下拉列表。请注意，列表中未显示 .NET Framework 5 和 6。
- 4. 单击安装其他框架：

![](img/edfb5378285ba909749703ad118a8778_75_0.png)

图 5.2：安装其他框架

这将打开一个带有 URL 的浏览器页面：https://dotnet.microsoft.com/download/visual-studio-sdks?utm_source=getdotnetsdk&utm_medium=referral，允许我们下载最新版本的 .NET SDK（软件开发工具包）：

| 版本 | 状态 | Visual Studio 2017 SDK | Visual Studio 2019 SDK | 运行时 | 发行说明 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| .NET 6.0 | 预览 | N/A | N/A | .NET 运行时 6.0... | 发行说明 |
| .NET 5.0 | 当前 | N/A | .NET 5.0 SDK... | .NET 运行时 5.0... | 发行说明 |
| .NET Core 3.1 | 长期支持 | N/A | .NET Core 3.1 SDK... | .NET 运行时 3.1... | 发行说明 |
| .NET Core 3.0 | 已结束生命周期 | N/A | .NET Core 3.0 SDK... | .NET 运行时 3.0... | 发行说明 |
| .NET Core 2.2 | 已结束生命周期 | .NET Core 2.2 SDK... | .NET Core 2.2 SDK... | .NET 运行时 2.2... | 发行说明 |

图 5.3：.NET SDK 下载页面

- 5. 选择要安装的版本（例如：.NET 5 或 .NET 6），单击它进行安装。
- 6. 下载完成后，双击它以启动安装过程：

![](img/edfb5378285ba909749703ad118a8778_76_0.png)

图 5.4：安装 .NET SDK

- 7. 单击 Install。将显示类似于图 5.5 的屏幕：

![](img/edfb5378285ba909749703ad118a8778_77_0.png)

图 5.5：安装 .NET 运行时

- 8. 安装完成后，单击 Close。
- 9. 返回下载页面，同时下载运行时。
- 10. 单击 Install。
- 11. 如有必要，重新启动 Visual Studio。

在 Visual Studio 2019 中，通过选择 Tools | Options | Preview Features 确保启用了启用 .NET Core SDK 预览版的选项。

在 Visual Studio 2019 预览版中，可以跳过上一步，因为所有预览功能均已安装。

### Conclusion

在本章中，我们专注于 C# 最受期待的模式匹配功能。正如我们所见，它们非常强大且多功能。在下一章中，我们将学习各种集合类型、装箱、拆箱和线程安全。

### Points to remember

- 模式匹配是一种技术，通过测试表达式来确定它是否具有某些特征。
- 模式内的括号丰富了模式的语法，并使条件更清晰。
- 当两个模式都匹配表达式时，合取 and 模式匹配该表达式。
- 需要 .NET Framework 5 或更高版本才能实现这些类型的模式匹配。

### Questions

- 1. 解释术语：析取 or 模式。
- 2. 定义术语：关系模式。
- 3. 解释：否定 not 模式

### Answers

- 1. 当任一模式匹配表达式时，此模式匹配该表达式。
- 2. 此模式将表达式结果与常量匹配。
- 3. 这是一种模式，当否定的模式不匹配表达式时匹配该表达式。

### Key terms

- 带括号的模式
- 合取 and 模式
- 析取 or 模式
- 否定 not 模式
- 搜索路径

### References





- C#: Switch 表达式中的模式匹配: https://www.thomasclaudiushuber.com/2021/02/25/c-9-0-pattern-matching-in-switch-expressions/

- 模式匹配概述: https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/functional/pattern-matching

## 第 6 章 正确使用集合

### 简介

集合对于任何应用程序都至关重要。集合可以根据需求以多种强大的方式存储信息列表。然而，关键问题是知道何时使用它们以及为何使用它们。

### 结构

以下主题将被涵盖：

- 集合类型
- 装箱问题
- 线程安全
- 指南

### 目标

本章的目标是学习如何正确使用集合。我们将了解各种集合类型及其用途。然后，我们将查看集合中的一些指南、线程安全和装箱问题。

### 集合类型

.NET 中提供了许多不同的集合类型。表 6.1 简要说明了它们，之后我们将稍后深入探讨每种类型。

| 集合类型 | 简要描述 |
|---|---|
| ArrayList | 可以动态增大大小的数组 |
| BitArray | 表示位的布尔值数组 |
| CaseInsensitiveComparer | 确定两个对象（不区分大小写）是否相等 |
| CaseInsensitiveHashCodeProvider | 使用哈希算法忽略字符串的大小写 |
| CollectionBase | 强类型集合 |
| Comparer | 区分大小写的两对象比较器 |
| DictionaryBase | 强类型的键/值对集合 |
| Hashtable | 基于每个键的哈希代码的键/值对集合 |
| Queue | 先进先出集合 |
| ReadOnlyCollectionBase | 强类型非泛型只读集合 |
| SortedList | 可通过键或索引访问的键/值集合 |
| Stack | 后进先出集合 |
| StructuralComparisons | 对两个集合执行结构比较 |
| List | 可通过索引访问的强类型列表 |
| LinkedList | 双向链表 |
| Dictionary | 键和值的集合 |
| ConcurrentQueue | 线程安全的先进先出集合 |
| ConcurrentStack | 线程安全的后进先出集合 |
| ImmutableQueue | 不可变队列（一旦创建队列，就无法更改） |
| ImmutableStack | 不可变栈 |
| StringCollection | 字符串集合 |
| ImmutableArray | 不可变数组 |
| ListDictionary | 专用列表。本章后面将详细介绍 |
| StringDictionary | 具有强类型键和字符串类型值的哈希表 |
| SortedDictionary | 排序的键和值对 |
| ImmutableHashSet | 不可变哈希集 |
| ImmutableDictionary | 不可变字典 |
| ImmutableSortedSet | 不可变排序集 |
| ImmutableSortedDictionary | 不可变排序字典 |
| NameObjectCollectionBase | 字符串键和对象值的基类 |
| NameValueCollection | 字符串类型键和值的集合 |
| KeyedCollection | 其键嵌入在值中的集合的基类 |
| ImmutableList | 不可变列表 |

表 6.1: .NET 集合类型

以下是最常用集合的一些小示例。请注意，所有这些示例都可以通过在 Visual Studio 中创建控制台应用程序来完成。

### ArrayList

**ArrayList** 的示例如下：

```
using System;
using System.Collections;
public class ArrayList_Ex {
public static void Main() {
ArrayList aList = new ArrayList(); //Create and initialize new ArrayList.
aList.Add("Summer");
aList.Add("Autumn");
aList.Add("Winter");
aList.Add("Spring");
DisplayValues(aList);
}
public static void DisplayValues( IEnumerable tmpList ) {
foreach (Object obj in tmpList)
Console.Write("{0}", obj);
Console.ReadLine();
}
}
```

创建了一个 ArrayList，并将项目存储到其中。最后，借助 DisplayValues 方法，控制台打印 ArrayList 的内容。

### BitArray

BitArray 的示例如下：

```
using System;
using System.Collections;
public class BitArray_Ex {
public static void Main() {
int[] arrInts = new int[5] {3, 4, 5, 6, 7};
BitArray bArray = new BitArray(arrInts);
}
}
```

我们创建一个整数数组，然后使用整数数组填充 BitArray。

### CaseInsensitiveComparer 和 CaseInsensitiveHashCodeProvider

这两个集合的用法示例如下：

```
using System;
using System.Collections;
using System.Globalization;
public class Comparer_Ex {
public static void Main() {
Hashtable hashNormal = new Hashtable(); //Create a Hashtable
hashNormal.Add("ONE", "Summer");
hashNormal.Add("TWO", "Autumn");
hashNormal.Add("THREE", "Winter");
hashNormal.Add("FOUR", "Spring");
//Hashtable with case-insensitive code provider and case-insensitive comparer
Hashtable hashCompare = new Hashtable( new CaseInsensitiveHashCodeProvider(), new CaseInsensitiveComparer());
hashCompare.Add("ONE", "Summer");
hashCompare.Add("TWO", "Autumn");
hashCompare.Add("THREE", "Winter");
hashCompare.Add("FOUR", "Spring");
// Search for a key in both Hashtables
Console.WriteLine("ONE is in hashNormal: {0}",
    hashNormal.ContainsKey("one"));
Console.WriteLine("ONE is in hashCompare: {0}",
    hashCompare.ContainsKey("one"));
}
}
```

我们创建两个 Hashtable 并在两者中存储相同的信息。然后，我们在两个 Hashtable 中搜索一个键。结果分别为 false 和 true。原因在于第一个 Hashtable 期望具有精确大小写的键，而第二个忽略所搜索键的大小写并返回 true。

### Queue

如何在队列中存储项目并访问它们的示例如下：

```
using System;
using System.Collections;
public class Queue_Ex {
public static void Main() {
Queue qQueue = new Queue(); //Create and initialize a new Queue
qQueue.Enqueue("Summer");
qQueue.Enqueue("Autumn");
qQueue.Enqueue("Winter");
qQueue.Enqueue("Spring");
DisplayValues(qQueue);
}
public static void DisplayValues(IEnumerable tmpQue) {
foreach (Object obj in tmpQue)
Console.Write("{0}", obj);
Console.WriteLine();
}
}
```

我们使用 `Enqueue` 方法将项目添加到 `Queue`，然后使用 for 循环遍历项目，并借助 `DisplayValues` 方法显示它们。

### SortedList

`SortedList` 的快速示例如下：

```
using System;
using System.Collections;
public class SortedList_Ex {
public static void Main() {
SortedList sList = new SortedList(); //Create and initialize a new SortedList.
sList.Add("Third", "Summer");
sList.Add("First", "Autumn");
sList.Add("Fourth", "Winter");
sList.Add("Second", "Spring");
DisplayValues(sList);
}
public static void DisplayValues(SortedList tmpList) {
for ( int i = 0; i < tmpList.Count; i++ ) {
Console.WriteLine( "\t{0}:\t{1}", tmpList.GetKey(i), tmpList.GetByIndex(i) );
}
Console.ReadLine();
}
}
```

我们在这里做的是设置列表的键和值，因为这是一个排序列表；结果将如下所示：

- Summer
- Winter
- Spring
- Summer

### Stack

栈是后进先出列表，类似于一叠书。以下是如何在其中存储信息的小示例：

```
using System;
using System.Collections;
public class Stack_Ex {
public static void Main() {
Stack sStack = new Stack(); //Create and initialize a new Stack.
sStack.Push("Summer");
sStack.Push("Autumn");
sStack.Push("Winter");
sStack.Push("Spring");
DisplayValues(sStack);
}
public static void DisplayValues(IEnumerable tmpCollection) {
foreach (Object obj in tmpCollection)
Console.Write( " {0}", obj );
Console.ReadLine();
}
}
```

在存储并遍历栈中的项目后，**Console** 将显示结果。**Console** 将按以下顺序显示项目：

- Spring
- Winter
- Autumn
- Summer

本课末尾的 *参考文献* 部分为所有其他集合类型提供了更多见解。

### 何时选择哪种集合类型

为正确目的使用集合对性能至关重要。在本主题中，我们将快速探讨哪种集合类型适用于



用途：

| 考虑事项 | 使用的集合类型 |
|---|---|
| 检索值后丢弃元素的列表 | 任何 Queue 或 Stack 类 |
| 按特定顺序访问元素 | 任何 Queue、Stack 或 LinkedList 类 |
| 按索引访问元素 | 以下任一类：ArrayList、StringCollection、SortedList、StringDictionary、ListDictionary、StringDictionary、NameObjectCollectionBase 和 NameValueCollection 类 |
| 仅包含一个值 | 基于 IList 接口的任何集合 |
| 一个键和一个值 | 基于 IDictionary 接口的任何集合 |
| 一个键和多个值 | NameValueCollection 类 |
| 按哈希代码对元素排序 | Hashtable 类 |
| 按键排序 | SortedList 和 SortedDictionary 类 |
| 提供 Sort 方法的列表 | ArrayList 类 |
| 小型集合的快速搜索 | ListDictionary 类 |
| 快速搜索和快速检索 | 任何 Dictionary 类 |
| 仅字符串集合 | StringCollection 类 |

表 6.2：集合的正确用法

关于正确利用集合和内存的另一个重要主题。

### 装箱问题

装箱（隐式）只是将值类型转换为 object 类型或该值类型实现的任何接口类型的过程。拆箱（显式）从 object 中提取值类型。两者示例如下：

### 装箱

```
int iAge = 43;
object oAge = iAge; //iAge is boxed
```

### 拆箱

```
oAge = 43;
iAge = (int)oAge; //oAge is unboxed
```

以下是两者的示例

```
class Boxing_Ex
{
    static void Main()
    {
        int iAge = 43;
        //Copy value of iAge into object oAge.
        object oAge = iAge;
        //Change value of iAge.
        iAge = 78;
        System.Console.WriteLine("Value of iAge = {0}", iAge);
        System.Console.WriteLine("Value of oAge = {0}", oAge);
    }
}
```

输出将为：

```
Value of iAge = 78
Value of oAge = 43
```

请记住，装箱适用于值类型。

### 集合中的线程安全

如果我们回顾表 6.1，会看到一些并发集合，即 ConcurrentQueue 和 ConcurrentStack。ConcurrentQueue 和 ConcurrentStack 等属于 System.Collections.Concurrent 命名空间。

线程安全适用于多线程代码。多线程意味着程序可以在共享地址空间中同时在多个线程上执行代码。如果未妥善管理，跨多个线程运行并访问共享地址空间的代码可能导致死锁和异常行为。

下表显示可用的线程安全集合类：

| 线程安全集合类 | 描述 |
|---|---|
| BlockingCollection | 提供阻止和绑定功能 |
| ConcurrentBag | 无序对象集合 |
| ConcurrentDictionary | 由多个线程访问的键值对 |
| ConcurrentQueue | 先进先出集合 |
| ConcurrentStack | 后进先出集合 |
| OrderablePartitioner | 将可排序数据拆分为多个分区 |
| Partitioner | 提供常见的分区策略 |

表 6.3：线程安全集合类

示例如下。

### BlockingCollection

BlockingCollection 是一个线程安全的集合。使用它，多个线程可以并发地添加和删除数据。创建新的 BlockingCollection 实例：

```
BlockingCollection<int> bColl = new BlockingCollection<int>
(new ConcurrentBag<int>(), 10); //Set maximum items to 10 for
boundedCapacity parameter
```

添加新项有两种方式：

- 1. Add
- 2. TryAdd

Add 的示例：

```
BlockingCollection<int> bColl = new BlockingCollection<int>
(2);
bColl.Add(1);
bColl.Add(2); //Add two items to collection
```

TryAdd 的示例：

```
BlockingCollection<int> bColl = new BlockingCollection<int>
(2);
bColl.Add(1);
bColl.Add(2);
if (bColl.TryAdd(3, TimeSpan.FromSeconds(1)))
{
    Console.WriteLine("Added");
}
else
{
    Console.WriteLine("Not Added");
}
```

`TryAdd` 方法将额外的 `TimeSpan` 对象作为参数。这里，我们尝试添加第三项。如果无法添加第三项，则等待 1 秒并输出 `Not Added`。从集合中获取项也涉及两种方法，基本与之前相同。

### ConcurrentBag

表示一个线程安全的无序对象集合，并支持重复项。

初始化 `ConcurrentBag`：

```
ConcurrentBag<int> conBag = new ConcurrentBag<int>();
```

添加项：

```
conBag.Add(1);
conBag.Add(9);
conBag.Add(7);
conBag.Add(8);
```

从 `ConcurrentBag` 中获取项：

```
int iItem;
bool output = conBag.TryTake(out iItem);
```

最后，让我们看看集合正确使用的指南。

### 指南

| 不要 | 避免 | 考虑 | 推荐 |
|---|---|---|---|
| 在公共 API 中使用 List | 将 ICollection<T> 用作访问属性的参数 | 使用泛型基集合的子类 | 将最不专业化的类型用作参数 |
| 在公共 API 中使用 ArrayList | 将 ICollection 用作访问属性的参数 | 如果项具有唯一键，请使用键控集合 | 对表示读写集合的属性使用 Collection<T> |
| 在公共 API 中使用 Hashtable | 使用暗示特定实现的后缀 | 在低级 API 中使用数组 | 对表示读写集合的属性使用 Collection |
| 在公共 API 中使用 Dictionary 或 ArrayList | 在具有复杂 API 的类型上实现集合接口 | 在只读集合名称中使用 ReadOnly | 对表示只读集合的属性使用 ReadOnlyCollection<T> |
| 使用实现 IEnumerable 的类型 | | | 对表示只读集合的属性使用 ReadOnlyCollection |
| 同时实现 IEnumerable 和 IEnumerator | | | 使用集合而非数组 |
| 为集合提供可设置的属性 | | | 使用字节数组而非字节集合 |
| 从属性和方法返回 NULL 值 | | | 在集合名称中使用 Collection 后缀 |
| | | | 在集合名称中使用 Dictionary 后缀 |

表 6.4：创建集合的指南

### 结论

在本章中，我们概述了 .NET 中的集合。我们了解了为何为正确的工作使用正确的集合类型很重要。我们了解了确保 PC 内存得到最佳使用的重要性。

最后，我们了解了装箱/拆箱以及能够处理多线程的集合。

在下一章中，我们将学习如何识别性能问题。

### 要点

- 若要按特定顺序访问元素，请使用任何 `Queue`、`Stack` 或 `LinkedList` 类。
- 对于小型集合的快速搜索，请使用 `ListDictionary` 类。
- 装箱是将值类型转换为 object 类型或该值类型实现的任何接口类型的过程。
- 拆箱从 object 中提取值类型。

### 问题

- 1. 在公共 API 中应使用什么代替？
- 2. 解释多线程一词。
- 3. 装箱和拆箱有什么区别？

### 答案

- 1. 将最不专业化的类型用作参数。
- 2. 多线程意味着程序可以在共享地址空间中同时在多个线程上执行代码。
- 3. 装箱（隐式）只是将值类型转换为 object 类型或该值类型实现的任何接口类型的过程。拆箱（显式）从 object 中提取值类型。

### 关键术语

- 线程安全
- 装箱
- 拆箱
- 不可变
- 强类型
- 先进后出
- 后进先出

### 参考资料

- 集合类型：https://docs.microsoft.com/en-us/dotnet/standard/collections/commonly-used-collection-types





## 第 7 章

## 识别性能问题

### 简介

如果我们知道如何检查应用程序的性能问题，将能节省大量麻烦和烦恼。开发人员在应用程序性能测试上花费的时间不够，然后他们就纳闷为什么自己的应用程序运行不正常。

Visual Studio 提供了大量开箱即用的功能和工具，帮助确定应用程序中除代码以外的问题所在。

### 结构

以下主题将予以介绍：

- 使用分析器
- 使用诊断工具

### 目标

本章重点介绍 Visual Studio 中可用的性能和诊断工具。我们将学习如何使用这些工具，以及它们各种设置的作用。

### 使用分析器

分析或软件分析只是一种动态程序分析形式。分析器测量的几个事项如下：

- 关于内存和时间的程序复杂性
- 指令使用情况
- 函数调用频率和持续时间

前面的列表（及更多内容）有助于识别程序性能问题。它们还辅助性能工程和优化。

分析器收集以下程序事件：

- 硬件中断
- 代码插桩
- 指令集模拟
- 操作系统钩子

让我们逐一查看。

### 硬件中断

硬件中断是针对需要立即处理的硬件事件的最高优先级输入信号。那么，为什么这很重要？响应中断可防止计算机 CPU 在处理硬件请求时运行您的代码。这种时钟周期的消耗会导致性能不佳。

硬件中断分为两种类型：

- **可屏蔽中断 (MI)**：对于可屏蔽中断，处理器具有中断屏蔽寄存器（CPU 内的可设置/可重置寄存器）。每个中断在屏蔽寄存器中都有一个位。置位时，中断被启用。未置位时，中断被禁用。
- **不可屏蔽中断 (NMI)**：NMI 是无论何种情况都需要立即处理的最高优先级活动。

### 代码插桩

代码插桩是在程序中包含代码以监控 .NET 应用程序性能的任务。代码插桩可以在应用程序运行时执行过程中发生故障时显示消息或写入事件日志。代码插桩执行的某些任务如下：

- 调试
- 跟踪
- 写入性能计数器和事件日志

### 调试

调试使开发人员能够排除故障，例如代码中的逻辑错误。

### 跟踪

通过跟踪，我们可以收集运行时代码执行的相关信息，这些信息可用于部署后排除应用程序故障。

### 写入性能计数器和事件日志

计数器和日志收集并分析与性能相关的数据，以监控应用程序的性能。

### 指令集模拟

指令集模拟器 (ISS) 通常是用高级编程语言编写的仿真模型。这些仿真模型通过读取指令以及维护表示处理器寄存器的变量来复制大型机的行为。

指令集模拟可用于多种原因，包括以下内容：

- 为向上兼容性模拟另一硬件设备或整个计算机的机器码。
- 为测试和调试目的，在相同硬件上监控和执行作为输入流的机器码指令。
- 与较慢的周期精确模拟器相比，提高模拟的速度性能

### 操作系统钩子

操作系统钩子用于通过拦截软件组件之间传递的函数调用、消息或事件，来更改操作系统、应用程序或任何其他软件组件的行为。

钩子可用于以下良好目的：

- 包含调试功能：以下可在预定义点插入代码的自定义调试钩子函数包括客户端块钩子函数、分配钩子函数、CRT 内存分配和报告钩子函数。这些函数远超出本书范围，请参阅本章末尾的 *参考资料* 部分以获取更多信息。
- 在键盘或鼠标事件消息到达 **应用程序** 之前拦截它们：这些钩子通常称为低级钩子。顾名思义，这类钩子允许开发人员使用自己的功能覆盖这些事件。
- 拦截操作系统调用：与前面提到的钩子类似，开发人员可以拦截来自和指向操作系统的直接调用，例如，在右键单击时向系统上下文菜单添加项目或自动执行琐碎的系统任务。
- 用于基准测试程序，我们将在 *第 8 章：使用 BenchmarkDotNet 对代码进行基准测试* 中介绍。

现在，恶意代码使用的不良目的包括以下内容：

### Rootkits

Rootkits 是一组工具，用于保持对操作系统的 root 特权访问权限；根据 rootkit 的类型，它们可能携带被秘密部署到目标系统的恶意代码。Rootkits 在各种特权级别上利用后台系统进程，例如 Windows 操作系统中的用户模式或内核模式。

Rootkits 本身不会危及系统安全，但它们确实为注入有害代码或软件提供了后门访问权限。示例如下：

- 将木马或感染的文件作为电子邮件附件发送。有关木马的更多信息，请参阅本章末尾的 *参考资料* 部分
- 创建伪装成网站上无害弹出窗口或横幅的恶意软件应用程序
- 使用网络钓鱼攻击和键盘记录器可让黑客获得 root 访问权限以注入 rootkit。我们将稍后介绍键盘记录。

要了解 rootkit 的工作原理，必须了解 Windows 如何执行代码。Windows 执行代码有以下两种方式：

- 用户模式：在用户模式下，会处理较低级别的函数和较低级别的特权，因为并非所有程序和进程都需要完整的处理能力和硬件范围。

这就是 **应用程序编程接口 (API)** 钩子的用武之地。API 钩子修改或更改 Windows API 调用的流程，并将有害代码注入程序的内存。这通常在 Windows **动态链接库 (DLLs)** 内完成，因为它们被操作系统上的大多数程序调用。

- **内核模式**：在内核模式下，操作系统直接运行高级代码来处理操作系统的管理任务。

内核模式 rootkit 与大多数恶意软件检测软件处于同一级别，并可以修改内核的部分内容。内核模式 rootkit 使用以下钩子技术，这些技术超出了本书范围：

- 内联函数钩子
- IDT 钩子
- SSDT 钩子

### Keylogging

Keylogging 硬件或软件记录用户的按键，有时出于非法目的，有时则不是。

### Keystroke logging

Keystroke logging 跟踪并记录用户与计算机通信时执行的每次按键。记录的键盘命令包括以下内容：

- 按键时长
- 按键时间
- 按键速度
- 使用的键名

从记录的按键中很容易汇总用户行为和私人数据。这些包括网上银行访问、身份号码、社交媒体、电子邮件、访问过的网站和短信。

### Keylogger tools

Keyloggers 自动执行按键记录，甚至剪切-复制-粘贴操作、呼叫、GPS 信息以及摄像头和麦克风等其他输入设备，将数据记录到文本文件中。Keyloggers 有以下两种形式：

- 软件 keyloggers：软件 keyloggers 安装在设备上。一些 keylogger 形式包括：
    - API-based：这些拦截从键盘发送的信号并记录它们。
    - Form-grabbing：拦截输入到网站表单中的文本。数据在传输前先在本地记录。
    - Kernel-based：基于内核的 keyloggers 潜入操作系统核心，以便获得管理员权限，从而允许它们无限制访问发送到系统的所有输入信号。
- 硬件 keyloggers：
    - 硬件 keyloggers 是内置或连接到设备的物理组件。这些组件包括以下内容：
        - 可内置于键盘或与键盘连接电缆串联放置的键盘 keyloggers。
        - 可放置在公共场所以视觉方式跟踪按键的隐藏摄像头。
        - 一旦连接到设备即会传递木马的 USB 盘加载 keyloggers，该木马会传递按键记录器。

### 使用诊断工具

诊断工具可帮助识别应用程序中的问题。这些问题可能包括内存使用情况、CPU 使用情况、GPU 性能和数据库性能：

### 分析 CPU 使用情况

要分析 CPU 使用情况，请执行以下步骤：

1. 打开 Debug 主菜单。
2. 选择 Windows。
3. 选择 Show Diagnostic Tools。如下所示：



![](img/edfb5378285ba909749703ad118a8778_100_0.png)

图 7.1: 诊断工具

- 4. 单击“选择工具”并确保已选中 CPU 使用情况。以下截图显示了此操作：

![](img/edfb5378285ba909749703ad118a8778_100_1.png)

图 7.2: CPU 使用情况

- 5. 如果单击“设置”项，将打开一个对话框，我们可以在其中调整其他设置，例如 CPU 使用情况。以下截图显示了此操作：

![](img/edfb5378285ba909749703ad118a8778_101_0.png)

图 7.3: CPU 使用情况设置

我们可以设置每秒采样频率并启用 CPU 分析。运行应用程序时，`Diagnostic` 窗口将显示测试详细信息；示例截图如下：

![](img/edfb5378285ba909749703ad118a8778_102_0.png)

图 7.4: 运行应用程序时的诊断窗口

要正确监控 CPU 使用情况，我们需要在程序中设置两个断点：一个在需要监控的函数开头，另一个在结尾。选择 **记录 CPU 配置文件**。当应用程序达到第二个断点时，分析器将收集数据，随后将出现类似于图 7.5 的屏幕：

![](img/edfb5378285ba909749703ad118a8778_103_0.png)

图 7.5: CPU 使用情况窗口

让我们快速拆解各个部分

- 顶部函数显示哪些函数（内部和外部）。
- 热路径显示当前函数遵循的执行路径。

饼图显示哪些类别占用的 CPU 处理能力最多和最少。让我们进一步深入！选择饼图上方的类别下拉列表。它应该看起来如图 7.6 所示：

![](img/edfb5378285ba909749703ad118a8778_104_0.png)

图 7.6: 类别

在这里，我们可以选择要监控的不同类别。**类别** 按钮旁边的按钮是 **筛选器**（如下所示），它允许我们筛选要监控的线程。那么，我们如何查看这些线程呢？

![](img/edfb5378285ba909749703ad118a8778_105_0.png)

图 7.7: 筛选线程

在类别左侧有一个链接，显示为：打开详细信息... 单击此链接以打开每个函数和线程的详细信息。此窗口如图 7.8 所示：

![](img/edfb5378285ba909749703ad118a8778_105_1.png)

图 7.8: 详细信息

请注意，此窗口的外观可能不同，因为这取决于从当前视图下拉列表中选择的当前视图，其中包括调用树、调用方/被调用方、模块和函数。双击程序函数（例如程序的 Main 函数）将打开以下函数并显示 CPU 统计信息：

![](img/edfb5378285ba909749703ad118a8778_106_0.png)

图 7.9: Main 方法统计信息

相同的选项也可在 **性能分析器** 中使用，位于 **调试 | 性能分析器**。

### 分析内存使用情况

要分析应用程序的内存使用情况，可以使用 **性能分析器** 或 **诊断工具** 窗口。在此小练习中，我们将使用 **诊断工具** 窗口：

- 1. 单击 **选择工具** 下拉列表，并确保仅选中 **内存使用情况** 选项。

![](img/edfb5378285ba909749703ad118a8778_106_1.png)

![](img/edfb5378285ba909749703ad118a8778_107_0.png)

图 7.10: 内存使用情况下拉选项

- 2. 运行应用程序。诊断工具窗口应显示一个以图形方式显示内存分配的条形图。

- 3. 在此条形底部的内存使用情况选项卡中，单击“拍摄快照”。等待一两秒后再次单击。接下来的图片展示了进程内存条的运行情况，并显示了两个快照：

![](img/edfb5378285ba909749703ad118a8778_107_1.png)

图 7.11: 内存使用情况

列显示了拍摄快照的时间、该时间点的内存分配差异以及对象在堆上占用的空间。

- 4. 单击“查看堆”按钮。将打开一个新的分析窗口，显示所有对象的内存管理，如图 7.12 所示：

![](img/edfb5378285ba909749703ad118a8778_108_0.png)

图 7.12: 托管内存

### 分析异步代码

我们可以使用 .NET 异步工具来调查 .NET 应用程序中 async 和 await 的用法。此工具位于性能分析器中。让我们按照以下步骤查看异步调用。

- 1. 单击“调试”。
- 2. 单击“性能分析器”。

> 快速提示：当配置设置为“发布”而非“调试”时，结果可能更可靠。

- 3. 选择 .NET 异步。以下截图显示了此操作：

![](img/edfb5378285ba909749703ad118a8778_109_0.png)

图 7.13: .NET 异步

- 4. 单击窗口底部的 **启动** 按钮

这需要一段时间，具体取决于程序的大小。用于诊断和分析应用程序的工具还有很多，但我们将在本书过程中逐一介绍。有关分析和诊断工具列表，请参阅本章末尾的参考资料部分。

要了解应使用哪种性能工具，请参阅本章末尾的参考资料部分。

### 结论

在本章中，我们探讨了性能调优如何帮助程序运行得更好。这一点至关重要。我们还了解了分析器的几个非常重要的方面，包括程序可能暴露的安全性、安全性和漏洞。

在即将到来的章节中，我们将开始使用外部工具来帮助程序运行得更好。

### 要点

- 按键记录硬件或软件会记录用户的按键操作。
- 硬件中断是针对需要立即处理的硬件事件的最高优先级输入信号。
- 代码插桩是在程序中包含代码以监控 .NET 应用程序性能的任务。
- 我们可以使用 .NET 异步工具来调查 .NET 应用程序中 async 和 await 的用法。

### 问题

- 1. 解释热路径 CPU 使用情况窗口的作用
- 2. 在内存使用情况选项卡中单击“拍摄快照”时会发生什么？
- 3. 我们如何调查 .NET 应用程序中 async 和 await 的用法？
- 4. 解释 Rootkit 这一术语。

### 答案

- 1. 热路径显示当前函数遵循的执行路径。
- 2. 列显示了拍摄快照的时间、该时间点的内存分配差异以及对象在堆上占用的空间
- 3. 使用 .NET 异步工具。
- 4. Rootkit 利用各种特权级别的后台系统进程，例如 Windows 操作系统中的用户模式或内核模式。

### 关键术语

- 跟踪
- 中断
- 指令集模拟
- 操作系统钩子
- 诊断工具
- CPU 使用情况
- 内存使用情况
- 性能分析器

### 参考资料

- 调试挂钩函数: https://docs.microsoft.com/en-us/visualstudio/debugger/debug-hook-function-writing?view=vs-2019
- 木马: https://in.norton.com/internetsecurity-malware-what-is-a-trojan.html
- 分析工具: https://docs.microsoft.com/en-us/visualstudio/profiling/?view=vs-2019
- 使用哪些工具以及在哪里使用: https://docs.microsoft.com/en-us/visualstudio/profiling/profiling-feature-tour?view=vs-2019#which-tool-should-i-use

## 第 8 章

## 使用 BenchmarkDotNet 对代码进行基准测试

### 简介

对代码进行基准测试至关重要，甚至比分析更重要。在编写高性能代码时，分析和基准测试应同步进行。通过基准测试代码，我们可以精确定位问题所在，甚至问题何时会发生。

### 结构

将涵盖以下主题：

- 基准测试简介
- 使用 BenchmarkDotNet 对代码进行基准测试

### 目标

本章解释了代码基准测试的原因和方法。

### 基准测试简介

我们在前几章中讨论过性能分析；许多软件开发人员将基准测试与分析混淆，但两者并不相同。在某种意义上，它们共同工作以指示性能问题。

基准测试使软件开发人员能够看到他们的代码有多慢，例如，一个进程花费了 30 秒而不是更快。分析告诉软件开发人员该进程花费这么久的原因以及导致其变慢的原因。

基准测试还允许我们测试稳定性、响应性和有效性。基准测试还可用于调查、测量、验证和确认代码的其他部分，例如可扩展性或用法。当恰当


基准测试就位后，我们就可以使用它来衡量未来的新开发、更新或更改。

如前所述，基准测试必须可重复。这意味着如果测试的每次迭代响应时间变化太大，就应该对系统性能进行基准测试。响应时间在不同负载条件下需要保持稳定。

进行基准测试时应遵循的一些准则包括：

- 运行基准测试至少 10 次，而不仅仅是一次。
- 确保所有负载条件下的响应时间稳定。
- 永远不要相信微小的性能提升，例如 5%。这会导致基准测试执行次数超过必要次数。

让我们来看看基准测试的一些好处。

### 基准测试的好处

好处包括：

- 应用程序或网站相对于竞争对手的应用程序或网站的表现如何？
- 不同客户如何体验网站或应用程序的响应时间和可用性？
- 它确保应用程序和网站符合标准和最佳实践。
- 可以找出应避免的错误。

### 基准测试的阶段

基准测试最终涉及四个不同的阶段，如下所示：

- 规划阶段
- 分析阶段
- 集成阶段
- 行动阶段

让我们逐一查看每个阶段。

### 规划阶段

在规划阶段，我们应该识别并确定各种标准和要求的优先级，确定基准准则并定义基准测试流程。

### 分析阶段

在此阶段，我们应该识别错误的根本原因以改进质量；然后，我们应该为测试流程设定目标。

### 集成阶段

在这里，我们应该与相关各方分享结果以获得批准并建立功能目标。

### 行动阶段

顾名思义，在行动阶段，我们必须制定测试计划和文档。我们还应该实施前几个阶段中指定的操作并监控其进度。最后，我们必须持续运行这些流程。

### 创建基准测试计划

基准测试计划遵循以下几个步骤：

- 调整工作负载
- 调用工作负载
- 收集基准测试的度量
- 存储基准测试的度量
- 定义测试流程所需的时间跨度
- 在测试用例失败的情况下准备备份计划

### 基准测试的组件

基准测试本质上有三个主要组件，如下所示：

- **工作负载规范**：这决定了要提交给被测系统的请求类型和频率。
- **度量规范**：这决定了必须测量的元素，例如下载速度。
- **测量规范**：这决定了如何测量指定的元素以找到适当的值。

### 基准测试架构组件

以下是任何基准测试架构的组件列表：

- **基准**：具有各种基准场景的应用程序或网站。
- **服务器**：一个应用程序或网站，用于排队可以运行自定义网站或应用程序以进行基准测试的作业。
- **客户端**：一个应用程序或网站，用于排队作业以在应用程序或网站上创建自定义客户端负载。
- **驱动程序**：一个命令行应用程序，可以排队服务器和客户端作业并在本地显示结果。

### 成功的基准测试

为了运行成功的基准测试，请考虑以下事实：

- 确保所有软件组件处于工作状态
- 确保操作系统及其支持驱动程序工作准确
- 测试前关闭后台运行的所有不需要的进程和应用程序

你可能希望建立几种不同的基准测试类型，它们包括：

- **负载基准测试**：这些测试用于确定系统在特定负载下的行为。这将是程序或网站预计在某一天看到的流量量。负载基准测试将有助于建立应用程序性能的基准。

- **压力基准测试**：这些测试允许开发人员了解系统的极限，并帮助他们确定系统是否设计用于处理当前负载和未来预期负载。
- **耐久性基准测试**：耐久性基准测试查找发生的任何泄漏。这通常是由于内存使用或性能下降引起的。耐久性基准测试有助于在较长时间内对系统建立显著负载并测试未来的性能。
- **尖峰基准测试**：尖峰基准测试测试如果负载发生意外变化，系统将如何表现。
- **断点基准测试**：这些测试查看系统在崩溃前可以被推动多远。

### 使用 BenchmarkDotNet 对代码进行基准测试

首先，什么是 BenchmarkDotNet？

### BenchmarkDotNet 说明

BenchmarkDotNet 是一个功能强大、轻量且易于使用的开源 .NET 库，它将程序或网站中的方法转换为基准测试。然后它跟踪这些方法并提供对捕获的性能数据的洞察。

BenchmarkDotNet 适用于 .NET Framework 和 .NET Core 应用程序，并被 Mono、ASP.NET Core、ML.NET、Entity Framework Core、.NET Core 运行时和库、Roslyn、.NET Docs 和 TensorFlow.NET 等项目使用。

### 使用 BenchmarkDotNet 的好处

使用 BenchmarkDotNet 的一些好处如下：

- 简单性
- 自动化
- 可靠性

以下是每个要点的快速概述：

- **简单性：** 可以使用 BenchmarkDotNet 的简单 API 设计性能实验。例如，要相互比较基准测试，请将其中一个基准测试标记为基线，从而将其与所有其他基准测试进行比较。

- **自动化：** 为了获得可靠的基准测试，需要大量的基准代码，例如重复代码段。错误经常发生，尤其是重复代码可能会导致测量结果出错。这就是 BenchmarkDotNet 派上用场的地方。除此之外，BenchmarkDotNet 还可以执行高级任务，例如测量托管内存流量和打印基准测试的反汇编列表。

- **可靠性：** BenchmarkDotNet 库保护我们免受最常见的基准测试陷阱的影响，例如确定方法调用次数和实际迭代次数。这是因为其统计指标，包括众多启发式方法、检查、技巧和窍门，使结果更加可靠。

### 基准配置

BenchmarkDotNet Config 包含以下内容：

- **作业**：描述运行基准测试方式的一组特征。

- **列**：摘要表中的列

- **导出器**：启用以各种格式（如 CSV、HTML 和 markdown）导出基准测试结果。

- **日志记录器**：启用基准测试结果的日志记录。

- **诊断器**：附加到基准测试者以检索有用信息。

- **工具链**：包含应用程序生成器、构建器和执行器；这些可以包括 Roslyn 和 DotNet CLI。

- **分析器**：分析每个基准测试的摘要，并在必要时生成适当的警告。

- **验证器**：在执行每个基准测试之前对其进行验证并生成验证错误。

- **筛选器**：提供选择仅部分而非所有指定基准测试的选项。

- **排序器**：启用自定义摘要中基准测试结果的顺序。

### 使用 BenchmarkDotNet

在 Visual Studio 中使用 BenchmarkDotNet，请执行以下步骤：

- 打开 Visual Studio。
- 在 C# 中创建一个新的控制台应用程序 (.NET Core)。
- 将应用程序命名为 `Benchmarking_Ex`，例如。
- 通过选择 `Project | Manage NuGet packages` 安装 BenchmarkDotNet NuGet 包。
- 搜索 `BenchmarkDotNet` 并安装包，如 `figure 8.1` 所示：

![](img/edfb5378285ba909749703ad118a8778_118_0.png)

*Figure 8.1: BenchmarkDotNet NuGet 包*

- 添加一个新类并将其命名为 `TestClass`。
- 编辑 `TestClass` 以使其类似于以下代码清单：

```
using System;
using System.Collections.Generic;
using System.Linq;
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;
namespace Benchmarking_Ex
```





```csharp
{
public class TestClass
{
    private readonly List<string> lstMain = new List<string>();
    private readonly int intListSize = 1000000;
    private readonly string strItem = "Test";
    public TestClass()
    {
        //Add a large number of items to list
        Enumerable.Range(1, intListSize).ToList().ForEach(x =>
        lstMain.Add(x.ToString()));
        //Insert 'Test' right in the middle.
        lstMain.Insert(intListSize / 2, strItem);
    }

    [Benchmark]
    public string SingleItem() => lstMain.SingleOrDefault(x =>
    x == strItem);
    [Benchmark]
    public string FirstItem() => lstMain.FirstOrDefault(x => x == strItem);
    }
}
```

With the **TestClass**, we build up a large list containing random items, and then we insert the phrase **Test** in the middle of the list. The items marked with the **[Benchmark]** attribute is going to be benchmarked and compared.

- 8. Edit the **Main** method inside the **Program.cs** file to look like the following:

```csharp
using BenchmarkDotNet.Running;
using System;
namespace Benchmarking_Ex
{
public class Program
{
    static void Main(string[] args)
    {
        var summary = BenchmarkRunner.Run<TestClass>();
        Console.ReadLine();
    }
}
}
```

This runs the benchmark with the help of the `BenchmarkRunner` class included at the top of the `Program.cs` file.

- 9. Build this project in Release mode by selecting Release in the Solution Configurations dropdown, as shown in the following figure:

![](img/edfb5378285ba909749703ad118a8778_120_0.png)

Figure 8.2: Solution configurations dropdown

- 10. Build the Solution.

- 11. Open the Command Prompt.

- 12. Navigate to the release folder inside the bin folder of the `Benchmarking_Ex` application. For more information on the Command prompt, please have a look at the `References` section at the end of this chapter.

- 13. Run the application by entering run DotNet `BenchmarkDotNet.dll`.

The output results would look similar to the following:

| Method | Mean | StdDev | Median |
|--------|------|--------|--------|
| Single | 15.591 ms | 0.4429 ms | 15.507 ms |
| First | 7.638 ms | 0.4399 ms | 7.475 ms |

`SingleItem` seems to be twice as slow as `FirstItem`. When `FirstItem` finds an item, it immediately returns. When `SingleItem` finds an item, it still needs to traverse the entire list checking for duplicate items in order to throw an exception.

### Conclusion

In this chapter, we taught us all about benchmarking and why it is necessary to help improve code performance. We looked at the benefits of benchmarking, the justification of benchmarking, and the different types of benchmarking. We then learnt about a benchmarking tool named BenchmarkDotNet—how to set it up, set its configuration, and make use of it practically.

In the upcoming chapter, we explore the cache and the common problems people encounter by not writing proper code.

### Points to remember

- In the planning phase of benchmarking, we should identify and prioritize the various standards and requirements, decide on benchmark criteria and define the benchmark test process.
- Specifications of Metrics determine what element must be.
- BenchmarkDotNet is a powerful, lightweight, and user-friendly open-source .NET library that transforms methods in a program or website into benchmarks.

### Questions

- 1. What are the benefits of using BenchmarkDotNet?
- 2. What are the phases involved in benchmark testing?

### Answers

- 1. They are as follows:
  - a. Simplicity
  - b. Automation
  - c. Reliability
- 2. They are
  - a. Planning Phase
  - b. Analysis Phase
  - c. Integration Phase
  - d. Action Phase

### Key terms

- Benchmarking
- Scaling
- Local benchmarking

### References

- Command prompt: https://www.lifewire.com/list-of-command-prompt-commands-4092302

## CHAPTER 9

## Dealing with the Memory Cache

### Introduction

Understanding how important it is to work with a cache is vital for any developer and application. However, it is also not a case of implementing a cache but rather knowing the risks involved in it.

### Structure

The topics to be covered are as follows:

- Caching
- Caching mistakes
- Cache replacement policies
- In-memory cache
- Persistent in-process cache
- Distributed cache

### Objective

By the end of this chapter, the readers will have a good understanding of the cache and the common problems people encounter by not writing a proper code.

### Caching

Caching is a software development pattern that stores data in a cache container so that continuous requests for the data can be served to the client quicker. Implementation of caching should occur when performing memory or CPU operations are performed. For example, when a request is sent to a database to obtain a piece of information, the piece of information is stored inside a memory cache, so for the next time we need it, the application extracts it directly from the cache container in memory (cache hit) instead of doing a round trip to the database again, which would cause performance issues and possible wrong results or no results (cache miss).

A cache hit happens when a program makes a request in the cache for the content, and the content has been saved inside the cache. A cache miss occurs when the requested content is not stored in the cache.

When a cache hit occurs, the content inside the cache will load much faster as the cache can immediately deliver the content to the end user. When a cache miss occurs, the information should first be sourced and then saved inside the cache.

### Importance of caching

Caching allows developers to achieve performance improvements. Developers want to deploy the best-performing version of their applications, and users want the best-performing applications. Users should not waste their time on processes taking painstakingly long to complete.

- **Competition**: If an application wants to compete with the myriad of applications on the market, the application should implement caching properly.
- **Frustrated users**: Explaining to users why an application is slow can represent unforeseen problems.
- **Reduce overhead**: With caching the applications, we avoid making new requests or reprocessing data every time, which reduces CPU overhead and network overhead, prolonging the life of the computer systems running the application and reducing the costs of adding more infrastructure.

### Benefits of caching

Some benefits of caching include the following:

- **Performance**: Storing data in a cache allows a computer to run faster.
- **Offline work**: Caches also let applications function without an internet connection.
- **Resource efficiency**: Caching helps physical devices conserve resources.

### Disadvantages of caching

Some disadvantages of caching include:

- **Corruption**: When caches are corrupted, which can happen, applications such as browsers can crash or display data incorrectly.
- **Performance**: When caches get too large, they cause performance to degrade and consume memory that other applications might need
- **Outdated information**: Sometimes, an app cache displays old or outdated information, which causes the application to glitch or returns misleading information.

### Caching mistakes

The following are some common problems occurring when implementing a cache:

- **Source of truth**: By implementing caching, the program no longer reads from the application's source of truth. This causes possible unexpected results in the data. Every read or write to a piece of cached data is potentially subject to not match with the source of the truth and must be taken into account when debugging.
- **Perspective-dependent values**: One of the most common caching mistakes is caching perspective-dependent values and serving them to the wrong users that have a different perspective. This leads to potentially serious privacy and security issues.
- **Different behavior expectations**: With caching, new race conditions are potentially possible; for example, items can unexpectedly expire from the cache. Objects that are cached depend on access patterns that may vary, so when issues appear, it is not obvious how to reproduce the problems and fix them.
- **Access patterns**: When access patterns change, the performance also changes. This increases cache misses; thus, latency increases, and throughput drops.

### Cache replacement policies

Cache replacement policies, also called cache algorithms or cache replacement algorithms, are optimizing instructions that applications can use to manage a



计算机上存储数据的缓存，通过选择丢弃哪些项目来为新项目腾出空间。

Some of these policies include the following:

- First in first out (FIFO): This algorithm works similar to a normal queue where the cache evicts the blocks in the order they were added—the first one added is the first one removed irrespective of how often or how many times the blocks were accessed before.

- Last in first out (LIFO) or first in last out (FILO): This algorithm works similar to a normal stack where the cache evicts the block added most recently the last one added is the first one removed irrespective of how often or how many times the blocks were accessed before.

- Least recently used (LRU): This page replacement algorithm keeps track of page usage over a short period. It checks what pages have been most heavily used in the past few instructions and concludes that they are most likely to be used heavily in the next few instructions too.

- Time aware least recently used (TLRU): The time aware least recently used algorithm is a variant of LRU and is designed for the situation where the stored contents in the cache have a valid lifetime.

- Most recently used (MRU): The most recently used page replacement algorithm discards the most recently used items first. These algorithms are most useful in situations where the older an item is, the more likely it is to be accessed.

- Random replacement (RR): The random replacement algorithm randomly selects a candidate item and discards it to make space when necessary.

- Segmented LRU (SLRU): The segmented LRU cache is divided into two segments:

  - Probationary segment: Missed data is added to the cache at the most recently accessed.

  - Protected segment: Hits are added to the most recently accessed end of the protected segment.

- Least-frequently used (LFU): This algorithm counts how often an item is needed. Those that are used least often are discarded first.

- Least frequent recently used (LFRU): The least frequent recently used cache replacement algorithm combines the least-frequently used algorithm and least recently used algorithm.

- **LFU with dynamic aging (LFUDA)**: This variant adds a cache age factor to the reference count when a new object is added to the cache or when an existing object is re-referenced.

- **Low inter-reference recency set (LIRS)**: The low inter-reference recency set page replacement algorithm has improved performance over the least recently used algorithm. This is achieved by using reuse distance as a metric for dynamically ranking accessed pages to make a replacement decision.

- **Adaptive replacement cache (ARC)**: This balance between the least recently used algorithm and the least-frequently used algorithm improves the combined result.

- **AdaptiveClimb (AC)**: AdaptiveClimb uses recent hits and misses to adjust the jump where in climb, any hit switches the position one slot to the top, and in the least recently used algorithm, hit switches the position of the hit to the top.

A small example of LRU follows:

```
using System;
using System.Collections.Generic;
class LRU_Ex
{
//Find page faults
static int ObtainPageFaults(int []Pages, int PageLength, int PageCapacity)
{
//Page present?
HashSet<int> CurrentPages = new HashSet<int>(PageCapacity);
Dictionary<int, int> LRUIndexes = new Dictionary<int, int>();
int NoofPageFaults = 0;
for (int i = 0; i < PageLength; i++)
{
if (CurrentPages.Count < PageCapacity)
{
if (!CurrentPages.Contains(Pages[i]))
{
CurrentPages.Add(Pages[i]); //Store recently used page
NoofPageFaults++;
}
if (LRUIndexes.ContainsKey(Pages[i]))
LRUIndexes[Pages[i]] = i;
else
LRUIndexes.Add(Pages[i], i);
}
else //Remove least recently used page
{
if (!CurrentPages.Contains(Pages[i]))
{
int PagesInSet = int.MaxValue, CurrIndex = int.MinValue;
foreach (int j in CurrentPages)
{
int temp = j;
if (LRUIndexes[temp] < PagesInSet)
{
PagesInSet = LRUIndexes[temp];
CurrIndex = temp;
}
}
CurrentPages.Remove(CurrIndex);
LRUIndexes.Remove(CurrIndex);
CurrentPages.Add(Pages[i]);
NoofPageFaults++;
}
if (LRUIndexes.ContainsKey(Pages[i])) //Update page index
LRUIndexes[Pages[i]] = i;
else
LRUIndexes.Add(Pages[i], i);
}
}
return NoofPageFaults;
}
public static void Main(String []args)
{
int []Pages = {8, 1, 2, 3, 1, 4, 1, 5, 3, 4, 1, 4, 3};
int PageCapacity = 4;
Console.WriteLine(ObtainPageFaults(Pages,
Pages.Length, PageCapacity));
}
}
```

In the previous code segment, we feed the following into memory:

8, 1, 2, 3, 1, 4, 1, 5, 3, 4, 1, 4, 3

When the app starts, all four slots are empty. Why four slots? Because we set the PageCapacity object to 4. Now, let us break this process down. We allocate the first 4 numbers to the empty slots (8, 1, 2, and 3). At this stage, we sit with 4-page faults.

In the process of allocating the fifth number, 1, it ends up being a 0-page fault because the number 1 is already present in one of the allocated slots. This is where it gets interesting: In the process of allocating the sixth number, 4, the number 4 will take the place of the first memory slot, which currently occupies the number 8. This is due to the fact that the number 8, in this case, is the least recently used page fault.

The next number, number 1, is already in memory, so it is a 0-page fault. The number 5 will take the place of the third memory slot, which currently occupies the number 2. The rest of the numbers would result in 0-page faults as they are all already in memory.

A small example on FIFO follows:

```
using System;
using System.Collections;
using System.Collections.Generic;

class FIFO_Ex
{
    static int ObtainPageFaults(int []Pages, int PageLength, int PageCapacity)
    {
        HashSet<int> CurrentPages = new HashSet<int>(PageCapacity);
        Queue FIFOIndexes = new Queue();
        int NoofPageFaults = 0;
        for (int i = 0; i < PageLength; i++)
        {
            if (CurrentPages.Count < PageCapacity)
            {
                if (!CurrentPages.Contains(Pages[i]))
                {
                    CurrentPages.Add(Pages[i]);
                    NoofPageFaults++;
                    FIFOIndexes.Enqueue(Pages[i]);
                }
            }
            else
            {
                if (!CurrentPages.Contains(Pages[i]))
                {
                    int val = (int)FIFOIndexes.Peek();
                    FIFOIndexes.Dequeue();
                    CurrentPages.Remove(val);
                    CurrentPages.Add(Pages[i]);
                    FIFOIndexes.Enqueue(Pages[i]);
                    NoofPageFaults++;
                }
            }
        }
        return NoofPageFaults;
    }
    public static void Main(String []args)
    {
        int []Pages = {8, 1, 2, 3, 1, 4, 1, 5, 3, 4, 1, 4, 3};
        int PageCapacity = 4;
        Console.Write(ObtainPageFaults(Pages, Pages.Length,
        PageCapacity));
    }
}
```

When the numbers 8, 1, 2, and 3 are allocated, each occupies a slot and thus a page fault each. When the next 1 is allocated, it is a 0-page fault as it is already in memory. When the number 4 arrives, it replaces the number 8, which currently occupies the first slot. This happens again when the number 5 arrives, but it replaces number 1.

### In-memory cache

An in-memory cache is a data storage layer that sits between applications and databases. This helps to deliver responses quicker because it stores data from earlier requests or copied directly from databases. With the help of an in-memory cache, reading data from memory is quicker than from the disk. It improves online application performance.

Let us quickly do an example demonstrating in-memory caching with C#. Follow these steps:

- 1. Create a new Console (.NET Framework) application named *InMemoryCache_Ex*.
- 2. Right-click on the projects inside the Solution Explorer.
- 3. Select Add.
- 4. Select Reference this is shown in the following figure:

![](img/edfb5378285ba909749703ad118a8778_131_0.png)

Figure 9.1: Add references

- 5. In the dialog box that appears, select Assemblies.
- 6. Scroll down to find System.Runtime.Caching.
- 7. Select the checkbox next to it to select it.

![](img/edfb5378285ba909749703ad118a8778_132_0.png)

Figure 9.2: System.Runtime.Caching

- 8. Click ok.
- 9. Edit the code to look like the next code segment:

```
using System;
using System.Runtime.Caching;
namespace InMemoryCache_Ex
{
    class Program
    {
        static void Main(string[] args)
        {
            ObjectCache oCache = MemoryCache.Default;
            oCache.Add("FirstCache", " FirstValue", null);
            oCache.Add("SecondCache", 2, null);
            var cipPolicy = new CacheItemPolicy
```



```
{
    AbsoluteExpiration =
    DateTimeOffset.Now.AddSeconds(90.0),
    });
    oCache.Add("ThirdCache", "Lives in Memory for 90 Seconds", cipPolicy);
    var cItem = new CacheItem("FourthCache", " FourthValue");
    oCache.Add(cItem, cipPolicy);
    Console.WriteLine("FourthCache - " +
    oCache.Get("FourthCache"));
    oCache.Remove("FirstCache");
    oCache.Set("SecondCache", 20, null);
    Print(oCache);
}

public static void Print(ObjectCache oCache)
{
    foreach (var c in oCache)
    {
        Console.WriteLine("Cache Key and Value:" + c.Key + " - " + c.Value);
    }
    Console.ReadLine();
}
}
}
```

在前面的示例中，我们在不同时间设置了各种缓存对象，之后通过循环遍历来显示它们。

### 持续的进程内缓存

进程内持久缓存是指在将缓存备份到进程内存之外时，在进程内存之外进行备份的缓存。备份可以是文件或数据库。它可以位于文件中或数据库中。这意味着，如果进程重新启动，缓存不会丢失。

### 分布式缓存

分布式缓存将联网计算机的 **随机存取存储器** (**RAM**) 汇集到一个单一的内存数据存储中，然后用作提供快速数据访问的数据缓存。分布式缓存通过将多台计算机（分布式架构或分布式集群）连接在一起，超越了单台计算机的内存限制，这允许通过向集群添加更多计算机来实现增量扩展，使缓存能够与数据增长同步扩展。

### 何时考虑实现分布式缓存

在考虑实现分布式缓存时，需要牢记以下几点：

- **应用程序加速**：大幅减少基于磁盘的系统的瓶颈，使应用程序运行速度大大提高。
- **Web 会话数据**：我们可以将 Web 流量负载均衡到多个应用程序服务器上，以便在应用程序服务器失败时不会丢失会话数据。
- **降低网络使用量和成本**：通过在网络的多个位置缓存数据，我们可以减少网络流量，并为依赖网络的其他应用程序留出更多带宽。
- **极端扩展**：利用多台机器上的更多资源。

### 结论

在本章中，我们了解了应用程序中的缓存。我们探讨了各种类型的缓存。我们介绍了缓存的优缺点。最后，我们查看了常见的缓存错误。

在即将到来的章节中，我们将探讨大对象堆。LOH 的常见问题以及我们可以在垃圾回收方面进行改进的地方。

### 要点回顾

- 当程序向缓存请求内容且该内容已保存在缓存中时，就会发生缓存命中。
- 当请求的内容未存储在缓存中时，就会发生缓存未命中。
- 当发生缓存命中时，缓存中的内容加载速度会快得多，因为缓存可以立即将内容传递给最终用户。当发生缓存未命中时，应首先获取信息，然后将其保存在缓存中。
- 缓存允许开发人员实现性能改进。
- 缓存替换策略是应用程序可用于管理计算机上存储数据缓存的优化指令。

### 问题

- 1. 解释缓存的重要性。
- 2. 列出缓存的好处。

### 答案

- 1. 缓存允许开发人员实现性能改进。
- 2. 它们是：
  - (a) 性能。(b) 离线工作。(c) 资源效率。

### 关键术语

- 缓存
- 内存缓存
- 进程内持久缓存
- 分布式缓存

### 参考资料

- [打破你的应用的十个缓存错误](http://highscalability.com/blog/2014/7/16/10-program-busting-caching-mistakes.html)

## 第 10 章

## 使用大对象堆

### 简介

内存并非简单直接。任何对象都会被放置在堆上。堆并非单一的连续对象，而是一系列块。了解其工作原理对于理解内存操作至关重要

### 结构

将要涵盖的主题如下：

- .NET 中的内存管理
- 大对象堆
- 大对象堆的常见问题

### 目标

本章结束时，读者将探索内存和垃圾回收器。它涵盖大对象堆和小对象堆，以及所有相关的收集代。

### .NET 中的内存管理

在深入探讨 .NET 中的 **大对象堆 (LOH)** 之前，我们首先必须了解 .NET 处理内存的几种方式。它需要处理属于 **小对象堆 (SOH)** 的小型 .NET 对象和属于 LOH 的较大 .NET 对象（我们将在下一个主题中深入探讨）。还需要处理弱引用和垃圾回收器。

### 垃圾回收代

小型 .NET 对象（小于 85,000 字节/85KB）被分配到 SOH 上，SOH 分为三代：

- 1. 第 0 代
- 2. 第 1 代
- 3. 第 2 代

对象会根据其年龄向上移动这些代。

### 第 0 代/Gen 0

第 0 代是最年轻的一代，包含短生命周期对象，例如临时变量，因此垃圾回收发生频率最高。当分配新对象时，会形成一组新对象。这组新生成的对象属于第 0 代收集，除非它们是大对象，并在第 2 代收集中进入大对象堆。

当第 0 代已满时，.NET 垃圾回收器将运行并释放不再需要的对象，并将其他所有对象移至第 1 代。当第 1 代已满时，GC 将再次运行，但会将第 1 代中的对象移至第 2 代，而不是其他操作。

### 第 1 代/Gen 1

第 1 代也包含短生命周期对象，但它充当短生命周期对象和长生命周期对象之间的缓冲区。在第 1 代垃圾回收中存活的对象将被提升到第 2 代。

当垃圾回收器执行第 0 代收集时，GC 会压缩可达对象的内存并将其提升到第 1 代。对象被提升到第 1 代是因为它们具有更长的生命周期，并且存活了第 0 代对象的收集。

当第 0 代收集无法为应用程序创建新对象回收足够内存时，垃圾回收器会执行第 1 代收集，然后是第 2 代收集。与第 0 代一样，第 1 代中存活收集的对象将被提升到第 2 代。

### 第 2 代/Gen 2

第 2 代包含长生命周期对象，例如静态对象或在进程期间存活的数据。当对象在第 2 代垃圾回收（回收所有代中所有对象的完整垃圾回收）中存活时，它们将保留在第 2 代。

收集一代意味着收集该代及其所有更年轻代中的对象。第 2 代垃圾回收也称为完整垃圾回收，因为它回收所有代中所有对象。

### 大对象堆

如前一主题所示，大小大于或等于 85 KB 的对象被视为大对象，并分配到大对象堆上。这个数字是通过严格的性能调优确定的。性能调优在 [第 7 章：识别性能问题] 中讨论过。

大对象属于第 2 代。当对象在第 2 代垃圾回收（回收所有代中所有对象的完整垃圾回收）中存活时，它们将保留在第 2 代。当收集一代时，其所有更年轻的代也会被收集。所有对象都存储在托管堆段中。托管堆段是垃圾回收器代表托管代码调用某些函数从操作系统预留的内存块。

加载公共语言运行时（有关 CLR 的更多信息，请参阅本章末尾的参考资料部分）时，垃圾回收器会分配两个初始堆段：一个用于小对象（小对象堆，即 SOH），另一个用于大对象（大对象堆）。

当触发垃圾回收时，它会扫描堆上的所有活动对象并对其进行压缩。压缩对象的代价很高，因此 GC 会清理 LOH。会创建一个死对象列表，以后可以重复使用它来满足大对象分配请求。任何其他死对象都会合并为一个空闲对象。

当没有足够的空闲空间来容纳大对象时，GC 会尝试从操作系统获取更多段（空间）。如果失败，它会触发第 2 代 GC，以尝试在以下三种条件之一下释放一些空间：



- 系统内存不足
- 垃圾回收器的 Collect 方法被调用
- 分配超过 Gen 0 或大对象阈值

### 系统内存不足

操作系统会向 GC 发送高内存通知。基于此，GC 判断执行 Gen 2 收集是否有效；如果有效，则触发一次。

### 垃圾回收器的 Collect 方法被调用

当不带参数调用 GC 的 `Collect` 方法，或传递带有 `MaxGeneration` 属性的重载时，大对象堆（LOH）将与托管堆的其余部分一起被回收。

下面是垃圾回收器 `Collect` 方法的示例：

```
using System;
using System.Runtime;
namespace GarbageCollect_Ex
{
    class Program
    {
        private const int iLimit = 11000;
        static void Main(string[] args)
        {
            Generate();
            Console.WriteLine("Before: {0:N0}",
                GC.GetTotalMemory(false));
            GCSettings.LargeObjectHeapCompactionMode =
                GC.LargeObjectHeapCompactionMode.CompactOnce;
            GC.Collect();
            Console.WriteLine("After: {0:N0}",
                GC.GetTotalMemory(true));
            Console.ReadLine();
        }
        static void Generate()
        {
            Version vUnusedObjects;
            for (int i = 0; i < iLimit; i++)
            {
                vUnusedObjects = new Version();
            }
        }
    }
}
```

在前面的代码示例中，我们生成 11,000 个随机对象来填充内存。`GCSettings.LargeObjectHeapCompactionMode = GC.LargeObjectHeapCompactionMode.CompactOnce;` 会压缩内存。公共语言运行时在分配对象时，通过 VirtualAlloc 方法逐步增长大对象堆。有关 VirtualAlloc 方法的更多信息，请参阅本章末尾。大对象堆不是一个巨大的连续地址空间块，因此这些块实际上无法合并。运行时，结果可能不会显示初始内存与垃圾回收器 GetTotalMemory 方法获得的压缩内存之间有很大差异。图 10.1 显示了显著的差异。

![](img/edfb5378285ba909749703ad118a8778_140_0.png)

图 10.1: GCSettings.LargeObjectHeapCompactionMode

有关 Version 对象的更多信息，请参阅本章末尾的参考部分。下面是垃圾回收器 **最大代数** 方法的示例：

```
using System;
namespace GarbageCollectMaxGeneration_Ex
{
    class Program
    {
        private const long iLimit = 11000;
        static void Main()
        {
            Program objGenNumber = new Program();
            Console.WriteLine("Maximum Number of Iterations Supported: {0}", GC.MaxGeneration);
            Program.Generate();
            Console.WriteLine("Determine Current Collection: {0}",
                GC.GetGeneration(objGenNumber));
            Console.WriteLine("Total Memory: {0}",
                GC.GetTotalMemory(false));
            GC.Collect(0);
            Console.WriteLine("Current Generation: {0}",
                GC.GetGeneration(objGenNumber));
            Console.WriteLine("Total Memory: {0}",
                GC.GetTotalMemory(false));
            GC.Collect(2);
            Console.WriteLine("Generation: {0}",
                GC.GetGeneration(objGenNumber));
            Console.WriteLine("Total Memory: {0}",
                GC.GetTotalMemory(false));
            Console.Read();
        }
        static void Generate()
        {
            Version vUnusedObjects;
            for (int i = 0; i < iLimit; i++)
            {
                vUnusedObjects = new Version();
            }
        }
    }
}
```

前面的代码与前面的代码清单有点相似。这里的区别在于，我们确定垃圾回收器支持的代数数量。然后显示每一代的内存。如下图所示：

![](img/edfb5378285ba909749703ad118a8778_142_0.png)

图 10.2: 不同代的内存

### 分配超过 Gen 0 或大对象阈值

当垃圾回收器将对象分配到某一代时，会设置该代的阈值属性。当超过此阈值时，会针对该特定代触发 GC。这些阈值在程序运行时会动态调整。

### 大对象堆的常见问题

大对象堆上的分配会以以下方式影响性能：

- **大对象分配的成本**：公共语言运行时保证分配给每个新对象的内存已被清除，因此大对象的分配成本主要由内存清除决定。
- **大对象回收的成本**：大对象堆和 Gen 2 会被回收，因此如果其中一个阈值被超过，就会触发第 2 代回收。如果因为大对象堆触发了第 2 代回收，垃圾回收后第 2 代可能不会小很多。如果第 2 代上的数据不多，影响很小，但如果数据量大，当触发许多第 2 代回收时，会导致性能问题。

示例如下：

```
class BinaryTree
{
    Data dat;
    BinaryTree left;
    BinaryTree right;
};
BinaryTree[] btTree = new BinaryTree[nodes];
```

如果对象节点较大，垃圾回收器每个元素需要遍历至少两个引用。另一种方法是存储右节点和左节点的索引：

```
class BinaryTree
{
    Data dat;
    uint left_index;
    uint right_index;
};
```

### 结论

在本章中，我们了解了应用程序中内存堆的使用方式。我们探讨了各种类型的堆——大对象堆、小对象堆以及垃圾回收器的代数。

在本章中，我们探讨了如何创建响应式用户界面。它将专注于线程和后台代码。

### 要点

- 第 0 代是最年轻的代，包含短生命周期对象（如临时变量），因此垃圾回收发生频率最高。
- 第 1 代也包含短生命周期对象，但它充当短生命周期对象和长生命周期对象之间的缓冲区。
- 第 2 代包含长生命周期对象，如静态对象或在进程整个生命周期内存在的数据。

### 问题

- 1. 解释 SOH 术语。
- 2. 解释 LOH 术语。

### 答案

- 1. 小型 .NET 对象（小于 85,000 字节/85KB）分配到小对象堆（SOH）上。
- 2. 大小大于或等于 85KB 的对象被视为大对象，并分配到大对象堆上。

### 关键术语

- 公共语言运行时
- 垃圾回收器
- GCSettings.LargeObjectHeapCompactionMode

### 参考资料

- 公共语言运行时: https://forums.codeguru.com/showthread.php?2369619-NET-Framework-General-CLR-What-is-the-Common-Language-Runtime
- Version 类: https://docs.microsoft.com/en-us/dotnet/api/system.version?view=net-5.0
- VirtualAlloc: https://docs.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualalloc

## 第 11 章

### 简介

设计 Web 应用程序很容易。但要正确设计 Web 应用程序，那完全是另一个层面。在设计任何应用程序时，都应考虑该应用程序面向哪类受众。用户是否有任何障碍？设计人员是否拥有足够或过多的信息？

### 结构

本章将涵盖以下主题：

- 创建用户界面
- 常见陷阱

### 目标

本章结束时，读者将了解如何编写适合所有用户的代码。我们将介绍如何正确创建用户界面，并逐一介绍可能遇到的所有陷阱。

### 创建用户界面

用户界面可以成就或毁掉应用程序，无论该应用程序功能如何。创建用户界面应妥善规划，并在之后进行测试，不仅测试功能，还要测试用户体验。如果用户不了解应用程序的用途或如何导航，用户会在几秒钟内离开网站。

在探讨应用程序设计的对错之前，让我们先了解后台发生了什么。





### UX 与 UI

User interface (UI) and user experience (UX) are commonly confused with one another. It is especially important to understand the subtle differences and similarities between the two. The UI usually works with a device’s features, including the screen, buttons, scrolling, and sound. The user experience deals with everything a user experiences from the start to the end. Let us take an online shopping site or/and application, for example.

The designers responsible for the UI should ensure the users can search and see all the various products nicely, indicate specials or quick delivery options and indicate how to order a product. This is done with visual elements, icons, buttons, colors, text, and application responsiveness.

Conversely, UX designers should ensure the customer can find the product they were looking for and ensure the correct product was delivered when it was supposed to. So, the UX, as mentioned earlier, does not solely concentrate on the user interface features and ease of use but on the customer’s overall experience with the brand, which is the online store. This opens more possibilities. What if the customer did not get the product when he/she was supposed to? How does an order get cancelled? Is there an after-sales service? In the end, any brand needs satisfied customers, and that is what the UX assists in doing.

Any customer experience is a pleasant experience, right?

No, user experience can be a positive, negative, or neutral. The important ones to note are positive and negative. To ensure positive experiences with an application, a few elements come into play, such as information architecture, project management, visual design, user research, content strategy, accessibility (more on this later in this chapter), analytics, and UI. Therefore, understanding the customer’s journey from start to finish is essential in developing good interactions with the customers.

A UX designer must be able to do the following tasks to facilitate a good customer experience:

- Plan
- Research
- Information organization
- User flow
- Skeleton/wireframe
- Testing
- Final analysis

### Common UI design mistakes

Making UI mistakes, albeit small ones, can hinder your site’s popularity, and ultimately your products or services will get lost in translation. People can be tricky, and finding the true balance of what most people find acceptable takes a lot of effort and experience. This topic will cover some of the most common UI mistakes.

Some of the mistakes include the following:

- **Fonts**: Fonts can quickly become a huge problem. If not used properly, your design will not flow as it should or, worse, confuse users. Most notable font-related problems that should be avoided are:

- **Distracting fonts**: Fonts can be really distracting when used in the wrong environment. Take a resume as an example. A resume will not look good and will not be taken seriously if it is in a font such as Lucida Handwriting, Viner Hand ITC, or Comic Sans Serif. The same goes for an application. In general, fonts should complement all the other UI elements, not interfere with any of the application’s functionality and must work well with each page’s mission.

- **Using too many fonts**: Fonts, such as the application, need to convey a message or make any text easy and more legible. Using too many fonts confuses the user and messes up the whole flow of the application. When using more than one font cannot be avoided, try to make use of fonts of similar styles.

- **Cluttered layouts**: It is difficult for designers not to get too overly creative with UI designs. Some designers tend to forget the singular principle of focusing on the customer’s demands and not on theirs. Having a cluttered app frustrates users because there are too many elements on it, and the elements are competing for the customer’s attention.

This causes confusion for the customers or users; they may end up losing the intended message of the application or website and perhaps also miss potential specials and discounts.

When an application is cluttered, visitors spend too much time searching for what they need, even if they do not exactly know what they are searching for, and then become uninterested, overwhelmed, frustrated, and irritated. They will not come back.

Some guidelines to avoid cluttering include the following:

- Do not have too much information on the home page (landing page); rather, consider only including a page banner (hero image), engaging headlines, and examples of the benefits of the service/products.
- Other pages should only focus on their respective actions. This allows the customers or users to intuitively know what step to take next and where that step will lead them.
- Product pages should ensure that there is sufficient whitespace between descriptions, images, forms, and Call to Actions (CTAs).
- Use colors and fonts sparingly. More on colors a bit later.

- **Too much information:** Over half of users spend less than 15% on a page. If the user does not promptly get to where he/she wants to be, they will exit. If the page has too much text, the users will struggle to find what they are looking for. Most users skim through a page instead of reading all the content on it, especially when looking for specific information.

To prevent people from leaving the site because of unorganized information, try to use less text by using fewer words. Proofread the pages, review pages, test pages, and try to be more concise, expressive, and to the point.

- **Long forms:** The purpose of any form, whether it be on an application or website, is to collect information. Some designers tend to forget the importance of a form, so let us get back to basics. Being a designer, a developer should be able to maintain a fine balance between knowing which information to collect, auto-saving features, input prompts, and anything else a form needs to do to accomplish what it was created to do.

Users, in general, do not want to enter information, which is not essential, so why put it on a list? In the same breath, users want to control the data they do enter. Users also like to navigate within forms with ease. Colors and accessibility, as mentioned later, also play a huge role in designing forms. If a developer does not understand the user's needs, they should try to get in the users' shoes.

When designing forms for applications or Web forms, things should not get lost in translation, so here are a few issues to avoid.

- The size of the form is too big, and smaller items on the application page may get overshadowed.
- The form can be inaccessible by the user's keyboard.
- The form might be too difficult for the users to scroll down or to select specific options.
- The form might try to collect too much information or useless information.

- **Contrast**: Contrast is the state of being strikingly different from something else in juxtaposition or close association. To avoid dull and low contrast applications, keep the following in mind:

  - Make use of contrasting elements so that the user can navigate through the application's interface more smoothly.
  - Use contrast to separate the different sections of the application. This could be to use different background colors showing clear differences between headers, content, and footers.
  - Use contrast to separate elements from the background. This may be because there is a sharp contrast between the text (which should be legible) and associated photos.
  - Using different font types and/or font sizes on different elements. But do not overuse fonts; as explained earlier in the Distracting fonts section, use different saturations (bold and normal) instead.
  - Use whitespace to show contrast.
  - Do not highlight narrow page elements with color. Instead, make use of a single-color background for an entire block on the application's design.

To find out about a tool that can be used to identify contrasts between colors, please have a look at the references section at the end of this chapter.

- **Navigation**: Navigation allows users to flow through the applications. Navigation should not be complicated for the users—it should be easy and self-explanatory. Navigation can be broken up into seven distinct parts, some good, some bad, as you will see, and they are:

  - Page hierarchy: Organization is a skill. When the navigation and text on an application are unorganized, it is difficult to navigate through it, and users will give up trying to find what they are looking for and go and look for it somewhere else.

    A lack of organizational hierarchy confuses visitors and gives off an unflattering impression of the brand it is trying to advertise or inform about. Navigation should be easy to understand and follow to page visitors.

    Page hierarchy can be formed via the use of headings, subheadings, and paragraph font sizes to indicate the text's various levels. Descriptions should have a logical order. Headings must convey the company or product's mission statement and tell all customers what is on offer. Conversely, subheadings must explain how customers can benefit from it.

    Navigation should also be placed on the site or application so that users can easily find and understand it, and it should be clear, and it should always meet the expectations of visitors.

    Make the menu obvious to find by placing it where users expect to find it, for example, horizontally on top or on the left as a vertical sidebar. Also, try to keep the number of menu items limited to five or six.

  - Page real-estate: It is all good and well to have some sort of navigation on the websites or applications, but more often than not, they include too many navigational options. This not only takes up too much page real estate but also tends to confuse users


因为他们不确定应该选择哪个选项来找到所需内容。关于导航的一条基本规则是，用户应能从网站的任何入口点快速找到所需内容。

在一个网站中过度堆砌过多元素，例如搜索框、主导航、子导航、视差导航、多媒体菜单、快速链接、目录和页脚，属于过度设计。即使只同时使用其中几种选项也是如此。

这些并非仅有的导航类型；以下是目前使用的一些导航选项：

- 交互式导航
- 粘性导航栏
- 垂直侧边栏静态导航
- 垂直滑动导航
- 视差导航
- 汉堡菜单
- 多媒体菜单
- 目录
- 相关文章导航
- 大型下拉菜单
- 单页点状导航
- 通用导航
- 面包屑导航
- 肥页脚导航
- 响应式子导航菜单
- 头条轮播
- 滑出菜单

由于这些导航选项超出了本书的范围，我们不会详细介绍，因此如需了解更多信息，请参阅本章末尾的参考文献部分。

- **方向性提示**：方向性提示是UI中任何能为访问者提供视觉暗示的元素，从而使导航选项更快速、更容易。方向性提示引导访问者找到关键元素、文本行和行动号召元素；从而确保转化可达，并更快地解决访问者的问题。

方向性提示为导航提供以下优势：

- 增强页面或屏幕的可扫描性
- 强化视觉层次
- 改善导航
- 提高转化率。

方向性提示的一些类型包括以下内容：

- **箭头**：箭头可能是最明显的视觉提示。界面上的箭头确保任何年龄、文化、教育程度和技术素养的人都能轻松地在页面上找到方向。
- **指针**：顾名思义，指针指向某物。在界面上，指针可以用来优雅地将访问者的注意力引导至重要的行动号召或有价值的信息。
- **视线/注视方向**：人们的眼睛通常会聚焦在某些点或物体上；因此，人们会产生自然的好奇心去查看那是什么。视线提示常与集成到UI布局中的照片或插图等视觉内容一起使用。
- **视觉提示**：除了箭头，图标和插图可以象征交互类型

- **神秘肉类导航（MMN）**：MMN是一种导航UI形式，其中链接和图像映射的设置方式是，直到用户/访问者将光标指向它们时，链接的目标才可见。这意味着用户和访问者无法区分链接和文本，不得不猜测每个链接指向哪里。如需了解更多MMN信息，请参阅本章末尾的参考文献部分。

- 通讯：顾名思义，利用通讯通常是进一步吸引目标受众的聪明做法，但许多网站未能做到以下几点：

- 未能提供吸引人的信件：请记住，通过通讯，应用程序可以触达更多用户。一些用户倾向于不太经常访问网站，因为通讯提供了更多信息，但他们仍然积极参与业务。只有当通讯提供足够吸引人的信息来保持用户参与度时，这种情况才会发生。

- 强制用户注册：许多网站和应用程序强制用户注册通讯。这通常通过在用户每次访问时显示烦人的“注册”横幅来实现。如果应用程序上的内容不够好，访问者或用户很可能不会浪费时间去注册。有些网站在其应用程序的每个页面都显示巨大的横幅，而有些网站仅在网站页脚提供一个链接。

- 优化通讯：内容应与时俱进。包含或多或少相同内容的通讯会导致用户很快取消订阅。这时，网站创建者应该了解他们的受众。例如，如果网站是关于技术的，内容需要定期更新，因为技术格局变化相当迅速。

同样，技术网站应涵盖整个技术领域，而不仅仅是计算机和硬件。可以涵盖医学技术、太空技术和学校技术等突破，仅举几例。了解受众。

- 进一步推广通讯：只有网站的当前访问者知道通讯。他们注册的可能性五五开。这足够吗？可能足够，取决于网站的受欢迎程度，但在大多数情况下，不够。那么，下一步是什么？例如，利用社交媒体宣传网站。与涵盖相同主题的公司合作，提议以互相推广产品为交换；修订网站和/或通讯的内容，使其对用户更具吸引力。

- 发送过多通讯：访问者很忙。可能是工作或个人时间。每天发送两次或三次通讯可能会给用户带来问题；每天发送通讯也可能变得令人恼火，尤其是如果通讯没有对所涵盖主题做出良好的引言。了解通讯应发送的频率是一种微妙的平衡，但如前所述：了解受众！

- 错误页面：一个相对较新的趋势是设置有趣的错误页面。在这里，有趣意味着带有消息的图片。作者花费太多时间和精力来制作花哨的错误页面，但问题依然存在：为什么一开始会出错？点击的链接为什么没有导航到应该去的地方？

  - 这引发了一个问题：网站是否定期维护？

  - 显然，添加一个不错的错误页面可以更快地传达错误消息，因此是否包含错误页面最终取决于作者的决定。

- 浏览器导航：浏览器的目的是显示Web应用程序和网站。它提供诸如后退按钮和前进按钮、地址栏，甚至窗口功能等导航选项。

许多设计师过度依赖这些功能，而不是规划一个不错的网站地图。每次都要点击浏览器的后退按钮才能返回原始页面，这令人沮丧。例如，如果网站是一家网上商店。登录页面显示所有产品。点击产品会在旧页面上加载新页面，而不是在新选项卡或自定义弹出页面中打开。想象一下，在浏览器上不断点击“后退”会有多么令人沮丧。

另一方面，设计师不仅没有建立良好的网站地图，浏览器中也没有良好的历史导航。如果一个网站既没有适当的导航，也没有充分利用浏览器提供的工具，那就是一个问题，用户可能会感到沮丧并离开网站。

- **设计不一致**：我们可能之前讨论过设计不一致——或其中的一部分，但在涉及按钮时，还有两个特别重要的事项需要考虑。它们是：

  - **图标**：许多现代网站和应用程序使用图标或图片，而不是普通按钮来增强设计，这些图标对设计师来说更容易处理，对用户来说也更容易确定按钮的用途。

    当图标风格不一致时，会让用户困惑，且可能无法实现CTA。以下是一些需要考虑的要点：

    - **保持一致性**：这意味着图标的设计应看起来相似。图标的轮廓和颜色填充应经过精心规划。

    - **使用矢量图**：矢量图或SVG（可缩放矢量图形）的优势在于，所有设备都能以类似的方式显示图标，而不会影响UI。

  - **主要按钮和次要按钮**：主要按钮是页面上的主要行动号召。次要按钮通常是一个应该是次要选项的按钮。看看任何带有登录按钮的应用程序。登录按钮是屏幕上的主要按钮，因为大多数用户会首先点击它。重置密码或忘记密码按钮是次要按钮，因为它们的点击次数不如登录按钮多。

因此，登录按钮或图标比其对应物更突出是合理的。次要按钮不应该看起来像主要按钮。它们不应该看起来相同，因为这会让用户困惑，并被视为设计粗糙。

### 颜色




颜色是一个相当难以理解的主题。为什么？因为色盲，颜色在某些文化中有正面和负面的含义。在使用颜色时，还需要考虑另一件事，即某些颜色背后的心理学。让我们来看看。

### 颜色象征意义

颜色影响世界各地的文化各不相同。以下是一些颜色及其在不同文化中所代表的含义列表：

- 粉色：粉色与爱、女性气质、关怀和温柔以及西方和几个东方文化中小女婴的用品同义。在日本，粉色更多与男性服装相关联。在韩国，粉色象征信任，在拉丁美洲，它代表建筑。

- 白色：在西方文化中，白色是纯洁、和平和优雅的象征。然而，韩国和中国将白色与哀悼、死亡和厄运联系在一起。在秘鲁，白色象征天使、健康和时间。

- 橙色：西方文化通常将橙色与秋天、收获和温暖联系在一起。印度教徒认为橙色和藏红花的一种变体是神圣的。其他东方文化将橙色与健康、爱和幸福联系在一起。佛教僧侣将橙色与积极的美德联系在一起，荷兰王室将橙色视为其个人颜色。对于埃及，橙色代表哀悼。日本和中国认为橙色代表健康、爱、勇气和幸福。印度将其与火联系在一起，在乌克兰，橙色代表力量和勇敢，是人民团结的象征。

- 黑色：大多数文化将黑色与精致联系在一起，并视情况而定，还与神秘和哀悼联系在一起。死亡、邪恶和魔法。在非洲，黑色是男性气质的象征，在中东，黑色意味着重生和哀悼。

- 紫色：对于英国、印度、巴西和泰国，紫色代表哀悼。在日本，只有最高级别的佛教僧侣才被允许穿紫色袈裟。在西方文化中，紫色意味着荣誉，天主教徒穿紫色表示悲伤或忏悔。

- 黄色：在中国文化中，黄色代表色情；在德国，它是嫉妒的象征。对于法国，黄色代表嫉妒、软弱、矛盾和背叛。埃及将黄色与黄金和哀悼联系在一起。一些拉丁美洲文化将黄色与悲伤、哀悼和死亡联系在一起。黄色代表精致、财富和勇敢。泰国认为黄色是幸运的。

- 红色：俄罗斯将红色与革命和共产主义联系在一起。西方认为红色代表危险、爱、行动、激情和能量。在亚洲文化中，红色有利于成功、长寿、喜悦、庆祝和繁荣。红色代表财富、火、恐惧、爱、美和精神。一些非洲文化认为红色是死亡的象征。在尼日利亚，红色代表侵略和活力。伊朗认为红色是勇气的象征；对于埃及，人们相信红色是幸运符。

- 蓝色：在北美和欧洲，蓝色代表权威、信任和安全。对于希腊、阿尔巴尼亚、伊朗、阿富汗和土耳其，蓝色被视为保护。许多东方文化认为蓝色是不朽和精神的象征。对于乌克兰，蓝色代表健康。印度教徒将蓝色与神圣的喜悦和爱联系在一起。在犹太教中，蓝色代表神圣。在中国，蓝色与女性联系在一起，在拉丁美洲，蓝色代表财富、健康和希望。

- 绿色：在北非，绿色代表腐败。它是墨西哥的国色。在印度尼西亚，绿色被禁止。在中东，绿色象征幸运、财富和生育能力，也是伊斯兰教的传统颜色。在西方，绿色有很多含义，包括贪婪、嫉妒、新鲜、幸运、自然、财富、春天和缺乏经验。对于西班牙，绿色意味着独立。对于大多数亚洲文化，绿色代表青春、生育能力和新生。对于中国，绿色意味着不忠，而对于日本，绿色是永生的象征。

### 色盲

总体而言，世界上95.5%的人口能够正常看见颜色。正常视觉是三色视觉。这意味着大多数人可以通过三种原色（红色、绿色和蓝色）的混合来匹配任何颜色或色调。

这里的问题是，设计师往往不是忘记，而是仅仅从自己的颜色视角来设计应用程序。这本身没有问题。然而，当应用程序设计得足够好时，色盲甚至不应该成为问题。在深入探讨之前，让我们先多了解一些关于色盲的知识。

色盲有三种类型，如下所示：

- **红盲（红色缺陷）**：对于患有红盲的人来说，红色看起来比实际色调更暗，呈现米色。某些绿色色调也会与红色混淆。红盲患者眼睛中的色彩受体或锥细胞对红色（即长波长）不敏感。

- **绿盲和绿色弱（绿色缺陷）**：患有绿盲和绿色弱的人眼睛对绿色不敏感，他们感知蓝色和黄色的色调或色相。对于患有这种缺陷的人来说，红色不像红盲患者那样暗。

- **蓝盲（蓝色缺陷）**：在蓝盲中，眼睛的特征是缺乏蓝色锥细胞。蓝色和绿色可能会混淆，黄色可能呈现为较浅的红色色调，甚至可能完全消失。

现在我们对色盲有了更好的理解，更容易看到如何设计我们的应用程序的全局情况。以下是一些想法：

- 同时使用颜色和符号
- 保持简洁
- 使用图案和纹理来展示对比
- 避免不良的颜色组合
- 利用颜色和符号
- 使用文本标签
- 下划线链接
- 使主要按钮突出
- 标记必填表单字段
- 不要使用颜色来传达有价值的信息
- 增加相似颜色之间的对比度
- 使浅色更浅，深色更深
- 增加颜色的饱和度
- 使用更粗的线条
- 有问题的颜色不应并排使用

### 结论

在本章中，我们学习了如何设计应用程序。我们在这里涉及了许多主题，包括UX和UI设计师之间的区别、常见的UI错误以及颜色在我们应用程序中的重要性。

在即将到来的章节中，我们将探讨如何克服InterOp挑战。

### 要点

- 字体可能会迅速成为一个巨大的问题。如果不正确使用，您的设计将无法按预期流畅，或者更糟的是，会让用户感到困惑。
- UI通常与设备的功能一起工作，包括屏幕、按钮、滚动和声音。
- UX设计师应确保客户能够找到他们正在寻找的产品，并确保在应交付时交付正确的产品。
- 颜色影响世界各地的文化各不相同。

### 问题

- 1. 解释方向提示一词。
- 2. 列出三种色盲类型。

### 答案

- 1. 方向提示是UI的任何元素，它为访问者提供视觉提示，使导航选项更快、更容易。
- 2. 它们如下所示：
  - 红盲
  - 绿盲和绿色弱
  - 蓝盲

### 关键术语

- UX
- UI
- 用户流
- 页面空间
- 交互式导航

### 参考资料

- 识别颜色之间的对比度：https://colorable.jxnblk.com/
- 导航选项：https://fatstacksblog.com/types-of-blog-website-navigation/
- 神秘肉导航：https://en.wikipedia.org/wiki/Mystery_meat_navigation
- 色盲模拟器：http://www.color-blindness.com/coblis-color-blindness-simulator/

## 第 12 章

## 克服InterOp挑战

### 简介

原生互操作性（InterOp）是.NET和大多数操作系统不可或缺的一部分。如果没有互操作性，编程语言将无法直接与操作系统的功能和属性进行通信。

### 结构

将涵盖以下主题：

- 定义原生InterOp
- 原生大小整数
- 函数指针
- 省略localsinit标志

### 目标

在本章结束时，读者将了解在使用原生InterOp时遇到的一些障碍。

### 定义原生InterOp

互操作性使我们能够充分利用非托管代码。任何在**公共语言运行时（CLR）**下运行的代码都称为托管代码。任何诸如COM、C++组件、ActiveX组件和Microsoft Windows API的代码都是非托管代码的示例，因为它们不在CLR下运行。

在.NET中使用非托管代码主要有两种方式，如下所示：

- 平台调用（PInvoke）





- C++ InterOp（即可用 [IJW]）

### 平台调用 (PInvoke)

平台调用使托管代码能够调用非托管代码；换句话说，平台调用使 .NET 代码能够与非托管代码协同工作，例如 COM、C++ 组件、ActiveX 组件和 Microsoft Windows API。其工作原理是定位导出的函数，并封送函数的参数。这些组件和 Windows API 函数通常位于计算机的动态链接库 (DLL) 文件中。

动态链接库（也称为共享库）如前所述，存在于与程序可执行文件分离的文件中。这允许程序在编译时只制作动态库文件的一份副本。有关动态链接库的更多信息，请参阅本章末尾的参考文献部分。

正如存在动态链接库一样，也存在以与动态库相反的方式工作的静态链接库。静态库可以被多个程序使用，但它们在编译时被锁定到程序中。有关静态库的更多信息，请参阅本章末尾的参考文献部分。

封送将对象的内存表示形式转换为适合存储或传输的数据格式。有关封送的更多信息，请参阅本章末尾的参考文献部分。

以下是 PInvoke 的示例：

```csharp
using System;
using System.Runtime.InteropServices;
class PInvoke_Example
{
    // Import the Win32 MessageBox with DllImport.
    [DllImport("user32.dll", CharSet = CharSet.Unicode)]
    public static extern int MessageBox(IntPtr hWnd, String text, String caption, uint type);
    static void Main()
    {
        // Call system MessageBox function using platform invoke.
        MessageBox(new IntPtr(0), "Hello BpB!", "Example title",
        0);
    }
}
```

`PInvoke` 的神奇之处在于通过 `DllImport` 函数实现。在前面常用的示例中，我们从 .NET 应用程序调用系统 `MessageBox`。

有关 `PInvoke` 的更多示例，请参阅本章末尾的 `References` 部分。

### C++ InterOp（即可用 [IJW]）

使用 C++ InterOp，我们可以封装本机 C++ 类，以便 .NET 代码可以使用它们。包装器类封装资源或其他类，以简化或限制接口（例如 COM 对象），并提供 .NET 访问方法和属性，并在内部将其转换为对实际 COM 接口的函数调用。

以下是 Visual C++ 中 `PInvoke` 的示例以及使用 IJW 的 Visual C++ 示例。以下两个示例等效，但使用不同的方法来使用托管代码：

### 示例 1

```cpp
// PInvoke_Ex.cpp
using namespace System;
using namespace System::Runtime::InteropServices;
[DllImport("msvcrt", CharSet=CharSet::Ansi)]
extern "C" int puts(String ^);
int main() {
    String ^ pStr = "Hello BpB!";
    puts(pStr);
}
```

### 示例 2

```cpp
// IJW_Ex.cpp
using namespace System;
using namespace System::Runtime::InteropServices;
#include <stdio.h>
int main() {
    String ^ pStr = "Hello BpB!";
    char* pChars =
    (char*)Marshal::StringToHGlobalAnsi(pStr).ToPointer();
    puts(pChars);
    Marshal::FreeHGlobal((IntPtr)pChars);
}
```

使用 IJW 互操作性，我们不仅可以使用自己的非托管库，还可以使用所有已存在的非托管库，包括 Microsoft Foundation Classes (MFC)、Active Template Library (ATL) 和 Standard Template Library (STL)。有关 MFC、ATL 和 STL 的更多信息，请参阅本章末尾的参考文献部分。

在与 COM 对象交互时，C++ 不受 .NET Framework Tlbimp.exe（类型库导入程序）限制的约束，包括对数据类型的有限支持以及强制公开每个 COM 接口的每个成员。C++ 可以随意访问 COM 对象（通过 CoCreateInstance 和 QueryInterface），并且不需要任何单独的 interOp 程序集。

使用 C++ InterOp，COM 组件可以正常使用，也可以包装在 C++ 类中，称为自定义运行时可调用包装器 (CRCW)。然后可以使用这些包装类代替本机类型，并且数据封送会透明地执行。CRCW 还会导致生成的类可供其他语言访问。

### 原生大小整数

原生大小整数（有符号和无符号）取决于操作系统，在 32 位操作系统上可以是 32 位，在 64 位操作系统上可以是 64 位。下表演示了 .NET 中有符号和无符号整数类型之间的所有差异：

| 关键字 | 大小 | 范围 |
|---|---|---|
| sbyte / System.SByte | -128 到 127 | 有符号 8 位整数 |
| byte / System.Byte | 0 到 255 | 无符号 8 位整数 |
| short / System.Int16 | -32,768 到 32,767 | 有符号 16 位整数 |
| ushort / System.UInt16 | 0 到 65,535 | 无符号 16 位整数 |
| int / System.Int32 | -2,147,483,648 到 2,147,483,647 | 有符号 32 位整数 |
| uint / System.UInt32 | 0 到 4,294,967,295 | 无符号 32 位整数 |
| long / System.Int64 | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 | 有符号 64 位整数 |
| ulong / System.UInt64 | 0 到 18,446,744,073,709,551,615 | 无符号 64 位整数 |
| nint / System.IntPtr | 取决于平台 | |
| nuint / System.UIntPtr | 取决于平台 | |

表 12.1：整数差异。

让我们看看表格显示的内容。这里显示，无符号整数没有负值，因此增加了其正范围。有符号整数既有负值也有正值。

底部两个的工作方式略有不同，因为它们是原生大小整数。如前所述，原生大小整数在 32 位操作系统上可以是 32 位，在 64 位操作系统上可以是 64 位。以下是一个小示例：

```csharp
int a = 4;
nint b = 4;
nint c = b + 1;
c--;
var obj_1 = typeof(nint); //Returns System.IntPtr
var obj_2 = typeof(nuint); //Returns System.UIntPtr
var obj_3 = (a + 1).GetType(); //Returns System.Int32
var obj_4 = (b + 1).GetType(); //Returns System.IntPtr
var obj_5 = (a + d).GetType(); //Returns System.IntPtr
long d = 12;
var obj_6 = (a + d).GetType(); //Returns System.Int64
var res_1 = nint.Equals(a, b); //False
var res_2 = nint.Equals((nint)a, b); //True
var res_3 = b + 1 > a; //True;
var res_4 = b - 1 == a; //False
```

当 int 与 nint 相加时，结果为 nint。如果 long 与 nint 相加，结果为 long，因为 nint 可能是 32 位或 64 位，具体取决于操作系统。

数组也支持将 nint 用作索引，如下所示。

```csharp
string[] months = { "January", "February", "March", "April",
"May", "June", "July", "August", "September", "October",
"November", "December" };
for (nint i = 0; i < 12; i++)
{
    Console.WriteLine(months[i]);
}
```

常量表达式也可以是 `nint` 或 `nuint` 类型。所有一元运算符 { +, -, ~ } 和二元运算符 { +, -, *, /, %, ==, !=, <, <=, >, >=, &, |, ^, <<, >> } 都支持常量折叠。这些操作使用 Int32 和 UInt32 操作数而不是本机 `int` 进行求值。这在所有编译器平台上提供一致的行为。

常量折叠是现代编译器使用的一种编译器优化。它是在编译时而不是在运行时识别和求值常量表达式的过程。常量可以保存硬编码值或计算值，即在编译时已知其值的变量的总和或组合。

以下是常量折叠的一个小示例：

```csharp
int f (void)
{
    return 7 + 4;
}
```

在前面的示例中，表达式 (7 + 4) 在编译时求值并替换为常量 11。常量折叠的此示例显示如下：

```csharp
int f (void)
{
    return 11;
}
```

### 函数指针

C# 允许我们编写非安全代码，这意味着我们可以在非安全上下文中编写不可验证的代码。在处理非安全上下文中的代码时，我们可以编写使用指针的代码。我们可以分配和释放内存块，并通过使用函数指针调用方法。





### 不安全代码的属性包括以下内容：

- 方法、类型和代码块可以定义为不安全的。
- 不安全代码可以提高应用程序的性能。
- 当调用需要指针的本机函数时，需要使用不安全代码。
- 使用不安全代码会带来安全性和稳定性风险。
- 必须使用 AllowUnsafeBlocks 编译器选项进行编译。

前面提到的第一个要点曾说明，类型可以定义为不安全的。这与值类型或引用类型无关。以下是一个简短示例：

```
type* identifier;
void* identifier;
```

在这种情况下，type*（称为指针指向的类型）可以替换为所需的类型。函数指针是存储函数地址的变量，以后可以通过它调用该函数。函数指针可以像普通函数调用一样被调用并传递参数。

在 C# 中，函数指针是使用 delegate* 语法声明的，该语法与委托声明使用的语法类似，如以下代码所示：

```
unsafe class Bp_Example
{
    void Bp_Example(Action<int> a, delegate*<int, void> b)
    {
        a(44);
        b(44);
    }
}
```

delegate* 类型是指针类型。这意味着它们具有标准指针类型的所有功能和所有限制。让我们快速探索一下。

功能如下：

- 它们仅在不安全上下文中有效。
- 只能调用包含 delegate* 参数的方法。
- 它们不能转换为对象。
- 它们不能用作泛型参数。
- 它们可以从 `delegate*` 隐式转换为 `void*`。
- 它们可以从 `void*` 显式转换为 `delegate*`。

限制如下：

- 不能将自定义特性应用于 `delegate*` 或其任何元素。
- `delegate*` 参数不能标记为 params。
- `delegate*` 类型具有与普通指针类型相同的限制。
- 不能直接对函数指针类型执行指针运算。

请查看下一个代码片段：

```csharp
unsafe class BpB_delegate_Ex
{
    public static void Del_Method()
    {
        Console.WriteLine("Del_Method with no parameters.");
    }
    public static void Del_Method(int i)
    {
        Console.WriteLine("Del_Method with int parameter");
    }
    public static void Use()
    {
        delegate*<void> var1 = &Del_Method; // Del_Method()
        delegate*<int, void> var2 = &Del_Method; // Del_Method(int i)
        var1();
        var2(7);
    }
}
```

重载解析规则与地址运算符协同工作，如前所示。方法组将被允许作为地址（&）运算符的参数。

请考虑以下关于 fixed 语句的示例（我们将在下一个主题中讨论）：

```
int[] arrNum = new int[5] { 50, 60, 70, 80, 90 };
unsafe
{
    fixed (int* ex = &arrNum[0])
    {
        // Create another pointer as ex is fixed.
        int* ex2 = ex;
        Console.WriteLine(*ex2);
        // ex2 occupies four bytes because it is fixed.
        ex2 += 1;
        Console.WriteLine(*ex2);
        ex2 += 1;
        Console.WriteLine(*ex2);
        Console.WriteLine("--------");
        Console.WriteLine(*ex);
        // Dereference.
        *ex += 1;
        Console.WriteLine(*ex);
        *ex += 1;
        Console.WriteLine(*ex);
    }
}
Console.WriteLine("--------");
Console.WriteLine(arrNum[0]);
```

```
/*
Expected Output:
50
60
70
--------
50
51
52
--------
52
*/
```

在前面的示例中，我们同时使用了 unsafe 关键字和 fixed 语句。该示例演示了如何递增内部指针。有关内部指针的更多信息，请参阅本章末尾的 *参考资料* 部分。

### 固定大小缓冲区

C# 中的 fixed 语句可防止垃圾回收器 (GC) 在不安全上下文中重新定位可移动变量。fixed 语句将指针设置为托管变量，并在语句执行期间“固定”该变量。fixed 关键字也可用于创建固定大小缓冲区。固定大小缓冲区与互操作外部数据源的方法配合使用时特别有用。

固定数组具有常规结构成员允许的所有属性和修饰符。但数组的类型必须是 bool、byte、char、short、int、long、sbyte、ushort、uint、ulong、float 或 double。

我们还可以在不安全代码块中使用结构体时在其中嵌入固定大小的数组。示例如下：

```
public struct Array_Ex
{
    public char[] chrWord;
    private int intCount;
}
```

在前面的示例中，chrWord 是一个引用，因此 Array_Ex 结构体的大小不取决于数组中的元素数量。

常规数组和固定大小缓冲区之间存在一些差异；以下是从固定大小缓冲区角度的一些差异：

- 固定大小缓冲区只能在不安全上下文中使用。
- 固定大小缓冲区只能是结构体的实例字段。
- 固定大小缓冲区始终是向量或一维数组。
- 固定大小缓冲区声明必须包含长度。

让我们来看下一个示例，其中访问了未固定的固定字段。

```
internal unsafe struct Words
{
    public fixed char chrWords[256];
}
internal unsafe class Bp_Example
{
    public Words words = default;
}
private static void GetArray()
{
    var example = new Bp_Example();
    unsafe
    {
        fixed (char* charPtr = example.words.chrWords)
        {
            *charPtr = 'Z';
        }
        char a = example.words.chrWords[0];
        Console.WriteLine(a);
        example.words.chrWords[0] = 'Y';
        Console.WriteLine(example.words.chrWords[0]);
    }
}
```

前面的示例演示了固定大小缓冲区如何存在于不安全结构体中。256 元素 char 数组的大小为 512 字节。这是因为固定大小 char 缓冲区始终每个字符占用 2 字节。`bool` 数组元素始终为 1 字节大小，因为它们不太适合创建位数组或缓冲区。

固定大小缓冲区使用 `System.Runtime.CompilerServices.UnsafeValueTypeAttribute` 进行编译。此属性指示 CLR，某个类型包含可能溢出的非托管数组。内存使用 `stackalloc` 分配，这会自动启用 CLR 中可检测缓冲区溢出的功能。有关缓冲区溢出的更多信息，请参阅本章末尾的 *参考资料* 部分。

以下示例使用指针将字节从一个数组复制到另一个数组：

```
static void Copy1()
{
    int arrLength = 100;
    byte[] arrByte1 = new byte[arrLength];
    byte[] arrByte2 = new byte[arrLength];
    for (int i = 0; i < arrLength; ++i)
    {
        arrByte1[i] = (byte)i;
    }
    System.Console.WriteLine("Original");
    for (int i = 0; i < 10; ++i)
    {
        System.Console.Write(arrByte1[i] + " ");
    }
    System.Console.WriteLine("\n");
    Copy(arrByte1, 0, arrByte2, 0, arrLength);
    System.Console.WriteLine("Copy");
    for (int i = 0; i < 10; ++i)
    {
        System.Console.Write(arrByte2[i] + " ");
    }
    System.Console.WriteLine("\n");
    int arrOffset = arrLength - 10;
    Copy(arrByte1, arrOffset, arrByte2, 0, arrLength - arrOffset);
    System.Console.WriteLine("Copy");
    for (int i = 0; i < 10; ++i)
    {
        System.Console.Write(arrByte2[i] + " ");
    }
    System.Console.WriteLine("\n");
}
static unsafe void Copy2(byte[] arrSource, int arrSourceOffset, byte[] arrTarget, int arrTargetOffset, int intCount)
{
    if ((arrSource == null) || (arrTarget == null))
    {
        throw new System.ArgumentException();
    }
    if ((arrSourceOffset < 0) || (arrTargetOffset < 0) ||
        (intCount < 0))
    {
        throw new System.ArgumentException();
    }
    if ((arrSource.Length - arrSourceOffset < intCount) ||
        (arrTarget.Length - arrTargetOffset < intCount))
    {
        throw new System.ArgumentException();
    }
    fixed (byte* bSource = arrSource, bTarget = arrTarget)
    {
        for (int i = 0; i < intCount; i++)
        {
            bTarget[arrTargetOffset + i] = bSource[arrSourceOffset + i];
        }
    }
}
```

前面的示例使用了 unsafe 关键字，该关键字启用在 Copy 方法中使用指针。向源数组和目标数组声明指针是通过 fixed 语句完成的。

### 静态委托

普通 C# 委托包含函数指针和链式委托的链接。委托结构像引用类型一样在堆上分配，具有相同的内存压力。当委托与非托管代码一起使用时，必须进行封送处理。

现在，静态委托不像普通委托那样具有如此复杂的结构。静态委托实现为仅包含一个字段的结构体，该字段是类型为 `IntPtr` 的函数指针。这确保了它



在托管代码和非托管代码中使用时具有完全相同的内存布局；换句话说，是可直接复制的。有关可直接复制类型和不可直接复制类型的更多信息，请参阅本章末尾的参考资料部分。

### 省略 localsinit 标志

通过添加 System.Runtime.CompilerServices.SkipLocalsInitAttribute 特性，我们可以告诉编译器不要生成 localsinit 标志。此标志告诉公共语言运行时 (CLR) 将所有局部变量初始化为 0。将所有局部变量初始化为 0 在某些场景下会影响性能，例如使用 stackalloc（在堆栈上分配一块内存）。

### 结论

在本章中，我们了解了原生互操作性可能出现问题的一些场景。我们详细探讨了互操作性的工作原理，以及为什么和如何使用其强大的功能。

在附录部分，我们将了解可用于高性能的一些第三方工具以及一些新的 C# 语言功能的详细信息。

### 要点总结

- 平台调用使 .NET 代码能够与非托管代码（如 COM、C++ 组件、ActiveX 组件和 Microsoft Windows API）协同工作。
- 原生大小的整数（有符号和无符号）取决于操作系统，在 32 位操作系统上可以是 32 位，在 64 位操作系统上可以是 64 位。
- C# 中的 fixed 语句可防止垃圾回收器 (GC) 在非安全上下文中重定位可移动变量。
- 固定大小缓冲区使用 System.Runtime.CompilerServices.UnsafeValueTypeAttribute 进行编译。

### 问题

- 解释 CompilerServices.SkipLocalsInitAttribute 特性的作用是什么？
- fixed 语句的作用是什么？
- 解释函数指针这一术语

### 答案

- 1. 此标志告诉公共语言运行时 (CLR) 将所有局部变量初始化为 0。
- 2. C# 中的 fixed 语句可防止垃圾回收器 (GC) 在非安全上下文中重定位可移动变量。
- 3. 函数指针是存储函数地址的变量，以后可以通过它调用该函数。

### 关键术语

- 原生互操作性
- 平台调用
- 动态链接库
- 静态库
- 即用即用 (IJW)
- 常量折叠
- 函数指针

### 参考资料

- 动态库: https://www.techopedia.com/definition/27133/dynamic-library
- 静态库: https://medium.com/@StueyGK/what-is-c-static-library-fb895b911db1
- 封送处理: https://docs.microsoft.com/en-us/dotnet/standard/native-interop/type-marshaling
- PInvoke: https://github.com/dotnet/pinvoke
- ATL: https://docs.microsoft.com/en-us/cpp/atl/active-template-library-atl-concepts?view=msvc-170
- STL: https://www.cplusplus.com/reference/stl/
- MFC: https://docs.microsoft.com/en-us/cpp/mfc/mfc-desktop-applications?view=msvc-170
- 缓冲区溢出: https://docs.microsoft.com/en-us/windows/win32/secbp/avoiding-buffer-overruns
- 内部指针: https://docs.microsoft.com/en-us/cpp/extensions/how-to-declare-and-use-interior-pointers-and-managed-arrays-cpp-cli?view=msvc-170
- 可直接复制类型与不可直接复制类型: https://docs.microsoft.com/en-us/dotnet/framework/interop/blittable-and-non-blittable-types

## 附录 A

### 简介

用于检查应用程序性能的工具永远不会太多。本书中我们已经介绍了不少工具。在本附录中，我们将快速浏览其他可用于检查应用程序性能的工具。

### 结构

将涵盖以下主题：

- Visual Studio 诊断工具
- JetBrains DotMemory
- Red Gate ANTS
- dotTrace

### 目标

读者在本附录结束时将拥有一些额外性能测试工具的良好资源。这些工具在任何情况下都非常有用，并且非常适合任何开发人员的工具集。

### 参考列表

- Visual Studio 诊断工具 https://docs.microsoft.com/en-us/visualstudio/profiling/profiling-feature-tour?view=vs-2022
- JetBrains DotMemory https://www.jetbrains.com/dotmemory/
- Red Gate ANTS https://www.red-gate.com/products/dotnet-development/ants-performance-profiler/
- dotTrace https://www.jetbrains.com/profiler/

## 索引

### 符号

- 第95百分位响应时间 6

### A

- AdaptiveClimb (AC) 118
- 自适应替换缓存 (ARC) 118
- Apdex (应用性能指数) 5
- 应用性能 4
  - 调优的缺点 6, 7
  - 监控 4
  - 优化级别 7-9
  - 性能指标 4
- 应用程序编程接口 (API) 87
- ArrayList
  - 示例 69, 70
- 数组 16, 17
- 异步代码
  - 分析 27

### B

- BenchmarkDotNet 106
  - 自动化 106
  - 优点 106
  - 可靠性 106
  - 简单性 106
  - 使用 107-110
- BenchmarkDotNet 配置
  - 分析器 107
  - 列 107
  - 诊断程序 107
  - 导出程序 107
  - 筛选器 107
  - 作业 107
  - 日志记录器 107
  - 排序器 107
  - 工具链 107
  - 验证器 107
- 基准测试 102
- 基准测试架构
- 基准 104
- 客户端 104
- 驱动程序 104
- 服务器 104
- 基准测试
  - 优点 102, 103
  - 组件 104
  - 注意事项 105
  - 阶段 103
  - 创建测试计划 104
- 基准类型
  - 中断点基准测试 105
  - 耐久性基准测试 105
  - 负载基准测试 105
  - 尖峰基准测试 105
  - 压力基准测试 105
- BitArray
  - 示例 70
- BlockingCollection 77, 78
- 装箱 (隐式) 25, 76
- 中断点基准测试 105

### C

- 缓存算法 116
- 缓存命中 114
- 缓存替换策略 116
- AdaptiveClimb (AC) 118
- 自适应替换缓存 (ARC) 118
- 先进先出 (FIFO) 116
- 先进后出 (FILO) 116
- 后进先出 (LIFO) 116
- 最不经常使用 (LFU) 117
- 最近最不经常使用 (LFRU) 117
- 最近最少使用 (LRU) 116
- 带动态老化的 LFU (LFUDA) 117
- 低互引用近期集 (LIRS) 117
- 最近使用 (MRU) 117
- 随机替换 (RR) 117
- 分段 LRU (SLRU) 117
- 时间感知的最近最少使用 (TLRU) 117
- 缓存 114
  - 优点 115
  - 常见错误 115, 116
  - 缺点 115
  - 重要性 114
- CaseInsensitiveComparer
  - 示例 71
- CaseInsensitiveHashCodeProvider
  - 示例 71
- C++ 互操作性 157, 158
- C# 语言 11
- 常量 13
- 数据类型 13
- 命名约定 16
- 起源 12
- 变量 12, 13
- 变量，创建/声明 15, 16
- 代码插桩 85
- 调试 85
- 性能计数器和事件日志 85
- 跟踪 85
- 集合 17
  - 类 17
  - 准则 79, 80
  - 线程安全 76
- 集合类型 68, 69
  - ArrayList 69, 70
  - BitArray 70
  - CaseInsensitiveComparer 71
  - CaseInsensitiveHashCodeProvider 71
  - 队列 72
  - 选择 74, 75
  - SortedList 72, 73
  - Stack 73, 74
- 色盲
  - 绿色盲和绿色弱 151
  - 红色盲 150
  - 蓝色盲 151
- 颜色 148
  - 色盲 150
  - 象征意义 148-150
- 公共语言运行时 (CLR) 35, 129
- 常见 UI 错误 139
  - 密集布局 140
  - 颜色 148
  - 对比度 141, 142
  - 设计不一致 147, 148
  - 方向性提示 144, 145
  - 字体 139
  - 长表单 141
  - 神秘肉导航 (MMN) 145
  - 导航 142, 143
  - 时事通讯 145-147
  - 页面空间 143, 144
  - 信息过多 140, 141
- 基准测试的组件
  - 测量规范 104
  - 指标规范 104
  - 工作负载规范 104
- ConcurrentBag 78
- 合取与模式 38, 39, 58
- 常量 13
- 转换 53
- C# 模式匹配增强 38
  - 应用 60-64
  - 合取与模式 38, 39
  - 析取或模式 39
  - 否定非模式 40
  - 带括号的模式 38
  - 关系模式 40
- CPU 使用率 4
  - 分析 89-94
  - 热路径 92
  - 热点函数 92

### D

- 数据类型 13-15, 44
  - 正确的数据类型 53
  - 选择正确的数据类型 50-52
  - 引用类型 47
  - 值类型 44, 46
  - 错误的数据类型 53
- delegate* 类型 163
  - 功能 163
  - 限制 163
- 诊断工具
  - 异步代码，分析 97
  - CPU 使用率，分析 89-94
  - 内存使用率，分析 95, 96
  - 使用 89
- 析取或模式 39, 59
- 分布式缓存 125
  - 注意事项 125
- do 循环 25, 26
- 动态链接库 (DLL) 87, 156

### E

- 耐久性基准测试 105
- 枚举 20, 21
- 错误率 6

### F

- 先进先出 (FIFO) 116
- 先进后出 (FILO) 116
- 完善与收尾功能 35
  - 模式匹配 35, 36
- 固定大小缓冲区 165-169
- foreach 循环 25





- for 循环 24, 25
- 函数指针 34, 162-165

### G

- 垃圾回收 5
- 垃圾回收代
- 第 0 代 128
- 第 1 代 128, 129
- 第 2 代 129

### H

- 硬件中断 84
- 可屏蔽中断 (MI) 84
- 不可屏蔽中断 (NMI) 85
- 硬件键盘记录器
- 隐藏摄像头 89
- 键盘按键记录器 89
- U 盘加载式键盘记录器 89
- 哈希表 19, 20

### I

- if 语句 21, 22
- 隐式类型转换
- 示例 53, 54
- init 仅设置访问器 32, 33
- 内存缓存 122-124
- 指令集模拟器 (ISS) 85, 86
- 中间语言 (IL) 操作码 34
- 迭代语句 24
- do 循环 25, 26
- foreach 循环 25
- for 循环 24, 25
- while 循环 26

### K

- 键盘记录器工具 88
- 硬件键盘记录器 89
- 软件键盘记录器 88
- 键盘记录 88
- 按键记录 88

### L

- 大对象堆 (LOH) 128-130
- 条件 130-133
- 问题 133, 134
- 后进先出 (LIFO) 116
- 最不经常使用 (LFU) 117
- 示例 118–122
- 最不经常最近使用 (LFRU) 117
- 最近最少使用 (LRU) 116
- 带动态老化的最不经常使用 (LFUDA) 117
- 负载基准测试 105
- localsinit 标志
- 省略 170
- 低互引用近期集 (LIRS) 117

### M

- 可屏蔽中断 (MI) 84
- 内存管理，在 .NET 垃圾回收代中 128
- 内存使用情况分析 95, 96
- 最近最多使用 (MRU) 117
- 可变属性语法 30

### N

- 命名约定 16
- 本机互操作性 (InterOp) 155
- C++ InterOp 157–159
- 定义 156
- 平台调用 (PInvoke) 156, 157
- 本机大小整数 34, 159–161
- 否定 not 模式 40, 59
- 新 InterOp 功能 34
- 函数指针 34
- localsinit 标志，省略 35
- 本机大小整数 34
- 不可屏蔽中断 (NMI) 85

### O

- 操作系统钩子 86
- 键盘记录器工具 88
- 键盘记录 88
- 按键记录 88
- rootkit 87
- 用法 86
- 优化级别 7, 8
- 算法和数据结构 8
- 汇编级别 2
- 构建级别 8
- 编译级别 8
- 设计级别 8
- 平台相关和平台无关优化 9
- 运行时 9
- 源代码级别 8

### P

- 带括号的模式 38, 58
- 模式匹配 35, 36
- Null 检查 36
- 特定值 37, 38
- 类型测试 36, 37
- 模式匹配增强。另请参阅 C# 模式匹配增强
- 性能指标 4
- 第 95 百分位响应时间 6
- Apdex 得分 5
- 应用程序可用性或正常运行时间 5
- CPU 使用率 4
- 错误率 6
- 垃圾回收 5
- 内存 6
- 实例数量 4, 5
- 排队时间 5
- 请求速率 5
- 吞吐量 5
- 持久进程内缓存 124
- 分布式缓存 125
- 基准测试阶段
- 操作阶段 103
- 分析阶段 103
- 集成阶段 103
- 规划阶段 103
- 平台调用 (P/Invoke) 156
- 示例 157-159
- 位置参数 20
- 位置属性定义语法 31
- 分析器
- 代码插桩 85
- 诊断工具 89
- 硬件中断 84
- 指令集模拟器 (ISS) 85, 86
- 操作系统钩子 86
- 使用 84
- 分析 84

### Q

- 队列 18
- 示例 72
- 排队时间 5

### R

- 随机替换 (RR) 117
- 记录 30
- 引用类型变量 47
- Object 类型示例 47, 49
- String 类型示例 49
- 关系模式 40, 59, 60
- 请求速率指标 5
- rootkit 87
- 示例 87
- 内核模式 87, 88
- 用户模式 87
- 工作 87

### S

- 分段 LRU (SLRU) 117
- 试用段结束 117
- 试用段 117
- 选择语句 21
- if 语句 21, 22
- switch 语句 23, 24
- 小对象堆 (SOH) 128
- 软件键盘记录器
- 基于 API 88
- 表单抓取 88
- 基于内核 89
- 软件分析 84
- SortedList
- 示例 72, 73
- 尖峰基准测试 105
- 堆栈 19, 73, 74
- 标准属性语法 30
- 静态委托 169, 170
- 压力基准测试 105
- switch 语句 23, 24

### T

- 线程安全，在集合中 76, 77
- BlockingCollection 77, 78
- ConcurrentBag 78
- 吞吐量 5
- 时间感知最近最少使用 (TLRU) 117
- 顶级语句 33, 34
- 类型* 162
- 类型转换 53

### U

- 用户界面 (UI)
  - 常见 UI 错误 139-148
  - 创建 138
  - 与用户体验 (UX) 138, 139

### V

- 值类型 44
- 值类型变量 44-46
- 变量 12, 13
- 创建/声明 15, 16

### W

- while 循环 26

