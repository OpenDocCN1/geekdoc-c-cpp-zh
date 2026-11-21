# MicroC OS II 实时内核 (With CD-ROM)








![](img/48effe1f78ef38c2e815fdb3029fd137_5_0.png)

献我亲爱的、体贴的妻子玛农，以及我们两个可爱的孩子詹姆斯和萨布丽娜。


# 前言

十年前（1992 年），我写了第一本书，名为《µC/OS，实时内核》。到 1998 年底，它被 MicroC/OS-II，实时内核所取代。书封面上的单词 Micro 现在取代了希腊字母 µ，因为书店不知道如何正确归类 µC/OS。然而，就各项实际目的而言，MicroC/OS 和 µC/OS 是同义词，在这本书中，我大多使用 µC/OS-II。这是 µC/OS-II 的第二版，但从某种意义上说，是 µC/OS 系列的第三版。

## 满足安全关键型系统的要求

2000 年 7 月，µC/OS-II 在一款航空电子产品中获得联邦航空管理局（FAA）认证，可用于商用飞机，满足了航空设备软件 RTCA DO-178B 标准的严苛要求。为满足该标准要求，必须能够通过文档和测试证明软件既健壮又安全。这一问题对操作系统尤为重要，因为它证明了该系统具有经过验证的质量，可用于任何应用。µC/OS-II 的每个特性、函数和代码行都经过检查和测试，以证明其足够安全可靠，可用于人命关天的安全关键型系统。

## 本版有哪些新内容？

自《MicroC/OS-II，实时内核》第一版以来，本书已完全修订。

## 更多章节

上一版包含 12 个章节，而本版有 18 个。我决定将旧的第 6 章（任务间通信与同步）拆分为六个章节。我现在专门用一章介绍事件控制块（ECBs），一章介绍信号量，一章介绍互斥信号量，一章介绍事件标志，一章介绍消息邮箱，最后一章介绍消息队列。

上一版包含针对 Intel 80x86 处理器系列的移植，但该移植仅处理整数寄存器的上下文切换。我新增了一章，介绍一种同时保存和恢复浮点寄存器的移植，浮点寄存器常见于 80486 和 Pentium 处理器。

我还新增了一章，介绍我从 PC 使用的服务。

最后，我新增了两个附录：编码规范和 µC/OS-II 快速参考。

## 删除的章节

我决定删除关于从 µC/OS 移植到 µC/OS-II 的章节，因为如今很少有人还在使用 µC/OS，而 µC/OS-II 提供了更多功能。

我也删除了关于 HPLISTC 的附录，因为大多数优秀的代码编辑器都允许你整齐地打印源代码清单。

## 删除的代码清单

我决定删除附录 A、B 和 C 中的代码清单。我有三个理由删除这些清单。首先，本版包含超过 150 页的新内容。如果我将清单保留在附录中，本书将超过 750 页，携带起来将是个庞然大物（本书本身已经够大了）。第二个原因是代码随附随书光盘，而且使用计算机查阅代码更好。此外，书中已经对代码进行了描述，因此附录是对代码的重复。最后，像任何软件一样，µC/OS-II 会发生变更和升级。因此，附录中的清单会随时间过时，价值甚微。

## 附加服务

µC/OS-II 的代码基本与上一版相同，只是新增了若干服务。上一版包含以下服务：

- 时间管理
- 二元信号量和计数信号量
- 消息邮箱
- 消息队列
- 固定大小内存块管理器

本版新增：

- 互斥信号量（互斥量）
- 事件标志

## 更多示例

在部分章节中，我添加了示例，展示如何使用所述服务。

## 新结构

我重新安排了本书的结构，使其更易于使用。我发现代码的描述方式很繁琐，因此决定完全重写。你应该注意，当我引用图中的特定元素时，我使用字母 F 后跟图号。图号后括号中的数字代表图中我所引用的特定元素，我


试图引起您的注意。F1.2(3) 因此的意思是“请查看图 1.2 中编号为“3”的项目。我在上一版中使用了这种方案，但这次我决定将这些参考标记放在页边栏，而不是将它们埋没在正文中。我发现使用这种方案更容易跟踪代码或图表，希望您也如此。

## μC/OS-II 目标

我最重要的目标是揭示实时内核的内部工作原理。通过了解内核的工作方式，您能更好地判断自己的产品是否需要内核。本书中介绍的大多数概念都适用于大量商业内核。我接下来最重要的目标是为您提供一个高质量的产品，您可能将其用于自己的产品中。μC/OS-II 既不是免费软件，也不是开源代码。如果您在商业产品中使用 μC/OS-II，则需要为其使用获得许可（参见附录 B，“μC/OS-II 许可政策”）。

## 目标读者

本书面向嵌入式系统程序员、顾问以及对实时操作系统感兴趣的学生。μC/OS-II 是一款高性能、确定性的实时内核，并且可以（且已经）用于商业嵌入式产品。

与其编写自己的内核，不如考虑使用 μC/OS-II。您会发现，就像我一样，编写内核并不像表面上看起来那么容易。

我假设您了解 C 语言，并具备最基本的汇编语言知识。您还应该理解微处理器架构。

## 使用 μC/OS-II 所需的内容

本书附带的代码假设您使用的是 IBM-PC/AT 或兼容机（最低 80386），运行 DOS 4.x 或更高版本。该代码使用 Borland C++ v4.51 编译。您的硬盘上应有大约 10 MB 的可用磁盘空间。我实际上是在一台运行 Microsoft Windows 2000 的 300 MHz Pentium II 计算机上编译并执行了本书中提供的示例代码。我已成功在 Windows 95、98 和基于 NT 的机器上编译并运行了该代码。

要在不同的目标处理器（非 PC）上使用 μC/OS-II，您需要自己将 μC/OS-II 移植到该处理器，或从官方 μC/OS-II 网站 http://www.uCOS-II.com 获得相应的移植版本。您还需要适当的软件开发工具，例如 ANSI C 编译器、汇编器、链接器/定位器以及某种调试应用程序的方法。

## μC/OS 的故事

多年前，我在 Dynalco Controls 设计一款基于 Intel 80C188 的产品，需要一个实时内核。我之前为一家前雇主工作时一直在使用一个知名内核（我将称其为内核 A），但对于我正在设计的应用来说，它太昂贵了。我找到了一个成本更低的内核（当时售价 1,000 美元）（我将称其为内核 B），并开始了设计。我花了大约两个月时间，试图让几个非常简单的任务运行起来。我几乎每天都打电话给供应商寻求帮助，以使其正常工作。供应商声称内核 B 是用 C 语言编写的；然而，我不得不使用汇编语言代码来初始化每一个对象。尽管供应商非常耐心，但我决定我已经受够了。产品进度落后，我真的不想花时间调试这个低成本内核。结果发现，我是该供应商的第一批客户之一，而该内核确实没有经过充分测试和调试。

为了重新回到正轨，我决定回去使用内核 A。五个开发席位的费用大约为 5,000 美元，并且我还需要为每个出货单元支付大约 200 美元的按使用量付费。那时这笔钱不少，但它换来了些许安心。我大约在两天内让内核运行起来。项目进行三个月时，我的一名工程师发现内核中似乎存在一个错误。我将代码发送给供应商，果然，该错误被确认为内核中的问题。供应商提供了 90 天的保修，但保修已过期，因此为了获得支持，我每年需要额外支付 500 美元的维护费。我与销售人员争论了几个月，认为他们应该修复这个错误，因为我实际上是在帮他们一个忙。他们不肯让步。最后，我屈服并购买了维护合同，供应商在六个月后修复了这个错误。是的，六个月后！我非常愤怒，最重要的是，产品交付延迟了。总的来说，使用内核 A 使产品可靠运行花了将近一年时间。不过，我必须承认，从那以后我就再也没有遇到过任何问题。

就在我这么做的时候，我天真地认为编写内核不会那么困难。它只需要保存和恢复处理器寄存器。正是在那时，我决定编写自己的内核（业余时间，晚上和周末）。我花了大约一年时间才让内核的工作效果与内核 A 一样好，在某些方面甚至更好。我不想创办公司来销售它，因为已经有大约 50 个内核了，何必再多一个呢？

接着，我想为杂志撰写一篇文章。首先，我去了《C 用户杂志》（CUJ），因为内核是用 C 语言编写的。我听说 CUJ 每个已发表页面支付 100 美元，而其他杂志每页只支付 75 美元。我的文章大约有 70 页，这将是我花在内核开发上所有时间的不错补偿。不幸的是，文章因两个原因被拒绝。首先，文章太长，杂志不想发表连载。其次，他们不想要“另一篇内核文章”。

我决定转向《嵌入式系统编程》（ESP）杂志，因为我的内核是为嵌入式系统设计的。我联系了 ESP 的编辑（泰勒·斯佩里先生），并告诉他我有一个想在他的杂志上发表的内核。我从泰勒那里得到的回复与 CUJ 一样：“不想要另一篇内核文章？”我告诉他这个内核不同——它是抢占式的，可与许多商业内核媲美，并且源代码可以发布在 ESP BBS（公告板系统）上。我每周给泰勒打两三个电话，基本上是在恳求他发表我的文章。他终于同意了，可能是因为他厌倦了我的电话。我的文章从 70 页编辑缩减到大约 30 页，并在两个连续月份（1992 年 5 月和 6 月）发表。这篇文章可能是 1992 年最受欢迎的文章。ESP 在第一个月从 BBS 上获得了超过 500 次代码下载。泰勒可能担心自身安全，因为内核供应商对他将内核发表在杂志上感到不安。我猜这些供应商一定认识到了 μC/OS（当时称为 μCOS）的质量和能力。这篇文章确实是第一篇揭示实时内核内部工作原理的文章，因此一些秘密被公开了。

就在 ESP 杂志上发表文章的时候，大约在与 CUJ 初次联系六个月后，我接到了 CMP Books（CMP Media LLC，CUJ 的出版商）伯纳德（伯尼）威廉姆斯博士的电话。他让我妻子转告，说他对这篇文章感兴趣。我回电给他说：“你不觉得你来得有点晚了吗？这篇文章正在 ESP 上发表。”伯尼说：“不，不，你不明白。因为文章太长，我想把它做成一本书。”起初，伯尼只是想原样出版我已有的内容，所以书只有大约 80 页。我告诉他，如果我要写一本书，我就要把它写好。然后我花了大约六个月时间，为现在被称为第一版的内容添加了更多材料。总的来说，这本书出版时大约有 250 页。我将名称从 µCOS 改为 μC/OS，因为 ESP 的读者一直称它为“mucus”，听起来不太健康。仔细想想，也许正是某个内核供应商首先想出了这个名字。总之，《μC/OS，实时内核》诞生了。销售起步有些缓慢。伯尼和我预计这本书在其生命周期内会销售大约 4,000 到 5,000 本，但按照当时的销售速度，我想能卖出 2,000 本就算幸运了。伯尼坚持认为这些东西需要时间才能为人所知，因此他继续在 CUJ 上刊登广告大约一年。

在书籍出版前大约一个月，我参加了在加利福尼亚州圣克拉拉举行的第一届嵌入式系统会议（ESC）（1992 年 9 月）。我第一次见到了泰勒·斯佩里，并向他展示了我书的第一份草稿。他很快浏览了一下，问我是否愿意在下一届亚特兰大嵌入式系统会议上发言。由于不了解情况，我说可以，并问他应该讲什么。他建议讲“使用小型实时内核”。从加利福尼亚返回的路上，我…… 1995 年，《μC/OS，实时内核》被翻译成日语，并在日本名为《Interface》的杂志上出版。2001 年，μC/OS-II 被翻译成中文。韩文译本于 2002 年初出版。μC/OS-II 的日语译本正在制作中，预计 2002 年可用。

μC/OS 和 μC/OS-II 已移植到 40 多种不同的处理器架构，移植数量还在增加。您应该查询 μC/OS-II 网站 http://www.uCOS-II.com，以查看您打算使用的处理器是否可用。

1994 年，我决定写第二本书：《嵌入式系统构建模块：C 语言中完整且可直接使用的模块》（ESBB）。ESBB 的第二版于 2000 年出版。出于某种原因，ESBB 不如 μC/OS 受欢迎，尽管它包含许多其他地方找不到的宝贵信息。我一直认为，这本书非常适合刚进入嵌入式领域的人。

1998 年，我开设了官方 μC/OS 网站 http://www.uCOS-II.com。我希望这个网站包含移植版本、应用笔记、链接、常见问题解答（FAQ）的答案、μC/OS-II 的升级版等更多内容。我只需要时间！

2001 年，我创建了一个新闻组，让用户能够分享信息和他们使用 μC/OS-II 的经验。

回到 1992 年，我从未想过写一篇文章会像这样改变我的生活。在这个过程中，我结识了许多非常有趣的人，并交了不少好朋友。

感谢您选择这本书，希望您喜欢它！





## Acknowledgments

首先，我要感谢我的妻子，感谢她的支持、鼓励、理解，尤其是耐心。再次，我低估了此版本的工作量——本应只需几周，并在2002年1月出版。我也要感谢我的孩子们，詹姆斯（11岁）和萨布丽娜（8岁），感谢他们忍受我长时间面对电脑工作。

特别感谢Gino Vannelli先生创作了如此美妙的音乐。就我而言，Gino重新定义了“完美”这个词。谢谢你，Gino，在音乐上陪伴我近30年。

我也要感谢CMP Books的所有优秀人员，感谢他们帮助本书付梓，并忍受我坚持按自己的方式办事。

最后，我要感谢多年来购买我µC/OS、µC/OS-II和《嵌入式系统构建模块》书籍的所有人。

## Introduction

本书描述了µC/OS-II（读作“Micro C O S 2”）的设计与实现，其全称为Micro-Controller Operating System，第2版。

µC/OS-II是一个完全可移植、可ROM化、可扩展、可抢占、实时、多任务内核。µC/OS-II使用ANSI C编写，包含少量汇编语言代码以适应不同的处理器架构。截至目前，µC/OS-II已移植到40多种不同的处理器架构，涵盖8位到64位CPU。

µC/OS-II基于µC/OS（实时内核），该内核最初出版于1992年。全世界成千上万的人在各种应用中使用µC/OS和µC/OS-II，例如相机、航空电子、高端音频设备、医疗仪器、乐器、发动机控制、网络适配器、高速公路电话亭、ATM机、工业机器人等。众多学院和大学也使用µC/OS和µC/OS-II来教学生实时系统知识。

µC/OS-II与µC/OS v1.11（µC/OS的最后一个发布版本）向上兼容，但提供了许多改进。如果您当前有在µC/OS上运行的应用程序，它应该几乎无需更改即可在µC/OS-II上运行。µC/OS提供的所有服务（即函数调用）均已保留。不过，您可能需要更改包含文件和产品构建文件，以指向新的文件名。

本书随附的光盘包含µC/OS-II的所有源代码，以及针对运行在实模式下的Intel 80x86处理器和大模型的移植版本。代码在运行Microsoft Windows 2000的PC上开发和执行，但也应同样适用于Windows 95、98、Me、NT和XP。示例在这些环境下的DOS兼容窗口中运行。开发使用Borland International C/C++编译器v4.51完成。尽管µC/OS-II是在PC上开发和测试的，但µC/OS-II实际上面向嵌入式系统，并可轻松移植到许多不同的处理器架构。

## µC/OS-II Features

### Source Code

如前所述，本书随附光盘包含µC/OS-II的所有源代码（约5500行）。我付出了大量努力，为您提供高质量的产品。您可能不同意我使用的一些风格结构，但您应该同意代码既整洁又非常一致。许多商业实时内核以源代码形式提供。我挑战您找到任何像µC/OS-II一样整洁、一致、注释良好且组织良好的代码。此外，我认为仅仅给您源代码是不够的。您需要知道代码如何工作以及不同部分如何组合在一起。本书提供了这类信息。实时内核的组织结构在面对许多源文件和成千上万行代码时并不总是显而易见。

### Portable

µC/OS-II的大部分使用高度可移植的ANSI C编写，针对特定微处理器的代码使用汇编语言编写。汇编语言保持最少，以便µC/OS-II易于移植到其他处理器。与µC/OS一样，只要微处理器提供堆栈指针且CPU寄存器可以压入和弹出堆栈，µC/OS-II就可以移植到大量微处理器。此外，C编译器应提供内联汇编或语言扩展，允许您从C语言启用和禁用中断。µC/OS-II可以在大多数8位、16位、32位甚至64位微处理器或微控制器以及数字信号处理器（DSP）上运行。

目前所有为µC/OS存在的移植版本都可以在大约一小时内转换为µC/OS-II。此外，由于µC/OS-II与µC/OS向上兼容，您的µC/OS应用程序应能在µC/OS-II上运行，几乎无需更改或无需更改。请查看µC/OS-II网站www.uCOS-II.com上的移植版本可用性。

### ROMable

µC/OS-II专为嵌入式应用设计，这意味着如果您拥有合适的工具链（即C编译器、汇编器和链接器/定位器），可以将µC/OS-II实际嵌入产品中。

### Scalable

我设计µC/OS-II，以便您可以在应用程序中仅使用所需的服务，这意味着一个产品可以仅使用少量µC/OS-II服务，而另一个产品可以受益于完整的功能集。可扩展性允许您按产品基础减少µC/OS-II所需的内存（RAM和ROM）数量。可扩展性通过使用条件编译实现。只需指定（通过#define常量）您的应用程序或产品需要哪些功能。我尽一切努力减少µC/OS-II所需的代码和数据空间。

### Preemptive

µC/OS-II是一个完全可抢占的实时内核，这意味着µC/OS-II始终运行就绪的最高优先级任务。大多数商业内核都是可抢占的，µC/OS-II的性能与其中许多相当。

### Multitasking

µC/OS-II最多可管理64个任务；但是，我建议您保留其中8个任务给µC/OS-II，使您的应用程序最多可有56个任务。每个任务都分配了唯一的优先级，这意味着µC/OS-II不能进行轮转调度。因此共有64个优先级别。

### Deterministic

µC/OS-II大多数函数和服务的执行时间是确定性的，这意味着您始终可以知道µC/OS-II执行一个函数或服务需要多少时间。除了OSTimeTick()和一些事件标志服务外，µC/OS-II服务的执行时间不取决于应用程序中运行的任务数量。

### Task Stacks

每个任务都需要自己的堆栈；但是，µC/OS-II允许每个任务具有不同的堆栈大小，这使您可以减少应用程序所需的RAM数量。借助µC/OS-II的堆栈检查功能，您可以确定每个任务实际需要多少堆栈空间。

### Services

µC/OS-II提供多种系统服务，例如信号量、互斥信号量、事件标志、消息邮箱、消息队列、固定大小内存分区、任务管理、时间管理函数等。

### Interrupt Management

中断可以挂起任务的执行。如果由于中断而唤醒了更高优先级的任务，则在所有嵌套中断完成后，最高优先级任务将立即运行。中断可以嵌套多达255层。

### Robust and Reliable

µC/OS-II基于µC/OS，自1992年以来已在数百个商业应用中使用。µC/OS-II使用与µC/OS相同的核心和大部分相同的函数，但提供了更多功能。此外，在2000年7月，µC/OS-II通过满足RTCA DO-178B标准（航空设备软件标准）的严苛要求，获得联邦航空管理局（FAA）对商用飞机上航空电子产品的认证。为了满足此标准的要求，必须能够通过文档和测试证明软件既健壮又安全。对于操作系统而言，这一问题尤为重要，因为它证明了具有可用于任何应用的经过验证的质量。µC/OS-II的每个功能、函数和代码行都经过检查和测试，以证明其足够安全和健壮，可用于人命攸关的安全关键系统。

## Figures, Listings, and Tables

您会注意到，当我引用图中的特定元素时，我使用字母“F”后跟图号。图号后括号中的数字代表我试图引起您注意的图中的特定元素。因此，F1.2(3)的意思是“请查看图1.2中编号为“3”的项目”。

## Chapter Contents

图I.1展示了本书的布局和流程。我认为这个图表有助于理解章节之间的关系。第2章是独立章节，不依赖任何其他章节。至少，我建议您阅读前言、简介、第1章和第3章。然后，在获得关于µC/OS-II的知识后，您应该能够开始使用µC/OS-II，并转到第16章和第17章以了解可用功能。如果您想进一步了解µC/OS-II，可以继续阅读第4章、第5章和第6章。理解第6章后，您可以跳转到同步或通信服务。

### Chapter 1, Getting Started with µC/OS-II

本章旨在让您立即开始尝试µC/OS-II。事实上，我假设您对µC/OS-II和多任务知之甚少；概念会按需介绍。本章与上一版相比已完全重写。

### Chapter 2, Real-time Systems Concepts

在此，我向您介绍一些实时系统概念，例如前台/后台系统、临界区、资源、多任务、上下文切换、调度、可重入性、任务优先级、互斥、信号量、任务间通信、中断等。

### Chapter 3, Kernel Structure

本章向您介绍µC/OS-II及其内部结构。您将了解任务、任务状态和任务控制块；µC/OS-II如何实现就绪列表、任务调度和空闲任务；如何确定CPU使用率；µC/OS-II如何处理中断；如何初始化和启动µC/OS-II；等等。





图 1.1 图书布局与流程。

![](img/48effe1f78ef38c2e815fdb3029fd137_27_0.png)

### 第 4 章，任务管理
本章介绍了 μC/OS-II 中用于创建任务、删除任务、检查任务堆栈大小、更改任务优先级、挂起和恢复任务以及获取任务信息的服务。

### 第 5 章，时间管理
本章介绍了 μC/OS-II 如何将任务挂起直到用户指定的时间到期，如何恢复此类任务，以及如何获取和设置 32 位滴答计数器的当前值。

### 第 6 章，事件控制块
本章介绍了大多数内核对象用于同步和通信的数据结构。这种数据结构允许任务和中断服务例程 (ISR) 相互通信并共享资源。本章是第 7 章至第 11 章的先决条件。

### 第 7 章，信号量管理
信号量是任务需要获取的内核对象，以便对共享资源获得独占访问权。本章介绍了信号量在 μC/OS-II 中的实现方式。

### 第 8 章，互斥信号量管理
互斥信号量（mutex）是一种二进制信号量，允许您对资源获得独占访问权。如果需要，mutex 会自动更改任务优先级，从而减少优先级翻转问题。本章介绍了 mutex 在 µC/OS-II 中的实现方式。Mutex 是本版中的新服务。

### 第 9 章，事件标志管理
事件标志是任务可以等待的位。任务可以等待一个或多个位被置位或清除。本章展示了事件标志的实现方式，并介绍了可供应用程序使用的服务。事件标志是本版中的新服务。

### 第 10 章，消息邮箱管理
消息邮箱允许您的任务相互发送消息。本章展示了这些服务的实现方式。

### 第 11 章，消息队列管理
消息队列类似于消息邮箱，不同之处在于它允许将多个消息发送给一个或多个任务。本章展示了消息队列的实现方式。

### 第 12 章，内存管理
本章介绍了使用固定大小内存块的 µC/OS-II 动态内存分配功能。

### 第 13 章，移植 µC/OS-II
本章概述了将 µC/OS-II 适配到不同处理器架构所需完成的工作。本章相较于上一版已完全重写。

### 第 14 章，80x86 实模式移植，大内存模型并带模拟浮点支持
本章介绍了 µC/OS-II 如何移植到运行在实模式下的 Intel/AMD 80x86 处理器架构以及大内存模型。

### 第 15 章，80x86 实模式移植，大内存模型并带硬件浮点支持
本章是上一章的扩展，不同之处在于它展示了如何将 80486、5x86 和 Pentium 处理器的浮点寄存器添加到上下文切换中。本章是本版中的新内容。

### 第 16 章，µC/OS-II 参考手册
本章从应用程序开发者的角度介绍了 µC/OS-II 提供的每个函数（即服务）。每个函数包含简要描述、其原型、函数所在文件的名称、函数参数和返回值的描述、特殊说明以及示例。本版中添加了许多新服务（互斥信号量和事件标志），这些服务已在本章中介绍。

### 第 17 章，µC/OS-II 配置手册
本章介绍了用于为您的应用程序配置 µC/OS-II 的每个 #define 常量。配置 µC/OS-II 允许您仅使用应用程序所需的服务。这为您提供了灵活性，以减少 µC/OS-II 的内存占用（代码和数据空间）。本新版包含超过三倍的配置选项，以便您减少 µC/OS-II 所需的代码和数据空间量。

### 第 18 章，PC 服务
第 1 章的示例假设使用 IBM/PC 兼容计算机。本新章展示了我如何封装一些可从 PC 获得的服务。

### 附录 A，C 语言编码规范
本附录展示了我在本书及日常工作中使用的编码规范。

### 附录 B，µC/OS-II 许可策略
本附录介绍了以源代码和目标代码形式分发 µC/OS-II 的许可策略。

### 附录 C，µC/OS-II 快速参考
本附录提供了 µC/OS-II 服务的快速参考。

### 附录 D，TO 实用程序
T0 是一个 DOS 实用程序，允许您在 DOS 目录之间导航，而无需输入长 CD 路径命令。

### 附录 E，参考书目
本附录提供了一份参考书目，如果您有兴趣了解嵌入式实时系统的更多信息，可能会发现这些参考资料很有用。

### 附录 F，随书光盘
本附录告诉您如何安装 µC/OS-II，并介绍了随书光盘上的内容。

## µC/OS-II 网站

为向您提供更好的支持，我创建了 µC/OS-II 网站 (http://www.uCOS-II.com)。您可以获取有关以下内容的信息

- µC/OS 和 µC/OS-II 的新闻，
- 升级，
- 错误修复，
- 移植的可用性，
- 常见问题解答 (FAQs) 的答案，
- 应用笔记，
- 书籍，
- 课程，
- 其他网站的链接，以及更多内容。

# 开始使用 µC/OS-II

本章提供了四个关于如何使用 µC/OS-II 的示例。我决定尽早将本章纳入本书，以便您能尽快开始使用 µC/OS-II。事实上，我假设您对 µC/OS-II 和多任务知之甚少；概念将在需要时介绍。

示例代码使用 Borland C/C++ 编译器 v4.51 编译，并选择了针对 Intel/AMD 80186 处理器（大内存模型）生成代码的选项。该代码实际上在一台 300MHz Intel Pentium II PC 上运行和测试，该 PC 在 Microsoft Windows 2000 下的 DOS 窗口中运行。就一切实际目的而言，Pentium 可以被视为超快的 80186 处理器。Borland C/C++ v4.51（称为 _博兰德 Turbo C++ 4.5_）可从 `www.Borland.com` 获得，Borland 向我保证，读者在未来多年内仍能购买此编译器。

我选择 PC 作为目标系统，原因有多方面。首先，也是最重要的是，在 PC 上测试代码比在任何其他嵌入式环境（即评估板或模拟器）上要容易得多：无需烧录 EPROM 或 Flash，也无需下载到 EPROM 模拟器或 CPU 模拟器。您只需编译、链接并运行。其次，使用 Borland C/C++ 编译器生成的 80186 目标代码（实模式，大模型）与 Intel、AMD 及其他厂商的所有 80x86 衍生处理器兼容。

## 1.00 安装 µC/OS-II

本书包含一张随书光盘，您应参阅附录 F，了解如何在计算机上安装 µC/OS-II 的源代码和示例的可执行文件。安装假设您正在 Windows 95、98、Me、NT、2000 或 XP 计算机上安装该软件。

## 1.01 示例 #1

示例 #1 演示了 µC/OS-II 的基本多任务功能。十个任务在屏幕的随机位置显示 0 到 9 之间的数字。每个任务只显示其中一个数字。换句话说，一个任务在随机位置显示 0，另一个任务显示 1，依此类推。

示例 #1 的代码位于安装驱动器（默认为 C:）的 \SOFTWARE\uCOS-II\EX1_x86\BC45 目录中。您可以打开一个 DOS 窗口（在 Microsoft Windows 2000 中称为命令提示符）并键入

```
CD \SOFTWARE\uCOS-II\EX1_x86\BC45\TEST
```

CD 命令允许您更改目录，在此情况下，进入示例 #1 的 TEST 目录。TEST 目录包含四个文件：MAKETEST.BAT、TEST.EXE、TEST.LNK 和 TEST.MAK。要执行示例 #1，只需在命令行提示符下键入 TEST。DOS 窗口将运行 TEST.EXE 程序。

大约一秒钟后，您应该看到 DOS 窗口随机填充 0 到 9 之间的数字，如图 1.1 所示。

图 1.1 示例 #1 在 DOS 窗口中运行。

![](img/48effe1f78ef38c2e815fdb3029fd137_31_0.png)

示例 #1 包含 13 个任务，如图 1.1 左下角所示。µC/OS-II 创建两个内部任务：空闲任务和一个确定 CPU 使用率的任务。示例 #1 中的代码创建了其他 11 个任务。

示例 #1 的源代码位于 SOURCE 目录中的 TEST.C 文件中。您可以从 TEST 目录通过键入以下命令到达该目录

```
CD ..\SOURCE
```

TEST.C 的部分内容在清单 1.1 中显示。您可以使用您喜欢的代码编辑器查看实际代码。





### 清单 1.1 示例 #1，TEST.C.

```
#include "includes.h"

#define TASK_STK_SIZE 512
#define N_TASKS 10

OS_STK TaskStk[N_TASKS][TASK_STK_SIZE];
OS_STK TaskStartStk[TASK_STK_SIZE];
char TaskData[N_TASKS];
OS_EVENT *RandomSem;
```

注意：为描述清单和图表，我在页边距中放置一个引用。该引用对应于清单或图表中我希望您关注的元素。例如，L1.1(1) 的意思是：“请参考清单 1.1 并定位项目 (1)。”此表示法也适用于图表，因此 F3.1(2) 的意思是：“请查看图 3.1 并检查项目 (2)。”

- L1.1(1) 首先，您会注意到只有一条 #include 语句。这是因为我喜欢将所有头文件放在一个名为 INCLUDES.H 的主头文件中。每个源文件始终引用这个单一的包含文件，因此我永远不需要担心确定需要哪些头文件；它们都通过 INCLUDES.H 包含。您可以使用代码编辑器查看 INCLUDES.H 的内容，它也位于 SOURCE 目录中。

µC/OS-II 是一个多任务内核，允许您最多拥有 63 个应用程序任务。µC/OS-II 根据您提供给 µC/OS-II 的信息决定何时从一个任务切换到另一个任务。您必须告诉 µC/OS-II 的项目之一是任务的优先级。任务之间的切换称为上下文切换。

我将在需要时稍后返回到清单 1.1。像大多数 C 程序一样，我们需要一个 main()，如清单 1.2 所示。

### 清单 1.2 示例 #1，TEST.C，main()。

```
void main (void)
{
    PC_DispClrScr(DISP_FGND_WHITE + DISP_BGND_BLACK);
    OSInit();
    PC_DOSSaveReturn();
    PC_VectSet(uCOS, OSCtxSw);
    RandomSem = OSSemCreate(1);
    OSTaskCreate(TaskStart, (void *)0, &TaskStartStk[TASK_STK_SIZE - 1], 0); (6)
    OSStart(); (7)
}
```

- L1.2(1) main() 首先清除屏幕，以确保之前的 DOS 会话中没有残留字符。函数 PC_DispClrScr() 位于名为 PC.C 的文件中（有关详细信息，请参见第 18 章“PC 服务”）。PC.C 包含提供服务的函数，如果您在 DOS 环境下运行（或在 Microsoft Windows 95、98、Me、NT、2000 或 XP 操作系统下的窗口中运行）。PC_ 前缀可让您轻松确定函数来源的文件名；在此例中为 PC.C。您应该注意，我指定了黑色背景上的白色字母。由于屏幕将被清除，我本可以简单地指定黑色背景而不指定前景。如果我这样做，而您决定返回到 DOS 提示符，您将在屏幕上看不到任何东西！出于这个原因，始终最好指定可见的前景。

- L1.2(2) µC/OS-II 的一个要求是，在调用任何其他服务之前调用 OSInit()。OSInit() 创建两个任务：一个空闲任务，在没有其他任务准备好运行时执行；以及一个统计任务，用于计算 CPU 使用率。

- L1.2(3) 通过调用 PC_DOSSaveReturn() 保存当前的 DOS 环境，这允许您返回 DOS，就好像从未启动过 µC/OS-II 一样。您可以参考第 18 章“PC 服务”来了解 PC_DOSSaveReturn() 的功能描述。

- L1.2(4) main() 调用 PC_VectSet()（参见第 18 章“PC 服务”）来安装 µC/OS-II 上下文切换处理程序。µC/OS-II 通过向此向量位置发出 80x86 INT 指令来执行任务级上下文切换。我决定使用向量 0x80（即 128），因为它既不被 DOS 也不被 BIOS 使用。

- L1.2(5) 创建一个二元信号量以保护对 Borland C/C++ 库提供的随机数生成器函数的访问。信号量是内核提供的对象，用于防止多个任务同时访问同一资源（在此例中为一个函数）。我决定使用信号量，因为我不知道随机生成器函数是否可重入；我假设它不可重入。通过将信号量初始化为 1，我正在告诉 µC/OS-II 在任何给定时间只允许一个任务访问随机生成器函数。信号量必须在使用前创建，这是通过调用 OSSemCreate() 并指定其初始值来完成的。OSSemCreate() 返回一个句柄 [参见清单 1.1(6)] 到信号量，必须使用该句柄来引用此特定信号量。

- L1.2(6) 在启动多任务之前，必须至少创建一个任务。对于此示例，我将此任务命名为 TaskStart()。您创建任务是因为您希望 µC/OS-II 管理该任务。OSTaskCreate() 函数接收四个参数。第一个参数是指向任务地址的指针，在此例中为 TaskStart()。第二个参数是指向您希望在任务首次启动时传递给任务的数据的指针。在此例中，没有要传递的内容，因此我传递了一个 NULL 指针。然而，它可以是任何东西。我将在示例 #4 中讨论此参数的用法。第三个参数是任务的栈顶（TOS）。与 µC/OS-II 以及大多数抢占式内核一样，每个任务都需要自己的堆栈空间。µC/OS-II 中的每个任务可以有不同的大小，但为了简单起见，我将它们都设为相同的大小。在 80x86 CPU 上，堆栈向下增长，因此我们必须将最高、最有效的 TOS 地址传递给 OSTaskCreate()。在此例中，堆栈称为 TaskStartStk[] 并在编译时分配。堆栈必须声明为 OS_STK 类型 [参见清单 1.1(4)]。堆栈大小在清单 1.1(2) 中声明。对于 80x86，OS_STK 是一个 16 位值，因此堆栈大小为 1024 字节。最后，我们必须指定正在创建的任务的优先级。优先级数字越低，优先级越高（即其重要性）。

如前所述，µC/OS-II 允许您创建最多 63 个任务。但是，每个任务必须具有 0 到 62 之间的唯一优先级号。由您根据应用程序要求实际决定为任务分配什么优先级。优先级 0 是最高优先级。

- L1.2(7) 然后调用 OSStart() 来启动多任务并将控制权交给 µC/OS-II。在调用 OSStart() 之前至少创建一个任务非常重要。不这样做肯定会导致您的应用程序崩溃。事实上，如果您打算使用 CPU 使用率统计任务，您可能始终只想创建一个任务。

OSStart() 的工作是确定在所有创建的任务中，哪个是最重要的（最高优先级）并开始执行此任务。在我们的例子中，µC/OS-II 创建了两个低优先级任务：空闲任务和统计任务。main 以优先级 0 创建了 TaskStart()。如我所述，优先级 0 是最高优先级，因此 OSStart() 开始执行 TaskStart()。

您应该注意，OSStart() 不会返回到 main()。但是，如果您调用 PC_DOSReturn()，多任务将停止，您的应用程序将返回到 DOS（但不是 main()）。在嵌入式系统中，不需要 PC_DOSReturn() 的等效函数，因为您很可能不会返回到任何地方！

如前所述，OSStart() 将 TaskStart() 选为首先运行的最重要任务。TaskStart() 如清单 1.3 所示。

### 清单 1.3 示例 #1，TEST.C，TaskStart()。

```
void TaskStart (void *pdata)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif
char s[100];
INT16S key;

pdata = pdata; (1)
TaskStartDispInit(); (2)

OS_ENTER_CRITICAL(); (3)
PC_VectSet(0x08, OSTickISR); (4)
PC_SetTickRate(OS_TICKS_PER_SEC); (5)
OS_EXIT_CRITICAL(); (6)
OSStatInit(); (7)
TaskStartCreateTasks(); (8)
for (;;) { (9)
TaskStartDisp(); (10)
if (PC_GetKey(&key) == TRUE) { (11)
if (key == 0x1B) { (12)
PC_DOSReturn(); (13)
}
}
OSCtxSwCtr = 0; (14)
OSTimeDlyHMSM(0, 0, 1, 0); (15)
}
}
```

- L1.3(1) TaskStart() 首先将 pdata 设置为其自身。我这样做是因为某些编译器会在 pdata 未被引用时报错（错误或警告）。换句话说，我伪造了 pdata 的使用！pdata 是任务创建时传递给您的任务的指针。在 OSTaskCreate() 中传递的第二个参数正是任务的参数 pdata [参见 L1.2(6)]。因为我传递了一个 NULL 指针 [再次参见 L1.2(6)]，所以我没有向 TaskStart() 传递任何内容。

- L1.3(2) TaskStart() 然后调用 TaskStartDispInit() 来初始化显示，如图 1.2 所示。TaskStartDispInit() 连续 25 次调用 PC_DispStr()（参见第 18 章“PC 服务”）以填充典型 DOS 窗口的 25 行文本。

- L1.3(3) TaskStart() 然后调用宏 OS_ENTER_CRITICAL()。OS_ENTER_CRITICAL() 基本上是一个特定于处理器的宏，用于禁用中断（参见第 13 章，移植 µC/OS-II）。

- L1.3(4) µC/OS-II 像所有内核一样，需要一个时间源来跟踪延迟和超时。在实模式下，PC 提供这样的时间源，每 54.925ms（18.20648Hz）发生一次，称为时钟滴答（tick）。PC_VectSet() 允许我们替换 PC 用于服务 DOS 时钟滴答的地址，改为 µC/OS-II 使用的地址。但是，µC/OS-II 仍然每 54.925ms 调用一次 DOS 时钟滴答处理程序。这种技术称为链式处理（chaining），由 PC_DOSSaveReturn() 设置（参见第 18 章“PC 服务”）。

- L1.3(5) 我们将时钟滴答速率从 18.2Hz 更改为 200Hz。我选择 200Hz 是因为它几乎是 18.2Hz 的精确倍数（即快 11 倍）。我从未完全理解为什么 IBM 在原始 PC 上选择 18.2Hz 而不是 20Hz 作为时钟滴答速率。与其设置 82C54 定时器将定时器输入频率除以 59,659 以获得良好的 20Hz，看起来他们让 16 位定时器每 65,536 个脉冲溢出一次！更改时钟滴答速率由另一项 PC 服务 PC_SetTickRate() 处理，它将所需的时钟滴答速率作为参数传递（OS_TICKS_PER_SEC 在 OS_CPU.H 中设置为 200）。





- L1.3(6) 我们接着调用宏 OS_EXIT_CRITICAL()。OS_EXIT_CRITICAL() 是一个与处理器相关的宏，用于重新启用中断（参见第 13 章，“移植 µC/OS-II”）。OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL() 必须成对使用。

- L1.3(7) 调用 OSStatInit() 以确定 CPU 的速度（参见第 3 章，“µC/OS-II 入门”）。该函数允许 µC/OS-II 知道所有任务实际占用 CPU 的百分比。

- L1.3(8) TaskStart() 随后调用 TaskStartCreateTasks() 以让 µC/OS-II 管理更多任务。具体来说，我们正在添加 N_TASKS 个相同的任务 [参见清单 1.1(2)]。TaskStartCreateTasks() 如清单 1.4 所示。

### 图 1.2 由 TaskStartDispInit() 初始化显示。

![](img/48effe1f78ef38c2e815fdb3029fd137_36_0.png)

### 清单 1.4 示例 #1，TEST.C，TaskStartCreateTasks()。

```
static void TaskStartCreateTasks (void)
{
    INT8U i;

    for (i = 0; i < N_TASKS; i++) {
        TaskData[i] = '0' + i;
        OSTaskCreate(Task,
                     (void *)&TaskData[i],
                     &TaskStk[i][TASK_STK_SIZE - 1],
                     i + 1);
    }
}
```

- L1.4(1) 一个数组被初始化为包含 ASCII 字符 0 到 9 [另见清单 1.1(5)]。

- L1.4(2) 循环初始化名为 Task() 的 N_TASKS 个相同任务。Task() 负责将 ASCII 字符放置在屏幕上的随机位置。事实上，每个 Task() 实例放置不同的字符。

- L1.4(3) 这些任务中的每一个都接收指向 ASCII 字符数组的指针。事实上，每个任务接收指向不同字符的指针。

- L1.4(4) 同样，每个任务都需要自己的堆栈空间 [参见清单 1.1(3)]。

- L1.4(5) 在 µC/OS-II 中，每个任务必须具有唯一优先级。由于优先级 0 已被 TaskStart() 使用，我决定创建优先级为 1 到 10 的任务。

在创建每个任务时，µC/OS-II 会判断所创建的任务是否比创建者更重要。如果所创建的任务具有更高优先级，则 µC/OS-II 会立即运行该任务。但是，由于 TaskStart() 具有最高优先级（优先级 0），因此所创建的任务目前尚未执行。

现在我们可以继续讨论清单 1.3 了。

- L1.3(9) 在 µC/OS-II 中，每个任务必须是一个无限循环。

- L1.3(10) 调用 TaskStartDisp() 以在 DOS 窗口底部显示信息（参见图 1.1）。具体来说，TaskStartDisp() 打印已创建的任务数量、当前 CPU 使用率（百分比）、上下文切换次数、µC/OS-II 版本，最后是你的处理器是否具有浮点单元（FPU）。

- L1.3(11) TaskStart() 随后通过调用 PC_GetKey() 检查你是否按下了某个键。

- L1.3(12)

- L1.3(13) TaskStart() 判断你是否按下了键盘上的 Esc 键，如果是，则调用 PC_DOSReturn() 退出此示例并返回到 DOS 提示符。你可以通过参阅第 18 章，“PC 服务”来了解此操作的具体做法。

- L1.3(14) 如果你没有按下 Esc 键，则会清除全局变量 OSCtxSwCtr（上下文切换计数器），以便我们可以显示一秒钟内的上下文切换次数。

- L1.3(15) 最后，通过调用 OSTimeDlyHMSM()，TaskStart() 被挂起（不运行）整整一秒钟。HMSM 代表小时、分钟、秒和毫秒，对应于传递给 OSTimeDlyHMSM() 的参数。由于 TaskStart() 被挂起一秒钟，µC/OS-II 开始执行下一个最重要的任务，在此例中为优先级为 1 的 Task()。你应该注意，如果没有 OSTimeDlyHMSM()（或其他类似函数），TaskStart() 将成为一个真正的无限循环，其他任务将永远没有机会运行。

Task() 的代码如清单 1.5 所示。

- L1.5(1) 如前所述，µC/OS-II 任务通常是一个无限循环。

### 清单 1.5 示例 #1，TEST.C，Task()。

```
void Task (void *pdata)
{
    INT8U x;
    INT8U y;
    INT8U err;

    for (;;) {                                  (1)
        OSSemPend(RandomSem, 0, &err);          (2)
        x = random(80);                           (3)
        y = random(16);                           (4)
        OSSemPost(RandomSem);                     (5)

        PC_DispChar(x, y + 5, *(char *)pdata, DISP_FGND_LIGHT_GRAY); (6)
        OSTimeDly(1);                             (7)
    }
}
```

- L1.5(2) 任务首先获取信号量，该信号量保护对 Borland 编译器随机数生成器函数的访问。要调用信号量，请调用 OSSemPend() 并将其传递给信号量句柄 [参见 L1.1(6)]，该信号量是为保护对随机数生成器函数的访问而创建的。OSSemPend() 的第二个参数用于指定超时。值为 0 表示该任务将永远等待信号量。由于信号量的初始计数为一且没有其他任务请求该信号量，因此允许 Task() 继续执行。如果信号量由另一个任务拥有，µC/OS-II 将挂起此任务并执行下一个最重要的任务。

- L1.5(3) 调用随机数生成器函数并返回 0 到 79 之间（包含）的值。这个值恰好是我们想要在屏幕上显示字符 0（针对此任务）的 x 坐标。

- L1.5(4) 同样，调用随机数生成器，并返回 0 到 15 之间（包含）的数字。此值用于确定要显示的字符的 y 坐标。

- L1.5(5) 通过调用 OSSemPost() 释放信号量。这里我们只需指定信号量句柄。

- L1.5(6) 现在我们可以显示在创建 Task() 时传递给 Task() 的字符了。对于 Task() 的第一个实例，字符是 0，对于最后一个实例，它是 9。我从顶部添加了五行的偏移量，以便不覆盖显示顶部的标题（参见图 1.1）。

- L1.5(7) 最后，Task() 调用 OSTimeDly() 来告知 µC/OS-II 它已执行完毕，并给其他任务运行的机会。值为 1 表示我希望此任务延迟一个时钟滴答，即 5ms，因为滴答率为 200Hz。当调用 OSTimeDly() 时，µC/OS-II 挂起调用函数并执行下一个最重要的任务。在此例中，它是 Task() 的另一个实例，显示 1。此过程对所有 Task() 实例都会进行，这就是图 1.1 呈现当前样子的原因。

如果你在 C:\BC45 目录中安装了 Borland C/C++ v4.5x 编译器，可以对 TEST.C 进行实验。修改 TEST.C 后，可以在 TEST 目录的命令提示符下键入 MAKETEST 来构建新的 TEST.EXE。如果你没有 Borland C/C++ v4.5x 编译器，或将其安装在不同的目录中，可以对 TEST.MAK、INCLUDES.H 和 TEST.LNK 进行相应更改。

SOURCE 目录包含四个文件：INCLUDES.H、OS_CFG.H、TEST.C 和 TEST.LNK。OS_CFG.H 用于确定 µC/OS-II 配置选项。TEST.LNK 是 Borland 链接器 TLINK 的链接器命令文件。

## 1.02 示例 #2

示例 #2 演示了 µC/OS-II 的堆栈检查功能。将显示每个任务使用的堆栈空间量以及空闲堆栈空间量。此外，示例 #2 显示堆栈检查函数 OSTaskStkChk() 的执行时间，因为它取决于每个堆栈的大小。结果表明，使用频繁的堆栈需要的处理时间更少。

示例 #2 的代码位于 \SOFTWARE\uCOS-II\EX2_x86L\BC45 目录中。你可以打开一个 DOS 窗口并键入

```
CD \SOFTWARE\uCOS-II\Ex2_x86L\BC45\TEST
```

要执行示例 #2，请在命令提示符下键入 TEST。DOS 窗口将运行 TEST.EXE 程序。

大约一秒钟后，你应该会看到图 1.3 所示的屏幕。

示例 #2 包含九个任务，如图 1.3 左下角所示。在这九个任务中，µC/OS-II 创建两个内部任务：空闲任务和确定 CPU 使用率的任务。示例 #2 创建其他七个任务。

示例 #2 向你展示了如何显示超出已创建任务数量、上下文切换次数和 CPU 使用率的任务统计信息。具体来说，示例 #2 向你展示了如何找出每个任务实际使用了多少堆栈空间，以及确定每个任务堆栈大小需要多少执行时间。

示例 #2 使用扩展任务创建函数（OSTaskCreateExt()）和 µC/OS-II 堆栈检查功能 [OSTaskStkChk()]。当你事先并不确切知道需要为每个任务分配多少堆栈空间时，堆栈检查非常有用。在这种情况下，你分配比你认为需要的多得多的堆栈空间，并让 µC/OS-II 告诉你实际使用了多少堆栈空间。你显然需要在最坏情况下运行应用程序足够长的时间才能获得有效的数字。你的最终堆栈大小应容纳系统扩展，因此请确保分配多出 10–25%。但是，在安全关键型应用程序中，你甚至可能需要考虑多出 100%！从堆栈检查中得到的是一个大致数字；你并不是在寻找精确的堆栈用量。

µC/OS-II 堆栈检查函数在创建任务时用零填充任务的堆栈。你可以通过告诉 OSTaskCreateExt() 在任务创建时清除堆栈并检查堆栈（即，通过为 opt 参数设置 OS_TASK_OPT_STK_CLR 和 OS_TASK_OPT_STK_CHK）来实现这一点。如果你打算创建和删除任务，则应设置这些选项，以便每次创建任务时都清除新堆栈。你应该注意，让 OSTaskCreateExt() 清除堆栈会增加执行开销，这显然取决于堆栈大小。

µC/OS-II 扫描堆栈，从底部开始，直到找到一个非零条目。在扫描堆栈的过程中，µC/OS-II 递增一个计数器，该计数器指示有多少个条目是空闲的。

示例 #2 的源代码位于 SOURCE 目录中的 TEST.C。要从 TEST 目录到达那里，请键入

```
CD ..\SOURCE
```





TEST.C 的部分内容显示在清单 1.6 中。您可以使用喜欢的代码编辑器查看实际代码。

图 1.3 示例 #2 在 DOS 窗口中运行。

![](img/48effe1f78ef38c2e815fdb3029fd137_40_0.png)

清单 1.6 示例 #2，TEST.C。

```
#include "includes.h"                                             (1)
#define       TASK_STK_SIZE      512                             (2)
#define       TASK_START_ID      0                               (3)
#define       TASK_CLK_ID        1
#define       TASK_1_ID          2
#define       TASK_2_ID          3
#define       TASK_3_ID          4
#define       TASK_4_ID          5
#define       TASK_5_ID          6
#define       TASK_START_PRIO    10                              (4)
#define       TASK_CLK_PRIO      11
#define       TASK_1_PRIO        12
#define       TASK_2_PRIO        13
#define       TASK_3_PRIO        14
```

清单 1.6 示例 #2，TEST.C（续）

```
#define TASK_4_PRIO 15
#define TASK_5_PRIO 16

OS_STK TaskStartStk[TASK_STK_SIZE];
OS_STK TaskClkStk[TASK_STK_SIZE];
OS_STK Task1Stk[TASK_STK_SIZE];
OS_STK Task2Stk[TASK_STK_SIZE];
OS_STK Task3Stk[TASK_STK_SIZE];
OS_STK Task4Stk[TASK_STK_SIZE];
OS_STK Task5Stk[TASK_STK_SIZE];

OS_EVENT *AckMbox;
OS_EVENT *TxMbox;
```

根据您在示例 #1 中学到的知识，您应该能够识别：

- L1.6(1) INCLUDES.H 作为主包含文件。
- L1.6(2) 每个任务的堆栈大小（TASK_STK_SIZE）。同样，为了简单起见，我让所有堆栈大小都相同，但是，使用 µC/OS-II 时，每个任务的堆栈大小可以不同。
- L1.6(5) 任务堆栈的存储。

示例 #2 的 main() 显示在清单 1.7 中，与示例 #1 的 main() 非常相似。我只描述其中的差异。

清单 1.7 示例 #2，TEST.C，main()。

```
void main (void)
{
    OS_STK *ptos;
    OS_STK *pbos;
    INT32U size;

    PC_DispClrScr(DISP_FGND_WHITE);

    OSInit();

    PC_DOSSaveReturn();
    PC_VectSet(uCOS, OSCtxSw);

    PC_ElapsedInit();

    ptos = &TaskStartStk[TASK_STK_SIZE - 1];
```

清单 1.7 示例 #2，TEST.C，main()。（续）

```
pbos     = &TaskStartStk[0];
size     = TASK_STK_SIZE;
OSTaskStkInit_FPE_x86(&ptos, &pbos, &size);      (3)
OSTaskCreateExt(TaskStart,
               (void *)0,
               ptos,                          (5)
               TASK_START_PRIO,               (6)
               TASK_START_ID,                 (7)
               pbos,                          (8)
               size,                          (9)
               (void *)0,                     (10)
               OS_TASK_OPT_STK_CHK | OS_TASK_OPT_STK_CLR); (11)

OSStart();
}
```

L1.7(1) main() 调用 PC_ElapsedInit() 来初始化用于测量 OSTaskStkChk() 执行时间的耗时测量函数。该函数基本上测量两个函数的执行时间（即开销）：PC_ElapsedStart() 和 PC_ElapsedStop()。通过测量此时间，我们可以相当精确地确定执行这两个调用之间包装的代码需要多长时间。

L1.7(3) 示例 #2 中的 TaskStart() 调用浮点仿真库，而不是使用 80486 及更高级 PC 上存在的浮点单元（FPU）。如果未检测到 FPU，Borland 编译器默认使用其仿真库。换句话说，如果您在配备 Intel 80386EX（不带 80387 协处理器）的基于 DOS 的机器上运行 TEST.EXE，则浮点单元将被仿真。不幸的是，仿真库是不可重入的，我们必须对其进行技巧处理，以允许多个任务执行浮点数学运算。目前，我只说我们必须修改任务堆栈以容纳浮点仿真库。此修改通过调用 OSTaskStkInit_FPE_x86() 来完成（参见第 14 章，“80x86 移植”）。您应该从图 1.3 中注意到，TaskStart() 报告的堆栈大小为 624 而不是 1024。这是因为 OSTaskStkInit_FPE_x86() 为浮点仿真库保留了差值。

L1.7(4) 我们不调用 OSTaskCreate() 来创建 TaskStart()，而必须调用 OSTaskCreateExt() [OSTaskCreate() 的扩展版本]，因为我们修改了堆栈，并且还希望在运行时检查堆栈大小（稍后描述）。

L1.7(5) OSTaskStkInit_FPE_x86() 修改栈顶指针，因此我们必须将新指针传递给 OSTaskCreateExt()。

L1.7(6) 我不传递硬编码优先级（如我在示例 #1 中所做），而是创建了一个 #define 符号 [参见 L1.6(4)]。

- L1.7(7) OSTaskCreateExt() 要求您传递任务标识符（ID）。实际值可以是任何值，因为 µC/OS-II 目前并不实际使用此字段。
- L1.7(8) OSTaskStkInit_FPE_x86() 修改栈底指针，因此我们必须将新指针传递给 OSTaskCreateExt()。
- L1.7(9) OSTaskStkInit_FPE_x86() 还修改堆栈大小，因此我们必须将新大小传递给 OSTaskCreateExt()。
- L1.7(10) OSTaskCreateExt() 的参数之一是任务控制块（TCB）扩展指针。示例 #2 中未使用此参数，因此我们只需传递 NULL 指针。
- L1.7(11) 最后，传递给 OSTaskCreateExt() 的最后一个参数是一组选项（即位），用于告诉 OSTaskCreateExt() 我们正在进行堆栈大小检查，并且希望在创建任务时清除堆栈。

TaskStart() 与示例 #1 中描述的类似，并显示在清单 1.8 中。同样，我只描述其中的差异。

清单 1.8 示例 #2，TEST.C，TaskStart()。

```
void TaskStart (void *pdata)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif
INT16S key;

pdata = pdata;

TaskStartDispInit();                                      (1)

OS_ENTER_CRITICAL();
PC_VectSet(0x08, OSTickISR);
PC_SetTickRate(OS_TICKS_PER_SEC);
OS_EXIT_CRITICAL();

OSStatInit();

AckMbox = OSMboxCreate((void *)0);                        (2)
TxMbox = OSMboxCreate((void *)0);

TaskStartCreateTasks();                                   (3)

for (;;) {
TaskStartDisp();

if (PC_GetKey(&key)) {
```

清单 1.8 示例 #2，TEST.C，TaskStart()。（续）

```
if (key == 0x1B) {
    PC_DOSReturn();
}
}

OSCtxSwCtr = 0;
OSTimeDly(OS_TICKS_PER_SEC);
}
}
```

L1.8(1) 虽然函数调用相同，TaskStartDispInit() 初始化显示，如图 1.4 所示。

图 1.4 TaskStartDispInit() 初始化显示。

![](img/48effe1f78ef38c2e815fdb3029fd137_44_0.png)

L1.8(2) µC/OS-II 允许任务或 ISR 向其他任务发送消息。在示例 #2 中，我让任务 4 向任务 5 发送消息，任务 5 将用确认消息回复任务 4（稍后描述）。为此，我们需要创建两个称为邮箱的内核对象。邮箱允许任务或 ISR 向另一个任务发送指针。邮箱只能容纳一个指针。指针指向的内容特定于应用程序，当然，发送方和接收方都需要就消息内容达成一致。

L1.8(3) TaskStartCreateTasks() 使用 OSTaskCreateExt() 创建六个任务。这些任务不执行浮点运算，因此无需调用 OSTaskStkInit_FPE_x86() 来修改堆栈。但是，我正在对这些任务进行堆栈检查，因此我调用 OSTaskCreateExt() 并设置适当的选项。

L1.8(4) 在示例 #1 中，我调用 OSTimeDlyHMSM() 将 TaskStart() 延迟一秒钟。我决定使用 OSTimeDly(OS_TICKS_PER_SEC) 来向您展示可以使用任一方法。但是，OSTimeDly() 比 OSTimeDlyHMSM() 稍快。

Task1() 的代码显示在清单 1.9 中。Task1() 检查七个应用程序任务（由 TaskStart() 创建的六个任务以及 TaskStart() 本身）中每个任务的堆栈大小。

清单 1.9 示例 #2，TEST.C，Task1()。

```
void Task1 (void *pdata)
{
    INT8U err;
    OS_STK_DATA data;
    INT16U time;
    INT8U i;
    char s[80];

    pdata = pdata;
    for (;;) {
        for (i = 0; i < 7; i++) {
            PC_ElapsedStart();
            err = OSTaskStkChk(TASK_START_PRIO + i, &data);
            time = PC_ElapsedStop();
            if (err == OS_NO_ERR) {
                sprintf(s, "%4ld %4ld %4ld %6d",
                    data.OSFree + data.OSUsed,
                    data.OSFree,
                    data.OSUsed,
                    time);
                PC_DispStr(19, 12 + i, s, DISP_FGND_YELLOW);
            }
        }
        OSTimeDlyHMSM(0, 0, 0, 100);
    }
}
```

L1.9(1)

L1.9(3) 通过用 PC_ElapsedStart() 和 PC_ElapsedStop() 调用包装 OSTaskStkChk() 来测量 OSTaskStkChk() 的执行时间。PC_ElapsedStop() 以微秒返回时间差。

L1.9(2) OSTaskStkChk() 是 µC/OS-II 提供的一项服务，允许您的代码确定任务的实际堆栈使用情况。您通过传递要检查的任务的任务优先级来调用 OSTaskStkChk()。函数的第二个参数是指向数据结构的指针



包含有关任务堆栈信息的数据结构。具体来说，OS_STK_DATA 包含已使用的字节数和空闲字节数。OSTaskStkChk() 返回一个错误代码，指示调用是否成功。如果我传递了不存在任务的优先级号，则调用不会成功。

- L1.9(4)
- L1.9(5) OSTaskStkChk() 检索的信息被格式化为字符串并显示。
- L1.9(6) 我决定每秒执行此任务 10 次，但在实际产品或应用程序中，您很可能每隔几秒运行一次堆栈检查。换句话说，浪费宝贵的 CPU 处理时间来确定最坏情况下的堆栈增长是没有意义的。

Task2() 和 Task3() 的代码如清单 1.10 所示。这两个任务都显示一个旋转的轮子。这两个任务几乎相同。Task3() 分配并初始化一个 500 字节的虚拟数组。我想消耗堆栈空间来向您展示，OSTaskStkChk() 将报告 Task3() 的堆栈比 Task2() 少 502 字节（数组占 500 字节，16 位整数占 2 字节）。Task2() 的轮子以每秒 5 次旋转的顺时针方向旋转，Task3() 的轮子以每秒 2.5 次旋转的逆时针方向旋转。Task4() 和 Task5() 如清单 1.11 所示。

> 注意：如果您在 Microsoft Windows 95、98、Me、NT、2000 或 XP 下的窗口中运行示例 #2，旋转可能看起来不够快。只需按住 Alt 键，然后按键盘上的 Enter 键，使 DOS 窗口占据整个屏幕。您可以通过重复该操作返回窗口模式。

### 清单 1.10 示例 #2，TEST.C，Task2() 和 Task3()。

```c
void Task2 (void *data)
{
    data = data;
    for (;;) {
        PC_DispChar(70, 15, '|', DISP_FGND_WHITE + DISP_BGND_RED);
        OSTimeDly(10);
        PC_DispChar(70, 15, '/', DISP_FGND_WHITE + DISP_BGND_RED);
        OSTimeDly(10);
        PC_DispChar(70, 15, '-', DISP_FGND_WHITE + DISP_BGND_RED);
        OSTimeDly(10);
        PC_DispChar(70, 15, '\\', DISP_FGND_WHITE + DISP_BGND_RED);
        OSTimeDly(10);
    }
}
```

### 清单 1.10 示例 #2，TEST.C，Task2() 和 Task3()。（续）

```c
void Task3 (void *data)
{
    char dummy[500];
    INT16U i;

    data = data;
    for (i = 0; i < 499; i++) {
        dummy[i] = '?';
    }

    for (;;) {
        PC_DispChar(70, 16, '|', DISP_FGND_WHITE + DISP_BGND_BLUE);
        OSTimeDly(20);
        PC_DispChar(70, 16, '\\', DISP_FGND_WHITE + DISP_BGND_BLUE);
        OSTimeDly(20);
        PC_DispChar(70, 16, '-', DISP_FGND_WHITE + DISP_BGND_BLUE);
        OSTimeDly(20);
        PC_DispChar(70, 16, '/', DISP_FGND_WHITE + DISP_BGND_BLUE);
        OSTimeDly(20);
    }
}
```

### 清单 1.11 示例 #2，TEST.C，Task4() 和 Task5()。

```c
void Task4 (void *data)
{
    char txmsg;
    INT8U err;

    data = data;
    txmsg = 'A';
    for (;;) {
        OSMboxPost(TxMbox, (void *)&txmsg);    (1)
        OSMboxPend(AckMbox, 0, &err);          (2)
        txmsg++;                               (3)
        if (txmsg == 'Z') {
            txmsg = 'A';
        }
    }
}
```

### 清单 1.11 示例 #2，TEST.C，Task4() 和 Task5()。（续）

```c
void Task5 (void *data)
{
    char *rxmsg;
    INT8U err;

    data = data;
    for (;;) {
        rxmsg = (char *)OSMboxPend(TxMbox, 0, &err);      (4)
        PC_DispChar(70, 18, *rxmsg, DISP_FGND_YELLOW + DISP_BGND_RED); (5)
        OSTimeDlyHMSM(0, 0, 1, 0);                        (6)
        OSMboxPost(AckMbox, (void *)1);                   (7)
    }
}
```

- L1.11(1) Task4() 通过将消息发布到 TxMbox，向 Task5() 发送一条消息（一个 ASCII 字符）。
- L1.11(2) 然后 Task4() 通过等待 AckMbox 来等待 Task5() 的确认。OSMboxPend() 调用的第二个参数指定超时，我指定永远等待，因为我传递了值 0。通过指定非零值，Task4() 将在指定超时后放弃等待。超时以时钟滴答的整数个数指定。
- L1.11(3) 当 Task5() 确认前一条消息时，消息会发生变化。
- L1.11(4) 当 Task5() 开始执行时，它会立即（永远）等待通过邮箱 TxMbox 到达的消息。
- L1.11(5) 当消息到达时，Task5() 在屏幕上显示它。
- L1.11(6)
- L1.11(7) 然后 Task5() 在确认 Task4() 之前等待一秒钟。我决定等待一秒钟，以便您可以在屏幕上看到它的变化。事实上，Task5() 或 Task4() 中必须有一个延迟，否则所有较低优先级的任务都将不允许运行！

最后，TaskClk() 的代码如清单 1.12 所示。此任务每秒执行一次，只需从名为 PC_GetDateTime() 的 PC 服务获取当前日期和时间（参见第 18 章，“PC 服务”），并在屏幕上显示它。

### 清单 1.12 示例 #2，TEST.C，TaskClk()。

```c
void TaskClk (void *data)
{
    char s[40];

    data = data;
    for (;;) {
        PC_GetDateTime(s);
        PC_DispStr(60, 23, s, DISP_FGND_BLUE + DISP_BGND_CYAN);
        OSTimeDly(OS_TICKS_PER_SEC);
    }
}
```

如果您已在 C:\BC45 目录中安装 Borland C/C++ v4.5x 编译器，则可以试验 TEST.C。修改 TEST.C 后，您可以在 TEST 目录的命令提示符下键入 MAKE TEST 来构建新的 TEST.EXE。如果您没有 Borland C/C++ v4.5x 编译器，或将其安装在不同的目录中，则可以相应地更改 TEST.MAK、INCLUDES.H 和 TEST.LNK。

SOURCE 目录包含四个文件：INCLUDES.H、OS_CFG.H、TEST.C 和 TEST.LNK。OS_CFG.H 用于确定 µC/OS-II 配置选项。TEST.LNK 是 Borland 链接器 TLINK 的链接器命令文件。

## 1.03 示例 #3

示例 #3 展示了如何扩展 µC/OS-II 的功能。具体来说，示例 #3 使用 OSTaskCreateExt() 的 TCB 扩展功能、用户定义的上下文切换钩子 [OSTaskSwHook()]、用户定义的统计任务钩子 [OSTaskStatHook()] 和消息队列。在此示例中，您应该看到确定任务执行次数和任务执行所需时间是多么容易。执行时间可用于确定任务相对于其他任务的 CPU 使用率。

示例 #3 的代码位于 \SOFTWARE\uCOS-II\EX3_x86L\BC45 目录中。您可以打开一个 DOS 窗口并键入

```
CD \SOFTWARE\uCOS-II\EX3_x86L\BC45\TEST
```

照常，要执行示例 #3，请在命令提示符下键入 TEST。DOS 窗口运行 TEST.EXE 程序。

大约一秒钟后，您应该会看到图 1.5 所示的屏幕。我在捕获屏幕截图之前让 TEST.EXE 运行了几秒钟。显示了七个任务，以及它们执行的次数（计数器列）、每个任务的执行时间（微秒）（Exec.Time(uS) 列）、自开始以来的总执行时间（Tot.Exec.Time(uS) 列），最后是每个任务相对于其他任务的执行时间百分比（%Tot. 列）。

示例 #3 包含九个任务，如图 1.5 左下角所示。在这九个任务中，µC/OS-II 创建两个内部任务：空闲任务和确定 CPU 使用率的任务。示例 #3 创建其他七个任务。

### 图 1.5 在 DOS 窗口中运行的示例 #3。

![](img/48effe1f78ef38c2e815fdb3029fd137_50_0.png)

TEST.C 的部分内容如清单 1.13 所示。您可以使用喜欢的代码编辑器查看实际代码。

### 清单 1.13 示例 #3，TEST.C。

```c
#include "includes.h"

#define             TASK_STK_SIZE     512

#define             TASK_START_ID     0
#define             TASK_CLK_ID       1
#define             TASK_1_ID         2
#define             TASK_2_ID         3
#define             TASK_3_ID         4
#define             TASK_4_ID         5
#define             TASK_5_ID         6
```

### 清单 1.13 示例 #3，TEST.C。（续）

```c
#define             TASK_START_PRIO         10
#define             TASK_CLK_PRIO           11
#define             TASK_1_PRIO             12
#define             TASK_2_PRIO             13
#define             TASK_3_PRIO             14
#define             TASK_4_PRIO             15
#define             TASK_5_PRIO             16

#define             MSG_QUEUE_SIZE          20

typedef struct {                                    (1)
    char            TaskName[30];
    INT16U          TaskCtr;
    INT16U          TaskExecTime;
    INT32U          TaskTotExecTime;
} TASK_USER_DATA;

OS_STK              TaskStartStk[TASK_STK_SIZE];
OS_STK              TaskClkStk[TASK_STK_SIZE];
OS_STK              Task1Stk[TASK_STK_SIZE];
OS_STK              Task2Stk[TASK_STK_SIZE];
OS_STK              Task3Stk[TASK_STK_SIZE];
OS_STK              Task4Stk[TASK_STK_SIZE];
OS_STK              Task5Stk[TASK_STK_SIZE];

TASK_USER_DATA      TaskUserData[7];                (2)

OS_EVENT            *MsgQueue;                      (3)
void                *MsgQueueTbl[20];
```

- L1.13(1) 创建一个数据结构以保存有关任务的其他信息。具体来说，该数据结构允许您为任务添加名称（µC/OS-II 不直接提供此功能），跟踪任务执行的次数、任务执行所需的时间，最后是任务执行的总时间。
- L1.13(2) 分配一个 TASK_USER_DATA 结构数组，以保存每个创建任务的信息（空闲任务和统计任务除外）。
- L1.13(3) µC/OS-II 提供另一种称为消息队列的消息传递机制。消息队列类似于邮箱，不同之处在于，队列可以保存多个消息（即指针），而不是只能发送单个指针。因此，消息队列允许您的任务或 ISR 向其他任务发送消息。每个指针指向的内容特定于应用程序，当然，发送方和接收方都需要就消息内容的



消息。创建消息队列需要两个元素：一个 OS_EVENT 结构和一个指针数组。队列的深度由指针数组中分配的指针数量决定。在此示例中，消息队列包含 20 个条目。

main() 在清单 1.14 中显示。再次，仅描述新功能。

### Listing 1.14 Example #3, TEST.C main().

```c
void main (void)
{
    PC_DispClrScr(DISP_BGND_BLACK);

    OSInit();

    PC_DOSSaveReturn();

    PC_VectSet(uCOS, OSCtxSw);

    PC_ElapsedInit();

    strcpy(TaskUserData[TASK_START_ID].TaskName, "StartTask");             (1)
    OSTaskCreateExt(TaskStart,
                    (void *)0,
                    &TaskStartStk[TASK_STK_SIZE - 1],
                    TASK_START_PRIO,
                    TASK_START_ID,
                    &TaskStartStk[0],
                    TASK_STK_SIZE,
                    &TaskUserData[TASK_START_ID],
                    0);                                                    (2)

    OSStart();
}
```

L1.14(1) 在创建任务之前，我们使用 ANSI C 库函数 strcpy() 为任务分配一个名称。名称存储在分配给任务的数据结构中 [参见 L1.13(1)]。

L1.14(2) TaskStart() 使用 OSTaskCreateExt() 创建，并传递指向其用户数据结构的指针。µC/OS-II 中每个任务的 TCB 都可以存储指向用户提供的数据结构的指针（有关详细信息，请参见第 3 章，“内核结构”）。此功能允许您扩展 µC/OS-II 的功能，如您不久将看到的。

The code for TaskStart() is shown in Listing 1.15.

TaskStart() 的代码显示在清单 1.15 中。

### Listing 1.15 Example #3, TEST.C, TaskStart().

```c
void TaskStart (void *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    INT16S key;

    pdata = pdata;

    TaskStartDispInit();

    OS_ENTER_CRITICAL();
    PC_VectSet(0x08, OSTickISR);
    PC_SetTickRate(OS_TICKS_PER_SEC);
    OS_EXIT_CRITICAL();

    OSStatInit();

    MsgQueue = OSQCreate(&MsgQueueTbl[0], MSG_QUEUE_SIZE);    (1)
    TaskStartCreateTasks();                                    (2)

    for (;;) {
        TaskStartDisp();

        if (PC_GetKey(&key)) {
            if (key == 0x1B) {
                PC_DOSReturn();
            }
        }

        OSCtxSwCtr = 0;
        OSTimeDly(OS_TICKS_PER_SEC);
    }
}
```

L1.15(1) 除了创建 Task1()、Task2()、Task3() 和 Task4() 使用的消息队列外，没有添加太多内容。

L1.15(2) 与示例 #2 类似，TaskStartCreateTasks() 创建六个任务。区别在于每个任务都分配了 TaskUserData[] 数组中的一个条目。在创建每个任务时，都会为其分配一个名称，就像我创建 TaskStart() 时所做的那样 [参见 L1.14(1)]。

As soon as TaskStart() calls OSTimeDly(OS_TICKS_PER_SEC), µC/OS-II locates the next highest priority task that's ready to run, which is Task1(). Listing 1.16 shows the code for Task1(), Task2(), Task3(), and Task4() because I discuss them next.

一旦 TaskStart() 调用 OSTimeDly(OS_TICKS_PER_SEC)，µC/OS-II 就会找到下一个就绪的最高优先级任务，即 Task1()。清单 1.16 显示了 Task1()、Task2()、Task3() 和 Task4() 的代码，因为我接下来将讨论它们。

### Listing 1.16 Example #3, TEST.C, Task1() through Task4().

```c
void Task1(void *pdata)
{
    char *msg;
    INT8U err;

    pdata = pdata;
    for (;;) {
        msg = (char *)OSQPend(MsgQueue, 0, &err);      (1)
        PC_DispStr(70, 13, msg, DISP_FGND_YELLOW + DISP_BGND_BLUE); (2)
        OSTimeDlyHMSM(0, 0, 0, 100);                    (3)
    }
}

void Task2(void *pdata)
{
    char msg[20];

    pdata = pdata;
    strcpy(&msg[0], "Task 2");
    for (;;) {
        OSQPost(MsgQueue, (void *)&msg[0]);             (4)
        OSTimeDlyHMSM(0, 0, 0, 500);                    (5)
    }
}
```

### Listing 1.16 Example #3, TEST.C, Task1() through Task4(). (Continued)

```c
void Task3 (void *pdata)
{
    char msg[20];

    pdata = pdata;
    strcpy(&msg[0], "Task 3");
    for (;;) {
        OSQPost(MsgQueue, (void *)&msg[0]);      (6)
        OSTimeDlyHMSM(0, 0, 0, 500);
    }
}

void Task4 (void *pdata)
{
    char msg[20];

    pdata = pdata;
    strcpy(&msg[0], "Task 4");
    for (;;) {
        OSQPost(MsgQueue, (void *)&msg[0]);      (7)
        OSTimeDlyHMSM(0, 0, 0, 500);
    }
}
```

- L1.16(1) Task1() 通过消息队列永久等待消息到达。
- L1.16(2) 当消息到达时，它会在屏幕上显示。
- L1.16(3) 任务延迟 100ms，以便您查看接收到的消息。
- L1.16(4) Task2() 通过消息队列向 Task1() 发送消息“Task 2”。
- L1.16(5) Task2() 在发送另一条消息前等待半秒钟。
- L1.16(6)
- L1.16(7) Task3() 和 Task4() 发送它们的消息，并且在消息之间也等待半秒钟。

Another task, Task5() (not shown) does nothing useful except delay itself for 1/10 of a second. Note that all µC/OS-II tasks must call a service provided by µC/OS-II to wait either for time to expire or for an event to occur. If this action is not done, the task prevents all lower priority tasks from running.

另一个任务 Task5()（未显示）除了将自身延迟 1/10 秒外，不做任何有用的工作。请注意，所有 µC/OS-II 任务都必须调用 µC/OS-II 提供的服务，以等待时间过期或事件发生。如果不执行此操作，该任务将阻止所有较低优先级的任务运行。

Finally, TaskClk() (also not shown) displays the current date and time once a second.

最后，TaskClk()（同样未显示）每秒显示一次当前日期和时间。

Events happen behind the scenes that are not apparent just by looking at the tasks in TEST.C. µC/OS-II is provided in source form, and it’s quite easy to add functionality to µC/OS-II through special functions called hooks. As of v2.52, nine hook functions exist, and the prototypes for these functions are shown in Listing 1.17.

仅通过查看 TEST.C 中的任务，无法察觉幕后发生的事件。µC/OS-II 以源代码形式提供，通过称为钩子的特殊函数，可以非常轻松地为 µC/OS-II 添加功能。截至 v2.52，存在九个钩子函数，这些函数的原型显示在清单 1.17 中。

### Listing 1.17 µC/OS-II's hooks.

```c
void OSInitHookBegin(void);
void OSInitHookEnd(void);
void OSTaskCreateHook(OS_TCB *ptcb);
void OSTaskDelHook(OS_TCB *ptcb);
void OSTaskIdleHook(void);
void OSTaskStatHook(void);
void OSTaskSwHook(void);
void OSTCBInitHook(OS_TCB *ptcb);
void OSTimeTickHook(void);
```

The hook functions are normally found in a file called OS_CPU.C.c and are generally written by the person who does the port for the processor you intend to use. However, if you set a configuration constant called OS_CPU_HOOKS_EN to 0, you can declare the hook functions in a different file. OS_CPU_HOOKS_EN is one of many configuration constants found in the header file OS_CFG.H. Every project that uses µC/OS-II needs its own version of OS_CFG.H because you might want to configure µC/OS-II differently for each project. Each example provided in this book contains its own OS_CFG.H in the SOURCE directory.

钩子函数通常位于名为 OS_CPU.C.c 的文件中，并通常由为您打算使用的处理器进行移植的人编写。但是，如果将名为 OS_CPU_HOOKS_EN 的配置常量设置为 0，则可以在不同的文件中声明钩子函数。OS_CPU_HOOKS_EN 是头文件 OS_CFG.H 中的许多配置常量之一。每个使用 µC/OS-II 的项目都需要自己的 OS_CFG.H 版本，因为您可能希望为每个项目以不同方式配置 µC/OS-II。本书中提供的每个示例都在 SOURCE 目录中包含其自己的 OS_CFG.H。

In Example #3, I set OS_CPU_HOOKS_EN to 0 and redefined the functionality of the hook functions in TEST.C. As shown in Listing 1.18, seven of the nine hooks don't actually do anything and thus don't contain any code.

在示例 #3 中，我将 OS_CPU_HOOKS_EN 设置为 0，并在 TEST.C 中重新定义了钩子函数的功能。如清单 1.18 所示，九个钩子中的七个实际上不执行任何操作，因此不包含任何代码。

### Listing 1.18 Example #3, TEST.C, empty hook functions.

```c
void OSInitHookBegin (void)
{
}

void OSInitHookEnd (void)
{
}

void OSTaskCreateHook (OS_TCB *ptcb)
{
    ptcb = ptcb;
}

void OSTaskDelHook (OS_TCB *ptcb)
{
    ptcb = ptcb;
}
```

### Listing 1.18 Example #3, TEST.C, empty hook functions. (Continued)

```c
void OSTaskIdleHook (void)
{
}

void OSTCBInitHook (OS_TCB *ptcb)
{
    ptcb = ptcb;
}

void OSTimeTickHook (void)
{
}
```

The code for OSTaskSwHook() is shown in Listing 1.19 and allows us to measure the execution time of each task, keeps track of how often each task executes, and accumulates total execution times of each task. OSTaskSwHook() is called when µC/OS-II switches from a low priority task to a higher priority task.

OSTaskSwHook() 的代码显示在清单 1.19 中，允许我们测量每个任务的执行时间，跟踪每个任务执行的频率，并累积每个任务的总执行时间。当 µC/OS-II 从低优先级任务切换到高优先级任务时，会调用 OSTaskSwHook()。

### Listing 1.19 The task switch hook, OSTaskSwHook().

```c
void OSTaskSwHook (void)
{
    INT16U    time;
    TASK_USER_DATA *puser;

    time = PC_ElapsedStop();                    (1)
    PC_ElapsedStart();                          (2)
    puser = OSTCBCur->OSTCBExtPtr;              (3)
    if (puser != (TASK_USER_DATA *)0) {         (4)
        puser->TaskCtr++;                       (5)
        puser->TaskExecTime  = time;            (6)
        puser->TaskTotExecTime += time;         (7)
    }
}
```

L1.19(1) PC 上的定时器通过 PC_ElapsedStop() 获取被切换出的任务的执行时间。

It is assumed that the timer was started by calling PC_ElapsedStart() when the task was switched in. The first context switch probably reads an incorrect value, but this is not really critical.

假定定时器是在任务切换入时通过调用 PC_ElapsedStart() 启动的。第一次上下文切换可能读取不正确的值，但这并不重要。

When OSTaskSwHook() is called, the global pointer OSTCBCur points to the TCB of the current task, while OSTCBHighRdy points to the TCB of the new task. In this case, however, we don't use OSTCBHighRdy. OSTaskSwHook() retrieves the pointer to the TCB extension that was passed in OSTaskCreateExt().

调用 OSTaskSwHook() 时，全局指针 OSTCBCur 指向当前任务的 TCB，而 OSTCBHighRdy 指向新任务的 TCB。但是，在此示例中，我们不使用 OSTCBHighRdy。OSTaskSwHook() 检索在 OSTaskCreateExt() 中传递的 TCB 扩展指针。

We then check to make sure we don't de-reference a NULL pointer. In fact, some of the tasks in this example do not contain a TCB extension pointer: the idle and the statistic tasks.

然后，我们检查以确保不会解引用 NULL 指针。事实上，此示例中的某些任务不包含 TCB 扩展指针：空闲任务和统计任务。

We increment a counter that indicates how many times the task has executed. This counter is useful to determine if a particular task is running.

我们递增一个计数器，指示任务执行了多少次。此计数器有助于确定特定任务是否正在运行。

The measured execution time (in microseconds) is stored in the TCB extension.

测量的执行时间（以微秒为单位）存储在 TCB 扩展中。

The total execution time (in microseconds) of the task is also stored in the TCB extension. This element allows you to determine the percent of time each task takes with respect to other tasks in an application (discussed shortly).

任务的总执行时间（以微秒为单位）也存储在 TCB 扩展中。此元素允许您确定每个任务相对于应用程序中其他任务所占的时间百分比（稍后讨论）。

When enabled (see OS_TASK_STAT_EN in OS_CFG.H), the statistic task OSTaskStat() calls the user-definable function OSTaskStatHook() that is shown in Listing 1.20. OSTaskStatHook() is called every second.

启用后（请参见 OS_CFG.H 中的 OS_TASK_STAT_EN），统计任务 OSTaskStat() 会调用用户可定义的函数 OSTaskStatHook()，如清单 1.20 所示。OSTaskStatHook() 每秒调用一次。

### Listing 1.20 The statistic task hook, OSTaskStatHook().

```c
void OSTaskStatHook (void)
{
    char   s[80];
    INT8U  i;
    INT32U total;
    INT8U  pct;

    total = 0L;
    for (i = 0; i < 7; i++) {
        total += TaskUserData[i].TaskTotExecTime;   (1)
        DispTaskStat(i);                            (2)
    }
}





### 清单 1.20 静态任务钩子，OSTaskStatHook()。（续）

```
if (total > 0) {
    for (i = 0; i < 7; i++) {
        pct = 100 * TaskUserData[i].TaskTotExecTime / total;  (3)
        sprintf(s, "%3d %%", pct);
        PC_DispStr(62,  (4)
                   i + 11,
                   s,
                   DISP_FGND_BLACK + DISP_BGND_LIGHT_GRAY);
    }
}
if (total > 100000000L) {
    for (i = 0; i < 7; i++) {
        TaskUserData[i].TaskTotExecTime = 0L;
    }
}
}
```

- L1.20(1) 计算了所有任务（统计任务除外）的总执行时间。
- L1.20(2) DispTaskStat() 在屏幕的适当位置显示各个任务的统计信息，并负责将数值转换为 ASCII。此外，DispTaskStat() 还显示每个任务的名称。
- L1.20(3)
- L1.20(4) 计算并显示每个任务的百分比执行时间。

如果您已在 C:\BC45 目录中安装 Borland C/C++ v4.5x 编译器，可以使用 TEST.C 进行实验。修改 TEST.C 后，可以在 TEST 目录的命令提示符下输入 MAKETEST 来构建新的 TEST.EXE。如果您没有安装 Borland C/C++ v4.5x 编译器，或将其安装在不同的目录中，可以相应地修改 TEST.MAK、INCLUDES.H 和 TEST.LNK。

SOURCE 目录包含四个文件：INCLUDES.H、OS_CFG.H、TEST.C 和 TEST.LNK。OS_CFG.H 用于确定 µC/OS-II 配置选项。TEST.LNK 是 Borland 链接器 TLINK 的链接命令文件。

## 1.04 示例 #4

µC/OS-II 完全用 C 语言编写，并需要一些特定于处理器的代码来适应不同的处理器。这种特定于处理器的代码称为 *移植*。本书为 Intel 80x86 处理器系列提供了两个移植：Ix86L（参见第 14 章）和 Ix86L-FP（参见第 15 章）。Ix86L 用于不幸没有 FPU 的 80x86 处理器，并且到目前为止所有示例中都使用了 Ix86L。您应该注意，Ix86L 仍然可以在带有 FPU 的 80x86 处理器上运行。Ix86L-FP 允许您的应用程序使用高端 80x86 兼容处理器的浮点硬件功能。示例 #4 使用 Ix86L-FP。

在本示例中，我创建了 10 个相同的任务，每个任务每秒运行 200 次。每个任务计算一个角度（以度为单位）的正弦和余弦。每个任务计算的角度相互偏移 36 度（360 度除以 10 个任务）。每次任务执行时，它将要计算的角度递增 0.01 度。

示例 #4 的代码位于 \SOFTWARE\uCOS-II\EX4_x86L.FP\BC45 目录中。您可以打开一个 DOS 窗口并输入

```
CD \SOFTWARE\uCOS-II\Ex4_x86L.FP\BC45\TEST
```

与往常一样，要执行示例 #4，只需在命令行提示符下输入 TEST。DOS 窗口运行 TEST.EXE 程序。

大约两秒后，您应该会看到图 1.6 所示的屏幕。我在捕获屏幕截图之前让 TEST.EXE 运行了几秒钟。

示例 #4 包含 13 个任务，如图 1.6 左下角所示。在这 13 个任务中，µC/OS-II 创建了两个内部任务：空闲任务和一个确定 CPU 使用率的任务。示例 #4 创建了其余 11 个任务。

### 图 1.6 在 DOS 窗口中运行的示例 #4。

![](img/48effe1f78ef38c2e815fdb3029fd137_60_0.png)

到现在，您应该能够熟悉 TEST.C 了。示例 #4 没有引入太多新概念。然而，幕后有一些微妙之处，我将在讨论 TEST.C 中的几个项目后加以描述。列表 1.21 显示了创建 10 个相同应用程序任务的代码。

### 清单 1.21 示例 #4，TEST.C，TaskStartCreateTasks()。

```
static void TaskStartCreateTasks (void)
{
    INT8U i;
    INT8U prio;

    for (i = 0; i < N_TASKS; i++) {
        prio      = i + 1;                                    (1)
        TaskData[i] = prio;                                   (2)
        OSTaskCreateExt(Task,
                        (void *)&TaskData[i],                 (3)
                        &TaskStk[i][TASK_STK_SIZE - 1],
                        prio,
                        0,
                        &TaskStk[i][0],
                        TASK_STK_SIZE,
                        (void *)0,
                        OS_TASK_OPT_SAVE_FP);                 (4)
    }
}
```

- L1.21(1) 由于 µC/OS-II 不允许同一优先级存在多个任务，我将相同任务的优先级偏移了 1，因为任务优先级 #0 已分配给 TaskStart()。
- L1.21(2) 每个任务的任务优先级存放在一个数组中。
- L1.21(3) µC/OS-II 允许您在任务首次启动时向任务传递一个参数。该参数是一个指针，我通常将其称为 pdata（指向数据的指针）。数组中保存的任务优先级实际上是作为任务参数 pdata 传递的。
- L1.21(4) 每个任务都在执行浮点计算，我们希望告诉移植（参见第 15 章）在上下文切换期间保存浮点寄存器。

### 清单 1.22 示例 #4，TEST.C，Task()。

```
void Task (void *pdata)
{
    FP32  x;
    FP32  y;
    FP32  angle;
    FP32  radians;
    char  s[81];
    INT8U ypos;

    ypos  = *(INT8U *)pdata + 7;
    angle = (FP32)(*(INT8U *)pdata) * (FP32)36.0;
    for (;;) {
        radians = (FP32)2.0 * (FP32)3.141592 * angle / (FP32)360.0;
        x       = cos(radians);
        y       = sin(radians);
        sprintf(s, " %2d   %8.3f %8.3f   %8.3f",
                *(INT8U *)pdata, angle, x, y);
        PC_DispStr(0, ypos, s, DISP_FGND_BLACK + DISP_BGND_LIGHT_GRAY);
        if (angle >= (FP32)360.0) {
            angle = (FP32)0.0;
        } else {
            angle += (FP32)0.01;
        }
        OSTimeDly(1);
    }
}
```

- L1.22(1) 参数 pdata 指向一个包含任务优先级的 8 位整数。为了让每个任务计算不同的角度（其实这并不重要），我决定将每个任务偏移 36 度。
- L1.22(2) sin() 和 cos() 使用弧度而不是角度，因此需要进行转换。
- L1.22(3) 每个任务延迟一个时钟节拍（即 50ms），因此每个任务每秒执行 200 次。

除了在 TaskStartCreateTasks() 中指定 OS_TASK_OPT_SAVE_FP 之外，您无法从 TEST.C 中看出我们正在使用与其他示例不同的移植。事实上，在创建任务时始终指定选项 OS_TASK_OPT_SAVE_FP 可能是个好主意 [使用 OSTaskCreateExt()]，如果移植支持浮点硬件，µC/OS-II 可以在上下文切换期间采取必要措施来保存和检索浮点寄存器。这实际上是 µC/OS-II 的优点之一：您的应用程序可以在不同处理器之间移植。

要使用不同的移植（至少对于 80x86 而言），您只需更改以下文件：

## INCLUDES.H（在 SOURCE 目录中）：

而不是包含：

```
\software\uCOS-II\i8x86\bc45\os_cpu.h
```

您只需指向不同的目录：

```
\software\uCOS-II\i8x86-fp\bc45\os_cpu.h
```

## TEST.LNK（在 SOURCE 目录中）：

链接命令文件在非浮点版本中包含浮点仿真库：

```
C:\BC45\LIB\EMU.LIB
```

对于使用 FPU 的代码，需要引用硬件浮点库：

```
C:\BC45\LIB\FP87.LIB
```

## TEST.MAK（在 TEST 目录中）：

移植的目录从以下内容更改：

```
PORT=\SOFTWARE\uCOS-II\Ix86L\BC45
```

到：

```
PORT=\SOFTWARE\uCOS-II\Ix86L-FP\BC45
```

宏 C_FLAGS 中的编译器标志为浮点版本的代码包含 -f287，而在非浮点版本中则省略它。

# 实时系统概念

实时系统的特点是，如果系统的逻辑正确性和时序正确性属性未得到满足，将导致严重后果。实时系统分为两种类型：软实时和硬实时。在软实时系统中，系统会尽快执行任务，但任务不必在特定时间完成。在硬实时系统中，任务不仅必须正确执行，而且必须按时执行。大多数实时系统兼具软性和硬性要求。实时应用涵盖广泛领域，但大多数实时系统都是嵌入式系统。嵌入式系统是内置于系统中的计算机，用户不将其视为计算机。以下列表显示了几个嵌入式系统示例。

- 过程控制
  - 食品加工
  - 化工厂
- 汽车
  - 发动机控制
  - 防抱死制动系统
- 办公自动化
  - 传真机
  - 复印机
- 计算机外设
  - 打印机
  - 终端
  - 扫描仪
  - 调制解调器
- 通信
  - 交换机
  - 路由器
- 机器人
- 航空航天
  - 飞行管理系统
  - 武器系统
  - 喷气发动机控制
- 家用
  - 微波炉
  - 洗碗机
  - 洗衣机
  - 恒温器

实时软件应用程序通常比非实时应用程序更难设计。本章描述了实时概念。





## 2.00 前台/后台系统

低复杂度的小型系统通常如图 2.1 所示进行设计。这些系统称为前台/后台系统或超级循环。应用程序由一个无限循环组成，该循环调用模块（即函数）以执行所需操作（后台）。中断服务例程（ISR）处理异步事件（前台）。前台也称为中断级；后台称为任务级。关键操作必须由 ISR 执行，以确保它们能及时处理。因此，ISR 往往执行时间比应该的要长。此外，ISR 为后台模块提供的信息，直到后台例程获得执行机会才会被处理，这称为任务级响应。最坏情况下的任务级响应时间取决于后台循环执行所需的时间。由于典型代码的执行时间不是恒定的，因此循环中连续多次通过某一部分所需的时间是不确定的。此外，如果对代码进行更改，循环的时序将受到影响。

### 图 2.1 前台/后台系统。

![](img/48effe1f78ef38c2e815fdb3029fd137_65_0.png)

大多数基于微控制器的大批量应用（例如微波炉、电话、玩具等）都设计为前台/后台系统。此外，在基于微控制器的应用中，从功耗角度来看，停止处理器并在 ISR 中执行所有处理可能更好。

## 2.01 代码关键段

代码关键段，也称为*关键区域*，是指需要被原子化处理的代码。代码关键段开始执行后，不得被中断。为确保执行不被中断，通常在执行关键代码之前禁用中断，并在关键代码执行完毕后启用中断（另请参见第 2.03 节，“共享资源”）。

## 2.02 资源

资源是任务使用的任何实体。因此，资源可以是 I/O 设备，例如打印机、键盘、显示器、变量、结构体或数组。

## 2.03 共享资源

共享资源是可被多个任务使用的资源。每个任务都应获得对共享资源的独占访问权限，以防止数据损坏。此过程称为*互斥*，确保互斥的技术在第 2.18 节“互斥”中讨论。

## 2.04 多任务

多任务是在多个任务之间调度和切换中央处理器（CPU）的过程；单个 CPU 在多个顺序任务之间切换注意力。多任务类似于具有多个后台的前台/后台系统。多任务最大限度地利用了 CPU，并支持应用程序的模块化构建。多任务最重要的方面之一是，它允许应用程序员管理实时应用程序固有的复杂性。如果使用多任务，应用程序通常更容易设计和维护。

## 2.05 任务

任务，也称为*线程*，是一个简单的程序，它认为自己独占了 CPU。实时应用程序的设计过程涉及将要完成的工作拆分为负责问题一部分的任务。每个任务都分配了一个优先级、自己的一组 CPU 寄存器和自己的堆栈区域（如图 2.2 所示）。

每个任务通常是一个无限循环，可以处于五种状态之一：*休眠*、*就绪*、*运行*、*等待*（等待事件）或 *ISR*（被中断）（图 2.3）。休眠状态对应于驻留在内存中但尚未提供给多任务内核的任务。当任务可以执行但其优先级低于当前运行任务时，任务处于就绪状态。当任务控制 CPU 时，任务处于运行状态。当任务需要事件发生时（例如，等待 I/O 操作完成、共享资源可用、定时脉冲发生或时间过期），任务处于等待状态。最后，当发生中断且 CPU 正在处理中断时，任务处于 ISR 状态。图 2.3 还显示了 µC/OS-II 提供的用于使任务在状态之间转换的函数。

### 图 2.2 多个任务。

![](img/48effe1f78ef38c2e815fdb3029fd137_67_0.png)

### 图 2.3 任务状态。

![](img/48effe1f78ef38c2e815fdb3029fd137_68_0.png)

## 2.06 上下文切换（或任务切换）

当多任务内核决定运行不同任务时，它会将当前任务的上下文（CPU 寄存器）保存在当前任务的上下文存储区域——即其堆栈中（图 2.2）。执行此操作后，新任务的上下文从其存储区域恢复，然后恢复执行新任务的代码。此过程称为上下文切换或任务切换。上下文切换会给应用程序增加开销。CPU 拥有的寄存器越多，开销越高。执行上下文切换所需的时间取决于 CPU 需要保存和恢复的寄存器数量。不应根据内核每秒能执行多少次上下文切换来评判实时内核的性能。

## 2.07 内核

内核是多任务系统中负责任务管理（即管理 CPU 时间）和任务间通信的部分。内核提供的基本服务是上下文切换。使用实时内核通常可以简化系统设计，因为它允许将应用程序划分为由内核管理的多个任务。

内核会给系统增加开销，因为内核提供的服务需要执行时间。开销的大小取决于调用这些服务的频率。在设计良好的应用程序中，内核占用 2% 到 5% 的 CPU 时间。由于内核是添加到应用程序中的软件，它需要额外的 ROM（代码空间）和用于内核数据结构的额外 RAM（数据空间），并且每个任务都需要自己的堆栈空间，这会迅速消耗 RAM。

单片机通常无法运行实时内核，因为它们的 RAM 非常少。内核通过提供不可或缺的服务（例如信号量管理、邮箱、队列和时间延迟）来让您更好地利用 CPU。在使用实时内核设计系统后，您将不想回到前台/后台系统。

## 2.08 调度器

调度器，也称为分发器，是内核中负责确定下一个运行哪个任务的部分。大多数实时内核基于优先级。每个任务根据其重要性分配一个优先级。每个任务的优先级是特定于应用程序的。在基于优先级的内核中，CPU 控制权始终分配给就绪的最高优先级任务。然而，最高优先级任务何时获得 CPU 取决于所使用的内核类型。存在两种基于优先级的内核：非抢占式和抢占式。

## 2.09 非抢占式内核

非抢占式内核要求每个任务都要执行某些操作以显式放弃对 CPU 的控制。为维持并发的假象，此过程必须频繁执行。非抢占式调度也称为协作式多任务；任务相互协作以共享 CPU。异步事件仍由 ISR 处理。ISR 可以使更高优先级的任务准备好运行，但 ISR 始终返回到被中断的任务。新的更高优先级任务只有在当前任务放弃 CPU 时才能获得 CPU 控制权。

非抢占式内核的一个优点是中断延迟通常较低（另请参见第 2.26 节，“中断延迟”）。在任务级别，非抢占式内核也可以使用非可重入函数（第 2.11 节，“可重入函数”）。非可重入函数可以由每个任务使用，而无需担心被另一个任务损坏。这是因为每个任务可以在放弃 CPU 之前运行到完成。但是，不应允许非可重入函数放弃对 CPU 的控制。

使用非抢占式内核时，任务级响应可以比前台/后台系统低得多，因为任务级响应现在由最长任务的时间决定。

非抢占式内核的另一个优点是减少了通过信号量保护共享数据的需求。每个任务都拥有 CPU，您不必担心任务会被抢占。此规则并非绝对，在某些情况下仍应使用信号量。共享 I/O 设备仍可能需要使用互斥信号量；例如，任务可能仍需要独占访问打印机。

非抢占式内核的执行剖面如图 2.4 所示，并描述如下。





### 图 2.4 非抢占式内核。

![](img/48effe1f78ef38c2e815fdb3029fd137_70_0.png)

- F2.4(1) 任务正在执行但被中断。
- F2.4(2) 如果中断已启用，CPU 将向量（跳转）到 ISR。
- F2.4(3) ISR 处理事件并使更高优先级的任务准备好运行。
- F2.4(4) ISR 完成后，执行从中断返回指令，CPU 返回到被中断的任务。
- F2.4(5) 任务代码在被中断指令之后的指令处恢复。
- F2.4(6) 当任务代码完成时，它调用内核提供的服务以将 CPU 释放给另一个任务。
- F2.4(7) 内核看到一个更高优先级的任务已准备好运行（它不一定知道它来自 ISR，也不关心），因此内核执行上下文切换，以便它可以运行（即执行）更高优先级的任务来处理 ISR 发出的事件。

非抢占式内核最重要的缺点是响应性。一个已准备好运行的更高优先级任务可能需要等待很长时间才能运行，因为当前任务必须在准备好时才放弃 CPU。与前台/后台系统中的后台执行一样，非抢占式内核中的任务级响应时间是不确定的；你永远无法真正知道最高优先级任务何时会获得 CPU 控制权。由你的应用程序决定何时放弃 CPU 控制权。

总结来说，非抢占式内核允许每个任务运行，直到它自愿放弃 CPU 控制权。中断会抢占任务。ISR 完成后，ISR 返回到被中断的任务。任务级响应比前台/后台系统好得多，但仍然是不确定的。很少有商业内核是非抢占式的。

## 2.10 抢占式内核

当系统响应性很重要时，会使用抢占式内核；因此，µC/OS-II 和大多数商业实时内核都是抢占式的。准备好运行的最高优先级任务始终会获得 CPU 控制权。当一个任务使更高优先级的任务准备好运行时，当前任务会被抢占（挂起），更高优先级的任务会立即获得 CPU 控制权。如果 ISR 使更高优先级的任务准备好，当 ISR 完成时，被中断的任务会被挂起，新的更高优先级任务会恢复执行。

抢占式内核的执行剖面如图 2.5 所示，并按如下描述。

### 图 2.5 抢占式内核。

![](img/48effe1f78ef38c2e815fdb3029fd137_71_0.png)

- F2.5(1) 任务正在执行但被中断。
- F2.5(2) 如果中断已启用，CPU 将向量（跳转）到 ISR。
- F2.5(3) ISR 处理事件并使更高优先级的任务准备好运行。ISR 完成后，会调用内核提供的服务（即调用内核提供的一个函数）。
- F2.5(4)
- F2.5(5) 此函数知道一个更重要的任务已准备好运行，因此，内核不返回到被中断的任务，而是执行上下文切换并执行更重要任务的代码。当更重要的任务完成后，会调用内核提供的另一个函数，使任务进入睡眠等待事件（即 ISR）发生。
- F2.5(6)
- F2.5(7) 然后内核看到一个较低优先级的任务需要执行，并执行另一次上下文切换以恢复被中断任务的执行。

使用抢占式内核时，最高优先级任务的执行是确定的；你可以确定它何时会获得 CPU 控制权。因此，使用抢占式内核可以将任务级响应时间最小化。

使用抢占式内核的应用程序代码不应使用非可重入函数，除非通过使用互斥信号量确保对这些函数的独占访问，因为低优先级任务和高优先级任务都可以使用同一个函数。如果高优先级任务抢占正在使用该函数的低优先级任务，可能会发生数据损坏。

总结来说，抢占式内核始终执行准备好运行的最高优先级任务。中断会抢占任务。ISR 完成后，内核会恢复执行准备好运行的最高优先级任务（不一定是被中断的任务）。任务级响应是最佳且确定的。µC/OS-II 是一个抢占式内核。

## 2.11 可重入函数

_可重入函数_可以被多个任务使用，而无需担心数据损坏。可重入函数可以在任何时候被中断，并在以后恢复，而不会丢失数据。可重入函数要么使用局部变量（即 CPU 寄存器或栈上的变量），要么在使用全局变量时保护数据。可重入函数的示例如清单 2.1 所示。

### 清单 2.1 可重入函数。

```c
void strcpy(char *dest, char *src)
{
    while (*dest++ = *src++) {
        ;
    }
    *dest = NUL;
}
```

因为 strcpy() 的参数副本被放置在任务的栈上，所以 strcpy() 可以被多个任务调用，而无需担心任务会互相损坏彼此的指针。

非可重入函数的示例如清单 2.2 所示。swap() 是一个简单函数，用于交换其两个参数的内容。为便于讨论，我假设你正在使用抢占式内核，中断已启用，并且 Temp 被声明为全局整数：

### 清单 2.2 非可重入函数。

```c
int Temp;

void swap(int *x, int *y)
{
    Temp = *x;
    *x  = *y;
    *y  = Temp;
}
```

### 图 2.6 非可重入函数。

![](img/48effe1f78ef38c2e815fdb3029fd137_73_0.png)

- F2.6(1) 当 swap() 被中断时，Temp 包含 1。
- F2.6(3) ISR 使更高优先级的任务准备好运行，因此在 ISR 完成时，内核（假设为 µC/OS-II）会被调用以切换到此任务。高优先级任务将 Temp 设置为 3 并正确交换其变量的内容（即，z 为 4，t 为 3）。
- F2.6(4) 高优先级任务最终通过调用内核服务将自身延迟一个时钟滴答（第 2.32 节，“时钟滴答”）来将控制权让给低优先级任务。
- F2.6(5) 因此，较低优先级的任务得以恢复。请注意，此时 Temp 仍然设置为 3！当低优先级任务恢复执行时，该任务将 y 设置为 3 而不是 1。

请注意，此示例很简单，因此如何使代码可重入是显而易见的。你可以使用以下任一技术使 swap() 可重入：

- 将 Temp 声明为 swap() 的局部变量。
- 在操作前禁用中断，之后启用中断。
- 使用信号量（第 2.18 节，“互斥”）。
- 其他情况不那么容易解决。由非可重入函数引起的错误可能在测试阶段不会在你的应用程序中出现；它很可能在产品交付后才发生！如果你是多任务处理的新手，使用非可重入函数时需要小心。

如果中断发生在 swap() 之前或之后，两个任务的 x 和 y 值都是正确的。

## 2.12 轮转调度

当两个或多个任务具有相同优先级时，内核允许一个任务运行预定的时间量，称为 _时间片_，然后选择另一个任务。此过程称为 _轮转调度或时间片轮转_。如果满足以下条件，内核将控制权交给下一个任务：

- 当前任务在其时间片内没有工作要做，或
- 当前任务在其时间片结束前完成，或
- 时间片结束。

µC/OS-II 目前不支持轮转调度。你的应用程序中每个任务必须具有唯一的优先级。

## 2.13 任务优先级

每个任务都会分配一个优先级。任务越重要，分配给它的优先级越高。在大多数内核中，你通常负责决定每个任务的优先级。

## 2.14 静态优先级

当每个任务的优先级在应用程序执行期间不变时，任务优先级为 _静态_。因此，每个任务在编译时都被赋予一个固定优先级。在优先级为静态的系统中，所有任务及其时序约束在编译时都是已知的。

## 2.15 动态优先级

如果任务的优先级可以在应用程序执行期间更改，则任务优先级为 _动态_；每个任务可以在运行时更改其优先级。这是实时内核中一个理想的功能，用于避免优先级反转。µC/OS-II 提供此功能。

## 2.16 优先级反转

_优先级反转_ 是实时系统中的一个问题，主要在使用实时内核时发生。图 2.7 说明了一个优先级反转场景。任务 1 的优先级高于任务 2，而任务 2 的优先级又高于任务 3。





### 图 2.7 优先级反转问题。

![](img/48effe1f78ef38c2e815fdb3029fd137_75_0.png)

- F2.7(1) 任务 1 和任务 2 都在等待某个事件发生，而任务 3 正在执行。
- F2.7(2) 某个时刻，任务 3 获取一个信号量（参见第 2.18.04 节，“信号量”），该任务在访问共享资源之前需要该信号量。
- F2.7(3) 任务 3 对获取的资源执行一些操作。
- F2.7(4) 任务 1 等待的事件发生，因此内核挂起任务 3 并开始执行任务 1，因为任务 1 具有更高的优先级。
- F2.7(5)
- F2.7(6) 任务 1 执行一段时间，直到它也想要访问该资源（即，它尝试获取任务 3 拥有的信号量）。因为任务 3 拥有该资源，任务 1 被放入等待内核释放信号量的任务列表中。
- F2.7(7)
- F2.7(8) 任务 3 恢复并继续执行，直到被任务 2 抢占，因为任务 2 等待的事件发生了。
- F2.7(9)
- F2.7(10) 任务 2 处理它等待的事件，处理完后，内核将 CPU 归还给任务 3。
- F2.7(11)
- F2.7(12) 任务 3 完成对资源的操作并释放信号量。此时，内核知道有更高优先级的任务正在等待信号量，并执行上下文切换以恢复任务 1。

- F2.7(13) 此时，任务 1 拥有信号量并可以访问共享资源。

由于任务 1 正在等待任务 3 拥有的资源，任务 1 的优先级实际上已降低到与任务 3 相同。当任务 2 抢占任务 3 时，情况进一步恶化，这进一步延迟了任务 1 的执行。

你可以通过提高任务 3 的优先级来纠正这种情况，仅在访问资源所需的时间内提高，并在任务完成后恢复原始优先级。任务 3 的优先级应提高到与竞争该资源的其他任务的最高优先级相同或更高。多任务内核应允许任务优先级动态更改，以帮助防止优先级反转。但是，更改任务优先级需要一些时间。如果任务 3 在被任务 1 和随后的任务 2 抢占之前就完成了对资源的访问，那会怎样？如果你在访问资源之前提高了任务 3 的优先级，并在完成后将其降低，你将浪费宝贵的 CPU 时间。要真正避免优先级反转，真正需要的是一个能自动更改任务优先级的内核，这称为优先级继承。µC/OS-II 提供此功能（参见第 8 章，“互斥信号量”）。

### 图 2.8 支持优先级继承的内核。

![](img/48effe1f78ef38c2e815fdb3029fd137_76_0.png)

- F2.8(1)
- F2.8(2) 与前一个示例一样，任务 3 正在运行，但这次，它获取一个互斥信号量（也称为互斥量）以访问共享资源。
- F2.8(3)
- F2.8(4) 任务 3 访问资源，然后被任务 1 抢占。
- F2.8(5)
- F2.8(6) 任务 1 执行并尝试获取互斥量。内核看到任务 3 拥有互斥量，并且知道任务 3 的优先级低于任务 1。在这种情况下，内核将任务 3 的优先级提高到与任务 1 相同的级别。
- F2.8(7) 内核将任务 1 放入互斥量等待列表，然后恢复任务 3 的执行，以便该任务可以继续使用资源。
- F2.8(8) 当任务 3 完成对资源的使用时，它释放互斥量。此时，内核将任务 3 的优先级降低到其原始值，并查看互斥量等待列表，看是否有任务正在等待互斥量。内核看到任务 1 正在等待，并将互斥量给它。
- F2.8(9) 任务 1 现在可以自由访问资源。
- F2.8(10)
- F2.8(11) 当任务 1 执行完毕后，中等优先级任务（即任务 2）获得 CPU。请注意，任务 2 在 F2.8(3) 和 F2.8(10) 之间的任何时间都可能准备好运行，而不会影响结果。某些程度的优先级反转无法避免，但比前一种场景少得多。

## 2.17 分配任务优先级

分配任务优先级并非易事，因为实时系统的性质复杂。在大多数系统中，并非所有任务都被视为关键任务。非关键任务显然应被赋予低优先级。大多数实时系统都结合了软性和硬性要求。在软实时系统中，任务会尽快执行，但不必在特定时间完成。在硬实时系统中，任务不仅必须正确执行，而且必须按时执行。

一种称为速率单调调度（RMS）的有趣技术已被建立，用于根据任务执行的频率来分配任务优先级。简单来说，执行频率最高的任务被赋予最高优先级（图 2.9）。

RMS 做出了一系列假设：

- 所有任务都是周期性的（它们在固定间隔发生）。
- 任务之间不进行同步、共享资源或交换数据。
- CPU 必须始终执行准备就绪的最高优先级任务。换句话说，必须使用抢占式调度。

给定一组分配了 RMS 优先级的 n 个任务，基本 RMS 定理指出，如果验证了方程 [2.1] 中的不等式，则所有任务的硬实时截止时间都始终满足。

```
[2.1]

\sum_{i} \frac{E_i}{T_i} \le n(2^{1/n} - 1)
```

其中 $E_i$ 对应于任务 $i$ 的最大执行时间，$T_i$ 对应于任务 $i$ 的执行周期。换句话说，$E_i / T_i$ 对应于执行任务 $i$ 所需的 CPU 时间比例。表 2.1（第 50 页）显示了基于任务数量的 $n(2^{1/n} - 1)$ 的值。无限数量任务的上限由 ln(2) 给出，即 0.693，这意味着要基于 RMS 满足所有硬实时截止时间，所有时间关键任务的 CPU 使用率应小于 70%！请注意，系统中仍然可以有非时间关键任务，从而使用 100% 的 CPU 时间。使用 100% 的 CPU 时间不是一个理想的目标，因为它不允许代码更改和添加功能。作为经验法则，你应始终设计系统以使用少于 60% 到 70% 的 CPU。

RMS 表示执行频率最高的任务具有最高优先级。在某些情况下，执行频率最高的任务可能不是最重要的任务。你的应用程序决定了你需要如何分配优先级。但是，RMS 是一个有趣的起点。

### 图 2.9 根据任务执行速率分配任务优先级。

![](img/48effe1f78ef38c2e815fdb3029fd137_78_0.png)

## 2.18 互斥

任务之间相互通信的最简单方式是通过共享数据结构。当所有任务都存在于单个地址空间并可以引用元素（例如全局变量、指针、缓冲区、链表和环形缓冲区）时，此过程尤其容易。虽然共享数据简化了信息交换，但你必须确保每个任务对数据具有独占访问权，以避免竞争和数据损坏。获取共享资源独占访问权的最常见方法是

- 禁用中断，
- 执行测试并设置操作，
- 禁用调度，以及
- 使用信号量。

| 任务数量 | n(2^(1/n) - 1) |
|---|---|
| 1 | 1.000 |
| 2 | 0.828 |
| 3 | 0.779 |
| 4 | 0.756 |
| 5 | 0.743 |
| . | . |
| . | . |
| . | . |
| ∞ | 0.693 |

### 2.18.01 禁用和启用中断

获取共享资源独占访问权的最简单和最快的方法是禁用和启用中断，如清单 2.3 中的伪代码所示。

### 清单 2.3 禁用和启用中断。

```
Disable interrupts;
Access the resource (read/write from/to variables);
Reenable interrupts;
```

μC/OS-II 使用此技术（大多数，如果不是所有内核都如此）来访问内部变量和数据结构。事实上，μC/OS-II 提供两个宏，允许你从 C 代码中禁用然后启用中断：分别是 OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL() [参见第 3.00 节，“关键区，OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL()”]。你始终需要成对使用这些宏，如清单 2.4 所示。

### 清单 2.4 使用 μC/OS-II 宏禁用和启用中断。

```
void Function (void)
{
    OS_ENTER_CRITICAL();
    .
    .    /* You can access shared data in here */
    .
    OS_EXIT_CRITICAL();
}
```





但是，你必须小心，不要禁用中断太长时间。这样做会影响系统对中断的响应，这被称为*中断延迟*。当你更改或复制少量变量时，应该考虑这种方法。此外，这是任务与ISR共享变量或数据结构的唯一方法。在所有情况下，你都应尽可能缩短中断禁用的时间。

如果你使用内核，基本上可以禁用中断的时间与内核一样长，而不会影响中断延迟。显然，你需要知道内核会禁用中断多长时间。任何优秀的内核供应商都应该向你提供此信息。毕竟，如果他们销售实时内核，时间就很重要！

## 2.18.02 测试并设置操作

如果你不使用内核，两个函数可以约定，要访问资源，必须检查一个全局变量，如果变量为0，则该函数可以访问资源。但是，为了防止另一个函数访问资源，先获取资源的函数会将变量设置为1，这称为*测试并设置*（或TAS）操作。TAS操作必须由处理器以不可分割的方式执行，或者在对变量执行TAS时必须禁用中断，如清单2.5所示。

### 清单2.5 使用测试并设置访问资源。

```
Disable interrupts;
if ('Access Variable' is 0) {
    Set variable to 1;
    Reenable interrupts;
    Access the resource;
    Disable interrupts;
    Set the 'Access Variable' back to 0;
    Reenable interrupts;
} else {
    Reenable interrupts;
    /* You don't have access to the resource, try back later; */
}
```

某些处理器实际上在硬件中实现了TAS操作（例如，68000系列处理器具有TAS指令）。

## 2.18.03 禁用和启用调度器

如果你的任务不与ISR共享变量或数据结构，可以禁用和启用调度（参见第3.07节，“锁定和解锁调度器”），如清单2.6所示（以μC/OS-II为例）。在这种情况下，两个或多个任务可以共享数据而不会发生竞争。你应该注意，在调度器锁定期间，中断是启用的，如果在临界区发生中断，ISR会立即执行。在ISR结束时，内核始终返回到被中断的任务，即使ISR已使更高优先级的任务准备好运行。因为ISR返回到被中断的任务，内核的行为与非抢占式内核非常相似（至少在调度器锁定期间是这样）。当调用OSSchedUnlock()时会调用调度器，以查看任务或ISR是否已使更高优先级的任务准备好运行。如果更高优先级的任务准备好运行，则会发生上下文切换。虽然此方法效果不错，但你应该避免禁用调度器，因为这违背了拥有内核的初衷。应该改为选择下一种方法。

### 清单2.6 通过禁用和启用调度访问共享数据。

```
void Function (void)
{
    OSSchedLock();
    .
    .    /* You can access shared data in here (interrupts are recognized) */
    .
    OSSchedUnlock();
}
```

## 2.18.04 信号量

信号量由Edsger Dijkstra在20世纪60年代中期发明。它是大多数多任务内核提供的一种协议机制。信号量用于

- 控制对共享资源的访问（互斥），
- 信号事件的发生，以及
- 允许两个任务同步其活动。

信号量是你的代码为了继续执行而获取的一种“钥匙”。如果信号量已被使用，请求任务将被挂起，直到信号量由其当前所有者释放。换句话说，请求任务说：“把钥匙给我。如果别人正在使用它，我愿意等待！”存在两种类型的信号量：二进制信号量和计数信号量。顾名思义，二进制信号量只能取两个值：0或1。计数信号量允许0到255、65,535或4,294,967,295之间的值，具体取决于信号量机制是使用8位、16位还是32位实现。实际大小取决于所使用的内核。除了信号量的值之外，内核还需要跟踪等待信号量可用性的任务。

通常，只能对信号量执行三种操作：INITIALIZE（也称为CREATE）、WAIT（也称为PEND）和SIGNAL（也称为POST）。初始化信号量时必须提供其初始值。任务等待列表始终最初为空。

需要信号量的任务执行WAIT操作。如果信号量可用（信号量值大于0），则信号量值减1，任务继续执行。如果信号量值为0，则在信号量上执行WAIT的任务将被放入等待列表。大多数内核允许你指定超时；如果在一定时间内信号量不可用，请求任务将被设置为可运行状态，并向调用者返回一个错误码（指示已发生超时）。

任务通过执行SIGNAL操作来释放信号量。如果没有任务等待信号量，则信号量值仅加1。但是，如果有任务等待信号量，则其中一个任务将被设置为可运行状态，且信号量值不加1；“钥匙”将给予等待它的任务之一。取决于内核，接收信号量的任务要么是

- 等待信号量的最高优先级任务，或
- 第一个请求信号量的任务（先进先出，或FIFO）。

某些内核有一个选项，允许你在初始化信号量时选择任一方法。μC/OS-II仅支持第一种方法。如果就绪任务的优先级高于当前任务（释放信号量的任务），则会发生上下文切换（在抢占式内核中），高优先级任务恢复执行；当前任务被挂起，直到它再次成为最高优先级的可运行任务。

清单2.7展示了如何使用信号量共享数据（在μC/OS-II中）。任何需要访问相同共享数据的任务都会调用OSSemPend()，当任务处理完数据后，会调用OSSemPost()。这两个函数将在后面描述。你应该注意，信号量是一个在使用前需要初始化的对象；对于互斥，信号量被初始化为值1。使用信号量访问共享数据不会影响中断延迟。如果ISR或当前任务在访问共享数据时使更高优先级的任务准备好运行，则更高优先级的任务会立即执行。

### 清单2.7 通过获取信号量访问共享数据。

```
OS_EVENT *SharedDataSem;

void Function (void)
{
    INT8U err;

    OSSemPend(SharedDataSem, 0, &err);

    .
    .   /* You can access shared data in here (interrupts are recognized) */
    .

    OSSemPost(SharedDataSem);
}
```

当任务共享I/O设备时，信号量特别有用。想象一下，如果允许两个任务同时向打印机发送字符，会发生什么。打印机将包含来自每个任务的交错数据。例如，任务1打印“I am Task 1！”和任务2打印“I am Task 2！”的输出可能会变成：

I Iaamm TTasksk 1! 2!

在这种情况下，使用信号量并将其初始化为1（即二进制信号量）。规则很简单：要访问打印机，每个任务首先必须获取资源的信号量。图2.10显示任务竞争信号量以独占访问打印机。请注意，信号量由一个钥匙符号表示，表明每个任务必须获取此钥匙才能使用打印机。




### 图 2.10 使用信号量获取访问打印机的许可。

![](img/48effe1f78ef38c2e815fdb3029fd137_83_0.png)

上述示例暗示，每个任务都必须了解信号量的存在，才能访问资源。在某些情况下，封装信号量更好。因此，每个任务在访问资源时都不会知道它实际上正在获取一个信号量。例如，RS-232C 端口被多个任务用于向连接在另一端的设备发送命令和接收响应（图 2.11）。

函数 CommSendCmd() 接受三个参数：包含命令的 ASCII 字符串、指向设备响应字符串的指针，以及最后一个超时值，以防设备在一定时间内未响应。该函数的伪代码如清单 2.8 所示。

### 清单 2.8 封装信号量。

```c
INT8U CommSendCmd(char *cmd, char *response, INT16U timeout)
{
    Acquire port's semaphore;
    Send command to device;
    Wait for response (with timeout);
    if (timed out) {
        Release semaphore;
        return (error code);
    } else {
        Release semaphore;
        return (no error);
    }
}
```

每个需要向设备发送命令的任务都必须调用此函数。假设信号量由通信驱动程序初始化例程初始化为 1（即可用）。第一个调用 CommSendCmd() 的任务获取信号量，继续发送命令，并等待响应。如果另一个任务在端口繁忙时尝试发送命令，则该第二个任务将被挂起，直到释放信号量。第二个任务看起来只是调用了一个普通函数，该函数在执行完其职责之前不会返回。当第一个任务释放信号量时，第二个任务获取信号量，并被允许使用 RS-232C 端口。

### 图 2.11 对任务隐藏信号量。

![](img/48effe1f78ef38c2e815fdb3029fd137_84_0.png)

当资源可以同时被多个任务使用时，使用计数信号量。例如，计数信号量用于缓冲池管理，如图 2.12 所示。假设缓冲池最初包含 10 个缓冲区。任务通过调用 BufReq() 从缓冲区管理器获取缓冲区。当不再需要缓冲区时，任务通过调用 BufRel() 将缓冲区返回给缓冲区管理器。这些函数的伪代码如清单 2.9 所示。

### 清单 2.9 使用信号量的缓冲区管理。

```c
BUF *BufReq(void)
{
    BUF *ptr;

    Acquire a semaphore;
    Disable interrupts;
    ptr = BufFreeList;
    BufFreeList = ptr->BufNext;
    Enable interrupts;
    return (ptr);
}
```

### 清单 2.9 使用信号量的缓冲区管理。（续）

```c
void BufRel(BUF *ptr)
{
   Disable interrupts;
   ptr->BufNext = BufFreeList;
   BufFreeList = ptr;
   Enable interrupts;
   Release semaphore;
}
```

### 图 2.12 使用计数信号量。

![](img/48effe1f78ef38c2e815fdb3029fd137_85_0.png)

缓冲区管理器满足前 10 个缓冲区请求，因为存在 10 个键。当所有信号量都被使用时，请求缓冲区的任务将被挂起，直到信号量可用。为获得对链表的独占访问权限，禁用中断（此操作非常快速）。当任务使用完其获取的缓冲区后，任务调用 BufRel() 将缓冲区返回给缓冲区管理器；在释放信号量之前，缓冲区被插入到链表中。通过在 BufReq() 和 BufRel() 中封装缓冲区管理器的接口，调用者无需关心实际实现细节。

信号量常被过度使用。在大多数情况下，使用信号量来访问简单的共享变量是大材小用。获取和释放信号量所涉及的开销可能会消耗宝贵时间。你可以通过禁用和启用中断来同样高效地完成工作（参见第 2.18.01 节，“禁用和启用中断”）。假设两个任务共享一个 32 位整数变量。第一个任务递增该变量，而另一个任务清除它。如果你考虑处理器执行任一操作所需的时间，你应该意识到不需要信号量来获得对变量的独占访问权限。每个任务只需在对变量执行操作之前禁用中断，并在操作完成后启用中断即可。但是，如果变量是浮点变量，且微处理器在硬件中不支持浮点运算，则应使用信号量。在这种情况下，如果禁用了中断，处理浮点变量所涉及的处理时间可能会影响中断延迟。

## 2.19 死锁（或致命拥抱）

死锁（也称为致命拥抱）是一种情况，其中两个任务各自在不知情的情况下等待对方持有的资源。假设任务 T1 独占资源 R1，任务 T2 独占资源 R2。如果 T1 需要独占访问 R2，而 T2 需要独占访问 R1，则两个任务都无法继续。它们发生了死锁。避免死锁的最简单方法是让任务

- 在继续之前获取所有资源，
- 按相同顺序获取资源，并且
- 按相反顺序释放资源。

大多数内核允许你在获取信号量时指定超时。此功能允许打破死锁。如果在一定时间内信号量不可用，请求资源的任务将恢复执行。必须向任务返回某种形式的错误代码，以通知其发生了超时。返回错误代码可防止任务认为它已获得资源。死锁通常发生在大型多任务系统中，而不发生在嵌入式系统中（至少最好不要！）。

## 2.20 同步

任务可以通过使用信号量与 ISR（或在不交换数据时与另一个任务）同步，如图 2.13 所示。请注意，在此情况下，信号量被绘制为旗帜，以指示它用于信号事件的发生（而不是用于确保互斥，在这种情况下它会被绘制为钥匙）。当用作同步机制时，信号量初始化为 0。使用信号量进行此类同步称为单边会合。例如，任务可以启动 I/O 操作，然后等待信号量。当 I/O 操作完成时，ISR（或另一个任务）发出信号量信号，任务恢复执行。

### 图 2.13 同步任务和 ISR。

![](img/48effe1f78ef38c2e815fdb3029fd137_86_0.png)

如果内核支持计数信号量，则信号量会累积尚未处理的事件。请注意，可能有多个任务在等待事件发生。在这种情况下，内核将事件发生信号发送给

- 等待事件发生的最高优先级任务，或
- 第一个等待事件的任务。

根据应用程序，多个 ISR 或任务可以发出事件发生的信号。

两个任务可以通过使用两个信号量来同步其活动，如图 2.14 所示，这称为 *双边会合*。双边会合与单边会合类似，区别在于两个任务在继续之前必须相互同步。双边会合不能在任务和 ISR 之间执行，因为 ISR 不能等待信号量。例如，两个任务正在执行，如清单 2.10 所示。

### 图 2.14 同步其活动的任务。

![](img/48effe1f78ef38c2e815fdb3029fd137_87_0.png)

### 清单 2.10 双边会合。

```c
Task1()
{
    for (;;) {
        Perform operation;
        Signal task #2;               (1)
        Wait for signal from task #2; (2)
        Continue operation;
    }
}

Task2()
{
    for (;;) {
        Perform operation;
        Signal task #1;               (3)
        Wait for signal from task #1; (4)
        Continue operation;
    }
}
```





- L2.10(2) 当第一个任务达到某个点时，它会向第二个任务发送信号，然后等待返回信号。

- L2.10(4) 同样，当第二个任务达到某个点时，它会向第一个任务发送信号并等待返回信号。此时，两个任务相互同步。

## 2.21 事件标志

当任务需要与多个事件的发生进行同步时，使用事件标志。当任意事件发生时，任务可以同步，这称为析取同步（逻辑 OR）。当所有事件都发生时，任务也可以同步，这称为合取同步（逻辑 AND）。图 2.15 显示了析取同步和合取同步。

## 图 2.15 析取同步和合取同步。

![](img/48effe1f78ef38c2e815fdb3029fd137_88_0.png)

常用事件可以用于向多个任务发送信号，如图 2.16 所示。事件通常被分组。取决于内核，一个组包含 8、16 或 32 个事件，每个事件由一位表示。（大多是 32 位）。任务和 ISR 可以设置或清除组中的任何事件。当任务所需的所有事件都满足时，任务将恢复。确定哪个任务将恢复的评估是在发生新的一组事件时执行的（即，在 SET 操作期间）。

像 μC/OS-II 这样支持事件标志的内核提供设置（SET）事件标志、清除（CLEAR）事件标志和等待（WAIT）事件标志（合取或析取）的服务。

## 2.22 任务间通信

有时，任务或 ISR 需要向另一个任务传递信息。这种信息传递称为任务间通信。任务之间可以通过两种方式传递信息：通过全局数据或发送消息。

使用全局变量时，每个任务或 ISR 必须确保对变量具有独占访问权限。如果涉及 ISR，确保对公共变量独占访问的唯一方法是禁用中断。如果两个任务共享数据，每个任务都可以通过禁用和启用中断或使用信号量（如我们所见）来获得对变量的独占访问权限。请注意，任务只能通过使用全局变量向 ISR 传递信息。除非 ISR 使用信号量向任务发送信号，或者任务定期轮询变量的内容，否则任务不会知道全局变量何时被 ISR 更改。为纠正这种情况，您应该考虑使用消息邮箱或消息队列。

## 图 2.16 事件标志。

![](img/48effe1f78ef38c2e815fdb3029fd137_89_0.png)

## 2.23 消息邮箱

可以通过内核服务向任务发送消息。消息邮箱（也称为消息交换）通常是一个指针大小的变量。通过内核提供的服务，任务或 ISR 可以将消息（指针）存入此邮箱。同样，一个或多个任务可以通过内核提供的服务接收消息。发送方和接收任务必须同意指针实际指向什么。

每个邮箱都关联一个等待列表，以防多个任务想要通过邮箱接收消息。想要从空邮箱获取消息的任务将被挂起并放入等待列表，直到收到消息。通常，内核允许等待消息的任务指定超时。如果在超时过期前未收到消息，则请求任务将变为就绪状态，并向其返回一个错误代码（指示已发生超时）。当消息存入邮箱时，要么将消息给予等待该消息的最高优先级任务（基于优先级），要么将消息给予第一个请求消息的任务（先进先出，或 FIFO）。μC/OS-II 仅支持第一种机制——将消息给予等待的最高优先级任务。图 2.17 显示任务将消息存入邮箱。请注意，邮箱由 I 形光标表示，超时由沙漏表示。沙漏旁边的数字表示任务等待消息到达的时钟滴答数（第 2.32 节，“时钟滴答”）。

## 图 2.17 消息邮箱。

![](img/48effe1f78ef38c2e815fdb3029fd137_90_0.png)

内核通常提供以下邮箱服务。

- 初始化邮箱的内容。邮箱最初可能包含消息，也可能不包含。
- 将消息存入邮箱（POST）。
- 等待消息存入邮箱（PEND）。
- 从邮箱获取消息（如果存在），但如果邮箱为空，则不挂起调用者（ACCEPT）。如果邮箱包含消息，则从邮箱中提取消息。

消息邮箱还可以模拟二元信号量。邮箱中的消息表示资源可用，而空邮箱表示资源已被另一个任务占用。

## 2.24 消息队列

消息队列用于向任务发送一个或多个消息。消息队列基本上是一个邮箱数组。通过内核提供的服务，任务或 ISR 可以将消息（指针）存入消息队列。同样，一个或多个任务可以通过内核提供的服务接收消息。发送方和接收任务必须同意指针实际指向什么。通常，队列中第一个插入的消息是第一个提取的消息（FIFO）。此外，为了以 FIFO 方式提取消息，μC/OS-II 允许任务以后进先出（LIFO）方式获取消息。

与邮箱类似，每个消息队列都关联一个等待列表，以防多个任务要通过队列接收消息。想要从空队列获取消息的任务将被挂起并放入等待列表，直到收到消息。通常，内核允许等待消息的任务指定超时。如果在超时过期前未收到消息，则请求任务将变为就绪状态，并向其返回一个错误代码（指示已发生超时）。当消息存入队列时，要么将消息给予最高优先级任务，要么将消息给予第一个等待消息的任务。μC/OS-II 仅支持第一种机制——将消息给予等待的最高优先级任务。图 2.18 显示 ISR 将消息存入队列。请注意，队列在图形上由双 I 形光标表示。“10”表示队列中可以累积的消息数量。沙漏旁边的“0”表示任务将永远等待消息到达。

## 图 2.18 消息队列。

![](img/48effe1f78ef38c2e815fdb3029fd137_91_0.png)

内核通常提供以下消息队列服务：

- 初始化队列。初始化后，队列始终被假定为空。
- 将消息存入队列（POST）。
- 等待消息存入队列（PEND）。
- 从队列获取消息（如果存在），但如果队列为空，则不挂起调用者（ACCEPT）。如果队列包含消息，则从队列中提取消息。

## 2.25 中断

_中断_ 是一种硬件机制，用于通知 CPU 已发生异步事件。当中断被识别时，CPU 会保存其上下文（即寄存器）的部分（或全部），并跳转到一个称为 _中断服务例程_（ISR）的特殊子程序。ISR 处理该事件，在 ISR 完成后，程序将返回到

- 用于前台/后台系统的后台，
- 用于非抢占式内核的被中断任务，或
- 用于抢占式内核的最高优先级就绪任务。

中断允许微处理器在事件发生时处理事件，从而防止微处理器不断 _轮询_（查看）事件以查看是否已发生。微处理器允许通过两条特殊指令忽略和识别中断：分别是 _禁用中断_ 和 _启用中断_。在实时环境中，应尽可能少地禁用中断。禁用中断会影响中断延迟（参见第 2.26 节，“中断延迟”），并可能导致中断丢失。处理器通常允许中断 _嵌套_，这意味着在服务中断时，处理器会识别并服务其他（更重要的是）中断，如图 2.19 所示。

## 2.26 中断延迟

实时内核最重要的规格可能是中断被禁用的时间长度。所有实时系统都会禁用中断来操作代码的关键部分，并在关键部分执行完毕后重新启用中断。中断禁用的时间越长，_中断延迟_ 就越高。中断延迟由公式 [2.2] 给出。

```
[2.2] Maximum amount of time interrupts are disabled
+ Time to start executing the first instruction in the ISR
```





### 图 2.19 中断嵌套。

![](img/48effe1f78ef38c2e815fdb3029fd137_92_0.png)

## 2.27 中断响应

中断响应定义为从接收到中断到开始执行处理该中断的用户代码之间的时间。中断响应时间包括处理中断所涉及的所有开销。通常，在执行用户代码之前，处理器的上下文（CPU 寄存器）会被保存到堆栈中。

对于前台/后台系统，用户 ISR 代码在保存处理器上下文后立即执行。响应时间由公式 [2.3] 给出。

```
[2.3]
Interrupt latency + Time to save the CPU's context
```

对于非抢占式内核，用户 ISR 代码在保存处理器上下文后立即执行。非抢占式内核对中断的响应时间由公式 [2.4] 给出。

```
[2.4]
Interrupt latency + Time to save the CPU's context
```

对于抢占式内核，需要调用内核提供的一个特殊函数来通知内核 ISR 正在启动。此函数允许内核跟踪中断嵌套。需要此函数的原因在 2.28 节“中断恢复”中有说明。对于 µC/OS-II，此函数称为 OSIntEnter()。抢占式内核对中断的响应时间由公式 [2.5] 给出。

```
[2.5]
Interrupt latency
+ Time to save the CPU's context
+ Execution time of the kernel ISR entry function
```

系统的最坏情况中断响应时间是其唯一的响应时间。您的系统可能有 99% 的时间在 50µs 内响应中断，但如果有 1% 的时间需要 250µs 响应中断，则必须假设中断响应时间为 250µs。

## 2.28 中断恢复

中断恢复定义为处理器返回到被中断的代码或（在抢占式内核中）返回到更高优先级任务所需的时间。在前台/后台系统中，中断恢复仅涉及恢复处理器上下文并返回到被中断的任务。中断恢复由公式 [2.6] 给出。

```
[2.6]
Time to restore the CPU's context
+ Time to execute the return from interrupt instruction
```

与前台/后台系统类似，非抢占式内核的中断恢复（公式 [2.7]）仅涉及恢复处理器上下文并返回到被中断的任务。

```
[2.7]
Time to restore the CPU's context
+ Time to execute the return from interrupt instruction
```

对于抢占式内核，中断恢复更为复杂。通常，在 ISR 结束时会调用内核提供的一个函数。对于 µC/OS-II，此函数称为 OSIntExit()，它允许内核确定所有中断是否都已嵌套。如果已嵌套（即，从中断返回将返回到任务级代码），内核会确定作为 ISR 的结果是否有更高优先级任务已准备好运行。如果作为 ISR 的结果有更高优先级任务准备好运行，则恢复该任务。请注意，在这种情况下，被中断的任务只有在再次成为可运行的最高优先级任务时才会恢复。对于抢占式内核，中断恢复由公式 [2.8] 给出。

```
[2.8]
Time to determine if a higher priority task is ready
+ Time to restore the CPU's context of the highest priority task
+ Time to execute the return from interrupt instruction
```

## 2.29 中断延迟、响应和恢复

图 2.20 至 2.22 分别显示了前台/后台系统、非抢占式内核和抢占式内核的中断延迟、响应和恢复。

应当注意，对于抢占式内核，退出函数决定是返回到被中断的任务 [图 2.22(A)]，还是返回到 ISR 已使其准备好运行的更高优先级任务 [图 2.22(B)]。在后一种情况下，执行时间稍长，因为内核需要执行上下文切换。我假设使用 µC/OS-II，将执行时间差异按一定比例绘制出来。

### 图 2.20 中断延迟、响应和恢复（前台/后台）。

![](img/48effe1f78ef38c2e815fdb3029fd137_94_0.png)

### 图 2.21 中断延迟、响应和恢复（非抢占式内核）。

![](img/48effe1f78ef38c2e815fdb3029fd137_94_1.png)

### 图 2.22 中断延迟、响应和恢复（抢占式内核）。

![](img/48effe1f78ef38c2e815fdb3029fd137_95_0.png)

## 2.30 ISR 处理时间

虽然 ISR 应该尽可能短，但 ISR 的执行时间没有绝对限制。不能说 ISR 必须始终小于 100µs、500µs 或 1ms。如果 ISR 代码是任何给定时间需要运行的最重要代码，那么它可以尽可能长。然而，在大多数情况下，ISR 应该识别中断，从中断设备获取数据或状态，并向任务发送信号以执行实际处理。您还应考虑向任务发送信号所涉及的开销是否多于中断处理本身。从 ISR 向任务发送信号（即，通过信号量、邮箱或队列）需要一些处理时间。如果处理中断所需的时间少于向任务发送信号所需的时间，则应考虑在 ISR 本身中处理中断，并可能启用中断以允许识别和服务更高优先级的中断。

## 2.31 不可屏蔽中断

有时，中断必须尽快得到服务，无法承受内核带来的延迟。在这种情况下，您可能可以使用大多数微处理器提供的不可屏蔽中断（NMI）。由于 NMI 不能被禁用，中断延迟、响应和恢复都已最小化。NMI 通常保留用于紧急措施，例如在断电期间保存重要信息。但是，如果您的应用程序没有此要求，则可以使用 NMI 来服务最时间关键的 ISR。以下公式分别显示了如何确定 NMI 的中断延迟 [2.9]、响应 [2.10] 和恢复 [2.11]。

```
[2.9] Interrupt Latency = Time to execute longest instruction
+ Time to start executing the NMI ISR
```

```
[2.10] Interrupt Response = Interrupt latency
+ Time to save the CPU's context
```

```
[2.11] Interrupt Recovery = Time to restore the CPU's context
+ Time to execute the return from interrupt instruction
```

我在一个应用程序中使用了 NMI 来响应每 150µs 可能发生一次的中断。ISR 的处理时间在 80 到 125µs 之间，我使用的内核中断响应时间约为 45µs。如您所见，如果我使用了可屏蔽中断，ISR 可能会延迟 20µs（125µs + 45µs > 150µs）。

在服务 NMI 时，您不能使用内核服务来向任务发送信号，因为 NMI 不能被禁用以访问代码的关键部分。但是，您仍然可以向 NMI 传递参数并从 NMI 接收参数。传递的参数必须是全局变量，并且这些变量的大小必须以不可分割的方式读取或写入；也就是说，不能作为单独的字节读取或写入指令。

可以通过添加外部电路来禁用 NMI，如图 2.23 所示。假设中断和 NMI 都是正向信号，一个简单的 AND 门插入在中断源和处理器的 NMI 输入之间。通过向输出端口写入 0 来禁用中断。您不希望为了使用内核服务而禁用中断，但可以使用此功能在 ISR 和任务之间传递参数（即，较大的变量）。

### 图 2.23 禁用不可屏蔽中断。

![](img/48effe1f78ef38c2e815fdb3029fd137_96_0.png)

现在，假设 NMI 服务例程每执行 40 次就需要向任务发送一次信号。如果 NMI 每 150µs 发生一次，则每 6ms（40 × 150µs）需要一个信号。从 NMI ISR 中，您不能使用内核来向任务发送信号，但可以使用图 2.24 所示的方案。在这种情况下，NMI 服务例程通过输出端口产生一个硬件中断（即，将输出拉高）。由于 NMI 服务例程通常具有最高优先级，并且在服务 NMI ISR 期间通常不允许中断嵌套，因此中断直到 NMI 服务例程结束时才被识别。在 NMI 服务例程完成时，处理器被中断以服务此硬件中断。此 ISR 清除中断源（即，将端口输出拉低）并向信号量发送信号以唤醒任务。只要任务在 6ms 内很好地服务信号量，您的截止期限就能满足。





图 2.24 从不可屏蔽中断向任务发出信号。

![](img/48effe1f78ef38c2e815fdb3029fd137_97_0.png)

## 2.32 时钟滴答

时钟滴答是一种周期性发生的特殊中断。此中断可视为系统的心跳。中断之间的时间因应用而异，通常在 10 到 200ms 之间。时钟滴答中断允许内核按整数个时钟滴答延迟任务，并在任务等待事件发生时提供超时。滴答速率越快，对系统施加的开销越高。

所有内核都允许任务延迟一定数量的时钟滴答。延迟任务的分辨率为一个时钟滴答；然而，这并不意味着其精度为一个时钟滴答。

图 2.25 至 2.27 是时序图，显示任务自身延迟一个时钟滴答。阴影区域表示每个操作的执行时间。请注意，每个操作的时间各不相同，以反映典型的处理过程，其中将包括循环和条件语句（即，if/else、switch 和 ? :）。滴答 ISR 的处理时间已被夸大，以表明它也受不同执行时间的影响。

情况 1（图 2.25）显示了一种情况：较高优先级的任务和中断服务程序在需要延迟一个滴答的任务之前执行。如您所见，该任务试图延迟 20ms，但由于其优先级，实际以不同间隔执行。不同的执行时间导致任务执行出现抖动。

图 2.25 延迟任务一个滴答（情况 1）。

![](img/48effe1f78ef38c2e815fdb3029fd137_97_1.png)

情况 2（图 2.26）显示了一种情况：所有较高优先级任务和中断服务程序的执行时间都略少于一个滴答。如果任务在时钟滴答发生前不久延迟自身，该任务将几乎立即再次执行！因此，如果您需要将任务延迟至少一个时钟滴答，则必须指定多一个滴答。换句话说，如果您需要将任务延迟至少五个滴答，则必须指定六个滴答！

图 2.26 延迟任务一个滴答（情况 2）。

![](img/48effe1f78ef38c2e815fdb3029fd137_98_0.png)

情况 3（图 2.27）显示了一种情况：所有较高优先级任务和中断服务程序的执行时间延长超过一个时钟滴答。在这种情况下，试图延迟一个滴答的任务实际上会在两个滴答后执行并错过其截止期限。错过截止期限在某些应用中可能是可以接受的，但在大多数情况下则不是。

图 2.27 延迟任务一个滴答（情况 3）。

![](img/48effe1f78ef38c2e815fdb3029fd137_98_1.png)

这些情况存在于所有实时内核中。它们与 CPU 处理负载以及可能的系统设计不当有关。以下是解决这些问题的一些可能方案：

- 提高微处理器的时钟频率。
- 增加滴答中断之间的时间。
- 重新安排任务优先级。
- 避免使用浮点数学（如果必须使用，请使用单精度）。
- 获取执行更好代码优化的编译器。
- 用汇编语言编写时间关键代码。
- 如果可能，升级到同系列中更快的微处理器——即，8086 到 80186，68000 到 68020 等。

无论您做什么，抖动都将始终发生。

## 2.33 内存需求

如果您正在设计前台/后台系统，所需内存量完全取决于您的应用程序代码。使用多任务内核时，情况则大不相同。首先，内核需要额外的代码空间（ROM）。内核的大小取决于许多因素。根据内核提供的功能，代码空间可能在 1 到 100K 字节之间。一个仅提供调度、上下文切换、信号量管理、延迟和超时的 8 位 CPU 最小内核，大约需要 1 到 3K 字节的代码空间。总代码空间由公式 [2.12] 给出。

[2.12] 应用程序代码大小 + 内核代码大小

由于每个任务独立于其他任务运行，因此必须为其提供自己的堆栈区域（RAM）。作为设计者，您必须尽可能准确地确定每个任务的堆栈需求（这有时是一项艰巨的任务）。堆栈大小不仅必须考虑任务需求（局部变量、函数调用等），还必须考虑最大中断嵌套（保存的寄存器、中断服务程序中的局部存储等）。根据目标处理器和所使用的内核，可以使用单独的堆栈来处理所有中断级代码，这是一个可取的功能，因为每个任务的堆栈需求可以大幅减少。另一个可取的功能是能够单独指定每个任务的堆栈大小（µC/OS-II 允许此行为）。相反，某些内核要求所有任务堆栈大小相同。所有内核都需要额外的 RAM 来维护内部变量、数据结构、队列等。如果内核不支持单独的中断堆栈，所需的总 RAM 由公式 [2.13] 给出。

[2.13] 应用程序代码需求
+ 内核本身所需的数据空间（即 RAM）
+ SUM(任务堆栈 + MAX(中断嵌套))

如果内核支持用于中断的单独堆栈，所需的总 RAM 由公式 [2.14] 给出。

[2.14] 应用程序代码需求
+ 内核所需的数据空间（即 RAM）
+ SUM(任务堆栈)
+ MAX(中断嵌套)

除非您拥有大量 RAM 可用，否则您需要小心如何使用堆栈空间。为了减少应用程序所需的 RAM 量，您必须小心如何使用每个任务的堆栈用于

- 函数和中断服务程序中局部声明的大型数组和结构体，
- 函数（即子程序）嵌套，
- 中断嵌套，
- 库函数堆栈用量，以及
- 带有多个参数的函数调用。

总之，多任务系统所需的代码空间（ROM）和数据空间（RAM）比前台/后台系统更多。额外的 ROM 量仅取决于内核的大小，而 RAM 量主要取决于系统中的任务数量。

## 2.34 实时内核的优缺点

实时内核（也称为 _实时操作系统_（RTOS））允许轻松设计和扩展实时应用程序；可以添加功能而无需对软件进行重大更改。事实上，如果您向系统中添加低优先级任务，系统对高优先级任务的响应几乎不受影响！使用 RTOS 通过将应用程序代码拆分为独立任务来简化设计过程。使用抢占式 RTOS，所有时间关键事件都会尽可能快速且高效地处理。RTOS 通过提供有价值的服务（如信号量、邮箱、队列、时间延迟和超时）来帮助您更好地利用资源。

如果您的应用程序可以承担额外的要求（内核的额外成本、更多的 ROM/RAM 以及 2% 到 4% 的额外 CPU 开销），则应考虑使用实时内核。

迄今为止我未提及的一个因素是使用实时内核相关的成本。在某些应用中，成本是一切，这将使您甚至无法考虑使用 RTOS。

目前存在约 150 多家 RTOS 厂商。产品适用于 8 位、16 位、32 位甚至 64 位微处理器。其中一些软件包是完整的操作系统，不仅包括实时内核，还包括输入/输出管理器、窗口系统（显示）、文件系统、网络、语言接口库、调试器和跨平台编译器。使用 RTOS 的开发成本从 70 美元（USD）到 30,000 多美元不等。RTOS 厂商还可能按每个目标系统计算要求 _版税_。版税就像从 RTOS 厂商处购买芯片并随每个售出单元一起包含一样。RTOS 厂商将此称为 _硅软件_。版税费用每个单元在 5 美元到 500 多美元之间。µC/OS-II 不是免费软件，商业使用需要获得许可证（参见附录 B，“µC/OS-II 许可政策”）。与当今任何其他软件包一样，您还需要考虑维护成本，每年可能会使您额外承担 RTOS 开发成本 15%！

## 2.35 实时系统摘要

表 2.2 总结了三种类型的实时系统：前台/后台、非抢占式内核和抢占式内核。





### 表 2.2 实时系统摘要。

| | 前台/后台 | 非抢占式内核 | 抢占式内核 |
|---|---|---|---|
| 中断延迟（时间） | MAX(最长指令, 用户中断禁用) + 向量到 ISR | MAX(最长指令, 用户中断禁用, 内核中断禁用) + 向量到 ISR | MAX(最长指令, 用户中断禁用, 内核中断禁用) + 向量到 ISR |
| 中断响应（时间） | 中断延迟 + 保存 CPU 上下文 | 中断延迟 + 保存 CPU 上下文 | 中断延迟 + 保存 CPU 上下文 + 内核 ISR 入口函数 |
| 中断恢复（时间） | 恢复背景上下文 + 从中断返回 | 恢复任务上下文 + 从中断返回 | 查找最高优先级任务 + 恢复最高优先级任务上下文 + 从中断返回 |
| 任务响应（时间） | 后台 | 最长任务 + 查找最高优先级任务 + 上下文切换 | 查找最高优先级任务 + 上下文切换 |
| ROM 大小 | 应用程序代码 | 应用程序代码 + 内核代码 | 应用程序代码 + 内核代码 |
| RAM 大小 | 应用程序 RAM | 应用程序 RAM + 内核 RAM + SUM(任务栈 + MAX(ISR 栈)) | 应用程序 RAM + 内核 RAM + SUM(任务栈 + MAX(ISR 栈)) |
| 可用服务？ | 应用程序代码必须提供 | 是 | 是 |

# 内核结构

本章描述了 µC/OS-II 的一些结构方面。您将学习

- µC/OS-II 如何处理对代码关键段的访问，
- 什么是任务
- µC/OS-II 如何了解您的任务，
- 任务如何调度，
- µC/OS-II 如何确定您的应用程序使用的 CPU 百分比，
- 如何编写中断服务例程 (ISR)，
- 什么是时钟滴答，µC/OS-II 如何处理它们，
- 如何初始化 µC/OS-II，以及
- 如何启动多任务。

本章还描述了表 3.1 中列出的应用程序服务。OSSchedLock() 和 OSSchedUnlock() 的代码可以通过在 OS_CFG.H 中将 OS_SCHED_LOCK_EN 设置为 0 来禁用，如表 3.1 所示。应注意，其他服务无法被编译掉，因为它们是 µC/OS-II 提供的核心服务的组成部分。

### 表 3.1 OS_CFG.H 中的核心服务配置常量。

| µC/OS-II 核心服务 | 在 OS_CFG.H 中设置为 1 时启用 |
| :--- | :--- |
| OS_ENTER_CRITICAL() | |
| OS_EXIT_CRITICAL() | |
| OSInit() | |
| OSStart() | |
| OSIntEnter() | |
| OSIntExit() | |
| OSSchedLock() | OS_SCHED_LOCK_EN |
| OSSchedUnlock() | OS_SCHED_LOCK_EN |
| OSVersion() | |

图 3.1 显示了 µC/OS-II 架构及其与硬件的关系。在应用程序中使用 µC/OS-II 时，您有责任提供应用程序软件和 µC/OS-II 配置部分。本书和光盘包含处理器无关代码部分的所有源代码，以及针对 Intel 80x86、实模式、大模型的处理器特定代码部分。如果您打算在不同的处理器上使用 µC/OS-II，则需要获取您打算使用的处理器的移植副本，或者如果所需的处理器移植不可用，则自行编写一个。查看官方 µC/OS-II 网站 www.uCOS-II.com 以获取可用移植列表。

## 3.00 关键段、OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL()

与所有实时内核一样，µC/OS-II 需要禁用中断才能访问代码关键段，并在完成后重新启用中断。能够禁用中断使 µC/OS-II 能够保护关键代码，防止其被多个任务或 ISR 同时进入。中断禁用时间是实时内核供应商可以提供的最重要规格之一，因为它会影响系统对实时事件的响应速度。µC/OS-II 试图将中断禁用时间降至最低，但使用 µC/OS-II 时，中断禁用时间很大程度上取决于处理器架构和编译器生成的代码质量。

处理器通常提供禁用/启用中断的指令，您的 C 编译器必须具有直接从 C 执行这些操作的机制。某些编译器允许您将内联汇编语言语句插入 C 源代码中，这使得插入处理器指令以启用和禁用中断变得非常容易。其他编译器包含语言扩展，可直接从 C 启用和禁用中断。

为了隐藏编译器制造商选择的实现方法，µC/OS-II 定义了两个宏来禁用和启用中断：分别为 OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL()。由于这些宏是特定于处理器的，因此它们位于名为 OS_CPU.H 的文件中。因此，每个处理器移植都有其自己的 OS_CPU.H 文件。

OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL() 始终一起使用，以包装代码关键段，如以下片段所示：

```
{
    .
    .
    OS_ENTER_CRITICAL();
    /* µC/OS-II critical code section */
    OS_EXIT_CRITICAL();
    .
    .
}
```

### 图 3.1 µC/OS-II 文件结构。

![](img/48effe1f78ef38c2e815fdb3029fd137_104_0.png)

您的应用程序也可以使用 OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL() 来保护您自己的关键代码段。但是，请小心，因为如果在调用 OSTimeDly() 等服务之前禁用中断（参见第 5 章），您的应用程序将崩溃（即挂起）。之所以会出现此问题，是因为任务会挂起直到时间到期，但由于中断被禁用，您永远不会服务时钟中断！显然，所有 PEND 调用也都受此问题影响，因此请小心。作为一般规则，您应始终在中断启用的情况下调用 µC/OS-II 服务！

OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL() 可以使用三种不同的方法实现。您的移植实际使用的方法取决于处理器的功能以及所使用的编译器（参见第 13 章，移植 µC/OS-II）。所使用的方法由 #define 常量 OS_CRITICAL_METHOD 选定，该常量定义在您用于应用程序（即产品）的移植的 OS_CPU.H 中。

### OS_CRITICAL_METHOD == 1

实现这两个宏的第一种也是最简单的方法是为 OS_ENTER_CRITICAL() 调用处理器禁用中断指令，并为 OS_EXIT_CRITICAL() 调用启用中断指令。但是，此方案存在一个小问题。如果在中断禁用的情况下调用 µC/OS-II 函数，则从 µC/OS-II 服务（即函数）返回时，中断会被启用！如果在调用 µC/OS-II 之前禁用了中断，您可能希望从 µC/OS-II 函数返回时中断仍处于禁用状态。在这种情况下，此实现不够充分。但是，对于某些处理器/编译器，这是您可以使用的唯一方法。

### OS_CRITICAL_METHOD == 2

实现 OS_ENTER_CRITICAL() 的第二种方法是将中断禁用状态保存到堆栈中，然后禁用中断。OS_EXIT_CRITICAL() 只需通过从堆栈恢复中断状态来实现。使用此方案，如果在中断启用或禁用的情况下调用 µC/OS-II 服务，则状态会在调用过程中保留。换句话说，如果调用前中断处于启用状态，则调用后中断处于启用状态；如果调用前中断处于禁用状态，则调用后中断处于禁用状态。在中断禁用的情况下调用 µC/OS-II 服务时请小心，因为您正在延长应用程序的中断延迟。这些宏的伪代码如下：

```
#define OS_ENTER_CRITICAL() \
    asm(" PUSH PSW") \
    asm(" DI")

#define OS_EXIT_CRITICAL() \
    asm(" POP PSW")
```

此处，我假设您的编译器允许您直接从 C 代码执行内联汇编语言语句，如上所示。您需要查阅编译器文档以了解此事项。

PUSH PSW 指令将处理器状态字（PSW）（也称为条件码寄存器或处理器标志）压入堆栈。DI 指令代表禁用中断。最后，假设 POP PSW 指令从堆栈恢复中断标志的原始状态。我使用的指令仅用于说明目的，可能不是实际的处理器指令。

某些编译器对内联代码的优化效果不佳，因此此方法可能无法工作，因为编译器可能不够智能，无法知道堆栈指针已更改（由 PUSH 指令更改）。具体来说，您使用的处理器可能提供堆栈指针相对寻址模式，编译器可以使用该模式通过从堆栈指针的偏移量来访问局部变量或函数参数。当然，如果 OS_ENTER_CRITICAL() 宏更改了堆栈指针，那么所有这些堆栈偏移量可能都是错误的，并且很可能导致行为不正确。





## OS_CRITICAL_METHOD == 3

Some compilers provide you with extensions that allow you to obtain the current value of the processor status word (PSW) and save it into a local variable declared within a C function. The variable can then be used to restore the PSW, as shown in Listing 3.1.

### Listing 3.1 Saving and restoring the PSW.

```
void Some_uCOS_II_Service (arguments)
{
    OS_CPU_SR  cpu_sr;                                       (1)

    .
    cpu_sr = get_processor_psw();                            (2)
    disable_interrupts();                                    (3)
    .
    /* Critical section of code */                           (4)
    .
    set_processor_psw(cpu_sr);                               (5)
    .
}
```

- L3.1(1) OS_CPU_SR is a µC/OS-II data type that is declared in the processor-specific file OS_CPU.H. When you select this critical section method, OS_ENTER_CRITICAL() and OS_EXIT_CRITICAL(), always assume the presence of the cpu_sr variable. In other words, if you use this method to protect your own critical sections, you need to declare a cpu_sr variable in your function.

- L3.1(2) To enter a critical section, a function provided by the compiler vendor is called to obtain the current state of the PSW (condition code register, processor flags, or whatever else this register is called for your processor). I called this function get_processor_psw() for sake of discussion, but it likely has a different name for your compiler.

- L3.1(3) Another compiler-provided function (disable_interrupt()) is of course called to disable interrupts.

- L3.1(4) At this point, the critical code can execute.

- L3.1(5) After the critical section has completed, interrupts can be reenabled by calling another compiler-specific extension that, for sake of discussion, I call set_processor_psw(). The function receives as an argument the previous state of the PSW. It's assumed that this function restores the processor PSW to this value.

Because I don't know what the compiler functions are (there is no standard naming convention), the µC/OS-II macros are used to encapsulate the functionality as shown:

```
#define OS_ENTER_CRITICAL() \
    cpu_sr = get_processor_psw(); \
    disable_interrupts();

#define OS_EXIT_CRITICAL() \
    set_processor_psw(cpu_sr);
```

## 3.01 Tasks

A task is typically an infinite loop function, as shown in Listing 3.2.

### Listing 3.2 A task is an infinite loop.

```
void YourTask (void *pdata)                                (1)
{
    for (;;) {                                             (2)
        /* USER CODE */
        Call one of uC/OS-II's services:
        OSFlagPend();
        OSMboxPend();
        OSMutexPend();
        OSQPend();
        OSSemPend();
        OSTaskDel(OS_PRIO_SELF);
        OSTaskSuspend(OS_PRIO_SELF);
        OSTimeDly();
        OSTimeDlyHMSM();
        /* USER CODE */
    }
}
```

- L3.2(1) The return type must always be declared void. An argument is passed to your task code when the task first starts executing. Notice that the argument is a pointer to a void, which allows your application to pass just about any kind of data to your task. The pointer is a universal vehicle used to pass your task the address of a variable, a structure, or even the address of a function if necessary! It is possible (see Example #1 in Chapter 1) to create many identical tasks, all using the same function (or task body). For example, you could have four asynchronous serial ports that each are managed by their own task. However, the task code is actually identical. Instead of copying the code four times, you can create a task that receives a pointer to a data structure that defines the serial port's parameters (for example, baud rate, I/O port addresses, and interrupt vector number.) as an argument.

- L3.2(2) You could also use a while (1) statement, if you prefer. A task looks just like any other C function that contains a return type and an argument, but it never returns.

Alternatively, the task can delete itself upon completion, as shown in Listing 3.3. Note that the task code is not actually deleted; µC/OS-II simply doesn't know about the task anymore, so the task code does not run. Also, if the task calls OSTaskDel(), the task never returns.

### Listing 3.3 A task that deletes itself when done.

```
void YourTask (void *pdata)
{
    /* USER CODE */
    OSTaskDel(OS_PRIO_SELF);
}
```

µC/OS-II can manage up to 64 tasks; however, the current version of µC/OS-II uses two tasks for system use. I recommend that you don't use priorities 0, 1, 2, 3, OS_LOWEST_PRIO-3, OS_LOWEST_PRIO-2, OS_LOWEST_PRIO-1, and OS_LOWEST_PRIO because I might use them in future versions of µC/OS-II. However, if you need to keep your application as tight as possible, then go ahead and use whatever priorities you need, as long as you don't use OS_LOWEST_PRIO. OS_LOWEST_PRIO is a #define constant, defined in the file OS_CFG.H. Therefore, you can have up to 63 of your own application tasks unless you decide to not use the top and bottom four priorities as I recommend. In this case, you “can” have up to 56 of your own tasks.

- Each task must be assigned a unique priority level from 0 to OS_LOWEST_PRIO-2, inclusively. The lower the priority number, the higher the priority of the task. µC/OS-II always executes the highest priority task ready to run. In the current version of µC/OS-II, the task priority number also serves as the task identifier. The priority number (i.e., task identifier) is used by some kernel services, such as OSTaskChangePrio() and OSTaskDel().

In order for µC/OS-II to manage your task, you must create a task by passing its address along with other arguments to one of two functions: OSTaskCreate() or OSTaskCreateExt(). OSTaskCreateExt() is an extended version of OSTaskCreate() and provides additional features. These two functions are explained in Chapter 4, “Task Management.”

## 3.02 Task States

Figure 3.2 shows the state transition diagram for tasks under µC/OS-II. At any given time, a task can be in any one of five states.

The TASK DORMANT state corresponds to a task that resides in program space (ROM or RAM) but has not been made available to µC/OS-II. A task is made available to µC/OS-II by calling either OSTaskCreate() or OSTaskCreateExt(). These calls are simply used to tell µC/OS-II the starting address of your task, what priority you want to give to the task being created, how much stack space your task uses, and so on. When a task is created, it is made ready to run and placed in the TASK READY state. Tasks can be created before multitasking starts or dynamically by a running task. If multitasking has started and a task created by another task has a higher priority than its creator, the created task is given control of the CPU immediately. A task can return itself or another task to the dormant state by calling OSTaskDel().

Multitasking is started by calling OSStart(). OSStart() must only be called once during startup and starts the highest priority task that has been created during your initialization code. The highest priority task is thus placed in the TASK RUNNING state. Only one task can be running at any given time. A ready task does not run until all higher priority tasks are either placed in the TASK WAITING state or are deleted.

### Figure 3.2 Task states.

![](img/48effe1f78ef38c2e815fdb3029fd137_109_0.png)

The running task can delay itself for a certain amount of time by calling either OSTimeDly() or OSTimeDlyHMSM(). This task would be placed in the TASK WAITING state until the time specified in the call expires. Both of these functions force an immediate context switch to the next highest priority task that is ready to run. The delayed task is made ready to run by OSTimeTick() when the desired time delay expires (see Section 3.11 “Clock Tick” on page 108). OSTimeTick() is an internal function to uC/OS-II and thus, you don’t have to actually call this function from your code.

The running task may also need to wait until an event occurs by calling either OSFlagPend(), OSSemPend(), OSMutexPend(), OSMboxPend(), or OSQPend(). If the event did not already occur, the task that calls one of these functions is placed in the TASK WAITING state until the occurrence of the event. When a task pends on an event, the next highest priority task is immediately given control of the CPU. The task is made ready when the event occurs or when a timeout expires. The occurrence of an event can be signaled by either another task or an ISR.

A running task can always be interrupted, unless the task or uC/OS-II disables interrupts as we have seen. The task thus enters the ISR RUNNING state. When an interrupt occurs, execution of the task is suspended, and the ISR takes control of the CPU. The ISR can make one or more tasks ready to run by signaling one or more events. In this case, before returning from the ISR, uC/OS-II determines if the interrupted task is still the highest priority task ready to run. If the ISR makes a higher priority task ready to run, the new highest priority task is resumed; otherwise, the interrupted task is resumed.

When all tasks are waiting either for events or for time to expire, uC/OS-II executes an internal task called the idle task, OS_TaskIdle().





## 3.03 任务控制块 (OS_TCB)

当创建任务时，会为其分配一个任务控制块，OS_TCB（清单 3.4）。任务控制块是 µC/OS-II 用于在任务被抢占时维护任务状态的数据结构。当任务重新获得 CPU 控制权时，任务控制块允许任务从中断处恢复执行。所有 OS_TCB 都位于 RAM 中。你应该注意，我组织了其字段以允许数据结构打包，同时保持成员的逻辑分组。

### 清单 3.4 µC/OS-II 任务控制块。

```
typedef struct os_tcb {
    OS_STK        *OSTCBStkPtr;

#if OS_TASK_CREATE_EXT_EN > 0
    void          *OSTCBExtPtr;
    OS_STK        *OSTCBStkBottom;
    INT32U        OSTCBStkSize;
    INT16U        OSTCBOpt;
    INT16U        OSTCBId;
#endif

    struct os_tcb *OSTCBNext;
    struct os_tcb *OSTCBPrev;

#if ((OS_Q_EN > 0) && (OS_MAX_QS > 0)) || (OS_MBOX_EN > 0) || (OS_SEM_EN > 0) || (OS_MUTEX_EN > 0)
    OS_EVENT      *OSTCBEventPtr;
#endif

#if ((OS_Q_EN > 0) && (OS_MAX_QS > 0)) || (OS_MBOX_EN > 0)
    void          *OSTCBMsg;
#endif

#if (OS_VERSION >= 251) && (OS_FLAG_EN > 0) && (OS_MAX_FLAGS > 0)
#if OS_TASK_DEL_EN > 0
    OS_FLAG_NODE  *OSTCBFlagNode;
#endif
    OS_FLAGS      OSTCBFlagsRdy;
#endif

    INT16U        OSTCBDly;
    INT8U         OSTCBStat;
    INT8U         OSTCBPrio;

    INT8U         OSTCBX;
    INT8U         OSTCBY;
    INT8U         OSTCBBitX;
    INT8U         OSTCBBitY;
#if OS_TASK_DEL_EN > 0
BOOLEAN OSTCBDelReq;
#endif
} OS_TCB;
```

- .OSTCBStkPtr 包含指向任务当前栈顶的指针。µC/OS-II 允许每个任务拥有自己的栈，同样重要的是，每个栈可以是任意大小。一些商业内核假设所有栈大小相同，除非你编写复杂的钩子。当所有任务都有不同的栈需求时，这种限制会浪费 RAM，因为必须为所有任务分配最大预期栈大小。.OSTCBStkPtr 应该是 OS_TCB 数据结构中唯一从汇编语言代码（来自上下文切换代码）访问的字段。我决定将 .OSTCBStkPtr 放在结构体的第一个条目中，以便从汇编语言代码更轻松地访问此字段（它应该位于偏移量零处）。

- .OSTCBExtPtr 是指向用户可定义的任务控制块扩展的指针，它允许你或 µC/OS-II 的用户扩展任务控制块，而无需更改 µC/OS-II 的源代码。.OSTCBExtPtr 仅由 OSTaskCreateExt() 使用，因此你需要将 OS_CFG.H 中的 OS_TASK_CREATE_EXT_EN 设置为 1 以启用此字段。启用后，你可以使用 .OSTCBExtPtr 指向包含任务名称的数据结构，以跟踪任务的执行时间，或跟踪任务被切换入的次数（参见第 1 章中的示例 #3）。请注意，我决定将此指针紧跟在栈指针之后，以防你需要从汇编语言访问此字段。此位置使从数据结构开头计算偏移量更容易。

- .OSTCBStkBottom 是指向任务栈底的指针。如果处理器的栈从高内存位置向低内存位置增长，则 .OSTCBStkBottom 指向栈的最低有效内存位置。同样，如果处理器的栈从低内存位置向高内存位置增长，则 .OSTCBStkBottom 指向最高有效栈地址。.OSTCBStkBottom 由 OSTaskStkChk() 用于在运行时检查任务的栈大小，这允许你确定每个栈可用的空闲栈空间大小。只有当你使用 OSTaskCreateExt() 创建任务时，才能进行栈检查，因此你需要将 OS_CFG.H 中的 OS_TASK_CREATE_EXT_EN 设置为 1 以启用此字段。

- .OSTCBStkSize 以元素数量而非字节数保存栈的大小（OS_STK 在 OS_CPU.H 中声明），这意味着如果栈包含 1,000 个条目且每个条目宽 32 位，则栈的实际大小为 4,000 字节。同样，条目宽 16 位的栈对于相同的 1,000 个条目包含 2,000 字节。.OSTCBStkSize 由 OSTaskStkChk() 使用。同样，此字段仅在你将 OS_CFG.H 中的 OS_TASK_CREATE_EXT_EN 设置为 1 时有效。

- .OSTCBOpt 保存可以传递给 OSTaskCreateExt() 的选项，因此此字段仅在你将 OS_CFG.H 中的 OS_TASK_CREATE_EXT_EN 设置为 1 时有效。µC/OS-II 目前仅定义三个选项（参见 uCOS_II.H）：OS_TASK_OPT_STK_CHK、OS_TASK_OPT_STK_CLR 和 OS_TASK_OPT_SAVE_FP。

- OS_TASK_OPT_STK_CHK 用于指示 OSTaskCreateExt() 为正在创建的任务启用栈检查。µC/OS-II 不会自动执行栈检查，因为我不想在你确实想要进行栈检查之前浪费宝贵的 CPU 时间。栈检查由你的应用程序代码通过调用 OSTaskStkChk() 执行（参见第 4 章，“任务管理”）。

- OS_TASK_OPT_STK_CLR 表示在创建任务时需要清除栈（即，µC/OS-II 在栈的每个位置写入零）。只有当你打算进行栈检查时，才需要清除栈。如果你不指定 OS_TASK_OPT_STK_CLR 然后创建和删除任务，栈检查会报告不正确的栈使用情况。如果你在任务创建后从不删除任务，并且启动代码清除了所有 RAM，则可以通过**不**指定此选项来节省宝贵的执行时间。传递 OS_TASK_OPT_STK_CLR 会增加 OSTaskCreateExt() 的执行时间，因为它会清除栈的内容。你的栈越大，所需时间越长。同样，栈检查由你的应用程序代码调用，而不是由 µC/OS-II 自动调用。

- OS_TASK_OPT_SAVE_FP 告诉 OSTaskCreateExt() 该任务将执行浮点运算。如果处理器提供硬件辅助浮点功能，则需要为正在创建的任务以及在上下文切换期间保存浮点寄存器。

- .OSTCBId 用于保存任务的标识符。此字段当前未使用，仅为未来扩展而保留。

- .OSTCBNext 和 .OSTCBPrev 用于双向链接 OS_TCB。OSTimeTick() 使用由 .OSTCBNext 指向的 OS_TCB 的前向链接链来更新每个任务的 .OSTCBDly 字段。每个任务的 OS_TCB 在创建任务时链接（使用两个指针），并在删除任务时从列表中移除。双向链表允许链中的元素快速插入或移除。

- .OSTCBEventPtr 是指向事件控制块的指针，稍后将描述（参见第 6 章，“内核结构”）。

- .OSTCBMsg 是指向发送给任务的消息的指针。此字段的用法稍后将描述（参见第 10 和 11 章）。

- .OSTCBFlagNode 是指向事件标志节点的指针（参见第 9 章，“事件标志管理”）。此字段仅由 OSTaskDel() 在删除等待事件标志组的任务时使用。此字段仅在 OS_CFG.H 中的 OS_FLAG_EN 设置为 1 时存在于 OS_TCB 中。

- .OSTCBFlagsRdy 包含在任务等待事件标志组时使任务准备好运行的事件标志（参见第 9 章，“事件标志管理”）。此字段仅在 OS_CFG.H 中的 OS_FLAG_EN 设置为 1 时存在于 OS_TCB 中。

- .OSTCBDly 用于任务需要延迟一定数量的时钟滴答，或任务需要带超时等待事件发生的情况。在此情况下，此字段包含任务允许等待事件发生的时钟滴答数。当此变量为 0 时，任务未延迟或在等待事件时没有超时。

- .OSTCBStat 包含任务的状态。当 .OSTCBStat 为 OS_STAT_READY 时，任务准备好运行。µC/OS-II 可以将其他值赋给 .OSTCBStat，这些值在 uCOS_II.H 中描述（参见 OS_STAT_???）。

- .OSTCBPrio 包含任务优先级。高优先级任务具有较低的 .OSTCBPrio 值（即，数字越低，实际优先级越高）。

- .OSTCBX、.OSTCBY、.OSTCBBitX 和 .OSTCBBitY 用于加速使任务准备好运行或使任务等待事件的过程（以避免在运行时计算这些值）。这些字段的值在创建任务或更改任务优先级时计算。这些值的获取方式如清单 3.5 所示。

### 清单 3.5 计算 OS_TCB 成员。

```
.OSTCBY = priority >> 3;
.OSTCBBitY = OSMapTbl[priority >> 3];
.OSTCBX = priority & 0x07;
.OSTCBBitX = OSMapTbl[priority & 0x07];
```

- .OSTCBDelReq 是一个布尔值，用于指示任务是否请求删除当前任务。此字段的用法稍后将描述（参见第 4 章，“任务管理”）。此字段仅在 OS_CFG.H 中的 OS_TASK_DEL_EN 设置为 1 时存在于 OS_TCB 中。

你可能已经注意到，OS_TCB 结构中的一些字段被条件编译语句包围。这种包装是为了允许你在不需要 µC/OS-II 提供的所有功能时减少 µC/OS-II 所需的 RAM 数量。

应用程序可以拥有的最大任务数（OS_MAX_TASKS）在 OS_CFG.H 中指定，并决定为你的应用程序分配的 OS_TCB 数量。你可以通过将 OS_MAX_TASKS 设置为应用程序实际需要的任务数量来减少所需的 RAM 数量。所有 OS_TCB 都放置在 OSTCBTbl[] 中。请注意，µC/OS-II 为内部使用分配了 OS_N_SYS_TASKS（参见 uCOS_II.H）个额外的 OS_TCB。目前，一个 OS_TCB 用于空闲任务，另一个用于统计任务（如果 OS_CFG.H 中的 OS_TASK_STAT_EN 设置为 1）。当 µC/OS-II 初始化时，表中的所有 OS_TCB 都链接成一个空闲 OS_TCB 的单链表，如图 3.3 所示。当创建任务时，OSTCBFreeList 指向的 OS_TCB 被分配给任务，并且 OSTCBFreeList 调整为指向链中的下一个 OS_TCB。当删除任务时，其 OS_TCB 会返回到空闲 OS_TCB 列表中。

### 图 3.3 空闲 OS_TCB 列表。

![](img/48effe1f78ef38c2e815fdb3029fd137_113_0.png)



创建任务时，由函数 OS_TCBInit() 初始化 OS_TCB（参见清单 3.6）。
OS_TCBInit() 由 OSTaskCreate() 或 OSTaskCreateExt() 调用（参见第 4 章，“任务管理”）。OS_TCBInit() 接收七个参数：

- prio 是任务优先级。
- ptos 是 OSTaskStkInit() 构建堆栈帧后的栈顶指针（在第 13 章“移植 μC/OS-II”中描述），并存储在 OS_TCB 的 .OSTCBStkPtr 字段中。
- pbos 是栈底指针，并存储在 OS_TCB 的 .OSTCBStkBottom 字段中。
- id 是任务标识符，并保存在 OS_TCB 的 .OSTCBId 字段中。
- stk_size 是堆栈的总大小，并保存在 OS_TCB 的 .OSTCBStkSize 字段中。
- pext 是要放置在 OS_TCB 的 .OSTCBExtPtr 字段中的值。
- opt 是 OS_TCB 选项，并保存在 OS_TCB 的 .OSTCBOpt 字段中。

### 清单 3.6 OS_TCBInit().

```
INT8U OS_TCBInit (INT8U prio, OS_STK *ptos, OS_STK *pbos, INT16U id,
    INT32U stk_size, void *pext, INT16U opt)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    OS_TCB *ptcb;

    OS_ENTER_CRITICAL();
    ptcb = OSTCBFreeList;                            (1)
    if (ptcb != (OS_TCB *)0) {                       (2)
        OSTCBFreeList                                =
        ptcb->OSTCBNext;
        OS_EXIT_CRITICAL();
        ptcb->OSTCBStkPtr                            = ptos;                    (3)
        ptcb->OSTCBPrio                              = (INT8U)prio;
        ptcb->OSTCBStat                              = OS_STAT_RDY;
        ptcb->OSTCBDly                               = 0;

#if OS_TASK_CREATE_EXT_EN > 0
        ptcb->OSTCBExtPtr                            = pext;                    (4)
        ptcb->OSTCBStkSize                           = stk_size;
        ptcb->OSTCBStkBottom                         = pbos;
        ptcb->OSTCBOpt                               = opt;
        ptcb->OSTCBId                                = id;
#else
        pext                                         = pext;
        stk_size                                     = stk_size;
        pbos                                         = pbos;
        opt                                          = opt;
        id                                           = id;
#endif
#if OS_TASK_DEL_EN > 0
    ptcb->OSTCBDelReq = OS_NO_ERR; (5)
#endif

    ptcb->OSTCBY = prio >> 3; (6)
    ptcb->OSTCBBitY = OSMapTbl[ptcb->OSTCBY];
    ptcb->OSTCBX = prio & 0x07;
    ptcb->OSTCBBitX = OSMapTbl[ptcb->OSTCBX];

#if OS_EVENT_EN > 0
    ptcb->OSTCBEventPtr = (OS_EVENT *)0; (7)
#endif

#if (OS_VERSION >= 251) && (OS_FLAG_EN > 0) && (OS_MAX_FLAGS > 0) && (OS_TASK_DEL_EN > 0)
    ptcb->OSTCBFlagNode = (OS_FLAG_NODE *)0; (8)
#endif

#if OS_MBOX_EN || (OS_Q_EN && (OS_MAX_QS >= 2))
    ptcb->OSTCBMsg = (void *)0;
#endif

#if OS_VERSION >= 204
    OSTCBInitHook(ptcb); (9)
#endif

    OSTaskCreateHook(ptcb); (10)

    OS_ENTER_CRITICAL(); (11)
    OSTCBPrioTbl[prio] = ptcb; (12)
    ptcb->OSTCBNext = OSTCBList;
    ptcb->OSTCBPrev = (OS_TCB *)0;
    if (OSTCBList != (OS_TCB *)0) {
        OSTCBList->OSTCBPrev = ptcb;
    }
    OSTCBList = ptcb;
    OSRdyGrp |= ptcb->OSTCBBitY; (13)
    OSRdyTbl[ptcb->OSTCBY] |= ptcb->OSTCBBitX;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR); (14)
}
OS_EXIT_CRITICAL();
return (OS_NO_MORE_TCB);
}
```

- L3.6(1) OS_TCBInit() 首先尝试从 OS_TCB 池中获取一个 OS_TCB。
- L3.6(2)
- L3.6(3) 如果池中包含空闲 OS_TCB，则对其进行初始化。请注意，在分配 OS_TCB 后，OS_TCBInit() 可以重新启用中断，因为此时任务的创建者拥有该 OS_TCB，且不会被另一个并发任务创建所损坏。因此，OS_TCBInit() 可以在中断启用的情况下继续初始化 OS_TCB 的某些字段。
- L3.6(4) 如果你为 OSTaskCreateExt() 启用了代码生成（在 OS_CFG.H 中将 OS_TASK_CREATE_EXT_EN 设置为 1），则 OS_TCB 中的其他字段将被填充。
- L3.6(5) OS_TCB 中标志 .OSTCBDelReq 是否存在取决于是否启用了 OS_TASK_DEL_EN（参见 OS_CFG.H）。换句话说，如果你从不打算删除任务，可以节省每个 OS_TCB 中一个 BOOLEAN 的存储空间。
- L3.6(6) 为了在调度期间节省一些处理时间，OS_TCBInit() 预先计算了一些字段。我决定用执行时间换取数据空间存储。
- L3.6(7) 如果你不打算在应用程序中使用任何信号量、互斥量、消息邮箱和消息队列，则 OS_TCB 中的字段 .OSTCBEventPtr 不会存在。
- L3.6(8) 如果你启用了事件标志（即在 OS_CFG.H 中将 OS_FLAGS_EN 设置为 1），则指向事件标志节点的指针将初始化为指向空，因为任务并未等待事件标志，它只是正在被创建。
- L3.6(9) 在 uC/OS-II V2.04 中，我添加了对一个函数的调用，该函数可以在处理器的移植文件中定义——OSTCBInitHook()。此函数允许你向 OS_TCB 添加扩展。例如，你可以初始化并存储浮点寄存器、MMU 寄存器或任何可与任务关联的内容的值。但是，你通常将这些附加信息存储在由应用程序分配的内存中。请注意，当 OS_TCBInit() 调用 OSTCBInitHook() 时，中断是启用的。
- L3.6(10) OS_TCBInit() 随后调用 OSTaskCreateHook()，这是一个用户指定的函数，允许你扩展 OSTaskCreate() 或 OSTaskCreateExt() 的功能。OSTaskCreateHook() 可以在 OS_CPU.C 中声明（如果 OS_CPU_HOOKS_EN 设置为 1）或在其他位置声明（如果 OS_CPU_HOOKS_EN 设置为 0）。请注意，当 OS_TCBInit() 调用 OSTaskCreateHook() 时，中断是启用的。你应该注意，我本可以只调用两个钩子函数中的一个：OSTCBInitHook() 或 OSTaskCreateHook()。之所以有两个函数，是为了让你能够将与 OS_TCB 相关的项目（即封装）分组在 OSTCBInitHook() 中，并将其他任务相关的初始化放在 OSTaskCreateHook() 中。
- L3.6(11)
- L3.6(12) 当 OS_TCBInit() 需要将 OS_TCB 插入已创建任务的双向链表时，它会禁用中断。该列表从 OSTCBList 开始，新任务的 OS_TCB 始终插入列表的开头。
- L3.6(13)
- L3.6(14) 最后，任务被设置为可运行状态，OS_TCBInit() 返回一个代码给其调用者 [OSTaskCreate() 或 OSTaskCreateExt()]，指示 OS_TCB 已被分配和初始化。

## 3.04 就绪列表

每个任务都被分配一个介于 0 和 OS_LOWEST_PRIO 之间（包含）的唯一优先级（参见 OS_CFG.H）。当 µC/OS-II 初始化时，任务优先级 OS_LOWEST_PRIO 始终分配给空闲任务。请注意，OS_MAX_TASKS 和 OS_LOWEST_PRIO 无关。你可以在应用程序中只有 10 个任务，但仍然拥有 32 个优先级（如果将 OS_LOWEST_PRIO 设置为 31）。

每个准备运行的任务都被放置在由两个变量 OSRdyGrp 和 OSRdyTbl[] 组成的就绪列表中。任务优先级在 OSRdyGrp 中分组（每组八个任务）。OSRdyGrp 中的每个位指示组中某个任务何时准备运行。当任务准备运行时，它还会在就绪表 OSRdyTbl[] 中设置其对应的位。OSRdyGrp 和 OSRdyTbl[] 之间的关系如图 3.4 所示，并由以下规则给出：

- 当 OSRdyTbl[0] 中的任何位为 1 时，OSRdyGrp 中的位 0 为 1。
- 当 OSRdyTbl[1] 中的任何位为 1 时，OSRdyGrp 中的位 1 为 1。
- 当 OSRdyTbl[2] 中的任何位为 1 时，OSRdyGrp 中的位 2 为 1。
- 当 OSRdyTbl[3] 中的任何位为 1 时，OSRdyGrp 中的位 3 为 1。
- 当 OSRdyTbl[4] 中的任何位为 1 时，OSRdyGrp 中的位 4 为 1。
- 当 OSRdyTbl[5] 中的任何位为 1 时，OSRdyGrp 中的位 5 为 1。
- 当 OSRdyTbl[6] 中的任何位为 1 时，OSRdyGrp 中的位 6 为 1。
- 当 OSRdyTbl[7] 中的任何位为 1 时，OSRdyGrp 中的位 7 为 1。

OSRdyTbl[] 的大小取决于 OS_LOWEST_PRIO（参见 uCOS_II.H）。此功能允许你在应用程序需要的任务优先级较少时，减少 µC/OS-II 所需的 RAM（数据空间）数量。

为了确定下一个运行哪个优先级（因此是哪个任务），µC/OS-II 中的调度程序确定 OSRdyTbl[] 中位被设置的最低优先级编号。

清单 3.7 中的代码用于将任务放入就绪列表。prio 是任务的优先级。

### 清单 3.7 使任务准备运行。

```
OSRdyGrp    |= OSMapTbl[prio >> 3];
OSRdyTbl[prio >> 3] |= OSMapTbl[prio & 0x07];
```

如图 3.4 所示，任务优先级的低三位用于确定 OSRdyTbl[] 中的位位置，接下来的三个最高有效位用于确定 OSRdyTbl[] 中的索引。请注意，OSMapTbl[]（参见 OS_CORE.C）位于 ROM 中，并用于将 0 到 7 的索引与位掩码相等，如表 3.2 所示。





### 图 3.4 $\mu$C/OS-II 就绪列表

![](img/48effe1f78ef38c2e815fdb3029fd137_118_0.png)

OSRdyGrp 中的位位置以及 OSRdyTbl[OS_LOWEST_PRIO / 8 + 1] 中的索引

### 表 3.2 OSMapTbl[] 的内容

| Index | Bit Mask (Binary) |
|---|---|
| 0 | 00000001 |
| 1 | 00000010 |
| 2 | 00000100 |
| 3 | 00001000 |
| 4 | 00010000 |
| 5 | 00100000 |
| 6 | 01000000 |
| 7 | 10000000 |

通过使用清单 3.8 中的代码反转过程，从就绪列表中移除任务。

### 清单 3.8 从就绪列表中移除任务

```
if (((OSRdyTbl[prio >> 3] &= ~OSMapTbl[prio & 0x07]) == 0)
    OSRdyGrp &= ~OSMapTbl[prio >> 3];
```

这段代码会清除 OSRdyTbl[] 中任务的就绪位，并且仅当某组中所有任务均未准备好运行时（即 OSRdyTbl[prio >> 3] 中的所有位均为 0），才会清除 OSRdyGrp 中的位。为了找到准备好运行的最高优先级任务，系统会执行另一次表查找，而不是从 OSRdyTbl[0] 开始扫描整个表。OSUnMapTbl[256] 是一个优先级解析表（参见 OS_CORE C）。八位表示某组中任务何时准备就绪。最低有效位具有最高优先级。使用此字节作为索引查找 OSUnMapTbl[]，将返回已设置的最高优先级位的位位置——即 0 到 7 之间的一个数字。确定准备好运行的最高优先级任务的优先级，可通过清单 3.9 中的代码完成。

### 清单 3.9 查找准备好运行的最高优先级任务

```
y = OSUnMapTbl[OSRdyGrp]; /* Determine Y position in OSRdyTbl[] */
x = OSUnMapTbl[OSRdyTbl[y]]; /* Determine X position in OSRdyTbl[Y] */
prio = (y << 3) + x;
```

例如，如图 3.5 所示，如果 OSRdyGrp 包含 01101000（二进制）或 0x68，则表查找 OSUnMapTbl[OSRdyGrp] 将返回值 3，这对应于 OSRdyGrp 中的位 3。请注意，位位置默认从右侧开始，位 0 为最右侧的位。同样，如果 OSRdyTbl[3] 包含 11100100（二进制）或 0xE4，则 OSUnMapTbl[OSRdyTbl[3]] 将返回值 2（位 2）。此时任务优先级（prio）为 26（即 3 × 8 + 2）。获取相应任务的 OS_TCB 指针，是通过使用任务优先级作为索引查找 OSTCBPrioTbl[] 来完成的。

## 3.05 任务调度

µC/OS-II 始终执行准备好运行的最高优先级任务。确定哪个任务具有最高优先级（即哪个任务将下一个运行）由调度器决定。任务级调度由 OS_Sched() 执行。ISR 级调度由稍后描述的另一个函数 [OSIntExit()] 处理。OS_Sched() 的代码如清单 3.10 所示。µC/OS-II 的任务调度时间是恒定的，与应用程序中创建的任务数量无关。

### 图 3.5 查找准备好运行的最高优先级任务

```
INT8U const OSUnMapTbl[] = {
0, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0x00 to 0x0F */
4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0x10 to 0x1F */
5, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0x20 to 0x2F */
4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0x30 to 0x3F */
6, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0x40 to 0x4F */
4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0x50 to 0x5F */
5, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0x60 to 0x6F */
4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0x70 to 0x7F */
7, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0x80 to 0x8F */
4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0x90 to 0x9F */
5, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0xA0 to 0xAF */
4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0xB0 to 0xBF */
6, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0xC0 to 0xCF */
4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0xD0 to 0xDF */
5, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,      /* 0xE0 to 0xEF */
4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0       /* 0xF0 to 0xFF */
};
OSRdyGrp contains 0x68
OSRdyTbl[3] contains 0xE4
```

```
3 = OSUnMapTbl[ 0x68 ];
2 = OSUnMapTbl[ 0xE4 ];
26 = ( 3 << 3 ) + 2;
```

### 清单 3.10 任务调度器

```
void OS_Sched (void)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    INT8U      y;

    OS_ENTER_CRITICAL();
    if ((OSIntNesting == 0) && (OSLockNesting == 0)) {
        y = OSUnMapTbl[OSRdyGrp];
        OSPrioHighRdy = (INT8U)((y << 3) + OSUnMapTbl[OSRdyTbl[y]]);
        if (OSPrioHighRdy != OSPrioCur) {
            OSTCBHighRdy = OSTCBPrioTbl[OSPrioHighRdy];
            OSCtxSwCtr++;
            OS_TASK_SW();
        }
    }
    OS_EXIT_CRITICAL();
}
```

- L3.10(1) 如果从 ISR 中调用（即 OSIntNesting > 0），或者因为应用程序至少调用了一次 OSSchedLock() 而禁用了调度（即 OSLockNesting > 0），则 OS_Sched() 将退出。

- L3.10(2) 如果 OS_Sched() 不是从 ISR 中调用且调度器已启用，则 OS_Sched() 将确定准备好运行的最高优先级任务的优先级。准备好运行的任务在 OSRdyTbl[] 中有其对应的位被置位。

- L3.10(3) 找到最高优先级任务后，OS_Sched() 会验证该最高优先级任务不是当前任务。进行此验证是为了避免不必要的上下文切换，因为上下文切换非常耗时。请注意，μC/OS (V1.xx) 获取了 OSTCBHighRdy（一个指针）并将其与 OSTCBCur（另一个指针）进行比较。在 8 位和某些 16 位处理器上，此操作相对较慢，因为比较的是指针而不是像现在在 μC/OS-II 中所做的 8 位整数。此外，除非确实需要执行上下文切换，否则在 OSTCBPrioTbl[] 中查找 OSTCBHighRdy（参见 L3.10(4)) 没有意义。将 8 位值而非指针进行比较，并且仅在需要时才查找 OSTCBHighRdy，这种组合应使 μC/OS-II 在 8 位和某些 16 位处理器上比 μC/OS 更快。

- L3.10(4) 要执行上下文切换，OSTCBHighRdy 必须指向最高优先级任务的 OS_TCB，这是通过使用 OSPrioHighRdy 作为索引查找 OSTCBPrioTbl[] 来完成的。

- L3.10(5) 接下来，统计计数器 OSCtxSwCtr（一个 32 位变量）会递增，以记录上下文切换的次数。此计数器没有其他用途，只是允许你确定一秒钟内的上下文切换次数。当然，为此，你需要每秒将 OSCtxSwCtr 保存到另一个变量（例如 OSCtxSwCtrPerSec）中，然后清除 OSCtxSwCtr。

- L3.10(6) 最后，调用宏 OS_TASK_SW() 来执行实际的上下文切换。

上下文切换包括将处理器寄存器保存到被挂起任务的栈上，并从更高优先级任务的栈中恢复其寄存器。在 μC/OS-II 中，就绪任务的栈帧始终看起来就像刚刚发生过中断且所有处理器寄存器都已保存到其中一样。换句话说，μC/OS-II 要运行就绪任务，只需从任务的栈中恢复所有处理器寄存器并执行从中断返回即可。要切换上下文，你需要实现 OS_TASK_SW() 以模拟一个中断。大多数处理器都提供软件中断或 TRAP 指令来完成此切换。中断服务例程（ISR）或陷阱处理程序（也称为异常处理程序）必须转向汇编语言函数 OSCtxSw()。OSCtxSw() 期望 OSTCBHighRdy 指向要切换进去的任务的 OS_TCB，并且 OSTCBCur 指向被挂起任务的 OS_TCB。有关 OSCtxSw() 的更多详细信息，请参阅第 13 章“移植 μC/OS-II”。目前，你只需要知道 OS_TASK_SW() 会挂起当前任务的执行，并允许 CPU 恢复执行更重要的任务。

OS_Sched() 中的所有代码都被视为临界区。在查找准备好运行的最高优先级任务的过程中，禁用中断以防止 ISR 将一个或多个任务的就绪位置位。请注意，OS_Sched() 可以完全用汇编语言编写以减少调度时间。OS_Sched() 是用 C 语言编写的，以提高可读性和可移植性，并尽量减少汇编语言的使用。

## 3.06 任务级上下文切换，OS_TASK_SW()

如前一节所讨论，在调度器确定需要运行更重要的任务后，会调用 OS_TASK_SW() 来执行上下文切换。任务的上下文通常是



所有CPU寄存器的内容。上下文切换代码只需保存被抢占任务的寄存器值，并将要恢复任务的寄存器值加载到CPU中。OS_TASK_SW()是一个宏，通常会调用微处理器软件中断，因为µC/OS-II假设上下文切换将由中断级代码完成。因此，µC/OS-II需要的就是一个行为就像硬件中断的处理器指令（因此得名软件中断）。使用宏是为了通过封装实际的处理器特定软件中断机制，使µC/OS-II可以在多个平台之间移植。第13章“移植µC/OS-II”讨论了如何实现OS_TASK_SW()。

### 图3.6 调用OS_TASK_SW()时的µC/OS-II结构

![](img/48effe1f78ef38c2e815fdb3029fd137_122_0.png)

- F3.6(1) OSTCBCur指向被挂起任务（低优先级任务）的OS_TCB。
- F3.6(2) CPU的堆栈指针（SP寄存器）指向被抢占任务的当前栈顶。
- F3.6(3) OSTCBHighRdy指向上下文切换完成后将要执行的任务的OS_TCB。
- F3.6(4) OS_TCB中的OSTCBStkPtr字段指向要恢复任务的栈顶。
- F3.6(5) 要恢复任务的堆栈包含要加载到CPU中的所需寄存器值。这些值可能之前已由一次上下文切换保存，我们稍后将会看到。暂时，我们只需假设它们具有所需的值。

### 图3.7 保存当前任务的上下文。

![](img/48effe1f78ef38c2e815fdb3029fd137_123_0.png)

- F3.7(1) 调用OS_TASK_SW()会调用软件中断指令，迫使处理器将PSW和PC的当前值保存到当前任务的堆栈上。然后处理器转向软件中断处理程序，该程序负责完成上下文切换的其余步骤。
- F3.7(2) 软件中断处理程序首先按此顺序保存通用寄存器R1、R2、R3和R4。
- F3.7(3) 然后将堆栈指针寄存器保存到当前任务的OS_TCB中。此时，CPU的SP寄存器和OSTCBCur->OSTCBStkPtr都指向当前任务堆栈中的同一位置。

### 图3.8 恢复当前任务。

![](img/48effe1f78ef38c2e815fdb3029fd137_124_0.png)

- F3.8(1) 因为新的当前任务现在是要恢复的任务，所以上下文切换代码将OSTCBHighRdy复制到OSTCBCur。
- F3.8(2) 要恢复任务的堆栈指针从OS_TCB中提取（来自OSTCBHighRdy->OSTCBStkPtr），并加载到CPU的SP寄存器中。此时，SP寄存器指向包含寄存器R4值的堆栈位置。
- F3.8(3) 通用寄存器按逆序（R4、R3、R2和R1）从堆栈中弹出。
- F3.8(4) 通过执行从中断返回指令，将PC和PSW寄存器重新加载到CPU中。由于PC已更改，代码执行将在PC指向的位置恢复，该位置恰好位于新任务的代码中。

上下文切换的伪代码如清单3.11所示。OSCtxSw()通常用汇编语言编写，因为大多数C编译器无法直接从C操作CPU寄存器。第14章“80x86移植；实模式，带模拟浮点支持的大模型”讨论了OSCtxSw()以及其他µC/OS-II函数在真实处理器（Intel 80x86）上的情况。

### 清单3.11 上下文切换伪代码。

```
void OSCtxSw (void)
{
    PUSH R1, R2, R3 and R4 onto the current stack;       See F3.6(2)
    OSTCBCur->OSTCBStkPtr = SP;                          See F3.6(3)
    OSTCBCur                                            = OSTCBHighRdy;       See F3.7(1)
    SP                                                  = OSTCBHighRdy->OSTCBStkPtr; See F3.7(2)
    POP R4, R3, R2 and R1 from the new stack;            See F3.7(3)
    Execute a return from interrupt instruction;         See F3.7(4)
}
```

## 3.07 锁定和解锁调度器

OSSchedLock()函数（清单3.12）用于防止任务重新调度，直到其对应函数OSSchedUnlock()（清单3.13）被调用。调用OSSchedLock()的任务即使在其他更高优先级任务准备运行时，也会保留对CPU的控制。然而，中断仍然会被识别和服务（假设中断已启用）。OSSchedLock()和OSSchedUnlock()必须成对使用。变量OSLockNesting记录OSSchedLock()被调用的次数。因此，嵌套函数可以包含其他任务无法访问的关键代码。µC/OS-II允许最多255级的嵌套。当OSLockNesting为0时，调度将重新启用。OSSchedLock()和OSSchedUnlock()必须谨慎使用，因为它们会影响µC/OS-II对任务的正常管理。

### 清单3.12 锁定调度器。

```
void OSSchedLock (void)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif

if (OSRunning == TRUE) {                                 (1)
    OS_ENTER_CRITICAL();
    if (OSLockNesting < 255) {                           (2)
        OSLockNesting++;
    }
    OS_EXIT_CRITICAL();
}
}
```

- L3.12(1) 只有在多任务已启动（即已调用OSStart()）时，锁定调度器才有意义。
- L3.12(2) 在递增OSLockNesting之前，我们需要确保没有超过允许的嵌套级数。

调用OSSchedLock()后，您的应用程序不得进行任何会挂起当前任务执行的系统调用；也就是说，在OSLockNesting返回0之前，您的应用程序不能调用OSFlagPend()、OSMboxPend()、OSMutexPend()、OSQPend()、OSSemPend()、OSTaskSuspend(OS_PRIO_SELF)、OSTimeDly()或OSTimeDlyHMSM()，因为OSSchedLock()阻止其他任务运行，从而导致系统死锁。

当低优先级任务需要向多个邮箱、队列或信号量发布消息（参见第6章“事件控制块”），并且您不希望在所有邮箱、队列和信号量都已发布之前，由更高优先级任务接管控制权时，您可能希望禁用调度器。

### 清单3.13 解锁调度器。

```
void OSSchedUnlock (void)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif

if (OSRunning == TRUE) {
OS_ENTER_CRITICAL();
if (OSLockNesting > 0) {
OSLockNesting--;
if ((OSLockNesting == 0) && (OSIntNesting == 0)) {
OS_EXIT_CRITICAL();
OS_Sched();
} else {
OS_EXIT_CRITICAL();
}
} else {
OS_EXIT_CRITICAL();
}
}
```

- L3.13(1) 只有在多任务已启动（即已调用OSStart()）时，解锁调度器才有意义。
- L3.13(2) 我们确保OSLockNesting不是已经为0。如果是，则表明您调用OSSchedUnlock()的次数太多。换句话说，OSSchedLock()和OSSchedUnlock()的调用次数不相等。
- L3.13(3) OSLockNesting被递减。
- L3.13(4)
- L3.13(5) 我们只希望在所有嵌套函数完成后才允许调度器执行。OSSchedUnlock()是从任务中调用的，因为在调度被锁定期间，事件可能已使更高优先级任务准备好运行。

## 3.08 空闲任务

µC/OS-II始终会创建一个任务（也称为空闲任务），当没有其他任务准备运行时执行该任务。空闲任务OS_TaskIdle()始终设置为最低优先级OS_LOWEST_PRIO。空闲任务的代码如清单3.14所示。空闲任务永远不能被应用程序软件删除。

### 清单3.14 µC/OS-II空闲任务。

```
void  OS_TaskIdle (void *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif

pdata = pdata;
for (;;) {
    OS_ENTER_CRITICAL();
    OSIdleCtr++;                          (1)
    OS_EXIT_CRITICAL();
    OSTaskIdleHook();                     (2)
}
}
```

- L3.14(1) OS_TaskIdle()递增一个名为OSIdleCtr的32位计数器，统计任务（参见第3.09节“统计任务”）使用该计数器来确定应用程序软件实际消耗的CPU时间百分比。在递增操作周围会先禁用中断然后再启用中断，因为在8位和大多数16位处理器上，32位递增需要多条指令，这些指令必须受到保护，防止被更高优先级任务或ISR访问。
- L3.14(2) OS_TaskIdle()调用OSTaskIdleHook()，这是一个您可以编写的函数，用于执行几乎任何您想要的操作。您可以使用OSTaskIdleHook()来停止CPU，使其进入低功耗模式。当您的应用程序由电池供电时，此功能很有用。OS_TaskIdle()必须始终准备好运行，因此请不要从OSTaskIdleHook()中调用任何PEND函数、OSTimeDly()函数或OSTaskSuspend()。





## 3.09 统计任务

µC/OS-II 包含一个提供运行时统计信息的任务。该任务称为 OS_TaskStat()，如果你将配置常量 OS_TASK_STAT_EN（参见 OS_CFG.H）设置为 1，则由 µC/OS-II 创建。启用后，OS_TaskStat()（参见 OS_CORE.C）每秒执行一次并计算 CPU 使用率百分比。换句话说，OS_TaskStat() 告诉你应用程序占用 CPU 时间的百分比。该值存储在有符号 8 位整数变量 OSCPUUsage 中。OSCPUUsage 的分辨率为 1 个百分点。

如果你的应用程序使用统计任务，则必须在初始化期间从应用程序中创建的第一个且唯一的任务中调用 OSStatInit()（参见 OS_CORE.C）。换句话说，你的启动代码在调用 OSStart() 之前必须只创建一个任务。从这个任务中，你必须在创建其他应用程序任务之前调用 OSStatInit()。当然，你创建的单个任务可以创建其他任务，但只能在调用 OSStatInit() 之后。清单 3.15 中的伪代码显示了需要执行的操作。

### 清单 3.15 初始化统计任务。

```
void main (void)
{
    OSInit();                    /* Initialize µC/OS-II                            (1)*/
    /* Install µC/OS-II's context switch vector */
    /* Create your startup task (for sake of discussion, TaskStart())   (2)*/
    OSStart();                  /* Start multitasking                             (3)*/
}

void TaskStart (void *pdata)
{
    /* Install and initialize µC/OS-II's ticker                         (4)*/
    OSStatInit();                /* Initialize statistics task                     (5)*/
    /* Create your application task(s) */
    for (;;) {
        /* Code for TaskStart() goes here! */
    }
}
```

由于你的应用程序必须只创建一个任务 TaskStart()，因此当 main() 调用 OSStart() 时，µC/OS-II 只有三个任务需要管理：TaskStart()、OS_TaskIdle() 和 OS_TaskStat()。请注意，你不必将启动任务命名为 TaskStart() — 你可以随意命名。你的启动任务具有最高优先级，因为 µC/OS-II 在内部将空闲任务的优先级设置为 OS_LOWEST_PRIO，将统计任务的优先级设置为 OS_LOWEST_PRIO - 1。

### 图 3.9 统计任务初始化。

![](img/48effe1f78ef38c2e815fdb3029fd137_129_0.png)

- F3.9(1) 在 µC/OS-II 中必须首先调用的函数是 OSInit()，它用于初始化 µC/OS-II。
- F3.9(2) 接下来，你需要安装执行上下文切换的中断向量。请注意，在某些处理器上（特别是 Motorola 68HC11），你不需要安装向量，因为向量已经驻留在 ROM 中。
- F3.9(3) 你必须通过调用 OSTaskCreate() 或 OSTaskCreateExt() 来创建 TaskStart()。
- F3.9(4) 准备好进行多任务处理后，调用 OSStart()，它会调度 TaskStart() 执行，因为它具有最高优先级。
- F3.9(5) TaskStart() 负责初始化并启动时钟节拍。你希望在第一个执行的任务中初始化时钟节拍，因为你不希望在实际进行多任务处理之前收到时钟中断。
- F3.9(6) 接下来，TaskStart() 调用 OSStatInit()。OSStatInit() 确定如果应用程序中没有其他任务在执行，空闲计数器（OSIdleCtr）可以计数多高。运行在 333MHz 的奔腾 II 处理器会将此计数器递增到大约 15,000,000 的值。OSIdleCtr 仍远未绕过 32 位值的 4,294,967,296 限制。以处理器速度提升的速度，OSIdleCtr 溢出指日可待。如果溢出成为问题，你可以始终在 OSTaskIdleHook() 中引入一些软件延迟。因为 OS_TaskIdle() 实际上不执行任何有用代码，所以丢弃 CPU 周期是可以的。
- F3.9(7) OSStatInit() 首先调用 OSTimeDly()，使 TaskStart() 休眠两个时钟节拍。此操作是为了将 OSStatInit() 与时钟节拍同步。然后 µC/OS-II 选择下一个最高优先级且准备运行的任务，恰好是 OS_TaskStat()。
- F3.9(8) OS_TaskStat() 的代码将在后面讨论，但作为预览，OS_TaskStat() 做的第一件事是检查标志 OSStatRdy 是否设置为 FALSE，如果是，则延迟两秒钟。
- F3.9(9) 恰巧 OSStatRdy 由 OSInit() 初始化为 FALSE，因此 OS_TaskStat() 实际上会让自己休眠两秒钟。此操作会导致上下文切换到唯一准备运行的任务 OS_TaskIdle()。
- F3.9(10) CPU 将停留在 OS_TaskIdle() 中，直到 TaskStart() 的两个时钟节拍过期。
- F3.9(11)
- F3.9(12) 两个时钟节拍后，TaskStart() 在 OSStatInit() 中恢复执行，并且 OSIdleCtr 被清零。
- F3.9(13) 然后，OSStatInit() 使自身延迟一整秒。因为没有其他任务准备运行，OS_TaskIdle() 再次获得 CPU 控制权。
- F3.9(14) 在此期间，OSIdleCtr 会持续递增。
- F3.9(15) 一秒钟后，TaskStart() 恢复执行，仍在 OSStatInit() 中，并且 OSIdleCtr 在该一秒钟内达到的值被保存在 OSIdleCtrMax 中。
- F3.9(16)
- F3.9(17) OSStatInit() 将 OSStatRdy 设置为 TRUE，这允许 OS_TaskStat() 在其两秒延迟过期后执行 CPU 使用率计算。

OSStatInit() 的代码显示在清单 3.16 中。

### 清单 3.16 初始化统计任务。

```
void  OSStatInit (void)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif

OSTimeDly(2);
OS_ENTER_CRITICAL();
OSIdleCtr  = 0L;
OS_EXIT_CRITICAL();
OSTimeDly(OS_TICKS_PER_SEC);
OS_ENTER_CRITICAL();
OSIdleCtrMax = OSIdleCtr;
OSStatRdy  = TRUE;
OS_EXIT_CRITICAL();
}
```

OS_TaskStat() 的代码显示在清单 3.17 中。

### 清单 3.17 统计任务。

```
void OS_TaskStat (void *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    INT32U  run;
    INT32U  max;
    INT8S   usage;

    pdata = pdata;
    while (OSStatRdy == FALSE) {                          (1)
        OSTimeDly(2 * OS_TICKS_PER_SEC);
    }

    max = OSIdleCtrMax / 100L;                            (2)
    for (;;) {
        OS_ENTER_CRITICAL();
        OSIdleCtrRun = OSIdleCtr;                         (3)
        run        = OSIdleCtr;
        OSIdleCtr  = 0L;
        OS_EXIT_CRITICAL();
        if (max > 0L) {
            usage = (INT8S)(100L - run / max);            (4)
            if (usage >= 0) {
                OSCPUUsage = usage;
            } else {
                OSCPUUsage = 0;
            }
        } else {
            OSCPUUsage = 0;
            max        = OSIdleCtrMax / 100L;
        }

        OSTaskStatHook();                                 (5)
        OSTimeDly(OS_TICKS_PER_SEC);
    }
}
```

- L3.17(1) 我在前面的段落中已经讨论过 OS_TaskStat() 为什么必须等待标志 OSStatRdy 设置为 TRUE。该任务代码每秒执行一次，基本上确定所有应用程序任务实际消耗了多少 CPU 时间。当你开始添加应用程序代码时，空闲任务获得的处理器时间更少，OSIdleCtr 不允许计数到与没有其他任务运行时一样高的值。请记住，OSStatInit() 将此最大值保存在 OSIdleCtrMax 中。
- L3.17(3) 每秒钟，空闲计数器的值都会复制到全局变量 OSIdleCtrRun 中。因此，该变量保存了刚刚过去的一秒钟内空闲计数器的最大值。µC/OS-II 在其他任何地方都不使用此值，但你的应用程序可以监控（并可能显示）它。然后空闲计数器被重置为 0 以进行下一次测量。
- L3.17(4) CPU 使用率（方程 [3.1]）存储在变量 OSCPUUsage 中

```
[3.1]
OSCPUUsage(%) = 100 x (1 - OSIdleCtr / OSIdleCtrMax)
```

- L3.17(2) 方程 3.1 需要重写，因为由于整数运算，OSIdleCtr / OSIdleCtrMax 总是会得出 0。新方程是

```
[3.2]
OSCPUUsage(%) = (100 - 100 x OSIdleCtr / OSIdleCtrMax)
```

将 OSIdleCtr 乘以 100 限制了 OSIdleCtr 可以取的最大值，尤其是在快速处理器上。换句话说，为了防止 OSIdleCtr 的乘法溢出，OSIdleCtr 永远不能高于 42,949,672！使用快速处理器时，OSIdleCtr 达到此值的可能性很大。要纠正这个潜在问题，我们只需像方程 3.3 所示，将 OSIdleCtrMax 除以 100 即可。

```
[3.3]
OSCPUUsage(%) = (100 - OSIdleCtr / ((OSIdleCtrMax) / 100))
```

因此，局部变量 max 被预先计算为保存 OSIdleCtrMax 除以 100 的值。

- L3.17(5) 执行计算后，OS_TaskStat() 调用 OSTaskStatHook()，这是一个用户可定义的函数，允许扩展统计任务。确实，你的应用程序可以计算并显示所有任务的总执行时间、每个任务实际消耗的时间百分比等（参见第 1 章，示例 #3）。

## 3.10 µC/OS-II 下的中断

µC/OS-II 要求中断服务例程（ISR）使用汇编语言编写。但是，如果你的 C 编译器支持内联汇编语言，你可以将 ISR 代码直接放在 C 源文件中。




ISR 的伪代码如清单 3.18 所示。

### 清单 3.18 µC/OS-II 下的 ISR。

```
YourISR:
Save all CPU registers; (1)
Call OSIntEnter() or, increment OSIntNesting directly; (2)
if (OSIntNesting == 1) { (3)
  OSTCBCur->OSTCBStkPtr = SP; (4)
}
Clear interrupting device; (5)
Re-enable interrupts (optional) (6)
Execute user code to service ISR; (7)
Call OSIntExit(); (8)
Restore all CPU registers; (9)
Execute a return from interrupt instruction; (10)
```

- L3.18(1) 你的代码应将所有 CPU 寄存器保存到当前任务堆栈。请注意，在某些处理器（如摩托罗拉 68020 及更高版本）上，服务中断时使用不同的堆栈。只要在发生上下文切换时将寄存器保存到被中断任务的堆栈上，µC/OS-II 就可以与这类处理器一起工作。

- L3.18(2) µC/OS-II 需要知道你正在服务 ISR，因此你需要调用 OSIntEnter() 或递增全局变量 OSIntNesting。可以直接递增 OSIntNesting。直接递增 OSIntNesting 比调用 OSIntEnter() 要快得多，因此是首选方式。某些处理器（如摩托罗拉 68020）允许中断嵌套，即使你刚开始服务中断。对于这些处理器，ISR 的开头需要不同。我在此不讨论此问题，但你可以从 www.uCOS-II.com 下载 CPU32 移植包，了解如何处理此情况。

- L3.18(3)

- L3.18(4) 我们检查这是否是第一个中断级别，如果是，则立即将堆栈指针保存到当前任务的 OS_TCB 中。请注意，我从 µC/OS-II V2.04 开始添加了这两行代码。如果你有一个假设 µC/OS-II V2.04 或更早版本的移植包，则只需在 **所有** ISR 中添加这两行代码。

- L3.18(5) 你必须清除中断源，因为如果你决定重新启用中断，则有可能重新进入 ISR。

- L3.18(6) 如果你想允许中断嵌套，可以重新启用中断。µC/OS-II 允许你嵌套中断，因为它在 OSIntNesting 中跟踪 ISR 嵌套。

- L3.18(7) 完成上述步骤后，你可以开始服务中断设备。此部分显然特定于应用程序。

- L3.18(8) ISR 的结束由调用 OSIntExit() 标记，该函数递减中断嵌套计数器。当嵌套计数器达到 0 时，所有嵌套中断均已完成，µC/OS-II 需要确定是否有更高优先级的任务被 ISR（或任何其他嵌套 ISR）唤醒。如果有更高优先级的任务准备运行，µC/OS-II 将返回到更高优先级的任务，而不是返回到被中断的任务。

- L3.18(9) 如果被中断的任务仍然是最重要的运行任务，OSIntExit() 将返回到 ISR。

- L3.18(10) 此时，保存的寄存器将被恢复，并执行从中断返回指令。请注意，如果调度已被禁用（OSLockNesting > 0），µC/OS-II 将返回到被中断的任务。

前面的描述在图 3.10 中进一步说明。

### 图 3.10 服务中断。

![](img/48effe1f78ef38c2e815fdb3029fd137_134_0.png)

- F3.10(1) 中断已接收但未被 CPU 识别，要么是因为 µC/OS-II 或你的应用程序已禁用中断，要么是因为 CPU 尚未完成当前指令的执行。

- F3.10(2)

- F3.10(3) CPU 识别中断后，CPU 将向量（至少在大多数微处理器上）到 ISR。

- F3.10(4) 如图 3.10 所述，ISR 保存 CPU 寄存器（即 CPU 的上下文）。

- F3.10(5) 保存 CPU 寄存器后，你的 ISR 通过调用 OSIntEnter() 或递增 OSIntNesting 来通知 µC/OS-II。你还需要将堆栈指针保存到当前任务的 OS_TCB 中。

- F3.10(6) 然后执行你的 ISR 代码。你的 ISR 应该尽可能少地工作，并将大部分工作推迟到任务级别。任务通过调用 OSFlagPost()、OSMboxPost()、OSQPost()、OSQPostFront() 或 OSSemPost() 来获知 ISR。当 ISR 发生并发布时，接收任务可能正在或可能没有在事件标志、邮箱、队列或信号量上挂起。

- F3.10(7) 用户 ISR 代码完成后，你需要调用 OSIntExit()。从时序图可以看出，当没有由 ISR 就绪的更高优先级任务（HPT）时，OSIntExit() 返回到被中断任务所需的时间更短。

- F3.10(8)

- F3.10(9) 在这种情况下，CPU 寄存器随后被简单地恢复，并执行从中断返回指令。

- F3.10(10) 如果 ISR 使更高优先级的任务准备运行，那么 OSIntExit() 执行时间会更长，因为现在需要进行上下文切换。

- F3.10(11)

- F3.10(12) 新任务的寄存器被恢复，并执行从中断返回指令。

OSIntEnter() 的代码如清单 3.19 所示，OSIntExit() 的代码如清单 3.20 所示。关于 OSIntEnter() 很少需要说明。

### 清单 3.19 通知 µC/OS-II 开始 ISR。

```
void OSIntEnter (void)
{
    if (OSRunning == TRUE) {
        if (OSIntNesting < 255) {
            OSIntNesting++;
        }
    }
}
```

### 清单 3.20 通知 µC/OS-II 退出 ISR。

```
void OSIntExit (void)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
OS_ENTER_CRITICAL();
if (OSRunning == TRUE) {
    if (OSIntNesting > 0) {
        OSIntNesting--;
    }
    if ((OSIntNesting == 0) && (OSLockNesting == 0)) {
        OSIntExitY = OSUnMapTbl[OSRdyGrp];
        OSPrioHighRdy = (INT8U)((OSIntExitY << 3)
        + OSUnMapTbl[OSRdyTbl[OSIntExitY]]);
        if (OSPrioHighRdy != OSPrioCur) {
            OSTCBHighRdy = OSTCBPrioTbl[OSPrioHighRdy];
            OSCtxSwCtr++;
            OSIntCtxSw();
        }
    }
}
OS_EXIT_CRITICAL();
}
```

OSIntExit() 与 OS_Sched() 奇异地相似，除了三个不同之处：

- L3.20(1) 中断嵌套计数器在 OSIntExit() 中递减，当中断嵌套计数器和锁嵌套计数器（OSLockNesting）均为 0 时，会发生重新调度。

- L3.20(2) OSRdyTbl[] 所需的 Y 索引存储在全局变量 OSIntExitY 中，因为在 µC/OS-II V2.51 之前，OSIntCtxSw() 需要考虑局部变量和返回地址。从 µC/OS-II V2.51 开始，OSIntCtxSw() 不再需要考虑这些。但是，我决定将 OSIntExitY 保留为全局变量，以便与以前的移植包保持向后兼容。

- L3.20(3) 如果需要上下文切换，OSIntExit() 调用 OSIntCtxSw() 而不是 OS_TASK_SW()，就像在 OS_Sched() 中所做的那样。

你需要调用 OSIntCtxSw() 而不是 OS_TASK_SW()，因为 ISR 已经将 CPU 寄存器保存到被中断任务上，因此不应再次保存。关于 OSIntCtxSw() 的实现细节在第 13 章“移植 µC/OS-II”中提供。

某些处理器（如摩托罗拉 68HC11）要求你隐式重新启用中断以允许嵌套。此过程可以为你所用。确实，如果你的 ISR 需要快速服务且不需要通知任务其自身，则不需要调用 OSIntEnter()（或递增 OSIntNesting）或 OSIntExit()，只要你不在 ISR 内启用中断即可。清单 3.21 中的伪代码显示了这种情况。在这种情况下，任务和此 ISR 之间唯一的通信方式是通过全局变量。

### 清单 3.21 摩托罗拉 68HC11 上的 ISR。

```
M68HC11_ISR: /* Fast ISR, MUST NOT enable interrupts */
All register saved automatically by the CPU;
Execute user code to service the interrupt;
Execute a return from interrupt instruction;
```

## 3.11 时钟滴答

µC/OS-II 要求你提供一个周期性时间源来跟踪时间延迟和超时。滴答每秒应发生 10 到 100 次，即赫兹。滴答率越快，µC/OS-II 对系统施加的开销就越大。时钟滴答的实际频率取决于你的应用程序所需的滴答分辨率。你可以通过专用硬件定时器或从交流电源线（50/60Hz）信号生成中断来获取滴答源。

你必须在多任务启动后启用滴答中断，即在调用 OSStart() 之后。换句话说，你应该在调用 OSStart() 后执行的第一个任务中初始化滴答中断。一个常见的错误是在 OSInit() 之后和 OSStart() 之前启用滴答中断，如清单 3.22 所示。潜在地，在 µC/OS-II 启动第一个任务之前可能会服务滴答中断。此时，µC/OS-II 处于未知状态，因此你的应用程序会崩溃。

### 清单 3.22 启动滴答的错误方式。

```
void main(void)
{
   .
   .
   OSInit(); /* Initialize µC/OS-II */
   .
   .
   /* Application initialization code ... */
   /* ... Create at least one task by calling OSTaskCreate() */
   .
   .
   Enable TICKER interrupts; /* DO NOT DO THIS HERE!!! */
   .
   .
   OSStart(); /* Start multitasking */
}
```

µC/OS-II 时钟滴答通过从滴答 ISR 调用 OSTimeTick() 来服务。OSTimeTick() 跟踪所有任务定时器和超时。滴答 ISR 遵循第 3.10 节“µC/OS-II 下的中断”中描述的所有规则。滴答 ISR 的伪代码如清单 3.23 所示。此代码必须用汇编语言编写，因为你无法直接从 C 访问 CPU 寄存器。由于始终需要滴答 ISR，因此它通常随移植包一起提供。




### Listing 3.23 时钟滴答 ISR 的伪代码。

```c
void OSTickISR(void)
{
    Save processor registers;
    Call OSIntEnter() or increment OSIntNesting;
    if (OSIntNesting == 1) {
        OSTCBCur->OSTCBStkPtr = SP;
    }
    Call OSTimeTick();
    Clear interrupting device;
    Re-enable interrupts (optional);
    Call OSIntExit();
    Restore processor registers;
    Execute a return from interrupt instruction;
}
```

OSTimeTick() 的代码如 Listing 3.24 所示。

### Listing 3.24 服务一个时钟滴答，OSTimeTick()。

```c
void OSTimeTick (void)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_TCB    *ptcb;

    OSTimeTickHook();
                                    (1)
#if OS_TIME_GET_SET_EN > 0
    OS_ENTER_CRITICAL();
    OSTime++;
                                    (2)
    OS_EXIT_CRITICAL();
#endif
    if (OSRunning == TRUE) {
        ptcb = OSTCBList;
                                    (3)
        while (ptcb->OSTCBPrio != OS_IDLE_PRIO) {
                                    (4)
            OS_ENTER_CRITICAL();
            if (ptcb->OSTCBDly != 0) {
                if (--ptcb->OSTCBDly == 0) {
                    if ((ptcb->OSTCBStat & OS_STAT_SUSPEND) == 0x00) {
                                    (5)
                        OSRdyGrp |= ptcb->OSTCBBitY;
                                    (6)
                        OSRdyTbl[ptcb->OSTCBY] |= ptcb->OSTCBBitX;
                    } else {
                        ptcb->OSTCBDly = 1;
                    }
                }
            }
            OS_EXIT_CRITICAL();
            ptcb = ptcb->OSTCBNext;
        }
    }
}
```

- L3.24(1) OSTimeTick() 首先调用用户可定义的函数 OSTimeTickHook()，可用于扩展 OSTimeTick() 的功能。我决定先调用 OSTimeTickHook()，以便让您的应用程序在时钟滴答被服务后立即有机会执行某些操作，因为您可能有一些时间关键的工作要做。OSTimeTick() 完成的大部分工作基本上是为每个 OS_TCB 递减 .OSTCBDly 字段（如果它非零）。

- L3.24(2) OSTimeTick() 还会在名为 OSTime 的无符号 32 位变量中累加上电以来的时钟滴答数。请注意，我在递增 OSTime 之前禁用中断，因为在某些处理器上，32 位递增可能需要使用多条 CPU 指令来完成。

- L3.24(3)

- L3.24(4) OSTimeTick() 从 OSTCBList 开始跟随 OS_TCB 链，直到到达空闲任务。

- L3.24(6) 当任务的 OS_TCB 的 .OSTCBDly 字段递减到 0 时，该任务被设置为可运行状态。

- L3.24(5) 但是，如果任务已被 OSTaskSuspend() 显式挂起，则该任务不会被设置为就绪。

OSTimeTick() 的执行时间与应用程序中创建的任务数量成正比；但是，执行时间仍然非常确定。

如果您不希望 ISR 比必须的更长，OSTimeTick() 可以在任务级别调用，如 Listing 3.25 所示。为此，创建一个优先级高于所有其他应用程序任务的任务。时钟滴答 ISR 需要使用信号量或消息邮箱来向该高优先级任务发送信号。

### Listing 3.25 服务一个时钟滴答，TickTask()。

```c
void TickTask (void *pdata)
{
    pdata = pdata;
    for (;;) {
        OSMboxPend(...); /* Wait for signal from Tick ISR */
        OSTimeTick();
        OS_Sched();
    }
}
```

您显然需要创建一个邮箱（内容初始化为 NULL），用于向任务发送信号，指示已发生时钟中断（Listing 3.26）。

### Listing 3.26 服务一个时钟滴答，OSTickISR()。

```c
void OSTickISR(void)
{
    Save processor registers;
    Call OSIntEnter() or increment OSIntNesting;
    if (OSIntNesting == 1) {
        OSTCBCur->OSTCBStkPtr = SP;
    }

    Post a 'dummy' message (e.g. (void *)1) to the tick mailbox;

    Call OSIntExit();
    Restore processor registers;
    Execute a return from interrupt instruction;
}
```

## 3.12 µC/OS-II 初始化

µC/OS-II 的一个要求是，在调用 µC/OS-II 的任何其他服务之前，您必须调用 OSInit()。OSInit() 初始化所有 µC/OS-II 变量和数据结构（参见 OS_CORE.C）。OSInit() 创建空闲任务 OS_TaskIdle()，该任务始终处于可运行状态。OS_TaskIdle() 的优先级始终设置为 OS_LOWEST_PRIO。如果 OS_TASK_STAT_EN 和 OS_TASK_CREATE_EXT_EN（参见 OS_CFG.H）均设置为 1，OSInit() 还会创建统计任务 OS_TaskStat() 并使其处于可运行状态。OS_TaskStat() 的优先级始终设置为 OS_LOWEST_PRIO-1。

图 3.11 显示了调用 OSInit() 后某些 µC/OS-II 变量和数据结构之间的关系。该插图假设 OS_CFG.H 中的以下 #define 常量设置如下：

- OS_TASK_STAT_EN 设置为 1，
- OS_FLAG_EN 设置为 1，
- OS_LOWEST_PRIO 设置为 63，以及
- OS_MAX_TASKS 设置为 62。

### Figure 3.11 调用 OSInit() 后的变量和数据结构。

- OSPrioCur = 0
- OSPrioHighRdy = 0
- OSTCBCur = NULL
- OSTCBHighRdy = NULL
- OSTime = 0
- OSIntNesting = 0
- OSLockNesting = 0
- OSCtxSwCtr = 0
- OSTaskCtr = 2
- OSRunning = FALSE
- OSCPUUsage = 0
- OSIdleCtrMax = 0L
- OSIdleCtrRun = 0L
- OSIdleCtr = 0L
- OSStatRdy = FALSE
- OSIntExitY = 0

OSRdyGrp
OSRdyTbl[]
(4)
(4)

OSTCBPrioTbl[]
[0]
[1]
[2]
[3]
...
[OS_LOWEST_PRIO]
[OS_LOWEST_PRIO-1]

OS_TCB
of
OS_TaskStat()
OSTCBStkPtr = NULL
OSTCBExtPtr = NULL
OSTCBStkBottom
OSTCBStkSize = stk_size
OSTCBOpt = OS_TASK_OPT_STK_CHK | OS_TASK_OPT_STK_CLR
OSTCBId = OS_LOWEST_PRIO-1
OSTCBNext
OSTCBPrev
OSTCBEventPtr = NULL
OSTCBMsg = NULL
OSTCBFlagNode = NULL
OSTCBFlagsRdy = 0
OSTCBDly = 0
OSTCBStat = OS_STAT_RDY
OSTCBPrio = OS_LOWEST_PRIO-1
OSTCBX = 6
OSTCBY = 7
OSTCBBitX = 0x40
OSTCBBitY = 0x80
OSTCBDelReq = FALSE

OS_TCB
of
OS_TaskIdle()
OSTCBStkPtr = NULL
OSTCBExtPtr = NULL
OSTCBStkBottom
OSTCBStkSize = stk_size
OSTCBOpt = OS_TASK_OPT_STK_CHK | OS_TASK_OPT_STK_CLR
OSTCBId = OS_LOWEST_PRIO
OSTCBNext
OSTCBPrev
OSTCBEventPtr = NULL
OSTCBMsg = NULL
OSTCBFlagNode = NULL
OSTCBFlagsRdy = 0
OSTCBDly = 0
OSTCBStat = OS_STAT_RDY
OSTCBPrio = OS_LOWEST_PRIO
OSTCBX = 7
OSTCBY = 7
OSTCBBitX = 0x80
OSTCBBitY = 0x80
OSTCBDelReq = FALSE

任务堆栈

任务堆栈

- F3.11(1) 请注意，OS_TaskIdle() 和 OS_TaskStat() 的任务控制块（OS_TCB）在双向链表中链接在一起。
- F3.11(2) OSTCBList 指向该链表的开头。创建任务时，它始终被放置在列表的开头。换句话说，OSTCBList 始终指向最后创建的任务的 OS_TCB。
- F3.11(3) 双向链表的两端都指向 NULL（即 0）。
- F3.11(4) 因为两个任务都处于可运行状态，所以它们在 OSRdyTbl[] 中的相应位被设置为 1。此外，因为两个任务的位都在 OSRdyTbl[] 的同一行中，所以 OSRdyGrp 中只有一个位被设置为 1。

µC/OS-II 还初始化五个空闲数据结构池，如图 3.12 所示。每个池都是一个单向链表，允许 µC/OS-II 快速从池中获取和归还元素。

### Figure 3.12 空闲池。

![](img/48effe1f78ef38c2e815fdb3029fd137_142_0.png)

调用 OSInit() 后，OS_TCB 池包含 OS_MAX_TASKS 个条目。OS_EVENT 池包含 OS_MAX_EVENTS 个条目，OS_Q 池包含 OS_MAX_QS 个条目，OS_FLAG_GRP 池包含 OS_MAX_FLAGS 个条目，最后，OS_MEM 池包含 OS_MAX_MEM_PART 个条目。每个空闲池都以 NULL 指针终止以指示结束。当然，如果任何列表指针指向 NULL，则池为空。您在 OS_CFG.H 中定义这些池的大小。

## 3.13 启动 µC/OS-II

您通过调用 OSStart() 来启动多任务。但是，在启动 µC/OS-II 之前，您必须至少创建一个应用程序任务，如 Listing 3.27 所示。

### Listing 3.27 初始化和启动 µC/OS-II。

```c
void main (void)
{
    OSInit();    /* Initialize uC/OS-II */    */
    .
    .
    Create at least 1 task using either OSTaskCreate() or OSTaskCreateExt();
    .
    .
    OSStart();    /* Start multitasking!  OSStart() will not return */
}
```

OSStart() 的代码如 Listing 3.28 所示。

### Listing 3.28 启动多任务。

```c
void OSStart (void)
{
    INT8U y;
    INT8U x;

    if (OSRunning == FALSE) {
        y        = OSUnMapTbl[OSRdyGrp];
        x        = OSUnMapTbl[OSRdyTbl[y]];
        OSPrioHighRdy = (INT8U)((y << 3) + x);
        OSPrioCur   = OSPrioHighRdy;
        OSTCBHighRdy = OSTCBPrioTbl[OSPrioHighRdy];    (1)
        OSTCBCur    = OSTCBHighRdy;
        OSStartHighRdy();                                (2)
    }
}
```

- L3.28(1) 调用时，OSStart() 从就绪列表中查找您创建的最高优先级任务的 OS_TCB。

- L3.28(2) 然后，OSStart() 调用 OSStartHighRdy()，该函数位于所使用处理器的 OS_CPU_A.ASM 中（参见第 13 章，“移植 µC/OS-II”）。基本上，OSStartHighRdy() 通过从任务堆栈中弹出 CPU 寄存器来恢复它们，然后执行返回



来自中断指令，它强制 CPU 执行你的任务代码。请注意 OSSStartHighRdy() 永远不会返回到 OSSStart()。

图 3.13 显示了多任务启动后变量和数据结构的内容。这里，我假设你创建的任务优先级为 6。请注意 OSTaskCtr 表示已创建三个任务：OSRunning 被设置为 TRUE，表示多任务已启动；OSPrioCur 和 OSPrioHighRdy 包含你的应用程序任务的优先级；OSTCBCur 和 OSTCBHighRdy 都指向你的任务的 OS_TCB。

### 图 3.13 调用 OSSStart() 后的变量和数据结构。

![](img/48effe1f78ef38c2e815fdb3029fd137_144_0.png)

## 3.14 获取当前 µC/OS-II 版本

你可以通过调用 OSVersion()（清单 3.29）从你的应用程序中获取当前的 µC/OS-II 版本。OSVersion() 返回版本号乘以 100。换句话说，µC/OS-II 版本 2.52 将作为 252 返回。

### 清单 3.29 获取当前 µC/OS-II 版本。

```
INT16U OSVersion (void)
{
    return (OS_VERSION);
}
```

要了解 µC/OS-II 的最新版本以及如何获取升级，你应该查看官方 µC/OS-II 网站 http://www.uCOS-II.com。

# 任务管理

在上一章中，我指出任务要么是一个无限循环函数，要么是在执行完毕后删除自身的函数。请注意，任务代码并未被实际删除——µC/OS-II 仅不再了解该任务，因此该代码不会运行。任务看起来就像任何其他 C 函数，包含返回类型和一个参数，但任务绝不能返回。任务的返回类型必须始终声明为 void。本章中描述的函数位于文件 OS_TASK.C 中。任务必须具有以下两种结构之一：

```
void YourTask (void *pdata)
{
    for (;;) {
        /* USER CODE */
        Call one of uC/OS-II's services:
        OSFlagPend();
        OSMboxPend();
        OSMutexPend();
        OSQPend();
        OSSemPend();
        OSTaskSuspend(OS_PRIO_SELF);
        OSTimeDly();
        OSTimeDlyHMSM();
        /* USER CODE */
    }
}
or

void YourTask (void *pdata)
{
    /* USER CODE */
    OSTaskDel(OS_PRIO_SELF);
}
```

本章描述了允许你的应用程序创建任务、删除任务、更改任务优先级、挂起和恢复任务以及获取任务信息的服务。

µC/OS-II 最多可管理 64 个任务，尽管我建议保留四个最高优先级任务和四个最低优先级任务，以供 µC/OS-II 未来使用。然而，目前 µC/OS-II 实际只使用两个优先级，即 OS_LOWEST_PRIO 和 OS_LOWEST_PRIO-1（参见 OS_CFG.H）。这样就留给你最多 56 个应用程序任务。优先级值越低，任务的优先级越高。在当前版本的 µC/OS-II 中，任务优先级号也用作任务标识符。

## 4.00 创建任务，OSTaskCreate()

为了让 µC/OS-II 管理你的任务，你必须创建它。你通过将任务地址和其他参数传递给两个函数之一：OSTaskCreate() 或 OSTaskCreateExt() 来创建任务。OSTaskCreate() 与 µC/OS 向后兼容，而 OSTaskCreateExt() 是 OSTaskCreate() 的扩展版本，提供了额外功能。可以使用任一函数创建任务。任务可以在多任务启动之前或由另一个任务创建。在启动多任务之前（即在调用 OSStart() 之前），你必须至少创建一个任务。ISR 不能创建任务。

OSTaskCreate() 的代码如清单 4.1 所示。可以看出，OSTaskCreate() 需要四个参数：task 是指向任务代码的指针，pdata 是指向在任务开始执行时传递给你的任务的参数的指针，ptos 是指向分配给任务的栈顶的指针（参见第 4.02 节，“任务栈”），prio 是所需的任务优先级。

### 清单 4.1 OSTaskCreate()。

```
INT8U OSTaskCreate (void (*task)(void *pd), void *pdata, OS_STK *ptos, INT8U prio)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif
void *psp;
INT8U err;

#if OS_ARG_CHK_EN > 0
if (prio > OS_LOWEST_PRIO) {
return (OS_PRIO_INVALID);
}
#endif

OS_ENTER_CRITICAL();
if (OSTCBPrioTbl[prio] == (OS_TCB *)0) {
OSTCBPrioTbl[prio] = (OS_TCB *)1;
OS_EXIT_CRITICAL();
psp = (void *)OSTaskStkInit(task, pdata, ptos, 0);
err = OS_TCBInit(prio, psp, (void *)0, 0, 0, (void *)0, 0);
if (err == OS_NO_ERR) {
    OS_ENTER_CRITICAL();
    OSTaskCtr++;
    OS_EXIT_CRITICAL();
    if (OSRunning == TRUE) {
        OS_Sched();
    }
} else {
    OS_ENTER_CRITICAL();
    OSTCBPrioTbl[prio] = (OS_TCB *)0;
    OS_EXIT_CRITICAL();
}
return (err);
OS_EXIT_CRITICAL();
return (OS_PRIO_EXIST);
}
```

- L4.1(1) 如果配置常量 OS_ARG_CHK_EN（参见文件 OS_CFG.H）设置为 1，OSTaskCreate() 会检查任务优先级是否有效。任务优先级必须是 0 到 OS_LOWEST_PRIO 之间的数字（包含两端）。请注意，OS_LOWEST_PRIO 由 µC/OS-II 的空闲任务保留。不用担心，你的应用程序不能调用 OSTaskCreate() 在优先级 OS_LOWEST_PRIO 处创建任务，因为该优先级已由 OSInit() 为空闲任务“保留”。如果你尝试这样做，OSTaskCreate() 将返回 OS_PRIO_EXIST。

- L4.1(2) 接下来，OSTaskCreate() 确保所需优先级处尚未创建任务。在 µC/OS-II 中，所有任务必须具有唯一的优先级。

- L4.1(3) 如果所需优先级是空闲的，µC/OS-II 通过在 OSTCBPrioTbl[] 中放置一个非 NULL 指针来保留该优先级。

- L4.1(4) 这允许 OSTaskCreate() 在函数为任务设置其余数据结构时重新启用中断，因为此时没有其他并发对 OSTaskCreate() 的调用可以使用此优先级。

- L4.1(5) 然后，OSTaskCreate() 调用 OSTaskStkInit()，该函数负责设置任务栈。该函数与处理器相关，位于 OS_CPU_C.C 中。有关实现 OSTaskStkInit() 的详细信息，请参阅第 13 章，“移植 µC/OS-II”。如果你已经为打算使用的处理器拥有 µC/OS-II 的移植版本，则无需关心实现细节。OSTaskStkInit() 返回新的栈顶（psp），它将保存在任务的 OS_TCB 中。你应该注意，传递给 OSTaskStkInit() 的第四个参数（opt）设置为 0。但是，与 OSTaskCreateExt() 不同，OSTaskCreate() 不支持选项，因此没有可传递给 OSTaskStkInit() 的选项。µC/OS-II 支持栈从高内存向低内存增长或从低内存向高内存增长的处理器。当你调用 OSTaskCreate() 时，必须知道栈的增长方向（参见你正在使用的处理器的 OS_CPU.H 中的 OS_STACK_GROWTH），因为你必须将任务的栈顶传递给 OSTaskCreate()，它可以是栈的最低或最高内存位置。

- L4.1(6) OSTaskStkInit() 完成栈设置后，OSTaskCreate() 调用 OS_TCBInit() 从空闲 OS_TCB 池中获取并初始化一个 OS_TCB。OS_TCBInit() 的代码在第 3.03 节“任务控制块（OS_TCB）”中有所描述，位于 OS_CORE.C 而非 OS_TASK.C 中。

- L4.1(7)

- L4.1(8) 从 OS_TCBInit() 返回后，OSTaskCreate() 检查返回码，并在成功时递增 OSTaskCtr，用于跟踪已创建的任务数量。

- L4.1(9)

- L4.1(10) 最后，如果 OSTaskCreate() 从任务中调用（即 OSRunning 设置为 TRUE），则会调用调度器来确定创建的任务是否比其创建者具有更高的优先级。创建更高优先级的任务会导致上下文切换到新任务。如果在多任务启动之前创建了任务（即你尚未调用 OSStart()），则不会调用调度器。

- L4.1(11) 如果 OS_TCBInit() 失败，则通过将 OSTCBPrioTbl[prio] 中的条目设置为 0 来释放优先级。

## 4.01 创建任务，OSTaskCreateExt()

使用 OSTaskCreateExt() 创建任务提供了更多灵活性，但代价是额外的开销。OSTaskCreateExt() 的代码如清单 4.2 所示。

可以看出，OSTaskCreateExt() 需要九个参数！前四个参数（task、pdata、ptos 和 prio）与 OSTaskCreate() 中的完全相同，且顺序一致。我这样创建函数是为了让你更容易将代码迁移到使用 OSTaskCreateExt()。

- **id** 为正在创建的任务建立一个唯一标识符。此参数是为未来扩展而添加的，否则未被 µC/OS-II 使用。此标识符允许我将 µC/OS-II 扩展到其 64 个任务的限制之外。目前，只需将任务的 ID 设置为与任务的优先级相同的值即可。

- **pbos** 是指向任务栈底的指针。此参数用于执行栈检查。

- **stk_size** 指定以元素数量为单位的栈大小。例如，如果栈项宽四个字节，则 stk_size 为 1000 表示栈有 4,000 字节。同样，此参数用于栈检查。

- **pext** 是指向用户提供的数据区域的指针，可用于扩展任务的 OS_TCB。例如，你可以为任务添加名称（参见第 1 章中的示例 #3）、上下文切换期间浮点寄存器内容的存储（参见第 1 章中的示例 #4）、用于在上下文切换期间触发示波器的端口地址等。

- **opt** 指定传递给 OSTaskCreateExt() 的选项。此参数指定是否允许栈检查、是否清除栈、任务是否执行浮点运算等。uCOS_II.H 包含可用选项列表（OS_TASK_OPT_STK_CHK、OS_TASK_OPT_STK_CLR、



和 OS_TASK_OPT_SAVE_FP)。每个选项由一位组成。当该位置位时选中该选项（只需对上述 OS_TASK_OPT_??? 常数执行 OR 操作）。

### 列表 4.2 OSTaskCreateExt().

```c
INT8U  OSTaskCreateExt (void  (*task)(void *pd),
                         void  *pdata,
                         OS_STK *ptos,
                         INT8U  prio,
                         INT16U id,
                         OS_STK *pbos,
                         INT32U stk_size,
                         void  *pext,
                         INT16U opt)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_STK     *psp;
    INT8U      err;

#if OS_ARG_CHK_EN > 0
    if (prio > OS_LOWEST_PRIO) {                                 (1)
        return (OS_PRIO_INVALID);
    }
#endif
    OS_ENTER_CRITICAL();
    if (OSTCBPrioTbl[prio] == (OS_TCB *)0) {                     (2)
        OSTCBPrioTbl[prio] = (OS_TCB *)1;                        (3)
        OS_EXIT_CRITICAL();                                      (4)
    }
    if (((opt & OS_TASK_OPT_STK_CHK) != 0x0000) ||               (5)
        ((opt & OS_TASK_OPT_STK_CLR) != 0x0000)) {
    #if OS_STK_GROWTH == 1
        (void)memset(pbos, 0, stk_size * sizeof(OS_STK));
    #else
        (void)memset(ptos, 0, stk_size * sizeof(OS_STK));
    #endif
    }
}
psp = (OS_STK *)OSTaskStkInit(task, pdata, ptos, opt);   (6)
err = OS_TCBInit(prio, psp, pbos, id, stk_size, pext, opt);   (7)
if (err == OS_NO_ERR) {
    OS_ENTER_CRITICAL();   (9)
    OSTaskCtr++;
    OS_EXIT_CRITICAL();
    if (OSRunning == TRUE) {
        OS_Sched();   (11)
    }
} else {
    OS_ENTER_CRITICAL();
    OSTCBPrioTbl[prio] = (OS_TCB *)0;
    OS_EXIT_CRITICAL();
}
return (err);
}
OS_EXIT_CRITICAL();
return (OS_PRIO_EXIST);
}
```

- L4.2(1) OSTaskCreateExt() 首先检查任务优先级是否有效。任务的优先级必须是 0 到 OS_LOWEST_PRIO 之间的数字（包含两端）。请再次注意，OS_LOWEST_PRIO 被 µC/OS-II 的空闲任务保留。您的应用程序不能调用 OSTaskCreateExt() 并在优先级 OS_LOWEST_PRIO 处创建任务，因为该优先级已由 OSInit() 为空闲任务“保留”。如果您尝试这样做，OSTaskCreateExt() 将返回 OS_PRIO_EXIST。

- L4.2(2) 接下来，OSTaskCreateExt() 确保所需优先级处尚未创建任务。在 µC/OS-II 中，所有任务必须具有唯一优先级。

- L4.2(3) 如果所需优先级空闲，则 µC/OS-II 通过在 OSTCBPrioTbl[] 中放置一个非 NULL 指针来保留该优先级。

- L4.2(4) 这使得 OSTaskCreateExt() 在为任务设置其余数据结构的同时可以重新启用中断。

- L4.2(5) 要对任务执行栈检查（参见第 4.03 节“栈检查，OSTaskStkChk()”，第 125 页），必须在 opt 参数中设置 OS_TASK_OPT_STK_CHK 标志。此外，栈检查要求在创建任务时栈包含零（即已清零）。要指定任务在创建时被清零，请在 opt 参数中设置 OS_TASK_OPT_STK_CLR。当这两个标志都设置时，OSTaskCreateExt() 会清除栈。请注意，我使用了 memset()，因为它是 ANSI 标准函数，编译器厂商应对其进行优化。

- L4.2(6) OSTaskCreateExt() 随后调用 OSTaskStkInit()，该函数负责设置任务栈。此函数与处理器相关，位于 OS_CPU_C.C 中。有关实现 OSTaskStkInit() 的详细信息，请参阅第 13 章“移植 µC/OS-II”。如果您已为打算使用的处理器拥有 µC/OS-II 的移植版本，则无需关心实现细节。OSTaskStkInit() 返回新的栈顶（psp），该值将保存在任务的 OS_TCB 中。µC/OS-II 支持栈向高内存或低内存方向增长的处理器（参见第 4.02 节）。调用 OSTaskCreateExt() 时，您必须了解栈的增长方向（参见您使用的处理器的 OS_CPU.H），因为必须将任务的栈顶传递给 OSTaskCreateExt()，栈顶可以是栈的最低内存位置（当 OS_STK_GROWTH 为 0 时）或栈的最高内存位置（当 OS_STK_GROWTH 为 1 时）。

- L4.2(8)

- L4.2(9) 从 OS_TCBInit() 返回后，OSTaskCreateExt() 检查返回码，并在成功时递增 OSTaskCtr，用于跟踪已创建任务的数量。

- L4.2(12) 如果 OS_TCBInit() 失败，则通过将 OSTCBPrioTbl[prio] 中的条目设置为 0 来释放优先级。

- L4.2(10)

- L4.2(11) 最后，如果在多任务已启动（即 OSRunning 设置为 TRUE）后调用 OSTaskCreateExt()，则会调用调度器来确定创建的任务是否比其创建者具有更高的优先级。创建更高优先级的任务会导致上下文切换到新任务。如果在多任务启动前创建了任务 [即您尚未调用 OSStart()]，则不会调用调度器。

## 4.02 任务栈

每个任务必须拥有自己的栈空间。栈必须声明为 OS_STK 类型，并且必须由连续的内存位置组成。您可以在编译时静态分配栈空间，也可以在运行时动态分配。列表 4.3 和 4.4 显示了静态栈声明。任何声明都必须在函数外部进行。

### 列表 4.3 静态栈。

```c
static OS_STK MyTaskStack[stack_size];
```

或

### 列表 4.4 静态栈。

```c
OS_STK MyTaskStack[stack_size];
```

您可以使用 C 编译器的 malloc() 函数动态分配栈空间，如列表 4.5 所示。但是，必须小心碎片化。具体来说，如果创建和删除任务，内存分配器可能无法为您的任务返回栈，因为堆最终会变得碎片化。

### 列表 4.5 使用 malloc() 为任务分配栈空间。

```c
OS_STK *pstk;

pstk = (OS_STK *)malloc(stack_size);
if (pstk != (OS_STK *)0) {      /* Make sure malloc() has enough space */
    Create the task;
}
```

### 图 4.1 碎片化。

![](img/48effe1f78ef38c2e815fdb3029fd137_153_0.png)

- F4.1(1) 图 4.1 说明了一个包含 3KB 可用内存的堆，可以使用 malloc() 进行分配。为便于讨论，您创建了三个任务（任务 A、B 和 C），每个任务需要 1KB。

- F4.1(2) 假设第一个 1KB 分配给任务 A，第二个分配给任务 B，第三个分配给任务 C。

- F4.1(3) 随后，您的应用程序删除任务 A 和任务 C，并使用 free() 将内存归还给堆。您的堆现在有 2KB 的空闲内存，但内存不连续，这意味着您无法创建另一个需要 2 KB 的任务（即任务 D），因为您的堆已碎片化。但是，如果您从不删除任务，则使用 malloc() 完全可以接受。

由于 µC/OS-II 支持栈向高内存或低内存方向增长的处理器，因此在调用 OSTaskCreate() 或 OSTaskCreateExt() 时，您必须了解栈的增长方向，因为需要将任务的栈顶传递给这些函数。当 OS_CPU.H 中 OS_STK_GROWTH 设置为 0 时，需要将栈的最低内存位置传递给任务创建函数，如列表 4.6 所示。

### 列表 4.6 栈从低内存向高内存增长。

```c
OS_STK TaskStk[TASK_STK_SIZE];

OSTaskCreate(task, pdata, &TaskStk[0], prio);
```

当 OS_CPU.H 中 OS_STK_GROWTH 设置为 1 时，需要将栈的最高内存位置传递给任务创建函数，如列表 4.7 所示。

### 列表 4.7 栈从高内存向低内存增长。

```c
OS_STK TaskStk[TASK_STK_SIZE];

OSTaskCreate(task, pdata, &TaskStk[TASK_STK_SIZE-1], prio);
```

此要求影响代码可移植性。如果需要将代码从支持向下增长栈的处理器架构移植到支持向上增长栈的架构，可能需要使代码同时处理两种情况。具体来说，列表 4.6 和 4.7 已重写，如列表 4.8 所示。

### 列表 4.8 支持向两个方向增长的栈。

```c
OS_STK TaskStk[TASK_STK_SIZE];

#if OS_STK_GROWTH == 0
   OSTaskCreate(task, pdata, &TaskStk[0], prio);
#else
   OSTaskCreate(task, pdata, &TaskStk[TASK_STK_SIZE-1], prio);
#endif
```

您的任务所需的栈大小取决于应用程序。但是，在确定栈大小时，必须考虑任务调用的所有函数的嵌套、所有被调用函数分配的局部变量数量，以及所有嵌套中断服务例程的栈需求。此外，栈必须能够存储所有 CPU 寄存器。

## 4.03 栈检查，OSTaskStkChk()

有时有必要确定任务实际使用了多少栈空间。栈检查允许您通过不过度分配栈空间来减少应用程序代码所需的 RAM 量。µC/OS-II 提供 OSTaskStkChk()，为您提供此宝贵信息。

要使用 µC/OS-II 的栈检查功能，必须执行以下操作：

- 在 OS_CFG.H 中将 OS_TASK_CREATE_EXT 设置为 1。

- 使用 OSTaskCreateExt() 创建任务，并为任务分配比您认为实际需要的大得多的空间。您可以从任何任务为任何任务调用 OSTaskStkChk()。

- 将 OSTaskCreateExt() 中的 opt 参数设置为 OS_TASK_OPT_STK_CHK + OS_TASK_OPT_STK_CLR。请注意，如果启动代码清除了所有 RAM，并且在创建任务后从不删除任务，则无需设置 OS_TASK_OPT_STK_CLR 选项。不设置该选项可缩短 OSTaskCreateExt() 的执行时间。





- 从任务中调用 OSTaskStkChk()，指定要检查的任务优先级。您可以查询任何任务堆栈，而不仅仅是运行中的任务。

### 图 4.2 堆栈检查。

![](img/48effe1f78ef38c2e815fdb3029fd137_155_0.png)

- F4.2(1) 在图 4.2 中，我假设堆栈从高内存向低内存增长（即 OS_STK_GROWTH 设置为 1），但以下讨论同样适用于向相反方向增长的堆栈。µC/OS-II 通过查看堆栈本身的内容来确定堆栈增长方向。堆栈检查是按需执行的，而不是连续执行。

- F4.2(2) 要执行堆栈检查，µC/OS-II 要求在创建任务时将堆栈填充为零。

- F4.2(4) 此外，µC/OS-II 需要知道栈底（BOS）的位置以及分配给任务的堆栈大小。这两个值在创建任务时存储在任务的 OS_TCB 中，但前提是任务是使用 OSTaskCreateExt() 创建的。

- F4.2(5) OSTaskStkChk() 通过从堆栈底部开始并计算堆栈中零值条目的数量，直到找到非零值为止，来计算可用堆栈空间的大小。请注意，堆栈条目是使用堆栈的数据类型进行检查的（请参阅 OS_CPU.H 中的 OS_STK）。换句话说，如果堆栈条目宽度为 32 位，则零值比较是使用 32 位进行的。

- F4.2(8) 已使用的堆栈空间大小是通过从 OSTaskCreateExt() 中指定的堆栈大小减去零值条目的数量来获得的。OSTaskStkChk() 实际上将空闲字节数和已用字节数放入类型为 OS_STK_DATA 的数据结构中（请参阅 uCOS_II.H）。

- F4.2(7) 请注意，在任何给定时间，被检查任务的堆栈指针可能指向初始栈顶（TOS）和最深堆栈增长之间的某个位置。

- F4.2(5) 另外，每次调用 OSTaskStkChk() 时，您可能会得到不同的堆栈可用空间值，直到您的任务达到其最深增长。

您需要在最坏情况下运行应用程序足够长的时间才能获得正确的数值。在 OSTaskStkChk() 为您提供最坏情况下的堆栈需求后，您可以返回并设置堆栈的最终大小。您应该考虑系统扩展，因此请确保分配的堆栈比 OSTaskStkChk() 报告的多出 10% 到 100%。您从堆栈检查中应该得到的是一个大致数字，而不是精确的堆栈使用量。

OSTaskStkChk() 的代码如清单 4.9 所示。数据结构 OS_STK_DATA（请参阅 uCOS_II.H）用于保存有关任务堆栈的信息。我决定使用数据结构有两个原因。首先，我认为 OSTaskStkChk() 是一种查询类型函数，我希望所有查询函数的工作方式相同——在数据结构中返回有关查询的数据。其次，通过数据结构传递数据效率高，并允许我在将来添加其他字段而无需更改 OSTaskStkChk() 的应用程序编程接口（API）。目前，OS_STK_DATA 仅包含两个字段：OSFree 和 OSUsed。如您所见，您通过指定要对其执行堆栈检查的任务优先级来调用 OSTaskStkChk()。

### 清单 4.9 堆栈检查函数。

```
INT8U OSTaskStkChk (INT8U prio, OS_STK_DATA *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif

    OS_TCB    *ptcb;
    OS_STK    *pchk;
    INT32U    free;
    INT32U    size;

#if OS_ARG_CHK_EN > 0
    if (prio > OS_LOWEST_PRIO && prio != OS_PRIO_SELF) {   (1)
        return (OS_PRIO_INVALID);
    }
#endif

    pdata->OSFree = 0;
    pdata->OSUsed = 0;
    OS_ENTER_CRITICAL();
    if (prio == OS_PRIO_SELF) {                            (2)
        prio = OSTCBCur->OSTCBPrio;
    }

    ptcb = OSTCBPrioTbl[prio];
    if (ptcb == (OS_TCB *)0) {                             (3)
        OS_EXIT_CRITICAL();
        return (OS_TASK_NOT_EXIST);
    }
    if ((ptcb->OSTCBOpt & OS_TASK_OPT_STK_CHK) == 0) {    (4)
        OS_EXIT_CRITICAL();
        return (OS_TASK_OPT_ERR);
    }
    free = 0;                                            (5)
    size = ptcb->OSTCBStkSize;
    pchk = ptcb->OSTCBStkBottom;
    OS_EXIT_CRITICAL();
#if OS_STK_GROWTH == 1
    while (*pchk++ == (OS_STK)0) {
        free++;
    }
#else
    while (*pchk-- == (OS_STK)0) {
        free++;
    }
#endif
    pdata->OSFree = free * sizeof(OS_STK);               (6)
    pdata->OSUsed = (size - free) * sizeof(OS_STK);
    return (OS_NO_ERR);
}
```

- L4.9(1) 如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSTaskStkChk() 将验证优先级是否在有效范围内。

- L4.9(2) 如果您指定 OS_PRIO_SELF，该函数假设您想了解当前任务的堆栈信息。

- L4.9(3) 显然，任务必须存在。只需检查 OSTCBPrioTbl[] 中是否存在非 NULL 指针即可确保任务存在。

- L4.9(4) 要执行堆栈检查，您必须使用 OSTaskCreateExt() 创建任务，并且必须传递选项 OS_TASK_OPT_STK_CHK。如果您从使用 OSTaskCreate()（而不是 OSTaskCreateExt()）创建的任务中调用 OSTaskStkChk()，则传递给 OS_TCBInit() 的 opt 参数将为 0，测试将失败。

- L4.9(5) 如果满足所有适当条件，OSTaskStkChk() 将按上述方式计算可用堆栈空间，即从堆栈底部开始，直到遇到非零堆栈条目为止。

- L4.9(6) 最后，计算存储在 OS_STK_DATA 中的信息。请注意，该函数计算的是堆栈上实际空闲字节数和已用字节数，而不是元素数量。显然，可以通过将这两个值相加来获取实际堆栈大小（以字节为单位）。

## 4.04 删除任务，OSTaskDel()

有时有必要删除任务。删除任务意味着任务返回到休眠状态（请参阅第 3.02 节，“任务状态”），并不意味着任务的代码实际上被“删除”。任务代码仅不再由 µC/OS-II 调度。您可以通过调用 OSTaskDel()（清单 4.10）来删除任务。

### 清单 4.10 任务删除。

```c
INT8U OSTaskDel (INT8U prio)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif

#if OS_EVENT_EN > 0
    OS_EVENT  *pevent;
#endif

#if (OS_VERSION >= 251) && (OS_FLAG_EN > 0) && (OS_MAX_FLAGS > 0)
    OS_FLAG_NODE *pnode;
#endif

    OS_TCB    *ptcb;
    BOOLEAN   self;

if (OSIntNesting > 0) {                                 (1)
    return (OS_TASK_DEL_ISR);
}

#if OS_ARG_CHK_EN > 0
    if (prio == OS_IDLE_PRIO) {                         (2)
        return (OS_TASK_DEL_IDLE);
    }

    if (prio >= OS_LOWEST_PRIO && prio != OS_PRIO_SELF) { (3)
        return (OS_PRIO_INVALID);
    }
#endif

    OS_ENTER_CRITICAL();
    if (prio == OS_PRIO_SELF) {                         (4)
        prio = OSTCBCur->OSTCBPrio;
    }
    ptcb = OSTCBPrioTbl[prio];
    if (ptcb != (OS_TCB *)0) {
        if ((OSRdyTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0x00) {
            OSRdyGrp &= ~ptcb->OSTCBBitY;
        }
    }
#if OS_EVENT_EN > 0
    pevent = ptcb->OSTCBEventPtr;
    if (pevent != (OS_EVENT *)0) {
        if ((pevent->OSEventTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0) {
            pevent->OSEventGrp &= ~ptcb->OSTCBBitY;
        }
    }
#endif
#if (OS_VERSION >= 251) && (OS_FLAG_EN > 0) && (OS_MAX_FLAGS > 0)
    pnode = ptcb->OSTCBFlagNode;
    if (pnode != (OS_FLAG_NODE *)0) {
        OS_FlagUnlink(pnode);
    }
#endif
    ptcb->OSTCBDly = 0;
    ptcb->OSTCBStat = OS_STAT_RDY;
    if (OSLockNesting < 255) {
        OSLockNesting++;
    }
    OS_EXIT_CRITICAL();
    OS_Dummy();
    OS_ENTER_CRITICAL();
    if (OSLockNesting > 0) {
        OSLockNesting--;
    }
    OSTaskDelHook(ptcb);
    OSTCtr--;
    OSTCBPrioTbl[prio] = (OS_TCB *)0;
    if (ptcb->OSTCBPrev == (OS_TCB *)0) {
        ptcb->OSTCBNext->OSTCBPrev = (OS_TCB *)0;
        OSTCBList = ptcb->OSTCBNext;
    } else {



### 清单 4.10 任务删除。（续）

```
ptcb->OSTCBPrev->OSTCBNext = ptcb->OSTCBNext;
ptcb->OSTCBNext->OSTCBPrev = ptcb->OSTCBPrev;
}
ptcb->OSTCBNext = OSTCBFreeList;
OSTCBFreeList = ptcb;
OS_EXIT_CRITICAL();
OS_Sched();
return (OS_NO_ERR);
}
OS_EXIT_CRITICAL();
return (OS_TASK_DEL_ERR);
}
```

- L4.10(1) OSTaskDel() 首先确保您没有尝试从 ISR 中删除任务，因为这是不允许的。

- L4.10(2) OSTaskDel() 检查您没有尝试删除空闲任务，因为这也是不允许的。

- L4.10(3) 您可以删除统计任务（OS_LOWEST_PRIO-1）和所有更高优先级的任务（即，任务优先级数字更小）。

- L4.10(4) 调用者可以通过指定 OS_PRIO_SELF 作为参数来删除自身。

- L4.10(5) OSTaskDel() 验证要删除的任务确实存在。如果您指定了 OS_PRIO_SELF，此测试显然会通过。我不想为这种情况创建单独的分支，因为这会增加代码大小，从而增加执行时间。如果指定了 OS_PRIO_SELF，我们只需获取当前任务的优先级，该优先级存储在其 OS_TCB 中。

在所有条件都满足后，OS_TCB 会从所有可能的 µC/OS-II 数据结构中移除。OSTaskDel() 分两部分执行此操作，以减少中断延迟。

- L4.10(6) 首先，如果任务在就绪列表中，则将其移除。

- L4.10(7) 如果任务在等待互斥量、邮箱、队列或信号量的列表中，则将其从该列表中移除。

- L4.10(8) 如果任务在等待事件标志的列表中，则将其从该列表中移除。

- L4.10(9) 接下来，OSTaskDel() 将延迟计数强制设为零，以确保在重新启用中断后，时钟 ISR 不会使此任务就绪（参见 L4.10(12)）。

- L4.10(10) OSTaskDel() 将任务的 .OSTCBStat 标志设置为 OS_STAT_RDY。请注意，OSTaskDel() 并非试图使任务就绪；它只是防止另一个任务或 ISR 恢复此任务 [即，以防其他任务或 ISR 调用 OSTaskResume()]。这种情况可能发生，因为 OSTaskDel() 将重新启用中断（参见 L4.10(12)），因此 ISR 可以使更高优先级的任务就绪，从而可能恢复您正在尝试删除的任务。与其将任务的 .OSTCBStat 标志设置为 OS_STAT_RDY，我只需清除 OS_STAT_SUSPEND 位（这会更清晰），但此操作需要稍多的处理时间。

- L4.10(11) 此时，要删除的任务无法被另一个任务或 ISR 设置为可运行状态，因为它已从就绪列表中移除，不在等待事件发生，不在等待时间过期，且无法被恢复。就所有实际目的而言，该任务处于休眠状态。由于任务处于休眠状态，OSTaskDel() 必须防止调度器切换到另一个任务，因为如果当前任务几乎被删除，它将无法被重新调度！

- L4.10(12) 此时，OSTaskDel() 重新启用中断以减少中断延迟。OSTaskDel() 因此可以服务中断，但由于它递增了 OSLockNesting，ISR 将返回到被中断的任务。请注意，OSTaskDel() 尚未完成删除过程，因为它需要将 OS_TCB 从 TCB 链中取消链接，并将 OS_TCB 返回到空闲 OS_TCB 列表。

- L4.10(13) 请注意，我在调用 OS_EXIT_CRITICAL() 后立即调用虚拟函数 OS_Dummy()。我希望确保处理器在中断启用状态下至少执行一条指令。在许多处理器上，执行中断启用指令会强制 CPU 在下一条指令结束前保持中断禁用状态！Intel 80x86 和 Zilog Z-80 处理器的工作方式正是如此。立即启用并禁用中断的行为就像根本没有启用中断一样，这当然会增加中断延迟。调用 OS_Dummy() 因此确保我在重新禁用中断之前执行一条调用指令和一条返回指令。您当然可以用执行空操作指令的宏替换 OS_Dummy()，从而略微减少 OSTaskDel() 的执行时间。我认为创建另一个需要移植的宏不值得此番努力。

- L4.10(14) OSTaskDel() 现在可以继续删除任务的过程。在 OSTaskDel() 重新禁用中断后，OSTaskDel() 通过递减锁嵌套计数器来重新启用调度。

- L4.10(15) OSTaskDel() 然后调用用户可定义的任务删除钩子 OSTaskDelHook()，这允许用户定义的 OS_TCB 扩展被释放。

- L4.10(16) 接下来，OSTaskDel() 递减任务计数器，以指示 µC/OS-II 正在管理的任务减少了一个。

- L4.10(17) OSTaskDel() 通过将指向被删除任务的 OS_TCB 的链接简单地替换为 NULL 指针，从优先级表中移除 OS_TCB。

- L4.10(18) OSTaskDel() 然后将被删除任务的 OS_TCB 从以 OSTCBList 开头的 OS_TCB 双向链表中移除。请注意，您不需要检查 ptcb->OSTCBNext == NULL 的情况，因为 OSTaskDel() 无法删除空闲任务，而空闲任务总是位于链表末尾。

- L4.10(19) OS_TCB 被返回到空闲 OS_TCB 列表，以允许创建另一个任务。

- L4.10(20) 最后，调用调度器，以查看当 OSTaskDel() 在步骤 [L4.10(12)] 中重新启用中断时可能发生的 ISR 是否已使更高优先级的任务准备好运行。

## 4.05 请求删除任务，OSTaskDelReq()

有时，任务拥有资源，例如内存缓冲区或信号量。如果另一个任务尝试删除此任务，资源不会被释放，因此会丢失。这会导致内存泄漏，这对于几乎任何嵌入式系统都是不可接受的。在这种情况下，您需要以某种方式告诉拥有这些资源的任务在使用完资源后删除自身。您可以使用 OSTaskDelReq() 函数来实现这一点。请求者和要删除的任务都需要调用 OSTaskDelReq()。请求者代码如下所示，见清单 4.11。

### 清单 4.11 请求者代码，请求任务删除自身。

```
void RequestorTask (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        /* Application code */
        if ('TaskToBeDeleted()' needs to be deleted) {
            while (OSTaskDelReq(TASK_TO_DEL_PRIO) != OS_TASK_NOT_EXIST) {
                OSTimeDly(1);
            }
        }
        /* Application code */
    }
}
```

- L4.11(1) 发出请求的任务需要确定哪些条件可能导致删除任务的请求。换句话说，您的应用程序决定哪些条件会导致此决定。

- L4.11(2) 如果需要删除任务，请调用 OSTaskDelReq() 并传递要删除的任务的优先级。如果要删除的任务不存在，OSTaskDelReq() 返回 OS_TASK_NOT_EXIST。如果要删除的任务已被删除或尚未创建，您会收到此响应。如果返回值为 OS_NO_ERR，则请求已被接受，但任务尚未被删除。您可能希望等待直到要删除的任务确实自行删除。

- L4.11(3) 您可以通过延迟请求者一定时间来实现这一点。我决定延迟一个时钟节拍，但如果需要，您当然可以等待更长时间。

- L4.11(4) 当被请求的任务最终自行删除时，L4.11(2) 中的返回值为 OS_TASK_NOT_EXIST，循环退出。

需要自行删除的任务的伪代码如下所示，见清单 4.12。此任务轮询位于任务 OS_TCB 内部的一个标志。该标志的值通过调用 OSTaskDelReq(OS_PRIO_SELF) 获得。

### 清单 4.12 请求自行删除的任务。

```
void TaskToBeDeleted (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        /* Application code */
        if (OSTaskDelReq(OS_PRIO_SELF) == OS_TASK_DEL_REQ) {      (1)
            Release any owned resources;                          (2)
            De-allocate any dynamic memory;
            OSTaskDel(OS_PRIO_SELF);                              (3)
        } else {
            /* Application code */
        }
    }
}
```

- L4.12(1) 当 OSTaskDelReq() 向其调用者返回 OS_TASK_DEL_REQ 时，表示另一个任务已请求删除此任务。

- L4.12(3) 在这种情况下，要删除的任务释放其拥有的任何资源，并调用 OSTaskDel(OS_PRIO_SELF) 来删除自身。如前所述，任务代码并未实际被删除。相反，µC/OS-II 只是不再安排该任务执行。换句话说，任务代码不再运行。但是，您可以通过调用 OSTaskCreate() 或 OSTaskCreateExt() 来重新创建任务。

OSTaskDelReq() 的代码如下所示，见清单 4.13。一如既往，OSTaskDelReq() 需要检查边界条件。

### 清单 4.13 OSTaskDelReq()。

```
INT8U  OSTaskDelReq (INT8U prio)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    BOOLEAN    stat;
    INT8U      err;
    OS_TCB    *ptcb;

#if OS_ARG_CHK_EN > 0
    if (prio == OS_IDLE_PRIO) {                               (1)
        return (OS_TASK_DEL_IDLE);
    }
}
```




### 清单 4.13 OSTaskDelReq()。（续）

```c
if (prio >= OS_LOWEST_PRIO && prio != OS_PRIO_SELF) {
    return (OS_PRIO_INVALID);
}
#endif
if (prio == OS_PRIO_SELF) {
    OS_ENTER_CRITICAL();
    stat = OSTCBCur->OSTCBDelReq;
    OS_EXIT_CRITICAL();
    return (stat);
}
OS_ENTER_CRITICAL();
ptcb = OSTCBPrioTbl[prio];
if (ptcb != (OS_TCB *)0) {
    ptcb->OSTCBDelReq = OS_TASK_DEL_REQ;
    err = OS_NO_ERR;
} else {
    err = OS_TASK_NOT_EXIST;
}
OS_EXIT_CRITICAL();
return (err);
}
```

- L4.13(1) 首先，OSTaskDelReq() 在调用者请求删除空闲任务时通知调用者。
- L4.13(2) 接下来，它必须确保调用者并未试图请求删除无效优先级。
- L4.13(3) 如果调用者即为要删除的任务，则返回存储在 OS_TCB 中的标志。
- L4.13(4)
- L4.13(5) 如果你指定了一个优先级不为 OS_PRIO_SELF 且该任务存在的任务，OSTaskDelReq() 会为该任务设置内部标志。
- L4.13(6) 如果任务不存在，OSTaskDelReq() 返回 OS_TASK_NOT_EXIST 以指示该任务必定已自行删除。

## 4.06 更改任务优先级，OSTaskChangePrio()

创建任务时，你会为任务分配一个优先级。在运行时，你可以通过调用 OSTaskChangePrio() 来更改任意任务的优先级。换句话说，µC/OS-II 允许你动态更改优先级。OSTaskChangePrio() 的代码如清单 4.14 所示。

### 清单 4.14 OSTaskChangePrio()。

```c
INT8U OSTaskChangePrio (INT8U oldprio, INT8U newprio)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif

#if OS_EVENT_EN > 0
OS_EVENT *pevent;
#endif

OS_TCB *ptcb;
INT8U x;
INT8U y;
INT8U bitx;
INT8U bity;

#if OS_ARG_CHK_EN > 0
if ((oldprio >= OS_LOWEST_PRIO && oldprio != OS_PRIO_SELF) ||
newprio >= OS_LOWEST_PRIO) {
return (OS_PRIO_INVALID);
}
#endif

OS_ENTER_CRITICAL();
if (OSTCBPrioTbl[newprio] != (OS_TCB *)0) {
OS_EXIT_CRITICAL();
return (OS_PRIO_EXIST);
} else {
OSTCBPrioTbl[newprio] = (OS_TCB *)1;
OS_EXIT_CRITICAL();
y = newprio >> 3;
bity = OSMapTbl[y];
x = newprio & 0x07;
bitx = OSMapTbl[x];
OS_ENTER_CRITICAL();
if (oldprio == OS_PRIO_SELF) {
oldprio = OSTCBCur->OSTCBPrio;
}
ptcb = OSTCBPrioTbl[oldprio];
if (ptcb != (OS_TCB *)0) {
    OSTCBPrioTbl[oldprio] = (OS_TCB *)0;
    if ((OSRdyTbl[ptcb->OSTCBY] & ptcb->OSTCBBitX) != 0x00) {
        if ((OSRdyTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0x00) {
            OSRdyGrp &= ~ptcb->OSTCBBitY;
        }
    }
    OSRdyGrp |= bity;
    OSRdyTbl[y] |= bitx;
#if OS_EVENT_EN > 0
} else {
    pevent = ptcb->OSTCBEventPtr;
    if (pevent != (OS_EVENT *)0) {
        if ((pevent->OSEventTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0) {
            pevent->OSEventGrp &= ~ptcb->OSTCBBitY;
        }
    }
    pevent->OSEventGrp |= bity;
    pevent->OSEventTbl[y] |= bitx;
}
#endif
}
OSTCBPrioTbl[newprio] = ptcb;
ptcb->OSTCBPrio = newprio;
ptcb->OSTCBY = y;
ptcb->OSTCBX = x;
ptcb->OSTCBBitY = bity;
ptcb->OSTCBBitX = bitx;
OS_EXIT_CRITICAL();
OS_Sched();
return (OS_NO_ERR);
} else {
    OSTCBPrioTbl[newprio] = (OS_TCB *)0;
    OS_EXIT_CRITICAL();
    return (OS_PRIO_ERR);
}
}
```

- L4.14(1) 你不能更改空闲任务的优先级。你可以更改调用任务或另一个任务的优先级。要更改调用任务的优先级，请指定该任务的旧优先级或 OS_PRIO_SELF，OSTaskChangePrio() 会为你确定调用任务的优先级。你还必须指定新的（即期望的）优先级。
- L4.14(2) 因为 µC/OS-II 不能有多个任务在相同优先级下运行，OSTaskChangePrio() 需要检查新的期望优先级是否可用。
- L4.14(3) 如果期望的优先级可用，µC/OS-II 通过向 OSTCBPrioTbl[newprio] 加载某个值来保留该优先级，从而保留该条目，这使得 OSTaskChangePrio() 能够重新启用中断，并知道没有其他任务可以在期望优先级下创建任务，或让另一个任务通过指定相同的新优先级来调用 OSTaskChangePrio()。
- L4.14(4) OSTaskChangePrio() 预先计算一些存储在任务 OS_TCB 中的值。这些值用于将任务放入就绪列表或从中移除（参见第 3.04 节，“就绪列表”）。
- L4.14(5) OSTaskChangePrio() 接下来检查当前任务是否正在尝试更改其自身优先级。
- L4.14(6) 接下来，我们检查 OSTaskChangePrio() 正在尝试更改其优先级的任务是否存在。显然，如果是当前任务，此测试将通过。
- L4.14(17) 但是，如果 OSTaskChangePrio() 正在尝试更改一个不存在的任务的优先级，它必须将“保留”的优先级归还给优先级表 OSTCBPrioTbl[]，并向调用者返回一个错误代码。
- L4.14(7) OSTaskChangePrio() 现在通过插入一个 NULL 指针，从优先级表中移除指向任务 OS_TCB 的指针，从而使旧优先级可供重复使用。
- L4.14(8) 然后，我们检查 OSTaskChangePrio() 正在更改其优先级的任务是否准备好运行。
- L4.14(9)
- L4.14(10) 如果任务准备好运行，则必须从当前优先级的就绪列表中移除该任务，并将其重新插入新优先级的就绪列表。请注意，OSTaskChangePrio() 使用预先计算的值 [L4.14(4)] 将任务插入就绪列表。
- L4.14(11) 如果任务未准备好，它可能正在等待信号量、互斥量、邮箱或队列。如果 OSTCBEventPtr 非 NULL，OSTaskChangePrio() 知道该任务正在等待其中一个事件。
- L4.14(12) 如果任务正在等待一个事件，OSTaskChangePrio() 必须将任务从事件控制块的等待列表（旧优先级处）移除，并将任务重新插入等待列表，但这次是在新优先级处。该任务可能正在等待时间到期（参见第 5 章，“时间管理”），或者该任务可能已被挂起[参见第 4.07 节，挂起任务，OSTaskSuspend()]。在这些情况下，将跳过项目 L4.14(8) 到 L4.14(12)。
- L4.14(13) 接下来，OSTaskChangePrio() 将指向任务 OS_TCB 的指针存储在 OSTCBPrioTbl[] 中。
- L4.14(14)
- L4.14(15) 新优先级保存在 OS_TCB 中，预先计算的值也保存在 OS_TCB 中。
- L4.14(16) OSTaskChangePrio() 退出临界区后，将调用调度器，以防新优先级高于旧优先级或调用任务的优先级。

## 4.07 挂起任务，OSTaskSuspend()

有时显式挂起任务的执行很有用。挂起通过 OSTaskSuspend() 函数调用完成。挂起的任务只能通过调用 OSTaskResume() 函数调用来恢复。任务挂起是累加的，这意味着如果被挂起的任务也在等待时间到期，则需要移除挂起且时间需要到期，任务才能准备好运行。一个任务可以挂起自身或另一个任务。OSTaskSuspend() 的代码如清单 4.15 所示。

### 清单 4.15 OSTaskSuspend()。

```c
INT8U OSTaskSuspend (INT8U prio)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif
BOOLEAN self;
OS_TCB *ptcb;

#if OS_ARG_CHK_EN > 0
    if (prio == OS_IDLE_PRIO) {
        return (OS_TASK_SUSPEND_IDLE);
    }
    if (prio >= OS_LOWEST_PRIO && prio != OS_PRIO_SELF) {
        return (OS_PRIO_INVALID);
    }
#endif
OS_ENTER_CRITICAL();
if (prio == OS_PRIO_SELF) {
    prio = OSTCBCur->OSTCBPrio;
    self = TRUE;
} else if (prio == OSTCBCur->OSTCBPrio) {
    self = TRUE;
} else {
    self = FALSE;
}
ptcb = OSTCBPrioTbl[prio];
if (ptcb == (OS_TCB *)0) {
    OS_EXIT_CRITICAL();
    return (OS_TASK_SUSPEND_PRIO);
}
if ((OSRdyTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0x00) {
    OSRdyGrp &= ~ptcb->OSTCBBitY;
}
ptcb->OSTCBStat |= OS_STAT_SUSPEND;
OS_EXIT_CRITICAL();
if (self == TRUE) {
    OS_Sched();
}
return (OS_NO_ERR);
}
```

- L4.15(1) OSTaskSuspend() 确保你的应用程序未尝试挂起空闲任务。
- L4.15(2) 接下来，你必须指定一个有效优先级。请记住，最高有效优先级编号（即最低优先级）是 OS_LOWEST_PRIO-1。请注意，你可以挂起统计任务。你可能已经注意到，第一个测试 [L4.15(1)] 在 [L4.15(2)] 中被复制。我复制这些测试是为了与 µC/OS 保持向后兼容。可以删除第一个测试以节省少量处理时间，但该量确实微不足道，因此我决定保留它。
- L4.15(3) 接下来，OSTaskSuspend() 检查你是否通过指定 OS_PRIO_SELF 来挂起调用任务。在这种情况下，当前任务的优先级从其 OS_TCB 中检索。
- L4.15(4) 你也可以决定通过指定其优先级来挂起调用任务。在这两种情况下，都需要调用调度器，这就是我创建局部变量 self 的原因，它将在适当的时候被检查。如果你不是挂起调用任务，那么 OSTaskSuspend() 不需要运行调度器，因为调用任务正在挂起一个较低优先级的任务。
- L4.15(5) OSTaskSuspend() 接下来检查要挂起的任务是否存在。
- L4.15(6) 如果是，则将任务从就绪列表中移除。请注意，要挂起的任务可能不在就绪列表中，因为它可能正在等待事件或等待时间到期。在这种情况下，OSRdyTbl[] 中要挂起任务的相应位已经被清除（即，0）。再次清除它比检查它是否已清除，然后在未清除时再清除更快。
- L4.15(7) 现在 OSTaskSuspend() 在任务的 OS_TCB 中设置 OS_STAT_SUSPEND 标志，以指示该任务现已挂起。
- L4.15(8) 最后，OSTaskSuspend() 仅在被挂起的任务是调用任务时才调用调度器。





## 4.08 恢复任务，OSTaskResume()

如前一节所述，挂起的任务只能通过调用 OSTaskResume() 来恢复。OSTaskResume() 的代码如清单 4.16 所示。

### 清单 4.16 OSTaskResume().

```
INT8U OSTaskResume (INT8U prio)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    OS_TCB *ptcb;

#if OS_ARG_CHK_EN > 0
    if (prio >= OS_LOWEST_PRIO) {
        return (OS_PRIO_INVALID);
    }
#endif
    OS_ENTER_CRITICAL();
    ptcb = OSTCBPrioTbl[prio];
    if (ptcb == (OS_TCB *)0) {
        OS_EXIT_CRITICAL();
        return (OS_TASK_RESUME_PRIO);
    }

    if ((ptcb->OSTCBStat & OS_STAT_SUSPEND) != 0x00) {
        if (((ptcb->OSTCBStat & ~OS_STAT_SUSPEND) == OS_STAT_RDY) &
            (ptcb->OSTCBDly == 0)) {
            OSRdyGrp |= ptcb->OSTCBBitY;
            OSRdyTbl[ptcb->OSTCBY] |= ptcb->OSTCBBitX;
            OS_EXIT_CRITICAL();
            OS_Sched();
        } else {
            OS_EXIT_CRITICAL();
        }
        return (OS_NO_ERR);
    }

    OS_EXIT_CRITICAL();
    return (OS_TASK_NOT_SUSPENDED);
}
```

- L4.16(1) 由于 OSTaskSuspend() 不能挂起空闲任务，因此必须验证您的应用程序未尝试恢复此任务。请注意，此测试还确保您未尝试恢复 OS_PRIO_SELF（OS_PRIO_SELF 被 #define 为 0xFF，其值始终大于 OS_LOWEST_PRIO），这没有意义——您无法恢复自身，因为自身不可能处于挂起状态。

- L4.16(2)

- L4.16(3) 要恢复的任务必须存在，因为您将操作其 OS_TCB，并且该任务也必须已被挂起。

- L4.16(4) OSTaskResume() 通过清除 .OSTCBStat 字段中的 OS_STAT_SUSPEND 位来移除挂起。

- L4.16(5) 要使任务准备好运行，.OSTCBDly 字段必须为 0，因为 OSTCBStat 中不存在指示任务正在等待时间到期的标志。

- L4.16(6) 只有在同时满足两个条件时，任务才会被设置为准备运行。

- L4.16(7) 最后，调用调度程序以查看恢复的任务是否比调用任务具有更高的优先级。

## 4.09 获取任务信息，OSTaskQuery()

您的应用程序可以通过调用 OSTaskQuery() 获取其自身或其他应用程序任务的信息。实际上，OSTaskQuery() 获取所需任务的 OS_TCB 内容的副本。OS_TCB 中可供您使用的字段取决于您的应用程序的配置（请参阅 OS_CFG.H）。确实，由于 µC/OS-II 是可扩展的，它仅包含您的应用程序所需的功能。

要调用 OSTaskQuery()，您的应用程序必须为 OS_TCB 分配存储空间，如清单 4.17 所示。此 OS_TCB 与 µC/OS-II 分配的 OS_TCB 位于完全不同的数据空间中。调用 OSTaskQuery() 后，此 OS_TCB 包含所需任务的 OS_TCB 快照。您需要小心指向其他 OS_TCB 的链接（即 .OSTCBNext 和 .OSTCBPrev）；您不希望更改这些链接所指向的内容！通常，仅使用此函数来查看任务正在执行的操作——这是一个非常好的调试工具。

### 清单 4.17 获取任务信息.

```
void MyTask (void *pdata)
{
    OS_TCB MyTaskData;

    pdata = pdata;
    for (;;) {
        /* User code */
        err = OSTaskQuery(10, &MyTaskData);
        /* Examine error code .. */
        /* User code */
    }
}
```

OSTaskQuery() 的代码如清单 4.18 所示。

### 清单 4.18 OSTaskQuery().

```
INT8U OSTaskQuery (INT8U prio, OS_TCB *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_TCB    *ptcb;

#if OS_ARG_CHK_EN > 0
    if (prio > OS_LOWEST_PRIO && prio != OS_PRIO_SELF) {
        return (OS_PRIO_INVALID);
    }
#endif
    OS_ENTER_CRITICAL();
    if (prio == OS_PRIO_SELF) {
        prio = OSTCBCur->OSTCBPrio;
    }
    ptcb = OSTCBTbl[prio];
    if (ptcb == (OS_TCB *)0) {
        OS_EXIT_CRITICAL();
        return (OS_PRIO_ERR);
    }
    memcpy(pdata, ptcb, sizeof(OS_TCB));
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

- L4.18(1) 请注意，我允许您检查所有任务，包括空闲任务。您需要特别小心，不要更改 .OSTCBNext 和 .OSTCBPrev 所指向的内容。

- L4.18(2)

- L4.18(3) 与往常一样，OSTaskQuery() 检查您是否想要获取当前任务的信息，以及该任务是否已被创建。

- L4.18(4) 所有字段都使用所示的赋值方式复制，而不是逐个字段复制。使用 memcpy() 比逐个字段复制甚至结构复制要快得多，因为编译器很可能会生成内存复制指令。

# 时间管理

第 3.11 节“时钟节拍”确立了 µC/OS-II（与大多数内核一样）要求您提供一个周期性中断来跟踪时间延迟和超时。这种周期性时间源称为 *时钟节拍*，每秒应发生 10 到 100 次，即赫兹。时钟节拍的实际频率取决于您的应用程序所需的节拍分辨率。然而，节拍器的频率越高，开销越大。

第 3.10 节“µC/OS-II 下的中断”讨论了节拍 ISR，以及用于通知 µC/OS-II 关于节拍中断的函数——OSTimeTick()。本章描述了五个处理时间问题的服务：

- * OSTimeDly(),
- * OSTimeDlyHMSM(),
- * OSTimeDlyResume(),
- * OSTimeGet(), and
- * OSTimeSet().

本章描述的函数位于文件 OS_TIME.C 中。

必须通过在 OS_CFG.H 中设置配置常量来启用一些时间管理服务。具体来说，表 5.1 显示了基于 OS_CFG.H 中配置常量的值编译了哪些服务。

### 表 5.1 OS_CFG.H 中的时间管理配置常量.

| µC/OS-II 时间管理服务 | 在 OS_CFG.H 中设置为 1 时启用 |
| :--- | :--- |
| OSTimeDly() | |
| OSTimeDlyHMSM() | OS_TIME_DLY_HMSM_EN |
| OSTimeDlyResume() | OS_TIME_DLY_RESUME_EN |
| OSTimeGet() | OS_TIME_GET_SET_EN |
| OSTimeSet() | OS_TIME_GET_SET_EN |

## 5.00 延迟任务，OSTimeDly()

µC/OS-II 提供一项服务，允许调用任务将自身延迟用户指定的时钟节拍数。此函数称为 OSTimeDly()。调用此函数会导致上下文切换，并强制 µC/OS-II 执行下一个最高优先级且准备好运行的任务。调用 OSTimeDly() 的任务会在指定时间到期或另一任务通过调用 OSTimeDlyResume() 取消延迟后，立即变为准备运行状态。请注意，此任务仅在其为最高优先级任务时才会运行。

清单 5.1 显示了 OSTimeDly() 的代码。您的应用程序通过提供要延迟的节拍数来调用此函数——该值介于 1 和 65,535 之间。值为 0 表示无延迟。

### 清单 5.1 OSTimeDly().

```
void OSTimeDly (INT16U ticks)
{
    if (ticks > 0) {                                  (1)
        OS_ENTER_CRITICAL();
        if ((OSRdyTbl[OSTCBCur->OSTCBY] &= ~OSTCBCur->OSTCBBitX) == 0) { (2)
            OSRdyGrp &= ~OSTCBCur->OSTCBBitY;
        }
        OSTCBCur->OSTCBDly = ticks;                   (3)
        OS_EXIT_CRITICAL();
        OSSched();                                    (4)
    }
}
```

- L5.1(1) 如果您指定值为 0，则表示您不希望延迟任务，因此函数会立即返回给调用者。

- L5.1(2) 非零值会导致 OSTimeDly() 将当前任务从就绪列表中移除。

- L5.1(3) 接下来，节拍数存储在当前任务的 OS_TCB 中，OSTimeTick() 在每个时钟节拍上对其递减。您应该注意，调用任务不会被放入任何等待列表。仅在 .OSTCBDly 中具有非零值，就足以让 OSTimeTick() 知道该任务已被延迟。

- L5.1(4) 最后，由于任务不再就绪，因此会调用调度程序，以便执行下一个最高优先级且准备好运行的任务。

重要的是要认识到，延迟的分辨率介于零和一个节拍之间。换句话说，如果您尝试仅延迟一个节拍，最终可能会得到介于零和一个节拍之间的中间延迟。但是，这是假设您的处理器负载不高。图 5.1 说明了发生的情况。





### 图 5.1 延时分辨率。

![](img/48effe1f78ef38c2e815fdb3029fd137_176_0.png)

- F5.1(1) 每 10ms 发生一次时钟中断。
- F5.1(2) 假设您没有在处理其他中断，并且已启用中断，则会调用时钟 ISR。
- F5.1(3) 您可能有几个高优先级任务（HPT）在等待时间到期，因此它们将随即执行。
- F5.1(4) 随后执行图 5.1 中所示的低优先级任务（LPT），并在完成时于所示时刻调用 OSTimeDly(1)。μC/OS-II 将任务挂起，直到下一个时钟滴答。
- F5.1(5)
- F5.1(6) 当下一个时钟滴答到达时，时钟 ISR 执行，但此时没有 HPT 需要执行，μC/OS-II 执行延时一个滴答的任务。如您所见，该任务实际延时少于一个滴答！在负载较重的系统上，任务可以在时钟滴答发生前几十微秒调用 OSTimeDly(1)，因此延时几乎没有延迟，因为任务会立即被重新调度。如果您的应用程序必须至少延时一个滴答，则必须调用 OSTimeDly(2)，从而指定两个滴答的延时。

## 5.01 延迟任务，OSTimeDlyHMSM()

OSTimeDly() 是一个非常有用的函数，但您的应用程序需要知道以滴答为单位的时间。您可以使用全局 #define 常量 OS_TICKS_PER_SEC（参见 OS_CFG.H）通过声明一些 #define 来将时间转换为滴答，如下所示：

```
#define OS_TIME_100MS (INT16U)((INT32U)OS_TICKS_PER_SEC * 100L / 1000L)
#define OS_TIME_500MS (INT16U)((INT32U)OS_TICKS_PER_SEC * 500L / 1000L)
#define OS_TIME_2S (INT16U)(OS_TICKS_PER_SEC * 2)
```

但是，此过程有些笨拙。我添加了 OSTimeDlyHMSM() 函数，以便您可以以小时（H）、分钟（M）、秒（S）和毫秒（ms）指定时间，这更自然。与调用 OSTimeDly() 类似，调用此函数会导致上下文切换，并强制 μC/OS-II 执行下一个就绪的最高优先级任务。调用 OSTimeDlyHMSM() 的任务在指定时间到期，或另一任务通过调用 OSTimeDlyResume() 取消延时时，即变为就绪状态[参见第 5.02 节，“恢复延迟任务，OSTimeDlyResume()”]。同样，该任务只有在再次成为最高优先级任务时才会运行。清单 5.2 显示了 OSTimeDlyHMSM() 的代码。如您所见，您的应用程序通过提供小时、分钟、秒和毫秒的延时来调用此函数。实际上，您应避免长时间延迟任务，因为从任务获取一些反馈活动（例如递增计数器或闪烁 LED）始终是个好主意。但是，如果您确实需要长延时，μC/OS-II 可以将任务延迟 256 小时（接近 11 天）。

### 清单 5.2 OSTimeDlyHMSM()。

```
INT8U OSTimeDlyHMSM (INT8U hours, INT8U minutes, INT8U seconds, INT16U milli)
{
    INT32U ticks;
    INT16U loops;

    if (hours > 0 || minutes > 0 || seconds > 0 || milli > 0) { (1)
        if (minutes > 59) {
            return (OS_TIME_INVALID_MINUTES);
        }
        if (seconds > 59) {
            return (OS_TIME_INVALID_SECONDS);
        }
        if (milli > 999) {
            return (OS_TIME_INVALID_MILLI);
        }
    }

    ticks = (INT32U)hours * 3600L * OS_TICKS_PER_SEC (2)
+ (INT32U)minutes * 60L * OS_TICKS_PER_SEC
+ (INT32U)seconds * OS_TICKS_PER_SEC
+ OS_TICKS_PER_SEC * ((INT32U)milli
+ 500L / OS_TICKS_PER_SEC) / 1000L; (3)
loops = ticks / 65536L; (4)
ticks = ticks % 65536L; (5)
OSTimeDly(ticks); (6)
while (loops > 0) { (7)
OSTimeDly(32768); (8)
OSTimeDly(32768);
loops--;
}
return (OS_NO_ERR);
}
return (OS_TIME_ZERO_DLY); (9)
}
```

- L5.2(1) OSTimeDlyHMSM() 首先检查您为其参数指定了有效值。

- L5.2(9) 与 OSTimeDly() 类似，如果您未指定延时，OSTimeDlyHMSM() 将退出。

由于 μC/OS-II 只了解滴答，因此总滴答数是根据指定时间计算的。清单 5.2 所示的代码显然效率不高。我只是以这种方式展示了方程，以便您可以看到总滴答数是如何计算的。实际代码会高效地考虑 OS_TICKS_PER_SEC。

- L5.2(3) 方程的这一部分根据指定的毫秒数确定滴答数，并四舍五入到最近的滴答。值 500/OS_TICKS_PER_SEC 基本上对应于 0.5 个滴答转换为毫秒。例如，如果滴答率（OS_TICKS_PER_SEC）设置为 100Hz（10ms），则 4ms 的延时将导致无延时！5ms 的延时将导致 10ms 的延时，以此类推。

- L5.2(4)

- L5.2(5) μC/OS-II 仅支持最多 65,535 个滴答的延时。为了支持更长的延时（通过 L5.2(2) 获得），OSTimeDlyHMSM() 确定需要多次延时超过 65,535 个滴答，以及剩余的滴答数。例如，如果 OS_TICKS_PER_SEC 为 100，且您想要 15 分钟的延时，则 OSTimeDlyHMSM() 需要延时 15 x 60 x 100 = 90,000 个滴答。此延时被分解为两个 32,768 滴答的延时和一个 24,464 滴答的延时（因为您不能延时 65,536 个滴答，只能延时 65,535 个）。

- L5.2(6)

- L5.2(7)

- L5.2(8) 在这种情况下，OSTimeDlyHMSM() 先处理余数，然后处理超过 65,535 的次数（即两个 32,768 滴答的延时）。

由于 OSTimeDlyHMSM() 的实现方式，您无法恢复（参见第 5.02 节，“恢复延迟任务，OSTimeDlyResume()”）调用 OSTimeDlyHMSM() 且总时间超过 65,535 个时钟滴答的任务。换句话说，如果时钟滴答以 100Hz 运行，您无法恢复调用 OSTimeDlyHMSM(0, 10, 55, 350) 或更高值的延迟任务。

## 5.02 恢复延迟任务，OSTimeDlyResume()

与等待时间到期不同，延迟任务可以由另一任务取消延时而变为就绪状态。此操作通过调用 OSTimeDlyResume() 并指定要恢复的任务的优先级来完成。事实上，OSTimeDlyResume() 还可以恢复正在等待事件的任务（参见第 7 至 11 章），尽管不建议执行此操作。在这种情况下，挂起在事件上的任务认为等待事件超时。OSTimeDlyResume() 的代码如清单 5.3 所示。

### 清单 5.3 恢复延迟任务。

```
INT8U OSTimeDlyResume (INT8U prio)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_TCB    *ptcb;

    if (prio >= OS_LOWEST_PRIO) {
        return (OS_PRIO_INVALID);
    }

    OS_ENTER_CRITICAL();
    ptcb = (OS_TCB *)OSTCBPrioTbl[prio];
    if (ptcb != (OS_TCB *)0) {
        if (ptcb->OSTCBDly == 0) {
            ptcb->OSTCBDly = 0;
            if ((ptcb->OSTCBStat & OS_STAT_SUSPEND) == OS_STAT_RDY) {
                OSRdyGrp
                |= ptcb->OSTCBBitY;
                OSRdyTbl[ptcb->OSTCBY] |= ptcb->OSTCBBitX;
                OS_EXIT_CRITICAL();
                OS_Sched();
            } else {
                OS_EXIT_CRITICAL();
            }
            return (OS_NO_ERR);
        } else {
            OS_EXIT_CRITICAL();
            return (OS_TIME_NOT_DLY);
        }
    }

    OS_EXIT_CRITICAL();
    return (OS_TASK_NOT_EXIST);
}
```

- L5.3(1) OSTimeDlyResume() 首先确保任务具有有效优先级。

- L5.3(2) 接下来，OSTimeDlyResume() 验证要恢复的任务确实存在。

- L5.3(3) 如果任务存在，OSTimeDlyResume() 会检查任务是否正在等待时间到期。每当 OS_TCB 字段 .OSTCBDly 包含非零值时，任务即正在等待时间到期，因为该任务调用了 OSTimeDly()、OSTimeDlyHMSM() 或后续章节中描述的任何 PEND 函数。

- L5.3(4) 随后通过将 .OSTCBDly 强制设为 0 来取消延时。

- L5.3(5) 延迟任务也可能已被挂起；因此，仅当任务未被挂起时，才会使其变为就绪状态。

- L5.3(6) 当满足上述条件时，任务会被放入就绪列表。

- L5.3(7) 此时，OSTimeDlyResume() 调用调度程序，以查看恢复的任务是否比当前任务具有更高优先级，从而导致上下文切换。

请注意，任务还可以通过等待带超时的信号量、互斥量、事件标志、邮箱或队列来自行延时（参见第 7 至 11 章）。您可以通过分别向信号量、互斥量、事件标志、邮箱或队列发布来恢复此类任务。此场景的唯一问题是，它要求您分配一个事件控制块（参见第 6.00 节，“将任务放入 ECB 等待列表”），因此您的应用程序会多消耗一点 RAM。

## 5.03 系统时间，OSTimeGet() 和 OSTimeSet()

每当发生时钟滴答时，μC/OS-II 都会递增一个 32 位计数器。当您通过调用 OSStart() 启动多任务时，此计数器从零开始，并在 4,294,967,295 个滴答后溢出。在 100Hz 的滴答率下，此 32 位计数器每 497 天溢出一次。您可以通过调用 OSTimeGet() 获取此计数器的当前值。您也可以通过调用 OSTimeSet() 更改计数器的值。两个函数的代码如清单 5.4 所示。请注意，在访问 OSTime 时会禁用中断，因为在大多数 8 位处理器上，递增和复制 32 位值需要多条指令，这些指令必须被视为不可分割。

### 清单 5.4 获取和设置系统时间。

```
INT32U OSTimeGet (void)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    INT32U ticks;

    OS_ENTER_CRITICAL();
    ticks = OSTime;
    OS_EXIT_CRITICAL();
    return (ticks);
}
```





### Listing 5.4 获取和设置系统时间。（续）

```
void OS_TimeSet (INT32U ticks)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif

    OS_ENTER_CRITICAL();
    OS_Time = ticks;
    OS_EXIT_CRITICAL();
}
```

# 事件控制块

图 6.1（第 153 页）显示了任务和 ISR 如何相互交互。任务或 ISR 通过一个名为 *事件控制块*（ECB）的内核对象向任务发送信号。该信号被视为一个事件，这也解释了我选择这个名称的原因。

### 图 6.1 事件控制块的使用。

![](img/48effe1f78ef38c2e815fdb3029fd137_182_0.png)

- F6.1A(1) ISR 或任务可以向 ECB 发送信号。
- F6.1A(2) 只有任务可以等待另一个任务或 ISR 向 ECB 发送信号。ISR 不允许在 ECB 上等待。
- F6.1A(3) 等待任务可以指定一个可选超时，以防对象在指定时间段内未被发送信号。
- F6.1B 多个任务可以等待任务或 ISR 向 ECB 发送信号。当 ECB 被发送信号时，只有等待 ECB 的最高优先级任务会被发送信号并准备好运行。ECB 可以是信号量、消息邮箱或消息队列，如后文所述。
- F6.1C(4) 当 ECB 用作信号量时，任务既可以在 ECB 上等待，也可以向 ECB 发送信号。

ECB 用作构建块来实现服务，例如“信号量管理”（第 7 章）、“互斥信号量”（第 8 章）、“消息邮箱管理”（第 10 章）和“消息队列管理”（第 11 章）。

μC/OS-II 在名为 OS_EVENT（见 uCOS_II.H）的数据结构中维护 ECB 的状态。事件的状态由事件本身（信号量的计数器、互斥量的位、消息邮箱的指针或队列的指针数组）以及等待事件发生的任务列表组成。每个信号量、互斥信号量、消息邮箱和消息队列都分配了一个 ECB。ECB 的数据结构在清单 6.1 中显示，也在图 6.2（第 155 页）中以图形形式显示。

### 清单 6.1 事件控制块数据结构。

```
typedef struct {
    INT8U  OSEventType;        /* Event type          */
    INT8U  OSEventGrp;         /* Group for wait list */
    INT16U OSEventCnt;         /* Count (when event is a semaphore) */
    void  *OSEventPtr;         /* Ptr to message or queue structure */
    INT8U  OSEventTbl[OS_EVENT_TBL_SIZE]; /* Wait list for event to occur */
} OS_EVENT;
```

.OSEventType 包含与 ECB 关联的类型，可以具有以下值：OS_EVENT_TYPE_SEM、OS_EVENT_TYPE_MUTEX、OS_EVENT_TYPE_MBOX 或 OS_EVENT_TYPE_Q。当您通过 μC/OS-II 的服务调用对这些对象执行操作时，此字段用于确保您访问的是正确的对象。.OSEventType 是数据结构的第一个字段（也是第一个字节）。这允许运行时检查以确定指针是指向 ECB 还是事件标志（见第 9 章）。

.OSEventPtr 仅在 ECB 分配给消息邮箱或消息队列时使用。当用于邮箱时，它指向消息；当用于队列时，它指向数据结构（见第 10 章“消息邮箱管理”和第 11 章“消息队列管理”）。

.OSEventTbl[] 和 .OSEventGrp 分别与 OSRdyTbl[] 和 OSRdyGrp 相似，区别在于它们包含等待事件的任务列表，而不是准备运行的任务列表（见第 3.04 节“就绪列表”）。

.OSEventCnt 用于在 ECB 用作信号量时保存信号量计数（见第 7 章“信号量管理”），或在 ECB 用作互斥量时保存互斥量和 PIP（见第 8 章“互斥信号量”）。

### 图 6.2 事件控制块（ECB）。

![](img/48effe1f78ef38c2e815fdb3029fd137_184_0.png)

每个需要等待事件发生的任务都被放置在等待列表中，该列表由两个变量 .OSEventGrp 和 .OSEventTbl[] 组成。请注意，我在变量名前使用了点（.）来表示该变量是数据结构的一部分。任务优先级在 .OSEventGrp 中分组（每组八个任务）。.OSEventGrp 中的每个位用于指示组中是否有任务正在等待事件发生。当任务正在等待时，其对应的位在等待表 .OSEventTbl[] 中被置位。.OSEventTbl[] 的大小（以字节为单位）取决于 OS_LOWEST_PRIO（见 uCOS_II.H）。这使得 μC/OS-II 在应用程序只需要少数任务优先级时能够减少 RAM（即数据空间）的使用量。

当事件发生时恢复的任务是等待该事件的最高优先级任务，对应于 .OSEventTbl[] 中有位置位的最低优先级编号。.OSEventGrp 和 .OSEventTbl[] 之间的关系如图 6.3 所示，并由以下规则给出。

- 当 .OSEventTbl[0] 中的任何位为 1 时，.OSEventGrp 中的位 0 为 1。
- 当 .OSEventTbl[1] 中的任何位为 1 时，.OSEventGrp 中的位 1 为 1。
- 当 .OSEventTbl[2] 中的任何位为 1 时，.OSEventGrp 中的位 2 为 1。
- 当 .OSEventTbl[3] 中的任何位为 1 时，.OSEventGrp 中的位 3 为 1。
- 当 .OSEventTbl[4] 中的任何位为 1 时，.OSEventGrp 中的位 4 为 1。
- 当 .OSEventTbl[5] 中的任何位为 1 时，.OSEventGrp 中的位 5 为 1。
- 当 .OSEventTbl[6] 中的任何位为 1 时，.OSEventGrp 中的位 6 为 1。
- 当 .OSEventTbl[7] 中的任何位为 1 时，.OSEventGrp 中的位 7 为 1。

### 图 6.3 任务等待事件发生的等待列表。

![](img/48effe1f78ef38c2e815fdb3029fd137_185_0.png)

## 6.00 将任务放入 ECB 等待列表

清单 6.2 中的代码将任务放入等待列表：

### 清单 6.2 使任务等待事件。

```
pevent->OSEventGrp |= OSMapTbl[prio >> 3];
pevent->OSEventTbl[prio >> 3] |= OSMapTbl[prio & 0x07];
```

prio 是任务的优先级，pevent 是指向事件控制块的指针。

您应该从清单 6.2 中意识到，将任务插入等待列表所需的时间是恒定的，不取决于系统中有多少个任务。此外，从图 6.3 可以看出，任务优先级的低 3 位用于确定 .OSEventTbl[] 中的位位置，接下来的三个最高有效位用于确定 .OSEventTbl[] 中的索引。请注意，OSMapTbl[]（见 OS_CORE.C）是 ROM 中的一个表，用于将 0 到 7 的索引与位掩码相等，如表 6.1 所示。

| 索引 | 位掩码（二进制） |
|---|---|
| 0 | 00000001 |
| 1 | 00000010 |
| 2 | 00000100 |
| 3 | 00001000 |
| 4 | 00010000 |
| 5 | 00100000 |
| 6 | 01000000 |
| 7 | 10000000 |

## 6.01 从 ECB 等待列表中移除任务

通过反转清单 6.3 中的过程，将任务从等待列表中移除。

### 清单 6.3 从等待列表中移除任务。

```
if ((pevent->OSEventTbl[prio >> 3] &= ~OSMapTbl[prio & 0x07]) == 0) {
    pevent->OSEventGrp &= ~OSMapTbl[prio >> 3];
}
```

此代码清除 .OSEventTbl[] 中对应于任务的位，并且仅当组中没有任务正在等待时（即 .OSEventTbl[prio >> 3] 中的所有位均为 0）才清除 .OSEventGrp 中的位。

## 6.02 查找正在等待 ECB 的最高优先级任务

查找正在等待事件发生的最高优先级任务的代码如清单 6.4 所示。表查找再次用于性能原因，因为我们不想逐位扫描 .OSEventTbl[] 来定位正在等待事件的最高优先级任务。

### 清单 6.4 查找正在等待事件的最高优先级任务。

```
y = OSUnMapTbl[pevent->OSEventGrp]; (1)
x = OSUnMapTbl[pevent->OSEventTbl[y]]; (2)
prio = (y << 3) + x; (3)
```

- L6.4(1) 使用 .OSEventGrp 作为 OSUnMapTbl[]（见清单 6.5）的索引，您可以快速定位 .OSEventTbl[] 中哪个条目包含正在等待 ECB 的最高优先级任务。

OSUnMapTbl[] 返回最高优先级置位位的位置——一个 0 到 7 之间的数字。该数字对应于 .OSEventTbl[] 中的 Y 位置（见图 6.3）。

- L6.4(2) 在知道包含正在等待 ECB 的最高优先级任务的行（见图 6.3）后，我们可以通过在 OSUnMapTbl[] 中再次查找来定位实际位，这次使用刚刚找到的 .OSEventTbl[] 条目。同样，我们得到一个 0 到 7 之间的数字。该数字对应于 .OSEventTbl[] 中的 X 位置（见图 6.3）。

- L6.4(3) 通过结合前两个操作，我们可以确定正在等待 ECB 的最高优先级任务的优先级编号。该数字在 0 到 63 之间。

### 清单 6.5 OSUnMapTbl[]。

```
INT8U const OSUnMapTbl[] = {
    0, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0x00 to 0x0F */
    4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0x10 to 0x1F */
    5, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0x20 to 0x2F */
    4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0x30 to 0x3F */
    6, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0x40 to 0x4F */
    4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0x50 to 0x5F */
    5, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0x60 to 0x6F */
    4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0x70 to 0x7F */
    7, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0x80 to 0x8F */
    4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0x90 to 0x9F */
    5, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0xA0 to 0xAF */
    4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0xB0 to 0xBF */
    6, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0xC0 to 0xCF */
    4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0xD0 to 0xDF */
    5, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0,    /* 0xE0 to 0xEF */
    4, 0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0     /* 0xF0 to 0xFF */
};
```

让我们看一个示例，如图 6.4 所示，如果 .OSEventGrp 包含 11001000（二进制）或 0xC8，OSUnMapTbl[.OSEventGrp] 将产生值 3，这对应于 .OSEventGrp 中的位 3，也恰好是 .OSEventTbl[] 中包含第一个非零条目的索引。请注意，位位置假设从右侧开始，位 0 是最右侧的位。同样，如果 .OSEventTbl[3] 包含 00010000（二进制）或 0x10，OSUnMapTbl[.OSEventTbl[3]] 将产生值 4（位 4）。因此，等待任务的优先级（prio）为 28（3 x 8 + 4），这对应于图 6.3 中 .OSEventTbl[] 的编号。





图 6.4 ECB 等待列表示例。

![](img/48effe1f78ef38c2e815fdb3029fd137_188_0.png)

## 6.03 空闲 ECB 列表

要分配的 ECB 数量取决于应用程序所需的信号量、互斥信号量、邮箱和队列的数量。ECB 的数量由 `#define OS_MAX_EVENTS` 确定，该定义位于 `OS_CFG.H` 中。当调用 `OSInit()` 时（参见第 3.12 节，“µC/OS-II 初始化”），所有 ECB 都链接在一个单链表中——即空闲 ECB 列表（图 6.5）。当创建信号量、互斥量、邮箱或队列时，将从该列表中删除一个 ECB 并对其进行初始化。通过调用信号量、互斥量、邮箱或队列服务的 `OS???Del()` 函数，可以将 ECB 返回到空闲 ECB 列表。

图 6.5 空闲 ECB 列表。

![](img/48effe1f78ef38c2e815fdb3029fd137_189_0.png)

可以对 ECB 执行四种常见操作：

- 初始化 ECB，
- 使任务就绪，
- 使任务等待事件，以及
- 因为等待事件超时而使任务就绪。

为避免重复代码从而减小代码体积，分别创建了四个函数来执行这些操作：OS_EventWaitListInit()、OS_EventTaskRdy()、OS_EventWait() 和 OS_EventTO()。

## 6.04 初始化 ECB，OS_EventWaitListInit()

清单 6.6 显示了 OS_EventWaitListInit() 的代码，该函数在创建信号量、互斥量、消息邮箱或消息队列时被调用 [参见 OSSemCreate()、OSMutexCreate()、OSMboxCreate() 或 OSQCreate()]。OS_EventWaitListInit() 所做的一切就是指示没有任务正在等待 ECB。向 OS_EventWaitListInit() 传递一个指向事件控制块的指针，该指针在创建信号量、互斥量、消息邮箱或消息队列时被分配。该代码以内联方式实现，以避免 for 循环的开销。

**清单 6.6 初始化等待列表。**

```c
void  OS_EventWaitListInit (OS_EVENT *pevent)
{
    INT8U  *ptbl;

    pevent->OSEventGrp = 0x00;
    ptbl    = &pevent->OSEventTbl[0];

#if OS_EVENT_TBL_SIZE > 0
    *ptbl++    = 0x00;
#endif

#if OS_EVENT_TBL_SIZE > 1
    *ptbl++    = 0x00;
#endif

#if OS_EVENT_TBL_SIZE > 2
    *ptbl++    = 0x00;
#endif

#if OS_EVENT_TBL_SIZE > 3
    *ptbl++    = 0x00;
#endif

#if OS_EVENT_TBL_SIZE > 4
    *ptbl++    = 0x00;
#endif

#if OS_EVENT_TBL_SIZE > 5
    *ptbl++    = 0x00;
#endif

#if OS_EVENT_TBL_SIZE > 6
    *ptbl++    = 0x00;
#endif

#if OS_EVENT_TBL_SIZE > 7
    *ptbl    = 0x00;
#endif
}
```

## 6.05 使任务就绪，OS_EventTaskRdy()

清单 6.7 显示了 OS_EventTaskRdy() 的代码。当 ECB 被信号化且等待 ECB 的最高优先级任务需要被设置为可运行状态时，信号量、互斥量、消息邮箱或消息队列的 POST 函数会调用此函数。换句话说，OS_EventTaskRdy() 从 ECB 的等待列表中删除最高优先级任务 (HPT)，并使该任务准备好运行。

**清单 6.7 使任务准备好运行。**

```c
INT8U OS_EventTaskRdy (OS_EVENT *pevent, void *msg, INT8U msk)
{
    OS_TCB *ptcb;
    INT8U x;
    INT8U y;
    INT8U bitx;
    INT8U bity;
    INT8U prio;

    y = OSUnMapTbl[pevent->OSEventGrp];
    bity = OSMapTbl[y];
    x = OSUnMapTbl[pevent->OSEventTbl[y]];
    bitx = OSMapTbl[x];
    prio = (INT8U)((y << 3) + x);
    if ((pevent->OSEventTbl[y] &= ~bitx) == 0x00) {
        pevent->OSEventGrp &= ~bity;
    }

    ptcb = OSTCBPrioTbl[prio];
    ptcb->OSTCBDly = 0;
    ptcb->OSTCBEventPtr = (OS_EVENT *)0;

#if ((OS_Q_EN > 0) && (OS_MAX_QS > 0)) || (OS_MBOX_EN > 0)
    ptcb->OSTCBMsg = msg;
#else
    msg = msg;
#endif

    ptcb->OSTCBStat &= ~msk;
    if (ptcb->OSTCBStat == OS_STAT_RDY) {
        OSRdyGrp |= bity;
        OSRdyTbl[y] |= bitx;
    }

    return (prio);
}
```

- L6.7(1) OS_EventTaskRdy() 首先确定 HPT 在 .OSEventTbl[] 中的索引，该索引是 0 到 OS_LOWEST_PRIO/8 + 1 之间的数字。
- L6.7(2) 然后获取 .OSEventGrp 中 HPT 的位掩码（可能的值见表 6.1）。
- L6.7(3)
- L6.7(4) OS_EventTaskRdy() 然后确定任务在 .OSEventTbl[] 中的位位置（0 到 OS_LOWEST_PRIO/8 + 1 之间的值）以及 .OSEventTbl[] 中 HPT 的位掩码（可能的值见表 6.1）。
- L6.7(5) 通过组合 x 和 y 索引来确定要设置为可运行状态的任务的优先级。
- L6.7(6) 此时，您可以从等待列表中提取任务。代码与清单 6.3 中展示的略有不同，但除此之外，其工作方式完全相同。
- L6.7(7) 要就绪的任务的任务控制块 (TCB) 包含需要更改的信息。知道任务的优先级后，您可以获取指向该 TCB 的指针。
- L6.7(8) 因为 HPT 不再等待，您需要确保 OSTimeTick() 不会尝试递减该任务的 .OSTCBDly 值，方法是将 .OSTCBDly 强制设置为 0。
- L6.7(9) 指向 ECB 的指针被强制设置为 NULL，因为 HPT 不再等待此 ECB。
- L6.7(10) 如果 OS_EventTaskRdy() 由消息邮箱和消息队列的 POST 函数调用，则会向 HPT 发送一条消息。该消息作为参数传递，需要放置在任务的 TCB 中。
- L6.7(11) 调用 OS_EventTaskRdy() 时，msk 参数包含适当的位掩码，用于清除 .OSTCBStat 中对应所发信号类型（OS_STAT_SEM、OS_STAT_MUTEX、OS_STAT_MBOX 或 OS_STAT_Q）的位。
- L6.7(12)
- L6.7(13) 如果 .OSTCBStat 表示任务现在可以运行，OS_EventTaskRdy() 会将此任务插入 µC/OS-II 的就绪列表。请注意，该任务可能无法运行，因为它可能已被显式挂起 [参见第 4.07 节，“挂起任务，OSTaskSuspend()”和第 4.08 节，“恢复任务，OSTaskResume()”]。
- L6.7(14) OS_EventTaskRdy() 返回已就绪任务的优先级。

请注意，OS_EventTaskRdy() 在禁用中断的情况下被调用。

## 6.06 使任务等待事件，OS_EventTaskWait()

清单 6.8 显示了 OS_EventTaskWait() 的代码。当任务必须等待 ECB 时，信号量、互斥量、消息邮箱和消息队列的 PEND 函数会调用此函数。换句话说，OS_EventTaskWait() 将当前任务从就绪列表中删除，并将其放入 ECB 的等待列表中。

**清单 6.8 使任务在 ECB 上等待。**

```c
void OS_EventTaskWait (OS_EVENT *pevent)
{
    OSTCBCur->OSTCBEventPtr = pevent;
    if ((OSRdyTbl[OSTCBCur->OSTCBY] &= ~OSTCBCur->OSTCBBitX) == 0x00) {
        OSRdyGrp &= ~OSTCBCur->OSTCBBitY;
    }
    pevent->OSEventTbl[OSTCBCur->OSTCBY] |= OSTCBCur->OSTCBBitX;
    pevent->OSEventGrp |= OSTCBCur->OSTCBBitY;
}
```

- L6.8(1) 将指向 ECB 的指针放置在任务的 TCB 中，将任务与事件控制块关联。
- L6.8(2) 任务从就绪列表中删除。
- L6.8(3) 任务被放入 ECB 的等待列表中。

## 6.07 因超时而使任务就绪，OS_EventTO()

清单 6.9 显示了 OS_EventTO() 的代码。当 OSTimeTick() 已使任务准备好运行时，信号量、互斥量、消息邮箱和消息队列的 PEND 函数会调用此函数，这意味着 ECB 在指定的超时周期内未被信号化。

**清单 6.9 因超时而使任务就绪。**

```c
void OS_EventTO (OS_EVENT *pevent)
{
    if ((pevent->OSEventTbl[OSTCBCur->OSTCBY] &= ~OSTCBCur->OSTCBBitX) == 0x00) {
        pevent->OSEventGrp &= ~OSTCBCur->OSTCBBitY;
    }
    OSTCBCur->OSTCBStat = OS_STAT_RDY;
    OSTCBCur->OSTCBEventPtr = (OS_EVENT *)0;
}
```

- L6.9(1) OS_EventTO() 必须从 ECB 的等待列表中删除任务。代码与清单 6.3 中显示的代码略有不同。但是，它的作用相同。
- L6.9(2) 然后将任务标记为就绪。
- L6.9(3) 最后从任务的 TCB 中删除指向 ECB 的链接。

应该注意的是，OS_EventTO() 也在禁用中断的情况下被调用。





## 信号量管理

µC/OS-II 信号量由两个元素组成：一个用于保存信号量计数（范围 0 到 65,535）的 16 位无符号整数，以及一个等待信号量计数大于 0 的任务列表。µC/OS-II 提供六种服务来访问信号量：OSSemAccept()、OSSemCreate()、OSSemDel()、OSSemPend()、OSSemPost() 和 OSSemQuery()。

要启用 µC/OS-II 信号量服务，必须在 OS_CFG.H 中设置配置常量。具体而言，表 7.1 显示了根据 OS_CFG.H 中配置常量的值来编译哪些服务。应当注意，当 OS_SEM_EN 设置为 0 时，**没有**任何信号量服务被启用。要启用该功能（即服务），只需将配置常量设置为 1。应当注意，OSSemCreate()、OSSemPend() 和 OSSemPost() 不能像其他服务那样单独禁用。这是因为在启用 µC/OS-II 信号量管理时，它们始终是必需的。

| µC/OS-II 信号量服务 | 设置为 1 时在 OS_CFG.H 中启用 |
|---|---|
| OSSemAccept() | OS_SEM_ACCEPT_EN |
| OSSemCreate() | |
| OSSemDel() | OS_SEM_DEL_EN |
| OSSemPend() | |
| OSSemPost() | |
| OSSemQuery() | OS_SEM_QUERY_EN |

# 图 7.1 任务、ISR 和信号量之间的关系。

![](img/48effe1f78ef38c2e815fdb3029fd137_195_0.png)

## 7.00 创建信号量，OSSemCreate()

在使用信号量之前，需要先创建它。通过调用 OSSemCreate() 并指定信号量的初始计数来创建信号量。信号量的初始值可以在 0 到 65,535 之间。如果使用信号量来信号一个或多个事件的发生，通常将信号量初始化为 0。如果使用信号量来访问单个共享资源，则需要将信号量初始化为 1（即将其用作二元信号量）。最后，如果信号量允许应用程序获取 n 个相同资源中的任意一个，则将信号量初始化为 n 并将其用作计数信号量。

创建信号量的代码如清单 7.1 所示。

### 清单 7.1 创建信号量。

```
OS_EVENT *OSSemCreate (INT16U cnt)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    OS_EVENT *pevent;

    if (OSIntNesting > 0) {
        return ((OS_EVENT *)0);
    }

    OS_ENTER_CRITICAL();
    pevent = OSEventFreeList;
    if (OSEventFreeList != (OS_EVENT *)0) {
        OSEventFreeList = (OS_EVENT *)OSEventFreeList->OSEventPtr;
    }
    OS_EXIT_CRITICAL();
    if (pevent != (OS_EVENT *)0) {             (6)
        pevent->OSEventType = OS_EVENT_TYPE_SEM;   (7)
        pevent->OSEventCnt = cnt;                  (8)
        pevent->OSEventPtr = (void *)0;            (9)
        OS_EventWaitListInit(pevent);               (10)
    }
    return (pevent);             (11)
}
```

- L7.1(1) 分配了一个名为 cpu_sr 的局部变量以支持 OS_CRITICAL_METHOD 3。
- L7.1(2) OSSemCreate() 首先确保您不是从 ISR 中调用此函数，因为这是不允许的。所有内核对象都需要从任务级代码或多任务开始之前创建。
- L7.1(3) OSSemCreate() 然后尝试从 ECB 空闲列表中获取一个 ECB（参见图 6.5，第 160 页）。
- L7.1(5) 空闲 ECB 的链表被调整以指向下一个空闲 ECB。
- L7.1(7) 如果可用 ECB，则将 ECB 类型设置为 OS_EVENT_TYPE_SEM。其他 OSSemXxx() 函数调用检查此结构成员以确保 ECB 是正确的类型（即信号量）。这防止您在为消息邮箱创建的 ECB 上调用 OSSemPost()（参见第 10 章，“消息邮箱管理”）。
- L7.1(8) 接下来，将所需的信号量初始计数存储在 ECB 中。
- L7.1(9) 然后将 .OSEventPtr 字段初始化为指向 NULL，因为它不再属于空闲 ECB 链表。
- L7.1(10) 然后通过调用 OS_EventWaitListInit() 初始化等待列表 [参见第 6.04 节，“初始化 ECB，OS_EventWaitListInit()”]。由于正在初始化信号量，没有任务在等待它，因此 OS_EventWaitListInit() 清除 .OSEventGrp 和 .OSEventTbl[]。
- L7.1(11) 最后，OSSemCreate() 返回指向 ECB 的指针。此指针必须在后续调用中用于操作信号量 OSSemAccept()、OSSemDel()、OSSemPend()、OSSemPost() 和 OSSemQuery()。该指针基本上用作信号量的句柄。如果不再存在 ECB，OSSemCreate() 返回 NULL 指针。您应该养成检查返回值的习惯，以确保获得所需的结果。将 NULL 指针传递给 µC/OS-II 不会导致其失败，因为 µC/OS-II 验证参数（仅当 OS_ARG_CHK_EN 设置为 1 时才验证）。

图 7.2 显示了 OSSemCreate() 返回之前 ECB 的内容。

### 图 7.2 OSSemCreate() 返回之前的 ECB。

![](img/48effe1f78ef38c2e815fdb3029fd137_197_0.png)

## 7.01 删除信号量，OSSemDel()

删除信号量的代码如清单 7.2 所示，且仅当 OS_CFG.H 中 OS_SEM_DEL_EN 设置为 1 时，编译器才会生成代码。必须谨慎使用此函数，因为多个任务可能尝试访问已删除的信号量。应始终非常小心地使用此函数。一般来说，在删除信号量之前，应先删除所有访问该信号量的任务。

### 清单 7.2 删除信号量。

```
OS_EVENT *OSSemDel (OS_EVENT *pevent, INT8U opt, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    BOOLEAN    tasks_waiting;

    if (OSIntNesting > 0) {
        *err = OS_ERR_DEL_ISR;
        return (pevent);
    }

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        *err = OS_ERR_PEVENT_NULL;
        return (pevent);
    }

    if (pevent->OSEventType != OS_EVENT_TYPE_SEM) {
        *err = OS_ERR_EVENT_TYPE;
        return (pevent);
    }
#endif
    OS_ENTER_CRITICAL();
    if (pevent->OSEventGrp != 0x00) {
        tasks_waiting = TRUE;
    } else {
        tasks_waiting = FALSE;
    }

    switch (opt) {
    case OS_DEL_NO_PEND:
        if (tasks_waiting == FALSE) {
            pevent->OSEventType = OS_EVENT_TYPE_UNUSED;
            pevent->OSEventPtr = OSEventFreeList;
            OSEventFreeList = pevent;
            OS_EXIT_CRITICAL();
            *err = OS_NO_ERR;
            return ((OS_EVENT *)0);
        } else {
            OS_EXIT_CRITICAL();
            *err = OS_ERR_TASK_WAITING;
            return (pevent);
        }
    case OS_DEL_ALWAYS:
        while (pevent->OSEventGrp != 0x00) {
            OS_EventTaskRdy(pevent, (void *)0, OS_STAT_SEM);
        }
        pevent->OSEventType = OS_EVENT_TYPE_UNUSED;
        pevent->OSEventPtr = OSEventFreeList;
        OSEventFreeList = pevent;
        OS_EXIT_CRITICAL();
        if (tasks_waiting == TRUE) {
            OS_Sched();
        }
        *err = OS_NO_ERR;
        return ((OS_EVENT *)0);
    default:
        OS_EXIT_CRITICAL();
        *err = OS_ERR_INVALID_OPT;
        return (pevent);
    }
}
```

- L7.2(1) OSSemDel() 首先确保此函数不是从 ISR 中调用的，因为这是不允许的。
- L7.2(3) OSSemDel() 验证 pevent 以确保它不是 NULL 指针，并且它指向作为信号量创建的 ECB。
- L7.2(4) OSSemDel() 然后确定是否有任何任务正在等待信号量。标志 tasks_waiting 相应地设置。

根据调用中指定的选项（即 opt），OSSemDel() 要么仅在没有任务挂起于信号量时删除信号量（opt == OS_DEL_NO_PEND），要么即使有任务在等待也删除信号量（opt == OS_DEL_ALWAYS）。

- L7.2(7) 当 opt 设置为 OS_DEL_NO_PEND 且没有任务正在等待信号量时，OSSemDel() 将 ECB 标记为未使用，并将 ECB 返回到 ECB 空闲列表。此操作允许创建另一个信号量（或任何其他基于 ECB 的对象）。
- L7.2(8) 应当注意，OSSemDel() 返回 NULL 指针，因为此时不应再通过原始指针访问信号量。如果有任务正在等待信号量，OSSemDel() 返回错误代码（即 OS_ERR_TASK_WAITING），因为指定 OS_DEL_NO_PEND 表示您不希望在有任务等待信号量时删除信号量。




- L7.2(9)

- L7.2(10) 当 opt 设置为 OS_DEL_ALWAYS 时，所有在信号量上等待的任务都会被就绪。每个任务都认为它可以访问信号量。当然，这是一个危险的结果，因为拥有信号量的整个目的可能是为了防止对资源的多次访问。

- L7.2(11)

- L7.2(12) 在所有挂起的任务都被就绪后，OSSemDel() 将 ECB 标记为未使用，并将 ECB 返回到 ECB 的空闲列表中。

- L7.2(13) 仅当有任务在信号量上等待时才会调用调度器。

- L7.2(14) 同样，你应该注意 OSSemDel() 返回一个 NULL 指针，因为此时不应再通过原始指针访问信号量。

## 7.02 等待信号量（阻塞），OSSemPend()

等待信号量的代码如清单 7.3 所示。

### 清单 7.3 等待信号量。

```
void  OSSemPend (OS_EVENT *pevent, INT16U timeout, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif


if (OSIntNesting > 0) {
    *err = OS_ERR_PEND_ISR;
    return;
}

#if OS_ARG_CHK_EN > 0
if (pevent == (OS_EVENT *)0) {
    *err = OS_ERR_PEVENT_NULL;
    return;
}

if (pevent->OSEventType != OS_EVENT_TYPE_SEM) {
    *err = OS_ERR_EVENT_TYPE;
    return;
}
#endif

OS_ENTER_CRITICAL();
if (pevent->OSEventCnt > 0) {
    pevent->OSEventCnt--;
    OS_EXIT_CRITICAL();
    *err = OS_NO_ERR;
    return;
}
OSTCBCur->OSTCBStat |= OS_STAT_SEM;
OSTCBCur->OSTCBDly = timeout;
OS_EventTaskWait(pevent);
OS_EXIT_CRITICAL();
OS_Sched();
OS_ENTER_CRITICAL();
if (OSTCBCur->OSTCBStat & OS_STAT_SEM) {
    OS_EventTO(pevent);
    OS_EXIT_CRITICAL();
    *err = OS_TIMEOUT;
    return;
}
OSTCBCur->OSTCBEventPtr = (OS_EVENT *)0;
OS_EXIT_CRITICAL();
*err = OS_NO_ERR;
```

- L7.3(1) OSSemPend() 检查是否由 ISR 调用了该函数。从 ISR 调用 OSSemPend() 没有意义，因为 ISR 不能被挂起等待。相反，你应该调用 OSSemAccept()（参见第 7.04 节，“不等待获取信号量（非阻塞），OSSemAccept()”）。

- L7.3(3) 如果 OS_ARG_CHK_EN 设置为 1，OSSemPend() 会检查 pevent 不是 NULL 指针，并且 OSSemCreate() 已经创建了 ECB。

- L7.3(6) 如果信号量可用（其计数非零），则计数递减，函数返回带有表示成功的错误代码给调用者。如果你的代码调用 OSSemPend()，你希望出现这种结果，因为它表明你的代码可以继续并访问资源（如果 OSSemPend() 用于保护共享资源）。这也恰好是通过 OSSemPend() 的最快路径。

- L7.3(6) 如果信号量不可用（计数为零），OSSemPend() 检查是否由 ISR 调用了该函数。从 ISR 调用 OSSemPend() 没有意义，因为 ISR 不能被挂起等待。相反，你应该调用 OSSemAccept() [参见第 7.04 节，“不等待获取信号量（非阻塞），OSSemAccept()”]。我决定添加此检查以防万一。

如果信号量计数为零，调用任务需要被挂起，直到另一个任务（或 ISR）发出信号量信号 [参见第 7.03 节，“发出信号量信号，OSSemPost()”]。OSSemPend() 允许你将超时值（以整数滴答数为单位）作为其参数之一（即 timeout）指定。此功能可用于避免无限期等待信号量。如果传递的值非零，OSSemPend() 将挂起任务，直到信号量被发出信号或指定的超时周期过期。请注意，超时值为 0 表示任务愿意永远等待信号量被发出信号。

- L7.3(7) 为了挂起调用任务，OSSemPend() 在任务的 TCB 中设置状态标志，以指示任务正在等待信号量而被挂起。

- L7.3(8) 超时值也存储在 TCB 中，以便 OSTimeTick() 可以对其递减。你应该回顾（参见第 3.11 节，“时钟滴答”）OSTimeTick() 会在计数非零时递减每个创建任务的 .OSTCBDly 字段。

- L7.3(9) 将任务挂起的实际工作由 OS_EventTaskWait() 完成 [参见第 6.06 节，“使任务等待事件，OS_EventTaskWait()”]。

- L7.3(10) 因为调用任务不再处于可运行状态，所以调用调度器来运行下一个最高优先级的可运行任务。就你的任务而言，它调用了 OSSemPend()，并且不知道自己被挂起，直到信号量被发出信号。

- L7.3(11) 当信号量被发出信号（或超时周期过期）时，OSSemPend() 在 OS_Sched() 调用后立即恢复执行。然后 OSSemPend() 检查 TCB 状态标志是否仍然设置，以指示任务正在等待信号量。如果任务仍在等待信号量，则它不可能已被 OSSemPost() 调用发出信号。事实上，该任务必须已被 OSTimeTick() 就绪，表明超时周期已过期。

- L7.3(12)

- L7.3(13) 在这种情况下，通过调用 OS_EventTO() 将任务从信号量的等待列表中移除，并向调用 OSSemPend() 的任务返回错误代码，以指示发生了超时。如果任务 TCB 中的状态标志没有设置 OS_STAT_SEM 位，则信号量必定已由 OSSemPost() 发出信号 [参见第 7.03 节，“发出信号量信号，OSSemPost()”]，并且调用 OSSemPend() 的任务现在可以断定它拥有信号量。

- L7.3(14) 最后，移除对 ECB 的链接。

## 7.03 发出信号量信号，OSSemPost()

发出信号量信号的代码如清单 7.4 所示。

### 清单 7.4 发出信号量信号。

```
INT8U OSSemPost (OS_EVENT *pevent)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
    if (pevent->OSEventType != OS_EVENT_TYPE_SEM) {
        return (OS_ERR_EVENT_TYPE);
    }
#endif
OS_ENTER_CRITICAL();
if (pevent->OSEventGrp != 0x00) {
    OS_EventTaskRdy(pevent, (void *)0, OS_STAT_SEM);
    OS_EXIT_CRITICAL();
    OS_Sched();
    return (OS_NO_ERR);
}
if (pevent->OSEventCnt < 65535) {
    pevent->OSEventCnt++;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
OS_EXIT_CRITICAL();
return (OS_SEM_OVF);
}
```

- L7.4(1)

- L7.4(2) 如果 OS_ARG_CHK_EN 设置为 1，OSSemPost() 会检查 pevent 不是 NULL 指针，并且 pevent 指向的 ECB 已由 OSSemCreate() 创建。

- L7.4(3) 然后 OSSemPost() 检查是否有任何任务在等待信号量。当 ECB 中的 .OSEventGrp 字段包含非零值时，表示有任务在等待。

- L7.4(4)

- L7.4(5) OS_EventTaskRdy() 从等待列表中移除等待信号量的最高优先级任务 [参见第 6.05 节，“使任务就绪，OS_EventTaskRdy()”]。该任务处于可运行状态。然后调用 OS_Sched() 以查看被就绪的任务是否现在是最高优先级的可运行任务。如果是，则会发生上下文切换 [仅当 OSSemPost() 从任务中调用时]，并执行被就绪的任务。换句话说，调用 OSSemPost() 的任务不会继续执行，因为 OSSemPost() 使一个更重要的任务处于可运行状态，µC/OS-II 因此恢复该任务的执行。如果被就绪的任务不是最高优先级任务，OS_Sched() 返回，调用 OSSemPost() 的任务继续执行。

- L7.4(6)
- L7.4(7) 如果没有任务在等待信号量，则信号量计数简单地递增。请注意，µC/OS-II 中的计数信号量使用 16 位变量实现，OSSemPost() 确保信号量不会溢出。

需要注意的是，如果 ISR 调用 OSSemPost()，则不会发生上下文切换，因为从 ISR 进行上下文切换只能在 OSIntExit() 在最后一个嵌套 ISR 完成时被调用时发生（参见第 3.10 节，“µC/OS-II 下的中断”）。

## 7.04 不等待获取信号量（非阻塞），OSSemAccept()

如果信号量不可用，可以在不挂起任务的情况下获取信号量。此操作通过调用 OSSemAccept() 完成，如清单 7.5 所示。

### 清单 7.5 不等待获取信号量。

```
INT16U OSSemAccept (OS_EVENT *pevent)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif
INT16U cnt;

#if OS_ARG_CHK_EN > 0
if (pevent == (OS_EVENT *)0) {
return (0);
}
if (pevent->OSEventType != OS_EVENT_TYPE_SEM) {
return (0);
}
#endif
OS_ENTER_CRITICAL();
cnt = pevent->OSEventCnt;
if (cnt > 0) {
pevent->OSEventCnt--;
}
OS_EXIT_CRITICAL();
return (cnt);
}
```


- L7.5(1)
- L7.5(2) 如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSSemAccept() 首先检查 pevent 不是 NULL 指针，并且 pevent 所指向的 ECB 已由 OSSemCreate() 创建。
- L7.5(3)
- L7.5(4) OSSemAccept() 随后获取当前信号量计数，以确定信号量是否可用（即非零值）。
- L7.5(5) 仅当信号量可用时，计数才会递减。
- L7.5(6) 最后，信号量的原始计数会返回给调用者。

调用 OSSemAccept() 的代码需要检查返回值。返回值为零表示信号量不可用；非零值表示信号量可用。此外，非零值向调用者指示可用资源的数量。请记住，在这种情况下，一个资源已分配给调用任务，因为计数已递减。

ISR 可以使用 OSSemAccept()。但是，不建议在任务和 ISR 之间共享信号量。信号量应为任务级对象。如果信号量用作 ISR 和任务之间的信令对象，则 ISR 应仅向信号量执行 POST 操作。

## 7.05 获取信号量状态，OSSemQuery()

OSSemQuery() 允许您的应用程序对用作信号量的 ECB 拍摄快照（清单 7.6）。OSSemQuery() 接收两个参数：pevent 包含指向信号量的指针，该指针由 OSSemCreate() 在创建信号量时返回；pdata 是指向数据结构（OS_SEM_DATA，参见 µC/OS-II.H）的指针，该结构包含有关信号量的信息。因此，您的应用程序需要分配 OS_SEM_DATA 类型的变量，用于接收所需信号量的信息。我决定使用新的数据结构，因为调用者只应关注信号量特定数据，而不是更通用的 OS_EVENT 数据结构（后者包含两个额外字段：.OSEventType 和 .OSEventPtr）。OS_SEM_DATA 包含当前信号量计数（.OSCnt）和等待信号量的任务列表（.OSEventTbl[] 和 .OSEventGrp）。

### 清单 7.6 获取信号量的状态

```
INT8U OSSemQuery (OS_EVENT *pevent, OS_SEM_DATA *pdata)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif
INT8U *psrc;
INT8U *pdest;
#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
    if (pevent->OSEventType != OS_EVENT_TYPE_SEM) {
        return (OS_ERR_EVENT_TYPE);
    }
#endif
OS_ENTER_CRITICAL();
pdata->OSEventGrp = pevent->OSEventGrp;
psrc    = &pevent->OSEventTbl[0];
pdest   = &pdata->OSEventTbl[0];
#if OS_EVENT_TBL_SIZE > 0
    *pdest++ = *psrc++;
#endif
#if OS_EVENT_TBL_SIZE > 1
    *pdest++ = *psrc++;
#endif
#if OS_EVENT_TBL_SIZE > 2
    *pdest++ = *psrc++;
#endif
#if OS_EVENT_TBL_SIZE > 3
    *pdest++ = *psrc++;
#endif
#if OS_EVENT_TBL_SIZE > 4
    *pdest++ = *psrc++;
#endif
#if OS_EVENT_TBL_SIZE > 5
    *pdest++ = *psrc++;
#endif
#if OS_EVENT_TBL_SIZE > 6
    *pdest++ = *psrc++;
#endif
#if OS_EVENT_TBL_SIZE > 7
    *pdest        = *psrc;
#endif
    pdata->OSCnt   = pevent->OSEventCnt;       (4)
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

- L7.6(1)
- L7.6(2) 与往常一样，如果 OS_ARG_CHK_EN 设置为 1，OSSemQuery() 会检查 pevent 不是 NULL 指针，并且它指向包含信号量的 ECB。
- L7.6(3) OSSemQuery() 随后将等待列表从 OS_EVENT 结构复制到 OS_SEM_DATA 结构。应注意，我决定将复制作为内联代码而非使用循环，以出于性能考虑。
- L7.6(4) 最后，OSSemQuery() 将当前信号量计数从 OS_EVENT 结构复制到 OS_SEM_DATA 结构。

# 互斥信号量

互斥信号量（*互斥信号量*）由任务用于独占访问资源。互斥信号量是二进制信号量，在 µC/OS-II 提供的常规信号量机制之外具有附加功能。

您的应用程序代码使用互斥信号量来减少第 2.16 节中描述的优先级反转问题。当低优先级任务拥有高优先级任务所需的资源时，就会发生优先级反转。为了减少优先级反转，内核可以将较低优先级任务的优先级提高到较高优先级任务的优先级，直到较低优先级任务释放资源。

为了实现互斥信号量，实时内核需要提供支持同一优先级下多个任务的功能。不幸的是，µC/OS-II 不允许同一优先级下存在多个任务。然而，有办法绕过此问题。如果互斥信号量保留一个优先级，该优先级位于需要访问互斥信号量的最高优先级任务之上，以允许较低优先级任务提升优先级，会怎样？

让我们通过一个示例来说明 µC/OS-II 互斥信号量的工作原理。清单 8.1 显示了三个可能需要访问公共资源的任务。要访问资源，每个任务都必须挂起在互斥信号量 ResourceMutex 上。任务 #1 具有最高优先级（10），任务 #2 具有中等优先级（15），任务 #3 具有最低优先级（20）。一个位于最高任务优先级之上的未使用优先级（即优先级 9）被保留为优先级继承优先级（PIP）。

## 清单 8.1 互斥信号量使用示例

```
OS_EVENT *ResourceMutex;
OS_STK   TaskPrio10Stk[1000];
OS_STK   TaskPrio15Stk[1000];
OS_STK   TaskPrio20Stk[1000];
```

```
void main (void)
{
    INT8U err;

    OSInit();                                               (1)
    -------- Application Initialization --------
    OSMutexCreate(9, &err);                                 (2)
    OSTaskCreate(TaskPrio10, (void *)0, &TaskPrio10Stk[999], 10); (3)
    OSTaskCreate(TaskPrio15, (void *)0, &TaskPrio15Stk[999], 15);
    OSTaskCreate(TaskPrio20, (void *)0, &TaskPrio20Stk[999], 20);
    -------- Application Initialization --------
    OSStart();                                              (4)
}
```

```
void TaskPrio10 (void *pdata)                               /* Task #1 */
{
    INT8U err;

    pdata = pdata;
    while (1) {
    -------- Application Code --------
    OSMutexPend(ResourceMutex, 0, &err);
    ----- Access common resource -----
    OSMutexPost(ResourceMutex);
    -------- Application Code --------
    }
}
```

```
void TaskPrio15 (void *pdata)
/* Task #2 */
{
    INT8U err;

    pdata = pdata;
    while (1) {
        -------- Application Code --------
        OSMutexPend(ResourceMutex, 0, &err);
        ----- Access common resource -----
        OSMutexPost(ResourceMutex);
        -------- Application Code --------
    }
}

void TaskPrio20 (void *pdata)
/* Task #3 */
{
    INT8U err;

    pdata = pdata;
    while (1) {
        -------- Application Code --------
        OSMutexPend(ResourceMutex, 0, &err);
        ----- Access common resource -----
        OSMutexPost(ResourceMutex);
        -------- Application Code --------
    }
}
```

- L8.1(2) 如 main() 所示，µC/OS-II 已初始化，并通过调用 OSMutexCreate() 创建了一个互斥信号量。应注意，OSMutexCreate() 传递了 PIP（即 9）。

- L8.1(4) 随后创建三个任务，并启动 µC/OS-II。

假设此应用程序已运行一段时间，并且在某个时刻，任务 #3 首先访问公共资源并因此获取互斥信号量。任务 #3 运行一段时间后，被任务 #1 抢占。任务 #1 需要该资源，因此尝试获取互斥信号量（通过调用 OSMutexPend()）。在这种情况下，OSMutexPend() 注意到高优先级任务需要该资源，因此将任务 #3 的优先级提高到 9，这迫使上下文切换回任务 #3。任务 #3 继续执行，并希望尽快释放资源。使用完资源后，任务 #3 调用 OSMutexPost() 来释放互斥信号量。OSMutexPost() 注意到互斥信号量之前由一个优先级被提高的较低优先级任务拥有，因此将任务 #3 返回其原始优先级。OSMutexPost() 注意到高优先级任务（即任务 #1）需要访问该资源，将资源分配给任务 #1，并执行上下文切换到任务 #1。

µC/OS-II 的互斥信号量由三个元素组成：一个指示互斥信号量是否可用的标志（0 或 1）、一个用于分配给拥有互斥信号量的任务的优先级（以防高优先级任务尝试获取互斥信号量），以及等待互斥信号量的任务列表。

µC/OS-II 提供六种服务来访问互斥信号量：OSMutexCreate()、OSMutexDel()、OSMutexPend()、OSMutexPost()、OSMutexAccept() 和 OSMutexQuery()。

要启用 µC/OS-II 互斥信号量服务，必须在 OS_CFG.H 中设置配置常量。具体来说，表 8.1 显示了基于 OS_CFG.H 中配置常量的值而编译哪些服务。应注意，当 OS_MUTEX_EN 设置为 0 时，未启用任何互斥信号量服务。要启用表 8.1 中列出的特定功能（即服务），请将配置常量设置为 1。应注意，OSMutexCreate()、OSMutexPend() 和 OSMutexPost() 不能像其他服务那样单独禁用。这是因为在启用 µC/OS-II 的互斥信号量管理时，始终需要它们。

| µC/OS-II 互斥信号量服务 | 在 OS_CFG.H 中设置为 1 时启用 |
|---|---|
| OSMutexAccept() | OS_MUTEX_ACCEPT_EN |
| OSMutexCreate() | |
| OSMutexDel() | OS_MUTEX_DEL_EN |
| OSMutexPend() | |
| OSMutexPost() | |
| OSMutexQuery() | OS_MUTEX_QUERY_EN |

图 8.1 显示了一个流程图，以说明任务与互斥信号量之间的关系。互斥信号量只能由任务访问。应注意，用于表示互斥信号量的符号是一把钥匙。钥匙符号表明互斥信号量用于访问共享资源。

![](img/48effe1f78ef38c2e815fdb3029fd137_211_0.png)





## 8.00 创建互斥量，OSMutexCreate()

互斥量在使用前需要先创建。创建互斥量通过调用 OSMutexCreate() 完成。互斥量的初始值始终设置为 1，表示资源可用。创建互斥量的代码如清单 8.2 所示。

### 清单 8.2 创建互斥量。

```c
OS_EVENT *OSMutexCreate (INT8U prio, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_EVENT *pevent;

if (OSIntNesting > 0) {                          (1)
    *err = OS_ERR_CREATE_ISR;
    return ((OS_EVENT *)0);
}

#if OS_ARG_CHK_EN
    if (prio >= OS_LOWEST_PRIO) {                (2)
        *err = OS_PRIO_INVALID;
        return ((OS_EVENT *)0);
    }
#endif

    OS_ENTER_CRITICAL();
    if (OSTCBPrioTbl[prio] != (OS_TCB *)0) {     (3)
        *err = OS_PRIO_EXIST;
        OS_EXIT_CRITICAL();
        return ((OS_EVENT *)0);
    }

    OSTCBPrioTbl[prio] = (OS_TCB *)1;            (4)
    pevent             = OSEventFreeList;        (5)
    if (pevent == (OS_EVENT *)0) {
        OSTCBPrioTbl[prio] = (OS_TCB *)0;
        OS_EXIT_CRITICAL();
        *err             = OS_ERR_PEVENT_NULL;
        return (pevent);
    }

    OSEventFreeList   = (OS_EVENT *)OSEventFreeList->OSEventPtr; (6)
    OS_EXIT_CRITICAL();
}

pevent->OSEventType = OS_EVENT_TYPE_MUTEX;                                 (7)
pevent->OSEventCnt  = (prio << 8) | OS_MUTEX_AVAILABLE;                    (8)
pevent->OSEventPtr  = (void *)0;                                           (9)
OSEventWaitListInit(pevent);                                               (10)
*err                = OS_NO_ERR;
return (pevent);                                                           (11)
}
```

- L8.2(1) OSMutexCreate() 首先确保不会从 ISR 中调用，因为这是不允许的。
- L8.2(2) OSMutexCreate() 随后验证 PIP 是否在有效范围内，基于你在 OS_CFG.H 中为应用程序确定的最低优先级。
- L8.2(3) OSMutexCreate() 随后检查是否已有任务分配给 PIP。OSTCBPrioTbl[] 中的 NULL 指针表示 PIP 可用。
- L8.2(4) 如果条目可用，OSMutexCreate() 通过在 OSTCBPrioTbl[prio] 中放置非 NULL 指针来保留优先级。此操作防止你使用此优先级创建其他任务或其他互斥量。
- L8.2(5) OSMutexCreate() 随后尝试从 ECB 空闲列表中获取一个事件控制块（ECB）。
- L8.2(6) 空闲 ECB 的链表被调整以指向下一个空闲 ECB。
- L8.2(7) 如果 ECB 可用，ECB 类型被设置为 OS_EVENT_TYPE_MUTEX。其他 µC/OS-II 服务检查此字段以确保 ECB 为正确类型。此检查防止你例如在创建为消息邮箱用途的 ECB 上调用 OSMutexPost()。
- L8.2(8) OSMutexCreate() 随后将互斥量值设置为可用，并存储 PIP。

值得注意的是，.OSEventCnt 字段的用法不同。具体来说，.OSEventCnt 的高 8 位用于保存互斥量的值（当资源可用时为 0xFF）或拥有互斥量的任务的优先级（0 到 62 之间的值）。这种配置避免了在 OS_EVENT 结构中添加额外字段，从而减少了 µC/OS-II 所需的 RAM 容量。

- L8.2(9) 因为互斥量正在初始化，没有任务在等待它。
- L8.2(10) 随后通过调用 OSEventWaitListInit() 初始化等待列表。
- L8.2(11) 最后，OSMutexCreate() 返回一个指向 ECB 的指针。此指针必须在后续用于操作互斥量的调用中使用（OSMutexPend()、OSMutexPost()、OSMutexAccept()、OSMutexDel() 和 OSMutexQuery()）。该指针用作互斥量的句柄。如果没有更多 ECB，OSMutexCreate() 将返回一个 NULL 指针。

### 图 8.2 OSMutexCreate() 返回前的 ECB。

![](img/48effe1f78ef38c2e815fdb3029fd137_214_0.png)

## 8.01 删除互斥量，OSMutexDel()

删除互斥量的代码如清单 8.3 所示，此服务仅在 OS_CFG.H 中将 OS_MUTEX_DEL_EN 设置为 1 时可用。使用此函数很危险，因为多个任务可能尝试访问已删除的互斥量。你应始终非常小心地使用此函数。一般来说，在删除互斥量之前，你应先删除所有可以访问该互斥量的任务。

### 清单 8.3 删除互斥量。

```c
OS_EVENT *OSMutexDel (OS_EVENT *pevent, INT8U opt, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    BOOLEAN tasks_waiting;

    if (OSIntNesting > 0) {
        *err = OS_ERR_DEL_ISR;
        return (pevent);
    }

#if OS_ARG_CHK_EN
    if (pevent == (OS_EVENT *)0) {
        *err = OS_ERR_PEVENT_NULL;
        return (pevent);
    }

    if (pevent->OSEventType != OS_EVENT_TYPE_MUTEX) {
        OS_EXIT_CRITICAL();
        *err = OS_ERR_EVENT_TYPE;
        return (pevent);
    }
#endif
OS_ENTER_CRITICAL();
if (pevent->OSEventGrp != 0x00) {
    tasks_waiting = TRUE;
} else {
    tasks_waiting = FALSE;
}
switch (opt) {
case OS_DEL_NO_PEND:
    if (tasks_waiting == FALSE) {
        pevent->OSEventType = OS_EVENT_TYPE_UNUSED;
        pevent->OSEventPtr = OSEventFreeList;
        OSEventFreeList = pevent;
        OS_EXIT_CRITICAL();
        *err = OS_NO_ERR;
        return ((OS_EVENT *)0);
    } else {
        OS_EXIT_CRITICAL();
        *err = OS_ERR_TASK_WAITING;
        return (pevent);
    }
case OS_DEL_ALWAYS:
    while (pevent->OSEventGrp != 0x00) {
        OS_EventTaskRdy(pevent, (void *)0, OS_STAT_MUTEX);
    }
    pevent->OSEventType = OS_EVENT_TYPE_UNUSED;
    pevent->OSEventPtr = OSEventFreeList;
    OSEventFreeList = pevent;
    OS_EXIT_CRITICAL();
    if (tasks_waiting == TRUE) {
        OS_Sched();
    }
    *err = OS_NO_ERR;
    return ((OS_EVENT *)0);
default:
    OS_EXIT_CRITICAL();
    *err = OS_ERR_INVALID_OPT;
    return (pevent);
}
}
```

- L8.3(1) OSMutexDel() 确保此函数不会从 ISR 中调用，因为这是不允许的。
- L8.3(3) 随后检查传递给它的参数——pevent 不能是 NULL 指针，且 pevent 需指向一个互斥量。
- L8.3(4) OSMutexDel() 随后确定是否有任务在等待互斥量。标志 tasks_waiting 相应地被设置。

根据调用中指定的选项（即 opt），OSMutexDel() 要么仅在没有任务挂起于互斥量时删除互斥量（opt == OS_DEL_NO_PEND），要么即使有任务在等待也删除互斥量（opt == OS_DEL_ALWAYS）。

- L8.3(7) 当 opt 设置为 OS_DEL_NO_PEND 且没有任务在等待互斥量时，OSMutexDel() 将 ECB 标记为未使用，并将 ECB 返回到 ECB 空闲列表。此过程允许创建另一个互斥量（或任何其他基于 ECB 的对象）。你应注意，OSMutexDel() 返回一个 NULL 指针 [L8.3(8)]，因为此时互斥量不应再通过原始指针访问。
- L8.3(10) 当 opt 设置为 OS_DEL_ALWAYS 时，所有等待互斥量的任务都被就绪。每个任务都认为它拥有互斥量的访问权限。当然，这是一个危险的结果，因为拥有互斥量的整个目的就是防止对资源的多次访问。同样，你应在删除互斥量之前删除所有可以访问该互斥量的任务。
- L8.3(12) 在所有挂起任务被就绪后，OSMutexDel() 将 ECB 标记为未使用，并将 ECB 返回到 ECB 空闲列表。
- L8.3(13) 仅当有任务在等待互斥量时才调用调度器。
- L8.3(14) 你应注意，OSMutexDel() 返回一个 NULL 指针，因为此时互斥量不应再通过原始指针访问。

## 8.02 等待互斥量（阻塞），OSMutexPend()

等待互斥量的代码如清单 8.4 所示。

### 清单 8.4 等待互斥量。

```c
void OSMutexPend (OS_EVENT *pevent, INT16U timeout, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    INT8U      pip;
    INT8U      mprio;
    BOOLEAN    rdy;
    OS_TCB    *ptcb;

    if (OSIntNesting > 0) {
        *err = OS_ERR_PEND_ISR;
        return;
    }

#if OS_ARG_CHK_EN
    if (pevent == (OS_EVENT *)0) {
        *err = OS_ERR_PEVENT_NULL;
        return;
    }
#endif

    OS_ENTER_CRITICAL();
#if OS_ARG_CHK_EN
    if (pevent->OSEventType != OS_EVENT_TYPE_MUTEX) {
        OS_EXIT_CRITICAL();
        *err = OS_ERR_EVENT_TYPE;
        return;
    }
#endif
    if (((INT8U)(pevent->OSEventCnt & OS_MUTEX_KEEP_LOWER_8) == OS_MUTEX_AVAILABLE) {
        pevent->OSEventCnt &= OS_MUTEX_KEEP_UPPER_8;
        pevent->OSEventCnt |= OSTCBCur->OSTCBPrio;
        pevent->OSEventPtr  = (void *)OSTCBCur;
        OS_EXIT_CRITICAL();
        *err = OS_NO_ERR;
        return;
    }
}
```





### 清单 8.4 等待互斥量。（续）

```
pip = (INT8U)(pevent->OSEventCnt >> 8);
mprio = (INT8U)(pevent->OSEventCnt & OS_MUTEX_KEEP_LOWER_8);
ptcb = (OS_TCB *)(pevent->OSEventPtr);

if (ptcb->OSTCBPrio != pip && mprio > OSTCBCur->OSTCBPrio) {
    if ((OSRdyTbl[ptcb->OSTCBY] & ptcb->OSTCBBitX) != 0x00) {

    if ((OSRdyTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0x00) {
        OSRdyGrp &= ~ptcb->OSTCBBitY;
    }

    rdy = TRUE;
    } else {
    rdy = FALSE;
    }

    ptcb->OSTCBPrio = pip;
    ptcb->OSTCBY = ptcb->OSTCBPrio >> 3;
    ptcb->OSTCBBitY = OSMapTbl[ptcb->OSTCBY];
    ptcb->OSTCBX = ptcb->OSTCBPrio & 0x07;
    ptcb->OSTCBBitX = OSMapTbl[ptcb->OSTCBX];
    if (rdy == TRUE) {
        OSRdyGrp |= ptcb->OSTCBBitY;
        OSRdyTbl[ptcb->OSTCBY] |= ptcb->OSTCBBitX;
    }

    OSTCBPrioTbl[pip] = (OS_TCB *)ptcb;
}

OSTCBCur->OSTCBStat |= OS_STAT_MUTEX;
OSTCBCur->OSTCBDly = timeout;
OS_EventTaskWait(pevent);
OS_EXIT_CRITICAL();
OS_Sched();
OS_ENTER_CRITICAL();
if (OSTCBCur->OSTCBStat & OS_STAT_MUTEX) {
    OS_EventTO(pevent);
    OS_EXIT_CRITICAL();
    *err = OS_TIMEOUT;
    return;
}

OSTCBCur->OSTCBEventPtr = (OS_EVENT *)0;
OS_EXIT_CRITICAL();
*err = OS_NO_ERR;
}
```

- L8.4(1) 与所有 μC/OS-II 挂起调用一样，OSMutexPend() 不能从 ISR 中调用，因此 OSMutexPend() 首先检查此条件。

假设配置常量 OS_ARG_CHK_EN 设置为 1，OSMutexPend() 确保句柄 pevent 不是 NULL 指针，并且 OSMutexCreate() 已创建所指向的 ECB。

如果 .OSEventCnt 的低 8 位设置为 0xFF（即 OS_MUTEX_AVAILABLE），则互斥量可用。如果是这种情况，OSMutexPend() 将互斥量授予调用任务，并将 .OSEventCnt 的低 8 位设置为调用任务的优先级。

OSMutexPend() 随后将 .OSEventPtr 设置为指向调用任务的 TCB 并返回。此时，调用者可以继续访问资源，因为返回错误代码设置为 OS_NO_ERR。显然，如果你想要互斥量，这就是你想要的结果。这也恰好是通过 OSMutexPend() 的最快（正常）路径。

如果互斥量由另一个任务拥有，则调用任务需要进入睡眠状态，直到另一个任务释放互斥量 [参见 OSMutexPost()]。OSMutexPend() 允许你将超时值作为其参数之一（即 timeout）。此功能有助于避免无限期等待互斥量。如果传递的值非零，则 OSMutexPend() 将挂起任务，直到互斥量被信号或指定的超时期过期。请注意，超时值为 0 表示任务愿意永远等待互斥量被信号。

在调用任务进入睡眠之前，OSMutexPend() 提取互斥量的 PIP、拥有互斥量的任务的优先级以及指向拥有互斥量的任务的 TCB 的指针。

如果所有者的优先级较低（数值更大）低于调用 OSMutexPend() 的任务，则拥有互斥量的任务的优先级将提升至互斥量的 PIP。此操作允许互斥量的所有者更早释放互斥量。

OSMutexPend() 随后确定拥有互斥量的任务是否准备好运行。

如果任务准备好运行，则该任务不再在所有者的优先级上准备好运行，并且设置标志 rdy 以指示互斥量所有者之前准备好运行。

如果任务之前未准备好运行，则相应地设置 rdy。设置该标志的原因是确定是否需要在新的、更高的优先级（即 PIP）上使任务准备好运行。

OSMutexPend() 随后在 PIP 上计算任务控制块（TCB）元素。你应该注意，我本可以在创建互斥量时将此信息保存在 OS_EVENT 数据结构中，以节省处理时间。但是，保存此信息将意味着每个 OS_EVENT 实例化需要额外的 RAM。

根据这些信息和 rdy 标志的状态，我们确定互斥量所有者是否需要在 PIP 上准备好运行。

- L8.4(18) 要使调用任务进入睡眠，OSMutexPend() 在任务的 TCB 中设置状态标志，以指示任务在等待互斥量时被挂起。

- L8.4(19) 超时值也存储在 TCB 中，以便 OSTimeTick() 可以对其递减。你应该回顾，OSTimeTick() 会递减每个创建任务的 .OSTCBDly 字段，前提是它们非零。

- L8.4(20) 使任务进入睡眠的实际工作由 OS_EventTaskWait() 完成。

- L8.4(21) 因为调用任务不再准备好运行，所以调用调度程序来运行下一个最高优先级的准备就绪任务。

当互斥量被信号（或超时期过期）并且调用 OSMutexPend() 的任务再次成为最高优先级任务时，OS_Sched() 返回。

- L8.4(22) OSMutexPend() 随后检查 TCB 的状态标志是否仍然设置，以指示任务正在等待互斥量。如果任务仍在等待互斥量，则它不可能已被 OSMutexPost() 调用信号。实际上，该任务必定已由 OSTimeTick() 就绪，这表明超时期已过期。

- L8.4(24) 在这种情况下，通过调用 OS_EventTO() 将任务从互斥量的等待列表中移除，并向调用 OSMutexPend() 的任务返回错误代码，以指示发生了超时。

如果任务的 TCB 中的状态标志未设置 OS_STAT_MUTEX 位，则互斥量必定已被信号，调用 OSMutexPend() 的任务现在可以断言它拥有互斥量。

- L8.4(25) 最后，移除对 ECB 的链接。

## 8.03 信号互斥量，OSMutexPost()

信号互斥量的代码如清单 8.5 所示。

### 清单 8.5 信号互斥量。

```
INT8U OSMutexPost (OS_EVENT *pevent)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
INT8U          pip;
INT8U          prio;

if (OSIntNesting > 0) {
    return (OS_ERR_POST_ISR);
}
```

### 清单 8.5 信号互斥量。（续）

```
#if OS_ARG_CHK_EN
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
#endif
    OS_ENTER_CRITICAL();
    pip = (INT8U)(pevent->OSEventCnt >> 8);
    prio = (INT8U)(pevent->OSEventCnt & OS_MUTEX_KEEP_LOWER_8);
#if OS_ARG_CHK_EN
    if (pevent->OSEventType != OS_EVENT_TYPE_MUTEX) {
        OS_EXIT_CRITICAL();
        return (OS_ERR_EVENT_TYPE);
    }
    if (OSTCBCur->OSTCBPrio != pip ||
        OSTCBCur->OSTCBPrio != prio) {
        OS_EXIT_CRITICAL();
        return (OS_ERR_NOT_MUTEX_OWNER);
    }
#endif
    if (OSTCBCur->OSTCBPrio == pip) {
    if ((OSRdyTbl[OSTCBCur->OSTCBY] &= ~OSTCBCur->OSTCBBitX) == 0) {
        OSRdyGrp &= ~OSTCBCur->OSTCBBitY;
    }
    OSTCBCur->OSTCBPrio        = prio;
    OSTCBCur->OSTCBY           = prio >> 3;
    OSTCBCur->OSTCBBitY        = OSMapTbl[OSTCBCur->OSTCBY];
    OSTCBCur->OSTCBX           = prio & 0x07;
    OSTCBCur->OSTCBBitX        = OSMapTbl[OSTCBCur->OSTCBX];
    OSRdyGrp
        |= OSTCBCur->OSTCBBitY;
    OSRdyTbl[OSTCBCur->OSTCBY] |= OSTCBCur->OSTCBBitX;
    OSTCBPrioTbl[prio]
        = (OS_TCB *)OSTCBCur;
    }
    OSTCBPrioTbl[pip] = (OS_TCB *)1;
    if (pevent->OSEventGrp != 0x00) {
    prio
        = OS_EventTaskRdy(pevent, (void *)0, OS_STAT_MUTEX);
    pevent->OSEventCnt &= 0xFF00;
    pevent->OSEventCnt |= prio;
```

### 清单 8.5 信号互斥量。（续）

```
pevent->OSEventPtr = OSTCBPrioTbl[prio];
OS_EXIT_CRITICAL();
OS_Sched();                                   (10)
return (OS_NO_ERR);
}
pevent->OSEventCnt |= 0x00FF;                 (11)
pevent->OSEventPtr = (void *)0;
OS_EXIT_CRITICAL();
return (OS_NO_ERR);
}
```

- L8.5(1) 互斥信号量只能由任务使用，因此会执行检查以确保 OSMutexPost() 不会从 ISR 中调用。

- L8.5(2)

- L8.5(3) 假设配置常量 OS_ARG_CHK_EN 设置为 1，OSMutexPost() 检查句柄 pevent 不是 NULL 指针，并且 OSMutexCreate() 已创建所指向的 ECB。

- L8.5(4) OSMutexPost() 确保信号互斥量的任务确实拥有该互斥量。所有者的优先级必须设置为 PIP（OSMutexPend() 可能已提升所有者的优先级）或互斥量本身中存储的优先级。

- L8.5(5) OSMutexPost() 随后检查互斥量所有者的优先级是否因更高优先级任务尝试访问互斥量而不得不提升至 PIP。如果是这种情况，所有者的优先级将降低到其原始值。原始任务优先级从 .OSEventCnt 的低 8 位提取。

- L8.5(6) 调用任务从 PIP 的就绪列表中移除，并放置在任务原始优先级的就绪列表中。请注意，TCB 字段已针对原始任务优先级重新计算。

- L8.5(7) 接下来，我们检查是否有任何任务正在等待互斥量。当 ECB 中的 .OSEventGrp 字段包含非零值时，任务正在等待。

- L8.5(8) 等待互斥量的最高优先级任务由 OS_EventTaskRdy() 从等待列表中移除 [参见第 6.05 节，“使任务就绪，OS_EventTaskRdy()”]，并且该任务准备好运行。

- L8.5(9) 新所有者的优先级保存在互斥量的 ECB 中。

- L8.5(10) 随后调用 OS_Sched() 以查看被就绪的任务是否现在是准备运行的最高优先级任务。如果是，则会发生上下文切换，并且就绪任务恢复执行。如果就绪任务不是最高优先级任务，则 OS_Sched() 返回，并且调用 OSMutexPost() 的任务将继续执行。

- L8.5(11) 如果没有任务正在等待互斥量，则 .OSEventCnt 的低 8 位设置为 0xFF，这表示互斥量立即可用。





## 8.04 无需等待即可获取互斥量（非阻塞），OSMutexAccept()

如果互斥量不可用，可以在不使任务休眠的情况下获取互斥量。此操作通过调用 OSMutexAccept() 完成，该函数的代码如清单 8.6 所示。

### 清单 8.6 无需等待即可获取互斥量。

```c
INT8U OSMutexAccept (OS_EVENT *pevent, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif

if (OSIntNesting > 0) {
    *err = OS_ERR_PEND_ISR;
    return (0);
}

#if OS_ARG_CHK_EN
    if (pevent == (OS_EVENT *)0) {
        *err = OS_ERR_PEVENT_NULL;
        return (0);
    }
#endif

    OS_ENTER_CRITICAL();
#if OS_ARG_CHK_EN
    if (pevent->OSEventType != OS_EVENT_TYPE_MUTEX) {
        OS_EXIT_CRITICAL();
        *err = OS_ERR_EVENT_TYPE;
        return (0);
    }
#endif

    OS_ENTER_CRITICAL();
if ((pevent->OSEventCnt & OS_MUTEX_KEEP_LOWER_8) == OS_MUTEX_AVAILABLE) {
    pevent->OSEventCnt &= OS_MUTEX_KEEP_UPPER_8;      (3)
    pevent->OSEventCnt |= OSTCBCur->OSTCBPrio;
    pevent->OSEventPtr  = (void *)OSTCBCur;           (4)
    OS_EXIT_CRITICAL();
    *err = OS_NO_ERR;
    return (1);
}
OS_EXIT_CRITICAL();
*err = OS_NO_ERR;
return (0);
}
```

- L.8.6(1) 与其他调用一样，如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSMutexAccept() 首先会确保其未从 ISR 中调用，并执行边界检查。

- L.8.6(2) OSMutexAccept() 随后检查互斥量是否可用（.OSEventCnt 的低 8 位设置为 0xFF）。

- L.8.6(3)

- L.8.6(4) 如果互斥量可用，OSMutexAccept() 通过将互斥量所有者的优先级写入 .OSEventCnt 的低 8 位并链接所有者的 TCB 来获取互斥量。

调用 OSMutexAccept() 的代码需要检查返回值。返回值 0 表示互斥量不可用。返回值 1 表示互斥量可用，调用者可以访问资源。

## 8.05 获取互斥量状态，OSMutexQuery()

OSMutexQuery() 允许你的应用程序获取用作互斥量的 ECB 的快照。该函数的代码如清单 8.7 所示。

### 清单 8.7 获取互斥量状态。

```c
INT8U OSMutexQuery (OS_EVENT *pevent, OS_MUTEX_DATA *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    INT8U     *psrc;
    INT8U     *pdest;

if (OSIntNesting > 0) {
    return (OS_ERR_QUERY_ISR);
}

#if OS_ARG_CHK_EN
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
#endif

OS_ENTER_CRITICAL();
#if OS_ARG_CHK_EN
    if (pevent->OSEventType != OS_EVENT_TYPE_MUTEX) {
        OS_EXIT_CRITICAL();
        return (OS_ERR_EVENT_TYPE);
    }
#endif

pdata->OSMutexPIP = (INT8U)(pevent->OSEventCnt >> 8);
pdata->OSOwnerPrio = (INT8U)(pevent->OSEventCnt & 0x00FF);
if (pdata->OSOwnerPrio == 0xFF) {
    pdata->OSValue = 1;
} else {
    pdata->OSValue = 0;
}

pdata->OSEventGrp = pevent->OSEventGrp;
psrc = &pevent->OSEventTbl[0];
pdest = &pdata->OSEventTbl[0];
#if OS_EVENT_TBL_SIZE > 0
    *pdest++ = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 1
    *pdest++ = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 2
    *pdest++ = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 3
    *pdest++ = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 4
    *pdest++           = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 5
    *pdest++           = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 6
    *pdest++           = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 7
    *pdest             = *psrc;
#endif
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

OSMutexQuery() 接收两个参数：pevent 包含指向互斥量的指针，该指针在创建互斥量时由 OSMutexCreate() 返回；pdata 是指向数据结构（OS_MUTEX_DATA，参见 uCOS_II.H）的指针，该结构保存有关互斥量的信息。因此，你的应用程序需要分配 OS_MUTEX_DATA 类型的变量，用于接收所需互斥量的信息。我决定使用新的数据结构，因为调用者只应关注互斥量特定数据，而非更通用的 OS_EVENT 数据结构。OS_MUTEX_DATA 包含互斥量 PIP（.OSMutexPIP）、拥有互斥量的任务优先级（.OSMutexPrio）以及互斥量值（.OSMutexValue），当互斥量可用时该值设置为 1，不可用时设置为 0。请注意，如果没有任务拥有互斥量，.OSMutexPrio 包含 0xFF。最后，OS_MUTEX_DATA 包含等待互斥量的任务列表（.OSEventTbl[]）和 .OSEventGrp。

- L8.7(1) 与所有互斥量调用一样，OSMutexQuery() 确定调用是否来自 ISR。

- L8.7(2)

- L8.7(3) 如果配置常量 OS_ARG_CHK_EN 设置为 1，OSMutexQuery() 会检查句柄 pevent 不是 NULL 指针，并且 OSMutexCreate() 已创建所指向的 ECB。

- L8.7(4) OSMutexQuery() 随后用相应字段填充 OS_MUTEX_DATA 结构。我们从互斥量的 .OSEventCnt 字段的高 8 位提取 PIP。

- L8.7(5) 接下来，我们从互斥量的 .OSEventCnt 字段的低 8 位获取互斥量值。如果互斥量可用（即，低 8 位设置为 0xFF），则互斥量值假设为 1。

- L8.7(6) 否则，互斥量值为 0（即，不可用，因为它被某个任务拥有）。

- L8.7(7) 最后，互斥量等待列表被复制到 OS_MUTEX_DATA 的相应字段中。出于性能考虑，我决定使用内联代码而不是 for 循环。

# 事件标志管理

µC/OS-II 事件标志由两个元素组成：一系列位（8、16 或 32 位），用于保存组中事件的当前状态，以及等待这些位组合被设置（1）或清除（0）的任务列表。µC/OS-II 提供六种事件标志服务：OSFlagAccept()、OSFlagCreate()、OSFlagDel()、OSFlagPend()、OSFlagPost() 和 OSFlagQuery()。

要启用 µC/OS-II 事件标志服务，必须在 OS_CFG.H 中设置配置常量。具体来说，表 9.1 显示了基于 OS_CFG.H 中配置常量的值而编译哪些服务。请注意，当 OS_FLAG_EN 设置为 0 时，**没有**任何事件标志服务被启用。要启用该功能（即服务），只需将配置常量设置为 1。请注意，OSFlagCreate()、OSFlagPend() 和 OSFlagPost() 不能像其他服务那样单独禁用，因为在启用 µC/OS-II 事件标志管理时，它们始终是必需的。

| µC/OS-II 事件标志服务 | 在 OS_CFG.H 中设置为 1 时启用 |
|---|---|
| OSFlagAccept() | OS_FLAG_ACCEPT_EN |
| OSFlagCreate() | |
| OSFlagDel() | OS_FLAG_DEL_EN |
| OSFlagPend() | |
| OSFlagPost() | |
| OSFlagQuery() | OS_FLAG_QUERY_EN |

图 9.1 显示了一个流程图，以说明任务、ISR 和事件标志之间的关系。请注意，用于表示事件标志组的符号是一系列 8 位，尽管事件标志组可以包含 8、16 或 32 位（参见 OS_CFG.H 中的 OS_FLAGS）。沙漏代表可以通过 OSFlagPend() 调用指定的超时。

如图 9.1 所示，任务或 ISR 可以调用 OSFlagAccept()、OSFlagPost() 或 OSFlagQuery()。但是，只有任务才被允许调用 OSFlagCreate()、OSFlagDel() 或 OSFlagPend()。

## 图 9.1 µC/OS-II 事件标志服务。

![](img/48effe1f78ef38c2e815fdb3029fd137_229_0.png)

## 9.00 事件标志内部

µC/OS-II 的事件标志组由三个元素组成，如 OS_FLAG_GRP 结构（清单 9.1）所示。

### 清单 9.1 事件标志组数据结构。

```c
typedef struct {
    INT8U      OSFlagType;              (1)
    void      *OSFlagWaitList;          (2)
    OS_FLAGS   OSFlagFlags;             (3)
} OS_FLAG_GRP;
```

- L9.1(1) .OSFlagType 是一个变量，用于确保你指向的是一个事件标志组。该字段是结构体的第一个字段，因为它允许 µC/OS-II 服务验证你所指向的结构体类型。例如，如果你将指向事件标志组的指针传递给 OSSemPend()，µC/OS-II 将返回一个错误代码，指示你没有将正确的对象传递给信号量 pend 调用。请注意，事件控制块（ECB）的第一个字节也包含 OS 对象的类型（即，信号量、互斥量、消息邮箱或消息队列）。

- L9.1(2) .OSFlagWaitList 包含等待事件的任务列表。

- L9.1(3) .OSFlagFlags 是一系列标志（即位），用于保存事件的当前状态。使用的位数在编译时决定，可以是 8、16 或 32，具体取决于你在 OS_CFG.H 中为 OS_FLAGS 分配的数据类型。

请注意，事件标志的等待列表与 µC/OS-II 中的其他等待列表不同。对于事件标志，等待列表是通过双向链表实现的，如图 9.2 所示。涉及三个数据结构。OS_FLAG_GRP（如上所述）、OS_TCB（即任务控制块）和 OS_FLAG_NODE，用于跟踪任务正在等待的位以及等待类型（AND 或 OR）。如你所见，涉及大量指针。





### 图 9.2 事件标志组、事件标志节点和 TCB 之间的关系。

![](img/48effe1f78ef38c2e815fdb3029fd137_230_0.png)

当任务希望等待事件标志组的位时，会创建一个 OS_FLAG_NODE，当事件发生时，该节点会被销毁。换句话说，节点由 OSFlagPend() 创建，我们稍后将看到。在讨论此内容之前，让我们先看看 OS_FLAG_NODE 数据结构。

### 清单 9.2 事件标志组节点数据结构。

```c
typedef struct {
    void    *OSFlagNodeNext;                 (1)
    void    *OSFlagNodePrev;
    void    *OSFlagNodeTCB;                  (2)
    void    *OSFlagNodeFlagGrp;              (3)
    OS_FLAGS OSFlagNodeFlags;                (4)
    INT8U   OSFlagNodeWaitType;              (5)
} OS_FLAG_NODE;
```

- L9.2(1) .OSFlagNodeNext 和 .OSFlagNodePrev 用于维护 OS_FLAG_NODE 的双向链表。双向链表使我们可以轻松地插入，尤其是从等待列表中删除节点。

- L9.2(2) .OSFlagNodeTCB 用于指向等待属于事件标志组的标志的任务的 TCB。换句话说，此指针使我们知道哪个任务正在等待指定的标志。

- L9.2(3) .OSFlagNodeFlagGrp 允许链接回事件标志组。在从双向链表中删除节点时使用此指针，并且当需要删除挂起任务时，OSTaskDel() 需要它。

- L9.2(4) .OSFlagNodeFlags 包含任务正在等待的标志的位模式。例如，您的任务可能已执行 OSFlagPend() 并指定任务要等待位 0、4、6 和 7（位 0 是最右侧的位）。在这种情况下，.OSFlagNodeFlags 包含 0xD1。根据数据类型 OS_FLAGS 的大小，.OSFlagNodeFlags 可以是 8、16 或 32 位。OS_FLAGS 在您的应用程序配置文件中指定，即 OS_CFG.H。由于 uC/OS-II 和移植代码以源代码形式提供，您可以轻松更改事件标志组中的位数，以满足特定应用程序或产品的要求。将位数限制为 8 的原因是减少应用程序的 RAM 和 ROM。但是，为了最大限度地提高应用程序的可移植性，您应将 OS_FLAGS 设置为 INT32U 数据类型。

- L9.2(5) OS_FLAG_NODE 数据结构的最后一个成员是 OSFlagNodeWaitType，它决定任务是等待事件标志组中与 OSFlagNodeFlags 匹配的 ALL（即 AND 等待）位，还是等待其中 ANY（即 OR 等待）位。OSFlagNodeWaitType 可以设置为

```
OS_FLAG_WAIT_CLR_ALL
OS_FLAG_WAIT_CLR_AND
OS_FLAG_WAIT_CLR_ANY
OS_FLAG_WAIT_CLR_OR
OS_FLAG_WAIT_SET_ALL
OS_FLAG_WAIT_SET_AND
OS_FLAG_WAIT_SET_ANY
OS_FLAG_WAIT_SET_OR
```

应注意，AND 和 ALL 含义相同，两者均可使用。我更倾向于使用 OS_FLAG_WAIT_???_ALL，因为它更明显，但您当然可以使用 OS_FLAG_WAIT_???_AND。同样，OR 和 ANY 含义相同，两者均可使用。同样，我更倾向于使用 OS_FLAG_WAIT_???_ANY，因为它更明显，但您也可以使用 OS_FLAG_WAIT_???_OR。还需要注意的是，您可以等待位被置位或清除。

## 9.01 创建事件标志组，OSFlagCreate()

创建事件标志组的代码如清单 9.3 所示。

### 清单 9.3 创建事件标志组。

```c
OS_FLAG_GRP *OSFlagCreate (OS_FLAGS flags, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
OS_FLAG_GRP *pgrp;

if (OSIntNesting > 0) {
   *err = OS_ERR_CREATE_ISR;
   return ((OS_FLAG_GRP *)0);
}

OS_ENTER_CRITICAL();
pgrp = OSFlagFreeList;
if (pgrp != (OS_FLAG_GRP *)0) {
    OSFlagFreeList = (OS_FLAG_GRP *)OSFlagFreeList->OSFlagWaitList;
    pgrp->OSFlagType = OS_EVENT_TYPE_FLAG;
    pgrp->OSFlagFlags = flags;
    pgrp->OSFlagWaitList = (void *)0;
    OS_EXIT_CRITICAL();
    *err = OS_NO_ERR;
} else {
    OS_EXIT_CRITICAL();
    *err = OS_FLAG_GRP_DEPLETED;
}
return (pgrp);
}
```

- L9.3(1) OSFlagCreate() 首先确保它不是从 ISR 调用的，因为这是不允许的。

- L9.3(2) OSFlagCreate() 然后尝试从空闲列表中获取一个空闲事件标志组（即 OS_FLAG_GRP）。

- L9.3(3) 非 NULL 指针表示事件标志组可用。

分配组后，会调整空闲列表指针。请注意，您可以创建的事件标志组数量由应用程序 OS_CFG.H 中定义的 #define 常量 OS_MAX_FLAGS 决定。

OSFlagCreate() 然后填充事件标志组中的字段。OS_EVENT_TYPE_FLAG 表示此控制块是一个事件标志组。由于此字段在数据结构中排在第一位，因此它位于偏移量零处。在 µC/OS-II 中，事件标志组或用于信号量、邮箱、队列和互斥量的事件控制块的第一个字节表示内核对象的类型。此过程允许我们检查是否指向正确的对象。

OSFlagCreate() 然后将事件标志的初始值存储到事件标志组中。通常，您将标志初始化为全 0，但是，如果您正在检查清除的位，则可以将标志初始化为全 1。

因为我们正在创建该组，因此没有任务在等待该组，因此等待列表指针初始化为 NULL。

返回指向创建的事件标志组的指针。如果没有更多组可用，OSFlagCreate() 返回一个 NULL 指针。

### 图 9.3 OSFlagCreate() 返回前的事件标志组。

![](img/48effe1f78ef38c2e815fdb3029fd137_233_0.png)

## 9.02 删除事件标志组，OSFlagDel()

删除事件标志组的代码如清单 9.4 所示。

### 清单 9.4 删除事件标志组。

```c
OS_FLAG_GRP *OSFlagDel (OS_FLAG_GRP *pgrp, INT8U opt, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
BOOLEAN        tasks_waiting;
OS_FLAG_NODE  *pnode;

if (OSIntNesting > 0) {
    *err = OS_ERR_DEL_ISR;
    return (pgrp);
}

#if OS_ARG_CHK_EN > 0
if (pgrp == (OS_FLAG_GRP *)0) {
    *err = OS_FLAG_INVALID_PGRP;
    return (pgrp);
}

if (pgrp->OSFlagType != OS_EVENT_TYPE_FLAG) {
    *err = OS_ERR_EVENT_TYPE;
    return (pgrp);
}

#endif
OS_ENTER_CRITICAL();
if (pgrp->OSFlagWaitList != (void *)0) {
    tasks_waiting = TRUE;
} else {
    tasks_waiting = FALSE;
}

switch (opt) {
case OS_DEL_NO_PEND:
    if (tasks_waiting == FALSE) {
        pgrp->OSFlagType        = OS_EVENT_TYPE_UNUSED;
        pgrp->OSFlagWaitList    = (void *)OSFlagFreeList;
        OSFlagFreeList          = pgrp;
        OS_EXIT_CRITICAL();
        *err                    = OS_NO_ERR;
        return ((OS_FLAG_GRP *)0);
    } else {
        OS_EXIT_CRITICAL();
        *err                    = OS_ERR_TASK_WAITING;
        return (pgrp);
    }
case OS_DEL_ALWAYS:
    pnode = pgrp->OSFlagWaitList;
    while (pnode != (OS_FLAG_NODE *)0) {
        OS_FlagTaskRdy(pnode, (OS_FLAGS)0);
        pnode = pnode->OSFlagNodeNext;
    }

    pgrp->OSFlagType        = OS_EVENT_TYPE_UNUSED;
    pgrp->OSFlagWaitList    = (void *)OSFlagFreeList;
    OSFlagFreeList          = pgrp;
    OS_EXIT_CRITICAL();
    if (tasks_waiting == TRUE) {
        OS_Sched();
    }

    *err = OS_NO_ERR;
    return ((OS_FLAG_GRP *)0);

default:
    OS_EXIT_CRITICAL();
    *err = OS_ERR_INVALID_OPT;
    return (pgrp);
}
```

应谨慎使用此函数，因为多个任务可能尝试访问已删除的事件标志组。一般来说，在删除事件标志组之前，应先删除所有访问该事件标志组的任务。

- L9.4(1) OSFlagDel() 首先确保此函数不是从 ISR 调用的，因为这是不允许的。

- L9.4(3) 然后我们验证传递给 OSFlagDel() 的参数。首先，我们确保 pgrp 不是 NULL 指针，并且 pgrp 指向一个事件标志组。请注意，此代码是有条件编译的，因此，如果 OS_ARG_CHK_EN 设置为 0，则不会编译此代码。此过程是为了允许您减少此模块所需的代码空间。

- L9.4(4) OSFlagDel() 然后确定是否有任务正在等待事件标志组，并相应地设置局部布尔变量 tasks_waiting。

根据调用中传递的选项（即 opt），OSFlagDel() 仅在没有任务挂起于事件标志组时（opt == OS_DEL_NO_PEND）删除该事件标志组，或者即使有任务正在等待也删除该事件标志组（opt == OS_DEL_ALWAYS）。





- L9.4(5)

- L9.4(6) 当 opt 设置为 OS_DEL_NO_PEND 且没有任务正在等待事件标志组时，OSFlagDel() 将该组标记为未使用，并将事件标志组返回到空闲组列表。此过程允许通过重用此事件标志组来创建另一个事件标志组。

- L9.4(7) 应当注意，OSFlagDel() 返回一个 NULL 指针，因为此时不应再通过原始指针访问事件标志组。

- L9.4(8)

- L9.4(9) 当 opt 设置为 OS_DEL_ALWAYS 时，所有正在等待事件标志组的任务都被就绪。每个任务都认为它所等待的事件已发生。我们将在查看 OSFlagPost() 的代码时讨论 OS_FlagTaskRdy()。

- L9.4(10) 在所有挂起任务被就绪后，OSFlagDel() 将事件标志组标记为未使用，并将该组返回到空闲组列表。

- L9.4(11) 仅当有任务正在等待事件标志组时才调用调度器。

- L9.4(12) 应当注意，OSFlagDel() 返回一个 NULL 指针，因为此时不应再通过原始指针访问事件标志组。

## 9.03 等待事件标志组的事件，OSFlagPend()

等待事件标志组事件的代码如清单 9.5 所示。

### 清单 9.5 等待事件标志组的事件。

```c
OS_FLAGS  OSFlagPend (OS_FLAG_GRP *pgrp, OS_FLAGS flags, INT8U wait_type, INT16U timeout, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
OS_FLAG_NODE  node;
OS_FLAGS      flags_cur;
OS_FLAGS      flags_rdy;
BOOLEAN       consume;

if (OSIntNesting > 0) {                                 (1)
    *err = OS_ERR_PEND_ISR;
    return ((OS_FLAGS)0);
}

#if OS_ARG_CHK_EN > 0
    if (pgrp == (OS_FLAG_GRP *)0) {                     (2)
        *err = OS_FLAG_INVALID_PGRP;
        return ((OS_FLAGS)0);
    }
#endif
if (pgrp->OSFlagType != OS_EVENT_TYPE_FLAG) {
    *err = OS_ERR_EVENT_TYPE;
    return ((OS_FLAGS)0);
}
#endif
if (wait_type & OS_FLAG_CONSUME) {
    wait_type &= ~OS_FLAG_CONSUME;
    consume = TRUE;
} else {
    consume = FALSE;
}
OS_ENTER_CRITICAL();
switch (wait_type) {
case OS_FLAG_WAIT_SET_ALL:
    flags_rdy = pgrp->OSFlagFlags & flags;
    if (flags_rdy == flags) {
        if (consume == TRUE) {
            pgrp->OSFlagFlags &= ~flags_rdy;
        }
        flags_cur = pgrp->OSFlagFlags;
        OS_EXIT_CRITICAL();
        *err = OS_NO_ERR;
        return (flags_cur);
    } else {
        OS_FlagBlock(pgrp, &node, flags, wait_type, timeout);
        OS_EXIT_CRITICAL();
    }
    break;
case OS_FLAG_WAIT_SET_ANY:
    flags_rdy = pgrp->OSFlagFlags & flags;
    if (flags_rdy != (OS_FLAGS)0) {
        if (consume == TRUE) {
            pgrp->OSFlagFlags &= ~flags_rdy;
        }
        flags_cur = pgrp->OSFlagFlags;
        OS_EXIT_CRITICAL();
        *err = OS_NO_ERR;
        return (flags_cur);
    } else {
        OS_FlagBlock(pgrp, &node, flags, wait_type, timeout);
        OS_EXIT_CRITICAL();
    }
    break;
#if OS_FLAG_WAIT_CLR_EN > 0
    case OS_FLAG_WAIT_CLR_ALL:
        flags_rdy = ~pgrp->OSFlagFlags & flags;
        if (flags_rdy == flags) {
            if (consume == TRUE) {
                pgrp->OSFlagFlags |= flags_rdy;
            }

            flags_cur = pgrp->OSFlagFlags;
            OS_EXIT_CRITICAL();
            *err = OS_NO_ERR;
            return (flags_cur);
        } else {
            OS_FlagBlock(pgrp, &node, flags, wait_type, timeout);
            OS_EXIT_CRITICAL();
        }
        break;

    case OS_FLAG_WAIT_CLR_ANY:
        flags_rdy = ~pgrp->OSFlagFlags & flags;
        if (flags_rdy != (OS_FLAGS)0) {
            if (consume == TRUE) {
                pgrp->OSFlagFlags |= flags_rdy;
            }

            flags_cur = pgrp->OSFlagFlags;
            OS_EXIT_CRITICAL();
            *err = OS_NO_ERR;
            return (flags_cur);
        } else {
            OS_FlagBlock(pgrp, &node, flags, wait_type, timeout);
            OS_EXIT_CRITICAL();
        }
        break;

#endif

    default:
        OS_EXIT_CRITICAL();
        flags_cur = (OS_FLAGS)0;
        *err = OS_FLAG_ERR_WAIT_TYPE;
        return (flags_cur);
    }

    OS_Sched();                                         (20)
    OS_ENTER_CRITICAL();
    if (OSTCBCur->OSTCBStat & OS_STAT_FLAG) {           (21)
        OS_FlagUnlink(&node);
        OSTCBCur->OSTCBStat = OS_STAT_RDY;
        OS_EXIT_CRITICAL();
        flags_cur = (OS_FLAGS)0;
        *err = OS_TIMEOUT;
    } else {
        if (consume == TRUE) {
            switch (wait_type) {
            case OS_FLAG_WAIT_SET_ALL:
            case OS_FLAG_WAIT_SET_ANY:
                pgrp->OSFlagFlags &= ~OSTCBCur->OSTCBFlagsRdy;
                break;
            case OS_FLAG_WAIT_CLR_ALL:
            case OS_FLAG_WAIT_CLR_ANY:
                pgrp->OSFlagFlags |= OSTCBCur->OSTCBFlagsRdy;
                break;
            }
        }
        flags_cur = pgrp->OSFlagFlags;
        OS_EXIT_CRITICAL();
        *err = OS_NO_ERR;
    }
    return (flags_cur);
}
```

- L9.5(1) 与所有 µC/OS-II PEND 调用一样，OSFlagPend() 不能从 ISR 中调用，因此 OSFlagPend() 首先检查此条件。

- L9.5(2)

- L9.5(3) 假设配置常量 OS_ARG_CHK_EN 设置为 1，OSFlagPend() 确保句柄 pgrp 不是 NULL 指针，并且 pgrp 指向的事件标志组应已由 OSFlagCreate() 创建。

OSFlagPend() 允许您指定在等待满足的条件后是 SET 还是 CLEAR 标志。此过程通过在调用 OSFlagPend() 期间将 OS_FLAG_CONSUME ADD（或 OR）到 wait_type 参数来实现。例如，如果您希望等待事件标志组中 BIT0 被 SET，并且 BIT0 确实已被 SET，则如果在所需的等待类型中添加 OS_FLAG_CONSUME，OSFlagPend() 会将其 CLEAR，如下所示

```c
OSFlagPend(OSFlagMyGrp,
(OS_FLAGS)0x01,
OS_FLAG_WAIT_SET_ANY + OS_FLAG_CONSUME,
0,
&err);
```

- L9.5(4) 由于标志的消耗在代码稍后进行，OSFlagPend() 将 consume 选项保存在名为 consume 的布尔变量中。

- L9.5(5) OSFlagPend() 然后根据所调用函数中指定的等待类型执行代码。共有四种选择：
- 1. 等待事件标志组中指定的所有位被 SET，
- 2. 等待事件标志组中指定的任意位被 SET，
- 3. 等待事件标志组中指定的所有位被 CLEAR，
- 4. 等待事件标志组中指定的任意位被 CLEAR。

最后两种选择与前两种选择相同，区别在于 OSFlagPend() 查找的是指定被 CLEAR（即 0）而不是 SET（即 1）的位。出于此原因，我仅讨论前两种选择。事实上，为了节省 ROM，您可能不需要查找要被 CLEAR 的位，因此可以通过在 OS_CFG.H 中将 OS_FLAG_WAIT_CLR_EN 设置为 0 来编译掉所有相关代码。

### 等待所有指定位被 SET：

- L9.5(6) 当 wait_type 设置为 OS_FLAG_WAIT_SET_ALL 或 OS_FLAG_WAIT_SET_AND 时，OSFlagPend() 从事件标志组中提取所需位（由 flags 参数指定）。

- L9.5(7) 如果提取的所有位都与您在 flags 参数中指定的位匹配，则任务想要的所有事件标志均已 SET。因此，PEND 调用返回给调用者。

- L9.5(9) 在返回之前，我们需要确定是否需要消耗标志，如果是，则清除所有满足条件的标志。

- L9.5(11) 获取事件标志组的新值并将其返回给调用者。

- L9.5(12) 如果事件标志组中所有所需位均未被 SET，则调用任务将阻塞（即挂起），直到所有位均被 SET 或发生超时。为了避免为所有四种等待类型重复代码，我创建了一个函数 [OS_FlagBlock()] 来处理阻塞调用任务的详细信息（稍后描述）。

### 等待任意指定位被 SET：

- L9.5(13) 当 wait_type 设置为 OS_FLAG_WAIT_SET_ANY 或 OS_FLAG_WAIT_SET_OR 时，OSFlagPend() 从事件标志组中提取所需位（由 flags 参数指定）。

- L9.5(14) 如果提取的任何位与您在 flags 参数中指定的位匹配，则 PEND 调用返回给调用者。

- L9.5(16) 在返回之前，我们需要确定是否需要消耗标志，如果是，则需要清除所有满足条件的标志。

- L9.5(18) 获取事件标志组的新值并将其返回给调用者。

- L9.5(19) 如果事件标志组中没有所需位被 SET，则调用任务将阻塞（即挂起），直到任意位被 SET 或发生超时。





如前所述，如果PEND调用所需的位和条件未满足，则调用任务将被挂起，直到发生事件或超时。任务由OS_FlagBlock()挂起（参见清单9.6），该函数将调用任务添加到事件标志组的等待列表中。该过程如图9.4所示。

### 清单9.6 将任务添加到事件标志组等待列表。

```
static void OS_FlagBlock (OS_FLAG_GRP *pgrp,
                               OS_FLAG_NODE *pnode,
                               OS_FLAGS flags,
                               INT8U wait_type,
                               INT16U timeout)
{
    OS_FLAG_NODE *pnode_next;

    OS_TCB_Cur->OSTCBStat |= OS_STAT_FLAG;
    OS_TCB_Cur->OSTCBDly = timeout;

    #if OS_TASK_DEL_EN > 0
    OS_TCB_Cur->OSTCBFlagNode = pnode;
    #endif

    pnode->OSFlagNodeFlags = flags;
    pnode->OSFlagNodeWaitType = wait_type;
    pnode->OSFlagNodeTCB = (void *)OS_TCB_Cur;
    pnode->OSFlagNodeNext = pgrp->OSFlagWaitList;
    pnode->OSFlagNodePrev = (void *)0;
    pnode->OSFlagNodeFlagGrp = (void *)pgrp;
    pnode_next = pgrp->OSFlagWaitList;

    if (pnode_next != (void *)0) {
    pnode_next->OSFlagNodePrev = pnode;
    }

    pgrp->OSFlagWaitList = (void *)pnode;

    if ((OSRdyTbl[OS_TCB_Cur->OSTCBY] &= ~OS_TCB_Cur->OSTCBBitX) == 0) {
    OSRdyGrp &= ~OS_TCB_Cur->OSTCBBitY;
    }
}
```

L9.6(1) F9.4(1) OS_FlagBlock()首先通过设置任务控制块中的相应字段来开始。应当注意，OS_FLAG_NODE是在调用任务的堆栈上分配的（参见OSFlagPend()，清单9.5）。这种分配意味着我们不需要为OS_FLAG_NODE维护单独的空闲列表，因为这些数据结构可以简单地分配在调用任务的堆栈上。也就是说，调用任务必须有足够的堆栈空间来在其堆栈上分配此结构。

L9.6(2) F9.4(2) 然后我们将OS_FLAG_NODE链接到TCB，但仅当OS_TASK_DEL_EN设置为1时才执行。此链接允许OSTaskDel()在需要时从等待列表中移除被挂起的任务，以防另一个任务决定删除此任务。

L9.6(3) F9.4(3) 接下来，OS_FlagBlock()将任务正在等待的标志以及等待类型保存在OS_FLAG_NODE结构中。

### 图9.4 将当前任务添加到事件标志组等待列表。

![](img/48effe1f78ef38c2e815fdb3029fd137_242_0.png)

L9.6(4) F9.4(4) 然后我们将TCB链接到OS_FLAG_NODE。

L9.6(5) F9.4(5) 然后将OS_FLAG_NODE链接到等待列表中的其他OS_FLAG_NODE。

L9.6(6) F9.4(6) 应当注意，出于简单起见，OS_FLAG_NODE只是被插入到双向链表的开头。

L9.6(7) F9.4(7) 然后我们将事件标志组链接到OS_FLAG_NODE。再次执行此链接是为了允许我们删除正在添加到事件标志组等待列表中的任务。

L9.6(8) F9.4(8) 然后OS_FlagBlock()将等待列表中的前一个首节点链接到新的OS_FLAG_NODE。

L9.6(10) 最后，等待列表开头的指针被更新以指向新的OS_FLAG_NODE，并且调用任务被设置为不可运行。

应当注意，在挂起调用任务的过程中，中断被禁用。

L9.5(20) 当OS_FlagBlock()返回时，会调用调度器，因为当然，调用任务已无法运行，因为它所等待的事件未发生。

L9.5(21) 当uC/OS-II恢复调用任务时，OSFlagPend()检查任务是如何被就绪的。如果TCB中的状态字段仍然指示任务正在等待事件标志被设置或清除，则该任务必定是因为超时而被就绪。

L9.5(22) 在这种情况下，通过调用OS_FlagUnlink()将OS_FLAG_NODE从等待列表中移除，并向调用者返回一个错误代码以指示调用的结果。OS_FlagUnlink()的代码未显示，但应该很明显，因为我们只是从双向链表中移除一个节点。光盘中提供的代码包含注释，因此您可以轻松跟踪正在发生的事情。

L9.5(24) 如果调用任务不是因为超时而恢复，则它必定是因为它正在等待的事件标志已被设置或清除而恢复。在这种情况下，我们确定调用任务是否想要消耗事件标志。如果是，则根据等待类型适当地设置或清除相应的标志。

L9.5(25) 最后，OSFlagPend()获取组中事件标志的当前值，以便将此信息返回给调用者。

## 9.04 在事件标志组中设置或清除事件，OSFlagPost()

在事件标志组中设置或清除位的代码是通过调用OSFlagPost()完成的，该函数的代码如清单9.7所示。

### 清单9.7 在事件标志组中设置或清除位（即事件）。

```
OS_FLAGS  OSFlagPost (OS_FLAG_GRP *pgrp, OS_FLAGS flags, INT8U opt, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_FLAG_NODE *pnode;
    BOOLEAN      sched;
    OS_FLAGS     flags_cur;
    OS_FLAGS     flags_rdy;

#if OS_ARG_CHK_EN > 0
    if (pgrp == (OS_FLAG_GRP *)0) {                                  (1)
        *err = OS_FLAG_INVALID_PGRP;
        return ((OS_FLAGS)0);
    }

    if (pgrp->OSFlagType != OS_EVENT_TYPE_FLAG) {                    (2)
        *err = OS_ERR_EVENT_TYPE;
        return ((OS_FLAGS)0);
    }
#endif
    OS_ENTER_CRITICAL();
    switch (opt) {                                                   (3)
        case OS_FLAG_CLR:
            pgrp->OSFlagFlags &= ~flags;                             (4)
            break;

        case OS_FLAG_SET:
            pgrp->OSFlagFlags |= flags;                              (5)
            break;

        default:
            OS_EXIT_CRITICAL();
            *err = OS_FLAG_INVALID_OPT;
            return ((OS_FLAGS)0);
    }

    sched = FALSE;                                      (6)
    pnode = pgrp->OSFlagWaitList;
    while (pnode != (OS_FLAG_NODE *)0) {                (7)
        switch (pnode->OSFlagNodeWaitType) {
        case OS_FLAG_WAIT_SET_ALL:                      (8)
            flags_rdy = pgrp->OSFlagFlags & pnode->OSFlagNodeFlags;
            if (flags_rdy == pnode->OSFlagNodeFlags) {  (9)
                if (OS_FlagTaskRdy(pnode, flags_rdy) == TRUE) { (10)
                    sched = TRUE;                       (11)
                }
            }
            break;

        case OS_FLAG_WAIT_SET_ANY:
            flags_rdy = pgrp->OSFlagFlags & pnode->OSFlagNodeFlags;
            if (flags_rdy != (OS_FLAGS)0) {
                if (OS_FlagTaskRdy(pnode, flags_rdy) == TRUE) {
                    sched = TRUE;
                }
            }
            break;

#if OS_FLAG_WAIT_CLR_EN > 0
        case OS_FLAG_WAIT_CLR_ALL:
            flags_rdy = ~pgrp->OSFlagFlags & pnode->OSFlagNodeFlags;
            if (flags_rdy == pnode->OSFlagNodeFlags) {
                if (OS_FlagTaskRdy(pnode, flags_rdy) == TRUE) {
                    sched = TRUE;
                }
            }
            break;

        case OS_FLAG_WAIT_CLR_ANY:
            flags_rdy = ~pgrp->OSFlagFlags & pnode->OSFlagNodeFlags;
            if (flags_rdy != (OS_FLAGS)0) {
                if (OS_FlagTaskRdy(pnode, flags_rdy) == TRUE) {
                    sched = TRUE;
                }
            }

            break;
#endif
        }
        pnode = pnode->OSFlagNodeNext;                          (12)
    }
    OS_EXIT_CRITICAL();
    if (sched == TRUE) {                                    (13)
        OS_Sched();                                         (14)
    }
    OS_ENTER_CRITICAL();
    flags_cur = pgrp->OSFlagFlags;                          (15)
    OS_EXIT_CRITICAL();
    *err = OS_NO_ERR;
    return (flags_cur);                                     (16)
}
```

- L9.7(1)

- L9.7(2) 假设配置常量OS_ARG_CHK_EN设置为1，OSFlagPost()确保句柄pgrp不是NULL指针，并且pgrp指向一个应由OSFlagCreate()创建的事件标志组。

- L9.7(3)

- L9.7(4)

- L9.7(5) 取决于您在OSFlagPost()的opt参数中指定的选项，flags参数中指定的标志将被设置（当opt == OS_FLAG_SET时）或清除（当opt == OS_FLAG_CLR时）。如果opt不是这两个选项之一，则调用中止，并向调用者返回错误代码。

- L9.7(6) 接下来，我们首先假设发布不会使更高优先级的任务就绪，因此将布尔变量sched设置为FALSE。如果由于我们使更高优先级的任务就绪而导致此假设不成立，则sched将简单地设置为TRUE。

- L9.7(7) 然后我们遍历等待列表，看是否有任务正在等待一个或多个事件。





L9.7(15)

L9.7(16) 如果等待列表为空，我们只需获取事件标志位的当前状态，并将此信息返回给调用者。

L9.7(8) 如果有一个或多个任务正在等待事件标志组，我们将遍历 OS_FLAG_NODEs 列表，以查看新的事件标志位是否现在满足任何等待任务的条件。每个任务可以等待以下四种条件之一：
- 1. PEND 调用中指定的所有位被置位。
- 2. PEND 调用中指定的任意一位被置位。
- 3. PEND 调用中指定的所有位被清除。
- 4. PEND 调用中指定的任意一位被清除。

L9.7(9)

L9.7(10) 请注意，最后两个条件可以通过将 OS_FLAG_WAIT_CLR_EN 设置为 0 来编译掉（参见 OS_CFG.H）。如果你不需要等待清除位的功能，和/或需要减少产品中的 ROM 用量，就会这样做。当等待任务的条件满足时，通过调用 OS_FlagTaskRdy() 使等待任务就绪（参见清单 9.9）。我只讨论第一个等待条件，因为其他情况足够相似。

L9.7(11) 因为任务被设置为可运行，所以必须调用调度器。但是，我们仅在遍历完所有等待任务后才调用调度器，因为每次任务被设置为可运行时都调用调度器没有必要。

L9.7(12) 我们通过跟随链表进入下一个节点。

你应该注意，在遍历等待列表期间，中断被禁用。这意味着 OSFlagPost() 可能会长时间禁用中断，尤其是当多个任务被设置为可运行时。但是，执行时间是有界的，并且仍然是确定性的。

L9.7(13)

L9.7(14) 当我们遍历完整个等待列表后，我们会检查 sched 标志，以查看是否需要运行调度器，从而可能执行上下文切换，切换到刚刚接收到其等待的事件标志的高优先级任务。

L9.7(15)

L9.7(16) OSFlagPost() 返回事件标志组的当前状态。

如前所述，清单 9.8 中的代码被执行以使任务就绪。

### 清单 9.8 使等待任务就绪。

```
static BOOLEAN OS_FlagTaskRdy (OS_FLAG_NODE *pnode, OS_FLAGS flags_rdy)
{
    OS_TCB *ptcb;
    BOOLEAN sched;

    ptcb = (OS_TCB *)pnode->OSFlagNodeTCB;
    ptcb->OSTCBDly = 0;
    ptcb->OSTCBFlagsRdy = flags_rdy;
    ptcb->OSTCBStat &= ~OS_STAT_FLAG;
    if (ptcb->OSTCBStat == OS_STAT_RDY) {
        OSRdyGrp |= ptcb->OSTCBBitY;
        OSRdyTbl[ptcb->OSTCBY] |= ptcb->OSTCBBitX;
        sched = TRUE;
    } else {
        sched = FALSE;
    }
    OS_FlagUnlink(pnode);
    return (sched);
}
```

L9.8(4) 此过程在 μC/OS-II 中是标准的，只是 OS_FLAG_NODE 需要从事件标志组的等待列表中取消链接，同时还要从任务的 OS_TCB 中取消链接（参见第 6.05 节，“使任务就绪，OS_EventTaskRdy()”）。

- L9.8(1)
- L9.8(2)
- L9.8(3) 请注意，尽管此函数从事件标志组等待列表中移除了等待任务，但该任务仍可能处于挂起状态且可能无法运行，这就是为什么使用布尔变量 sched 并将其返回给调用者的原因。

OS_FLAG_NODE 的取消链接由函数 OS_FlagUnlink() 执行，如清单 9.9 所示。图 9.5 显示了 OS_FLAG_NODE 的四个可能位置，需要从事件标志等待列表中移除它。双向链表移除问题是经典的，只是必须调整其他指针。

### 清单 9.9 取消链接 OS_FLAG_NODE。

```
void OS_FlagUnlink (OS_FLAG_NODE *pnode)
{
#if OS_TASK_DEL_EN > 0
    OS_TCB *ptcb;
#endif
    OS_FLAG_GRP *pgrp;
    OS_FLAG_NODE *pnode_prev;
    OS_FLAG_NODE *pnode_next;

    pnode_prev = pnode->OSFlagNodePrev;
    pnode_next = pnode->OSFlagNodeNext;
    if (pnode_prev == (OS_FLAG_NODE *)0) {
        pgrp = pnode->OSFlagNodeFlagGrp;
        pgrp->OSFlagWaitList = (void *)pnode_next;
    }
if (pnode_next != (OS_FLAG_NODE *)0) {
    pnode_next->OSFlagNodePrev = (OS_FLAG_NODE *)0;
}
} else {
    pnode_prev->OSFlagNodeNext = pnode_next;
    if (pnode_next != (OS_FLAG_NODE *)0) {
        pnode_next->OSFlagNodePrev = pnode_prev;
    }
}
#if OS_TASK_DEL_EN > 0
ptcb = (OS_TCB *)pnode->OSFlagNodeTCB;
ptcb->OSTCBFlagNode = (void *)0;
#endif
}
```

### 图 9.5 从等待列表中移除 OS_FLAG_NODE。

![](img/48effe1f78ef38c2e815fdb3029fd137_249_0.png)

- L9.9(2) OS_FlagUnlink() 首先设置两个局部指针：pnode_next 和 pnode_prev，它们分别指向等待列表中的下一个和前一个 OS_FLAG_NODE。
- F9.5(A,B) 检查前一个指针，以查看是否具有图 9.6 中的前两种情况（等待列表中的第一个节点 OS_FLAG_NODE）。
- L9.9(5) 如果 OS_FLAG_NODE 是第一个节点，则事件标志组的等待列表指针需要指向要移除的 OS_FLAG_NODE 之后的紧邻节点。
- F9.5(B) 如果 OS_FLAG_NODE 位于要删除的节点右侧，则该节点现在指向要删除节点的前一个指针所指向的位置，当然这是一个 NULL 指针，因为要移除的节点是第一个。
- F9.5(C,D) 因为要删除的节点不是等待列表中的第一个节点，所以要删除节点左侧的节点现在必须指向要删除节点右侧的节点。
- L9.9(10) 如果一个节点位于要删除的节点右侧，则该节点的前一个指针现在必须指向要删除节点的前一个节点。
- L9.9(12) 在所有情况下，.OSTCBFlagNode 字段现在必须指向 NULL，因为要删除的节点在从最初创建该节点的任务中释放后将不再存在。

图 9.6 到 9.9 显示了每种情况的前后状态。括号中的数字对应清单 9.9 中括号中的数字。你应该注意，OS_FlagUnlink() 最多更新三个指针。因为被移除的节点存在于被就绪任务的堆栈上（它由 OSFlagPend() 分配），该节点会自动消失！就挂起于事件标志的任务而言，它甚至不知道 OS_FLAG_NODE 的存在。

### 图 9.6 从等待列表中移除 OS_FLAG_NODE，情况 A。

![](img/48effe1f78ef38c2e815fdb3029fd137_251_0.png)

### 图 9.7 从等待列表中移除 OS_FLAG_NODE，情况 B。

![](img/48effe1f78ef38c2e815fdb3029fd137_251_1.png)

### 图 9.8 从等待列表中移除 OS_FLAG_NODE，情况 C。

![](img/48effe1f78ef38c2e815fdb3029fd137_252_0.png)

### 图 9.9 从等待列表中移除 OS_FLAG_NODE，情况 D。

![](img/48effe1f78ef38c2e815fdb3029fd137_252_1.png)

## 9.05 查找事件标志组的事件，OSFlagAccept()

在不等待的情况下，从事件标志组查找所需事件的代码如清单 9.10 所示。此函数与 OSFlagPend() 非常相似，只是如果事件不存在，调用者不会被挂起（即阻塞）。唯一的两个不同之处是：

- 1. OSFlagAccept() 可以从 ISR（中断服务例程）中调用，而其他一些调用则不能。
- 2. 如果条件不满足，调用不会阻塞，而是简单地返回调用者应检查的错误代码。

### 清单 9.10 在不等待的情况下查找事件标志。

```
OS_FLAGS OSFlagAccept (OS_FLAG_GRP *pgrp, OS_FLAGS flags, INT8U wait_type, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_FLAGS   flags_cur;
    OS_FLAGS   flags_rdy;
    BOOLEAN    consume;

#if OS_ARG_CHK_EN > 0
    if (pgrp == (OS_FLAG_GRP *)0) {
        *err = OS_FLAG_INVALID_PGRP;
        return ((OS_FLAGS)0);
    }

    if (pgrp->OSFlagType != OS_EVENT_TYPE_FLAG) {
        *err = OS_ERR_EVENT_TYPE;
        return ((OS_FLAGS)0);
    }
#endif
    if (wait_type & OS_FLAG_CONSUME) {
        wait_type &= ~OS_FLAG_CONSUME;
        consume  = TRUE;
    } else {
        consume  = FALSE;
    }

    OS_ENTER_CRITICAL();
    switch (wait_type) {
```





### 列表 9.10 不等待查找事件标志。（续）

```c
case OS_FLAG_WAIT_SET_ALL:
    flags_rdy = pgrp->OSFlagFlags & flags;
    if (flags_rdy == flags) {
        if (consume == TRUE) {
            pgrp->OSFlagFlags &= ~flags_rdy;
        }

        flags_cur = pgrp->OSFlagFlags;
        OS_EXIT_CRITICAL();
        *err = OS_NO_ERR;
    } else {
        flags_cur = pgrp->OSFlagFlags;
        OS_EXIT_CRITICAL();
        *err = OS_FLAG_ERR_NOT_RDY;
    }

    break;

case OS_FLAG_WAIT_SET_ANY:
    flags_rdy = pgrp->OSFlagFlags & flags;
    if (flags_rdy != (OS_FLAGS)0) {
        if (consume == TRUE) {
            pgrp->OSFlagFlags &= ~flags_rdy;
        }

        flags_cur = pgrp->OSFlagFlags;
        OS_EXIT_CRITICAL();
        *err = OS_NO_ERR;
    } else {
        flags_cur = pgrp->OSFlagFlags;
        OS_EXIT_CRITICAL();
        *err = OS_FLAG_ERR_NOT_RDY;
    }

    break;

#if OS_FLAG_WAIT_CLR_EN > 0
case OS_FLAG_WAIT_CLR_ALL:
    flags_rdy = pgrp->OSFlagFlags & flags;
    if (flags_rdy == flags) {
        if (consume == TRUE) {
            pgrp->OSFlagFlags |= flags_rdy;
        }
    }

    flags_cur = pgrp->OSFlagFlags;
    OS_EXIT_CRITICAL();
    *err = OS_NO_ERR;
} else {
    flags_cur = pgrp->OSFlagFlags;
    OS_EXIT_CRITICAL();
    *err = OS_FLAG_ERR_NOT_RDY;
}
break;
case OS_FLAG_WAIT_CLR_ANY:
    flags_rdy = ~pgrp->OSFlagFlags & flags;
    if (flags_rdy != (OS_FLAGS)0) {
        if (consume == TRUE) {
            pgrp->OSFlagFlags |= flags_rdy;
        }
        flags_cur = pgrp->OSFlagFlags;
        OS_EXIT_CRITICAL();
        *err = OS_NO_ERR;
    } else {
        flags_cur = pgrp->OSFlagFlags;
        OS_EXIT_CRITICAL();
        *err = OS_FLAG_ERR_NOT_RDY;
    }
    break;
#endif
default:
    OS_EXIT_CRITICAL();
    flags_cur = (OS_FLAGS)0;
    *err = OS_FLAG_ERR_WAIT_TYPE;
    break;
}
return (flags_cur);
}
```

## 9.06 查询事件标志组，OSFlagQuery()

OSFlagQuery() 允许您的代码获取事件标志组的当前值。此函数的代码如列表 9.11 所示。

### 列表 9.11 获取事件标志组的当前标志。

```c
OS_FLAGS  OSFlagQuery (OS_FLAG_GRP *pgrp, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_FLAGS   flags;

#if OS_ARG_CHK_EN > 0
    if (pgrp == (OS_FLAG_GRP *)0) {
        *err = OS_FLAG_INVALID_PGRP;
        return ((OS_FLAGS)0);
    }
    if (pgrp->OSFlagType != OS_EVENT_TYPE_FLAG) {
        *err = OS_ERR_EVENT_TYPE;
        return ((OS_FLAGS)0);
    }
#endif
    OS_ENTER_CRITICAL();
    flags = pgrp->OSFlagFlags;
    OS_EXIT_CRITICAL();
    *err = OS_NO_ERR;
    return (flags);
}
```

OSFlagQuery() 接收两个参数：pgrp 包含指向事件标志组的指针，该指针在创建事件标志组时由 OSFlagCreate() 返回；err 是指向错误代码的指针，用于让调用者知道调用是否成功。

- L9.11(1)
- L9.11(2) 与所有 µC/OS-II 调用一样，如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1 启用了此功能，OSFlagQuery() 会执行参数检查。
- L9.11(3)
- L9.11(4) 如果不存在错误，OSFlagQuery() 会获取事件标志的当前状态并将此信息返回给调用者。

# 消息邮箱管理

消息邮箱（或简称邮箱）是 µC/OS-II 对象，允许任务或 ISR 向另一个任务发送指针大小的变量。指针通常初始化为指向包含消息的某个应用程序特定数据结构。µC/OS-II 提供六项服务来访问邮箱：OSMboxCreate()、OSMboxPend()、OSMboxPost()、OSMboxPostOpt()、OSMboxAccept() 和 OSMboxQuery()。

要启用 µC/OS-II 消息邮箱服务，必须在 OS_CFG.H 中设置配置常量。具体来说，表 10.1 显示了根据 OS_CFG.H 中配置常量的值编译哪些服务。应当注意，当 OS_MBOX_EN 设置为 0 时，未启用任何邮箱服务。要启用表 10.1 中列出的特定功能（即服务），只需将配置常量设置为 1。应当注意，OSMboxCreate() 和 OSMboxPend() 不能像其他服务那样单独禁用。这是因为在启用 µC/OS-II 消息邮箱管理时，它们始终是必需的。必须至少启用一项发布服务：OSMboxPost() 和 OSMboxPostOpt()。

### 表 10.1 OS_CFG.H 中的邮箱配置常量。

| µC/OS-II 事件标志服务 | 在 OS_CFG.H 中设置为 1 时启用 |
|---|---|
| OSMboxAccept() | OS_MBOX_ACCEPT_EN |
| OSMboxCreate() | |
| OSMboxDel() | OS_MBOX_DEL_EN |
| OSMboxPend() | |
| OSMboxPost() | OS_MBOX_POST_EN |
| OSMboxPostOpt() | OS_MBOX_POST_OPT_EN |
| OSMboxQuery() | OS_MBOX_QUERY_EN |

图 10.1 显示了一个流程图，以说明任务、ISR 和消息邮箱之间的关系。应当注意，用于表示邮箱的符号是 I 形光标。沙漏表示可以通过 OSMboxPend() 调用指定的超时。邮箱的内容是指向消息的指针。指针指向的内容是应用程序特定的。邮箱只能包含一个指针（邮箱已满）或指向 NULL 的指针（邮箱为空）。

如图 10.1 所示，任务或 ISR 可以调用 OSMboxPost() 或 OSMboxPostOpt()。但是，仅允许任务调用 OSMboxDel()、OSMboxPend() 和 OSMboxQuery()。您的应用程序可以拥有任意数量的邮箱。限制由 OS_CFG.H 中的 OS_MAX_EVENTS 设置。

### 图 10.1 任务、ISR 和消息邮箱之间的关系。

![](img/48effe1f78ef38c2e815fdb3029fd137_259_0.png)

## 10.00 创建邮箱，OSMboxCreate()

在使用邮箱之前需要先创建它。创建邮箱是通过调用 OSMboxCreate() 并指定指针的初始值来完成的。通常，初始值是 NULL 指针，但邮箱最初可以包含一条消息。如果使用邮箱来发出事件发生的信号（即发送消息），通常将其初始化为 NULL 指针，因为该事件（很可能）尚未发生。如果使用邮箱来访问共享资源，则使用非 NULL 指针初始化邮箱。在这种情况下，您基本上将邮箱用作二进制信号量。

创建邮箱的代码如列表 10.1 所示。

### 列表 10.1 创建邮箱。

```c
OS_EVENT *OSMboxCreate (void *msg)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
OS_EVENT *pevent;

if (OSIntNesting > 0) {
    return ((OS_EVENT *)0);
}

OS_ENTER_CRITICAL();
pevent = OSEventFreeList;
if (OSEventFreeList != (OS_EVENT *)0) {
    OSEventFreeList = (OS_EVENT *)OSEventFreeList->OSEventPtr;
}
OS_EXIT_CRITICAL();
if (pevent != (OS_EVENT *)0) {
    pevent->OSEventType = OS_EVENT_TYPE_MBOX;
    pevent->OSEventCnt = 0;
    pevent->OSEventPtr = msg;
    OS_EventWaitListInit(pevent);
}
return (pevent);
}
```

- L10.1(1) 分配了一个名为 cpu_sr 的局部变量以支持 OS_CRITICAL_METHOD 3。
- L10.1(2) OSMboxCreate() 首先确保您不是从 ISR 中调用此函数，因为这是不允许的。所有内核对象都需要从任务级代码或多任务启动之前创建。
- L10.1(3) OSMboxCreate() 然后尝试从 ECB 空闲列表中获取一个事件控制块（ECB）（参见图 6.5）。
- L10.1(4)
- L10.1(5) 空闲 ECB 的链表被调整以指向下一个空闲 ECB。
- L10.1(6)
- L10.1(7) 如果可用 ECB，则将 ECB 类型设置为 OS_EVENT_TYPE_MBOX。其他 OSMbox????() 函数调用会检查此结构成员，以确保 ECB 是正确的类型（即邮箱）。此检查可防止您在为消息队列创建的 ECB 上调用 OSMboxPost()。
- L10.1(8) 然后将 .OSEventCnt 字段初始化为零，因为消息邮箱不使用此字段。
- L10.1(9) 消息的初始值存储在 ECB 中。
- L10.1(10) 然后通过调用 OS_EventWaitListInit() 初始化等待列表 [参见第 6.04 节，“初始化 ECB，OS_EventWaitListInit()”]。由于正在初始化邮箱，没有任务在等待它，因此 OS_EventWaitListInit() 清除了 ECB 的 .OSEventGrp 和 .OSEventTbl[] 字段。
- L10.1(11) 最后，OSMboxCreate() 返回指向 ECB 的指针。此指针必须用于后续调用以操作邮箱 [OSMboxAccept()、OSMboxDel()、OSMboxPend()、OSMboxPost()、OSMboxPostOpt() 和 OSMboxQuery()]。该指针基本上用作邮箱句柄。如果不再有 ECB 可用，OSMboxCreate() 返回 NULL 指针。您应当养成检查返回值的习惯，以确保您获得所需的



结果。将 NULL 指针传递给 µC/OS-II 不会导致其失败，因为 µC/OS-II 会验证参数（不过仅当 OS_ARG_CHK_EN 设置为 1 时才会验证）。图 10.2 显示了 OSMboxCreate() 返回前 ECB 的内容。

### 图 10.2 OSMboxCreate() 返回前的 ECB

![](img/48effe1f78ef38c2e815fdb3029fd137_261_0.png)

## 10.01 删除邮箱，OSMboxDel()

删除邮箱的代码如清单 10.2 所示，且该代码仅在 OS_CFG.H 中将 OS_MBOX_DEL_EN 设置为 1 时才由编译器生成。您必须谨慎使用此函数，因为多个任务可能会尝试访问已删除的邮箱。一般而言，在删除邮箱之前，您应先删除所有可以访问该邮箱的任务。

### 清单 10.2 删除邮箱

```
OS_EVENT *OSMboxDel (OS_EVENT *pevent, INT8U opt, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
BOOLEAN tasks_waiting;

if (OSIntNesting > 0) {
    *err = OS_ERR_DEL_ISR;
    return (pevent);
}

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        *err = OS_ERR_PEVENT_NULL;
        return (pevent);
    }

    if (pevent->OSEventType != OS_EVENT_TYPE_MBOX) {
        *err = OS_ERR_EVENT_TYPE;
        return (pevent);
    }
#endif
    OS_ENTER_CRITICAL();
    if (pevent->OSEventGrp != 0x00) {
        tasks_waiting = TRUE;
    } else {
        tasks_waiting = FALSE;
    }
    switch (opt) {
        case OS_DEL_NO_PEND:
            if (tasks_waiting == FALSE) {
                pevent->OSEventType = OS_EVENT_TYPE_UNUSED;
                pevent->OSEventPtr = OSEventFreeList;
                OSEventFreeList = pevent;
                OS_EXIT_CRITICAL();
                *err = OS_NO_ERR;
                return ((OS_EVENT *)0);
            } else {
                OS_EXIT_CRITICAL();
                *err = OS_ERR_TASK_WAITING;
                return (pevent);
            }

        case OS_DEL_ALWAYS:
            while (pevent->OSEventGrp != 0x00) {
                OS_EventTaskRdy(pevent, (void *)0, OS_STAT_MBOX);
            }
            pevent->OSEventType = OS_EVENT_TYPE_UNUSED;
            pevent->OSEventPtr = OSEventFreeList;
            OSEventFreeList = pevent;
            OS_EXIT_CRITICAL();
            if (tasks_waiting == TRUE) {
                OS_Sched();
            }
*err = OS_NO_ERR;
return ((OS_EVENT *)0);
default:
OS_EXIT_CRITICAL();
*err = OS_ERR_INVALID_OPT;
return (pevent);
}
}
```

- L10.2(1) OSMboxDel() 首先确保此函数不是从 ISR 中调用，因为这是不允许的。

- L10.2(3) 我们随后验证 pevent，确保它不是 NULL 指针，并且它指向的 ECB 是作为邮箱创建的。

- L10.2(4) OSMboxDel() 随后确定是否有任务正在等待邮箱。标志 tasks_waiting 会相应地设置。

根据调用中指定的选项（即 opt），OSMboxDel() 要么仅在没有任务挂起于邮箱时删除邮箱（opt == OS_DEL_NO_PEND），要么即使有任务在等待也删除邮箱（opt == OS_DEL_ALWAYS）。

- L10.2(7) 当 opt 设置为 OS_DEL_NO_PEND 且没有任务正在等待邮箱时，OSMboxDel() 将 ECB 标记为未使用，并将 ECB 返回到 ECB 空闲列表。此过程允许创建另一个邮箱（或任何其他基于 ECB 的对象）。

- L10.2(8) 您应注意，OSMboxDel() 返回一个 NULL 指针，因为此时不应再通过原始指针访问邮箱。您应按如下方式调用 OSMboxDel()：

`MboxPtr = OSMboxDel(MboxPtr, opt, &err);`

此功能允许通过调用更改邮箱的指针。如果有任务正在等待邮箱（即 OS_ERR_TASK_WAITING），OSMboxDel() 会返回一个错误代码，因为指定 OS_DEL_NO_PEND 表示您不希望在有任务等待邮箱时删除邮箱。

- L10.2(10) 当 opt 设置为 OS_DEL_ALWAYS 时，所有正在等待邮箱的任务都会被就绪。每个任务都认为它收到了一个 NULL 消息。每个任务都应检查返回的指针以确保其非 NULL。此外，您应注意，在就绪每个任务期间，中断被禁用。当然，此功能会增加系统的中断延迟。

- L10.2(11)

- L10.2(12) 所有挂起任务就绪后，OSMboxDel() 将 ECB 标记为未使用，并将 ECB 返回到 ECB 空闲列表。

- L10.2(13) 仅当有任务正在等待邮箱时才会调用调度器。

- L10.2(14) 再次提醒，您应注意 OSMboxDel() 返回一个 NULL 指针，因为此时不应再通过原始指针访问邮箱。

## 10.02 在邮箱处等待消息，OSMboxPend()

等待消息到达邮箱的代码如清单 10.3 所示。

### 清单 10.3 在邮箱处等待消息（阻塞），OSMboxPend()。

```
void *OSMboxPend (OS_EVENT *pevent, INT16U timeout, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
void        *msg;

if (OSIntNesting > 0) {
    *err = OS_ERR_PEND_ISR;
    return ((void *)0);
}

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        *err = OS_ERR_PEVENT_NULL;
        return ((void *)0);
    }

    if (pevent->OSEventType != OS_EVENT_TYPE_MBOX) {
        *err = OS_ERR_EVENT_TYPE;
        return ((void *)0);
    }
#endif

OS_ENTER_CRITICAL();
msg = pevent->OSEventPtr;
if (msg != (void *)0) {
    pevent->OSEventPtr = (void *)0;
    OS_EXIT_CRITICAL();
    *err = OS_NO_ERR;
    return (msg);
}
OSTCBCur->OSTCBStat |= OS_STAT_MBOX;
OSTCBCur->OSTCBDly = timeout;
OS_EventTaskWait(pevent);
OS_EXIT_CRITICAL();
OS_Sched();
OS_ENTER_CRITICAL();
msg = OSTCBCur->OSTCBMsg;
if (msg != (void *)0) {
    OSTCBCur->OSTCBMsg = (void *)0;
    OSTCBCur->OSTCBStat = OS_STAT_RDY;
    OSTCBCur->OSTCBEventPtr = (OS_EVENT *)0;
    OS_EXIT_CRITICAL();
    *err = OS_NO_ERR;
    return (msg);
}
OS_EventTO(pevent);
OS_EXIT_CRITICAL();
*err = OS_TIMEOUT;
return ((void *)0);
}
```

- L10.3(1) OSMboxPend() 检查该函数是否由 ISR 调用。从 ISR 调用 OSMboxPend() 没有意义，因为 ISR 不能被挂起等待。相反，您应调用 OSMboxAccept()（参见第 10.05 节，“无需等待地获取消息（非阻塞），OSMboxAccept()”）。

- L10.3(2)

- L10.3(3) 如果 OS_ARG_CHK_EN（参见 OS_CFG.H）设置为 1，OSMboxPend() 会检查 pevent 不是 NULL 指针，并且 pevent 指向的 ECB 已由 OSMboxCreate() 创建。

- L10.3(4)

- L10.3(5)

- L10.3(6) 如果消息已存入邮箱（非 NULL 指针），则从邮箱中提取该消息并用 NULL 指针替换，函数会将邮箱中的消息返回给调用者。同时还会设置一个表示成功的错误代码。如果您的代码调用 OSMboxPend()，这就是您期望的结果，因为它表明另一个任务或 ISR 已经存入了一条消息。这是通过 OSMboxPend() 的最快路径。

如果邮箱为空，调用任务需要被挂起，直到另一个任务（或 ISR）通过邮箱发送一条消息[参见第 10.04 节，“向邮箱发送消息，OSMboxPostOpt()”]。OSMboxPend() 允许您将超时值（以整数个时钟滴答为单位）作为其参数之一（即 timeout）指定。此功能可避免无限期等待消息到达邮箱。如果超时值非零，OSMboxPend() 会挂起任务，直到邮箱收到消息或指定的超时期过期。请注意，超时值为 0 表示任务愿意永远等待消息到达。

- L10.3(7) 为挂起调用任务，OSMboxPend() 在任务的任务控制块（TCB）中设置状态标志，以指示该任务正在等待邮箱而被挂起。

- L10.3(8) 超时值也存储在 TCB 中，以便 OSTimeTick() 可以对其递减。您应回顾（参见第 3.11 节，“时钟滴答”）OSTimeTick() 会对每个创建任务的 .OSTCBDly 字段进行递减，前提是该字段非零。

- L10.3(9) 将任务挂起的实际工作由 OS_EventTaskWait() 完成[参见第 6.06 节，“使任务等待事件，OS_EventTaskWait()”]。

- L10.3(10) 由于调用任务不再处于可运行状态，因此会调用调度器来运行下一个最高优先级的就绪任务。就您的任务而言，它调用了 OSMboxPend()，并且不知道自己已被挂起，直到消息到达。当邮箱收到消息（或超时期过期）时，OSMboxPend() 会在 OS_Sched() 调用后立即恢复执行。

- L10.3(11) 当 OS_Sched() 返回时，OSMboxPend() 会检查是否有消息由 OSMboxPost() 放入任务的 TCB 中。

- L10.3(12) 如果是，则调用成功，消息会返回给调用者。

- L10.3(13) 如果未收到消息，则 OS_Sched() 必定是因为超时而返回。随后，调用任务通过调用 OS_EventTO() 从邮箱等待列表中移除。

- L10.3(14) 请注意，返回的指针被设置为 NULL，因为没有可返回的消息。调用任务应检查返回指针的内容或返回代码，以确定是否已收到有效消息。





## 10.03 向邮箱发送消息，OSMboxPost()

将消息存入邮箱的代码如清单 10.4 所示。

### 清单 10.4 向邮箱发布消息，OSMboxPost()。

```c
INT8U OSMboxPost (OS_EVENT *pevent, void *msg)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
    if (msg == (void *)0) {
        return (OS_ERR_POST_NULL_PTR);
    }
    if (pevent->OSEventType != OS_EVENT_TYPE_MBOX) {
        return (OS_ERR_EVENT_TYPE);
    }
#endif
    OS_ENTER_CRITICAL();
    if (pevent->OSEventGrp != 0x00) {
        OS_EventTaskRdy(pevent, msg, OS_STAT_MBOX);
        OS_EXIT_CRITICAL();
        OS_Sched();
        return (OS_NO_ERR);
    }
    if (pevent->OSEventPtr != (void *)0) {
        OS_EXIT_CRITICAL();
        return (OS_MBOX_FULL);
    }
    pevent->OSEventPtr = msg;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

- L10.4(1) 如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSMboxPost() 会检查 pevent 是否不是 NULL 指针，要发布的消息是否不是 NULL 指针，最后确保 ECB 是一个邮箱。
- L10.4(2) OSMboxPost() 随后检查是否有任务正在等待消息到达邮箱。当 ECB 中的 .OSEventGrp 字段包含非零值时，任务正在等待。
- L10.4(3) 等待消息的最高优先级任务由 OS_EventTaskRdy() 从等待列表中移除 [参见第 6.05 节，“使任务就绪，OS_EventTaskRdy()”]，并且该任务被设置为可运行。
- L10.4(4) 随后调用 OS_Sched() 以查看被设置就绪的任务是否现在是可运行的最高优先级任务。如果是，则会发生上下文切换 [仅当 OSMboxPost() 从任务中调用时]，并且就绪任务将被执行。如果就绪任务不是最高优先级任务，OS_Sched() 将返回，并且调用 OSMboxPost() 的任务继续执行。
- L10.4(5) 此时，没有任务在指定邮箱处等待消息。OSMboxPost() 随后检查邮箱中是否已经有一条消息。因为邮箱只能容纳一条消息，如果出现这种情况，将返回一个错误代码。
- L10.4(6) 如果没有任务在等待消息到达邮箱，则将消息指针保存在邮箱中。将指针存储在邮箱中允许下一个任务调用 OSMboxPend() 立即获取消息。

请注意，如果 OSMboxPost() 由 ISR 调用，则不会发生上下文切换，因为仅在 ISR 完成时调用 OSIntExit() 并且从最后一个嵌套 ISR 时，才会从 ISR 进行上下文切换（参见第 3.10 节，“µC/OS-II 下的中断”）。

## 10.04 向邮箱发送消息，OSMboxPostOpt()

您也可以使用名为 OSMboxPostOpt() 的备用且功能更强大的函数向邮箱发布消息。有两个发布调用用于与 µC/OS-II 早期版本保持向后兼容。OSMboxPostOpt() 是较新的函数，可以替代 OSMboxPost()。此外，OSMboxPostOpt() 允许向所有在邮箱上等待的任务（即广播）发布消息。将消息存入邮箱的代码如清单 10.5 所示。

### 清单 10.5 向邮箱发布消息，OSMboxPostOpt()。

```c
INT8U OSMboxPostOpt (OS_EVENT *pevent, void *msg, INT8U opt)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
    if (msg == (void *)0) {
        return (OS_ERR_POST_NULL_PTR);
    }
    if (pevent->OSEventType != OS_EVENT_TYPE_MBOX) {
        return (OS_ERR_EVENT_TYPE);
    }
#endif
    OS_ENTER_CRITICAL();
    if (pevent->OSEventGrp != 0x00) {
        if ((opt & OS_POST_OPT_BROADCAST) != 0x00) {
            while (pevent->OSEventGrp != 0x00) {
                OS_EventTaskRdy(pevent, msg, OS_STAT_MBOX);
            }
        } else {
            OS_EventTaskRdy(pevent, msg, OS_STAT_MBOX);
        }
        OS_EXIT_CRITICAL();
        OS_Sched();
        return (OS_NO_ERR);
    }
    if (pevent->OSEventPtr != (void *)0) {
        OS_EXIT_CRITICAL();
        return (OS_MBOX_FULL);
    }
    pevent->OSEventPtr = msg;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

- L10.5(1) 如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSMboxPostOpt() 会检查 pevent 是否不是 NULL 指针，要发布的消息是否不是 NULL 指针，最后检查以确保 ECB 是一个邮箱。
- L10.5(2) OSMboxPostOpt() 随后检查是否有任务正在等待消息到达邮箱。当 ECB 中的 .OSEventGrp 字段包含非零值时，任务正在等待。
- L10.5(5) 如果在 opt 参数中设置了 OS_POST_OPT_BROADCAST 位，则所有等待消息的任务都将接收该消息。所有等待消息的任务都由 OS_EventTaskRdy() 从等待列表中移除 [参见第 6.05 节，“使任务就绪，OS_EventTaskRdy()”]。您应该注意，中断禁用时间与等待从邮箱接收消息的任务数量成正比。
- L10.5(6) 如果未请求广播，则只有等待消息的最高优先级任务被设置为可运行。等待消息的最高优先级任务由 OS_EventTaskRdy() 从等待列表中移除。
- L10.5(7) 随后调用 OS_Sched() 以查看被设置就绪的任务是否现在是可运行的最高优先级任务。如果是，则会发生上下文切换 [仅当 OSMboxPostOpt() 从任务中调用时]，并且就绪任务将被执行。如果就绪任务不是最高优先级任务，OS_Sched() 将返回，并且调用 OSMboxPostOpt() 的任务继续执行。
- L10.5(8) 如果没有任务在等待消息，则要发布的消息需要放入邮箱。在这种情况下，OSMboxPostOpt() 确保邮箱中没有已经有一条消息。请记住，邮箱只能包含一条消息。如果尝试向已满的邮箱添加消息，将返回一个错误代码。
- L10.5(9) OSMboxPostOpt() 随后将消息存入邮箱。

请注意，如果 OSMboxPostOpt() 由 ISR 调用，则不会发生上下文切换，因为仅在 ISR 完成时调用 OSIntExit() 并且从最后一个嵌套 ISR 时，才会从 ISR 进行上下文切换（参见第 3.10 节，“µC/OS-II 下的中断”）。

## 10.05 获取消息而不等待（非阻塞），OSMboxAccept()

如果邮箱为空，您可以在不使任务休眠的情况下从邮箱获取消息。通过调用 OSMboxAccept() 来完成此操作，如清单 10.6 所示。

### 清单 10.6 获取消息而不等待。

```c
void *OSMboxAccept (OS_EVENT *pevent)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
void      *msg;

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return ((void *)0);
    }
    if (pevent->OSEventType != OS_EVENT_TYPE_MBOX) {
        return ((void *)0);
    }
#endif
    OS_ENTER_CRITICAL();
    msg = pevent->OSEventPtr;
    pevent->OSEventPtr = (void *)0;
    OS_EXIT_CRITICAL();
    return (msg);
}
```

- L10.6(1)
- L10.6(2) 如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSMboxAccept() 首先检查 pevent 是否不是 NULL 指针，并且 pevent 指向的 ECB 是否由 OSMboxCreate() 创建。
- L10.6(3) OSMboxAccept() 随后获取邮箱的当前内容，以确定是否有可用消息（即非 NULL 指针）。
- L10.6(4) 如果有可用消息，则邮箱被清空。您应该注意，即使消息已经包含 NULL 指针，也会执行此操作。此操作是出于性能考虑而执行的。
- L10.6(5) 最后，邮箱的原始内容将返回给调用者。

调用 OSMboxAccept() 的代码必须检查返回值。如果 OSMboxAccept() 返回 NULL 指针，则表示没有可用消息。非 NULL 指针表示消息已存入邮箱。ISR 应使用 OSMboxAccept() 而不是 OSMboxPend()。

您可以使用 OSMboxAccept() 刷新（即清空）邮箱的内容。

## 10.06 获取邮箱状态，OSMboxQuery()

OSMboxQuery() 允许您的应用程序获取用于消息邮箱的 ECB 的快照。此函数的代码如清单 10.7 所示。OSMboxQuery() 传递两个参数：pevent 包含指向消息邮箱的指针，该指针在创建邮箱时由 OSMboxCreate() 返回；pdata 是指向数据结构（OS_MBOX_DATA，参见 uCOS_II.H）的指针，该结构包含有关消息邮箱的信息。您的应用程序需要分配一个 OS_MBOX_DATA 类型的变量，用于接收所需邮箱的信息。我决定使用一个新数据结构，因为调用者只应关心邮箱特定的数据，而不是包含两个额外字段（.OSEventCnt 和 .OSEventType）的更通用的 OS_EVENT 数据结构。





OS_MBOX_DATA 包含消息的当前内容（.OSMsg）和等待消息到达的任务列表（.OSEventTbl[] 和 .OSEventGrp）。

### 清单 10.7 获取邮箱的状态。

```
INT8U OSMboxQuery (OS_EVENT *pevent, OS_MBOX_DATA *pdata)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif
INT8U *psrc;
INT8U *pdest;

#if OS_ARG_CHK_EN > 0
if (pevent == (OS_EVENT *)0) {											(1)
return (OS_ERR_PEVENT_NULL);
}
if (pevent->OSEventType != OS_EVENT_TYPE_MBOX) {				(2)
return (OS_ERR_EVENT_TYPE);
}
#endif
OS_ENTER_CRITICAL();
pdata->OSEventGrp = pevent->OSEventGrp;										(3)
psrc		= &pevent->OSEventTbl[0];
pdest		= &pdata->OSEventTbl[0];

#if OS_EVENT_TBL_SIZE > 0
*pdest++	= *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 1
*pdest++	= *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 2
*pdest++	= *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 3
*pdest++	= *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 4
    *pdest++    = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 5
    *pdest++    = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 6
    *pdest++    = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 7
    *pdest      = *psrc;
#endif

    pdata->OSMsg = pevent->OSEventPtr;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

- L10.7(1)
- L10.7(2) 与往常一样，如果 OS_ARG_CHK_EN 设置为 1，OSMboxQuery() 会检查 pevent 不是 NULL 指针，并且它指向包含邮箱的 ECB。
- L10.7(3) OSMboxQuery() 随后复制等待列表。你应该注意，我决定将复制作为内联代码，而不是使用循环，出于性能考虑。
- L10.7(4) 最后，来自 OS_EVENT 结构的当前消息被复制到 OS_MBOX_DATA 结构。

## 10.7 将邮箱用作二进制信号量

可以通过用非 NULL 指针初始化邮箱（[(void *)1 工作良好]）来将消息邮箱用作二进制信号量。请求信号量的任务调用 OSMboxPend()，并通过调用 OSMboxPost() 释放信号量。列表 10.8 展示了此过程的工作原理。如果您的应用程序只需要二进制信号量和邮箱，可以使用此技术来节省代码空间。在这种情况下，将 OS_MBOX_EN 设置为 1 且 OS_SEM_EN 设置为 0，以便仅使用邮箱，而不是同时使用邮箱和信号量。

### 清单 10.8 将邮箱用作二进制信号量。

```
OS_EVENT *MboxSem;

void Task1 (void *pdata)
{
    INT8U err;

    for (;;) {
        OSMboxPend(MboxSem, 0, &err); /* Obtain access to resource(s) */
        .
        .
        /* Task has semaphore, access resource(s) */
        .
        OSMboxPost(MboxSem, (void *)1); /* Release access to resource(s) */
    }
}
```

## 10.8 使用邮箱代替 OSTimeDly()

邮箱的超时功能可用于模拟对 OSTimeDly() 的调用。如列表 10.9 所示，如果在指定超时时间内未收到消息，Task1() 在时间段到期后恢复执行。此过程基本上与 OSTimeDly(TIMEOUT) 相同。但是，如果 Task2() 在超时到期前向邮箱发布一条虚拟消息，则任务可以由 Task2() 恢复。此操作与调用 OSTimeDlyResume() 相同（假设 Task1() 已调用 OSTimeDly()）。请注意，返回的消息被忽略，因为您实际上并不想从另一个任务或 ISR 获取消息。

### 清单 10.9 将邮箱用作时间延迟。

```
OS_EVENT *MboxTimeDly;

void Task1 (void *pdata)
{
    INT8U err;

    for (;;) {
        OSMboxPend(MboxTimeDly, TIMEOUT, &err);   /* Delay task */
        .       /* Code executed after time delay or dummy message is received */
        .
    }
}

void Task2 (void *pdata)
{
    INT8U err;

    for (;;) {
        OSMboxPost(MboxTimeDly, (void *)1);   /* Cancel delay for Task1 */
        .
        .
    }
}
```

# 消息队列管理

*消息队列*（或简称队列）是 µC/OS-II 对象，允许任务或 ISR 向另一个任务发送指针大小的变量。每个指针通常初始化为指向包含消息的某个应用程序特定数据结构。µC/OS-II 提供九项服务来访问消息队列：OSQCreate()、OSQDel()、OSQPend()、OSQPost()、OSQPostFront()、OSQPostOpt()、OSQAccept()、OSQFlush() 和 OSQQuery()。

要启用 µC/OS-II 消息队列服务，必须在 OS_CFG.H 中设置配置常量。具体来说，表 11.1 显示了基于 OS_CFG.H 中配置常量的值而编译哪些服务。你应该注意，当 OS_Q_EN 设置为 0 或 OS_MAX_QS 设置为 0 时，**无**队列服务被启用。要启用特定功能（即服务），只需将相应的配置常量设置为 1。你应该注意，OSQCreate() 和 OSQPend() 不能像其他服务那样单独禁用。这是因为在启用 µC/OS-II 消息队列管理时，它们始终是必需的。您必须至少启用一项发布服务：OSQPost()、OSQPostFront() 和 OSQPostOpt()。

### 表 11.1 OS_CFG.H 中的消息队列配置常量。

| µC/OS-II 事件标志服务 | 在 OS_CFG.H 中设置为 1 时启用 |
| :--- | :--- |
| OSQAccept() | OS_Q_ACCEPT_EN |
| OSQCreate() | |
| OSQDel() | OS_Q_DEL_EN |
| OSQFlush() | OS_Q_FLUSH_EN |
| OSQPend() | |
| OSQPost() | OS_Q_POST_EN |
| OSQPostFront() | OS_Q_POST_FRONT_EN |
| OSQPostOpt() | OS_Q_POST_OPT_EN |
| OSQQuery() | OS_Q_QUERY_EN |

图 11.1 显示了一个流程图，以说明任务、ISR 和消息队列之间的关系。请注意，用于表示队列的符号看起来像一个带有多个条目的邮箱。事实上，您可以将队列视为邮箱数组，只不过队列只关联一个等待列表。沙漏表示可以通过 OSQPend() 调用指定的超时。同样，指针指向的内容是应用程序特定的。N 表示队列持有的条目数。当您的应用程序在调用 OSQPend() 或 OSQAccept() 之前调用 OSQPost() [或 OSQPostFront() 或 OSQPostOpt()] N 次时，队列已满。
如您从图 11.1 中所见，任务或 ISR 可以调用 OSQPost()、OSQPostFront()、OSQPostOpt()、OSQFlush() 或 OSQAccept()。但是，只有任务被允许调用 OSQDel()、OSQPend() 和 OSQQuery()。

### 图 11.1 任务、ISR 和消息队列之间的关系。

![](img/48effe1f78ef38c2e815fdb3029fd137_277_0.png)

### 图 11.2 消息队列中使用的数据结构。

![](img/48effe1f78ef38c2e815fdb3029fd137_278_0.png)

图 11.2 显示了实现消息队列所需的不同数据结构。

- F11.2(1) 需要一个 ECB，因为您需要一个等待列表，并且使用 ECB 允许队列服务使用信号量、互斥量和邮箱所用的一些相同代码。
- F11.2(2) 创建消息队列时，会分配一个队列控制块（即 OS_Q，参见 OS_Q.C），并使用 OS_EVENT 中的 .OSEventPtr 字段将其链接到 ECB。
- F11.2(3) 但是，在创建队列之前，您需要分配一个包含所需队列条目数的指针数组。换句话说，数组中的元素数量对应于队列中的条目数。数组的起始地址作为参数传递给 OSQCreate()，以及数组的大小（元素数量）。事实上，只要内存占据连续位置，您实际上不需要使用数组。

OS_CFG.H 中的配置常量 OS_MAX_QS 指定了您的应用程序允许拥有的队列数量，且必须大于 0。初始化 µC/OS-II 时，会创建一个空闲队列控制块列表，如图 11.3 所示。

### 图 11.3 空闲队列控制块列表。

![](img/48effe1f78ef38c2e815fdb3029fd137_279_0.png)

队列控制块是用于维护队列信息的数据结构。它包含以下列表中描述的字段。请注意，字段前带有点号，以表明它们是结构体的成员，而不是简单变量。

- .OSQPtr 在空闲队列控制块列表中链接队列控制块。创建队列后，此字段不再使用。
- .OSQStart 包含指向消息队列存储区域起始位置的指针。您的应用程序必须在创建队列之前声明此存储区域。
- .OSQEnd 是指向队列末尾之后一个位置的指针。此指针用于将队列设为循环缓冲区。
- .OSQIn 是指向队列中下一条消息将被插入位置的指针。当 .OSQIn 等于 .OSQEnd 时，.OSQIn 会调整回消息存储区域的开头。
- .OSQOut 是指向要从队列中提取的下一条消息的指针。当 .OSQOut 等于 .OSQEnd 时，.OSQOut 会调整回消息存储区域的开头。.OSQOut 也用于插入消息 [参见 OSQPostFront() 和 OSQPostOpt()]。
- .OSQSize 包含消息存储区域的大小。队列的大小在创建队列时由您的应用程序确定。请注意，µC/OS-II 允许队列包含多达 65,535 个条目。
- .OSQEntries 包含消息队列中的当前条目数。当 .OSQEntries 为 0 时队列为空，当其等于 .OSQSize 时队列已满。创建队列时消息队列为空。

消息队列基本上是一个循环缓冲区，如图 11.4 所示。





### 图 11.4 消息队列作为指针的循环缓冲区。

![](img/48effe1f78ef38c2e815fdb3029fd137_280_0.png)

- F11.4(3) 每个条目包含一个指针。除非队列已满（即 .OSQEntries == .OSQSize），否则指向下一条消息的指针会被存入 .OSQIn 所指向的条目。在 .OSQIn 处存入指针实现了先进先出（FIFO）队列，这就是 OSQPost() 所做的操作。

- F11.4(2) µC/OS-II 通过指向 .OSQOut 之前的条目并在该位置存入指针来实现后进先出（LIFO）队列 [参见 OSQPostFront() 和 OSQPostOpt()]。

- F11.4(4) 当 .OSQEntries == .OSQSize 时，指针也被视为已满。消息指针始终从 .OSQOut 所指向的条目中提取。

- F11.4(5) 指针 .OSQStart 和 .OSQEnd 只是用于确定数组起始和结束位置的标记，以便 .OSQIn 和 .OSQOut 可以环绕以实现这种循环运动。

## 11.00 创建消息队列，OSQCreate()

消息队列（或简称队列）在使用前需要先创建。创建队列是通过调用 OSQCreate() 并向其传递两个参数来完成的：一个指向存储消息的数组的指针以及该数组的大小。该数组必须声明为指向 void 的指针数组，如下所示

```
void *MyArrayOfMsg[SIZE];
```

你会将 MyArrayOfMsg[] 的地址以及该数组的大小传递给 OSQCreate()。消息队列被假定为最初为空——它不包含任何消息。

创建队列的代码如清单 11.1 所示。

### 清单 11.1 创建消息队列。

```
OS_EVENT *OSQCreate (void **start, INT16U size)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_EVENT  *pevent;
    OS_Q      *pq;

    if (OSIntNesting > 0) {
        return ((OS_EVENT *)0);
    }

    OS_ENTER_CRITICAL();
    pevent = OSEventFreeList;
    if (OSEventFreeList != (OS_EVENT *)0) {
        OSEventFreeList = (OS_EVENT *)OSEventFreeList->OSEventPtr;
    }
    OS_EXIT_CRITICAL();
    if (pevent != (OS_EVENT *)0) {
        OS_ENTER_CRITICAL();
        pq = OSQFreeList;
        if (pq != (OS_Q *)0) {
            OSQFreeList       = OSQFreeList->OSQPtr;
            OS_EXIT_CRITICAL();
            pq->OSQStart      = start;
            pq->OSQEnd        = &start[size];
            pq->OSQIn         = start;
            pq->OSQOut        = start;
            pq->OSQSize       = size;
            pq->OSQEntries    = 0;
            pevent->OSEventType = OS_EVENT_TYPE_Q;
            pevent->OSEventCnt  = 0;
            pevent->OSEventPtr  = pq;
            OSEventWaitListInit(pevent);
        } else {
            pevent->OSEventPtr = (void *)OSEventFreeList;
            OSEventFreeList    = pevent;
            OS_EXIT_CRITICAL();
        }
    }
}
```

- L11.1(1) 分配了一个名为 cpu_sr 的局部变量，以支持 OS_CRITICAL_METHOD == 3。

- L11.1(2) OSQCreate() 首先确保你不是从 ISR 中调用此函数，因为这是不允许的。所有内核对象都需要从任务级代码或多任务开始之前创建。

- L11.1(3) OSQCreate() 然后尝试从 ECB 空闲链表中获取一个 ECB（参见图 6.5），并相应地调整链表。

- L11.1(4) 如果有可用的 ECB，OSQCreate() 尝试从队列控制块空闲链表中分配一个队列控制块（OS_Q）（参见图 11.3），并相应地调整链表。

- L11.1(5)

- L11.1(6) 如果从空闲链表中有可用的队列控制块，则初始化队列控制块的字段，随后初始化 ECB 的字段。你应该注意，.OSEventType 字段被设置为 OS_EVENT_TYPE_Q，以便后续的消息队列服务可以检查 ECB 的有效性。

- L11.1(7) 等待列表被清除，表示当前没有任务正在等待消息队列。

- L11.1(8) 如果有可用的 ECB 但没有可用的队列控制块，则将 ECB 返回到空闲链表，因为除非我们也有一个队列控制块，否则无法满足创建队列的请求。

- L11.1(9) OSQCreate() 在成功创建消息队列时返回指向 ECB 的指针，否则返回 NULL 指针。如果该指针不是 NULL，则必须在后续操作消息队列的调用中使用它。该指针用作队列的句柄。

### 清单 11.1 创建消息队列。（续）

```
pevent = (OS_EVENT *)0;
}
}
return (pevent);           (9)
}
```

- L11.1(6) 如果从空闲链表中有可用的队列控制块，则初始化队列控制块的字段，随后初始化 ECB 的字段。你应该注意，.OSEventType 字段被设置为 OS_EVENT_TYPE_Q，以便后续的消息队列服务可以检查 ECB 的有效性。

- L11.1(7) 等待列表被清除，表示当前没有任务正在等待消息队列。

- L11.1(8) 如果有可用的 ECB 但没有可用的队列控制块，则将 ECB 返回到空闲链表，因为除非我们也有一个队列控制块，否则无法满足创建队列的请求。

- L11.1(9) OSQCreate() 在成功创建消息队列时返回指向 ECB 的指针，否则返回 NULL 指针。如果该指针不是 NULL，则必须在后续操作消息队列的调用中使用它。该指针用作队列的句柄。

## 11.01 删除消息队列，OSQDel()

删除消息队列的代码如清单 11.2 所示，且该代码仅在 OS_CFG.H 中将 OS_Q_DEL_EN 设置为 1 时由编译器生成。你必须谨慎使用此函数，因为多个任务可能会尝试访问已删除的消息队列。一般来说，在删除消息队列之前，你首先删除所有可以访问该消息队列的任务。

### 清单 11.2 删除消息队列。

```
OS_EVENT *OSQDel (OS_EVENT *pevent, INT8U opt, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
```

### 清单 11.2 删除消息队列。（续）

```
#endif
BOOLEAN tasks_waiting;
OS_Q *pq;

if (OSIntNesting > 0) {
    *err = OS_ERR_DEL_ISR;
    return ((OS_EVENT *)0);
}

#if OS_ARG_CHK_EN > 0
if (pevent == (OS_EVENT *)0) {
    *err = OS_ERR_PEVENT_NULL;
    return (pevent);
}

if (pevent->OSEventType != OS_EVENT_TYPE_Q) {
    *err = OS_ERR_EVENT_TYPE;
    return (pevent);
}

#endif
OS_ENTER_CRITICAL();
if (pevent->OSEventGrp != 0x00) {
    tasks_waiting = TRUE;
} else {
    tasks_waiting = FALSE;
}

switch (opt) {
    case OS_DEL_NO_PEND:
        if (tasks_waiting == FALSE) {
            pq = pevent->OSEventPtr;
            pq->OSQPtr = OSQFreeList;
            OSQFreeList = pq;
            pevent->OSEventType = OS_EVENT_TYPE_UNUSED;
            pevent->OSEventPtr = OSEventFreeList;
            OSEventFreeList = pevent;
            OS_EXIT_CRITICAL();
            *err = OS_NO_ERR;
            return ((OS_EVENT *)0);
        }
}
```

### 清单 11.2 删除消息队列。（续）

```
} else {
    OS_EXIT_CRITICAL();
    *err = OS_ERR_TASK_WAITING;
    return (pevent);
}

case OS_DEL_ALWAYS:
    while (pevent->OSEventGrp != 0x00) {      (9)
        OS_EventTaskRdy(pevent, (void *)0, OS_STAT_0);   (10)
    }
    pq             = pevent->OSEventPtr;       (11)
    pq->OSQptr     = OSQFreeList;
    OSQFreeList    = pq;
    pevent->OSEventType = OS_EVENT_TYPE_UNUSED;   (12)
    pevent->OSEventPtr  = OSEventFreeList;        (13)
    OSEventFreeList     = pevent;
    OS_EXIT_CRITICAL();
    if (tasks_waiting == TRUE) {
        OS_Sched();                              (14)
    }
    *err = OS_NO_ERR;
    return ((OS_EVENT *)0);                      (15)

default:
    OS_EXIT_CRITICAL();
    *err = OS_ERR_INVALID_OPT;
    return (pevent);
}
}
```

- L11.2(1) OSQDel() 首先确保此函数不是从 ISR 中调用的，因为这是不允许的。

- L11.2(2)

- L11.2(3) 如果 OS_ARG_CHK_EN（参见 OS_CFG.H）被设置为 1，OSQDel() 验证 pevent 以确保它不是 NULL 指针，并且它指向一个作为队列创建的 ECB。

- L11.2(4) OSQDel() 然后确定是否有任何任务正在等待队列。标志 tasks_waiting 相应地被设置。

基于调用中指定的选项（即 opt），OSQDel() 要么仅在没有任务挂起于队列时删除队列（opt == OS_DEL_NO_PEND），要么即使有任务在等待也删除队列（opt == OS_DEL_ALWAYS）。

- L11.2(5) 当 opt 设置为 OS_DEL_NO_PEND 且没有任务正在等待队列时，OSQDel() 首先将队列控制块返回到空闲链表。

- L11.2(7) OSQDel() 然后将 ECB 标记为未使用，并将 ECB 返回到 ECB 空闲链表。此过程允许创建另一个消息队列（或任何其他基于 ECB 的对象）。

- L11.2(8) 你应该注意，OSQDel() 返回一个 NULL 指针，因为此时不应再通过原始指针访问队列。你应该按如下方式调用 OSQDel() QPtr = OSQDel(QPtr, opt, &err)；如果有任务正在等待队列（即 OS_ERR_TASK_WAITING），OSQDel() 返回一个错误代码，因为通过指定 OS_DEL_NO_PEND 你表示如果有任务正在等待队列，你不希望删除队列。

- L11.2(10) 当 opt 设置为 OS_DEL_ALWAYS 时，所有正在等待队列的任务都被就绪。每个任务都认为它收到了一条消息，但实际上没有消息被发送。任务应该检查返回给它的指针以确保它不是 NULL。此外，你应该注意，在就绪每个任务期间中断被禁用。此功能当然会增加系统的中断延迟。

- L11.2(11) OSQDel() 然后将队列控制块返回到空闲链表。

- L11.2(13) 在所有挂起任务被就绪后，OSQDel() 将 ECB 标记为未使用，并将 ECB 返回到 ECB 空闲链表。

- L11.2(14) 仅当有任务正在等待队列时才调用调度程序。

- L11.2(15) 再次，你应该注意，OSQDel() 返回一个 NULL 指针，因为此时不应再通过原始指针访问队列。

## 11.02 等待队列中的消息（阻塞），OSQPend()

等待消息到达队列的代码如清单 11.3 所示。

### 清单 11.3 等待消息到达队列。

```
void  *OSQPend (OS_EVENT *pevent, INT16U timeout, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    void      *msg;
    OS_Q      *pq;
```





### 清单 11.3 等待消息到达队列。

```c
if (OSIntNesting > 0) {
    *err = OS_ERR_PEND_ISR;
    return ((void *)0);
}
#if OS_ARG_CHK_EN > 0
if (pevent == (OS_EVENT *)0) {
    *err = OS_ERR_PEVENT_NULL;
    return ((void *)0);
}
if (pevent->OSEventType != OS_EVENT_TYPE_Q) {
    *err = OS_ERR_EVENT_TYPE;
    return ((void *)0);
}
#endif
OS_ENTER_CRITICAL();
pq = (OS_Q *)pevent->OSEventPtr;
if (pq->OSQEntries > 0) {
    msg = *pq->OSQout++;
    pq->OSQEntries--;
    if (pq->OSQout == pq->OSQEnd) {
        pq->OSQout = pq->OSQStart;
    }
    OS_EXIT_CRITICAL();
    *err = OS_NO_ERR;
    return (msg);
}
OSTCBCur->OSTCBStat |= OS_STAT_Q;
OSTCBCur->OSTCBDly = timeout;
OS_EventTaskWait(pevent);
OS_EXIT_CRITICAL();
OS_Sched();
OS_ENTER_CRITICAL();
msg = OSTCBCur->OSTCBMsg;
if (msg != (void *)0) {
    OSTCBCur->OSTCBMsg    = (void *)0;                      (15)
    OSTCBCur->OSTCBStat   = OS_STAT_RDY;
    OSTCBCur->OSTCBEventPtr = (OS_EVENT *)0;
    OS_EXIT_CRITICAL();
    *err                  = OS_NO_ERR;
    return (msg);
}
OS_EventTO(pevent);                                         (16)
OS_EXIT_CRITICAL();
*err = OS_TIMEOUT;
return ((void *)0);                                         (17)
}
```

- L11.3(1) 从中断服务例程（ISR）中调用 OSQPend() 没有意义，因为 ISR 不能被挂起等待。相反，你应该调用 OSQAccept()（参见第 11.06 节，“不等待获取消息，OSQAccept()”）。

- L11.3(2)

- L11.3(3) 如果 OS_ARG_CHK_EN（参见 OS_CFG.H）设置为 1，OSQPend() 将验证 pevent 不是 NULL 指针，并且 pevent 指向的事件控制块（ECB）已由 OSQCreate() 创建。

- L11.3(4)

- L11.3(5) 当 .OSQEntries 大于 0 时，即有消息可用。在这种情况下，OSQPend() 获取队列控制块中 .OSQOut 字段所指向的消息，将消息指针存储在 msg 中，并移动 .OSQOut 指针使其指向队列中的下一项。

- L11.3(6) OSQPend() 随后递减队列中剩余条目的数量，因为前面的操作消耗了该条目（即，移除了最旧的消息）。

- L11.3(7)

- L11.3(8) 由于消息队列是一个循环缓冲区，OSQPend() 需要检查 .OSQOut 是否已移过数组中的最后一个有效条目。然而，当发生这种情况时，.OSQOut 会被调整为指回数组的开头。

- L11.3(9) 从队列中提取的消息随后返回给 OSQPend() 的调用者。这就是你调用 OSQPend() 时所期望的路径。它也恰好是最快的路径。

如果消息队列为空，调用任务需要被挂起，直到另一个任务（或 ISR）通过队列发送一条消息（参见第 11.04 节，“向队列发送消息（LIFO），OSQPostFront()”）。OSQPend() 允许你将超时值（以整数滴答数指定）作为其参数之一（即 timeout）指定。此功能可用于避免无限期等待消息到达队列。如果超时值非零，OSQPend() 将挂起任务，直到队列接收到一条消息或指定的超时周期过期。请注意，超时值为 0 表示任务愿意永远等待消息到达。

- L11.3(10) 为了挂起调用任务，OSQPend() 在任务的任务控制块（TCB）中设置状态标志，以指示任务正在等待队列而被挂起。

- L11.3(11) 超时值也存储在 TCB 中，以便 OSTimeTick() 可以对其递减。你应该回顾（参见第 3.11 节，“时钟滴答”）OSTimeTick() 会递减每个创建任务的 .OSTCBDly 字段，如果它非零的话。

- L11.3(12) 将任务挂起的实际工作由 OS_EventTaskWait() 完成[参见第 6.06 节，“使任务等待事件，OS_EventTaskWait()”]。

- L11.3(13) 由于调用任务不再处于可运行状态，因此调用调度程序来运行下一个最高优先级的可运行任务。就你的任务而言，它调用了 OSQPend()，并且不知道自己已被挂起，直到消息到达。当队列接收到一条消息（或超时周期过期）时，OSQPend() 在 OS_Sched() 调用后立即恢复执行。

- L11.3(14) 当 OS_Sched() 返回时，OSQPend() 检查是否有消息由 OSQPost() 放置在任务的 TCB 中。

- L11.3(15) 如果是，调用成功，消息返回给调用者。

- L11.3(16) 如果未接收到消息，则 OS_Sched() 必然是因为超时而返回。随后，调用任务通过调用 OS_EventTO() 从队列等待列表中移除。

- L11.3(17) 请注意，返回的指针被设置为 NULL，因为没有可返回的消息。调用任务应检查返回指针的内容或返回代码，以确定是否已接收到有效消息。

## 11.03 向队列发送消息（FIFO），OSQPost()

将消息存入队列的代码如列表 11.4 所示。

### 清单 11.4 将消息存入队列（FIFO），OSQPost()。

```c
INT8U OSQPost (OS_EVENT *pevent, void *msg)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    OS_Q *pq;

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }

    if (msg == (void *)0) {
        return (OS_ERR_POST_NULL_PTR);
    }

    if (pevent->OSEventType != OS_EVENT_TYPE_Q) {
        return (OS_ERR_EVENT_TYPE);
    }
#endif
OS_ENTER_CRITICAL();
if (pevent->OSEventGrp != 0x00) {
    OS_EventTaskRdy(pevent, msg, OS_STAT_Q);
    OS_EXIT_CRITICAL();
    OS_Sched();
    return (OS_NO_ERR);
}

pq = (OS_Q *)pevent->OSEventPtr;
if (pq->OSQEntries >= pq->OSQSize) {
    OS_EXIT_CRITICAL();
    return (OS_Q_FULL);
}

*pq->OSQIn++ = msg;
pq->OSQEntries++;
if (pq->OSQIn == pq->OSQEnd) {
    pq->OSQIn = pq->OSQStart;
}

OS_EXIT_CRITICAL();
return (OS_NO_ERR);
}
```

- L11.4(1)

- L11.4(2)

- L11.4(3) 如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSQPost() 将检查 pevent 不是 NULL 指针，正在发布的消息也不是 NULL 指针，最后检查以确保 ECB 是一个队列。

- L11.4(4) OSQPost() 随后检查是否有任务正在等待消息到达队列。当 ECB 中的 .OSEventGrp 字段包含非零值时，任务正在等待。

- L11.4(5) 等待消息的最高优先级任务由 OS_EventTaskRdy() 从等待列表中移除[参见第 6.05 节，“使任务就绪，OS_EventTaskRdy()”]，并且该任务被设置为可运行。

- L11.4(6) 随后调用 OS_Sched() 以查看被设置为就绪的任务是否现在是最高优先级的可运行任务。如果是，则会发生上下文切换[仅当 OSQPost() 从任务中调用时]，并且就绪任务被执行。如果就绪任务不是最高优先级任务，OS_Sched() 返回，并且调用 OSQPost() 的任务继续执行。

- L11.4(7) 如果没有任务正在等待消息，则要发布的消息需要放入队列。在这种情况下，OSQPost() 确保队列中仍有空间。如果尝试向已满的队列添加消息，将返回错误代码。

- L11.4(8)

- L11.4(9) 如果没有任务正在等待消息到达队列且队列未满，则要发布的消息将插入下一个空闲位置（FIFO），并且队列中的条目数递增。

- L11.4(10) 最后，OSQPost() 调整循环缓冲区指针以准备下一次发布。

请注意，如果 OSQPost() 由 ISR 调用，则不会发生上下文切换，因为从 ISR 的上下文切换仅在 ISR 完成时调用 OSIntExit() 并且从最后一个嵌套 ISR 时发生（参见第 3.10 节，“μC/OS-II 下的中断”）。

## 11.04 向队列发送消息（LIFO），OSQPostFront()

OSQPostFront() 基本上与 OSQPost() 相同，只是 OSQPostFront() 使用 .OSQOut 而不是 .OSQIn 作为下一条目插入的指针。代码如列表 11.5 所示。

### 清单 11.5 将消息存入队列（LIFO），OSQPostFront()。

```c
INT8U OSQPostFront (OS_EVENT *pevent, void *msg)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_Q      *pq;

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }

    if (msg == (void *)0) {
        return (OS_ERR_POST_NULL_PTR);
    }

    if (pevent->OSEventType != OS_EVENT_TYPE_Q) {
        return (OS_ERR_EVENT_TYPE);
```




### 清单 11.5 将消息存入队列 (LIFO)，OSQPostFront()。（续）

```
}
#endif
OS_ENTER_CRITICAL();
if (pevent->OSEventGrp != 0x00) {
    OS_EventTaskRdy(pevent, msg, OS_STAT_Q);
    OS_EXIT_CRITICAL();
    OS_Sched();
    return (OS_NO_ERR);
}
pq = (OS_Q *)pevent->OSEventPtr;
if (pq->OSQEntries >= pq->OSQSize) {
    OS_EXIT_CRITICAL();
    return (OS_Q_FULL);
}
if (pq->OSQout == pq->OSQStart) {
    pq->OSQout = pq->OSQEnd;
}
pq->OSQout--;
*pq->OSQout = msg;
pq->OSQEntries++;
OS_EXIT_CRITICAL();
return (OS_NO_ERR);
}
```

- L11.5(1)
- L11.5(2) 应当注意，.OSQout 指向已插入的条目，因此必须使 .OSQout 指向前一个条目。如果 .OSQout 指向数组的开头，那么递减实际上意味着将 .OSQout 定位到数组的末尾。
- L11.5(3) 但是，.OSQEnd 指向数组之后的一个条目，因此需要调整 .OSQout 使其在范围内。OSQPostFront() 实现了一个 LIFO 队列，因为 OSQPend() 提取的下一条消息是 OSQPostFront() 插入的最后一条消息。

## 11.05 向队列发送消息 (FIFO 或 LIFO)，OSQPostOpt()

还可以使用名为 OSQPostOpt() 的替代且更灵活的函数向队列发布消息。有三个发布调用用于与 µC/OS-II 早期版本保持向后兼容。OSQPostOpt() 是较新的函数，可以用单次调用替代 OSQPost() 和 OSQPostFront()。此外，OSQPostOpt() 允许向等待队列的所有任务（即广播）发布消息。将消息存入队列的代码如列表 11.6 所示。

### 清单 11.6 将消息存入队列 (广播、FIFO 或 LIFO)，OSQPostOpt()。

```
INT8U  OSQPostOpt (OS_EVENT *pevent, void *msg, INT8U opt)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_Q      *pq;

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }

    if (msg == (void *)0) {
        return (OS_ERR_POST_NULL_PTR);
    }

    if (pevent->OSEventType != OS_EVENT_TYPE_Q) {
        return (OS_ERR_EVENT_TYPE);
    }
#endif

    OS_ENTER_CRITICAL();
    if (pevent->OSEventGrp != 0x00) {
        if ((opt & OS_POST_OPT_BROADCAST) != 0x00) {
            while (pevent->OSEventGrp != 0x00) {
                OS_EventTaskRdy(pevent, msg, OS_STAT_Q);
            }
        } else {
            OS_EventTaskRdy(pevent, msg, OS_STAT_Q);
        }

        OS_EXIT_CRITICAL();
        OS_Sched();
        return (OS_NO_ERR);
    }
    pq = (OS_Q *)pevent->OSEventPtr;
    if (pq->OSQEntries >= pq->OSQSize) {
        OS_EXIT_CRITICAL();
        return (OS_Q_FULL);
    }
    if ((opt & OS_POST_OPT_FRONT) != 0x00) {
        if (pq->OSQOut == pq->OSQStart) {
            pq->OSQOut = pq->OSQEnd;
        }
        pq->OSQOut--;
        *pq->OSQOut = msg;
    } else {
        *pq->OSQIn++ = msg;
        if (pq->OSQIn == pq->OSQEnd) {
            pq->OSQIn = pq->OSQStart;
        }
    }
    pq->OSQEntries++;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

- L11.6(1)
- L11.6(2)
- L11.6(3) 如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSQPostOpt() 会检查 pevent 不是 NULL 指针，检查要发布的消息也不是 NULL 指针，最后检查确保 ECB 是一个队列。
- L11.6(4) OSQPost() 随后检查是否有任务正在等待消息到达队列。当 ECB 中的 .OSEventGrp 字段包含非零值时，表示有任务在等待。
- L11.6(5)
- L11.6(6) 如果在 opt 参数中设置了 OS_POST_OPT_BROADCAST 位，则所有等待消息的任务都会收到该消息。所有等待该消息的任务都会被 OS_EventTaskRdy() 从等待列表中移除 [参见第 6.05 节，“使任务就绪，OS_EventTaskRdy()”]。应当注意，中断禁用时间与等待队列消息的任务数量成正比。
- L11.6(7) 如果未请求广播，则只有等待消息的最高优先级任务会被设为可运行。等待该消息的最高优先级任务会被 OS_EventTaskRdy() 从等待列表中移除。

- L11.6(8) 随后会调用 OS_Sched() 来查看被设为就绪的任务是否现在是最高优先级的可运行任务。如果是，则会发生上下文切换 [仅当 OSQPostOpt() 从任务中调用时]，并执行被就绪的任务。如果被就绪的任务不是最高优先级任务，OS_Sched() 返回，调用 OSQPostOpt() 的任务继续执行。

- L11.6(9) 如果没有任务等待消息，则要发布的消息需要放入队列。在这种情况下，OSQPostOpt() 会确保队列中仍有可用空间。如果尝试向已满队列添加消息，将返回错误代码。

- L11.6(10) OSQPostOpt() 随后检查 opt 参数，以查看调用任务是希望以 FIFO 还是 LIFO（将 opt 设置为 OS_POST_OPT_FRONT）顺序发布消息。

- L11.6(11) 如果选择 LIFO 顺序，OSQPostOpt() 会模拟 OSQPostFront()。

- L11.6(12) 如果是 FIFO 顺序，OSQPostOpt() 会模拟 OSQPost()。

- L11.6(13) 无论哪种情况，队列中的条目数都会递增。

应当注意，如果 OSQPostOpt() 由 ISR 调用，则不会发生上下文切换，因为从 ISR 进行的上下文切换仅在 ISR 完成时调用 OSIntExit() 以及从最后一个嵌套 ISR 时才会发生 [参见第 3.10 节，“µC/OS-II 下的中断”]。

## 11.06 不等待获取消息，OSQAccept()

可以通过调用 OSQAccept() 从队列中获取消息而无需让任务休眠（非阻塞）。此函数的代码如列表 11.7 所示。

### 清单 11.7 不等待获取消息 (非阻塞)，OSQAccept()。

```
void *OSQAccept (OS_EVENT *pevent)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    void *msg;
    OS_Q *pq;
#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return ((void *)0);
    }
    if (pevent->OSEventType != OS_EVENT_TYPE_Q) {
        return ((void *)0);
    }
#endif
    OS_ENTER_CRITICAL();
    pq = (OS_Q *)pevent->OSEventPtr;
    if (pq->OSQEntries > 0) {
        msg = *pq->OSQout++;
        pq->OSQEntries--;
        if (pq->OSQout == pq->OSQEnd) {
            pq->OSQout = pq->OSQStart;
        }
    } else {
        msg = (void *)0;
    }
    OS_EXIT_CRITICAL();
    return (msg);
}
```

- L11.7(1)
- L11.7(2) 如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSQAccept() 首先会检查 pevent 不是 NULL 指针，并且 pevent 指向的 ECB 是由 OSQCreate() 创建的。
- L11.7(3) OSQAccept() 随后通过查看 .OSQEntries 队列控制块字段来检查队列中是否有条目。
- L11.7(4)
- L11.7(5) 如果有消息可用，则从队列中检索最旧的消息 (FIFO) 并将其复制到局部指针 msg，同时将队列中的条目数减一以反映提取操作。
- L11.7(6) OSQAccept() 随后通过将 .OSQout 指针移动到下一个条目来调整循环队列指针。
- L11.7(7) 如果队列中没有条目，则将局部指针设置为 NULL。

调用 OSQAccept() 的代码需要检查返回值。如果 OSQAccept() 返回 NULL 指针，则表示没有可用消息。你不希望应用程序解引用 NULL 指针，因为按照惯例，NULL 指针是无效的。非 NULL 指针表示有可用的消息指针。ISR 可以使用 OSQAccept()。

## 11.07 清空队列，OSQFlush()

OSQFlush() 允许你移除队列中发布的所有消息，并基本上从一个新队列开始。此函数的代码如列表 11.8 所示。

### 清单 11.8 清空队列内容。

```
INT8U OSQFlush (OS_EVENT *pevent)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    OS_Q *pq;

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
    if (pevent->OSEventType != OS_EVENT_TYPE_Q) {
        return (OS_ERR_EVENT_TYPE);
    }
#endif

    OS_ENTER_CRITICAL();
    pq = (OS_Q *)pevent->OSEventPtr;
    pq->OSQIn = pq->OSQStart;
    pq->OSQout = pq->OSQStart;
    pq->OSQEntries = 0;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

- L11.8(1)
- L11.8(2) 如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSQFlush() 首先会检查 pevent 不是 NULL 指针，并且 pevent 指向的 ECB 是由 OSQCreate() 创建的。
- L11.8(3) IN 和 OUT 指针被重置到数组的开头，条目数被清零。我决定不检查是否有任务在队列上挂起，因为这无论如何都无关紧要，且会花费更多处理时间。换句话说，如果有任务在队列上等待，那么 .OSQEntries 已经被设置为 0。唯一的区别是 .OSQIn 和 .OSQout 可能指向数组中的其他位置。也没有必要用 NULL 指针填充队列。




## 11.08 获取队列状态，OSQQuery()

OSQQuery() 允许您的应用程序获取消息队列内容的快照。该函数的代码如清单 11.9 所示。OSQQuery() 传递两个参数：pevent 包含指向消息队列的指针，该指针由 OSQCreate() 在创建队列时返回；pdata 是指向数据结构（OS_Q_DATA，参见 uCOS_II.H）的指针，该结构包含有关消息队列的信息。因此，您的应用程序需要分配一个 OS_Q_DATA 类型的变量，以接收所需队列的信息。OS_Q_DATA 包含以下字段：

- .OSMsg 包含 .OSQOut 指向的内容（如果队列中有条目）。如果队列为空，.OSMsg 将包含一个 NULL 指针。
- .OSNMsgs 包含队列中的消息数量（即 .OSQEntries 的副本）。
- .OSQSize 包含队列的大小（条目数）。
- .OSQTbl[]
- .OSEventGrp 包含消息队列等待列表的快照。因此，OSQQuery() 的调用者可以确定有多少个任务正在等待队列。

```
Listing 11.9 Obtaining the status of a queue.

INT8U OSQQuery (OS_EVENT *pevent, OS_Q_DATA *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    OS_Q *pq;
    INT8U *psrc;
    INT8U *pdest;

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
    if (pevent->OSEventType != OS_EVENT_TYPE_Q) {
        return (OS_ERR_EVENT_TYPE);
    }
#endif

OS_ENTER_CRITICAL();
pdata->OSEventGrp = pevent->OSEventGrp;
psrc = &pevent->OSEventTbl[0];
pdest = &pdata->OSEventTbl[0];

#if OS_EVENT_TBL_SIZE > 0
    *pdest++ = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 1
    *pdest++      = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 2
    *pdest++      = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 3
    *pdest++      = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 4
    *pdest++      = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 5
    *pdest++      = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 6
    *pdest++      = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 7
    *pdest        = *psrc;
#endif
    pq = (OS_Q *)pevent->OSEventPtr;
    if (pq->OSQEntries > 0) {
        pdata->OSMsg = *pq->OSQout;
    } else {
        pdata->OSMsg = (void *)0;
    }
    pdata->OSNMsgs = pq->OSQEntries;
    pdata->OSQSize = pq->OSQSize;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

- L11.9(1)
- L11.9(2) 与往常一样，如果 OS_ARG_CHK_EN 设置为 1，OSQQuery() 会检查 pevent 不是 NULL 指针，并且它指向包含队列的 ECB。
- L11.9(3) OSQQuery() 随后复制等待列表。您应该注意，我决定将复制作为内联代码，而不是使用循环，出于性能考虑。
- L11.9(4) 如果队列不为空，最旧的消息将从队列中提取（但不删除）并复制到 .OSMsg。换句话说，OSQQuery() 不会移动 .OSQout 指针。如果队列中没有消息，.OSMsg 包含一个 NULL 指针。
- L11.9(5)
- L11.9(6) 最后，当前条目数和队列大小分别放置在 OS_Q_DATA 结构的 .OSNMsgs 和 .OSQSize 字段中。

## 11.09 读取模拟输入时使用消息队列

在控制应用中，定期读取模拟输入通常很有用。要完成此任务，请创建一个名为 OSTimeDly() 的任务 [参见第 5.00 节，“延迟任务，OSTimeDly()”] 并指定所需的采样周期。

如清单 11.5 所示，您可以改用消息队列，并让您的任务带超时地 pend 在队列上。超时对应所需的采样周期。如果没有其他任务向队列发送消息，则在指定超时后恢复任务，这基本上模拟了 OSTimeDly() 函数。

您可能会好奇，既然 OSTimeDly() 已经足够好用，我为什么决定使用队列。通过添加队列，其他任务可以通过发送消息来中止等待，从而强制立即转换。如果您为消息添加一些智能，您可以告诉模数转换器（ADC）任务转换特定通道，告诉任务提高采样率，等等。换句话说，您可以对任务说：“你现在能为我转换模拟输入 3 吗？”在服务完消息后，任务会在队列上发起 pend，这会重新启动扫描过程。

### 图 11.5 读取模拟输入。

![](img/48effe1f78ef38c2e815fdb3029fd137_300_0.png)

## 11.10 将队列用作计数信号量

消息队列可以通过初始化并加载与可用资源数量相同数量的非 NULL 指针 [(void *)1 效果良好] 来用作计数信号量。请求信号量的任务调用 OSQPend()，并通过调用 OSQPost() 释放信号量。清单 11.10 展示了此过程的工作原理。如果您的应用程序只需要计数信号量和消息队列（此时不需要信号量服务），您可以使用此技术来节省代码空间。在这种情况下，将 OS_SEM_EN 设置为 0，仅使用队列而不同时使用队列和信号量。请注意，此技术为信号量守护的每个资源消耗一个指针大小的变量，并需要一个队列控制块。换句话说，您正在牺牲数据空间（即 RAM）以节省代码空间。此外，消息队列服务比信号量服务慢。如果您的计数信号量（在此情况下为队列）守护大量资源，此技术效率非常低（因为您需要一个大型指针数组）。

### 清单 11.10 将队列用作计数信号量。

```
OS_EVENT *QSem;
void *QMsgTbl[N_RESOURCES];

void main (void)
{
    OSInit();
    .
    .
    QSem = OSQCreate(&QMsgTbl[0], N_RESOURCES);
    for (i = 0; i < N_RESOURCES; i++) {
        OSQPost(QSem, (void *)1);
    }
    .
    .
    OSTaskCreate(Task1, ..., ..., ...);
    .
    .
    OSStart();
}

void Task1 (void *pdata)
{
    INT8U err;

    for (;;) {
        OSQPend(&QSem, 0, &err);    /* Obtain access to resource(s) */
        .
            .    /* Task has semaphore, access resource(s) */
            .
        OSQPost(QSem, (void *)1);   /* Release access to resource(s) */
    }
}
```

# 内存管理

您的应用程序可以使用任何 ANSI C 编译器的 malloc() 和 free() 函数分别分配和释放动态内存。但是，在嵌入式实时系统中使用 malloc() 和 free() 是危险的，因为最终，由于碎片化，您可能无法获得单个连续内存区域。碎片化是大量独立空闲区域的发展（即，总空闲内存被碎片化为小的、非连续的片段）。malloc() 和 free() 的执行时间也通常是不确定的，因为用于查找连续空闲内存块的算法。

µC/OS-II 提供了 malloc() 和 free() 的替代方案，允许您的应用程序从由连续内存区域组成的分区中获取固定大小的内存块，如图 12.1 所示。所有内存块大小相同，分区包含整数个块。这些内存块的分配和释放在常数时间内完成，并且是确定性的。

如图 12.2 所示，可以存在多个内存分区，因此您的应用程序可以获取不同大小的内存块。但是，特定内存块必须返回到其来源的分区。这种内存管理不受碎片化影响。

要启用 µC/OS-II 内存管理服务，您必须在 OS_CFG.H 中设置配置常量。具体来说，表 12.1 显示了基于 OS_CFG.H 中配置常量的值编译哪些服务。您应该注意，当 OS_MEM_EN 设置为 0 时，未启用任何内存管理服务。要启用表 12.1 中列出的特定功能（即服务），只需将配置常量设置为 1。您会注意到，OSMemCreate()、OSMemGet() 和 OSMemPut() 不能像其他服务那样单独禁用。这是因为在启用 µC/OS-II 内存管理时，它们始终是必需的。





| µC/OS-II 内存服务 | 当在 OS_CFG.H 中设置为 1 时启用 |
| :--- | :--- |
| OSMemCreate() | |
| OSMemGet() | |
| OSMemPut() | |
| OSMemQuery() | OS_MEM_QUERY_EN |

## 12.00 内存控制块

µC/OS-II 通过使用一种称为内存控制块的数据结构来跟踪内存分区（清单 12.1）。每个内存分区都需要自己的内存控制块。

### 清单 12.1 内存控制块数据结构。

```
typedef struct {
    void    *OSMemAddr;
    void    *OSMemFreeList;
    INT32U  OSMemBlkSize;
    INT32U  OSMemNBlks;
    INT32U  OSMemNFree;
} OS_MEM;
```

- OSMemAddr 是指向从中分配内存块的内存分区开头（基址）的指针。创建分区时会初始化此字段 [参见第 12.01 节，“创建分区，OSMemCreate()”]，之后不再使用。
- OSMemFreeList 是 µC/OS-II 使用的指针，用于指向下一个空闲内存控制块或下一个空闲内存块。其用途取决于内存分区是否已创建（参见第 12.01 节，“创建分区，OSMemCreate()”）。
- OSMemBlkSize 决定分区中每个内存块的大小，是创建内存分区时指定的参数（参见第 12.01 节，“创建分区，OSMemCreate()”）。
- OSMemNBlks 确定分区中可用的内存块总数。创建分区时指定此参数（参见第 12.01 节，“创建分区，OSMemCreate()”）。
- OSMemNFree 用于确定分区中有多少个内存块可用。

### 图 12.1 内存分区。

![](img/48effe1f78ef38c2e815fdb3029fd137_304_0.png)

### 图 12.2 多个内存分区。

![](img/48effe1f78ef38c2e815fdb3029fd137_304_1.png)

如果在 OS_CFG.H 中将 OS_MEM_EN 配置为 1，µC/OS-II 将初始化内存管理器。初始化由 OSMemInit() 执行 [由 OSInit() 调用]，包括创建内存控制块链表，如图 12.3 所示。您使用配置常量 OS_MAX_MEM_PART 指定内存分区的最大数量（参见 OS_CFG.H），该值至少必须设置为 2。如您所见，控制块的 OSMemFreeList 字段用于链接空闲控制块。

### 图 12.3 空闲内存控制块列表。

![](img/48effe1f78ef38c2e815fdb3029fd137_305_0.png)

## 12.01 创建分区，OSMemCreate()

您的应用程序在使用每个分区之前必须先创建它，这通过调用 OSMemCreate() 完成。清单 12.2 展示了如何创建一个包含 100 个 32 字节块的内存分区。

### 清单 12.2 创建内存分区。

```
OS_MEM *CommTxBuf;
INT8U CommTxPart[100][32];

void main (void)
{
    INT8U err;

    OSInit();
    .
    .
    CommTxBuf = OSMemCreate(CommTxPart, 100, 32, &err);
    .
    .
    OSStart();
}
```

创建内存分区的代码如清单 12.3 所示。OSMemCreate() 需要四个参数：内存分区的起始地址、要从此分区分配的块数、每个块的大小（字节）以及指向包含错误代码的变量的指针。如果 OSMemCreate() 失败，则返回 NULL 指针。成功时，OSMemCreate() 返回指向分配的内存控制块的指针。此指针必须用于后续对内存管理服务的调用 [参见第 12.02–12.04 节中的 OSMemGet()、OSMemPut() 和 OSMemQuery()]。

### 清单 12.3 OSMemCreate()。

```
OS_MEM *OSMemCreate (void *addr, INT32U nblks, INT32U blksize, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif

    OS_MEM    *pmem;
    INT8U     *pblk;
    void      **plink;
    INT32U    i;

#if OS_ARG_CHK_EN > 0
    if (addr == (void *)0) {
        *err = OS_MEM_INVALID_ADDR;
        return ((OS_MEM *)0);
    }

    if (nblks < 2) {
        *err = OS_MEM_INVALID_BLKS;
        return ((OS_MEM *)0);
    }

    if (blksize < sizeof(void *)) {
        *err = OS_MEM_INVALID_SIZE;
        return ((OS_MEM *)0);
    }
#endif

    OS_ENTER_CRITICAL();
    pmem = OSMemFreeList;
    if (OSMemFreeList != (OS_MEM *)0) {
        OSMemFreeList = (OS_MEM *)OSMemFreeList->OSMemFreeList;
    }

    OS_EXIT_CRITICAL();
    if (pmem == (OS_MEM *)0) {
        *err = OS_MEM_INVALID_PART;
        return ((OS_MEM *)0);
    }

    plink = (void **)addr;
    pblk = (INT8U *)addr + blksize;
```

### 清单 12.3 OSMemCreate()（续）。

```
for (i = 0; i < (nblks - 1); i++) {
    *plink = (void *)pblk;
    plink = (void **)pblk;
    pblk = pblk + blksize;
}

*plink = (void *)0;
pmem->OSMemAddr = addr; (7)
pmem->OSMemFreeList = addr;
pmem->OSMemNFree = nblks;
pmem->OSMemNBlks = nblks;
pmem->OSMemBlkSize = blksize;
*err = OS_NO_ERR;
return (pmem); (8)
}
```

- L12.3(1) 必须传递指向将用作分区的已分配内存的有效指针。
- L12.3(2) 每个内存分区必须至少包含两个内存块。
- L12.3(3) 每个内存块必须能够容纳指针的大小，因为使用指针将所有内存块链接在一起。
- L12.3(4) 接下来，OSMemCreate() 从空闲内存控制块列表中获取一个内存控制块。内存控制块包含有关内存分区的运行时信息。
- L12.3(5) 除非有可用的内存控制块，否则 OSMemCreate() 无法创建内存分区。
- L12.3(6) 如果有可用的内存控制块且满足所有先前条件，则分区内的内存块将以单链表的形式链接在一起。使用单链表是因为列表中的元素插入和删除始终从列表顶部进行。
- L12.3(7) 当所有块都链接后，内存控制块将填充有关分区的信息。
- L12.3(8) OSMemCreate() 返回指向内存控制块的指针，以便可在后续调用中用于访问此分区的内存块。

图 12.4 显示了 OSMemCreate() 成功完成时数据结构的外观。请注意，内存块显示为一个接一个地链接。在运行时，当您分配和释放内存块时，块很可能不会按相同顺序排列。

### 图 12.4 由 OSMemCreate() 创建的内存分区。

![](img/48effe1f78ef38c2e815fdb3029fd137_308_0.png)

## 12.02 获取内存块，OSMemGet()

您的应用程序可以通过调用 OSMemGet() 从已创建的内存分区之一获取内存块。您必须在调用 OSMemGet() 时使用 OSMemCreate() 返回的指针，以指定内存块将来自哪个分区。显然，您的应用程序需要知道获取的内存块有多大，以免超过其存储容量。换句话说，您不能使用超过内存块可用容量的内存。例如，如果分区包含 32 字节的块，则您的应用程序最多可以使用 32 字节。使用完块后，必须将其返回到相应的内存分区 [参见第 12.03 节，“返回内存块，OSMemPut()”]。清单 12.4 显示了 OSMemGet() 的代码。

### 清单 12.4 OSMemGet()。

```
void *OSMemGet (OS_MEM *pmem, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    void      *pblk;
```

### 清单 12.4 OSMemGet()。（续）

```
#if OS_ARG_CHK_EN > 0
    if (pmem == (OS_MEM *)0) {
        *err = OS_MEM_INVALID_PMEM;
        return ((OS_MEM *)0);
    }
#endif
    OS_ENTER_CRITICAL();
    if (pmem->OSMemNFree > 0) {
        pblk       = pmem->OSMemFreeList;
        pmem->OSMemFreeList = *(void **)pblk;
        pmem->OSMemNFree--;
        OS_EXIT_CRITICAL();
        *err = OS_NO_ERR;
        return (pblk);
    }
    OS_EXIT_CRITICAL();
    *err = OS_MEM_NO_FREE_BLKS;
    return ((void *)0);
}
```

- L12.4(1) 传递给 OSMemGet() 的指针指定您要从中获取内存块的分区。
- L12.4(2) 如果启用了参数检查（即 OS_CFG.H 中 OS_ARG_CHK_EN 设置为 1），则 OSMemGet() 会确保您没有传递 NULL 指针而不是指向分区的指针。不幸的是，OSMemGet() 不知道非 NULL 是否实际指向有效分区（pmem 可能指向任何内容）。
- L12.4(3) OSMemGet() 检查是否有可用的空闲块。
- L12.4(4) 如果有可用块，则将其从空闲列表中移除。
- L12.4(5)
- L12.4(6) 然后更新空闲列表，使其指向下一个空闲内存块，并递减块数，指示该块已被分配。
- L12.4(7) 分配的块的指针最终返回给您的应用程序。

请注意，您可以从 ISR 中调用此函数，因为如果没有可用内存块，则无需等待，ISR 只需接收一个 NULL 指针。

## 12.03 返回内存块，OSMemPut()

当您的应用程序使用完内存块后，必须将其返回到相应的分区。此操作通过调用 OSMemPut() 完成。您应该注意，OSMemPut() 无法知道返回到分区的内存块是否属于该分区。换句话说，如果



你从包含 32 字节块的分区中分配一个内存块，然后不应将此块返回到包含 120 字节块的内存分区。下次应用程序从 120 字节分区请求块时，它只会得到 32 个有效字节；剩余的 88 字节可能属于其他任务。此问题肯定会导致系统崩溃。

### 清单 12.5 OSMemPut()

```c
INT8U OSMemPut (OS_MEM *pmen, void *pblk)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif

#if OS_ARG_CHK_EN > 0
    if (pmen == (OS_MEM *)0) {
        return (OS_MEM_INVALID_PMEM);
    }
    if (pblk == (void *)0) {
        return (OS_MEM_INVALID_PBLK);
    }
#endif
    OS_ENTER_CRITICAL();
    if (pmen->OSMemNFree >= pmen->OSMemNBlks) {
        OS_EXIT_CRITICAL();
        return (OS_MEM_FULL);
    }
    *(void **)pblk = pmen->OSMemFreeList;
    pmen->OSMemFreeList = pblk;
    pmen->OSMemNFree++;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

- L12.5(1) 将内存块所属的内存控制块（pmen）的地址以及内存块（pblk）传递给 OSMemPut()。
- L12.5(2) 随后，OSMemPut() 检查传递给函数的指针是否非 NULL。不幸的是，OSMemPut() 不知道返回的块是否实际属于该分区。假设你的应用程序将块返回到其正确位置。
- L12.5(3) 接下来，我们检查内存分区是否已满。这种情况肯定表明在分配/释放过程中出了问题。事实上，你正在将一个块返回到一个认为其所有块都已返回的分区。
- L12.5(4) 如果内存分区可以接受另一个内存块，则将其插入空闲块链表。
- L12.5(5) 最后，内存分区中的内存块数量加 1。

## 12.04 获取内存分区状态，OSMemQuery()

OSMemQuery() 用于获取有关内存分区的信息。例如，你的应用程序可以确定有多少个内存块空闲，有多少个内存块已用（即已分配），以及每个内存块的大小（以字节为单位）。这些信息放置在名为 OS_MEM_DATA 的数据结构中，如清单 12.6 所示。OSMemQuery() 的代码如清单 12.7 所示。

### 清单 12.6 用于从分区获取状态的数据结构。

```c
typedef struct {
 void *OSAddr; /* Points to beginning address of memory partition */
 void *OSFreeList; /* Points to beginning of free list of memory blocks */
 INT32U OSBlkSize; /* Size (in bytes) of each memory block */
 INT32U OSNBlks; /* Total number of blocks in the partition */
 INT32U OSNFree; /* Number of memory blocks free */
 INT32U OSNUsed; /* Number of memory blocks used */
} OS_MEM_DATA;
```

### 清单 12.7 OSMemQuery()。

```c
INT8U OSMemQuery (OS_MEM *pmem, OS_MEM_DATA *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif

#if OS_ARG_CHK_EN > 0
    if (pmem == (OS_MEM *)0) {
        return (OS_MEM_INVALID_PMEM);
    }

    if (pdata == (OS_MEM_DATA *)0) {
        return (OS_MEM_INVALID_PDATA);
    }
#endif

    OS_ENTER_CRITICAL();
    pdata->OSAddr = pmem->OSMemAddr;
    pdata->OSFreeList = pmem->OSMemFreeList;
    pdata->OSBlkSize = pmem->OSMemBlkSize;
    pdata->OSNBlks = pmem->OSMemNBlks;
    pdata->OSNFree = pmem->OSMemNFree;
    OS_EXIT_CRITICAL();
    pdata->OSNUsed = pdata->OSNBlks - pdata->OSNFree;
    return (OS_NO_ERR);
}
```

- L12.7(1) 与往常一样，我们首先检查传递给函数的参数。
- L12.7(2) 在禁用中断的情况下，将 OS_MEM 中的所有字段复制到 OS_MEM_DATA 数据结构。此过程可确保在所有字段复制完毕之前，这些字段不会被修改。
- L12.7(3) 还应注意，已用块数的计算是在临界区之外执行的，因为它是使用数据的本地副本完成的。

## 12.05 使用内存分区

图 12.5 展示了如何使用 µC/OS-II 的动态内存分配功能及其消息传递能力（参见第 11 章，“消息队列管理”）。另请参阅清单 12.9 以获取所示两个任务的伪代码。图 12.5 中括号内的数字对应清单 12.9 中的相应操作。

### 图 12.5 使用动态内存分配。

![](img/48effe1f78ef38c2e815fdb3029fd137_312_0.png)

第一个任务读取并检查模拟输入（压力、温度和电压）的值，如果任何模拟输入超过阈值，则向第二个任务发送一条消息。发送的消息包含时间戳、有关哪个通道出错的信息、错误代码、错误严重程度的指示，以及你能想到的任何其他信息。

本示例中的错误处理是集中式的。这意味着其他任务，甚至 ISR，都可以将错误消息发布到错误处理任务。错误处理任务可以负责在监视器（显示器）上显示错误消息、将错误记录到磁盘，或调度其他任务以根据错误采取纠正措施。

### 清单 12.8 扫描模拟输入并报告错误。

```c
AnalogInputTask()
{
    for (;;) {
        for (all analog inputs to read) {
            Read analog input;                                  (1)
            if (analog input exceeds threshold) {
                Get memory block;                               (2)
                Get current system time (in clock ticks);       (3)
                Store the following items in the memory block.  (4)
                    System time (i.e. a time stamp);
                    The channel that exceeded the threshold;
                    An error code;
                    The severity of the error;
                    Etc.
                Post the error message to error queue;          (5)
                    (A pointer to the memory block containing the data)
            }
        }
        Delay task until it's time to sample analog inputs again;
    }
}

ErrorHandlerTask()
{
    for (;;) {
        Wait for message from error queue;                      (6)
        (Gets a pointer to a memory block containing information
        about the error reported)
        Read the message and take action based on error reported; (7)
        Return the memory block to the memory partition; (8)
    }
}
```

## 12.06 等待分区中的内存块

有时，让任务等待内存块很有用，以防分区用完块。µC/OS-II 不支持对分区挂起，但你可以通过添加计数信号量（参见第 7 章，“信号量管理”）来保护内存分区，从而支持此要求。要获取内存块，只需获取一个信号量，然后调用 OSMemGet()。要释放块，只需将块返回到其分区，并向信号量发送信号。整个过程如清单 12.9 所示。

### 清单 12.9 等待分区中的内存块。

```c
OS_EVENT *SemaphorePtr; (1)
OS_MEM *PartitionPtr;
*INT8U Partition[100][32];
OS_STK TaskStk[1000];

void main (void)
{
    INT8U err;

    OSInit(); (2)
    .
    .
    SemaphorePtr = OSSemCreate(100); (3)
    PartitionPtr = OSMemCreate(Partition, 100, 32, &err); (4)
    .
    OSTaskCreate(Task, (void *)0, &TaskStk[999], &err); (5)
    .
    OSStart(); (6)
}

void Task (void *pdata)
{
    INT8U err;
    INT8U *pblock;

    for (;;) {
        OSSemPend(SemaphorePtr, 0, &err);                 (7)
        pblock = OSMemGet(PartitionPtr, &err);            (8)
        .
        .   /* Use the memory block */
        .
        OSMemPut(PartitionPtr, pblock);                   (9)
        OSSemPost(SemaphorePtr);                          (10)
    }
}
```

- L12.9(1) 首先，声明你的系统对象。请注意，我为清晰起见使用了硬编码常量。在实际应用中，你肯定会创建 #define 常量。
- L12.9(2)
- L12.9(3) 通过调用 OSInit() 初始化 μC/OS-II，然后创建一个信号量，其初始计数对应分区中的块数。
- L12.9(4) 接下来，创建分区以及将访问该分区的一个任务。
- L12.9(5) 到现在，你应该能够弄清楚添加其他任务需要做什么。显然，如果只有一个任务在使用内存块，使用信号量没什么意义——不需要确保互斥！事实上，除非你打算与其他任务共享内存块，否则使用分区也没什么意义。
- L12.9(6) 然后通过调用 OSStart() 启动多任务。
- L12.9(7)
- L12.9(8) 任务执行时，只有在信号量可用时才会获取内存块。信号量可用后，即获取内存块。无需检查 OSSemPend() 的错误代码，因为 μC/OS-II 返回到此任务的唯一方式是释放了内存块（指定了超时为 0）。同样，你也不需要 OSMemGet() 的错误代码，原因相同——分区中必须至少有一个块，任务才能恢复。
- L12.9(9)
- L12.9(10) 任务使用完内存块后，只需将内存块返回到分区，并向信号量发送信号。





# 移植 µC/OS-II

本章大致介绍了将 µC/OS-II 适配到不同处理器所需完成的工作。将实时内核适配到微处理器或微控制器称为移植。µC/OS-II 的大部分代码使用 C 语言编写以保证可移植性；不过，仍需使用 C 语言和汇编语言编写一些特定于处理器的代码。具体来说，µC/OS-II 操作处理器寄存器，这只能通过汇编语言完成。由于 µC/OS-II 设计之初即考虑可移植性，因此将其移植到不同处理器相对容易。如果你已经拥有打算使用的处理器的移植版本，则无需阅读本章，除非你想了解 µC/OS-II 特定于处理器的代码是如何工作的。

如果处理器满足以下一般要求，则可以运行 µC/OS-II：

- 1. 处理器拥有能够生成可重入代码的 C 编译器。
- 2. 处理器支持中断，并能提供在固定间隔发生的中断（通常在 10 到 100Hz 之间）。
- 3. 可以从 C 语言禁用和启用中断。
- 4. 处理器支持硬件堆栈，能够容纳相当数量的数据（可能多达数千字节）。
- 5. 处理器具有加载和存储堆栈指针及其他 CPU 寄存器的指令，无论是在堆栈上还是在内存中。

例如 Motorola 6805 系列等处理器不满足要求 4 和 5，因此 µC/OS-II 无法在该类处理器上运行。

图 13.1 展示了 µC/OS-II 的架构及其与硬件的关系。在应用程序中使用 µC/OS-II 时，你负责提供应用程序软件和 µC/OS-II 配置部分。本书及随附光盘包含处理器无关代码部分的所有源代码，以及 Intel 80x86（实模式，大模型）的处理器特定代码部分的源代码。如果你打算在其他处理器上使用 µC/OS-II，则需要获取打算使用的处理器的移植版本，或者如果所需处理器尚未移植，则需要自行编写一个。请访问官方 µC/OS-II 网站 www.uCOS-II.com 查看可用移植版本列表。事实上，你可能希望查看其他移植版本并从他人的经验中学习。

### 图 13.1 µC/OS-II 硬件/软件架构。

应用程序软件
（你的代码！）

µC/OS-II
（处理器无关代码）
OS_CORE.C
OS_FLAG.C
OS_MBOX.C
OS_MEM.C
OS_MUTEX.C
OS_Q.C
OS_SEM.C
OS_TASK.C
OS_TIME.C
uCOS_II.C
uCOS_II.H

µC/OS-II 配置
（特定于应用程序）
OS_CFG.H
INCLUDES.H

µC/OS-II 移植
（特定于处理器的代码）
OS_CPU.H
OS_CPU_A.ASM
OS_CPU_C.C

软件
硬件
CPU
定时器

在了解目标处理器和所使用的 C 编译器的细微差别后，移植 µC/OS-II 实际上非常简单。根据处理器不同，移植可能涉及编写或修改 50 到 300 行代码，完成时间可能从几小时到大约一周不等。不过，最简单的做法是修改与你打算使用的处理器相似的处理器的现有移植版本。表 13.1 汇总了你必须编写或修改的代码。我决定添加一列来指示涉及的相对复杂程度：1 表示简单，2 表示平均，3 表示更复杂。

### 表 13.1 移植摘要。

| 名称 | 类型 | 文件 | C 或汇编？ | 复杂度 |
| :--- | :--- | :--- | :--- | :--- |
| BOOLEAN | 数据类型 | OS_CPU.H | C | 1 |
| INT8U | 数据类型 | OS_CPU.H | C | 1 |
| INT8S | 数据类型 | OS_CPU.H | C | 1 |
| INT16U | 数据类型 | OS_CPU.H | C | 1 |
| INT16S | 数据类型 | OS_CPU.H | C | 1 |
| INT32U | 数据类型 | OS_CPU.H | C | 1 |
| INT32S | 数据类型 | OS_CPU.H | C | 1 |
| FP32 | 数据类型 | OS_CPU.H | C | 1 |
| FP64 | 数据类型 | OS_CPU.H | C | 1 |
| OS_STK | 数据类型 | OS_CPU.H | C | 2 |
| OS_CPU_SR | 数据类型 | OS_CPU.H | C | 2 |
| OS_CRITICAL_METHOD | 宏定义 | OS_CPU.H | C | 3 |
| OS_STK_GROWTH | 宏定义 | OS_CPU.H | C | 1 |
| OS_ENTER_CRITICAL() | 宏 | OS_CPU.H | C | 3 |
| *OS_EXIT_CRITICAL() | 宏 | OS_CPU.H | C | 3 |
| OSStartHighRdy() | 函数 | OS_CPU_A.ASM | 汇编 | 2 |
| OSCtxSw() | 函数 | OS_CPU_A.ASM | 汇编 | 3 |
| OSIntCtxSw() | 函数 | OS_CPU_A.ASM | 汇编 | 3 |
| OSTickISR() | 函数 | OS_CPU_A.ASM | 汇编 | 3 |
| OSTaskStkInit() | 函数 | OS_CPU_C.C | C | 3 |
| OSInitHookBegin() | 函数 | OS_CPU_C.C | C | 1 |
| OSInitHookEnd() | 函数 | OS_CPU_C.C | C | 1 |
| OSTaskCreateHook() | 函数 | OS_CPU_C.C | C | 1 |
| OSTaskDelHook() | 函数 | OS_CPU_C.C | C | 1 |
| OSTaskSwHook() | 函数 | OS_CPU_C.C | C | 1 |
| OSTaskStatHook() | 函数 | OS_CPU_C.C | C | 1 |
| OSTCBInitHook() | 函数 | OS_CPU_C.C | C | 1 |
| OSTimeTickHook() | 函数 | OS_CPU_C.C | C | 1 |
| OSTaskIdleHook() | 函数 | OS_CPU_C.C | C | 1 |

## 13.00 开发工具

如前所述，由于 µC/OS-II 大部分使用 ANSI C 编写，你需要为打算使用的处理器准备一个 ANSI C 编译器。此外，由于 µC/OS-II 是一个抢占式内核，你应仅使用能够生成可重入代码的 C 编译器。

你的工具还应包括一个汇编器，因为移植的某些部分需要保存和恢复 CPU 寄存器，这些寄存器通常无法从 C 语言访问。不过，某些 C 编译器确实提供扩展，允许你直接从 C 语言操作 CPU 寄存器，或允许你编写内联汇编语言语句。

大多数为嵌入式系统设计的 C 编译器还包括链接器和定位器。链接器用于合并来自不同模块的目标文件（已编译和已汇编的文件），而定位器允许你将代码和数据放置在目标处理器内存映射的任何位置。

你的 C 编译器还必须提供从 C 语言禁用和启用中断的机制。某些编译器允许你将内联汇编语言语句插入 C 源代码中，这使得插入适当的处理器指令以启用和禁用中断变得容易。其他编译器实际上包含语言扩展，以直接从 C 语言启用和禁用中断。

## 13.01 目录和文件

随附光盘上提供的安装程序会在你的硬盘上安装 µC/OS-II 以及 Intel 80x86（实模式，大模型）的移植版本。我设计了一套一致的目录结构，使你能够轻松找到所需目标处理器的文件。如果你为其他处理器添加移植版本，应考虑遵循相同的约定。

所有移植版本都应放置在硬盘的 \SOFTWARE\uCOS-II 下。你应注意，我未指定这些文件应位于哪个磁盘驱动器；此决定留给你。每个微处理器或微控制器移植版本的源代码必须位于两个或三个文件中：OS_CPU.H、OS_CPU_C.C，以及可选的 OS_CPU_A.ASM。汇编语言文件是可选的，因为某些编译器允许使用内联汇编语言，因此你可以将所需的汇编语言代码直接放置在 OS_CPU_C.C 中。移植版本所在的目录决定了你使用的处理器。不同移植版本存储的目录示例见表 13.2。请注意，每个目录都包含相同的文件名，尽管它们的目标完全不同。此外，目录结构考虑了不同的 C 编译器。例如，Paradigm C（参见 www.DevTools.com）编译器的 µC/OS-II 移植文件应放置在 Paradigm 子目录中。同样，Borland C（参见 www.Borland.com）编译器 v4.5 的移植文件应放置在 BC45 子目录中。其他处理器（例如使用 COSMIC 编译器（参见 www.Cosmic-US.com）的 Motorola 68HC11 处理器）的移植文件应按表 13.2 所示放置。

### 表 13.2 移植目录示例。

| Intel/AMD 80186 | \\SOFTWARE\\uCOS-II\\Ix86L\\PARADIGM |
|---|---|
| | \\OS_CPU.H |
| | \\OS_CPU_A.ASM |
| | \\OS_CPU_C.C |
| | \\SOFTWARE\\uCOS-II\\Ix86L\\BC45 |
| | \\OS_CPU.H |
| | \\OS_CPU_A.ASM |
| | \\OS_CPU_C.C |





**表 13.2 端口目录示例。（续）**

| Motorola 68HC11 | \SOFTWARE\uCOS-II\68HC11\COSMIC |
|---|---|
| | \OS_CPU.H |
| | \OS_CPU_A.ASM |
| | \OS_CPU_C.C |

## 13.02 INCLUDES.H

如第 1 章所述，INCLUDES.H 是位于所有 .c 文件顶部的主包含文件。

```
#include "includes.h"
```

INCLUDES.H 允许你在项目中编写每个 .c 文件，而无需关心实际需要哪个头文件。使用主包含文件的唯一缺点是，INCLUDES.H 可能包含与正在编译的实际 .c 文件无关的头文件。因此，每个文件都需要额外的编译时间。这种不便之处通过代码可移植性得到抵消。我假设你在每个使用 µC/OS-II 的项目中都有一个 INCLUDES.H。你可以编辑我提供的 INCLUDES.H 文件并添加自己的头文件，但你的头文件应添加到列表末尾。INCLUDES.H 实际上不被视为移植的一部分，但我决定在此提及它，因为每个 µC/OS-II 文件都假设它存在。

## 13.03 OS_CPU.H

OS_CPU.H 包含特定于处理器和实现的 #define 常量、宏和 typedef。OS_CPU.H 的一般布局如清单 13.1 所示。

### 清单 13.1 OS_CPU.H.

```
/*
*********************************************************************************
* DATA TYPES
* (Compiler Specific)
*********************************************************************************
*/

typedef unsigned char BOOLEAN;
typedef unsigned char INT8U; /* Unsigned 8 bit quantity */
typedef signed char INT8S; /* Signed 8 bit quantity */
typedef unsigned int INT16U; /* Unsigned 16 bit quantity */
typedef signed int INT16S; /* Signed 16 bit quantity */
typedef unsigned long INT32U; /* Unsigned 32 bit quantity */
typedef signed long INT32S; /* Signed 32 bit quantity */

typedef float        FP32;      /* Single precision floating point */          (2)
typedef double       FP64;      /* Double precision floating point */         ..

typedef unsigned int OS_STK;    /* Each stack entry is 16-bit wide   */      (3)
typedef unsigned short OS_CPU_SR; /* Define size of CPU status register */   (4)

/*
*********************************************************************************************************
*                                               Processor Specifics
*********************************************************************************************************
*/

#define  OS_CRITICAL_METHOD   ??                         (5)

#if      OS_CRITICAL_METHOD == 1
#define  OS_ENTER_CRITICAL()  ????                       (6)
#define  OS_EXIT_CRITICAL()   ????
#endif

#if      OS_CRITICAL_METHOD == 2
#define  OS_ENTER_CRITICAL()  ????                       (7)
#define  OS_EXIT_CRITICAL()   ????
#endif

#if      OS_CRITICAL_METHOD == 3
#define  OS_ENTER_CRITICAL()  ????                       (8)
#define  OS_EXIT_CRITICAL()   ????
#endif

#define  OS_STK_GROWTH        1      /* Stack growth (0=Up, 1=Down) */      (9)
#define  OS_TASK_SW()         ????                       (10)
```

### 13.03.01 编译器特定的数据类型

由于不同微处理器的字长不同，µC/OS-II 的移植包含一系列确保可移植性的类型定义。具体来说，µC/OS-II 代码从不使用 C 的 short、int 和 long 数据类型，因为它们本质上不可移植。

要完成数据类型部分，你需要查阅编译器文档，找到与 µC/OS-II 所期望的类型对应的标准 C 数据类型。

L13.1(1) 我定义了既可移植又直观的整数数据类型。例如，INT16U 数据类型始终表示一个 16 位无符号整数。µC/OS-II 和你的应用程序代码现在可以假设，使用此类型声明的变量的取值范围为 0 到 65,535。将 µC/OS-II 移植到 32 位处理器意味着 INT16U 实际上被声明为 unsigned short 而不是 unsigned int。然而，就 µC/OS-II 而言，它仍然处理 INT16U。你所要做的就是从编译器文档中确定哪些标准 C 数据类型的组合映射到 µC/OS-II 期望的数据类型。

- L13.1(2) 此外，为方便起见，我还包含了浮点数据类型，尽管 µC/OS-II 不使用浮点数。

- L13.1(3) 你必须告诉 µC/OS-II 任务堆栈的数据类型，方法是为 OS_STK 声明适当的 C 数据类型。如果你处理器上的堆栈元素为 32 位，你可以将 OS_STK 声明为

```
typedef INT32U OS_STK;
```

此示例假设 INT32U 的声明在 OS_STK 之前。当你创建任务并为该任务声明堆栈时，则必须始终使用 OS_STK 作为其数据类型。

- L13.1(4) 如果你使用 OS_CRITICAL_METHOD #3（参见下一节），你需要为处理器状态字（PSW）声明数据类型。PSW 也称为处理器标志或状态寄存器。如果你处理器的 PSW 宽度为 16 位，只需将其声明为

```
typedef INT16U OS_CPU_SR;
```

### 13.03.02 OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL()

本节与第 3.00 节“关键段、OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL()”类似，但删除了某些项目并添加了其他项目。我决定在此重复此文本，以避免你在各节之间来回翻阅。µC/OS-II 像所有实时内核一样，需要禁用中断才能访问代码的关键段，并在完成后重新启用中断。这种能力允许 µC/OS-II 保护关键代码，防止其被多个任务或 ISR 同时进入。

处理器通常提供禁用/启用中断的指令，你的 C 编译器必须具有直接从 C 执行这些操作的机制。某些编译器允许你将内联汇编语言语句插入 C 源代码中，这使得插入处理器指令以启用和禁用中断变得非常容易。其他编译器包含语言扩展，以直接从 C 启用和禁用中断。

为隐藏编译器制造商选择的实现方法，µC/OS-II 定义了两个宏来禁用和启用中断，分别是 OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL() [参见 L13.1(5) 至 L13.1(8)]。

OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL() 始终一起使用，用于包装关键代码段，如清单 13.2 所示。

### 清单 13.2 使用关键段。

```
{
    .
    .
    .
    OS_ENTER_CRITICAL();
    /* µC/OS-II critical code section */
    OS_EXIT_CRITICAL();
    .
    .
    .
}
```

你的应用程序也可以使用 `OS_ENTER_CRITICAL()` 和 `OS_EXIT_CRITICAL()` 来保护你自己的关键代码段。但是，请小心，因为如果你在调用服务（例如 `OSTimeDly()`，参见第 5 章）之前禁用中断，你的应用程序将崩溃（即挂起）。之所以出现此问题，是因为任务会挂起直到时间到期，但由于中断被禁用，你将永远无法服务时钟中断！显然，所有 `PEND` 调用也都受此问题影响，因此请小心。作为一般规则，你应始终在中断启用的情况下调用 µC/OS-II 服务！

`OS_ENTER_CRITICAL()` 和 `OS_EXIT_CRITICAL()` 可以使用三种不同的方法实现。你只需要三种方法中的一种，尽管我展示的 `OS_CPU.H`（清单 13.1）包含三种不同的方法。你的应用程序实际使用的方法取决于处理器的功能以及所使用的编译器。所使用的方法由 `#define` 常量 `OS_CRITICAL_METHOD` 选择，该常量定义在你为应用程序（即产品）使用的移植的 `OS_CPU.H` 中。`#define` 常量 `OS_CRITICAL_METHOD` 在 `OS_CPU.H` 中是必要的，因为如果 `OS_CRITICAL_METHOD` 设置为 3，µC/OS-II 会分配一个名为 `cpu_sr` 的局部变量。

### OS_CRITICAL_METHOD == 1

实现这两个宏的第一种也是最简单的方法是，为 `OS_ENTER_CRITICAL()` 调用处理器禁用中断指令，为 `OS_EXIT_CRITICAL()` 调用启用中断指令。但是，这种场景有一个小问题。如果你在中断被禁用的情况下调用 µC/OS-II 函数，那么在从 µC/OS-II 服务（即函数）返回时，中断会被启用！如果你在调用 µC/OS-II 之前禁用了中断，你可能希望在从 µC/OS-II 函数返回时中断仍处于禁用状态。在这种情况下，这种实现不够充分。但是，对于某些处理器/编译器，这是你唯一可以使用的方法。清单 13.3 显示了一个示例声明。这里，我假设你使用的编译器为你提供了两个函数，分别用于禁用和启用中断。函数名 `disable_int()` 和 `enable_int()` 仅为说明目的而任意选择。你的编译器可能为它们使用不同的名称。

### 清单 13.3 关键方法 #1。

```
#define  OS_ENTER_CRITICAL()  disable_int()    /* Disable interrupts    */
#define  OS_EXIT_CRITICAL()   enable_int()     /* Enable  interrupts    */
```

### OS_CRITICAL_METHOD == 2

实现 `OS_ENTER_CRITICAL()` 的第二种方法是将中断禁用状态保存到堆栈上，然后禁用中断。`OS_EXIT_CRITICAL()` 通过恢复中断状态来实现



来自栈。使用此方案，如果您调用 µC/OS-II 服务时中断处于启用或禁用状态，则调用过程中状态会被保留。换句话说，如果调用前中断处于启用状态，则调用后中断仍处于启用状态；如果调用前中断处于禁用状态，则调用后中断仍处于禁用状态。在中断禁用状态下调用 µC/OS-II 服务时要小心，因为这会延长应用程序的中断延迟。这些宏的伪代码如清单 13.4 所示。

### 清单 13.4 关键方法 #2.

```
#define OS_ENTER_CRITICAL() \
asm(" PUSH PSW"); \
asm(" DI");
#define OS_EXIT_CRITICAL() \
asm(" POP PSW");
```

此处，我假设您的编译器允许您直接从 C 代码中执行内联汇编语言语句，如清单 13.4 所示（因此使用 asm() 伪函数）。您需要查阅编译器文档以了解此事。

PUSH PSW 指令将“处理器状态字”（PSW，也称为条件码寄存器或处理器标志）压入栈中。DI 指令代表“禁用中断”。最后，假设 POP PSW 指令从栈中恢复中断标志的原始状态。我使用的指令仅用于说明目的，可能不是实际的处理器指令。

某些编译器对内联代码的优化效果不佳，因此此方法可能无法工作，因为编译器可能不够“智能”，无法知道栈指针已被更改（由 PUSH 指令更改）。具体来说，您使用的处理器可能提供“栈指针相对”寻址模式，编译器可以使用该模式通过从栈指针偏移来访问局部变量或函数参数。当然，如果栈指针被 OS_ENTER_CRITICAL() 宏更改，则所有这些栈偏移可能都是错误的，并且很可能导致行为不正确。

### OS_CRITICAL_METHOD == 3

某些编译器提供扩展，允许您获取 PSW 的当前值并将其保存在 C 函数中声明的局部变量中。然后可以使用该变量来恢复 PSW，如清单 13.5 所示。

### 清单 13.5 保存和恢复 PSW.

```
void Some_uCOS_II_Service (arguments)
{
OS_CPU_SR cpu_sr
.
cpu_sr = get_processor_psw();
disable_interrupts();
/* Critical section of code */
.
set_processor_psw(cpu_sr);
.
}
```

- L13.5(1) OS_CPU_SR 是一种 µC/OS-II 数据类型，在处理器特定文件 OS_CPU.H 中声明。当您选择此关键区段方法时，OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL() 始终假设 cpu_sr 变量存在。换句话说，如果您使用此方法来保护自己的关键区段，则需要在函数中声明一个 cpu_sr 变量。但是，您不需要在任何 µC/OS-II 函数中声明此变量，因为这已经完成了。

- L13.5(2) 要进入关键区段，会调用编译器厂商提供的一个函数来获取 PSW（条件码寄存器、处理器标志或您处理器中该寄存器的任何其他名称）的当前状态。出于讨论目的，我将此函数称为 get_processor_psw()，但它可能有不同的名称。

- L13.5(3) 当然，还会调用另一个编译器提供的函数（disable_interrupt()）来禁用中断。

- L13.5(4) 此时，关键代码可以执行。

- L13.5(5) 关键区段完成后，可以通过调用另一个编译器特定的扩展来重新启用中断，出于讨论目的，我将其称为 set_processor_psw()。该函数将 PSW 的先前状态作为参数接收。假设该函数将处理器 PSW 恢复到此值。

由于我不知道编译器函数是什么（没有标准命名约定），因此使用 µC/OS-II 宏来封装功能，如所示

### 清单 13.6 关键方法 #3.

```
#define OS_ENTER_CRITICAL() \
cpu_sr = get_processor_psw(); \
disable_interrupts();
#define OS_EXIT_CRITICAL() \
set_processor_psw(cpu_sr);
```

### 13.03.03 OS_STK_GROWTH

大多数微处理器和微控制器上的栈从高内存向低内存增长。但是，某些处理器的工作方式正好相反。

- L13.1(9) µC/OS-II 已设计为能够通过配置常量 OS_STK_GROWTH 指定栈增长方向来处理这两种情况，如所示。

- 将 OS_STK_GROWTH 设置为 0 以实现从低内存到高内存的栈增长。

- 将 OS_STK_GROWTH 设置为 1 以实现从高内存到低内存的栈增长。

提供此 #define 常量的原因有二。首先，OSInit() 在创建 OS_TaskIdle() 和 OS_TaskStat() 时需要知道栈顶位置。其次，如果您调用 OSTaskStkChk()，µC/OS-II 需要知道栈底位置（高内存或低内存）以确定栈使用情况。

### 13.03.04 OS_TASK_SW()

- L13.1(10) OS_TASK_SW() 是一个宏，当 µC/OS-II 从低优先级任务切换到最高优先级任务时调用该宏。OS_TASK_SW() 始终从任务级代码中调用。另一种机制 OSIntExit() 用于在 ISR 使高优先级任务准备好执行时执行上下文切换。上下文切换简单地包括将处理器寄存器保存到被挂起任务的栈上，并从其栈中恢复高优先级任务的寄存器。

在 µC/OS-II 中，就绪任务的栈帧始终看起来就像刚刚发生过中断，所有处理器寄存器都已保存到其上。换句话说，µC/OS-II 运行就绪任务所要做的就是从任务的栈中恢复所有处理器寄存器并执行从中断返回。因此，您需要实现 OS_TASK_SW() 来模拟中断。大多数处理器提供软件中断或陷阱指令来完成此任务。ISR 或陷阱处理程序（也称为异常处理程序）必须向汇编语言函数 OSCtxSw() 传递控制（参见第 13.04.02 节，“OSTaskCreateHook();”）。

例如，针对 Intel 或 AMD 80x86 处理器的移植使用 INT 指令，如清单 13.7 所示。中断处理程序需要向 OSCtxSw() 传递控制。您必须确定如何使用您的编译器/处理器来完成此操作。

### 清单 13.7 关键方法 #3.

```
#define OS_TASK_SW() asm INT 080H
```

针对 Motorola 68HC11 处理器的移植最可能使用 SWI 指令。同样，SWI 处理程序是 OSCtxSw()。最后，针对 Motorola 680x0/CPU32 处理器的移植可能使用 16 个 TRAP 指令中的一个。当然，所选的陷阱处理程序非 OSCtxSw() 莫属。

某些处理器（例如 Zilog Z80）不提供软件中断机制。在这种情况下，您需要尽可能将栈帧模拟得像中断栈帧一样。OS_TASK_SW() 调用 OSCtxSw()，而不是向其传递控制。Z80 是已移植到 µC/OS 的处理器，因此也可移植到 µC/OS-II。

## 13.04 OS_CPU_C.C

µC/OS-II 移植需要您编写 10 个相当简单的 C 函数：

- OSTaskStkInit()
- OSTaskCreateHook()
- OSTaskDelHook()
- OSTaskSwHook()
- OSTaskIdleHook()
- OSTaskStatHook()
- OSTimeTickHook()
- OSInitHookBegin()
- OSInitHookEnd()
- OSTCBInitHook()

唯一必需的函数是 OSTaskStkInit()。其他九个函数必须声明，但不需要包含任何代码。函数原型以及参考手册将在本章末尾提供。

### 13.04.01 OSTaskStkInit()

该函数由 OSTaskCreate() 和 OSTaskCreateExt() 调用，用于初始化任务的栈帧，使栈看起来就像刚刚发生过中断且所有处理器寄存器都已压入该栈。OSTaskStkInit() 的伪代码如清单 13.8 所示。

### 清单 13.8 OSTaskStkInit() 的伪代码.

```
OS_STK *OSTaskStkInit (void (*task)(void *pd),
    void *pdata,
    OS_STK *ptos,
    INT16U opt);
{
   Simulate call to function with an argument (i.e. pdata);   (1)
   Simulate ISR vector;                                       (2)
   Setup stack frame to contain desired initial values of all registers; (3)
   Return new top-of-stack pointer to caller;                 (4)
}
```

图 13.2 显示了 OSTaskStkInit() 需要放置在正在创建的任务栈上的内容。请注意，我假设栈从高内存向低内存增长。以下讨论同样适用于向相反方向增长的栈。

清单 13.9 显示了 OSTaskCreate()、OSTackCreateExt() 和 OSTaskStkInit() 的函数原型。粗体字体的参数从创建调用传递到 OSTaskStkInit()。当 OSTaskCreate() 调用 OSTaskStkInit() 时，OSTaskCreate() 将 opt 参数设置为 0x0000，因为 OSTaskCreate() 不支持其他选项。

### 清单 13.9 函数原型.

```
INT8U OSTaskCreate (void (*task)(void *pd),
                    void *pdata,
                    OS_STK *ptos,
                    INT8U prio)

INT8U OSTaskCreateExt (void (*task)(void *pd),
                       void *pdata,
                       OS_STK *ptos,
                       INT8U prio,
                       INT16U id,
                       OS_STK *pbos,
                       INT32U stk_size,
                       void *pext,
                       INT16U opt)
```





### 清单 13.9 函数原型。（续）

```
OS_STK *OSTaskStkInit (void (*task)(void *pd),
void *pdata,
OS_STK *ptos,
INT16U opt);
```

### 图 13.2 将 pdata 传递给堆栈的堆栈帧初始化

![](img/48effe1f78ef38c2e815fdb3029fd137_328_0.png)

请记住，在 µC/OS-II 下，任务是一个无限循环，但除此之外看起来就像任何其他 C 函数一样。当任务由 µC/OS-II 启动时，任务接收一个参数，就像它被另一个函数调用一样，如清单 13.10 所示。

### 清单 13.10 任务代码。

```
void MyTask (void *pdata)
{
    /* Do something with argument 'pdata' */
    for (;;) {
        /* Task code */
    }
}
```

如果我从另一个函数调用 MyTask()，C 编译器可能会将参数压入堆栈，随后是调用 MyTask() 的函数的返回地址。OSTaskStkInit() 需要模拟此行为。某些编译器实际上会在一个或多个寄存器中传递 pdata。我将在后面讨论此情况。

- F13.2(1) L13.8(1) 假设 pdata 被压入堆栈，OSTaskStkInit() 模拟该场景并相应地加载堆栈。

- F13.2(2) L13.8(1) 与 C 函数调用不同，调用者的返回地址未知，因为任务从未真正被调用（我们只是试图设置任务的堆栈帧，仿佛代码被调用一样）。OSTaskStkInit() 所知道的只是任务的起始地址（它作为参数传递）。事实证明，你实际上不需要返回地址，因为任务本来就不应该返回到另一个函数。

- F13.2(3) L13.8(2) 此时，OSTaskStkInit() 需要将寄存器放入堆栈。当处理器识别并开始服务中断时，寄存器会被自动压入堆栈。有些处理器会堆栈所有寄存器；有些只堆栈少数几个。一般来说，处理器至少会堆栈从中断返回时要返回的指令的程序计数器值和处理器状态字。显然，您必须精确匹配顺序。

- F13.2(4) L13.8(3) 接下来，OSTaskStkInit() 需要将其余处理器寄存器放入堆栈。堆栈顺序取决于您的处理器是否给您选择权。有些处理器具有一条或多条指令，可一次性压入许多寄存器。您需要模拟此类指令的堆栈顺序。例如，Intel 80x86 具有 PUSHA 指令，可将八个寄存器压入堆栈。在 Motorola 68HC11 处理器上，所有寄存器在中断响应期间会自动压入堆栈，因此您也需要匹配堆栈顺序。

- F13.2(5) L13.8(4) 初始化堆栈后，OSTaskStkInit() 需要返回堆栈指针在堆叠完成后所指向的地址。OSTaskCreate() 或 OSTaskCreateExt() 获取此地址并将其保存在任务控制块中。处理器文档会告诉您堆栈指针应指向堆栈上的下一个空闲位置还是最后存储值的位置。例如，在 Intel 80x86 处理器上，堆栈指针指向最后存储的数据，而在 Motorola 68HC11 处理器上，堆栈指针指向下一个空闲位置。

现在是时候回到这个问题了：如果您的 C 编译器在寄存器中而不是在堆栈上传递 pdata 参数，该怎么办。

- F13.3(1) 与之前的情况类似，OSTaskStkInit() 将任务地址保存到堆栈上，以模拟对您的任务代码的调用。

- F13.3(2) 同样，OSTaskStkInit() 需要将寄存器放入堆栈。当处理器识别并开始服务中断时，寄存器会被自动压入堆栈。有些处理器会堆栈所有寄存器；有些只堆栈少数几个。一般来说，处理器至少会堆栈从中断返回时要返回的指令的程序计数器值和处理器状态字。显然，您必须精确匹配顺序。

- F13.3(3) 接下来，OSTaskStkInit() 需要将其余处理器寄存器放入堆栈。堆栈顺序取决于您的处理器是否给您选择权。有些处理器具有一条或多条指令，可一次性压入许多寄存器。您需要模拟此类指令的堆栈顺序。因为编译器以寄存器方式向函数传递参数（至少其中一些），您需要从编译器文档中找出存储 `pdata` 的寄存器。`pdata` 被放置在堆栈上与您保存相应寄存器的同一区域中。

- F13.3(4) 初始化堆栈后，`OSTaskStkInit()` 需要返回堆栈指针在堆叠完成后所指向的地址。`OSTaskCreate()` 或 `OSTaskCreateExt()` 获取此地址并将其保存在任务控制块（`OS_TCB`）中。同样，处理器文档会告诉您堆栈指针应指向堆栈上的下一个空闲位置还是最后存储值的位置。

### 图 13.3 以寄存器方式传递 pdata 的堆栈帧初始化

![](img/48effe1f78ef38c2e815fdb3029fd137_330_0.png)

### 13.04.02 OSTaskCreateHook()

每当创建任务时，都会由 `OS_TCBInit()` 调用 OSTaskCreateHook()。此函数允许您或您的移植用户扩展 µC/OS-II 的功能。当 µC/OS-II 完成对大部分 `OS_TCB` 的设置，但在 `OS_TCB` 链接到活动任务链之前，以及在任务准备好运行之前，会调用 `OSTaskCreateHook()`。调用此函数时，中断处于启用状态。

调用时，`OSTaskCreateHook()` 接收指向所创建任务的 `OS_TCB` 的指针，因此可以访问所有结构元素。使用 `OSTaskCreate()` 创建任务时，`OSTaskCreateHook()` 的功能有限。但是，使用 `OSTaskCreateExt()` 时，您可以访问 `OS_TCB` 中的 TCB 扩展指针（`OSTCBExtPtr`），可用于访问关于任务的其他数据，例如浮点寄存器的内容、内存管理单元（MMU）寄存器、任务计数器和调试信息。您可能需要检查 `OS_TCBInit()` 以查看具体正在执行的操作。第 15 章展示了如何使用此函数。

### 关于 OS_CPU_HOOKS_EN

本节及后续章节中描述的钩子函数（OS???Hook()）的代码仅在 OS_CFG.H 中将 OS_CPU_HOOKS_EN 设置为 1 时，才从文件 OS_CPU_C.C 生成。OS???Hook() 函数始终需要，#define 常量 OS_CPU_HOOKS_EN 并不意味着代码不会被调用。OS_CPU_HOOKS_EN 的全部含义是：钩子函数位于 OS_CPU_C.C 中（当为 1 时）或位于其他文件中（当为 0 时）。此功能允许您的移植用户在不同文件中重新定义所有钩子函数。显然，您的移植用户需要访问源代码，以便在 OS_CPU_HOOKS_EN 设置为 0 的情况下进行编译，从而防止链接时出现重复定义的符号。如果您不需要使用钩子函数，因为您不打算通过此机制扩展 µC/OS-II 的功能，那么可以将函数体留空。同样，µC/OS-II 始终期望钩子函数存在（即，它们必须始终在某处声明）。

### 13.04.03 OSTaskDelHook()

OSTaskDelHook() 在 OSTaskDel() 从就绪列表或等待列表（如果任务正在等待事件发生）中删除任务后调用。它在将任务从 µC/OS-II 的活动任务内部链表中取消链接之前调用。调用时，OSTaskDelHook() 接收指向正在删除的任务的 OS_TCB 的指针，并可以访问所有结构成员。OSTaskDelHook() 可以查看是否已创建 TCB 扩展（非 NULL 指针），因此负责执行清理操作。OSTaskDelHook() 在禁用中断的情况下调用，这意味着如果您的 OSTaskDelHook() 太长，可能会影响中断延迟。您可能需要研究 OSTaskDel() 并查看在调用 OSTaskDelHook() 之前究竟完成了什么。第 15 章展示了如何使用此函数。

### 13.04.04 OSTaskSwHook()

每当发生任务切换时，都会调用 OSTaskSwHook()。无论任务切换是由 OSCtxSw() 还是 OSIntCtxSw() 执行，都会发生此调用（参见第 13.05 节，“OS_CPU_A.ASM”）。OSTaskSwHook() 可以直接访问 OSTCBCur 和 OSTCBHighRdy，因为它们是全局变量。OSTCBCur 指向正在切换出的任务的 OS_TCB，OSTCBHighRdy 指向新任务的 OS_TCB。请注意，在调用 OSTaskSwHook() 期间，中断始终处于禁用状态，因此您应将额外代码保持在最小限度，因为额外代码会影响中断延迟。OSTaskSwHook() 没有参数，也不需要返回任何内容。第 15 章展示了如何使用此函数。

### 13.04.05 OSTaskStatHook()

OSTaskStatHook() 由 OSTaskStat() 每秒调用一次。您可以使用 OSTaskStatHook() 扩展统计功能。例如，您可以跟踪并显示每个任务的执行时间、每个任务使用的 CPU 百分比、每个任务执行的频率等。OSTaskStatHook() 没有参数，也不需要返回任何内容。您可能需要检查 OS_TaskStat()。第 1 章中的示例 #3 展示了如何使用此函数。





### 13.04.06 OSTimeTickHook()

OSTimeTickHook() 由 OSTimeTick() 在每个系统时钟节拍时调用。实际上，OSTimeTickHook() 在 µC/OS-II 实际处理时钟节拍之前被调用，以便让你的移植或应用程序优先获得该时钟节拍。OSTimeTickHook() 没有参数，也不需要返回任何内容。

### 13.04.07 OSTCBInitHook()

OSTCBInitHook() 由 OS_TCBInit() 在调用 OSTaskCreateHook()（同样由 OS_TCBInit() 调用）之前立即调用。我这样做是为了让你可以使用 OSTCBInitHook() 初始化与 OS_TCB 相关的数据，并使用 OSTaskCreateHook() 初始化与任务相关的数据（两者可能有所不同）。由你决定是否需要实现这两个函数。与 OSTaskCreateHook() 类似，OSTCBInitHook() 在初始化大部分字段后、但在将 OS_TCB 链接到已创建任务链之前，接收新创建任务的 OS_TCB 指针。你可能需要查看 OS_TCBInit()。

### 13.04.08 OSTaskIdleHook()

许多微处理器允许你执行使 CPU 进入低功耗模式的指令。当 CPU 接收到中断时，它会退出低功耗模式。OSTaskIdleHook() 由 OSTaskIdle() 调用，如清单 13.11 所示，可以利用此 CPU 特性。

### 清单 13.11 使用 OSTaskIdleHook()。

```
void OS_TaskIdle (void *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif

pdata = pdata;
for (;;) {
    OS_ENTER_CRITICAL();
    OSIdleCtr++;
    OS_EXIT_CRITICAL();
    OSTaskIdleHook();
}
}

void OSTaskIdleHook (void)
{
    asm(" STOP");
    /* Interrupt received and serviced */
}
```

- L13.11(1) 如你所知，当没有其他任务准备运行时，OS_TaskIdle() 会被执行。OS_TaskIdle() 递增空闲计数器 OSIdleCtr。

- L13.11(2) 接下来，OS_TaskIdle() 调用你在移植文件 OS_CPU_C.C 中声明的钩子函数 OSTaskIdleHook()。

- L13.11(3) OSTaskIdleHook() 立即调用使 CPU 进入低功耗模式的 CPU 指令。为了说明方便，我假设你的编译器支持内联汇编语言，且要执行的指令称为 STOP。其他编译器可能不允许你使用内联汇编语言，在这种情况下，你可以在汇编语言文件 OS_CPU_A.ASM 中声明 OSTaskIdleHook()，但请确保包含从调用返回的指令。另外，使 CPU 进入低功耗模式的指令可能有其他名称。

- L13.11(4) 当发生中断时，CPU 退出低功耗模式并处理 ISR。ISR 会通知一个更高优先级的任务，该任务在 ISR 完成后执行，因为 ISR 调用 OSIntExit()。当所有任务再次等待事件发生时，µC/OS-II 在项目 L13.9(4) 后立即切换回空闲任务，OSTaskIdleHook() 返回到 OS_TaskIdle()，然后相同的过程重复。

你也可以使用 OSTaskIdleHook() 闪烁一个 LED，这可以用作指示 CPU 忙碌程度的指示。暗淡的 LED 表示 CPU 非常忙碌，而明亮的 LED 表示 CPU 负载较轻。

### 13.04.09 OSInitHookBegin()

OSInitHookBegin() 在进入 OSInit() 时立即被调用。我添加此函数的原因是将与 OS 相关的初始化封装在 OSInit() 中。这种封装允许你使用特定于移植的代码扩展 OSInit()。你的移植的用户仍然只能看到 OSInit()，并且代码更加整洁。

### 13.04.10 OSInitHookEnd()

OSInitHookEnd() 与 OSInitHookBegin() 类似，只是该钩子在 OSInit() 结束时、在返回到 OSInit() 的调用者之前被调用。原因与上述相同，你可以在第 15 章中看到 OSInitHookEnd() 的使用示例。

## 13.05 OS_CPU_A.ASM

µC/OS-II 移植要求你编写四个汇编语言函数：

- OSStartHighRdy()
- OSCtxSw()
- OSIntCtxSw()
- OSTickISR()

如果你的编译器支持内联汇编语言，你实际上可以将这些函数放在 OS_CPU_C.C 中，而不是使用单独的汇编语言文件。

### 13.05.01 OSStartHighRdy()

OSStartHighRdy() 由 OSSStart() 调用，以启动准备运行的最高优先级任务。该函数的伪代码如清单 13.12 所示。你需要将此伪代码转换为汇编语言。

### 清单 13.12 OSStartHighRdy() 的伪代码。

```
void OSStartHighRdy (void)
{
    Call user definable OSTaskSwHook();                  (1)
    OSRunning = TRUE;                                    (2)
    Get the stack pointer of the task to resume:         (3)
        Stack pointer = OSTCBHighRdy->OSTCBStkPtr;

    Restore all processor registers from the new task's stack; (4)
    Execute a return from interrupt instruction;         (5)
}
```

- L13.12(1) OSStartHighRdy() 必须调用 OSTaskSwHook()。但是，OSStartHighRdy() 只执行半个上下文切换——你只恢复最高优先级任务的寄存器，**不**保存任务的寄存器。OSTaskSwHook() 需要检查 OSRunning 以判断 OSTaskSwHook() 是从 OSStartHighRdy()（OSRunning 为 FALSE）调用的，还是从常规上下文切换（OSRunning 为 TRUE）调用的。

- L13.12(2) OSStartHighRdy() 在恢复最高优先级任务之前、在调用 OSTaskSwHook() 之后，将 OSRunning 设置为 TRUE。

你应该注意，我本应将前两条语句放在 OSSStart() 中，而不是要求你将它们放在 OSStartHighRdy() 中，因为它们不需要用汇编语言完成。不幸的是，我最初编写 OSSStart() 时没有注意到这一点。如果我现在更改 OSSStart()，大量移植可能无法正常工作。因此，我决定将这些语句保留在 OSStartHighRdy() 中，以避免大量电子邮件！

- L13.12(3) OSStartHighRdy() 然后需要将 CPU 的堆栈指针加载为最高优先级任务的栈顶指针。OSStartHighRdy() 假设 OSTCBHighRdy 指向最高优先级任务的 OS_TCB。为了简化，堆栈指针始终存储在 OS_TCB 的开头。换句话说，要恢复的任务的堆栈指针始终存储在 OS_TCB 的偏移量 0 处。

- L13.12(4) 在 µC/OS-II 中，就绪任务的堆栈帧始终看起来就像刚刚发生中断且所有处理器寄存器都已保存到其中一样。要运行最高优先级任务，你只需按正确顺序从任务的堆栈恢复所有处理器寄存器并执行从中断返回即可。在此步骤中，OSStartHighRdy() 从堆栈检索所有 CPU 寄存器的内容。重要的是以 OSTaskStkInit() 将寄存器放入堆栈的相反顺序弹出寄存器（参见第 13.04.01 节，“OSTaskStkInit()”）。

- L13.12(5) 最后一步是执行从中断返回指令，这会导致 CPU 从堆栈检索程序计数器，并可能检索 CPU 标志寄存器（也称为状态寄存器）。此操作会导致 CPU 在最高优先级任务的第一条指令处恢复执行。

请记住，在调用 OSSStart() 之前，你必须至少创建一个任务 [参见 OSTaskCreate() 和 OSTaskCreateExt()]。

### 13.05.02 OSCtxSw()

任务级上下文切换是通过发出软件中断指令或（取决于处理器）执行 TRAP 指令来完成的。中断服务例程、陷阱或异常处理程序必须向量到 OSCtxSw()。

导致 µC/OS-II 向量到 OSCtxSw() 的事件序列始于当前任务调用 µC/OS-II 提供的服务，这会导致更高优先级的任务准备运行。在服务调用结束时，µC/OS-II 调用 OS_Sched()，OS_Sched() 得出结论：当前任务不再是最重要的运行任务。OS_Sched() 将最高优先级任务的地址加载到 OSTCBHighRdy，然后通过调用宏 OS_TASK_SW() 执行软件中断或 TRAP 指令。请注意，变量 OSTCBCur 已经包含指向当前任务 OS_TCB 的指针。软件中断指令（或 TRAP）将一些处理器寄存器（最可能是返回地址和处理器状态字）强制压入当前任务的堆栈，然后处理器向量到 OSCtxSw()。

OSCtxSw() 的伪代码如清单 13.13 所示。此代码必须用汇编语言编写，因为你无法直接从 C 访问 CPU 寄存器。请注意，在 OSCtxSw() 期间以及在用户可定义函数 OSTaskSwHook() 执行期间，中断均被禁用。当调用 OSCtxSw() 时，假设处理器的程序计数器（PC）和可能的标志寄存器（或状态寄存器）已由软件中断指令压入堆栈，该指令由 OS_TASK_SW() 宏调用。

### 清单 13.13 OSCtxSw() 的伪代码。

```
void OSCtxSw(void)
{
    Save processor registers; (1)
    Save the current task’s stack pointer into the current task’s OS_TCB: (2)
        OSTCBCur->OSTCBStkPtr = Stack pointer;
    OSTaskSwHook(); (3)
    OSTCBCur = OSTCBHighRdy; (4)
    OSPrioCur = OSPrioHighRdy; (5)
    Get the stack pointer of the task to resume: (6)
        Stack pointer = OSTCBHighRdy->OSTCBStkPtr;
    Restore all processor registers from the new task’s stack; (7)
    Execute a return from interrupt instruction; (8)
}
```

- L13.13(1) OSCtxSw() 按 OSTaskStkInit() 将寄存器放入堆栈的相同顺序，保存所有处理器寄存器（软件中断已保存的寄存器除外）。





- L13.13(2) 当所有 CPU 寄存器都位于要挂起任务的堆栈上后，OSCtxSw() 将堆栈指针保存到任务的 OS_TCB 中。

- L13.13(3) OSCtxSw() 调用 OSTaskSwHook()，以防你的移植需要扩展上下文切换的功能。请注意，无论该函数是在 OS_CPU_C.C 中声明还是在其他位置，OSTaskSwHook() 总是会被调用。

- L13.13(4) 接下来，OSCtxSw() 需要将指向当前 OS_TCB 的指针指向要恢复任务的 OS_TCB。换句话说，新任务成为当前任务。

- L13.13(5) OSCtxSw() 需要将新任务的优先级复制到当前任务优先级中。

- L13.13(6) 接下来，从新任务的 OS_TCB 中检索新任务的堆栈指针。

- L13.13(7) 接下来，OSCtxSw() 需要恢复要恢复任务的 CPU 寄存器值。你必须以保存时的完全相反顺序恢复寄存器。例如，如果你的处理器有四个名为 R1、R2、R3 和 R4 的寄存器，并且你按该顺序保存了它们，那么你必须从 R4 开始、以 R1 结束来检索它们。

- L13.13(8) 因为高优先级任务的程序计数器（以及可能的状态寄存器）的值仍在堆栈上，中断返回会导致程序计数器和状态寄存器从堆栈中弹出并加载到 CPU 中。此操作会导致你的任务代码恢复执行。

你可以访问 www.uCOS-II.com 查看 Intel 80x86 CPU 上下文切换的动画。

### 13.05.03 OSTickISR()

µC/OS-II 要求你提供一个周期性时间源来跟踪时间延迟和超时。时钟滴答每秒应发生 10 到 100 次，即赫兹。为了提供合适的时间源，要么专用一个硬件定时器，要么从交流电源线获取 50/60Hz。

必须在多任务启动后（即调用 OSStart() 之后）启用时钟中断。请注意，你实际上无法这样做，因为 OSStart() 永远不会返回。但是，你可以并且应该在调用 OSStart() 后执行的第一个任务中初始化并启用时钟中断。这个任务是在调用 OSStart() 之前创建的最高优先级任务。一个常见的错误是在调用 OSInit() 和 OSStart() 之间启用时钟中断，如清单 13.14 所示。这个问题之所以存在，是因为时钟中断可能在 µC/OS-II 启动第一个任务之前被服务，而此时 µC/OS-II 处于未知状态，你的应用程序可能会崩溃。

### 清单 13.14 启动时钟中断的错误位置。

```
void main(void)
{
    .
    .
    .
    OSInit();        /* Initialize µC/OS-II         */
    .
    .
    .
    /* Application initialization code ...   */
    /* ... Create at least one task by calling OSTaskCreate() */
    .
    .
    Enable TICKER interrupts; /* DO NOT DO THIS HERE!!!
    .
    .
    OSStart(); /* Start multitasking
}
```

时钟 ISR 的伪代码如清单 13.15 所示。此代码必须用汇编语言编写，因为你无法直接从 C 访问 CPU 寄存器。

### 清单 13.15 时钟 ISR 的伪代码。

```
void OSTickISR(void)
{
   Save processor registers;                                    (1)
   Call OSIntEnter() or increment OSIntNesting;                 (2)
   if (OSIntNesting == 1) {                                     (3)
      OSTCBCur->OSTCBStkPtr = Stack Pointer;
   }
   Clear interrupting device;                                   (4)
   Re-enable interrupts (optional);                             (5)
   OSTimeTick();                                                (6)
   OSIntExit();                                                 (7)
   Restore processor registers;                                 (8)
   Execute a return from interrupt instruction;                 (9)
}
```

- L13.15(1) 时钟 ISR（与任何 ISR 一样）需要将所有 CPU 寄存器保存到当前任务的堆栈上。当然，它们需要以与在 OSTaskStkInit() 中放置的相同顺序保存。

- L13.15(2) 假设此时中断已被禁用，因此你可以直接递增 OSIntNesting，无需担心另一个 ISR 导致数据损坏。过去，我建议你调用 OSIntEnter()，它会处理递增操作。当时，我希望封装这个递增操作，以防我在 ISR 开头需要进行更多处理。结果，我在 OSIntEnter() 中添加了一个边界检查，以确保中断嵌套永远不会超过 255 级。如果你不期望嵌套这么深，可以在没有此边界检查的情况下递增 OSIntNesting。如果你想保险起见，只需调用 OSIntEnter()。但是，调用 OSIntEnter() 会为 ISR 增加开销。由你决定以哪种方式实现你的移植。

- L13.15(3) 接下来，时钟 ISR 需要检查 OSIntNesting 的值，如果它是 1，则需要将堆栈指针的内容保存到当前任务的 OS_TCB 中。此步骤已在 v2.51 中添加，虽然它稍微使 ISR 复杂化，但确实使移植更加独立于编译器。

- L13.15(4) 取决于中断源，中断设备可能需要被清除以确认中断。

- L13.15(5) 你可能希望在此点重新启用中断，以允许识别更高优先级的中断。此步骤是可选的，因为你可能不希望允许嵌套中断，因为它们会消耗堆栈空间。

- L13.15(6) OSTickISR() 必须调用 OSTimeTick()，它负责维护 µC/OS-II 的内部定时器。这些定时器允许任务挂起一定时间，或允许 PEND 类型调用超时。

- L13.15(7) 因为我们已完成对该 ISR 的服务，所以需要调用 OSIntExit()。如你可能记得，OSIntExit() 确定是否有更高优先级的任务因该 ISR 而变为可运行状态。如果有更高优先级的任务准备运行，OSIntExit() 不会返回到被中断的任务，而是执行上下文切换到这个更高优先级的任务。

- L13.15(8) 如果没有更高优先级的任务，则 OSIntExit() 返回，我们只需从 ISR 开头堆叠的值中恢复 CPU 寄存器。同样，寄存器必须按相反顺序恢复。

- L13.15(9) OSTickISR() 需要执行中断返回，以便恢复被中断任务的执行。

### 13.05.04 OSIntCtxSw()

OSIntCtxSw() 由 OSIntExit() 调用，以便从 ISR 执行上下文切换。因为‘OSIntCtxSw()’是从 ISR 中调用的，我们假设所有处理器寄存器都已正确保存到被中断任务的堆栈上（参见第 13.05.03 节，“OSTickISR()”）。

OSIntCtxSw() 的伪代码如清单 13.16 所示。此代码必须用汇编语言编写，因为你无法直接从 C 访问 CPU 寄存器。如果你的 C 编译器支持内联汇编，请将 OSIntCtxSw() 的代码放在 OS_CPU_C.C 中，而不是 OS_CPU_A.ASM。你应该注意，此伪代码适用于 v2.51（及更高版本），因为在 v2.51 之前，OSIntCtxSw() 需要几个额外步骤。如果你有一个针对 v2.51 之前版本完成的移植，我强烈建议你将其更改为与清单 13.16 所示的算法匹配。

大部分代码与 OSCtxSw() 相同，只是我们不将 CPU 寄存器保存到当前任务，因为这已经由 ISR 完成。事实上，如果你愿意，可以通过跳转到 OSCtxSw() 中的相应代码部分来减少移植中的代码量。由于 OSCtxSw() 和 OSIntCtxSw() 之间的相似性，一旦你弄清楚如何实现 OSCtxSw()，你也就自动知道如何实现 OSIntCtxSw() 了！

### 清单 13.16 v2.51 及更高版本的 OSIntCtxSw() 伪代码。

```
void OSIntCtxSw(void)
{
    Call user-definable OSTaskSwHook();
    OSTCBCur = OSTCBHighRdy;
    OSPrioCur = OSPrioHighRdy;
    Get the stack pointer of the task to resume:
    Stack pointer = OSTCBHighRdy->OSTCBStkPtr;
    Restore all processor registers from the new task's stack;
    Execute a return from interrupt instruction;
}
```

清单 13.17 显示了针对 v2.51 之前版本的 µC/OS-II 移植的 OSIntCtxSw() 伪代码。你应该能识别出这样的移植，因为在调用 OSTaskSwHook() 之前添加了两个项目：L13.17(1) 和 L13.17(2)。这种移植的 ISR 也没有 L13.15(3) 中显示的将堆栈指针保存到被中断任务 OS_TCB 的语句。因此，OSIntCtxSw() 必须执行这些操作[再次，L13.17(1) 和 L13.17(2)]。但是，因为堆栈指针没有指向正确的堆栈帧位置（当 OSIntCtxSw() 开始执行时，OSIntExit() 和 OSIntCtxSw() 的返回地址已由调用放置在堆栈上），所以需要调整堆栈指针。解决方案是在堆栈指针上添加一个偏移量。此偏移量的值取决于编译器选项，并产生了比我预期或关心的更多电子邮件。其中一封电子邮件来自一位名叫 Nicolas Pinault 的聪明人，他指出如前所述，可以完全避免这个堆栈调整问题。多亏了 Nicolas，µC/OS-II 不再依赖于编译器选项。再次感谢 Nicolas！

### 清单 13.17 v2.51 之前的 OSIntCtxSw() 伪代码。

```
void OSIntCtxSw(void)
{
    Adjust the stack pointer to remove calls to:             (1)
    OSIntExit();
    OSIntCtxSw();

    Save the current task's stack pointer into the current task's OS_TCB:   (2)
    OSTCBCur->OSTCBStkPtr = Stack Pointer;

    Call user-definable OSTaskSwHook();
    OSTCBCur = OSTCBHighRdy;
    OSPrioCur = OSPrioHighRdy;

    Get the stack pointer of the task to resume:
    Stack pointer = OSTCBHighRdy->OSTCBStkPtr;
    Restore all processor registers from the new task's stack;
    Execute a return from interrupt instruction;
}
```

## 13.06 测试移植

在为你的处理器获得 µC/OS-II 移植后，你需要验证其操作。这部分可能是编写移植中最复杂的部分。你应该在没有应用程序代码的情况下测试你的移植。换句话说，单独测试内核的操作。这样做有两个原因。首先，你不


不想让事情变得比必要的更复杂。其次，如果某件事不工作，你知道问题出在移植上，而不是你的应用程序。先从几个简单的任务和时钟中断服务例程开始。一旦多任务运行起来，添加你的应用程序任务就非常简单了。

你可以根据自己对嵌入式系统和处理器的总体经验水平，使用多种技术来测试你的移植。当我编写移植时，我通常遵循以下四个步骤：

- 确保代码能够编译、汇编和链接
- 验证 OSTaskStkInit() 和 OSStartHighRdy()
- 验证 OSCtxSw()
- 验证 OSIntCtxSw() 和 OSTickISR()

### 13.06.01 确保代码能够编译、汇编和链接

完成移植后，你需要将其与 µC/OS-II 处理器无关代码一起编译、汇编和链接。这一步显然是特定于编译器的，你需要查阅编译器文档来确定如何执行此步骤。

我通常会设置一个简单的测试目录，如下所示

```
\SOFTWARE\uCOS-II\processor\compiler\TEST
```

其中，

processor 是你已完成移植的处理器或微控制器的名称。compiler 是你所使用的编译器的名称。

表 13.2 显示了你需要使用的目录以及这些目录中包含的文件。在 TEST 目录中，你至少应有三个文件：TEST.C、INCLUDES.H 和 OS_CFG.H。根据所使用的处理器，你可能还需要一个中断向量表，我假设它名为 VECTORS.C，但当然也可以叫其他名字。

TEST 目录还可能包含一个 MAKEFILE，它指定用于构建项目的编译器、汇编器和链接器指令。当然，MAKEFILE 假设你使用 make 实用程序。如果你的编译器提供集成开发环境（IDE），你可能没有 MAKEFILE，而是拥有特定于 IDE 的项目文件。

你完成的移植（请参阅第 13.01 节，“目录和文件”，）应位于以下目录中：

```
\SOFTWARE\uCOS-II\processor\compiler
```

### 表 13.3 测试移植所需的文件。

| 目录 | 文件 |
|---|---|
| \SOFTWARE\uCOS-II\processor\compiler\TEST | TEST.C |
| | OS_CFG.H |
| | INCLUDES.H |
| | VECTORS.C |
| | MAKEFILE 或 IDE 项目文件 |
| \SOFTWARE\uCOS-II\processor\compiler | OS_CPU_A.ASM |
| | OS_CPU_C.C |
| | OS_CPU.H |
| \SOFTWARE\uCOS-II\SOURCE | OS_CORE.C |
| | OS_FLAG.C |
| | OS_MBOX.C |
| | OS_MEM.C |
| | OS_MUTEX.C |
| | OS_Q.C |
| | OS_SEM.C |
| | OS_TASK.C |
| | OS_TIME.C |
| | uCOS_II.C |
| | uCOS_II.H |

清单 13.18 显示了典型 INCLUDES.H 的内容。需要 STRING.H，因为 OSTaskCreateExt() 使用 ANSI C 函数 memset() 来初始化任务的堆栈。其他标准 C 头文件（STDIO.H、CTYPE.H 和 STDLIB.H）实际上并未被 µC/OS-II 使用，但会被包含进去，以防你的应用程序需要它们。

### 清单 13.18 典型的 INCLUDES.H。

```
#include <stdio.h>
#include <string.h>
#include <ctype.h>
#include <stdlib.h>

#include "os_cpu.h"
#include "os_cfg.h"
#include "ucos_ii.h"
```

清单 13.19 显示了 OS_CFG.H 的内容，该文件已设置为启用 µC/OS-II 的所有功能。你可以在随附光盘的 \SOFTWARE\uCOS-II\EX1_x86L\BC45\SOURCE 目录中找到类似的文件，以便将其用作起点，而不是从头开始输入 OS_CFG.H。

### 清单 13.19 启用所有 µC/OS-II 功能的 OS_CFG.H。

```
/********************************************************************************
#define OS_ARG_CHK_EN 1 /* Enable (1) or Disable (0) argument checking */

#define OS_CPU_HOOKS_EN 1 /* uC/OS-II hooks are found in the processor port files */

#define OS_LOWEST_PRIO 63 /* Defines the lowest priority that can be assigned ... */
/* ... MUST NEVER be higher than 63! */

#define OS_MAX_EVENTS 20 /* Max. number of event control blocks in your application ... */
/* ... MUST be > 0 */
#define OS_MAX_FLAGS 10 /* Max. number of Event Flag Groups in your application ... */
/* ... MUST be > 0 */
#define OS_MAX_MEM_PART 10 /* Max. number of memory partitions ... */
/* ... MUST be > 0 */
#define OS_MAX_QS 10 /* Max. number of queue control blocks in your application ... */
/* ... MUST be > 0 */
#define OS_MAX_TASKS 63 /* Max. number of tasks in your application ... */
/* ... MUST be >= 2 */

#define OS_SCHED_LOCK_EN 1 /* Include code for OSSchedLock() and OSSchedUnlock() */

#define OS_TASK_IDLE_STK_SIZE 512 /* Idle task stack size (# of OS_STK wide entries) */

#define OS_TASK_STAT_EN 1 /* Enable (1) or Disable(0) the statistics task */
#define OS_TASK_STAT_STK_SIZE 512 /* Statistics task stack size (# of OS_STK wide entries) */

#define OS_TICKS_PER_SEC 200 /* Set the number of ticks in one second */

/* ----------- EVENT FLAGS ----------- */
#define OS_FLAG_EN 1 /* Enable (1) or Disable (0) code generation for EVENT FLAGS */
#define OS_FLAG_WAIT_CLR_EN 1 /* Include code for Wait on Clear EVENT FLAGS */
#define OS_FLAG_ACCEPT_EN 1 /* Include code for OSFlagAccept() */
#define OS_FLAG_DEL_EN 1 /* Include code for OSFlagDel() */
#define OS_FLAG_QUERY_EN 1 /* Include code for OSFlagQuery() */

/* ----------- MESSAGE MAILBOXES ----------- */
#define OS_MBOX_EN 1 /* Enable (1) or Disable (0) code generation for MAILBOXES */
#define OS_MBOX_ACCEPT_EN 1 /* Include code for OSMboxAccept() */
#define OS_MBOX_DEL_EN 1 /* Include code for OSMboxDel() */
#define OS_MBOX_POST_EN 1 /* Include code for OSMboxPost() */
#define OS_MBOX_POST_OPT_EN 1 /* Include code for OSMboxPostOpt() */
#define OS_MBOX_QUERY_EN 1 /* Include code for OSMboxQuery() */

/* ----------- MEMORY MANAGEMENT ----------- */
#define OS_MEM_EN 1 /* Enable (1) or Disable (0) code generation for MEMORY MANAGER */
#define OS_MEM_QUERY_EN 1 /* Include code for OSMemQuery() */

/* ----------- MUTUAL EXCLUSION SEMAPHORES ----------- */
#define OS_MUTEX_EN 1 /* Enable (1) or Disable (0) code generation for MUTEX */
#define OS_MUTEX_ACCEPT_EN 1 /* Include code for OSMutexAccept() */
#define OS_MUTEX_DEL_EN 1 /* Include code for OSMutexDel() */
#define OS_MUTEX_QUERY_EN 1 /* Include code for OSMutexQuery() */

/* ---------------- MESSAGE QUEUES ---------------- */
#define OS_Q_EN 1 /* Enable (1) or Disable (0) code generation for QUEUES */
#define OS_Q_ACCEPT_EN 1 /* Include code for OSQAccept() */
#define OS_Q_DEL_EN 1 /* Include code for OSQDel() */
#define OS_Q_FLUSH_EN 1 /* Include code for OSQFlush() */
#define OS_Q_POST_EN 1 /* Include code for OSQPost() */
#define OS_Q_POST_FRONT_EN 1 /* Include code for OSQPostFront() */
#define OS_Q_POST_OPT_EN 1 /* Include code for OSQPostOpt() */
#define OS_Q_QUERY_EN 1 /* Include code for OSQQuery() */

/* ---------------- SEMAPHORES ---------------- */
#define OS_SEM_EN 1 /* Enable (1) or Disable (0) code generation for SEMAPHORES */
#define OS_SEM_ACCEPT_EN 1 /* Include code for OSSemAccept() */
#define OS_SEM_DEL_EN 1 /* Include code for OSSemDel() */
#define OS_SEM_QUERY_EN 1 /* Include code for OSSemQuery() */

/* ---------------- TASK MANAGEMENT ---------------- */
#define OS_TASK_CHANGE_PRIO_EN 1 /* Include code for OSTaskChangePrio() */
#define OS_TASK_CREATE_EN 1 /* Include code for OSTaskCreate() */
#define OS_TASK_CREATE_EXT_EN 1 /* Include code for OSTaskCreateExt() */
#define OS_TASK_DEL_EN 1 /* Include code for OSTaskDel() */
#define OS_TASK_SUSPEND_EN 1 /* Include code for OSTaskSuspend() and OSTaskResume() */
#define OS_TASK_QUERY_EN 1 /* Include code for OSTaskQuery() */

/* ---------------- TIME MANAGEMENT ---------------- */
#define OS_TIME_DLY_HMSM_EN 1 /* Include code for OSTimeDlyHMSM() */
#define OS_TIME_DLY_RESUME_EN 1 /* Include code for OSTimeDlyResume() */
#define OS_TIME_GET_SET_EN 1 /* Include code for OSTimeGet() and OSTimeSet() */

typedef INT16U OS_FLAGS; /* Data type for event flag bits (8, 16 or 32 bits) */
```

清单 13.20 显示了一个简单的 TEST.C 文件的内容，你可以使用它来开始验证编译过程。对于此第一步，不需要更多代码，因为我们要完成的只是构建。此时，由你来解决任何编译器、汇编器和/或链接器错误。你可能还会收到一些警告，你需要确定这些警告是否足够严重以构成问题。




### 清单 13.20 步骤 #1 的最小 TEST.C

```
#include "includes.h"

void main (void)
{
    OSInit();
    OSStart();
}
```

### 13.06.02 验证 OSTaskStkInit() 和 OSStartHighRdy()

构建成功后，你实际上已准备好开始测试你的移植。正如本节标题所示，此步骤验证 OSTaskStkInit() 和 OSStartHighRdy() 的正确运行。

### 使用源级调试器进行测试

如果你有源级调试器，你应该能够相当快地验证此步骤。我假设你已经知道如何使用你的调试器。

首先修改 OS_CFG.H，通过将 OS_TASK_STAT_EN 设置为 0 来禁用统计任务。因为你的 TEST.C 文件（参见清单 13.20）不创建任何应用程序任务，所创建的唯一任务是 µC/OS-II 空闲任务：OS_TaskIdle()。你将单步进入代码，直到 µC/OS-II 切换到 OS_TaskIdle()。

你应该将代码加载到调试器中，并开始单步进入 main()。你应该跳过函数 OSInit()，然后单步进入 OSStart() 的代码（如清单 13.21 所示）。单步执行代码，直到到达对 OSStartHighRdy() 的调用 [OSStart() 中的最后一条语句]，然后单步进入 OSStartHighRdy() 的代码。此时，你的调试器应切换到汇编语言模式，因为 OSStartHighRdy() 是用汇编语言编写的。这是你编写用于启动第一个任务的代码，并且，由于我们没有创建 OS_TaskIdle() 以外的任何任务，OSStartHighRdy() 应该启动此任务。

### 清单 13.21 OSStart()。

```
void OSStart (void)
{
    INT8U y;
    INT8U x;

    if (OSRunning == FALSE) {
        y = OSUnMapTbl[OSRdyGrp];
        x = OSUnMapTbl[OSRdyTbl[y]];
        OSPrioHighRdy = (INT8U)((y << 3) + x);
        OSPrioCur = OSPrioHighRdy;
        OSTCBHighRdy = OSTCBPrioTbl[OSPrioHighRdy];
    }
OSTCBCur = OSTCBHighRdy;
OSStartHighRdy();
}
}
```

单步执行你的代码并验证它是否按预期工作。具体来说，OSStartHighRdy() 应该开始按 OSTaskStkInit() 将它们放置到任务栈上的相反顺序填充 CPU 寄存器（参见 OS_CPU_C.C）。如果顺序不正确，你很可能未对齐栈指针。在这种情况下，你必须相应地修正 OSTaskStkInit()。OSStartHighRdy() 中的最后一条指令应该是从中断返回，并且，一旦你执行该代码，你的调试器应定位到 OS_TaskIdle() 的第一条指令。如果此操作没有发生，你可能没有将任务的正确起始地址放置到任务栈上，并且你很可能需要在 OSTaskStkInit() 中修正此问题。如果你的调试器最终进入 OS_TaskIdle()，并且你可以多次执行无限循环，那么你已完成此步骤，并已成功验证 OSTaskStkInit() 和 OSStartHighRdy()。

### Go/No Go 测试

如果你无法使用源级调试器，但目标系统上有一个 LED，你可以编写一个 Go/No Go 测试。首先关闭 LED。如果 OSTaskStkInit() 和 OSStartHighRdy() 工作正常，空闲任务将打开 LED。事实上，LED 会被非常快速地打开和关闭，看起来似乎一直亮着。如果你有示波器，你应该能够确认 LED 以大约 50% 的占空比闪烁。

对于此测试，你需要临时修改三个文件：OS_CFG.H、OS_CPU_C.C 和 TEST.C。在 OS_CFG.H 中，你需要通过将 OS_TASK_STAT_EN 设置为 0 来禁用统计任务。在 TEST.C 中，你需要添加代码来关闭 LED，如清单 13.22 所示。在 OS_CPU_C.C 中，你需要修改 OSTaskIdleHook() 以切换 LED，如清单 13.23 的伪代码所示。

下一步是将代码加载到目标系统并运行它。如果 LED 不切换，你需要找出 OSTaskStkInit() 或 OSStartHighRdy() 中哪里出了问题。使用如此有限和原始的工具，你所能做的最好就是仔细检查你的代码，直到找出你做错了什么！

### 清单 13.22 修改 TEST.C 中的 main()。

```
#include "includes.h"

void main (void)
{
OSInit();
Turn OFF LED;
OSStart();
}
```

### 清单 13.23 修改 OS_CPU_C.C 中的 OSTaskIdleHook()。

```
void OSTaskIdleHook (void)
{
    if (LED is ON) { /* Toggle LED */
        Turn OFF LED;
    } else {
        Turn ON LED;
    }
}
```

### 13.06.03 验证 OSCtxSw()

此步骤应该很简单，因为在上一步中，我们已验证任务的栈帧已由 OSTaskStkInit() 正确初始化。对于此测试，我们创建一个应用程序任务并强制上下文切换回空闲任务。对于此测试，你需要确保已正确设置软件中断或 TRAP 以向量到 OSCtxSw()。你将不得自行确定如何做到这一点。

### 使用源级调试器进行测试

首先修改 TEST.C 中的 main()，如清单 13.24 所示。为了讨论方便，我决定假设你的处理器栈从高内存向低内存向下增长，并且 100 个条目为测试任务提供了足够的栈空间。当然，你应根据自己的处理器要求修改此代码。

### 清单 13.24 使用调试器测试 OSCtxSw()。

```
#include "includes.h"
OS_STK TestTaskStk[100];

void main (void)
{
    OSInit();
    OSTaskCreate(TestTask, (void *)0, &TestTaskStk[99], 0);
    OSStart();
}

void TestTask (void *pdata)
{
    pdata = pdata;
    while (1) {
        OSTimeDly(1);
    }
}
```

- L13.24(1) 我们创建一个高优先级任务。我决定使用优先级 0，但你可以使用低于 OS_LOWEST_PRIO 的任何值（参见 OS_CFG.H）。

- L13.24(2) 因为我们在 13.06.02 节“验证 OSTaskStkInit() 和 OSStartHighRdy()”中已证明 OSStartHighRdy() 工作正常，µC/OS-II 应该开始执行 TestTask() 作为其第一个任务，而不是执行空闲任务。你可以单步执行代码，直到到达 TestTask() 的开头。

- L13.24(3) TestTask() 进入一个无限循环，不断调用 OSTimeDly(1)。换句话说，TestTask() 除了等待时间到期之外，实际上什么也不做。因为我们没有启用中断，也没有启动时钟滴答，OSTimeDly(1) 永远不会返回到 TestTask()！

现在你可以单步进入 OSTimeDly()。OSTimeDly() 调用 OS_Sched()，而 OS_Sched() 又调用汇编语言函数 OSCtxSw()。在大多数情况下，调用是通过 TRAP 或软件中断机制完成的。换句话说，如果你正确设置了软件中断或 TRAP，这条指令应该导致 CPU 开始执行 OSCtxSw()。你可以单步执行 OSCtxSw() 的代码，并看到 TestTask() 的寄存器被保存到其栈上，以及 OS_TaskIdle() 的寄存器值被加载到 CPU 中。当执行从中断返回（针对软件中断或 TRAP）时，你应该位于 OS_TaskIdle() 中！

如果 OSCtxSw() 没有将你带入 OS_TaskIdle()，你需要找出原因并对 OSCtxSw() 进行必要的修正。

### Go/No Go 测试

修改 TEST.C 中的 main()，如清单 13.25 所示。我决定假设你的处理器栈从高内存向低内存向下增长，并且 100 个条目为测试任务提供了足够的栈空间。

### 清单 13.25 使用 LED 测试 OSCtxSw()。

```
#include "includes.h"

OS_STK TestTaskStk[100];

void main (void)
{
    OSInit();
    Turn OFF LED;  (1)
    OSTaskCreate(TestTask, (void *)0, &TestTaskStk[99], 0);  (2)
    OSStart();
}

void TestTask (void *pdata)
{
    pdata = pdata;
    while (1) {
        OSTimeDly(1);
    }
}
```

- L13.25(1) 在运行其余代码之前，你需要将 LED **关闭**，以便如果测试失败，希望 LED 保持 **关闭** 状态。我之所以说希望，是因为处理器可能会崩溃但仍然将 LED **打开**。但是，如果 `OSCtxSw()` 编写正确，LED 应该非常快速地切换，你可以使用示波器来验证这一点。

- L13.25(2) 我们创建一个高优先级任务。我决定使用优先级 0，但你可以使用低于 `OS_LOWEST_PRIO` 的任何值（参见 `OS_CFG.H`）。

- L13.25(3) 因为我们在“验证 `OSTaskStkInit()` 和 `OSStartHighRdy()`”（13.06.02 节）中已证明 `OSStartHighRdy()` 工作正常，µC/OS-II 应该开始执行 `TestTask()` 作为其第一个任务，而不是执行空闲任务。

- L13.25(4) `TestTask()` 进入一个无限循环，不断调用 `OSTimeDly(1)`。换句话说，`TestTask()` 除了等待时间到期之外，实际上什么也不做。因为我们没有启用中断，也没有启动时钟滴答，`OSTimeDly(1)` 永远不会返回到 `TestTask()`！当调用 `OSTimeDly(1)` 时，应该发生向空闲任务的上下文切换（如果 `OSCtxSw()` 编写正确），并且你应该让 LED 非常快速地闪烁。事实上，它闪烁得如此之快，以至于看起来似乎总是 **开启**。你应该使用示波器（如果有的话）来验证它是否闪烁。如果 LED 没有闪烁或处于 **关闭** 状态，你需要找出原因并对 `OSCtxSw()` 进行必要的修正。

### 13.06.04 验证 OSIntCtxSw() 和 OSTickISR()

此步骤应该很简单，因为 `OSIntCtxSw()` 与 `OSCtxSw()` 相似但更简单。事实上，`OSIntCtxSw()` 的大部分代码可以从 `OSCtxSw()` 借用。对于此测试，你需要为时钟滴答 ISR 设置中断向量。然后我们初始化时钟滴答并启用中断。

首先修改 `TEST.C` 中的 `main()`，如清单 13.26 所示。

### 清单 13.26 测试 OSIntCtxSw() 和 OSTickISR()。

```
#include "includes.h"

OS_STK TestTaskStk[100];
```





### 清单 13.26 测试 OSIntCtxSw() 和 OSTickISR()。（续）

```c
void main(void)
{
    OSInit();
    Turn LED OFF;                 (1)
    Install the clock tick interrupt vector; (2)
    OSTaskCreate(TestTask, (void *)0, &TestTaskStk[99], 0); (3)
    OSStart();
}
```

```c
void TestTask(void *pdata)       (4)
{
    BOOLEAN  led_state;

    pdata = pdata;
    Initialize the clock tick interrupt (i.e. timer); (5)
    Enable interrupts;            (6)
    led_state = FALSE;
    Turn ON LED;                  (7)
    while (1) {
        OSTimeDly(1);             (8)
        if (led_state == FALSE) { (9)
            led_state = TRUE;
            Turn ON LED;
        } else {
            led_state = FALSE;
            Turn OFF LED;
        }
    }
}
```

- L13.26(1) 无论你是否有调试器，对于此测试，能够访问 LED（或某些显示设备）都很有用。在运行其余代码之前，你需要将 LED **关闭**。

- L13.26(2) 你需要安装时钟 tick 中断向量。你需要查阅编译器或处理器文档，以确定如何执行安装。某些处理器不允许在运行时安装中断向量（例如，Motorola 68HC11 假设向量驻留在 ROM 中）。时钟 tick 中断需要向量到你的移植的 OSTickISR()。

- L13.26(3) 我们创建一个高优先级任务。我决定使用优先级 0，但你可以使用低于 OS_LOWEST_PRIO 的任何值（参见 OS_CFG.H）。

- L13.26(4) 同样，因为我们在第 13.06.02 节“验证 OSTaskStkInit() 和 OSStartHighRdy()”中已证明 OSStartHighRdy() 工作正常，μC/OS-II 应该将 TestTask() 作为其第一个任务开始执行。

- L13.26(5) 进入 TestTask() 时，你应该初始化设备（通常是定时器），以按所需速率生成时钟 tick 中断。我建议将 tick 速率设为约 10Hz，以便能够让 LED 以 5Hz 闪烁。此 tick 速率应与你在 OS_CFG.H 中设置的 OS_TICKS_PER_SEC 匹配。

- L13.26(6) 现在你可以启用中断，以允许时钟 tick 中断调用 OSTickISR()。

- L13.26(7) 将 LED **打开** 以表明你已进入 TestTask()。

- L13.26(8) 对 OSTimeDly() 的调用会使用 OSCtxSw() 导致上下文切换到空闲任务。空闲任务会空转，直到接收到时钟 tick 中断。时钟 tick 中断应调用 OSTickISR()，进而调用 OSTimeTick()。OSTimeTick() 将 TestTask() 的 .OSTCBDly 计数递减至 0，并使该任务处于可运行状态。当 OSTickISR() 完成并调用 OSIntExit() 时，OSIntExit() 应该注意到更重要的任务 TestTask() 已准备好运行。因此，ISR 不会返回到空闲任务，而是执行上下文切换回 TestTask()。当然，这一切都假设 OSIntCtxSw() 和 OSTickISR() 都正常工作。

- L13.26(9) 如果 OSIntCtxSw() 正常工作，当你将 tick 速率设为 10Hz 时，应该能看到 LED 以 5Hz 闪烁。

如果 LED 未闪烁且你正在使用调试器，可以在 OSTickISR() 中设置断点并跟踪发生的情况。我还建议尝试运行 ISR 而不让它调用 OSIntExit()。在这种情况下，你可以简单地让 ISR 闪烁 LED（或另一个 LED）。如果 LED 闪烁，则问题出在 OSIntCtxSw()。同样，因为 OSIntCtxSw() 应该是从 OSCtxSw() 派生的，我怀疑问题出在 OSTickISR() 中。

此时，你的移植应该可以工作，现在可以开始添加应用程序任务了。祝玩得开心！

### OSCtxSw()

```c
void OSCtxSw(void)
```

| 文件 | 调用自 | |
|---|---|---|
| OS_CPU_A.ASM | OS_TASK_SW() | 始终需要 |

此函数用于执行任务级上下文切换。通常，此函数通过软件中断指令（也称为 TRAP 指令）调用。此函数的伪代码为

```c
void OSCtxSw(void)
{
    Save processor registers;
    Save the current task's stack pointer into the current task's OS_TCB:
    OSTCBCur->OSTCBStkPtr = Stack pointer;
    OSTaskSwHook();
    OSTCBCur = OSTCBHighRdy;
    OSPrioCur = OSPrioHighRdy;
    Get the stack pointer of the task to resume:
    Stack pointer = OSTCBHighRdy->OSTCBStkPtr;
    Restore all processor registers from the new task's stack;
    Execute a return from interrupt instruction;
}
```

### 参数

无

### 返回值

无

### 注意/警告

- 1. 调用此函数时，中断已被禁用。

### 示例

无

## OSInitHookBegin()

```c
void OSInitHookBegin(void)
```

| 文件 | 调用自 | 代码在 OS_CPU_C.C 中启用的条件 |
| :--- | :--- | :--- |
| OS_CPU_C.C | OSInit() | OS_CPU_HOOKS_EN == 1 |

此函数由 OSInit() 在 OSInit() 的开头调用。此函数允许你作为 OSInit() 的一部分执行 CPU（或其他）初始化。例如，你可以从 OSInitHookBegin() 初始化 I/O 设备。该函数将初始化封装为移植的一部分。换句话说，它防止要求 µC/OS-II 的用户了解任何有关此类额外初始化的信息。

### 参数

无

### 返回值

无

### 注意/警告

无

### 示例

无

## OSInitHookEnd()

```c
void OSInitHookEnd(void)
```

| 文件 | 调用自 | 代码在 OS_CPU_C.C 中启用的条件 |
|---|---|---|
| OS_CPU_C.C | OSInit() | OS_CPU_HOOKS_EN == 1 |

此函数由 OSInit() 在 OSInit() 的末尾调用。此函数允许你作为 OSInit() 的一部分执行 CPU（或其他）初始化。例如，你可以从 OSInitHookEnd() 初始化 I/O 设备。该函数将初始化封装为移植的一部分。因此，µC/OS-II 的用户不需要了解任何有关此类额外初始化的信息。

### 参数

无

### 返回值

无

### 注意/警告

无

### 示例

无

## OSIntCtxSw()

```c
void OSIntCtxSw(void)
```

| 文件 | 调用自 | |
| --- | --- | --- |
| OS_CPU_A.ASM | OSIntExit() | 始终需要 |

当 OSIntExit() 确定由于 ISR 必须执行更高优先级任务时，将从 OSIntExit() 调用此函数。此函数的伪代码为

```c
void OSIntCtxSw(void)
{
    OSTaskSwHook();
    OSTCBCur = OSTCBHighRdy;
    OSPrioCur = OSPrioHighRdy;
    Get the stack pointer of the task to resume:
        Stack pointer = OSTCBHighRdy->OSTCBStkPtr;
    Restore all processor registers from the new task's stack;
    Execute a return from interrupt instruction;
}
```

### 参数

无

### 返回值

无

### 注意/警告

1. 调用此函数时，中断已被禁用。

### 示例

无

## OSStartHighRdy()

```c
void OSStartHighRdy(void)
```

| 文件 | 调用自 | |
|---|---|---|
| OS_CPU_A.ASM | OSStart() | 始终需要 |

此函数由 OSStart() 调用，以启动你在调用 OSStart() 之前创建的最高优先级任务。此函数的伪代码为

```c
void OSStartHighRdy(void)
{
    OSTaskSwHook();
    OSRunning = TRUE;
    Get the stack pointer of the task to resume:
        Stack pointer = OSTCBHighRdy->OSTCBStkPtr;
    Restore all processor registers from the new task's stack;
    Execute a return from interrupt instruction;
}
```

### 参数

无

### 返回值

无

### 注意/警告

- 1. 调用此函数时，中断已被禁用。

### 示例

无

## OSTaskCreateHook()

```c
void OSTaskCreateHook(OS_TCB *ptcb)
```

| 文件 | 调用自 | 代码在 OS_CPU_C.C 中启用的条件 |
| :--- | :--- | :--- |
| OS_CPU_C.C | OSTaskCreate() 和 OSTaskCreateExt() | OS_CPU_HOOKS_EN == 1 |

每当创建任务时，在分配和初始化 TCB 之后以及初始化任务堆栈帧之后，都会调用此函数。OSTaskCreateHook() 允许你使用自己的功能扩展任务创建函数的功能。例如，你可以初始化并存储浮点寄存器、MMU 寄存器或任何可与任务关联的内容的内容。通常，你将此类附加信息存储在应用程序分配的内存中。你应该注意，OSTaskCreateHook() 会在另一个名为 OSTCBInitHook() 的钩子函数之后立即调用。换句话说，这两个函数都可用于初始化 TCB。但是，你应当使用 OSTCBInitHook() 处理与 TCB 相关的项目，使用 OSTaskCreateHook() 处理其他与任务相关的项目。你还可以使用 OSTaskCreateHook() 触发示波器或逻辑分析仪，或设置断点。

### 参数

ptcb 是指向所创建任务的 TCB 的指针。

### 返回值

无

### 注意/警告

- 1. 调用此函数时，中断已启用。因此，你可能需要调用 OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL() 来保护 OSTaskCreateHook() 内部的关键部分。

### 示例

此示例假设你已使用 OSTaskCreateExt() 创建了一个任务，因为该函数期望任务的 OS_TCB 中的 .OSTCBExtPtr 字段包含指向浮点寄存器存储的指针。

```c
void OSTaskCreateHook(OS_TCB *ptcb)
{
    if (ptcb->OSTCBExtPtr != (void *)0) {
        /* Save contents of floating-point registers in .. */
        /* .. the TCB extension */
    }
}
```





## OSTaskDelHook()

```
void OSTaskDelHook(OS_TCB *ptcb)
```

| 文件 | 调用来源 | OS_CPU_C.C 中的代码启用条件 |
|---|---|---|
| OS_CPU_C.C | OSTaskDel() | OS_CPU_HOOKS_EN == 1 |

每当通过调用 OSTaskDel() 删除任务时，都会调用此函数。您可以释放通过任务创建钩子 OSTaskCreateHook() 分配的内存。OSTaskDelHook() 在 TCB 从 TCB 链中移除之前被调用。您也可以使用 OSTaskCreateHook() 来触发示波器或逻辑分析仪，或设置断点。

### 参数

ptcb 是指向要删除的任务的 TCB 的指针。

### 返回值

无

### 注意/警告

- 1. 调用此函数时，中断被禁用。因此，应将此函数中的代码保持最小，因为它直接影响中断延迟。

### 示例

```
void OSTaskDelHook (OS_TCB *ptcb)
{
/* Output signal to trigger an oscilloscope */
}
```

## OSTaskIdleHook()

```
void OSTaskIdleHook(void)
```

| 文件 | 调用来源 | OS_CPU_C.C 中的代码启用条件 |
| :--- | :--- | :--- |
| OS_CPU_C.C | OS_TaskIdle() | OS_CPU_HOOKS_EN == 1 |

当没有其他更高优先级的任务准备运行时，空闲任务 [OS_TaskIdle()] 会调用此函数。OSTaskIdleHook() 可用于在电池供电产品中强制 CPU 进入低功耗模式，以在没有任务需要服务时节省能量。

### 参数

无

### 返回值

无

### 注意/警告

- 1. 调用 OSTaskIdleHook() 时，中断已启用。

### 示例

```
void OSTaskIdleHook (void)
{
    /* Put the CPU in low power mode. */
}
```

## OSTaskStatHook()

void OSTaskStatHook(void)

| 文件 | 调用来源 | OS_CPU_C.C 中的代码启用条件 |
|---|---|---|
| OS_CPU_C.C | OS_TaskStat() | OS_CPU_HOOKS_EN == 1 |

µC/OS-II 的统计任务每秒调用一次此函数。OSTaskStatHook() 允许您添加自己的统计信息。

### 参数

无

### 返回值

无

### 注意/警告

- 1. 统计任务在调用 OSStart() 后约五秒开始执行。注意，如果 OS_TASK_STAT_EN 或 OS_TASK_CREATE_EXT_EN 设置为 0，则不会调用此函数。

### 示例

```
void OSTaskStatHook (void)
{
    /* Compute the total execution time of all the tasks   */
    /* Compute the percentage of execution of each task   */
}
```

## OSTaskStkInit()

```
OS_STK *OSTaskStkInit(void (*task)(void *pd),
void *pdata,
OS_STK *ptos,
INT16U opt);
```

| 文件 | 调用来源 | |
| :--- | :--- | :--- |
| OS_CPU_C.C | OSTaskCreate() 或 OSTaskCreateExt() | 始终需要 |

此函数由 OSTaskCreate() 或 OSTaskCreateExt() 调用，用于初始化任务的堆栈帧。一般来说，堆栈帧被构建得仿佛刚刚发生中断且所有 CPU 寄存器均已保存到其中。此函数的伪代码如下

```
OS_STK *OSTaskStkInit (void (*task)(void *pd),
void *pdata,
OS_STK *ptos,
INT16U opt);
{
Simulate call to function with an argument (i.e. pdata);
Simulate ISR vector;
Setup stack frame to contain desired initial values of all registers;
Return new top-of-stack pointer to caller;
}
```

### 参数

- **task**：指向任务代码的指针（即，您要声明为任务的函数的地址）。
- **pdata**：指向用户提供的数据区域的指针，该数据区域在任务首次执行时传递给任务。有时，编译器会将 pdata 传递到寄存器中，而其他编译器会将 pdata 传递到堆栈上。您需要查阅编译器文档以了解实际使用的方法。
- **ptos**：指向堆栈顶部的指针。假设 ptos 指向任务堆栈上的空闲条目。如果 OS_STK_GROWTH 设置为 1，则 ptos 包含堆栈的 **最高** 有效地址。同样，如果 OS_STK_GROWTH 设置为 0，ptos 包含堆栈的 **最低** 有效地址。
- **opt**：指定可用于更改 OSTaskStkInit() 行为的选项。有关 OS_TASK_OPT_???，请参见 uCOS_II.H。

### 返回值

指向新堆栈顶部的指针。

### 注意/警告

- 1. 调用此函数时，中断已启用。

### 示例

无

## OSTaskSwHook()

void OSTaskSwHook(void)

| 文件 | 调用来源 | OS_CPU_C.C 中的代码启用条件 |
|---|---|---|
| OS_CPU_C.C | OSCtxSw() 和 OSIntCtxSw() | OS_CPU_HOOKS_EN == 1 |

每次执行上下文切换时，都会调用此函数。全局变量 OSTCBHighRdy 指向获得 CPU 的任务的 TCB，OSTCBCur 指向被切换出的任务的 TCB。OSTaskSwHook() 在保存任务寄存器之后，以及将堆栈指针保存到当前任务的 TCB 中之后被调用。您可以使用此函数来保存/恢复浮点寄存器或 MMU 寄存器的内容，跟踪任务执行时间以及任务被切换入的次数，等等。OSTaskSwHook() 也由 OSStartHighRdy() 调用。因此，您需要在 OSTaskSwHook() 中验证标志 OSRunning，以免在任务被切换出时执行任何操作（请参见示例）。

### 参数

无

### 返回值

无

### 注意/警告

- 1. 调用此函数时，中断被禁用。因此，应将此函数中的代码保持最小，因为它直接影响中断延迟。

### 示例

```
void OSTaskSwHook (void)
{
   if (OSRunning == TRUE) {
      /* Save floating-point registers in current task's TCB ext. */
   }
   /* Restore floating-point registers from new task's TCB ext. */
}
```

## OSTCBInitHook()

```
void OSTCBInitHook(OS_TCB *ptcb)
```

| 文件 | 调用来源 | OS_CPU_C.C 中的代码启用条件 |
|---|---|---|
| OS_CPU_C.C | OS_TCBInit() | OS_CPU_HOOKS_EN == 1 |

每次创建任务时，在分配和初始化 TCB 之后以及初始化任务堆栈帧时，都会调用此函数。OSTCBInitHook() 允许您使用自己的功能扩展 TCB 创建函数的功能。例如，您可以初始化并存储浮点寄存器、MMU 寄存器或任何可与任务关联的内容的内容。通常，您将此附加信息存储在应用程序分配的内存中。应注意，OSTCBInitHook() 在 OSTaskCreateHook() 之前立即被调用。换句话说，这两个函数均可用于初始化 TCB。但是，您应使用 OSTCBInitHook() 处理与 TCB 相关的项目，并使用 OSTaskCreateHook() 处理其他与任务相关的项目。

### 参数

ptcb 是指向所创建任务的 TCB 的指针。

### 返回值

无

### 注意/警告

- 1. 调用此函数时，中断已启用。因此，您可能需要在 OSTCBInitHook() 内部调用 OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL() 来保护关键代码段。

### 示例

此示例假设您已使用 OSTaskCreateExt() 创建了一个任务，因为该函数期望任务的 OS_TCB 中的 .OSTCBExtPtr 字段包含指向浮点寄存器存储区的指针。

```
void OSTCBInitHook (OS_TCB *ptcb)
{
    if (ptcb->OSTCBExtPtr != (void *)0) {
    /* Save contents of floating-point registers in .. */
    /* .. the TCB extension */
    }
}
```

## OSTickISR()

void OSTickISR(void)

| 文件 | 调用来源 | |
|---|---|---|
| OS_CPU_A.ASM | 时钟中断 | 始终需要 |

当发生时钟中断时，CPU 需要向量到此 ISR。ISR 的伪代码如下

```
void OSTickISR (void)
{
   Save processor registers;
   Call OSIntEnter() or increment OSIntNesting;
   if (OSIntNesting == 1) {
      OSTCBCur->OSTCBStkPtr = Stack Pointer;
   }
   Clear interrupting device;
   Re-enable interrupts (optional);
   OSTimeTick();
   OSIntExit();
   Restore processor registers;
   Execute a return from interrupt instruction;
}
```

### 参数

无

### 返回值

无

### 注意/警告

- 1. 导致调用 OSTickISR() 的中断设备通常应设置为每 10 到 100 ms 产生一次中断。
- 2. 某些编译器允许您直接在 C 中创建 ISR，因此您可以将此函数放在 OS_CPU_C.C 中。在某些情况下，编译器还要求您以不同方式声明此函数的原型。在这种情况下，您可以在 INCLUDES.H 中定义 #define 常量 OS_ISR_PROTO_EXT，这允许您以不同方式声明 OSTickISR()。换句话说，您不必强制使用 void OSTickISR(void) 原型。

### 示例

无





## OSTimeTickHook()

```
void OSTimeTickHook(void)
```

| File | Called from | Code enabled in OS_CPU_C.C if |
|---|---|---|
| OS_CPU_C.C | OSTimeTick() | OS_CPU_HOOKS_EN == 1 |

此函数由 OSTimeTick() 调用，而 OSTimeTick() 在每次时钟滴答发生时被调用。OSTimeTickHook() 在进入 OSTimeTick() 时立即被调用，并允许在您的应用程序中执行时间关键代码。您也可以使用此函数为调试触发示波器、触发逻辑分析仪，或为仿真器建立断点。

### 参数

无

### 返回值

无

### 注意/警告

- 1. OSTimeTick() 通常由 ISR 调用，因此滴答 ISR 的执行时间会因您在此函数中提供的代码而增加。调用 OSTimeTickHook() 时，中断可能启用也可能未启用，这取决于处理器移植的实现方式。如果中断被禁用，此函数会影响中断延迟。

### 示例

```
void OSTimeTickHook (void)
{
    /* Trigger an oscilloscope */
}
```

# 80x86 移植

### 实模式、带模拟浮点支持的大内存模型

本章描述了如何将 µC/OS-II 移植到在实模式、大内存模型下运行的 Intel 80x86 系列处理器，适用于 Borland C++ v4.51 工具。此移植假设您的应用程序不执行任何浮点运算，或者，如果执行，则使用 Borland 浮点仿真库。换句话说，我假设您将此移植用于仅依赖整数运算的嵌入式 80186、80286、80386，甚至普通 8086 类处理器。此移植也可以调整（即更改）以运行普通 8086 处理器，但要求您将 PUSHA/POPA 指令的使用替换为适当数量的 PUSH/POP 指令。

Intel 80x86 系列包括 80186、80286、80386、80486、Pentiums™（所有型号）和 Celeron，以及来自 AMD、NEC（V 系列）和其他厂商的大多数 80x86 处理器。每年有数以百万计的 80x86 CPU 被售出。其中大多数最终用于台式计算机，但越来越多的处理器正在进入嵌入式系统。预计到 2005 年，我们将看到 10GHz 处理器。

大多数支持在实模式下运行的 80x86 处理器的 C 编译器都提供不同的内存模型，每种模型适用于不同的程序和数据大小。每种模型使用内存的方式不同。大内存模型允许您的应用程序（代码和数据）位于 1MB 内存空间中。此模型中的指针需要 32 位，尽管它们只寻址高达 1MB。下一节将说明为什么此模型中的 32 位指针只能寻址 20 位的内存。

图 14.1 显示了在实模式下运行的 80x86 处理器的编程模型。所有寄存器均为 16 位宽，并且在上下文切换期间都需要保存。如所见，没有浮点寄存器，因为这些寄存器由 Borland 编译器库使用整数寄存器进行模拟。

80x86 提供了一种巧妙的机制，可使用其 16 位寄存器访问高达 1MB 的内存。内存寻址依赖于使用段寄存器和偏移寄存器。物理地址计算是通过将段寄存器左移四位（即乘以 16）并加上其他五个寄存器之一（BP、SP、SI、DI 或 IP）来完成的。结果是一个 20 位地址，可访问高达 1MB 的内存。图 14.2 显示了寄存器如何组合。每个段指向一个称为段落（paragraph）的 16 个内存位置的块。16 位段寄存器可以指向 65,536 个不同的 16 字节段落中的任何一个，因此可以寻址 1,048,576 字节。由于偏移量也是 16 位，单个代码段不能超过 64KB。然而，在实践中，程序由许多较小的段组成。

### 图 14.1 80x86 实模式寄存器模型。

![](img/48effe1f78ef38c2e815fdb3029fd137_367_0.png)

### 图 14.2 使用段寄存器和偏移寄存器进行寻址。

![](img/48effe1f78ef38c2e815fdb3029fd137_367_1.png)

代码段寄存器（CS）指向当前执行程序的基址。堆栈段寄存器（SS）指向堆栈的基址。数据段寄存器（DS）指向一个数据区域的基址。附加段寄存器（ES）指向可存储数据的另一个区域的基址。每次 CPU 需要生成内存地址时，会自动选择一个段寄存器，并将其内容与偏移寄存器相加。在文献中，常用段:偏移表示法来引用内存位置。例如，1000:00FF 表示物理内存位置 0x100FF。

### 14.00 开发工具

我使用 Borland C/C++ v4.51 编译器，连同 Borland Turbo Assembler，来移植和测试 80x86 移植版。此编译器生成可重入代码，并提供可插入 C 代码的内联汇编语言指令。编译器附带一个浮点仿真库，用于模拟配备浮点硬件的 80x86 处理器上发现的浮点硬件。编译后，代码在 PC 上执行。我在运行 Microsoft Windows 2000 操作系统的 300MHz Pentium-II 计算机上测试了代码。事实上，我将编译器配置为生成 DOS 可执行文件，并在 DOS 窗口中运行。

我曾考虑更换编译器，因为一些读者抱怨他们再也找不到 Borland 工具，这使得构建本书中提供的示例代码变得更加困难。结果发现，Borland 提供一种类似的编译器和汇编器，可编译示例代码，价格仅为 70 美元（约 2002 年）。Borland 称其为适用于 DOS 的 Turbo C++ Suite，您可以访问 Borland 网站 www.Borland.com 并按照链接订购此产品的副本。

您还可以从 Paradigm (www.DevTools.com) 获取专业的 80x86 级工具，这些工具不仅包含与 Borland 兼容的编译器和汇编器，还包含一个 IDE、一个允许您为嵌入式系统部署定位代码的实用程序、一个源级调试器等。Paradigm 将其软件包称为 Paradigm C++ Professional Real。

最后，您还可以将本章提供的移植版调整为其他 80x86 编译器，只要它们生成实模式代码。如果您使用不同的开发环境，很可能需要更改一些编译器选项和汇编器指令。

表 14.1 显示了在命令行上提供的 Borland C/C++ 编译器 v4.51 选项（即标志）。这些设置用于编译移植版，以及第 1 章中提供的示例代码。

| 选项（即设置） | 描述 |
| :--- | :--- |
| -l | 生成 80186 代码 |
| -B | 编译并调用汇编器 |
| -c | 编译为 .OBJ |
| -G | 选择速度优先代码 |
| -I | 编译器包含文件路径为 C:\BC45\INCLUDE |
| -k- | 标准堆栈帧 |
| -L | 编译器库路径为 C:\BC45\LIB |
| -m1 | 大内存模型 |
| -N- | 不检查堆栈溢出 |
| -n..\obj | 放置目标文件的路径为 ..\OBJ |
| -O | 优化跳转 |
| -Ob | 死代码消除 |
| -Oe | 全局寄存器分配 |
| -Og | 全局优化 |
| -Oi | 内联展开常见内部函数 |
| -Ol | 循环优化 |
| -Om | 不变代码外提 |
| -Op | 副本传播 |
| -Ov | 归纳变量 |
| -v | 启用源代码调试 |
| -vi | 启用内联展开 |
| -wpro | 错误报告：调用没有原型的函数 |
| -Z | 抑制冗余加载 |

表 14.2 显示了在命令行上提供的 Borland Turbo Assembler v4.0 选项（即标志）。这些设置用于汇编移植版的 OS_CPU_A.ASM。

| 选项（即设置） | 描述 |
|---|---|
| /MX | 全局区分大小写 |
| /ZI | 完整调试信息 |
| /O | 生成覆盖代码 |

### 14.01 目录和文件

随附光盘中提供的安装程序将 Intel 80x86（实模式、大内存模型）的移植版安装到您的硬盘上。移植版位于 \SOFTWARE\uCOS-II\Ix86L\BC45 目录下。目录名称代表 Intel 80x86 实模式、大内存模型，并位于 Borland C++ v4.5x 目录中。移植版的源代码位于以下文件中：OS_CPU.H、OS_CPU_C.C 和 OS_CPU_A.ASM。





## 14.02 INCLUDES.H

INCLUDES.H 是一个主包含文件，位于所有 .c 文件的开头。INCLUDES.H 允许你的项目中的每个 .c 文件在编写时无需关心实际需要哪个头文件。使用主包含文件的唯一缺点是，INCLUDES.H 可能包含与正在编译的实际 .c 文件无关的头文件，并且编译过程可能需要更长时间。这些不便之处通过代码可移植性得以弥补。你可以编辑 INCLUDES.H 以添加自己的头文件，但你的头文件应添加到列表末尾。清单 14.1 显示了 80x86 移植版的 INCLUDES.H 内容。

INCLUDES.H 实际上并不是移植版的一部分，但在此处描述是因为编译移植版文件需要它。

### 清单 14.1 INCLUDES.H.

```
#include <stdio.h>
#include <string.h>
#include <ctype.h>
#include <stdlib.h>
#include <conio.h>
#include <dos.h>
#include <math.h>
#include <setjmp.h>

#include "os_cpu.h"
#include "os_cfg.h"
#include "ucos_ii.h"
#include "pc.h"
```

## 14.03 OS_CPU.H

OS_CPU.H 包含与处理器和实现相关的 #define 常量、宏和 typedef。80x86 移植版的 OS_CPU.H 如清单 14.2 所示。

OS_CPU_GLOBALS 和 OS_CPU_EXT 允许你声明特定于此移植版的全局变量（稍后描述）。

### 清单 14.2 OS_CPU.H.

```
#ifdef OS_CPU_GLOBALS
#define OS_CPU_EXT
#else
#define OS_CPU_EXT extern
#endif

typedef unsigned char   BOOLEAN;                               (1)
typedef unsigned char   INT8U;
typedef signed   char   INT8S;
typedef unsigned int    INT16U;
typedef signed   int    INT16S;
typedef unsigned long   INT32U;
typedef signed   long   INT32S;
typedef float           FP32;                                   (2)
typedef double          FP64;

typedef unsigned int    OS_STK;                                 (3)
typedef unsigned short  OS_CPU_SR;                              (4)

#define BYTE            INT8S                                   (5)
#define UBYTE           INT8U
#define WORD            INT16S
#define UWORD           INT16U
#define LONG            INT32S
#define ULONG           INT32U
```

### 14.03.01 OS_CPU.H, 数据类型

L14.2(1) 如果你查阅 Borland 编译器文档，会发现 int 是 16 位，long 是 32 位。

L14.2(2) 即使 µC/OS-II 不使用浮点数，仍然包含了浮点数据类型。

L14.2(3) 对于以实模式运行的 80x86 处理器，栈项宽度为 16 位；因此，OS_STK 按此声明。所有任务栈都必须使用 OS_STK 作为数据类型来声明。

L14.2(4) 对于以实模式运行的 80x86 处理器，状态寄存器（也称为处理器标志）宽度为 16 位。OS_CPU_SR 数据类型仅在 OS_CRITICAL_METHOD 设置为 3 时使用，而此移植版并未设置为 3。我仍然包含了 OS_CPU_SR 数据类型，以防你使用不同的编译器并需要使用 OS_CRITICAL_METHOD #3。

L14.2(5) 我还包含了数据类型，以便与旧版 µC/OS v1.xx 应用程序保持向后兼容。如果你没有使用 µC/OS v1.xx 编写的任何应用程序，则不需要这些类型（你可以简单地删除这些行）。

### 14.03.02 OS_CPU.H, OS_ENTER_CRITICAL(), 和 OS_EXIT_CRITICAL()

### 清单 14.2 OS_CPU.H (Continued)

```
#define OS_CRITICAL_METHOD 2 (6)

#if OS_CRITICAL_METHOD == 1
#define OS_ENTER_CRITICAL() asm CLI (7)
#define OS_EXIT_CRITICAL() asm STI
#endif

#if OS_CRITICAL_METHOD == 2
#define OS_ENTER_CRITICAL() asm {PUSHF; CLI} (8)
#define OS_EXIT_CRITICAL() asm POPF
#endif

#if OS_CRITICAL_METHOD == 3
#define OS_ENTER_CRITICAL() (cpu_sr = OSCPUSaveSR()) (9)
#define OS_EXIT_CRITICAL() (OSCPURestoreSR(cpu_sr))
#endif

#if OS_CRITICAL_METHOD == 3 (10)
OS_CPU_SR OSCPUSaveSR(void);
void OSCPURestoreSR(OS_CPU_SR cpu_sr);
#endif
```

L14.2(6) 与所有实时内核一样，µC/OS-II 需要禁用中断以访问代码的关键部分，并在完成后重新启用中断。由于 Borland 编译器支持内联汇编语言，因此指定禁用和启用中断的指令非常简单。µC/OS-II 定义了两个宏来禁用和启用中断，分别是 OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL()。我实际上允许你使用三种方法之一来禁用和启用中断。对于此移植版，首选的是第二种方法，因为它直接由编译器支持。

### OS_CRITICAL_METHOD == 1

L14.2(7) 实现这两个宏的第一种也是最简单的方法是，为 OS_ENTER_CRITICAL() 调用处理器禁用中断指令（CLI），为 OS_EXIT_CRITICAL() 调用启用中断指令（STI）。

### OS_CRITICAL_METHOD == 2

L14.2(8) 实现 OS_ENTER_CRITICAL() 的第二种方法是将中断禁用状态保存到栈中，然后禁用中断。在 80x86 上，通过执行 PUSHF 指令，随后执行 CLI 指令来完成此操作。OS_EXIT_CRITICAL() 只需执行 POPF 指令即可恢复处理器 SW 寄存器的原始内容。

### OS_CRITICAL_METHOD == 3

L14.2(9) 实现 OS_ENTER_CRITICAL() 的第三种方法是编写一个函数，将 CPU 的状态寄存器保存在一个变量中。OS_EXIT_CRITICAL() 调用另一个函数，从变量中恢复状态寄存器。我没有在移植版中包含此代码，但如果你熟悉汇编语言，应该能够轻松编写此代码。

L14.2(10) 我建议你调用 OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL() 中预期的函数，分别是 OSCPUSaveSR() 和 OSCPURestoreSR()。你将在 OS_CPU_A.ASM 中声明这两个函数的代码。

### 14.03.03 OS_CPU.H, 栈增长

L14.2(11) 80x86 处理器上的栈从高内存向低内存增长，这意味着 OS_STK_GROWTH 必须设置为 1。

### 清单 14.2 OS_CPU.H (Continued)

```
#define OS_STK_GROWTH 1
```

### 14.03.04 OS_CPU.H, OS_TASK_SW()

### 清单 14.2 OS_CPU.H (Continued)

```
#define uCOS 0x80

#define OS_TASK_SW() asm INT uCOS
```

L14.2(12) 我在 PC 上测试了代码，并决定使用中断号 128（0x80），因为我发现它是可用的。实际上，原始 PC 使用中断 0x80 到 0xF0 供 BASIC 解释器使用。如今，几乎没有 PC 自带 BASIC 解释器，因此使用这些向量应该是安全的。可选地，你也可以使用向量 0x4B 到 0x5B、0x5D 到 0x66 或 0x68 到 0x6F。如果你在嵌入式处理器（例如 80186）上使用此移植版，你在选择向量时可能不受如此限制。

L14.2(13) 要切换上下文，OS_TASK_SW() 需要模拟一个中断。80x86 提供 256 个软件中断来完成此操作。中断服务例程（ISR）（也称为异常处理程序）必须向汇编语言函数 OSCtxSw()（参见 OS_CPU_A.ASM）传递控制。因此，我们需要确保向量 0x80 处的指针指向 OSCtxSw()。

### 14.03.05 OS_CPU.H, 时钟频率

RTOS 的时钟频率通常应设置在 10 到 100Hz 之间。将时钟频率设置为整数始终是可取的（但不是必须的）。不幸的是，在 PC 上，默认时钟频率为 18.20648Hz，这不算是一个整齐的数字。对于此移植版，我决定将 PC 的时钟频率从标准的 18.20648Hz 更改为 200Hz（即，每次时钟中断间隔 5ms）。这样做有三个原因：

- 1. 200Hz 正好几乎是 18.20648Hz 的 11 倍。该移植版需要每 11 个时钟中断一次链接到 DOS。在 DOS 中，时钟处理程序负责一些预计每 54.93ms 发生一次的系统维护。

- 2. 对于时间延迟和超时，具有 5.00ms 的时间分辨率很有用。如果你在 80386 PC 上运行示例代码，可能会发现 200Hz 时钟频率的开销不可接受。然而，在当今快速的奔腾级处理器上，200Hz 时钟频率不太可能成为问题。

- 3. 即使可以将 PC 上的时钟频率更改为正好 20Hz 甚至 100Hz，也很难在正好 18.20648Hz 时链接到 DOS 时钟处理程序。这就是为什么我选择了一个精确的倍数，因此不得不选择 200Hz。当然，我也可以使用 22 作为倍数，从而得到 400Hz（2.5ms）。在快速 PC 上，你应该可以毫无问题地以此时钟频率或更快的速度运行。

### 清单 14.2 OS_CPU.H (Continued)

```
OS_CPU_EXT INT8U OSTickDOSCtr;
```

L14.2(14) 此语句声明一个 8 位变量（OSTickDOSCtr），用于跟踪时钟中断被调用的次数。每第 11 次时，会调用 DOS 时钟处理程序。OSTickDOSCtr 在 OS_CPU_A.ASM 中使用，且仅适用于 PC 环境。如果你围绕非 PC 架构设计嵌入式系统，你很可能不会使用此方案，因为你会在一开始就将时钟频率设置为适当的值。

### 14.03.06 OS_CPU.H, 浮点仿真

如前所述，Borland 编译器提供浮点仿真库。但是，此库是不可重入的。

### 清单 14.2 OS_CPU.H (Continued)

```
void OSTaskStkInit_FPE_x86(OS_STK **pptos, OS_STK **ppbos, INT32U *psize);
```

L14.2(15) 添加了一个函数，允许你预先对任务的栈进行条件设置，以使 Borland 库认为它只有一个任务，从而使库可重入。此函数将在第 14.04.02 节“OSTaskStkInit_FPE_x86()”中讨论。

## 14.04 OS_CPU_C.C

µC/OS-II 移植版要求你编写十个相当简单的 C 函数：

```
OSTaskStkInit() OSTaskStatHook()
OSTaskCreateHook() OSTimeTickHook()
OSTaskDelHook() OSInitHookBegin()
OSTaskSwHook() OSInitHookEnd()
OSTaskIdleHook() OSTCBInitHook()
```

µC/OS-II 只要求 OSTaskStkInit()。其他九个函数必须声明，但不需要包含任何代码。对于此移植版，我确实就是这样做了。#define 常量 OS_CPU_HOOKS_EN（参见 OS_CFG.H）应设置为 1。





## 14.04.01 OSTaskStkInit()

此函数由 OSTaskCreate() 和 OSTaskCreateExt() 调用，用于初始化任务的栈帧，使其看起来就像刚刚发生过中断，并且所有处理器寄存器都已压入栈中。图 14.3 显示了 OSTaskStkInit() 将放置在正在创建的任务栈上的内容。请注意，该图显示的不是调用 OSTaskStkInit() 的代码的栈帧，而是正在创建的任务的栈帧。

### 图 14.3 通过栈传递 pdata 的栈帧初始化

![](img/48effe1f78ef38c2e815fdb3029fd137_375_0.png)

创建任务时，您将任务的起始地址（task）、一个指针（pdata）、任务的栈顶（ptos）以及任务的优先级（prio）传递给 OSTaskCreate() 或 OSTaskCreateExt()。OSTaskCreateExt() 需要额外的参数，但在讨论 OSTaskStkInit() 时这些参数无关紧要。要正确初始化栈帧，OSTaskStkInit()（清单 14.3）只需要前面提到的前三个参数（即 task、pdata 和 ptos）。

### 清单 14.3 OS_CPU_C.C，OSTaskStkInit()。

```c
OS_STK *OSTaskStkInit (void (*task)(void *pd),
               void *pdata,
               OS_STK *ptos,
               INT16U opt)
{
    INT16U *stk;


    opt = opt;
    stk = (INT16U *)ptos;                                           (1)
    *stk-- = (INT16U)FP_SEG(pdata);                                 (2)
    *stk-- = (INT16U)FP_OFF(pdata);
    *stk-- = (INT16U)FP_SEG(task);                                  (3)
    *stk-- = (INT16U)FP_OFF(task);
    *stk-- = (INT16U)0x0202;                                        (4)
    *stk-- = (INT16U)FP_SEG(task);
    *stk-- = (INT16U)FP_OFF(task);
    *stk-- = (INT16U)0xAAAA;                                        (5)
    *stk-- = (INT16U)0xCCCC;
    *stk-- = (INT16U)0xDDDD;
    *stk-- = (INT16U)0xBBBB;
    *stk-- = (INT16U)0x0000;
    *stk-- = (INT16U)0x1111;
    *stk-- = (INT16U)0x2222;
    *stk-- = (INT16U)0x3333;
    *stk-- = (INT16U)0x4444;
    *stk = _DS;                                                     (6)
    return ((OS_STK *)stk);                                         (7)
}
```

- L14.3(1) OSTaskStkInit() 创建并初始化一个指向 16 位元素的局部指针，因为在 80x86 上栈条目宽度为 16 位。请注意，µC/OS-II 要求指针 ptos 指向一个空栈条目。

- L14.3(2) Borland C 编译器通过栈而不是寄存器传递参数 pdata。因此，pdata 按所示顺序与偏移寄存器和段一起放置在栈帧上。

- L14.3(3) 您的任务地址随后被放置在栈上。理论上，此地址应为任务的返回地址。但是，在 µC/OS-II 中，任务绝不能返回，因此此处放置的内容并不关键。

- L14.3(4) 状态字（SW）和任务地址被放置在栈上，以模拟处理器响应中断时的行为。SW 寄存器初始化为 0x0202，这允许任务在启动时启用中断。事实上，您可以通过将 SW 强制设置为 0x0002 来以中断禁用状态启动所有任务。µC/OS-II 不包含选项来为某些任务在启动时选择性启用中断，而为其他任务在启动时禁用中断。换句话说，要么所有任务在启动时禁用中断，要么所有任务在启动时启用中断。但是，您可以通过为使用 OSTaskCreateExt() 创建的任务传递 pdata 或 opt 参数来指定任务所需的中断启动状态，从而克服这一限制。但是，后者当前未实现。如果您选择禁用中断，则每个任务在执行时都需要启用中断。在这种情况下，您还必须修改 OS_TaskIdle() 和 OS_TaskStat() 的代码，以在这些函数中启用中断。如果不这样做，您的应用程序将崩溃！因此，我建议您保持 SW 初始化为 0x0202，并在任务启动时启用中断。

- L14.3(5) 剩余寄存器被放置在栈上，以模拟 PUSHA、PUSH ES 和 PUSH DS 指令，这些指令被假定位于每个 ISR 的开头。请注意，AX、BX、CX、DX、SP、BP、SI 和 DI 寄存器的放置顺序是为了满足 PUSHA 指令的顺序。如果您将此代码移植到“普通” 8086 处理器上，您可能希望模拟 PUSHA 指令或将寄存器按更整齐的顺序放置。您还应注意，每个寄存器都有一个唯一的值，而不是全零，这对于调试很有用。

- L14.3(6) 此外，Borland 编译器支持伪寄存器（即，_DS 关键字通知编译器获取 DS 寄存器的值），在此情况下用于将 DS 寄存器的当前值复制到模拟栈帧中。

- L14.3(7) 任务完成后，OSTaskStkInit() 返回新栈顶的地址。OSTaskCreate() 或 OSTaskCreateExt() 获取此地址并将其保存在任务的 OS_TCB 中。

## 14.04.02 OSTaskStkInit_FPE_x86()

启用浮点仿真时（请参阅 Borland 文档），由 Borland 编译的程序的栈组织如图 14.3 所示。编译器假设应用程序在单线程（即任务）环境中运行。

### 图 14.4 Borland 浮点仿真栈。

![](img/48effe1f78ef38c2e815fdb3029fd137_378_0.png)

Borland C 浮点仿真（FPE）库假设从 SS:0x0000 开始的约 300 字节被保留用于存储浮点仿真变量。据我所知，此信息仅适用于大内存模型。为了适应此功能，必须在调用 OSTaskCreate() 或 OSTaskCreateExt() 之前调用特殊函数 [OSTaskStkInit_FPE_x86()]，以便正确初始化每个需要执行浮点操作的任务的栈帧。此函数适用于 Borland v3.x 和 v4.5x 编译器，因此 OSTaskStkInit_FPE_x86() 很可能未包含在使用其他编译器的移植中。

浮点仿真库将其数据存储在与当前 SS 寄存器值相关的保留空间中，假设从 SS 开始向上（从 SS:0x0000 向上）的某些空间被保留用于浮点操作。

µC/OS-II 的任务栈通常按所示方式静态分配：

```c
OS_STK Task1Stk[TASK_STK_SIZE]; /* stack table for task 1 */
OS_STK Task2Stk[TASK_STK_SIZE]; /* stack table for task 2 */
```

当 µC/OS-II 创建任务时，栈的最高表地址按所示方式传递给 OSTaskCreate()（或 OSTaskCreateExt()）：

```c
OSTaskCreate(Task1, (void*)0, &Task1Stk[TASK_STK_SIZE-1], prio1);
OSTaskCreate(Task2, (void*)0, &Task2Stk[TASK_STK_SIZE-1], prio2);
```

Task1() 的栈起始于 DS:&Task1Stk[TASK_STK_SIZE-1]，而 Task2() 的栈起始于 DS:&Task2Stk[TASK_STK_SIZE-1]。µC/OS-II 执行初始化后，任务的栈顶（TOS）被保存在任务的 OS_TCB 中。

前面代码创建的两个任务的栈如图 14.5 所示。可以看出，两个任务属于同一段，更重要的是，它们共享相同的段基址，因为两个栈都从同一数据段分配。当 µC/OS-II 在上下文切换期间加载任务时，它将 SS 寄存器设置为栈的 DS 寄存器的值。这会导致一个问题，因为两个任务必须共享相同的浮点仿真变量！

### 图 14.5 Borland 浮点仿真栈。

![](img/48effe1f78ef38c2e815fdb3029fd137_379_0.png)

即使我们使用信号量来保护对该区域的访问，数据段的开头也会被浮点仿真库覆盖。使用信号量保护此资源允许独占访问浮点变量，但无法防止数据段被覆盖。即使是单个使用浮点变量的 µC/OS-II 任务也会覆盖数据段！后续系统行为取决于被覆盖的数据，通常数据段覆盖会导致系统崩溃。

当栈从堆分配时，也会出现类似情况，因为我们不知道内存的哪部分正在被覆盖。通常，堆会被损坏，因为浮点仿真库覆盖了堆分配块的头部。

为了修复此问题，需要在创建任务之前调用清单 14.4 中所示的函数 OSTaskStkInit_FPE_x86()。该函数基本上对栈进行归一化，使每个栈都从 SS:0x0000 开始，并且该函数为正在创建的任务保留并正确初始化浮点仿真变量。

### 清单 14.4 OS_CPU_C.c，OSTaskStkInit_FPE_x86()。

```c
void OSTaskStkInit_FPE_x86 (OS_STK **pptos,
                            OS_STK **ppbos,
                            INT32U *psize)
{
    INT32U lin_tos;
    INT32U lin_bos;
}
```




### 清单 14.4 OS_CPU_C.C, OSTaskStkInit_FPE_x86()。（续）

```
INT16U seg;
INT16U off;
INT32U bytes;

seg = FP_SEG(*pptos);
off = FP_OFF(*pptos);
lin_tos = ((INT32U)seg << 4) + (INT32U)off;
bytes = *psize * sizeof(OS_STK);
lin_bos = (lin_tos - bytes + 15) & 0xFFFFFFF0L;

seg = (INT16U)(lin_bos >> 4);
*ppbos = (OS_STK *)MK_FP(seg, 0x0000);
memcpy(*ppbos, MK_FP(SS, 0), 384);
bytes = bytes - 16;
*pptos = (OS_STK *)MK_FP(seg, (INT16U)bytes);
*ppbos = (OS_STK *)MK_FP(seg, 384);
bytes = bytes - 384;
*psize = bytes / sizeof(OS_STK);
}
```

从代码可以看出，您需要向 OSTaskStkInit_FPE_x86() 传递三个参数：

**pptos** 是指向任务栈顶（TOS）指针的指针（指向指针的指针）。任务的 TOS 在创建任务时会传递给 OSTaskCreate() 或 OSTaskCreateExt()。堆栈从数据空间分配，由 DS 寄存器的值和相对于该段寄存器的偏移量组成。因为 OSTaskStkInit_FPE_x86() 会对 TOS 进行规范化，所以会将指向初始 TOS 的指针传递给此函数，以便对其进行修改。

**ppbos** 是指向任务堆栈底部（BOS）指针的指针（指向指针的指针）。任务的 BOS 不会传递给 OSTaskCreate()；但是，它会传递给 OSTaskCreateExt()。换句话说，ppbos 对于 OSTaskCreateExt() 是必需的。此堆栈的底部通常不位于 DS:0000，而是位于 DS 寄存器的某个偏移量处。因为 OSTaskStkInit_FPE_x86() 会对 BOS 进行规范化，所以会将指向初始 BOS 的指针传递给此函数，以便对其进行修改。

**psize** 是指向包含堆栈大小的变量的指针。任务的大小不被 OSTaskCreate() 需要，但 OSTaskCreateExt() 需要大小。因为 OSTaskStkInit_FPE_x86() 为浮点仿真变量预留了存储空间，所以可用堆栈大小实际上会被此函数更改，这就是为什么要传递指向大小的指针的原因。您必须确保向 OSTaskStkInit_FPE_x86() 传递的堆栈足够大，能够容纳浮点仿真变量以及您的应用程序任务预期所需的堆栈空间。

- L14.4(1) OSTaskStkInit_FPE_x86() 首先将 TOS 分解为其段和偏移量分量。
- L14.4(2) 然后我们将 TOS 的地址转换为线性地址。请记住，在 80x86（实模式）中，段乘以 16 并加上偏移量以形成实际内存地址。
- L14.4(3) 然后我们确定堆栈的大小（以字节数计）。请记住，使用 uC/OS-II 时，必须使用 OS_STK 数据类型声明堆栈，该类型可以表示 8 位宽、16 位宽或 32 位宽的堆栈。对于 Borland 编译器，堆栈宽度为 16 位，但使用 C 运算符 sizeof() 始终是更好的选择。
- L14.4(4) 然后通过从 TOS 地址中减去分配给堆栈的字节数来确定 BOS 的线性地址。请注意，我在堆栈底部添加了 15 个字节，并将其与 0xFFFFFFF0L 进行 AND 运算，以便将 BOS 对齐到段边界（即 16 字节边界）。
- L14.4(5) 从 BOS 的线性地址，我们确定 BOS 的新段。
- L14.4(6) 然后创建一个偏移量为 0x0000 的远指针，并将其分配给新的 BOS 指针。
- L14.4(7) 要初始化任务堆栈的浮点仿真变量，我们可以简单地将调用任务堆栈的底部复制到新堆栈中。请注意，调用任务也必须由其堆栈已用浮点仿真变量初始化的任务创建。如果不这样做，可能会导致不可预测的结果。Borland 浮点仿真（FPE）库假设从 SS:0x0000 开始的约 300 个字节被保留用于存放浮点仿真变量。此信息仅适用于“大内存模型”。请注意，我决定复制 384 个字节（0x0180）。结果表明，您不需要复制这么多字节，但我认为添加一点额外空间以备扩展是安全的。因此，您的任务堆栈必须至少有 384 个字节加上任务预期的堆栈需求（当然包括 ISR 嵌套）。请注意，_SS 是一个 Borland 伪寄存器，允许代码获取 CPU 堆栈段寄存器的当前值。此外，我决定使用 ANSI 函数 memcpy()，因为 Borland 很可能对该函数进行了优化。
- L14.4(8) 下一步是确定 TOS 的规范化地址。我们首先需要减去 16 个字节，因为我们将堆栈对齐到页边界。如果我能保证您始终将堆栈对齐到段边界，我就不必这样做了。
- L14.4(9) 新的 TOS 通过使用新段 [在 L14.4(6) 中找到] 和堆栈的新大小（对齐到段边界）来创建远指针而确定。
- L14.4(10) 最后一步是将 BOS 上移 384 个字节，以防 BOS 用于执行堆栈检查 [即，如果您的应用程序调用 OSTaskStkChk()]。
- L14.4(11)
- L14.4(12) 如果您使用堆栈检查，uC/OS-II 需要知道新堆栈的大小。当然，我们不希望从原始堆栈的底部开始堆栈检查，而是从新堆栈的底部开始。

图 14.6 显示了 OSTaskStkInit_FPE_x86() 的操作。请注意，未显示段对齐。

### 图 14.6 由 OSTaskStkInit_FPE_x86() 进行的堆栈规范化。

![](img/48effe1f78ef38c2e815fdb3029fd137_382_0.png)

您使用 OSTaskStkInit_FPE_x86()，如清单 14.5 所示，其中包含同时使用 OSTaskCreate() 和 OSTaskCreateExt() 的示例。代码表明，如果您的任务要执行浮点数学运算，则必须在调用 OSTaskCreate() 或 OSTaskCreateExt() 之前调用 OSTaskStkInit_FPE_x86()，以便如上所述初始化任务的堆栈。返回的指针（ptos 和 pbos）必须用于任务创建调用。请注意，pbos 作为新的堆栈底部传递给 OSTaskCreateExt()。请注意，如果您调用 OSTaskStkChk() [仅当任务使用 OSTaskCreateExt() 创建时] 以在运行时确定任务堆栈的大小，则 OSTaskStkChk() 将报告堆栈比其原始大小少 384 个字节（参见图 14.6 的后情况）！

### 清单 14.5 OS_CPU_C.C，使用 OSTaskStkInit_FPE_x86()。

```
OS_STK Task1Stk[1000];
OS_STK Task2Stk[1000];

void main (void)
{
    OS_STK *ptos;
    OS_STK *pbos;
    INT32U size;

    OSInit();
    .
    .
    ptos = &Task1Stk[999];
    pbos = &Task1Stk[0];
    size = 1000;
    OSTaskStkInit_FPE_x86(&ptos, &pbos, &size);
    OSTaskCreate(Task1,
                 (void *)0,
                 ptos,
                 10);
    .
    .
    ptos = &Task2Stk[999];
    pbos = &Task2Stk[0];
    size = 1000;
    OSTaskStkInit_FPE_x86(&ptos, &pbos, &size);
    OSTaskCreateExt(Task2,
                    (void *)0,
                    ptos,
                    11,
                    11,
                    pbos,
                    size,
                    (void *)0,
                    OS_TASK_OPT_SAVE_FP);
    .
    .
    OSStart();
}
```

您应小心，不要让代码产生任何浮点异常（例如，除以零），因为浮点库在这些情况下无法正常工作。但是，可以通过添加范围测试代码来避免运行时异常。

## 14.04.03 OSTaskCreateHook()

如前所述，OS_CPU_C.C 未为该函数定义代码。换句话说，创建任务时，移植层不会执行任何额外工作。将 ptcb 赋值给 ptcb 是为了防止编译器抱怨 OSTaskCreateHook() 未对参数执行任何操作。

### 清单 14.6 OS_CPU_C.C，OSTaskCreateHook()。

```
void OSTaskCreateHook (OS_TCB *ptcb)
{
    ptcb = ptcb;
}
```

## 14.04.04 OSTaskDelHook()

如前所述，OS_CPU_C.C 未为该函数定义代码。换句话说，删除任务时，移植层不会执行任何额外工作。再次将 ptcb 赋值给 ptcb 是为了防止编译器抱怨 OSTaskDelHook() 未对参数执行任何操作。

### 清单 14.7 OS_CPU_C.C，OSTaskDelHook()。

```
void OSTaskDelHook (OS_TCB *ptcb)
{
    ptcb = ptcb;
}
```

## 14.04.05 OSTaskSwHook()

OS_CPU_C.C 在此函数中不执行任何操作。请注意，我添加了如果您要在 OSTaskSwHook() 中实际执行某些操作所需的代码框架。

### 清单 14.8 OS_CPU_C.C，OSTaskSwHook()。

```
void OSTaskSwHook (void)
{
#if 0
    if (OSRunning == TRUE) {
    /* Save for task being ‘switched-out’ */
    }
    /* Code for task being ‘switched-in’ */
#endif
}
```




### 14.04.06 OSTaskIdleHook()

OS_CPU_C.C 在此函数中不执行任何操作。

```
Listing 14.9 OS_CPU_C.C, OSTaskIdleHook().

void  OSTaskIdleHook (void)
{
}
```

### 14.04.07 OSTaskStatHook()

OS_CPU_C.C 在此函数中不执行任何操作。有关可使用此函数执行的操作示例，请参见第 1 章中的示例 3。

```
Listing 14.10 OS_CPU_C.C, OSTaskStatHook().

void  OSTaskStatHook (void)
{
}
```

### 14.04.08 OSTimeTickHook()

OS_CPU_C.C 在此函数中不执行任何操作。

```
Listing 14.11 OS_CPU_C.C, OSTimeTickHook().

void  OSTimeTickHook (void)
{
}
```

### 14.04.09 OSInitHookBegin()

OS_CPU_C.C 在此函数中不执行任何操作。

```
Listing 14.12 OS_CPU_C.C, OSInitHookBegin().

void  OSInitHookBegin (void)
{
}
```

### 14.04.10 OSInitHookEnd()

OS_CPU_C.C 在此函数中不执行任何操作。

清单 14.13 OS_CPU_C.C, OSInitHookEnd().

```
void OSInitHookEnd (void)
{
}
```

### 14.04.11 OSTCBInitHook()

OS_CPU_C.C 在此函数中不执行任何操作。

清单 14.14 OS_CPU_C.C, OSTCBInitHook().

```
void OSTCBInitHook (void)
{
}
```

## 14.05 OS_CPU_A.ASM

µC/OS-II 移植要求您编写四个汇编语言函数：

- OSStartHighRdy()
- OSCtxSw()
- OSIntCtxSw()
- OSTickISR()

### 14.05.01 OSStartHighRdy()

此函数由 OSStart() 调用，用于启动就绪且优先级最高的任务。但是，在调用 OSStart() 之前，您必须调用 OSInit() 并创建至少一个任务 [参见 OSTaskCreate() 和 OSTaskCreateExt()]。OSStart() 设置 OSTCBHighRdy，使其指向优先级最高任务的 TCB。图 14.7 显示了在 OSStart() 调用 OSStartHighRdy() 之前，由 OSTaskCreate() 或 OSTaskCreateExt() 创建的 80x86 实模式任务的堆栈帧。OSStartHighRdy() 的代码如清单 14.5 所示。

清单 14.15 OSStartHighRdy().

```
_OSStartHighRdy PROC FAR
        MOV AX, SEG _OSTCBHighRdy
        MOV DS, AX
;
        CALL FAR PTR _OSTaskSwHook (1)
;
        MOV AL, 1 (2)
```

```
Listing 14.15  OSStartHighRdy(). (Continued)

MOV    BYTE PTR DS:_OSRunning, AL
:
LES    BX, DWORD PTR DS:_OSTCBHighRdy              (3)
MOV    SS, ES:[BX+2]
MOV    SP, ES:[BX+0]
:
POP    DS                                          (4)
POP    ES
POPA
:
IRET                                               (5)

_OSStartHighRdy   ENDP
```

图 14.7 任务创建时的 80x86 堆栈帧。

![](img/48effe1f78ef38c2e815fdb3029fd137_387_0.png)

L14.15(1) 如第 13 章所述，OSStartHighRdy() 在启动时必须调用 OSTaskSwHook()。请记住，您的 OSTaskSwHook() 函数必须检查 OSRunning 的状态（此时应为 FALSE），以便该函数仅执行恢复上下文操作，而不是保存并恢复上下文操作。

- L14.15(2) OSStartHighRdy() 随后将 OSRunning 设置为 TRUE，以便后续对 OSTaskSwHook() 的调用能够执行保存和恢复操作。由于代码是用汇编语言编写的，无法从 C 编译器获取 TRUE 的精确值。因此，我假设 TRUE 为 1。

- L14.15(3) OSStartHighRdy() 随后从任务的 OS_TCB 中检索并加载堆栈指针。如前所述，我决定将堆栈指针存储在 TCB（即其 OS_TCB）的开头，以便从汇编语言更轻松地访问该指针。

- L14.15(4) OSStartHighRdy() 随后从任务的堆栈中恢复所有 CPU 整数寄存器的内容。

- L14.15(5) 执行 IRET 指令以执行从中断返回。请记住，任务的堆栈帧是创建得看起来好像发生了中断，并且所有 CPU 寄存器都已压入任务的堆栈。IRET 指令弹出任务地址并将其放入 CS:IP 寄存器，随后是要加载到 SW 寄存器的值（称为状态字或标志）。

如图 14.7 所示，执行 IRET 指令后，堆栈指针 (SS:SP) 指向任务的返回地址，看起来好像任务是由普通函数调用的。SS:SP+4 指向传递给任务的参数 pdata。换句话说，您的任务不知道它是由 OSStartHighRdy() 还是任何其他函数调用的！

### 14.05.02 OSCtxSw()

在 80x86 处理器上，通过执行软件中断指令来完成任务级上下文切换。ISR 必须向量到 OSCtxSw()。导致 µC/OS-II 向量到 OSCtxSw() 的事件序列始于当前任务调用 µC/OS-II 提供的服务，这会导致优先级更高的任务准备就绪。在服务调用结束时，µC/OS-II 调用函数 OS_Sched()，该函数得出结论：当前任务不再是最重要的运行任务。OS_Sched() 将优先级最高任务的 OS_TCB 地址加载到 OSTCBHighRdy，然后通过调用宏 OS_TASK_SW() 执行软件中断指令。请注意，变量 OSTCBCur 已经包含指向当前任务 OS_TCB 的指针。OSCtxSw() 的代码如清单 14.16 所示。图 14.8 显示了被挂起任务和被恢复任务的堆栈帧。

清单 14.16 OSCtxSw().

```
_OSCtxSw  PROC  FAR                   (1)
;
            PUSHA                       (2)
            PUSH  ES
            PUSH  DS
;
            MOV   AX, SEG _OSTCBCur
            MOV   DS, AX
;
```

```
Listing 14.16 OSCtxSw(). (Continued)

LES   BX, DWORD PTR DS:_OSTCBCur                      (3)
MOV   ES:[BX+2], SS
MOV   ES:[BX+0], SP
:
CALL  FAR PTR _OSTaskSwHook                           (4)
:
MOV   AX, WORD PTR DS:_OSTCBHighRdy+2                 (5)
MOV   DX, WORD PTR DS:_OSTCBHighRdy
MOV   WORD PTR DS:_OSTCBCur+2, AX
MOV   WORD PTR DS:_OSTCBCur, DX
:
MOV   AL, BYTE PTR DS:_OSPrioHighRdy                  (6)
MOV   BYTE PTR DS:_OSPrioCur, AL
:
LES   BX, DWORD PTR DS:_OSTCBHighRdy                  (7)
MOV   SS, ES:[BX+2]
MOV   SP, ES:[BX]
:
POP   DS                                              (8)
POP   ES
POPA
:
IRET                                                  (9)
:
_OSCtxSw   ENDP
```

F14.8(1)
L14.16(1) 在 80x86 处理器上，软件中断指令强制将 SW 寄存器压入当前任务的堆栈，随后是执行 INT 指令的任务的返回地址（先段后偏移）[即，调用 OS_TASK_SW() 的任务]。

F14.8(2)
L14.16(2) 要挂起任务的其余 CPU 寄存器被保存到当前任务的堆栈上。

F14.8(3)
L14.16(3) 新堆栈帧的指针被保存到任务的 OS_TCB 中。该指针由堆栈段（SS 寄存器）和堆栈指针（SP 寄存器）组成。µC/OS-II 中的 OS_TCB 组织方式是将堆栈指针放在 OS_TCB 结构的开头，以便使用汇编语言更轻松地保存和恢复堆栈指针。

L14.16(4) 随后调用用户可定义的任务切换钩子 OSTaskSwHook()。请注意，调用 OSTaskSwHook() 时，OSTCBCur 指向当前任务的 OS_TCB，而 OSTCBHighRdy 指向新任务的 OS_TCB。因此，您可以从 OSTaskSwHook() 访问每个任务的 OS_TCB。如果您从不打算使用上下文切换钩子，可以注释掉该调用，在上下文切换期间节省几个时钟周期。换句话说，如果您的移植不使用 OSTaskSwHook()，则没有必要经历调用和从函数返回的开销。但是，作为一般规则，我喜欢在不同移植之间保持调用一致。

- L14.16(5) 从 OSTaskSwHook() 返回后，OSTCBHighRdy 被复制到 OSTCBCur，因为新任务现在也是当前任务。

- L14.16(6) 同样，OSPrioHighRdy 被复制到 OSPrioCur，原因相同。

- F14.8(4)

- L14.16(7) 此时，OSCtxSw() 将处理器寄存器加载为新任务的上下文。此操作通过从新任务的 OS_TCB 中检索 SS 和 SP 寄存器来完成。

- F14.8(5)

- L14.16(8) 其余 CPU 寄存器从新任务的堆栈中弹出。

- F14.8(6)

- L14.16(9) 执行 IRET 指令以加载新任务的程序计数器和状态字。执行此指令后，处理器恢复执行新任务。

图 14.8 任务级上下文切换期间的 80x86 堆栈帧。

![](img/48effe1f78ef38c2e815fdb3029fd137_390_0.png)

请注意，在 OSCtxSw() 期间以及在用户可定义函数 OSTaskSwHook() 执行期间，中断均被禁用。





> 注意：您可以通过访问 www.uCOS-II.com 查看 Intel 80x86 处理器上下文切换的动画。

### 14.05.03 OSIntCtxSw()

OSIntCtxSw() 由 OSIntExit() 调用，以从 ISR 执行上下文切换。由于 OSIntCtxSw() 从 ISR 调用，假设所有处理器寄存器已正确保存到被中断任务的堆栈中。

清单 14.17 所示的代码与 OSCtxSw() 相同，不同之处在于无需将寄存器（即，无 PUSHA、PUSH ES 或 PUSH DS）保存到堆栈中，因为假设 ISR 的开头已经完成该操作。同样，假设堆栈指针由 ISR 保存到任务的 OS_TCB 中。图 14.9 从 OSIntCtxSw() 的角度显示了上下文切换过程。

要理解差异，让我们假设处理器接收到一个中断。还假设中断已启用。处理器完成当前指令并启动中断处理过程。

F14.9(1) 80x86 自动将处理器的 SW 寄存器，接着是被中断任务的返回地址，压入堆栈。然后 CPU 向量到相应的 ISR。µC/OS-II 要求您的 ISR 首先保存其余处理器寄存器。保存寄存器后，µC/OS-II 还要求您将堆栈指针的内容保存在任务的 OS_TCB 中。

然后，您的 ISR 需要调用 OSIntEnter() 或将全局变量 OSIntNesting 加 1。此时，可以假设任务已挂起，并且如果需要，可以切换到不同的任务。

ISR 现在可以开始服务中断设备，并可能使高优先级任务就绪。如果 ISR 通过调用 OSFlagPost()、OSMboxPost()、OSMboxPostOpt()、OSQPostFront()、OSQPost() 或 OSQPostOpt() 向任务发送消息，则会发生此操作。如果 ISR 调用 OSTaskResume()、OSTimeTick() 或 OSTimeDlyResume()，也可以恢复高优先级任务。

假设 ISR 使高优先级任务准备好运行。µC/OS-II 要求 ISR 在完成对中断设备的服务后调用 OSIntExit()。OSIntExit() 基本上告诉 µC/OS-II，如果所有嵌套中断都已完成，则是时候返回任务级代码了。换句话说，当 OSIntExit() 将 OSIntNesting 递减到 0 时，OSIntExit() 返回到任务级代码。

当 OSIntExit() 执行时，它会注意到被中断的任务不再是需要运行的任务，因为现在有一个高优先级任务已就绪。在这种情况下，指针 OSTCBHighRdy 被指向新任务的 OS_TCB，并且 OSIntExit() 调用 OSIntCtxSw() 来执行上下文切换。

### Listing 14.17 OSIntCtxSw().

```
_OSIntCtxSw PROC FAR
:
    CALL FAR PTR _OSTaskSwHook       (1)
:
    MOV AX, SEG _OSTCBCur
    MOV DS, AX
:
            MOV     AX, WORD PTR DS:_OSTCBHighRdy+2                       (2)
            MOV     DX, WORD PTR DS:_OSTCBHighRdy
            MOV     WORD PTR DS:_OSTCBCur+2, AX
            MOV     WORD PTR DS:_OSTCBCur, DX
:
            MOV     AL, BYTE PTR DS:_OSPrioHighRdy                        (3)
            MOV     BYTE PTR DS:_OSPrioCur, AL
:
            LES     BX, DWORD PTR DS:_OSTCBHighRdy                        (4)
            MOV     SS, ES:[BX+2]
            MOV     SP, ES:[BX]
:
            POP     DS                                                    (5)
            POP     ES
            POPA
:
            IRET                                                          (6)
*:
_OSIntCtxSw   ENDP
```

L14.17(1) OSIntCtxSw() 首先要做的就是调用用户可定义的任务切换钩子 OSTaskSwHook()。请注意，调用 OSTaskSwHook() 时，OSTCBCur 指向当前任务的 OS_TCB，而 OSTCBHighRdy 指向新任务的 OS_TCB。因此，您可以从 OSTaskSwHook() 访问每个任务的 OS_TCB。同样，如果您从不打算使用上下文切换钩子，可以注释掉该调用，从而在上下文切换期间节省几个时钟周期。

L14.17(2) 从 OSTaskSwHook() 返回后，OSTCBHighRdy 被复制到 OSTCBCur，因为新任务现在也是当前任务。

L14.17(3) 出于同样的原因，OSPrioHighRdy 也被复制到 OSPrioCur。

F14.9(2)

L14.17(4) 此时，OSCtxSw() 将处理器寄存器加载为新任务的上下文。此操作通过从新任务的 OS_TCB 中检索 SS 和 SP 寄存器来完成。

F14.9(3)

L14.17(5) 其余 CPU 寄存器从堆栈中弹出。

F14.9(4)

L14.17(6) 执行 IRET 指令以加载新任务的程序计数器和状态字。执行此指令后，处理器恢复执行新任务。

请注意，在 OSIntCtxSw() 期间以及在用户可定义函数 OSTaskSwHook() 执行期间，中断均被禁用。

### Figure 14.9 80x86 stack frames during an interrupt-level context switch.

![](img/48effe1f78ef38c2e815fdb3029fd137_393_0.png)

### 14.05.04 OSTickISR()

如第 14.03.05 节“OS_CPU.H, Tick Rate”中所述，RTOS 的时钟频率应设置在 10 到 100Hz 之间。在 PC 上，时钟每 54.93ms（18.20648Hz）发生一次，并由中断 CPU 的硬件定时器获得。请回顾，我已将时钟频率重新编程为 200Hz。PC 上的时钟分配给向量 0x08，但 µC/OS-II 将其重新定义，使其向量到 OSTickISR() 而不是 0x08。由于此更改，PC 的时钟处理程序已保存在向量 129（0x81）中[参见 PC.C，PC_DOSReturn()]。但是，为了满足 DOS 要求，PC 的处理程序仍每 54.93ms 被调用一次（稍后说明）。图 14.10 显示了安装 µC/OS-II 前后中断向量表（IVT）的内容。

使用 µC/OS-II 时，在多任务启动后（即调用 OSStart() 后）启用时钟中断非常重要。但是，在 PC 上，在实际执行 µC/OS-II 应用程序之前，时钟中断已经在发生。

为防止 ISR 在 µC/OS-II 准备好之前调用 OSTickISR()，请执行以下操作：

- main()
- 调用 OSInit() 以初始化 µC/OS-II。
- 调用 PC_DOSReturn()（参见 PC.C）
- 调用 PC_VectSet() 以在向量 0x80 安装上下文切换向量 OSCtxSw()
- 创建至少一个应用程序任务
- 当您准备好进行多任务处理时，调用 OSStart()

第一个执行的任务需要在向量 0x08 安装 OSTickISR()

将时钟频率从 18.20648 更改为 200Hz

PC 上的时钟处理程序有些棘手，因此我使用清单 14.18 所示的伪代码进行说明。此代码通常用汇编语言编写。

### Listing 14.18 Pseudocode for OSTickISR().

```
void OSTickISR (void)
{
   Save all registers on the current task's stack;             (1)
   OSIntNesting++;                                             (2)
   if (OSIntNesting == 1) {                                    (3)
      OSTCBCur->OSTCBStkPtr = SS:SP                            (4)
   }
   OSTickDOSCtr--;                                             (5)
   if (OSTickDOSCtr == 0) {                                    (6)
      OSTickDOSCtr = 11;                                        (7)
      INT 81H;   /* Interrupt will be cleared by DOS */
   } else {                                                    (8)
      Send EOI to PIC;
   }
   OSTimeTick();                                               (9)
   OSIntExit();                                               (10)
   Restore all registers that were saved on the current task's stack; (11)
   Return from Interrupt;                                     (12)
}
```

- L14.18(1) 与所有 µC/OS-II ISR 一样，所有寄存器都需要保存到当前任务的堆栈中。
- L14.18(2) 进入 ISR 时，您需要通过调用 OSIntEnter() 或直接递增 OSIntNesting 来告诉 µC/OS-II 您正在启动一个 ISR。我喜欢直接递增 OSIntNesting，因为速度更快。但是，OSIntEnter() 检查您是否将 OSIntNesting 递增超过 255，因此如果您嵌套 ISR，使用它更安全。
- L14.18(3)
- L14.18(4) 如果此 ISR 是第一个嵌套 ISR，则需要将堆栈指针保存到当前任务的 OS_TCB 中。
- L14.18(5)
- L14.18(6)
- L14.18(7) 接下来，计数器 OSTickDOSCtr 被递减，当其达到 0 时，会调用 DOS 时钟处理程序，这每 54.93ms 发生一次。
- L14.18(8) 但是，11 次中有 10 次，会向优先级中断控制器 (PIC) 发送命令以清除中断。请注意，在调用 DOS 时钟时，此操作是不必要的，因为 DOS 时钟处理程序会直接清除中断源。





- L14.18(9) OSTickISR() 随后调用 OSTimeTick()，以便 µC/OS-II 可以更新所有等待时间到期或正在等待某个事件发生（带超时）的任务。

- L14.18(10) 所有 ISR 完成后，会调用 OSIntExit()。如果此 ISR（或任何其他嵌套 ISR）使得更高优先级的任务就绪，且这是最后一个嵌套 ISR，则 OSIntExit() 不会返回到 OSTickISR()！相反，OSIntCtxSw() 会恢复新任务的处理器上下文并发出 IRET 指令。如果该 ISR 不是最后一个嵌套 ISR，或者该 ISR 未导致更高优先级任务就绪，则 OSIntExit() 会返回到 OSTickISR()。

- L14.18(11)

- L14.18(12) 如果 OSIntExit() 返回，是因为 OSIntExit() 未找到任何可运行的更高优先级任务，因此中断任务的处理器寄存器内容已被恢复。当执行 IRET 指令时，ISR 返回到被中断的任务。

### 图 14.10 PC 中断向量表 (IVT)。

![](img/48effe1f78ef38c2e815fdb3029fd137_395_0.png)

OSTickISR() 的实际代码如清单 14.19 所示。清单 14.19 中的编号对应清单 14.18 中的同一项。应注意，文件中的实际代码包含注释。

### 清单 14.19 OSTickISR()。

```
_OSTickISR PROC FAR
;
                    PUSHA                         (1)
                    PUSH  ES
                    PUSH  DS
;
                    MOV   AX, SEG(_OSIntNesting)        (2)
                    MOV   DS, AX
                    INC   BYTE PTR DS:_OSIntNesting
;
                    CMP   BYTE PTR DS:_OSIntNesting, 1  (3)
                    JNE   SHORT _OSTickISR1
                    MOV   AX, SEG(_OSTCBCur)
                    MOV   DS, AX
                    LES   BX, DWORD PTR DS:_OSTCBCur      (4)
*               MOV   ES:[BX+2], SS
                    MOV   ES:[BX+0], SP
;
_OSTickISR1:
                    MOV   AX, SEG(_OSTickDOSCtr)          (5)
                    MOV   DS, AX
                    DEC   BYTE PTR DS:_OSTickDOSCtr
                    CMP   BYTE PTR DS:_OSTickDOSCtr, 0    (6)
                    JNE   SHORT _OSTickISR2
;
                    MOV   BYTE PTR DS:_OSTickDOSCtr, 11   (7)
                    INT   081H
                    JMP   SHORT _OSTickISR3
_OSTickISR2:
                    MOV   AL, 20H                         (8)
                    MOV   DX, 20H
                    OUT   DX, AL
;
_OSTickISR3:
                    CALL  FAR PTR _OSTimeTick             (9)
;
    CALL    FAR PTR _OSIntExit                      (10)
;
    POP     DS                                      (11)
    POP     ES
    POPA
;
    IRET                                            (12)
;
_OSTickISR  ENDP
```

您可以通过不将时钟频率从 18.20648 提高到 200Hz 来简化 OSTickISR()，如清单 14.20 中的伪代码所示。实际代码如清单 14.21 所示，与清单 14.20 中的同一项匹配。提供此代码是为了让您可以以此为模型编写自己的 ISR。

### 清单 14.20 18.2Hz OSTickISR() 的伪代码。

```
void OSTickISR (void)
{
    Save all registers on the current task's stack;              (1)
    OSIntNesting++;                                              (2)
    if (OSIntNesting == 1) {                                     (3)
        OSTCBCur->OSTCBStkPtr = SS:SP                            (4)
    }
    INT 81H;                                                     (5)
    OSTimeTick();                                                (6)
    OSIntExit();                                                 (7)
    Restore all registers that were saved on the current task's stack; (8)
    Return from Interrupt;                                       (9)
}
```

- L14.20(1) 与所有 µC/OS-II ISR 一样，所有寄存器都需要保存到当前任务的堆栈中。

- L14.20(2) 进入 ISR 时，您需要通过调用 OSIntEnter() 或直接递增 OSIntNesting 来告知 µC/OS-II 您正在启动一个 ISR。我倾向于直接递增 OSIntNesting，因为这样更快。

- L14.20(3)

- L14.20(4) 如果此 ISR 是第一个嵌套 ISR，则需要将堆栈指针保存到当前任务的 OS_TCB 中。

- L14.20(5) 接下来，通过发出 INT 81H 指令调用 DOS 时钟处理程序（有关 IVT 重映射，请参见图 14.10）。请注意，您不需要清除中断，因为 DOS 时钟会执行此操作。

- L14.20(6) 调用 OSTimeTick()，以便 µC/OS-II 可以更新所有等待时间到期或正在等待某个事件发生（带超时）的任务。如果您的 ISR 不是用于 DOS 时钟，那么这里就是放置服务您自身中断的代码的位置。

- L14.20(7) 完成 ISR 服务后，调用 OSIntExit()。如果 ISR 使更高优先级的任务准备好运行，OSIntExit() 不会返回到此 ISR，而是执行上下文切换到新的、更高优先级的任务。

- L14.20(8) 处理器寄存器已恢复。

- L14.20(9) ISR 通过执行 IRET 指令返回到被中断的源。

请注意，如果使用此版本的代码，则不得通过调用 PC_SetTickRate() 来更改时钟频率。换句话说，您必须保持时钟频率不变。您还必须将配置常量 OS_TICKS_PER_SEC（请参见 OS_CFG.H）从 200 改为 18。应注意，时钟频率实际上不是 18，而是 18.20648。您需要了解此信息，尤其是如果您想延迟任务 10 秒时。您会指定 10 * OS_TICKS_PER_SEC 个时钟滴答，但实际上只有 9.8866 秒！

### 清单 14.21 18.2Hz 版本的 OSTickISR()。

```
_OSTickISR PROC FAR
;
    PUSHA                              (1)
    PUSH   ES
    PUSH   DS
;
    MOV    AX, SEG(_OSIntNesting)      (2)
    MOV    DS, AX
    INC    BYTE PTR DS:_OSIntNesting
;
    CMP    BYTE PTR DS:_OSIntNesting, 1 (3)
    JNE    SHORT _OSTickISR1
    MOV    AX, SEG(_OSTCBCur)
    MOV    DS, AX
    LES    BX, DWORD PTR DS:_OSTCBCur   (4)
    MOV    ES:[BX+2], SS
    MOV    ES:[BX+0], SP
;
_OSTickISR1:
    INT    081H                        (5)
;
    CALL   FAR PTR _OSTimeTick         (6)
;
    CALL   FAR PTR _OSIntExit          (7)
;
POP   DS                      (8)
POP   ES
POPA
;
        IRET                    (9)
;
_OSTickISR ENDP
```

## 14.06 内存使用量

表 14.3 显示了 µC/OS-II 使用的内存量（代码和数据空间），具体取决于配置常量的值。在此情况下，数据指 RAM，代码指 ROM（如果 µC/OS-II 用于嵌入式系统）。

电子表格实际上随随附光盘提供：
\SOFTWARE\uCOS-II\Ix86L\BC45\DOC\80x86L-ROM-RAM.XLS

使用此文件需要 Microsoft Office 2000（或更高版本）的 Microsoft Excel。电子表格允许您根据所选选项进行假设性场景分析。您可以更改配置值（红色显示）并查看它们如何影响 µC/OS-II 在 80x86 上的 ROM 和 RAM 使用量。对于 ???_EN 值，必须使用 0 或 1。

我配置了 Borland 编译器以生成最快的代码。显示的字节数并非旨在精确，而只是为了让您大致了解 µC/OS-II 服务组中的每个服务需要多少代码空间。例如，如果您不需要消息队列服务（OS_Q_EN 设置为 0），则可以节省 1,900 到 2,200 字节的代码空间。

电子表格还会根据 OS_CFG.H 中 OS_ARG_CHK_EN 的值显示代码大小的差异。您不需要更改 OS_ARG_CHK_EN 的值即可查看差异。

数据列不那么直观。请注意，空闲任务和统计任务的堆栈均已设置为 1,024 字节（1KB）。根据您自己的要求，这些数字可能更高或更低。至少，如果您配置了最大任务数（62 个应用程序任务），µC/OS-II 约需要 3,500 字节的 RAM 用于 µC/OS-II 内部数据结构。

表 14.4 显示了 µC/OS-II 如何在禁用大多数服务的情况下缩减所需内存量。在此情况下，我仅允许 16 个任务和 20 个优先级（0 到 19）。请注意，代码空间现在在 2,400 到 2,700 字节之间，而 µC/OS-II 内部的数据空间仅约 500 字节。然而，您在任务中几乎只能使用 OSTimeDly() 这一项服务！当然，您仍然可以进行多任务处理。

如果您使用 80x86 处理器，那么内存很可能不会受到太大限制，因此 µC/OS-II 很可能不会是内存使用量最大的部分。





## 表 14.3 µC/OS-II 最大配置。

| 配置参数 | OS_CFG.H 中的值 | DATA (字节) | CODE (字节) OS_ARG_CHK_EN == 0 | CODE (字节) OS_ARG_CHK_EN == 1 | Delta CODE (字节) | Delta CODE (%) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **总计:** | | **5523** | **13048** | **14919** | **1871** | **14%** |
| OS_MAX_EVENTS | 10 | 164 | | | | |
| OS_MAX_FLAGS | 2 | 14 | | | | |
| OS_MAX_MEM_PART | 2 | 44 | | | | |
| OS_MAX_OS | 2 | 52 | | | | |
| OS_MAX_TASKS | 62 | 2,880 | | | | |
| OS_LOWEST_PRIO | 63 | 264 | | | | |
| OS_TASK_IDLE_STK_SIZE | 512 | 1,024 | | | | |
| OS_TASK_STAT_EN | 1 | 10 | 351 | 351 | | |
| OS_TASK_STAT_STK_SIZE | 512 | 1,024 | | | | |
| OS_ARG_CHK_EN | 1 | | | | | |
| OS_CPU_HOOKS_EN | 1 | | | | | |
| 最小值 | | | 2,177 | 2,493 | 316 | |
| OS_FLAG_EN | 1 | | 2,174 | 2,539 | 82 | |
| OS_FLAG_WAIT_CLR_EN | 1 | | | | 108 | |
| OS_FLAG_ACCEPT_EN | 1 | | | | 41 | |
| OS_FLAG_DEL_EN | 1 | | | | 95 | |
| OS_FLAG_QUERY_EN | 1 | | | | 39 | |
| OS_MBOX_EN | 1 | | 958 | 1,185 | 55 | |
| OS_MBOX_ACCEPT_EN | 1 | | | | 23 | |
| OS_MBOX_DEL_EN | 1 | | | | 49 | |
| OS_MBOX_POST_EN | 1 | | | | 36 | |
| OS_MBOX_POST_OPT_EN | 1 | | | | 39 | |
| OS_MBOX_QUERY_EN | 1 | | | | 25 | |

## 表 14.3 µC/OS-II 最大配置。（续）

| 配置参数 | OS_CFG.H 中的值 | DATA (字节) | CODE (字节) OS_ARG_CHK_EN == 0 | CODE (字节) OS_ARG_CHK_EN == 1 | Delta CODE (字节) | Delta CODE (%) |
|---|---|---|---|---|---|---|
| OS_MEM_EN | 1 | | 689 | 838 | 123 | |
| OS_MEM_QUERY_EN | 1 | | | | 26 | |
| OS_MUTEX_EN | 1 | | 1,596 | 1,792 | 83 | |
| OS_MUTEX_ACCEPT_EN | 1 | | | | 39 | |
| OS_MUTEX_DEL_EN | 1 | | | | 47 | |
| OS_MUTEX_QUERY_EN | 1 | | | | 27 | |
| OS_Q_EN | 1 | | 1,917 | 2,206 | 45 | |
| OS_Q_ACCEPT_EN | 1 | | | | 23 | |
| OS_Q_DEL_EN | 1 | | | | 49 | |
| OS_Q_FLUSH_EN | 1 | | | | 25 | |
| OS_Q_POST_EN | 1 | | | | 40 | |
| OS_Q_POST_FRONT_EN | 1 | | | | 40 | |
| OS_Q_POST_OPT_EN | 1 | | | | 40 | |
| OS_Q_QUERY_EN | 1 | | | | 27 | |
| OS_SEM_EN | 1 | | 707 | 864 | 62 | |
| OS_SEM_ACCEPT_EN | 1 | | | | 21 | |
| OS_SEM_DEL_EN | 1 | | | | 49 | |
| OS_SEM_QUERY_EN | 1 | | | | 25 | |
| OS_TASK_CHANGE_PRIO_EN | 1 | | 444 | 466 | 22 | |
| OS_TASK_CREATE_EN | 1 | | 185 | 196 | 11 | |
| OS_TASK_CREATE_EXT_EN | 1 | | 441 | 467 | 26 | |
| OS_TASK_DEL_EN | 1 | | 527 | 578 | 51 | |
| OS_TASK_SUSPEND_EN | 1 | | 264 | 300 | 36 | |
| OS_TASK_QUERY_EN | 1 | | 87 | 103 | 16 | |
| OS_TIME_DLY_HMSM_EN | 1 | | 248 | 248 | | |
| OS_TIME_DLY_RESUME_EN | 1 | | 122 | 132 | 10 | |
| OS_TIME_GET_SET_EN | 1 | | 59 | 59 | | |

## 表 14.3 µC/OS-II 最大配置。（续）

| 配置参数 | OS_CFG.H 中的值 | DATA (字节) | CODE (字节) OS_ARG_CHK_EN == 0 | CODE (字节) OS_ARG_CHK_EN == 1 | Delta CODE (字节) | Delta CODE (%) |
|---|---|---|---|---|---|---|
| OS_SCHED_LOCK_EN | 1 | | 102 | 102 | | |
| µC/OS-II 内部 | | 47 | | | | |
| 总应用程序堆栈 | 0 | | | | | |
| 总应用程序 RAM | 0 | | | | | |

## 表 14.4 µC/OS-II 最小配置。

| 配置参数 | OS_CFG.H 中的值 | DATA (字节) | CODE (字节) OS_ARG_CHK_EN == 0 | CODE (字节) OS_ARG_CHK_EN == 1 | Delta CODE (字节) | Delta CODE (%) |
|---|---|---|---|---|---|---|
| 总计: | | 1508 | 2362 | 2689 | 327 | 14% |
| OS_MAX_EVENTS | 10 | | | | | |
| OS_MAX_FLAGS | 2 | | | | | |
| OS_MAX_MEM_PART | 2 | | | | | |
| OS_MAX_QS | 2 | | | | | |
| OS_MAX_TASKS | 16 | 360 | | | | |
| OS_LOWEST_PRIO | 20 | 87 | | | | |
| OS_TASK_IDLE_STK_SIZE | 512 | 1,024 | | | | |
| OS_TASK_STAT_EN | 0 | | | | | |
| OS_TASK_STAT_STK_SIZE | 512 | | | | | |
| OS_ARG_CHK_EN | 1 | | | | | |
| OS_CPU_HOOKS_EN | 1 | | | | | |
| 最小值 | | | 2,177 | 2,493 | 316 | |
| OS_FLAG_EN | 0 | | | | | |
| OS_FLAG_WAIT_CLR_EN | 1 | | | | | |
| OS_FLAG_ACCEPT_EN | 1 | | | | | |

## 表 14.4 µC/OS-II 最小配置。（续）

| 配置参数 | OS_CFG.H 中的值 | DATA (字节) | CODE (字节) OS_ARG_CHK_EN == 0 | CODE (字节) OS_ARG_CHK_EN == 1 | Delta CODE (字节) | Delta CODE (%) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| OS_FLAG_DEL_EN | 1 | | | | | |
| OS_FLAG_QUERY_EN | 1 | | | | | |
| OS_MBOX_EN | 0 | | | | | |
| OS_MBOX_ACCEPT_EN | 1 | | | | | |
| OS_MBOX_DEL_EN | 1 | | | | | |
| OS_MBOX_POST_EN | 1 | | | | | |
| OS_MBOX_POST_OPT_EN | 1 | | | | | |
| OS_MBOX_QUERY_EN | 1 | | | | | |
| OS_MEM_EN | 0 | | | | | |
| OS_MEM_QUERY_EN | 1 | | | | | |
| OS_MUTEX_EN | 0 | | | | | |
| OS_MUTEX_ACCEPT_EN | 1 | | | | | |
| OS_MUTEX_DEL_EN | 1 | | | | | |
| OS_MUTEX_QUERY_EN | 1 | | | | | |
| OS_Q_EN | 0 | | | | | |
| OS_Q_ACCEPT_EN | 1 | | | | | |
| OS_Q_DEL_EN | 1 | | | | | |
| OS_Q_FLUSH_EN | 1 | | | | | |
| OS_Q_POST_EN | 1 | | | | | |
| OS_Q_POST_FRONT_EN | 1 | | | | | |
| OS_Q_POST_OPT_EN | 1 | | | | | |
| OS_Q_QUERY_EN | 1 | | | | | |
| OS_SEM_EN | 0 | | | | | |
| OS_SEM_ACCEPT_EN | 1 | | | | | |
| OS_SEM_DEL_EN | 1 | | | | | |
| OS_SEM_QUERY_EN | 1 | | | | | |
| OS_TASK_CHANGE_PRIO_EN | 0 | | | | | |

## 表 14.4 µC/OS-II 最小配置。（续）

| 配置参数 | OS_CFG.H 中的值 | DATA (字节) | CODE (字节) OS_ARG_CHK_EN == 0 | CODE (字节) OS_ARG_CHK_EN == 1 | Delta CODE (字节) | Delta CODE (%) |
|---|---|---|---|---|---|---|
| OS_TASK_CREATE_EN | 1 | | 185 | 196 | 11 | |
| OS_TASK_CREATE_EXT_EN | 0 | | | | | |
| OS_TASK_DEL_EN | 0 | | | | | |
| OS_TASK_SUSPEND_EN | 0 | | | | | |
| OS_TASK_QUERY_EN | 0 | | | | | |
| OS_TIME_DLY_HMSM_EN | 0 | | | | | |
| OS_TIME_DLY_RESUME_EN | 0 | | | | | |
| OS_TIME_GET_SET_EN | 0 | | | | | |
| OS_SCHED_LOCK_EN | 0 | | | | | |
| µC/OS-II 内部 | | 37 | | | | |
| 总应用程序堆栈 | 0 | | | | | |
| 总应用程序 RAM | 0 | | | | | |

## 表 14.5 80x86 数据大小。

| 数据结构 | 字节数 |
|---|---|
| 编译器对齐 | 2 |
| BOOLEAN | 1 |
| INT8S | 1 |
| INT8U | 1 |
| INT16U | 2 |
| INT32U | 4 |
| OS_FLAGS | 2 |
| OS_STK | 2 |
| POINTER | 4 |

# 80x86 移植

### 实模式，带硬件浮点支持的大内存模型

本章介绍了如何将 μC/OS-II 移植到提供浮点单元 (FPU) 的 Intel 80x86 系列处理器。可使用此移植的处理器包括 Intel 80486™、Pentiums™（所有型号）、Xeon™、AMD Athlon™、K6™ 系列、ElanSC520™ 等。此移植假设您使用的是 Borland C/C++ 编译器 v4.51，该编译器已设置为为大内存模型生成代码。假设处理器在实模式下运行。此移植的代码与第 14 章中介绍的代码非常相似，在某些情况下，我仅介绍差异。

此移植假设您已为 OSTaskCreateExt() 启用代码生成（通过在 OS_CFG.H 中将 OS_TASK_CREATE_EXT_EN 设置为 1），并且已启用 μC/OS-II 的内存管理服务（通过在 OS_CFG.H 中将 OS_MEM_EN 设置为 1）。当然，您必须将 OS_MAX_MEM_PART 设置为至少 1。最后，执行浮点运算的任务必须使用 OSTaskCreateExt() 创建，并设置 OS_TASK_OPT_SAVE_FP 选项。

图 15.1 显示了在实模式下运行的 80x86 处理器的编程模型。整数寄存器与第 14 章中介绍的相同。事实上，它们使用相同的技术保存和恢复。此移植与第 14 章中介绍的移植之间的唯一区别是，我们还需要保存和恢复 FPU 寄存器，这是通过使用上下文切换钩子函数完成的。

### 15.00 开发工具

与第 14 章一样，我使用了 Borland C/C++ v4.51 编译器，并配合 Borland Turbo Assembler 进行移植和测试。此编译器生成可重入代码，并提供可插入 C 代码的内联汇编语言指令。可以指示编译器专门生成利用 FPU 的代码。我在一台运行 Microsoft Windows 2000 操作系统的 300MHz Pentium-II 计算机上测试了代码。事实上，我将编译器配置为生成 DOS 可执行文件，并在 DOS 窗口中运行。

最后，您还可以将本章提供的移植适应其他 80x86 编译器，只要它们生成实模式代码即可。如果使用不同的开发环境，您很可能需要更改一些编译器选项和汇编器指令。

表 15.1 显示了在命令行中提供的 Borland C/C++ 编译器 v4.51 选项（即标志）。这些设置用于编译移植代码，以及第 1 章中提供的示例代码。

### 图 15.1 80x86 实模式寄存器模型。

![](img/48effe1f78ef38c2e815fdb3029fd137_407_0.png)





## 表 15.1 用于编译端口和示例的编译器选项。

| 选项（即，设置） | 描述 |
|---|---|
| -l | 生成 80186 代码 |
| -B | 编译并调用汇编器 |
| -c | 编译为 .OBJ |
| -d | 合并重复字符串 |
| -f287 | 使用 FPU 硬件指令 |
| -G | 选择针对速度的代码 |
| -I | 编译器包含文件路径为 C:\BC45\INCLUDE |
| -k- | 标准堆栈帧 |
| -L | 编译器库路径为 C:\BC45\LIB |
| -ml | 大内存模型 |
| -N- | 不检查堆栈溢出 |
| -n..\obj | 放置目标文件的路径为 ..\OBJ |
| -O | 优化跳转 |
| -Ob | 死代码消除 |
| -Oe | 全局寄存器分配 |
| -Og | 全局优化 |
| -Oi | 内联展开常见内置函数 |
| -Ol | 循环优化 |
| -Om | 不变式代码外提 |
| -Op | 副本传播 |
| -Ov | 归纳变量 |
| -v | 启用源代码调试 |
| -vi | 启用内联展开 |
| -wpro | 错误报告：调用没有原型的函数 |
| -Z | 禁止冗余加载 |

表 15.2 显示了命令行上提供的 Borland Turbo Assembler v4.0 选项（即，标志）。这些设置用于汇编 OS_CPU_A.ASM。

### 表 15.2 用于汇编 .ASM 文件的汇编器选项。

| 选项（即，设置） | 描述 |
|---|---|
| /MX | 全局符号区分大小写 |
| /ZI | 完整调试信息 |
| /O | 生成覆盖代码 |

## 15.01 目录和文件

随附光盘中提供的安装程序会在硬盘上安装适用于 Intel 80x86（实模式，带 FPU 支持的大模型）的端口。端口位于
\SOFTWARE\uCOS-II\Ix86L-FP\BC45
目录下。目录名称代表 Intel 80x86 实模式、带硬件浮点指令的大模型，并位于 Borland C++ v4.5x 目录中。该端口的源代码位于以下文件中：OS_CPU.H、OS_CPU_C.C 和 OS_CPU_A.ASM。

## 15.02 INCLUDES.H

清单 15.1 显示了此 80x86 端口的 INCLUDES.H 内容。它与第 14 章中使用的相同。INCLUDES.H 并不真正属于端口的一部分，但在此处描述是因为编译端口文件需要它。

### 清单 15.1 INCLUDES.H

```
#include <stdio.h>
#include <string.h>
#include <ctype.h>
#include <stdlib.h>
#include <conio.h>
#include <dos.h>
#include <math.h>
#include <setjmp.h>

#include "os_cpu.h"
#include "os_cfg.h"
#include "ucos_ii.h"
#include "pc.h"
```

## 15.03 OS_CPU.H

OS_CPU.H 包含特定于处理器和实现的 #define 常量、宏和 typedef。80x86 端口的 OS_CPU.H 如清单 15.2 所示。OS_CPU.H 的大部分内容与第 14 章的 OS_CPU.H 相同。

### 清单 15.2 OS_CPU.H

```
#ifdef OS_CPU_GLOBALS
#define OS_CPU_EXT
#else
#define OS_CPU_EXT extern
#endif

typedef unsigned char BOOLEAN;
typedef unsigned char INT8U;
typedef signed char INT8S;
typedef unsigned int INT16U;
typedef signed int INT16S;
typedef unsigned long INT32U;
typedef signed long INT32S;
typedef float FP32;
typedef double FP64;

typedef unsigned int OS_STK;
typedef unsigned short OS_CPU_SR;
```

### 15.03.01 OS_CPU.H，数据类型

- L15.2(1) 如果查阅 Borland 编译器文档，您会发现 int 和 short 为 16 位，而 long 为 32 位。

- L15.2(2) 包含浮点数据类型是因为假设您在任务中执行浮点运算。但是，µC/OS-II 本身不使用浮点数。

- L15.2(3) 在实模式下运行的 80x86 处理器的堆栈项宽度为 16 位；因此，OS_STK 相应地声明。由于此端口，堆栈宽度不会更改。所有任务堆栈都必须使用 OS_STK 作为数据类型来声明。

- L15.2(4) 在实模式下运行的 80x86 处理器上的状态寄存器（也称为处理器标志）宽度为 16 位。仅当 OS_CRITICAL_METHOD 设置为 3 时才使用 OS_CPU_SR 数据类型，而此端口并未设置为 3。我仍然包含了 OS_CPU_SR 数据类型，以防您使用不同的编译器并需要使用 OS_CRITICAL_METHOD #3。

### 15.03.02 OS_CPU.H，OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL()

### 清单 15.2 OS_CPU.H。（续）

```
#define OS_CRITICAL_METHOD 2
#define OS_ENTER_CRITICAL() asm {PUSHF; CLI}
#define OS_EXIT_CRITICAL() asm POPF
```

L15.2(5) 对于此端口，首选的临界方法是第二种，因为它直接由编译器支持。

L15.2(6) OS_ENTER_CRITICAL() 通过将中断禁用状态保存到堆栈中，然后禁用中断来实现。在 80x86 上，通过执行 PUSHF 指令，然后执行 CLI 指令来完成此操作。OS_EXIT_CRITICAL() 只需执行 POPF 指令即可恢复处理器 SW 寄存器的原始内容。

### 15.03.03 OS_CPU.H，堆栈增长

### 清单 15.2 OS_CPU.H。（续）

```
#define OS_STK_GROWTH 1
```

L15.2(7) 80x86 处理器上的堆栈从高内存向低内存增长，这意味着 OS_STK_GROWTH 必须设置为 1。

### 15.03.04 OS_CPU.H，OS_TASK_SW()

### 清单 15.2 OS_CPU.H。（续）

```
#define uCOS 0x80
#define OS_TASK_SW() asm INT uCOS
```

L15.2(9) 要切换上下文，OS_TASK_SW() 需要模拟一个中断。80x86 提供 256 个软件中断来完成此模拟。ISR（也称为异常处理程序）必须向汇编语言函数 OSCtxSw()（参见 OS_CPU_A.ASM）传递控制。因此，我们需要确保向量 0x80 处的指针指向 OSCtxSw()。

L15.2(8) 我在 PC 上测试了代码，并决定使用中断号 128（0x80）。

### 15.03.05 OS_CPU.H，时钟频率

我还决定（有关更多详细信息，请参见第 14 章）将 PC 的时钟频率从标准的 18.20648Hz 更改为 200Hz（即，每次时钟中断间隔 5ms）。

### 清单 15.2 OS_CPU.H（续）

```
OS_CPU_EXT INT8U OSTickDOSCtr; (10)
```

L15.2(10) 此语句声明一个 8 位变量（OSTickDOSCtr），用于跟踪时钟被调用的次数。每第 11 次时，会调用 DOS 时钟处理程序。OSTickDOSCtr 在 OS_CPU_A.ASM 中使用，且仅适用于 PC 环境。

### 15.03.06 OS_CPU.H，浮点函数

此端口定义了三个特定于 80x86 浮点功能的特殊函数。换句话说，我必须向端口添加三个新函数来处理浮点硬件。

### 清单 15.2 OS_CPU.H（续）

```
void OSFPInit(void); (11)
void OSFPRestore(void *pblk); (12)
void OSFPSave(void *pblk); (13)
```

L15.2(11) 已添加一个函数来初始化此端口中描述的浮点处理机制。

L15.2(12) 当任务被切换入时，调用 OSFPRestore() 以检索浮点寄存器的值。OSFPRestore() 实际上是用汇编语言编写的，因此位于 OS_CPU_A.ASM 中。

L15.2(13) 当任务被挂起时，调用 OSFPSave() 以保存浮点寄存器的当前值。OSFPSave() 也用汇编语言编写，并位于 OS_CPU_A.ASM 中。

## 15.04 OS_CPU_C.C

如第 13 章和第 14 章所述，µC/OS-II 端口要求您编写十个相当简单的 C 函数：

- OSTaskStkInit()
- OSTaskCreateHook()
- OSTaskDelHook()
- OSTaskSwHook()
- OSTaskIdleHook()
- OSTaskStatHook()
- OSTimeTickHook()
- OSInitHookBegin()
- OSInitHookEnd()
- OSTCBInitHook()

µC/OS-II 本身只需要 OSTaskStkInit()。其他九个函数必须声明，但不需要包含任何代码。但是，此端口使用 OSTaskCreateHook()、OSTaskDelHook()、OSTaskSwHook() 和 OSInitHookEnd()。
应将 #define 常量 OS_CPU_HOOKS_EN（参见 OS_CFG.H）设置为 1。

### 15.04.01 OSTaskStkInit()

此函数由 OSTaskCreate() 和 OSTaskCreateExt() 调用，与第 14.04.01 节中介绍的 OSTaskStkInit() 相同。您可能记得，OSTaskStkInit() 被调用以初始化任务的堆栈帧，使其看起来就像刚刚发生了中断，并且所有处理器整数寄存器都已压入其中。图 15.2（与图 14.3 相同）显示了 OSTaskStkInit() 放置在正在创建的任务堆栈上的内容。请注意，该图显示的不是调用 OSTaskStkInit() 的代码的堆栈帧，而是正在创建的任务的堆栈帧。此外，堆栈帧仅包含整数寄存器的内容，不包含任何关于浮点寄存器的信息。我将稍后讨论我们如何处理 FPU 寄存器。

### 图 15.2 通过堆栈传递 pdata 进行堆栈帧初始化。

![](img/48effe1f78ef38c2e815fdb3029fd137_413_0.png)


供参考，清单 15.3 显示了 OSTaskStkInit() 的代码，该代码与第 14 章中显示的代码（清单 14.3）相同。

## 15.04.02 OSFPInit()

### 清单 15.3 OS_CPU_C.C OSTaskStkInit()。

```
OS_STK *OSTaskStkInit (void (*task)(void *pd),
void *pdata,
OS_STK *ptos,
INT16U opt)
{
INT16U *stk;

opt = opt;
stk = (INT16U *)ptos;
*stk-- = (INT16U)FP_SEG(pdata);
*stk-- = (INT16U)FP_OFF(pdata);
*stk-- = (INT16U)FP_SEG(task);
*stk-- = (INT16U)FP_OFF(task);
*stk-- = (INT16U)0x0202;
*stk-- = (INT16U)FP_SEG(task);
*stk-- = (INT16U)FP_OFF(task);
*stk-- = (INT16U)0xAAAA;
*stk-- = (INT16U)0xCCCC;
*stk-- = (INT16U)0xDDDD;
*stk-- = (INT16U)0xBBBB;
*stk-- = (INT16U)0x0000;
*stk-- = (INT16U)0x1111;
*stk-- = (INT16U)0x2222;
*stk-- = (INT16U)0x3333;
*stk-- = (INT16U)0x4444;
*stk = _DS;
return ((OS_STK *)stk);
}
```

当 OSInit() 完成对 µC/OS-II 内部结构的初始化时，OSInitHookEnd() 会调用 OSFPInit()。OSFPInit() 基本上用于初始化本章介绍的浮点上下文切换机制。OSFPInit() 假设您已启用 µC/OS-II 的内存管理函数（即，您必须在 OS_CFG.H 中将 OS_MEM_EN 设置为 1）。OSFPInit() 的代码如清单 15.4 所示。

### 清单 15.4 OS_CPU_C.C OSFPInit()。

```
#define OS_NTASKS_FP      (OS_MAX_TASKS + OS_N_SYS_TASKS - 1)       (1)
#define OS_FP_STORAGE_SIZE 128                                      (2)

static  OS_MEM  *OSFPPartPtr;                                       (3)
static  INT32U    OSFPPart[OS_NTASKS_FP][OS_FP_STORAGE_SIZE / sizeof(INT32U)]; (4)

void  OSFPInit (void)
{
    INT8U   err;

#if OS_TASK_STAT_EN
    OS_TCB  *ptcb;
    void    *pblk;
#endif

    OSFPPartPtr = OSMemCreate(&OSFPPart[0][0],                      (5)
                                  OS_NTASKS_FP,
                                  OS_FP_STORAGE_SIZE,
                                  &err);

#if OS_TASK_STAT_EN && OS_TASK_CREATE_EXT_EN
    ptcb      = OSTCBPrioTbl[OS_STAT_PRIO];                         (6)
    ptcb->OSTCBOpt |= OS_TASK_OPT_SAVE_FP;                          (7)
    pblk      = OSMemGet(OSFPPartPtr, &err);                        (8)
    if (pblk != (void *)0) {                                        (9)
        ptcb->OSTCBExtPtr = pblk;                                   (10)
        OSFPSave(pblk);                                             (11)
    }
#endif
}
```

- L15.4(1) 虽然这常数并非 OSFPInit() 的实际组成部分，但我定义了它，用于确定保存 FPU 寄存器值所需的存储缓冲区数量。在此情况下，我决定缓冲区数量等于任务数量，再加上一个用于统计任务的缓冲区，如下文所述。

- L15.4(2) 80x86 FPU 需要 108 字节的存储空间。我决定分配 128 字节以供未来扩展。如果内存紧张，您可以将此值设置为 108，从而每个任务节省 20 字节。

- L15.4(3) 我们使用 µC/OS-II 内存分区来存储所有 FPU 上下文。OSFPPartPtr 是指为此目的创建的分区的指针。由于 OSFPPartPtr 被声明为 static，您的应用程序不知道它的存在。

- L15.4(4) OSFPPart[][] 是实际分区，用于存储所有任务的所有 FPU 寄存器的存储空间。您可能已经看出，此分区至少需要

(OS_MAX_TASKS + 1) * 128

字节的 RAM（即数据空间）。由于 OSFPPart[][] 被声明为 static，您的应用程序不知道它的存在。

- L15.4(5) OSFPInit() 将此分区告知 µC/OS-II。您可能记得，OSMemCreate() 将分区拆分为内存块（每个 128 字节），并将这些块链接成单链表。如果需要 FPU 存储块，我们只需调用 OSMemGet()（在 OSTaskCreateHook() 中讨论）。

- L15.4(6) 我决定更改 OS_TaskStat() 的属性，以允许其执行浮点数学运算。您可能会好奇我为什么要这样做，因为 OS_TaskStat() 不执行任何浮点运算。我这样做是因为您可能决定通过 OSTaskStatHook() 扩展 OS_TaskStat() 的功能，并可能执行浮点计算。OSFPInit() 查找统计任务的 OS_TCB 指针。

- L15.4(7) .OSTCBOpt 标志被设置，表明 OS_TaskStat() 是一个需要保存和恢复浮点寄存器的任务，因为 µC/OS-II 默认不会设置此选项。

- L15.4(8) 当 OS_TaskStat() 被切换出时，我获取一个存储缓冲区，用于保存 OS_TaskStat() 的浮点寄存器内容。

- L15.4(9) 检查无效指针始终是谨慎的做法。

- L15.4(10) FPU 存储区域的指针保存在 OS_TCB 扩展指针 .OSTCBExtPtr 中。此过程使上下文切换代码知道浮点寄存器保存在哪里。

- L15.4(11) 调用函数 OSFPSave()（参见 OS_CPU_A.ASM）以将 FPU 寄存器的当前内容存储到 pblk 指向的位置。这样做时，FPU 寄存器包含什么并不重要。重要的是要意识到，FPU 寄存器包含有效值，无论它们是什么。OSFPSave() 在第 15.05.05 节“OSFPSave()”中讨论。

您应小心，不要让代码产生任何浮点异常（例如，除以零），因为 µC/OS-II 不会对此采取任何措施。不过，可以通过在应用程序中添加范围测试代码来避免运行时异常。事实上，您应养成检查可能的除以零等情况的习惯。

## 15.04.03 OSTaskCreateHook()

清单 15.5 显示了 OSTaskCreateHook() 的代码。请回顾，OSTaskCreateHook() 由 OS_TCBInit() 调用（而 OS_TCBInit() 又由 OSTaskCreate() 或 OSTaskCreateExt() 调用）。

### 清单 15.5 OS_CPU_C.C，OSTaskCreateHook()。

```
void OSTaskCreateHook (OS_TCB *ptcb)
{
    INT8U err;
    void *pblk;

    if (ptcb->OSTCBOpt & OS_TASK_OPT_SAVE_FP) {
        pblk = OSMemGet(OSFPPartPtr, &err);
        if (pblk != (void *)0) {
            ptcb->OSTCBExtPtr = pblk;
            OSFPSave(pblk);
        }
    }
}
```

- L15.5(1) 如果您创建执行浮点计算的任务，则必须在 OSTaskCreateExt() 的 opt 参数中设置 OS_TASK_OPT_SAVE_FP 位。此选项告诉 OSTaskCreateHook() 该任务使用 FPU，因此在切换到或切出此任务期间，需要保存和恢复这些寄存器的值。

- L15.5(2) 因为我们正在创建使用 FPU 的任务，所以需要为 FPU 寄存器分配存储空间。

- L15.5(3) 同样，验证指针是个好主意。

- L15.5(4) 存储区域的指针保存在正在创建的任务的 OS_TCB 中。

- L15.5(5) 同样，调用函数 OSFPSave()（参见 OS_CPU_A.ASM）以将 FPU 寄存器的当前内容存储到 pblk 指向的位置。这样做时，FPU 寄存器包含什么并不重要。重要的是要意识到，FPU 寄存器包含有效值，无论它们是什么。OSFPSave() 在第 15.05.05 节 "OSFPSave()" 中讨论。

图 15.3 显示了 OSTaskCreateHook() 执行后某些数据结构之间的关系。

### 图 15.3 已初始化的堆栈和 FPU 寄存器存储。

OS_TCB
.OSTCBStkPtr
.OSTCBExtPtr

低内存
DS = 当前 DS
ES = 0x4444
DI = 0x3333
SI = 0x2222
BP = 0x1111
SP = 0x0000
BX = 0xBBBB
DX = 0xDDDD
CX = 0xCCCC
AX = 0xAAAA
任务偏移
任务段
PSW = 0x0202
任务偏移
任务段
pdata 偏移
pdata 段
高内存

整数寄存器
任务堆栈

来自
OSFPPart[][]
的内存块
128 字节
FPU 寄存器

## 15.04.04 OSTaskDelHook()

您可能记得，OSTaskDelHook() 由 OSTaskDel() 调用，以扩展 OSTaskDel() 的功能。因为我们在创建任务时分配了一个内存块来保存浮点寄存器的内容，所以在删除任务时需要释放该块。清单 15.6 显示了 OSTaskDelHook() 如何完成此操作。

### 清单 15.6 OS_CPU_C.C，OSTaskDelHook()。

```
void OSTaskDelHook (OS_TCB *ptcb)
{
    if (ptcb->OSTCBOpt & OS_TASK_OPT_SAVE_FP) {
        if (ptcb->OSTCBExtPtr != (void *)0) {
            OSMemPut(OSFPPartPtr, ptcb->OSTCBExtPtr);
        }
    }
}
```

- L15.6(1)
- L15.6(2) 首先，我们需要确认已分配用于浮点上下文存储的内存块。
- L15.6(3) 内存块被返回到其相应的内存分区。

## 15.04.05 OSTaskSwHook()

OSTaskSwHook() 用于扩展上下文切换代码的功能。您可能记得，OSTaskSwHook() 由 OSStartHighRdy()、任务级上下文切换函数 OSCtxSw() 和 ISR 上下文切换函数 OSIntCtxSw() 调用。清单 15.7 显示了 OSTaskSwHook() 的实现方式。

### 清单 15.7 OS_CPU_C.C，OSTaskSwHook()。

```
void OSTaskSwHook (void)
{
    INT8U err;
    void *pblk;

    if (OSRunning == TRUE) {
        if (OSTCBCur->OSTCBOpt & OS_TASK_OPT_SAVE_FP) {
            pblk = OSTCBCur->OSTCBExtPtr;
            if (pblk != (void *)0) {
                OSFPSave(pblk);
            }
        }
    }
}
```




### 清单 15.7 OS_CPU_C.C, OSTaskSwHook()。（续）

```
if (OSTCBHighRdy->OSTCBOpt & OS_TASK_OPT_SAVE_FP) {
    pblk = OSTCBHighRdy->OSTCBExtPtr;
    if (pblk != (void *)0) {
        OSFPRestore(pblk);
    }
}
```

- L15.7(1) 当 OSStartHighRdy() 调用 OSTaskSwHook() 时，它正在尝试恢复最高优先级任务的浮点寄存器内容。当调用 OSStartHighRdy() 时，OSRunning 为 FALSE，表示尚未开始多任务处理，因此 OSTaskSwHook() 不得保存浮点寄存器。

- L15.7(2) 如果 OSTaskSwHook() 由 OSCtxSw() 或 OSIntCtxSw() 调用，则表示正在切出一个任务（即挂起一个较低优先级的任务），因此我们检查该任务是否使用浮点选项创建。

- L15.7(3) 为确保万无一失，我们还检查 .OSTCBExtPtr 的内容，以确保其不包含 NULL 指针；理应不包含。

- L15.7(4) 与往常一样，我们调用 OSFPSave() 将浮点寄存器的当前内容保存到为此目的分配的内存块中。

- L15.7(5) 然后我们检查即将切入的任务（即较高优先级的任务）是否使用浮点选项创建。换句话说，该函数检查你是否告诉 OSTaskCreateExt() 该任务将执行浮点运算。

- L15.7(6) 为确保万无一失，我们还检查 .OSTCBExtPtr 的内容，以确保其不包含 NULL 指针。

- L15.7(7) 调用函数 OSFPRestore()（参见 OS_CPU_A.ASM）以从 pblk 指向的位置恢复 FPU 寄存器的当前内容。OSFPRestore() 在第 15.05.06 节“OSFPRestore()”中讨论。

## 15.04.06 OSTaskIdleHook()

OS_CPU_C.C 在此函数中不执行任何操作。

### 清单 15.8 OS_CPU_C.C, OSTaskIdleHook()。

```
void OSTaskIdleHook (void)
{
}
```

## 15.04.07 OSTaskStatHook()

OS_CPU_C.C 在此函数中不执行任何操作。有关可使用 OSTaskStatHook() 执行的操作示例，请参见第 1 章中的示例 3。

### 清单 15.9 OS_CPU_C.C, OSTaskStatHook()。

```
void OSTaskStatHook (void)
{
}
```

## 15.04.08 OSTimeTickHook()

OS_CPU_C.C 在此函数中不执行任何操作。

### 清单 15.10 OS_CPU_C.C, OSTimeTickHook()。

```
void OSTimeTickHook (void)
{
}
```

## 15.04.09 OSInitHookBegin()

OS_CPU_C.C 在此函数中不执行任何操作。

### 清单 15.11 OS_CPU_C.C, OSInitHookBegin()。

```
void OSInitHookBegin (void)
{
}
```

## 15.04.10 OSInitHookEnd()

OSInitHookEnd() 在 OSInit() 返回之前立即被调用，这意味着 OSInit() 已初始化 µC/OS-II 的内存分区服务（要使用此移植，你应在 OS_CFG.H 中将 OS_MEM_EN 设置为 1）。OSInitHook() 仅调用 OSFPInit()（参见第 15.04.02 节“OSFPInit()”），该函数负责设置用于保存每个任务浮点寄存器内容的内存分区。OSInitHookEnd() 的代码如清单 15.12 所示。

### 清单 15.12 OS_CPU_C.C, OSInitHookEnd()。

```
void OSInitHookEnd (void)
{
    OSFPInit();
}
```

## 15.04.11 OSTCBInitHook()

OS_CPU_C.C 在此函数中不执行任何操作。

### 清单 15.13 OS_CPU_C.C, OSTCBInitHook()。

```
void OSTCBInitHook (void)
{
}
```

## 15.05 OS_CPU_A.ASM

µC/OS-II 移植要求你编写四个汇编语言函数：

- OSStartHighRdy()
- OSCtxSw()
- OSIntCtxSw()
- OSTickISR()

此移植添加了名为 OSFPSave() 和 OSFPRestore() 的两个函数，它们位于 OS_CPU_A.ASM 中。这些函数分别负责在上下文切换期间保存和恢复浮点寄存器的内容。

## 15.05.01 OSStartHighRdy()

此函数由 OSStart() 调用，以启动准备运行的最高优先级任务。它与第 14 章中介绍的 OSStartHighRdy() 相同（参见第 14.05.01 节“OSStartHighRdy()”）。代码再次显示在清单 15.14 中，以方便您参考。

### 清单 15.14 OSStartHighRdy()。

```
_OSStartHighRdy PROC FAR

MOV AX, SEG _OSTCBHighRdy
MOV DS, AX
:
CALL FAR PTR _OSTaskSwHook
:
MOV AL, 1
MOV BYTE PTR DS:_OSRunning, AL
:
LES BX, DWORD PTR DS:_OSTCBHighRdy
MOV SS, ES:[BX+2]
MOV SP, ES:[BX+0]
:
```

### 清单 15.14 OSStartHighRdy()。（续）

```
POP DS
POP ES
POPA
;
IRET
_OSStartHighRdy ENDP
```

## 15.05.02 OSCtxSw()

在 80x86 处理器上，通过执行软件中断指令来完成任务级上下文切换。ISR 必须向量到 OSCtxSw()。导致 μC/OS-II 向量到 OSCtxSw() 的事件序列始于当前任务调用 μC/OS-II 提供的某项服务，这会导致较高优先级的任务准备好运行。在服务调用结束时，μC/OS-II 调用函数 OS_Sched()，该函数得出结论：当前任务不再是最重要的运行任务。OS_Sched() 将最高优先级任务的 OS_TCB 地址加载到 OSTCBHighRdy，然后通过调用宏 OS_TASK_SW() 执行软件中断指令。请注意，变量 OSTCBCur 已包含指向当前任务 OS_TCB 的指针。OSCtxSw() 的代码与第 14 章中介绍的相同，如清单 15.15 所示。由于浮点上下文切换增加了复杂性，因此再次讨论 OSCtxSw()。

### 清单 15.15 OSCtxSw()。

```
_OSCtxSw PROC FAR (1)
;
PUSHA (2)
PUSH ES
PUSH DS
;
MOV AX, SEG _OSTCBCur
MOV DS, AX
;
LES BX, DWORD PTR DS:_OSTCBCur (3)
MOV ES:[BX+2], SS
MOV ES:[BX+0], SP
;
CALL FAR PTR _OSTaskSwHook (4)
;
MOV AX, WORD PTR DS:_OSTCBHighRdy+2 (5)
MOV DX, WORD PTR DS:_OSTCBHighRdy
MOV WORD PTR DS:_OSTCBCur+2, AX
MOV WORD PTR DS:_OSTCBCur, DX
```

### 清单 15.15 OSCtxSw()。（续）

```
;
    MOV     AL, BYTE PTR DS:_OSPrioHighRdy          (6)
    MOV     BYTE PTR DS:_OSPrioCur, AL
;
    LES     BX, DWORD PTR DS:_OSTCBHighRdy          (7)
    MOV     SS, ES:[BX+2]
    MOV     SP, ES:[BX]
;
    POP     DS                                      (8)
    POP     ES
    POPA
;
    IRET                                            (9)
;
_OSCtxSw    ENDP
```

图 15.4 显示了被挂起任务和被恢复任务的堆栈帧以及 FPU 存储区域。

### 图 15.4  任务级上下文切换期间的 80x86 堆栈帧和 FPU 存储。

![](img/48effe1f78ef38c2e815fdb3029fd137_424_0.png)

F15.4(1)
L15.15(1) 在 80x86 处理器上，软件中断指令强制将 SW 寄存器压入当前任务的堆栈，随后是执行 INT 指令的任务的返回地址（先段后偏移）[即，调用 OS_TASK_SW() 的任务]。

F15.4(2)
L15.15(2) 要挂起任务的其余 CPU 寄存器保存到当前任务的堆栈上。

F15.4(3)
L15.15(3) 新堆栈帧的指针保存到任务的 OS_TCB 中。该指针由堆栈段（SS 寄存器）和堆栈指针（SP 寄存器）组成。μC/OS-II 中的 OS_TCB 组织方式是将堆栈指针放在 OS_TCB 结构的开头，以便使用汇编语言更轻松地保存和恢复堆栈指针。

F15.4(4)
F15.4(5)
L15.15(4) 然后调用任务切换钩子 OSTaskSwHook()。请注意，调用 OSTaskSwHook() 时，OSTCBCur 指向当前任务的 OS_TCB，而 OSTCBHighRdy 指向新任务的 OS_TCB。因此，你可以从 OSTaskSwHook() 访问每个任务的 OS_TCB。OSTaskSwHook() 首先将 FPU 寄存器的当前内容保存到分配给当前任务的存储区域中。该存储区域由当前任务 OS_TCB 的 .OSTCBExtPtr 字段指向。然后，将 FPU 寄存器加载到新任务存储区域中存储的值。同样，新任务的 .OSTCBExtPtr 字段指向浮点寄存器的存储区域。当然，保存和恢复取决于每个任务的 .OSTCBExtPtr 非 NULL。但是，新任务可能不需要浮点运算，因此没有为其分配任何存储区域。在这种情况下，OSTaskSwHook() 不会更改 FPU 的内容。

L15.15(5) 从 OSTaskSwHook() 返回后，OSTCBHighRdy 被复制到 OSTCBCur，因为新任务现在也是当前任务。

L15.15(6) 同样，OSPrioHighRdy 被复制到 OSPrioCur，原因相同。

F15.4(6)
L15.15(7) 此时，OSCtxSw() 使用新任务的上下文加载处理器的寄存器。此操作通过从新任务的 OS_TCB 中检索 SS 和 SP 寄存器来完成。

F15.4(7)
L15.15(8) 其余 CPU 寄存器从新任务的堆栈中弹出。

F15.4(8)
L15.15(9) 执行 IRET 指令以加载新任务的程序计数器和状态字。执行此指令后，处理器恢复执行新任务。

请注意，在 OSCtxSw() 期间以及执行 OSTaskSwHook() 期间，中断均被禁用。

## 15.05.03 OSIntCtxSw()

OSIntCtxSw() 由 OSIntExit() 调用，以从 ISR 执行上下文切换。由于 OSIntCtxSw() 从 ISR 调用，假设处理器的所有整数寄存器已正确保存到被中断任务的堆栈上。





代码如清单 15.16 所示，与第 14 章中介绍的 OSIntCtxSw() 相同。浮点寄存器由 OSTaskSwHook() 处理。图 15.5 从 OSIntCtxSw() 的角度展示了上下文切换过程。

### 图 15.5 中断级上下文切换期间的 80x86 堆栈帧和 FPU 存储

![](img/48effe1f78ef38c2e815fdb3029fd137_426_0.png)

与第 14 章一样，假设处理器接收到一个中断。还假设中断已启用。处理器完成当前指令并启动中断处理过程。

- F15.5(1) 80x86 自动将处理器的 SW 寄存器，接着是被中断任务的返回地址，压入堆栈。CPU 然后向量到相应的 ISR。µC/OS-II 要求你的 ISR 首先保存处理器的其余整数寄存器。保存寄存器后，µC/OS-II 还要求你将堆栈指针的内容保存在任务的 OS_TCB 中。

你的 ISR 然后需要调用 OSIntEnter() 或将全局变量 OSIntNesting 加一。此时，我们可以假设任务已挂起，并且如果需要，可以切换到不同的任务。

ISR 现在可以开始服务中断设备，并可能使较高优先级的任务就绪。如果 ISR 通过调用 OSFlagPost()、OSMboxPost()、OSMboxPostOpt()、OSQPostFront()、OSQPost() 或 OSQPostOpt() 向任务发送消息，则会发生此操作。如果 ISR 调用 OSTaskResume()、OSTimeTick() 或 OSTimeDlyResume()，也可以恢复较高优先级的任务。

假设 ISR 使较高优先级的任务准备好运行。µC/OS-II 要求 ISR 在完成对中断设备的服务后调用 OSIntExit()。OSIntExit() 基本上告诉 µC/OS-II，如果所有嵌套中断都已完成，是时候返回任务级代码了。换句话说，当 OSIntNesting 由 OSIntExit() 递减到 0 时，OSIntExit() 返回到任务级代码。

当 OSIntExit() 执行时，它注意到被中断的任务不再是需要运行的任务，因为现在有一个较高优先级的任务已就绪。在这种情况下，指针 OSTCBHighRdy 被指向新任务的 OS_TCB，并且 OSIntExit() 调用 OSIntCtxSw() 来执行上下文切换。

### 清单 15.16 OSIntCtxSw()。

```asm
_OSIntCtxSw PROC  FAR
;
        CALL    FAR PTR _OSTaskSwHook                     (1)
;
        MOV     AX, SEG _OSTCBCur
        MOV     DS, AX
;
        MOV     AX, WORD PTR DS:_OSTCBHighRdy+2           (2)
        MOV     DX, WORD PTR DS:_OSTCBHighRdy
        MOV     WORD PTR DS:_OSTCBCur+2, AX
        MOV     WORD PTR DS:_OSTCBCur, DX
;
        MOV     AL, BYTE PTR DS:_OSPrioHighRdy            (3)
        MOV     BYTE PTR DS:_OSPrioCur, AL
;
        LES     BX, DWORD PTR DS:_OSTCBHighRdy            (4)
        MOV     SS, ES:[BX+2]
        MOV     SP, ES:[BX]
;
        POP     DS                                          (5)
        POP     ES
        POPA
;
        IRET                                                (6)
;
_OSIntCtxSw ENDP
```

- F15.5(2)
- F15.5(3)
- L15.16(1) OSIntCtxSw() 首先要做的是调用 OSTaskSwHook()。请注意，调用 OSTaskSwHook() 时，OSTCBCur 指向当前任务的 OS_TCB，而 OSTCBHighRdy 指向新任务的 OS_TCB。因此，你可以从 OSTaskSwHook() 访问每个任务的 OS_TCB。如前所述，OSTaskSwHook() 首先将 FPU 寄存器的当前内容保存到分配给当前任务的存储区域中。该存储区域由当前任务 OS_TCB 的 .OSTCBExtPtr 字段指向。然后，FPU 寄存器加载新任务存储区域中存储的值。同样，新任务的 .OSTCBExtPtr 字段指向浮点寄存器的存储区域。

- L15.16(2) 从 OSTaskSwHook() 返回后，OSTCBHighRdy 被复制到 OSTCBCur，因为新任务现在也是当前任务。

- L15.16(3) 出于同样的原因，OSPrioHighRdy 也被复制到 OSPrioCur。

- F15.5(4)

- L15.16(4) 此时，OSCtxSw() 将处理器的寄存器加载为新任务的上下文。此操作通过从新任务的 OS_TCB 中检索 SS 和 SP 寄存器来完成。

- F15.5(5)

- L15.16(5) 其余 CPU 寄存器从堆栈中弹出。

- F15.5(6)

- L15.16(6) 执行 IRET 指令以加载新任务的程序计数器和状态字。执行此指令后，处理器恢复执行新任务。

请注意，在 OSIntCtxSw() 期间以及执行 OSTaskSwHook() 期间，中断均被禁用。

## 15.05.04 OSTickISR()

如第 15.03.05 节“OS_CPU.H，时钟频率”中所述，RTOS 的时钟频率应设置在 10 到 100Hz 之间。然而，在 PC 上，时钟中断每 54.93ms（18.20648Hz）发生一次，并由中断 CPU 的硬件定时器获得。请回顾，我将时钟频率重新编程为 200Hz，因为它是 18.20648Hz 的倍数。PC 上的时钟中断被分配给向量 0x08，但 µC/OS-II 将其重新定义，使其向量到 OSTickISR() 而不是原来的处理程序。由于此更改，PC 的时钟处理程序被保存在向量 129 (0x81) 中 [参见 PC.C，PC_DOSSaveReturn()]。然而，为了满足 DOS 的要求，PC 的处理程序每 54.93ms 被调用一次。此移植的 OSTickISR() 与第 14.05.04 节“OSTickISR()”中介绍的 OSTickISR() 相同，因此无需在此重复描述。不过，我仍在清单 15.17 中包含了代码，以方便你参考。

### 清单 15.17 OSTickISR()。

```asm
_OSTickISR PROC FAR
;
PUSHA
PUSH ES
PUSH DS
;
MOV AX, SEG(_OSIntNesting)
MOV DS, AX
INC BYTE PTR DS:_OSIntNesting
;
CMP BYTE PTR DS:_OSIntNesting, 1
```

### 清单 15.17 OSTickISR()。（续）

```asm
JNE SHORT _OSTickISR1
MOV AX, SEG(_OSTCBCur)
MOV DS, AX
LES BX, DWORD PTR DS:_OSTCBCur
MOV ES:[BX+2], SS
MOV ES:[BX+0], SP
;
_OSTickISR1:
MOV AX, SEG(_OSTickDOSCtr)
MOV DS, AX
DEC BYTE PTR DS:_OSTickDOSCtr
CMP BYTE PTR DS:_OSTickDOSCtr, 0
JNE SHORT _OSTickISR2
;
MOV BYTE PTR DS:_OSTickDOSCtr, 11
INT 081H
JMP SHORT _OSTickISR3
_OSTickISR2:
MOV AL, 20H
MOV DX, 20H
OUT DX, AL
;
_OSTickISR3:
CALL FAR PTR _OStimeTick
;
CALL FAR PTR _OSIntExit
;
POP DS
POP ES
POPA
;
IRET
;
_OSTickISR ENDP
```

## 15.05.05 OSFPSave()

OSFPSave() 通常不是 µC/OS-II 移植的一部分。OSFPSave() 基本上获取浮点寄存器的内容，并将其保存到传递给 OSFPSave() 的地址。OSFPSave() 从 C 调用，但用汇编语言编写，因为该函数必须执行 C 中不可用的 FPU 指令。OSFPSave() 由 C 函数 OSFInit()、OSTaskCreateHook() 和 OSTaskSwHook() 按以下方式调用

`OSFPSave(void *pblk);`

其中 pblk 是足够大以容纳 FPU 上下文的存储区域的地址，且必须至少为 108 字节。清单 15.18 显示了 OSFPSave() 的代码。

### 清单 15.18 OSFPSave()。

```asm
_OSFPSave PROC FAR
;
PUSH BP (1)
MOV BP,SP
PUSH ES
PUSH BX
;
LES BX, DWORD PTR [BP+6] (2)
;
FSAVE ES:[BX] (3)
;
POP BX (4)
POP ES
POP BP
;
RET (5)
;
_OSFPSave ENDP
```

- L15.18(1) OSFPSave() 将整数寄存器保存到当前任务的堆栈上，因为该函数需要它们。
- L15.18(2) 作为参数传递给 OSFPSave() 的指针被加载到 ES:BX。
- L15.18(3) 执行 FPU 指令 FSAVE。该指令将 FPU 的完整上下文（108 字节）保存到 ES:BX 中找到的地址。
- L15.18(4) 临时寄存器从堆栈中检索。
- L15.18(5) OSFPSave() 返回到其调用者。

## 15.05.06 OSFPRestore()

OSFPRestore() 也通常不是 µC/OS-II 移植的一部分。OSFPRestore() 基本上将 FPU 寄存器加载为由传递给 OSFPRestore() 的地址所指向的内存缓冲区的内容。OSFPRestore() 从 C 调用，但用汇编语言编写，因为该函数必须执行 C 中不可用的 FPU 指令。OSFPRestore() 仅由 OSTaskSwHook() 按以下方式调用

`OSFPRestore(void *pblk);`

其中 pblk 是足够大以容纳 FPU 上下文的存储区域的地址，且必须至少为 108 字节。清单 15.19 显示了 OSFPRestore() 的代码。

### 清单 15.19 OSFPRestore()。

```asm
_OSFPRestore PROC FAR
;
        PUSH    BP              (1)
        MOV     BP,SP
        PUSH    ES
        PUSH    BX
;
        LES     BX, DWORD PTR [BP+6]      (2)
;
        FRSTOR  ES:[BX]                   (3)
;
        POP     BX                        (4)
        POP     ES
        POP     BP
;
        RET                               (5)
;
_OSFPRestore ENDP
```

- L15.19(1) OSFPRestore() 将整数寄存器保存到当前任务的堆栈上，因为该函数需要它们。
- L15.19(2) 作为参数传递给 OSFPRestore() 的指针被加载到 ES:BX。
- L15.19(3) 执行 FPU 指令 FRSTOR。该指令将 ES:BX 指向的内存位置的内容加载到 FPU 中。
- L15.19(4) 临时寄存器从堆栈中检索。
- L15.19(5) OSFPRestore() 返回到其调用者。

## 15.06 内存使用

本章中与第 14 章提供的代码相比，唯一更改的代码是 OS_CPU_A.ASM、OS_CPU_C.C 和 OS_CPU.H。这些文件仅增加了额外 164 字节的代码空间（ROM）。





你 **必须** 包含 OSTaskCreateExt() 的代码（在 OS_CFG.H 中将 OS_TASK_CREATE_EXT 设置为 1）和内存管理服务（在 OS_CFG.H 中将 OS_MEM_EN 设置为 1），因为如果没有它们，此移植将无法工作。

关于数据空间，此移植为每个执行浮点运算的任务需要一个 128 字节的内存缓冲区（尽管我们只需要 108 字节）。

注意：此移植的电子表格位于随附光盘中；请参见：
`\SOFTWARE\uCOS-II\Ix86L-FP\BC45\DOC\80x86L-FP-ROM-RAM.XLS`
使用此文件需要 Microsoft Office 2000（或更高版本）的 Microsoft Excel。该电子表格允许你根据所选选项进行假设性场景分析。你可以更改配置值（红色显示）并查看它们如何影响 80x86 上 µC/OS-II 的 ROM 和 RAM 使用情况。对于 ???_EN 值，你 **必须** 使用 0 或 1。

与第 14 章一样，我配置了 Borland 编译器以生成最快的代码。显示的字节数并非旨在精确，而只是为了让你大致了解 µC/OS-II 服务组中每个服务所需的代码空间。

该电子表格还会根据 OS_CFG.H 中 OS_ARG_CHK_EN 的值显示代码大小的差异。你无需更改 OS_ARG_CHK_EN 的值即可查看差异。

Data 列不那么直观。请注意，空闲任务和统计任务的堆栈均已设置为 1,024 字节（1KB）。根据你自己的需求，这些数字可能更高或更低。至少，如果你配置了最大任务数（62 个应用程序任务），µC/OS-II 约需要 3,500 字节的 RAM 用于 µC/OS-II 内部数据结构。我添加了一个条目，用于指定可以执行浮点运算的任务数量。请记住，每个此类任务都需要一个 128 字节的缓冲区。始终会分配一个缓冲区，因为我修改了统计任务以允许浮点运算。

如果你使用 80x86 处理器，内存通常不会受到太多限制，因此 µC/OS-II 很可能不会是内存的最大使用者。

# µC/OS-II 参考手册

本章提供 µC/OS-II 服务的参考。每个用户可访问的内核服务均按字母顺序介绍。每个服务提供以下信息：

- 简要描述
- 函数原型
- 源代码文件名
- 启用服务代码所需的 #define 常量
- 传递给函数的参数描述
- 返回值描述
- 使用服务的特定注意事项和警告
- 一个或两个如何使用函数的示例

## OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL()

| 章节 | 文件 | 调用来源 | 代码启用方式 |
|---|---|---|---|
| 3 | OS_CPU.H | 任务或 ISR | 不适用 |

OS_ENTER_CRITICAL() 和 OS_EXIT_CRITICAL() 是用于分别禁用和启用处理器中断的宏。

### 参数

无

### 返回值

无

### 注意/警告

- 这些宏必须成对使用。
- 如果 OS_CRITICAL_METHOD 设置为 3，则假设你的代码已为类型为 OS_CPU_SR 的变量分配了局部存储，该变量名为 cpu_sr，如下所示

```c
#if OS_CRITICAL_METHOD == 3       /* Allocate storage for CPU status register */
    OS_CPU_SR  cpu_sr;
#endif
```

### 示例

```c
void  TaskX(void *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif

    for (;;) {
        .
        .
        OS_ENTER_CRITICAL();      /* Disable interrupts           */
        .                         /* Access critical code         */
        OS_EXIT_CRITICAL();       /* Enable interrupts            */
        .
        .
    }
}
```

## OSFlagAccept()

```c
OS_FLAGS OSFlagAccept(OS_FLAG_GRP *pgrp,
OS_FLAGS flags,
INT8U wait_type,
INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用方式 |
|---|---|---|---|
| 9 | OS_FLAG.C | 任务 | OS_FLAG_EN && OS_FLAG_ACCEPT_EN |

OSFlagAccept() 允许你检查事件标志组中一组位的状态，以判断其是被置位还是被清除。你的应用程序可以检查 **任意** 位是否被置位/清除，或 **所有** 位是否被置位/清除。该函数的行为与 OSFlagPend() 完全相同，只不过如果所需的事件标志不存在，调用者不会阻塞。

### 参数

- **pgrp**: 指向事件标志组的指针。创建事件标志组时，此指针会返回给你的应用程序 [请参见 OSFlagCreate()]。
- **flags**: 一个位模式，指示你希望检查哪些位（即标志）。通过在 `flags` 中设置相应的位来指定所需的位。
- **wait_type**: 指定你希望 **所有** 位被置位/清除，还是 **任意** 位被置位/清除。你可以指定以下参数：
  - OS_FLAG_WAIT_CLR_ALL: 检查 `flags` 中 **所有** 位是否为清除状态（0）
  - OS_FLAG_WAIT_CLR_ANY: 检查 `flags` 中 **任意** 位是否为清除状态（0）
  - OS_FLAG_WAIT_SET_ALL: 检查 `flags` 中 **所有** 位是否为置位状态（1）
  - OS_FLAG_WAIT_SET_ANY: 检查 `flags` 中 **任意** 位是否为置位状态（1）
  如果你希望调用会消耗事件标志，可以添加 OS_FLAG_CONSUME。例如，要等待组中 **任意** 标志，然后清除存在的标志，请将 `wait_type` 设置为 OS_FLAG_WAIT_SET_ANY + OS_FLAG_CONSUME
- **err**: 指向错误代码的指针，可以是以下值之一：
  - OS_NO_ERR: 无错误
  - OS_ERR_EVENT_TYPE: 你没有指向事件标志组
  - OS_FLAG_ERR_WAIT_TYPE: 你没有指定正确的 `wait_type` 参数。
  - OS_FLAG_INVALID_PGRP: 你传递了一个 NULL 指针，而不是事件标志句柄。
  - OS_FLAG_ERR_NOT_RDY: 你正在等待的所需标志不可用。

### 返回值

事件标志组中标志的状态。

### 注意/警告

- 必须在使用事件标志组之前将其创建。
- 如果所需标志不存在，此函数 **不会** 阻塞。

### 示例

```c
#define ENGINE_OIL_PRES_OK 0x01
#define ENGINE_OIL_TEMP_OK 0x02
#define ENGINE_START 0x04

OS_FLAG_GRP *EngineStatus;

void Task (void *pdata)
{
    INT8U err;
    OS_FLAGS value;

    pdata = pdata;
    for (;;) {
        value = OSFlagAccept(EngineStatus,
                             ENGINE_OIL_PRES_OK + ENGINE_OIL_TEMP_OK,
                             OS_FLAG_WAIT_SET_ALL,
                             &err);

        switch (err) {
            case OS_NO_ERR:
                /* Desired flags are available */
                break;

            case OS_FLAG_ERR_NOT_RDY:
                /* The desired flags are NOT available */
                break;
        }
    }
}
```

## OSFlagCreate()

```c
OS_FLAG_GRP *OSFlagCreate(OS_FLAGS flags, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用方式 |
|---|---|---|---|
| 9 | OS_FLAG.C | 任务或启动代码 | OS_FLAG_EN |

OSFlagCreate() 用于创建和初始化事件标志组。

### 参数

- **flags**: 包含要存储在事件标志组中的初始值。
- **err**: 指向用于保存错误代码的变量的指针。错误代码可以是以下值之一：
  - OS_NO_ERR: 如果调用成功且事件标志组已创建。
  - OS_ERR_CREATE_ISR: 如果你尝试从 ISR 创建事件标志组。
  - OS_FLAG_GRP_DEPLETED: 如果没有更多事件标志组可用。你需要增加 OS_CFG.H 中 OS_MAX_FLAGS 的值。

### 返回值

如果有可用的空闲事件标志组，则返回指向事件标志组的指针。如果没有可用的事件标志组，OSFlagCreate() 返回 NULL 指针。

### 注意/警告

- 事件标志组必须由本函数创建，之后才能被其他服务使用。

### 示例

```c
OS_FLAG_GRP *EngineStatus;

void main (void)
{
    INT8U err;

    .

    OSInit();   /* Initialize uC/OS-II */

    .

    /* Create a flag group containing the engine's status */
    EngineStatus = OSFlagCreate(0x00, &err);

    .

    OSStart(); /* Start Multitasking */
}
```





## OSFlagDel()

```
OS_FLAG_GRP *OSFlagDel(OS_FLAG_GRP *pgrp, INT8U opt, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 9 | OS_FLAG.C | 任务 | OS_FLAG_EN 和 OS_FLAG_DEL_EN |

OSFlagDel() 用于删除事件标志组。使用此函数很危险，因为多个任务可能依赖于事件标志组的存在。你应始终非常小心地使用此函数。一般来说，在删除事件标志组之前，必须先删除所有访问该事件标志组的任务。

### 参数

- **pgrp**: 指向事件标志组的指针。创建事件标志组时，此指针会返回给你的应用程序 [参见 OSFlagCreate()]。
- **opt**: 指定是仅在没有挂起任务时才删除事件标志组 (OS_DEL_NO_PEND)，还是无论任务是否挂起始终删除事件标志组 (OS_DEL_ALWAYS)。在此情况下，所有挂起的任务都会被就绪。
- **err**: 指向用于保存错误代码的变量的指针。错误代码可以是以下之一：
  - OS_NO_ERR: 调用成功且事件标志组已被删除。
  - OS_ERR_DEL_ISR: 如果你尝试从 ISR 中删除事件标志组。
  - OS_FLAG_INVALID_PGRP: 如果在 pgrp 中传递 NULL 指针。
  - OS_ERR_EVENT_TYPE: 如果 pgrp 不指向事件标志组。
  - OS_ERR_INVALID_OPT: 如果你未在 opt 参数中指定上述两个选项之一。
  - OS_ERR_TASK_WAITING: 如果有一个或多个任务正在等待事件标志组，且你指定了 OS_DEL_NO_PEND。

### 返回值

如果事件标志组被删除，则返回 NULL 指针；如果事件标志组未被删除，则返回 pgrp。在后一种情况下，你需要检查错误代码以确定错误原因。

### 注意/警告

- 你应谨慎使用此调用，因为其他任务可能期望事件标志组存在。
- 此调用可能会长时间禁用中断。中断禁用时间与等待事件标志组的任务数量成正比。

### Example

```
OS_FLAG_GRP *EngineStatusFlags;

void Task (void *pdata)
{
    INT8U   err;
    OS_FLAG_GRP *pgrp;

    pdata = pdata;
    while (1) {
        .
        .
        .
        pgrp = OSFlagDel(EngineStatusFlags, OS_DEL_ALWAYS, &err);
        if (pgrp == (OS_FLAG_GRP *)0) {
            /* The event flag group was deleted */
        }
        .
        .
        .
    }
}
```

## OSFlagPend()

```
OS_FLAGS OSFlagPend(OS_FLAG_GRP *pgrp,
    OS_FLAGS flags,
    INT8U wait_type,
    INT16U timeout,
    INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 9 | OS_FLAG.C | 仅任务 | OS_FLAG_EN |

OSFlagPend() 用于让任务等待事件标志组中一组条件（即事件或位）被设置（或清除）。你的应用程序可以等待**任意**条件被设置或清除，或等待**所有**条件被设置或清除。如果调用任务所需的事件不可用，则调用任务将被阻塞，直到所需条件满足或指定的超时时间到期。

### 参数

- **pgrp**: 指向事件标志组的指针。创建事件标志组时，此指针会返回给你的应用程序 [参见 OSFlagCreate()]。
- **flags**: 是一个位模式，指示你希望检查哪些位（即标志）。你想要的位通过在 flags 中设置相应位来指定。
- **wait_type**: 指定你希望**所有**位被设置/清除，还是**任意**位被设置/清除。你可以指定以下参数：
  - OS_FLAG_WAIT_CLR_ALL: 检查 `flags` 中**所有**位是否为清除 (0)
  - OS_FLAG_WAIT_CLR_ANY: 检查 `flags` 中**任意**位是否为清除 (0)
  - OS_FLAG_WAIT_SET_ALL: 检查 `flags` 中**所有**位是否为设置 (1)
  - OS_FLAG_WAIT_SET_ANY: 检查 `flags` 中**任意**位是否为设置 (1)
  - 你还可以通过向 `wait_type` 添加 `OS_FLAG_CONSUME` 来指定是否消耗标志。例如，要等待组中**任意**标志，然后**清除**满足条件的标志，请将 `wait_type` 设置为 `OS_FLAG_WAIT_SET_ANY + OS_FLAG_CONSUME`
- **err**: 是指向错误代码的指针，可以是：
  - OS_NO_ERR: 无错误。
  - OS_ERR_PEND_ISR: 你尝试从 ISR 调用 OSFlagPend，这是不允许的。
  - OS_FLAG_INVALID_PGRP: 你传递了 NULL 指针而不是事件标志句柄。
  - OS_ERR_EVENT_TYPE: 你没有指向事件标志组。
  - OS_TIMEOUT: 标志在指定的时间内不可用。
  - OS_FLAG_ERR_WAIT_TYPE: 你没有指定正确的 `wait_type` 参数。

### 返回值

事件标志组中标志的值（在被消耗后，如果指定了 OS_FLAG_CONSUME），或 OSFlagPend() 返回前标志的状态。如果发生超时，OSFlagPend() 返回 0。

### 注意/警告

- 事件标志组必须在使用前创建。

### Example

```
#define ENGINE_OIL_PRES_OK 0x01
#define ENGINE_OIL_TEMP_OK 0x02
#define ENGINE_START 0x04

OS_FLAG_GRP *EngineStatus;

void Task (void *pdata)
{
    INT8U err;
    OS_FLAGS value;

    pdata = pdata;
    for (;;) {
        value = OSFlagPend(EngineStatus,
                           ENGINE_OIL_PRES_OK + ENGINE_OIL_TEMP_OK,
                           OS_FLAG_WAIT_SET_ALL + OS_FLAG_CONSUME,
                           10,
                           &err);
        switch (err) {
            case OS_NO_ERR:
            /* Desired flags are available */
            break;

            case OS_TIMEOUT:
            /* The desired flags were NOT available before 10 ticks occurred */
            break;
        }
    }
}
```

## OSFlagPost()

```
OS_FLAGS OSFlagPost(OS_FLAG_GRP *pgrp,
OS_FLAGS flags,
INT8U opt,
INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 9 | OS_FLAG.C | 任务或 ISR | OS_FLAG_EN |

通过调用 OSFlagPost() 来设置或清除事件标志位。要设置或清除的位在位掩码中指定。OSFlagPost() 会就绪每个其所需位由此调用满足的任务。你可以设置或清除已经设置或清除的位。

### 参数

- **pgrp**: 指向事件标志组的指针。创建事件标志组时，此指针会返回给你的应用程序 [参见 OSFlagCreate()]。
- **flags**: 指定你希望设置或清除哪些位。如果 opt 为 OS_FLAG_SET，则 flags 中每个设置的位都会设置事件标志组中的相应位。例如，要设置位 0、4 和 5，请将 flags 设置为 0x31（注意，位 0 是最低有效位）。如果 opt 为 OS_FLAG_CLR，则 flags 中每个设置的位都会清除事件标志组中的相应位。例如，要清除位 0、4 和 5，请将 flags 指定为 0x31（注意，位 0 是最低有效位）。
- **opt**: 指示标志是设置 (OS_FLAG_SET) 还是清除 (OS_FLAG_CLR)。
- **err**: 是指向错误代码的指针，可以是：
  - OS_NO_ERR: 调用成功。
  - OS_FLAG_INVALID_PGRP: 你传递了 NULL 指针。
  - OS_ERR_EVENT_TYPE: 你没有指向事件标志组。
  - OS_FLAG_INVALID_OPT: 你指定了无效选项。

### 返回值

事件标志的新值。

### 注意/警告

- 事件标志组必须在使用前创建。
- 此函数的执行时间取决于等待事件标志组的任务数量。但是，执行时间是确定性的。
- 中断禁用的时间量也取决于等待事件标志组的任务数量。

### Example

```
#define ENGINE_OIL_PRES_OK 0x01
#define ENGINE_OIL_TEMP_OK 0x02
#define ENGINE_START 0x04

OS_FLAG_GRP *EngineStatusFlags;

void TaskX (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSFlagPost(EngineStatusFlags, ENGINE_START, OS_FLAG_SET, &err);
        .
        .
    }
}
```





## OSFlagQuery()

```c
OS_FLAGS OSFlagQuery(OS_FLAG_GRP *pgrp, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 9 | OS_FLAG.C | 任务或 ISR | OS_FLAG_EN && OS_FLAG_QUERY_EN |

OSFlagQuery() 用于获取组中事件标志的当前值。此时，此函数 **不** 返回等待事件标志组的任务列表。

### 参数

- pgrp
  是指向事件标志组的指针。创建事件标志组时，此指针会返回给您的应用程序 [参见 OSFlagCreate()]。

- err
  是指向错误代码的指针，可以是：

  - OS_NO_ERR
    调用成功。

  - OS_FLAG_INVALID_PGRP
    您传递了一个 NULL 指针。

  - OS_ERR_EVENT_TYPE
    您没有指向事件标志组。

### 返回值

事件标志组中标志的状态。

### 注意/警告

- 1. 要查询的事件标志组必须已创建。
- 2. 您可以从 ISR 中调用此函数。

### 示例

```c
OS_FLAG_GRP *EngineStatusFlags;

void Task (void *pdata)
{
    OS_FLAGS flags;
    INT8U   err;

    pdata = pdata;
    for (;;) {
        .
        .
        .
        flags = OSFlagQuery(EngineStatusFlags, &err);
        .
        .
    }
}
```

## OSInit()

```c
void OSInit(void);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 3 | OS_CORE.C | 仅启动代码 | N/A |

OSInit() 初始化 µC/OS-II，并且必须在调用 OSStart() 之前调用，OSStart() 实际启动多任务。

### 参数

无

### 返回值

无

### 注意/警告

- 1. OSInit() 必须在 OSStart() 之前调用。

### 示例

```c
void main (void)
{
.
.
.
OSInit(); /* Initialize uC/OS-II */
.
.
.
OSStart(); /* Start Multitasking */
}
```

## OSIntEnter()

```c
void OSIntEnter(void);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 3 | OS_CORE.C | 仅 ISR | N/A |

OSIntEnter() 通知 µC/OS-II 正在处理 ISR，这使 µC/OS-II 能够跟踪中断嵌套。OSIntEnter() 与 OSIntExit() 配合使用。

### 参数

无

### 返回值

无

### 注意/警告

- 1. 此函数不得由任务级代码调用。
- 2. 您可以直接在 ISR 中递增中断嵌套计数器 (OSIntNesting)，以避免函数调用/返回的开销。在 ISR 中递增 OSIntNesting 是安全的，因为假设在需要递增 OSIntNesting 时中断已被禁用。
- 3. 您可以将中断嵌套深度最多嵌套 255 级。

### 示例 1

(Intel 80x86, 实模式，大模型)

使用 OSIntEnter() 以与 µC/OS 保持向后兼容性。

```asm
ISRx PROC FAR
PUSHA ; Save interrupted task's context
PUSH ES
PUSH DS
;
CALL FAR PTR _OSIntEnter ; Notify µC/OS-II of start of ISR
.
.
POP DS ; Restore processor registers
POP ES
POPA
IRET ; Return from interrupt
ISRx ENDP
```

### 示例 2

(Intel 80x86, 实模式，大模型)

```asm
ISRx    PROC    FAR
            PUSHA                   ; Save interrupted task's context
            PUSH    ES
            PUSH    DS
;
            MOV     AX, SEG(_OSIntNesting)  ; Reload DS
            MOV     DS, AX
;
            INC     BYTE PTR _OSIntNesting  ; Notify uC/OS-II of start of ISR
            .
            .
            .
            POP     DS                ; Restore processor registers
            POP     ES
            POPA
            IRET                      ; Return from interrupt
    ISRx    ENDP
```

## OSIntExit()

```c
void OSIntExit(void);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 3 | OS_CORE.C | 仅 ISR | N/A |

OSIntExit() 通知 µC/OS-II ISR 已完成，这使 µC/OS-II 能够跟踪中断嵌套。OSIntExit() 与 OSIntEnter() 配合使用。当最后一个嵌套中断完成时，OSIntExit() 会确定是否有更高优先级的任务准备运行，在这种情况下，中断将返回到更高优先级的任务，而不是被中断的任务。

### 参数

无

### 返回值

无

### 注意/警告

- 1. 此函数不得由任务级代码调用。此外，如果您决定递增 OSIntNesting，仍然需要调用 OSIntExit()。

### 示例

(Intel 80x86, 实模式，大模型)

```asm
ISRx    PROC    FAR
            PUSHA              ; Save processor registers
            PUSH    ES
            PUSH    DS
            .
            .
            CALL    FAR PTR _OSIntExit ; Notify µC/OS-II of end of ISR
            POP     DS            ; Restore processor registers
            POP     ES
            POPA
            IRET                  ; Return to interrupted task
ISRx    ENDP
```

## OSMboxAccept()

```c
void *OSMboxAccept(OS_EVENT *pevent);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 10 | OS_MBOX.C | 任务或 ISR | OS_MBOX_EN && OS_MBOX_ACCEPT_EN |

OSMboxAccept() 允许您查看所需邮箱中是否有可用消息。与 OSMboxPend() 不同，如果没有可用消息，OSMboxAccept() 不会挂起调用任务。换句话说，OSMboxAccept() 是非阻塞的。如果有可用消息，则消息将返回给您的应用程序，并且邮箱内容将被清除。此调用通常由 ISR 使用，因为 ISR 不允许在邮箱处等待消息。

### 参数

- pevent 是接收消息的邮箱指针。创建邮箱时，此指针会返回给您的应用程序 [参见 OSMboxCreate()]。

### 返回值

如果有可用消息，则返回指向消息的指针；如果邮箱不包含消息，则返回 NULL。

### 注意/警告

- 1. 使用邮箱前必须先创建它们。

### 示例

```c
OS_EVENT *CommMbox;

void Task (void *pdata)
{
    void *msg;

    pdata = pdata;
    for (;;) {
        msg = OSMboxAccept(CommMbox); /* Check mailbox for a message */
        if (msg != (void *)0) {
            .
            .
            /* Message received, process */
        } else {
            .
            .
            /* Message not received, do .. */
            /* .. something else */
        }
        .
        .
    }
}
```

## OSMboxCreate()

```c
OS_EVENT *OSMboxCreate(void *msg);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 10 | OS_MBOX.C | 任务或启动代码 | OS_MBOX_EN |

OSMboxCreate() 创建并初始化一个邮箱。邮箱允许任务或 ISR 将指针大小的变量（消息）发送给一个或多个任务。

### 参数

msg 用于初始化邮箱的内容。当 msg 为 NULL 指针时，邮箱为空。当 msg 非 NULL 时，邮箱最初包含一条消息。

### 返回值

指向分配给邮箱的事件控制块的指针。如果没有可用的事件控制块，OSMboxCreate() 返回一个 NULL 指针。

### 注意/警告

- 1. 使用邮箱前必须先创建它们。

### 示例

```c
OS_EVENT *CommMbox;

void main (void)
{
    .
    .
    .
    OSInit();                          /* Initialize uC/OS-II */
    .
    .
    .
    CommMbox = OSMboxCreate((void *)0); /* Create COMM mailbox */
    OSStart();                         /* Start Multitasking */
}
```

## OSMboxDel()

```c
OS_EVENT *OSMboxDel(OS_EVENT *pevent, INT8U opt, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 10 | OS_MBOX.C | 任务 | OS_MBOX_EN 和 OS_MBOX_DEL_EN |

OSMboxDel() 用于删除消息邮箱。此函数使用起来很危险，因为多个任务可能会尝试访问已删除的邮箱。您应始终非常小心地使用此函数。一般来说，在删除邮箱之前，必须先删除所有可以访问该邮箱的任务。

### 参数

- **pevent**: 是指向邮箱的指针。创建邮箱时，此指针会返回给您的应用程序 [参见 OSMboxCreate()]。
- **opt**: 指定您是否只希望在没有挂起任务时删除邮箱 (OS_DEL_NO_PEND)，或者是否无论任务是否挂起都始终删除邮箱 (OS_DEL_ALWAYS)。在这种情况下，所有挂起的任务都将就绪。
- **err**: 是指向用于保存错误代码的变量的指针。错误代码可以是以下之一：
  - OS_NO_ERR: 如果调用成功且邮箱已被删除。
  - OS_ERR_DEL_ISR: 如果您尝试从 ISR 删除邮箱。
  - OS_ERR_INVALID_OPT: 如果您未在 opt 参数中指定上述两个选项之一。
  - OS_ERR_TASK_WAITING: 有一个或多个任务正在等待邮箱。
  - OS_ERR_EVENT_TYPE: 如果 pevent 未指向邮箱。
  - OS_ERR_PEVENT_NULL: 如果没有更多可用的 OS_EVENT 结构。

### 返回值

如果邮箱被删除，则返回 NULL 指针；如果未删除邮箱，则返回 pevent。在后一种情况下，您需要检查错误代码以确定原因。

### 注意/警告

- 1. 您应谨慎使用此调用，因为其他任务可能期望邮箱存在。
- 2. 当挂起的任务被就绪时，中断被禁用，这意味着中断延迟取决于等待邮箱的任务数量。
- 3. OSMboxAccept() 的调用者不知道邮箱已被删除。





## Example

```
OS_EVENT *DispMbox;

void Task (void *pdata)
{
    INT8U err;

    pdata = pdata;
    while (1) {
        .
        .
        DispMbox = OSMboxDel(DispMbox, OS_DEL_ALWAYS, &err);
        if (DispMbox == (OS_EVENT *)0) {
            /* Mailbox has been deleted */
        }
        .
        .
    }
}
```

## OSMboxPend()

```
void *OSMboxPend(OS_EVENT *pevent, INT16U timeout, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 10 | OS_MBOX.C | 仅任务 | OS_MBOX_EN |

OSMboxPend() 在任务期望接收消息时使用。消息由 ISR 或另一个任务发送到该任务。接收到的消息是指针大小的变量，其用途特定于应用程序。如果在调用 OSMboxPend() 时邮箱中存在消息，则检索消息，清空邮箱，并将检索到的消息返回给调用者。如果邮箱中没有消息，OSMboxPend() 会挂起当前任务，直到接收到消息或用户指定的超时过期。如果向邮箱发送消息且多个任务正在等待该消息，µC/OS-II 会恢复等待运行的最高优先级任务。通过 OSTaskSuspend() 挂起的等待任务可以接收消息。但是，该任务将保持挂起状态，直到通过调用 OSTaskResume() 恢复。

### 参数

**pevent** 是接收消息的邮箱指针。创建邮箱时，此指针会返回给您的应用程序 [参见 OSMboxCreate()]。

**timeout** 允许任务在指定的时钟滴答数内未从邮箱接收到消息时恢复执行。超时值为 0 表示任务希望永久等待消息。最大超时为 65,535 个时钟滴答。超时值与时钟滴答不同步。超时计数从下一个时钟滴答开始递减，这可能会立即发生。

**err** 是指向保存错误代码的变量的指针。OSMboxPend() 将 *err 设置为以下值之一：

- OS_NO_ERR：已接收到消息。
- OS_TIMEOUT：在指定的超时期间内未接收到消息。
- OS_ERR_EVENT_TYPE：pevent 未指向邮箱。
- OS_ERR_PEND_ISR：从 ISR 调用此函数且 µC/OS-II 将其挂起时。通常，您不应从 ISR 调用 OSMboxPend()，但 µC/OS-II 无论如何都会检查此情况。
- OS_ERR_PEVENT_NULL：pevent 为 NULL 指针。

### 返回值

OSMboxPend() 返回由任务或 ISR 发送的消息，并将 *err 设置为 OS_NO_ERR。如果在指定的超时期间内未接收到消息，则返回的消息为 NULL 指针，并将 *err 设置为 OS_TIMEOUT。

### 注意/警告

- 邮箱必须在使用前创建。
- 您不应从 ISR 调用 OSMboxPend()。

## Example

```
OS_EVENT *CommMbox;

void CommTask(void *pdata)
{
    INT8U err;
    void *msg;

    pdata = pdata;
    for (;;) {
        .
        .
        .
        msg = OSMboxPend(CommMbox, 10, &err);
        if (err == OS_NO_ERR) {
            .
            .   /* Code for received message */
            .
        } else {
            .
            .   /* Code for message not received within timeout */
            .
        }
        .
        .
    }
}
```

## OSMboxPost()

```
INT8U OSMboxPost(OS_EVENT *pevent, void *msg);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 10 | OS_MBOX.C | 任务或 ISR | OS_MBOX_EN & OS_MBOX_POST_EN |

OSMboxPost() 通过邮箱向任务发送消息。消息是指针大小的变量，其用途特定于应用程序。如果邮箱中已有消息，则返回错误代码，指示邮箱已满。OSMboxPost() 随即立即返回给调用者，消息不会放入邮箱。如果有任务正在邮箱处等待消息，则等待的最高优先级任务接收消息。如果等待消息的任务优先级高于发送消息的任务，则恢复高优先级任务，并挂起发送消息的任务。换句话说，会发生上下文切换。

### 参数

- **pevent**：是消息存入的邮箱指针。创建邮箱时，此指针会返回给您的应用程序 [参见 OSMboxCreate()]。
- **msg**：是发送到任务的实际消息。msg 是指针大小的变量，且特定于应用程序。您绝不能发布 NULL 指针，因为该指针表示邮箱为空。

### 返回值

OSMboxPost() 返回以下错误代码之一：

- OS_NO_ERR：消息已存入邮箱。
- OS_MBOX_FULL：邮箱已包含消息。
- OS_ERR_EVENT_TYPE：pevent 未指向邮箱。
- OS_ERR_PEVENT_NULL：pevent 为 NULL 指针。
- OS_ERR_POST_NULL_PTR：您正在尝试发布 NULL 指针。按惯例，NULL 指针不应指向任何内容。

### 注意/警告

- 邮箱必须在使用前创建。
- 您绝不能发布 NULL 指针，因为该指针表示邮箱为空。

## Example

```
OS_EVENT *CommMbox;
INT8U CommRxBuf[100];

void CommTaskRx (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSMboxPost(CommMbox, (void *)&CommRxBuf[0]);
        .
        .
    }
}
```

## OSMboxPostOpt()

```
INT8U OSMboxPostOpt(OS_EVENT *pevent, void *msg, INT8U opt);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 10 | OS_MBOX.C | 任务或 ISR | OS_MBOX_EN 和 OS_MBOX_POST_OPT_EN |

OSMboxPostOpt() 的工作方式与 OSMboxPost() 类似，但它允许您将消息发布到 **多个** 任务。换句话说，OSMboxPostOpt() 允许将发布的消息广播到邮箱上等待的 **所有** 任务。OSMboxPostOpt() 实际上可以替代 OSMboxPost()，因为它可以模拟 OSMboxPost()。

OSMboxPostOpt() 用于通过邮箱向任务发送消息。消息是指针大小的变量，其用途特定于应用程序。如果邮箱中已有消息，则返回错误代码，指示邮箱已满。OSMboxPostOpt() 随即立即返回给调用者，消息不会放入邮箱。如果有任务正在邮箱处等待消息，OSMboxPostOpt() 允许您将消息发布到邮箱上等待的最高优先级任务（opt 设置为 OS_POST_OPT_NONE）或邮箱上等待的 **所有** 任务（opt 设置为 OS_POST_OPT_BROADCAST）。在任一情况下，都会发生调度，并且如果接收消息的任何任务优先级高于发布消息的任务，则恢复高优先级任务，并挂起发送任务。换句话说，会发生上下文切换。

### 参数

- **pevent**：是邮箱指针。创建邮箱时，此指针会返回给您的应用程序 [参见 OSMboxCreate()]。
- **msg**：是发送到任务（们）的实际消息。msg 是指针大小的变量，且特定于应用程序。您绝不能发布 NULL 指针，因为该指针表示邮箱为空。
- **opt**：指定您是希望将消息发送到邮箱上等待的最高优先级任务（当 opt 设置为 OS_POST_OPT_NONE 时），还是发送到邮箱上等待的 **所有** 任务（当 opt 设置为 OS_POST_OPT_BROADCAST 时）。

### 返回值

**err** 是指向用于保存错误代码的变量的指针。错误代码可以是以下值之一：

- OS_NO_ERR：调用成功且消息已发送。
- OS_MBOX_FULL：邮箱已包含消息。您一次只能向邮箱发送 **一条** 消息，因此在被允许发送另一条消息之前，消息 **必须** 被消费。
- OS_ERR_EVENT_TYPE：pevent 未指向邮箱。
- OS_ERR_PEVENT_NULL：pevent 为 NULL 指针。
- OS_ERR_POST_NULL_PTR：您正在尝试发布 NULL 指针。按惯例，NULL 指针不应指向任何内容。





### Notes/Warnings

- 1. 邮箱必须在使用前创建。
- 2. 绝不能将 NULL 指针发布到邮箱，因为该指针表示邮箱为空。
- 3. 如果需要使用此函数并希望减少代码空间，可以禁用 OSMboxPost() 的代码生成，因为 OSMboxPostOpt() 可以模拟 OSMboxPost()。
- 4. 如果将 opt 设置为 OS_POST_OPT_BROADCAST，OSMboxPostOpt() 的执行时间取决于等待邮箱的任务数量。

### Example

```
OS_EVENT *CommMbox;
INT8U    CommRxBuf[100];

void CommRxTask (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        .
        err = OSMboxPostOpt(CommMbox, (void *)&CommRxBuf[0], OS_POST_OPT_BROADCAST);
        .
        .
        .
    }
}
```

## OSMboxQuery()

```
INT8U OSMboxQuery(OS_EVENT *pevent, OS_MBOX_DATA *pdata);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
| --- | --- | --- | --- |
| 10 | OS_MBOX.C | 任务或 ISR | OS_MBOX_EN && OS_MBOX_QUERY_EN |

OSMboxQuery() 获取关于消息邮箱的信息。您的应用程序必须分配一个 OS_MBOX_DATA 数据结构，用于接收来自消息邮箱事件控制块的数据。OSMboxQuery() 允许您确定是否有任何任务正在等待邮箱中的消息以及等待的任务数量（通过计算 .OSEventTbl[] 字段中 1 的数量）。您还可以检查邮箱的当前内容。请注意，.OSEventTbl[] 的大小由 #define 常量 OS_EVENT_TBL_SIZE 确定（参见 uCOS_II.H）。

### Arguments

pevent 是指向邮箱的指针。创建邮箱时，此指针会返回给您的应用程序 [参见 OSMboxCreate()]。

pdata 是指向 OS_MBOX_DATA 类型数据结构的指针，该结构包含以下字段：

```
void *OSMsg; /* Copy of the message stored in the mailbox */
INT8U OSEventTbl[OS_EVENT_TBL_SIZE]; /* Copy of the mailbox wait list */
INT8U OSEventGrp;
```

### Returned Value

OSMboxQuery() 返回以下错误代码之一：

- OS_NO_ERR：调用成功。
- OS_ERR_PEVENT_NULL：pevent 是 NULL 指针。
- OS_ERR_EVENT_TYPE：您未传递消息邮箱的指针。

### Notes/Warnings

- 1. 消息邮箱必须在使用前创建。

### Example

```
OS_EVENT *CommMbox;

void Task (void *pdata)
{
    OS_MBOX_DATA mbox_data;
    INT8U       err;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSMboxQuery(CommMbox, &mbox_data);
        if (err == OS_NO_ERR) {
            .    /* Mailbox contains a message if mbox_data.OSMsg is not NULL*/
        }
        .
        .
    }
}
```

## OSMemCreate()

```
OS_MEM *OSMemCreate(void *addr, INT32U nblks, INT32U blksize, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
| --- | --- | --- | --- |
| 12 | OS_MEM.C | 任务或启动代码 | OS_MEM_EN |

OSMemCreate() 创建并初始化一个内存分区。内存分区包含用户指定数量的固定大小内存块。您的应用程序可以获取其中一个内存块，并在使用完毕后将该块释放回分区。

### Arguments

- **addr**：用于创建固定大小内存块的内存区域的起始地址。内存分区可以在启动期间使用静态数组或 `malloc()` 创建。
- **nblks**：指定分区中可用的内存块数量。每个分区必须至少指定两个内存块。
- **blksize**：指定分区中每个内存块的大小（以字节为单位）。内存块必须足够大，以容纳至少一个指针。
- **err**：指向保存错误代码的变量的指针。OSMemCreate() 将 *err 设置为：
  - OS_NO_ERR：如果内存分区创建成功
  - OS_MEM_INVALID_ADDR：如果您指定了无效地址（即，addr 是 NULL 指针）
  - OS_MEM_INVALID_PART：如果没有可用的空闲内存分区
  - OS_MEM_INVALID_BLKS：如果您每个分区未指定至少两个内存块
  - OS_MEM_INVALID_SIZE：如果您未指定能容纳至少一个指针变量的块大小

### Returned Value

OSMemCreate() 返回指向创建的内存分区控制块的指针（如果可用）。如果没有可用的内存分区控制块，OSMemCreate() 返回 NULL 指针。

### Notes/Warnings

- 1. 内存分区必须在使用前创建。

### Example

```
OS_MEM *CommMem;
INT8U CommBuf[16][128];

void main (void)
{
    INT8U err;

    OSInit();                                  /* Initialize µC/OS-II */
    .
    .
    .
    CommMem = OSMemCreate(&CommBuf[0][0], 16, 128, &err);
    .
    .
    .
    OSStart();                                 /* Start Multitasking */
}
```

## OSMemGet()

```
void *OSMemGet(OS_MEM *pmem, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
| --- | --- | --- | --- |
| 12 | OS_MEM.C | 任务或 ISR | OS_MEM_EN |

OSMemGet 从内存分区获取一个内存块。假设您的应用程序知道每个获取的内存块的大小。此外，当您的应用程序不再需要该内存块时，必须将其返回 [使用 OSMemPut()]。您可以多次调用 OSMemGet()，直到分配完所有内存块。

### Arguments

pmem 是指向从 OSMemCreate() 调用返回给您的应用程序的内存分区控制块的指针。

err 是指向保存错误代码的变量的指针。OSMemGet() 将 *err 设置为以下值之一：

- OS_NO_ERR
  如果有内存块可用并返回给您的应用程序。
- OS_MEM_NO_FREE_BLKS
  如果内存分区不再包含可分配的内存块。
- OS_MEM_INVALID_PMEM
  如果 pmem 是 NULL 指针。

### Returned Value

OSMemGet() 返回指向分配的内存块的指针（如果可用）。如果内存分区中没有可用的内存块，OSMemGet() 返回 NULL 指针。

### Notes/Warnings

- 1. 内存分区必须在使用前创建。

### Example

```
OS_MEM *CommMem;

void Task (void *pdata)
{
    INT8U *msg;

    pdata = pdata;
    for (;;) {
        msg = OSMemGet(CommMem, &err);
        if (msg != (INT8U *)0) {
        .
        .   /* Memory block allocated, use it. */
        .
        }
        .
        .
    }
}
```

## OSMemPut()

```
INT8U OSMemPut(OS_MEM *pmem, void *pblk);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
| --- | --- | --- | --- |
| 12 | OS_MEM.C | 任务或 ISR | OS_MEM_EN |

OSMemPut() 将一个内存块返回到内存分区。假设您将内存块返回到相应的内存分区。

### Arguments

- pmem：指向从 OSMemCreate() 调用返回给您的应用程序的内存分区控制块的指针。
- pblk：指向要返回到内存分区的内存块的指针。

### Returned Value

OSMemPut() 返回以下错误代码之一：

- OS_NO_ERR：如果有内存块可用并返回给您的应用程序。
- OS_MEM_FULL：如果内存分区无法接受更多内存块。此代码肯定表明有问题，因为您返回的内存块多于使用 OSMemGet() 获取的块。
- OS_MEM_INVALID_PMEM：如果 pmem 是 NULL 指针。
- OS_MEM_INVALID_PBLK：如果 pblk 是 NULL 指针。

### Notes/Warnings

- 1. 内存分区必须在使用前创建。
- 2. 您必须将内存块返回到正确的内存分区。

### Example

```
OS_MEM *CommMem;
INT8U *CommMsg;

void Task (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        err = OSMemPut(CommMem, (void *)CommMsg);
        if (err == OS_NO_ERR) {
            /* Memory block released */
        }
    }
    .
    .
    .
}
```

## OSMemQuery()

```
INT8U OSMemQuery(OS_MEM *pmem, OS_MEM_DATA *pdata);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
| --- | --- | --- | --- |
| 12 | OS_MEM.C | 任务或 ISR | OS_MEM_EN && OS_MEM_QUERY_EN |

OSMemQuery() 获取关于内存分区的信息。基本上，此函数返回 OS_MEM 数据结构中存在的相同信息，但存储在名为 OS_MEM_DATA 的新数据结构中。OS_MEM_DATA 还包含一个额外字段，指示正在使用的内存块数量。

### Arguments

pmem 是指向从 OSMemCreate() 调用返回给您的应用程序的内存分区控制块的指针。

pdata 是指向 OS_MEM_DATA 类型数据结构的指针，该结构包含以下字段

```
void *OSAddr; /* Points to beginning address of the memory partition */
void *OSFreeList; /* Points to beginning of the free list of memory blocks */
INT32U OSBlkSize; /* Size (in bytes) of each memory block */
INT32U OSNBlks; /* Total number of blocks in the partition */
INT32U OSNFree; /* Number of memory blocks free */
INT32U OSNUsed; /* Number of memory blocks used */
```

### Returned Value

OSMemQuery() 返回以下错误代码之一：

- OS_NO_ERR：如果有内存块可用并返回给您的应用程序。
- OS_MEM_INVALID_PMEM：如果 pmem 是 NULL 指针。
- OS_MEM_INVALID_PDATA：如果 pdata 是 NULL 指针。

### Notes/Warnings

- 1. 内存分区必须在使用前创建。




### Example

```
OS_MEM *CommMem;

void Task (void *pdata)
{
    INT8U err;
    OS_MEM_DATA mem_data;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSMemQuery(CommMem, &mem_data);
        .
        .
    }
}
```

## OSMutexAccept()

```
INT8U OSMutexAccept(OS_EVENT *pevent, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 8 | OS_MUTEX.C | 任务 | OS_MUTEX_EN |

OSMutexAccept() 用于检查资源是否可用。与 OSMutexPend() 不同，如果资源不可用，OSMutexAccept() 不会挂起调用任务。换句话说，OSMutexAccept() 是非阻塞的。

### Arguments

- pevent 是保护资源的互斥量的指针。创建互斥量时，此指针会返回给您的应用程序 [参见 OSMutexCreate()]。
- err 是指向用于保存错误代码的变量的指针。OSMutexAccept() 将 *err 设置为以下值之一：
  - OS_NO_ERR：调用成功。
  - OS_ERR_EVENT_TYPE：pevent 未指向互斥量。
  - OS_ERR_PEVENT_NULL：pevent 为 NULL 指针。
  - OS_ERR_PEND_ISR：从 ISR 中调用 OSMutexAccept()。

### Returned Value

如果互斥量可用，OSMutexAccept() 返回 1。如果互斥量由另一个任务拥有，OSMutexAccept() 返回 0。

### Notes/Warnings

- 互斥量必须在使用前创建。
- 此函数**不得**由 ISR 调用。
- 如果通过 OSMutexAccept() 获取互斥量，在使用完资源后**必须**调用 OSMutexPost() 释放互斥量。

### Example

```
OS_EVENT *DispMutex;

void Task (void *pdata)
{
    INT8U err;
    INT8U value;

    pdata = pdata;
    for (;;) {
        value = OSMutexAccept(DispMutex, &err);
        if (value == 1) {
            .                       /* Resource available, process */
            .
        } else {
            .                       /* Resource NOT available    */
            .
        }
        .
        .
    }
}
```

## OSMutexCreate()

```
OS_EVENT *OSMutexCreate(INT8U prio, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 8 | OS_MUTEX.C | 任务或启动代码 | OS_MUTEX_EN |

OSMutexCreate() 用于创建和初始化互斥量。互斥量用于获取对资源的独占访问权。

### Arguments

- `prio`: 当高优先级任务尝试获取由低优先级任务拥有的互斥量时使用的优先级继承优先级（PIP）。在这种情况下，低优先级任务的优先级会被*提升*至 PIP，直到资源释放。
- `err`: 指向用于保存错误代码的变量的指针。错误代码可以是以下值之一：
  - OS_NO_ERR：调用成功且互斥量已创建。
  - OS_ERR_CREATE_ISR：如果您尝试从 ISR 创建互斥量。
  - OS_PRIO_EXIST：如果指定的优先级继承优先级处已存在任务。
  - OS_ERR_PEVENT_NULL：如果没有更多可用的 OS_EVENT 结构。
  - OS_PRIO_INVALID：如果您指定的优先级数值高于 OS_LOWEST_PRIO。

### Returned Value

分配给互斥量的事件控制块的指针。如果没有可用的事件控制块，OSMutexCreate() 返回 NULL 指针。

### Notes/Warnings

- 互斥量必须在使用前创建。
- 您**必须**确保 `prio` 的优先级高于使用互斥量访问资源的**任何**任务。例如，如果三个优先级分别为 20、25 和 30 的任务将使用该互斥量，则 `prio` 必须是**低于** 20 的数值。此外，指定优先级处**不得**已存在已创建的任务。

### Example

```
OS_EVENT *DispMutex;

void main (void)
{
    INT8U err;

    .
    .
    .
    OSInit();                    /* Initialize µC/OS-II */
    .
    .
    .
    DispMutex = OSMutexCreate(20, &err); /* Create Display Mutex */
    .
    .
    .
    OSStart();                   /* Start Multitasking */
}
```

## OSMutexDel()

```
OS_EVENT *OSMutexDel(OS_EVENT *pevent, INT8U opt, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 8 | OS_MUTEX.C | 任务 | OS_MUTEX_EN 和 OS_MUTEX_DEL_EN |

OSMutexDel() 用于删除互斥量。此函数使用起来很危险，因为多个任务可能尝试访问已删除的互斥量。您应始终非常小心地使用此函数。通常，在删除互斥量之前，必须先删除所有可以访问该互斥量的任务。

### Arguments

- **pevent**: 指向互斥量的指针。创建互斥量时，此指针会返回给您的应用程序 [参见 OSMutexCreate()]。
- **opt**: 指定是仅在没有挂起任务时才删除互斥量 (OS_DEL_NO_PEND)，还是无论任务是否挂起始终删除互斥量 (OS_DEL_ALWAYS)。在这种情况下，所有挂起的任务都会被就绪。
- **err**: 指向用于保存错误代码的变量的指针。错误代码可以是以下值之一：
  - OS_NO_ERR：调用成功且互斥量已删除。
  - OS_ERR_DEL_ISR：如果您尝试从 ISR 删除互斥量。
  - OS_ERR_INVALID_OPT：如果您未在 opt 参数中指定上述两个选项之一。
  - OS_ERR_TASK_WAITING：如果有一个或多个任务正在等待互斥量且您指定了 OS_DEL_NO_PEND。
  - OS_ERR_EVENT_TYPE：如果 pevent 未指向互斥量。
  - OS_ERR_PEVENT_NULL：如果没有更多可用的 OS_EVENT 结构。

### Returned Value

如果互斥量被删除，则返回 NULL 指针；如果未删除互斥量，则返回 pevent。在后一种情况下，您需要检查错误代码以确定原因。

### Notes/Warnings

- 您应谨慎使用此调用，因为其他任务可能期望互斥量存在。

### Example

```
OS_EVENT *DispMutex;

void Task (void *pdata)
{
    INT8U err;

    pdata = pdata;
    while (1) {
        .
        .
        DispMutex = OSMutexDel(DispMutex, OS_DEL_ALWAYS, &err);
        if (DispMutex == (OS_EVENT *)0) {
            /* Mutex has been deleted */
        }
        .
        .
    }
}
```

## OSMutexPend()

```
void OSMutexPend(OS_EVENT *pevent, INT16U timeout, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 8 | OS_MUTEX.C | 仅任务 | OS_MUTEX_EN |

当任务希望获取对资源的独占访问权时，使用 OSMutexPend()。如果任务调用 OSMutexPend() 且互斥量可用，则 OSMutexPend() 将互斥量交给调用者并返回到其调用者。请注意，实际上并没有给调用者任何东西，只是如果 err 设置为 OS_NO_ERR，调用者可以假设它拥有互斥量。但是，如果互斥量已由另一个任务拥有，OSMutexPend() 会将调用任务放入互斥量的等待列表中。因此，该任务会等待，直到拥有互斥量的任务释放互斥量（从而释放资源）或指定的超时时间到期。如果在超时时间到期之前发出互斥量信号，µC/OS-II 会恢复正在等待互斥量的最高优先级任务。请注意，如果互斥量由较低优先级的任务拥有，则 OSMutexPend() 会将拥有互斥量的任务的优先级提升到 PIP（与创建互斥量时指定的相同 [参见 OSMutexCreate()]）。

### Arguments

pevent 是指向互斥量的指针。创建互斥量时，此指针会返回给您的应用程序 [参见 OSMutexCreate()]。

timeout 用于在互斥量未在指定的时钟滴答数内发出信号（即发布）时，允许任务恢复执行。超时值为 0 表示任务希望永久等待互斥量。最大超时为 65,535 个时钟滴答。超时值与时钟滴答不同步。超时计数将在下一个时钟滴答时开始递减，这可能会立即发生。

err 是指向用于保存错误代码的变量的指针。OSMutexPend() 将 *err 设置为以下值之一：
- OS_NO_ERR：调用成功且互斥量可用。
- OS_TIMEOUT：在指定的超时时间内互斥量不可用。
- OS_ERR_EVENT_TYPE：如果您未向 OSMutexPend() 传递指向互斥量的指针。
- OS_ERR_PEVENT_NULL：如果 pevent 是 NULL 指针。
- OS_ERR_PEND_ISR：如果您尝试从 ISR 获取互斥量。

### Returned Value

无




### Notes/Warnings

- 1. 互斥量必须在使用前创建。
- 2. 你**不应**挂起拥有互斥量的任务，让互斥量所有者等待任何其他 µC/OS-II 对象（即信号量、邮箱或队列），并延迟拥有互斥量的任务。换句话说，你的代码应尽快释放资源。

### Example

```
OS_EVENT *DispMutex;

void DispTask (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        .
        OSMutexPend(DispMutex, 0, &err);       /* The only way this task continues is if ... */
        .                                       /* ... the mutex is available or signaled!    */
        .
    }
}
```

## OSMutexPost()

```
INT8U OSMutexPost(OS_EVENT *pevent);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 8 | OS_MUTEX.C | 任务 | OS_MUTEX_EN |

通过调用 OSMutexPost() 来发送信号（即释放）互斥量。只有在先调用 OSMutexAccept() 或 OSMutexPend() 获取互斥量后，才能调用此函数。当较高优先级任务尝试获取互斥量时，如果拥有互斥量的任务优先级已被提升，则该任务的原始优先级将被恢复。如果有一个或多个任务正在等待互斥量，则互斥量将分配给等待该互斥量的最高优先级任务。随后将调用调度器来确定被唤醒的任务是否现在是可运行的最高优先级任务，如果是，则执行上下文切换以运行就绪的任务。如果没有任务正在等待互斥量，则互斥量值将简单地设置为可用（0xFF）。

### Arguments

- *pevent*: 指向互斥量的指针。创建互斥量时，此指针将返回给你的应用程序 [参见 OSMutexCreate()]。

### Returned Value

OSMutexPost() 返回以下错误代码之一：

- *OS_NO_ERR*: 调用成功且互斥量已释放。
- *OS_ERR_EVENT_TYPE*: 你未向 OSMutexPost() 传递指向互斥量的指针。
- *OS_ERR_PEVENT_NULL*: pevent 为 NULL 指针。
- *OS_ERR_POST_ISR*: 你尝试从 ISR 中调用 OSMutexPost()。
- *OS_ERR_NOT_MUTEX_OWNER*: 发布（即发送信号）互斥量的任务实际上并不拥有该互斥量。

### Notes/Warnings

- 1. 互斥量必须在使用前创建。
- 2. 你不能从 ISR 中调用此函数。

### Example

```
OS_EVENT *DispMutex;

void TaskX (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSMutexPost(DispMutex);
        switch (err) {
            case OS_NO_ERR: /* Mutex signaled */
            .
            .
            break;

            case OS_ERR_EVENT_TYPE:
            .
            .
            break;

            case OS_ERR_PEVENT_NULL:
            .
            .
            break;

            case OS_ERR_POST_ISR:
            .
            .
            break;
        }
        .
        .
    }
}
```

## OSMutexQuery()

```
INT8U OSMutexQuery(OS_EVENT *pevent, OS_MUTEX_DATA *pdata);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 8 | OS_MUTEX.C | 任务 | OS_MUTEX_EN && OS_MUTEX_QUERY_EN |

OSMutexQuery() 用于获取互斥量的运行时信息。你的应用程序必须分配一个 OS_MUTEX_DATA 数据结构，用于接收来自互斥量事件控制块的数据。OSMutexQuery() 允许你确定是否有任务正在等待互斥量、.OSEventTbl[] 字段中正在等待的任务数量（通过计算 1 的个数）、获取 PIP，以及确定互斥量是可用（1）还是不可用（0）。请注意，.OSEventTbl[] 的大小由 #define 常量 OS_EVENT_TBL_SIZE 确定（参见 uCOS_II.H）。

### Arguments

- **pevent**: 指向互斥量的指针。创建互斥量时，此指针将返回给你的应用程序 [参见 OSMutexCreate()]。

- **pdata**: 指向类型为 OS_MUTEX_DATA 的数据结构的指针，该结构包含以下字段

```
INT8U OSMutexPIP; /* The PIP of the mutex */
INT8U OSOwnerPrio; /* The priority of the mutex owner */
INT8U OSValue; /* The current mutex value, 1 means available, */
/* 0 means unavailable */
INT8U OSEventGrp; /* Copy of the mutex wait list */
INT8U OSEventTbl[OS_EVENT_TBL_SIZE];
```

### Returned Value

OSMutexQuery() 返回以下错误代码之一：

- **OS_NO_ERR**: 调用成功。
- **OS_ERR_EVENT_TYPE**: 你未向 OSMutexQuery() 传递指向互斥量的指针。
- **OS_ERR_PEVENT_NULL**: pevent 为 NULL 指针。
- **OS_ERR_QUERY_ISR**: 你尝试从 ISR 中调用 OSMutexQuery()。

### Notes/Warnings

- 1. 互斥量必须在使用前创建。
- 2. 你不能从 ISR 中调用此函数。

### Example

在此示例中，我们检查互斥量的内容以确定正在等待它的最高优先级任务。

```
OS_EVENT *DispMutex;

void Task (void *pdata)
{
    OS_MUTEX_DATA mutex_data;
    INT8U   err;
    INT8U   highest;        /* Highest priority task waiting on mutex */
    INT8U   x;
    INT8U   y;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSMutexQuery(DispMutex, &mutex_data);
        if (err == OS_NO_ERR) {
            if (mutex_data.OSEventGrp != 0x00) {
                y       = OSUnMapTbl[mutex_data.OSEventGrp];
                x       = OSUnMapTbl[mutex_data.OSEventTbl[y]];
                highest = (y << 3) + x;
                .
                .
            }
        }
        .
        .
    }
}
```

## OSQAccept()

```
void *OSQAccept(OS_EVENT *pevent);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 11 | OS_Q.C | 任务或 ISR | OS_Q_EN |

OSQAccept() 检查所需消息队列中是否有可用消息。与 OSQPend() 不同，如果没有可用消息，OSQAccept() 不会挂起调用任务。换句话说，OSQAccept() 是非阻塞的。如果有可用消息，则将其从队列中提取并返回给你的应用程序。此调用通常由 ISR 使用，因为 ISR 不允许在队列中等待消息。

### Arguments

pevent 是接收消息的消息队列的指针。创建消息队列时，此指针将返回给你的应用程序 [参见 OSQCreate()]。

### Returned Value

如果有可用消息，则返回指向该消息的指针；如果消息队列不包含消息，则返回 NULL。

### Notes/Warnings

- 1. 消息队列必须在使用前创建。

### Example

```
OS_EVENT *CommQ;

void Task (void *pdata)
{
    void *msg;

    pdata = pdata;
    for (;;) {
        msg = OSQAccept(CommQ);    /* Check queue for a message */
        if (msg != (void *)0) {    /* Message received, process */
            .
            .
        } else {
            /* Message not received, do .. */
            /* ... something else */
            .
            .
        }
    }
}
```

## OSQCreate()

```
OS_EVENT *OSQCreate(void **start, INT8U size);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 11 | OS_Q.C | 任务或启动代码 | OS_Q_EN |

OSQCreate() 创建一个消息队列。消息队列允许任务或 ISR 将指针大小的变量（消息）发送给一个或多个任务。发送的消息的含义特定于应用程序。

### Arguments

start 是消息存储区的基地址。消息存储区声明为指向 void 的指针数组。
size 是消息存储区的大小（条目数）。

### Returned Value

OSQCreate() 返回指向分配给队列的事件控制块的指针。如果没有可用的事件控制块，OSQCreate() 返回一个 NULL 指针。

### Notes/Warnings

- 1. 队列必须在使用前创建。

### Example

```
OS_EVENT *CommQ;
void       *CommMsg[10];

void main (void)
{
    OSInit();                    /* Initialize µC/OS-II         */
    .
    .
    CommQ = OSQCreate(&CommMsg[0], 10);   /* Create COMM Q   */
    .
    .
    OSStart();                   /* Start Multitasking          */
}
```





## OSQDel()

```
OS_EVENT *OSQDel(OS_EVENT *pevent, INT8U opt, INT8U *err);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 11 | OS_Q.C | 任务 | OS_Q_EN 和 OS_Q_DEL_EN |

OSQDel() 用于删除消息队列。使用此函数很危险，因为多个任务可能会尝试访问已删除的队列。您应始终非常小心地使用此函数。一般来说，在删除队列之前，必须先删除所有可以访问该队列的任务。

### 参数

- pevent 是指向队列的指针。创建队列时，此指针会返回给您的应用程序 [参见 OSQCreate()]。

- opt 指定您是否希望仅在没有挂起任务时才删除队列（OS_DEL_NO_PEND），或者是否无论任务是否挂起都始终删除队列（OS_DEL_ALWAYS）。在这种情况下，所有挂起的任务都会被就绪。

- err 是指向用于保存错误代码的变量的指针。错误代码可以是以下之一：
- OS_NO_ERR 如果调用成功且队列已被删除。
- OS_ERR_DEL_ISR 如果您尝试从 ISR 中删除队列。
- OS_ERR_INVALID_OPT 如果您未在 opt 参数中指定上述两个选项之一。
- OS_ERR_TASK_WAITING 如果有一个或多个任务正在消息队列上等待消息。
- OS_ERR_EVENT_TYPE 如果 pevent 未指向队列。
- OS_ERR_PEVENT_NULL 如果没有更多可用的 OS_EVENT 结构。

### 返回值

如果队列被删除，则返回 NULL 指针；否则返回 pevent。在后一种情况下，您需要检查错误代码以确定原因。

### 注意/警告

- 1. 使用此调用时应小心，因为其他任务可能期望队列存在。
- 2. 当挂起的任务被就绪时，中断被禁用，这意味着中断延迟取决于等待队列的任务数量。

### 示例

```
OS_EVENT *DispQ;

void Task (void *pdata)
{
    INT8U err;

    pdata = pdata;
    while (1) {
        .
        .
        DispQ = OSQDel(DispQ, OS_DEL_ALWAYS, &err);
        if (DispQ == (OS_EVENT *)0) {
            /* Queue has been deleted */
        }
        .
        .
    }
}
```

## OSQFlush()

```
INT8U *OSQFlush(OS_EVENT *pevent);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 11 | OS_Q.C | 任务或 ISR | OS_Q_EN 且 OS_Q_FLUSH_EN |

OSQFlush() 清空消息队列的内容并消除发送到队列的所有消息。无论任务是否正在等待队列（因此没有消息存在）还是队列包含一个或多个消息，此函数的执行时间都相同。

### 参数

- pevent 是指向消息队列的指针。创建消息队列时，此指针会返回给您的应用程序 [参见 OSQCreate()]。

### 返回值

OSQFlush() 返回以下代码之一：

- OS_NO_ERR 如果消息队列已被刷新。
- OS_ERR_EVENT_TYPE 如果您尝试刷新非消息队列的对象。
- OS_ERR_PEVENT_NULL 如果 pevent 是 NULL 指针。

### 注意/警告

- 1. 队列必须在使用前创建。

### 示例

```
OS_EVENT *CommQ;

void main (void)
{
    INT8U err;

    OSInit();                    /* Initialize uC/OS-II */

    .
    .
    .
    err = OSQFlush(CommQ);
    .
    .
    .
    OSStart();                   /* Start Multitasking */
}
```

## OSQPend()

```
void *OSQPend(OS_EVENT *pevent, INT16U timeout, INT8U *err);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 11 | OS_Q.C | 仅任务 | OS_Q_EN |

当任务想要从队列接收消息时，使用 OSQPend()。消息由 ISR 或另一个任务发送到任务。接收到的消息是指针大小的变量，其用途特定于应用程序。如果在调用 OSQPend() 时队列中至少有一条消息，则会检索该消息并返回给调用者。如果队列中没有消息，OSQPend() 会挂起当前任务，直到收到消息或用户指定的超时过期。如果向队列发送消息且多个任务正在等待该消息，则 µC/OS-II 会恢复等待的最高优先级任务。使用 OSTaskSuspend() 挂起的任务可以接收消息。但是，该任务将保持挂起状态，直到通过调用 OSTaskResume() 恢复。

### 参数

- pevent 是指向接收消息的队列的指针。创建队列时，此指针会返回给您的应用程序 [参见 OSQCreate()]。

- timeout 允许任务在指定的时钟滴答数内未从邮箱接收到消息时恢复执行。超时值为 0 表示任务希望永远等待消息。最大超时为 65,535 个时钟滴答。超时值与时钟滴答不同步。超时计数在下一个时钟滴答时开始递减，这可能会立即发生。

- err 是指向用于保存错误代码的变量的指针。OSQPend() 将 *err 设置为以下值之一：
- OS_NO_ERR 如果收到消息。
- OS_TIMEOUT 如果在指定超时内未收到消息。
- OS_ERR_EVENT_TYPE 如果 pevent 未指向消息队列。
- OS_ERR_PEVENT_NULL 如果 pevent 是 NULL 指针。
- OS_ERR_PEND_ISR 如果您从 ISR 调用此函数且 µC/OS-II 必须挂起它。一般来说，您不应从 ISR 调用 OSQPend()。µC/OS-II 无论如何都会检查这种情况。

### 返回值

OSQPend() 返回由任务或 ISR 发送的消息，并将 *err 设置为 OS_NO_ERR。如果发生超时，OSQPend() 返回 NULL 指针并将 *err 设置为 OS_TIMEOUT。

### 注意/警告

- 1. 队列必须在使用前创建。
- 2. 您不应从 ISR 调用 OSQPend()。

### 示例

```
OS_EVENT *CommQ;

void CommTask(void *data)
{
    INT8U err;
    void *msg;

    pdata = pdata;
    for (;;) {
        .
        .
        msg = OSQPend(CommQ, 100, &err);
        if (err == OS_NO_ERR) {
            .
            .
            /* Message received within 100 ticks! */
            .
        } else {
            .
            .
            /* Message not received, must have timed out */
            .
        }
        .
        .
    }
}
```

## OSQPost()

```
INT8U OSQPost(OS_EVENT *pevent, void *msg);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 11 | OS_Q.C | 任务或 ISR | OS_Q_EN 且 OS_Q_POST_EN |

OSQPost() 通过队列向任务发送消息。消息是指针大小的变量，其用途特定于应用程序。如果消息队列已满，则向调用者返回错误代码。在这种情况下，OSQPost() 会立即返回给其调用者，且消息不会被放入队列。如果有任务正在队列上等待消息，则最高优先级任务接收消息。如果等待消息的任务优先级高于发送消息的任务，则高优先级任务恢复，而发送消息的任务被挂起；即，发生上下文切换。消息队列是先进先出（FIFO），这意味着第一条发送的消息是第一条接收的消息。

### 参数

- pevent：是指向存放消息的队列的指针。创建队列时，此指针会返回给您的应用程序 [参见 OSQCreate()]。
- msg：是发送到任务的实际消息。msg 是指针大小的变量且特定于应用程序。您绝不能发布 NULL 指针。

### 返回值

OSQPost() 返回以下错误代码之一：

- OS_NO_ERR：如果消息已存入队列。
- OS_Q_FULL：如果队列已满。
- OS_ERR_EVENT_TYPE：如果 pevent 未指向消息队列。
- OS_ERR_PEVENT_NULL：如果 pevent 是 NULL 指针。
- OS_ERR_POST_NULL_PTR：如果您正在发布 NULL 指针。按惯例，NULL 指针不应指向任何有效内容。

### 注意/警告

- 1. 队列必须在使用前创建。
- 2. 您绝不能发布 NULL 指针。





## Example

```
OS_EVENT *CommQ;
INT8U CommRxBuf[100];

void CommTaskRx (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSQPost(CommQ, (void *)&CommRxBuf[0]);
        switch (err) {
            case OS_NO_ERR:
                /* Message was deposited into queue */
                break;

            case OS_Q_FULL:
                /* Queue is full */
                break;
            .
            .
        }
    }
}
```

## OSQPostFront()

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 11 | OS_Q.C | 任务或 ISR | OS_Q_EN && OS_Q_POST_FRONT_EN |

OSQPostFront() 通过队列向任务发送消息。OSQPostFront() 的行为与 OSQPost() 非常相似，只不过消息被插入到队列的前面。这意味着 OSQPostFront() 使消息队列表现得像后进先出（LIFO）队列，而不是先进先出（FIFO）队列。消息是一个指针大小的变量，其用途特定于应用程序。如果消息队列已满，则向调用者返回错误代码。OSQPostFront() 立即返回到其调用者，且消息不会被放入队列。如果有任务正在等待队列中的消息，则最高优先级任务接收消息。如果等待消息的任务优先级高于发送消息的任务，则高优先级任务恢复运行，发送消息的任务被挂起；也就是说，发生上下文切换。

### Arguments

- **pevent** 是指向消息被存入的队列的指针。创建队列时，此指针会返回给您的应用程序 [参见 `OSQCreate()`]。
- **msg** 是发送到任务的实际消息。`msg` 是一个指针大小的变量，且特定于应用程序。您绝不能发布 NULL 指针。

### Returned Value

OSQPostFront() 返回以下错误代码之一：

- **OS_NO_ERR** 如果消息已存入队列。
- **OS_Q_FULL** 如果队列已满。
- **OS_ERR_EVENT_TYPE** 如果 `pevent` 未指向消息队列。
- **OS_ERR_PEVENT_NULL** 如果 `pevent` 是 NULL 指针。
- **OS_ERR_POST_NULL_PTR** 如果您正在发布 NULL 指针。按照惯例，NULL 指针不应指向任何有效内容。

### Notes/Warnings

- 1. 队列必须在使用前创建。
- 2. 您绝不能发布 NULL 指针。

### Example

```
OS_EVENT *CommQ;
INT8U CommRxBuf[100];

void CommTaskRx (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSQPostFront(CommQ, (void *)&CommRxBuf[0]);
        switch (err) {
            case OS_NO_ERR:
                /* Message was deposited into queue */
                break;

            case OS_Q_FULL:
                /* Queue is full */
                break;
            .
            .
            .
        }
    }
}
```

## OSQPostOpt()

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 11 | OS_Q.C | 任务或 ISR | OS_Q_EN && OS_Q_POST_OPT_EN |

OSQPostOpt() 用于通过队列向任务发送消息。消息是一个指针大小的变量，其用途特定于应用程序。如果消息队列已满，则返回指示队列已满的错误代码。OSQPostOpt() 随后立即返回到其调用者，且消息不会被放入队列。如果有任务正在等待队列中的消息，OSQPostOpt() 允许您将消息发布到队列中最高优先级的等待任务（opt 设置为 OS_POST_OPT_NONE）或发布到队列中所有等待任务（opt 设置为 OS_POST_OPT_BROADCAST）。无论哪种情况，都会发生调度，并且如果接收消息的任务中有任务优先级高于发布消息的任务，则高优先级任务恢复运行，发送任务被挂起。换句话说，发生上下文切换。

OSQPostOpt() 模拟 OSQPost() 和 OSQPostFront()，还允许您将消息发布到 **多个** 任务。换句话说，它允许发布的消息广播到队列上 **所有** 等待任务。OSQPostOpt() 实际上可以替代 OSQPost() 和 OSQPostFront()，因为您可以通过选项参数 opt 指定操作模式。这样做可以减少 µC/OS-II 所需的代码空间。

### Arguments

- **pevent**: 是指向队列的指针。创建队列时，此指针会返回给您的应用程序 [参见 `OSQCreate()`]。
- **msg**: 是发送到任务的实际消息。`msg` 是一个指针大小的变量，`msg` 指向的内容特定于应用程序。您绝不能发布 NULL 指针。
- **opt**: 决定执行的 POST 类型：
  - `OS_POST_OPT_NONE`: 发布到单个等待任务 [与 `OSQPost()` 相同]。
  - `OS_POST_OPT_BROADCAST`: 发布到队列上 **所有** 等待任务。
  - `OS_POST_OPT_FRONT`: 作为 LIFO 发布 [模拟 `OSQPostFront()`]。

以下是这些标志的 **所有** 可能组合列表：

- `OS_POST_OPT_NONE`: 与 `OSQPost()` 相同
- `OS_POST_OPT_FRONT`: 与 `OSQPostFront()` 相同
- `OS_POST_OPT_BROADCAST`: 与 `OSQPost()` 相同，但将 `msg` 广播到 **所有** 等待任务
- `OS_POST_OPT_FRONT + OS_POST_OPT_BROADCAST`: 与 `OSQPostFront()` 相同，但将 `msg` 广播到 **所有** 等待任务。

### Returned Value

err 是指向用于保存错误代码的变量的指针。错误代码可以是以下之一：

- OS_NO_ERR: 如果调用成功且消息已发送。
- OS_Q_FULL: 如果队列已满且不再接受消息。
- OS_ERR_EVENT_TYPE: 如果 pevent 未指向邮箱。
- OS_ERR_PEVENT_NULL: 如果 pevent 是 NULL 指针。
- OS_ERR_POST_NULL_PTR: 如果您正在尝试发布 NULL 指针。

### Notes/Warnings

- 1. 队列必须在使用前创建。
- 2. 您绝对 **不得** 向队列发布 NULL 指针。
- 3. 如果您需要使用此函数并希望减少代码空间，可以禁用 `OSQPost()`（在 `OS_CFG.H` 中将 `OS_Q_POST_EN` 设置为 0）和 `OSQPostFront()`（在 `OS_CFG.H` 中将 `OS_Q_POST_FRONT_EN` 设置为 0）的代码生成，因为 `OSQPostOpt()` 可以模拟这两个函数。
- 4. 如果将 `opt` 设置为 `OS_POST_OPT_BROADCAST`，`OSQPostOpt()` 的执行时间取决于等待队列的任务数量。

### Example

```
OS_EVENT *CommQ;
INT8U   CommRxBuf[100];

void CommRxTask (void *pdata)
{
    INT8U  err;

    pdata = pdata;
    for (;;) {
        .
        .
        .
        err = OSQPostOpt(CommQ, (void *)&CommRxBuf[0], OS_POST_OPT_BROADCAST);
        .
        .
        .
    }
}
```

## OSQQuery()

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 11 | OS_Q.C | 任务或 ISR | OS_Q_EN && OS_QUERY_EN |

OSQQuery() 获取有关消息队列的信息。您的应用程序必须分配一个 OS_Q_DATA 数据结构，用于接收来自消息队列事件控制块的数据。OSQQuery() 允许您确定是否有任务正在等待队列中的消息、等待的任务数量（通过计算 .OSEventTbl[] 字段中 1 的个数）、队列中的消息数量以及消息队列的大小。OSQQuery() 还会获取如果队列不为空时将返回的下一条消息。请注意，.OSEventTbl[] 的大小由 #define 常量 OS_EVENT_TBL_SIZE 确定（参见 uCOS_II.H）。

### Arguments

pevent 是指向消息队列的指针。创建队列时，此指针会返回给您的应用程序 [参见 OSQCreate()]。pdata 是指向类型为 OS_Q_DATA 的数据结构的指针，该结构包含以下字段

```
void *OSMsg; /* Next message if one available */
INT16U OSNMsgs; /* Number of messages in the queue */
INT16U OSQSize; /* Size of the message queue */
INT8U OSEventTbl[OS_EVENT_TBL_SIZE]; /* Message queue wait list */
INT8U OSEventGrp;
```

### Returned Value

OSQQuery() 返回以下错误代码之一：

- OS_NO_ERR 如果调用成功。
- OS_ERR_EVENT_TYPE 如果您未传递指向消息队列的指针。
- OS_ERR_PEVENT_NULL 如果 pevent 是 NULL 指针。

### Notes/Warnings

- 1. 消息队列必须在使用前创建。





## Example

```c
OS_EVENT *CommQ;

void Task (void *pdata)
{
    OS_Q_DATA qdata;
    INT8U     err;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSQQuery(CommQ, &qdata);
        if (err == OS_NO_ERR) {
            .    /* 'qdata' can be examined! */
        }
        .
        .
    }
}
```

## OSSchedLock()

```c
void OSSchedLock(void);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 3 | OS_CORE.C | 任务或中断服务程序 | OS_SCHED_LOCK_EN |

OSSchedLock() 会阻止任务重新调度，直到其对应函数 OSSchedUnlock() 被调用。调用 OSSchedLock() 的任务将保留对 CPU 的控制权，即使其他更高优先级的任务已准备好运行。但是，中断仍然会被识别和处理（假设中断已启用）。OSSchedLock() 和 OSSchedUnlock() 必须成对使用。µC/OS-II 允许 OSSchedLock() 嵌套最多 255 层。当进行相同次数的 OSSchedUnlock() 调用后，调度将被启用。

### Arguments

无

### Returned Value

无

### Notes/Warnings

- 1. 调用 OSSchedLock() 后，您的应用程序不得进行会导致当前任务挂起的系统调用；也就是说，您的应用程序不能调用 OSTimeDly()、OSTimeDlyHMSM()、OSFlagPend()、OSSemPend()、OSMutexPend()、OSMboxPend() 或 OSQPend()。由于调度器被锁定，不允许其他任务运行，您的系统将死锁。

### Example

```c
void TaskX (void *pdata)
{
    pdata = pdata;
    for (;;) {
        .
        .
        OSSchedLock();                    /* Prevent other tasks to run   */
        .
        .
                                        /* Code protected from context switch */
        .
        OSSchedUnlock();                  /* Enable other tasks to run    */
        .
    }
}
```

## OSSchedUnlock()

```c
void OSSchedUnlock(void);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 3 | OS_CORE.C | 任务或中断服务程序 | OS_SCHED_LOCK_EN |

OSSchedUnlock() 在与 OSSchedLock() 配对使用时会重新启用任务调度。

### Arguments

无

### Returned Value

无

### Notes/Warnings

- 1. 调用 OSSchedLock() 后，您的应用程序不得进行会导致当前任务挂起的系统调用；也就是说，您的应用程序不能调用 OSTimeDly()、OSTimeDlyHMSM()、OSFlagPend()、OSSemPend()、OSMutexPend()、OSMboxPend() 或 OSQPend()。由于调度器被锁定，不允许其他任务运行，您的系统将死锁。

### Example

```c
void TaskX (void *pdata)
{
    pdata = pdata;
    for (;;) {
        .
        .
        .
        OSSchedLock();    /* Prevent other tasks to run    */
        .
        .
        .    /* Code protected from context switch */
        .
        .
        OSSchedUnlock();  /* Enable other tasks to run    */
        .
    }
}
```

## OSSemAccept()

```c
INT16U OSSemAccept(OS_EVENT *pevent);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 7 | OS_SEM.C | 任务或中断服务程序 | OS_SEM_EN && OS_SEM_ACCEPT_EN |

OSSemAccept() 用于检查资源是否可用或事件是否已发生。与 OSSemPend() 不同，如果资源不可用，OSSemAccept() 不会挂起调用任务。换句话说，OSSemAccept() 是非阻塞的。从中断服务程序中使用 OSSemAccept() 来获取信号量。

### Arguments

pevent 是指向保护资源的信号量的指针。创建信号量时，此指针会返回给您的应用程序 [参见 OSSemCreate()]。

### Returned Value

调用 OSSemAccept() 时，如果信号量值大于 0，则信号量值减 1，并将递减前的信号量值返回给您的应用程序。如果调用 OSSemAccept() 时信号量值为 0，则资源不可用，并向您的应用程序返回 0。

### Notes/Warnings

- 1. 信号量必须在使用前创建。

### Example

```c
OS_EVENT *DispSem;

void Task (void *pdata)
{
    INT16U value;

    pdata = pdata;
    for (;;) {
        value = OSSemAccept(DispSem);    /* Check resource availability */
        if (value > 0) {
            .    /* Resource available, process */
            .
            .
        }
    }
}
```

## OSSemCreate()

```c
OS_EVENT *OSSemCreate(INT16U value);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 7 | OS_SEM.C | 任务或启动代码 | OS_SEM_EN |

OSSemCreate() 创建并初始化一个信号量。信号量

- 允许任务与中断服务程序或任务同步（您将信号量初始化为 0），
- 获得对资源的独占访问权（您将信号量初始化为大于 0 的值），以及
- 表示事件的发生（您将信号量初始化为 0）。

### Arguments

value 是信号量的初始值，范围可以是 0 到 65,535。值为 0 表示资源不可用或事件未发生。

### Returned Value

OSSemCreate() 返回指向分配给信号量的事件控制块的指针。如果没有可用的事件控制块，OSSemCreate() 返回 NULL 指针。

### Notes/Warnings

- 1. 信号量必须在使用前创建。

### Example

```c
OS_EVENT *DispSem;

void main (void)
{
    .
    .
    .
    OSInit();          /* Initialize µC/OS-II */
    .
    .
    .
    DispSem = OSSemCreate(1);   /* Create Display Semaphore */
    .
    .
    .
    OSStart();         /* Start Multitasking */
}
```

## OSSemDel()

```c
OS_EVENT *OSSemDel(OS_EVENT *pevent, INT8U opt, INT8U *err);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 7 | OS_SEM.C | 任务 | OS_SEM_EN 和 OS_SEM_DEL_EN |

OSSemDel() 用于删除信号量。此函数使用起来很危险，因为多个任务可能会尝试访问已删除的信号量。您应始终非常小心地使用此函数。一般来说，在删除信号量之前，必须先删除所有可以访问该信号量的任务。

### Arguments

- **- **pevent****: 是指向信号量的指针。创建信号量时，此指针会返回给您的应用程序 [参见 OSSemCreate()]。
- **- **opt****: 指定您是否只希望在没有挂起任务时删除信号量 (OS_DEL_NO_PEND)，或者是否无论任务是否挂起都始终删除信号量 (OS_DEL_ALWAYS)。在这种情况下，所有挂起的任务都将被就绪。
- **- **err****: 是指向用于保存错误代码的变量的指针。错误代码可以是以下之一：
    - OS_NO_ERR: 如果调用成功且信号量已被删除。
    - OS_ERR_DEL_ISR: 如果您尝试从中断服务程序中删除信号量。
    - OS_ERR_INVALID_OPT: 如果您未在 opt 参数中指定上述两个选项之一。
    - OS_ERR_TASK_WAITING: 如果有一个或多个任务正在等待信号量。
    - OS_ERR_EVENT_TYPE: 如果 pevent 不指向信号量。
    - OS_ERR_PEVENT_NULL: 如果没有更多可用的 OS_EVENT 结构。

### Returned Value

如果信号量被删除，则返回 NULL 指针；如果信号量未被删除，则返回 pevent。在后一种情况下，您需要检查错误代码以确定原因。

### Notes/Warnings

- 1. 您应谨慎使用此调用，因为其他任务可能期望信号量存在。
- 2. 当挂起的任务被就绪时，中断被禁用，这意味着中断延迟取决于等待信号量的任务数量。

## Example

```c
OS_EVENT *DispSem;

void Task (void *pdata)
{
    INT8U err;

    pdata = pdata;
    while (1) {
        .
        .
        DispSem = OSSemDel(DispSem, OS_DEL_ALWAYS, &err);
        if (DispSem == (OS_EVENT *)0) {
        /* Semaphore has been deleted */
        }
        .
        .
    }
}
```

## OSSemPend()

```c
void OSSemPend(OS_EVENT *pevent, INT16U timeout, INT8U *err);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 7 | OS_SEM.C | 仅任务 | OS_SEM_EN |

当任务需要独占访问资源、需要与中断服务程序或任务同步其活动，或正在等待事件发生时，使用 OSSemPend()。如果任务调用 OSSemPend() 且信号量值大于 0，OSSemPend() 会递减信号量并返回给调用者。但是，如果信号量值为 0，OSSemPend() 会将调用任务放入信号量的等待列表中。该任务会等待，直到某个任务或中断服务程序发出信号量信号，或指定的超时时间到期。如果在超时到期前发出信号量信号，µC/OS-II 会恢复等待信号量的最高优先级任务。已通过 OSTaskSuspend() 挂起的等待任务可以获取信号量。但是，该任务将保持挂起状态，直到通过调用 OSTaskResume() 恢复。

### Arguments

- **- **pevent****: 是指向信号量的指针。创建信号量时，此指针会返回给您的应用程序 [参见 OSSemCreate()]。
- **- **timeout****: 如果在指定的时钟滴答数内未从邮箱接收到消息，则允许任务恢复执行。超时值为 0 表示任务永远等待消息。最大超时为 65,535 个时钟滴答。超时值与时钟滴答不同步。超时计数将在下一个时钟滴答时开始递减，这可能会立即发生。
- **- **err****: 是指向用于保存错误代码的变量的指针。OSSemPend() 将 *err 设置为以下值之一：
    - OS_NO_ERR: 如果信号量可用。
    - OS_TIMEOUT: 如果在指定的超时时间内未发出信号量信号。
    - OS_ERR_EVENT_TYPE: 如果 pevent 不指向信号量。
    - OS_ERR_PEND_ISR: 如果您从中断服务程序中调用了此函数且 µC/OS-II 必须挂起它。您不应从中断服务程序中调用 OSSemPend()。µC/OS-II 会检查这种情况。
    - OS_ERR_PEVENT_NULL: 如果 pevent 是 NULL 指针。

### Returned Value

无





### 注意/警告

- 1. 信号量必须在使用前创建。

### 示例

```
OS_EVENT *DispSem;

void DispTask (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        OSSemPend(DispSem, 0, &err);
        .      /* The only way this task continues is if ... */
        .      /* ... the semaphore is signaled! */
    }
}
```

## OSSemPost()

```
INT8U OSSemPost(OS_EVENT *pevent);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 7 | OS_SEM.C | 任务或中断服务程序 | OS_SEM_EN |

调用 OSSemPost() 可对信号量发出信号。如果信号量值为 0 或更大，则将其递增，并且 OSSemPost() 返回到其调用者。如果有任务正在等待信号量发出信号，OSSemPost() 将从等待列表中移除挂起的最高优先级任务，并使该任务处于可运行状态。然后调用调度程序来确定被唤醒的任务是否现在是最高优先级的可运行任务。

### 参数

pevent 是指向信号量的指针。创建信号量时，此指针将返回给您的应用程序 [参见 OSSemCreate()]。

### 返回值

OSSemPost() 返回以下错误代码之一：

- OS_NO_ERR：信号量成功发出信号。
- OS_SEM_OVF：信号量计数溢出。
- OS_ERR_EVENT_TYPE：pevent 不指向信号量。
- OS_ERR_PEVENT_NULL：pevent 为 NULL 指针。

### 注意/警告

- 1. 信号量必须在使用前创建。

### 示例

```
OS_EVENT *DispSem;

void TaskX (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSSemPost(DispSem);
        switch (err) {
            case OS_NO_ERR:
                /* Semaphore signaled */
                break;

            case OS_SEM_OVF:
                /* Semaphore has overflowed */
                break;
            .
            .
            .
        }
    }
}
```

## OSSemQuery()

INT8U OSSemQuery(OS_EVENT *pevent, OS_SEM_DATA *pdata);

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 7 | OS_SEM.C | 任务或中断服务程序 | OS_SEM_EN && OS_SEM_QUERY_EN |

OSSemQuery() 获取有关信号量的信息。您的应用程序必须分配一个 OS_SEM_DATA 数据结构，用于从信号量的事件控制块接收数据。OSSemQuery() 允许您确定是否有任务正在等待信号量以及等待的任务数量（通过计算 OSEventTbl[] 字段中 1 的个数），并获取信号量计数。请注意，OSEventTbl[] 的大小由 #define 常量 OS_EVENT_TBL_SIZE 建立（参见 uCOS_II.H）。

### 参数

pevent 是指向信号量的指针。创建信号量时，此指针将返回给您的应用程序 [参见 OSSemCreate()]。

pdata 是指向类型为 OS_SEM_DATA 的数据结构的指针，该结构包含以下字段

```
INT16U OSCnt;
INT8U OSEventTbl[OS_EVENT_TBL_SIZE];
INT8U OSEventGrp;
```

### 返回值

OSSemQuery() 返回以下错误代码之一：

- OS_NO_ERR：调用成功。
- OS_ERR_EVENT_TYPE：您未传递指向信号量的指针。
- OS_ERR_PEVENT_NULL：pevent 为 NULL 指针。

### 注意/警告

- 1. 信号量必须在使用前创建。

### 示例

在此示例中，检查信号量的内容以确定在函数调用时正在等待的最高优先级任务。

```
OS_EVENT *DispSem;

void Task (void *pdata)
{
    OS_SEM_DATA sem_data;
    INT8U       err;
    INT8U       highest; /* Highest priority task waiting on sem. */
    INT8U       x;
    INT8U       y;


    pdata = pdata;
    for (;;) {
        .
        .
        .
        err = OSSemQuery(DispSem, &sem_data);
        if (err == OS_NO_ERR) {
            if (sem_data.OSEventGrp != 0x00) {
                y       = OSUnMapTbl[sem_data.OSEventGrp];
                x       = OSUnMapTbl[sem_data.OSEventTbl[y]];
                highest = (y << 3) + x;
                .
                .
            }
        }
        .
        .
    }
}
```

## OSStart()

```
void OSStart(void);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 3 | OS_CORE.C | 仅启动代码 | N/A |

OSStart() 在 µC/OS-II 下启动多任务。此函数通常从启动代码中调用，但在调用 OSInit() 之后。

### 参数

无

### 返回值

无

### 注意/警告

- 1. 调用 OSStart() 之前必须先调用 OSInit()。OSStart() 应仅由您的应用程序代码调用一次。如果多次调用 OSStart()，第二次及后续调用不会执行任何操作。

### 示例

```
void main (void)
{
    .       /* User Code       */
    .
    OSInit();       /* Initialize uC/OS-II   */
    .       /* User Code       */
    .
    OSStart();      /* Start Multitasking    */
    /* Any code here should NEVER be executed! */
}
```

## OSStatInit()

void OSStatInit(void);

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 3 | OS_CORE.C | 仅启动代码 | OS_TASK_STAT_EN && OS_TASK_CREATE_EXT_EN |

OSStatInit() 确定在没有其他任务执行时 32 位计数器可以达到的最大值。当您的应用程序中仅创建了一个任务且多任务已启动时，必须调用此函数；也就是说，此函数必须从创建的第一个且唯一的任务中调用。

### 参数

无

### 返回值

无

### 注意/警告

无

### 示例

```
/* void FirstAndOnlyTask (void *pdata)
{
    .
    .
    .
    OSStatInit();      /* Compute CPU capacity with no task running */
    .
    OSTaskCreate(...); /* Create the other tasks */
    OSTaskCreate(...);
    .
    for (;;) {
        .
        .
    }
}
```

## OSTaskChangePrio()

```
INT8U OSTaskChangePrio(INT8U oldprio, INT8U newprio);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 4 | OS_TASK.C | 仅任务 | OS_TASK_CHANGE_PRIO_EN |

OSTaskChangePrio() 更改任务的优先级。

### 参数

- oldprio 是要更改的任务的优先级编号。
- newprio 是新任务的优先级。

### 返回值

OSTaskChangePrio() 返回以下错误代码之一：

- OS_NO_ERR：任务优先级已更改。
- OS_PRIO_INVALID：旧优先级或新优先级等于或超过 OS_LOWEST_PRIO。
- OS_PRIO_EXIST：newprio 已存在。
- OS_PRIO_ERR：不存在具有指定旧优先级的任务（即，oldprio 指定的任务不存在）。

### 注意/警告

- 1. 所需的优先级不得已被分配；否则，将返回错误代码。此外，OSTaskChangePrio() 会验证要更改的任务是否存在。

### 示例

```
void TaskX (void *data)
{
    INT8U err;

    for (;;) {
        .
        .
        .
        err = OSTaskChangePrio(10, 15);
        .
        .
        .
    }
}
```

## OSTaskCreate()

```
INT8U OSTaskCreate(void (*task)(void *pd),
void *pdata,
OS_STK *ptos,
INT8U prio);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 4 | OS_TASK.C | 任务或启动代码 | OS_TASK_CREATE_EN |

OSTaskCreate() 创建一个任务，以便 µC/OS-II 可以对其进行管理。任务可以在多任务启动之前创建，也可以由运行中的任务创建。任务不能由 ISR 创建。任务必须编写为无限循环，如下所示，并且不得返回。

OSTaskCreate() 用于与 µC/OS 保持向后兼容，以及在不需要 OSTaskCreateExt() 的附加功能时使用。

取决于堆栈帧的构建方式，您的任务中断可能处于启用或禁用状态。有关详细信息，请查看特定于处理器的代码。

```
void Task (void *pdata)
{
    .
    .       /* Do something with 'pdata'    */
    for (;;) {       /* Task body, always an infinite loop. */
        .
        .
        /* Must call one of the following services: */
        /*    OSMboxPend()                            */
        /*    OSFlagPend()                            */
        /*    OSMutexPend()                           */
        /*    OSQPend()                               */
        /*    OSSemPend()                             */
        /*    OSTimeDly()                             */
        /*    OSTimeDlyHMSM()                         */
        /*    OSTaskSuspend()   (Suspend self)        */
        /*    OSTaskDel()       (Delete self)         */
        .
        .
    }
}
```



## Arguments

**task** 是任务代码的指针。

**pdata** 是指向可选数据区域的指针，用于在创建任务时向任务传递参数。就任务而言，它认为自己被调用并传递了参数 `pdata`。`pdata` 可用于向创建的任务传递参数。例如，你可以创建一个处理异步串行端口的通用任务。`pdata` 可用于向此任务传递其需要管理的串行端口的信息：端口地址、波特率、位数、奇偶校验等。

**ptos** 是指向任务栈顶的指针。栈用于在中断期间存储局部变量、函数参数、返回地址和 CPU 寄存器。栈的大小由任务的要求和预期的中断嵌套决定。确定栈的大小需要知道任务本身及所有嵌套函数的局部变量存储需要多少字节，以及中断的要求（考虑嵌套）。如果配置常量 `OS_STK_GROWTH` 设置为 1，则假设栈向下增长（即，从高内存到低内存）。因此 `ptos` 需要指向栈上最高 *有效* 内存位置。如果 `OS_STK_GROWTH` 设置为 0，则假设栈向相反方向增长（即，从低内存到高内存）。

**prio** 是任务优先级。每个任务必须分配一个唯一的优先级编号，编号越低，优先级越高（即，任务重要性）。

## Returned Value

`OSTaskCreate()` 返回以下错误代码之一：

| 代码 | 描述 |
|---|---|
| `OS_NO_ERR` | 函数执行成功。 |
| `OS_PRIO_EXIST` | 请求的优先级已存在。 |
| `OS_PRIO_INVALID` | `prio` 高于 `OS_LOWEST_PRIO`。 |
| `OS_NO_MORE_TCB` | µC/OS-II 没有更多可分配的 `OS_TCB`。 |

## Notes/Warnings

- 1. 任务的栈必须使用 `OS_STK` 类型声明。
- 2. 任务必须始终调用 µC/OS-II 提供的服务之一，以等待时间到期、挂起任务或等待事件发生（等待邮箱、队列或信号量）。这允许其他任务获得 CPU 控制权。
- 3. 不应使用任务优先级 0、1、2、3、`OS_LOWEST_PRIO` - 3、`OS_LOWEST_PRIO` - 2、`OS_LOWEST_PRIO` - 1 和 `OS_LOWEST_PRIO`，因为它们保留供 µC/OS-II 使用。这样最多可留给应用程序 56 个任务。

## Example 1

此示例表明 `Task1()` 接收到的参数未被使用，因此指针 `pdata` 设置为 `NULL`。请注意，我假设栈从高内存向低内存增长，因为我传递了栈 `Task1Stk[]` 的最高有效内存位置的地址。如果你使用的处理器中栈向相反方向增长，请将 `&Task1Stk[0]` 作为任务的栈顶传递。

将 `pdata` 赋值给其自身用于防止编译器发出关于 `pdata` 未被使用的警告。换句话说，如果我没有添加这一行，某些编译器会抱怨 'WARNING - variable `pdata` not used.'

```
OS_STK  Task1Stk[1024];

void main (void)
{
    INT8U err;

    .
    OSInit();                    /* Initialize µC/OS-II         */
    .
    OSTaskCreate(Task1,
                 (void *)0,
                 &Task1Stk[1023],
                 25);
    .
    OSStart();                   /* Start Multitasking          */
}

void Task1 (void *pdata)
{
    pdata = pdata;               /* Prevent compiler warning    */
    for (;;) {
        .                        /* Task code                   */
        .
    }
}
```

## Example 2

你可以创建一个可多次实例化的通用任务。例如，处理串行端口的任务可以传递一个描述特定端口（即端口地址和波特率）的数据结构的地址。请注意，每个任务都有自己的栈空间和自己的（不同）优先级。在此示例中，我任意决定 COM1 是两个端口中最重要的一个。

```
OS_STK *Comm1Stk[1024];
COMM_DATA Comm1Data;       /* Data structure containing COMM port */
                           /* Specific data for channel 1 */

OS_STK *Comm2Stk[1024];
COMM_DATA Comm2Data;       /* Data structure containing COMM port */
                           /* Specific data for channel 2 */

void main (void)
{
    INT8U err;

    .

    OSInit();              /* Initialize µC/OS-II */

    .

    /* Create task to manage COM1 */
    OSTaskCreate(CommTask,
                 (void *)&Comm1Data,
                 &Comm1Stk[1023],
                 25);

    /* Create task to manage COM2 */
    OSTaskCreate(CommTask,
                 (void *)&Comm2Data,
                 &Comm2Stk[1023],
                 26);

    .

    OSStart();             /* Start Multitasking */
}

void CommTask (void *pdata) /* Generic communication task */
{
    for (;;) {
        .                  /* Task code */
        .
    }
}
```

## OSTaskCreateExt()

```
INT8U OSTaskCreateExt(void (*task)(void *pd),
void *pdata,
OS_STK *ptos,
INT8U prio,
INT16U id,
OS_STK *pbos,
INT32U stk_size,
void *pext,
INT16U opt);
```

| 章节 | 文件 | 调用来源 | 由代码启用 |
| :--- | :--- | :--- | :--- |
| 4 | OS_TASK.C | 任务或启动代码 | N/A |

OSTaskCreateExt() 创建一个由 µC/OS-II 管理的任务。此函数的用途与 OSTaskCreate() 相同，但它允许你向 µC/OS-II 指定关于任务的附加信息。任务可以在多任务开始之前或由正在运行的任务创建。任务不能由 ISR 创建。任务必须编写为无限循环，如下所示，且不能返回。取决于堆栈帧的构建方式，你的任务中断可能处于启用或禁用状态。你需要查阅处理器特定代码以获取详细信息。请注意，前四个参数与 OSTaskCreate() 的参数完全相同。这样做是为了简化迁移到这个新的、更强大的函数。强烈建议你使用 OSTaskCreateExt() 而不是较旧的 OSTaskCreate() 函数，因为它灵活得多。

```
void Task (void *pdata)
{
    .
    /* Do something with 'pdata' */
    for (;;) { /* Task body, always an infinite loop. */
        .
        .
        /* Must call one of the following services: */
        /* OSMboxPend() */
        /* OSFlagPend() */
        /* OSMutexPend() */
        /* OSQPend() */
        /* OSSemPend() */
        /* OSTimeDly() */
        /* OSTimeDlyHMSM() */
        /* OSTaskSuspend() (Suspend self) */
        /* OSTaskDel() (Delete self) */
        .
        .
    }
}
```

## Arguments

- **task** 是任务代码的指针。

- **pdata** 是指向可选数据区域的指针，用于在创建任务时向任务传递参数。就任务而言，它认为自己被调用并传递了参数 `pdata`。`pdata` 可用于向创建的任务传递参数。例如，你可以创建一个处理异步串行端口的通用任务。`pdata` 可用于向此任务传递其需要管理的串行端口的信息：端口地址、波特率、位数、奇偶校验等。

- **ptos** 是指向任务栈顶的指针。栈用于在中断期间存储局部变量、函数参数、返回地址和 CPU 寄存器。此栈的大小由任务的要求和预期的中断嵌套决定。确定栈的大小需要知道任务本身及所有嵌套函数的局部变量存储需要多少字节，以及中断的要求（考虑嵌套）。如果配置常量 `OS_STK_GROWTH` 设置为 1，则假设栈向下增长（即，从高内存到低内存）。因此 `ptos` 需要指向栈上最高有效内存位置。如果 `OS_STK_GROWTH` 设置为 0，则假设栈向相反方向增长（即，从低内存到高内存）。

- **prio** 是任务优先级。每个任务必须分配一个唯一的优先级编号：编号越低，任务的优先级（即重要性）越高。

- **id** 是任务的 ID 编号。目前，ID 未在任何其他函数中使用，仅添加到 `OSTaskCreateExt()` 中以供将来扩展。你应将 `id` 设置为与任务优先级相同的值。

- **pbos** 是指向任务栈底的指针。如果配置常量 `OS_STK_GROWTH` 设置为 1，则假设栈向下增长（即，从高内存到低内存）；因此，`pbos` 必须指向最低的有效栈位置。如果 `OS_STK_GROWTH` 设置为 0，则假设栈向相反方向增长（即，从低内存到高内存）；因此，`pbos` 必须指向最高的有效栈位置。`pbos` 由栈检查函数 `OSTaskStkChk()` 使用。

- **stk_size** 指定任务栈的大小（以元素数量为单位）。如果 `OS_STK` 设置为 `INT8U`，则 `stk_size` 对应栈上可用的字节数。如果 `OS_STK` 设置为 `INT16U`，则 `stk_size` 包含栈上可用的 16 位条目数。最后，如果 `OS_STK` 设置为 `INT32U`，则 `stk_size` 包含栈上可用的 32 位条目数。

- **pext** 是指向用户提供的内存位置（通常是数据结构）的指针，用作 TCB 扩展。例如，此用户内存可在上下文切换期间保存浮点寄存器的内容、每个任务的执行时间、任务被切换进的次数等等。





opt 包含特定于任务的选项。低 8 位由 μC/OS-II 保留，但你可以使用高 8 位用于应用程序特定的选项。每个选项由一位或多位组成。当位（位）被置位时，选项被选中。当前版本的 μC/OS-II 支持以下选项：

- OS_TASK_OPT_STK_CHK 指定是否允许对任务进行堆栈检查。
- OS_TASK_OPT_STK_CLR 指定是否需要清除堆栈。
- OS_TASK_OPT_SAVE_FP 指定是否保存浮点寄存器。仅当你的处理器具有浮点硬件且处理器特定代码保存浮点寄存器时，此选项才有效。

有关其他选项，请参阅 uCOS_II.H。

### 返回值

OSTaskCreateExt() 返回以下错误代码之一：

- OS_NO_ERR 如果函数执行成功。
- OS_PRIO_EXIST 如果请求的优先级已存在。
- OS_PRIO_INVALID 如果 prio 高于 OS_LOWEST_PRIO。
- OS_NO_MORE_TCB 如果 μC/OS-II 没有更多的 OS_TCB 可分配。

### 注意/警告

- 1. 堆栈必须使用 OS_STK 类型声明。
- 2. 任务必须始终调用 μC/OS-II 提供的服务之一，以等待时间到期、挂起任务或等待事件发生（等待邮箱、队列或信号量）。这允许其他任务获得 CPU 控制权。
- 3. 不应使用任务优先级 0、1、2、3、OS_LOWEST_PRIO-3、OS_LOWEST_PRIO-2、OS_LOWEST_PRIO-1 和 OS_LOWEST_PRIO，因为它们由 μC/OS-II 保留使用。这样最多可留给你 56 个应用程序任务。

### 示例 1

- E1(1) 任务控制块使用名为 OS_TASK_USER_DATA 的用户定义数据结构进行扩展，在此示例中，该结构包含任务名称以及其他字段。
- E1(2) 任务名称使用标准库函数 strcpy() 进行初始化。
- E1(3) 此外，此处假设所使用处理器的堆栈向下增长（即，OS_STK_GROWTH 设置为 1；TOS 代表栈顶，BOS 代表栈底）。
- E1(4) 请注意，此任务已启用堆栈检查，因此你可以调用 OSTaskStkChk()。

```
typedef struct {
    char    OSTaskName[20];
    INT16U  OSTaskCtr;
    INT16U  OSTaskExecTime;
    INT32U  OSTaskTotExecTime;
} OS_TASK_USER_DATA;

OS_STK    TaskStk[1024];
TASK_USER_DATA TaskUserData;

void main (void)
{
    INT8U err;

    .
    OSInit();
    .
    strcpy(TaskUserData.TaskName, "MyTaskName");
    err = OSTaskCreateExt(Task,
        (void *)0,
        &TaskStk[1023],
        10,
        &TaskStk[0],
        1024,
        (void *)&TaskUserData,
        OS_TASK_OPT_STK_CHK);
    .
    OSStart();
}

void Task(void *pdata)
{
    pdata = pdata;       /* Avoid compiler warning*/
    for (;;) {
        .
        .
        .
    }
}
/* Task code*/
```

### 示例 2

- E2(1) 现在创建一个任务，但这次是在堆栈向上增长的处理器上。Intel MCS-51 就是这样的处理器示例。在此情况下，OS_STK_GROWTH 设置为 0。
- E2(2) 请注意，此任务已启用堆栈检查，因此你可以调用 OSTaskStkChk()（TOS 代表栈顶，BOS 代表栈底）。

```
OS_STK *TaskStk[1024];

void main (void)
{
    INT8U err;

    .
    OSInit();                    /* Initialize µC/OS-II */
    .
    err = OSTaskCreateExt(Task,
                          (void *)0,
                          &TaskStk[0],      /* Stack grows up (TOS) */ (1)
                          10,
                          10,
                          &TaskStk[1023],   /* Stack grows up (BOS) */ (1)
                          1024,
                          (void *)0,
                          OS_TASK_OPT_STK_CHK); /* Stack checking enabled */ (2)
    .
    OSStart();                   /* Start Multitasking */
}

void Task (void *pdata)
{
    pdata = pdata;               /* Avoid compiler warning */
    for (;;) {
        .
        .                        /* Task code */
        .
    }
}
```

## OSTaskDel()

```
INT8U OSTaskDel(INT8U prio);
```

| 章节 | 文件 | 调用来源 | 代码由以下启用 |
| :--- | :--- | :--- | :--- |
| 4 | OS_TASK.C | 仅任务 | OS_TASK_DEL_EN |

OSTaskDel() 通过指定要删除的任务的优先级号来删除任务。调用任务可以通过指定其自身的优先级号或 OS_PRIO_SELF（如果任务不知道其自身优先级号）来删除自身。被删除的任务将返回到休眠状态。可以通过调用 OSTaskCreate() 或 OSTaskCreateExt() 重新创建被删除的任务，使任务再次处于活动状态。

### 参数

- prio 是要删除的任务的优先级号。通过传递 OS_PRIO_SELF 可以删除调用任务，在这种情况下，将执行下一个最高优先级任务。

### 返回值

OSTaskDel() 返回以下错误代码之一：

- OS_NO_ERR 如果任务不删除自身。
- OS_TASK_DEL_IDLE 如果你尝试删除空闲任务（当然这是不允许的）。
- OS_TASK_DEL_ERR 如果要删除的任务不存在。
- OS_PRIO_INVALID 如果你指定的任务优先级高于 OS_LOWEST_PRIO。
- OS_TASK_DEL_ISR 如果你尝试从 ISR 中删除任务。

### 注意/警告

- 1. OSTaskDel() 验证你不是试图删除 μC/OS-II 空闲任务。
- 2. 删除拥有资源的任务时必须小心。相反，请考虑使用 OSTaskDelReq() 作为更安全的方法。

### Example

```
void TaskX (void *pdata)
{
    INT8U err;
    for (;;) {
        .
        .
        err = OSTaskDel(10);    /* Delete task with priority 10 */
        if (err == OS_NO_ERR) {
            .
            /* Task was deleted */
            .
        }
        .
        .
    }
}
```

## OSTaskDelReq()

```
INT8U OSTaskDelReq(INT8U prio);
```

| 章节 | 文件 | 调用来源 | 代码由以下启用 |
| :--- | :--- | :--- | :--- |
| 4 | OS_TASK.C | 仅任务 | OS_TASK_DEL_EN |

OSTaskDelReq() 请求任务删除自身。基本上，当你需要删除可能拥有资源（例如，任务可能拥有一个信号量）的任务时，请使用 OSTaskDelReq()。在这种情况下，你不希望在资源释放之前删除任务。请求任务调用 OSTaskDelReq() 以指示该任务需要被删除。但是，任务的删除被推迟到由要删除的任务执行。换句话说，当任务重新获得 CPU 控制权时，任务才实际被删除。例如，假设任务 10 需要被删除。想要删除此任务的任务（例如任务 5）调用 OSTaskDelReq(10)。当任务 10 执行时，它调用 OSTaskDelReq(OS_PRIO_SELF) 并监视返回值。如果返回值是 OS_TASK_DEL_REQ，则任务 10 被要求删除自身。此时，任务 10 调用 OSTaskDel(OS_PRIO_SELF)。任务 5 通过调用 OSTaskDelReq(10) 并检查返回代码来了解任务 10 是否已被删除。如果返回代码是 OS_TASK_NOT_EXIST，则任务 5 知道任务 10 已被删除。任务 5 可能需要定期检查，直到返回 OS_TASK_NOT_EXIST。

### 参数

prio 是要删除的任务的优先级号。如果你指定 OS_PRIO_SELF，则是在询问是否有其他任务希望删除当前任务。

### 返回值

OSTaskDelReq() 返回以下错误代码之一：

- OS_NO_ERR：如果任务删除已注册。
- OS_TASK_NOT_EXIST：如果任务不存在。请求任务可以监视此返回代码，以查看任务是否实际已被删除。
- OS_TASK_DEL_IDLE：如果你要求删除空闲任务（显然这是不允许的）。
- OS_PRIO_INVALID：如果你指定的任务优先级高于 OS_LOWEST_PRIO 或未指定 OS_PRIO_SELF。
- OS_TASK_DEL_REQ：如果某个任务（可能是另一个任务）请求删除正在运行的任务。

### 注意/警告

- 1. OSTaskDelReq() 验证你不是试图删除 μC/OS-II 空闲任务。

### Example

```
void TaskThatDeletes (void *pdata) /* My priority is 5 */
{
    INT8U err;

    for (;;) {
        .
        .
        err = OSTaskDelReq(10); /* Request task #10 to delete itself */
        if (err == OS_NO_ERR) {
            while (err != OS_TASK_NOT_EXIST) {
                err = OSTaskDelReq(10);
                OSTimeDly(1); /* Wait for task to be deleted */
            }
            .
            /* Task #10 has been deleted */
        }
        .
        .
    }
}
```

```
void TaskToBeDeleted (void *pdata) /* My priority is 10 */
{
    .
    .
    pdata = pdata;
    for (;;) {
        OSTimeDly(1);
        if (OSTaskDelReq(OS_PRIO_SELF) == OS_TASK_DEL_REQ) {
            /* Release any owned resources; */
            /* De-allocate any dynamic memory; */
            OSTaskDel(OS_PRIO_SELF);
        }
    }
}
```



## OSTaskQuery()

```
INT8U OSTaskQuery(INT8U prio, OS_TCB *pdata);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
| :--- | :--- | :--- | :--- |
| 4 | OS_TASK.C | 任务或 ISR | N/A |

OSTaskQuery() 获取有关任务的信息。您的应用程序必须分配一个 OS_TCB 数据结构，以接收所需任务控制块的快照。您的副本包含 OS_TCB 结构中的 *每* 个字段。在访问 OS_TCB 结构的内容时应当小心，尤其是 OSTCBNext 和 OSTCBPrev，因为它们分别指向创建的任务链中的下一个和上一个 OS_TCB。您可以使用此函数提供调试器内核感知。

### 参数

- prio 是您希望获取数据的任务的优先级。您可以通过指定 OS_PRIO_SELF 来获取调用任务的信息。
- pdata 是指向类型为 OS_TCB 的结构的指针，该结构包含任务控制块的副本。

### 返回值

OSTaskQuery() 返回以下错误代码之一：

- OS_NO_ERR 如果调用成功。
- OS_PRIO_ERR 如果您尝试从无效任务获取信息。
- OS_PRIO_INVALID 如果您指定的优先级高于 OS_LOWEST_PRIO。

### 注意/警告

- 1. 任务控制块中的字段取决于以下配置选项（请参阅 OS_CFG.H）：
  - OS_TASK_CREATE_EN
  - OS_Q_EN
  - OS_FLAG_EN
  - OS_MBOX_EN
  - OS_SEM_EN
  - OS_TASK_DEL_EN

### 示例

```
void Task (void *pdata)
{
    OS_TCB    task_data;
    INT8U     err;
    void     *pext;
    INT8U     status;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSTaskQuery(OS_PRIO_SELF, &task_data);
        if (err == OS_NO_ERR) {
            pext  = task_data.OSTCBExtPtr; /* Get TCB extension pointer */
            status = task_data.OSTCBStat;   /* Get task status */
            .
            .
        }
        .
        .
    }
}
```

## OSTaskResume()

```
INT8U OSTaskResume(INT8U prio);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 4 | OS_TASK.C | 仅任务 | OS_TASK_SUSPEND_EN |

OSTaskResume() 恢复通过 OSTaskSuspend() 函数挂起的任务。事实上，OSTaskResume() 是唯一可以取消挂起已挂起任务的函数。

### 参数

- prio 指定要恢复的任务的优先级。

### 返回值

OSTaskResume() 返回以下错误代码之一：

- OS_NO_ERR 如果调用成功。
- OS_TASK_RESUME_PRIO 如果您尝试恢复的任务不存在。
- OS_TASK_NOT_SUSPENDED 如果要恢复的任务未被挂起。
- OS_PRIO_INVALID 如果 prio 高于或等于 OS_LOWEST_PRIO。

### 注意/警告

无

### 示例

```
void TaskX (void *pdata)
{
    INT8U err;

    for (;;) {
        .
        .
        err = OSTaskResume(10); /* Resume task with priority 10 */
        if (err == OS_NO_ERR) { /* Task was resumed */
            .
            .
        }
    }
}
```

## OSTaskStkChk()

```
INT8U OSTaskStkChk(INT8U prio, OS_STK_DATA *pdata);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 4 | OS_TASK.C | 任务代码 | OS_TASK_CREATE_EXT |

OSTaskStkChk() 确定任务的堆栈统计信息。具体来说，它计算空闲堆栈空间的大小，以及指定任务使用的堆栈空间的大小。此函数要求任务使用 OSTaskCreateExt() 创建，并且您在 opt 参数中指定 OS_TASK_OPT_STK_CHK。

堆栈大小调整是通过从堆栈底部开始，计算堆栈上 0 条目的数量，直到找到非零值为止。当然，这假设任务创建时堆栈被清除。为此，您需要在创建任务时将 OS_TASK_OPT_STK_CLR 设置为 1 作为选项。如果您的启动代码清除所有 RAM 并且您从不删除任务，则可以将 OS_TASK_OPT_STK_CLR 设置为 0。这将减少 OSTaskCreateExt() 的执行时间。

### 参数

- prio 是您希望获取堆栈信息的任务的优先级。您可以通过传递 OS_PRIO_SELF 来检查调用任务的堆栈。

- pdata 是指向类型为 OS_STK_DATA 的变量的指针，该变量包含以下字段：

```
INT32U OSFree;    /* Number of bytes free on the stack    */
INT32U OSUsed;    /* Number of bytes used on the stack    */
```

### 返回值

OSTaskStkChk() 返回以下错误代码之一：

- OS_NO_ERR 如果您指定了有效参数且调用成功。
- OS_PRIO_INVALID 如果您指定的任务优先级高于 OS_LOWEST_PRIO 或您未指定 OS_PRIO_SELF。
- OS_TASK_NOT_EXIST 如果指定的任务不存在。
- OS_TASK_OPT_ERR 如果您在任务由 OSTaskCreateExt() 创建时未指定 OS_TASK_OPT_STK_CHK，或者您使用 OSTaskCreate() 创建任务。

### 注意/警告

- 1. 此任务的执行时间取决于任务堆栈的大小，因此是不确定的。

- 2. 您的应用程序可以通过添加 OS_STK_DATA 数据结构的两个字段 .OSFree 和 .OSUsed 来确定任务堆栈的总空间（以字节数计）。

- 3. 从技术上讲，此函数可以由 ISR 调用，但由于可能的执行时间较长，不建议这样做。

### 示例

```
void Task (void *pdata)
{
    OS_STK_DATA stk_data;
    INT32U      stk_size;

    for (;;) {
        .
        .
        err = OSTaskStkChk(10, &stk_data);
        if (err == OS_NO_ERR) {
            stk_size = stk_data.OSFree + stk_data.OSUsed;
        }
        .
        .
    }
}
```

## OSTaskSuspend()

```
INT8U OSTaskSuspend(INT8U prio);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 4 | OS_TASK.C | 仅任务 | OS_TASK_SUSPEND_EN |

OSTaskSuspend() 无条件挂起（或阻塞）任务的执行。调用任务可以通过指定其自身优先级号或 OS_PRIO_SELF（如果任务不知道其自身优先级号）来挂起自身。在这种情况下，另一个任务需要恢复已挂起的任务。如果当前任务被挂起，则会发生重新调度，µC/OS-II 运行下一个最高优先级的就绪任务。恢复已挂起任务的唯一方法是调用 OSTaskResume()。

任务挂起是累加的，这意味着如果被挂起的任务被延迟直到 n 个时钟滴答过期，则只有在时间过期且挂起被移除时，任务才会恢复。此外，如果挂起的任务正在等待信号量且信号量被发出，则该任务将从信号量等待列表中移除（如果它是等待信号量的最高优先级任务），但直到挂起被移除后才会恢复执行。

### 参数

- **prio**: 指定要挂起的任务的优先级。您可以通过传递 OS_PRIO_SELF 来挂起调用任务，在这种情况下，将执行下一个最高优先级的任务。

### 返回值

OSTaskSuspend() 返回以下错误代码之一：

- **OS_NO_ERR**: 如果调用成功。
- **OS_TASK_SUSPEND_IDLE**: 如果您尝试挂起 µC/OS-II 空闲任务，这是不允许的。
- **OS_PRIO_INVALID**: 如果您指定的优先级高于允许的最大值（即，您指定的优先级为 OS_LOWEST_PRIO 或更高）或您未指定 OS_PRIO_SELF。
- **OS_TASK_SUSPEND_PRIO**: 如果您尝试挂起的任务不存在。

### 注意/警告

- 1. OSTaskSuspend() 和 OSTaskResume() 必须成对使用。
- 2. 已挂起的任务只能通过 OSTaskResume() 恢复。

### 示例

```
void TaskX (void *pdata)
{
    INT8U err;

    for (;;) {
        .
        .
        err = OSTaskSuspend(OS_PRIO_SELF);       /* Suspend current task      */
        .               /* Execution continues when ANOTHER task .. */
        .               /* .. explicitly resumes this task.         */
        .
    }
}
```

## OSTimeDly()

```
void OSTimeDly(INT16U ticks);
```

| 章节 | 文件 | 调用自 | 代码启用条件 |
|---|---|---|---|
| 5 | OS_TIME.C | 仅任务 | N/A |

OSTimeDly() 允许任务延迟自身指定数量的时钟滴答。当时钟滴答数大于零时，总是会发生重新调度。有效延迟范围为 1 到 65,535 个滴答。延迟为 0 表示任务不延迟，OSTimeDly() 立即返回给调用者。实际延迟时间取决于滴答率（请参阅配置文件 OS_CFG.H 中的 OS_TICKS_PER_SEC）。

### 参数

ticks 是延迟当前任务的时钟滴答数。

### 返回值

无

### 注意/警告

- 1. 请注意，以值 0 调用此函数会导致无延迟，函数立即返回给调用者。
- 2. 为确保任务延迟指定数量的滴答，您应考虑使用比指定值多一个滴答的延迟值。例如，要使任务延迟至少 10 个滴答，您应指定值 11。

### 示例

```
void TaskX (void *pdata)
{
    for (;;) {
    .
    .
    .
    OSTimeDly(10);   /* Delay task for 10 clock ticks */
    .
    .
    }
}
```





## OSTimeDlyHMSM()

```
void OSTimeDlyHMSM (INT8U hours, INT8U minutes, INT8U seconds, INT8U milli);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 5 | OS_TIME.C | 仅任务 | 不适用 |

OSTimeDlyHMSM() 允许任务延迟用户指定的时间，单位为小时、分钟、秒和毫秒。与时钟滴答相比，这种格式更方便、更自然。当至少一个参数非零时，总会发生重新调度。

### 参数

- **hours**: 任务延迟的小时数。有效取值范围为 0 到 255。
- **minutes**: 任务延迟的分钟数。有效取值范围为 0 到 59。
- **seconds**: 任务延迟的秒数。有效取值范围为 0 到 59。
- **milli**: 任务延迟的毫秒数。有效取值范围为 0 到 999。请注意，该参数的分辨率为时钟滴答率的整数倍。例如，如果时钟滴答率设置为 100Hz，则 4ms 的延迟将不产生任何延迟。延迟将四舍五入到最近的滴答。因此，15ms 的延迟实际上会产生 20ms 的延迟。

### 返回值

OSTimeDlyHMSM() 返回以下错误代码之一：

- **OS_NO_ERR**: 指定的参数有效且调用成功。
- **OS_TIME_INVALID_MINUTES**: 分钟参数大于 59。
- **OS_TIME_INVALID_SECONDS**: 秒参数大于 59。
- **OS_TIME_INVALID_MILLI**: 毫秒参数大于 999。
- **OS_TIME_ZERO_DLY**: 四个参数均为 0。

### 注意/警告

- 1. 请注意，OSTimeDlyHMSM(0,0,0,0)（即小时、分钟、秒、毫秒）不会产生任何延迟，函数将返回给调用者。此外，如果总延迟时间超过 65,535 个时钟滴答，则无法通过调用 OSTimeDlyResume() 中止延迟并恢复任务。

### 示例

```
void TaskX (void *pdata)
{
   for (;;) {
      .
      .
      OSTimeDlyHMSM(0, 0, 1, 0); /* Delay task for 1 second */
      .
      .
   }
}
```

## OSTimeDlyResume()

```
INT8U OSTimeDlyResume(INT8U prio);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 5 | OS_TIME.C | 仅任务 | 不适用 |

OSTimeDlyResume() 恢复通过调用 OSTimeDly() 或 OSTimeDlyHMSM() 延迟的任务。

### 参数

prio 指定要恢复的任务的优先级。

### 返回值

OSTimeDlyResume() 返回以下错误代码之一：

- OS_NO_ERR: 调用成功。
- OS_PRIO_INVALID: 指定的任务优先级大于 OS_LOWEST_PRIO。
- OS_TIME_NOT_DLY: 任务未在等待时间到期。
- OS_TASK_NOT_EXIST: 任务未被创建。

### 注意/警告

- 1. 请注意，不得调用此函数来恢复正在等待带超时事件的任务。这种情况会使任务看起来像是发生了超时（除非您希望产生此效果）。
- 2. 无法恢复调用 OSTimeDlyHMSM() 且合计时间超过 65,535 个时钟滴答的任务。换句话说，如果时钟滴答以 100Hz 运行，则无法恢复调用了 OSTimeDlyHMSM(0, 10, 55, 350) 或更高值的延迟任务。
  (10 分钟 * 60 + (55 + 0.35) 秒) * 100 滴答/秒

### 示例

```
void TaskX (void *pdata)
{
INT8U err;

pdata = pdata;
for (;;) {
.
err = OSTimeDlyResume(10); /* Resume task with priority 10 */
if (err == OS_NO_ERR) {
/* Task was resumed */
.
.
}
.
}
}
```

## OSTimeGet()

```
INT32U OSTimeGet(void);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 5 | OS_TIME.C | 任务或 ISR | 不适用 |

OSTimeGet() 获取系统时钟的当前值。系统时钟是一个 32 位计数器，用于计算自上电以来或自系统时钟上次设置以来的时钟滴答数。

### 参数

无

### 返回值

当前系统时钟值（以滴答数为单位）。

### 注意/警告

无

### 示例

```
void TaskX (void *pdata)
{
    INT32U clk;

    for (;;) {
        .
        .
        clk = OSTimeGet(); /* Get current value of system clock */
        .
        .
    }
}
```

## OSTimeSet()

```
void OSTimeSet(INT32U ticks);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 5 | OS_TIME.C | 任务或 ISR | 不适用 |

OSTimeSet() 设置系统时钟。系统时钟是一个 32 位计数器，用于计算自上电以来或自系统时钟上次设置以来的时钟滴答数。

### 参数

ticks 是系统时钟的所需值，以滴答为单位。

### 返回值

无

### 注意/警告

无

### 示例

```
void TaskX (void *pdata)
{
    for (;;) {
        .
        .
        .
        OSTimeSet(0L); /* Reset the system clock */
        .
        .
        .
    }
}
```

## OSTimeTick()

```
void OSTimeTick(void);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 5 | OS_TIME.C | 任务或 ISR | 不适用 |

OSTimeTick() 处理一个时钟滴答。µC/OS-II 会检查所有任务，以查看它们是否正在等待时间到期（因为它们调用了 OSTimeDly() 或 OSTimeDlyHMSM()），或者正在等待事件发生直到超时。

### 参数

无

### 返回值

无

### 注意/警告

- 1. OSTimeTick() 的执行时间与应用程序中创建的任务数量成正比。OSTimeTick() 可以由 ISR 或任务调用。如果由任务调用，该任务的优先级应非常高（即，优先级数字应很低），因为该函数负责更新延迟和超时。

### 示例

(Intel 80x86, 实模式, 大模型)

```
_OSTickISR PROC FAR
    PUSHA                   ; Save processor context
    PUSH ES
    PUSH DS
:
    MOV  AX, SEG(_OSIntNesting)    ; Reload DS
    MOV  DS, AX
    INC  BYTE PTR DS:_OSIntNesting ; Notify uC/OS-II of ISR
:
    CMP  BYTE PTR DS:_OSIntNesting, 1 ; if (OSIntNesting == 1)
    JNE  SHORT _OSTickISR1
    MOV  AX, SEG(_OSTCBCur)        ;   Reload DS
    MOV  DS, AX
    LES  BX, DWORD PTR DS:_OSTCBCur ;   OSTCBCur->OSTCBStkPtr = SS:SP
    MOV  ES:[BX+2], SS
    MOV  ES:[BX+0], SP
    CALL FAR PTR _OSTimeTick       ;   Process clock tick
.
    .                              ; User Code to clear interrupt
.
    CALL FAR PTR _OSIntExit        ; Notify _C/OS-II of end of ISR
    POP  DS                        ; Restore processor registers
    POP  ES
    POPA
:
    IRET                           ; Return to interrupted task
_OSTickISR ENDP
```

## OSVersion()

```
INT16U OSVersion(void);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 3 | OS_CORE.C | 任务或 ISR | 不适用 |

OSVersion() 获取 µC/OS-II 的当前版本。

### 参数

无

### 返回值

版本以 x.yy 乘以 100 返回。例如，v2.52 将作为 252 返回。

### 注意/警告

无

### 示例

```
void TaskX (void *pdata)
{
    INT16U os_version;

    for (;;) {
        .
        .
        os_version = OSVersion(); /* Obtain µC/OS-II's version */
        .
        .
    }
}
```

# µC/OS-II 配置手册

本章介绍了 µC/OS-II 的可配置元素。由于 µC/OS-II 以源代码形式提供，配置是通过一系列 #define 常量完成，这些常量位于 OS_CFG.H 中，并且应为您开发的每个项目/产品存在。换句话说，配置是通过条件编译完成的。

本节描述了 OS_CFG.H 中的每个 #define 常量。

### 17.00 杂项

#### OS_ARG_CHK_EN

OS_ARG_CHK_EN 指示是否希望 µC/OS-II 的大多数函数执行参数检查。当设置为 1 时，µC/OS-II 将确保传递给函数的指针非 NULL，传递的参数在允许范围内，等等。OS_ARG_CHK_EN 的添加是为了减少 µC/OS-II 所需的代码空间和处理时间。如果必须将代码空间减少到最小，请将 OS_ARG_CHK_EN 设置为 0。通常，您应始终启用参数检查，因此应将 OS_ARG_CHK_EN 设置为 1。

#### OS_CPU_HOOKS_EN

OS_CPU_HOOKS_EN 指示 OS_CPU_C.C 是否声明钩子函数（设置为 1 时声明，设置为 0 时不声明）。请记住，µC/OS-II 期望存在九个函数，这些函数可以在移植层（即 OS_CPU_C.C 中）或由应用程序代码定义。这些函数为

- OSInitHookBegin()
- OSInitHookEnd()
- OSTaskCreateHook()
- OSTaskDelHook()
- OSTaskIdleHook()
- OSTaskStatHook()
- OSTaskSwHook()
- OSTCBInitHook()
- OSTimeTickHook()





### OS_LOWEST_PRIO

OS_LOWEST_PRIO 指定应用程序中打算使用的最低任务优先级（即最大数字），用于减少 µC/OS-II 所需的 RAM 量。请记住，µC/OS-II 的优先级范围可从 0（最高优先级）到最大 63（最低可能优先级）。将 OS_LOWEST_PRIO 设置为小于 63 的值意味着您的应用程序无法创建优先级数字高于 OS_LOWEST_PRIO 的任务。事实上，µC/OS-II 为自身保留了优先级 OS_LOWEST_PRIO 和 OS_LOWEST_PRIO-1；OS_LOWEST_PRIO 保留给空闲任务 OS_TaskIdle()，OS_LOWEST_PRIO-1 保留给统计任务 OS_TaskStat()。因此，您的应用程序任务优先级可取 0 到 OS_LOWEST_PRIO-2 之间的值（包含）。OS_LOWEST_PRIO 指定的最低任务优先级与 OS_MAX_TASKS 无关。例如，您可以将 OS_MAX_TASKS 设置为 10，将 OS_LOWEST_PRIO 设置为 32，并最多拥有 10 个应用程序任务，每个任务的任务优先级值可在 0 到 30 之间（包含）。请注意，每个任务仍必须具有不同的优先级值。您必须始终将 OS_LOWEST_PRIO 设置为大于系统中应用程序任务数量的值。例如，如果您将 OS_MAX_TASKS 设置为 20，将 OS_LOWEST_PRIO 设置为 10，则无法创建超过八个应用程序任务（0, ..., 7）。您只是在浪费 RAM。

### OS_MAX_EVENTS

OS_MAX_EVENTS 指定可分配的事件控制块的最大数量。每个消息邮箱、消息队列、互斥信号量或信号量对象都需要一个事件控制块。例如，如果您有 10 个邮箱、五个队列、四个互斥量和三个信号量，则必须将 OS_MAX_EVENTS 设置为至少 22。OS_MAX_EVENTS 必须大于 0。另请参见 OS_MBOX_EN、OS_Q_EN、OS_MUTEX_EN 和 OS_SEM_EN。

### OS_MAX_FLAGS

OS_MAX_FLAGS 指定应用程序中需要的事件标志的最大数量。OS_MAX_FLAGS 必须大于 0。要使用事件标志服务，还需要将 OS_FLAG_EN 设置为 1。

### OS_MAX_MEM_PART

OS_MAX_MEM_PART 指定 OS_MEM.C 中的内存分区管理器可管理的内存分区的最大数量。但是，要使用内存分区，还需要将 OS_MEM_EN 设置为 1。如果打算使用内存分区，OS_MAX_MEM_PART 必须大于 0。换句话说，您只能拥有一个内存分区。

### OS_MAX_QS

OS_MAX_QS 指定应用程序可创建的消息队列的最大数量。要使用消息队列服务，还需要将 OS_Q_EN 设置为 1。OS_MAX_QS 必须大于 0。换句话说，您只能拥有一个消息队列。

### OS_MAX_TASKS

OS_MAX_TASKS 指定应用程序中可存在的应用程序任务的最大数量。请注意，OS_MAX_TASKS 不能大于 62，因为 µC/OS-II 目前为自身保留了两个任务（请参见 uCOS_II.H 中的 OS_N_SYS_TASKS）。如果将 OS_MAX_TASKS 设置为系统中任务的精确数量，则需要确保在添加更多任务时修改此值。相反，如果将 OS_MAX_TASKS 设置为远高于当前任务需求的值（以备将来扩展），则是在浪费宝贵的 RAM。如果 RAM 对您的产品不是问题，则应将 OS_MAX_TASKS 设置为 62。

### OS_TASK_IDLE_STK_SIZE

OS_TASK_IDLE_STK_SIZE 指定 µC/OS-II 空闲任务堆栈的大小。大小不是以字节指定，而是以元素数量指定。这是因为堆栈被声明为 OS_STK 类型。空闲任务堆栈的大小取决于您使用的处理器和预期的最深中断嵌套级别。空闲任务中做的事情很少，但您应至少留出足够空间来存储堆栈上的所有处理器寄存器，并留出足够存储空间来处理所有嵌套中断。

### OS_TASK_STAT_EN

OS_TASK_STAT_EN 指定是否可以启用 µC/OS-II 统计任务及其初始化函数。当设置为 1 时，将启用统计任务 OS_TaskStat() 和统计任务初始化函数。OS_TaskStat() 计算应用程序的 CPU 使用率。启用后，它每秒执行一次并计算 8 位变量 OSCPUUsage，该变量提供应用程序的 CPU 使用百分比。OS_TaskStat() 每次执行时都会调用 OS_TaskStatHook()，以便您根据需要添加自己的统计信息。有关统计任务的详细信息，请参见 OS_CORE.C。OS_TaskStat() 的优先级始终设置为 OS_LOWEST_PRIO-1。

当 OS_TASK_STAT_EN 设置为 0 时，不会声明全局变量 OSCPUUsage、OSIdleCtrMax、OSIdleCtrRun、OSTaskStatStk[] 和 OSStatRdy，如果您不打算使用统计任务，这将减少 µC/OS-II 所需的 RAM 量。OSIdleCtrRun 包含 OSIdleCtr 每秒清零前的快照。µC/OS-II 不会将 OSIdleCtrRun 用于任何其他目的。但是，如果需要，您可以读取和显示 OSIdleCtrRun。

### OS_TASK_STAT_STK_SIZE

OS_TASK_STAT_STK_SIZE 指定 µC/OS-II 统计任务堆栈的大小。大小不是以字节指定，而是以元素数量指定。这是因为堆栈被声明为 OS_STK 类型。统计任务堆栈的大小取决于您使用的处理器以及以下操作的最大值：

- 执行 32 位算术运算（减法和除法）相关的堆栈增长
- 调用 OSTimeDly() 相关的堆栈增长
- 调用 OSTaskStatHook() 相关的堆栈增长
- 预期的最深中断嵌套级别

如果要对此任务运行堆栈检查并确定其实际堆栈需求，必须通过将 OS_TASK_CREATE_EXT_EN 设置为 1 来启用 OSTaskCreateExt() 的代码生成。同样，OS_TaskStat() 的优先级始终设置为 OS_LOWEST_PRIO-1。

### OS_SCHED_LOCK_EN

该常量用于启用（设置为 1 时）或禁用（设置为 0 时）两个函数 OSSchedLock() 和 OSSchedUnlock() 的代码生成。

### OS_TICKS_PER_SEC

OS_TICKS_PER_SEC 指定调用 OSTimeTick() 的速率。由您的初始化代码确保以此速率调用 OSTimeTick()。该常量由 OSStatInit()、OS_TaskStat() 和 OSTimeDlyHMSM() 使用。

## 17.01 事件标志

### OS_FLAG_EN

OS_FLAG_EN 用于启用（设置为 1 时）或禁用（设置为 0 时）所有事件标志服务和数据结构的代码生成，当应用程序不需要使用事件标志时，这将减少所需的代码和数据空间。当 OS_FLAG_EN 设置为 0 时，无需启用或禁用本节中的任何其他 #define 常量。

### OS_FLAG_WAIT_CLR_EN

OS_FLAG_WAIT_CLR_EN 用于启用（设置为 1 时）或禁用（设置为 0 时）用于等待事件标志为 0 而非 1 的代码生成。通常，您希望等待事件标志被置位。但是，您可能也希望等待事件标志被清除，因此需要启用此选项。

### OS_FLAG_ACCEPT_EN

OS_FLAG_ACCEPT_EN 用于启用（设置为 1 时）或禁用（设置为 0 时）函数 OSFlagAccept() 的代码生成。

### OS_FLAG_DEL_EN

OS_FLAG_DEL_EN 用于启用（设置为 1 时）或禁用（设置为 0 时）函数 OSFlagDel() 的代码生成。

### OS_FLAG_QUERY_EN

OS_FLAG_QUERY_EN 用于启用（设置为 1 时）或禁用（设置为 0 时）函数 OSFlagQuery() 的代码生成。

## 17.02 消息邮箱

### OS_MBOX_EN

该常量用于启用（设置为 1 时）或禁用（设置为 0 时）所有消息邮箱服务和数据结构的代码生成，当应用程序不需要使用消息邮箱时，这将减少所需的代码空间。当 OS_MBOX_EN 设置为 0 时，无需启用或禁用本节中的任何其他 #define 常量。

### OS_MBOX_ACCEPT_EN

该常量用于启用（设置为 1 时）或禁用（设置为 0 时）函数 OSMboxAccept() 的代码生成。





### OS_MBOX_DEL_EN

该常量启用（设置为 1 时）或禁用（设置为 0 时）函数 OSMboxDel() 的代码生成。

### OS_MBOX_POST_EN

OS_MBOX_POST_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSMboxPost() 的代码生成。如果您决定改用功能更强大的函数 OSMboxPostOpt()，可以禁用此函数的代码生成。

### OS_MBOX_POST_OPT_EN

OS_MBOX_POST_OPT_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSMboxPostOpt() 的代码生成。如果您不需要 OSMboxPostOpt() 提供的附加功能，可以禁用此函数的代码生成。OSMboxPost() 生成的代码更少。

### OS_MBOX_QUERY_EN

OS_MBOX_QUERY_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSMboxQuery() 的代码生成。

## 17.03 内存管理

### OS_MEM_EN

OS_MEM_EN 启用（设置为 1 时）或禁用（设置为 0 时）µC/OS-II 分区内存管理器及其关联数据结构的所有代码生成。当您的应用程序不需要使用内存分区时，此功能可减少所需的代码和数据空间。

### OS_MEM_QUERY_EN

OS_MEM_QUERY_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSMemQuery() 的代码生成。

## 17.04 互斥信号量

### OS_MUTEX_EN

OS_MUTEX_EN 启用（设置为 1 时）或禁用（设置为 0 时）所有互斥信号量服务和数据结构的代码生成，当您的应用程序不需要使用互斥量时，这可减少所需的代码和数据空间。当 OS_MUTEX_EN 设置为 0 时，您无需启用或禁用本节中的任何其他 #define 常量。

### OS_MUTEX_ACCEPT_EN

OS_MUTEX_ACCEPT_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSMutexAccept() 的代码生成。

### OS_MUTEX_DEL_EN

OS_MUTEX_DEL_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSMutexDel() 的代码生成。

### OS_MUTEX_QUERY_EN

OS_MUTEX_QUERY_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSMutexQuery() 的代码生成。

## 17.05 消息队列

### OS_Q_EN

OS_Q_EN 启用（设置为 1 时）或禁用（设置为 0 时）所有消息队列服务和数据结构的代码生成，当您的应用程序不需要使用消息队列时，这可减少所需的代码空间。当 OS_Q_EN 设置为 0 时，您无需启用或禁用本节中的任何其他 #define 常量。请注意，如果 OS_Q_EN 设置为 0，则 #define 常量 OS_MAX_QS 无关紧要。

### OS_Q_ACCEPT_EN

OS_Q_ACCEPT_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSQAccept() 的代码生成。

### OS_Q_DEL_EN

OS_Q_DEL_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSQDel() 的代码生成。

### OS_Q_FLUSH_EN

OS_Q_FLUSH_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSQFlush() 的代码生成。

### OS_Q_POST_EN

OS_Q_POST_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSQPost() 的代码生成。如果您决定改用功能更强大的函数 OSQPostOpt()，可以禁用此函数的代码生成。

### OS_Q_POST_FRONT_EN

OS_Q_POST_FRONT_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSQPostFront() 的代码生成。如果您决定改用功能更强大的函数 OSQPostOpt()，可以禁用此函数的代码生成。

### OS_Q_POST_OPT_EN

OS_Q_POST_OPT_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSQPostOpt() 的代码生成。如果您不需要 OSQPostOpt() 提供的附加功能，可以禁用此函数的代码生成。OSQPost() 生成的代码更少。

### OS_Q_QUERY_EN

OS_Q_QUERY_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSQQuery() 的代码生成。

## 17.06 信号量

### OS_SEM_EN

OS_SEM_EN 启用（设置为 1 时）或禁用（设置为 0 时）µC/OS-II 信号量管理器及其关联数据结构的所有代码生成，当您的应用程序不需要使用信号量时，这可减少所需的代码和数据空间。当 OS_SEM_EN 设置为 0 时，您无需启用或禁用本节中的任何其他 #define 常量。

### OS_SEM_ACCEPT_EN

OS_SEM_ACCEPT_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSSemAccept() 的代码生成。

### OS_SEM_DEL_EN

OS_SEM_DEL_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSSemDel() 的代码生成。

### OS_SEM_QUERY_EN

OS_SEM_QUERY_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSSemQuery() 的代码生成。

## 17.07 任务管理

### OS_TASK_CHANGE_PRIO_EN

OS_TASK_CHANGE_PRIO_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTaskChangePrio() 的代码生成。如果您的应用程序在任务优先级分配后从不更改它们，可以通过将 OS_TASK_CHANGE_PRIO_EN 设置为 0 来减少 µC/OS-II 使用的代码空间。

### OS_TASK_CREATE_EN

OS_TASK_CREATE_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTaskCreate() 的代码生成。启用此函数可使 µC/OS-II 与 µC/OS 任务创建函数向后兼容。如果您的应用程序始终使用 OSTaskCreateExt()（推荐），可以通过将 OS_TASK_CREATE_EN 设置为 0 来减少 µC/OS-II 使用的代码空间。请注意，必须将 OS_TASK_CREATE_EN 或 OS_TASK_CREATE_EXT_EN 至少设置为 1。如果需要，可以同时使用两者。

### OS_TASK_CREATE_EXT_EN

OS_TASK_CREATE_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTaskCreateExt() 的代码生成，这是两个任务创建函数的扩展、功能更强大的版本。如果您的应用程序从不使用 OSTaskCreateExt()，可以通过将 OS_TASK_CREATE_EXT_EN 设置为 0 来减少 µC/OS-II 使用的代码空间。请注意，使用堆栈检查函数 OSTaskStkChk() 需要扩展任务创建函数。

### OS_TASK_DEL_EN

OS_TASK_DEL_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTaskDel() 的代码生成，该函数用于删除任务。如果您的应用程序从不使用此函数，可以通过将 OS_TASK_DEL_EN 设置为 0 来减少 µC/OS-II 使用的代码空间。

### OS_TASK_SUSPEND_EN

OS_TASK_SUSPEND_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTaskSuspend() 和 OSTaskResume() 的代码生成，分别允许您显式挂起和恢复任务。如果您的应用程序从不使用这些函数，可以通过将 OS_TASK_SUSPEND_EN 设置为 0 来减少 µC/OS-II 使用的代码空间。

### OS_TASK_QUERY_EN

OS_TASK_QUERY_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTaskQuery() 的代码生成。如果您的应用程序从不使用此函数，可以通过将 OS_TASK_QUERY_EN 设置为 0 来减少 µC/OS-II 使用的代码空间。

## 17.08 时间管理

### OS_TIME_DLY_HMSM_EN

OS_TIME_DLY_HMSM_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTimeDlyHMSM() 的代码生成，该函数用于将任务延迟指定的小时数、分钟数、秒数和毫秒数。

### OS_TIME_DLY_RESUME_EN

OS_TIME_DLY_RESUME_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTimeDlyResume() 的代码生成。

### OS_TIME_GET_SET_EN

OS_TIME_GET_SET_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTimeGet() 和 OSTimeSet() 的代码和数据生成。如果您不需要使用 32 位滴答计数器 OSTime，则可以通过不让编译器生成这些函数的代码来节省 4 字节的数据空间和代码空间。

## 17.09 函数摘要

表 17.1 按类型（服务）列出了每个 µC/OS-II 函数，指示哪些变量启用代码（设置为 1），并列出影响该函数的其他配置常量（其他常量）。

当然，在构建 µC/OS-II 时必须包含 OS_CFG.H，以便所需的配置生效。





# 表 17.1 µC/OS-II 函数和 #define 配置常量

| 服务 | 设置为 1 | 其他常量 |
|---|---|---|
| **杂项** | | |
| OSInit() | N/A | OS_MAX_EVENTS<br>OS_Q_EN 和 OS_MAX_QS<br>OS_MEM_EN<br>OS_TASK_IDLE_STK_SIZE<br>OS_TASK_STAT_EN<br>OS_TASK_STAT_STK_SIZE |
| OSSchedLock() | OS_SCHED_LOCK_EN | N/A |
| OSSchedUnlock() | OS_SCHED_LOCK_EN | N/A |
| OSStart() | N/A | N/A |
| OSStatInit() | OS_TASK_STAT_EN 且<br>OS_TASK_CREATE_EXT_EN | OS_TICKS_PER_SEC |
| OSVersion() | N/A | N/A |
| **中断管理** | | |
| OSIntEnter() | N/A | N/A |
| OSIntExit() | N/A | N/A |
| **事件标志** | | |
| OSFlagAccept() | OS_FLAG_EN | OS_FLAG_ACCEPT_EN |
| OSFlagCreate() | OS_FLAG_EN | OS_MAX_FLAGS |
| OSFlagDel() | OS_FLAG_EN | OS_FLAG_DEL_EN |
| OSFlagPend() | OS_FLAG_EN | OS_FLAG_WAIT_CLR_EN |
| OSFlagPost() | OS_FLAG_EN | N/A |
| OSFlagQuery() | OS_FLAG_EN | OS_FLAG_QUERY_EN |
| **消息邮箱** | | |
| OSMboxAccept() | OS_MBOX_EN | OS_MBOX_ACCEPT_EN |
| OSMboxCreate() | OS_MBOX_EN | OS_MAX_EVENTS |
| OSMboxDel() | OS_MBOX_EN | OS_MBOX_DEL_EN |
| OSMboxPend() | OS_MBOX_EN | N/A |
| OSMboxPost() | OS_MBOX_EN | OS_MBOX_POST_EN |
| OSMboxPostOpt() | OS_MBOX_EN | OS_MBOX_POST_OPT_EN |
| OSMboxQuery() | OS_MBOX_EN | OS_MBOX_QUERY_EN |
| **内存分区管理** | | |
| OSMemCreate() | OS_MEM_EN | OS_MAX_MEM_PART |
| OSMemGet() | OS_MEM_EN | N/A |
| OSMemPut() | OS_MEM_EN | N/A |
| OSMemQuery() | OS_MEM_EN | OS_MEM_QUERY_EN |
| **互斥量管理** | | |
| OSMutexAccept() | OS_MUTEX_EN | OS_MUTEX_ACCEPT_EN |
| OSMutexCreate() | OS_MUTEX_EN | OS_MAX_EVENTS |
| OSMutexDel() | OS_MUTEX_EN | OS_MUTEX_DEL_EN |
| OSMutexPend() | OS_MUTEX_EN | N/A |
| OSMutexPost() | OS_MUTEX_EN | N/A |
| OSMutexQuery() | OS_MUTEX_EN | OS_MUTEX_QUERY_EN |
| **消息队列** | | |
| OSQAccept() | OS_Q_EN | OS_Q_ACCEPT_EN |
| OSQCreate() | OS_Q_EN | OS_MAX_EVENTS<br>OS_MAX_QS |
| OSQDel() | OS_Q_EN | OS_Q_DEL_EN |
| OSQFlush() | OS_Q_EN | OS_Q_FLUSH_EN |
| OSQPend() | OS_Q_EN | N/A |
| OSQPost() | OS_Q_EN | OS_Q_POST_EN |
| OSQPostFront() | OS_Q_EN | OS_Q_POST_FRONT_EN |
| OSQPostOpt() | OS_Q_EN | OS_Q_POST_OPT_EN |
| OSQQuery() | OS_Q_EN | OS_Q_QUERY_EN |
| **信号量管理** | | |
| OSSemAccept() | OS_SEM_EN | OS_SEM_ACCEPT_EN |
| OSSemCreate() | OS_SEM_EN | OS_MAX_EVENTS |
| OSSemDel() | OS_SEM_EN | OS_SEM_DEL_EN |
| OSSemPend() | OS_SEM_EN | N/A |
| OSSemPost() | OS_SEM_EN | N/A |
| OSSemQuery() | OS_SEM_EN | OS_SEM_QUERY_EN |
| **任务管理** | | |
| OSTaskChangePrio() | OS_TASK_CHANGE_PRIO_EN | OS_LOWEST_PRIO |
| OSTaskCreate() | OS_TASK_CREATE_EN | OS_MAX_TASKS |
| OSTaskCreateExt() | OS_TASK_CREATE_EXT_EN | OS_MAX_TASKS<br>OS_TASK_STK_CLR |
| OSTaskDel() | OS_TASK_DEL_EN | OS_MAX_TASKS |
| OSTaskDelReq() | OS_TASK_DEL_EN | OS_MAX_TASKS |
| OSTaskResume() | OS_TASK_SUSPEND_EN | OS_MAX_TASKS |
| OSTaskStatChk() | OS_TASK_CREATE_EXT_EN | OS_MAX_TASKS |
| OSTaskSuspend() | OS_TASK_SUSPEND_EN | OS_MAX_TASKS |
| OSTaskQuery() | OS_TASK_QUERY_EN | OS_MAX_TASKS |
| **时间管理** | | |
| OSTimeDly() | N/A | N/A |
| OSTimeDlyHMSM() | OS_TIME_DLY_HMSM_EN | OS_TICKS_PER_SEC |
| OSTimeDlyResume() | OS_TIME_DLY_RESUME_EN | OS_MAX_TASKS |
| OSTimeGet() | OS_TIME_GET_SET_EN | N/A |
| OSTimeSet() | OS_TIME_GET_SET_EN | N/A |
| OSTimeTick() | N/A | N/A |
| **用户定义函数** | | |
| OSTaskCreateHook() | OS_CPU_HOOKS_EN | N/A |
| OSTaskDelHook() | OS_CPU_HOOKS_EN | N/A |
| OSTaskStatHook() | OS_CPU_HOOKS_EN | N/A |
| OSTaskSwHook() | OS_CPU_HOOKS_EN | N/A |
| OSTimeTickHook() | OS_CPU_HOOKS_EN | N/A |

# PC 服务

本书中的代码在 PC 上进行了测试。为方便访问 PC 的某些功能，创建了一系列服务（即函数）。这些服务从测试代码中调用，并封装在名为 `PC.C` 的文件中。本章提供的函数对您可能有些用处，因为工业 PC 作为嵌入式系统平台非常流行。这些服务假设您在 DOS 或 Microsoft Windows 95、98、NT 或 2000 下的 DOS 窗口中运行。您应注意，在这些环境下，您拥有一个模拟的 DOS（即虚拟 x86 会话），而非实际的 DOS。由于此原因，某些函数的行为可能会发生变化。

文件 `PC.C` 和 `PC.H` 位于 `\SOFTWARE\BLOCKS\PC\BC45` 目录中。这些函数封装了 PC 上可用的服务。封装使您可以轻松将代码适应不同的编译器。`PC.C` 基本包含三类服务：基于字符的显示、经过时间测量和杂项。所有函数均以前缀 `PC_` 开头。

### 18.00 基于字符的显示

`PC.C` 提供在 PC 的 VGA 显示器上显示 ASCII（及特殊）字符的服务。在普通模式（即字符模式）下，PC 的显示器最多可容纳 2,000 个字符，组织为 25 行（即 Y）乘 80 列（即 X），如图 18.1 所示。请忽略图形的长宽比。显示器的实际长宽比通常为 4 x 3。PC 上的视频内存是 *内存映射* 的，在 VGA 显示器上，视频内存从绝对内存位置 0x000B8000 开始（或使用段:偏移表示法，B800:0000）。

### 图 18.1 VGA 显示器上的 80 x 25 字符。

![](img/48effe1f78ef38c2e815fdb3029fd137_555_0.png)

每个可显示的 *字符* 需要两个字节来显示。第一个字节（最低内存位置）是您要显示的字符，而第二个字节（下一个内存位置）是一个属性，用于确定字符的前景/背景颜色组合。前景颜色在属性的低四位中指定，而背景颜色出现在第 4 到第 6 位。最后，最高位确定字符是否闪烁（当为 1 时）或不闪烁（当为 0 时）。字符和属性字节如图 18.2 所示。

### 图 18.2 VGA 显示器上的字符和属性字节。

![](img/48effe1f78ef38c2e815fdb3029fd137_556_0.png)

表 18.1 显示了可从 PC 的 VGA 字符模式获得的可能颜色。

### 表 18.1 属性字节值。

### 闪烁 (B7)

| 闪烁？ | #define | 十六进制 |
|---|---|---|
| 否 | | 0x00 |
| 是 | DISP_BLINK | 0x80 |

### 背景颜色 (B6 B5 B4)

| 颜色 | #define | 十六进制 |
|---|---|---|
| 黑色 | DISP_BGND_BLACK | 0x00 |
| 蓝色 | DISP_BGND_BLUE | 0x10 |
| 绿色 | DISP_BGND_GREEN | 0x20 |
| 青色 | DISP_BGND_CYAN | 0x30 |
| 红色 | DISP_BGND_RED | 0x40 |
| 紫色 | DISP_BGND_PURPLE | 0x50 |
| 棕色 | DISP_BGND_BROWN | 0x60 |
| 浅灰色 | DISP_BGND_LIGHT_GRAY | 0x70 |

### 表 18.1 属性字节值。（续）

### 闪烁 (B7)

### 前景颜色 (B3 B2 B1 B0)

| 颜色 | #define | 十六进制 |
|---|---|---|
| 黑色 | DISP_FGND_BLACK | 0x00 |
| 蓝色 | DISP_FGND_BLUE | 0x01 |
| 绿色 | DISP_FGND_GREEN | 0x02 |
| 青色 | DISP_FGND_CYAN | 0x03 |
| 红色 | DISP_FGND_RED | 0x04 |
| 紫色 | DISP_FGND_PURPLE | 0x05 |
| 棕色 | DISP_FGND_BROWN | 0x06 |
| 浅灰色 | DISP_FGND_LIGHT_GRAY | 0x07 |
| 深灰色 | DISP_FGND_DARK_GRAY | 0x08 |
| 浅蓝色 | DISP_FGND_LIGHT_BLUE | 0x09 |
| 浅绿色 | DISP_FGND_LIGHT_GREEN | 0x0A |
| 浅青色 | DISP_FGND_LIGHT_CYAN | 0x0B |
| 浅红色 | DISP_FGND_LIGHT_RED | 0x0C |
| 浅紫色 | DISP_FGND_LIGHT_PURPLE | 0x0D |
| 黄色 | DISP_FGND_YELLOW | 0x0E |
| 白色 | DISP_FGND_WHITE | 0x0F |

您应注意，只能有八种可能的背景颜色，但有 16 种前景颜色可供选择。`PC.H` 包含允许您选择正确的前景和背景颜色组合的 `#define`。这些 `#define` 在表 18.1 中显示。例如，要在黑色背景上获得不闪烁的白色字符，您只需将 `DISP_FGND_WHITE` 和 `DISP_BGND_BLACK` 相加（FGND 表示前景，BGND 表示背景）。该值对应十六进制值 0x07，这恰好是 PC 上可显示字符的默认视频属性。您应注意，由于 `DISP_BGND_BLACK` 的值为 0x00，您实际上不需要指定它，因此同一白色字符的属性同样可以指定为 `DISP_FGND_WHITE`。您应使用 `#define` 常量而非十六进制值，以使代码更具可读性。

`PC.C` 中的显示函数用于使用 X 和 Y 坐标在屏幕上的任何位置写入 ASCII（及特殊）字符。显示器的坐标系如图 18.1 所示。您应注意，位置 0,0 位于左上角——与您可能预期的左下角相反，这使得确定每个要显示字符的位置的计算更加容易。屏幕上任何字符在视频内存中的地址由以下公式给出：

```
Address of Character = 0x000B8000 + Y * 160 + X * 2
```

属性字节的地址位于下一个内存位置，即

```
Address of Attribute = 0x000B8000 + Y * 160 + X * 2 + 1
```





PC.C 中提供的显示函数会直接向视频 RAM 写入，尽管大多数 PC 的 BIOS 服务也能做到同样的事情，但方式是可移植的。我选择直接写入视频内存是出于性能考虑。

PC.C 包含以下五个函数，本章接口部分将对其作进一步说明。

| Function | Description |
| :--- | :--- |
| PC_DispChar() | 在屏幕上任意位置显示单个 ASCII 字符 |
| PC_DispClrCol() | 清除单个列 |
| PC_DispClrRow() | 清除单个行（或线） |
| PC_DispClrScr() | 清除屏幕 |
| PC_DispStr() | 在屏幕上任意位置显示 ASCII 字符串 |

## 18.01 保存和恢复 DOS 的上下文

通过调用 PC_DOSSaveReturn()（参见清单 18.1）保存当前 DOS 环境，main() 调用它是为了：

- 1. 设置 µC/OS-II 的上下文切换向量，
- 2. 设置时钟 ISR 向量，
- 3. 保存 DOS 的上下文，以便在需要终止基于 µC/OS-II 的应用程序执行时可以返回 DOS。

PC_DOSSaveReturn() 中发生了很多事情，因此您可能需要查看清单 18.1 中的代码才能跟进。

### 清单 18.1 保存 DOS 环境。

```
void PC_DOSSaveReturn (void)
{
    PC_ExitFlag = FALSE;       (1)
    OSTickDOSCtr = 1;          (2)
    PC_TickISR = PC_VectGet(VECT_TICK); (3)

    OS_ENTER_CRITICAL();
    PC_VectSet(VECT_DOS_CHAIN, PC_TickISR); (4)
    OS_EXIT_CRITICAL();

    setjmp(PC_JumpBuf);        (5)
}
```

### 清单 18.1 保存 DOS 环境。（续）

```
if (PC_ExitFlag == TRUE) {
    OS_ENTER_CRITICAL();
    PC_SetTickRate(18);                          (6)
    PC_VectSet(VECT_TICK, PC_TickISR);           (7)
    OS_EXIT_CRITICAL();
    PC_DispClrScr(DISP_FGND_WHITE + DISP_BGND_BLACK); (8)
    exit(0);                                     (9)
}
}
```

L18.1(1) PC_DOSSaveReturn() 首先将标志 PC_ExitFlag 设置为 FALSE，表示我们不返回 DOS。

L18.1(2) 然后，PC_DOSSaveReturn() 将 OSTickDOSCtr 初始化为 1，因为该变量在 OSTickISR() 中被递减。值为 0 会导致该值在被 OSTickISR() 递减时回绕到 255。

L18.1(3)

L18.1(4) PC_DOSSaveReturn() 随后将 DOS 的时钟处理程序保存在空闲的中断向量表项中，以便可以由 µC/OS-II 的时钟处理程序调用（这称为链接向量）。

L18.1(5) 接下来，PC_DOSSaveReturn() 调用 setjmp()，它将处理器的状态（即所有重要寄存器的内容）捕获到名为 PC_JumpBuf 的结构中。捕获处理器上下文允许我们从任何地方返回到 PC_DOSSaveReturn() 并执行 setjmp() 调用后紧随其后的代码。因为 PC_ExitFlag 已初始化为 FALSE [参见 L18.1(1)]，PC_DOSSaveReturn() 跳过 if 语句中的代码并返回给调用者 [即 main()]。

L18.2(1)

L18.2(2) 当您想要返回 DOS 时，只需调用 PC_DOSReturn()（参见清单 18.2），它将 PC_ExitFlag 设置为 TRUE 并执行 longjmp()。

L18.1(5) 此操作将处理器带回 PC_DOSSaveReturn() 中 [紧随 setjmp() 调用之后]。

L18.1(6) 不过，这一次 PC_ExitFlag 为 TRUE，if 语句后的代码将被执行。

L18.1(7)

L18.1(8)

L18.1(9) PC_DOSSaveReturn() 将时钟速率改回 18.2Hz，恢复 PC 的时钟 ISR 处理程序，清除屏幕，并通过 exit(0) 函数返回到 DOS 提示符。

### 清单 18.2 设置返回 DOS。

```
void PC_DOSReturn (void)
{
    PC_ExitFlag = TRUE;       (1)
    longjmp(PC_JumpBuf, 1);   (2)
}
```

## 18.02 已用时间测量

已用时间测量函数用于确定一个函数执行需要多少时间。时间测量是通过使用 PC 的 82C54 定时器 #2 来执行的。您可以通过用 PC_ElapsedStart() 和 PC_ElapsedStop() 两个函数包装要测量的代码来进行时间测量。但是，在使用这两个函数之前，您需要调用 PC_ElapsedInit() 函数。PC_ElapsedInit() 基本上计算与其他两个函数相关的开销。这样，PC_ElapsedStop() 返回的执行时间（以微秒为单位）将完全由您要测量的代码组成。请注意，这些函数都不是可重入的，因此您必须小心不要同时从多个任务中调用它们。

## 18.03 杂项

PC_GetDateTime() 是一个获取 PC 当前日期和时间，并将此信息格式化为 ASCII 字符串的函数。格式为

> "YYYY-MM-DD HH:MM:SS"

您至少需要 21 个字符（包括 NULL 字符）来存储此字符串。您应该注意，日期和时间之间有两个空格，这解释了为什么需要 21 个字符而不是 20 个。PC_GetDateTime() 使用 Borland C/C++ 库函数 gettime() 和 getdate()，其他 DOS 编译器中也应该有它们的等效函数。

PC_GetKey() 是一个检查是否有按键按下的函数，如果有，则获取该按键并将其返回给调用者。PC_GetKey() 使用 Borland C/C++ 库函数 kbhit() 和 getch()，同样，其他 DOS 编译器中也有它们的等效函数。

PC_SetTickRate() 允许您通过指定所需频率来更改 µC/OS-II 的时钟速率。在 DOS 下，每秒发生 18.20648 次时钟中断，即每 54.925 ms 一次。这是因为所使用的 82C54 芯片未对其计数器进行初始化，默认值 65,535 生效。如果该芯片初始化为除以 59,659，时钟速率将是非常理想的 20.000Hz！我决定将时钟速率更改为更令人兴奋的值，因此决定使用约 200Hz（实际上是 199.9966）。OS_CPU_A.ASM 中的代码每 11 次调用一次 DOS 时钟处理程序。此操作是为了确保维护 DOS 所需的一些内务工作。如果您将时钟速率设置为 20Hz，则不需要执行此操作。在返回 DOS 之前，PC_SetTickRate() 通过指定 18 作为所需频率来调用。PC_SetTickRate() 知道您实际指的是 18.2Hz，并正确设置 82C54。

PC.C 中的最后两个函数用于获取和设置中断向量。只要编译器支持宏 MK_FP()（创建远指针）、FP_OFF()（获取远指针的偏移部分）和 FP_SEG()（获取远指针的段部分），PC_VectGet() 和 PC_VectSet() 就应该与编译器无关。

## 18.04 接口函数

以下部分提供了 PC 服务的参考部分。

### PC_DispChar()

void PC_DispChar(INT8U x, INT8U y, INT8U c, INT8U color)

PC_DispChar() 允许您在显示器上的任意位置显示单个 ASCII（或特殊）字符。

### 参数

- **x 和 y**: 指定字符将出现的坐标（列，行）。行（即线）从 0 编号到 DISP_MAX_Y - 1，列从 0 编号到 DISP_MAX_X - 1（参见 PC.C）。
- **c**: 要显示的字符。如果 c 的值高于 128，您可以指定任何 ASCII 或特殊字符。
- **color**: 指定属性字节的内容，从而指定要显示的字符的颜色组合。您可以添加一个 DISP_FGND_???（参见 PC.H）和一个 DISP_BGND_???（参见 PC.H）以获得所需的颜色组合。

### 返回值

无

### 注意/警告

无

### 示例

```
void Task (void *pdata)
{
    .
    .
    .
    for (;;) {
        .
        PC_DispChar(0, 0, '$', DISP_FGND_WHITE);
        .
        .
    }
}
```

### PC_DispClrCol()

void PC_DispClrCol(INT8U x, INT8U color)

PC_DispClrCol() 允许您清除列的内容（所有 25 个字符）。

### 参数

- x 指定要清除的列。列从 0 编号到 DISP_MAX_X - 1（参见 PC.C）。
- color 指定属性字节的内容。因为用于清除列的字符是空格字符（即 '.'），所以只显示背景颜色。因此您可以指定任何 DISP_BGND_??? 颜色。

### 返回值

无

### 注意/警告

无

### 示例

```
void Task (void *pdata)
{
    .
    .
    .
    for (;;) {
        .
        PC_DispClrCol(0, DISP_BGND_BLACK);
        .
        .
    }
}
```





## PC_DispClrRow()

```c
void PC_DispClrRow(INT8U y, INT8U color)
```

PC_DispClrRow() 允许您清除一行的内容（共 80 个字符）。

### 参数

- **y** 指定要清除的行（即行号）。行号从 0 到 `DISP_MAX_Y - 1`（参见 `PC.C`）。
- **color** 指定属性字节的内容。由于用于清除一行的字符是空格字符（即 `' '`），因此只显示背景色。因此，您可以指定任何 `DISP_BGND_???` 颜色。

### 返回值

无

### 注意/警告

无

### 示例

```c
void Task (void *pdata)
{
  .
  .
  .
  for (;;) {
    .
    .
    PC_DispClrRow(10, DISP_BGND_BLACK);
    .
    .
  }
}
```

## PC_DispClrScr()

```c
void PC_DispClrScr(INT8U color)
```

PC_DispClrScr() 允许您清除整个显示屏。

### 参数

- color 指定属性字节的内容。由于用于清除屏幕的字符是空格字符（即 `' '`），因此只显示背景色。因此，您可以指定任何 `DISP_BGND_???` 颜色。

### 返回值

无

### 注意/警告

- 1. 应使用 DISP_FGND_WHITE 而非 DISP_BGND_BLACK，因为您不希望属性字段出现黑底黑字。

### 示例

```c
void Task (void *pdata)
{
    .
    .
    .
    PC_DispClrScr(DISP_FGND_WHITE);
    for (;;) {
        .
        .
        .
        .
    }
}
```

## PC_DispStr()

```c
void PC_DispStr(INT8U x, INT8U y, INT8U *s, INT8U color)
```

PC_DispStr() 允许您显示 ASCII 字符串。事实上，您可以显示包含任意 255 个字符的数组，只要该数组本身以 NULL 结尾。

### 参数

- x 和 y 指定第一个字符出现的坐标（列，行）。行（即行号）从 0 到 DISP_MAX_Y - 1，列从 0 到 DISP_MAX_X - 1（参见 PC.C）。
- s 是指向要显示的字符数组的指针。数组 **必须** 以 NULL 结尾。请注意，您可以显示 0x01 到 0xFF 之间的任何字符。
- color 指定属性字节的内容，从而决定要显示的字符的颜色组合。您可以添加一个 DISP_FGND_???（参见 PC.H）和一个 DISP_BGND_???（参见 PC.H）以获得所需的颜色组合。

### 返回值

无

### 注意/警告

- 1. 字符串或数组中的所有字符都使用相同的颜色属性显示。

### 示例 #1

下面的代码显示名为 Temperature 的全局变量的当前值。使用的颜色取决于温度是低于 100（白色）、低于 200（黄色）还是超过 200（红色背景上的闪烁白色）。

```c
FP32 Temperature;

void Task (void *pdata)
{
    char s[20];

    .
    .
    .

    PC_DispStr(0, 0, "Temperature:", DISP_FGND_YELLOW + DISP_BGND_BLUE);
    for (;;) {
        sprintf(s, "%6.1f", Temperature);
        if (Temperature < 100.0) {
            color = DISP_FGND_WHITE;
        } else if (Temperature < 200.0) {
            color = DISP_FGND_YELLOW;
        } else {
            color = DISP_FGND_WHITE + DISP_BGND_RED + DISP_BLINK;
        }
        PC_DispStr(13, 0, s, color);
        .
        .
    }
}
```

### 示例 #2

下面的代码在屏幕中央显示一个宽 10 个字符、高 7 个字符的正方形框。

```c
INT8U Box[7][11] = {
	{0xDA, 0xC4, 0xC4, 0xC4, 0xC4, 0xC4, 0xC4, 0xBF, 0x00},
	{0xB3, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0xB3, 0x00},
	{0xB3, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0xB3, 0x00},
	{0xB3, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0xB3, 0x00},
	{0xB3, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0xB3, 0x00},
	{0xB3, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0x20, 0xB3, 0x00},
	{0xC0, 0xC4, 0xC4, 0xC4, 0xC4, 0xC4, 0xC4, 0xC4, 0xC4, 0xD9, 0x00}
};

void Task (void *pdata)
{
	INT8U i;

	.
	.
	for (i = 0; i < 7; i++) {
		PC_DispStr(35, i + 9, Box[i], DISP_FGND_WHITE);
	}
	for (;;) {
		.
		.
	}
}
```

## PC_DOSReturn()

```c
void PC_DOSReturn(void)
```

PC_DOSReturn() 允许您的应用程序返回 DOS。假设您之前已调用 PC_DOSSaveReturn() 以保存处理器的重要寄存器，从而能够正确返回 DOS。有关如何使用此函数的说明，请参见第 1 章。

### 参数

无

### 返回值

无

### 注意/警告

- 1. 在调用 PC_DOSReturn() 之前，必须先调用 PC_DOSSaveReturn()。

### 示例

```c
void Task (void *pdata)
{
    INT16U key;
    .
    .
    for (;;) {
        .
        .
        if (PC_GetKey(&key) == TRUE) {
            if (key == 0x1B) {
                PC_DOSReturn();        /* Return to DOS */
            }
        }
        .
        .
    }
}
```

## PC_DOSSaveReturn()

```c
void PC_DOSSaveReturn(void)
```

PC_DOSSaveReturn() 允许您的应用程序保存处理器的重要寄存器，以便在实际开始使用 µC/OS-II 进行多任务处理之前能够正确返回 DOS。您通常从 main() 调用此函数，如示例代码所示。

### 参数

无

### 返回值

无

### 注意/警告

- 1. 在设置 µC/OS-II 的上下文切换向量之前，必须调用此函数，如示例所示。

### 示例

```c
void main (void)
{
    OSInit();                 /* Initialize uC/OS-II */
    .
    PC_DOSSaveReturn();       /* Save DOS's environment */
    .
    PC_VectSet(uCOS, OSCtxSw); /* uC/OS-II's context switch vector */
    OSTaskCreate(...);
    .
    .
    OSStart();                /* Start multitasking */
}
```

## PC_ElapsedInit()

```c
void PC_ElapsedInit(void)
```

PC_ElapsedInit() 用于计算 PC_ElapsedStart() 和 PC_ElapsedStop() 调用相关的开销。这样，PC_ElapsedStop() 即可返回您要测量的代码的执行时间（以微秒为单位）。

### 参数

无

### 返回值

无

### 注意/警告

- 1. 在调用 PC_ElapsedStart() 或 PC_ElapsedStop() 之前，必须先调用此函数。

### 示例

```c
void main (void)
{
   OSInit();      /* Initialize uC/OS-II */
   .
   .
   PC_ElapsedInit();   /* Compute overhead of elapse meas. */
   .
   .
   OSStart();      /* Start multitasking */
}
```

## PC_ElapsedStart()

```c
void PC_ElapsedStart(void)
```

PC_ElapsedStart() 与 PC_ElapsedStop() 配合使用，用于测量应用程序代码的执行时间。

### 参数

无

### 返回值

无

### 注意/警告

- 1. 在使用 PC_ElapsedStart() 或 PC_ElapsedStop() 之前，必须先调用 PC_ElapsedInit()。
- 2. 此函数不可重入，如果没有适当的保护机制（例如信号量、锁定调度器等），则不能由多个任务调用。
- 3. 您的代码执行时间必须小于 54.93ms，以便计时测量函数能够正常工作。

### 示例

```c
void main (void)
{
       OSInit();                   /* Initialize uC/OS-II */
       .
       .
       PC_ElapsedStart();          /* Compute overhead of elapse meas. */
       .
       .
       OSStart();                  /* Start multitasking */
}
```

### 示例

```c
void Task (void *pdata)
{
    INT16U time_us;
    .
    .
    .
    for (;;) {
    .
    .
    .
    PC_ElapsedStart();
    /* Code you want to measure the execution time */
    time_us = PC_ElapsedStop();
    .
    .
    .
    }
}
```

## PC_ElapsedStop()

```c
INT16U PC_ElapsedStop(void)
```

PC_ElapsedStop() 与 PC_ElapsedStart() 配合使用，用于测量应用程序代码的执行时间。

### 参数

无

### 返回值

介于 PC_ElapsedStart() 和 PC_ElapsedStop() 之间的代码执行时间将以微秒为单位返回。

### 注意/警告

- 1. 在使用 PC_ElapsedStart() 或 PC_ElapsedStop() 之前，必须先调用 PC_ElapsedInit()。
- 2. 此函数不可重入，如果没有适当的保护机制（例如信号量、锁定调度器等），则不能由多个任务调用。
- 3. 您的代码执行时间必须小于 54.93ms，以便计时测量函数能够正常工作。

### 示例

请参见 PC_ElapsedStart()，第 542 页。





## PC_GetDateTime()

```
void PC_GetDateTime(char *s)
```

PC_GetDateTime() 用于从 PC 的实时时钟芯片获取当前日期和时间，并将此信息以可容纳至少 21 个字符的 ASCII 字符串形式返回。

### Arguments

s 是存放 ASCII 字符串的存储区域的指针。ASCII 字符串的格式为 "YYYY-MM-DD HH:MM:SS"，需要 21 字节的存储空间（请注意，日期和时间之间有两个空格）。

### Returned Values

无

### Notes/Warnings

无

### Example

```
/* void Task (void *pdata)
{
   char s[80];
   .
   .
   for (;;) {
   .
   .
   PC_GetDateTime(&s[0]);
   PC_DispStr(0, 24, s, DISP_FGND_WHITE);
   .
   .
   }
}
```

## PC_GetKey()

```
BOOLEAN PC_GetKey(INT16S *key)
```

PC_GetKey() 用于检查 PC 键盘上是否有按键按下，如果有，则获取按键的值。您通常会不时调用此函数（即轮询键盘）以查看是否有按键按下。请注意，PC 实际上是通过 ISR 获取按键并缓冲按键。PC 最多可缓冲 10 个按键。

### Arguments

key 是存储按键值的位置的指针。如果没有按键按下，该值包含 0x0000。

### Returned Values

如果有按键按下，则返回 TRUE，否则返回 FALSE。

### Notes/Warnings

无

### Example

```
void Task (void *pdata)
{
    INT16S  key;
    BOOLEAN avail;

    .
    .
    .
    for (;;) {
        .
        .
        .
        avail = PC_GetKey(&key);
        if (avail == TRUE) {
            /* Process key pressed */
        }
        .
        .
    }
}
```

## PC_SetTickRate()

```
void PC_SetTickRate(INT16U freq)
```

PC_SetTickRate() 用于将 PC 的时钟频率从标准的 18.20648Hz 更改为更快的频率。200Hz 的时钟频率是 18.20648Hz 的倍数（倍数为 11）。

### Arguments

- freq 是所需的时钟频率。

### Returned Values

无

### Notes/Warnings

- 1. 只能将时钟频率设置为高于 18.20648Hz。
- 2. 频率越高，对 CPU 造成的开销越大。

### Example

```
void Task (void *pdata)
{
    .
    .
    .
    OS_ENTER_CRITICAL();
    PC_VectSet(0x08, OSTickISR);
    PC_SetTickRate(400);      /* Reprogram PC's tick rate to 400 Hz */
    OS_EXIT_CRITICAL();
    .
    .
    .
    for (;;) {
        .
        .
        .
    }
}
```

## PC_VectGet()

```
void *PC_VectGet(INT8U vect)
```

PC_VectGet() 用于获取由中断向量号指定的中断处理程序的地址。80x86 处理器最多支持 256 个中断/异常处理程序。

### Arguments

vect 是中断向量号，介于 0 到 255 之间的数字。

### Returned Values

指定中断向量号的当前中断/异常处理程序的地址。

### Notes/Warnings

- 1. 向量号 0 对应复位处理程序。
- 2. 假设 80x86 代码使用大模型选项编译，因此返回的所有指针均为远指针。
- 3. 假设 80x86 运行在实模式下。

### Example

```
void Task (void *pdata)
{
    void (*p_tick_isr)(void);

    .
    .
    .

    p_tick_isr = PC_VectGet(0x08);   /* Get tick handler address */

    .
    .
    .

    for (;;) {
        .
        .
    }
}
```

## PC_VectSet()

```
void PC_VectSet(INT8U vect, void (*pisr)(void))
```

PC_VectSet() 用于设置中断向量表位置的内容。80x86 处理器最多支持 256 个中断/异常处理程序。

### Arguments

- vect 是中断向量号，介于 0 到 255 之间的数字。
- pisr 是中断/异常处理程序的地址。

### Returned Values

无

### Notes/Warnings

- 1. 设置中断向量时应小心。某些中断向量由操作系统（DOS 和/或 µC/OS-II）使用。
- 2. 假设 80x86 代码使用大模型选项编译，因此返回的所有指针均为远指针。

### Example

```
void InterruptHandler (void)
{
}

void Task (void *pdata)
{
    .
    .
    PC_VectSet(64, InterruptHandler);
    .
    .
    for (;;) {
        .
        .
    }
}
```

## 18.05 Bibliography

Chappell, Geoff
DOS Internals
Reading, Massachusetts
Addison-Wesley, 1994
ISBN 0-201-60835-9

Tischer, Michael
PC Internals, System Programming 5th Edition
Grand Rapids, Michigan
Abacus, 1995
ISBN 1-55755-282-7

Villani, Pat
FreeDOS Kernel
Lawrence, Kansas
CMP Books, 1996
ISBN 0-87930-436-7

# C Coding Conventions

应在项目早期建立规范。这些规范对于在整个项目中保持一致性是必要的。采用规范可以提高生产率并简化项目维护。

用 C 语言（或任何其他语言）编写程序的方式有很多种。只要你努力实现以下目标，你使用的风格就和其他风格一样好：

- 可移植性
- 一致性
- 整洁性
- 易于维护
- 易于理解
- 简单性

无论您使用哪种风格，我都强调它应该在您的所有项目中始终如一地采用。我还建议在大型项目中由所有团队成员采用单一风格。为此，我建议为您的组织正式制定一份 C 编程风格文档。采用通用的编码风格可以减少代码维护的麻烦和成本。采用通用风格有助于避免代码重写。本节描述了我使用的 C 编程风格。此处介绍的编程风格的主要重点是使源代码易于跟随和维护。

我不喜欢将 C 源代码的宽度限制为 80 个字符。我的限制实际上是使用 8 号定宽字体在 8.5 英寸 x 11 英寸的页面上可以打印多少个字符。使用 8 号字体，每行最多可容纳 132 个字符，并且页面左侧有足够的空间打孔以便插入三孔活页夹。每行允许 132 个字符可以避免将源代码与注释交错。

### A.1 Header

C 源文件的标题如下。您的公司名称和地址可以放在前几行，后面跟着描述文件内容的标题。包含版权声明以警告软件的专有性质。

```
/*
*****************************************************************************************
*
*               Company Name
*               Address
*
*
*   (c) Copyright 20xx, Company Name, City, State
*               All Rights Reserved
*
*
*
*   Filename      :
*   Programmer(s) :
*   Description   :
*****************************************************************************************
*/
/*$PAGE*/
```

先给出文件名，后跟程序员的姓名。创建文件的程序员姓名排在第一位。标题中的最后一项是对文件内容的描述。

如果我的代码无法适应打印页面，我喜欢规定列表中分页的位置。事实上，如果注释块和实际代码都无法适应一页，我喜欢找到一个合理的位置，例如在注释块之后。出于历史原因，我插入特殊注释 /*$PAGE*/，后跟换页符字符（0x0C）。我喜欢使用 /*$PAGE*/，因为它告诉读者分页发生在哪里。

### A.2 Include Files

项目所需的头文件紧随修订历史部分之后。您可以只列出模块所需的头文件，或者像我在名为 INCLUDES.H 的文件中所做的那样，将头文件合并到一个头文件中。我喜欢使用 INCLUDES.H 头文件，因为它可以避免您记住哪个头文件对应哪个源文件，尤其是在添加新模块时。唯一的不便是编译每个文件所需的时间更长。

```
/*
*****************************************************************************************
*                               INCLUDE FILES
*****************************************************************************************
*/
```



#include "INCLUDES.H"

## A.3 命名标识符

符合 ANSI C 标准的 C 编译器（如今大多数 C 编译器都符合）允许标识符名称最多 32 个字符。标识符包括变量、结构体/联合体成员、函数、宏、#defines 等等。可以利用这一 32 字符特性，使用缩写、简称和助记符来构建描述性标识符（参见第 A.4 节，“缩写、简称和助记符”）。标识符名称应反映元素的用途。我在创建标识符时喜欢使用分层方法。例如，函数 OSSemPend() 表示它属于操作系统（OS），是一个信号量（Sem），并且正在执行等待（Pend）信号量的操作。这种方法让我能够将所有与信号量相关的函数归组在一起。你应该注意，µC/OS-II 中的一些函数以 OS_ 而不是 OS 开头。这样做是为了向你展示，OS_ 函数是 µC/OS-II 内部的，尽管它们是全局函数。

变量名应分行声明，而不是组合在同一行上。分行声明可以方便地为每个变量提供描述性注释。

我将文件名用作局部（static）或全局于文件的变量的前缀。此过程能清楚地说明变量是局部使用还是全局使用。例如，名为 KEY.C 的文件的局部和全局变量声明如下

```
static INT16U KeyCharCnt; /* Number of keys pressed */
static char KeyInBuf[100]; /* Storage buffer to hold chars */
char KeyInChar; /* Character typed */
```

大写字符用于分隔标识符中的单词。我更喜欢使用这种技术，而不是使用下划线字符（_），因为下划线不会为名称增加含义，并且也会占用字符空间。

全局变量（外部于文件）可以使用任何名称，只要它们包含大写和小写字符的混合，并以模块/文件名作为前缀（即，所有与键盘相关的全局变量名称都以单词 Key 作为前缀）。

函数的形式参数和函数内的局部变量均使用小写声明。小写使得此类变量明显属于某个函数的局部；全局变量包含大写和小写字符的混合。为了使变量可读，你可以使用下划线字符（_）。

在函数内，某些变量名可以保留以始终具有相同的含义。下面给出了一些示例，但只要保持一致性，也可以使用其他名称。

- i, j, 和 k 用于循环计数器
- p1, p2, ... pn 用于指针
- c, c1, ... cn 用于字符
- s, s1, ... sn 用于字符串
- ix, iy, 和 iz 用于中间整数变量
- fx, fy, 和 fz 用于中间浮点变量

总之，在函数声明中使用
**形式参数**应仅包含小写字符。
**自动变量**名称应仅包含小写字符。
**静态变量**和**函数**应使用文件/模块名（或其一部分）作为前缀，并应使用大写/小写字符。
**外部变量**和**函数**应使用文件/模块名（或其一部分）作为前缀，并应使用大写/小写字符。

## A.4 缩写、简称和助记符

在为变量和函数（标识符）创建名称时，使用缩写（例如，OS、ISR 和 TCB）、简称（例如，buf & doc）和助记符（例如，clr 和 cmp）。使用缩写、简称和助记符可以使标识符具有描述性，同时只需较少字符。不幸的是，如果缩写、简称和助记符未被一致使用，它们可能会增加混淆。为了确保一致性，我选择创建一个在所有项目中使用的缩写、简称和助记符列表。一旦分配，相同的缩写、简称或助记符将贯穿始终。我将此列表称为缩写、简称和助记符词典，µC/OS-II 的列表如表 A.1 所示。当我需要更多缩写、简称或助记符时，我只需将它们添加到列表中。

### 表 A.1 本书中使用的缩写、简称和助记符

| 缩写、简称或助记符 | 含义 |
| :--- | :--- |
| Addr | 地址 |
| Blk | 块 |
| Chk | 检查 |
| Clr | 清除 |
| Cnt | 计数 |
| CPU | 中央处理单元 |
| Ctr | 计数器 |
| Ctx | 上下文 |
| Cur | 当前 |
| Del | 删除 |
| Dly | 延迟 |
| Err | 错误 |
| Ext | 扩展 |
| FP | 浮点 |
| Grp | 组 |
| HMSM | 小时 分钟 秒 毫秒 |
| ID | 标识符 |
| Init | 初始化 |
| Int | 中断 |
| ISR | 中断服务例程 |
| Max | 最大值 |
| Mbox | 邮箱 |
| Mem | 内存 |
| Msg | 消息 |
| N | 数量 |
| Opt | 选项 |
| OS | 操作系统 |
| Ovf | 溢出 |
| Prio | 优先级 |
| Ptr | 指针 |
| Q | 队列 |
| Rdy | 就绪 |
| Req | 请求 |
| Sched | 调度器 |
| Sem | 信号量 |
| Stat | 状态或统计 |
| Stk | 栈 |
| Sw | 开关 |
| Sys | 系统 |
| Tbl | 表 |
| TCB | 任务控制块 |
| TO | 超时 |

可能存在一种情况，即为所有产品使用一个列表并不合理。例如，如果你是一家工程公司，正在为不同客户开发完全不相关的产品的项目，那么为每个项目使用不同的列表更为合适。农业行业的词汇与国防行业的词汇不同。我遵循的规则是，如果所有产品都相似，则它们使用相同的词典。

共同的项目团队词典也能提高团队的生产力。在整个项目中保持一致性非常重要，无论程序员是谁。一旦 buf 被商定表示 buffer，就应由所有项目成员使用，而不是让一些人使用 buffer 而其他人使用 bfr。为了进一步贯彻这一概念，即使你的标识符可以容纳全称，也应始终使用 buf；即使你可以完整拼写单词 buffer，也应坚持使用 buf。

## A.5 注释

当代码和注释交错时，我发现很难在脑海中将代码与注释分开。因此，我从不将代码与注释交错。注释写在实际 C 代码的右侧。当需要大注释时，它们写在函数描述标题中。

注释按以下示例对齐。注释终止符 (*/) 不需要对齐，但为了整洁，我更喜欢这样做。不需要每行一个注释，因为一个注释可以适用于几行。

```
/*
********************************************************************************
*
atoi():
*
* Description : Function to convert string 's' to an integer.
* Arguments : ASCII string to convert to integer.
* (All characters in the string must be decimal digits (0..9))
* Returns : String converted to an 'int'
********************************************************************************
*/
```

int atoi (char *s)
{
    int n;                    /* Partial result of conversion */

    n = 0;                    /* Initialize result */
    while (*s >= '0' && *s <= '9' && *s) {
        n = 10 * n + *s - '0';  /* Convert char to int and add to partial result */
        s++;                    /* Position on next character to convert */
    }
    return (n);               /* Return the result of the converted string */
}

## A.6 #defines

头文件（.H）和 C 源文件（.C）可能需要定义常量和宏。常量和宏始终使用大写字母编写，并使用下划线字符分隔单词。请注意，十六进制数始终使用小写 x 和十六进制 A 到 F 的所有大写字母编写。另外，你还应该注意，常量名称及其值都已对齐。

```
/*
********************************************************************************
*                      CONSTANTS & MACROS                                      *
********************************************************************************
*/

#define KEY_FF      0x0F
#define KEY_CR      0x0D
#define KEY_BUF_FULL() (KeyNRd > 0)
```

## A.7 数据类型

C 允许你使用 typedef 关键字创建新数据类型。我使用大写字母声明所有数据类型，并遵循与常量和宏相同的规则。由于常量、宏和数据类型的使用上下文不同，元素之间不会发生混淆。由于不同微处理器的字长不同，我喜欢声明以下数据类型（假设 Borland C++ v4.51）



```
/*
*********************************************************************************************
*                               DATA TYPES
*********************************************************************************************
*/
typedef   unsigned char   BOOLEAN;      /* Boolean             */
typedef   unsigned char   INT8U;        /* 8 bit unsigned      */
typedef   char            INT8S;        /* 8 bit signed        */
typedef   unsigned int    INT16U;       /* 16 bit unsigned     */
typedef   int             INT16S;       /* 16 bit signed       */
typedef   unsigned long   INT32U;       /* 32 bit unsigned     */
typedef   long            INT32S;       /* 32 bit signed       */
typedef   float           FP;           /* Floating Point      */
/**PAGE**/
```
```

使用这些 #defines，您始终知道每个数据类型的大小。

## A.8 局部变量

某些源模块需要使用局部变量。这些变量仅在源文件（文件作用域）中需要，并且应对其他模块隐藏。在 C 中，通过使用 static 关键字来隐藏这些变量。变量可以按字母顺序或功能顺序列出。

```
```
/*
*********************************************************************************************
*                               LOCAL VARIABLES
*********************************************************************************************
*/
static   char     KeyBuf[100];
static   INT16S   KeyNrd;
/**PAGE**/
```
```

## A.9 函数原型

本节包含文件中声明的函数使用的原型（或调用约定）。函数原型的顺序应与函数在文件中声明的顺序一致。这种顺序使您在打印文件时可以快速定位函数的位置。

```
/*
********************************************************************************
*
FUNCTION PROTOTYPES
********************************************************************************
*/

        void      KeyClrBuf(void);
static BOOLEAN  KeyChkStat(void);
static INT16S   KeyGetCnt(int ch);

/*$PAGE*/
```

还要注意，`static` 关键字、返回的数据类型和函数名都已对齐。

## A.10 函数声明

尽可能在打印机上打印代码清单时，每页只应有一个函数。每个函数前应有一个注释块。所有注释块应如下所示。应给出函数的描述，并包含必要的所有信息。如果注释块和源代码的组合超出了打印页，则应强制分页（最好在注释块结束和函数开始之间）。此分页允许函数独占一页，并防止在函数中间出现分页。如果函数本身长于打印页，则应在逻辑位置（例如，在 `if` 语句的末尾，而不是中间）使用分页注释（/*$PAGE*/）进行分页。

单页上可以声明多个小函数。但是，它们都应包含描述函数的注释块。函数的开始应在上一个函数结束后至少两行。

```
/*
********************************************************************************
*
CLEAR KEYBOARD BUFFER
*
* Description : Flush keyboard buffer
* Arguments   : none
* Returns     : none
* Notes       : none
********************************************************************************
*/
```

```
void KeyClrBuf (void)
{
}
/*$PAGE*/
```

仅在文件内使用的函数应声明为 `static`，以将其从不同文件中的其他函数隐藏。

按照惯例，我总是在函数名和参数列表的左括号之间不加空格的情况下调用函数。因此，如上所示，我在函数声明中在函数名和参数列表的左括号之间放置一个空格。这样，我可以使用 `grep` 实用程序快速查找函数定义。

函数名应使用文件名作为前缀。此前缀使在中型到大型项目中轻松定位函数声明。它还使您非常容易知道这些函数在哪里声明。例如，名为 `KEY.C` 的文件中的所有函数和名为 `VIDEO.C` 的文件中的函数可以按如下方式声明

```
KEY.C
    KeyGetChar()
    KeyGetLine()
    KeyGetFnctKey()
VIDEO.C
    VideoGetAttr()
    VideoPutChar()
    VideoPutStr()
    VideoSetAttr()
```

没有必要使用整个文件/模块名作为前缀。例如，名为 `KEYBOARD.C` 的文件可以使用 `Key` 而不是 `Keyboard` 开头的函数。此外，最好在函数名中使用大写字母分隔单词，而不是使用下划线。同样，下划线不会为名称增加含义，并且会占用字符空间。如前所述，形参和局部变量应使用小写，这清楚地表明此类变量的作用域仅限于函数。

每个局部变量名 **必须** 在其自己的行上声明，这允许程序员根据需要对每个变量进行注释。局部变量缩进四个空格。函数的语句与局部变量之间用三个空格分隔。局部变量的声明应与语句在物理上分开，因为它们不同。

## A.11 缩进

缩进对于显示函数的流程很重要。问题是，缩进需要多少个空格？显然，一个空格不够，而八个空格太多。我使用的折中方案是四个空格。我还从不使用制表符，因为各种打印机对制表符的解释不同；您的代码可能看起来不如您所愿。避免使用制表符并不意味着您不能使用键盘上的 Tab 键。一个好的编辑器会为您提供将制表符替换为空格的选项（在此例中为 4 个空格）。

关键字 if、for、while 和 do 后面跟一个空格。如果使用花括号，关键字 else 有幸在前后各有一个空格。我将 if (condition) 写在单独一行，并在接下来的行上写要执行的语句，如下所示

```
if (x < 0)
    z = 25;

if (y > 2) {
    z = 10;
    x = 100;
    p++;
}
```

而不是以下方法

```
if (x < 0) z = 25;
if (y > 2) {z = 10; x = 100; p++;}
```

采用此方法有两个原因。第一是我喜欢将决策部分与执行语句分开。第二个原因是与我用于 while、for 和 do 语句的方法保持一致。

switch 语句与任何其他条件语句一样处理。请注意，case 语句与 case 标签对齐。这里的重要点是 switch 语句必须易于跟踪。cases 也应彼此分开。

```
if (x > 0) {
    y = 10;
    z = 5;
}
```

```
if (z < LIM) {
    x = y + z;
    z = 10;
} else {
    x = y - z;
    z = -25;
}
```

```
for (i = 0; i < MAX_ITER; i++) {
    *p2++ = *p1++;
    xx[i] = 0;
}
```

```
while (*p1) {
    *p2++ = *p1++;
    cnt++;
}
```

```
do {
    cnt--;
    *p2++ = *p1++;
} while (cnt > 0);
```

```
switch (key) {
    case KEY_BS :
        if (cnt > 0) {
            p--;
            cnt--;
        }
        break;

    case KEY_CR :
        *p = NUL;
        break;

    case KEY_LINE_FEED :
        p++;
        break;

    default:
        *p++ = key;
        cnt++;
        break;
}
```

## A.12 语句和表达式

所有语句和表达式都应适合单行源代码。我从不在一行中使用多个赋值，例如

```
x = y = z = 1;
```

尽管此版本在 C 中是正确的，但当变量名变得更复杂时，意图可能不那么明显。

以下运算符前后不加空格：

| -> | 结构指针运算符 | p->m |
| . | 结构成员运算符 | s.m |
| [] | 数组下标 | a[i] |

函数名后的括号前没有空格。应在每个逗号后引入一个空格以分隔函数中的每个实际参数。括号内的表达式在左括号后没有空格，在右括号前也没有空格。逗号和分号后应有一个空格。

```
strncat(t, s, n);
for (i = 0; i < n; i++)
```

一元运算符与其操作数之间不加空格：

```
!p ~b ++i --j (long)m *p &x sizeof(k)
```

二元运算符前后有一个或多个空格，三元运算符也是如此：

```
c1 = c2 x + y i += 2 n > 0 ? n : -n;
```

关键字 if、while、for、switch 和 return 后面跟一个空格。

对于赋值，数字按列对齐，就像你要加它们一样。等号也对齐。

```
x = 100.567;
temp = 12.700;
var5 = 0.768;
variable = 12;
storage = &array[0];
```





## A.13 结构体和联合体

结构体是typedef，允许使用单个名称来表示结构体。结构体类型使用全大写字符声明，并使用下划线字符分隔单词。

```
typedef struct line {
    int LineStartX;
    int LineStartY;
    int LineEndX;
    int LineEndY;
    int LineColor;
} LINE;
```

```
typedef struct point {
    int PointPosX;
    int PointPosY;
    int PointColor;
} POINT;
```

结构体成员以相同的前缀开头（如上例所示）。成员名称应以结构体类型名称（或其一部分）开头，这样在使用指针引用结构体成员时会更加清晰，例如

```
p->LineColor;
```

## A.14 参考文献

- Babich, Wayne A.
- 软件配置管理
- 麻萨诸塞州雷丁
- 艾迪生-韦斯利出版公司，1986
- ISBN 0-201-10161-0

- Long, David W. and Christopher P. Duff
- 用于多处理器嵌入式系统固件开发的工艺调查
- 惠普期刊，1993年10月，第59-65页

- McConnell, Steve
- 代码大全
- 华盛顿州雷德蒙德
- 微软出版社，1993
- ISBN 1-55615-484-4

- Merant, Inc.
- PVCS 版本管理器
- 735 SW 158th Avenue
- 俄勒冈州比弗顿 97006
- (503) 645-1150

- Merant, Inc.
- PVCS 配置构建器
- 735 SW 158th Avenue
- 俄勒冈州比弗顿 97006
- (503) 645-1150

# μC/OS-II 许可政策

尽管 μC/OS-II 以源代码形式提供，但 μC/OS-II 既不是免费软件，也不是开源软件。

### B.1 学院和大学

经认证的学院和大学可以免费分发（给学生）μC/OS-II 源代码和目标代码，无需许可证，只要不涉及商业应用。换句话说，如果 μC/OS-II 用于教育目的，则不需要许可证。学院和大学应通过发送课程大纲并提供 Web 链接来注册其课程，以便将该课程添加到 Micrium 网站。请将此信息发送至：

Universities@Micrium.com

### B.2 商业用途

您必须获得目标代码分发许可证才能将 μC/OS-II 嵌入商业产品。这是一种将 μC/OS-II 放置在以盈利为目的出售的产品中的许可证。此类情况需要许可证费用，您需要联系 Micrium, Inc.（见下文）以获取报价。

您必须获得源代码分发许可证才能分发 μC/OS-II 源代码。同样，此类许可证需要费用，您需要联系 Micrium, Inc. 以获取报价。

Licensing@Micrium.com
或
Micrium, Inc.
949 Crestview Circle
Weston, FL 33327-1848
美国
1-954-217-2036（电话）
1-954-217-2037（传真）
http://www.Micrium.com

# µC/OS-II 快速参考

本附录提供了 µC/OS-II 提供的服务摘要，假设您已启用所有内容（我不希望用条件编译语句使此参考变得杂乱）。当然，有些服务可能未包含在您的应用程序中，具体取决于 OS_CFG.H 的内容。

服务按其在章节中出现的相同顺序列出：

- 杂项（内核结构）
- 任务管理
- 时间管理
- 信号量管理
- 互斥信号量管理
- 事件标志管理
- 消息邮箱管理
- 消息队列管理
- 内存管理

我还包含了一份任务分配工作表，它允许您通过列出应用程序任务来规划您的应用程序。

### 杂项

### （第 3 章）

### 函数原型

```
void OSInit(void);
void OSIntEnter(void);
void OSIntExit(void);
void OSSchedLock(void);
void OSSchedUnlock(void);
void OSStart(void);
void OSStatInit(void);
INT16U OSVersion(void);
```

### 宏

```
OS_ENTER_CRITICAL()
OS_EXIT_CRITICAL()
```

### 全局变量

```
INT8S   OSCPUUsage       // CPU usage in percent (%)
INT8U   OSIntNesting     // Interrupt nesting level (0..255)
INT8U   OSLockNesting    // OSSchedLock() nesting level.
BOOLEAN OSRunning        // Flag indicating multitasking running
INT8U   OSTaskCtr        // Number of tasks created
OS_TCB  *OSTCBCur        // Pointer to current task's TCB
OS_TCB  *OSTCBHighRdy    // Pointer to highest priority task's TCB
INT8U   OSTaskCtr        // Number of tasks created
```

### 任务管理

### （第 4 章）

### 函数原型

```
INT8U OSTaskChangePrio(INT8U oldprio, INT8U newprio);
INT8U OSTaskCreate(void (*task)(void *pd),
                   void *pdata,
                   OS_STK *ptos,
                   INT8U prio);
INT8U OSTaskCreateExt(void (*task)(void *pd),
                      void *pdata,
                      OS_STK *ptos,
                      INT8U prio,
                      INT16U id,
                      OS_STK *pbos,
                      INT32U stk_size,
                      void *pext,
                      INT16U opt);
INT8U OSTaskDel(INT8U prio);
INT8U OSTaskDelReq(INT8U prio);
INT8U OSTaskResume(INT8U prio);
INT8U OSTaskSuspend(INT8U prio);
INT8U OSTaskStkChk(INT8U prio, OS_STK_DATA *pdata);
INT8U OSTaskQuery(INT8U prio, OS_TCB *pdata);
```

### OSTaskCreateExt() opt 参数

- OS_TASK_OPT_STK_CHK // 为任务启用堆栈检查
- OS_TASK_OPT_STK_CLR // 创建任务时清除堆栈
- OS_TASK_OPT_SAVE_FP // 保存浮点寄存器

### OSTaskDelReq() 返回值

- OS_NO_ERR // 请求已注册
- OS_TASK_NOT_EXIST // 任务已被删除
- OS_TASK_DEL_IDLE // 不能删除空闲任务！
- OS_PRIO_INVALID // 无效优先级

### OSTaskStkChk() 数据结构

```
typedef struct {
    INT32U    OSFree;       // # of free bytes on the stack
    INT32U    OSUsed;       // # of bytes used on the stack
} OS_STK_DATA;
```

### OSTaskQuery() 数据结构

```
typedef struct os_tcb {
    OS_STK         *OSTCBStkPtr;       // Stack Pointer
    void           *OSTCBExtPtr;       // TCB extension pointer
    OS_STK         *OSTCBStkBottom;    // Ptr to bottom of stack
    INT32U         OSTCBStkSize;       // Size of task stack (#elements)
    INT16U         OSTCBOpt;           // Task options
    INT16U         OSTCBId;            // Task ID (0..65535)
    struct os_tcb  *OSTCBNext;         // Pointer to next   TCB
    struct os_tcb  *OSTCBPrev;         // Pointer to previous TCB
    OS_EVENT       *OSTCBEventPtr;     // Pointer to ECB
    void           *OSTCBMsg;          // Message received
    OS_FLAG_NODE   *OSTCBFlagNode;     // Pointer to event flag node
    OS_FLAGS       OSTCBFlagsRdy;      // Event flags that made task ready
    INT16U         OSTCBDly;           // Nbr ticks to delay task or, timeout
    INT8U          OSTCBStat;          // Task status
    INT8U          OSTCBPrio;          // Task priority (0 == highest)
    INT8U          OSTCBX;
    INT8U          OSTCBY;
    INT8U          OSTCBBitX;
    INT8U          OSTCBBitY;
    BOOLEAN        OSTCBDelReq;        // Flag to tell task to delete itself
} OS_TCB;
```

### 时间管理

### （第 5 章）

### 函数原型

```
void OSTimeDly(INT16U ticks);
INT8U OSTimeDlyHMSM(INT8U hours,
    INT8U minutes,
    INT8U seconds,
    INT16U milli);
INT8U OSTimeDlyResume(INT8U prio);
INT32U OSTimeGet(void);
void OSTimeSet(INT32U ticks);
void OSTimeTick(void);
```

### 信号量管理

### （第 7 章）

![](img/48effe1f78ef38c2e815fdb3029fd137_603_0.png)

### 函数原型

```
INT16U    OSSemAccept(OS_EVENT *pevent);

OS_EVENT  *OSSemCreate(INT16U cnt);

OS_EVENT  *OSSemDel(OS_EVENT *pevent, INT8U opt, INT8U *err);

void      OSSemPend(OS_EVENT *pevent, INT16U timeout, INT8U *err);

INT8U     OSSemPost(OS_EVENT *pevent);

INT8U     OSSemQuery(OS_EVENT *pevent, OS_SEM_DATA *pdata);
```

### OSSemDel() opt 参数

- OS_DEL_NO_PEND    // 仅在没有任务挂起时删除
- OS_DEL_ALWAYS     // 始终删除

### OSSemQuery() 数据结构

```
typedef struct {
    INT16U  OSCnt;          // Semaphore count
    INT8U   OSEventTbl[OS_EVENT_TBL_SIZE]; // Wait list
    INT8U   OSEventGrp;
} OS_SEM_DATA;
```





## 互斥信号量管理

### (第 8 章)

![](img/48effe1f78ef38c2e815fdb3029fd137_604_0.png)

### 函数原型

```
INT8U OSMutexAccept(OS_EVENT *pevent, INT8U *err);
OS_EVENT *OSMutexCreate(INT8U prio, INT8U *err);
OS_EVENT *OSMutexDel(OS_EVENT *pevent, INT8U opt, INT8U *err);
void OSMutexPend(OS_EVENT *pevent, INT16U timeout, INT8U *err);
INT8U OSMutexPost(OS_EVENT *pevent);
INT8U OSMutexQuery(OS_EVENT *pevent, OS_MUTEX_DATA *pdata);
```

### OSMutexDel() opt 参数

- `OS_DEL_NO_PEND` // Delete only if no task pending
- `OS_DEL_ALWAYS` // Always delete

### OSMutexQuery() 数据结构

```
typedef struct {
    INT8U OSEventTbl[OS_EVENT_TBL_SIZE]; // Wait List
    INT8U OSEventGrp;
    INT8U OSValue; // Mutex value
                   // (0=used, 1=available)
    INT8U OSOwnerPrio; // Mutex owner's task priority
    INT8U OSMutexPIP; // Priority Inheritance Priority or
                      // 0xFF if no owner
} OS_MUTEX_DATA;
```

## 事件标志管理

### (第 9 章)

![](img/48effe1f78ef38c2e815fdb3029fd137_605_0.png)

### 函数原型

```
OS_FLAGS OSFlagAccept(OS_FLAG_GRP *pgrp,
                         OS_FLAGS    flags,
                         INT8U       wait_type,
                         INT8U       *err);
```

```
OS_FLAG_GRP *OSFlagCreate(OS_FLAGS flags,
                             INT8U    *err);
```

```
OS_FLAG_GRP *OSFlagDel(OS_FLAG_GRP *pgrp,
                          INT8U       opt,
                          INT8U       *err);
```

```
OS_FLAGS OSFlagPend(OS_FLAG_GRP *pgrp,
                         OS_FLAGS    flags,
                         INT8U       wait_type,
                         INT16U      timeout,
                         INT8U       *err);
```

```
OS_FLAGS OSFlagPost(OS_FLAG_GRP *pgrp,
                         OS_FLAGS    flags,
                         INT8U       operation,
                         INT8U       *err);
```

```
OS_FLAGS OSFlagQuery(OS_FLAG_GRP *pgrp,
                          INT8U       *err);
```

### OSFlagDel() opt 参数

| OS_DEL_NO_PEND | // Delete only if no task pending |
| OS_DEL_ALWAYS | // Always delete |

## 消息邮箱管理

### (第 10 章)

![](img/48effe1f78ef38c2e815fdb3029fd137_606_0.png)

### 函数原型

```
void *OSMboxAccept(OS_EVENT *pevent);

OS_EVENT *OSMboxCreate(void *msg);

OS_EVENT *OSMboxDel(OS_EVENT *pevent, INT8U opt, INT8U *err);

void *OSMboxPend(OS_EVENT *pevent, INT16U timeout, INT8U *err);

INT8U OSMboxPost(OS_EVENT *pevent, void *msg);

INT8U OSMboxPostOpt(OS_EVENT *pevent, void *msg, INT8U opt);

INT8U OSMboxQuery(OS_EVENT *pevent, OS_MBOX_DATA *pdata);
```

### OSMboxDel() opt 参数

- `OS_DEL_NO_PEND` // Delete only if no task pending
- `OS_DEL_ALWAYS` // Always delete

### OSMboxPostOpt() opt 参数

- `OS_POST_OPT_NONE` // POST to a single waiting task // (Identical to OSMboxPost())
- `OS_POST_OPT_BROADCAST` // POST to ALL waiting on mailbox

### OSMboxQuery() 数据结构

```
typedef struct {
    void    *OSMsg;             // Pointer to message in mailbox
    INT8U   OSEventTbl[OS_EVENT_TBL_SIZE]; // Waiting List
    INT8U   OSEventGrp;
} OS_MBOX_DATA;
```

## 消息队列管理

### (第 11 章)

![](img/48effe1f78ef38c2e815fdb3029fd137_608_0.png)

### 函数原型

```
void *OSQAccept(OS_EVENT *pevent);
OS_EVENT *OSQCreate(void **start, INT16U size);
OS_EVENT *OSQDel(OS_EVENT *pevent, INT8U opt, INT8U *err);
INT8U OSQFlush(OS_EVENT *pevent);
void *OSQPend(OS_EVENT *pevent, INT16U timeout, INT8U *err);
INT8U OSQPost(OS_EVENT *pevent, void *msg);
INT8U OSQPostFront(OS_EVENT *pevent, void *msg);
INT8U OSQPostOpt(OS_EVENT *pevent, void *msg, INT8U opt);
INT8U OSQQuery(OS_EVENT *pevent, OS_Q_DATA *pdata);
```

### OSQDel() opt 参数

| 参数 | 描述 |
| :--- | :--- |
| OS_DEL_NO_PEND | // Delete only if no task pending |
| OS_DEL_ALWAYS | // Always delete |
| OS_POST_OPT_FRONT | // Simulate OSQPostFront() |

### OSQPostOpt() opt 参数

- `OS_POST_OPT_NONE` // POST to a single waiting task
  // (Identical to OSMboxPost())
- `OS_POST_OPT_BROADCAST` // POST to ALL waiting on mailbox

### OSQQuery() 数据结构

```
typedef struct {
    void *OSMsg; // Pointer to next message
    INT16U OSNMsgs; // # messages in queue
    INT16U OSQSize; // Size of message queue
    INT8U OSEventTbl[OS_EVENT_TBL_SIZE]; // Waiting List
    INT8U OSEventGrp;
} OS_Q_DATA;
```

## 内存管理

### (第 12 章)

### 函数原型

```
OS_MEM *OSMemCreate(void *addr,
    INT32U nblks,
    INT32U blksize,
    INT8U *err);

void *OSMemGet(OS_MEM *pmem, INT8U *err);

INT8U OSMemPut(OS_MEM *pmem, void *pblk);

INT8U OSMemQuery(OS_MEM *pmem, OS_MEM_DATA *pdata);
```

### OSMemQuery() 数据结构

```
typedef struct {
    void *OSAddr; // Ptr to start of memory partition
    void *OSFreeList; // Ptr to start free list of memory blocks
    INT32U OSBlkSize; // Size (in bytes) of each memory block
    INT32U OSNBlks; // # blocks in the Partition
    INT32U OSNFree; // # free blocks
    INT32U OSNUsed; // # blocks used
} OS_MEM_DATA;
```

| 优先级 | 任务名称 | 堆栈大小（字节） | 描述 | 互斥 PIP？ |
|:---|:---|:---|:---|:---|
| 0 | | | | |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |
| 11 | | | | |
| 12 | | | | |
| 13 | | | | |
| 14 | | | | |
| 15 | | | | |
| 16 | | | | |
| 17 | | | | |
| 18 | | | | |
| 19 | | | | |
| 20 | | | | |
| 21 | | | | |
| 22 | | | | |
| 23 | | | | |
| 24 | | | | |
| 25 | | | | |
| 26 | | | | |
| 27 | | | | |
| 28 | | | | |
| 29 | | | | |
| 30 | | | | |
| 31 | | | | |
| 32 | | | | |
| 33 | | | | |
| 34 | | | | |
| 35 | | | | |
| 36 | | | | |
| 37 | | | | |
| 38 | | | | |
| 39 | | | | |
| 40 | | | | |
| 41 | | | | |
| 42 | | | | |
| 43 | | | | |
| 44 | | | | |
| 45 | | | | |
| 46 | | | | |
| 47 | | | | |
| 48 | | | | |
| 49 | | | | |
| 50 | | | | |
| 51 | | | | |
| 52 | | | | |
| 53 | | | | |
| 54 | | | | |
| 55 | | | | |
| 56 | | | | |
| 57 | | | | |
| 58 | | | | |
| 59 | | | | |
| 60 | | | | |
| 61 | | | | |
| 62 | | | | |
| 63 | µC/OS-II 空闲任务 | | | N/A |

# TO 实用程序

TO 是一个 DOS 实用程序，允许您在不输入
CD path
或
CD ..\path
的情况下进入目录。

TO 可能是我使用最多的 DOS 实用程序，因为它允许我非常快速地在目录之间移动。在 DOS 提示符下，只需输入 TO 后跟您与目录关联的名称，然后按 Enter 键
TO name

其中 name 是您与路径关联的名称。名称和路径放置在名为 TO.TBL 的 ASCII 文件中，该文件位于当前驱动器的根目录中。TO 扫描 TO.TBL 以查找您在命令行中指定的名称。如果名称存在于 TO.TBL 中，则目录更改为与该名称指定的路径。如果在 TO.TBL 中未找到该名称，则显示消息 Invalid NAME.。

DOS 可执行文件位于 \SOFTWARE\TO\EXE\TO.EXE，名称和路径的示例位于 \SOFTWARE\TO\EXE\TO.TBL，源代码位于 \SOFTWARE\TO\SOURCE\TO.C。

TO.TBL 及其格式的示例如清单 D.1 所示。请注意，名称必须用逗号与路径分隔。

### 清单 D.1 TO.TBL 示例

```
A, ..\SOURCE
C, ..\SOURCE
D, ..\DOC
L, ..\LST
O, ..\OBJ
P, ..\PROD
W, ..\WORK
```

### 清单 D.1 TO.TBL 示例（续）

```
EX1L,   \SOFTWARE\uCOS-II\EX1_x86L\BC45\TEST   (1)
EX2L,   \SOFTWARE\uCOS-II\EX2_x86L\BC45\TEST
EX3L,   \SOFTWARE\uCOS-II\EX3_x86L\BC45\TEST
Ix86L,  \SOFTWARE\uCOS-II\Ix86L\BC45
TO,     \SOFTWARE\TO\SOURCE
uCOS-II,\SOFTWARE\uCOS-II\SOURCE
```

您可以通过在命令行上输入与名称关联的路径来向 TO.TBL 添加条目，如下所示

```
TO name path
```

TO 将此新条目追加到 TO.TBL 的末尾，从而避免使用文本编辑器添加新条目。如果您输入

```
TO EX1L
```

TO 将目录更改为 \SOFTWARE\uCOS-II\EX1_x86L\BC45\TEST [LD.1(1)]。

TO.TBL 可以根据需要尽可能长，但每个名称必须唯一。请注意，两个名称可以关联到同一目录。如果您使用文本编辑器向 TO.TBL 添加条目，所有条目都必须以大写输入。在 DOS 提示符下调用 TO 时，程序在搜索表之前会将您指定的名称转换为大写。TO 从第一个条目到最后一个条目线性搜索 TO.TBL。为了更快的响应，您可能希望将最常用的目录放在文件开头，尽管在当今快速计算机上此操作可能不是必需的。




# 参考文献

奥尔沃思，史蒂夫·T. 1981. 实时软件设计导论. 纽约：施普林格-维拉格. ISBN 0-387-91175-8.

巴尔·萨特，丹南杰. 1988. 快速算法确定优先级. EDN（印度）, 9月, 第 237 页.

科默，道格拉斯. 1984. 操作系统设计，XINU 方法. 新泽西州埃格尔伍德克利夫斯：普伦蒂斯-霍尔. ISBN 0-13-637539-1.

戴特尔，哈维·M. 和 迈克尔·S·科根. 1992. OS/2 的设计. 麻省雷丁：艾迪生-韦斯利. ISBN 0-201-54889-5.

甘斯尔，杰克·G. 1992. 嵌入式系统编程艺术. 圣地亚哥：学术出版社. ISBN 0-122-748808.

加罗，让·L. 1998. 嵌入式 x86 编程：保护模式. Embedded Systems Programming, 4月, 第 80–93 页.

哈朗，沃尔夫冈·A. 和 亚历山大·D·斯托延科. 1991. 构建可预测的实时系统. 麻省诺韦尔：克卢威尔学术出版集团. ISBN 0-7923-9202-7.

亨特与雷迪. 1986. VRTX 技术提示. 加利福尼亚州帕洛阿尔托：亨特与雷迪.

亨特与雷迪. 1983. 迪克斯特拉信号量，应用笔记. 加利福尼亚州帕洛阿尔托：亨特与雷迪.

亨特与雷迪. 1986. VRTX 和事件标志. 加利福尼亚州帕洛阿尔托：亨特与雷迪.

英特尔公司. 1986. iAPX 86/88, 186/188 用户手册：程序员参考. 加利福尼亚州圣克拉拉：英特尔公司.

克尼汉，布莱恩·W. 和 丹尼斯·M·里奇. 1988. C 程序设计语言，第 2 版. 新泽西州埃格尔伍德克利夫斯：普伦蒂斯霍尔. ISBN 0-13-110362-8.

克莱因，马克·H.，托马斯·拉利亚，比尔·波拉克，雷·哈伯·奥本扎，和迈克尔·冈萨雷斯. 1993. *实时分析从业者手册：实时系统速率单调分析指南*. 麻省诺韦尔：克卢威尔学术出版集团. ISBN 0-7923-9361-9.

拉普兰特，菲利普·A. 1992. *实时系统设计与分析，工程师手册*. 新泽西斯卡塔韦：IEEE 计算机学会出版社. ISBN 0-780-334000.

莱霍茨基，约翰，雷·沙，和 叶·丁. 1989. 速率单调调度算法：精确特征和平均情况行为. 载于：*IEEE 实时系统研讨会论文集*，加利福尼亚州洛斯阿拉米托斯. 新泽西斯卡塔韦：IEEE 计算机学会, 第 166–171 页.

麦德尼克，E·斯图尔特 和 约翰·J·多诺万. 1974. *操作系统*. 纽约：麦格劳-希尔. ISBN 0-07-039455-5.

里普斯，大卫·L. 1989. *实时编程实施指南*. 新泽西州埃格尔伍德克利夫斯：尤尔登出版社. ISBN 0-13-451873-X.

萨维茨基，斯蒂芬·R. 1985. *实时微处理器系统*. 纽约：范诺斯特兰德-莱因霍尔德. ISBN 0-442-28048-3.

伍德，迈克 和 汤姆·巴雷特. 1990. 实时入门. *嵌入式系统编程*, 2月, 第 20–28 页.

# 伴随光盘

本书包含一张伴随光盘，其中包含一个名为 uCOSV252.EXE 的自解压可执行文件。由于光盘上还有大量空间，我决定也包含所有文件，以便您无需在计算机上安装任何内容即可浏览光盘。

假设您拥有运行 Microsoft Windows 95、98、NT、2000 或 XP 的计算机系统，处理器为 80x86、奔腾级或 AMD 处理器。您的系统应至少有 10MB 的可用磁盘空间来安装 µC/OS-II 及其源文件。

将伴随光盘插入 CD-ROM 驱动器，并执行文件 uCOSV252.EXE，该文件应位于光盘的根目录中。如图 F.1 所示，启动画面将显示在屏幕中央。

## 图 F.1 uCOSV252.EXE 启动画面。

![](img/48effe1f78ef38c2e815fdb3029fd137_616_0.png)

单击 OK 后，uCOSV252.EXE 将显示图 F.2 所示的屏幕。在此处，系统要求您指定要安装所有 µC/OS-II 文件的文件夹（即目录）。默认情况下，将源代码树放置在 C:\ 驱动器上。您可以指定其他位置。

做出选择后（或如果您接受默认位置），按 Unzip 按钮。文件解压缩后，将显示图 F.3 所示的消息。

## 图 F.2 指定文件夹。

![](img/48effe1f78ef38c2e815fdb3029fd137_617_0.png)

## 图 F.3 文件解压缩消息。

![](img/48effe1f78ef38c2e815fdb3029fd137_617_1.png)

按 OK 按钮。Microsoft 记事本将打开并显示 README.TXT 文件的内容，如图 F.4 所示。读完此文件后，从“文件”菜单中选择关闭。

## 图 F.4 README.TXT。

![](img/48effe1f78ef38c2e815fdb3029fd137_617_2.png)

## F.1 文件和目录

文件安装后，目标硬盘应包含下面所示的目录（文件夹）。事实上，光盘也包含这些文件夹和文件。

\SOFTWARE — 根目录下的主目录，所有与 µC/OS-II 相关的文件均放置于此。

\SOFTWARE\TO — 此目录包含 TO 实用程序的文件（参见附录 D）。源文件为 TO.C，位于 \SOFTWARE\TO\SOURCE 目录中。DOS 可执行文件 (TO.EXE) 位于 \SOFTWARE\TO\EXE 目录中。请注意，TO 需要一个名为 TO.TBL 的文件，该文件必须位于根目录中。\SOFTWARE\TO\EXE 目录中也包含 TO.TBL 的示例。您需要将 TO.TBL 移动到根目录才能使用 TO.EXE。

\SOFTWARE\BLOCKS — 所有构建块所在的主目录。随 µC/OS-II 一起，我包含一个处理示例代码使用的 PC 相关功能的构建块。源文件为 PC.C 和 PC.H，位于 \SOFTWARE\BLOCKS\PC\BC45 目录中。

\SOFTWARE\uCOS-II — 所有 µC/OS-II 文件所在的主目录。

\SOFTWARE\uCOS-II\DOC — 此目录包含文档文件。具体而言，您将找到：

- README.TXT — 此文件是本版本的 README 文件。首次安装 µC/OS-II 时，您应查看此文件的内容。
- RevV252.PDF — 此文件包含本版本的发行说明。您需要 Adobe Acrobat Reader 来查看此文件。
- NewV252.PDF — 此文件包含自 µC/OS-II 初始版本（即 v2.00）以来对 µC/OS-II 的更改列表。同样，您需要使用 Adobe Acrobat Reader。
- QuickRefChartV252-Color.PDF — 此文件包含 µC/OS-II 提供的所有服务的快速参考图表。同样，您需要使用 Adobe Acrobat Reader。文档打印后，您可以将其全尺寸覆膜，或将页面对折，以获得更紧凑的参考图表。
- TaskAssignmentWorksheet.PDF
- TaskAssignmentWorksheet.XLS — 这些文件允许您列出和组织任务。同样，您需要使用 Adobe Acrobat Reader。.XLS 文件是 Microsoft Excel 电子表格，可用于为您的应用程序创建文档。

\SOFTWARE\uCOS-II\EX1_x86L\BC45 — 此目录包含示例 #1（参见第 1 章）的源代码，旨在在 DOS（或 Microsoft Windows 下的 DOS 窗口）中运行。BC45 目录意味着这些文件假设您拥有 Borland C/C++ 编译器 v4.5x。当然，如果需要，您可以修改这些文件以使用不同的编译器。您应该在 BC45 目录下找到其他子目录。以下每个目录包含四个文件，如下所述。

\SOURCE — INCLUDES.H — 此文件是 µC/OS-II 和测试代码使用的主包含文件。

OS_CFG.H — 此文件是 µC/OS-II 配置文件，用于指定要启用的服务、应用程序可以拥有的任务数量等。

TEST.C — 此文件是示例 #1 的测试代码。

TEST.LNK — 此文件是 Turbo Assembler 链接器命令文件，指定用于生成最终可执行文件 TEST.EXE 的目标文件和库。

\TEST — MAKETEST.BAT 是一个 DOS 批处理文件，您需要执行它来构建示例 #1 的代码。MAKETEST.BAT 假设您的 C: 驱动器和 C:\BC45\BIN 目录中存在 Borland MAKE 实用程序。如果编译器位于不同的目录，您需要相应地编辑 MAKETEST.BAT。

TEST.MAK — 此文件是一个 makefile，允许您构建 DOS 可执行文件 TEST.EXE。TEST.MAK 包含构建 TEST.EXE 所需的所有编译器、汇编器和链接器命令。

TEST.EXE — 此文件是我使用我的工具构建的示例 #1 的 DOS 可执行文件。您可以在 Microsoft Windows 95、98、ME、NT、2000 或 XP 下的 DOS 窗口中执行此文件。

TEST.MAP — 此文件是链接器 MAP 文件。

\SOFTWARE\uCOS-II\EX2_x86L\BC45 — 此目录包含示例 #2（参见第 1 章）的源代码，旨在在 DOS（或 Microsoft Windows 下的 DOS 窗口）中运行。此目录的布局与先前描述的 EX1_x86L 完全相同。换句话说，它包含同名文件，但内容不同。

\SOFTWARE\uCOS-II\EX3_x86L\BC45 — 此目录包含示例 #3（参见第 1 章）的源代码，旨在在 DOS（或 Microsoft Windows 下的 DOS 窗口）中运行。此目录的布局与先前描述的 EX1_x86L 完全相同。换句话说，它包含同名文件，但内容不同。

\SOFTWARE\uCOS-II\EX4_x86L.FP\BC45 — 此目录包含示例 #4（参见第 1 章）的源代码，旨在在 DOS（或 Microsoft Windows 下的 DOS 窗口）中运行。此目录的布局与先前描述的 EX1_x86L 完全相同。换句话说，它包含同名文件，但内容不同。

\SOFTWARE\uCOS-II\x86L\BC45 — 此目录包含 µC/OS-II 针对在实模式下运行的 80x86 处理器并使用 Borland C/C++ v4.5x 编译器针对大模型编译的处理器相关代码（也称为移植层）的源代码。此移植层还包含代码，允许您可重入地使用 Borland 工具提供的浮点仿真库。

OS_CPU_A.ASM — 此文件包含移植层的汇编语言函数。具体而言，此文件包含 OSStartHighRdy()、OSCtxSw()、OSIntCtxSw() 和 OSTickISR()。

OS_CPU_C.C — 此文件包含移植层的 C 函数。

OS_CPU.H — 此文件包含移植层的 C 头文件。

\SOFTWARE\uCOS-II\x86L-FP\BC45 — 此目录包含 µC/OS-II 针对在实模式下运行的 80x86 处理器并使用 Borland C/C++ v4.5x 编译器针对大模型编译的处理器相关代码（也称为移植层）的源代码。此移植层还利用配备浮点单元 (FPU) 的 80x86 处理器。换句话说，任务可以使用 FPU，并且 µC/OS-II 在上下文切换期间保存 FPU 寄存器。



OS_CPU_A.ASM — 此文件包含移植的汇编语言函数。具体而言，此文件包含 OSStartHighRdy()、OSCtxSw()、OSIntCtxSw() 和 OSTickISR()。

OS_CPU_C.C — 此文件包含移植的 C 函数。

OS_CPU.H — 此文件包含移植的 C 头文件。

\SOFTWARE\uCOS-II\SOURCE — 此目录包含 µC/OS-II 与处理器无关部分的源代码。该代码可完全移植到其他处理器架构。此目录包含以下文件：

- OS_CORE.C
- OS_MBOX.C
- OS_MUTEX.C
- OS_SEM.C
- OS_TIME.C
- uCOS_II.H
- OS_FLAG.C
- OS_MEM.C
- OS_Q.C
- OS_TASK.C
- uCOS_II.C

# 索引

## 符号

- .OSCnt 176
- .OSEventCnt 155, 184, 190, 193, 195, 231, 242
- .OSEventGrp 154–155, 157–158, 162, 167, 174, 176, 193, 197, 231, 239–240, 243, 260, 264, 268
- .OSEventPtr 154, 167, 176, 190, 249
- .OSEventType 154, 176, 242, 253
- .OSMemAddr 274
- .OSMemBlkSize 274
- .OSMemFreeList 274
- .OSMemNBlks 274
- .OSMemNFree 274
- .OSMsg 243, 268
- .OSMutexPIP 197
- .OSMutexPrio 197
- .OSMutexValue 197
- .OSNmsgs 268, 270
- .OSQEnd 250–251
- .OSQEntries 250–251, 258, 266
- .OSQIn 250–251
- .OSQOut 250–251, 258, 262, 267
- .OSQPtr 250
- .OSQSize 250–251, 268, 270
- .OSQStart 250–251

- .OSTCBNext 143
- .OSTCBDly 142, 146, 151, 163, 173, 321
- .OSTCBExtPtr 387, 391, 396, 399
- .OSTCBFlagNode 221
- .OSTCBNext 142
- .OSTCBPrev 142–143
- .OSTCBStat 131, 142
- .OSTCBStkPtr 94
- µC/OS-II
  - 架构 288
  - CDROM
    - 参见附录 F
  - 配置 513
  - 数据类型 292–293
  - 开发工具 289–290
  - 目录结构 290
  - 入门
    - 参见第 1 章
  - 空闲任务 119
  - 初始化 111, 113–114
  - 安装 1
  - 许可 xvii, xxvi
    - 参见附录 B
  - 内存使用 370–375, 402–403
  - 移植目录 290
  - 移植 xxi, 310–321, 616
    - 参见第 13 章
    - 80x86 337
      - 参见第 14 章
      - 参见第 15 章
  - 快速参考
    - 参见附录 C
  - 堆栈 299
  - 启动 114
  - 升级 116
  - 变量 111
  - 版本 116
  - 网站 xxvi

## A

- 缩写 554
- AckMbox 19
- 首字母缩写 554
- ANSI xvii
- 应用程序编程接口 (API) 127
- 架构 74, 288
- 参数检查 280
- asm() 295
- 汇编语言 xvii–xviii, xxi–xxii, 103, 287, 289–290, 305, 309, 315, 318, 339, 357, 365, 377, 382, 393, 396
- 属性字节值 527

## B

- Babich, Wayne A. 564
- 后台 70, 72
- 双边会合 58
- 二进制信号量 xvi, xxv, 4, 53
- BIOS 529
- 图书布局与流程 xxiv
- BOOLEAN 289
- 栈底 (BOS) 126
- 缓冲区 556
  - 管理 55–56
  - 池 55
- BufRel() 55–56
- BufReq() 55–56

## C

- 编译器 xvii, xxii, 6, 9–10, 20, 30, 103, 123, 288–290, 300, 309, 311, 337, 347, 378
  - 数据类型 292–293
  - 标志 34
  - 选项 339, 379
- 数据类型 292
- 函数 299
- 头文件 312
- 语言 xvii–xviii
- 源代码 103

- C_FLAGS 34

- CD ROM
  - 参见附录 F

- 链式 6
- 字符 525–527
- 时钟滴答 19, 68, 108, 145–146, 150–151, 319
  - 中断 321
- 代码可移植性 125
- 编码规范
  - 参见附录 A
- #defines 557
  - 缩写 554–556
  - 首字母缩写 554–556
  - 注释 556
  - 数据类型 557–558
  - 函数声明 559–560
  - 函数原型 559
  - 头文件 552
  - 包含文件 552–553
  - 缩进 560–562
  - 局部变量 558
  - 助记符 554–556
  - 标识符命名 553–554
  - 语句与表达式 563
  - 结构体与联合体 564

- CommSendCmd() 54

- 同步合取 59
- 常量 111, 119
- 配置 521
- 上下文切换 xv, xxiii, xxv, 3–4, 8, 20, 39, 41, 92, 94–95, 100, 107, 120, 305, 337, 344, 350, 359, 361–362, 364, 369, 394–395, 397–398, 401
- 计数器 8
  - 伪代码 96
- 协作式多任务 40
- 核心服务 74
- cos() 33
- 余弦 31
- 计数信号量 xvi, 56
- CPU 寄存器 287
- cpu_sr 167, 231, 253
- 创建任务 120
- 代码临界区 xxiii, 37, 73–74

## D

- 死锁 57
- 致命拥抱
  - 参见死锁
- 调试器 315, 317
- 延迟分辨率 147
- 开发工具 289, 339, 377–380
- Dijkstra, Edsger 52
- disable_int() 294
- disable_interrupt() 77, 296
- 同步析取 59
- 调度器
  - 参见调度程序
- 显示
  - 基于字符 525
  - 初始化 15
- DispTaskStat() 30
- DlyResume() 150
- 休眠状态 37
- 双向链表 214, 219
- Duff, Christopher P. 564
- 虚函数 132
- 动态优先级 45

## E

- ECB xv, 138, 151, 153–155, 159–161, 163–164, 167, 172, 176, 184, 187, 191, 193, 195, 234, 240, 242, 244, 249, 253, 255–256, 260, 270
  - 参见第 6 章
  - 与任务 156–157
  - 数据结构 154
  - 空闲 159
  - 初始化 160
  - 等待列表 157, 159

- enable_int() 294
- else 68
- 事件
  - 异步 36
  - 控制块
    - 参见 ECB
  - 标志 xv–xvi, xxiii, xxv, 59, 131, 151, 199, 516
    - 参见第 9 章
    - CLEAR 59
    - 清除事件 215–224
    - 常量 199
    - 创建 203–204
    - 删除 204–207
    - 间隔 200–202
    - 间隔 200
    - 查找事件 224–227
    - 管理 576
    - 查询 227
    - 服务 200
    - SET 59
    - 设置事件 215–224
    - WAIT 59
    - 等待 207–214
  - 池 113
  - 排他
    - 互斥 49
  - 独占访问 37
  - 执行 36–37
  - 延迟 47

## F

- 联邦航空管理局 (FAA) xv, xxiii
- FIFO 53, 251, 259, 261–263, 265–266
- 文件结构 75
- 先进先出
  - 参见 FIFO
- 标志 380
- 事件 59
- 浮点单元
  - 参见 FPU
- 前台 70, 72
- FP32 289
- FP64 289
- FPE 349

- FPU 8, 13, 31, 388
  - 仿真
    - 参见第 14 章
  - 硬件
    - 参见第 15 章
  - 寄存器 387–388
  - 存储 397

- 碎片化 124, 273
- free() 124, 273
- FRSTOR 402
- 函数
  - 非可重入 40, 43–44
  - 可重入 43

## G

- get_processor_psw() 77
- 全局变量 60
- Go/No Go 测试 316–318

## H

- 硬件堆栈 287
- 堆 124
- 高内存 119, 123–126

## I

- IDE 311
- 标识符 554
- 空闲任务 xxiv, 2, 4–5, 21–22, 29, 31, 119, 135, 140, 142
- if 68
- INCLUDES.H 34, 291, 311–312, 341, 380–383
- 无限循环 8, 117
- 继承 47
- 初始栈顶 (TOS) 127
- 初始化
  - 显示 15
- 指令
  - 从中断返回 64
- INT16S 289
- INT16U 289, 293
- INT32S 289
- INT32U 289, 293

- INT8S 289
- INT8U 289
- Intel
  - 80186 70
  - 8086 70
  - 80x86 xxi, 74, 132, 287, 297, 300, 337, 377, 616
    - 数据大小 375
    - 移植
      - 参见第 14 和 15 章
    - 处理器 337
  - Pentium 1

- 接口函数 532–549

- 中断 xxiii–xxiv, 37, 50–51, 62–63, 93, 95, 103, 105, 309, 362
  - 时钟滴答 68, 321
  - 代码 70
  - CPU 348
  - 禁用 xxii, 6, 50, 56, 60, 132, 287, 290, 293, 295, 343, 348, 361, 399
  - 启用 50, 56, 104, 107, 122, 131–132, 287, 290, 293, 295, 309, 319, 348
  - 处理程序 94
  - 硬件 93
  - 指令 359, 396
  - 延迟 51, 62, 64–67, 72, 131–132
  - 级别 36
  - 嵌套 63, 71, 107, 398
  - 不可屏蔽 66–68
  - 周期性 145
  - 恢复 64–67, 72
  - 响应 63–67, 72
  - 从中断返回 106, 305, 359
  - 服务例程
    - 参见 ISR
  - 服务 105
  - 软件 93, 359, 394
  - 堆栈 70
  - 状态 66
  - 滴答 108, 111, 147, 307–308, 321, 344–345, 364
  - 向量 319, 321
  - 向量表
    - 参见 IVT

- 任务间通信 60

## J

- 抖动 68

## K

- 内核 xvii–xix, xxi, 4, 6, 37, 39–41, 47–48, 51–52, 57–58, 63–64, 68, 70, 145, 293
  - 事件标志 59
  - 多任务 xxi, 3, 52, 70
  - 非抢占式 64–65, 72
  - 对象 xxiv–xxv, 153, 231
  - 操作 310
  - 抢占式 4, 64, 72, 289
  - 实时 xxii, 71, 343
  - 调度 45
  - 服务 72
  - 结构 569
  - 测试 310

## L

- 中断延迟
  - 参见中断延迟
- LEDs 316, 318, 321
- µC/OS-II 许可 567
- LIFO 251, 261–263, 265
- 逻辑 AND 59
- 逻辑 OR 59
- Long, David W. 564
- 低内存 119, 123–126

## M

- 邮箱 xv–xvi, xxiii, xxv, 15, 22, 60, 131, 138, 151, 154, 159, 167, 204, 516–517, 569
  - 参见第 10 章
  - 作为二进制信号量 244–245
  - 常量 229
  - 创建 111, 230–232
  - 删除 232–235
  - 获取消息 (非阻塞) 241–242
  - 代替 OSTimeDly() 245
  - 管理 577–578
  - 队列 60
  - 发送消息 238–241
  - 状态 242–244
  - 等待消息 235–237
- main() 12, 99, 181, 315, 317–318, 364
- malloc() 123–124, 273
- McConnell, Steve 564
- memcpy() 143, 352
- 内存
  - 分配 278
  - 块 273, 278–280
    - 返回 280, 282
    - 等待 285–286
  - 块 279
  - 缓冲区 132
  - 控制块 274
  - 释放 278
  - 管理 517, 581
    - 参见第 12 章
  - 获取 279–280
  - 分区 xxiii, 273, 275, 278–280, 283, 285
    - 获取状态 282
    - 状态 282–283
    - 使用 283–284
  - 要求 70
  - 用量 370–375, 402–403
- 内存管理单元
  - 参见 MMU
- Merant, Inc. 565
- 消息邮箱
  - 参见邮箱
- 消息队列
  - 参见队列




Micrium, Inc. 567

MicroC/OS
参见 µC/OS-II

MMU 301

助记符 554

摩托罗拉
- 68000 51, 70
- 68020 70, 104
- 68HC11 100, 107, 290, 297, 300, 321
  - 中断服务例程 108

多任务 xxi, xxiii, 1–5, 37, 39, 52, 70–71, 73, 97, 100, 108, 118, 120, 231, 311, 364
- 协作式 40
- 非抢占式 40
- 抢占式 xxi, 40, 289
- 启动 114

互斥量 xvi–xvii, xxiii, xxv, 48, 131, 151, 155, 159, 182, 204, 517, 569
- 参见第 8 章
- 和任务 182
- 阻塞 188–191
- 常量 182
- 创建 183–185
- 删除 185–187
- 示例 182
- 管理 575
- 非阻塞 194–195
- 获取状态 195
- 信号 191–193
- 状态 195–198

互斥 37, 49, 52

互斥信号量
参见 互斥量

## N

非确定性 36

不可屏蔽中断 (NMI) 66

非抢占式 40

非可重入 40

非可重入函数 44

## O

开源 xvii, 567

OS 76, 111, 213, 239, 360, 520

OS_ARG_CHK_EN 119, 128, 167, 172, 174, 176, 178, 190, 193, 195, 197, 206, 210, 217, 227, 232, 239–240, 242, 244, 255, 258, 264, 266–267, 270, 280, 370, 403, 513

OS_CFG.H 27, 29, 73, 79, 88, 99, 111, 113, 118–119, 125, 128, 142, 145, 148, 159, 165, 168, 176, 182, 184–185, 195, 199–200, 202, 204, 218, 227, 229–230, 232, 236, 239–240, 242, 247, 249, 253, 255, 258, 260, 264, 266–267, 275, 280, 311–312, 315–316, 318, 321, 369, 377, 384, 386, 392, 403, 513, 520, 569

OS_CORE.C 88, 90, 99, 111, 120, 156, 515

OS_CPU.H 6, 74, 76–77, 120, 123–126, 289–291, 294, 340–345, 380–383, 402

OS_CPU_A.ASM 114, 289–290, 304, 309–310, 340, 344, 357–369, 380, 383, 387–388, 391, 393–402

OS_CPU_C.C 27, 119, 122, 289–290, 297, 302, 307, 309, 316–317, 340, 345–357, 380, 383, 385–393, 402, 513

OS_CPU_EXT 341

OS_CPU_GLOBALS 341

OS_CPU_HOOKS_EN 27, 302, 384, 513

OS_CPU_SR 289, 296, 342, 381

OS_CRITICAL_METHOD 76, 167, 231, 253, 289, 293, 342, 381
- 1 76, 294
- 2 76, 294
- 3 77, 295

OS_DEL_ALWAYS 187, 206–207, 234, 255–256, 574–577, 579

OS_DEL_NO_PEND 187, 206, 234, 255–256, 574–577, 579

OS_Dummy() 132

OS_ENTER_CRITICAL() 6–7, 50, 74–77, 289, 293–296, 343–344, 382, 406, 570

OS_ERR_TASK_WAITING 234, 256

OS_EVENT 23, 113, 154, 176, 178, 184, 190, 197, 242, 244, 249

OS_EVENT_TYPE_FLAG 204

OS_EVENT_TYPE_MBOX 154, 231

OS_EVENT_TYPE_MUTEX 154, 184

OS_EVENT_TYPE_Q 154, 253

OS_EVENT_TYPE_SEM 154, 167

OS_EventTaskRdy() 160–161, 163, 174, 193, 239, 241, 260, 264

OS_EventTaskWait() 163, 173, 191, 237, 259

OS_EventTO() 160, 164, 173, 191, 237, 259

OS_EventWait() 160

OS_EventWaitListInit() 160, 167, 231

OS_EXIT_CRITICAL() 7, 50, 74–77, 132, 289, 293–296, 343–344, 382, 406, 570

OS_FLAG_ACCEPT_EN 199, 516

OS_FLAG_CLR 217

OS_FLAG_CONSUME 210

OS_FLAG_DEL_EN 199, 516

OS_FLAG_EN 111, 199, 514, 516

OS_FLAG_GRP 200, 203, 576

OS_FLAG_NODE 200–202, 212–213, 218–223

OS_FLAG_QUERY_EN 199, 516

OS_FLAG_SET 217

OS_FLAG_WAIT_CLR_EN 211, 218, 516

OS_FLAG_WAIT_SET_ALL 211

OS_FLAG_WAIT_SET_AND 211

OS_FLAG_WAIT_SET_ANY 211

OS_FLAG_WAIT_SET_OR 211

OS_FlagBlock() 211–213

OS_FLAGS 199–200, 202, 576

OS_FlagTaskRdy() 207, 218

OS_FlagUnlink() 219, 221

OS_LOWEST_PRIO 79, 88, 98–99, 111, 118–119, 122, 131, 140, 155, 162–163, 318–319, 321, 514–515

OS_LOWEST_PRIO-1 79

OS_LOWEST_PRIO-2 79

OS_LOWEST_PRIO-2 79

OS_LOWEST_PRIO-3 79

OS_MAX_EVENTS 113, 159, 230, 514

OS_MAX_FLAGS 113, 204, 514

OS_MAX_MEM_PART 113, 275, 377, 514

OS_MAX_QS 113, 247, 249, 514, 518

OS_MAX_TASKS 88, 111, 113, 514

OS_MBOX_ACCEPT_EN 229, 516

OS_MBOX_DATA 242–244, 578

OS_MBOX_DEL_EN 229, 232, 517

OS_MBOX_EN 229, 244, 514, 516

OS_MBOX_POST_EN 229, 517

OS_MBOX_POST_OPT_EN 229, 517

OS_MBOX_QUERY_EN 229, 517

OS_MEM 113, 283

OS_MEM.c 514

OS_MEM_DATA 282–283

OS_MEM_EN 275, 386, 392, 403, 517

OS_MEM_QUERY_EN 517

OS_MemInit() 275

OS_MUTEX_ACCEPT_EN 517

OS_MUTEX_AVAILABLE 190

OS_MUTEX_DATA 197–198

OS_MUTEX_DEL_EN 185, 518

OS_MUTEX_EN 182, 514, 517

OS_MUTEX_QUERY_EN 518

OS_N_SYS_TASKS 514

OS_NO_ERR 133, 571

OS_POST_OPT_BROADCAST 241, 264, 577, 580

OS_POST_OPT_FRONT 265, 579

OS_POST_OPT_NONE 577, 580

OS_PRIO_EXIST 119, 122

OS_PRIO_INVALID 571

OS_PRIO_SELF 128, 131, 135, 137, 140, 142

OS_Q 113, 249

OS_Q.c 249

OS_Q_ACCEPT_EN 247, 518

OS_Q_DATA 270

OS_Q_DEL_EN 247, 253, 518

OS_Q_EN 514, 518

OS_Q_FLUSH_EN 247, 518

OS_Q_POST_EN 247, 518

OS_Q_POST_FRONT_EN 247, 518

OS_Q_POST_OPT_EN 247, 518

OS_Q_QUERY_EN 247, 519

OS_Sched() 107, 173–174, 191, 193, 237, 239, 241, 259, 261, 265, 306, 318, 359, 394

OS_SCHED_LOCK_EN 73

OS_SEM_ACCEPT_EN 519

OS_SEM_DATA 176, 178

OS_SEM_DEL_EN 168, 519

OS_SEM_EN 165, 244, 271, 514, 519

OS_SEM_QUERY_EN 519

OS_STACK_GROWTH 120

OS_STAT_MUTEX 191

OS_STAT_RDY 131

OS_STAT_SEM 173

OS_STAT_SUSPEND 131, 140, 142

OS_STK_5 123, 126, 289, 352, 515, 571

OS_STK_DATA 17, 126–128, 572

OS_STK_GROWTH 123–126, 289, 296–297, 382

OS_TaskIdle() 514

OS_TASK.c 117, 120

OS_TASK_CHANGE_PRIO_EN 519

OS_TASK_CREATE_EN 519

OS_TASK_CREATE_EXT 125, 403

OS_TASK_CREATE_EXT_EN 111, 377, 515, 519

OS_TASK_DEL_EN 213, 520

OS_TASK_DEL_IDLE 571

OS_TASK_DEL_REQ 134

OS_TASK_IDLE_STK_SIZE 515

OS_TASK_NOT_EXIST 133, 135, 571

OS_TASK_OPT_SAVE_FP 33, 121, 377, 388, 571

OS_TASK_OPT_STK_CHK 10, 120, 122, 125, 128, 571

OS_TASK_OPT_STK_CLR 10, 120, 122, 125, 571

OS_TASK_QUERY_EN 520

OS_TASK_STAT_EN 29, 99, 111, 315, 515

OS_TASK_STAT_STK_SIZE 515

OS_TASK_SUSPEND_EN 520

OS_TASK_SW() 92-93, 107, 297, 306, 344, 359, 382, 394, 396

OS_TaskIdle() 80, 98, 100-101, 113, 315-316, 318, 348

OS_TaskStat() 99, 101-103, 111, 113, 348, 387, 514

OS_TCB 81, 90, 95, 104-105, 110, 113, 119-120, 123, 126, 131-133, 135, 138, 140, 142, 200, 219, 301, 305-308, 348-349, 359-363, 365, 368, 387-388, 394, 396-399

OS_TCBInit() 85, 88, 120, 123, 128, 301

OS_TICKS_PER_SEC 6, 25, 148-149, 321, 369, 516

OS_TICKS_PER_SECOND 149

OS_TIME_C 145

OS_TIME_DLY_HMSM_EN 145, 520

OS_TIME_DLY_RESUME_EN 145, 520

OS_TIME_GET_SET_EN 145, 520

OSCPURestoreSR() 344

OSCPUUsage 99, 103, 515, 570

OSCtxSw() 95, 289, 297, 306, 317-322, 359, 361, 363, 391, 394, 396, 399

OSCtxSwCtr 8

OSEventWaitListInit() 184

OSFlagAccept() 199, 224, 407, 516, 576

OSFlagCreate() 199, 203-204, 210, 217, 409, 576

OSFlagDel() 199, 204, 206-207, 410, 516, 576

OSFlagFlags 200

OSFlagNodeFlagGrp 202

OSFlagNodeFlags 202

OSFlagNodeNext 201

OSFlagNodePrev 201

OSFlagNodeTCB 201

OSFlagNodeWaitType 202

OSFlagPend 207

OSFlagPend() 80, 97, 199, 201-202, 210-212, 221, 224, 412, 576

OSFlagPost() 105, 199, 207, 215, 217-218, 362, 397, 414, 576

OSFlagQuery() 199, 227, 416, 516, 576

OSFlagType 200

OSFlagWaitList 200

OSFPInit() 385-387, 392, 401

OSFPPartPtr 387

OSFPRestore() 391, 393, 401-402

OSFPSave() 383, 387-388, 391, 400-401

OSIdleCtr 98, 100-101, 103, 515

OSIdleCtrMax 101, 103, 515

OSIdleCtrRun 103, 515

OSInit() 4, 100, 108, 111-113, 119, 122, 159, 275, 286, 297, 307, 315, 357, 364, 392, 417, 521, 570

OSIntHookBegin() 289, 297, 304, 323, 356, 383, 392, 513

OSIntHookEnd() 289, 298, 304, 324, 357, 383-384, 392, 513

OSIntCtxSw() 107, 289, 309, 319-321, 325, 362-363, 366, 390-391, 396-399

OSIntEnter() 104-107, 308, 362, 365, 368, 397, 418, 521, 570

OSIntExit() 64, 104-107, 175, 239, 261, 297, 309, 321, 362, 366, 369, 396, 398, 420, 521, 570

OSIntExit() 107

OSIntNesting 104-105, 107, 308, 362, 365, 368, 397-398, 570

OSLockNesting 96-97, 105, 107, 132, 570

OSMboxAccept() 229, 231, 236, 241-242, 421, 521, 577

OSMboxCreate() 160, 229-232, 236, 422, 521, 577

OSMboxDel() 230-232, 234-235, 423, 521, 577

OSMboxPend() 19, 80, 97, 229-231, 235-237, 244, 425, 521, 577

OSMboxPost() 105, 229-231, 237, 239, 244, 362, 397, 427, 517-518, 521, 577

OSMboxPostOpt() 229-231, 238-241, 362, 397, 429, 517-518, 521, 577

OSMboxQuery() 229-231, 242, 244, 431, 521, 577-578

OSMemCreate() 276-279, 433, 521, 581

OSMemFreeList 275

OSMemGet() 277, 279, 285-286, 435, 521, 581

OSMemPut() 277, 280-281, 437, 521, 581




- OSMemQuery() 277, 282–283, 439, 517, 521, 581

- OSMutexAccept() 182, 184, 194–195, 441, 517, 522, 575

- OSMutexCreate() 160, 181–184, 190, 193, 197, 443, 522, 575

- OSMutexDel() 182, 184–185, 187, 445, 518, 522, 575

- OSMutexPend() 80, 97, 181–182, 184, 188–191, 193, 447, 522, 575

- OSMutexPost() 182, 184, 191, 193, 449, 522, 575

- OSMutexQuery() 182, 184, 195, 197, 451, 518, 522, 575

- OSPrioCur 115, 361, 363, 396, 399

- OSPrioHighRdy 115, 361, 363, 396, 399

- OSQAccept() 247–248, 258, 265–266, 453, 518, 522, 579

- OSQCreate() 160, 247, 249, 251–253, 454, 522, 579

- OSQDel() 247–248, 253–256, 455, 518, 522, 579

- OSQFlush() 247–248, 267–268, 457, 518, 522, 579

- OSQPend() 80, 97, 247–248, 256–259, 262, 271, 458, 522, 579

- OSQPost() 106, 247–248, 251, 259–262, 271, 362, 397, 460, 518, 522, 579

- OSQPostFront() 106, 247–248, 250, 261–262, 362, 397, 462, 518, 522, 579

- OSQPostOpt() 247–248, 250–251, 262, 265, 362, 397, 464, 522, 579–580

- OSQQuery() 247–248, 268–270, 466, 519, 522, 579–580

- OSRdyGrp 88, 90, 113, 154

- OSRdyTbl 90

- OSRunning 115, 120, 123, 305, 570

- OSSchedLock() 73, 96–97, 468, 521, 570

- OSSchedUnlock() 52, 73, 96–98, 469, 521, 570

- OSSemAccept() 165–167, 172, 175–176, 470, 519, 522, 574

- OSSemCreate() 4, 160, 165–168, 172, 174, 176, 471, 522, 574

- OSSemDel() 165–168, 472, 519, 522, 574

- OSSemPend() 9, 53, 80, 97, 165–167, 171–173, 200, 286, 474, 522, 574

- OSSemPost() 9, 53, 106, 165–167, 173–175, 476, 522, 574

- OSSemQuery() 165–167, 176, 178, 478, 519, 522, 574

- OSStart() 5, 79, 97, 99–100, 108, 114–115, 120, 123, 151, 286, 305–307, 315, 357, 364, 393, 480, 521, 570

- OSStartHighRdy() 114–115, 289, 305–310, 315–316, 318–319, 321, 326, 357–359, 390–391, 393

- OSStatInit() 99

- OSStatInit() 7, 99–101, 103, 481, 516, 521, 570

- OSStatRdy 101, 103, 515

- OSTaskStkInit 347

- OSTaskChangePrio() 79, 136–138, 482, 519, 522, 571

- OSTaskCreate() 4, 6, 13, 79, 100, 118–120, 124, 134, 298, 300–301, 346, 349, 351, 353, 357, 384, 388, 483, 519, 522, 571

- OSTaskCreateExt() 10, 13–15, 20, 23, 29, 33, 79, 100, 118–126, 128, 134, 298, 300–301, 346, 348–349, 351, 353, 357, 377, 384, 388, 391, 487, 515, 519, 522, 571

- OSTaskCreateHook() 289, 297, 301, 327, 355, 383–384, 387–388, 401, 513, 523

- OSTaskCtr 115, 120, 123, 570

- OSTaskDel() 79, 129, 131–132, 134, 390, 493, 520, 522, 571

- OSTaskDelHook() 132, 289, 297, 302, 328, 355, 383–384, 390, 513, 523

- OSTaskDelReq() 132–135, 495, 522, 571

- OSTaskIdle() 99, 111, 297

- OSTaskIdleHook() 98, 289, 297, 303, 316–317, 329, 356, 383, 391, 513

- OSTaskQuery() 142–143, 497, 520, 522, 571–572

- OSTaskResume() 131, 139, 141–142, 362, 499, 520, 522, 571

- OSTaskStat() 29, 297, 515–516

- OSTaskStatHook() 20, 29, 103, 289, 297, 302, 330, 356, 383, 392, 513, 515, 523

- OSTaskStkChk() 10, 13, 16–17, 125–128, 352, 500, 520, 522, 571–572

- OSTaskStkInit() 119–120, 122–123, 289, 297–301, 305–306, 308, 315–317, 331, 346–348, 383–385

- OSTaskStkInit_FPE_x86() 13–15, 348–353

- OSTaskSuspend() 97–98, 110, 139–140, 142, 502, 520, 522, 571

- OSTaskSwHook() 20, 28-29, 289, 297, 302, 305, 307, 310, 333, 355, 358-361, 363, 383-384, 390-391, 396, 398-399, 401-402, 513, 523

- OSTCBBitX 572

- OSTCBBitY 572

- OSTCBCur 29, 93-95, 115, 306, 360-361, 363, 394, 396, 398-399, 570

- OSTCBDelReq 572

- OSTCBDly 110, 572

- OSTCBEventPtr 138, 572

- OSTCBExtPtr 301, 572

- OSTCBFlagNode 572

- OSTCBFlagsRdy 572

- OSTCBHighRdy 29, 93, 95, 115, 305, 361-363, 394, 396, 398-399, 570

- OSTCBId 572

- OSTCBInitHook() 289, 298, 303, 334, 357, 383, 393, 513

- OSTCBList 110, 113, 132

- OSTCBMsg 572

- OSTCBNext 572

- OSTCBOpt 572

- OSTCBPrev 572

- OSTCBPrio 572

- OSTCBStat 142, 572

- OSTCBStkBottom 572

- OSTCBStkPtr 94-95, 572

- OSTCBStkSize 572

- OSTCBX 572

- OSTCBY 572

- OSTickDOSCtr 365, 383

- OSTickISR() 111, 289, 307, 319, 321, 335, 364-369, 399

- OSTime 151

- OSTimeDly() 9, 16, 25, 75, 80, 97, 145-149, 245-246, 270, 294, 318-319, 370, 504, 515, 523, 573

- OSTimeDlyHMSM() 8, 16, 80, 97, 145, 148-150, 505, 516, 520, 523, 573

- OSTimeDlyResume() 145-146, 148, 150-151, 362, 507, 520, 523, 573

- OSTimeGet() 145, 151, 508, 520, 523, 573

- OSTimeSet() 145, 151, 509, 520, 523, 573

- OSTimeTick() xxii, 80, 108-110, 145-146, 163, 173, 191, 237, 259, 309, 321, 362, 366, 369, 510, 516, 523, 573

- OSTimeTickHook() 110, 289, 297, 303, 336, 356, 383, 392, 513, 523

- OSVersion() 116, 512, 521, 570

## P

- 分区
  - 使用 283-284

- 分区 275-276, 279-280, 285

- PC 服务
  - 参见第 18 章

- PC_C 399

- PC_DispChar() 533

- PC_DispClrCol() 534

- PC_DispClrRow() 535

- PC_DispClrScr() 536

- PC_DispStr() 6, 537

- PC_DOSReturn() 5, 8, 539

- PC_DOSSaveReturn() 4, 6, 364, 399, 540

- PC_ElapsedInit() 13, 541

- PC_ElapsedStart() 13, 16, 29, 542

- PC_ElapsedStop() 13, 16, 28, 544

- PC_GetDateTime() 20, 545

- PC_GetKey() 8, 546

- PC_SetTickRate() 6, 369, 547

- PC_VectGet() 548

- PC_VectSet() 4, 6, 364, 549

- Pinault, Nicolas 310

- PIP 179, 181, 184, 190, 193, 197

- 移植 74
  - 参见第 13 章
  - 测试 310-321
  - 至 Intel 80X86
    - 参见第 14 章
    - 参见第 15 章

- 抢占式多任务 xviii, xxi-xxii

- 优先级 88

- 优先级 45, 47, 49
  - 分配 48
  - 动态 45
  - 硬 48
  - 继承 47
  - 中断控制器 365
  - 反转 45-47
  - 静态 45
  - 任务 45, 48

- 优先级继承优先级
  - 参见 PIP

## Q

- 时间片 45

- 队列 xv–xvi, xxiii, xxv, 22, 26, 131, 138, 151, 154, 159, 204, 518–519, 569
  - 参见第 11 章
  - 与数据结构 249
  - 作为计数信号量 271–272
  - 常量 247
  - 创建 251–253
  - 删除 253–256
  - 刷新 267–268
  - 获取消息 265–266
  - 管理 579–580
  - 读取模拟输入 270
  - 发送消息 259, 261–265
  - 状态 268–270
  - 等待消息 256–259

## R

- 速率单调调度 (RMS) 48

- 就绪 37

- 就绪列表 xxiv, 88–89, 132, 138
  - 移除 90

- 就绪运行 41–42, 44, 64

- 实时 xvii–xviii, xxi–xxii, 35, 37, 39, 48–49, 71
  - 截止期限 49
  - 内核 71
  - 类型摘要 71–72

- 实时操作系统 (RTOS) 71
  - 开发 71
  - 维护 71
  - 抢占式 71

- 可重入 xxiii, 43, 289, 345
  - 代码 339, 377
  - 函数 43–44

- 寄存器 xxv, 93, 305, 337, 347, 359, 396
  - 代码段 339
  - CPU xxii, 93, 95, 104, 106–107, 287, 305, 308–309, 396
    - 浮点 120, 384
    - 通用 94
    - 处理器 287, 300
    - 保存值 93
    - 堆栈段 339

- 会合 58

- 需求
  - 硬 48
  - 软 48

- 资源 37
  - 共享 37

- 响应 36

- 返回
  - 代码 120, 123
  - 来自中断 41

- 版税 71

- RS-232C 54–55

- RTCA DO-178B xv, xxiii

- RTOS 364, 399

- 运行 37

- 运行时 154

## S

- 安全关键系统 xv, xxiii

- 调度器 40, 120, 132, 138, 140, 142
  - 禁用 51–52
  - 启用 51–52
  - 锁定 51, 96
  - 轮询 45
  - 任务 90
  - 时间片 45
  - 解锁 51, 96–97

- 信号量 xv, xxiii, xxv, 4, 9, 52–58, 71, 131–132, 138, 151, 154–155, 159, 165, 172, 176–178, 204, 285, 519, 569
  - 接受操作 62
  - 二进制 xvi, xxv, 4, 52–53
  - 缓冲区管理 55
  - 常量 165
  - 计数 xvi, 52, 56
  - 创建操作
    - 参见 信号量 初始化操作
  - 创建 166–168
  - 删除 168–171
  - 封装 54
  - 获取 (非阻塞) 175–176
  - 隐藏 54
  - 初始化操作 52
  - 管理 165–178, 574
  - 参见第 7 章
  - 互斥 517
  - 参见 互斥量
  - 挂起操作 62
  - 参见 信号量 等待操作
  - 发送操作 62
  - 参见 信号量 信号操作
  - 信号操作 52
  - 信号 173
  - 状态 176–178
  - 等待操作 52
  - 等待 171–173

- 服务 73

- set_processor_psw() 77

- 共享资源 37, 48, 52

- 硅软件 71

- sin() 33

- 正弦 31

- sizeof() 352

- 源代码 xvii–xviii, xxi–xxii

- 堆栈 xxii, 122, 347
  - 检查 15, 125–128
  - 碎片化 124
  - 帧 310, 358–359, 361, 364, 384, 395, 397
  - 增长 17, 119, 123, 127, 344
  - 硬件 287
  - 信息 128
  - 初始化 299, 389
  - 归一化 353
  - 指针 xxii, 127, 310, 362
  - 要求 70
  - 大小 xxii, 10, 12, 14, 125, 129
  - 空间 4, 10, 123, 126, 128
  - 静态 123
  - 任务 123, 396
  - 用法 10, 71

- 状态转换 79

- 静态优先级 45

- 统计任务 4–5, 22, 29
  - 初始化 99–101

- 状态
  - 寄存器 342
  - 字 348

- stk_size 120

- strcpy() 23, 43

- swap() 43–44

- 切换 68

- 同步 57
  - 联合 59
  - 分离 59

- 系统时间 151
  - 获取 151
  - 设置 151

## T

- 任务 2, 21, 37, 39, 41, 45–46, 48, 52–53, 57, 60, 73, 78, 124
  - 应用 114
  - 更改优先级 118
  - 通信 60
  - 上下文 94
  - 控制块
    - 另请参阅 OS_TCB
  - 创建 xxiv, 99, 118, 120–123, 126
  - 延迟 69
  - 延迟 68–69, 146, 148–150
  - 删除 xxiv, 79, 118, 129, 131–133
  - 获取信息 142–143
  - 高优先级 44, 110
  - 标识符 14
  - 空闲 xxiv, 2, 4–5, 21–22, 29, 31, 98, 119, 135, 140, 142
  - 信息 118
  - 中断 132
  - 低优先级 44
  - 设置为就绪运行 88





- 管理 xxiii, 117–143, 519, 569, 571–572
- 互斥量 182
- 优先级 xxiv, 3, 45, 48–49, 58, 64, 69, 80, 106, 122, 126
  - 更改 136–139
  - 就绪列表 89–90
  - 移除 90
  - 可运行 113
- 响应 43, 72
- 恢复 xxiv, 95, 118, 141–142, 150–151
- 调度 xxiv, 73
- 栈 12–13, 16, 104, 119, 123, 359, 396
- 状态 79
  - ISR 运行中 80
  - 任务休眠 79
  - 任务就绪 79
  - 任务运行中 80
  - 任务等待 80
- 静态 140
- 统计 4–5, 22, 29, 98–99, 102
- 挂起 xxiv, 118, 138–141
- 切换 39
- 同步 58
- 等待 58
- 任务休眠 79
- 任务就绪 79
- 任务运行中 80
- 任务等待 80
- TASK_STK_SIZE 12
- TASK_USER_DATA 22
- TaskCk() 20, 26
- tasks_waiting 187
- TaskStart() 4–8, 13–14, 23–25, 32, 99–101
- TaskStartCreateTasks() 7, 15, 25, 32–33
- TaskStartDisp() 8
- TaskStartDispInit() 6–7, 15
- TCB xxiv, 20, 23, 29, 81, 190–191, 193, 201, 213, 237, 259
- TEST.C 311, 314, 316–318
- TEST.LNK 34
- TEST.MAK 34
- 测试并设置 51
- 测试
  - 通过/不通过 316–318
  - TestTask() 318–319, 321
- 阈值 284
- 时钟滴答
  - DOS 6
  - 初始化 108
  - 中断 111, 321
  - ISR 108
  - 速率 6, 383
  - 另请参阅 时钟滴答
- 时间
  - 常量 145
  - 关键工作 110
  - 延迟 108
  - 管理 xxiii, 145, 520, 569, 573
    - 另请参阅 第5章
  - 测量
    - 已用时间 531
    - 时间片 45
    - 源 108
    - 超时 108, 154
  - 时序图 68
- T0 实用程序 583–584
- TRAP 306
- TxMbox 19
- 类型定义 292

### U

- uC/OS-II.H 88, 120, 126–127, 154–155, 176, 242, 514
- 单向会合 57–58

### V

- 变量
  - 局部 107
  - 向量 4
    - CPU 105
- VECTORS.C 311
- VGA 显示器 526–527

### W

- 等待列表 156
- 等待 37
- 网站
  - uC/OS-II xxvi
  - Borland 1
  - Micrium 567
- while 79

### Z

- Zilog Z-80 132, 297

## 嵌入式系统编程

独家经审计的专注于嵌入式设计的杂志

嵌入式系统编程杂志为嵌入式行业提供了超过13年的宝贵信息。我们的订阅者每月都能享受关于微控制器、嵌入式微处理器、DSP和SoC开发的高质量实用文章。

![](img/48effe1f78ef38c2e815fdb3029fd137_644_0.png)

自1988年以来的行业杂志。

# 您自己的嵌入式图书馆 - 全部光盘在一张光盘上！

# 主菜单

欢迎使用嵌入式系统编程CD-ROM图书馆，其中包含文章、专栏、源代码和2002年购买指南。

- 过刊
- 源代码
- 2002年购买指南
- embedded.com/columns
- 搜索 帮助 退出

# 嵌入式系统编程CD-ROM 7.0版包括：

# 过刊

1995年至2001年《嵌入式系统编程》杂志的过刊，包括Jack Ganssle、Dan Saks、Niall Murphy、Jack Crenshaw及其他嵌入式行业专业人士撰写的特稿、新闻、社论和专栏。

# 源代码

您可以直接复制到设计中的宝贵源代码，涵盖从杂志档案中收集的多种不同类型的嵌入式编程。

# 可搜索的档案

全文可搜索——在几秒钟内找到您要查找的存档文章或产品列表！

# 2002年购买指南

完整的2002年购买指南，包含超过1500种系统工程工具、调试器、嵌入式互联网软件包、微控制器、编译器、库等的详细列表！

# embedded.com 赠品

首次在CD-ROM上提供：以前仅在我们的网站embedded.com上发布的专栏！

# 年末折扣！

仅需49.95美元即可获得您的CD-ROM 7.0版（节省40美元或44%），时间为2002年11月18日至12月20日，网址www.embedded.com/cdrom.htm

# 获取提供实用、可靠和有益的C/C++编程信息的资源

# 仅19.95美元即可获取12期

唯一一年专门出版12期C/C++主题的来源，例如：

- 算法
- 调试
- 图形
- Windows
- 面向对象编程
- 嵌入式系统
- 软件工具
- 以及更多

![](img/48effe1f78ef38c2e815fdb3029fd137_646_0.png)

# 实用

C/C++用户期刊每月将先进理论转化为可工作的代码。每篇文章都讨论专业C/C++程序员关心的问题。

# 可靠

C/C++用户期刊始终如一，提供一期又一期充满您所需的先进实用信息的专题。每期都带来该领域最广受认可的专家撰写的常规专栏。

# 有用

C/C++用户期刊为您提供当下可用的工具和技术——这些工具将使您更高效，并使您的程序更可靠、更有用。

# 立即致电获取免费期刊！

C/C++用户期刊
面向专业开发者的高级解决方案
邮政信箱52582
博尔德，科罗拉多州 80322-2582

www.cuj.com/sub/
折扣密钥代码：2CAQ

（美国境外订单必须预付款。加拿大/墨西哥：1年 - 46美元。北美以外：65美元美元资金）

# 为什么严肃的嵌入式开发者阅读Dr. Dobb's期刊？

![](img/48effe1f78ef38c2e815fdb3029fd137_647_0.png)

值格栅静态分析

实时调试与无线

![](img/48effe1f78ef38c2e815fdb3029fd137_647_1.png)

短消息服务

可嵌入的HTTP服务器

![](img/48effe1f78ef38c2e815fdb3029fd137_647_2.png)

微控制器与Cordic方法

分析计算

![](img/48effe1f78ef38c2e815fdb3029fd137_647_3.png)

使用Windows NT Embedded

JDSL

- 对所有平台和所有语言（嵌入式和原生）的客观报道
- 语言实现的评估

![](img/48effe1f78ef38c2e815fdb3029fd137_647_4.png)

用于仪器控制和监测的XML

可分组的安全性

![](img/48effe1f78ef38c2e815fdb3029fd137_647_5.png)

实时仿真协议

自动化流媒体视频

- 深度文章
- 新兴和先进技术
- 对当今严肃程序员所面临问题的360度视角

![](img/48effe1f78ef38c2e815fdb3029fd137_647_6.png)

实时系统模块设计指南

Java和WABA工具包

![](img/48effe1f78ef38c2e815fdb3029fd137_647_7.png)

无线网络与Berkeley DB

实时音乐合成与嵌入式应用

- 发人深省的专栏
- 硬件、软件及其交汇处！

![](img/48effe1f78ef38c2e815fdb3029fd137_647_8.png)

考察Windows CE 3.0实时功能

使用优先级队列平衡网络负载

![](img/48effe1f78ef38c2e815fdb3029fd137_647_9.png)

嵌入式系统跳板

移动电话编程

![](img/48effe1f78ef38c2e815fdb3029fd137_647_10.png)

嵌入式Visual Basic的ActiveX控件

Palm OS内存泄漏检测

在每一期中，严肃的开发者都依赖Dr. Dobb's期刊，因为它为创建独特而强大的软件程序的工作提供了相关、有趣且有帮助的环境。

如果您的工作需要了解新兴或先进的软件技术和工具，无论语言或平台，嵌入式或原生，您都需要将Dr. Dobb's期刊加入您的工具箱。

要使用您的特殊嵌入式费率在线订阅，请访问：www.ddj.com/sub/ 并输入代码：2DCK

## 嵌入式系统固件揭秘
by Ed Sutter

![](img/48effe1f78ef38c2e815fdb3029fd137_648_0.png)

探索从冷启动到网络启动的固件开发。您将实现CPU到外设接口、闪存驱动程序、闪存文件系统、TFTP客户端/服务器以及嵌入式平台的强大命令行界面。包含21种处理器的交叉编译工具集和可扩展固件开发平台的源代码。附带CD-ROM，366页，ISBN 1-57820-099-7，49.95美元

![](img/48effe1f78ef38c2e815fdb3029fd137_648_1.png)

## 嵌入式系统设计：过程、工具和技术导论
by Arnold S. Berger

从零开始开发嵌入式系统！本入门书教授了在标准软件开发人员和电气工程师课程中未涵盖的该环境中编写软件的专业方面。它追溯了软件和硬件方法论及两者的整合。236页，ISBN 1-57820-073-3，34.95美元





## 精简版 TCP/IP
嵌入式系统 Web 服务器
第二版
作者：Jeremy Bentham

借助这本 TCP/IP 网络实践指南，实现动态 Web 编程技术。您将获得用于简单 TCP/IP 协议栈的源代码和完全可用的实用程序，该协议栈高效且适用于嵌入式应用。本版展示了将 Web 服务器移植到 PIC16F877 芯片以及通过以太网连接的方法。包含运行在 Microchip PICDEM.net 演示板上的演示移植。随书附带 CD-ROM，559 页，ISBN 1-57820-108-X，59.95 美元

![](img/48effe1f78ef38c2e815fdb3029fd137_649_0.png)

![](img/48effe1f78ef38c2e815fdb3029fd137_649_1.png)

## C/C++ 中的实用状态图
嵌入式系统量子编程
作者：Miro Samek

秉承极限编程（eXtreme programming）的精神，作者的量子编程是一种轻量级方法，允许程序员直接从 UML 状态图快速手写可运行的 C 和 C++ 实时系统。您将获得一本包含逐步说明和面向状态框架完整源代码的“食谱”书。随书附带 CD-ROM，388 页，ISBN 1-57820-110-1，44.95 美元

## 嵌入式系统构建模块
第二版
C 语言中完整且可直接使用的模块
作者：Jean J. Labrosse

![](img/48effe1f78ef38c2e815fdb3029fd137_650_0.png)

您将获得微控制器理论 *和* 可用于创建基本嵌入式系统功能的功能代码模块。采用作者提供的实时系统模块的实践练习演示了嵌入式系统和实时内核特有的关键概念。第二版新增了一章关于 PC 服务的内容。

精装，随书附带 CD-ROM，615 页，ISBN 0-87930-604-1，69.95 美元

美国和加拿大境内免运费，来自 www.cmpbooks.com

## CD-ROM 上有什么？

MicroC/OS-II 第二版的配套 CD-ROM 包含 μC/OS-II 的所有源代码，以及用于在实模式下运行的 Intel 80x86 处理器和大模型的移植版本。该代码在运行 Microsoft Windows 2000 的 PC 上开发和执行，因此假设您拥有运行 Microsoft Windows 95、98、NT、2000 或 XP 的计算机系统，处理器为 80x86、奔腾级或 AMD 处理器。您的系统应至少有 10MB 的可用磁盘空间来安装 μC/OS-II 及其源文件。示例在这些环境下的 DOS 兼容窗口中运行。开发使用的是 Borland International C/C++ 编译器 v4.51。尽管 μC/OS-II 是在 PC 上开发和测试的，但它实际上面向嵌入式系统，并可轻松移植到多种不同的处理器架构。

CD-ROM 包含一个名为 uCOSV252.EXE 的自解压可执行文件以及所有文件，因此您可以在不在计算机上安装任何内容的情况下浏览 CD。

有关安装或 CD 上特定文件和目录的更多信息，请参阅附录 F。

## MicroC/OS-II 第二版

CMP Books
CMP Media LLC
books@cmp.com
www.cmpbooks.com

版权所有 2002
CMP Media LLC
ISBN 1-57820-103-9

CMP Books

![](img/48effe1f78ef38c2e815fdb3029fd137_654_0.png)

> "如果您目前不使用 RTOS，请阅读本书，深入了解这些强大工具能为您的代码带来什么。如果您正在考虑商业产品，请阅读本书，了解一些权衡取舍，并体会在操作系统中会发生什么。"
> 
> — Jack Ganssle，顾问、教师和作家

MicroC/OS-II 是一种高度可移植、可烧录到 ROM、可扩展、抢先式实时多任务内核（RTOS），适用于微处理器和微控制器，其性能可与商业可用内核相媲美，在某些情况下甚至超越商业内核。MicroC/OS-II 用 ANSI C 编写以实现最大可移植性，已移植到 40 多种从 8 位到 64 位 CPU 的不同处理器架构。自 1992 年以来，MicroC/OS 已被全球成千上万的开发者用于从相机到航空电子等各种应用。该 RTOS 可认证用于安全关键型系统，已被证明足够强健、可靠和安全，您可以在自己的应用中使用。

本书描述了 MicroC/OS-II 的设计与实现，并教授多任务实时系统的基础知识。您将了解内核结构、调度、上下文切换、任务与时间管理、任务间通信与同步、动态内存分配等内容。本书中的代码描述已完全重写，以便更易于遵循。系统服务的介绍已从一章显著扩展到六章，其中两章涉及新服务：互斥信号量（mutexes）和事件标志。移植指南已完全修订，并包含如何测试移植的技巧。最后，附录材料已添加编码规范和快速参考图表。

配套 CD-ROM 包含 MicroC/OS-II 的所有源代码，以及用于在实模式下运行的 Intel 80x86 处理器和大模型的移植版本。只需几分钟，您就能在基于 Windows 的 PC 上测试 MicroC/OS-II 的部分功能。

Jean J. Labrosse 拥有电气工程硕士学位，并从事嵌入式系统设计多年。他也是《嵌入式系统构建模块：C 语言中完整且可直接使用的模块》的作者。Labrosse 是嵌入式系统会议的常客讲师，并且是该会议咨询委员会的成员。

