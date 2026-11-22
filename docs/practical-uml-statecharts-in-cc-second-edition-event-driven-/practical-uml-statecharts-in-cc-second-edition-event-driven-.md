# C/C++ UML 状态图实用指南（第2版）：嵌入式系统的事件驱动编程





2024 年由 Internet Archive 数字化






## 前言

To create a usable piece of software, you have to fight for every fix, every feature, every little accommodation that will get one more person up the curve. There are no shortcuts. Luck is involved, but you don't win by being lucky, it happens because you fought for every inch.
—Dave Winer

要创造一款可用的软件，你必须为每一个修复、每一个功能、每一个能帮助更多人爬升学习曲线的小小妥协而奋斗。没有捷径。运气有所参与，但你并非靠运气获胜，而是因为你为每一寸进展而战。
—Dave Winer

For many years, I had been looking for a book or a magazine article that would describe a truly practical way of coding modern state machines (UML¹ statecharts) in a mainstream programming language such as C or C++. I have never found such a technique.

多年来，我一直在寻找一本书或一篇杂志文章，能够描述一种在 C 或 C++ 等主流编程语言中编写现代状态机（UML¹ 状态图）的真正实用方法。我从未找到过这样的技术。

¹ UML stands for Unified Modeling Language and is the trademark of Object Management Group.

¹ UML 是 Unified Modeling Language（统一建模语言）的缩写，是对象管理组（Object Management Group）的商标。

In 2002, I wrote Practical Statecharts in C/C++: Quantum Programming for Embedded Systems (PSiCC), which was the first book to provide what had been missing thus far: a compact, efficient, and highly maintainable implementation of UML state machines in C and C++ with full support for hierarchical nesting of states. PSiCC was also the first book to offer complete C and C++ source code of a generic, state machine-based, real-time application framework for embedded systems.

2002 年，我撰写了《C/C++ 实用状态图：嵌入式系统的量子编程》（PSiCC），这是第一本提供迄今所缺内容的书籍：一种在 C 和 C++ 中实现 UML 状态机的紧凑、高效且易于维护的方法，并完全支持状态的层级嵌套。PSiCC 也是第一本提供面向嵌入式系统的通用、基于状态机的实时应用框架完整 C 和 C++ 源代码的书籍。

To my delight, PSiCC continues to be one of the most popular books about statecharts and event-driven programming for embedded systems. Within a year of its publication, PSiCC was translated into Chinese, and a year later into Korean. I've received and answered literally thousands of e-mails from readers who successfully used the published code in consumer, medical, industrial, wireless, networking, research, defense, robotics, automotive, space exploration, and many other applications worldwide. In 2003 I started to speak about the subject matter at the Embedded Systems Conferences on both U.S. coasts. I also began to consult to companies. All this gave me additional numerous opportunities to find out firsthand how engineers actually use the published design techniques in a wide range of application areas.

令我欣喜的是，PSiCC 至今仍是关于嵌入式系统状态图和事件驱动编程最受欢迎的书籍之一。在出版一年内，PSiCC 就被翻译成中文，一年后又翻译成韩文。我收到并回复了成千上万封读者电子邮件，他们成功地在全球的消费电子、医疗、工业、无线、网络、科研、国防、机器人、汽车、太空探索以及许多其他应用领域中使用了公开的代码。2003 年，我开始在美国东西海岸的嵌入式系统会议上就该主题发表演讲。我还开始为公司提供咨询。所有这些让我有了更多机会，亲身了解工程师们在广泛的应用领域中实际如何使用这些公开的设计技术。

What you're holding in your hands is the second edition of PSiCC. It is the direct result of the plentiful feedback I've received as well as five years of the “massive parallel testing” and scrutiny that has occurred in the trenches.

你手中拿着的是 PSiCC 的第二版。这是我收到大量反馈以及五年来在一线进行的“大规模并行测试”和审查的直接结果。

### What's New in the Second Edition?

### 第二版有哪些新内容？

As promised in the first edition of PSiCC, I continued to advance the code and refine the design techniques. This completely revised second edition incorporates these advancements as well the numerous lessons learned from readers.

正如在 PSiCC 第一版中所承诺的，我继续推进代码并改进设计技术。这本经过全面修订的第二版融入了这些进步，以及从读者那里学到的众多经验教训。

### New Code

### 新代码

First of all, this book presents an entirely new version of the software, which is now called Quantum Platform (QP) and includes the hierarchical event processor (QEP) and the real-time framework (QF) as well as two new components. QP underwent several quantum leaps of improvement since the first publication six years ago. The enhancements introduced since the first edition of PSiCC are too numerous to list here, but the general areas of improvements include greater efficiency and testability and better portability across different processors, compilers, and operating systems. The two new QP components are the lightweight, preemptive, real-time kernel (QK) described in Chapter 10 and the software-tracing instrumentation (QS) covered in Chapter 11. Finally, I’m quite excited about the entirely new, ultralight, reduced-feature version of QP called QP-nano that scales the approach down to the lowest-end 8- and 16-bit MCUs. I describe QP-nano in Chapter 12.

首先，本书介绍了一个全新的软件版本，现在称为量子平台（Quantum Platform, QP），它包括分层事件处理器（QEP）和实时框架（QF）以及两个新组件。自六年前首次出版以来，QP 经历了多次量子飞跃式的改进。自 PSiCC 第一版以来引入的改进太多，无法在此一一列举，但总体改进领域包括更高的效率和可测试性，以及在不同处理器、编译器和操作系统之间更好的可移植性。两个新的 QP 组件是第 10 章中描述的轻量级、抢占式实时内核（QK）和第 11 章中介绍的软件跟踪仪器（QS）。最后，我对全新的、超轻量级、精简功能的 QP 版本 QP-nano 感到非常兴奋，它将该方法缩减到最低端的 8 位和 16 位 MCU。我在第 12 章中介绍了 QP-nano。

### Open Source and Dual Licensing

### 开源与双重许可

In 2004, I decided to release the entire QP code as open source under the terms of the GNU General Public License (GPL) version 2, as published by the Free Software Foundation. Independent of the open-source licensing, the QP source code is also available under the terms of traditional commercial licenses, which expressly supersede the GPL and are specifically designed for users interested in retaining the proprietary status of their applications based on QP. This increasingly popular strategy of combining open source with commercial licensing, called dual licensing, is explained in more detail in Appendix A.

2004 年，我决定根据自由软件基金会发布的 GNU 通用公共许可证（GPL）第 2 版的条款，将整个 QP 代码作为开源软件发布。与开源许可无关，QP 源代码也可根据传统商业许可的条款获得，这些许可明确取代 GPL，专门为希望保留基于 QP 的应用程序专有状态的用户设计。这种将开源与商业许可相结合的日益流行的策略，称为双重许可，在附录 A 中有更详细的说明。

### C as the Primary Language of Exposition

### C 作为主要阐述语言

Most of the code samples in the first edition of PSiCC pertained to the C++ implementation. However, as I found out in the field, many embedded software developers come from a hardware background (mostly EE) and are often unnecessarily intimidated by C++.

PSiCC 第一版中的大部分代码示例涉及 C++ 实现。然而，正如我在实践中发现的那样，许多嵌入式软件开发人员来自硬件背景（主要是电气工程），并且常常不必要地畏惧 C++。

In this edition, I decided to exactly reverse the roles of C and C++. As before, the companion Website contains the complete source code for both C and C++ versions. But now, most of the code examples in the text refer to the C version, and the C++ code is discussed only when the differences between it and the C implementation become nontrivial and important.

在本版中，我决定完全颠倒 C 和 C++ 的角色。与之前一样，配套网站包含 C 和 C++ 两个版本的完整源代码。但现在，文本中的大部分代码示例都引用 C 版本，只有当 C++ 与 C 实现之间的差异变得非平凡且重要时，才会讨论 C++ 代码。

As far as the C source code is concerned, I no longer use the C++ object-oriented extension that I've applied and documented in the first edition. The code is still compatible with C++, but the C++ macros are not used.

就 C 源代码而言，我不再使用我在第一版中应用和记录的 C++ 面向对象扩展。代码仍然与 C++ 兼容，但不再使用 C++ 宏。

### More Examples

### 更多示例

Compared to the first edition, this book presents more examples of event-driven systems and the examples are more complete. I made a significant effort to come up with examples that are not utterly trivial yet don't obscure the general principles in too many details. I also chose examples that don't require any specific domain knowledge, so I don't need to waste space and your attention explaining the problem specification.

与第一版相比，本书介绍了更多事件驱动系统的示例，并且示例更加完整。我花了很大精力设计那些既不完全琐碎又不会用过多细节掩盖一般原理的示例。我还选择了不需要任何特定领域知识的示例，因此我不需要浪费空间和你的注意力来解释问题规格说明。

### Preemptive Multitasking Support

### 抢占式多任务支持

An event-driven infrastructure such as QP can work with a variety of concurrency mechanisms, from a simple "superloop" to fully preemptive, priority-based multitasking. The previous version of QP supported the simple nonpreemptive scheduling natively but required an external RTOS to provide preemptive multitasking, if such capability was required.

像 QP 这样的事件驱动基础设施可以与各种并发机制配合使用，从简单的“超级循环”到完全抢占式、基于优先级的多任务。QP 的早期版本原生支持简单的非抢占式调度，但如果需要抢占式多任务功能，则需要外部 RTOS 来提供。

In Chapter 10, I describe the new real-time kernel (QK) component that provides deterministic, fully preemptive, priority-based multitasking to QP. QK is a very special, super-simple, run-to-completion, single-stack kernel that perfectly matches the universally assumed run-to-completion semantics required for state machine execution.

在第 10 章中，我介绍了新的实时内核（QK）组件，它为 QP 提供确定性的、完全抢占式的、基于优先级的多任务。QK 是一种非常特殊、超级简单、运行至完成的单栈内核，完美匹配状态机执行所需的普遍假设的运行至完成语义。

### Testing Support

### 测试支持

A running application built of concurrently executing state machines is a highly structured affair where all important system interactions funnel through the event-driven framework that ties all the state machines together. By instrumenting just this tiny "funnel" code, you can gain unprecedented insight into the live system. In fact, the software trace data from an instrumented event-driven framework can tell you much more about the application than any traditional real-time operating system (RTOS) because the framework "knows" so much more about the application.

由并发执行的状态机构成的运行中的应用程序是一个高度结构化的系统，所有重要的系统交互都通过将所有状态机连接在一起的事件驱动框架汇聚。通过对这小段“漏斗”代码进行仪器化，你可以获得对实时系统前所未有的洞察。事实上，经过仪器化的事件驱动框架产生的软件跟踪数据可以告诉你关于应用程序的比任何传统实时操作系统（RTOS）多得多的信息，因为框架“了解”关于应用程序的更多内容。

Chapter 11 describes the new QS ("spy") component that provides a comprehensive software-tracing instrumentation to the QP event-driven platform. The trace data produced by the QS component allows you to perform a live analysis of your running real-time embedded system with minimal target system resources and without stopping or significantly slowing down the code. Among other things, you can reconstruct complete sequence diagrams and detailed, timestamped state machine activities for all active objects in the system. You can monitor all event exchanges, event queues, event pools, time events (timers), and preemptions and context switches. You can also use QS to add your own instrumentation to the application-level code.

第 11 章介绍了新的 QS（“间谍”）组件，它为 QP 事件驱动平台提供全面的软件跟踪仪器。QS 组件生成的跟踪数据允许你以最小的目标系统资源，在不停止或显著减慢代码的情况下，对运行中的实时嵌入式系统进行实时分析。其中，你可以重建系统中所有活动对象的完整序列图和详细的带时间戳的状态机活动。你可以监控所有事件交换、事件队列、事件池、时间事件（定时器）以及抢占和上下文切换。你还可以使用 QS 将自己的仪器添加到应用程序级代码中。

### Ultra-Lightweight QP-nano Version

### 超轻量级 QP-nano 版本

The event-driven approach with state machines scales down better than any conventional real-time kernel or RTOS. To address really small embedded systems, a reduced QP version called QP-nano implements a subset of features supported in QP/C or QP/C++. QP-nano has been specifically designed to enable event-driven programming with hierarchical state machines on low-end 8- and 16-bit microcontrollers (MCUs), such as AVR, MSP430, 8051, PICmicro, 68HC(S)08, M16C, and many others. Typically, QP-nano requires around 1-2KB of ROM and just a few bytes of RAM per state machine. I describe QP-nano in Chapter 12.

与状态机结合的事件驱动方法比任何传统实时内核或 RTOS 都能更好地缩减规模。为了应对非常小的嵌入式系统，一个名为 QP-nano 的精简 QP 版本实现了 QP/C 或 QP/C++ 支持的功能子集。QP-nano 专门设计用于在低端 8 位和 16 位微控制器（MCU）上实现带有分层状态机的事件驱动编程，例如 AVR、MSP430、8051、PICmicro、68HC(S)08、M16C 以及许多其他 MCU。通常，QP-nano 每个状态机只需要大约 1-2KB 的 ROM 和几个字节的 RAM。我在第 12 章中介绍了 QP-nano。

### Removed Quantum Metaphor

### 移除量子隐喻

In the first edition of PSiCC, I proposed a quantum-mechanical metaphor as a way of thinking about the event-driven software systems. Though I still believe that this

在 PSiCC 第一版中，我提出了一种量子力学隐喻，作为思考事件驱动软件系统的一种方式。尽管我仍然相信这个



analogy is remarkably accurate, it hasn't particularly caught on with readers, even though providing such a metaphor is one of the key practices of eXtreme Programming (XP) and other agile methods.

Respecting readers' feedback, I decided to remove the quantum metaphor from this edition. For historical reasons, the word quantum still appears in the names of the software components, and the prefix Q is consistently used in the code for type and function names to clearly distinguish the QP code from other code, but you don't need to read anything into these names.

## What You Need to Use QP

Most of the code supplied with this book is highly portable C or C++, independent of any particular CPU, operating system, or compiler. However, to focus the discussion I provide executable examples that run in a DOS console under any variant of Windows. I've chosen the legacy 16-bit DOS as a demonstration platform because it allows programming a standard x86-based PC at the bare-metal level. Without leaving your desktop, you can work with interrupts, directly manipulate CPU registers, and directly access the I/O space. No other modern 32-bit development environment for the standard PC allows this much so easily.

The additional advantage of the legacy DOS platform is the availability of mature and free tools. To that end, I have compiled the examples with the legacy Borland Turbo C++ 1.01 toolset, which is available for a free download from Borland.

To demonstrate modern embedded systems programming with QP, I also provide examples for the inexpensive ARM Cortex-M3-based Stellaris EV-LM3S811 evaluation kit from Luminary Micro. The Cortex-M3 examples use the exact same source code as the DOS counterparts and differ only in the board support package (BSP). The Cortex-M3 examples require the 32KB-limited KickStart edition of the IAR EWARM toolset, which is included in the Stellaris kit and is also available for a free download from IAR.

Finally, some examples in this book run on Linux as well as any other POSIX-compliant operating system such as BSD, QNX, Mac OS X, or Solaris. You can also build the Linux examples on Windows under Cygwin.

2 At the time of this writing, the EK-LM3S811 kit was available for $49 (www.luminarymicro.com).

The companion Website to this book at www.quantum-leaps.com/psicc2 provides the links for downloading all the tools used in the book, as well as other resources. The Website also contains links to dozens of QP ports to various CPUs, operating systems, and compilers. Keep checking this Website; new ports are added frequently.

## Intended Audience

This book is intended for the following software developers interested in event-driven programming and modern state machines:

- Embedded programmers and consultants will find a complete, ready-to-use, event-driven infrastructure to develop applications. The book describes both state machine coding strategies and, equally important, a compatible real-time framework for executing concurrent state machines. These two elements are synergistically complementary, and one cannot reach its full potential without the other.
- Embedded developers looking for a real-time kernel or RTOS will find that the QP event-driven platform can do everything one might expect from an RTOS and that, in fact, QP actually contains a fully preemptive real-time kernel as well as a simple cooperative scheduler.
- Designers of ultra low-power systems, such as wireless sensor networks, will find how to scale down the event-driven, state machine-based approach to fit the tiniest MCUs. The ultra-light QP-nano version (Chapter 12) combines a hierarchical event processor, a real-time framework, and either a cooperative or a fully preemptive kernel in just 1–2KB of ROM.
- On the opposite end of the complexity spectrum, designers of very large-scale, massively parallel server applications will find that the event-driven approach combined with hierarchical state machines scales up easily and is ideal for managing very large numbers of stateful components, such as client sessions. As it turns out, the “embedded” design philosophy of QP provides the critical per-component efficiency both in time and space.
- The open-source community will find that QP complements other open-source software, such as Linux or BSD. The QP port to Linux (and more generally to POSIX-compliant operating systems) is described in Chapter 8.
- GUI developers and computer game programmers using C or C++ will find that QP very nicely complements GUIs libraries. QP provides the high-level “screen logic” based on hierarchical state machines, whereas the GUI libraries handle low-level widgets and rendering of the images on the screen.
- System architects might find in QP a lightweight alternative to heavyweight design automation tools.
- Users of design automation tools will gain deeper understanding of the inner workings of their tools. The glimpse “under the hood” will help them use the tools more efficiently and with greater confidence.

Due to the code-centric approach, this book will primarily appeal to software developers tasked with creating actual, working code, as opposed to just modeling. Many books about UML already do a good job of describing model-driven analysis and design as well as related issues, such as software development processes and modeling tools.

This book does not provide yet another CASE tool. Instead, this book is about practical, manual coding techniques for hierarchical state machines and about combining state machines into robust event-driven systems by means of a real-time framework.

To benefit from the book, you should be reasonably proficient in C or C++ and have a general understanding of computer architectures. I am not assuming that you have prior knowledge of UML state machines, and I introduce the underlying concepts in a crash course in Chapter 2. I also introduce the basic real-time concepts of multitasking, mutual exclusion, and blocking in Chapter 6.

## The Companion Websites

This book has a companion Website at www.quantum-leaps.com/psicc2 that contains the following information:

- Source code downloads for QP/C, QP/C++, and QP-nano
- All QP ports and examples described in the book
- Reference manuals for QP/C, QP/C++, and QP-nano in HTML and CHM file formats
- Links for downloading compilers and other tools used in the book
- Selected reviews and reader feedback
- Errata

Additionally, the Quantum Leaps Website at www.quantum-leaps.com has been supporting the QP user community since the publication of the first edition of PSICC in 2002. This Website offers the following resources:

- Latest QP downloads
- QP ports and development kits
- Programmer manuals
- Application notes
- Resources and goodies such as Visio stencils for drawing UML diagrams, design patterns, links to related books and articles, and more
- Commercial licensing and technical support information
- Consulting and training in the technology
- News and events
- Discussion forum
- Newsletter
- Blog
- Links to related Websites
- And more

Finally, QP is also present on SourceForge.net—the world's largest repository of open source code and applications. The QP project is located at https://sourceforge.net/projects/qpc/.

## Acknowledgments

First and foremost, I'd like to thank my wonderful family for the unfading support over the years of creating the software and the two editions of this book.

I would also like to thank the team at Elsevier, which includes Rachel Roumeliotis and Heather Scherer, and John (Jay) Donahue.

Finally, I'm grateful to all the software developers who contacted me with thought-provoking questions, bug reports, and countless suggestions for improvements in the code and documentation. As a rule, a software system only gets better if it is used and scrutinized by many people in many different real-life projects.





## Introduction

几乎所有计算机系统（尤其是嵌入式系统）都是事件驱动的，这意味着它们会持续等待某些外部或内部事件的发生，例如时钟滴答、数据包到达、按钮按下或鼠标单击。识别到事件后，此类系统会通过执行相应的计算来做出反应，这些计算可能包括操作硬件或生成触发其他内部软件组件的“软”事件。（这就是为什么事件驱动系统也被称为响应式系统。）事件处理完成后，软件会重新回到等待下一个事件的状态。

你无疑已经习惯了基本的顺序控制，其中程序在其执行路径的各个位置通过主动轮询事件或被动在信号量或其他此类操作系统机制上阻塞来等待事件。尽管这种编程事件驱动系统的方法在许多情况下是可行的，但当存在多个可能的事件源且你无法预测其到达时间和顺序，并且及时处理事件很重要时，它效果就不太好。问题在于，当顺序程序正在等待一种事件时，它不执行任何其他工作，也无法响应其他事件。

显然，我们需要一种能够响应大量可能事件的程序结构，这些事件中的任何一个都可能在不可预测的时间和不可预测的顺序中到达。尽管这个问题在家用电器、手机、工业控制器、医疗设备等嵌入式系统中非常常见，但在现代桌面计算机中也同样常见。想想使用 Web 浏览器、字处理器或电子表格。这些程序中的大多数都具有现代图形用户界面（GUI），它显然能够处理多个事件。所有现代 GUI 系统的开发者以及许多嵌入式应用都采用了一种共同的程序结构，该结构优雅地解决了及时处理许多异步事件的问题。这种程序结构通常称为事件驱动编程。

## Inversion of Control

事件驱动编程需要与传统顺序程序（如“超级循环”或传统 RTOS 中的任务）截然不同的思维方式。大多数现代事件驱动系统都按照好莱坞原则进行结构设计，该原则的意思是“别打电话给我们，我们会打电话给你。”因此，事件驱动程序在等待事件时不处于控制状态；事实上，它甚至不处于活动状态。只有在事件到达后，程序才会被调用来处理事件，然后它会迅速再次放弃控制权。这种安排使得事件驱动系统能够并行等待许多事件，因此系统始终能响应其需要处理的所有事件。

这种方案有三个重要后果。首先，它意味着事件驱动系统自然地分为实际处理事件的应用程序，以及等待事件并将其分发给应用程序的监督性事件驱动基础设施。其次，控制权位于事件驱动基础设施中，因此从应用程序的角度来看，与传统顺序程序相比，控制权是反转的。第三，事件驱动应用程序在处理每个事件后必须返回控制权，因此执行上下文无法像顺序程序那样保存在基于栈的变量和程序计数器中。相反，事件驱动应用程序变成了状态机，或者更确切地说是一组协作的状态机，它们在静态变量中从一个事件保存上下文到下一个事件。

## The Importance of the Event-Driven Framework

控制反转（在所有事件驱动系统中都非常典型）使得事件驱动基础设施具有应用程序框架而非工具包的所有定义特征。当你使用工具包（如传统操作系统或 RTOS）时，你会编写应用程序的主体并调用你想要重用的工具包代码。当你使用框架时，你会重用主体并编写它调用的代码。

另一个重要观点是，如果你想将多个事件驱动状态机组合成系统，事件驱动框架实际上是必需的。执行并发状态机确实需要的不仅仅是“仅仅”一个 API，例如传统 RTOS。

状态机需要一个基础设施（框架），至少为每个状态机提供运行至完成（RTC）执行上下文、事件队列和基于事件的定时服务。这确实是关键点。状态机不能在真空中运行，没有事件驱动框架它们实际上也不实用。

## Active Object Computing Model

本书将分解事件驱动系统的两种最有效技术结合起来：层次状态机和事件驱动框架。这两个元素的组合称为 *主动对象计算模型*。*主动对象*一词来自 UML，表示一个自主对象，它通过事件异步地与其他主动对象交互。UML 进一步提出了 UML 状态图的变体，用于建模事件驱动主动对象的行为。

在本书中，主动对象是通过名为 QF 的事件驱动框架实现的，QF 是 QP 事件驱动平台的主要组件。QF 框架有序地执行主动对象，并处理主动对象内部线程安全事件交换和处理的所有细节。QF 通过对事件进行排队并按顺序（一次一个）将其分发给主动对象的内部状态机，来保证状态机执行的普遍假定的 RTC 语义。

层次状态机与事件驱动框架相结合的基本概念并不新鲜。事实上，它们至少在过去二十年中已被广泛使用。当今市场上几乎所有商业上成功的设计自动化工具都基于层次状态机（状态图），并在内部集成了类似于 QF 的事件驱动实时框架的变体。

## The Code-Centric Approach

本书所采用的方法是 *以代码为中心*、极简主义和低级别的。这种描述并非贬义；它只是意味着你将学习如何将层次状态机和主动对象直接映射到 C 或 C++ 源代码，而无需大型工具。这里的问题不是工具——问题在于理解。

现代设计自动化工具确实功能强大，但并非适合所有人。对于许多开发者来说，工具根本无法发挥其应有的作用并被弃用。对于这类开发者，本书所介绍的以代码为中心的方法可以为重量级工具提供一个轻量级的替代方案。

不过，最重要的是，没有任何工具可以取代概念理解。例如，确定在非平凡状态转换中哪些退出和入口动作按什么顺序触发，这不是你应该通过运行状态机的工具支持动画来发现的。答案应该来自你对底层状态机实现（在第 3 章和第 4 章中讨论）的理解。即使你后来决定使用设计自动化工具，即使该特定工具使用的状态图实现技术与本书讨论的不同，你也会因为对低级基本机制的理解，而能够更自信、更高效地应用这些概念。

尽管来自现有用户的压力很大，但我坚持保持 QP 事件驱动平台的精简，只直接实现臃肿的 UML 规范中的基本元素，并将精美功能作为设计模式来支持。保持核心实现小而简单具有实际好处。程序员可以快速学习和部署 QP，无需在工具和培训方面进行大量投资。他们可以轻松地将框架的源代码调整和定制到特定情况，包括资源受限严重的嵌入式系统。他们可以理解，并且确实经常使用，所有提供的功能。

## Focus on Real-Life Problems

你不能仅仅将状态机和事件驱动框架视为一组功能，因为有些功能孤立起来毫无意义。只有当你思考设计而非仅仅是编码时，才能有效地使用这些强大的概念。要以这种方式理解状态机，你必须理解事件驱动编程的一般问题。

本书讨论事件驱动编程问题、它们为什么是问题，以及状态机和主动对象计算模型如何提供帮助。因此，我大多数章节都从本章将解决的编程问题开始。这样，我希望能逐步引导你达到这样一个地步：层次状态机和事件驱动框架成为解决问题的一种更自然的方式，而非传统方法，例如用于编码有状态行为的深度嵌套 IF 和 ELSE，或通过传统 RTOS 的信号量或事件标志传递事件。





## 面向对象

尽管我将 C 作为主要编程语言，但我也广泛使用面向对象设计原则。与几乎所有应用程序框架一样，QP 使用封装（类）和单继承的基本概念，作为定制、特化和扩展框架以适应特定应用程序的主要机制。如果这些概念对你来说是新的，尤其是在 C 中，请不要担心。在 C 语言级别，封装和继承变成了简单的编程惯用法，我将在第 1 章中介绍。我特意避免在 C 版本中使用多态，因为在 C 中实现后期绑定稍微复杂一些。当然，C++ 版本直接使用类和继承，QP/C++ 应用程序可以使用多态。

## 更多乐趣

当你开始使用本书中描述的技术时，你的问题将会改变。你将不再为 15 层复杂的 if-else 语句而苦恼，也将不再为信号量或其他此类低级 RTOS 机制而担忧。相反，你将开始以更高的抽象层次思考状态机、事件和主动对象。在体验过这次飞跃后，你会发现，就像我一样，编程可以更有趣。你将永远不想回到“意大利面条”代码或原始 RTOS。

## 如何联系我

如果您对本书、代码或一般的事件驱动编程有任何意见或疑问，我很乐意收到您的来信。请发送电子邮件至 miro@quantum-leaps.com。

![](img/7492738fd56bd2632c3f3134e0cf0873_34_0.png)

> "这可能不是一个完美的轮子，但它是最先进的轮子。"

www.CartoonStock.com

# 第一部分 UML 状态机

状态机是指定和实现必须及时响应传入事件的事件驱动系统的最著名形式化方法。先进的 UML 状态机代表了状态机理论和表示法的当前最先进水平。

本书第一部分展示了在事件驱动应用程序中使用 UML 状态机的实用方法，帮助你生成行为清晰、高效且易于维护的软件，而不是创建充斥着复杂 IF 和 ELSE 的“意大利面条”代码。第 1 章基于一个可运行的示例介绍了该方法的概述。

第 2 章介绍状态机概念和 UML 表示法。第 3 章展示编码状态机的标准技术，第 4 章描述通用分层事件处理器。第一部分在第 5 章结束，该章介绍了五种状态设计模式的微型目录。你将了解到，UML 状态机是一种强大的设计方法，即使没有复杂的代码合成工具，你也可以使用它。

## 开始使用 UML 状态机和事件驱动编程

> 采用一种方法并尝试是常识。如果失败，坦率地承认并尝试另一种。但最重要的是，尝试点什么。
> —富兰克林·D·罗斯福

本章介绍了一个完全使用 UML 状态机和事件驱动范式实现的示例项目。示例应用程序是一款交互式“飞行射击”类游戏，我决定尽早将其纳入本书，以便你可以尽快开始（字面意义上）与代码一起玩耍。本章的目的是在一个真实的、非平凡的程序中展示该方法的基本要素，但不陷入细节、规则和例外中。此时，我并不试图做到完整甚至精确，尽管本书中的此示例以及所有其他示例旨在展示良好的设计和推荐的编码风格。我不假设你了解 UML 状态机、UML 表示法或事件驱动编程。我将根据需要简要介绍概念，或将你引导至本书后续章节以获取更多详细信息。

示例“飞行射击”游戏基于 Luminary Micro 提供的 Stellaris EV-LM3S811 评估套件源代码中附带的 Quickstart 应用程序 [Luminary 06]。我试图让“飞行射击”示例的行为与原始 Luminary Micro Quickstart 应用程序非常相似，以便你可以直接将事件驱动方法与针对基本相同问题规范的传统解决方案进行比较。

### 1.1 安装随附代码

本书的配套网站 www.quantum-leaps.com/psicc2 包含自解压存档，其中包含 QP 事件驱动平台的完整源代码以及本书中描述的所有可执行示例；以及文档、开发工具、资源等。你可以将存档解压到任何目录。你选择的安装目录将今后被称为 QP 根目录 <QP>。

注意
尽管在文本中我主要集中于 C 实现，但配套网站还包含 C 中几乎每个元素的等效 C++ 版本。C++ 代码的组织方式与相应的 C 代码的目录树完全相同，只是你需要查看 <qp>\<qpcpp>\... 目录分支。

具体到“飞行射击”示例，配套代码包含游戏的两个版本。我提供了一个适用于标准 Windows 个人电脑的 DOS 版本（参见图 1.1），因此你不需要任何特殊的嵌入式板子来玩游戏和实验代码。

注意
我选择了传统的 16 位 DOS 平台，因为它允许在裸机级别编程标准个人电脑。无需离开桌面，你可以使用中断、直接操作 CPU 寄存器并直接访问 I/O 空间。没有其他现代 32 位标准个人电脑开发环境能如此轻松地实现这一点。运行 DOS（或任何 Windows 变体中的 DOS 控制台）的无处不在的个人电脑，是在商品 80x86 硬件上模拟嵌入式软件开发的最接近方式。此外，你可以使用免费、成熟的工具，例如 Borland C/C++ 编译器。

我还为基于 ARM Cortex-M3 的廉价 Stellaris EV-LM3S811 评估套件提供了一个嵌入式版本（参见图 1.2）。PC 版本和 Cortex-M3 版本对所有应用程序组件使用完全相同的源代码，仅在板级支持包 (BSP) 上有所不同。

### 1.2 开始游戏

以下关于“飞行射击”游戏的描述具有双重目的：既解释如何玩游戏，又作为本章后期设计和实现软件的问题规范。为了实现这两个目标，我需要相当详细，请包涵。

你在游戏中的目标是驾驶一艘飞船穿越布满地雷的无尽水平隧道。与隧道或地雷的任何碰撞都会摧毁飞船。你可以在 PC 上使用上箭头键和下箭头键（参见图 1.1）或通过 EV-LM3S811 板上的电位计轮（参见图 1.2）上下移动飞船。你也可以通过在 PC 上按空格键或在 EV-LM3S811 板上按用户按钮来发射导弹，以摧毁隧道中的地雷。得分通过生存（每秒 30 分）和摧毁地雷来累积。游戏只持续一艘飞船。

游戏以演示模式开始，隧道墙壁以正常速度从右向左滚动，屏幕中间闪烁着“按钮”文本。你需要生成“发射导弹”事件才能开始游戏（在 PC 上按空格键或在 EV-LM3S811 板上按用户按钮）。

你一次只能有一枚导弹在飞行，因此在导弹已经飞行时尝试发射导弹没有效果。用导弹击中隧道墙壁不会得分，但摧毁地雷可以获得额外分数。

游戏有两种行为不同的地雷。在原始 Luminary Quickstart 应用程序中，两种地雷的行为相同，但我想展示状态机如何优雅地处理行为不同的地雷。

地雷类型 1 很小，但可以通过导弹击中其任何像素来摧毁。摧毁一个类型 1 地雷可获得 25 分。地雷类型 2 更大，但更棘手，因为导弹只能通过击中其中心来摧毁它，而不能击中任何“触手”。当然，飞船对整个地雷都有脆弱性。摧毁一个类型 2 地雷可获得 45 分。

当你撞毁飞船时，无论是撞到墙壁还是地雷，游戏都会结束并显示闪烁的“游戏结束”文本以及你的最终得分。闪烁 5 秒后，


"Game Over"屏幕会切换回演示屏幕，游戏在那里等待重新开始。

此外，该应用程序包含一个屏幕保护程序，因为原始EV-LM3S811开发板的OLED显示屏具有与CRT类似的烧屏特性。屏幕保护程序仅在演示模式下经过20秒且未启动游戏后才会激活（即，屏幕保护程序在游戏过程中永远不会出现）。屏幕保护程序是一种简单的随机像素类型，而不是原始Luminary Quikstart应用程序中使用的“生命游戏”算法。我决定简化实现的这一方面，因为更复杂的像素混合算法并没有带来任何新的或有趣的行为。

运行屏幕保护程序一分钟后，显示屏会变为空白，屏幕上只显示一个随机像素。同样，这与原始Quikstart应用程序略有不同，后者会使屏幕变空白并开始闪烁用户LED。我更改了此行为，因为我为用户LED有更好的用途（可视化空闲循环的活动）。

![](img/7492738fd56bd2632c3f3134e0cf0873_39_0.png)

图 1.1: 在Windows XP的DOS窗口中运行的“Fly 'n' Shoot”游戏。

![](img/7492738fd56bd2632c3f3134e0cf0873_40_0.png)

图 1.2: 在Stellaris EV-LM3S811评估板上运行的“Fly 'n' Shoot”游戏。

### 1.2.1 运行DOS版本

DOS版本的“Fly 'n' Shoot”示例代码（C语言）位于<qpc>\qpc\examples\80x86\dos\tcpp1011\game\目录中，其中<qpc>代表你选择安装随附软件的安装目录。

提供了编译后的可执行文件，因此你可以通过双击位于目录<qpc>\qpc\examples\80x86\dos\tcpp1011\game\dbg中的可执行文件game.exe，在任何基于Windows的PC上运行游戏。你看到的第一个屏幕是游戏在演示模式下运行，显示屏中间闪烁着文本“Push Button”。在显示屏顶部，你会看到应用程序识别的按键图例。你需要按空格键开始游戏。按Esc键可以干净地退出应用程序。

如果你在Microsoft Windows的窗口中运行“Fly 'n' Shoot”，游戏中的动画效果可能会显得有点跳跃，尤其是与同款游戏的Stellaris版本相比。你可以通过按住Alt键然后按Enter键切换到全屏模式，从而使应用程序运行得更加流畅。你可以通过相同的Alt-Enter组合键返回窗口模式。

如图1.1所示，DOS版本仅使用标准VGA文本模式来模拟EV-LM3S811开发板的OLED显示屏。DOS屏幕的下半部分被用作80×16字符宽的“像素”矩阵，这比OLED显示屏的96×16像素略少，但仍足以进行游戏。我特意避免在这个早期示例中使用任何更花哨的图形，因为我有更重要的事情要为你做，而不是担心图形编程中无关紧要的复杂性。

我的主要目标是让你轻松理解事件驱动代码并对其进行实验。为此，我选择了传统的Borland Turbo C++ 1.01工具集来构建本示例以及本书中的其他几个示例。尽管Turbo C++ 1.01是一个较旧的编译器，但它足以演示C和C++版本的所有功能。最重要的是，它可以从Borland“博物馆”免费下载，网址为http://bdn.borland.com/article/0,1410,21751,00.html。

该工具集安装非常简单。直接从Borland下载Turbo C++ 1.01文件后，你需要将文件解压到硬盘上。然后运行INSTALL.EXE程序，并按照其提供的安装说明进行操作。

| 注意 |
| :--- |
| 我强烈建议你将Turbo C++ 1.01工具集安装到目录C:\tools\tcpp101中。这样你就可以直接使用提供的项目文件和make脚本。 |

尝试“Fly 'n' Shoot”代码的最简单方法可能是启动Turbo C++ IDE（TC.EXE）并打开提供的项目文件GAME-DBG.PRJ，该文件位于目录<qpc>\qpc\examples\80x86\dos\tcpp101\game中。你可以直接从IDE修改、重新编译、执行和调试程序。但是，你应该避免终止调试器中停止的程序，因为这不会恢复时钟滴答和键盘中断的标准DOS中断向量。你应该始终通过让程序自由运行并按Esc键来干净地退出应用程序。

下一节简要介绍了如何运行游戏的嵌入式版本。如果你对Cortex-M3版本不感兴趣，可以随意跳到第1.3节，我将在那里开始解释应用程序代码。

### 1.2.2 运行Stellaris版本

与运行在80x86处理器古老实模式下的DOS版“Fly 'n' Shoot”形成对比，完全相同的源代码运行在业界最现代的处理器之一：ARM Cortex-M3上。

Stellaris EV-LM3S8811开发板的示例代码位于<qop>/qpc/examples/cortex-m3/vanilla/iar/game-ev-lm3s8811\目录中，其中<qop>代表你选择安装随附软件的根目录。

Stellaris套件的代码已使用随Stellaris EV-LM3S8811套件提供的IAR Embedded Workbench for ARM（IAR EWARM）v. 5.11的32KB限制Kickstart版进行编译。你也可以在填写在线注册后，直接从IAR Systems（www.iar.com）免费下载此软件。

IAR EWARM的安装非常简单，因为该软件自带安装实用程序。你还需要安装集成在EV-LM3S8811开发板上的硬件调试器的USB驱动程序，如Stellaris EV-LM3S8811套件的文档中所述。

| 注意 |
| :--- |
| 我强烈建议你将IAR EWARM工具集安装到目录c:\tools\iar_arm_ks_5.11中。这样你就可以直接使用提供的EWARM工作区文件和make脚本。 |

在将“Fly 'n' Shoot”游戏编程到EV-LM3S8811开发板之前，你可能想先玩一下随EV-LM3S8811套件预编程的原始Quickstart应用程序。

要将“Fly 'n' Shoot”游戏编程到EV-LM3S8811开发板的闪存中，你首先需要使用套件中提供的USB线将EV-LM3S8811开发板连接到PC，并确保电源LED已亮起（见图1.2）。接下来，你需要启动IAR Embedded Workbench并打开位于<qop>/qpc/examples/cortex-m3/vanilla/iar/game-ev-lm3s8811\目录中的工作区文件game-ev-lm3s8811.eww。此时，你的屏幕应该与图1.3所示的屏幕截图类似。

game-ev-lm3s8811项目已设置为使用LMI FTDI调试器，这是集成在EV-LM3S8811开发板上的硬件（见图1.2）。你可以通过项目 | 选项菜单打开“选项”对话框来验证此设置。在“选项”对话框中，你需要在左侧面板中选择调试器类别。顺便检查一下，你也可以通过选择“下载”选项卡来验证Flash加载是否已启用。选中的“使用闪存加载器”复选框意味着IAR提供的Flash加载器应用程序将首先加载到MCU的RAM中，然后该应用程序将使用你的应用程序镜像对Flash进行编程。

要启动Flash编程过程，请选择项目 | 调试菜单，或直接单击工具栏中的调试按钮（见图1.3）。IAR Workbench应该通过显示几秒钟的Flash编程进度条来响应，如图1.3所示。Flash编程完成后，IAR EWARM将切换到IAR C-Spy调试器，程序应停止在main()的入口处。你可以通过单击调试器中的Go按钮开始游戏，也可以关闭调试器并按Reset按钮重置开发板。无论哪种方式，“Fly 'n' Shoot”游戏现在都已永久编程到EV-LM3S811开发板中，并将在每次上电时自动启动。

![](img/7492738fd56bd2632c3f3134e0cf0873_43_0.png)

图 1.3: 使用IAR EWARM IDE将“Fly 'n' Shoot”游戏加载到LM3S811 MCU的闪存中。




IAR Embedded Workbench 环境让你可以非常轻松地试验“Fly ’n’ Shoot”代码。你可以编辑文件并单击按钮（F7）重新编译应用程序。唯一需要注意的是，在安装 IAR 工具集后的第一次，你需要从源代码构建 LM3S8811 MCU 的 Luminary Micro 驱动程序库。你可以通过加载位于目录 <IAR-EWARM>\ARM\examples\Luminary\Stellaris\boards\ek-lm3s811 中的工作区 ek-lm3s811.eww 来完成此操作，其中 <IAR-EWARM> 代表你安装 IAR 工具集的目录名称。在 ek-lm3s811.eww 工作区中，你从 Workspace 面板顶部的下拉列表中选择“driverlib - Debug”项目，然后按 F7 构建库。

### 1.3 main() 函数

或许解释“Fly ’n’ Shoot”应用程序代码的最佳起点是位于文件 main.c 中的 main() 函数。除本章另有说明外，你可以浏览 DOS 版本或 EV-LM3S8811 版本的代码，因为两者的应用程序源代码相同。完整的 main.c 文件如清单 1.1 所示。

> 注意
> 为解释代码清单，我在清单左侧边距的需要关注的行旁放置带括号的数字。然后，我在紧随清单之后的解释部分左侧边距中使用这些标签。偶尔，为了从解释部分以外的文本部分明确引用特定清单中的某一行，我使用完整的引用，即清单编号后跟标签。例如，Listing 1.1.(21) 指的是清单 1.1 中的标签 (21)。

```
Listing 1.1 The file main.c of the “Fly ’n’ Shoot” game application

(1) #include "qp_port.h" /* the QP port */
(2) #include "bsp.h" /* Board Support Package */
(3) #include "game.h" /* this application */

/* Local-scope objects -----------------------------------------------*/
(4) static QEvent const * l_missileQueueSto[2]; /* event queue */
(5) static QEvent const * l_hipriQueueSto[3]; /* event queue */
(6) static QEvent const * l_tunnelQueueSto[GAME_MINES_MAX + 5]; /* event queue */
(7) static ObjectPoolEvt l_smlPoolSto[GAME_MINES_MAX + 8]; /* small-size pool */
(8) static ObjectImageEvt l_medPoolSto[GAME_MINES_MAX + 8]; /* medium-size pool */
(9) static QSubscrList l_subscrSto[MAX_QSUB_SIG]; /* publish-subscribe */
/*..........................................................................*/
void main(int argc, char *argv[]) {
/*** explicitly invoke the active objects' ctors... ***/
(10) Missile_ctor();
(11) Ship_ctor();
(12) Tunnel_ctor();
(13) BSP_init(argc, argv); /* initialize the Board Support Package */
(14) QF_init(); /* initialize the framework and the underlying RT kernel */
/* initialize the event pools... */
(15) QF_poolInit(l_smlPoolSto, sizeof(l_smlPoolSto), sizeof(l_smlPoolSto[0]));
(16) QF_poolInit(l_medPoolSto, sizeof(l_medPoolSto), sizeof(l_medPoolSto[0]));
(17) QF_psInit(l_subscrSto, Q_DIM(l_subscrSto)); /* init publish-subscribe */
/* start the active objects... */
(18) QActive_start(AO_Missile, /* global pointer to the Missile active object */
1, /* priority */
l_missileQueueSto, Q_DIM(l_missileQueueSto), /* evt queue */
(void *)0, 0, /* no per-thread storage */
(QEvent *)0); /* no initialization event */
(19) QActive_start(AO_Ship, /* global pointer to the Ship active object */
2, /* priority */
l_shipQueueSto, Q_DIM(l_shipQueueSto), /* evt queue */
(void *)0, 0, /* no per-thread storage */
(QEvent *)0); /* no initialization event */
(20) QActive_start(AO_Tunnel, /* global pointer to the Tunnel active object */
3, /* priority */
l_tunnelQueueSto, Q_DIM(l_tunnelQueueSto), /* evt queue */
(void *)0, 0, /* no per-thread storage */
(QEvent *)0); /* no initialization event */
(21) QF_run(); /* run the QF application */
}
```

- (1) “Fly 'n' Shoot” 游戏是使用 QP 事件驱动平台实现的应用程序示例。每个使用 QP 的应用程序 C 文件都必须包含 qp_port.h 头文件。此头文件包含 QP 针对给定处理器、操作系统和编译器的特定适配，这称为 *移植层*。每个 QP 移植层位于单独的目录中，C 编译器通过提供给编译器的包含搜索路径（通常通过 `-I` 编译器选项）找到正确的 qp_port.h 头文件。这样，我无需更改应用程序源代码即可为不同的处理器或编译器重新编译它。我只需指示编译器在不同的 QP 移植层目录中查找 `qp_port.h` 头文件。例如，DOS 版本从目录 `<qp>/qp\ports\80x86\dos\tcppl01\` 包含 `qp_port.h` 头文件，而 EV-LM3S811 版本则从目录 `<qp>\qp\ports\cortex-m3\vanilla\iar\` 包含。

- (2) `bsp.h` 头文件包含对板级支持包的接口，并位于应用程序目录中。

- (3) `game.h` 头文件包含应用程序各组件之间共享的事件和其他设施的声明。我将在即将到来的第 1.7 节中讨论此头文件。此头文件位于应用程序目录中。

QP 事件驱动平台是一组组件的集合，例如，QEP 事件处理器根据 UML 语义执行状态机，而 QF 实时框架实现主动对象计算模型。QF 中的主动对象是封装的状态机（每个都带有一个事件队列、一个独立的任务上下文和一个唯一优先级），它们通过发送和接收事件异步地相互通信，而 QF 处理所有线程安全的事件交换和排队细节。在主动对象内部，事件由 QEP 事件处理器按运行至完成（RTC）方式顺序处理，这意味着处理下一个事件之前，必须先完成对一个事件的处理。（另请参见第 6 章第 6.3.3 节。）

- (4-6) 应用程序必须为应用程序中使用的所有主动对象提供事件队列的存储。这里的存储是在编译时通过不可变（`const`）事件指针的静态分配数组提供的，因为 QF 事件队列仅保存事件指针，而不保存事件本身。事件表示为在 `qp_port.h` 头文件中声明的 `QEvent` 结构体的实例。每个主动对象的事件队列可以有不同的大小，你需要根据对应用程序的了解来决定此大小。事件队列在第 6 章和第 7 章中讨论。

- (7,8) 应用程序还必须为框架用于快速且确定性动态分配事件的事件池提供存储。每个事件池只能提供固定大小的内存块。为了避免为小事件使用过大的块而浪费内存，QF 框架可以管理最多三个不同块大小的事件池（用于小、中、大事件）。“Fly ‘n’ Shoot” 应用程序仅使用三个可能事件池中的两个（小池和中池）。

QF 实时框架支持两种事件传递机制：向主动对象发布事件的简单直接方式，以及更高级的发布-订阅机制，该机制将事件生产者与消费者解耦。在发布-订阅机制中，主动对象通过框架订阅事件。事件生产者将事件发布到框架。在每次发布请求后，框架将事件传递给所有已订阅该事件类型的主动对象。发布-订阅的一个明显含义是，框架必须存储订阅者信息，同时必须能够处理任何给定事件类型的多个订阅者。事件传递机制在第 6 章和第 7 章中描述。

- (9) “Fly ‘n’ Shoot” 应用程序使用 QF 支持的发布-订阅事件传递机制，因此它需要为订阅者列表提供存储。订阅者列表记住哪些主动对象订阅了哪些事件。订阅者数据库的大小取决于已发布事件的数量（在 game.h 头文件中由 MAX_PUB_SIG 常量指定）以及系统中允许的主动对象的最大数量（由 QF 配置参数 QF_MAX_ACTIVE 决定）。

- (10-12) 这些函数执行系统中主动对象的早期初始化。它们扮演静态“构造函数”的角色，在 C 语言中需要显式调用。（C++ 在进入 main() 之前会隐式调用此类静态构造函数。）

- (13) 函数 BSP_init() 初始化开发板，并在 bsp.c 文件中定义。

- (14) 函数 QF_init() 初始化 QF 组件和底层 RTOS/内核（如果使用此类软件）。你需要在调用任何 QF 服务之前调用 QF_init()。

- (15,16) 函数 QF_poolInit() 初始化事件池。此函数的参数是指向事件池存储的指针、该存储的大小，



此池的块大小。您最多可以调用此函数三次，以初始化最多三个事件池。随后对 QF_poolInit() 的调用必须按块大小递增顺序进行。例如，必须先初始化小块大小池，然后再初始化中块大小池。

- (17) 函数 QF_poolInit() 初始化 QF 的发布-订阅事件传递机制。此函数的参数是订阅者列表数组的指针和该数组的维度。

实用宏 Q_DIM(a) 提供一维数组 a[] 的维度，计算方式为 sizeof(a)/sizeof(a[0])，是一个编译时常量。使用此宏简化了代码，因为它允许我消除许多否则需要为各种数组维度提供的 #define 常量。我可以直接在数组定义中硬编码维度，这是我指定它的唯一位置。然后，每当我在代码中需要此维度时，我都使用宏 Q_DIM()。

- (18-20) 函数 QActive_start() 告诉 QF 框架开始将活动对象作为应用程序的一部分进行管理。该函数采用以下参数：指向活动对象结构的指针、活动对象的优先级、指向其事件队列的指针、该队列的维度（长度），以及我在第 7 章中解释的另外三个参数（此时它们不相关）。QF 中的活动对象优先级从 1 到 QF_MAX_ACTIVE 编号（包含两端），其中较高的优先级数字表示活动对象的紧迫性更高。常量 QF_MAX_ACTIVE 定义在 QF 端口头文件 qf_port.h 中，目前不能超过 63。

我喜欢将每个活动对象的代码和数据严格封装在其自己的 C 文件中。例如，活动对象 Ship 的所有代码和数据都封装在文件 ship.c 中，其外部接口由函数 Ship_ctor() 和指针 AO_Ship 组成。

- (21) 此时，您已向框架提供了管理应用程序所需的所有存储和信息。您必须做的最后一件事是调用函数 QF_run() 将控制权交给框架。

调用 QF_run() 后，框架完全控制。框架通过调用您的代码来执行应用程序，而不是反过来。函数 QF_run() 永远不会将控制权返回给 main()。在 DOS 版本的 "Fly 'n' Shoot" 游戏中，您可以通过按 Esc 键终止应用程序，在这种情况下 QF_run() 退出到 DOS 但不退出到 main()。在嵌入式系统（例如 Stellaris 板）中，QF_run() 永远运行或直到断电，以先发生者为准。

**注意**

为获得最佳跨平台可移植性，源代码始终使用 UNIX 行尾约定（行仅以 LF 终止，即 0xA 字符）。此约定似乎适用于所有 C/C++ 编译器和交叉编译器，包括旧式 DOS 时代的工具。相比之下，DOS/Windows 行尾约定（行以 CR,LF 或 0xD,0xA 字符对终止）已知在类 UNIX 平台上会引起问题，尤其是在多行预处理器宏中。

## 1.4 “Fly ’n’ Shoot” 游戏的设计

为进一步解释“Fly 'n' Shoot”应用程序，我需要上升到设计层面。此时，我需要解释应用程序是如何分解为活动对象的，以及这些对象如何交换事件以共同提供“Fly 'n' Shoot”游戏的功能。

一般来说，将问题分解为活动对象并非易事。与任何分解一样，您的目标是在活动对象组件之间实现尽可能松散的耦合（理想情况下不共享任何资源），并且您还致力于最大限度地减少通信，即交换事件的频率和大小。

在“Fly 'n' Shoot”游戏的情况下，我需要首先识别所有具有反应性行为（即具有状态机）的对象。我应用了识别对象的最简单面向对象技术，即选取问题规范中频繁使用的名词。从第 1.2 节，我识别出了 Ship、Missile、Mines 和 Tunnel。然而，系统中的每个状态机都不一定需要是活动对象（具有独立的任务上下文、事件队列和唯一优先级），当需要性能或空间时，合并它们是一个有效的选择。作为这一想法的示例，我最终将 Mines 合并到了 Tunnel 活动对象中，同时将 Mines 保留为 Tunnel 活动对象的独立状态机组件。通过这样做，我应用了第 5 章中描述的“正交组件”设计模式。

事件驱动应用程序设计的下一步是将职责和资源分配给识别出的活动对象。避免资源共享的一般设计策略是将每个资源封装在专用活动对象内部，并让该对象为应用程序的其余部分管理该资源。这样，应用程序的其余部分不是直接共享资源，而是通过事件共享专用活动对象。

因此，例如，我决定让 Tunnel 活动对象负责显示。其他活动对象和状态机组件，例如 Ship、Missile 和 Mines，不会直接在显示器上绘图，而是向 Tunnel 对象发送事件，请求在显示器提供的 (x, y) 坐标处渲染 Ship、Missile 或 Mine 位图。

在了解活动对象的职责和资源分配后，我可以继续制定对象之间的各种事件交换场景。或许，有助于此阶段思考过程的最佳工具是 UML 序列图，例如图 1.4 中所示的图表。这个特定的序列图显示了“Fly 'n' Shoot”游戏中最常见的事件交换场景（主要用例，如果您愿意的话）。紧随图表之后的说明部分阐明了有趣的要点。

注意
像图 1.4 这样的 UML 序列图有两个维度。水平排列的框表示参与场景的各种对象，而粗边框表示活动对象。与 UML 中通常一样，对象名称带有下划线。时间沿着从对象向下延伸的垂直虚线向页面下方流动。事件表示为从发送对象发出并终止于接收对象的水平箭头。可选地，实例线周围的细矩形表示控制焦点。

注意
为解释图表，我在图表的有趣元素处放置括号中的数字。然后，我将这些标签用于紧随图表之后的说明部分左侧边距中。偶尔，为了从说明部分以外的文本部分明确引用特定图表中的特定元素，我使用完整的引用，即图号后跟标签。例如，图 1.4(12) 指图 1.4 中的元素 (12)。

![](img/7492738fd56bd2632c3f3134e0cf0873_51_0.png)

图 1.4：“Fly ’n’ Shoot”游戏的序列图。

- (1) TIME_TICK 是游戏中最重要的事件。此事件由 QF 框架从系统时钟滴答中断生成，速率为每秒 30 次，这是驱动显示器平滑动画所必需的。由于 TIME_TICK 事件几乎对应用程序中的所有对象都有意义，因此框架将其发布到所有活动对象。（QF 中的发布-订阅事件传递在第 6 章中描述。）

- (2) 在接收到 TIME_TICK 事件后，Ship 对象将其位置前进一步，并将事件 SHIP_IMG(x, y, bmp) 发布到 Tunnel 对象。SHIP_IMG 事件具有参数 x 和 y，它们是 Ship 在显示器上的坐标，以及要在这些坐标处绘制的位图编号 bmp。

- (3) Missile 对象尚未飞行，因此它这次只是忽略 TIME_TICK 事件。

- (4) Tunnel 对象为 TIME_TICK 事件执行最繁重的工作。首先，Tunnel 从当前帧缓冲区重绘整个显示器。此操作每秒执行 30 次，提供了显示器动画的错觉。接下来，Tunnel 清除帧缓冲区，并开始为下一时间帧再次填充它。Tunnel 将隧道墙壁前进一步，并将墙壁复制到帧缓冲区。Tunnel 还将 TIME_TICK 事件分发到其所有 Mine 状态机组件。

- (5) 每个 Mine 将其位置前进一步，并将 MINE_IMG (x, y, bmp) 事件发布到 Tunnel，以在当前帧缓冲区的位置 (x, y) 渲染适当的 Mine 位图。类型 1 的 Mines 发送位图编号 MINE1_BMP，而类型 2 的 mines 发送 MINE2_BMP。

- (6) 在从 Ship 接收到 SHIP_IMG (x, y, bmp) 事件后，Tunnel 对象在帧缓冲区中渲染指定的位图，并检查 Ship 位图与隧道墙壁之间是否存在任何碰撞。Tunnel 还将原始 SHIP_IMG (x, y, bmp) 事件分发到所有活动 Mines。

- (7) 每个 Mine 确定 Ship 是否与该 Mine 发生碰撞。

- (8) 当 Player 可靠地按下按钮时（按钮按下经过消抖），会生成 PLAYER_TRIGGER 事件。此事件由 QF 框架发布，并传递到 Ship 和 Tunnel 对象，这两个对象都订阅了 PLAYER_TRIGGER 事件。

- (9) Ship 向 Missile 对象生成 MISSILE_FIRE (x, y) 事件。此事件的参数是 Ship 的当前 (x, y) 坐标，它们是 Missile 的起点。

- (10) Tunnel 也接收发布的 PLAYER_TRIGGER 事件，因为 Tunnel 偶尔需要根据此刺激启动游戏或终止屏幕保护程序模式。

- (11) Missile 对 MISSILE_FIRE (x, y) 事件的反应是开始飞行，同时它从 Ship 传递的 (x, y) 事件参数中设置其初始位置。





- (12) 这一次，TIME_TICK 事件在 Missile 飞行时到达。Missile 将 MISSILE_IMG(x, y, bmp) 事件发布到 Table。

- (13) Table 在当前帧缓冲区中渲染 Missile 位图，并将 MISSILE_IMG(x, y, bmp) 事件分发给所有 Mine，以便 Mine 测试与 Missile 的碰撞。此判定取决于 Mine 的类型。在此场景中，特定的 Mine[n] 对象检测到命中，并将 HIT_MINE(score) 事件发布到 Missile。Mine 提供销毁该特定地雷所获得的分数作为该事件的参数。

- (14) Missile 通过立即准备好再次发射并让 Mine 进行爆炸来处理 HIT_MINE(score) 事件。因为我决定让 Ship 负责记分，Missile 还将 DESTROYED_MINE(score) 事件生成到 Ship，以报告销毁 Mine 的分数。

- (15) 在接收到 DESTROYED_MINE(score) 事件后，Ship 将分数增加从 Missile 接收到的值。

- (16) Ship 对象通过从事件参数更新其位置来处理 PLAYER_SHIP_MOVE(x, y) 事件。

- (17) 当 Tunnel 对象下一次处理 SHIP_IMG(x, y, bmp_id) 事件时，它检测到 Ship 与隧道墙壁之间的碰撞。在这种情况下，它将 HIT_WALL 事件发布到 Ship。

- (18) Ship 通过转换到 “exploding” 状态来响应 HIT_WALL 事件。

尽管图 1.4 的序列图仅展示了 “Fly ’n’ Shoot” 游戏的一些选定场景，但我希望这些解释能让你全面了解应用程序的工作原理。更重要的是，你应该开始了解设计带有主动对象和事件的事件驱动系统所涉及的思考过程。

## 1.5 “Fly ‘n’ Shoot” 游戏中的主动对象

我希望对图 1.4 序列图的分析能清楚地说明，主动对象执行的操作既取决于它接收到的事件，也取决于对象的内部模式。例如，当 Missile 在飞行时（图 1.4(12)），Missile 主动对象处理 TIME_TICK 事件的方式与它不在飞行时（图 1.4(3)）截然不同。

处理这种模态行为最著名的机制是通过状态机，因为状态机使行为明确依赖于事件和对象的状态。第 2 章更彻底地介绍了 UML 状态机概念。在本节中，我对 “Fly 'n' Shoot” 游戏中每个对象关联的状态机进行了简要说明。

### 1.5.1 Missile 主动对象

我从图 1.5 所示的 Missile 状态机开始，因为它被证明是最简单的一个。图表后紧随其后的说明部分阐明了有趣的要点。

> NOTE
>
> 像图 1.5 这样的 UML 状态图保留了传统状态转换图的一般形式，其中状态表示为节点，转换表示为连接节点的弧。在 UML 表示法中，状态节点表示为圆角矩形。状态名称以粗体字体出现在状态顶部的名称区域中。可选地，在名称正下方，状态可以有一个由水平线与名称分隔的内部转换区域。内部转换区域可以包含入口动作（跟随保留符号 "entry" 的动作）、出口动作（跟随保留符号 "exit" 的动作）和其他内部转换（例如，图 1.5(3) 中由 TIME_TICK 触发的转换）。状态转换表示为从源状态边界出发并指向目标状态边界的箭头。至少，转换必须标记触发事件。可选地，触发器后面可以跟随事件参数、守卫和动作列表。

- 1. 从黑色球体出发的状态转换称为 *初始转换*。此类转换指定状态机对象创建后的第一个活动状态。初始转换可以有关联动作，在 UML 表示法中，这些动作列在正斜杠 (/) 之后。在此特定情况下，Missile 状态机以 "armed" 状态启动，初始化时执行的动作包括订阅事件 TIME_TICK。订阅事件意味着每当指定事件发布到框架时，框架都会将该事件传递给 Missile 主动对象。第 7 章描述了 QF 中发布-订阅事件传递的实现。

![](img/7492738fd56bd2632c3f3134e0cf0873_55_0.png)

### 图 1.5: Missile 状态机图。

- (2) 标记为 MISSILE_FIRE(x, y) 事件的箭头表示状态转换，即从 “armed” 到 “Flying” 的状态变化。当玩家触发 Missile 时，MISSILE_FIRE(x, y) 事件由 Ship 武器生成（参见图 1.4 中的序列图）。在 MISSILE_FIRE 事件中，Ship 在事件参数 (x, y) 中向 Missile 提供初始坐标。

> NOTE
> UML 故意不指定动作的表示法。在实践中，动作通常使用用于编码特定状态机的编程语言编写。在本书的所有状态图中，我假设使用 C 编程语言。此外，在 C 表达式中，我通过 “me->” 前缀引用与状态机对象关联的数据成员，通过 “e->” 前缀引用事件参数。例如，动作 “me->x = e->x;” 意味着将 Missile 主动对象的内部数据成员 x 赋值为事件参数 x 的值。

- (3) 状态名称下方区域中列出的事件名称 TIME_TICK 表示内部转换。内部转换是不改变状态而对事件进行的简单反应。内部转换（与常规转换一样）可以带有方括号括起来的守卫条件。守卫条件是在运行时求值的布尔表达式。如果守卫求值为 TRUE，则执行转换。否则，不执行转换，并且不执行正斜杠 ( / ) 之后列出的任何动作。在此特定情况下，守卫条件检查由 Missile 速度传播的 x 坐标是否仍然在屏幕上可见。如果是，则执行这些动作。这些动作包括将 Missile 位置传播一步，并将带有当前 Missile 位置和 MISSILE_BMP 位图编号的 MISSILE_IMG 事件发布到 Tunnel 主动对象。直接向主动对象发布事件是通过 QF 函数 QActive_postFIFO() 完成的，我将在第 7 章中讨论。

- (4) 同一事件 TIME_TICK 带有 [else] 守卫，表示常规状态转换，其守卫条件与同一状态中 TIME_TICK 事件的另一次出现互补。在此情况下，如果 Missile 对象飞出屏幕，则执行 TIME_TICK 转换到 "armed"。

- (5) 事件 HIT_MINE(score) 触发另一个转换到 "armed" 状态。与此转换关联的动作将带有参数 e->score 的 DESTROYED_MINE 事件发布到 Ship 对象，以报告销毁地雷。

- (6) 事件 HIT_WALL 触发转换到 "exploding" 状态，目的是在显示器上动画化爆炸位图。

- (7) 标签 "entry" 表示在进入 "exploding" 状态时无条件执行的入口动作。此动作包括清除 Missile 对象的爆炸计数器 (me->exp_ctr) 成员。

- (8) TIME_TICK 内部转换受守卫条件保护，即爆炸没有滚出屏幕且爆炸计数器低于 16。执行的动作包括传播爆炸位置并将 EXPLOSION_IMG 事件发布到 Tunnel 主动对象。请注意，随着爆炸计数器增大，爆炸的位图会发生变化。

- (9) 带有互补守卫的 TIME_TICK 常规转换将状态改回 "armed" 状态。爆炸动画完成后执行此转换。





#### 1.5.2 Ship 主动对象

Ship 主动对象的状态机如图 1.6 所示。这个状态机引入了*层级状态嵌套*的深刻概念。状态嵌套的力量源于这样一个事实：它旨在消除否则必须发生的重复。

Ship 主动对象的主要职责之一是维护 Ship 的当前位置。在原始 EV-LM3S811 开发板上，该位置由电位器轮决定（参见图 1.2）。每当轮位置发生变化时，就会生成 `PLAYER_SHIP_MOVE(x, y)` 事件，如序列图（图 1.4）所示。Ship 对象必须始终跟踪轮位置，这意味着 Ship 状态机的所有状态都必须处理 `PLAYER_SHIP_MOVE(x, y)` 事件。

在传统的有限状态机（FSM）形式主义中，你需要在每个状态中重复来自 `PLAYER_SHIP_MOVE(x, y)` 事件的 Ship 位置更新。但这种重复会使状态机臃肿，更重要的是，在图表和代码中都会带来多个维护点。这种重复违背了 DRY（Don't Repeat Yourself，不要重复自己）原则，而该原则对于灵活且易于维护的代码至关重要 [Hunt+ 00]。

层级状态嵌套解决了这个问题。考虑图 1.6 中围绕所有其他状态的“active”状态。高级别的“active”状态称为*超态*，它是抽象的，因为状态机不能直接处于此状态，而只能处于嵌套其中的某个状态，这些状态被称为“active”的*子态*。与状态嵌套相关的 UML 语义规定，任何事件首先在当前活动子态的上下文中处理。如果子态无法处理该事件，状态机将尝试在下一级超态的上下文中处理该事件。当然，UML 中的状态嵌套不仅限于一层，处理事件的简单规则递归地适用于任何层级的嵌套。

具体来说，对于图 1.6 所示的 Ship 状态机图，假设当状态机处于“parked”状态时，事件 `PLAYER_SHIP_MOVE(x, y)` 到达。“parked”状态不处理 `PLAYER_SHIP_MOVE(x, y)` 事件。在传统的有限状态机中，故事到此结束——`PLAYER_SHIP_MOVE(x, y)` 事件会被静默丢弃。然而，图 1.6 中的状态机有另一层“active”超态。根据状态嵌套的语义，这个更高级别的超态处理 `PLAYER_SHIP_MOVE(x, y)` 事件，这正是所需要的。完全相同的论证适用于“active”超态的任何其他子态，例如“flying”或“exploding”，因为这些子态都不处理 `PLAYER_SHIP_MOVE(x, y)` 事件。相反，“active”超态在一个单一位置处理该事件，没有重复。

![](img/7492738fd56bd2632c3f3134e0cf0873_58_0.png)

图 1.6: Ship 状态机图。

- (1) 在初始转换时，Ship 状态机进入“active”超态并订阅事件 TIME_TICK 和 PLAYER_TRIGGER。

- (2) 在每个嵌套层级中，超态可以有一个私有初始转换，用于在直接进入超态后指定活动子态。这里，状态“active”的初始转换将子态“parked”指定为初始活动子态。

- (3) “active”超态将 PLAYER_SHIP_MOVE(x, y) 事件作为内部转换来处理，在该转换中，它分别从事件参数 e->x 和 e->y 更新内部数据成员 me->x 和 me->y。

- (4) TAKE_OFF 事件触发转换到“flying”。当 Player 开始游戏时，该事件由 Tunnel 对象生成（有关游戏的描述见第 1.2 节）。

- (5) “flying”的入口动作包括清除 me->score 数据成员，并将带有事件参数 me->score 的 SCORE 事件发布到 Tunnel 主动对象。

- (6) TIME_TICK 内部转换会导致将带有当前 Ship 位置和 SHIP_BMP 位图编号的 SHIP_IMG 事件发布到 Tunnel 主动对象。此外，为了存活另一个时钟滴答，分数会递增。最后，当分数是“整数”（可被 10 整除）时，它也会被发布到 Tunnel 主动对象。对 SCORE 事件进行这种降采样只是为了减少通信带宽，因为 Tunnel 主动对象只需向用户提供运行分数统计的近似值。

- (7) PLAYER_TRIGGER 内部转换会导致将带有当前 Ship 位置的 MISSILE_FIRE 事件发布到 Missile 主动对象。参数 (me->x, me->y) 为 Missile 提供来自 Ship 的初始位置。

- (8) DESTROYED_MINE (score) 内部转换会导致更新 Ship 保存的分数。此时分数不会被发布到 Table，因为下一个 TIME_TICK 会发送“取整”的分数，这足以向 Player 提供分数近似值。

- (9) HIT_WALL 事件触发转换到“exploding”。

- (10) HIT_MINE (type) 事件也触发转换到“exploding”。

- (11) Ship 状态机的“exploding”状态与 Missile 的“exploding”状态非常相似（参见图 1.5(7-9)）。

- (12) 当 Ship 完成爆炸时，会采用 TIME_TICK [else] 转换。在此转换时，Ship 对象将 GAME_OVER (me->score) 事件发布到 Tunnel 主动对象，以终止游戏并向 Player 显示最终分数。

#### 1.5.3 Tunnel 主动对象

Tunnel 主动对象具有最复杂的状态机，如图 1.7 所示。与之前的状态图不同，图 1.7 中的图表仅显示高层抽象，并省略了大部分细节，例如大多数入口/退出动作、内部转换、守护条件或转换上的动作。这种“缩小视图”在 UML 中始终是合法的，因为 UML 允许你选择要在图表中包含的详细级别。

Tunnel 状态机比图 1.6 中的 Ship 状态机更广泛地使用状态层次结构。图 1.7 后面紧随的说明部分阐明了状态嵌套的新用途，以及其他状态图中尚未解释的新元素。

![](img/7492738fd56bd2632c3f3134e0cf0873_60_0.png)

图 1.7: Tunnel 状态机图。

- (1) 初始转换可以指向状态层次结构中任何层级的子态，而不一定只是下一层级。这里，最顶层的初始转换向下两个层级到达子态“demo”。

- (2) 超态“active”将 PLAYER_QUIT 事件作为转换到最终状态来处理（参见元素 (3) 的说明）。请注意，PLAYER_QUIT 转换适用于“active”超态中直接或传递嵌套的所有子态。因为状态转换始终涉及执行状态的所有退出动作，高级别 PLAYER_QUIT 转换保证了特定于当前状态上下文的正确清理，无论在 PLAYER_QUIT 事件到达时哪个子态恰好是活动的。

- (3) 最终状态在 UML 表示法中以靶心符号指示，通常表示状态机对象的销毁。在此例中，PLAYER_QUIT 事件表示游戏终止。

- (4) MINE_DISABLED(mine_id) 事件在“active”状态的高级别处理，这意味着这个内部转换适用于嵌套在“active”超态内部的整个子状态机。（另请参见下一节中关于 Mine 对象的讨论。）

- (5) “demo”状态的入口动作启动屏幕时间事件（定时器）me->screenTimeEvt，使其在 20 秒后过期。时间事件由应用程序分配，但由 QF 框架管理。QF 提供用于武装时间事件的函数，例如用于一次性超时的 QTimeEvt_postIn() 和用于周期性事件的 QTimeEvt_postEvery()。武装时间事件实际上是在告诉 QF 框架，例如，“20 秒后提醒我一下”。QF 然后在请求的时钟滴答数之后将时间事件（在此例中为事件 me->screenTimeEvt）发布到主动对象。第 6 章和第 7 章详细介绍了时间事件。

- (6) 从“demo”状态的退出动作会解除 me->screenTimeEvt 时间事件的武装。当状态可以通过不同于时间事件的事件（例如 PLAYER_TRIGGER 转换）退出时，这种清理是必要的。

- (7) 到“screen_saver”的 SCREEN_TIMEOUT 转换由 me->screenTimeEvt 时间事件的过期触发。信号 SCREEN_TIMEOUT 在初始化时分配给此时间事件，以后无法更改。

- (8) 由 PLAYER_TRIGGER 触发的转换同样适用于“screen_saver”超态的两个子态。




#### 1.5.4 地雷组件

地雷也被建模为层次状态机，但不是活动对象。相反，地雷是 Tunnel 活动对象的组件，并共享其事件队列和优先级。Tunnel 活动对象通过函数 QHsm_dispatch() 直接向地雷组件分发事件，与之进行同步通信。地雷通过函数 QActive_postFIFO() 向其事件队列发布事件，与 Tunnel 及所有其他活动对象进行异步通信。

注意
活动对象异步交换事件，这意味着事件的发送者仅将事件发布到接收活动对象的事件队列中，而不等待事件处理完成。相比之下，同步事件处理对应于函数调用（例如 QHsm_dispatch()），它在调用者的执行线程中处理事件。

如图 1.8 所示，Tunnel 维护数据成员 mines[]，它是指向层次状态机（QHsm *）的指针数组。这些指针中的每一个都可以指向 Mine1 对象、Mine2 对象，或者如果该条目未使用，则指向 NULL。请注意，Tunnel 仅将 Mines 视为通用状态机（指向 QP 中定义的 QHsm 结构的指针）。Tunnel 统一地向 Mines 分发事件，而不区分不同类型的 Mines。不过，每个 Mine 状态机以其特定的方式处理事件。例如，Mine 类型 2 检查与 Missile 的碰撞方式与与 Ship 的碰撞方式不同，而 Mine 类型 1 则以相同的方式处理两者。

![](img/7492738fd56bd2632c3f3134e0cf0873_62_0.png)

图 1.8: Tunnel 活动对象管理两种类型的 Mines。

> 最后这一点其实非常有趣。将相同的事件分发到不同的 Mine 对象会导致不同的行为，这种行为特定于 Mine 的类型，在面向对象编程中称为多态。我将在第 3 章中详细说明这一点。

每个 Mine 对象都相当自主。Mine 维护其自身位置，并负责在 Mine 被销毁或滚出显示区域时通知 Tunnel 对象。这些信息对 Tunnel 对象至关重要，以便它可以跟踪未使用的 Mines。

图 1.9 显示了 Mine2 状态机的层次状态机。Mine1 非常相似，只是它使用相同的位图来测试与 Missile 和 Ship 的碰撞。

- (1) Mine 从 "未使用" 状态开始。
- (2) Tunnel 对象通过向 Mine 分发 MINE_PLANT (x, y) 事件来种植 Mine。Tunnel 提供 (x, y) 坐标作为 Mine 的原始位置。
- (3) 当 Mine 滚出显示区域时，状态机转换到 "未使用"。
- (4) 当 Mine 撞到 Ship 时，状态机转换到 "未使用"。
- (5) 当 Mine 爆炸结束时，状态机转换到 "未使用"。
- (6) 当 Mine 被 Tunnel 对象回收时，状态机转换到 "未使用"。
- (7) "已使用" 状态中的退出动作将 MINE_DISABLED (mine_id) 事件发布到 Tunnel 活动对象。通过此事件，Mine 通知 Tunnel 它正在变为禁用状态，以便 Tunnel 可以更新其 mines[] 数组（另见图 1.9(4)）。事件的 mine_id 参数成为 mines[] 数组中的索引。请注意，在从 "已使用" 状态的退出动作中生成 MINE_DISABLED (mine_id) 事件，比在每个单独的转换 (3)、(4)、(5) 和 (6) 中重复此动作要安全得多且更易于维护。

![](img/7492738fd56bd2632c3f3134e0cf0873_64_0.png)

图 1.9: Mine2 状态机图。

## 1.6 “飞行射击”游戏中的事件

“飞行射击”游戏中的关键事件已在图 1.4 的序列图中识别。其他事件是在状态机设计阶段构思的。无论如何，您一定已经注意到，事件实际上由两部分组成。事件中称为信号的部分传达发生的类型（发生了什么）。例如，TIME_TICK 信号传达时钟滴答的到达，而 PLAYER_SHIP_MOVE 信号传达玩家想要移动 Ship。事件还可以以事件参数的形式包含关于发生的额外定量信息。例如，PLAYER_SHIP_MOVE 信号伴随参数 (x, y)，其中包含关于将 Ship 移动到何处的确切定量信息。

在 QP 中，事件表示为框架提供的 QEvent 结构的实例。具体来说，QEvent 结构包含成员 sig，用于表示该事件的信号。事件参数在继承过程中添加，如侧边栏“C 中的单继承”中所述。

### C 中的单继承

继承是基于现有结构派生新结构的能力，以便重用和组织代码。您可以通过将基结构作为派生结构的第一个成员嵌入，在 C 中非常简单地实现单继承。例如，图 1.10(A) 显示了结构 ScoreEvt，它是通过将 QEvent 实例作为 ScoreEvt 的第一个成员嵌入而从基结构 QEvent 派生的。为了使这种惯例更加突出，我始终将基结构成员命名为 super。

![](img/7492738fd56bd2632c3f3134e0cf0873_65_0.png)

图 1.10: (A) C 中的结构派生，(B) 内存对齐，(C) UML 类图。

如图 1.10(B) 所示，这种结构嵌套始终将数据成员 super 对齐到派生结构的每个实例的开头，这实际上是由 C 标准保证的。具体来说，WG14/N1124 第 6.7.2.1.13 节指出："... A pointer to a structure object, suitably converted, points to its initial member. There may be unnamed padding within a structure object, but not at its beginning" (ISO/IEC 9899:TC2)。这种对齐允许您将指向派生 ScoreEvt 结构的指针视为指向 QEvent 基结构的指针。这一切都是合法的、可移植的，并由 C 标准保证。因此，您可以始终安全地将指向 ScoreEvt 的指针传递给任何期望指向 QEvent 的指针的 C 函数。（为了在 C 中严格正确，您应该显式转换此指针。在面向对象编程中，这种转换称为向上转型，并且始终是安全的。）因此，所有为 QEvent 结构设计的函数都自动可用于 ScoreEvt 结构以及其他从 QEvent 派生的结构。图 1.10(C) 显示了描绘 ScoreEvt 和 QEvent 结构之间继承关系的 UML 类图。

QP 广泛使用单继承，不仅用于派生带参数的事件，还用于派生状态机和活动对象。当然，QP 的 C++ 版本使用原生 C++ 类继承支持，而不是“结构派生”。您将在本章后面和整本书中看到更多继承示例。

由于事件在大多数应用程序组件中被显式共享，因此将它们在单独的头文件 game.h 中声明会很方便，如清单 1.2 所示。清单后面紧随的说明部分阐明了有趣的要点。

## 清单 1.2 在文件 game.h 中定义的信号、事件结构和活动对象接口

```cpp
enum GameSignals {
    TIME_TICK_SIG = Q_USER_SIG,    /* signals used in the game */
    PLAYER_TRIGGER_SIG,    /* published by Player (ISR) to trigger the Missile */
    PLAYER_QUIT_SIG,       /* published by Player (ISR) to quit the game */
    GAME_OVER_SIG,         /* published by Ship when it finishes exploding */
    /* insert other published signals here ... */
    MAX_PUB_SIG,         /* the last published signal */
    PLAYER_SHIP_MOVE_SIG,  /* posted by Player (ISR) to the Ship to move it */
    BLINK_TIMEOUT_SIG,     /* signal for Tunnel's blink timeout event */
    SCREEN_TIMEOUT_SIG,    /* signal for Tunnel's screen timeout event */
    TAKE_OFF_SIG,          /* from Tunnel to Ship to grant permission to take off */
    HIT_WALL_SIG,          /* from Tunnel to Ship when Ship hits the wall */
    HIT_MINE_SIG,          /* from Mine to Ship or Missile when it hits the mine */
    SHIP_IMG_SIG,          /* from Ship to the Tunnel to draw and check for hits */
    MISSILE_IMG_SIG,       /* from Missile to the Tunnel to draw and check for hits */
    MINE_IMG_SIG,          /* sent by Mine to the Tunnel to draw the mine */
}
```


```
MISSILE_FIRE_SIG,            /* sent by Ship to the Missile to fire */
DESTROYED_MINE_SIG,          /* from Missile to Ship when Missile destroyed Mine */
EXPLOSION_SIG,               /* from any exploding object to render the explosion */
MINE_PLANT_SIG,              /* from Tunnel to the Mine to plant it */
MINE_DISABLED_SIG,           /* from Mine to Tunnel when it becomes disabled */
MINE_RECYCLE_SIG,            /* sent by Tunnel to Mine to recycle the mine */
SCORE_SIG,                   /* from Ship to Tunnel to adjust game level based on score */
/* insert other signals here ... */
/* the last signal (keep always last) */
(4)   Num_SIG
};
(5) typedef struct ObjectPosEvtTag {
(6)   QEvent super;            /* extend the QEvent class */
(7)   uint8_t x;               /* the x-position of the object */
(8)   uint8_t y;               /* new y-position of the object */
} ObjectPosEvt;
typedef struct ObjectImageEvtTag {
    QEvent super;              /* extend the QEvent class */
    uint8_t x;                 /* the x-position of the object */
    int8_t y;                  /* the y-position of the object */
    uint8_t bmp;               /* the bitmap ID representing the object */
} ObjectImageEvt;
typedef struct MineEvtTag {
    QEvent super;              /* extend the QEvent class */
    uint8_t id;                /* the ID of the Mine */
} MineEvt;
typedef struct ScoreEvtTag {
    QEvent super;              /* extend the QEvent class */
    uint16_t score;            /* the current score */
} ScoreEvt;
/* opaque pointers to active objects in the application */
(9) extern QActive * const AO_Tunnel;
(10) extern QActive * const AO_Ship;
(11) extern QActive * const AO_Missile;
/* active objects' "constructors" */
(12) void Tunnel_ctor(void);
(13) void Ship_ctor(void);
(14) void Missile_ctor(void);
```

(1) 在 QP 中，事件信号只是枚举常量。将所有信号放在单个枚举中尤其方便，可以避免不同信号数值之间意外重叠。

(2) 应用程序级信号不从零开始，而是由常量 Q_USER_SIG 偏移。这是因为 QP 保留了最低的几个信号供内部使用，并提供常量 Q_USER_SIG 作为偏移量，用户级信号可从此开始。另请注意，按照惯例，我为所有信号附加后缀 _SIG，以便轻松区分信号和其他常量。我在状态图中省略后缀 _SIG 以减少混乱。

(3) 常量 MAX_PUB_SIG 将已发布信号与其余信号分隔开。发布-订阅事件传递机制会消耗一些 RAM，其大小与已发布信号的数量成正比。我通过向 QP 提供已发布信号的下限（MAX_PUB_SIG）而不是应用程序中使用的所有信号的最大值来节省一些 RAM。（另请参见清单 1.1(9)。）

(4) 最后一个枚举 MAX_SIG 指示应用程序中使用的所有信号的最大值。

(5) 事件结构 ObjectPosEvt 定义了一类事件，用于在事件参数中传递对象在显示器上的位置。

(6) 结构 ObjectPosEvt 派生自基础结构 QEvent，如侧边栏“C 语言中的单一继承”中所述。

(7,8) 结构 ObjectPosEvt 添加了参数 x 和 y，它们是对象在显示器上的坐标。

### 注意

在本书中，我使用以下标准精确宽度整数类型（WG14/N843 C99 标准，第 7.18.1.1 节）[ISO/IEC 9899:TC2]：

| 精确大小 | 无符号 | 有符号 |
|---|---|---|
| 8 位 | uint8_t | int8_t |
| 16 位 | uint16_t | int16_t |
| 32 位 | uint32_t | int32_t |

如果您的（预标准）编译器不提供 <stdint.h> 头文件，您可以始终使用标准 C 数据类型（如 signed/unsigned char、short、int 和 long）来 typedef 精确宽度整数类型。

(9-11) 这些全局指针表示应用程序中的活动对象，并用于直接向活动对象发布事件。由于指针可在编译时初始化，我喜欢将它们声明为 `const`，以便将其放置在 ROM 中。活动对象指针是“不透明”的，因为它们无法访问整个活动对象，只能访问从 `QActive` 结构继承的部分。我将在下一节中详细说明这一点。

(12-14) 这些函数执行系统中活动对象的早期初始化。它们扮演静态“构造函数”的角色，在 C 语言中需要显式调用，通常在 `main()` 开头处调用。（另请参见清单 1.1 (10-12)。）

#### 1.6.1 生成、发布和分发事件

QF 框架支持两种异步事件交换类型：

- 1. 通过函数 `QActive_postFIFO()` 和 `QActive_postLIFO()` 支持的简单直接事件发布机制，其中事件的生产者直接将事件发布到消费者活动对象的事件队列中。

- 2. 通过函数 `QF_publish()` 和 `QActive_subscribe()` 支持的更复杂的发布-订阅事件传递机制，其中事件的生产者将它们“发布”到框架，然后框架将事件传递给所有已“订阅”这些事件的活动对象。

在 QF 中，系统的任何部分（不一定只是活动对象）都可以生成事件。例如，中断服务例程 (ISR) 或设备驱动程序也可以生成事件。另一方面，只有活动对象可以消耗事件，因为只有活动对象拥有事件队列。

### 注意

QF 还提供“原生”线程安全事件队列（`struct QEQueue`），它们也可以消耗事件。这些“原生”线程安全队列不能阻塞，旨在将事件传递给 ISR 或设备驱动程序。有关更多详细信息，请参阅第 7 章。

QF 中事件管理最重要的特征是，框架仅传递事件指针，而非事件本身。QF 永远不会按值复制事件（“零复制”策略）；即使在发布事件（通常涉及将同一事件多播到多个订阅者）的情况下也是如此。实际事件实例要么是在编译时静态分配的常量事件，要么是在运行时从框架管理的某个事件池中分配的动态事件。清单 1.3 提供了从 Stellaris 板“Fly 'n' Shoot”版本的 ISR 中发布静态事件和发布动态事件的示例（文件 <qpp>/qpc/examples\cortex-m3\vanilla\iar\game-ev-lm3s811\bsp.c）。在第 1.7.3 节中，您将看到状态机代码中来自活动对象的其他事件发布示例。

```
Listing 1.3 Generating, posting, and publishing events from the ISRs
in bsp.c for the Stellaris board

(1) void ISR_SysTick(void) {
(2)     static QEvent const tickEvt = { TIME_TICK_SIG, 0 };
(3)     QF_publish(tickEvt); /* publish the tick event to all subscribers */
(4)     QF_tick(); /* process all armed time events */
(5)     /* ... */
(6)     void ISR_ADC(void) {
(7)         static uint32_t adcLPS = 0;
(8)         static uint32_t wheel = 0;
(9)         unsigned long tmp;
(10)        ADCIntClear(ADC_BASE, 3);
(11)        ADCSequenceDataGet(ADC_BASE, 3, &tmp); /* read the data from the ADC */
        /* last order low-pass filter: time constant = 2^n samples */
        /* TP = (1/2^n)/(1-((2^n - 1)/(2^n))), */
        /* e.g., n=1, y(k) = y(k-1) + x(k)/8 */
        /* y(k) = (y(k-1)*7 + x(k))/8 => y = (x - y)/8 */
        adcLPS += (((int)tmp - (int)adcLPS + 4) >> 3); /* Low-Pass-Filter */
        /* compute the next position of the wheel */
        tmp = (((1 << 10) - adcLPS) * (BSP_SCREEN_HEIGHT - 2)) >> 10;
        if (tmp != wheel) {
            ObjectPosEvt *OsEvt = Q_NEW(ObjectPosEvt, PLAYER_SHIP_MOVE_SIG);
            OsEvt->x = (uint8_t)GAME_SHIP_X; /* x-position is fixed */
            OsEvt->y = (uint8_t)tmp;
            QACTIVE_POST_FIFO(AO_Ship, (QEvent*)OsEvt); /* post to the Ship AO */
            wheel = tmp; /* save the last position of the wheel */
        }
    }
} ...
```





- (1) 对于 Stellaris 开发板，函数 ISR_SysTick() 服务于由 Cortex-M3 系统滴答定时器生成的系统时钟滴答中断服务例程。

- (2) TIME_TICK 事件永不改变，因此可以仅静态分配一次。该事件声明为 const，这意味着它可以放置在 ROM 中。此事件的初始化列表由信号 TIME_TICK_SIG 后跟零组成。这个零告知 QF 框架该事件是静态的，并且永远不应回收到事件池中。

- (3) ISR 调用框架函数 QF_publish()，该函数接受指向 tickEvt 事件的指针，以将其传递给所有订阅者。

- (4) ISR 调用函数 QF_tick()，框架在其中管理已启动的定时事件。

- (5) 函数 ISR_ADC() 服务于 ADC 转换，这些转换最终传递 Ship 的位置。

- (6) ISR 从 ADC 读取数据。

- (7,8) 对原始 ADC 读数应用低通滤波器，并计算电位器轮位置。

- (9) QF 宏 Q_NEW(ObjectPosEvt, PLAYER_SHIP_MOVE_SIG) 从由 QF 管理的事件池中动态分配 ObjectPosEvt 事件的实例。该宏还执行信号 PLAYER_SHIP_MOVE_SIG 与已分配事件之间的关联。Q_NEW() 宏返回指向已分配事件的指针。

> **注意**
>
> PLAYER_SHIP_MOVE(x, y) 事件是带有变化参数的事件的示例。通常，此类事件无法静态分配（如标签 (2) 中的 TIME_TICK 事件），因为下次 ISR 执行时它可能会异步更改。系统中的某些活动对象可能仍通过指针引用该事件，因此事件不应更改。QF 的动态事件分配解决了所有此类并发问题，因为每次都会分配一个新事件。QF 然后在确定所有活动对象都完成对事件的访问后回收动态事件。

- (10,11) 事件的 x 和 y 参数被赋值。

- (12) 动态事件直接发布到 Ship 活动对象。

## 1.7 对分层状态机进行编程

与普遍的误解相反，您不需要大型设计自动化工具即可将分层状态机（UML 状态图）转换为高效且易于维护的 C 或 C++ 代码。本节解释了如何在 QF 实时框架和 QEP 分层处理器（也是 QP 事件驱动平台的一部分）的帮助下，手动编码图 1.6 中的 Ship 状态机。一旦您知道如何编码此状态机，您就知道如何编码所有状态机。

### 1.7.1 步骤 1：定义 Ship 结构

在第一步中，您定义 Ship 数据结构。与事件的情况一样，您使用继承从框架结构 QActive 派生 Ship 结构（请参阅侧边栏“C 中的单继承”）。创建此继承关系将 Ship 结构与 QF 框架绑定。

QActive 基结构的主要职责是存储状态机当前活动状态的信息，以及 Ship 活动对象的事件队列和优先级。事实上，QActive 本身派生自更简单的 QEP 结构 QHsm，后者仅表示分层状态机的当前活动状态。在此信息之上，几乎每个状态机还必须存储其他“扩展状态”信息。例如，Ship 对象负责维护 Ship 位置以及游戏中累积的得分。您通过在基结构成员 super 之后列出的数据成员提供这些附加信息，如清单 1.4 所示。

```
Listing 1.4 Deriving the Ship structure in file ship.c
(1) #include "qp_port.h" /* the QP port */
(2) #include "bsp.h" /* Board Support Package */
(3) #include "game.h" /* this application */
/* local objects -----------------------------------------------*/
(4) typedef struct ShipTag {
(5) QActive super; /* derive from the QActive struct */
(6) uint8_t x; /* x-coordinate of the Ship position on the display */
(7) uint8_t y; /* y-coordinate of the Ship position on the display */
(8) uint8_t exp_ctr; /* explosion counter, used to animate explosions */
(9)     uint16_t score;                       /* running score of the game */
(10)  } Ship;                                 /* the typedef-ed name for the Ship struct */

    /* state handler functions... */
(11) static QState Ship_active   (Ship *me, QEvt const *e);
(12) static QState Ship_parked   (Ship *me, QEvt const *e);
(13) static QState Ship_flying   (Ship *me, QEvt const *e);
(14) static QState Ship_exploding(Ship *me, QEvt const *e);

(15) static QState Ship_initial  (Ship *me, QEvt const *e);

(16) static Ship l_ship;                      /* the sole instance of the Ship active object */

    /* global objects ------------------------------- */
(17) QActive * const AO_ship = (QActive *)&l_ship; /* opaque pointer to Ship AO */
```

- (1) 使用 QP 平台的每个应用程序级 C 文件都必须包含 qp_port.h 头文件。

- (2) bsp.h 头文件包含对板级支持包的接口。

- (3) game.h 头文件包含应用程序组件之间共享的事件和其他设施的声明（请参阅清单 1.2）。

- (4) 此结构定义 Ship 活动对象。

> **注意**
>
> 我喜欢将活动对象，确实所有状态机对象（例如 Mines），严格封装。因此，我不将状态机结构定义放在头文件中；相反，我直接在实现文件（例如 ship.c）中定义它们。这样我可以确保 Ship 结构的内部数据成员不会被应用程序的任何其他部分所知。

- (5) Ship 活动对象结构派生自框架结构 QActive，如侧边栏“C 中的单继承”中所述。

- (6,7) x 和 y 数据成员表示 Ship 在显示器上的位置。

- (8) exp_ctr 成员用于控制爆炸动画的节奏（另请参见图 1.6 中 Ship 状态图的“exploding”状态）。

- (9) score 成员存储游戏中的累积得分。

- (10) 我使用 typedef 定义较短的名称 Ship，等效于 struct ShipTag。

- (11-14) 这四个函数称为状态处理函数，因为它们与图 1.6 中显示的 Ship 状态机的状态一一对应。例如，Ship_active() 函数表示“active”状态。QEP 事件处理器调用状态处理函数以实现状态机执行的 UML 语义。所有状态处理函数都具有相同的签名。状态处理函数以状态机指针和事件指针作为参数，并将操作状态返回给事件处理器——例如事件是否已处理。状态处理函数的返回类型 QState 在头文件 <qp>/qp/include/qep.h 中 typedef 为 uint8_t 的 QState。

> **注意**
>
> 我使用简单的命名约定来加强结构与设计用于操作这些结构的函数之间的关联。首先，我通过将 typedef 的结构名称与操作名称组合来命名函数（例如，Ship_active）。其次，我始终将结构指针作为相关函数的第一个参数，并且始终将此参数命名为“me”（例如，Ship_active(Ship *me, ...)）。

- (15) 除了状态处理函数外，每个状态机都必须声明初始伪状态，QEP 调用它来执行最顶层的初始转换（请参见图 1.6(1)）。初始伪状态处理程序的签名与常规状态处理函数相同。

- (16) 在这一行中，我为 Ship 活动对象静态分配存储空间。请注意，对象 l_ship 定义为 static，因此仅在 ship.c 文件的文件作用域内本地可访问。

- (17) 在这一行中，我定义并初始化指向 Ship 活动对象的全局指针 AO_ship（另请参见清单 1.2(10)）。此指针是“不透明的”，因为它将 Ship 对象视为通用 QActive 基结构，而不是特定的 Ship 结构。“不透明”指针的威力在于它允许我完全隐藏 Ship 结构的定义，并使其对应用程序的其余部分不可访问。尽管如此，其他应用程序组件仍可以通过 QActive_postFIFO(QActive *me, QEvt const *e) 函数访问 Ship 对象，直接向其发布事件。





#### 1.7.2 步骤 2：初始化状态机

状态机初始化分为以下两个步骤，以提高灵活性并更好地控制初始化时间表：

- 1. 状态机“构造函数”；以及
- 2. 最顶层的初始转换。

状态机“构造函数”（例如 Ship_ctor()）故意不执行初始伪状态中定义的最顶层初始转换，因为此时某些重要对象可能缺失，关键硬件可能尚未正确初始化。相反，状态机“构造函数”仅将状态机置于初始伪状态。随后，用户代码必须显式触发最顶层初始转换，这实际上发生在函数 QActive_start() 内部（参见清单 1.1(18-20)）。清单 1.5 展示了 Ship 主动对象的实例化（“构造函数”函数）和初始化（初始伪状态）。

```
Listing 1.5 Instantiation and initialization of the Ship active object in ship.c

(1) void Ship_ctor(void) { /* instantiation */
(2)   Ship *me = &l_ship;
(3)   QActive_ctor((Active *)me->super, (QStateHandler)&Ship_initial);
(4)   me->x = GAME_SHIP_X;
(5)   me->y = GAME_SHIP_Y;
(6)   /** ... */
      QActive_Ship_initial(Ship *me, QEvent const *e);
(7)   QActive_subscribe((QActive *)me, TIME_TICK_SIG);
(8)   QActive_subscribe((QActive *)me, PLAYER_TRIGGER_SIG);
(9)   return Q_TRAN(&Ship_active); /* top-most initial transition */
}
```

- (1) 全局函数 Ship_ctor() 在 game.h 中声明，并在 main() 开头处调用。
- (2) “me” 指针指向静态分配的 Ship 对象（参见清单 1.4(16)）。
- (3) 每个派生结构都负责初始化从基础结构继承的部分。“构造函数” QActive_ctor() 将状态机置于初始伪状态 &Ship_initial（参见清单 1.4(15)）。
- (4,5) 初始化 Ship 的位置。
- (6) Ship_initial() 函数定义了 Ship 状态机中的最顶层初始转换（参见图 1.6(1)）。
- (7,8) Ship 主动对象订阅信号 TIME_TICK_SIG 和 PLAYER_TRIGGER_SIG，如图 1.6(1) 的状态图中所指定。
- (9) 初始状态 "active" 通过返回 QP 宏 Q_TRAN() 来指定。

| 注意 |
| --- |
| 宏 Q_TRAN() 必须始终紧跟在 return 语句之后。 |

#### 1.7.3 步骤 3：定义状态处理器函数

在上一步中，你实际上是通过一次实现一个状态作为状态处理器函数来编写 Ship 状态机的。要确定哪些元素属于任何给定的状态处理器函数，你需要沿着图中（图 1.6）状态的边界进行跟踪。你需要实现所有起始于边界的转换、状态中定义的任何入口和出口动作，以及直接列在状态中的所有内部转换。此外，如果状态中直接嵌入了初始转换，你也需要实现它。

以图 1.6 中显示的状态 "flying" 为例。该状态具有一个入口动作和两个起始于其边界的转换：HIT_WALL 和 HIT_MINE(type)，以及三个内部转换 TIME_TICK、PLAYER_TRIGGER 和 DESTROYED_MINE(score)。"flying" 状态嵌套在 "active" 超状态内。

清单 1.6 展示了图 1.6 中 Ship 状态机的两个状态处理器函数。这些状态处理器函数分别对应状态 "active" 和 "flying"。紧随清单之后的说明部分突出了重要的实现技术。

### 清单 1.6 ship.c 中状态 “active” 和 “flying” 的状态处理器函数

```
(1) QState Ship_active(Ship *me, QEvent const *e) {
(2)   switch (e->sig) {
(3)     case Q_ENTRY_SIG: { /* nested initial transition */
(4)       /* any actions associated with the initial transition */
(5)       return Q_TRAN(&Ship_parked);
(6)     }
(7)     case PLAYER_SHIP_MOVE_SIG: {
(8)       me->x = ((ObjectPosEvt const *)e)->x;
(9)       me->y = ((ObjectPosEvt const *)e)->y;
(10)      return Q_HANDLED();
(11)    }
(12)    return Q_SUPER(&QHsm_top); /* return the superstate */
(13)  }
(14)  /*....................................................*/
(15) QState Ship_flying(Ship *me, QEvent const *e) {
(16)   switch (e->sig) {
          case Q_ENTRY_SIG: {
            ScoreEvt *sev;
            /* reset the score */
            me->score = 0;
            sev = Q_NEW(ScoreEvt, SCORE_SIG);
            sev->score = me->score;
            QACTIVE_POST(AO_Tunnel, (QEvent *)sev);
            return Q_HANDLED();
          }
          case TIME_TICK_SIG: { /* tell the Tunnel to draw the Ship and test for hits */
            ObjectImageEvt *oe = Q_NEW(ObjectImageEvt, SHIP_IMG_SIG);
            oe->x = me->x;
            oe->y = me->y;
            oe->bmp = SHIP_BMP;
            QACTIVE_POST(AO_Tunnel, (QEvent *)oe);
            ++me->score; /* increment the score for surviving another tick */
            if ((me->score % 10) == 0) { /* is the score "round"? */
              ScoreEvt *sev = Q_NEW(ScoreEvt, SCORE_SIG);
              sev->score = me->score;
              QACTIVE_POST(AO_Tunnel, (QEvent *)sev);
            }
            return Q_HANDLED();
          }
          case PLAYER_TRIGGER_SIG: { /* trigger the Missile */
            ObjectPosEvt *ope = Q_NEW(ObjectPosEvt, MISSILE_FIRE_SIG);
            ope->x = me->x;
            ope->y = me->y + SHIP_HEIGHT - 1;
            QActive_postFIFO(AO_Missile, (QEvent *)ope);
            return Q_HANDLED();
          }
          case DESTROYED_MINE_SIG: {
            me->score += ((ScoreEvt const *)e)->score;
            /* the score will be sent to the Tunnel by the next TIME_TICK */
            return Q_HANDLED();
          }
    (17)   case HIT_WALL_SIG:
    (18)   case HIT_MINE_SIG: {
    (19)      /* any actions associated with the transition */
    (20)      return Q_TRAN(&Ship_exploding);
    }
    (21)   return Q_SUPER(&Ship_active);   /* return the superstate */
    }
```

- (1) 每个状态处理器必须具有相同的签名，即必须接受两个参数：状态机指针 "me" 和 QEvent 的指针。事件指针声明中 * 之前的关键字 const 表示该指针指向的事件不能在状态处理器函数内部更改（即，事件是只读的）。状态处理器函数必须返回 QState，这将事件处理的状态传达给 QEP 事件处理器。
- (2) 通常，每个状态处理器都结构化为一个 switch 语句，根据事件 e->sig 的信号进行区分。
- (3) 此行代码涉及嵌套初始转换 Figure 1.6(2)，QEP 提供了一个保留信号 Q_INIT_SIG，当框架想要执行初始转换时，它会将该信号传递给状态处理器函数。
- (4) 你可以列出与此初始转换关联的任何动作（在此特定情况下没有）。
- (5) 你使用 Q_TRAN() 宏指定目标子状态。此宏必须始终紧跟在 return 语句之后，通过该语句，状态处理器函数通知 QEP 事件处理器转换已被执行。

> 注意
> 
> 初始转换必然必须指向给定状态的直接或传递子状态。初始转换不能指向同级状态，也不能向上进入状态层次结构中的更高级别状态，在 UML 中这将代表一个“格式错误”的状态机。

- (6) 此行代码涉及图 1.6(3) 中的内部转换 PLAYER_SHIP_MOVE_SIG (x, y)。
- (7) 你通过状态处理器函数的 “me” 参数访问 Ship 状态机的数据成员。你通过 “e” 参数访问事件参数。你需要将事件指针从通用 QEvent 基类强制转换为 PLAYER_SHIP_MOVE_SIG 所期望的特定事件结构，在此例中为 ObjectPosEvt。

> 注意
> 
> 事件信号与事件结构（事件参数）之间的关联是在生成事件时建立的。该事件的所有接收者都必须了解此关联，以便执行到正确事件结构的强制转换。

- (9) 你使用 “return Q_HANDLED();” 终止 case 语句，这会通知 QEP 处理器事件已被处理但未发生转换。
- (10) 状态处理器函数的最终 return 语句通过 QEP 宏 Q_SUPER() 指定该状态的超状态。状态处理器函数中的最终 return 语句是更改给定状态嵌套级别的单一维护点。图 1.6 中的状态 “active” 没有显式超状态，这意味着它隐式嵌套在 “top” 状态中。“top” 状态是一个 UML 概念，表示分层状态机中状态层次结构的最终根。QEP 将 “top” 状态作为状态处理器函数 QHsm_top() 提供，因此 Ship_active() 状态处理器使用指针 &QHsm_top 作为宏 Q_SUPER() 的参数。





注意

在 C 和 C++ 中，指向函数的指针 QHsm_top() 可以写作 QHsm_top 或 &QHsm_top。尽管 QHsm_top 的写法更简洁，但我更倾向于显式添加取地址符，以绝对明确地表明我指的是指向函数的指针 &QHsm_top。

- (11) 此行代码涉及进入状态“flying”的入口动作（图 1.6(5)）。QEP 提供了一个保留信号 Q_ENTRY_SIG，当框架希望执行入口动作时，会将其传递给状态处理函数。

- (12) 进入状态“flying”的入口动作将 SCORE 事件发布到 Tunnel 活动对象（图 1.6(5)）。此行定义了指向事件结构体 ScoreEvt 的临时指针。

- (13) QF 宏 Q_NEW(ScoreEvt, SCORE_SIG) 从由 QF 管理的事件池中动态分配一个 ScoreEvt 实例。该宏还执行信号 SCORE_SIG 与所分配事件之间的关联。Q_NEW() 宏返回指向所分配事件的指针。

- (14) ScoreEvt 的 score 参数由状态机成员 me->score 设置。

- (15) sev 事件通过 QF 函数 QActive_postFIFO() 直接发布到 Tunnel 活动对象。该函数的参数是接收方活动对象（本例中为 AO_Tunnel）和指向事件的指针（本例中为临时指针 sev）。

- (16) 使用 return Q_Handled() 终止 case 语句，以告知 QEP 入口动作已被处理。

- (17,18) 这两行代码涉及从“flying”到“exploding”的状态转换（图 1.6(9, 10)）。

- (19) 可以列出与转换关联的任何动作（此特定情况中无）。

- (20) 使用 Q_TRAN() 宏指定转换的目标。

- (21) 状态处理函数的最终返回指定该状态的超级状态。图 1.6 中的状态“flying”嵌套在状态“active”中，因此状态处理程序 Ship_flying() 返回指针 &Ship_active。

实现状态处理函数时，需要牢记此处由 QEP 事件处理器负责，而非你的代码。QEP 会出于各种原因调用状态处理函数：用于分层事件处理、用于执行入口和退出动作、用于触发初始转换，甚至仅用于获取给定状态处理程序的超级状态。因此，不应假设状态处理程序仅会为处理 case 语句中列出的信号而被调用。应避免 switch 语句之外的任何代码，尤其是会产生副作用的代码。

## 1.8 执行模型

如 Listing 1.1(21) 所示，main() 函数最终通过调用 QF_run() 将控制权交给事件驱动框架以执行应用程序。本节将简要说明 QF 如何在系统内将 CPU 周期分配给各种任务，以及在选择执行模型时你有哪些选项。

### 1.8.1 简单非抢占式“香草”调度器

“Fly ’n’ Shoot”示例使用最简单的 QF 配置，即 QF 在裸机目标处理器上运行，没有任何底层操作系统或内核。4 我将这种 QF 配置称为“标准香草”或简称“香草。”

QF 包含一个简单的非抢占式“香草”内核，它在无限循环中一次执行一个活动对象（类似于“超级循环”）。在以运行至完成（RTC）方式处理每个事件后，“香草”内核会启动，以选择下一个就绪的最高优先级活动对象来处理下一个事件。“香草”调度器是协作式的，这意味着所有活动对象协作共享单个 CPU，并在每个 RTC 步骤后隐式地相互让出。内核是非抢占式的，这意味着每个活动对象必须完全处理一个事件，然后任何其他活动对象才能开始处理另一个事件。

ISR 可以随时抢占活动对象的执行，但由于“香草”内核的简单性质，每个 ISR 都会返回到确切的抢占点。如果 ISR 向任何活动对象发布或发布事件，则该事件的处理不会开始，直到当前 RTC 步骤完成。以这种方式延迟的最高优先级活动对象事件的最长时间称为任务级响应。使用非抢占式“香草”内核时，任务级响应等于系统中所有活动对象的最长 RTC 步骤。请注意，“香草”内核的任务级响应仍然远优于传统的“超级循环”（又称 main-ISRs）架构。我将在即将到来的第 1.9 节中对此有更多论述，届时我将比较事件驱动的“Fly ’n’ Shoot”示例与传统结构的 Quickstart 应用程序。

简单“香草”内核的任务级响应被证明对于出奇多的应用程序来说是足够的，因为状态机本质上能快速处理事件，而无需忙等待事件。（状态机只是运行至完成，然后处于休眠状态，直到另一个事件到达。）还请注意，通常你可以通过将较长的 RTC 步骤分解为较短的步骤（例如，使用第 5 章中描述的“Reminder”状态模式）来使任务级响应尽快。

### 1.8.2 QK 抢占式内核

在某些情况下，将长 RTC 步骤分解为足够短的片段可能非常困难，因此非抢占式“香草”内核的任务级响应可能太长。一个示例系统可能是 GPS 接收器。此类接收器在定点 CPU 上执行大量浮点数运算以计算 GPS 位置。同时，GPS 接收器必须跟踪 GPS 卫星信号，这涉及在亚毫秒间隔内关闭控制回路。事实证明，将定位修复计算分解为足够短的 RTC 步骤以允许可靠信号跟踪并不容易。

但是，状态机执行的 RTC 语义并不意味着状态机必须在 RTC 步骤期间独占 CPU。抢占式内核可以在长 RTC 步骤中间执行上下文切换，以允许更高优先级的活动对象运行。只要活动对象不共享资源，它们就可以并发运行并独立完成其 RTC 步骤（另请参见第 6 章第 6.3.3 节）。

QP 事件驱动平台包含一个名为 QK 的微型、完全抢占式、基于优先级的实时内核组件，专门用于以 RTC 方式处理事件。将 QP 配置为使用抢占式 QK 内核非常简单，但与任何完全抢占式内核一样，你必须非常小心活动对象之间共享的任何资源。5 “Fly ’n’ Shoot”示例被特意设计为避免活动对象之间的任何资源共享，因此应用程序代码无需做任何更改即可在 QK 抢占式内核或任何其他抢占式内核/RTOS 上运行。随附代码在以下目录中包含“Fly ’n’ Shoot”示例：<qdp>\qpc\examples\80x86\qk\tcpp101\game\. 你可以在任何标准 Windows PC 的 DOS 控制台中执行此示例。

### 1.8.3 传统 OS/RTOS

QP 还可以与传统操作系统（OS）（如 Windows 或 Linux）或几乎任何实时操作系统（RTOS）一起工作，以利用现有的设备驱动程序、通信协议栈和其他中间件。

QP 包含一个平台抽象层（PAL），使将 QP 适应几乎任何操作系统变得容易。经过精心设计的 PAL 允许通过重用任何提供的中断管理、消息队列和内存分区设施，与底层 OS/RTOS 紧密集成。我将在第 8 章中介绍 QP 的移植。

## 1.9 与传统方法的比较

“Fly ’n’ Shoot”游戏的行为与随 Luminary Micro Stellaris EV-LM3S811 评估套件提供的源代码中的 Quickstart 应用程序几乎完全相同（这是有意为之）。本节我希望比较 Quickstart 应用程序所代表的传统方法与“Fly ’n’ Shoot”游戏中体现的基于状态机的解决方案。

图 1.11(A) 以示意图形式显示了 Quickstart 应用程序的流程图；图 1.11(B) 显示了在协作式“香草”内核上运行的“Fly ’n’ Shoot”游戏的流程图。在最高层面上，流程图相似，因为它们都由围绕整个处理的无限循环组成。但是，在两种情况下，主循环的内部结构非常不同。如粗体所示


在流程图的线条中，Quickstart 应用程序将大部分时间花在紧凑的“事件循环”中，这些循环设计用于忙等待某些事件，例如屏幕更新事件。相比之下，“Fly ’n’ Shoot”应用程序将大部分时间花在主循环中。QP 框架将任何可用事件分派给适当的状态机，状态机处理事件并快速返回主循环，而不会在内部等待事件。

![](img/7492738fd56bd2632c3f3134e0cf0873_84_0.png)

图 1.11：Quickstart 应用程序 (A) 和“Fly ’n’ Shoot”示例 (B) 中的控制流。粗线表示代码中最常被执行的路径。

与“Fly ’n’ Shoot”示例相比，Quickstart 应用程序的控制流要复杂得多，因为传统解决方案非常针对手头的问题，而状态机方法是通用的。Quickstart 应用程序的结构非常类似于传统的顺序程序，试图从头到尾保持控制。应用程序会不时暂停以忙等待某个事件，而代码通常无法处理它选择等待的事件之外的任何其他事件。所有这些都导致设计缺乏灵活性。添加新事件很困难，因为中间代码的整个结构设计为仅接受非常特定的事件，需要进行重大更改才能容纳新事件。此外，在忙等待屏幕更新事件（相当于“Fly 'n' Shoot”示例中的 `TIME_TICK` 事件）时，应用程序对任何其他事件都不响应。任务级响应难以描述，通常取决于事件类型。通过对现有事件进行硬编码等待建立的时序可能不适用于新事件。

相比之下，“Fly 'n' Shoot”应用程序具有更简单的控制流，完全是事件驱动且完全通用的（参见图 1.11(B)）。每个活动对象组件的上下文表示为状态机的当前状态，而不是代码中的某个位置。这样，在代码中与当前上下文对应的某些位置周围挂在紧凑的“事件循环”中就不再必要。相反，状态机会以非常高效的方式将上下文记住为一个小数据项（*状态变量*；参见第 3 章）。处理每个事件后，状态机可以返回到设计为通用处理各种事件的公共事件循环。对于每个事件，状态机会自然地从中断处继续，并在必要时进入下一个状态。在这种设计中，添加新事件很容易，因为状态机随时可以响应任何事件。与传统应用程序相比，基于事件驱动和状态机的应用程序在灵活性和对变化的适应能力上无可比拟。

注意

通用事件循环也可以非常容易地检测到没有可用事件的情况，在这种情况下，QP 框架会调用 `QF_onIdle()` 函数（参见图 1.11(B)）。此回调函数设计为可针对应用程序进行自定义，是将 CPU 置于低功耗睡眠模式以节省电源的理想位置。相比之下，传统方法没有提供任何单一位置来转换到低功耗睡眠模式，因此对于实现真正的低功耗设计要不友好得多。

## 1.10 总结

如果你以前从未做过事件驱动编程，那么“Fly 'n' Shoot”游戏的内部结构肯定会对你构成巨大的范式转变。事实上，我希望它真的能让你大开眼界，因为否则我不确定你是否真正理解了事件驱动程序与传统顺序代码相比控制的完全反转。这种控制反转，被称为好莱坞原则（不要打电话给我们，我们会打电话给你），让许多新手感到困惑，他们常常觉得它“令人困惑”、“倒退”或“奇怪”。

“Fly ’n’ Shoot”游戏绝非大型应用程序，但同时它也绝非 _简单的_。如果你第一次阅读时没有完全理解，不必担心。在即将到来的章节中，我将更深入地探讨状态机设计和编码技术。在第二部分中，我将讨论 QF 实时框架的特性、实现和移植。

本章的主要目标只是向你介绍事件驱动范式和现代状态机，以说服你这些强大的概念直接在 C 或 C++ 中实现并不特别困难。确实，我希望你注意到，实际编写非平凡的“Fly ’n’ Shoot”游戏根本不是什么大问题。你只需要知道一些用于编写状态机的千篇一律的规则，并熟悉一些用于实现操作的框架服务。

虽然编码最终基本不是问题；但编程工作的大部分精力都花在了应用程序的 _设计_ 上。到此为止，我希望“Fly ’n’ Shoot”示例能帮助你了解该方法的整体情况。在事件驱动模型下，程序结构分为两大类：事件和状态机组件（活动对象）。事件表示某件有趣事情的发生。状态机将对事件的反应编码，这些反应通常既取决于事件的性质，也取决于组件的状态。虽然事件通常来自程序外部，例如“Fly ’n’ Shoot”游戏中的时间刻度或按钮按下，但事件也可以由程序本身在内部生成。例如，Mine 组件在检测到与 Missile 或 Ship 发生碰撞时会生成通知事件。

事件驱动程序通过不断检查可能的事件来执行，当检测到事件时，将事件分派给适当的状态机组件（参见图 1.11(B)）。为了使这种方法有效，必须连续且频繁地检查事件。这意味着状态机必须快速执行，以便程序能回到检查事件的状态。为了满足这一要求，状态机不能进入忙等待较长时间或不确定时间的条件。最常见的例子是状态处理程序函数内部的 while 循环，其中终止条件不受程序控制——例如，按钮按下。这种程序结构，即无限循环，被称为“阻塞”代码，⁶ 你在 Quickstart 应用程序中看到了它的示例（参见图 1.11(A)）。为了使事件驱动编程模型有效，你只能编写“非阻塞”代码 [Carryer 05]。

最后，“Fly 'n' Shoot”示例演示了名为 QP 的事件驱动平台的使用，QP 是一组用于构建事件驱动应用程序的组件集合。QF 实时框架组件通过调用应用程序代码（而非相反）体现了好莱坞原则。这种安排在事件驱动系统中非常典型，类似于 QF 的应用程序框架是当今市场上几乎每个设计自动化工具的核心。

QF 框架在“Fly 'n' Shoot”游戏中以最简单的配置运行，即 QF 在没有任何操作系统的裸机目标处理器上运行。QF 还可以配置为与名为 QK 的内置抢占式实时内核一起工作（参见第 10 章），或轻松移植到几乎任何传统 OS 或 RTOS（参见第 8 章）。事实上，你可以将 QF 框架本身视为一种高级、事件驱动的实时操作系统。

⁶ 在多任务操作系统的上下文中，“阻塞”代码对应于等待信号量、事件标志、消息邮箱或其他此类操作系统原语。

## UML 状态机速成课

我们真正需要帮助的一个地方是优化 IF-THEN-ELSE 构造。大多数程序一开始结构相当良好。随着 bug 的发现和功能的添加，IF 和 ELSE 被不断添加，直到没有人真正清楚数据如何通过函数。美化打印有帮助，但并不能减少 15 个嵌套 IF 语句的复杂性。
—Jack Ganssle，“断点”，ESP 杂志，1991 年 1 月

传统的顺序程序可以结构化为单一控制流，使用循环和嵌套函数调用等标准构造。此类程序将大部分执行上下文表示在程序计数器的位置、过程调用树以及分配在栈上的临时变量中。

相比之下，事件驱动程序需要一系列细粒度的事件处理程序函数来处理事件。这些事件处理程序函数必须快速执行并始终返回主事件循环，因此无法在调用树和程序计数器中保留上下文。此外，所有栈变量在单独事件处理程序之间的调用中都会消失。因此，事件驱动程序严重依赖静态变量来在一次事件处理程序调用到下一次调用之间保留执行上下文。

因此，事件驱动编程最大的挑战之一在于管理表示为数据的执行上下文。这里的主要问题是，上下文数据必须以某种方式反馈到事件处理程序代码的控制流中，以便每个事件处理程序只能执行当前上下文中适当的操作。传统上，这种对上下文的依赖往往会导致深度嵌套的 if-else 构造，这些构造根据上下文数据引导控制流。




如果你能消除这些条件分支中的哪怕一小部分（a.k.a. “spaghetti” 代码），软件将更容易理解、测试和维护，代码中蜿蜒执行路径的数量将大幅下降，通常下降几个数量级。基于 *状态机* 的技术能够恰好实现这一点——大幅减少代码中的不同路径，并简化每个分支点测试的条件。

本章我简要介绍 UML 状态机，它们代表了这些技术长期演进中的当前最先进水平。我的意图并非要对 UML 状态机进行完整、正式的讨论——官方 OMG 规范 [OMG 07] 已全面且正式地涵盖了这一点。相反，本章的目标是通过建立基本术语、引入基本符号¹ 和澄清语义来奠定基础。本章仅限于那些可以说是最基本的状态机特征的一个子集。重点在于 UML 状态机在实际日常编程中的作用，而非数学抽象。

### 2.1 事件-动作范式的过度简化

当前构建事件驱动软件的主导方法是无处不在的“事件-动作”范式，其中事件直接映射为响应时应执行的代码。事件-动作范式是理解状态机的重要垫脚石，因此在本节中我简要描述其在实践中的工作方式。

我将使用图形用户界面（GUI）领域的一个示例，因为 GUI 是典型的事件驱动系统。在书籍 *使用状态图构建用户界面* [Horrocks 99] 中，Ian Horrocks 讨论了一个随 Microsoft Visual Basic 作为示例程序分发的数百万份简单 GUI 计算器应用程序，他在其中发现了许多严重问题。正如 Horrocks 所指出的，此分析的目的并非批评这个特定程序，而是识别其构建中所使用的一般原则的缺陷。

当你启动 Visual Basic 计算器（可从配套网站获取，位于目录 `<qp>\resources\vb\calc.exe` 中）时，你肯定会发现大多数时候它能正确地进行加、减、乘、除运算（参见图 2.1(A)）。

有什么不喜欢的？不过，再多玩一会儿程序，你就会发现许多边界情况，计算器在这些情况下会提供误导性结果、冻结或彻底崩溃。

NOTE
Ian Horrocks 在仅测试一小时后就在 Visual Basic 计算器中发现了 10 个严重错误。尝试找出其中至少一半。

例如，Visual Basic 计算器经常在 "-" 事件上出现问题，只需尝试以下操作序列：2, -, -, -, 2, =。应用程序会因运行时错误而崩溃（参见图 2.1(B)）。这是因为同一个按钮 (-) 既用于对数字取负，也用于输入减法运算符。因此，"-" 按钮单击事件的正确解释取决于其发生的上下文或模式。同样，CE（取消输入）按钮偶尔会出错——尝试 2, x, CE, 3, =，并观察 CE 没有任何效果，尽管它似乎从显示屏中取消了 2 的输入。同样，CE 在取消操作数时与取消运算符时的行为应该不同。事实证明，该应用程序始终以相同的方式处理 CE 事件，无论上下文如何。到这一点，你可能已经注意到一种新兴模式。

![](img/7492738fd56bd2632c3f3134e0cf0873_90_0.png)

![](img/7492738fd56bd2632c3f3134e0cf0873_90_1.png)

图 2.1：崩溃前的 Visual Basic 计算器 (A) 和运行时错误崩溃后的计算器 (B)。

这并不是说 Visual Basic 计算器不尝试处理上下文。恰恰相反，如果你查看计算器代码（可从配套网站获取，位于目录 <op>\resources\vb\calc.frm 中），你会发现管理上下文实际上是该应用程序的主要关注点。代码中充斥着大量仅服务于一个目的的全局变量和标志：处理上下文。例如，DecimalFlag 表示已输入小数点，OpFlag 表示待处理的操作，LastInput 表示上一次按钮按下事件的类型，NumOps 表示操作数的数量，等等。使用这种表示方式，计算的上下文被歧义地表示，因此很难准确判断应用程序在任何给定时间处于哪种模式。实际上，该应用程序没有单一操作模式的概念，而是由全局变量和标志的值决定的一组紧密耦合且重叠的操作条件。

清单 2.1 显示了条件逻辑，其中运算符事件（+、-、* 和 /）的事件处理程序过程试图确定 –（减号）按钮单击应被视为取负还是减法。

```
Listing 2.1 Fragment of Visual Basic code that attempts to determine whether the – (minus) button-click event should be treated as negation or subtraction

Private Sub Operator_Click(Index As Integer)
    .
    .
    Select Case NumOps
        Case 0
            If Operator(Index).Caption = "-" And LastInput <> "NEG" Then
                Readout = "-" & Readout
                LastInput = "NEG"
            End If
        Case 1
            Op1 = Readout
            If Operator(Index).Caption = "-" And LastInput <> "NUMS" And
                OpFlag <> "*" Then
                Readout = "-"
                LastInput = "NEG"
            End If
    . . .
```

清单 2.1 所示方法至少有三个原因成为“边界情况”行为（a.k.a. 错误）的温床：

- 它总会导致复杂的条件逻辑（a.k.a. “spaghetti” 代码）。
- 每个分支点都需要计算复杂的表达式。
- 在不同模式之间切换需要修改许多变量，这很容易导致不一致。

像清单 2.1 中所示的那种散布在代码中的复杂条件表达式，在运行时评估起来不仅不必要地复杂且代价高昂。即使是经验丰富的程序员，也非常难以正确编写，正如 Visual Basic 计算器中仍然潜伏的错误所证明的那样。这种方法具有欺骗性，因为它起初看起来运行良好，但随着问题复杂度的增加，它无法扩展。显然，该计算器应用程序（总共只有七个事件处理程序和大约 140 行包含注释的 Visual Basic 代码）仅足够复杂，以至于使用这种方法难以正确实现。

刚刚概述的缺陷根源在于事件-动作范式的过度简化。我希望，Visual Basic 计算器示例清楚地说明，单靠事件本身并不能确定响应该事件应执行的操作。当前上下文至少同样重要。然而，普遍的事件-动作范式仅认识到对事件类型的依赖，而将上下文的处理留给了大多临时性的技术，这些技术很容易退化为 spaghetti 代码。

### 2.2 基本状态机概念

事件-动作范式可以扩展，以明确包含对执行上下文的依赖。事实证明，大多数事件驱动系统的行为可以划分为相对较少的块，其中每个单独块内的事件响应确实仅取决于当前事件类型，而不再取决于过去事件的序列（上下文）。换句话说，事件-动作范式仍然被应用，但仅在每个单独块内局部应用。

基于这一想法对行为进行建模的一种常见且直观的方法是通过有限状态机（FSM）。在这种形式主义中，“行为块”称为状态，行为的改变（即对任何事件的响应改变）对应于状态的改变，称为状态转换。FSM 是指定系统整体行为约束的一种高效方式。处于某个状态意味着该


系统只响应所有允许事件的一个子集，只产生可能响应的一个子集，并且直接将状态转换为所有可能状态的一个子集。

FSM 的概念在编程中很重要，因为它使事件处理明确取决于事件类型和系统的执行上下文（状态）。正确使用时，状态机成为一个强大的“面条代码消除器”，大幅减少代码中的执行路径数量，简化每个分支点测试的条件，并简化不同执行模式之间的转换。

### 2.2.1 状态

状态能非常高效地捕获系统历史的相关方面。例如，当你在键盘上敲击一个键时，生成的字符代码将是大写或小写字符，具体取决于 Caps Lock 是否处于活动状态。2 因此，键盘的行为可以分为两个部分（状态）："默认" 状态和 "caps_locked" 状态。（大多数键盘实际上都有一个 LED 指示灯，指示键盘处于 "caps_locked" 状态。）键盘的行为仅取决于其历史的某些方面，即 Caps Lock 键是否已被按下，而不取决于例如之前按下了多少个以及确切是哪些其他键。状态可以抽象掉所有可能的（但无关的）事件序列，只捕获相关的序列。

将这一概念与编程相关联，这意味着：与其在大量变量、标志和复杂逻辑中记录事件历史，不如主要依赖一个状态变量，该变量只能采用有限数量的预先确定的值（例如，键盘的情况有两个值）。状态变量的值在任何给定时间都清晰地定义了系统的当前状态。状态的概念将代码中识别执行上下文的问题简化为仅测试状态变量，而不是许多变量，从而消除了大量条件逻辑。实际上，在除最基本的状态机实现技术之外的所有技术中，例如第 3 章讨论的“嵌套 switch 语句”技术，甚至对状态变量的显式测试也从代码中消失了，这进一步减少了“面条代码”（你将在后面的第 3 章和第 4 章中体验到这种效果）。此外，在不同状态之间切换也大大简化了，因为你只需要重新赋值一个状态变量，而不是以自洽的方式更改多个变量。

2 此时请忽略 Shift、Ctrl 和 Alt 键的影响。

### 2.2.2 状态图

FSM 具有状态图形式的富有表现力的图形表示。这些图是有向图，其中节点表示状态，连接器表示状态转换。³

例如，图 2.2 显示了与计算机键盘状态机对应的 UML 状态转换图。在 UML 中，状态表示为带有状态名称标签的圆角矩形。转换表示为箭头，标记为触发事件，后面可选地跟随执行动作的列表。初始转换源自实心圆，并指定系统首次启动时的起始状态。每个状态图都应该有这样的转换，它不应该带有标签，因为它不是由事件触发的。初始转换可以有关联的动作。

![](img/7492738fd56bd2632c3f3134e0cf0873_94_0.png)

图 2.2：表示计算机键盘状态机的 UML 状态图。

### 2.2.3 状态图与流程图的对比

状态机形式主义的新手经常将状态图与流程图混淆。UML 规范（OMG 07）在这方面没有帮助，因为它将活动图归入状态机包。活动图本质上是精巧的流程图。

³ 附录 B 包含了本书中使用的图形符号的简明摘要，包括状态转换图。

图 2.3 展示了状态图与流程图的对比。状态机（面板 (A））响应显式触发器执行动作。相比之下，流程图（面板 (B））不需要显式触发器，而是在其图中自动从一个节点过渡到下一个节点，在活动完成后即发生。

![](img/7492738fd56bd2632c3f3134e0cf0873_95_0.png)

图 2.3：(A) 状态机（状态图）与 (B) 活动图（流程图）的对比。

从图形上看，与状态图相比，流程图颠倒了顶点和弧的含义。在状态图中，处理与弧（转换）相关联，而在流程图中，它与顶点相关联。当状态机处于等待事件发生的状态时，它处于空闲状态。当流程图处于节点时，它正忙于执行活动。图 2.3 试图通过将状态图的弧与流程图的处理阶段对齐，来展示这种角色的颠倒。

你可以将流程图比作制造业中的装配线，因为流程图描述了某项任务从开始到结束的进展（例如，编译器将源代码输入转换为目标代码输出）。状态机通常没有这种进展的概念。例如，计算机键盘在 "caps_locked" 状态下并不比在 "默认" 状态下处于更高级的阶段；它只是对事件做出不同的反应。状态机中的状态是指定特定行为的一种高效方式，而不是处理阶段。

状态机与流程图之间的区别尤其重要，因为这两个概念代表了两种截然相反的编程范式：事件驱动编程（状态机）和转换式编程（流程图）。如果不不断思考可用事件，你就无法设计出有效的状态机。相比之下，对于流程图来说，事件只是次要问题（如果有的话）。

### 2.2.4 扩展状态机

对软件系统状态的一种可能解释是：每个状态代表整个程序内存的一组不同的有效值。即使对于只有少数基本变量的简单程序，这种解释也会导致天文数字般的状态数量。例如，一个 32 位整数就可能贡献超过 40 亿个不同的状态。显然，这种解释不切实际，因此程序变量通常与状态解耦。相反，系统的完整条件（称为*扩展状态*）是定性方面（状态）和定量方面（扩展状态变量）的组合。在这种解释下，变量的变化并不总是意味着系统行为定性方面的变化，因此不会导致状态的改变 [Selic-94]。

带有变量的状态机称为*扩展状态机*。扩展状态机可以将底层形式主义应用于比不包含扩展状态变量时更复杂的问题。例如，假设键盘的行为取决于迄今为止在其上输入的字符数量，并且在，比如说，1000 次按键后，键盘会损坏并进入最终状态。要在没有内存的状态机中建模此行为，你需要引入 1000 个状态（例如，在 state123 中按下一个键会导致 state124，以此类推），这显然是不切实际的方案。或者，你可以构建一个带有 *key_count* 递减计数器变量的扩展状态机。计数器将初始化为 1000，并且每次按键都会递减，而不会改变状态。当计数器达到零时，状态机将进入最终状态。

图 2.4 的状态图是*扩展状态机*的示例，其中系统的完整条件（称为*扩展状态*）是定性方面——“状态”——和定量方面——扩展状态变量（例如递减计数器 *key_count*）的组合。在扩展状态机中，变量的变化并不总是意味着系统行为定性方面的变化，因此并不总是导致状态的改变。




扩展状态机的明显优势是灵活性。例如，将“廉价键盘”的寿命从1,000次按键延长到10,000次按键，根本不会使扩展状态机变得复杂。所需的唯一修改就是更改初始转换中key_count递减计数器的初始化值。

![](img/7492738fd56bd2632c3f3134e0cf0873_97_0.png)

图 2.4：带有扩展状态变量key_count和各种守卫条件的“廉价键盘”扩展状态机。

#### 2.2.5 守卫条件

然而，扩展状态机的这种灵活性是有代价的，因为扩展状态的“定性”方面和“定量”方面之间存在复杂的耦合。这种耦合通过附加到转换上的守卫条件发生，如图 2.4 所示。

守卫条件（或简称守卫）是基于扩展状态变量和事件参数的值动态求值的布尔表达式（有关事件和事件参数的讨论见下一节）。守卫条件通过仅在求值为真时启用操作或转换、在求值为假时禁用它们来影响状态机的行为。在UML表示法中，守卫条件显示在方括号中（例如，[key_count == 0]）。

需要守卫条件是向状态机形式主义添加内存（扩展状态变量）的直接后果。谨慎使用时，扩展状态变量和守卫条件构成了一种极其强大的机制，可以极大地简化设计。但不要被花哨的名称（“守卫”）和简洁的UML表示法所迷惑。当你实际编写扩展状态机时，守卫条件就会变成你最初使用状态机想要消除的那些相同的IF和ELSE。如果它们太多，你就会发现自己回到了原点（“意大利面条”），此时守卫条件实际上接管了系统中所有相关条件的处理。

的确，滥用扩展状态变量和守卫条件是基于状态机的设计中架构腐化的主要机制。通常，在日常的开发斗争中，尤其是对状态机形式主义不熟悉的程序员来说，添加又一个扩展状态变量和又一个守卫条件（另一个if或另一个else）似乎非常诱人，而不愿将相关行为提取为系统的新定性方面——即状态。根据我一线开发的经验，这种架构腐化的可能性与添加或删除状态所涉及的开销（实际或感知到的）成正比。（这就是我不太喜欢我在第3章中描述的流行状态表技术来实现状态机的原因，因为添加新状态需要在表中添加并初始化整个新列。）

成为一名高效的状态机设计师的主要挑战之一，是培养对哪些行为部分应被捕获为“定性”方面（“状态”）以及哪些元素最好留作“定量”方面（扩展状态变量）的感觉。一般来说，你应该主动寻找机会，将事件历史（发生了什么）捕获为系统的“状态”，而不是将此信息存储在扩展状态变量中。例如，Visual Basic计算器使用扩展状态变量DecimalFlag来记住用户输入了小数点，以避免在同一个数字中输入多个小数点。然而，更好的解决方案是观察到，输入小数点实际上会导致一个不同的状态“entering_the_fractional_part_of_a_number”，在该状态下，计算器忽略小数点。这种解决方案之所以更优，有多种原因。次要原因是它消除了一个扩展状态变量以及初始化和测试它的需求。更重要的原因是，基于状态的解决方案更健壮，因为上下文信息仅在非常局部的范围内使用（仅在此特定状态中），并在变得不相关时立即被丢弃。一旦数字正确输入，对于计算器的后续操作来说，该数字是否有小数点就不再重要了。状态机会转移到另一个状态，并自动“忘记”先前的上下文。另一方面，DecimalFlag扩展状态变量会“闲置”很长时间，即使在信息变得不相关（甚至可能过时）之后也是如此。

更糟糕的是，在输入另一个数字之前，你绝不能忘记重置DecimalFlag，否则该标志将错误地指示用户确实曾经输入过小数点，但这可能发生在前一个数字的上下文中。

将行为捕获为定量的“状态”也有其缺点和局限性。首先，状态机中的状态和转换拓扑必须是静态的，并在编译时固定，这可能过于受限且缺乏灵活性。当然，你可以轻松设计出在运行时会自行修改的“状态机”（当你尝试将“意大利面条”代码重新编写为状态机时，这往往正是实际发生的情况）。然而，这就像编写自修改代码，在编程早期确实如此做过，但很快就被普遍认为是个坏主意。因此，“状态”只能捕获事先已知且未来不太可能改变的行为的静态方面。

例如，将计算器中输入小数点捕获为单独的状态“entering_the_fractional_part_of_a_number”是可以的，因为一个数字只能有一个小数部分，这既是事先已知的，也不太可能在未来发生变化。然而，在没有扩展状态变量和守卫条件的情况下实现“廉价键盘”在实际中几乎是不可能的。这个例子指出了定量“状态”的主要弱点，即它根本无法存储太多信息（例如按键计数的广泛范围）。因此，扩展状态变量和守卫条件是为状态机增加额外运行时灵活性的机制。

#### 2.2.6 事件

从最一般的意义上讲，事件是时间和空间中对系统有意义的发生。严格来说，在UML规范中，术语“事件”指的是发生的类型，而不是该发生的任何具体实例[OMG 07]。例如，Keystroke是键盘的一个事件，但每次按键都不是事件，而是Keystroke事件的一个具体实例。键盘的另一个感兴趣事件可能是Power-on，但明天10:05:36开机将只是Power-on事件的一个实例。

事件可以具有关联参数，使事件实例不仅能传达某个有趣事件的发生，还能传达关于该发生的定量信息。例如，在计算机键盘上按键生成的Keystroke事件具有关联参数，用于传达字符扫描代码以及Shift、Ctrl和Alt键的状态。

事件实例的生存时间长于生成它的瞬时发生，并可能将此发生传递给一个或多个状态机。一旦生成，事件实例将经历一个可包含最多三个阶段的处理生命周期。首先，当事件实例被接受并等待处理时，它被接收（例如，它被放置在事件队列上）。随后，事件实例被分发到状态机，此时它成为当前事件。最后，当状态机完成对事件实例的处理时，它被消耗。已消耗的事件实例不再可用于处理。

#### 2.2.7 操作和转换

当事件实例被分发时，状态机通过执行操作来响应，例如更改变量、执行I/O、调用函数、生成另一个事件实例或转换到另一个状态。与当前事件关联的任何参数值均可供由该事件直接引起的所有操作使用。

从一个状态切换到另一个状态称为*状态转换*，引起它的事件称为*触发事件*，或简称*触发器*。在键盘示例中，如果在按下Caps Lock键时键盘处于“default”状态，则键盘将进入“caps_locked”状态。但是，如果键盘已经处于“caps_locked”状态，按下Caps Lock将导致不同的转换——从“caps_locked”到“default”状态。在这两种情况下，按下Caps Lock都是触发事件。

在扩展状态机中，转换可以有一个守卫，这意味着只有当守卫求值为真时，转换才能“触发”。一个状态可以对同一个触发器有许多转换，只要它们的守卫不重叠；然而，当公共触发器发生时，这种情况可能会在守卫的求值顺序中造成问题。UML规范故意不规定任何特定顺序；相反，UML将负担放在设计师身上，要求设计师以一种方式设计守卫，使得它们的求值顺序无关紧要。实际上，这意味着守卫表达式不应有副作用，至少没有会改变具有相同触发器的其他守卫求值的副作用。

#### 2.2.8 运行至完成执行模型

所有状态机形式主义，包括UML状态图，都普遍假设状态机在处理完每个事件后才能开始处理下一个事件。这种执行模型称为*运行至完成*，或RTC。





在 RTC 模型中，系统以离散、不可分割的 RTC 步骤处理事件。新到达的事件不能中断当前事件的处理，必须存储（通常在事件队列中），直到状态机再次空闲。这些语义完全避免了单个状态机内部的任何并发问题。RTC 模型还绕过了处理与转换关联的动作时的概念问题，即在动作持续期间，状态机不处于明确定义的状态（处于两个状态之间）。在事件处理期间，系统无响应（不可观察），因此在此期间的不明确状态没有实际意义。

不过请注意，RTC 并不意味着状态机必须独占 CPU 直到 RTC 步骤完成。抢占限制仅适用于已经忙于处理事件的状态机的任务上下文。在多任务环境中，其他任务（与忙碌状态机的任务上下文无关）可以运行，可能会抢占当前正在执行的状态机。只要其他状态机之间不共享变量或其他资源，就不存在并发风险。

RTC 处理的关键优势在于简单性。其最大的缺点是，状态机的响应性由其最长的 RTC 步骤决定。实现短 RTC 步骤通常会显著增加实时设计的复杂性。

## 2.3 传统 FSM 形式主义的 UML 扩展

虽然传统 FSM 是处理小型问题的绝佳工具，但也众所周知，即使对于中等复杂的系统，它们也往往会变得难以管理。由于被称为状态爆炸的现象，传统 FSM 的复杂度往往增长速度远快于其所描述的反应式系统的复杂度。这是因为传统状态机形式主义会导致重复。例如，如果你尝试用传统 FSM 表示第 2.1 节中介绍的 Visual Basic 计算器的行为，你会立即注意到，许多事件（例如，Clear 事件）在许多状态中都以相同的方式处理。然而，传统 FSM 没有捕捉这种共性的手段，需要在许多状态中重复相同的动作和转换。传统状态机缺少的机制是提取公共行为以便在许多状态中共享的机制。

4 将动作与转换关联的状态机被归类为 Mealy 机器。

5 状态机可以通过将 CPU 密集型处理分解为足够短的 RTC 步骤来提高响应性（另请参见第 5 章中的“提醒”状态模式）。

由 David Harel 在 20 世纪 80 年代发明的状态图形式主义 [Harel 87]，正好解决了传统 FSM 的这一缺陷。状态图提供了一种非常高效的行为共享方式，使得状态图的复杂度不再爆炸，而是倾向于忠实地表示其所描述的反应式系统的复杂度。显然，这种形式主义对嵌入式系统程序员（或任何使用事件驱动系统的程序员）来说是天赐之物，因为它使状态机方法真正适用于现实问题。

UML 状态机（也称为 UML 状态图 [OMG 07]）是 Harel 状态图的面向对象变体，并融合了 ROOMcharts 中定义的几个概念，ROOMcharts 是实时面向对象建模（ROOM）语言 [Selic+ 94] 中定义的状态图的一种变体。UML 状态图是兼具 Mealy 和 Moore 自动机特征的扩展状态机。在状态图中，动作通常同时取决于系统的状态和触发事件，如同 Mealy 自动机。此外，UML 状态图提供可选的入口和退出动作，这些动作与状态而非转换关联，如同 Moore 自动机。

### 2.3.1 反应式系统中的行为复用

所有反应式系统似乎都以类似的方式复用行为。例如，所有 GUI 的特有外观和感觉都源于同一种模式，Windows 大师 Charles Petzold 将其称为“终极钩子” [Petzold 96]。该模式巧妙地简单：GUI 系统首先将每个事件分发给应用程序（例如，Windows 调用应用程序内部的特定函数，将事件作为参数传递）。如果应用程序未处理，事件会流回系统。这建立了事件处理的层次顺序。从概念上讲，应用程序处于层次结构的较低级别，对每个事件都有优先处理权；因此，应用程序可以选择以任何方式响应。同时，所有未处理的事件都会流回更高级别（即 GUI 系统），在那里按照标准外观和感觉进行处理。这是一种差异化编程的示例，因为应用程序程序员只需编写与标准系统行为的差异部分。

### 2.3.2 层级嵌套状态

Harel 状态图通过将“终极钩子”模式与状态机形式主义相结合，将其推向了逻辑上的结论。状态图相对于经典 FSM 最重要的创新是引入了层级嵌套状态（这就是状态图也被称为层级状态机，或 HSM 的原因）。与状态嵌套相关的语义如下（参见图 2.5(A)）：如果系统处于嵌套状态 "s11"（称为子状态），它也（隐式地）处于周围状态 "s1"（称为超状态）。该状态机将尝试在状态 "s11" 的上下文中处理任何事件，从概念上讲，该状态处于层次结构的较低级别。但是，如果状态 "s11" 未规定如何处理该事件，则该事件不会像传统“扁平”状态机中那样被静默丢弃；相反，它会自动在超状态 "s1" 的更高级别上下文中处理。这就是系统同时处于状态 "s11" 和 "s1" 的含义。当然，状态嵌套不仅限于一级，事件处理的简单规则递归地应用于任何嵌套级别。

![](img/7492738fd56bd2632c3f3134e0cf0873_103_0.png)

图 2.5：层级嵌套状态的 UML 表示法 (A)，以及烤面包机的状态模型，其中状态 "toasting" 和 "baking" 共享从状态 "heating" 到 "door_open" 的公共转换 (B)。

包含其他状态的状态称为复合状态；相反，没有内部结构的状态称为简单状态或叶状态。当嵌套状态不被任何其他状态包含时，称为直接子状态；否则，称为传递嵌套子状态。

由于复合状态的内部结构可以任意复杂，任何层级状态机都可以被视为某个（更高级别）复合状态的内部结构。从概念上讲，将一个复合状态定义为状态机层次结构的终极根是很方便的。在 UML 规范中，每个状态机都有一个顶层状态（每个状态机层次结构的抽象根），它包含整个状态机的所有其他元素。这种包罗万象的顶层状态的图形呈现是可选的 [OMG 07]。

正如你所见，层级状态分解的语义旨在通过直接支持“终极钩子”模式来促进行为共享。子状态（嵌套状态）只需定义与超状态（周围状态）的差异。子状态可以通过简单地忽略通常被处理的事件来轻松复用其超状态的公共行为，这些事件随后会由更高级别的状态自动处理。这样一来，子状态可以与其超状态共享行为的所有方面。例如，在图 2.5(B) 所示的烤面包机状态模型中，状态“toasting”和“baking”共享一个公共转换 DOOR_OPEN 到“door_open”状态，该转换定义在它们的公共超状态“heating”中。

状态层次结构最常被强调的方面是抽象——一种应对复杂性的古老而强大的技术。与其同时面对复杂系统的所有方面，不如忽略（抽象掉）系统的某些部分。层级状态是隐藏内部细节的理想机制，因为设计师可以轻松地缩小或放大视图来隐藏或显示嵌套状态。虽然抽象本身并不减少整体系统复杂性，但它很有价值，因为它减少了你一次需要处理的细节数量。正如 Grady Booch [Booch 94] 所指出的：

> ... 我们仍然受限于一次能理解的事物数量，但通过抽象，我们使用语义内容越来越丰富的信息块。

无论抽象本身多么有价值，你都不能仅仅通过将复杂性隐藏在复合状态内部来逃避它。然而，复合状态不仅仅是隐藏复杂性，它们还通过强大的复用机制（“终极钩子”模式）主动降低复杂性。如果没有这种复用，即使系统复杂性适度增加，也常常导致状态和转换数量爆炸式增长。例如，如果将图 2.5(B) 的状态图转换为经典扁平状态机，6 你必须在两个地方重复一个转换（从 heating 到“door_open”）：作为从“toasting”到“door_open”的转换，以及从“baking”到“door_open”的转换。避免此类重复使得 HSM 能够与系统复杂性成比例地增长。随着被建模系统的增长，复用的机会也随之增加，从而抵消了传统 FSM 中典型的状态和转换的爆炸式增长。

6 这种转换总是可能的，因为 HSM 在数学上等价于经典 FSM。

### 2.3.3 行为继承

层级状态不仅仅是“将[嵌套]状态机组合在一起而没有额外语义” [Mellor 00]。事实上，层级状态具有


简单而深刻的语义。嵌套状态不仅仅是“一组事件适用于多个子状态时的极佳图表简化”[Douglass 99]。状态和转换数量的节省是真实的，并且远远超出了图表更简洁这一层面。换句话说，更简单的图表只是状态嵌套所实现的行为复用的副作用。

状态嵌套的根本特征源于抽象与层次的结合，这是降低复杂性的一种传统方法，在软件领域也称为继承。在面向对象编程（OOP）中，类继承的概念描述了对象类之间的关系。类继承描述了类之间的“是……”（is a ...）关系。例如，类Bird可能派生自类Animal。如果一个对象是鸟（Bird类的实例），它自动也是动物，因为所有适用于动物的操作（例如，进食、排泄、繁殖）也适用于鸟。但鸟更具专门性，因为它们拥有不适用于一般动物的操作。例如，flying()适用于鸟但不适用于鱼。

Gamma及其同事简洁地总结了类继承的优势 [Gamma+ 95]:

> 继承让你能够通过复用父类的功能，快速基于旧类定义新类。它允许通过差异来指定新类，而无需每次从头开始创建。它让你几乎免费地获得新实现，从祖先类继承大部分共同内容。

如前一节所示，继承的所有这些基本特征同样适用于嵌套状态（只需将单词class替换为state），这并不奇怪，因为状态嵌套基于与面向对象类继承相同的根本“是……”（is a ...）分类。例如，在烤面包机的状态模型中，状态“烘烤”嵌套在状态“加热”内。如果烤面包机处于“烘烤”状态，它自动处于“加热”状态，因为所有属于“加热”的行为也适用于“烘烤”（例如，加热器必须打开）。但“烘烤”更具专门性，因为它具有不适用于一般“加热”的行为。例如，设置烤面包颜色（浅或深）适用于“烘烤”但不适用于“烘焙”。

在嵌套状态的情况下，“是……”（is-a-kind-of）关系只需被替换为“处于……”（is-in-a-state）关系；除此之外，它是相同的根本分类。状态嵌套允许子类从其祖先（超状态）继承状态行为；因此，它被称为行为继承。

> > 注意
> >
> > 术语“行为继承”并非来自UML规范。还要注意，行为继承描述的是子状态与超状态之间的关系，你不应将其与应用于整个状态机的传统（类）继承混淆。

继承的概念在软件构建中是根本性的。类继承对于更好的软件组织和代码复用至关重要，这使其成为OOP的基石。同样，行为继承对于高效使用层次状态机（HSM）和行为复用至关重要，这使其成为事件驱动编程的基石。在第5章中，状态模式的小型目录展示了构建HSM以解决重复问题的方法。不出所料，行为继承在这些模式中都起着核心作用。

#### 2.3.4 状态的里斯科夫替换原则

将子状态与超状态之间的关系视为继承具有许多实际影响。也许最重要的是将里斯科夫替换原则（LSP）应用于状态层次结构。在其针对类的传统表述中，LSP要求子类可以自由替换其超类。这意味着子类的每个实例都应与超类的实例兼容，并且任何为超类实例设计的代码，如果改用子类的实例，也应继续正确工作。

由于行为继承只是一种特殊的继承，LSP也可以应用于嵌套状态，而不仅仅是类。针对状态推广的LSP意味着子状态的行为应与超状态一致。例如，烤面包机“加热”状态内嵌套的所有状态（例如，“烘烤”或“烘焙”）应共享“加热”状态的相同基本特征。特别是，如果处于“加热”状态意味着加热器已打开，那么没有任何子状态应该关闭加热器（而不退出“加热”状态）。关闭加热器并保持在“烘烤”或“烘焙”状态将与处于“加热”状态不一致，并表明设计不佳（违反LSP）。

遵守LSP可以让你构建更好（更正确）的状态层次结构，并高效利用抽象。例如，在符合LSP的状态层次结构中，你可以安全地缩小视图并在“加热”状态的更高层级上工作（从而抽象掉“烘烤”和“烘焙”的具体细节）。只要所有子状态都与其超状态一致，这种抽象就是有意义的。另一方面，如果子状态违反了处于超状态的基本假设，那么缩小视图并忽略子状态的具体细节将是不正确的。

#### 2.3.5 正交区域

层次状态分解可以被视为应用于状态的异或操作。例如，如果系统处于“加热”超状态（图2.5(B)），这意味着它要么处于“烘烤”子状态，要么处于“烘焙”子状态。这就是为什么“加热”超状态被称为OR状态。

UML状态图还引入了互补的AND分解。这种分解意味着复合状态可以包含两个或多个正交区域（在此上下文中，正交意味着独立），并且处于这样的复合状态意味着同时处于其所有正交区域中 [Harel+ 98]。

正交区域解决了当系统行为被分解为独立、并发活跃的部分时，状态数量组合式增加的常见问题。例如，除了主键盘外，计算机键盘还有一个独立的数字键盘。从之前的讨论中，回顾已识别的主键盘的两个状态：“默认”和“大写锁定”（图2.2）。数字键盘也可以处于两个状态——“数字”和“箭头”——具体取决于Num Lock是否激活。在标准分解中，键盘的完整状态空间是两个组件（主键盘和数字键盘）的笛卡尔积，包含四个状态：“默认-数字”、“默认-箭头”、“大写锁定-数字”和“大写锁定-箭头”。然而，这不自然，因为数字键盘的行为不依赖于主键盘的状态，反之亦然。正交区域允许你避免将独立行为作为笛卡尔积混合，而是将它们保持分离，如图2.6所示。

请注意，如果正交区域彼此完全独立，则其组合复杂度仅是累加的，这意味着建模系统所需的独立状态数量仅为 k + l + m + ... 的总和，其中 k、l、m、... 分别表示每个正交区域中的OR状态数量。另一方面，相互依赖的一般情况会导致乘法复杂度，因此一般来说，所需状态数量是 k x l x m x ... 的乘积。

![](img/7492738fd56bd2632c3f3134e0cf0873_108_0.png)

## 图 2.6：计算机键盘的两个正交区域（主键盘和数字键盘）。

然而，在大多数实际情况中，正交区域只是近似正交（即，它们并不独立）。因此，UML状态图提供了多种方式供正交区域进行通信并同步其行为。在这些丰富的（有时复杂）机制中，也许最重要的是，正交区域可以通过相互发送事件实例来协调其行为。

尽管正交区域意味着执行独立性（即某种并发），但UML规范并不要求为每个正交区域分配单独的执行线程（尽管可以这样实现）。事实上，最常见的是，正交区域在同一线程中执行。UML规范只要求设计者不要依赖事件实例被分发到相关正交区域的任何特定顺序。

> 注意
> 本书中描述的HSM实现（参见第4章）不直接支持正交区域。第5章描述了“正交组件”状态模式，该模式通过组合HSM来模拟正交区域。

#### 2.3.6 入口和退出动作

UML状态图中的每个状态可以具有可选的入口动作，这些动作在进入状态时执行，以及可选的退出动作，这些动作在退出


一个状态。进入和退出动作与状态相关联，而与转换无关。7 无论状态如何进入或退出，其所有进入和退出动作都将执行。由于这一特性，状态图表的行为类似于摩尔自动机。状态进入和退出动作的 UML 表示法是将保留字 "entry"（或 "exit"）放置在状态名称区域正下方，后跟正斜杠和任意动作列表（参见图 2.7）。

进入和退出动作的价值在于，它们提供了保证初始化和清理的手段，这非常类似于面向对象编程中的类构造函数和析构函数。例如，考虑图 2.7 中的 "door_open" 状态，它对应于烤面包机门打开时的行为。该状态有一个非常重要的安全关键要求：当门打开时，始终禁用加热器。8 此外，当门打开时，照亮烤箱的内部灯应该点亮。

当然，你可以通过在每个通往 "door_open" 状态的转换路径上添加适当动作（禁用加热器和打开灯光）来建模此类行为（用户可能在 "烘焙" 或 "烘烤" 期间，或者在烤箱根本不使用时的任何时刻打开门）。你也不应忘记在每个离开 "door_open" 状态的转换上熄灭内部灯。

![](img/7492738fd56bd2632c3f3134e0cf0873_109_0.png)

图 2.7：带有进入和退出动作的烤面包机状态机。

然而，这种解决方案会导致许多转换中动作的重复。更重要的是，考虑到状态机的变化，这种方法容易出错（例如，下一位正在开发新功能（如顶部上色）的程序员可能会简单地忘记在转换到 "door_open" 时禁用加热器）。

进入和退出动作允许你以更安全、更简单、更直观的方式实现所需行为。如图 2.7 所示，你可以指定从 "heating" 的退出动作禁用加热器，进入 "door_open" 的进入动作点亮烤箱灯，以及从 "door_open" 的退出动作熄灭灯。使用进入和退出动作优于将动作放置在转换上，因为它避免了转换上那些动作的重复，并消除了门打开时加热器仍然开启的基本安全隐患。退出动作的语义保证，无论转换路径如何，当烤面包机不处于 "heating" 状态时，加热器都将被禁用。

由于进入动作在每次进入关联状态时都会自动执行，它们通常决定操作条件或状态的身份，这很大程度上类似于类构造函数决定正在构建的对象的身份。例如，"heating" 状态的身份由加热器已打开这一事实决定。在进入 "heating" 的任何子类型之前，必须建立此条件，因为进入 "heating" 子状态（如 "toasting"）的进入动作依赖于 "heating" 超状态的正确初始化，并且仅执行相对此初始化的差异部分。因此，进入动作的执行顺序必须始终从最外层状态进行到最内层状态。

不出所料，此顺序与类构造函数被调用的顺序类似。类的构造始终从类层次结构的根开始，并经过所有继承层级，直到正在实例化的类。退出动作的执行（对应于析构函数调用）则按完全相反的顺序进行，从最内层状态开始（对应于最派生类）。

### 2.3.7 内部转换

非常常见的是，一个事件仅导致某些内部动作执行，但不会导致状态改变（状态转换）。在这种情况下，所有执行的动作共同构成内部转换。例如，当你在键盘上打字时，它通过生成不同的字符代码来响应。但是，除非你按下大写锁定键，否则键盘的状态不会改变（不发生状态转换）。在 UML 中，这种情况应使用内部转换来建模，如图 2.8 所示。内部转换的 UML 表示法遵循用于退出（或进入）动作的一般语法，只是内部转换不是标记为 entry（或 exit）一词，而是标记为触发事件（例如，参见图 2.8 中由 ANY_KEY 事件触发的内部转换）。

![](img/7492738fd56bd2632c3f3134e0cf0873_111_0.png)

图 2.8：带有内部转换的键盘状态机的 UML 状态图。

在没有进入和退出动作的情况下，内部转换将与自转换（目标状态与源状态相同的转换）相同。事实上，在经典的米利自动机中，动作仅与状态转换相关联，因此不改变状态而执行动作的唯一方式是通过自转换（在图 2.2 中描绘为有向环）。然而，在存在进入和退出动作的情况下（如 UML 状态图表中），自转换涉及退出和进入动作的执行，因此与内部转换有显著区别。

与自转换相反，内部转换绝不会导致执行进入或退出动作，即使内部转换是从比当前活动状态更高的层级继承的。从任何嵌套层级的超状态继承的内部转换，表现得就好像它们直接定义在当前活动状态中一样。

### 2.3.8 转换执行序列

状态嵌套与进入和退出动作相结合，与传统的有限状态机相比，显著复杂化了层次状态机中的状态转换语义。在处理分层嵌套状态和正交区域时，简单的“当前状态”术语可能会非常令人困惑。在层次状态机中，同一时刻可以有多个状态处于活动状态。如果状态机处于包含在复合状态中的叶子状态（该复合状态可能又包含在更高级别的复合状态中，以此类推），则所有直接或过渡性包含该叶子状态的复合状态也处于活动状态。此外，由于层次结构中的某些复合状态可能具有正交区域，当前活动状态实际上由一个状态树表示，该树从根处的单个顶层状态开始，一直到叶子处的单个简单状态。UML 规范将这样的状态树称为状态配置 [OMG 07]。

![](img/7492738fd56bd2632c3f3134e0cf0873_112_0.png)

图 2.9：状态转换中的状态角色。

在 UML 中，状态转换可以直接连接任何两个状态。这两个状态（可能是复合状态）被指定为转换的主源和主目标。图 2.9 显示了一个简单的转换示例，并解释了该转换中的状态角色。UML 规范规定，执行状态转换涉及按以下顺序执行以下动作 [OMG 07, 第 15.3.1.3 节]：

- 1. 计算与转换相关的守卫条件，仅当守卫条件计算结果为 TRUE 时才执行以下步骤。
- 2. 退出源状态配置。
- 3. 执行与转换相关的动作。
- 4. 进入目标状态配置。

在主源和主目标处于同一嵌套层级的简单情况下，转换序列易于理解。例如，图 2.9 中所示的转换 T1 会导致计算守卫条件 g()，随后执行动作序列：a(); b(); t(); c(); d(); 和 e()，假设守卫条件 g() 计算结果为 TRUE。

7 如果动作与转换相关联，则状态机被归类为米利机；如果动作与状态相关联，则被归类为摩尔机。UML 状态机同时具有米利机和摩尔机的特征。
8 通常，这种安全关键功能是（并且应该是）由机械联锁冗余保护的，但为了本次讨论，假设你需要完全在软件中实现它。




然而，在源状态和目标状态处于状态层次结构不同层级的一般情况下，可能不太明显需要退出多少层嵌套。UML 规范规定，转换涉及从当前活动状态（可能是主源状态的直接或传递子状态）退出所有嵌套状态，直到但不包括主源状态和主目标状态的最近公共祖先（LCA）状态。正如名称所示，LCA 是同时是源状态和目标状态的超状态（祖先）的最低复合状态。如前所述，退出动作的执行顺序始终是从最深层嵌套状态（当前活动状态）沿层次结构向上到 LCA，但不退出 LCA。例如，图 2.9 中状态“s1”和“s2”的 LCA(s1, s2) 是状态“s”。

进入目标状态配置从退出动作停止的层级开始（即，从 LCA 内部开始）。如前所述，入口动作必须从最高级状态开始，沿状态层次结构向下执行到主目标状态。如果主目标状态是复合状态，UML 语义规定使用局部初始转换递归“钻入”其子状态机。只有在遇到没有初始转换的叶状态后，目标状态配置才会完全进入。

### 注意

本书中描述的 HSM 实现（参见第 4 章）保留了退出源配置然后进入目标状态配置的基本顺序，但完全在源状态的上下文中执行与转换关联的动作，即在退出源状态配置之前执行。具体来说，实现的转换序列如下：

- 1. 计算与转换关联的守卫条件，仅当守卫计算结果为 TRUE 时才执行以下步骤。
- 2. 执行与转换关联的动作。
- 3. 原子性地退出源状态配置并进入目标状态配置。

例如，图 2.9 中显示的转换 T1 将导致计算守卫 g()，然后执行动作序列：t(); a(); b(); c(); d(); 和 e()，假设守卫 g() 计算结果为 TRUE。

UML 转换序列的一个大问题是，它要求在销毁源状态配置之后但创建目标状态配置之前执行与转换关联的动作。在状态机退出动作与 OOP 中析构函数的类比中，这种情况相当于在部分销毁对象后执行类方法。当然，这种操作在 OOP 中是非法的。事实证明，对于状态机来说，这也特别难以实现。

在源状态的上下文中执行与转换关联的动作要自然得多——与计算守卫条件的上下文相同。只有在守卫和转换动作执行后，才会退出源状态配置并原子性地进入目标状态配置。这样，状态机仅在稳定状态配置下可观察，即在转换之前或之后，而不是在中间。

#### 2.3.9 局部转换与外部转换

在 UML 2 之前，使用的唯一转换语义是外部转换，其中转换的主源始终被退出，转换的主目标始终被进入。UML 2 为了向后兼容保留了“外部转换”语义，但也引入了一种称为局部转换的新转换类型 [OMG 07, Section 15.3.15]。对于许多转换拓扑，外部转换和局部转换实际上是相同的。但是，如果主目标状态是主源的子目标，局部转换不会导致退出主源状态。此外，如果主目标是主源的超状态，局部状态转换不会导致退出和重新进入目标状态。

图 2.10 对比了局部（A）和外部（B）转换。在顶行中，您可以看到主源包含目标的情况。局部转换不会导致退出源，而外部转换会导致退出并重新进入源。

![](img/7492738fd56bd2632c3f3134e0cf0873_114_0.png)

图 2.10：局部（A）与外部转换（B）。QP 仅实现局部转换。

在图 2.10 的底行中，您可以看到目标包含源的情况。局部转换不会导致进入目标，而外部转换会导致退出并重新进入目标。

### 注意

本书第 4 章中描述的 HSM 实现（以及第一版中描述的 HSM 实现）仅支持 *局部* 状态转换语义。

#### 2.3.10 UML 中的事件类型

UML 规范定义了四种事件，每种事件都由特定的表示法区分。

- *信号事件* 表示接收特定（异步）信号。
  其格式是 `signal-name '(' comma-separated-parameter-list ')'`。
- *时间事件* 模拟特定截止时间的过期。它使用关键字 `after` 表示，后跟指定时间量的表达式。
  时间从将 TimeEvent 用作触发器的状态的进入点开始计算。
- *调用事件* 表示同步调用特定操作的请求。
  其格式是 `operation-name '(' comma-separated-parameter-list ')'`。
- *变化事件* 模拟在显式布尔表达式变为 TRUE 时发生的事件。它使用关键字 `when` 表示，后跟一个布尔表达式。

信号事件远远是最常见的事件类型（也是经典 FSM 中使用的唯一类型）。然而，即便如此，UML 规范通过允许指定的信号是另一个信号的子类，扩展了传统的 FSM 语义，从而导致多态事件触发。由给定信号事件触发的任何转换也会由从原始事件直接或间接派生的任何子事件触发。

### 注意

本书中描述的 HSM 实现（参见第 4 章）仅支持 SignalEvent 类型。第二部分中描述的实时框架还添加了对 TimeEvent 类型的支持，但 QF 中的 TimeEvent 需要显式武装和解除武装，这与 UML ‘after’ 表示法不兼容。由于其固有的复杂性和非常高的性能开销，不支持 SignalEvents 的多态事件触发。

#### 2.3.11 事件延迟

有时，事件会在特别不合适的时间到达，此时状态机处于无法处理该事件的状态。在许多情况下，事件的性质使得它可以（在一定限度内）推迟，直到系统进入另一个状态，此时它更好地准备处理原始事件。

UML 状态机提供了一种在状态中延迟事件的特殊机制。在每个状态中，您可以包含子句 ‘deferred / [event list]’。如果当前状态的延迟事件列表中发生了某个事件，该事件将被保存（延迟）以供将来处理，直到进入一个不在其延迟事件列表中列出该事件的状态。进入此类状态时，UML 状态机将自动调用任何不再延迟的保存事件，并将其视为刚刚到达一样进行处理。

### 注意

本书中描述的 HSM 实现（参见第 4 章）不直接支持 UML 风格的事件延迟。然而，第 5 章中介绍的“延迟事件”状态模式展示了如何通过显式延迟和调用事件，以一种成本低得多的方式近似此功能。

#### 2.3.12 伪状态

由于状态图最初作为一种可视化形式主义 [Harel 87] 开始，图中除了常规状态之外的一些节点被证明对于实现各种功能（或仅仅作为简写表示法）很有用。各种“管道齿轮”节点统称为伪状态。更正式地说，伪状态是一个抽象，它


涵盖状态机图中不同类型的瞬态顶点（节点）。UML 规范 [OMG 07] 定义了以下几种伪状态：

- 初始伪状态（显示为黑点）表示初始转换的源。在复合状态中，最多只能有一个初始伪状态。从初始伪状态发出的转换可以带有动作，但不能带有触发器或守卫条件。

- 选择伪状态（显示为菱形或空心圆）用于动态条件分支。它允许将转换拆分为多条出口路径，因此选择哪条路径可能取决于同一 RTC 步骤中先前执行的操作结果。

- 浅层历史伪状态（显示为带圈字母 H）是一种简写表示法，表示其包含状态中最近活动的直接子状态。进入浅层历史顶点的转换（称为转换到历史）等同于进入状态中最近活动子状态的转换。转换可以从历史连接器发出，以指定在复合状态尚无历史（从未活动过）时应进入的状态。

- 深层历史伪状态（显示为带圈 H*）与浅层历史类似，但它表示直接包含该伪状态的复合状态的完整、最近状态配置。

- 汇合伪状态（显示为黑点）是一种无语义的顶点，用于串联多个转换。汇合点就像瑞士军刀：它可以执行各种功能。汇合点既可用于合并多个入口转换（来自同一并发区域），也可用于将一个入口转换拆分为多个带有不同守卫条件的出口转换段。后一种情况实现了静态条件分支，因为使用汇合点要求在执行转换之前对所有守卫条件进行静态求值。

- 连接伪状态（显示为垂直条）用于合并来自不同正交区域源顶点的多个转换。

- 分叉伪状态（表示方式与连接伪状态相同）用于将一个入口转换拆分为两个或多个终止于不同正交区域的转换。

#### 2.3.13 UML 状态图与自动代码合成

UML 状态图提供了足够明确的语义，用于构建可执行的状态模型。事实上，市场上有几种设计自动化工具支持各种版本的状态图（参见侧边栏“支持状态图的设计自动化工具”）。商用设计自动化工具通常不仅能自动从状态图生成代码，还能在图形级别上对状态模型进行调试和测试 [Douglass 99]。

但是，自动代码生成到底意味着什么？更重要的是，此类基于状态图的工具实际生成什么样的代码？

许多人将自动代码合成理解为从问题规约说明生成解决问题的程序。基于状态图的工具无法提供这一点，因为状态图只是一种更高级（主要是可视化）的解决方案，而不是问题的规约说明。

就自动生成的代码而言，基于状态图的工具只能自主生成所谓的“管家代码” [Douglass 99]。建模者必须明确向工具提供所有特定于应用程序的代码，例如动作和守卫表达式。管家代码的作用是将各种动作和守卫表达式“粘合”在一起，以确保状态机按照状态图语义正确执行。例如，合成的代码通常处理事件排队、事件分发、守卫求值或转换链执行（包括适当状态的退出和进入）。几乎所有工具还包含某种实时框架（参见本书第二部分），该框架与底层操作系统紧密集成。

### 支持状态图的设计自动化工具

目前市场上可用的一些支持状态图的计算机辅助软件工程（CASE）工具如下（另见皇后大学 CASE 工具索引 [Queens 07]）：

- Telelogic Statemate, www.telelogic.com（该工具最初由 I-Logix, Inc. 开发，后于 2006 年被 Telelogic 收购，而 Telelogic 目前正在被 IBM 收购）
- Telelogic Rhapsody, www.telelogic.com
- Rational Suite Development Studio Real-Time, Rational Software Corporation, www.ibm.com/software/rational（Rational 于 2006 年被 IBM 收购）
- ARTISAN Studio, ARTISAN Software Tools, Ltd., www.artisansw.com
- Stateflow, The Mathworks, www.mathworks.com
- VisualState, IAR Systems, www.iar.com

#### 2.3.14 UML 状态图的局限性

状态图被发明为“复杂系统的可视化形式方法” [Harel 87]，因此从诞生之初，它们就与以状态图形式进行的图形表示密不可分。然而，重要的是要理解，层次状态机（HSM）的概念超越了任何特定的表示法，无论是图形还是文本。UML 规范 [OMG 07] 通过明确将状态机语义与表示法分开，使这一区别变得明显。

然而，UML 状态图的表示法并非纯粹可视化。任何非平凡的状态机都需要大量文本信息（例如，动作和守卫的规约）。UML 规范未定义动作和守卫表达式的确切语法，因此许多人使用结构化英语，或者更正式地，使用 C、C++ 或 Java 等实现语言中的表达式 [Douglass 99b]。在实践中，这意味着 UML 状态图表示法在很大程度上依赖于特定的编程语言。

尽管如此，状态图的大部分语义都严重偏向图形表示法。例如，状态图对处理顺序的表示很差，无论是守卫条件的求值顺序，还是向正交区域分发事件的顺序。UML 规范通过将责任放在设计师身上，要求其不依赖任何特定的排序，从而回避了这些问题。但是，如您在第 3 章和第 4 章中将看到，在实际实现 UML 状态机时，您始终可以完全控制执行顺序，因此 UML 语义施加的限制将是不必要的限制。同样，状态图需要大量的“管道装置”（伪状态，如连接点、分叉点、汇合点、选择点等）来以图形方式表示控制流。这些元素只不过是披着外衣的旧式流程图，而结构化编程技术早已证明流程图的重要性远不如以前。换句话说，与纯结构化代码相比，图形表示法在表示控制流方面并未增加多少价值。

9 您可以在 Brooks [Brooks 95] 中找到对流程图的批评。

这并非要批评状态图的图形表示法。事实上，它表达能力很强，几乎无法改进。我只是想指出纸笔图表的一些缺点和局限性。

UML 的表示法和语义确实是面向计算机化设计自动化工具的。在工具中表示的 UML 状态机不仅仅是状态图，而是一种图形和文本表示的混合体，它精确地捕捉了状态拓扑和动作。工具的用户可以获得同一状态机的多种互补视图，既有可视化的也有文本化的，而生成的代码只是众多可用视图中的一种。

#### 2.3.15 UML 状态机语义：一个详尽示例

非常丰富的 UML 状态机语义可能会让新手，甚至是相当有经验的设计师感到相当困惑。如果能为每个可能的转换生成确切的动作序列，从而确切知道*肯定*会执行哪些动作以及执行顺序，那该多好？

在本节中，我将展示图 2.11 所示的一个可执行分层状态机示例，它包含最多四层状态嵌套的所有可能转换拓扑。该状态机包含六个状态：“s1”、“s11”、“s12”、“s21”和“s211”。该状态机识别 A 到 I 共九个事件，您可以通过键盘输入大写或小写字母来生成这些事件。这些状态机的所有动作仅由向屏幕报告状态机状态的 printf() 语句组成。Windows 的可执行控制台应用程序位于目录 <qp>\<qp>\examples\80x86\dos\tcpp101\l\qhsmstst\dbg\ 中。应用程序名称为 QHSMSTST.EXE。

图 2.12 显示了 QHSMSTST.EXE 应用程序的一个运行示例。请注意窗口左侧括号中的行号，这些行号是为了参考而添加的。行 (1) 显示最顶层初始转换的效果。请注意以“S211-ENTRY”输出结束的进入动作和初始转换序列。向状态机注入事件从行 (2) 开始。每个生成的事件（显示为灰色背景）之后，都会跟随源状态配置的退出动作序列，然后是进入目标状态配置的进入动作和初始转换。从这些输出中，您始终可以确定转换处理的顺序以及活动状态（即最后进入的状态）。例如，在行 (2) 中注入事件 G 之前的活动状态是“s211”，因为这是上一行中最后进入的状态。





![](img/7492738fd56bd2632c3f3134e0cf0873_121_0.png)

图 2.11: 包含最多四层状态嵌套的所有可能状态转换拓扑的假设状态机。

![](img/7492738fd56bd2632c3f3134e0cf0873_121_1.png)

图 2.12: QHSMSTST.EXE 示例应用程序在命令窗口中运行。右侧括号中的行号是为了参考而添加的。

根据 UML 状态机的语义，在行 (2) 中注入的事件 G 的处理方式如下。首先，活动状态（“s211”）尝试处理该事件。然而，如图 2.11 的状态图所示，状态“s211”未规定如何处理事件 G。因此，该事件被传递给层次结构中的下一级更高状态，即状态“s21”。超状态“s21”规定了如何处理事件 G，因为它有一个由 G 触发的状态转换。状态“s21”执行与该转换关联的操作（在图 2.12 的行 (2) 中打印出“s21-G;”）。接下来，该状态执行退出源状态配置并进入目标状态配置的转换链。转换链从活动状态开始，通过越来越高的层次结构级别执行退出操作。接下来，目标状态配置以完全相反的顺序进入，即从状态层次结构的最高级别开始，一直到最低级别。从状态“s21”的转换 G 终止于状态“s1”。然而，转换链并不在转换的直接目标处结束，而是继续通过直接目标状态“s21”中定义的初始转换。最后，通过进入没有初始转换的状态“s11”来建立新的活动状态。

在图 2.12 的行 (3) 中，你可以看到状态图如何处理内部转换。当状态机处于状态“s11”时，注入事件 I。同样，活动状态未规定如何处理事件 I，因此将其传递给状态层次结构的下一级，即状态“s1”。状态“s1”在其内部转换区中定义了一个由 I 触发的内部转换；因此“s1”处理该事件（在行 (3) 中打印出“s1-I;”）。此时处理结束。在内部转换中，状态永远不会发生变化，即使该转换是从更高级别的状态层次结构继承的。

在 UML 状态机中，内部转换与自转换不同。图 2.12 的行 (4) 演示了这种差异。当注入事件 A 时，状态机处于状态“s11”。与内部转换的情况一样，活动状态“s11”未规定如何处理事件 A，因此将事件传递给超状态“s1”。超状态有一个由 A 触发的自转换，因此它执行与该转换关联的操作（在行 (4) 中打印出“s1-A;”）。然而，这次采用的是常规转换，这需要退出源状态配置并进入目标状态配置。

UML 状态图是扩展状态机，这意味着一般来说，状态机执行的操作还可以取决于扩展状态变量的值。例如，考虑在行 (5) 中注入的事件 D。活动状态“s11”具有转换 D，但该转换有一个守卫 [me->foo]。变量 me->foo 是图 2.11 中状态机的扩展状态变量。你可以看到，me->foo 在最顶层的初始转换上初始化为 0。因此，守卫 [me->foo]（即对 me->foo 与 0 进行测试）的求值结果为 FALSE。守卫条件暂时禁用了状态 "s11" 中的转换 D，其处理方式就好像状态 "s11" 根本没有定义该转换一样。因此，事件 D 被传递给下一级更高状态，即状态 "s1"。状态 "s1" 具有带有互补守卫 [!me->foo] 的转换 D。这一次，守卫的求值结果为 TRUE，并采用状态 "s1" 中的转换 D。如图所示，转换操作将扩展状态变量 me->foo 的值更改为 1。因此，当在行 (6) 中再次注入另一个事件 D 时，状态 "s11" 中转换 D 上的守卫条件 [me->foo] 的求值结果为 TRUE，并采用该转换，如图 2.12 的行 (6) 所示。

图 2.12 的行 (7) 演示了所有退出和进入操作始终会被执行，无论退出或进入路径如何。从 "s1" 的转换 C 的主要目标是 "s2"。主要目标状态中的初始转换“越过”子状态 "s21" 一直延伸到子状态 "s211"。然而，进入操作不会跳过进入 "s21"。这个示例演示了一个强大的概念：无论退出或进入路径的复杂性如何，都能保证清理源状态配置并保证初始化目标状态配置。

有趣的是，在分层状态机中，相同的转换可能导致不同的退出操作序列，具体取决于哪个状态继承了该转换。例如，在图 2.12 的行 (8) 和 (9) 中，事件 E 触发超状态 "s" 中定义的完全相同的状态转换。然而，行 (8) 和 (9) 中的响应不同，因为转换 E 从不同的状态配置触发——一次是在 "s211" 活动时（行 (8)），下一次是在 "s11" 活动时（行 (9)）。

最后，图 2.12 的行 (11) 和 (12) 演示了守卫条件也可用于内部转换。状态 "s2" 和 d 都定义了带有互补守卫条件的内部转换 I。在行 (11) 中，守卫 [!me->foo] 启用了状态 "s2" 中的内部转换。在行 (12) 中，相同的守卫禁用了 "s2" 中的内部转换，因此执行超状态 d 中定义的内部转换。

你可以通过向 QHSMSTST.EXE 应用程序注入各种事件并研究其输出，来了解更多关于 UML 状态机语义的内容。由于图 2.11 中的状态机专门设计为包含最多 4 层嵌套的所有可能状态转换配置，因此此示例几乎可以“回答”你关于状态图语义的所有问题。此外，你可以使用实际实现状态机的源代码（位于 `<qp>/qpc/examples\80x86\dos\tcpp101\qhsmst\qhsmst.c`）作为实现自己的状态图的模板。只需在图 2.11 的图表中查找适用的片段，并查看它们在 qhsmst.c 中的实现方式。

## 2.4 设计 UML 状态机

设计 UML 状态机，如同任何设计一样，并非一门严格的科学。通常这是一个迭代和增量的过程：设计一点，编写一点代码，测试一点，依此类推。通过这种方式，你可以以多种不同的方式趋于正确的设计，而且通常，多个正确的 HSM 设计都可以满足给定的问题规范。为集中讨论，这里我将带你完成一个 UML 状态机的设计，该状态机正确实现了类似本章开头使用的 Visual Basic 计算器的简单计算器的行为。显然，所展示的解决方案只是众多可能方案中的一种。

![](img/7492738fd56bd2632c3f3134e0cf0873_124_0.png)

图 2.13: 用作状态图示例模型的简单电子计算器。

### 2.4.1 问题规范

计算器（参见图 2.13）的大致操作如下：用户输入一个操作数，然后是一个运算符，接着是另一个操作数，最后单击等号按钮以获得结果。从编程角度来看，这意味着计算器需要解析数值表达式，这些表达式由以下 BNF 语法正式定义：

```
expression ::= operand1 operator operand2 '='
operand1   ::= expression | ['+' | '-'] number
operand2   ::= ['+' | '-'] number
number     ::= ( '0' | '1' | ... | '9' )* | '.' ( '0' | '1' | ... | '9' )*
operator   ::= '+' | '-' | '*' | '/'
```

问题不仅在于正确解析数值表达式，还在于要“即时”交互式地完成。用户可以随时提供任何符号，而不一定是当前上下文中语法允许的符号。由应用程序决定是否忽略此类符号。（此特定应用程序忽略无效输入。通常，更好的方法是首先通过禁用无效选项等方式主动防止生成无效输入。）此外，应用程序必须处理与解析表达式无关的输入，例如取消 (C) 或取消输入 (CE)。所有这些加起来构成了一个非平凡的问题，很难使用传统的事件-动作范式（参见第 2.1 节）甚至传统的（非分层）FSM 来解决。

### 2.4.2 高层设计

图 2.14 展示了阐述计算器状态图的初步步骤。在第一步（面板 (a)）中，状态机试图实现系统的主要功能（主要用例），即计算表达式：operand1 operator operand2 equals = ... 状态机从“operand1”状态开始，其功能是确保用户只能输入有效的操作数。显然，此状态需要一些内部子状态机来实现此目标，但我们暂时忽略它。退出“operand1”的标准是输入运算符（+、-、* 或 /）。然后状态图进入“opEntered”状态，计算器在该状态下等待第二个操作数。当用户单击数字（0 .. 9）或小数点时，状态机转换到“operand2”状态，该状态与“operand1”类似。最后，用户单击 =，此时计算器计算并显示结果。然后它转换回“operand1”状态，以准备进行另一次计算。

然而，图 2.14(A) 中的简单状态模型存在一个重大问题。在最后一步中，当用户单击 = 时，状态机无法直接转换到 "operand1"，因为这会擦除显示屏上的结果（以准备输入第一个操作数）。我们需要另一个状态 "result"，计算器在该状态下暂停以显示



![](img/7492738fd56bd2632c3f3134e0cf0873_126_0.png)

图 2.14: 构建计算器状态图的前两个步骤^10。

结果（图 2.14(B)）。在“结果”状态中，可能发生三种情况：（1）用户可能单击运算符按钮，将结果作为新计算的第一个操作数（参见计算器语法第 2 行中的递归产生式），（2）用户可能单击取消 (C) 以开始全新的计算，或（3）用户可能输入数字或小数点以开始输入第一个操作数。

> **提示**
> 
> 图 2.14(B) 说明了一个值得记住的技巧：将 PLUS、MINUS、MULTIPLY 和 DIVIDE 信号合并为更高级别的信号 OPER（操作数）。这种转换避免了在两个转换（从 "operand1" 到 "opEntered" 和从 "result" 到 "opEntered"）上重复相同的一组触发器。虽然大多数事件是状态图外部生成的，但在许多情况下，在分发事件之前仍然可以执行简单的转换（例如，将原始按钮按压转换为计算器事件）。此类转换往往比最复杂的状态和转换拓扑更能简化设计。

#### 2.4.3 寻找复用机会

图 2.14(B) 的状态机仅在“结果”状态下接受 C（取消）命令。然而，用户期望随时都能取消并重新开始。同样，用户期望随时都能关闭计算器。图 2.15(A) 的状态图以一种天真的方式添加了这些功能。更好的解决方案是将公共转换提取到名为 On 的更高级别状态中，并让所有子状态通过行为继承复用取消和关闭转换，如图 2.15(B) 所示。

10 在本节中，我使用一种简写表示法，将具有相同源和目标的多个转换表示为带有多个触发器的单个转换箭头。

#### 2.4.4 细化复合状态

状态 "operand1" 和 "operand2" 需要子状态机来解析浮点数。图 2.16 同时将这两个状态称为 "operandX" 状态。

![](img/7492738fd56bd2632c3f3134e0cf0873_127_1.png)

图 2.16: 状态 "operand1" 和 "operand2" 的内部子状态机。

这些子状态机由三个子状态组成。当用户单击 0 时，将进入“零”子状态。其功能是忽略用户可能尝试输入的其他零（因此计算器只显示一个 0）。请注意我明确忽略事件的表示法。我使用内部转换（在此例中为 DIGIT_0），后跟一个明确空的操作列表（在 C 中为分号）。

“int”子状态的功能是解析数字的整数部分。该状态可以从外部或来自“零”同级子状态进入（当用户单击 1 到 9 时）。最后，子串“frac”解析数字的小数部分。当用户单击小数点（ . ）时，它可以从外部或两个同级子状态进入。同样，请注意“frac”子状态明确忽略小数点 POINT 事件，因此用户不能在数字的小数部分输入多个小数点。

#### 2.4.5 细化行为

最后一步将计算器状态图带到了可以实际计算表达式的地步。然而，它只能处理正数。在下一步中，我将添加对负数的处理。这被证明可能是该设计中最棘手的问题，因为同一个按钮 –（减号）在某些上下文中表示二元减法运算符，而在其他上下文中表示一元取反运算符。

– 只能明确表示取而非减法的两种可能上下文是：（1）在 "opEntered" 状态中（如表达式：2 * –2 =），以及（2）在新计算的开始时（如表达式：–2 * 2 =）。

![](img/7492738fd56bd2632c3f3134e0cf0873_128_0.png)

图 2.17: 处理负数的两种情况。

第一种情况（如图 2.17(A) 所示）的解决方案更简单。我们需要一个名为 "negated2" 的额外状态，当运算符为 MINUS 时进入该状态（注意使用守卫条件）。进入时，该状态将显示器设置为显示 –0，随后在转换到 "operand2" 状态时不清除显示器。这与 "opEntered" 的行为不同，因为在后一种状态中，必须清除显示器以准备输入第二个操作数。

第二种情况（– 表示取）更棘手，因为规范“新计算的开始”要微妙得多。这里指的是启动应用程序后或用户单击取消后的情况，而不是计算器显示先前计算结果时的情况。图 2.17(B) 显示了解决方案。创建了一个名为 "begin" 的新状态来捕获“新计算开始”特定的行为（注意初始转换现在指向 "begin" 而不是 "operand1"）。解决方案的其余部分与第一种情况类似，只是现在状态 "begin" 扮演 "opEntered" 的角色。

#### 2.4.6 最后润色

计算器现在几乎准备就绪。最后的润色（我将其作为练习留给读者）包括在适当的上下文中添加取消-输入转换，以及添加一个“错误”状态来捕获溢出和除以零的情况。图 2.18 显示了最终的计算器状态图。该状态机的实际 C 实现将在第 4 章中描述。

## 2.5 总结

编程事件驱动系统的主要挑战是识别响应给定事件而应执行的适当操作。一般来说，操作由两个因素决定：事件的性质和当前上下文（即系统曾经涉及的过去事件序列）。传统技术（如事件-动作范式）忽略了上下文，导致代码中充斥着程序员称为“意大利面条”代码的过度复杂的条件逻辑。

基于状态机的技术能够大幅减少代码中的不同路径，并简化每个分支点处测试的条件。状态机使事件处理明确取决于事件的性质和系统的上下文（状态）。状态是“行为块”，而事件-动作范式则局部应用于每个状态。状态概念是系统历史的非常有用的抽象，能够仅捕获相关的刺激序列（并忽略所有无关的刺激）。在扩展状态机（具有“内存”的状态机）中，状态对应于系统行为的定性方面，而扩展状态变量（程序内存）对应于定量方面。

![](img/7492738fd56bd2632c3f3134e0cf0873_130_0.png)

图 2.18: 最终的计算器状态图。

事件是一种瞬时发生的类型，可导致状态机执行操作。事件可以带有参数，用于传达有关该发生的定量信息。在接收到事件实例后，状态机通过执行操作（执行代码）来响应。响应可能包括更改状态，这称为状态转换。经典 FSM 对操作和转换有两种互补的解释。在 Mealy 自动机中，操作与转换相关联，而在 Moore 自动机中，操作与状态相关联。

状态机形式化方法普遍假设运行至完成（RTC）执行模型。在此模型中，由事件实例触发的所有操作必须在下一个事件实例被分发到状态机之前完成，这意味着状态机执行不可中断的步骤（RTC 步骤），并在稳定的状态配置下开始处理每个事件。

UML 状态机是一种用于指定状态机的高级形式化方法，以多种方式扩展了传统的自动机理论。UML 状态机形式化方法是扩展状态机的一种变体，兼具 Mealy 和 Moore 自动机的特征。UML 状态机包括嵌套层次状态和正交区域的表示法，并扩展了操作的表示法。

UML 状态机相对于经典 FSM 最重要的创新是引入了层次嵌套状态。状态嵌套的价值在于避免重复，而重复在传统的“扁平”FSM 形式化方法中是不可避免的。状态嵌套的语义允许子状态仅定义与超状态相比的行为差异，从而促进行为的共享和复用。子状态与其超状态之间的关系具有继承的所有特征，在本书中称为行为继承。行为继承与类继承一样基本，允许构建完整的状态层次结构，这些层次结构对应于 OOP 中的类分类。设计良好的状态层次结构符合扩展到状态的里斯科夫替换原则（LSP）。

UML 状态机支持状态的入口和退出操作，这些操作提供了保证初始化和清理的手段，很像类的构造函数和析构函数。入口操作始终从最外层状态开始执行，这类似于从最通用的类执行的类构造函数。退出操作类似于析构函数，始终以确切的逆序执行。

入口和退出操作与状态嵌套结合使转换序列变得复杂。状态转换的精确语义可能令人困惑。详尽的示例



QHSMSTT.EXE discussed in this chapter can precisely “answer” virtually all your questions regarding the semantics of state machine execution.

Statecharts were first invented as a visual formalism; therefore, they are heavily biased toward graphical representation. However, it is important to distinguish the underlying concept of the HSM from the graphical notation. It is also important to distinguish between statecharts and flowcharts.

Designing effective UML state machines is not trivial and, as with most designs, typically requires incremental, iterative process. Reuse does not come automatically, but you must actively look for it. Chapter 5 presents a mini-catalog of proven, effective state machine designs called state patterns.

## 标准状态机实现

> 专家是指在某个狭窄领域里犯过所有可能犯过的错误的人。
> ——尼尔斯·玻尔

This chapter discusses standard state machine implementation techniques, which you can find in the literature or in the working code. They are mostly applicable to the traditional nonhierarchical extended finite state machines (FSMs) because hardly any standard implementations of hierarchical state machines (HSMs) are intended for manual coding.¹

Typical implementations of state machines in high-level programming languages, such as C or C++, include:

- The nested switch statement
- The state table
- The object-oriented State design pattern
- Other techniques that are often a combination of the above

¹ Design automation tools often use standard state machine implementation techniques to generate code for hierarchical state machines. The resulting code, however, is typically intended not for manual maintenance but rather to be regenerated every time you change the state diagram inside the tool.

### 3.1 The Time-Bomb Example

To focus the discussion and allow meaningful comparisons, in all following state machine implementation techniques I'll use the same time-bomb example. As shown Figure 3.1, the time bomb has a control panel with an LCD that shows the current value of the timeout and three buttons: UP, DOWN, and ARM. The user begins with setting up the time bomb using the UP and DOWN buttons to adjust the timeout in one-second steps. Once the desired timeout is selected, the user can arm the bomb by pressing the ARM button. When armed, the bomb starts decrementing the timeout every second and explodes when the timeout reaches zero. An additional safety feature is the option to defuse an armed bomb by entering a secret code. The secret defuse code is a certain combination of the UP and DOWN buttons terminated with the ARM button press. Of course, the defuse code must be correctly entered before the bomb times out.

![](img/7492738fd56bd2632c3f3134e0cf0873_135_0.png)

Figure 3.1: Time bomb controller user interface.

Figure 3.2 shows FSM that models the time-bomb behavior. The following explanation section illuminates the interesting points.

- (1) The initial transition initializes the me->timeout extended state variable and enters the "setting" state.
- (2) If the timeout is below the 60-second limit, the internal transition UP in state "setting" increments the me->timeout variable and displays it on the LCD.
- (3) If the timeout is above the 1 second limit, the internal transition DOWN in state "setting" decrements the me->timeout variable and displays it on the LCD.
- (4) The transition ARM to state "timing" clears the me->code extended state variable to make sure that the code for defusing the bomb is wiped clean before entering the "timing" state.
- (5) The internal transition UP in state “timing” shifts the me->code variable and inserts the 1-bit into the least-significant-bit position.
- (6) The internal transition DOWN in state “timing” just shifts the me->code variable and leaves the least-significant-bit at zero.
- (7) If the entered defuse code me->code matches exactly the secret code me->defuse given to the bomb in the constructor, the transition ARM to state “setting” disarms the ticking bomb. Note that the “setting” state does not handle the TICK event, which means that TICK is ignored in this state.
- (8) The handling of the most important TICK event in state “timing” is the most complex. To make the time-bomb example a little more interesting, I decided to generate the TICK event 10 times per second and to include an event parameter fine_time with the TICK event. The fine_time parameter contains the fractional part of a second in 1/10 s increments, so it cycles through 0, 1, ..., 9 and back to 0. The guard [e->fine_time == 0] checks for the full-second rollover condition, at which time the me->timeout variable is decremented and displayed on the LCD.
- (9) The choice pseudostate is evaluated only if the first segment of the TICK transition fires. If the me->timeout variable is zero, the transition segment is executed that calls the BSP_boom() function to trigger the destruction of the bomb (transition to the final state).
- (10) Otherwise the choice pseudostate selects the transition back to “timing.”

![](img/7492738fd56bd2632c3f3134e0cf0873_136_0.png)

Figure 3.2: UML state diagram representing the time-bomb state machine.

### 3.1.1 Executing the Example Code

Every state machine implementation technique described in this chapter comes with the complete source code for the time-bomb example and the precompiled executable program. The C version of the code is located in the directory <qpc>/qpc/examples\80x86\dos\tcpp11\bomb\, whereas the C++ version is found in <qpc>/qpcpp\examples\80x86\dos\tcpp101\bomb\.

The executable program for each coding technique is a simple console application compiled with the free Turbo C++ 1.01 compiler (see Section 1.1 in Chapter 1). The Turbo C++ project files are included with the application source code. Figure 3.3 shows an example run of the time-bomb application.

![](img/7492738fd56bd2632c3f3134e0cf0873_137_0.png)

Figure 3.3: Time-bomb example running in the Turbo C++ IDE.

### NOTE

Because all the examples in this chapter are simple console applications, they can easily be compiled with just about any C/C++ compiler for your favorite desktop workstation, including Linux.² The code accompanying this book provides the project files for the legacy Turbo C++ 1.01 compiler — the same one that I’ve used in Chapter 1. You can run the generated executables in any variant of Windows.

You generate events by pressing appropriate keys on the keyboard (see the legend of recognized keypresses at the top of the output window in Figure 3.3). The time bomb responds by pressing every event it receives (the TICK event is represented as T) as well as every update to the LCD, which is shown in square brackets. The application terminates automatically when the bomb explodes. You can also quit the program at any time by pressing the Esc key.

### 3.2 A Generic State Machine Interface

The majority of published state machine code presents state machines intimately intertwined with a specific concurrency model and a particular event-passing method. For example, embedded systems engineers³ often present their state machines inside polling loops or interrupt service routines (ISRs) that extract events and event parameters directly from hardware registers or global variables. GUI programmers are typically more disciplined in this respect because the GUI system already provides a consistent interface, but then again GUI programmers seldom use state machines, as demonstrated in the Visual Basic Calculator example in Chapter 2.

However, it is far better to separate the state machine code from a particular concurrency model and to provide a flexible and uniform way of passing events with arbitrary parameters. Therefore, implementations in this chapter use a simple and

² The Linux platform requires slightly different techniques for interacting with the console, but the state machine code can be exactly the same. ³ Judging by 20 years of articles (1988–2008) published on the subject in Embedded Systems Design magazine (formerly Embedded Systems Programming).





通常适用于状态机的接口。我提出的接口仅包含两个函数：init()，用于触发状态机中的顶层初始转换，以及 dispatch()，用于向状态机分发事件。在这个简单模型中，状态机由外部驱动，即调用一次 init()，并为每个事件重复调用 dispatch()。

### 3.2.1 表示事件

要确定 dispatch() 函数的签名，我们需要事件的统一表示。同样，这是标准方法差异最大的地方。例如，GUI 系统（如微软 Windows）仅提供带有固定事件参数集的事件，这些参数传递给 WinMain() 函数，因此在 GUI 领域之外不具备普遍适用性（毕竟，GUI 需要处理的最复杂的事件参数是鼠标单击事件的参数）。

如第 2 章所述，事件实际上由两部分组成：事件信号传达发生的类型（例如时钟滴答的到达），事件参数传达发生的定量信息（例如时钟滴答事件中的秒的小数部分）。在事件驱动系统中，事件实例经常被传递、放入事件队列，最终由状态机消耗。因此，将事件表示为将信号和事件参数合并为一个实体的事件对象非常方便。

以下 Event 结构表示事件对象。标量数据成员 sig 包含信号信息，它是一个整数，用于标识事件，例如 UP、DOWN、ARM 或 TICK：

```
typedef struct EventTag {
    uint16_t sig;          /* signal of the event */
    /* add event parameters by derivation from the Event structure... */
} Event;
```

### 注意

在本书中，我使用以下标准定宽整数类型（WG14/N843 C99 标准，第 7.18.1.1 节）[ISO/IEC 9899:TC2]：

| 精确大小 | 无符号 | 有符号 |
| :--- | :--- | :--- |
| 8 位 | uint8_t | int8_t |
| 16 位 | uint16_t | int16_t |
| 32 位 | uint32_t | int32_t |

如果您的（预标准）编译器不提供 <stdint.h> 头文件，您可以始终使用标准 C 数据类型（如 signed/unsigned char、short、int 和 long）来 typedef 定宽整数类型。

您可以在“结构派生”过程中向事件添加任意事件参数，如侧边栏“C 中的单继承”（第 1 章，第 1.6 节）中所述。例如，以下 TickEvt 结构声明了一个带有参数 fine_time 的事件，该参数用于 TICK(fine_time) 事件（参见图 3.2(8)）。

```
typedef struct TickEvtTag {
    Event super; /* derive from the Event structure */
    uint8_t fine_time; /* the fine 1/10 s counter */
} TickEvt;
```

如图 3.4 所示，这种结构嵌套始终将派生结构的每个实例中的数据成员 super 对齐在开头。特别是，这种对齐允许您将指向派生 TickEvt 结构的指针视为指向 Event 基础结构的指针。因此，您可以始终安全地将指向 TickEvt 的指针传递给任何期望指向 Event 的指针的 C 函数。

使用这种事件表示，dispatch() 函数的签名如下：

```
void dispatch(StateMachine *me, Event const *e);
```

第一个参数 ‘StateMachine *me’ 是指向状态机对象的指针。不同的状态机实现技术会以不同方式定义 StateMachine 结构。第二个参数 ‘Event const *e’ 是指向事件对象的指针，它可能指向从 Event 派生的结构，因此可能包含任意事件参数（参见图 3.4(B)）。当您看到它在具体实现技术中的使用方式时，此接口会更加清晰。

![](img/7492738fd56bd2632c3f3134e0cf0873_141_0.png)

图 3.4：在结构派生（继承）过程中向事件添加参数。

### 3.3 嵌套 switch 语句

实现状态机最流行、最直接的技术或许是嵌套 switch 语句，其中标量状态变量用作 switch 第一层的判别器，事件信号用于第二层。

### 3.3.1 示例实现

清单 3.1 显示了图 3.2 中定时炸弹 FSM 的典型实现。紧随清单之后的说明部分阐明了有趣的要点。

```
Listing 3.1 Time bomb state machine implemented using the nested switch statement technique (see file bomb1.c)
(1) enum BombSignals { /* all signals for the Bomb FSM */
    UP_SIG,
    DOWN_SIG,
    ARM_SIG,
    TICK_SIG
};
/*..........................................................................*/
(2) enum BombStates {
    SETTING_STATE,
    TIMING_STATE
};
/* all states for the Bomb FSM */
/* ... */
(3) typedef struct EventTag {
(4)    uint8_t sig;
    /* signal of the event */
    /* add event parameters by derivation from the Event structure... */
} Event;
(5) typedef struct TickEvtTag {
(6)    Event super;
    /* derive from the Event structure */
(7)    uint8_t fine_time;
    /* the fine 1/10 s counter */
} TickEvt;
/* ... */
(8) typedef struct BombTag {
(9)    uint8_t state;
    /* the Bomb FSM */
    /* the scalar state-variable */
(10)   uint8_t timeout;
    /* number of seconds till explosion */
(11)   uint8_t code;
    /* currently entered code to disarm the bomb */
(12)   uint8_t defuse;
    /* secret defuse code to disarm the bomb */
} Bomb1;
/* macro for taking a state transition */
(13) #define TRAN(target_) (me->state = (uint8_t)target_);
/* ... */
(14) void Bomb1_ctor(Bomb1 *me, uint8_t defuse) {
    /* the 'constructor' */
(15)   me->defuse = defuse;
    /* the defuse code is assigned at instantiation */
}
/* ... */
(16) void Bomb1_init(Bomb1 *me) {
    /* initial transition */
(17)   me->timeout = INIT_TIMEOUT;
    /* timeout is initialized in initial tran. */
(18)   TRAN(SETTING_STATE);
}
/* ... */
(19) void Bomb1_dispatch(Bomb1 *me, Event const *e) {
    /* dispatching */
(20)   switch (me->state) {
(21)       case SETTING_STATE: {
(22)           switch (e->sig) {
(23)               case UP_SIG: {
    /* internal transition with a guard */
(24)                   if (me->timeout < 60) {
    /* guard condition */
(25)                       ++me->timeout;
(26)                       BSP_display(me->timeout);
                   }
                   break;
               }
(27)               case DOWN_SIG: {
    /* internal transition with a guard */
                   if (me->timeout > 1) {
                       --me->timeout;
                       BSP_display(me->timeout);
                   }
                   break;
               }
               case ARM_SIG: { /* regular transition */
                   me->code = 0; /* transition action */
(28)    TRAN(TIMING_STATE); /* transition to "timing" */
                   break;
               }
(29) break;
           }
       }
       case TIMING_STATE: {
           switch (e->sig) {
           case UP_SIG: {
               me->code <<= 1;
               me->code |= 1;
               break;
           }
           case DOWN_SIG: {
               me->code <<= 1;
           }
           break;
           case ARM_SIG: { /* regular transition with a guard */
(30)    if (me->code == me->defuse) {
(31)        TRAN(SETTING_STATE); /* transition to "setting" */
           }
           break;
           }
           case TICK_SIG: {
(32)    if (((TickEvt const *)e)->fine_time == 0) {
        --me->timeout;
        BSP_display(me->timeout);
(33)    if (me->timeout == 0) {
        BSP_boom(); /* destroy the bomb */
    }
    else {
        TRAN(TIMING_STATE);
    }
    }
    break;
    }
    break;
}
}
```

- (1) 事件信号通常表示为枚举。
- (2) 状态也通常表示为枚举。
- (3) Event 结构表示不带参数的信号事件。
- (4) 标量数据成员 sig 保存信号。此处声明为 C99 标准的 16 位无符号整数，动态范围为 64K 个信号。
- (5) TickEvt 结构表示带有 fine_time 参数的 TICK 事件，该参数在图 3.2(8) 的说明中描述。
- (6) TickEvt 结构从 Event 结构派生，如第 1 章侧边栏“C 中的单继承”中所述。按惯例，我将基础结构成员命名为 super。
- (7) 事件参数在成员 super 之后添加。
- (8) Bomb1 结构表示使用嵌套 switch 语句技术实现的定时炸弹状态机。
- (9) 数据成员 state 是此实现中的标量状态变量。此处声明为 C99 标准的 8 位无符号整数，动态范围为 256 个状态。您可以根据需要进行调整。
- (10-12) 数据成员 timeout、defuse 和 code 是图 3.2 所示状态图中使用的扩展状态变量。
- (13) TRAN() 宏封装了转换，在此方法中，转换包括重新分配状态变量 state。
- (14) 状态机“构造函数”仅执行基本初始化，但不触发初始转换。在 C 中，您需要在 main() 开头显式调用“构造函数”。
- (15) 此处，“构造函数”初始化秘密解除炸弹代码，该代码在实例化时分配给炸弹。
- (16) 这是通用状态机接口的 init() 函数。调用此函数会触发状态机中的初始转换。
- (17) 初始转换初始化扩展状态变量 me->timeout，如图 3.2(1) 的图中规定。





- (18) 初始转换通过 TRAN() 宏将状态更改为“设置”状态。

- (19) 这是通用状态机接口的 dispatch() 函数。调用此函数会将一个事件分发给状态机。

- (20) 第一级 switch 语句基于标量状态变量 me->state 进行判断。

- (21) 每个状态对应 switch 第一级中的一个 case 语句。

- (22) 在每个状态内部，第二级 switch 语句基于事件信号 e->sig 进行判断。

- (23) 例如，内部转换 UP 被编码为嵌套 case 语句。

- (24) 守护条件（参见图 3.2(2)）通过 if 语句编码。

- (25,26) 与转换关联的动作直接编码。

- (27) 每个事件 case 的处理必须以 break 语句结束。

- (28) 状态转换通过重新赋值状态变量来编码，此处通过 TRAN() 宏实现。

- (29) 每个状态 case 的处理必须以 break 语句结束。

- (30,31) 带有守护条件的常规转换使用 if 语句和 TRAN() 宏编码。

- (32) 带有参数的事件（例如 TICK 事件）需要从通用基础结构 Event 显式转换为特定派生结构 TickEvt，在此示例中。

- (33) 选择伪状态被编码为一个 if 语句，用于测试选择点的所有出口守护条件。

#### 3.3.2 后果

嵌套 switch 语句实现有以下后果：

- 它很简单。

- 它需要枚举信号和状态。

- 它内存占用小，因为只需要一个小的标量状态变量来表示状态机的当前状态。

- 它不促进代码复用，因为状态机的所有元素都必须针对当前问题专门编码。

- 整个状态机被编码为一个单体函数，这很容易变得过大。

- 事件分发时间不是恒定的，而是取决于两级 `switch` 语句的性能，随着 case 数量增加而下降（通常为 O(log n)，其中 n 是 case 的数量）。

- 该实现不是分层的。你可以手动在每个转换中直接编码入口/退出动作，但这容易出错，并且在状态机拓扑发生变化时难以维护。这主要是因为属于一个状态的代码（例如，入口动作）会变得分散并在许多地方重复（在每个导向该状态的转换上）。

- 后者属性对代码合成工具不是问题，这些工具通常使用嵌套 `switch` 语句类型的实现。

#### 3.3.3 技术的变体

该方法的变体包括：如果状态机只处理一种类型的事件，则消除第二级 `switch`。例如，解析器状态机通常从输入流接收相同的字符。此外，信号处理状态机通常接收受控信号的相同时间样本。第 1 章介绍的“Fly ’n’ Shoot”游戏提供了一个使用 `switch` 语句技术编码的简单开关消抖状态机的示例（参见文件 <cpp>\qpc\examples\cortex-m3\dos\iar\game\bsp.c）。

### 3.4 状态表

实现状态机的另一种常见方法是基于状态机的状态表表示。最流行的是二维状态表，它沿水平维度列出事件，沿垂直维度列出状态。单元格的内容是表示为 {action, next-state} 对的转换。例如，表 3.1 显示了与图 3.2 中的定时炸弹状态图对应的二维状态表。

### 表 3.1：定时炸弹的二维状态表

| | UP | DOWN | ARM | TICK |
|---|---|---|---|---|
| Setting | setting_UP(), setting() | setting_DOWN(), setting | setting_ARM(), timing | empty(), setting |
| Timing | timing_UP(), timing | timing_DOWN(), timing | timing_ARM(), setting(*) | timing_TICK(), timing(**) |

注释：
(*) 只有在 (me->code == me->defuse) 时才会转换到 "setting"。
(**) 只有在 (e->fine_time == 0) 且 (me->timeout != 0) 时才会进行 "timing" 的自转换。

### 3.4.1 通用状态表事件处理器

状态表方法最有趣的方面之一是它将状态机表示为非常规整的数据结构（表）。这使得可以编写一个名为事件处理器的简单通用软件，用于执行以表格形式指定的任何状态机。

如图 3.5 所示，通用事件处理器由 StateTable 结构组成，该结构管理外部转换数组，以及用于派生带参数事件的 Event 结构（或用于无参数事件直接使用）。此外，StateTable 结构有两个关联函数。init() 函数触发初始转换，dispatch() 将事件分发给状态机。StateTable 结构是抽象的，这意味着它不打算直接实例化，而仅用于派生具体状态机结构，例如 Bomb2。

![](img/7492738fd56bd2632c3f3134e0cf0873_147_0.png)

### 图 3.5：通用状态表事件处理器的结构

在此实现变体中，状态表仅包含指向转换函数的指针，而不是 (action, next-state) 对。这将更改状态的责任推给转换函数，但最终更加灵活，因为转换函数可以评估守护条件并仅有条件地更改状态。清单 3.2 显示头文件；清单 3.3 显示图 3.5 中描绘的通用事件处理器的实现。

### 清单 3.2 通用状态表事件处理器接口（文件 statetbl.h）

```c
(1) typedef struct EventTag {
(2)     uint16_t sig;          /* signal of the event */
(3)     /* add additional parameters by derivation from the Event structure */
(4) } Event;
(5) Event StateTableTag;          /* forward declaration */
(6) typedef void (*Tran)(struct StateTableTag *me, Event const *e);
(7) typedef struct StateTableTag {
(8)     Tran const *state_table;          /* the State-Table */
(9)     uint8_t n_states;          /* number of states */
(10)    uint8_t n_signals;         /* number of signals */
(11)    uint8_t state;             /* the current active state */
(12)    Tran initial;              /* the initial transition */
(13) } StateTable;
(14) void StateTable_ctor(StateTable *me,
(15)     Tran const *table, uint8_t n_states, uint8_t n_signals,
(16)    Tran initial);
(17) void StateTable_init(StateTable *me);          /* init method */
(18) void StateTable_dispatch(StateTable *me, Event const *e); /* dispatch method */
(19) void StateTable_empty(StateTable *me, Event const *e); /* empty action */
     /* macro for taking a state transition inside a transition function */
(20) #define TRAN(target_) (((StateTable *)me)->state = (uint8_t)(target_))
```

5 具体类是 OOP 术语，表示可以实例化的类，因为它没有抽象（部分定义）操作或受保护的构造函数。

- (1) Event 结构表示信号事件（另请参见清单 3.1(3-4)）。

- (2) 此前置声明用于以下指向函数的类型定义中。

- (3) 此 typedef 将 Tran 类型定义为指向转换函数的指针，该函数以 StateTable 结构指针和 Event 结构指针作为参数并返回 uint8_t。转换函数返回的值表示执行转换后状态机的下一个状态。此设计的关键方面是，转换函数可用于从 StateTable 派生（继承）的结构。

- (4-7) StateTable 结构并不实际包含状态表，而是管理一个包含任意数量状态 n_states 和信号 n_signals 的任意转换表 state_table。

- (8) 数据成员 state 是此实现中的标量状态变量。

- (9) StateTable 结构还包含指向初始转换的指针。

- (10) 状态表“构造函数”仅执行基本初始化，但不触发初始转换。在 C 中，需要在 main() 开头显式调用“构造函数”。

- (11) 这是通用状态机接口的 init() 函数。调用此函数会触发状态机中的初始转换。

- (12) 这是通用状态机接口的 dispatch() 函数。调用此函数会将一个事件分发给状态机。

- (13) StateTable_empty() 函数是默认空操作，用于初始化状态表的空单元格。

- (14) TRAN() 宏封装了转换，在此方法中，转换包括重新赋值状态变量 state。请注意 me 指针的显式转换（上转型），该指针通常指向从 StateTable 派生的结构，而不是直接指向 StateTable。





## 清单 3.3 通用状态表事件处理器实现（文件 statetbl.c）

```c
#include "statebl.h"
#include <assert.h>

/* StateTable_ctor(StateTable * me,
Tran const * table, uint8_t n_states, uint8_t n_signals,
Tran initial)
{
me->state_table = table;
me->n_states = n_states;
me->n_signals = n_signals;
me->initial = initial;
me->state = n_states; /* initialize state out of range */
/* StateTable_init(StateTable * me) {
(me->initial)(me, (Event *)0); /* top-most initial transition */
assert(me->state < me->n_states); /* the initial tran. must change state */
/* void StateTable_dispatch(StateTable * me, Event const * e) {
void StateTable_dispatch(StateTable * me, Event const * e) {
Tran t;
assert(e->sig < me->n_signals); /* require the signal in range */
t = me->state_table[me->state * me->n_signals + e->sig];
(*t)(me, e); /* execute the transition function */
assert(me->state < me->n_states); /* ensure that state stays in range */
/* void StateTable_empty(StateTable * me, Event const * e) {
void StateTable_empty(StateTable * me, Event const * e) {
(void)me; /* void compiler warning about unused parameter */
(void)e; /* void compiler warning about unused parameter */
}
```

(1) 事件处理器实现使用断言来防止外部定义的状态机执行不正确。此处使用标准断言。有关在 C 和 C++ 中实现可自定义断言的内容，请参见第 6 章第 6.7.3 节。

- (2) 状态表“构造函数”初始化 state_table 指针、表几何结构和初始转换。

- (3) 状态变量最初设置在有效范围之外。

- (4) init() 函数通过转换函数指针调用初始转换。

- (5) 初始转换后，状态变量必须在范围内（另见 (3)）。

- (6) 分派到状态机的事件的信号必须在范围内。

- (7) 对应于当前状态和当前事件的转换函数指针是通过对外部状态表数组进行索引获得的。

- (8) 通过前一步骤获得的转换函数指针调用转换函数。

- (9) 转换后，状态变量必须在范围内。

## 3.4.2 应用程序特定代码

实现的应用程序特定部分提供 (1) 枚举信号和状态，(2) 从 StateTable 派生并包含所有扩展状态变量的状态机结构，(3) 所有转换函数，以及 (4) 用转换函数指针初始化的状态表。清单 3.4 显示了所有这些元素。

```c
Listing 3.4 Time bomb state machine implemented using the state-table technique (file bomb2.c)
#include "statebl.h" /* the generic state table event processor */
(1) enum BombSignals { /* all signals for the Bomb FSM */
    UP_SIG,
    DOWN_SIG,
    ARM_SIG,
    TICK_SIG,
(2)     MAX_SIG /* the number of signals */
};
(3) enum BombStates { /* all states for the Bomb FSM */
    SETTING_STATE,
    TIMING_STATE,
(4)     MAX_STATE /* the number of states */
};
(5) typedef struct TickEvtTag {
(6)     Event super; /* derive from the Event structure */
(7)     uint8_t fine_time;          /* the fine 1/10 s counter */
(8)     } TickEvt;
(9) typedef struct Bomb2Tag {
(10)    StateTable super;           /* derive from the Bomb FSM */
(11)    uint8_t timeout;            /* number of StateTable structure */
(12)    uint8_t defuse;             /* * secret defuse code to disarm the bomb */
(13)    uint8_t code;               /* * currently entered code to disarm the bomb */
(14) } Bomb2;
(15) void Bomb2_ctor(Bomb2 *me, uint8_t defuse); /* the 'constructor' */
(16) void Bomb2_initial (Bomb2 *me);             /* the initial transition function */
    void Bomb2_setting_UP   (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_setting_DOWN(Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_setting_ARM  (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_setting_UP   (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_timing_DOWN  (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_timing_ARM   (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_timing_TICK  (Bomb2 *me, Event const *e); /* transition function */
#define INIT_TIMEOUT 10
/* Bomb2_ctor(Bomb2 *me, uint8_t defuse) { */
/* state table for Bomb state machine */
void Bomb2_ctor(Bomb2 *me, uint8_t defuse) {
(16) static const Tran Bomb2_state_table[MAX_STATE][MAX_SIG] = {
    (Tran)&Bomb2_setting_UP, (Tran)&Bomb2_setting_DOWN,
    (Tran)&Bomb2_setting_ARM, &StateTable_empty },
    (Tran)&Bomb2_timing_UP, (Tran)&Bomb2_timing_DOWN,
    (Tran)&Bomb2_timing_ARM, (Tran)&Bomb2_timing_TICK }
};
(17) StateTable_ctor(&me->super,
    &bomb2_state_table[0][0], MAX_STATE, MAX_SIG,
(18)     me->defuse = defuse; /* set the secret defuse code */
/* ... */
(19) void Bomb2_initial (Bomb2 *me) {
(20)     me->timeout = INIT_TIMEOUT;
    TRAN(SETTING_STATE);
/* ... */
void Bomb2_setting_UP(Bomb2 *me, Event const *e) {
(void)e; /* avoid compiler warning about unused parameter */
(21)     if (me->timeout < 60) {
        ++me->timeout;
        BSP_display(me->timeout);
    }
}
/*...........................................................*/
void Bomb2_setting_DOWN(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    if (me->timeout > 1) {
        --me->timeout;
        BSP_display(me->timeout);
    }
}
/*...........................................................*/
void Bomb2_setting_ARM(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    me->code = 0;
    TRAN(TIMING_STATE); /* transition to 'timing' */
}
/*...........................................................*/
void Bomb2_timing_UP(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    me->code <<= 1;
    me->code |= 1;
}
/*...........................................................*/
void Bomb2_timing_DOWN(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    me->code <<= 1;
}
/*...........................................................*/
void Bomb2_timing_ARM(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    if (me->code == me->defuse) {
        TRAN(SETTING_STATE); /* transition to "setting" */
    }
}
/*...........................................................*/
void Bomb2_timing_TICK(Bomb2 *me, Event const *e) {
    if (((TickEvt const *)e)->fine_time == 0) {
        --me->timeout;
        BSP_display(me->timeout);
        if (me->timeout == 0) {
            BSP_boom(); /* destroy the bomb */
        }
    }
}
```

- (1) 事件信号通常表示为枚举。

- (2) 末尾添加的额外枚举对应信号总数，你需要知道它来调整状态表数组的大小。

- (3) 状态也通常表示为枚举。

- (4) 末尾添加的额外枚举对应信号总数，你需要知道它来调整状态表数组的大小。

- (5) TickEvt 结构表示带有 fine_time 参数的 TICK 事件，该参数在图 3.2(8) 的说明中有描述。

- (6) TickEvt 结构从 Event 结构派生，如第 1 章侧边栏“C 语言中的单继承”中所述。按照惯例，我始终将基础结构成员命名为 super。

- (7) 事件参数在 super 成员之后添加。

- (8) Bomb2 结构表示使用状态表技术实现的定时炸弹状态机。

- (9) Bomb2 结构从 StateTable 结构派生，如第 1 章侧边栏“C 语言中的单继承”中所述。按照惯例，我始终将基础结构成员命名为 super。

- (10-12) 数据成员 timeout、defuse 和 code 是图 3.2 所示状态图中使用的扩展状态变量。

- (13) 状态机“构造函数”仅执行基本初始化，但不触发初始转换。在 C 语言中，你需要在 main() 开头显式调用“构造函数”。

- (14) 初始转换函数执行初始转换的操作（参见图 3.2(1)），并将状态变量初始化为默认状态。

- (15) 转换函数针对每个实现的状态-信号组合指定。例如，Bomb2_setting_UP() 对应“设置”状态中的 UP 转换。

- (16) 状态表数组指定状态机的结构。表在编译时已知并初始化，因此可以声明为 const。表用 Bomb2 转换函数的指针初始化。通常，你需要显式将这些指针强制转换为 Tran 类型的函数，因为它们指的是 StateTable 的 Bomb2 子类，而不是直接指向 StateTable。

- (17) 状态表连同表的维度和初始转换一起传递给 StateTable 事件处理器构造函数。





- (18) Bomb "构造函数"还会初始化秘密拆弹代码，该代码在实例化时分配给炸弹。

- (19) 初始转换初始化me->timeout扩展状态变量，如图3.2(1)所示。

- (20) 初始转换通过事件处理器接口（文件statetbl.h）中定义的TRAN()宏，将状态更改为"setting"状态。

- (21) 转换函数负责测试守卫条件，守卫条件实现为if语句。

- (22) 转换函数负责通过TRAN()宏更改当前活动状态。

- (23) 带参数的事件（例如TICK事件）在此情况下，需要从通用基础结构Event显式转换为特定派生结构TickEvt。

- (24) 选择伪状态被编码为一个if语句，用于测试选择点的所有出口守卫条件。

## 3.4.3 后果

状态表实现技术有以下后果。

- 1. 它直接映射到状态机的高度规则的状态表表示。

- 2. 它要求枚举用作状态表索引的状态和信号。

- 3. 因为状态和信号用作数组索引，所以两者都必须是连续的并从零开始。

- 4. 它为事件分发提供了相对良好且确定的性能（O(const)，不考虑动作执行）。

- 5. 它促进通用事件处理器的代码复用，该处理器通常很小。

- 6. 它需要一个大的状态表，该表通常是稀疏的。但是，由于状态表是常量，它通常可以存储在ROM而非RAM中。

- 7. 它需要对状态表进行复杂的初始化，该初始化必须隐式匹配枚举的状态和信号。考虑到状态机拓扑的变化，手动维护此初始化既乏味又容易出错。例如，添加新状态需要在状态表中添加并初始化整行。

注意

由于状态表的复杂初始化和快速增长，程序员通常认为添加新状态或事件代价高昂。这种看法常常阻止程序员演进状态机。相反，他们倾向于滥用扩展状态变量和守卫条件。

- 8. 它需要大量表示动作的细粒度函数。

- 9. 在C/C++中实现时，它通常大量依赖函数指针（参见第3.7.1节），因为状态表通常包含大量此类函数指针。

- 10. 它不是层次化的。虽然可以扩展状态表以实现状态嵌套、入口/退出动作和转换守卫，但这些扩展要求将整个转换链硬编码到转换动作函数中，这容易出错且不够灵活。

## 3.4.4 技术的变体

在C/C++中，状态表实现似乎有两种主要变体。具体状态机可以从通用状态表事件处理器派生（继承），也可以包含一个状态表处理器（聚合）。此处介绍的技术属于继承类别。然而，聚合方法也似乎相当流行（例如，参见[Douglass 99, 01]）。聚合引入了上下文类的间接层——即，一个包含扩展状态变量的结构，聚合的状态表事件处理器代表该结构执行动作。继承消除了这种间接，因为StateTable类同时扮演上下文类（状态机类）的角色。换句话说，得益于继承，每个派生状态机（如Bomb2）同时也是“一个”StateTable。

二维状态表表示的主要缺点是难以显示基于不同守卫条件的守卫条件和导致不同状态的转换，如添加到表3.1的注释所示。因此，一些作者使用一维状态转换表，如表3.2所示。

## 表 3.2：定时炸弹的一维状态转换表

| 当前状态 | 事件（参数） | [守卫] | 下一状态 | 动作 |
|---|---|---|---|---|
| setting | UP | [me->timeout < 60] | setting | ++me->timeout; BSP_display (me->timeout); |
| setting | DOWN | [me->timeout > 1] | setting | --me->timeout; BSP_display (me->timeout); |
| setting | ARM | | timing | me->code = 0; |
| setting | TICK | | setting | |
| timing | UP | | timing | me->code <<= 1; me->code |= 1; |
| timing | DOWN | | timing | me->code <<= 1; |
| timing | ARM | [me->code == me->defuse] | setting | |
| timing | TICK (fine_time) | [e->fine_time == 0] | choice | --me->timeout; BSP_display (me->timeout); |
| timing | | [me->timeout == 0] | final | BSP_boom(); |
| timing | | [else] | timing | |

[Díaz-Herrera 93]。在此情况下，表可以明确包含事件参数、守卫条件和动作。

在一维状态表的直接实现中，转换是包含以下内容的更复杂对象：

- * 指向守卫函数的指针
- * 下一状态
- * 动作函数指针列表

### 3.5 面向对象状态设计模式

实现状态机的面向对象方法称为状态设计模式[Gamma+ 95]。该模式的意图是使状态机对象在从一个状态转换到另一个状态时，在运行时看起来改变了其类。将状态模式应用于定时炸弹状态机的一个实例显示为UML类图<sup>6</sup>，如图3.6所示。

![](img/7492738fd56bd2632c3f3134e0cf0873_158_0.png)

## 图 3.6：应用于定时炸弹状态机的面向对象状态设计模式 [Gamma+ 95]。

该模式的关键思想是引入一个抽象类BombState来表示定时炸弹的状态。BombState声明了所有状态共有的接口，其中每个操作对应一个事件。BombState的子类（如SettingState和TimingState）通过重写从BombState继承的操作来实现特定于状态的行为。例如，SettingState通过定义SettingState::onUP()操作以其自身特定的方式处理UP事件。添加新事件需要向抽象BombState类添加新操作，添加新状态需要添加BombState的新子类。

上下文类Bomb3将状态维护为指向BombState子类的指针（参见状态数据成员）。Bomb3还包含定时炸弹使用的所有扩展状态变量，例如timeout、code和defuse。类Bomb3提供与BombState相同的接口，即每个处理的事件对应一个操作。Bomb3中的事件处理器操作通过状态指针将所有特定于状态的请求委托给当前状态对象。在此技术中，状态更改对应于更改当前状态对象，这在上下文类操作tran()中完成。

6 附录B包含UML表示法的快速摘要，其中包括类图。

### 3.5.1 示例实现

清单3.5展示了使用面向对象状态模式实现的定时炸弹状态的C++代码。未提供C实现，因为该模式非常依赖多态性，在C中实现多态性并不十分简单。

```
Listing 3.5 Time-bomb state machine implemented using the State design pattern (file bomb3.cpp)
(1) class Bomb; // context class, forward declaration
(2) class BombState {
(3) public:
    virtual void onUP (Bomb3 *) const;
    virtual void onDOWN(Bomb3 *) const;
    virtual void onARM (Bomb3 *) const;
(4) virtual void onTICK(Bomb3 *, uint8_t const);
(5) };
(6) class SettingState : public BombState {
(7) public:
    virtual void onUP (Bomb3 *context) const;
    virtual void onDOWN(Bomb3 *context) const;
    virtual void onARM (Bomb3 *) const;
(8) };
(9) class TimingState : public BombState {
(10) public:
    virtual void onUP (Bomb3 *context) const;
    virtual void onDOWN(Bomb3 *context) const;
    virtual void onARM (Bomb3 *) const;
    virtual void onTICK(Bomb3 *context, uint8_t fine_time) const;
};
(11) class Bomb3 {
(12) public:
    Bomb3(uint8_t defuse) : m_defuse(defuse) {}
(13) void init(); // the init() FSM interface
(14) void onUP () { m_state->onUP (this); }
    void onDOWN() { m_state->onDOWN(this); }
    void onARM () { m_state->onARM (this); }
```




```
(11)		void onTICK(uint8_t fine_time) { m_state->onTICK(this, fine_time); }

(12)	private:
		void tran(BombState const *target) { m_state = target; }

	private:

(13)	BombState const *m_state; // the state variable
(14)	uint8_t m_timeout; // number of seconds till explosion
		uint8_t m_code; // currently entered code to disarm the bomb
		uint8_t m_defuse; // secret defuse code to disarm the bomb

	private:

(15)	static SettingState const setting;
(16)	static TimingState const timing;

(17)	friend class SettingState;
(18)	friend class TimingState;
	};

	// ................................................................

	#define INIT_TIMEOUT 10 // the initial value of the timeout

(19)	SettingState const Bomb3::setting;
(20)	TimingState const Bomb3::timing;
	void Bomb3::init() {

(21)	m_timeout = INIT_TIMEOUT;
(22)	tran(&Bomb3::setting);
	}

	// ................................................................

	void SettingState::onUP(Bomb3 *context) const {

(23)	if (context->m_timeout < 60) {
		++context->m_timeout;
		BSP_display(context->m_timeout);
		}
	}

	void SettingState::onDOWN(Bomb3 *context) const {
	if (context->m_timeout > 1) {
	--context->m_timeout;
	BSP_display(context->m_timeout);
	}
	}

	void SettingState::onARM(Bomb3 *context) const {
	context->m_code = 0;
(24)	context->tran(&Bomb3::timing); // transition to 'timing'
	}

	// ................................................................
```

```
void TimingState::onUP(Bomb3 *context) const {
    context->m_code <<= 1;
    context->m_code |= 1;
}
void TimingState::onDOWN(Bomb3 *context) const {
    context->m_code <<= 1;
}
void TimingState::onARM(Bomb3 *context) const {
    if (context->m_code == context->m_defuse) {
        context->tran(&Bomb3::setting); // transition to 'setting'
    }
}
void TimingState::onTICK(Bomb3 *context, uint8_t fine_time) const {
    if (fine_time == 0) {
        --context->m_timeout;
        BSF_display(context->m_timeout);
        if (context->m_timeout == 0) {
            BSF_boom(); // destroy the bomb
        }
    }
}
```

- (1) 上下文类 Bomb3 需要前置声明，因为它在状态类内部的操作签名中被使用。

- (2) BombState 抽象类声明了所有时限炸弹状态共有的接口，其中每个操作对应一个事件。该类为所有事件处理程序提供默认的空实现。

- (3) onUP() 操作处理无参数的 UP 事件。

- (4) onTICK() 操作处理带参数的 TICK(fine_time) 事件。请注意，事件操作的签名包含强类型化的事件参数。

- (5) 类 SettingState 从抽象类 BombState 派生，并重写“setting”状态中处理的所有事件。请注意，此状态不处理 TICK 事件，因此 SettingState 类默认使用从 BombState 父类继承的空实现。

- (6) 类 TimingState 从抽象类 BombState 派生，并重写“timing”状态中处理的所有事件。

- (7) 上下文类 Bomb3 跟踪当前状态并包含所有扩展状态变量。

- (8) 构造函数初始化选定的扩展状态变量，但不执行初始转换。

- (9) 这是通用状态机接口的 `init()` 函数。调用此函数会触发状态机中的初始转换。

- (10) 上下文类 `Bomb3` 复制了抽象状态类 `BombState` 的事件接口。所有状态相关的行为都委托给当前状态对象。

> **注意**
>
> 标准 State 设计模式不使用 `dispatch()` 方法将事件分发到状态机。相反，对于每个信号事件，上下文类都提供一个特定的（类型安全的）事件处理程序操作。

- (11) 事件操作的签名包含强类型化的事件参数。

- (12) 私有 `tran()` 操作通过重新分配状态变量来更改状态。

- (13) 此技术中的状态变量是指向抽象状态类 `BombState` 子类的指针。

- (14) 上下文类 `Bomb3` 还包含所有扩展状态变量。

- (15,16) 状态对象是上下文类 `Bomb3` 的静态常量成员。请注意，状态对象仅包含操作而不包含数据，因此可以安全地在上下文类的所有实例之间共享。

- (17,18) 上下文类 `Bomb3` 与所有状态类声明友元关系，因为状态类中的事件处理程序操作必须能够访问上下文类的私有成员。

- (19,20) 必须定义常量状态对象。

- (21) 初始转换执行图 3.2(1) 中状态图指定的操作。

- (22) 默认状态通过 `tran()` 操作指定。

- (23) 守护条件编码为 `if` 语句。请注意，状态类必须通过 `context` 参数访问扩展状态变量。

- (24) 转换通过代表上下文状态机对象调用 `tran()` 操作来实现。

- (25) 事件参数直接可用于状态类，因为它们是事件操作的参数。

- (26) 选择伪状态编码为 `if` 语句。

## 3.5.2 后果

面向对象的 State 设计模式有以下后果：

- 它高度依赖多态性，并需要像 C++ 这样的面向对象语言。

- 它将特定于状态的行为进行分区，并将其本地化在单独的类中。

- 它使状态转换高效（重新分配一个指针）。

- 它通过后期绑定机制为事件分发提供非常好的性能（O(const)，不考虑动作执行）。这种性能通常优于状态表技术中使用的索引状态表加通过函数指针调用方法。然而，这种性能之所以可能，仅仅是因为没有考虑适当事件处理程序的选择。事实上，客户端通常会使用 `switch` 语句来进行此类选择。（参见 `bomb3.cpp` 中的 `main()` 函数。）

- 它允许自定义每个事件处理程序的签名。事件参数是显式的，语言的类型系统在编译时验证所有参数的适当类型（例如，`onTick()` 接受 `uint8_t` 类型的参数）。

- 实现内存高效。如果具体状态对象没有属性（只有操作），则可以共享它们（如 `Bomb3` 示例中所示）。

- 它不需要枚举状态。

- 它不需要枚举事件。

- 它会损害上下文类的封装性，通常需要将所有状态类声明为友元。

- 它强制通过具体状态子类的方法间接访问上下文的参数（通过 `context` 指针）。

- 添加状态需要对抽象状态类进行子类化。

- 处理新事件需要向抽象状态类接口添加事件处理程序。

- 事件处理程序通常具有细粒度，如状态表方法中所示。

- 该模式不是层次结构的。

## 3.5.3 技术的变体

State 模式可以增强以支持状态的入口和退出动作。如图 3.7 所示，更改包括向抽象状态类 BombState 添加 onEntry() 和 onExit() 操作。此外，如对操作 onTick(fine_time) 的注释所示，上下文类中的每个事件处理程序都必须检测状态更改，并调用 onExit() 操作退出源状态，调用 onEntry() 操作进入目标状态。

![](img/7492738fd56bd2632c3f3134e0cf0873_164_0.png)

图 3.7: 增加了入口和退出动作的面向对象 State 设计模式。

标准 State 设计模式也可以简化，以提供由 init() 和 dispatch() 操作组成的标准状态机接口，并使用第 3.2.1 节中描述的事件表示。一个通用的 dispatch() 操作


抽象状态类处理状态中的所有事件，因此成为通用状态处理器操作。如图 3.8 所示，抽象状态类也变得通用，因为它不再依赖于特定的事件签名。此外，每个状态处理器都必须执行事件的显式解复用（基于信号），这通常涉及一层 switch 语句，如 SettingState::dispatch() 操作的注释所示。

> 注意
> 通用 dispatch(Event const *e) 操作是弱类型的，因为它接受通用 Event 超类，并且必须根据信号执行向 Event 子类的显式向下转换。

![](img/7492738fd56bd2632c3f3134e0cf0873_165_0.png)

图 3.8: 带有入口和出口动作的简化 State 设计模式。

### 3.6 QEP FSM 实现

在前面的章节中，我介绍了实现 FSM 的三种最流行的技术。然而，根据我的经验，这些技术在纯粹形式下都并非真正最优。但是，这些技术的某一特定组合反复证明是传统非层级 FSM 最简洁高效的实现。这种技术是我在第 1 章中介绍的 QEP 事件处理器的一部分。QEP FSM 实现是基于对象的，但与 State 模式不同，它不依赖多态，并且在 C 语言中易于实现。

### 3.6.1 通用 QEP 事件处理器

QEP 对基本 FSM 的支持结合了嵌套 switch 语句、状态表和简化 State 设计模式的元素，但也加入了一些原创思想。该设计基于通用事件处理器（QEP），其功能与第 3.4.1 节讨论的状态表事件处理器类似。QEP 设计的新颖之处在于将状态直接映射到处理其所代表状态中所有事件的状态处理器函数。如图 3.9 所示，QEP 事件处理器的核心元素是 QFsm 结构，它通过指向状态处理器函数的指针来跟踪当前状态。QFsm 结构还提供标准状态机接口函数 init() 和 dispatch()。QFsm 结构是抽象的，这意味着它不打算直接实例化，而仅用于派生具体状态机结构，例如 Bomb4。派生的状态机结构添加了其自身的扩展状态变量，例如 timeout、code 和 defuse，以及所有状态处理器函数。

![](img/7492738fd56bd2632c3f3134e0cf0873_166_0.png)

图 3.9: 传统 FSM 的 QEP 事件处理器支持结构。

QEP 事件处理器同时支持简单 FSM 和层级状态机（HSM），我将在第 4 章中讨论后者。尽管基本 FSM 是 HSM 的严格子集，但 QEP 提供了一个独立的 FSM 实现，作为相对于功能齐全的 HSM 的一种优化。您可以将此优化用于代码中对性能敏感的部分，例如中断服务例程或设备驱动程序内部。此外，您可以在资源极度受限的嵌入式系统中使用 FSM，这些系统根本无法容纳功能齐全的 HSM。QEP 对 FSM 的支持通常需要约 120 字节的代码（ROM）。作为比较，对 HSM 的支持在 ARM Cortex-M3 上的层级事件处理器需要约 600 字节的代码空间。FSM 和 HSM 每个状态机在 RAM 中只需要一个函数指针。

清单 3.6 和 3.7 显示了与 FSM 实现相关的 QEP 文件片段。头文件位于目录 <qp>\qpc\include\ 中，实现文件位于目录 <qp>\qpc\qep\source\ 中。

```
Listing 3.6 QEP FSM event processor interface (fragments of the files
qevent.h and qep.h)
===============================================================
(1) /* qevent.h --- -----------------------------------------------*/
(2) typedef struct QEventTag { /* the event structure */
(3) QSignal sig; /* signal of the event */
(4) uint8_t dynamic_; /* dynamic attribute of the event (0 for static */
(5) } QEvent;
===============================================================
(6) /* qep.h --- ---------------------------------------------------*/
(7) typedef uint8_t QState; /* status returned from a state-handler function */
(8) typedef QState (*QStateHandler)( /* pointer to function type definition */
(9) void *me, QEvent const *e); /* argument list */
===============================================================
(10) typedef struct QFSMtag { /* Finite State Machine */
(11) QStateHandler state; /* current active state */
(12) } QFSM;
===============================================================
(13) #define QFSM_ctor(me_, initial_) ((me_)->state = (initial_))
(14) void QFSM_init (QFsm *me, QEvent const *e);
(15) void QFSM_dispatch(QFsm *me, QEvent const *e);
===============================================================
(16) #define Q_RET_HANDLED ((QState)0)
#define Q_RET_IGNORED ((QState)1)
#define Q_RET_TRAN ((QState)2)
===============================================================
(17) #define Q_HANDLED() (Q_RET_HANDLED)
(18) #define Q_IGNORED() (Q_RET_IGNORED)
(19) #define Q_TRAN(target_) \
    (((QFsm *)me)->state = (QStateHandler)(target_), Q_RET_TRAN)
```

```
(17) enum QReservedSignals {
    Q_ENTRY_SIG = 1,    /* signal for coding entry actions */
    Q_EXIT_SIG,         /* signal for coding exit actions */
    Q_INIT_SIG,         /* signal for coding initial transitions */
(18)    Q_USER_SIG      /* first signal that can be used in user applications */
};
```

- (1) 结构 QEvent 表示 QEP 中的事件。可在结构派生过程中添加任意事件参数（另见第 3.2.1 节）。

- (2) 标量数据成员 sig 保存事件上的信号。数据类型 QSignal 是无符号整数，可配置为 1 字节、2 字节或 4 字节宽。

- (3) 字节宽的成员 dynamic_ 由 QF 实时框架用于管理动态分配的事件。QEP 事件处理器不使用此数据成员，您现在可以忽略它。我将在第 6 章和第 7 章中解释动态事件分配。

- (4) 此 typedef 将 QState 定义为一个字节，用于向事件处理器传达事件处理的状态（另见行 (11-13)）。

- (5) 此 typedef 将 QStateHandler 类型定义为指向状态处理器函数的指针，该函数以指向通用状态机的指针和指向 QEvent 的指针作为参数，并返回 QState。此设计的关键在于，状态处理器函数的签名可用于从 QFsm 派生（继承）的结构。

- (6) 结构 QFsm 是派生状态机结构的基础。

- (7) 数据成员 state 是指向状态处理器函数的指针。这是此实现中的状态变量。

- (8) “构造函数”类函数宏将状态变量初始化为定义初始转换的初始伪状态函数。请注意，初始转换在此点并未实际执行。

- (9) 这是通用状态机接口的 init() 函数。调用此函数会触发状态机中的初始转换。

- (10) 这是通用状态机接口的 dispatch() 函数。调用此函数会将一个事件分发到状态机。

- (11-13) 这些常量定义了从状态处理器函数返回到事件处理器的状态。

- (14) 状态处理器函数在处理当前事件时返回宏 Q_HANDLED()。

- (15) 状态处理器函数在忽略（不处理）当前事件时返回宏 Q_IGNORED()。

- (16) Q_TRAN() 宏封装了转换，在此状态机实现技术中，转换包括重新分配状态变量 state。Q_TRAN() 宏使用逗号表达式定义。逗号表达式从左到右求值，而整个表达式的类型和值是最右操作数。在此情况下，最右操作数是操作（转换）的状态，由状态处理器函数返回。此设计的关键在于，Q_TRAN() 宏可用于从 QFsm 派生（继承）的结构，在 C 语言中这需要显式转换（向上转换）到 QFsm 基础结构（另见第 1 章中的侧边栏“C 语言中的单继承”）。

- (17) QEP 事件处理器保留这些最低的几个信号以供内部使用。

- (18) 信号 Q_USER_SIG 是可供用户使用的第一个信号。换句话说，用户信号必须必然以 Q_USER_SIG 从零开始偏移，以避免与保留的 QEP 信号重叠。

### 清单 3.7 QEP FSM 事件处理器实现（文件 qfsm_ini.c 和 qfsm_dis.c）

```
/* file qfsm_ini.c ---------------------------------------------------------- */
#include "qep_port.h"                                                   /* the port of the QEP event processor */
#include "qassert.h"                                                     /* embedded systems-friendly assertions */
void QFsm_init(QFsm *me, QEvent const *e) {
(1)    (*me->state)(me, e);         /* execute the top-most initial transition */
                                 /* enter the target */
(2)    (void) (*me->state)(me, &QEP_reservedEvt_[Q_ENTRY_SIG]);
                                 /* file qfsm_dis.c ---------------------------------------------------------- */
void QFsm_dispatch(QFsm *me, QEvent const *e) {
(3)    QStateHandler s = me->state;         /* save the current state */
```



```
(4) QState r = (*s)(me, e); /* call the event handler */
(5) if (r == Q_RET_TRAN) { /* transition taken? */
(6) (void)(*s)(me, &QEP_reservedEvt_[Q_EXIT_SIG]); /* exit the source */
(7) (void)(*me->state)(me, &QEP_reservedEvt_[Q_ENTRY_SIG]); /* enter target */
    }
```

- (1) 初始转换通过函数指针调用。初始状态处理程序通过调用 Q_TRAN() 宏将当前状态 me->state 更改为默认状态。

- (2) 通过向其状态处理程序发送保留信号 Q_ENTRY_SIG 进入默认状态。

> **注意**
>
> QEP 内部维护一个保留事件的常量数组 QEP_reservedEvt_[]。该数组由清单 3.6(17) 中枚举的保留信号索引。

- (3) QFsm_dispatch() 函数将当前状态保存在临时栈变量 s 中。

- (4) 当前状态处理程序函数通过函数指针调用。

- (5) 如果状态处理程序函数返回的状态指示已发生转换（通过 Q_TRAN() 宏），则 ...

- (6) 通过向源状态处理程序发送保留信号 Q_EXIT_SIG 退出转换的源。

- (7) 通过向其状态处理程序发送保留信号 Q_ENTRY_SIG 进入转换的目标（新的当前状态）。

## 3.6.2 应用程序特定代码

实现的应用程序特定部分提供了图 3.9 虚线下方显示的元素。这些元素是 (1) 派生自 QEvent 结构并带有参数的事件，(2) 包含所有扩展状态变量的派生自 QFsm 的状态机结构，以及 (3) 所有状态处理程序函数。清单 3.8 显示了应用程序级代码。

> **注意**
>
> 图 3.2 中的定时炸弹状态机已针对 QEP FSM 实现稍作修改，以演示入口动作的用途。清除解除代码（me->code = 0）的动作已从状态 "setting" 中的转换 ARM 移至状态 "timing" 的入口动作。

```
Listing 3.8 Time-bomb state machine implemented using the optimal FSM technique (file bomb4.c).
(1) #include "qep_port.h"        /* the port of the QEP event processor */
(2) #include "bep.h"             /* board support package */
(3) enum BombSignals {           /* all signals for the Bomb FSM */
(4)     UP_SIG = Q_USER_SIG,
        DOWN_SIG,
        ARM_SIG,
        TICK_SIG
    };
(5) typedef struct TickEvtTag {
(6)     QEvent super;            /* derive from the QEvent structure */
(7)     uint8_t fine_time;       /* the fine 1/10 s counter */
} TickEvt;
(8) typedef struct Bomb4Tag {
(9)     QSuper super;            /* derive from QFsm */
(10)    uint8_t timeout;
(11)    uint8_t code;            /* currently entered code to disarm the bomb */
(12)    uint8_t defuse;          /* secret defuse code to disarm the bomb */
} Bomb4;
(13) void Bomb4_ctor (Bomb4 *me, uint8_t defuse);
(14) QState Bomb4_initial (Bomb4 *me, QEvent const *e);
(15) QState Bomb4_setting (Bomb4 *me, QEvent const *e);
(16) QState Bomb4_timing (Bomb4 *me, QEvent const *e);
/**---------------------------------------*/
/** the initial value of the timeout */
#define INIT_TIMEOUT 10

/*..........................................................................*/
void Bomb4_ctor(Bomb4 *me, uint8_t defuse) {
(17)    QFsm_ctor((void *)me, (QStateHandler)&Bomb4_initial);
(18)    me->defuse = defuse;    /* the defuse code is assigned at instantiation */
}
/*..........................................................................*/
QState Bomb4_initial(Bomb4 *me, QEvent const *e) {
    (void)e;
(19)    me->timeout = INIT_TIMEOUT;
(20)    return Q_TRAN(&Bomb4_setting);
}
/*..........................................................................*/
QState Bomb4_setting(Bomb4 *me, QEvent const *e) {
(21)    switch (e->sig) {
(22)        case Q_ENTRY_SIG: {
(23)            if (me->timeout < 60) {
                ++me->timeout;
                BSP_display(me->timeout);
            }
(24)            return Q_HANDLED();
        }
        case DOWN_SIG: {
            if (me->timeout > 1) {
                --me->timeout;
                BSP_display(me->timeout);
            }
            return Q_HANDLED();
        }
        case ARM_SIG: {
            return Q_TRAN(&Bomb4_timing); /* transition to "timing" */
        }
    }
    return Q_IGNORED();
}
/*..........................................................................*/
QState Bomb4_timing(Bomb4 *me, QEvent const *e) {
    switch (e->sig) {
(26)        case Q_ENTRY_SIG: {
(27)            me->code = 0;    /* clear the defuse code */
(28)            return Q_HANDLED();
        }
        case UP_SIG: {
            me->code <<= 1;
            me->code |= 1;
            return Q_HANDLED();
        }
        case DOWN_SIG: {
            me->code <<= 1;
            return Q_HANDLED();
        }
        case ARM_SIG: {
            if (me->code == me->defuse) {
                return Q_TRAN(&Bomb4_setting);
            }
            return Q_HANDLED();
        }
        case TICK_SIG: {
            if (((TickEvt const *)e)->fine_time == 0) {
                --me->timeout;
                BSP_display(me->timeout);
                if (me->timeout == 0) {
                    BSP_boom(); /* destroy the bomb */
                }
            }
            return Q_HANDLED();
        }
    }
    return Q_IGNORED();
}
```

- (1) 使用 QP 框架的每个应用程序 C 文件都必须包含 qp_port.h 头文件。该头文件包含 QP 对给定处理器、操作系统和编译器的特定适配，这称为端口——在此例中，即位于目录 <qp>/qpc/ports \80x86\dos\tcpp101\ 中的 "qp_port.h" 头文件。

- (2) 应用程序还包含板级支持包。

- (3) 应用程序中使用的所有信号都已枚举。

- (4) 用户信号必须由 Q_USER_SIG 偏移，以避免与保留信号重叠。

- (5) TickEvt 结构表示带有 fine_time 参数的 TICK 事件，该参数在图 3.2(8) 的说明中描述。

- (6) TickEvt 结构派生自 QEvent 结构，如第 1 章侧边栏 "Single Inheritance in C" 中所述。按惯例，我将基础结构成员命名为 super。

- (7) 事件参数在成员 super 之后添加。

- (8) Bomb4 结构表示使用 QEP 事件处理器实现的定时炸弹状态机。

- (9) Bomb4 结构派生自 QFsm 结构，如第 1 章侧边栏 “Single Inheritance in C” 中所述。按惯例，我始终将基础结构成员命名为 super。

- (10-12) 数据成员 timeout、defuse 和 code 是图 3.2 所示状态图中使用的扩展状态变量。

- (13) 状态机“构造函数”仅执行基本初始化，但不触发初始转换。在 C 语言中，需要在 main() 开头显式调用“构造函数”。

- (14) 初始转换函数执行初始转换的动作（参见图 3.1(1)），并将状态变量初始化为默认状态。

- (15,16) 为每个状态指定了状态处理程序函数。

- (17) Bomb4 状态机的构造函数负责调用基础结构的构造函数 QFsm_ctor()，该函数需要初始伪状态处理程序。

- (18) Bomb4 构造函数还可以初始化任何扩展状态变量。

- (19) 初始转换初始化扩展状态变量 me->timeout，如图 3.2(1) 的图中规定。

- (20) 初始转换通过返回给事件处理程序（文件 qep.h）的 Q_TRAN() 宏将“setting”指定为默认状态。

- (21) 此状态处理程序函数对应状态“setting。”

- (22) 每个状态处理程序函数通常结构为 switch 语句，根据事件的信号进行区分。

- (23) 每个事件在单独的 case 中处理，该 case 标记为事件的枚举信号。

- (24) 守护条件编码为 if 语句。

- (25) 处理事件后，状态处理程序函数向事件处理程序返回 Q_HANDLED()。





- (26) 状态转移通过 Q_TRAN() 宏进行编码（参见清单 3.6(16)）。

- (27) 只有在没有 case 语句处理该事件时，才会到达最终的 return 语句。状态处理器函数将 Q_IGNORED() 返回给事件处理器。

> 注意
> 清单 3.7 中所示的 QFsm_dispatch() 函数仅关心是否发生了状态转移，而不检查事件是否已被处理或忽略。但是，清单 3.7 并未显示内置于 QEP 事件处理器中的软件跟踪插桩，后者确实会使用状态处理器函数报告的每个状态值。第 11 章将讨论软件跟踪插桩。

- (28) 入口动作作为对保留事件 Q_ENTRY_SIG 的响应进行编码，当需要进入状态时，事件处理器会将该事件分发给状态处理器函数（参见清单 3.6(17)）。

- (29) 入口动作直接编码。

- (30) 与所有其他 case 语句一样，入口动作以 "return Q_HANDLED()" 宏结束。

> 注意
> 绝不要从入口或退出动作中返回 Q_TRAN()！

### 3.6.3 后果

QEP FSM 实现有以下后果：

- 它简单，可以轻松用 C 语言编码。

- 它将特定于状态的行为进行分区，并将其定位在独立的状态处理器函数中。这些函数的粒度恰到好处——既不过于细（如状态表中的动作函数或 State 模式中的事件操作），也不过于庞大（如嵌套 switch 语句技术）。

- 它从状态处理器函数（通过“me”指针）提供对扩展状态变量的直接高效访问，且无需牺牲状态机结构的封装性。

- 它在 RAM 中占用空间很小，因为只需要一个状态变量（函数指针）来表示状态机实例（参见清单 3.6(7)）。状态不需要数据空间。

- 它促进了小型通用 QEP 事件处理器的代码复用，该处理器在 ARM Cortex-M3 上用于非分层 FSM 实现时，通常只需约 120 字节的代码空间（ROM）。

- 它使状态转移高效（Q_TRAN() 宏仅重新分配一个函数指针）。

- 它通过消除嵌套 switch 语句技术中的一层 switch，并用非常高效的函数指针解引用来替换它，从而为事件分发提供良好的性能。在典型实现中，状态处理器仍然需要一层 switch 语句来根据信号区分事件，其性能取决于 case 的数量（通常为 O(log n)，其中 n 是 case 的数量）。在选定的（时间关键型）状态处理器中，可以用一维查找表替换 switch 语句。

- 它具有可扩展性、灵活性、可维护性和可追踪性。即使在开发周期较晚的阶段，添加状态和事件以及更改状态机拓扑也很容易，因为每个状态机元素在代码中都只出现一次。

- 它需要枚举事件。

- 它不需要枚举状态。

- 它不是分层的，但可以扩展以包含状态层次结构，同时不牺牲其良好特性，如第 4 章所述。

### 3.6.4 技术的变体

在文献中，你经常会发现以与 QP FSM 实现非常相似的方式应用函数指针的技术，但它们仍然使用标量状态变量通过查找表来解析状态处理器（例如，参见 [Gomez 00]）。这种方法有几个弱点：

- 它需要枚举状态，这些状态用作调用表中的索引。

- 它需要分配和初始化调用表。

- 调用表的间接层级会降低性能，因为在函数指针解引用之上，表查找还需要额外的步骤。

### 3.7 状态机实现的一般讨论

### 3.7.1 函数指针的作用

除了嵌套 switch 语句之外，C/C++ 中所有其他状态机实现技术都严重依赖函数指针。我还特意在此包含面向对象的 State 模式，因为它最终也通过虚表来解析事件处理器操作，而虚表无非就是函数指针的调用表。

要理解为什么函数指针在实现状态机时如此流行，下降到机器码层面非常有启发性。清单 3.9 显示了 QEP 事件处理器中通过指针调用的状态处理器函数的反汇编指令（参见清单 3.7(4)）。

```
Listing 3.9 Disassembled machine code for a function call via a pointer to function (x86 instruction set, 16-bit real mode, Turbo C++ compiler)
#QFSM_DIS#39: (*s) me, e) ;
cs:0101 FF760C push word ptr [bp+0C] ; push the 'me' far pointer
cs:0104 FF760A push word ptr [bp+0A]
cs:0107 FF7608 push word ptr [bp+08] ; push the 'e' far pointer
cs:010A FF7606 push word ptr [bp+06]
cs:010D FF5EFC call far [bp-04] ; de-reference pointer-to-function
cs:0110 83CEFC add sp,0008 ; cleanup after the call
```

如清单 3.9 中以粗体所示，通过指针进行的实际函数调用只需一条机器指令：前四条指令将函数参数压入堆栈（“me”指针和事件指针“e”），无论使用何种技术都需要这些指令。事实证明，函数指针直接映射到大多数 CPU 的架构，并产生无与伦比的小巧快速代码。

从这次讨论中需要记住的要点是，函数指针是在 C/C++ 中实现状态机的最快机制。状态机是函数指针的“杀手级应用”。

### 3.7.2 状态机与 C++ 异常处理

在 C++ 中抛出和捕获异常与状态机的运行至完成（RTC）语义根本不兼容。在 RTC 步骤中间某处抛出的异常通常会损坏状态机，导致扩展状态变量与主状态变量或彼此之间不一致。因此，一般来说，状态机的 RTC 步骤必须被视为一个不可分割的事务，要么原子性地成功，要么完全失败。

请注意，当抛出的异常沿调用栈传播时发生的栈展开过程，在事件驱动系统中的价值远低于传统数据处理程序。如第 2 章所述，事件驱动系统较少依赖在调用树和堆栈变量中表示上下文，而是在非堆栈变量中捕获上下文。异常的问题在于它们专门用于清理堆栈，但对静态数据一无所知。

因此，你应该对状态机中的 C++ 异常处理保持警惕，或者更一般地说，对事件驱动系统中的异常处理保持警惕。如果你无法完全避免该机制（例如，你依赖一个抛出异常的库），你应该小心在同一 RTC 步骤中捕获所有异常，并在抛出的异常导致任何不一致之前捕获它们。当然，这条规则在很大程度上抵消了最初抛出异常的好处。

然而，状态机提供了一种更好的、与语言无关的异常处理方式。与事件驱动子系统关联的状态机可以表示子系统的所有条件，包括故障条件。与其抛出异常，不如让动作生成一个异常事件，然后触发基于状态的异常处理。第 6 章的 6.7.4 节将更详细地描述基于状态的异常处理。

### 3.7.3 实现守卫条件和选择伪状态

如第 2 章所述，守卫条件和选择伪状态是流程图的元素，UML 状态图简单地重用了这些元素。因此，这些元素并非分层状态机所特有，同样可以很好地应用于经典的平面状态机。




如果你懂得如何编写流程图代码，那么你就已经知道如何实现守卫和选择伪状态了。流程图很容易映射到普通结构化代码，因此在那些允许你明确选择状态转换目标的技术中（例如嵌套 switch 语句、State 设计模式和 QP FSM 实现），实现起来非常直接。在传统的状态表表示中，条件执行更难使用，因为结构严谨的状态表明确指定了状态转换的目标。第 3.4.1 节中提出的解决方案通过从表中删除“下一状态”，并将状态更改的责任推给动作函数，解决了这个问题。

UML 表达式 [守卫()/动作 ...] 中指定的守卫简单地映射到 if 语句 if (guard()) { action(); ...}。选择伪状态有一个进入的转换段和多个由非重叠守卫表达式保护的退出段。这种结构简单地映射到链式 if-else 语句：if ([guard1()]) { action1(); } else if ([guard2()]) { ... } 等等。

## 3.7.4 实现进入和退出动作

传统的非层次化 FSM 也可以通过进入动作获得状态上下文的保证初始化，并通过退出动作获得保证的清理。缺乏层次结构极大地简化了问题，但同时也使该功能的强大程度大大降低。

实现进入和退出动作的一种方法是将保留信号（例如 Q_ENTRY_SIG 和 Q_EXIT_SIG）分发给状态机。如清单 3.7 所示，在检测到状态转换时，状态机的 dispatch() 操作将 Q_EXIT_SIG 信号发送给源状态，然后将 Q_ENTRY_SIG 信号发送给目标状态。

### 3.8 总结

本章讨论的标准实现技术及其变体可以自由混合搭配，以提供一系列可能的权衡。事实上，你在文献中找到的大多数状态机实现似乎都是三种基本技术的变体或组合：嵌套 switch 语句、状态表和面向对象的 State 设计模式。在本章中，我提供了具体的可执行代码，并针对每种基本技术讨论了其使用后果以及一些最常见的变体。

QP 框架中包含的一种特定技术组合值得特别关注，因为它提供了良好性能和小内存占用的最佳组合。如你在第 4 章中将看到，它可以扩展到层次化状态机（HSM）。

在所有技术中，状态机倾向于从你的代码中消除许多条件语句。通过清晰定义系统在任何给定时间的状态，状态机要求你只测试一个变量（状态变量），而不是许多变量来确定操作模式（回想第 2 章中的 Visual Basic 计算器示例）。在除嵌套 switch 语句最基本的方法之外的所有方法中，甚至对状态变量的这种显式测试也作为条件语句消失了。这种编码方面与 OOP 中多态的效果类似，它消除了基于对象类型的许多测试，并用更高效（且可扩展）的晚期绑定替代了它们。

## 层次化事件处理器实现

> ... 添加功能的成本不仅仅是编写代码所需的时间。成本还包括
> 给未来扩展增加障碍.... 诀窍是选择彼此不冲突的功能。
> — John Carmack

第 2 章介绍了 UML 状态图，作为绕过传统“扁平”状态机所困扰的状态爆炸问题的一种非常有效的方法。
就此而言，UML 状态机特别有价值的创新是状态嵌套的概念，因为它允许在许多状态之间重用行为，而不是一遍又一遍地重复相同的动作和转换。
状态的层次化嵌套让你几乎无成本地获得新行为，通过从超状态继承所有共同内容。它让你能够通过与现有状态的差异快速定义新状态，而不是每次都从头开始创建每个状态。
不言而喻，这种形式主义对事件驱动软件的开发人员来说是天赐之物，因为只有状态层次结构才使整个状态机方法真正适用于现实问题。

也就是说，层次化状态机（HSM）的概念只有在主流编程语言中足够容易实现时才是真正的福音，对于嵌入式系统开发人员来说，这意味着 C 语言。作为一种可视化形式主义，HSM 主要用于由专用 CASE 工具自动生成代码（参见第 2.3.13 节）。然而，直接手动编写 HSM 并不比编写传统的非层次化 FSM 更困难，尤其是当你使用一个通用的层次化事件处理器，它透明地处理 UML 状态机执行语义的所有复杂性时。

本章描述了这样一个名为 QEP 的通用层次化事件处理器，它是 QP 事件驱动框架的一部分。我们已经在第 3 章的第 3.6 节中使用了 QEP 事件处理器来实现传统的“扁平”FSM。在这里，我描述了如何将此技术推广到支持 HSM，同时不牺牲其良好特性。

我首先描述 QEP 的结构，解释 C 和 C++ 两个版本。本章后面，我总结了实现第 2 章中设计的计算器 HSM 所需的步骤。然后，我提供了一些在实践中使用 QEP 事件处理器的指南，以避免常见陷阱。最后，我给出了将 QEP 移植和配置到各种处理器和编译器的说明。

### 4.1 QEP 事件处理器的主要特性

QEP 是一种通用、高效且高度可移植的层次化事件处理器，你可以在任何事件驱动环境中使用它，例如 GUI 系统、计算机游戏或实时嵌入式（RTE）系统。QEP 竭力符合 UML 规范 [OMG 07]，但它无法真正实现整个庞大的 UML 状态机包。相反，QEP 的设计策略是提供恰好足够（但不多于）真正必要的元素，以允许直接构建基本的 UML 兼容状态机，并仅将更高级别的 UML 概念作为设计模式来支持。QEP 的主要特性如下：

- 对层次化状态嵌套的完全支持。
- 对任意状态转换拓扑的进入/退出动作执行保证。
- 对嵌套初始转换的完全支持。
- 在 C 或 C++ 中具有高度可维护性和可追溯性的样板状态机表示，其中每个状态机元素都精确、明确且仅映射一次到代码。这与许多自动代码生成技术形成对比，后者通常会“扁平化”状态层次结构，通过在许多状态中重复相同的转换和动作来破坏可追溯性。

> **注意**
> 
> 每个状态机元素到代码的直接、精确和明确映射有助于 QEP HSM 实现技术的出色可追溯性。从需求到设计再到代码的可追溯性对于关键任务系统（例如医疗设备或航空电子系统）至关重要。

- RAM/ROM 占用极小。状态机对象在 RAM 中只需要一个函数指针。在 ARM Cortex-M3 处理器上，层次化状态机代码大约需要 600 字节，而更简单的“扁平”有限状态机只需要大约 120 字节的代码空间（ROM）。
- 表示状态和转换不需要 RAM——状态的数量仅受代码空间（ROM）限制。
- 完全可重入的事件处理器代码，栈需求最小。
- 支持带有任意参数的事件。
- 易于与任何事件排队和分发机制集成——例如，简单的事件循环、类似 Windows 的 GUI 系统，或类似 QP 的事件驱动框架。
- 非常干净的源代码，可通过 PC-Lint 的严格静态分析。
- 源代码 98% 符合汽车工业软件可靠性协会（MISRA）关于车载软件中 C 语言使用的准则（MISRA 98）。
- 文档、应用示例以及针对各种编译器的移植版可在线获取。
- Q-SPY 软件跟踪仪器，用于前所未有的可观测性、可控性和可测试性（参见第 11 章）。

> **注意**
> 
> 在第 5 章中，你将看到如何实现事件延迟、正交区域和转到历史的转换，作为构建在本章描述的基本 QEP 实现之上的状态设计模式。




### 4.2 QEP 结构

图 4.1 展示了 QEP 的整体结构及其与应用程序特定代码（例如图 2.18 中的计算器 HSM）的关系。QEP 由用于派生状态机的 QHsm 类¹ 和用于派生带参数事件的 QEvent 类组成，也可直接用于无参数事件。

QHsm 类跟踪当前状态并提供标准状态机接口² 操作 init() 和 dispatch()。该类是抽象类，这意味着它

![](img/7492738fd56bd2632c3f3134e0cf0873_185_0.png)

图 4.1：QEP 事件处理器及其派生的计算器 HSM。Calc 操作前面的 $ 表示静态成员函数（参见附录 B）。

¹ C 语言中“类”的概念及类的派生在第一章的侧边栏“C 语言中的单继承”中有所解释。
² 第三章第 3.2 节介绍了标准状态机接口。

它不打算直接实例化，而仅用于派生具体³ 状态机类，例如图 4.1 中所示的 Calc。派生的状态机类将所有扩展状态变量定义为数据成员，并为所有状态提供状态处理器函数（例如，参见图 4.1 中附加到 Calc::on() 成员函数的注释）。以下各节将解释在 C 和 C++ 中实现所有 QEP 元素。

### 4.2.1 QEP 源代码组织

清单 4.1 显示了 C 语言中 QEP 事件处理器包含的目录和文件。C++ 版本的结构相同，只是实现文件的扩展名为 .cpp。

```
Listing 4.1 QEP event processor source code organization
qpc\
   - QP/C root directory (qpcpp for QP/C++)
+--include\
   - QP platform-independent include files (*.H files)
|  +--qassert.h  - QP embedded systems-friendly assertions
|  +--qep.h      - QEP interface
|  ...
+--ports\
   - QP platform-specific ports
|  +--80x88\     - QP ports to the 80x86 CPU
|  +--dos\       - ports for DOS (the non-preemptive "vanilla" scheduler)
|  |  +--tccp101\ - the Turbo C++ 1.01 compiler
|  |  |  +--l\   - large memory model
|  |  |  |  +--dbg\ - build directory for the Debug configuration
|  |  |  |  |  +--qep.lib - QEP library
|  |  |  |  |  +--qep_port.h - QEP port header file
|  |  |  |  |  +--make.bat - make script for building the QP libraries
|  |  |  ...
|  |  +--..\     - QP ports to other CPUs ...
+--qep\          - QEP event processor component
   +--source\   - QEP platform-independent source code (*.C files)
   |  +--qep_pkg.h - internal, packet-scope interface of QEP
   |  +--qep.c   - contains definition of reserved signals
   |  +--qfsm_ini.c - contains definition of Qfsm_init()
   |  +--qfsm_dis.c - contains definition of Qfsm_dispatch()
| +-qhsm_ini.c - contains definition of QHsm_init()
| +-qhsm_dis.c - contains definition of QHsm_dispatch()
| +-qhsm_top.c - contains definition of QHsm_top()
| +-qhsm_isn.c - contains definition of QHsm_isIn()
|
| +-lint\
| +-opt_qep.lnt - specific PC-Lint options for linting QEP
```

QEP 源文件通常每个文件只包含一个函数或一个数据结构定义。这种设计旨在将 QEP 部署为细粒度库，您可以将其与应用程序静态链接。细粒度意味着 QEP 库由多个小型、松散耦合的模块（目标文件）组成，而不是包含所有功能的单个模块。例如，单独的模块 `qhsm_isn.c` 实现了 `QHsm_isIn()` 函数；因此，如果您的应用程序从不调用此函数，链接器将不会拉入 `qhsm_isn` 模块。此策略将负担放在链接器上，由其在链接时自动完成消除未使用代码的繁重工作，而不是由应用程序员在编译时为每个应用程序配置 QEP 代码。

> **注意**
> 
> QEP 代码使用 Q-SPY 宏进行插桩，以生成状态机执行的软件跟踪输出。但是，插桩默认处于禁用状态，并且为了更好的清晰度，不会在本章讨论的清单中显示。有关 Q-SPY 软件跟踪的更多信息，请参见第 11 章。

### 4.3 事件

QEP 中 HSM 的事件表示与 FSM 完全相同（参见第三章第 3.6 节）。事件实例实现为 _事件对象_，将信号和事件参数合并为一个实体。如图 4.1 所示，QEP 提供了 `QEvent` 基类，用于直接实例化无参数事件或派生带任意参数的事件。

### 4.3.1 事件信号 (`QSignal`)

UML 中的信号是触发反应的异步刺激的规范 [OMG 07]，因此是事件的重要组成部分。信号传达发生情况的类型——发生了什么。信号通常是枚举常量。QEvent.h 头文件的以下片段定义了信号类型 QSignal，其宽度可以是 8 位（uint8_t）、16 位（uint16_t）或 32 位（uint32_t），具体取决于配置宏 Q_SIGNAL_SIZE。如果您未定义此宏，则默认假设为 8 位。

```
#ifndef QEP_SIGNAL_SIZE
#define QEP_SIGNAL_SIZE 1
#endif

#if (QEP_SIGNAL_SIZE == 1)
typedef uint8_t QSignal;
#elif (QEP_SIGNAL_SIZE == 2)
typedef uint16_t QSignal;
#elif (QEP_SIGNAL_SIZE == 4)
typedef uint32_t QSignal;
#else
#error "QEP_SIGNAL_SIZE defined incorrectly, expected 1, 2, or 4"
#endif
```

> **注意**
> 
> QP 框架的所有组件（包括 QEP）都使用以下标准精确宽度整数类型（WG14/N843 C99 标准，第 7.18.1.1 节）：

| 精确大小 | 无符号 | 有符号 |
|---|---|---|
| 8 位 | uint8_t | int8_t |
| 16 位 | uint16_t | int16_t |
| 32 位 | uint32_t | int32_t |

### 4.3.2 C 语言中的 QEvent 结构

清单 4.2 显示了 C 语言中 QEvent 结构的定义。类型为 QSignal 的成员 sig 表示信号。字节宽的成员 dynamic_ 由 QP 框架用于管理动态分配的事件。您不应该从应用程序级代码访问此成员。（我将在第 7 章解释动态事件分配。）

```
Listing 4.2 QEvent structure in C (file <qp>/qpc\include\qevent.h)

typedef struct QEventTag {
    QSignal sig;          /* signal of the event */
    uint8_t dynamic_;     /* attributes of a dynamic event (0 for static event) */
    /* add event parameters by derivation from the QEvent structure... */
} QEvent;                 /* the QEvent type */
```

QEvent 结构可以直接用于无参数事件，也可以作为派生带任意参数事件的基础结构。以下 C 代码片段展示了如何派生包含键码参数的计算器事件 CalcEvt（另请参见第一章的侧边栏“C 语言中的单继承”）：

```
typedef struct CalcEvtTag {
    QEvent super;         /* derives from QEvent */
    uint8_t key_code;     /* code of the Key */
} CalcEvt;                /* the CalcEvt type */
```

为所有事件提供通用基础结构 QEvent 可确保每个事件对象在事件中都在相同的偏移处包含信号。这允许将派生事件的指针用作任何期望指向基础结构的通用 QEvent *e 指针的函数参数。任何此类函数都始终可以访问 sig 数据成员（即 e->sig）以确定使用的是哪种派生事件结构。然后，该函数可以执行显式下转换⁴ 到派生事件结构以获取事件参数。例如，要获取 key_code 参数，通用 QEvent *e 指针需要转换为 CalcEvt，如下所示：((CalcEvt *)e)->key_code。

这里的要点是，sig 数据成员承担双重责任。它显然必须传达发生情况（发生了什么？）。此外，信号还必须唯一标识派生事件结构，以便状态处理器函数可以仅根据 sig 值显式下转换到此派生结构。这一第二项责任将在即将到来的第 4.4.2 节中变得更加清晰，我将在其中提供状态处理器函数的示例。





## 4.3.3 C++ 中的 QEvent 结构

在 C++ 中，QEvent 结构可以不用难看的 typedef 来定义，如清单 4.3 所示。请注意，在 C++ 中 struct 与 class 完全等价，区别在于 struct 的默认保护级别是 public，而 class 是 private。

```
Listing 4.3 QEvent structure in C++ (file <qp>/qcpp/include/qevent.h)

struct QEvent {
    QSignal sig; // signal of the event instance
    uint8_t dynamic_; // attributes of a dynamic event (0 for static event)
    // add event parameters by inheriting from QEvent
};
```

事件实例主要用作传递信号和事件参数的“包”。为了高效生成事件，通常使用带初始化列表初始化的静态预分配常量事件对象很方便。为了在 C++ 中允许这种初始化，类必须是聚合体；也就是说，它不能有任何私有或受保护成员、构造函数、基类和虚函数 [Stroustrup 00]。出于这个原因，QEvent 在清单 4.3 中被声明为 struct，没有任何私有成员或构造函数。（一个明显的构造函数将接受一个参数来初始化 sig 属性。）

以下 C++ 代码片段展示了如何派生包含键码参数的计算器事件 CalcEvt 类：

```
struct CalcEvt : public QEvent {
    uint8_t key_code; // code of the key
};
```

当你从 QEvent 派生时，子类显然不再是聚合体。但是，我建议你仍然保持事件类简单轻量。我喜欢使用 struct 关键字定义 QEvent 子类，以提醒它们是轻量的。特别是，我在派生的事件类中避免使用私有成员、构造函数或虚函数。如你在第 7 章中将看到，事件通常不经过常规实例化（标准 operator new 不用于创建动态事件），因此构造函数不会被调用，虚指针也不会被设置。

### 4.4 层次状态处理器函数

在 QEP 中，状态表示为处理其实现状态中所有事件的状态处理器函数。层次状态处理器函数使用与非层次状态处理器函数完全相同的签名 QStateHandler，如第 3 章第 3.6 节所述。对先前讨论的非层次实现技术的唯一扩展是，层次状态处理器还必须向事件处理器告知状态的嵌套级别。当层次状态处理器 *不* 处理事件时，处理器必须提供超状态，以便事件处理器可以根据状态嵌套的语义调用超状态处理器函数（参见第 2.3.2 节）。层次状态处理器函数以非常相似的方式向事件处理器提供这些附加信息，就像它向事件处理器告知状态转换一样。状态处理器将状态变量设置为超状态处理器，并返回特殊状态信息，以将此情况与状态转换区分开来。

### 4.4.1 指定超状态（Q_SUPER() 宏）

当层次状态处理器函数不处理当前事件时，它将宏 Q_SUPER() 返回给事件处理器，该宏定义如下：

```
#define Q_RET_SUPER ((QState)3)
#define Q_SUPER(super_) \
((QHsm *me)->state = (QStateHandler)(super_), Q_RET_SUPER)
```

Q_SUPER() 宏使用 *逗号表达式* 定义。逗号表达式从左到右求值，而整个表达式的类型和值是最右操作数。在此情况下，最右操作数是操作的状态（超状态），由状态处理器函数返回。这种设计的关键方面是，Q_SUPER() 宏可以用于从 QHsm 派生（继承）的结构，在 C 中需要显式转换（向上转换）到 QHsm 基础结构（参见第 1 章的侧边栏“C 中的单继承”）。

### 4.4.2 C 中的层次状态处理器函数示例

清单 4.4 显示了一个层次状态处理器函数示例，对应于图 2.18 中计算器状态图的状态“int1”。状态“int1”控制输入第一个操作数的整数部分。

```
Listing 4.4 Example of a hierarchical state-handler function in C (file calc.c)
(1) QState Calc_init(Calc *me, QEvent const *e) {
(2)   switch (e->sig) {
(3)     case DIGIT_0_SIG:        /* intentionally fall through */
(4)     case DIGIT_1_9_SIG: {
(5)       BSP_insert(((CalcEvt const *)e)->key_code);
(6)       return Q_HANDLED(); }
(7)     case POINT_SIG: {
       BSP_insert(((CalcEvt const *)e)->key_code);
       return Q_TRAN(&Calc_frac1);
     }
(8)   return Q_SUPER(&Calc_operand1);
}
```

(1) 每个状态处理器接受两个参数：状态机指针“me”和指向 QEvent 的常量指针“e”。它返回 QState，将事件处理的状态传达给事件处理器。

> **注意**
> 
> 事件指针声明为 const 以防止在状态处理器函数内修改事件。换句话说，状态处理器被授予对事件的只读访问权限。

(2) 通常，每个状态处理器都结构化为单个 switch，根据事件 e->sig 的信号进行区分。

(3,4) 每个 case 由事件信号标记。信号通常是枚举常量。

(5) 要访问事件参数，状态处理器必须从通用 QEvent const * 指针执行显式向下转换到特定派生事件指针，例如在此情况下的 Calc const *。

> **注意**
> 
> 此时显而易见，状态处理器函数的签名在事件参数方面实际上是弱类型的。编译器只知道每个事件都作为通用 QEvent * 指针传递，但编译器不知道事件的具体类型，例如 CalcEvt。应用程序程序员最终有责任根据信号（e->sig）对派生事件执行正确的向下转换。需要记住的一点是，你必须小心，因为编译器无法防止不正确的向下转换。

- (6) 从层次状态处理器返回 Q_HANDLED() 会通知 QEP 事件处理器特定事件已被处理。
- (7) 状态转换通过返回宏 Q_TRAN() 来完成，该宏要求转换目标作为参数。
- (8) 如果没有 case 执行，状态处理器返回 Q_SUPER() 宏，该宏指定超状态并通知事件处理器。

### 4.4.3 C++ 中的层次状态处理器函数示例

清单 4.5 显示了一个层次状态处理器函数示例，对应于图 2.18 中计算器状态图的状态 "operand1"。

```
Listing 4.5 Example of a hierarchical state-handler function in C++
(file calc.cpp)

QState Calc::init(Calc *me, QEvent const *e) {
    switch (e->sig) {
    case DIGIT_0_SIG:
    case DIGIT_1_9_SIG: . . . // intentionally fall through
    case DIGIT_1_9_SIG: {
    (1) BSP_insert((static_cast<CalcEvt const *>(e))->key_code);
    return Q_HANDLED();
    }
    case POINT_SIG: {
    BSP_insert((static_cast<CalcEvt const *>(e))->key_code);
    return Q_TRAN(Calc::frac1);
    }
    }
    return Q_SUPER(&Calc::operand1);
}
```

除了微不足道的语法差异（例如使用 "::" 作用域解析运算符而不是下划线）之外，C++ 中层次状态处理器函数的结构与清单 4.4 中的 C 版本相同。唯一有趣的区别是清单 4.5(1) 中将通用事件指针向下转换为特定子类。在此，我使用了新样式 static_cast<> 运算符，因为该转换在由继承相关的类型之间进行。当然，如果你的旧式 C++ 编译器不支持新样式转换，也可以使用 C 样式转换。

## C++ 中的成员函数指针

C++ 状态处理器函数接受其自身类类型的 "me" 指针，通过该指针访问状态机数据成员和成员函数（例如，me->operand1 = ...）。这是因为状态处理器函数是 QHsm 子类的静态成员，例如计算器状态机类 Calc（参见第 4.6.3 节）。

一个显而易见且更优雅的替代方案是将状态处理器函数设为常规非静态类成员，这样它们可以通过隐式 "this" 指针更自然地访问类成员。

事实上，这个更优雅的替代方案已在本书第一版中发布的早期 QEP/C++ 版本中使用。然而，这个替代方案需要使用成员函数指针而不是简单的函数指针，这在实践中被证明是一个问题。

尽管早期的 QEP C++ 版本以相当标准的方式使用了成员函数指针，但嵌入式开发人员从一线提交了许多令人担忧的报告，其中优雅的方法要么性能非常糟糕，要么根本无法工作。例如，某些嵌入式 C++ 编译器使用超过 30 条机器指令来解引用成员函数指针，而只需三条指令来解引用常规函数指针。不用说，三条机器指令就足以完成工作（另见第 3 章第 3.7.1 节）。

事实证明，由于多重继承和虚基类等其他语言特性的干扰，太多 C++ 编译器根本不支持成员函数指针。如在线文章“成员函数指针和最快的 C++ 委托”[Clugston 07] 中所精妙解释的，即使是 MFC 这样广泛且重要的框架，也实际上通过破坏正常的 C++ 类型检查以非标准方式使用成员函数指针。

为了避免低效率和可移植性问题，当前的 QEP C++ 版本不使用成员函数指针，而是简单地使用指向静态成员函数的普通函数指针，这些函数没有 "this" 指针，因此不受多态或多重继承的影响。请注意，静态类成员所需的显式 "me" 指针扮演与面向对象 State 设计模式所需的 "context" 指针相同的角色（参见第 3 章第 3.5.1 节）。

### 4.5 层次状态机类

如图 4.1 所示，QHsm 基类是 QEP 设计的核心元素。QHsm 类是抽象的，这意味着它不打算直接实例化，而仅用于派生层次状态机，例如 Calc



图 4.1 中的状态机。QHsm 类的主要职责是跟踪当前活动状态。在 QEP 中，状态变量是指向先前定义的状态处理程序函数 QStateHandler 的指针。

QHsm 类还提供标准状态机接口函数 init() 和 dispatch() 以及构造函数和顶层状态处理程序。以下各节首先以 C 版本，随后以 C++ 版本解释这些元素。

## 4.5.1 C 中的分层状态机（结构 QHsm）

在 C 中，HSM 派生自 QHsm 基础结构，如清单 4.6 所示。

```
Listing 4.6 QHsm structure and related functions
(file <qp>/<qpc>/include/qep.h)

typedef struct QHsmTag {
(1)    QStateHandler state; /* current active state (state-variable) */
} QHsm;

(2) #define QHsm_ctor(me_, initial_) ((me_)->state = (initial_))

(3) void QHsm_init (QHsm *me, QEvent const *e);
(4) void QHsm_dispatch (QHsm *me, QEvent const *e);
(5) uint8_t QHsm_isIn (QHsm *me, QHsmState state);
(6) QState QHsm_top (QHsm *me, QEvent const *e);
```

- (1) QHsm 结构体存储状态变量 state，它是指向状态处理程序函数的指针。通常，QHsm 结构体只需要 2 或 4 字节的 RAM，具体取决于给定 CPU 和 C 编译器选项中函数指针的大小。

- (2) QHsm“构造函数”类函数宏将状态变量初始化为定义初始转换的初始伪状态函数。请注意，此时并未实际执行初始转换。

- (3) QHsm_init() 函数触发状态机中的初始转换。该函数接受一个初始化事件参数。您可以使用此事件向状态机传递任何参数以进行初始化。

- (4) QHsm_dispatch() 函数将一个事件分发到状态机。

- (5) QHsm_isIn() 函数测试 HSM 是否“处于”给定状态。请注意，HSM 同时“处于”当前活动状态的所有超状态中，QHsm_isIn() 会对此进行测试。如果 HSM“处于”给定状态（层级意义上），QHsm_isIn() 函数返回 1（TRUE）。否则，该函数返回 0（FALSE）。

- (6) QHsm_top() 函数是顶层状态的分层状态处理程序。顶层状态是 UML 概念，表示状态层次结构的最终根。顶层状态处理程序通过静默忽略每个事件来“处理”每个事件，这是 UML 中的默认策略（另请参见第 4.5.3 节）。

> 注意
> 未显式嵌套在任何其他状态中的应用程序级状态处理程序函数将 &QHsm_top 指针返回给事件处理器。

## 4.5.2 C++ 中的分层状态机（类 QHsm）

在 C++ 中，HSM 派生自 QHsm 抽象基类，如清单 4.7 所示。

```
Listing 4.7 QHsm class (file <qp>\qcpp\include\qep.h)
class QHsm {
protected:
    QStateHandler m_state; // current active state (state-variable)
public:
    void init (QEvent const *e = (QEvent const *)0);
    void dispatch(QEvent const *e);
    uint8_t isIn (QHsmState state);
protected:
    QHsm(QStateHandler initial) : m_state(initial) {} // protected ctor
    static QState top(QHsm *me, QEvent const *e);
};
```

- (1) QHsm 类存储状态变量 state，它是指向分层状态处理程序函数的指针。状态变量 m_state 受保护，以便从 QHsm 派生的具体状态机类可以通过宏 Q_TRAN( ) 访问它。

- (2) init() 成员函数触发状态机中的初始转换。该函数接受一个可选的初始化事件参数。您可以使用此事件向状态机传递任何参数以进行初始化。

- (3) dispatch() 成员函数将一个事件分发到状态机。

- (4) isIn() 成员函数测试 HSM 是否“处于”给定状态。请注意，如果 HSM 处于子状态中，则它递归地也“处于”所有超状态中。如果 HSM“处于”给定状态（层级意义上），isIn() 函数返回 1（TRUE）。否则，该函数返回 0（FALSE）。

- (5) 构造函数受保护，以防止直接实例化 QHsm 类，因为它是抽象类。构造函数将状态变量初始化为定义初始转换的初始伪状态函数。请注意，此时并未实际执行初始转换。

- (6) top() 静态成员函数是顶层状态的分层状态处理程序。在 UML 中，顶层状态是状态层次结构的最终根。顶层状态处理程序通过静默忽略每个事件来“处理”每个事件，这是 UML 中的默认策略（另请参见第 4.5.3 节）。

> 注意
>
> 未显式嵌套在任何其他状态中的应用程序级状态处理程序函数将 QHsm::top 指针返回给事件处理器。在此设计中，QHsm::top() 是静态成员至关重要，因为静态成员函数可以通过简单的函数指针引用，而常规成员函数则需要指向成员函数的指针（另请参见侧边栏 "Pointers to Member Functions in C++"）。

## 4.5.3 顶层状态和初始伪状态

每个 HSM 都有（通常是隐式的）顶层状态，它包围了整个状态机的所有其他元素，如图 4.2 所示。

![](img/7492738fd56bd2632c3f3134e0cf0873_197_0.png)

图 4.2：顶层状态和初始伪状态。

QHsm 类通过提供随后由子类继承的 QHsm_top() 分层状态处理程序，保证顶层状态可供每个派生状态机使用。QHsm_top() 分层状态处理程序函数定义如下：

```
QState QHsm_top(QHsm *me, QEvent const *e) {
    (void)me;    /* avoid the compiler warning about unused parameter */
    (void)e;     /* avoid the compiler warning about unused parameter */
    return Q_IGNORED();    /* the top state ignores all events */
}
```

根据 UML 语义，顶层状态没有超状态，并且静默忽略所有事件，因此它始终向事件处理器返回 Q_IGNORED()（另请参见第 3 章中的清单 3.6(15)）。顶层状态的唯一目的和合法用途是为状态层次结构提供最终根，以便最高级别的状态处理程序可以将 &QHsm_top 作为其超状态返回。特别是，您绝不应在状态转换中将顶层状态作为目标。

状态机初始化故意分为两个步骤。QHsm 构造函数仅将状态变量初始化为初始伪状态。随后，应用程序代码必须通过调用 QHsm_init()（将在即将到来的第 4.5.6 节中描述）显式触发初始转换。此设计将状态机的实例化与初始化分开，使应用程序能够完全控制系统中初始化的顺序。以下代码显示了计算器状态机的初始伪状态处理程序示例：

```
QState Calc_initial(Calc *me, QEvent const *e) {
    (void)e;        /* avoid the compiler warning about unused parameter */
    BSP_clear();    /* clear the calculator display */
    return Q_TRAN(&Calc_on);    /* designate the default state */
}
```

请注意，最顶层的初始转换只能触发一次（实际上，恰好一次），因为离开顶层状态后，您无法再转换回去。换句话说，您的状态机在其生命周期内无法重复使用初始伪状态。

## 4.5.4 入口/退出动作和嵌套初始转换

在第 2 章中，您了解到 UML 状态机支持摩尔自动机的元素，例如入口和退出动作以及嵌套初始转换。这些元素是其定义所在状态的唯一特征，特别是不取决于到达该状态所经历的转换路径。

如第 3 章所述，QEP 中的状态处理程序函数可以（可选地）通过响应 qep.h 头文件中定义的以下保留信号来定义状态特定行为：

```
enum QReservedSignals {
    Q_ENTRY_SIG = 1,        /* signal for coding entry actions */
    Q_EXIT_SIG,             /* signal for coding exit actions */
    Q_INIT_SIG,             /* signal for coding initial transitions */
    Q_USER_SIG              /* first signal that can be used in user code */
};
```

状态处理程序可以通过在通常的 switch 语句中将这些信号用作 case 标签来处理它们。状态处理程序可以自由执行对这些信号的任何操作，但在入口/退出动作中不应执行任何状态转换。相反，对 Q_INIT_SIG 信号的响应必须始终包含 Q_TRAN() 宏，以指定当前状态的默认子状态。

在 Q_TRAN() 宏中指定的嵌套初始转换的目标必须是定义初始转换的复合状态的直接或传递子状态。换句话说，嵌套初始转换必须“深入”状态层次结构，但不能“向上”以定位超状态，也不能“横向”以定位同级状态。QEP 事件处理器不会检查此类不正确的初始转换目标，这些目标确实违反了 UML 语义，对应于格式错误的状态机，并可能导致 QEP 事件处理器崩溃。

清单 4.8 提供了使用入口动作、退出动作和嵌套初始转换的示例。





## 列表 4.8 带有入口和出口动作以及初始转换的 Calc_on() 状态处理函数定义

```c
QState Calc_on(Calc *me, QEvent const *e) {
    switch (e->sig) {
        case Q_ENTRY_SIG: { /* entry action */
            BSP_message("on-ENTRY;");
            return Q_HANDLED();
        }
        case Q_EXIT_SIG: { /* exit action */
            BSP_message("on-EXIT;");
            return Q_HANDLED();
        }
        case Q_INIT_SIG: { /* nested initial transition */
            BSP_message("on-INIT;");
            return Q_TRAN(&Calc_ready);
        }
        case C_SIG: {
            BSP_clear();
            return Q_TRAN(&Calc_on);
        }
        case OFF_SIG: {
            return Q_TRAN(&Calc_final);
        }
    }
    return Q_SUPER(&QHsm_top);
}
```

保留信号占用最低的信号值（0..3），因此应用程序不可用。为方便起见，公共 HSM 接口包含信号 Q_USER_SIG，它指示可供用户使用的第一个信号。定义应用程序级信号的典型方法是使用枚举。在此情况下，Q_USER_SIG 可用于偏移整个枚举的值，如列表 4.9 所示。

### 列表 4.9 计算器状态机的信号枚举

```c
enum CalcSignals {
    C_SIG = Q_USER_SIG,
    CE_SIG,
    DIGIT_0_SIG,
    DIGIT_1_9_SIG,
    POINT_SIG,
    OPER_SIG,
    EQUALS_SIG,
    OFF_SIG
};
```

> 注意
> 
> 保留信号 Q_ENTRY_SIG、Q_EXIT_SIG 和 Q_INIT_SIG 在没有入口动作、出口动作或初始转换的状态处理函数中不应产生任何副作用。信号 0（在 QEP 内部定义为 QEP_EMPTY_SIG_）也是保留的，并且应导致状态处理函数始终返回超状态且不产生任何副作用。

## 4.5.5 QEP 中的保留事件和助手宏

要执行入口/出口动作和初始转换，QEP 事件处理器需要调用各种状态处理函数，并向它们传递包含保留信号的事件对象指针。例如，要在 Calc_on() 状态处理程序中触发入口动作，事件处理器会调用带有信号等于 Q_ENTRY_SIG 的事件指针的 Calc_on() 函数。为高效地实现此目的，QEP 使用保留事件的 QEP_reservedEvt_[] 常量数组，定义如下：

```c
QEvent const QEP_reservedEvt_[] = {
    { (QSignal)QEP_EMPTY_SIG_,   (uint8_t)0 },
    { (QSignal)Q_ENTRY_SIG,      (uint8_t)0 },
    { (QSignal)Q_EXIT_SIG,       (uint8_t)0 },
    { (QSignal)Q_INIT_SIG,       (uint8_t)0 }
};
```

> 注意
> 
> 保留信号零（枚举为 QEP_EMPTY_SIG_）仅在 QEP 内部使用，因此未与其余保留信号一起在公共 QEP 接口 qep.h 中定义。

数组 QEP_reservedEvt_[] 设计为按保留信号索引。例如，&QEP_reservedEvt_[Q_ENTRY_SIG] 表示指向带有保留信号 Q_ENTRY_SIG 的事件的指针。

以下三个助手宏随后在 QEP 实现（文件 <qp>\qpc\qep\source\qep_pkg.h）中被广泛使用：

```c
/* helper macro to trigger reserved event in an HSM */
#define QEP_TRIG_(state_, sig_) \
    (*(state_))(me, &QEP_reservedEvt_[sig_]))

/* helper macro to trigger entry action in an HSM */
#define QEP_ENTRY_(state_) \
    if (QEP_TRIG_(state_, Q_ENTRY_SIG) == Q_RET_HANDLED) { \
        /* QS software tracing instrumentation for state entry */\
    }

/* helper macro to trigger exit action in an HSM */
#define QEP_EXIT_(state_) \
    if (QEP_TRIG_(state_, Q_EXIT_SIG) == Q_RET_HANDLED) { \
        /* QS software tracing instrumentation for state exit */\
    }
```

例如，宏 QEP_TRIG_() 使用保留事件指针参数 &QEP_reservedEvt_[sig_] 调用给定的状态处理函数 state_，其中 sig_ 为以下之一：QEP_EMPTY_SIG_、Q_ENTRY_SIG、Q_EXIT_SIG 或 Q_INIT_SIG。请注意基于函数指针的函数调用 (*(state_)) (...) 的特征语法。

## C 和 C++ 中的按契约设计

QP 框架的所有组件（包括 QEP）都应用按契约设计（DbC）哲学的要素，这是一种基于精确定义的各软件组件相互义务（契约）规范的编程方法。该方法的核心思想是将契约固有地嵌入代码中，并在运行时自动验证它们 [Meyer 97]。

## C 和 C++ 中的按契约设计——续

在 C 或 C++ 中，可以使用断言实现 DbC 的最重要方面（参见 [Myphy 01a, B.1sem, Mek03d]）。全书中，我使用在头文件 qassert.h 中定义的自定义断言，该头文件位于目录 <qp>/qpc/include/ 以及 <qp>/qcpp/include/ 中。qassert.h 头文件提供了一系列宏，包括：

- Q_REQUIRE()，用于断言前置条件
- Q_ENSURE()，用于断言后置条件
- Q_INVARIANT()，用于断言不变式
- Q_ASSERT()，用于断言另一种类型的一般契约
- Q_ALLEGE，用于断言一般契约，并且始终计算条件，即使在编译时禁用断言也是如此

这些宏中的每一个都与标准库宏 assert() 的工作方式类似，它们不同的名称仅用于记录契约的目的。第 6 章的第 6.7.3 节更详细地介绍了 DbC 和 qassert.h。

## 4.5.6 最顶层初始转换 (QHsm_init())

与非分层 FSM 相比，状态嵌套为 HSM 中的最顶层初始转换增加了大量复杂性。HSM 中的初始转换可能很复杂，因为 UML 语义要求通过嵌套初始转换“钻入”状态层次结构，直到到达叶状态。例如，计算器示例（第 2 章的图 2.18）中的最顶层初始转换涉及以下六个步骤：

- 执行与最顶层初始转换关联的动作
- 执行进入“on”状态的入口动作
- 执行在“on”状态中定义的初始转换关联的动作
- 执行进入“result”状态的入口动作
- 执行在“result”状态中定义的初始转换关联的动作
- 执行进入“begin”状态的入口动作；此时转换完成，因为“begin”是没有嵌套初始转换的叶状态

![](img/7492738fd56bd2632c3f3134e0cf0873_204_0.png)

图 4.3：带有嵌套初始转换的计算器 HSM 的继承树。

图 4.3 显示了构成计算器状态图的状态的继承树。UML 规范要求，必须先进入高级别状态，然后再进入低级别状态。不幸的是，这与图 4.3 中由行为继承箭头表示的状态处理程序自然导航方向完全相反。如您从第 4.4 节回忆的那样，分层状态处理函数提供超状态，因此从低级别状态到高级别状态遍历状态层次结构很容易。尽管此顺序对最常用的 QHsm_dispatch() 函数的高效实现非常方便，但进入状态则更加困难。

QEP 实现的解决方案是使用临时数组 path[] 记录从初始转换目标状态的退出路径，而不执行任何操作（参见图 4.4）。这是通过使用保留信号调用状态处理程序来实现的

![](img/7492738fd56bd2632c3f3134e0cf0873_204_1.png)

图 4.4：使用 path[] 数组按正确顺序进入目标状态配置。

QEP_EMPTY_SIG 信号，它会导致每个状态处理程序立即返回超状态而不执行任何操作。返回的超状态保存在 path[] 数组中。到达当前状态后，path[] 数组会按逆序回放，以按退出时的精确相反顺序进入目标状态。

列表 4.10 显示了 QHsm_init() 函数的定义，该函数根据 UML 语义执行通用最顶层初始转换。QHsm::init() 成员函数的等效 C++ 实现相同，只是 C 和 C++ 之间存在微小的语法差异。

### 列表 4.10 QHsm_init() 函数的定义
(文件 <qp>/<qp>/source/qep_ini.c)

```c
(1)  void QHsm_init(QHsm *me, QEvent const *e) {
     QStateHandler_t t;

(2)  Q_ALLEGE((*me->state) (me, e) == Q_RET_TRAN);
     /* the topmost initial transition must be taken. */

(3)  t = (QStateHandler_t)QHsm_top;    /* HSM starts in the top state. */
(4)  do {                              /* drill into the target... */
(5)    QStateHandler_t path[QEP_MAX_NEST_DEPTH];
(6)    int8_t ip = (int8_t)0;          /* transition entry path index. */

(7)    path[0] = me->state;            /* save the target of the initial transition */
(8)    (void)QEP_TRIG_(me->state, QEP_EMPTY_SIG);
(9)    while (me->state != t) {
(10)      path[++ip] = me->state;
          (void)QEP_TRIG_(me->state, QEP_EMPTY_SIG);
      }
(11)    me->state = path[0];            /* restore the initial tran. */
          /* entry path must not overflow */
(12)    Q_ASSERT(ip < (int8_t)QEP_MAX_NEST_DEPTH);
(13)    do {                            /* retrace the entry path in reverse (desired) order... */
(14)      QEP_ENTRY_(path[ip]);         /* enter path[ip] */
      } while ((--ip) >= (int8_t)0);
(15)    t = path[0];
(16)    } while (QEP_TRIG_(t, Q_INIT_SIG) != Q_RET_TRAN);
(17)    me->state = t;
    }
```





- (1) QHsm_init() 实现了 QHsm "类操作"，因此采用 "me" 指针。事件指针参数 e 可用于向状态机提供额外的初始化参数。

- (2) 在 Q_ALLEGE() 宏内部（参见侧边栏“通过契约进行 C 和 C++ 设计”），通过存储在状态变量 me->state 中的函数指针调用初始伪状态处理函数。初始伪状态处理函数返回 Q_TRAN() 宏，在其中指定初始转换的目标。Q_ALLEGE() 宏确保初始伪状态始终执行初始转换。我使用 Q_ALLEGE() 宏是因为即使在编译时禁用断言，初始转换也必须执行。

- (3) 临时变量 t 保存转换的源状态。第一个源是顶层状态。

- (4) do 循环执行任何嵌套初始转换的递归，直到到达叶子状态。

- (5) 临时数组 path[] 存储从初始转换目标状态的退出路径中的状态处理函数指针（参见图 4.4）。

- (6) 临时变量 ip 用作 path[] 数组的索引。

- (7) path[0] 条目被初始化为保存目标状态，该目标状态由在状态处理函数中调用的 Q_TRAN() 宏放置在 me->state 中。

- (8) 通过使用保留的 QEP_EMPTY_SIG 信号调用状态处理函数来发现当前状态的超状态。层次状态处理函数从不处理 QEP_EMPTY_SIG 信号，因此它返回 Q_SUPER() 宏，该宏将 me->state 设置为给定状态的超状态。

- (9) 超状态的发现持续进行，直到到达当前源状态。

| 注意 |
| --- |
| 此时至关重要的是，初始转换的目标状态确实是源状态的子状态。 |

- (10) 从目标的退出路径存储在 path[] 数组中。

- (11) 当前状态 me->state 恢复为初始转换的原始目标。

- (12) 此断言确保 path[] 数组不会溢出（参见侧边栏“通过契约进行 C 和 C++ 设计”）。

- (13) path[] 数组中存储的所有状态都按正确顺序进入。

- (14) 对目标状态配置的进入持续进行，直到索引 0，该索引指向目标本身。

- (15) 当前状态变为新的源。

- (16) 只要当前状态处理函数报告它已处理初始转换，循环就会继续。否则，它是一个叶子状态，QHsm_init() 函数的工作就完成了。

- (17) 当前状态设置为最终叶子状态。

## 4.5.7 分派事件 (QHsm_dispatch(), 一般结构)

向 HSM 分派事件需要实现 UML 状态嵌套语义，即将事件通过所有嵌套层级传播，直到事件被处理或到达顶层状态。该功能以及转换的执行均在 QHsm_dispatch() 函数中实现。

QHsm_dispatch() 函数是 QEP 事件处理器中最复杂的。6 我将把实现的讨论分为两个步骤。首先，在本节中，我解释该函数如何处理分层事件处理。在下一节中，我将更仔细地查看转换执行算法。

清单 4.11 显示了 QHsm_dispatch() 函数的一般结构。

该实现使用了先前为 QHsm_init() 描述的许多元素。代码仔细优化临时堆栈变量的数量和大小，以尽量减少堆栈使用。QHsm::dispatch() 成员函数的等效 C++ 实现是相同的，除了 C 和 C++ 之间微不足道的语法差异。

6 QHsm_dispatch() 未拆分为更小的函数，以节省堆栈空间。

## 清单 4.11 QHsm_dispatch() 函数的一般结构 (文件 <qp>/qpc/qep/source/qep_dis.c)

```
void QHsm_dispatch(QHsm *me, QEvent const *e) {
    QStateHandler path[QEP_MAX_NEST_DEPTH] ;
    QStateHandler s ;
    QStateHandler t ;
    QState r ;

    t = me->state;            /* save the current state */

    do {                      /* process the event hierarchically... */
        s = me->state;
        r = (*s)(me, e);      /* invoke state handler s */
    } while (r != Q_RET_SUPER);

    if (r == Q_RET_TRAN) {    /* transition taken? */
        int_t ip = (int_t)(-1); /* transition entry path index */
        int8_t iq;            /* helper transition entry path index */

        path[0] = me->state;  /* save the target of the transition */
        path[1] = t;
        while (t != s) {      /* exit current state to transition source s... */
            if (QEP_TRIG_(t, Q_EXIT_SIG) == Q_RET_HANDLED) { /* exit handled? */
                (void)QEP_TRIG_(t, QEP_EMPTY_SIG); /* find superstate of t */
            }
            t = me->state;    /* me->state holds the superstate */
        }
        ...
    }
    me->state = t;            /* set new state or restore the current state */
}
```

- (1) QHsm_dispatch() 实现了 QHsm "类操作"，因此它采用 "me" 指针。此函数的工作是根据 UML 语义处理事件 e。

- (2) 临时数组 path[] 存储从初始转换目标状态的退出路径中的状态处理函数指针。为节省堆栈空间，此数组还用于其他目的。

- (3) 当前状态暂时保存到 't' 中。

- (4) 此 do 循环从当前状态开始分层处理事件。

- (5) 当前状态保存在临时变量 's' 中，以防发生转换（这会覆盖 me->state）。在这种情况下，变量 's' 保存转换的源。

- (6) 在每个状态嵌套级别，都会调用状态处理函数。状态处理函数报告的事件处理状态存储在临时变量 'r' 中。

- (7) 只要状态处理函数返回超状态（通过 Q_SUPER() 宏），do 循环就会继续。请注意，顶层状态处理函数忽略所有事件，因此即使在任何状态嵌套级别都未显式处理事件，循环也必须终止。

- (8) 如果返回的状态是 Q_RET_TRAN，则最后调用的状态处理函数必须通过执行 Q_TRAN() 宏进行了状态转换（参见第 3 章中的清单 3.6(16)）。

- (9) 当前状态 me->state 保存转换的目标，该目标现在被放置在 path[0] 中（参见图 4.4）。

- (10) 转换前的当前状态被复制到 path[1]，以便变量 't' 可以重复使用。

- (11) 此 while 循环执行从当前状态到转换显式源的转换段。此步骤涵盖继承状态转换的情况——即在比当前活动状态更高的级别定义的转换。

例如，假设状态 "result" 是图 4.5 中计算器状态机的当前活动状态，而用户按下了运算符键之一（+、-、* 或 /）。当函数 QHsm_dispatch() 接收到 OPER 事件时，它首先调用当前活动的状态处理函数，即 calc_result() 状态处理函数。该状态处理函数不处理 OPER 事件，因此返回超状态 Calc_ready()。随后 QHsm_dispatch() 函数调用 Calc_ready() 状态处理函数，该处理函数通过执行状态转换 Q_TRAN(&Calc_opEntered) 来处理 OPER 事件。然而，当前状态配置的正确退出必须包括在退出 "ready" 之前退出 "result"。此转换段在图 4.5 中以灰色显示。

- (12) 退出动作在状态中触发。

- (13) 如果处理了退出动作，我需要通过使用空事件调用状态处理函数来发现超状态。如果未处理退出动作，则状态处理函数返回了 Q_SUPER() 宏，因此 me->state 已经包含超状态。

- (14) 超状态存储在临时变量 'c' 中，以便与转换源进行比较。

- (15) 省略的部分包含清单 4.12 中所示并在下一节中解释的状态转换算法。

- (16) 当前状态从变量 'c' 中恢复，它在步骤 (3) 中已存储于该变量。

![](img/7492738fd56bd2632c3f3134e0cf0873_210_0.png)

图 4.5：继承状态转换的两个段落。

## 4.5.8 在状态机中执行转换 (QHsm_dispatch(), 转换)

在 HSM 中执行通用状态转换远比 QEP 实现的其他部分复杂。挑战在于快速找到源状态和目标状态的最近公共祖先 (LCA) 状态。（LCA 是最低层级



是源状态和目标状态的同时超状态。) 状态转换序列涉及退出直到LCA的所有状态（但不退出LCA本身），接着是递归进入目标状态，然后是通过初始转换“钻入”目标状态配置，直到到达叶状态。

清单 4.12 展示了 QHsm_dispatch() 函数中实现状态转换一般情况的省略部分。这部分代码复杂性很大程度上源于为高效执行最常用的状态转换类型所需优化工作量。状态转换算法中使用的优化准则是“最小化”状态处理函数的调用次数，特别是“空”调用（使用保留的 QEP_EMPTY_SIG），这些调用仅用于诱导给定状态处理器的超状态。策略是以这样的方式排序可能的源-目标状态组合，即先前步骤中获得的状态层次结构信息可在后续步骤中使用。图 4.6 显示了状态转换拓扑的这种排序。这种排序是清单 4.12 中状态转换算法的基础。

![](img/7492738fd56bd2632c3f3134e0cf0873_211_0.png)

图 4.6：状态转换算法中从最简单到逐渐更复杂的转换类型排序（清单 4.12）。

### 清单 4.12 QHsm_dispatch() 函数中的状态转换算法实现（文件 <qep>/qpc/qep/source/qep_dis.c）

```
/* NOTE: continued from Listing 4.11 */

t = path[0];                    /* target of the transition */

(1)   if (s == t) {             /* (a) check source==target (transition to self) */
        QEP_EXIT(s)             /* exit the source */
        ip = (int8_t)0;         /* enter the target */
      }
      else {
        (void)QEP_TRIG_(t, QEP_EMPTY_SIG_); /* superstate of target */
        t = me->state;
(2)     if (s == t) {           /* (b) check source==target->super */
          ip = (int8_t)0;       /* enter the target */
        }
        else {
          (void)QEP_TRIG_(s, QEP_EMPTY_SIG_); /* superstate of src */
          /* (c) check source->super==target->super */
(4)     if (me->state == t) {
          QEP_EXIT(s)           /* exit the source */
          ip = (int8_t)0;       /* enter the target */
        }
        else {                  /* (d) check source->super==target */
(5)     if (me->state == path[0]) {
          QEP_EXIT(s)           /* exit the source */
        }
        else {                  /* (e) check rest of source==target->super->super.. */
          /* store the entry path along the way */
          /* */
          iq = (int8_t)0;       /* indicate that LCA not found */
          ip = (int8_t)1;       /* enter target and its superstate */
          path[1] = t;          /* save the superstate of target */
          t = me->state;        /* save source->super */
          /* find target->super->super */
          r = QEP_TRIG_(path[1], QEP_EMPTY_SIG_);
(6)     while (r == Q_RET_SUPER) {
          path[++ip] = me->state; /* store the entry path */
          if (me->state == s) {   /* is it the source */
            /* indicate that LCA found */
            iq = (int8_t)1;       /* entry path must not overflow */
            Q_ASSERT(ip < (int8_t)QEP_MAX_NEST_DEPTH);
            --ip; /* do not enter the source */
            r = QEP_HANDLED; /* terminate the loop */
          }
          else { /* it is not the source, keep going up */
            r = QEP_TRIG_(me->state, QEP_EMPTY_SIG_);
          }
        }
        if (iq == (int8_t)0) { /* the LCA not found yet? */
    /* entry path must not overflow */
(7)    Q_ASSERT(ip < (int8_t)QEP_MAX_NEST_DEPTH);
(8)    QEP_EXIT_(s) /* exit the source */
    /*
     * (f) check the rest of source->super
     * ==> target->super->super...
     */
    /*
    iq = ip;
    r = QEP_IGNORED; /* indicate LCA NOT found */
(9)    do {
        if (t == path[iq]) { /* is this the LCA? */
            r = QEP_HANDLED; /* indicate LCA found */
            ip = (int8_t) (iq - 1); /* do not enter LCA */
            iq = (int8_t)(-1); /* terminate the loop */
        }
        else {
            --iq; /* try lower superstate of target */
        }
    } while (iq >= (int8_t)0);
    if (r != QEP_HANDLED) { /* LCA not found yet? */
        /* (g) check each source->super->... */
        /* for each target->super... */
        */
        r = QEP_IGNORED; /* keep looping */
        do {
            /* exit t unhandled? */
(10)        if (QEP_TRIG_(t, QEP_EXIT_SIG_)
            == QEP_HANDLED)
            {
                (void)QEP_TRIG_(t, QEP_EMPTY_SIG_);
            }
            t = me->state; /* set to super of t */
            iq = ip;
            do {
(11)            if (t == path[iq]) { /* is this LCA? */
                /* do not enter LCA */
                ip = (int8_t) (iq - 1);
                iq = (int8_t) (-1); /* break inner */
            }
            r = QEP_HANDLED; /* break outer */
            else {
                ...
                --iq;
            } while (iq >= (int8_t)0);
        } while (r != QEP_HANDLED);
        ...
        /* retrace the entry path in reverse (desired) order... */
(12)    for (ip = (int8_t)0; --ip ) {
            QEP_ENTER_(path[ip]) /* enter path[ip] */
        }
        t = path[0]; /* stick the target into register */
        me->state = t; /* update the current state */
        /* drill into the target hierarchy... */
(13)    while (QEP_TRIG_(t, Q_QINIT_SIG) == Q_RET_TRAN) {
            ip = (int8_t)0;
            path[0] = me->state;
            (void)QEP_TRIG_(me->state, QEP_EMPTY_SIG_); /* find superstate */
            while (me->state != t) {
                path[++ip] = me->state;
                (void)QEP_TRIG_(me->state, QEP_EMPTY_SIG_); /* find superstate */
            }
            me->state = path[0];
            /* entry path must not overflow */
            Q_ASSERT(ip < (int8_t)QEP_MAX_NEST_DEPTH);
            do { /* retrace the entry path in reverse (correct) order... */
                QEP_ENTER_(path[ip]) /* enter path[ip] */
            } while (--ip >= (int8_t)0);
            t = path[0];
        }
    }
```

(1) 从减少状态处理器调用次数的角度来看，最简单的转换类型是自转换（图 4.6(A)），因为该转换类型可以通过测试（source == target）立即确定，即不需要状态处理器调用来检查此转换类型。自转换需要退出源状态并进入目标状态。可以通过第 4.5.5 节中引入的辅助宏 QEP_EXIT_() 立即执行源状态的退出。

- (2) 下一个转换类型是图 4.6(B) 所示的拓扑。检查此转换类型的条件是（source == super(target)），需要确定目标的超状态。此转换类型只需要进入目标状态，而不需要退出源状态。

- (3) 为继续推进，算法检查源状态的超状态。迄今收集的目标和源的超状态信息随后用于确定图 4.6(C) 和 (D) 中所示的两种转换类型。

- (4) 图 4.6(C) 中的转换拓扑是对等转换（也许是最常见的类型）。该转换拓扑可以通过检查条件（super(source) == super(target)）来确定，并需要退出源状态并进入目标状态。退出通过辅助宏 QEP_EXIT_() 立即执行。

- (5) 图 4.6(D) 所示的拓扑需要测试条件（super(source) == target），并且只涉及进入目标状态，而不涉及退出源状态。

- (6) 图 4.6(E) 所示的拓扑需要探测目标的所有超状态，直到找到与源匹配的状态或到达顶层状态。算法此部分中确定的目标状态层次结构存储在临时数组 path[] 中，随后被重复使用以按所需顺序执行目标状态配置的进入。请注意，进入路径 path[0] 已经保存目标本身，而 path[1] 保存先前步骤中发现的目标超状态。

- (7) 宏 Q_ASSERT() 实现了可定制的、适合嵌入式系统的断言。我在第 6 章的第 6.7 节中讨论了 QP 事件驱动平台中断言的使用。

- (8) 图 4.6(E) 中的转换拓扑是最后一种可能不需要退出源状态的拓扑，因此如果处理的转换不属于 (E) 类别，则必须退出源状态。





- (9) 图 4.6(F) 所示的拓扑需要遍历存储在数组 path[] 中的目标状态层次结构，以找到与仍保存在临时变量 s 中的源的超态的匹配。

- (10) 图 4.6(G) 和 (H) 所示的拓扑需要遍历存储在数组 path[] 中的目标状态层次结构，以找到与源的任何超态的匹配。

- (11) 因为每次与给定源超态的匹配扫描都会耗尽 LCA 的所有可能匹配，所以可以安全退出源的超态。

图 4.6(A) 到图 4.6(H) 所示的所有转换类型代表了所有有效的转换拓扑，每个格式正确的转换都应被识别为 (A) 到 (H) 中的一种情况。一旦 QHsm_dispatch() 检测到转换类型并执行直到 LCA 的所有必要退出操作，它必须进入目标状态配置。

- (12) 进入目标状态配置非常简单，只涉及一个简单的 for 循环，该循环以填充时的逆序扫描数组 path[]。

- (13) 目标状态可以是复合状态，也可以具有初始转换。因此，while 循环执行对目标的“钻探”，直到检测到叶状态。算法的这一部分与清单 4.10 中解释的 QHsm_init() 函数非常相似。

### 4.6 使用 QEP 实现 HSM 的步骤摘要

使用 QEP 事件处理器实现状态机是一个相当机械的过程，仅包含几个简单的步骤。你在第 1 章第 1.7 节中至少经历过一次该过程，我在那里解释了“飞行与射击”游戏中 Ship 状态机的实现。在这里，我介绍计算器状态机的实现，它在第 2 章第 2.4 节中设计，并且在本章中也一直作为示例。

当你知道如何编写一个 HSM 时，你就知道如何编写所有 HSM。因此，本节必然会重复第 1 章中的一些描述。但是，我认为将所有 HSM 编码步骤方便地汇总在一个节中，对日常编程工作会有帮助。此外，为了减少重复，我在这里用 C++ 描述状态机实现。如果你是 C 程序员，我希望到现在你对“类”和“继承”的概念更加熟悉，并知道如何在 C 中实现它们。

计算器状态机的 C++ 源代码位于目录 <qp>\<qpcpp>\examples\80x86\dos\tcpp101\calc 中，包含以下文件：

- calc.h 包含信号、事件以及指向 Calc 状态机的全局指针的声明。
- calc.cpp 包含 Calc 状态机结构的声明以及状态处理器函数的实现。
- bsp.h 包含板级支持包接口。
- bsp.cpp 包含特定于板的函数的实现。
- main.cpp 包含 main() 函数和事件循环。
- CALC.PRJ 是用于构建应用程序的 Turbo C++ 项目文件。

一如既往，我提供的代码是可执行的，我鼓励你尝试一下。你可以通过双击位于目录 <qp>\<qpcpp>\examples\80x86\dos\tcpp101\calc\dbg\CALC.EXE 中的可执行文件，在任何 Windows PC 上运行该示例。

计算器示例是交互式的，你可以用它进行计算。你使用键盘向应用程序发送按键事件；计算器显示器的状态显示在命令提示符处。计算器识别以下按键：0、1、…、9、+、-、*、/、=、C 和 E（取消输入，CE）。Esc 键终止应用程序。所有其他按键都被忽略。

图 4.7 显示了一张屏幕截图，你可以看到计算器如何处理表达式 2、-、-、-、2、=，该表达式在第 2 章中使 Visual Basic 计算器崩溃。我希望挑战你让基于状态机的计算器崩溃。计算器启动时显示对齐到显示器右边缘的零 [ 0]。在显示器右侧，你可以看到发送到计算器的按键。例如，第一个按键是 2。

按键事件后跟随计算器 HSM 响应按键事件所执行的动作序列。我建议你将此输出与图 2.18 中的计算器状态图进行对照。

![](img/7492738fd56bd2632c3f3134e0cf0873_218_0.png)

图 4.7：在 Windows 控制台中运行的计算器 HSM。

### 4.6.1 步骤 1：枚举信号

实现的第一步是枚举状态图（第 2 章中的图 2.18）所示状态机识别的所有信号，例如 C、CE、DIGIT_0、DIGIT_1_9 等等。

清单 4.9 显示了计算器状态机识别的所有信号的枚举。请注意，用户级信号不是从零开始，而是由常量 Q_USER_SIG 偏移。还请注意，按照 QEP 约定，所有信号都带有后缀 _SIG，以便轻松将信号与其他常量区分开。状态图中省略了后缀 _SIG 以减少杂乱。

### 4.6.2 步骤 2：定义事件

许多事件仅由信号组成，不需要任何其他参数。你可以直接将此类事件表示为头文件 <qep>/qep/include/qevent.h 中提供的 QEvent 结构体的实例。但是，某些事件需要参数。例如，计算器信号 DIGIT_1_9_SIG 仅表示按下了 1 到 9 中的某个数字键，但仅凭信号本身并不能告知我们是哪个数字键。缺失的信息以 key_code 参数的形式添加到事件中，该参数表示按下的键的代码。

> **注意**
> 
> 信号的粒度之所以这样选择，是因为计算器的行为实际上与确切按下哪个数字键无关（只有数字 0 需要与其他数字不同地处理，这就是为什么它被表示为单独的信号）。同样，计算器对所有运算符（+、-、*、/）的反应相同，因此所有运算符都由仅一个信号 OPER_SIG 表示。第 4.7.8 节讨论了如何实现最佳信号粒度。

calc.h 头文件的以下片段演示了如何添加事件参数。你定义一个从 QEvent 类继承的类（CalcEvt）。然后你将任意参数作为数据成员添加：

```
struct CalcEvt : public QEvent {
    uint8_t key_code;    // code of the key
};
```

### 4.6.3 步骤 3：派生特定状态机

在 QEP 中，层次状态机表示为 QHsm 抽象基类的子类，该类定义在头文件 <qep>\qcpp\include\qep.h 中。清单 4.13 演示了如何从 QHsm 派生 Calc（计算器）类。

> **注意**
> 
> 不应因为第 1 章中的 Ship 状态机示例是从 QActive 基类而非 QHsm 派生而感到困惑。如你在第 7 章中将看到的，QActive 是 QHsm 的子类，因此 Ship 状态机实际上是从 QHsm 派生的，尽管不是直接派生。

### 清单 4.13 从 QHsm 派生 Calc 类

```
class Calc : public QHsm {
private:
    double m_operand1; // the value of operand1 (extended state variable)
    uint8_t m_operator; // operator key entered (extended state variable)

public:
    Calc() : QHsm((QStateHandler)&Calc::initial) { // ctor
    }

protected:
    static QState initial   (Calc *me, QEvent const *e); // initial pseudostate
    static QState on        (Calc *me, QEvent const *e); // state handler
    static QState error     (Calc *me, QEvent const *e); // state handler
    static QState ready     (Calc *me, QEvent const *e); // state handler
    static QState entering  (Calc *me, QEvent const *e); // state handler
    static QState result    (Calc *me, QEvent const *e); // state handler
    static QState negated   (Calc *me, QEvent const *e); // state handler
    static QState negated1  (Calc *me, QEvent const *e); // state handler
    static QState operand1  (Calc *me, QEvent const *e); // state handler
    static QState zero      (Calc *me, QEvent const *e); // state handler
    static QState int1      (Calc *me, QEvent const *e); // state handler
    static QState frac1     (Calc *me, QEvent const *e); // state handler
    static QState opEntered (Calc *me, QEvent const *e); // state handler
    static QState negated2  (Calc *me, QEvent const *e); // state handler
    static QState operand2  (Calc *me, QEvent const *e); // state handler
    static QState entering2 (Calc *me, QEvent const *e); // state handler
    static QState int2      (Calc *me, QEvent const *e); // state handler
    static QState frac2     (Calc *me, QEvent const *e); // state handler
    static QState final     (Calc *me, QEvent const *e); // state handler
};
```

- (1) 你定义一个从 QHsm 基类继承的类（Calc）。
- (2) 你将任意扩展状态变量作为数据成员添加到派生类中。
- (3) 你通常提供默认构造函数（无参数的构造函数），它方便地封装了传递给 QHsm 构造函数的初始伪状态指针。
- (4) 你以所示签名提供初始伪状态作为静态成员函数。
- (5) 你以所示签名提供所有状态处理器作为静态成员函数。





### 4.6.4 第 4 步：定义初始伪状态

此处所示的初始伪状态 Calc::initial() 将指向其自身类（Calc *）的“me”指针作为第一个参数，并将事件指针作为第二个参数。这个特定的初始伪状态忽略该事件，但有时这样的初始化事件可以提供初始化状态机扩展状态变量所需的额外信息，因此非常有帮助。

```
QState Calc::initial(Calc *me, QEvent const * /* e */) {
    BSP_clear();
    return Q_TRAN(&Calc::on);
}
```

初始伪状态可以初始化扩展状态变量并执行任何其他操作，但其最重要的工作是使用 Q_TRAN() 宏设置状态机的默认状态，如所示。

### 4.6.5 第 5 步：定义状态处理程序函数

本章前面，在清单 4.5 中，你已看到 Calc::init1() 状态处理程序函数的示例。通常，每个状态处理程序函数都包含一个 switch 语句，用于根据事件信号 e->sig 进行区分。每个 case 由一个信号标记，并以“return Q_HANDLED()”或“return Q_TRAN(...)”结束。这两种返回语句之一都会通知 QEP 事件处理器，特定事件已被处理。另一方面，如果没有任何 case 执行，状态处理程序会通过最终的“return Q_SUPER(...)”语句退出，该语句通知 QEP 事件处理器，该事件需要由指定的超状态处理。

没有显式超状态的最高级状态（例如，计算器示例中的“on”状态）会隐式嵌套在顶层状态中。此类状态将 &QHsm::top 指定为 Q_SUPER() 宏的参数。

> **注意**
> 
> 状态处理程序函数中的最终返回语句是指定状态层次结构的唯一位置。因此，这一行代码是更改给定状态嵌套级别的单一维护点。

编写状态处理程序函数时，需要牢记 QEP 会出于各种原因调用它们：用于分层事件处理、用于执行入口和退出操作、用于触发初始转换，甚至仅用于获取给定状态处理程序的超状态。因此，不应假设状态处理程序仅为了处理 case 语句中列出的事件而被调用。还应避免 `switch` 语句之外的任何代码，尤其是会产生副作用的代码。

### 4.6.6 编写入口和退出操作

`qep.h` 头文件提供了两个保留信号 `Q_ENTRY_SIG` 和 `Q_EXIT_SIG`，QEP 事件处理器会将它们分别传递给相应的状态处理程序函数，以执行状态入口操作或退出操作。

因此，如本章前面清单 4.8 所示，要编写入口操作，你需要提供一个以信号 `Q_ENTRY_SIG` 标记的 `case` 语句，列出进入状态时要执行的所有操作，并以 "`return Q_HANDLED();`" 结束列表，这会通知 QEP 入口操作已被处理。

编写退出操作与此相同，只不过你需要提供一个以信号 `Q_EXIT_SIG` 标记的 `case` 语句，调用退出状态时要执行的操作，并以 "`return Q_HANDLED();`" 结束列表，这会通知 QEP 退出操作已被处理。

### 4.6.7 编写初始转换

每个复合状态（带有子状态的状态）都可以有自己的初始转换，在图中表示为从黑色圆点发出的箭头。例如，图 2.18 中的计算器状态 "on" 就有这样一个转换到子状态 "ready"。

QEP 提供了一个保留信号 `Q_INIT_SIG`，事件处理器会将其传递给相应的状态处理程序函数，以执行初始转换。

因此，如本章前面清单 4.8 所示，要编写初始转换，你需要提供一个以信号 `Q_INIT_SIG` 标记的 `case` 语句，列出初始转换时要执行的所有操作，然后使用 `Q_TRAN()` 宏指定目标子状态。`Q_TRAN()` 宏返回的状态会通知 QEP 初始转换已被处理。

UML 规范要求，初始转换的目标必须是源状态的直接或间接子状态。向非子状态（例如，同级状态或超状态）进行初始转换对应于格式错误的状态机，甚至可能导致事件处理器崩溃。请注意，初始转换不能具有保护条件。

### 4.6.8 编写内部转换

内部转换是对事件的简单响应，永远不会导致状态变更，因此也不会触发退出操作、入口操作或初始转换的执行。

要编写内部转换，你需要提供一个以触发信号标记的 case 语句，列出操作，并以“return Q_HANDLED()”结束列表，以通知 QEP 事件已被处理。

### 4.6.9 编写常规转换

清单 4.5 中的状态处理程序 Calc::init() 提供了两个常规状态转换示例。要编写常规转换，你需要提供一个以触发信号（例如 Q_POINT_SIG）标记的 case 语句，列出操作，然后使用 Q_TRAN() 宏指定目标状态。Q_TRAN() 宏返回的状态会通知 QEP 已发生转换。

Q_TRAN() 宏可以接受任何嵌套级别的目标状态，例如同级状态、子状态、超状态，甚至与转换源相同的状态（自转换）。

> **注意**
> 
> QEP 分层事件处理器会在任意状态转换期间（在 QHsm::dispatch() 函数中）自动处理适当退出操作和入口操作的执行。因此，状态机拓扑的任何更改（状态转换或状态嵌套的更改）只需重新编译状态处理程序函数。QEP 会自动处理为每个状态转换确定要执行的正确退出/入口操作和初始转换序列。

### 4.6.10 编写保护条件

保护条件（或简称守卫条件）是基于事件参数和/或与状态机关联的变量（扩展状态变量）的值动态求值的布尔表达式。以下 Calc::begin() 状态处理程序函数的定义展示了带有保护条件的状态转换示例。

```
QState Calc::begin(Calc * me, QEvent const * e) {
  switch (e->sig) {
    case QEP_SIG: {
      if (((CalcEvt const *)(e))->key_code == KEY_MINUS) {
        return Q_TRAN(&Calc::negated);
      }
      break;
    }
  }
  return Q_SUPER(&Calc::ready);
}
```

保护条件简单地映射到有条件地执行操作的 if 语句。请注意，只有 if 的 TRUE 分支包含“return Q_TRAN()”语句，这意味着只有 TRUE 分支会报告事件已被处理。如果未执行 TRUE 分支，break 语句会导致跳转到最终返回语句，该语句通知 QEP 事件未被处理。这符合 UML 语义，要求在保护条件求值为 FALSE 时将事件视为未处理。在这种情况下，事件应向上传播到更高层次的层次结构（即超状态）。

保护条件不仅适用于常规状态转换，也适用于内部转换。在这种情况下，保护条件映射到仅在 TRUE 分支中包含“return Q_HANDLED()”的 if 语句。内部转换的唯一区别是，你返回 Q_HANDLED() 宏而不是 Q_TRAN()。

### 4.7 使用 QEP 编写状态机时应避免的陷阱

QEP 分层事件处理器使得在 C 和 C++ 中构建高效且易于维护的状态机实现成为可能。然而，由于直接手动编码方法在构建状态机代码结构方面给予了你很大的自由度，因此也有可能错误地使用 QEP。本节总结了多年来各种 QEP 用户掉入的主要陷阱，并提供了一些关于如何最大限度地利用 QEP 的指导。





## 4.7.1 不完整的状态处理器

你应当只构建*完整*的状态处理器，即直接包含给定状态所属的所有状态机元素（例如所有动作、所有转换和所有守卫条件）的状态处理器函数，以便你或任何其他人随时能够仅使用该状态处理器函数，在图中明确无误地绘制出该状态。

关键在于你如何拆分代码。你不应以单个 C 语句为单位思考，而应在更高的抽象层面上思考，即使用第 4.6.5-4.6.10 节中为编码状态、转换、入口/退出动作、初始转换和守卫条件所定义的惯用法。

请考虑下面第 4.5.4 节中之前展示的计算器状态机的"on"状态处理器的问题实现：

```c
QState Calc_on(Calc *me, QEvent const *e) {
    switch (e->sig) {
        ...
        case C_SIG: {
            return Calc_onClear(me);        /* handle the Clear event */
        ...
        }
        return Q_SUPER(&QHsm_top);
    }
    ...
}

QState Calc_onClear(Calc *me) {
    BSP_clear();
    return Q_TRAN(&Calc_on);    /* transition to "on" */
}
```

这个 `Calc_on()` 状态处理器函数与第 4.5.4 节中讨论的原始实现仅在处理 `C_SIG` 信号的方式上有所不同。尽管问题实现在原则上与原始实现等价，并且运行方式完全相同，但该问题状态处理器是*不完整*的，因为它没有遵循第 4.6.9 节中关于编码状态转换的惯用法。特别是，该状态处理器隐藏了由 `C_SIG` 触发的自转换，仅凭这样一个不完整的状态处理器，你将无法正确地在图中绘制出该状态。

总结而言，使用 QEP 编码状态机时，也许最重要的原则是：代码既是状态机的*实现*，也是其*规范*。这种使用 QEP 编码状态机的视角将帮助你（以及其他人）直接从代码中轻松看出状态机结构，并轻松且明确地将代码映射回状态图。相反，结构任意的状态机代码，即使运行正确，也可能具有误导性，因此难以维护（另请参见 [Samek 03f]）。

## 4.7.2 格式不正确的状态处理器

所有非平凡的、语义丰富的形式主义（包括 UML 状态机）都允许构建格式不正确的结构。格式不正确的状态机本质上是错误的，而不仅仅是碰巧错误地表示了行为。例如，你可以绘制一个 UML 状态图，其中初始转换指向同级状态而非子状态，或者存在重叠守卫条件的冲突转换。特定的状态机实现技术（例如 QEP）会引入额外的“自掘坟墓”的机会。例如，可以编写一个嵌套于自身的状态处理器（状态处理器函数将返回指向自身的指针）。这样的状态机甚至无法在状态图中绘制出来，但使用 QEP 编码却非常容易。

本节将进一步探讨导致格式不正确的状态机的此类情况。通常，格式不正确的状态机会在 QEP 代码中导致断言违规（另请参见侧边栏“C 和 C++ 中的契约式设计”）。但是，某些病态情况（例如循环状态嵌套）可能会导致 QEP 事件处理器崩溃。

## 4.7.3 入口或退出动作内的状态转换

新手 QEP 用户有时会尝试使用 Q_TRAN() 宏在进入某个状态的入口动作内编码转换。这种情况通常发生在开发人员将状态图与流程图混淆（参见第 2.2.3 节）并认为进入的状态只是一个处理阶段，在入口动作完成后会自动进入下一阶段时。

UML 不允许在入口或退出动作中进行转换。在入口动作中编码状态转换的典型意图是：仅在某个条件下进入给定状态，并在另一个条件下转换到不同的状态。处理这种情况的正确方法是显式编码两个具有互补守卫条件和不同目标状态的转换。

## 4.7.4 事件指针的不正确强制转换

如第 4.3 节所述，事件参数在类继承过程中被添加到 QEvent 结构中。但是，事件被统一作为通用 QEvent* 指针传递给状态处理器函数，尽管它们指向各种派生事件类。这就是为什么你需要将通用 QEvent* 指针向下转换为特定事件子类的指针，例如如清单 4.4(5) 所示。

但是，要正确执行向下转换，你需要知道要转换为哪个派生事件。此时你拥有的唯一信息是事件的信号（e->sig()），因此仅凭信号就必须明确地标识派生事件结构。如果你将一个信号与多个事件类一起使用，就会出现问题，因为这样你可能会错误地将事件转换为错误的事件类。

## 4.7.5 在入口/退出动作或初始转换中访问事件参数

不正确事件转换的一个特定情况是，在处理入口/退出动作或初始转换时尝试访问事件参数。例如，如果一个状态只有一个由带参数的事件触发的入口转换，新手 QEP 用户有时会尝试在此状态的入口动作中访问这些参数。请考虑下面的假设代码示例：

```c
QState MyHSM::stateA(MyHSM *me, QEvent const *e) {
    switch (e->sig()) {
    case EVT_B_SIG: {
        ...
        /* the only way to transition to stateB */
        return Q_TRAN(&MyHSM::stateB);
    }
    }
    return Q_SUPER(&QHsm::top);
}

QState MyHSM::stateB(MyHSM *me, QEvent const *e) {
    switch (e->sig()) {
    case Q_ENTRY_SIG: {
        EvtB const *evtB = (EvtB const *)e; /* INCORRECT cast */
        if (evtB->foo != ...) ... /* INCORRECT access */
        ...
    }
    }
    return Q_SUPER(&QHsm::top);
}
```

由 EVT_B_SIG 触发的"stateA"中的转换是进入"stateB"的唯一方式。在"stateB"的入口动作中，程序员意识到需要与信号 EVT_B_SIG 关联的 EVT_B 结构中的某个参数 foo，并将通用事件转换为 (EvtB const *)。然而，这是不正确的转换，因为在进入"stateB"时，原始触发事件 EVT_B 已不再可访问。相反，入口动作由保留信号 Q_ENTRY_SIG 触发，该信号与 EVT_B 事件结构无关。这实际上是合乎逻辑的，因为一个状态可以通过许多不同的转换进入，每个转换由不同的事件触发，而在处理入口动作时，这些事件都不可访问。

处理这种情况的正确方法是直接在由该事件触发的转换上执行依赖于事件参数的操作，而不是在入口动作中执行。或者，可以将事件参数存储在扩展状态变量中（即你通过"me"指针访问的状态机结构的成员）。扩展状态变量随时可访问，因此也可以在入口/退出动作或初始转换中使用它们。

#### 4.7.6 初始转换指向非子状态

所有初始转换都必须指向定义初始转换的状态的直接或间接子状态。图 4.8(A) 显示了几个正确初始转换的示例。请注意，初始转换可以跨越多个状态层级，但它始终必须指向给定状态的直接或间接子状态。图 4.8(B) 显示了一个示例

![](img/7492738fd56bd2632c3f3134e0cf0873_228_0.png)

图 4.8：正确的 (A) 和不正确的 (B) 初始转换。





在"stateA1"中高亮显示的指向"stateA21"的初始转换。问题是"stateA21"不是"stateA1"的子状态，因此根据 UML 语义，图 4.8(B) 中的状态机格式不正确。在 QEP 中编码此类初始转换会导致事件处理器崩溃。

## 4.7.7 switch 语句外的代码

作为 QEP 用户，您需要了解，通过函数 `QHsm_dispatch()` 分发给状态机的每个事件都可能导致调用多个状态处理器函数，并且其中一些函数可能会被调用多次。这是因为事件处理器需要调用状态处理器函数来执行分层事件处理、处理入口/退出动作和初始转换，或者仅仅是为了发现给定状态的嵌套层级。因此，您不应假设给定事件会恰好调用一次状态处理器函数，因此应避免在专门用于事件的主 `switch` 语句之外编写任何代码，尤其是当代码具有副作用时。

例如，以下状态处理器函数肯定效率低下，而且很可能不正确，因为 `for` 循环在每次调用状态处理器时都会执行，而不仅仅是在 switch 语句中列为 case 的事件时执行。

```
QState MyHSM_stateA(MyHSM *me, QEvent const *e) {
    for (i = 0; i < N; ++i) { /* PROBLEMATIC: expensive loop outside switch */
        doSomethingExpensive();
    }
    switch (e->sig) {
        ...
    }
    return Q_SUPER(&QHsm_top);
}
```

您甚至应避免在主 `switch` 语句之外分配和初始化任何自动变量。我特别建议在每个 `case` 语句后使用花括号，以便您可以在每个单独的 `case` 语句中局部分配和初始化自动变量。以下代码片段说明了这种情况：

```
QState MyHSM_stateB(MyHSM *me, QEvent const *e) {
    uint32_t tmp = 0x12345678; /* initialization occurring every time */
    switch (e->sig) {
        ...
        case MY_EVT_SIG: {
            uint32_t tmp = 0x12345678; /* initialization only in this case */
        }
        ...
    }
    return Q_SUPER(&QHsm_top);
}
```

## 4.7.8 信号粒度不佳

没有什么比事件的适当粒度和语义更能影响状态机的复杂性和效率了。信号的最佳粒度介于太细和太粗两个极端之间。

如果您反复发现同一组信号以相同的方式处理，则信号粒度太细。例如，回顾计算器示例（第 2 章第 2.4 节）。计算器 HSM 以相同的方式处理所有数字 1 到 9。因此，为每个数字引入单独的信号会导致信号粒度过细，这会不必要地膨胀状态处理器函数（您会看到大量以相同方式处理的 case 列表）。相反，计算器状态图将整个 1 到 9 的数字组表示为仅一个信号，IDC_1_9_SIG（参见图 2.18）。

如果您发现自己频繁使用测试事件参数的守卫条件，则信号粒度太粗。在这种情况下，事件参数即实际信号。请考虑 Windows 消息 WM_COMMAND，它在 Windows GUI 应用程序中常用于应用程序的所有按钮和菜单。此信号太粗，因为 Windows 应用程序通常必须测试与 WM_COMMAND 关联的 wParam 参数来确定实际发生了什么。换句话说，wParam 的值即实际信号。在这种情况下，信号粒度过粗会导致次优（且不太优雅）的额外 switch 语句，该语句基于 wParam 并嵌套在 WM_COMMAND case 中。当您遇到太粗的信号时，首先应尝试在将信号分发到状态机之前重新定义或重新映射信号以达到适当的粒度级别。但是，如果您无法做到这一点，则应将所有实际信号直接包含在状态处理器中。

不幸的是，额外的信号分发层（例如基于 `wParam` 的 switch）最终往往出现在单独的函数中，这使得状态处理器在 4.7.1 节讨论的意义上不完整。

## 4.7.9 违反运行至完成语义

所有状态机形式化方法（包括 UML 状态图）都普遍假设事件处理的运行至完成（RTC）语义。RTC 意味着状态机必须始终在开始处理下一个事件之前完成对前一个事件的处理。RTC 限制源于这样一个事实：状态机必须始终在一个不可分割的步骤（RTC 步骤）中从一个 `stable` 状态配置一直到另一个 `stable` 状态配置。状态机在达到稳定状态配置之前不能接受事件。

QEP 实现中隐含了 RTC 语义，因为每次调用函数 `QHsm_dispatch()` 都代表一个 RTC 步骤。在单线程系统中（例如本章讨论的所有示例），RTC 语义不可能被违反，因为每个函数必须在再次被调用之前返回。但是，在多任务环境中，即使是像超级循环（main+ISRs）这样简单的环境，也很容易通过从 ISR 向状态机分发事件来违反 RTC 语义，而同一状态机在后台循环中仍在忙于处理前一个事件。

## 4.7.10 意外损坏当前事件

RTC 语义中一种非常棘手且难以调试的违反行为是，在 RTC 步骤完成之前意外损坏当前事件。请回顾，QEP 中的状态处理器函数仅接受事件指针，而不是整个事件对象的副本。因此，在当前 RTC 步骤完成之前，事件指针所指向的内存可能会被损坏。

例如，再次考虑超级循环（main+ISRs）架构。ISR 生成一个事件并设置一个全局标志以触发在后台运行的状态机。后台循环开始处理该事件，但在完成之前，另一个中断抢占了它。ISR 通过覆盖先前用于第一个事件的内存来生成另一个事件。尽管 ISR 只是设置标志而不是直接调用状态机，但 RTC 语义仍然被违反。

在多任务系统中保证 RTC 语义的通用解决方案是，在状态机忙时使用事件队列存储事件。用于线程安全的事件排队和分发到多个并发执行的状态机的机制可以被概括和重用，而不是为每个应用程序从头开始重新发明。几乎所有 GUI 系统（例如 Microsoft Windows、X Windows 等）都是此类可重用架构的示例。QEP 可以与几乎所有此类事件驱动基础设施一起使用。特别是，QEP 可以与专为实时嵌入式系统领域设计的 QF 事件驱动框架结合使用。我将在第 6 章介绍 QF 组件。

### 4.8 移植和配置 QEP

将 QEP 软件适应特定 CPU 和编译器称为移植。您通过提供 qep_port.h 头文件来移植和配置 QEP 事件处理器，该头文件被包含在构成 QEP 的所有源文件中（参见清单 4.1）。清单 4.14 显示了 80x86 CPU 的 qep_port.h 示例。

```
Listing 4.14 The qep_port.h header file for the 80x86 QEP port located in the directory <qep>\qpc\ports\80x86\dos\tcpp101\1\

#ifndef qep_port_h
#define qep_port_h

/* special keyword used for ROM objects (none for 80x86) */
(1) #define Q_ROM
    /* mechanism of accessing const objects in ROM (far pointers) */
(2) #define Q_ROM_VAR    far
(3) #define Q_SIGNAL_SIZE    /* 1-byte signal space (255 signals) */

/* exact-width types. WG14/N843 C99 Standard, Section 7.18.1.1 */
(4) typedef signed   char int8_t;
    typedef signed   int  int16_t;
    typedef signed   long int32_t;
    typedef unsigned char uint8_t;
    typedef unsigned int  uint16_t;
    typedef unsigned long uint32_t;
(5) #include "qep.h"    /* QEP platform-independent public interface */
#endif    /* qep_port_h */
```




- (1) Q_ROM 宏允许强制将常量对象（如查找表、常量字符串等）放置在 ROM 中，而不是宝贵的 RAM 中。对于采用哈佛架构（如 8051 或 Atmel AVR）的 CPU，代码空间和数据空间是分开的，并通过不同的 CPU 指令访问。编译器通常提供特定的扩展关键字来指定代码或数据空间，例如 IAR 8051 编译器中的“__code”扩展关键字。在此，对于 80x86 CPU，Q_ROM 宏的定义为空。

- (2) 宏 Q_ROM_VAR 指定用于访问 ROM 对象的指针类型，因为许多编译器为访问各种内存中的对象提供不同大小的指针。分配在 ROM 中的常量对象通常要求使用特定大小的指针（例如，远指针）来访问 ROM 对象。有效的 Q_ROM_VAR 宏定义示例是 __far（Freescale HC(S)08 编译器）。

### 注意

宏 Q_ROM 和 Q_ROM_VAR 指向对象声明的不同部分。宏 Q_ROM 指定用于分配对象的 ROM 内存类型。这使得编译器能够为采用哈佛架构的 CPU 生成访问此类 ROM 对象的不同指令。另一方面，宏 Q_ROM_VAR 指定访问 ROM 数据的指针大小（例如，“远”指针），因此它仅指对象地址的大小，而非对象本身。Q_ROM_VAR 宏对于冯·诺依曼机很有用。

如果未定义宏 Q_ROM 或 Q_ROM_VAR，qep.h 头文件将提供默认的空定义，这意味着不需要特殊的扩展关键字即可正确分配和访问常量对象。

- (3) 宏 Q_SIGNAL_SIZE 配置 qsignal 类型（参见第 4.3.1 节）。如果未定义该宏，qep.h 中将选择默认的 1 字节。有效的 Q_SIGNAL_SIZE 值 1、2 或 4 分别对应 uint8_t、uint16_t 和 uint32_t 的 QSignal。QSignal 数据类型决定了应用程序中信号数值的动态范围。

- (4) 移植 QEP 需要提供与所用 CPU 和编译器选项一致的 C99 标准定宽整数类型。对于较新的 C 和 C++ 编译器，只需包含编译器厂商提供的标准头文件 <stdint.h> 即可。对于预标准编译器，需要提供六种基本定宽整数类型的 typedef。

- (5) 平台特定的头文件 qep_port.h 必须包含平台无关的头文件 qep.h。

### 4.9 总结

几乎所有实际的状态机都能从层次状态嵌套实现的行为复用中获益匪浅。传统上，状态层次被视为一种高级特性，它强制要求由 CASE 工具自动合成代码。然而，使用通用事件处理器可以实现非常直接的 HSM 手动编码。

本章描述了名为 QEP 的小型通用层次事件处理器的内部工作原理。该事件处理器仅包含两个类：用于派生状态机的 QHsm 和用于派生带参数事件的 QEvent。QHsm 类中实现的事件分派算法多年来经过精心优化，兼顾速度和空间。最新版本的 QEP 每个状态机在 RAM 中只需要一个函数指针，并通过非常审慎地设置自动变量大小以及避免对状态处理器函数进行任何递归调用来最小化栈使用。状态处理器函数是廉价的商品，可使用的数量没有限制（代码空间除外）。

使用 QEP 实现 HSM 非常直接，因为层次事件处理器为你完成了大部分繁重工作。事实上，即使是最复杂的 HSM 的编码，也只需应用几条简单规则，就变成了一项相当简单的练习。随着设计的演进，QEP 允许轻松更改状态机拓扑。特别是，无需手动编码转换链。要更改转换的目标，请修改 Q_TRAN() 宏的参数。同样，要更改给定状态的超态，请修改 Q_SUPER() 宏的参数。所有这些更改都局限在一行代码中。

使用 QEP 编码状态机时，最重要的视角是：源代码既是实现，也是状态机的可执行规范。不要从单个 C 或 C++ 语句的角度思考，而应从状态机元素的角度思考，例如状态、转换、入口/退出动作、初始转换和守卫条件。当你做出这种量子飞跃后，你将不再为晦涩的 if-else“意大利面条式”代码而苦恼。你将开始从更高的抽象层面思考将行为划分为状态的最佳方式、任何给定时间可用的事件，以及适合你状态机的最佳状态层次。

## 状态模式

> 科学是一系列成功的配方。
> —— 保罗·瓦莱里

在上一章中，你学习了如何使用名为 QEP 的通用层次事件处理器在 C 和 C++ 中实现层次状态机（HSM）。事实上，QEP 在状态模型和代码之间实现了一种相当机械的一对一映射。经过一点练习，你会忘记自己正在费力地将状态模型翻译成代码；相反，你将直接在 C 或 C++ 中构建状态机。

到这一点，你将不再为 15 层的 if-else 语句和无数标志而苦恼。你将开始从更高的抽象层面思考将行为划分为状态的最佳方式、状态机的结构以及事件交换机制。

然而，为非平凡状态机设计良好的结构并不容易。有经验的开发者知道，可复用且灵活的状态机设计第一次就做好很难。然而，有经验的设计师反复实现良好的状态机，而新手则被可用选项压得喘不过气，往往回到他们以前使用过的晦涩 if-else 结构和大量标志上。

区分专家与新手的一点在于：能够识别过去遇到的问题之间的相似性，并复用经过验证的有效解决方案。为了分享专业知识，面向对象设计师开始将反复出现问题的经过验证的解决方案编目为面向对象设计模式 [GoF 95]。同样，状态模式也开始出现 [Douglass 99]。与关注以最佳方式结构化类和对象的 OO 模式不同，状态模式关注以有效方式结构化状态、事件和转换。

状态模式具有以下五个基本要素，与 OO 模式一样：

- 模式名称。一两个词表示模式的问题、解决方案和后果。良好的名称至关重要，因为它将成为你词汇的一部分。
- 问题。对模式所解决问题的解释。问题通常由示例引出。
- 解决方案。对构成解决方案的元素（状态、转换、事件、动作和扩展状态变量）及其关系、职责和协作的描述。
- 示例代码。对模式实例的具体实现的展示。通常示例代码实现引出的示例。
- 后果。应用模式的结果和权衡。

在本章中，我提供了五种基本状态模式的微型目录（表 5.1）。前两种是解决常见问题的相对简单的状态机方案。其他三种只是在 UML 状态机包（OMG 07）中发现的更高级或更昂贵的功能，但 QEP 事件处理器不直接支持。所有这些模式的主导主题是通过层次状态嵌套复用行为，这与之前记录的主要围绕正交区域 [Douglass 99] 的状态模式形成对比。此处介绍的状态模式的额外区别在于，所有模式都配有可执行代码示例。仅凭状态图不足以理解状态模式，因为魔鬼总是隐藏在细节中。要真正有用，模式必须附带一个具体的工作示例，帮助你真正理解和评估模式，并为你自己的实现提供良好的起点。

本章中的许多示例是使用我将在第 6 章正式介绍的 QF 实时框架实现的。QEP 组件本身不足够，因为它仅提供被动事件处理器，缺少事件循环、事件排队和定时服务等基本元素。QF 框架提供了这些缺失的组件。然而，所有模式也可以与任何其他事件驱动基础设施（如 GUI 系统（Windows、Mac、X11 等））配合使用。





### 表 5.1：本章涵盖的状态模式摘要

| 模式名称 | 意图 |
|---|---|
| 终极钩子（第 5.1 节） | 提供统一的外观和感觉，但允许客户端专门定制系统行为的每个方面。 |
| 提醒（第 5.2 节） | 创建一个事件并将其发布给自身。 |
| 延迟事件（第 5.3 节） | 控制事件序列。 |
| 正交组件（第 5.4 节） | 将状态机用作组件。 |
| 转移至历史（第 5.5 节） | 转移到给定复合状态的最近状态配置。 |

本章描述的状态模式均未涉及新颖或未经验证的状态机设计。事实上，按定义，状态模式是解决反复出现问题的经过验证的方案，实际应用于成功的现实事件驱动系统中。然而，大多数基本状态模式此前从未被文档化过（至少未以如此详细的程度并配以可执行代码进行说明）。它们要么是各种编程社区（例如 GUI 社区或嵌入式系统社区）的民间传说的一部分，要么是某些成功系统的元素，这两者对初学者设计者来说都不易学习。因此，尽管这些状态机设计并非新颖，但此处以一种新颖且更易于理解的方式呈现。

### 5.1 终极钩子

### 5.1.1 意图

提供处理事件的通用设施和策略，但允许客户端覆盖并专门定制系统行为的每个方面。

### 5.1.2 问题

许多事件驱动系统需要一致的事件处理策略。在 GUI 设计中，这种一致性是用户界面特征外观和感觉的一部分。挑战在于在系统级软件中提供这种通用外观和感觉，以便客户端应用程序可以轻松将其用作默认值。同时，如果客户端选择，它们必须能够轻松覆盖默认行为的每个方面。

### 5.1.3 解决方案

解决方案是应用差异编程，或者更具体地说，在此情况下应用分层状态嵌套的概念。复合状态可以定义默认行为（通用外观和感觉），并为嵌套客户端子状态提供“外壳”。状态嵌套的语义提供了所需的机制，即首先在客户端代码（嵌套状态）的上下文中处理所有事件，并自动将所有未处理的事件转发给超状态（默认行为）。这样一来，客户端代码拦截每个刺激并可以覆盖行为的每个方面。要重用默认行为，客户端只需忽略该事件并让超状态处理它（子状态从超状态继承行为）。

图 5.1 显示了使用为状态改编的协作表示法的终极钩子状态模式 [OMG 07]。标记为 «状态模式» 的虚线椭圆表示状态之间的协作。从椭圆发出的虚线箭头表示模式中的状态角色。扮演这些角色的状态显示为粗边框。例如，状态“generic”扮演模式的通用超状态角色，而状态“specific”扮演特定子状态的角色。

![](img/7492738fd56bd2632c3f3134e0cf0873_239_0.png)

图 5.1：终极钩子状态模式。

这样的图表试图传达抽象模式，但只能显示模式的具体示例（实例）。在此实例中，图 5.1 中的具体“generic”状态将事件 A 和 B 作为内部转换，将事件 C 作为转移到自身，并将事件 D 作为状态机的终止。具体的“specific”状态覆盖事件 A 并提供其自身的初始化和清理（分别在入口和退出动作中）。当然，模式的另一个实例可以实现完全不同的事件和动作。

此状态图中说明了几个值得注意的惯用法。首先是状态机的整体规范结构，在最高级别，它仅由一个复合状态组成（模式的通用超状态角色）。几乎每个应用程序都可以从拥有这样的最高级别状态中受益，因为它是定义随后由整个（任意复杂的）子状态机继承的通用策略的理想位置。

> **注意**
> 
> 如第 2 章第 2.3.2 节所述，每个 UML 状态机都是隐式顶层状态的子状态机，因此具有此处提出的规范结构。但是，由于您无法覆盖顶层状态，因此需要另一个可自定义的最高级别状态。

在这样的规范结构中，重置状态机的一个有用惯用法是在“generic”超状态中进行空（无动作）的自身转换（图 5.1 中的转换 C）。这种转换会导致从所有嵌套状态（包括“generic”超状态）递归退出，然后从最高级别状态的初始转换开始进行初始化。这种重置状态机的方式可能是最安全的，因为它通过执行退出动作保证了正确的清理，并通过入口动作和嵌套初始转换保证了干净的初始化。同样，终止状态机的最安全方式是通过从“generic”超状态显式转换到“final”状态（图 5.1 中的转换 D），因为所有相关的退出动作都会被执行。QEP 事件处理器不提供通用最终状态（在 UML 中表示为靶心）。相反，图 5.1 中的状态图提出了一种惯用法，它由一个名为“final”的显式状态组成，其入口动作中编码了应用程序特定的终止。1

### 5.1.4 示例代码

终极钩子状态模式的示例代码位于目录 `<qp>\<qp>\examples\80x86\dos\tcpp01\hook\` 中。您可以通过双击 `\dbg\` 子目录中的文件 HOOK.EXE 来运行该应用程序。图 5.2 显示了 HOOK.EXE 应用程序生成的输出。清单 5.1 显示了图 5.1 中终极钩子模式的示例实现。

1 第 2 章设计并在第 4 章编码的计算器 HSM 提供了使用这些惯用法来重置和终止的规范状态机结构示例。

![](img/7492738fd56bd2632c3f3134e0cf0873_241_0.png)

图 5.2：HOOK.EXE 生成的输出。

清单 5.1 终极钩子示例代码（文件 hook.c）。

```
(1) #include "qep_port.h"

(2) typedef struct UltimateHookTag { /* UltimateHook state machine */
    QHsm super; /* derive from QHsm */
} UltimateHook;

void UltimateHook_ctor (UltimateHook *me); /* ctor */

(3) QState UltimateHook_initial (UltimateHook *me, QEvent const *e);
QState UltimateHook_generic (UltimateHook *me, QEvent const *e);
QState UltimateHook_specific (UltimateHook *me, QEvent const *e);
QState UltimateHook_final (UltimateHook *me, QEvent const *e);

(4) enum UltimateHookSignals { /* enumeration of signals */
    A_SIG = Q_USER_SIG,
    B_SIG,
    C_SIG,
    D_SIG
};

/* .................................................... */
void UltimateHook_ctor(UltimateHook *me) {
    QHsm_ctor(&me->super, (QStateHandler)&UltimateHook_initial);
}

/* .................................................... */
QState UltimateHook_initial(UltimateHook *me, QEvent const *e) {
    printf("top-INIT;");
    return Q_TRAN(&UltimateHook_generic);
}

/* .................................................... */
QState UltimateHook_final(UltimateHook *me, QEvent const *e) {
    switch (e->sig) {
case Q_ENTRY_SIG: {
    printf("*final-ENTRY (terminate);\nBye!Bye!\n");
    exit(0);
    return Q_HANDLED();
    }
return Q_SUPER(&QHsm_top);
}
/*********************************************************************/
QState UltimateHook_generic(UltimateHook *me, QEvent const *e) {
switch (e->sig) {
...
case Q_INIT_SIG: {
    printf("*generic-INIT;*");
    return Q_TRAN(&UltimateHook_specific);
    }
case A_SIG: {
    printf("*generic-A;*");
    return Q_HANDLED();
    }
case B_SIG: {
    printf("*generic-B;*");
    return Q_HANDLED();
    }
case C_SIG: {
    printf("*generic-C(reset);*");
    return Q_TRAN(&UltimateHook_generic);
    }
case D_SIG: {
    return Q_TRAN(&UltimateHook_final);
    }
}
return Q_SUPER(&QHsm_top);
}
/*********************************************************************/
QState UltimateHook_specific(UltimateHook *me, QEvent const *e) {
switch (e->sig) {
case Q_ENTRY_SIG: {
    printf("*specific-ENTRY;*");
    return Q_HANDLED();
    }
case Q_EXIT_SIG: {
    printf("*specific-EXIT;*");
    return Q_HANDLED();
    }
}
```



```
(9) case A_SIG: {
    printf("*specific-A:*");
    return Q_HANDLED();
    }
}
return Q_SUPER(&UltimateHook_generic); /* the superstate */
}
```

- (1) 每个 QEP 应用程序都需要包含 qep_port.h（参见第 4 章第 4.8 节）。
- (2) 结构 UltimateHook 派生自 QHsm。
- (3) UltimateHook 声明了 initial() 伪状态和三个状态处理器函数：generic()、specific() 和 final()。
- (4) 信号 A 到 D 已枚举。
- (5) "generic" 状态中的自转移表示重置惯用法。
- (6) 到显式 "final" 状态的转移表示终止惯用法。
- (7,8) "specific" 状态中的入口和退出动作提供初始化和清理。
- (9) "specific" 状态中的内部转移 A 覆盖了 "generic" 超态中的相同转移。

部署 Ultimate Hook 模式的一种选择是将代码组织成一个库，该库故意不包含 UltimateHook_specific() 状态处理器函数的实现。客户端随后必须提供自己的实现并链接到该库以获得通用行为。使用此技术的设计示例是 Microsoft Windows，它要求客户端代码定义 WinMain() 函数，以便 Windows 应用程序可以链接。

C++ 版本的另一种选择是按如下方式声明 UltimateHook::specific() 状态处理器：

```
QState UltimateHook::specific(UltimateHook *me, QEvent const *e) {
    return me->v_specific(e); /* virtual call */
}
```

其中，成员函数 `UltimateHook::v_specific(QEvent const *e)` 在 C++ 中被声明为纯虚成员函数。这将迫使客户端通过子类化 `UltimateHook` 类来为纯虚状态处理器函数 `v_specific()` 提供实现。这种方法将行为继承与传统类继承相结合。更准确地说，在此情况下，Ultimate Hook 代表了模板方法设计模式 [GoF 95] 的一个特殊实例。

## 5.1.5 后果

此处以最受限的版本介绍了 Ultimate Hook 状态模式——即其在 GUI 系统（例如 Microsoft Windows）中的使用方式。特别是，通用超态和特定子态均不表现出任何有趣的状态机拓扑。唯一的重要特征是层级状态嵌套，它可以在“特定”子态内递归应用。例如，在任何级别，GUI 窗口都可以有嵌套子窗口，这些子窗口在父窗口之前处理事件。

然而，即使是在此最受限的版本中，Ultimate Hook 状态模式也是重用行为的基本技术。事实上，每个使用规范结构的状态模型都隐式地应用了此模式。

Ultimate Hook 状态模式有以下后果：

- “特定”子态只需了解其覆盖的那些事件。
- 可以轻松地将新事件添加到高级别“通用”超态，而不影响“特定”子态。
- 移除或更改客户端已使用的事件的语义很困难。
- 将每个事件通过多层嵌套传播（如果“特定”子态具有递归嵌套的子态）可能代价高昂。

Ultimate Hook 状态模式与模板方法 OO 设计模式密切相关，并可以通过应用整个状态机的继承来推广。

### 5.2 提醒

### 5.2.1 意图

通过发明一个事件并将其发布到自身，使状态图拓扑更加灵活。

### 5.2.2 问题

在状态建模中，系统中松散相关的功能常常由一个共同事件强耦合。例如，考虑周期性数据采集，其中产生数据的传感器需要以预定速率轮询。假设以所需速率向系统分发周期性 TIMEOUT 事件，以提供轮询传感器的刺激。由于系统只有一个外部事件（TIMEOUT 事件），因此似乎该事件需要同时触发传感器的轮询和数据的处理。一种直截了当但非最优的解决方案是将状态机组织为两个不同的正交区域（用于轮询和处理）。2 然而，正交区域增加了事件分发的成本（参见“正交组件”模式），并且要求区域之间进行复杂的同步，因为轮询和处理并不完全独立。

### 5.2.3 解决方案

一种更简单、更高效的解决方案是发明一个刺激（DATA_READY），并将其传播到自身，作为数据已准备好进行处理的提醒（图 5.3）。这个新刺激提供了一种在不使用正交区域的情况下将轮询与处理解耦的方法。此外，您可以使用状态嵌套将这两个功能安排在层级关系中，3 这使您对行为有更多控制。

在最基本的安排中，“处理”状态可以是“轮询”状态的子态，并可以简单地继承“轮询”行为，以便轮询在处理的后台进行。但是，“处理”状态也可以选择覆盖轮询。例如，为了防止用传感器数据淹没 CPU，处理可能会偶尔抑制轮询。图 5.3 中的状态图说明了此选项。“处理”的“忙碌”子态覆盖了 TIMEOUT 事件，从而防止该事件在更高级别的“轮询”超态中被处理。

此解决方案的进一步灵活性在于对发明的 DATA_READY 事件生成进行精细控制，该事件不必在原始 TIMEOUT 事件的每次发生时都发布。例如，为了提高性能，“轮询”状态可以缓冲原始传感器数据，并且仅在缓冲区填满时才生成 DATA_READY 事件。图 5.3 使用 if (...) 条件说明了此选项，该条件位于“轮询”状态中的 postFIFO(me, DATA_READY) 动作之前。

![图 5.3：提醒状态模式。](img/7492738fd56bd2632c3f3134e0cf0873_246_0.png)

### 5.2.4 示例代码

提醒状态模式的示例代码位于目录 <qp>\qp c\examples\80x86\dos\tcpp11\reminder 中。您可以通过双击 dbg\ 子目录中的文件 REMINDER.EXE 来运行该应用程序。图 5.4 显示了 REMINDER.EXE 应用程序生成的输出。该应用程序打印每个状态进入（到“忙碌”或“空闲”）以及 TIMEOUT 事件在“轮询”和“处理”中分别被处理的次数。清单 5.2 显示了图 5.3 中提醒模式的示例实现。

![图 5.4：REMINDER.EXE 生成的输出。](img/7492738fd56bd2632c3f3134e0cf0873_246_1.png)

提醒状态模式将提醒事件发布到自身。此操作涉及事件排队，原始 QEP 事件处理器不支持。因此，示例代码同时使用 QEP 事件处理器和 QF 实时框架，它们都是 QP 事件驱动平台的组件。QF 组件提供事件排队和时间事件，示例代码中都使用了这两者。

```
Listing 5.2 The Reminder sample code (file reminder.c)
(1) #include "qp_port.h" /* QP interface */
    #include "bsp.h" /* board support package */
    enum SensorSignals {
    TIMEOUT_SIG = Q_USER_SIG, /* the periodic timeout signal */
(2) DATA_READY_SIG, /* the invented reminder signal */
    TERMINATE_SIG /* terminate the application */
    }; ........................
    typedef struct SensorTag { /* the Sensor active object */
    QActive super_; /* derive from QActive */
(3) QTimeEvt timeEvt; /* private time event generator */
    uint16_t pollCtr;
    uint16_t procCtr;
(4) } Sensor;
    void Sensor_ctor(Sensor *me); /* hierarchical state machine ... */
    QState Sensor_initial (Sensor *me, QEvent const *e);
    QState Sensor_polling (Sensor *me, QEvent const *e);
    QState Sensor_processing(Sensor *me, QEvent const *e);
    QState Sensor_idle (Sensor *me, QEvent const *e);
    QState Sensor_busy (Sensor *me, QEvent const *e);
    QState Sensor_final (Sensor *me, QEvent const *e);
    /* .................................................... */
    void Sensor_ctor(Sensor *me) {
    QActive_ctor((QActive*)super, (QStateHandler)&Sensor_initial);
(5) QTimeEvt_ctor(&me->timeEvt, TIMEOUT_SIG); /* time event ctor */
    } /* HSM definition--------------------------------------*/
    QState Sensor_initial(Sensor *me, QEvent const *e) {
    me->pollCtr = 0;
    me->procCtr = 0;
(6) return Q_TRAN(&Sensor_polling);
    }
```



/*........................................................................*/
QState Sensor_final(Sensor *me, QEvent const *e) {
    switch (e->sig) {
        case Q_ENTRY_SIG: {
            printf("final-ENTRY;\nBye!Bye!\n");
            BSP_exit(); /* terminate the application */
            return Q_HANDLED();
        }
    }
    return Q_SUPER(&QHsm_top);
}

/*........................................................................*/
QState Sensor_polling(Sensor *me, QEvent const *e) {
    switch (e->sig) {
        case Q_ENTRY_SIG: { /* periodic timeout every 1/2 second */
(7)        QTimeEvt_postEvery((QEvt *)me, (QActive *)me,
                             BSP_TICKS_PER_SEC/2);
            return Q_HANDLED();
        }
        case Q_EXIT_SIG: {
            QTimeEvt_disarm(&me->timeEvt);
            return Q_HANDLED();
        }
        case Q_INIT_SIG: {
            return Q_TRAN(&Sensor_processing);
        }
(8)    case TIMEOUT_SIG: {
            static const QEvent reminderEvt = { DATA_READY_SIG, 0 };
            ++me->pollCtr;
            printf("polling %3d\n", me->pollCtr);
            if ((me->pollCtr & 0x3) == 0) { /* modulo 4 */
(9)            QActive_postFIFO((QActive *)me, &reminderEvt);
            }
            return Q_HANDLED();
        }
        case TERMINATE_SIG: {
            return Q_TRAN(&Sensor_final);
        }
    }
    return Q_SUPER(&QHsm_top);
}

/*........................................................................*/
QState Sensor_processing(Sensor *me, QEvent const *e) {
    switch (e->sig) {
        case Q_INIT_SIG: {
            return Q_TRAN(&Sensor_idle);
        }
    }
    return Q_SUPER(&Sensor_polling);
}

/*..........................................................................*/
QState Sensor_idle(Sensor *me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        printf("idle-ENTRY;\n");
        return Q_HANDLED();
        }
    case DATA_READY_SIG: {
        return Q_TRAN(&Sensor_busy);
        }
    }
    return Q_SUPER(&Sensor_processing);
}

/*..........................................................................*/
QState Sensor_busy(Sensor *me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        printf("busy-ENTRY;\n");
        return Q_HANDLED();
        }
    case TIMEOUT_SIG: {
        ++me->procCtr;
        printf("processing %3d\n", me->procCtr);
        if ((me->procCtr & 0x1) == 0) { /* modulo 2 */
            return Q_TRAN(&Sensor_idle);
            }
        }
    return Q_HANDLED();
    }
    return Q_SUPER(&Sensor_processing);
}

- (1) Reminder 状态模式将提醒事件发布给自身。此操作涉及事件排队，原始 QEP 事件处理器不支持该操作。示例代码使用完整的 QP，其中包括 QEP 事件处理器和 QF 实时框架。QF 提供事件排队以及定时事件，示例代码中两者均已使用。

NOTE
事件排队和事件驱动的定时服务在几乎所有事件驱动基础设施中均可用。例如，Windows GUI 应用程序可以调用 PostMessage() Win32 API 来排队消息，并使用 WM_TIMER 消息接收定时器更新。

- (2) 发明的提醒事件信号（在此例中为 DATA_READY）与系统中的所有其他信号一样被枚举。

- (3) Sensor 状态机派生自 QF 类 QActive，该类结合了 HSM、事件队列和执行线程。QActive 类实际上派生自 QHsm，这意味着 Sensor 也间接派生自 QHsm（有关更多详细信息，请参见第 6 章）。

- (4) Sensor 状态机声明其自己的私有定时事件。定时事件由 QF 实时框架管理。第 7 章中的第 7.7 节详细介绍了 QTimeEvt 设施。

- (5) 必须实例化定时事件，此时它将永久关联到给定信号（在此例中为 TIMEOUT_SIG）。

- (6) 最顶层的初始转换进入“polling”状态，而该状态又进入“idle”子状态。

- (7) 进入“polling”状态时，定时事件被武装，以每秒生成两次 TIMEOUT_SIG 事件的周期性速率。

NOTE
在 QF 中，如同在其他每个 RTOS 中一样，时间单位是“时间刻”。板级支持包（BSP）定义常数 BSP_TICKS_PER_SEC，将刻率与秒联系起来。

- (8) 武装后，定时事件以编程速率产生 TIMEOUT_SIG 事件。由于“idle”状态和“processing”状态均不处理 TIMEOUT_SIG 信号，因此该信号最初在“polling”超状态中处理。

- (9) 在较低速率下（在此示例中每四次一次），“polling”状态生成提醒事件（DATA_READY），并将其发布给自身。事件发布通过调用 QF 实时框架提供的 QActive_postFIFO() 函数来完成。

- (10) 提醒事件导致从“idle”到“busy”的转换。

- (11) “busy”状态覆盖 TIMEOUT_SIG 信号，并在几次 TIMEOUT 事件后转换回“idle”。然后循环重复。

## 5.2.5 后果

尽管在概念上非常简单，Reminder 状态模式却有深远的后果。它可以解决比示例中所示多得多的问题。你可以将其用作“瑞士军刀”来修复状态机拓扑中几乎任何问题。

例如，你还可以将 Reminder 惯用法应用于消除棘手的完成转换，在 UML 规范中，这些转换没有显式触发器（它们由完成事件隐式触发，也称为匿名事件）。QEP 事件处理器要求所有转换都有显式触发器；因此，QEP 不支持完成转换。但是，Reminder 模式提供了一个变通方法。你可以为每个转换发明一个显式触发器，并将其发布给自身。这种方法实际上让你对行为有更好的控制，因为你可以显式指定完成标准。

Reminder 模式的另一个重要应用是将较长的 RTC 步骤分解为较短的步骤。如第 6 章中更详细地解释的那样，长 RTC 步骤会降低状态机的响应性，并给事件队列带来更大压力。Reminder 模式可以帮助你分解 CPU 密集型处理（例如，迭代），其方式与你在计算机显示器上贴一张便利贴以提醒自己在某人打断你时，在某项冗长任务中停止的位置相同。你还可以发明事件参数来传达上下文，这将允许下一步从上一步停止的地方继续（例如，下一次迭代的索引）。以这种方式分段处理冗长处理的优势在于，其他（也许更紧急）事件可以“插队”，使状态机能够更及时地处理它们。

在实现事件发布时，你基本上有两种选择：先进先出（FIFO）或后进先出（LIFO）策略，两者均由 QF 实时框架支持（参见第 6 章）。FIFO 策略适用于分解较长的 RTC 步骤。你希望在状态机忙碌期间可能积累的其他事件之后排队 Reminder 事件，以便其他事件有机会在 Reminder 之前插队。但是，在其他情况下，你可能希望处理一系列不可中断的已发布事件（这样的序列实际上形成一个扩展的 RTC 步骤4）。在这种情况下，你需要 LIFO 策略，因为使用该策略发布的提醒事件保证是下一个要处理的事件，且没有其他事件可以超越它。

> NOTE
> 你应始终非常谨慎地使用 LIFO 策略，因为它会更改事件顺序。特别是，如果多个事件使用 LIFO 策略发布到事件队列，并且在此期间没有从队列中删除任何事件，则队列中这些事件的顺序将被颠倒。

### 5.3 延迟事件

### 5.3.1 意图

通过修改事件的排序来简化状态机。

### 5.3.2 问题

在设计响应式系统时，最大的挑战之一是此类系统必须随时准备处理每个事件。但是，有时事件会在特别不合适的时刻到达，此时系统正处于某个复杂事件序列的中途。在许多情况下，事件的性质使得它可以推迟（在一定限度内），直到系统完成当前序列，此时可以调用该事件并方便地处理。

例如，考虑服务器应用程序处理事务（例如，来自 ATM3 终端）的情况。一旦事务开始，它通常会经历一系列处理过程，首先是从远程终端接收数据，然后是对事务进行授权。不幸的是，新的事务请求以随机时间到达服务器，因此有可能收到一个



在服务器仍在忙于处理上一笔事务时收到请求。一种选择是忽略该请求，但这可能不可接受。另一种选择是立即开始处理新事务，这会极大地使事情复杂化，因为多个未完成的事务需要同时处理。

## 5.3.3 解决方案

解决方案是推迟新请求，并在更合适的时间处理它，这实际上会改变呈现给状态机的事件序列。

UML 状态图直接支持这种机制（参见第 2 章的第 2.3.11 节），方法是允许每个状态指定一组延迟事件。只要某个事件位于当前活动状态配置的合并延迟列表上，它就不会被呈现给状态机，而是被排队以供以后处理。在状态转换时，不再延迟的事件会被自动调度并分发给状态机。

图 5.5 说明了基于此机制的解决方案。事务服务器状态机从“idle”状态开始。NEW_REQUEST 事件会导致转换到“busy”状态的一个子状态。“busy”状态会延迟 NEW_REQUEST 事件（请注意“busy”状态内部转换隔室中的特殊“deferred”关键字）。当服务器仍处于“busy”状态的任何子状态时，任何到达的 NEW_REQUEST 都会自动延迟。在 AUTHORIZED 转换回“idle”状态时，NEW_REQUEST 会被自动调度。然后请求在“idle”状态中处理，就像任何其他事件一样。

![](img/7492738fd56bd2632c3f3134e0cf0873_253_0.png)

层级状态嵌套极大地使事件延迟复杂化，因为当前状态的所有超状态中的延迟列表都会对该机制产生贡献。

轻量级 QEP 事件处理器不支持 UML 规范中功能强大但较为沉重的事件延迟机制。但是，您可以通过显式延迟和调度事件来实现相同的功能。事实上，QF 实时框架通过提供 defer() 和 recall() 操作来支持事件延迟。

![](img/7492738fd56bd2632c3f3134e0cf0873_254_0.png)

图 5.6：延迟事件状态模式。

图 5.6 展示了如何将显式的 defer() 和 recall() 操作集成到 HSM 中以实现所需效果。“busy”状态中的内部转换 NEW_REQUEST 会拦截在任何子状态中接收到的任何 NEW_REQUEST。这个内部转换调用 defer() 操作来推迟事件。“idle”状态通过在入口动作中调用 recall() 来显式调度任何延迟事件。recall() 操作将第一个延迟事件（如果有）发布给自身。然后状态机像处理任何其他事件一样处理被调度的事件。

尽管延迟事件原则上可以直接从 recall() 操作中获得，但它不会在进入“idle”的入口动作中处理。相反，recall() 操作将事件发布给自身（发布到该状态机的事件队列中）。然后状态机像处理任何其他事件一样处理 NEW_REQUEST 事件，即在从“idle”到“receiving”的转换中处理。

## 5.3.4 示例代码

延迟事件状态模式的示例代码位于目录 <cpp>\<pc>\examples\80x86\dos\tcpp0111\defer\ 中。您可以通过双击 dbg\ 子目录中的 DEFER.EXE 文件来运行该应用程序。图 5.7 显示了 DEFER.EXE 应用程序生成的输出。该应用程序打印每个状态入口（进入“idle”、“receiving”和“authorizing”）。此外，您会收到每个 NEW_REQUEST 事件的通知，以及它是被延迟还是直接处理。您可以通过按 n 键生成新请求。请注意，请求 #7 未被延迟，因为延迟事件队列已满。有关处理此情况的选项概述，请参见清单 5.3 后面的说明部分。

![](img/7492738fd56bd2632c3f3134e0cf0873_255_0.png)

图 5.7：由 DEFER.EXE 生成的带注释输出。

## 清单 5.3 延迟事件示例代码（文件 defer.c）

```cpp
(1) #include "qp_port.h"
    #include "bsp.h"
    /*..........................................................................*/
    enum TServersSignals {                      /* the new request signal   */
        NEW_REQUEST_SIG = Q_USER_SIG,
        RECEIVED_SIG,           /* the request has been received */
        AUTHORIZED_SIG,         /* the request has been authorized */
        TERMINATE_SIG           /* terminate the application   */
    };
    /*..........................................................................*/
(2) typedef struct RequestEvtTag {            /* derive from QEvent   */
        QEvent super;
        uint8_t ref_num;        /* reference number of the request */
    } RequestEvt;
    /*..........................................................................*/
(3) typedef struct TServerTag {               /* Transaction Server active object */
(4)     QActive super;                    /* derive from QActive    */
(5)     QEQueue requestQueue;             /* native QF queue for deferred events */
(6)     QEvent const *requestQSto[3];     /* storage for the deferred queue buffer */
(7)     QTimeEvt receivedEvt;             /* private time event generator   */
(8)     QTimeEvt authorizedEvt;           /* private time event generator   */
    } TServer;
    /* the default ctor   */
    /* hierarchical state machine ... */
    void TServer_ctor(TServer *me);
    QState TServer_initial   (TServer *me, QEvent const *e);
    QState TServer_idle      (TServer *me, QEvent const *e);
    QState TServer_busy      (TServer *me, QEvent const *e);
    QState TServer_receiving (TServer *me, QEvent const *e);
    QState TServer_Authorizing(TServer *me, QEvent const *e);
    QState TServer_final     (TServer *me, QEvent const *e);
    /*..........................................................................*/
    /* the default ctor   */
    void TServer_ctor(TServer *me) {
        QActive_ctor((QActive *)me, &TServer_initial); /* StateHandler */
(9)     QEQueue_init(&me->requestQueue, Q_DIM(me->requestQSto));
        QTimeEvt_ctor(&me->receivedEvt, RECEIVED_SIG);
        QTimeEvt_ctor(&me->authorizedEvt, AUTHORIZED_SIG);
    } /* HSM definition.................................................... */
    QState TServer_initial(TServer *me, QEvent const *e) {
        (void)e;          /* suppress the compiler warning about unused parameter */
        return Q_TRAN(&TServer_idle);
    } /*..........................................................................*/
QState TServer_final(TServer *me, QEvent const *e) {
    (void)me;
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        print("final-ENTRY\nBye! Bye!\n");
        BSP_EXIT(); /* terminate the application */
        return Q_HANDLED();
    }
    return Q_SUPER(&QHsm_top);
}
/*..........................................................................*/
QState TServer_idle(TServer *me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        RequestEvt const *rq;
        print("idle-ENTRY\n");
        /* recall the request from the private requestQueue */
        rq = (RequestEvt const *)QActive_recall((QActive *)me,
        &me->requestQueue);
        if (rq != (RequestEvt *)0) { /* request posted an event? */
            print("Request #%d recalled\n", (int)rq->ref_num);
        }
        else {
            print("No deferred requests\n");
        }
        return Q_HANDLED();
    }
    case NEW_REQUEST_SIG: {
        print("Processing request #%d\n",
        (int)((RequestEvt const *)e)->ref_num);
        return Q_TRAN(&TServer_receiving);
    }
    case TERMINATE_SIG: {
        return Q_TRAN(&TServer_final);
    }
    }
    return Q_SUPER(&QHsm_top);
}
/*..........................................................................*/
QState TServer_busy(TServer *me, QEvent const *e) {
    switch (e->sig) {
    case NEW_REQUEST_SIG: {
        if (QEQueue_getnFree(&me->requestQueue) > 0) { /* can defer? */
            QActive_defer((QActive *)me, &me->requestQueue); /* defer the request */
            print("Request #%d deferred\n",
            (int)((RequestEvt const *)e)->ref_num);
        }
    }
}
```





```c
else {
/* notify the request sender that the request was ignored... */
printf("Request %d IGNORED.\n",
       (int)((RequestEvt const *)e)->ref_num);
}
return Q_HANDLED();
case TERMINATE_SIG: {
    return Q_TRAN(&TServer_final);
}
return Q_SUPER(&QHsm_top);
}
```

```c
/*..........................................................................*/
QState TServer_receiving(TServer * me, QEvent const * e) {
switch (e->sig) {
case Q_ENTRY_SIG: {
    printf("receiving-->ENTRY.\n");
    QTimeEvt_fireIn(&me->receivedEvt, (QActive *)me,
                    /* one-shot timeout in 1 second */
                    BSP_TICKS_PER_SEC);
    return Q_HANDLED();
}
case Q_EXIT_SIG: {
    QTimeEvt_disarm(&me->receivedEvt);
    return Q_HANDLED();
}
case RECEIVED_SIG: {
    return Q_TRAN(&TServer_authorizing);
}
return Q_SUPER(&TServer_busy);
}
```

```c
/*..........................................................................*/
QState TServer_authorizing(TServer * me, QEvent const * e) {
switch (e->sig) {
case Q_ENTRY_SIG: {
    printf("authorizing-->ENTRY.\n");
    QTimeEvt_fireIn(&me->authorizedEvt, (QActive *)me,
                    /* one-shot timeout in 2 seconds */
                    2 * BSP_TICKS_PER_SEC);
    return Q_HANDLED();
}
case Q_EXIT_SIG: {
    QTimeEvt_disarm(&me->authorizedEvt);
    return Q_HANDLED();
}
case AUTHORIZED_SIG: {
    return Q_TRAN(&TServer_idle);
}
return Q_SUPER(&TServer_busy);
}
```

- (1) 延迟事件状态模式严重依赖事件队列，而原始 QEP 事件处理器不支持此功能。示例代码使用完整的 QP，其中包括 QEP 事件处理器和 QF 实时框架。QF 提供了对延迟和召回事件的特定直接支持。

- (2) RequestEvt 事件具有一个名为 ref_num（引用编号）的参数，用于唯一标识请求。

- (3,4) 事务服务器（TServer）状态机派生自 QF 类 QActive，该类结合了 HSM、事件队列和执行线程。QActive 类实际上派生自 QHsm，这意味着 TServer 也间接派生自 QHsm。

- (5) QF 实时框架提供了一个“原始”线程安全的事件队列类 QEQueue，用于实现事件延迟。在此，TServer 状态机声明了私有 requestQueue 事件队列以存储延迟的请求事件。QEQueue 功能在第 7 章第 7.8.3 节中讨论。

- (6) QEQueue 要求为环形缓冲区提供存储，用户必须提供，因为只有应用程序设计者知道如何确定此缓冲区的大小。请注意，QF 中的事件队列仅存储指向 QEvt 的指针，而不存储整个事件对象。

- (7,8) 本示例使用 QF 提供的时间事件来建模接收完整事务请求（RECEIVED）和接收授权通知（AUTHORIZED）的延迟。

- (9) 私有 requestQueue 事件队列已初始化并分配了其缓冲区存储。

- (10) 根据 HSM 设计，进入“idle”状态的入口动作会召回请求事件。函数 QActive_recall() 返回召回事件的指针，如果当前没有延迟事件，则返回 NULL。

> **注意**
>
> 尽管你可以“窥视”召回事件的内部，但此时不应处理它。当 QActive_recall() 函数返回时，该事件已使用 LIFO 策略发布到活动对象的事件队列中，这保证了召回事件将是下一个要处理的事件。（如果允许其他事件超过召回事件，状态机可能会转换到召回事件不再合适的状态。）然后，状态机将像处理任何其他在合适时间到达的请求一样处理该事件。这是延迟事件设计模式的核心要点。

- (11,12) 仅检查召回事件以通知用户，而不处理它。

- (13) 在“busy”超态延迟请求之前，它会检查私有事件队列是否可以接受新的延迟事件。

- (14) 如果可以，则通过调用 QF 函数 QActive_defer() 延迟该事件。

- (15) 否则，请求被忽略，并通知用户此事实。

注意
像这样丢失事件通常是不可接受的。事实上，QF 的默认策略是，只要事件可能丢失，就会失败内部断言。特别是，如果事件队列无法接受延迟事件，QActive_defer() 函数将触发内部断言。您可以通过注释掉清单 5.3(13) 中的 if 语句来尝试此选项。

图 5.8 展示了延迟事件状态模式的一种变体，其中状态机具有由“终极钩子”模式推荐的“规范”结构。“busy”状态成为所有状态（包括“idle”）的超态。“idle”子状态覆盖 NEW_REQUEST 事件。“busy”的所有其他子状态都依赖于“busy”超态内的默认事件处理，该处理会延迟 NEW_REQUEST 事件。您可以通过重新设置“idle”状态的父状态来非常轻松地尝试此选项。您只需在 TServer_idle() 状态处理程序函数中将“return Q_SUPER(&QHsm_top)”更改为“return Q_SUPER(&TServer_busy)”。

![](img/7492738fd56bd2632c3f3134e0cf0873_260_0.png)

图 5.8：延迟事件状态模式的一种变体。

最后，我想指出 QActive_defer() 和 QActive_recall() 函数的真正便利之处。实现事件延迟机制的主要困难实际上不是显式的延迟和召回，而是事件对象的内存管理。例如，每个请求事件都必须占用某个唯一的内存位置，但您不知道事件会被使用多长时间。有些请求事件可能在 TServer 状态机的 RTC 步骤后立即被回收，但有些会被延迟，因此会被使用更长时间。请记住，为了内存效率和最佳性能，延迟事件队列以及 QF 中活动对象的队列仅存储指向事件的指针，而不存储整个事件对象。您如何组织和管理事件的内存？

正是 QF 实时框架派上用场的地方。QF 负责处理管理事件内存的所有琐碎细节，并以“零拷贝”策略和线程安全的方式高效地完成。正如我将在第 7 章中解释的，QF 使用高效的事件池结合合适的引用计数算法来知道何时将事件回收到池中。函数 QActive_defer() 和 QActive_recall() 参与引用计数过程，因此 QF 不会过早回收延迟事件。

整个事件管理机制使用起来非常简单。您动态分配一个事件，填充事件参数，然后发布它。QF 负责其余的工作。特别是，您永远不会显式回收事件。清单 5.4 展示了如何在延迟事件模式的示例代码中生成请求事件。

## 清单 5.4 使用 Q_NEW() 宏生成新请求事件（文件 defer.c）

```c
void BSP_onConsoleInput(uint8_t key) {
    switch (key) {
    case 'n': {
        static uint8_t t_eqtr = 0; /* count the requests */
        RequestEvt *e = Q_NEW(RequestEvt, NEW_REQUEST_SIG);
        e->ref_num = (++t_eqtr); /* set the reference number */
        /* post directly to TServer active object */
        QActive_postFIFO((QActive *)l_tserver, (QEvent *)e);
        break;
    }
    case 0x1B: { /* ESC key */
        static QEvent const terminateEvt = { TERMINATE_SIG, 0 };
        QActive_postFIFO((QActive *)l_tserver, &terminateEvt);
        break;
    }
    }
}
```

- (1) 当您按下 n 键时，QF 宏 Q_NEW() 会创建一个新的 RequestEvt 事件并为其分配信号 NEW_REQUEST_SIG。新事件从应用程序在启动时分配的“事件池”中分配。

- (2) 您填充事件参数。此处 ref_num 参数从递增的静态计数器中设置。

- (3) 您将事件发布到活动对象，例如本地 l_tserver 对象。

- (4) 常量、不变的事件可以静态分配。此类事件应始终将 dynamic_ 属性设置为零（参见清单 4.1 和第 4 章第 4.3 节）。

- (5) 您像发布任何其他事件一样发布此类静态事件。QF 实时框架知道不管理静态事件。

## 5.3.5 后果

事件延迟是简化状态模型的一种有价值的技术。与其构建一个过于复杂的状态机来随时处理每个事件，不如在事件到达不合适或尴尬的时间时延迟该事件。当状态机能够更好地处理该事件时，会召回该事件。延迟事件状态模式是 UML 状态图中强大但笨重的事件延迟的轻量级替代方案。延迟事件状态模式有以下后果。

- 它要求显式延迟和召回延迟的事件。
- QF 实时框架提供通用的 defer() 和 recall() 操作。
- 如果状态机延迟多个事件类型，它可能为每种事件类型使用相同的事件队列（QEQueue）或不同的事件队列。通用的 QF defer() 和 recall() 操作支持这两种选项。





- 事件在高级状态中被延迟，通常发生在此状态的内部转换中。
- 事件在可方便处理延迟事件类型的状态的入口动作中被调用。
- 事件不应在显式调用时立即处理。相反，`recall()` 操作使用 LIFO 策略将其发布，以便状态机在处理事件之前不能改变状态。
- 调用事件涉及将其发布给自身；然而，与提醒模式不同，延迟事件通常是外部事件而非人为构造的。

### 5.3.6 已知用例

实时面向对象建模（ROOM）方法 [Selic+ 94] 支持此处介绍的延迟事件模式的一种变体。与 QF 实时框架一样，ROOM 虚拟机（执行 ROOM 模型的基础设施）提供通用方法 `defer()` 和 `recall()`，客户端需要显式调用它们。ROOM 虚拟机还负责事件排队。ROOM 中的操作 `defer()` 和 `recall()` 特定于接收事件的接口组件。

### 5.4 正交组件

### 5.4.1 意图

将状态机用作组件。

### 5.4.2 问题

许多对象由具有状态行为的相对独立部分组成。以简单的数字闹钟为例。该设备执行两个大体独立的功能：基本计时功能和闹钟功能。每个功能都有自己的操作模式。例如，计时可以是两种模式：12 小时制或 24 小时制。同样，闹钟可以是开启或关闭。

在 UML 状态图中建模此类行为的标准方法是将每个松散相关的功能放在单独的正交区域中，如图 5.9 所示。

正交区域是一种相对昂贵的机制⁶，QEP 事件处理器的当前实现不支持它。此外，正交区域通常不是理想的解决方案，因为它们提供的复用机会很少。你无法在 AlarmClock 状态机的上下文之外轻松复用“闹钟”正交区域。

![](img/7492738fd56bd2632c3f3134e0cf0873_264_0.png)

图 5.9：AlarmClock 类及其带有正交区域的 UML 状态机。

### 5.4.3 解决方案

你可以使用对象组合来代替正交区域。如图 5.10 所示，闹钟功能非常自然地映射到 Alarm 类，该类同时具有数据（alarm_time）和行为（状态机）。确实，Rumbaugh 及其同事 [Rumbaugh+ 91] 观察到这是一条一般规则。并发几乎总是通过聚合在对象内部产生；也就是说，组件的多个状态可以为复合对象的单个状态做出贡献。

将聚合与状态机结合使用会引发三个问题：

- 容器状态机如何与组件状态机通信？
- 组件状态机如何与容器状态机通信？
- 应使用哪种并发模型？

6. 每个正交区域都需要一个单独的状态变量（RAM）以及在分发事件时额外的开销（CPU 周期）。

![](img/7492738fd56bd2632c3f3134e0cf0873_265_0.png)

图 5.10：正交组件状态模式。

复合对象通过同步向其聚合部分分发事件（代表组件调用 dispatch()）与它们进行交互。例如，GUI 系统经常使用此模型，因为这是父窗口与子窗口（如对话框控件）通信的方式。虽然原则上，容器可以调用其组件的各种函数或直接访问其数据，但向组件分发事件应是首选的通信方式。组件是状态机，其行为取决于其内部状态。

你可以将事件分发责任视为一种负担，因为如果容器在某些状态中“忘记”分发事件，就会导致错误；但你也可以将其视为提升性能的机会。显式事件分发也比正交区域的事件分发提供了更多灵活性，因为容器可以选择要分发给其组件的事件，甚至可以即时更改事件类型。当 AlarmClock 容器在分发到 Alarm 组件之前即时生成 TimeEvt 时，我将演示此方面（参见清单 5.8(9)）。

要在相反方向（从组件到容器）通信，组件需要将事件发布到容器。请注意，组件不能代表容器调用 dispatch()，因为这将违反 RTC 语义。通常，当组件执行时，容器始终处于其 RTC 步骤的中间。因此，组件需要异步将事件发布（排队）到容器。

这种通信方式对应于一种并发模型，其中容器与状态机组件共享其执行线程。⁷ 容器通过同步调用代表组件的 dispatch() 状态机操作向组件分发事件。由于该函数在容器的线程中执行，容器无法继续，直到 dispatch() 返回，即直到组件完成其 RTC 步骤。这样一来，容器和组件可以安全地共享数据，而不会有任何并发风险（数据共享也是它们之间的另一种通信方式）。然而，共享容器的数据会使组件依赖于容器，从而降低其可复用性。

如图 5.10 右侧所示，我决定将 Alarm 组件派生自更简单的 QP::QP 基类，以演示你可以为组件选择基类。你可以决定将一些组件实现为 HSM，另一些实现为 FSM。QEP 事件处理器支持这两种选项。

通过将问题的一半（AlarmClock 容器）实现为层次状态机，另一半实现为经典的“扁平”FSM（Alarm 组件），我可以对比层次和非层次解决方案在基本相同的状态机拓扑中的差异。图 5.10 说明了在 HSM 和 FSM 中表示模式切换的不同方法。层次解决方案演示了“设备模式”惯用法 [Douglass 99]，其中信号 12H 和 24H 从“计时”超态向子状态“mode12h”和“mode24h”触发高级转换。Alarm FSM 仅限于一级，必须在其两种模式之间使用直接转换 ON 和 OFF。虽然仅有两种模式时并不明显，但层次技术中的模式切换转换数量与模式数量 n 成正比增长。

非层次解决方案需要更多的转换——通常为 n x (n - 1)——来互连所有状态。行为上也存在差异。在层次解决方案中，例如，如果系统已经处于“mode12h”，并且 12H 信号到达，系统会离开该模式并再次进入。（当然，你可以通过在“mode12h”状态中覆盖高级 12H 转换来防止这种情况。）相比之下，如果 Alarm 类的扁平状态机处于“off”状态，例如，当 OFF 信号出现时，什么也不会发生。这个解决方案可能是你想要的，也可能不是，但层次解决方案（设备模式惯用法）为你提供了两种选择，并且随着模式数量的增长，其扩展性要好得多。

### 5.4.4 示例代码

正交组件状态模式的示例代码位于目录 <qpc>/qpc/examples\80x86\dos\tcpp1011\comp\ 中。你可以通过双击 dbg\ 子目录中的 COMP.EXE 文件来运行该应用程序。图 5.11 显示了 COMP.EXE 应用程序生成的输出。该应用程序

![](img/7492738fd56bd2632c3f3134e0cf0873_267_0.png)

图 5.11：COMP.EXE 生成的带注释的输出。





打印每次模式更改的状态，包括 AlarmClock 容器和 Alarm 组件中的状态。此外，您会收到当前设置的闹钟时间的反馈，以及闹钟时间到达时的通知。屏幕顶部的按键图例说明了如何为应用程序生成事件。另外，请注意，为了让事情快一些，我让这个闹钟每过一秒钟实际时间就快进一分钟加速时间。

示例代码演示了正交组件状态模式的典型代码组织方式，其中组件（Alarm）与容器（AlarmClock）在单独的模块中实现。模块通过共享信号、事件和变量进行耦合（清单 5.5）。特别是，容器活动对象 APP_alarmClock 的指针可供所有组件使用，以便它们可以向 AlarmClock 容器发布事件。

### 清单 5.5 通用信号和事件（文件 clock.h）

```
#ifndef clock_h
#define clock_h

enum AlarmClockSignals (
    TICK_SIG = Q_USER_SIG,    /* time tick event */
    ALARM_SET_SIG,            /* set the alarm */
    ALARM_ON_SIG,             /* turn the alarm on */
    ALARM_OFF_SIG,            /* turn the alarm off */
    ALARM_SIG,                /* turn the alarm on to AlarmClock */
    ALARM_SIG,                /* alarm event from Alarm component to AlarmClock container */
    CLOCK_12H_SIG,            /* set the clock in 12H mode */
    CLOCK_24H_SIG,            /* set the clock in 24H mode */
    TERMINATE_SIG             /* terminate the application */
);
...
typedef struct SetEvtTag {
    QEvent super;             /* derive from QEvent */
    uint8_t digit;
} SetEvt;

typedef struct TimeEvtTag {
    QEvent super;             /* derive from QEvent */
    uint32_t current_time;
} TimeEvt;

extern QActive *APP_alarmClock; /* AlarmClock container active object */

#endif /* clock_h */
```

注意

请注意，APP_alarmClock 指针具有通用类型 QActive*。组件只“知道”容器是一个通用活动对象；它们不知道其特定的数据结构或状态处理函数。这种技术称为不透明指针，值得记住，以减少模块之间的依赖。

清单 5.6 显示了 Alarm 组件的声明（参见图 5.10）。请注意，我实际上不需要在 alarm.h 头文件中公开状态处理函数。相反，我仅作为宏 Alarm_init() 和 Alarm_dispatch() 提供 Alarm 组件的通用接口，以便容器分别初始化和向组件发送事件。这种方法使容器与组件的基类选择相隔离。例如，如果我后来决定让 Alarm 从 QHsm 派生，我只需更改 Alarm_init() 和 Alarm_dispatch() 宏的定义；我完全不需要更改容器代码。请注意，由于 QHsm 和 QHsm 接口之间的兼容性，这些宏在 C++ 实现中是不必要的，容器状态处理函数始终以相同的方式向 Alarm 组件发送事件，即通过调用 me->alarm_dispatch()。

### 清单 5.6 Alarm 组件声明（文件 alarm.h）

```
#ifndef alarm_h
#define alarm_h
typedef struct AlarmTag {      /* the HSM version of the Alarm component */
   QFsm super;                /* derive from QFsm */
   uint32_t alarm_time;
} Alarm;
void Alarm_ctor(Alarm *me);
#define Alarm_init(me_)        QFsm_init   ((QFsm *) me_), (QEvent *)0)
#define Alarm_dispatch(me_, e_) QFsm_dispatch((QFsm *) me_, e_)
#endif /* alarm_h */
```

清单 5.7 显示了 Alarm 组件状态机的实现。

### 清单 5.7 Alarm 状态机定义（文件 alarm.c）

```
(1) #include "alarm.h"
(2) #include "clock.h"
    /* FSM state-handler functions */
(3) QState Alarm_initial (Alarm *me, QEvent const *e);
    QState Alarm_off   (Alarm *me, QEvent const *e);
    QState Alarm_on    (Alarm *me, QEvent const *e);
/*..........................................................................*/
(4) void Alarm_ctor(Alarm *me) {
    QActive_ctor(&me->super, (QStateHandler)&Alarm_initial);
    /* HSM definition......................................................*/
    QState Alarm_initial(Alarm *me, QEvent const *e) {
        (void)e; /* avoid compiler warning about unused parameter */
        me->alarm_time = 12*60;
        return Q_TRAN(&Alarm_off);
    }
    /*..........................................................................*/
    QState Alarm_off(Alarm *me, QEvent const *e) {
        switch (e->sig) {
        case Q_ENTRY_SIG: {
            /* upon entry, the alarm is kept in decimal format */
            me->alarm_time = (me->alarm_time/60)*100 + me->alarm_time%60;
            printf("*** Alarm OFF %02ld:%02ld\n",
                   me->alarm_time/100, me->alarm_time%100);
            return Q_HANDLED();
        }
        case Q_EXIT_SIG: {
            /* upon exit, the alarm is converted to binary format */
            me->alarm_time = (me->alarm_time/100)*60 + me->alarm_time%100;
            return Q_HANDLED();
        }
        case ALARM_SET_SIG: {
            return Q_TRAN(&Alarm_on);
        }
        case ALARM_SET_SIG: {
            /* while setting, the alarm is kept in decimal format */
            uint32_t alarm = ((SetEvt const *)e)->digit % 10000;
            if ((alarm / 100 < 24) && (alarm % 100 < 60)) { /*alarm in range?*/
                me->alarm_time = alarm;
            }
            else { /* alarm out of range -- start over */
                me->alarm_time = 0;
            }
        }
        printf("*** Alarm SET %02ld:%02ld\n",
               me->alarm_time/100, me->alarm_time%100);
        return Q_HANDLED();
    }
    return Q_IGNORED();
}
/*........................................................................*/
QState Alarm_on(Alarm *me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        printf("*** ALARM ON %02d:%02d\n",
                me->alarm_time/60, me->alarm_time%60);
        return Q_HANDLED();
    }
    case ALARM_SET_SIG: {
        printf("*** Cannot set Alarm when it is ON\n");
        return Q_HANDLED();
    }
    case ALARM_OFF_SIG: {
        return Q_TRAN(&Alarm_off);
    }
    case TIME_SIG: {
        if (((TimeEvt *)e)->current_time == me->alarm_time) {
            printf("***ALARM!!!\n");
            /* asynchronously post the event to the container AO */
            QActive_postFIFO(APP_alarmClock, Q_NEW(QEvent, ALARM_SIG));
        }
        return Q_HANDLED();
    }
    }
    return Q_IGNORED();
}
```

- (1,2) Alarm 组件需要 alarm.h 接口和 clock.h 容器接口。
- (3) 非分层状态处理函数与分层状态处理函数具有相同的签名（参见第 3 章第 3.6 节）。
- (4) Alarm 构造函数必须调用其基类的构造函数。
- (5) 进入“off”状态时，闹钟时间将转换为十进制格式，其中 12:05 对应十进制 1205。
- (6) 退出“off”状态时，闹钟时间将转换回二进制格式，其中 12:05 对应 12 * 60 + 5 = 725。

> 入口和退出动作提供的保证初始化和清理确保时间转换始终会发生，无论“off”状态以何种方式进入或退出。特别是，在“off”状态中，闹钟时间始终以十进制格式表示，而在“off”状态之外则以二进制格式表示。

- (7) Alarm 组件持续从 AlarmClock 容器接收 TIME 事件。AlarmClock 方便地提供 current_time 事件参数，Alarm 组件可以直接将其与其 me->alarm_time 扩展状态变量进行比较。
- (8) 当 Alarm 组件检测到闹钟时间时，它通过向容器发布事件来通知容器。这里我使用指向容器活动对象的全局指针 APP_alarmClock。一种常用的替代方法是将容器指针存储在每个组件内部。

### 清单 5.8 AlarmClock 状态机定义（文件 clock.c）

```
#include "qp_port.h"
#include "bsp.h"
(1) #include "alarm.h"
(2) #include "clock.h"
/*..........................................................................*/
typedef struct AlarmClockTag { /* the AlarmClock active object */
QActive super; /* derive from QActive */
(3) uint32_t current_time; /* the current time in seconds */
QTimeEvt timeEvt; /* time event generator (generates time ticks) */
(4) Alarm alarm; /* * Alarm orthogonal component * */
} AlarmClock;
void AlarmClock_ctor(AlarmClock *me); /* default ctor */
/* hierarchical state machine ... */
QState AlarmClock_initial (AlarmClock *me, QEvent const *e);
QState AlarmClock_timekeeping(AlarmClock *me, QEvent const *e);
QState AlarmClock_model2hr (AlarmClock *me, QEvent const *e);
QState AlarmClock_mode24hr (AlarmClock *me, QEvent const *e);
QState AlarmClock_final (AlarmClock *me, QEvent const *e);
/*..........................................................................*/
```





```c
void AlarmClock_ctor(AlarmClock *me) {
    QActive_ctor(me, (QStateHandler)&AlarmClock_initial); /* default ctor */
    AlarmCtor(&me->alarm); /* orthogonal component ctor */
    QTimeEvt_ctor(&me->timeEvt, TICK_SIG); /* private time event ctor */
}
/* HSN definition */
QState AlarmClock_initial(AlarmClock *me, QEvent const *e) {
    (void)me; /* avoid the compiler warning about unused parameter */
    me->current_time = 0;
    Alarm_init(&me->alarm); /* the initial transition in the component */
    return Q_TRAN(&AlarmClock_timekeeping);
}
/* AlarmClock_final(AlarmClock *me, QEvent const *e) {
    (void)me; /* avoid the compiler warning about unused parameter */
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        print("-> final\nBye!Bye!\n");
        BSP_exit(); /* terminate the application */
        return Q_HANDLED();
    }
    return Q_SUPER(&QHsm_top);
}
/* AlarmClock_timekeeping(AlarmClock *me, QEvent const *e) {
QState AlarmClock_timekeeping(AlarmClock *me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        QTimeEvt_fireEvery(&me->timeEvt, /* periodic timeout every second */
            (QActive *)me, BSP_TICKS_PER_SEC);
        return Q_HANDLED();
    }
    case Q_EXIT_SIG: {
        QTimeEvt_disarm(&me->timeEvt);
        return Q_HANDLED();
    }
    case Q_INIT_SIG: {
        return Q_TRAN(&AlarmClock_mode24hr);
    }
    case CLOCK_12H_SIG: {
        return Q_TRAN(&AlarmClock_mode12hr);
    }
    case CLOCK_24H_SIG: {
        return Q_TRAN(&AlarmClock_mode24hr);
    }
    case ALARM_SIG: {
        print("Wake up!\n");
        return Q_HANDLED();
    }
case ALARM_SET_SIG:
case ALARM_ON_SIG:
case ALARM_OFF_SIG: {
    /* synchronously dispatch to the orthogonal component */
    Alarm_dispatch(me->alarm, e);
    return Q_HANDLED();
}
case TERMINATE_SIG: {
    return Q_TRAN(&AlarmClock_final);
}
}
return Q_SUPER(&QHsm_top);
/* State AlarmClock_mode24hr(AlarmClock *me, QEvent const *e) ........... */
QState AlarmClock_mode24hr(AlarmClock * const me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        print("*** 24-hour mode\n");
        return Q_HANDLED();
    }
    case TICK_SIG: { /* temporary synchronous event for the component */
        TimeEvt pe;
        if (me->current_time == 24*60) { /* roll over in 24-hr mode? */
            me->current_time = 0;
        }
        print("%02d:%02d\n",
            me->current_time/60, me->current_time%60);
        ((QEvent *)&pe)->sig = TICK_SIG;
        pe.current_time = me->current_time;
        /* synchronously dispatch to the orthogonal component */
        Alarm_dispatch(me->alarm, (QEvent *)&pe);
        return Q_HANDLED();
    }
    }
    return Q_SUPER(&AlarmClock_timekeeping);
}
/* .................................................................... */
QState AlarmClock_mode12hr(AlarmClock * const me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        print("*** 12-hour mode\n");
        return Q_HANDLED();
    }
    case TICK_SIG: { /* temporary synchronous event for the component */
        uint32_t h; /* temporary variable to hold hour */
        TimeEvt pe;
        if (++me->current_time == 12*60) { /* roll over in 12-hr mode? */
            me->current_time = 0;
        }
        h = me->current_time/60;
        print("%02d:%02d %s\n", (h % 12) ? (h % 12) : 12,
            me->current_time % 60, (h / 12) ? "PM" : "AM");
        ((QEvent *)&pe)->sig = TICK_SIG;
        pe.current_time = me->current_time;

        /* synchronously dispatch to the orthogonal component */
        Alarm_dispatch(me->alarm, (QEvent *)&pe);
        return Q_HANDLED();
    }
    }
    return Q_SUPER(&AlarmClock_timekeeping);
}
```

- (1.2) AlarmClock 容器包含其自身的接口 clock.h 以及其所使用的组件的所有接口。

- (3) AlarmClock 状态机派生自 QF 类 QActive，该类结合了 HSM、事件队列和执行线程。QActive 类实际上派生自 QHsm，这意味着 AlarmClock 也间接派生自 QHsm。

- (4) 容器在物理上聚合所有组件。

- (5) 容器必须显式实例化组件（在 C 中）。

- (6) 容器负责在其最顶层的初始转换中初始化组件。

- (7) 容器负责将感兴趣的事件分发给组件。在此行中，容器仅分发当前事件 e。

> NOTE
> 
> 容器的线程在 dispatch() 函数返回之前不会推进。换句话说，组件状态机在容器的线程中执行其 RTC 步骤。这种事件处理类型称为同步。

- (8) 要同步分发给组件的临时 TimeEvt 对象可以分配在栈上。请注意，'pe' 变量表示整个 TimeEvt 实例，而不仅仅是一个指针。

- (9,10) 容器即时合成 TimeEvt 对象并提供当前时间。

- (11) 临时事件直接分发给组件。

## 5.4.5 后果

正交组件状态模式有以下后果。

- 它将独立的行为岛屿分区到独立的状态机对象中。这种分区比正交区域更深入，因为对象既有不同的行为，也有不同的数据。

- 分区引入了容器-组件（也称为父子或主从）关系。容器实现主要功能，并将其他（次要）功能委托给组件。容器和组件都是状态机。

- 组件通常可以与不同的容器一起重用，甚至在同一个容器内重用（容器可以实例化多个给定类型的组件）。

- 容器与组件共享其执行线程。

- 容器通过直接向组件分发事件来与组件通信。组件通过向容器发布事件来通知容器，绝不通过直接事件分发。

- 组件通常使用提醒状态模式来通知容器（即，通知事件专门为内部通信而发明，与外部无关）。如果存在多个给定类型的组件，通知事件必须标识源组件（组件在通知事件的参数中传递其 ID 编号）。

- 容器和组件可以共享数据。通常，数据是容器的数据成员（以允许不同容器的多个实例）。容器通常将友元权限授予选定的组件。

- 容器对其组件负全部责任。特别是，它必须显式触发所有组件^8 中的初始转换，并显式向组件分发事件。如果容器在某些状态中“忘记”向某些组件分发事件，可能会出现错误。

- 容器对向组件分发事件拥有完全控制权。它可以选择不分发与组件无关的事件。它还可以即时更改事件类型，并向组件提供一些附加信息。

- 容器可以动态启动和停止组件（例如，在容器状态机的某些状态中）。

- 状态机的组合不限于仅一层。组件可以拥有状态机子组件；也就是说，组件可以作为较低级别子组件的容器。这种组件递归可以任意深。

## 5.4.6 已知用途

正交组件状态模式在 GUI 系统中很流行。例如，对话框是以对话框控件（按钮、复选框、滑块等）形式聚合组件的容器。对话框和对话框控件都是具有状态行为的事件驱动对象（例如，按钮具有“按下”和“释放”状态）。GUI 也递归使用该模式。例如，自定义对话框可以是标准文件选择或颜色选择对话框的容器，而这些对话框又包含按钮、复选框等等。

最后一个例子指出了正交组件状态模式相对于正交区域的主要优势。与正交区域不同，您可以在一个应用程序中以及跨多个应用程序中多次重用反应式组件。

8 在 C 中，容器还必须通过调用它们的“构造函数”显式实例化所有组件。





### 5.5 向历史转换

### 5.5.1 意图

从复合状态转出，但记住最近活动的子状态，以便以后可以返回该子状态。

### 5.5.2 问题

在高级复合状态中定义的状态转换通常处理需要立即关注的事件；但是，处理完这些事件后，系统应返回给定复合状态的最近子状态。

例如，考虑一个简单的烤面包机。通常，烤面包机在门关闭的情况下运行。但是，用户随时可以打开门来检查食物或清洁烤箱。打开门是一种中断；出于安全原因，它需要关闭加热器并点亮内部灯。但是，关闭门后，烤面包机应恢复打开门之前正在进行的操作。问题是：打开门之前，烤面包机正在做什么？状态机必须记住打开门之前活动的最近状态配置，以便在再次关闭门后恢复它。

UML 状态图通过两种历史伪状态来解决这种情况：浅历史和深历史（参见第 2 章第 2.3.12 节）。这个烤面包机示例需要深历史机制（在图 5.12 中表示为带圈的 H* 图标）。QEP 事件处理器不会自动为所有状态支持历史机制，因为这会带来额外的内存和性能开销。但是，为选定的状态添加此类支持很容易。

### 5.5.3 解决方案

图 5.12 说明了该解决方案，即将“doorClosed”状态最近活动的叶子子类型存储在专用数据成员 doorClosed_history（在图 5.12 中缩写为 history）中。随后，“doorOpen”状态的向历史转换（转换到带圈的 H*）使用该属性作为转换的目标。

![](img/7492738fd56bd2632c3f3134e0cf0873_279_0.png)

图 5.12：向历史状态模式。

### 5.5.4 示例代码

向历史状态模式的示例代码位于目录 <pp>\<pc>\examples\80x86\dos\tcpp11\1\history\ 中。您可以通过双击 dbg\ 子目录中的文件 HISTORY.EXE 来运行应用程序。图 5.13 显示了 HISTORY.EXE 应用程序生成的输出。该应用程序在动作发生时打印它们。屏幕顶部的按键图例描述了如何为应用程序生成事件。例如，您可以通过键入 o 打开门，通过键入 c 关闭门。

![](img/7492738fd56bd2632c3f3134e0cf0873_279_1.png)

图 5.13：由 HISTORY.EXE 生成的带注释的输出。

清单 5.9 显示了向历史模式的实现。

### 清单 5.9 向历史示例代码（文件 history.c）

```c
(1) #include "qep_port.h";

/*..........................................................................*/
enum ToasterOvenSignals {
    OPEN_SIG = Q_USER_SIG,
    CLOSE_SIG,
    TOAST_SIG,
    BAKE_SIG,
    OFF_SIG,
    TERMINATE_SIG    /* terminate the application */
};
/*..........................................................................*/
typedef struct ToasterOvenTag {
    QHsm super;                                     /* derive from QHsm */
    QStateHandler doorClosed_history; /* history of the doorClosed state */
} ToasterOven;

(2) void ToasterOven_ctor(ToasterOven *me); /* default ctor */
QState ToasterOven_initial (ToasterOven *me, QEvent const *e);
QState ToasterOven_doorOpen  (ToasterOven *me, QEvent const *e);
QState ToasterOven_heating   (ToasterOven *me, QEvent const *e);
QState ToasterOven_baking    (ToasterOven *me, QEvent const *e);
QState ToasterOven_toasting  (ToasterOven *me, QEvent const *e);
QState ToasterOven_off       (ToasterOven *me, QEvent const *e);
QState ToasterOven_doorClosed(ToasterOven *me, QEvent const *e);
QState ToasterOven_final     (ToasterOven *me, QEvent const *e);

/*..........................................................................*/
void ToasterOven_ctor(ToasterOven *me) {    /* default ctor */
    QHsm_ctor(&me->super, (QStateHandler)&ToasterOven_initial);
}

/* MSM definition --------------------------------------------*/
QState ToasterOven_initial(ToasterOven *me, QEvent const *e) {
    (void)e;    /* avoid compiler warning about unused parameter */
    me->doorClosed_history = (QStateHandler)&ToasterOven_off;
    return Q_TRAN(&ToasterOven_doorClosed);
}

/*..........................................................................*/
QState ToasterOven_final (ToasterOven *me, QEvent const *e) {
    (void)me;    /* avoid compiler warning about unused parameter */
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        printf("--> final\nBye! Bye!\n");
        exit(0);
    }
    return Q_HANDLED();
    }
    return Q_SUPER(&QHsm_top);
}

/*******************************/
QState ToasterOven_doorClosed(ToasterOven *me, QEvent const *e) {
  switch (e->sig) {
    case Q_ENTRY_SIG: {
      printf("door-closed");
      return Q_HANDLED();
    }
    case Q_INIT_SIG: {
      return Q_TRAN(&ToasterOven_off);
    }
    case OPEN_SIG: {
      return Q_TRAN(&ToasterOven_doorOpen);
    }
    case TOAST_SIG: {
      return Q_TRAN(&ToasterOven_toasting);
    }
    case BAKE_SIG: {
      return Q_TRAN(&ToasterOven_baking);
    }
    case OFF_SIG: {
      return Q_TRAN(&ToasterOven_off);
    }
    case TERMINATE_SIG: {
      return Q_TRAN(&ToasterOven_final);
    }
  }
  return Q_SUPER(&QHsm_top);
}
/*******************************/
QState ToasterOven_off(ToasterOven *me, QEvent const *e) {
  (void)me; /* avoid compiler warning about unused parameter *e */
  switch (e->sig) {
    case Q_ENTRY_SIG: {
      printf("toaster-off");
      me->doorClosed_history = (QStateHandler)&ToasterOven_off;
      return Q_HANDLED();
    }
  }
  return Q_SUPER(&ToasterOven_doorClosed);
}
/*******************************/
QState ToasterOven_heating(ToasterOven *me, QEvent const *e) {
  (void)me; /* avoid compiler warning about unused parameter *e */
  switch (e->sig) {
    case Q_ENTRY_SIG: {
      printf("heater=On");
      return Q_HANDLED();
    }
    case Q_EXIT_SIG: {
      printf("heater-off;");
      return Q_HANDLED();
    }
  }
  return Q_SUPER(&ToasterOven_doorClosed);
}
/***********************************************************/
QState ToasterOven_toasting(ToasterOven *me, QEvent const *e) {
  (void)me; /* avoid compiler warning about unused parameter */
  switch (e->sig) {
    case Q_ENTRY_SIG: {
      printf("toasting;");
      me->doorClosed_history = (QStateHandler)&ToasterOven_toasting;
      return Q_HANDLED();
    }
  }
  return Q_SUPER(&ToasterOven_heating);
}
/***********************************************************/
QState ToasterOven_baking(ToasterOven *me, QEvent const *e) {
  (void)me; /* avoid compiler warning about unused parameter */
  switch (e->sig) {
    case Q_ENTRY_SIG: {
      printf("baking;");
      me->doorClosed_history = (QStateHandler)&ToasterOven_baking;
      return Q_HANDLED();
    }
  }
  return Q_SUPER(&ToasterOven_heating);
}
/***********************************************************/
QState ToasterOven_doorOpen(ToasterOven *me, QEvent const *e) {
  switch (e->sig) {
    case Q_ENTRY_SIG: {
      printf("door-open, lamp-On;");
      return Q_HANDLED();
    }
    case Q_EXIT_SIG: {
      printf("lamp-off;");
      return Q_HANDLED();
    }
    case CLOSE_SIG: {
      return Q_TRAN(me->doorClosed_history); /* transition to HISTORY */
    }
  }
  return Q_SUPER(&QHsm_top);
}
```

- (1) 每个 QEP 应用程序都需要包含 qep_port.h（参见第 4 章第 4.8 节），
- (2) ToasterOven 状态机将“doorClosed”状态的历史声明为数据成员。
- (3) doorClosed_history 变量在最顶层的初始转换中根据图 5.12 的图表进行初始化。
- (4-6) “doorClosed”状态的所有叶子子状态的入口动作都会在 doorClosed_history 变量中记录进入这些子状态的历史。叶子子状态是没有进一步子状态的子状态（参见第 2 章第 2.3.8 节）。
- (7) 向历史转换是使用标准宏 Q_TRAN() 实现的，其中转换的目标是 doorClosed_history 变量。

### 5.5.5 后果

向历史状态模式具有以下后果：

- 它要求为每个复合状态提供一个单独的 QStateHandler 指针，指向状态处理器函数（历史变量），以存储该状态的历史。
- 向历史伪状态（包括深历史和浅历史）使用常规 Q_TRAN() 宏进行编码，其中目标指定为历史变量。
- 实现深历史伪状态（参见第 2 章第 2.3.12 节）要求在相应复合状态的每个叶子子状态的入口动作中显式设置历史变量。
- 实现浅历史伪状态（参见第 2 章第 2.3.12 节）要求在所需级别的每个退出动作中显式设置历史变量。例如，图 5.12 中“doorClosed”状态的浅历史要求在从“toasting”退出的动作中将 doorClosed_history 设置为 &ToasterOven_toasting，在从“baking”退出的动作中将其设置为 &ToasterOven_baking，依此类推，适用于“doorClosed”的所有直接子状态。





- 可以通过重置相应的历史变量，显式清除任何复合状态的历史记录。

### 5.5.6 已知用途

作为UML规范的一部分，历史机制属于一种广泛使用的模式。ROOM方法[Selic+ 94]描述了实时系统中转移到历史的几个示例，而Horrocks [Horrocks 99]描述了如何在GUI设计中应用历史机制。

#### 5.6 总结

正如Gamma及其同事[GoF 95]所观察到的：“专家设计师知道不应该做的一件事就是从第一性原理解决每个问题。”收集和记录设计模式是捕获和传播任何领域（不仅限于软件设计）专业知识的最佳方式之一。

状态模式是特定的设计模式，关注根据某些标准构建有效状态机的结构状态、事件和转换的最佳方式。本章仅描述了五种此类模式以及一些用于结构化状态机的有用惯用法。前两种模式，Ultimate Hook和Reminder，比其余模式处于显著较低的层次，但它们如此基本和有用，以至于它们属于每个状态机设计师的绝活集。

其他三种模式（Deferred Event、Orthogonal Component和Transition to History）是UML状态机包[OMG 07]中原生支持的功能的替代性、轻量级实现。与完全符合UML的实现相比，这些状态模式中的每一种都能提供显著的性能和内存节省。

![](img/7492738fd56bd2632c3f3134e0cf0873_286_0.png)

“好发明——你怎么启动它？”

www.CartoonStock.com

# 第二部分 实时框架

第一部分介绍的现代分层状态机概念，对事件驱动编程而言，就像轮子的发明对运输而言一样。但正如轮子如果没有道路基础设施就毫无用处一样，状态机如果没有事件驱动基础设施也毫无用处，该基础设施至少要为每个状态机提供运行至完成的执行上下文、事件队列和基于事件的定时服务。

在本书第二部分中，我描述了这种可重用的基础设施，以名为QF的实时框架形式执行并发状态机。QF专门针对开发实时嵌入式（RTE）应用程序量身定制，在许多方面类似于实时操作系统（RTOS）。第二部分从第6章开始，介绍实时框架概念。第7章描述QF的结构和实现。第8章专门介绍QF的移植和配置，提供了在裸机系统、传统RTOS和常规操作系统（Linux）中使用QF的示例。第9章描述如何开发同时利用QF框架和本书第一部分中描述的QEP事件处理器的QF应用程序。第10章介绍了一个名为QK的小型抢占式、运行至完成的实时内核，它完美地补充了QF。第11章描述了一种基于所有QP组件中内置的软件跟踪插装的测试和调试策略。第12章通过介绍名为QP-nano的框架超轻量版本和分层事件处理器来结束本书。

## 实时框架概念

> “不要打电话给我们，我们会打电话给你”（好莱坞原则）
> ——Richard E. Sweet，《Mesa编程环境》，1985年

当你开始将多个UML状态机组合成系统时，你会很快发现问题不在于编写状态机——本书第一部分表明这实际上不是问题。下一个主要挑战是生成事件、排队事件，并编写围绕状态机的所有代码，以便它们能够及时相互执行和通信，而不会产生并发风险。

显然，你可以为手头的每个事件驱动系统从头开始开发所有这些“管家”代码。但你也可以跨项目重用事件队列、事件分发器或定时事件生成器。然而，归根结底，你可以做得远比仅仅将特定元素作为构建块重用更好——你可以通过重用围绕状态机的整个基础设施来获得更大的杠杆作用。这种可重用的基础设施称为框架。

1 发表的估计声称，应用程序中有60%到90%是常见的“管家”代码，如果结构合理，可以重用[Douglass 99]。

在本章中，我介绍与事件驱动实时应用程序框架相关的概念。大部分讨论是通用的，适用于广泛的事件驱动框架。但是，当我需要提供更具体的示例时，我会提到QF实时框架，它是QP平台的一部分，并专门为实时嵌入式（RTE）系统设计。我首先解释为什么大多数事件驱动基础设施自然采用框架而非工具包的形式。接下来，我概述各种CPU管理策略及其与实时框架设计的关系。特别是，我描述了现代活动对象计算模型。接下来，我讨论事件管理、内存管理和时间管理策略。我最后介绍实时框架的错误和异常处理策略。

### 6.1 控制反转

事件驱动系统需要与传统顺序程序截然不同的思维方式。当顺序程序需要某个传入事件时，它会一直等待直到事件到达。程序始终保持控制权，因此，在等待一种事件时，顺序程序无法响应（至少暂时无法响应）其他事件。

相比之下，大多数事件驱动应用程序是根据好莱坞原则构建的，这基本上意味着“不要打电话给我们，我们会打电话给你。”因此，事件驱动应用程序在等待事件时不处于控制状态；事实上，它甚至不处于活动状态。只有在事件到达后，事件驱动应用程序才会被调用来处理事件，然后它会迅速再次放弃控制权。这种安排允许事件驱动程序并行等待多个事件，因此系统对需要处理的所有事件都保持响应。

这种方案意味着，在事件驱动系统中，控制权位于事件驱动基础设施内，而不是应用程序代码中。换句话说，与传统顺序程序相比，控制权被反转了。的确，正如Ralph Johnson和Brian Foote所观察到的[Johnson++ 88]，这种控制反转赋予了事件驱动基础设施框架的所有定义特征。

> > “框架的一个重要特征是，用户为定制框架而定义的方法通常会从框架内部本身被调用，而不是从用户的应用程序代码中调用。框架通常扮演主程序的角色，协调和排序应用程序活动。这种控制反转赋予了框架作为可扩展骨架的能力。用户提供的方法为特定应用定制框架中定义的通用算法。”
> > ——Ralph Johnson和Brian Foote

控制反转是框架与工具包不同的关键部分。工具包（如传统的实时操作系统RTOS）本质上是一组你可以调用的预定义函数。当你使用工具包时，你编写应用程序的主体并调用工具包中的各种函数。当你使用框架时，你重用主体并提供它调用的应用程序代码，因此控制权位于框架中，而不是你的代码中。

控制反转在几乎所有事件驱动架构中都是一种常见现象，因为它认识到一个显而易见的事实：事件控制着应用程序，而不是反过来。这就是为什么大多数事件驱动基础设施自然采用框架而非工具包的形式。

### 6.2 CPU管理

事件驱动框架可以与多种执行模型一起工作，即管理中央处理器（CPU）的特定策略。在本节中，我将简要考察基本的传统CPU管理策略，并指出它们与实时框架设计的关系。

### 6.2.1 传统顺序系统

传统顺序程序始终控制CPU。² 从主程序直接或间接调用的函数会发出外部输入请求并等待输入；当输入到达时，控制权会恢复到发出调用的函数中。程序计数器的位置、堆栈上的函数调用树以及局部堆栈变量定义了任何给定时间的程序状态。

在嵌入式领域，传统顺序系统对应于简单前台/后台架构（又称超级循环或主程序+ISR）中的后台循环。顾名思义，前台/后台架构由两个主要部分组成：及时处理外部中断的中断服务例程（ISR）（前台）和调用各种函数的无限主循环（后台）。图6.1显示了后台循环中典型的控制流。这个特定示例描绘了第1章第1.9节中描述的Quickstart应用程序的控制流。虚线框表示函数调用。粗线表示代码中最常执行的路径。

² 当CPU处理异步中断时除外，但中断始终会将控制权返回到抢占点。





![](img/7492738fd56bd2632c3f3134e0cf0873_291_0.png)

图 6.1: 典型后台循环中的控制流。粗线表示代码中最频繁执行的路径。

传统顺序控制的主要优点是它与常规过程式语言的工作方式高度吻合。例如，C 和 C++ 正是为了在丰富的控制语句、函数调用树和局部栈变量中表示控制流而设计的。主要缺点是顺序系统在等待时无响应，而实际上大部分时间都在等待。异步事件在后台循环中难以轻松处理，因为循环必须显式轮询输入。使用这种风格很难构建灵活的控制系统、通信软件或用户界面 [Rumbaugh+ 91]。

由于背景代码中散布着对事件的显式轮询，传统顺序架构与事件驱动范式不兼容。然而，它可以改造以实现单个事件循环，如第 6.2.3 节所述。简单的顺序控制流也是理解其他更高级 CPU 管理策略的重要垫脚石。

#### 6.2.2 传统多任务系统

多任务是指在多个称为任务或线程的顺序程序之间调度和切换 CPU 的过程。多任务类似于带有多个后台的前台/后台模型 [Labrosse 02]。任务共享同一地址空间³，并且就像后台一样，通常结构为无限循环。在多任务系统中，控制权并发地存在于构成应用程序的所有任务中。

多任务系统的一个特定软件组件，称为内核，负责以这种方式管理任务，从而营造出每个任务都拥有专用 CPU 的错觉，尽管计算机通常只有一个 CPU。内核通过在称为上下文切换的过程中频繁地将 CPU 从一个任务切换到下一个任务来实现这一点。如图 6.2 所示，每个任务在内存中被分配自己的栈区域和自己的数据结构，称为任务控制块（TCB）。上下文切换包括将 CPU 寄存器保存到当前任务的栈中，并从下一个任务的栈恢复寄存器。一些额外

![](img/7492738fd56bd2632c3f3134e0cf0873_292_0.png)

图 6.2: 带有每任务栈和任务控制块（TCB）的多个任务。

³ 通过共享公共地址空间，任务（线程）比重量级进程轻得多，重量级进程在独立地址空间中执行并包含一个或多个轻量级线程。

簿记信息也会在 TCB 中更新。上下文切换对任务通常是透明的，并且由异步中断（在抢占式内核的情况下）以及从对内核的显式调用同步激活。

多任务内核在幕后努力工作，为每个任务保持与简单顺序程序自动维护的状态相同的状态。如图 6.2 所示，对于每个任务，上下文切换机制都会保留 CPU 寄存器，包括程序计数器以及带有嵌套函数调用树和局部栈变量的整个私有栈。

多任务的一个巨大优点是更好的 CPU 利用率，因为当某些任务在等待事件时，其他任务可以继续执行，因此浪费在事件轮询上的 CPU 周期更少。内核通过提供阻塞任务的特殊机制（如信号量、事件标志、消息邮箱、消息队列、定时阻塞等）来实现对事件的高效等待。阻塞的任务会被简单地切换到内存中，不消耗任何 CPU 周期。

多个任务可以并行等待多个事件，因此作为一个整体，多任务系统看起来比单个后台循环更具响应性。系统的响应性取决于内核如何确定下一个运行哪个任务。理解这些机制对于任何实时系统（包括实时框架）都很重要。

大多数内核允许根据任务的紧急程度为其分配静态优先级。图 6.3 显示了两种最流行的基于优先级的内核类型的执行概况。面板 (A) 显示非抢占式内核，它仅通过任务对内核的显式调用获得控制权。面板 (B) 显示抢占式内核，它还在每个 ISR 退出时获得控制权。以下说明部分阐明了有趣的要点（另见 [Labrosse 02]）。

- (1a) 在非抢占式内核下，一个低优先级任务正在执行。中断已启用。一个高优先级任务正在阻塞等待事件。
- (2a) 发生中断，硬件挂起当前任务并跳转到 ISR。
- (3a) ISR 执行，其中包括将高优先级任务设置为可运行状态。
- (4a) 中断通过执行特殊的中断返回指令返回，该指令在被中断指令之后的机器指令处恢复最初被抢占的任务（低优先级任务）。

![](img/7492738fd56bd2632c3f3134e0cf0873_294_0.png)

图 6.3: 非抢占式内核 (A) 和抢占式内核 (B) 的执行概况。

- (5a) 低优先级任务执行，直到它向内核发出显式阻塞调用或显式让步，只是为了给内核一个运行的机会。
- (6a) 内核运行并确定高优先级任务已准备好运行，因此它执行上下文切换到该任务。在步骤 (2a) 中将高优先级任务设置为可运行状态与实际启动任务之间的时间延迟称为任务级响应。

非抢占式内核的任务级响应是不确定的，因为它取决于其他任务何时自愿调用内核。换句话说，任务必须协作以共享 CPU。因此，这种多任务形式称为协作式多任务。其优点是任务之间资源共享更加容易。内核只有在明确已知的内核调用中才有机会执行上下文切换，因此任务可以在任意两个内核调用之间安全地访问共享资源。相比之下，抢占式内核的执行概况如下：

- (1b) 在抢占式内核下，一个低优先级任务正在执行。中断已启用。一个高优先级任务正在阻塞等待事件。
- (2b) 发生中断，硬件挂起当前任务并跳转到 ISR。挂起任务通常涉及将 CPU 寄存器文件的至少一部分保存到当前任务的栈中。
- (3b) ISR 执行并取消阻塞高优先级任务。
- (4b) 在中断返回之前，调用抢占式内核以确定返回到哪个任务。内核发现高优先级任务已准备好运行。因此，内核首先完成当前任务（低优先级任务）的上下文保存，然后执行上下文切换到高优先级任务。此过程的棘手之处在于安排新的栈帧和 CPU 寄存器，使其看起来完全就像是高优先级任务被中断抢占的一样。
- (5b) 内核执行特殊的中断返回指令。由于前一步骤中所做的仔细准备，中断返回到高优先级任务。低优先级任务保持被抢占状态。
- (6b) 高优先级任务执行，直到它通过对内核的调用而阻塞。
- (7b) 内核确定低优先级任务仍然被抢占且需要运行。恢复低优先级任务的棘手之处在于伪造一个中断栈帧和中断 CPU 上下文，以恢复被中断抢占的低优先级任务，尽管内核是通过常规函数调用调用的。

**注意**

抢占式内核实际上必须使每个上下文切换看起来都像中断返回，尽管有些上下文切换发生在对内核的常规函数调用中且不涉及异步中断。

抢占式内核可以保证最高优先级任务的确定性任务级响应，因为低优先级任务始终可以被抢占，因此它们是否存在并不重要。但这种确定性是以共享资源的复杂性大幅增加为代价的。抢占式内核可以执行上下文



只要调度器未锁定且中断已启用，就可以在任务代码的任何点进行切换。任何意外的上下文切换都可能导致共享内存或其他共享资源损坏，内核提供一种特殊机制（例如互斥量或监视器）来保证对共享资源的*互斥访问*。不幸的是，程序员通常严重低估安全使用这些机制所需的风险和技能，因此也低估了其使用的真实成本。

总而言之，多任务处理最重要的好处或许在于将原始问题分解为更小、更易管理的片段（即任务）。从这个角度看，多任务处理是一种非常强大的分治策略。多任务内核会仔细保留每个任务的私有堆栈内容，使任务尽可能接近简单的顺序程序，从而很好地映射到C或C++等传统语言。

然而，归根结底，在处理事件方面，任务与简单的顺序程序具有相同的根本局限性。等待事件的阻塞任务对所有其他事件都无响应。此外，阻塞调用周围的所有中间代码通常设计为仅处理其显式等待的那一个事件。要了解任务控制流可能的样子，只需将图6.1中的繁重轮询循环替换为阻塞调用即可。向此类代码添加新事件很困难，通常需要对整个任务结构进行深层更改。

由于任务代码中散布着显式阻塞调用（内核通过提供丰富的阻塞机制来鼓励这种做法），传统多任务架构与事件驱动范式不兼容。然而，它可以进行调整（实际上是简化）以执行并发活动对象，如我在即将到来的第6.3节中所述。在这方面尤其有价值的是大多数内核或RTOS提供的基于消息队列的线程安全任务间通信机制。消息队列通常可以轻松定制以将事件发送到活动对象。

#### 6.2.3 传统事件驱动系统

传统事件驱动系统明确分为事件驱动基础设施和应用程序（参见图6.4）。事件驱动基础设施由事件循环、事件分发器和事件队列组成。应用程序由*事件处理函数*组成，这些函数共享公共数据。

系统中所有源自异步中断或事件处理函数的事件始终首先插入事件队列。控制权位于事件分发器中，该分发器在无限事件循环中轮询事件队列。对于从队列中提取的每个事件，分发器都会调用与该事件类型关联的事件处理函数。所有事件处理函数都包含基本上是线性的代码，并尽快返回到主事件循环。特别是，事件处理函数不轮询事件，也不访问事件队列。所有轮询和事件排队都集中在分发器中并由其封装。

![](img/7492738fd56bd2632c3f3134e0cf0873_297_0.png)

图6.4：带有事件循环和单个事件队列的传统事件驱动系统。

为了保持系统响应性，分发器必须能够连续且频繁地检查事件。这意味着事件处理函数必须快速执行。一个出错的事件处理函数可能会停止整个应用程序，因此必须注意避免任何“阻塞”代码或仅仅是长时间运行的代码。应用程序无法使用程序计数器和堆栈来保存其状态，因为当事件处理函数将控制权返回给事件循环时，堆栈内容会消失。应用程序必须依赖静态变量来维护状态。

事件循环架构自动保证每个事件处理函数都运行至完成，因为分发器只能在上一个事件处理函数返回到事件循环后才能分发新事件。对事件队列的需求是运行至完成事件处理的直接结果。排队可以防止在事件处理函数运行至完成且分发器无法接受新事件时到达的事件丢失。事件队列是设计中必不可少的部分。

传统事件驱动架构在事件驱动图形用户界面（GUI）框架中极其流行，例如MFC、OWL、Delphi、Tcl/Tk、X-Windows、SunView，或者更近期的Java/AWT/Swing、ActionScript、Qt、.NET以及许多其他框架。这种技术的无数变体大多与将事件与事件处理函数关联的创造性方式有关，但它们最终都基于普遍的事件-动作范式，其中事件类型映射到据称应作为响应执行的代码。

然而，如第2章所述，系统对事件的响应不仅取决于事件类型，还取决于事件到达时的应用程序上下文（状态）。普遍的事件-动作范式仅认识到对事件类型的依赖，而将上下文处理留给大多是临时的技术。状态机为处理上下文（状态）提供了非常强大的支持，但不幸的是，事件-动作范式与状态机不兼容，因为单个事件处理函数包含许多状态的片段。（这正是事件处理函数在增长和演变时变得复杂且脆弱的原因。）事件-动作范式与状态机之间的互补关系在状态机的状态表表示中最为明显（参见第3章中的表3.1），其中事件处理函数对应于沿给定事件列在状态表中穿过所有状态的垂直切片。

总而言之，传统事件驱动架构允许比任何顺序系统更灵活的控制模式[Rumbaugh+ 91]。此外，与任何传统顺序技术相比，事件驱动方案使用CPU更高效，且倾向于消耗更少的堆栈空间，这些都是嵌入式系统非常理想的特性。然而，传统事件驱动架构不太适合实时框架。剩余问题至少有三个方面：

- 1. **响应性。** 单个事件队列不允许对工作进行任何合理的优先级排序。无论优先级如何，每个事件都必须等待处理，直到队列中排在它前面的所有事件都被处理完毕。
- 2. **不支持管理应用程序上下文。** 普遍的事件-动作范式在响应事件时忽略了应用程序上下文，因此应用程序程序员会即兴发挥，最终创建出“意大利面条”代码。不幸的是，事件-动作范式与状态机不兼容。
- 3. **全局数据。** 在传统事件架构中，所有事件处理函数都访问相同的全局数据。这阻碍了问题的分解，并可能为任何形式的多任务处理创建并发危害。

### 6.3 活动对象计算模型

活动对象计算模型解决了传统事件驱动架构的大多数问题，同时保留了其优良特性。如侧边栏“从角色到活动对象”中所述，“活动对象”一词来自UML，表示“具有自己的控制线程的对象”[OMG 07]。该模型的核心思想是在多任务环境中使用多个事件驱动系统。

### 从角色到活动对象

自主软件对象通过消息传递进行通信的概念可以追溯到20世纪70年代末，当时Carl Hewitt及其同事[Hewitt 73]提出了角色的概念。在20世纪80年代，角色在分布式人工智能社区中非常流行，就像今天的代理一样。在20世纪90年代，像ROOM [Selic+ 94]这样的方法论将角色改编用于实时计算。更近期，UML规范引入了活动对象的概念，这本质上与ROOM角色的概念同义[OMG 07]。

在UML规范中，活动对象是“具有自己的控制线程的对象”[OMG 07]，它以运行至完成的方式处理事件，并通过异步交换事件与其他活动对象进行通信。UML规范进一步提出了状态机的UML变体，用于建模事件驱动活动对象的行为。

活动对象最常通过实时框架来实现。此类框架已广泛使用多年，并在非常广泛的实时嵌入式（RTE）应用中证明了自身价值。今天，几乎每个支持RTE系统代码合成的设计自动化工具都包含一种实时框架的变体。例如，实时面向对象建模（ROOM）将其框架称为“ROOM虚拟机”[Selic 94]。IAR Systems的VisualSTATE工具将其称为“VisualSTATE引擎”[IAR 00]。Telelogic的符合UML的设计自动化工具Rhapsody将其称为“对象执行框架（OXF）”[Douglass 99]。

图6.5显示了一个最小活动对象系统。应用程序由多个活动对象组成，每个活动对象都封装了一个控制线程（事件循环）、一个私有事件队列和一个状态机。

活动对象 =（控制线程 + 事件队列 + 状态机）。

如图6.5(B)所示，活动对象的事件循环是图6.4中事件循环的简化版本。简化后的循环去掉了分发器并直接



从事件队列中提取事件，只要队列为空，就能高效地阻塞循环。对于从队列中获得的每个事件，事件循环都会调用与活动对象关联的 dispatch() 函数。dispatch() 函数既执行事件的分发，也执行事件的处理，类似于传统事件驱动架构中的事件处理器函数。

![](img/7492738fd56bd2632c3f3134e0cf0873_300_0.png)

#### 6.3.1 System Structure

事件队列、事件循环以及状态机的事件处理器都是通用的，因此属于通用实时框架的一部分。应用程序由特定的状态机实现组成，框架通过 dispatch() 状态机操作间接调用这些实现。

Figure 6.6 shows the relationship between the application, the real-time framework, and the real-time kernel or RTOS. I use the QF real-time framework as an example, but the general structure is typical for any other framework of this type. The design is layered, with an RTOS at the bottom providing the foundation for multitasking and basic services like message queues and deterministic memory partitions for storing

![](img/7492738fd56bd2632c3f3134e0cf0873_301_0.png)

Figure 6.6: Package diagram illustrating the relationship among the real-time framework, the kernel/RTOS, and the application.

events. Based on these services, the QF real-time framework supplies the QActive class for derivation of active objects. The QActive class in turn derives from the QHsm base class, which means that active objects are state machines and inherit the dispatch() operation defined in the QHsm base class (see Chapter 4). Additionally, QActive contains a thread of execution and an event queue, typically based on the message queue of the underlying RTOS. An application extends the real-time framework by deriving active objects from the QActive base class and deriving events with parameters from the QEvent class.

> **NOTE**
> 
> 大多数框架高度依赖面向对象的类和继承概念，作为扩展和定制框架的关键技术。如果您使用 C 语言编程且这些概念对您来说是新的，请参阅第 1 中的侧边栏“C 中的单继承”。在第 7 中，您将看到 QF 实时框架及其派生的应用程序可以相当自然地用标准、可移植的 C 语言实现。

应用程序通过框架 API（由球插座 UML 表示法指示）使用 QF 通信和定时服务；然而，应用程序通常不需要直接访问 RTOS API。因此，实时框架可以充当 RTOS 抽象层。框架有效地将应用程序与底层 RTOS 隔离。更改框架所基于的 RTOS 需要对框架进行移植，但不会影响应用程序。我将在第 8 中演示此方面，其中我将讨论 QF 的移植。

#### 6.3.2 Asynchronous Communication

如图 6.5(A) 所示，活动对象仅通过其事件队列接收事件。所有事件都以 *异步* 方式传送，这意味着事件生产者只是将事件发布到接收方活动对象的事件队列中，而不会排队等待事件的实际处理。

系统不对来自中断的外部事件和源自活动对象的内部事件做区分。如图 6.5(A) 所示，活动对象可以将事件发布到任何其他活动对象，包括自身。所有事件都得到统一处理，无论其来源如何。

#### 6.3.3 Run-to-Completion

每个活动对象以运行至完成 (RTC) 方式处理事件，这由活动对象的事件循环结构保证。如图 6.5(B) 所示，`dispatch()` 操作必须必然完成并返回到事件循环，之后才能从队列中提取下一个事件。RTC 事件处理是状态机正确执行的基本要求。

在活动对象的情况下，每个对象都有自己的执行线程，因此非常重要的一点是清楚地区分 RTC 概念与线程抢占概念 [OMG 07]。特别是，RTC 并不意味着活动对象线程必须独占 CPU，直到 RTC 步骤完成。在抢占式多任务内核下，RTC 步骤可以被在同一 CPU 上执行的另一个线程抢占。这由底层多任务内核的调度策略决定，而非由活动对象计算模型决定。当挂起的线程再次分配到 CPU 时间时，它将从抢占点恢复事件处理，并最终完成事件处理。只要抢占线程和被抢占线程不共享任何资源，就不存在并发风险。

#### 6.3.4 Encapsulation

也许活动对象最重要的特征（活动对象实际上也正是由此得名）是其严格的 *封装*。封装意味着活动对象不共享数据或任何其他资源。图 6.5(A) 通过在每个活动对象周围绘制一个厚实的不透明封装外壳，并将内部状态机显示为灰色（因为它们实际上不应从外部可见）来说明这一点。

如前一节所述，不共享任何资源（封装）允许活动对象相互自由抢占，而无需担心损坏内存或其他资源。与外部世界以及活动对象之间唯一允许的通信方式是异步事件交换。事件交换和排队完全由实时框架控制，或许会借助底层多任务内核的帮助，并且保证是线程安全的。

尽管封装传统上与面向对象编程 (OOP) 联系在一起，但它实际上早于 OOP，并且不需要面向对象语言或任何花哨的工具。封装不是一个抽象的理论概念，而只是一种基于信息隐藏概念的有纪律的系统设计方式。经验丰富的软件开发人员已经学会了对共享（全局）数据和各种互斥机制（如信号量）保持极度警惕。相反，他们将数据绑定到任务，并仅允许任务通过消息传递进行通信。例如，嵌入式系统老兵 Jack Ganssle 提供了以下建议 [Ganssle 98]。

> "新手用户常常忽略复杂消息传递机制的重要性，而这些机制是所有商业操作系统的标准组成部分。队列和邮箱让任务能够安全地通信……操作系统的通信资源让你可以干净利落地传递消息，无需担心被其他任务损坏。正确实现的代码让你能够生成面向对象编程 (OOP) 第一条原则的实时类比：封装。保持任务的所有数据都在本地，绑定到代码本身，并对系统其余部分隐藏。" ——Jack Ganssle

虽然可以肯定的是，消息队列、临界区、信号量或条件变量等操作系统机制可用于构建实时框架，但应用程序员不需要直接使用这些常常令人棘手的机制。封装让程序员可以在无需考虑多任务处理的情况下实现活动对象的内部结构。例如，应用程序员不需要知道如何正确使用信号量，甚至不需要知道它是什么。不过，只要活动对象是封装的，活动对象系统就可以安全地执行，充分利用多任务处理的所有优势，例如对事件的最佳响应和良好的 CPU 利用率。





在第9章中，我将向你展示如何组织应用程序源代码，以便活动对象的内部结构被隐藏，且应用程序的其余部分无法访问。

### 6.3.5 对状态机的支持

与过程驱动系统相比，使用C或C++等标准语言实现事件驱动系统通常更加困难 [Rumbaugh+ 91]。主要困难在于，事件驱动应用程序在处理每个事件后必须返回控制权，因此代码是碎片化的，预期的事件序列不易直观地显现。

例如，图6.7(A)显示了一段顺序伪代码，而面板(B)显示了相应的流程图。代码中的加粗语句和流程图中的粗线表示等待事件（无论是轮询还是高效阻塞）。顺序代码和流程图都非常清晰地显示了预期的事件序列（A, B...B, C）。此外，顺序处理允许通过临时栈变量在一个处理阶段向下一个阶段传递数据。传统编程语言和传统多任务内核强烈支持这种编程风格，该风格严重依赖于栈密集型嵌套函数调用和复杂的控制流（例如，循环）。

相比之下，表示基本相同行为的传统事件驱动代码由三个事件处理程序函数onA()、onB()和onC()组成，而且预期的调用序列应该是onA()、onB()、... onB()、onC()这一点完全不清楚。此信息隐藏在事件处理程序函数内部。此外，函数必须使用静态变量在一个函数向下一个函数传递数据，因为当每个函数返回到事件循环时，栈上下文会消失。这种编程风格使用标准语言更难以实现，因为你几乎没有任何支持来处理存储在静态变量中的执行上下文。

而正因如此，状态机完美地补充了传统编程语言。状态机正是为了在静态数据中表示执行上下文（状态和扩展状态变量）而设计的。如图6.7(C)所示，状态机清晰地显示了预期的事件序列，因此这种程序结构再次变得可见。但与顺序代码不同，状态机不依赖栈和程序计数器来保持一个状态到下一个状态的上下文。状态机本质上是事件驱动的。

**注意**

你可以将状态机，特别是第4章中描述的分层事件处理器实现，视为C和C++编程语言的基本*扩展*，以更好地支持事件驱动编程。

与传统事件驱动架构不同，活动对象计算模型与状态机兼容。活动对象事件循环专门消除了事件分发器（图6.5(B)），因为基于事件信号的事件分解不是通用操作，而是始终取决于活动对象的内部*状态*。因此，事件分发必须交给特定活动对象的状态机。

### 6.3.6 传统抢占式内核/RTOS

在活动对象计算模型的最常见实现中，活动对象映射到传统抢占式RTOS或操作系统的线程。例如，Telelogic Rhapsody设计自动化工具内部的实时框架提供了对VxWorks、QNX和Linux等（仅举几例）的标准绑定（Telelogic 07）。在这种标准配置下，活动对象计算模型可以充分利用底层RTOS的功能。特别是，如果内核是抢占式的，活动对象系统将实现与传统任务完全相同的最优任务级响应。

考虑图6.3(B)中描绘的抢占式内核场景在活动对象系统中是如何展开的。该场景始于一个低优先级活动对象执行其RTC步骤，而一个高优先级活动对象在其空事件队列上高效阻塞。

> 注意
> 活动对象的优先级是其执行线程的优先级。

在图6.3(B)的点(2b)处，一个中断抢占了低优先级活动对象。ISR执行，其中包括向高优先级活动对象发布一个事件（3b）。在ISR退出时被调用的抢占式内核（4b）检测到高优先级活动对象已准备好运行，因此它切换到该活动对象的上下文（5b）。中断返回到高优先级活动对象，该对象从其队列中提取刚刚发布的事件并将事件处理完成（6b）。当高优先级活动对象再次在其事件队列上阻塞时，内核注意到低优先级活动对象仍被抢占。内核切换到低优先级活动对象的上下文（7b）并让它运行完成。

请注意，尽管高优先级活动对象在事件处理过程中抢占了低优先级活动对象，但RTC原则并未被违反。低优先级活动对象在抢占点恢复其RTC步骤，并最终完成它，然后再处理另一个事件。

> 注意
> 在第8章中，我展示了如何将QF实时框架调整为与典型抢占式内核（µC/OS-II）以及标准POSIX操作系统（例如，Linux、QNX、Solaris）协同工作。

### 6.3.7 协作式香草内核

活动对象计算模型也可以与非抢占式内核一起工作。事实上，一种特定的协作式内核与活动对象计算模型非常匹配，并可以以绝对可移植的方式实现。由于缺乏更好的名称，我将把这个内核称为标准香草或简称香草。我首先解释香草内核的工作原理，然后将其执行特征与图6.3(A)中传统非抢占式内核的特征进行比较。第7章描述了香草内核的QF实现。

注意
香草内核非常简单，以至于许多商业实时框架甚至不称其为内核。相反，这种配置简称为“无RTOS”。然而，如果你想理解执行活动对象“无RTOS”意味着什么，以及在这种情况下可以期望什么样的执行特征，你需要意识到确实涉及一个简单的协作式香草内核。

![](img/7492738fd56bd2632c3f3134e0cf0873_307_0.png)

图6.8：在协作式香草内核下执行的活动对象系统。

6 例如，Telelogic Rhapsody设计自动化工具内部的中断驱动框架（IDF）执行“无RTOS”。

图6.8显示了简单协作式香草内核的架构。设计中最重要的元素是*调度器*，它是内核中负责确定下一个运行哪个任务的部分。香草调度器在单个循环中运行。调度器不断监控所有活动对象的事件队列。每个事件队列被分配一个唯一优先级，即拥有该队列的活动对象的优先级。调度器始终选择最高优先级的非空队列。

**注意**

香草调度器将活动对象的事件队列用作*优先级队列*，从而体现了标准优先级队列算法 [Cormen+ 01]。第7章展示了QP实时框架如何使用位图和查找表实现香草调度器。

找到队列后，香草内核从队列中提取事件并将其分发给拥有该队列的活动对象。请注意，队列`get()`操作不能阻塞，因为此时队列保证非空。当然，香草内核采用了所有必要的保护措施，以防止异步中断破坏调度器和事件队列的内部状态，异步中断可以随时向队列发布事件。

`dispatch()`操作始终运行完成并返回到主循环。调度器接管，循环重复。与事件驱动系统通常的情况一样，主事件循环和事件队列都是香草内核或框架的一部分。应用程序代码不应轮询或阻塞。

香草调度器非常容易检测到所有事件队列都为空的情况。这种情况称为系统的*空闲状态*。在这种情况下，调度器执行空闲处理，可以由应用程序自定义。

**注意**

在嵌入式系统中，空闲处理是将CPU置于低功耗睡眠模式的理想位置。省电硬件在中断发生时唤醒CPU，这正是正确的，因为此时只有中断才能向系统提供新事件。

现在考虑图6.3(A)中描绘的场景在香草内核下是如何展开的。该场景始于一个低优先级活动对象执行其RTC步骤（`dispatch()`函数）和一个高优先级活动对象拥有其事件队列


空。在点 (2a) 处，一个中断抢占了低优先级活动对象。中断服务例程（ISR）执行，其中之一是向高优先级活动对象 (3a) 发布一个事件。中断返回并恢复最初被抢占的低优先级活动对象 (4a)。低优先级对象运行至完成并返回主循环。此时，香草调度器有机会运行并选择最高优先级的非空队列，即高优先级活动对象的队列 (6a)。香草内核调用高优先级活动对象的 `dispatch()` 函数，该函数运行至完成。

可以看出，香草内核的任务级响应与任何其他非抢占式内核完全相同。尽管如此，香草内核无需每任务堆栈或复杂的上下文切换即可实现这种响应性。活动对象自然协作以共享 CPU，并在每个 RTC 步骤结束时隐式地相互让出。该实现完全可移植，适用于低端嵌入式系统。

由于 RTC 步骤通常非常短，该内核即使在低端 CPU 上也常能实现足够的任务级响应。由于其简单、可移植且开销极小，我强烈建议将香草内核作为您的首选。只有当这种内核无法满足您的时序要求时，才应转向抢占式内核。

> **NOTE**
> 
> 香草内核还允许在更大型多任务系统的单个线程中执行多个活动对象。在这种情况下，当所有事件队列都为空时，香草调度器应高效地阻塞，而不是浪费 CPU 周期去轮询事件队列。向任何活动对象队列发布事件都应解锁内核。当然，这需要将香草内核与底层多任务系统集成。

#### 6.3.8 抢占式 RTC 内核

最后，如果您的任务级响应要求强制使用抢占式内核，可以考虑一种超简单的、运行至完成的 *抢占式内核*，它与活动对象计算模型完美匹配 [Samek+ 06]。抢占式 RTC 内核在软件中实现的任务确定性调度策略，与大多数优先级中断控制器在硬件中为中断实现的策略完全相同。

优先级中断控制器，例如经典的 Intel 8259A、Motorola 68K 及其衍生物、各厂商 ARM 基础 MCU 中的中断控制器、ARMv7 架构中的 NVIC（例如 Cortex-M3）、Renesas 的 M16C 以及许多其他控制器，都允许在 *单个堆栈* 上进行优先级中断嵌套。

![](img/7492738fd56bd2632c3f3134e0cf0873_310_0.png)

## 图 6.9：单堆栈内核的系统范围优先级 (A) 和任务结构 (B)。

在 RTC 内核中，任务和中断几乎是对称的：任务和 ISR 都是一次性的 RTC 函数（图 6.9(A)）。事实上，RTC 内核将中断视为“超高”优先级的任务，区别在于中断由中断控制器在硬件中优先级排序，而任务由内核在软件中优先级排序（图 6.9(B)）。

**NOTE**
在所有传统内核中，任务通常结构为无限循环。RTC 内核完全打破了这种安排。在 RTC 内核下，任务是运行至完成并返回的一次性函数，很像由优先级中断控制器管理的 ISR。

通过要求所有任务运行至完成并强制执行固定优先级调度，RTC 内核可以使用机器的自然堆栈协议。每当任务被更高优先级任务抢占（可能是由于当前运行的任务向更高优先级任务发布事件所致），RTC 内核就会使用常规 C 函数调用，在被抢占任务的堆栈上下文之上构建更高优先级任务的上下文。

每当中断抢占任务时，内核使用已建立的中断堆栈帧，在其之上再次使用常规 C 函数调用来构建更高优先级任务的上下文。这种简单的上下文管理形式是足够的，因为每个任务（就像每个 ISR 一样）都运行至完成。由于抢占任务也必须运行至完成，因此在抢占任务（以及可能抢占它的任何更高优先级任务）完成之前，较低优先级的堆栈上下文永远不会被需要——届时被抢占的任务自然位于堆栈顶部，准备恢复。这种简单机制之所以有效，与优先级硬件中断系统有效的原因完全相同 [Samek+ 06]。

**NOTE**
活动对象计算模型与直接在硬件中实现的优先级嵌套中断处理之间如此紧密的匹配表明，活动对象实际上是一个相当基本的概念。特别是，RTC 处理风格以及活动对象无需阻塞的特点，比传统阻塞内核更好地映射到实际处理器架构并产生更少的开销。在这方面，传统阻塞任务应被视为比活动对象更高级、更重量级的概念。

堆栈使用策略的一个显而易见的后果，也是 RTC 内核最严重的限制，是任务不能阻塞。内核无法在堆栈上保留高优先级任务上下文，同时恢复低优先级任务。除非高优先级任务完成，否则低优先级任务上下文根本无法在堆栈顶部访问。但正如我在这本书中 *反复地* 强调的那样，事件驱动编程就是关于编写非阻塞代码。事件驱动的活动对象不需要阻塞。

作为不能阻塞的交换，RTC 内核相较于传统阻塞内核提供了许多优势。通过将所有任务上下文嵌套在单个堆栈中，RTC 内核可以极其简单，因为它不需要管理多个堆栈及其所有相关的管理开销。结果不仅是堆栈和任务控制块所需的 RAM 大幅减少，而且上下文切换更快，总体 CPU 开销也更低。同时，RTC 内核与任何其他完全抢占式优先级内核一样确定性且响应迅速。在第 10 章中，我描述了一个名为 QK 的 RTC 内核，它是 QP 平台的一部分。QK 是一个微型抢占式优先级 RTC 内核，专门设计用于为 QF 实时框架提供抢占式多任务支持。

如果您使用传统抢占式内核或 RTOS 来执行事件驱动系统，那么在 CPU 和内存开销方面您可能付出了过高的代价。您可以使用更简单的 RTX 内核实现相同的执行特征和确定性。使用传统 RTOS 的唯一真正原因是与现有软件兼容。例如，传统设备驱动程序、通信堆栈（如 TCP/IP、USB、CAN 等）和其他旧子系统通常采用阻塞范式编写。传统阻塞 RTOS 可以支持活动对象和传统阻塞代码，RTOS 在实时框架之外执行这些代码。

> NOTE
> 
> 创建完全事件驱动、非阻塞的设备驱动程序和通信堆栈当然是可能的，但需要统一采用特定的事件排队和事件传递机制，而不是阻塞调用。这种广泛的标准化在行业中尚未发生。

### 6.4 事件传递机制

每个实时框架的主要职责之一是高效地将事件从生产者传递给消费者。事件传递通常是异步的，这意味着事件生产者仅将事件插入事件队列，而不等待事件的实际处理。

此外，系统的任何部分通常都可以产生事件，而不一定只是活动对象。例如，ISR、设备驱动程序或在框架外运行的旧代码可以产生事件。另一方面，只有活动对象可以消费事件，因为只有活动对象拥有事件队列。

> NOTE
> 
> 框架还可以提供没有活动对象支持的“原始”线程安全事件队列。此类“原始”线程安全队列也可以消费事件，但它们永远不会阻塞，旨在将事件传递给 ISR，即提供从任务级到 ISR 级的通信机制。




实时框架通常支持两种事件传递机制（参见图 6.10）：

- 1. 直接事件发布的简单机制，即事件生产者将事件直接发布到消费者活动对象的事件队列中。
- 2. 更复杂的发布-订阅事件传递机制，其中生产者将事件“发布”到框架，然后框架将事件传递给所有已“订阅”该事件的活动对象。发布-订阅机制在事件生产者和消费者之间提供较低的耦合度。

![](img/7492738fd56bd2632c3f3134e0cf0873_313_0.png)

图 6.10：直接事件发布和发布-订阅事件传递在单个应用程序中共存。

### 6.4.1 直接事件发布

最简单的机制允许生产者将事件直接发布到接收者活动对象的事件队列中。这种方法只需要框架进行最少的参与。框架仅提供一个公共操作（框架 API 中的一个函数），允许任何生产者将事件直接发布到给定的活动对象。例如，QF 实时框架提供操作 QActive_postFIFO()，这是 QActive 类的操作（参见图 6.6）。当然，框架负责以线程安全的方式实现此函数。图 6.10 以连接事件生产者和消费者活动对象的粗实箭头说明了这种通信形式。

直接事件发布是一种“推送式”通信机制，接收者无论是否愿意都会收到未请求的事件。直接事件发布非常适合一组活动对象，或活动对象与 ISR 组成子系统并提供特定服务的情况，例如通信协议栈、GPS 功能、移动电话中的数码相机子系统等。这种事件传递方式要求事件生产者深入“了解”接收者。发送者所需的“知识”不仅仅是拥有指向接收者活动对象的指针；发送者还必须知道特定对象可能感兴趣的事件类型。这种分布在参与应用程序组件之间的深入了解，使得组件之间在运行时的耦合非常强且不灵活。例如，向子系统添加新的活动对象可能会很困难，因为现有的事件生产者不会了解新来者，也不会向他们发送事件。

### 6.4.2 发布-订阅

发布-订阅模型是解耦事件生产者和事件消费者的流行方式。发布-订阅是一种“拉取式”通信机制，接收者仅接收请求的事件。发布-订阅模型的属性如下：

- 事件生产者和消费者不需要相互了解（松耦合）。
- 通过此机制交换的事件必须为公开所知，并且对所有各方都具有相同的语义。
- 需要一个中介者来接受已发布的事件，并将其传递给感兴趣的订阅者。
- 多对多交互（对象到对象）被一对多交互（对象到中介者）所取代。

图 6.10 中将发布-订阅事件传递显示为“软件总线”，活动对象通过指定接口“插入”其中。对某些事件感兴趣的活动对象通过框架订阅一个或多个事件信号。

事件生产者向框架发出事件发布请求。此类请求可以异步地来自许多来源，不一定仅来自活动对象——例如，来自中断或设备驱动程序。框架通过提供以下服务来管理所有这些交互：

- 为活动对象提供 API 以订阅和取消订阅特定事件信号。例如，QF 实时框架提供函数 `QActive_subscribe()`、`QActive_unsubscribe()` 和 `QActive_unsubscribeAll()`。
- 提供发布事件的通用可访问接口。例如，QF 提供 `QF_publish()` 函数。
- 定义并实现线程安全的事件传递策略（包括当事件被多个活动对象订阅时的*多播事件*）。

发布-订阅的一个明显含义是，框架必须存储订阅者信息，同时必须允许将多个订阅者活动对象与事件信号关联。框架还必须允许在运行时修改订阅者信息（动态订阅和取消订阅）。QF 实时框架支持动态订阅和订阅取消。

### 6.5 事件内存管理

在任何事件驱动系统中，事件都会频繁地被生产和消费，因此其本质上具有高度动态性。每个实时框架最关键的方面之一是管理事件使用的内存，因为显然，随着新事件不断生产，这些内存必须被频繁重用。框架的主要挑战是保证在所有活动对象完成对事件的 RTC 处理之前，不会重用事件内存。事实上，如第 4 章第 4.7.10 节所述，在事件仍在使用时损坏当前事件构成对 RTC 语义的违反，并且是最难解决的错误之一。

### 6.5.1 复制整个事件

第 4.7.10 节提供了通用解决方案，即使用事件队列。确实，如图 6.11 所示，整个事件可以复制到事件队列中，然后在处理前再从队列中复制出来。许多 RTOS 通过*消息队列*支持这种事件交换方式。例如，VxWorks RTOS 提供函数 msgQSend() 将内存块（消息）复制到消息队列中，并提供 msgQReceive() 将整个消息从队列复制到提供的内存缓冲区中。

![](img/7492738fd56bd2632c3f3134e0cf0873_316_0.png)

复制整个事件解决了过早损坏事件内存的所有潜在问题，但该方法在空间和时间上都极其昂贵。从空间需求来看，消息队列通常需要过大，以便队列中的所有位置都能接受最大的预期事件。此外，每个事件生产者都需要一个过大的内存缓冲区，每个事件消费者都需要另一个过大的缓冲区来保存事件副本。从 CPU 开销来看，每个通过队列传递的事件都需要至少复制两次数据（参见图 6.11）。此外，在耗时的复制操作进行期间，队列无法访问，这可能会对系统的响应能力产生负面影响。当然，当需要多播事件时，复制事件的高开销只会成倍增加。

为了减轻消息队列的开销，一些作者建议通过消息队列仅发送指向较大数据块的指针，然后让接收者通过提供的指针直接访问数据（Lit [03]）。您应该非常谨慎地采用这种方法。由于消息队列的异步特性，发送者通常无法知道事件何时实际被处理，并且发送者很容易通过尝试重用缓冲区来处理下一个事件而过早损坏内存缓冲区。这当然是由共享内存缓冲区引起的经典并发问题。引入这种直接的内存共享违背了消息队列作为从生产者向消费者安全传递消息（事件）机制的初衷。

### 6.5.2 零复制事件传递

将整个事件复制到消息队列中的蛮力方法是传统 RTOS 所能做到的最好方法，因为 RTOS 在事件离开队列后不再控制事件。另一方面，实时框架可以高效得多，因为由于控制反转，框架实际上管理事件的整个生命周期。

如前所述，如本章前面图 6.5(B)、6.8 和 6.9(A) 所示，实时框架负责从活动对象的事件队列中提取事件，然后分派事件进行 RTC 处理。RTC 步骤完成后，框架重新获得对事件的控制。此时，框架“知道”事件已被处理，因此框架可以*自动回收*该事件。图 6.12 显示了添加到活动对象生命周期中的*垃圾回收步骤*（事件回收）。

![](img/7492738fd56bd2632c3f3134e0cf0873_317_0.png)

图 6.12：将垃圾回收步骤添加到活动对象线程 (A)、协作式原生内核 (B) 以及 RTC 内核的一次性任务 (C)。

实时框架还可以轻松控制事件的分配。框架可以简单地提供一个 API 函数，应用程序代码必须调用该函数来分配新事件。例如，QF 框架为此目的提供宏 `Q_NEW()`。

添加事件创建和自动垃圾回收步骤后，框架控制事件从诞生到消亡的整个生命周期。这反过来使框架能够实现受控的、*线程安全*的事件内存共享，从应用程序的角度来看，这与真正的事件复制无法区分。这种内存管理称为*零复制*事件传递。





图 6.13 说明了零拷贝事件传递机制。事件的生命周期始于框架从事件池分配事件并将该内存的指针返回给事件生产者（例如图 6.13(1) 中的 ISR）。生产者随后填充事件参数，直接写入提供的事件指针。接着，事件生产者仅将事件的指针发布到接收方活动对象的队列中（图 6.13(2)）。

> **注意**
> 在“零拷贝”事件传递方案中，事件队列仅保存事件的指针或引用，而非整个事件。

稍后，活动对象会来处理该事件。活动对象通过从队列中提取的指针读取事件数据。最终，框架在垃圾回收步骤中自动回收事件。请注意，事件从不被复制。同时，框架确保事件不会被过早回收。当然，框架还必须保证所有这些操作都以线程安全的方式执行。

![](img/7492738fd56bd2632c3f3134e0cf0873_318_0.png)

图 6.13: 不复制事件地传递事件（零拷贝事件传递）。

#### 6.5.3 静态事件和动态事件

系统中并非所有事件都有参数或可变参数。例如，第 1 章“Fly 'n' Shoot”游戏中的 TIME_TICK 事件或 PLAYER_TRIGGER 按钮按下事件实际上不会改变。此类不可变事件对象可以安全共享，并且可以静态分配一次，而不是每次都创建和回收。图 6.13(3) 显示了一个不来自事件池的静态事件示例。

“零拷贝”事件传递机制可以非常容易地容纳此类静态事件，只需根本不管理它们即可。所有静态事件都必须具有唯一签名，以指示垃圾回收器忽略此类事件。相反，动态分配的事件必须具有唯一签名，以将其标识为框架需要管理的动态事件。应用程序使用静态事件和动态事件的方式完全相同，只是静态事件不是动态分配的。

#### 6.5.4 多播事件和引用计数算法

在发布-订阅机制中，多个活动对象订阅同一事件信号是常见的。实时框架随后应将事件的相同副本同时多播给所有注册的活动对象，就像报纸出版商向所有订户发送相同副本的报纸一样。

当然，发送多个相同副本的事件与零拷贝事件传递策略不兼容。然而，制作事件的相同副本并非真正必要，因为所有订阅者都可以接收到同一事件的指针。问题在于如何知道最后一个活动对象何时完成了给定事件的处理，以便可以回收该事件。

一个简单的权宜之计是使用标准引用计数算法（例如，参见 [Preiss 99]），在此情况下的工作方式如下：每个动态事件对象在内部维护一个指向该事件的未决引用计数器。计数器在事件创建时从零开始。每次将事件插入任何事件队列时，引用计数加一。每次尝试垃圾回收事件时，引用计数减一。只有当引用计数降至零时，事件才会被回收。请注意，当事件从队列中提取时引用计数器不会减一，而仅在垃圾回收步骤内部稍后减一。这是因为只要事件正在被处理，就必须视为被引用，而不仅仅是当它位于队列中时。当然，引用计数只应影响动态事件，并且必须以线程安全的方式执行。

> **注意**
> 
> 垃圾回收步骤不等同于事件回收。垃圾回收函数总是会减少动态事件的引用计数器，但仅当计数器达到零时才实际回收事件。

引用计数允许比单纯多播更复杂的事件交换模式。例如，事件的接收者可以选择再次发布接收到的事件，也许不止一次。无论如何，引用计数算法都会在第一个 RTC 步骤结束时正确地使事件免于回收，并且仅当最后一个活动对象完成事件处理时才最终回收该事件。

#### 6.5.5 自动垃圾回收

垃圾回收步骤是由实时框架控制的活动对象生命周期的一部分（图 6.12）。应用程序通常不需要显式回收事件。事实上，某些自动垃圾回收系统（尤其是 Java）甚至不公开用于回收单个对象的公共 API。

然而，实时框架可能决定提供一种显式垃圾回收事件对象的方式，但这始终是为特殊目的而设。例如，事件生产者可能开始构建一个动态事件，但最终决定在不发布或发布事件的情况下退出。在这种情况下，事件生产者必须显式调用垃圾回收器以避免事件泄漏。

> **注意**
> 
> 当在 ISR 内部从“原生”线程安全队列接收事件时，必须显式执行垃圾回收步骤。框架不控制 ISR，因此 ISR 完全负责实现整个事件生命周期，包括垃圾回收步骤。

#### 6.5.6 事件所有权

零拷贝事件传递机制旨在对应用程序级代码保持透明。尽管如此，应用程序必须遵守有关动态事件的某些所有权规则，类似于使用 malloc() 或 C++ 运算符 new 动态分配的对象时所遵循的规则。

![](img/7492738fd56bd2632c3f3134e0cf0873_321_0.png)

图 6.14: 在动态事件生命周期期间转移事件所有权。

图 6.14 说明了事件所有权的概念及所有权转让的可能性。所有动态事件最初都由框架所有。事件生产者只有通过调用 new_() 操作才能获得新事件的所有权。此时，生产者获得所有权，并有权写入事件。事件生产者可以保留事件所需的时间，但最终生产者必须将所有权转移回框架。通常，生产者会发布或发布该事件。作为一种特殊情况，生产者可能决定该事件不合适，在这种情况下，生产者必须显式调用垃圾回收器。在这三种操作之后，生产者将失去事件的所有权，并且不再能访问它。

当框架调用 dispatch(e) 操作时，消费者活动对象获得当前事件 ‘e’ 的所有权。这一次，活动对象仅获得对当前事件的只读权限。消费者活动对象也可以发布或发布该事件任意次数。所有权在整个 RTC 步骤期间持续。但是，当 dispatch() 操作将控制权返回给框架时，所有权结束。活动对象在 RTC 步骤之后无法以任何方式使用该事件。

#### 6.5.7 内存池

原则上，动态引用计数事件可以使用标准 malloc() 和 free() 函数分别分配和释放。然而，如侧边栏“堆问题一大堆”中所述，为频繁分配和回收事件使用标准堆会给任何高性能系统带来太多问题。

## 堆问题一大堆

如果你在嵌入式实时软件行业待了一段时间，你一定学会了要警惕 malloc() 和 free()（或其 C++ 对应物 new 和 delete），因为嵌入式实时系统对堆问题特别无法容忍，其中包括以下陷阱：

- 动态分配和释放内存会随着时间的推移而碎片化堆，以至于程序因无法分配更多 RAM 而崩溃。剩余的堆存储总量可能足够充足，但没有单个块能满足特定的 malloc() 请求。
- 基于堆的内存管理是浪费的。所有堆管理算法都必须为每个分配的块维护某种形式的头部信息。至少，此信息包括块的大小。例如，如果头部导致 4 字节的开销，则 4 字节分配至少需要 8 字节，因此只有 50% 的已分配内存对应用程序可用。由于这些开销和前述的碎片化，确定堆的最小大小很困难。即使你知道堆上同时分配的对象的最坏情况组合（通常你不知道），所需的堆存储也远大于对象大小的简单总和。因此，使堆更可靠的唯一实际方法是将其大幅设得过大。
- malloc() 和 free() 都可能是（并且通常是）非确定性的，这意味着它们可能执行很长（难以量化）的时间，这与实时约束直接冲突。尽管许多 RTOS 具有界定甚至确定性性能的堆管理算法，但它们不一定能高效处理多个小分配。

不幸的是，堆问题的清单并未就此结束。当你在多线程环境中使用堆时，会出现一类新问题。堆成为共享资源，因此会引起与资源共享相关的所有头痛问题，清单继续如下：

- malloc() 和 free() 都可能是（并且通常是）非可重入的；也就是说，它们不能安全地同时从多个执行线程调用。





## 堆问题一大堆—续

可通过在内部使用互斥量保护 malloc()、free()、realloc() 等函数来解决可重入性问题，这样同一时间只允许一个线程访问共享堆。然而，这种方案可能导致线程过度阻塞（尤其是当内存管理具有非确定性时），并显著降低并行性。互斥量也可能受到优先级反转的影响。当然，由互斥量保护的堆管理函数不可用于 ISR，因为 ISR 不能阻塞。

最后，上述所有问题还叠加在与动态内存分配相关的常见陷阱之上。为完整起见，我在此也提及它们。

- 如果销毁了对象的所有指针却未释放它，或者干脆让对象存活远超其有效期，就会造成内存泄漏。如果泄漏的内存足够多，存储分配最终会失败。

- 反之，如果释放了堆对象，但程序其余部分仍认为指向该对象的指针依然有效，则会产生悬空指针。如果通过这样的悬空指针访问已被回收的对象（此时该对象可能已分配给其他人），应用程序可能会崩溃。

与堆相关的大多数问题臭名昭著地难以测试。例如，短时间的测试往往无法发现那种在运行几小时或几周后才导致程序崩溃的存储泄漏。同样，由于非确定性而导致的实时截止期限超时，可能只有在堆达到某种碎片模式时才会出现。这类问题极难重现。

然而，相对于通用的可变块大小堆，存在更简单、性能更高、更安全的选项。一种广为人知的替代方案（通常由 RTOS 支持）是固定块大小堆，也称为内存分区或内存池。与通用堆相比，内存池是实时框架管理动态事件分配的更好选择。

与传统（可变块大小）堆不同，内存池具有保证的容量。它不受碎片化影响，因为所有块的大小完全相同。由于所有块大小相同，每个分配的块都不关联头部，从而降低了每个块的系统开销。此外，通过内存池进行分配可以非常快且完全确定性。这一特点允许内核使用代码临界区（短暂禁用中断）而非互斥量来保护内存池。对于内存池，访问速度非常快，因此只需短暂禁用中断（时间不超过系统中其他临界区），这不会增加中断延迟，并且即使从 ISR 也能访问内存池。

> 注意
> 
> 内存池与其他任何多任务内核对象并无不同。例如，访问信号量也需要短暂关闭中断（毕竟，信号量也是一种共享资源）。QF 实时框架提供了线程安全内存池的原生实现。

内存池最明显的缺点是不支持可变大小的块。因此，块必须被设得足够大，以处理最大可能的分配。如果分配对象（在此例中为事件）的实际大小变化很大，这种策略往往过于浪费。一个良好的折中方案通常是使用不止一个，而是几个不同块大小的内存池。例如，QF 实时框架可以管理多达三个不同块大小的事件池（例如，小、中、大，类似衬衫尺码）。

当使用多个内存池时，每个动态事件对象都必须记住它来自哪个池，以便框架可以将事件回收到同一个池中。QF 实时框架将池 ID 和引用计数合并为 QEvent 结构的一个数据成员“dynamic_”（参见第 4 章中的清单 4.2 和 4.3）。

### 6.6 时间管理

传统 RTOS 中可用的时间管理包括延迟调用任务（sleep()）或在各种内核对象（例如信号量或事件标志）上进行定时阻塞。这些阻塞机制在不允许阻塞的基于主动对象的系统中并不十分有用。相反，为了与主动对象计算模型兼容，时间管理必须基于事件驱动范式，在该范式中，每个有趣的发生都表现为一个事件实例。

### 6.6.1 时间事件

实时框架通过时间事件（通常称为定时器）来管理时间。时间事件是 UML 术语，表示一个时间点。在指定时间，事件发生 [OMG 07]。这些时间事件的基本使用模型如下：主动对象分配一个或多个时间事件对象（为其提供存储）。当主动对象需要安排超时时，它会激活其一个时间事件，以便在未来的某个时间点将自身发布。

图 6.15 显示了 QF 实时框架中的时间事件设施。QTimeEvt 类派生自 QEvent，这意味着时间事件可以在与常规事件完全相同的所有上下文中使用。时间事件可以进一步特化以添加更多信息（事件参数）。

![](img/7492738fd56bd2632c3f3134e0cf0873_325_0.png)

图 6.15: QF 类 QTimeEvt 派生自 QEvent。

时间事件为此目的提供公共操作：postIn() 用于一次性超时，postEvery() 用于周期性超时事件。每个超时请求都关联一个不同的时间事件，因此应用程序可以发出多个并行请求（来自同一或不同的主动对象）。当框架检测到合适的时刻已到时，框架会将请求的时间事件直接发布到接收者的事件队列中（直接事件发布）。接收者随后像处理任何其他事件一样处理该时间事件。

应用程序可以随时使用 disarm() 操作显式解除任何时间事件（周期性或一次性）的武装。解除武装后（无论是显式还是隐式，如一次性时间事件的情况），时间事件可以重新用于一次性或周期性超时。此外，只要时间事件保持武装状态，就可以通过 rearm() 操作使用不同的滴答数重新武装。对于一次性时间事件，重新武装很有用，例如，用于实现需要定期“踢一下”以防止其超时的看门狗定时器。重新武装也可能有助于调整周期性时间事件的相位（通常需要延长或缩短一个周期）。

### 6.6.2 系统时钟滴答

每个实时系统（包括传统阻塞内核）都需要一个称为 *系统时钟滴答* 的周期性时间源。系统时钟滴答通常是一个以预定速率发生的周期性中断，通常在 10Hz 到 100Hz 之间。你可以将系统时钟滴答视为系统的心跳。系统时钟滴答的实际频率取决于应用程序所需的滴答分辨率。滴答速率越快，时间管理所带来的开销就越大。

系统时钟滴答必须调用一个特殊的框架函数，以便框架有机会定期更新武装的时间事件。例如，QF 实时框架在函数 `QF_tick()` 中更新时间事件。

![](img/7492738fd56bd2632c3f3134e0cf0873_326_0.png)

图 6.16: 每个滴答触发一次的周期性时间事件的抖动。

实时框架中时间事件的交付会受到各种延迟的影响，所有实时内核或 RTOS 也是如此 [Labbrosse 02]。图 6.16 以某种夸张的方式展示了以一个滴答间隔编程的周期性时间事件的各种延迟。如图 6.16 中不同的时间间隔所示，时间事件交付始终会受到抖动的影响。随着接收者主动对象优先级的降低，抖动会变得更糟。在负载较重的系统中，抖动甚至可能超过一个时钟滴答周期。8 特别是，仅武装一个滴答的时间事件可能会立即过期，因为系统时钟滴答与主动对象执行是异步的。为了保证至少一个滴答超时，需要将时间事件武装为两个时钟滴答。还要注意，时间事件通常

8 这可能表明系统设计不正确。





不会因事件排队而丢失。这与传统RTOS的时钟滴答形成对比，传统RTOS的时钟滴答在高负载期间可能会丢失。

### 6.7 错误和异常处理

实时框架，如同任何系统级软件一样，必须在框架内部——更重要的是，在基于框架的应用程序中——实施处理错误条件的策略。当然，框架可以使用常规技术，例如从框架API调用返回错误代码、在标准errno设施中设置错误代码，或抛出C++异常。事实上，大多数操作系统和商业RTOS都使用这些方法。

然而，实时框架可以做得更好。由于所有事件驱动系统中都非常典型的控制反转，实时框架控制的应用程序方面比传统操作系统多得多。实时框架处于更有利的位置来监控应用程序，以确保其正确运行，而不是由应用程序检查错误代码或捕获来自框架的异常。换句话说，实时框架可以使用与框架和应用程序之间控制反转一致的错误处理策略。

### 6.7.1 按契约设计

按契约设计（Design by Contract$^9$ DbC）方法由Bertrand Meyer [Meyer 97] 首创，为在实时框架内实施非常健壮的错误处理策略并充分利用控制反转提供了绝佳的方法论。DbC哲学将软件系统视为一组组件，其协作基于精确定义的相互义务规范——即契约。该方法的核心思想是将契约固有地嵌入代码中，并在运行时自动验证。

在C或C++中，DbC（契约）最重要的方面可以通过断言来实现。标准C库宏`assert()`接受一个布尔参数，如果参数计算结果为FALSE，则终止应用程序。实时框架当然可以使用该宏的自定义版本，当断言失败时调用应用程序特定的处理程序函数（参见即将介绍的6.7.3节），但在运行时断言某些条件的一般想法是相同的。

$^9$ Design by Contract是Interactive Software Engineering的注册商标。

内置于实时框架中的断言与控制反转一致，因为通过断言，实时框架可以强制执行软件契约，而无需依赖应用程序检查错误代码或捕获抛出的异常。

关于软件契约（C/C++中的断言）最重要的一点是，它们既不能防止错误，也不能真正处理错误，这与人与人之间的契约不能防止欺诈是一样的。例如，QF实时框架断言已发布的事件信号在预配置范围内。当然，这样的断言既不处理也不能防止应用程序发布超出范围的事件。然而，断言建立了一个契约，明确指出尝试发布超出范围的事件是一个错误。果然，框架会相当粗暴地中止违反此契约的应用程序。乍一看，你可能会觉得这完全是倒退。契约不仅无法防止（更不用说处理）错误，反而通过将每个断言的条件（无论多么无害）都变成致命错误，使事情变得更糟！然而，当你仔细思考时，必须承认发布超出范围的事件并非完全正常。它表明应用程序以某种方式丢失了事件信号的一致性，这是更大问题的确切迹象（也许是构建损坏）。

DbC哲学与流行的防御性编程策略恰恰相反，后者是指一种编程风格，旨在通过接受更广泛的输入或允许不一定与对象状态一致的操作顺序，使操作对错误更具鲁棒性。防御性编程常被宣传为更好的编码风格，但不幸的是，它往往掩盖了bug。再次以同样的例子为例，QF框架可以非常容易地通过忽略超出范围的事件，使`publish()`操作变得更“健壮”。防御性编程不一定比DbC更难实现。相反，防御性编程的问题在于它允许代码“四处游荡”，默默地处理各种无效条件。相比之下，DbC方法代表了这样的观点：程序要么完全控制正在发生的事情，要么就不控制，而断言定义了程序处于控制状态的含义。当这些保障中的任何一个失败时，该方法规定，最好尽快面对问题并将系统置于安全状态（无论这对特定系统意味着什么），而不是让失控的程序继续运行。这种做法对于医疗设备等安全关键型应用尤其可取。

由于其简单性，断言有时被视为过于原始的错误检查机制——也许对于较小的程序来说足够好，但在工业级软件中必须用“真正的”错误处理来替代。这种观点与DbC哲学不一致，后者将契约视为软件设计的组成部分。软件契约体现了重要的设计决策，即将某些条件声明为错误而非异常条件，因此将它们嵌入大规模、关键任务软件中比在快速粗糙的解决方案中更为重要。正如Bertrand Meyer [Meyer 97b]所观察到的：

> “毫不夸张地说，应用基于断言的开发将完全改变你对软件构建的看法……它将错误问题——软件开发者史诗中不为人称道的部分——置于完全不同的视角下。”
> — Bertrand Meyer

### 6.7.2 错误与异常条件

关于DbC哲学需要理解的另一个关键点是，软件契约的目的是检测错误，但*不*处理异常条件。

一个*错误*（也称为*bug*）是指由于设计或实现错误而导致的持久性缺陷（例如，数组索引越界或解引用`NULL`指针）。软件契约（C/C++中的断言）应用于记录此类逻辑上不可能的情况，以发现编程错误。如果“不可能”的事情发生了，显然根本出了问题，你不能再信任该程序了。

与错误相反，*异常条件*是系统生命周期中可能合法出现的特定情况，但相对罕见，且不在软件的主执行路径上。你需要设计和实施处理异常条件的恢复策略。

错误和*异常条件*之间的区别很重要，因为错误需要与处理异常条件完全相反的编程策略。处理错误的首要任务是尽早检测它们。任何将bug作为异常条件来处理的尝试都只会增加失控程序造成损害的风险。它还倾向于给代码引入巨大的复杂性，仅仅是掩盖bug。在最坏的情况下，试图“处理”bug会引入新的bug。

断言一个常被忽视的巨大优势是，它们通过将许多情况标记为错误（你不需要处理）而非异常条件（你需要处理），从而大大简化了软件。通常，当应用程序代码不需要检查和处理框架返回的错误代码，而是可以依赖断言强制执行的框架策略时，代码会简单得多（参见6.1.6节）。

断言可以成为现代静态源代码分析工具测试代码正确性的重要信息来源。

### 6.7.3 C和C++中的可自定义断言

清单6.1展示了简单、可自定义、适合嵌入式系统的断言，我认为这些断言足以应对各种项目（无论是嵌入式还是其他）。这些简单的断言在所有QP组件中都被一致使用，例如QF实时框架和QP事件处理器。

清单6.1中所示的qassert.h头文件与标准<assert.h>头文件类似，但有以下不同：(1) qassert.h允许自定义错误响应，(2) 它通过避免多个文件名字符串的副本来节省内存，(3) 它提供了用于测试和记录前置条件（Q_REQUIRE）、后置条件（Q_ENSURE）和不变式（Q_INVARIANT）的其他宏。后三个宏的名称直接借用自Eiffel，这是一种原生支持DbC的编程语言。

```
Listing 6.1 The qassert.h header file

(1) #ifdef Q_NASSERT /* Q_NASSERT defined-assertion checking disabled */
    #define Q_DEFINE_THIS_FILE
    #define Q_DEFINE_THIS_MODULE(name)
    #define Q_ASSERT(test_) ((void)0)
    #define Q_ALLEGE(test_) ((void)test_)
    #define Q_ERROR() ((void)0)
    #else /* Q_NASSERT not defined-assertion checking enabled */
    /* callback invoked in case the condition passed to assertion fails */
    #ifdef __cplusplus
    extern "C"
    #endif
(2) void Q_onAssert(char const Q_ROM * const Q_ROM_VAR file, int line);
```





```
(3) #define Q_DEFINE_THIS_FILE\
static char const Q_ROM Q_ROM_VAR l_this_file[] = __FILE__;
(4) #define Q_DEFINE_THIS_MODULE(name_) \
static char const Q_ROM Q_ROM_VAR l_this_file[] = name_;
(5) #define Q_ASSERT(test_) \
if (test_) { \
} else { \
Q_onAssert(l_this_file, __LINE__); \
}
/* general purpose assertion */
(6) #define Q_ALLEGE(test_) Q_ASSERT(test_)
/* general purpose assertion that ALWAYS evaluates the test_argument */
(7) #define Q_ERROR() \
(Q_onAssert(l_this_file, __LINE__))
/* Assertion that always fails */
#endif
(8) #define Q_REQUIRE(test_) Q_ASSERT(test_)
/* assertion that checks for a precondition */
(9) #define Q_ENSURE(test_) Q_ASSERT(test_)
/* assertion that checks for a postcondition */
(10) #define Q_INVARIANT(test_) Q_ASSERT(test_)
/* assertion that checks for an invariant */
(11) #define Q_ASSERT_COMPILE(test_) \
extern char Q_assert_compile (test_)
#endif
```

- (1) 定义宏 Q_NASSERT 将禁用断言。禁用后，所有断言宏都将展开为不生成任何代码的空语句。

- (2) 此行中声明的函数 Q_onAssert() 在每次断言失败时被调用。此函数特定于应用程序，你需要在程序的某个位置定义它。在嵌入式系统中，Q_onAssert() 通常首先禁用中断以独占 CPU，然后可能尝试将系统置于安全故障状态，并最终触发系统复位。如果可能，该函数还应从原因留下“面包屑”痕迹，例如将文件名和行号存储在非易失性内存中。此外，Q_onAssert() 是在开发和调试期间设置断点的理想位置。

**注意**

Q_onAssert() 签名中使用的宏 Q_ROM 和 Q_ROM_VAR 在第 4 章的清单 4.14 中有说明。

- (3) 宏 Q_DEFINE_THIS_FILE 定义一个静态常量字符串 l_this_file[]，作为标准宏 __FILE__ 提供的源文件名。你需要在每个 .C 或 .CPP 文件的顶部放置 Q_DEFINE_THIS_FILE 宏。

与标准 assert() 相比，清单 6.1 中定义的断言宏通过使用 l_this_file[] 字符串作为 Q_onAssert() 的第一个参数，而不是标准预处理器宏 __FILE__，来节省内存（通常是 ROM）。这避免了每次使用 assert() 宏时 __FILE__ 字符串的多个副本的泛滥（参见 [Maguire 93]）。

- (4) 此宏 Q_DEFINE_THIS_MODULE() 定义一个静态常量字符串 l_this_file[]，作为参数中提供的字符串。此宏提供 Q_DEFINE_THIS_FILE 的替代方案（因此你二选一即可）。__FILE__ 宏通常会展开为翻译单元的完整路径名，这可能太长，不适合记录。

- (5) 宏 Q_ASSERT() 定义一个通用断言。if 语句中的空块可能看起来奇怪，但你需要同时使用 if 和 else 语句，以防止意外的悬空 if 问题。

- (6) 当通过定义 Q_NASSERT 禁用断言时，断言宏不会生成任何代码；特别是，它们不会测试作为参数传递的表达式，因此你应小心避免在断言中测试的表达式内部包含任何对正常程序运行所需的副作用。宏 Q_ALLEGE() 是一个显著的例外。此断言宏始终测试条件，尽管在禁用断言时它不会调用 Q_onAssert() 回调函数。Q_ALLEGE() 在避免测试副作用需要在堆栈上引入临时变量的情况下很有用——这是你在嵌入式系统中通常希望尽量减少的事情。

- (7) 宏 Q_ERROR() 始终失败。使用此宏等同于 Q_ASSERT(0)，但描述性更强。

- (8-10) 宏 Q_REQUIRE()、Q_ENSURE() 和 Q_INVARIANT() 分别用于验证前置条件、后置条件和不变式。它们都映射到 Q_ASSERT()。不同的名称仅用于更好地记录合同的特定意图。

- (11) 宏 Q_ASSERT_COMPILE() 在编译时验证合同。该宏利用 C 中数组维度不能为零的事实。请注意，该宏实际上不分配任何存储，因此使用它没有任何代价（参见 [Murphy 01]）。

### 6.7.4 基于状态的异常条件处理

异常条件是系统生命周期中需要特殊行为的特定情况。在状态驱动的活动对象中，行为变化对应状态变化（状态转换）。因此，在活动对象系统中，相关的状态机是处理所有条件（包括异常条件）最自然的方式。

使用状态层次结构可以非常有助于将“异常”行为与“正常”行为分开。这种基于状态的异常处理通常是终极钩子和提醒状态模式（第 5 章）的组合，其工作原理如下：一个公共超态定义到状态机“异常”部分的高级转换。该超态的子状态机实现“正常”行为。每当子状态机中的操作遇到异常条件时，它会向自身发布一个提醒事件，以触发高级转换来处理异常。在高级转换时执行的退出操作会清理当前上下文并干净地进入“异常”上下文。

基于状态的异常处理为底层编程语言的内置异常处理机制提供了一种安全且与语言无关的替代方案。如第 3 章第 3.7.2 节所述，在 C++ 中抛出和捕获异常在任何状态机实现中都是有风险的，因为这与状态机的基本 RTC 语义冲突。传播抛出异常所固有的栈展开在事件驱动系统中也比传统顺序代码不那么重要，因为事件驱动系统较少依赖栈，而更多依赖于在静态数据中存储状态信息。正如 Tom Cargill 在开创性论文 *异常处理：一种虚假的安全感* [Cargill 94] 中所指出的：

> "出人意料地，编写异常代码的难点不在于显式的抛出和捕获。使用异常的真正难点在于编写所有中间代码，使得任意异常可以从其抛出点传播到其处理程序，安全到达且在途中不损坏程序的其他部分。"
> 
> —Tom Cargill

如果可能，请考虑从事件驱动软件中省略 C++ 抛出和捕获异常处理。如果无法避免，请确保在异常造成任何损害之前捕获所有异常。

### 6.7.5 带断言发布

标准做法是在开发和测试期间使用断言，但在最终产品中禁用它们。关于此问题的常被引用的观点来自 C.A.R. Hoare，他认为在最终产品中禁用断言就像在练习时使用救生圈，但在真正的事情上却不再使用它。

是否带断言发布实际上归结为两个问题。首先是断言为代码增加的开销。显然，如果开销太大，你别无选择。但这时你必须问自己如何构建和测试应用程序。将断言视为软件的组成部分，并充分调整硬件以容纳它们，要好得多。随着计算机硬件价格迅速下降而性能提升，用一小部分原始 CPU 算力和一些额外代码内存来换取更好的系统完整性，这显然是合理的。在实践中，断言通常通过消除大量试图掩盖错误的“错误处理”代码而为自身买单。

另一个问题是当断言在现场触发时的正确系统响应。这种响应必须经过精心设计，安全关键系统可能需要一些冗余和恢复策略。对于许多不太关键的应用程序，简单的系统重置从用户角度来看是最不不便的操作——当然比锁定应用程序并拒绝服务要不便得多。你还应尽量留下一些关于出了什么问题的“面包屑”信息。为此，断言为调试和最终修复问题的根本原因提供了绝佳的起点。





### 6.7.6 断言保证事件传递

Traditional sequential systems communicate predominantly by means of synchronous function calls. When module A wants to communicate with module B, module A calls a function in B. The communication is implicitly assumed to be reliable; that is, the programmer takes for granted that the function call mechanism will work, that the parameters will be passed to the callee, and that the return value will be delivered to the caller. The programmer does not conceive of any recovery strategy to handle a failure in the function call mechanism itself. But in fact, any function call can fail due to insufficient stack space. Consequently, the reliability of synchronous communication is in fact predicated on the implicit assumption of adequate stack resource.

Event-driven systems communicate predominantly by asynchronous event exchange. When active object A wants to communicate with active object B, object A allocates an event and posts it to the event queue of object B. The programmer should be able to take for granted that the event delivery mechanism will work, that the event will be available, and that the event queue will accept the event. However, in fact, asynchronous communication can fail due to event pool depletion or insufficient queue depth. Consequently, the reliability of asynchronous communication is in fact predicated on the assumption of adequate event pool size and event queue depth. If those two resources are sized properly, the asynchronous event posting in the same address space should be as reliable as a synchronous function call.

> NOTE
> 
> At this point, I limit the discussion to nondistributed systems executing in a single address space. Distributed systems connected with unreliable communication media pose quite different challenges. In this case neither synchronous communications such as remote procedure call (RPC) nor asynchronous communications via message passing can make strong guarantees.

I hope that this argument helps you realize that event pools and event queues should be treated on equal footing as the execution stacks in that depletion of any of these resources represents an error. In fact, event pools and queues fulfill in event-driven systems many responsibilities of the execution stacks in traditional multitasking systems. For example, parameters passed inside events play the same role as the parameters of function calls passed on the call stacks. Consequently, event-driven systems use less stack space than sequential systems but instead require event queues and event pools.

A real-time framework can use assertions to detect event pool and event queue overruns, in the same way that many commercial RTOSs detect stack overflows. For example, the QF real-time framework asserts internally that a requested dynamic event can always be allocated from one of the event pools. Similarly, the QF framework asserts that an event queue can always accept a posted event. It's up to the application implementer to adequately size all event pools and event queues in the system in the same exact way as it is the implementer's responsibility to adequately size the execution stacks for a multitasking kernel.

> NOTE
> 
> Standard message queues available in traditional RTOSs allow many creative ways of circumventing the event delivery guarantee. For example, message queues allow losing events when the queue is full or blocking until the queue can accept the event. The QF real-time framework does not use these mechanisms. QF simply asserts that an event queue accepts every event without blocking.

### 6.8 Framework-Based Software Tracing

A running application built of active objects is a highly structured affair where all important system interactions funnel through the real-time framework and the event processor executing the state machines. This arrangement offers a unique opportunity for applying *software-tracing* techniques. In a nutshell, software tracing is similar to peppering the code with `printf()` statements, which is called *instrumenting the code*, to log interesting discrete events for subsequent retrieval from the target system and analysis. Of course, a good software-tracing instrumentation can be much less intrusive and more powerful than the primitive `printf()`.

By instrumenting just the real-time framework code you can gain an unprecedented wealth of information about the running system, far more detailed and comprehensive than any traditional RTOS can provide. (This is, of course, yet another benefit of control inversion.) The software trace data from the framework alone allows you to produce complete, time-stamped sequence diagrams and detailed state machine activity for all active objects in the system. This ability can form the foundation of the whole testing strategy for your application. In addition, individual active objects are natural entities for unit testing, which you can perform simply by injecting events into the active objects and collecting the trace data. Software tracing at the framework level makes all this comprehensive information available to you, even with no instrumentation added to the application-level code.

Most commercial real-time frameworks routinely use software tracing to provide visualization and animation of the state machines in the system. The QF real-time framework is also instrumented, and the software trace data can be extracted by means of the QS (Q-SPY) component, described in Chapter 11.

### 6.9 Summary

Event-driven programming requires a paradigm shift compared to traditional sequential programming. This paradigm shift leads to inversion of control between the event-driven application and the infrastructure on which it is based. The event-driven infrastructure can be generic and typically takes the form of a real-time framework. Using such a framework to implement your event-driven applications can spare you reinventing the wheel for each system you implement.

A real-time framework can employ a number of various CPU management policies, so it is important to understand the basic real-time concepts, starting from simple foreground/background systems through cooperative multitasking to fully preemptive multitasking. Traditionally, these execution models have been used with the *blocking* paradigm. *Blocking* means that the program frequently waits for events, either hanging in tight polling loops or getting efficiently blocked by a multitasking kernel. The blocking model is not compatible with the event-driven paradigm, but it can be adapted. The general strategy is to centralize and encapsulate all the blocking code inside the event-driven infrastructure (the framework) so that the application code never blocks.

The active object computing model combines multiple traditional event loops with a multitasking environment. In this model, applications are divided into multiple autonomous active objects, each encapsulating an execution thread (event loop), an event queue, and a state machine. Active objects communicate with one another asynchronously by posting events to each other's event queues. Within an active object, events are always processed in run-to-completion (RTC) fashion while a real-time framework handles all the details of thread-safe event exchange and queuing.

The active object computing model can work with a traditional preemptive RTOS, with just a basic cooperative vanilla kernel, or with the super-simple, preemptive, RTC kernel. In all these configurations, the active object model can take full advantage of the underlying CPU management policy, achieving optimal responsiveness and CPU utilization. As long as active objects are strictly encapsulated (i.e., they don't share resources), they can be programmed internally without concern for multitasking. In particular, the application programmer does not need to use or understand semaphores, mutexes, monitors, or other such troublesome mechanisms.

Most real-time frameworks support the simple direct event posting, and some frameworks also support the more sophisticated publish-subscribe event delivery mechanism. Direct event posting is a “push-style” communication in which the recipient active object gets unsolicited events, whether it wants them or not. Publish-subscribe is a “pull-style” communication in which active objects subscribe to event signals by the framework and then the framework delivers only the solicited events to the active objects. Publish-subscribe promotes loose coupling between event producers and event consumers.

Perhaps the biggest responsibility of a real-time framework is to guarantee thread-safe RTC event processing within active objects. This includes event management policies so that the current event is not corrupted over the entire RTC step. A simple but horrendously expensive method to protect events from corruption is to copy entire events into and out of event queues. A far more efficient way is for a framework to implement a zero-copy event delivery. Zero-copy really means that the framework controls thread-safe sharing of event memory, which at the application level is indistinguishable from true event copying. A real-time framework can do it because the framework actually controls the whole life cycle of events as well as active objects.

A real-time framework manages time through time events, also known as timers. Time events are time-delayed requests for posting events. The framework can handle many such requests in parallel. The framework uses the system clock tick to periodically gain control to manage the time events. The resolution of time events is one system clock tick, but it does not mean that the accuracy is also one clock tick due to various delays that cause jitter.

A real-time framework can use the traditional error-handling policies such as returning error-codes from framework API calls. However, a real-time framework can also use error management that takes advantage of the inversion of control between the framework and the application. Such techniques are based on assertions, or more


通常基于契约设计（Design by Contract (DbC)）方法论。框架可以使用断言来持续监控应用程序。其中，框架可以强制保证事件交付，这极大地简化了事件驱动应用程序设计。

最后，实时框架可以使用软件跟踪技术，提供比任何传统RTOS更详细、更全面的运行中应用程序信息。框架的软件跟踪插装可以构成主动对象系统测试和调试策略的骨干。

# 实时框架实现

> 让我们改变构建程序的传统态度。与其想象我们的主要任务是指示计算机该做什么，不如专注于向人类解释我们希望计算机做什么。
> — 唐纳德·E·克努斯

在本章中，我将描述名为QF的轻量级实时框架的实现。如图7.1所示，QF是QP事件驱动平台的核心组件，该平台还包括QEP分层事件处理器（本书第一部分中有描述）以及抢占式运行至完成（RTC）内核（QK）和软件跟踪插装（QS）。

![](img/7492738fd56bd2632c3f3134e0cf0873_340_0.png)

图7.1：QP组件（灰色）及其与目标硬件、板级支持包（BSP）和应用程序的关系。

本章的重点是通用的、与平台无关的QF源代码。我将第8章完全用于描述依赖于特定处理器、编译器和操作系统/RTOS的平台特定代码（包括在没有RTOS的情况下使用QF的情况）。

我以自顶向下的方式描述QF，首先概述QF的特性，然后介绍框架结构，包括逻辑结构（划分为类）和物理结构（划分为文件）。在本章的其余大部分内容中，我将解释QF服务的实现。像往常一样，我主要参考C源代码（位于随附代码中的<qp>\<qpc\>目录）。只有当与C的差异变得重要时，我才会提及C++版本（位于<qp>\<qpcpp\>目录）。

### 7.1 QF实时框架的关键特性

QF是一种专为实时嵌入式系统（RTES）领域设计的通用、可移植、可扩展、轻量级实时框架。QF可以管理多达63个并发执行的主动对象1，这些对象是封装的任务（每个都包含一个状态机和一个事件队列），它们通过发送和接收事件异步地相互通信。

1 这并不意味着您的应用程序仅限于63个状态机。每个主动对象可以管理无限数量的有状态组件，如第5章中“正交组件”状态模式所述。

“嵌入式”设计思维意味着QF在时间和空间上都高效。此外，QF仅使用确定性算法，因此您始终可以确定任何给定QF服务的执行时间上限、最大中断禁用时间和所需堆栈空间。QF也不调用任何外部代码，甚至不调用标准C或C++库。特别是，QF不使用标准堆（malloc()或C++运算符new）。相反，框架将任何框架派生对象的实例化以及使用运行所需内存初始化框架的工作留给客户端。所有这些内存在硬实时应用程序中都可以静态分配，但在其他类型的应用程序中，您也可以使用标准堆或任何内存分配机制的组合。

### 7.1.1 源代码

本书配套网站www.quantum-leaps.com/psicc2/包含所有QP组件（包括QF）的完整源代码。我希望您会发现源代码非常整洁且一致。该代码严格遵循记录在www.quantum-leaps.com/doc/AN_QP_Coding_Standard.pdf中的编码标准。

所有QP源代码都是“无lint”的。符合性已使用Gimpel Software（www.gimpel.com）的PC-lint/FlexLint静态分析工具进行检查。QP分发包包括<qp>/<qp>ports\lint\子目录，其中包含用于使用PC-lint编译所有QP组件的批处理脚本make.bat。

QP源代码还符合98%的机动车工业软件可靠性协会（MISRA）车载软件中C语言使用准则（MISRA 98）。MISRA制定这些标准是为了提高关键汽车系统中C程序的可靠性和可预测性。有关此标准的完整详细信息可直接从MISRA网站www.misra.org.uk获取。用于分析QP代码的PC-lint配置包括MISRA规则检查器。

最后，最重要的是，我认为仅仅提供源代码是不够的。要对事件驱动编程建立真正的信心，您需要了解实时框架最终是如何实现的，以及不同的部分是如何组合在一起的。本书，尤其是本章，提供了此类信息。

### 7.1.2 可移植性

所有QP源代码均采用可移植的ANSI-C编写，或者在QF/C++的情况下采用嵌入式C++子集²，所有处理器特定、编译器特定或操作系统特定的代码都抽象到明确定义的平台抽象层（PAL）中。

² 嵌入式C++子集在线定义于www.caravan.net/ec2plus/。

在最简单的独立配置中，QF在“裸机”目标CPU上运行，完全取代传统RTOS。如图7.1所示，QP事件驱动平台包括简单的非抢占式“香草”调度器以及完全抢占式内核QK。迄今为止，独立QF配置已移植到10多种不同的CPU架构，从8位（例如，8051、PIC、AVR、68H(S)08）到16位（例如，MSP430、M16C、x86实模式），再到32位架构（例如，传统ARM、ARM Cortex-M3、Cold Fire、Altera Nios II、x86）。

QF框架还可以与传统OS/RTOS一起工作，以利用现有的设备驱动程序、通信协议栈、中间件或任何需要传统“阻塞”内核的旧代码。迄今为止，QF已移植到六种主要操作系统和RTOS，包括Linux（POSIX）和Win32。

如您在本章中将看到的，高可移植性是编写像QF这样广泛可用的实时框架的主要挑战。显然，开发一个能够正确捕获所有可能平台差异的高效PAL需要多次迭代，并且实际上需要将框架移植到多个CPU、操作系统和编译器。（我将在第8章中描述QF框架的移植。）www.quantum-leaps.com网站包含不断增长的QF移植、示例和文档数量。

### 7.1.3 可扩展性

QP事件驱动平台的所有组件，尤其是QF实时框架，均针对可扩展性进行设计，以便您的最终应用程序映像仅包含您实际使用的服务。QF设计为以细粒度对象库的形式部署，您可以将其静态链接到应用程序中。此策略将责任放在链接器上，以便在链接时自动消除任何未使用的代码，而不是在编译时给应用程序员带来为每个应用程序配置QF代码的负担。

如图7.2所示，最小的QP/C或QP/C++系统需要大约8KB的代码空间（ROM）和约1KB的数据空间（RAM），以留出足够的空间来容纳有意义的应用程序代码和数据。此代码大小对应于典型小型精简RTOS应用程序的占用空间，只不过RTOS方法通常需要更多的RAM用于堆栈。

**注意**

典型的独立QP配置（包含QEP、QF以及“香草”调度器或QK抢占式内核，并启用所有主要功能）大约需要2-4KB的代码。显然，您需要为自己的应用程序代码和数据预算额外的ROM和RAM。图7.2显示了应用程序占用空间。




![](img/7492738fd56bd2632c3f3134e0cf0873_344_0.png)

**图 7.2:** QP、QP-nano 和其他 RTOS/OS 的 RAM/ROM 占用情况。该图显示的是整个系统的近似大小，而不仅仅是 RTOS/OS 的占用情况。请注意对数坐标轴。

然而，事件驱动方法可以进一步缩小规模，远超任何传统 RTOS 的能力范围。为了应对更小的系统，一个名为 QP-nano 的精简 QP 版本实现了 QP/C 或 QP/C++ 提供的功能子集。QP-nano 专门设计用于在低端 8 位和 16 位嵌入式 MCU 上实现带有层次状态机的主动对象计算。如图 7.2 所示，一个有意义的 QP-nano 应用程序大约从 100 字节 RAM 和 2KB ROM 开始。我在第 11 章中描述 QP-nano。

在复杂度谱的另一端，QP 应用程序也可以扩展到非常大的系统，拥有 GB 级别的 RAM 和多个或多核 CPU。大型应用程序（如各种服务器）通常需要管理大量有状态的组件，因此每个组件的效率变得至关重要。事实证明，轻量级、事件驱动、基于状态机的方法可以轻松扩展，并相较于传统的每组件一个线程范式提供许多优势。

#### 7.1.4 对现代状态机的支持

如图 7.1 所示，QF 实时框架设计为与 QEP 层次事件处理器（第 4 章）紧密协作。这两个组件相辅相成：QEP 提供符合 UML 标准的状态机实现，而 QF 提供并发执行此类状态机的基础设施。

然而，QF 的设计留出了很大的灵活性。您可以将主动对象派生的基类配置为 QHsm 层次状态机（第 4 章的第 4.5 节）、更简单的 QFsm 非层次状态机（第 3 章的第 3.6 节），甚至是 QEP 事件处理器中未定义的您自己的基类。后一种选项允许您将 QF 与您自己的事件处理器一起使用。

#### 7.1.5 直接事件发布与发布-订阅事件投递

QF 实时框架支持带有先进先出（FIFO）和后进先出（LIFO）策略向特定主动对象直接发布事件。QF 还支持更高级的发布-订阅事件投递机制，如第 6 章的第 6.4 节所述。这两种机制可以在单个应用程序中共存。

#### 7.1.6 零拷贝事件内存管理

QF 实时框架提供的最有价值的功能或许就是高效的“零拷贝”事件内存管理，如第 6 章的第 6.5 节所述。QF 支持基于引用计数算法的事件多播、事件的自动垃圾回收、高效的静态事件、“零拷贝”事件延迟，以及最多三个具有不同块大小的事件池，以实现最佳内存利用率。

#### 7.1.7 不限数量的定时事件

QF 可以管理不限数量的定时事件（计时器）。QF 定时事件可通过结构派生（C++ 中的继承）进行扩展。每个定时事件都可以配置为一次性或周期性超时生成器。只有激活（armed）的定时事件才会消耗 CPU 周期。

#### 7.1.8 原生事件队列

QF 提供两个版本的原生事件队列。第一个版本针对主动对象进行了优化，并包含一个可移植性层，用于适配阻塞内核、简单的协作式“香草”内核（第 6.3.7 节）或 QK 抢占式内核（第 6 章的第 6.3.8 节）。第二个原生队列版本是一个简单的“线程安全”队列，不支持阻塞，专为向中断发送事件以及存储延迟事件而设计。两种原生 QF 事件队列类型都是轻量级、高效、确定性且线程安全的。它们针对仅传递事件指针进行了优化，可能比典型 RTOS 中提供的功能齐全的消息队列更小、更快。

#### 7.1.9 原生内存池

QF 提供一个快速、确定性且线程安全的内存池。在内部，QF 使用内存池作为事件池来管理动态事件，但您也可以使用内存池为应用程序中的任何其他对象分配内存。

#### 7.1.10 内置“香草”调度器

QF 实时框架包含一个可移植的协作式“香草”内核，如第 6 章的第 6.3.7 节所述。第 8 章介绍了 QF 移植到“香草”内核的内容。

#### 7.1.11 与 QK 抢占式内核的紧密集成

QF 实时框架还可以与确定性、抢占式、非阻塞的 QK 内核协同工作。如第 6 章的第 6.3.8 节所述，像 QK 这样的运行至完成（run-to-completion）内核，以传统阻塞内核/RTOS 成本的一小部分，为事件驱动系统提供抢占式多任务处理，大幅降低 CPU 和栈使用量。我在第 10 章中描述 QK 实现。

#### 7.1.12 低功耗架构

大多数现代嵌入式微控制器（MCU）提供多种低功耗睡眠模式，旨在通过对 CPU 和各种外设进行时钟门控来节省电力。睡眠模式在软件控制下进入，并在发生外部中断时退出。

事件驱动范式特别适合利用这些省电功能，因为每个事件驱动系统都可以轻松检测系统没有更多事件可处理的情况，即*空闲条件*（第 6.3.7 节）。在两种独立的 QF 配置中（无论是使用协作式“香草”内核还是 QK 抢占式内核），QF 框架都提供用于处理空闲条件的回调函数。这些回调函数经过精心设计，可以安全地将 MCU 置于低功耗睡眠模式，且不会与活动中断产生竞争条件。

#### 7.1.13 基于断言的错误处理

QF 实时框架始终采用第 6 章第 6.7 节中描述的按契约设计（DbC）理念。QF 通过框架内置的断言不断监控应用程序。其中，QF 使用断言来强制执行事件投递保证，这极大地简化了事件驱动应用程序的设计。

#### 7.1.14 内置软件跟踪插桩

如第 6 章第 6.8 节所述，实时框架可以使用软件跟踪技术，提供比任何传统 RTOS 更全面、更详细的运行中应用程序信息。QF 代码包含软件跟踪插桩，因此可以提供前所未有的系统可见性。名义上，插桩处于非活动状态，这意味着它不会增加任何代码大小或运行时开销。但是，通过定义宏 `Q_SPY`，您可以激活插桩。我将第 11 章全部用于软件跟踪。

> **注意**
>
> QF 代码使用 QS（Q-Spy）宏进行插桩，以便从主动对象执行生成软件跟踪输出。但是，插桩默认处于禁用状态，为了更清晰起见，本章讨论的清单中不会显示它。有关 QS 软件跟踪实现的更多信息，请参阅第 11 章。

### 7.2 QF 结构

图 7.3 显示了主要的 QF 类及其与应用程序级代码（例如第 1 章中的“Fly 'n' Shoot”游戏示例）的关系。与所有实时框架一样，QF 提供了用于派生主动对象类的中心基类 QActive。QActive 类是抽象的，这意味着它不打算直接实例化，而仅用于派生具体的主动对象类，例如图 7.3 中所示的 Ship、Missile 和 Tunnel。

![](img/7492738fd56bd2632c3f3134e0cf0873_348_0.png)

图 7.3：QEP 事件处理器、QF 实时框架和“Fly 'n' Shoot”应用程序。

具体类是面向对象编程（OOP）术语，指没有抽象操作或受保护构造函数的类。具体类可以实例化，而抽象类则不能。





默认情况下，QActive 类派生自 QEP 事件处理器（第 4 章）中定义的 QHsm 分层状态机类。这意味着，通过继承，活动对象是 HSM 并继承 init() 和 dispatch() 状态机接口。QActive 还包含一个执行线程和一个事件队列，它们可以是原生 QF 类，也可能来自底层 RTOS。

QF 使用与 QEP 事件处理器相同的 QEvent 类来表示事件。此外，该框架提供时间事件类 QTimeEvt，应用程序可使用它发出超时请求。

QF 还为应用程序提供多种服务，这些服务未在图 7.3 的类图中显示。这些额外的 QF 服务包括生成新的动态事件（Q_NEW()）、发布事件（QF_publish()）、原生 QF 事件队列类（QEQueue）、原生 QF 内存池类（QMPool）以及内置的协作式“vanilla”内核（参见第 6 章，第 6.3.7 节）。

#### 7.2.1 QF 源代码组织

清单 7.1 显示了构成 C 语言版 QF 实时框架的平台无关目录和文件。C++ 版本的结构几乎相同，只是实现文件的扩展名为 .cpp。

```
Listing 7.1 Platform-independent QF source code organization

qpc\ - QP/C root directory (qpcpp for QP/C++)
+--doxygen\ - QP/C documentation generated with Doxygen
| +--html\ - "QP/C Reference Manual" in HTML format
| | +--index.html - The starting HTML page for the "QP/C Reference Manual"
| | +-- . . .
| +--Doxyfile - Doxygen configuration file to generate the Manual
| +--qpc.chm - "QP/C Reference Manual" in CHM Help format
| +--qpc_rev.h - QP/C revision history
+--include\ - QP platform-independent header files
| +--qf.h - QF platform-independent interface
| +--qequeue.h - QF native event queue facility
| +--qmpool.h - QF native memory pool facility
| +--qpset.h - QF native priority set facility
| +--qvanilla.h - QF native "vanilla" cooperative kernel interface
+--qf\ - QF real-time framework
| +--source\ - QF platform-independent source code (*.C files)
| | +--qf_pkg.h - internal, interface for the QF implementation
| | +--qa_defer.c - definition of QActive_defer() / QActive_recall()
| | +--qa_ctor.c - definition of QActive_ctor()
| | +--qa_fifo.c - definition of QActive_postFIFO()
| | +--qa_fifo_.c - definition of QActive_postFIFO_()
| | +--qa_get.c - definition of QActive_get_()
| | +--qa_lifo.c - definition of QActive_postLIFO()
| | +--qa_lifo_.c - definition of QActive_postLIFO_()
| | +--qa_sub.c - definition of QActive_subscribe()
| | +--qa_subc.c - definition of QActive_unsubscribe()
| | +--qa_suba.c - definition of QActive_unsubscribeAll()
| | +--qeq_fifo.c - definition of QEQueue_postFIFO()
| | +--qeq_get.c - definition of QEQueue_get()
| | +--qeq_init.c - definition of QEQueue_init()
| | +--qeq_lifo.c - definition of QEQueue_postLIFO()
| | +--qf_act.c - definition of QF_active[]
| | +--qf_gc.c - definition of QF_gc_()
| | +--qf_log2.c - definition of QF_log2lkup[]
| | +--qf_new.c - definition of QF_new_()
| | +--qf_pool.c - definition of QF_poolInit()
| | +--qf_psini.c - definition of QF_psInit()
| | +--qf_pubp.c - definition of QF_publish()
| | +--qf_pwr2.c - definition of QF_pwr2lkup[]
| | +--qf_tick.c - definition of QF_tick()
| | +--qmp_get.c - definition of QMPool_get()
| | +--qmp_init.c - definition of QMPool_init()
| | +--qmp_put.c - definition of QMPool_put()
| | +--qte_arm.c - definition of QTimeEvt_arm()
| | +--qte_ctor.c - definition of QTimeEvt_ctor()
| | +--qte_darm.c - definition of QTimeEvt_disarm()
| | +--qte_rearm.c - definition of QTimeEvt_rearm()
| | +--qvanilla.c - "vanilla" cooperative kernel implementation
| +--lint\ - QF options for lint
| | +--opt_qf.lnt - PC-lint options for linting QF
| +--ports\ - Platform-specific QF ports
| +-- ...
| +--examples\ - Platform-specific QF examples
| +-- ...
```

QF 源文件通常每个文件只包含一个函数或一个数据结构定义。这种设计旨在将 QF 作为一种细粒度库进行部署，你可以将其静态链接到应用程序中。*细粒度*意味着 QF 库由多个小型、松散耦合的模块（目标文件）组成，而不是一个包含所有功能的单一模块。例如，单独的模块 `qa_lifo.c` 实现了 `QActive_postLIFO()` 函数；因此，如果你的应用程序从不调用此函数，链接器将不会拉入 `qa_lifo.obj` 模块。这种策略将负担放在链接器上，由其在链接时自动消除任何未使用的代码（“重活”），而不是由应用程序员在编译时为每个应用程序配置 QF 代码。

### 7.3 QF 中的关键段

QF 与其他任何系统级软件一样，必须保护某些指令序列免受抢占，以保证线程安全操作。必须以不可分割方式执行的代码段称为*关键段*。

在嵌入式系统环境中，QF 使用最简单、最高效的方式来保护代码段免受干扰，即在进入关键段时锁定中断，在退出关键段时解锁中断。在不允许锁定中断的系统中，QF 可以采用底层操作系统支持的其他机制，例如互斥量。

> 注意
> 在关键段中花费的最长时间直接影响系统对外部事件的响应速度（中断延迟）。所有 QF 关键段都经过精心设计，尽可能缩短，其数量级与任何商业 RTOS 中的关键段相同。当然，关键段的长度取决于处理器架构和编译器生成的代码质量。

为了隐藏特定处理器、编译器和操作系统可用的实际关键段实现方法，QF 平台抽象层包含两个宏 `QF_INT_LOCK()` 和 `QF_INT_UNLOCK()`，分别用于锁定和解锁中断。

### 7.3.1 保存和恢复中断状态

最通用的关键段实现涉及在进入关键段之前保存中断状态，并在退出关键段时恢复该状态。清单 7.2 说明了这种关键段类型的用法。

```
Listing 7.2 Example of the “saving and restoring interrupt status” policy

{
  unsigned int lock_key;
  ...
  lock_key = get_int_status();
  int_lock();
  ...
  /* critical section of code */
  ...
  set_int_status(lock_key);
  ...
}
```

- (1) 临时变量 `lock_key` 在关键段期间保存中断状态。
- (2) 在进入关键段之前，从 CPU 获取当前中断状态并将其保存在 `lock_key` 变量中。当然，你的系统中获取中断状态的实际函数名称可能不同。该函数实际上可能是一个宏或内联汇编语句。
- (3) 使用编译器提供的机制锁定中断。
- (4) 这段代码以不可分割的方式执行，因为它不能被中断。
- (5) 从 `lock_key` 变量恢复原始中断状态。仅当步骤 2 中中断处于解锁状态时，此步骤才会解锁中断。否则，中断保持锁定状态。

清单 7.3 显示了“保存和恢复中断状态”策略的示例。

```
Listing 7.3 QF macro definitions for the “saving and restoring interrupt status” policy

(1) #define QF_INT_KEY_TYPE        unsigned int
(2) #define QF_INT_LOCK(key_)   do \
    (key_) = get_int_status(); \
    int_lock();             \
} while (0)
(3) #define QF_INT_UNLOCK(key_) set_int_status(key_)
```

(1) 宏 QF_INT_KEY_TYPE 表示保存中断状态的“中断键”变量的数据类型。在 qf_port.h 头文件中定义此宏，向 QF 框架指示使用“保存和恢复中断状态”策略，而不是下一节中描述的“无条件锁定和解锁中断”策略。

(2) 宏 QF_INT_LOCK() 封装了中断锁定机制。该宏接受参数 key_，并将中断锁定状态保存其中。

> 注意
> 
> 围绕 QF_INT_LOCK() 宏的 do (...) while (0) 循环是语法正确地对指令进行分组的标准做法。你应该让自己确信，该宏可以安全地用于 if-else 语句中（宏后面加分号），而不会引起“悬挂 else”问题。我在许多 QF 宏中广泛使用这种技术。

(3) 宏 QF_INT_UNLOCK() 封装了恢复中断状态的机制。该宏从参数 key_ 恢复中断状态。

“保存和恢复中断状态”策略的主要优点是能够嵌套关键段。QF 实时框架经过精心设计，在内部永远不会嵌套关键段。但是，当从已建立的关键段（例如中断服务例程 ISR）中调用 QF 函数时，很容易发生关键段嵌套。大多数处理器在进入中断时会在硬件层面锁定中断，在退出中断时解锁，因此整个 ISR 是一个关键



section. 有时你可以在 ISR 内解锁中断，但通常不行。在后一种情况下，你别无选择，只能在中断被锁定的情况下调用 QF 服务，例如事件投递或发布。这正是你必须使用这种类型临界区的时候。

#### 7.3.2 无条件锁定和解锁中断

更简单、更快的临界区策略是在 QF_INT_UNLOCK() 中始终无条件解锁中断。清单 7.4 提供了指定此类临界区的 QF 宏定义示例。

```
Listing 7.4 QF macro definitions for the “unconditional interrupt locking and unlocking” policy

(1) /* QF_INT_LOCK_KEY not defined */
(2) #define QF_INT_LOCK(key_)      int_lock()
(3) #define QF_INT_UNLOCK(key_)    int_unlock()
```

- (1) 在这种情况下，未定义宏 QF_INT_KEY_TYPE。QF_INT_KEY_TYPE 宏的缺失向 QF 框架表明，中断状态不会在临界区中保存。
- (2) 宏 QF_INT_LOCK() 封装了中断锁定机制。该宏接受参数 key_，但在这种情况下该参数未被使用。
- (3) 宏 QF_INT_UNLOCK() 封装了中断解锁机制。该宏始终无条件解锁中断。在这种情况下，参数 key_ 被忽略。

“无条件锁定和解锁中断”策略简单且快速，但不允许临界区嵌套，因为退出临界区时中断始终会被解锁，无论进入时中断是否已被锁定。

无法嵌套临界区并不一定意味着你不能嵌套中断。许多处理器都配备了优先级中断控制器，例如 PC 中的 Intel 8259A 可编程中断控制器 (PIC) 或集成在 ARM Cortex-M3 内部的嵌套向量中断控制器 (NVIC)。此类中断控制器在中断到达处理器内核之前处理中断优先级和嵌套。因此，你可以安全地在处理器级别解锁中断，从而避免在 ISR 内嵌套临界区。清单 7.5 显示了存在中断控制器时 ISR 的一般结构。

```
Listing 7.5 General structure of an ISR in the presence of a prioritized interrupt controller

(1) void interrupt ISR(void) { /* entered with interrupts locked in hardware */
(2) Acknowledge the interrupt to the interrupt controller (optional)
(3) Clear the interrupt source, if level triggered
(4) QF_INT_UNLOCK(dummy); /* unlock the interrupts at the processor level */
(5) Handle the interrupt, use QF calls, e.g., QF_tick(), Q_NEW(QF_publish())
(6) QF_INT_LOCK(dummy); /* lock the interrupts at the processor level */
(7) Write End-of-Interrupt (EOI) instruction to the Interrupt Controller
(8) }
```

- (1) 大多数处理器在硬件中锁定中断的情况下进入 ISR。
- (2) 必须通知中断控制器已进入中断。通常，在向量（跳转）到 ISR 之前，此通知会在硬件中自动发生。但是，有时中断控制器需要来自软件的特定通知。请查看处理器的数据手册。
- (3) 如果中断是电平触发的，则需要显式清除中断源。通常，你会在 CPU 级别解锁中断之前执行此操作，但优先级中断控制器会阻止相同的中断抢占自身，因此无论是在解锁中断之前还是之后清除源，都无关紧要。
- (4) 中断在 CPU 级别被显式解锁，这是该 ISR 的关键步骤。启用中断允许中断控制器执行其工作，即优先级排序中断。同时，启用中断会终止在中断进入时建立的临界区。请注意，仅当硬件在中断进入时实际锁定中断时（例如，ARM Cortex-M3 保持中断解锁），此步骤才是必要的。
- (5) ISR 主体在临界区之外执行，因此可以安全地调用 QF 服务，而无需嵌套临界区。

> **注意**
> 
> 优先级中断控制器会记住当前正在服务的中断的优先级，并且只允许优先级高于当前优先级的中断抢占 ISR。较低和相同优先级的中断在中断控制器级别被锁定，即使中断在处理器级别已被解锁。中断优先级排序发生在中断控制器硬件中，直到中断控制器接收到中断结束 (EOI) 指令。

- (6) 中断被锁定以建立用于中断退出的临界区。
- (7) 中断结束 (EOI) 指令被发送到中断控制器，以停止对该中断级别的优先级排序。
- (8) 编译器合成的中断退出从堆栈恢复 CPU 寄存器，其中包括恢复 CPU 状态寄存器。此步骤通常会解锁中断。

### 7.3.3 用于中断锁定/解锁的内部 QF 宏

QF 平台抽象层 (PAL) 以略有修改的形式使用中断锁定/解锁宏 QF_INT_LOCK()、QF_INT_UNLOCK() 和 QF_INT_KEY()。PAL 在内部定义了无参数宏，如清单 7.6 所示。请注意内部宏名称中的尾随下划线。

```
Listing 7.6 Internal macros for interrupt locking/unlocking
(file <qc>/qpc/qf/source/qf_pkg.h)

#ifndef QF_INT_KEY_TYPE    /* simple unconditional interrupt locking/unlocking */
#define QF_INT_KEY_TYPE
#define QF_INT_LOCK()       QF_INT_UNLOCK   (ignore)
#define QF_INT_UNLOCK()     QF_INT_UNLOCK   (ignore)
#else
/* policy of saving and restoring interrupt status */
#define QF_INT_KEY_TYPE    QF_INT_KEY_TYPE
#define QF_INT_LOCK()      QF_INT_LOCK   (intLockKey_)
#define QF_INT_UNLOCK()    QF_INT_UNLOCK (intLockKey_)
#endif
```

内部宏 QF_INT_LOCK_KEY_、QF_INT_LOCK_() 和 QF_INT_UNLOCK_() 使你能够为定义中断键和未定义中断键的两种情况编写相同的代码。以下代码片段展示了内部 QF 宏的用法。请自行确信，此代码对两种中断锁定策略都能正确工作。

```
void QF_serviceQxyz (arguments) {
    QF_INT_LOCK_KEY_;
    ...
    QF_INT_LOCK_();
    /* critical section of code */
    ...
    QF_INT_UNLOCK_();
}
```

### 7.4 主动对象

如图 7.3 所示，QF 实时框架提供了基础结构 QActive，用于派生应用特定的主动对象。QActive 结合了以下三个基本要素：

- 它是一个状态机（派生自 QHsm 或具有兼容接口的其他类）。
- 它有一个事件队列。
- 它具有一个具有唯一优先级的执行线程。

清单 7.7 显示了 QActive 基础结构及相关函数的声明。

```
Listing 7.7 The QActive base class for derivation of active objects
(file <qp>/qpc/include/qf.h)
(1) #ifndef QF_ACTIVE_SUPER_
(2) #define QF_ACTIVE_SUPER_ QHsm
(3) #define QF_ACTIVE_CTOR_(me_, initial_) QHsm_ctor((me_), (initial_))
(4) #define QF_ACTIVE_INIT_(me_, e_) QHsm_init((me_), (e_))
(5) #define QF_ACTIVE_DISPATCH_(me_, e_) QHsm_dispatch((me_), (e_))
(6) #define QF_ACTIVE_STATE_ QState
#endif
typedef struct QActiveTag {
(7)     QF_ACTIVE_SUPER_ super;    /* derives from QF_ACTIVE_SUPER_ */
(8)     QF_QUEUE_TYPE  eQueue;     /* event queue of active object  */
(9)     #ifdef QF_OS_OBJECT_TYPE
        QF_OS_OBJECT_TYPE osObject; /* OS-object for blocking the queue */
#endif
#ifdef QF_THREAD_TYPE
(10)    QF_THREAD_TYPE thread;    /* execution thread of the active object */
#endif
(11)    uint8_t    prio;          /* QP priority of the active object */
(12)    uint8_t    running;       /* flag indicating if the AO is running */
        } QActive;
(13)    void QActive_start(QActive *me, uint8_t prio,
             QEvent const *e[], uint32_t len,
             void *stkSto, uint32_t stkSize,
             QEvent const *ie);
(14)    void QActive_postFIFO(QActive *me, QEvent const *e);
(15)    void QActive_postLIFO(QActive *me, QEvent const *e);
(16)    void QActive_ctor(QActive *me, QState initial);
(17)    void QActive_stop(QActive *me);
(18)    void QActive_subscribe(QActive const *me, QSignal sig);
(19)    void QActive_unsubscribe(QActive const *me, QSignal sig);
(20)    void QActive_unsubscribeAll(QActive const *me);
(21)    void QActive_defer(QActive *me, QQueue *eq, QEvent const *e);
(22)    QEvent const *QActive_recall(QActive *me, QQueue *eq);
(23)    QEvent const *QActive_get_(QActive *me);
```

- (1) 宏 QF_ACTIVE_SUPER_ 指定用于派生主动对象的最终基类。该宏允许你（在 QF 移植中）为 QActive 定义任何基类，只要该基类支持状态机接口。（参见第 3 章，“通用状态机接口”。）
- (2) 当 QF 移植中未定义宏 QF_ACTIVE_SUPER_ 时，默认值为 QEP 分层事件处理器中提供的 QHsm 类。
- (3) 宏 QF_ACTIVE_CTOR_() 指定基类构造函数的名称。





- (4) 宏 QF_ACTIVE_INIT_() 指定基类 init() 函数的名称。

- (5) 宏 QF_ACTIVE_DISPATCH_() 指定基类 dispatch() 函数的名称。

- (6) 宏 QF_ACTIVE_STATE_ 指定基类构造函数参数的类型。

通过将宏 QF_ACTIVE_XXX_ 定义为你自己的类，可以消除 QF 框架与 QEP 事件处理器之间的依赖。换句话说，你可以用自己的事件处理器替换 QEP，也许基于第 3 章讨论的某种技术，或者根本不基于状态机（例如，你可能想尝试 protothreads [Dunkels+ 06]）。请考虑以下定义：

```
#define QF_ACTIVE_SUPER_        MyClass
#define QF_ACTIVE_CTOR_(me_, ini_)  MyClass_ctor((me_), (ini_))
#define QF_ACTIVE_INIT_(me_, e_)    MyClass_init((me_), (e_))
#define QF_ACTIVE_DISPATCH_(me_, e_) MyClass_dispatch((me_), (e_))
#define QF_ACTIVE_STATE_        void*
```

- (7) 第一个成员 super 指定 QActive 的基类（参见第 1 章侧边栏“C++ 中的单继承”）。

- (8) 事件队列成员 equeue 的类型是平台特定的。例如，在独立的 QF 配置中，宏 QF_EQUEUE_TYPE 被定义为原生 QF 事件队列 QEqueue（参见第 7.8 节）。但是，当 QF 基于外部 RTOS 时，事件队列可能使用底层 RTOS 的消息队列实现。

- (9) 数据成员 osObject 在某些 QF 移植中用于阻塞原生 QF 事件队列。当底层操作系统不提供足够的队列设施，因此必须使用原生 QF 队列时，osObject 数据成员是必需的。在这种情况下，osObject 数据成员持有一个特定于操作系统的原语，以便在队列为空时高效地阻塞原生 QF 事件队列。有关使用 osObject 数据成员的示例，请参见第 8 章“POSIX QF 移植”。

- (10) 数据成员 `thread` 在某些 QF 移植中用于保存与活动对象关联的线程句柄。

- (11) 数据成员 `prio` 保存活动对象的优先级。在 QF 中，每个活动对象都有一个唯一的优先级。最低可能的任务优先级是 1，较高的优先级值对应更高紧急程度的活动对象。允许的最大活动对象优先级由宏 `QF_MAX_ACTIVE` 决定，目前不能超过 63。

- (12) 数据成员 `running` 在某些 QF 移植中用于表示活动对象是否正在 `running`。在这些移植中，向 running 成员写入零会导致退出活动对象的事件循环并干净地终止活动对象线程。

- (13) 函数 `QActive_start()` 启动活动对象线程。该函数是平台特定的，并在第 7.4.3 节中解释。

- (14) 函数 `QActive_postFIFO()` 用于使用 FIFO 策略将事件直接发布到活动对象的事件队列。

- (15) 函数 `QActive_postLIFO()` 用于使用 LIFO 策略将事件直接发布到活动对象的事件队列。

- (16) 函数 `QActive_ctor()` 是 `QActive` 类的“构造函数”。该构造函数与 `QHsm` 或 `QFsm` 的构造函数具有相同的签名（参见第 4 章第 4.5.1 节）。事实上，`QActive` 构造函数的主要工作是初始化状态机基类（成员 `super`）。

**注意**

在 C++ 版本中，`QActive` 构造函数是 protected 的。这防止了 `QActive` 类的直接实例化，因为它仅用于派生（抽象类）。

- (17) 函数 `QActive_stop()` 停止活动对象的执行线程。该函数是平台特定的，并在第 8 章中讨论。并非所有 QF 移植都需要定义此函数。

**注意**

在 C++ 版本中，`QActive::stop()` 不等同于活动对象析构函数。该函数仅导致活动对象线程最终终止，这可能不会立即发生。

- (18-20) 函数 `QActive_subscribe()`、`QActive_unsubscribe()` 和 `QActive_unsubscribeAll()` 用于订阅和取消订阅事件。我将在即将到来的第 7.6.2 节中讨论这些函数。

- (21,22) 函数 `QActive_defer()` 和 `QActive_recall()` 分别用于高效（“零拷贝”）延迟和调用事件。我将在即将到来的第 7.5.4 节中描述这些函数。

- (23) 函数 `QActive_get_()` 用于一次从活动对象的事件队列中移除一个事件。该函数仅在 QF 内部使用，绝不在应用程序级别使用。在某些 QF 移植中，函数 `QActive_get_()` 可以阻塞。我将在即将到来的第 7.4.2 节中描述此函数。

#### 7.4.1 活动对象的内部状态机

如图 7.3 所示，每个具体的活动对象，例如第 1 章“Fly 'n Shoot”游戏示例中的 Ship、Missile 或 Tunnel，都是一个状态机，因为它间接派生自 QHsm 基类或支持通用状态机接口的类（参见清单 7.7(7) 中的数据成员 super）。派生仅意味着，指向 QActive 或从 QActive 派生的结构的每个指针始终可以安全地用作指向基结构 QHsm 的指针。因此，这样的指针始终可以传递给任何设计用于处理状态机结构的函数。在应用程序级别，你可以大多忽略活动对象的其他方面，并将其主要视为状态机。事实上，开发 QF 应用程序的主要工作在于详细阐述活动对象的状态机。

#### 7.4.2 活动对象的事件队列

事件队列是任何事件驱动系统的基本组件，因为它们协调了事件的异步生产与其消费的 RTC 语义。事件队列使相应的活动对象看起来始终对事件有响应，尽管内部状态机只能在 RTC 步骤之间接受事件。此外，事件队列提供缓冲空间，保护内部状态机免受有时可能超过可用处理能力的事件生产突增的影响。

你可以将活动对象的事件队列视为外部接口层，它为向活动对象注入事件提供外部接口，同时在 RTC 处理期间保护内部状态机。为了执行这些功能，事件队列必须允许任何执行线程（以及 ISR）异步发布事件，但只有一个线程——活动对象的本地线程——需要能够从队列中移除事件。换句话说，QF 中的事件队列需要多写但仅单读访问。

从迄今的描述中，应该清楚事件队列是一个相当复杂的机制。队列的一端——生产者插入事件的一端——显然在许多任务和中断之间共享，必须提供足够的互斥机制来保护队列的内部一致性。另一端——本地活动对象线程提取事件的一端——必须提供一种机制，在队列为空时阻塞活动对象。此外，事件队列必须管理一个事件缓冲区，通常组织为环形缓冲区。

如第 6 章图 6.13 所示，“零拷贝”事件队列不存储实际事件，只存储指向事件实例的指针。通常，这些指针指向从事件池动态分配的事件实例（参见第 7.5.2 节），但也可以指向静态分配的事件。你需要在使用 QActive_start() 函数启动活动对象时指定队列在任一时刻可以容纳的最大事件指针数量（参见下一节）。事件队列的正确大小取决于许多因素，通常并非一件平凡的事情。我将在第 9 章讨论事件队列的大小调整。

许多商业 RTOS 原生以消息队列的形式支持排队机制。标准消息队列比活动对象所需的要复杂得多，因为它们通常允许多写以及多读访问（QF 仅需要单读访问），并且通常支持可变长度数据（不仅仅是指针大小的数据）。通常，消息队列还允许在队列为空和队列满时阻塞，并且这两种阻塞都可以超时。自然，所有这些在 QF 中并不真正需要的额外功能，都会以 CPU 和内存使用量的额外成本为代价。QF 对 µC/OS-II RTOS 的移植



第8章中描述的内容提供了一个使用RTOS消息队列实现的事件队列示例。独立的QF移植到x86/DOS和ARM Cortex-M3（用于第1章中的"Fly 'n Shoot"游戏）提供了使用原生QF事件队列的示例。我在第7.8.3节中讨论了原生QF活动对象队列的实现。

### 7.4.3 执行线程和活动对象优先级

每个QF活动对象在其自身的线程中执行。活动对象线程内的实际控制流取决于实际使用的多任务模型，但事件处理始终包含清单7.8中显示的三个基本步骤。

```
Listing 7.8 The three steps of an active object thread
(1) QEvent const *e = QActive_get_(a); /* get the next event for AO 'a' */
(2) QF_ACTIVE_DISPATCH_((a)->super, e); /* dispatch to the AO 'a' */
(3) QF_gc(e); /* determine if event 'e' is garbage and collect it if so */
```

- (1) 事件通过函数QActive_get_()从活动对象的事件队列中提取。该函数在阻塞式内核中可能会阻塞。我在第7.8.3节中描述了原生QF活动对象队列的QActive_get_()实现。在第8章中，我描述了当使用RTOS的消息队列而不是原生QF事件队列时的QActive_get_()实现。

- (2) 事件被分派到活动对象的状态机进行处理（有关QF_ACTIVE_DISPATCH_()宏的定义，请参见清单7.7(5)）。

> **注意**
> 步骤2构成活动对象状态机的RTC处理。活动对象的线程仅在步骤2完成后才继续。

- (3) 事件被传递给QF垃圾收集器进行回收。如第6章第6.5.5节所述，垃圾收集器仅在确定事件不再被引用时才实际回收该事件。

在存在传统RTOS（例如VxWorks）或多任务操作系统（例如Linux）时，刚刚解释的三个事件处理步骤被包含在通常的无限循环中，如第6章中的图6.12(A)所示。在协作式“原生”内核（图6.12(B)）或RTC内核（图6.12(C)）下，这三个步骤对每个事件以一次性方式执行。

QActive_start()函数创建活动对象的线程并通知QF开始管理该活动对象。QF应用程序需要为系统中的每个活动对象调用QActive_start()函数。原则上，活动对象可以在应用程序生命周期内多次启动和停止（使用QActive_stop()）。但是，在大多数情况下，所有活动对象在系统初始化期间仅启动一次。

QActive_start()函数是框架的核心元素之一，但显然它强烈依赖于底层多任务内核。清单7.9显示了QActive_start()的伪代码。

```
Listing 7.9 QActive_start() function pseudocode

(1) void QActive_start(QActive * const me,
(2)         uint8_t prio,        /* the unique priority */
(3)         QEvent const * const QSto[], uint32_t qlen, /* event queue */
(4)         void *stkSto, uint32_t stkSize, /* per-task stack */
(5)         QEvent const *ie)    /* the initial event */
(6) {
(7)     me->prio = prio;         /* set the QF priority */
(8)     QF_add(me);              /* make QF aware of this active object */
(9)     QF_ACTIVE_INIT_(me, ie); /* execute the initial transition */
(10)    Initialize the event queue object 'me->eQueue' using qSto and qlen
        Create and start the thread 'me->thread' of the underlying kernel
        }
```

- (1) 参数'me'是指向正在启动的活动对象的指针。

- (2) 参数'prio'是你分配给活动对象的优先级。在QF中，每个活动对象必须具有唯一优先级，你在启动时分配且之后无法更改。QF使用一种优先级编号系统，其中优先级1最低，较高数字对应较高优先级。

> **注意**
> 
> 你可以将QF优先级0视为对应空闲任务，它具有应用程序级任务无法访问的绝对最低优先级。

- (3) 参数'qSto'和'qLen'分别是指向事件队列缓冲区存储的指针和该缓冲区的长度（以QEvent*为单位）。如果底层RTOS无法接受为队列分配的外部存储，则应将'qSto'指针设置为NULL。

- (4) 参数'stkSto'是指向私有栈存储的指针，参数'stkSize'是该栈的大小（以字节为单位）。如果底层内核/RTOS不需要每个任务的栈或无法接受为栈分配的外部存储，则应将'stkSto'指针设置为NULL。

- (5) 参数'ie'是指向活动对象状态机中最顶层初始转换的初始化事件的指针。此参数特定于正在初始化的活动对象，可以为NULL。

> **注意**
> 
> “初始化事件”'ie'让你有机会向活动对象提供一些信息，这些信息仅在初始化序列的后期才已知（例如，GUI系统中的窗口句柄）。请注意，活动对象构造函数在main()之前甚至就已运行（在C++中，此时你通常没有所有信息来初始化活动对象的所有方面。

- (6) 设置活动对象的QF优先级。

- (7) 活动对象已注册到QF框架。QF_add_()函数断言活动对象的优先级在范围内且未被使用（唯一优先级）。

- (8) 执行活动对象状态机中的最顶层初始转换（有关QF_ACTIVE_INIT_()宏的定义，请参见清单7.7(4)）。请注意，初始转换在调用QActive_start()的同一线程中执行，该线程通常是main()线程。

这种设计允许将初始化事件（作为'ie'指针传递给`QActive_start()`）分配在调用者的栈上。请注意，初始化事件_不_被回收。

- (9) `QActive_start()`函数初始化事件队列属性`me->eQueue`，通常使用队列缓冲区的存储（`qSto[]`）和该缓冲区的长度（`qLen`）。

- (10) 最后，创建活动对象的线程（任务），活动对象的后续执行在该新创建的任务上下文中进行。线程的优先级应与作为参数'prio'传递给`QActive_start()`的相对QF优先级相对应。如果底层调度程序使用不同的优先级编号方案，则`QActive_start()`的具体实现必须在调用平台特定的线程创建例程之前，将QF优先级重新映射为调度程序所需的优先级。

## 7.5 QF中的事件管理

QF实现了高效的“零拷贝”事件分发方案，如第6章第6.5节所述。QF支持两种事件：（1）由框架管理的动态事件，以及（2）QF不管理的其他事件（通常是静态分配的）。对于每个动态事件，QF都会跟踪事件的引用计数（以知道何时回收事件）以及分配动态事件的事件池（以将事件回收到同一池中）。

### 7.5.1 事件结构

QF使用与第I部分中描述的QEP事件处理器相同的事件表示。QF中的事件表示为`QEvent`结构的实例（如清单7.10所示），该结构包含事件信号`sig`和一个字节`dynamic_`，用于表示关于事件的内部“簿记”信息。

```
Listing 7.10 QEvent structure defined in <qp>\qpc\include\qevent.h

typedef struct QEventTag {
    QSignal sig;            /* QEvent base structure */
    uint8_t dynamic_:       /* attributes of a dynamic event (0 for static event) */
} QEvent;
```

如图7.4所示，QF框架以以下方式使用QEvent.dynamic_数据字节。4 六个最低有效位[0..5]表示事件的引用计数，其动态范围为0..63。两个最高有效位[6..7]表示事件的事件池ID，其动态范围为1..3。池ID为零保留给静态事件，即不来自任何事件池的事件。使用此表示，静态事件具有唯一且易于检查的签名（QEvent.dynamic_ == 0）。相反，签名（QEvent.dynamic_ != 0）明确地标识一个动态事件。

![](img/7492738fd56bd2632c3f3134e0cf0873_367_0.png)

图7.4：QEvent.dynamic_字节中的位分配。

> **注意**
> 
> QEvent数据成员dynamic_仅由QF框架用于管理动态事件（参见以下部分）。对于每个静态事件，你必须将此成员初始化为零。否则，QEvent.dynamic_数据成员绝不应成为应用程序代码关注的对象。

4 我避免使用位字段，因为它们不够可移植。此外，使用位字段将违反要求的MISRA规则11.1。





### 7.5.2 动态事件分配

动态事件允许反复重用同一块内存来传递不同的事件。QF 从框架管理的某个事件池中动态分配此类事件。QF 中的事件池是一个固定块大小的堆，也称为内存分区或内存池。

固定块大小堆最明显的缺点是它不支持可变大小的块。因此，块必须被设得足够大以处理最大可能的分配。避免浪费内存的一个良好折中方案是使用不止一个，而是几个具有不同块大小的堆。QF 最多可以管理三个事件池（例如，小、中、大事件，如短尺寸）。

事件池需要通过清单 7.11 中所示的 QF_poolInit() 函数进行初始化。应用程序最多可以调用此函数三次，以在 QF 中初始化最多三个事件池。

```
Listing 7.11 Initializing an event pool to be managed by QF
(file <qp>/qpc/qf\source\qf_pool.c)

/* Package-scope objects ---------------------------------------------------*/
(1) QF_EPOOL_TYPE_ QF_epool_[3]; /* allocate 3 event pools */
(2) uint8_t QF_maxPool_; /* number of initialized event pools */

/*..........................................................................*/
(3) void QF_poolInit(void *poolSto, uint32_t poolSize, QEventSize evtSize) {
(4) Q_REQUIRE(QF_maxPool_ < (uint8_t)DIM(QF_epool_));
/* please initialize event pools in ascending order of evtSize: */
(5) Q_REQUIRE((QF_maxPool_ == (uint8_t)0)
|| (QF_EPOOL_EVENT_SIZE_(QF_epool_[QF_maxPool_ - 1]) < evtSize));
(6) QF_EPOOL_INIT_(QF_epool_[QF_maxPool_], poolSto, poolSize, evtSize);
/* one more pool */
(7) QF_maxPool_;
}
```

- (1) 宏 QF_EPOOL_TYPE_ 表示 QF 事件池类型。该宏允许 QF 移植定义特定的内存池（固定大小堆）实现，该实现可能已由底层内核或 RTOS 提供。如果 QF 独立使用，或者底层 RTOS 未提供足够的内存池，则 QF 框架提供高效的原生 QMPool 类。

请注意，事件池对象非常小，因为它不包含池管理的实际内存（参见第 7.9 节）。

- (2) 变量 QF_maxPool_ 保存实际使用的池的数量，范围可以是 0 到 3。

> **注意**
> 所有 QP 组件（包括 QF 框架）始终假设，没有显式初始化值的变量在系统启动时会被初始化为零，这是 ANSI-C 标准的要求。在嵌入式系统中，此初始化步骤对应于清除 .bss 节。请确保在您的系统中，在 main() 被调用之前确实已清除 .BSS 节。

- (3) 根据 QF 的一般策略，框架运行所需的所有内存均由应用程序提供给框架。因此，'QF_poolInit()' 的第一个参数 'poolSto' 是指向池存储连续块的指针。第二个参数 'poolSize' 是池存储的大小（以字节为单位），最后一个参数 'evtSize' 是从此池可以分配的最大事件大小。

> **注意**
> 池中的事件数量可能小于 poolSize/evtSize 的比率，因为池可能会选择在内部对齐内存块。但是，池保证能容纳至少指定大小 evtSize 的事件。

- (4) 此前置条件（参见第 6 章，“C/C++ 中的自定义断言”）断言应用程序不会尝试初始化超过支持数量的事件池（目前为三个）。

- (5) 为了可能快速分配事件，事件池数组 QF_pool_[] 必须按块大小升序排列。此前置条件断言应用程序按事件大小递增顺序初始化事件池。此断言大大简化了 QF_poolInit() 函数，而不会给应用程序实现者带来任何真正的不便。

> **注意**
> 对 QF_poolInit() 函数的后续调用必须使用逐渐增大的 evtSize 参数值。

- (6) 宏 QF_EPOOL_INIT_() 指定事件池对象的初始化函数。对于原生 QF 内存池，该宏定义为 QMPool_init() 函数。

- (7) 最后，变量 QF_maxPool_ 递增，以指示已初始化了一个更多的池。

清单 7.12 显示了 QF_new() 函数的实现，该函数从 QF 管理的某个事件池中分配一个动态事件。基本策略是从第一个具有足够大块大小以容纳请求事件大小的池中分配事件。

```
Listing 7.12 Simple policy of allocating an event from the smallest event-size pool (file <qp>/qpc/qf/source/qf_new.c)
(1) QEvent *QF_new_(QEventSize evtSize, QSignal sig) {
    QEvent *e;
    /* find the pool id that fits the requested event size ... */
(2)    uint8_t idx = (uint8_t)0;
    while (evtSize > QF_EPOOL_EVENT_SIZE_(QF_pool_[idx])) {
    idx++;
    }
(3)    Q_ASSERT(idx < QF_maxPool_); /* cannot run out of registered pools */
(4)    QF_EPOOL_GET_(QF_pool_[idx], e);    /* get e -- platform-dependent */
(5)    Q_ASSERT(e != (QEvent *)0);    /* pool must not run out of events */
(6)    e->sig = sig;    /* set signal for this event */
    /* store the dynamic attributes of the event:
    the pool ID and the reference counter = 0
    */
(7)    e->dynamic_ = (uint8_t)((idx + 1) << 6);
(8)    return e;
(9) }
```

- (1) 函数 QF_new() 分配请求大小 'evtSize' 的动态事件，并在新分配的事件中设置信号 'sig'。该函数返回指向事件的指针。

- (2) 此 while 循环从池 id = 0 开始扫描 QF_pool_[] 数组，以查找适合请求事件大小的池。获取池的事件大小是一个平台特定的操作，因为各种支持固定大小堆的 RTOS 可能以不同方式报告事件大小。这种平台依赖性通过宏 QF_EPOOL_EVENT_SIZE_() 的间接层在 QF 代码中被隐藏。

- (3) 当 while 循环遍历完所有事件池时，此断言会触发，这意味着请求的事件对于所有已初始化的事件池来说都太大了。

- (4) 宏 QF_EPOOL_GET_() 从上一步找到的池中获取一个内存块。

- (5) 当池返回 NULL 指针时，此断言会触发，这表示该池已耗尽。

| **注意** |
| :--- |
| QF 框架将无法分配事件视为错误。第 3 行和第 5 行的断言是事件交付保证策略的一部分。应用程序设计师有责任适当调整事件池的大小，以确保它们永远不会耗尽事件。 |

- (6) 事件的信号已初始化。

- (7) e->dynamic_ 字节的两个最高有效位被设置为池 ID，而池 ID 是 QF_pool_[] 数组中的索引加一，以落在 1..3 范围内。同时，e->dynamic_ 字节的六个最低有效位中的事件引用计数器被设置为零。

- (8) 事件被返回给调用者。

通常，您不会直接使用 QF_new_()，而是通过以下定义的 Q_NEW() 宏：

```
#define Q_NEW(evtT_, sig_) ((evtT_ *)QF_new_(sizeof(evtT_), (sig_)))
```

Q_NEW() 宏动态创建带有信号 sig_ 的类型 evtT_ 的新事件。它返回一个已转换为事件类型 (evtT_*) 的事件指针。以下是使用 Q_NEW() 宏进行动态事件分配的示例：

```
MyEventXYZ *e_xyz = Q_NEW(MyEventXYZ, XYZ_SIG); /* dynamically allocate */
/* NOTE: no need to check for validity of the event pointer */
e_xyz->foo = ...; /* fill the event parameters... */
QF_publish((QEvent *)e_xyz); /* publish the event */
```

QF_new_() 内部的断言保证指针有效，因此您不需要检查 Q_NEW() 返回的指针，这与 malloc() 返回的值不同，您应该检查 malloc() 的返回值。

> **注意**
> 
> 在 C++ 中，Q_NEW() 宏不会调用事件的构造函数。对于 QEvent 基础结构体及其派生的简单结构体，这不是问题。但是，您需要牢记 QEvent 的子类不应引入虚函数，因为通过 Q_NEW() 进行动态分配时不会设置虚指针。⁵

### 7.5.3 自动垃圾回收

大多数时候，您不需要担心回收动态事件，因为当 QF 检测到事件不再被引用时，它会自动执行回收。

> **注意**
> 
> 仅在框架无法控制的代码中才需要显式垃圾回收步骤，例如从“原生”线程安全队列接收事件的 ISR（即将在 7.8.4 节中介绍）。

QF 使用标准引用计数算法来跟踪框架管理的每个动态事件的未决引用。每个事件的引用计数器存储在事件属性 dynamic_ 的六个最低有效位中。请注意，动态事件的数据成员 dynamic_ 不能为零，因为字节的两个最高有效位保存池 ID，有效值为 1、2 或 3。

⁵ 一个简单的解决方案是在 Q_NEW() 宏内部使用 placement new() 运算符以强制完全实例化事件对象，但目前未使用，以获得更好的效率并与旧版 C++ 编译器兼容，后者可能不支持 placement new()。




每个事件的引用计数始终在代码的临界区中更新和测试，以防止数据损坏。每当动态事件被插入事件队列时，计数器就会递增。计数器由QF垃圾回收器递减，该回收器在每个RTC步骤后调用（参见清单7.8(3)）。当动态事件的引用计数降至零时，QF垃圾回收器将事件回收到存储在dynamic_event属性两个最高有效位中的事件池编号。

```
(1) void QF_gc(QEvent const *e) {
(2)     if (e->dynamic_ == (uint8_t)0) {    /* is it a dynamic event? */
(3)         QF_INT_LOCK_KEY_
(4)         QF_INT_LOCK_();
(5)         if ((e->dynamic_ & 0x3F) > 1) {    /* isn't this the last reference? */
(6)             --(QEvent *)e->dynamic_    /* decrement the reference counter */
(7)             QF_INT_UNLOCK_();
(8)         }
(9)         else {    /* this is the last reference to this event, recycle it */
(10)            uint8_t idx = (uint8_t)((e->dynamic_ >> 6) - 1);
(11)            QF_INT_UNLOCK_();
(12)            Q_ASSERT(idx < QF_maxPool_);    /* index must be in range */
(13)            QF_EPOOL_PUT_(QF_pool_lidx_, (QEvent *)e);
(14)        }
(15)    }
```

- (1) 函数QF_gc()一次垃圾回收一个事件。
- (2) 该函数检查动态事件的唯一签名。垃圾回收器仅处理动态事件。
- (3) 临界区状态分配在栈上（参见第7.3.3节）。
- (4) 中断被锁定以检查和递减引用计数。
- (5) 如果引用计数（e->dynamic_byte的最低6位）大于1，则不应回收该事件。
- (6) 引用计数被递减。请注意，事件指针的const属性被“强制转换掉”，但在检查后确认这必须是动态事件（而不是可能放置在ROM中的静态事件）后，这是安全的。
- (7) 对于if分支，中断被解锁。
- (8) 否则，引用计数变为零，必须回收该事件。
- (9) 池ID从e->dynamic_byte的两个最高有效位中提取，并减一以形成QF_pool_[]数组的索引。
- (10) 对于else分支，中断被解锁。此时这是安全的，因为您可以确定该事件未被任何其他引用，因此由垃圾回收器线程独占所有权。
- (11) 索引必须在已初始化事件池的预期范围内。
- (12) 宏QF_APOOL_PU_()将事件回收到池QF_pool_[idx]。显式转换移除了const属性。

#### 7.5.4 延迟和召回事件

当事件在特别不合适的时刻到达，但可以稍后在系统处于更有利位置来处理该事件时再处理，事件延迟非常有用（参见第5章中的“延迟事件”状态模式）。QF支持与“零拷贝”策略一致的非常高效的事件延迟和召回机制。

QF分别通过QActive类函数QActive_defer()和QActive_recall()实现显式事件延迟和召回。这些函数与QF中提供的本地“原始”事件队列配合工作（参见即将介绍的第7.8.4节）。清单7.13展示了实现。

```
Listing 7.13 QF event deferring and recalling
(file <qp>\qpc\qf\source\qa_defer.c)

void QActive_defer(QActive * const me, QEQueue const *e) {
    (void)me; /* avoid compiler warning about 'me' not used */
    QEQueue_postFIFO(e); /* increments ref-count of a dynamic event */
    /* .................................................... */
    QEvent const *QActive_recall(QActive me, QEQueue *eq) {
    QEvent const *e = QEQueue_get(eq); /* get an event from deferred queue */
    if (e != (QEvent *)0) {
    QF_INT_LOCK_KEY();
    QF_ACTIVE_POSTLIFO(me, e); /* post it to the front of the AO's queue */
    QF_INT_UNLOCK();
    if (e->dynamic_ != (uint8_t)0) { /* is it a dynamic event? */
    Q_ASSERT((e->dynamic_& 0x3F) > 1);
    } --((QEvent *)e)->dynamic_; /* decrement the reference counter */
    QF_INT_UNLOCK();
    } return e; /* pass the recalled event to the caller (NULL if not recalled) */
}
```

- (1) 函数QActive_defer()将延迟事件发布到给定的“原始”队列“eq”中。事件发布会递增动态事件的引用计数，因此在当前RTC步骤结束时不会回收该事件（因为它被“原始”队列引用）。
- (2) 函数QActive_recall()尝试从提供的“原始”线程安全队列“eq”中召回一个事件。该函数返回召回事件的指针，如果提供的队列为空则返回NULL。
- (3) 事件从队列中提取。“原始”队列永远不会阻塞，如果为空则返回NULL。
- (4) 如果有事件可用，它将使用后进先出(LIFO)策略发布到活动对象的事件队列中。采用LIFO策略是为了保证召回的事件将是下一个被处理的事件。如果允许其他已排队的事件在召回事件之前处理，状态机可能会转换到一个状态，其中召回的事件将不再合适。
- (5) 中断被锁定以递减事件的引用计数，以解释从“原始”线程安全队列中移除事件的情况。
- (6) 检查动态事件的唯一签名。
- (7) 此时引用计数必须至少为2，因为该事件至少被两个事件队列引用（延迟队列和活动对象的队列）。
- (8) 引用计数减一，以解释从延迟队列中移除事件的情况。
- (9) 中断被解锁。
- (10) 召回的事件指针返回给调用者。

注意
尽管您可以在召回事件的那一刻“窥视”事件内部，但通常应仅在事件通过活动对象的队列到达后才处理该事件。参见第5章中的“延迟事件”状态模式。

### 7.6 QF中的事件传递机制

QF仅支持应用程序内的异步事件交换，这意味着事件生产者将事件发布到事件队列中，但不会等待事件的实际处理。QF支持两种异步事件传递类型：

- 1. 直接事件发布的简单机制，即事件生产者直接将事件发布到消费者活动对象的事件队列中。
- 2. 更复杂的发布-订阅事件传递机制，其中事件生产者将事件发布到框架，然后框架将事件传递给所有已订阅该事件的活动对象。

### 7.6.1 直接事件发布

QF通过QActive_postFIFO()和QActive_postLIFO()函数支持直接事件发布。这些函数取决于活动对象所采用的队列机制。在即将介绍的第7.8.3节中，我将展示在使用本地QF活动对象队列时如何实现这些函数。在第8章中，我将演示如何实现这些函数以使用传统RTOS的消息队列。

注意
直接事件发布不应与事件分发混淆。与通过事件队列进行的异步事件发布不同，直接事件分发是一个简单的同步函数调用。当您调用QHsm_dispatch()函数时会发生事件分发，例如清单7.8(2)。

直接事件发布在第1章的“飞行射击”示例中得到说明，当时一个ISR将PLAYER_SHIP_MOVE事件直接发布到Ship活动对象：

```
QActive_postFIFO(AO_ship, (QEvent *)e); /* post event 'e' to the Ship AO */
```

请注意，在此情况下，事件的生产者（ISR）只需通过“不透明指针”QActive* “了解”接收者（Ship），不需要Ship活动对象结构的特定定义。AO_ship指针在game.h头文件中声明为：

```
extern QActive * const AO_Ship; /* opaque pointer to the Ship AO */
```

Ship结构定义实际上完全封装在ship.c模块中，对应用程序的其余部分不可访问。我建议在您的应用程序中使用这种“不透明指针”技术的变体。

### 7.6.2 发布-订阅事件传递

QF通过以下服务实现发布-订阅事件传递：

- 函数QF_psInit()用于初始化发布-订阅机制
- 函数QActive_subscribe()、QActive_unsubscribe()和QActive_unsubscribeAll()用于活动对象订阅和取消订阅特定事件信号
- 函数QF_publish()用于发布事件

事件传递是框架执行最频繁的功能；因此，高效实现它非常重要。如图7.5所示，QF使用按事件信号索引的查找表来高效查找给定信号的所有订阅者。对于每个事件信号索引（e->sig），查找表存储一个订阅者列表。订阅者列表（typedef为QSubscrList）只是一个紧凑的位图，其中每个位对应活动对象的唯一优先级。如果位被设置，则相应的活动对象是该信号的订阅者，否则该活动对象不是订阅者。




![](img/7492738fd56bd2632c3f3134e0cf0873_378_0.png)

## 图 7.5：信号到订阅者列表查找表 QF_subscrList_[ ]。

QSubscriberList 位掩码的实际大小由宏 QF_MAX_ACTIVE 决定，该宏指定系统中的最大活动对象数（QF_MAX_ACTIVE 的当前范围为 1..63）。订阅者列表类型 QSubscriberList 在清单 7.14 中通过 typedef 定义。

### 清单 7.14 QF_psInit() (文件 <qp>\qpc\init\qf.h)

```
typedef struct QSubscriberListTag {
    uint8_t bits[((QF_MAX_ACTIVE - 1) / 8) + 1];
} QSubscriberList;
```

为减少订阅者查找表占用的内存，你可以减少已发布信号的数量，并减少潜在订阅者 QF_MAX_ACTIVE 的数量。不过，通常该表非常小。例如，一个包含 50 个不同信号且最多有八个活动对象的完整实际 GPS 接收器应用程序的表，占用 50 字节 RAM。

> **注意**
>
> 系统中并非所有信号都会被发布。为节省内存，你可以在其他未发布信号之前枚举已发布信号，从而得到已发布信号数量的较低限制。

在发布任何事件之前，你需要通过调用函数 QF_psInit() 来初始化订阅者查找表，该函数在清单 7.15 中所示。该函数仅初始化指向查找表的指针 QF_subscrList_ 和已发布信号的数量 QF_maxSignal。

### 清单 7.15 QF_psInit() (文件 <qp>/qp/qf/source/qf_psini.c)

```
QSubscriberList *QF_subscrList_;    /* initialized to zero per C-standard */
QSignal QF_maxSignal_;          /* initialized to zero per C-standard */

void QF_psInit(QSubscriberList *subscrSto, QSignal maxSignal) {
    QF_subscrList_ = subscrSto;
    QF_maxSignal_  = maxSignal;
}
```

活动对象通过 QActive_subscribe() 订阅信号，如清单 7.16 所示。

### 清单 7.16 QActive_subscribe() 函数 (文件 <qp>/qp/qf/source/qa_sub.c)

```
(1)   void QActive_subscribe(QActive const *me, QSignal sig) {
(2)       uint8_t p = me->prio;
        uint8_t i = Q_ROM_BYTE(QF_div8Lkup[p]);
        QF_INT_LOCK_KEY_;

(3)       Q_REQUIRE(((QSignal)Q_USER_SIG <= sig)
        && (sig < QF_maxSignal_)
        && (0 < (uint8_t)p) && (p <= (uint8_t)QF_MAX_ACTIVE)
        && (QF_active_[p] == me));
        QF_INT_LOCK_();

(4)       QF_subscrList_[sig].bits[i] |= Q_ROM_BYTE(QF_pwr2Lkup[p]);
        QF_INT_UNLOCK_();
    }
```

- (1) 函数 QActive_subscribe() 将给定的活动对象 'me' 订阅到事件信号 'sig'。

- (2) 索引 'i' 表示多字节 QSubscrList 位掩码中的字节索引（参见清单 7.14）。数组 QF_div8Lkup[] 是一个查找表，存储以下表达式的预计算值：QF_div8Lkup[p] = (p - 1) / 8，其中 0 < p < 64。QF_div8Lkup[] 查找表定义在文件 <qp>\qp\c\qf\source\qf_pwr2.c 中，占用 64 字节 ROM。

> **注意**
>
> 显然，你不想用宝贵的 RAM 来存储常量查找表。但是，一些针对 Harvard 架构 MCU 的编译器（例如，适用于 AVR 的 GCC）无法生成访问分配在程序空间（ROM）中的数据的代码，尽管编译器可以将常量分配在 ROM 中。对于此类编译器，解决方法是显式添加汇编代码以访问分配在程序空间中的数据。宏 Q_ROM_BYTE() 从给定的 ROM 地址检索一个字节。对于能够正确访问 ROM 中数据的编译器，该宏是透明的（即，复制其参数）。

- (3) 此前置条件断言信号在范围内，且活动对象的优先级也在范围内。此外，该断言确保框架知道活动对象所声称的优先级（活动对象通过 QActive_start() 向框架注册，QActive_start() 会调用 QF_add()）。

- (4) 在临界区内，将对应活动对象优先级的位设置在订阅者列表中。数组 QF_pwr2Lkup[] 是一个查找表，存储以下表达式的预计算值：QF_pwr2Lkup[p] = 1 << ((p - 1) % 8)，其中 0 < p < 64。QF_pwr2Lkup[] 查找表定义在文件 <qp>\qp\c\qf\source\qf_pwr2.c 中，占用 64 字节 ROM。

我没有明确讨论镜像函数 QActive_unsubscribe()，但它几乎与 QActive_subscribe() 相同，只是它会清除订阅者位掩码中的相应位。请注意，QActive_subscribe() 和 QActive_unsubscribe() 都需要将活动对象作为第一个参数 “me”，这意味着只有活动对象才能订阅或取消订阅事件。

QF 实时框架通过清单 7.17 中所示的函数 QF_publish() 实现事件发布。该函数执行高效的“零拷贝”事件多播。QF_publish() 设计为可从任务级和中断级调用。

### 清单 7.17 QF_publish() 函数
(文件 <qp>/qpc/qf/source/qf_pspub.c)

```
(1) void QF_publish(QEvent const *e) {
    QF_INT_LOCK_KEY_;
    /* make sure that the published signal is within the configured range */
(2)     Q_REQUIRE(e->sig < QF_maxSignal_);
    QF_INT_LOCK_();
    if (e->dynamic == (uint8_t)0) {    /* is it a dynamic event? */
        /*lint -e173 */            /* Attempt to cast away const */
        ++((QEvent *)e)->dynamic_;   /* increment reference counter, NOTE01 */
(3)     }
    QF_INT_UNLOCK_();
(4)     if (QF_MAX_ACTIVE <= 8) {
(5)         uint8_t tmp = QF_subscrList_[e->sig].bits[0];
(6)         while (tmp != (uint8_t)0) {
(7)             uint8_t p = Q_ROM_BYTE(QF_log2lookup[tmp]);
(8)             tmp &= Q_ROM_BYTE(QF_invPwr2lookup[tmp]); /* clear subscriber bit */
(9)             Q_ASSERT(QF_active_[p] != (QActive *)0); /* must be registered */
    /* internally asserts if the queue overflows */
(10)            QActive_postFIFO(QF_active_[p], e);
        }
(11)    } else {
(12)        uint8_t i = Q_DIM(QF_subscrList_[0].bits);
        do {    /* go through all bytes in the subscription list */
            uint8_t tmp;
            --i;
            tmp = QF_subscrList_[e->sig].bits[i];
            while (tmp != (uint8_t)0) {
                uint8_t p = Q_ROM_BYTE(QF_log2lookup[tmp]);
                tmp &= Q_ROM_BYTE(QF_invPwr2lookup[tmp]); /* clear subscriber bit */
(14)            p = (uint8_t)(p + (i << 3)); /* adjust the priority */
                Q_ASSERT(QF_active_[p] != (QActive *)0); /* must be registered */
    /* internally asserts if the queue overflows */
                QActive_postFIFO(QF_active_[p], e);
            }
        } while (i != (uint8_t)0);
    }
(15)    QF_gc();    /* run the garbage collector, see NOTE01 */
}
```

- (1) 函数 QF_publish() 将给定事件 'e' 发布给所有订阅者。

- (2) 此前置条件检查已发布信号是否在已初始化的范围内（参见清单 7.15）。

- (3) 动态事件的引用计数在临界区中递增。这可以保护事件，防止其在到达所有订阅者之前被过早回收。

QF_publish() 函数必须确保在所有订阅者接收到事件之前，事件不会被某个订阅者回收。例如，考虑以下场景：一个低优先级活动对象使用 Q_NEW() 动态分配一个事件，并在其自身执行线程中通过调用 QF_publish() 发布该事件。在多播事件的过程中，QF_publish() 将事件发布到一个高优先级活动对象，该对象立即抢占当前线程并开始处理事件。在 RTC 步骤之后，高优先级活动对象调用垃圾回收器（参见清单 7.8(3)）。如果 QF_publish() 在步骤 3 中没有递增事件计数器，则计数器将仅为 1，因为事件只被发布了一次。高优先级活动对象将回收该事件。在恢复低优先级线程后，QF_publish() 可能希望继续将事件发布到其他一些订阅者，但该事件此时已被回收。

- (4) 使用条件编译来区分单字节 QSubscrList 的更简单、更快的情况（参见清单 7.14）。

- (5) 整个订阅者位图被放入一个临时字节中。

- (6) while 循环遍历订阅者位图中所有设置为 1 的位，直到位图变为空。

- (7) log-base-2 查找可快速确定位图中最高有效的 1 位，该位对应最高优先级的订阅者。查找表 QF_log2Lkup[tmp]（其中 0 < tmp <= 255）的结构如图 7.6 所示。QF_log2Lkup[] 查找表定义在文件 <qp>\qp\qf\source\qf_log2.c 中，占用 256 字节 ROM。

> **注意**
>
> 为避免优先级反转，事件从最高优先级的订阅者开始进行多播。





- (8) 临时位图中最高优先级的订阅者位被清除。

- (9) 断言确保给定优先级的活动对象已在QF框架中注册。

- (10) 事件被发布到订阅者，这会始终递增动态事件的引用计数。

- (11) 当订阅者列表包含多于1个字节时，会采用此条件编译分支。此情况下的算法需要额外的循环来遍历订阅者列表中的所有字节。

- (12) 遍历字节的循环计数器被初始化。循环从最高序字节开始，这些字节对应最高优先级的订阅者。

- (13) 此情况下的算法本质上与单字节位图的算法相同，只是添加了额外的循环来遍历订阅者列表中的所有字节。

- (14) 活动对象优先级按字节编号乘以8进行调整，相当于(1 << 3)。

- (15) 垃圾回收步骤平衡了步骤3中引用计数的递增。垃圾回收器的调用也涵盖了事件未订阅任何活动对象的情况，在这种情况下，事件需要立即回收。

![](img/7492738fd56bd2632c3f3134e0cf0873_383_0.png)

Figure 7.6: 二进制对数查找表QF_log2Lkup[]将字节值映射到最高有效1位的编号（位从LSB开始编号，起始为1）。

### 7.7 时间管理

QF通过时间事件来管理时间，如第6章第6.6.1节所述。在当前QF版本中，时间事件不能是动态的，必须静态分配。此外，时间事件在实例化时（在构造函数中）必须分配一个信号，且信号之后不能更改。后者这一限制防止了时间事件在仍可能位于事件队列中时发生意外更改。

### 7.7.1 时间事件结构和接口

QF将时间事件表示为QTimeEvt类的实例（参见图7.3）。QTimeEvt与QF中所有事件一样，派生自QEvent基础结构。通常，您会直接实例化QTimeEvt结构，但也可以从中进一步派生更专门的时间事件，以添加更多数据成员和/或操作派生时间事件的专用函数。清单7.18展示了QTimeEvt类，即QTimeEvt结构声明及操作它的函数。

```
Listing 7.18 QTimeEvt structure and interface
(file <qp>/qpc/include/qf.h)

typedef struct QTimeEvtTag {
QEvent super; /* derives from QEvent */

struct QTimeEvtTag *prev; /* link to the previous time event in the list */
struct QTimeEvtTag *next; /* link to the next time event in the list */

QActive *act; /* the active object that receives the time event */
QTimeEvtCtr ctr; /* the internal down-counter of the time event */
QTimeEvtCtr interval; /* the interval for the periodic time event */
} QTimeEvt;

void QTimeEvt_ctor(QTimeEvt *me, QSignal sig);

#define QTimeEvt_postIn(me, act, nTicks) do {
(me)->interval = (QTimeEvtCtr)(0);
QTimeEvt_arm((me), (act_), (nTicks)); \
} while (0)

#define QTimeEvt_postEvery(me, act_, nTicks_) do {
(me)->interval = (nTicks_); \
QTimeEvt_arm((me), (act_), (nTicks_)); \
} while (0)

(10) uint8_t QTimeEvt_disarm(QTimeEvt *me);
(11) uint8_t QTimeEvt_rearm(QTimeEvt *me, QTimeEvtCtr nTicks);
(12) /* private helper function */
void QTimeEvt_arm(QTimeEvt *me, QActive *act, QTimeEvtCtr nTicks);
```

- (1) QTimeEvt结构派生自QEvent。

- (2,3) 两个指针'prev'和'next'用作链接，将时间事件链接成双向列表（参见图7.7）。

- (4) 活动对象指针'act'存储时间事件的接收者。

- (5) 成员'ctr'是内部递减计数器，在每次QF_tick()调用时递减（参见下一节）。当递减计数器达到零时，会发布时间事件。

- (6) 成员'interval'用于周期性时间事件（对于一次性时间事件，它被设置为零）。当时间事件过期时，interval的值会重新加载到'ctr'递减计数器，因此时间事件会周期性地持续超时。

- (7) 每个时间事件都必须使用构造函数QTimeEvt_ctor()进行初始化。在启动时间事件之前，您应该为每个时间事件对象恰好调用一次构造函数。此函数中最重要的操作是为时间事件分配一个信号。您可以重复使用时间事件任意次数，但不应更改信号。这是因为时间事件的指针可能仍位于事件队列中，更改信号可能导致微妙且难以查找的错误。

- (8) 宏QTimeEvt_postIn()启动时间事件'me'，使其在'nTicks'个时钟滴答后触发一次（一次性时间事件）。时间事件会直接（使用FIFO策略）发布到活动对象'act'的事件队列中。发布后，一次性时间事件会自动禁用，并可重复用于一次性或周期性超时请求。

- (9) 宏QTimeEvt_postEvery()启动时间事件'me'，使其每隔'nTicks'个时钟滴答周期性触发（周期性时间事件）。时间事件会直接（使用FIFO策略）发布到活动对象'act'的事件队列中。发布后，周期性时间事件会自动重新启动，以便在指定的'nTicks'个时钟滴答后再次触发。

- (10) 函数QTimeEvt_disarm()显式禁用任何时间事件（一次性或周期性）。调用QTimeEvt_disarm()后，时间事件可以立即重复使用。该函数返回禁用操作的状态：如果时间事件已被实际禁用则返回1，如果时间事件已被禁用则返回0。

- (11) 函数QTimeEvt_rearm()用指定的时钟滴答数重新加载递减计数器'ctr'。该函数返回重新启动操作的状态：如果时间事件已被实际启动则返回1，如果时间事件已被禁用则返回0。在后一种情况下，QTimeEvt_rearm()函数会启动时间事件。

- (12) 辅助函数QTimeEvt_arm()将时间事件插入到已启动定时器的链表中。该函数在QTimeEvt_postIn()和QTimeEvt_postEvery()宏中使用。

**注意**

尝试启动已启动的时间事件（一次性或周期性）会触发断言。如果您不确定时间事件是否已禁用，请在重复使用时间事件之前调用QTimeEvt_disarm()函数。

![](img/7492738fd56bd2632c3f3134e0cf0873_386_0.png)

Figure 7.7: 已启动的QTimeEvt对象链接在双向链表中，禁用的时间事件位于列表之外。

图7.7展示了已启动和已禁用时间事件的内部表示。QF将所有已启动的时间事件链接在双向链表中。在每个系统时钟滴答时，都会从表头扫描列表。列表没有以任何方式排序。新启动的时间事件始终插入到表头。当时间事件被禁用时（无论是一次性定时器过期时自动禁用，还是应用程序调用QTimeEvt_disarm()时显式禁用），时间事件会简单地从列表中移除。从双向列表中移除对象是一项快速且确定性的操作。特别是，列表不需要从表头重新扫描。已禁用的时间事件保留在列表之外，不消耗任何CPU周期。

### 7.7.2 系统时钟滴答和QF_tick()函数

要管理时间事件，QF要求您从名为系统时钟滴答的周期性时间源调用QF_tick()函数（参见第6章“系统时钟滴答”）。系统时钟滴答通常以10Hz到100Hz的速率运行。

清单7.19展示了QF_tick()的实现。此函数设计为可从中断上下文和任务级上下文调用，以防底层OS/RTOS不允许访问中断，或者您希望保持ISR非常短。QF_tick()必须始终运行至完成，且永远不能抢占自身。特别是，如果QF_tick()在ISR上下文中运行，则不允许ISR抢占自身。此外，QF_tick()不应从两个不同的ISR调用，因为它们可能会互相抢占。在任务上下文中执行时，QF_tick()应仅由一个任务调用，理想情况下由最高优先级任务调用。

```
Listing 7.19 QF_tick() function (file <qp>/qpc/qf/source/qf_tick.c)

/* see NOTE01 */
void QF_tick(void) {
    QTimeEvt *t;
    QF_INT_LOCK_KEY_;
(1) QF_INT_LOCK_();                                      /* start scanning the list from the head */
(2) t = QF_timeEvtListHead;
(3) while (t != (QTimeEvt *)0) {
(4)     if (t->ctr == (QTimeEvtCtr)0) { /* is time evt about to expire? */
(5)         if (t->interval != (QTimeEvtCtr)0) { /* is it periodic timeout? */
(6)             t->ctr = t->interval; /* rearm the time event */
        }
(7)     else { /* one-shot timeout, disarm by removing it from the list */
(8)         if (t == QF_timeEvtListHead) {
```





```
(9) QF_timeEvtListHead_ = t->next;
(10) else {
(11) if (t->next != (QTimeEvt *)0) { /* not the last event? */
(12) t->next->prev = t->prev;
(13) t->prev->next = t->next;
(14) t->prev = (QTimeEvt *)0; /* mark the event disarmed */
(15) QF_INT_UNLOCK(); /* unlock interrupts before calling QF service */
(16) QF_ACTIVE_POSTFIFO((QActive *)0, (QEvent *)t);
(17) else
(18) static uint8_t volatile dummy;
(19) QF_INT_UNLOCK(); dummy = (uint8_t)0; /* execute a few instructions, see NOTE02 */
(20) QF_INT_LOCK(); /* lock interrupts again to advance the link */
(21) t = t->next;
(22) QF_INT_UNLOCK();
```

- (1) 在访问时间事件链表之前，中断被锁定。

- (2) 内部QF变量QF_timeEvtListHead_保存链表的头部。

- (3) 循环持续直到到达链表末尾（参见图7.7）。

- (4) 每个时间事件的递减计数器被减一。当计数器达到零时，时间事件过期。

- (5) 'interval'成员仅在周期性时间事件中为非零值。

- (6) 周期性时间事件的递减计数器简单地重置为间隔值。时间事件在列表中保持武装状态。

- (7) 否则时间事件是单次触发的，必须通过从列表中移除来解除武装。

- (8-13) 这些代码行实现了从双向列表中移除链接的标准算法。

- (14) 时间事件通过向'prev'链接写入`NULL`在内部标记为已解除武装。

- (15) 链表的簿记工作完成后，可以解锁中断。

- (16) 时间事件将自身发布到活动对象的事件队列。

- (17) 当时间事件在此刻不超时时，采用else分支。

- (18) 可以解锁中断。

- (19) 在许多CPU上，中断解锁仅在下一条机器指令时生效，这里恰好是一条中断锁定指令（第(20)行）。对volatile 'dummy'变量的赋值需要几条机器指令，编译器无法将其优化掉。这确保了中断确实被解锁，从而保持中断延迟较低。

| 注意 |
|---|
| 临界区仅持续一个时间事件，而不是整个列表。 |

- (20) 中断再次被锁定以进行另一轮循环。

- (21) 链接推进到列表中的下一个定时器。

- (22) 在函数返回之前解锁中断。

#### 7.7.3 对时间事件进行武装和解除武装

清单7.20显示了用于武装时间事件的辅助函数QTimeEvt_arm_()。该函数在宏QTimeEvt_postIn()和QTimeEvt_postEvery()内部使用，分别用于武装单次触发或周期性时间事件。

```
Listing 7.20 QTimeEvt_arm_() (file <qp>/qpc/qf/source\qte_arm.c)

void QTimeEvt_arm_(QTimeEvt *me, QActive *act, QTimeEvtCtr nTicks) {
    QF_INT_LOCK_KEY_
    Q_REQUIRE((nTicks > (QTimeEvtCtr)0)); /* cannot arm a timer with 0 ticks */
    && ((QEvent *)me)->sig >>= (QSignal)_USER_SIG)/valid signal */
(1)      if (me->prev == (QTimeEvt *)0)      /* active event must NOT be used */
         me->ctr   = (QActive *)0));       /* active object must be provided */
(2)      me->prev = me;
         me->act   = act;                  /* mark the timer in use */
         QF_INT_LOCK();
(3)      me->next = QF_timeEvtListHead_;
(4)      if (QF_timeEvtListHead_ != (QTimeEvt *)0) {
(5)          QF_timeEvtListHead_->prev = me;
(6)      }
         QF_timeEvtListHead_ = me;
         QF_INT_UNLOCK();
}
```

- 1. 前置条件包括检查时间事件未被占用。已占用的时间事件始终将‘prev’指针设置为非NULL值。

- 2. ‘prev’指针初始化为指向自身，以标记时间事件正在使用（另见图7.7）。

- 3. 中断被锁定以将时间事件插入链表。请注意，在此之前时间事件未武装，因此不会因异步时钟处理而意外改变。

- 3-6. 这些代码行实现了在头部位置向双向列表插入链接的标准算法。

清单7.21显示了用于显式解除武装时间事件的函数QTimeEvt_disarm()。

```
Listing 7.21 QTimeEvt_disarm()
(file <qp>/qpc/qf/source/qte_disarm.c)

uint8_t QTimeEvt_disarm(QTimeEvt *me) {
    uint8_t bArmed;
    QF_INT_LOCK_KEY_;
    QF_INT_LOCK();
(1)     if (me->prev != (QTimeEvt *)0) {    /* is the time event actually armed? */
(2)         bArmed = (uint8_t)1;
(3)         if (me == QF_timeEvtListHead_) {
(4)             QF_timeEvtListHead_ = me->next;
        }
}
(5)     else {
(6)         if (me->next != (QTimeEvt *)0) {    /* not the last in the list? */
(7)             me->next->prev = me->prev;
(8)             me->prev->next = me->next;
(9)             me->prev = (QTimeEvt *)0;       /* mark the time event as disarmed */
                    /* the time event was not armed */
(10)        } else {
                    wasArmed = (uint8_t)0;
                    QF_INT_UNLOCK();
                    return wasArmed;
                }
            }
```

- (1) 立即建立临界区。

- (2) 如果'prev'指针不为NULL，则时间事件仍处于武装状态。

- (3-8) 这些代码行实现了从双向列表中移除链接的标准算法（另请参阅清单7.19(8-13)）。

- (9) 时间事件通过向'prev'链接写入NULL在内部标记为已解除武装。

- (10) 函数返回状态：如果在调用时时间事件仍处于武装状态，则返回1；如果在调用函数QTimeEvt_disarm()之前时间事件已被解除武装，则返回0。换句话说，返回值1确保调用者该时间事件未被发布且永远不会被发布，因为解除武装立即生效。相反，返回值0告知调用者该时间事件已被发布到接收器活动对象的事件队列，并已自动解除武装。

QTimeEvt_disarm()返回的状态信息在状态机设计中可能很有用。例如，考虑图7.8所示的状态机片段。进入“stateA”的动作武装一个单次触发时间事件me->timer1。到期时，时间事件生成信号TIMER1，导致某些内部或常规转换。然而，另一个事件（例如BUTTON_PRESS）触发转换到“stateB”。事件BUTTON_PRESS和TIMER1本质上设置为相互竞争，因此它们可能在非常接近的时间到达。特别是，当BUTTON_PRESS事件到达时，TIMER1事件可能会紧随其后，并且也可能被排队。如果发生这种情况，状态机将接收两个事件。例如，如果下一个状态尝试将时间事件用于不同目的，这可能会成为一个问题。

图7.8显示了解决方案。从“stateA”退出的动作将QTimeEvt_disarm()的返回值存储在扩展状态变量me->g1中。随后，该变量用作“stateB”中转换TIMER1的守护条件。仅当me->g1标志被设置时，守护条件才允许转换。然而，当标志为零时，意味着TIMER1事件已被发布。在这种情况下，TIMER1事件仅设置标志，否则被忽略。只有在下一个TIMER1实例中，才在“stateB”中请求真正的超时事件。

![](img/7492738fd56bd2632c3f3134e0cf0873_392_0.png)

图7.8：重用单次触发时间事件。

### 7.8 原生QF事件队列

许多RTOS原生支持消息队列，这些队列提供了活动对象事件队列所需功能的超集。QF从一开始就设计为便于集成此类外部消息队列。然而，如果不存在此类支持，或者可用的实现效率低下或不足，QF提供了一个强大且高效的原生事件队列，您可以轻松将其适应几乎任何底层操作系统或内核。

原生QF事件队列有两种变体，它们共享相同的数据结构（QEQueue）和初始化，但在行为上有显著差异。第一种变体是专门为活动对象设计和优化的事件队列（参见第7.8.3节）。该实现省略了传统消息队列通常支持的几个功能，例如可变大小消息（原生QF事件队列仅存储事件指针）、在队列满时阻塞（原生事件队列在插入时不能阻塞）以及在空队列上定时阻塞（QF事件队列



block indefinitely), to name just a few. In exchange, the native QF event queue implementation is small and probably faster than any full-blown message queue of an RTOS.

The other, simpler variant of the native QF event queue is a generic “raw” thread-safe queue not capable of blocking but useful for thread-safe event delivery from active objects to other parts of the system that lie outside the framework, such as ISRs or device drivers. I explain the “raw” queue in Section 7.8.4.

#### 7.8.1 QEQueue结构

The QEQueue structure is used in both variants of the native QF event queues. Figure 7.8 shows the relationships between the various elements of the QEQueue structure and the ring buffer managed by the event queue. The available queue storage consists of the external, user-allocated ring buffer plus an extra location frontEvt inside the QEQueue structure. The QEQueue event queue holds only pointers to events (QEvent *), not the actual event instances.

![](img/7492738fd56bd2632c3f3134e0cf0873_393_0.png)

Figure 7.9: The relationship between the elements of the QEQueue structure and the ring buffer.

As indicated by the dashed lines in Figure 7.9, all outgoing events must pass through the frontEvt data member. This extra location outside the ring buffer optimizes queue operation by allowing it to frequently bypass the buffering because very often queues alternate between empty and nonempty states with just one event present in the queue at a time. In addition, the frontEvt pointer serves as a queue status indicator, whereas the NULL value of frontEvt indicates that the queue is empty. The indices head, tail, and end are relative to the ring pointer. Events are always extracted from the buffer at the tail index. New events are typically inserted at the head index. Inserting events at the head and extracting from the tail corresponds to FIFO queuing (the postFIFO() operation). QEQueue also allows inserting new events at the tail, which corresponds to LIFO queuing (the postLIFO() operation). Either way, the tail always decrements when the event is extracted, as does the head index when an event is inserted. The index 0 limits the range of the head and tail indices that must “wrap around” to end once they reach 0. The effect is a counterclockwise movement of the indices around the ring buffer, as indicated by the arrow in Figure 7.9. Other data members of the QEQueue structure include the current number of free events in the buffer (nFree) and the minimum number of free events ever present in the buffer (nMin). The nMin member tracks the worst-case queue utilization (the low-watermark of free events in the queue), which provides a valuable data point for fine-tuning the ring buffer size.

Listing 7.22 shows the declaration of the QEQueue structure. The QF_EQueueCtr data type determines the dynamic range of the queue indices and counters. It is typedef'ed to uint8_t, uint16_t, or uint32_t, depending on the macro QF_EQUEUE_CTR_SIZE. You can define the macro QF_EQUEUE_CTR_SIZE in the QF port file qf_port.h in the correct port directory. If the macro is not defined, the default size of 1 byte is assumed, which results in QF_EQueueCtr data type being typedef'ed to uint8_t (up to 255 events in the ring buffer).

**Listing 7.22 QEQueue structure (file <qp>\\qpc\\include\\qequeue.h)**

```c
#ifndef QF_EQUEUE_CTR_SIZE
#define QF_EQUEUE_CTR_SIZE 1
#endif
#if (QF_EQUEUE_CTR_SIZE == 1)
typedef uint8_t QF_EQueueCtr;
#elif (QF_EQUEUE_CTR_SIZE == 2)
typedef uint16_t QF_EQueueCtr;
#elif (QF_EQUEUE_CTR_SIZE == 4)
typedef uint32_t QF_EQueueCtr;
#else
#error "QF_EQUEUE_CTR_SIZE defined incorrectly, expected 1, 2, or 4"
#endif
```

```c
typedef struct QEventQueue {
    QEvent const **frontEvt; /* pointer to event at the front of the queue */
    QEvent const **ring;     /* pointer to the start of the ring buffer */
    QEventCtr end;           /* offset of the end of the ring buffer from the start */
    QEventCtr head;          /* offset to where next event will be inserted */
    QEventCtr tail;          /* offset of where next event will be extracted */
    QEventCtr nFree;         /* number of free events in the ring buffer */
    QEventCtr nMin;          /* minimum number of free events ever in the buffer */
} QEventQueue;
```

#### 7.8.2 QEventQueue初始化

Listing 7.23 shows the event queue initialization function QEvent_queue_init(). The function takes the preallocated contiguous storage for the ring buffer (an array of QEvent * pointers, qSto[]) and the length of the buffer qLen, which is the number of preallocated event pointers. The function sets the QEventQueue data members to emulate an empty event queue. The body of the function is not protected with a critical section because the application should never access a queue before it is initialized.

```c
void QEvent_queue_init(QEventQueue *me, QEvent const *qSto[], QEventCtr qLen) {
    me->frontEvt = (QEvent *)0; /* no events in the queue */
    me->ring = &qSto[0];
    me->end = qLen;
    me->head = (QEventCtr)0;
    me->tail = (QEventCtr)0;
    me->nFree = qLen; /* all events are free */
    me->nMin = qLen; /* the minimum so far */
}
```

Note that you can initialize an event queue with parameters qSto == NULL and qLen == 0. Such an event queue will still be able to hold one event because the frontEvt location also counts toward the queue capacity.

#### 7.8.3 原生QF活动对象队列

The QEventQueue structure is not quite complete to serve as the event queue of an active object because it does not provide any data member for implementing blocking of the active object thread when the queue is empty. Such a mechanism is always platform-specific and typically it is an operating-system primitive, such as a semaphore, a condition variable in POSIX, or a Win32 object that can be used with the WaitForSingleObject() and SetEvent() Win32 APIs.

The OS-specific blocking primitive is intentionally not included in the QEQueue structure to enable using this structure for both the active object event queue and the generic “raw” thread-safe queue discussed in the next section. Instead, the OS-specific thread-blocking primitive is included directly in the QActive structure as the data member osObject of type QF_OS_OBJECT_TYPE (Listing 7.7(9)). The macro QF_OS_OBJECT_TYPE is obviously part of the platform abstraction layer and is defined differently for different QF ports. The osObject member is initialized in the platform-specific QActive_start() function (see Listing 7.9). You can think of the native QF active object queue as the aggregate of the QEQueue structure and the QActive.osObject data member.

The interface of the active object event queue consists of three functions: QActive_postFIFO(), QActive_postLIFO(), and QActive_get_(). The implementation of these functions is located in the files qa_fifo.c, qa_lifo.c, and qa_get_.c, respectively. These files should be included in the QF port only when the port uses the native event queue. Otherwise, the functions QActive_postFIFO(), QActive_postLIFO(), and QActive_get_() should be implemented differently, perhaps with the RTOS-specific message queue.

Listing 7.24 shows how the QActive_get_() function extracts events from the queue. This function is called only from the thread routine of the active object that owns this queue (see Listing 7.8(1)). You should never call QActive_get_() from the application-level code (hence the trailing underscore in the function name).

```c
(1) QEvent const *QActive_get_(QActive *me) {
    QEvent const *e;
    QF_INT_LOCK_KEY_;
    QF_INT_LOCK_();

(2) QACTIVE_EQUEUE_WAIT_(me); /* wait for event queue to get an event */

(3) e = me->eQueue.frontEvt;

(4) if (me->eQueue.nFree != me->eQueue.end) { /* any events in the buffer? */
(5)     me->eQueue.frontEvt = me->eQueue.ring[me->eQueue.tail]; /* remove event from the tail */
(6)     if (me->eQueue.tail == (QEQueueCtr)0) { /* need to wrap to the tail? */
(7)         me->eQueue.tail = me->eQueue.end; /* wrap around */
(8)     --me->eQueue.tail;
(9)     ++me->eQueue.nFree; /* one more free event in the ring buffer */
(10) }
(11) else {
(12)     me->eQueue.frontEvt = (QEvent *)0; /* queue becomes empty */
(13)     QACTIVE_EQUEUE_EMPTY_DETACH_(me);
     QF_INT_UNLOCK_();
     return e;
}
```

- (1) The function QActive_get_() returns a read-only (const) pointer to an event that has been previously posted to the active object ‘me.’ The function always returns a valid event pointer.
- (2) In some QF ports, the function must block until an event arrives. Blocking is always a platform-specific operation and the function handles it through the platform-specific macro QACTIVE_EQUEUE_WAIT_(). Note that this macro is invoked from the critical section. The macro might unlock interrupts momentarily, but it must restore critical section before it returns. I describe the implementation of the QACTIVE_EQUEUE_WAIT_() macro for POSIX threads in Chapter 8.
- (3) At this point the queue cannot be empty anymore—it either was not empty to begin with or it just received an event after blocking. The event at the front of the queue is copied for delivery to the caller from the front event.
- (4) If not all events in the buffer are free, the buffer must contain some events.
- (5) The event pointer is copied from the tail index in the buffer to the front event.
- (6) The tail index is checked for a wraparound.
- (7) If wraparound is required, the tail index is moved to the end of the buffer. This makes the buffer circular.





- (8) 尾索引始终递减，包括在绕回之后。我选择递减尾索引（以及头索引），因为这比递增索引能带来更高效的实现。在这种情况下，绕回发生在零处而非末尾。将变量与常量零进行比较比任何其他比较都更高效。

- (9) nFree 计数器递增，以解释缓冲区中释放了一个事件。

- (10) 否则队列即将变为空。

- (11) 前事件设置为 NULL。

- (12,13) 此外，会调用平台特定的宏 QACTIVE_EQUEUE_ONEMPTY_()。该宏的作用是通知底层内核队列正在变为空，某些 QF 移植需要此操作。我展示了该宏在第 8 章讨论的协作式 "vanilla" 内核的 QF 移植以及在第 10 章介绍的抢占式运行至完成 QK 内核的 QF 移植中的实现。

Listing 7.25 展示了 QActive_postFIFO() 队列操作的实现。此函数用于将事件直接发布到接收器活动对象。直接事件发布可以从应用程序的任何部分执行，包括中断。

```
Listing 7.25 Inserting events into the event queue with QActive_postFIFO() (file <qp>/qpc/qf/source/qa_fifo.c)

void QActive_postFIFO(QActive *me, QEvent const *e) {
    QF_INT_LOCK_KEY_
    QF_INT_LOCK_();

    if (e->dynamic_ == (uint8_t)0) { /* is it a dynamic event? */
        ++((QEvent * )e)->dynamic_; /* increment the reference counter */
    }

    if (me->eQueue.frontEvt == (QEvent *)0) { /* empty queue? */
        me->eQueue.frontEvt = e; /* deliver event directly */
        QACTIVE_EQEVENT_SIGNAL(me); /* signal the event queue */
    }
    else { /* queue is not empty, insert event into the ring-buffer */
        /* the queue must be able to accept the event (cannot overflow) */
        Q_ASSERT(me->eQueue.nFree != (QEQueueCtr)0);
        /* insert event into the ring buffer (FIFO) */
(8)    me->eQueue.ring[me->eQueue.head] = e;
(9)    if (me->eQueue.head == (QEQueueCtr)0) {   /* need to wrap the head? */
(10)       me->eQueue.head = me->eQueue.end;   /* wrap around */
(11)   }
(12)   --me->eQueue.nFree;   /* update number of free events */
(13)   if (me->eQueue.nMin > me->eQueue.nFree) {
(14)       me->eQueue.nMin = me->eQueue.nFree;   /* update min so far */
   }
   QF_INT_UNLOCK_();
}
```

- (1) 整个函数体在临界区中运行。

- (2) 动态事件的引用计数递增，以解释对该事件的另一个未决引用。

> **注意**
>
> 递增引用计数是必不可少的，并且必须在每个 QActive_postFIFO() 实现中执行，包括不基于原生 QF 事件队列（例如基于 RTOS 的消息队列）的实现。

- (3) 如果前事件为 NULL，则队列为空。

- (4) 事件指针直接复制到前事件，绕过整个缓冲机制。

- (5) 此外，会调用平台特定的宏 QACTIVE_QUEUE_SIGNAL_()。该宏的作用是向等待事件队列的线程发出信号。请注意，该宏从临界区中调用。我在第 8 章中描述了 POSIX 线程的 QACTIVE_QUEUE_SIGNAL_() 宏实现。

- (6) 否则，队列不为空，因此必须将事件插入环形缓冲区。

- (7) 断言确保队列可以接受此事件。

> **注意**
>
> QF 框架将无法发布事件视为错误。此断言是事件交付保证策略的一部分。应用程序设计师有责任为手头的工作适当调整事件队列的大小。

- (8) 事件插入头索引处。这对应于 FIFO 排队策略。

- (9) 检查头索引是否需要绕回。

- (10) 如果需要绕回，则将头索引移动到缓冲区末尾。这使缓冲区变为循环缓冲区。

- (11) 头索引始终递减，包括在绕回之后。我选择递减头索引（以及尾索引），因为这比递增索引能带来更高效的实现。在这种情况下，绕回发生在零处而非末尾。将变量与常量零进行比较比任何其他比较都更高效。

- (12) nFree 计数器递减，以解释缓冲区中使用了一个事件。

- (13,14) 最后，函数更新队列的低水位 nMin。此步骤对于队列的正确运行不是必需的，但低水位为事件队列的适当调整提供了有价值的经验数据。

QF 框架还提供 QActive_postLIFO() 队列操作。我不讨论代码（位于文件 <qp>/qp/qf/source/qa_lifo.c 中），因为它与 QActive_postFIFO() 非常相似，只是事件插入到尾索引处。

#### 7.8.4 “原始”线程安全队列

QEQueue 结构可以直接用作原生 QF“原始”线程安全队列。“原始”线程安全队列的基本操作是 QEqueue_postFIFO()、QEqueue_postLIFO() 和 QEqueue_get()。这些函数都不能阻塞。这种类型的队列用于延迟事件（参见第 7.5.4 节），也非常适合将事件从活动对象传递到 ISR，如清单 7.26 所示。

#### 清单 7.26 使用“原始”线程安全队列向 ISR 发送事件

```
Listing 7.26 Using the "raw" thread-safe queue to send events to an ISR

/* Application header file ------------------------------------------------*/
#include "queue.h"

(1) extern QEvent APP_iserQueue;       /* global "raw" queue */

(2) typedef struct ISR_EvtTag {        /* event with parameters to be passed to the ISR */
    QEvent super;
    ...
} ISR_Evt;

/* ISR module ------------------------------------------------------------*/
(3) QEvent *APP_iserQueue;             /* definition of the "raw" queue */
void interrupt myISR(void) {
    QEvent const *e;
    ...
(4)    e = QEvent_get(APP_iserQueue);   /* get an event from the "raw" queue */
(5)    if (e != (QEvent *)0) {          /* event available? */
(6)        Process the event e (could be dispatching to a state machine);
(7)        QF_gc(e);                    /* explicitly recycle the event */
        ...
    }
}
/* Active object module --------------------------------------------------*/
QState MyAO_state(MyAO *me, QEvent const *e) {
    switch (e->sig) {
    ...
    case SOMETHING_INTERESTING_SIG: {
        ISR_Evt *pe = Q_NEW(ISR_Evt, ISR_SIG);
        pe->... = ...;                 /* set the event attributes */
(8)        QEvent_postFIFO(APP_iserQueue, (QEvent *)pe);
        return (QState)0;
    }
    ...
    }
    return (QState)MyAO_stateA;
}
/* main module -----------------------------------------------------------*/
static QEvent *l_iserQueueSto[10];     /* allocate a buffer for the "raw" queue */
main() {
    ...
(9)    QEvent_init(APP_iserQueue, l_iserQueueSto, Q_DIM(l_iserQueueSto)); /* initialize the "raw" queue */
    ...
}
```

- (1) 在应用程序头文件中，你声明外部“原始”事件队列，以便代码的各个部分可以访问该队列。

- (2) 在同一头文件中，你通常还会声明原始队列可以接受的所有事件类型。

- (3) 在 ISR 模块中，你定义“原始”队列对象。

- (4) 在 ISR 内部，你调用 QEventQueue_get() 来获取一个事件。

> **注意**
>
> 函数 QEventQueue_get() 内部使用代码临界区。如果你使用简单的无条件中断锁定策略（参见第 7.3.2 节），则必须小心不要在中断锁定的情况下调用 QEventQueue_get()，这在 ISR 内部可能发生。

- (5) 如果事件可用，则返回的指针不是 NULL。

- (6) 你处理该事件。请注意，你对该事件具有只读访问权限。

- (7) 处理之后，你绝不能忘记调用 QF 垃圾收集器，因为现在 QF 不再负责事件处理，你有责任确保不泄漏事件。

- (8) 在活动对象状态机中，你调用 QEventQueue_get() 来发布一个事件（动态或静态）。

- (9) 你绝不能忘记初始化“原始”队列对象，这通常在系统启动时完成。

QEventQueue 函数 QEventQueue_postFIFO()、QEventQueue_postLIFO() 和 QEventQueue_get() 的实际实现非常简单，因为不需要平台特定的宏。所有这些函数都是可重入的，因为它们通过使用代码临界区来保持队列的完整性。

### 7.9 原生 QF 内存池

在第 7.5.2 节中，我介绍了事件池的概念——一种专门用于保存事件实例的固定块大小堆。某些 RTOS 原生支持此类固定块大小堆（通常称为内存分区或内存池）。然而，许多



平台不支持。本节介绍基于 QMPool 结构的原生 QF 内存池实现。

原生 QF 内存池是通用的，可用于在应用程序中存储任何对象，而不仅仅是事件。所有原生 QF 内存池函数均可重入且具有确定性。它们可以在代码的任何部分使用，包括 ISR 中。图 7.10 说明了 QMPool 结构的各个元素与内存池管理的内存缓冲区之间的关系。

![](img/7492738fd56bd2632c3f3134e0cf0873_403_0.png)

图 7.10: QMPool 结构元素与内存缓冲区之间的关系。

原生 QF 内存池要求实际的池存储在外部分配，并在初始化时提供给池。在内部，内存池通过将内存划分为请求大小的块，并将所有未使用的内存块链接在一个单链表中（从 QMPool.free 指针开始的空闲列表）来跟踪内存。这种技术是组织类栈数据结构的标准方法，该结构仅从一端访问（LIFO）。QMPool 还使用一个巧妙的技巧，在空闲列表中链接空闲块，而无需为指针消耗额外存储。因为空闲列表中的块不用于其他任何用途，QMPool 可以将块重用为链表指针。这种用法意味着块大小必须足够大以容纳一个指针 [Laferriere 98, Labrosse 02]。清单 7.27 显示了 QMPool 结构的声明。

```
Listing 7.27 QMPool structure (file <qp>\qp\include\qmpool.h)

typedef struct QMPoolTag {
(1)    void *free;    /* the head of the linked list of free blocks */
(2)    void *start;    /* the start of the original pool buffer */
(3)    void *end;    /* the last block in this pool */
(4)    QMPoolSize blockSize;    /* maximum block size (in bytes) */
(5)    QMPoolCtr nTot;    /* total number of blocks */
(6)    QMPoolCtr nFree;    /* number of free blocks remaining */
(7)    QMPoolCtr nMin;    /* minimum number of free blocks ever in this pool */
} QMPool;
```

- (1) 在池中分配和释放块时，严格要求的唯一数据成员是空闲列表的头 'free'。其他数据成员用于使内存池操作更加健壮。

- (2,3) start 和 end 指针用作此池管理的内存块有效范围的分隔符。我专门添加了它们，以便编写断言，确保返回到池中的每个内存块都在池管理的内存范围内。

- (4) 成员 blockSize 以字节为单位保存此池的块大小。

- (5) 成员 nTot 保存池中块的总数。该成员允许我断言一个不变量：池中在任何给定时间的空闲块数量都不能超过 nTot。

- (6) 成员 nFree 保存池中当前的空闲块数量。

- (7) 成员 nMin 保存池中曾经存在的最少空闲块数量。

QMPoolSize 数据类型被 typedef 为 uint8_t、uint16_t 或 uint32_t，可通过宏 QF_MPOOL_SIZE_SIZE 进行配置。QMPoolSize 数据类型的动态范围决定了原生 QF 事件池可以管理的块的最大大小。同样，QMPoolCtr 数据类型被 typedef 为 uint8_t、uint16_t 或 uint32_t，具体取决于宏 QF_MPOOL_CTR_SIZE。QMPoolCtr 数据类型的动态范围决定了池中可以存储的块的最大数量。宏 QF_MPOOL_SIZ_SIZE 和 QF_MPOOL_CTR_SIZE 应在正确的端口目录中的 QF 端口文件 qf_port.h 中定义。如果未定义这些宏，则假设两者的默认大小均为 2，这会导致 QMPoolSize 和 QMPoolCtr 数据类型被 typedef 为 uint16_t。

#### 7.9.1 原生 QF 内存池的初始化

在使用内存池之前，必须通过调用函数 QMPool_init() 对其进行初始化，向该函数提供池存储、存储大小以及池管理的块大小。编写此函数时的一个普遍挑战是可移植性，因为存储分配本质上是机器相关的 [Kernighan 88]。也许这里最棘手的方面是连续内存缓冲区中块的正确且最佳对齐。特别是，块的对齐必须使得每个新块都可以被视为指向下一个块的指针。清单 7.28 中的代码说明了如何控制机器依赖性，代价是进行广泛但谨慎的类型转换。

> 注意
> 
> 许多 CPU 架构对指针的正确对齐有特殊要求。例如，ARM 处理器要求指针分配在可被 4 整除的地址上。其他 CPU，例如奔腾处理器，可以接受分配在奇地址上的指针，但当指针对齐在可被 4 整除的地址上时，性能会好得多。

为了获得更好的可移植性和块的最佳对齐，QF 内存池实现在内部使用了一个辅助结构 QFfreeBlock，它表示空闲块链表中的一个节点。QFfreeBlock 在文件 <qp>\qp\c\qf\source\qf_pkg.h 中声明如下：

```
typedef struct QFfreeBlockTag {
    struct QFfreeBlockTag *next;    /* link to the next free block */
} QFfreeBlock;
```

清单 7.28 使用 QMPool_init() 初始化 QF 内存池
(文件 <qp>/qpc/qf/source/qmp_init.c)

```c
void QMPool_init(QMPool *me, void *poolSto,
                 uint32_t poolSize, QMPoolSize blockSize)
{
  QFfreeBlock *fb;
  uint32_t ctr;
  uint32_t nBlocks;

  /* The memory block must be valid
   * and the poolSize must fit at least one free block
   * and the blockSize must not be too close to the top of the dynamic range
   */
  Q_REQUIRE((poolSto != (void *)0) &&
            ((uint32_t)poolSto >= (uint32_t)sizeof(QFfreeBlock)) &&
            ((uint32_t)poolSto + (QMPoolSize)sizeof(QFfreeBlock))
            > blockSize));

  /*lint -e923
   corr = (uint32_t)poolSto & ((uint32_t)sizeof(QFfreeBlock) - (uint32_t)1);
   if (corr != (uint32_t)0) {
     corr = (uint32_t)sizeof(QFfreeBlock) - corr; /* amount needed? */
     poolSize -= corr; /* reduce the available pool size */
   }
  /*lint -e826 align the head of free list at the free block-size boundary */
  me->free = (void *)((uint8_t *)poolSto + corr);
  /* round up the block size to fit an integer # free blocks, no division */
  me->blockSize = (QMPoolSize)sizeof(QFfreeBlock); /* start with just one */
  nBlocks = (uint32_t)0; /* # free blocks that fit in one memory block */
  while (me->blockSize < blockSize) {
    me->blockSize += (QMPoolSize)sizeof(QFfreeBlock);
    ++nBlocks;
  }
  blockSize = me->blockSize; /* use the rounded-up value from now on */
  /* the pool buffer must fit at least one rounded-up block */
  Q_ASSERT(poolSize >= (uint32_t)blockSize);

  /* chain all blocks together in a free-list... */
  poolSize -= (uint32_t)blockSize; /* don't link the last block to the next */
  me->nFree = (QMPoolCtr)1; /* the last block already in the pool */
  fb = (QFfreeBlock *)me->free; /* start at the head of the free list */
  while (poolSize > (uint32_t)blockSize) { /* can fit another block? */
    fb->next = fb[nBlocks]; /* point the next link to the next block */
    fb = fb->next; /* advance to the next block */
    poolSize -= (uint32_t)blockSize; /* reduce the available pool size */
    ++me->nTot; /* increment the number of blocks so far */
  }
  fb->next = (QFfreeBlock *)0; /* the last link points to NULL */
  me->nFree = me->nTot; /* all blocks are free */
  me->nMin = me->nFree; /* the minimum number of free blocks */
  me->start = poolSto; /* the original start this pool buffer */
  me->end = fb; /* the last block in this pool */
}
```

- 1. 前置条件要求指向池存储的有效指针。

- 2. 池大小必须能够容纳至少一个空闲块。之后，在对齐池存储并向上取整块大小后，此断言将被加强（参见标签 (15)）。

- 3. 参数 blockSize 不得过于接近其动态范围的上限，以避免在向上取整块大小时出现意外的回绕。

- 4. 赋给 corr 的表达式计算提供的存储 poolSto 相对于空闲块（指针）大小边界的错位。

- 5. corr 的非零值表示池存储错位。

- 6. 现在 corr 保存了对齐 poolSto 所需的修正量。

- 7. 可用池大小按修正量的大小进行了减少。

- 8. 空闲列表的头部设置在池存储的起始处，对齐到最近的空闲块边界。

(9-14) 为了实现池中所有块的对齐，我将指定的 blockSize 向上取整为 QFfreeBlock 大小的最接近的整数倍。由于空闲列表的头部已经按 QFfreeBlock 大小对齐，且所有块都是 QFfreeBlock 大小的整数倍，我可以确定每个块也都已对齐。请注意，我没有将进入 blockSize 的空闲块数量计算为 (nblocks = (blockSize + sizeof(QFfreeBlock) - 1)/sizeof(QFfreeBlock) + 1)，而是在循环中迭代计算该值。我决定这样做是为了避免整数除法，这将是整个 QP 代码库中唯一的除法。在许多 CPU 上，除法需要一个相当大的库函数，我不想引入这段代码。





- (15) 为了以下算法的正确性，池必须至少能容纳一个向上取整的块。
- (16) 最后一个内存块不链接到下一个块，因此被排除。
- (17) 池中块的总数从一开始计数，以考虑最后一个块。
- (18) 空闲块指针从空闲列表的头部开始。
- (19) 循环将所有空闲块链接成一个单链表，直到提供的缓冲区存储的末尾。
- (20) 下一个链接指向空闲块，该块大小是空闲块大小 nblocks 的整数倍，在第 13 步中计算。
- (21) 最后一个链接显式指向 NULL。
- (22,23) 最初，池中所有块都是空闲的。
- (24) 原始池缓冲区指针存储在 me->start 中。
- (25) 指向最后一个块的指针存储在 me->end 中。

#### 7.9.2 从池中获取内存块

清单 7.29 中所示的 QMPool_get() 函数实现非常直接。该函数返回指向新内存块的指针，如果池用完了块则返回 NULL。这意味着当您直接将 QMPool 用作通用内存管理器时，必须在代码中使用之前验证 QMPool_get() 返回的指针。但是，请注意，当 QF 内部将 QMPool 用作事件池时，框架会断言指针有效（参见第 7.5.2 节中的清单 7.12(3)）。QF 认为事件池中事件用完是一个错误。

```
Listing 7.29 Obtaining a block from a pool with QMPool_get()
(file <qp>\qp\qf\source\qmp_get.c)

void *QMPool_get(QMPool *me) {
QFreeBlock *fb;
QF_INT_LOCK_KEY_
QF_INT_LOCK_();
fb = (QFreeBlock *)me->free;          /* get a free block or NULL */
if (fb != (QFreeBlock *)0) {          /* free block available? */
    me->free = fb->next;              /* adjust list head to the next free block */
    --me->nFree;                      /* one less free block */
    if (me->nMin > me->nFree) {       /* remember the minimum so far */
        me->nMin = me->nFree;
    }
}
QF_INT_UNLOCK();                      /* return the block or NULL pointer to the caller */
return fb;
```

#### 7.9.3 将内存块回收回池中

清单 7.30 显示了用于将块回收回池中的 QMPool_put() 函数。此实现中最有趣的方面是前置条件。标记 (1) 处的断言确保回收的块指针位于池管理的内存缓冲区范围内（参见图 7.10）。断言 2 检查空闲块数量小于块总数（新块即将插入池中）。

> 注意
> 
> C 标准仅在比较的指针指向同一数组时才保证有意义的指针比较，例如清单 7.30 中的前置条件 (1)。严格来说，只有当指针 'b' 确实在范围内时才是这种情况。当指针 'b' 超出范围时，比较可能没有意义，理论上前置条件可能无法捕获被回收到池中的外来块。

```
Listing 7.30 Recycling a block back to the pool with QMPool_put()
(file <qp>\qpc\qf\source\qmp_put.c)

void QMPool_put(QMPool *me, void *b) {
    QF_INT_LOCK_KEY_
(1)    Q_REQUIRE((me->start <= b) && (b < me->end))    /* must be in range */
(2)    && (me->nFree < me->nTot));    /* # free blocks must be < total */
    QF_INT_UNLOCK();
    ((QFreeBlock *)b)->next = (QFreeBlock *)me->free;    /* link into free list */
    me->free = b;            /* set as new head of the free list */
    ++me->nFree;              /* one more free block in this pool */
    QF_INT_UNLOCK();
}
```

### 7.10 原生 QF 优先级集

原生 QF 优先级集通常用于表示最多 64 个元素（编号 1..64）的集合。例如，您可以使用这样的集合来表示 GPS 卫星组（编号 1..32）或任何其他元素。该集合提供插入、删除和测试元素以及确定集合中最大编号元素的确定性且高效的操作。后一种操作对于快速找出准备运行的最高优先级活动对象非常有帮助，我将其用于协作式“香草”内核中（参见下一节 7.11）以及抢占式运行至完成 QP 内核中（参见第 10 章）。QF 优先级集实现改编自 [Bal Sathe 88 and Labrosse 02] 中描述的算法。清单 7.31 显示了 QPSet64 数据结构的声明。

```
Listing 7.31 QPSet64 structure
typedef struct QPSet64tag {
    uint8_t bytes;    /* condensed representation of the priority set */
    uint8_t bits[8];  /* bitmasks representing elements in the set */
} QPSet64;
```

![](img/7492738fd56bd2632c3f3134e0cf0873_410_0.png)

图 7.11: QPSet64.bits[] 与 QPSet64.bytes 之间的依赖关系。

图 7.11 以图形方式总结了 QPSet64 数据成员的语义。数组 QPSet64.bits[8] 的位与集合元素的对应关系如下：

```
QPSet64.bits[0] represent elements 1..8
QPSet64.bits[1] represent elements 9..16
...
QPSet64.bits[7] represent elements 57..64
```

此外，为了加快对位掩码的访问，位掩码的冗余摘要存储在成员 QPSet64.bytes 中，位的语义如下：

```
bit 0 in QPSet64.bytes is 1 when any bit in QPSet64.bits[0] is 1
bit 1 in QPSet64.bytes is 1 when any bit in QPSet64.bits[1] is 1
...
bit 7 in QPSet64.bytes is 1 when any bit in QPSet64.bits[7] is 1
```

使用这种数据表示，集合上的所有操作都快速且确定性，这意味着无论集合中有多少个元素，操作始终执行相同数量的 CPU 周期。所有 QPSet64 操作都作为宏实现为“内联”，以避免函数调用的开销。

例如，确定集合是否非空非常简单：

```
#define QPSet64_notEmpty(me_) ((me_)->bytes != (uint8_t)0)
```

此外，查找集合中的最大元素是确定性的，如下所示：

```
#define QPSet64_findMax(me_, n_) do { \
    (n_) = (uint8_t) (QP_log2Lkup[(me_)->bytes] - 1); \
    (n_) = (uint8_t) (((n_) << 3) + QP_log2Lkup[(me_)->bits[n_]]); \
} while(0)
```

QPSet64_findMax() 宏假设集合 'me_' 非空。它将集合中最大元素的编号赋给参数 'n_'。该算法使用二进制对数查找表两次（参见图 7.6）：第一次在 QPSet64.bytes 位掩码中查找最大的 1 位，第二次在 QPSet64.bits[n_] 位掩码中查找以确定位掩码中的最大 1 位。最大的集合元素是查找返回的位编号（1..8 范围内的数字）加上索引乘以 8 的组合，以考虑 bits[] 数组中的字节位置。

将元素 'n_' 插入集合 'me_' 的实现如下：

```
#define QPSet64_insert(me_, n_) do { \
(me_)->bits[QP_div8Lkup[n_]] |= QP_pwr2Lkup[n_]; \
(me_)->bytes |= QP_pwr2Lkup[QP_div8Lkup[n_] + 1]; \
} while(0)
```

最后，这是从集合 'me_' 中删除元素 'n_' 的宏：

```
#define QPSet64_remove(me_, n_) do { \
(me_)->bits[QP_div8Lkup[n_]] &= QP_invPwr2Lkup[n_]; \
if ((me_)->bits[QP_div8Lkup[n_]] == (uint8_t)0) { \
(me_)->bytes &= QP_invPwr2Lkup[QP_div8Lkup[n_] + 1]; \
} \
} while(0)
```

### 7.11 原生协作式“香草”内核

QF 包含一个简单的协作式“香草”内核，其工作原理如我在第 6 章第 6.3.7 节中所述。“香草”内核实现在两个文件中：位于 <qp>/qp/include\ 目录中的 qvanilla.h 头文件和位于 <qp>/qp/qf\source\ 目录中的 qvanilla.c 源文件。

“香草”内核通过在无限循环中不断轮询所有活动对象的事件队列来运行。内核始终选择准备运行的最高优先级活动对象，即具有非空事件队列的最高优先级活动对象（参见第 6 章中的图 6.8）。调度程序在名为 QF_readySet_ 的优先级集中维护应用程序中所有事件队列的全局状态。如图 7.12 所示，QF_readySet_ 表示系统中所有非空事件队列的“就绪集”。例如，元素编号 'p' 存在于就绪集中，当且仅当优先级为 'p' 的活动对象的事件队列非空。使用这种表示，将事件发布到优先级为 'p' 的空队列会将元素编号 'p' 插入到 QF_readySet_ 集合中。相反，从优先级为 'q' 的队列中检索最后一个事件会从就绪集 QF_readySet_ 中删除元素编号 'q'。





图 7.12: 表示 QF_readySet_ 优先级集中所有事件队列的状态。

#### 7.11.1 qvanilla.c 源文件

清单 7.32 显示了“香草”内核的完整实现。

```
Listing 7.32 The “vanilla” kernel implementation
( <qpp>/qpc/qf/source/qvanilla.c )

(1) #include "qf_pkg.h"
    #include "qassert.h"

    Q_DEFINE_THIS_MODULE(qvanilla)

/* Package-scope objects -------------------------------------------*/
(2) QFreadySet QF_readySet_; /* QF-ready set of active objects */

/*..................................................................*/
void QF_init(void) {
    /* nothing to do for the "vanilla" kernel */
}
/*..................................................................*/
(3) void QF_stop(void) {
    /* nothing to cleanup for the "vanilla" kernel */
    QF_onCleanup(); /* cleanup callback */
}
/*..................................................................*/
(4) void QF_run(void) { /* see NOTE01 */
    uint8_t p;
    QActive *a;
    QEvent const *e;
    QP_INT_LOCK_KEY_

    (5) QF_onStartup(); /* invoke the QF startup callback */
    (6) for (;;) { /* the background loop */
    (7) QF_INT_LOCK();
    (8) if (QPSet64_notEmpty(QF_readySet_)) {
    (9) QPSet64_findMax(QF_readySet_, p);
    (10) a = QP_active_[p];
    (11) QF_INT_UNLOCK();
    (12) e = QActive_get_(a); /* get the next event for this AO */
    (13) QACTIVE_DISPATCH(a, super, e); /* dispatch to the AO */
    (14) QF_gc(e); /* determine if event is garbage and collect it if so */
    (15) else { /* all active object queues are empty */
    (16) #ifdef QF_INT_KEY_TYPE
    (17) QF_onIdle(intLockKey_); /* see NOTE02 */
    (18) #endif /* QF_INT_KEY_TYPE */
        }
    }
/* QActive_start(QActive *me, uint8_t prio, ...........*/
(18) void QActive_start(QActive *me, uint8_t prio,
QEvent const *qsSto[], uint32_t qsLen,
void *qsSto, uint32_t qsSize,
QEvent const *e)
(19) {
Q_REQUIRE(((uint8_t)0 < prio) && (prio <= (uint8_t)QF_MAX_ACTIVE)
&& (stkSto != (void *)0)); /* does not need per-actor stack */
(20) (void)stkSize; /* avoid the 'unused parameter' compiler warning */
(21) QEQueue_init(&me->eQueue, qsSto, (QEQueueCtr)qsLen); /* initialize QEQueue */
(22) me->prio = prio; /* set the QF priority of this active object */
(23) QF_add(me); /* make QF aware of this active object */
QF_ACTIVE_INIT_(me->super, ie); /* execute initial transition */
/* ... */
void QActive_stop(QActive *me) {
QF_remove(me);
}
```

像每个 QF 源文件一样，qvanilla.c 文件包含更广泛的“包作用域”QF 接口 qf_pkg.h，位于 <qpc>\qc\qf\source\。qf_pkg.h 头文件包含平台特定的 QF 端口头文件 qf_port.h，但它还定义了一些仅在 QF 内部共享的内部宏和对象。

(2) QF_readySet_ 优先级集表示调度器的就绪集。
我将其声明为 volatile，以告知编译器永远不要缓存此变量，因为它可能在中断中意外更改（例如，当 ISR 发布或发布事件时）。

(3) 函数 QF_stop() 停止 QF 框架的执行。对于“香草”内核，此函数除了调用 QF_onCleanup() 回调函数以给应用程序一个清理并退出到底层操作系统的机会（例如，考虑在 DOS 上运行的“香草”内核）之外，无事可做。我在第 8 章的第 8.1.8 节中总结了所有 QF 回调函数。

(4) 应用程序从 main() 调用函数 QF_run() 以将控制权移交给框架。此函数实现了整个“香草”内核。

(5) QF_onStartup() 回调函数配置并启动中断。此函数通常在应用程序级别（在 BSP 中）实现。我在第 8 章的第 8.1.8 节中总结了所有 QF 回调函数。

(6) 这是“香草”内核的事件循环。

(7) 中断被锁定以访问 QF_readySet_ 就绪集。

(8) 如果就绪集 QF_readySet_ 不为空，“香草”内核就有事件要处理。

(9) QF 优先级集会快速发现最高优先级且非空的事件队列，如第 7.10 节所述。

(10) 活动对象指针 "a" 通过 QF 内部维护的 QF_active_[] 优先级到活动对象查找表解析。

(11) 可以解锁中断。

(12-14) 这些是活动对象线程的三个步骤（参见清单 7.8）。

(15) 当所有活动对象事件队列都为空时，将采用 else 分支，这从定义上讲是“香草”内核的空闲条件。

(16,17) “香草”内核调用 QF_onIdle() 回调函数，以给应用程序一个将 CPU 置于低功耗睡眠模式或执行其他处理（例如，软件跟踪输出；参见第 11 章）的机会。QF_onIdle() 函数通常在应用程序级别（在 BSP 中）实现。请注意，QF_onIdle() 的签名取决于您选择的临界区机制。当使用简单的“无条件中断解锁”策略时，该函数不带参数；但当使用“保存和恢复中断状态”策略时，则需要中断状态参数（参见第 7.3 节）。

**注意**

大多数 MCU 提供软件控制的低功耗睡眠模式，旨在通过对 CPU 和各种外设进行时钟门控来降低功耗。为确保安全过渡到睡眠模式，“香草”内核在中断锁定的情况下调用 QF_onIdle()。QF_onIdle() 函数必须始终在内部解锁中断，理想情况下与过渡到睡眠模式原子地进行。

(18) QActive_start() 函数在“香草”内核下初始化事件队列并启动活动对象线程。

(19) 前置条件断言提供的优先级在范围内，并且堆栈指针为 NULL，因为“香草”内核不需要每个任务的堆栈。

(20) “香草”内核使用原生 QF 事件队列 QEQueue，需要使用函数 QEQueue_init() 进行初始化。

(21) 活动对象的 QF 优先级在活动对象内部设置。

(22) 活动对象被添加到 QF 框架中。

(23) 活动对象的内部状态机被初始化。

图 7.13 显示了“香草”内核中的典型执行场景。只要有事件可用，事件循环就会调用各种活动对象以以运行至完成的方式处理事件。当所有事件队列都没有事件时，事件循环会调用 QF_onIdle() 函数，以给应用程序一个将 MCU 切换到低功耗睡眠模式的机会。“香草”内核必须在中断锁定的情况下调用 QF_onIdle()。如果在事件循环确定就绪集为空后（清单 7.32(20)），但在调用 QF_onIdle()（实际发生切换到低功耗模式的地方）之前启用了中断，则中断可能会在此确切点抢占事件循环，并且 ISR 可能会向活动对象发布新事件，从而使空闲条件失效。

由于“香草”内核的简单性质，事件循环总是在被中断的确切点恢复，因此事件循环会在事件等待处理时进入低功耗睡眠模式！MCU 将停止一段不确定的时间，直到下一个中断将其唤醒。因此，在过渡到低功耗状态之前解锁中断会为任何已启用的中断与过渡到低功耗模式之间的竞争条件打开一个时间窗口。

![](img/7492738fd56bd2632c3f3134e0cf0873_417_0.png)

## 图 7.13：在“香草”内核中进入低功耗睡眠模式。

在中断禁用的情况下进入睡眠模式会为唤醒系统带来鸡生蛋、蛋生鸡的问题，因为只有中断才能终止低功耗睡眠模式。要在“香草”内核中运行，MCU 必须允许同时进入低功耗睡眠模式和启用中断，而不会创建上述竞争条件。

许多 MCU 确实允许这种原子性过渡到睡眠模式。其他 MCU 支持多个级别的中断禁用，并可以在一个级别上禁用中断的情况下完成低功耗过渡。另一类 MCU 则不提供在中断禁用的情况下进入低功耗模式的任何方式，并需要一些不同的方法。请参阅 ESD 文章“在前台/后台系统中使用 MCU 的低功耗模式” [Samek 07b]，以了解各种流行 MCU 中安全睡眠模式过渡的概述。

#### 7.11.2 qvanilla.h 头文件

如清单 7.33 所示，qvanilla.h 头文件将“香草”内核集成到 QF 框架中。此头文件最重要的功能是将事件发布和从活动对象事件队列中移除时对就绪集（QF_readySet_）的更新编码化。





#### 清单 7.33 “vanilla”内核接口

(<qpc>/qpc/include/qvanilla.h)

```
#ifndef qvanilla_h
#define qvanilla_h

(1) #include "qqueue.h"    /* "Vanilla" kernel uses the native QF event queue */
(2) #include "qmpool.h"    /* "Vanilla" kernel uses the native QF memory pool   */
(3) #include "qpset.h"     /* "Vanilla" kernel uses the native QF priority set  */

    /* the event queue and thread types for the "Vanilla" kernel */
(4) #define QF_EQUEUE_TYPE  QEQueue

    /* native QF event queue operations */
(5) #define QACTIVE_EQUEUE_WAIT_(me_,   \
    QASSERT((me_)->eQueue.frontEvt != (QEvent *)0)

(6) #define QACTIVE_EQUEUE_SIGNAL_(me_) \
    QPSset6_insert(&QF_readySet_, (me_)->prio)

(7) #define QACTIVE_EQUEUE_ONEMPTY_(me_) \
    QPSset6_remove(&QF_readySet_, (me_)->prio)

    /* native QF event pool operations */
(8) #define QF_EPOOL_TYPE       QMPool

(9) #define QF_EPOOL_INIT(_, p, poolSto, poolSize, evtSize_) \
    QMPool_init(&(p), poolSto, poolSize, evtSize_)

(10) #define QF_EPOOL_EVENT_SIZE_(p)    ((p)->blockSize)
(11) #define QF_EPOOL_GET_(p, e_)       ((e_) = (QEvent *)QMPool_get(&(p)))
(12) #define QF_EPOOL_PUT_(p, e_)       (QMPool_put(&(p), e_))

(13) extern QPSset6 volatile QF_readySet_;   /* QF-ready set of active objects */

#endif    /* qvanilla.h */
```

- 1. “vanilla”内核使用原生 QF 事件队列，因此需要包含 qqueue.h 头文件。
- 2. “vanilla”内核使用原生 QF 内存池，因此需要包含 qmpool.h 头文件。
- 3. “vanilla”内核使用原生 QF 优先级集，因此需要包含 qpset.h 头文件。
- 4. “vanilla”内核将 QEQueue 用作活动对象的事件队列（另参见清单 7.7(8)）。
- (5) “vanilla”内核永远不会阻塞。它仅在确定事件队列中至少包含一个事件时才调用 QActive_get_()（另参见清单 7.32(12））。由于这种确定性在此类内核中成立，QACTIVE_EQUEUE_WAIT_() 宏（另参见清单 7.24(2)）断言事件队列确实非空。
- (6) 当事件被发布到空队列时，宏 QACTIVE_EQUEUE_SIGNAL_() 从 QActive_postFIFO() 和 QActive_postLIFO() 调用（另参见清单 7.25(5)）。这正是需要将活动对象的优先级插入就绪集 QF_readySet_ 的时刻。请注意，QF_readySet_ 在临界区内被修改。
- (7) 当队列即将变为空时，宏 QACTIVE_EQUEUE_ONEMPTY_() 从 QActive_get_() 调用（另参见清单 7.24(12)）。这正是需要从就绪集 QF_readySet_ 中移除活动对象优先级的时刻。请注意，QF_readySet_ 在临界区内被修改。
- (8-12) “vanilla”内核将 QMPool 用作 QF 事件池。平台抽象层 (PAL) 宏已设置为访问 QMPool 操作（另参见第 7.9 节）。
- (13) QF_readySet_ 被声明为 volatile，因为它可以在 ISR 中异步更改。

### 7.12 QP 参考手册

本书配套网站 www.quantumleaps.com/psicc2/ 提供的源代码中包含完整的“QP 参考手册”，提供 HTML 和 CHM-Help 格式（另参见图 7.14）。参考手册由 Doxygen (www.doxygen.org) 生成，Doxygen 是一个面向 C、C++、Java 及其他语言的开源文档生成系统。HTML 文档位于 <qp>\qp\doxygen\html\，而 CHM 帮助格式位于 <qp>\qp\qpc.chm。

> NOTE
> “QP/C++ 参考手册”（QP/C++ 版本）位于 <qp>\qpcpp\。

![](img/7492738fd56bd2632c3f3134e0cf0873_420_0.png)

图 7.14：“QP/C 参考手册”的屏幕截图，提供 HTML 和 CHM 帮助格式。

“QP 参考手册”非常详细。每个文件、结构（类）、函数、宏和 typedef 都有文档。Doxygen 工具在交叉引用手册方面做得非常出色，因此您可以快速查找信息。手册还包含大量示例和有用的代码片段，您可以方便地将其剪切并粘贴到自己的代码中。最后，如果您选择修改 QP 源代码，可以自行重新生成 Doxygen 文档，因为我提供了 Doxyfile。

### 7.13 总结

QF 是一个通用、可移植、可扩展、轻量级、确定性、实时框架，用于嵌入式系统。QF 支持许多高级功能，例如“零拷贝”事件管理、发布-订阅事件传递以及事件的自动垃圾回收。所有 QF 代码均使用可移植 ANSI-C 编写（QP/C++ 的情况下使用嵌入式 C++ 子集），并将处理器特定、编译器特定和操作系统特定的代码抽象到明确定义的平台抽象层 (PAL) 中。高可移植性是设计和实现 QF 时的主要关注点和挑战之一。

QF 可以在“裸机”CPU、MCU 和 DSP 上运行，完全取代传统 RTOS。该框架也可以与传统 OS/RTOS 协同工作，以利用现有的设备驱动程序、通信协议栈和传统代码。

总体而言，QF 代表了基于活动对象计算模型的一种最小且高效的实现。框架设计在内部避免了所有潜在风险或非确定性的编程技术，但并不将应用设计者仅限于实时嵌入式系统。QF 框架的内存占用很小，约为 2-4KB，其中包括 QEP 分层事件处理器，其规模与小型精简 RTOS 相当。QF 已在全球数百种商业产品中成功应用，涵盖消费电子、医疗、工业、无线、网络、研究、国防、机器人、汽车、空间探索以及许多其他应用类型。

# 移植和配置 QF

> 作为一条经验法则，软件系统在实际应用中使用并反复失败之前，通常运行不佳。
> ——David Parnas

在本章中，我将描述如何将 QF 实时框架适配到各种处理器、编译器和操作系统，这一过程称为移植。移植 QF 相对容易，因为 QF 从设计之初就考虑了可移植性。特别是，QF 包含一个明确定义的 **平台抽象层 (PAL)**，它封装了所有平台特定代码，并将其与平台无关代码清晰分开。根据所选的 RTOS/OS、CPU 架构和编译器，移植 QF 可能需要在 PAL 中编写或修改 5 到 100 行代码。

本章首先介绍构成 PAL 的文件、宏和函数。接下来，我将描述以下三个 QF 移植：

- QF 移植到 QF 内置的“vanilla”协作式内核
- QF 移植到 µC/OS-II RTOS，作为在 QF 与传统实时抢占式基于优先级的 RTOS 协同使用的示例
- QF 移植到 Linux，作为在 QF 与传统 POSIX 兼容操作系统协同使用的示例

请注意，本章讨论的 QF 移植不包括移植到 QK 抢占式内核。这是因为我将第 10 章全部用于介绍 QK。

### 8.1 QP 平台抽象层

QP 事件驱动平台的所有软件组件（例如 QEP 事件处理器和 QF 实时框架）都包含一个 PAL。PAL 是一个间接层，用于隐藏 QP 运行所在的硬件和软件环境的差异，因此 QP 源代码无需更改即可在不同环境中运行。相反，适配 QP 所需的所有更改都局限在 PAL 中。

在前面的第 7 章中，您已经看到了许多 PAL 宏，例如用于锁定和解锁中断或隐藏操作系统特定对象（如线程或事件队列）数据类型的宏。但是，抽象层不仅仅包含宏和 typedef。PAL 还包括用于存放所有平台变体的目录结构、平台特定头文件、平台特定源文件以及构建脚本或 Makefile。

### 8.1.1 构建 QP 应用程序

PAL 实际上服务于双重目的。显然，其目标是减轻移植工作量。但更重要的是，PAL 的另一个目标是简化 QP 在应用程序中的使用。

图 8.1 显示了构建 QP 应用程序的过程。每个 QP 组件只需要包含一个平台特定头文件并链接一个平台特定库。例如，要使用 QF 实时框架，您需要包含 qf_port.h 头文件，并链接特定 QP 移植目录中的 qf.lib 库文件。这再简单不过了。

> NOTE
> 所有 QP 组件均设计为以细粒度对象库的形式部署。QP 库允许链接器在链接时消除任何未引用的 QP 代码，从而自动对每个 QP 组件进行缩放，以适应广泛的应用。这种方法消除了为每个应用手动配置和重新编译 QP 源代码的需要。





你正在使用的 QP 端口由 `qf_port.h` 头文件和 QF 库文件所在的目录分支决定。第 8.1.3 节中的清单 8.1 显示了此类端口目录的一些示例。通常，你需要指示 C/C++ 编译器包含来自特定 QP 端口目录以及平台无关的包含目录 `<qp>/qcp/include` 的头文件。我强烈建议不要在源代码中硬编码包含文件的完整路径名。你应该简单地包含 QP 端口头文件（`#include "qf_port.h"`），不带任何路径。然后你指定编译器搜索 QP 端口目录中的包含文件，通常通过 `-I` 选项。

![](img/7492738fd56bd2632c3f3134e0cf0873_424_0.png)

图 8.1：构建基于 QP 的应用程序。

### 8.1.2 构建 QP 库

图 8.2 说明了构建 QF 库所需的步骤。构建其他 QP 组件（例如 QEP 或 QK）的过程基本相同。

设计的关键点在于，所有平台无关的 QF 源文件都包含与应用程序源文件相同的 qf_port.h 头文件（见图 8.2）。此时，你可以清楚地看到 PAL 扮演着双重角色：既便于 QP 的移植，也便于在应用程序中使用 QP。

![](img/7492738fd56bd2632c3f3134e0cf0873_425_0.png)

图 8.2：构建 QF 库。

图 8.2 还显示，每个 QP 组件（例如 QF）都可以包含一个平台特定的源文件（在此例中为 qf_port.c）。平台特定的源文件是可选的，许多端口不需要它。

### 8.1.3 目录和文件

PAL 使用一致的目录结构，使你可以非常轻松地找到给定 CPU、操作系统和编译器的 QP 端口。清单 8.1 显示了平台特定的 QP 代码组织。

### 清单 8.1 平台特定的 QP 代码组织

```
(1) qpc\ - QP/C 根目录（qpcp\ 用于 QP/C++）
(2) +--ports\ - 平台特定的 QP 端口
(3) | +--80x86\ - 针对 80x86 处理器的端口
(4) | +--dos\ - 带有“香草”协作内核的 DOS 端口
(5) | +--tcp101\ - 使用 Turbo C++ v.1.01 编译器的端口
(6) | +--l\ - 使用大内存模型的端口
(7) | +--dbg\ - 调试构建
(8) | +--qf.lib - QF 库
(9) | +--qep.lib - QEP 库
(10) | +--rel\ - 发布构建
(11) | +--spy\ - 监视构建（带软件插桩）
(12) | +--make.bat - 用于构建 QP 库的批处理脚本
    | +--qep_port.h - QEP 平台相关的包含文件
    | +--qf_port.h - QF 平台相关的包含文件
    | +--qs_port.h - QS 平台相关的包含文件
    +--qk\ - 针对 QK 抢占式内核的端口
    ...
    +--ucos2\ - 针对 uC/OS-II RTOS 的端口
    +--tcp101\ - 使用 Turbo C++ 1.01 编译器的端口
    +--l\ - 使用大内存模型的端口
(13) | +--ucos2\86\ - uC/OS-II v2.86 目标代码和头文件端口
    | +--src\ - 平台特定的源文件
(14) | +--qf_port.c - QF 移植到 uC/OS-II 的源文件
    | +--...
    +--linux\ - 针对 Linux 操作系统（POSIX）的端口
    +--gnu\ - 针对 GNU 编译器的端口
    | +--src\ - 端口特定的源文件
(15) | +--qf_port.c - QF 移植到 Linux 的源文件
    | +--...
    +--m3\ - 针对 Cortex-M3 处理器的端口
    +--vanilla\ - 针对“香草”协作内核的端口
    +--iar\ - 使用 IAR 编译器的端口
    | +--dbg\ - 调试构建
    | +--rel\ - 发布构建
    | +--spy\ - 监视构建（带软件插桩）
    | +--make.bat - 用于构建 QP 库的批处理脚本
    | +--qep_port.h - QEP 平台相关的包含文件
    | +--qf_port.h - QF 平台相关的包含文件
    | +--qs_port.h - QS 平台相关的包含文件
    | +--...
| | +--qk\ - 针对 QK 抢占式内核的端口
| | +--.iar\ - 使用 IAR 编译器的端口
| | +--... - 针对其他 CPU 的端口

(16) +--examples\ - 平台特定的 QP 示例
| | +--80x86\ - 针对 80x86 处理器的示例
| | +--dos\ - 带有“香草”协作内核的 DOS 示例
| | +--tcp101\ - 使用 Turbo C++ v.1.01 编译器的示例
| | +--l\ - 使用大内存模型的示例

(17) +--dpb\ - DPB 示例
| | +--dpb\ - DPB 示例
| | +--dpb.exe - 调试构建
| | +--rel\ - 发布构建
| | +--dpb.exe - 发布可执行文件
| | +--spy\ - 监视构建（带软件插桩）
| | +--dpb.exe - 监视可执行文件
| | +--DPB_DBG.MJ - 用于构建调试版本的 Turbo C++ 项目
| | +--game\ - “Fly 'n' Shoot” 游戏示例

(18) +--cortex-m3\ - 针对 Cortex-M3 处理器的示例
| | +--vanilla\ - 针对“香草”协作内核的示例
| | +--iar\ - 使用 IAR 编译器的示例
| | +--dpb\ - DPB 示例
| | +--game\ - “Fly 'n' Shoot” 游戏示例
| | +--... - 其他示例
| | +--... - 针对其他 CPU 的示例

(19) +--include\ - 平台无关的 QP 头文件
| | +--qep.h - QEP 平台无关的接口
| | +--qf.h - QF 平台无关的接口
| | +--qk.h - QK 平台无关的接口
| | +--qs.h - QS 平台无关的接口
| | +--... - 其他平台无关的 QP 头文件

(20) +--qep\ - QEP 事件处理器
| | +--source\ - QEP 平台无关的源代码（*.C 文件）
| | +--... - ...

(21) +--qf\ - QF 实时框架
| | +--source\ - QF 平台无关的源代码（*.C 文件）
| | +--... - ...

(22) +--qk\ - QK 抢占式内核
| | +--source\ - QK 平台无关的源代码（*.C 文件）
| | +--... - ...

(23) +--qs\ - QS 软件跟踪
| | +--source\ - QS 平台无关的源代码（*.C 文件）
| | +--... - ...
```

- (1) 诸如 QP/C 和 QP/C++ 之外的每个 QP 版本都位于单独的目录分支中，此后称为 QP 根目录。设计的关键在于，QP 根目录可以“插入”到分层文件系统的任何分支中，你可以移动 QP 根目录，甚至可以拥有多个 QP 根目录版本。你也可以自由选择 QP 根目录的名称，尽管我建议 QP/C 的目录名为 `<qp>\qp\c\`，QP/C++ 的目录名为 `<qp>\qp\cpp\`。能够重定位 QP 根目录意味着 Makefiles、构建脚本、工作区或项目文件中应仅使用相对路径。

- (2) 目录 `ports\` 包含 QP 应用程序使用的平台特定头文件和库。由于可用选项数量庞大（例如 CPU 架构、编译器、操作系统和编译器选项），此目录结构最为复杂。这些选项中的每一个都表示为分层目录树中单独的嵌套级别，因此选项多维空间中的每个维度都可以独立于其他维度进行扩展。此外，每个端口的目录分支均可单独自定义，因此每个分支可以仅表示与给定 CPU、操作系统、编译器等相关的选项。

- (3) 我决定将 CPU 架构作为 `ports\` 目录中的第一级嵌套。CPU 架构示例包括 80x86、Cortex-M3、ARM、AVR、MSP430 和 M16C。请注意，只要 CPU 架构存在显著差异，就需要单独的目录。例如，尽管传统 ARM 和新的 ARM Cortex-M3 有关联，但差异足够显著，需要为 ARM 和 Cortex-M3 设置单独的目录分支。

- (4) CPU 架构下的第二级嵌套是所使用的操作系统。例如，在 80x86 架构中，QP 可以在 DOS（带有“香草”协作内核）、QK 抢占式内核、µC/OS-II RTOS 或 Linux（以及可能的其他 OS，例如 Win32）下运行。

> **注意**
>
> 目录级别的顺序反映了 QF 设计中的嵌入式侧重点。在大多数独立的 QF 应用程序中，CPU 架构通常比 RTOS/OS 更重要。对于 Linux 等通用操作系统，反向顺序（操作系统位于 CPU 架构之上）可能感觉更自然。





- (5) 在每个操作系统目录下，下一层嵌套是所使用编译器的目录。例如，DOS 移植可以使用 Turbo C++ 1.01 或 Visual C++ 1.52 进行编译。同样，带有 QK 内核的 Cortex-M3 移植可以使用 IAR、RealView 或 GNU 编译器进行编译。

- (6) 在某些移植中，编译器可以为 CPU 的各种模式生成代码。例如，DOS 下的 80x86 编译器可以生成小型、紧凑型、大型或超大型内存模型。这些不同的模式会导致不兼容的目标代码，因此每个模式都需要一个单独的分支。请注意，编译器选项层级是可选的。例如，Cortex-M3 CPU 分支不需要编译器选项层级。

- (7) 最后，QP 库可以使用不同的编译时开关和优化选项进行编译。例如，`dbg` 目录保存 Debug 配置，其中包含符号调试信息。

- (8) 每个特定的构建目录包含 QP 库文件。实际库名称应符合特定平台使用的命名约定。例如，在 Linux 上，库通常命名为 `lib????.a`（例如，`libqep.a`、`libqf.a` 等）。

- (9) `rel` 目录保存 Release 配置，该配置通常不包含调试信息，但可能会使用激进的优化以获得最佳性能。

- (10) `spy` 目录保存 Spy 配置，该配置使用 QS 软件跟踪插桩（参见第 11 章）。

- (11) 标准 QP 移植通常包含一个简单的 `make.bat` 脚本或 `Makefile`，用于构建移植的所有 QP 库。您通常可以通过向 `make.bat` 脚本或 `Makefile` 提供目标来选择构建配置。默认目标是 "dbg"。其他可能的目标是 "rel" 和 "spy"。表 8.1 总结了 `make.bat` 脚本或 `Makefile` 接受的目标。

## 表 8.1：make.bat 脚本或 Make 接受的构建目标

| 构建配置 | 构建命令 |
|---|---|
| Debug | make |
| Release | make rel |
| Spy | make spy |

- (12) `qf_port.h` 头文件是移植中最重要的部分。该头文件包含 PAL 宏和 `typedef` 的定义以及其他元素。我将在 8.1.5 节中详细讨论 `qf_port.h` 头文件。

- (13) 子目录 ucos2.86\ 包含 µC/OS-II v2.86 的头文件和目标文件，这些文件使用 Turbo C++ 1.01 编译器针对 80x86 进行了编译。仅提供此目录以允许您重新构建基于 QF 移植到 µC/OS-II 的示例应用程序。但是，通常您需要获取 µC/OS-II 源代码，以便为您正在使用的实际处理器重新构建它。有关 µC/OS-II 移植的更多详细信息，请参阅 8.3 节。

- (14,15) 将 QF 移植到 µC/OS-II 或 Linux 等外部 RTOS 或 OS 需要一些“胶水代码”来将 QF 框架与外部 RTOS/OS 连接起来。此源代码放置在子目录 src\ 中的文件 qf_port.c 中。

- (16) examples\ 目录包含随移植提供的应用程序示例。examples\ 分支的结构与 ports\ 目录的结构非常相似，只是为各种示例应用程序增加了一级。

- (17) 例如，dpp\ 目录包含针对特定移植的“哲学家就餐问题”应用程序示例。我将在第 9 章中描述 DPP 测试应用程序。

- (18) dpp\dbg\ 目录包含 DPP 应用程序构建的 Debug 配置的目标文件和可执行文件。

- (19) include\ 目录包含与平台无关的头文件。构建应用程序时，您始终需要将此目录包含在编译器的搜索路径中。

- (20-23) 每个 QP 组件的与平台无关的源代码位于单独的目录中。仅在重新构建 QP 库时才需要这些源文件，但构建应用程序时不需要将这些目录包含在编译器的搜索路径中。

#### 8.1.4 qep_port.h 头文件

头文件 qep_port.h 对 QP 的 QEP 事件处理器组件进行适配和配置。我已在第 4 章的 4.8 节中讨论过此头文件。但是，qep_port.h 还提供影响所有其他 QP 组件的宏和 typedef。因此，为了 PAL 描述的完整性，我决定在此处再次包含对这个重要头文件的说明。

```
Listing 8.2 The qep_port.h header file

#ifndef qep_port_h
#define qep_port_h

(1) #define Q_ROM ???? /* special keyword used for ROM objects */
    /* special pointer variant for accessing const objects in ROM */
(2) #define Q_ROM_VAR ????
    /* platform-specific access to constant data bytes in ROM */
(3) #define Q_ROM_BYTE(rom_var_) ?????

(4) #define Q_SIGNAL_SIZE ? /* size of the QSignal data type */

(5) #include <stdint.h> /* WG14/N843 C99 Standard, Section 7.18.1.1 */
    /* exact-width integer types */
(6) typedef signed char int8_t; /* signed 8-bit integer */
(7) typedef signed int16_t; /* signed 16-bit integer */
(8) typedef signed long int32_t; /* signed 32-bit integer */
(9) typedef unsigned char uint8_t; /* unsigned 8-bit integer */
(10) typedef unsigned short uint16_t; /* unsigned 16-bit integer */
(11) typedef unsigned long uint32_t; /* unsigned 32-bit integer */

(12) #include "qep.h" /* QEP platform-independent public interface */
#endif /* qep_port_h */
```

- (1) Q_ROM 宏允许强制将常量对象（如查找表、常量字符串等）放置在 ROM 而非宝贵的 RAM 中。在具有哈佛架构的 CPU 上（例如 8051 或 Atmel AVR），代码空间和数据空间是分开的，并通过不同的 CPU 指令访问。各种编译器通常提供特定的扩展关键字来指定代码或数据空间，例如 IAR 8051 编译器中的 "__code" 扩展关键字。您不需要提供此宏，在这种情况下，它将在 `qep.h` 与平台无关的头文件中定义为空。

- (2) 宏 Q_ROM_VAR 指定用于访问 ROM 对象的指针类型，因为许多编译器为访问各种内存中的对象提供不同大小的指针。分配在 ROM 中的常量对象通常要求使用特定大小的指针（例如 `far` 指针）来访问 ROM 对象。有效的 Q_ROM_VAR 宏定义示例是 `__far`（Freescale HC(S)08 编译器）。您不需要提供此宏，在这种情况下，它将在 `qep.h` 与平台无关的头文件中定义为空。

**NOTE**

请注意，宏 Q_ROM 和 Q_ROM_VAR 指的是对象声明的不同部分。宏 Q_ROM 指定用于分配对象的 ROM 内存类型。这允许编译器为具有哈佛架构的 CPU 生成访问此类 ROM 对象的不同指令。另一方面，宏 Q_ROM_VAR 指定用于访问 ROM 数据的指针大小（例如 "far" 指针），因此它仅指对象地址的大小，而不是对象本身。Q_ROM_VAR 宏对于冯·诺依曼机很有用。

如果您未定义宏 Q_ROM 或 Q_ROM_VAR，qep.h 头文件将提供默认的空定义，这意味着不需要特殊的扩展关键字即可正确分配和访问常量对象。

- (3) 宏 Q_ROM_BYTE() 封装了一种从给定 ROM 地址检索数据字节的自定义机制，这对于某些针对哈佛架构 CPU 的编译器（例如面向 AVR 的 GCC）很有用。当数据空间和程序空间需要不同的机器指令时，某些编译器无法生成访问分配在程序空间（ROM）中的数据的代码，即使编译器可以将常量分配在 ROM 中。对于此类编译器，解决方法是显式添加自定义汇编代码以访问分配在程序空间中的数据。Q_ROM_BYTE() 宏确实仅用于特殊情况，您通常不需要定义它。QF 提供的默认值假设编译器能够正确访问 ROM 中的数据对象。

- (4) 宏 Q_SIGNAL_SIZE 配置事件信号（QSignal 数据类型）的大小。如果未定义该宏，qep.h 中将选择默认的 1 字节。有效的 Q_SIGNAL_SIZE 值 1、2 或 4 分别对应



QSignal 分别对应 uint8_t、uint16_t 和 uint32_t。QSignal 数据类型决定了应用程序中信号数值的动态范围。Q_SIGNAL_SIZE 的默认值为 1（256 个信号）。

- (5) 移植 QEP 和任何其他 QP 组件需要提供与所使用的 CPU 和编译器选项一致的 C99 标准精确宽度整数类型。对于较新的 C 和 C++ 编译器，你可以直接包含编译器厂商提供的标准头文件 <stdint.h>。

- (6-11) 对于不提供 <stdint.h> 头文件的预标准编译器，你需要 typedef QP 中使用的六种基本精确宽度整数类型。查阅编译器文档，找出哪些基本 C 数据类型的组合映射到 C99 标准整数类型。还要注意，映射可能取决于你使用的编译器选项（例如，内存模型）。

- (12) 平台特定的头文件 qep_port.h 必须包含平台无关的头文件 qep.h。

#### 8.1.5 qf_port.h 头文件

qf_port.h 头文件包含用于移植和配置 QF 实时框架的 PAL 宏、typedef、包含文件以及常量的定义。这是整个 QP PAL 中远远最复杂、最重要的文件。

清单 8.3 展示了 qf_port.h 头文件的一般布局。请注意，为了完整性，我将所有元素都放入了这个示例文件中，尽管文件中的某些部分是互斥的。在清单后面的文本中，我阐明了每个 qf_port.h 部分的用途，并解释了何时应该使用它。本章后面描述的具体 QF 端口提供了有效 qf_port.h 头文件的示例。

| Listing 8.3 qf_port.h 头文件 |
| --- |
| #ifndef qf_port.h |
| #define qf_port.h |
| |
| /* Types of platform-specific QActive data members ****************/ |
| (1) #define QF_BQUEUE_TYPE ??? |
| (2) #define QF_OS_OBJECT_TYPE ??? |
| (3) #define QF_THREAD_TYPE ??? |
| /* Base class for derivation of QActive ****************************************************************/ |
| (4) #define QF_ACTIVE_SUPER_ |
| (5) #define QF_ACTIVE_CTOR_(me_, initial_) ???? |
| (6) #define QF_ACTIVE_INIT_(me_, e_) |
| (7) #define QF_ACTIVE_DISPATCH_(me_, e_) |
| (8) #define QF_ACTIVE_STATE_ |
| /* The maximum number of active objects in the application ****************************************************************/ |
| (9) #define QF_MAX_ACTIVE ???? |
| /* Various object sizes within the QF framework ****************************************************************/ |
| (10) #define QF_EVENT_SIZ_SIZE 2 |
| (11) #define QF_QUEUE_CTR_SIZE 1 |
| (12) #define QF_MPOOL_SIZ_SIZE 2 |
| (13) #define QF_MPOOL_CTR_SIZE 2 |
| (14) #define QF_TIMEEVT_CTR_SIZE 2 |
| /* QF critical section mechanism ****************************************************************/ |
| (15) #define QF_INT_KEY_TYPE ???? |
| (16) #define QF_INT_LOCK(key_) ???? |
| (17) #define QF_INT_UNLOCK(key_) ???? |
| /* Include files used by this QF port ****************************************************************/ |
| /* underlying OS/RTOS/Kernel interface */ |
| (18) #include <????> |
| (19) #include "qep_port.h" /* native QF event-queue */ |
| (20) #include "queue.h" /* native QF memory-pool */ |
| (21) #include "qmpool.h" /* native QF "vanilla" kernel */ |
| (22) #include "vanilla.h" |
| (23) #include "qf.h" /* platform-independent QF interface */ |
| /* Interface used only inside QF, but not in applications */ |
| /* Active object event queue operations */ |
| (24) #define QACTIVE_EQUEUE_WAIT(me_) ???? |
| (25) #define QACTIVE_EQUEUE_SIGNAL(me_) ???? |
| (26) #define QACTIVE_EQUEUE_ONEMPTY_TYPE(me_) ???? |
| /* QEvent pool operations */ |
| (27) #define QF_EPOOL_TYPE ???? |
| (28) #define QF_EPOOL_INIT(p_e_, poolSize_, evtSize_) ???? |
| (29) #define QF_EPOOL_EVENT_SIZE(p_) ???? |
| (30) #define QF_EPOOL_GET(p_e_, e_) ???? |
| (31) #define QF_EPOOL_PUT(p_e_, e_) ???? |
| /* Global objects required by the QF port ****************************************************************/ |
| extern ????; |
| .. |
| #endif |
| /* qf_port.h */ |

## 平台特定 QActive 数据成员的类型

仅当将 QF 移植到外部 OS/RTOS 时才需要此部分。所有独立的 QF 端口，例如移植到原生“vanilla”协作内核或 QK 抢占式内核，都不需要此部分。

- (1) 你必须告诉 QF 活动对象事件队列的数据类型。事件队列可以使用 RTOS/OS 的消息队列实现。但如果底层 RTOS/OS 不提供足够的队列，也可以使用原生 QF 事件队列 QEqueue 类型。

- (2) 当底层 OS 不提供足够的队列设施，因此必须使用原生 QF 队列 QEqueue 时，QF_OS_OBJECT_TYPE 数据成员是必需的。在这种情况下，QF_OS_OBJECT_TYPE 数据成员保存一个操作系统特定的原语，以便在队列为空时高效阻塞原生 QF 事件队列。第 8.4 节“符合 POSIX 标准的常规 OS（Linux）”提供了指定 QF_OS_OBJECT_TYPE 数据类型的示例。

- (3) 数据类型 QF_THREAD_TYPE 保存与活动对象关联的线程句柄。

## 用于派生 QActive 的基类

仅当你希望从不同于默认值 QHsm 的类派生 QActive 基类时才需要此部分。此部分中的宏允许你用自己的事件处理器替换 QEP 组件。此段中定义的宏通常不应在应用程序中使用。我采用的命名约定是此类宏名称以下划线结尾，你应将其视为在应用程序代码中避免使用它们的危险信号。

- (4) 宏 QF_ACTIVE_SUPER_ 指定用于派生活动对象的最终基类。此宏允许你为 QActive 定义任何基类，只要该基类支持状态机接口（参见第 3 章“通用状态机接口”）。如果你不提供此宏，QF 将默认使用 QHsm 基类。

- (5) 宏 QF_ACTIVE_CTOR_() 指定基类构造函数的名称。

- (6) 宏 QF_ACTIVE_INIT_() 指定基类 init() 函数的名称。

- (7) 宏 QF_ACTIVE_DISPATCH_() 指定基类 dispatch() 函数的名称。

- (8) 宏 QF_ACTIVE_STATE_ 指定基类构造函数参数的类型。

> > 注意
> 在 QF 的 C++ 版本中，不需要宏 QF_ACTIVE_CTOR_()、QF_ACTIVE_INIT_() 和 QF_ACTIVE_DISPATCH_()。与提供这些宏相反，使用 QF_ACTIVE_SUPER_ 指定的基类必须提供与 QHsm 类接口兼容的构造函数、init() 和 dispatch() 成员函数。

## 应用程序中活动对象的最大数量

- (9) 宏 QF_MAX_ACTIVE 确定活动对象的最大数量，同时也是系统中活动对象的最大优先级。目前 QF_MAX_ACTIVE 不能超过 63。将 QF_MAX_ACTIVE 定义为 8 或更小，可使原生“vanilla”调度器、QK 调度器和 QF_publish() 函数的性能略有提升。

> > 注意
> 你需要始终在 QF 端口级别定义 QF_MAX_ACTIVE，因为 QF 不提供默认值。

## QF 框架内各种对象的大小

此部分定义了 QF 框架内各种对象的大小。此部分中的所有宏都有指定的默认值，因此如果默认值足够，你不需要定义这些宏。

- (10) 宏 QF_EVENT_SIZ_SIZE 确定 QF 中事件大小表示的大小（以字节为单位）。有效值：1、2 或 4；默认值 2。

- (11) 宏 QF_QUEUE_CTR_SIZE 确定原生 QF 事件队列实现中使用的环形缓冲区计数器的大小（以字节为单位）。有效值：1、2 或 4；默认值 1。

- (12) 宏 QF_MPOOL_SIZ_SIZE 确定原生 QF 内存池中块大小表示的大小（以字节为单位）。有效值：1、2 或 4；默认值 2。

- (13) 宏 QF_MPOOL_CTR_SIZE 确定原生 QF 内存池中块计数器表示的大小（以字节为单位）。有效值：1、2 或 4；默认值 2。

- (14) 宏 QF_TIMEEVT_CTR_SIZE 确定 QTimeEvt 结构体中时间事件计数器表示的大小（以字节为单位）。有效值：1、2 或 4；默认值 2。

## QF 临界区机制

此部分定义了 QF 框架内使用的临界区机制，你始终需要提供它。有关 QF 中临界区的详细讨论，请参阅第 7 章中的第 7.3 节“QF 中的临界区”。

- (15) 宏 QF_INT_KEY_TYPE 定义“中断键”变量的数据类型，该变量保存中断状态。当你定义此宏时，你向 QF 框架指示使用“保存和恢复中断状态”策略。相反，当你不定义此宏时，QF 框架假设使用“无条件锁定和解锁中断”策略。

- (16) 宏 QF_INT_LOCK() 封装了中断锁定机制。该宏接受一个参数，用于保存中断锁定状态。如果你使用简单的“无条件锁定和解锁中断”策略，则不使用该参数。

- (17) 宏 QF_INT_UNLOCK() 封装了中断解锁机制。该宏接受一个参数，用于从中恢复中断锁定状态。如果你使用简单的“无条件锁定和解锁中断”策略，则不使用该参数。

## 此 QF 端口使用的包含文件

在此部分中，你包含此特定 QF 端口实际使用的头文件。请注意，你通常不会同时包含此部分列出的所有文件。

- (18) 你包含此 QF 端口所基于的底层操作系统、RTOS 或内核的头文件。如果你使用简单的协作“vanilla”内核，则需要包含 qvanilla.h 头文件（参见


第8.2节)。如果使用QK抢占式内核，需要包含qk_port.h头文件（参见第10章）。

- (19) 如果从QHsm或QSsm派生QActive，则需要包含qep_port.h头文件（参见第8.1.4节）。由于QHsm基类是默认类，大多数情况下都需要包含qep_port.h。

如果选择用自己的事件处理器替换QEP，则需要包含qevent.h头文件，而非qep_port.h。此外，可能还需要包含<stdint.h>头文件，并定义清单8.2中描述的宏。

- (20) 如果为活动对象使用原生QF事件队列，则需要包含qqueue.h头文件。如果应用程序使用"原生"线程安全队列（参见第7章第7.8.4节）或通过QActive_defer() / QActive_recall()机制进行事件延迟（参见第7章第7.5.4节），则可能还需要包含qevque.h。

- (21) 如果为事件池使用原生QF内存池，则需要包含qmpool.h头文件。如果应用程序使用原生QF内存池分配内存（参见第7章第7.9节），则可能还需要包含qmpool.h。

- (22) 仅在使用原生QF"香草"内核时才需要包含qvanilla.h头文件。请注意，qvanilla.h已包含qqueue.h、qmpool.h和qpset.h，因此无需重复包含。

- (23) 始终需要包含与平台无关的QF头文件qf.h。通常，应将qf.h作为最后包含的头文件，因为它通常依赖于其他头文件。例如，QActive中操作系统相关数据成员的类型定义必须在qf.h中位于QActive类声明之前定义。

## 仅在QF内部使用，而非应用程序中使用的接口

在此行以下，需指定仅在QF内部使用的PAL元素，以便将框架源代码适配到特定平台。这些元素通常不用于应用程序。我采用的命名约定是将此类内部元素以下划线结尾，您应将其视为危险信号，以避免在应用程序代码中使用它们。

## 活动对象事件队列操作

仅在将原生QF活动对象事件队列与传统阻塞式操作系统或RTOS一起使用时，才需要本节。第7章“原生QF活动对象队列”解释了这些宏在QF源代码中使用的上下文。

- (24) 宏QACTIVE_EQUEUE_WAIT_()封装了阻塞原生QF事件队列的机制。请注意，此宏从临界区调用。该宏可能会暂时解锁中断，但在返回之前必须恢复临界区。我在Linux移植（第8.3节）中提供了此宏的示例。

- (25) 宏QACTIVE_EQUEUE_SIGNAL_()封装了向等待事件队列的线程发送信号的机制。请注意，此宏从临界区调用。该宏在返回之前必须退出临界区。我在Linux移植（第8.4节）中提供了此宏的示例。

- (26) 宏QACTIVE_EQUEUE_ONEMPTY_()通知底层内核活动对象事件队列即将变为空。此类通知由第8.2节讨论的协作式“香草”内核以及第10章中介绍的抢占式运行至完成QK内核的QF移植所要求。

## QF事件池操作

仅在将QF移植到外部OS/RTOS时才需要本节。所有独立的QF移植（例如移植到原生“香草”协作内核或QK抢占式内核）均不需要本节。我在第8.3节中提供了使用μC/OS-II RTOS内存分区的本节示例。

- (27) 宏QF_EPOOL_TYPE_指定此移植中使用的事件池的数据类型。

- (28) 宏QF_EPOOL_INIT_()指定事件池对象的初始化函数。

- (29) 宏QF_EPOOL_EVENT_SIZE_()返回给定事件池的块大小。

- (30) 宏QF_EPOOL_GET_()从给定事件池获取内存块。

- (31) 宏QF_EPOOL_PUT_()将内存块回收到给定事件池。

#### 8.1.6 qf_port.c源文件

qf_port.c源文件定义了QF移植的平台特定代码。并非所有QF移植都需要此文件。事实上，只有移植到外部RTOS或OS时通常才需要一些“胶水代码”来将框架与外部OS/RTOS连接。特别是，对于简单的“香草”内核，您不需要提供任何此类“胶水代码”，因为它完全可移植且已与QF完全集成（参见第7章第7.11节）。QK抢占式内核可能需要移植，就像任何其他抢占式实时内核一样，但在这种情况下，您将移植QF而非QF（参见第10章）。同样，QK不需要qf_port.c。清单8.4显示了外部RTOS/OS的qf_port.c源文件的一般布局。

```
Listing 8.4 The qf_port.c source file

(1) #include "qf_pkg.h"
(2) #include "qassert.h"

(3) Q_DEFINE_THIS_MODULE(qf_port)
    /* Global objects ....................................................*/
    ...
    /* Local objects .....................................................*/
    ...
    ...
(4) char const Q_ROM * Q_ROM_VAR QF_getPortVersion(void) {
    static const char Q_ROM Q_ROM_VAR version[] = "4.0.00";
    return version;
}
/* ....................................................................*/
(5) void QF_init(void) {
    ...
}
/* ....................................................................*/
(6) void QF_run(void) {
    ...
}
/*..........................................................................*/
(7) void QActive_stop(void) {
    ...
}
/*..........................................................................*/
(8) void QActive_start(QActive *me,
    uint8_t prio,
    QEvent const * const QSto[], uint32_t const tSlo, /* ... */
    void *stkSto, uint32_t const stkSize, /* ... */
    QEvent const *ie) /* ... */
{
    ...
    me->prio = prio; /* ... */
    QF_add(me); /* ... */
    QF_ACTIVE_INIT_(me, ie); /* ... */
    /* Initialize the event queue object ... */
    /* Create and start the thread ... */
}
(14) void QActive_stop(QActive *me) {
    /* Cleanup me->QEQueue or me->osObject */
    /*
     * You need to define QActive_postFIFO(), QActive_postLIFO(), and
     * QActive_get() only if your QF port uses the queue facility from
     * the underlying OS/RTOS.
     */
    void QActive_postFIFO(QActive *me, QEvent const *e) {
    QF_INT_LOCK_KEY_;
    QF_INT_LOCK_();
    if (e->dynamic_ == (uint8_t)0) { /* ... */
    ++((QEvent *)e)->dynamic_; /* ... */
    }
    QF_INT_UNLOCK_();
    /* Post event pointer 'e' to the message queue ... */
    */
    void QActive_postLIFO(QActive *me, QEvent const *e) {
    QF_INT_LOCK_KEY_;
    QF_INT_LOCK_();
    if (e->dynamic_ == (uint8_t)0) { /* ... */
    ++((QEvent *)e)->dynamic_; /* ... */
    }
    QF_INT_UNLOCK_();
    /* Post event pointer 'e' ... */
    */
* accepted the event pointer.
*/
/*==========================================================
QEvent const *QActive_get_(QActive *me) {
/* Get the next event from the active object queue 'me->eQueue'.
* Block indefinitely as long as the queue is empty. Assert no errors
* in the queue operation. Return the event pointer to the caller.
*/
)
```

- (1) qf_port.c源文件被视为QF源代码的一部分，因此需要访问更广泛的“包作用域”QF接口qf_pkg.h，该文件位于<qps>\qc\qf\source\。qf_pkg.h头文件包含qf_port.h，但还定义了一些仅在QF组件内部共享的内部宏和对象。

- (2) 通常，qf_port.c源文件使用QP断言。

- (3) 如第6章第6.7.3节“C和C++中的可自定义断言”中所述，宏Q_DEFINE_THIS_MODULE()定义模块名称，该名称随后在该模块中实现的所有断言中被引用。

- (4) 如果要跟踪此特定QF移植的版本，可以定义函数QF_getPortVersion()，该函数返回版本字符串编号。字符串编号通常放置在ROM中。

- (5) 函数QF_init()处理底层OS/RTOS的特定初始化。

- (6) 函数QF_run()将控制权移交给QF以运行应用程序。QF_run()通常在main()中调用，前提是已初始化QF并使用QActive_start()启动至少一个活动对象。只要QF处于控制状态，QF_run()就不会返回到调用者。

- (7) 函数QF_stop()停止QF框架的执行。此函数的效果可能不是立即生效。例如，如果QF_run()是以这种方式实现的，它可能只是设置一个内部标志以终止QF_run()内部的循环。在设计QF_stop()时，还应确保在控制权移交回之前调用回调QF_onCleanup()。




底层 OS/RTOS。本章后面描述的特定 QF 端口给出了 QF_stop() 实现的示例。我将在即将到来的第 8.1.8 节中讨论 QF 回调函数。

- (8) 函数 QActive_start() 创建活动对象的线程并通知 QF 开始管理该活动对象。参数 'me' 是指向正在启动的活动对象的指针。参数 'prio' 是你分配给活动对象的 QF 优先级。在 QF 中，每个活动对象必须具有唯一的优先级，你在启动时分配且之后无法更改。QF 使用优先级编号，其中优先级 1 最低，较高的数字对应较高的优先级。参数 'qsTo' 和 'qEvt' 分别是指向事件队列缓冲区存储的指针和该缓冲区的长度（以 QEvent* 为单位）。如果底层 RTOS 无法接受为队列分配的外部存储，则 'qsTo' 指针应设置为 NULL。参数 'stkSto' 是指向私有栈存储的指针，参数 'stkSize' 是该栈的大小（以字节为单位）。如果底层内核/RTOS 不需要每个任务的栈或无法接受为栈分配的外部存储，则 'stkSto' 指针应设置为 NULL。最后，参数 'ie' 是指向活动对象状态机中最顶层初始转换的初始化事件的指针。此参数非常特定于正在初始化的活动对象，可以为 NULL。

- (9) 函数 QActive_start() 必须始终设置活动对象优先级。

- (10) 函数 QActive_start() 必须始终通知 QF 在先前设置的优先级级别添加此活动对象。

- (11) 函数 QActive_start() 必须触发活动对象状态机中的初始转换（另见清单 8.3(6)）。

- (12) 函数 QActive_start() 必须初始化 OS 特定的事件队列对象。

- (13) 函数 QActive_start() 必须启动活动对象的线程。请注意，线程的优先级应与作为参数 'prio' 传递给 QActive_start() 的相对 QF 优先级相对应。如果底层调度程序使用与 QF 不同的优先级编号方案，则 QActive_start() 的具体实现必须在调用 QS 特定的线程创建例程之前将 QF 优先级重新映射为底层调度程序所需的优先级。

- (14) 函数 QActive_stop() 停止活动对象的线程并在活动对象之后执行清理。

- (15) 函数 QActive_stop() 必须执行事件队列的 OS 特定清理或用于阻塞本机 QF 事件队列的 OS 特定对象。

注意

仅当你的 QF 端口使用底层 OS/RTOS 的队列设施时，才需要定义函数 QActive_postFIFO()、QActive_postLIFO() 和 QActive_get()。当你在 qf_port.c 中定义这些函数时，应从 QF 库构建中排除以下三个 QF 源文件：qa_fifo.c、qa_lifo.c 和 qa_get.c（另见表 8.2）。即将到来的 µC/OS-II QF 端口（第 8.2 节）提供了此类 QF 端口的示例。

- (16-20) 函数 QActive_postFIFO()（以及 QActive_postLIFO()）必须按所示递增动态事件的引用计数。

### 8.1.7 qp_port.h 头文件

每个应用程序 C 文件都需要包含此应用程序中使用的所有 QP 组件的平台特定头文件，如图 8.1 所示。为了进一步简化，你可以将端口中使用的所有 QP 组件合并，以便应用程序只需包含一个 qp_port.h 头文件。清单 8.5 提供了 qp_port.h 文件的示例。通常，如果你使用标准 QP 组件，则不需要对其进行太多更改，尽管你可能希望向 qp_port.h 文件添加一些你始终与 QP 应用程序一起使用的元素。

请注意，qp_port.h 头文件专用于应用程序，在构建端口的 QP 库时根本不使用。

```
Listing 8.5 The qp_port.h header file

#ifndef qp_port.h
#define qp_port.h

#include "qf_port.h"    /* includes qep_port.h and qk_port.h, if used *
#include "qassert.h"    /* QP assertions */

#endif    /* qp_port.h */
```

### 8.1.8 平台特定的 QF 回调函数

QF 端口不能也不应定义其调用的所有函数，因为这会使端口过于不灵活。有些功能最好直接留给应用程序，或者也许留给板级支持包 (BSP)。QF 调用但不实际实现的函数称为 *回调函数*。QF（以及所有其他 QP 组件）中的所有这些函数都可以通过函数名中使用的介词 “on” 轻松识别（例如，`QF_onStartup()`）。本节总结了所有 QF 回调函数。

```
void QF_onStartup(void)
```

此回调函数在 QF 接管应用程序控制权之前立即调用。`QF_onStartup()` 回调的主要意图是初始化并启动中断。调用 `QF_onStartup()` 的时间取决于特定的 QF 端口。但是，在大多数情况下，`QF_onStartup()` 从 `QF_run()` 调用，就在后台循环中启动任何多任务内核之前。

```
void QF_onCleanup(void)
```

在某些 QF 端口中，`QF_onCleanup()` 在 QF 返回到底层操作系统或 RTOS 之前调用。`QF_onCleanup()` 回调的意图是让应用程序有机会在退出前执行清理。如果特定的应用程序没有需要清理的内容，或者应用程序永远不会返回，则此函数可能为空。

```
void QF_onIdle(void) or void QF_onIdle(QF_INT_KEY_TYPE lockKey)
```

`QF_onIdle()` 由 QF 内置的协作式 “vanilla” 内核调用。此回调的签名取决于 QF 端口中使用的中断锁定策略。我在第 7 章的第 7.11.1 节以及本章的第 8.2.4 节中讨论了 `QF_onIdle()` 回调。

```
void Q_onAssert(char const Q_ROM * const Q_ROM_VAR file, int line)
```

回调 `Q_onAssert()` 由所有 QP 组件使用，而不仅仅是 QF。当传递给 `Q_ASSERT()`、`Q_REQUIRE()`、`Q_ENSURE()`、`Q_ERROR()` 或 `Q_ALLEGE()` 的条件评估为 FALSE 时，将调用此回调。参数 ‘file’ 表示断言失败所在的文件名。参数 ‘line’ 保存断言失败所在的行号。我在第 6 章的第 6.7.3 节中讨论了 Q_onAssert() 回调。

### 8.1.9 系统时钟滴答（调用 QF_tick()）

在设计端口时，你必须决定如何提供系统时钟滴答来调用 QF_tick() 函数（参见第 7 章的第 7.7.2 节）。理想情况下，QF_tick() 应该从以 10Hz 到 100Hz 之间的速率运行的周期性中断中调用。如果你可以使用系统时钟中断，则在 QF 端口级别不需要做任何特殊操作。只需不要忘记在应用程序的系统时钟滴答中断服务例程 (ISR) 中调用 QF_tick()。当然，你的应用程序也可以将系统时钟滴答 ISR 用于其他目的。

但是，在移植到 Linux 或 Windows 等通用操作系统的 QF 端口中，你无法轻松访问系统时钟滴答 ISR。在这种情况下，你可以从任务级别调用 QF_tick()。2 通常，你会专门设置一个单独的线程（“ticker 线程”），其结构为一个无限循环，调用 QF_tick() 并在剩余时间片内休眠。如果你使用此技术，应该在 qf_port.c 源文件中实现“ticker 线程”。第 8.4 节中的 Linux 端口提供了此方法的示例。

### 8.1.10 构建 QF 库

QF 端口应包含 make.bat 脚本、Makefile 或工作区/项目文件来构建 QF 库（参见清单 8.1[11]）。无论你实际提供何种方式来构建 QF 库，都应该记住，并非所有 QF 源文件都需要在每个端口中包含。表 8.2 包含你可能需要从最终 QF 构建中排除的源文件列表，以避免在链接应用程序时出现多重定义符号：

2 如第 7 章第 7.7.2 节中所述，QF_tick() 设计为从中断或任务级别调用。





| 文件名 | 注释 |
|---|---|
| qa_fifo.c | 仅在端口使用原生 QF 活动对象事件队列时才包含在构建中。如果在 qep_port.c 源文件中提供了函数 QActive_postFIFO()、QActive_postLIFO() 和 QActive_get_() 的定义，则不要在构建中包含。 |
| qa_lifo.c | |
| qa_get_.c | |
| qyanna.c | 仅在使用“vanilla”协作式内核时才包含在构建中。 |

### 8.2 将协作式“vanilla”内核进行移植

在第 7 章第 7.11 节中，我描述了原生 QF 协作式“vanilla”内核。当你将 QF 与“vanilla”内核一起使用时，无需将框架移植到内核——我已在第 7 章中为你完成。但你仍需将“vanilla”内核本身移植到你正在使用的目标 CPU 和编译器。幸运的是，由于“vanilla”内核的简单性，这相当容易。你只需在 qep_port.h 中提供编译器特定的精确宽度整数类型，并在 qf_port.h 中提供中断锁定策略。通常，你不需要提供任何平台特定的源文件。

在本节中，我展示了两个“vanilla”内核移植示例，你在第一章中已经都用过它们来运行“Fly ‘n’ Shoot”游戏示例。第一个是用于 80x86 CPU 下的 DOS，配置为生成“大”内存模型代码的传统 Turbo C++ 1.01 编译器。此移植位于 <qp>\qpc\ports\80x86\dos\tcpp101\。第二个“vanilla”移植用于带有最新 IAR 编译器的 ARM Cortex-M3 CPU，位于 <qp>\qpc\ports\cortex-m3\vanilla\iar\（参见清单 8.1）。

### 8.2.1 qep_port.h 头文件

清单 8.6 显示了用于 80x86/DOS/Turbo C++ 1.01/大内存模型的 qep_port.h 头文件。传统的 Turbo C++ 1.01 是一个非标准编译器，因此我对 QP 中使用的六个平台特定的精确宽度整数类型进行了 typedef。

```
Listing 8.6 The qep_port.h header file for 80x86/DOS/Turbo C++
1.01/Large memory model

#ifndef qep_port_h
#define qep_port_h

/* Exact-width integer types for DOS/Turbo C++ 1.01/Large memory model */
typedef signed char int8_t;
typedef signed int int16_t;
typedef signed long int32_t;
typedef unsigned char uint8_t;
typedef unsigned int uint16_t;
typedef unsigned long uint32_t;

#include "qep.h" /* QEP platform-independent public interface */

#endif /* qep_port_h */
```

清单 8.7 显示了用于 Cortex-M3/IAR 的 qep_port.h 头文件。IAR 编译器是一个标准 C99 编译器，因此我只需包含 <stdint.h> 头文件，该头文件定义了平台特定的精确宽度整数类型。

```
Listing 8.7 The qep_port.h header file for Cortex-M3/IAR

#ifndef qep_port_h
#define qep_port_h

#include <stdint.h> /* C99-standard exact-width integer types */
#include "qep.h" /* QEP platform-independent public interface */

#endif /* qep_port_h */
```

### 8.2.2 qf_port.h 头文件

在 qf_port.h 头文件中，你需要做出的最重要的移植决策是中断锁定和解锁的策略。为了做出正确的决策，你需要了解目标 CPU 和编译器的一些知识，以找出从 C 或 C++ 启用和禁用中断的最有效方法。通常，你的第一个安全选择应该是更高级的“保存和恢复中断状态”策略（第 7 章第 7.3.1 节）。但是，如果你发现由于目标处理器可以在硬件中对中断进行优先级排序，因此在 ISR 中解锁中断是安全的，你可以使用简单快速的“无条件中断解锁”策略（第 7 章第 7.3.2 节）。使用快速策略时，你必须始终确保不会在中断已锁定的情况下调用 QF 函数，或者更一般地说，临界区不会嵌套。请注意，中断可能在 ISR 中被隐式锁定。

清单 8.8 显示了用于 80x86/DOS/Turbo C++ 1.01/大内存模型的 qf_port.h 头文件。我决定使用简单的“无条件中断解锁”策略，因为标准 PC 具有外部 8259A 可编程中断控制器 (PIC)，而 Turbo C++ 1.01 编译器提供了 disable() 和 enable() 函数对，分别用于无条件锁定和解锁中断。使用这种简单的中断锁定策略，我需要在从 ISR 调用 QF 服务时小心。本节稍后的清单 8.10 显示了这种情况下的系统时钟滴答 ISR 示例。即将讨论的第 8.2 节中关于 QF 移植到 µC/OS-II 的内容演示了针对相同 CPU/编译器组合的“保存和恢复中断状态”。

```
Listing 8.8 The qf_port.h header file for 80x86/DOS/Turbo C++ 1.01/Large memory model

#ifndef qf_port_h
#define qf_port_h

/* QF_INT_KEY_TYPE not defined: "unconditional interrupt unlocking" policy */
#define QF_INT_KEY_LOCK(dummy)        disable()
#define QF_INT_UNLOCK(dummy)         enable()

#include <dos.h>          /* DOS API, including disable()/enable() prototypes */
#undef outportb   /* don't use the macro because it has a bug in Turbo C++ 1.01 */

#include "qep_port.h"     /* QEP port */
#include "qvanilla.h"     /* The 'Vanilla' cooperative kernel */
#include "qf.h"           /* QF platform-independent public interface */

#endif                    /* qf_port_h */
```

清单 8.9 显示了用于 Cortex-M3/IAR 的 qf_port.h 头文件。同样，我使用简单的“无条件中断解锁”策略，因为 Cortex-M3 配备了标准嵌套向量中断控制器 (NVIC)，并且通常在中断解锁的情况下运行 ISR。

```
Listing 8.9 The qf_port.h header file for Cortex-M3/IAR

#ifndef qf_port_h
#define qf_port_h

/* QF critical section entry/exit */
/* QF_INT_KEY_TYPE not defined: "unconditional interrupt unlocking" policy */
#define QF_INT_KEY_LOCK(dummy)   _disable_interrupt()
#define QF_INT_UNLOCK(dummy)     _enable_interrupt()

#include <intrinsics.h>

#include "qep_port.h"
#include "qvanilla.h"
#include "qf.h"

#endif /* qf_port.h */
```

### 8.2.3 系统时钟滴答 (QF_tick())

严格来说，“vanilla”QF 移植通常不包含系统时钟滴答 ISR，因为将此 ISR 放在应用程序中更方便。但是，在开发任何 QF 移植时，你需要清楚地了解如何处理中断，尤其是系统时钟中断。

清单 8.10 显示了 DOS 的系统时钟滴答 ISR，它由连接到 IRQ0 的 8253/8254 定时器-计数器芯片的通道 0 触发。

```
Listing 8.10 The system clock tick ISR in 80x86/DOS/Turbo C++ 1.01/Large memory model

(1) void interrupt ISR_tmr0(void ) { /* entered with interrupts LOCKED */
(2)     QF_INT_UNLOCK(dummy); } /* unlock interrupts */
(3)     QF_tick(); }
    /* do some application-specific ... ... */
(4)     QF_INT_LOCK(dummy); } /* lock interrupts again */
(5)     outportb(0x20, 0x20); /* write EOI to the master 8259A PIC */
}
```

- (1) Turbo C++ 1.01 编译器提供了扩展关键字 "interrupt"，使你能够使用 C/C++ 编程 ISR。
- (2) 80x86 处理器在向量到 ISR 之前会在硬件中锁定中断。不过，中断可以立即解锁，因为 8259A 可编程中断控制器在中断到达 CPU 之前对其进行优先级排序。
- (3) `QF_tick()` 服务在临界区之外调用。
- (4) 在退出 ISR 之前锁定中断。
- (5) 结束中断 (EOI) 指令被发送到主 8259A PIC，以便它结束对此中断级别的优先级排序。

清单 8.11 显示了 Cortex-M3 的系统时钟滴答 ISR，它由专门为此目的设计的名为 SysTick 的周期定时器触发。在 Cortex-M3 中，ISR 在入口或出口不需要任何特殊指令，因此直接在 C 中编程 ISR 非常容易（这不是很棒吗？）。这对于大多数处理器架构来说其实是不寻常的。此外，由于 Cortex-M3 在进入 ISR 时中断是解锁的，因此无需解锁中断以避免临界区嵌套。最后，NVIC 中断控制器通过 ISR 入口前存储在 LR 寄存器中的特殊中断返回代码隐式接收 EOI 指令，这意味着你不需要显式编码 EOI。所有这些都使得可以通过将 `QF_tick()` 直接放入 Cortex-M3 向量表来将其直接用作系统时钟滴答 ISR。但是，通常你需要向 SysTick 中断添加比 `QF_tick()` 更多的应用程序特定功能，因此我将其保留为单独的函数。

```
Listing 8.11 The SysTick ISR for Cortex-M3/IAR

void ISR_SysTick(void) { /* entered with interrupts UNLOCKED */
    QF_tick();
    /* do some application-specific work ... */
}
```

### 8.2.4 空闲处理 (QF_onIdle())

“vanilla”内核在检测到系统中所有活动对象事件队列均为空时，会调用 `QF_onIdle()` 回调函数。正如我在第 7.11.1 节末尾所解释的，`QF_onIdle()` 回调在中断锁定的情况下调用，并且 `must` 始终解锁中断；否则系统将死锁。





与系统时钟滴答类似，QF_onIdle() 回调函数通常不是 QF 移植的一部分，因为将空闲处理放在应用程序中更方便。但是，空闲处理对“原生版”内核来说是如此重要的问题，以至于我必须在此提及它。

清单 8.12 显示了 80x86/DOS 的 QF_onIdle() 函数。该函数只是解锁中断，因为 80x86 没有标准方法来开启低功耗睡眠模式。

清单 8.12 80x86/DOS 的 QF_onIdle() 回调

```c
void QF_onIdle(void) {
    QF_INT_UNLOCK(dummy);    /* entered with interrupts LOCKED */
                             /* always unlock interrupts */
    /* do some more application-specific work ... */
}
```

相比之下，Cortex-M3 处理器可以进入低功耗模式，如清单 8.13 所示。

清单 8.13 Cortex-M3/IAR 的 QF_onIdle() 回调

```c
void QF_onIdle(void) {
(1) #ifdef NDEBUG
    /* Put the CPU and peripherals to the low-power mode.
     * NOTE: You might need to customize the clock management for your
     * application, by gating the clock to the selected peripherals.
     * See the datasheet for your particular Cortex-M3 MCU.
     */
(2)     __asm("WFI");        /* Wait-For-Interrupt */
    #endif
(3)     QF_INT_UNLOCK(dummy);   /* always unlock interrupts */
    /* optionally do some application-specific work ... */
}
```

- (1) 我使用条件编译仅在不调试时（定义 NDEBUG）进入低功耗睡眠模式。转换到低功耗睡眠模式通常会停止 CPU 时钟，这通常会使调试变得不可能。
- (2) Cortex-M3 使用的 Thumb-2 指令集提供了一条特殊指令 WFI（Wait-For-Interrupt，等待中断）用于停止 CPU 时钟。如《ARMv7-M 参考手册》[ARM 06a] 中所述，WFI 指令可以在设置 PRIMASK 位（中断锁定）的情况下执行。Cortex-M3 核心在 WFI 指令之后立即停止执行代码。尽管如此，任何异步异常（例如中断）都可以通过重新启动时钟来唤醒 CPU。CPU 恢复代码执行，但只有在解锁中断后才能处理中断。
- (3) 中断始终处于解锁状态。如果中断从低功耗睡眠模式唤醒了 CPU，则只有在解锁中断后才会服务该中断。

> **注意**
> 
> Cortex-M3 允许以原子方式进入 WFI 模式（禁用中断），这正是在“原生版”内核中，或者更一般地说，在任何前台/后台架构中都应该这样做的方式。

### 8.3 将 QF 移植到 µC/OS-II（传统 RTOS）

QF 实时框架可以与几乎任何传统实时操作系统（RTOS）协同工作，例如 VxWorks、Nucleus、µC/OS-II、eCos、RTOS-32 等。与传统 RTOS 结合使用时，QF 通过在单独的任务中执行每个活动对象，充分利用 RTOS 的多任务能力（参见第 6 章第 6.3.6 节）。QF PAL 包含一个抽象 RTOS 接口，以实现 QF 与底层 RTOS 之间的紧密集成。具体来说，PAL 允许将大多数消息队列变体调整为活动对象的事件队列，并将大多数内存分区调整为 QF 事件池。

考虑使用传统阻塞式 RTOS 来执行事件驱动的 QF 应用程序，最重要的原因是与现有软件的兼容性。例如，大多数通信协议栈（TCP/IP、USB、CAN）都是为传统阻塞式内核设计的。此外，大量旧代码需要阻塞机制，例如信号量。传统 RTOS 允许您将现有软件组件作为常规“阻塞”任务与事件驱动的 QF 应用程序并行运行。

另一方面，如果您的项目不包含旧软件，或者您可以负担得起以非阻塞方式重写它，那么传统阻塞式 RTOS 对于事件驱动系统来说可能是不必要的复杂化和大材小用。您不需要 RTOS 来将应用程序划分为任务，因为活动对象已经实现了这一目标。如果简单“原生版”内核的响应能力不足，您可以采用非阻塞、运行至完成（RTC）抢占式内核。如第 6 章第 6.3.8 节所述，这种 RTC 内核以任何传统阻塞式 RTOS 成本、复杂性和移植工作的一小部分，提供了事件驱动系统的确定性、抢占式优先级执行。在第 10 章中，我描述了一种名为 QK 的轻量级抢占式 RTC 内核，它是 QP 事件驱动平台的一部分。

在本节中，我将描述将 QF 移植到 µC/OS-II RTOS。我选择 µC/OS-II 作为示例，因为它是传统优先级抢占式 RTOS 的绝佳案例研究，并在 Jean J. Labrosse 编写的《Micro-C/OS-II：实时内核》[Labrosse 02] 中有出色的文档记录。

为了专注于移植讨论，我采用与 Micro-C/OS-II 书中描述相同的配置。我使用运行任何 Windows 变体的标准 80x86 个人电脑，以及配置为生成“大”内存模型代码的 Borland Turbo C++ 1.01 编译器³。此配置允许您在桌面上轻松尝试工作移植，无需投资嵌入式硬件或特定编译器。QF 移植到 µC/OS-II 位于 <qp>\qp\ports\80x86\ucos2\tcp\p101\1\ 目录中。

> **注意**
> 
> µC/OS-II 是 Micrium Inc. (www.micrium.com) 的商业产品。经 Micrium 友好许可，本书随附的代码包含 µC/OS-II v2.86（撰写本书时的最新版本）的预编译目标模块以及外部头文件（有关这些文件的位置，请参见清单 8.1(13)）。请注意，版本 2.86 比 Micro-C/OS-II 书中发表的版本 2.60 新几代。您需要联系 Micrium Inc. 以获取最新的 µC/OS-II 源代码和文档。

尽管我不得不确定具体的 CPU 和编译器才能让您实际执行代码，但我精心设计了提供的 QF 移植到 µC/OS-II，使其具有通用性，并适用于 µC/OS 已移植到的大多数 CPU 和编译器。在将 QF 移植到外部 RTOS（本例中为 µC/OS-II）时，RTOS 构成一个间接层，使 QF 与 CPU 和不可移植的编译器扩展隔离。这意味着您仍然需要将 RTOS 移植到特定的 CPU 和编译器，但不需要修改 QF 移植到 RTOS，因为 RTOS API 不会变化。

3 Micro-C/OS-II 书使用较新的 Borland C++ 4.5 编译器。

此时我需要特别指出的是，µC/OS-II 采用与 QF 截然不同的移植和配置策略。QF 作为细粒度库部署，允许链接器在链接时消除任何未使用的目标模块；而 µC/OS-II 主要在编译时通过 os_cfg.h 头文件 [Labrosse 02] 中的配置宏进行配置。大部分 µC/OS-II 代码被编译为单一的单体目标模块 (ucos_ii.o)，链接器无法轻易将其拆分。4 需要记住的是，每当更改 µC/OS-II 配置（os_cfg.h 文件）时，都需要重新编译 QF 库，因为 QF 依赖于其中一些配置。

### 8.3.1 qep_port.h 头文件

清单 8.14 所示的平台特定 qep_port.h 头文件重用了在 os_cpu.h 头文件中定义的 µC/OS-II 配置。通常，您不需要修改 qep_port.h 即可与任何其他 µC/OS-II 移植一起工作。

清单 8.14 µC/OS-II 的 qep_port.h 头文件

```c
#ifndef qep_port_h
#define qep_port_h

(1) #include "ucos_ii.h"       /* uC/OS-II include file */

/* Exact-width integer types, as defined in uC/OS-II */
(2) typedef INT8S   int8_t;
    typedef INT16S  int16_t;
    typedef INT32S  int32_t;
    typedef INT8U   uint8_t;
    typedef INT16U  uint16_t;
    typedef INT32U  uint32_t;

(3) #include "qep.h"            /* QEP platform-independent public interface */

#endif                         /* qep_port_h */
```

4 有些链接器仍然可以从单个目标模块中删除未使用的代码，但大多数链接器只是拉入整个目标模块。





- (1) ucos_ii.h 头文件包含与平台无关的 µC/OS-II API 以及与平台相关的声明，例如在 os_cpu.h 头文件中定义的 µC/OS-II 可移植整数数据类型。

- (2) 我决定将 C99 标准的定宽整数定义为 µC/OS-II 可移植整数数据类型。其思路是始终复用那些你为 µC/OS-II 定义的相同数据类型。

- (3) 与往常一样，与平台相关的 qep_port.h 头文件必须包含与平台无关的 QEP 接口。

#### 8.3.2 The qf_port.h Header File

QF 与 µC/OS-II 之间的集成发生在比“原生”端口更高的层级。QF 移植到 µC/OS-II 使用较少的原生 QF 设施和更多的 µC/OS-II 服务。清单 8.15 显示了 µC/OS-II 的 qf_port.h 头文件。你需要从一个 µC/OS-II 端口潜在调整到另一个端口的唯一文件部分是 QF 临界区定义。

Listing 8.15 The qf_port.h header file for µC/OS-II. The µC/OS-II API calls are shown in boldface

```c
#ifndef qf_port_h
#define qf_port_h

(1) #define QF_EQUEUE_TYPE OS_EVENT *
(2) #define QF_THRD_TYPE INT8U

/* The maximum number of active objects in the application */
(3) #define QF_MAX_ACTIVE OS_MAX_TASKS

/* µC/OS-II critical section operations (critical section method 3) */
(4) #define QF_INT_KEY_TYPE OS_CPU_SR
(5) #define QF_INT_LOCK_KEY(key) (key = OS_CPU_SaveSR())
(6) #define QF_INT_UNLOCK_KEY(key) OSCPURestoreSR(key)

(7) #include "qep_port.h" /* QEP port, includes the master uC/OS-II include */
(8) #include "queues.h" /* native QF event queue for deferring events */
(9) #include "qf.h" /* QF platform-independent public interface */

/**********************************************************************
 * interface used only inside QF, but not in applications
 */

(10) typedef struct UCosMemPartTag /* µC/OS-II memory pool and block-size */
{
    OS_MEM *pool;
    /* uC/OS-II memory pool */
    QEventSize block_size;
    /* the block size of the pool */
} UCosMemPart;

/* uC/OS-II event pool operations */
#define QF_EPOOL_TYPE UCosMemPart
#define QF_EPOOL_INIT(p_, poolS_, poolSize_, evtsSize_) do { \
    INT8U err; \
    (p_)->block_size = (evtsSize_); \
    (p_)->pool = OSMemCreate((poolS_), (INT32U)((poolSize_) / (evtsSize_)), \
    (INT32U)(evtsSize_), &err); \
    QASSERT(err == OS_NO_ERR); \
    } while (0)
#define QF_EPOOL_EVNT_SIZE(p_) ((p_)->block_size)
#define QF_EPOOL_GET(p_, e_) do { \
    INT8U err; \
    ((e_) = (QEvent *)OSMemGet((p_)->pool, &err)); \
    } while (0)
#define QF_EPOOL_PUT(p_, e_) OSMemPut((p_)->pool, (void *)(e_))
#endif
/* qf_port.h */
```

- (1) 活动对象事件队列类型设置为 uC/OS-II 消息队列。
- (2) 在 uC/OS-II 中，任务（线程）由其类型为 INT8U 的优先级明确标识。
- (3) 最大活动对象数 QF_MAX_ACTIVE 设置为在 os_cfg.h 中配置的 uC/OS-II 任务最大数量。

大多数 uC/OS-II 端口使用临界区方法 3 [Labrosse 02]。你在该端口的 os_cpu.h 头文件中指定临界区方法。uC/OS-II 临界区方法 3 正好对应 QF 中的“保存和恢复中断状态”策略。（顺便提一下，uC/OS-II 临界区方法 1 精确对应 QF 中的“无条件中断锁定和解锁”策略。）

- (4) “保存和恢复中断状态”策略通过将 QF_INT_KEY_TYPE 定义为 uC/OS-II 类型 OS_CPU_SR 来建立。
- (5) QF_INT_LOCK() 宏与 os_cpu.h 中的 uC/OS-II OS_ENTER_CRITICAL() 宏一致定义。注意，我不能直接使用宏 OS_ENTER_CRITICAL()，因为它将中断锁定键硬编码为 cpu_sr。

- (6) QF_INT_UNLOCK() 宏与 os_cpu.h 中的 µC/OS-II OS_EXIT_CRITICAL() 宏一致定义。

- (7) 由于此端口使用 QEP，因此包含 qep_port.h 头文件（参见清单 8.3 (19)）。

- (8) 我也决定包含 queues.h 头文件，以便能够包含用于延迟和回调事件的 QF 设施。请注意，原生 QF 事件队列不用于向活动对象发布事件，这通过 µC/OS-II 消息队列来完成。

- (9) qf_port.h 头文件必须始终包含与平台无关的 QF 接口（参见清单 8.3 (23)）。

此 QF 端口使用 µC/OS-II 内存分区作为事件池。原则上，你可以直接将 QF_EPOOL_TYPE 定义为 OS_MEM*。µC/OS-II 内存分区提供了 QF 所需的所有服务。特别是，你可以直接通过 OS_MEM.OSMemBlk 数据成员获取分区的块大小。然而，其他 RTOS 中的内存分区通常不提供获取分区管理的块大小的方法（例如，eCos）。因此，在此 QF 端口中，我决定演示一个通用解决方案，即将内存分区与块大小数据成员合并到单个结构中。

- (10) UCosMemPart 结构将 µC/OS-II 内存分区句柄与块大小数据成员合并。
- (11) QF_EPOOL_TYPE 数据类型定义为 UCosMemPart 结构。
- (12) 事件池的初始化包括将块大小存储在 UCosMemPart.block_size 数据成员中。
- (13) 块大小信息可在 UCosMemPart.block_size 数据成员中获取。

#### 8.3.3 The qf_port.c Source File

QF 移植到 µC/OS-II，与大多数移植到外部 RTOS 的 QF 端口一样，需要一些胶水代码将框架与外部 RTOS 连接起来。你将此类代码放在 qf_port.c 源文件中，如清单 8.16 所示。对于不同的 µC/OS-II 端口，你通常不需要更改此文件。

### Listing 8.16 The qf_port.c source file for uC/OS-II; the uC/OS-II API calls are shown in boldface

```c
#include <qf_port.h>
#include "qassert.h"

Q_DEFINE_THIS_MODULE(qf_port)

/*..........................................................................*/
void QF_init(void) {
(1)    OSInit();        /* initialize uC/OS-II */
} /* ... */

void QF_run(void) {
(2)    OSStart();       /* start uC/OS-II multitasking */
} /* ... */

void QF_stop(void) {
(3)    QF_onCleanup();  /* call the QF cleanup callback */
} /* ... */

/*..........................................................................*/
(4) static void task_function(void *pdata) {   /* the expected signature */
(5)    ((QActive *)pdata)->running = (uint8_t)1;   /* enable the thread-loop */
(6)    while ((QActive *)pdata)->running) {   /* event loop */
(7)        QEvent const *e = QActive_get_((QActive *)pdata);
(8)        QF_ACTIVE_DISPATCH((QActive *)(pdata), e);
(9)        QF_gc();    /* check if the event is garbage, and collect it if so */
}
(10)   QF_remove((QActive *)pdata);   /* remove this object from the framework */
(11)   OSTaskDel(OS_PRIO_SELF);   /* make uC/OS-II forget about this task */
} /* ... */

void QActive_start(QActive *me, uint8_t prio,
    QEvent const *qs[], uint32_t qeLen,
    void *stkSto, uint32_t stkSize,
    QEvent const *ie)
{
    INT8U err;
(12)   me->eQueue = QSCreate((void **)qs, qeLen);
(13)   Q_ASSERT(me->eQueue == (OS_EVENT *)0);   /* uC/OS-II queue created */
(14)   me->prio = prio;
(15)   QF_add_(me);   /* make QF aware of this active object */
(16)   QF_ACTIVE_INIT_(me->super, ie);   /* execute initial transition */
   /* uC/OS task is represented by its unique priority */
(17)   me->thread = (uint8_t)(QF_MAX_ACTIVE - me->prio);   /* map to uC/OS prio. */
(18)   err = OSTaskCreateExt(task_function,
       me,
       &((OS_STK *)stkSto)[stkSize / sizeof(OS_STK) - 1], /* ptos */
       me->thread,
       me->thread,                                /* uC/OS-II task priority   */
       (OS_STK *)stkSto,                           /*   id                     */
       stkSize / (sizeof(OS_STK)),                  /* # bytes                  */
       (void *)0,                                 /* size of the stack in OS_STK units */
       (INT16U)0,                                 /* prio                     */
       (INT16U)(TASK_OPT_STK_CLR)                 /* opt                      */
    );
(19)    QASSERT(err == OS_NO_ERR);             /* uC/OS-II task created    */
}

/* QActive_stop(QActive *me) {                */
void QActive_stop(QActive *me) {
    INT8U err;
(20)    me->running = (uint8_t)0;   /* stop the thread loop   */
(21)    OSQDel(me->eQueue, OS_DEL_ALWAYS, &err); /* cleanup queue */
(22)    QASSERT(err == OS_NO_ERR);         /* uC/OS-II queue deleted   */
}

/* QActive_postFIFO(QActive *me, QEvent const *e) { */
void QActive_postFIFO(QActive *me, QEvent const *e) {
(24)    QF_INT_LOCK_KEY;
(25)    QF_INT_LOCK();
(26)    if (e->dynamic_) {
(27)        ++((QEvent *)e)->dynamic_;
(28)        QF_INT_UNLOCK();
(29)        QALLEGE(OSQPost((OS_EVENT *)me->eQueue, (void *)e) == OS_NO_ERR);
    }
}

/* QActive_postLIFO(QActive *me, QEvent const *e) { */
void QActive_postLIFO(QActive *me, QEvent const *e) {
    QF_INT_LOCK_KEY;
    QF_INT_LOCK();
    if (e->dynamic_) {
        ++((QEvent *)e)->dynamic_;
    }
    QF_INT_UNLOCK();
(29)    QALLEGE(OSQPostFront((OS_EVENT *)me->eQueue, (void *)e) == OS_NO_ERR);
}

/* QActive_get(QActive *me) { */
QEvent const *QActive_get(QActive *me) {
    INT8U err;
(30)    QEvent const *e = (QEvent *)OSQPend((OS_EVENT *)me->eQueue, 0, &err);
(31)    QASSERT(err == OS_NO_ERR);
    return e;
}
```

- 1. 函数 QF_init() 初始化框架。在 QF 移植到 µC/OS-II 的情况下，该函数必须通过 µC/OS-II 调用 OSInit() 初始化底层 RTOS。
- 2. 函数 QF_run() 将控制权移交给框架以运行应用程序。在 QF 移植到 µC/OS-II 的情况下，该函数通过 µC/OS-II 调用 OSStart() 启动多任务。





### NOTE

请注意，`QF_init()` 和 `QF_run()` 均不会调用 `QF_onStartup()` 回调来启用中断。这是 uC/OS-II 移植的有意为之。如 MicroC/OS-II 书籍第 3.11 节 [Labrosse 02] 所述，uC/OS-II 要求你仅在使用 `OSStart()` 启动多任务后，才启动中断（包括系统时钟滴答）。推荐的方法是从 uC/OS-II 任务中启动中断。位于 `<qp>\qp\examples\80x86\ucos2\tcpp1011\app\` 的示例应用程序说明了这一点。

- (3) 函数 `QF_stop()` 停止框架。你无法停止 uC/OS-II，只能中止。因此唯一的操作是调用清理回调。

- (4) 在传统 RTOS 下，所有活动对象线程都执行相同的函数 `task_function()`，其结构如第 6 章图 6.12(A) 所示。该任务函数具有 uC/OS-II 所期望的精确签名。参数 `pdata` 设置为拥有该任务的活动对象。

- (5) 任务函数设置 `QActive.running` 标志以继续本地事件循环。

- (6) 只要 `QActive.running` 标志被设置，事件循环就会继续。

- (7-9) 这些是活动对象线程的三个步骤（参见第 7 章清单 7.8）。

- (10) 事件循环终止后，活动对象将从框架中移除。

- (11) 任务由 uC/OS-II 调用 `OSTaskDel()` 删除。

- (12) 启动活动对象的第一步是通过 uC/OS-II 调用 `OSQCreate()` 创建事件队列。

- (13) 队列创建必须成功；否则应用程序无法继续。

- (14) 设置活动对象的优先级。

- (15) 活动对象已注册到 QF 框架。

- (16) 初始化活动对象的状态机。

- (17) QF 优先级映射到 uC/OS-II 任务优先级。

µC/OS-II 采用一种优先级编号方案，其中 0 表示最高可能优先级，较大的数值表示较低的任务优先级。这恰好与 QF 的优先级编号方案完全相反。

- (18) 活动对象线程由 µC/OS-II 调用 OSTaskCreateExt() 创建。

| NOTE |
|---|
| 传统 RTOS（如 µC/OS-II）需要每个任务的堆栈。QActive_start() 参数 'stkSto' 和 'stkSize' 专门设计用于支持传统 RTOS。 |

- (19) 任务创建必须成功；否则应用程序无法继续。

- (20) 清除 QActive.running 标志将终止事件循环并退出活动对象线程（参见行 (5)）。

- (21) 事件队列由 µC/OS-II 调用 OSQDel() 删除。

- (22) 队列删除必须成功。

µC/OS-II 的 QF 移植不使用原生 QF 活动对象队列。因此，QActive_postFIFO()、QActive_postLIFO() 和 QActive_get() 的 QF 实现必须替换为 µC/OS-II 特定代码。qf_port.c 源文件的其余部分为 µC/OS-II 定义了这三个函数（另见第 8.1.6 节）。

- (23-27) 将事件发布到队列时，必须始终递增动态事件的引用计数。这必须完全按所示方式发生。

- (28) 事件指针通过 µC/OS-II 调用 OSQPost() 发布到 µC/OS-II 消息队列，该调用使用标准 FIFO 策略。请注意，µC/OS-II 消息队列设计为仅接受指针大小的对象。这正是 QF 所需的。该函数在断言宏 Q_ALLEGE() 内部调用，以确保操作始终成功（这是 QF 事件交付保证的一部分）。请注意，即使断言被禁用，Q_ALLEGE() 也会对其参数求值（参见第 6 章第 6.7.3 节）。

- (29) 事件指针通过 µC/OS-II 调用 OSQPostFront() 发布到 µC/OS-II 消息队列，该调用使用 LIFO 策略。同样，断言确保事件发布成功。

### NOTE

你应确保所使用的消息发布操作可从 ISR 中调用。µC/OS-II 函数 OSQPost() 和 OSQPostFront() 可从 ISR 中调用。

- (30) 事件通过 µC/OS-II 调用 OSQPend() 从消息队列中获取。该函数的第二个参数是超时，超时为 0 表示对空事件队列无限期等待。

- (31) 挂起操作不得失败。

### 8.3.4 构建 µC/OS-II 移植

µC/OS-II 的 QF 移植附带位于端口目录 <q>\<qpc\ports>\80x86\ucos2\tcpp101\\ 中的构建脚本 make.bat。脚本最重要的方面是，表 8.2 中列出的任何文件均未包含在 QF 库构建中，因为该功能在源文件 qf_port.c（清单 8.16）中提供。

### 8.3.5 系统时钟滴答 (QF_tick())

在 µC/OS-II 中，系统时钟中断用汇编语言编写（参见 µC/OS-II 端口文件 os_cpu_a.asm）。通常，你不应修改此类汇编文件。然而，µC/OS-II 提供了一个可自定义的“钩子”函数 OSTimeTickHook()，它从系统时钟滴答 ISR 中调用，是调用 QF_tick() 的理想位置。

我决定不在 qf_port.c 中定义 OSTimeTickHook()，而是让应用程序定义 OSTimeTickHook() 回调，以便你可以轻松地向其中添加更多处理。你不应忘记调用 QF_tick()。我再次提醒你，µC/OS-II 要求你仅从应用程序的任务级别实际启动时钟滴答中断。

```
void OSTimeTickHook(void) {
    QF_tick();    /* optionally, do some application-specific work ... */
}
```

### 8.3.6 空闲处理

最后，我想提及空闲处理以及在抢占式内核（如 µC/OS-II）中正确使用 MCU 低功耗模式，因为这与非抢占式情况（如“香草”内核）有根本区别。当所有其他任务都被阻塞时，抢占式内核会执行上下文切换到特殊的空闲任务。大多数内核都提供一种自定义空闲任务的方式（例如，µC/OS-II 提供回调函数 OSTaskIdleHook()），以便你可以方便地从空闲任务实现向 MCU 低功耗状态的转换。抢占式内核与非抢占式前台/后台系统或“香草”内核的主要区别在于，只要有任务准备运行，抢占式内核就永远不会将上下文切换回空闲任务。因此，从空闲任务转换到低功耗模式要简单得多，因为它不需要在中断锁定的情况下进行。事实上，OSTaskIdleHook() 回调始终在中断解锁的情况下调用。

### 8.4 移植 QF 到 Linux（传统 POSIX 兼容操作系统）

为 Linux 或 Windows 等通用操作系统（OS）编程，与使用典型 RTOS 或“裸机”嵌入式处理器有很大不同。“大”OS 严格限制你使用给定的 API，无论是 Linux 的 POSIX API 还是 Windows 的 Win32 API。

特别是，通用 API 不允许你锁定和解锁中断，因此你需要采用不同的互斥机制来实现 QF 临界区。同样令人惊讶的是，“大”API 不支持轻量级消息队列，因此你需要利用给定 API 支持的阻塞机制，基于原生 QF 事件队列自行构建一个。

在本节中，我描述了移植到 Linux 的 QF，它也应可直接适用于任何 POSIX 兼容 OS，因为它严格遵循 POSIX 1003.1c-1995 标准 [Butenhof 97]。在此移植中，QF 应用程序作为单个进程运行，每个 QF 活动对象在单独的轻量级 POSIX 线程（Pthread）中执行。该移植使用 Pthread 互斥量来实现 QF 临界区，并使用 Pthread 条件变量为活动对象的事件队列提供阻塞机制。

### 8.4.1 qep_port.h 头文件

清单 8.17 显示了 Linux 的 qep_port.h 头文件。GNU gcc 编译器支持 C99 标准，因此我只需包含 <stdint.h> 文件。我还将事件信号大小增加到 2 字节，这为你提供了 64K 个不同的信号。使用此配置，QEvent 基础结构的大小仅为 3 字节，大多数 32 位编译器会将其填充到 4 字节。

```
Listing 8.17 The qep_port.h header file for Linux

#ifndef qep_port_h
#define qep_port_h

#define Q_SIGNAL_SIZE 2          /* 2-byte (64K) signal space */

#include <stdint.h>              /* C99-standard exact-width integers */
#include "qep.h"                 /* QEP platform-independent public interface */

#endif                           /* qep_port.h */
```

### 8.4.2 qf_port.h 头文件

清单 8.18 显示了 Linux 的 qf_port.h 头文件。当你移植到不同的 POSIX 兼容 OS 时，通常不需要更改此文件。

```
Listing 8.18 The qf_port.h header file for Linux; boldface indicates
elements of the Pthread API

#ifndef qf_port_h
#define qf_port_h

/* Linux event queue and thread types */
(1) #define QF_EQUEUE_TYPE        QSQueue
(2) #define QS_OBJ_SUBJECT_TYPE    pthread_cond_t
(3) #define QF_THREAD_TYPE    pthread_t

/* The maximum number of active objects in the application */
(4) #define QF_MAX_ACTIVE    63

/* various QF object sizes configuration for this port */
(5) #define QF_EQUEUE_SIZ    4
(6) #define QF_EQUEUE_CTR_SIZE 4
(7) #define QF_MPOOL_SIZ    4
(8) #define QF_MPOOL_CTR_SIZE 4
(9) #define QF_TIMEEVT_CTR_SIZE 4
```





```
(10) /* QF_INT_KEY_TYPE not defined, "unconditional interrupt locking" policy */
(11) #define QF_INT_LOCK(dummy) pthread_mutex_lock(&QF_pthreadMutex_)
(12) #define QF_INT_UNLOCK(dummy) pthread_mutex_unlock(&QF_pthreadMutex_)

(13) #include <pthread.h> /* POSIX-thread API */
(14) #include "qep_port.h" /* QEP port */
(15) #include "qequeue.h" /* Linux needs event-queue */
(16) #include "qepool.h" /* Linux needs memory-pool */
(17) #include "qf.h" /* QF platform-independent public interface */
/*..........................................................................
 * interface used only inside QF, but not in applications
 */
/*..........................................................................
 * OS-object implementation for Linux */
(18) #define QACTIVE_EQUEUE_WAIT_(me_) \
    while ((me_)->eQueue_.frontEvt_ == (QEvent *)0 ) \
    pthread_cond_wait(&(me_)->condVar_, &QF_pthreadMutex_)

(19) #define QACTIVE_EQUEUE_SIGNAL_(me_) \
    pthread_cond_signal(&(me_)->condVar_)

(20) #define QACTIVE_EQUEUE_ONEMPTY_(me_) \
    (void)()

(21) #define QF_EPOOL_TYPE_ QMPool /* native QF event pool operations */
(22) #define QF_EPOOL_INIT_(p_, poolSto_, poolSize_, evtSize_) \
    QMPool_init(p_, poolSto_, poolSize_, evtSize_)
(23) #define QF_EPOOL_EVENT_SIZE_(p_) \
    ((p_).blockSize)
(24) #define QF_EPOOL_GET_(p_, e_) \
    ((e_) = (QEvent *)QMPool_get((p_)))
(25) #define QF_EPOOL_PUT_(p_, e_) \
    (QMPool_put((p_), e_))

(26) extern pthread_mutex_t QF_pthreadMutex_; /* mutex for QF critical section */
```

- 1. Linux 移植版采用 QF 原生 QEQueue 作为活动对象的事件队列。
- 2. Pthread 条件变量用于阻塞 QF 原生事件队列。请注意，每个活动对象都有自己的私有条件变量。
- 3. 每个活动对象还持有其 Pthread 的句柄。
- 4. Linux 移植版配置为使用允许的最大活动对象数量。
- 5-9. Linux 需要 32 位 CPU，因此我将所有内部 QF 对象的大小配置为 4 字节。
- 10. 未定义 QF_INT_KEY_TYPE 宏。这意味着中断状态在 QF 临界区中不予保留。
- 11. QF 临界区由单个全局 Pthread 互斥量 QF_pthreadMutex_ 实现。进入临界区时锁定互斥量。
- 12. 退出临界区时解锁全局互斥量 QF_pthreadMutex_。

**注意**

全局互斥量 QF_pthreadMutex_ 配置为普通“快速”Pthread 互斥量，无法处理嵌套锁。因此，QF 移植到 Linux _不_ 支持临界区嵌套。此 QF 移植版设计为在内部永不嵌套临界区，但你应当小心，不要从应用程序级别的临界区中调用 QF 服务。

- 13. 系统头文件 <pthread.h> 包含 Pthread API。
- 14. 此 QF 移植版使用 QEP 事件处理器。
- 15. 此 QF 移植版使用 QF 原生事件队列 QEQueue。
- 16. 此 QF 移植版使用 QF 原生内存池 QMPool。
- 17. 平台无关的 qf.h 头文件必须始终包含。

以下三个宏 QACTIVE_EQUEUE_WAIT_()、QACTIVE_EQUEUE_SIGNAL_() 和 QACTIVE_EQUEUE_ONEMPTY_() 将原生 QF 事件队列定制为使用 Pthread 条件变量来阻塞和信号活动对象的线程。（有关 QF 调用这些宏的上下文，请参见第 7 章第 7.8.3 节。）

- 18. 只要队列为空，私有条件变量 eosObject 就会阻塞调用线程。请注意，宏 QACTIVE_EQUEUE_WAIT_() 从临界区中调用，即在全局互斥量 QF_pthreadMutex_ 锁定的情况下调用。

pthread_cond_wait() 函数的行为需要解释。以下是 POSIX 线程标准中的描述：

> "函数 pthread_cond_wait() 原子性地释放关联的互斥量，并导致调用线程在条件变量上阻塞。这里的原子性是指“相对于另一个线程对互斥量的访问，然后是对条件变量的访问是原子的。”也就是说，如果另一个线程能够在即将阻塞的线程释放互斥量后获取它，那么该线程中随后对 pthread_cond_signal() 或 pthread_cond_broadcast() 的调用，表现得就像是在即将阻塞的线程已经阻塞之后发出的一样。"

结论是，全局互斥量 QF_pthreadMutex_ 仅在 pthread_cond_wait() 阻塞期间保持解锁状态。一旦函数解除阻塞，互斥量就会重新锁定。这意味着宏 QACTIVE_EQUEUE_WAIT_() 在临界区内返回，这正是 QActive_get_() 中介入代码所期望的。

pthread_cond_wait() 调用周围的 while 循环是必要的，原因是 POSIX 线程文档中的以下注释：

> "由于 pthread_cond_wait() 的返回并不意味着关于谓词值的任何信息，因此在返回后应重新计算谓词。"

- 19. 当事件插入空事件队列时（因此队列变为非空），会调用宏 QACTIVE_EQUEUE_SIGNAL_()。请注意，此宏从临界区中调用。
- 20. 当队列即将变为空时，会调用宏 QACTIVE_EQUEUE_ONEMPTY_()。在此移植版中，该宏定义为空。
- 21-25. Linux 移植版使用 QMPool 作为 QF 事件池。平台抽象层 (PAL) 宏设置为访问 QMPool 操作（请参见第 7 章第 7.9 节）。
- 26. 全局互斥量 QF_pthreadMutex_ 声明为外部变量。

#### 8.4.3 qf_port.c 源文件

清单 8.19 所示的 qf_port.c 源文件提供了 QF 与 POSIX API 之间的“胶水代码”。我在此做出的一般假设是，QF 将用于实时应用程序（或许是“软实时”）。这意味着我尽可能多地使用标准 POSIX API 中可用的实时功能。由于其中一些功能需要“超级用户”权限，因此应用程序的实际实时行为将取决于其启动时的权限级别。与使用通用操作系统进行实时应用程序开发时一如既往的情况，您的实际体验可能会有所不同。

#### 清单 8.19 Linux 的 qf_port.c 头文件；粗体表示 Pthread API 的元素

```
#include "qf_port.h"
#include "qassert.h"

/* for malloc() */
#include <sys/mman.h>
/* for select() */
#include <sys/select.h>
#define QF_THREAD_MODULE(qf_port)

/* Global objects --------------------------------------------------------*/
pthread_mutex_t QF_pthreadMutex_ = PTHREAD_MUTEX_INITIALIZER;

/* Local objects ---------------------------------------------------------*/
static uint8_t l_running;

/* void QF_init(void) ----------------------------------------------------*/
void QF_init(void) {
    /* lock memory so we're never swapped out to disk */
    /* mlockall(MCL_CURRENT | MCL_FUTURE) */ /* uncomment when supported */
}

/* void QF_run(void) -----------------------------------------------------*/
void QF_run(void) {
    struct sched_param sparam;
    struct itimerval timeout = { 0 };

    QF_onStartup(); /* invoke startup callback */

    /* * try to maximize the priority of the ticker thread, see NOTE01 */
    sparam.sched_priority = sched_get_priority_max(SCHED_FIFO);
    if (pthread_setschedparam(pthread_self(), SCHED_FIFO, &sparam) == 0) {
        /* success, this application has sufficient privileges */
    } else {
        /* setting priority failed, probably due to insufficient privileges */
    }

    l_running = 1;
    while (l_running) {
        QF_tick(); /* process the time tick */
    }

    timeout.tv_usec = 6000;
    select(0, 0, 0, 0, &timeout); /* sleep for the full tick, NOTE05 */
(11) QF_onCleanup();
(12) pthread_mutex_destroy(&QF_pthreadMutex_);
(13) }
/*..........................................................................*/
(14) void QF_stop(void) {
(15) l_running = (uint8_t)0; /* stop the loop in QF_run() */
(16) }
/*..........................................................................*/
(17) static void *thread_routine(void *arg) { /* the expected POSIX signature */
(18) ((QActive *)arg)->running = (uint8_t)1; /* allow the thread loop to run */
(19) while (((QActive *)arg)->running) { /* QActive::stop() stops the loop */
(20) QF_ACTIVE_DISPATCH((QActive *)arg); /* wait for the event */
(21) QF_pCb(); /* check if the event is garbage, and collect it if so */
(22) }
/*..........................................................................*/
(23) void QActive_start(QActive *me, uint8_t prio,
(24) QEvent const *qSto[], uint32_t qLen,
(25) void *stkSto, uint32_t stkSize,
(26) QEvent const *e)
(27) {
(28) pthread_attr_t attr;
(29) struct sched_param param;
(30) Q_REQUIRE(stkSto == (void *)0); /* p-threads allocate stack internally */
(31) QEQueue_init(&me->eQueue, qSto, (QEQueueCtr)qLen);
(32) pthread_cond_init(&me->eosObject, 0);
(33) me->prio = prio;
(34) QF_add(me); /* make QF aware of this active object */
(35) QF_ACTIVE_INIT_(me->super, ie); /* execute the initial transition */
/* SCHED_FIFO corresponds to real-time preemptive priority-based scheduler */
/* NOTE: This scheduling policy requires the superuser privileges */
/* */
(36) pthread_attr_init(&attr);
(37) pthread_attr_setschedpolicy(&attr, SCHED_FIFO); /* see NOTE04 */
(38) param.sched_priority = prio - (sched_get_priority_max(SCHED_FIFO) - QFX_MAX_ACTIVE - 3);
(39) pthread_attr_setschedparam(&attr, &param);
(40) pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);
(41) if (pthread_create(&me->thread, &attr, thread_routine, me) != 0) {
```





```
/* Creating the p-thread with the SCHED_FIFO policy failed.
 * Most probably this application has no superuser privileges,
 * so we just fall back to the default SCHED_OTHER policy
 * and priority 0.
 */
(35) pthread_attr_setschedpolicy(attr, SCHED_OTHER);
(36) param.sched_priority = 0;
(37) pthread_attr_setschedparam(attr, &param);
(38) Q_ASSERT(pthread_create(&me->thread, attr, thread_routine, me) == 0);
(39) pthread_attr_destroy(attr);
}
/*..........................................................................*/
(40) void QFActive_stop(QActive * const me) { /* stop the event loop in QFActive_run() */
(41) pthread_cond_destroy(&me->eobj); /* cleanup the condition variable */
}
```

- (1) 为 QF 临界区定义了全局 Pthread 互斥量 QF_pThreadMutex_ 变量。

- (2) 在支持该功能的 POSIX 系统上，你可能希望调用 mlockall() 函数，将进程地址空间映射的所有页面锁定在物理内存中。这可以防止进程内存与磁盘之间发生非确定性的交换。标准桌面 Linux 不支持 mlockall()，因此已将其注释掉。

- (3) 从 main() 调用 QF_run() 函数，以便框架执行应用程序。在此 QF 移植中，QF_run() 函数用作“时钟线程”，以定期调用 QF_tick() 函数。

- (4) 调用回调函数 QF_onStartup()，让应用程序有机会执行启动操作。

- (5,6) 这两行代码尝试将当前线程（“时钟线程”）设置为 SCHED_FIFO 调度策略，并设置为该策略中的最大优先级。

在 Linux 中，最接近实时的调度策略是 SCHED_FIFO 策略，仅在具有“超级用户”权限时可用。QF_run() 尝试设置此策略以最大化其优先级，从而使系统时钟滴答以最及时的方式发生。但是，设置 SCHED_FIFO 策略可能会失败，很可能是由于权限不足。

- (6) 只要 l_running 标志被设置，“时钟”线程就会循环运行。

- (7) “时钟”线程在任何临界区之外调用 QF_tick()。

- (9,10) “时钟”线程在时间片剩余时间内进入睡眠状态。

我使用 select() 系统调用作为一种相当可移植的睡眠方式，因为它似乎能提供最短的睡眠时间，仅为一个时钟滴答。传递给 select() 的超时值会向上舍入到最近的滴答（桌面 Linux 上为 10 毫秒）。超时不能太短，因为系统可能会选择对非常短的超时进行忙等待。一个明显的替代方案——POSIX nanosleep 系统调用——似乎无法阻塞少于两个时钟滴答（20 毫秒）。

另外，根据手册页，Linux 上的 select() 函数会修改超时参数，以反映未睡眠的时间量。大多数其他实现不会这样做。我以可移植的方式处理这一特性，即在每次 select() 调用之前始终设置结构体的微秒部分（参见第 (9) 行）。

- (11) 当循环退出时，调用回调函数 QF_onCleanup()，让应用程序有机会执行清理操作。

- (12) 全局 Pthread 互斥量 QF_PthreadMutex_ 在退出前被清理。

- (13) QF_run() 函数退出，导致 main() 函数退出。系统终止进程并关闭从 main() 启动的所有 Pthread。

- (14) 刚才描述的退出序列在应用程序调用 QF_stop() 时触发，该函数停止 QF_run() 中的循环。

以下静态函数 thread_routine() 指定了所有活动对象的线程函数。

- (15) 在此 POSIX 移植中，所有活动对象线程都执行相同的函数 thread_routine()，其结构如第 6 章图 6.12(A) 所示。线程例程具有 POSIX API pthread_create() 所期望的精确签名。参数 arg 被设置为拥有该线程的活动对象。

- (16) 线程例程设置 QActive.running 标志以继续本地事件循环。

- (17) 只要 QActive.running 标志被设置，事件循环就会继续。

- (18-20) 这些是活动对象线程的三个步骤（参见第 7 章清单 7.8）。

- (21) 事件循环终止后，活动对象将从框架中移除。

- (22) 从线程例程返回会清理 POSIX 线程。

- (23) pthread_create() 函数在内部为线程分配堆栈空间。此断言确保未提供堆栈存储，因为那将是浪费的。

- (24) 初始化活动对象的本机 QF 事件队列。

- (25) 初始化 Pthread 条件变量。

- (26) 设置活动对象的优先级。

- (27) 活动对象已注册到 QF 框架。

- (28) 初始化活动对象的状态机。

- (29-33) 初始化活动对象线程的属性结构。在第一次尝试中，线程使用 SCHED_FIFO 策略创建。

根据手册页（针对 pthread_attr_setschedpolicy()），Linux Pthread 实现中支持的唯一值是 PTHREAD_SCOPE_SYSTEM，这意味着线程与机器上运行的所有进程竞争 CPU 时间。特别是，线程优先级是相对于机器上所有其他进程的优先级来解释的。这很好，因为如果我们将优先级设置得足够高，似乎没有其他进程（或其中运行的线程）可以控制 CPU。但是，QF 将优先级数量限制为 QF_MAX_ACTIVE。假设 QF 应用程序将是实时的，此移植为系统线程（例如，时钟线程、I/O）保留了三个最高的 Linux 优先级，并将其余最高优先级留给活动对象。

- (34) 创建活动对象 Pthread。如果线程创建失败，很可能是由于权限不足，无法使用实时策略 SCHED_FIFO。

- (35-37) 修改线程属性以使用默认调度策略 SCHED_OTHER 和优先级零。

- (38) 再次尝试创建 Pthread。这次必须成功，否则应用程序无法继续。

- (39) 清理 Pthread 属性结构。

- (40) 要停止活动对象，`QActive_stop()` 函数会清除 `QActive.running` 标志。这会在第 (17) 行停止活动对象事件循环，并导致线程例程退出。

- (41) 清理条件变量。

### 8.5 摘要

系统级软件（例如 QF 实时框架）的可移植性对其可用性至关重要，尤其是在实时嵌入式系统（RTES）领域。QF 从设计之初就旨在高度适应各种 CPU 架构、操作系统和编译器。毫无疑问，可移植性的易实现性一直是框架设计、实现和测试中最困难、最繁琐且最耗时的方面。

QF 包含一个明确定义的平台抽象层（PAL），它封装了所有平台特定代码，并将其与平台无关代码清晰分离。QF PAL 必须比各种 RTOS 中发现的硬件抽象层（HAL）更加灵活。一方面，PAL 必须允许将 QF 框架轻松移植到“裸机”CPU 和编译器。这种可移植性用于独立的 QF 配置，例如合作式“香草”内核，以及我在第 10 章中描述的 QK 抢占式内核。另一方面，QF PAL 还必须允许 QF 与任何 RTOS/OS 之间的集成，这发生在外部 RTOS/OS 提供的 API 级别。

PAL 的正确结构和完整性只有在框架移植到广泛的不同实际目标（包括特殊的 CPU 和不总是标准的编译器）后才会显现。到目前为止，独立的 QF 配置已移植到 10 多种不同的 CPU 架构，从 8 位（例如，8051、PIC、AVR、68HC(S)08、Cypress M8C/PSoC），到 16 位（例如，MSP430、M16C、x86 实模式），再到 32 位架构（例如，传统 ARM、ARM Cortex-M3、Altera Nios II、x86）。QF 还已移植到六种主要操作系统和 RTOS，包括 Linux (POSIX)、Windows (Win32) 和 VxWorks。





请查看网站 www.quantum-leaps.com 以获取可用 QF 端口列表，因为新端口会经常添加。

下载 QF 端口或开发自己的端口后，需要测试该端口，以验证它是否在特定目标系统、特定操作系统和编译器上正常工作。此时，您需要一个测试应用程序，它应足够简单，以便您基本上单独测试 QF 框架，但又不能过于简单，以便能让大部分 QF 机制经受考验。在下一章中，我将描述一个我历史上用来测试所有 QF 端口的简单测试应用程序。

# 开发 QP 应用程序

> 示例并非影响他人的主要因素。它是唯一的因素。
> —阿尔伯特·施韦策

在前两章中，我解释了 QF 实时框架的内部工作原理以及将 QF 移植到各种 CPU、操作系统和编译器相关的问题。但是，我希望您意识到，QF 框架本身的内部实现方式与在框架之上开发应用程序的方式截然不同。

实时框架（如同任何系统级软件一样）在内部必须采用许多低级机制，例如临界区和底层 RTOS 的各种阻塞 API（如果您使用 RTOS）。这些机制始终很难正确使用，程序员往往低估其使用的真实风险和成本。

但好消息是，这种并发编程的传统方法被包含在框架内。一旦框架构建完成并经过彻底测试，它就为您提供了一种更快速、更安全、更可靠的并发、事件驱动软件开发方式。QF 应用程序不再需要直接处理临界区、信号量或其他此类机制。您可以有效且安全地编程主动对象，甚至不需要知道什么是信号量。然而，您的应用程序作为一个整体可以享受多任务的所有好处，例如最佳的确定性响应和良好的 CPU 利用率。

本章的目标是解释如何开发一个同时使用 QF 实时框架和本书第 1 部分中描述的 QEP 事件处理器的 QP 应用程序。我将从开发健壮且可维护的 QP 应用程序的一些一般规则和启发式方法开始。接下来，我将描述我历史上用来验证所有 QP 端口的测试应用程序。我将带您完成设计和实现此应用程序所需的所有步骤。在浏览这些步骤时，您也可以回到第 1 章中的“Fly ’n’ Shoot”游戏，这是一个比我在此处使用的示例稍微高级一些的示例。在本章中，我将解释如何将测试应用程序适应第 8 章中讨论的所有三个 QF 端口。本章以关于调整事件队列和事件池大小的指南结束。

### 9.1 开发 QP 应用程序的指南

QP 事件驱动平台使得使用 C 和 C++ 构建高效且可维护的事件驱动应用程序成为可能。但是，也有可能错误地使用 QP，基本上抵消了其优势。本节总结了使用 QP 实现主动对象计算时充分发挥其优势的主要规则和启发式方法。

#### 9.1.1 规则

开发基于主动对象的应用程序时，您应尽力遵守以下两条规则，不得有例外：

- 主动对象应仅通过异步事件交换进行交互，不应共享内存或其他资源
- 主动对象不应在 RTC 处理过程中阻塞或忙等待事件。

我强烈建议您认真对待这些规则并严格遵守。作为回报，QF 实时框架可以保证您的应用程序免受抢占式多任务处理的传统风险，例如竞态条件、死锁、优先级反转、饥饿和非确定性。特别是，您在应用程序级别永远不需要使用互斥量、信号量、监视器或其他此类麻烦的机制。即便如此，您的 QP 应用程序可以完全确定性，并能高效处理硬实时截止期限。

使用主动对象的规则强加了一定的编程纪律。在开发 QP 应用程序时，您肯定会受到诱惑去规避这些规则。

偶尔，在不同主动对象之间共享变量或互斥阻塞主动对象线程可能看起来是最简单的解决方案。但是，您应该抵制这种权宜之计。首先，您应该让自己相信这些规则存在是有充分理由的（例如，参见第 6 章和第 7 章）。其次，您必须相信可以在不违反规则的情况下得出一个好的解决方案。

我反复发现，遵守规则最终会带来更好的设计，并必然带来最终软件产品灵活性和健壮性增加所带来的回报。事实上，我建议您将每一次打破规则的诱惑视为发现应用程序中重要事项的机会。也许，您不会共享变量，而是会发现一个新信号或一个关键事件参数，它传达了一些重要信息。

其他艺术和工艺的许多例子表明，纪律对艺术是有益的。确实，一位艺术家的格言说：“形式是解放的。”正如 Fred Brooks [Brooks 95] 优雅地写道：“巴赫的创作产出似乎丝毫没有因每周必须创作一种有限形式的康塔塔而受到抑制。”

我坚信，像 QF 实时框架这样的外部架构提供会增强而非限制创造力。

#### 9.1.2 启发式方法

在本书第 II 部分中，您可以找到构建基于主动对象系统的几条基本准则。以下是快速摘要。

- 事件驱动编程需要相对于传统顺序编程的范式转变。在传统方法中，您专注于共享资源和各种阻塞机制（例如信号量）来发出事件信号。事件驱动编程的核心在于编写非阻塞代码并快速返回到事件循环。

- 您的主要目标是实现主动对象之间的松耦合。您寻求一种问题分区，避免资源共享并需要最少的通信（以交换事件的数量和大小为准）。

- 避免资源共享的主要策略是将资源封装在专用主动对象中，这些对象为系统其余部分管理资源。

- 主动对象的响应性由其状态机中最长的 RTC 步骤决定。为了满足硬实时截止期限，您需要将较长的处理分解为较短的步骤，或将此类处理移至其他优先级较低的主动对象。

- 开发基于主动对象的应用程序的一个良好起点是为主要用例绘制序列图。这些图表有助于您发现信号和事件参数，进而确定主动对象的结构。

- 一旦您有了最初的序列图，就应该构建其可执行模型。QP 事件驱动平台专门设计用于支持构建和执行极不完整（几乎为空）的原型。QP 的高可移植性使您可以在与最终目标不同的平台上构建模型（例如，您的 PC）。

- 大多数时候，您可以只关注主动对象的内部状态机，忽略其他方面（例如执行线程和事件队列）。事实上，开发 QP 应用程序主要是对主动对象的状态机进行详细阐述。通用 QEP 分层事件处理器（第 4 章）和基本状态模式（第 5 章）可以帮助您解决问题的这部分。

### 9.2 哲学家就餐问题

我历史上用来验证 QF 端口的测试应用程序基于经典的哲学家就餐问题（DPP），该问题由 Edsger Dijkstra 于 1971 年提出并解决 [Dijkstra 71]。DPP 应用程序比第 1 章中描述的“Fly ’n’ Shoot”游戏更简单，只需在目标板上使用几个 LED 即可进行测试，而“Fly ’n’ Shoot”游戏则需要图形显示。尽管如此，DPP 包含六个并发主动对象，它们通过发布-订阅和直接事件发布机制交换事件。该应用程序使用五个时间事件（定时器）以及动态事件和静态事件。





#### 9.2.1 步骤 1：需求

首先，你始终需要理解你的应用程序应该完成什么。对于简单的应用程序，需求是通过问题规范传达的，DPP 的问题规范如下。

五位哲学家围坐在一张桌子旁，桌子中间有一大盘意大利面（参见图 9.1）。每两位哲学家之间放着一把叉子。意大利面非常滑，哲学家需要两把叉子才能吃它。哲学家的生活由思考和进食交替的时期组成。当哲学家想要吃饭时，他会尝试获取叉子。如果成功获取两把叉子，他会吃一段时间，然后放下叉子并继续思考。关键问题是，一组有限的任务（哲学家）正在共享一组有限的资源（叉子），并且每个资源在同一时间只能由一个任务使用。（另一种东方版本将意大利面替换为米饭，将叉子替换为筷子，这或许更好地解释了为什么哲学家需要两根筷子才能吃饭。）

![](img/7492738fd56bd2632c3f3134e0cf0873_480_0.png)

图 9.1：哲学家就餐问题。

#### 9.2.2 步骤 2：序列图

设计任何事件驱动系统时，一个好的起点是根据问题规范中识别出的主要场景（主要用例）绘制序列图。要绘制此类图表，你需要将问题分解为活动对象，其主要目标是尽量减少活动对象之间的耦合。你寻求一种问题划分方式，避免资源共享，并在交换事件的数量和大小方面需要最少的通信。

DPP 被专门设计用来让哲学家争夺叉子，叉子在此情况下是共享资源。在活动对象系统中，处理此类共享资源的通用设计策略是将它们封装在一个专用活动对象内部，并让该对象为系统的其余部分管理共享资源（即，不直接共享资源，而是让应用程序的其余部分共享这个专用活动对象）。当你将此策略应用于 DPP 时，你自然会得到一个专用活动对象来管理叉子。我将这个活动对象命名为 Table。

图 9.2 中的序列图显示了任何两个相邻哲学家与 Table 活动对象之间最具代表性的事件交换。

![](img/7492738fd56bd2632c3f3134e0cf0873_481_0.png)

图 9.2：DPP 应用程序的序列图。

- (1) 每个 Philosopher 活动对象处于“思考”状态。进入此状态时，Philosopher 会触发一个一次性定时事件来终止思考。

- (2) QF 框架将定时事件（计时器）发布到 Philosopher[m]。

- (3) 接收到 TIMEOUT 事件后，Philosopher[m] 转换到“饥饿”状态，并将 HUNGRY(m) 事件发布到 Table 活动对象。事件的参数告诉 Table 哪个 Philosopher 正在变得饥饿。

- (4) Table 活动对象发现 Philosopher[m] 的叉子可用，并通过发布 EAT(m) 事件授予其进食许可。

- (5) 进食许可触发 Philosopher[m] 转换到“进食”状态。同样，进入“进食”状态时，哲学家会触发其一次性定时事件来终止进食。

- (6) Philosopher[n] 接收到 TIMEOUT 事件，其行为与 Philosopher[m] 完全相同，即转换到“饥饿”状态，并将 HUNGRY(n) 事件发布到 Table 活动对象。

- (7) 这次，Table 活动对象发现 Philosopher[n] 的叉子不可用，因此不授予进食许可。Philosopher[n] 保持在“饥饿”状态。

- (8) QF 框架将终止进食的超时事件传递给 Philosopher[m]。退出“进食”状态时，Philosopher[m] 发布 DONE(m) 事件，通知应用程序它不再进食。

- (9) Table 活动对象计算空闲叉子，并检查 Philosopher[m] 的任何直接邻居是否饥饿。Table 将 EAT(n) 事件发布到 Philosopher[n]。

- (10) 进食许可触发 Philosopher[n] 转换到“进食”状态。

#### 9.2.3 步骤 3：信号、事件和活动对象

像图 9.2 这样的序列图可以帮助你发现活动对象之间交换的事件。信号和事件参数的选择可能是任何事件驱动系统中最重要的设计决策。信号会影响应用程序的其他主要组件：活动对象的事件和状态机。

在 QP 中，信号通常是枚举常数，带参数的事件是派生自 QEvent 基础结构的结构。清单 9.1 显示了 DPP 应用程序中使用的信号和事件。DPP 示例代码的 DOS 版本（使用 C 语言）位于 <qp>\qp\examples\80x86\dos\tcpp101\1\dpp\ 目录中，其中 <qp> 代表你选择安装随附软件的安装目录。

### 注意

在本节中，我描述了 DPP 应用程序的平台无关代码。此代码在所有 DPP 版本中实际上是相同的，例如 Linux 版本、µC/OS-II 版本、Cortex-M3 版本以及第 10 章中描述的 QK 版本。

### 清单 9.1 DPP 应用程序中使用的信号和事件（文件 dpp.h）

```
#ifndef dpp.h
#define dpp.h

(1) enum DPP_Signals {
(2)   EAT_SIG = Q_USER_SIG,   /* published by Table to let a philosopher eat */
    DONE_SIG,     /* published by Philosopher when done eating */
    TERMINATE_SIG,  /* published by BSP to terminate the application */
(3)   MAX_PUB_SIG,    /* the last published signal */
    MAX_SIG,
(4)   HUNGRY_SIG,   /* posted directly from hungry Philosopher to Table */
(5)   MAX_SIG,    /* the last signal */
  };

typedef struct TableEvtTag {
(6)   QEvent super;    /* derives from QEvent */
    uint8_t philNum;   /* Philosopher number */
  } TableEvt;

enum { N_PHILO = 5 };   /* number of Philosophers */

(7) void Phil_ctor(void);   /* ctor that instantiates all Philosophers */
(8) void Table_ctor(void);

(9) extern QActive * const AO_Philo[N_PHILO]; /* "opaque" pointers to Philo AOs */
(10) extern QActive * const AO_Table;   /* "opaque" pointer to Table AO */

#endif   /* dpp.h */
```

(1) 对于像 DPP 这样的小型应用程序，我将所有信号定义在一个枚举中（而不是分别定义在不同的枚举中，或者更糟的是，作为预处理器 #define 宏）。枚举会自动保证信号的唯一性。

(2) 请注意，用户信号必须从偏移量 Q_USER_SIG 开始，以避免与保留的 QEP 信号重叠。

- (3) 我喜欢将所有全局发布的信号放在枚举的顶部，并使用 MAX_PUB_SIG 枚举来自动跟踪应用程序中最大的已发布信号。

- (4) 我决定哲学家会将 HUNGRY 事件直接发布到 Table 对象，而不是公开发布该事件（也许哲学家“害羞”不愿让其他哲学家知道自己饥饿）。这样，我可以演示在单个应用程序中直接事件发布和发布-订阅机制共存。

- (5) 我使用 MAX_SIG 枚举来自动跟踪应用程序中使用的信号总数。

- (6) 每个带参数的事件（例如 TableEvt）都派生自 QEvent 基础结构。

我喜欢将每个活动对象的代码和数据结构严格封装在其自己的 C 文件中。例如，活动对象 Table 的所有代码和数据都封装在文件 table.c 中，其外部接口由函数 Table_ctor() 和指针 AO_Table 组成。

- (7,8) 这些函数执行系统中活动对象的早期初始化。它们扮演静态“构造函数”的角色，在 C 语言中你需要显式调用它们，通常在 main() 函数开头处调用。

- (9,10) 这些全局指针代表应用程序中的活动对象，并用于直接向活动对象发布事件。由于指针可以在编译时初始化，我喜欢将它们声明为 const，以便可以将其放置在 ROM 中。活动对象指针是“不透明”的，因为它们无法访问整个活动对象，只能访问从 QActive 结构继承的部分。

#### 9.2.4 步骤 4：状态机

在应用程序级别，你可以大多忽略活动对象的某些方面，例如单独的任务上下文或私有事件队列，并将其主要视为状态机。事实上，开发 QP 应用程序的主要工作就是详细阐述活动对象的状态机。

图 9.3(A) 显示了与 Philosopher 活动对象关联的状态机，它清楚地展示了由“思考”、“饥饿”和“进食”状态组成的生命周期。





![](img/7492738fd56bd2632c3f3134e0cf0873_485_0.png)

### 图 9.3: 与哲学家活动对象 (A) 和 Table 活动对象 (B) 关联的状态机

该状态机在进入“hungry”状态时产生 HUNGRY 事件，在退出“eating”状态时产生 DONE 事件，因为这准确反映了这些事件的语义。另一种方法——从相应的 TIMEOUT 转换中生成这些事件——无法保证在状态机未来潜在修改中保留语义。这实际上是状态机设计的通用准则。

| 准则 |
| --- |
| 优先使用进入和退出动作，而非转换上的动作。 |

图 9.3(B) 显示了与 Table 活动对象关联的状态机。该状态机非常简单，因为 Table 通过扩展状态变量而非状态机来跟踪叉子和饥饿的哲学家。图 9.3(B) 中的状态图显然无法传达 Table 活动对象的行为，因为缺少动作规范。我决定省略这些动作，因为包含它们需要将大部分 Table 代码剪切粘贴到图中，这会使图表过于杂乱。在这种情况下，该图相对于代码并未增加多少价值。

如前所述，我倾向于将每个活动对象严格封装在专用源文件（.C 文件）中。清单 9.2 显示了文件 table.c 中 Table 活动对象的声明（活动对象结构）和完整定义（状态处理函数）。在紧随此清单之后的说明部分，我将重点介绍封装活动对象和使用 QF 服务的技术。我在此不重复状态机元素的编码方法，我已在本书第 1 部分（第 1 章和第 4 章）中给出。

![](img/7492738fd56bd2632c3f3134e0cf0873_486_0.png)

### 图 9.4: 哲学家和叉子的编号（参见清单 9.2 中的宏 LEFT() 和 RIGHT()）。

### 清单 9.2 Table 活动对象（文件 table.c）；粗体表示 QF 服务

```
#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"

Q_DEFINE_THIS_FILE

/* Active object class -----------------------------------------------------*/
(1) typedef struct TableTag {             /* derives from QActive   */
(2)     QActive super_;                   /* states of the forks    */
(3)     uint8_t nFork[N_PHILO];           /* remembers hungry philosophers */
(4)     uint8_t isHungry[N_PHILO];
} Table;

static QState Table_initial(Table *me, QEvent const *e); /* pseudostate */
static QState Table_serving(Table *me, QEvent const *e); /* state handler */

(5) #define RIGHT(n) ((uint8_t)(((n) + 1) % (N_PHILO - 1)) % N_PHILO)
(6) #define LEFT(n)  ((uint8_t)(((n) + (N_PHILO - 1)) % N_PHILO))
enum ForkState { FREE, USED };

/* Local objects -----------------------------------------------------------*/
(7) static Table l_table;                 /* the single instance of the Table active object */
(8) QActive *const AO_Table = (QActive *) &l_table; /* "opaque" AO pointer */

/* ... */
(9) void Table_ctor(void) {
    uint8_t n;
    Table *me = l_table;
(10)    QActive_ctor(&me->super_, (QStateHandler)&Table_initial);
(11)    for (n = 0; n < N_PHILO; ++n) {
        me->fork[n] = FREE;
        me->isHungry[n] = 0;
    }
/* ........................................................... */
QState Table_initial(Table * me, QEvent const * e) {
    (void)e; /* avoid the compiler warning about unused parameter */
(12)    QActive_subscribe((QActive *) me, DONE_SIG);
(13)    QActive_subscribe((QActive *) me, TERMINATE_SIG);
(14)    /* signal HUNGRY_SIG is posted directly */
    return Q_TRAN(Table_serving);
}
/* ........................................................... */
QState Table_serving(Table * me, QEvent const * e) {
    uint8_t n, i;
    TableEvt *pe;
    switch (e->sig) {
    case HUNGRY_SIG: {
(15)        BSP_pubDelay();
        n = ((TableEvt const *) e)->philoNum;
        /* phil ID must be in range and he must not be hungry */
(16)        Q_ASSERT((n < N_PHILO) && (!(me->isHungry[n])));
(17)        BSP_displayPhilStat(n, "hungry ");
        m = LEFT(n);
        if ((me->fork[n] == FREE) && (me->fork[n] == FREE)) {
            me->fork[n] = me->fork[n] = USED;
            pe = Q_NEW(TableEvt, EAT_SIG);
            pe->philoNum = n;
            QF_publish((QEvent *) pe);
            BSP_displayPhilStat(n, "eating ");
        }
        else {
            me->isHungry[n] = 1;
        }
        return Q_HANDLED();
    }
    case DONE_SIG: {
        BSP_pubDelay();
        n = ((TableEvt const *) e)->philoNum;
        /* phil ID must be in range and he must not be hungry */
(18)        Q_ASSERT((n < N_PHILO) && (!(me->isHungry[n])));
        BSP_displayPhilStat(n, "thinking");
        m = LEFT(n);
/* both forks of Phil[n] must be used */
(19)         Q_ASSERT((me->fork[n] == USED) && (me->fork[n] == USED));
        me->fork[n] = me->fork[n] = FREE;
        n = RIGHT(n);
        /* check the right neighbor */
        if (me->isHungry[n] == (me->fork[n] == USED)) {
            me->fork[n] = me->fork[n] = USED;
            me->isHungry[n] = 0;
            pe = Q_NEW(TableEvt, QAT_SIG);
            pe->philoNum = m;
            QF_publish((QEvent *)pe);
            BSP_displayPhilStat(m, "eating ");
        }
(20)         n = LEFT(n);
        /* check the left neighbor */
        n = LEFT(n);
        if (me->isHungry[n] == (me->fork[n] == USED)) {
            me->fork[n] = me->fork[n] = USED;
            me->isHungry[n] = 0;
            pe = Q_NEW(TableEvt, QAT_SIG);
            pe->philoNum = m;
            QF_publish((QEvent *)pe);
            BSP_displayPhilStat(m, "eating ");
        }
(21)         return Q_HANDLED();
    }
    case TERMINATE_SIG: {
(22)         QF_stop();
        return Q_HANDLED();
    }
    }
    return Q_SUPER(QHsm_top);
}
```

- (1) 为实现真正的封装，我将活动对象结构的声明放在源文件（.C 文件）中。

- (2) 应用程序中的每个活动对象都派生自 QActive 基础结构。

- (3) Table 活动对象在数组 fork[] 中跟踪叉子。叉子的编号如图 9.4 所示。

- (4) 同样，Table 活动对象需要记住哪些哲学家处于饥饿状态，以防叉子不能立即可用。Table 在数组 isHungry[] 中跟踪饥饿的哲学家。哲学家的编号如图 9.4 所示。

- (5.6) 辅助宏 LEFT() 和 RIGHT() 分别访问左侧和右侧的哲学家或叉子，如图 9.4 所示。

- (7) 我静态分配 Table 活动对象。通过将此对象定义为 static，我使其在 .c 文件之外不可访问。

- (8) 在外部，Table 活动对象仅通过“不透明”指针 AO_Table 可知。该指针声明为 'const'（const 在 '*' 之后），这意味着指针本身不能更改。这确保了活动对象指针不会意外更改，并允许编译器将活动对象指针分配到 ROM 中。

- (9) 函数 Table_ctor() 执行 Table 活动对象的实例化。它扮演静态“构造函数”的角色，在 C 中你需要显式调用它，通常在 main() 的开头。

> **注意**
> 在 C++ 中，静态构造函数会在 main() 之前自动调用。这意味着在 DPP 的 C++ 版本中（位于 <qp>/qcpp/examples/80x86/dos/tcpp101\\dpp），你为 Table 类提供一个普通构造函数，无需显式调用它。但是，你必须确保特定嵌入式目标的启动代码包含 C++ 初始化所需的额外步骤。

- (10) 构造函数必须首先实例化 QActive 超类。

- (11) 构造函数随后可以初始化活动对象的内部数据成员。

- (12,13) 活动对象在最顶层的初始转换中订阅所有感兴趣的信号。

> **注意**
> 我经常看到新的 QP 用户忘记订阅事件，因此在首次运行应用程序时，应用程序看起来是“死”的。

- (14) 请注意，Table 不订阅 HUNGRY 事件，因为该事件是直接发布的。





- (15) 我在状态机中添加了对函数 BSP_busyDelay() 的调用，以人为延长 RTC 处理时间。函数 BSP_busyDelay() 在计数循环中忙等待，而你可以从命令行或通过调试器调整此循环的迭代次数。这种技术让我能够增加各种抢占的概率，从而帮助我使用 DPP 应用程序对各种 QP 端口进行压力测试。

- (16,18,19) Table 状态机大量使用断言来监控 DPP 应用程序的正确执行。例如，在第 (19) 行，刚吃完饭的哲学家的两把叉子必须都被使用。

- (17) 向屏幕输出是一项 BSP（板级支持包）操作。不同的 BSP 以不同方式实现此操作，但 Table 状态机的代码无需更改。

- (20,21) Table 主动对象可能在单个 RTC 步骤中发布两个事件。

- (22) 在接收到 TERMINATE 事件后，Table 主动对象调用 QF_stop() 来停止 QF 并返回到底层操作系统。

哲学家主动对象并未带来本质上新的技术，因此我在此不重复 philo.c 文件的清单。我想提到的关于哲学家的唯一有趣方面是，所有五个哲学家主动对象都是同一主动对象类的实例。哲学家状态机也使用少量断言来根据问题规范监控应用程序的正确执行。

#### 9.2.5 步骤 5：初始化和启动应用程序

大部分系统初始化和应用程序启动都可以以与平台无关的方式编写。换句话说，你可以为许多 QP 端口的 DPP 应用程序使用基本相同的 main() 函数。

通常，你从 main() 启动所有主动对象。QActive_start() 函数的签名迫使你在启动时对每个主动对象做出几个重要决定。首先，你需要决定主动对象的相对优先级。其次，你需要决定为每个主动对象预分配的事件队列的大小。队列的正确大小实际上与优先级相关，我将在即将到来的第 9.4 节中讨论这一点。第三，在某些 QF 端口中，你需要为每个主动对象提供单独的堆栈，这也需要充分配置。最后，你需要决定启动主动对象的顺序。

当你使用 OS 或 RTOS 时，启动主动对象的顺序变得重要，在这种系统中，生成的线程会立即开始运行，可能会抢占你用来启动应用程序的 `main()` 线程。例如，如果新创建的主动对象尝试将事件直接发布到尚未创建的另一个主动对象，这可能会导致问题。这种情况在 DPP 中不会发生，但如果这对你来说是个问题，你可以尝试在所有主动对象启动之前锁定调度器。然后你可以在 `QF_onStartup()` 回调中解锁调度器，该回调在 QF 接管控制权之前立即调用。某些 RTOS（例如，µC/OS-II）允许你推迟多任务的启动，直到启动主动对象之后。另一种替代方案是从其他主动对象内部启动主动对象，但这种设计会增加耦合，因为充当启动垫的主动对象必须知道要启动的所有主动对象的优先级、队列大小和堆栈大小。

清单 9.3 初始化和启动 DPP 应用程序（文件 main.c）

```c
#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"

/* Local-scope objects -------------------------------------------------------*/
(1) static QEvent const *l_tableQueueSto[N_PHILO];
(2) static QEvent const *l_philoQueueSto[N_PHILO][N_PHILO];
(3) static QSubscrSto l_subscrSto[MAX_PUB_SIG];

(4) static union SmallEvent {
(5)     void *min_size;
        TableEvt te;
(6) } /* other event types to go into this pool */
(7) l_smlPoolSto[2*N_PHILO]; /* storage for the small event pool */

/*..........................................................................*/
int main(int argc, char *argv[]) {
    uint8_t n;

(8)   Philo_ctor();    /* instantiate all Philosopher active objects */
(9)   Table_ctor();    /* instantiate the Table active object */

(10)  BSP_init(argc, argv);    /* initialize the Board Support Package */

(11)  QF_init();    /* initialize the framework and the underlying RT kernel */

(12)  QF_psInit(l_subscrSto, Q_DIM(l_subscrSto)); /* init publish-subscribe */
(13)   QF_poolInit(l_smallPoolSto, sizeof(l_smallPoolSto), sizeof(l_smallPoolSto[0]));   /* initialize event pools... */
(14)   for (n = 0U; n < N_PHILO; ++n) {   /* start the active objects... */
       QActive_start(AO_Philo[n], (uint8_t)(n + 1),
           l_smallQueueSto[n], Q_DIM(l_smallQueueSto[n]),   /* no private stack */
           (QEvent *)0);
   }
(15)   QActive_start(AO_Table, (uint8_t)(N_PHILO + 1),
       l_tableQueueSto, Q_DIM(l_tableQueueSto),   /* no private stack */
       (QEvent *)0);
(16)   QF_run();    /* run the QF application */
       return 0;
   }
```

- (1,2) 所有事件队列的内存缓冲区都是静态分配的。
- (3) 订阅者列表的内存空间也是静态分配的。MAX_PUB_SIG 枚举在此处很有用。
- (4) 联合体 SmallEvent 包含由“小”事件池服务的所有事件。
- (5) 联合体包含一个指针大小的成员，以确保联合体的大小至少如此之大。
- (6) 你添加所有希望从此事件池服务的事件。
- (7) “小”事件池的内存缓冲区是静态分配的。
- (8,9) main() 函数首先调用所有静态“构造函数”（参见清单 9.1 (7-8)）。在 C++ 中不需要此步骤。
- (10) 目标开发板已初始化。
- (11) QF 与底层 OS/RTOS 一起初始化。
- (12) 发布-订阅机制已初始化。如果你的应用程序不使用发布-订阅，则不需要调用 QF_psInit()。
- (13) 通过最多调用三次 QF_poolInit() 可以初始化最多三个事件池。后续调用必须按照事件池块大小递增的顺序进行。如果你的应用程序不使用动态事件，则不需要调用 `QF_poolInit()`。
- (14,15) 所有主动对象都使用“不透明”的主动对象指针启动（参见清单 9.1(9-10)）。在这个特定示例中，主动对象在没有私有堆栈的情况下启动。但是，某些 RTOS（例如 µC/OS-II）要求为所有主动对象预分配堆栈。
- (16) 控制权移交给 QF 以运行应用程序。`QF_run()` 可能永远不会返回。

#### 9.2.6 步骤 6：优雅地终止应用程序

在嵌入式系统中，终止应用程序通常不是一个大问题，因为嵌入式程序几乎从不需要优雅地终止。典型嵌入式系统的工作永远不会完成，大多数嵌入式软件会一直运行，直到断电为止，以先发生者为准。

**注意**

你仍然需要仔细设计和测试由 CPU 异常或断言违规触发的嵌入式系统故障安全机制。但是，这种情况代表灾难性关机，随后可能会重置。本节的主题是优雅终止，它是正常应用程序生命周期的一部分。

但是，在桌面程序中，或者当嵌入式应用程序运行在通用操作系统（如 Linux、Windows 或 DOS）之上时，QP 应用程序的关闭变得重要。问题是，要*优雅地*终止，应用程序必须清理其生命周期内分配的所有资源。这种关闭始终是特定于应用程序的，无法在框架级别普遍预编程。

DPP 应用程序使用以下机制进行关闭：当用户决定终止应用程序时，会发布全局 TERMINATE 事件。在 DPP 中，只有 Table 主动对象订阅此事件（清单 9.2(13)），但一般来说，所有在退出前需要清理任何内容的主动对象都应该订阅 TERMINATE 事件。最后一个订阅者，通常是优先级最低的



subscriber, calls the QF_stop() function (Listing 9.2(22)). As described in Chapter 8, QF_stop() is implemented in the QF port. Often, QF_stop() causes the QF_run() function to return. Right before transferring control to the underlying operating system, QF invokes the QF_onCleanup() callback. This callback gives the application the last chance to clean up globally (e.g., the DOS version restores the original DOS interrupt vectors).

Finally, you can also stop individual active objects and let the rest of the application continue execution. The cleanest way to end an active object's thread is to have it stop itself by calling QActive_stop(me), which should cause a return from the active object's thread routine. Of course, to “commit a suicide” voluntarily, the active object must be running and cannot be waiting for an event. In addition, before disappearing, the active object should release all the resources acquired during its lifetime. Finally, the active object should unsubscribe from receiving all signals and somehow should make sure that no more events will be posted to it directly. Unfortunately, all these requirements cannot be preprogrammed generically and always require some work on the application programmer's part.

### 9.3 在各种平台上运行 DPP

I generally use the same DPP source code to test the QP ports on various CPUs, operating systems, and compilers. The only platform-dependent file is the board support package (BSP) definition and sometimes the main() function. In this section I describe what needs to be done to execute the DPP application with the “vanilla” kernel (I cover two versions: for 80×86 and Cortex-M3), as well as µC/OS-II on DOS and Linux.

### 9.3.1 DOS 上的“原生”内核

The code for the DPP port to 80x86 with the “vanilla” kernel is located in the directory <qp>\qp\examples\80x86\dos\tcpp1011\dpp\. The directory contains the Turbo C++ 1.01 project files to build the application. You can execute the application by double-clicking the executables in the dbg\, rel\, or spy\ subdirectories. Figure 9.5 shows the output generated by the DPP executable. Listing 9.4 shows the BSP for this version of DPP.

![](img/7492738fd56bd2632c3f3134e0cf0873_495_0.png)

Figure 9.5: 在 DOS 控制台中运行的 DPP 测试应用程序。

```c
Listing 9.4 BSP for the DPP application with the "Vanilla" kernel on DOS
(file <<qp>/pc/examples\\80x86\\dos\\tcpp1011\\dpp\\bsp.c)

#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"
...

/* Local-scope objects-----------------------------------------------*/
static void interrupt (*_oldDosTmrISR)();
static void interrupt (*_oldDosKbdISR)();
static uint32_t _l_delay = 0UL; /* limit for the loop counter in busyDelay() */

#define TMR_VECTOR 0x08
#define KBD_VECTOR 0x09

/* ... ---------------------------------------------------------------*/
(1) void interrupt ISR_tmr(void) {
(2)     QF_INT_UNLOCK(dummy); /* unlock interrupts */
(3)     QF_tick(); /* call QF_tick() outside of critical section */
(4)     QF_INT_LOCK(dummy); /* lock interrupts again */
(5)     outportb(0x20, 0x20); /* write EOI to the master 8259A PIC */
    /* ... ---------------------------------------------------------------*/
}

void interrupt ISR_kbd(void) {
    uint8_t key;
    uint8_t kcr;

    QF_INT_UNLOCK(dummy);    /* unlock interrupts */
    key = input(0x60);       /* key scan code from the 8042 kbd controller */
    kcr = input(0x61);       /* get keyboard control register */
    outputb(0x61, (uint8_t)(kcr | 0x80)); /* toggle acknowledge bit high */
    outputb(0x61, kcr);      /* toggle acknowledge bit low */
    if (key == (uint8_t)0x129) {   /* ESC key pressed? */
        static QF_evt_t term = { TERMINATE_SIG, 0 }; /* static event */
        QF_publish((QEvent *)&term); /* publish to all interested AOs */
    }
    QF_INT_LOCK(dummy);      /* lock interrupts again */
    outputb(0x20, 0x20);     /* write EOI to the master 8259A PIC */
}
/*..........................................................................*/
void QF_onStartup(void) {    /* save the original DOS vectors ... */
(6)    _oldDosTmrISR = getvect(TMR_VECTOR);
(7)    _oldDosKbdISR = getvect(KBD_VECTOR);
(8)    QF_INT_LOCK(dummy);
(9)    setvect(TMR_VECTOR, ISR_tmr);
    setvect(KBD_VECTOR, ISR_kbd);
    QF_INT_UNLOCK(dummy);
}
/*..........................................................................*/
void QF_onCleanup(void) {    /* restore the original DOS vectors ... */
(10)   setvect(TMR_VECTOR, _oldDosTmrISR);
(11)   setvect(KBD_VECTOR, _oldDosKbdISR);
    QF_INT_UNLOCK(dummy);
    _exit(0);                /* exit to DOS */
}
/*..........................................................................*/
void QF_onIdle(void) {       /* called with interrupts LOCKED */
(12)   QF_INT_UNLOCK(dummy);  /* always unlock interrupts */
}
/*..........................................................................*/
void BSP_init(int argc, char *argv[]) {
    if (argc > 1) {
        _l_delay = atol(argv[1]); /* set the delay counter for busy delay */
    }
    printf("Dining Philosophers Problem example"
           "\nQEP ver %d.%d\n"
           "Press ESC to quit...\n",
           QEP_getVersion());
}

void BSP_busyDelay(void) {
    uint32_t volatile i = _l_delay;
    while (i-- > 0UL) {    /* busy-wait loop */
    }
}

void BSP_displayPhilStat(uint8_t n, char const *stat) {
    printf("Philosopher %d is %s\n", (int)n, stat);
}

void Q_onAssert(char const Q_ROM * const Q_ROM_VAR file, int line) {
    QF_INT_LOCK(dummy);    /* cut off all interrupts */
    fprintf(stderr, "Assertion failed in %s, line %d", file, line);
    QF_stop();
}
```

- (1) 编译器支持的 Turbo C++ 1.01 编译器提供了扩展关键字 "interrupt"，使你能够用 C/C++ 编写 ISR。编译器支持的 ISR 对于“原生”内核来说已足够。
- (2) 80x86 处理器在向量到 ISR 之前会在硬件层面锁定中断。不过，中断可以立即解锁，因为 8259A 可编程中断控制器在中断到达 CPU 之前对其进行优先级排序。
- (3) QF_tick() 服务在临界区之外调用。你不能在临界区内调用任何 QF 服务，因为这个“原生”移植使用简单的“无条件中断锁定和解锁”策略，这禁止嵌套临界区。
- (4) 在退出中断之前锁定中断。
- (5) 中断结束（EOI）指令发送到主 8259A PIC，以便它结束对该中断级别的优先级排序。
- (6) 保存原始 DOS 中断向量以便在清理时恢复。
- (8,9) 为该移植层设置自定义中断。这必须在临界区内完成。
- (10,11) 清理时，恢复原始 DOS 中断。
- (12) 在“原生”内核中，QF_idle() 回调在中断锁定的情况下被调用，并且必须始终解锁中断（参见第 8 章中的第 8.2.4 节）。
- (13,14) BSP_busyDelay() 函数的循环计数器从第一个命令行参数设置。你不应过度使用此参数，因为你可能会通过创建一组不可调度的任务来使 CPU 过载。在这种情况下，QF 最终会因事件队列溢出而触发断言。
- (15) 哲学家状态的输出实现为 printf() 语句（参见图 9.5）。请注意，输出仅来自 Table 活动对象的上下文。
- (16) 断言失败时，应用程序停止并干净地退出到 DOS 提示符。

### 9.3.2 Cortex-M3 上的“原生”内核

The code for the DPP port to Cortex-M3 with the “vanilla” kernel is located in the directory <qp>/qpc/examples/cortex-m3/vanilla/iar/dpp\. The directory contains the IAR EWARM v5.11 project files to build the application and download it to the EV-LM3S811 board. Figure 9.6 shows the display of the board while it is executing the application. Listing 9.5 shows the BSP for this version of DPP.

![](img/7492738fd56bd2632c3f3134e0cf0873_498_0.png)

Figure 9.6: 在 EV-LM3S811 开发板（Cortex-M3）上运行的 DPP 测试应用程序。每个哲学家的状态显示为“t”（思考）、“e”（进食）或“h”（饥饿）。




清单 9.5 带有“原生”内核的裸机 Cortex-M3 上 DPP 应用程序的 BSP（文件 <qp>\<qp>\examples\cortex-m3\vanilla\iar\pp-ev-lm3s811\bsp.c）
```c
#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"

(1) #include "hw_ints.h" /* other Luminary Micro driver library include files */
   ...
   /* Local-scope objects -----------------------------------------------*/
   static uint32_t l_delay = 0UL; /* limit for the loop counter in busyDelay() */
   ...
   ...
   ...
(2) void ISR_SysTick(void) {
       QF_tick(); /* process all armed time events */
       /* add any application-specific clock-tick processing, as needed */
   }
   ...
   ...
   void BSP_init(int argc, char *argv[]) {
       (void)argc; /* unused: avoid the compiler warning */
       (void)argv; /* unused: avoid the compiler warning */
       ...
       /* Set the clocking to run at 20MHz from the PLL. */
(3)    SysCtlClockSet((SYSCTL_SYSDIV_10 | SYSCTL_USE_PLL |
                       SYSCTL_OSC_MAIN | SYSCTL_XTAL_6MHZ));
       ...
       /* Enable the peripherals used by the application. */
(4)    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOA);
       SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOC);
       ...
       /* Configure the LED, push button, and UART GPIO pins as required. */
(5)    GPIODirModeSet(GPIO_PORT_BASE, GPIO_PIN_0 | GPIO_PIN_1,
                       GPIO_DIR_MODE_IN);
       GPIODirModeSet(GPIO_PORT_BASE, PUSH_BUTTON, GPIO_DIR_MODE_IN);
       GPIODirModeSet(GPIO_PORT_BASE, USER_LED, GPIO_DIR_MODE_OUT);
       GPIOPinWrite(GPIO_PORT_BASE, USER_LED, 0);
       ...
       /* Initialize the OSRAM OLED display. */
(6)    OSRAMInit();
(7)    OSRAMstringDraw("Dining Philos", 0, 0);
(8)    OSRAMstringDraw("0, 1, 2, 3, 4, 0, 1");
       ...
       /* BSP_displayPhilStat() */
       void BSP_displayPhilStat(uint8_t n, char const *stat) {
           char str[2];
           str[0] = stat[0];
           str[1] = '\0';
           OSRAMstringDraw(str, (3*6+n + 6), 1);
       }
/*********************************************************************
* void BSP_busyDelay(void) {
    uint32_t volatile i = l_delay;
    while (i-- > 0UL) {    /* busy-wait loop */
    }
}
/*********************************************************************
* void QF_onStartup(void) {
    /* Set up and enable the SysTick timer. It will be used as a reference
     * for delay loops in the interrupt handlers. The SysTick timer period
     * will be set up for BSP_TICKS_PER_SEC.
     */
SysTickPeriodSet(SysCtlClockGet() / BSP_TICKS_PER_SEC);
SysTickEnable();
IntPrioritySet(FAULT_SYSTICK, 0xC0);    /* set the priority of SysTick */
SysTickIntEnable();    /* Enable the SysTick interrupts */
QF_INT_UNLOCK(dummy);    /* set the interrupt flag in PRIMASK */
}
/*********************************************************************
* void QF_onCleanup(void) {
*/
void QF_onIdle(void) {    /* entered with interrupts LOCKED, see NOTE001 */
    /* toggle the User LED on and then off, see NOTE002 */
    GPIOPinWrite(GPIO_PORTG_BASE, USER_LED, USER_LED);    /* User LED on */
    GPIOPinWrite(GPIO_PORTG_BASE, USER_LED, 0);    /* User LED off */
}
#ifdef NDEBUG
    /* Put the CPU and peripherals to the low-power mode.
     * you might need to customize the clock management for your application,
     * see the datasheet for your particular Cortex-M3 MCU.
     */
#endif /* NDEBUG */
QF_INT_UNLOCK(dummy);    /* always unlock the interrupts */
}
/*********************************************************************
* void Q_onAssert(char const Q_ROM * const Q_ROM_VAR file, int line) {
    (void)file;    /* avoid compiler warning */
    (void)line;    /* avoid compiler warning */
    QF_INT_LOCK(dummy);    /* make sure that all interrupts are disabled */
    for (;;) {    /* NOTE: replace the loop with reset for the final version */
    }
/* error routine that is called if the Luminary library encounters an error */
void error_(char *pcFilename, unsigned long uline) {
    Q_onAssert(pcFilename, uline);
}
}
```

- (1) Cortex-M3 的 BSP 依赖于随 EV-LM3S811 开发板提供的 Luminary Micro 驱动程序库。

- (2) 如第 8 章第 8.2.3 节所述，Cortex-M3 中的 ISR 只是常规 C 函数。系统时钟滴答由专为此目的设计的 Cortex-M3 SysTick 中断实现。请注意，Cortex-M3 进入 ISR 时中断处于解锁状态，因此在调用 QF 服务（例如 QF_tick()）之前无需解锁中断。

- (3-5) 板级初始化包括启用 DPP 应用程序使用的所有外设。

- (6-8) 图形 OLED 显示驱动程序已初始化，屏幕已为 DPP 应用程序做好准备。

- (9) 哲学家状态的输出实现为在屏幕上绘制一个字母（参见图 9.6）。请注意，输出仅发生在 Table 主动对象的上下文中。

- (10) 启动时，设置硬件系统时钟滴答速率。

- (11) 启用系统时钟滴答硬件。

- (12) Cortex-M3 在硬件中对所有中断进行优先级排序，强烈建议显式设置应用程序使用的每个中断的优先级。Cortex-M3 在字节的三个最高有效位中表示 ISR 优先级，其中 0xE0 为最低，0x00 为最高硬件优先级。优先级 0xC0 对应系统中的第二低优先级。

- (13) 在硬件中启用系统时钟滴答中断。

- (14) 已启用中断。

- (15) 运行在 EV-LM3S811 开发板上的 DPP 应用程序在“裸机”上运行，没有可返回的操作系统。在这种情况下，不使用清理回调。

- (16-18) 在第 8.2.4 节中，我已经讨论了运行在 Cortex-M3 上的“原生”内核的空闲处理。

- (19) 断言处理程序在 DPP 应用程序中进入永久循环。您需要将此循环替换为故障安全关机，随后可能在应用程序的生产版本中执行复位。

- (20) 函数 __error__() 用于 Luminary Micro 驱动程序库内部。该函数与 Q_onAssert() 具有相同的目的和签名。

#### 9.3.3 µC/OS-II

带有 µC/OS-II RTOS 的 DPP 移植到 80x86 的代码位于目录 <cpp>\qpc\examples\80x86\ucos2\tcpp101\l\dpp\ 中。该目录包含用于构建应用程序的 make.bat 批处理文件。您可以通过双击 dbg\, rel\ 或 spy\ 子目录中的可执行文件来运行 DPP 应用程序。图 9.7 显示了 DPP 可执行文件生成的输出。

![](img/7492738fd56bd2632c3f3134e0cf0873_502_0.png)

图 9.7: 在 µC/OS-II v2.86 之上的 DOS 控制台中运行的 DPP 测试应用程序。

如清单 9.6 所示，对于 µC/OS-II，您需要修改 main.c 源文件以提供主动对象任务的私有堆栈。这是传统抢占式内核所需 RAM 使用量中的一项大宗开销。您还需要创建一个专用的 µC/OS-II 任务来启动中断，如 Micro-C/OS-II 书籍 [Labrosse 02] 中所述。清单 9.7 显示了 µC/OS-II 钩子（回调）的定制，以调用 QF 时钟滴答处理。

清单 9.6 带有 µC/OS-II RTOS 的 DOS 上 DPP 应用程序的 main() 函数（文件 \qp\qp\examples\80x86\ucos2\tcpp101\l\dpp\main.c）
```c
#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"
/* --------------------------------------------------------------- */
/* Local-scope objects ------------------------------------------- */
(1) static OS_STK i_philoStk[N_PHILO] [256]; /* stacks for the Philosophers */
(2) static OS_STK i_tableStk[256]; /* stack for the Table */
(3) static OS_STK i_ucosTaskStk[256]; /* stack for the ucosTask */
/* --------------------------------------------------------------- */
int main(int argc, char *argv[]) {
    ...
    for (n = 0; n < N_PHILO; ++n) {
(4)     QActive_start(AO_Philo[n],
        i_philoQueueSto[n], Q_DIM(i_philoQueueSto[n]),
        i_philoStk[n], sizeof(i_philoStk[n]), QEvent *)0);
    }
(5)     QActive_start(AO_Table, (uint8_t) (N_PHILO + 1),
        i_tableQueueSto, Q_DIM(i_tableQueueSto),
        i_tableStk, sizeof(i_tableStk), QEvent *)0);
    /* create a uC/OS-II task to start interrupts and poll the keyboard */
(6)     OSTaskCreate(ucosTask,
        (void *)0,
        &i_ucosTaskStk[Q_DIM(i_ucosTaskStk) - 1], /* pdata */
        0); /* the highest uC/OS-II priority */
    QF_run(); /* run the QF application */
    return 0;
}
```

- (1-3) 您需要为应用程序中使用的所有 µC/OS-II 任务静态分配私有堆栈。在此，我将所有堆栈都超大地设置为 256 个 16 位堆栈条目（参见 µC/OS-II 移植文件 os_cpu.h 中 OS_STK 的定义）。但是，µC/OS-II 允许每个堆栈具有不同的大小。

- (4-5) 堆栈存储通过 QActive_start() 函数的 stkSto 和 stkSize 参数传递给主动对象。

- (6) 我还创建了额外的“原始”µC/OS-II 任务 ucosTask()，它启动所有中断并轮询键盘以确定何时终止应用程序。ucosTask() 函数的主体在清单 9.7 中显示。




#### 清单 9.7 针对 DOS 上 µC/OS-II RTOS 的 DPP 应用程序的 BSP (文件 <qp>/qp/examples\80x86\uCOS2\tcpp101\1\dpp\bsp.c)

```
#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"
#include "video.h"

/************************************************************/
(1) void ucosTask(void *pdata) {
    (void)pdata; /* avoid the compiler warning about unused parameter */
}

(2) QF_onStartup(); /* start interrupts including the clock tick, NOTE01 */

(3) for (;;) {
    OSTimeDly(OS_TICKS_PER_SEC/10); /* sleep for 1/10 s */
    if (kbhit()) { /* poll for a new keypress */
        uint8_t key = (uint8_t)getch();
        if (key == 0x1B) { /* is this the ESC key? */
            QF_publish(Q_NEW(QEvent, TERMINATE_SIG));
        }
        else { /* other key pressed */
            Video_printNumAt(30, 13 + N_PHILO, VIDEO_FGND_YELLOW, key);
        }
    }
}

/* ... */
void OSTimeTickHook(void) {
    QF_tick();
    /* add any application-specific clock-tick processing, as needed */
}

void OSTaskIdleHook(void) {
    /* put the MCU to sleep, if desired */
}
...
```

- (1) BSP 包含一个“原始”µC/OS-II 任务，其主要职责是启动中断，在 µC/OS-II 中，这必须仅在从 QF_run() 调用 OSStart() 函数后才能发生（参见 [Labrosse 02]）。

- (2) QF_onStartup() 回调函数启动中断，在此情况下与清单 9.4(6-9) 中相同。

- (3) 与任何常规任务一样，ucosTask() 必须调用某个阻塞 RTOS 函数。在此情况下，该任务在定时延迟上阻塞。

- (4) 每次任务唤醒时，它都会轮询键盘并检查用户是否按下了 Esc 键。如果是，µC/OS-II 任务会发布静态 TERMINATE 事件。此调用展示了如何从外部第三方代码生成 QP 事件。

- (5) QF_tick() 处理是从 µC/OS-II 钩子调用的。请注意，此特定的 µC/OS-II 移植使用“保存和恢复中断状态”策略（µC/OS-II 临界区类型 3）。这意味着即使 µC/OS-II 在中断锁定的情况下调用 OSTimeTickHook()，调用 QF 服务也是安全的。

- (6) 在类似 µC/OS-II 的抢占式内核下，转换到低功耗睡眠模式不需要原子性发生（而在非抢占式“原生”内核中则必须如此）。有关在抢占式内核下空闲处理的讨论，请参阅第 8 章第 8.3.6 节。

#### 9.3.4 Linux

将 DPP 移植到 Linux 的代码位于目录 <qp>/qpc/examples \0x806\linux\gnu\dpp\. 该目录包含用于构建应用程序的 Makefile。您可以从控制台执行该应用程序，如图 9.8 所示。应用程序的实时行为取决于特权级别。如果以“超级用户”特权启动应用程序，QF 移植将使用 SCHED_FIFO 实时调度程序，并将活动对象线程的优先级设置为高（参见第 8 章第 8.4 节）。否则，应用程序将在默认的 SCHED_OTHER 调度程序下执行，对于活动对象或“计时器”任务没有明确的优先级概念。

![](img/7492738fd56bd2632c3f3134e0cf0873_505_0.png)

图 9.8: 在 Linux (Redhat 9) 上运行的 DPP 测试应用程序

清单 9.8 显示了 Linux 的 BSP。

```
Listing 9.8 BSP for the DPP application for Linux
(file <qp>/qpc/examples/80x86\\linux\\gnu\\dpp\\bsp.c)

#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"

#include <sys/select.h>

....

Q_DEFINE_THIS_FILE
/* Local objects -----------------------------------------------------------*/
static struct termios l_tsav; /* structure with saved terminal attributes */
static uint32_t l_delay; /* limit for the loop counter in busyDelay() */

/*..........................................................................*/
/*! void *idleThread(void *me) { ... the expected P-Thread signature */
static void *idleThread(void *me) {
    for (;;) {
        struct timespec timeout = { 0 }; /* timeout for select() */
        fd_set con; /* FD set representing the console */
        FD_ZERO(&con);
        FD_SET(0, &con);
        timeout.tv_usec = 8000;
        /* sleep for the full tick or until a console input arrives */
        if (0 != select(1, &con, 0, 0, &timeout)) { /* any descriptor set? */
            char ch;
            read(0, &ch, 1);
            if (ch == '\x1B') { /* ESC pressed? */
                QP_Publish(Q_NEW(QEvent, TERMINATE_SIG));
            }
        }
    }
    return (void *)0; /* return success */
}
/* BSP_init(int argc, char *argv[]) { ... */
void BSP_init(int argc, char *argv[]) {
    printf("Dining Philosophers Problem example"
          "\nQEP v" QEP_VERSION "\n",
          QEP_getVersion(),
    QF_getVersion();
    if (argc > 1) {
        l_delay = atol(argv[1]);    /* set the delay from the argument */
    }
/* .................................................................... */
/* startup callback .................................................... */
void QF_onStartup(void) {
    struct termios tio;        /* modified terminal attributes */
    pthread_attr_t attr;
    struct sched_param param;
    ...
(5)    tcgetattr(0, &l_tsav);    /* save the current terminal attributes */
(6)    tcsetattr(0, 0);        /* obtain the current terminal attributes */
    tio.c_lflag &= ~(ICANON | ECHO);    /* disable the canonical mode & echo */
    tcsetattr(0, TCSANOW, &tio);    /* set the new attributes */
/* .................................................................... */
/* SCHED_FIFO corresponds to real-time preemptive priority-based scheduler */
/* NOTE: This scheduling policy requires the superuser privileges */
/* .................................................................... */
    pthread_attr_init(&attr);
    pthread_attr_setschedpolicy(&attr, SCHED_FIFO);
    param.sched_priority = sched_get_priority_min(SCHED_FIFO);
    pthread_attr_setschedparam(&attr, &param);
    pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);
(7)    if (pthread_create(&idle, &attr, idleThread, 0) != 0) {
        /* Creating the p-thread with the SCHED_FIFO policy failed. */
        /* Most probably this application has no superuser privileges, */
        /* so we just fall back to the default SCHED_OTHER policy */
        /* and priority 0. */
        pthread_attr_setschedpolicy(&attr, SCHED_OTHER);
        param.sched_priority = 0;
        pthread_attr_setschedparam(&attr, &param);
(8)    Q_ALLEGE(pthread_create(&idle, &attr, idleThread, 0) == 0);
    }
    pthread_attr_destroy(&attr);
}
/* .................................................................... */
/* cleanup callback .................................................... */
void QF_onCleanup(void) {
    printf("^MBye Bye^M");
(9)    tcsetattr(0, TCSANOW, &l_tsav);    /* restore the saved terminal attributes */
    QS_EXIT();        /* perform the QS cleanup */
/* .................................................................... */
void BSP_displayPhilStat(uint8_t n, char const *stat) {
(10)    printf("Philosopher %2d is %s\n", (int)n, stat);
}
/*..........................................................................*/
void BSP_busyDelay(void) {
  uint32_t volatile i = l_delay;
  while (i-- > 0UL) {
  }
}
/*..........................................................................*/
void Q_onAssert(char const Q_ROM * const Q_ROM_VAR file, int line) {
  QFprintf(stderr, "Assertion failed in %s, line %d", file, line);
(11)  QF_stop();
}
```

- (1) Linux 控制台的标准配置不允许异步收集用户按键。终端模式可以更改，但退出时需要恢复。BSP 使用局部变量 l_tsav 保存终端设置。

- (2) BSP 包含一个“原始”POSIX 线程 idleThread()，其主要职责是轮询控制台以获取异步输入，并在用户按下 Esc 键时终止应用程序。

- (3) idleThread() 使用 select() POSIX 调用作为主要阻塞机制。

- (4) idleThread() 在检测到 Esc 键按下时生成并发布 TERMINATE 事件。

- (5) 启动时，终端属性被保存到静态变量 l_tsav 中。

- (6) 关闭终端的规范模式，以允许异步收集按键。

- (7) 空闲线程首先使用实时 SCHED_FIFO 调度策略和最低可能优先级创建。使用 SCHED_FIFO 策略需要“超级用户”特权，如果在没有这些特权的情况下启动应用程序，可能会失败。

- (8) 如果在 SCHED_FIFO 下创建线程失败，则在默认的 SCHED_OTHER 策略下创建线程。这次，线程必须成功创建；否则，应用程序无法继续，因此会触发断言。

- (9) 清理回调函数恢复保存的终端属性。





(10) 哲学家状态的输出实现为 `printf()` 语句（参见图 9.8）。请注意，输出仅来自 Table 主动对象的上下文。

(11) 发生断言失败时，应用程序将停止并干净地退出到 Linux。

### 9.4 调整事件队列和事件池的大小

事件队列和事件池是在事件驱动范式下工作时你需要接受的必要负担。它们是为开发的便利性和速度所付出的代价。

事件队列和事件池的主要问题是它们会消耗你宝贵的内存。为了最大限度地减少内存占用，你需要适当地调整它们的大小。在这方面，事件队列和池与执行栈并无不同——这些数据结构都以牺牲部分内存来换取编程的便利性。

在 QF 应用程序中，适当调整事件队列和事件池的大小尤为重要，因为当事件队列溢出或事件池耗尽事件时，QF 会引发断言。QF 将这两种情况都视为一流错误，其严重性与栈溢出相当。

请注意，调整事件队列和事件池大小的问题在所有基于主动对象的框架中都很常见，并非 QF 特有。例如，伴随设计自动化工具的应用程序框架也存在此问题。然而，这些工具通过使用极大的默认大小在幕后处理此问题。事实上，你应该做完全相同的事情：在开发早期创建过大的事件队列和事件池。

尽量减少事件队列、事件池和执行栈消耗的内存，就像给你的事件驱动应用程序进行热收缩包装一样。你应该在应用程序开发的后期进行此操作，因为它会抑制早期阶段所需的灵活性。请注意，处理时间、中断负载或事件生产模式的任何变化都可能使你的静态分析以及队列和池使用情况的经验测量失效。然而，这并不意味着你在设计和早期实现阶段完全不应该关心事件队列和事件池。恰恰相反，了解调整事件队列和池大小的一般规则可以帮助你通过避免不必要的事件生产突增或分解过长的 RTC 步骤来节省内存。这些技术类似于通过避免深层调用嵌套和大型自动变量来节省执行栈空间的方法。

### 9.4.1 调整事件队列大小

关于事件队列，你需要了解的一个基本事实是：只有当平均事件生产率 <P(t)> 不超过平均事件消费率 <C(t)> 时，它们才能工作。如果不满足此条件，无论事件队列做得多大，最终都会溢出且无用。这一事实并不意味着生产率 P(t) 不能偶尔超过消费率 C(t)，但这种事件生产的突增只能持续很短时间。这些突增还应在时间上足够分散，以便允许清理队列。

一些软件设计师试图通过以更具“创意”的方式使用消息队列来规避这些根本限制。例如，设计师要么在队列满时允许阻塞生产者线程，从而有效降低生产率 P(t)，要么允许消息丢失，从而有效提高消费率 C(t)。QF 将这两种技术都视为对事件队列的滥用，并简单地断言合同违反。此政策背后的基本前提是，这种对事件队列的“创意”使用破坏了事件传递保证（参见第 6 章）。

经验方法或许是确定事件队列所需容量（或任何其他缓冲区，例如执行栈）最简单、最流行的技术。该技术涉及运行系统一段时间，然后停止它以检查各种缓冲区的使用情况。QF 对事件队列的实现（QEqueue 类）专门为此目的维护 nMin 数据成员（参见第 7 章中的清单 7.24(12-14)）。你可以使用调试器或通过内存转储轻松检查这个低水位标记。

另一种技术依赖于对事件生产和事件消费的静态分析。QF 框架以相当特定的方式使用事件队列（例如，只有一个消费者线程）；因此，生产率 P(t) 和消费率 C(t) 强相关。

例如，考虑一个在抢占式优先级内核下运行的 QF 应用程序。1 再假设最高优先级的主动对象仅从其他主动对象接收事件（但不来自 ISR）。每当任何较低优先级的主动对象为最高优先级对象投递或发布事件时，内核会立即将 CPU 分配给接收者。内核进行上下文切换，因为此时接收者是准备运行的最高优先级线程。最高优先级的主动对象被唤醒并运行至完成，消耗任何投递给它的事件。因此，最高优先级的主动对象实际上不需要排队事件（其事件队列的最大深度为 1）。

当最高优先级的主动对象从 ISR 接收事件时，更多事件可以为其排队。在最常见的安排中，一个 ISR 每次激活只产生一个事件。此外，实时截止时间通常要求最高优先级的主动对象在下一个中断之前必须消耗事件。在这种情况下，对象的事件队列最多可以增长到两个事件：一个来自任务，另一个来自 ISR。

你可以将此分析递归地扩展到较低优先级的主动对象。排队事件的最大数量是较高优先级线程和 ISR 在给定截止时间内可以为主动对象生成的所有事件之和。截止时间是主动对象的最长 RTC 步骤，包括较高优先级线程和 ISR 的所有可能抢占。例如，在 DPP 应用程序中，所有 Philosopher 主动对象执行的处理量非常小（它们具有短 RTC 步骤）。如果 CPU 可以在一个时钟滴答内完成这些 RTC 步骤，则 Philosopher 队列的最大长度将为三个事件：一个来自时钟滴答 ISR，两个来自 Table 主动对象（Table 有时可以在一个 RTC 步骤中发布两个事件）。

事件队列容量静态分析的经验法则如下。

- 事件队列的大小取决于主动对象的优先级。通常，优先级越高，所需的事件队列越短。特别是，系统中最高优先级的主动对象会立即消耗其他主动对象投递的所有事件，只需要排队 ISR 投递的事件。

1 以下讨论也大致适用于带有优先级队列的前台/后台系统（参见第 7 章中的第 7.11 节）。然而，该分析通常不适用于桌面系统（例如 Linux 或 Windows），其中线程优先级的概念要模糊得多。

- 队列大小取决于最长 RTC 步骤的持续时间，包括较高优先级主动对象和 ISR 的所有潜在（最坏情况）抢占。处理越快，所需的事件队列越短。为了最大限度地减少队列大小，你应该避免非常长的 RTC 步骤。理想情况下，给定主动对象的所有 RTC 步骤完成所需的 CPU 周期数应大致相同。

- 任何相关的事件生产都可能对队列大小产生负面影响。例如，有时 ISR 或主动对象会在一个 RTC 步骤中生成多个事件实例（例如，Table 主动对象偶尔会生成两个进食许可）。如果最小队列大小对你的应用程序至关重要，你应该通过例如将事件生产分散到许多 RTC 步骤中来避免此类突增。

请记住，静态分析涉及初始瞬态之后的稳态运行。启动时，相对优先级结构和事件生产模式可能会有很大不同。通常，最安全的做法是按优先级顺序启动主动对象，从最低优先级的主动对象开始，因为它们往往具有最大的事件队列。

### 9.4.2 调整事件池大小

事件池的大小取决于你的系统可以容纳多少种不同的事件。事件的明显接收器是事件队列，因为只要事件实例在队列中等待，该实例就无法被重用。事件的另一个潜在接收器是事件生产者。典型的事件生成场景是先创建一个事件（分配一个临时变量来保存事件指针），然后填充事件参数，最终投递或发布该事件。如果执行线程在事件创建后但在投递之前被抢占，则该事件暂时无法重用。

在系统中只有一个事件池（一种事件大小）的最简单情况下，你可以通过将所有事件队列的大小加上系统中主动对象的数量来确定事件池的大小。

当你使用更多事件池时（QF 允许最多三个事件池），分析会变得更加复杂。通常，你需要像处理事件队列一样进行。对于每种事件大小，你需要确定在任何给定时间内，有多少个该大小的事件可以在事件队列中累积，以及在系统中作为临时事件存在。





#### 9.4.3 系统集成

基于QF的应用程序的一个重要方面是它们与其余嵌入式实时软件的集成，尤其是与设备驱动程序和I/O系统的集成。

通常，这种集成必须基于事件驱动范式。QF允许你从任何软件片段发布或发送事件，而不一定是从主动对象。因此，如果你编写自己的设备驱动程序或可以访问设备驱动程序源代码，你可以使用QF设施直接创建和发布或发送事件。

你应该将任何设备视为共享资源，因此将其访问限制为仅一个主动对象。这种方法最安全，因为它避免了潜在的可重入性问题。只要访问严格限制为一个主动对象，主动对象内的RTC执行就允许你使用不可重入代码。即使代码受到某种互斥机制保护（这在商业设备驱动程序中很常见），将访问限制为一个线程也能避免由主动对象相互阻塞引起的优先级反转和不确定性。

从仅一个主动对象访问设备并不一定意味着你需要为每个设备配备一个单独的主动对象。通常，你可以使用一个主动对象来封装多个设备。

### 9.5 总结

QF实时框架的内部实现大量使用了低级机制，例如临界区、互斥量和消息队列。然而，在执行主动对象的基础设施就位后，基于QF的应用程序开发可以进行得更容易、更快速。更高的生产力来自封装的主动对象，这些对象可以编程而无需传统上与多任务程序相关的麻烦低级机制。然而，作为一个整体，应用程序仍然可以充分利用多线程。

开发QP应用程序涉及定义信号和事件类、细化主动对象的状态机，以及在具体平台上部署应用程序。QP软件组件的高可移植性使你能够在与最终目标平台不同的平台上开发大部分代码。

使用主动对象编程要求程序员具有一定的自律，因为禁止共享内存和资源。许多软件开发人员的经验表明，可以在不打破这一规则的情况下编写高效的应用程序。此外，这种自律实际上有助于创建更安全、更强大、更易于测试和维护的软件产品。

你可以将事件队列和事件池视为与事件驱动编程范式固有相关的成本。这些数据结构（如执行栈）用一些内存换取编程便利性。你应该在应用程序开发初期使用过大的队列、池和栈，并仅在产品开发接近尾声时再将其缩小。你可以结合基本的经验和分析技术来最小化事件队列和事件池的大小。

在将QP应用程序与设备驱动程序和其他软件组件集成时，你应避免在主动对象之间共享任何不可重入或受互斥保护的代码。最佳策略是将对该类代码的访问本地化到一个专用主动对象中。

基于主动对象的应用程序通常比传统的阻塞任务更能抵御变更，因为主动对象永远不会阻塞，因此比阻塞任务更具响应性。此外，事件驱动系统的更高适应性植根于信号事件与对象状态的关注点分离。特别是，主动对象使用状态机而不是阻塞来表示操作模式，并使用事件传递而不是解锁来发出有趣事件的信号。

基于主动对象的计算模型已经存在足够长的时间，使程序员积累了关于如何最佳开发此类系统的丰富经验。例如，Selic及其同事的实时面向对象建模（ROOM）方法[Selic+ 94]提供了一套全面的相关开发策略、过程、技术和工具。Douglass [Douglass 99, 02, 06]介绍了独特的状态模式、安全相关问题、大量示例以及适用于实时开发的软件工艺。

# 抢占式运行至完成内核

> 简单是效率的灵魂。
> ——R. Austin Freeman（《奥西里斯之眼》）

在第6章第6.3.8节中，我提到了主动对象计算模型与一种超简单的、运行至完成（RTC）*抢占式*内核之间的完美匹配。在本章中，我将描述这样一个内核，称为QK，它是QP事件驱动平台的一部分，并与QF实时框架紧密集成。

我将首先列举选择抢占式内核的好理由和坏理由。接着介绍RTC内核。然后描述QK抢占式内核的实现及其与QF实时框架的集成方式。接下来，我将介绍QK的高级特性，例如优先级天花板互斥量、用于支持各种协处理器（例如80x87浮点协处理器）的扩展上下文切换，以及线程本地存储（例如在Newlib标准库中使用）。最后，我将描述如何将QK内核移植到各种CPU和编译器。一如既往，我将通过可实际在任何基于x86的PC上运行的可执行示例来阐述所有特性。

### 10.1 选择抢占式内核的理由

在深入QK细节之前，让我首先非常明确地说明：抢占式多任务在应用程序的设计和调试中引入了全新的复杂性维度，这还只是轻描淡写。在任务不能在每条指令处相互抢占，而只能在每个RTC步骤后才让出给另一个任务的程序中，分析和调试要简单得多。允许任务抢占会导致各种棘手的问题，所有这些问题最终都根植于任务之间的资源共享。你必须极其小心，因为资源共享可能比你想象的更具伪装性。例如，你可能在没有意识到的情况下，使用了来自标准库或其他来源的某些不可重入代码。此外，与非抢占式调度（例如“原生”协作式内核，参见第7章第7.11节）相比，抢占式多任务在栈使用量（RAM）和用于调度及上下文切换的CPU周期方面始终代价更高。

当你选择抢占式内核（例如QK或任何其他抢占式RTOS）时，我希望你出于好的理由这样做。让我先从选择抢占式内核的坏理由开始。首先，在主动对象计算模型中，你不需要抢占式内核来对问题进行分区。尽管这是在传统顺序编程模型中选择RTOS的最常见理由，但在主动对象系统中这不是一个有效的理由。主动对象已经划分了原始问题，无论底层内核或RTOS如何。

其次，你不需要抢占式内核来实现高效阻塞，因为事件驱动系统通常不会阻塞（参见第6章）。第三，由于事件驱动系统既不轮询也不阻塞，RTC步骤倾向于天然相当短。因此，你很有可能使用简单的非抢占式内核就能实现足够的任务级响应（我在第7章第7.11节中讨论了非抢占式内核的执行概况）。通常，你可以通过使用第5章中描述的“提醒器”状态模式，将长RTC步骤分解为足够短的片段，从而轻松提高原生内核的任务级响应。最后，你不需要抢占式内核来利用MCU的低功耗睡眠模式。如第7章第7.11.1节所述，协作式原生内核允许你安全地使用低功耗睡眠模式。

话虽如此，但我也必须说，对于特定类别的问题，抢占式内核可以是一个非常强大且不可或缺的工具。抢占式内核几乎独立于低优先级任务执行高优先级任务。当高优先级任务需要运行时，它会立即抢占可能正在运行的任何低优先级任务，因此低优先级处理对所有高优先级任务来说实际上是透明的。因此，抢占式优先级内核在时间域中将高优先级任务与低优先级任务解耦。这种独特能力在控制类应用中至关重要。





在第 1 章中，我提到了一个 GPS 接收器示例，其中 GPS 信号跟踪的硬实时控制循环必须与缓慢的、浮点密集型的数值运算、图形 LCD 访问及其他 I/O 并行执行。此类应用并不适合使用非抢占式内核，因为在非抢占式内核中，任务级响应是整个系统中最长的 RTC 步骤。要将所有低优先级 RTC 步骤拆分成足够短的片段以满足控制循环的严格时序约束，这在实践中根本不可行。使用非抢占式内核还会导致脆弱的设计，因为低优先级任务的任何变化都可能影响高优先级控制任务的时序。相比之下，使用抢占式内核，你可以确信高优先级处理几乎不受低优先级任务变化的影响。如果你有这样的控制应用，抢占式内核可能实际上是设计和实现系统最简单、最优雅、最稳健的方式。

> 注意
> 
> 内核类型的选择本质上是时间域耦合与资源共享之间的权衡。非抢占式内核允许任务之间共享资源，但会在时间域中耦合任务。抢占式内核在时间域中解耦任务，但对于任务间的资源共享则不够宽容。在抢占式内核下，任何允许安全共享资源的机制（例如互斥量）都会在任务之间引入一定的时间域耦合。

### 10.2 RTC 内核简介

所有事件驱动系统都在离散的 RTC 步骤中处理事件。具有讽刺意味的是，大多数传统 RTOS 迫使程序员使用结构为连续无限循环的任务来建模这些简单的一次性事件响应。这种严重的不匹配源于所有传统阻塞内核所基于的顺序编程范式（参见第 6 章第 6.2.2 节）。

尽管事件驱动的活动对象计算模型可以与传统阻塞内核协同工作（如第 6 章第 6.3 节所述），但它并未高效利用此类内核的功能。结构为无限事件循环的活动对象任务（图 6.5(B)）在循环中实际上只在一个位置、且仅在一个条件下阻塞——即当事件队列为空时。因此，使用能够在任务执行路径中任意位置阻塞的复杂机制，仅为了在一个*事先*已知的点阻塞，这显然是大材小用。

事件驱动范式要求一种不同的、更简单的、真正的事件驱动、运行至完成型内核。此类内核完全摒弃了任务的循环结构，而是使用结构为一次性、离散、运行至完成函数的任务，这很像 ISRs [Samek+ 06]。事实上，RTC 内核将中断视为“超高优先级”的任务，只是中断由中断控制器在硬件中进行优先级排序，而任务由 RTC 内核在软件中进行优先级排序（参见第 6 章图 6.9）。

一次性 RTC 任务直接对应活动对象，如第 6 章第 6.3.8 节所述。因此，在以下讨论中，我将“活动对象”和“任务”这两个术语混用。

### 10.2.1 单栈抢占式多任务

为了能够在任务代码的任何位置高效阻塞，传统实时内核为每个运行任务维护相对复杂的执行上下文——包括独立的栈空间，如第 6 章图 6.2 所示。跟踪这些上下文的细节并在它们之间切换需要大量的簿记工作和复杂的机制来实现上下文切换。相比之下，RTC 内核可以极其简单，因为它不需要管理多个栈及其所有相关的簿记工作。

通过要求所有任务运行至完成并强制执行固定优先级调度，RTC 内核可以改为使用机器的自然栈协议来管理所有上下文信息。每当任务向更高优先级任务发布事件时，RTC 内核使用常规 C 函数调用在被抢占任务的上下文之上构建更高优先级任务的上下文。每当中断抢占任务且中断向更高优先级任务发布事件时，RTC 内核使用已建立的中断堆栈帧，在其之上构建更高优先级任务的上下文，同样使用常规 C 函数调用。

这种简单的上下文管理形式是足够的，因为每个任务，就像每个 ISR 一样，都运行至完成。由于抢占任务也必须运行至完成，低优先级上下文在抢占任务（以及可能抢占它的任何更高优先级任务）完成并返回之前永远不会被需要——此时，被抢占的任务自然位于栈顶，准备恢复执行。

此时，有趣的是观察到，大多数优先级中断控制器（例如，PC 内部的 8259A、Atmel 基于 AT91 的 ARM MCU 中的 AIC、ARM Cortex-M3 中的 NVIC 以及许多其他控制器）在硬件中为中断实现了与 RTC 内核在软件中为任务实现的相同异步调度策略。特别是，任何优先级中断控制器都只允许更高优先级的中断抢占当前正在服务的中断。所有中断都必须运行至完成，不能“阻塞”。所有中断都在同一栈上嵌套。

这种密切的相似性应该有助于你理解 RTC 内核的操作，因为它基于硬件设计中广泛使用和记录的完全相同的原理（只需查阅上述任何微处理器的数据手册）。此外，这种相似性进一步加强了第 6 章图 6.9 中所示的 RTC 任务与中断之间的对称性。

### 10.2.2 非阻塞内核

简单栈管理策略的一个显而易见的后果，也是 RTC 内核最严重的限制，是 RTC 任务不能阻塞。内核不能在栈上保留高优先级任务上下文的同时恢复低优先级任务。除非高优先级任务完成，否则低优先级任务上下文根本无法在栈顶访问。当然，无法阻塞使得 RTC 内核不适合与传统顺序编程范式一起使用，后者全部关注于在任务代码的各个点阻塞并等待事件。

但是，在 RTC 步骤中间无法阻塞对于事件驱动的活动对象来说并不是真正的问题，因为它们根本不需要阻塞。换句话说，活动对象计算模型可以从 RTC 内核的简单性和出色性能中受益，同时对这种内核的限制不敏感。

### 10.2.3 同步和异步抢占

作为完全抢占式多任务内核，RTC 内核必须确保 CPU 始终执行就绪的最高优先级任务。幸运的是，只有两种场景会导致更高优先级任务就绪：

- 1. 当低优先级任务向更高优先级任务发布事件时，内核必须立即挂起低优先级任务的执行并启动更高优先级任务。这种抢占称为同步抢占，因为它与向任务事件队列发布事件同步发生。

- 2. 当中断向比被中断任务更高优先级的任务发布事件时，ISR 完成后，内核必须启动更高优先级任务的执行，而不是恢复低优先级任务。这种抢占称为*异步抢占*，因为它可以在中断未被显式锁定的任何时候异步发生。

图 10.1 说明了由低优先级任务向高优先级任务发布事件引起的同步抢占场景。

![](img/7492738fd56bd2632c3f3134e0cf0873_521_0.png)

图 10.1：RTC 内核中由高优先级任务进行的同步抢占。

- (1) 低优先级任务正在执行。
- (2) 在正常执行过程中的某个时刻，低优先级任务向高优先级任务发布或公布一个事件，从而使其准备好运行。向队列发布事件会激活 RTC 内核的调度器。
- (3) 调度器检测到高优先级任务已准备好运行，因此调用高优先级任务函数。请注意，调度器不会返回。
- (4) 高优先级任务运行，但在某个时刻，它也会向比自身优先级更低的任务发布事件。
- (5) 事件发布启动 RTC 调度器，但这次调度器没有发现比当前优先级更高的任务。调度器返回到高优先级任务。
- (6) 高优先级任务运行至完成。





- (7) 高优先级任务自然返回到步骤 2 调用的 RTC 调度器。

- (8) 调度器再次检查是否有更高优先级的任务可启动，但未找到。RTC 调度器返回到低优先级任务

- (9) 低优先级任务继续。

显然，同步抢占不仅限于单一层级。如果高优先级任务在图 10.1 的第 5 点向更高优先级任务发布或发送事件，该高优先级任务将被同步抢占，场景将在更高嵌套层级递归重复。

图 10.2 说明了由中断引起的异步抢占场景。

![](img/7492738fd56bd2632c3f3134e0cf0873_522_0.png)

图 10.2: RTC 内核中由中断和高优先级任务引起的异步抢占。

- (1) 低优先级任务正在执行，且中断已解锁。

- (2) 异步事件中断处理器。中断立即抢占任何正在执行的任务。

- (3) 中断服务例程（ISR）执行 RTC 内核特定的入口，该入口将被中断任务的优先级保存到基于栈的变量中，并将 RTC 内核的当前优先级提升到 ISR 级别（高于任何任务）。

提升当前优先级会通知 RTC 内核其正在 ISR 上下文中执行。

- (4) ISR 继续执行一些工作，其中包括向高优先级任务发布或发送事件。发布事件会激活 RTC 调度器，但调度器立即返回，因为没有任务的优先级高于当前优先级。

- (5) ISR 继续并最终执行 RTC 内核特定的退出。

- (6) RTC 内核特定的 ISR 退出向中断控制器发送中断结束（EOI¹）指令，将被中断任务保存的优先级恢复到当前优先级，并调用 RTC 调度器。

- (7) 现在 RTC 调度器检测到高优先级任务已准备就绪，因此它启用中断并调用高优先级任务。请注意，RTC 调度器不会返回。

- (8) 高优先级任务运行至完成，除非它也被中断。

- (9) 完成后，高优先级任务自然返回到调度器，该调度器现在以任务优先级别执行，因为步骤 5 向中断控制器发出的 EOI 指令降低了硬件优先级。请注意，系统优先级处于任务级别，即使中断返回尚未执行。

- (10) 原始中断执行中断返回（IRET²）指令。IRET 恢复低优先级任务的上下文，该任务一直处于异步抢占状态。请注意，中断返回与步骤 2 中的中断抢占相匹配。

- (11) 最后，低优先级任务继续并最终完成。

需要指出的是，从概念上讲，中断处理在 RTC 内核特定的中断退出（5）处结束，尽管中断堆栈帧仍留在堆栈上且 IRET 指令尚未执行。中断之所以结束，是因为向中断控制器发出了 EOI 指令。在 EOI 指令之前，中断控制器只允许优先级高于当前正在服务的中断的中断。EOI 指令之后紧接着调用 RTC 调度器，中断将被解锁，中断控制器允许所有中断级别，这正是任务级别所期望的行为。

¹ 此处对 EOI 指令的理解具有通用性，它表示一种特定的机器指令，用于停止对当前中断嵌套层级进行优先级处理。

² 此处对 IRET 指令的理解具有通用性，它表示一种特定的机器指令，用于从中断返回。

> 注意
> 
> 某些处理器架构（例如 ARM Cortex-M3）将 EOI 和 IRET 指令一起处理，这意味着 EOI 不能独立于 IRET 发出。（请注意，在本讨论中，我将 EOI 和 IRET 指令视为通用。）在这种情况下，必须合成一个额外的虚拟中断堆栈帧，因此 EOI/IRET 指令会将原始中断堆栈帧留在堆栈上。然而，此类 CPU 架构实际上很少见，大多数处理器允许在不发出 IRET 指令的情况下降低硬件中断优先级。

因此，异步抢占不仅限于单一层级。高优先级任务在中断解锁的情况下运行（图 10.2(8)），因此它也可能被中断异步抢占，包括与步骤 2 中低优先级任务相同级别的中断。如果中断向更高优先级任务发布或发送事件，该高优先级任务将被异步抢占，场景将在更高嵌套层级递归重复。

#### 10.2.4 栈利用率

随时间绘制栈利用率图，为图 10.1 和 10.2 中分别描绘的同步和异步抢占场景提供了另一种互补的视图。为了演示基本行为，我忽略了不相关的函数调用和其他无关的栈活动。

图 10.3 说明了同步抢占场景中的栈利用率。图 10.3 中使用的时间轴和标签与图 10.1 中使用的相同，以便您轻松关联这两个图表。

- (1) 最初，栈指针指向低优先级任务堆栈帧。

- (2) 在正常执行过程中的某个时刻，低优先级任务向高优先级任务发布或发送事件，该任务调用 RTC 调度器。调度器的堆栈帧被压入堆栈。

- (3) 调度器检测到高优先级任务已准备就绪，因此它调用高优先级任务。高优先级任务的堆栈帧被压入堆栈。

![](img/7492738fd56bd2632c3f3134e0cf0873_525_0.png)

图 10.3: 同步抢占场景期间的栈利用率。

- (4) 高优先级任务执行，并在某个时刻向低优先级任务发布事件。

- (5) 事件发布激活 RTC 调度器，因此另一个调度器堆栈帧被压入堆栈。调度器未找到任何准备运行的更高优先级任务，因此立即返回。

- (6) 高优先级任务运行至完成。

- (7) 高优先级任务自然返回到步骤 2 调用的 RTC 调度器，因此任务的堆栈帧被弹出堆栈。

- (8) 调度器再次检查是否有更高优先级的任务可启动，但未找到，因此 RTC 调度器返回到低优先级任务，弹出其堆栈帧。

- (9) 低优先级任务继续。

图 10.4 说明了异步抢占场景期间的栈利用率。图 10.4 中使用的时间轴和标签与图 10.2 中使用的相同，以便轻松关联这两个图表。

- (1) 最初，栈指针指向低优先级任务堆栈帧。

- (2) 异步事件中断处理器。中断立即抢占任何正在执行的任务，硬件安排将中断堆栈帧压入堆栈（锯齿箭头）。中断服务例程（ISR）开始执行，并可能将更多上下文压入堆栈（虚线向上箭头）。ISR 堆栈帧完全构建。

![](img/7492738fd56bd2632c3f3134e0cf0873_526_0.png)

图 10.4: 异步抢占场景期间的栈利用率。

- (3-5) ISR 运行至完成并执行 RTC 内核特定的退出，该退出向中断控制器发送 EOI 命令。

- (6) 调用 RTC 调度器，它将其堆栈帧压入堆栈。

- (7) 调度器检测到高优先级任务已准备就绪，因此它启用中断并调用高优先级任务。对高优先级任务函数的调用将任务的堆栈帧压入堆栈。

- (8) 高优先级任务运行至完成并返回到调度器。返回弹出任务的函数堆栈帧。

- (9) 调度器恢复并检查是否有更多高优先级任务可执行，但未找到任何任务，并返回，弹出其堆栈帧。

- (10) ISR 堆栈帧被弹出堆栈（虚线向下箭头）。接下来，硬件执行 IRET 指令，导致中断堆栈帧弹出堆栈。

- (11) 中断返回暴露出被抢占的低优先级堆栈，该堆栈现已恢复并继续运行。

如您所见，所有上下文（包括中断上下文和任务上下文）都保存在单个堆栈中。这迫使内核必须是非阻塞的。调度器永远无法访问



栈中除了最顶层的上下文之外的任何内容。因此，调度器只能在两个选项中进行选择：启动新任务或恢复栈中保存的最顶层任务上下文。

### 10.2.5 与传统抢占式内核的比较

如果您有传统抢占式内核的经验，那么使用RTC内核可能需要一些适应，并可能需要重新思考“任务”和“中断”概念的一些基本语义。

传统抢占式内核为每个运行中的任务维护独立的堆栈空间，如第6章所述。跟踪这些上下文的细节并在它们之间切换需要大量的簿记工作和复杂的机制来实现上下文切换。通常，ISR将中断上下文存储在一个任务的堆栈上，并从另一个任务的堆栈恢复上下文。将任务上下文恢复到CPU寄存器后，传统调度器总是发出IRET<sup>3</sup>指令。关键点是，中断上下文仍然保存在被抢占任务的堆栈上，因此保存的中断上下文的生存时间超过了中断处理程序的持续时间。因此，从保存中断上下文到恢复上下文来定义中断的持续时间是有问题的。

在RTC内核（如QK）下，情况也并没有太大不同。ISR将中断上下文存储在堆栈上，而这个堆栈恰好是所有任务和中断共用的。经过一些处理后，ISR向中断控制器发出EOI<sup>4</sup>指令并调用RTC调度器。如果没有更高优先级的任务准备运行，调度器会立即退出，在这种情况下，ISR从堆栈恢复上下文并执行IRET指令，以在抢占点精确返回到原始任务。否则，RTC调度器解锁中断并调用更高优先级的任务。中断上下文仍然保存在堆栈上，与传统内核一样。

这里的要点是，ISR的定义是从存储中断上下文的时间到在RTC调度器内发出EOI指令并启用中断的时间，而不一定是通过IRET指令恢复中断上下文的时间点。

<sup>3</sup> 这里的IRET指令是泛指，指导致从中断返回的指令。

<sup>4</sup> 这里的EOI指令是泛指，表示一种特定的机器指令，用于停止对当前中断嵌套级别的优先级处理。

这个定义更加精确和通用，因为在任何内核下，中断上下文都保存在某个堆栈上，并且通常的生存时间超过了中断处理的持续时间。

ISR持续时间的定义不仅仅是学术问题，还具有切实的实际影响。特别是，ISR级别的ROM监视器调试比任务级别的调试要困难得多。尽管所有上下文都嵌套在同一个堆栈上，但调试RTC任务与调试main()任务一样容易，因为中断已解锁，并且中断控制器级别的硬件中断优先级已设置为任务级别。

通过在单个堆栈中管理所有任务和中断上下文，RTC内核可以使用远少于典型阻塞式内核的RAM来运行。因为任务没有私有堆栈，所以与挂起任务相关的未使用私有堆栈空间不存在。此外，传统内核不区分同步抢占和异步抢占，并使所有抢占都看起来像更占用堆栈的异步抢占。最后，RTC内核不需要为每个任务维护任务控制块（TCB；参见第6章中的图6.2）。

由于这种简单性，RTC内核中的上下文切换（尤其是“同步抢占”）所涉及的堆栈空间和CPU开销远小于任何传统内核。但是，即使是RTC内核中的“异步抢占”通常也会使用显著更少的堆栈空间和更少的CPU周期。传统内核通常必须按严格定义的顺序，一次性将所有CPU寄存器保存到私有任务堆栈上，以便能够有序地恢复寄存器，同样也是一次性完成。相比之下，RTC内核并不真正关心寄存器存储的顺序，以及它们是一次性存储还是分段存储。唯一相关的方面是CPU状态被精确恢复到之前的状态，但这如何实现无关紧要。这意味着大多数嵌入式C编译器能够生成的基本ISR入口和出口序列通常对RTC内核是足够的，而对大多数传统内核则不足。

5 在一个专用GPS接收器应用的案例中，与运行相同事件驱动应用的传统抢占式内核相比，RTC内核使堆栈空间减少了近80% [Montgomery 06]。

C编译器处于更有利的位置，可以为特定ISR优化中断堆栈帧，只保存实际被破坏的寄存器而不保存被保留的寄存器。在这方面，RTC内核可以利用C编译器的功能，而传统内核则不能。

最后一点或许最好通过一个具体的例子来说明。所有针ARM处理器（我指的是传统ARM架构）的C编译器都遵循ARM过程调用标准（APCS），该标准规定了在C函数调用过程中必须保留哪些寄存器以及哪些寄存器可以被破坏。C编译器生成的ISR入口最初只保存可能在C函数中被破坏的寄存器，这不到所有ARM寄存器的一半。其余寄存器稍后在从ISR调用的C函数内部保存，仅当这些寄存器实际上被使用时才保存。这是一种“分段”发生的上下文保存示例，非常适合RTC内核。相比之下，传统内核在ISR入口时必须一次性保存所有ARM寄存器，如果ISR调用C函数（通常确实如此），许多寄存器会被再次保存。不用说，这种策略比RTC内核需要更多的堆栈RAM和更多的上下文切换CPU周期（可能多两倍）。

### 10.3 QK实现

QK是一个轻量级、基于优先级的RTC内核，专门设计用于为QP实时框架提供抢占式多任务能力。QK不是独立的内核，而是QP的一个附加组件，类似于第7章中描述的“原生”内核。QK作为QP事件驱动平台的组件之一提供。

在本节中，我描述了与平台无关的QK源代码，同时重点介绍了基本内核功能，例如跟踪任务和中断、调度以及上下文切换。

### 10.3.1 QK源代码组织

清单10.1显示了构成C语言QK抢占式内核的目录和文件。C++版本的结构几乎相同，只是实现文件的扩展名为.cpp。所有QP组件的一般源代码组织在第8章的8.1.3节中描述。

| 项目 | 说明 |
|---|---|
| `<qp>\qp\` | - QP/C根目录（QP/C++为`<qp>\qpcpp`） |
| `+--include\` | - QP与平台无关的头文件 |
| `++qk.h` | - QK与平台无关的接口 |
| `++...` | |
| `+--qk\` | - QK抢占式内核 |
| `++source\` | - QK与平台无关的源代码（*.c文件） |
| `++qk_pkg.h` | - 内部，QK实现的接口 |
| `++qk.c` | - QK_getVersion()和QK_active_start()的定义 |
| `++qk_sched.c` | - QK_schedule_()的定义 |
| `++qk_mutex.c` | - QK_mutexLock()/QK_mutexUnlock()的定义 |
| `++qk_ext.c` | - QK_scheduleExt_()的定义 |
| `+--lint\` | - QK的lint选项 |
| `++opt_qk.lint` | - 用于对QK进行lint的PC-lint选项 |
| `+--ports\` | - 特定于平台的QP移植 |
| `++80x86\` | - 移植到80x86处理器 |
| `++qk\` | - 移植到QK抢占式内核 |
| `++tcp101\` | - 使用Turbo C++ 1.01编译器的移植 |
| `++-1\` | - 使用大内存模型的移植 |
| `++dbg\` | - 调试构建 |
| `++qf.lib` | - QF库 |
| `++qep.lib` | - QEP库 |
| `++rel\` | - 发布构建 |
| `++spy\` | - 间谍构建（带软件插桩） |
| `++make.bat` | - 构建QP库的批处理脚本 |
| `++qep_port.h` | - QEP特定于平台的包含文件 |
| `++qf_port.h` | - QF特定于平台的包含文件 |
| `++qk_port.h` | - QK特定于平台的包含文件 |
| `++qs_port.h` | - QS特定于平台的包含文件 |
| `++qp_port.h` | - QP特定于平台的包含文件 |
| `++cortex-m3\` | - 移植到Cortex-M3处理器 |





```
| +-qk\                    - Ports to the QK preemptive kernel
| | +-iar\               - Ports with the IAR compiler

+-examples\              - Platform-specific QP examples
| +-80x86\               - Examples for the 80x86 processor
| | +-qk\                - Examples for the QK preemptive kernel
| | | +- ...

| +-cortex-m3\           - Examples for the Cortex-M3 processor
| | +-qk\                - Examples for the QK preemptive kernel
| | | +- ...
```

### 10.3.2 qk.h 头文件

qk.h 头文件（如清单 10.2 所示）将 QK 内核与 QF 框架集成。qk.h 的结构与第 7 章第 7.11.2 节中讨论的 vanilla 内核头文件 qvanilla.h 非常相似。QK 内核使用 QF 提供的许多相同的基本构建块。具体来说，QK 内核使用原生 QF 主动对象事件队列（参见第 7 章第 7.8.3 节）、原生 QF 内存池（参见第 7.9 节）和 QF 优先级集（参见第 7.10 节）来跟踪所有主动对象事件队列。此外，QK 设计的核心元素是当前系统范围优先级，它只是一个字节。图 10.5 显示了 QK 数据元素。

![](img/7492738fd56bd2632c3f3134e0cf0873_531_0.png)

### 清单 10.2 QK 抢占式内核接口（<qp>/qpc/include/qk.h）

```
#ifndef qk_h
#define qk_h

(1) #include "qqueue.h"        /* The QK kernel uses the native QF event queue */
(2) #include "qmpool.h"        /* The QK kernel uses the native QF memory pool */
(3) #include "qpset.h"         /* The QK kernel uses the native QF priority set */

/* public-scope objects */
(4) extern QPSet64 volatile QK_readySet_;
(5) extern uint8_t volatile QK_currPrio_;  /**< current task/interrupt priority */
(6) extern uint8_t volatile QK_intNest_;   /**< interrupt nesting level */

/*..........................................................................*/
/* QF configuration for QK */
(7) #define QF_EQUEUE_TYPE   QEQueue

#if defined(QK_TLS) || defined(QK_EXT_SAVE)
(8) #define QF_OS_OBJECT_TYPE   uint8_t
(9) #define QF_THREAD_TYPE      void*
#endif        /* QK_TLS || QK_EXT_SAVE */

/* QF active object queue implementation..................................*/
(10) #define QF_ACTIVE_EQUEUE_WAIT(me) \
    Q_ASSERT((me)->eQueue.frontEvt == (QEvent *)0)

(11) #define QACTIVE_EQUEUE_SIGNAL(me_) \
(12) QPSet64_insert(QK_readySet_, (me_)->prio) \
(13) if (QK_intNest_ == (uint8_t)0) {
(14) QK_SCHEDULE(); \
    } \
    else {(void)0}

(15) #define QACTIVE_EQUEUE_ONEMPTY(me_) \
    QPSet64_remove(QK_readySet_, (me_)->prio)

/* QK event pool operations...............................................*/
(16) #define QF_EPOOL_INIT      QFPool
(17) #define QF_EPOOL_INIT_(n_p, poolsto_, poolsize_, evtsize_) \
    QFPool_init((n_p), poolsto_, poolsize_, evtsize_)
(18) #define QF_EPOOL_GET_EVENT_SIZE(p_) \
    ((p_)->blockSize)
(19) #define QF_EPOOL_GET(p_, e_) \
    ((e_) = QEvent_(*QMPool_get((p_))))
(20) #define QF_EPOOL_PUT(p_, e_) \
    (QMPool_put((p_), (e_)))

(21) void QK_init(void);        /* QK initialization */
(22) void QK_onIdle(void);      /* QK idle callback */
(23) char const Q_ROM * Q_ROM_VAR QK_getVersion(void);
(24) typedef uint8_t QMutex; /* QK priority-ceiling mutex */
(25) QMutex QK_mutexLock(uint8_t prioCeiling);
(26) void QK_mutexUnlock(QMutex mutex);
/* QK scheduler and extended scheduler */
(27) #ifndef QK_INT_KEY_TYPE
(28) void QK_schedule(void);
(29) void QK_scheduleExt(void); /* QK extended scheduler */
(30) #define QK_SCHEDULE() QK_schedule()
(31) #else
(32) void QK_schedule(QK_INT_KEY_TYPE intLockKey);
(33) void QK_scheduleExt(QK_INT_KEY_TYPE intLockKey); /* extended scheduler */
#define QK_SCHEDULE() QK_schedule(intLockKey_)
#endif
#endif /* qk_h */
```

- (1) QK 内核使用原生 QF 事件队列，因此需要包含 qqueue.h 头文件。
- (2) QK 内核使用原生 QF 内存池，因此需要包含 qmpool.h 头文件。
- (3) QK 内核使用原生 QF 优先级集，因此需要包含 qpset.h 头文件。
- (4) 全局变量 QK_readySet_ 是一个优先级集，用于维护所有主动对象事件队列的全局状态，如图 10.5 所示。QK_readySet_ 被声明为 volatile，因为它可以在 ISR 中异步更改。
- (5) 全局变量 QK_currPrio_ 表示当前运行任务或中断的全系统范围优先级。QK_currPrio_ 被声明为 volatile，因为它可以在 ISR 中异步更改。
- (6) 全局变量 QK_intNest_ 表示全系统范围中断嵌套级别。QK_intNest_ 被声明为 volatile，因为它可以在 ISR 中异步更改。
- (7) QK 内核使用 QEQueue 作为主动对象的事件队列（另见清单 7.7(8)）。
- (8) 在 QK 中，QActive 数据成员 osObject 用作表示线程各种属性的标志位掩码。例如，osObject 位图的一位可能包含线程是否使用特定协处理器的信息。（参见第 10.4.3 节。）
- (9) 在 QK 中，QActive 数据成员 thread 用于指向该线程的线程本地存储。（参见第 10.4.2 节。）
- (10) QK 内核从不阻塞。QK 调度器仅在确定事件队列包含至少一个事件时才调用 QActive_get_()（参见清单 10.4(22)）。由于在这种类型的内核中这是确定的，QACTIVE_EQUEUE_WAIT_() 宏（参见第 7 章清单 7.24(2)）断言事件队列确实不为空。
- (11) 宏 QACTIVE_EQUEUE_SIGNAL() 在向空队列发布事件时从 QActive_postFIFO() 或 QActive_postLIFO() 调用（参见第 7 章清单 7.25(5)）。请注意，该宏在临界区内调用。（此外，因为我确切知道宏的使用上下文，所以不费心将宏主体包裹在 do { ... } while(0) 循环中。）
- (12) 主动对象变为可运行状态，因此其优先级被插入就绪集 QK_readySet_。
- (13) 此 if 语句测试 QK 中断嵌套级别，因为如果事件发布发生在任务级别，则必须调用 QK 调度器来处理潜在的同步抢占（参见第 10.2.3 节）。调度器不会从中断调用，因为任务肯定不能抢占中断。
- (14) QK 调度器通过宏 QK_SCHEDULE() 调用，该宏定义在第 (30) 行或 (33) 行，具体取决于所使用的中断锁定策略。

| 注意 |
| --- |
| QK 调度器始终从临界区调用，即中断被锁定。调度器可能在内部解锁中断，但始终在中断锁定的状态下返回。 |

- (15) 当队列即将变为空时，宏 QACTIVE_EQUEUE_ONEMPTY() 从 QActive_get_() 调用（参见第 7 章清单 7.24(12)）。这正是需要从就绪集 QK_readySet_ 中移除主动对象优先级的时候，因为该主动对象不再可运行。请注意，QACTIVE_EQUEUE_ONEMPTY() 从临界区调用。
- (16-20) QK 内核使用 QMPool 作为 QF 事件池。平台抽象层（PAL）宏已设置为访问 QMPool 操作（参见第 7 章第 7.9 节）。
- (21) QK 内核初始化从 QF_init() 调用。QK_init() 执行 CPU 特定初始化，并在 QK 移植级别定义。
- (22) QK 空闲循环调用 QK_onIdle() 回调，以便应用程序有机会自定义空闲处理。

**注意**

QK_onIdle() 回调与协作式 vanilla 内核使用的 QF_onIdle() 回调截然不同，因为抢占式内核处理空闲处理的方式与非抢占式内核不同。具体来说，QK_onIdle() 回调始终在中断解锁的情况下调用，不需要解锁中断。

- (23) QK_getVersion() 函数允许您获取 QK 内核的当前版本，形式为常量字符串 "x.y.zz"，其中 x 是一位主版本号（例如，3），y 是一位次版本号（例如，5），zz 是两位发布号（例如，00）。
- (24) 此 typedef 为优先级天花板互斥量定义 QMutex 类型。我将在第 10.4.1 节中描述 QK 互斥量实现。
- (25,26) 函数 QK_mutexLock() 和 QK_mutexUnlock() 分别执行互斥量锁定和解锁。同样，我将在第 10.4.1 节中描述它们。

与其他任何实时内核一样，QK 内核使用最简单、最高效的方式来保护代码关键部分免受干扰，即在进入临界区时锁定中断，并在退出时再次解锁中断。QK 使用与 QF 实时框架相同的临界区机制，事实上，QK 在文件 qk_port.h 中为 QF 定义了临界区机制。（有关 QF 临界区策略和宏的描述，请参见第 7 章第 7.3 节。）

- (27) 如我在步骤 13 中所述，QK 调度器始终从临界区调用，但可能需要在内部解锁中断。因此，签名



QK 调度器函数的行为取决于所使用的中断锁定策略，该策略由 QF_INT_KEY_TYPE 决定，如第 7 章第 7.3 节所述。

- (28) 当未定义 QF_INT_KEY_TYPE 时，使用简单的“无条件中断锁定和解锁”策略，在这种情况下，QK 调度器 QK_schedule_() 不带参数。

- (29) 同样，扩展 QK 调度器 QK_scheduleExt_() 不带参数。我将在即将到来的第 10.4.3 节中讨论扩展 QK 调度器。

- (30,33) 宏 QK_SCHEDULE_() 调用 QK 调度器，隐藏所使用的实际中断策略。

- (31) 当定义了 QF_INT_KEY_TYPE 时，使用“保存和恢复中断状态”策略，在这种情况下，QK 调度器 QK_schedule_() 将中断状态键作为参数。

- (32) 同样，扩展 QK 调度器 QK_scheduleExt_() 将相同的中断状态键作为参数。我将在即将到来的第 10.4.3 节中讨论扩展 QK 调度器。

#### 10.3.3 中断处理

中断处理始终特定于您的特定应用程序，因此显然无法以平台无关的方式进行通用编程。但是，处理中断对于理解 QK 内核的工作原理至关重要，因此我在此从一般术语进行解释。

在任何抢占式内核（不仅限于 QK）下，关于中断处理您需要了解的最重要一点是，内核必须被告知进入和退出中断。具体来说，每个中断在退出时都必须调用 QK 调度器，以便内核有机会处理异步抢占，如第 10.2.3 节所述。

与大多数传统抢占式内核不同，QK 通常可以使用 C 编译器合成的中断服务例程，大多数嵌入式 C 交叉编译器都支持此功能。清单 10.3 显示了 ISR 的伪代码；图 10.6 显示了执行此代码的时间线。

### 清单 10.3 QK 中的 ISR；粗体表示 QK 特定的中断入口和退出

```
(1) void interrupt YourISR(void) { /* typically entered with interrupts locked*/
(2) Clear the interrupt source, if necessary
(3) ++QK_intNest_; /* account for one more interrupt nesting level */
(4) Unlock interrupts (depending on the interrupt policy used)
(5) Execute ISR body, including calling QF services, such as:
    Q_NEW(), QActive_postFIFO(), QActive_postLIFO(), QActive_publish(), or QF_tick()
(6) Lock interrupts, if they were unlocked in step (4)
(7) Send the EOI instruction to the interrupt controller
(8) --QK_intNest_; /* account for one less interrupt nesting level */
(9) if (QK_intNest_ == (uint8_t)0) { /* coming back to the task level? */
(10) QK_schedule_(); /* handle potential asynchronous preemption */
    }
```

- (1) ISR 通常必须使用特殊的扩展关键字定义（例如本例中的“interrupt”）。通常，进入 ISR 时中断被锁定，但某些处理器架构（例如 ARM Cortex-M3）不会锁定中断。（请查看设备的数据手册。）

- (2) 如果需要清除中断源，最好立即执行。

- (3) 您需要告知 QK 正在服务 ISR，以便 QK 不会尝试在 ISR 级别处理抢占。您通过递增全局中断嵌套级别 QK_intNest_ 来通知内核。这必须在临界区中完成，因此如果您的处理器在进入 ISR 时不会自动锁定中断（参见行 (1)），则需要在递增嵌套级别之前显式锁定中断。

- (4) 取决于所使用的中断锁定策略（参见第 7 章第 7.3 节）以及是否存在中断控制器，您可能需要在此点解锁中断。

| 注意 |
| --- |
| 步骤 3 和 4 构成 QK 特定的中断入口，您可以将它们封装在宏 QK_ISR_ENTRY() 中，如第 10.5 节所示。 |

- (5) 执行 ISR 主体，包括调用指示的 QF 服务。请注意，所有这些服务在内部都使用临界区。因此，如果您的中断锁定策略不支持临界区嵌套，则必须确保中断未被锁定。

- (6) 如果在行 (4) 中解锁了中断，则需要锁定中断，因为以下代码必须原子执行。

- (7) 您需要向中断控制器发送 EOI 指令，以通知硬件停止对该中断级别进行优先级排序。

- (8) 中断嵌套级别 QK_intNest_ 递减，以考虑退出中断。

- (9) 如果中断嵌套级别表明中断返回到任务级别，而不是另一个中断 …

- (10) 调用 QK 调度器来处理潜在的异步抢占。请注意，调度器在中断锁定的情况下被调用。

注意

步骤 6–10 构成 QK 特定的中断退出，您可以将它们封装在宏 QK_ISR_EXIT() 中，如第 10.5 节所示。

![](img/7492738fd56bd2632c3f3134e0cf0873_538_0.png)

图 10.6：在 QK 中服务中断和异步抢占的时间线。黑色矩形表示在中断锁定的情况下执行的代码。

图 10.6 显示了在 QK 抢占式内核下中断服务和异步抢占的时间线。我想强调两个有趣的点。首先，QK 内核下的中断响应与任何其他抢占式内核一样快，并且主要由系统中最长的临界区以及硬件将中断上下文保存到堆栈所需的时间所主导。其次，高优先级任务的任务级响应通常比任何传统抢占式内核都 *快*，因为中断上下文不需要完全从堆栈恢复，并且不需要执行中断返回来启动高优先级任务。在 RTC 内核中，所有这些都由一个函数调用替代，这通常比从堆栈恢复整个寄存器集并执行 IRET 指令要快得多。

#### 10.3.4 qk_sched.c 源文件（QK 调度器）

源文件 qk_sched.c 实现了 QK 调度器，它是 QK 内核最重要的部分。如第 10.2.3 节所述，QK 调度器在两个连接点被调用：（1）当事件发布到活动对象的事件队列时（同步抢占），以及（2）在 ISR 处理结束时（异步抢占）。在 qk.h 头文件（清单 10.2(14)）中，您了解了 QK 调度器如何被调用以处理同步抢占。在上一节中，您还了解了调度器如何从中断上下文中被调用以处理异步抢占。在此，我描述 QK 调度器本身。

QK 调度器只是一个常规 C 函数 QK_schedule_()，其工作是高效地找到准备运行的最高优先级活动对象并执行它，只要其优先级高于当前服务的 QK 优先级。为了完成这项工作，QK 调度器依赖于两个数据元素：准备运行的任务集合 QK_readySet_（清单 10.2(4））和当前服务的优先级 QK_currPrio_（清单 10.2(5)）。

图 10.5 显示了 QK 数据元素与 QF 活动对象之间的关系。变量 QK_currPrio_ 是 uint8_t 类型的整数，保存当前服务的优先级值。QK 就绪集 QK_readySet_ 是 QPSet64 类型（参见第 7 章第 7.10 节），能够表示最多 64 个元素，编号为 1 到 64。如图 10.5 所示，QK_readySet_ 优先级集中的每个位代表一个 QK 活动对象。如果优先级 n 的活动对象的事件队列不为空，则 QK_readySet_ 中的位号 n 为 1。

相反，如果优先级 m 的活动对象的事件队列为空或未使用优先级 m，则 QK_readySet_ 中的位号 m 为 0。变量 QK_currPrio_ 和 QK_readySet_ 始终在临界区中访问，以防止数据损坏。

清单 10.4 显示了 QK_schedule_() 函数的完整实现。

```
Listing 10.4 QK scheduler implementation
(<qp>\qp\qk\source\qk_sched.c)

(1) #include "qk_pkg.h"
    ------------------------------------------------------------ /
(2) QPSet64 volatile QK_readySet_    /* start with the QK scheduler locked */
(3) uint8_t volatile QK_currPrio_ = (uint8_t)(QF_MAX_ACTIVE + 1);
(4) uint8_t volatile QK_intNest_    /* start with nesting level of 0 */
    /**********************************************************************
     * NOTE: the QK scheduler is entered and exited with interrupts LOCKED *
     ************************************************************************/
(5) #ifdef QF_INT_KEY_TYPE
(6) void QK_schedule_(void) {
(7) #endif
    uint8_t p;
(8) Q_REQUIRE(QK_intNest_ == (uint8_t)0);    /* the QK scheduler must be called at task level only */
(9) if (QPSet64_notEmpty(QK_readySet_)) {
    /* determine the priority of the highest priority task ready to run */
(10) QPSet64_findMax(QK_readySet_, p);
(11) if (p > QK_currPrio_) {    /* do we have a preemption? */
(12) uint8_t pin = QK_currPrio_;    /* save the initial priority */
    QActive *a;
(13) #ifdef QF_TLS    /* thread-local storage used? */
(14) uint8_t pprev = pin;
    #endif
(15) do {
(16) QEvent const *e;
    a = QF_active_[p];    /* obtain the pointer to the AO */
(17) QK_currPrio_ = p;    /* this becomes the current task priority */
    #ifdef QF_TLS    /* thread-local storage used? */
(18) if (p != pprev) {    /* are we changing threads? */
```



(19) QK_TLS(a); /* switch new thread-local storage */
(20) pprev = p;
     )
#endif
(21) QK_INT_UNLOCK(); /* unlock the interrupts */
(22) a = QK_Active_get(a); /* get the next event for this AO */
(23) QK_ACTIVE_DISPATCH((a->super, e)); /* dispatch to the AO */
(24) QK_QE(e); /* garbage collect the event, if necessary */
(25) QK_INT_UNLOCK();
(26) if (QSentry6_notEmpty(QK_readySet_)) { /* determine the highest-priority AO ready to run */
(27) QSentry6_findMax(QK_readySet_, p);
     }
     else {
(28) p = (uint8_t)0;
(29) } while (p > pin); /* is the new priority higher than initial? */
(30) QK_currPrio_ = pin; /* restore the initial priority */
#endif QK_TLS
(31) if (pin != (uint8_t)0) { /* thread-local storage used? */
(32) a = QK_activeJpin; /* no extended context for idle loop */
(33) QK_TLS(a); /* restore the original TLS */
#endif
(34) }

- (1) 与每个QK源文件一样，qk_sched.c文件包含更广泛的"包作用域"QK接口qk_pkg.h，位于<qp>\qpc\qk\source\。qk_pkg.h头文件包含平台特定的QK端口头文件qk_port.h，但此外还定义了一些仅在QK内部共享的内部宏和对象。

- (2) 全局变量QK_readySet_是一个优先级集合，用于维护所有活动对象事件队列的全局状态，如图10.5所示。

- (3) 全局变量QK_currPrio_表示当前运行任务或中断的全系统范围优先级。

- (4) 全局变量QK_intNest_表示全系统范围的中断嵌套级别。

- (5) QK调度器总是在中断被锁定的情况下调用，但可能需要在内部解锁中断。因此，QK调度器函数的签名取决于所使用的中断锁定策略，该策略由QF_INT_KEY_TYPE确定，如第7章第7.3节所述。

- (6) 当未定义QF_INT_KEY_TYPE时，使用简单的“无条件中断锁定和解锁”策略，在这种情况下，QK调度器QK_schedule_()不带参数。

- (7) 当定义了QF_INT_KEY_TYPE时，使用“保存和恢复中断状态”策略，在这种情况下，QK调度器QK_schedule_()将中断状态键作为参数。

- (8) QK调度器只应在任务级别调用。

- (9) 如果就绪集QK_readySet_不为空，QK内核有一些事件需要处理。

- (10) 优先级集合能快速发现最高优先级的非空事件队列，如我在第7章第7.10节中所述。

- (11) QK调度器只有在新优先级高于当前执行任务的优先级时，才能抢占当前运行的任务。

| NOTE |
| --- |
| QK调度器是一个间接递归函数。调度器调用任务函数，这些函数可能向其他任务发布事件，而这些任务又会调用调度器。但是，这种递归只能在任务优先级持续增加的情况下继续。向较低或相同优先级的任务（发布给自身）发布事件会因第(11)行的`if`语句而停止递归。 |

- (12) 为了处理抢占，QK调度器需要提高当前优先级。但是，在此之前，当前QK优先级被保存到栈变量pin中。

- (13) 如果定义了宏QK_TLS，QK内核管理线程本地存储（TLS）。我将在即将到来的第10.4.2节中讨论QK中的TLS管理。

- (14) 对于TLS，变量pprev保存之前的任务优先级，以帮助QK确定何时发生任务切换。

- (15) 只要QK调度器发现优先级高于初始优先级pin的可运行任务，do循环就会继续。

- (16) 活动对象指针'a'通过QF内部维护的QF_active_[]优先级到活动对象查找表解析。

- (17) 当前QK优先级被提升到即将启动的最高优先级任务的级别。

- (18) 如果启用了TLS管理，调度器会检查任务切换是否即将发生。

- (19) 如果是，QK_TLS()宏将TLS更改为新任务。

- (20) 此外，pprev变量被更新，以便QK可以发现下一次任务切换何时发生。

- (21) 中断被解锁以运行RTC任务。

- (22-24) 这些是活动对象线程的三个步骤（参见第7章的清单7.8）。

| NOTE |
| :--- |
| 步骤22-24代表QK中一次性RTC任务的主体。请注意，RTC任务在中断解锁的情况下执行。 |

- (25) 中断被锁定，以便调度器可以再次检查准备运行的最高优先级活动对象。刚刚执行的RTC步骤期间，QK就绪集的状态可能已发生变化。

- (26) 如果就绪集QK_readySet_不为空，QK内核仍有一些事件需要处理。

- (27) 优先级集合根据可能已更改的QK_readySet_快速发现新的最高优先级非空事件队列。

- (28) 如果QK_readySet_被发现为空，QK内核无事可做。变量p被设置为零，以在下一步中终止do-while循环。

- (29) 只要QK调度器仍然发现优先级高于初始优先级pin的可运行任务，while条件就会循环回到步骤(13)。

- (30) 循环终止后，当前QK优先级必须返回到初始级别。

- (31) 只有在任务被抢占时才需要恢复TLS。优先级'pin'为零对应QK空闲循环。我假设空闲循环不使用TLS。

- (32) 被抢占的活动对象的指针通过QF_active[]优先级到活动对象查找解析。

- (33) QK_TLS()宏恢复原始被抢占任务的TLS。

- (34) QK调度器总是在中断被锁定的情况下返回。

#### 10.3.5 qk.c源文件（QK启动和空闲循环）

如清单10.5所示，qk.c源文件定义了QK初始化、清理、启动和空闲循环。

```
Listing 10.5 QK startup and idle loop (<qc>\qpc\qk\source\qk.c)
(1) #include "qk_pkg.h"
    #include "qassert.h"
    Q_DEFINE_THIS_MODULE(qk)
    /*..........................................................................*/
    void QF_init(void) {
    /* nothing to do for the QK preemptive kernel */ */
(2) /* might be defined in assembly */ */
    /*..........................................................................*/
    void QF_onStartup(void) {
    QF_onCleanup(); /* cleanup callback */
    /* nothing else to do for the QK preemptive kernel */ */
    /*..........................................................................*/
    void QF_run(void) {
    QF_INT_LOCK_KEY_
(4) QK_INT_LOCK();
(5) QK_currPrio_ = (uint8_t)0; /* set the priority for the QK idle loop */
(6) QK_Schedule(); /* process all events produced so far */ QF_INT_UNLOCK();
(7) QF_onStartup(); /* startup callback */
(8) for (;;) { /* the QK idle loop */
(9) QK_onIdle();
}
/**********************************************************************
*                                                                       *
(10) void QActive_start(QActive * me, uint8_t prio,
                        QEvent const * qSto[], uint32_t qLen,
(11)                         void * tsa,
(12)                         uint32_t tsa_flags,
{
    Q_REQUIRE(((uint8_t)0 < prio) && (prio < (uint8_t)QF_MAX_ACTIVE));

(13)    QQueue_init((void *)eQueue, qSto, (QEQueueCtr)qLen);
(14)    me->prio = prio;
(15)    QF_add_(me);    /* make QF aware of this active object */

#if defined(QK_TLS) || defined(QK_EXT_SAVE)
(16)    me->osObject = (uint8_t)flags;    /* osObject contains the thread flags */
(17)    me->thread = tls;    /* contains the pointer to the thread-local storage */
#else
    Q_ASSERT((tls == (void *)0) && (flags == (uint32_t)0));
#endif

(18)    QF_ACTIVE_INIT_(me->super, ie);    /* execute initial transition */
/**********************************************************************
*                                                                       *
void QActive_stop(QActive * me) {
    QF_remove_(me);    /* remove this active object from the QF */
}
```

- (1) 与每个QK源文件一样，qk.c文件包含更广泛的"包作用域"QK接口qk_pkg.h，位于<qp>\qpc\qk\source\。qk_pkg.h头文件包含平台特定的QK端口头文件qk_port.h，但此外还定义了一些仅在QK内部共享的内部宏和对象。

- (2) 函数QF_init()初始化QF框架和底层内核。对于QK内核，此函数无事可做，除了调用QK_init()函数以给QK内核一个初始化的机会。QK_init()在QK端口中定义。

- (3) 函数QF_stop()停止QF框架的执行。对于QK内核，此函数无事可做，除了调用QF_onCleanup()回调函数，以给应用程序一个清理并退出到底层操作系统的机会（例如，考虑QK



运行在DOS之上的内核）。所有QF回调函数在第8章第8.1.8节中汇总。

- (4) 应用程序从main()调用函数QF_run()以将控制权移交给框架。该函数实现QK内核的启动和空闲循环。

- (5) 当前QK优先级从初始值QF_MAX_ACTIVE+1（参见清单10.4(3)）降至零，这对应于QK空闲循环的优先级。

> **注意**
> QF_MAX_ACTIVE+1的QK当前优先级值实际上锁定了QK调度器，因此在事件发布或退出中断服务例程时甚至不会调用调度器。

- (6) 降低优先级后，调用调度器来处理在活动对象初始化期间可能已发布的所有事件。请注意，调度器在中断锁定的情况下被调用。

- (7) QF_onStartup()回调函数配置并启动中断。该函数通常在应用程序级别（在BSP中）实现。所有QF回调函数在第8章第8.1.8节中汇总。

- (8) 这是QK内核的空闲循环。

> **注意**
> 当没有中断在运行且所有事件队列都为空时，QK内核无事可做。内核随后执行空闲循环。空闲循环是QK中唯一结构为无限循环的“任务”。与空闲循环关联的QK优先级为零，是系统中的绝对最低优先级别，RTC任务无法访问。QK中的任务优先级从1开始。

- (9) 空闲循环持续调用QK_onIdle()回调函数，以便给应用程序一个机会将CPU置于低功耗睡眠模式或执行其他处理（例如，软件跟踪输出，参见第11章）。QK_onIdle()函数通常在应用程序级别（在BSP中）实现。

> **注意**
>
> 作为抢占式内核，QK处理空闲处理的方式与非抢占式普通内核不同。具体来说，QK_onIdle()回调始终在中断解锁的情况下被调用，不需要解锁中断（与QF_onIdle()回调相反）。此外，在QK_onIdle()内部转换到低功耗睡眠模式不需要在中断锁定的情况下进行。这种转换是安全的，不会导致任何竞争条件，因为只要有事件可供处理，抢占式内核就永远不会将上下文切换回空闲循环。

- (10) QActive_start()函数初始化事件队列并启动活动对象QK任务。

- (11) 对于常规内核，QActive_start()的第五和第六参数表示私有堆栈内存及其大小。QK内核不需要每个任务的堆栈。相反，QActive_start()的第五参数用作指向QK任务的线程本地存储（TLS）的指针。

- (12) 第六参数用作表示任务属性的标志位掩码，例如任务是否使用协处理器。我将在即将到来的第10.4.3节中讨论QK中的通用协处理器上下文切换。

- (13) QK内核使用原生QF事件队列QEQueue，需要使用函数QEQueue_init()进行初始化。

- (14) 活动对象的QF优先级在活动对象内部设置。

- (15) 活动对象被添加到QF框架中。

- (16) 任务标志存储在osObject数据成员中。我将在即将到来的第10.4.3节中展示使用任务标志的示例。

- (17) 此任务的TLS指针存储在thread数据成员中。

- (18) 活动对象的内部状态机被初始化。

### 10.4 高级QK功能

尽管简单，QK内核支持相当高级的功能，这些功能仅在更复杂的实时内核中才能找到。在本节中，我将介绍对优先级反转具有鲁棒性的互斥、对线程安全库有用的线程本地存储，以及支持各种协处理器的扩展上下文切换。如果您碰巧知道其他内核如何实现这些功能，我希望您能欣赏QK实现的简单优雅。

> **注意**
>
> 本节介绍的所有高级QK功能仅在您必须在多个QK任务（活动对象）之间共享资源时才需要。如果您使用严格封装（如第9章所建议）并且在活动对象之间从不共享内存、非可重入库或协处理器，则不需要使用这些高级功能中的任何一项。

### 10.4.1 优先级天花板互斥

QK是抢占式内核，与所有此类内核一样，您必须非常小心QK任务之间的任何资源共享。理想情况下，QF活动对象（即QK任务）应仅通过事件进行通信，否则不应共享任何资源，这一点我一直主张（参见第9章）。这种理想情况使您可以编程所有活动对象，而无需担心保护共享资源的互斥机制。

然而，以增加活动对象之间的耦合为代价，您可以选择共享选定的资源。如果您选择这条路，您就需要自己负责对这些资源（共享内存或设备）的访问进行互锁。

您可用来保证对资源互斥访问的一种强大方法是使用QF宏QF_INT_LOCK()和QF_INT_UNLOCK()实现的临界区机制，如第7章第7.3节所述。对于非常短的访问，这可能是最有效的同步机制。

然而，您也可以使用QK中可用的一种侵入性更小的机制。QK支持优先级天花板互斥，以防止在访问共享资源时发生任务级抢占。优先级天花板互斥对优先级反转具有免疫力[Kalinsky 05]，但比中断锁定更具选择性，因为优先级高于优先级天花板的所有任务（和中断）照常运行。清单10.6展示了使用QK互斥体保护共享资源的示例。

```
Listing 10.6 Protecting a shared resource with a QK priority-ceiling mutex

void your_function(arguments) {
    QMutex mutex;
    ...
    mutex = QK_mutexLock(PRIO_CEILING);
    You can safely access the shared resource here
    QK_mutexUnlock(mutex);
    . . .
}
```

- (1) 您需要提供一个QMutex类型的临时互斥变量（它只是一个字节）。

- (2) 您通过调用QK_mutexLock()来锁定互斥体。该函数需要优先级天花板参数，您将其选择为可能使用您要保护的共享资源的最高优先级任务的优先级。通常，此优先级在编译时已知，因为所有QK任务通常在系统启动时被静态分配固定优先级。

- (3) 您访问共享资源。

- (4) 您通过调用QK_mutexUnlock()来解锁互斥体。

如您所见，互斥变量仅临时使用，并且您在应用程序中可以使用的互斥体数量没有限制。原则上，互斥锁甚至可以嵌套，因此清单10.6(3)中的代码可以使用另一个优先级天花板互斥体。请注意，我仅将其作为一种理论可能性来提及，不一定是良好或推荐的设计。

在解释QK如何保护资源以及为什么它是非阻塞机制之前，我只是在清单10.7中展示其实现方式。

```
Listing 10.7 QK mutex (<qpp>\qpc\qk\source\qk_mutex.c)

QMutex QK_mutexLock(uint8_t prioCeiling) {
    uint8_t mutex;
    QK_INT_LOCK_KEY_;
    QK_INT_LOCK(());
    (1)    mutex = QK_currPrio_;    /* the original QK priority to return */
    (2)    if (QK_currPrio_ < prioCeiling) {
    (3)        QK_currPrio_ = prioCeiling;          /* raise the QK priority */
             }
    (4)    QK_INT_UNLOCK_();
             return mutex;
             /*..........................................................................*/
             void QK_mutexUnlock(QKMutex *mutex) {
             QK_INT_LOCK_KEY_
             QK_INT_LOCK_();
    (5)        if (QK_currPrio_ > mutex) {
    (6)        QK_currPrio_ = mutex;          /* restore the saved priority */
    (7)        QK_SCHEDULE_();
             }
             QK_INT_UNLOCK_();
             }
```

- (1) 在临界区内，当前QK优先级被保存在临时变量mutex中，以便从QK_mutexLock()返回。

- (2) 如果作为函数参数提供的优先级天花板超过当前QK优先级……

- (3) 当前QK优先级被提升到优先级天花板。

- (4) 原始QK优先级被返回给调用者。

- (5) 在临界区内，当前QK优先级与mutex参数进行比较。

- (6) 如果当前优先级超过mutex，则当前QK优先级被降低到mutex的级别。

- (7) 降低当前QK优先级可能会“暴露”某些优先级高于降低后的QK_currPrio_级别的就绪任务。调用QK调度器来处理这些潜在的同步抢占。请注意，调度器在中断锁定的情况下被调用。

如您所见，锁定互斥体归结为将当前QK优先级提升到优先级天花板级别。请回顾，QK调度器只能启动优先级高于调度器进入时的初始优先级的任务（清单10.4(11)）。这意味着，暂时提高当前QK优先级可以防止所有优先级低于或等于



优先级天花板。这正是优先级天花板互斥量应当为保护你的资源所做的事情。

请注意，QK 互斥量是一种非阻塞机制。如果需要保护共享资源的任务正在运行，这意味着所有更高优先级的任务都没有事件可处理。因此，仅仅阻止可能访问该资源的更高优先级任务启动，就足以保证对资源的互斥访问。当然，你不必担心任何可能被抢占的较低优先级任务，因为它们在当前任务运行完成之前永远不会恢复。

#### 10.4.2 线程本地存储

线程本地存储（TLS）是一种变量分配机制，使得每个现存线程都有一个变量实例。TLS 可能有用的典型示例是面向嵌入式设备的流行 Newlib 标准 C 运行时库。Newlib 的设施是可重入的，但只有在正确集成到多线程环境中时才可重入（Gallif01）。由于 QK 是一个抢占式内核，必须小心保持 Newlib 的可重入特性。

例如，考虑 ANSI C 标准中指定的 errno 设施。当库中发生错误时，运行时库会设置 errno。一旦设置，errno 的值会一直保留，直到应用程序清除它，这简化了库的错误通知，但当多个线程同时使用该库时，可能会产生可重入性问题。如果 errno 只是一个所有线程共享的单个全局变量，那么任何线程都无法知道是谁产生了错误。

Newlib 通过将 errno 重新定义为一个（间接）引用名为 _impure_ptr 的全局指针的宏来解决这个问题（参见图 10.7）。Newlib 的 _impure_ptr 指向类型为 struct _reent 的结构。该结构包含 ANSI 指定的传统 errno 值，但还包含许多其他元素，包括信号处理程序指针以及标准输入、输出和错误流的文件句柄。

Newlib 设计的核心思想是，应用程序中的每个线程都有自己的 _reent 结构副本（在图 10.7 中显示为 TLS），并且 _impure_ptr 指针在上下文切换期间被切换，以始终指向

![](img/7492738fd56bd2632c3f3134e0cf0873_552_0.png)

图 10.7: 由内核切换的线程本地存储（TLS）指针。

当前活动线程的 _reent 结构。显然，要执行 _impure_ptr 的切换，你需要内核的帮助。

QK 通过提供上下文切换钩子 QK_TLS() 来支持 TLS 概念，每当处理不同任务优先级时都会调用它（参见清单 10.4 (19,33)）。宏 QK_TLS() 从内核接收指向当前活动对象的指针。qk_port.h 中的以下代码片段定义了宏 QK_TLS()，用于在上下文切换期间重新分配 Newlib 的 _impure_ptr：

```
#define QK_TLS(act_) (_impure_ptr = (struct _reent *) (act_)->thread)
```

尽管 QK_TLS() 宏会自动切换 _impure_ptr，但你有责任在每个活动对象中分配 _reent 结构。你还需要在启动时告诉 QK 每个活动对象的 TLS 位置，方法是将 TLS 指针作为 QActive_start() 函数的第五个参数传递（参见清单 10.5(17)）。

> **注意**
> QK 中当前的 TLS 实现假设线程本地存储既不在 ISR 中访问，也不在空闲循环中访问（在 QK_onIdle() 回调函数内）。

QK 中的 TLS 支持是通用的，允许你处理任意数量的像 Newlib 这样的库。在即将到来的第 10.6 节中，我将为 QK 提供哲学家就餐应用程序示例，该示例演示了两个假设可重入库的两个“非纯指针”的切换。

#### 10.4.3 扩展上下文切换（协处理器支持）

C 编译器生成的中断上下文保存和恢复通常仅包括 CPU 核心寄存器，而不包括各种协处理器的寄存器，例如浮点协处理器、专用 DSP 引擎、专用基带处理器、视频加速器，或围绕 CPU 核心的其他专用协处理器（可能在 FPGA 中实现）。这个不断增长的复杂寄存器架构集合远远超出了核心 CPU 寄存器，如果各种协处理器被多个任务使用，这会给抢占式内核带来问题。高级抢占式内核提供的解决方案是将各种协处理器寄存器包含在上下文切换过程中，从而允许多个任务之间共享协处理器。

QK 内核以通用方式支持这种扩展上下文切换，你可以轻松地为各种协处理器和硬件加速器进行自定义。QK 的扩展上下文切换设计仔细地将额外开销降到最低，仅在必要时保存和恢复扩展上下文。基本的简化假设是，ISR 和 QK 空闲循环都不使用协处理器。因此，仅当一个任务抢占另一个任务时，才需要保留扩展上下文。此外，同步上下文切换通常不需要扩展，因为在这种情况下上下文切换只是一个简单的函数调用（参见第 10.2.3 节），不可能发生在访问协处理器的过程中。

这只剩下异步抢占真正需要扩展上下文切换。如第 10.3.3 节所述，异步抢占在 QK_ISR_EXIT() 宏中在退出中断时进行处理。清单 10.8 显示了 QK_ISR_EXIT() 宏的伪代码，该宏调用扩展调度器 QK_scheduleExt() 而不是 QK_scheduler_()，如清单 10.3(10) 所示。

#### 清单 10.8 带有扩展上下文切换的 QK_ISR_EXIT() 宏

```
#define QK_ISR_EXIT() do {
    Lock interrupts \
    Send the EOI instruction to the interrupt controller \
    --QK_intNest_;
    if (QK_intNest_ == 0) {
        QK_scheduleExt_() ;
    }
} while (0)
```

![](img/7492738fd56bd2632c3f3134e0cf0873_554_0.png)

图 10.8: 扩展上下文切换在 TLS 区域中保存和恢复协处理器寄存器。

图 10.8 显示了在扩展调度器 QK_scheduleExt_() 中实现的额外扩展上下文保存和恢复步骤。每个活动对象的扩展上下文只是添加到 TLS 区域中，该区域可通过 QActive 类的 thread 数据成员访问。

清单 10.9 显示了扩展调度器 QK_scheduleExt_()。在该清单后面的说明部分中，我只描述了与常规调度器 QK_scheduler_() 的高亮差异，我已经在清单 10.4 中解释过该调度器。

#### 清单 10.9 QK 扩展调度器实现

(<c:>\qp\c\qk\source\qk_ext.c)

```
#ifndef QF_INT_KEY_TYPE
    #define QK_scheduleEntry_(void)
#else
    #define QK_scheduleEntry_(QF_INT_KEY_TYPE intLockKey_) {
#endif
    uint8_t p;
    /* the QK scheduler must be called at task level only */
    Q_REQUIRE(QK_intNest_ == (uint8_t)0);

    if (QPSet64_notEmpty(&QK_readySet_)) {
    /* determine the priority of the highest-priority task ready to run */
    QPSet64_findMax(QK_readySet_, p);

    if (p > QK_currPrio_) { /* do we have a preemption? */
    uint8_t pin = QK_currPrio_; /* save the initial priority */
    QActive *a;
    #ifdef QF_TLS
    uint8_t tprev = pin; /* thread-local storage used? */
    #endif
    #ifndef QF_EXT_SAVE
    /* extended context-switch used? */
    if (pin != (uint8_t)0) { /* no extended context for the idle loop */
    a = QK_active_[pin]; /* the pointer to the preempted AO */
    QK_EXT_SAVE(a); /* save the extended context */
    }
    #endif

    do {
    QEvent const *e;
    a = QF_active_[p]; /* obtain the pointer to the AO */
    QK_currPrio_ = p; /* this becomes the current task priority */
    #ifdef QF_TLS
    /* thread-local storage used? */
    if (p != pprev) { /* are we changing threads? */
    QF_TLS(a); /* switch new thread-local storage */
    pprev = p;
    }
    #endif

    QK_INT_UNLOCK(); /* unlock the interrupts */
    e = QActive_get_(a); /* get the next event for this AO */
    QF_ACTIVE_DISPATCH(a, e, e); /* dispatch to the AO */
    QF_gc(e); /* garbage collect the event, if necessary */
    QK_INT_LOCK();
    /* determine the highest-priority AO ready to run */
    if (QPSet64_notEmpty(&QK_readySet_)) {
```





```
QPSet64_findMax(&QK_readySet_, p));
        }
        else {
            p = (uint8_t)0;
        }
        while (p > pin); /* is the new priority higher than initial? */
        QK_currPrio_ = pin; /* restore the initial priority */
        #if defined(QK_TLS) || defined(QK_EXT_RESTORE)
        if (pin == (uint8_t)0) { /* no extended context for the idle loop */
        #if defined(QK_TLS) /* the pointer to the preempted AO */
        /* thread-local storage used? */
        #endif /* QK_TLS */
        #if defined(QK_EXT_RESTORE) /* extended context switch used? */
        #endif /* QK_EXT_RESTORE */
        #endif
        }
        }
```

- (1,2) 扩展调度程序的签名取决于所使用的中断锁定策略，这与常规调度程序相同。

- (3) 如果定义了宏 `QK_EXT_SAVE()`，扩展调度程序将调用该宏来保存扩展上下文。

- (4) 仅在任务被抢占时才需要保存扩展上下文。优先级 'pin' 为零对应 QK 空闲循环。我假设空闲循环不使用协处理器。

**注意**

空闲循环不对应活动对象，因此没有 TLS 内存区域来保存扩展上下文。

- (5) 被抢占活动对象的指针通过 `QF_active_[]` 优先级到活动对象查找来解析。

- (6) `QK_EXT_SAVE()` 宏保存原始被抢占活动对象的扩展上下文。

- (7) 仅在使用 TLS 或扩展上下文时才需要以下代码。

- (8) 仅在任务被抢占时才需要恢复 TLS 或扩展上下文。优先级 'pin' 为零对应 QK 空闲循环。我假设空闲循环既不使用 TLS 也不使用协处理器。

- (9) 被抢占活动对象的指针通过 `QF_active[]` 优先级到活动对象查找来解析。

- (10) QK_EXT_RESTORE() 宏恢复原始被抢占活动对象的扩展上下文。

QK_EXT_SAVE() 和 QK_EXT_RESTORE() 宏允许为给定任务保存和恢复所需的任意数量的协处理器上下文。如图 10.8 所示，您需要为所使用的所有扩展上下文提供每任务内存。在下一节中，我将描述带有 80x87 浮点协处理器 (FPU) 的 80x86 QK 移植，并为 80x87 FPU 提供宏 QK_EXT_SAVE() 和 QK_EXT_RESTORE() 的示例。

### 10.5 移植 QK

当您将 QF 与 QK 抢占式内核一起使用时，无需将 QF 框架移植到内核，因为 QF 和 QK 已经集成。但是，您仍然需要将 QK 内核移植到您正在使用的目标 CPU 和编译器。幸运的是，由于 QK 内核的简化特性，这非常容易。您只需在 qep_port.h 中提供编译器特定的精确宽度整数类型，在 qf_port.h 中配置 QF，最后在 qk_port.h 中提供中断锁定策略和中断入口/退出。您通常不需要编写任何平台特定的 QK 源文件，因为大多数时候 QK 可以使用 C 编译器生成的 ISR 工作。

请注意，抢占式 QK 内核对目标 CPU 和编译器的要求比第 7 章中描述的简单香草内核更高。一般来说，如果处理器和编译器满足以下要求，QK 可以移植到处理器和编译器：

- 1. 处理器支持硬件堆栈，可以容纳相当数量的数据（至少 256 字节或更多）。

- 2. C 或 C++ 编译器可以生成可重入代码。特别是，编译器必须能够在堆栈上分配自动变量。

- 3. 可以从 C 锁定和解锁中断。

- 4. 系统提供时钟滴答中断（通常为 10 到 100Hz）。

例如，一些较旧的 CPU 架构，例如 8 位 PIC 微控制器，没有 C 友好的堆栈架构，因此无法轻松运行 QK。但是请注意，在大多数情况下，您可以使用非抢占式香草内核。

在本节中，我将展示在 DOS 下将 QK 内核移植到 80x86 CPU 的示例，使用配置为生成“大”内存模型代码的旧版 Turbo C++ 1.01 编译器。该移植还将演示高级功能，例如线程本地存储和针对 80x87 FPU 的扩展上下文切换。该移植位于 <qpx>/qcp\ports\80x86\qk\tcppl01\。

#### 10.5.1 qep_port.h 头文件

清单 10.10 显示了 80x86/QK/Turbo C++ 1.01/大内存模型的 qep_port.h 头文件。旧版 Turbo C++ 1.01 是预标准编译器，因此我为 QP 中使用的六个平台特定的精确宽度整数类型进行了 typedef。

```
Listing 10.10 The qep_port.h header file for 80x86/QK/Turbo C++ 1.01/
Large memory model

#ifndef qep_port_h
#define qep_port_h

/* Exact-width integer types for DOS/Turbo C++ 1.01/Large memory model */
typedef signed   char int8_t;
typedef signed   int  int16_t;
typedef signed   long int32_t;
typedef unsigned char uint8_t;
typedef unsigned int  uint16_t;
typedef unsigned long uint32_t;

#include "qep.h"        /* QEP platform-independent public interface */

#endif    /* qep_port_h */
```

#### 10.5.2 qf_port.h 头文件

清单 10.11 显示了 80x86/QK/Turbo C++ 1.01/大内存模型的 qf_port.h 头文件。您始终需要配置活动对象的最大数量 QF_MAX_ACTIVE，并且需要包含 qep_port.h、qk_port.h 和 qf.h 头文件。

### 清单 10.11 80x86/QK/Turbo C++ 1.01/大内存模型的 qf_port.h 头文件

```
#ifndef qf_port_h
#define qf_port_h
    /* The maximum number of active objects in the application */
#define QF_MAX_ACTIVE    63
#include "qep_port.h"    /* QEP port */
#include "qk_port.h"    /* QK port */
#include "qf.h"    /* QF platform-independent interface */
#endif    /* qf_port_h */
```

#### 10.5.3 qk_port.h 头文件

将 QK 实际移植到您选择的 CPU/编译器是在 qk_port.h 头文件中进行的。您需要做的第一个移植决策是锁定和解锁中断的策略。为了正确做出此决策，您需要了解目标 CPU 和编译器的相关知识，以找出从 C 或 C++ 启用和禁用中断的最有效方法。通常，您的首选应该是“保存和恢复中断状态”的安全策略（第 7 章第 7.3.1 节）。但是，如果您发现由于目标系统可以在硬件中对中断进行优先级排序，因此在 ISR 内部解锁中断是安全的，您可以使用简单快速的“无条件中断解锁”策略（第 7 章第 7.3.2 节）。使用快速策略时，您必须始终确保在中断解锁的情况下调用 QF 函数，或者更一般地说，临界区不嵌套。

与第一个决策相关的下一个决策是 QK 特定的中断入口和退出。同样，您需要找出您的 CPU 在进入 ISR 时中断是锁定还是解锁（大多数 CPU 在向 ISR 传递之前锁定中断）。如果您决定使用快速中断锁定策略，则必须在 QK_ISR_ENTRY() 中解锁中断，并在 QK_ISR_EXIT() 中再次锁定，以避免在调用任何 QF 服务时临界区嵌套。如果您的系统有中断控制器，您可能决定即使在使用“保存和恢复中断上下文”的安全策略时，也要在 ISR 内部解锁中断。我通常建议在没有中断控制器的系统上在整个 ISR 期间保持中断锁定。显然，在后一种情况下，您必须使用“保存和恢复中断上下文”的安全策略，因为您从 ISR 调用的大多数 QF 服务在内部使用临界区。

最后，如果您计划在应用程序中使用它们，则需要自定义高级功能，例如 TLS 和扩展上下文切换。在这里，您需要找出哪些库需要 TLS 支持（例如 Newlib）。您还需要找出要支持哪种协处理器以及如何从 C 保存和恢复其寄存器。

清单 10.12 显示了 80x86/QK/Turbo C++ 1.01/大内存模型的 qk_port.h 头文件。我决定使用简单的“无条件中断解锁”策略，因为标准 PC 配备了外部 8259A 可编程中断控制器 (PIC)，并且 Turbo C++ 1.01 编译器提供了 disable() 和 enable() 函数对，分别用于无条件锁定和解锁中断。使用这种简单的中断锁定策略，我必须在 QK_ISR_ENTRY() 中解锁中断，并在 QK_ISR_EXIT() 中再次锁定。我还使用 80x87 浮点协处理器 (FPU) 和两个需要 TLS 支持的库。

```
Listing 10.12 The qk_port.h header file for 80x86/QK/Turbo C++ 1.01/Large memory model

#ifndef qk_port_h
#define qk_port_h

/* QF critical section entry/exit */
/* QF_INT_KEY_TYPE not defined */
#define QF_INT_LOCK(dummy) disable()
#define QF_INT_UNLOCK(dummy) enable()

/* QK-specific ISR entry and exit */
#define QK_ISR_ENTRY() do { \
    QK_intNest_++; \
    enable(); \
} while (0)

#define QK_ISR_EXIT() do { \
    disable(); \
    outportb(0x20, 0x20); \
    QK_intNest_--; \
    if (QK_intNest_ == 0) { \
        QK_scheduleEvt_(); \
    } \
} while (0)

/** demonstration of advanced QK features: TLS and extended context switch */
```



```c
(10) typedef struct Libi_contextTag { /* an example of a library context */
     double x;
     } Libi_context;
(11) extern Libi_context * volatile impure_ptr1;
```

```c
(12) typedef struct Lib2_contextTag { /* an example of a library context */
     double y;
     } Lib2_context;
(13) extern Lib2_context * volatile impure_ptr2;
```

```c
(14) typedef union FPU_contextTag {
     uint32_t align;
(15)     uint8_t x87[108]; /* the x87 FPU context takes 108-bytes */
     } FPU_context;
```

```c
(16) typedef struct ThreadContextTag {
     Libi_context libi; /* library1 context */
     Lib2_context lib2; /* library2 context */
     FPU_context fpu; /* the FPU context */
     } ThreadContext;
```

```c
(17) enum QKTaskFlags {
     QK_LIB1_THREAD = 0x01,
     QK_LIB2_THREAD = 0x02,
     QK_FPU_THREAD = 0x04
     };
```

```c
(18) #define QK_TLS(act_) \
(19)     impure_ptr1 = &((ThreadContext *) (act_)->thread)->libi; \
(20)     impure_ptr2 = &((ThreadContext *) (act_)->thread)->lib2 \
```

```c
(21) #define QK_EXT_SAVE(act_) \
(22)     if (((act_)->oaspects & QK_FPU_THREAD) != 0) \
(23)         FPU_save(&((ThreadContext *) (act_)->thread)->fpu)
```

```c
(24) #define QK_EXT_RESTORE(act_) \
(25)     if (((act_)->oaspects & QK_FPU_THREAD) != 0) \
(26)         FPU_restore(&((ThreadContext *) (act_)->thread)->fpu)
```

```c
(27) void FPU_save (FPU_context *fpu); /* defined in assembly */
(28) void FPU_restore(FPU_context *fpu); /* defined in assembly */
```

```c
(29) #include "qk.h" /* QK platform-independent public interface */
(30) #include "qf.h" /* QK platform-independent public interface */
     #endif /* qk_port_h_ */
```

- (1) 宏 QF_INT_KEY_TYPE 未定义，意味着使用“无条件中断保存和恢复”的快速策略。之所以可行，是因为标准PC配备了8259A可编程中断控制器（PIC），它允许在ISR内解锁中断。

- (2) 宏 QF_INT_LOCK() 定义为 Turbo C++ 函数 disable()。

- (3) 宏 QF_INT_UNLOCK() 定义为 Turbo C++ 函数 enable()。

- (4) 如第10.3.3节所述，宏 QK_ISR_ENTRY() 在进入每个ISR时被调用。

- (5) 80x86 CPU在进入ISR时中断被锁定。但是，在ISR主体中使用任何QF或QK服务之前，必须解锁中断，因为快速中断锁定策略不支持嵌套临界区。

- (6) 如第10.3.3节所述，宏 QK_ISR_EXIT() 在退出每个ISR时被调用。

- (7) 进入时解锁的中断必须重新锁定，以防止QK变量被损坏。

- (8) 此输出语句将EOI指令写入主8259A中断控制器。

- (9) 如第10.3.3节所述，QK调度器必须在每个中断退出时被调用以处理异步抢占。这里我使用扩展QK调度器，因为此移植支持针对80x87 FPU的扩展上下文切换。

> **注意**
> 
> 如果未定义宏 QK_EXT_SAVE() 和 QK_EXT_RESTORE()，扩展QK调度器等同于常规调度器 QK_schedule_()。你可以始终在 QK_ISR_EXIT() 宏中使用扩展调度器，而不会有任何性能损失，但如果你想节省一点代码空间，可能希望使用常规调度器。

- (10) 此typedef指定了假设可重入库 lib1 使用的每线程上下文。我使用此库来演示QK内核的TLS切换能力。

- (11) 指针 impure_ptr1 指向库 lib1 的每线程上下文。

- (12) 此typedef指定了假设可重入库 lib2 使用的每线程上下文。我使用此库来演示TLS实现可以处理多个可重入库。

- (13) 指针 impure_ptr2 指向库 lib2 的每线程上下文。

- (14) 此typedef指定了每线程FPU上下文。

- (15) 80x87 FPU需要108字节来存储其上下文。

- (16) 此typedef指定了整个每线程上下文，其中包括库1、库2和FPU的上下文。

- (17) 此枚举定义了线程标志。

- (18) 宏 QK_TLS() 是上下文切换钩子，用于自定义TLS管理。

- (19) 可重入库 lib1 的 impure 指针已切换到当前活动对象。

- (20) 可重入库 lib2 的 impure 指针已切换到当前活动对象。

- (21) 宏 QK_EXT_SAVE() 在异步抢占中保存扩展上下文。

- (22) 仅为实际使用FPU的任务保存FPU上下文。

- (23) 通过调用函数 `FPU_save()` 将FPU上下文保存到活动对象的私有位置。

- (24) 宏 QK_EXT_RESTORE() 在异步抢占中恢复扩展上下文。

- (25) 仅为实际使用FPU的任务恢复FPU上下文。

- (26) 通过调用函数 `FPU_restore()` 从活动对象的私有位置恢复FPU上下文。

- (27,28) 提供了函数 `FPU_save()` 和 `FPU_restore()` 的原型。这些函数用汇编语言定义。

- (29) 头文件 `qk_port.h` 必须始终包含QK平台无关的头文件 `qk.h`。

- (30) 头文件 `qk_port.h` 必须始终包含QK平台无关的头文件 `qf.h`。

#### 10.5.4 保存和恢复FPU上下文

函数 `FPU_save()` 和 `FPU_restore()`（在清单10.12/(27,28)中声明）是QK移植的一部分。它们定义在汇编文件 `<qp>\<qpc>\ports\80x86\qk\<tccp1011\src\qk_fpu.asm` 中。这两个函数只是用于分别执行80x87机器指令 FSAVE 和 FRSTOR 的外壳。

### 10.6 测试QK移植

和往常一样，我使用哲学家就餐问题（DPP）应用程序来测试移植。对于QK，我扩展了第9章中讨论的基本DPP应用程序，以演示和测试高级QK功能，例如优先级天花板互斥量、多个可重入库的线程本地存储以及针对80x87 FPU的扩展上下文切换。QK的DPP应用程序位于目录 `<qp>\<qpc>\examples\80x86\qk\<tccp1011\<dpp\` 中。

### 10.6.1 异步抢占演示

事实证明，在DPP应用程序中观察到有趣的异步抢占并不那么容易。这里所说的有趣抢占，是指一个任务异步抢占另一个任务，而不仅仅是一个任务异步抢占空闲循环。图10.9说明了原因。DPP应用程序主要由系统时钟滴答中断（`ISR_tmr`）驱动，它将时间事件发布给哲学家活动对象。通常，中断和状态机执行得非常快，以至于所有处理都发生在时钟滴答附近，CPU很快就会回到执行QK空闲循环。由于代码执行得如此之快，`ISR_tmr()` 实际上没有机会抢占任何QK任务，只能抢占空闲循环。因此，异步抢占无法发生。

因此，为了增加此应用程序中异步抢占的可能性，我添加了第二个中断（由键盘触发的ISR_kbd），它与时钟滴答是异步的，并且始终向Table活动对象发布一个事件。我还以从状态机和中断中调用的各种忙等待函数的形式添加了一些人为的CPU负载（我将在本节稍后展示这些函数的示例）。最后，我对ISR进行了插装，以将中断引起的抢占报告到屏幕上。

由于我无法预见你的CPU速度，我为DPP应用程序提供了一个命令行参数，用于确定各种忙等待函数所产生的延迟。在我的2GHz PC上，我一直使用100次迭代的值，这使我能够轻松捕捉到几次异步抢占。不过，你应该小心不要过度使用此参数，因为你可能会使CPU过载，或者更科学地说，你可能会创建一组不可调度的任务。在这种情况下，QF最终会溢出一个事件队列并断言。

![](img/7492738fd56bd2632c3f3134e0cf0873_565_0.png)

有了所有这些脚手架，你实际上有机会观察到有趣的异步抢占，例如图10.9(1)所示的实例。你需要运行DPP应用程序（命令行参数约为100）。如前所述，除非你开始



在键盘上敲击时。当键盘中断在时钟滴答之后恰好足够接近时，它可能刚好抢占其中一个哲学家任务。键盘 ISR 始终向 Table 对象发布一个事件，因为 Table 在系统中具有最高优先级，在 ISR_kbd() 退出时，QK 执行异步上下文切换到 Table 活动对象。当这种情况发生时，你会看到其中一个哲学家任务的抢占计数器在屏幕上递增（参见图 10.10）。

![](img/7492738fd56bd2632c3f3134e0cf0873_566_0.png)

图 10.10: 在 DOS 控制台中运行 QK 的 DPP 应用程序。

如果你想更仔细地检查异步抢占，可以使用 Turbo C++ IDE 内置的调试器。将项目 DPP-DBG.PRJ（位于 <qp>\qp\examples\80x86\bkc\tcpp101\1\dpp）加载到 IDE 中，并打开我专门为此项目添加的文件 qk_ext.c，尽管它已经包含在 qk.lib 库中。在 QK_scheduleExt() 内设置一个断点，如图 10.11 中的标签 (1) 所示（另见清单 10.12(9)）。接下来，选择 运行 | 参数... 以定义大约为 100 的命令行参数。现在你可以运行程序。当你开始在键盘上敲击时，最终你应该命中断点（异步抢占）。你可以从那里单步执行代码。图 10.11 显示了我的调试会话示例。

![](img/7492738fd56bd2632c3f3134e0cf0873_567_0.png)

图 10.11: 在 Turbo C++ 调试器中检查的异步抢占。

- (1) 原始断点设置在仅当任务抢占另一个任务时才执行的指令上，而不包括空闲循环（在 QK_scheduleExt() 内）。
- (2) 当你进入 QF_ACTIVE_DISPATCH() 宏时，你会进入函数 QHsm_dispatch()。继续单步执行（F7），直到到达高亮显示的行。该行调用高优先级活动对象的当前状态处理程序函数。
- (3) 当你再次进入时，你会进入 Table 活动对象。
- (4) 调用堆栈窗口显示调用树信息，这是 QK 仅使用单个堆栈的一个良好副产品。你会看到扩展的 QK 调度器已启用并检测到抢占，因此它为 Table 活动对象调用 QHsm_dispatch()。最后，table_serving() 状态处理程序处理 TEST 事件。

> 注意
> 
> 此示例应该让你相信，调试 QK 任务是简单直接的，尽管它们如调用堆栈窗口所示（参见第 10.2.5 节）嵌套在中断堆栈帧上。相比之下，调试 ISR 很困难，因为当 CPU 或 8259A PIC 级别锁定中断时，Turbo C++ 调试器会冻结。

#### 10.6.2 优先级天花板互斥体演示

为了演示 QK 优先级天花板互斥体，我扩展了 Philosopher 活动对象，以允许哲学家的随机思考和进食超时，而不是基本实现中使用的固定超时。要实现该功能，我使用 Turbo C++ 1.01 提供的伪随机数（PRN）生成器（`random()`）。像大多数 PRN 生成器一样，这个生成器不是可重入的，因为它必须从一次调用保留状态到下一次调用。为了防止此内部状态损坏，我用 QK 互斥体保护生成器，如清单 10.13 所示。

```
Listing 10.13 Protecting PRN generator with the priority-ceiling mutex
(file <qp>/qp/examples/80x86/qk/tcpp101/1/dpp/philo.c)
QState Philo_thinking(Philo *me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        QTimeEvtCtr think_time;
        QMutex mutex;
        mutex = QK_mutexLock(N_PHLO);
        think_time = (QTimeEvtCtr)(random(THINK_TIME) + 1);
        QK_mutexUnlock(mutex);
        QTimeEvt_postIn(me->timeEvt, (QActive *)me, think_time);
        return (QState)0;
    }
    ...
    }
    return (QState)&QHsm_top;
}
```

请注意，我使用哲学家数量 N_PHLO 作为优先级天花板来锁定互斥体。这个天花板对应于可以访问 PRN 生成器的最高优先级 Philosopher 活动对象（Philosopher 活动对象具有优先级 N_PHLO）。由于 Table 活动对象的优先级（N_PHLO + 1）高于天花板，因此互斥体不影响 Table，这正是我想要实现的。Table 不使用该资源（在此情况下为 PRN 生成器），因此不应受互斥体影响。

#### 10.6.3 TLS 演示

在 QK 移植头文件 qk_port.h（清单 10.12）中，你看到了两个假设库 lib1 和 lib2 的两个上下文，它们需要 TLS 支持，方式与 Newlib 相同。QK 移植在宏 QK_TLS（清单 10.12(18)）中实现了两个“非纯指针”的切换。在应用程序级别，我需要将上下文添加到活动对象，并需要告知 QK 这些 TLS 上下文的位置。我还需要调用库函数，以便它们在所有 Philosopher 活动对象之间共享。清单 10.14 显示了这些步骤。

```
Listing 10.14 Incorporating the TLS context inside active objects
(file <qp>/qpc/examples/80x86/qk/tcpp101/1/dpp/philo.c)

typedef struct PhiloTag {
    QActive super;        /* derives from the QActive base class */
    ThreadContext context; /* thread context */
    QTimeEvt timeEvt;     /* for timing out thinking or eating */
    Philo;
    /*.................................................................*/
    void Philo_start(uint8_t n,
                     uint8_t p, QEvent const *qSto[], uint32_t qLen)
    {
        Philo *me = &l_philo[n];
        Philo_ctor(me);
        QActive_ctor(&me->super, context.lib1); /* initialize reentrant library1 */
        lib1_reent_init(p); /* initialize reentrant library1 */
        lib2_reent_init(p); /* initialize reentrant library2 */
        QActive_start((QActive *)me, p, qSto, qLen,
                      &me->context,
                      (uint8_t *)(QK_LIB1_THREAD | QK_LIB2_THREAD | QK_FPU_THREAD),
                      (QEvent *)0);
    }
    QState Philo_thinking(Philo *me, QEvent const *e) {
        switch (e->sig) {
        ...
        case TIMEOUT_SIG:
(8)   lib1_test();
(9)   lib2_test();
      return (QState)0;
      ...
}
return Q_SUPER(QHsm_top);
}
/***************************************************************/
QState Philo_hungry(Philo *me, QEvent const *e) {
  switch (e->sig) {
    case EAT_SIG: {
      if (((TableEvt const *)e)->philoNum == PHILO_ID(me)) {
(10)    lib1_test();
(11)    lib2_test();
        return (QState)0;
      }
      break;
      ...
    }
    return Q_SUPER(QHsm_top);
  }
}
/***************************************************************/
QState Philo_eating(Philo *me, QEvent const *e) {
  switch (e->sig) {
    case TIMEOUT_SIG: {
(12)    lib1_test();
(13)    lib2_test();
        return Q_TRAN(Philo_thinking);
      }
      ...
    }
    return Q_SUPER(QHsm_top);
  }
}
```

- 1. 我将 ThreadContext 类型的数据成员 context（定义在清单 10.12(16)）直接放在 Philo 类中。这样我可以确保每个 Philo 对象都有私有的 ThreadContext 区域。
- 2. 在 Philo 活动对象初始化时，我将库 lib1 的“非纯指针”指向该库的 TLS 上下文。
- 3. 然后我让库初始化该上下文。
- 4,5. 我对库 lib2 重复相同的两个步骤。
- 6. 我将 TLS 指针作为第五个参数传递给 QActive_start() 函数，以告知 QK 每个活动对象的 TLS 位置（另见清单 10.5(17)）。
- 7. 我设置线程属性，以告知 QK 此活动对象使用库1、库2 和 FPU。
- 8-13. 我在 Philo 状态机中插入对库的调用。这些调用运行时间较长，并提供了测试异步抢占所需的 CPU 负载。

> **注意**
> 
> 我对 Table 活动对象做了类似的更改，以便它也与所有哲学家共享库。

最后，我需要定义实际使用“非纯指针”的库函数 lib1_test() 和 lib2_test()。清单 10.15 显示了测试代码。

```
Listing 10.15 Using the TLS context inside the libraries
(file <qp>/qpc/examples/80x86/qk/tcpp101/1/dpp/bsp.c)

#include <math.h>
//..........................................................................*/
void lib1_reent_init(uint8_t prio) {
(1)     impure_ptr->x = (double)prio * (M_PI / 6.0);
}
//..........................................................................*/
void lib1_test(void) {
(2)     uint32_t volatile i = 1_delay;
(3)     while (i-->0UL) {
(4)         volatile double r = sin(impure_ptr->x) * sin(impure_ptr->x) + cos(impure_ptr->x) * cos(impure_ptr->x);
(5)         Q_ASSERT(fabs(r - 1.0) < 1e-99); /* assert the identity */
    }
}
//..........................................................................*/
void lib2_reent_init(uint8_t prio) {
(6)     impure_ptr->y = (double)prio * (M_PI / 6.0) + M_PI;
}
//..........................................................................*/
```





```c
void lib2_test(void) {
    uint32_t volatile i = 1_delay;
    while (i-- > 0UL) {
        volatile double r = sin(impure_ptr2->y) * sin(impure_ptr2->y)
            + cos(impure_ptr2->y) * cos(impure_ptr2->y);
        Q_ASSERT(fabs(r - 1.0) < 1e-9); /* assert the identity */
    }
}
```

- (1) 我初始化库 lib1 的每线程上下文（x 变量），使其取决于任务的优先级，而每个任务的优先级都不同。

- (2,3) 参数 1_delayCtr 从命令行设置（参见第 10.6.1 �），并决定此函数执行的迭代次数（该函数引起的 CPU 负载）。

- (4) 我使用数学恒等式 sin^2(x)+cos^2(x) == 1.0，根据非纯指针 impure_ptr2 计算 r 的值。该表达式大量使用了 80x87 FPU。

- (5) 我断言该恒等式。如果非纯指针切换不正确或 FPU 计算表达式不正确，此断言将失败。

- (6) 我以类似 lib1 的方式初始化库 lib2 的每线程上下文（y 变量），但我添加了一个相位偏移，因此每线程的值与 lib1 不同。

### 10.6.4 扩展上下文切换演示

如第 10.5.4 节所述，80x87 FPU 上下文的保存和恢复在 QK 扩展调度程序中自动处理。在应用程序级别，您需要在每个活动对象中包含每线程 FPU 上下文，如清单 10.14(1) 所示。您还需要为每个使用 FPU 的任务设置 QK_PU_FFLAG（参见清单 10.14(7)）。最后，您必须使用 FPU 进行测试。尽管清单 10.15 执行大量浮点运算，但使用正确的编译器选项来选择 FPU 也很重要。我已使用 -f287 选项编译了 QP 库和 DPP 应用程序，该选项指示 Turbo C++ 编译器生成 FPU 硬件指令。

### 10.7 总结

某一类实时嵌入式（RTE）系统，例如控制应用，可以从抢占式多任务中获益良多。QP 事件驱动平台包含一个名为 QK 的轻量级、基于优先级的抢占式内核。

QK 是一种特殊的抢占式内核，称为运行至完成（RTC）或单栈内核，其中任务是一次性的 RTC 函数，而与大多数传统 RTOS 中的无限循环不同。RTC 内核最大的限制是无法在任务中途阻塞，但对于执行事件驱动的活动对象来说，这一限制无关紧要，因为活动对象在 RTC 步骤中途也不会阻塞。

当应用于活动对象应用程序时，QK 内核提供的执行特性与任何其他传统的基于优先级的抢占式内核或 RTOS 相同。事实上，QK 很可能在所有方面都优于所有传统抢占式 RTOS，例如速度、栈使用量、代码大小（ROM 占用空间）、复杂性、易用性或您想要应用的任何其他指标。

QK 支持高级功能，例如优先级天花板互斥量、线程本地存储和扩展上下文切换，这些功能仅在复杂的 RTOS 中才能找到。当您需要在活动对象线程之间共享内存、库或设备时，所有这些高级功能都很有帮助。

QK 也比大多数 RTOS 更容易移植到新的 CPU 和编译器，主要是因为 QK 可以与几乎所有嵌入式 C/C++ 编译器都支持的编译器生成的中断一起工作。大多数情况下，您可以在不编写汇编代码的情况下完成 QK 移植。在本章中，我讨论了 QK 移植到 80x86 CPU 并在实模式下运行的旧版 C 编译器。虽然此移植本身可能有价值，但我在此主要用于演示 QK 的功能。本书配套网站 www.quantum-leaps.com/psicc2 包含指向许多其他 QK 移植（针对流行的嵌入式处理器和编译器）的链接。

# 事件驱动系统的软件跟踪

> > 在计算机历史上，从未出现过出乎意料的短调试期。
> > ——Steven Levy

在任何实际项目中，编写、编译并成功链接代码仅仅是第一步。系统仍然需要进行测试、验证和调优，以获得最佳性能和资源消耗。单步调试器通常没有帮助，因为它会停止系统，并且正好阻碍查看应用程序中 *实时* 的交互。在高性能代码中塞满 `printf()` 语句通常过于侵入性，在大多数嵌入式系统中根本不可行，因为这些系统通常没有足够的屏幕可供打印。那么问题来了：如何在不降低系统本身性能的情况下监控运行中实时系统的行为？如何发现并记录由并发组件之间微妙交互引起的难以捉摸的间歇性错误？如何设计和执行系统的可重复单元测试和集成测试？如何确保系统长时间可靠运行并获得最佳处理器性能？

基于 *软件跟踪* 的技术可以回答其中许多问题。软件跟踪是一种在 *实时* 环境中获取诊断信息的方法，无需停止应用程序即可获得系统反馈。软件跟踪总是涉及某种形式的目标系统 *插桩*，以记录有趣的离散事件，以便随后从系统中检索和分析。

由于控制反转，软件跟踪与事件驱动编程模型结合使用时尤其有效和强大。插桩的事件驱动框架可以提供比任何传统 RTOS 更全面、更详细的信息。

在本章中，我将描述名为 Quantum Spy 的软件跟踪系统，它是 QP 事件驱动平台的一部分。我首先快速介绍软件跟踪概念。接下来，我将带您了解一个软件跟踪会话示例。然后，我将描述名为 QS 的目标驻留软件跟踪组件，详细解释跟踪数据生成、各种过滤器、缓冲、传输协议和 QS 移植。随后，我将介绍用于接收、显示、存储和分析跟踪数据的 QSPy 主机应用程序。最后，我将解释将 QS 软件跟踪组件添加到 QP 应用程序所需的步骤。

### 11.1 软件跟踪概念

简而言之，软件跟踪类似于在代码中撒入 printf() 语句以进行日志记录和调试，只不过软件跟踪比原始的 printf() 少侵入性得多且更具选择性。本快速概述介绍了基本概念，并描述了您可以从商业级软件跟踪系统中期待的一些功能。

![](img/7492738fd56bd2632c3f3134e0cf0873_575_0.png)

Figure 11.1: 收集软件跟踪数据的典型设置。

图 11.1 显示了软件跟踪的典型设置。嵌入式目标系统正在执行插桩代码，该代码将跟踪数据记录到目标内部的 RAM 缓冲区中。从该缓冲区，跟踪数据通过数据链路发送到主机计算机，主机计算机存储、显示和分析这些信息。这种配置意味着软件跟踪始终需要两个组件：一个用于收集和发送跟踪数据的目标驻留组件，以及一个用于接收、解压缩、可视化和分析数据的主机驻留组件。

> **注意**
> 
> 软件跟踪插桩记录目标系统中发生的有趣的离散事件。我将这些离散事件称为 *跟踪记录*，以避免将它们与应用程序级事件混淆。

良好的跟踪解决方案是最小侵入式的，这意味着它可以对目标系统行为产生最小影响的同时，提供对运行中代码的可见性。正确实现和使用后，它将让您在不中断或显著改变被调查系统行为的情况下诊断活系统。

当然，软件跟踪的开销无论多么微小，都有可能对目标系统行为产生一定影响，这被称为 *探针效应*（又称 *海森堡效应*）。为了帮助您确定是否发生这种情况，您必须能够在编译时和运行时配置插桩的启用和禁用。

为了尽量减少探针效应，良好的跟踪系统会尽可能少地使用目标的处理和内存资源，高效、有选择地记录跟踪记录。有选择的日志记录意味着跟踪系统提供用户可定义的细粒度 *过滤器*，以便目标驻留组件仅收集感兴趣的事件——您可以根据需要过滤尽可能多或尽可能少的插桩事件。这样，您可以使跟踪尽可能无侵入性。

为了尽量减少 RAM 使用量，目标驻留跟踪组件通常使用一个不断更新的环形跟踪缓冲区，当缓冲区因大小有限或向主机传输速率而“环绕”时，新数据会覆盖旧数据。这反映了收集跟踪数据时通常采用的 *最新优先* 策略。为了专注于某些时间段，软件跟踪提供可配置的软件触发器，可以在新数据覆盖环形缓冲区中感兴趣的旧数据之前启动和停止跟踪收集。





为了进一步最大化跟踪缓冲区中收集的数据量，目标驻留组件通常会应用某种形式的数据压缩，以将更多跟踪信息压入缓冲区，并尽量减少将数据上链到主机所需的带宽。

然而，灵活软件跟踪系统最重要的特性或许是将跟踪日志（_what_ 正在跟踪什么信息）与数据传输机制（_how_ 和 _when_ 将数据确切发送到主机）分离开来。这种关注点分离允许传输在代码中时间关键性最低的路径上发生，例如空闲循环。此外，客户端应该能够使用目标上可用的任何数据传输机制，这既包括物理传输层（例如，串行端口、SPI、USB、以太网等），也包括实现策略（轮询、中断、DMA等）。跟踪设施应该能够容忍并检测由于跟踪数据生成速率突增或向主机传输速率不足而导致的任何RAM缓冲区溢出。

最后，跟踪设施必须允许汇总来自系统所有部分的数据，包括并发执行的线程和中断。这意味着插桩设施必须是可重入的（即，既线程安全又中断安全）。此外，为了能够关联所有这些数据，大多数跟踪系统都会对跟踪记录提供精确的 _timestamping_。

### 11.2 量子间谍软件跟踪系统

正如我在本章介绍中提到的，软件跟踪与事件驱动的主动对象计算模型（参见第6章）结合使用时尤其有效和强大。由主动对象构建的运行中的应用程序是一件高度结构化的事情，所有重要的系统交互都通过实时框架和状态机引擎汇聚。这提供了一个独特的机会来对整体代码中这些相对较小的部分进行插桩，以便对整个系统获得前所未有的洞察。

量子间谍是一种软件跟踪系统，它能够以最小的目标系统资源实时监控事件驱动的QP应用程序，而无需停止或显著减慢代码。量子间谍系统由目标驻留组件（称为QS）和运行在主机工作站上的应用程序（称为QSPY）组成。

许多操作系统都提供软件跟踪功能。然而，量子间谍将软件跟踪提升到了全新的 *新级别*。由于控制反转，与仅仅是一个RTOS相比，经过插桩的状态机框架能够提供关于运行中系统的无法相比的更全面的信息，即使不向应用程序代码添加任何插桩。例如，QS跟踪数据足够详尽，可以为系统中的所有状态机生成完整的序列图和详细的状态机活动。您可以有选择地监控所有事件交换、事件队列、事件池和定时事件，因为所有这些元素都由框架控制。此外，如果您使用QP内置的内核之一（原生内核或抢占式QK内核），您还可以获得传统RTOS可用的所有数据，例如上下文切换和互斥体活动。

### 11.2.1 软件跟踪会话示例

为了向您展示软件跟踪在实践中如何工作，我提供一个软件跟踪会话的示例。我使用在第9章中介绍过的哲学家就餐问题（DPP）测试应用程序。本书随附代码中包含的DPP应用程序的所有版本都包含QS插桩。当您构建“Spy”配置时，跟踪插桩将变为活动状态。

图11.2展示了如何从位于目录 `<qp>/qpc/examples/80x86/qk\cpp101\1\dpp\spy\dpp-spy.exe` 中的DPP应用程序QK/DOS版本收集软件跟踪数据。您可以通过将 `DPP-SPY.PRJ` 项目加载到Turbo C++ IDE中来重建“Spy”配置。您需要在带有串行端口的目标PC上运行 `DPP-SPY.EXE` 可执行文件。您通过NULL-modem电缆将目标机器的串行端口连接到Windows或Linux主机工作站的串行端口。在主机工作站上，您需要启动QSPY主机应用程序，它会解压缩并可视化QS跟踪数据。

QSPY主机应用程序的Windows可执行文件位于目录 `<qp>/qpc/tools/qspy/win32/vc2005/Release\` 中。假设此目录是您的当前目录或在您的路径中，您可以在命令提示符下键入以下命令来调用此控制台应用程序：

```
`qspy -c COM1 -b 115200`
```

第一个命令行参数 `-c COM1` 告诉QSPY主机应用程序从COM1接收跟踪数据。如果您的目标连接到不同的COM端口，您需要调整COM编号。第二个参数将串行端口的波特率配置为115200。

> **注意**
> 
> 在Windows PC的特殊情况下，您可以同时将同一台机器用作目标和主机。您需要使用一台具有两个串行端口的机器，并通过NULL modem电缆将它们连接起来。您可以将一个串行端口用于在DOS窗口中运行的DPP目标应用程序，另一个用于QSPY主机应用程序。

您也可以使用Linux主机机器。在Linux的情况下，您必须首先通过运行位于目录 `<qp>/qpc/tools/qspy/linux/gnu/` 中的Makefile来构建可执行文件。您可以在命令提示符下键入以下命令来调用Linux可执行文件：

```
qspy -c /dev/ttyS0 -b 115200
```

第一个参数 `-c /dev/ttyS0` 告诉QSPY应用程序从ttyS0串行设备接收跟踪数据。如果您将不同的串行端口连接到目标，您需要调整ttyS编号。

如我之前所述，本书随附代码中包含的所有DPP应用程序都已为软件跟踪进行插桩，我鼓励您全部尝试一下。例如，您可以从EV-LM3S811开发板收集跟踪数据（参见图11.1）。EV-LM3S811开发板通过连接到USB调试器提供的虚拟COM端口（VCP）的UART0发送QS跟踪数据，因此QSPY主机应用程序可以方便地在主机PC上接收跟踪数据。不需要额外的串行电缆。

### 11.2.2 人类可读的跟踪输出

QSPY主机应用程序只是一个简单的控制台类型程序，没有任何花哨的用户界面。QSPY应用程序以人类可读的文本格式显示跟踪数据。清单11.1显示了从DPP应用程序的DOS/QK版本生成的此类数据日志的片段。

**注意**

QSPY主机应用程序还支持将数据导出到强大的MATLAB环境中，如第11.5节所述。MATLAB是The Mathworks, Inc.的注册商标。

```
Listing 11.1 Fragments of the software trace log from the DOS/QK version of the DPP application

qspy host application 3.5.00
Copyright (c) Quantum Leaps, LLC.
Mon Feb 25 12:20:11 2008

~7 4
~0 4
~P 4
~5 1
~B 2
~Q 1
~P 2
~B 2
~C 2

Obj :1dc 16CA18DB->1_amlPool$to
Obj :1dc 16CA1900->1_TableQueue$to
Obj :1dc 16CA1914->1_philoQueue$to[0]
...
QI.INIT :Obj#_table Source=QHAN_top Target=Table_serving
=>Init :Obj#_table NewTable=QHAN_serving
0000007046 QFR.kxfrIn: latch#= 1, CurrPri=255
TICK : ctr= 1
000070397 QFR.kxfrIn: latch#= 1, CurrPri=255
0000135566 QFR.kxfrIn: latch#= 1, CurrPri=255
QFR.kxfrIn: ctr= 1
000013558 QFR.kxfrIn: latch#= 1, CurrPri=255
...
0000461789 QFR.kxfrIn: latch#= 1, CurrPri=255
TICK : ctr= 1
T.E.OBJ: Obj#_philo[1]: timRxRtt Actel_philo[1]
...
0000461797 AO.PPOB: Obj#_philo[1]: timSig=SIG#MYOBJ_SIG Actel=1 philo[1]
0000461808 AO.PPOB: Obj#_philo[1]: Evt(Sig=TIMEOUT_SIG, Pool=0, Ref= 0) Queue(nUsed= 5, nMax= 5)
0000461824 QFR.kxfrIn: latch#= 1, CurrPri=255
0000461836 AO.GET: Actv=1 philo[1] Evt(Sig=TIMEOUT_SIG, Pool=0, Ref= 0)
0000461850 NEW : Evt(Sig=HUNGRY_SIG, size= 3)
0000461862 MP.GET : obj#_amlPool$t0 nFree= 9 nMins= 9
0000461874 AO.PPOB: Obj#_table Evt(Sig=HUNGRY_SIG, Pool=1, Ref= 0) Queue(nUsed= 5, nMax= 5)
0000461886 AO.GET: Actv=1 table Evt(Sig=HUNGRY_SIG, Pool=1, Ref= 1)
0000461898 NEW : Evt(Sig=EAT_SIG, size= 3)
0000461913 PUBLISH : Evt(Sig=EAT_SIG, nSubs= 8
0000461929 PUBLISH : Evt(Sig=EAT_SIG, Pool=1, Ref= 0)
0000461941 AO.PPOB: Obj#_philo[4] Evt(Sig=EAT_SIG, Pool=1, Ref= 1) Queue(nUsed= 5, nMax= 5)
0000461953 AO.PPOB: Obj#_philo[0] Evt(Sig=EAT_SIG, Pool=1, Ref= 2) Queue(nUsed= 5, nMax= 5)
0000461965 AO.PPOB: Obj#_philo[2] Evt(Sig=EAT_SIG, Pool=1, Ref= 3) Queue(nUsed= 5, nMax= 5)
0000461977 AO.PPOB: Obj#_philo[3] Evt(Sig=EAT_SIG, Pool=1, Ref= 4) Queue(nUsed= 5, nMax= 5)
0000461987 AO.PPOB: Obj#_philo[0] Evt(Sig=EAT_SIG, Pool=1, Ref= 5) Queue(nUsed= 5, nMax= 5)
0000462001 GC.RTT : Evt(Sig=EAT_SIG, Pool=1, Ref= 5)
0000462002 GC.RTT : Evt(Sig=EAT_SIG, Source=Table_serving
0000462010 Intern : Obj#_philo[4] Evt(Sig=EAT_SIG, Pool=1, Ref= 4)
0000462042 MP.PUT : obj#_amlPool$t0 nFree= 9
0000462042 MP.PUT : obj#_amlPool$t0 nFree= 9
0000462054 AO.GET: Actv=1 philo[4] Evt(Sig=EAT_SIG, Pool=1, Ref= 5)
0000462065 Intern : Obj#_philo[4] Sig=EAT_SIG Source=Philo_thinking
0000462077 GC-ATT : Evt(Sig=EAT_SIG, Pool=1, Ref= 4)
0000462089 AO.GET: Actv=1 philo[3] Evt(Sig=EAT_SIG, Pool=1, Ref= 4)
0000462101 Intern : Obj#_philo[3] Sig=EAT_SIG Source=Philo_thinking
```





```
0000462111 GC_ATT : Evt(Sig=EAT_SIG, Pool=1, Ref= 3)
0000462123 AO_GATT: Active_l_philo[2] Evt(Sig=EAT_SIG, Pool=1, Ref= 3)
0000462135 Internal Obj=l_philo[2] Sig=EAT_SIG Source=Philo_thinking
0000462146 GC_ATT : Evt(Sig=EAT_SIG, Pool=1, Ref= 2)
0000462158 GC_ATT : Evt(Sig=EAT_SIG, Pool=1, Ref= 2)
0000462159 ==QS:TX: Obj=l_philo[1] Sig=QTIMEOUT_INTERNAL Source=Philo_thinking New=Philo_hungry
0000462171 AO_GATT: Active_l_philo[1] Evt(Sig=EAT_SIG, Pool=1, Ref= 2)
0000462183 QM_RX: QPrio= 2, CurrPrio= 5
0000462195 QM_RX: QPrio= 2, CurrPrio= 5
0000462207 TE_ARM : Obj=l_philo[1], timeEvt Act=l_philo[1] nTicks= 8 Interval= 0
    QSINT: Obj=l_philo[1] State=Philo_eating
0000462219 GC_TX: Obj=l_philo[1] Sig=EAT_SIG Source=Philo_hungry New=Philo_eating
0000462231 GC_ATT : Evt(Sig=EAT_SIG, Pool=1, Ref= 1)
0000462243 AO_GATT: Active_l_philo[1] Evt(Sig=EAT_SIG, Pool=1, Ref= 1)
0000462255 Internal Obj=l_philo[0] Sig=EAT_SIG Source=Philo_thinking
0000462265 GC :
0000462277 NP_FUT: Obj=lMsPoolSTO nFree= 10
0000527134 QF_IntR: IsrNest= 1, CurrPrio=255
    TICK : Ctr= 8
0000527153 QF_IntR: IsrNest= 1, CurrPrio=255
0000592281 QF_IntR: IsrNest= 1, CurrPrio=255
... ... ...
```

清单 11.1 中显示的 QS 跟踪日志包含相当详细的信息，因为大多数 QS 记录都已启用（未在 QS 过滤器中被阻止）。以下项目要点突出了跟踪中最有趣的部分，并说明如何解读跟踪数据：

- QS 日志始终包含 QSPY 应用程序版本号、运行的日期和时间，以及 QSPY 主机应用程序使用的所有配置选项。
- 日志通常以 *字典记录* 开头，这些记录提供内存中各种对象地址与其符号名称之间的映射。字典条目没有时间戳。
- 在字典之后，您会看到主动对象初始化。例如，EQ.INIT 记录表示使用 l_tableQueueSto 缓冲区进行事件队列初始化。在此之后，AO.ADD 跟踪记录显示添加了优先级为 6 的 Table 对象。此时，时钟 tick 中断尚未配置，因此所有时间戳均为 0000000000（时间戳始终位于前八列）。
- 主动对象初始化可以包含封装在主动对象内的项目的字典条目。例如，Table 的初始化封装了 l_table 对象的一个对象字典条目，以及状态处理程序 QHsm_top、Table_initial 和 Table_serving 的三个函数字典条目。最后，从 QHsm_top 到 Table_serving 的最顶层初始转换被执行。
- 在主动对象初始化之后，中断被启用，第一个 Tick 中断在时间戳 0000070346 处到达。您可以通过唯一优先级号来确定中断类型。例如，Tick 中断的优先级为 0xFF == 255。
- Tick 中断发生七次。您可以通过比较 Tick 1 和 Tick 2 中断入口之间的时间戳来确定滴答速率，即 ((0000135566 - 0000070346)/7 = 65220 ~= 0x10000)。在 DPP 应用程序的情况下，时间戳由以 1.193182MHz 运行的振荡器驱动的 8254 定时器/计数器的计数器-0 提供。8254 的同一计数器-0 还每 0x10000 个计数生成一次时钟 tick 中断（18.2Hz DOS tick）。
- 在时间戳 0000461783 处进入的 Tick 7 中断中，您会看到一个时间事件向 l_philo[1] 主动对象发布 TIMEOUT_SIG 事件。这会在应用程序中触发大量活动。事实上，在下一个 Tick 8 之前，会发生超过 42 条跟踪记录。

**注意**

QSPY 人类可读格式中包含各种跟踪记录的许多晦涩名称。本书代码中提供的“QSPY 参考手册”（参见第 11.6.6 节）包含所有预定义 QS 跟踪记录及其参数的文档。

### 11.3 QS 目标组件

Quantum Spy 跟踪系统的目标驻留组件称为 QS。QS 目标组件由环形缓冲区、QS 过滤器以及添加到 QEP、QF、QK 和应用程序中的插桩代码组成，如图 11.3 所示。

![](img/7492738fd56bd2632c3f3134e0cf0873_584_0.png)

**图 11.3：QS 目标组件的结构。**

使用 QS 进行软件跟踪比原始 `printf()` 语句要少侵入性得多，因为所有数据格式化都从目标系统中移除，并在事后于主机上完成。此外，目标代码时间关键路径中产生的数据日志记录开销已降低到仅将数据存储到跟踪缓冲区，通常不包括将数据发送出目标设备的开销。在 QS 中，数据日志记录和发送到主机被分离，因此目标系统通常可以在时间关键路径之外执行传输——例如，通过目标 CPU 的空闲循环。

从目标中移除数据格式化的一个良好副产品是，与格式化输出相比，实现了自然的数据压缩。例如，单个字节的 ASCII 表示需要两个十六进制数字（以及三个十进制数字），因此避免格式化至少使数据密度提高两倍。在此自然压缩的基础上，QS 还使用数据字典和压缩格式信息等技术，在实践中相比于展开的人类可读格式，压缩比可达 4 到 5 倍。

显然，QS 无法完全消除软件跟踪的开销。但借助 QS 中提供的细粒度过滤器，您可以将此影响降至所需的最小程度。为了最大灵活性，QS 使用两个互补的过滤器级别（参见图 11.3）。第一级是基于跟踪记录类型的过滤，例如进入状态或发布事件。此级别在整个系统中对所有状态机和事件发布全局生效。第二级过滤是特定于组件的。例如，您可以设置过滤器仅跟踪特定的状态机对象。结合这两种互补的过滤条件，可实现非常选择性的跟踪功能。

大多数 QS 跟踪记录都带有时间戳。QS 提供了一个高效的 API 来获取特定于平台的时间戳信息。如果在目标系统中拥有合适的定时器-计数器资源，您可以向 QS 提供所需的精确时间戳信息。时间戳大小可配置为 1、2 或 4 字节。

QS 的最大优势之一是其数据传输协议。QS 协议非常轻量，但包含国际标准化组织（ISO）定义的高级别数据链路控制（HDLC）协议 [HDLC] 的许多元素。该协议具有检测传输错误的机制，并允许在出现任何错误（例如由于 RAM 缓冲区溢出导致的数据丢失）后立即重新同步。

最后，QS 包含一个用于实现向主机传输数据的轻量级 API。该 API 支持任何实现策略（轮询、中断、DMA 等）和任何物理传输层（例如，串行端口、SPI、USB、以太网、数据文件等）。

### 11.3.1 QS 源代码组织

清单 11.2 显示了构成 C 语言中 QS 软件跟踪组件的平台无关目录和文件。C++ 版本的结构几乎相同，只是实现文件的扩展名为 .cpp。

```
Listing 11.2 Platform-independent QS source code organization

<qp>\<qp\>     - QP/C root directory (<qp>\<qp\>cpp for QP/C++)
|--include/    - QP platform-independent header files
|   +--qe.h    - QS platform-independent active interface
|   +--qa_dummy.h - QS platform-independent inactive interface
+--qs/         - QS target component
|   +--source/ - QS platform-independent source code (*.C files)
++qs_pkg.h - internal_packet-scope interface for QS implementation
++qs.c - internal ring buffer and formatted output functions
++qs_.c - definition of basic unformatted output functions
++qs_blk.c - definition of byte-oriented interface QS_getBlock()
++qs_byte.c - definition of byte-oriented interface QS_getByte()
++qs_f32.c - definition of 32-bit floating point output QS_f32()
++qs_f64.c - definition of 64-bit floating point output QS_f64()
++qs_mem.c - definition of memory-block output
++qs_str.c - definition of zero-terminated string output
++ports\ - Platform-specific QP ports
++*. - Platform-specific QP examples
++...\ 
++...\ 
```

QS 源文件通常每个文件只包含一个函数或一个数据结构定义。这种设计旨在将 QS 部署为细粒度库，以便与您的应用程序静态链接。细粒度意味着 QS 库由多个小型松耦合模块（目标文件）组成，而不是一个包含所有功能的单一模块。

### 11.3.2 QS 平台无关头文件

qs.h 和 qs_dummy.h

与大多数 C 或 C++ 软件跟踪系统一样，QS 严重依赖 C 预处理器，以便在编译时启用或禁用跟踪插桩，而无需更改已插桩的源代码。

> **注意**
> 
> 大多数 QS 功能以预处理器宏的形式提供。取决于全局宏 Q_SPY，QS 功能要么被定义为提供实际的 QS 服务，要么被“虚拟化”以防止在未定义全局宏 Q_SPY 时生成任何代码。这样一来，QS 插桩可以始终保留在代码中，但仅在使用宏 Q_SPY 定义编译代码时才会激活。您通常通过编译器选项（通常是 -D）在外部定义宏 Q_SPY。

清单 11.3 显示了平台无关头文件 <qp>\qp\include\qs.h，该文件指定了所有 QS 功能的活动接口。平台无关头文件 <qp>\qp\include\qs_dummy.h（如清单 11.4 所示）指定了


inactive QS 接口。通常，您无需在应用程序中显式包含这两个头文件中的任何一个，因为它们已被所有已装桩的 QP 组件包含。如果定义了宏 Q_SPY，则 QP 组件包含 qs.h 头文件；否则它们包含 qs_dummy.h 头文件。

清单 11.3 活动 QS 接口（头文件片段）

```c
<QP>/qpc/include/qs.h

#ifndef qs_h
#define qs_h

#ifndef Q_SPY
(1) #error "Q_SPY must be defined to include qs.h"
#endif

(2) enum QSRecords {
    /* QP records */
(3) QS_QEP_STATE_ENTRY,
    QS_QEP_STATE_EXIT,
    ...
    /* QF records */,
(4) QS_QF_ACTIVE_ADD, //**< an AO has been added to QF (started) */
    QS_QF_ACTIVE_REMOVE, //**< an AO has been removed from QF (stopped) */
    QS_QF_ACTIVE_SUBSCRIBE, //**< an AO subscribed to an event */
    QS_QF_ACTIVE_UNSUBSCRIBE, //**< an AO unsubscribed to an event */
    QS_QF_ACTIVE_PUBLISH,
    QS_QF_ACTIVE_POST_FIFO, //**< an event was posted (FIFO) directly to AO */
    ...
    /* QK mutexes */,
(5) QS_QK_MUTEX_LOCK, //**< the QK mutex was locked */
    QS_QK_MUTEX_UNLOCK, //**< the QK mutex was unlocked */
    QS_QK_SCHEDULE, //**< the QK scheduled a new task to execute */
    ...
    /* Miscellaneous QS records */
(6) QS_SIG_DICTIONARY, //**< signal dictionary entry */
    QS_OBJ_DICTIONARY, //**< object dictionary entry */
    QS_FUN_DICTIONARY, //**< function dictionary entry */
    QS_ASSERT, //**< assertion failed */
    ...
    /* User records */
(7) QS_USER //**< the first record available for user QS records */
};

/* Macros for adding QS instrumentation to the client code */
(8) #define QS_INIT(arg_) QS_onStartup(arg_)
(9) #define QS_ENTRY(...) QS_onEntry()
(10) #define QS_EXIT() QS_onExit()
(11) #define QS_FILTER_ON(rec_) QS_filterOn(rec_)
(12) #define QS_FILTER_OFF(rec_) QS_filterOff(rec_)
(12) #define QS_FILTER_SM_OBJ(obj_) (QS_mObj_) = (obj_)
#define QS_FILTER_AO_OBJ(obj_)    (QS_aoObj_    = (obj_))
#define QS_FILTER_MP_OBJ(obj_)    (QS_mpObj_    = (obj_))
#define QS_FILTER_EO_OBJ(obj_)    (QS_eoObj_    = (obj_))
#define QS_FILTER_TE_OBJ(obj_)    (QS_teObj_    = (obj_))
#define QS_FILTER_AP_OBJ(obj_)    (QS_apObj_    = (obj_))

/* Macros to generate user QS records (formatted data output) .....*/

(13) #define QS_BEGIN(rec_, obj_)   ...
(14) #define QS_END()
(15) #define QS_BEGIN_NOCLOCK(rec_, obj_) ...
(16) #define QS_END_NOCLOCK()

(17) #define QS_1B(w_, d_)    QS_u8((uint8_t)(((w_) << 2) | QS_1B_T), (d_))
(18) #define QS_16(w_, d_)    QS_u16((uint16_t)(((w_) << 2) | QS_16_T), (d_))
#define QS_32(w_, d_)    QS_u32((uint32_t)(((w_) << 2) | QS_32_T), (d_))
#define QS_64(w_, d_)    QS_u64((uint64_t)(((w_) << 2) | QS_64_T), (d_))
(19) #define QS_32(w_, d_)    QS_u32((uint32_t)(((w_) << 2) | QS_32_T), (d_))
(20) #define QS_64(w_, d_)    QS_u64((uint64_t)(((w_) << 2) | QS_64_T), (d_))
(21) #define QS_STR(str_)    QS_str(str_)
(22) #define QS_STR_ROM(str_)    QS_str_ROM(str_)
(23) #define QS_MEM(mem_, size_)    QS_mem((mem_), (size_))

(24) #if (QS_OBJ_PTR_SIZE == 1)
#define QS_OBJ(obj_)    QS_u8(QS_OBJ_T, (uint8_t)(obj_))
(25) #elif (QS_OBJ_PTR_SIZE == 2)
#define QS_OBJ(obj_)    QS_u16(QS_OBJ_T, (uint16_t)(obj_))
(26) #elif (QS_OBJ_PTR_SIZE == 4)
#define QS_OBJ(obj_)    QS_u32(QS_OBJ_T, (uint32_t)(obj_))
#else
#define QS_OBJ(obj_)
(27) #endif

(28) #if (QS_FUN_PTR_SIZE == 1)
#define QS_FUN(fun_)    QS_u8(QS_FUN_T, (uint8_t)(fun_))
#elif (QS_FUN_PTR_SIZE == 2)
...
#endif

(29) #if (QSIGNAL_SIZE == 1)
#define QS_SIG(sig_, obj_) QS_u8(QS_SIG_T, (sig_)); QS_OBJ(obj_)
#elif (QSIGNAL_SIZE == 2)
...
#endif

/* Dictionary records .....*/

(30) #define QS_OBJ_DICTIONARY(obj_) ...
(31) #define QS_FUN_DICTIONARY(fun_) ...
(32) #define QS_SIG_DICTIONARY(sig_, obj_) ...

/* Macros used only internally in the QP code ........................*/
(33) #define QS_BEGIN(rec, obj_) . . .
(34) #define QS_END_() . . .
(35) #define QS_BEGIN_NOCLOCK(rec_, obj_) . . .
(36) #define QS_END_NOCLOCK_() . . .
/* QS functions for managing the QS trace buffer ....................*/
(37) void QS_initBuf(uint8_t sto[], uint32_t stoSize);
(38) uint8_t QS_getByte(void); /* byte-oriented interface */
(39) uint8_t const *QS_getBlock(uint8_t *nBytes); /* block-oriented interface */
/* QS callback functions, typically implemented in the BSP ..........*/
(40) uint8_t QS_onStartup(void const *arg);
(41) void QS_onCleanup(void);
(42) void QS_onFlush(void);
(43) QSTimeCtr QS_onTimestamp(void);
#endif /* qs_h */
```

- (1) 如果在未定义 `Q_SPY` 宏的情况下包含 `qs.h` 头文件，则会报告编译时错误（另请参见清单 11.4(1)）。

- (2) 枚举 `QSPyRecords` 定义了所有标准 QS 记录类型。

- (3-5) 每个 QP 组件生成特定的 QS 记录类型。例如，标准 QS 记录专为进入状态（3）、将活动对象添加到框架（4）或锁定 QK 互斥量（5）而设计。

- (6) 标准 QS 记录还包括杂项记录，如字典记录（另请参见第 11.3.8 节）。

- (7) 可以通过添加用户定义的记录来扩展 QS 记录列表。用户记录必须从由 `QS_USER` 确定的数值开始。目前，QS 最多支持 256 条记录，其中前 70 条保留给标准预定义记录。这留下了 186 条记录用于应用程序特定记录。我将在 11.3.9 节中讨论应用程序特定记录。

- (8,9) 如前所述，所有 QS 服务都定义为预处理器宏。这样，即使软件跟踪被禁用，您也可以将它们保留在代码中。这里指定了用于初始化和终止 QS 的服务。

- (10,11) 这两个宏实现了全局 QS 过滤器，用于打开或关闭给定 QS 跟踪记录的跟踪。我将在 11.3.5 节中讨论 QS 过滤器。

- (12) 此宏实现了局部 QS 过滤器。这种过滤器类型允许您选择性地仅跟踪指定的状态机对象。我将在 11.3.5 节中讨论 QS 过滤器。

- (13,14) 这些宏打开和关闭应用程序特定的 QS 跟踪记录。我将在 11.3.9 节中讨论应用程序特定记录。

- (15,16) 这些宏也打开和关闭应用程序特定的 QS 跟踪记录，但它们不锁定和解锁中断。这些宏应在已建立的临界区内使用。

> **注意**
>
> QS 跟踪缓冲区显然是一个共享资源，必须防止其被损坏。QS 使用中断锁定（临界区）作为互斥机制。宏 QS_BEGIN() 锁定中断，宏 QS_END() 解锁中断，因此整个 QS 记录在一个临界区内保存到 QS 缓冲区中。您应避免生成大的跟踪记录，因为这可能会延长中断延迟。

- (17,18) 这些宏用于在应用程序特定的跟踪记录中输出无符号 8 位整数和有符号 8 位整数。

- (19,20) 这两个宏分别将 32 位和 64 位 IEEE 浮点数输出到应用程序特定的跟踪记录中。

- (21) 此宏将以空字符结尾的字符串输出到应用程序特定的跟踪记录中。

- (22) 此宏将分配在 ROM 中的以空字符结尾的字符串输出到应用程序特定的跟踪记录中。

> **注意**
>
> 某些哈佛架构 CPU 使用不同的指令来访问程序存储器（ROM）中的数据，而不是 RAM 中的数据。

- (23) 此宏将指定长度的内存块输出到应用程序特定的跟踪记录中。块大小不能超过 255 字节。

- (24-27) 宏 QS_OBJ() 将对象指针输出到应用程序特定的跟踪记录中。请注意，实际宏定义取决于由宏 `QS_OBJ_PTR_SIZE` 定义的对象指针大小。这种惯用法在 QS 中非常常见。

- (28) 宏 `QS_FUN()` 将函数指针输出到应用程序特定的跟踪记录中。请注意，实际宏定义取决于由宏 `QS_FUN_PTR_SIZE` 定义的函数指针大小。

- (29) 宏 `QS_SIG()` 将信号值输出到应用程序特定的跟踪记录中。请注意，实际宏定义取决于由宏 `Q_SIGNAL_SIZE` 定义的信号大小。

> **注意**
>
> 宏 `QS_SIG()` 同时输出信号值和状态机对象指针。这样做是为了避免在不同状态机中重用数值信号值时产生歧义。

- (30-32) 这些宏将各种字典跟踪记录输出到 QS 跟踪缓冲区。我将在 11.3.8 节中讨论字典跟踪记录。

- (33,34) 这些内部 QS 宏打开和关闭内部 QS 跟踪记录。

- (35,36) 这些内部宏也打开和关闭内部 QS 跟踪记录，但它们不锁定和解锁中断。这些宏应在已建立的临界区内使用。

- (37) 函数 `QS_initBuf()` 初始化 QS 缓冲区。调用者必须提供缓冲区的存储空间及其大小。在使用 QS 跟踪缓冲区之前必须调用该函数，通常从 `QS_onStartup()` 调用。

- (38) 函数 `QS_getByte()` 从 QS 跟踪缓冲区获取 1 个字节（另请参见第 11.3.7 节）。

- (39) 函数 `QS_getBlock()` 获取 QS 跟踪缓冲区中的一块连续数据（另请参见第 11.3.7 节）。

- (40) 回调函数 `QS_onStartup()` 初始化 QS 跟踪输出和跟踪缓冲区（另请参见 `QS_initBuf()`）。该函数返回初始化状态。它由宏 `QS_INIT()` 调用。

- (41) 回调函数 `QS_onCleanup()` 清理 QS 跟踪输出。该函数由宏 `QS_EXIT()` 调用。




- (42) QS_onFlush() 回调函数将 QS 跟踪缓冲区刷新到主机。该函数通常会忙等待，直到整个缓冲区传输到主机。QS_onFlush() 在每个字典记录结束时被调用（参见第 11.3.8 节），但你也可以通过宏 QS_FLUSH() 显式调用它。我在第 11.6.2 节中提供了 QS_onFlush() 回调实现的示例。

- (43) QS_onGetTime() 回调函数返回 QS 记录的时间戳。我在第 11.6.3 节中提供了 QS_onGetTime() 回调实现的示例。

```
Listing 11.4 Inactive QS interface (fragments of the header file <qpp/qpc/include/qs_dummy.h>)

#ifndef qs_dummy_h
#define qs_dummy_h

#ifdef Q_SPY
(1)   #error "Q_SPY must NOT be defined to include qs_dummy.h"
#endif

(2)   #define QS_INIT(arg_)        ((uint8_t)1)
(3)   #define QS_EXIT()            ((void)0)
      #define QS_DUMP()            ((void)0)
      #define QS_FILTER_ON(rec_)   ((void)0)
      #define QS_FILTER_OFF(rec_)  ((void)0)
      #define QS_FILTER_SM_OBJ(obj_) ((void)0)
      ...
(4)   #define QS_GET_BYTE(pbyte_)  ((uint16_t)0xFFFF)
(5)   #define QS_GET_BLOCK(psize_) ((uint8_t *)0)

(6)   #define QS_BEGIN(rec_, obj_) if (0) {
(7)   #define QS_END()             }
      #define QS_BEGIN_NOCLOCK(rec_, obj_) QS_BEGIN(rec_, obj_)
      #define QS_END_NOLOCK()      QS_END()
      #define QS_I8(width_, data_) ((void)0)
      #define QS_U8(width_, data_) ((void)0)
      ...
      #define QS_SIG(sig_, obj_)   ((void)0)
      #define QS_OBJ(obj_)         ((void)0)
      #define QS_FUN(fun_)         ((void)0)

      #define QS_SIG_DICTIONARY(sig_, obj_) ((void)0)
      #define QS_OBJ_DICTIONARY(obj_)       ((void)0)
      #define QS_FUN_DICTIONARY(fun_)        ((void)0)
      #define QS_FLUSH()                      ((void)0)
      ...
#endif /* qs_dummy_h */
```

- (1) 如果在定义 Q_SPY 宏时包含 qs_dummy.h 头文件，则会报告编译时错误（另见清单 11.3(1)）。
- (2) 虚拟 QS 初始化始终返回 1，表示初始化成功。
- (3) 大多数其他 QS 虚拟宏定义为 ((void)0)，这是一个有效的空 C 表达式，可以用分号结束。
- (4) 用于从跟踪缓冲区获取字节的虚拟 QS 宏始终返回 0xFFFF，这意味着已到达数据末尾。我在第 11.3.7 节中讨论了用于访问跟踪缓冲区的 QS API。
- (5) 用于获取要输出的数据块的虚拟 QS 宏始终返回 NULL 指针，这意味着缓冲区中没有数据。我在第 11.3.7 节中讨论了用于访问跟踪缓冲区的 QS API。
- (6,7) 用于打开和关闭跟踪记录的虚拟 QS 宏编译为 if (0) {...}。由于 if 语句的 FALSE 条件，花括号之间的任何活动代码都会被消除。

| 注意 |
|---|
| 某些跟踪记录可能包含仅用于跟踪输出的临时变量和表达式。“if (0) {” 语句建立一个新作用域来定义此类临时变量。 |

#### 11.3.3 QS 临界区

QS 目标组件必须保护跟踪缓冲区的内部完整性，该缓冲区由并发运行的任务和中断共享（参见图 11.3）。为了保证对跟踪缓冲区的互斥访问，QS 使用与 QP 平台其余部分相同的机制，即，QS 在进入代码临界区时锁定中断，并在退出时再次解锁中断。

当 QS 检测到已定义 QF 临界区宏 QF_INT_LOCK() 和 QF_INT_UNLOCK() 时，QS 将使用提供的定义用于其自身的临界区。但是，当你在没有 QF 实时框架的情况下使用 QS 时，你需要在 qs_port.h 头文件中定义 QS 的平台特定中断锁定/解锁策略，如清单 11.5 所示。

> 注意
> QS 可以仅与 QEP 组件一起使用，甚至可以完全独立使用，而无需任何其他 QP 组件。在这些情况下，QS 必须提供其自身的、独立的临界区机制。

```
Listing 11.5 QS macros for interrupt locking and unlocking (file qs_port.h)
#define QS_INT_KEY_TYPE . . .
#define QS_INT_LOCK(key_) . . .
#define QS_INT_UNLOCK(key_) . . .
```

QS 宏分别与 QF 宏 QF_INT_KEY_TYPE、QF_INT_LOCK() 和 QF_INT_UNLOCK() 完全类似。有关更多详细信息，请参见第 7 章中的第 7.3 节。

#### 11.3.4 QS 记录的一般结构

与所有软件跟踪系统一样，QS 将跟踪数据记录为称为 QS 跟踪记录的离散块。这些跟踪记录具有清单 11.6 中所示的一般结构。

```
Listing 11.6 General structure of a QS record
QS_BEGIN_xxx(record_type) /* trace record begin */
QS_yyy(data); /* QS data element */
QS_zzz(data); /* QS data element */
. . . /* QS data element */
QS_END_xxx() /* trace record end */
```

每个跟踪记录始终以 QS_BEGIN_xxx() 宏的一个变体开始，并以匹配的 QS_END_xxx() 宏结束。

> **注意**
> 宏 `QS_BEGIN_XXX()` 和 `QS_END_XXX()` 不以分号结束。

在这两个宏之间夹杂着数据生成宏，这些宏实际将单个数据元素插入 QS 跟踪缓冲区。QS 为不同目的提供了四种开始/结束宏对变体（清单 11.3 (13-16 和 33-36)）。

前两种变体（清单 11.3 (13-16)）用于创建特定于应用程序的 QS 记录（参见第 11.3.9 节）。QS_BEGIN() / QS_END() 对在记录开始时锁定中断并在结束时解锁。QS_BEGIN_NOLOCK() / QS_END_NOLOCK() 对用于特定于应用程序的记录，不进入 QS 临界区，且应仅在已建立的临界区内使用。

开始记录/结束记录 QS 宏的第三和第四种变体（清单 11.3 (33-36)）用于 QP 组件内部，以生成预定义的 QS 记录。此类预定义记录使用 QS_BEGIN() / QS_END() 或 QS_BEGIN_NOLOCK() / QS_END_NOLOCK() 宏对生成，具体取决于是否必须进入临界区。

#### 11.3.5 QS 过滤器

开始记录宏 QS_BEGIN_XXX() 的主要作用之一是实现在 QS 记录到达跟踪缓冲区之前对其进行过滤。QS 提供了两种互补的过滤级别：全局开/关过滤器和本地过滤器（参见图 11.3）。

### 全局开/关过滤器

全局开/关过滤器基于记录 ID。qs.h 头文件提供了已插入 QP 组件的所有预定义内部跟踪记录 ID 的枚举（清单 11.3(2)）。预定义记录的枚举以 QS_USER 值结束，这是可用于特定于应用程序的跟踪记录的第一个数值。我在第 11.3.9 节中讨论了特定于应用程序的跟踪记录。

全局开/关过滤器通过位掩码数组 QS_glbFilter_[] 高效实现，其中每个位表示一个跟踪记录。目前 QS_glbFilter_[] 数组包含 32 个字节，总共 32*8 位，用于 256 个不同的跟踪记录。这些记录中略多于四分之一已被预定义 QP 跟踪记录占用。剩余的四分之三可用于特定于应用程序的用途。

用于打开跟踪记录的宏 QS_BEGIN() 展示了全局开/关过滤器的实现方式：

```
#define QS_BEGIN(rec_, obj_) \
 if ((QS_glbFilter_[(uint8_t)(rec_) >> 3U] \
 & (1U << ((uint8_t)(rec_) & 7U))) != 0) . . \
```

全局开/关过滤器通过检查给定跟踪记录参数“rec_”对应的位的状态来工作。此检查通过熟悉的表达式 (bitmask & bit) != 0 完成，其中位掩码是 QS_glbFilter_[(uint8_t)(rec_) >> 3U]，位是 (1U << ((uint8_t)(rec_) & 7U))。请注意，对于参数 rec_ 的任何常量值，位掩码和位都是编译时常量。例如，对于记录 ID 46 的全局过滤检查，其开销与表达式 (QS_glbFilter_[5] & 0x40) != 0 相当。

> **注意**
> 全局过滤器专门实现为仅使用字节大小的计算，以便即使在 8 位机器上也能高效运行。

QS 为在 QS_glbFilter_[] 位图数组中设置和清除单个位提供了一个简单的接口。宏 QS_FILTER_ON(rec_) 打开记录“rec_”对应的位。相反，宏 QS_FILTER_OFF(rec_) 关闭记录“rec_”对应的位。在这两种情况下，特殊常量 QS_ALL_RECORDS 影响所有记录。具体来说，QS_FILTER_ON(QS_ALL_RECORDS) 打开所有记录，QS_FILTER_OFF(QS_ALL_RECORDS) 关闭所有记录。这些宏的示例在清单 11.16 中提供。

QS 初始化后，全局开/关过滤器对所有记录类型都设置为 OFF。你需要显式为某些记录打开过滤器以启用跟踪。





#### 注意

通过 QS_FILTER_OFF (QS_ALL_RECORDS) 全局禁用所有记录是实现软件跟踪触发器的一种有用方法。您可以使用此触发器在发生有趣事件后迅速停止跟踪，以防止新的跟踪数据覆盖有趣的数据，以防数据上行链路到主机的速度无法跟上新跟踪数据的生成速率。

#### 本地过滤器

本地过滤器仅允许为指定对象生成跟踪记录。例如，您可以设置一个本地过滤器，仅记录给定状态机对象的活动。独立地，您可以设置另一个本地过滤器，仅记录给定内存池的活动。

表 11.1 汇总了所有指定的本地过滤器以及这些过滤器控制的预定义 QS 记录。

### 表 11.1: 本地过滤器摘要

| 本地过滤器 | 对象类型 | 示例 | 适用的 QS 记录 |
| :--- | :--- | :--- | :--- |
| QS_FILTER_SM_OBJ() | 状态机 | QS_FILTER_SM_OBJ(8L_ghsmTxa); | QS_QEP_STATE_ENTRY, QS_QEP_STATE_EXIT, QS_QEP_STATE_INIT, QS_QEP_STATE_EXIT, QS_QEP_INIT_TRAN, QS_QEP_INTERN_TRAN, QS_QEP_TRN, QS_QEP_IGNORED |
| QS_FILTER_AO_OBJ() | 活动对象 | QS_FILTER_AO_OBJ(8l_philo[3]); | QS_QF_ACTIVE_ADD, QS_QF_ACTIVE_REMOVE, QS_QF_ACTIVE_SUBSCRIBE, QS_QF_ACTIVE_UNSUBSCRIBE, QS_QF_ACTIVE_POST_FIFO, QS_QF_ACTIVE_POST_LIFO, QS_QF_ACTIVE_GET, QS_QF_ACTIVE_GET_LAST |
| QS_FILTER_MP_OBJ()¹ | 内存池 | QS_FILTER_MP_OBJ(l_regPoolSto); | QS_QF_MPOOL_INIT, QS_QF_MPOOL_GET, QS_QF_MPOOL_PUT, |

### 表 11.1: 本地过滤器摘要—续

| 本地过滤器 | 对象类型 | 示例 | 适用的 QS 记录 |
| :--- | :--- | :--- | :--- |
| QS_FILTER_EQ_OBJ()¹ | 事件队列 | QS_FILTER_EQ_OBJ((lPhilQueue[3])); | QS_QF_EQUEUE_INIT, QS_QF_EQUEUE_POST_FIFO, QS_QF_EQUEUE_POST_LIFO, QS_QF_EQUEUE_GET, QS_QF_EQUEUE_GET_LAST |
| QS_FILTER_TE_OBJ() | 时间事件 | QS_FILTER_TE_OBJ(&Philo[3].timeEvt); | QS_QF_TICK, QS_QF_TIMEEVT_ARM, QS_QF_TIMEEVT_AUTO_DISARM, QS_QF_TIMEEVT_DISARM_ATTEMPT, QS_QF_TIMEEVT_DISARM, QS_QF_TIMEEVT_REARM, QS_QF_TIMEEVT_POST, QS_QF_TIMEEVT_PUBLISH |
| QS_FILTER_AP_OBJ() | 通用应用程序对象 | QS_FILTER_AP_OBJ(&myAppObject); | 以 QS_USER 开头的应用程序特定记录 |

¹内存池由池管理的内存缓冲区引用。

²事件队列由队列管理的环形缓冲区引用。

表 11.1 的第一列列出了您需要用来设置/清除本地过滤器的 QS 宏。例如，您可以通过调用以下方式指定状态机本地过滤器：

```
QS_FILTER_SM_OBJ(aStateMachinePointer);
```

其中 aStateMachinePointer 是您要跟踪的状态机对象的指针。

您可以通过向相应的 QS 宏传递 NULL 指针来停用任何本地过滤器。例如，要为所有状态机对象打开本地过滤器，请编写以下代码：

```
QS_FILTER_SM_OBJ(0);
```

QS 初始化后，所有本地过滤器均设置为 NULL，这意味着本地过滤器对所有对象都开放。

QS_BEGIN() 宏定义中的高亮代码显示了针对应用程序特定对象的本地过滤器的实际实现：

```c
#define QS_BEGIN(rec_, obj_) \
if ((QS_gblFilter_((uint8_t)(rec_)) >> 3U) \
&& (iU < ((uint8_t)(rec_) & 7U))) != 0) \
&& ((QS_apObj__ == (void *)0) || (QS_apObj__ == (obj_)))) \
{
...
```

QS 本地过滤器与对象字典记录（参见第 11.3.8 节）密切相关，两种设施始终使用相同的约定。

#### 11.3.6 QS 数据协议

QS 用于将跟踪数据从目标传输到主机的数据传输协议是其最大优势之一。该协议非常轻量，但包含 ISO 定义的 HDLC 协议的许多元素。

QS 协议专门设计用于简化目标上的数据管理开销，同时允许检测由于跟踪缓冲区溢出导致的任何数据丢失。该协议不仅可以检测数据中的间隙和其他错误，还允许在任何错误后立即重新同步，以最大限度地减少数据丢失。

![](img/7492738fd56bd2632c3f3134e0cf0873_599_0.png)

### 图 11.4: QS 传输协议。

QS 协议以类 HDLC 的帧传输每个跟踪记录。图 11.4 的上半部分显示了从目标传输的包含不同长度帧的串行数据流。图 11.4 的下半部分显示了单个帧的详细信息：

- 1. 每个帧以帧序列号字节开始。目标 QS 组件为每个插入循环缓冲区的帧递增帧序列号。序列号自然会从 255 回绕到 0。帧序列号允许 QSPY 主机组件检测任何数据不连续。
- 2. 帧序列号之后是记录 ID 字节，它是预定义 QS 记录之一（参见清单 11.3(2)）或应用程序特定记录（参见第 11.3.9 节）。
- 3. 记录 ID 之后是零个或多个数据字节。
- 4. 数据之后是校验和。校验和是根据帧序列号、记录 ID 和所有数据字节计算的。下一节给出了详细的校验和计算公式。
- 5. 校验和之后是 HDLC 标志，用于界定帧。HDLC 标志是二进制字符串 01111110（十六进制 0x7E）。请注意，QS 协议仅在每个帧的末尾使用一个 HDLC 标志，而在帧的开头不使用 HDLC 标志。换句话说，仅在帧之间插入一个标志。

QS 目标组件在将字节插入循环跟踪缓冲区时执行上述类 HDLC 的帧处理。这意味着缓冲区中的数据已经被整齐地划分为帧，并可以以任何块传输，通常*不*与帧边界对齐。

#### 透明度

HDLC 类型协议最重要的特征之一是在串行数据流中建立非常容易识别的帧。此类协议的任何接收器都可以通过简单查找标志字节来立即同步到帧边界。这是因为特殊的标志字节永远不会出现在帧内容中。为了避免将数据流中自然出现的非意图标志字节与有意发送的标志混淆，HDLC 使用一种称为*透明度*（又称*字节填充*或*转义*）的技术，以在传输过程中使标志字节透明。每当发送器在数据中遇到标志字节时，它就会向输出流插入一个 2 字节转义序列。第一个字节是转义字节，定义为二进制 01111101（十六进制 0x7D）。第二个字节是原始字节与 0x20 异或的结果。

当然，现在转义字节本身也必须是透明的，以避免将非意图的转义字节解释为 2 字节转义序列。转义转义字节的过程与转义标志字节的过程相同。

标志字节和转义字节的透明度会略微复杂化校验和的计算。发送器在执行任何字节填充之前，会根据帧序列号、记录 ID 和所有数据字节计算校验和。接收器必须在计算校验和之前应用确切的逆过程，即执行字节去填充。

一个示例可能会使这一点更清晰。假设需要将以下跟踪记录插入跟踪缓冲区（透明字节以粗体显示）：

```
Record ID = 0x7D, Record Data = 0x7D 0x08 0x01
```

假设当前帧序列号为 0x7E，则校验和将根据以下字节计算：

```
Checksum == (uint8_t) (~(0x7E + 0x7D + 0x7D + 0x08 + 0x01)) == 0x7E
```

插入 QS 跟踪缓冲区的实际帧将如下所示：

```
0x7D 0x5E 0x7D 0x5D 0x7D 0x5D 0x7D 0x5D 0x08 0x01 0x7D 0x5B 0x7E
```

显然，这是一个退化示例，其中帧序列号、记录 ID、一个数据字节以及校验和本身都变成了透明字节。使用实际跟踪数据时，透明度的典型开销是每几个跟踪记录一个转义序列。

#### 字节序

除了类 HDLC 的帧处理之外，QS 传输协议还指定数据的字节序为小端字节序。所有多字节数据元素，例如 16 位和 32 位整数、指针和浮点数，都插入到 QS 跟踪



buffer 在小端字节序（最低有效字节优先）中存储。QS 数据插入宏（参见清单 11.3(17-23)）以平台无关的方式将数据放入跟踪缓冲区，这意味着无论 CPU 的字节序如何，数据都以小端顺序插入缓冲区。此外，数据插入宏一次 1 字节地将数据复制到缓冲区，从而避免任何潜在的数据对齐问题。许多嵌入式 CPU（如 ARM）要求 16 位和 32 位数据满足特定的对齐要求。

#### 11.3.7 QS 跟踪缓冲区

如前一节所述，QS 目标组件在将字节插入 QS 跟踪缓冲区时执行类似 HDLC 的帧封装。这意味着只有完整的帧会被放入缓冲区，这是 QS 目标组件设计的关键点，并带来两个重要后果。

首先，在跟踪缓冲区中使用 HDLC 格式的数据，可以将数据插入跟踪缓冲区与从缓冲区移除数据解耦。你可以随意以任意大小的数据块移除数据，无需考虑帧边界。你可以使用目标上可用的几乎任何物理数据链路，将跟踪数据从目标传输到主机。

其次，在缓冲区中使用格式化数据，可以启用“后进优先”跟踪策略。QS 传输协议为每条跟踪记录维护帧序列号和校验和，这意味着由新数据覆盖旧数据导致的任何数据损坏始终可以*可靠地*检测到。因此，新的跟踪数据会简单地插入循环跟踪缓冲区，无论它是否可能覆盖尚未发送或正在发送的旧数据。检测任何数据损坏的责任由 QSPY 主机组件承担。当你开始丢失帧时（主机组件通过帧序列号的不连续性轻松检测到这一点），你有几种选择。你可以应用一些额外的过滤、增大缓冲区大小，或提高数据传输吞吐量。

### 初始化 QS 跟踪缓冲区 QS_initBuf()

在开始生成跟踪数据之前，必须通过调用 `QS_initBuf()` 函数初始化 QS 跟踪缓冲区。通常，你从 `QS_onStartup()` 回调中调用此函数，该回调通常在你的应用程序中定义。清单 11.7 展示了初始化 QS 跟踪缓冲区的示例。

```
Listing 11.7 Initializing QS trace buffer with QS_initBuf(
(1) #ifdef Q_SPY    /* define QS callbacks */
(2) uint8_t QS_onStartup(void const *arg) {
(3)     static uint8_t qaBuf[2*1024];    /* buffer for Quantum Spy */
(4)     QS_initBuf(qaBuf, sizeof(qaBuf));
    // Initialize the QS data link
    return success;    /* return 1 for success and 0 for failure */
}
#endif    /* Q_SPY */
```

- (1) 仅在启用 QS 跟踪时才定义 QS 回调函数（例如 QS_onStartup()）。
- (2) 至少，QS_onStartup() 回调函数必须初始化 QS 跟踪缓冲区。
- (3) 你需要为 QS 跟踪缓冲区静态分配存储空间。缓冲区的大小取决于你的应用程序性质以及到主机的数据链路。显然，如果你想跟踪高频发生且产生大量跟踪数据的事件，则需要更大的缓冲区。另一方面，使用更高带宽的数据链路到主机，可以让你减小跟踪缓冲区的大小。
- (4) QS_initBuf() 函数初始化内部 QS 变量，以使用提供的跟踪缓冲区。

> **注意**
>
> QS 可以使用任意大小的跟踪缓冲区，但如果缓冲区“环绕”，较小的缓冲区会丢失数据。不过，你始终会知道何时发生数据丢失，因为 QS 数据协议在每条跟踪记录中维护一个序列号（参见第 11.3.6 节）。当 QSPY 主机应用程序检测到序列号不连续时，它会生成以下消息：
>
> *** Incorrect record past seq=xxx
> *** Dropped yy records

为避免因数据溢出而丢失跟踪记录，你有几种选择。你可以增大跟踪缓冲区的大小（清单 11.7(3)），或应用更多过滤以减少生成的跟踪数据量（参见第 11.3.5 节）。你也可以使用更快的数据链路到主机。最后，有时你可以通过更改向主机发送跟踪数据的策略来提高数据吞吐量。例如，如果空闲处理执行得太不频繁，仅使用空闲处理可能无法充分利用数据链路的全部可用带宽。

### 面向字节的接口：QS_getByte()

由于从跟踪缓冲区移除数据没有任何限制，你可以在任意时刻一次移除 1 个字节。QS 提供了 QS_getByte() 函数，用于此类面向字节的接口。QS_getByte() 的签名如清单 11.3(38) 所示。清单 11.8 展示了如何使用此函数的示例。

如果字节可用，QS_getByte() 函数将在 16 位返回值的最低 8 位中返回该字节。如果跟踪缓冲区没有更多数据，则该函数返回 QS_EOD（数据结束），其在 qs.h 中定义为 ((uint16_t)0xFFFF)。

> **注意**
>
> 函数 QS_getByte() 不会在内部锁定中断，且不可重入。你应始终设计软件，使 QS_getByte() 在锁定中断时调用。此外，应用程序应始终一致地使用面向字节的接口 QS_getByte() 或面向块的接口 QS_getBlock()（参见下一小节），但绝不能同时使用两者。

```
Listing 11.8 Using QS_getByte() to output data to a 16550-compatible UART
(1) void QF_onIdle(void) { /* called with interrupts LOCKED */
(2)    QF_INT_UNLOCK(dummy); /* always unlock interrupts */
(3)    #ifdef Q_SPY
(4)    if ((inportb(uart_base + 5) & (1 << 5)) != 0) { /* THR Empty? */
(5)       uint8_t fifo = UART_16550_TXFIFO_DEPTH; /* depth of the 16550 Tx FIFO */
(6)       uint16_t b;
(7)       QF_INT_LOCK(dummy);
(8)     while ((fifo != 0)       /* get the next byte */
(9)         && (b = QS_getByte()) != QS_EOD)) {
(10)         QF_INT_UNLOCK(dummy);
(11)         output(uart_base + 0, (uint8_t)b); /* insert byte into TX FIFO */
(12)         --fifo;
(13)         QF_INT_LOCK(dummy);
(14)         QF_INT_UNLOCK(dummy);
}
#endif
```

- (1) 空闲处理非常适合实现跟踪数据输出。在此示例中，我使用了协作式 vanilla 内核的 QF_onIdle() 空闲回调（参见第 8 章第 8.2.4 节）。
- (2) 如第 7 章第 7.11.1 节末尾所述，QF_onIdle() 空闲回调在锁定中断时被调用，并且始终必须解锁中断。
- (3) QS 跟踪缓冲区输出仅在 QS 活动时执行，即当宏 Q_SPY 被定义时。
- (4) 检查 16550 UART 的发送保持寄存器空闲位。
- (5) 16550 UART 最多可接受 TX FIFO 深度个字节（通常为 16）。
- (6) 临时变量 'b' 将保存 QS_getByte() 的返回值。请注意，它的宽度为 2 个字节。
- (7) 在调用 QS_getByte() 之前锁定中断。
- (8) 循环持续进行，直到 TX FIFO 中有空间。
- (9) 调用 QS_getByte() 函数以获取要传输的下一个跟踪字节。返回值 QS_EOD 表示数据结束。
- (10) 可以解锁中断。
- (11) 将跟踪字节写入发送保持寄存器。
- (12) TX FIFO 中少了一个可用字节。
- (13) 锁定中断以再次调用 QS_getByte()。
- (14) 在返回给调用者之前解锁中断。

### 面向块的接口：QS_getBlock()

QS 还提供了一种替代的面向块的接口，用于一次获取一块连续数据。QS 提供了 QS_getBlock() 函数，用于此类面向块的接口。QS_getBlock() 的签名如清单 11.3(39) 所示。此类面向块的接口对于 DMA 类型传输非常有用。清单 11.9 展示了如何使用此函数的示例。

如果在调用时有任何字节可用，则该函数返回 QS 跟踪缓冲区内数据块起始位置的指针，并将块中连续字节的数量写入 pnBytes 指向的位置。*pNbytes 的值也用作输入，以限制调用者可接受的数据块最大大小。请注意，字节不会从跟踪缓冲区复制。

如果在调用函数时 QS 缓冲区中没有可用字节，则该函数返回 NULL 指针，并将 pnBytes 指向的值设置为零。

你不应假设在 QS_getBlock() 返回的数据块字节数少于 *pnBytes 的初始值后，QS 跟踪缓冲区就变为空。有时数据块靠近跟踪缓冲区末尾，你需要再次调用 QS_getBlock() 以获取“环绕”到 QS 数据缓冲区开头的其余数据。在 QS_getBlock() 向调用者返回内存块后，调用者必须在再次调用 QS_getBlock() 之前传输返回块中的所有字节。

> **注意**
>
> 函数 QS_getBlock() 不会在内部锁定中断，且不可重入。你应始终设计软件，使 QS_getBlock() 在锁定中断时调用。

```
Listing 11.9 Using QS_getBlock() to output data to a 16550-compatible UART
(1) void QF_onIdle(void) { /* called with interrupts LOCKED */
(2)     QF_INT_UNLOCK(dummy); /* always unlock interrupts */
(3)     #ifdef Q_SPY
(4)     if ((inportb(uart_base + 5) & (1 << 5)) != 0) { /* THR Empty? */
(5)         uint8_t fifo = UART_16550_TXFIFO_DEPTH; /* 16550 Tx FIFO depth */
(6)         uint8_t const *block;
```





```
(7)     QF_INT_LOCK(dummy);
(8)     block = QS_getBlock(&fifo);    /* try to get next block to transmit */
(9)     QF_INT_UNLOCK(dummy);
(10)    while (fifo != 0) {            /* any bytes in the block? */
(11)        outportb(1_uart_base + 0, *block++);
    }
#endif
}
```

- (1) 空闲处理非常适合用于实现跟踪数据输出。在本示例中，我使用协作式标准内核的 `QF_onIdle()` 空闲回调（参见第 8 章第 8.2.4 节）。

- (2) 如第 7 章第 7.11.1 节末尾所述，`QF_onIdle()` 空闲回调在中断锁定的情况下被调用，并且始终必须解锁中断。

- (3) QS 跟踪缓冲区输出仅在 QS 处于活动状态时执行，即当宏 `Q_SPY` 被定义时。

- (4) 检查 16550 UART 的发送保持寄存器空位。

- (5) 16550 UART 最多可接受 TX FIFO 深度的字节数（通常为 16 字节）。

- (6) 临时指针 'block' 将保存 `QS_getBlock()` 的返回值。

- (7) 在调用 `QS_getBlock()` 之前锁定中断。

- (8) 调用 `QS_getBlock()` 函数以获取要传输的连续跟踪数据块。

- (9) 可以解锁中断。

- (10) 只要 TX FIFO 中有空间，循环就会继续。

- (11) 跟踪字节被写入发送保持寄存器。

#### 11.3.8 字典跟踪记录

在将应用程序镜像编译并加载到目标设备之后，关于对象名称、函数名称和信号名称的符号信息会从代码中剥离。因此，如果你希望 QSPY 主机驻留组件可以使用符号信息，就需要以某种方式将其提供给软件跟踪系统。

QS 提供专门用于将目标代码的符号信息包含在跟踪本身中的特殊跟踪记录。跟踪中为 QSPY 主机应用程序包含的字典记录，很像传统单步调试器的目标文件中嵌入的符号信息。

生成跟踪时，字典跟踪记录并非绝对必需，这就像目标文件中的符号信息并非绝对必需用于调试代码一样。但是，在两种情况下，符号信息的可用性都能大大提高使用软件跟踪或调试器的工作效率。

QS 支持三种类型的字典跟踪记录：对象字典、函数字典和信号字典。以下小节将详细介绍这些类型。

> 注意
>
> 与所有 QS 跟踪记录一样，字典跟踪记录是在代码的关键部分中生成的，即在将数据插入 QS 跟踪缓冲区期间锁定中断。此外，在解锁中断后，回调函数 QS_onFlush() 会在每个字典记录结束时被调用。此回调函数通常会忙等待，直到所有数据都发送到主机，这可能需要相当长的时间。出于这个原因，字典条目应仅在系统初始化期间生成，此时实时约束尚未适用。

### 对象字典

对象字典由宏 QS_OBJ_DICTIONARY() 生成，该宏将内存中对象的地址与其符号名称关联。清单 11.19 和 11.20 提供了使用此宏的一些示例。QS_OBJ_DICTIONARY() 宏只接受一个参数，即对象的地址，并在内部使用“字符串化”预处理运算符将提供的参数转换为 C 字符串。因此，你应该使用命名有意义的持久对象（例如 al_table 或 al_philo[3]）来调用 QS_OBJ_DICTIONARY() 宏，而不要使用通用指针（例如 C++ 中的“me”或“this”），因为后者在跟踪中识别对象名称时帮助不大。

表 11.2 列出了你可以提供的对象字典，用于为 QSPY 数据输出提供所需的符号信息。请注意，QS 通过内存池管理的内存缓冲区来标识内存池，因为实际的内存池对象被埋在 QF 框架内部，应用程序开发人员无法访问。此外，事件队列由队列管理的环形缓冲区来标识，而不是由队列对象本身标识。

| 对象类型 | 示例 | QS 记录 |
| :--- | :--- | :--- |
| 状态机 | QS_OBJ_DICTIONARY (&l_table); 参见清单 11.19(3) | QS_QEP_STATE_EMPTY, QS_QEP_STATE_ENTRY, QS_QEP_STATE_EXIT, QS_QEP_STATE_INIT, QS_QEP_INIT_TRAN, QS_QEP_ENTER_TRAN, QS_QEP_EXIT_TRAN, QS_QEP_TRAN, QS_QEP_IGNORED |
| 活动对象 | QS_OBJ_DICTIONARY (&l_philo[0]); 参见清单 11.20(4) | QS_QF_ACTIVE_ADD, QS_QF_ACTIVE_REMOVE, QS_QF_ACTIVE_SUBSCRIBE, QS_QF_ACTIVE_UNSUBSCRIBE, QS_QF_ACTIVE_POST_FIFO, QS_QF_ACTIVE_POST_LIFO, QS_QF_ACTIVE_GET, QS_QF_ACTIVE_GET_LAST |
| 内存池¹ | QS_OBJ_DICTIONARY (&l_smlPoolSto); 参见清单 11.16(7) | QS_QF_MPOOL_INIT, QS_QF_MPOOL_GET, QS_QF_MPOOL_PUT |
| 事件队列² | QS_OBJ_DICTIONARY (&l_philoQueueSto[0]); 参见清单 11.16(9) | QS_QF_EQUEUE_INIT, QS_QF_EQUEUE_POST_FIFO, QS_QF_EQUEUE_POST_LIFO, QS_QF_EQUEUE_GET, QS_QF_EQUEUE_GET_LAST |
| 定时事件 | QS_OBJ_DICTIONARY (&l_philo[0].timeEvt); 参见清单 11.20(5) | QS_QF_TICK, QS_QF_TIMEEVT_ARM, QS_QF_TIMEEVT_AUTO_DISARM, QS_QF_TIMEEVT_DISARM_ATTEMPT, QS_QF_TIMEEVT_DISARM, QS_QF_TIMEEVT_REARM, QS_QF_TIMEEVT_POST, QS_QF_TIMEEVT_PUBLISH |

¹内存池由池管理的内存缓冲区引用。
²事件队列由队列管理的环形缓冲区引用。

对象字典记录与 QS 本地过滤器密切相关（参见第 11.3.5 节）。两种设施始终使用相同的约定。例如，特定内存池的本地过滤器是通过 QS_FILTER_MP_OBJ() 宏选择的，该宏接受内存池管理的内存缓冲区指针。同样，特定事件队列的本地过滤器是通过 QS_FILTER_EQ_OBJ() 宏选择的，该宏接受事件队列管理的环形缓冲区指针。

### 函数字典

函数字典由宏 QS_FUN_DICTIONARY() 生成，该宏将内存中函数的地址与其符号名称关联。清单 11.19 (4-6) 提供了使用此宏的示例。函数字典的主要目的是为状态处理程序函数提供符号名称。

QS_FUN_DICTIONARY() 宏只接受一个参数：函数的地址，并在内部使用“字符串化”预处理运算符将提供的参数转换为 C 字符串。

### 信号字典

信号字典由宏 QS_SIG_DICTIONARY() 生成，该宏将事件信号的数值和状态机对象与信号的符号名称关联。

使用信号值和状态机对象而不是仅使用信号值的原因是，仅凭信号值不足以唯一标识符号信号。只有全局发布的信号需要在系统范围内唯一。其他仅在本地使用的信号，对于系统中不同的状态机可能具有完全不同的含义。

QS_SIG_DICTIONARY() 宏接受两个参数：信号的数值和状态机对象的地址。该宏在内部使用“字符串化”预处理运算符将提供的信号参数转换为字符串。状态机对象不会转换为字符串，因此你使用的实际变量名无关紧要。

清单 11.19(7-10) 提供了使用 QS_SIG_DICTIONARY() 宏的示例。清单 11.19(7-9) 显示了如何指定与多个状态机关联的全局发布信号。在这种情况下，你将 NULL 指定为状态机对象。相比之下，清单 11.19(10) 显示了本地信号 TIMEOUT_SIG 的字典条目。此信号仅与哲学家状态机关联。





### 11.3.9 应用程序特定的 QS 跟踪记录

应用程序特定的 QS 记录允许你从应用程序级代码生成跟踪信息。你可以将应用程序特定的记录视为 printf() 的等价物，但开销要小得多。清单 11.10 显示了一个应用程序特定的 QS 记录示例。

```
Listing 11.10 Example of an application-specific trace record

QS_BEGIN(MY_QS_RECORD, myObjectPointer)    /* trace record begin */
QS_STR("Hello");                            /* string data element */
QS_U8(3, n);                                /* uint8_t data, 3-decimal digits format */
...                                         /* QS data */
QS_MEM(buf, sizeof(buf));                   /* memory block of a given size */
QS_END()                                    /* trace record end */
```

在大多数情况下，应用程序特定的记录都用 QS_BEGIN() / QS_END() 宏对括起来。这对宏在每条记录开始时锁定中断，在结束时解锁（参见第 11.3.3 节）。偶尔，你可能希望在已建立的临界区或 ISR 内生成跟踪数据。在这种情况下，你会使用 QS_BEGIN_NOLOCK() / QS_END_NOLOCK() 宏来避免临界区嵌套。

记录开始宏 QS_BEGIN() 接受两个参数。第一个参数（例如，MY_QS_RECORD）是枚举记录类型，用于全局开/关过滤器（第 11.3.5 节），并且是每条记录头的一部分。应用程序特定的记录类型必须以 QS_USER 值开头，以避免与已集成到 QP 组件中的预定义 QS 记录重叠。

第二个参数（例如，myObjectPointer）用于本地过滤器，它允许你选择性地仅记录特定的应用程序级对象。清单 11.21 显示了一个应用程序特定的跟踪记录示例，包括使用 QS_BEGIN() 宏的第二个参数。

> 注意
> 
> 如果你不想为给定的应用程序特定跟踪记录使用本地过滤器，可以将 NULL 作为 QS_BEGIN() 或 QS_BEGIN_NOLOCK() 宏的第二个参数。这样，无论应用程序特定本地过滤器的设置如何，都将始终生成跟踪记录。

QS_BEGIN() / QS_END() 宏之间夹杂着你想要存储在跟踪记录中的数据元素。生成数据元素的宏如清单 11.3(17-23) 所示。支持的数据元素包括 8 位、16 位和 32 位的有符号和无符号整数；32 位和 64 位的浮点数；以空结尾的字符串；以及可变大小的内存块。还提供了用于插入平台相关元素的特殊宏，例如事件信号、对象指针和函数指针。对于这些可配置或平台特定的数据元素，QS 仅记录给定平台所需的最少字节数。

![](img/7492738fd56bd2632c3f3134e0cf0873_612_0.png)

图 11.5：清单 11.10 中应用程序特定跟踪记录的编码（为清晰起见，省略了转义字节）。

支持任意跟踪记录面临的最大挑战在于，主机驻留组件（QSPY 应用程序）“不知道”此类记录的结构，因此数据类型信息必须与数据本身一起存储。图 11.5 显示了清单 11.10 中应用程序特定跟踪记录的编码。应用程序特定的跟踪记录（如同所有 QS 记录一样）以序列号和记录 ID 开头（参见第 11.3.6 节）。每条应用程序特定的跟踪记录还紧跟在记录 ID 之后包含时间戳。时间戳使用的字节数可通过宏 QS_TIME_SIZE 进行配置。在时间戳之后，你会看到数据元素，例如 "Hello" 字符串、无符号字节 'n'、一些其他数据，最后是一个内存块。这些数据元素中的每一个都以格式字节开头，该字节实际上同时包含数据类型信息（在低半字节中）和显示该元素的格式宽度（在高半字节中）。例如，数据元素 QS_U8 (3, n) 会导致值 'n' 被编码为具有 3 位十进制数字格式宽度的 uint8_t。允许的最大格式宽度为 15 位十进制数字。

如清单 11.10 所示，你可以在应用程序特定的记录中以任意顺序放置多种类型的许多数据元素。唯一的限制是完整的记录必须适合 QS 跟踪缓冲区。当然，你还应该避免使用大的跟踪记录，以保持临界区简短（QS 记录始终在代码的临界区中放入缓冲区）。此外，你可能希望节省缓冲区空间。

### 11.3.10 移植和配置 QS

在应用程序中使用 QS 时，你有责任将 QS 适配到你选择的 CPU、编译器和内核/RTOS。这种适配称为移植。随本书附带的代码包含了针对 80x86（原生、QK、QK、C/OS-II 和 Linux）以及 Cortex-M3（原生和 QK 内核）的 QS 移植和应用程序示例。

QS 移植的源代码组织方式与第 8 章中描述的 QP 组件的任何其他移植相同。QS 平台特定代码仅由 qs_port.h 和通常定义在应用程序的板级支持包（bsp.c）中的 QS 回调函数组成。清单 11.11 显示了针对 80x86、QK/DOS、大内存模型的 qs_port.h 头文件示例。第 11.6 节提供了 QS 回调函数的示例，例如 QS_onInit()、QS_onCleanup()、QS_onFlush() 和 QS_onGetTime()。

```
Listing 11.11 QS port header file for 80x86, QK/DOS, large memory model (<qp>\qp\ports\80x86\qk\tcpp101\1\qp_port.h)

#ifndef qs_port_h
#define qs_port_h

(1) #define QS_OBJ_PTR_SIZE 4
(2) #define QS_FUN_PTR_SIZE 4
(3) #define QS_TIME_SIZE 4

(4) #include "qp_port.h" /* use QS with QF */
(5) #include "qs.h" /* QS platform-independent public interface */

#endif /* qs_port.h */
```

- 宏 QS_OBJ_PTR_SIZE 指定特定平台上对象指针的大小（以字节为单位）。
- 宏 QS_FUN_PTR_SIZE 指定特定平台上函数指针的大小（以字节为单位）。
- 宏 QS_TIME_SIZE 配置 QS 时间戳 QTimeCtr 的大小（以字节为单位）（另请参见清单 11.3(43)）。
- 如果 QS 与 QF 实时框架一起使用，则会包含 QF 移植头文件 qf_port.h。

> **注意**
> 
> 当 QS 与 QF 结合使用时，QS 临界区与 qf_port.h 头文件中定义的相同。但是，QS 也可以仅与 QEP 组件一起使用，甚至可以完全独立使用。在这些情况下，QS 必须通过定义宏 QS_INT_KEY_TYPE、QS_INT_LOCK() 和 QS_INT_UNLOCK() 来提供其自身的、独立的临界区机制（参见第 11.3.3 节）。

- 平台无关的 qs.h 头文件必须始终包含在 qf_port.h 头文件中。

### 11.4 QSPY 主机应用程序

如第 11.2 节所述，Quantum Spy 软件跟踪系统的主机驻留组件是 QSPY 主机应用程序。QSPY 是一个简单的控制台应用程序，没有任何花哨的 GUI，因为其目的是仅提供 QS 数据解析、存储和导出到 MATLAB 等强大工具。QSPY 从设计之初就是平台中立的。该应用程序使用可移植的 C++ 编写，并提供了适用于 Linux 和 Windows 的各种编译器的移植版本。

QSPY 易于适应各种目标-主机通信链路。开箱即用，QSPY 主机应用程序支持串行（RS232）、TCP/IP 和文件通信链路。添加其他通信链路很容易，因为数据链路仅通过通用硬件抽象层（HAL）访问。

QSPY 应用程序接受多个命令行参数来配置数据链路和所有目标依赖项，例如指针大小、信号大小等。这意味着单个 QSPY 主机应用程序可以处理来自任何嵌入式目标的数据。该应用程序已在广泛的 8 位、16 位或 32 位 CPU 上进行过测试。





QSPY 向屏幕提供简单、整合的、人类可读的文本输出。如果 QS 跟踪数据包含字典跟踪记录（参见第 11.3.8 节），QSPY 应用此符号信息来输出对象、信号和状态的提供标识符。否则，QSPY 输出各种指针和信号的十六进制值。

最后，QSPY 可以以 MATLAB 可读的矩阵格式导出跟踪数据。提供了一个用于将 QSPY 跟踪数据导入 MATLAB 的特殊 MATLAB 脚本。一旦数据可在 MATLAB 矩阵中使用，就可以使用这个强大的工具方便地对其进行操作和可视化。

QSPY 附带电子格式的参考手册（参见第 11.6.6 节），其中包含所有命令行选项、人类可读格式和 MATLAB 接口的详细说明。

#### 11.4.1 安装 QSPY

QSPY 主机应用程序包含在本书随附代码的目录 `<qp>\qp\c\tools\qspy\` 中（适用于 QP/C），也包含在 `<qp>\qpcpp\tools\qspy\` 中（适用于 QP/C++）。这两个版本实际上是相同的，只是 QSPY for QP/C 包含 `qs.h` 头文件的 C 版本，而 QP/C++ 版本包含 `qs.h` 的 C++ 版本。清单 11.12 显示了安装 QS 组件后 QP 根目录的内容。

> 注意
> QSPY 主机应用程序包括头文件 `<qp>\qp\c\include\qs.h`。`qs.h` 头文件提供了 QS 目标驻留组件与 QSPY 主机驻留组件之间的链接。

```
Listing 11.12 QSPY 主机应用程序的源代码组织

<qp>\qp\c\          - QP/C 根目录 (<qp>\qp\cpp 用于 QP/C++)
+-- doxygen\        - 使用 Doxygen 生成的 QP/C 文档
|   +-- html\       - HTML 格式的 "QP/C 参考手册"
|   |   +-- index.html - "QP/C 参考手册" 的起始 HTML 页面（包含 "QSPY 参考手册"）
|   +-- ...         ...
+-- qpc.chm         - CHM 帮助格式的 "QP/C 参考手册"
(包含 "QSPY 参考手册")
+-- include\ - QP 平台无关头文件
|   +-- qsp.h - QS 平台无关头文件（由 QSPY 使用）
+-- tools\ - 工具目录
|   +-- qspy\ - QSPY 主机应用程序
|   |   +-- include\ - 平台无关的包含
|   |   +-- dict.h - 字典类头文件
|   |   +-- getopt.h - 命令行选项解析器
|   |   +-- hal.h - 硬件抽象层头文件
|   |   +-- qspy.h - QSPY 主机头文件
|   |   +-- qpp\ - 平台无关源代码 (C++)
|   |   |   +-- dict.cpp - 字典类实现
|   |   |   +-- getopt.c - 命令行选项解析器
|   |   |   +-- main.cpp - main() 入口点
|   |   |   +-- qspy.cpp - QSPY 解析器
|   +-- linux\ - Linux 版本的 QSPY
|   |   +-- gnu\ - GNU 编译器
|   |   |   +-- dbg\ - 调试构建目录
|   |   |   +-- rel\ - 发布构建目录
|   |   |   +-- com.cpp - Linux 的串行端口 HAL
|   |   |   +-- tcp.cpp - Linux 的 TCP/IP 端口 HAL
|   |   |   +-- Makefile - 用于构建 Linux 版 QSPY 的 make 文件
|   +-- win32\ - Win32 (Windows) 版本的 QSPY
|   |   +-- mingw\ - MinGW 编译器 (GNU)
|   |   |   +-- dbg\ - 调试构建目录
|   |   |   +-- rel\ - 发布构建目录
|   |   |   +-- qspy.exe - QSPY 可执行文件
|   |   |   +-- com.cpp - Win32 的串行端口 HAL
|   |   |   +-- tcp.cpp - Win32 的 TCP/IP 端口 HAL
|   |   |   +-- make.bat - 构建 QSPY 的简单批处理脚本
|   +-- vc2005\ - Visual C++ 2005 工具集
|   |   +-- Debug\ - 调试构建目录
|   |   +-- Release\ - 发布构建目录
|   |   |   +-- qspy.exe - QSPY 可执行文件
|   |   |   +-- com.cpp - Win32 的串行端口 HAL
|   |   |   +-- tcp.cpp - Win32 的 TCP/IP 端口 HAL
|   |   |   +-- qspy.sln - 用于构建 Win32 版 QSPY 的 Visual C++ 解决方案
|   +-- matlab\ - MATLAB 脚本
|   |   +-- qspy.m - 将 QS 数据导入 MATLAB 的 MATLAB 脚本
|   |   +-- dpp.spy - DPP 应用程序的 QS 二进制文件示例
|   |   +-- philo_timing.m - 用于为 DPP 示例生成时序图的示例 MATLAB 脚本
```

#### 11.4.2 从源代码构建 QSPY 应用程序

QSPY 源代码采用可移植 C++ 编写，已提供 Windows 和 Linux 移植版（参见清单 11.12）。请注意，QSPY 主机应用程序通过头文件 `<qp>\qpc\include\qs.h` 与 QS 目标组件耦合，该头文件枚举了预定义的 QS 记录。

### 使用 Visual C++ 2005 为 Windows 构建 QSPY

QSPY 应用程序的 Win32 可执行文件位于文件 `<qp>\qpc\tools\qspy\win32\vc2005\Release\qspy.exe` 中。此可执行文件应可在任何 32 位 Windows 版本上运行。

如果要重新构建应用程序，目录 `<qp>\qpc\tools\qspy\win32\vc2005\` 包含用于构建 QSPY 应用程序的 Microsoft Visual C++ 2005 解决方案文件 `qspy.sln`。只需将解决方案文件加载到 Visual C++ 2005 IDE 中，然后按 F7 开始构建即可。

### 使用 MinGW 为 Windows 构建 QSPY

或者，您可以使用来自 www.mingw.org 的开源 MinGW（Minimalist GNU for Windows）工具集来构建 QSPY 可执行文件。目录 `<qp>\qpc\tools\qspy\win32\mingw\` 包含一个简单的批处理文件 `make.bat` 来构建 QSPY 应用程序。您可能需要修改批处理文件顶部的 MINGW 符号定义，将其指向安装 MinGW 工具集的位置。默认情况下，`make.bat` 在目录 `<qp>\qpc\tools\qspy\win32\mingw\dbg\` 中生成应用程序的调试版本。要生成发布版本，请向 `make.bat` 脚本添加 `'rel'` 参数（`make rel`）。发布版本将生成在发布目录中：`<qp>\qpc\tools\qspy\win32\mingw\rel\`。

### 为 Linux 构建 QSPY

目录 `<qp>\qpc\tools\qspy\linux\gnu\` 包含用于为 Linux 构建 QSPY 的 Makefile。默认情况下，Makefile 在目录 `<qp>\qpc\tools\qspy\linux\gnu\dbg\` 中生成应用程序的调试版本。要生成发布版本，请向 make 添加 `'rel'` 目标（`make rel`）。发布版本将生成在发布目录中：`<qp>\qpc\tools\qspy\linux\gnu\rel\`。

#### 11.4.3 调用 QSPY

QSPY 主机应用程序设计用于与所有可能的目标 CPU 和数据链路协同工作，这需要广泛的可配置性。例如，对于任何给定的目标 CPU，QSPY 应用程序必须“了解”对象指针、函数指针、事件信号、时间戳大小等的大小。您通过命令行参数将此信息提供给 QSPY，这些参数在表 11.3 以及“QSPY 参考手册”（参见第 11.6.6 节）中有所总结。请注意，选项区分大小写。

表 11.3: QSPY 命令行选项摘要

| 选项 | 示例 | 默认值 | 必须匹配 QP 宏 (QP 移植头文件) | 注释 |
|---|---|---|---|---|
| -h | -h | | | 帮助；打印选项摘要 |
| -q | -q | | | 安静模式（无 stdout 输出） |
| -o | -o qs.txt | | | 将输出生成到指定文件 |
| -s | -s qs.spy | | | 将二进制输入保存到指定文件；与 -f 不兼容 |
| -m | -m qs.mat | | | 将 MATLAB 输出生成到指定文件 |
| -c | -c COM2 | COM1 | | COM 端口选择；与 -t、-p、-f 不兼容 |
| -b | -b 115200 | 38400 | | 波特率选择；与 -t、-p、-f 不兼容 |
| -t | -t | | | TCP/IP 输入选择；与 -c、-b、-f 不兼容 |
| -p | -p 6602 | 6601 | | TCP/IP 服务器端口号，与 -c、-b、-f 不兼容 |
| -f | -f qs.spy | | | 文件输入选择；与 -c、-b、-t、-p 不兼容 |
| -T | -T 2 | 4 | QS_TIME_SIZE (qs_port.h) | 时间戳大小（字节）；有效值：1、2、4 |
| -O | -O 2 | 4 | QS_OBJ_PTR_SIZE (qs_port.h) | 对象指针大小（字节）；有效值：1、2、4 |
| -F | -F 2 | 4 | QS_FUN_PTR_SIZE (qs_port.h) | 函数指针大小（字节）；有效值：1、2、4 |
| -S | -S 2 | 1 | Q_SIGNAL_SIZE (qep_port.h) | 信号大小（字节）；有效值：1、2、4 |
| -E | -E 1 | 2 | QF_EVENT_SIZ_SIZE (qf_port.h) | 事件大小大小（字节）（即，保存事件大小的变量的大小）；有效值：1、2、4 |
| -Q | -Q 1 | 2 | QF_EQUEUE_CTR_SIZE (qf_port.h) | 队列计数器大小（字节）；有效值：1、2、4 |
| -P | -P 4 | 2 | QF_MPOOL_CTR_SIZE (qf_port.h) | 池计数器大小（字节）；有效值：1、2、4 |
| -B | -B 1 | 2 | QF_MPOOL_SIZ_SIZE (qf_port.h) | 块大小大小（字节）（即，保存内存块大小的变量的大小）；有效值 1、2、4 |
| -C | -C 4 | 2 | QF_TIMEEVT_CTR_SIZE (qf_port.h) | 时间事件计数器大小；有效值：1、2、4 |

调用 QSPY 时，您的主要关注点是精确匹配您正在使用的目标系统。表 11.3 的第四列列出了目标系统使用的配置宏以及定义这些宏的平台特定 QP 头文件。只有当 QP 宏与默认值不同时，才需要使用相应的 QSPY 命令行选项。QSPY 假定的默认值与 QP 中使用的默认值一致。





#### 注释

当您未将 QSPY 主机应用程序与 QS 目标组件匹配时，QSPY 应用程序将无法正确解析不匹配的跟踪记录，并开始生成以下错误：

- 028: Error xx bytes unparsed
- 014: Error -yy bytes unparsed

错误前面的数字表示无法解析的跟踪记录的记录 ID。

### 11.5 将跟踪数据导出到 MATLAB

QSPY 主机应用程序还可以将跟踪数据导出到 MATLAB，MATLAB 是一种流行的数值计算环境和高级技术编程语言。MATLAB 由 The MathWorks, Inc. 创建，允许轻松操作和绘制表示为矩阵的数据。

图 11.6 总结了 QSPY 主机应用程序与 MATLAB 之间的接口。该接口由 QSPY MATLAB 输出文件、qspy.m MATLAB 脚本以及脚本在当前 MATLAB 工作区中生成的 MATLAB 矩阵组成。以下各节将解释这些元素。

![](img/7492738fd56bd2632c3f3134e0cf0873_620_0.png)

图 11.6：将跟踪数据导出到 MATLAB。

### 11.5.1 使用 MATLAB 分析跟踪数据

当您使用 -m <file name> 选项调用 QSPY 时，QSPY 应用程序会生成指定名称的 MATLAB 可读文件，此外还会生成前一节讨论的人类可读格式。

MATLAB 输出文件是一个 ASCII 文件，包含为 MATLAB 格式化的所有跟踪记录。但是，MATLAB 文件中的各种跟踪记录仍然与在目标中生成时的顺序相同，尚未形成适当的 MATLAB 矩阵，而 MATLAB 矩阵是在 MATLAB 中表示数据的最自然方式。您可以在文件 <q>/qpc/examples/80x86/qk/tcp1101\\dpp\\dpp.mat 中找到 QSPY MATLAB 输出示例。

目录 <q>/qpc/tools/qspy/matlab/ 包含 MATLAB 脚本 qspy.m，该脚本读取 QSPY MATLAB 文件并将数据转换为当前工作区中的多个 MATLAB 矩阵。假设目录 <q>/qpc\\tools\\qspy\\matlab\\ 已包含在 MATLAB 路径中，您可以从 MATLAB 命令窗口按如下方式调用该脚本：

```
Q_FILE='<q>/qpc\\examples\\80x86\\qk\\tcp1101\\dpp\\dpp.mat'; qspy
```

变量 Q_FILE 设置为 QSPY MATLAB 文件的文件名。请注意，qspy.m 脚本故意不是 MATLAB 函数，因为其主要目的是用矩阵填充当前工作区，这些矩阵在脚本执行完毕后仍然存在，而这是在单独的临时工作区中运行的函数无法实现的。

此时，您已将所有数据方便地表示为 MATLAB 矩阵。填充矩阵后，qspy.m 脚本执行 'whos' 命令以显示创建的对象。带有 Q_ 前缀的矩阵包含按时间排序的跟踪数据。所有 MATLAB 矩阵均在“QSPY 参考手册”中有记录，该手册以电子格式提供，随本书附带的代码一起提供（参见第 11.6.6 节）。

仅为了演示您可以用数据做什么，图 11.7 显示了 DPP 应用程序中所有哲学家状态机的时序图。

图 11.7 中显示的图表是通过运行 <q>/qpc/tools/qspy/matlab/ 目录中提供的脚本 philo_timing.m 生成的。假设该目录在 MATLAB 路径中，您只需在 MATLAB 提示符下键入脚本名称：

```
> philo_timing
```

philo_timing.m 脚本显示了由运行 qspy.m 脚本生成的 MATLAB 矩阵 Q_STATE 中的数据。Q_STATE 矩阵包含所有状态机信息。第 11.5.4 节解释了如何生成此图。

![](img/7492738fd56bd2632c3f3134e0cf0873_622_0.png)

图 11.7：MATLAB 图，显示从 QS 跟踪数据生成的五位哲学家的时序图。垂直轴表示状态“thinking”（最低）、“hungry”（中间）和“eating”（顶部）。

### 11.5.2 MATLAB 输出文件

QSPY MATLAB 文件采用 ASCII 格式，清单 11.13 显示了从 DPP 应用程序生成的 QSPY MATLAB 文件片段（另请参见第 11.2.1 节）。

```
Listing 11.13 Fragment of the QSPY MATLAB file for the DPP application

: . . . .
62 Philo_initial= 308543675;
62 Philo_thinking= 308544589;
62 Philo_hungry= 308544835;
62 Philo_eating= 308545073;
60 HUNGRY_SIG=
8 382343546};
62 TIMEOUT_SIG[ 10] 382343546];
12
3 382343546 4 382343546
50 0 64 64
51 0 64 64
32 0 382343694 382343546 9 0
1 382343546 308544589
4 0 382343546 308544589
....
33 382344192 382344044
37 528197 382344192 10 382344044
14 582808 10 382344044 0 0 0 5 5
33 382343860 382343712
37 528222 382343860 10 382343712
14 528234 10 382343712 0 0 0 5 5
42 528249 1 255
17 528262 10 382344044 0 0
28 528276 3 8
24 528287 382343384 9 9
14 528299 8 382344376 1 0 5 5
27 528312 8 382344376 1 1
28 528333 4 4
24 528343 382343384 8 8
26 528355 4 1
14 528367 4 382344210 1 1 5 5
14 528379 4 382344044 1 2 5 5
14 528391 4 382343878 1 3 5 5
14 528403 4 382343712 1 4 5 5
14 528415 4 382343546 1 5 5 5
....
```

QSPY MATLAB 文件以可移植 ASCII 格式存储，以实现跨平台可移植性，但其实并非旨在人类可读。清单 11.13 的目的仅仅是演示数据大多是数值，唯一的例外是“字典”条目，这些条目实际上存储为 MATLAB 命令。

清单 11.13 所示的 MATLAB 输出文件包含为 MATLAB 格式化的所有跟踪记录。但是，此阶段的各种记录仍然与在目标中生成时的顺序相同，尚未形成适当的 MATLAB 矩阵，而 MATLAB 矩阵是在 MATLAB 中表示数据的最自然方式。

### 11.5.3 MATLAB 脚本 qspy.m

MATLAB 脚本 qspy.m 位于目录 <qp>/qpc/tools/qspy\matlab\ 中，旨在读取 QSPY MATLAB 文件并将不同的记录排序到各种 MATLAB 矩阵中，以便后续分析。在第 11.5.1 节中，我描述了如何从 MATLAB 调用该脚本。在此，我讨论 qspy.m 脚本本身，该脚本在清单 11.14 中显示。

```
Listing 11.14 Script qspy.m for Importing QSPY trace data to MATLAB
(1) % the string Q_FILE must be defined
(2) fid = fopen(Q_FILE, 'r');
    if fid == -1
(3)     error('file not found')
    end
(4) Q_STATE = [ ]; % state entry/exit, init, tran, internal tran, ignored
    Q_EQUEUE = [ ]; % Q_EQUEUE
    MPOOL = [ ]; % MPool
    Q_NEW = [ ]; % new/gc
    Q_ACTIVE = [ ]; % active add/remove, subscribe/unsubscribe
    Q_PUB = [ ]; % publish/publish attempt
    Q_TIME = [ ]; % time event arm/disarm/rearm, clock tick
    Q_INT_LOCK = [ ]; % interrupt locking/unlocking
    Q_ISR_LOCK = [ ]; % ISR entry/exit
    Q_MUTEX = [ ]; % QK mutex locking/unlocking
    Q_SCHED = [ ]; % QK scheduler events
    Q_TOT = 0; % total number of records processed
(5) while feof(fid) == 0
    line = fgetl(fid);
    Q_TOT = Q_TOT+1;
(6) rec = sscanf(line, '%d', 1); % extract the record type
(7) switch rec % discriminate based on the record type
    % QEP trace records
(8) case 1 % QS_QEP_STATE_ENTRY
    Q_STATE(size(Q_STATE,1)+1,:) = ...
    [NaN 1 sscanf(line, '%*u %u %u %u', NaN 1)];
    case 2 % QS_QEP_STATE_EXIT
    Q_STATE(size(Q_STATE,1)+1,:) = ...
    [NaN 2 sscanf(line, '%*u %u %u %u', NaN 1)];
    case 3 % QS_QEP_STATE_INIT
    Q_STATE(size(Q_STATE,1)+1,:) = ...
    [NaN 3 sscanf(line, '%*u %u %u %u', 1)];
    case 4 % QS_QEP_INIT_TRAN
    tmp = sscanf(line, '%*u %u %u %u');
    Q_STATE(size(Q_STATE,1),1,:) = ...
case 5 % QS_QEP_INTERN_TRAN
Q_STATE(size(Q_STATE,1)+1,:) = ...
[sscanf(line,'%*u %u %u %u')' NaN 1];

case 6 % QS_QEP_TRAN
Q_STATE(size(Q_STATE,1)+1,:) = ...
[sscanf(line,'%*u %u %u %u') 1];

case 7 % QS_QEP_IGNORED
Q_STATE(size(Q_STATE,1)+1,:) = ...
[sscanf(line,'%*u %u %u %u')' NaN 0];

% QF trace records
case 10 % QS_QF_ACTIVE_ADD
tmp = sscanf(line,'%*u %u %u %u');
Q_ACTIVE(size(Q_ACTIVE,1)+1,:) = [tmp(1) NaN tmp(2) tmp(3) 1];
...

% Miscellaneous QS records
case 60 % QS_SIG_DICTIONARY
eval(line(5:end));

case 61 % QS_OBJ_DICTIONARY
eval(line(5:end));

case 62 % QS_FUN_DICTIONARY
eval(line(5:end));

::
% User records
(9) ...
end
end

% cleanup ...
(10) fclose(fid);
clear fid;
clear line;
clear rec;
clear tmp;

% display status information...
(11) Q_TOT
(12) who
```





#### 11.5.4 由 `qspy.m` 生成的 MATLAB 矩阵

- (1) 这是一个简单的 MATLAB 脚本，而不是 MATLAB 函数，因为 `qspy.m` 的主要目的是创建在脚本结束后仍 _保留_ 在工作区中的新数据，以便你可以将其用于进一步计算。（MATLAB 函数在单独的工作区中运行，该工作区在函数返回后会消失。）
- (2) 变量 `Q_FILE` 包含 QSPY MATLAB 文件的名称，必须在启动 `qspy.m` 脚本之前定义。
- (3) 指定的 MATLAB 文件必须存在。
- (4) QSPY MATLAB 矩阵被清空，以便填充跟踪数据。
- (5) 整个 MATLAB 文件逐行处理。
- (6) 每行的第一个数字是 QS 记录类型（参见清单 11.3(2)）。
- (7) `switch` 语句根据记录类型进行区分。
- (8) 不同的 case 语句读取特定的记录类型，并将数据放入“QSPY 参考手册”中描述的 MATLAB 矩阵。
- (9) 在这里，你可以扩展脚本以包含用户特定的（你的）跟踪记录。
- (10) 在此部分中，临时数据被清理（这是一个简单的脚本，而不是函数）。
- (11,12) 显示记录总数和当前工作区的内容。

`qspy.m` 脚本生成 11 个 MATLAB 矩阵（参见清单 11.14）。这些矩阵中的每一个都包含不同组的相关 QS 跟踪记录。“QSPY 参考手册”以电子形式提供于本书附带的代码中（参见第 11.6.6 节），包含了 `qspy.m` 脚本生成的所有 MATLAB 矩阵的文档。这里我只给出一个示例，即矩阵 `Q_STATE`，它存储与系统中状态机活动相关的所有 QS 记录。表 11.4 总结了 QS 记录如何存储在 `Q_STATE` 矩阵中。

按照 MATLAB 约定，时间戳、事件信号等不同变量被放入列中，允许观察值沿行变化。

#### 表 11.4: 由 qspy.m 脚本生成的 Q_STATE 矩阵 (N-by-6)

| MATLAB 索引 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| QS 记录 | 时间戳 | 信号 | 状态机对象 | 源状态 | 新状态 | 事件已处理 |
| QS_QEP_STATE_ENTRY | NaN | 1 | √² | √ | NaN | 1 |
| QS_QEP_STATE_EXIT | NaN | 2 | √² | √ | NaN | 1 |
| QS_QEP_STATE_INIT | NaN | 3 | √² | √ | √ | 1 |
| QS_QEP_STATE_INIT_TRAN | √ | 3 | √² | NaN | √ | 1 |
| QS_QEP_STATE_INTERN_TRAN | √ | √¹ | √² | √ | NaN | 1 |
| QS_QEP_STATE_TRAN | √ | √¹ | √² | √ | √ | 1 |
| QS_QEP_STATE_IGNORED | √ | √¹ | √² | √ | NaN | 0 |

1 有效用户信号大于 3。
2 按继承关系，活动对象也是状态机对象。

因此，由六个变量的 N 个时间样本组成的数据集存储在大小为 N-by-6 的矩阵中。矩阵给定单元格中的对勾 ‘√’ 表示来自 QSPY 文件的可用数据。其他值表示由 qspy.m 脚本添加的数据，以填充所有矩阵单元格并允许明确识别跟踪记录。例如，以下六个索引矩阵从矩阵中明确选择 QS 跟踪记录：

| QS 记录 | MATLAB 索引矩阵 |
|---|---|
| QS_QEP_STATE_ENTRY | Q_STATE(:,2) == 1 |
| QS_QEP_STATE_EXIT | Q_STATE(:,2) == 2 |
| QS_QEP_STATE_INIT | Q_STATE(:,2) == 3 |
| QS_QEP_STATE_INIT_TRAN | isnan(Q_STATE(:,4)) |
| QS_QEP_STATE_INTERN_TRAN | Q_STATE(:,2) > 3 & isnan(Q_STATE(:,5)) |
| QS_QEP_STATE_TRAN | Q_STATE(:,2) > 3 & ~isnan(Q_STATE(:,5)) |
| QS_QEP_STATE_IGNORED | ~Q_STATE(:,6) |

作为使用矩阵 Q_STATE 中包含的信息的示例，请考虑图 11.7 中显示的哲学家活动对象的时序图。这些时序图是使用清单 11.15 中显示的脚本 philo_timing.m 生成的。

```
Listing 11.15 MATLAB script philo_timing.m that generates timing diagrams shown in Figure 11.7
(1) t=Q_STATE(:,2)>& ~isnan(Q_STATE(:,5)) & QS_QEP_STATE_TRAN
(2) o=Q_STATE(:,3) == 1_philo_0_.
(3) subplot(5,1,1); stairs(Q_STATE(o & t,1),Q_STATE(o & t,5),'r')
o=Q_STATE(:,3) == 1_philo_1_.
subplot(5,1,2); stairs(Q_STATE(o & t,1),Q_STATE(o & t,5),'r')
o=Q_STATE(:,3) == 1_philo_2_.
subplot(5,1,3); stairs(Q_STATE(o & t,1),Q_STATE(o & t,5),'r')
o=Q_STATE(:,3) == 1_philo_3_.
subplot(5,1,4); stairs(Q_STATE(o & t,1),Q_STATE(o & t,5),'r')
o=Q_STATE(:,3) == 1_philo_4_.
subplot(5,1,5); stairs(Q_STATE(o & t,1),Q_STATE(o & t,5),'r')
xlabel('time stamp'); zoom on
```

- (1) 索引矩阵 't' 仅选择 Q_STATE 矩阵中对应状态转换（QS_QEP_STATE_TRAN 跟踪记录）的行。转换所用的条件是：信号 >3（用户定义的信号）且新状态可用（不是 NaN）。
- (2) 索引矩阵 'o'（对象）仅选择哲学家 0 状态机对象。此行代码使用了字典条目 1_philo_0_。
- (3) 哲学家 0 的时序图是使用索引矩阵 't' 和 'o' 绘制的。
- (4) 为哲学家 1、2、3 和 4 状态机对象创建了索引矩阵 'o'，并绘制了这些对象的时序图。

显然，这个简短的演示只是触及了可能性的表面。有关其他 MATLAB 矩阵的描述，请参阅“QSPY 参考手册”。其余部分是 MATLAB。

### 11.6 向 QP 应用程序添加 QS 软件跟踪

在本节中，我将向你展示如何向 DPP 应用程序添加 QS 软件跟踪，我之前已在本章开头（第 11.2.1 节）将其用作软件跟踪会话的示例。

带有 QK 抢占式内核的 80x86 DPP 示例演示了 QS 与所有 QP 组件（QEP、QF 和 QK）的用法。该示例位于目录 <qp>\qp\examples\80x86\qk\tcpp101\1\dpp> 中。你可以通过将 DPP-SPY.PRJ 项目加载到 Turbo C++ IDE 中来重建“Spy”配置。该应用程序链接到位于目录 <qp>\qp\ports\80x86\qk\tcpp101\1\spy\ 中的 QP 库的“Spy”版本。

The DPP example demonstrates all aspects of QS setup. In particular it demonstrates how to the QS trace data over a serial port (UART) and how to timestamp QS records with submicrosecond precision using the 8254 timer/counter found in every x86-based PC.

### 11.6.1 初始化 QS 并设置过滤器

```c
Listing 11.16 Initialization of QS, setting up the filters, and generating dictionary entries (file <qp>\qp\examples\80x86\qk\tcpp101\1\dpp\main.c).

(1) #include "qp_port.h"
#include "dpp.h"
#include "bap.h"

/* Local-scope objects ---------------------------------------------------*/
static QEvent const *l_tableQueueSto[N_PHILO];
static QEvent const *l_philoQueueSto[N_PHILO][N_PHILO];
static QSubscrList l_subscrSto[MAX_PUB_SIG];

static void SmallEvent(
    void *min_size;
    TableEvt te;
    /* other event types to go into this pool */
} l_smallPoolSto[2 * N_PHILO];    /* storage for the small event pool */

/* ....................................................................*/
int main(int argc, char *argv[]) {
    uint8_t n;
    Philos_ctor();                 /* instantiate all Philosopher active objects */
    Table_ctor();                  /* instantiate the Table active object */

(2)  BSP_init(argc, argv);     /* initialize the BSP (including QS) */
     QF_init();                /* initialize the framework and the underlying RT kernel */

(3)  QS_FILTER_ON(QS_ALL_RECORDS);       /* setup the QS filters ... */
(4)  QS_FILTER_OFF(QS_QF_INT_LOCK);
(5)  QS_FILTER_OFF(QS_QF_INT_UNLOCK);
(6)  QS_FILTER_OFF(QS_QF_SCHEDULE);
                               /* provide object dictionaries... */
(7)  QS_OBJ_DICTIONARY(1_amplPoolSto);
(8)  QS_OBJ_DICTIONARY(l_tableQueueSto);
(9)  QS_OBJ_DICTIONARY(l_philoQueueSto[0]);
     QS_OBJ_DICTIONARY(l_philoQueueSto[1]);
     QS_OBJ_DICTIONARY(l_philoQueueSto[2]);
     QS_OBJ_DICTIONARY(l_philoQueueSto[3]);
     QS_OBJ_DICTIONARY(l_philoQueueSto[4]);

     QF_psInit(l_subscrSto, Q_DIM(l_subscrSto)); /* init publish-subscribe */
                               /* initialize event pools ... */
     QF_poolInit(l_smlPoolSto, sizeof(l_smlPoolSto), sizeof(l_smlPoolSto[0]));

     for (n = 0; n < N_PHILO; ++n) {   /* start the active objects... */
         QActive_start(AO_Philo[n], (uint8_t)(n + 1),
                       l_philoQueueSto[n], Q_DIM(l_philoQueueSto[n]),
                       (void *)0, 0, (QEvent *)0);
     }
     QActive_start(AO_Table, (uint8_t)N_PHILO + 1,
                   l_tableQueueSto, Q_DIM(l_tableQueueSto),
                   (void *)0, 0, (QEvent *)0);

     QF_run();                 /* run the QF application */
     return 0;
}
```

- (1) 启用 QS 跟踪时（即定义了宏 Q_SPY），头文件 qp_port.h 包含 QS 主动接口 qs.h（参见清单 11.3）。
- (2) BSP 初始化也会初始化 QS（参见清单 11.17）。
- (3) 初始化后立即，所有 QS 全局过滤器均被禁用。在此我启用所有全局过滤器。
- (4-6) 我禁用高容量跟踪记录，以避免 QS 跟踪缓冲区溢出（参见第 11.3.7 节）。





(7-9) 我为本模块中定义的所有局部作用域对象提供对象字典条目（参见第 11.3.8 节）。请注意，我需要在此处执行此操作，因为这些对象仅在此翻译单元中已知。

#### 11.6.2 定义平台特定的 QS 回调

清单 11.17 显示了 QK/DOS 的平台特定 QS 回调函数。QS 跟踪使用标准 16550 UART（COM1-COM4）之一以 115200 波特率进行数据输出。我将 QS 时间戳（QS_onGetTime() 回调）的讨论推迟到下一节。

```c
Listing 11.17 QS callbacks in the board support package (file <qp>\qp\examples\80x86\qk\tcp101\1\dpp\bsp.c)

#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"
...

/* Local-scope objects ********************************************************/
#ifdef Q_SPY
static uint16_t l_uart_base; /* QS data uplink UART base address */
...
#define UART_16550_TXFIFO_DEPTH 16
#endif

...
/* ... ************************************************************************/
void BSP_init(int argc, char *argv[]) {
char const *com = "COM1";
uint8_t n;

if (argc > 1) {
l_delay = atoi(argv[1]); /* set the delay counter for busy delay */
}
if (argc > 2) {
com = argv[2];
(void)com; /* avoid compiler warning if Q_SPY not defined */
}
(1) if (QS_INIT(com)) { /* initialize QS */
(2) Q_ERROR();
}
...
/* ... ************************************************************************/
(3) void QK_onIdle(void) {
#ifdef Q_SPY
    if ((inportb(l_uart_base + 5) & (1 << 5)) != 0) {    /* Tx FIFO empty? */
        uint16_t fifo = UART_16550_TXFIFO_DEPTH;    /* 16550 Tx FIFO depth */
        uint8_t const *block;
        QF_INT_LOCK(dummy);
        block = QS_getBlock(&fifo);    /* try to get next block to transmit */
        QF_INT_UNLOCK(dummy);
        while (fifo-- != 0) {        /* any bytes in the block? */
            outputb(l_uart_base + 0, *block++);
        }
    }
#endif
    ...
}
/*--------------------------------------------*/
/* define QS callbacks ************************/
#ifdef Q_SPY
(4) static uint8_t QXart_config(char const *comName, uint32_t baud) {
    switch (comName[3]) {    /* Set the base address of the COMx port */
        case '1': l_uart_base = (uint16_t)0x3F8; break;    /* COM1 */
        case '2': l_uart_base = (uint16_t)0x2F8; break;    /* COM2 */
        case '3': l_uart_base = (uint16_t)0x3E8; break;    /* COM3 */
        case '4': l_uart_base = (uint16_t)0x2E8; break;    /* COM4 */
        default: return (uint8_t)0;    /* COM port out of range failure */
    }
    baud = (uint16_t)(115200UL / baud);    /* divisor for baud rate */
    outputb(l_uart_base + 3, (1 << 7));    /* Set divisor access bit (DLAB) */
    outputb(l_uart_base + 0, (uint8_t)baud);    /* Load divisor */
    outputb(l_uart_base + 1, (uint8_t)(baud >> 8));
    outputb(l_uart_base + 3, (1 << 1) | (1 << 0));    /* LCR:8-bits, no parity, 1 stop */
    outputb(l_uart_base + 4, (1 << 3) | (1 << 0));    /* DTR, RTS, Out2*/
    outputb(l_uart_base + 1, 0);    /* Put UART into polling FIFO mode */
    outputb(l_uart_base + 2, (1 << 2) | (1 << 0));    /* FCR: enable, TX clear */
    return (uint8_t)1;    /* success */
}
/*--------------------------------------------*/
(5) uint8_t QS_onStartup(void const *arg) {
    static QSQT_BUF qaBuf[2 * 1024];    /* buffer for Quantum Spy */
(6) QS_initBuf(qaBuf, sizeof(qaBuf));
    return QXart_config((char const *)arg, 115200UL);
}
/*--------------------------------------------*/
(7) void QS_onCleanup(void) {
}
/*--------------------------------------------*/
(8) void QS_onIdle(void) {
    uint16_t fifo = UART_16550_TXFIFO_DEPTH;    /* 16550 Tx FIFO depth */
    uint8_t const *block;
    QF_INT_LOCK(dummy);
    while ((block = QS_getBlock(&fifo)) != (uint8_t *)0) {
        QF_INT_UNLOCK(dummy);
        /* busy-wait until TX FIFO empty */
(9)    while ((inportb(l_uart_base + 5) & (1 << 5)) == 0) {
        }
        while (fifo == 0) {       /* any bytes in the block? */
            outputb(l_uart_base + 0, *block++);
        }
        fifo = UART_16550_TXFIFO_DEPTH;   /* re-load 16550 Tx FIFO depth */
        QF_INT_LOCK(dummy);
    }
    QF_INT_UNLOCK(dummy);
/*..........................................................................*/
(10)   QSTimeCtr QS_onGetTime(void) {   /* see Listing 11.18 */
        ...
    }
#endif   /* Q_SPY */
/*..........................................................................*/
```

- (1) 宏 QS_INIT() 初始化 QS 组件。当初始化失败时（例如，指定的 COM 端口无法打开），该宏返回 FALSE。

- (2) 未能初始化 QS 会导致错误。请注意，断言仅在 QS 处于活动状态时才会触发，因为 QS_INIT() 宏的虚拟版本始终返回 TRUE（参见清单 11.4(2)）。

- (3) QK 抢占式内核从空闲循环中调用 QK_onIdle() 回调函数（参见第 10 章第 10.3.5 节）。此回调是以最非侵入式的方式输出跟踪数据的理想位置。QK_onIdle() 函数中的 QS 输出使用 QS_getBlock() API，我已在第 11.3.7 节的清单 11.9 中讨论过。

- (4) 函数 UART_config() 配置基于 80x86 的 PC 的标准 UART（COM1-COM4）之一。

- (5) 回调函数 QS_onStartup() 初始化 QS 组件。

- (6) 函数 QS_onStartup() 必须始终通过调用 QS_initBuf() 初始化 QS 跟踪缓冲区（参见第 11.3.7 节）。

- (7) 回调 QS_onCleanup() 函数执行 QS 的清理操作。在这种情况下，此函数无需清理任何内容。

- (8) 回调函数 QS_onFlush() 将整个跟踪缓冲区刷新到主机。在系统初始化期间，此函数在每个字典跟踪记录后被调用，以避免跟踪缓冲区溢出。

- (9) 函数 QS_onFlush() 忙等待直到数据发送完毕。请注意，此策略可能仅在初始瞬态期间适当。

- (10) 回调函数 QS_onGetTime() 为 QS 跟踪记录提供时间戳。我将在下一节讨论此函数。

#### 11.6.3 使用 QS_onGetTime() 回调生成 QS 时间戳

大多数 QS 跟踪记录都带有时间戳，这将所有跟踪记录与共同时间线关联起来。要真正有用，QS 时间戳应具有微秒级或更高的分辨率，这只有使用专用时钟或计时器设备才能实现。回调函数 QS_onGetTime() 封装了获取时间戳的特定方法。QS 始终在代码的关键部分中调用此回调函数。

对于标准 PC，时间可以从 8254 定时器/计数器获取。8254 芯片的计数器 0 是一个 16 位递减计数器，当其从 0 下溢到 0xFFFF 时，被配置为产生标准的 18.2Hz 时钟滴答中断。计数速率为 1.193182MHz，约合每个计数 0.838 微秒。

图 11.8 显示了使用此 16 位递减计数器对 QS 记录进行 32 位时间戳的基本思路。系统时钟滴答中断在 l_tickTime 处维护 32 位宽的时间戳。时钟滴答中断将 l_tickTime 增加 0x10000 个计数，以解释 16 位回绕。完整的 32 位时间戳通过将 l_tickTime 与片上计数相加构建，或者更准确地说是 (0x10000 – 片上计数)，因为 8254 定时器/计数器是递减计数的。

上述方法大多数时候能提供高精度的时间戳，但偶尔可能会相差整个 16 位计数器的周期（0x10000 个计数）。之所以会发生这种情况，是因为系统滴答中断的每周期一次“采样”速率不足以完全消除定时器周期的歧义。这种“欠采样”允许一个小的时间窗口，在该窗口中 16 位时钟回绕，但系统时钟中断尚未将 l_tickTime 增加 0x10000 个计数。这可能由于中断锁定而发生。作为补救措施，QS_onGetTime() 包含针对



![](img/7492738fd56bd2632c3f3134e0cf0873_635_0.png)

#### 图 11.8：使用 8254 PIT 的通道 0 生成 32 位 QS 时间戳。

时间“倒流”。此解决方案假设函数 QS_getTime() 每个系统时钟滴答至少被调用一次。清单 11.18 显示了 QS 时间戳实现。

```
Listing 11.18 Generating QS timestamp (file <qp>\qp\examples\80x86\qk\tcpp101\11\dpp\bsp.c)
/* Local-scope objects ---------------------------------------------------*/
#ifdef Q_SPY
static QSTimeCtr l_tickTime; /* keeps timestamp at tick */
static uint32_t l_lastTime; /* last timestamp */
#endif
void interrupt ISR_tmr(void) {
    uint8_t pin;
#ifdef Q_SPY
    l_tickTime += 0x10000; /* add 16-bit rollover */
#endif
    QK_ISR_ENTRY(pin, TMR_ISR_PRIO); /* inform QK about entering the ISR */
    QK_tick(); /* call QK_tick() outside of critical section */
    QK_ISR_EXIT(pin); /* inform QK about exiting the ISR */
}

/*................................................................*/
#ifdef Q_SPY /* define QS callbacks */

(2) QSTimeCtr QS_onGetTime(void) { /* invoked with interrupts locked */
    uint32_t now;
    uint16_t count16; /* 16-bit count from the 8254 */
(3)     if (l_tickTime != 0) { /* time tick has started? */
(4)         outportb(0x43, 0); /* latch the 8254's counter-0 count */
(5)         count16 = (uint16_t)inportb(0x40); /* read the low byte of counter-0 */
(6)         count16 += ((uint16_t)inportb(0x40) << 8); /* add on the hi byte */
(7)         now = l_tickTime + (0x10000 - count16);
(8)         if (l_lastTime > now) { /* are we going "back" in time? */
(9)             now += 0x10000; /* assume that there was one rollover */
(10)            l_lastTime = now;
    }
    else {
(11)        now = 0;
    }
(12)    return (QSTimeCtr)now;
}
#endif /* Q_SPY */
```

- (1) 系统时钟滴答中断将时间戳 l_tickTime 增加 0x10000，以解释 16 位计数器回绕。

- (2) QS_onGetTime() 始终在代码的临界区内被调用。QSTimeCtr 类型根据宏 QS_TIME_SIZE 定义（参见清单 11.11(3)）。

- (3,11) 在初始瞬态期间，在时钟滴答中断启用之前，QS_onGetTime() 返回 0。

- (4) 8254 中的计数器 0 被锁存。

- (5,6) 计数器的两半现在可以安全读取，从最低有效字节开始。

- (7) 完整的 32 位时间戳 'now' 已构建。

- (8) 由于计数器欠采样，执行检查以查明是否错过了计数器回绕。（注：此检查假设 QS_onGetTime() 每个回绕周期至少被调用一次。）

- (9) 如果是，计数器按 0x10000 进行修正。

- (10) 上一个时间戳值已更新，以供下次使用。

- (12) 时间戳值返回给调用者。

#### 11.6.4 从活动对象生成 QS 字典记录

从 main() 生成的少数字典记录（清单 11.16）仅提供全局级别可用的符号信息。但是，封装的应用程序组件，例如 Philosopher 和 Table 活动对象，也需要向 QSPY 主机应用程序提供跟踪中的符号信息。清单 11.19 和 11.20 展示了如何从单个组件生成字典跟踪记录，而不会影响其封装。

```
Listing 11.19 Generating dictionary trace records from the Table active object (file <QP>/qpc/examples/\80x86\qk\tcpp101\1\dpp\table.c)
(1) static Table l_table; /* the single instance of the Table active object */
    ...
(2) QState Table_initial(Table *me, QEvent const *) {
    (void)me; /* suppress the compiler warning about unused parameter */
(3) QS_OBJ_DICTIONARY(l_table);
(4) QS_FUN_DICTIONARY(&QHsm_top);
(5) QS_FUN_DICTIONARY(Table_initial);
(6) QS_FUN_DICTIONARY(Table_serving);
(7) QS_SIG_DICTIONARY(DONE_SIG, 0); /* global signals */
(8) QS_SIG_DICTIONARY(EAT_SIG, 0);
(9) QS_SIG_DICTIONARY(TERMINATE_SIG, 0);
(10) QS_SIG_DICTIONARY(HUNGRY_SIG, me); /* signal just for Table */
    /* signal HUNGRY_SIG is posted directly */
    QActive_subscribe((QActive *)me, DONE_SIG);
    QActive_subscribe((QActive *)me, TERMINATE_SIG);
    return Q_TRAN(&Table_serving);
}
```

- (1) Table 活动对象在文件作用域声明，并严格封装在 `table.c` 内。

- (2) 通常，最顶层初始伪状态（参见第 4 章第 4.5.3 节）是生成字典记录的最佳位置。QF 实时框架直接从 `QActive_start()` 执行最顶层初始转换；因此，字典记录在初始瞬态期间生成，在实时约束开始应用之前。

- (3) 注意，对象字典 `QS_OBJ_DICTIONARY()` 是使用静态变量 `l_philo` 的地址而非通用指针 "me" 生成的。显然，名称 "`l_table`" 比 "me" 更具描述性。

- (4-6) 函数字典记录为状态处理程序函数提供符号名称。还应为 `QHsm_top()` 提供函数字典记录。

- (7-9) 全局发布信号的信号字典记录必须与系统中的所有状态机关联。您可以通过将零用作宏 `QS_SIG_DICTIONARY()` 的第二个参数来实现这一点。

- (10) `HUNGRY_SIG` 信号直接发布到 Table 活动对象，因此它不需要在全局具有相同含义。您可以通过将状态机对象的地址作为宏 `QS_SIG_DICTIONARY()` 的第二个参数，将此类信号与特定状态机对象关联。

```
Listing 11.20 Generating dictionary trace records from the Philosopher active objects (file <qp>\qpc\examples\80x86\qk\tcpp101\l\dpp\philo.c)

(1) static Philo l_philo[N_PHILO]; /* storage for all Philos */
      /*..........................................................................*/
(2) QState Philo_initial(Philo *me, QEvent const *e) {
      static uint8_t registered; /* starts off with 0, per C-standard */
(3)   if (registered) {
        return (uint8_t)1;
(4)     QS_OBJ_DICTIONARY(&l_philo[0]);
(5)     QS_OBJ_DICTIONARY(&l_philo[0], timeEvt);
        QS_OBJ_DICTIONARY(&l_philo[1]);
QS_OBJ_DICTIONARY(&l_philo[0].timeEvt);
QS_OBJ_DICTIONARY(&l_philo[2]);
QS_OBJ_DICTIONARY(&l_philo[2], timeEvt);
QS_OBJ_DICTIONARY(&l_philo[3]);
QS_OBJ_DICTIONARY(&l_philo[3], timeEvt);
QS_OBJ_DICTIONARY(&l_philo[4]);
QS_OBJ_DICTIONARY(&l_philo[4], timeEvt);
(6) QS_FUN_DICTIONARY(&Philo_initial);
QS_FUN_DICTIONARY(&Philo_thinking);
QS_FUN_DICTIONARY(&Philo_hungry);
QS_FUN_DICTIONARY(&Philo_eating);
randomize(); /* initialize the random number generator just once */
}
(7)
(8) QS_SIG_DICTIONARY(&QHsm_SIG, me); /* signal for each Philos */
QS_SIG_DICTIONARY(TIMEOUT_SIG, me); /* signal for each Philos */
QActive_subscribe((QActive *)me, EAT_SIG);
return Q_TRAN(&Philo_thinking); /* top-most initial transition */
}
```

- (1) 所有 Philosopher 活动对象实例在文件作用域声明，并严格封装在 philo.c 内。

- (2) Philo_initial() 初始伪状态为每个 Philosopher 活动对象调用一次。

- (3) 对静态变量 registered 的测试确保 if 语句内的代码只运行一次。

- (4) 为 Philosopher 活动对象生成对象字典。注意，对象字典 QS_OBJ_DICTIONARY() 是使用静态变量 l_philo[0] 的地址而非通用指针 “me” 生成的。显然，名称 “l_philo[0]” 比 “me” 更具描述性。

- (5) 还为 Philosopher 活动对象的私有时间事件成员生成对象字典条目。

- (6) 所有 Philosopher 状态处理程序函数的函数字典条目仅生成一次。

- (7,8) 相比之下，局部信号的信号字典记录为每个 Philosopher 实例生成。





### 11.6.5 添加应用程序特定的跟踪记录

尽管 QS 在无需向应用程序添加任何插桩的情况下即可生成非常详细的跟踪，但它也允许将应用程序特定的记录插入到跟踪中（参见第 11.3.9 节）。清单 11.21 提供了一个简单的应用程序特定跟踪记录示例，用于报告哲学家状态。

```
Listing 11.21 Generating application-specific trace records (file <qp>\/qpc\examples\80x86\gk\tcpp101\1\dpp\bsp.c)

#ifdef Q_SPY
:::
enum AppRecords {             /* application-specific trace records */
(1)     PHILO_STAT = QS_USER
    };
#endif
:::
void BSP_displayPhilStat(uint8_t n, char const *stat) {
    Video_printStr(17, 12 + n, VIDEO_FGND_YELLOW, stat);
}
(2)     QS_BEGIN(PHILO_STAT, AO_Philo[n]) /* application-specific record begin */
(3)     QS_U8(1, n);                    /* Philosopher number */
(4)     QS_STR(stat);                   /* Philosopher status */
(5)     QS_END()
```

- (1) 应用程序特定的跟踪记录类型需要枚举。请注意，用户级记录类型不是从零开始，而是由常量 QS_USER 偏移。

- (2) 应用程序特定的跟踪记录以 QS_BEGIN() 开头。第一个参数是记录类型。第二个参数是与此跟踪记录对应的对象指针，设置为 AO_philo[n]。这意味着您可以选择使用应用程序特定的本地过滤器 QS_FILTER_AP_OBJ(AO_philo[<n>]) 来有选择地仅跟踪 AO_philo[<n>] 对象，其中 <n>=0..4。如第 11.3.9 节所述，您也可以将第二个参数设置为 NULL，这将禁用本地过滤器。

- (3) QS_U8() 宏将字节 'n' 输出到跟踪记录中，以使用一位数字格式化为 1。

- (4) QS_STR() 宏将字符串 'stat' 输出到跟踪记录中。

- (5) 应用程序特定的跟踪记录以 QS_END() 结束。

以下 QSPY 跟踪输出显示了 DPP 应用程序生成的应用程序特定跟踪记录：

```
...
0000525113 User000: 4 eating
0000591471 User000: 3 hungry
0000591596 User000: 2 hungry
0000591730 User000: 0 hungry
0000852276 User000: 4 thinking
0000852387 User000: 3 eating
0000983937 User000: 1 thinking
0000984047 User000: 0 eating
...
0001246064 User000: 3 thinking
```

### 11.6.6 “QSPY 参考手册”

本书配套网站 www.quantum-leaps.com/psicc2/ 上提供的源代码包含 HTML 和 CHM-Help 格式的“QSPY 参考手册”（参见图 11.9）。“QSPY 参考手册”包含命令行选项、人类可读格式以及 qspy.m 脚本生成的所有 MATLAB 矩阵的描述。

“QSPY 参考手册”是更大手册“QP 参考手册”的一部分（参见第 7 章第 7.12 节），位于 <qp>\qp\<doxygen>\ 目录中。HTML 文档位于 <qp>\qp\<doxygen>\html\，而 CHM 帮助格式位于 <qp>\qp\<qpc.chm>。

### 11.7 总结

测试和调试系统通常比分析、设计和编码的总和花费更多的日历时间和精力。最大的问题，尤其是在嵌入式系统领域，是对目标系统的可见性非常有限。

![](img/7492738fd56bd2632c3f3134e0cf0873_642_0.png)

图 11.9：“QSPY 参考手册”的屏幕截图，提供 HTML 和 CHM 帮助格式。

软件跟踪是一种在实时环境中获取诊断信息的方法，无需停止应用程序即可获得系统反馈。软件跟踪技术与事件驱动范式相结合时尤其有效和强大，因为所有重要的系统交互都通过事件驱动基础设施汇聚。事件驱动架构中非常普遍的控制反转提供了一个独特的机会，只对事件驱动基础设施进行插桩，从而获得对整个系统前所未有的洞察。

Quantum Spy 软件跟踪系统允许您在实时环境中监控 QP 应用程序的行为，而不会降低应用程序本身的性能。它允许您发现和记录由并发组件之间微妙交互引起的难以捉摸的间歇性错误。它使您能够对系统执行可重复的单元测试和集成测试。它可以帮助您确保系统长时间可靠运行并获得最佳处理器性能。

Quantum Spy 实现了许多高级功能，例如复杂的数据过滤、良好的数据压缩、可靠的传输协议、高度可配置性、通用的应用程序特定跟踪，以及与 MATLAB 等外部工具的接口。总体而言，QS 目标驻留模块和 QSPY 主机应用程序是 QP 事件驱动平台中开发和测试最困难的组件。我也认为它们是最有价值的。

# QP-nano：您能做得多小？

> > 地球上的所有生命都是昆虫...
> > –《科学美国人》，2001 年 7 月

在本章中，我将介绍一种称为 QP-nano 的事件驱动基础设施的精简版本，它专门设计用于在低端 8 位和 16 位单片微控制器 (MCU) 上使用 UML 风格的分层状态机实现主动对象计算。所说的低端 MCU 是指诸如 8051、PIC、AVR、MSP430、68HC08/11/12、R8C/Tiny 等设备，拥有几百字节的 RAM 和几千字节的 ROM。这些“嵌入无数产品中的隐形计算机”数量远远超过所有其他处理器类型，其方式类似于无数昆虫物种远远超过地球上所有其他生命形式 [Turely 02]。

尽管 QP 事件驱动平台绝不算大，但最小的 QP 应用程序仍然需要大约 1KB 的 RAM 和 10KB 左右的 ROM（参见第 7 章图 7.2），其占用空间与非常小的精简传统 RTOS 相当。相比之下，最小的 QP-nano 应用程序可以在仅拥有 100 字节 RAM 和 2KB ROM 的系统中运行。这种微小的占用空间，尤其是在 RAM 方面，使 QP-nano 非常适合大批量、对成本敏感的事件驱动应用，例如电机控制、照明控制、电容式触摸感应、远程访问控制、RFID、恒温器、小型家电、玩具、电源、电池充电器，或者几乎任何包含小型处理器的定制片上系统 (SOC 或 ASIC)。此外，由于事件驱动范式自然只在处理事件时使用 CPU，否则可以非常轻松地将 CPU 切换到低功耗睡眠模式（参见第 6 章第 6.3.7 节），QP-nano 特别适合超低功耗应用，例如无线传感器网络或可植入医疗设备。

本章首先介绍 QP-nano 的关键特性。然后，我将带您了解我在第 1 章中介绍的“Fly ‘n’ Shoot”游戏的 QP-nano 版本，以便您可以轻松比较 QP-nano 与完整版 QP 的不同之处。接下来，我将介绍 QP-nano 源代码。最后，我将为非常小的超低功耗 MSP430F2013 MCU [TI 07] 提供一些更多的 QP-nano 示例。

### 12.1 QP-nano 的关键特性

QP-nano 是一种通用、可移植、超轻量级的事件驱动基础设施，专门针对低端 8 位和 16 位 MCU 设计。如图 12.1 所示，QP-nano 由名为 QEP-nano 的分层事件处理器、名为 QF-nano 的最小实时框架，以及可抢占式运行至完成内核 QK-nano 或协作式“香草”内核之间的选择组成。QP-nano 的关键特性如下：

- 对分层状态嵌套的完全支持，包括在最多四层状态嵌套的任意状态转换拓扑上保证入口/退出动作执行
- 支持最多八个并发执行的主动对象¹，具有确定性、线程安全的事件队列
- 支持具有字节宽信号（255 个信号）和一个标量参数的事件，可配置为 0（无参数）、1、2 或 4 字节
- 具有先进先出 (FIFO) 排队策略的直接事件传递机制
- 每个主动对象一个单次定时事件（定时器），具有可配置的动态范围 0（无定时事件）、1、2 或 4 字节
- 内置协作式“香草”内核（参见第 6 章第 6.3.7 节）
- 内置名为 QK-nano 的可抢占式 RTC 内核（参见第 6 章第 6.3.8 节）
- 具有空闲回调函数的低功耗架构，以便轻松实现省电模式

¹ 这并不意味着您的应用程序仅限于八个状态机。每个主动对象可以管理任意数量的有状态组件，如第 5 章中“正交组件”状态模式所述。




- 代码中用于处理 C 编译器中 *非标准扩展* 的规定，这些编译器用于流行的低端 CPU 架构（例如，在代码空间中分配常量对象、可重入函数等）

- 基于断言的错误处理策略

![](img/7492738fd56bd2632c3f3134e0cf0873_646_0.png)

图 12.1：QP-nano 组件（灰色）及其与目标硬件、板级支持包（BSP）和应用程序的关系。

QP-nano 设计中最大的挑战是极其紧张的 RAM 预算，我假设其仅为约 100 字节（包括 C 栈）。显然，由于 RAM 如此匮乏，我不得不仔细计算每一个 RAM 字节。这与完整版 QP 形成对比，在完整版 QP 中，如果节省每一个 RAM 字节会降低编程便利性、灵活性或性能，我就不会刻意去节省。

严格限制 RAM 最重要的含义或许是 QP-nano *不* 支持带有任意大小参数的事件。相反，QP-nano 仅允许带有一个标量参数的固定大小事件，可配置为 1、2 或 4 字节（或 0 字节，表示无事件参数）。这带来了深远的简化影响。首先，QP-nano 中的事件队列保存完整的事件，而不仅仅是事件指针（如完整版 QP 所做的那样）。小型固定大小的事件会以值复制的方式简单地复制进出事件队列，这种方式本质上是线程安全的。其次，按值复制策略消除了对事件池的需求，而事件池无论如何也无法装入可用 RAM 中。最后，此设计中不需要对事件进行引用计数。

单个标量事件参数意味着 QP-nano 总是将配置的字节数与每个事件关联，但这并不意味着你只能有一个事件参数。事实上，每个事件可以拥有尽可能多的事件参数，只要能塞进可用位数即可。

目前，QP-nano 不支持软件跟踪（参见第 11 章），因为我假设可用 RAM 太小，无法容纳任何合理的跟踪缓冲区。此外，大多数低端 MCU 的引脚数量都非常有限，因此即使只为开发目的分配一个额外的输出引脚也可能是一项挑战。

### 12.2 使用 QP-nano 实现“Fly ’n’ Shoot”示例

了解 QP-nano 功能以及程序与 QP 完整版不同之处的最佳方式，或许是在 QP-nano 中重新实现一个非平凡的 QP 示例。在本节中，我将带你了解第 1 章中介绍的“Fly ’n’ Shoot”游戏的 QP-nano 版本。我建议你回到第 1 章，回顾该应用程序及其基于完整版 QP 的实现。

本书附带的代码包含针对两个嵌入式目标和两个不同内核的四个“Fly ’n’ Shoot”游戏的 QP-nano 实现。在这里，我将使用针对 DOS 的版本，该版本使用非抢占式内核，并由传统的 Turbo C++ 1.01 编译器编译，你可以直接在任何 Windows PC 上运行。你可以在目录 `<qpp>/qpn/examples/80x86/tcpp101/game\.` 中找到此版本。相同的应用程序代码（BSP 除外）也可用于 Cortex-M3 EV-LM3S811 开发板（参见第 1 章中的图 1.2）。Cortex-M3 代码位于目录 `<qpp>/qpn/examples/cortex-m3/iar/game-ev-lm3s811\.` 中。

LM3S811 MCU（32 位 ARM Cortex-M3）拥有 8KB RAM 和 64KB ROM，对于 QP-nano 来说当然是一台非常大的机器。我在此节中使用它，仅为了与使用完整版 QP 实现的同一应用程序进行直接比较。在即将到来的第 12.7 节中，我将描述针对超低功耗德州仪器开发板 eZ430-F2013 的 QP-nano 示例，该开发板基于 MSP430F2013 MCU，仅拥有 128 字节 RAM 和 2KB ROM [TI 07]。

### 12.2.1 main() 函数

清单 12.1 显示了“Fly ’n’ Shoot”应用程序的 main.c 源文件，该文件包含 main() 函数以及 QP-nano 所需的一些重要数据结构。

```
Listing 12.1 The file main.c of the “Fly ’n’ Shoot” game application

(1) #include "qpn_port.h" /* QP-nano port */
(2) #include "bsp.h" /* Board Support Package (BSP) */
(3) #include "game.h" /* application interface */

/*..........................................................................*/
(4) static QEvt l_tunnelQueue[GAME_MINES_MAX + 4];
(5) static QEvt l_shipQueue[2];
(6) static QEvt l_missileQueue[2];

/* QF-active[] array defines all active object control blocks ------ */
(7) QActiveCB const Q_ROM Q_ROM_VAR QF_active[] = {
(8) { (QActive *)0, (QEvt *)0, 0 },
(9) { (QActive *)&l_ao_tunnel, l_tunnelQueue, Q_DIM(l_tunnelQueue) },
(10) { (QActive *)&l_ao_ship, l_shipQueue, Q_DIM(l_shipQueue) },
(11) { (QActive *)&l_ao_missile, l_missileQueue, Q_DIM(l_missileQueue) }
};

/* make sure that the QF_active[] array matches QF_MAX_ACTIVE in qpn_port.h */
(12) Q_ASSERT_COMPILE(QF_MAX_ACTIVE == Q_DIM(QF_active) - 1);

/*..........................................................................*/
(13) void main(void) {
(14) Tunnel_ctor();
(15) Ship_ctor();
(16) Missile_ctor(GAME_MISSILE_SPEED_X);

(16) BSP_init(); /* initialize the board */
(17) QF_run(); /* transfer control to QP-nano */
}
```

- (1) 每个使用 QP-nano 的应用程序 C 文件都必须包含 qpn_port.h 头文件。该头文件包含 QP-nano 针对给定处理器和编译器的特定适配，称为端口。QP-nano 端口通常位于应用程序目录中。

- (2) bsp.h 头文件包含板级支持包的接口，并位于应用程序目录中。

- (3) game.h 头文件包含“Fly ’n’ Shoot”游戏各组件之间共享的事件和其他设施的声明。我将在即将到来的第 12.2.3 节中讨论此头文件。该头文件位于应用程序目录中。

- (4-6) 应用程序必须为应用程序中使用的所有活动对象的事件队列提供存储。在 QP-nano 中，存储通过编译时静态分配的事件数组提供。事件表示为在 <qp>/qpn/include/qepn.h 头文件中声明的 QEvent 结构体的实例，该头文件从 qpn_port.h 包含。每个活动对象的事件队列可以有不同的长度，你需要根据对应用程序的了解来决定此长度。有关事件队列大小的讨论，请参阅第 6 章和第 7 章。

- (7) 每个 QP-nano 应用程序都必须提供常量数组 QF_active[]，它定义了应用程序中的所有活动对象控制块。控制块 QActiveCB 结构体将以下内容组合在一起：(1) 指向相应活动对象实例的指针，(2) 指向活动对象事件队列缓冲区的指针，以及 (3) 队列缓冲区的长度。

在 QP-nano 中，我利用每一个机会将数据放在 ROM 中，而不是宝贵的 RAM 中。QActiveCB 结构体包含编译时已知的数据元素，因此这些元素可以放在 ROM 中，而不是放在活动对象结构体（RAM）中。这样，我可以节省 10 到 80 字节的 RAM，具体取决于活动对象的数量和目标 CPU 的指针大小。

在某些 CPU 架构上，Q_ROM 宏是必需的，用于强制将常量对象（例如 QF_active[] 数组）放置在 ROM 中。在哈佛架构 CPU（例如 8051 或 AVR）上，代码空间和数据空间是分开的，并通过不同的 CPU 指令访问。const 关键字不足以将数据放置在 ROM 中，各种编译器通常提供特定的扩展关键字来指定用于放置常量数据的代码空间，例如 IAR 8051 编译器中的“__code”扩展关键字。宏 Q_ROM 隐藏了此类非标准扩展。如果你在 qepn_port.h 中未定义 Q_ROM，它将在与平台无关的头文件 qepn.h 中被定义为空。

Q_ROM_VAR 宏定义了访问 ROM 中常量对象的编译器特定指令。许多面向 8 位 MCU 的编译器提供各种大小的指针，用于访问不同内存中的对象。分配在 ROM 中的常量对象通常


强制使用特定大小的指针（例如，远指针）来访问 ROM 对象。宏 Q_ROM_VAR 指定用于访问 ROM 对象的指针类型。有效的 Q_ROM_VAR 宏定义示例是 __far（Freescale HC(S)08 编译器）。

- (8) 第一个条目（QF_active[0]）对应优先级为零的活动对象，该优先级保留给空闲任务，不能用于任何活动对象。

- (9-11) 从 1 开始的 QF_active[] 条目按相对优先级顺序定义活动对象控制块。QP-nano 中活动对象的最大数量不能超过八个。

| 注意 |
| :--- |
| QF_active[] 数组中活动对象控制块的顺序定义了活动对象的优先级。这是代码中唯一分配活动对象优先级的位置。 |

- (12) 此编译时断言（参见第 6 章第 6.7.3 节）确保 QF_active[] 数组的维度与 qpn_port.h 头文件中定义的活动对象 QF_MAX_ACTIVE 的数量匹配。

在 QP-nano 中，QF_MAX_ACTIVE 表示应用程序中使用的活动对象的确切数量，而与完整版 QP 相反，在完整版 QP 中，QF_MAX_ACTIVE 仅表示可配置的活动对象最大数量。

| 注意 |
| :--- |
| QP-nano 中的所有活动对象必须在编译时定义。这意味着所有活动对象从一开始就存在，以后无法启动（或停止），而在完整版 QP 中则可以这样做。 |

宏 QF_MAX_ACTIVE 必须在 qpn_port.h 头文件中定义，因为 QP-nano 使用该宏根据活动对象数量优化内部算法。第 12 行的编译时断言确保配置的活动对象数量确实与 QF_active[] 数组中定义的活动对象控制块数量完全匹配。

- (13-15) main() 函数必须首先显式调用所有活动对象构造函数。

- (16) 初始化板级支持包（BSP）。

- (17) 此时，您已初始化所有组件，并向 QF-nano 框架提供了管理应用程序所需的所有信息。您必须做的最后一件事是调用函数 QF_run() 以将控制权交给 QF-nano 框架。

总体而言，QP-nano 中的应用程序启动比完整版 QP 简单得多。不支持事件池和发布-订阅列表，因此您无需初始化它们。您也不需要显式启动活动对象。QF-nano 框架会在 QF_run() 获得控制权后自动启动 QF_active[] 数组中定义的所有活动对象。

### 12.2.2 qpn_port.h 头文件

qpn_port.h 头文件定义了 QP-nano 移植层以及特定应用程序的所有配置参数。与完整版 QP 不同，QP-nano 移植层通常在应用程序级别定义。同样，整个 QP-nano 移植层通常仅由 qpn_port.h 头文件组成。清单 12.2 显示了“Fly ‘n’ Shoot”游戏 DOS 版本的完整 qpn_port.h 文件。

```
Listing 12.2 The qpn_port.h header file for the “Fly ‘n’ Shoot” game

#ifndef qpn_port_h
#define qpn_port_h

(1) #define Q_PARAM_SIZE 4
(2) #define TIMEEVT_CTR_SIZE 2
(3) #define Q_NFSM

/* maximum # active objects--must match EXACTLY the QF_active[] definition */
(4) #define QF_MAX_ACTIVE 3

(5) #define QF_INT_LOCK() disable() /* interrupt locking policy for task level */
(6) #define QF_INT_UNLOCK() enable()

/* Exact-width types (WG14/N843 C99 Standard) for Turbo C++/large model */
(7) typedef signed char int8_t;
typedef signed int int16_t;
typedef signed long int32_t;
typedef unsigned char uint8_t;
typedef unsigned int uint16_t;
typedef unsigned long uint32_t;

#include <dos.h>          /* DOS API */
#undef  outportb          /* don't use the macro because it has a bug in Turbo C++ 1.01 */

(8) #include "qepn.h"      /* QEP-nano platform-independent header file */
(9) #include "qfn.h"       /* QP-nano platform-independent header file */

#endif                    /* qpn_port_h */
```

- (1) 宏 Q_PARAM_SIZE 定义标量事件参数的大小（以字节为单位）。允许的值为 0（无参数）、1、2 或 4 字节。如果您在 qpn_port.h 中未定义此宏，则将假定默认值 0（无参数）。

- (2) 宏 QF_TIMEEVT_CTR_SIZE 定义时间事件递减计数器的大小（以字节为单位）。允许的值为 0（无时间事件）、1、2 或 4 字节。如果您在 qpn_port.h 中未定义此宏，则将假定默认值 0（无时间事件）。

- (3) 定义宏 Q_NFSM 将消除简单非分层有限状态机的代码。

- (4) 您必须将 QF_MAX_ACTIVE 宏定义为应用程序中使用的活动对象的确切数量。提供的值必须在 1 到 8 之间，并必须与 QF_active[] 数组的定义一致（参见清单 12.1(12)）。

- (5) 宏 QF_INT_LOCK() / QF_INT_UNLOCK() 定义 QP-nano 的任务级中断锁定策略。我将在第 12.3.2 节中讨论 QP-nano 临界区。

- (7) 与完整版 QP 一样，QP-nano 使用 C99 标准精确宽度整数类型的子集。此处使用的旧版 Turbo C++ 1.01 编译器是预标准编译器，不提供 <stdint.h> 头文件。在这种情况下，我只是为 QP-nano 使用的六种精确宽度整数类型进行了 typedef。

- (8) qpn_port.h 必须包含 QEP-nano 事件处理器接口 qepn.h。

- (9) qpn_port.h 必须包含 QF-nano 实时框架接口 qfn.h。

> 注意
> 
> 清单 12.2 中的 qpn_port.h 头文件隐式配置 QP-nano 使用内置的协作式“香草”内核。另一种替代方案是抢占式 QK-nano 内核，当您在 qpn_port.h 头文件中包含 qkn.h QK-nano 接口时，会自动配置该内核。

### 12.2.3 “Fly ’n’ Shoot” 游戏中的信号、事件和活动对象

在 QP-nano 中，事件信号的枚举方式与完整版 QP 相同。唯一的限制是 QP-nano 中的信号值不能超过 255，因为信号始终用单个字节表示。

在 QP-nano 中，您无法指定任意事件参数，因此不会像在完整版 QP 中那样派生事件。相反，QP-nano 中的所有事件只是 QEvent 结构体的实例，该结构体包含根据 Q_PARAM_SIZE 的定义配置的固定大小标量参数（参见清单 12.2(2)）。

另一方面，QP-nano 中的活动对象派生自 QActive 基础结构，这与完整版 QP 中的情况相同。关于活动对象结构的主要关注点之一是保持其封装性。在所有 QP-nano 示例中（包括“Fly ’n’ Shoot”游戏），我演示了一种使活动对象结构和状态机完全不透明的技术。

我将在清单 12.3 之后的说明部分中描述这种技术，该清单显示了“Fly ’n’ Shoot”应用程序所有组件所包含的头文件 game.h。

```
Listing 12.3 Signals and active objects for the “Fly ’n’ Shoot” game
(the game.h header file)

#ifndef game_h
#define game_h

enum GameSignals {                                      /* signals used in the game */
(1)    TIME_TICK_SIG = Q_USER_SIG,        /* published from Tick ISR */
(2)    PLAYER_TRIGGER_SIG,                /* published by Player (ISR) to trigger the Missile */
           PLAYER_QUIT_SIG,                   /* published by Player (ISR) to quit the game */
           GAME_OVER_SIG,                     /* published by Ship when it finishes exploding */
           PLAYER_SHIP_MOVE_SIG,              /* posted by Player (ISR) to the Ship to move it */
           BLINK_TIMEOUT_SIG,        /* signal for Tunnel's blink timeout event */
           SCREEN_TIMEOUT_SIG,       /* signal for Tunnel's screen timeout event */
           TAKE_OFF_SIG,             /* from Tunnel to Ship to grant permission to take off */
           HIT_WALL_SIG,             /* from Tunnel to Ship when Ship hits the wall */
           HIT_MISSILE_SIG,          /* from Ship to Ship or Missile when it hits the mine */
           SHIP_IMG_SIG,             /* from Ship to Tunnel to draw the ship */
           MISSILE_IMG_SIG,          /* from Missile to Tunnel to draw and check for hits */
           MINE_IMG_SIG,             /* sent by Mine to the Tunnel to draw the mine */
           MISSILE_FIRE_SIG,         /* sent by Ship to the Missile to fire */
           EXPLOSION_IMG_SIG,        /* from Explosion to Ship when Missile destroyed Mine */
           EXPLOSION_SIG,            /* from any object to Tunnel when Missile destroyed Mine */
           MINE_PLANT_SIG,           /* from Ship to Tunnel to the Mine to plant it */
           MINE_DISABLED_SIG,        /* from Mine to Tunnel when it becomes disabled */
           MINE_RECYCLE_SIG,         /* sent by Tunnel to Mine to recycle the mine */
           SCORE_SIG                 /* from Ship to Tunnel to adjust game level based on score */
};
/* active objects .................................................... */
extern struct TunnelTag AO_Tunnel;
extern struct ShipTag     AO_Ship;
extern struct MissileTag  AO_Missile;
void Tunnel_ctor (void);
void Ship_ctor (void);
void Missile_ctor(uint8_t speed);
/* common constants and shared helper functions .................... */
...
#endif
/* game.h */
```

- (1) 所有信号都定义在一个枚举中，这自动保证了信号的唯一性。

- (2) 请注意，用户信号必须从偏移量 Q_USER_SIG 开始，以避免与保留的 QEP-nano 信号重叠。

- (3-5) 我将系统中所有活动对象实例声明为 extern 变量。这些声明对于 QF_active[] 数组的初始化是必要的（参见清单 12.1(12)）。

> **注意**
> 
> 活动对象结构（例如，struct TunnelTag）不需要在应用程序头文件中全局定义。QF_active[] 数组只需要活动对象的指针（参见清单 12.1(9-11)），编译器可以在不知道活动对象结构完整定义的情况下解析这些指针。





我从不全局声明活动对象结构。相反，我在特定活动对象模块的文件作用域中声明活动对象结构（例如，`struct TunnelTag` 在 `tunnel.c` 文件作用域中声明）。这样我可以确保每个活动对象都保持完全封装。

- (6-8) 系统中的每个活动对象都必须提供一个“构造函数”，用于初始化活动对象实例。这些构造函数不接受“me”指针，因为它们可以访问全局活动对象实例（参见 (3-5)）。但是，构造函数可以接受其他初始化参数。例如，`Missile_ctor()` 接受 Missile 速度参数。清单 12.1(13-15) 显示，构造函数在 `main()` 开头立即被调用。

#### 12.2.4 在 QP-nano 中实现 Ship 活动对象

使用 QP-nano 实现活动对象与完整版 QP 非常相似。与之前一样，您需要从 QP-nano 提供的 `QActive` 基础结构派生具体的活动对象结构。您的主要工作是细化活动对象的状态机，这也与完整版 QP 非常相似。唯一的重要区别是，QP-nano 中的状态处理程序函数 *不* 将事件指针作为第二个参数。事实上，QP-nano 状态处理程序只接受一个参数——“me”指针。当前事件嵌入在状态机本身中，并可通过“me”指针访问。QP-nano 提供宏 `Q_SIG()` 和 `Q_PAR()`，分别用于方便地访问当前事件的信号和标量参数。

清单 12.4 显示了“Fly ‘n Shoot”游戏中 Ship 活动对象的实现，该实现说明了使用 QP-nano 实现活动对象的所有方面。请将此实现与图 1.6 中的 Ship 状态图以及第 1 章第 1.7 节中描述的 QP 实现进行对照。

```
Listing 12.4 The Ship active object definition (file `ship.c`); **boldface** indicates QP-nano facilities

#include "qpn_port.h"
#include "bsp.h"
#include "game.h"

/* local objects -------------------------------------------*/
(1) typedef struct ShipTag {
(2) QActive super; /* extend the QActive class */
    uint8_t x;
    uint8_t y;
    uint8_t exp_ctr;
    uint8_t score;
} Ship; /* the Ship active object */
(3) static QState Ship_initial (Ship *me);
(4) static QState Ship_active (Ship *me);
    static QState Ship_parked (Ship *me);
    static QState Ship_flying (Ship *me);
    static QState Ship_exploding(Ship *me);
/* global objects ------------------------------------------*/
(5) Ship AO_Ship;
/* void Ship_ctor(void) {
    Ship *me = &AO_Ship;
(6) QActive_ctor((QActive *)super, (QStateHandler)&Ship_initial);
    me->x = GAME_SHIP_X;
    me->y = GAME_SHIP_Y;
}
/* HSM definition ------------------------------------------*/
QState Ship_initial(Ship *me) {
(7) return Q_TRAN(&Ship_active); /* top-most initial transition */
}
QState Ship_active(Ship *me) {
(8) switch (Q_SIG(me)) {
    case Q_INIT_SIG: { /* nested initial transition */
(9) return Q_TRAN(&Ship_parked);
    }
    case PLAYER_SHIP_MOVE_SIG: {
        me->x = (uint8_t)Q_PAR(me);
(10) me->y = (uint8_t)((Q_PAR(me) >> 8);
(11) return Q_HANDLED();
    }
(12) }
    return Q_SUPER(&QHsm_top);
}
QState Ship_flying(Ship *me) {
    switch (Q_SIG(me)) {
        case Q_ENTRY_SIG: {
            /* reset the score */
(13) QActive_post((QActive *) &AO_Tunnel, SCORE_SIG, me->score);
            return Q_HANDLED();
        }
(14) case TIME_TICK_SIG: {
/* tell the Tunnel to draw the Ship and test for hits */
QActive_post((QActive *)AO_Tunnel, SHIP_DMG_SIG,
             (QParam)SHIP_HIT << 16);
    if ((QParam)me->y > 8) {
        // (QParam)me->y >> 8);
    }
    /*++me->score; increase the score for surviving another tick */
    if (me->score == 10) {
        QActive_post((QActive *)AO_Tunnel, SCORE_SIG, me->score);
        return Q_HANDLED();
    }
    case PLAYER_TRIGGERED_SIG: { /* trigger the Missile */
        QActive_post((QActive *)AO_Missile, MISSILE_FIRE_SIG,
                     (QParam)((me->y + SHIP_HEIGHT - 1) & 8));
        return Q_HANDLED();
    }
    case DESTROYED_MINE_SIG: {
        me->score += Q_PAR(me);
        /* the score will be sent to the Tunnel by the next TIME_TICK */
        return Q_HANDLED();
    }
    case HIT_WALL_SIG:
    case HIT_MINE_SIG: {
        return Q_TRAN(&Ship_exploding);
    }
}
return Q_SUPER(&Ship_active);
}
```

- (1) 此结构定义 Ship 活动对象。

- (2) Ship 活动对象结构派生自框架结构 QActive，如第 1 章侧边栏“C 语言中的单一继承”中所述。

- (3) Ship_initial() 函数定义了 Ship 状态机中的最顶层初始转换。与完整版 QP 唯一的区别是，初始伪状态函数不接受初始事件参数。

- (4) QP-nano 中的状态处理程序函数也不接受事件参数。（在 QP-nano 中，当前事件嵌入在状态机中。）与完整版 QP 一样，QP-nano 中的状态处理程序函数返回事件处理的状态。

- (5) 在这一行中，我分配全局 AO_Ship 活动对象。请注意，Ship 活动对象的实际结构定义仅在 ship.c 文件的文件作用域中本地可访问。

注意

QP-nano 假设所有没有显式初始化值的全局或静态变量在系统启动时都初始化为零，这是 ANSI-C 标准的要求。您应确保启动代码在调用 main() 之前清除静态变量数据区（又称块启动符号区，即 BSS）。

- (6) 与往常一样，派生结构负责初始化从基础结构继承的部分。基类 QActive_ctor() 的“构造函数”将状态机置于初始伪状态 &Ship_initial。构造函数还根据 QF_active[] 数组初始化活动对象的优先级。

- (7) 到状态 Ship_active 的最顶层初始转换通过 Q_TRAN() 宏指定。

- (8) 每个状态处理程序都结构化为一个 switch 语句，根据事件的信号进行区分，在 QP-nano 中该信号通过宏 Q_SIG(me) 获得。

- (9) 您使用 Q_TRAN() 宏指定嵌套初始转换的目标。

- (10,11) 您通过状态处理程序函数的“me”参数访问 Ship 状态机的数据成员。您通过 Q_PAR(me) 宏访问事件参数。请注意，在此例中，两个逻辑事件参数实际上来自标量 QP-nano 参数。Ship 的 x 坐标以最低有效字节发送，y 坐标在下一个字节中发送。

注意

每个事件可以包含尽可能多的事件参数，只要能塞进可用位中。

- (12) 您使用 "return Q_HANDLED()" 终止 case 语句，以通知 QP-nano 内部转换已被处理。

- (13) 状态处理程序函数的最终返回通过宏 Q_SUPER() 指定该状态的超级状态，这与完整版 QP 完全相同。QP-nano 将“顶”状态作为状态处理程序函数 QHsm_top() 提供，因此 Ship_active() 状态处理程序使用指针 &QHsm_top 作为 Q_SUPER() 宏的参数（参见第 1 章图 1.6 中的 Ship 状态图）。

- (14) 函数 QActive_post() 将指定的事件信号和参数直接发布到接收活动对象。直接事件发布是 QP-nano 支持的唯一事件传递机制。

- (15) 事件发布演示了如何将多个逻辑事件参数合并为 QP-nano 管理的单个标量参数。当然，您必须小心不要溢出使用 Q_PARAM_SIZE 宏配置的 QP-nano 参数的动态范围（参见清单 12.2(1)）。

- (16) 您使用 Q_TRAN() 宏指定转换的目标。

- (17) 状态“flying”（参见第 1 章图 1.6）嵌套在状态“active”中，因此状态处理程序 Ship_flying() 通过返回 Q_SUPER(&Ship_active) 指定超级状态。

#### 12.2.5 QP-nano 中的时间事件

QP-nano 为系统中的每个活动对象维护一个单独的私有时间事件（定时器）。这些定时器可以编程（武装）以在指定的时钟滴答数后生成保留的 Q_TIMEOUT 事件。在内部，QP-nano 仅将时间事件表示为一个递减计数器（通常占用 2 字节 RAM）。仅支持单次触发时间事件，因为周期性时间事件需要两倍的 RAM 来存储周期。Q_TIMEOUT 信号在 QP-nano 中预定义，是保留信号之一（类似于 Q_ENTRY、Q_EXIT 和 Q_INIT）。

清单 12.5 显示了 Tunnel 活动对象状态机的一个片段，该片段使用 QP-nano 时间事件在“game_over”状态中闪烁“Game Over”文本。

```
Listing 12.5 Using a QP-nano Time Event (file tunnel.c)
QState Tunnel_gameOver(Tunnel *me) {
    switch (Q_SIG(me)) {
    case Q_ENTRY_SIG: {
        QActive_arm((QActive *)me, BSP_TICKS_PER_SEC/2); // 1/2 sec */
        me->blink_ctr = 5*2; // * 5a timeout */
        BSP_drawString((GAME_SCREEN_WIDTH - 6*9)/2, 0, "Game Over");
        return (QState)0;
    }
```





```c
case Q_EXIT_SIG: {
    QActive_disarm((QActive *)me);
    BSP_updateScore(0);    /* clear the score on the display */
    return (QState)0;
}
case Q_TIMEOUT_SIG: {
    QActive_arm((QActive *)me, BSP_TICKS_PER_SEC / 2); /* 1/2 sec */
    BSP_drawNString((GAME_SCREEN_WIDTH - 6*9) / 2, 0,
    (me->blink_ctr == 1) ? "Game Over" : " ");
    if ((--me->blink_ctr == 0)) { /* blinked enough times? */
        Q_TRAN(&Tunnel_demo);
        return (QState)0;
    }
}
return (QState)&Tunnel_active;
}
```

- (1) 与活动对象关联的定时事件被设置为在指定的时钟滴答数后过期。通常，定时事件的武装发生在进入状态的入口动作中。

**注意**
在武装定时事件时，必须小心不要超过内部递减计数器的预配置动态范围。动态范围可通过 qpn_port.h 头文件中的宏 QF_TIMEEVT_CTR_SIZE 进行配置（参见清单 12.2(2)）。

- (2) 定时事件可以被解除武装。解除武装通常发生在退出状态的退出动作中。在任何时刻，你也可以通过调用 QActive_arm() 重新武装正在运行的定时器，这只是替换定时器递减计数器的值。

**注意**
QP-nano 定时事件可以轻松用作看门狗定时器。你可以通过不断调用 QActive_arm() 重新武装此类定时事件，使其永不过期。

- (3) 在预编程超时后，定时器生成 Q_TIMEOUT 事件，你可以像处理分派到状态机的任何其他事件一样处理它。

- (4) 你可以通过每次定时事件过期时重新武装一次性定时事件来实现周期性超时。请注意，周期通常是编译时常量，不占用宝贵的 RAM。

#### 12.2.6 QP-nano 中“Fly ‘n’ Shoot”应用程序的板级支持包

QP-nano 调用几个平台特定的回调函数，你必须定义这些函数，通常在板级支持包（BSP）中。除了回调函数，你还必须定义所有中断服务例程（ISR），详细内容将在第 12.5.1 节和第 12.6.4 节中解释。清单 12.6 显示了 DOS 环境中“Fly ‘n’ Shoot”游戏的 BSP 的最重要元素。

```
Listing 12.6 BSP for the “Fly ‘n’ Shoot” game under DOS (file bsp.c)
#include "qp_port.h"
#include "game.h"
#include "bsp.h"
/*---------------------------------------------------------*/
/* local-scope objects ------------------------------------*/
static void interrupt (*dosTmrISR)(void);
static void interrupt (*dosKbdISR)(void);
#define TMR_VECTOR 0x08
#define KBD_VECTOR 0x09
/*---------------------------------------------------------*/
(1) static void interrupt tmrISR(void) { /* 80x86 enters ISRs with int. locked */
    QF_tick(); /* process all armed time events */
    QActive_postISR((QActive *)&AO_Time, TIME_TICK_SIG, 0);
    QActive_postISR((QActive *)&AO_Ship, TIME_TICK_SIG, 0);
    QActive_postISR((QActive *)&AO_Missile, TIME_TICK_SIG, 0);
    outputb(0x20, 0x20); /* write EOI to the master PIC */
/*---------------------------------------------------------*/
void BSP_init(void) {
...
}
/*---------------------------------------------------------*/
void BSP_drawBitmap(uint8_t const *bitmap, uint8_t width, uint8_t height) {
    Video_drawBitmapAt(0, 8, bitmap, width, height);
}
/*---------------------------------------------------------*/
void BSP_drawString(uint8_t x, uint8_t y, char const *str) {
    Video_drawStringAt(x, 8 + y*8, str);
}
/*..........................................................................*/
void BSP_updateScore(uint16_t score) {
    if (score == 0) {
        Video_clearRect(68, 24, 72, 25, VIDEO_BGND_RED);
    }
    Video_printNumAt(68, 24, VIDEO_FGND_YELLOW, score);
}
/*..........................................................................*/
(6) void QF_onStartup(void) {
    dosTmrISR = getvect(TMR_VECTOR); /* save the original DOS vectors ... */
    dosKbdISR = getvect(KBD_VECTOR);
    QF_INT_LOCK();
    setvect(TMR_VECTOR, &tmrISR);
    setvect(KBD_VECTOR, &kbdISR);
    QF_INT_UNLOCK();
}
/*..........................................................................*/
(7) void QF_onIdle(void) {
    if (dosTmrISR != (void interrupt (*)(void))0) { /* DOS vectors saved? */
        QF_INT_LOCK();
        setvect(TMR_VECTOR, dosTmrISR);
        setvect(KBD_VECTOR, dosKbdISR);
        QF_INT_UNLOCK();
    }
    _exit(0); /* exit to DOS */
}
/*..........................................................................*/
(8) void QF_onIdle(void) { /* see NOTE01 */
    QF_INT_UNLOCK();
}
/*..........................................................................*/
(9) void Q_onAssert(char const Q_ROM * const Q_ROM_VAR file, int line) {
    QF_stop(); /* stop QF and cleanup */
}
```

- (6) 回调函数 QF_onStartup() 在 QP-nano 启动所有活动对象状态机但事件循环开始执行之前被调用。QF_onStartup() 用于配置和启动中断。

- (7) 函数 QF_stop() 停止 QP-nano 并将控制权返回给操作系统。此函数在深度嵌入式系统中很少使用，因为裸机系统根本没有可返回的操作系统。然而，在 DOS 版本中，QF_stop() 函数会恢复原始中断并退出到 DOS。

- (8) 此版本的“Fly 'n' Shoot”应用程序已隐式配置为使用“香草”协作内核（参见第 12.2.2 节末尾的注释）。香草内核在 QP-nano 中的工作方式与第 6 章第 6.3.7 节中描述的完全相同。特别是，QF_onIdle() 回调在中断被锁定时被调用，并且必须始终解锁中断。

- (9) 最后，在每个 QP-nano 应用程序中，你都需要提供断言失败回调 Q_onAssert()。QP-nano 使用与完整版 QP 相同的嵌入式系统友好型断言（参见第 6 章第 6.7.3 节）。

> 注意
> QP-nano 为 ISR 和任务级别提供不同的服务。你只能从中断中调用两个 QP-nano 函数：QF_tick() 和 QActive_postISR()。相反，你绝不应该从任务级别调用这两个函数。这种 API 分离与 QP-nano 中任务和中断的单独中断锁定策略密切相关。我将在第 12.3.2 节讨论 QP-nano 中断锁定策略。

#### 12.2.7 构建“Fly ’n’ Shoot”QP-nano应用程序

如图 12.2 所示，构建 QP-nano 应用程序比完整版 QP 更简单。你只需将两个 QP-nano 源文件 qepn.c 和 qfn.c 添加到项目中，并指示编译器在 <qp>/qpn/include\ 目录中搜索头文件。（如果你使用 QK-nano，还需要添加 qkn.c 源文件。）使用 Turbo C++ 1.01 编译器为 DOS 构建“Fly 'n' Shoot”游戏的项目文件位于 <qp>\qpn\examples\80x86\tcpp101\game\GAME.PRJ。同样，使用 IAR 编译器为 Cortex-M3 构建游戏的项目文件位于 C:\software\qpn\examples\cortex-m3\iar\game\ev-lm3s811\game.ewp。

![](img/7492738fd56bd2632c3f3134e0cf0873_664_0.png)

图 12.2：构建 QP-nano 应用程序。

### 12.3 QP-nano 结构

图 12.3 显示了 QP-nano 的主要元素及其与应用程序级代码（例如“Fly ’n’ Shoot”游戏示例）的关系。与所有实时框架一样，QP-nano 提供中央基类 QActive，用于派生具体活动对象。QActive 类是抽象的，这意味着它不打算直接实例化，而仅用于派生活动对象结构，例如图 12.3 中所示的 Ship、Missile 和 Tunnel（另请参见第 1 章中的侧边栏“C++ 中的单继承”）。

默认情况下，QActive 类从 QEP-nano 事件处理器中定义的 QHsm 分层状态机类派生。这意味着通过继承，活动对象是 HSM 并继承 init() 和 dispatch() 状态机接口。QActive 还包含活动对象优先级，该优先级标识活动对象执行线程，以及事件队列和定时事件计数器。

作为一种选项，你可以配置 QP-nano 以从更简单的非分层状态机类 QFsm 派生 QActive。这样做可以消除分层状态机代码，根据目标 CPU 的代码密度，可以节省大约 300-500 字节的 ROM。

2 具体类是 OOP 术语，表示没有抽象操作或受保护构造函数的类。具体类可以实例化，而抽象类则不能。





![](img/7492738fd56bd2632c3f3134e0cf0873_665_0.png)

图 12.3：QEP-nano 事件处理器、QF-nano 实时框架以及“飞行射击”应用程序。

QEvent 类表示 QP-nano 中的事件。事件信号 qSignal 被 typedef 为一个字节（uint8_t）。此外，单个标量事件参数直接嵌入到事件中。你不能通过派生向事件添加任何其他参数。事件参数的大小可通过宏 Q_PARAM_SIZE 进行配置。在 QP-nano 中，状态机类 QHsm（以及更简单的 QFsm）包含当前事件。状态机内的事件计入事件队列长度。

QP-nano 还引入了活动对象控制块结构 QActiveCB，其中包含编译时已知的只读数据元素（参见清单 12.1(7)）。每个 QP 应用程序都必须定义常量数组 QF_active[]，该数组包含应用程序中所有活动对象的已初始化活动对象控制块。

QF_active[] 数组的长度必须与 qpn_port.h 头文件中的 QF_MAX_ACTIVE 宏完全匹配。QF_active[] 数组中活动对象控制块的顺序决定了活动对象的优先级。

#### 12.3.1 QP-nano 源代码、示例和文档

清单 12.7 显示了构成 QP-nano 的目录和文件。请注意，<qp>/qpn/examples 目录包含针对各种嵌入式目标的多个 QP-nano 可执行示例。特别是，我在 <qp>/qpn/examples\80x86\tcpp101\ 目录中提供了第 5 章描述的所有状态设计模式。QP-nano 目录 <qp>/qpn\doxygen\ 还包含由 Doxygen 实用程序从源代码生成的“QP-nano 参考手册”。该参考手册提供 HTML 和 CHM Help 格式。

```
Listing 12.7 QP-nano code organization
<qp>/qpn\ - QP-nano root directory
|--include\ - Platform independent QP header files
|--qassert.h - QP-nano assertions (Section 6.7.3 in Chapter 6)
|--qepn.h - QP-nano platform-independent interface
|--qfn.h - QF-nano platform-independent interface
|--qkn.h - QK-nano platform-independent interface
|--source\ - QF-nano platform-independent source code (*.C files)
|--qepn.c - QF-nano platform-independent source code
|--qfn.c - QF-nano platform-independent source code
|--qkn.c - QK-nano platform-independent source code
|--examples\ - Platform-specific QP examples
|--80x86\ - Examples for the 80x86 processor
|--+tcpp101\ - Examples with the Turbo C++ 1.01 compiler
|--+comp\ - "Orthogonal Component" pattern (Chapter 5)
|--+defer\ - Deferred Event" pattern (Chapter 5)
|--+dpp\ - DPP application (Chapter 7)
|--+dpp\qk\ - DPP application with QK
|--+game\ - "Fly 'n' Shoot" game example
|--+dbg\ - Debug build
|--+GAME.EXE Debug executable
|--+GAME.PRJ - Turbo C++ project to build the Debug version
|--+qpn_port.h - QP-nano port
|--+game.h - The application header file
|--+bsp.c - BSP for the application
|--+main.c
|--+...
+   - +-game-qk/ - "Fly 'n' Shoot" game example with QK-nano
+   - +-history/ - "Transition to History" pattern (Chapter 5)
+   - +-hook\ - "Ultimate Hook" pattern (Chapter 5)
+   - +-pelican\ - QP/CAN crossing example (see Section 12.7)
+   - +-pelican-qk\ - PELICAN crossing example with QK-nano
+   - +-qhsmstat\ - QHsmStat example (Section 2.3.15 in Chapter 2)
+   - +-reminder\ - "Reminder" pattern (Chapter 5)
+   - +-cortex-m3\ - Examples for the Cortex-M3 processor
+   - +-iar\ - Examples with the IAR compiler
+     - +-game-ev-1m38i81 - "Fly 'n' Shoot" game example
+     - +-game-qk-ev-1m38i81 - "Fly 'n' Shoot" game example with QK-nano
+     - +-pelican-ev-1m38i81 - PELICAN crossing example (see Section 12.7)
+   - +-pelican-qk-ev-1m38i81 - PELICAN crossing example with QK-nano
+   - +-msp430\ - Examples for the MSP430 processor
+   - +-iar\ - Examples with the IAR compiler
+     - +-bomb-e2430 - Time bomb example (Section 3.6 in Chapter 3)
+     - +-bomb-qk-e2430 - Time bomb with QK-nano
+     - +-dpp-e2430 - Simplified DPP application
+     - +-pelican-e2430 - PELICAN crossing example (see Section 12.7)
+     - +-pelican-qk-e2430 - PELICAN crossing example with QK-nano
+   - +-qhsmstat-e2430 - QHsmStat example (Section 2.3.15 in Chapter 2)
+   - +-doxygen\ - QP documentation generated with Doxygen
+   - +-html - "QP-nano Reference Manual" in HTML format
+   - +-index.html - The starting HTML page for "QP-nano Reference Manual"
+   - +-...
+   - +-doxyfile - Doxygen configuration file to generate the Manual
+   - +-qpn.chm - QP-nano Reference Manual* in CHM Help format
+   - +-qpn_rev.h - QP-nano revision history
```

#### 12.3.2 QP-nano 中的临界区

QP-nano 与完整版 QP 一样，通过短暂锁定和解锁中断来实现临界区的原子执行。然而，与完整版 QP 不同，QP-nano 为任务级代码使用单独的中断锁定策略，为 ISR 使用不同的策略。ISR 策略用于 QP-nano 函数 `QActive_postISR()` 和 `QF_tick()`。任务级策略用于所有其他 QP-nano 服务。

> **注意**
> 
> 由于活动对象和 ISR 的中断锁定策略 *不同*，你绝不应在任务中调用用于 ISR 的 QP-nano 函数（`QActive_postISR()` 和 `QF_tick()`），反之，你也不应在 ISR 中调用任务级 QP-nano 函数。

### 任务级中断锁定

对于任务级（由活动对象调用的代码），QP-nano 采用简单的无条件锁定和解锁策略，如第 7 章的第 7.3.2 节所述。在此策略中，退出临界区时中断始终无条件解锁，无论进入临界区之前中断是锁定还是解锁状态。清单 12.8 中所示的 QP-nano 宏 QF_INT_LOCK() / QF_INT_UNLOCK() 封装了编译器提供的从 C 锁定和解锁中断的实际机制。你需要查阅 CPU 和编译器的文档，以了解如何在特定系统中实现中断锁定和解锁。

| 清单 12.8 任务级 QP-nano 中断锁定和解锁宏示例 |
|---|
| `#define QF_INT_LOCK() disable()` |
| `#define QF_INT_UNLOCK() enable()` |

简单的任务级“无条件锁定和解锁中断”策略与低端 MCU 的架构非常契合。临界区速度快且简单直接，但不允许临界区嵌套。QP-nano 内部从不嵌套临界区，但你应注意在自己的代码中不要嵌套临界区。

> **注意**
> 
> 由于大多数 QP-nano 函数在内部锁定中断，你绝不应在已建立的临界区内调用 QP-nano 函数。

### ISR 级中断锁定

对于 ISR 级，QP-nano 提供三种临界区实现选项。第一个默认选项是不执行任何操作，这意味着 ISR 内部既不锁定也不解锁中断。当中断不能嵌套时，此策略很合适，因为在这种情况下，整个 ISR 代表一段临界区代码，除非你在 ISR 主体中显式解锁中断。但是，在 ISR 内部解锁中断通常不宜，因为大多数低端微控制器并非真正设计用于处理中断嵌套。低端 MCU 通常缺乏完全优先级的中断控制器，且无法承受由中断嵌套引起的更大堆栈需求。

> **注意**
> 
> 在没有中断控制器的情况下在 ISR 内部解锁中断可能导致各种优先级反转，包括中断递归抢占自身的病态情况。

如果允许中断嵌套，QP-nano 为 ISR 提供了另外两种中断锁定策略。其中第一个选项是在 ISR 内部使用任务级中断策略。如清单 12.9 所示，你通过定义宏 QF_ISR_NEST 来选择此策略。在这种情况下，函数 QActive_postISR()（以及调用 QActive_postISR() 的 QF_tick()）将无条件使用宏 QF_INT_LOCK() 锁定中断，并使用 QF_INT_UNLOCK() 解锁中断。当然，为了避免临界区嵌套，你有责任确保在从 ISR 调用 QActive_postISR() 或 QF_tick() 之前中断已解锁。

```
Listing 12.9 The ISR-level policy of “unconditional interrupt locking and unlocking”

#define QF_ISR_NEST
/* QF_ISR_KEY_TYPE not defined */
```

> **注意**
> 
> 如果出于某种原因中断可以嵌套，你应始终定义宏 QF_ISR_NEST。

最后，QP-nano 还支持更高级的“保存和恢复中断状态”策略（参见第 7 章的第 7.3.1 节）。清单 12.10 显示了此策略的示例。此策略成本最高，但也最可靠，因为只有在进入临界区时中断处于解锁状态，退出临界区时才会解锁中断。

```
Listing 12.10 Example of ISR-level policy of “saving and restoring interrupt status”

(1) #define QF_ISR_NEST
(2) #define QF_ISR_KEY_TYPE int
(3) #define QF_ISR_LOCK(key_) ((key_) = int_lock())
(4) #define QF_ISR_UNLOCK(key_) int_unlock(key_)
```





- (1) 宏 QF_ISR_NEST 告诉 QP-nano 中断可以嵌套。

- (2) 宏 QF_ISR_KEY_TYPE 指示“中断键”变量的数据类型，该变量保存中断状态。在 qpn_port.h 头文件中定义此宏向 QF-nano 框架表明，ISR 使用“保存和恢复中断状态”策略。

- (3) 宏 QF_ISR_LOCK() 封装了中断锁定机制。该宏接受参数 key_，用于保存中断锁定状态。

- (4) 宏 QF_ISR_UNLOCK() 封装了恢复中断状态的机制。该宏从参数 key_ 中恢复中断状态。

作为示例，在 ISR 的“保存和恢复中断状态”中断锁定策略有用的地方，请考虑基于流行 ARM7 或 ARM9 内核的 MCU，例如 Atmel 的 AT91 系列、NXP 的 LPC 系列、TI 的 TMS470 系列、ST 的 STR7 和 STR9 系列等。ARM7/ARM9 架构支持两种称为 FIQ 和 IRQ 的中断。在大多数基于 ARM 的 MCU 中，IRQ 中断通常在矢量中断控制器中优先级排序，但 FIQ 通常不是。这意味着您绝不应在 FIQ 中断中解锁中断，但应在 IRQ 中解锁中断，以允许优先级控制器完成其工作。先进的“保存和恢复中断状态”策略可以安全地用于 FIQ 和 IRQ 中断（另请参见 [Samek 07a]）。

#### 12.3.3 QP-nano 中的状态机

与完整版 QP 类似，QP-nano 包含一个名为 QEP-nano 的分层事件处理器。QEP-nano 支持分层和非分层状态机。QEP-nano 与完整版 QEP 唯一的区别在于，QEP-nano 中的当前事件直接嵌入到状态机中。这样，当前事件可通过“me”指针供状态机访问，无需作为参数传递给状态处理函数。除此之外，QEP-nano 支持与完整版 QEP 相同的功能集，包括具有入口和退出动作以及嵌套初始转换的完全分层状态机。清单 12.11 显示了 QHsm 基础结构（类）的声明，该结构用于在 QP-nano 中派生 HSM。

### 清单 12.11 QHsm 结构及相关函数（文件 <qp>\qp\include\qepn.h）

```
(1) typedef uint8_t QState; /* status returned from a state-handler function */
(2) typedef QState (*QStateHandler)(struct QHsmTag *me);

typedef struct QHsmTag {
(3) QStateHandler state; /* current active state of the HSM (private) */
(4) QEvent const *e; /* currently processed event in the HSM (protected) */
} QHsm;

(5) #define QHsm_ctor (me_, initial_) ((me_)->state = (initial_))
(6) void QHsm_init (QHsm *me);
#ifndef QP_REENTRANT
(7) #else
void QHsm_dispatch(QHsm *me, Q_REENTRANT);
(8) #endif
(9) QState QHsm_top (QHsm *me);
(10) #define Q_SIG(me_) (((QFsm *)(me_))->evt.sig)
#if (Q_PARAM_SIZE != 0)
#define Q_PAR(me_) (((QFsm *)(me_))->evt.par)
#endif
(12) #define Q_RET_HANDLED ((QState)0)
(13) #define Q_RET_IGNORED ((QState)1)
(14) #define Q_RET_TRAN ((QState)2)
(15) #define Q_RET_SUPER ((QState)3)
(16) #define Q_HANDLED() (Q_RET_HANDLED)
(17) #define Q_IGNORED() (Q_RET_IGNORED)
(18) #define Q_TRAN(target_) (((QFsm *)me_)->state = (QStateHandler)(target_), Q_RET_TRAN)
(19) #define Q_SUPER(super_) (((QFsm *)me_)->state = (QStateHandler)(super_), Q_RET_SUPER)
```

- (1) 此 typedef 将 QState 定义为一个字节，用于向事件处理器传递事件处理状态（另请参见行 (12-15)）。

- (2) 此 typedef 将 QStateHandler 定义为指向状态处理函数的指针。如您所见，QP-nano 中的状态处理函数仅接受“me”指针，不接受事件参数。

- (3) QHsm 结构存储状态变量 state，它是指向状态处理函数的指针。通常，函数指针仅需要 2 或 4 字节 RAM，具体取决于给定的 CPU 和 C 编译器选项。

- (4) 在 QP-nano 中，QHsm 结构还存储当前事件 `evt`，其占用 1 到 5 字节 RAM，具体取决于配置宏 `Q_PARAM_SIZE`（另请参见清单 12.2(1)）。

- (5) QHsm“构造函数”类函数宏将状态变量初始化为定义初始转换的初始伪状态函数。请注意，初始转换在此点并未实际执行。

- (6) `QHsm_init()` 函数触发状态机中的初始转换。

- (7,8) `QHsm_dispatch()` 函数将一个事件分发到状态机。

注意

针对 8 位 MCU 的某些编译器，尤其是针对 8051 的 Keil C51 编译器，由于 8051 的有限堆栈架构，默认不会生成符合 ANSI-C 标准的可重入函数。这些编译器允许使用特殊的扩展关键字（例如 Keil C51 中的 "reentrant"）将特定函数专门设置为可重入。宏 `Q_REENTRANT` 默认定义为空，以便与符合 ANSI-C 标准的编译器配合使用，但可以定义为 "reentrant"，以便与 Keil C51 以及可能的其他嵌入式编译器配合使用。

- (9) `QHsm_top()` 函数是 _顶层状态_ 的分层状态处理程序。不显式嵌套在任何其他状态中的应用程序级状态处理函数将 `&QHsm_top` 指针返回给事件处理器。

- (10) `Q_SIG()` 宏提供对状态机中嵌入的当前事件信号的访问。

- (11) `Q_PAR()` 宏提供对状态机中嵌入的当前事件标量参数的访问。仅在配置了事件参数时才定义该宏。

- (12-15) 这些常数定义了从状态处理函数返回给 QEP-nano 事件处理器的状态。QEP-nano 中的状态值与完整版 QEP 中的相同。

- (16) 状态处理函数在处理当前事件时返回宏 `Q_HANDLED()`。

- (17) 状态处理函数在忽略（不处理）当前事件时返回宏 `Q_IGNORED()`。

- (18) `Q_TRAN()` 宏封装了转换，与完整版 QEP 中的做法完全相同。`Q_TRAN()` 宏使用 *逗号表达式* 定义。逗号表达式从左到右求值，而整个表达式的类型和值是最右操作数。在此情况下，最右操作数是操作（转换）的状态，由状态处理函数返回。此设计的关键在于，`Q_TRAN()` 宏可用于从 `QFsm` 或 `QHsm` 派生（继承）的结构，在 C 语言中这需要显式转换（上转换）到 `QFsm` 基础结构（另请参见第 1 章中的侧边栏“C 语言中的单继承”）。

- (19) `Q_SUPER()` 宏用于指定超级状态，与完整版 QEP 中的做法完全相同。`Q_SUPER()` 宏与 `Q_TRAN()` 宏非常相似，只是 `Q_SUPER()` 向事件处理器返回不同的状态。

#### 12.3.4 QP-nano 中的主动对象

如图 12.3 所示，QF-nano 实时框架提供了基础结构 `QActive`，用于派生特定于应用程序的主动对象。`QActive` 结合了以下三个基本元素：

- 它是一个状态机（派生自 `QHsm` 或 `QFsm`）。
- 它有一个事件队列。
- 它具有一个具有唯一优先级的执行线程。

清单 12.12 显示了 `QActive` 基础结构及相关函数的声明。

```
Listing 12.12 The QActive base class for derivation of active objects
(file <qp>/qpn/include/qfn.h)

typedef struct QActiveTag {
#ifdef QF_PSM_ACTIVE
(1)    QHsm super;          /* derives from the QHsm base structure */
#else
(2)    QFsm super;          /* derives from the QFsm base structure */
#endif
(3)    uint8_t prio;        /* active object priority 1 .. QF_MAX_ACTIVE */
(4)    uint8_t head;        /* index to the event queue head */
(5)    uint8_t tail;        /* index to the event queue tail */
}
```





```c
(6)    uint8_t nUsed;    /* number of events currently present in the queue */
(7)    #if (QF_TIMEEVT_CTR_SIZE == 0)
        QTimeEvtCtr tickCtr;    /* time event down-counter */
    #endif
    #ifdef QF_FSM_ACTIVE
(8)    #define QActive_ctor(me_, initial_) QHsm_ctor(me_, initial_)
    #else
(9)    #define QActive_ctor(me_, initial_) QFsm_ctor(me_, initial_)
    #endif
    #if (QP_PARAM_SIZE == 0)
(10)   void QActive_post(QActive *me, QSignal sig, QPar par);
(11)   void QActive_postISR(QActive *me, QSignal sig, QPar par);
    #else
(12)   void QActive_post(QActive *me, QSignal sig);
(13)   void QActive_postISR(QActive *me, QSignal sig);
    #endif
    #if (QF_TIMEEVT_CTR_SIZE == 0)
(14)   void QF_tick(void);    /* single-byte tick counter? */
(15)   #if (QF_TIMEEVT_CTR_SIZE == 1)
        #define QActive_arm(me_, tout_) ((me_)->tickCtr = (QTimeEvtCtr)(tout_))
(16)   #define QActive_disarm(me_) ((me_)->tickCtr = (QTimeEvtCtr)0)
(17)   #else /* multi-byte tick counter */
        void QActive_arm(QActive *me, QTimeEvtCtr tout);
(18)   void QActive_disarm(QActive *me);
    #endif /* (QF_TIMEEVT_CTR_SIZE == 1) */
    #endif /* QF_TIMEEVT_CTR_SIZE == 0 */
```

- (1) 默认情况下（当未定义宏 QF_FSM_ACTIVE 时），QActive 结构体派生自 QHsm 基础结构体，这意味着活动对象是 QP-nano 中的层次状态机。

- (2) 但是，当你在 qpn_port.h 中定义宏 QF_FSM_ACTIVE 时，QActive 结构体派生自 QFsm 基础结构体。在这种情况下，活动对象是传统的“扁平”状态机。

- (3) 活动对象记住其唯一优先级，在 QP-nano 中该优先级是 QF_active[] 数组的索引。QP-nano 中的优先级编号与全功能版 QP 相同。最低可能的任务优先级是 1，较高的优先级值对应更高紧急程度的活动对象。允许的最大活动对象优先级由宏 QF_MAX_ACTIVE 决定，在 QP-nano 中不能超过 8。优先级零保留给空闲循环。

- (4,5) 这些是事件队列缓冲区的头索引和尾索引。

- (6) nUsed 数据成员表示当前队列中存在的事件数量。这个数量包括状态机本身嵌入的额外事件，而不仅仅是环形缓冲区中的事件数量，因此 nUsed 为零表示队列为空。

- (7) 时间事件递减计数器仅在你在 qpn_port.h 中定义 QF_TIMEEVT_CTR_SIZE 时存在。成员 'tickCtr' 是在每次 QF_tick() 调用中递减的内部递减计数器（参见下一节）。当递减计数器达到零时，时间事件会被发布。

- (8,9) 活动对象构造函数归结为调用基类构造函数，该构造函数是 QHsm_ctor() 或 QFsm_ctor()，具体取决于宏 QF_FSM_ACTIVE 的定义。

- (10-13) 函数 QActive_post() 和 QActive_postISR() 的签名取决于事件参数的存在或缺失。

- (14) QP-nano 函数 QF_tick()（参见下一节）处理超时事件。仅在配置了时间事件时才提供此函数。

- (15,16) 在任何字长至少为 8 位的 CPU 上，设置单字节变量是原子的。在这种情况下，QActive_arm() 和 QActive_disarm() 操作不需要使用临界区。为了速度，它们被实现为宏。

| 注意 |
| --- |
| 活动对象内部的 tick 计数器同时从任务级别和 QF_tick() 访问，QF_tick() 从 ISR 级别调用。为了防止 tick 计数器损坏，必须以原子方式访问它们。 |

- (17,18) 对于多字节 tick 计数器，我假设它们由多条机器指令更新。在这种情况下，QActive_arm() 和 QActive_disarm() 操作被声明为使用内部临界区的函数。

#### 12.3.5 QP-nano 中的系统时钟滴答

要管理时间事件，QP-nano 要求你从名为系统时钟滴答的周期性时间源调用 QF_tick() 函数（参见第 6 章，“系统时钟滴答”）。系统时钟滴答通常以 10Hz 到 100Hz 的速率运行。

清单 12.13 显示了 QF_tick() 的实现。在 QP-nano 中，此函数只能从时钟滴答 ISR 调用。QF_tick() 必须始终运行完成且永远不能抢占自身。特别是，调用 QF_tick() 的时钟滴答 ISR 不得允许抢占自身。此外，QF_tick() 不应从两个不同的 ISR 调用，因为它们可能会互相抢占。

清单 12.13 QF_tick() 函数（文件 <qp>/qp\n\source\qfn.c）

```c
(1) void QF_tick(void) {
(2)     static uint8_t p;    /* declared static to save stack space */
(3)     p = (uint8_t)QF_MAX_ACTIVE;
(4)     do {
(5)         static QActive *a;    /* declared static to save stack space */
(6)         a = (QActive *)QROM_PTR(QF_active[p].act);
(7)         if (a->tickCtr == (QTimeEvtCtr)0) {
(8)             if (--a->tickCtr == (QTimeEvtCtr)0) {
(9)                 #if (QP_PARAM_SIZE == 0)
(10)                    QActive_postISR(a, (QSignal)Q_TIMEOUT_SIG, (QParam)0);
... 
} while ((--p != (uint8_t)0);
}
```

- (1) 临时变量 'p'（活动对象的优先级）被声明为 static 以节省栈空间。

**注意**

许多旧的但仍然非常流行的低端微控制器（例如，8051 和 PIC）具有非常有限的栈。对于这些 CPU，用常规 RAM 交换节省栈空间是非常可取的。

- (2) 所有活动对象从最高优先级 QF_MAX_ACTIVE 开始扫描，这也是应用程序中活动对象的确切数量（参见清单 12.1(12)）。

- (3) 我使用 do 循环以避免第一次遍历时检查循环条件。活动对象的数量 QF_MAX_ACTIVE 保证至少为一，因此我不需要检查它。

- (4) 临时变量 'a'（指向活动对象的指针）被声明为 static 以节省栈空间。

- (5) 活动对象指针从 ROM 数组 QF_active[] 加载，该数组将活动对象优先级映射到活动对象指针。

- (6) 给定活动对象的时间事件在 tick 计数器非零时运行。

- (7) tick 计数器被递减并与零进行比较。当达到零时，时间事件会自动禁用自身。

- (8,9) QF_tick() 通过 QActive_postISR() 函数将 Q_TIMEOUT_SIG 事件发布到拥有该计数器的活动对象。因此，QF_tick() 只能从 ISR 上下文调用。

- (10) 循环继续处理高于零的所有活动对象优先级。

### 12.4 QP-nano 中的事件队列

QP-nano 中的每个活动对象都有自己的事件队列。队列由位于所有活动对象派生自的 QActive 结构体内部的一个事件组成，加上分配在活动对象外部的事件环形缓冲区。

图 12.4 显示了 QP-nano 用于管理活动对象事件队列的数据结构。常量数组 QF_active[] 存储活动对象“控制块”，它们是 QActiveCB 结构体的实例。每个 QF_active[] 元素包含指向活动对象 act 的指针、指向环形缓冲区队列的指针以及环形缓冲区末尾元素的索引 end。所有这些元素在编译时为每个活动对象初始化。

QActive 结构体存储在运行时变化的事件队列元素。队列存储由外部用户分配的环形缓冲区队列加上存储在状态机内部的当前事件 evt 组成（参见清单 12.11(4)）。所有分发到状态机的事件都必须通过“当前事件”evt 数据成员，如图 12.4 中的虚线所示。环形缓冲区外部的这个额外位置通过经常绕过缓冲来优化队列操作，因为在大多数情况下，队列在空和非空状态之间交替，每次队列中只有一个事件存在。

![](img/7492738fd56bd2632c3f3134e0cf0873_678_0.png)

图 12.4：QP-nano 中 QF_active[] 数组、QActive 结构体和事件队列环形缓冲区之间的关系。

**注意**

在极端情况下，当足够的队列深度仅为一个事件时，整个环形缓冲区可以完全消除。在这种情况下，你不分配环形缓冲区，并使用 NULL 作为队列指针和零作为有效队列长度来初始化 QF_active[] 数组（参见清单 12.1(9-11)）。

来自 QF_active[] 的环形缓冲区索引 head 和 tail 以及 end 相对于队列指针。这些索引管理一个环形缓冲区队列，客户端必须将其预分配为 QEvent 类型事件的连续数组。事件始终从尾索引处提取。新事件插入到头索引，这对应于 FIFO 排队。当提取事件时，尾索引始终递减，当插入事件时，头索引也递减。end 索引限制了 head 和 tail 索引的范围，这些索引必须在达到零时“环绕”到 end。效果是 head 和 tail 索引围绕环形缓冲区逆时针移动，如图 12.4 中的箭头所示。

### 12.4.1 QP-nano 中的就绪集（QF_readySet_）

QP-nano 包含一个协作式“原生”内核和一个名为 QK-nano 的抢占式 RTC 内核。要在这两个内核中的任何一个中执行高效调度，



QP-nano 在名为 QF_readySet_ 的单字节中维护应用程序中所有活动对象事件队列的全局状态。如图 12.5 所示，QF_readySet_ 是一个位掩码，表示系统中所有非空事件队列的“就绪集”。QF_readySet_ 字节中的每个位对应一个活动对象。例如，QF_readySet_ 中的位号 n 为 1，当且仅当优先级为 n+1 的活动对象的事件队列非空（位传统上从 0 开始编号，而 QP-nano 中的优先级从 1 开始编号）。采用这种表示法，向优先级为 p 的空队列发布事件会将 QF_readySet_ 位图中的位号 p-1 设置为 1。相反，从优先级为 q 的队列中删除最后一个事件会清除 QF_readySet_ 位图中的位号 q-1。显然，对全局 QF_readySet_ 位图的所有操作都必须在临界区内进行。

![](img/7492738fd56bd2632c3f3134e0cf0873_679_0.png)

#### 12.4.2 从任务级别发布事件 (QActive_post())

Listing 12.14 展示了 QActive_post() 函数的实现，该函数用于在一个活动对象向另一个活动对象发布事件。你绝不应该使用此函数从 ISR 中发布事件，因为它使用任务级别中断锁定策略。

### 列表 12.14 QActive_post() 函数 (文件 <qp>/<qpn>/source/qfn.c)

```c
#if (Q_ACTIVE_SIZE == 0)
    void QActive_post(QActive *me, QSignal sig, QParam par) {
#else
    void QActive_post(QActive *me, QSignal sig) {
#endif
    QF_INT_LOCK(); {
        if (me->nUsed == (uint8_t)0) { /* is the queue empty? */
            ++me->nUsed; /* update number of events */
        }
        Q_SIG(me) = sig; /* deliver the event directly */
#if (Q_ACTIVE_SIZE == 0)
        Q_PAR(me) = par;
#endif
        QF_readySet_ |= Q_ROM_BYTE(1_pow2lkup[me->prio]); /* set the bit */
#ifdef QF_PREEMPTIVE
        QF_schedule_(); /* check for synchronous preemption */
#endif
    } else {
        QF_PCB_ = QF_active[me->prio]; /* the queue must be able to accept the event (cannot overflow) */
        Q_ASSERT(me->nUsed < Q_ROM_BYTE(QF_PCB_->end)); /* update number of events */
        ++me->nUsed; /* insert event into the ring buffer (FIFO) */
        (QEvent *)Q_ROM_PTR(QF_PCB_->queue)[me->head].sig = sig;
#if (Q_EVENT_SIZE == 0)
        (QEvent *)Q_ROM_PTR(QF_PCB_->queue)[me->head].par = par;
#endif
        if (me->head == (uint8_t)0) {
            me->head = Q_ROM_BYTE(QF_PCB_->end); /* wrap the head */
        }
        --me->head;
    }
    QF_INT_UNLOCK();
}
```

- (1,2) QActive_post() 函数的签名取决于你是否配置了带参数或不带参数的事件。
- (3) 向事件队列的任务级发布始终发生在任务级临界区中。
- (4,5) 当事件队列为空时，新事件会直接复制到状态机内部的当前事件中。
- (6) 活动对象优先级对应的位会在 `QF_readySet_` 位掩码中被设置。常量查找表 `1_pow2lkup[]` 的初始化如下：对于所有优先级 `p`（1 到 8），`1_pow2lkup[p] == (1 << (p-1))`。
- (7) 当配置了抢占式 QK-nano 内核时（参见第 12.6 节），会调用抢占式调度程序来处理潜在的同步抢占。（当活动对象向更高优先级的任务发布事件时，会发生同步抢占。）
- (8) 全局 `QF_pCB_` 变量保存指向位于 ROM 中的活动对象控制块 `&QF_active[me->prio]` 的指针。

`QF_pCB_` 在 qpn.c 源文件顶部定义如下：

```c
QActiveCB const * Q_ROM * Q_ROM_VAR QF_pCB_;
```

`QF_pCB_` 变量仅在 QP-nano 函数内部局部使用，但我使用它是为了避免向堆栈加载临时变量。这样的全局变量可以安全共享，因为所有用法都发生在代码的临界区内。

- (9) 断言确保队列可以接受此事件。

> **注意**
> 
> QP-nano 将无法向队列发布事件视为一个 *错误*。此断言是 *事件交付保证策略* 的一部分（参见第 6 章第 6.7.6 节）。应用程序设计者（你）有责任为手头的工作适当调整事件队列的大小。

- (10,11) 新事件会被复制到环形缓冲区的头索引处。
- (12) 会检查头索引是否需要回绕。
- (13) 如果需要回绕，头索引会移动到缓冲区末端。这使缓冲区变成循环缓冲区。
- (14) 头索引始终递减，包括回绕后立即递减。我选择递减头（以及 `tail`）索引，因为这比递增索引能实现更高效的实现。在这种情况下，回绕发生在零处而非末端。将变量与常量零进行比较比任何其他比较都更高效。
- (15) 解锁中断以退出临界区。

#### 12.4.3 从 ISR 级别发布事件 (QActive_postISR())

Listing 12.15 展示了 QActive_postISR() 函数的实现，该函数用于从 ISR 向活动对象发布事件。你绝不应该使用此函数从活动对象发布事件，因为它使用 ISR 特定的临界区机制（参见第 12.3.2 节）。

### 列表 12.15 QActive_postISR() 函数
(文件 <qp>/qpn/source/qfn.c)

```c
#if (Q_PARAM_SIZE == 0)
void QActive_postISR(QActive *me, QSignal sig, QParam par)
#else
void QActive_postISR(QActive *me, QSignal sig)
#endif
{
    #ifdef QF_ISR_NEST
    #ifdef QF_ISR_KEY_TYPE
    QF_ISR_KEY_TYPE key;
    #endif
    QF_ISR_LOCK(key);
    #else
    QF_INT_LOCK();
    #endif
    if (me->nUsed == (uint8_t)0) {
        ++me->nUsed;    /** update number of events */
        Q_SIG(me) = sig;    /** deliver the event directly */
#if (Q_PARAM_SIZE == 0)
    Q_PAR(me) = par;
#endif
    QF_readySet_ |= Q_ROM_BYTE(1_pow2lkup[me->prio]);  /** set the bit */
    }
    else {
    QF_PCB_ = QF_active[me->prio];
    /** the queue must be able to accept the event (cannot overflow) */
    Q_ASSERT(me->nUsed < Q_ROM_BYTE(QF_PCB_->end));
    ++me->nUsed;    /** update number of events */
    /** insert event into the ring buffer (FIFO) */
    (QEvent *)Q_ROM_PTR(QF_PCB_->queue)[me->head].sig = sig;
#if (Q_PARAM_SIZE == 0)
    (QEvent *)Q_ROM_PTR(QF_PCB_->queue)[me->head].par = par;
#endif
    if (me->head == (uint8_t)0) {
        me->head = Q_ROM_BYTE(QF_PCB_->end);  /** wrap the head */
    }
    else {
    --me->head;
    }
    }
    #ifdef QF_ISR_NEST
    #ifdef QF_ISR_KEY_TYPE
    QF_ISR_UNLOCK(key);
    #endif
#else
    QF_INT_UNLOCK();
#endif
#endif
}
```

- (1) 仅在允许中断嵌套时才锁定中断。
- (2) 如果你定义了 `QF_ISR_KEY_TYPE`，QP-nano 使用“保存和恢复中断状态”的高级策略。
- (3) 该高级策略需要一个名为 key 的临时变量。
- (4) 中断状态会保存到 key 变量中，并锁定中断。
- (5) 如果你没有定义 `QF_ISR_KEY_TYPE`，QP-nano 使用“无条件中断解锁”的简单策略，这与任务级别完全相同。

> **注意**
> ISR 级别的事件发布操作 `QActive_postISR()` *不会* 调用 QK-nano 调度程序，因为任务永远无法同步抢占 ISR（与列表 12.14(7) 相比）。

### 12.5 QP-nano 中的协作式“香草”内核

默认情况下，QP-nano 使用简单的协作式“香草”调度程序，其工作方式与我在第 6 章第 6.3.7 节中描述的完全相同。列表 12.16 显示了 `qfn.c` 源文件中的 `QF_run()` 函数，该函数实现了整个“香草”内核。

### 列表 12.16 协作式“香草”内核
(文件 <qp>/qpn/source/qfn.c)

```c
(1) #ifndef QF_PREEMPTIVE
(2)     void QF_run(void) {
(3)         static uint8_t const Q_ROM Q_ROM_VAR isrPrio2Key[] = {
(4)             static QActive *a;    /* declared static to save stack space */
```





```c
(5) static uint8_t p; /* declared static to save stack space */
(6) /* trigger initial transitions in all registered active objects... */
(7) for (p = (uint8_t)0; p < (uint8_t)QF_MAX_ACTIVE; ++p) {
(8) a = (QActive *)QF_ROM_PTR(QF_active_[p]);
(9) QASSERT(a != 0); /* QActive *() */ /* QActive(p) must be initialized */
(10) a->prio = p; /* set the priority of the active object */
(11) #ifndef QF_FSM_ACTIVE
(12) QFsm_init((QHsm *)a); /* take the initial transition in HSM */
(13) #else
(14) QFsm_init((QFsm *)a); /* take the initial transition in FSM */
(15) #endif
(16) QF_onStartup(); /* invoke startup callback */
(17) for (;;) { /* the event loop of the vanilla kernel */
(18) QF_INT_LOCK();
(19) if (QF_readySet_ == (uint8_t)0) {
(20) if (QF_MAX_ACTIVE > 4)
(21) if ((QF_readySet_ & 0xF0) == 0U) { /* upper nibble used? */
(22) p = (uint8_t)(Q_ROM_BYTE((log2Lookup[QF_readySet_ >> 4] + 4)) + 4);
(23) } /* upper nibble of QF_readySet_ is zero */
(24) else {
(25) p = Q_ROM_BYTE(log2Lookup[QF_readySet_]);
(26) }
(27) QF_INT_UNLOCK();
(28) a = (QActive *)Q_ROM_PTR(QF_active_[p].act);
(29) #ifndef QF_FSM_ACTIVE
(30) QHsm_dispatch((QHsm *)a); /* dispatch to HSM */
(31) #else
(32) QFsm_dispatch((QFsm *)a); /* dispatch to FSM */
(33) #endif
(34) QF_INT_LOCK();
(35) if ((--a->nUsed) == (uint8_t)0) { /* queue becoming empty? */
(36) QF_readySet_ &= Q_ROM_BYTE(invPow2Lookup[p]); /* clear the bit */
(37) }
(38) else
(39) QF_pCB_ = &QF_active_[a->prio];
(40) Q_SIGA = ((QEvent *)Q_ROM_PTR(QF_pCB_->queue))[a->tail].sig;
(41) #if (Q_PARM_SIZE == 0)
(42) Q_PAR(a) = ((QEvent *)Q_ROM_PTR(QF_pCB_->queue))[a->tail].par;
(43) #endif
(44) if (a->tail == (uint8_t)0) { /* wrap around? */
a->tail = Q_ROM_BYTE(QF_PCB__end); /* wrap the tail */
}
a->tail--;
QF_INT_UNLOCK();
}
else
QF_onIdle(); /* see NOTE01 */
}
}
#endif /* #ifndef QF_PREEMPTIVE */
```

- (1) 仅当非抢占式 QK-nano 内核 *未* 配置时，才会编译协作式 vanilla 内核。

- (2) 常量数组 log2Lkup[] 是二进制对数（以 2 为底的对数）查找表，定义为 log2Lkup[bitmap] == log2 (bitmap)，适用于 0 <= bitmap <= 15（参见第 7 章中的图 7.6）。以 2 为底的查找可快速确定位图中最高有效的 1 位。

- (3) 常量数组 invPow2Lkup[] 是按位取反的 2 的幂查找表，定义为 invPow2Lkup[p] == ~(1 << (p-1))，适用于所有优先级 p = 1..8。此查找表用于在 QF_readySet_ 位图中屏蔽位。

- (4.5) 临时变量 'a' 和 'p' 被定义为 static 以节省栈空间。

> **注意**
>
> QF_run() 内的静态变量 'p' 与 QF_tick() 内的类似变量 'p' 不同。您不能为两者重用同一静态变量，因为这些函数并发执行。

- (6) 此 for 循环触发所有活动对象的初始转换，从最低优先级的活动对象开始。

> **注意**
>
> 通常，应按优先级顺序初始化活动对象，因为最低优先级的活动对象往往拥有最长的事件队列。如果活动对象在初始转换中相互发布事件，这可能很重要。

- (7) 活动对象指针从 ROM 中的活动对象控制块获取。

- (8) 此断言确保 QF_active[] 数组已正确初始化。

- (9) 活动对象的此内部优先级与 QF_active[] 数组中的定义保持一致进行初始化。

> **注意**
>
> 活动对象实例 (QActive) 需要知道其优先级，以便通过索引 QF_active[] 数组快速访问相应的控制块 (QActiveCB)。

- (10,11) 活动对象状态机中的初始转换被触发。

- (12) QF_onStartup() 回调函数配置并启动中断。此函数在应用级别（在 BSP 中）实现。

- (13) 这是 "vanilla" 内核的事件循环。

- (14) 中断被锁定以访问 QF_readySet_ 就绪集。

- (15) 如果就绪集 QF_readySet_ 不为空，"vanilla" 内核有一些事件需要处理。

此时，vanilla 内核必须快速找到具有非空事件队列的最高优先级活动对象，这是通过二进制对数查找表实现的（参见第 7 章中的第 7.11.1 节）。然而，为了节省 ROM，QP-nano 中的 log2Lkup[] 查找表只能处理 0..15 的值，这仅覆盖 QF_readySet_ 位掩码的四个最低有效位。

- (16) 当活动对象数量大于 log2Lkup[] 查找表的范围时，我首先测试 QF_readySet_ 位掩码的高半字节。

- (17) 如果高半字节不为零，我将高半字节移动到低 4 位并应用 log2Lkup[] 查找表。然后我需要将 4 加到活动对象的优先级上。

- (18) 否则，我简单地将 log2Lkup[] 查找表应用于 QF_readySet_ 位掩码的低半字节。

- (19) 可以解锁中断。

- (20) 活动对象指针从 ROM 数组 QF_active[] 加载，该数组将活动对象优先级映射到活动对象指针。

- (21,22) 当前事件被分派到活动对象状态机。

> **注意**
>
> 将事件分派到状态机代表活动对象线程的 *运行至完成步骤*。

- (23) 处理当前事件后，中断再次被锁定以更新活动对象事件队列的状态。

- (24) 队列中的事件数量被递减并与零进行比较。

- (25) 如果队列正在变为空，QF_readySet_ 位掩码中的相应位通过使用 invPow2Lookup[] 查找表进行屏蔽来清除。

- (26) 否则，队列不为空，因此下一个事件必须从环形缓冲区复制到活动对象状态机内部的当前事件。全局指针 QF_pCB 被设置为指向 ROM 中活动对象 QF_active[me->prio] 的控制块。

- (27,28) 下一个事件从环形缓冲区的尾索引复制到状态机内部的当前事件。

- (29,30) 检查尾索引是否绕回。

- (31) 尾索引始终被递减。

- (32) 可以解锁中断。

- (33) 当所有活动对象事件队列都为空时，将采用 else 分支，这从定义上讲是 “vanilla” 内核的 *空闲条件*。

- (34) “vanilla” 内核调用 QF_onIdle() 回调函数，以便给应用程序一个机会将 MCU 置于低功耗睡眠模式。QF_onIdle() 函数通常在应用级别（在 BSP 中）实现。

> **注意**
>
> 大多数 MCU 提供软件控制的低功耗睡眠模式，这些模式旨在通过对 CPU 和各种外设进行时钟门控来降低功耗。为了确保安全地过渡到睡眠模式，“vanilla” 内核在中断锁定的情况下调用 `QF_onIdle()`。`QF_onIdle()` 函数必须始终在内部解锁中断，理想情况下与过渡到睡眠模式原子地进行。

#### 12.5.1 “vanilla” 内核下的中断处理

在 “vanilla” 内核下，中断处理与前台/后台架构一样简单。通常，您可以使用 C 编译器生成的 ISR。QP-nano 唯一的特别注意事项是，您需要在中断嵌套策略方面保持一致。特别是，如果您通过在 `qpn_port.h` 头文件中定义宏 `QF_ISR_NEST` 来配置嵌套中断，则需要保持一致，并在调用 QP-nano 函数 `QActive_postISR()` 或 `QF_tick()` 之前解锁中断。

#### 12.5.2 “vanilla” 内核下的空闲处理

空闲回调 `QF_onIdle()` 在 QP-nano 中的工作方式与完整版 QP 中完全相同。有关为各种 CPU 定义此回调函数的示例，请参见第 8 章中的第 8.2.4 节。

### 12.6 抢占式运行至完成 QK-nano 内核

QP-nano 包含一个名为 QK-nano 的抢占式运行至完成（RTC）内核，其工作方式与完整版 QP 中第 10 章描述的 QK 抢占式内核非常相似。我强烈建议您在决定使用 QK-nano 之类的抢占式内核之前，先阅读第 10 章中的第 10.1 节。

请注意，抢占式 QK-nano 内核对目标 CPU 和编译器的要求比非抢占式 vanilla 内核更高。通常，如果给定的处理器和编译器满足以下要求，则可以使用 QK-nano：

- 处理器支持可以容纳堆栈变量（而不仅仅是返回地址）的硬件堆栈。





- MCU具有足够的栈内存，允许至少两层任务嵌套，以便高优先级活动对象可以至少抢占一次低优先级活动对象。如果连这么多栈都没有，你将无法利用抢占式内核。

- C或C++编译器可以生成可重入代码。特别是，编译器必须能够在栈上分配自动变量。

例如，一些旧的CPU架构，如8位PIC MCU，没有C友好的栈架构，即使它们可能有足够的RAM，因此也不能轻松运行QK-nano。

### 12.6.1 QK-nano 接口 qkn.h

你只需在qpn_port.h头文件末尾包含QK-nano接口qkn.h，即可将QP-nano应用程序配置为使用QK-nano内核（而不是默认的“vanilla”内核）。清单12.17显示了qkn.h头文件。

```
Listing 12.17 QK-nano interface (file <qp>\qp\n\include\qkn.h)

#ifndef qkn_h
#define qkn_h

(1) #define QK_PREEMPTIVE 1

(2) void QK_init(void);
(3) void QK_schedule(void) Q_REENTRANT;
(4) void QK_onIdle(void);

(5) extern uint8_t volatile QK_currPrio_; /* current QK priority */

#ifndef QK_ISR_NEST
(6) #define QK_SCHEDULE() \
(7) if (QK_readySet_ != (uint8_t)0) { \
    QK_schedule(); \
    } else ((void)0)
#else
(8) extern uint8_t volatile QK_intNest_; /* interrupt nesting level */
(9) #define QK_SCHEDULE() \
    if ((QK_readySet_ != (uint8_t)0) && (QK_intNest_ == (uint8_t)0)) { \
    QK_schedule(); \
    } else ((void)0)
#endif
#ifdef QK_MUTEX
typedef uint8_t QMutex;
QMutex QK_mutexLock     (uint8_t prioCeiling);
void      QK_mutexUnlock(QMutex mutex);
#endif /* QK_MUTEX */
#endif
/* qkn_h */
```

- (1) qkn.h头文件定义了宏QK_PREEMPTIVE，用于配置QF-nano实时框架使用QK-nano抢占式内核，而不是协作式“vanilla”内核。

- (2) QK_init()函数执行CPU特定的初始化（如果需要此类初始化）。此函数是可选的，并非所有QK-nano移植都需要实现此函数。但是，如果提供了该函数，你的应用程序必须调用它，通常在BSP初始化期间调用。

- (3) QK_schedule()函数实现了QK-nano调度器。QK调度器始终从临界区调用，但可能会在内部解锁中断以启动任务。

**注意**

宏Q_REENTRANT告诉编译器生成符合ANSI-C标准的可重入函数代码。另请参见清单12.11(8)。

- (4) QK_onIdle()回调函数为应用程序提供自定义空闲处理的机会（另请参见清单12.18(11)）。

- (5) 全局变量QK_currPrio_表示当前运行任务的全局系统范围优先级。QK_currPrio_被声明为volatile，因为它可以在ISR中异步更改。

- (6) QK_SCHEDULE()封装了在中断退出时调用QK-nano调度器以处理异步抢占的操作。

- (7) 当不允许中断嵌套时，QK_SCHEDULE()宏仅在就绪集非空时才调用调度器。这样，当所有事件队列都为空时，可以避免函数调用开销。

- (8) 全局变量QK_intNest_表示全局系统范围的中断嵌套级别。QK_intNest_被声明为volatile，因为它可以在ISR中异步更改。

- (9) 当允许中断嵌套时，QK_SCHEDULE()宏仅在就绪集非空且结束的中断未嵌套于另一个中断时才调用调度器（另请参见第12.6.4节）。

- (10-12) 当你定义宏QK_MUTEX时，qkn.h定义了优先级天花板互斥体接口。

### 12.6.2 启动活动对象和QK-nano空闲循环

如清单12.17(1)所示，qkn.h头文件内部定义了宏QK_PREEMPTIVE，这导致消除了“vanilla”内核（另请参见清单12.16(1)），并用抢占式QK-nano内核替换它。特别是，函数QK_run()在QK-nano内核下具有不同的实现，如清单12.18所示。

```
Listing 12.18 Starting active objects and the QK-nano idle loop
(file <qp>\qpn\source\qkn.c)
/* Global-scope objects --------------------------------------------*/
(1) uint8_t volatile QK_currPrio_ = (uint8_t)(QF_MAX_ACTIVE + 1);
    #ifdef QF_ISR_NEST
(2)     uint8_t volatile QK_intNest_;
    #endif
/* extern QActiveCB const Q_ROM * Q_ROM_VAR QF_pCB_; /* ptr to A0 control block */
/* local objects ---------------------------------------------------*/
(4) static QActive *l_act; /* pointer to AO */
/* void QF_run(void) { ... */
(5)     static uint8_t p; /* declared static to save stack space */
(6)     for (p = (uint8_t)QF_p->p; p <= (uint8_t)QF_MAX_ACTIVE; ++p) {
        QActive *o = (QActive *)Q_ROM_PTR(QF_active[p].act);
    }
#ifndef QF_SM_ACTIVE
QHsm_init((QHsm *)l_act); /* initial transition */
#else
  QFsm_init((QFsm *)l_act);          /* initial transition */
#endif
}
QF_INT_LOCK();
(7)   QK_currPrio_ = (uint8_t)0;     /* set the priority for the QK idle loop */
(8)   QK_SCHEDULE();                /* process all events produced so far */
           QF_INT_UNLOCK();
(9)   QK_onStartup();                /* invoke startup callback */
(10)  for (;;) {                     /* enter the QK idle loop */
(11)    QK_onIdle();                /* invoke the on-idle callback */
           }
}
```

- (1) 全局变量QK_currPrio_表示当前运行任务的全局系统范围优先级。QK-nano优先级初始化为高于任何活动对象的级别，这在整个初始瞬态期间有效锁定了QK-nano调度器。

- (2) 全局变量QK_intNest_表示全局系统范围的中断嵌套级别。QK_intNest_仅在允许中断嵌套时才需要。

- (3) qkn.c模块重用全局变量QF_PCB_，该变量也用于qfn.c中定义的QActive_post()和QActive_postISR()（另请参见清单12.14和12.15）。

- (4) 静态变量l_act保存指向活动对象的指针，并在QK-nano函数之间共享。

- (5) 局部变量'p'（活动对象优先级）被声明为static以节省栈空间。

- (6) 应用程序中的所有活动对象都已初始化，方式与清单12.16(6-11)完全相同。

- (7) QK-nano优先级降低到空闲循环级别。

- (8) 调用QK-nano调度器以处理在活动对象初始化期间可能已发布到事件队列的所有事件。

- (9) QK_onStartup()回调函数配置并启动中断。此函数在应用程序级别（在BSP中）实现。

- (10) 这是QK-nano内核的空闲循环。

- (11) 空闲循环持续调用QK_onIdle()回调函数，以便应用程序有机会将CPU置于低功耗睡眠模式。QK_onIdle()函数通常在应用程序级别（在BSP中）实现。

注意

作为抢占式内核，QK-nano处理空闲处理的方式与非抢占式“vanilla”内核不同。具体来说，QK_onIdle()回调函数始终在中断解锁的情况下调用，不需要解锁中断（与QF_onIdle()回调不同）。此外，在QK_onIdle()内部转换到低功耗睡眠模式不需要在中断锁定的情况下进行。这种转换是安全的，不会导致任何竞争条件，因为只要有事件可供处理，抢占式内核就永远不会将上下文切换回空闲循环。

### 12.6.3 QK-nano调度器

调度器是QK-nano内核中最重要的部分。如第10章第10.2.3节所述，QK调度器在两个时间点被调用：(1) 当事件发布到活动对象的事件队列时（同步抢占），以及(2) 在ISR处理结束时（异步抢占）。在QActive_post()函数实现（清单12.14(7)）中，你已经看到QK-nano调度器如何被调用以处理同步抢占。在上一节中，你还看到了宏QK_SCHEDULE()的定义，它从中断上下文调用调度器以处理异步抢占。在这里，我描述QK-nano调度器本身。

QK-nano调度器只是一个普通的C函数QK_schedule()，其工作是高效地找到准备运行的最高优先级活动对象，并在其优先级高于当前服务的QK-nano优先级时执行它。为了完成这项工作，QK-nano调度器依赖于两个数据元素：准备运行的任务集QF_readySet_（第12.4.1节）和当前服务的任务优先级QK_currPrio_（清单12.17(5)）。清单12.19显示了QK_schedule()函数的完整实现。你肯定会在这个函数中认出许多我已经为非抢占式“vanilla”内核讨论过的元素。





#### Listing 12.19 抢占式 QK-nano 调度器
(file <qp>/qpn/source/qkn.c)

```
(1) void QK_schedule(void) QK_REENTRANT {
    static uint8_t const Q_ROM Q_ROM_VAR log2lkup[] = {
        0, 1, 2, 2, 3, 3, 3, 3, 4, 4, 4, 4, 4, 4, 4, 4
    };
    static uint8_t const Q_ROM Q_ROM_VAR invPow2lkup[] = {
        0xFF, 0xFE, 0xFD, 0xFB, 0xF7, 0xEF, 0xDF, 0xBF, 0x7F
    };
}
(2) uint8_t p;    /* the new highest-priority active object ready to run */
    /* determine the priority of the highest-priority AO ready to run */
#if (QF_MAX_ACTIVE > 4)
    if ((QF_readySet_ & 0xF0) != 0) {    /* upper nibble used? */
(3)        p = (uint8_t)((Q_ROM_BYTE(log2lkup[QF_readySet_ >> 4]) + 4));
    }
    else {    /* upper nibble of QF_readySet_ is zero */
(4)        p = Q_ROM_BYTE(log2lkup[QF_readySet_]);
    }
}
(5)    if (p > QK_currPrio_) {    /* is the new priority higher than the current? */
(6)        uint8_t pin = QK_currPrio_;    /* save the initial priority */
(7)        do {
(8)            QK_currPrio_ = p;    /* new priority becomes the current priority */
(9)            QF_INT_UNLOCK();    /* unlock interrupts to launch the new task */
            /* dispatch to HSM (execute the RTC step) */
(10)       #ifdef QF_FSM_ACTIVE
            QHsm_dispatch((QHsm *)Q_ROM_PTR(QF_active[p].act));
(11)       #else
            QFsm_dispatch((QFsm *)Q_ROM_PTR(QF_active[p].act));
(12)       #endif
            QF_INT_LOCK();    /* set cb and a again, in case they change over the RTC step */
(13)        QF_pCB_ = &QF_active[p];
(14)        l_act = *(QActive *)Q_ROM_PTR(QF_pCB_->act);
(15)        } while ((--l_act->nUsed) == (uint8_t)0); /* is queue becoming empty? */
            /* clear the ready bit */
(16)        QF_readySet_ &= Q_ROM_BYTE(invPow2lkup[p]);
        } else {
(17)            Q_SIG(l_act) = ((QEvent *)Q_ROM_PTR(QF_pCB_->queue))[l_act->tail].sig;
            #if (Q_PARAM_SIZE != 0)
(18)            Q_PAR(l_act) =
#endif
				((QEvent *)Q_ROM_PTR(QF_pCB_->queue))[l_act->tail].par;
(19)			if (l_act->tail == (uint8_t)0) {					/* wrap around? */
(20)				 l_act->tail = Q_ROM_BYTE(QF_pCB_->end); /* wrap the tail */
				 }
(21)			 --l_act->tail;					 /* always decrement the tail */
			 }
			 /* determine the highest-priority AO ready to run */
(22)		 if (QF_readySet_ != (uint8_t)0) {
			#if (QF_MAX_ACTIVE > 4)
(23)				 if ((QF_readySet_ & 0xF0) != 0) {		 /* upper nibble used? */
(24)					 p = (uint8_t)(Q_ROM_BYTE(log2lkup[QF_readySet_ >> 4]) + 4);
				 }
			#else
				 /* upper nibble of QF_readySet_ is zero */
			#endif
(25)				 p = Q_ROM_BYTE(log2lkup[QF_readySet_]);
			 }
			 else {
(26)				 p = (uint8_t)0;				 /* break out of the loop */
			 }
(27)		 } while (p > pin);					 /* is the new priority higher than initial? */
(28)		 QK_currPrio_ = pin;					 /* restore the initial priority */
(29)	 }
```

- (1) QK-nano 调度器必然是一个可重入函数。调度器总是在中断锁定的情况下被调用，但可能需要在内部解锁中断以启动任务。

- (2) 栈变量 'p' 将保存新的最高优先级活动对象（任务）的优先级，该任务已准备好运行。

> 注意
> 
> 'p' 变量 *必须* 必然分配在栈上，因为每个抢占级别都需要计算一个单独的副本，用于最高优先级的已准备运行的活动对象。编译器绝不应将 'p' 变量放置在静态内存中。出于这个原因，QK_schedule_() 函数在第 (1) 行被声明为“可重入”。

- (3,4) 通过二进制对数查找表，可以快速找到事件队列非空的最高优先级活动对象，其方式与 Listing 12.16(16-18) 中已解释的完全相同。

- (5) QK 调度器只有在新优先级高于当前正在执行任务的保存优先级时，才能启动任务。

> **注意**
> 
> QK-nano 调度器是一个间接递归函数。调度器调用任务函数，这些函数可能向其他任务发布事件，而其他任务又会调用调度器（同步抢占）。调度器也可能被中断服务例程（ISR）抢占，这些 ISR 在退出时也会调用调度器（异步抢占）。然而，这种递归只能在任务优先级持续增加的情况下继续。向较低或相同优先级任务（向自身发布）发布事件会因第 (5) 行的 `if` 语句而停止递归。

- (6) 为了处理抢占，QK-nano 调度器需要提高当前优先级。但是，在这样做之前，当前优先级会被保存到栈变量 `pin` 中。

> **注意**
> 
> `pin` 变量 *必须* 必然分配在栈上，因为每个抢占级别都需要保存其自身的当前优先级副本。编译器绝不应将 `pin` 变量放置在静态内存中。出于这个原因，`QK_schedule_()` 函数在第 (1) 行被声明为“可重入”。

- (7) `do` 循环将继续，只要调度器找到的优先级高于初始优先级 `pin` 的可运行任务。

- (8) 当前 QK-nano 优先级被提升到即将启动的最高优先级任务的级别。

- (9) 中断被解锁以启动新的 RTC 任务。

- (10,11) 当前事件被分发到活动对象状态机。

> **注意**
> 
> 将事件分发到状态机代表活动对象线程的 `run-to-completion step`。请注意，RTC 任务是在中断解锁的情况下执行的。

- (12) 在处理完当前事件后，中断被再次锁定以更新活动对象事件队列的状态。

- (13) 全局指针 QF_PCB_ 被设置为指向位于 ROM 中的活动对象 &QF_active[p] 的控制块。

- (14) 静态活动对象指针 l_act 被设置为指向优先级为 'p' 的活动对象。

> 注意
> 
> l_act 指向的活动对象与在第 10-11 行刚刚完成 RTC 步骤的对象相同。但是，我没有更早设置 l_act，因为当中断被解锁时，局部变量 l_act 可能已经改变。

- (15) 队列中的事件数量被递减，并与零进行比较。

- (16) 如果队列即将变为空，则通过使用 invPow2Lookup[] 查找表进行掩码操作，清除 QF_readySet_ 位图中的相应位。

- (17,18) 下一个事件从尾索引处的环形缓冲区复制到状态机内部的当前事件中。

- (19,20) 检查尾索引是否绕回。

- (21) 尾索引始终被递减。

- (22) 如果仍有活动对象准备运行。

- (23-25) 调度器找出下一个准备运行的最高优先级活动对象。

- (26) 如果 QF_readySet_ 证明为空，QK-nano 内核就没有更多工作要做了。变量 'p' 被设置为零，以便在下一步中终止 do-while 循环。

- (27) 只要 QK-nano 调度器仍然找到优先级高于初始优先级 pin 的可运行任务，while 条件就会循环回到步骤 7。

- (28) 循环终止后，当前 QK-nano 优先级必须恢复到初始级别。

- (29) QK-nano 调度器总是在中断锁定的情况下返回。

#### 12.6.4 QK-nano 中的中断处理

QK-nano 通常可以与 C 编译器合成的中断服务例程（ISR）一起工作，大多数嵌入式 C 交叉编译器都支持这种 ISR。然而，与非抢占式 vanilla 内核不同，抢占式 QK-nano 内核必须在进入和退出每个 ISR 时收到通知，以处理潜在的异步抢占。ISR 入口和退出时所需的特定操作取决于 ISR 的中断锁定策略。

当允许中断嵌套时（在 qpn_port.h 中定义了宏 QF_ISR_NEST），QK-nano 中的中断处理与第 10.3.3 节中针对完整版本 QK 描述的完全相同。特别是，中断嵌套计数器 QK_intNest_ 必须在中断入口时递增，在中断退出时递减。只有当中断嵌套计数器为零时，QK-nano 调度器才能被调用，这意味着调用的 ISR 没有嵌套在另一个 ISR 之上。

然而，当不允许中断嵌套时（在 qpn_port.h 中未定义宏 QF_ISR_NEST），QK-nano 允许比完整版本 QK 更简单的中断处理。具体来说，当中断不能嵌套时，您不需要在 ISR 入口时递增中断嵌套计数器（QK_intNest_），也不需要在 ISR 退出时递减它。事实上，当宏 QF_ISR_NEST 未定义时，QK_intNest_ 计数器甚至不可用。这种简化是可能的，因为 QP-nano 使用事件发布函数 QActive_postISR() 的特殊 ISR 版本，该版本不会调用 QK-nano 调度器。因此，无需在 ISR 内部防止同步抢占。Listing 12.20 显示了不允许中断嵌套时的简化中断处理。

```
Listing 12.20 ISR structure when interrupt nesting is not allowed

void interrupt yourISR(void) { /* typically entered with interrupts locked */
    /* QK_ISR_ENTRY() - empty */
    Clear the interrupt source, if necessary
    Execute ISR body, including calling QK-nano services, such as:
    QActive_postISR() or QK_tick()
    Send the EOI instruction to the interrupt controller, if necessary
    QK_SCHEDULE_(); /* QK_ISR_EXIT() */
}
```





#### 12.6.5 QK-nano 中的优先级天花板互斥量

QK-nano 以与完整版 QK 完全相同的方式支持优先级天花板互斥量机制（参见第 10 章中的第 10.4.1 节）。在 QK-nano 中，该功能默认禁用，但你可以通过在 qpn_port.h 头文件中定义宏 QK_MUTEX 来启用它。

### 12.7 PELICAN 过街示例

本章开头描述的“Fly 'n' Shoot”游戏示例展示了 QP-nano 的大部分功能，但未能演示 QP-nano 在非常小的 MCU 上运行。在本节中，我将描述行人灯控制（PELICAN）过街示例应用程序，它演示了非平凡的分层状态机、活动对象和 ISR 之间的事件交换、时间事件，甚至 QK-nano 抢占式内核。我能够将此应用程序压缩到仅具有 128 字节 RAM 和 2KB 闪存 ROM 的 MSP430-F2013 超低功耗 MCU 中。具体来说，随附代码已在德州仪器（Texas Instruments）的 eZ430-F2013 USB 闪存盘上进行测试。eZ430-F2013 是一个完整的开发工具，它在小型 USB 闪存盘封装中同时提供基于 USB 的调试器和 MSP430-F2013 开发板（参见图 12.6）。

随本书附带的代码包含适用于 MSP430、Cortex-M3 和 80x86/DOS 的多个 PELICAN 过街应用程序版本。对于每个目标 CPU，我提供两个版本：带有原生内核的非抢占式配置和抢占式 QK-nano 配置。这些示例的位置请参见第 12.3.1 节中的清单 12.7。

在描述 PELICAN 过街控制器状态机和 QP-nano 实现之前，我需要提供问题规范。PELICAN 过街（参见图 12.7）初始状态为允许车辆通行（车辆绿灯）且禁止行人通行（行人“不行走”信号）。要激活交通灯变化，行人必须在过街处按下按钮，这将生成 PEDS_WAITING 事件。作为响应，迎面而来的车辆会看到黄灯，几秒钟后变为红灯。接下来，行人会看到“行走”信号，不久之后变为闪烁的“不行走”信号。当“不行走”信号停止闪烁时，车辆再次获得绿灯。经过这个周期后，交通灯不会立即响应 PEDS_WAITING 按钮按下，尽管按钮“记住”已被按下。交通灯控制器在重复交通灯变化周期之前，始终会给车辆至少几秒钟的绿灯。另一个附加功能是，操作员随时可以使 PELICAN 过街脱机（通过提供 OFF 事件）。在“脱机”模式下，车辆会看到闪烁的红灯，行人会看到闪烁的“不行走”信号。操作员随时可以使过街重新上线（通过提供 ON 事件）。

3 撰写本文时，eZ430-F2013 USB 闪存盘在 TI 网站（www.ti.com/e2430）售价为 20 美元。

![](img/7492738fd56bd2632c3f3134e0cf0873_700_0.png)

图 12.6: eZ430-F2013 USB 闪存盘。

![](img/7492738fd56bd2632c3f3134e0cf0873_700_1.png)

图 12.7: 行人灯控制（PELICAN）过街。

### 12.7.1 PELICAN 过街状态机

图 12.8 显示了完整的 PELICAN 过街状态图。在图表后的说明部分中，我描述了其工作原理。如果您不熟悉 UML 状态机表示法的某些方面，请参阅本书的第一部分。

![](img/7492738fd56bd2632c3f3134e0cf0873_701_0.png)

图 12.8: PELICAN 过街状态机。

- (1) 在初始转换时，PELICAN 状态机进入“运行”状态，并为车辆显示红灯，为行人显示“不行走”信号。

- (2) “运行”状态具有嵌套初始转换到“carsEnabled”子状态。根据 UML 语义，进入超状态后必须执行此转换。

- (3) “carsEnabled” 状态具有嵌套初始转换到“carsGreen”子状态。根据 UML 语义，进入超状态后必须执行此转换。进入“carsGreen”会更改信号，为车辆显示绿灯，并设置时间事件，使其在 GREEN_TOUT 个时钟周期后超时。GREEN_TOUT 超时表示车辆绿灯的最短持续时间。

- (4) “carsGreen” 状态具有嵌套初始转换到“carsGreenNoPed”子状态。根据 UML 语义，进入超状态后必须执行此转换。“carsGreenNoPed” 状态是一个叶状态，意味着它没有子状态或初始转换。状态机在此状态下停止并等待。

- (5) 当 PEDS_WAITING 事件在“carsGreenNoPed” 状态中到达时，状态机转换到另一个叶状态“carsGreenPedWait”。请注意，状态机仍然保留在“carsGreen” 超状态中，因为车辆的最短绿灯期尚未过期。但是，通过转换到“carsGreenPedWait” 子状态，状态机会记住行人正在等待。

- (6) 但是，当 Q_TIMEOUT 事件在状态机仍处于“carsGreenNoPed” 状态时到达，状态机会转换到“carsGreenInt”（车辆可中断绿灯）状态。

- (7) “carsGreenInt” 状态通过立即转换到“carsYellow” 状态来处理 PEDS_WAITING 事件，因为车辆的最短绿灯期已过。

- (8) 另一方面，“carsGreenPedWait” 状态仅处理 Q_TIMEOUT 事件，因为行人已经在等待车辆最短绿灯期过期。

- (9) “carsYellow” 状态为车辆显示黄灯，并设置定时器，时长为黄灯持续时间。Q_TIMEOUT 事件导致转换到“pedsEnabled” 状态。该转换导致退出“carsEnabled” 超状态，该超状态为车辆显示红灯。

“carsEnabled” 和“pedsEnabled” 状态对实现了 PELICAN 过街的主要功能，即在允许车辆和允许行人之间交替。“carsEnabled” 的退出动作会禁用车辆（通过为车辆显示红灯），而“pedsEnabled” 的退出动作会禁用行人（通过向他们显示“不行走”信号）。UML 状态转换语义保证，无论以何种方式退出这些状态，都会执行这些退出动作，因此我可以确保行人始终会在“pedsEnabled” 状态之外收到“不行走”信号，车辆始终会在“carsEnabled” 状态之外收到红灯。

| 注意 |
| :--- |
| “carsEnabled” 和“pedsEnabled” 状态中的退出动作保证对过街的互斥访问，这是本应用程序的主要安全问题。 |

- (10) “pedsEnabled” 状态具有嵌套初始转换到“pedsWalk” 子状态。根据 UML 语义，进入超状态后必须执行此转换。进入“pedsWalk” 的入口动作会向行人显示“行走”信号，并设置定时器，时长为该信号的持续时间。

- (11) Q_TIMEOUT 事件触发转换到“pedsFlash” 状态，在该状态中，“不行走”信号会闪烁。我使用 PELICAN 状态机的内部变量 me->pedFlashCtr 来计算闪烁次数。

- (12,13) Q_TIMEOUT 事件触发两个具有互补守卫条件的内部转换。当 me->pedFlashCtr 计数器为偶数时，“不行走”信号被打开。当它为奇数时，“不行走”信号被关闭。无论哪种情况，计数器始终递减。

- (14) 最后，当 me->pedFlashCtr 计数器达到零时，Q_TIMEOUT 事件触发转换到“carsEnabled” 状态。该转换导致执行“pedsEnabled” 状态的退出动作，该动作为行人显示“不行走”信号。PELICAN 过街的生命周期随后重复。

至此，PELICAN 过街的主要功能已完成。但是，我仍需添加“脱机”操作模式，由于状态层次结构，这实际上非常容易。





(15) "operational" 超级状态中的 OFF 事件触发向 "offline" 状态的转换。状态层次结构确保 OFF 转换被 "operational" 超级状态的所有直接或传递子状态继承，因此无论状态机当前处于哪个子状态，OFF 事件始终触发向 "offline" 的转换。还要注意退出动作的语义仍然适用，因此在退出 "operational" 状态时，PELICAN 过路口将处于一致的安全状态（汽车和行人均被禁用）。

(16) "offline" 状态的子状态中的 Q_TIMEOUT 事件会导致汽车和行人信号灯闪烁，如问题规范中所述。

(17) ON 事件可以随时通过触发向 "operational" 状态的转换来中断 "offline" 模式。

QP-nano 中 PELICAN 状态机的实际实现非常简单，完全遵循我在第 12.2.4 节中为 Ship 状态机描述的相同简单规则。PELICAN 应用程序的源代码位于目录 <qp>/qpn/examples/msp430/iar/pelican-ez430 中。

#### 12.7.2 行人主动对象

实际的 PELICAN 过路口控制器硬件肯定会提供一个按钮用于生成 PED_WAITING 事件，以及一个开关用于生成 ON/OFF 事件。但是 eZ430 USB 闪存盘没有按钮或任何其他提供外部输入的方式（参见图 12.6）。对于 eZ430，我需要在单独的状态机中模拟行人/操作员。这实际上是一个展示如何将第二个状态机（主动对象）纳入应用程序的好机会。

行人主动对象非常简单。它定期将 PED_WAITING 事件发布到 PELICAN 主动对象，并不时通过发布 OFF 事件后跟 ON 事件将过路口设为离线。我留给你作为练习，从文件 <qp>/qpn/examples/msp430/iar/pelican-ez430/ped.c 中的源代码绘制行人状态机的状态图。请注意，在 QP 应用程序中对源代码进行这种"逆向工程"非常容易，因为代码始终是状态机的精确规范。

#### 12.7.3 带 QK-nano 内核的 MSP430 QP-nano 移植

PELICAN 和行人主动对象以及 main.c 模块的源代码实际上对所有目标 CPU 都是相同的，但每个目标都需要特定的 QP-nano 移植。在本节中，我描述了带有抢占式 QK-nano 内核的 MSP430 QP-nano 移植。QP-nano 移植由 qpn_port.h 头文件和 bsp.c 源文件中的 BSP 实现组成。

在 PELICAN 过路口示例中使用抢占式内核并不能真正得到该应用宽松时序要求的证明。我描述抢占式 QP-nano 配置主要是为了演示 QK-nano 内核非常轻量，甚至可以适合内存受限的 MCU，例如 MSP430-F2013。随本书附带的代码还包含了 eZ430 目标的 PELICAN 过路口示例的非抢占式版本（参见清单 12.7）。

带有抢占式 QK-nano 内核的 eZ430 PELICAN 过路口示例位于目录 <qpn>/examples/msp430/iar/pelican-qk-ez430/ 中。清单 12.21 和 12.22 分别显示了 qpn_port.h 头文件和 bsp.c 源文件。此移植已使用免费的 IAR Embedded Workbench for MSP430 v4.10A KickStart 版进行编译。

```
Listing 12.21 QP-nano Port to MSP430 with QK-nano
(file <qpn>/qpn\\examples\\msp430\\iar\\pelican-qk-ez430\\qpn_port.h)

#ifndef qpn_port.h
#define qpn_port.h

#define QL_NFPSK
#define Q_PARAMS_SIZE 0
#define QF_TIMEEVT_CTR_SIZE 1

/* maximum # active objects--must match EXACTLY the QF_active[] definition */
(1) #define QF_MAX_ACTIVE 2

(2) #define QF_INT_LOCK() /* interrupt locking policy for IAR compiler */
    _disable_interrupt();
(3) #define QF_INT_UNLOCK() _enable_interrupt();
(4) /*#define QF_ISR_NEST*/ /* nesting of ISRs not allowed */

(5) #define QK_ISR_ENTRY() ((void)0) /* interrupt entry and exit for QK */
(6) #define QK_ISR_EXIT() QF_SCHEDULE_()

(7) #include <intrinsics.h> /* contains prototypes for the intrinsic functions */
(8) #include <stdint.h> /* Exact-width integer types. WG14/N843 C99 Standard */
    #include "qepn.h" /* QEP-nano platform-independent public interface */
    #include "qfn.h" /* QF-nano platform-independent public interface */
(9) #include "qkn.h" /* QK-nano platform-independent public interface */
    #endif /* qpn_port.h */
```

- (1) PELICAN 过路口应用程序使用两个主动对象（PELICAN 和行人）。
- (2,3) IAR 编译器提供了非常高效的用于锁定和解锁中断的内置函数。
- (4) 此 QP 移植中不允许 ISR 嵌套。
- (5,6) QK-nano 的中断入口和退出宏与中断嵌套策略一致定义（参见清单 12.20）。
- (7) IAR 头文件 <intrinsics.h> 提供内置函数的声明，例如 __disable_interrupt() 和 __enable_interrupt()。
- (8) IAR 编译器符合 C99 标准并提供标准头文件 <stdint.h>，该文件定义了精确宽度的整数类型。
- (9) QK-nano 通过包含 qkn.h 头文件进行配置。

```
Listing 12.22 BSP for MSP430 with QK-nano
(file <qpn>/qpn/examples/msp430/iar/pelican-qk-ez430/bsp.c)

(1) #pragma vector = TIMERA0_VECTOR
__interrupt void timerA_ISR(void) {
(2) QK_ISR_ENTRY(); /* inform QK-nano about ISR entry */
(3) QF_TICK(); /* inform QK-nano about ISR exit */
(4) QK_ISR_EXIT();
}
void BSP_init(void) {
    WDTCTL = WDTPW + WDTHOLD; /* Stop WDT */
    P1DIR = 0x01; /* P1.0 output */
    CCTL0 = CCIE; /* P1.0 output */
    CCR0 = (BSP_SMCLK + BSP_TICKS_PER_SEC/2) / BSP_TICKS_PER_SEC; /* SMCLK, upmode */
    TACTL = (TASSEL_2 | MC_1); /* SMCLK, upmode */
}
void QK_onStartup(void) {
(6) CCTL0 = CCIE; /* CCR0 interrupt enabled */
}
void QK_onIdle(void) { /* see NOTE2 */
    __low_power_mode_0(); /* adjust the low-power mode to your application */
}
void BSP_signalPeds(enum BSP_PedsSignal sig) {
    if (sig == PEDS_DONT_WALK) {
        LED_on();
    }
    else {
        LED_off();
    }
}
/* QK_onKicker(char const Q_ROM * const Q_ROM_VAR file, int line) */
(void)file; /* avoid compiler warning */
(void)line; /* avoid compiler warning */
}
```

- (1) QK-nano 可以使用 C 编译器合成的 ISR。在 MSP430 中，如同大多数 CPU 一样，进入 ISR 时中断被锁定。
- (2) 宏 QK_ISR_ENTRY() 通知 QK-nano 正在进入 ISR。

> **注意**
> 
> 尽管此宏在此特定移植中不执行任何操作，但我喜欢使用它以与 QK_ISR_EXIT() 保持对称。这还允许我更改中断锁定策略而无需修改 ISR。

- (3) ISR 调用专为 ISR 上下文设计的 QP-nano 服务。
- (4) 宏 QK_ISR_EXIT() 通知 QK-nano 正在退出 ISR。
- (5) BSP 初始化将系统时钟滴答定时器配置为以预定义速率 BSP_TICKS_PER_SEC 滴答（我在 bsp.h 中设置为 20Hz）。
- (6) 启动回调启用系统时钟滴答 ISR。这是 PELICAN 过路口应用程序中唯一的 ISR。
- (7) QK-nano 的空闲回调转换到 LPM1 模式，这是超低功耗 MSP430 架构中提供的许多低功耗睡眠模式之一。在您的应用程序中，应根据特定要求调整电源模式。

> **注意**
> 
> 在 MSP430 中应用低功耗模式时，QK_onIdle() 函数实际上只被调用一次，空闲循环停止。这是因为 MSP430 内核将电源控制位保留在 CPU 的 SR 寄存器中，该寄存器在中断返回时会自动恢复。因此，当选择省电模式时，CPU 在返回到空闲循环时会停止。如果您希望在进入睡眠前在 QK-nano 空闲循环中执行一些处理，则需要在每个 ISR 中调用 __low_power_mode_off_on_exit() 以清除堆栈 SR 寄存器中的电源控制位。

#### 12.7.4 QP-nano 内存使用

为了让您了解 QP-nano 的内存使用情况，表 12.1 和 12.2 显示了 QP-nano 组件在各种配置宏设置下的内存占用。表 12.1 的数据来自 MSP430 v4.10A 的 IAR 编译器（KickStart 版），而表 12.2 的数据来自 ARM Cortex-M3 v5.11 的 IAR 编译器（也是 KickStart 版）。在两种情况下，我都选择了高/大小优化级别。

表 12.1 和 12.2 的第一列列出了对 QP-nano 中 RAM 或 ROM 使用有显著影响的配置宏。我省略了 QF_ISR_NEST 和 QF_ISR_KEY_TYPE 宏，因为它们对表中显示的代码或数据大小几乎没有影响（尽管定义 QF_ISR_KEY_TYPE 会有些增加堆栈使用量。）

MSP430 和 Cortex-M3 都提供良好的代码密度，IAR 编译器为这些 CPU 架构生成出色的机器代码。（我曾见过旧 CPU 架构（例如 8051 或 PIC）的结果要差得多。）因此，您应将表 12.1 和 12.2 中的数据视为 QP-nano 的最小内存占用，而非平均结果。表 12.1 的主要意图是让您大致了解各种选项的相对成本，而不是为您提供绝对准确的测量结果。





注意

表 12.1 和 12.2 仅显示 QP-nano 组件直接使用的内存，但不包括应用程序所需的内存。特别是，你看不到堆栈使用情况或活动对象及其事件队列所需的 RAM。

#### 表 12.1：各种配置参数设置下 QP-nano 内存使用量（字节）（MSP430/IAR 编译器/优化-高/大小）

| 配置编号 | Q_NFSM | Q_NHSM | Q_PARAM_SIZE | Q_TIMEEVT_CTR_SIZE | QF_MAX_ACTIVE | QK_PREEMPTIVE | qepn.c (RAM/ROM) | qfn.c (RAM/ROM) | qkn.c (RAM/ROM) | QP-nano 总计 (RAM/ROM) |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | 0 | 0 | 4 | | | 0/110 | 6/420 | N/A | 6/530 |
| 2 | | ✓ | 2 | 0 | 4 | | 0/110 | 6/474 | N/A | 6/584 |
| 3 | | ✓ | 0 | 0 | 8 | | 0/110 | 6/504 | N/A | 6/614 |
| 4 | | ✓ | 2 | 2 | 8 | | 0/110 | 9/578 | N/A | 9/688 |
| 5 | ✓ | | 2 | 2 | 8 | | 0/634 | 9/578 | N/A | 9/1,212 |
| 6 | | 2 | 2 | 8 | | | 0/722 | 9/578 | N/A | 9/1,300 |
| 7 | | ✓ | 0 | 0 | 4 | ✓ | 0/110 | 3/207 | 4/246 | 7/563 |
| 8 | | ✓ | 2 | 0 | 4 | ✓ | 0/110 | 3/238 | 4/268 | 7/616 |
| 9 | | ✓ | 0 | 0 | 8 | ✓ | 0/110 | 3/207 | 4/292 | 7/609 |
| 10 | | ✓ | 2 | 2 | 8 | ✓ | 0/110 | 6/313 | 4/314 | 10/737 |
| 11 | ✓ | | 2 | 2 | 8 | ✓ | 0/634 | 6/313 | 4/314 | 10/1,261 |
| 12 | | 2 | 2 | 8 | | ✓ | 0/722 | 6/313 | 4/314 | 10/1,349 |

各种 QP-nano 配置分别列于表 12.1 和 12.2 中，分别对应非抢占式“香草”内核（配置 1–6）和抢占式 QP-nano 内核（配置 7–12）。在每个组中，较简单的配置排在较昂贵的配置之前。例如，绝对最小的配置编号 1 消除了 HSM 代码（因此仅提供基本 FSM 支持），不使用事件参数，不使用时间事件，并且最多支持四个活动对象。这个最小

#### 表 12.2：各种配置参数设置下 QP-nano 内存使用量（字节）（ARM Cortex-M3/IAR 编译器/优化-高/大小）

| 配置编号 | Q-NFSM | Q-NHSM | Q-PARAM_SIZE | QF_TIMEEVT_CTR_SIZE | QF_MAX_ACTIVE | QK_PREEMPTIVE | qeepn.c (RAM/ROM) | qfn.c (RAM/ROM) | qkn.c + qkln.s (RAM/ROM) | QP-nano 总计 (RAM/ROM) |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | ✓ | 0 | 0 | 4 | | 0/110 | 12/406 | N/A | 12/516 |
| 2 | | ✓ | 2 | 0 | 4 | | 0/110 | 12/456 | N/A | 12/566 |
| 3 | | ✓ | 0 | 0 | 8 | | 0/110 | 12/426 | N/A | 12/536 |
| 4 | | ✓ | 2 | 2 | 8 | | 0/110 | 13/550 | N/A | 13/660 |
| 5 | ✓ | | 2 | 2 | 8 | | 0/620 | 13/550 | N/A | 13/1,170 |
| 6 | | | 2 | 2 | 8 | | 0/702 | 13/550 | N/A | 13/1,252 |
| 7 | | ✓ | 0 | 0 | 4 | ✓ | 0/110 | 8/224 | 8/334 | 16/668 |
| 8 | | ✓ | 2 | 0 | 4 | ✓ | 0/110 | 8/260 | 8/350 | 16/720 |
| 9 | | ✓ | 0 | 0 | 8 | ✓ | 0/110 | 8/224 | 8/374 | 16/708 |
| 10 | | ✓ | 2 | 2 | 8 | ✓ | 0/110 | 9/334 | 8/390 | 17/834 |
| 11 | ✓ | | 2 | 2 | 8 | ✓ | 0/620 | 9/334 | 8/390 | 17/1,334 |
| 12 | | | 2 | 2 | 8 | ✓ | 0/702 | 9/334 | 8/390 | 17/1,426 |

配置显然非常有限。然而，配置编号 4 已经相当合理。它仍然仅提供非分层 FSM，但包括事件参数、时间事件和最多八个活动对象，代码空间成本不到 700 字节。

毫无疑问，从 ROM 角度看，最昂贵的功能是 HSM 支持，大约需要 650 字节（例如，比较配置编号 4 和 5 或 10 和 11）。另一方面，与“香草”内核相比，QK-nano 抢占式内核仅使 ROM 占用量增加 50–100 字节。显然，QK-nano 的真正成本在于增加的堆栈要求，而表 12.1 和 12.2 未显示此内容。

相比之下，使用 IAR 编译器为 Cortex-M3 编译的完整版 QP⁴ 需要 2,718 字节的 ROM（QEP 组件 616 字节，QF 组件 2,102 字节 ROM）以及配置八个活动对象时的 121 字节 RAM。这大致对应表 12.2 中的 QP-nano 配置编号 6。

### 12.8 总结

低端 MCU 是嵌入式系统的一个非常重要的市场细分领域，因为每年销售数十亿单位的此类设备。这些小型 MCU 无法很好地由传统内核或 RTOS 支持，因为后者需要太多的 RAM。然而，QP-nano 证明了事件驱动框架可以扩展到非常小的系统，起步大约需要 2KB 的 ROM 和约 100 字节的 RAM。很可能，QP-nano 是行业中支持 UML 风格分层状态机和活动对象的最小事件驱动框架。

⁴ C 和 C++ 版本的占用基本相同，C++ 版本仅大出微不足道的 24 字节 ROM，占总代码大小不到 1%。

# QP 和 QP-nano 的许可政策

> 任何开源软件许可方都应考虑双重许可选项，以此吸引新客户。
> ——Lawrence Rosen，开源促进会（OSI）总法律顾问兼秘书

本书中描述的所有软件，以及可从配套网站 http://www.quantum-leaps.com/psicc2 或任何其他来源下载的软件，均采用双重许可模式提供，该模式结合了开源软件分发机制和传统闭源软件许可模式。

### A.1 开源许可

本书中描述的所有软件均根据自由软件基金会发布的 GNU 通用公共许可证第 2 版（GPL2）提供，并在本附录的 A.5 节中复制。

GPL2 许可证可能是最知名、最成熟的开源许可证。它与开源定义完全兼容，得到自由软件基金会的认可，并已获得开源促进会的批准 [Rosen 05]。

请注意，GPL2 适用于软件的分发方式，而非使用方式。在这方面，GPL2 可能具有限制性，因为 GPL2 第 2(b) 节要求，如果你根据版权法分发原始软件或基于该软件的任何衍生作品，则必须也按照 GPL2 开源许可证的条款发布所有此类衍生作品。GPL2 明确规定，以二进制形式（例如，嵌入设备中）分发原始软件或基于它的任何衍生作品也代表软件的分发。

要了解有关 QP 或 QP-nano 开源许可的更多信息，或为开源社区贡献作品，请访问 www.quantum-leaps.com/licensing/open.htm 或通过以下电子邮件地址联系 Quantum Leaps, LLC：dev@quantum-leaps.com。

### A.2 闭源许可

如果您正在开发和分发传统的闭源应用程序，可以购买一种 *商业许可*，该许可专门为有兴趣保留其代码 *专有* 状态的用户设计。这种替代许可之所以可能，是因为 Quantum Leaps LLC 拥有 QP 和 QP-nano 软件的所有知识产权，作为版权所有者，可以以多种方式对软件进行许可。Quantum Leaps 的商业许可明确取代 GPL2 开源许可证。这意味着，当您根据商业许可对软件进行许可时，您明确不在开源许可证下使用该软件，因此不受其任何条款的约束。

要了解有关商业许可选项、定价和技术支持的更多信息，并申请商业许可，请访问 www.quantum-leaps.com/licensing 或通过以下电子邮件地址联系 Quantum Leaps LLC：info@quantum-leaps.com。

### A.3 评估软件

QP 和 QP-nano 软件的开放特性允许任何人在 GPL2 开源许可证下评估软件。在这方面，评估双重许可软件相对于嵌入式系统市场中仍然普遍的高度受监管的试用许可做法具有巨大优势。

显然，当您决定*分发*原始软件的任何部分或基于它的任何衍生作品时，您必须根据 GPL2 第 2(b) 节的要求使您的软件向公众提供，或者可以购买 A.2 节中描述的一种商业许可。

### A.4 非营利组织、学术机构和私人个人

如果您代表非营利组织或学术机构，应考虑使用 GPL2 将您的应用程序作为开源软件项目发布



license。这样一来，您就可以免费在 GPL2 许可证下使用 QP 或 QP-nano 软件。如果您有充分理由不按照 GPL2 发布您的应用程序，则应购买商业许可证之一。请注意，非营利组织可以申请免费的商业许可证，这些许可证将被宽松地批准。

如果您是私人个人，只要您不*分发*它们，就可以自由将 QP 或 QP-nano 软件用于个人应用程序。如果您以任何方式分发该软件，则必须在 GPL2 和商业许可证之间做出选择。

请注意，即使您分发（ship）自己的应用程序的免费演示版本，这些规则也适用。

### A.5 GNU 通用公共许可证 第 2 版

GNU 通用公共许可证
第 2 版，1991 年 6 月

版权所有 (C) 1989, 1991 自由软件基金会公司。
第 2 版，1991 年 6 月
美国波士顿马萨诸塞州第五十大街第五层 51 号，02110-1301
任何人都被允许复制和分发本许可证文件的逐字副本，但不得更改。

#### 前言

大多数软件的许可证旨在剥夺您共享和修改软件的自由。相比之下，GNU 通用公共许可证旨在保证您共享和修改自由软件的自由——确保软件对所有用户都是免费的。本通用公共许可证适用于自由软件基金会的大多数软件，以及任何作者承诺使用它的其他程序。（自由软件基金会的某些其他软件由 GNU 宽通用公共许可证覆盖。）您也可以将其应用于您自己的程序。

当我们谈论自由软件时，指的是自由，而非价格。我们的通用公共许可证旨在确保您拥有分发自由软件副本的自由（如果您愿意，可以为此服务收费），您可以获得源代码或在需要时获取源代码，您可以修改软件或在新的自由程序中使用其部分；并且您知道您可以做这些事情。

为了保护您的权利，我们需要制定限制，禁止任何人剥夺您的这些权利或要求您放弃这些权利。如果您分发软件副本或修改软件，这些限制会转化为您的某些责任。

例如，如果您分发此类程序的副本，无论是免费还是收费，您都必须将您拥有的所有权利授予接收者。您必须确保他们也能接收或获取源代码。并且您必须向他们展示这些条款，以便他们了解自己的权利。

我们通过两个步骤保护您的权利：（1）为软件申请版权；（2）向您提供本许可证，该许可证授予您合法许可来复制、分发和/或修改软件。

此外，为了保护每位作者和我们自身，我们希望确保每个人都明白，此免费软件不提供任何担保。如果软件被他人修改并传递，我们希望其接收者知道他们拥有的不是原版，以便他人引入的任何问题都不会影响原作者的声誉。

最后，任何免费程序都不断受到软件专利的威胁。我们希望避免这样的危险：免费程序的再分发者个别地获得专利许可，实际上使程序成为专有软件。为了防止这种情况，我们明确规定，任何专利必须为所有人免费使用而授权，或者根本不授权。

复制、分发和修改的精确条款和条件如下。

GNU 通用公共许可证

复制、分发和修改的条款和条件

0. 本许可证适用于任何包含版权持有人声明的程序或其他作品，该声明指出其可按照本通用公共许可证的条款分发。下文中的“程序”指任何此类程序或作品，“基于程序的作品”指程序或根据版权法的任何衍生作品：也就是说，包含程序或其部分的作品，无论是逐字复制、修改和/或翻译成另一种语言。（以下，翻译不受限制地包含在“修改”一词中。）每个被许可人均称为“您”。被许可人可以制作、分发和修改程序的副本以及基于程序的衍生作品，前提是它们不在其范围之外。运行程序的行为不受限制，程序的输出仅在其内容构成基于程序的作品（无论是否通过运行程序制作）时才受到覆盖。是否属实取决于程序的功能。

- 1. 您可以按收到的方式，在任何介质中复制和分发程序源代码的逐字副本，前提是您在每个副本上醒目且适当地发布适当的版权通知和免责声明；保留所有指向本许可证以及无任何担保的通知；并将本许可证的副本连同程序一起提供给程序的任何其他接收者。您可以为转移副本的物理行为收取费用，并且可以酌情以收费为交换提供担保保护。

- 2. 您可以修改您的程序副本或其任何部分，从而形成基于程序的作品，并按照上述第 1 节的条款复制和分发此类修改或作品，前提是您还满足所有以下条件：

- a) 您必须使修改后的文件带有醒目通知，说明您更改了文件以及任何更改的日期。

- b) 您必须使您分发或发布的任何作品（无论全部或部分包含或源自程序或其任何部分）按照本许可证的条款，免费向所有第三方整体授权。

- c) 如果修改后的程序在运行时通常以交互方式读取命令，则您必须使其在以最普通的方式启动以进行此类交互使用时，打印或显示一份公告，其中包括适当的版权通知和无担保通知（或者，说明您提供担保），以及用户可以按照这些条件重新分发程序，并告知用户如何查看本许可证的副本。（例外：如果程序本身是交互式的但通常不打印此类公告，那么基于程序的您的作品不需要打印公告。）

这些要求适用于修改后的作品整体。如果该作品中可识别的部分并非源自程序，并且可以合理地被视为独立和单独的作品，那么在将这些部分作为单独作品分发时，本许可证及其条款不适用于这些部分。但是，当您将相同部分作为基于程序的作品整体的一部分进行分发时，整体的分发必须遵循本许可证的条款，本许可证对其他被许可人的许可扩展到整个整体，从而扩展到每个部分，无论是谁编写的。因此，本节的意图不是主张权利或质疑您对完全由您编写的作品的权利；相反，其意图是行使控制基于程序的衍生作品或汇编作品分发的权利。此外，仅将另一个非基于程序的作品与程序（或基于程序的作品）聚集在存储或分发介质的一个卷上，并不会使该其他作品受本许可证范围约束。

- 3. 您可以按照上述第 1 节和第 2 节的条款，以目标代码或可执行形式复制和分发程序（或基于它的作品，根据第 2 节），前提是您还执行以下其中一项：

- a) 附带完整的相应机器可读源代码，该源代码必须按照上述第 1 节和第 2 节的条款，在通常用于软件交换的介质上分发；或者，

- b) 附带一份书面要约，有效期至少三年，向任何第三方提供，收费不超过您实际执行源代码分发的成本，提供完整的相应源代码的机器可读副本，该副本应按照上述第 1 节和第 2 节的条款，在通常用于软件交换的介质上分发；或者，

- c) 附带您收到的关于分发相应源代码要约的信息。（此替代方案仅允许用于非商业分发，并且仅当您以目标代码或可执行形式接收到带有此类要约的程序时才允许，符合上述 b 小节。）

作品的源代码是指用于修改该作品的首选形式。对于可执行作品，完整源代码是指其包含的所有模块的所有源代码，加上任何相关的接口定义文件，加上用于控制可执行文件编译和安装的脚本。但是，作为特殊例外，分发的源代码无需包括通常与可执行文件运行的操作系统的主要组件（编译器、内核等）一起分发的任何内容（无论是源代码还是二进制形式），除非该组件本身随可执行文件一起附带。





如果通过提供从指定位置复制的访问权限来分发可执行代码或目标代码，那么从同一位置提供等效访问权限以复制源代码即视为分发源代码，即使第三方不被强制随目标代码一起复制源代码。

- 4. 除非本许可证明确规定，否则您不得复制、修改、再许可或分发本程序。任何其他试图复制、修改、再许可或分发本程序的行为均无效，并将自动终止您根据本许可证获得的权利。但是，根据本许可证从您处获得副本或权利的各方，只要这些方完全遵守本许可证，其许可证就不会被终止。

- 5. 您无需接受本许可证，因为您并未签署它。但是，除了本许可证外，没有其他内容授予您修改或分发本程序或其衍生作品的权限。如果您不接受本许可证，法律禁止这些行为。因此，通过修改或分发本程序（或基于本程序的任何作品），您表示接受本许可证以进行此类操作，并接受其所有关于复制、分发或修改本程序或基于它的作品的条款和条件。

- 6. 每次您重新分发本程序（或基于本程序的任何作品）时，接收者会自动从原始许可人处获得许可，可以根据这些条款和条件复制、分发或修改本程序。您不得对接收者行使本许可证授予的权利施加任何进一步的限制。您无需负责强制第三方遵守本许可证。

- 7. 如果由于法院判决、专利侵权指控或任何其他原因（不限于专利问题），对您施加了（无论是通过法院命令、协议还是其他方式）与本许可证条件相矛盾的条件，这些条件并不能免除您遵守本许可证条件的义务。如果您无法以同时满足本许可证项下义务以及任何其他相关义务的方式进行分发，那么作为后果，您根本不得分发本程序。例如，如果专利许可不允许所有通过您直接或间接获得副本的人免版税重新分发本程序，那么同时满足该专利许可和本许可证的唯一方法就是完全不分发本程序。如果本节的任何部分在特定情况下被认定无效或不可执行，则本节的其余部分旨在适用，并且本节整体旨在在其他情况下适用。本节的目的不是诱导您侵犯任何专利或其他财产权主张，也不是质疑任何此类主张的有效性；本节的唯一目的是保护自由软件分发系统的完整性，该系统通过公共许可证实践实施。许多人依赖于该系统的一致应用，向通过该系统分发的各种软件做出了慷慨贡献；作者/捐赠者有权决定是否愿意通过任何其他系统分发软件，被许可人不能强加该选择。本节旨在彻底澄清被认为是本许可证其余部分后果的内容。

- 8. 如果由于专利或受版权保护的接口，本程序的分发和/或使用在某些国家受到限制，则将本程序置于本许可证下的原始版权持有人可以添加明确的地理分发限制，排除那些国家，从而仅允许在未被排除的国家内或之间进行分发。在这种情况下，本许可证将该限制视为写在本许可证正文中。

- 9. 自由软件基金会可能不时发布通用公共许可证的修订版和/或新版本。此类新版本在精神上将与当前版本相似，但可能在细节上有所不同，以解决新问题或顾虑。每个版本都会被赋予一个区别性的版本号。如果本程序指定了适用于它的本许可证的版本号以及“任何后续版本”，您可以选择遵循该版本或自由软件基金会发布的任何后续版本的条款和条件。如果本程序未指定本许可证的版本号，您可以选择自由软件基金会发布的任何版本。

- 10. 如果您希望将本程序的部分内容纳入分发条件不同的其他自由程序中，请写信给作者请求许可。对于由自由软件基金会版权所有的软件，请写信给自由软件基金会；我们有时会为此做出例外。我们的决定将由两个目标指导：保持我们所有自由软件衍生品的自由状态，并普遍促进软件的共享和重用。

### 无担保

- 11. 由于本程序是免费许可的，在适用法律允许的范围内，本程序不提供任何担保。除非以书面形式另行说明，否则版权持有人和/或其他各方按“原样”提供本程序，不提供任何种类的担保，无论是明示的还是暗示的，包括但不限于对适销性和特定目的适用性的暗示担保。关于本程序质量和性能的全部风险由您承担。如果本程序证明有缺陷，您将承担所有必要的维护、修理或更正的费用。

- 12. 除非适用法律要求或以书面形式同意，否则任何版权持有人，或任何根据上述允许修改和/或重新分发本程序的其他各方，均不应对您承担损害赔偿责任，包括因使用或无法使用本程序而产生的任何一般性、特殊、偶然或后果性损害赔偿（包括但不限于数据丢失或数据变得不准确、您或第三方遭受的损失，或本程序无法与任何其他程序一起运行），即使该持有人或其他各方已被告知此类损害的可能性。

### 条款和条件结束

### 如何将这些条款应用于您的新程序

如果您开发一个新程序，并希望它尽可能地造福公众，实现这一目标的最佳方式是将其作为自由软件，使每个人都可以根据这些条款重新分发和修改。

为此，将以下声明附加到程序中。将它们附加到每个源文件的开头是最安全的，以最有效地传达担保排除；并且每个文件至少应包含“版权”行和指向完整声明位置的指针。

<一行用于给出程序名称及其功能简介>

版权所有 (C) <年份> <作者姓名>

本程序是自由软件；您可以根据自由软件基金会发布的GNU通用公共许可证的条款重新分发和/或修改它；可以是该许可证的第2版，也可以是（由您选择）任何后续版本。

本程序在希望其有用的前提下分发，但不提供任何担保；甚至不提供对适销性或特定目的适用性的暗示担保。有关更多详细信息，请参阅GNU通用公共许可证。

您应该已随本程序收到一份GNU通用公共许可证的副本；如果没有，请写信给自由软件基金会公司，地址：美国波士顿富兰克林街51号，第五层，邮编02110-1301。

还要添加如何通过电子邮件和纸质邮件联系您的信息。

如果程序是交互式的，请使其在交互模式下启动时输出类似这样的简短声明：

Gnomovision 版本 69，版权所有 (C) 年份 作者姓名

Gnomovision 绝对不提供任何担保；有关详细信息，请键入 'show w'。

这是自由软件，您可以在特定条件下重新分发它；有关详细信息，请键入 'show c'。

假设的命令 'show w' 和 'show c' 应该显示通用公共许可证的相应部分。当然，您使用的命令可能被称为 'show w' 和 'show c' 以外的名称；它们甚至可以是鼠标单击或菜单项——无论什么适合您的程序。如果有必要，您还应该让您的雇主（如果您是程序员）或您的学校（如果有）为程序签署一份“版权免责声明”。以下是一个示例；修改名称：

Yoyodyne, Inc. 特此声明放弃对由 James Hacker 编写的程序 'Gnomovision'（该程序会向编译器示好）的所有版权权益。

<Ty Coon 签名>，1989年4月1日

Ty Coon，副总裁

本通用公共许可证不允许将您的程序纳入专有程序中。如果您的程序是子程序库，您可能会认为允许将专有应用程序与该库链接更有用。如果您希望这样做，请使用GNU宽通用公共许可证而不是本许可证。





# 记号指南

> 气泡和箭头相对于程序的好处在于，它们永远不会崩溃。
> ——贝特兰·梅耶

本附录描述了本书中使用的图形记号。1 该记号应与 UML 规范 [OMG 07] 兼容。

### B.1 类图

类图显示类、其内部结构以及它们之间的静态（编译时）关系。图 B.1 显示了类的各种表示选项。

![](img/7492738fd56bd2632c3f3134e0cf0873_718_0.png)

图 B.1：类的不同详细程度、可见性和属性。

1 我使用 Microsoft Visio 2003 制作了所有图表。本书附带的代码包含我使用的 Visio 模板（目录 <qb>visio>）。

- 类始终用一个框表示，类名位于顶部并以粗体显示。可选地，在名称下方，类框可以有一个属性区，该区与名称之间用水平线分隔。在属性下方，类框可以有一个可选的方法区。

- UML 记号允许你区分抽象类，即仅用于派生且不能有直接实例的类。图 B.1(c) 显示了此类类的记号。抽象类名以斜体字体显示。可选地，你可以使用 «abstract» 刻板印象。如果一个类有抽象方法（C++ 中的纯虚成员函数），它们也以斜体字体显示。

- 有时，通过注释提供某些方法的伪代码很有帮助（图 B.1(C)）。

- 最后，类框还可以显示属性和方法的可见性，如图 B.1(D) 所示。

![](img/7492738fd56bd2632c3f3134e0cf0873_719_0.png)

图 B.2：类的泛化和特化的不同表示选项。

图 B.2 显示了继承（is-a 关系）的不同表示选项。泛化箭头始终从子类指向父类。图 B.2 右侧显示了一个继承树，表示开放数量的子类。

![](img/7492738fd56bd2632c3f3134e0cf0873_720_0.png)

图 B.3：聚合、可导航性和多重性。

图 B.3 显示了类的聚合（has-a 关系）。聚合关系意味着一个对象在物理上或概念上包含另一个对象。聚合的记号由一条带有菱形的线组成，菱形位于线的基部。菱形位于所有者类（整体类）一侧，线延伸到组件类（部分类）。实心菱形表示物理包含；即，部分类的实例物理上驻留在整体类的实例中（组合聚合）。一种较弱的聚合形式，用空心菱形表示，表明整体类仅对部分实例有一个引用或指针，但不物理包含它。引用的名称可能出现在基部（例如，图 B.3 中的 part1）。聚合还可以表示整体与部分之间的多重性和可导航性。

![](img/7492738fd56bd2632c3f3134e0cf0873_720_1.png)

图 B.4：设计模式作为类的协作。

图 B.4 显示了类的协作，表示为一个虚线椭圆，其中包含协作的名称（此处刻板印象为 *模式*）。从协作符号发出的虚线指向各个元素，表示协作的参与者。每条线由参与者在协作中扮演的角色标记。角色对应于协作上下文中的元素名称；协作中的此类名称被视为参数，在模型中模式的每次出现时绑定到特定元素 [OMG 07]。

### B.2 状态图

状态图显示给定上下文类的静态状态空间、导致从一个状态转换到另一个状态的事件以及由此产生的操作。

![](img/7492738fd56bd2632c3f3134e0cf0873_721_0.png)

图 B.5：状态和转换。

图 B.5 显示了状态的表示选项和状态转换的记号。状态始终用圆角矩形表示。状态名称位于顶部并以粗体显示。可选地，在名称正下方，状态可以有一个内部转换区，该区与名称之间用水平线分隔。内部转换区可以包含入口操作（紧跟保留字 entry 后的操作）、出口操作（紧跟保留字 exit 后的操作）和其他内部转换（例如，由图 B.5 中的 EVT 触发的转换）。

状态转换表示为一条箭头，起始于源状态的边界并指向目标状态的边界。至少，转换必须标记触发事件。可选地，触发器后面可以跟随事件参数、守卫条件、操作列表和已发送事件的列表。

![](img/7492738fd56bd2632c3f3134e0cf0873_722_0.png)

图 B.6：复合状态、初始转换和最终状态。

图 B.6 显示了一个包含其他状态（子状态）的复合状态（超状态）。每个复合状态可以有一个单独的初始转换来指定初始子状态。尽管图 B.6 只显示了一层嵌套，但子状态也可以是复合的。

![](img/7492738fd56bd2632c3f3134e0cf0873_722_1.png)

图 B.7：正交区域和伪状态。

图 B.7 显示了带有正交区域（AND 状态）的复合状态“stateA”，它们由虚线分隔，以及两个伪状态：选择点和深层历史记录。

### B.3 序列图

序列图显示运行时对象之间交换的特定事件实例序列。序列图有两个维度；垂直维度表示时间，水平维度表示不同的对象。时间从页面上方流向下方（如果需要，维度可以反转）。

图 B.8 显示了一个序列图示例。对象框连同下降的垂直线表示参与场景的对象。与 UML 规范中一贯的做法一样，每个框中的对象名称都有下划线（某些对象可能仅由冒号和类名标识）。粗边框表示活动对象。

![](img/7492738fd56bd2632c3f3134e0cf0873_723_0.png)

图 B.8：序列图。

事件表示为从发送对象发出并终止于接收对象的水平箭头。可选地，实例线周围的细矩形可以表示控制焦点。序列图还可以包含状态标记，以指示由事件交换导致的显式状态更改。

### B.4 时序图

时序图显示一个或多个对象沿单一时间轴的显式状态变化。图 B.9 显示了多个对象（T1、T2 和 T3）的时序图示例。时序图有两个维度；时间沿水平轴流动，对象状态沿垂直轴。每个对象在图中被分配一个水平带（“泳道”），带与带之间由虚线分隔。表示选项包括截止时间、传播事件和抖动。

![](img/7492738fd56bd2632c3f3134e0cf0873_724_0.png)

图 B.9：时序图。

# 参考文献

- [ARM 06a] ARM, Ltd., ARMv7-M 架构应用级参考手册，2006，www.arm.com/products/CPUs/ARM_Cortex-M3_v7.html。
- [Bal Sathe 88] Bal Sathe, Dhananjay, “快速算法确定优先级”，EDN，1988 年 9 月。
- [Booch 94] Booch, Grady, 带应用的面向对象分析与设计，Addison-Wesley，1994。
- [Brooks 95] Brooks, Frederick, 人月神话，纪念版，Addison-Wesley，1995，ISBN 0-201-83595-9。
- [Butenhof 97] Butenhof, David R., 使用 POSIX(R) 线程进行编程，Addison-Wesley Professional，1997，ISBN 0201633922。
- [Butenhof 97] Butenhof, David R., 使用 POSIX(R) 线程进行编程，Addison-Wesley Professional，1997。
- [Cargill 94] Cargill, Tom, “异常处理：一种虚假的安全感”，C++ Report，1994 年 11-12 月，www.informit.com/content/images/020163371x/supplements/Exception_Handling_Article.html。
- [Carryer 05] Carryer, Edward J., “CMPE118/L：机电一体化导论：事件驱动编程”，www.soe.ucsc.edu/classes/cmpe118/Spring05/。
- [Clugston 07] Clugston, Don, “成员函数指针和最快可能的 C++ 委托”，www.codeproject.com/cpp/FastDelegate.asp。
- [Cormen+ 01] Cormen, Thomas H., Charles E. Leiserson, Ronald L. Rivest, and Clifford Stein, 算法导论，第 2 版，MIT Press 和 McGraw-Hill，2001，ISBN 0-262-03293-7；第 6.5 节：优先队列，第 138-142 页。
- [Diaz-Herrera 93] Diaz-Herrera, Jorge L. 软件工程教育：第 7 届 SEI CSEE 会议，圣安东尼奥 1993，Springer，1994。
- [Dijkstra 71] Dijkstra, Edsger W., “顺序进程的分层排序”，Acta Informatica 1，1971，第 115-138 页。
- [Douglass 01] Douglass, Bruce Powell, “505/525 类：状态机和状态图”，嵌入式系统会议论文集，旧金山，2001 年秋季。





- [Douglass 02] Douglass, Bruce Powel, 实时设计模式：面向实时系统的强健可扩展架构, Addison-Wesley Professional, 2002.

- [Douglass 06] Douglass, Bruce Powel, 嵌入式系统实时UML工作坊, Newnes, 2006.

- [Douglass 99] Douglass, Bruce Powel, 艰难时光：使用UML、对象、框架和模式开发实时系统, Addison-Wesley, 1999.

- [Douglass 99b] Douglass, Bruce Powel, “UML状态图”, 嵌入式系统编程, 1999年1月, 第22–42页.

- [Dunkels+ 06] Dunkels, Adam; Oliver Schmidt, Thiemo Voigt, and Muneeb Ali, “原生线程：简化内存受限嵌入式系统的事件驱动编程”, 载于第四届ACM嵌入式网络传感器系统会议论文集 (SenSys 2006), 科罗拉多州博尔德, 2006年11月.

- [EC++ 01] 嵌入式C++技术委员会, www.caravan.net/ec2Plus.

- [Gamma+ 95] Gamma, Erich, Richard Helm, Ralph Johnson, and John Vlissides, 设计模式：可复用面向对象软件的基础, Addison-Wesley, 1995.

- [Gansle 98] Gansle, Jack G., “实时编程的挑战”, 嵌入式系统编程, 1998年7月, 第20–26页.

- [Gatiff 01] Gatiff, Bill, “使用GNU进行嵌入式开发：新手”, 嵌入式系统设计, 2001年12月, www.embedded.com/21501696.

- [GoF 95] Gamma, Erich, Richard Helm, Ralph Johnson, and John Vlissides, 设计模式：可复用面向对象软件的基础, Addison-Wesley, 1995.

- [Gomez 00] Gomez, Martin, “嵌入式状态机实现”, 嵌入式系统编程, 2000年12月, 第40–50页.

- [Harel 87] Harel, David, “状态图：复杂系统的可视形式化”, 计算机程序设计科学, 8, 1987, 第231–274页, www.wisdom.weizmann.ac.il/~dharel/SCANNED.PAPERS/Statecharts.pdf.

- [Harel+ 98] Harel, David, and Michal Politi, 使用状态图建模反应系统，STATEMATE方法, McGraw-Hill, 1998.

- [HDLC 07] www.interbus.com/Design_HDLC.html.

- [Hewitt 73] Hewitt, Carl, P. Bishop, and R. Steiger, “人工智能的通用模块化行为体形式化”, 第三届国际人工智能联合会议, 第235–245页, 1973.

- [Hoare 69] Hoare, C. A. R., “计算机编程的公理基础”, ACM通讯, 12(10):576–585, 1969年10月.

- [Horrocks 99] Horrocks, Ian, “使用状态图构建用户界面”, Addison-Wesley, 1999.

- [Hunt+ 00] Hunt, Andy, and Dave Thomas, 程序员修炼之道, Addison-Wesley, 2000.

- [IAR 00] IAR Systems, AB, IAR visualSTATE, www.iar.com/vs.

- [ISO/IEC 9899:TC2] WG14/N1124 委员会草案—ISO/IEC 9899:TC2, 2005年5月6日, www.open-std.org/jtc1/sc22/wg14/www/docs/n1124.pdf.

- [Johnson+ 88] Johnson, Ralph E., and Brian Foote, “设计可复用类”, 面向对象编程杂志, 1988年6月/7月, 第1卷, 第2期, 第22–35页.

- [Kalinsky 05] Kalinsky, David, “互斥量与优先级反转”, 白皮书, www.kalinskyassociates.com/Wpaper2.html.

- [Kernighan 88] Kernighan, Brian W. and Dennis M. Ritchie, C程序设计语言, 第2版, Prentice Hall, 1988.

- [Labrosse 02] Labrosse, Jean J., MicroC/OS-II，实时内核, 第2版, CMP Books, 2002.

- [Laferriere 98] Laferriere, David, “高效动态存储分配器”, 嵌入式系统编程, 1998年9月, 第72–80页.

- [Li+ 03] Li, Qing, and Caroline Yao, 嵌入式系统实时概念, CMP Books, 2003.

- [Luminary 06] www.luminarymicro.com/products/kits.html.

- [Maguire 93] Maguire, Steve, 编写健壮代码, Microsoft Press, 1993.

- [Mayer 97b] North, R. D., T. DeMarco, J. Stern, and D. Morley, “当软件被过于轻率对待时”, 计算机, 第30卷, 第2期, 1997年2月.

- [Mellor 00] Mellor, Steve, “UML观点/反驳点：简单建模复杂行为”, 嵌入式系统编程, 2000年3月.

- [Meyer 97] Bertrand Meyer, 面向对象软件构造, 第2版, Prentice Hall, 1997.

- [MISRA 98] 汽车工业软件可靠性协会 (MISRA), MISRA Limited, MISRA-C：1998车载软件中C语言使用指南, 1998年4月, ISBN 0-9524156-9-0. 另见 www.misra.org.uk.

- [Montgomery 06] Montgomery, Paul Y., 私人通信.

- [Murphy 01a] Murphy, Niall, “程序员断言训练”, 嵌入式系统编程, 2001年3月.

- [Murphy 01b] Murphy, Niall, “断言你自己”, 嵌入式系统编程, 2001年4月.

- [OMG 07] 对象管理组, “统一建模语言：超结构版本2.1.1”, formal/2007-02-05, 2007年2月.

- [Petzold 96] Petzold, Charles, Windows编程：Windows开发者权威指南, Microsoft Press, 1996.

- [Preiss 99] Preiss, Bruno R., “引用计数垃圾回收”, 摘自《面向对象设计模式的Java数据结构与算法》, www.brpreiss.com/books/opus5/html/page421.html.

- [Queens 07] www.cs.queensu.ca/Software-Engineering/tools.html.

- [Rosen 05] Rosen, Lawrence, 开源许可：软件自由与知识产权法, Prentice Hall, 2005.

- [Rumbaugh+ 91] Rumbaugh, James, Michael Blaha, William Premerlani, Frederick Eddy, and William Lorensen, 面向对象建模与设计, Prentice-Hall, 1991.

- [Samek 02] Samek, Miro, C/C++实用状态图：嵌入式系统量子编程, CMP Books, 2002.

- [Samek 03a] Samek, Miro, “嵌入式思维”, C/C++用户杂志, 2003年2月, www.ddj.com/cpp/184401620.

- [Samek 03b] Samek, Miro, “谁移动了我的状态？”, C/C++用户杂志, 2003年4月, www.ddj.com/cpp/184401643.

- [Samek 03c] Samek, Miro, “既视感”, C/C++用户杂志, 2003年6月, www.ddj.com/cpp/184401665.

- [Samek 03d] Samek, Miro, “异常还是错误？”, C/C++用户杂志, 2003年8月, www.ddj.com/cpp/184401686.

- [Samek 03e] Samek, Miro, “思维模式”, C/C++用户杂志, 2003年10月, www.ddj.com/cpp/184401713.

- [Samek 03f] Samek, Miro, “回归基础”, C/C++用户杂志, 2003年12月, www.ddj.com/cpp/184401737.

- [Samek 07a] Samek, Miro, “使用GNU构建裸机ARM系统”, Embedded.com设计文章, 2007年7月/8月分10期发表, www.embedded.com/design/opensource/201802580.

- [Samek 07b] Samek, Miro, “在前台/后台系统中使用MCU的低功耗模式”, 嵌入式系统设计, 2007年10月, 第31–45页, www.embedded.com/design/202103425.

- [Samek+ 06] Samek, Miro and Robert Ward, “构建超级简单任务调度器”, 封面故事, 嵌入式系统设计, 2006年7月, www.embedded.com/showArticle.jhtml?articleID=190302110.

- [Selic+ 94] Selic, Bran, Garth Gullekson, and Paul T. Ward, 实时面向对象建模, John Wiley & Sons, 1994.

- [Serlin 72] Serlin, O., “时间关键进程调度”, 春季联合计算机会议论文集, 新泽西州大西洋城, 1972年5月16–18日, 925–932, 新泽西州蒙特维尔：美国信息处理学会联合会, 1972.

- [Stroustrup 00] Stroustrup, Bjarne, *C++程序设计语言：特别版*, 第3版, Addison-Wesley Professional, 2000.

- [Sutter 07] Sutter, Herb, “递归声明”, GotW.ca网站, www.gotw.ca/gotw/057.htm.

- [Telegotic 07] http://modeling.telegotic.com/products/rhapsody.

- [TI 07] 德州仪器公司, “MSP430x201, MSP430x20x2, MSP430x20x3混合信号微控制器 (修订版D)”, TI数据手册, 2007.

- [Turley 02] Turley, Jim, “嵌入式处理器，第1部分”, *极客技术*, 2002, www.extremetech.com/article2/0,3973,18917,00.asp.

- [VaWorks 01] www-sgc.colorado.edu/~divone/xworks/docs/xworks/ref/intArchLib.html.

### A

- 抽象类, 631–632
- 基于活动对象的应用
  - 内部状态机, 446
  - 松耦合, 445
  - 资源共享, 445
  - 规则, 444
  - 序列图, 446
- 活动对象状态机, 626, 630, 653–654, 663
- ANSI-C, 309, 336, 388
- 参数, 622
- ARM/ARM9架构, 637
- ARM Cortex-M3, 310, 321–322, 330
- ARM过程调用标准 (APCS), 496
- ARMv7架构, 276
- 数组, 15

### B

- 16位DOS平台, 4
- 8位PIC微控制器, 656
- 阻塞任务, 260
- 由符号启动的块 (BSS), 625
- 板级支持包 (BSP), 5, 307, 382–383, 412, 457, 461, 613, 618, 628
  - 针对“飞行射击”应用, 628–630
  - 头文件, 13
  - Linux, 473–475
- μC/OS-II, 471
- “原生”内核
  - 在Cortex-M3上, 465–468
  - 在DOS上, 461–464
- Borland Turbo C++ 1.01编译器
  - INSTALL.EXE程序, 8
  - bsp.h头文件, 13

### C

- 计算器
  - 其中的取消和关闭转换, 94
  - 负数处理, 95
  - 状态图, 93
  - 其子状态机, 94–95
- 回调函数
  - QF_onIdle(), 630, 654–655, 660, 675
  - QF_onStartup(), 630, 653, 660
  - QF_run(), 638
  - QF_stop(), 630
  - Q_onAssert(), 630
- caps_locked状态, 60
- C编译器, 12–13
- 中央处理器 (CPU)
  - 架构, 613, 616
  - 周期, 260, 276, 312, 354, 378
- ColdFire Altera Nios II, 310
- 逗号表达式, 640
- 构造函数, 618, 622, 624
- 上下文切换, 259–260
- 控件
  - 电容触摸感应, 611
  - 照明, 611
  - 电机, 611
  - 远程访问, 611
- 协作式多任务, 261
- 协作式“原生”内核, 379–380
  - 移植
    - 空闲处理 QF_onIdle(), 418–420
    - qep_port.h头文件, 414–415
    - qf_port.h头文件, 415–417
    - 系统时钟滴答 QF_tick(), 417–418
  - qvanilla.c源文件, 380–384
  - qvanilla.h头文件, 384–386
- Cortex-M3系统滴答定时器, 38

### D

- 十进制标志, 65–66
- 防御性编程策略, 295
- 延迟事件状态模式
  - 内置UML机制，使用事件延迟, 220
  - 后果, 229–230
  - 实现中的困难, 228
  - 意图与问题, 219–220
  - 已知用途, 230





### 延迟事件状态模式
(Continued)

- 实时面向对象建模（ROOM）方法，230
- 示例代码
  - DEFER.EXE，输出生成，222
  - 文件 defer.c 实现，223-229
  - Q_NEW() 宏
    - 文件 defer.c，C，请求宏生成，228-229
    - 解决方案，220-221
    - 变体，227

### 按契约设计（DbC）
- 哲学，169-170

### 哲学家就餐问题（DPP），545
- 应用程序执行
  - Linux，472-476
  - μC/OS-II，469-472
  - "vanilla" 内核在 Cortex-M3 上，465-469
  - "vanilla" 内核在 DOS 上，461-465
- 步骤
  - 应用程序终止，460-461
  - 需求，447
  - 序列图，447-449
  - 信号、事件和主动对象，449-451
  - 状态机，451-457
  - 系统初始化和应用程序启动，457-460

### _disable_interrupt(), 673
### DOS 屏幕，7-8
### Doxyfile，316, 387

### E

### 中断结束（EOI），464
### errno 设施，294
### 错误，296

### 事件-动作范式，56-59, 265

### 事件传递机制
- 直接事件发布，626
- 事件传递保证策略，648

### 事件驱动框架
- 主动对象计算模型，266
- 异步通信，269
- 封装，269-271
- 抢占式 RTOS 内核，276-279
- 运行至完成（RTC）方式，269
- 顺序伪代码，271
- 状态机，支持，271-272
- 系统结构，267-269
- 传统抢占式内核，273
- "vanilla" 内核，274-276
- 应用设计
  - 分配职责和资源，17
  - 面向对象技术，16
- CPU 管理和后台循环
  - 控制流，257-258, 260
  - 其中的多任务，259
  - 多任务，259-263
  - 传统事件驱动系统，263-265
  - 传统顺序系统，257-259
- 错误和异常处理
  - C 和 C++，断言，297-300
  - 按契约设计，294-296
  - 错误和异常条件，296-297
  - 事件传递，302-303
  - 发布，301
  - 基于状态的处理，300-301
- 事件传递机制，279
  - 直接事件发布，280-281
  - 发布-订阅模型，281-282
- 事件内存管理
  - 暴力法，284
  - 编码，282-283
  - 事件所有权，288
  - 垃圾回收，284, 287
  - 内存池，289-291
  - 引用计数算法，286-287
  - 静态和动态，286
  - 零拷贝，284-285
- 控制反转，256-257
- 软件跟踪，303
  - QS（Q-SPY）组件，304
- 时间管理
  - 系统时钟滴答，293-294
  - 时间事件，291-292

### 事件驱动系统
- 添加 QS 软件跟踪，596
- 应用特定跟踪记录，607-608
- 初始化 QS 并设置过滤器，596-598
- 平台特定 QS 回调，598-601
- QS 字典记录，604-606
- QSPY 参考手册，608
- QS 目标组件，550-581
  - 应用特定，跟踪记录，578-580
  - 字典，跟踪记录，574-578
  - 生成，561-562
  - 全局开/关过滤器，562-564
  - 本地过滤器，564-566
  - 移植和配置，580-581
  - QS 临界区，560-561
  - QS 数据协议，566-569
  - QS 平台无关头文件，554-560
  - QS 源代码组织，552-553
  - 跟踪缓冲区，569-574
- QS 时间戳，601-604
- MATLAB，387
  - 并分析跟踪数据，587-589
  - 由 qp.py.m 生成的矩阵，593-595
  - 输出文件，589-590
  - 脚本 qspy.m，591-593
- QSPY 主机应用程序，581-582
  - 安装，582-583
  - 调用，585-587
  - 针对 Linux，584
  - 使用 MinGW，584
  - 使用 Visual C++ 2005，584
- 量子间谍软件跟踪系统，544-550
  - 示例，545-547
  - 人类可读的跟踪输出，547-550
  - 软件跟踪概念，542-544

### 事件处理程序函数，263
- onAO()、onB() 和 onC()，272

### 事件循环，263
### 事件池，285

### 事件
- GREEN_TOUT，666
- PEDS_WAITING，666-669, 671
- 发布，类型，218
- Q_TIMEOUT，669
- Q_TIMEOUT_SIG，644

### EV-LM3S811 开发板，5-7
- LMI FTDI 调试器，9
- OLED 显示屏，6

### 扩展上下文切换
- 异步抢占，520
- 协处理器寄存器，521
- QK 扩展调度器实现，522-524

### 扩展状态机，67
- if 或 else，65
- key_count，63-64
- key_count == 0，64
- Shift、Ctrl 和 Alt 键，66

### F

### 细粒度库，318
### 有限状态机（FSM），59-60, 101
- 图形表示，61
### 先进先出（FIFO）策略，218, 612
### 闪存编程过程
- 调试按钮，10
### 浮点协处理器（FPU），524

### "飞行射击类"游戏，286, 315, 328, 330
- 主动对象
  - 地雷组件，29-31
  - 导弹主动对象，21-23
  - 船舶主动对象，24-26
  - 隧道主动对象，27-28
- BSP_init()，14
- 代码，8
- 编码分层状态机
  - 船舶数据结构，39-41
  - 状态处理程序函数，43-48
  - 状态机初始化，42-43
- 与……的比较，50-52
- 常量 Q_USER_SIG，35
- 演示模式，5-6
- 设计，16-20
- DESTROYED_MINE(score) 事件，20
- 在 DOS 版本中，4, 6, 8-9, 15-16
- Esc 键，7-8
- 事件驱动应用设计，17
- 事件，32-36, 620-622
  - 生成、发布和发送事件，36-38
  - 结构 ObjectPostEvt，35
- 执行模型
  - 操作系统和实时操作系统，50
  - 平台，"vanilla"，46-49
  - QK 可移植内核，49-50
- 发射导弹，5
- game.h 文件，33-34
- 游戏结束画面，5-6
- HIT_MINE(score) 事件，20, 23
- HIT_WALL 事件，20, 23
- ISR_ADC()，38
- ISR_SysTick()，38
- 加载到，10
- Luminary Micro Quickstart 应用程序，3
- main.c 文件，11-12
- main() 函数，11
- 常量 MAX_PUB_SIG，14
- me-score 数据成员，26
- 在 Microsoft Windows 中，7
- 地雷
  - 位图，19
  - 对象，30
  - 类型，4, 6
  - 事件 DISABLED(mine_id)、MINE_DISARMED，28, 30
  - MINE_HIT(x, y, bmp) 事件，19
  - MINE_PLANT(x, y) 事件，30
- Mine2 状态机图，31
- MISSILE_FIRE(x, y) 事件，19, 22
- 面向对象技术，16
- PLAYER_QUIT 事件，28
- PLAYER_SHIP_MOVE_SIG，46
- PLAYER_SHIP_MOVE 信号，32
- PLAYER_SHIP_MOVE(x, y) 事件，20, 24
- PLAYER_TRIGGER 按钮按下事件，286
- PLAYER_TRIGGER 事件，19
- 按按钮，5
- 发布-订阅事件传递机制，14
- QActive_postFIFO()，29, 47
- QActive_postLIFO() 和 QActive_postFIFO()，35
- QActive_start()，15
- QActive_subscriber()，35
- Q_ENTRY_SIG，47
- QEvent 结构，32
- QF_init()，14
- QF 宏 Q_NEW，38
- QF_MAX_ACTIVE，14
- QF_poolInit()，14-15
- QF_publish()，35, 38
- QF_run()，15
- QF_tick()，38
- QHsm_dispatch()，29
- QHsm_top()，46
- Q_INIT_SIG，45
- Q_NEW，45
- QP (MAX_PUB_SIG)，35
- QP-nano 应用程序，构建，630-631
- QTimeEvt_postEvery()，28
- QTimeEvt_postIn()，28
- Q_TRAN() 宏，45, 47
- Quickstart 应用程序，51-52
- return Q_Handled()，47
- ScoreEvt 和 QEvent 结构，33
- screen_saver，28
- 屏幕时间事件（定时器），28
- SCREEN_TIMEOUT 转换，28
- &Ship_active，48
- Ship_flying()，48
- SHIP_MKG(x, y) 碰撞事件，18
- 船舶结构，39-41
- 信号和主动对象，620
- C 语言中的状态并发，32-33
- sizeof(a)/sizeof(a[0])，15
- 空格键，7
- 状态处理程序函数，43-48
- 状态机，42-43
- 在 Stellaris EV-LM3S811 评估板中，7
- TIME_TICK 事件，18-19, 23, 286
- 隧道状态机图，27
- UML 序列图，17-18
- 上箭头和下箭头键，5
- 实用宏 Q_DIM(a)，15
- 版本，614, 620

### 前台/后台架构，257
### 框架，255
- 服务，282
### 自由软件基金会，679, 681, 683-684

### G

### GAME-DBG.PRJ，8
### game-evn.lm3s811.eww，9
### game-evn.lm3s811 项目，9
### game.h 头文件，13
### QF 中的垃圾回收器，330, 340, 349-350, 369
### 通用 QEP 事件处理器，逗号表达式，定义，136

### 通用状态机接口
- 并发模型，105-106
- 事件，106-108
### Gimpel Software，309
### GNU 通用公共许可证第 2 版（GPL2），679, 681, 683-684

### 图形表示指南
- 类图，685-688
- 序列图
  - 类图，690
  - 垂直维度，690-690
- 状态图，689
- 静态状态空间，688
- 时序图，690
  - 水平轴，691
  - 垂直轴，691

### 图形用户界面（GUI），56
- 框架，265
### 守卫条件，64
### 车载软件中 C 语言使用指南，309

### H

### 硬件抽象层（HAL），581

### 头文件
- qepn.h，616
- qepn_port.h，616
- qpn_port.h，616, 627, 655
### 头文件索引，645, 648

### 帮助形式
- CHM，633
- HTML，633

### 分层事件处理器。参见 QEP 事件处理器
### 分层嵌套状态，69-71, 149。另见 分层状态机（HSMs）

### 分层状态处理程序函数
- C 版本，158-160
- C++ 版本，160-161
- 超状态指定，158

### 分层状态机（HSMs），101
- 计算器状态机枚举信号，167-168
- 实现步骤，183-191
- 初始伪状态处理程序，165
- 最顶层初始转换，170-171
- 实现步骤
  - 编码初始转换，189-190
  - 入口和出口动作编码，189
  - 枚举信号，185
  - 事件，185-186
  - 守卫条件编码，190-191
  - 初始伪状态，188
  - 内部转换编码，190
  - 常规转换编码，190
  - 特定状态机派生，186-187
  - 状态处理程序函数，188-189
- Qfsm 类
  - C 版本，162-163
  - C++ 版本，163-164
  - 入口/出口动作，166-168
  - 事件分发，174-177
  - 通用状态转换执行，177-183
  - 嵌套初始转换，166-168
  - 保留事件和助手宏，168-170
  - 最顶层初始转换，170-174
  - 顶层状态和初始伪状态，164-165
### 高级数据链路控制（HDLC），552

### 管家代码，85, 255
### 假设状态机，88

### IAR 8051 编译器，673, 675-676
### IAR C-Spy 调试器
- 开始按钮，10
- 复位按钮，10
### IAR EWARM 工具集，9
- 闪存编程过程，10
### IAR C-Spy 调试器，10
### C 语言中的继承，624, 631, 640
### 中断处理，665

### 中断锁定级别
- ISR 级别，635-637
- 任务级别，635-636

### 中断，503-504, 505, 509, 524, 526-527, 529, 630, 634, 637, 646, 665, 672, 674
- 中断嵌套策略，计数器，655
- "vanilla" 内核下的中断处理，655
- 中断服务程序（ISRs），36-38, 105, 257, 489, 628-630, 657, 665
  - 在其中生成、发布和发送事件，37
- 中断类型
  - FIQ，637
  - IRQ，637
  - 锁定，635, 672
  - 嵌套，635-636, 665
  - 解锁，635, 650, 662, 672

### K

### 内核，259
- 阻塞，310, 313, 330
- 执行概况，261
- 非抢占式，260-261, 274, 276
- 抢占式，260-262, 269, 273, 276, 279
- 单栈，276-278

### 键盘默认和 caps_locked 状态，60, 62, 67
- UML 状态图，78
### 按键事件，66-67

### L

### 后进先出（LIFO）策略，218-219, 227, 230
### 最近公共祖先（LCA），80, 177-180

### QP 和 QP-nano 的许可策略
- 闭源，680
  - 闭源类型，680
  - 商业许可，680
- GNU 通用公共许可证第 2 版，681-684
- 非营利机构、学术机构和私人机构，681-684
- 个人，680-681
- 开源，679-680
  - 软件评估，680
- 版权法，679
- 开源，679-680

### 里氏替换原则（LSP），73-74
### LM3S811 微控制器，11
### 低端 8 位和 16 位单片机，611
### Luminary Micro Quickstart 应用程序，6

### M

### 机器接口函数
- dispatch()，106-107, 112, 115, 118, 129, 131-133, 135, 137, 142, 145, 162, 631
- init()，106, 111, 115-116, 118, 125, 129, 131, 133, 135, 631





### 机器接口函数
- Qhsn_dispatch(), 154, 162, 171, 174–178, 196
- Qhsn_init(), 162, 165, 170, 172–174, 183
- Qhsn_isr(), 154, 162–163
- Qhsn_init(), 163, 165
- Signal_tick(), 163, 165
- StateTable_empty(), 116, 135

### 宏
- Alarm_dispatch(), 236
- Alarm_init(), 236
- LEFT(), 456
- OS_ENTER_CRITICAL(), 424
- OS_EXIT_CRITICAL(), 425
- QACTIVE_EQUEUE_QNONEMPTY_Q_, ONEMPTY_Q_, 406, 434–435, 501–502
- QACTIVE_EQUEUE_SIGNAL(), 406, 434–435, 501
- QACTIVE_EQUEUE_WAIT_(), 406, 501
- Q_ALLEGE(), 173
- Q_ASSERT(), 170, 182
- Q_DEFINE_THIS_MODULE(), 409
- QEP_EXIT(), 182
- QF_ACTIVE_DISPATCH_(), 534
- QF_POOL_EVENT_SIZE(), 406
- QF_EPOOL_GET(), 407
- QF_EPOOL_INIT(), 406
- QF_EPOOL_PUT(), 407
- QF_EPOOL_TYPE(), 406
- QF_INT_KEY_TYPE(), 402, 412, 424, 434
- QF_INT_LOCK(), 404, 515, 529
- QF_INT_UNLOCK(), 404, 425, 515, 529
- QF_ISR_KEY_TYPE, 637, 650, 675
- QF_ISR_LOCK()/QF_ISR_UNLOCK(), 637
- QF_ISR_NEST, 636, 655, 665
- QF_MAX_ACTIVE, 617, 633, 643
- QF_TIMEOUT_CTR_SIZE, 619, 627, 641–642, 672
- Q_HANDLED(), 136, 141–142, 160, 188–191
- Q_IGNORED(), 136, 142
- QK_EXIT_RESTORE(), 524, 530
- QK_EXIT_SAVE(), 523–524, 530
- QK_ISR_ENTRY(), 504, 526–527, 529, 674
- QK_ISR_EXIT(), 674
- QK_MUTEX, qxk.h, 658, 666
- QK_PREEMPTIVE, 657–658
- QK_SCHEDULE(), 501, 503, 506–507, 509, 529
- QK_TLS(), 510–511, 530
- Q_NFSM, 619
- Q_PAR(), 622
- Q_PARAM_SIZE, 617, 620, 626, 639
- Q_PAR(me), 625
- Q_ROM, 398, 412, 616
- Q_ROM(me), 399
- Q_ROM_VAR, 200, 616–617
- Q_BEGIN(), 557, 562–563, 566, 578–579, 607
- Q_END(), 557, 562
- QS_FUN_O, 558
- QS_FUN_DICTIONARY(), 577
- QS_FUN_PTR_SIZE, 558, 581
- Q_SIG(), 622
- Q_SIGNAL_SIZE, 155, 200, 399–400, 558
- QS_INT(), 600
- QS_OBJ_DICTIONARY(), 575, 605–606
- QS_OBJ_PTR_SIZE, 558
- Q_SPY, 553, 556
- QS_QS_OBJ(), 557
- QS_SIG(), 558
- QS_SIG_DICTIONARY(), 577, 605
- QS_STR(), 607
- QS_TIME_SIZE, 581
- QS_U8(), 607
- Q_SUPER(), 158, 160, 173, 176–177, 188, 201, 625–626, 640
- Q_TRAN(), 136–137, 141–143, 160, 163, 166, 173, 176, 188–191, 193, 201, 625–626
- return Q_HANDLED(), 142
- RIGHT(), 456
- TRAN(), 111–112, 116, 122, 125, 129–130

### QF 中的内存分区
- 事件池, 335

### 内存池
- 289–291, 369–377
- free(), 289
- malloc(), 289–290
- 原生, 313

### 消息队列
- 282
- 在活动对象中, QF, 329, 559
- msgQReceive(), 283
- msgQSend(), 283
- 安全机制, 283

### 微控制器 (MCU)
- 8 位, 311
- 16 位, 311

### 导弹故事
- 620

### 车用软件可靠性协会 (MISRA)
- 309

### MSP430F2013 微控制器 [TI 07]
- 612, 672

### N
- 原生 QF 活动对象队列, 406

### 嵌套 switch 语句，定时炸弹状态机
- 缺点, 112-113
- 实现技术, 108-112
- 变体, 113

- 嵌套向量中断控制器 (NVIC), 321
- 非抢占式内核, 614
- 数字键盘, 74

### O
- 面向对象编程 (OOP), 270
  - 鸟对象
    - flying (), 72
    - 门打开状态, 71, 76-77

### 面向对象状态设计模式
- 优点和缺点, 130-131
- 实现技术, 125-130
- UML 类, 124-125
- 变体, 131-132

- OMG 07, 266, 269, 292
- 一次性定时事件，在 QF 实时框架中复用, 359
- 不透明指针, 236

### 正交组件状态模式
- 优点, 244
- AlarmClock 类及其 UML 状态机, 231
- 后果, 243-244
- 意图和问题, 230-231
- 已知用途, 244
- 示例代码
  - AlarmClock 状态机定义 (文件 c.c), 239-243
  - Alarm 组件声明 (文件 alarm.h), 236
  - Alarm 机定义 (文件 alarm.c), 237-239
  - 通用信号和事件 (文件 clock.h), 235-236
  - COMP.EXE, 输出生成, 234
  - 解决方案, 231-234

- 正交区域 (OR), 74-75
- 活动对象中的 osObject 数据成员, QF, 326

### P
- 行人活动对象, 671

### 行人灯控制 (PELICAN)
- 过路控制器, 661, 671
- 过路状态机, 669-671

### 哲学家
- 活动事件队列大小, 478
- 时序图, 448
- 状态机, 451-452, 457
- 系统初始化和 DPP 应用程序启动, 458

- 平台抽象层 (PAL), 50, 309-310, 323, 386, 388-389

### 移植 QF 内核
- FPU 保存和恢复, 531
- qep_port.h 头文件, 525
- qf_port.h 头文件, 525-526
- qk_port.h 头文件, 526-531
- 要求, 524-525

### 抢占式运行至完成内核, 655-666
- 特性优势, 514-515
- 扩展上下文切换, 520-524
- 优先级天花板互斥量, 515-518
- 线程本地存储 (TLS), 515-520
- 中断处理实现, 503-506
- qic 源文件, 511-514
- qkh 头文件, 498-503
- qk_sched.c 源文件, 506-511
- 源代码组织, 496-498
- FPU 保存和恢复移植, 531
- qep_port.h 头文件, 525
- qf_port.h 头文件, 525-526
- qk_port.h 头文件, 526-531
- 要求, 524-525
- 移植测试, 524-525
- 异步抢占, 531-535
- 哲学家就餐问题 (DPP), 531
- 扩展上下文切换, 539
- 优先级天花板互斥量, 535-536
- TLS 演示, 536-539
- RTC 内核异步抢占, 488-491
- 非阻塞, 487
- 堆栈多任务, 486-487
- 堆栈利用率, 491-494
- 步骤, 484-485
- 同步抢占, 487-489
- 传统抢占式内核, 494-496

### 优先级天花板互斥量接口, 658
- 机制, 666

- QF 中的优先级编号系统, 331, 333
- 可编程中断控制器 (PIC), 321, 527, 529
- 发布-订阅机制, 14-15

### Q
- QActiveCB, 615-616, 632, 644-645
- QActive 类, 268, 315-316, 327, 341
- QActive_post(), 646-648, 660
- QActive_postISR(), 649-650, 665

### QEP 事件处理器, 13, 297, 312, 315-316, 326, 333
- 另请参阅 运行至完成 (RTC)
- 特性, 150-151

### 分层状态处理器函数
- C 版本, 158-160
- C++ 版本, 160-161
- 超态指定, 158

### HSM 类 (QHsm)
- C++ (类 QHsm), 162-163
- C (结构 QHsm)
  - 入口/退出动作, 166-168
  - 事件, 174-177
  - 通用状态转换, 177-183
  - 嵌套初始转换, 166-168
  - 保留事件和助手宏, 168-170
  - 最顶层初始转换, 170-174
  - 顶态和初始伪状态, 164-165

### HSM 实现步骤
- 初始转换编码, 189-190
- 入口和退出动作编码, 189
- 信号枚举, 185
- 事件, 185-186
- 守护条件编码, 190-191
- 初始伪状态, 188
- 内部转换, 190
- 常规转换, 190
- 特定状态机推导, 186-187
- 状态处理器函数, 188-189
- 移植和配置, 199-201
- C 中的 QEvent 结构, 155-156
- C++ 中的 QEvent 结构, 157
- QSignal, 154-155
- 结构 QEvent 类, 155-157
- QHsm 类, 152-153
- 源代码组织, 153-154

### 使用指南
- 访问事件参数, 194-195
- 格式不正确的状态处理器, 193
- 当前事件意外损坏, 198-199
- 不完整的状态处理器, 192-193
- 事件指针强制转换不正确, 194
- 初始转换中非子状态目标, 195-196
- 运行至完成 (RTC) 语义违反, 198
- 入口或退出动作内的状态转换, 193
- 信号粒度次优, 197-198
- switch 语句, 196-197

### QEP FSM 实现
- 优点, 142-143
- 应用程序特定代码, 137-142
- 事件处理器结构, 132-134
- 实现文件, 134-137
- 状态处理器函数, 132
- 结构, 133
- 变体的缺点, 143-144

- QEP-nano 事件处理器, 612-613, 619, 631-632, 637-640
- QEP-nano 信号, 621, 637
- QEQueue 队列类, 316
- QF 框架中 QEvent.dynamic_ 数据字节, 334
- QF_active[] 数组, 615-619, 621, 625, 632-633, 644-645, 652-653
- QF 内存池类 (QMPool), 316
- QF_onStartup(), 653

### qf_port.h 头文件
- 活动对象事件队列操作, 406
- QActive 的派生，基类, 402-403
- 事件池操作, 406-407
- 使用的包含文件, 404-405
- 仅在 QF 内部使用的接口，不在应用程序中使用, 405-406
- Linux 控制台 POSIX 控制, 432-433
- µC/OS-II (常规 RTOS), 423-425
- 平台特定的 QActive 数据成员，类型, 402
- QF 临界区机制, 404
- QF 框架，各种对象大小, 403-404





- 无条件中断
- 解锁策略，416
- QF_port 和配置
  - 构建 QF 库，步骤
  - 所需，392
- Linux（符合 POSIX 标准的常规操作系统）
- qep_port.c 头文件，432
- qf_port.c 源文件，435-441
- qf_port.h 头文件，432-435
- μC/OS-II（常规实时操作系统）
  - 构建脚本，430
  - 空闲处理，431
  - qep_port.c 头文件，422-424
  - qf_port.c 源文件，425-430
  - qf_port.h 头文件，423-425
  - 系统时钟滴答（QF_tick()），430
- 平台抽象层，389
- 移植，389
- QF_publish() 函数，349
- QF_publish() 发布事件，316
- QF_readySet()，645-646，652，660
- QF 实时框架，13-14，255
  - 活动对象，324-328
  - 事件队列，328-330
  - 内部状态机，328
  - 执行线程和优先级，330-333
  - 异步事件交换
    - QActive_postFIFO() 和 QActive_postLIFO()，36
    - QF_publish() 和 QActive_subscribe()，36
  - 临界区，318
  - 内部 QF 宏，323-324
  - 锁定和解锁中断
    - 无条件，321-323
    - lock_key 变量，319
    - 保存和恢复中断状态，319-321
  - 按契约设计（DbC），314
  - 事件传递机制
    - 直接事件发布，312，343-344
    - 发布-订阅事件传递，344-350
  - 事件管理
    - 自动垃圾回收，339-341
    - 延迟和召回事件，341-343
    - 动态事件分配，335-339
    - 结构体事件，333-334
  - 特性，308
  - 基于断言的错误处理，314
  - 内置软件跟踪插桩，314
  - 内置“原生”调度器，313
  - 直接事件发布和发布-订阅事件传递，312
  - 低功耗架构，313-314
  - 原生事件队列，313
  - 原生内存池，313
  - 开放式数量的定时事件，312
  - 可移植性，309-310
  - 可扩展性，310-311
  - 源代码，309
  - 对现代状态机的支持，312
  - 与 QK 抢占式内核的紧密集成，313
  - 零拷贝事件内存管理，312
  - FIFO 策略，312，367
  - LIFO 策略，312，342
  - 低功耗，313-314
  - 宏
    - QF_INT_KEY_TYPE，320-321
    - QF_INT_LOCK()，318，320
    - QF_INT_UNLOCK()，318，320
    - Q_NEW()，284
  - 内存管理，312
  - 原生 QF 事件队列，359-360
  - 活动对象队列，362-367
    - QFqueue 初始化，362
    - QEQueue 结构，360-362
    - “原始”线程安全队列，367-369
  - 原生 QF 内存池，369-372
    - 初始化，372-375
    - 内存块，375-377
  - 原生 QF 优先级集，377-379
  - ship，315
  - 源代码组织，316-317
  - tunnel，315
  - 定时事件，312
  - 时间管理
    - 启用和禁用，356-359
    - 系统时钟滴答和 QF_tick() 函数，354-356
    - 定时事件结构和接口，351-354
  - TIME_TICK 事件，18
- PLAYER_TRIGGER 事件，19
- 可移植性，309-310
- QK 抢占式内核，与...集成，313
- 可扩展性，310-311
- 结构
  - dispatch()，316
  - init()，315
  - missile，315
  - QEqueue，316
  - QF_publish()，316
  - QMpool，316
  - Q_NEW()，316
- QHsm 基类，268
- QHsm_dispatch()，639
- QHsm_init()，639
- QK，278
- QK_init()，657
- QK 内核
  - 优势，514-515
  - 扩展上下文切换
    - 异步抢占，520
    - 协处理器寄存器，521
  - 扩展调度器实现，522-524
  - 移植
    - 异步抢占，531-535
    - DPP 应用程序，531
    - 扩展上下文切换，539
    - 伪随机数（PRN），535-536
    - TLS 上下文，536-539
  - 优先级天花板互斥量，515-518
  - 调度器实现，522-524
  - 线程本地存储（TLS），515-520

### QK-nano

- 空闲循环，658-660
- 中断处理，665
- 内核，655，660，665，672-675
- 移植，657，672
- 抢占式运行至完成，655-666
- 优先级天花板互斥量，666
- 调度器，650，657，660-664
- QK-nano 接口 qkn.h，655-658
- QK 抢占式内核，307，310，313-314
- QK_schedule()，657-658，660，662-663
- QMPool 存储元素和内存缓冲区关系，370
- Q_NEW() 新建动态事件，316

### QP

- 开发指南
  - 启发式，445-446
  - 规则，444-445
- DPP
  - 应用程序执行，461-476
  - 应用程序终止，460-461
  - Linux，472-476
  - µC/OS-II，469-472
  - 需求，447
  - 序列图，447-449
  - 信号、事件和活动对象，449-451
  - 状态机，451-457
  - 系统初始化和应用程序启动，457-460
  - Cortex-M3 上的“原生”内核，465-469
  - DOS 上的“原生”内核，461-465
- 事件驱动平台，307，310
- RAM/ROM 占用，311
- 参考手册，386-387
- 容量规划
  - 事件池，479
  - 事件队列，476-479
  - 系统集成，480
- 源代码，309
- Q_PARAM_SIZE，620
- QP 或 QP/C++ 系统，310-311
- QP/C 参考手册（HTML 和 CHM 格式），387
- QP 事件驱动平台，49-50
- QP-nano，311
  - 活动对象，640-642
  - 编译器，615
  - 组件，613
  - 配置，676-678
  - 构造函数
    - QFsm_ctor()，642
    - QHsm_ctor()，642
  - 协作式“原生”内核，650-655
  - 临界区，634-637
  - 数据结构，615
  - 事件驱动
    - 应用程序，611
    - 基础设施，612
    - 范式，611
    - 平台，611
  - 事件队列，644-650
  - 事件驱动
    - QActive 结构，644
    - 存储，644
  - “Fly 'n Shoot”游戏，实现
    - 应用程序，611，613，616，630，631，656
    - 示例，614
    - 头文件，618-622
    - main() 函数，615-618
    - 信号限制，620
  - 函数
    - QActive_postSR()，629，634，636，642，655
    - QF_tick()，629，634，636，642-644，652，655
    - 主要特性
      - 任意状态转换拓扑，612
      - 嵌套，612
      - 线程安全事件队列，612
    - 宏
      - QActive_arm()，642
      - QActive_disarm()，642
      - QF_FSM_ACTIVE，64-642
      - QF_MAX_ACTIVE，64-642
    - 内存用量，675-678
    - 行人活动对象，671
    - PELICAN 过街示例，666-678
    - 移植，615，619
    - QK-nano 内核，619
    - 移植到带有 QK-nano 内核的 MSP430，672-675
    - 发布事件，646-648
      - ISR 级别，649-650
      - 任务级别发布，647
    - 处理器，615
    - QActive，640
    - 就绪集，645-646
    - QF_readySet()，646
    - 参考手册，633
    - 节，634-637
    - 源代码、示例和文档，633-634
    - 状态机，637-640
    - 结构，631-633
    - 系统时钟滴答，642-644
    - 定时事件，626-628
    - 版本，634
    - qpn_port.h，618-620
- QP 平台抽象层，255，278
  - 构建应用程序，390-391
  - 构建库，391-392，413
  - 目录和文件，392-397
  - 平台特定的 QF 回调函数，412-413
  - qep_pth() 头文件，398-400
  - qf_port.c 源文件，407-411
  - qf_port.h 头文件
    - 活动对象事件队列操作，406
    - 应用程序中的活动对象，403
    - QActive 的派生，基类，402-403
    - 事件池操作，406-407
    - 使用的包含文件，404-405
    - 仅在 QF 内部使用，不在应用程序中使用的接口，405-406
    - 平台特定的 QActive 数据成员，类型，402
    - QF 临界区机制，404
    - QF 框架，各种对象大小，403-404
  - qf_pth() 头文件，411
  - 系统时钟滴答（调用 QF_tick()），413
  - QP 移植，头文件，12-13
  - qp_port.h 头文件，13
  - 原生 QF 优先级集中的 QPset4 数据结构，377
- QS 软件跟踪系统
  - 中断，548-550
  - 串行端口，544-547
  - QS 目标组件
    - 回调函数
      - QS_getTime()，602
      - QS_initBuf()，558，569，600
      - QS_onCleanup()，558，580，600
      - QS_onFlush()，559，580，601
      - QS_onGetTime()，559，580，598，601，603
      - QS_onInit()，580
      - QS_onStartup()，558，569-570，600
    - 数据
      - 压缩，551
      - 传输协议，552，567
      - 过滤器，级别，551-552，562-566
    - 头文件
      - qa.h，553
      - qs_dummy.h，553
    - QS 跟踪记录，类型
      - 应用程序特定，579-580
      - 函数字典，577
      - 对象字典，575-577
      - 信号字典，577
    - QS 跟踪缓冲区
      - 函数
        - QS_onIdle()，574
        - QS_getBlock()，573-574
        - QS_getByte()，571-572
        - QS_initBuf()，569-570
        - QS_onStartup()，570
      - 初始化，QS_initBuf()，569-571
      - 接口
        - 块导向，573-574
        - 字节导向接口，571-572
- Quantum Spy(QS)，542
- 快速入门应用程序，257
- Q_USER_SIG，621

#### R

- 实时嵌入式（RTE）系统，255，508，540
- 实时面向对象建模（ROOM）
  - 语言，69
  - 方法，230
- 实时操作系统（RTOS），30，420
- 提醒器状态模式
  - 后果，218-219





### 提醒器状态模式
（续）
- 意图和问题，211-212
- 示例代码
  - 文件 reminder.c
  - 实现，214-218
  - REMINDER_EXE，输出解决方案生成，213

### 环形缓冲区
- 645, 648-649, 654, 664
- 事件，644
- 队列，FIFO，644

### 根目录操作
- 4

### 运行至完成（RTC）
- 48, 484, 612, 645, 655, 663-664
- 内核，308, 331, 612, 645
  - 异步抢占，488-491
  - 异步抢占场景，492-493
  - 中断处理，503-506
  - 非阻塞，487
  - 抢占式内核，498-499
  - QK.c 源文件，511-514
  - QK.h 头文件，498-503
  - QK_sched.c 源文件，506-511
  - 源代码组织，496-498
  - 栈多任务，486-487
  - 同步抢占，487-489
  - 同步抢占场景，491-492
  - 与传统抢占式内核，494-496
- 模型，67-68

### S

### 调度器
- 263, 274-276, 284
- 内置“原生”，313

### 信号量
- 260, 270, 291, 305

### 顺序伪代码
- 271

### 船舶主动对象
- QP-nano 中的实现，622-626

### 船舶结构，状态处理程序函数
- 39-41, 43-48

### 单事件循环
- 258

### 软件总线
- 281

### 许可证
- 版权声明，682
- 条款和条件，681-684
- 担保，681-684

### 跟踪
- 宏 Q_SPY，314
- QS，307-308, 314

### 跟踪概念
- 数据传输机制，544
- 主机驻留，543
- 后进优先策略，543
- 目标驻留，543-544
- 时间戳，544

### 跟踪技术
- 304
- printf() 语句，303

### 意面代码
- 65, 265

### 标准状态机实现
- C++ 异常处理，145
- 入口和退出动作，146
- 通用状态机接口并发模型，105-106
- 事件，106-108
- 守卫和选择伪状态，145-146
- 嵌套 switch 语句的优缺点，112-113
- 实现技术，108-112
- 变体，113
- 面向对象状态设计模式
  - 优缺点，130-131
  - 实现技术，125-130
  - UML 类，124-125
  - 变体，131-132
- 函数指针的作用，144-145
- QEP FSM 事件处理器优势，142-143
- 应用程序特定代码，137-142
- 实现文件，134-137
- 状态处理程序函数，132-134
- 结构，133
- 变体的缺点，143-144
- 状态表
  - 优势，122-123
  - 通用事件处理器，114-118
  - 一维，124
  - 技术，118-122
  - 二维，113-114
  - 变体，123
- 定时炸弹状态机，102-103

### 基于状态的解决方案
- 65

### 状态处理程序函数
- AO_Ship，624
- final()，210
- generic()，210
- QActive_defer()，227-228
- QActive_post()，626
- QActive_recall()，226, 228
- QHsm_lup()，626, 639
- QState，638
- QStateHandler，638
- Ship_active()，626
- Ship_flying()，626
- Ship_initial()，624
- specific()，210
- 状态处理程序，624
- TServer_idle()，228
- typedef，638
- UltimateHook_specific()，210

### 状态机
- 311, 326, 328
- 函数，639
- QHsm_dispatch()，639
- QHsm_init()，639
- QHsm_top()，639
- 初始化
  - 构造函数，42-43
  - 快速入门应用程序，50-52
  - 最顶层初始转换，42-43
- 宏
  - Q_HANDLED()，639
  - Q_IGNORED()，639
  - Q_PAR()，639
  - Q_SIG()，639
  - Q_SUPER()，640
  - Q_TRAN()，640
- QFsm_nonhierarchical，312
- QHsm 分层，312, 316
- 类型
  - 分层，637
  - 非分层，637
  - UML 兼容，312

### 状态
- 基本机器概念，59-68
- 图表比较，61-62
- 事件驱动编程，63
- 键盘
  - 行为，60
  - 带键盘的 UML 状态图，78
- 机器，63-64
- 模式
  - 延迟事件，219-230
  - 定义，205
  - 必要元素，204
  - 正交组件，230-244
  - 提醒器，211-219
  - 摘要，205
  - 转换到历史，244-251
  - 终极钩子，205-211
- 定性方面和定量方面，65
- 在状态中的角色，79
- 转换式编程，63
- 转换
  - 守卫 g()，79

### 状态表
- 通用事件处理器
  - 事件结构，116-122
  - 安全代码，115-117
  - 状态机，114-115
- 实现状态机的优势，122-123
- 一维，124
- 状态机，114-115
- 技术，118-122
- 二维，113-114
- 变体，123

### Stellaris EV-LM3S811 评估套件
- 3-4
- ARM Cortex-M3，4
- 示例代码，9

### 结构
- 主动对象，616, 621-622, 631
- QActiveCB，616, 644
- ActiveCB，616, 631

### 系统时钟滴答
- 293-294
- 抖动，293
- QF_tick(Function)，293

### T

### 表主动对象
- DPP 应用程序终止，460
- 事件队列大小调整，478-479
- Linux，476
- 序列图，448-449
- 状态机，452-457
- 系统初始化和 DPP 应用程序启动，458
- Cortex-M3 上的“原生”内核，468
- DOS 上的“原生”内核，465

### 原生 QF 主动对象队列中的尾索引
- 364-365

### 任务控制块 (TCB)
- 259

### 任务级中断锁定
- 635

### 任务级响应
- 261-262, 273, 276

### 任务/线程
- 259

### Telelogic Rhapsody 设计自动化工具
- 273

### 线程本地存储 (TLS) 定义
- 518
- QActive_start() 函数，514
- QK 移植测试，536-539
  - QK 中的支持，519-520
  - 用途，515
- thread_routine() 静态函数，439-440

### 定时炸弹状态机
- FSM 技术，138-144
- 实现技术，102-103
- 嵌套 switch 语句，108-113
- 面向对象状态设计模式，124-132
- 源代码，104-105
- 状态模板，114-124

### 定时器
- 191
- disarm() 操作，292
- postEvery()，292
- postIn()，292
- QEvent，292
- QTimeEvt，292
- rearm() 操作，292

### 信号
- BSP_TICKS_PER_SEC，674
- Q_ENTRY，626
- Q_EXIT()，626
- Q_INIT()，626

### 工具
- borland C/C++ 编译器，4
- Borland Turbo C++-1.01，8
- IAR EWARM，9

### 交通灯控制器
- 666-667

### U

### 转换到历史状态模式
- 意图和问题，245
- 示例代码
  - 后果，250-251
  - (文件 history.c)
  - 实现，247-250
  - HISTORY_EXE，输出生成，246
- 已知用途，251
- 解决方案，245

### Turbo C++ 1.01 编译器
- 614, 629-630

### 终极钩子状态模式
- 后果，211
- 意图和问题，205
- 示例代码
  - (文件 hook.c)
  - 实现，208-211
  - HOOK_EXE，输出生成，208
- 解决方案，206-207
- 模板方法 OO 设计，211

### 统一建模语言 (UML)
- 685-686, 690
- 内部转换
  - ANY_KEY 事件，78
  - 语义，165, 170, 669-670
- 序列图，17-18
- 规范，190
- 状态图，转换 D，90
- 状态机，68-69, 668
  - 动作和转换，67
  - 架构腐化，65
  - 行为，69, 95-96
  - 图表和流程图，61-63
  - 细化复合状态，94-95
  - 入口和退出动作，75-77
  - 事件-动作范式，56-59
  - 事件延迟，83
  - 事件驱动编程，55-56
  - 事件，66-67, 82-83
  - 扩展机器，63-64
  - 完成，96
  - 守卫条件，64-66
  - 层级嵌套状态，69-71
  - 维护，92-93
  - 高级设计代码，85
  - if-else 结构，55
  - 继承，71-73
  - 内部转换，77-78
  - 局限性，86-87
  - Liskov 替换原则，73-74
  - 局部和外部转换，81-82
  - 正交区域，74-75
  - 问题规范，91-92
  - 伪状态，83-85
  - 运行至完成执行模型，67-68
  - 扫描，93-94
  - 语义，87-91
  - 状态变量，值，60
  - 烤面包机状态机，76
  - 转换执行序列，78-81
- 状态机和事件驱动编程
  - DOS 版本（C 语言），7-8
  - 安装目录，4
  - main() 函数，11-16
- 状态机语义
  - DIGIT_D 情况，95
  - operand2 等于...，92
  - operand1 运算符，92
  - printf()，87
  - qhashstc.，91
  - QHMST_EXE，87-88, 90
  - 转换 G，89
- 类 UNIX 平台，16

### V

### QF 中“原生”内核低功耗睡眠模式
- 384

### 可变调度器
- 309-310

### 变量
- 65

### Visual Basic 计算器
- CE (取消输入) 按钮，57
- 崩溃前和崩溃后，57
- 当前上下文，58-59
- DecimalFlag，58, 65-66
- entering_the_fractional_, part_of_a_number，66
- qpEventVtable.exe，56, 58
- 事件处理程序范式，59
- 事件处理程序过程，58
- 全局变量
  - LastInput，58
  - NumOps，58
  - 运算符事件，58
  - OpFlag，58
  - priori，66
- 问题，56-57

### VisualSTATE 引擎
- 266

### W

### 等待中断 (WFI)
- 回调函数，419

### Z

### 主动对象中的零拷贝事件队列
- 312, 329, 333, 341, 347, 387





## 用于 C/C++ 的实用 UML 状态图
### 第二版 嵌入式系统的事件驱动编程
### 米罗·萨梅克

## 使用本书，轻松从传统顺序编程过渡到现代事件驱动编程！

《用于 C/C++ 的实用 UML 状态图》第二版弥合了统一建模语言（UML）高级抽象概念与现代分层状态机（UML 状态图）实际编程方面之间的差距。本书介绍了一种名为 QP 的轻量级、开源事件驱动基础设施。该基础设施使您无需大型工具即可直接手动编写 C 或 C++ 中的 UML 状态图和并发事件驱动应用程序。

- 从传统有限状态自动机到现代 UML 状态机，理解状态机概念
- 掌握状态机编码技术和设计模式。通过可执行示例学习
- 解锁关键事件驱动编程概念，包括控制反转、阻塞与非阻塞代码以及运行至完成（RTC）执行语义

- 深入了解 QP 基础设施。QP 可与几乎任何 OS/RTOS 配合使用，充分利用现有设备驱动程序、通信协议栈和其他中间件
- 实践学习，访问 http://elsevierdirect.com/companions/9780750687065 伴随网站包含 QP 的完整开源代码，以及针对 80x86、ARM Cortex-M3、MSP430 和 Linux 的移植，还有书中描述的所有示例

### 包含免费在线会员资格
您的免费 Newnes 在线会员资格可让您访问前沿领域专家提供的 4 个可下载精选内容！

米罗·萨梅克博士是 Quantum Leaps 的创始人兼总裁，这是一家开源公司，为嵌入式系统提供基于状态机的轻量级事件驱动应用程序框架。他为多家杂志撰写了大量文章（包括 C/C++ Users Journal），是嵌入式系统会议的常客演讲者，并多年担任 Embedded Systems Design 杂志编辑顾问委员会成员。他曾在多家硅谷公司担任嵌入式软件架构师，此前曾在 GE Medical Systems（现 GE Healthcare）担任嵌入式软件工程师。萨梅克博士在德国达姆施塔特的 GSI 获得核物理学博士学位。

