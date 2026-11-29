# Renesas RX62N 的 μC OS-III






![](img/ef2060a572efd7e3a5e73acf821080ba_0_0.png)




这两部分书籍以 Micrium 的 µC/OS-III 内核为参考，重点介绍了实时内核的工作原理。第一部分概述了实时内核的操作，并详细介绍了 µC/OS-III 实现和使用的各个方面。

此书还配备了功能多样的评估板（Renesas YRDKRX62N）、开发环境以及针对 Renesas RX62N MCU 的应用示例。

RX62N 是一款基于修正哈佛架构、具有 5 级指令流水线、硬件 FPU 和 DSP 功能以及包括以太网在内的丰富连接性的高性能 32 位 Flash MCU。本书第二部分的应用示例实现了日益先进的功能。读者还可以使用可扩展的评估板开发自己的原型。

µC/OS-III 是一款专为满足当今嵌入式系统严苛要求而设计的高度可移植、可 ROM 化、可扩展、抢占式实时多任务内核。µC/OS-III 是广受欢迎的 µC/OS-II 实时内核的继任者，但可以通过微小修改使用大部分 µC/OS-II 的移植包。µC/OS-III 的部分功能如下：

- 具有相同优先级任务轮询调度的抢占式多任务
- 支持无限数量的任务和其他内核对象
- 丰富的服务集：信号量、具有完全优先级继承的互斥信号量、事件标志、消息队列、定时器、固定大小内存块管理等。
- 内置性能测量

![](img/ef2060a572efd7e3a5e73acf821080ba_1_0.png)

关于作者：Jean Labrosse 于 1999 年创立了 Micrium。他是波士顿和硅谷嵌入式系统会议以及其他行业会议的常客。他是两本嵌入式设计权威著作的作者：《MicroC/OS-II，实时内核》和《嵌入式系统构建模块：C 语言完备即用模块》。他拥有加拿大魁北克省谢布鲁克大学的 BSEE 和 MSEE 学位。www.micrium.com
让·J·拉布罗斯 创始人、总裁兼首席执行官

![](img/ef2060a572efd7e3a5e73acf821080ba_1_1.png)

![](img/ef2060a572efd7e3a5e73acf821080ba_1_2.png)

献我亲爱的、体贴的妻子 Manon，
以及我们的两个孩子 James 和 Sabrina。

## Foreword to µC/OS-III — by Jack Ganssle

Your system has to read a keyboard and update the display. That's pretty easy to handle in a simple loop.

Oh, wait, then there's the A/D converter which needs service once a millisecond. The data is noisy so ten samples must be averaged and the result fed into a computation which is sent to the display. But you can't do the math till the results of the encoder become available, and that can only be read on 20 msec intervals.

But don't forget to monitor the radiation source; if it goes out of limits a safety protocol has to be invoked to avoid harming users. That has to be monitored every 250 milliseconds.

How would one write this code? Sure, it's possible to write an interrupt handler that takes clock ticks and then, via a number of tortured loops, sequences off the proper activities. It'll be tough to debug and harder to maintain. You can be sure the boss will come in, red-faced, wondering why the heck the system only looks at safety parameters every quarter second when any idiot knows the rate should be 0.230 sec, no matter how he wrote the spec. The loops grow more complex and the program ever more convoluted.

This is a very old problem, one solved by the use of a Real-Time Operating System (RTOS). Write each activity as a separate task. The code is simple, crystal clear, and easy to change.

An old problem, yes. But there's surprisingly little written about the use of an RTOS. Jean Labrosse wrote one of the first and best books on the subject: the first edition of this volume. I'm told the first edition, and the subsequent second edition, are the best selling books ever published about embedded systems, and I'm not surprised. Extremely-well written, they covered the subject in depth and with finesse. He wrote using the µC/OS and µC/OS-II RTOSes as examples.

Now, Jean and the crew at Micrium have a new and hugely improved version of that RTOS: µC/OS-III. Where µC/OS-II is a commercial quality product, one that even meets the highest safety-critical requirements, µC/OS-III takes that quality and reliability level to even the most demanding applications.

Jean has supplemented the new RTOS with this book. It’s much weightier than his previous RTOS books as this volume goes in depth into the nuances of using an operating system in real applications. µC/OS-III lays out the rationale behind an RTOS, and then in a very logical fashion presents each of the resources provided by an RTOS and how one goes about using those features in a product. Though µC/OS-III is used as an example, it is not presented as the canonical RTOS, and users of any real-time operating system will find this material immensely useable.

I have long counted Jean a friend, and have great respect for his perfectionism. That is clear when reading the µC/OS source code, which is probably the most beautiful code I have read, and, since it has been used in products certified to DO-178B level A, also works!

That perfectionism also manifests itself in this book, in which it’s clear he has taken pains to get every fact right, every drawing clear, all while maintaining a very consistent style.

This is a book by an engineer, for engineers (including engineering students). Devoid of fluff, it’s packed with information about using an RTOS in a real system... today. What do I need to do to get started? What are all those files? Where is the information I need located?

Are you using an RTOS? If so, read this book. If you’re not using one, read this book; not every embedded system needs an operating system, but there are too many that have been cobbled together through the painful use of ad hoc loops that an RTOS would vastly improve.

## WHAT IS µC/OS-III?

µC/OS-III (pronounced “Micro C O S Three”) is a scalable, ROMable, preemptive real-time kernel that manages an unlimited number of tasks. µC/OS-III is a third-generation kernel and offers all of the services expected from a modern real-time kernel, such as resource management, synchronization, inter-task communications, and more. However, µC/OS-III offers many unique features not found in other real-time kernels, such as the ability to complete performance measurements at run-time, to directly signal or send messages to tasks, achieve pending on multiple kernel objects, and more.

## WHY A NEW µC/OS VERSION?

The µC/OS series, first introduced in 1992, has undergone a number of changes over the years based on feedback from thousands of people using and deploying its evolving versions.

µC/OS-III is the sum of this feedback and experience. Rarely used µC/OS-II features were eliminated and newer, more efficient features and services, were added. Probably the most common request was to add round robin scheduling, which was not possible for µC/OS-II, but is now a feature of µC/OS-III.

µC/OS-III also provides additional features that better exploit the capabilities of today’s newer processors. Specifically, µC/OS-III was designed with 32-bit processors in mind, although it certainly works well with 16- and even several 8-bit processors.





## µC/OS-III GOALS

µC/OS-III 的主要目标是提供一流的实时内核，它能从嵌入式产品进度中节省数月的开发时间。使用像 µC/OS-III 这样的商业实时内核，为处理日益复杂的嵌入式设计的设计工程师提供了坚实的基础和框架。

µC/OS-III（因此也是本书）的另一个目标是解释商业级内核的内部工作原理。这种理解将帮助读者做出合理的设计决策，并在硬件和软件之间进行有意义的明智权衡。

# Chapter 1

## Introduction

实时系统是指计算值的正确性及其及时性处于首要地位的系统。实时系统分为两种类型：硬实时和软实时。

硬实时和软实时系统的区别在于它们对错过截止日期的容忍度以及错过截止日期所带来的后果。截止日期过后才正确计算出的值通常是无用的。

对于硬实时系统，错过截止日期不是选项。事实上，在许多情况下，错过截止日期往往会导致灾难，可能涉及人类生命。然而，对于软实时系统，错过截止日期通常不那么关键。

实时应用涵盖广泛，但许多实时系统是嵌入式系统。嵌入式系统是构建在系统中的计算机，用户不会将其视为计算机。以下列表仅显示嵌入式系统的一些示例：

- **航空航天**
  - 飞行管理系统
  - 喷气发动机控制
  - 武器系统

- **音频**
  - MP3 播放器
  - 放大器和调谐器

- **汽车**
  - 防抱死制动系统
  - 气候控制
  - 发动机控制
  - 导航系统（GPS）

- **通信**
  - 路由器
  - 交换机
  - 手机

- **计算机外设**
  - 打印机
  - 扫描仪

- **家用**
  - 空调设备
  - 恒温器
  - 白色家电

- **办公自动化**
  - 传真机 / 复印机

- **过程控制**
  - 化工厂
  - 工厂自动化
  - 食品加工

- **机器人**

- **视频**
  - 广播设备
  - 高清电视

- **以及更多**

实时系统通常比非实时系统更难设计、调试和部署。

## 1-1 FOREGROUND/BACKGROUND SYSTEMS

低复杂度的小型系统通常设计为前台/后台系统或超级循环。应用程序由一个无限循环组成，该循环调用模块（即任务）来执行所需操作（后台）。中断服务例程（ISR）处理异步事件（前台）。前台也称为中断级；后台称为任务级。

不幸的是，本应在任务级执行的关键操作必须由 ISR 处理，以确保它们能及时处理。这导致 ISR 执行时间比应有的时间更长。此外，ISR 提供给后台模块的信息，直到后台例程轮到执行时才会被处理，这称为任务级响应。最坏情况下的任务级响应时间取决于后台循环执行需要多长时间，因为典型代码的执行时间不是恒定的，循环中连续通过某一部分所需的时间是不确定的。此外，如果进行代码更改，循环的时序会受到影响。

大多数大批量、低成本的基于微控制器的应用（例如微波炉、电话、玩具等）都设计为前台/后台系统。

![](img/ef2060a572efd7e3a5e73acf821080ba_25_0.png)

## 1-2 REAL-TIME KERNELS

实时内核是管理微处理器、微控制器或数字信号处理器（DSP）的时间和资源的软件。

实时应用的设计过程涉及将工作拆分为任务，每个任务负责工作的一部分。任务（也称为线程）是一个简单的程序，它认为自己完全独占中央处理器（CPU）。在单 CPU 上，任何给定时间只有一个任务在执行。

内核负责任务管理。这称为多任务处理。多任务处理是在多个任务之间调度和切换 CPU 的过程。CPU 在多个顺序任务之间切换注意力。多任务处理提供了拥有多个 CPU 的错觉，并最大限度地利用 CPU。多任务处理还有助于创建模块化应用程序。多任务处理最重要的方面之一是，它允许应用程序员管理实时应用程序固有的复杂性。使用多任务处理时，应用程序更容易设计和维护。

µC/OS-III 是一个抢占式内核，这意味着 µC/OS-III 始终运行最重要的、准备就绪的任务，如图 1-2 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_26_0.png)

图 1-2 µC/OS-III 是一个抢占式内核

- F1-2(1) 一个低优先级任务正在执行。
- F1-2(2) 发生中断，CPU 向负责服务中断设备的 ISR 传递中断向量。
- F1-2(3) ISR 服务中断设备，但实际上做的工作很少。ISR 会向更高优先级的任务发送信号或消息，该任务将负责处理中断设备的大部分工作。例如，如果中断来自以太网控制器，ISR 只需向任务发送信号，该任务将处理接收到的数据包。
- F1-2(4) 当 ISR 结束时，µC/OS-III 注意到 ISR 已使一个更重要的任务准备就绪，因此不会返回到被中断的任务，而是上下文切换到更重要的任务。
- F1-2(5) 更高优先级的任务执行并执行响应中断设备所需的处理。
- F1-2(6) 当更高优先级的任务完成工作时，它会循环回到任务代码的开头，并调用 µC/OS-III 函数等待来自设备的下一个中断。
- F1-2(7) 低优先级任务在被中断的准确位置恢复，不知道发生了什么。

像 µC/OS-III 这样的内核还负责管理任务之间的通信以及管理系统资源（内存和 I/O 设备）。

内核会为系统增加开销，因为内核提供的服务需要时间来执行。开销的大小取决于这些服务被调用的频率。在设计良好的应用程序中，内核使用 CPU 时间的 2% 到 4%。而且，由于 µC/OS-III 是添加到应用程序中的软件，它需要额外的 ROM（代码空间）和 RAM（数据空间）。

低端单片机通常无法运行像 µC/OS-III 这样的实时内核，因为它们可用的 RAM 非常少。µC/OS-III 需要 1 KB 到 4 KB 的 RAM，此外每个任务还需要自己的堆栈空间。µC/OS-III 可以在只有 4 KB RAM 的处理器上运行。

最后，µC/OS-III 通过提供大约 70 种不可或缺的服务，允许更好地利用 CPU。在使用像 µC/OS-III 这样的实时内核设计系统后，您将不会再回到设计前台/后台系统。

## 1-3 RTOS (REAL-TIME OPERATING SYSTEM)

实时操作系统通常包含一个实时内核和其他更高级别的服务，例如文件管理、协议栈、图形用户界面（GUI）和其他组件。大多数附加服务都围绕 I/O 设备。

Micrium 提供一套完整的 RTOS 组件，包括：µC/FS（嵌入式文件系统）、µC/TCP-IP（TCP/IP 协议栈）、µC/GUI（图形用户界面）、µC/USB（USB 设备、主机和 OTG 协议栈）等。这些组件中的大多数都设计为独立工作。除了 µC/TCP-IP，使用应用程序中的组件不需要实时内核。事实上，用户可以只选择应用程序所需的组件。如需更多详情和报价，请联系 Micrium（www.micrium.com）。

## 1-4 µC/OS-III

µC/OS-III 是一个可扩展、可 ROM 化、抢占式实时内核，可管理无限数量的任务。µC/OS-III 是第三代内核，提供现代实时内核所期望的所有服务，包括资源管理、同步、任务间通信等。但是，µC/OS-III 还提供许多其他实时内核中没有的独特功能，例如能够在运行时执行性能测量、直接向任务发送信号或消息，以及在信号量和消息队列等多个内核对象上挂起（即等待）。

以下是 µC/OS-III 提供的功能列表：

**源代码：** µC/OS-III 以 ANSI-C 源代码形式提供给被许可人。µC/OS-III 的源代码可以说是目前可用的最清晰、最一致的内核代码。清晰的源代码是 Micrium 企业文化的一部分。尽管许多商业内核供应商为其产品提供源代码，但除非代码遵循严格的编码标准，并附带带有示例的完整文档来展示代码的工作原理，否则这些产品可能笨拙且难以驾驭。借助本书，您将深入了解 µC/OS-III 的内部工作原理，这将保护您的投资。





### 直观的应用程序编程接口 (API)

µC/OS-III 非常直观。一旦熟悉所使用的统一编码约定，就可以简单地预测要为所需服务调用的函数，甚至可以预测需要哪些参数。例如，指向对象的指针始终是第一个参数，指向错误代码的指针始终是最后一个参数。

### 抢占式多任务

µC/OS-III 是一个抢占式多任务内核，因此，µC/OS-III 始终运行最重要的就绪任务。

### 相同优先级任务的轮询调度

µC/OS-III 允许多个任务在相同优先级别上运行。当多个相同优先级的任务准备好运行，且该优先级别是最重要级别时，µC/OS-III 为每个任务运行用户指定的时间，称为时间片。每个任务可以定义自己的时间片，如果任务不需要完整的时间片，也可以将 CPU 让给相同优先级的另一个任务。

### 低中断禁用时间

µC/OS-III 拥有多个内部数据结构和变量，需要以原子方式访问。为确保这一点，µC/OS-III 能够通过锁定调度器而不是禁用中断来保护这些关键区域。因此，中断禁用时间非常短。这确保了 µC/OS-III 能够响应一些最快的中断源。

### 确定性

使用 µC/OS-III 的中断响应是确定性的。此外，µC/OS-III 提供的大多数服务的执行时间也是确定性的。

### 可扩展性

占用空间（代码和数据）可根据应用程序要求进行调整。这假设可以访问 µC/OS-III 的源代码，因为添加和删除功能（即服务）是在编译时通过大约 40 个 #defines 完成的（参见 OS_CFG.H）。µC/OS-III 还会对传递给 µC/OS-III 服务的参数进行多项运行时检查。具体而言，µC/OS-III 验证用户未传递 NULL 指针、未从 ISR 调用任务级服务、参数在允许范围内、指定的选项有效等。这些检查可以在编译时禁用，以进一步减少代码占用空间并提高性能。µC/OS-III 可扩展的特性使其能够用于广泛的应用和项目。

### 可移植性

µC/OS-III 可以移植到大量 CPU 架构。大多数 µC/OS-II 移植版本可以通过最小的更改在几分钟内轻松转换为在 µC/OS-III 上运行，因此可以受益于 µC/OS-II 已支持的 45 多种 CPU 架构。

### 可 ROM 化

µC/OS-III 专为嵌入式系统设计，可以与应用程序代码一起 ROM 化。

### 运行时可配置

µC/OS-III 允许用户在运行时配置内核。具体而言，所有内核对象（如任务、堆栈、信号量、事件标志组、消息队列、消息数量、互斥信号量、内存分区和定时器）均由用户在运行时分配。这防止了在编译时过度分配资源。

### 任务数量无限制

µC/OS-III 支持无限数量的任务。然而，从实际角度来看，任务数量实际上受处理器可访问的内存量（代码和数据空间）的限制。每个任务都需要自己的堆栈空间，µC/OS-III 提供功能以允许在运行时监控任务的堆栈增长。

µC/OS-III 对每个任务的大小不施加任何限制，但基于所使用的 CPU 必须有一个最小大小。

### 优先级数量无限制

µC/OS-III 支持无限数量的优先级别。然而，为 µC/OS-III 配置 32 到 256 个不同的优先级别对大多数应用来说已足够。

### 内核对象数量无限制

µC/OS-III 允许任意数量的任务、信号量、互斥信号量、事件标志、消息队列、定时器和内存分区。用户在运行时分配所有内核对象。

### 服务

µC/OS-III 提供高端实时内核所期望的所有服务，例如任务管理、时间管理、信号量、事件标志、互斥量、消息队列、软件定时器、固定大小内存池等。

### 互斥信号量 (Mutexes)

互斥信号量用于资源管理。互斥信号量是一种特殊的信号量，具有内置的优先级继承机制，可消除无界优先级反转。对互斥信号量的访问可以嵌套，因此，一个任务最多可以获取同一个互斥信号量 250 次。当然，互斥信号量的所有者需要释放相同次数的互斥信号量。

### 嵌套任务挂起

µC/OS-III 允许任务挂起自身或另一个任务。挂起任务意味着该任务不允许执行，直到由另一个任务恢复。挂起可以嵌套多达 250 层。换句话说，一个任务最多可以挂起另一个任务 250 次。当然，该任务必须被恢复相同次数，才能有资格在 CPU 上运行。

### 软件定时器

定义任意数量的“一次性”和/或“周期性”定时器。定时器是倒计时计数器，在倒计时到 0 时执行用户定义的操作。每个定时器可以有自己的操作，如果定时器是周期性的，则定时器会自动重新加载，并且每次倒计时达到零时都会执行该操作。

### 等待多个对象

µC/OS-III 允许应用程序同时等待（即 pend）多个事件。具体而言，任务可以等待多个信号量和/或消息队列被发布。等待任务在任一事件发生时立即唤醒。

### 任务信号

µC/OS-III 允许 ISR 或任务直接向任务发送信号。这避免了仅为了向任务发送信号而创建中间内核对象（如信号量或事件标志），并因此获得更好的性能。

### 任务消息

µC/OS-III 允许 ISR 或任务直接向任务发送消息。这避免了创建和使用消息队列，并且也能获得更好的性能。

### 任务寄存器

每个任务可以拥有用户定义数量的“任务寄存器”。任务寄存器不同于 CPU 寄存器。任务寄存器可用于保存“errno”类型变量、ID、按任务基础的中断禁用时间测量等。

### 错误检查

µC/OS-III 验证未传递 NULL 指针、用户未从 ISR 调用任务级服务、参数在允许范围内、指定的选项有效、处理程序作为操作所需对象的服务参数的一部分被传递给正确的对象，等等。每个 µC/OS-III API 函数都会返回关于函数调用结果的错误代码。

### 内置性能测量

µC/OS-III 具有内置功能，用于测量每个任务的执行时间、每个任务的堆栈使用量、任务执行次数、CPU 使用率、ISR 到任务和任务到任务的响应时间、某些列表中条目的峰值数量、按任务基础的中断禁用和调度器锁定时间，等等。

### 可轻松优化

µC/OS-III 的设计旨在根据 CPU 架构轻松优化。µC/OS-III 中使用的大多数数据类型都可以更改，以更好地利用 CPU 的自然字长。此外，优先级解析算法可以轻松用汇编语言编写，以利用位置位和清除、计数前导零 (CLZ) 或查找第一个 1 (FF1) 等特殊指令。

### 死锁预防

所有 µC/OS-III “pend” 服务都包含超时，这有助于避免死锁。

### 任务级别的时钟处理

µC/OS-III 中的时钟滴答管理器由一个任务完成，该任务接收来自 ISR 的触发。由任务处理延迟和超时大大降低了中断延迟。此外，µC/OS-III 使用哈希增量列表机制，进一步减少了处理任务延迟和超时的开销。

### 用户定义的钩子

µC/OS-III 允许移植和应用程序程序员定义“钩子”函数，这些函数由 µC/OS-III 调用。钩子只是一个定义的函数，允许用户扩展 µC/OS-III 的功能。这样的钩子之一在上下文切换期间被调用，另一个在任务创建时被调用，还有一个在任务删除时被调用，等等。

### 时间戳

对于时间测量，µC/OS-III 要求提供一个 16 位或 32 位的自由运行计数器。该计数器可以在运行时读取，以对某些事件进行时间测量。例如，当 ISR 向任务发布消息时，时间戳计数器会自动读取并保存为已发布消息的一部分。当接收者收到消息时，时间戳会提供给接收者，通过读取当前时间戳，可以确定消息接收所花费的时间。

### 内置对内核感知调试器的支持

此功能允许内核感知调试器以用户友好的方式检查和显示 µC/OS-III 变量和数据结构，但仅在调试器命中断点时。µC/OS-III 中的内核感知支持不仅提供环境的静态视图，还被 µC/Probe 用于在运行时显示相同信息。

### 对象名称

每个 µC/OS-III 内核对象都可以关联一个名称。这使得很容易识别对象分配给什么。为任务、信号量、互斥量、事件标志组、消息队列、内存分区和定时器分配 ASCII 名称。对象名称可以是任意长度，但必须以 NUL 结尾。





## 1-5 µC/OS、µC/OS-II 和 µC/OS-III 功能对比

表 1-1 展示了 µC/OS 随着年份的演变，对比了各版本中可用的功能。

| 功能 | µC/OS | µC/OS-II | µC/OS-III |
|---|---|---|---|
| 推出年份 | 1992 | 1998 | 2009 |
| 图书 | 是 | 是 | 是 |
| 源代码可用 | 是 | 是 | 是（仅限被许可人） |
| 抢占式多任务 | 是 | 是 | 是 |
| 最大任务数 | 64 | 255 | 无限 |
| 每个优先级的任务数 | 1 | 1 | 无限 |
| 轮询调度 | 否 | 否 | 是 |
| 信号量 | 是 | 是 | 是 |
| 互斥信号量 | 否 | 是 | 是（可嵌套） |
| 事件标志 | 否 | 是 | 是 |
| 消息邮箱 | 是 | 是 | 否（不需要） |
| 消息队列 | 是 | 是 | 是 |
| 固定大小内存管理 | 否 | 是 | 是 |
| 无需信号量即可向任务发送信号 | 否 | 否 | 是 |
| 无需消息队列即可向任务发送消息 | 否 | 否 | 是 |
| 软件定时器 | 否 | 是 | 是 |
| 任务挂起/恢复 | 否 | 是 | 是（可嵌套） |
| 死锁预防 | 是 | 是 | 是 |
| 可扩展性 | 是 | 是 | 是 |
| 代码占用空间 | 3K 到 8K | 6K 到 26K | 6K 到 20K |
| 数据占用空间 | 1K+ | 1K+ | 1K+ |
| 可 ROM 化 | 是 | 是 | 是 |
| 运行时可配置 | 否 | 否 | 是 |
| 编译时可配置 | 是 | 是 | 是 |
| 每个内核对象的 ASCII 名称 | 否 | 是 | 是 |
| 多对象挂起 | 否 | 是 | 是 |
| 任务寄存器 | 否 | 是 | 是 |
| 内置性能测量 | 否 | 有限 | 广泛 |
| 用户定义的钩子函数 | 否 | 是 | 是 |
| 发布时的时间戳 | 否 | 否 | 是 |
| 内置内核感知支持 | 否 | 是 | 是 |
| 汇编语言中的可优化调度器 | 否 | 否 | 是 |
| 任务级别的时钟处理 | 否 | 否 | 是 |
| 源代码可用 | 是 | 是 | 是 |
| 服务数量 | ~20 | ~90 | ~70 |
| MISRA-C:1998 | 否 | 是（除 10 条规则外） | 不适用 |
| MISRA-C:2004 | 否 | 否 | 是（除 7 条规则外） |
| DO178B Level A 和 EUROCAE ED-12B | 否 | 是 | 进行中 |
| 医疗 FDA 上市前通知 (510(k)) 和上市前批准 (PMA) | 否 | 是 | 进行中 |
| 用于交通和核系统的 SIL3/SIL4 IEC | 否 | 是 | 进行中 |
| IEC-61508 | 否 | 是 | 进行中 |

## 1-6 图书组织方式

此书合二为一，包含两部分内容。

第一部分描述了 µC/OS-III，且不绑定到任何特定的 CPU 架构。在此，读者将通过 µC/OS-III 了解实时内核。具体而言，临界区、任务管理、就绪列表、调度、上下文切换、中断管理、等待列表、时间管理、定时器、资源管理、同步、内存管理、如何使用 µC/OS-III 的 API、如何配置 µC/OS-III，以及如何将 µC/OS-III 移植到不同的 CPU 架构，均已涵盖。

第二部分描述了一种流行 CPU 架构的移植。在此，了解这种 CPU 架构以及 µC/OS-III 如何充分发挥 CPU 的性能。提供了示例，可在随本书提供的评估板上实际运行代码。

正如我刚才提到的，本书假设存在一块评估板，允许用户实验实时内核（尤其是 µC/OS-III）这个精彩的世界。本书和评估板配套了一整套工具，这些工具可随附的 CD/DVD 免费获取，也可通过互联网下载。只要这些工具和 µC/OS-III 的使用与评估板配合，且无意将其用于商业项目，则均为免费。换句话说，只要用于教育目的，除了本书、评估板和工具的初始成本外，没有任何额外费用。

本书还附带 Micrium 获奖工具 µC/Probe 的试用版。试用版允许用户监视并修改目标系统中最多五个变量。

## 1-7 µC/PROBE

µC/Probe 是一款基于 Microsoft Windows™ 的应用程序，使用户能够在运行时可视化目标中的变量。具体而言，在目标运行时，可以显示或更改系统中任何变量的值。这些变量可以使用仪表、计量表、条形图、虚拟 LED、数字指示器等图形元素进行显示，还有更多。滑块、开关和按钮可用于更改变量。这一切都无需用户编写一行代码！

µC/Probe 通过众多支持的接口之一（J-Tag、RS-232C、USB、以太网等）与任何目标（8 位、16 位、32 位、64 位，甚至 DSP）进行交互。µC/Probe 可以显示或更改应用程序中的任何变量（只要它们是全局变量），包括 µC/OS-III 的内部变量。

µC/Probe 可与任何能够生成 ELF/DWARF 或 IEEE695 文件的编译器/汇编器/链接器配合使用。这就是用户将下载到评估板或最终目标的完全相同的文件。从该文件中，µC/Probe 能够提取关于变量的符号信息，并确定变量存储在 RAM 或 ROM 的位置。

µC/Probe 还允许用户将显示的数据记录到文件中，以便日后分析收集的数据。µC/Probe 还将 µC/OS-III 内核感知作为内置功能提供。

随书附带的试用版仅限于显示或更改最多五个变量。

µC/Probe 是严肃的嵌入式软件工程师工具箱中应备的工具。在授权 µC/OS-III 时，将包含 µC/Probe 的完整版本。有关更多详细信息，请参见 www.micrium.com。

## 1-8 约定

本书中存在若干约定。

首先，请注意，当引用图中的特定元素时，该元素旁边带有括号中的编号。该元素的描述紧随图片之后，在这种情况下，字母“F”后跟图号，然后是括号中的编号。例如，F3-4(2) 表示此描述引用图 3-4 及其元素 (2)。此约定也适用于清单（以“L”开头）和表格（以“T”开头）。

其次，请注意，章节和清单在合理的位置开始。具体而言，不要惊讶于页面下半部分为空。新章节从新页面开始，清单位于单个页面上，而不是跨两页分割清单。

第三，代码质量是我整个职业生涯中一直大力倡导的事情。在 Micrium，我们以拥有行业内最整洁的代码而自豪。本书中可以看到此类示例。我于 1992 年创建并发布了一套编码标准，该标准发表在最初的 µC/OS 图书中。该标准多年来不断发展，但标准的精神始终得以保持。Micrium 编码标准可从 Micrium 网站 www.micrium.com 下载。

采用的约定之一是，所有函数、变量、宏和 #define 常数均以“OS”（代表操作系统）为前缀，后跟模块的缩写（例如 Sem），然后是函数执行的操作。例如，OSSemPost() 表示该函数属于 OS（µC/OS-III），属于信号量服务的一部分，具体来说，该函数执行 Post（即信号）操作。这使得所有相关函数在参考手册中被归类在一起，并使这些服务直观易用。

请注意，向任务发送信号或消息称为发布（posting），等待信号或消息称为挂起（pending）。换句话说，中断服务例程（ISR）或任务通过使用 OS???Post() 向另一个任务发送信号或消息，其中 ??? 是服务类型：Sem、TaskSem、Flag、Mutex、Q 和 TaskQ。同样，任务可以通过调用 OS???Pend() 来等待信号或消息。

## 1-9 章节内容

图 1-3 显示了本书第一部分的布局和流程。此图应有助于理解章节之间的关系。左侧第一列指示为理解 µC/OS-III 的结构而应按顺序阅读的章节。第二列显示与 µC/OS-III 提供的附加服务相关的章节。第三列涉及有助于将 µC/OS-III 移植到不同 CPU 架构的章节。第四列顶部解释了如何从 µC/OS-III 获得有价值的运行时和编译时统计信息。如果为调试器开发内核感知插件或使用 µC/Probe，这尤其有用。第四列中间包含 µC/OS-III API 和配置手册。在使用 µC/OS-III 设计产品时，请定期参考这些章节。最后，最后一列底部包含各种附录。





![](img/ef2060a572efd7e3a5e73acf821080ba_38_0.png)

图 1-3 µC/OS-III 图书布局

### 第 1 章，简介。
本章。

### 第 2 章，目录和文件。
本章解释构建基于 µC/OS-III 的应用程序所需的目录结构和文件。了解所需的文件、它们应放置的位置、各个模块的功能等。

### 第 3 章，开始使用 µC/OS-III。
在本章中，学习如何正确初始化和启动基于 µC/OS-III 的应用程序。

### 第 4 章，临界区。
本章解释什么是临界区，以及如何保护它们。

### 第 5 章，任务管理。
本章介绍实时内核最重要的方面之一，即多任务环境中的任务管理。

### 第 6 章，就绪列表。
在本章中，学习 µC/OS-III 如何高效地跟踪所有等待在 CPU 上执行的任务。

### 第 7 章，调度。
本章解释 µC/OS-III 使用的调度算法，以及它如何决定下一个运行哪个任务。

### 第 8 章，上下文切换。
本章解释什么是上下文切换，并描述挂起任务执行并恢复高优先级任务执行的过程。

### 第 9 章，中断管理。
以下是 µC/OS-III 如何处理中断，以及可从中断服务例程 (ISR) 获得的服务概述。了解 µC/OS-III 如何支持几乎任何中断控制器。

### 第 10 章，挂起列表（或等待列表）。
无法运行的任务很可能正在阻塞等待特定事件发生。挂起列表（或等待列表）用于跟踪正在等待资源或事件的任务。本章描述 µC/OS-III 如何维护这些列表。

### 第 11 章，时间管理。
在本章中，了解 µC/OS-III 的服务，这些服务允许用户挂起任务直到某个时间过期。使用 µC/OS-III，可以指定延迟任务执行整数个时钟滴答，或直到时钟滴答计数器达到某个值。本章还将展示如何恢复延迟的任务，并描述如何获取时钟滴答计数器的当前值，或在需要时设置此计数器。

### 第 12 章，定时器管理。
µC/OS-III 允许用户定义任意数量的软件定时器。当定时器过期时，可以调用函数来执行某些操作。定时器可以配置为周期性或单次触发。本章还解释定时器管理模块的工作原理。

### 第 13 章，资源管理。
在本章中，了解不同的技术，以便任务共享资源。这些技术各有优劣，将在本章中讨论。本章还解释信号量的内部机制，以及互斥信号量管理。

### 第 14 章，同步。
µC/OS-III 提供两种同步服务：信号量和事件标志，本章将对其进行解释，以及调用此模块提供的特定服务时会发生什么。

### 第 15 章，消息传递。
µC/OS-III 允许任务或 ISR 向任务发送消息。本章描述消息队列管理模块提供的一些服务。

### 第 16 章，对多个对象进行挂起。
在本章中，了解 µC/OS-III 如何允许应用程序同时对多个内核对象（信号量或消息队列）进行挂起（或等待）。此功能使得等待任务在任何一个对象被发布（即 OR 条件）或发生超时时立即准备好运行。

### 第 17 章，内存管理。
以下是如何使用 µC/OS-III 的固定大小内存分区管理器来分配和释放动态内存。

### 第 18 章，移植 µC/OS-III。
本章以通用术语解释如何将 µC/OS-III 移植到任何 CPU 架构。

### 第 19 章，运行时统计。
µC/OS-III 提供关于运行时环境的大量信息，例如上下文切换次数、CPU 使用率（百分比）、按任务计算的堆栈使用量、µC/OS-III RAM 使用量、最大中断禁用时间、最大调度器锁定时间等。

### 附录 A，µC/OS-III API 参考手册。
本附录提供 µC/OS-III 提供的所有用户可用服务的字母顺序参考。

### 附录 B，µC/OS-III 配置手册。
本附录描述如何配置基于 µC/OS-III 的应用程序。OS_CFG.H 配置 µC/OS-III 功能（信号量、队列、事件标志等），而 OS_CFG_APP.H 配置运行时特性（滴答速率、滴答轮大小、空闲任务堆栈大小等）。

### 附录 C，从 µC/OS-II 迁移到 µC/OS-III。
µC/OS-III 源自 µC/OS-II，事实上，大多数 µC/OS-II 移植版本可以轻松转换为 µC/OS-III。但是，大多数 API 已从 µC/OS-II 更改为 µC/OS-III，本附录描述了一些差异。

### 附录 D，MISRA-C:2004 规则和 µC/OS-III。
µC/OS-III 遵循大部分 MISRA-C:2004 规则，但有 7 条规则除外。

### 附录 E，参考文献。

### 附录 F，µC/OS-III 许可。

## 1-10 许可

本书包含以可链接目标形式预编译的 µC/OS-III、一个评估板以及工具（编译器/汇编器/链接器/调试器）。只要 µC/OS-III 仅与随本书附带的评估板一起使用，即可免费使用。在商业项目中使用此代码且意图盈利时，需要购买许可。只要用于教育目的，用户无需支付书籍、评估板和工具价格以外的任何费用。

如果您打算在商业产品中使用 µC/OS-III 且意图盈利，则需要为 µC/OS-III 获取许可。在决定将 µC/OS-III 用于设计时（而非准备投产时）需要购买此许可。

如果您不确定是否需要为您的应用程序获取许可，请联系 Micrium 并与销售代表讨论您的用途。

## 1-11 联系 Micrium

如果您有关于 µC/OS-III 的任何许可问题，请随时联系 Micrium。

Micrium
11290 Weston Road, Suite 306
Weston, FL 33326
USA

Phone: +1 954 217 2036
Fax: +1 954 217 2037

E-mail: Licensing@Micrium.com
Web: www.Micrium.com

# 目录和文件

一旦确切了解构成基于 µC/OS-III 的应用程序所需的源文件，µC/OS-III 就相当易于使用。本章将讨论 µC/OS-III 可用的模块以及所有内容如何组合在一起。

图 2-1 显示了 µC/OS-III 架构及其与硬件的关系。当然，除了定时器和中断控制器外，硬件很可能还包含其他设备，例如通用异步收发传输器 (UART)、模数转换器 (ADC)、以太网控制器等。

本章假设在基于 Windows® 的平台上进行开发，并引用典型的 Windows 类型目录结构（也称为文件夹）。但是，由于 µC/OS-III 提供源代码形式，也可以在 Unix、Linux 或其他开发平台上使用。

文件名以大写显示以使其“突出”。但是，文件名实际上是小写。

| 类别 | 子类别 | 文件 | 数量 |
|------|--------|------|------|
| µC/OS-III 配置 | | OS_CFG.H<br>OS_CFG_APP.H | (8) |
| 应用程序代码 | | APP.C<br>APP.H | (1) |
| µC/OS-III | CPU 独立 | OS_CFG_APP.C<br>OS_TYPE.H<br>OS_CORE.C<br>OS_DBG.C<br>OS_FLAG.C<br>OS_MEM.C<br>OS_MUTEX.C<br>OS_PEND_MULTI.C<br>OS_PRIO.C<br>OS_Q.C<br>OS_SEM.C<br>OS_STAT.C<br>OS_TASK.C<br>OS_TIME.C<br>OS_TMR.C<br>OS.H<br>OS_VAR.C | (4) |
| µC/LIB | 库 | LIB_ASCII.C<br>LIB_ASCII.H<br>LIB_DEF.H<br>LIB_MATH.C<br>LIB_MEM.ASM<br>LIB_MEM.H<br>LIB_MEM.C<br>LIB_STR.C<br>LIB_STR.H | (7) |
| µC/OS-III | CPU 特定 | OS_CPU.H<br>OS_CPU_A.ASM<br>OS_CPU_C.C | (5) |
| µC/CPU | CPU 特定 | CPU.H<br>CPU_A.ASM<br>CPU_CORE.C | (6) |
| BSP | 板级支持包 | BSP.C<br>BSP.H | (3) |
| CPU | | *.C<br>*.H | (2) |

软件/固件

硬件

CPU

定时器

中断控制器

图 2-1 µC/OS-III 架构





- F2-1(1) 应用程序代码由项目或产品文件组成。为方便起见，这些文件简称为 `APP.C` 和 `APP.H`，但应用程序可以包含任意数量的文件，且不必命名为 `APP.*`。通常在应用程序代码中可以找到 `main()`。

- F2-1(2) 半导体制造商通常以源代码形式提供库函数，用于访问其 CPU 或 MCU 上的外设。这些库非常有用，通常能节省宝贵时间。由于这些文件没有命名规范，假设为 `*.C` 和 `*.H`。

- F2-1(3) 板级支持包（BSP）是通常编写用于与目标板上外设进行接口的代码。例如，此类代码可以打开和关闭发光二极管（LED）、打开和关闭继电器，或读取开关、温度传感器等代码。

- F2-1(4) 这是 µC/OS-III 处理器无关代码。该代码使用高度可移植的 ANSI C 编写，仅提供给 µC/OS-III 许可证持有者。

- F2-1(5) 这是针对特定 CPU 架构调整的 µC/OS-III 代码，称为移植。µC/OS-III 源于 µC/OS-II，并得益于能够使用 µC/OS-II 可用的约 45 个移植中的大部分。然而，µC/OS-II 移植需要进行小更改才能与 µC/OS-III 配合使用。这些更改在第 619 页的附录 C“从 µC/OS-II 迁移到 µC/OS-III”中有所描述。

- F2-1(6) 在 Micrium，我们喜欢封装 CPU 功能。这些文件定义了禁用和启用中断的函数、`CPU_???` 数据类型以独立于所使用的 CPU 和编译器，以及更多函数。

- F2-1(7) µC/LIB 是一系列源文件，提供内存复制、字符串和 ASCII 相关函数等常用功能。其中一些偶尔用于替换编译器提供的 `stdlib` 函数。提供这些文件是为了确保它们在应用程序之间以及尤其是在编译器之间完全可移植。µC/OS-III 不使用这些文件，但 µC/CPU 使用。

- F2-1(8) µC/OS-III 配置文件定义要包含在应用程序中的 µC/OS-III 功能（`OS_CFG.H`），并指定 µC/OS-III 期望的某些变量和数据结构的大小（`OS_CFG_APP.H`），例如空闲任务堆栈大小、时钟频率、消息池大小等。

## 2-1 应用程序代码

当 Micrium 提供示例项目时，它们放置在下面所示的目录结构中。当然，可以使用适合特定项目/产品的目录结构。

```
\Micrium
    \Software
        \EvalBoards
            \<manufacturer>
                \<board_name>
                    \<compiler>
                        \<project name>
                            \*.*
```

### \Micrium

这是我们放置 Micrium 提供的所有软件组件和项目的位置。该目录通常从计算机的根目录开始。

### \Software

此子目录包含所有软件组件和项目。

### \EvalBoards

此子目录包含与 Micrium 支持的评估板相关的所有项目。

### \<manufacturer>

这是评估板制造商的名称。“<”和“>”不是实际名称的一部分。

### \<board_name>

这是评估板的名称。Micrium 的板子通常称为 µC-Eval-xxxx，其中“xxxx”表示板上使用的 CPU 或 MCU。“<”和“>”不是实际名称的一部分。

### \<compiler>

这是用于构建评估板代码的编译器或编译器制造商的名称。“<”和“>”不是实际名称的一部分。

```
\<project name\>
```

将要演示的项目名称。例如，一个简单的 µC/OS-III 项目可能具有项目名称“OS-Ex1”。“-Ex1”表示仅包含 µC/OS-III 的项目。项目名称 OS-Probe-Ex1 包含 µC/OS-III 和 µC/Probe。

```
*.*
```

这些是项目源文件。主文件可选地命名为 APP*.*。此目录还包含配置文件 OS_CFG.H、OS_CFG_APP.H 和其他所需源文件。

## 2-2 CPU

下面显示了可以找到半导体制造商外设接口源文件的目录。可以使用适合项目/产品的任何目录结构。

```
\Micrium
\Software
\CPU
\<manufacturer>
\<architecture>
*.*
```

### \Micrium

Micrium 提供的所有软件组件和项目的位置。

### \Software

此子目录包含所有软件组件和项目。

### \CPU

此子目录始终称为 CPU。

### \<manufacturer>

提供外设库的半导体制造商的名称。

### \<architecture>

特定库的名称，通常与 CPU 名称或架构相关联。

```
*.*
```

表示库源文件。半导体制造商命名这些文件。

## 2-3 板级支持包（BSP）

板级支持包（BSP）通常与评估板或目标板一起提供，因为它特定于该板。事实上，编写良好时，BSP 应该用于多个项目。

```
\Micrium
\Software
\EvalBoards
\<manufacturer>
\<board name>
\<compiler>
\BSP
\*.*
```

### \Micrium

包含 Micrium 提供的所有软件组件和项目。

### \Software

此子目录包含所有软件组件和项目。

### \EvalBoards

此子目录包含与评估板相关的所有项目。

### \<manufacturer>

评估板制造商的名称。“<”和“>”不是实际名称的一部分。

### \<board name>

评估板的名称。Micrium 的板子通常称为 µC-Eval-xxxx，其中“xxxx”是评估板上使用的 CPU 或 MCU 的名称。“<”和“>”不是实际名称的一部分。

### \<compiler>

用于构建评估板代码的编译器或编译器制造商的名称。“<”和“>”不是实际名称的一部分。

### \BSP

此目录始终称为 BSP。

### \*.*

BSP 的源文件。通常所有文件名都以 BSP 开头。因此，在此目录中找到 BSP.C 和 BSP.H 是正常的。BSP 代码应包含 LED 控制函数、定时器初始化、以太网控制器接口等函数。

## 2-4 µC/OS-III，CPU 无关源代码

这些目录中的文件仅提供给 µC/OS-III 许可证持有者（参见第 665 页的附录 F“许可政策”）。

```
\Micrium
\Software
\uCOS-III
\Cfg\Template
\OS_APP_HOOKS.C
\OS_CFG.H
\OS_CFG_APP.H
\Source
\OS_CFG_APP.C
\OS_CORE.C
\OS_DBG.C
\OS_FLAG.C
\OS_INT.C
\OS_MEM.C
\OS_MSG.C
\OS_MUTEX.C
\OS_PEND_MULTI.C
\OS_PRIO.C
\OS_Q.C
\OS_SEM.C
\OS_STAT.C
\OS_TASK.C
\OS_TICK.C
\OS_TIME.C
\OS_TMR.C
\OS_VAR
\OS_H
\OS_TYPE.H
```

### \Micrium

包含 Micrium 提供的所有软件组件和项目。

### \Software

此子目录包含所有软件组件和项目。

### \uCOS-III

这是 µC/OS-III 的主目录。

### \Cfg\Template

此目录包含要复制到项目目录的配置文件示例。然后将根据应用程序的需求修改这些文件。

OS_APP_HOOKS.C 演示了如何编写由 µC/OS-III 调用的钩子函数。具体来说，此文件包含八个空函数。

OS_CFG.H 指定应用程序可用的 µC/OS-III 功能。该文件通常复制到应用程序目录中，并根据所需的 µC/OS-III 功能进行编辑。如果 µC/OS-III 以可链接目标代码格式提供，将提供此文件以指示目标文件中可用的功能。参见第 599 页的附录 B“µC/OS-III 配置手册”。

OS_CFG_APP.H 是一个配置文件，要复制到应用程序目录中并根据应用程序要求进行编辑。此文件使用户能够确定空闲任务堆栈大小、时钟频率、消息池中可用的消息数量等。参见第 599 页的附录 B“µC/OS-III 配置手册”。

### \Source

包含 µC/OS-III CPU 无关源代码的目录。此目录中的所有文件都应包含在构建中（假设您有源代码）。不需要的功能将根据 OS_CFG.H 和 OS_CFG_APP.H 中 #define 常量的值被编译掉。





**OS_CFG_APP.C** 根据 **OS_CFG_APP.H** 中的值声明变量和数组。

**OS_CORE.C** 包含 µC/OS-III 的核心功能，例如 **OSInit()** 用于初始化 µC/OS-III，**OSSched()** 用于任务级调度器，**OSIntEnter()** 用于中断级调度器，pend 列表（或等待列表）管理（参见第 10 章，“Pend 列表（或等待列表）”，第 185 页），就绪列表管理（参见第 6 章，“就绪列表”，第 131 页），等等。

**OS_DBG.C** 包含内核感知调试器或 µC/Probe 使用的常量变量声明。

**OS_FLAG.C** 包含事件标志管理的代码。有关事件标志的详细信息，请参见第 14 章，“同步”，第 259 页。

**OS_INT.C** 包含中断处理程序任务的代码，当 **OS_CFG_ISR_POST_DEFERRED_EN**（参见 **OS_CFG.H**）设置为 1 时使用。有关中断处理程序任务的详细信息，请参见第 9 章，“中断管理”，第 165 页。

**OS_MEM.C** 包含 µC/OS-III 固定大小内存管理器的代码，请参见第 17 章，“内存管理”，第 331 页。

**OS_MSG.C** 包含处理消息的代码。µC/OS-III 提供消息队列和任务特定消息队列。**OS_MSG.C** 为这两项服务提供通用代码。有关详细信息，请参见第 15 章，“消息传递”，第 297 页。

**OS_MUTEX.C** 包含管理互斥信号量的代码，请参见第 13 章，“资源管理”，第 217 页。

**OS_PEND_MULTI.C** 包含允许代码在多个信号量或消息队列上 pend 的代码。这在第 16 章，“对多个对象进行 Pend”，第 321 页中有描述。

**OS_PRIO.C** 包含管理位图表的代码，用于跟踪哪些任务准备运行，请参见第 6 章，“就绪列表”，第 131 页。如果所使用的 CPU 提供位设置、清除和测试指令以及计数前导零指令，则可以用汇编语言等效文件替换此文件以提高性能。

OS_Q.C 包含管理消息队列的代码。请参见第 15 章，“消息传递”，第 297 页。

OS_SEM.C 包含管理用于资源管理和/或同步的信号量的代码。请参见第 13 章，“资源管理”，第 217 页和第 14 章，“同步”，第 259 页。

OS_STAT.C 包含统计任务的代码，用于计算全局 CPU 使用率和每个任务的 CPU 使用率。请参见第 5 章，“任务管理”，第 83 页。

OS_TASK.C 包含使用 OSTaskCreate()、OSTaskDel()、OSTaskChangePrio() 等管理任务的代码。请参见第 5 章，“任务管理”，第 83 页。

OS_TICK.C 包含管理已自行延迟或在带超时的内核对象上 pend 的任务的代码。请参见第 5 章，“任务管理”，第 83 页。

OS_TIME.C 包含允许任务延迟自身直到某个时间到期的代码。请参见第 11 章，“时间管理”，第 191 页。

OS_TMR.C 包含管理软件定时器的代码。请参见第 12 章，“定时器管理”，第 201 页。

OS_VAR.C 包含 µC/OS-III 全局变量。这些变量由 µC/OS-III 管理，不应由应用程序代码访问。

OS.H 包含主 µC/OS-III 头文件，声明常量、宏、µC/OS-III 全局变量（仅供 µC/OS-III 使用）、函数原型等。

OS_TYPE.H 包含 µC/OS-III 数据类型的声明，这些数据类型可由为更好地利用 CPU 架构而设计的移植进行更改。在这种情况下，该文件通常会被复制到移植目录并进行修改。以可链接对象库格式提供的 µC/OS-III 提供此文件，以便用户知道每个数据类型映射到什么。请参见附录 B，“µC/OS-III 配置手册”，第 599 页。

## 2-5 µC/OS-III，CPU 特定源代码

µC/OS-III 移植开发人员提供这些文件。另请参见第 18 章，“移植 µC/OS-III”，第 343 页。

```
\Micrium
    \Software
        \uCOS-III
            \Ports
                \<architecture>
                    \<compiler>
                        \OS_CPU.H
                        \OS_CPU_A.ASM
                        \OS_CPU.C
```

- **\Micrium** 包含 Micrium 提供的所有软件组件和项目。
- **\Software** 此子目录包含所有软件组件和项目。
- **\uCOS-III** 主 µC/OS-III 目录。
- **\Ports** 将要使用的 CPU 架构的移植文件位置。
- **\<architecture>** 这是 µC/OS-III 移植到的 CPU 架构的名称。“<” 和 “>” 不是实际名称的一部分。
- **\<compiler>** 用于为移植构建代码的编译器或编译器制造商的名称。“<” 和 “>” 不是实际名称的一部分。

此目录中的文件包含 µC/OS-III 移植，有关这些文件内容的详细信息，请参见第 18 章，“移植 µC/OS-III”，第 343 页。

OS_CPU.H 包含 OS_TASK_SW() 的宏声明，以及至少以下函数的函数原型：OSCtxSw()、OSIntCtxSw() 和 OSStartHighRdy()。

OS_CPU_A.ASM 包含用于实现至少以下函数的汇编语言函数：OSCtxSw()、OSIntCtxSw() 和 OSStartHighRdy()。

OS_CPU.C 包含移植特定钩子函数的 C 代码，以及在创建任务时初始化任务堆栈帧的代码。

## 2-6 µC/CPU，CPU 特定源代码

µC/CPU 由封装常见 CPU 特定功能以及 CPU 和编译器特定数据类型的文件组成。请参见第 18 章，“移植 µC/OS-III”，第 343 页。

```
\Micrium
\Software
\uC-CPU
\CPU_CORE.C
\CPU_CORE.H
\CPU_DEF.H
\cfg\Template
\CPU_CFG.H
\<architecture>
\<compiler>
\CPU.H
\CPU_A.ASM
\CPU_C.C
```

- **\Micrium** 包含 Micrium 提供的所有软件组件和项目。
- **\Software** 此子目录包含所有软件组件和项目。

### \uC-CPU

这是主 µC/CPU 目录。

**CPU_CORE.C** 包含所有 CPU 架构通用的 C 代码。具体而言，此文件包含用于测量 CPU_CRITICAL_ENTER() 和 CPU_CRITICAL_EXIT() 宏的中断禁用时间的函数、一个模拟计数前导零指令的函数以及一些其他函数。

**CPU_CORE.H** 包含 CPU_CORE.C 中提供的函数的函数原型，以及模块用于测量中断禁用时间的变量分配。

**CPU_DEF.H** 包含 µC/CPU 模块使用的各种 #define 常量。

### \Cfg\Template

此目录包含一个配置模板文件 (CPU_CFG.H)，必须将其复制到应用程序目录以根据应用程序要求配置 µC/CPU 模块。

**CPU_CFG.H** 确定是否启用中断禁用时间测量、CPU 是否在汇编语言中实现计数前导零指令或是否将在 C 中模拟它，等等。

### <architecture>

µC/CPU 移植到的 CPU 架构的名称。“<” 和 “>” 不是实际名称的一部分。

### <compiler>

用于为 µC/CPU 移植构建代码的编译器或编译器制造商的名称。“<” 和 “>” 不是实际名称的一部分。

此目录中的文件包含 µC/CPU 移植，有关这些文件内容的详细信息，请参见第 18 章，“移植 µC/OS-III”，第 343 页。

**CPU.H** 包含类型定义，用于使 µC/OS-III 和其他模块独立于 CPU 和编译器字长。具体而言，可以找到 CPU_INT16U、CPU_INT32U、CPU_FP32 以及许多其他数据类型的声明。此文件还指定 CPU 是大端还是小端机器，定义 µC/OS-III 使用的 CPU_STK 数据类型，定义宏 OS_CRITICAL_ENTER() 和 OS_CRITICAL_EXIT()，并包含特定于 CPU 架构的函数的函数原型，等等。

CPU_A.ASM 包含用于实现禁用和启用 CPU 中断、计数前导零（如果 CPU 支持该指令）以及其他只能用汇编语言编写的 CPU 特定函数的汇编语言函数。此文件还可能包含启用缓存、设置 MPU 和 MMU 等代码。此文件中提供的函数可从 C 访问。

CPU_C.C 包含基于特定 CPU 架构但为可移植性而用 C 编写的函数的 C 代码。一般来说，如果一个函数可以用 C 编写，则应该用 C 编写，除非用汇编语言编写可以带来显著的性能优势。

## 2-7 µC/LIB，可移植库函数

µC/LIB 由旨在高度可移植且不绑定到任何特定编译器的库函数组成。这有助于 Micrium 产品的第三方认证。µC/OS-III 不使用任何 µC/LIB 函数，但是 µC/CPU 假设存在 LIB_DEF.H 以用于 DEF_YES、DEF_NO、DEF_TRUE、DEF_FALSE、DEF_ON、DEF_OFF 等定义。

```
\Micrium
\Software
\uC-LIB
\LIB_ASCII.C
\LIB_ASCII.H
\LIB_DEF.H
\LIB_MATH.C
\LIB_MATH.H
\LIB_MEM.C
\LIB_MEM.H
\LIB_STR.C
\LIB_STR.H
\Cfg\Template
\LIB_CFG.H
\Ports
\<architecture>
\<compiler>
\LIB_MEM_A.ASM
```



### \Micrium
包含 Micrium 提供的所有软件组件和项目。

### \Software
此子目录包含所有软件组件和项目。

### \uC-LIB
这是 uC/LIB 的主目录。

### \Cfg\Template
此目录包含一个配置模板文件（LIB_CFG.H），需要将其复制到应用程序目录，以根据应用程序要求配置 uC/LIB 模块。

LIB_CFG.H 决定是否启用汇编语言优化（假设处理器有汇编语言文件，即 LIB_MEM_A.ASM）以及一些其他 #define。

## 2-8 摘要

以下是基于 uC/OS-III 的项目中涉及的所有目录和文件的摘要。最右侧的 "<Cfg>" 表示这些文件通常会被复制到应用程序（即项目）目录，并根据项目要求进行编辑。

- \Micrium
- \Software
  - \EvalBoards
    - \<manufacturer>
      - \<board name>
        - \<compiler>
          - \<project name>
            - \APP.C
            - \APP.H
            - \other
- \CPU
  - \<manufacturer>
    - \<architecture>
      - \*.*

```
\uCOS-III
\Cfg\Template
    \OS_APP_HOOKS.C
    \OS_CFG.H         <-Cfg
    \OS_CFG_APP.H     <-Cfg
\Source
    \OS_CFG_APP.C
    \OS_CORE.C
    \OS_DBG.C
    \OS_FLAG.C
    \OS_INT.C
    \OS_MEM.C
    \OS_MSG.C
    \OS_MUTEX.C
    \OS_PEND_MULTI.C
    \OS_PRIO.C
    \OS_Q.C
    \OS_SEM.C
    \OS_STAT.C
    \OS_TASK.C
    \OS_TICK.C
    \OS_TIME.C
    \OS_TMR.C
    \OS_VAR.C
    \OS.H
    \OS_TYPE.H        <-Cfg
\Ports
    <\architecture>
        <\compiler>
            \OS_CPU.H
            \OS_CPU_A.ASM
            \OS_CPU.C
\uC-CPU
    \CPU_CORE.C
    \CPU_CORE.H
    \CPU_DEF.H
\Cfg\Template
    \CPU_CFG.H        <-Cfg
\architecture
\compiler
    \CPU.H
    \CPU_A.ASM
    \CPU_C.C
\uC-LIB
\LIB_ASCII.C
\LIB_ASCII.H
\LIB_DEF.H
\LIB_MATH.C
\LIB_MATH.H
\LIB_MEM.C
\LIB_MEM.H
\LIB_MEM.H
\LIB_STR.C
\LIB_STR.H
\Cfg\Template
    \LIB_CFG.H        <-Cfg
\Ports
\architecture
\compiler
    \LIB_MEM_A.ASM
```

# 使用 µC/OS-III 入门

µC/OS-III 以一组执行特定操作的函数形式为应用程序代码提供服务。µC/OS-III 提供用于管理任务、信号量、消息队列、互斥信号量等的服务。就应用程序而言，它调用 µC/OS-III 函数，就像调用任何其他函数一样。换句话说，应用程序现在可以访问一个包含约 70 个新函数的库。

在本章中，读者将体会到开始使用 µC/OS-III 是多么容易。有关本章中介绍的几种 µC/OS-III 服务的完整描述，请参阅第 383 页的附录 A，“µC/OS-III API 参考”。

假设项目设置（文件和目录）如上一章所述，并且正在使用的目标处理器存在 C 编译器。但是，本章不对所使用的工具或处理器做任何假设。

## 3-1 单任务应用程序

清单 3-1 显示了名为 APP.C 的简单应用程序文件的上半部分。

```
/*
 *********************************************************************************************************
 *                                                INCLUDE FILES
 *********************************************************************************************************
 */

/*
#include <app_cfg.h>                                        (1)
#include <bsp.h>
#include <os.h>
*/

/*
 *********************************************************************************************************
 *                                               LOCAL GLOBAL VARIABLES
 *********************************************************************************************************
 */
/*
static  OS_TCB      AppTaskStartTCB;                        (2)
static  CPU_STK     AppTaskStartStk[APP_TASK_START_STK_SIZE]; (3)
*/

/*
 *********************************************************************************************************
 *                                               FUNCTION PROTOTYPES
 *********************************************************************************************************
 */
/*
static  void  AppTaskStart (void *p_arg);                   (4)
```

清单 3-1 APP.C（第 1 部分）

L3-1(1) 与任何 C 程序一样，包含构建应用程序所需的头文件。

APP_CFG.H 是一个用于配置应用程序的头文件。在我们的示例中，APP_CFG.H 包含用于建立任务优先级、堆栈大小和其他应用程序特定内容的 #define 常量。

BSP.H 是板级支持包（BSP）的头文件，它定义了 #define 和函数原型，例如 BSP_Init()、BSP_LED_On()、OS_TS_GET() 等。

OS.H 是 µC/OS-III 的主头文件，包含以下头文件：

- OS_CFG.H
- CPU.H
- CPU_CFG.H
- CPU_CORE.H
- OS_TYPE.H
- OS_CPU.H

L3-1(2) 我们将创建一个应用程序任务，并有必要为此任务分配任务控制块（OS_TCB）。

L3-1(3) 每个创建的任务都需要自己的堆栈。必须使用 CPU_STK 数据类型声明堆栈。堆栈可以像这里所示那样静态分配，也可以使用 malloc() 从堆中动态分配。不需要释放堆栈空间，因为任务永远不应该停止，并且堆栈将始终被使用。

L3-1(4) 这是我们将创建的任务的函数原型。

大多数 C 应用程序从 main() 开始，如清单 3-2 所示。

```
```c
void main (void)
{
    OS_ERR  err;

    BSP_IntDisAll();                                                (1)

    OSInit(&err);                                                 (2)
    if (err == OS_ERR_NONE) {                                     (3)
        /* Something didn't get initialized correctly ... */
        /* ... check OS.h for the meaning of the error code, see OS_ERR_xxx */
    }

    OSTaskCreate((OS_TCB     *)&App_TaskStartTCB,                 (4)
                 (CPU_CHAR   *)"App Task Start",
                 (OS_TASK_PTR )AppTaskStart,
                 (void       *)0,
                 (OS_PRIO     )APP_TASK_START_PRIO,                (5)
                 (CPU_STK     *)&App_TaskStartStk[0],              (6)
                 (CPU_STK_SIZE )APP_TASK_START_STK_SIZE / 10,      (7)
                 (CPU_STK_SIZE )APP_TASK_START_STK_SIZE,           (8)
                 (OS_MSG_QTY   )0,
                 (OS_TICK      )0,
                 (void       *)0,
                 (OS_OPT      )(OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR), (9)
                 (OS_ERR     *)&err);                             (10)
    if (err == OS_ERR_NONE) {                                     (11)
        /* The task didn't get created. Lookup the value of the error code ... */
        /* ... in OS.h for the meaning of the error */
    }

    OSStart(&err);                                                (12)
    if (err == OS_ERR_NONE) {                                     (13)
        /* Your code is NEVER supposed to come back to this point. */
    }
}
```
```

清单 3-2 APP.C（第 2 部分）

L3-2(1) 通过调用禁用所有中断的 BSP 函数来启动 `main()`。在大多数处理器上，启动时中断被禁用，直到应用程序代码显式启用它们。但是，在启动期间关闭所有外设中断更安全。

L3-2(2) 调用 `OSInit()`，它负责初始化 µC/OS-III。`OSInit()` 初始化内部变量和数据结构，还会创建两个（2）到五个（5）个内部任务。至少，µC/OS-III 会创建空闲任务（`OS_IdleTask()`），当没有其他任务准备好运行时执行。µC/OS-III 还会创建时钟任务，负责跟踪时间。根据 #define 常量的值，μC/OS-III 将创建统计任务（OS_StatTask()）、定时器任务（OS_TmrTask()）和中断处理程序队列管理任务（OS_IntQTask()）。这些将在第 5 章“任务管理”（第 83 页）中讨论。

μC/OS-III 的大多数函数通过指向 OS_ERR 变量的指针返回错误代码，在此情况下为 err。如果 OSInit() 成功，err 将被设置为 OS_ERR_NONE。如果 OSInit() 在初始化过程中遇到问题，它将在检测到问题后立即返回并相应地设置 err。如果发生这种情况，请在 OS.H 中查找错误代码值。具体来说，所有错误代码都以 OS_ERR_ 开头。

重要的是，OSInit() 必须在任何其他 μC/OS-III 函数之前调用。

L3-2(3) 通过调用 OSTaskCreate() 创建任务。OSTaskCreate() 需要 13 个参数。第一个参数是为此任务声明的 OS_TCB 的地址。第 5 章“任务管理”（第 85 页）提供了有关任务的更多信息。

L3-2(4) OSTaskCreate() 允许为每个任务分配一个名称。μC/OS-III 将任务名称的指针存储在任务的 OS_TCB 内部。用于名称的 ASCII 字符数量没有限制。

L3-2(5) 第三个参数是任务代码的地址。典型的 μC/OS-III 任务实现为无限循环，如下所示：

```
void MyTask (void *p_arg)
{
   /* Do something with "p_arg". */
   while (1) {                                          /* Task body */
   }
}
```

任务在首次启动时接收一个参数。就任务而言，它看起来像任何其他可以由代码调用的 C 函数。但是，代码不得调用 MyTask()。调用实际上是通过 μC/OS-III 执行的。





- 13-2(6) OSTaskCreate() 的第四个参数是任务首次开始时接收的实际参数。换句话说，就是 MyTask() 的 'p_arg'。在示例中传递了一个 NULL 指针，因此 AppTaskStart() 的 'p_arg' 将是一个 NULL 指针。

传递给任务的参数实际上可以是任何指针。例如，用户可以传递指向包含任务参数的数据结构的指针。

- 13-2(7) OSTaskCreate() 的下一个参数是任务的优先级。优先级确定了该任务相对于应用程序中其他任务的相对重要性。较低的优先级数字表示较高的优先级（或更重要的任务）。将任务的优先级设置为 1 到 OS_CFG_PRIO_MAX-2 之间的任何值（包含两端）。避免使用优先级 #0 和优先级 OS_CFG_PRIO_MAX-1，因为这些已保留给 µC/OS-III。OS_CFG_PRIO_MAX 是一个编译时配置常量，在 OS_CFG.H 中声明。

- 13-2(8) OSTaskCreate() 的第六个参数是分配给该任务的堆栈的基地址。基地址始终是堆栈的最低内存位置。

- 13-2(9) 下一个参数指定任务堆栈中“水位线”的位置，可用于确定任务允许的堆栈增长。有关使用此功能的更多详细信息，请参见第 83 页的第 5 章“任务管理”。在上述代码中，该值表示堆栈为空之前的堆栈空间大小（以 CPU_STK 元素为单位）。换句话说，在示例中，当剩余 10% 的堆栈时，达到限制。

- 13-2(10) OSTaskCreate() 的第八个参数指定任务堆栈的大小，以 CPU_STK 元素的数量（而非字节）为单位。例如，如果为任务分配 1 Kbyte 的堆栈空间，且 CPU_STK 是一个 32 位字，则传递 256。

- 13-2(11) 接下来的三个参数被跳过，因为它们与当前讨论无关。OSTaskCreate() 的下一个参数指定选项。在此示例中，我们指定了将在运行时检查堆栈（假设在 OS_CFG.H 中启用了静态任务），并且在创建任务时将清除堆栈的内容。

- 13-2(12) `OSTaskCreate()` 的最后一个参数是指向将接收错误代码的变量的指针。如果 `OSTaskCreate()` 成功，错误代码将是 `OS_ERR_NONE`，否则，请在 `OS.H` 中查找错误代码的值（参见 `OS_ERR_xxx`）以确定调用中的问题。

- 13-2(13) `main()` 的最后一步是调用 `OSStart()`，它启动多任务过程。具体来说，µC/OS-III 将在调用 `OSStart()` 之前选择创建的最高优先级任务。如果在 `OS_CFG.H`（通过 `OS_CFG_ISR_POST_DEFERRED_EN` 常量）中启用了该任务，则最高优先级任务始终是 `OS_IntQTask()`。如果是这种情况，`OS_IntQTask()` 将执行一些自身的初始化，然后 µC/OS-III 将切换到创建的下一个最重要的任务。

有几个重要点值得注意。首先，在调用 `OSStart()` 之前可以创建任意数量的任务。但是，建议仅创建一个任务，如示例所示，因为拥有单个应用程序任务允许 µC/OS-III 确定 CPU 的速度，以便在运行时确定 CPU 使用率的百分比。另外，如果应用程序需要其他内核对象，如信号量和消息队列，则建议在调用 `OSStart()` 之前创建这些对象。最后，请注意中断未启用。这将通过检查 `AppTaskStart()` 的内容来在下一节讨论，如清单 3-3 所示。

```c
static void AppTaskStart (void *p_arg)
{
    OS_ERR err;

    p_arg = p_arg;
    BSP_Init();
    CPU_Init();
    BSP_CfgTick();
    BSP_LED_Off(0);
    while (1) {
        BSP_LED_Toggle(0);
        OSTimeDlyHMSM((CPU_INT16U) 0,
                      (CPU_INT16U) 0,
                      (CPU_INT16U) 0,
                      (CPU_INT32U)100,
                      (OS_OPT )OS_OPT_TIME_HMSM_STRICT,
                      (OS_ERR *)&err);
        /* Check for err. */
    }
}
```

Listing 3-3 APP_C (3rd Part)

- **L3-3(1)** 如前所述，任务看起来就像任何其他 C 函数。参数 'p_arg' 由 OSTaskCreate() 传递给 AppTaskStart()，如前一节清单描述中所讨论。

- **L3-3(2)** BSP_Init() 是一个板级支持包（BSP）函数，负责初始化评估板或目标板上的硬件。评估板可能具有需要配置的通用输入输出（GPIO）线、继电器、传感器等。此函数位于名为 BSP.C 的文件中。

- **L3-3(3)** CPU_Init() 初始化 µC/CPU 服务。µC/CPU 提供用于测量中断延迟、接收时间戳的服务，并且如果所使用的处理器没有该指令，还提供计数前导零指令的仿真等更多功能。

- **L3-3(4)** BSP_CfgTick() 设置 µC/OS-III 时钟中断。为此，该函数需要初始化一个硬件定时器，以 OSCfg_TickRate_Hz 的速率中断 CPU，该值在 OS_CFG_APP.H 中定义（参见 OS_CFG_TICK_RATE_HZ）。

- L3-3(5) BSP_LED_Off() 是一个函数，将关闭所有 LED，因为该函数的编写方式是零参数表示所有 LED。

- L3-3(6) 大多数 µC/OS-III 任务都需要编写为无限循环。

- L3-3(7) 此 BSP 函数切换指定 LED 的状态。同样，零表示评估板上的所有 LED 应该被切换。只需将零更改为 1，这将导致 LED #1 切换。到底哪个 LED 是 LED #1？这取决于 BSP 开发人员。具体来说，通过 BSP_LED_On()、BSP_LED_Off() 和 BSP_LED_Toggle() 等函数封装对 LED 的访问。此外，我们更喜欢为 LED 分配逻辑值（1、2、3 等），而不是指定每个端口上的哪个端口和哪个位。

- L3-3(8) 最后，应用程序中的每个任务都必须调用 µC/OS-III 函数之一，该函数将导致任务“等待事件”。任务可以等待时间到期（通过调用 OSTimeDly() 或 OSTimeDlyHMSM()），或等待来自中断服务例程（ISR）或另一个任务的信号或消息。第 191 页的第 11 章“时间管理”提供了关于时间延迟的更多信息。

## 3-2 带内核对象的多任务应用程序

清单 3-4 到清单 3-8 的代码显示了一个更完整的示例，包含三个任务：互斥、信号量和消息队列。

```c
/*

************************************************************
*
* INCLUDE FILES
*
************************************************************/
/*#include <app_cfg.h>
#include <bsp.h>
#include <os.h>
/*

************************************************************
*
* LOCAL GLOBAL VARIABLES
*
************************************************************/
/*

static OS_TCB AppTaskStartTCB; (1)
static OS_TCB AppTask1TCB;
static OS_TCB AppTask2TCB;
static OS_MUTEX AppMutex; (2)
static OS_Q AppQ; (3)
static CPU_STK AppTaskStartStk[APP_TASK_START_STK_SIZE]; (4)
static CPU_STK AppTask1Stk[128];
static CPU_STK AppTask2Stk[128];
/*

************************************************************
*
* FUNCTION PROTOTYPES
*
************************************************************/
/*

static void AppTaskStart (void *p_arg); (5)
static void AppTask1 (void *p_arg);
static void AppTask2 (void *p_arg);
```

Listing 3-4 APPC (1st Part)

- L3-4(1) 为每个任务的 OS_TCB 分配存储空间。

- L3-4(2) 互斥信号量（又称互斥量）是一种内核对象（一种数据结构），用于保护共享资源不被多个任务访问。想要访问共享资源的任务必须在获取互斥量后才能继续。资源的所有者在完成对资源的访问后释放互斥量。此过程在此示例中演示。

- L3-4(3) 消息队列是一种内核对象，中断服务例程（ISR）和/或任务通过它向其他任务发送消息。发送者“构建”消息并将其发送到消息队列。想要接收这些消息的任务在消息队列上等待消息到达。如果消息队列中已有消息，接收者会立即检索这些消息。如果消息队列中没有等待的消息，则接收者将被放置在与消息队列关联的等待列表中。此过程将在此示例中演示。

- L3-4(4) 为每个任务分配堆栈。

- L3-4(5) 用户必须对任务进行原型声明。

清单 3-5 显示了 C 的入口点 main()。





```c
void main (void)
{
    OS_ERR err;

    BSP_InitAll();
    OSInit(&err);
    /* Check for "err" */
    OSMutexCreate((OS_MUTEX *) &AppMutex,         (1)
                  (CPU_CHAR *) "My App. Mutex",
                  (OS_ERR *) &err);
    /* Check for "err" */
    OSQCreate ((OS_Q      *) &AppQ,               (2)
               (CPU_CHAR *) "My App Queue",
               (OS_MSG_QTY ) 10,
               (OS_ERR    *) &err);
    /* Check for "err" */
    OSTaskCreate((OS_TCB     *) &AppTaskStartTCB, (3)
                 (CPU_CHAR   *) "App Task Start",
                 (OS_TASK_PTR ) AppTaskStart,
                 (void       *) 0,
                 (OS_PRIO     ) APP_TASK_START_PRIO,
                 (CPU_STK     *) &AppTaskStartStk[0],
                 (CPU_STK_SIZE) APP_TASK_START_STK_SIZE / 10,
                 (CPU_STK_SIZE) APP_TASK_START_STK_SIZE,
                 (OS_MSG_QTY  ) 10,
                 (OS_TICK     ) 10,
                 (void       *) 0,
                 (OS_OPT      ) (OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR),
                 (OS_ERR     *) &err);
    /* Check for "err" */
    OSStart(&err);
    /* Check for "err" */
}
```

- 13-5(1) 创建互斥量只需调用 `OSMutexCreate()`。指定将用于互斥量的 `OS_MUTEX` 对象的地址。第 13 章“资源管理”第 217 页提供了有关互斥信号量的更多信息。

  可以为互斥量分配一个 ASCII 名称，调试时这很有用。

- 13-5(2) 通过调用 `OSQCreate()` 并指定 `OS_Q` 对象的地址来创建消息队列。第 15 章“消息传递”第 297 页提供了有关消息队列的更多信息。

  为消息队列分配一个 ASCII 名称。

  指定消息队列允许接收的消息数量。此值必须大于零。如果发送方发送消息的速度快于接收任务消耗消息的速度，则会丢失消息。可以通过增加消息队列的大小或提高接收任务的优先级来纠正此问题。

- 13-5(3) 已创建第一个应用程序任务。

清单 3-6 显示了多任务启动后如何创建其他任务。

```c
static void  AppTaskStart (void *p_arg)
{
    OS_ERR  err;


    P_Arg   = p_arg;
    BSP_Init();
    CPU_Init();
    BSP_CfgTick();

    OSTaskCreate((OS_TCB     *)&AppTask1_TCB,
                 (CPU_CHAR   *)"App Task 1",
                 (OS_TASK_PTR )AppTask1,
                 (void       *)0,
                 (OS_PRIO     )15,
                 (CPU_STK     *)&AppTask1_Stk[0],
                 (CPU_STK_SIZE)APP_TASK1_STK_SIZE / 10,
                 (CPU_STK_SIZE)APP_TASK1_STK_SIZE,
                 (OS_MSG_QTY  )0,
                 (OS_TICK     )0,
                 (void       *)0,
                 (OS_OPT      )(OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR),
                 (OS_ERR     *)&err);

    OSTaskCreate((OS_TCB     *)&AppTask2_TCB,
                 (CPU_CHAR   *)"App Task 2",
                 (OS_TASK_PTR )AppTask2,
                 (void       *)0,
                 (OS_PRIO     )16,
                 (CPU_STK     *)&AppTask2_Stk[0],
                 (CPU_STK_SIZE)APP_TASK2_STK_SIZE / 10,
                 (CPU_STK_SIZE)APP_TASK2_STK_SIZE,
                 (OS_MSG_QTY  )0,
                 (OS_TICK     )0,
                 (void       *)0,
                 (OS_OPT      )(OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR),
                 (OS_ERR     *)&err);

    BSP_LED_Off(0);
    while (1) {
        BSP_LED_Toggle(0);
        OSTimeDlyHMSM((CPU_INT16U   )0,
                      (CPU_INT16U   )0,
                      (CPU_INT16U   )0,
                      (CPU_INT32U   )100,
                      (OS_OPT       )OS_OPT_TIME_HMSM_STRICT,
                      (OS_ERR      *)&err);
    }
}
```

- L3-6(1) 通过调用 **OSTaskCreate()** 创建任务 #1。如果此任务的优先级高于创建它的任务，μC/OS-III 将立即启动任务 #1。如果创建的任务优先级较低，**OSTaskCreate()** 将返回到 **AppTaskStart()** 并继续执行。

- L3-6(2) 已创建任务 #2，如果其优先级高于 **AppTaskStart()**，μC/OS-III 将立即切换到该任务。

```c
static void AppTask1 (void *p_arg)
{
    OS_ERR err;
    CPU_TS ts;

    p_arg = p_arg;
    while (1) {
        OSTimeDly ((OS_TICK )1,
                   (OS_OPT )OS_OPT_TIME_DLY,
                   (OS_ERR *)&err);
        OSQPost ((OS_Q * )AppQ,
                 (void * )1,
                 (OS_MSG_SIZE )sizeof(void *),
                 (OS_OPT )OS_OPT_POST_FIFO,
                 (OS_ERR *)&err);
        OSMutexPend((OS_MUTEX *)&AppMutex,
                    (OS_TICK )0,
                    (OS_OPT )OS_OPT_PEND_BLOCKING,
                    (CPU_TS *)&ts,
                    (OS_ERR *)&err);
        /* Access shared resource */
        OSMutexPost((OS_MUTEX *)&AppMutex,
                    (OS_OPT )OS_OPT_POST_NONE,
                    (OS_ERR *)&err);
    }
}
```

## 清单 3-7 APP.C（第 4 部分）

- L3-7(1) 任务在执行任何有用操作之前，先等待一个时钟滴答过期。如果 μC/OS-III 的时钟速率配置为 1000 Hz，则该任务每毫秒执行一次。

- L3-7(2) 然后，该任务使用消息队列 AppQ 向另一个任务发送消息。在此示例中，显示的是固定消息 ‘1’，但消息也可以是缓冲区的地址、函数的地址，或任何需要发送的内容。

- L3-7(3) 然后，该任务等待互斥信号量，因为它需要与另一个任务访问共享资源。如果资源已被另一个任务拥有，AppTask1() 将永远等待，直到当前所有者释放互斥量。永久等待是通过将 0 作为调用的第二个参数来指定的。

- L3-7(4) 当 OSMutexPend() 返回时，任务拥有该资源，因此可以访问共享资源。共享资源可以是变量、数组、数据结构、I/O 设备等。

- L3-7(5) 当任务使用完共享资源后，必须调用 OSMutexPost() 来释放互斥量。

```c
static void AppTask2 (void *p_arg)
{
    OS_ERR  err;
    void    *p_msg;
    OS_MSG_SIZE msg_size;
    CPU_TS   ts;
    CPU_TS   ts_delta;

    p_arg = p_arg;

    while (1) {
        p_msg = OSQPend((OS_Q     )&AppQ,
                        (OS_MSG_SIZE )&msg_size,
                        (OS_TICK     )0,
                        (OS_OPT      )OS_OPT_PEND_BLOCKING,
                        (CPU_TS     *)&ts,
                        (OS_ERR     *)&err);

        ts_delta = TS_TS_GET() - ts;   /* Process message received */
    }
}
```

## 清单 3-8 APP.C（第 5 部分）

- 13-8(1) 任务 #2 先等待通过消息队列 AppQ 发送的消息。该任务将永远等待消息被接收，因为第三个参数指定了无限超时。

  当接收到消息时，p_msg 将包含消息（即，指向‘某物’的指针）。发送方和接收方必须就消息的含义达成一致。接收到的消息大小保存在“msg_size”中。请注意，“p_msg”可能指向一个缓冲区，“msg_size”将指示该缓冲区的大小。

  另外，当接收到消息时，“ts”将包含消息发送时的时间戳。时间戳是从一个相当快的自由运行定时器读取的值。时间戳通常是无符号 32 位（或更多）的值。

- 13-8(2) 知道消息发送的时间，使用户能够确定此任务获取消息花了多长时间。读取当前时间戳并减去消息发送时的时间戳，使用户能够知道消息被接收花了多长时间。请注意，接收任务可能无法立即收到消息，因为 ISR 或其他高优先级任务可能在接收者运行之前执行。

- 13-8(3) 继续处理接收到的消息。





## 关键代码段

关键代码段（也称为*关键区域*）是指需要被原子性处理的代码。µC/OS-III中包含许多关键代码段。如果某个关键代码段可被中断服务例程（ISR）和任务访问，则必须禁用中断以保护关键区域。如果关键代码段仅可被任务级代码访问，则可通过使用*抢占锁*来保护该关键代码段。

在µC/OS-III中，关键代码段的访问方法取决于中断使用的ISR发布方法（参见第9章，“中断管理”，第165页）。如果OS_CFG_ISR_POST_DEFERRED_EN设置为0（参见OS_CFG.H），则µC/OS-III在访问内部关键代码段时将禁用中断。如果OS_CFG_ISR_POST_DEFERRED_EN设置为1，则µC/OS-III在访问其大部分内部关键代码段时将锁定调度器。

第9章，“中断管理”，第165页讨论了如何选择使用的方法。

µC/OS-III定义了一个用于进入关键代码段的宏和两个用于离开的宏：

```
OS_CRITICAL_ENTER(),
OS_CRITICAL_EXIT() and
OS_CRITICAL_EXIT_NO_SCHED()
```

这些宏是µC/OS-III内部的，不得由应用程序代码调用。但是，如果您需要在应用程序代码中访问关键代码段，请参阅第13章，“资源管理”，第217页。

## 4-1 禁用中断

当将OS_CFG_ISR_POST_DEFERRED_EN设置为0时，µC/OS-III将在进入关键代码段之前禁用中断，并在离开关键代码段时重新启用中断。

OS_CRITICAL_ENTER()调用µC/CPU宏CPU_CRITICAL_ENTER()，后者又调用CPU_SR_Save()。CPU_SR_Save()通常是用汇编语言编写的函数，用于保存当前的中断禁用状态，然后禁用中断。保存的中断禁用状态将返回给调用者，并且实际上，它被存储在调用者堆栈中名为“cpu_sr”的变量中。

OS_CRITICAL_EXIT()和OS_CRITICAL_EXIT_NO_SCHED()均调用µC/CPU宏CPU_CRITICAL_EXIT()，该宏映射到CPU_SR_Restore()。CPU_SR_Restore()接收保存的“cpu_sr”变量的值，以重新建立在调用OS_CRITICAL_ENTER()之前的中断状态。

这些宏的典型代码如清单4-1所示。

```
#define OS_CRITICAL_ENTER() { CPU_CRITICAL_ENTER(); }
#define OS_CRITICAL_EXIT() { CPU_CRITICAL_EXIT(); }
#define OS_CRITICAL_EXIT_NO_SCHED() { CPU_CRITICAL_EXIT(); }
```

清单4-1 关键代码段代码 – 禁用中断

### 4-1-1 测量中断禁用时间

µC/CPU提供了测量中断禁用时间的设施。这是通过在CPU_CFG.H中将配置常量CPU_CFG_TIME_MEAS_INT_DIS_EN设置为1来完成的。

每次禁用中断时都会开始测量，并在重新启用中断时结束。测量会跟踪两个值：全局中断禁用时间和每个任务的中断禁用时间。因此，可以知道任务禁用中断的时间长短，使用户能够更好地优化其代码。

每个任务的中断禁用时间在上下文切换期间保存在任务的OS_TCB中（参见OS_CPU_C.C中的OSTaskSwHook()，并在第8章，“上下文切换”，第155页中描述）。

测量时间的单位为CPU_TS（时间戳）单位。有必要找出用于测量这些时间戳的定时器的分辨率。例如，如果用于时间戳的定时器以1 MHz递增，则CPU_TS的分辨率为1微秒。

显然，测量中断禁用时间会增加测量伪影，从而增加中断被禁用的时间量。但是，就测量而言，测量开销已被考虑在内，测量值代表实际的中断禁用时间，就好像不存在测量一样。

中断禁用时间显然很大程度上受处理器访问指令的速度以及因此的内存访问速度的影响。在这种情况下，硬件设计师可能已在内存访问中引入了等待状态，这会影响系统的整体性能。这可能表现为异常长的中断禁用时间。

## 4-2 锁定调度器

当将OS_CFG_ISR_POST_DEFERRED_EN设置为1时，µC/OS-III将在进入关键代码段之前锁定调度器，并在离开关键代码段时解锁调度器。

OS_CRITICAL_ENTER()只需递增OSSchedLockNestingCtr即可锁定调度器。这是调度器用来确定调度器是否被锁定的变量。当值非零时，处于锁定状态。

OS_CRITICAL_EXIT()递减OSSchedLockNestingCtr，当值达到零时，调用调度器。

OS_CRITICAL_EXIT_NO_SCHED()也递减OSSchedLockNestingCtr，但当值达到零时不调用调度器。

这些宏的代码如清单4-2所示。

```
#define OS_CRITICAL_ENTER() {
    CPU_CRITICAL_ENTER();
    OSSchedLockNestingCtr++;
    CPU_CRITICAL_EXIT();
}
#define OS_CRITICAL_EXIT() {
    CPU_CRITICAL_ENTER();
    OSSchedLockNestingCtr--;
    if (OSSchedLockNestingCtr == (OS_NESTING_CTR)0) {
        CPU_CRITICAL_EXIT();
        OSSched();
    } else {
        CPU_CRITICAL_EXIT();
    }
}
#define OS_CRITICAL_EXIT_NO_SCHED() {
    CPU_CRITICAL_ENTER();
    OSSchedLockNestingCtr--;
    CPU_CRITICAL_EXIT();
}
```

清单4-2 关键代码段代码 - 锁定调度器

### 4-2-1 测量调度器锁定时间

µC/OS-III提供了测量调度器锁定时间的设施。这是通过在OS_CFG.H中将配置常量OS_CFG_SCHED_LOCK_TIME_MEAS_EN设置为1来完成的。

每次锁定调度器时都会开始测量，并在解锁调度器时结束。测量会跟踪两个值：全局调度器锁定时间和每个任务的调度器锁定时间。因此，可以知道每个任务锁定调度器的时间长短，使用户能够更好地优化代码。

每个任务的调度器锁定时间在上下文切换期间保存在任务的OS_TCB中（参见OS_CPU_C.C中的OSTaskSwHook()，并在第8章，“上下文切换”，第155页中描述）。

测量时间的单位为CPU_TS（时间戳）单位，因此有必要找出用于测量时间戳的定时器的分辨率。例如，如果用于时间戳的定时器以1 MHz递增，则CPU_TS的分辨率为1微秒。

测量调度器锁定时间会增加测量伪影，从而增加调度器实际被锁定的时间量。但是，测量开销已被考虑在内，测量值代表实际的调度器锁定时间，就好像不存在测量一样。

## 4-3 具有较长关键代码段的µC/OS-III功能

表4-1显示了几个可能具有较长关键代码段的µC/OS-III功能。了解这些功能将有助于用户决定是指示µC/OS-III使用一种关键代码段还是另一种。

| 功能 | 原因 |
| :--- | :--- |
| 相同优先级的多个任务 | 虽然这是µC/OS-III的重要功能，但相同优先级的多个任务会创建较长的关键代码段。但是，如果相同优先级的任务只有少数几个，中断延迟将相对较小。如果没有在相同优先级创建多个任务，请使用中断禁用方法。 |
| 事件标志 第14章，“同步”，第259页 | 如果多个任务正在等待不同的事件，遍历所有等待事件的任务需要相当多的处理时间，这意味着较长的关键代码段。如果只有少数任务（大约一到五个）正在等待事件标志组，则关键代码段将足够短，可以使用中断禁用方法。 |
| 对多个对象挂起 第16章，“对多个对象挂起”，第321页 | 对多个对象挂起可能是µC/OS-III提供的最复杂的功能，如果选择中断禁用方法，则需要禁用中断相当长的时间。如果对多个对象挂起，强烈建议用户选择调度器锁定方法。如果应用程序不使用此功能，中断禁用方法是一种替代方案。 |
| 广播Post调用 参见附录A，“µC/OS-III API参考”，第383页中的OSSemPost()和OSQPost()描述。 | µC/OS-III在处理广播到多个任务的post时会禁用中断。当不使用广播选项时，可以使用中断禁用方法。 |





## 4-4 摘要

µC/OS-III 需要访问关键代码段，它通过禁用中断（OS_CFG_ISR_POST_DEFERRED_EN 在 OS_CFG.H 中设置为 0）或锁定调度器（OS_CFG_ISR_POST_DEFERRED_EN 在 OS_CFG.H 中设置为 1）来保护这些代码段。

应用程序代码不得使用：

- OS_CRITICAL_ENTER()
- OS_CRITICAL_EXIT()
- OS_CRITICAL_EXIT_NO_SCHED()

在 CPU_CFG.H 中设置 CPU_CFG_TIME_MEAS_INT_DIS_EN 时，µC/CPU 会测量最大中断禁用时间。有两个可用值，一个用于全局最大值，另一个用于每个任务。

在 OS_CFG.H 中将 OS_CFG_SCHED_LOCK_TIME_MEAS_EN 设置为 1 时，µC/OS-III 将测量最大调度器锁定时间。

# 第 5 章 任务管理

实时应用程序的设计过程通常涉及将要完成的工作拆分为任务，每个任务负责问题的一部分。µC/OS-III 使应用程序员很容易采用这种范式。任务（也称为线程）是一个单程序，它认为自己独占中央处理器（CPU）。在单个 CPU 上，任何给定时间只能有一个任务在执行。

µC/OS-III 支持多任务处理，并允许应用程序拥有任意数量的任务。任务的最大数量实际上仅受处理器可用内存（包括代码和数据空间）的限制。多任务处理是在多个任务之间调度和切换 CPU 的过程（这将在后面详细介绍）。CPU 在多个顺序任务之间切换注意力。多任务处理提供了拥有多个 CPU 的错觉，并实际上最大限度地利用了 CPU。多任务处理还有助于创建模块化应用程序。多任务处理最重要的方面之一是，它允许应用程序员管理实时应用程序固有的复杂性。使用多任务处理时，应用程序员通常更容易进行设计和维护。

任务用于监控输入、更新输出、执行计算、控制循环、更新一个或多个显示器、读取按钮和键盘、与其他系统通信等工作。一个应用程序可能包含少数几个任务，而另一个应用程序可能需要数百个任务。任务的数量并不决定设计的好坏或有效性，这实际上取决于应用程序（或产品）需要做什么。任务执行的工作量也取决于应用程序。一个任务可能只有几个微秒的工作要执行，而另一个任务可能需要几十毫秒。

任务看起来就像其他 C 函数一样，只有少数小的区别。有两种类型的任务：运行至完成（清单 5-1）和无限循环（清单 5-2）。在大多数嵌入式系统中，任务通常采用无限循环的形式。此外，不允许任何任务像其他 C 函数那样返回。鉴于任务是一个常规 C 函数，它可以声明局部变量。

当 µC/OS-III 任务开始执行时，会传递一个参数 p_arg。该参数是一个指向 void 的指针。该指针是一种通用载体，用于向任务传递变量、结构体，甚至（如有必要）函数的地址。使用此指针，可以创建许多相同的任务，它们都使用相同的代码（或任务体），但具有不同的运行时特性。例如，可能有四个异步串行端口，每个端口由各自的任务管理。然而，任务代码实际上是相同的。与其将代码复制四次，不如创建一个“通用”任务的代码，该任务接收指向数据结构的指针作为参数，该结构包含串行端口的参数（波特率、I/O 端口地址、中断向量号等）。换句话说，实例化相同的任务代码四次，并为每个实例将要管理的每个串行端口传递不同的数据。

运行至完成任务必须通过调用 OSTaskDel() 删除自身。任务启动，执行其功能，然后终止。由于运行时“创建”和“删除”任务所带来的开销，嵌入式系统中通常不会有太多此类任务。在任务体中，可以调用 µC/OS-III 的大多数函数来帮助执行任务所需的操作。

```
void MyTask (void *p_arg)
{
    OS_ERR err;
    /* Local variables */     */
    /* Do something with 'p_arg'.     */
    /* Task initialization     */
    /* Task body ... do work!     */
    OSTaskDel((OS_TCB *)0, &err);
}
```

## 清单 5-1 运行至完成任务

使用 µC/OS-III 时，可以从任务中调用 C 函数或汇编语言函数。事实上，只要函数是可重入的，就可以从不同任务中调用同一个 C 函数。可重入函数是指不使用静态或其他全局变量的函数，除非这些变量受到保护（µC/OS-III 提供了此机制）以防止多次访问。如果共享的 C 函数仅使用局部变量，则它们通常是可重入的（假设编译器生成可重入代码）。非可重入函数的示例是大多数 C 编译器作为标准库一部分提供的著名 strtok()。此函数用于解析 ASCII 字符串中的“标记”。第一次调用此函数时，需指定要解析的 ASCII 字符串以及什么构成标记。一旦函数找到第一个标记，它就会返回。该函数“记住”上次的位置，因此再次调用时，可以提取更多标记，这显然是非可重入的。

```
void myTask (void *p_arg)
{
    /* Local variables                             */
    /*
    /* Do something with "p_arg"                   */
    /* Task initialization                         */
    while (DEF_ON) {              /* Task body, as an infinite loop. */
    :
        /* Task body ... do work!                  */
        :
            /* Must call one of the following services: */
            /*                                          */
            /*     OSFlagPend()                         */
            /*     OSMutexPend()                        */
            /*     OSQPend()                            */
            /*     OSSemPend()                          */
            /*     OSTaskQPend()                        */
            /*     OSTimeDly()                          */
            /*     OSTimeDlyHMSM()                      */
            /*     OSTaskQPend()                        */
            /*     OSTaskSemPend()                      */
            /*     OSTaskSuspend()      (Suspend self)  */
            /*     OSTaskDel()          (Delete self)   */
            :
                /* Task body ... do work!                   */
    }
}
```

任务等待的事件可能只是时间的流逝（当调用 OSTimeDly() 或 OSTimeDlyHMSM() 时）。例如，设计可能需要每 100 毫秒扫描一次键盘。在这种情况下，只需将任务延迟 100 毫秒，然后查看键盘上是否按下了键，并可能根据按下的键执行某些操作。但是，通常键盘扫描任务应只缓冲按下键的唯一“标识符”，并使用另一个任务来决定如何处理按下的键。

同样，任务等待的事件可能是来自以太网控制器的数据包到达。在这种情况下，任务将调用其中一个 OS???Pend() 调用（pend 等同于 wait）。在接收到数据包之前，任务无事可做。一旦接收到数据包，任务将处理数据包的内容，并可能将数据包沿网络协议栈传递。

需要注意的是，当任务等待事件时，它不会消耗 CPU 时间。

必须创建任务，µC/OS-III 才能了解任务。只需调用 OSTaskCreate() 即可创建任务。OSTaskCreate() 的函数原型如下：

```
void OSTaskCreate (OS_TCB
    *p_tcb,
    OS_CHAR
    *p_name,
    OS_TASK_PTR
    *p_task,
    void
    *p_arg,
    OS_PRIO
    prio,
    CPU_STK
    *p_stk_base,
    CPU_STK_SIZE
    stk_limit,
    CPU_STK_SIZE
    stk_size,
    OS_MSG_QTY
    q_size,
    OS_TICK
    time_slice,
    void
    *p_ext,
    OS_OPT
    opt,
    OS_ERR
    *p_err)
```

OSTaskCreate() 及其参数的完整描述见第 383 页的附录 A“µC/OS-III API 参考”。但是，重要的是要理解，任务需要分配任务控制块（即 TCB）、堆栈、优先级和一些由 OSTaskCreate() 初始化的其他参数，如图 5-1 所示。





![](img/ef2060a572efd7e3a5e73acf821080ba_88_0.png)

## 图 5-1 OSTaskCreate() 初始化任务的 TCB 和栈

- F5-1(1) 调用 OSTaskCreate() 时，需传递任务将使用的栈基地址（p_stk_base）、栈增长的水位限制（stk_limit，以栈为空前的 CPU_STK 条目数表示），以及该栈的大小（stk_size，同样以 CPU_STK 元素数表示）。

- F5-1(2) 在 OSTaskCreate() 的 opt 参数中指定 OS_OPT_TASK_STK_CHK + OS_OPT_TASK_STK_CLR 时，µC/OS-III 将用全零初始化任务的栈。

- F5-1(3) 随后，µC/OS-III 以与在 ISR 开头全部保存时相同的堆叠顺序，使用 CPU 寄存器的副本初始化任务栈顶。正如我们在讨论上下文切换过程时将看到的，这使得执行上下文切换变得容易。出于说明目的，假设栈从高内存向低内存增长，但对于使用相反顺序栈的 CPU，相同的概念也适用。

- F5-1(4) 栈指针（SP）的新值保存在 TCB 中。请注意，这也称为栈顶。

- F5-1(5) TCB 的其余字段已初始化：任务优先级、任务名称、任务状态、内部消息队列、内部信号量等。

接下来，会调用一个在 CPU 移植层中定义的函数 OSTaskCreateHook()（参见 OS_CPU.C）。OSTaskCreateHook() 会接收新 TCB 的指针，该函数允许你（或移植设计者）扩展 OSTaskCreate() 的功能。例如，可以将新创建 TCB 的字段内容打印到终端上以供调试之用。

随后，任务被放入就绪列表（参见第 6 章“就绪列表”，第 131 页），最后，如果多任务已启动，µC/OS-III 将调用调度程序以查看创建的任务是否现在是最高优先级任务，如果是，则会上下文切换到这个新任务。

任务体可以调用 µC/OS-III 提供的其他服务。具体来说，一个任务可以创建另一个任务（即调用 OSTaskCreate()）、挂起和恢复其他任务（即分别调用 OSTaskSuspend() 和 OSTaskResume()）、向其他任务发布信号或消息（即调用 OSPost()）、与其他任务共享资源，等等。换句话说，任务不仅限于仅进行“等待事件”函数调用。

图 5-2 显示了任务通常交互的资源。

![](img/ef2060a572efd7e3a5e73acf821080ba_90_0.png)

- F5-2(1) 任务的一个重要方面是其代码。如前所述，代码看起来像任何其他 C 函数，只是它通常实现为无限循环。此外，任务不允许返回。

- F5-2(2) 每个任务根据其在应用程序中的重要性被分配一个优先级。µC/OS-III 的工作是决定哪个任务将在 CPU 上运行。一般规则是 µC/OS-III 将运行最重要的可运行任务（最高优先级）。

在 µC/OS-III 中，较低的优先级数字表示较高的优先级。换句话说，优先级 1 的任务比优先级 10 的任务更重要。

µC/OS-III 支持编译时用户可配置的不同优先级数量（参见 OS_CFG.H 中的 OS_PRIO_MAX）。因此，µC/OS-III 允许用户确定应用程序允许使用的不同优先级数量。此外，µC/OS-III 支持同一优先级下无限数量的任务。例如，µC/OS-III 可以配置为 64 个不同的优先级，并且可以在每个优先级上分配数十个任务。

参见第 92 页的第 5-1 节“分配任务优先级”。

- F5-2(3) 任务拥有自己的一组 CPU 寄存器。就任务而言，它认为自己独占实际 CPU。

- F5-2(4) 因为 µC/OS-III 是一个抢占式内核，每个任务必须有自己的栈区域。栈始终位于 RAM 中，并用于跟踪局部变量、函数调用，以及可能的 ISR（中断服务例程）嵌套。

栈空间可以静态（编译时）或动态（运行时）分配。下面显示了静态栈声明。此声明在函数之外进行。

```
static CPU_STK MyTaskStk[???];
```

或，

```
CPU_STK MyTaskStk[???];
```

请注意，“???” 表示栈的大小（因此也是数组的大小）取决于任务的栈需求。栈空间可以通过使用 C 编译器的堆管理函数（即 malloc()）动态分配，如下所示。但是，必须注意碎片问题。如果创建和删除任务，内存分配过程可能无法为任务提供栈，因为堆最终会变得碎片化。出于这个原因，在嵌入式系统中通常允许动态分配栈空间，但一旦分配，栈不应被释放。换句话说，只要不将栈空间释放回堆，从堆创建任务的栈是可以的。

```
void SomeCode( void)
{
    CPU_STK *p_stk;
    :
    :
    p_stk = (CPU_STK *)malloc(stk_size);
    if (p_stk != (CPU_STK *)0) {
        Create the task and pass it "p_stk" as the base address of the stack;
        :
        :
    }
}
```

参见第 94 页的第 5-2 节“确定栈的大小”。

- F5-2(5) 任务也可以访问全局变量。但是，因为 µC/OS-III 是抢占式内核，在访问此类变量时必须小心，因为它们可能在多个任务之间共享。幸运的是，µC/OS-III 提供了机制来帮助管理此类共享资源（信号量、互斥量等）。

- F5-2(6) 任务还可以访问一个或多个输入/输出（I/O）设备（也称为 *外设*）。事实上，分配任务来管理 I/O 设备是常见的做法。

## 5-1 分配任务优先级

有时任务优先级既明显又直观。例如，如果嵌入式系统最重要的方面是执行某种控制，并且已知控制算法必须具有响应性，那么最好将控制任务分配高优先级，而将显示和操作员界面任务分配低优先级。但是，大多数时候，分配任务优先级并非如此简单直接，因为实时系统的复杂性。在大多数系统中，并非所有任务都被视为关键，非关键任务显然应被赋予低优先级。

一种称为速率单调调度（RMS）的有趣技术根据任务执行的频率分配任务优先级。简单来说，执行频率最高的任务被赋予最高优先级。但是，RMS 做出了一些假设，包括：

- 所有任务都是周期性的（它们在固定间隔发生）。
- 任务之间不相互同步、不共享资源或交换数据。
- CPU 必须始终执行准备就绪的最高优先级任务。换句话说，必须使用抢占式调度。

给定一组被分配 RMS 优先级的 n 个任务，基本 RMS 定理指出，如果以下不等式成立，则所有任务的硬实时截止期限始终能够满足：

![](img/ef2060a572efd7e3a5e73acf821080ba_93_0.png)

其中 Ei 对应于任务 i 的最大执行时间，Ti 对应于任务 i 的执行周期。换句话说，Ei/Ti 对应于执行任务 i 所需的 CPU 时间比例。

表 5-1 显示了基于任务数量的 n(2^(1/n) - 1) 的值。无限数量任务的上限由 ln(2) 给出，即 0.693，这意味着基于 RMS 满足所有硬实时截止期限，所有时间关键任务的 CPU 使用率应小于 70%！

请注意，系统中仍然可以（并且通常确实）存在非时间关键任务，从而使用接近 100% 的 CPU 时间。但是，使用 100% 的 CPU 时间不是一个可取的目标，因为它不允许代码更改和添加功能。作为经验法则，始终设计系统以使用少于 60% 到 70% 的 CPU。

RMS 表示执行频率最高的任务具有最高优先级。在某些情况下，执行频率最高的任务可能不是最重要的任务。应用程序决定如何分配优先级。但是，RMS 是一个有趣的起点。

| 任务数量 | n(2^(1/n)-1) |
|---|---|
| 1 | 1.00 |
| 2 | 0.828 |
| 3 | 0.779 |
| 4 | 0.756 |
| 5 | 0.743 |
| ... | ... |
| 无限 | 0.693 |

表 5-1 基于任务数量的允许 CPU 使用率





## 5-2 确定堆栈大小

任务所需的堆栈大小取决于具体应用。然而，在确定堆栈大小时，必须考虑任务调用的所有函数的嵌套、所有被任务调用的函数要分配的局部变量数量，以及所有嵌套中断服务例程的堆栈需求。此外，堆栈必须能够存储所有 CPU 寄存器，如果处理器具有浮点单元（FPU），还可能需要存储 FPU 寄存器。作为嵌入式系统的一般原则，避免编写递归代码。

可以通过手动计算所需的堆栈空间，方法是将所有函数调用嵌套所需的内存（每个函数调用 1 个指针用于存储返回地址）、这些函数调用中传递的所有参数所需的内存、完整 CPU 上下文所需的存储空间（取决于 CPU）、每个嵌套 ISR 所需的另一个完整 CPU 上下文（如果 CPU 没有用于处理 ISR 的独立堆栈），以及这些 ISR 所需的任何堆栈空间相加。将所有这些加起来是一项繁琐的工作，得到的数字是最低要求。最可能的情况是，不会将堆栈大小设得那么精确，以便应对“意外情况”。得到的数字可能应该乘以某个安全系数，可能是 1.5 到 2.0。此计算假设随时都知道代码的确切路径，但这并不总是可能。具体来说，在调用 printf() 或其他库函数等函数时，甚至可能很难或几乎不可能猜测 printf() 将需要多少堆栈空间。在这种情况下，先分配相当大的堆栈空间，并在运行时监控堆栈使用情况，查看应用程序运行一段时间后实际使用了多少堆栈空间。

有一些非常出色和聪明的编译器/链接器会在链接映射中提供这些信息。对于每个函数，链接映射都会指示最坏情况下的堆栈使用量。此功能明显使人们能够更好地评估每个任务的堆栈使用量。仍然需要添加完整 CPU 上下文的堆栈空间，再加上每个嵌套 ISR 的另一个完整 CPU 上下文（如果 CPU 没有用于处理 ISR 的独立堆栈），以及这些 ISR 所需的任何堆栈空间。同样，要预留安全余量，并将此值乘以某个系数。

在开发和测试产品时，始终要监控运行时的堆栈使用情况，因为堆栈溢出经常发生，并可能导致一些奇怪的行为。事实上，每当有人提到他的或她的应用程序表现“奇怪”时，堆栈大小不足是首先想到的问题。

## 5-3 检测任务堆栈溢出

### 1) 使用 MMU 或 MPU

如果处理器具有内存管理单元（MMU）或内存保护单元（MPU），则可以轻松检测堆栈溢出。基本上，MMU 和 MPU 是集成在 CPU 旁边的特殊硬件设备，可以配置为检测任务何时尝试访问无效内存位置，无论是代码、数据还是堆栈。设置 MMU 或 MPU 已超出本书的范围。

### 2) 使用具有堆栈溢出检测功能的 CPU

然而，有些处理器确实具有简单的堆栈指针溢出检测寄存器。当 CPU 的堆栈指针低于（或高于，取决于堆栈增长方向）该寄存器中设置的值时，会生成一个异常，异常处理程序确保有问题的代码不会造成进一步损害（可能会对有故障的代码发出警告）。OS_TCB 中的 .StkLimitPtr 字段（参见任务控制块）正是为此目的而提供的，如图 5-3 所示。请注意，堆栈限制的位置通常设置在任务堆栈的有效位置，并且堆栈上留有足够的空间来处理异常本身（假设 CPU 没有单独的异常堆栈）。在大多数情况下，该位置可以非常接近 &MyTaskStk[0]。

![](img/ef2060a572efd7e3a5e73acf821080ba_96_0.png)

图 5-3 堆栈溢出的硬件检测

提醒一下，.StkLimitPtr 的位置由传递给 OSTaskCreate() 的 "stk_limit" 参数确定，在创建任务时如下所示：

```
OS_TCB MyTaskTCB;
CPU_STK MyTaskStk[1000];

OSTaskCreate((MyTaskTCB,
    "MyTaskName",
    MyTask,
    &MyTaskPrio,
    &MyTaskStk[0],    /* Stack base address */
    100,             /* Set .StkLimitPtr to trigger exception at stack usage > 90% */
    1000,
    MyTaskStkSize,   /* Total stack size (in CPU_STK elements) */
    MyTaskTimeQuanta,
    (void *)0,
    MY_TASK_OPT,
    &err);
```

当然，每当 µC/OS-III 执行上下文切换时，CPU 堆栈溢出检测硬件使用的 .StkLimitPtr 值都需要更改。这可能比较棘手，因为该寄存器的值可能需要先指向 NULL，然后更改 CPU 的堆栈指针，最后将堆栈检查寄存器的值设置为 TCB 中 .StkLimitPtr 保存的值。为什么？因为如果不遵循此顺序，一旦更改堆栈指针或堆栈溢出检测寄存器，就可能立即生成异常。可以通过先将堆栈溢出检测寄存器更改为指向一个确保堆栈指针永远无效的位置来避免此问题（即上述的 NULL）。请注意，我在此假设堆栈从高内存向低内存增长，但如果堆栈向相反方向增长，概念的工作方式类似。

### 3) 基于软件的堆栈溢出检测

每当 µC/OS-III 从一个任务切换到另一个任务时，它会调用一个“钩子”函数（OSTaskSwHook()），这允许 µC/OS-III 移植程序员扩展上下文切换函数的功能。因此，如果处理器没有硬件堆栈指针溢出检测，仍然可以通过在上下文切换钩子函数中添加代码来“模拟”此功能，并在软件中执行溢出检测。具体来说，在切入任务之前，代码应确保要加载到 CPU 的堆栈指针不超过放置在 .StkLimitPtr 中的“限制”。由于软件实现无法在堆栈指针超过 .StkLimitPtr 值时“立即”检测堆栈溢出，因此将 .StkLimitPtr 的值放置在距离 &MyTaskStk[0] 相当远的堆栈位置非常重要，如图 5-4 所示。这种软件实现不如基于硬件的检测机制可靠，但仍可防止可能的堆栈溢出。当然，.StkLimitPtr 字段将使用 OSTaskCreate() 进行设置，如上所示，但这次位置距离 &MyTaskStk[0] 更远。

![](img/ef2060a572efd7e3a5e73acf821080ba_98_0.png)

图 5-4 基于软件的堆栈溢出检测，监控 StkLimitPtr

### 4) 计算空闲堆栈空间的大小

检查堆栈溢出的另一种方法是分配比预期使用量更多的堆栈空间，然后监控并在运行时可能显示实际最大堆栈使用量。这相当容易实现。首先，创建任务时需要清除任务堆栈（即填充为零）。接下来，一个低优先级任务会遍历每个创建任务的堆栈，从底部（&MyTaskStk[0]）向顶部方向，统计零项的数量。当任务发现非零值时，过程停止，即可计算堆栈使用量（按已用字节数或百分比）。然后，调整堆栈大小（通过重新编译代码）以分配更合理的值（增加或减少每个任务的堆栈空间）。然而，要使此方法有效，需要运行应用程序足够长的时间，使堆栈增长到其最大值。图 5-5 说明了这一点。μC/OS-III 提供一个在运行时执行此计算的函数 OSTaskStkChk()，实际上，该函数由 OS_StatTask() 调用，用于计算应用程序中创建的每个任务的堆栈使用量（该应用程序将在后面描述）。

![](img/ef2060a572efd7e3a5e73acf821080ba_99_0.png)

图 5-5 基于软件的堆栈溢出检测，遍历堆栈





## 5-4 任务管理服务

µC/OS-III 提供了若干任务相关服务，供应用程序调用。这些服务位于 OS_TASK.C 中，且均以 OSTask???() 开头。按其执行的服务类型，任务相关服务分组如下：

| 组 | 函数 |
| :--- | :--- |
| 常规 | OSTaskCreate()<br>OSTaskDel()<br>OSTaskChangePrio()<br>OSTaskRegGet()<br>OSTaskRegSet()<br>OSTaskSuspend()<br>OSTaskResume()<br>OSTaskTimeQuantaSet() |
| 向任务发送信号（另见第 14 章，“同步”，第 259 页） | OSTaskSemPend()<br>OSTaskSemPost()<br>OSTaskSemPendAbort() |
| 向任务发送消息（另见第 15 章，“消息传递”，第 297 页） | OSTaskPend()<br>OSTaskPost()<br>OSTaskPendAbort()<br>OSTaskFlush() |

表 5-2 任务管理服务

所有 µC/OS-III 任务相关服务的完整描述见附录 A，“µC/OS-III API 参考”，第 383 页。

## 5-5 任务管理内部机制

### 5-5-1 任务状态

从 µC/OS-III 用户的角度来看，如图 5-6 所示，任务可以处于五种状态之一。内部，µC/OS-III 不需要跟踪休眠状态，其他状态的跟踪方式略有不同。这将在从用户角度讨论任务状态之后进行讨论。图 5-6 还显示了用于在状态之间转换的 µC/OS-III 函数。该图实际上是简化的，因为状态转换比这要复杂一些。

![](img/ef2060a572efd7e3a5e73acf821080ba_101_0.png)

F5-6(1) 休眠状态对应于驻留在内存中但尚未提供给 µC/OS-III 的任务。

通过调用创建任务的函数 OSTaskCreate()，使任务可供 µC/OS-III 使用。任务代码实际上驻留在代码空间中，但 µC/OS-III 需要获悉此信息。

当 µC/OS-III 不再需要管理某个任务时，调用任务删除函数 OSTaskDel()。OSTaskDel() 并不实际删除任务的代码，它只是不再有资格访问 CPU。

F5-6(2) 就绪状态对应于可运行任务，但并非最重要的就绪任务。就绪任务可以有任意数量，µC/OS-III 在就绪列表中跟踪所有就绪任务（稍后讨论）。该列表按优先级排序。

F5-6(3) 最重要的可运行任务被置于运行状态。在单 CPU 上，任何给定时间只能有一个任务在运行。

当应用程序代码调用 OSStart()，或 µC/OS-III 调用 OSIntExit() 或 OS_TASK_SW() 时，µC/OS-III 会从就绪状态将选定的任务切换到 CPU 上运行。

如前所述，任务必须等待事件发生。如果事件未发生，任务通过调用将任务置于挂起状态的函数之一来等待事件。

F5-6(4) 挂起状态的任务被放入一个特殊列表中，称为挂起列表（或等待列表），与任务等待的事件相关联。在等待事件发生时，任务不消耗 CPU 时间。当事件发生时，任务被重新放入就绪列表，µC/OS-III 决定新就绪的任务是否是最重要的可运行任务。如果是这种情况，当前运行的任务将被抢占（重新放入就绪列表），新就绪的任务获得 CPU 控制权。换句话说，如果新就绪的任务是最重要的任务，它将立即运行。

请注意，OSTaskSuspend() 函数会无条件阻塞任务，该任务实际上并不等待事件发生，而是等待另一个任务调用 OSTaskResume() 使其可运行。

F5-6(5) 假设已启用 CPU 中断，中断设备将挂起任务的执行并执行中断服务例程（ISR）。ISR 通常是任务等待的事件。一般来说，ISR 应仅通知任务事件已发生，并让任务处理该事件。ISR 应尽可能短，处理中断设备的大部分工作应在任务级别完成，以便由 µC/OS-III 管理。ISR 只允许进行“Post”调用（即 OSFlagPost()、OSQPost()、OSSemPost()、OSTaskPost() 和 OSTaskSemPost()）。从 ISR 不允许进行的唯一 Post 调用是 OSMutexPost()，因为互斥量（如稍后所述）被假设为仅在任务级别可访问的服务。

如状态图所示，中断可以中断另一个中断。这称为中断嵌套，大多数处理器都允许这种情况。但是，如果管理不当，中断嵌套很容易导致栈溢出。

内部，µC/OS-III 使用图 5-7 所示的状态机跟踪任务状态。任务状态实际上保存在一个变量中，该变量是与每个任务关联的数据结构（即任务的 TCB）的一部分。在实现 µC/OS-III 的大多数服务时，任务状态图在 µC/OS-III 的整个设计过程中都被引用。括号中的数字是任务的状态编号，因此任务可以处于八（8）种状态之一（参见 OS_H，OS_TASK_STATE_???）。

请注意，该图不跟踪休眠任务，因为休眠任务对 µC/OS-III 是未知的。此外，中断和中断嵌套的跟踪方式不同，将在文中进一步说明。

此状态图对于理解如何使用多个函数及其对任务状态的影响应非常有用。事实上，我强烈建议读者收藏该图所在的页面。

![](img/ef2060a572efd7e3a5e73acf821080ba_104_0.png)

图 5-7 µC/OS-III 的内部任务状态机

F5-7(1) 状态 0 发生在任务准备运行时。每个任务都“希望”处于就绪运行状态，因为这是其履行职责的唯一方式。

F5-7(2) 任务可以通过调用 OSTimeDly() 或 OSTimeDlyHMSM() 来决定等待时间到期。当时间到期或延迟被取消（通过调用 OSTimeDlyResume()）时，任务返回就绪状态。

F5-7(3) 任务可以通过调用 pend（即等待）函数之一（OSFlagPend()、OSMutexPend()、OSQPend()、OSSemPend()、OSTaskQPend() 或 OSTaskSemPend()）来等待事件发生，并指定永久等待事件发生。当事件发生（即任务或 ISR 执行“Post”）、所等待的对象被删除或另一个任务决定中止 pend 时，pend 终止。

F5-7(4) 任务可以按指示等待事件发生，但指定愿意等待一定时间来等待事件发生。如果在该时间内未发布事件，则任务被就绪，然后任务被通知发生了超时。同样，当事件发生（即任务或 ISR 执行“Post”）、所等待的对象被删除或另一个任务决定中止 pend 时，pend 终止。

F5-7(5) 任务可以通过调用 `OSTaskSuspend()` 挂起自身或另一个任务。任务恢复执行的唯一方式是调用 `OSTaskResume()`。挂起任务意味着该任务无法在 CPU 上运行，直到被另一个任务恢复。

F5-7(6) 延迟任务也可以被另一个任务挂起。在这种情况下，效果是叠加的。换句话说，延迟必须完成（或通过 `OSTimeDlyResume()` 恢复），并且挂起必须被移除（由另一个调用 `OSTaskResume()` 的任务移除），任务才能运行。

F5-7(7) 等待事件发生的任务可能被另一个任务挂起。同样，效果是叠加的。事件必须发生且挂起必须被移除（由另一个任务移除），任务才能运行。当然，如果任务正在 pend 的对象被删除，或 pend 被另一个任务中止，则上述两个条件之一被移除。但是，挂起必须被显式移除。

F5-7(8) 任务可以等待事件，但只能等待一定时间，并且任务也可能被另一个任务挂起。正如人们所料，挂起必须由另一个任务（或最初挂起它的同一任务）移除，并且事件需要在等待期间发生或超时。





## 5-5-2 任务控制块 (TCBs)

任务控制块（TCB）是内核用于维护任务信息的数据结构。每个任务都需要自己的 TCB，对于 µC/OS-III，用户在用户内存空间（RAM）中分配 TCB。在调用任务相关服务（即 OSTask???() 函数）时，将任务的 TCB 地址提供给 µC/OS-III。任务控制块数据结构在 OS.H 中声明，如清单 5-3 所示。请注意，OS.H 中实际注释了字段，某些字段会根据是否需要特定功能而有条件地编译。为清晰起见，此处未显示这些内容。

此外，需要注意的是，即使用户了解 OS_TCB 的不同字段的作用，应用程序代码也绝不能直接访问这些字段（尤其是修改它们）。换句话说，OS_TCB 字段只能由 µC/OS-III 访问，而不能由代码访问。

```
struct os_tcb {
    CPU_STK     *StkPtr;
    void        *ExtPtr;
    CPU_STK     *StkLimitPtr;
    OS_TCB      *NextPtr;
    OS_TCB      *PrevPtr;
    OS_TCB      *TickNextPtr;
    OS_TCB      *TickPrevPtr;
    OS_TICK_SPOKE *TickSpokePtr;
    OS_CHR      *NamePtr;
    CPU_STK     *StkBasePtr;
    OS_TASK_PTR TaskEntryAddr;
    void        *TaskEntryArg;
    OS_PEND_DATA *PendDataTblPtr;
    OS_OBJ_QTY  AvailDataTblEntries;
    CPU_TS      *TsPtr;
    OS_MSG_Q    *MsgPtr;
    OS_MSG_SIZE MsgSize;
    OS_MSG_Q    MsgQ;
    CPU_TS      MsgPendTime;
    CPU_TS      MsgPendTimeMax;
    OS_FLAGS    FlagsPend;
    OS_OPT      FlagsOpt;
    OS_FLAGS    FlagsRdy;
    OS_REG        RegTbl[OS_TASK_REG_TBL_SIZE];
    OS_SEM_CTR    SemCtr;
    CPU_TS        SemPendTime;
    CPU_TS        SemPendTimeMax;
    OS_NESTING_CTR SuspendCtr;
    CPU_STK_SIZE  StkSize;
    CPU_STK_SIZE  StkLimit;
    CPU_STK_SIZE  StkFree;
    OS_OPT        Opt;
    OS_TICK       TickCtrPrev;
    OS_TICK       TickCtrMatch;
    OS_TICK       TickRemain;
    OS_TICK       TimeQuanta;
    OS_TICK       TimeQuantaCtr;
    OS_TICK       TimeQuantaSlice;
    OS_CTX_SW_CTR CtxSwCtr;
    CPU_TS        CyclesDelta;
    CPU_TS        CyclesStart;
    CPU_CYCLES    CyclesTotal;
    CPU_TS        IntDisTimeMax;
    CPU           SchedLockTimeMax;
    OS_STATE      PendOn;
    OS_STATUS     PendStatus;
    OS_STATE      TaskState;
    OS_PRIO       Prio;
    OS_TCB        DbgNextPtr;
    OS_TCB        DbgPrevPtr;
    CPU_CHAR      DbgNamePtr;
};
```

### 清单 5-3 OS_TCB 数据结构

### .StkPtr

此字段包含指向任务当前栈顶的指针。µC/OS-III 允许每个任务拥有自己的栈，每个栈可以是任意大小。.StkPtr 应该是 OS_TCB 数据结构中从汇编语言代码（用于上下文切换代码）访问的唯一字段。因此，此字段被放置为结构中的第一个条目，以便从汇编语言代码更轻松地访问（它将位于数据结构的偏移量零处）。

### .ExtPtr

此字段包含指向用户可定义指针的指针，以根据需要扩展 TCB。该指针从汇编语言中轻松访问。

### .StkLimitPtr

该字段包含指向任务栈中位置的指针，用于设置栈增长的 *水位线* 限制，并由传递给 `OSTaskCreate()` 的“stk_limit”参数的值确定。某些处理器具有特殊寄存器，可在运行时自动检查堆栈指针的值，以确保堆栈不会溢出。`.StkLimitPtr` 可用于在上下文切换期间设置此寄存器。或者，如果处理器没有此类寄存器，则可以在软件中“模拟”此功能。但是，它不如硬件解决方案可靠。如果未使用此功能，则在调用 `OSTaskCreate()` 时可以将“stk_limit”的值设置为 0。另请参见第 5-3 节“检测任务堆栈溢出”，第 95 页。

![](img/ef2060a572efd7e3a5e73acf821080ba_108_0.png)

### .NextPtr 和 .PrevPtr

这些指针用于在就绪列表中双向链接 OS_TCB。双向链表允许 OS_TCB 快速从列表中插入和删除。

### .TickNextPtr 和 .TickPrevPtr

这些指针用于在等待时间过期或挂起调用超时的任务列表中双向链接 OS_TCB。同样，双向链表允许 OS_TCB 快速从列表中插入和删除。

### .TickSpokePtr

此指针用于知道任务链接到“时钟轮”的哪个辐条。时钟轮将在第 9 章“中断管理”中描述，第 165 页。

### .NamePtr

此指针允许为每个任务分配一个名称（ASCII 字符串）。在调试时，拥有名称很有用，因为与显示 OS_TCB 的地址相比，它更加用户友好。假设 ASCII 字符串的存储位于代码内存中的用户空间（声明为 const 的 ASCII 字符串）或 RAM 中。

### .StkBasePtr

此字段指向任务栈的基地址。栈基址通常是任务栈所在内存中的最低地址。任务栈声明如下：

```
CPU_STK MyTaskStk[???];
```

CPU_STK 是您必须用于声明任务栈的数据类型，??? 是与任务关联的栈的大小。基地址始终是 &MyTaskStk[0]。

### .TaskEntryAddr

此字段包含任务的入口地址。如前所述，任务声明如下所示，此字段包含 MyTask 的地址。

```
void MyTask (void *p_arg);
```

### .TaskEntryArg

此字段包含任务启动时传递给任务的参数值。如前所述，任务声明如下所示，此字段包含 p_arg 的值。

```
void MyTask (void *p_arg);
```

### .PendDataTblPtr

µC/OS-III 允许任务同时挂起任意数量的信号量或消息队列。此指针指向包含挂起对象信息的表。

### .PendDataEntries

此字段与 `.PendDataTblPtr` 配合使用，指示任务同时挂起的对象数量。

### .TS

此字段用于存储任务等待的事件发生时的“时间戳”。当任务恢复执行时，此时间戳将返回给调用者。

### .MsgPtr

当向任务发送消息时，此字段包含接收到的消息。仅在编译时启用消息队列服务（在 `OS_CFG.H` 中将 `OS_CFG_Q_EN` 设置为 1）或任务消息队列服务（在 `OS_CFG.H` 中将 `OS_CFG_TASK_Q_EN` 设置为 1）时，此字段才存在于 TCB 中。

### .MsgSize

当向任务发送消息时，此字段包含接收到的消息的大小（以字节数计）。仅在编译时启用消息队列服务（在 `OS_CFG.H` 中将 `OS_CFG_Q_EN` 设置为 1）或任务消息队列服务（在 `OS_CFG.H` 中将 `OS_CFG_TASK_Q_EN` 设置为 1）时，此字段才存在于 TCB 中。

### .MsgQ

µC/OS-III 允许任务或 ISR 直接向任务发送消息。因此，消息队列实际上内置在每个 TCB 中。仅在编译时启用任务消息队列服务（在 `OS_CFG.H` 中将 `OS_CFG_TASK_Q_EN` 设置为 1）时，此字段才存在于 TCB 中。`.MsgQ` 由 `OSTaskQ???()` 服务使用。

### .MsgQPendTime

此字段包含消息到达所需的时间。调用 `OSTaskQPost()` 时，会读取当前时间戳并将其存储在消息中。当 `OSTaskQPend()` 返回时，会再次读取当前时间戳，并将两个时间之间的差值存储在此变量中。调试器或 µC/Probe 可以通过显示此字段来指示消息到达所需的时间。

仅当在 `OS_CFG.H` 中将 `OS_CFG_TASK_PROFILE_EN` 设置为 1 时，此字段才可用。

### .MsgQPendTimeMax

此字段包含消息到达所需的最长时间。它是 .MsgQPendTime 值的峰值检测器。可以通过调用 OSStatReset() 重置峰值。

仅当在 OS_CFG.H 中将 OS_CFG_TASK_PROFILE_EN 设置为 1 时，此字段才可用。

### .FlagsPend

当任务挂起事件标志时，此字段包含任务正在挂起的事件标志（即位）。仅在编译时启用事件标志服务（在 OS_CFG.H 中将 OS_CFG_FLAG_EN 设置为 1）时，此字段才存在于 TCB 中。

### .FlagsOpt

当任务挂起事件标志时，此字段包含挂起类型（挂起 .FlagsPend 中指定的任何事件标志位或 .FlagsPend 中指定的所有事件标志位）。仅在编译时启用事件标志服务（在 OS_CFG.H 中将 OS_CFG_FLAG_EN 设置为 1）时，此字段才存在于 TCB 中。

### .FlagsRdy

此字段包含已发布且任务正在等待的事件标志。换句话说，它允许任务知道哪些事件标志使任务准备好运行。仅在编译时启用事件标志服务（在 OS_CFG.H 中将 OS_CFG_FLAG_EN 设置为 1）时，此字段才存在于 TCB 中。

### .RegTbl[]

此字段包含特定于任务的“寄存器”表。这些寄存器不同于 CPU 寄存器。任务寄存器允许存储任务 ID、“errno”（某些软件组件中常见）等特定于任务的信息，以及更多内容。任务寄存器还可以存储需要在运行时与任务关联的任务相关数据。请注意，此数组元素的数据类型为 OS_REG，在编译时可以声明为几乎任何类型。但是，所有寄存器必须是此数据类型。仅在编译时启用任务寄存器（在 OS_CFG.H 中将 OS_CFG_TASK_REG_TBL_SIZE 设置为大于 0）时，此字段才存在于 TCB 中。

### .SemCtr

此字段包含与任务关联的信号量计数器。每个任务都有自己的内置信号量。ISR 或另一个任务可以使用此信号量向任务发送信号。因此，.SemCtr 用于跟踪任务被发出信号的次数。.SemCtr 由 OSTaskSem??() 服务使用。





### .SemPendTime

该字段包含信号量被信号所需的时间量。当调用 OSTaskSemPend() 时，会读取当前时间戳并将其存储在 OS_TCB 中（参见 .TS）。当 OSTaskSemPend() 返回时，会再次读取当前时间戳，并将两个时间之间的差值存储在此变量中。此字段可由调试器或 µC/Probe 显示，以指示任务被信号所花费的时间。

仅在 OS_CFG.H 中将 OS_CFG_TASK_PROFILE_EN 设置为 1 时，此字段才可用。

### .SemPendTimeMax

该字段包含任务被信号所花费的最大时间量。它是 .SemPendTime 值的峰值检测器。峰值可通过调用 OSStatReset() 重置。

仅在 OS_CFG.H 中将 OS_CFG_TASK_PROFILE_EN 设置为 1 时，此字段才可用。

### .SuspendCtr

该字段由 OSTaskSuspend() 和 OSTaskResume() 用于跟踪任务被挂起的次数。任务挂起可以嵌套。当 .SuspendCtr 为 0 时，所有挂起都会被移除。仅在编译时启用任务挂起（在 OS_CFG.H 中将 OS_CFG_TASK_SUSPEND_EN 设置为 1）时，此字段才存在于 TCB 中。

### .StkSize

该字段包含与任务关联的堆栈大小（以 CPU_STK 元素数量计）。回顾一下，任务堆栈的声明如下：

```
CPU_STK MyTaskStk[???];
```

.StkSize 是上述数组中 ??? 的值。

### .StkUsed 和 .StkFree

µC/OS-III 能够（在运行时）计算任务实际使用的堆栈空间量以及剩余的堆栈空间量。这是通过名为 OSTaskStkChk() 的函数实现的。堆栈使用量计算假设任务在创建时其堆栈会被“清除”。换句话说，调用 OSTaskCreate() 时，预期会指定以下选项：OS_TASK_OPT_STK_CLR 和 OS_TASK_OPT_STK_CHK。OSTaskCreate() 将随后清除用于任务堆栈的所有 RAM。

µC/OS-III 提供了一个名为 OS_StatTask() 的内部任务，用于在运行时检查每个任务的堆栈。OS_StatTask() 通常以低优先级运行，以免干扰应用程序代码。OS_StatTask() 将为每个任务计算的值保存在每个任务的 TCB 的这些字段中，这些值分别表示任务使用的最大堆栈字节数以及任务尚未使用的堆栈空间量。仅在编译时启用统计任务（在 OS_CFG.H 中将 OS_CFG_STAT_TASK_STK_CHK_EN 设置为 1）时，这些字段才存在于 TCB 中。

### .Opt

该字段保存创建任务时传递给 OSTaskCreate() 的“选项”（参见 OS.H 中的 OS_TASK_OPT_???）。请注意，任务选项是累加的。

### .TickCtrPrev

当使用 OS_OPT_TIME_PERIODIC 选项调用 OSTimeDly() 时，该字段存储 OSTickCtr 的先前值。

### .TickCtrMatch

当任务等待时间到期，或在带有超时的对象上挂起时，该任务会被放置在等待时间到期的任务特殊列表中。当处于此列表时，任务等待 .TickCtrMatch 与“计数器”（OSTickCtr）的值匹配。当发生匹配时，任务将从该列表中移除。

### .TickRemain

该字段由 OS_TickTask() 在运行时计算，用于计算延迟或超时到期前剩余的时间（以“滴答”表示）。此字段对调试器或运行时监视器的显示用途很有用。

### .TimeQuanta 和 .TimeQuantaCtr

这些字段用于时间片。当多个任务在相同优先级下准备好运行时，.TimeQuanta 决定任务将执行多少时间（以滴答计），直到被 µC/OS-III 抢占，以便同一优先级的下一个任务有机会执行。.TimeQuantaCtr 跟踪为此目的剩余的滴答数，并在任务时间片开始时加载 .TimeQuanta。

### .CPUUsage

如果在 OS_CFG.H 中将 OS_CFG_TASK_PROFILE_EN 设置为 1，则该字段由 OS_StatTask() 计算。.CPUUsage 包含任务的 CPU 使用率（百分比，0 到 100%）。

### .CtxSwCtr

该字段跟踪任务执行的频率（而不是执行的时长）。此字段通常由调试器或运行时监视器用于查看任务是否正在执行（该字段的值将非零且递增）。当 `OS_CFG_TASK_PROFILE_EN` 设置为 1 时，该字段在编译时启用。

### .CyclesDelta

.CyclesDelta 在上下文切换期间计算，包含当前时间戳（通过调用 `OS_TS_GET()` 获得）减去 `.CyclesStart` 的值。此字段通常由调试器或运行时监视器用于查看任务执行需要多长时间。当 `OS_CFG_TASK_PROFILE_EN` 设置为 1 时，该字段在编译时启用。

### .CyclesStart

该字段用于测量任务的执行时间。当 µC/OS-III 执行上下文切换时，`.CyclesStart` 会被更新。`.CyclesStart` 包含任务切换时的当前时间戳值（它调用 `OS_TS_GET()`）。此字段通常由调试器或运行时监视器用于查看任务执行需要多长时间。当 `OS_CFG_TASK_PROFILE_EN` 设置为 1 时，该字段在编译时启用。

### .CyclesTotal

该字段累积 `.CyclesDelta` 的值，因此包含任务的总执行时间。由于随时间累积周期，这通常是一个 32 位值。另一方面，使用 64 位值可确保即使 CPU 以 1 GHz 运行，我们也可以累积近 600 年的 CPU 周期！当然，假设编译器支持 64 位数据类型。

### .IntDisTimeMax

该字段跟踪任务的最大中断禁用时间。仅当 µC/CPU 支持中断禁用时间测量时，才会更新该字段。仅当在 `OS_CFG.H` 中将 `OS_CFG_TASK_PROFILE_EN` 设置为 1，并且 µC/CPU 的 `CPU_CFG_TIME_MEAS_INT_DIS_EN` 在 `CPU_CFG.H` 中定义时，此字段才可用。

### .SchedLockTimeMax

该字段跟踪任务的最大调度器锁定时间。

仅当你将 `OS_CFG_TASK_PROFILE_EN` 设置为 1，并且在 `OS_CFG.H` 中将 `OS_CFG_SCHED_LOCK_TIME_MEAS_EN` 设置为 1 时，此字段才可用。

### .PendOn

该字段指示任务正在等待什么，并包含 `OS_TASK_PEND_ON_???`（参见 `OS.H`）。

### .PendStatus

该字段指示挂起的结果，并包含 `OS_STATUS_PEND_???`（参见 `OS.H`）。

### .TaskState

该字段指示任务的当前状态，并包含任务可能处于的八个（8）个任务状态之一，参见 `OS_TASK_STATE_???`（参见 `OS.H`）。

### .Prio

该字段包含任务的当前优先级。`.Prio` 是 0 到 `OS_CFG_PRIO_MAX-1` 之间的值。事实上，空闲任务是唯一处于优先级 `OS_CFG_PRIO_MAX-1` 的任务。

### .DbgNextPtr

该字段包含指向 `OS_TCB` 双向链表中下一个 `OS_TCB` 的指针。`OS_TCB` 由 `OSTaskCreate()` 放置在此列表中。仅当在 `OS_CFG.H` 中将 `OS_CFG_DBG_EN` 设置为 1 时，才会存在此字段。任务的当前优先级。

### .DbgPrevPtr

该字段包含指向 `OS_TCB` 双向链表中前一个 `OS_TCB` 的指针。`OS_TCB` 由 `OSTaskCreate()` 放置在此列表中。仅当在 `OS_CFG.H` 中将 `OS_CFG_DBG_EN` 设置为 1 时，才会存在此字段。

### .DbgNamePtr

该字段包含指向任务正在等待的对象名称的指针，当任务正在等待事件标志组、信号量、互斥信号量或消息队列时。此信息在调试期间非常有用，因此，仅当在 `OS_CFG.H` 中将 `OS_CFG_DBG_EN` 设置为 1 时，才会存在此字段。

## 5-6 内部任务

在初始化期间，µC/OS-III 会创建至少两个（2）个内部任务（`OS_IdleTask()` 和 `OS_TickTask()`）以及三个（3）个可选任务（`OS_StatTask()`、`OS_TmrTask()` 和 `OS_IntQTask()`）。可选任务的创建基于 `OS_CFG.H` 中编译时 #define 的值。

### 5-6-1 空闲任务 (OS_IDLETASK())

OS_IdleTask() 是 µC/OS-III 创建的第一个任务，并且始终存在于基于 µC/OS-III 的应用程序中。空闲任务的优先级始终设置为 OS_CFG_PRIO_MAX-1。事实上，OS_IdleTask() 是唯一允许处于此优先级的任务，并且作为一种保障，在创建其他任务时，OSTaskCreate() 确保不会创建其他与空闲任务相同优先级的任务。当没有其他准备运行的任务时，空闲任务会运行。下面显示了空闲任务代码的重要部分（完整代码请参阅 OS_CORE.C）。

```c
void OS_IdleTask (void *p_arg)
{
  while (DEF_ON) {
    OS_CRITICAL_ENTER();       (1)
    OSIdleTaskCtr++;           (2)
    OSIdleTaskStatCtr++;
    OS_CRITICAL_EXIT();
    OSIdleTaskHook();          (3)
  }
}
```

清单 5-4 空闲任务

L5-4(1) 空闲任务是一个“真正的”无限循环，从不调用函数来“等待事件”。这是因为，在大多数处理器上，当“没有事情可做”时，处理器仍然执行指令。当 µC/OS-III 确定没有其他更高优先级的任务可运行时，µC/OS-III 会将 CPU “停放”在空闲任务中。与其有一个什么都不做的空 “for 循环”，不如利用这段 “空闲” 时间来做一些有用的事情。

L5-4(2) 每当空闲任务运行时，两个计数器就会递增。

OSIdleTaskCtr 通常定义为 32 位无符号整数（参见 OS.H）。OSIdleTaskCtr 在 µC/OS-III 初始化时重置一次。OSIdleTaskCtr 用于指示空闲任务中的“活动”。换句话说，如果监视并显示 OSIdleTaskCtr，应该期望看到 0x00000000 到 0xFFFFFFFF 之间的值。OSIdleTaskCtr 递增的速率取决于 CPU 运行应用程序代码的繁忙程度。递增越快，CPU 在应用程序任务中需要完成的工作就越少。





OSStatTaskCtr 也通常定义为 32 位无符号整数（参见 OS.H），由统计任务（稍后描述）使用，以在运行时了解 CPU 利用率。

- F5-4(3) 每次循环时，OS_IdleTask() 会调用 OSIdleTaskHook()，这是一个在所使用处理器的 µC/OS-III 移植中声明的函数。OSIdleTaskHook() 允许 µC/OS-III 移植的实现者在空闲时间执行额外处理。此代码非常重要，不能进行会导致空闲任务“等待事件”的调用。这通常不是问题，因为大多数开发 µC/OS-III 移植的程序员都知道要遵循这条简单规则。

OSIdleTaskHook() 可用于将 CPU 置于低功耗模式以供电池供电的应用使用，或如下面的伪代码所示，仅仅是不浪费能源。但是，这样做意味着 OSStatTaskCtr 无法用于测量 CPU 利用率（稍后描述）。

```
void OSIdleTaskHook (void)
{
/* Place the CPU in low power mode */
}
```

通常，大多数处理器在发生中断时会退出低功耗模式。但是，取决于处理器，中断服务例程（ISR）可能需要写入“特殊”寄存器，以将 CPU 恢复到全速或所需速度。如果 ISR 唤醒了高优先级任务（每个任务的优先级都高于空闲任务），则 ISR 不会立即返回到被中断的空闲任务，而是切换到高优先级任务。当高优先级任务完成工作并等待其事件发生时，µC/OS-III 会引发上下文切换，返回到 OSIdleTaskHook() 中导致 CPU 进入低功耗模式的指令“之后”。随后，OSIdleTaskHook() 返回到 OS_IdleTask()，并导致再次遍历“for 循环”。

## 5-6-2 时钟任务 (OS_TICKTASK())

几乎每个 RTOS 都需要一个名为 Clock Tick 或 System Tick 的周期性时间源，以跟踪时间延迟和超时。µC/OS-III 的时钟滴答处理封装在文件 OS_TICK.C 中。

OS_TickTask() 是由 µC/OS-III 创建的任务，其优先级可由用户通过 µC/OS-III 的配置文件 OS_CFG_APP.H 进行配置（参见 OS_CFG_TICK_TASK_PRIO）。通常，OS_TickTask() 设置为相对较高的优先级。事实上，此任务的优先级设置为略低于最重要任务的优先级。

OS_TickTask() 由 µC/OS-III 用于跟踪等待时间到期的任务，或等待带有超时的内核对象的任务。OS_TickTask() 是一个周期性任务，它等待来自时钟 ISR 的信号（如图 5-8 所示，第 9 章“中断管理”第 165 页有描述）。

![](img/ef2060a572efd7e3a5e73acf821080ba_118_0.png)

图 5-8 时钟 ISR 与时钟任务关系

- F5-8(1) 通常使用硬件定时器，并将其配置为以 10 到 1000 Hz 的速率生成中断（参见 OS_CFG_APP.H 中的 OS_CFG_TICK_RATE）。此定时器通常称为 Tick Timer。实际使用的速率取决于处理器速度、所需的时间分辨率以及处理时钟定时器所允许的开销量等因素。

时钟中断不一定由定时器生成，实际上，它可以来自其他定期源，例如电源线频率（50 或 60 Hz），这些源在长时间内已知相当准确。

- F5-8(2) 假设已启用 CPU 中断，CPU 接受时钟中断，抢占当前任务，并向时钟 ISR 传递控制。时钟 ISR 必须调用 OSTimeTick()（参见 OS_TIME.O），它完成 µC/OS-III 所需的大部分工作。然后，时钟 ISR 清除时钟中断（并可能为下一次中断重新加载定时器）。但是，某些定时器可能需要在调用 OSTimeTick() 之前而不是之后进行处理，如下所示。

```c
void TickISR (void)
{
    OSTimeTick();
    /* Clear tick interrupt source    */
    /* Reload the timer for the next interrupt */
}
```

或，

```c
void TickISR (void)
{
    /* Clear tick interrupt source    */
    /* Reload the timer for the next interrupt */
    OSTimeTick();
}
```

OSTimeTick() 在 OSTimeTick() 的开头调用 OSTimeTickHook()，以便 µC/OS-III 移植开发者在处理时钟中断时能尽快做出反应。

- F5-8(3) OSTimeTick() 调用 µC/OS-III 提供的一个服务，以通知时钟任务并使该任务准备好运行。时钟任务一旦成为最重要的任务就会立即执行。时钟任务可能不会立即运行的原因是，时钟中断可能中断了优先级高于时钟任务的任务，并且在时钟 ISR 完成后，µC/OS-III 将恢复被中断的任务。

- F5-8(4) 当时钟任务执行时，它会遍历所有等待时间到期或正在等待带有超时的内核对象的任务列表。从这一点开始，这将被称为时钟列表。时钟任务将使时钟列表中所有时间或超时已到期的任务准备好运行。下面将解释该过程。

µC/OS-III 可能需要将数百个任务（如果应用程序有那么多任务）放入时钟列表。时钟列表的实现方式是，不需要花费太多 CPU 时间来确定放入时钟列表的任务是否已超时，并可能使这些任务准备好运行。时钟列表的实现如图 5-9 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_120_0.png)

图 5-9 空时钟列表

- F5-9(1) 时钟列表由一个表（OSCfg_TickWheel[]）和一个计数器（OSTickCtr）组成。

- F5-9(2) 该表最多包含 OS_CFG_TICK_WHEEL_SIZE 个条目，这是一个编译时配置值（参见 OS_CFG_APP.H）。条目数量取决于处理器可用的内存（RAM）数量以及应用程序中的最大任务数。OS_CFG_TICK_WHEEL_SIZE 的一个良好起点可能是：#Tasks / 4。建议不要将 OS_CFG_TICK_WHEEL_SIZE 设置为时钟速率的偶数倍。如果时钟速率为 1000 Hz 且应用程序中有 50 个任务，请避免将 OS_CFG_TICK_WHEEL_SIZE 设置为 10 或 20（改用 11 或 23）。实际上，质数是不错的选择。虽然在编译时无法真正规划运行时会发生什么，但理想情况下，表中每个条目等待的任务数量应均匀分布。

- F5-9(3) 表中的每个条目包含三个字段：.NbrEntriesMax、.NbrEntries 和 .FirstPtr。
  - .NbrEntries 表示链接到此表条目的任务数量。
  - .NbrEntriesMax 跟踪表中条目的最高数量。当应用程序代码调用 OSStatReset() 时，此值会被重置。
  - .FirstPtr 包含指向该表位置属于列表的任务双向链表（通过任务 OS_TCB）的指针。

每次时钟 ISR 通知该任务时，计数器由 OS_TickTask() 递增。

当应用程序程序员调用 OSTimeDly() 函数，或当 OSPend() 调用带有非零超时值时，任务会自动插入时钟列表。

## 示例 5-1

使用示例来说明将任务插入时钟列表的过程，假设时钟列表完全为空，OS_CFG_TICK_WHEEL_SIZE 配置为 12，且 OSTickCtr 的当前值为 10，如图 5-10 所示。当调用 OSTimeDly() 时，任务会被放入时钟列表，假设 OSTimeDly() 的调用如下：

```
OSTimeDly(1, OS_OPT_TIME_DLY, &err);
```

参考附录 A 中的 µC/OS-III 参考手册，请注意，此操作指示 µC/OS-III 将当前任务延迟 1 个时钟滴答。由于 OSTickCtr 的值为 10，该任务将休眠，直到 OSTickCtr 达到 11 或在下一个时钟中断时。

任务使用以下公式插入到 OSCfg_TickWheel[] 表中：

```
MatchValue                   = OSTickCtr + dly
Index into OSCfg_TickWheel[] = MatchValue % OS_CFG_TICK_WHEEL_SIZE
```

其中，“dly”是传递给 OSTimeDly() 第一个参数的值（本示例中为 1）。

因此，我们得到以下结果：



```
MatchValue        = 10 + 1
Index into OSCfg_TickWheel[] = (10 + 1) % 12
```

或者，

```
MatchValue        = 11
Index into OSCfg_TickWheel[] = 11
```

由于表格具有“循环”特性（使用表格大小进行的模运算），该表被称为时钟轮（tick wheel），每个条目都是轮中的一个辐条（spoke）。

被延迟任务的 OS_TCB 被插入到 OSCfg_TickWheel[] 的索引 11 处（即轮类比中的辐条 11）。该任务的 OS_TCB 被插入到列表的第一个条目中（即由 OSCfg_TickWheel[11].FirstPtr 指向），并且辐条 11 处的条目数递增（即 OSCfg_TickWheel[11].NbrEntries 将为 1）。请注意，OS_TCB 还链接回 &OSCfg_TickWheel[11]，并且“MatchValue”被放置在 OS_TCB 字段 .TickCtrMatch 中。由于这是在辐条 11 的 tick 列表中插入的第一个任务，.TickNextPtr 和 .TickPrevPtr 均指向 NULL。

![](img/ef2060a572efd7e3a5e73acf821080ba_122_0.png)

图 5-10 将任务插入到 tick 列表中

OSTimeDly() 还会处理其他一些细节。具体来说，该任务将从 µC/OS-III 的就绪列表中移除（如第 6 章“The Ready List”第 131 页所述），因为该任务不再有资格运行（因为它正在等待时间到期）。此外，将调用调度器，因为 µC/OS-III 需要运行下一个最重要的可运行任务。

如果下一个要运行的任务也恰好在下一个 tick 到达“之前”调用 OSTimeDly()，并按如下方式调用 OSTimeDly()：

```
:
OSTimeDly(10, OS_OPT_TIME_DLY, &err);
:
```

µC/OS-III 将按如下方式计算匹配值和辐条号：

- MatchValue = 10 + 13
- OSCfg_TickWheel[] 辐条号 = (10 + 13) % 12

或者，

- MatchValue = 23
- OSCfg_TickWheel[] 辐条号 = 11

“第二个任务”将插入到与图 5-11 所示相同的表项中。共享相同辐条的任务按升序排序，以便剩余时间最少的任务放在列表的头部。

![](img/ef2060a572efd7e3a5e73acf821080ba_124_0.png)

图 5-11 将第二个任务插入到 tick 列表中

当 tick 任务执行时（参见 OS_TickTask() 以及 OS_TICK.C 中的 OS_TickListUpdate()），它开始递增 OSTickCtr 并确定需要处理的表项（即哪个辐条）。然后，如果该条目的列表中有任务（即 .FirstPtr 不为 NULL），将检查每个 OS_TCB 以确定 .TickCtrMatch 值是否“匹配” OSTickCtr，如果是，则从列表中移除 OS_TCB。如果任务仅在等待时间到期，它将被放入就绪列表（稍后描述）。如果任务正在等待某个对象，不仅会从 tick 列表中移除该任务，还会从等待该对象的任务列表中移除它。一旦 OSTickCtr 与任务的 .TickCtrMatch 值不匹配，列表搜索即终止；因为再继续查看列表也没有意义。

请注意，OS_TickTask() 在更新 tick 列表时会在临界区中完成大部分工作。但是，由于列表已排序，临界区有机会相当短。

### 5-6-3 统计任务 (OS_STATTASK())

μC/OS-III 包含一个内部任务，用于提供运行时统计信息，例如总体 CPU 利用率（0 到 100%）、每个任务的 CPU 利用率（0-100%）和每个任务的堆栈使用情况。

统计任务在 μC/OS-III 应用程序中是可选的，其存在由在 OS_CFG.H 中定义的编译时配置常量 OS_CFG_STAT_TASK_EN 控制。具体来说，当 OS_CFG_STAT_TASK_EN 设置为 1 时，代码会包含在构建中。

此外，该任务的优先级以及统计任务堆栈的位置和大小可通过 OS_CFG_APP.H (OS_CFG_STAT_TASK_PRIO) 进行配置。

如果应用程序使用统计任务，则应在 main() 函数中创建的第一个且唯一的应用程序任务中调用 OSStatTaskCPUUsageInit()，如清单 5-5 所示。启动代码在调用 OSSStart() 之前应仅创建一个任务。创建的单个任务当然可以创建其他任务，但只能在调用 OSStatTaskCPUUsageInit() 之后。

```
void main (void)                                (1)
{
    OS_ERR  err;
    ;
    OSInit(&err);                               (2)
    if (err != OS_ERR_NONE) {
        /* Something wasn't configured properly, µC/OS-III not properly initialized */
    }
    /* (3) Create ONE task (we'll call it AppTaskStart() for sake of discussion) */
    OSTaskStart(&err);                          (4)
}

void AppTaskStart (void *p_arg)
{
    OS_ERR  err;
    ;
    /* (5) Initialize the tick interrupt         */
    #if OS_CFG_STAT_TASK_EN > 0
        OSStatTaskCPUUsageInit(&err);           (6)
    #endif
    /* (7) Create other tasks                    */
    while (DEF_ON) {
                                                 */
        /* AppTaskStart() body                   */
    }
}
```

清单 5-5 用于计算 CPU 利用率的正确启动

L5-5(1) C 编译器应启动 CPU 并将其带入 main()，这与大多数 C 应用程序的典型情况相同。

L5-5(2) main() 调用 OSInit() 来初始化 µC/OS-III。假设通过在 OS_CFG_APP.H 中将 OS_CFG_STAT_TASK_EN 设置为 1 来启用统计任务。始终检查 µC/OS-III 返回的错误代码，以确保调用正确。有关可能错误的列表，请参阅 OS_ERR，OS_ERR_???。

L5-5(3) 正如注释所示，示例中创建一个名为 AppTaskStart() 的单个任务（其名称由创建者自行决定）。创建此任务时，赋予其较高的优先级（不要使用优先级 0，因为它为 µC/OS-III 保留）。

通常，µC/OS-III 允许用户在调用 OSSStart() 之前创建所需数量的任务。但是，当使用统计任务来计算总体 CPU 利用率时，有必要仅创建一个任务。

- L5-5(4) 调用 OSSStart() 以让 µC/OS-III 启动最高优先级的任务，该任务应为 AppTaskStart()。此时，应创建四个或五个任务（定时器任务是可选的）：µC/OS-III 创建最多四个任务（OS_IdleTask()、OS_TickTask()、OS_StatTask() 和 OS_TaskTmr()），现在还有 AppTaskStart()。

- L5-5(5) 启动任务随后应配置并启用 tick 中断。这很可能要求用户初始化用于时钟 tick 的硬件定时器，并使其按 OS_CFG_STAT_TASK_RATE（参见 OS_CFG_APP.H）指定的速率中断。此外，Micrium 提供包含基本板级支持包 (BSP) 的示例项目。BSP 初始化 CPU 的许多方面以及 µC/OS-III 所需的周期性时钟源。如果可用，用户可以通过从启动任务调用 BSP_Init() 来利用 BSP 服务。此后，用户无需再进行时钟源初始化。

- L5-5(6) 调用 OSStatTaskCPUUsageInit()。该函数确定 OSStatTaskCtr（参见 OS_IdleTask()）在系统中没有其他任务运行（除了其他 µC/OS-III 任务）时，在 1/OS_CFG_STAT_TASK_RATE 秒内可以计数的最大值。例如，如果系统不包含应用程序任务，且 OSStatTaskCtr 在 1/OS_CFG_STAT_TASK_RATE 秒内从 0 计数到 10,000,000，当添加任务且每隔 1/OS_CFG_STAT_TASK_RATE 秒重新执行测试时，OSStatTaskCtr 不会达到 10,000,000，实际 CPU 利用率按如下方式确定：

```
CPU_Utilization% = (100 - 100x OSStatTaskCtr / OSStatTaskCtr_Max)
```

例如，如果在重新执行测试时 OSStatTaskCtr 达到 7,500,000，则 CPU 有 25% 的时间在运行应用程序任务：

```
25% = (100 - 100x7,500,000 / 10,000,000)
```

- L5-5(7) AppTaskStart() 随后可根据需要创建其他应用程序任务。

如前所述，µC/OS-III 在每个任务的 OS_TCB 中存储任务的运行时统计信息。

OS_StatTask() 还通过调用 OS_TaskStkChk() 计算所有创建任务的堆栈使用情况，并将该函数的返回值（空闲和已用堆栈空间）分别存储在任务 OS_TCB 的 .StkFree 和 .StkUsed 字段中。

### 5-6-4 定时器任务 (OS_TMRTASK())

µC/OS-III 为应用程序程序员提供定时器服务。处理定时器的代码位于 OS_TMR.C 中。

定时器任务在 µC/OS-III 应用程序中是可选的，其存在由在 OS_CFG.H 中定义的编译时配置常量 OS_CFG_TMR_EN 控制。具体来说，当 OS_CFG_TMR_EN 设置为 1 时，代码会包含在构建中。

定时器是递减计数器，当计数器达到零时执行一个操作。该操作由用户通过回调函数提供。回调函数是用户声明并在定时器过期时被调用的函数。因此，回调可用于打开或关闭灯光、电机，或执行所需的任何操作。重要的是要注意，回调函数是从定时器任务的上下文中调用的。应用程序程序员可以创建无限数量的定时器（仅受可用 RAM 大小限制）。定时器管理在第 12 章“Timer Management”第 201 页中有完整描述，应用程序程序员可用的定时器服务在附录 A“µC/OS-III API Reference”第 383 页中有描述。

OS_TmrTask() 是由 µC/OS-III 创建的任务（这假设在 OS_CFG.H 中将 OS_CFG_TMR_EN 设置为 1），其优先级可由用户通过 µC/OS-III 的配置文件 OS_CFG_APP.H（参见 OS_CFG_TMR_TASK_PRIO）进行配置。OS_TmrTask() 通常设置为中等优先级。





OS_TmrTask() 是一个周期性任务，使用与生成时钟滴答相同的中断源。但是，定时器通常以较慢的速率更新（即，通常为 10 Hz），定时器滴答速率在软件中被分频。换句话说，如果滴答速率为 1000 Hz，所需的定时器速率为 10 Hz，则定时器任务将在第 100 个滴答中断时收到信号，如图 5-12 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_129_0.png)

图 5-12 滴答 ISR 与定时器任务关系

## 5-6-5 ISR 处理程序任务 (OS_INTQTASK())

当将 OS_CFG.H 中的编译时配置常量 OS_CFG_ISR_POST_DEFERRED_EN 设置为 1 时，µC/OS-III 会创建一个任务（称为 OS_IntQTask()），负责“推迟”来自 ISR 的 OS 服务 post 调用的操作。

如第 4 章“临界区”（第 77 页）中所述，µC/OS-III 通过禁用/启用中断，或锁定/解锁调度器来管理临界区。如果选择后一种方法（即，将 OS_CFG_ISR_POST_DEFERRED_EN 设置为 1），则从中断调用的 µC/OS-III “post” 函数不得操作就绪列表、挂起列表等内部数据结构。

当 ISR 调用 µC/OS-III 提供的“post”函数之一时，所发布数据的副本和所需目标会被放入一个特殊的“保持”队列中。当所有嵌套 ISR 完成后，µC/OS-III 会上下文切换到 ISR 处理程序任务 (OS_IntQTask())，它会将保持队列中的信息“重新发布”到相应的任务。执行此额外步骤是为了减少否则必要的中断禁用时间，以便从等待列表中移除任务、将其插入就绪列表并执行其他耗时操作。

![](img/ef2060a572efd7e3a5e73acf821080ba_130_0.png)

OS_IntQTask() 由 µC/OS-III 创建，且始终以优先级 0（即最高优先级）运行。如果 OS_CFG_ISR_POST_DEFERRED_EN 设置为 1，则不允许其他任务使用优先级 0。

## 5-7 总结

任务是一个简单的程序，它认为自己独占 CPU。在单 CPU 上，任何给定时间只有一个任务在执行。µC/OS-III 支持多任务，并允许应用程序拥有任意数量的任务。任务的最大数量实际上仅受处理器可用内存（包括代码和数据空间）的限制。

任务可以实现为运行至完成的任务，在任务完成时自行删除，或者更典型地实现为无限循环，等待事件发生并处理这些事件。

需要创建任务。创建任务时，需要指定任务使用的 OS_TCB 地址、任务优先级以及用于任务堆栈的 RAM 区域。任务还可以执行计算（CPU 密集型任务），或管理一个或多个 I/O（输入/输出）设备。

µC/OS-III 最多创建五个内部任务：空闲任务、滴答任务、ISR 处理程序任务、统计任务和定时器任务。空闲任务和滴答任务始终会被创建，而统计任务和定时器任务是可选的。

# 第 6 章

## 就绪列表

准备执行的任务会被放入就绪列表。就绪列表由两部分组成：一个包含就绪优先级的位图和一个包含所有就绪任务指针的表格。

## 6-1 优先级

图 5-1 至 5-3 显示了就绪优先级的位图。表格的“宽度”取决于数据类型 CPU_DATA（参见 CPU.H），可以是 8 位、16 位或 32 位。宽度取决于所使用的处理器。

µC/OS-III 允许最多有 OS_CFG_PRIO_MAX 个不同的优先级（参见 OS_CFG.H）。在 µC/OS-III 中，较低的优先级数字对应较高的优先级。因此，优先级 0 是最高优先级。优先级 OS_CFG_PRIO_MAX-1 是最低优先级。µC/OS-III 将最低优先级唯一分配给空闲任务。不允许其他任务在此优先级上。如果在给定优先级上有可运行的任务，则其对应的位在位图表中被置位（即，1）。请注意，在图 5-1 至 5-3 中，“优先级”从左到右编号，并且随着表格索引的增加，优先级增加（即向较低优先级移动）。选择此顺序是为了能够使用一种称为“计数前导零”（CLZ）的特殊指令，该指令在许多现代处理器上都可用。该指令大大加快了确定最高优先级的过程。

![](img/ef2060a572efd7e3a5e73acf821080ba_133_0.png)

图 6-1 CPU_DATA 声明为 CPU_INT08U

![](img/ef2060a572efd7e3a5e73acf821080ba_134_0.png)

图 6-2 CPU_DATA 声明为 CPU_INT16U

![](img/ef2060a572efd7e3a5e73acf821080ba_134_1.png)

图 6-3 CPU_DATA 声明为 CPU_INT32U

OS_PRIO.C 包含设置、清除和搜索位图表的代码。这些函数是 µC/OS-III 的内部函数，并放置在 OS_PRIO.C 中，以便在必要时通过用汇编语言等效的 OS_PRIO.ASM 替换 OS_PRIO.C 来对其进行汇编语言优化。

| 函数 | 描述 |
| :--- | :--- |
| OS_PrioGetHighest() | 查找最高优先级 |
| OS_PrioInsert() | 在位图表中设置与优先级对应的位 |
| OS_PrioRemove() | 在位图表中清除与优先级对应的位 |

表 6-1 优先级访问函数

要确定包含可运行任务的最高优先级，会使用 OS_PrioGetHighest() 扫描位图表，直到找到最低位位置中第一个置位的位为止。该函数的代码如清单 6-1 所示。

```
OS_PRIO OS_PrioGetHighest (void)
{
    CPU_DATA *p_tbl;
    OS_PRIO prio;

    prio = OS_PRIO_BIT0;
    p_tbl = &OSPrioTbl[0];
    while (*p_tbl == (CPU_DATA)0) {      (1)
        prio += sizeof(CPU_DATA) * 8u;   (2)
        p_tbl++;
    }
    prio += (OS_PRIO)CPU_CntLeadZeros(*p_tbl);   (3)
    return (prio);
}
```

清单 6-1 查找最高优先级

L6-1(1) OS_PrioGetHighest() 从 OSPrioTbl[] 扫描表格，直到找到非零项。循环始终会终止，因为由于空闲任务的存在，表格中始终会有非零项。

L6-1(2) 每次找到零项时，我们会移动到下一个表项，并按每个表项的宽度（以位数计）递增“prio”。如果每个表项宽 32 位，则“prio”将递增 32。

L6-1(3) 一旦找到第一个非零项，只需将该项的“前导零”数相加，并将优先级返回给调用者。计算零的数量是 CPU 特定的函数，因此如果特定 CPU 具有内置的 CLZ 指令，则由 CPU 移植的实现者来利用此功能。如果所使用的 CPU 不提供该指令，则必须在 C 中实现该功能。

函数 CPU_CntLeadZeros() 只需计算 CPU_DATA 项中从左边（即最高有效位）开始有多少个零。例如，假设为 32 位，0xF0001234 产生 0 个前导零，而 0x007F01234 产生 8 个前导零。

乍一看，遍历表格的线性路径可能似乎效率低下。但是，如果优先级数量保持较低，搜索速度相当快。事实上，有几种优化方法可以简化搜索。例如，如果使用 32 位处理器，并且满足于将不同优先级的数量限制为 64，则上述代码可以如清单 6-2 所示进行优化。事实上，某些处理器具有内置的“计数前导零”指令，因此代码可以只用几行汇编语言编写。请记住，在 µC/OS-III 中，64 个优先级并不意味着用户被限制为 64 个任务，因为在 µC/OS-III 中，在给定优先级上可以有任意数量的任务。

```
OS_PRIO OS_PrioGetHighest (void)
{
    OS_PRIO prio;

    if (OSPrioTbl[0] == (OS_PRIO_BITMAP)0) {
        prio = OS_CntLeadingZeros(OSPrioTbl[0]);
    } else {
        prio = OS_CntLeadingZeros(OSPrioTbl[1]) + 32;
    }

    return (prio);
}
```

清单 6-2 在 64 个级别内查找最高优先级





## 6-2 就绪列表

准备运行的任务被放置在就绪列表中。如图 6-1 所示，就绪列表是一个包含 OS_CFG_PRIO_MAX 个条目的数组（OSRdyList[]），每个条目由数据类型 OS_RDY_LIST 定义（参见 OS.H）。OS_RDY_LIST 条目包含三个字段：.Entries、.TailPtr 和 .HeadPtr。

.Entries 包含就绪列表中对应条目优先级别上的可运行任务数量。如果在给定优先级别上没有可运行的任务，则 .Entries 设置为零（0）。

.TailPtr 和 .HeadPtr 用于创建特定优先级别上所有就绪任务的双向链表。.HeadPtr 指向列表的头部，.TailPtr 指向列表的尾部。

数组的“索引”是与任务关联的优先级别。例如，如果在优先级别 5 创建了一个任务，那么如果该任务准备运行，它将被插入到 OSRdyList[5] 中。

表 6-2 显示了 µC/OS-III 用于操作就绪列表中条目的函数。这些函数是 µC/OS-III 内部的，应用程序代码绝不能调用它们。

| 函数 | 描述 |
| --- | --- |
| OS_RdyListInit() | 将就绪列表初始化为“空”（参见图 6-4） |
| OS_RdyListInsert() | 将 TCB 插入就绪列表 |
| OS_RdyListInsertHead() | 在列表头部插入 TCB |
| OS_RdyListInsertTail() | 在列表尾部插入 TCB |
| OS_RdyListMoveHeadToTail() | 将 TCB 从列表头部移动到尾部 |
| OS_RdyListRemove() | 从就绪列表中移除 TCB |

表 6-2 就绪列表访问函数

![](img/ef2060a572efd7e3a5e73acf821080ba_138_0.png)

图 6-4 空就绪列表

假设所有内部 µC/OS-III 任务均已启用，图 6-5 显示了调用 OSInit()（即 µC/OS-III 初始化）后就绪列表的状态。假设每个 µC/OS-III 任务都有唯一的优先级。使用 µC/OS-III 时，情况不一定如此。

- F6-4(1) OSRdyList[OS_CFG_PRIO_MAX-1] 中只有一个条目，即空闲任务。
- F6-4(2) 列表指向 OS_TCB。仅显示 TCB 的相关字段。.PrevPtr 和 .NextPtr 用于形成与同一优先级别任务关联的 OS_TCB 双向链表。对于空闲任务，这些字段始终指向 NULL。
- F6-4(3) 当 OS_CFG.H 中 OS_CFG_ISR_DEFERRED_EN 设置为 1 时，优先级 0 保留给 ISR 处理程序任务。在这种情况下，这是唯一可以在优先级 0 上运行的任务。

![](img/ef2060a572efd7e3a5e73acf821080ba_139_0.png)

- F6-5(1) 如图所示，时钟任务和其他两个可选任务各自拥有独立的优先级别，µC/OS-III 允许用户在同一优先级别上拥有多个任务，因此任务可以按图所示设置。通常，将时钟任务的优先级设置得高于定时器任务，并将定时器任务的优先级设置得高于统计任务。
- F6-5(2) 当给定优先级别上只有一个 TCB 时，尾指针和头指针都指向同一个 TCB。

## 6-3 将任务添加到就绪列表

任务通过多个 µC/OS-III 服务添加到就绪列表中。最明显的服务是 OSTaskCreate()，它始终创建处于就绪运行状态的任务，并将任务添加到就绪列表。如图 6-6 所示，在创建任务并指定就绪列表中该优先级别上已存在任务（本示例中为两个）的优先级别时，OSTaskCreate() 会将新任务插入到该优先级别任务列表的末尾。

![](img/ef2060a572efd7e3a5e73acf821080ba_140_0.png)

- F6-6(1) 在调用 OSTaskCreate() 之前（在本示例中），优先级别“prio”的就绪列表中已有两个任务。
- F6-6(2) 将一个新 TCB 传递给 OSTaskCreate()，µC/OS-III 初始化了该 TCB 的内容。
- F6-6(3) OSTaskCreate() 调用 OS_RdyListInsertTail()，该函数通过设置四个指针将新 TCB 链接到就绪列表，并递增 OSRdyList[prio] 的 .Entries 字段。图 6-6 中未显示的是，OSTaskCreate() 还会调用 OS_PrioInsert() 以在位图表中设置位。当然，由于该优先级别上列表中已有条目，此操作并非必要。不过，OS_PrioInsert() 是一个非常快速的调用，因此不应影响性能。

将新 TCB 添加到列表末尾的原因是，列表的当前头部可能是任务创建者，在相同优先级别上，没有理由让新任务成为下一个运行的任务。事实上，如果当前任务处于相同优先级别，则被设为就绪的任务将插入到列表尾部。但是，如果任务被设为就绪的优先级别与当前任务不同，则它将插入到列表头部。

## 6-4 总结

µC/OS-III 支持任意数量的不同优先级别。然而，256 个不同的优先级别应足以满足最复杂的应用需求，大多数系统不需要超过 64 个级别。

就绪列表由两个数据结构组成：一个用于跟踪哪个优先级别处于就绪状态的位图表，以及一个包含每个优先级别上所有就绪任务列表的表。

具有“计数前导零”指令的处理器可以加速用于确定最高优先级任务的表查找过程。

# 第 7 章
调度

调度器（也称为分发器）是 µC/OS-III 的一部分，负责确定下一个运行哪个任务。µC/OS-III 是一个抢占式、基于优先级的内核。每个任务根据其重要性被分配一个优先级。每个任务的优先级取决于应用程序，µC/OS-III 支持同一优先级别上的多个任务。

抢占式一词的意思是，当发生事件，并且该事件使一个更重要的任务准备好运行时，µC/OS-III 会立即将 CPU 控制权交给该任务。因此，当一个任务向更高优先级任务发送信号或消息时，当前任务被挂起，更高优先级任务获得 CPU 控制权。同样，如果中断服务例程（ISR）向更高优先级任务发送信号或消息，当消息处理完成时，被中断的任务保持挂起状态，新的更高优先级任务恢复执行。

## 7-1 抢占式调度

µC/OS-III 使用两种不同的方法处理来自中断的事件发布：直接发布和延迟发布。这些内容将在第 9 章“中断管理”（第 165 页）中详细讨论。从调度角度来看，两种方法的最终结果相同；最高优先级且处于就绪状态的任务将获得 CPU，如图 6-1 和 6-2 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_143_0.png)

- F7-1(1) 低优先级任务正在执行，发生中断。
- F7-1(2) 如果启用了中断，CPU 将向量（即跳转）到负责服务中断设备的 ISR。
- F7-1(3) ISR 服务设备，并向等待服务该设备的更高优先级任务发送信号或消息。该任务因此准备好运行。
- F7-1(4) ISR 完成工作后，向 µC/OS-III 发出服务调用。
- F7-1(5)
- F7-1(6) 由于存在更重要的可运行任务，µC/OS-III 决定不返回到被中断的任务，而是切换到更重要的任务。有关此工作原理的详细信息，请参见第 8 章“上下文切换”（第 155 页）。

- F7-1(7) F7-1(8) 更高优先级任务服务中断设备，完成后调用 µC/OS-III 请求等待来自该设备的下一个中断。
- F7-1(9) F7-1(10) µC/OS-III 阻塞高优先级任务，直到下一次设备中断。由于设备没有第二次中断，µC/OS-III 切换回原始任务（即被中断的任务）。
- F7-1(11) 被中断的任务在被中断的位置恢复执行。

图 7-2 显示，当配置为延迟发布方法时，µC/OS-III 会执行几个额外步骤。请注意，最终结果相同；高优先级任务抢占低优先级任务。

![](img/ef2060a572efd7e3a5e73acf821080ba_144_0.png)

图 7-2 抢占式调度 – 延迟发布方法





- F-2-1) ISR 服务设备，而不是向任务发送信号或消息，µC/OS-III（通过 POST 调用）将 post 调用放入特殊队列，并使一个优先级非常高的任务（实际上是最高可能优先级）处于就绪状态。此任务称为 ISR 处理程序任务。
- F-2-2) 当 ISR 完成工作时，它会向 µC/OS-III 发出服务调用。
- F-2-3) F-2-4) 由于 ISR 使 ISR 处理程序任务处于就绪状态，µC/OS-III 切换到该任务。
- F-2-5) F-2-6) ISR 处理程序任务随后从消息队列中移除 post 调用并重新发出 post。不过，这次是在任务级别而不是 ISR 级别执行的。执行此额外步骤的原因是尽可能缩短中断禁用时间。有关详细信息，请参见第 165 页的第 9 章“中断管理”。当队列清空时，µC/OS-III 将 ISR 处理程序任务从就绪列表中移除，并切换到收到信号或消息的任务。

## 7-2 调度点

调度发生在调度点，应用程序代码无需做任何特殊处理，因为调度会根据下文描述的条件自动发生。

### 任务向另一个任务发送信号或消息：

当发送信号或消息的任务调用其中一个 post 服务（OS???Post()）时会发生这种情况。调度发生在 OS???Post() 调用的末尾。请注意，如果指定（作为 post 调用的一部分）不调用调度器（即，将选项参数设置为 OS_OPT_POST_NO_SCHED），则不会发生调度。

### 任务调用 OSTimeDly() 或 OSTimeDlyHMSM()：

如果延迟非零，则始终会发生调度，因为调用任务被放入等待时间到期的列表中。一旦任务被插入等待列表，就会发生调度。

### 任务等待事件发生，但事件尚未发生：

当调用其中一个 OS???Pend() 函数时会发生这种情况。任务被放入该事件的等待列表中，如果指定了非零超时，则任务也会被插入等待超时的任务列表中。随后会调用调度器来选择下一个最重要的任务运行。

### 如果任务中止 pend：

任务可以通过调用 OS???PendAbort() 中止另一个任务的等待（即 pend）。当任务从指定内核对象的等待列表中移除时，会发生调度。

### 如果创建任务：

新创建的任务可能比创建任务的任务具有更高的优先级。在这种情况下，会调用调度器。

### 如果删除任务：

终止任务时，如果当前任务被删除，则会调用调度器。

### 如果删除内核对象：

如果删除事件标志组、信号量、消息队列或互斥信号量，且有任务正在等待该内核对象，则这些任务将被设置为就绪状态，并会调用调度器来确定这些任务中是否有任务的优先级高于删除内核对象的任务。

### 任务更改自身或另一个任务的优先级：

当任务更改另一个任务（或自身）的优先级，且该任务的新优先级高于更改优先级的任务时，会调用调度器。

### 任务通过调用 OSTaskSuspend() 挂起自身：

由于调用 OSTaskSuspend() 的任务不再能够执行，必须由另一个任务恢复，因此会调用调度器。

### 任务恢复被 OSTaskSuspend() 挂起的另一个任务：

如果恢复的任务优先级高于调用 OSTaskResume() 的任务，则会调用调度器。

### 所有嵌套 ISR 结束时：

在所有嵌套 ISR 结束时会调用调度器，以确定是否有更重要的任务由某个 ISR 设置为就绪状态。调度实际上由 OSIntExit() 而不是 OSSched() 执行。

### 通过调用 OSSchedUnlock() 解锁调度器：

调度器被锁定后，通过调用 OSSchedUnlock() 解锁。通过调用 OSSchedLock() 锁定调度器。请注意，调度器锁定可以嵌套，并且必须解锁的次数等于锁定的次数。

### 任务通过调用 OSSchedRoundRobinYield() 放弃其时间配额：

这假设任务与同一优先级的其他任务并行运行，并且当前运行的任务决定可以放弃其时间片并让另一个任务运行。

### 用户调用 OSSched()：

应用程序代码可以调用 OSSched() 来运行调度器。只有在调用 OS???Post() 函数并指定 OS_OPT_POST_NO_SCHED 的情况下，这样做才有意义，以便在不在每次 post 时运行调度器的情况下完成多次 post。当然，在上述情况下，最后一次 post 可以是不带 OS_OPT_POST_NO_SCHED 选项的 post。

## 7-3 轮询调度

当两个或多个任务具有相同优先级时，μC/OS-III 允许一个任务运行预定的时间（称为时间片），然后再选择另一个任务。此过程称为轮询调度或时间片轮转。如果任务不需要使用其完整的时间片，它可以自愿放弃 CPU，以便下一个任务可以执行。这称为让出，μC/OS-III 允许用户在运行时启用或禁用轮询调度。

图 7-3 显示了一个时序图，其中任务以相同优先级运行。有三个任务在优先级 "X" 处就绪。为了说明，时间片每第 4 个时钟滴答发生一次。这显示为较深的滴答标记。

![](img/ef2060a572efd7e3a5e73acf821080ba_148_0.png)

图 7-3 轮询调度

- **F7-3(1)** 任务 #3 正在执行。在此期间，会发生时钟中断，但任务 #3 的时间片尚未到期。
- **F7-3(2)** 在第 4 个时钟中断时，任务 #3 的时间片到期。
- **F7-3(3)** µC/OS-III 恢复任务 #1，因为它是优先级 "X" 任务列表中下一个准备运行的任务。
- **F7-3(4)** 任务 #1 执行直到其时间片到期（即，经过四个滴答后）。

这里任务 #3 执行，但决定通过调用 µC/OS-III 函数 OSSchedRoundRobinYield() 放弃其时间片，这会导致优先级 “X” 就绪任务列表中的下一个任务执行。当 µC/OS-III 调度任务 #1 时，发生了一件有趣的事情。它将该任务的时间片重置为四个滴答，以便下次任务将从这一点起四个滴答后到期。

任务 #1 执行其完整的时间片。

µC/OS-III 允许用户通过 OSSchedRoundRobinCfg() 函数在运行时更改时间片（参见第 383 页的附录 A“µC/OS-III API 参考”）。该函数还允许启用/禁用轮询调度，并更改默认时间片。

µC/OS-III 还允许用户按任务指定时间片。一个任务的时间片可以是 1 个滴答，另一个 12 个，另一个 3 个，又一个 7 个，等等。任务的时间片在创建任务时指定。任务的时间片也可以通过函数 OSTaskTimeQuantaSet() 在运行时更改。

## 7-4 调度内部

调度由两个函数执行：OSSched() 和 OSIntExit()。OSSched() 由任务级代码调用，而 OSIntExit() 由 ISR 调用。这两个函数都位于 OS_CORE.C 中。

图 7-1 说明了调度器使用的两组数据结构；即第 6 章第 131 页“就绪列表”中描述的优先级就绪位图和就绪列表。

![](img/ef2060a572efd7e3a5e73acf821080ba_150_0.png)

图 7-4 优先级就绪位图和就绪列表

### 7-4-1 OSSCHED()

任务级调度器 OSSched() 的伪代码如清单 7-1 所示。

```
void OSSched (void)
{
   Disable interrupts;
   if (OSIntNestingCtr > 0) {      (1)
      return;
   }
   if (OSLockNestingCtr > 0) {     (2)
      return;
   }
   Get highest priority ready;     (3)
   Get pointer to OS_TCB of next highest priority task; (4)
   if (OSCTCBHighRdyPrio != OSTCBCurPrio) { (5)
      Perform task level context switch;
   }
   Enable interrupts;
}
```

清单 7-1 OSSched() 伪代码

- L7-1(1) OSSched() 首先确保它不是从 ISR 调用的，因为 OSSched() 是任务级调度器。相反，ISR 必须调用 OSIntExit()。如果 OSSched() 由 ISR 调用，OSSched() 只是返回。
- L7-1(2) 下一步是确保调度器未被锁定。如果代码调用 OSSchedLock()，用户不希望运行调度器，函数只是返回。
- L7-1(3) OSSched() 通过扫描位图 OS PrioTbl[] 来确定最高优先级就绪任务的优先级，如第 6 章第 131 页“就绪列表”中所述。
- L7-1(4) 一旦知道哪个优先级就绪，就索引到 OSRdyList[] 并提取列表头部的 OS_TCB（即 OSRdyList[最高优先级].HeadPtr）。此时，已知要切换到哪个 OS_TCB 以及要保存到哪个 OS_TCB，因为这是调用 OSSched() 的任务。具体来说，OSTCBCurPtr 指向当前任务的 OS_TCB，OSTCBHighRdyPtr 指向要切换到的新 OS_TCB。





L7-1(5) 如果用户不是尝试切换到当前正在运行的同一任务，OSSched() 会调用执行上下文切换的代码（参见第 8 章，“上下文切换”，第 155 页）。然而，正如代码所示，任务级调度器会调用任务级函数来执行上下文切换。

请注意，调度器和上下文切换在中断禁用状态下运行。这是必要的，因为此过程需要是原子的。

## 7-4-2 OSIntExit()

ISR 级调度器 OSIntExit() 的伪代码如清单 7-2 所示。请注意，调用 OSIntExit() 时假设中断已被禁用。

```
void OSIntExit (void)
{
    if (OSIntNestingCtr == 0) {
        return;
    }
    OSIntNestingCtr--;
    if (OSIntNestingCtr > 0) {
        return;
    }
    if (OSchedLockNestingCtr > 0) {
        return;
    }
    Get highest priority ready;
    Get pointer to OS_TCB of next highest priority task;
    if (OSCTXSwHookPtr != OSCtxSwPtr) {
        Perform ISR level context switch;
    }
}
```

清单 7-2 OSIntExit() 伪代码

- L7-2(1) OSIntExit() 首先确保对 OSIntExit() 的调用不会导致 OSIntNestingCtr 回绕。这种情况发生的可能性极小，但不值得冒这个风险。

- L7-2(2) OSIntExit() 在 ISR 结束时调用 OSIntExit() 时递减嵌套计数器。如果所有 ISR 都未嵌套，代码将直接返回。无需运行调度器，因为还有中断需要返回。

- L7-2(3) OSIntExit() 检查调度器是否未被锁定。如果已锁定，OSIntExit() 不会运行调度器，而是直接返回到锁定调度器的被中断任务。

- L7-2(4) 最后，这是最后一个嵌套 ISR（我们正在返回到任务级代码），且调度器未被锁定。因此，我们需要找到需要运行的最高优先级任务。

- L7-2(5) 同样，我们从 OSRdyList[] 中提取最高优先级的 OS_TCB。

- L7-2(6) 如果最高优先级任务不是当前任务，µC/OS-III 将执行 ISR 级上下文切换。ISR 级上下文切换有所不同，因为假设被中断任务的上下文已在 ISR 开始时保存，只需恢复新任务的上下文以供运行。这在第 8 章，“上下文切换”，第 155 页中有描述。

## 7-4-3 OS_SchedRoundRobin()

当任务的时间片用完且存在相同优先级的多个任务时，µC/OS-III 将选择并运行当前优先级下下一个准备运行的任务。OS_SchedRoundRobin() 是用于执行此操作的代码。OS_SchedRoundRobin() 由 OSTimeTick() 或 OS_IntQTask() 调用。OS_SchedRoundRobin() 位于 OS_CORE.C 中。

当选择直接发布方法时，OS_SchedRoundRobin() 由 OSTimeTick() 调用（参见第 9 章，“中断管理”，第 165 页）。当选择延迟发布方法时，OS_SchedRoundRobin() 由 OS_IntQTask() 调用，该方法在第 8 章中有描述。

轮询调度器的伪代码如清单 7-3 所示。

```
void OS_SchedRoundRobin (void)
{
    if (OSSchedRoundRobinEn == TRUE) {       (1)
        return;
    }
    if (Time quanta counter > 0) {           (2)
        Decrement time quanta counter;
    }
    if (Time quanta counter > 0) {
        return;
    }
    if (Number of OS_TCB at current priority level < 2) { (3)
        return;
    }
    if (OSSchedLockNestingCtr > 0) {         (4)
        return;
    }
    Move OS_TCB from head of list to tail of list;   (5)
    Reload time quanta for current task;     (6)
}
```

清单 7-3 OS_SchedRoundRobin() 伪代码

- L7-3(1) OS_SchedRoundRobin() 首先确保已启用轮询调度。请回顾，要启用轮询调度，必须调用 OSSchedRoundRobinCfg()。

- L7-3(2) 位于运行任务 OS_TCB 内部的时间片计数器将被递减。如果值仍不为零，则 OS_SchedRoundRobin() 返回。

- L7-3(3) 一旦时间片计数器达到零，检查当前优先级下是否有其他准备运行的任务。如果没有，则返回。轮询调度仅适用于同一优先级下有多个任务且任务未在其时间片内完成工作的情况。

- L7-3(4) 如果调度器被锁定，OS_SchedRoundRobin() 也会返回。

- L7-3(5) 接下来，OS_SchedRoundRobin() 将当前任务的 OS_TCB 从就绪列表的头部移动到末尾。

- L7-3(6) 将列表头部任务的时间片加载。每个任务在创建时或通过 OSTaskTimeQuantaSet() 可以指定自己的时间片。如果指定 0，µC/OS-III 将假设默认时间片，该默认时间片对应变量 OSSchedRoundRobinFitTimeQuanta 的值。

## 7-5 SUMMARY

µC/OS-III 是一个抢占式调度器，因此它将始终执行最高优先级且准备运行的任务。

µC/OS-III 允许同一优先级下有多个任务。如果有多个准备运行的任务，µC/OS-III 将在这些任务之间进行轮询。

调度发生在特定的调度点，即应用程序调用 µC/OS-III 函数时。

µC/OS-III 有两个调度器：由任务级代码调用的 OSSched()，以及在每个 ISR 结束时调用的 OSIntExit()。

# Context Switching

当 µC/OS-III 决定运行不同的任务时（参见第 7 章，“调度”，第 141 页），它将当前任务的上下文（通常由 CPU 寄存器组成）保存到当前任务的堆栈中，并恢复新任务的上下文并恢复该任务的执行。此过程称为上下文切换。

上下文切换会增加开销。CPU 拥有的寄存器越多，开销越高。执行上下文切换所需的时间通常由 CPU 必须保存和恢复的寄存器数量决定。

上下文切换代码通常是 µC/OS-III 处理器移植的一部分。移植是指为使 µC/OS-III 适应所需处理器而需要的代码。此代码放置在特殊的 C 和汇编语言文件中：OS_CPU.H、OS_CPU_C.c 和 OS_CPU_A.ASM。第 18 章，“移植 µC/OS-III”，第 343 页，提供了将 µC/OS-III 移植到不同 CPU 架构所需步骤的更多详细信息。

本章将使用虚构 CPU（如图 8-1 所示）以通用术语讨论上下文切换过程。我们的虚构 CPU 包含 16 个整数寄存器（R0 到 R15）、一个独立的 ISR 堆栈指针和一个独立的状态寄存器（SR）。每个寄存器宽 32 位，16 个整数寄存器中的每个都可以保存数据或地址。程序计数器（或指令指针）是 R15，有两个独立的堆栈指针，分别标记为 R14 和 R14'。R14 表示任务堆栈指针（TSP），R14' 表示 ISR 堆栈指针（ISP）。CPU 在服务异常或中断时会自动切换到 ISR 堆栈。任务堆栈可从 ISR 访问（即，在 ISR 中可以将元素压入和弹出到任务堆栈），中断堆栈也可从任务访问。

![](img/ef2060a572efd7e3a5e73acf821080ba_157_0.png)

图 8-1 虚构 CPU

在 µC/OS-III 中，就绪任务的堆栈帧始终设置为仿佛刚刚发生中断且所有处理器寄存器都已保存到其上的样子。任务在创建时进入就绪状态，因此其堆栈帧由软件以类似方式预初始化。使用我们的虚构 CPU，我们假设准备恢复的任务的堆栈帧如图 8-2 所示。

任务堆栈指针指向保存到任务堆栈上的最后一个寄存器。程序计数器和状态寄存器是保存到堆栈上的第一个寄存器。事实上，当发生异常或中断时（假设中断已启用），这些寄存器由 CPU 自动保存，而其他寄存器则由异常处理程序中的软件压入堆栈。堆栈指针（R14）并未实际保存在堆栈上，而是保存在任务的 OS_TCB 中。





中断栈指针指向中断栈的当前栈顶，这是一个不同的内存区域。当 ISR 执行时，处理器使用 R14 作为函数调用和局部参数的栈指针。

![](img/ef2060a572efd7e3a5e73acf821080ba_158_0.png)

图 8-2 就绪任务的 CPU 寄存器堆叠顺序

存在两种类型的上下文切换：一种从任务执行，另一种从 ISR 执行。任务级上下文切换由 OSCtxSw() 中的代码实现，该代码实际上由宏 OS_TASK_SW() 调用。之所以使用宏，是因为有多种方式可以调用 OSCtxSw()，例如软件中断、陷阱指令，或直接调用该函数。

ISR 上下文切换由 OSIntCtxSw() 实现。这两个函数的代码通常用汇编语言编写，并位于名为 OS_CPU_A.ASM 的文件中。

## 8-1 OSCTXSW()

当任务级调度器（OSSched()）确定需要执行新的高优先级任务时，会调用 OSCtxSw()。图 8-3 显示了在调用 OSCtxSw() 之前，若干 µC/OS-III 变量和数据结构的状态。

![](img/ef2060a572efd7e3a5e73acf821080ba_159_0.png)

图 8-3 调用 OSCtxSw() 之前的变量和数据结构

- F8-3(1) OSTCBCurPtr 指向当前正在运行且调用了 OSSched() 的任务的 OS_TCB。
- F8-3(2) OSSched() 通过让 OSTCBHighRdyPtr 指向其 OS_TCB 来找到要运行的新任务。
- F8-3(3) OSTCBHighRdyPtr->StkPtr 指向要运行的新任务的栈顶。
- F8-3(4) 当 µC/OS-III 创建或挂起任务时，它总是保留栈帧，使其看起来就像刚刚发生过中断且所有寄存器都已保存到其中。这表示任务的预期状态，以便可以恢复执行。
- F8-3(5) CPU 的栈指针指向调用了 OSSched() 的任务的栈区域（即 RAM）内。具体取决于 OSCtxSw() 的调用方式，栈指针可能指向 OSCtxSw() 的返回地址。

图 8-4 显示了由 OSCtxSw() 实现的上下文切换所涉及的步骤。

![](img/ef2060a572efd7e3a5e73acf821080ba_160_0.png)

F8-4(1) OSCtxSw() 首先将当前任务的状态寄存器和程序计数器保存到当前任务的栈上。寄存器的保存顺序取决于 CPU 在发生中断时期望栈帧上的寄存器顺序。在此情况下，假设先压入 SR。然后将其余寄存器保存到栈上。

F8-4(2) OSCtxSw() 将 CPU 栈指针的内容保存到被挂起任务的 OS_TCB 中。换句话说，OSTCBCurPtr->StkPtr = R14。

F8-4(3) 然后，OSCtxSw() 使用新任务 OS_TCB 中保存的栈顶加载 CPU 栈指针。换句话说，R14 = OSTCBHighRdyPtr->StkPtr。

F8-4(4) 最后，OSCtxSw() 从新栈中检索 CPU 寄存器内容。程序计数器和状态寄存器通常通过执行中断返回指令同时检索。

## 8-2 OSINTCTXSW()

当 ISR 级调度器（OSIntExit()）确定新的高优先级任务已准备好执行时，会调用 OSIntCtxSw()。图 8-5 显示了在调用 OSIntCtxSw() 之前，若干 µC/OS-III 变量和数据结构的状态。

![](img/ef2060a572efd7e3a5e73acf821080ba_162_0.png)

图 8-5 调用 OSIntCtxSw() 之前的变量和数据结构

µC/OS-III 假设 CPU 寄存器在 ISR 开始时已保存到任务的栈上（参见第 9 章“中断管理”，第 165 页）。因此，请注意 OSTCBCurPtr->StkPtr 包含指向被挂起任务（左侧任务）栈顶指针的指针。OSIntCtxSw() 无需担心保存被挂起任务的 CPU 寄存器，因为这已经完成。

图 8-6 显示了 OSIntCtxSw() 执行的操作，以完成上下文切换的下半部分。这与 OSCtxSw() 下半部分的过程完全相同。

![](img/ef2060a572efd7e3a5e73acf821080ba_163_0.png)

图 8-6 OSIntCtxSw() 执行的操作

- F8-6(1) OSIntCtxSw() 使用新任务 OS_TCB 中保存的栈顶加载 CPU 栈指针。R14 = OSTCBHighRdyPtr->StkPtr。
- F8-6(2) 然后，OSIntCtxSw() 从新栈中检索 CPU 寄存器内容。程序计数器和状态寄存器通常通过执行中断返回指令同时检索。

## 8-3 SUMMARY

上下文切换包括保存一个任务的上下文（即 CPU 寄存器）并恢复新的、更高优先级任务的上下文。

当由任务级代码发起上下文切换时，要切换到的新任务由 OSSched() 确定；当由 ISR 发起时，由 OSIntExit() 确定。

OSCtxSw() 为 OSSched() 执行上下文切换，OSIntCtxSw() 为 OSIntExit() 执行上下文切换。但是，OSIntCtxSw() 只需执行上下文切换的下半部分，因为假设 ISR 在进入 ISR 时已保存 CPU 寄存器。

# Interrupt Management

_中断_ 是一种硬件机制，用于通知 CPU 发生了异步事件。当中断被识别时，CPU 会保存其部分（或全部）上下文（即寄存器），并跳转到一个称为 _中断服务例程_（ISR）的特殊子程序。ISR 处理该事件，并且在 ISR 完成后，程序要么返回到被中断的任务，要么（如果 ISR 使更高优先级任务准备好运行）返回到最高优先级任务。

中断允许微处理器在事件发生时（即异步地）处理事件，从而防止微处理器不断 _轮询_（查看）事件以查看其是否发生。与轮询模式相比，使用中断模式对事件的任务级响应通常更好，但可能会以增加中断延迟为代价。微处理器允许通过两条特殊指令来忽略或识别中断：分别为禁用中断和启用中断。

在实时环境中，应尽可能少地禁用中断。禁用中断会影响中断延迟，可能导致中断丢失。

处理器通常允许中断嵌套，这意味着在服务一个中断时，处理器会识别并服务其他（更重要）中断。

实时内核最重要的规格之一是中断禁用的最大时间。这称为 _中断禁用时间_。所有实时系统都会禁用中断来操作代码的关键部分，并在关键部分完成后重新启用中断。中断禁用时间越长，中断延迟越高。

_中断响应_ 定义为从接收中断到开始执行处理中断的用户代码之间的时间。中断响应时间包括处理中断所涉及的全部开销。通常，在执行用户代码之前，处理器的上下文（CPU 寄存器）会保存到栈上。

中断恢复定义为处理器返回到被中断代码所需的时间，或者如果 ISR 使此类任务准备好运行，则返回到更高优先级任务所需的时间。

任务延迟定义为从中断发生到任务级代码恢复执行所需的时间。

## 9-1 HANDLING CPU INTERRUPTS

当今市场上有许多流行的 CPU 架构，大多数处理器通常处理来自众多来源的中断。例如，UART 接收一个字符，以太网控制器接收一个数据包，DMA 控制器完成数据传输，模数转换器（ADC）完成模拟转换，定时器超时，等等。

在大多数情况下，中断控制器会捕获呈现给处理器的所有不同中断，如图 9-1 所示（请注意，“CPU 中断使能/禁用”通常是 CPU 的一部分，但此处单独显示以便于说明）。

中断设备向中断控制器发出信号，然后由中断控制器对中断进行优先级排序，并将最高优先级的中断提交给 CPU。

![](img/ef2060a572efd7e3a5e73acf821080ba_167_0.png)

图 9-1 中断控制器

现代中断控制器具有内置智能，使用户能够对中断进行优先级排序、记住哪些中断仍在挂起，并且在许多情况下，由中断控制器直接将 ISR 的地址（也称为向量地址）提供给 CPU。





如果禁用了“全局”中断（即图 9-1 中的开关），CPU 将忽略来自中断控制器的请求，但这些请求将由中断控制器保持挂起，直到 CPU 重新启用中断。

CPU 使用以下两种模型之一处理中断：

- 1 所有中断都向量到单个中断处理程序。
- 2 每个中断都直接向量到一个中断处理程序。

在讨论这两种方法之前，了解 µC/OS-III 如何处理 CPU 中断非常重要。

## 9-2 典型的 µC/OS-III 中断服务例程 (ISR)

µC/OS-III 要求中断服务例程使用汇编语言编写。但是，如果 C 编译器支持内联汇编语言，ISR 代码可以直接放入 C 源文件中。使用 µC/OS-III 时，典型 ISR 的伪代码如清单 9-1 所示。

```
MyISR:
   Disable all interrupts;             (1)
   Save the CPU registers;             (2)
   OSIntNestingCtr++;                  (3)
   if (OSIntNestingCtr == 1) {         (4)
      OSTCBCurPtr->StkPtr = Current task’s CPU stack pointer register value; (5)
   }
   Clear interrupting device;          (6)
   Re-enable interrupts (optional);    (7)
   Call user ISR;                      (8)
   OSIntExit();                        (9)
   Restore the CPU registers;          (10)
   Return from interrupt;              (11)
```

清单 9-1 µC/OS-III 下的 ISR（汇编语言）

- I9-1(1) 如上所述，ISR 通常使用汇编语言编写。MyISR 对应将处理中断设备的处理程序名称。

- I9-1(2) 在继续之前，禁用所有中断非常重要。某些处理器在中断处理程序启动时会禁用中断。其他处理器要求用户如这里所示显式禁用中断。如果处理器支持不同的中断优先级，此步骤可能比较棘手。但是，总有解决问题的方法。

- I9-1(3) 中断处理程序首先要做的是将 CPU 上下文保存到被中断任务的堆栈上。在某些处理器上，这会自动发生。但是，在大多数处理器上，了解如何将 CPU 寄存器保存到任务堆栈非常重要。保存 CPU 的完整“上下文”，如果所用 CPU 配备了浮点单元 (FPU)，这也可能包括 FPU 寄存器。

某些 CPU 还会自动切换到一个专用堆栈来仅处理中断（即中断堆栈）。这通常是有益的，因为它避免占用宝贵的任务堆栈空间。但是，对于 µC/OS-III，被中断任务的上下文需要保存到该任务的堆栈上。

如果处理器没有用于处理 ISR 的专用堆栈指针，则可以在软件中实现一个。具体来说，进入 ISR 时，只需保存当前任务堆栈，切换到专用 ISR 堆栈，并在 ISR 完成后切换回任务堆栈。当然，这意味着需要编写额外的代码，但好处是巨大的，因为不需要在任务堆栈上分配额外空间来容纳包括中断嵌套在内的最坏情况中断堆栈使用量。

- I9-1(4) 接下来，要么调用 OSIntEnter()，要么在汇编语言中简单地递增变量 OSIntNestingCtr。这通常非常容易，并且比调用 OSIntEnter() 更高效。顾名思义，OSIntNestingCtr 用于跟踪中断嵌套级别。

- I9-1(5) 如果这是第一个嵌套中断，请将被中断任务的堆栈指针当前值保存到其 OS_TCB 中。全局指针 OSTCBCurPtr 方便地指向被中断任务的 OS_TCB。OS_TCB 中的第一个字段是保存堆栈指针的位置。换句话说，OSTCBCurPtr->StkPtr 正好位于 OS_TCB 的偏移量 0 处（这大大简化了汇编语言）。

- I9-1(6) 此时，清除中断设备，以便在其准备好之前不再产生另一个中断。用户不希望在重新启用中断时设备产生相同的中断（请参阅下一步）。但是，大多数人会推迟清除源，并更喜欢在“C”语言的用户 ISR 处理程序中执行该操作。

- I9-1(7) 此时，如果开发者希望支持嵌套中断，则可以安全地重新启用中断。此步骤是可选的。

- I9-1(8) 此时，可以将进一步的处理推迟到从汇编语言调用的 C 函数中。如果 ISR 处理程序中有大量处理工作，这尤其有用。但是，作为一般规则，应尽可能缩短 ISR。事实上，最好是简单地向任务发送信号或消息，并让任务处理服务中断设备的详细信息。

ISR 必须调用以下函数之一：OSSemPost()、OSTaskSemPost()、OSFlagPost()、OSQPost() 或 OSTaskQPost()。这是必要的，因为 ISR 将通知任务，该任务将服务中断设备。这些是仅能从 ISR 中调用的函数，用于向任务发送信号或消息。但是，如果 ISR 不需要调用这些函数之一，请考虑将 ISR 编写为“短中断服务例程”，如下一节所述。

- I9-1(9) 完成 ISR 时，用户必须调用 OSIntExit() 来告知 µC/OS-III ISR 已完成。OSIntExit() 只是递减 OSIntNestingCtr，如果 OSIntNestingCtr 变为 0，这表明 ISR 将返回到任务级代码（而不是先前被中断的 ISR）。µC/OS-III 需要确定是否有更高优先级的任务需要运行，因为某个嵌套 ISR。换句话说，ISR 可能已向等待此信号或消息的更高优先级任务发送信号或消息。在这种情况下，µC/OS-III 将上下文切换到这个更高优先级任务，而不是返回到被中断的任务。在后一种情况下，OSIntExit() 并不实际返回，而是采取不同的路径。

- I9-1(10) 如果 ISR 向比被中断任务优先级更低的任务发送了信号或消息，OSIntExit() 将返回。这意味着被中断任务仍然是最高优先级的运行任务，恢复先前保存的寄存器非常重要。

- I9-1(11) ISR 执行从中断返回，从而恢复被中断的任务。

注意：从这一点开始，(1) 到 (6) 将被称为 ISR 前言，(9) 到 (11) 将被称为 ISR 后言。

## 9-3 短中断服务例程 (ISR)

上述序列假设 ISR 向任务发送信号或消息。但是，在许多情况下，ISR 可能不需要通知任务，可以简单地在 ISR 内部完成所有工作（假设可以快速完成）。在这种情况下，ISR 将如清单 9-2 所示。

```
MyShortISR:                 (1)
  Save enough registers as needed by the ISR;   (2)
  Clear interrupting device;                    (3)
  DO NOT re-enable interrupts;                  (4)
  Call user ISR;                                (5)
  Restore the saved CPU registers;              (6)
  Return from interrupt;                        (7)
```

清单 9-2 带有 µC/OS-III 的短 ISR

- I9-2(1) 如上所述，ISR 通常使用汇编语言编写。MyShortISR 对应将处理中断设备的处理程序名称。

- I9-2(2) 此处，根据需要保存足够的寄存器以处理 ISR。

- I9-2(3) 用户可能希望清除中断设备，以防止 ISR 返回后再次产生相同的中断。

- I9-2(4) 此时不要重新启用中断，因为另一个中断可能会进行 µC/OS-III 调用，强制上下文切换到更高优先级任务。这意味着上述 ISR 将完成，但要在更晚的时候。

- I9-2(5) 现在在汇编语言中处理中断设备，或在必要时调用 C 函数。

- I9-2(6) 完成后，只需恢复保存的 CPU 寄存器。

- I9-2(7) 执行从中断返回以恢复被中断的任务。

如上所述，短 ISR 应该是例外而不是规则，因为 µC/OS-III 无法知道这些 ISR 何时发生。

## 9-4 所有中断都向量到一个共同位置

尽管大多数设计中都有中断控制器，但某些 CPU 仍然向量到一个共同的中断处理程序，ISR 查询中断控制器以确定中断源。乍一看，这可能似乎很愚蠢，因为大多数中断控制器都能强制 CPU 直接跳转到正确的中断处理程序。然而，事实证明，对于 µC/OS-III，让中断控制器向单个 ISR 处理程序发送向量，比为每个源向量到唯一的 ISR 处理程序更容易。清单 9-3 描述了当中断控制器强制 CPU 向量到单个位置时要执行的事件序列。

```
An interrupt occurs;                                          (1)
The CPU vectors to a common location;                       (2)
The ISR code performs the "ISR prologue"                    (3)
The C handler code performing the following:                (4)
   while (there are still interrupts to process) {          (5)
      Get vector address from interrupt controller;
      Call interrupt handler;
   }
The "ISR epilogue" is executed;                             (6)
```

清单 9-3 所有中断的单个中断向量





- 19-3(1) 任何设备都会产生中断。中断控制器会激活 CPU 上的中断引脚。如果在第一个中断之后还有其他中断发生，中断控制器会将它们锁存并正确地对中断进行优先级排序。

- 19-3(2) CPU 将向量到单个中断处理程序地址。换句话说，所有中断都将由这一个中断处理程序处理。

- 19-3(3) 执行先前描述的 µC/OS-III 所需的“ISR 前序”代码。这确保所有 ISR 都能够进行 µC/OS-III“发布”调用。

- 19-3(4) 调用一个 µC/OS-III C 处理程序，它将继续处理 ISR。这使得代码更易于编写（和阅读）。请注意，中断未重新启用。

- 19-3(5) µC/OS-III C 处理程序随后会询问中断控制器，并向其提问：“是谁导致了中断？”中断控制器将以一个数字（1 到 N）或中断设备的中断处理程序地址作为响应。当然，µC/OS-III C 处理程序知道如何处理特定的中断控制器，因为 C 处理程序是专门为该控制器编写的。

如果中断控制器提供 1 到 N 之间的数字，C 处理程序只需将此数字用作索引，查找一个表（位于 ROM 或 RAM 中），该表包含服务中断设备的中断服务例程地址。RAM 表便于在运行时更改中断处理程序。然而，对于许多嵌入式系统，该表也可能位于 ROM 中。

如果中断控制器以中断服务例程的地址作为响应，C 处理程序只需调用此函数。

在上述两种情况下，所有中断处理程序都需要按如下方式声明：

```
void MyISRHandler (void);
```

每个可能的中断源都有一个这样的处理程序（显然，每个都有一个唯一的名称）。

当没有其他需要服务的中断设备时，“while”循环终止。

- 19-3(6) 执行 µC/OS-III“ISR 后序”以查看是否需要返回被中断的任务，或切换到更重要的任务。

有几个值得注意的有趣点：

- 如果在 C 处理程序有机会查询中断控制器之前，另一个设备导致了中断，那么中断控制器很可能会捕获该中断。事实上，如果第二个设备恰好是高优先级中断设备，它很可能会首先得到服务，因为中断控制器会对中断进行优先级排序。

- 循环不会在所有挂起的中断都得到服务之前终止。这类似于允许嵌套中断，但更好，因为不需要重新执行 ISR 前序和后序。

此方法的缺点是，在另一个已经开始服务的中断之后发生的高优先级中断必须等待该中断完成后才能得到服务。因此，任何中断的延迟，无论优先级如何，都可能长达处理最长中断所需的时间。

## 9-5 每个中断向量到唯一位置

如果中断控制器直接向量到适当的中断处理程序，则每个 ISR 都必须按第 9-2 节“典型的 µC/OS-III 中断服务例程 (ISR)”第 167 页所述，使用汇编语言编写。当然，这会略微使设计复杂化。但是，可以将一个处理程序中的大部分代码复制并粘贴到另一个处理程序中，只需更改特定于实际设备的部分即可。

如果中断控制器允许用户查询其中断源，则可以通过将所有向量都设置为指向同一位置，来模拟所有中断向量到同一位置的模式。然而，大多数向量到唯一位置的中断控制器不允许用户查询其中断源，因为根据定义，为所有中断设备提供唯一向量应该不是必需的。

## 9-6 直接和延迟发布方法

µC/OS-III 使用两种不同的方法来处理来自中断的事件发布：直接发布和延迟发布。应用程序中使用的方法是通过更改 OS_CFG.H 中 OS_CFG_ISR_POST_DEFERRED_EN 的值来选择的（这假设您可以访问 µC/OS-III 的源代码）。当设置为 0 时，µC/OS-III 使用直接发布方法；当设置为 1 时，µC/OS-III 使用延迟发布方法。

就应用程序代码和 ISR 而言，这两种方法完全透明。切换这两种方法，除了配置值 OS_CFG_ISR_POST_DEFERRED_EN 之外，无需更改任何内容。当然，更改配置常量将需要重新编译产品和 µC/OS-III。

在解释为何使用其中一种而非另一种之前，让我们先回顾一下它们的区别。

### 9-6-1 直接发布方法

直接发布方法由 µC/OS-II 使用，并在 µC/OS-III 中复制。图 9-2 显示了直接发布过程中发生情况的任务图。

![](img/ef2060a572efd7e3a5e73acf821080ba_175_0.png)

图 9-2 直接发布方法

- F9-2(1) 设备产生一个中断。

- F9-2(2) 负责处理设备的中断服务例程 (ISR) 执行（假设中断已启用）。设备中断通常是任务正在等待的事件。等待此中断发生的任务要么优先级高于被中断任务，要么优先级较低（或相等）。

- F9-2(3) 如果 ISR 使低优先级（或相同优先级）任务准备好运行，那么在 ISR 完成后，µC/OS-III 将返回到被中断任务中断发生的确切位置。

- F9-2(4) 如果 ISR 使高优先级任务准备好运行，µC/OS-III 将上下文切换到新的高优先级任务，因为更重要的任务正在等待此设备中断。

- F9-2(5) 在直接发布方法中，µC/OS-III 必须通过禁用中断来保护临界区，因为这些临界区中的一些可以被 ISR 访问。

上述讨论假设中断已启用且 ISR 能够快速响应中断设备。但是，如果应用程序代码进行 µC/OS-III 服务调用（迟早会这样），则可能会禁用中断。当 OS_CFG_ISR_POST_DEFERRED_EN 设置为 0 时，µC/OS-III 在访问临界区时会禁用中断。因此，直到 µC/OS-III 重新启用中断之前，中断都不会得到响应。当然，已努力尽可能缩短中断禁用时间，但 µC/OS-III 有一些复杂功能会禁用中断的时间比用户希望的更长。

决定是否使用直接发布方法的关键因素通常是 µC/OS-III 中断禁用时间。这相对容易确定，因为用于所用处理器的 µC/OS-III 移植中提供的 µC/CPU 文件包含用于测量最大中断禁用时间的代码。此代码可用于测试目的启用（假设您有源代码），并在准备部署产品时删除。用户通常不希望将测量代码留在生产代码中，以避免引入测量伪物。一旦插桩，让应用程序运行足够长的时间并读取变量 CPU_IntDisMeasMaxRawCnts。该变量的分辨率（以时间计）取决于测量期间使用的定时器。

通过将每个涉及的代码执行时间相加，确定中断延迟、中断响应、中断恢复和任务延迟，如下所示。

- 中断延迟 = 最大中断禁用时间；
- 中断响应 = 中断延迟
  - 向量到中断处理程序
  - ISR 前序；
- 中断恢复 = 处理中断设备
  - 向任务发布信号或消息
  - OSIntExit()
  - OSIntCtxSw();
- 任务延迟 = 中断响应
  - 中断恢复
  - 调度器锁定时间；

µC/OS-III ISR 前序、ISR 后序、OSIntExit() 和 OSIntCtxSw() 的执行时间可以独立测量，并且应该相当恒定。

使用 OS_TS_GET() 测量发布调用的执行时间也应该很容易。

在直接发布方法中，调度器仅在处理定时器时被锁定，因此，如果没有太多短回调同时过期，任务延迟应该很快。参见第 12 章“定时器管理”第 201 页。µC/OS-III 还能够测量调度器被锁定的时间量，从而提供任务延迟。





## 9-6-2 延迟投递方法

在延迟投递方法（OS_CFG_ISR_POST_DEFERRED_EN 设置为 1）中，µC/OS-III 不再通过禁用中断来访问临界区，而是锁定调度器。这样既避免了其他任务访问临界区，又允许中断被识别和服务。在延迟投递方法中，中断几乎从不被禁用。然而，延迟投递方法稍微复杂一些，如图 9-3 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_178_0.png)

图 9-3 延迟投递方法框图

- F9-3(1) 设备产生一个中断。
- F9-3(2) 负责处理设备的中断服务例程（ISR）执行（假设中断已启用）。设备中断是任务正在等待的事件。等待此中断发生的任务优先级可能高于、低于或等于被中断任务。
- F9-3(3) ISR 调用某个投递服务来向任务发送信号或消息。但是，ISR 不执行投递操作，而是将实际的投递调用及其参数排入一个名为中断队列的特殊队列中。然后 ISR 使中断队列处理任务处于就绪状态。该任务是 µC/OS-III 内部任务，始终是最高优先级任务（即优先级 0）。
- F9-3(4) 在 ISR 结束时，µC/OS-III 始终会上下文切换到中断队列处理任务，该任务随后从队列中提取投递命令。我们禁用中断，以防止在队列清空时有另一个中断访问中断队列。随后该任务重新启用中断，锁定调度器，并执行投递调用，仿佛投递始终在任务级别执行一样。这实际上是在任务级别操作临界区。
- F9-3(5) 当中断队列处理任务清空中断队列时，它会使自身不再处于就绪状态，然后调用调度器来确定下一个应运行的任务。如果原始被中断任务仍然是最高优先级任务，µC/OS-III 将恢复该任务。
- F9-3(6) 然而，如果由于投递而使一个更重要的任务处于就绪状态，µC/OS-III 将上下文切换到该任务。

所有这些额外处理都是为了避免在代码临界区期间禁用中断。额外的处理时间仅包括将投递调用和参数复制到队列中、从队列中提取它们以及执行额外的上下文切换。

与直接投递方法类似，可以通过将每个涉及的代码片段的执行时间相加，轻松确定中断延迟、中断响应、中断恢复和任务延迟，如下所示。

```
Interrupt Latency = Maximum interrupt disable time;

Interrupt Response = Interrupt latency
                     + Vectoring to the interrupt handler
                     + ISR prologue;

Interrupt Recovery = Handling of the interrupting device
                     + Posting a signal or a message to the Interrupt Queue
                     + OSIntExit()
                     + OSIntCtxSw() to Interrupt Queue Handler Task;

Task Latency = Interrupt response
+ Interrupt recovery
+ Re-issue the post to the object or task
+ Context switch to task
+ Time scheduler is locked;
```

µC/OS-III ISR 前序、ISR 后序、OSIntExit() 和 OSIntCtxSw() 的执行时间可以独立测量，并且应保持常量。

使用 OS_TS_GET() 也应该可以轻松测量投递调用的执行时间。事实上，在延迟投递方法中，投递调用应该很短，因为它仅涉及将投递调用及其参数复制到中断队列中。

区别在于，在延迟投递方法中，中断禁用时间非常短，因此前三个指标应该很快。然而，任务延迟较高，因为 µC/OS-III 锁定调度器以访问临界区。

## 9-7 直接投递 vs. 延迟投递方法

在直接投递方法中，µC/OS-III 禁用中断以访问临界区。相比之下，在延迟投递方法中，µC/OS-III 锁定调度器以访问相同的临界区。

在延迟投递方法中，µC/OS-III 仍必须禁用中断以访问中断队列。然而，中断禁用时间非常短且相当恒定。

![](img/ef2060a572efd7e3a5e73acf821080ba_181_0.png)

图 9-4 直接投递 vs. 延迟投递方法

如果在应用程序中中断禁用时间至关重要，因为存在非常快的中断源，并且使用直接投递方法时 µC/OS-III 的中断禁用时间不可接受，请使用延迟投递方法。

但是，如果您计划使用表 9-1 中列出的功能，请考虑使用下一节中描述的延迟投递方法。

| 功能 | 原因 |
| :--- | :--- |
| 同一优先级的多个任务 | 虽然这是 µC/OS-III 的重要功能，但同一优先级的多个任务会创建更长的临界区。但是，如果同一优先级的任务只有少数几个，中断延迟将相对较小。如果用户不创建同一优先级的多个任务，建议使用直接投递方法。 |
| 事件标志 第 14 章，“同步”，第 259 页 | 如果多个任务正在等待不同的事件，遍历所有等待事件的任务需要相当多的处理时间，这意味着更长的临界区。如果只有少数任务（大约一到五个）正在等待事件标志组，临界区将足够短，可以使用直接投递方法。 |
| 等待多个对象 第 16 章，“等待多个对象”，第 321 页 | 等待多个对象可能是 µC/OS-III 提供的最复杂的功能，在使用直接投递方法时需要禁用中断相当长的时间。如果等待多个对象，强烈建议使用延迟投递方法。如果应用程序不使用此功能，用户可以选择直接投递方法。 |
| 广播投递调用 参见 OSSemPost() 和 OSPost() 描述。 | µC/OS-III 在处理向多个任务广播投递时会禁用中断。如果不使用广播选项，请使用直接投递方法。请注意，广播仅适用于信号量和消息队列。 |

表 9-1 使用直接投递方法时应避免的 µC/OS-III 功能

## 9-8 时钟滴答（或系统滴答）

基于 µC/OS-III 的系统通常需要一个名为 _时钟滴答_ 或 _系统滴答_ 的周期性时钟源。

一个配置为以 10 到 1000 Hz 的频率产生中断的硬件定时器提供时钟滴答。时钟源也可以通过从交流电源线（通常为 50 或 60 Hz）产生中断来获得。事实上，可以通过检测电源线的零交叉点轻松获得 100 或 120 Hz。

时钟滴答中断可以被视为系统的心跳。该速率特定于应用程序，并取决于该时钟源所需的分辨率。然而，滴答速率越快，对系统施加的开销就越高。

时钟滴答中断允许 µC/OS-III 将任务延迟整数个时钟滴答，并在任务等待事件发生时提供超时。

时钟滴答中断必须调用 `OSTimeTick()`。`OSTimeTick()` 的伪代码如清单 9-4 所示。

```
void OSTimeTick (void)
{
    OSTimeTickHook();                                      (1)

    #if OS_CFG_ISR_POST_DEFERRED_EN > 0u
        Get timestamp;                                     (2)
        Post “time tick” to the Interrupt Queue;
    #else
        Signal the Tick Task;                              (3)
        Run the round-robin scheduling algorithm;          (4)
        Signal the timer task;                             (5)
    #endif
}
```

### 清单 9-4 OSTimeTick() 伪代码

- (1) 时钟滴答 ISR 首先调用钩子函数 `OSTimeTickHook()`。钩子函数允许 µC/OS-III 移植的实现者在发生滴答中断时执行额外处理。同样，滴答钩子可以调用用户定义的滴答钩子，前提是其相应的指针 `OS_AppTickHookPtr` 非 NULL。之所以先调用钩子，是为了让应用程序立即访问此周期性时钟源。这对于以固定间隔读取传感器（不那么受抖动影响）、更新脉冲宽度调制（PWM）寄存器等非常有用。
- (2) 如果 µC/OS-III 配置为使用延迟投递方法，µC/OS-III 将读取当前时间戳，并通过在中断队列中放入适当条目来延迟发出信号给滴答任务的调用。因此，滴答任务将由中断队列处理任务发出信号。





- 19-4(3) 如果 µC/OS-III 配置为直接发布方法，µC/OS-III 会向时钟任务发送信号，以便它可以处理时间延迟和超时。
- 19-4(4) µC/OS-III 运行轮询调度算法，以确定当前任务的时间片是否已过期。
- 19-4(5) 时钟任务也用作定时器的时间基准（参见第 13 章，“资源管理”，第 217 页）。

一个常见的误解是，µC/OS-III 始终需要系统时钟节拍。事实上，许多低功耗应用可能不实现系统时钟节拍，因为维护时钟节拍列表所需的功耗。换句话说，仅仅为了维护系统时钟节拍而不断对产品进行断电和上电是不合理的。由于 µC/OS-III 是一个抢占式内核，除了时钟节拍中断之外的事件可以通过键盘按键或其他方式唤醒处于低功耗模式的系统。没有系统时钟节拍意味着用户不允许在系统调用中使用时间延迟和超时。这是低功耗产品设计者必须做出的决定。

## 9-9 摘要

µC/OS-III 提供用于管理中断的服务。中断服务例程应简短，并向任务发送信号或消息，该任务负责服务中断设备。

简短且不需要向任务发送信号或消息的中断服务例程，不需要这样做。

µC/OS-III 支持向所有中断设备的单个中断服务例程或每个设备的唯一中断服务例程的处理器。

µC/OS-III 支持两种方法：直接发布和延迟发布。直接发布方法假设 µC/OS-III 临界区通过禁用中断来保护。延迟发布方法在 µC/OS-III 访问代码关键部分时锁定调度器。

µC/OS-III 假设存在周期性时间源，用于需要对某些服务进行时间延迟和超时的应用程序。

# 挂起列表（或等待列表）

当任务正在等待信号量被发出信号、互斥信号量被释放、事件标志组被发布或消息队列被发布时，该任务会被放入 *挂起列表*（也称为 *等待列表*）。

| 参见 ... | 用于 ... | 内核对象 |
|---|---|---|
| 第 13 章，“资源管理”，第 217 页 | 信号量 | OS_SEM |
| | 互斥信号量 | OS_MUTEX |
| 第 14 章，“同步”，第 259 页 | 信号量 事件标志 | OS_SEM OS_FLAG_GRP |
| 第 15 章，“消息传递”，第 297 页 | 消息队列 | OS_Q |

表 10-1 具有挂起列表的内核对象

挂起列表类似于 *就绪列表*，不同之处在于，挂起列表跟踪的是等待对象被发布的任务，而不是跟踪可运行的任务。此外，挂起列表按优先级排序；等待该对象的最高优先级任务位于列表头部，等待该对象的最低优先级任务位于列表末尾。

挂起列表是 *OS_PEND_LIST* 类型的数据结构，由三个字段组成，如图 10-1 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_186_0.png)

图 10-1 挂起列表

.NbrEntries
包含挂起列表中当前条目的数量。挂起列表中的每个条目都指向正在等待内核对象被发布的任务。

.TailPtr
指向列表中最后一个任务的指针（即，最低优先级任务）。

.HeadPtr
指向列表中第一个任务的指针（即，最高优先级任务）。

图 10-2 表明，每个使用挂起列表的内核对象在内核对象开头都包含相同的三个字段，我们将其称为 OS_PEND_OBJ。请注意，第一个字段始终是 "Type"，这使 µC/OS-III 知道内核对象是信号量、互斥信号量、事件标志组还是消息队列对象。

![](img/ef2060a572efd7e3a5e73acf821080ba_187_0.png)

图 10-2 某些内核对象开头的 OS_PEND_OBJ

表 10-2 显示，上述每个对象的 "Type" 字段在创建相应对象时初始化为包含四个 ASCII 字符。这允许用户在使用调试器进行内存转储时识别这些对象。

| 内核对象 | 类型 |
|---|---|
| 信号量 | 'S' 'E' 'M' 'A' |
| 互斥信号量 | 'M' 'U' 'T' 'X' |
| 事件标志组 | 'E' 'F' 'L' 'G' |
| 消息队列 | 'Q' 'U' 'E' 'U' |

表 10-2 已初始化 "Type" 字段的内核对象

挂起列表实际上并不指向任务的 OS_TCB，而是指向 OS_PEND_DATA 对象，如图 10-3 所示。此外，当任务被放入挂起列表时，OS_PEND_DATA 结构会动态分配在当前任务的堆栈上。这意味着任务堆栈需要能够为此数据结构分配存储空间。

## OS_PEND_DATA

| OS_PEND_DATA |
| :--- |
| PrevPtr |
| NextPtr |
| TCBPtr |
| PendObjPtr |
| RdyObjPtr |
| RdyMsgPtr |
| RdyMsgSize |
| RdyTS |

图 10-3 挂起数据

.PrevPtr  
指向挂起列表中 OS_PEND_DATA 条目的指针。该指针指向等待内核对象的更高或相同优先级任务。

.NextPtr  
指向挂起列表中 OS_PEND_DATA 条目的指针。该指针指向等待内核对象的更低或相同优先级任务。

.TCBPtr  
指向等待挂起列表的任务的 OS_TCB 的指针。

.PendObjPtr  
指向任务正在挂起的内核对象的指针。换句话说，该指针可以通过使用 OS_PEND_OBJ 作为公共数据结构来指向 OS_SEM、OS_MUTEX、OS_FLAG_GRP 或 OS_Q。

.RdyObjPtr  
指向如果任务实际上正在等待多个内核对象时就绪的内核对象的指针。有关详细信息，请参见第 16 章，“挂起多个对象”，第 321 页。

.RdyMsgPtr 是通过 OSQPost() 发布的消息的指针，如果任务正在挂起多个内核对象。同样，请参见第 16 章，“挂起多个对象”，第 321 页。

.RdyTS 是发布内核对象时的时间戳。当任务挂起多个内核对象时使用此时间戳，如第 16 章，“挂起多个对象”，第 321 页中所述。

图 10-4 展示了当任务被插入挂起列表时，所有数据结构如何相互连接。此图假设有两个任务正在等待信号量。

![](img/ef2060a572efd7e3a5e73acf821080ba_189_0.png)

- F10-4(1) OS_SEM 数据类型包含一个 OS_PEND_OBJ，而 OS_PEND_OBJ 又包含一个 OS_PEND_LIST。挂起列表中的 .NbrEntries 字段表示有两个任务正在等待信号量。
- F10-4(2) 挂起列表的 .HeadPtr 字段指向与等待信号量的最高优先级任务关联的 OS_PEND_DATA 结构。
- F10-4(3) 挂起列表的 .TailPtr 字段指向与等待信号量的最低优先级任务关联的 OS_PEND_DATA 结构。
- F10-4(4) 两个 OS_PEND_DATA 结构又指回 OS_SEM 数据结构。这些指针认为它们指向的是 OS_PEND_OBJ。通过检查 OS_PEND_OBJ 的 .Type 字段，我们知道 OS_PEND_OBJ 是一个信号量。
- F10-4(5) 每个 OS_PEND_DATA 结构指向其各自的 OS_TCB。换句话说，我们知道哪个任务正在挂起信号量。
- F10-4(6) 每个任务又指回 OS_PEND_DATA 结构。
- F10-4(7) 最后，OS_PEND_DATA 结构形成一个双向链表，以便 µC/OS-III 可以轻松地在此列表中添加或删除条目。

虽然这可能看起来很复杂，但第 16 章，“挂起多个对象”，第 321 页中将说明其原理。目前，假设所有链接都是必要的。

表 10-3 显示了 µC/OS-III 用于操作挂起列表中条目的函数。这些函数是 µC/OS-III 内部的，应用程序代码绝不得调用它们。代码位于 OS_CORE.C 中。

| 函数 | 描述 |
| :--- | :--- |
| OS_PendListChangePrio() | 更改挂起列表中任务的优先级 |
| OS_PendListInit() | 初始化挂起列表 |
| OS_PendListInsertHead() | 将 OS_PEND_DATA 插入挂起列表的头部 |
| OS_PendListInsertPrio() | 按优先级顺序将 OS_PEND_DATA 插入挂起列表 |
| OS_PendListRemove() | 从挂起列表中删除多个 OS_PEND_DATA |
| OS_PendListRemove1() | 从挂起列表中删除单个 OS_PEND_DATA |

表 10-3 挂起列表访问函数

## 10-1 摘要

µC/OS-III 使用挂起列表跟踪等待信号量、互斥信号量、事件标志组和消息队列的任务。

挂起列表由 OS_PEND_LIST 类型的数据结构组成。挂起列表进一步封装为名为 OS_PEND_OBJ 的另一种数据类型。

任务不直接链接到挂起列表，而是通过名为 OS_PEND_DATA 的中间数据结构链接，该结构分配在等待内核对象的任务堆栈上。

应用程序代码不得访问挂起列表，因为这些列表是 µC/OS-III 内部的。





# 第 11 章 时间管理

µC/OS-III 为应用程序员提供与时间相关的服务。

在第 9 章“中断管理”（第 165 页）中，已确立 µC/OS-III（如同大多数内核一样）通常要求用户提供一个周期性中断来跟踪时间延迟和超时。这个周期性时间源称为时钟节拍（clock tick），每秒应出现 10 到 1000 次，即赫兹（Hertz）（请参见 OS_CFG_APP.H 中的 OS_CFG_TICK_RATE_HZ）。时钟节拍的实际频率取决于应用程序所需的节拍分辨率。然而，节拍频率越高，开销也越大。

µC/OS-III 提供了一系列用于管理时间的服务，如表 11-1 所示，代码位于 OS_TIME.C 中。

| 函数名 | 操作 |
| :--- | :--- |
| OSTimeDly() | 延迟任务执行“n”个节拍 |
| OSTimeDlyHMSM() | 按用户指定的 HH:MM:SS.mmm 格式延迟任务 |
| OSTimeDlyResume() | 恢复被延迟的任务 |
| OSTimeGet() | 获取节拍计数器的当前值 |
| OSTimeSet() | 将节拍计数器设置为新值 |
| OSTimeTick() | 信号时钟节拍的发生 |

表 11-1 时间服务 API 摘要

应用程序员应参考附录 A“µC/OS-III API 参考”（第 383 页），以获取这些服务的详细描述。

## 11-1 OSTimeDly()

任务调用此函数以挂起执行，直到某段时间到期。在指定时间到期之前，调用函数不会执行。此函数支持三种模式：相对、周期和绝对。

清单 11-1 展示了如何在相对模式下使用 OSTimeDly()。

```
void MyTask (void *p_arg)
{
    OS_ERR err;
    ;
    while (DEF_ON) {
        ;
        OSTimeDly(2,
               OS_OPT_TIME_DLY,
               &err);
        /* Check "err" */
        ;
    }
}
```

清单 11-1 OSTimeDly() - 相对

- L11-1(1) 第一个参数指定从调用函数时开始的延迟时间量（以节拍数计）。例如，如果节拍率（OS_CFG_APP.H 中的 OS_CFG_TICK_RATE_HZ）设置为 1000 Hz，则用户要求将当前任务挂起约 2 毫秒。然而，该值不准确，因为计数从下一个节拍开始，该节拍可能几乎立即发生。这将在稍后解释。

- L11-1(2) 指定 OS_OPT_TIME_DLY 表示用户希望使用“相对”模式。

- L11-1(3) 与大多数 µC/OS-III 服务一样，将返回一个错误返回值。由于所有参数均有效，示例应返回 OS_ERR_NONE。有关可能错误代码的列表，请参阅第 11 章“时间管理”（第 191 页）。

- L11-1(4) 始终检查 µC/OS-III 返回的错误代码。如果“err”不包含 OS_ERR_NONE，则 OSTimeDly() 未执行预期的工作。例如，另一个任务可能通过调用 OSTimeDlyResume() 来移除时间延迟挂起，当 MyTask() 返回时，它并非因为时间已到期而返回。

如上所述，延迟不准确。请参阅图 11-1 及其下方的描述，以了解原因。

![](img/ef2060a572efd7e3a5e73acf821080ba_194_0.png)

图 11-1 OSTimeDly() - 相对

- F11-1(1) 我们收到一个节拍中断，µC/OS-III 服务该 ISR。

- F11-1(2) 在 ISR 结束时，所有高优先级任务（HPT）执行。HPT 的执行时间未知且可能变化。

- F11-1(3) 一旦所有 HPT 执行完毕，µC/OS-III 将运行上面所示的已调用 OSTimeDly() 的任务。为便于讨论，假设该任务是一个低优先级任务（LPT）。

- F11-1(4) 任务调用 OSTimeDly() 并指定以“相对”模式延迟两个节拍。此时，µC/OS-III 将当前任务放入节拍列表中，等待两个节拍到期。在等待时间到期期间，被延迟的任务不消耗 CPU 时间。

- F11-1(5) 下一个节拍发生。如果有 HPT 正在等待这个特定的节拍，µC/OS-III 将在 ISR 结束时调度它们运行。

- F11-1(6) HPT 执行。

- F11-1(7) 下一个节拍中断发生。这是 LPT 正在等待的节拍，µC/OS-III 现在将使其准备好运行。

- F11-1(8) 由于在这个节拍上没有 HPT 需要执行，µC/OS-III 切换到 LPT。

- F11-1(9) 鉴于 HPT 的执行时间，时间延迟并不正好是请求的两个节拍。事实上，几乎不可能获得正好是所需节拍数的延迟。有人可能要求延迟两个节拍，但紧接着调用 OSTimeDly() 后的下一个节拍可能几乎立即发生！想象一下，如果所有 HPT 执行时间更长，并将（3）和（4）进一步向右推，会发生什么。在这种情况下，延迟实际上会显示为一个节拍而不是两个。

OSTimeDly() 还可以使用 OS_OPT_TIME_PERIODIC 选项调用，如清单 11-2 所示。此选项允许延迟任务，直到节拍计数器达到某个周期性匹配值，从而确保时间间隔始终相同，因为它不受 CPU 负载变化的影响。

µC/OS-III 根据所需周期确定 OSTickCtr 的“匹配值”，以判断任务何时需要唤醒。如图 11-2 所示。µC/OS-III 检查以确保，如果计算出的匹配值表示一个已经过去的值，则延迟将为零。

![](img/ef2060a572efd7e3a5e73acf821080ba_196_0.png)

图 11-2 OSTimeDly() - 周期

```
void MyTask (void *p_arg)
{
    OS_ERR err;

    :
    :
    while (DEF_ON) {
        OSTimeDly(                          (1)
            OS_OPT_TIME_PERIODIC,           (2)
            &err);
        /* Check "err" */                    (3)
        :
        :
    }
}
```

清单 11-2 OSTimeDly() - 周期

- L11-2(1) 第一个参数指定任务执行的周期，具体为每四个节拍一次。当然，如果任务是低优先级任务，µC/OS-III 仅根据其优先级相对于其他需要执行的内容来调度和运行该任务。

- L11-2(2) 指定 OS_OPT_TIME_PERIODIC 表示当节拍计数器达到从上次调用起的所需周期时，任务将准备好运行。

- L11-2(3) 您应始终检查 µC/OS-III 返回的错误代码。

相对模式和周期模式可能看起来没有区别，但实际上有区别。在相对模式下，当系统负载很重时，可能会错过一个节拍，偶尔会错过一个或多个节拍。在周期模式下，任务可能仍会稍后执行，但它始终会同步到所需的节拍数。事实上，周期模式是实现时钟的首选模式。

最后，您可以使用绝对模式在上电后固定时间执行特定操作。例如，产品上电 10 秒后关闭灯光。在这种情况下，您将指定 OS_OPT_TIME_MATCH，而“dly”实际上对应您希望达到的 OSTickCtr 的所需值。

总结，当 OSTickCtr 达到以下值时，任务将唤醒：

| "opt" 的值 | 任务在何时唤醒 |
|---|---|
| OS_OPT_TIME_DLY | OSTickCtr + dly |
| OS_OPT_TIME_PERIODIC | OSTCBCurPtr->TickCtrPrev + dly |
| OS_OPT_TIME_MATCH | dly |

### 11-2 OSTimeDlyHMSM()

任务可以调用此函数，以更用户友好的方式指定时间长度来挂起执行，直到某段时间到期。具体来说，以小时、分钟、秒和毫秒（因此为 HMSM）指定延迟。此函数仅在“相对”模式下工作。

清单 11-3 指示如何使用 OSTimeDlyHMSM()。

```
void MyTask (void *p_arg)
{
    OS_ERR err;
    :
    while (DEF_ON) {
        :
        OSTimeDlyHMSM(0,                           (1)
                    0,
                    1,
                    0,
                    OS_OPT_TIME_HMSM_STRICT,       (2)
                    &err);                         (3)
        /* Check "err" */
        :
    }
}
```

清单 11-3 OSTimeDlyHMSM()

- L11-3(1) 前四个参数指定从当前时间点开始的延迟时间量（以小时、分钟、秒和毫秒计）。在上面的示例中，任务应延迟 1 秒。分辨率很大程度上取决于节拍率。例如，如果节拍率（OS_CFG_APP.H 中的 OS_CFG_TICK_RATE_HZ）设置为 1000 Hz，则技术上分辨率为 1 毫秒。如果节拍率为 100 Hz，则当前任务的延迟以 10 毫秒为增量。同样，鉴于此调用的相对性质，实际延迟可能不准确。

- L11-3(2) 指定 OS_OPT_TIME_HMSM_STRICT 验证用户是否严格传递了有效的小时、分钟、秒和毫秒值。有效小时为 0 到 99，有效分钟为 0 到 59，有效秒为 0 到 59，有效毫秒为 0 到 999。





如果指定 OS_OPT_TIME_HMSM_NON_STRICT，该函数将接受几乎任何小时值（0 到 999 之间）、分钟值（0 到 9999 之间）、秒数（任意值，最高 65,535）和毫秒数（任意值，最高 4,294,967,295）。OSTimeDlyHMSM(203, 101, 69, 10000) 可能会被接受。是否合理是另一回事。

将小时限制为 999 的原因是，时间延迟通常使用 32 位值来跟踪时钟滴答。如果时钟频率设置为 1000 Hz，则只能跟踪 4,294,967 秒，相当于 1,193 小时，因此 999 是一个合理的限制。

11-3(3) 与大多数 µC/OS-III 服务一样，用户将收到一个错误返回值。由于所有参数均有效，该示例应返回 OS_ERR_NONE。有关可能错误代码的列表，请参阅第 383 页的附录 A，“µC/OS-III API Reference”。

尽管 µC/OS-III 允许对任务进行非常长的延迟，但实际上不建议长时间延迟任务。除非可以监控延迟的剩余时间，否则无法判断任务是否真正“活着”。最好让任务大约每分钟唤醒一次，并让它“告诉你”它仍然正常。

OSTimeDly() 和 OSTimeDlyHMSM() 通常用于创建周期性任务（定期执行的任务）。例如，可以有一个每 50 毫秒扫描一次键盘的任务，以及另一个每 10 毫秒读取模拟输入的任务，等等。

### 11-3 OSTIMEDLYRESUME()

一个任务可以通过调用 OSTimeDlyResume() 来恢复另一个调用了 OSTimeDly() 或 OSTimeDlyHMSM() 的任务。清单 11-4 展示了如何使用 OSTimeDlyResume()。延迟自身的任务不会知道自己被恢复了，而会认为延迟已过期。因此，请谨慎使用此函数。

```
OS_TCB MyTaskTCB;

void MyTask (void *p_arg)
{
    OS_ERR err;

    :
    :
    while (1) {
        :
        OSTimeDly(10,
                  OS_OPT_TIME_DLY,
                  &err);
        /* Check "err" */
        :
        :
    }
}

void MyOtherTask (void *p_arg)
{
    OS_ERR err;

    :
    :
    while (1) {
        :
        OSTimeDlyResume(&MyTaskTCB,
                        &err);
        /* Check "err" */
        :
        :
    }
}
```

### 11-4 OSTIMESET() AND OSTIMEGET()

µC/OS-III 每次发生时钟中断时都会递增一个滴答计数器。此计数器允许应用程序进行粗略的时间测量，并具有一定的时间概念（上电后）。

OSTimeGet() 允许用户获取滴答计数器的快照。如前一节所示，使用此值可以延迟任务特定数量的滴答，并定期重复此操作而不会丢失时间概念。

OSTimeSet() 允许用户更改滴答计数器的当前值。尽管 µC/OS-III 允许这样做，但建议谨慎使用此函数。

### 11-5 OSTIMETICK()

时钟中断服务例程（ISR）必须在每次发生时钟中断时调用此函数。µC/OS-III 使用此函数来更新其他系统调用上的时间延迟和超时。OSTimeTick() 被视为 µC/OS-III 的内部函数。

### 11-6 总结

µC/OS-III 为应用程序提供服务，以便任务可以为用户定义的时间延迟挂起其执行。延迟可以通过时钟滴答数，或小时、分钟、秒和毫秒来指定。

应用程序代码可以通过调用 OSTimeDlyResume() 来恢复延迟的任务。但是，不建议使用它，因为恢复的任务不会知道自己被恢复了，而会认为延迟已过期。

µC/OS-III 跟踪自上电以来或自 OSTimeSet() 上次更改滴答计数器以来发生的滴答数。应用程序代码可以使用 OSTimeGet() 读取该计数器。

# 第 12 章

定时器管理

µC/OS-III 为应用程序程序员提供定时器服务，处理定时器的代码位于 OS_TMR.C 中。当在 OS_CFG.H 中将 OS_CFG_TMR_EN 设置为 1 时，将启用定时器服务。

定时器是递减计数器，当计数器达到零时会执行一个操作。用户通过回调函数（或简称回调）提供该操作。回调是用户声明的函数，定时器过期时将调用该函数。回调可用于打开或关闭灯光、启动电机或执行其他操作。但是，切勿在回调函数中进行阻塞调用（即，调用 OSTimeDly()、OSTimeDlyHMSM()、OS???Pend() 或任何会导致定时器任务阻塞或被删除的操作）。

定时器在协议栈中很有用（例如重传定时器），也可以用于在预定义间隔轮询 I/O 设备。

应用程序可以拥有任意数量的定时器（仅受可用 RAM 大小限制）。µC/OS-III 中的定时器服务以 OSTmr???() 前缀开头，应用程序程序员可用的服务在附录 A，“µC/OS-III API Reference”第 383 页中有描述。

µC/OS-III 管理的所有定时器的分辨率由配置常量 OS_CFG_TMR_TASK_RATE_HZ 决定，其单位为赫兹（Hz）。因此，如果定时器任务（稍后描述）的速率设置为 10，则所有定时器的分辨率均为 1/10 秒（后续图表中的滴答）。事实上，这是定时器任务的典型推荐值。定时器应以“粗粒度”使用。

µC/OS-III 提供多种服务来管理定时器，如表 12-1 所示。

| 函数名 | 操作 |
|---|---|
| OSTmrCreate() | 创建并指定定时器的操作模式。 |
| OSTmrDel() | 删除定时器。 |
| OSTmrRemainGet() | 获取定时器过期前的剩余时间。 |
| OSTmrStart() | 启动（或重新启动）定时器。 |
| OSTmrStateGet() | 获取定时器的当前状态。 |
| OSTmrStop() | 停止定时器的倒计时过程。 |

定时器在使用前需要先创建。通过调用 OSTmrCreate() 创建定时器，并根据定时器的运行方式为此函数指定若干参数。一旦指定了定时器操作，除非删除并重新创建定时器，否则无法更改其操作模式。OSTmrCreate() 的函数原型如下，供快速参考：

```
void OSTmrCreate (OS_TMR        *p_tmr,
                 CPU_CHAR      *p_name,
                 OS_TICK       dly,
                 OS_TICK       period,
                 OS_OPT        opt,
                 OS_TMR_CALLBACK_PTR p_callback,
                 void          *p_callback_arg,
                 OS_ERR        *p_err);
```

创建后，定时器可以根据需要多次启动（或重新启动）和停止。定时器可以以三种模式之一创建：单次触发、周期性（无初始延迟）和周期性（带初始延迟）。

## 12-1 单次触发定时器

顾名思义，单次触发定时器将从其初始值开始倒计时，在达到零时调用回调函数，然后停止。图 12-1 显示了此操作的时序图。倒计时通过调用 OSTmrStart() 启动。在延迟完成时，将调用回调函数，前提是在创建定时器时提供了回调函数。完成后，定时器不会执行任何操作，除非通过调用 OSTmrStart() 重新启动，此时过程将重新开始。

通过调用 OSTmrStop() 终止定时器的倒计时过程（在达到零之前）。在这种情况下，指定是否调用回调函数。

![](img/ef2060a572efd7e3a5e73acf821080ba_204_0.png)

图 12-1 单次触发定时器（dly > 0，period == 0）

如图 12-2 所示，在定时器达到零之前通过调用 OSTmrStart() 可以重新触发单次触发定时器。此功能可用于实现看门狗和类似的保护机制。

![](img/ef2060a572efd7e3a5e73acf821080ba_204_1.png)

图 12-2 重新触发单次触发定时器

### 12-2 周期性（无初始延迟）

如图 12-3 所示，定时器可以配置为周期性模式。当倒计时到期时，将调用回调函数，定时器会自动重新加载，并重复该过程。如果在创建定时器时指定延迟为零（即 dly == 0），则启动时，定时器会立即使用“period”作为重新加载值。在倒计时的任何时间点调用 OSTmrStart() 都会重新启动该过程。

![](img/ef2060a572efd7e3a5e73acf821080ba_205_0.png)

图 12-3 周期性定时器（dly == 0，period > 0）

### 12-3 周期性（带初始延迟）

如图 12-4 所示，定时器可以配置为带有与其周期不同的初始延迟的周期性模式。第一次倒计时来自 OSTmrCreate() 调用中传入的“dly”参数，重新加载值为“period”。调用 OSTmrStart() 将重新启动包括初始延迟在内的过程。

![](img/ef2060a572efd7e3a5e73acf821080ba_205_1.png)

图 12-4 周期性定时器（dly > 0，period > 0）





## 12-4 定时器管理内部

### 12-4-1 定时器管理内部 - 定时器状态

图 12-5 显示了定时器的状态图。

任务可以调用 OSTmrStateGet() 来查找定时器的状态。此外，在倒计过程中的任何时候，应用程序代码都可以调用 OSTmrRemainGet() 来查找定时器达到零 (0) 之前还剩多少时间。返回的值以“定时器滴答”表示。如果定时器以 10 Hz 的速率递减，则计数 50 对应 5 秒。如果定时器处于停止状态，则剩余时间将对应初始延迟（一次性或带初始延迟的周期性），或者如果定时器配置为不带初始延迟的周期性，则对应周期。

![](img/ef2060a572efd7e3a5e73acf821080ba_206_0.png)

图 12-5 定时器状态图

- F12-5(1) “未使用”状态是指尚未创建或已“删除”的定时器。换句话说，µC/OS-III 不知道该定时器。
- F12-5(2) 创建定时器或调用 OSTmrStop() 时，定时器将被置于“停止”状态。
- F12-5(3) 调用 OSTmrStart() 时，定时器将被置于运行状态。除非定时器被停止、删除或完成其一次性周期，否则它将保持在该状态。
- F12-5(4) “已完成”状态是一次性定时器在其延迟到期时所处的状态。

### 12-4-2 定时器管理内部 - OS_TMR

定时器是由 OS_TMR 数据类型定义的内核对象（参见 OS.H），如清单 12-1 所示。

µC/OS-III 提供的用于管理定时器的服务在文件 OS_TMR.C 中实现。µC/OS-III 许可证持有者可以访问源代码。在这种情况下，通过在 OS_CFG.H 中将配置常量 OS_CFG_TMR_EN 设置为 1 来在编译时启用定时器服务。

```
typedef struct os_tmr OS_TMR;
(1)
struct os_tmr {
OS_OBJ_TYPE Type; (2)
CPU_CHAR *NamePtr; (3)
OS_TMR_CALLBACK_PTR CallbackPtr; (4)
void *CallbackPtrArg; (5)
OS_TMR *PrevPtr; (6)
OS_TMR *NextPtr; (7)
OS_TICK Match; (8)
OS_TICK Dly; (9)
OS_TICK Period; (10)
OS_OPT Opt; (11)
OS_STATE State; (12)
};
```

- L12-1(1) 在 µC/OS-III 中，所有结构体都被赋予一个数据类型。事实上，所有数据类型都以“OS_”开头且全为大写。声明定时器时，只需使用 OS_TMR 作为用于声明定时器的变量的数据类型。
- L12-1(2) 结构体以“Type”字段开头，这使得 µC/OS-III 能够将其识别为定时器。其他内核对象也会将“Type”作为结构体的第一个成员。如果向函数传递一个内核对象，µC/OS-III 能够确认传递的是正确的数据类型。例如，如果将消息队列（OS_Q）传递给定时器服务（例如 OSTmrStart()），则 µC/OS-III 能够识别出传递了无效对象，并相应地返回错误代码。
- L12-1(3) 每个内核对象都可以赋予一个名称，以便调试器或 µC/Probe 更容易识别。该成员只是一个指向 ASCII 字符串的指针，该字符串假设为 NULL 终止。
- L12-1(4) .CallbackPtr 成员是一个指向函数的指针，该函数在定时器到期时被调用。如果创建定时器并传递了 NULL 指针，则定时器到期时不会调用回调。
- L12-1(5) 如果存在非 NULL 的 .CallbackPtr，则应用程序代码还可以指定在定时器到期时带参数调用回调。这是此次调用中将传递的参数。
- L12-1(6) .NextPtr 和 .PrevPtr 是用于将定时器链接到双向链表中的指针。这些将在后面描述。
- L12-1(7) 当定时器管理器变量 OSTmrTickCtr 达到存储在定时器 .Match 字段中的值时，定时器到期。这也将在后面描述。
- L12-1(8) .Remain 包含定时器到期前剩余的时间量。该值每当定时器任务执行 OS_CFG_TMR_WHEEL_SIZE 次时更新一次（参见 OS_CFG_APP.H，稍后描述）。该值以 1/OS_CFG_TMR_TASK_RATE_HZ 秒的倍数表示（参见 OS_CFG_APP.H）。
- L12-1(9) .Dly 字段包含当定时器配置（即创建）为一次性定时器时的一次性时间，以及定时器创建为周期定时器时的初始延迟。该值以 1/OS_CFG_TMR_TASK_RATE_HZ 秒的倍数表示（参见 OS_CFG_APP.H）。
- L12-1(10) .Period 字段是定时器以周期模式运行时创建的定时器周期。该值以 1/OS_CFG_TMR_TASK_RATE_HZ 秒的倍数表示（参见 OS_CFG_APP.H）。
- L12-1(11) .Opt 字段包含传递给 OSTmrCreate() 的选项。
- L12-1(12) .State 字段表示定时器的当前状态（参见图 12-5）。

即使理解了 OS_TMR 数据类型的内部结构，应用程序代码也绝不应直接访问该数据结构中的任何字段。相反，应始终使用 µC/OS-III 提供的应用程序编程接口（API）。

### 12-4-3 定时器管理内部 - 定时器任务

OS_TmrTask() 是由 µC/OS-III 创建的任务（假设在 OS_CFG.H 中将 OS_CFG_TMR_EN 设置为 1），其优先级可由用户通过 µC/OS-III 的配置文件 OS_CFG_APP.H 进行配置（参见 OS_CFG_TMR_TASK_PRIO）。OS_TmrTask() 通常设置为中等优先级。

OS_TmrTask() 是一个周期性任务，并使用用于生成时钟滴答的相同中断源。但是，定时器通常以较慢的速率更新（即，通常约为 10 Hz），因此，定时器滴答速率在软件中被分频。如果滴答速率为 1000 Hz，所需的定时器速率为 10 Hz，则定时器任务将每 100 个滴答中断被信号一次，如图 12-6 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_210_0.png)

图 12-6 滴答 ISR 与定时器任务的关系

图 12-7 显示了与定时器管理任务相关的时序图。

![](img/ef2060a572efd7e3a5e73acf821080ba_210_1.png)

图 12-7 时序图

- F12-7(1) 滴答 ISR 发生，并假设中断已启用并执行。
- F12-7(2) 滴答 ISR 向滴答任务发信号，表明是时候更新定时器了。
- F12-7(3) 滴答 ISR 终止，但是有更高优先级的任务需要执行（假设定时器任务具有较低优先级）。因此，µC/OS-III 运行更高优先级的任务。
- F12-7(4) 当所有更高优先级的任务都执行完毕后，µC/OS-III 切换到定时器任务，并确定有三个定时器已到期。
- F12-7(5) 第一个定时器的回调被执行。
- F12-7(6) 第二个已到期定时器的回调被执行。
- F12-7(7) 第三个已到期定时器的回调被执行。

有几个值得注意的有趣之处：

- 回调函数的执行在定时器任务的上下文中进行。这意味着应用程序代码需要确保定时器任务有足够的堆栈空间来处理这些回调。
- 回调函数根据它们在定时器列表中被发现的顺序一个接一个地执行。
- 定时器任务的执行时间很大程度上取决于有多少个定时器到期以及每个回调函数执行需要多长时间。由于回调由应用程序代码提供，它们对定时器任务的执行时间有很大影响。
- 定时器回调函数绝不应等待会导致定时器任务延迟过长时间（甚至永久）的事件。
- 回调在调度器锁定的情况下被调用，因此应确保回调尽快执行。

### 12-4-4 定时器管理内部 - 定时器列表

µC/OS-III 可能需要实际维护数百个定时器（如果应用程序需要那么多的话）。定时器列表管理的实现需要确保更新定时器不会占用太多 CPU 时间。定时器列表的工作方式类似于滴答列表，如图 12-8 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_212_0.png)

图 12-8 空定时器列表

- F12-8(1) 定时器列表由一个表（OSCfg_TmrWheel[]）和一个计数器（OSTmrTickCtr）组成。
- F12-8(2) 该表包含最多 OS_CFG_TMR_WHEEL_SIZE 个条目，这是一个编译时配置值（参见 OS_CFG_APP.H）。条目的数量取决于处理器可用的 RAM 量以及应用程序中定时器的最大数量。OS_CFG_TMR_WHEEL_SIZE 的一个良好起点可能是：#Timers/4。不建议将 OS_CFG_TMR_WHEEL_SIZE 设置为定时器任务速率的偶数倍。换句话说，如果定时器任务为 10 Hz，则避免将 OS_CFG_TMR_WHEEL_SIZE 设置为 10 或 100（改用 11 或 101）。另外，对定时器轮大小使用质数。虽然在编译时无法真正规划运行时会发生什么，但理想情况下，表中每个条目等待的定时器数量应均匀分布。




F12-8(3) 表中的每个条目包含三个字段：.NbrEntriesMax、.NbrEntries 和 .FirstPtr。.NbrEntries 指示有多少个定时器链接到此表条目。.NbrEntriesMax 跟踪表中条目的最大数量。最后，.FirstPtr 包含指向该表位置列表中定时器双向链表（通过任务 OS_TMR）的指针。

每次 tick ISR 发出信号给任务时，计数器都会由 OSTmrTask() 加 1。

通过调用 OSTmrStart() 将定时器插入定时器列表。但是，定时器必须在使用前先创建。

下面举例说明在定时器列表中插入定时器的过程。假设定时器列表完全为空，OS_CFG_TMR_WHEEL_SIZE 配置为 9，且 OSTmrTickCtr 的当前值为 12，如图 12-9 所示。调用 OSTmrStart() 时将定时器放入定时器列表，并假设定时器创建时的延迟为 1，且该定时器为一次性定时器，如下所示：

```
OS_TMR MyTmr1;
OS_TMR MyTmr2;

void MyTask (void *p_arg)
{
    OS_ERR err;

    while (DEF_ON) {
        ;
        OSTmrCreate((OS_TMR   *)&MyTmr1,
                    (CPU_CHAR   *)"My Timer #1",
                    (OS_TICK     )1,
                    (OS_TICK     )0,
                    (OS_OPT      )OS_OPT_TMR_ONE_SHOT,
                    (OS_TMR_CALLBACK_PTR)&MyAppTmrCallbackFct,
                    (void       *)0,
                    (OS_ERR     *)&err);

        /* Check "err" */
        OSTmrStart((OS_TMR   *)&MyTmr1,
                   (OS_ERR   *)&err);

        /* Check "err" */
        // Continues in the next code listing!
}
```

由于 OSTmrTickCtr 的值为 12，当 OSTmrTickCtr 达到 13 时，或者在下一次定时器任务收到信号时，定时器将超时。定时器使用以下公式插入 OSCfg_TmrWheel[] 表中：

```
MatchValue = OSTmrTickCtr + dly
Index into OSCfg_TmrWheel[] = MatchValue % OS_CFG_TMR_WHEEL_SIZE
```

此处“dly”（在本示例中）是传递给 OSTmrCreate() 第三个参数的值（即本示例中的 1）。再次使用该示例，我们得到如下结果：

```
MatchValue = 12 + 1
Index into OSCfg_TmrWheel[] = 13 % 9
```

或者，

```
MatchValue = 13
Index into OSCfg_TmrWheel[] = 4
```

由于表具有“循环”特性（使用表大小进行模运算），该表被称为定时器轮，每个条目都是轮中的一根辐条。

定时器被插入定时器轮 OSCfg_TmrWheel[] 的索引 4 处。在此情况下，OS_TMR 被放置在列表头部（即由 OSCfg_TmrWheel[4].FirstPtr 指向），且索引 4 处的条目数加 1（即 OSCfg_TmrWheel[4].NbrEntries 将为 1）。“MatchValue”被放入 OS_TMR 字段 .Match 中。由于这是索引 4 处定时器列表中插入的第一个定时器，.NextPtr 和 .PrevPtr 均指向 NULL。

![](img/ef2060a572efd7e3a5e73acf821080ba_214_0.png)

图 12-9 在定时器列表中插入定时器

下面的代码展示了创建并启动另一个定时器。此操作在定时器任务收到信号“之前”执行。

```
// Continuation of code from previous code listing,
:
:
OSTmrCreate((OS_TMR     ) &MyTmr2,
            (CPU_CHAR   *)"My Timer #2",
            (OS_TICK     )10,
            (OS_TICK     )0,
            (OS_OPT      )(OS_OPT_TMR_ONE_SHOT,
                            OS_OPT_TMR_CALLBACKFct2,
            (void       *)0,
            (OS_ERR     *)&err);

/* Check "err" */
OSTmrStart((OS_TMR   *)&MyTmr2,
           (OS_ERR   *)&err);

/* Check "err" */
}
```

清单 12-3 创建并启动定时器 - 续

µC/OS-III 将按如下方式计算匹配值和索引：

- MatchValue           = 12 + 10
- OSCfg_TmrWheel[] 中的索引 = 22 % 9

- 或者，

- MatchValue           = 22
- OSCfg_TmrWheel[] 中的索引 = 4

“第二个定时器”将插入到与图 12-10 所示相同的表条目中，但会进行排序，使得距离过期剩余时间最少的定时器位于列表头部，而等待时间最长的定时器位于列表末尾。

![](img/ef2060a572efd7e3a5e73acf821080ba_216_0.png)

图 12-10 在滴答列表中插入第二个定时器

当定时器任务执行时（参见 OS_TMR.C 中的 OS_TmrTask()），它首先递增 OSTmrTickCtr 并确定需要更新的表条目（即辐条）。然后，如果该条目（即 .FirstPtr 不为 NULL）的列表中有定时器，将检查每个 OS_TMR 以确定其 .Match 值是否与 OSTmrTickCtr“匹配”，如果匹配，则将 OS_TMR 从列表中移除，并且 OS_TmrTask() 调用定时器回调函数（假设在创建定时器时定义了回调函数）。遍历列表的搜索会在 OSTmrTickCtr 与定时器的 .Match 值不匹配时立即终止。由于列表已经排序，继续查看列表中的其他项没有意义。

请注意，OS_TmrTask() 在调度器锁定的情况下完成大部分工作。但是，由于列表已排序，并且列表搜索会在不再匹配时立即终止，因此临界区应该相当短。

## 12-5 总结

定时器是递减计数器，当计数器达到零时执行一个操作。该操作由用户通过回调函数提供。

μC/OS-III 允许应用程序代码创建任意数量的定时器（仅受可用 RAM 大小限制）。

回调函数在调度器锁定的定时器任务上下文中执行。请尽可能使回调函数简短且快速，且不要让回调函数进行阻塞调用。

# 资源管理

本章将讨论 µC/OS-III 提供的用于管理共享资源的服务。共享资源通常是变量（静态或全局）、数据结构、表（在 RAM 中）或 I/O 设备中的寄存器。

保护共享资源时，首选使用互斥信号量（本章将对此进行描述）。本章也将介绍其他方法。

当所有任务都存在于单个地址空间并可以引用全局变量、指针、缓冲区、链表、环形缓冲区等时，任务可以轻松共享数据。虽然共享数据简化了任务之间的信息交换，但确保每个任务对数据拥有独占访问权以避免竞争和数据损坏非常重要。

例如，在实现一个在软件中执行简单时间算法的模块时，该模块显然会跟踪小时、分钟和秒。`TimeOfDay()` 任务可能如清单 13-1 所示。

想象一下，如果由于发生中断而导致此任务被另一个任务抢占，并且在将分钟设置为 0 后，另一个任务比 `TimeOfDay()` 任务更重要。现在想象一下，如果这个更高优先级的任务想要从时间模块获取当前时间，会发生什么。由于中断发生前小时未递增，更高优先级的任务将读取错误的时间，在此情况下，时间将相差整整一小时。

更新 `TimeOfDay()` 任务变量的代码必须在可能发生抢占时以不可分割（或原子）的方式处理所有变量。时间变量被视为共享资源，任何访问这些变量的代码都必须通过所谓的临界区获得独占访问权。µC/OS-III 提供保护共享资源的服务，并能够轻松创建临界区。

```
CPU_INT08U  Hours;
CPU_INT08U  Minutes;
CPU_INT08U  Seconds;

void  TimeOfDay (void  *p_arg)
{
    OS_ERR  err;

    (void)p_arg;

    while (DEF_ON) {
        OSTimeDlyHMSM(0,
                      1,
                      0,
                      0,
                      OS_OPT_TIME_HMSM_STRICT,
                     &err);
        /* Examine "err" to make sure the call was successful */
        Seconds++;
        if (Seconds > 59) {
            Seconds = 0;
            Minutes++;
            if (Minutes > 59) {
                Minutes = 0;
                Hours++;
                if (Hours > 23) {
                    Hours = 0;
                }
            }
        }
    }
}
```

## 清单 13-1 有缺陷的时间时钟任务

获取共享资源独占访问权并创建临界区的最常见方法是：

- 禁用中断
- 禁用调度器
- 使用信号量
- 使用互斥信号量（又称互斥量）


使用的互斥机制取决于代码访问共享资源的速度，如表 13-1 所示。

| Resource Sharing Method | When should you use? |
| :--- | :--- |
| Disable/Enable Interrupts | 当访问共享资源非常快（读取或写入少量变量）且访问速度快于 μC/OS-III 的中断禁用时间时。强烈建议不要使用此方法，因为它会影响中断延迟。 |
| Locking/Unlocking the Scheduler | 当访问共享资源的时间长于 μC/OS-III 的中断禁用时间，但短于 μC/OS-III 的调度器锁定时间时。锁定调度器的效果与将锁定调度器的任务设为最高优先级任务相同。建议不要使用此方法，因为这违背了使用 μC/OS-III 的目的。但是，这比禁用中断更好的方法，因为它不影响中断延迟。 |
| Semaphores | 当所有需要访问共享资源的任务都没有截止期限时。这是因为信号量可能导致无界优先级反转（稍后描述）。但是，信号量服务比互斥信号量稍快（执行时间）。 |
| Mutual Exclusion Semaphores | 这是访问共享资源的首选方法，尤其是当需要访问共享资源的任务有截止期限时。请记住，μC/OS-III 的互斥信号量具有内置的优先级继承机制，可避免无界优先级反转。但是，互斥信号量服务比信号量稍慢（执行时间），因为所有者的优先级可能需要更改，这需要 CPU 处理。 |

表 13-1 资源共享

## 13-1 禁用/启用中断

获得对共享资源的独占访问权限最简单、最快的方法是禁用和启用中断，如清单 13-2 中的伪代码所示。

```
Disable Interrupts;
Access the resource;
Enable Interrupts;
```

清单 13-2 禁用和启用中断

μC/OS-III 使用此技术（大多数，如果不是全部内核都如此）来访问某些内部变量和数据结构，确保这些变量和数据结构以原子方式操作。但是，禁用和启用中断实际上是与 CPU 相关的函数，而不是与 OS 相关的函数，并且在 CPU 特定文件中提供了函数来完成此操作（请参阅所使用处理器的 CPU_H 文件）。CPU 模块中提供的服务称为 μC/CPU。每个不同的目标 CPU 架构都有自己的一组 μC/CPU 相关文件。

```
void OS_Function (void)
{
    CPU_SR_ALLOC();          (1)

    CPU_CRITICAL_ENTER();    (2)
    Access the resource;     (3)
    CPU_CRITICAL_EXIT();     (4)
}
```

清单 13-3 使用 CPU 宏禁用和启用中断

- L13-3(1) 当使用其他两个禁用/启用中断的宏时，需要 CPU_SR_ALLOC() 宏。该宏仅为局部变量分配存储空间，以保存 CPU 当前的中断禁用状态值。如果中断已被禁用，则在退出临界区时不希望启用它们。

- L13-3(2) **CPU_CRITICAL_ENTER()** 将 CPU 中断禁用标志的当前状态保存在 **CPU_SR_ALLOC()** 分配的局部变量中，并禁用所有可屏蔽中断。

- L13-3(3) 然后可以访问代码的临界区，而不必担心被 ISR 或另一个任务更改，因为中断已被禁用。换句话说，此操作现在是原子的。

- L13-3(4) **CPU_CRITICAL_EXIT()** 从局部变量中恢复之前保存的 CPU 中断禁用状态。

**CPU_CRITICAL_ENTER()** 和 **CPU_CRITICAL_EXIT()** 始终成对使用。中断应尽可能短时间禁用，因为禁用中断会影响系统对中断的响应。这称为中断延迟。仅在更改或复制少量变量时才使用禁用和启用。

注意，这是任务与 ISR 共享变量或数据结构的唯一方法。μC/CPU 提供了一种实际测量中断延迟的方法。

使用 μC/OS-III 时，中断禁用时间可以与 μC/OS-III 一样长，而不会影响 *中断延迟*。显然，了解 μC/OS-III 禁用中断的时间很重要，这取决于所使用的 CPU。

虽然此方法有效，但应避免禁用中断，因为这会影响系统对实时事件的响应。

## 13-2 锁定/解锁

如果任务不与 ISR 共享变量或数据结构，则在访问资源时禁用和启用 μC/OS-III 的调度器，如清单 13-4 所示。

```
void OS_Function (void)
{
    CPU_SR_ALLOC();        (1)
    CPU_CRITICAL_ENTER();  (2)
    Access the resource;   (3)
    CPU_CRITICAL_EXIT();   (4)
}
```

清单 13-4 在调度器锁定时访问资源

使用此方法，两个或多个任务共享数据而不会发生争用。请注意，在调度器锁定期间，中断是启用的，如果在临界区内发生中断，则 ISR 会立即执行。在 ISR 结束时，内核始终返回到被中断的任务，即使 ISR 使更高优先级的任务准备好运行。由于 ISR 返回到被中断的任务，因此内核的行为类似于非抢占式内核（在调度器锁定期间）。

OSSchedLock() 和 OSSchedUnlock() 可以嵌套最多 250 级。仅当 OSSchedUnlock() 被调用的次数与应用程序调用 OSSchedLock() 的次数相同时，才会调用调度器。

调度器解锁后，如果有更高优先级的任务准备运行，μC/OS-III 将执行上下文切换。

μC/OS-III 不允许用户在调度器锁定时进行阻塞调用。如果应用程序能够进行阻塞调用，则应用程序很可能会失败。

虽然此方法效果很好，但应避免禁用调度器，因为这违背了拥有抢占式内核的目的。锁定调度器会使当前任务成为最高优先级任务。

## 13-3 信号量

信号量最初是一种机械信号机制。铁路行业使用该装置为多列火车共享的铁路轨道提供一种互斥形式。在这种情况下，信号量通过关闭一组机械臂来向火车发信号，阻止火车进入当前正在使用的轨道区段。当轨道可用时，机械臂会摆动向上，等待的火车就会继续行驶。

在软件中使用信号量作为同步手段的概念由荷兰计算机科学家 Edsger Dijkstra 于 1959 年发明。在计算机软件中，信号量是大多数多任务内核提供的一种协议机制。信号量最初用于控制对共享资源的访问，现在用于同步，如第 14 章“同步”（第 259 页）中所述。但是，描述信号量如何用于共享资源是有用的。信号量的陷阱将在后面的章节中讨论。

信号量最初是一种“锁机制”，代码获取此锁的密钥以继续执行。获取密钥意味着执行的任务有权进入原本被锁定的代码段。进入锁定的代码段会导致任务等待，直到密钥可用。

通常存在两种类型的信号量：二进制信号量和计数信号量。顾名思义，二进制信号量只能取两个值：0 或 1。计数信号量允许 0 到 255、65,535 或 4,294,967,295 之间的值，具体取决于信号量机制是使用 8 位、16 位还是 32 位实现。对于 μC/OS-III，信号量的最大值由数据类型 OS_SEM_CTR 决定（请参阅 OS_TYPE.H），可根据需要更改（假设 μC/OS-III 的源代码可用）。除了信号量的值外，μC/OS-III 还会跟踪等待信号量可用性的任务。

当信号量用于共享资源时，只有任务被允许使用信号量；不允许 ISR。

信号量是由 OS_SEM 数据类型定义的内核对象，该类型由结构 os_sem 定义（请参阅 OS.H）。应用程序可以拥有任意数量的信号量（仅受可用 RAM 大小限制）。





应用程序能够对信号量执行多种操作，如表 13-2 所示。本章仅讨论最常用的三个函数：OSSemCreate()、OSSemPend() 和 OSSemPost()。其他函数在附录 A“µC/OS-III API Reference”（第 383 页）中有所描述。当信号量用于共享资源时，每个信号量函数必须从任务中调用，绝不能从 ISR 中调用。当使用信号量进行信号传递时，不存在此限制，如第 13 章后面所述。

| 函数名称 | 操作 |
| :--- | :--- |
| OSSemCreate() | 创建一个信号量。 |
| OSSemDel() | 删除一个信号量。 |
| OSSemPend() | 等待一个信号量。 |
| OSSemPendAbort() | 中止对信号量的等待。 |
| OSSemPost() | 释放或发送信号量。 |
| OSSemSet() | 强制将信号量计数设置为所需值。 |

表 13-2 信号量 API 摘要

## 13-3-1 二进制信号量

想要获取资源的任务必须执行等待（或 Pend）操作。如果信号量可用（信号量值大于 0），则信号量值递减，任务继续执行（拥有资源）。如果信号量的值为 0，则执行信号量 Wait 操作的任务将被放入等待列表，µC/OS-III 允许指定超时。如果在一定时间内信号量不可用，则请求任务将被设置为可运行状态，并向调用者返回一个错误代码（指示已发生超时）。

任务通过执行信号（或 Post）操作来释放信号量。如果没有任务在等待信号量，则信号量值仅递增。如果至少有一个任务在等待信号量，则等待信号量的最高优先级任务将被设置为可运行状态，且信号量值不递增。如果就绪任务的优先级高于当前任务（释放信号量的任务），则会发生上下文切换，并且高优先级任务恢复执行。当前任务将被挂起，直到它再次成为可运行的最高优先级任务。

上述操作使用清单 13-5 中显示的伪代码进行了总结。

```
OS_SEM MySem;                                       (1)

void  main (void)
{
    OS_ERR  err;

    OSInit(&err);

    OSSemCreate(&MySem,
               "My Semaphore",                       (3)
               1,                                    (4)
               &err);                                (5)
    /* Check "err" */
    /* Create task(s) */
    OSStart(&err);
    while (DEF_ON) {
    }
}
```

### 清单 13-5 使用信号量访问共享资源

- L13-5(1) 应用程序必须将信号量声明为 OS_SEM 类型的变量。该变量将被其他信号量服务引用。
- L13-5(2) 通过调用 OSSemCreate() 创建信号量，并传递在 (1) 中分配的信号量地址。信号量必须在被其他任务使用之前创建。在此，信号量在启动代码（即 main()）中初始化，但也可以由任务初始化（但必须在使用前初始化）。
- L13-5(3) 为信号量分配一个 ASCII 名称，调试器或 µC/Probe 可使用该名称轻松标识信号量。ASCII 字符的存储通常位于 ROM 中，ROM 通常比 RAM 更充足。如果需要在运行时更改信号量的名称，请将字符存储在 RAM 中的数组中，并将数组地址传递给 OSSemCreate()。当然，数组必须以 NULL 结尾。
- L13-5(4) 指定信号量的初始值。当信号量用于访问单个共享资源（如本示例所示）时，将信号量初始化为 1。
- L13-5(5) OSSemCreate() 根据调用结果返回一个错误代码。如果所有参数都有效，err 将包含 OS_ERR_NONE。有关其他错误代码及其含义的列表，请参阅附录 A“µC/OS-III API Reference”（第 383 页）中 OSSemCreate() 的描述。

```
void Task1 (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    while (DEF_ON) {
        OSSemPend(&MySem,
                  0,
                  OS_OPT_PEND_BLOCKING,
                  &ts,
                  &err);
        switch (err) {
        case OS_ERR_NONE:
            Access Shared Resource;
            OSSemPost(&MySem,
                      OS_OPT_POST_1,
                      &err);
            /* Check "err" */
            break;

        case OS_ERR_PEND_ABORT:
            /* The pend was aborted by another task */
            break;

        case OS_ERR_OBJ_DEL:
            /* The semaphore was deleted */
            break;

        default:
            /* Other errors */
            break;
        }
    }
}
```

### 清单 13-6 使用信号量访问共享资源

- L13-6(6) 任务通过调用 OSSemPend() 对信号量执行 pend（或等待）操作。应用程序必须指定要等待的所需信号量，且该信号量必须已事先创建。
- L13-6(7) 下一个参数是以时钟滴答数指定的超时。实际超时取决于滴答率。如果滴答率（参见 OS_CFG_APP.H）设置为 1000，则 10 滴答的超时表示 10 毫秒。指定超时为零（0）表示永远等待信号量。
- L13-6(8) 第三个参数指定如何等待。有两个选项：OS_OPT_PEND_BLOCKING 和 OS_OPT_PEND_NON_BLOCKING。阻塞选项表示，如果信号量不可用，调用 OSSemPend() 的任务将等待，直到信号量被 post 或超时过期。非阻塞选项表示，如果信号量不可用，OSSemPend() 将立即返回且不等待。在使用信号量保护共享资源时，很少使用此最后选项。
- L13-6(9) 当信号量被 post 时，µC/OS-III 读取一个“时间戳”，并在 OSSemPend() 返回时返回该时间戳。此功能允许应用程序知道 post 发生的“何时”以及信号量被释放。此时，读取 OS_TS_GET() 以获取当前时间戳并计算差值，指示等待的时长。
- L13-6(10) OSSemPend() 根据调用结果返回一个错误代码。如果调用成功，err 将包含 OS_ERR_NONE。否则，错误代码将指示错误原因。有关 OSSemPend() 可能错误代码的列表，请参见附录 A“µC/OS-III API Reference”（第 383 页）。检查错误返回值很重要，因为其他任务可能会删除或以其他方式中止 pend。但是，在运行时删除内核对象不是推荐的做法，因为该操作可能会导致严重问题。
- L13-6(11) 如果没有错误，OSSemPend() 返回后可以访问资源。
- L13-6(12) 完成资源访问后，只需调用 OSSemPost() 并指定要释放的信号量。
- L13-6(13) OS_OPT_POST_1 表示信号量正在向单个任务发送信号，如果有多个任务在等待信号量。事实上，当信号量用于访问共享资源时，始终指定此选项。
- L13-6(14) 与大多数 µC/OS-III 函数一样，指定将接收调用错误消息的变量地址。

```
void Task2 (void *p_arg)
{
    OS_ERR err;
    CPU_TS ts;

    while (DEF_ON) {
        ;
        OSSemPend(&MySem,             (15)
                  0,
                  OS_OPT_PEND_BLOCKING,
                  &ts,
                  &err);

        switch (err) {
        case OS_ERR_NONE:
            Access Shared Resource;
            OSSemPost(&MySem,
                      OS_OPT_POST_1,
                      &err);
            /* Check err */
            break;

        case OS_ERR_PEND_ABORT:
            /* The pend was aborted by another task */
            break;

        case OS_ERR_OBJ_DEL:
            /* The semaphore was deleted */
            break;

        default:
            /* Other errors */
            ;
        }
    }
}
```

### 清单 13-7 使用信号量访问共享资源

- L13-7(15) 另一个想要访问共享资源的任务需要使用相同的过程来访问共享资源。





信号量在任务共享 I/O 设备时尤其有用。想象一下，如果允许两个任务同时向打印机发送字符，会发生什么。打印机将包含来自每个任务的交错数据。例如，任务 1 打印“I am Task 1”，任务 2 打印“I am Task 2”，输出结果可能是“I Ia amm T Task k1 2”。在这种情况下，使用信号量并将其初始化为 1（即二进制信号量）。规则很简单：要访问打印机，每个任务必须先获取资源的信号量。图 13-1 显示任务竞争信号量以独占访问打印机。请注意，一个钥匙（表示每个任务必须获取此钥匙才能使用打印机）在符号上代表信号量。

![](img/ef2060a572efd7e3a5e73acf821080ba_231_0.png)

图 13-1 使用信号量访问打印机

上述示例暗示每个任务都知道访问资源所用信号量的存在。几乎总是更好的做法是封装临界区及其保护机制。因此，每个任务在访问资源时都不会知道自己正在获取信号量。例如，RS-232C 端口由多个任务用于向连接在另一端的设备发送命令和接收响应，如图 13-2 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_232_0.png)

图 13-2 向任务隐藏信号量

函数 CommSendCmd() 接收三个参数：包含命令的 ASCII 字符串、指向设备响应字符串的指针，以及最后一个超时参数，以防设备在一定时间内未响应。该函数的伪代码如清单 13-8 所示。

```
API_ERR CommSendCmd (CPU_CHAR *cmd,
                     CPU_CHAR *response,
                     OS_TICK timeout)
{
    Acquire serial port's semaphore;
    Send "cmd" to device;
    Wait for response with "timeout";
    if (timed out) {
        Release serial port's semaphore;
        return (error code);
    } else {
        Release serial port's semaphore;
        return (no error);
    }
}
```

清单 13-8 封装信号量的使用

每个需要向设备发送命令的任务都必须调用此函数。假设信号量由通信驱动程序初始化例程初始化为 1（即可用）。第一个调用 CommSendCmd() 的任务获取信号量，继续发送命令，并等待响应。如果在端口忙时另一个任务尝试发送命令，则第二个任务将被挂起，直到信号量被释放。第二个任务看起来只是调用了一个普通函数，该函数在完成其职责之前不会返回。当第一个任务释放信号量时，第二个任务获取信号量并被允许使用 RS-232C 端口。

## 13-3-2 计数信号量

当资源的元素可以同时被多个任务使用时，使用计数信号量。例如，计数信号量用于缓冲池管理，如图 13-3 所示。假设缓冲池最初包含 10 个缓冲区。任务通过调用 BufReq() 从缓冲区管理器获取缓冲区。当不再需要缓冲区时，任务通过调用 BufRel() 将缓冲区归还给缓冲区管理器。这些函数的伪代码如清单 13-9 所示。

缓冲区管理器满足前 10 个缓冲区请求，因为信号量初始化为 10。当所有缓冲区都被使用时，请求缓冲区的任务将被挂起，直到缓冲区可用。使用 μC/OS-III 的 OSMemGet() 和 OSMemPut()（参见第 17 章“内存管理”，第 351 页）从缓冲池获取缓冲区。当任务使用完其获取的缓冲区后，任务调用 BufRel() 将缓冲区归还给缓冲区管理器，并且在信号量发出信号之前，缓冲区被插入到链表中。通过在 BufReq() 和 BufRel() 中封装缓冲区管理器的接口，调用者无需关心实际实现细节。

![](img/ef2060a572efd7e3a5e73acf821080ba_234_0.png)

图 13-3 使用计数信号量

```
BUF *BufReq (void)
{
    BUF *ptr;

    Wait on semaphore;
    ptr = OSMemGet(...);    /* Get a buffer */
    return (ptr);
}

void BufRel (BUF *ptr)
{
    OSMemPut(..., (void *)ptr, ...);    /* Return the buffer */
    Signal semaphore;
}
```

清单 13-9 使用信号量的缓冲区管理。

请注意，创建内存分区的细节已被删除，因为此内容在第 17 章“内存管理”，第 331 页中讨论。此处使用信号量来扩展 µC/OS-III 的内存管理功能，并为其提供阻塞机制。但是，只有任务可以调用 BufReq() 和 BufRel()。

## 13-3-3 信号量说明

使用信号量访问共享资源不会增加中断延迟。如果 ISR 或当前任务在访问共享数据时使更高优先级的任务准备好运行，则更高优先级的任务将立即执行。

应用程序可以拥有所需数量的信号量来保护各种不同的资源。例如，一个信号量可用于访问共享显示器，另一个用于访问共享打印机，另一个用于共享数据结构，另一个用于保护缓冲池，等等。但是，最好使用信号量来保护对 I/O 设备的访问，而不是内存位置。

信号量经常被过度使用。在大多数情况下，使用信号量来访问简单的共享变量是大材小用。获取和释放信号量所涉及的开销会消耗宝贵的 CPU 时间。通过禁用和启用中断可以更高效地完成工作，但是禁用中断存在间接成本：即使不共享特定资源的更高优先级任务也会被阻止使用 CPU。例如，假设两个任务共享一个 32 位整数变量。第一个任务递增该变量，而第二个任务将其清零。在考虑处理器执行任一操作所需的时间时，很容易看出不需要信号量来独占访问该变量。每个任务只需在对变量执行操作之前禁用中断，并在操作完成后启用中断即可。如果变量是浮点变量且微处理器不支持硬件浮点运算，则应使用信号量。在这种情况下，如果禁用中断，处理浮点变量所涉及的时间可能会影响中断延迟。

信号量在实时系统中会受到一个称为优先级反转的严重问题的影响，该问题在第 13-3-5 节“优先级反转”，第 240 页中描述。

## 13-3-4 信号量内部（用于资源共享）

如前所述，信号量是由 `OS_SEM` 数据类型定义的内核对象，该类型派生自结构体 `os_sem`（参见 OS.h），如清单 13-10 所示。

µC/OS-III 提供的用于管理信号量的服务在文件 `OS_SEM.C` 中实现。µC/OS-III 许可证持有者可以访问源代码。在此情况下，通过在 `OS_CFG.H` 中将配置常量 `OS_CFG_SEM_EN` 设置为 1 来在编译时启用信号量服务。

```
typedef struct os_sem OS_SEM; (1)

struct os_sem {
    OS_OBJ_TYPE Type; (2)
    CPU_CHAR *NamePtr; (3)
    OS_PEND_LIST PendList; (4)
    OS_SEM_CTR Ctr; (5)
    CPU_TS TS; (6)
};
```

清单 13-10 OS_SEM 数据类型

- L13-10(1) 在 µC/OS-III 中，所有结构体都被赋予一个数据类型。所有数据类型都以“OS_”开头且为大写。声明信号量时，只需使用 `OS_SEM` 作为用于声明信号量的变量的数据类型。

- L13-10(2) 结构体以“Type”字段开头，这使 µC/OS-III 能够将其识别为信号量。其他内核对象也会将“.Type”作为结构体的第一个成员。如果将内核对象传递给函数，µC/OS-III 将确认传递的是正确的数据类型。例如，如果将消息队列（`OS_Q`）传递给信号量服务（例如 `OSSemPend()`），µC/OS-III 将识别出传递了无效对象，并相应地返回错误代码。

- L13-10(3) 每个内核对象都可以赋予一个名称，以便调试器或 µC/Probe 更容易识别。此成员只是指向 ASCII 字符串的指针，假设该字符串以 NULL 结尾。





L13-10-(4) 由于多个任务可能会在信号量上等待（或挂起），因此信号量对象包含一个挂起列表，如第10章“挂起列表（或等待列表）”第185页所述。

L13-10-(5) 信号量包含一个计数器。如上所述，计数器可以实现为8位、16位或32位值，具体取决于数据类型OS_SEM_CTR在OS_TYPE.H中的声明方式。

µC/OS-III不区分二元信号量和计数信号量。区别在创建信号量时确定。如果以初始值1创建信号量，则它是二元信号量。创建值大于1的信号量时，它是计数信号量。在下一章中，我们会发现信号量更常用作信号机制，因此信号量计数器初始化为零。

L13-10-(6) 信号量包含一个时间戳，用于指示信号量上次被发布的时间。µC/OS-III假设存在一个自由运行计数器，允许应用程序进行时间测量。当发布信号量时，读取自由运行计数器并将值放入此字段，调用OSSemPend()时返回该值。当信号量用作信号机制（参见第14章“同步”第259页），而非资源共享机制时，将值放入此字段更有用。

即使用户了解OS_SEM数据类型的内部结构，应用程序代码也绝不应直接访问该数据结构中的任何字段。相反，应始终使用µC/OS-III提供的API。

如前所述，信号量必须在应用程序使用之前创建。

任务在访问共享资源之前，通过调用OSSemPend()等待信号量，如清单13-11所示（有关参数的详细信息，请参见附录A“µC/OS-III API参考”第383页）。

```
OS_SEM  MySem;

void  MyTask (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;
    ;
    while (DEF_ON) {
        OSSemPend(&MySem,
                  10,
                  OS_OPT_PEND_BLOCKING,
                  &ts,
                  &err);
        ;
        /* Check "err" */
        OSSemPost(&MySem,
                  OS_OPT_POST_1,
                  &err);
        /* Check "err" */
        ;
    }
}
```

## 清单13-11 等待和发布信号量

L13-11(1) 调用时，OSSemPend()首先检查传递给该函数的参数，以确保它们具有有效值。

如果信号量计数器（OS_SEM的.Ctr）大于零，则计数器递减并OSSemPend()返回。如果OSSemPend()无错误返回，则该任务现在拥有共享资源。

当信号量计数器为零时，这表示另一个任务拥有信号量，调用任务可能需要等待信号量被释放。如果指定OS_OPT_PEND_NON_BLOCKING作为选项（应用程序不希望任务阻塞），OSSemPend()会立即返回给调用者，返回的错误代码表示信号量不可用。如果任务不希望等待资源可用，而宁愿去做其他事情并稍后再检查，请使用此选项。

如果指定`OS_OPT_PEND_BLOCKING`选项，调用任务将被插入到等待信号量可用的任务列表中。任务按优先级顺序插入列表，因此，等待信号量的最高优先级任务位于列表开头。

如果指定非零超时，任务还将被插入到时钟列表中。超时为零值表示用户愿意永远等待信号量被释放。在资源共享中使用信号量时，大多数情况下应指定无限超时。添加超时可能会暂时打破死锁，但是，在应用程序级别有更好的防止死锁的方法（例如，绝不同时持有多个信号量；资源排序等）。

由于当前任务无法再运行（它正在等待信号量被释放），因此会调用调度器。调度器将运行下一个就绪的最高优先级任务。

当信号量被释放且调用`OSSemPend()`的任务再次成为最高优先级任务时，µC/OS-III会检查任务状态以确定`OSSemPend()`返回给调用者的原因。可能性如下：

- 1) 信号量已分配给等待任务
- 2) 挂起已被另一个任务中止
- 3) 信号量在指定超时内未被发布
- 4) 信号量已被删除

当`OSSemPend()`返回时，调用者会通过相应的错误代码获知上述结果。

L13-11(2) 如果OSSemPend()返回且err设置为OS_ERR_NONE，则假设您现在可以访问该资源。

如果err包含其他任何内容，OSSemPend()要么超时（如果超时参数非零），要么挂起已被另一个任务中止，要么信号量已被另一个任务删除。始终检查返回的错误代码非常重要，不要假设一切顺利。

L13-11(3) 当任务完成对资源的访问时，它需要调用OSSemPost()并指定相同的信号量。同样，OSSemPost()首先检查传递给该函数的参数，以确保它们具有有效值。

OSSemPost()然后调用OS_TS_GET()以获取当前时间戳，以便将该信息放入信号量中供OSSemPend()使用。

OSSemPost()检查是否有任务正在等待信号量。如果没有，OSSemPost()只需递增p_sem->Ctr，将时间戳保存在信号量中，然后返回。

如果有任务正在等待信号量被释放，OSSemPost()将提取等待信号量的最高优先级任务。这是一个快速操作，因为挂起列表按优先级顺序排序。

调用OSSemPost()时，可以指定一个选项以不调用调度器。这意味着执行发布操作，但即使有更高优先级的任务正在等待信号量被释放，也不会调用调度器。这允许调用任务执行其他发布函数（如果需要），并使所有发布操作同时生效，而不会在每次发布之间发生上下文切换。

## 13-3-5 优先级翻转

优先级翻转是实时系统中的一个问题，仅在使用基于优先级的抢占式内核时才会发生。图13-4说明了一个优先级翻转场景。任务H（高优先级）的优先级高于任务M（中优先级），而任务M的优先级又高于任务L（低优先级）。

![](img/ef2060a572efd7e3a5e73acf821080ba_241_0.png)

### 图13-4 无界优先级翻转

- F13-4(1) 任务H和任务M都在等待事件发生，而任务L正在执行。
- F13-4(2) 某个时刻，任务L获取一个信号量，它需要该信号量才能访问共享资源。
- F13-4(3) 任务L对获取的资源执行操作。
- F13-4(4) 任务H等待的事件发生，内核挂起任务L并开始执行任务H，因为任务H具有更高优先级。
- F13-4(5) 任务H根据刚刚接收到的事件执行计算。
- F13-4(6) 任务H现在想要访问任务L当前拥有的资源（即，它尝试获取任务L拥有的信号量）。因为任务L拥有资源，任务H被放入等待信号量空闲的任务列表中。
- F13-4(7) 任务L恢复并继续访问共享资源。
- F13-4(8) 任务L被任务M抢占，因为任务M等待的事件发生了。
- F13-4(9) 任务M处理该事件。
- F13-4(10) 当任务M完成时，内核将CPU交还给任务L。
- F13-4(11) 任务L继续访问资源。
- F13-4(12) 任务L最终完成对资源的操作并释放信号量。此时，内核知道有更高优先级的任务正在等待信号量，并发生上下文切换以恢复任务H。
- F13-4(13) 任务H拥有信号量并可以访问共享资源。

因此，这里发生的情况是，任务H的优先级已降低到与任务L相同，因为它在等待任务L拥有的资源。当任务M抢占任务L时，麻烦开始了，这进一步延迟了任务H的执行。这被称为_无界优先级翻转_。它之所以无界，是因为任何中优先级任务都可能延长任务H等待资源的时间。从技术上讲，如果所有中优先级任务都具有已知的最坏情况周期性行为和有界执行时间，则优先级翻转时间是可计算的。然而，此过程可能很繁琐，并且每当中优先级任务发生变化时都需要修订。

可以通过在访问资源期间提高任务L的优先级，并在任务完成时恢复原始优先级来纠正这种情况。任务L的优先级应提高到与任务H相同的优先级。µC/OS-III包含一种特殊类型的信号量，称为互斥信号量，它正好可以做到这一点。





## 13-4 互斥信号量（MUTEX）

µC/OS-III 支持一种称为互斥信号量（也称为 mutex）的特殊二进制信号量，它消除了无界优先级反转。图 13-5 展示了如何使用 Mutex 限定优先级反转。

![](img/ef2060a572efd7e3a5e73acf821080ba_243_0.png)

图 13-5 使用 mutex 共享资源

- F13-5(1) 任务 H 和任务 M 都在等待事件发生，任务 L 正在执行。
- F13-5(2) 此时，任务 L 获取了一个 mutex，它在访问共享资源之前需要该 mutex。
- F13-5(3) 任务 L 对获取的资源执行操作。
- F13-5(4) 任务 H 等待的事件发生，内核挂起任务 L 并开始执行任务 H，因为任务 H 具有更高优先级。
- **F13-5(5)** 任务 H 根据刚刚接收到的事件执行计算。
- **F13-5(6)** 任务 H 现在想要访问任务 L 当前拥有的资源（即，它尝试从任务 L 获取 mutex）。由于任务 L 拥有该资源，µC/OS-III 将任务 L 的优先级提升到与任务 H 相同的优先级，以允许任务 L 完成对资源的使用，并防止任务 L 被中优先级任务抢占。
- **F13-5(7)** 任务 L 继续访问资源，但现在它以与任务 H 相同的优先级运行。请注意，任务 H 并未实际运行，因为它正在等待任务 L 释放 mutex。换句话说，任务 H 在 mutex 等待列表中。
- **F13-5(8)** 任务 L 完成对资源的操作并释放 mutex。µC/OS-III 注意到任务 L 的优先级已被提升，因此将任务 L 降回其原始优先级。执行此操作后，µC/OS-III 将 mutex 交给任务 H，任务 H 正在等待 mutex 被释放。
- **F13-5(9)** 任务 H 现在拥有 mutex，可以访问共享资源。
- **F13-5(10)** 任务 H 完成对共享资源的访问，并释放 mutex。
- **F13-5(11)** 没有更高优先级的任务需要执行，因此任务 H 继续执行。
- **F13-5(12)** 任务 H 完成并决定等待事件发生。此时，µC/OS-III 恢复任务 M，任务 M 在任务 H 或任务 L 执行期间已被设置为可运行状态。
- **F13-5(13)** 任务 M 执行。

请注意，没有优先级反转，只有资源共享。当然，任务 L 访问共享资源并释放 mutex 越快越好。

µC/OS-III 实现了完整的优先级继承，因此如果更高优先级请求资源，所有者任务的优先级将提升到新请求者的优先级。

mutex 是由 OS_MUTEX 数据类型定义的内核对象，该类型派生自结构体 os_mutex（参见 OS-II）。应用程序可以拥有无限数量的 mutex（仅受可用 RAM 限制）。

只有任务允许使用互斥信号量（不允许 ISR 使用）。

µC/OS-III 允许用户嵌套拥有 mutex。如果任务拥有一个 mutex，它可以最多拥有同一个 mutex 250 次。所有者必须释放相同次数的 mutex。在多种情况下，应用程序可能不会立即意识到它多次调用了 OSMutexPend()，尤其是当通过调用函数再次获取 mutex 时，如清单 13-12 所示。

```
OS_MUTEX MyMutex;
SOME_STRUCT MySharedResource;

void MyTask (void *p_arg)
{
    OS_ERR err;
    CPU_TS ts;

    :
    while (DEF_ON) {                                          (1)
        OSMutexPend((OS_MUTEX *) &MyMutex,
                    0,
                    (OS_TICK)0,
                    (OS_OPT)OS_OPT_PEND_BLOCKING,
                    (CPU_TS *)&ts,
                    (OS_ERR *)&err);
        /* Check "err" */
        if (err == OS_ERR_NONE) {                             (2)
            /* Acquire shared resource if no error             */
            MyLibFunction();
            OSMutexPost((OS_MUTEX *) &MyMutex,                (3)
                        OS_OPT_POST_NONE,
                        &err);                                (7)
            /* Check "err" */
        }
    }
}

void MyLibFunction (void)
{
    OS_ERR  err;
    CPU_TS  ts;

    OSMutexPend((OS_MUTEX *)&MyMutex,          (4)
               (OS_TICK)0,
               (OS_OPT)OS_OPT_PEND_BLOCKING,
               (CPU_TS *)&ts,
               (OS_ERR *)&err);
    /* Check "err" */
    /* Access shared resource if no error */    (5)
    OSMutexPost((OS_MUTEX *)&MyMutex,          (6)
               (OS_OPT)OS_OPT_POST_NONE,
               (OS_ERR *)&err);
    /* Check "err" */
}
```

清单 13-12 嵌套调用 OSMutexPend()

- L13-12(1) 任务首先通过 pend 一个 mutex 来访问共享资源。OSMutexPend() 将嵌套计数器设置为 1。
- L13-12(2) 检查错误返回值。如果没有错误，MyTask() 拥有 MySharedResource。
- L13-12(3) 调用一个将执行额外工作的函数。
- L13-12(4) MyLibFunction() 的设计者知道，要访问 MySharedResource，必须获取 mutex。由于调用任务已经拥有 mutex，此操作本不应必要。但是，MyLibFunction() 可能由另一个可能不需要访问 MySharedResource 的函数调用。µC/OS-III 允许嵌套 mutex pend，因此这不是问题。mutex 嵌套计数器因此递增到 2。
- L13-12(5) MyLibFunction() 可以访问共享资源。
- L13-12(6) 释放 mutex，嵌套计数器递减回 1。由于这表明 mutex 仍由同一任务拥有，无需进一步操作，OSMutexPost() 直接返回。MyLibFunction() 返回到其调用者。
- L13-12(7) 再次释放 mutex，此时嵌套计数器递减回 0，表明其他任务现在可以获取 mutex。

始终检查 OSMutexPend()（以及任何内核调用）的返回值，以确保函数返回是因为你正确获取了 mutex，而不是因为 OSMutexPend() 的返回是由 mutex 被删除引起的，或者是因为另一个任务在此 mutex 上调用了 OSMutexPendAbort()。

作为一般规则，不要在临界区中进行函数调用。所有互斥信号量调用都应位于源代码的叶节点中（例如，在实际接触真实硬件的低级驱动程序或其他可重入函数库中）。

可以对 mutex 执行多种操作，如表 13-3 所示。但是，在本章中，我们将只讨论最常用的三个函数：OSMutexCreate()、OSMutexPend() 和 OSMutexPost()。其他函数在附录 A“µC/OS-III API Reference”第 383 页中描述。

| 函数名 | 操作 |
| --- | --- |
| OSMutexCreate() | 创建一个 mutex。 |
| OSMutexDel() | 删除一个 mutex。 |
| OSMutexPend() | 等待一个 mutex。 |
| OSMutexPendAbort() | 中止对 mutex 的等待。 |
| OSMutexPost() | 释放一个 mutex。 |

表 13-3 Mutex API 摘要

## 13-4-1 互斥信号量内部

mutex 是由 OS_MUTEX 数据类型定义的内核对象，该类型派生自结构体 os_mutex（参见 OS-II），如清单 13-13 所示：

```
typedef struct os_mutex OS_MUTEX;    (1)

struct os_mutex {
    OS_OBJ_TYPE        Type;            (2)
    CPU_CHAR          *NamePtr;         (3)
    OS_PEND_LIST       PendList;        (4)
    OS_TCB            *OwnerTCBPtr;     (5)
    OS_PRIO            OwnerOriginalPrio; (6)
    OS_NESTING_CTR     OwnerNestingCtr;  (7)
    CPU_TS             TS;              (8)
};
```

清单 13-13 OS_MUTEX 数据类型

- L13-13-(1) 在 µC/OS-III 中，所有结构体都被赋予一个数据类型。所有数据类型均以“OS_”开头且为大写。声明 mutex 时，只需使用 OS_MUTEX 作为用于声明 mutex 的变量的数据类型。
- L13-13-(2) 结构体以“Type”字段开头，这使其能被 µC/OS-III 识别为 mutex。其他内核对象也可能将“.Type”作为结构体的第一个成员。如果将内核对象传递给函数，µC/OS-III 将能够确认传递的是正确的数据类型。例如，如果将消息队列（OS_Q）传递给 mutex 服务（例如 OSMutexPend()），µC/OS-III 将识别应用程序传递了无效对象，并相应地返回错误代码。
- L13-13-(3) 每个内核对象可以赋予一个名称，以便调试器或 µC/Probe 更容易识别。此成员只是指向 ASCII 字符串的指针，该字符串假设为 NULL 终止。
- L13-13-(4) 由于多个任务可能会等待（或 pend）一个 mutex，mutex 对象包含一个 pend 列表，如第 10 章“Pend Lists（或 Wait Lists）”第 185 页中所述。





- L13-13(5) 如果互斥量由某个任务拥有，它将指向该任务的 OS_TCB。

- L13-13(6) 如果互斥量由某个任务拥有，此字段包含拥有该互斥量的任务的“原始”优先级。当任务的优先级必须提升到更高优先级以防止无界优先级反转时，需要此字段。

- L13-13(7) μC/OS-III 允许任务多次“获取”同一互斥量。为了释放互斥量，所有者必须释放与获取次数相同次数的互斥量。嵌套深度可达 250 层。

- L13-13(8) 互斥量包含一个时间戳，用于指示上次释放的时间。μC/OS-III 假设存在一个自由运行计数器，允许应用程序进行时间测量。释放互斥量时，会读取自由运行计数器并将其值放入此字段，该值在 OSMutexPend() 返回时被返回。

应用程序代码绝不应直接访问此数据结构中的任何字段。相反，应始终使用 μC/OS-III 提供的 API。

在应用程序使用互斥信号量（互斥量）之前，必须先创建它。清单 13-14 展示了如何创建互斥量。

```
OS_MUTEX MyMutex; (1)

void MyTask (void *p_arg)
{
    OS_ERR err;
    :
    :
    OSMutexCreate(&MyMutex, (2)
                  "My Mutex", (3)
                  &err); (4)
    /* Check "err" */
    :
}
```

### 清单 13-14 创建互斥量

- L13-14(1) 应用程序必须声明类型为 OS_MUTEX 的变量。该变量将被其他互斥服务引用。

- L13-14(2) 通过调用 OSMutexCreate() 创建互斥量，并传递在 (1) 中分配的互斥量的地址。

- L13-14(3) 为互斥量分配一个 ASCII 名称，调试器或 µC/Probe 可使用该名称轻松标识此互斥量。名称长度没有实际限制，因为 µC/OS-III 存储指向 ASCII 字符串的指针，而不是构成字符串的实际字符。

- L13-14(4) OSMutexCreate() 根据调用结果返回一个错误代码。如果所有参数都有效，err 将包含 OS_ERR_NONE。

请注意，由于互斥量始终是二进制信号量，因此无需初始化互斥量计数器。

任务在访问共享资源之前，通过调用 OSMutexPend() 等待互斥信号量，如清单 13-15 所示（有关参数的详细信息，请参见第 383 页的附录 A，“µC/OS-III API 参考”）。

```
OS_MUTEX  MyMutex;

void  myTask (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    ;
    while (DEF_ON) {
        OSMutexPend(&MyMutex,
                    10,                                    /* (1) Pointer to mutex */
                    OS_OPT_PEND_BLOCKING,                  /* Wait up until this time for the mutex */
                    &ts,                                   /* Option(s) */
                    &err);                                 /* Timestamp of when mutex was released */
                                                   /* Pointer to Error returned */
        ;
        /* Check "err" */
        /* (2) */
        OSMutexPost(&MyMutex,
                    OS_OPT_POST_NONE,                    /* (3) Pointer to mutex */
                    &err);                               /* Pointer to Error returned */
        /* Check "err" */
        ;
        ;
    }
}
```

### 清单 13-15 等待（或挂起）互斥信号量

L13-15(1) 调用时，OSMutexPend() 首先检查传递给此函数的参数，以确保它们具有有效值。

如果互斥量可用，OSMutexPend() 假设调用任务现在是互斥量的所有者，并将指向任务 OS_TCB 的指针存储在 p_mutex->OwnerTCBPtr 中，将任务的优先级保存在 p_mutex->OwnerOriginalPrio 中，并将互斥量嵌套计数器设置为 1。OSMutexPend() 然后以 OS_ERR_NONE 的错误代码返回给其调用者。

如果调用 OSMutexPend() 的任务已经拥有互斥量，OSMutexPend() 只需递增嵌套计数器。应用程序可以将 OSMutexPend() 调用嵌套多达 250 层。在这种情况下，返回的错误将指示 OS_ERR_MUTEX_OWNER。

如果互斥量已由另一个任务拥有且指定了 OS_OPT_PEND_NON_BLOCKING，OSMutexPend() 将返回，因为该任务不愿意等待其所有者释放互斥量。

如果互斥量由低优先级任务拥有，µC/OS-III 将提升所有者的优先级以匹配当前任务的优先级。

如果将 OS_OPT_PEND_BLOCKING 指定为选项，调用任务将被插入到等待互斥量可用的任务列表中。该任务按优先级顺序插入列表，等待互斥量的最高优先级任务位于列表开头。

如果进一步指定非零超时，该任务还将被插入到时钟列表中。超时为零值表示愿意永远等待互斥量被释放。

然后将调用调度器，因为当前任务无法再运行（它正在等待互斥量被释放）。调度器将运行下一个可运行的最高优先级任务。

当互斥量最终被释放且调用 OSMutexPend() 的任务再次成为最高优先级任务时，将检查任务状态以确定 OSMutexPend() 返回给其调用者的原因。可能性如下：

- 1) 互斥量已授予等待任务
- 2) 挂起已被另一个任务中止
- 3) 互斥量未在指定超时内发布
- 4) 互斥量已被删除

OSMutexPend() 返回时，调用者通过适当的错误代码获知结果。

L13-15(2) 如果 OSMutexPend() 返回且 err 设置为 OS_ERR_NONE，则假设调用任务现在拥有资源并可以继续访问它。如果 err 包含其他任何内容，则 OSMutexPend() 要么超时（如果超时参数非零），要么挂起被另一个任务中止，要么互斥量被另一个任务删除。始终检查返回的错误代码非常重要，不要假设一切都按计划进行。

如果“err”为 OS_ERR_NESTING_OWNER，则调用者尝试在同一互斥量上挂起。

L13-15(3) 当您的任务完成对资源的访问后，必须调用 OSMutexPost() 并指定同一互斥量。同样，OSMutexPost() 首先检查传递给此函数的参数，以确保它们包含有效值。

OSMutexPost() 现在调用 OS_TS_GET() 以获取当前时间戳并将该信息放入互斥量中，该信息将由 OSMutexPend() 使用。

OSMutexPost() 递减嵌套计数器，如果仍非零，OSMutexPost() 返回给调用者。在这种情况下，当前所有者尚未完全释放互斥量。错误代码将指示 OS_ERR_MUTEX_NESTING。

如果没有任务等待互斥量，OSMutexPost() 将 p_mutex->OwnerTCBPtr 设置为 NULL 指针并清除互斥量嵌套计数器。

如果 µC/OS-III 不得不提升互斥量所有者的优先级，此时将其恢复到原始优先级。

然后从挂起列表中提取等待互斥量的最高优先级任务并将互斥量授予它。这是一个快速操作，因为挂起列表按优先级排序。

将调用调度器以查看新互斥量所有者的优先级是否高于当前任务。如果是，µC/OS-III 将上下文切换到新互斥量所有者。

应当注意，一次只应获取一个互斥量。事实上，强烈建议在获取互斥量时，不要获取任何其他内核对象。

## 13-5 应该使用信号量而不是互斥量吗？

如果竞争共享资源的任务都没有需要满足的截止期限，可以使用信号量代替互斥量。

但是，如果有需要满足的截止期限，在访问共享资源之前应使用互斥量。信号量会受到无界优先级反转的影响，而互斥量则不会。

## 13-6 死锁（或致命拥抱）

死锁（也称为致命拥抱）是一种情况，其中两个任务各自在不知情的情况下等待对方持有的资源。

假设任务 T1 独占资源 R1，任务 T2 独占资源 R2，如清单 13-16 的伪代码所示。

```
void T1 (void *p_arg)
{
    while (DEF_ON) {
        Wait for event to occur;             (1)
        Acquire M1;                          (2)
        Access R1;                           (3)
        :
        \------- Interrupt!                  (4)
        :
        Acquire M2;                          (8)
        Access R2;                           (9)
    }
}
```





```
void T2 (void *p_arg)
{
    while (DEF_ON) {
        Wait for event to occur;    (5)
        Acquire M2;                 (6)
        Access R2;
        :
        Acquire M1;                 (7)
        Access R1;
    }
}
```

### 代码清单 13-16 死锁问题

- L13-16(1) 假设任务 T1 等待的事件发生，且 T1 现为必须执行的最高优先级任务。
- L13-16(2) 任务 T1 执行并获取互斥量 M1。
- L13-16(3) 访问资源 R1。
- L13-16(4) 发生中断，导致 CPU 切换到任务 T2，因为 T2 现为最高优先级任务。实际上，当任务被挂起且 CPU 交给另一个任务时，这可能是一个阻塞调用。
- L13-16(5) ISR 是任务 T2 等待的事件，因此 T2 恢复执行。
- L13-16(6) 任务 T2 获取互斥量 M2，并能够访问资源 R2。
- L13-16(7) 任务 T2 尝试获取互斥量 M1，但 µC/OS-III 知道互斥量 M1 由另一个任务拥有。
- L13-16(8) µC/OS-III 切换回任务 T1，因为任务 T2 无法继续。它需要互斥量 M1 来访问资源 R1。
- L13-16(9) 任务 T1 现尝试访问互斥量 M2，但不幸的是，互斥量 M2 由任务 T2 拥有。此时，两个任务发生死锁。

避免死锁的技术要求任务：

- 不要一次获取多个互斥量
- 不要直接获取互斥量（即，让它们隐藏在驱动程序和可重入库调用中）
- 在继续之前获取所有资源
- 始终按相同顺序获取资源

µC/OS-III 允许调用任务在获取信号量或互斥量时指定超时。此功能可以打破死锁，但相同的死锁可能会在以后再次发生，或多次发生。如果在一定时间内信号量或互斥量不可用，请求资源的任务将恢复执行，µC/OS-III 返回一个错误代码，指示发生了超时。返回错误代码可防止任务认为它已正确获取资源。

伪代码通过首先获取所有资源来避免死锁，如代码清单 13-17 所示。

```
void T1 (void *p_arg)
{
 while (DEF_ON) {
 Wait for event to occur;
 Acquire M1;
 Acquire M2;
 Access R1;
 Access R2;
 }
}

void T2 (void *p_arg)
{
 while (DEF_ON) {
 Wait for event to occur;
 Acquire M1;
 Acquire M2;
 Access R1;
 Access R2;
 }
}
```

### 代码清单 13-17 死锁避免 – 首先全部获取并按相同顺序

按相同顺序获取所有互斥量的伪代码如代码清单 13-18 所示。这与前面的示例类似，区别在于不需要首先获取所有互斥量，只需确保两个任务按相同顺序获取互斥量即可。

```
void T1 (void *p_arg){
while (DEF_ON) {
Wait for event to occur;
Acquire M1;
Access R1;
Acquire M2;
Access R2;
}
}

void T2 (void *p_arg)
{
while (DEF_ON) {
Wait for event to occur;
Acquire M1;
Access R1;
Acquire M2;
Access R2;
}
}
```

### 代码清单 13-18 死锁避免 – 按相同顺序获取

## 13-7 总结

使用的互斥机制取决于代码访问共享资源的速度，如表 13-4 所示。

| 资源共享方法 | 何时使用？ |
| :--- | :--- |
| 禁用/启用中断 | 当访问共享资源非常快（仅读取或写入少数几个变量）且访问速度实际上快于 µC/OS-III 的中断禁用时间时。强烈建议不要使用此方法，因为它会影响中断延迟。 |
| 锁定/解锁调度器 | 当访问共享资源的时间长于 µC/OS-III 的中断禁用时间，但短于 µC/OS-III 的调度器锁定时间时。锁定调度器的效果与将锁定调度器的任务设为最高优先级任务相同。建议不要使用此方法，因为这违背了使用 µC/OS-III 的初衷。但是，这比禁用中断更好的方法，因为它不影响中断延迟。 |
| 信号量 | 当所有需要访问共享资源的任务都没有截止时间时。这是因为信号量可能导致无界优先级反转。但是，信号量服务的执行速度略快于互斥信号量。 |
| 互斥信号量 | 这是访问共享资源的首选方法，尤其是当需要访问共享资源的任务有截止时间时。请记住，互斥信号量具有内置的优先级继承机制，可避免无界优先级反转。但是，互斥信号量服务的执行速度略慢于信号量，因为所有者的优先级可能需要更改，这需要 CPU 处理。 |

表 13-4 资源共享总结

# 第 14 章

## 同步

本章重点介绍任务如何将其活动与中断服务例程（ISR）或其他任务同步。

当 ISR 执行时，它可以向任务发送信号，告知任务感兴趣的事件已发生。向任务发送信号后，ISR 退出，并根据被信号任务的优先级运行调度器。随后，被信号任务可以服务中断设备，或以其他方式响应该事件。只要可能，最好从任务级别服务中断设备，因为这可以减少中断被禁用的时间，并且代码更易于调试。

µC/OS-III 中有两种基本的同步机制：信号量和事件标志。

## 14-1 信号量

如第 13 章“资源管理”（第 217 页）中所定义，信号量是大多数多任务内核提供的一种协议机制。信号量最初用于控制对共享资源的访问。但是，如第 12 章所述，存在更好的机制来保护对共享资源的访问。信号量最适合用于将 ISR 与任务同步，或将任务与另一个任务同步，如图 14-1 所示。

请注意，信号量被绘制为一个标志，以指示它用于发出事件发生的信号。信号量的初始值通常为零 (0)，表示事件尚未发生。

标志旁边的值“N”表示信号量可以累积事件或计数。可以用非零值初始化信号量，表示信号量最初包含该数量的事件。ISR（或任务）可以多次向信号量发布（或发出信号），信号量将记住它被发布了多少次。

另外，接收任务附近的小沙漏表示该任务可以选择指定超时。此超时表示任务愿意在一定时间内等待信号量被发出信号（或发布）。如果在该时间内未发出信号量信号，µC/OS-III 将恢复任务并返回一个错误代码，指示任务是因为超时而变为可运行状态，而不是因为信号量被发出信号。

![](img/ef2060a572efd7e3a5e73acf821080ba_261_0.png)

图 14-1 µC/OS-III 信号量服务

可对信号量执行多种操作，如表 14-1 和图 14-1 所示。但是，在本章中，我们将只讨论最常用的三个函数：OSSemCreate()、OSSemPend() 和 OSSemPost()。其他函数在附录 A“µC/OS-III API 参考”（第 383 页）中描述。还要注意，每个信号量函数都可从任务调用，但只有 OSSemPost() 可由 ISR 调用。

| 函数名称 | 操作 |
| :--- | :--- |
| OSSemCreate() | 创建一个信号量。 |
| OSSemDel() | 删除一个信号量。 |
| OSSemPend() | 等待一个信号量。 |
| OSSemPendAbort() | 中止对信号量的等待。 |
| OSSemPost() | 发出信号量信号。 |
| OSSemSet() | 强制将信号量计数设置为所需值。 |

用于同步时，信号量使用计数器跟踪其被发出信号的次数。计数器的值可以在 0 到 255、65,535 或 4,294,967,295 之间，具体取决于信号量机制是使用 8 位、16 位还是 32 位实现。对于 µC/OS-III，信号量的最大值由数据类型 OS_SEM_CTR（参见 OS_TYPE.H）确定，可根据需要更改（假设可以访问 µC/OS-III 的源代码）。除了信号量的值外，µC/OS-III 还跟踪等待信号量被发出信号的任务。





## 14-1-1 单边会合

图 14-2 显示，任务可以通过使用信号量与 ISR（或另一个任务）同步。在这种情况下，不会交换数据，但会指示 ISR 或任务（左侧）已发生。使用信号量进行这种类型的同步称为单边会合。

![](img/ef2060a572efd7e3a5e73acf821080ba_263_0.png)

图 14-2 单边会合

当任务发起 I/O 操作并等待（即，调用 OSSemPend()）信号量被发布（posted）时，使用单边会合。当 I/O 操作完成时，ISR（或另一个任务）发布信号量（即，调用 OSSemPost()），任务恢复执行。此过程也在图 14-3 的时间轴上显示，并如下描述。ISR 和任务的代码如清单 14-1 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_263_1.png)

图 14-3 单边会合，时序图

- F14-3(1) 正在执行高优先级任务。该任务需要与 ISR 同步（即，等待 ISR 发生）并调用 OSSemPend()。
- F14-3(2)
- F14-3(3)
- F14-3(4) 由于 ISR 尚未发生，该任务将被放置在信号量的等待列表中，直到事件发生。µC/OS-III 的调度程序将选择下一个最重要的任务并上下文切换到该任务。
- F14-3(5) 低优先级任务执行。
- F14-3(6) 原任务等待的事件发生。低优先级任务立即被抢占（假设中断已启用），CPU 向该事件的中断处理程序传递向量。
- F14-3(7)
- F14-3(8) ISR 处理中断设备，然后调用 OSSemPost() 发布信号量。当 ISR 完成时，将调用 µC/OS-III。
- F14-3(9)
- F14-3(10) µC/OS-III 发现有更高优先级的任务正在等待此事件发生，并上下文切换回原任务。
- F14-3(11) 原任务在调用 OSSemPend() 后立即恢复执行。

```
OS_SEM  MySem;

void  MyISR (void)
{
    OS_ERR  err;

/* Clear the interrupting device */
    OSSemPost(&MySem,
               OS_OPT_POST_1,
              &err);
/* Check "err" */
}

void  MyTask (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    while (DEF_ON) {
        OSSemPend(&MySem,
                  10,
                  OS_OPT_PEND_BLOCKING,
                  &ts,
                  &err);
/* Check "err" */
    }
}
```

## 清单 14-1 对信号量进行 Pend（或等待）

关于此过程，有几点有趣的事情值得注意。首先，任务不需要知道幕后发生的细节。就任务而言，它调用了一个函数（OSSemPend()），该函数将在它等待的事件发生时返回。其次，µC/OS-III 通过选择下一个最重要的任务来最大限度地利用 CPU，该任务将执行直到 ISR 发生。事实上，ISR 可能在许多毫秒后才发生，在此期间，CPU 将处理其他任务。就等待信号量的任务而言，它在等待期间不消耗 CPU 时间。最后，等待信号量的任务将在事件发生后立即执行（假设它是需要运行的最重要任务）。

## 14-1-2 信用跟踪

如前所述，信号量“记住”它被发布（posted）的次数。换句话说，如果在等待事件的任务成为最高优先级任务之前，ISR 发生多次，信号量将记录它被发布的次数。当该任务成为最高优先级的就绪运行任务时，它将执行与 ISR 发布次数相同的次数，且不会阻塞。这称为信用跟踪，如图 14-4 所示，并如下描述。

![](img/ef2060a572efd7e3a5e73acf821080ba_266_0.png)

图 14-4 信号量信用跟踪

- F14-4(1) 正在执行高优先级任务。
- F14-4(2)
- F14-4(3) 发生一个针对低优先级任务的事件，抢占了该任务（假设中断已启用）。ISR 执行并发布信号量。此时信号量计数为 1。
- F14-4(4)
- F14-4(5)
- F14-4(6) ISR 结束时调用 µC/OS-III，以查看 ISR 是否导致更高优先级的任务准备好运行。由于 ISR 是低优先级任务正在等待的事件，µC/OS-III 将在中断发生的确切位置恢复执行更高优先级的任务。
- F14-4(7) 高优先级任务恢复执行并继续运行。
- F14-4(8)
- F14-4(9) 中断第二次发生。ISR 执行并发布信号量。此时信号量计数为 2。
- F14-4(10)
- F14-4(11)
- F14-4(12) ISR 结束时调用 µC/OS-III，以查看 ISR 是否导致更高优先级的任务准备好运行。由于 ISR 是低优先级任务正在等待的事件，µC/OS-III 在中断发生的确切位置恢复执行更高优先级的任务。
- F14-4(13)
- F14-4(14) 高优先级任务恢复执行并实际终止了它正在进行的工作。然后该任务将调用 µC/OS-III 服务之一，等待“其”事件发生。
- F14-4(15)
- F14-4(16) µC/OS-III 将选择下一个最重要的任务，恰好是等待该事件的任务，并上下文切换到该任务。
- F14-4(17) 新任务执行，并将知道 ISR 发生了两次，因为信号量计数为 2。该任务将相应地处理此问题：

## 14-1-3 多个任务等待同一信号量

多个任务可以等待同一信号量，每个任务都有自己的超时，如图 14-5 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_268_0.png)

当信号量被发布（无论是由 ISR 还是任务）时，µC/OS-III 将等待信号量的最高优先级任务设置为就绪运行。但是，也可以指定所有等待信号量的任务都设置为就绪运行。这称为广播，通过在调用 OSSemPost() 时指定 OS_OPT_POST_ALL 作为选项来实现。如果任何等待任务的优先级高于先前运行的任务，µC/OS-III 将执行 OSSemPost() 设置为就绪的最高优先级任务。

广播是一种常用技术，用于同步多个任务并使它们同时开始执行。但是，我们想要同步的一些任务可能没有等待信号量。通过结合信号量和事件标志，可以相当容易地解决此问题。这将在检查事件标志后描述。

## 14-1-4 信号量内部（用于同步）

请注意，本节介绍的部分材料也包含在第 13 章“资源管理”（第 217 页）中，因为信号量在该章中也进行了讨论。但是，此处介绍的材料适用于用于同步的信号量，因此会有些许不同。

计数信号量允许 0 到 255、65,535 或 4,294,967,295 之间的值，具体取决于信号量机制是使用 8、16 还是 32 位实现。对于 µC/OS-III，信号量的最大值由数据类型 OS_SEM_CTR（参见 OS_TYPE.H）决定，可根据需要更改（假设可以访问 µC/OS-III 的源代码）。除了信号量的值之外，µC/OS-III 还会跟踪等待信号量可用性的任务。

应用程序员可以创建无限数量的信号量（仅受可用 RAM 限制）。µC/OS-III 中的信号量服务以 OS_Sem???() 前缀开头，可供应用程序员使用的服务在附录 A“µC/OS-III API 参考”（第 383 页）中描述。信号量服务通过在 OS_CFG.H 中将配置常量 OS_CFG_SEM_EN 设置为 1 来在编译时启用。

信号量必须在应用程序使用之前创建。清单 14-3 显示了如何创建信号量。

如前所述，信号量是由 OS_SEM 数据类型定义的内核对象，该类型派生自结构体 os_sem（参见 OS.H），如清单 14-2 所示。µC/OS-III 提供的用于管理信号量的服务在文件 OS_SEM.C 中实现。µC/OS-III 许可证持有者可以访问源代码。

```c
typedef struct os_sem OS_SEM;

struct os_sem {
    OS_OBJ_TYPE Type;
    CPU_CHAR *NamePtr;
    OS_PEND_LIST PendList;
    OS_SEM_CTR Ctr;
    CPU_TS TS;
};
```




L14-2(1) 在 µC/OS-III 中，所有结构都被赋予一个数据类型。事实上，所有数据类型都以 'OS_' 开头且全为大写。当声明信号量时，只需使用 OS_SEM 作为用于声明信号量的变量的数据类型。

L14-2(2) 结构以 "类型" 字段开头，这使得 µC/OS-III 能够将其识别为信号量。换句话说，其他内核对象也会将 "类型" 作为结构的第一个成员。如果向函数传递一个内核对象，µC/OS-III 将确认传递的是正确的数据类型。例如，如果将消息队列 (OS_Q) 传递给信号量服务（例如 OSSemPend()），µC/OS-III 将识别出传递了无效对象，并相应地返回错误代码。

L14-2(3) 每个内核对象都可以赋予一个名称，以便调试器或 µC/Probe 更容易识别它们。此成员仅是指向 ASCII 字符串的指针，假设该字符串以 NULL 结尾。

L14-2(4) 由于可能有多个任务在等待（或挂起）信号量，因此信号量对象包含一个挂起列表，如第 10 章 "挂起列表（或等待列表）" 第 185 页所述。

L14-2(5) 信号量包含一个计数器。如上所述，该计数器可以实现为 8 位、16 位或 32 位值，具体取决于数据类型 OS_SEM_CTR 在 OS_TYPE.h 中的声明方式。µC/OS-III 使用此计数器跟踪信号量被信号的次数，该字段通常由 OSSemCreate() 初始化为零。

L14-2(6) 信号量包含一个时间戳，用于指示信号量上次被信号（或发布）的时间。µC/OS-III 假设存在一个自由运行计数器，允许应用程序进行时间测量。当信号量被信号时，读取自由运行计数器并将值放在此字段中，调用 OSSemPend() 时会返回该值。此值允许应用程序确定信号执行的时间，或者任务从信号中获取 CPU 控制权所花费的时间。在后一种情况下，调用 OS_TS_GET() 以确定当前时间戳并计算差值。

即使对于了解 OS_SEM 数据类型内部结构的用户，应用程序代码也绝不应直接访问此数据结构中的任何字段。相反，应始终使用 µC/OS-III 提供的 API。

信号量必须在被应用程序使用之前创建。清单 14-3 展示了如何创建信号量。

```
OS_SEM MySem;                                  (1)

void MyCode (void)
{
    OS_ERR err;
    :
    OSSemCreate(&MySem,                        (2)
               "My Semaphore",                 (3)
               (OS_SEM_CTR)0,                  (4)
               &err);                          (5)
    /* Check "err" */
    :
}
```

## 清单 14-3 创建信号量

- L14-3(1) 应用程序必须声明一个类型为 OS_SEM 的变量。该变量将被其他信号量服务引用。

- L14-3(2) 通过调用 OSSemCreate() 创建信号量，并传递在 (1) 中分配的信号量的地址。

- L14-3(3) 为信号量分配一个 ASCII 名称，调试器或 µC/Probe 可使用该名称轻松标识此信号量。

- L14-3(4) 当将信号量用作信号机制时，将信号量初始化为零 (0)。

- L14-3(5) OSSemCreate() 根据调用结果返回一个错误代码。如果所有参数都有效，err 将包含 OS_ERR_NONE。

OSSemCreate() 对传递给此函数的参数进行检查，并仅初始化用于信号的 OS_SEM 类型变量的内容。

任务通过调用 OSSemPend() 等待来自 ISR 或另一个任务的信号，如清单 14-4 所示（有关参数的详细信息，请参见附录 A “µC/OS-III API 参考” 第 383 页）。

```
OS_SEM MySem;

void  MyCode (void)
{
    OS_ERR  err;
    :
    OSSemCreate(&MySem,
               "My Semaphore",
               (OS_SEM_CTR)0,
               &err);
    /* Check "err" */
}
```

## 清单 14-4 等待（或挂起）信号量

L14-4(1) 调用时，OSSemPend() 首先检查传递给此函数的参数，以确保它们具有有效值。

如果信号量计数器（OS_SEM 的 .Ctr）大于零，则计数器递减且 OSSemPend() 返回，这表示信号已发生。这是调用者期望的结果。

如果信号量计数器为零，这表示信号尚未发生，调用任务可能需要等待信号量被释放。如果将 OS_OPT_PEND_NON_BLOCKING 指定为选项（任务不阻塞），OSSemPend() 将立即返回给调用者，返回的错误代码将指示信号未发生。

如果将 OS_OPT_PEND_BLOCKING 指定为选项，调用任务将被插入到等待信号量被信号的任务列表中。任务按优先级顺序插入列表，等待信号量的最高优先级任务位于列表开头，如图 14-6 所示。

如果进一步指定非零超时，任务还将被插入到时钟列表中。超时为零值表示调用任务愿意永远等待信号量被信号。

然后调用调度器，因为当前任务无法运行（它正在等待信号量被信号）。调度器将运行下一个就绪的最高优先级任务。

当信号量被信号且调用 OSSemPend() 的任务再次成为最高优先级任务时，将检查任务状态以确定 OSSemPend() 返回给其调用者的原因。可能性如下：

- 1) 信号量已被信号
- 2) 挂起被另一个任务中止
- 3) 信号量在指定超时内未被信号
- 4) 信号量已被删除

当 OSSemPend() 返回时，调用者通过相应的错误代码获知上述结果。

L14-4(2) 如果 OSSemPend() 返回且 err 设置为 OS_ERR_NONE，则假设信号量已被信号，任务可以继续处理引起信号的 ISR 或任务。如果 err 包含其他内容，OSSemPend() 要么超时了（如果超时参数非零），要么挂起被另一个任务中止，要么信号量被另一个任务删除。始终检查返回的错误代码非常重要，不要假设一切都按预期进行。

要信号一个任务（无论是来自 ISR 还是任务），只需调用 OSSemPost()，如清单 14-5 所示。

```
OS_SEM  MySem;

void  MyISR  (void)
{
    OS_ERR  err;

    :
    OSSemPost(&MySem,             (1)
             OS_OPT_POST_1,       (2)
             &err);               (3)
    /* Check "err" */
    :
}
```

## 清单 14-5 发布（或信号）信号量

- L14-5(1) 你的任务通过调用 OSSemPost() 来信号（或发布到）信号量。通过传递其地址来指定要发布的信号量。信号量必须事先已创建。

- L14-5(2) 下一个参数指定任务希望如何发布。有多个选项可供选择。

指定 OS_OPT_POST_1，这表示仅向一个任务发布，以防有多个任务正在等待信号量。将被设为就绪运行的任务将是等待信号量的最高优先级任务。如果有多个任务处于相同优先级，则仅其中一个会被设为就绪运行。如图 14-6 所示，等待的任务按优先级排序（HPT 表示高优先级任务，LPT 表示低优先级任务）。从列表中提取 HPT 是一项快速操作。

如果指定 OS_OPT_POST_ALL，所有正在等待信号量的任务都将被发布并设为就绪运行。

调用任务可以将选项 OS_OPT_POST_NO_SCHED “添加”到上述两个选项中的任何一个，以指示 OSSemPost() 结束时不应调用调度器，可能是因为将执行其他发布操作，并且应在完成后进行重新调度。这意味着信号已执行，但即使有更高优先级任务，调度器也不会被调用。




等待信号量被发出。这允许调用任务执行其他 post 函数（如有需要），并使所有 post 同时生效。请注意，OS_OPT_POST_NO_SCHED 是“可叠加”的，这意味着它可以与前面的任一选项一起使用。您可以指定：

- OS_OPT_POST_1
- OS_OPT_POST_ALL
- OS_OPT_POST_1 + OS_OPT_POST_NO_SCHED
- OS_OPT_POST_ALL + OS_OPT_POST_NO_SCHED

## OS 信号量

![](img/ef2060a572efd7e3a5e73acf821080ba_275_0.png)

图 14-6 等待信号量的任务

L14-5(3) OSSemPost() 根据调用结果返回一个错误代码。如果调用成功，err 将包含 OS_ERR_NONE。否则，错误代码将指示错误原因（有关 OSSemPost() 的可能错误代码列表，请参见第 383 页的附录 A，“µC/OS-III API 参考”。）

## 14-2 任务信号量

使用信号量对任务进行信号通知是一种非常流行的同步方法，在 μC/OS-III 中，每个任务都有自己的内置信号量。此功能不仅简化了代码，而且比使用单独的信号量对象更高效。内置到每个任务中的信号量如图 14-7 所示。

μC/OS-III 中的任务信号量服务以 OSTaskSem???() 前缀开头，应用程序员可用的服务在附录 A，“µC/OS-III API 参考”第 383 页中有描述。任务信号量内置于 μC/OS-III 中，不能像其他服务那样在编译时禁用。任务信号量的代码位于 OS_TASK.C 中。

如果代码在事件发生时知道应向哪个任务发送信号，请使用此功能。例如，如果收到以太网控制器的中断，请通知负责处理接收到的数据包的任务，因为最好使用任务而不是 ISR 来执行此处理。

![](img/ef2060a572efd7e3a5e73acf821080ba_276_0.png)

图 14-7 内置于任务中的信号量

可以对任务信号量执行多种操作，如表 14-2 所示。

| 函数名 | 操作 |
|---|---|
| OSTaskSemPend() | 等待任务信号量。 |
| OSTaskSemPendAbort() | 中止对任务信号量的等待。 |
| OSTaskSemPost() | 向任务发送信号。 |
| OSTaskSemSet() | 将信号量计数强制设置为所需值。 |

表 14-2 任务信号量 API 摘要

### 14-2-1 等待（即挂起）任务信号量

创建任务时，它会自动创建一个初始值为零 (0) 的内部信号量。等待任务信号量非常简单，如清单 14-6 所示。

```
void MyTask (void *p_arg)
{
    OS_ERR err;
    CPU_TS ts;
    :
    while (DEF_ON) {
        OSTaskSemPend(10,
                      OS_OPT_PEND_BLOCKING,
                      &ts,
                      &err);
        /* Check "err" */
        :
    }
}
```

清单 14-6 等待（或挂起）任务的内部信号量

- L14-6(1) 任务通过调用 OSTaskSemPend() 对任务信号量进行挂起（或等待）。无需指定哪个任务，因为默认为当前任务。第一个参数是以时钟滴答数指定的超时时间。实际超时时间显然取决于滴答频率。如果滴答频率（请参见 OS_CFG_APP.H）设置为 1000，则 10 个滴答的超时表示 10 毫秒。指定超时为零 (0) 表示任务将永远等待任务信号量。

- L14-6(2) 第二个参数指定如何挂起。有两个选项：OS_OPT_PEND_BLOCKING 和 OS_OPT_PEND_NON_BLOCKING。阻塞选项表示，如果任务信号量未被发出（或 post），则任务将等待，直到信号量被发出、挂起被另一个任务中止，或超时到期。

- L14-6(3) 当信号量被发出时，μC/OS-III 读取一个“时间戳”并将其放入接收任务的 OS_TCB 中。当 OSTaskSemPend() 返回时，时间戳的值将放入局部变量“ts”中。此功能捕获信号实际发生的“时间”。调用 OS_TS_GET() 读取当前时间戳并计算差值。这样可以确定任务从发布任务或 ISR 接收信号花了多长时间。

- L14-6(4) OSTaskSemPend() 根据调用结果返回一个错误代码。如果调用成功，err 将包含 OS_ERR_NONE。否则，错误代码将指示错误原因（有关 OSTaskSemPend() 的可能错误代码列表，请参见第 383 页的附录 A，“µC/OS-III API 参考”。）

### 14-2-2 发布（即信号通知）任务信号量

ISR 或任务通过调用 OSTaskSemPost() 向任务发送信号，如清单 14-7 所示。

```
OS_TCB  MyTaskTCB;

void  MyISR (void *p_arg)
{
    OS_ERR  err;


    OSTaskSemPost(&MyTaskTCB,        (1)
                 OS_OPT_POST_NONE,   (2)
                 &err);              (3)

    /* Check "err" */
    :
    :
}
```

清单 14-7 发布（或信号通知）信号量

- L14-7(1) 任务通过调用 OSTaskSemPost() 对任务进行 post（或信号通知）。必须传递所需任务的 OS_TCB 地址。当然，该任务必须存在。

- L14-7(2) 下一个参数指定用户希望如何 post。只有两个选项。

指定 OS_OPT_POST_NONE，表示使用在 post 信号量后调用调度器的默认选项。

或者，指定 OS_OPT_POST_NO_SCHED 表示在 OSTaskSemPost() 结束时不调用调度器，可能是因为还有其他 post 操作，重新调度将在完成后进行（最后一次 post 不会指定此选项）。

- L14-7(3) OSTaskSemPost() 根据调用结果返回一个错误代码。如果调用成功，err 将包含 OS_ERR_NONE。否则，错误代码将指示错误原因（有关 OSTaskSemPost() 的可能错误代码列表，请参见第 383 页的附录 A，“µC/OS-III API 参考”。）

### 14-2-3 双方会合

两个任务可以通过使用两个任务信号量来同步它们的活动，如图 14-8 所示，这称为 _双方会合_。双方会合与单方会合类似，区别在于两个任务必须在继续之前相互同步。双方会合不能在任务和 ISR 之间执行，因为 ISR 不能等待信号量。

![](img/ef2060a572efd7e3a5e73acf821080ba_279_0.png)

双方会合的代码如清单 14-8 所示。当然，双方会合可以使用两个独立的信号量，但内置任务信号量使设置这种同步类型变得非常简单。

```
OS_TCB MyTask1_TCB;
OS_TCB MyTask2_TCB;

void Task1 (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    while (DEF_ON) {
        :
        OSTaskSemPost(&MyTask2_TCB,
                       OS_OPT_POST_NONE,
                       &err);   (1)

        /* Check "err" */
        OSTaskSemPend(&MyTask1_TCB,
                       OS_OPT_PEND_BLOCKING,
                       &ts,
                       &err);   (2)

        /* Check "err" */
        :
    }
}

void Task2 (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    while (DEF_ON) {
        :
        OSTaskSemPost(&MyTask1_TCB,
                       OS_OPT_POST_NONE,
                       &err);   (3)

        /* Check "err" */
        OSTaskSemPend(&MyTask2_TCB,
                       OS_OPT_PEND_BLOCKING,
                       &ts,
                       &err);   (4)

        /* Check "err" */
        :
    }
}
```

清单 14-8 任务同步其活动

- L14-8(1) 任务 #1 正在执行并向任务 #2 的信号量发送信号。

- L14-8(2) 任务 #1 在其内部信号量上挂起以与任务 #2 同步。因为任务 #2 尚未执行，任务 #1 被阻塞，等待其信号量被发出。µC/OS-III 进行上下文切换到任务 #2。

- L14-8(3) 任务 #2 执行，并向任务 #1 的信号量发送信号。

- L14-8(4) 由于已经发出信号，任务 #2 现在已与任务 #1 同步。如果任务 #1 的优先级高于任务 #2，µC/OS-III 将切换回任务 #1。否则，任务 #2 继续执行。

## 14-3 事件标志

当任务需要与多个事件的发生进行同步时，使用事件标志。当任何事件发生时，任务可以同步，这称为析取同步（逻辑 OR）。当所有事件都发生时，任务也可以同步，这称为合取同步（逻辑 AND）。析取同步和合取同步如图 14-9 所示。

应用程序员可以创建无限数量的事件标志组（仅受可用 RAM 限制）。μC/OS-III 中的事件标志服务以 `OSFlag???()` 前缀开头。应用程序员可用的服务在附录 A，“µC/OS-III API 参考”第 383 页中有描述。

事件标志服务的代码位于文件 `OS_FLAG.C` 中，并在编译时通过在 `OS_CFG.H` 中将配置常量 `OS_CFG_FLAG_EN` 设置为 1 来启用。





![](img/ef2060a572efd7e3a5e73acf821080ba_282_0.png)

图 14-9 事件标志

**F14-9(1)** µC/OS-III“事件标志组”是类型为 `OS_FLAG_GRP`（参见 `OS.H`）的内核对象，由一系列位组成（8 位、16 位或 32 位，取决于在 `OS_TYPE.H` 中定义的数据类型 `OS_FLAGS`）。事件标志组还包含一个等待某些（或全部）位被置位（1）或清除（0）的任务列表。事件标志组必须在被任务和 ISR 使用之前创建。在启动 µC/OS-III 之前创建事件标志，或在应用程序代码的启动任务中创建。

**F14-9(2)** 任务或 ISR 可以向事件标志发布。此外，只有任务可以创建、删除和停止其他任务挂起于事件标志组。

**F14-9(3)** 任务可以等待（即挂起）事件标志组中的任意数量的位（即所有位的一个子集）。与所有 µC/OS-III 挂起调用一样，调用任务可以指定一个超时值，以便如果所需位在指定的时间（以 tick 为单位）内未被发布，则挂起的任务将恢复并被告知超时。

**F14-9(4)** 任务可以指定是要等待“任何”子集位（OR）被置位（或清除），还是要等待位子集中的“所有”位（AND）被置位（或清除）。

可以对事件标志执行多种操作，如表 14-3 所示。

| 函数名称 | 操作 |
| :--- | :--- |
| OSFlagCreate() | 创建事件标志组 |
| OSFlagDel() | 删除事件标志组 |
| OSFlagPend() | 挂起（即等待）事件标志组 |
| OSFlagPendAbort() | 中止等待事件标志组 |
| OSFlagPendGetFlagsRdy() | 获取导致任务就绪的标志 |
| OSFlagPost() | 向事件标志组发布标志 |

表 14-3 事件标志 API 摘要

## 14-3-1 使用事件标志

当任务或 ISR 向事件标志组发布时，所有等待条件已满足的任务都将恢复。

由应用程序确定事件标志组中每个位的含义，并且可以根据需要使用任意数量的事件标志组。在事件标志组中，例如，可以定义位 #0 表示温度传感器过低，位 #1 可能表示电池电压低，位 #2 可能表示开关被按下，等等。检测这些条件的代码（任务或 ISR）将通过调用 `OSFlagPost()` 设置相应的事件标志，而响应这些条件的任务将调用 `OSFlagPend()`。

清单 14-9 展示了如何使用事件标志。

```c
#define       TEMP_LOW      (OS_FLAGS)0x0001
#define       BAT_LOW       (OS_FLAGS)0x0002
#define       SW_PRESSED    (OS_FLAGS)0x0004

OS_FLAG_GRP   MyEventFlagGrp;

void  main (void)
{
    OS_ERR  err;

    OSInit(&err);
    :
    OSFlagCreate(&MyEventFlagGrp,
                 "My Event Flag Group",
                 (OS_FLAGS)0,
                 &err);
    /* Check "err" */
    :
    OSTaskStart(&err);
}

void  MyTask (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    while (DEF_ON) {
        OSFlagPend(&MyEventFlagGrp,
                   TEMP_LOW + BAT_LOW,
                   (OS_TICK)0,
                   (OS_OPT)OS_OPT_PEND_FLAG_SET_ANY,
                   &ts,
                   &err);
        /* Check "err" */
        :
    }
}

void MyISR (void)                                        (6)
{
    OS_ERR err;
    :
    OSFlagPost(MyEventFlagGrp,                            (7)
               BIT_0_LOW,
               (OS_OPT)OS_OPT_POST_FLAG_SET,
               &err);
    /* Check "err" */
}
```

## 清单 14-9 使用事件标志

- L14-9(1) 在事件标志组中定义一些位。

- L14-9(2) 声明一个类型为 OS_FLAG_GRP 的对象。此对象将在所有后续适用于此事件标志组的 µC/OS-III 调用中被引用。为便于讨论，假设事件标志在 OS_TYPE.H 中被声明为 16 位（即 CPU_INT16U 类型）。

- L14-9(3) 事件标志组必须在使用前被“创建”。最佳位置是在启动代码中，这样可以确保在 µC/OS-III 启动之前，没有任务或 ISR 能够使用该事件标志组。换句话说，创建事件标志组的最佳位置是在 main() 中。在示例中，事件标志组被赋予了一个名称，且所有位都以清除状态（即全零）开始。

- L14-9(4) 假设应用程序创建了“MyTask()”，该任务将挂起于事件标志组。

- L14-9(5) 要挂起于事件标志组，请调用 OSFlagPend() 并传递所需事件标志组的地址。

第二个参数指定任务将等待哪些位被置位（假设任务由置位位而非清除位触发）。

指定等待这些位被置位的时间。超时值为零（0）表示任务将永远等待。非零值表示任务将等待的 tick 数，如果所需位未被置位，则在该时间后恢复。

指定 OS_OPT_FLAG_SET_ANY 表示如果指定的两个位中的任意一个被置位，任务将唤醒。

当事件标志组被发布时，会读取并保存一个时间戳。此时间戳可用于确定对事件的响应时间。

OSFlagPend() 对传递的参数执行多项检查（例如，是否传递了 NULL 指针、无效选项等），并根据调用结果返回错误代码。如果调用成功，“err”将被设置为 OS_ERR_NONE。

- L14-9(6) 设置一个 ISR（也可以是任务）以检测产品电池电压何时过低（假设产品由电池供电）。ISR 向任务发出信号，让任务执行所需的任何纠正操作。

- L14-9(7) 在发布调用中指定所需的事件标志组以及 ISR 正在设置的哪个标志。第三个选项指定错误条件将作为置位位被“标记”。同样，该函数根据调用结果设置“err”。

事件标志通常用于两种目的：状态和瞬态事件。通常使用不同的事件标志组来分别处理这两者，如清单 14-10 所示。

任务或 ISR 可以报告状态信息，例如温度超过某个值、发动机或电机的 RPM 为零、油箱中有燃料等。这些状态信息不能被等待这些事件的任务“消耗”，因为状态由其他任务或 ISR 管理。与状态信息关联的事件标志由其他任务使用非阻塞等待调用来监控。

任务将报告瞬态事件，例如开关被按下、运动传感器检测到物体、发生爆炸等。响应这些事件的任务通常会阻塞等待这些事件中任何一个发生，并“消耗”该事件。

![](img/ef2060a572efd7e3a5e73acf821080ba_287_0.png)

图 14-10 用于状态和瞬态事件的事件标志

## 14-3-2 事件标志内部

应用程序员可以创建无限数量的事件标志组（仅受可用 RAM 限制）。µC/OS-III 中的事件标志服务以 OSFlag 开头，可供应用程序员使用的服务在附录 A“µC/OS-III API Reference”（第 383 页）中描述。通过在 OS_CFG.H 中将配置常量 OS_CFG_FLAG_EN 设置为 1，在编译时启用事件标志服务。

事件标志组是由 OS_FLAG_GRP 数据类型定义的内核对象，该类型派生自结构 os_flag_grp（参见 OS.H），如清单 14-10 所示。

µC/OS-III 提供用于管理事件标志的服务在文件 OS_FLAG.C 中实现。µC/OS-III 许可证持有者可以访问源代码。

```c
typedef struct os_flag_grp OS_FLAG_GRP; (1)

struct os_flag_grp {
    OS_OBJ_TYPE Type; (2)
    CPU_CHAR *NamePtr; (3)
    OS_PEND_LIST PendList; (4)
    OS_FLAGS Flags; (5)
    CPU_TS TS; (6)
};
```

清单 14-10 OS_FLAG_GRP 数据类型

- L14-10(1) 在 µC/OS-III 中，所有结构都被赋予一个数据类型。事实上，所有数据类型都以“OS_”开头并为大写。当声明事件标志组时，只需使用 OS_FLAG_GRP 作为用于声明事件标志组的变量的数据类型。

- L14-10(2) 结构以“Type”字段开头，这使其能被 µC/OS-III 识别为事件标志组。换句话说，其他内核对象也将在结构的第一个成员中拥有“Type”。如果将内核对象传递给函数，µC/OS-III 将能够确认传递的是正确的数据类型。例如，如果将消息队列（OS_Q）传递给事件标志服务（例如 OSFlagPend()），µC/OS-III 将能够识别传递了无效对象，并相应地返回错误代码。

- L14-10(3) 每个内核对象都可以赋予一个名称，以便调试器或 µC/Probe 更容易识别。此成员只是一个指向 ASCII 字符串的指针，该字符串假设为 NULL 终止。

- L14-10(4) 因为可能有多个任务正在等待（或挂起）于事件标志组，所以事件标志组对象包含一个挂起列表，如第 10 章“挂起列表（或等待列表）”（第 185 页）中所述。





- L14-10(5) 事件标志组包含一系列标志（即位），此成员包含这些标志的当前状态。标志可以使用 8 位、16 位或 32 位值实现，具体取决于数据类型 `OS_FLAGS` 在 `OS_TYPE.H` 中的声明方式。

- L14-10(6) 事件标志组包含一个时间戳，用于指示上次发布到该事件标志组的时间。µC/OS-III 假设存在一个自由运行计数器，允许用户进行时间测量。当事件标志组被发布时，会读取自由运行计数器，并将该值放置在此字段中，该值在调用 `OSFlagPend()` 时返回。此值允许应用程序确定发布操作执行的时间，或者任务从 Post 获得 CPU 控制权花费了多长时间。在后一种情况下，调用 `OS_TS_GET()` 来确定当前时间戳并计算差值。

即使用户了解 `OS_FLAG_GRP` 数据类型的内部结构，应用程序代码也绝不应直接访问此数据结构中的任何字段。相反，应始终使用 µC/OS-III 提供的 API。

事件标志组必须在应用程序使用之前创建，如清单 14-11 所示。

```
OS_FLAG_GRP MyEventFlagGrp;                               (1)

void  MyCode (void)
{
    OS_ERR  err;
    ;
    OSFlagCreate(&MyEventFlagGrp,                         (2)
                 "My Event Flag Group",                   (3)
                 (OS_FLAGS)0,                             (4)
                 &err);                                   (5)
    /* Check "err" */
}
```

## 清单 14-11 创建一个事件标志组

- L14-11(1) 应用程序必须声明一个 OS_FLAG_GRP 类型的变量。该变量将由其他事件标志服务引用。

- L14-11(2) 通过调用 OSFlagCreate() 创建一个事件标志组，并传递在 (1) 中分配的事件标志组的地址。

- L14-11(3) 为事件标志组分配一个 ASCII 名称，调试器或 µC/Probe 可使用该名称轻松标识此事件标志组。µC/OS-III 存储指向该名称的指针，因此其大小没有实际限制，但 ASCII 字符串需要以 NULL 结尾。

- L14-11(4) 将事件标志组内部的标志初始化为零 (0)，除非任务和 ISR 使用位清零而非位置位来发送事件信号。如果使用清零位，则将所有位初始化为一 (1)。

- L14-11(5) OSFlagCreate() 根据调用结果返回一个错误代码。如果所有参数都有效，err 将包含 OS_ERR_NONE。

任务通过调用 OSFlagPend() 等待来自 ISR 或另一个任务的一个或多个事件标志位，如清单 14-12 所示（有关参数的详细信息，请参见第 383 页的附录 A “µC/OS-III API 参考”）。

```
OS_FLAG_GRP  MyEventFlagGrp;

void  MyTask (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;


    while (DEF_ON) {
                                               /* (1) Pointer to event flag group      */
        OSFlagPend(&MyEventFlagGrp,            /* (2) Pointer to Error returned        */
                        (OS_FLAGS )0x00,     /* Which bits to wait on                */
                        10,                  /* Maximum time to wait                 */
                        OS_OPT_PEND_BLOCKING +
                        OS_OPT_PEND_FLAG_SET_ANY, /* Option(s)                            */
                        &ts,                 /* Timestamp of when posted to          */
                        &err);               /* (2) Pointer to Error returned        */

            /* Check "err"                   */
            :
        }
    }
}
```

## 清单 14-12 挂起（或等待）事件标志组

- L14-12(1) 调用时，OSFlagPend() 首先检查传递给该函数的参数，以确保它们具有有效值。如果任务等待的位已置位（或根据选项清零），OSFlagPend() 将返回并指示哪些标志满足了条件。这是调用者期望的结果。

如果事件标志组不包含调用者查找的标志，则调用任务可能需要等待所需标志被置位（或清零）。如果将 OS_OPT_PEND_NON_BLOCKING 指定为选项（任务不阻塞），OSFlagPend() 将立即返回到调用者，并且返回的错误代码指示位未被置位（或清零）。

如果将 OS_OPT_PEND_BLOCKING 指定为选项，则调用任务将被插入到等待所需事件标志位的任务列表中。该任务不是按优先级顺序插入，而是简单地插入到列表的开头。这样做是因为每当位被置位（或清零）时，有必要检查列表中的所有任务，以查看它们所需的位是否已满足。如果进一步指定非零超时，该任务还将被插入到时钟列表中。超时为零值表示调用任务愿意永远等待所需位。

然后将调用调度器，因为当前任务无法再运行（它正在等待所需位）。调度器将运行下一个就绪的最高优先级任务。

当事件标志组被发布且调用 OSFlagPend() 的任务的所需位被置位或清零时，将检查任务状态以确定 OSFlagPend() 返回到其调用者的原因。可能性如下：

- 1) 所需位已被置位（或清零）
- 2) 挂起被另一个任务中止
- 3) 在指定超时内未置位（或清零）位
- 4) 事件标志组已被删除

当 OSFlagPend() 返回时，调用者会通过适当的错误代码收到上述结果的通知。

- L14-12(2) 如果 OSFlagPend() 返回且 err 设置为 OS_ERR_NONE，则假设所需位已被置位（或清零），任务可以继续服务创建这些事件的 ISR 或任务。如果 err 包含其他任何内容，则 OSFlagPend() 要么超时了（如果超时参数非零），要么挂起被另一个任务中止，要么事件标志组被另一个任务删除了。始终检查返回的错误代码非常重要，不要假设一切都按计划进行。

要设置（或清除）事件标志（无论是来自 ISR 还是任务），只需调用 OSFlagPost()，如清单 14-13 所示。

```
OS_FLAG_GRP  MyEventFlagGrp;
void  MyISR (void)
{
    OS_ERR  err;
    :
    OSFlagPost(&MyEventFlagGrp,             (1)
               (OS_FLAGS)0x0C,              (2)
               OS_OPT_POST_FLAG_SET,        (3)
               &err);                       (4)
    /* Check "err" */
    :
}
```

## 清单 14-13 向事件标志组发布标志

- L14-13-(1) 任务通过调用 `OSFlagPost()` 向事件标志组发布。通过传递其地址来指定要发布的所需事件标志组。当然，事件标志组必须事先已创建。

- L14-13-(2) 下一个参数指定 ISR（或任务）将在事件标志组中设置或清除哪个位（或哪些位）。

- L14-13-(3) 指定 `OS_OPT_POST_FLAG_SET` 或 `OS_OPT_POST_FLAG_CLR`。

如果指定 `OS_OPT_POST_FLAG_SET`，则第二个参数中指定的位将在事件标志组中设置相应的位。例如，如果 `MyEventFlagGrp.Flags` 包含 `0x03`，则清单 14-13 中的代码将把 `MyEventFlagGrp.Flags` 更改为 `0x0F`。

如果指定 `OS_OPT_POST_FLAG_CLR`，则第二个参数中指定的位将清除事件标志组中的相应位。例如，如果 `MyEventFlagGrp.Flags` 包含 `0x0F`，则清单 14-13 中的代码将把 `MyEventFlagGrp.Flags` 更改为 `0x03`。

调用 OSFlagPost() 时，指定一个选项（即 OS_OPT_POST_NO_SCHED）以不调用调度器。这意味着发布操作已执行，但即使有更高优先级的任务正在等待事件标志组，也不会调用调度器。这允许调用任务执行其他发布函数（如果需要），并使所有发布同时生效。

- L14-13(4) OSFlagPost() 根据调用结果返回一个错误代码。如果调用成功，err 将包含 OS_ERR_NONE。否则，错误代码将指示错误原因（有关 OSFlagPost() 可能错误代码列表，请参见第 383 页的附录 A “µC/OS-III API 参考”）。

## 14-4 同步多个任务

通过向信号量广播来同步多个任务的执行是一种常用技术。可能需要让多个任务同时开始执行。显然，在单处理器上，同一时间只有一个任务会实际执行。但是，它们执行的开始将同步到同一时间。这称为多任务会合。但是，执行广播时，某些同步的任务可能并未等待信号量。通过结合信号量和事件标志，可以相当容易地解决这个问题，如图 14-11 所示。为了使其正常工作，左侧任务的优先级需要低于等待信号量的任务。





![](img/ef2060a572efd7e3a5e73acf821080ba_295_0.png)

## 图 14-11 多任务会合

- F14-11(1) 每个需要同步到会合点的任务都需要设置一个事件标志位（并指定 `OS_OPT_POST_NO_SCHED`）。
- F14-11(2) 任务需要等待信号量被发出信号。
- F14-11(3) 将要广播的任务必须等待每个任务对应的“所有”事件标志都被设置。
- F14-11(4) 当所有等待任务都准备就绪时，将要同步等待任务的任务向信号量发出广播。

## 14-5 总结

介绍了三种方法，允许 ISR 或任务向一个或多个任务发出信号：信号量、任务信号量和事件标志。

信号量和任务信号量都包含一个计数器，使它们能够执行信用跟踪并累积事件的发生。如果 ISR 或任务需要向单个任务发出信号（与事件发生时向多个任务发出信号相对），则使用任务信号量是合理的，因为它防止用户声明外部信号量对象。此外，任务信号量服务的执行速度略快于信号量。

当任务需要与一个或多个事件的发生进行同步时，使用事件标志。但是，事件标志无法执行信用跟踪，因为单个位（与计数器相对）表示每个事件。

# 消息传递

有时，任务或 ISR 需要向另一个任务传递信息。这种信息传递称为 _任务间_ 通信。任务之间可以通过两种方式传递信息：通过全局数据，或通过发送消息。

如第 13 章“资源管理”（第 217 页）所示，使用全局变量时，每个任务或 ISR 必须确保对变量具有独占访问权限。如果涉及 ISR，确保对公共变量独占访问的唯一方法是禁用中断。如果两个任务共享数据，每个任务都可以通过禁用中断、锁定调度器、使用信号量，或更可取地使用互斥信号量来获得对变量的独占访问权限。请注意，任务只能通过使用全局变量向 ISR 传递信息。除非 ISR 向任务发出信号，或者任务定期轮询变量的内容，否则任务不会知道全局变量何时被 ISR 更改。

消息可以发送到一个称为 _消息队列_ 的中间对象，也可以直接发送到任务，因为在 µC/OS-III 中，每个任务都有自己的内置消息队列。如果多个任务需要等待消息，请使用外部消息队列。如果只有一个任务处理接收到的数据，请直接将消息发送到任务。

当任务等待消息到达时，它不会消耗 CPU 时间。

## 15-1 消息

消息由指向数据的指针、包含所指数据大小的变量以及指示消息发送时间的时间戳组成。指针可以指向数据区域，甚至可以指向一个函数。显然，发送方和接收方必须就消息的内容和含义达成一致。换句话说，消息的接收方将知道所接收消息的含义，以便能够对其进行处理。例如，以太网控制器接收一个数据包，并将指向该数据包的指针发送给知道如何处理该数据包的任务。

消息内容必须始终保持在作用域内，因为数据实际上是通过引用而不是通过值发送的。换句话说，发送的数据不会被复制。考虑使用第 17 章“内存管理”（第 331 页）中描述的动态分配内存。或者，传递指向全局变量、全局数据结构、全局数组或函数等的指针。

## 15-2 消息队列

消息队列是由应用程序分配的内核对象。事实上，你可以分配任意数量的消息队列。唯一的限制是可用 RAM 的大小。

用户可以对消息队列执行多种操作，如图 15-1 所示。但是，ISR 只能调用 OSQPost()。在通过消息队列发送消息之前，必须先创建消息队列。

![](img/ef2060a572efd7e3a5e73acf821080ba_299_0.png)

消息队列被绘制为先进先出管道（FIFO）。但是，使用 μC/OS-III 时，可以按照后进先出顺序（LIFO）发布消息。当任务或 ISR 必须向任务发送“紧急”消息时，LIFO 机制很有用。在这种情况下，消息会跳过消息队列中已有的所有其他消息。消息队列的大小可在运行时配置。

接收任务附近的小沙漏表示该任务可以指定超时选项。此超时表示任务愿意在一定时间内等待消息发送到消息队列。如果在该时间内未发送消息，μC/OS-III 将恢复任务并返回一个错误代码，指示任务因超时而变为可运行状态，而不是因为接收到了消息。可以指定无限超时，并指示任务愿意永远等待消息到达。

消息队列还包含等待消息发送到消息队列的任务列表。如图 15-2 所示，多个任务可以等待消息队列。当消息发送到消息队列时，等待消息队列的最高优先级任务接收消息。可选地，发送方可以向所有等待消息队列的任务广播消息。在这种情况下，如果从广播接收消息的任何任务的优先级高于发送消息的任务（或如果消息由 ISR 发送，则为被中断的任务），μC/OS-III 将运行等待的最高优先级任务。请注意，并非所有任务都必须指定超时；有些任务可能希望永远等待。

![](img/ef2060a572efd7e3a5e73acf821080ba_300_0.png)

## 15-3 任务消息队列

发现多个任务等待单个消息队列的应用程序相当罕见。因此，每个任务中都内置了一个消息队列，用户可以直接向任务发送消息，而无需经过外部消息队列对象。此功能不仅简化了代码，而且比使用单独的消息队列对象更高效。每个任务中内置的消息队列如图 15-3 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_301_0.png)

µC/OS-III 中的任务消息队列服务以 OSTaskQ???() 前缀开头，可供应用程序员使用的服务在附录 A“µC/OS-III API 参考”（第 383 页）中有描述。在 OS_CFG.H 中设置 OS_CFG_TASK_EN 可启用任务消息队列服务。任务消息队列管理的代码位于 OS_TASK.C 中。

如果代码知道将消息发送到哪个任务，请使用此功能。例如，如果接收到来自以太网控制器的中断，请将接收到的数据包的地址发送给负责处理接收到的数据包的任务。

## 15-4 双向会合

两个任务可以通过使用两个消息队列来同步它们的活动，如图 15-4 所示。这称为 *双向会合*，其工作方式与信号量相同，只是两个任务可以相互发送消息。任务与 ISR 之间无法执行双向会合，因为 ISR 不能等待消息队列。

![](img/ef2060a572efd7e3a5e73acf821080ba_302_0.png)

## 图 15-4 双向会合

在双向会合中，每个消息队列最多保存一条消息。两个消息队列最初都被创建为空。当左侧任务到达会合点时，它向顶部消息队列发送一条消息，并等待消息到达底部消息队列。同样，当右侧任务到达其会合点时，它向底部消息队列发送一条消息，并等待消息到达顶部消息队列。

图 15-5 显示了如何使用任务消息队列来执行双向会合。





![](img/ef2060a572efd7e3a5e73acf821080ba_303_0.png)

### 图 15-5 带任务消息队列的双方会合

## 15-5 流控

任务间通信通常涉及从一个任务向另一个任务传输数据。一个任务生产数据，而另一个任务 *消费* 数据。但是，数据处理需要时间，消费者可能无法以生产数据的速度消费数据。换句话说，如果高优先级任务抢占了消费者，生产者可能会导致消息队列溢出。解决此问题的一种方法是在过程中添加流控，如图 15-6 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_303_1.png)

### 图 15-6 带流控的生产者和消费者任务

这里，使用了一个计数信号量，并用消费者可以发送的可允许消息数量进行初始化。如果消费者无法排队超过 10 条消息，则计数信号量包含计数值 10。

如清单 15-1 的伪代码所示，生产者在被允许发送消息之前必须等待信号量。消费者等待消息，并在处理后发出信号量信号。

```
Producer Task:
Pend on Semaphore;
Send message to message queue;

Consumer Task:
Wait for message from message queue;
Signal the semaphore;
```

### 清单 15-1 生产者和消费者流控

结合任务消息队列和任务信号量（参见第 14 章“同步”，第 259 页），可以轻松实现流控，如图 15-7 所示。但是，在这种情况下，必须在创建任务后立即调用 OSTaskSemSet()，以将任务信号量的值设置为与任务消息队列中可允许消息的最大数量相同的值。

![](img/ef2060a572efd7e3a5e73acf821080ba_305_0.png)

### 图 15-7 带任务信号量和任务消息队列的流控

## 15-6 保持数据在作用域内

发送的消息通常指向数据结构、变量、数组、表等。但是，重要的是要意识到，在数据接收者完成对数据的处理之前，数据必须保持静态。一旦发送，发送者不得触碰已发送的数据。这似乎显而易见，但却很容易被遗忘。

一种可能性是使用 µC/OS-III 提供的固定大小内存分区管理器（参见第 17 章“内存管理”，第 331 页）来动态分配和释放用于传递数据的内存块。图 15-8 显示了一个示例。为了说明起见，假设设备正在使用协议以数据包形式向 UART 发送数据字节。在这种情况下，数据包的第一个字节是唯一的，数据包结束字节也是唯一的。

![](img/ef2060a572efd7e3a5e73acf821080ba_306_0.png)

### 图 15-8 使用内存分区存储消息内容

- F15-8(1) 在这里，当接收到字符时，UART 会产生一个中断。
- F15-8(2) 清单 15-2 中的伪代码显示了 UART ISR 代码可能的样子。为了简单起见，省略了许多细节。ISR 从 UART 读取接收到的字节，并查看它是否对应于数据包的开始。如果是，则从内存分区获取一个缓冲区。
- F15-8(3) 然后将接收到的字节放入缓冲区。
- F15-8(4) 如果接收到的数据是数据包结束字节，则只需将缓冲区的地址发布到消息队列，以便任务可以处理接收到的数据包。
- F15-8(5) 如果发送的消息使 UART 任务成为最高优先级任务，µC/OS-III 将在 ISR 结束时切换到该任务，而不是返回到被中断的任务。任务从消息队列中检索数据包。请注意，OSQPend() 调用还返回数据包中的字节数以及指示消息发送时间的时间戳。
- F15-8(6) 当任务完成数据包处理后，通过调用 OSMemPut() 将缓冲区返回到其来源的内存分区。

```
void UART_ISR (void)
{
    OS_ERR err;

    RxData = Read byte from UART;       /* See if we need a new buffer */
    if (RxData == Start of Packet) {  /* Yes */
        RxDataPtr = OSMemGet((UART_MEM_POOL,
                                 &err));
        RxDataCtr = 0;
    } else {
        RxDataCtr++;                    /* Update number of bytes received */
    }

    if (RxData == End of Packet byte) { /* See if we got a full packet */
        OSQPost((OS_Q        *)UART_Q,  /* Yes, post to task for processing */
                (void       *)RxDataPtr,
                (OS_MSG_SIZE )RxDataCtr,
                (OS_OPT      )OS_OPT_POST_FIFO,
                (OS_ERR     *)&err));
        RxDataPtr = NULL;               /* Don't point to sent buffer */
        RxDataCtr = 0;
    } else {                            /* Save the byte received */
        *RxDataPtr++ = RxData;
    }
}
```

### 清单 15-2 UART ISR 伪代码

## 15-7 使用消息队列

表 15-1 显示了 µC/OS-III 提供的消息队列服务摘要。有关其用法的完整描述，请参阅附录 A“µC/OS-III API 参考”，第 383 页。

| 函数名称 | 操作 |
|---|---|
| OSQCreate() | 创建消息队列。 |
| OSQDel() | 删除消息队列。 |
| OSQFlush() | 清空消息队列。 |
| OSQPend() | 等待消息。 |
| OSQPendAbort() | 中止等待消息。 |
| OSQPost() | 通过消息队列发送消息。 |

表 15-2 是 µC/OS-III 提供的任务消息队列服务摘要。有关其用法的完整描述，请参阅附录 A“µC/OS-III API 参考”，第 383 页。

| 函数名称 | 操作 |
|---|---|
| OSTaskQPend() | 等待消息。 |
| OSTaskQPendAbort() | 中止等待消息。 |
| OSTaskQPost() | 向任务发送消息。 |
| OSTaskQFlush() | 清空消息队列。 |

图 15-9 显示了在确定旋转轮速度时使用消息队列的示例。

![](img/ef2060a572efd7e3a5e73acf821080ba_309_0.png)

- F15-9(1) 目标是测量旋转轮的 RPM。
- F15-9(2) 使用传感器检测轮子上孔的通过。实际上，为了获得更高的分辨率，轮子可以包含多个等间距的孔。
- F15-9(3) 使用 32 位输入捕获寄存器在检测到孔时捕获自由运行计数器的值。
- F15-9(4) 当检测到孔时会产生一个中断。ISR 读取输入捕获寄存器的当前计数，并减去上一次捕获的值，以获取一次旋转所需的时间（假设只有一个孔）。

```
Delta Counts    = Current Counts – Previous Counts;
Previous Counts = Current Counts;
```

- F15-9(5) 将增量计数发送到消息队列。由于消息实际上是一个指针，如果所使用的处理器上的指针宽度为 32 位，则只需将 32 位增量计数强制转换为指针，并通过消息队列发送。更安全且更可移植的方法是使用 µC/OS-III 的内存管理服务中的内存块（参见第 17 章“内存管理”，第 331 页）动态分配存储来保存增量计数，并发送分配的内存块的地址。

- F15-9(6) 发送消息后，RPM 测量任务会唤醒并按以下方式计算 RPM：

```
RPM = 60 * Reference Frequency / Delta Counts;
```

用户可以在 pend 调用中指定超时，如果在超时期间未发送消息，任务将唤醒。这允许用户轻松检测到轮子未旋转，因此 RPM 为 0。

- F15-9(7) 除了计算 RPM，任务还可以计算平均 RPM、最大 RPM，以及速度是高于还是低于阈值等。

关于上述示例，有几点值得注意。首先，ISR 非常短；读取输入捕获并将增量计数发布到任务，以完成耗时的数学运算。其次，由于 pend 上的超时，可以轻松检测到轮子已停止。最后，任务可以执行其他计算，并可以进一步检测轮子旋转过快或过慢等错误。事实上，如果需要，任务可以通知其他任务这些错误。

清单 15-3 显示了如何使用 µC/OS-III 的消息队列服务实现 RPM 测量示例。部分代码是伪代码，而对 µC/OS-III 服务的调用则是带有适当参数的实际调用。





OS_Q RPM_Q;
CPU_INT32U DeltaCounts;
CPU_INT32U CurrentCounts;
CPU_INT32U PreviousCounts;

void main (void)
{
    OS_ERR err;

    OSInit(&err);

    OSQCreate(&RPM_Q,
              (CPU_CHAR *)"My Queue",
              10,
              &err);

    OSStart(&err);
}

void RPM_ISR (void)
{
    OS_ERR err;

    Clear the interrupt from the sensor;
    CurrentCounts = Read the input capture;
    DeltaCounts = CurrentCounts - PreviousCounts;
    PreviousCounts = CurrentCounts;

    OSQPost(&RPM_Q,
            (void *)DeltaCounts,
            (OS_MSG_SIZE)sizeof(void *),
            OS_OPT_POST_FIFO,
            &err);
}

void RPM_Task (void *p_arg)
{
    CPU_INT32U  delta;
    OS_ERR      err;
    OS_MSG_SIZE size;
    CPU_TS      ts;

    DeltaCounts   = 0;
    PreviousCounts = 0;
    CurrentCounts = 0;

    while (DEF_ON) {
        delta = (CPU_INT32U)OSQPend((OS_Q *)&RPM_Q,
                                     (OS_TICK )0,
                                     (OS_OPT   )OS_OPT_PEND_BLOCKING,
                                     (OS_MSG_SIZE )&size,
                                     (CPU_TS   )&ts,
                                     (OS_ERR   )&err);

        if (err == OS_ERR_MSG_TMOUT) {
            RPM = 0;
        } else {
            if (delta > 0) {
                RPM = 60 * ReferenceFrequency / delta;
            }
        }

        Compute average RPM;
        Detect maximum RPM;
        Check for overspeed;
        Check for underspeed;
        :
    }
}

### 清单 15-3 RPM 测量伪代码

- L15-3(1) 已声明变量。请注意，有必要为消息队列本身分配存储空间。
- L15-3(2) 在使用前调用 OSInit() 并创建消息队列。执行此操作的最佳位置是在启动代码中。

- L15-3(3) RPM ISR 清除传感器中断并读取 32 位输入捕获的值。请注意，即使只有 16 位输入捕获，也可以读取 RPM。16 位输入捕获的问题是它容易溢出，尤其是在低 RPM 下。

RPM ISR 还直接在 ISR 中计算增量计数。将当前计数发布并让任务计算增量同样容易。但是，减法是一项快速操作，不会显著增加 ISR 处理时间。

- L15-3(4) 将增量计数发送到 RPM 任务，该任务负责计算 RPM 并执行其他计算。请注意，如果在用户尝试发布时队列已满，则消息会丢失。当数据生成速度快于处理速度时会发生这种情况。不幸的是，由于示例涉及 ISR，因此无法实现流量控制。

- L15-3(5) RPM 任务通过挂起在消息队列上来等待来自 RPM ISR 的消息。第三个参数指定超时。在此情况下，指定了十秒的超时。但是，所选值取决于应用程序的要求。

还要注意，ts 变量包含发布完成时的时间戳。通过调用 OS_TS_GET() 并减去 ts 的值来确定任务响应接收到的消息所花费的时间：

```
response_time = OS_TS_GET() - ts;
```

- L15-3(6) 如果发生超时，请假设轮子不再旋转。

- L15-3(7) RPM 根据接收到的增量计数和自由运行计数器的参考频率计算得出。

- L15-3(8) 根据需要执行其他计算。事实上，如果检测到错误条件，可以将消息发送到不同的任务。这些消息将由其他任务处理。例如，如果轮子旋转太快，另一个任务可以启动控制轮子速度的设备的关机。

在清单 15-4 中，`OSQPost()` 和 `OSQPend()` 被 `OSTaskQPost()` 和 `OSTaskQPend()` 替换，用于 RPM 测量示例。请注意，代码使用起来稍微简单一些，不需要创建单独的消息队列对象。但是，在创建 RPM 任务时，重要的是要指定任务使用的消息队列的大小，并使用 `OS_CFG_TASK_Q_EN` 设置为 1 来编译应用程序代码。将解释使用消息队列和任务消息队列之间的区别。

```c
OS_TCB   RPM_TCB;
OS_STK   RPM_Stk[1000];                                  (1)
CPU_INT32U DeltaCounts;
CPU_INT32U CurrentCounts;
CPU_INT32U PreviousCounts;

void  main (void)
{
    OS_ERR  err;

    OSInit(&err);

    void  OSTaskCreate (OS_TCB   *p_tcb,                      (2)
                        CPU_CHAR   *p_name,
                        OS_TASK_PTR p_task,
                        void       *p_arg,
                        PRIO        prio,
                        CPU_STK     *p_stk_base,
                        CPU_STK_SIZE stk_limit,
                        CPU_STK_SIZE stk_size,
                        OS_MSG_QTY  q_size,
                        OS_TICK     time_tick,
                        void        *p_ext,
                        OS_OPT      opt,
                        OS_ERR      *p_err);

    OSStart(&err);
}
```

void RPM_ISR (void)
{
    OS_ERR err;

    Clear the interrupt from the sensor;
    CurrentCounts = Read the input capture;
    DeltaCounts   = CurrentCounts - PreviousCounts;
    PreviousCounts = CurrentCounts;
    OSTaskQPost((OS_TCB *)&RPM_TCB,   (3)
                (void *)DeltaCounts,
                (OS_MSG_SIZE)sizeof(DeltaCounts),
                (OS_OPT )OS_OPT_POST_FIFO,
                (OS_ERR *)&err);
}

void RPM_Task (void *p_arg)
{
    CPU_INT32U delta;
    OS_ERR     err;
    OS_MSG_SIZE size;
    CPU_TS     ts;

    DeltaCounts   = 0;
    PreviousCounts = 0;
    CurrentCounts = 0;

    while (DEF_ON) {
        delta = (CPU_INT32U)OSTaskQPend((OS_TICK )OS_CFG_TICK_RATE * 10,   (4)
                                         (OS_OPT     )OS_OPT_PEND_BLOCKING,
                                         (OS_MSG_SIZE *)&size,
                                         (CPU_TS     *)&ts,
                                         (OS_ERR     *)&err);

        if (err != OS_ERR_NONE) {
            RPM = 0;
        } else {
            if (delta > 0u) {
                RPM = 60 * ReferenceFrequency / delta;
            }
        }

        Compute average RPM;
        Detect maximum RPM;
        Check for overspeed;
        Check for underspeed;
        ;
    }
}

- L15-4(1) 不再声明消息队列，重要的是要知道将接收消息的任务的 OS_TCB。
- L15-4(2) 创建了 RPM 任务并指定了 10 个条目的队列大小。当然，在实际应用程序中不应指定硬编码值，而应使用 #defines。此处使用固定数字仅为了说明目的。
- L15-4(3) ISR 不再将消息发布到消息队列，而是直接将消息发布到任务，指定任务的 OS_TCB 地址。这是因为在创建任务时分配了 OS_TCB。
- L15-4(4) RPM 任务通过调用 OSTaskQPend() 开始等待来自 RPM ISR 的消息。这是一个固有调用，因此不需要指定要挂起的 OS_TCB 地址，因为默认是当前任务。第二个参数指定超时。此处指定了十秒的超时，对应 6 RPM。

## 15-8 客户端和服务器

图 15-10 展示了消息队列的另一个有趣用途。在这里，一个任务（服务器）用于监控由其他任务或 ISR（客户端）发送给它的错误条件。例如，一个客户端检测旋转轮的 RPM 是否超过，另一个客户端检测是否存在过温，还有一个客户端检测用户是否按下了关机按钮。当客户端检测到错误条件时，它们通过消息队列发送消息。发送的消息指示检测到的错误、超出的阈值、与错误条件关联的错误代码，甚至建议处理错误的函数地址，等等。

![](img/ef2060a572efd7e3a5e73acf821080ba_316_0.png)

### 图 15-10 客户端和服务器





## 15-9 消息队列内部

如前所述，消息由指向实际数据的指针、指示所指向数据大小的变量以及指示消息实际发送时间的时间戳组成。发送时，消息会被放入类型为 OS_MSG 的数据结构中，如图 15-11 所示。

The sender and receiver are unaware of this data structure since everything is hidden through the APIs provided by µC/OS-III.

发送方和接收方都不知道这个数据结构，因为一切都通过 µC/OS-III 提供的 API 隐藏了。

![](img/ef2060a572efd7e3a5e73acf821080ba_317_0.png)

图 15-11 OS_MSG 结构

µC/OS-III 维护一个空闲 OS_MSGS 池。池中可用消息的总数由 OS_CFG_APP.H 中的 OS_CFG_MSG_POOL_SIZE 值决定。当 µC/OS-III 初始化时，OS_MSGS 以单链表形式链接，如图 15-12 所示。请注意，空闲列表由类型为 OS_MSG_POOL 的数据结构维护，该结构包含三个字段：.NextPtr，指向空闲列表；.NbrFree，包含池中空闲 OS_MSGS 的数量；最后是 .NbrUsed，包含分配给应用程序的 OS_MSGS 数量。

![](img/ef2060a572efd7e3a5e73acf821080ba_317_1.png)

图 15-12 空闲 OS_MSG 池

消息使用类型为 `OS_MSG_Q` 的数据结构进行排队，如图 15-13 所示。

| OS_MSG_Q |
|---|
| InPtr | 指向要插入的下一个 OS_MSG 的指针 |
| OutPtr | 指向要移除的下一个 OS_MSG 的指针 |
| NbrEntriesSize | |
| NbrEntries | |
| NbrEntriesMax | |

图 15-13 OS_MSG_Q 结构

**.InPtr**
该字段包含一个指针，指向队列中将插入下一个 `OS_MSG` 的位置。实际上，`OS_MSG` 将被插入到所指向 `OS_MSG` 的“之后”。

**.OutPtr**
该字段包含一个指针，指向将提取下一个 `OS_MSG` 的位置。

**.NbrEntriesSize**
该字段包含队列将保存的 `OS_MSGS` 的最大数量。如果应用程序尝试发送消息且 `.NbrEntries` 与该值匹配，则队列被视为已满，`OS_MSG` 不会被插入。

**.NbrEntries**
该字段包含队列中当前的 `OS_MSGS` 数量。

**.NbrEntriesMax**
该字段包含队列中任一时刻存在的 `OS_MSGS` 的最高数量。

µC/OS-III 使用许多内部函数来操作空闲列表和消息。具体来说，`OS_MsgPut()` 将一个 `OS_MSG` 插入到 `OS_MSG_Q` 中，`OS_MsgGet()` 从 `OS_MSG_Q` 中提取一个 `OS_MSG`，而 `OS_MsgFreeAll()` 将 `OS_MSG_Q` 中的所有 `OS_MSGs` 返回到空闲 `OS_MSGs` 池中。在 `OS_MSG.C` 中还有其他用于初始化的 `OS_Msg??()` 函数。

图 15-14 显示了插入四个 OS_MSG 时的 OS_MSG_Q 示例。

![](img/ef2060a572efd7e3a5e73acf821080ba_319_0.png)

图 15-14 包含四个 OS_MSG 的 OS_MSG_Q

OS_MSG_Q 用于两个其他数据结构中：OS_Q 和 OS_TCB。请记住，在创建消息队列对象时会声明 OS_Q。OS_TCB 是任务控制块，如前所述，当 OS_CFG.H 中的配置常量 OS_CFG_TASK_Q_EN 设置为 1 时，每个 OS_TCB 可以拥有自己的消息队列。图 15-15 显示了 OS_Q 的内容以及包含 OS_MSG_Q 的 OS_TCB 的部分内容。OS_MSG_Q 数据结构以“爆炸视图”形式显示，以强调结构中的结构。

![](img/ef2060a572efd7e3a5e73acf821080ba_319_1.png)

图 15-15 OS_Q 和 OS_TCB 各包含一个 OS_MSG_Q

## 15-10 总结

当任务或 ISR 需要向另一个任务发送数据时，消息队列非常有用。发送的数据必须保持在作用域内，因为它是通过引用而非值发送的。换句话说，发送的数据不会被复制。

等待数据的任务在等待消息发送期间不会消耗 CPU 时间。

如果已知哪个任务负责处理生产者发送的消息，请使用任务消息队列（即 OSTask???()）服务，因为它们简单且快速。当 OS_CFG.H 中的 OS_CFG_TASK_Q_EN 设置为 1 时，任务消息队列服务被启用。

如果多个任务必须等待来自同一消息队列的消息，请分配一个 OS_Q 并让任务等待消息发送到队列。或者，向等待消息队列的所有任务广播特殊消息。当 OS_CFG.H 中的 OS_CFG_Q_EN 设置为 1 时，常规消息队列服务被启用。

消息是使用 µC/OS-III 从池中获取的 OS_MSG 数据结构发送的。设置可以发送到消息队列的最大消息数，或池中可用的尽可能多的消息。

# 对多个对象进行挂起

在第 10 章“挂起列表（或等待列表）”第 185 页中，我们了解到多个任务如何挂起（或等待）单个内核对象，例如信号量、互斥信号量、事件标志组或消息队列。在本章中，我们将了解任务如何挂起多个对象。但是，µC/OS-III 仅允许挂起多个信号量和/或消息队列。换句话说，不可能挂起多个事件标志组或互斥信号量。

如图 16-1 所示，任务可以同时挂起任意数量的信号量或消息队列。第一个发布的信号量或消息队列将使任务准备好运行，并与就绪列表中的其他任务竞争 CPU 时间。如图所示，任务通过调用 OSPendMulti() 并指定可选超时值来挂起多个对象。超时适用于所有对象。如果在指定超时内没有任何对象被发布，任务将恢复并返回一个错误代码，指示挂起超时。

![](img/ef2060a572efd7e3a5e73acf821080ba_323_0.png)

图 16-1 挂起多个对象的任务

清单 16-1 显示了 `OSPendMulti()` 的函数原型，图 16-2 展示了 `OS_PEND_DATA` 元素的数组。

```
OS_OBJ_QTY  OSPendMulti (OS_PEND_DATA  *p_pend_data_tbl,
                             OS_OBJ_QTY    tbl_size,
                             OS_TICK       timeout,
                             OS_OPT        opt,
                                             *p_err);
```

清单 16-1 OSPendMulti() 原型

| | PrevPtr | NextPtr | TCBPtr | PendObjPtr | RdyObjPtr | RdyMsgPtr | RdyMsgSize | RdyTS |
|---|---|---|---|---|---|---|---|---|
| [0] | PrevPtr | NextPtr | TCBPtr | PendObjPtr | RdyObjPtr | RdyMsgPtr | RdyMsgSize | RdyTS |
| [1] | PrevPtr | NextPtr | TCBPtr | PendObjPtr | RdyObjPtr | RdyMsgPtr | RdyMsgSize | RdyTS |
| [2] | PrevPtr | NextPtr | TCBPtr | PendObjPtr | RdyObjPtr | RdyMsgPtr | RdyMsgSize | RdyTS |
| ... | | | | | | | | |
| [N-1] | PrevPtr | NextPtr | TCBPtr | PendObjPtr | RdyObjPtr | RdyMsgPtr | RdyMsgSize | RdyTS |

图 16-2 OS_PEND_DATA 数组

L16-1(1) 将 `OS_PEND_DATA` 元素的数组传递给 `OSPendMulti()`。调用者必须实例化一个 `OS_PEND_DATA` 数组。数组的大小取决于任务想要挂起的内核对象总数。例如，如果任务想要挂起三个信号量和两个消息队列，则数组包含五个 `OS_PEND_DATA` 元素，如下所示：

```
OS_PEND_DATA  my_pend_multi_tbl[5];
```

调用任务需要初始化数组中每个元素的 `.PendObjPtr` 以指向要挂起的每个对象。例如：

```
OS_SEM   MySem1;
OS_SEM   MySem2;
OS_SEM   MySem3;
OS_Q     MyQ1;
OS_Q     MyQ2;

void  MyTask (void)
{
    OS_ERR   err;

    OS_PEND_DATA  my_pend_multi_tbl[5];

    while (DEF_ON) {
        my_pend_multi_tbl[0].PendObjPtr = (OS_PEND_OBJ *)MySem1;   // (6)
        my_pend_multi_tbl[1].PendObjPtr = (OS_PEND_OBJ *)MySem2;
        my_pend_multi_tbl[2].PendObjPtr = (OS_PEND_OBJ *)MySem3;
        my_pend_multi_tbl[3].PendObjPtr = (OS_PEND_OBJ *)MyQ1;
        my_pend_multi_tbl[4].PendObjPtr = (OS_PEND_OBJ *)MyQ2;
        OS_PendMulti((OS_PEND_DATA *)my_pend_multi_tbl,
                     (OS_OBJ_QTY)  5,
                     (OS_TICK     ) 0,
                     (OS_OPT      )OS_OPT_PEND_BLOCKING,
                     (CPU_TS     *)&err);
        /* Check "err" */
    }
}
```

L16-(2) 此参数指定 `OS_PEND_DATA` 表的大小。在上述示例中，此值为 5。

L16-(3) 指定在一定时间内没有任何对象被发布时是否超时。非零值表示超时的滴答数。指定零表示任务将永远等待任何对象被发布。

L16-(4) "opt" 参数指定是等待对象被发布（将 opt 设置为 `OS_OPT_PEND_BLOCKING`），还是在没有任何对象已被发布时不阻塞（将 opt 设置为 `OS_OPT_PEND_NON_BLOCKING`）。





F16-2(1) 与大多数 µC/OS-III 函数调用一样，指定一个变量的地址，该变量将根据函数调用的结果接收错误代码。有关可能错误代码的列表，请参见第 383 页的附录 A "µC/OS-III API 参考"。与往常一样，强烈建议检查错误返回代码。

F16-2(2) 请注意，所有对象都强制转换为 OS_PEND_OBJ 数据类型。

调用时，OSPendMulti() 首先验证 OS_PEND_DATA 表中指定的所有对象是 OS_SEM 或 OS_Q，否则将返回错误代码。

接下来，OSPendMulti() 遍历 OS_PEND_DATA 表，查看是否有任何对象已经被发布。如果是，OSPendMulti() 将在表中填充以下字段：.RdyObjPtr、.RdyMsgPtr、.RdyMsgSize 和 .RdyTS。

- .RdyObjPtr 是指向对象的指针，如果该对象已被发布。例如，如果表中的第一个对象是信号量且该信号量已被发布，则 my_pend_multi_tbl[0].RdyObjPtr 设置为 my_pend_multi_tbl[0].PendObjPtr。

- .RdyMsgPtr 是指向消息的指针，如果表中该条目处的对象是消息队列且已从消息队列接收到消息。

- .RdyMsgSize 是接收到的消息的大小，如果表中该条目处的对象是消息队列且已从消息队列接收到消息。

- .RdyTS 是对象发布时的时间戳。这允许用户知道信号量或消息队列何时发布。

如果没有对象被发布，则 OSPendMulti() 将当前任务放入其正在挂起的所有对象的等待列表中。对于 OSPendMulti() 来说，这是一个复杂且繁琐的过程，因为我们正在挂起的某些对象的挂起列表中可能有其他任务。

为了说明事情变得多么棘手，图 16-3 是一个任务挂起在两个信号量上的示例。

![](img/ef2060a572efd7e3a5e73acf821080ba_327_0.png)

## 图 16-3 挂起在两个信号量上的任务

F16-3(1) OS_PEND_DATA 表基址的指针被放置在挂在两个信号量挂起列表中的任务的 OS_TCB 中。

F16-3(2) OS_PEND_DATA 表中的条目数也被放置在 OS_TCB 中。同样，此任务正在等待两个信号量，因此表中有两个条目。

F16-3(3) OS_PEND_DATA 表的条目 [0] 链接到该条目的 .PendObjPtr 所指定的信号量对象。

F16-3(4) 此指针由 OSPendMulti() 的调用者指定。

F16-3(5) 由于信号量的挂起列表中只有一个任务，.PrevPtr 和 .NextPtr 均指向 NULL。

F16-3(6) 第二个信号量指向 OS_PEND_DATA 表中的第二个条目。

F16-3(7) 此指针由 OSPendMulti() 的调用者指定。

F16-3(8) 第二个信号量的挂起列表中只有一个条目。因此 .PrevPtr 和 .NextPtr 均指向 NULL。

F16-3(9) OSPendMulti() 将每个 OS_PEND_DATA 条目链接回正在等待两个信号量的任务。

图 16-4 是一个更复杂的示例，其中一个任务挂起在两个信号量上，而另一个任务也挂起在两个信号量中的一个上。迄今所示的示例仅显示信号量，但它们可以是信号量和消息队列的组合。

![](img/ef2060a572efd7e3a5e73acf821080ba_329_0.png)

### 图 16-4 挂起在信号量上的任务

当 ISR 或任务向任务正在挂起的对象之一发送信号或消息时，OSPendMulti() 返回，并在 OS_PEND_DATA 表中指示哪个对象已被发布。这是通过仅填充 .RdyObjPtr 条目中的“一个”来完成的，即与已发布对象对应的条目，如图 16-2 所示。

OS_PEND_DATA 表中只有一个条目将具有非 NULL 值的 .RdyObjPtr，而所有其他条目的 .RdyObjPtr 均设置为 NULL。回到任务等待五个信号量和两个消息队列的情况，如果在任务挂起在所有这些对象上时发布了第一个消息队列，则 OS_PEND_DATA 表将如图 16-5 所示。

| PrevPtr | NextPtr | .TCBPtr | .PendObjPtr | .RdyObjPtr | .RdyMsgPtr | .RdyMsgSize | .RdyTS |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | TCBPtr | PendObjPtr | 0 | 0 | 0 | 0 |
| 0 | 0 | TCBPtr | PendObjPtr | 0 | 0 | 0 | 0 |
| 0 | 0 | TCBPtr | PendObjPtr | 0 | 0 | 0 | 0 |
| 0 | 0 | TCBPtr | &MyQ1 | &MyQ1 | 消息指针 | 消息大小 | 时间戳 |
| 0 | 0 | TCBPtr | PendObjPtr | 0 | 0 | 0 | 0 |

### 图 16-5 超时过期前发布了消息队列 #1

## 16-1 总结

μC/OS-III 允许任务挂起在多个内核对象上。

OSPendMulti() 只能挂起在多个信号量和消息队列上，不能挂起在事件标志和互斥信号量上。

如果在调用 OSPendMulti() 时对象已经被发布，μC/OS-III 将指定对象列表中哪些对象已经被发布。

如果没有对象被发布，OSPendMulti() 将调用任务放入所有所需对象的挂起列表中。OSPendMulti() 将在其中一个对象被发布后立即返回。在这种情况下，OSPendMulti() 将指示哪个对象被发布。

OSPendMulti() 是一个复杂的函数，可能具有较长的临界区。

# 内存管理

应用程序可以使用任何 ANSI C 编译器的 malloc() 和 free() 函数分别分配和释放动态内存。但是，在嵌入式实时系统中使用 malloc() 和 free() 可能很危险。最终，由于碎片化，可能无法获得单个连续内存区域。碎片化是大量独立空闲区域的发展（即，总空闲内存被碎片化为小的、非连续的片段）。malloc() 和 free() 的执行时间通常是不确定的，因为用于查找连续空闲内存块的算法。

μC/OS-III 提供了 malloc() 和 free() 的替代方案，允许应用程序从由连续内存区域组成的分区中获取固定大小的内存块，如图 17-1 所示。所有内存块大小相同，分区包含整数个块。这些内存块的分配和释放在常数时间内执行，并且是确定性的。分区本身通常静态分配（作为数组），但也可以使用 malloc() 分配，只要它从不被释放。

![](img/ef2060a572efd7e3a5e73acf821080ba_332_0.png)

如图 17-2 所示，应用程序中可能存在多个内存分区，每个分区可能具有不同数量的内存块和不同的大小。应用程序可以根据要求获取不同大小的内存块。但是，特定内存块必须始终返回到其来源分区。这种内存管理类型不受碎片化影响，但可能会耗尽内存块。由应用程序决定拥有多少个分区以及每个分区中每个内存块应有多大。

![](img/ef2060a572efd7e3a5e73acf821080ba_333_0.png)

## 图 17-2 多个内存分区

## 17-1 创建内存分区

在使用内存分区之前，必须先创建它。这使得 µC/OS-III 了解内存分区的一些信息，以便它可以管理其分配和释放。创建后，内存分区如图 17-3 所示。调用 OSMemCreate() 创建内存分区。

![](img/ef2060a572efd7e3a5e73acf821080ba_333_1.png)

### 图 17-3 已创建的内存分区

F17-3(1) 创建分区时，应用程序代码提供内存分区控制块 (OS_MEM) 的地址。通常，此内存控制块从静态内存分配，但也可以通过调用 malloc() 从堆中获取。但是，应用程序代码绝不应释放它。

F17-3(2) OSMemCreate() 将提供的连续内存组织为单链表，并将列表开头的指针存储在 OS_MEM 结构中。

F17-3(3) 每个内存块必须足够大以容纳一个指针。鉴于链表的特性，块需要能够指向下一个块。

清单 17-1 指示如何使用 µC/OS-III 创建内存分区。

```
OS_MEM    MyPartition;
CPU_INT08U MyPartitionStorage[12][100];

void  main (void)
{
    OS_ERR  err;
    :
    :
    OSInit(&err);
    :
    OSMemCreate(&OS_MEM      *MyPartition,
                (CPU_CHAR   *)"My Partition",
                (void      *) &MyPartitionStorage[0][0],
                (OS_MEM_QTY   ) 12,
                (OS_MEM_SIZE  ) 100,
                (OS_ERR      *)&err);
    /* Check "err" */
    :
    :
    OSStart(&err);
}
```

### 清单 17-1 创建内存分区

L17-1(1) 应用程序需要为内存分区控制块分配存储空间。这可以像这里所示一样进行静态分配，也可以在代码中使用 malloc()。但是，应用程序代码不得释放内存控制块。





- L17-1(2) 应用程序还需要为将被拆分为内存块的内存分配存储空间。这也可以是静态分配，或使用 malloc()。同样的推理也适用。不要释放此存储空间，因为其他任务可能依赖于此存储空间的存在。

- L17-1(3) 在从分区分配和释放块之前，必须先创建内存分区。创建内存分区的最佳位置之一是在启动多任务进程之前的 main() 中。当然，应用程序可以从 main() 调用一个函数来完成此操作，而不是将代码直接放在 main() 中。

- L17-1(4) 将内存分区控制块的地址传递给 OSMemCreate()。永远不要引用 OS_MEM 数据结构的任何内部成员。相反，请使用 µC/OS-III 的 API。

- L17-1(5) 为内存分区指定一个名称。ASCII 字符串的长度没有限制，因为 µC/OS-III 在分区控制块中保存指向 ASCII 字符串的指针，而不是实际字符。

- L17-1(6) 传递为内存块保留的存储区域的基地址。

- L17-1(7) 指定此内存分区中可用的内存块数量。出于说明目的，这里使用硬编码数字，但应该改用 #define 常量。

- L17-1(8) 指定分区中每个内存块的大小。同样，出于说明目的使用了硬编码值，这在实际代码中不推荐。

- L17-1(9) 与大多数 µC/OS-III 服务一样，OSMemCreate() 返回一个指示服务结果的错误代码。如果“err”包含 OS_ERR_NONE，则调用成功。

清单 17-2 演示了如何使用 µC/OS-III 创建内存分区，这次使用 malloc() 分配存储空间。不要释放内存控制块或分区的存储空间。

```
OS_MEM    *MyPartitionPtr;                                     (1)

void  main (void);
{
    OS_ERR   err;
    void    *p_storage;

    OSInit(&err);

    MyPartitionPtr = (OS_MEM *)malloc(sizeof(OS_MEM));               (2)
    if (MyPartitionPtr != (OS_MEM *)0) {
        p_storage = malloc(12 * 100);                          (3)
        if (p_storage != (void *)0) {
            OSMemCreate(MyPartitionPtr,                                  (4)
                        (CPU_CHAR *)"My Partition",
                        (void *)p_storage,
                        (OS_MEM_QTY) 12,                                 (5)
                        (OS_MEM_SIZE)100,
                        (OS_ERR   *)&err);                               (6)
            /* Check "err" */                                            (6)
        }
    }
    :
    OSStart(&err);
}
```

清单 17-2 创建内存分区

- L17-2(1) 不要为内存分区控制块分配静态存储，而是分配一个指针，用于接收通过 malloc() 分配的 OS_MEM。

- L17-2(2) 应用程序为内存控制块分配存储空间。

- L17-2(3) 为内存分区分配存储空间。

- L17-2(4) 将指向已分配内存控制块的指针传递给 OSMemCreate()。

- L17-2(5) 传递用于分区的存储区域的基地址。

- L17-2(6) 最后，传递块数量和每个块的大小，以便 µC/OS-III 创建包含 12 个 100 字节块的链表。同样，这里使用了硬编码数字，但通常这些数字会被 #defines 替换。

## 17-2 从分区获取内存块

应用程序代码可以通过调用 OSMemGet() 从分区请求内存块，如清单 17-3 所示。代码假设分区已创建。

```
OS_MEM MyPartition;
CPU_INT08U *MyDataBlkPtr;

void MyTask (void *p_arg)
{
    OS_ERR err;

    ;
    while (DEF_ON) {
        MyDataBlkPtr = (CPU_INT08U *)OSMemGet((OS_MEM *)MyPartition,
                                              (OS_ERR *)&err);
        if (err == OS_ERR_NONE) {
            /* You have a memory block from the partition */
        }
        :
    }
}
```

清单 17-3 从分区获取内存块

- L17-3(1) 将使用该分区的所有任务或 ISR 都必须能够访问内存分区控制块。

- L17-3(2) 只需调用 OSMemGet() 即可从所需分区获取内存块。将返回指向已分配内存块的指针。这与 malloc() 类似，不同之处在于内存块来自一个保证不会碎片化的内存池。

- L17-3(3) 检查返回的错误代码非常重要，以确保有空闲内存块，并且应用程序可以开始向内存块写入内容。

## 17-3 将内存块返回到分区

应用程序代码在使用完毕后必须将已分配的内存块返回到正确的分区。为此，请调用 OSMemPut()，如清单 17-4 所示。代码假设分区已创建。

```
OS_MEM MyPartition;
CPU_INT08U MyDataArray[8];

void MyTask (void *p_arg)
{
    OS_ERR err;

    ;
    while (DEF_ON) {
        ;
        OSMemPut((OS_MEM *) &MyPartition,
                 (void *) &MyDataArray[8],
                 (OS_ERR *)&err);
        if (err == OS_ERR_NONE) {
            /* You properly returned the memory block to the partition */
        }
        ;
    }
}
```

清单 17-4 将内存块返回到分区

- L17-4(1) 将使用该分区的所有任务或 ISR 都必须能够访问内存分区控制块。

- L17-4(2) 只需调用 OSMemPut() 即可将内存块返回到内存分区。请注意，没有检查是否将正确的内存块返回到正确的分区（假设您有多个不同的分区）。因此，务必小心（这在设计嵌入式系统时也是必要的）。

- L17-4(3) 传递指向已分配数据区域的指针，以便将其返回到内存池。请注意，假设为“void *”。

- L17-4(4) 检查返回的错误代码，以确保调用成功。

## 17-4 使用内存分区

通过在 OS_CFG.H 中将配置常量 OS_CFG_MEM_EN 设置为 1，在编译时启用内存管理服务。

可对内存分区执行多种操作，如表 13-1 所示。

| 函数名 | 操作 |
| :--- | :--- |
| OSMemCreate() | 创建内存分区。 |
| OSMemGet() | 从内存分区获取内存块。 |
| OSMemPut() | 将内存块返回到内存分区。 |

表 17-1 内存分区 API 摘要

OSMemCreate() 只能从任务级代码调用，但 OSMemGet() 和 OSMemPut() 可以由中断服务例程 (ISR) 调用。

清单 17-4 展示了如何使用 µC/OS-III 的动态内存分配功能以及消息传递功能（参见第 15 章“消息传递”，第 297 页）。在此示例中，左侧任务读取并检查模拟输入（压力、温度和电压）的值，如果任何模拟输入超过阈值，则向第二个任务发送一条消息。发送的消息包含有关哪个通道出错的信息、错误代码、错误严重程度的指示以及其他信息。

此示例中的错误处理是集中式的。其他任务，甚至 ISR，都可以将错误消息发布到错误处理任务。错误处理任务可能负责在监视器（显示器）上显示错误消息、将错误记录到磁盘，或根据错误调度其他任务采取纠正措施。

![](img/ef2060a572efd7e3a5e73acf821080ba_340_0.png)

## 图 17-4 使用内存分区 – 非阻塞

- F17-4(1) 任务读取模拟输入。任务确定某个输入超出有效范围，需要向错误处理程序发送错误消息。

- F17-4(2) 然后任务从内存分区获取一个内存块，以便放置有关检测到的错误的信息。

- F17-4(3) 任务将此信息写入内存块。如上所述，任务会将出错的模拟通道、错误代码、严重程度指示、可能的解决方案等放入其中。无需在消息中存储时间戳，因为时间戳是 µC/OS-III 的内置功能，因此接收任务会知道消息是什么时候发布的。

- F17-4(4) 消息完成后，将其发布到将处理此类错误消息的任务。当然，接收任务需要知道信息在消息中的放置方式。消息发送后，按惯例，模拟输入任务不再允许访问该内存块，因为它已将其发送出去进行处理。




F17-4(5) 错误处理任务（右侧）通常挂起在消息队列上。在消息发送到该任务之前，该任务不会执行。

F17-4(6) 当收到消息时，错误处理任务读取消息内容并执行必要的操作。如所示，一旦发送，发送者将不再对该消息做任何其他处理。

F17-4(7) 一旦错误处理任务完成消息处理，它只需将内存块返回到内存分区。因此，发送者和接收者需要知道内存分区，或者，发送者可以将内存分区的地址作为消息的一部分传递，错误处理任务将知道将内存块返回到哪里。

有时，让任务等待内存块很有用，以防分区耗尽内存块。µC/OS-III 不支持在分区上挂起，但可以通过添加计数信号量（参见第 13 章，“资源管理”，第 217 页）来保护内存分区，从而支持此要求。图 17-5 对此进行了说明。

![](img/ef2060a572efd7e3a5e73acf821080ba_341_0.png)

图 17-5 使用内存分区 - 阻塞

F17-5(1) 要获取内存块，只需通过调用 `OSSemPend()` 获取信号量，并调用 `OSMemGet()` 接收内存块。

F17-5(2) 要释放内存块，只需通过调用 `OSMemPut()` 返回内存块，并通过调用 `OSSemPost()` 发送信号量信号。

上述操作必须按顺序执行。

请注意，用户可以从 ISR 中调用 `OSMemGet()` 和 `OSMemPut()`，因为这些函数不会阻塞，并且实际上执行速度非常快。但是，不能从 ISR 中使用阻塞调用。

### 17-5 摘要

不要在嵌入式系统中使用 `malloc()` 和 `free()`，因为它们会导致碎片化。

可以使用 `malloc()` 从堆中分配内存，但不要释放内存。

应用程序员可以创建无限数量的内存分区（仅受可用 RAM 大小限制）。

µC/OS-III 中的内存分区服务以 `OSMem???()` 前缀开头，可供应用程序员使用的服务在附录 A，“µC/OS-III API 参考”，第 383 页中有描述。

内存管理服务在编译时通过将 `OS_CFG.H` 中的配置常量 `OS_CFG_MEM_EN` 设置为 1 来启用。

`OSMemGet()` 和 `OSMemPut()` 可以从 ISR 中调用。

# 第 18 章

将 µC/OS-III 移植

本章概述了如何将 µC/OS-III 适配到不同处理器。将 µC/OS-III 适配到微处理器或微控制器称为移植。µC/OS-III 的大部分代码用 C 编写，以实现可移植性。然而，仍然需要使用 C 语言和汇编语言编写处理器特定代码。µC/OS-III 操作处理器寄存器，这只能通过汇编语言完成。将 µC/OS-III 移植到不同处理器相对容易，因为 µC/OS-III 设计之初即考虑可移植性，并且由于 µC/OS-III 与 µC/OS-II 相似，用户可以从 µC/OS-II 移植开始。如果要使用的处理器已有移植版本，则无需阅读本章，除非当然有兴趣了解 µC/OS-III 处理器特定代码的工作原理。

如果处理器满足以下一般要求，µC/OS-III 可以在其上运行：

- 处理器具有生成可重入代码的 ANSI C 编译器。
- 处理器支持中断，并可以提供在固定间隔发生的中断（通常在 10 到 1000 Hz 之间）。
- 可以禁用和启用中断。
- 处理器支持能够容纳大量数据（可能多达几千字节）的硬件堆栈。
- 处理器具有指令，用于保存和恢复堆栈指针及其他 CPU 寄存器，无论是在堆栈上还是在内存中。
- 处理器有权访问足够的 RAM，用于 µC/OS-III 的变量和数据结构以及内部任务堆栈。
- 编译器应支持 64 位数据类型（通常为“long long”）。

图 18-1 显示了 µC/OS-III 架构及其与其他软件组件和硬件的关系。在应用程序中使用 µC/OS-III 时，用户负责提供应用程序软件和 µC/OS-III 配置部分。

## µC/OS-III 配置
OS_CFG.H
OS_CFG_APP.H

### 应用程序代码
APP.C
APP.H

### µC/OS-III
### 与 CPU 无关
OS_CFG_APP.C
OS_TYPE.H
OS_CORE.C
OS_FLAG.C
OS_MUTEX.C
OS_INT.C
OS_MEM.C
OS_MSG.C
OS_PEND_MULTI.C
OS_PRIO.C
OS_Q.C
OS_SEM.C
OS_STAT.C
OS_TASK_CHANGE.C
OS_TICK.C
OS_TIME.C
OS_TMR.C
OS_.H

### µC/LIB
### 库
LIB_ASCII.C
LIB_ASCII.H
LIB_DEF.H
LIB_MATH.C
LIB_MATH.H
LIB_MEM_ASM.ASM
LIB_MEM.C
LIB_MEM.H
LIB_STR.C
LIB_STR.H

### µC/OS-III
### 特定于 CPU
OS_CPU.H
OS_CPU_A.ASM
OS_CPU_C.C

### µC/CPU
### 特定于 CPU
CPU.H
CPU_A.ASM
CPU_CORE.C

### BSP
### 板级支持包
BSP.C
BSP.H

### CPU
*.C
*.H

### 软件/固件

### 硬件

### CPU

### 定时器

### 中断控制器

- F18-1(1) µC/OS-III 移植包括编写或更改三个内核特定文件的内容：OS_CPU.H、OS_CPU_A.ASM 和 OS_CPU_C.C。

- F18-1(2) 移植还涉及编写或更改三个 CPU 特定文件的内容：CPU.H、CPU_A.ASM 和 CPU_CORE.C。

- F18-1(3) 板级支持包 (BSP) 通常是将 µC/OS-III 与定时器（用于时钟滴答）和中断控制器接口所必需的。

- F18-1(4) 某些半导体制造商提供源文件和头文件以访问片上外设。这些文件包含在 CPU/MCU 特定文件中。

一旦了解目标处理器和 C 编译器/汇编器的细微差别，将 µC/OS-III 移植就非常简单。根据处理器不同，移植包括编写或更改 100 到 400 行代码之间的内容，完成需要几小时到几天。然而，最简单的做法是修改与要使用的处理器相似的处理器的现有移植版本。

µC/OS-III 移植与 µC/OS-II 移植非常相似。由于 µC/OS-II 已移植到 45 多种不同的 CPU 架构，因此从 µC/OS-II 移植开始很容易。将 µC/OS-II 移植转换为 µC/OS-III 大约需要一小时。该过程在附录 C，“从 µC/OS-II 迁移到 µC/OS-III”，第 619 页中有描述。

移植涉及三个方面：CPU、OS 和特定于板级的代码。特定于板级的代码通常称为 _板级支持包_ (BSP)，从 µC/OS-III 的角度来看，所需内容非常少。

## 18-1 µC/CPU

特定于 CPU 的代码与所使用的 CPU 和编译器相关，与 µC/OS-III 关系较小。例如，禁用和启用中断、堆栈的字宽、堆栈是从高内存向低内存增长还是从低内存向高内存增长等，都是特定于 CPU 的，而非特定于 OS 的。Micrium 将 CPU 函数和数据类型封装到一个名为 µC/CPU 的模块中。

表 18-1 显示了 µC/CPU 文件的名称以及它们应放置在用于开发基于 µC/OS-III 的应用程序的计算机上的位置。

| 文件 | 目录 |
| :--- | :--- |
| CPU_DEF.H | \\Micrium\\Software\\uC-CPU\\ |
| CPU.H | \\Micrium\\Software\\uC-CPU\\<processor>\\<compiler> |
| CPU_C.C | \\Micrium\\Software\\uC-CPU\\<processor>\\<compiler> |
| CPU_CFG.H | \\Micrium\\Software\\uC-CPU\\TEMPLATE |
| CPU_CORE.C | \\Micrium\\Software\\uC-CPU\\ |
| CPU_CORE.H | \\Micrium\\Software\\uC-CPU\\ |
| CPU_A.ASM | \\Micrium\\Software\\uC-CPU\\<processor>\\<compiler> |

这里，<processor> 是 CPU*.* 文件适用的处理器名称，<compiler> 是这些文件假设的编译器名称，因为不同的工具链使用不同的汇编语言指令。

随本书提供的上述 CPU 源文件，可在从 Micrium 网站下载代码时找到。

### CPU_DEF.H

此文件不应需要任何更改。CPU_DEF.H 声明了由 Micrium 软件组件使用的 #define 常量。




## CPU.H

Many CPUs have different word lengths and CPU.H declares a series of type definitions that ensure portability. Specifically, at Micrium, C data types int, short, long, char, etc., are not used. Instead, clearer data types are defined. Consult compiler documentation to determine whether the standard declarations described below must be changed for the CPU/compiler used. When using a 32-bit CPU, the declarations below should work without change.

```
typedef void CPU_VOID,
typedef unsigned char CPU_CHAR,
typedef unsigned char CPU_BOOLEAN,
typedef unsigned char CPU_INT08U,
typedef signed char CPU_INT08S,
typedef unsigned short CPU_INT16U,
typedef signed short CPU_INT16S,
typedef unsigned int CPU_INT32U,
typedef signed int CPU_INT32S,
typedef unsigned long CPU_INT64U;
typedef signed long CPU_INT64S;
typedef float CPU_FP32;
typedef double CPU_FP64;
typedef volatile unsigned int CPU_REG;
typedef volatile CPU_INT08U CPU_REG08;
typedef volatile CPU_INT16U CPU_REG16;
typedef volatile CPU_INT32U CPU_REG32;
typedef volatile CPU_INT64U CPU_REG64;
typedef void (*CPU_FNCT_VOID)(void);
typedef void (*CPU_FNCT_PTR)(void *);
typedef CPU_INT32U CPU_ADDR;
typedef CPU_INT32U CPU_DATA;
typedef CPU_ADDR CPU_SIZE_T;
typedef CPU_ADDR CPU_STK;
typedef CPU_STK *CPU_STK_PTR; (1)
typedef CPU_ADDR CPU_STK_SIZE;
typedef CPU_INT16U CPU_ERR; (2)
typedef CPU_INT32U CPU_TS; (3)
```

- (1) Especially important for µC/OS-III is the definition of the CPU_STK data type, which sets the width of a stack entry. Specifically, is the width of data pushed to and popped from the stack 8 bits, 16 bits, 32 bits or 64 bits?

- (2) CPU_SR defines the data type for the processor's status register (SR) that generally holds the interrupt disable status.

- (3) The CPU_TS is a time stamp used to determine when an operation occurred, or to measure the execution time of code.

CPU.H also declares macros to disable and enable interrupts: CPU_CRITICAL_ENTER() and CPU_CRITICAL_EXIT(), respectively. Finally, CPU.H declares function prototypes for a number of functions found in either CPU_C.C or CPU_CORE.C.

## CPU_C.C

This is an optional file containing CPU-specific functions to set the interrupt controller, timer prescalers, and more. Most implementations will not contain this file.

## CPU_CFG.H

This is a configuration file to be copied into the product directory and changed based on the options to exercise in µC/CPU. The file contains #define constants that may need to be changed based on the desired use of µC/CPU. For example, to assign a “name” to the CPU, the name can be queried and displayed. Also, to name the CPU, one must specify the length of the ASCII string.

## CPU_CORE.C

This file is generic and does not need to be changed. However it must be included in all builds. CPU_CORE.C defines such functions as CPU_Init(), CPU_CntLeadZeros(), and code to measure maximum CPU interrupt disable time.

CPU_Init() must be called before calling OSInit().

CPU_CntLeadZeros() is used by the µC/OS-III scheduler to find the highest priority ready task (see Chapter 7, “Scheduling” on page 141). CPU_CORE.C implements a count leading zeros in C. However, if the processor used provides a built-in instruction to count leading zeros, define CPU_CFG_LEAD_ZEROS_ASM_PRESENT, and replace this function by an assembly language equivalent (in CPU_A.ASM). It is important to properly declare CPU_CFG_DATA_SIZE in CPU.H for this function to work.

CPU_CORE.C also includes code that allows you to read timestamps. µC/CPU timestamps (CPU_TS) are 32-bit values. However, µC/CPU can return a 64-bit timestamp since µC/CPU keeps track of overflows of the low part of the 64-bit timestamp. Also use timestamps to determine when events occur, or to measure the execution time of code. Timestamp support requires a 16- or 32-bit free-running counter/timer that can be read. The code to read this timer will be placed in the BSP (Board Support Package) of the evaluation board or target board used.

## CPU_CORE.H

This header file is required by `CPU_CORE.C` to define function prototypes.

## CPU_A.ASM

This file contains assembly language code to implement such functions as disabling and enabling interrupts, a more efficient count leading zeros function, and more. At a minimum, this file should implement `CPU_SR_Save()` and `CPU_SR_Restore()`.

`CPU_SR_Save()` reads the current value of the CPU status register where the current interrupt disable flag resides and returns this value to the caller. However, before returning, `CPU_SR_Save()` must disable all interrupts. `CPU_SR_Save()` is actually called by the macro `CPU_CRITICAL_ENTER()`.

`CPU_SR_Restore()` restores the CPU's status register to a previously saved value. `CPU_SR_Restore()` is called from the macro `CPU_CRITICAL_EXIT()`.

## 18-2 µC/OS-III PORT

Table 18-2 shows the name of µC/OS-III files and where they are typically found.

| File | Directory |
|---|---|
| OS_CPU.H | \\Micrium\\Software\\uCOS-III\\Ports\\<processor>\\<compiler>\\ |
| OS_CPU_A.ASM | \\Micrium\\Software\\uCOS-III\\Ports\\<processor>\\<compiler>\\ |
| OS_CPU_C.C | \\Micrium\\Software\\uCOS-III\\Ports\\<processor>\\<compiler>\\ |

Table 18-2 µC/OS-III files and directories

Here, `<processor>` is the name of the processor that the `OS_CPU.*` files apply to, and `<compiler>` is the name of the compiler that these files assume because of the different assembly language directives that different tool chains use.

## OS_CPU.H

This file must define the macro `OS_TASK_SW()`, which is called by `OSSched()` to perform a task-level context switch. The macro can translate directly to a call to `OSCtxSw()`, trigger a software interrupt, or a `TRAP`. The choice depends on the CPU architecture.

OS_CPU.H must also define the macro OS_TS_GET() which obtains the current time stamp. It is expected that the time stamp is type CPU_TS, which is typically declared as at least a 32-bit value.

OS_CPU.H also defines function prototypes for OSCtxSw(), OSIntCtxSw(), OSStartHighRdy() and possibly other functions required by the port.

## OS_CPU_A.ASM

This file contains the implementation of the following assembly language functions:

- OSStartHighRdy()
- OSCtxSw()
- OSIntCtxSw()

and optionally,

- OSTickISR()

OSTickISR() may optionally be placed in OS_CPU_A.ASM if it does not change from one product to another. The functions in this file are implemented in assembly language since they manipulate CPU registers, which is typically impossible from C. The functions are described in Appendix A, “µC/OS-III API Reference” on page 383.

## OS_CPU_C.C

This file contains the implementation of the following C functions:

- OSIdleTaskHook()
- OSTaskHook()
- OSStatTaskHook()
- OSTaskCreateHook()
- OSTaskDelHook()
- OSTaskReturnHook()
- OSTaskStkInit()
- OSTaskSwHook()
- OSTimeTickHook()

The functions are described in Appendix A, “µC/OS-III API Reference” on page 383. OS_CPU_C.C can declare other functions as needed by the port, however the above functions are mandatory.

## 18-3 BOARD SUPPORT PACKAGE (BSP)

A board support package refers to code associated with the actual evaluation board or the target board used. For example, the BSP defines functions to turn LEDs on or off, reads push-button switches, initializes peripheral clocks, etc., providing nearly any functionality to multiple products/projects.

Names of typical BSP files include:

- BSP.C
- BSP.H
- BSP_INT.C
- BSP_INT.H

All files are generally placed in a directory as follows:

```
\Micrium\Software\EvalBoards\<manufacturer>\
<board_name>\<compiler>\BSP\
```

Here, <manufacturer> is the name of the evaluation board or target board manufacturer, <board_name> is the name of the evaluation or target board and <compiler> is the name of the compiler that these files assume, although most should be portable to different compilers since the BSP is typically written in C.

## BSP.C and BSP.H

These files normally contain functions and their definitions such as BSP_Init(), BSP_LED_On(), BSP_LED_Off(), BSP_LED_Toggle(), BSP_PB_Rd(), and others. It is up to the user to decide if the functions in this file start with the prefix BSP_. In other words, use LED_On() and PB_Rd() if this is clearer. However, it is a good practice to encapsulate this type of functionality in a BSP type file.

In BSP.C, add CPU_TS_TmrInit() to initialize the µC/CPU timestamp feature. This function must return the number 16 if using a 16-bit timer and 0 for a 32-bit timer.

CPU_TS_TmrGet() is responsible for reading the value of a 16- or 32-bit free-running timer. If the timer is 16 bits, this function will need to return the value of the timer, but shifted to the left 16 places so that it looks like a 32-bit timer. If the timer is 32 bits, simply return the



计时器的当前值。假设计时器为递增计数器。如果计时器为递减计数器，则 BSP 代码需要返回计时器值的反码（移位前）。

## BSP_INT.C 和 BSP_INT.H

这些文件通常用于声明与中断控制器相关的函数。例如，用于启用或禁用来自中断控制器的特定中断、确认中断控制器的代码，以及在发生中断时如果 CPU 向单个位置矢量时处理所有中断的代码（参见第 9 章，“中断管理”，第 165 页）。下面的伪代码块是后者的示例。

```
void BSP_IntHandler (void)
{
    CPU_INT08U  p_iso;
    while (interrupts being asserted) {
        p_iso = Read the highest priority interrupt from the controller;
        if (p_iso == CPU_INT08U_VOID) {
            (void)p_iso();
        }
        Acknowledge interrupt controller;
    }
}
```

- (1) 此处假设中断控制器的处理程序是从进入 ISR 时保存 CPU 寄存器的汇编语言代码中调用的（参见第 9 章，“中断管理”，第 165 页）。
- (2) 处理程序查询中断控制器，以获取响应中断需要执行的 ISR 的地址。某些中断控制器返回与源对应的整数值。在这种情况下，只需将此整数值用作索引，索引到存放这些向量的表（RAM 或 ROM）中。
- (3) 要求中断控制器提供最高优先级的待处理中断。此处假设 CPU 可能会收到多个同时中断（或间隔很近的中断），并且中断控制器会对接收到的中断进行优先级排序。然后 CPU 将按优先级顺序而非先到先服务的方式处理每个中断。但是，所使用的方案在很大程度上取决于中断控制器本身。
- (4) 检查以确保中断控制器未返回 NULL 指针。
- (5) 只需调用与中断设备关联的 ISR。
- (6) 通常需要确认中断控制器，以便它知道所呈现的中断已得到处理。

## 18-4 摘要

移植涉及三个方面：CPU、操作系统和特定于板级支持包（BSP）的代码。

µC/OS-III 移植涉及编写或修改三个内核特定文件的内容：OS_CPU.H、OS_CPU_A.ASM 和 OS_CPU_C.C。

需要编写或修改三个 CPU 特定文件的内容：CPU.H、CPU_A.ASM 和 CPU_C.C。

最后，为正在使用的评估板或目标板创建或修改板级支持包（BSP）。

µC/OS-III 移植与 µC/OS-II 移植类似，因此可以从已有的众多 µC/OS-II 移植中任选一个作为起点（参见附录 C，“从 µC/OS-II 迁移到 µC/OS-III”，第 619 页）。

# 第 19 章 运行时统计

µC/OS-III 执行大量运行时统计，这些统计可以由内核感知调试器和/或 µC/Probe 显示。具体来说，可以确定上下文切换总数、最大中断禁用时间、最大调度器锁定时间、CPU 使用率、每个任务使用的堆栈空间、µC/OS-III 使用的 RAM 以及更多内容。

没有其他实时内核能提供像 µC/OS-III 这样多的运行时信息。在调试期间，这些信息非常有用，因为它能让人了解应用程序运行得如何以及正在使用哪些资源。

µC/OS-III 还提供关于系统配置的信息。具体来说，是 µC/OS-III 使用的 RAM 数量，包括所有内部变量和任务堆栈。

本章中描述的 µC/OS-III 变量应仅供显示，切勿更改。

## 19-1 常规统计 – 运行时

以下是与任何特定任务无关的 µC/OS-III 变量列表：

### OSCfg_TickWheel[i].NbrEntries

时钟轮最多包含 OS_CFG_TICK_WHEEL_SIZE 个“辐条”（参见 OS_CFG_APP.H），每个辐条包含 .NbrEntries 字段，该字段保存该辐条中当前条目的数量。

### OSCfg_TickWheel[i].NbrEntriesMax

.NbrEntriesMax 字段保存辐条中条目的最大值（即峰值）。

### OSCfg_TmrWheel[i].NbrEntries

时钟轮最多包含 OS_CFG_TMR_WHEEL_SIZE 个“辐条”（参见 OS_CFG_APP.H），每个辐条包含 .NbrEntries 字段，该字段保存该辐条中当前条目的数量。

### OSCfg_TmrWheel[i].NbrEntriesMax

.NbrEntriesMax 字段保存辐条中条目的最大值（即峰值）。

### OSIdleTaskCtr

此变量包含一个计数器，每次空闲任务无限循环运行时都会递增。

### OSIntNestingCtr

此变量包含中断嵌套级别。1 表示正在服务第一级中断嵌套，2 表示中断被另一个中断中断，等等。

### OSIntDisTimeMax

此变量包含最大中断禁用时间（以 CPU_TS 为单位）。

### OSRunning

此变量指示多任务处理已开始。

### OSIntQNbrEntries

此变量指示中断处理程序队列中当前条目的数量。

### OSIntQovfCtr

此变量显示从中断向中断处理程序队列发布消息的尝试次数，但没有足够空间来放置发布调用。换句话说，中断无法由其对应的任务服务的次数。如果中断处理程序队列的大小足够大，此值应始终为 0。如果该值非零，请增加中断处理程序队列的大小。非零值也可能表明处理器速度不够快。

### OSIntQTaskTimeMax

此变量包含中断队列处理程序任务的最大执行时间（以 CPU_TS 为单位）。

### OSFlagQty

此变量指示创建的事件标志组数量。仅当 OS_CFG.H 中的 OS_CFG_FLAG_EN 设置为 1 时，才会声明此变量。

### OSMemQty

此变量指示应用程序创建的固定大小内存分区数量。仅当 OS_CFG.H 中的 OS_CFG_MEM_EN 设置为 1 时，才会声明此变量。

### OSMsgPool.NbrFree

此变量指示消息池中空闲 OS_MSG 的数量。此数字永远不应为零，因为这表明应用程序已无法发送消息。仅当 OS_CFG.H 中的 OS_CFG_Q_EN 设置为 1，或 OS_CFG_TASK_Q_EN 设置为 1 时，才会声明此变量。

### OSMsgPool.NbrUsed

此变量指示应用程序当前使用的 OS_MSG 数量。仅当 OS_CFG.H 中的 OS_CFG_Q_EN 设置为 1，或 OS_CFG_TASK_Q_EN 设置为 1 时，才会声明此变量。

### OSMutexQty

此变量指示应用程序创建的互斥信号量数量。仅当 OS_CFG.H 中的 OS_CFG_MUTEX_EN 设置为 1 时，才会声明此变量。

### OSRdyList[i].NbrEntries

检查每个优先级的就绪列表中有多少个条目很有用。

### OSSchedLockTimeMax

此变量指示调度器被锁定的最大时间，与哪个任务进行了锁定无关。它表示全局调度器锁定时间。此值以 CPU_TS 为单位表示。仅当 OS_CFG.H 中的 OS_CFG_SCHED_LOCK_TIME_MEAS_EN 设置为 1 时，才会声明此变量。

### OSSchedLockTimeMaxCur

此变量指示调度器被锁定的最大时间。此值以 CPU_TS 为单位表示，并由上下文切换代码重置，以便可以按任务跟踪调度器锁定时间。仅当 OS_CFG.H 中的 OS_CFG_SCHED_LOCK_TIME_MEAS_EN 设置为 1 时，才会声明此变量。

### OSSchedLockNestingCtr

此变量跟踪调度器锁的嵌套级别。

### OSSchedRoundRobinEn

此变量指示是否启用了时间片轮转调度。

### OSSemQty

此变量指示您的应用程序创建的信号量数量。仅当 OS_CFG.H 中的 OS_CFG_SEM_EN 设置为 1 时，才会声明此变量。

### OSStatTaskCPUUsage

此变量以百分比表示应用程序的 CPU 使用率。值为 10 表示 10% 的 CPU 被使用，而 90% 的时间 CPU 处于空闲状态。仅当 OS_CFG.H 中的 OS_CFG_STAT_TASK_EN 设置为 1 时，才会声明此变量。

### OSStatTaskCtr

此变量包含一个计数器，每次空闲任务无限循环运行时都会递增。仅当 OS_CFG.H 中的 OS_CFG_STAT_TASK_EN 设置为 1 时，才会声明此变量。

### OSStatTaskCtrMax

此变量包含空闲任务循环在 0.1 秒内运行的最大次数。此值用于测量应用程序的 CPU 使用率。仅当 OS_CFG.H 中的 OS_CFG_STAT_TASK_EN 设置为 1 时，才会声明此变量。

### OSStatTaskTimeMax

此变量包含统计任务的最大执行时间（以 CPU_TS 为单位）。仅当 OS_CFG.H 中的 OS_CFG_STAT_TASK_EN 设置为 1 时，才会声明此变量。





### OSTaskCtxSwCtr

该变量累计 µC/OS-III 执行的上下文切换次数。

### OSTaskQty

该变量包含应用程序中创建的任务总数。

### OSTickCtr

每次时钟任务执行时，该变量递增。

### OSTickTaskTimeMax

该变量包含时钟任务的最大执行时间（以 CPU_TS 为单位）。

### OSTmrQty

该变量指示应用程序创建的定时器数量。仅当 OS_CFG.H 中 OS_CFG_TMR_EN 设置为 1 时才声明。

### OSTmrCtr

每次定时器任务执行时，该变量递增。

### OSTmrTaskTimeMax

该变量包含定时器任务的最大执行时间（以 CPU_TS 为单位）。仅当 OS_CFG.H 中 OS_CFG_TMR_EN 设置为 1 时才声明。

## 19-2 PER-TASK STATISTICS – RUN-TIME

µC/OS-III 在运行时为每个任务维护统计信息。此信息保存在任务的 OS_TCB 中。

### .CPUUsage

该变量跟踪任务的 CPU 使用率，作为总 CPU 使用率的百分比。例如，如果任务的 .CPUUsage 为 20%，而来自 OSTaskStatCPUUsage 的总 CPU 使用率为 10%，则此变量表示总 CPU 使用率的 2%。

仅当 OS_CFG.H 中 OS_CFG_TASK_PROFILE_EN 设置为 1 时才声明该变量。

### .CtxSwCtr

该变量跟踪任务被上下文切换到的次数。该变量应递增。如果不递增，则任务未在运行。至少，计数器的值应至少为 1，因为任务始终以就绪运行状态创建。

仅当 OS_CFG.H 中 OS_CFG_TASK_PROFILE_EN 设置为 1 时才声明该变量。

### .IntDisTimeMax

该变量跟踪任务的最大中断禁用时间（以 CPU_TS 为单位）。此变量显示每个任务如何影响中断延迟。

仅当 OS_CFG.H 中 OS_CFG_TASK_PROFILE_EN 设置为 1 且 CPU_CFG.H 中定义了 CPU_CFG_INT_DIS_MEAS_EN 时，才声明该变量。

### .MsgQ.NbrEntries

该变量指示任务消息队列中当前等待的条目数。仅当 OS_CFG.H 中 OS_CFG_TASK_Q_EN 设置为 1 时才声明该变量。

### .MsgQ.NbrEntriesMax

该变量指示放入任务消息队列的最大条目数。仅当 OS_CFG.H 中 OS_CFG_TASK_Q_EN 设置为 1 时才声明该变量。

### .MsgQ.NbrEntriesSize

该变量指示任务消息队列在填满前能够接受的最大条目数。

仅当 OS_CFG.H 中 OS_CFG_TASK_Q_EN 设置为 1 时才声明该变量。

### .MsgQ.PendTime

该变量指示任务或 ISR 向任务发送消息所花费的时间（以 CPU_TS 为单位）。

仅当 OS_CFG.H 中 OS_CFG_TASK_PROFILE_EN 设置为 1 时才声明该变量。

### .MsgQ.PendTimeMax

该变量指示任务或 ISR 向任务发送消息所花费的最大时间（以 CPU_TS 为单位）。

仅当 OS_CFG.H 中 OS_CFG_TASK_PROFILE_EN 设置为 1 时才声明该变量。

### .PendOn

该变量指示任务处于挂起状态时正在等待什么。可能的值为：

- 0 无
- 1 正在等待事件标志组
- 2 正在等待任务的消息队列
- 3 正在等待多个对象
- 4 正在等待互斥信号量
- 5 正在等待消息队列
- 6 正在等待信号量
- 7 正在等待任务的信号量

### .Prio

这对应于任务的优先级。这可能在运行时发生变化，具体取决于任务是否拥有互斥信号量，或者用户是否通过调用 OSTaskChangePrio() 更改了任务的优先级。

### .SchedLockTimeMax

该变量跟踪任务锁定调度器的最大时间（以 CPU_TS 为单位）。此变量允许应用程序查看每个任务如何影响任务延迟。仅当 OS_CFG.H 中 OS_CFG_TASK_PROFILE_EN 和 OS_CFG_SCHED_LOCK_TIME_MEAS_EN 都设置为 1 时，才声明该变量。

### .SemPendTime

该变量指示任务或 ISR 向任务发送信号所花费的时间（以 CPU_TS 为单位）。

仅当 OS_CFG.H 中 OS_CFG_TASK_PROFILE_EN 设置为 1 时才声明该变量。

### .SemPendTimeMax

该变量指示任务或 ISR 向任务发送信号所花费的最大时间（以 CPU_TS 为单位）。

仅当 OS_CFG.H 中 OS_CFG_TASK_PROFILE_EN 设置为 1 时才声明该变量。

### .State

该变量指示任务的当前状态。可能的值为：

- 0 就绪
- 1 延迟
- 2 等待
- 3 带超时的等待
- 4 挂起
- 5 延迟和挂起
- 6 等待和挂起
- 7 等待、延迟和挂起

### .StkFree

该变量指示任务未使用的堆栈空间大小（以字节为单位）。如果 OS_CFG.H 中 OS_CFG_TASK_STAT_STK_CHK_EN 设置为 1，此值由统计任务确定。

### .StkUsed

该变量指示任务的最大堆栈使用量（以字节为单位）。如果 OS_CFG.H 中 OS_CFG_TASK_STAT_STK_CHK_EN 设置为 1，此值由统计任务确定。

### .TickRemain

该变量指示任务时间延迟到期或任务等待信号量、消息队列或其他内核对象超时前剩余的时间（以时钟滴答为单位）。

## 19-3 KERNEL OBJECT - RUN-TIME

可以按以下描述检查某些内核对象的运行时值。

### SEMAPHORES

### .NamePtr

这是指向 ASCII 字符串的指针，用于为信号量提供名称。只要该 ASCII 字符串以 NULL 结尾，其长度可以是任意的。

### .PendList.NbrEntries

每个信号量都包含一个等待信号量被发出信号的任务的等待列表。该变量表示等待列表中的条目数。

### .Ctr

该变量表示信号量的当前计数。

### .TS

该变量包含信号量上次被发出信号的时间戳。

### MUTUAL EXCLUSION SEMAPHORES

### .NamePtr

这是指向 ASCII 字符串的指针，用于为互斥信号量提供名称。只要该 ASCII 字符串以 NULL 结尾，其长度可以是任意的。

### .PendList.NbrEntries

每个互斥信号量都包含一个等待信号量被释放的任务列表。该变量表示等待列表中的条目数。

### .OwnerOriginalPrio

该变量保存拥有互斥信号量的任务的原始优先级。

### .OwnerTCBPtr->Prio

解引用指向互斥信号量所有者 OS_TCB 的指针，允许应用程序确定任务优先级是否已更改。

### .OwnerNestingCtr

该变量指示互斥信号量的所有者请求该信号量的次数。

### .TS

该变量包含互斥信号量上次被释放的时间戳。

### MESSAGE QUEUES

### .NamePtr

这是指向 ASCII 字符串的指针，用于为消息队列提供名称。只要该 ASCII 字符串以 `NULL` 结尾，其长度可以是任意的。

### .PendList.NbrEntries

每个消息队列都包含一个等待消息被发送到队列的任务的等待列表。该变量表示等待列表中的条目数。

### .MsgQ.NbrEntries

该变量表示消息队列中当前的消息数。

### .MsgQ.NbrEntriesMax

该变量表示放入消息队列的最大消息数。

### .MsgQ.NbrEntriesSize

该变量表示可以放入消息队列的最大消息数。

### EVENT FLAGS

### .NamePtr

这是指向 ASCII 字符串的指针，用于为事件标志组提供名称。只要该 ASCII 字符串以 `NULL` 结尾，其长度可以是任意的。

### .PendList.NbrEntries

每个事件标志组都包含一个等待事件标志被设置或清除的任务的等待列表。该变量表示等待列表中的条目数。

### .Flags

该变量包含事件标志组中事件标志的当前值。

### .TS

该变量包含事件标志组上次被发布的时间戳。

### MEMORY PARTITIONS

### .NamePtr

这是指向 ASCII 字符串的指针，用于为内存分区提供名称。只要该 ASCII 字符串以 NUL 结尾，其长度可以是任意的。

### .BlkSize

该变量包含内存分区的块大小（以字节为单位）。

### .NbrMax

该变量包含属于内存分区的最大内存块数。

### .NbrFree

该变量包含内存分区中可用的内存块数。正在使用的内存块数由以下给出：

```
.NbrMax - .NbrFree
```



## 19-4 OS_DBG.C - 静态

OS_DBG.C 在 µC/OS-III 中提供，因为某些调试器无法读取 #define 常量的值。具体来说，OS_DBG.C 包含初始化为 #define 常量的 ROM 变量，以便用户可以使用任何调试器读取它们。

以下是 OS_DBG.C 中提供的 ROM 变量列表及其描述。这些变量大约占用 100 字节的代码空间。

应用程序代码可以检查这些变量，且无需在临界区中访问它们，因为它们位于代码空间中，因此不可更改。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_DbgEn | CPU_INT08U | OS_CFG_DBG_EN |

当为 1 时，此变量表示 OS_DBG.C 中的 ROM 变量将被编译。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_ArgChkEn | CPU_INT08U | OS_CFG_ARGS_CHK_EN |

当为 1 时，此变量表示已启用运行时参数检查。这意味着 µC/OS-III 将检查传递给函数的参数值的有效性。该功能在 OS_CFG.H 中启用。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_AppHooksEn | CPU_INT08U | OS_CFG_DBG_EN |

当为 1 时，该变量指示应用程序挂钩是否可供应用程序程序员使用，并且下面列出的指针已声明。此值在 OS_CFG.H 中设置。

```
OS_AppTaskCreateHookPtr;
OS_AppTaskDelHookPtr;
OS_AppTaskReturnHookPtr;
OS_AppIdleTaskHookPtr;
OS_AppStatTaskHookPtr;
OS_AppTaskSwHookPtr;
OS_AppTimeTickHookPtr;
```

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_EndiannessTest | CPU_INT32U | 0x12345678 |

此变量允许内核感知调试器或 µC/Probe 确定 CPU 的字节序。这可以通过查看保存该变量的内存中最低地址来轻松完成。如果值为 0x78，则 CPU 是小端机器。如果为 0x12，则是大端机器。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_CalledFromISRChkEn | CPU_INT08U | OS_CFG_CALLED_FROM_ISR_CHK_EN |

当为 1 时，此变量表示 µC/OS-III 将执行运行时检查，以查看不应从 ISR 调用的函数是否从 ISR 中被调用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_FlagEn | CPU_INT08U | OS_CFG_FLAG_EN |

当为 1 时，此变量表示 µC/OS-III 的事件标志服务可供应用程序程序员使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_FlagDelEn | CPU_INT08U | OS_CFG_FLAG_DEL_EN |

当为 1 时，此变量表示 OSFlagDel() 函数可供应用程序程序员使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_FlagModeClrEn | CPU_INT08U | OS_CFG_FLAG_MODE_CLR_EN |

当为 1 时，此变量表示在发布和挂起事件标志时，可以使用清除的标志代替设置的标志。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_FlagPendAbortEn | CPU_INT08U | OS_CFG_FLAG_PEND_ABORT_EN |

当为 1 时，此变量表示 OSFlagPendAbort() 函数可供应用程序程序员使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_FlagGrpSize | CPU_INT16U | sizeof(OS_FLAG_GRP) |

此变量表示事件标志组的内存占用（以字节为单位，在 RAM 中）。该数据类型在 OS.H 中声明。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_FlagWidth | CPU_INT16U | sizeof(OS_FLAGS) |

此变量表示事件标志的字宽（以字节为单位）。如果事件标志声明为 CPU_INT08U，则此变量为 1；如果声明为 CPU_INT16U，则此变量为 2，以此类推。该数据类型在 OS_TYPE.H 中声明。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_IntQSize | CPU_INT16U | sizeof(OS_INT_Q) |

此变量表示 OS_INT_Q 数据类型的大小，该类型用于排队延迟发布。如果 OS_CFG.H 中的 OS_CFG_ISR_POST_DEFERRED_EN 为 0，则此变量的值为零。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_ISRPostDeferredEn | CPU_INT08U | OS_CFG_ISR_POST_DEFERRED_EN |

当为 1 时，此变量表示 ISR 将把发布操作推迟到任务级代码。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MemEn | CPU_INT08U | OS_CFG_MEM_EN |

当为 1 时，此变量表示 µC/OS-III 的内存管理服务可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MemSize | CPU_INT16U | sizeof(OS_MEM) |

此变量表示内存分区控制块的 RAM 占用（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MsgEn | CPU_INT08U | OS_CFG_MSG_EN |

当为 1 时，此变量表示应用程序已启用消息队列、任务消息队列或两者皆启用。此值在 OS_CFG.H 中通过 OS_CFG_Q_EN 和 OS_CFG_TASK_Q_EN 的值进行 OR 运算设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MsgSize | CPU_INT16U | sizeof(OS_MSG) |

此变量表示 OS_MSG 数据结构的 RAM 占用（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MsgPoolSize | CPU_INT16U | sizeof(OS_MSG_POOL) |

此变量表示 OS_MSG_POOL 数据结构的 RAM 占用（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MsgQSize | CPU_INT16U | sizeof(OS_MSG_Q) |

此变量表示 OS_MSG_Q 数据类型的 RAM 占用（以字节数为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MutexEn | CPU_INT08U | OS_CFG_MUTEX_EN |

当为 1 时，此变量表示 µC/OS-III 的互斥信号量管理服务可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MutexDelEn | CPU_INT08U | OS_CFG_MUTEX_DEL_EN |

当为 1 时，此变量表示 OSMutexDel() 函数可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MutexPendAbortEn | CPU_INT08U | OS_CFG_MUTEX_PEND_ABORT_EN |

当为 1 时，该变量表示 OSMutexPendAbort() 函数可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MutexSize | CPU_INT16U | sizeof(OS_MUTEX) |

此变量表示 OS_MUTEX 数据类型的 RAM 占用（以字节数为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_ObjTypeChkEn | CPU_INT08U | OS_CFG_OBJ_TYPE_CHK_EN |

当为 1 时，此变量表示 µC/OS-III 将在运行时检查有效的对象类型。µC/OS-III 将确保在调用 OSSem???() 函数时应用程序访问的是信号量，在调用 OSQ???() 函数时访问的是消息队列，等等。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_PendMultiEn | CPU_INT08U | OS_CFG_PEND_MULTI_EN |

当为 1 时，此变量表示 µC/OS-III 的对多个对象（信号量或消息队列）进行挂起的服务可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_PendDataSize | CPU_INT16U | sizeof(OS_PEND_DATA) |

此变量表示 OS_PEND_DATA 数据类型的 RAM 占用（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_PendListSize | CPU_INT16U | sizeof(OS_PEND_LIST) |

此变量表示 OS_PEND_LIST 数据类型的 RAM 占用（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_PendObjSize | CPU_INT16U | sizeof(OS_PEND_OBJ) |

此变量表示 OS_PEND_OBJ 数据类型的 RAM 占用（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_PrioMax | CPU_INT16U | OS_CFG_PRIO_MAX |

此变量表示应用程序将支持的最大优先级数量。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_PtrSize | CPU_INT16U | sizeof(void *) |

此变量表示指针的大小（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_QEn | CPU_INT08U | OS_CFG_Q_EN |

当为 1 时，此变量表示 µC/OS-III 的消息队列服务可供应用程序使用。此值在 OS_CFG.H 中设置。





| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_QDelEn | CPU_INT08U | OS_CFG_Q_DEL_EN |

当值为 1 时，此变量表示函数 OSQDel() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_QFlushEn | CPU_INT08U | OS_CFG_Q_FLUSH_EN |

当值为 1 时，此变量表示函数 OSQFlush() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_QPendAbortEn | CPU_INT08U | OS_CFG_Q_PEND_ABORT_EN |

当值为 1 时，此变量表示函数 OSQPendAbort() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_QSize | CPU_INT16U | |

此变量指示 OS_Q 数据类型的 RAM 占用量（以字节数为单位）。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_SchedRoundRobinEn | CPU_INT08U | OS_CFG_ROUND_ROBIN_EN |

当值为 1 时，此变量表示 µC/OS-III 的时间片轮转调度功能可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_SemEn | CPU_INT08U | OS_CFG_SEM_EN |

当值为 1 时，此变量表示 µC/OS-III 的信号量管理服务可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_SemDelEn | CPU_INT08U | OS_CFG_SEM_DEL_EN |

当值为 1 时，此变量表示函数 OSSemDel() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_SemPendAbortEn | CPU_INT08U | OS_CFG_SEM_PEND_ABORT_EN |

当值为 1 时，此变量表示函数 OSSemPendAbort() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_SemSetEn | CPU_INT08U | OS_CFG_SEM_SET_EN |

当值为 1 时，此变量表示函数 OSSemSet() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_RdyList | CPU_INT16U | sizeof(OS_RDY_LIST) |

此变量指示 OS_RDY_LIST 数据类型的 RAM 占用量（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSDbg_RdyListSize | CPU_INT32U | sizeof(OSRdyList) |

此变量指示就绪列表的 RAM 占用量（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSDbg_StkWidth | CPU_INT08U | sizeof(CPU_STK) |

此变量指示栈条目的字长（以字节为单位）。如果栈条目声明为 CPU_INT08U，则此值为 1；如果栈条目声明为 CPU_INT16U，则值为 2，以此类推。

| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSDbg_StatTaskEn | CPU_INT08U | OS_CFG_STAT_TASK_EN |

当值为 1 时，此变量表示 μC/OS-III 的统计任务已启用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSDbg_StatTaskStkChkEn | CPU_INT08U | OS_CFG_STAT_TASK_STK_CHK_EN |

当值为 1 时，此变量表示 μC/OS-III 将通过遍历每个任务的栈来执行运行时栈检查，以确定每个任务的栈使用情况。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSDbg_TaskChangePrioEn | CPU_INT08U | OS_CFG_TASK_CHANGE_PRIO_EN |

当值为 1 时，此变量表示函数 OSTaskChangePrio() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_TaskDelEn | CPU_INT08U | OS_CFG_TASK_DEL_EN |

当值为 1 时，此变量表示函数 OSTaskDel() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_TaskQEn | CPU_INT08U | OS_CFG_TASK_Q_EN |

当值为 1 时，此变量表示 OSTaskQ???() 服务可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_TaskQPendAbortEn | CPU_INT08U | OS_CFG_TASK_Q_PEND_ABORT_EN |

当值为 1 时，此变量表示函数 OSTaskQPendAbort() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_TaskProfileEn | CPU_INT08U | OS_CFG_TASK_PROFILE_EN |

当值为 1 时，此变量表示任务分析已启用，并且 µC/OS-III 将按任务基础执行运行时性能测量。具体来说，当值为 1 时，µC/OS-III 将跟踪每个任务进行的上下文切换次数、任务禁用中断的时间、任务锁定调度器的时间等。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_TaskRegTblSize | CPU_INT16U | OS_CFG_TASK_REG_TBL_SIZE |

此变量指示每个任务寄存器表可以接受的条目数。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_TaskSemPendAbortEn | CPU_INT08U | OS_CFG_TASK_SEM_PEND_ABORT_EN |

当值为 1 时，此变量表示函数 OSTaskSemPendAbort() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_TaskSuspendEn | CPU_INT08U | OS_CFG_TASK_SUSPEND_EN |

当值为 1 时，此变量表示函数 OSTaskSuspend() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_TCBSize | CPU_INT16U | sizeof(OS_TCB) |

此变量指示 OS_TCB 数据结构的 RAM 占用量（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_TickSpokeSize | CPU_INT16U | sizeof(OS_TICK_SPOKE) |

此变量指示 OS_TICK_SPOKE 数据结构的 RAM 占用量（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_TimeDlyHMSMEn | CPU_INT08U | OS_CFG_TIME_DLY_HMSM_EN |

当值为 1 时，此变量表示函数 OSTimeDlyHMSM() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_TimeDlyResumeEn | CPU_INT08U | OS_CFG_TMR_DLY_RESUME_EN |

当值为 1 时，此变量表示函数 OSTimeDlyResume() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_TmrEn | CPU_INT08U | OS_CFG_TMR_EN |

当值为 1 时，此变量表示 OSTmr???() 服务可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_TmrDelEn | CPU_INT08U | OS_CFG_TMR_DEL_EN |

当值为 1 时，此变量表示函数 OSTmrDel() 可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_TmrSize | CPU_INT16U | sizeof(OS_TMR) |

此变量指示 OS_TMR 数据结构的 RAM 占用量（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_TmrSpokeSize | CPU_INT16U | sizeof(OS_TMR_SPOKE) |

此变量指示 OS_TMR_SPOKE 数据结构的 RAM 占用量（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_VersionBr | CPU_INT16U | OS_VERSION |

此变量指示 µC/OS-III 的当前版本乘以 10000。例如，版本 3.00.04 将显示为 30004。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSDbg_DataSize | CPU_INT32U | Size of all RAM variables |

此变量指示当前配置下内部 µC/OS-III 变量的 RAM 占用量（以字节为单位）。

## 19-5 OS_CFG_APP.C – 静态

与 OS_DBG.C 类似，OS_CFG_APP.C 定义了一些 ROM 变量。然而，这些变量反映了应用程序的运行时配置。具体来说，用户将能够了解 µC/OS-III 任务栈、消息池等的 RAM 占用量（以字节为单位）。

以下是 OS_APP_CFG.C 中提供的 ROM 变量列表及其描述。这些变量大约占用 100 字节的代码空间。

应用程序代码可以检查这些变量，且应用程序不需要在临界区中访问它们，因为它们位于代码空间中，因此不可更改。

| ROM 变量 | 数据类型 | 值 |
| :--- | :--- | :--- |
| OSCfg_IdleTaskStkSizeRAM | CPU_INT32U | sizeof(OSCfg_IdleTaskStk) |

此变量指示 µC/OS-III 空闲任务栈的 RAM 占用量（以字节为单位）。





| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSCfg_IntQSizeRAM | CPU_INT32U | sizeof(OSCfg_IntQ) |

此变量指示 µC/OS-III 中断处理程序任务队列的 RAM 占用量（字节）。

| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSCfg_IntQTaskStkSizeRAM | CPU_INT32U | sizeof(OSCfg_IntQTaskStk) |

此变量指示 µC/OS-III 中断队列处理程序任务栈的 RAM 占用量（字节）。

| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSCfg_ISRStkSizeRAM | CPU_INT32U | sizeof(OSCfg_ISRStk) |

此变量指示专用中断服务例程（ISR）栈的 RAM 占用量（字节）。

| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSCfg_MsgPoolSizeRAM | CPU_INT32U | sizeof(OSCfg_MsgPool) |

此变量指示消息池的 RAM 占用量（字节）。

| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSCfg_StatTaskStkSizeRAM | CPU_INT32U | sizeof(OSCfg_StatTaskStk) |

此变量指示 µC/OS-III 统计任务栈的 RAM 占用量（字节）。

| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSCfg_TickTaskStkSizeRAM | CPU_INT32U | sizeof(OSCfg_TickTaskStk) |

此变量指示 µC/OS-III 时钟任务栈的 RAM 占用量（字节）。

| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSCfg_TickWheelSizeRAM | CPU_INT32U | sizeof(OSCfg_TickWheel) |

此变量指示时钟轮的 RAM 占用量（字节）。

| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSCfg_TmrWheelSizeRAM | CPU_INT32U | sizeof(OSCfg_TmrWheel) |

此变量指示定时器轮的 RAM 占用量（字节）。

| ROM 变量 | 数据类型 | 值 |
|---|---|---|
| OSCfg_DataSizeRAM | CPU_INT32U | Total of all configuration RAM |

此变量指示 OS_CFG_APP.C 中声明的所有配置变量的 RAM 占用量（字节）。

## 19-6 摘要

本章介绍了可由调试器和/或 µC/Probe 读取的若干变量。

这些变量提供了关于基于 µC/OS-III 的应用程序的运行时和编译时（静态）信息。µC/OS-III 变量允许用户监控 RAM 占用量、任务栈使用情况、上下文切换、CPU 使用率、许多操作的执行时间等。

应用程序绝不得更改（即写入）这些变量中的任何一个。

# µC/OS-III API 参考

本章提供了 µC/OS-III 服务的参考。每个用户可访问的内核服务均按字母顺序介绍。每个条目提供以下信息：

- 服务的简要描述
- 函数原型
- 源代码文件名
- 启用服务代码所需的 `#define` 常量
- 传递给函数的参数描述
- 返回值描述
- 关于使用服务的特定说明和警告
- 如何使用函数的一两个示例

许多函数返回错误代码。应用程序应检查这些错误代码，以确保 µC/OS-III 函数按预期执行了其操作。

接下来的几页总结了 µC/OS-III 提供的大部分服务。粗体的函数调用是常用的。

## A-1 任务管理

```c
void OSTaskChangePrio(OS_TCB *p_tcb, OS_PRIO prio, OS_ERR *p_err);
```

```c
void OSTaskCreate(
    OS_TCB *p_tcb,
    CPU_CHAR *p_name,
    OS_TASK_PTR p_task,
    void *p_arg,
    OS_PRIO prio,
    CPU_STK *p_stk_base,
    CPU_STK_SIZE stk_limit,
    CPU_STK_SIZE stk_size,
    OS_MSG_QTY q_size,
    OS_TICK time_quanta,
    void *p_ext,
    OS_OPT opt,
    OS_ERR *p_err
);
```

Values for "opt":
- OS_OPT_TASK_NONE
- OS_OPT_TASK_STK_CHK
- OS_OPT_TASK_STK_CLR
- OS_OPT_TASK_SAVE_FP

```c
void OSTaskDel(OS_TCB *p_tcb, OS_ERR *p_err);
```

```c
OS_REGB OSTaskRegGet(OS_TCB *p_tcb, OS_REG_ID id, OS_ERR *p_err);
```

```c
void OSTaskRegGet(OS_TCB *p_tcb, OS_REG_ID id, OS_REG value, OS_ERR *p_err);
```

```c
void OSTaskResume(OS_TCB *p_tcb, OS_ERR *p_err);
```

```c
void OSTaskSuspend(OS_TCB *p_tcb, OS_ERR *p_err);
```

```c
void OSTaskStkChk(
    OS_TCB *p_tcb,
    CPU_STK_SIZE *p_free,
    CPU_STK_SIZE *p_used,
    OS_ERR *p_err
);
```

```c
void OSTaskTimeQuantaSet(OS_TCB *p_tcb, OS_TICK time_quanta, OS_ERR *p_err);
```

## A-2 时间管理

| | | |
|---|---|---|
| void OSTimeDly | (OS_TICK delay, OS_OPT opt, OS_ERR *p_err); | |
| void OSTimeDlyHMSM | (CPU_INT16U hours, CPU_INT16U minutes, CPU_INT16U seconds, CPU_INT32U milli, OS_OPT opt, OS_ERR *p_err); | "opt" 的值：OS_OPT_TIME_HMSM_STRICT OS_OPT_TIME_HMSM_NON_STRICT |
| void OSTimeDlyResume | (OS_TCB *p_tcb, OS_ERR *p_err); | |
| OS_TICK OSTimeGet | (OS_ERR *p_err); | |
| void OSTimeSet | (OS_TICK ticks, OS_ERR *p_err); | |

## A-3 互斥信号量 – 资源管理

![](img/ef2060a572efd7e3a5e73acf821080ba_388_0.png)

| 函数 | 参数 | "opt" 的值 |
|---|---|---|
| `void OSMutexCreate` | `(OS_MUTEX *p_mutex, CPU_CHAR *p_name, OS_ERR *p_err);` | |
| `void OSMutexDel` | `(OS_MUTEX *p_mutex, OS_OPT opt, OS_ERR *p_err);` | `OS_OPT_DEL_NO_PEND`, `OS_OPT_DEL_ALWAYS` |
| `void OSMutexPend` | `(OS_MUTEX *p_mutex, OS_TICK timeout, OS_OPT opt, OS_ERR *p_err);` | `OS_OPT_PEND_BLOCKING`, `OS_OPT_PEND_NON_BLOCKING` |
| `OS_OBJ_QTY OSMutexPendAbort` | `(OS_MUTEX *p_mutex, OS_OPT opt, OS_ERR *p_err);` | `OS_OPT_PEND_ABORT_1`, `OS_OPT_PEND_ABORT_ALL`, `OS_OPT_POST_NO_SCHED (additive)` |
| `void OSMutexPost` | `(OS_MUTEX *p_mutex, OS_OPT opt, OS_ERR *p_err);` | `OS_OPT_POST_NONE`, `OS_OPT_POST_NO_SCHED` |

## A-4 事件标志 – 同步

![](img/ef2060a572efd7e3a5e73acf821080ba_389_0.png)

```c
void OSFlagCreate(OS_FLAG_GRP *p_grp, CPU_CHAR *p_name, OS_FLAGS flags, OS_ERR *p_err);
```

```c
OS_OBJ_QTY OSFlagDel(OS_FLAG_GRP *p_grp, OS_OPT opt, OS_ERR *p_err);
```

"opt" 的值：
- OS_OPT_DEL_NO_PEND
- OS_OPT_DEL_ALWAYS

```c
OS_FLAGS OSFlagPend(
    OS_FLAG_GRP *p_grp,
    OS_FLAGS flags,
    OS_TICK timeout,
    OS_OPT opt,
    CPU_TS *p_ts,
    OS_ERR *p_err
);
```

"opt" 的值：
- OS_OPT_PEND_FLAG_CLR_ALL
- OS_OPT_PEND_FLAG_CLR_AND
- OS_OPT_PEND_FLAG_SET_ALL
- OS_OPT_PEND_FLAG_SET_ANY
- OS_OPT_PEND_FLAG_ABORT

```c
OS_OBJ_QTY OSFlagPendAbort(OS_FLAG_GRP *p_grp, OS_OPT opt, OS_ERR *p_err);
```

"opt" 的值：
- OS_OPT_PEND_ABORT_1
- OS_OPT_PEND_ABORT_ALL
- OS_OPT_POST_NO_SCHED (additive)

```c
OS_FLAGS OSFlagPost(OS_FLAG_GRP *p_grp, OS_FLAGS flags, OS_OPT opt, OS_ERR *p_err);
```

"opt" 的值：
- OS_OPT_POST_FLAG_SET
- OS_OPT_POST_FLAG_CLR

## A-5 信号量 – 同步

![](img/ef2060a572efd7e3a5e73acf821080ba_390_0.png)

| 函数签名 | 描述 |
| :--- | :--- |
| `void OSSemCreate (OS_SEM *p_sem, CPU_CHAR *p_name, OS_SEM_CTR cnt, OS_ERR *p_err);` | |
| `OS_OBJ_QTY OSSemPend (OS_SEM *p_sem, OS_TICK timeout, OS_OPT opt, CPU_TS *p_ts, OS_ERR *p_err);` | `Values for 'opt': OS_OPT_PEND_NO_FEND OS_OPT_PEND_ALWAYS` |
| `OS_SEM_CTR OSSemPend (OS_SEM *p_sem, OS_OPT opt, OS_ERR *p_err);` | `Values for 'opt': OS_OPT_PEND_BLOCKING OS_OPT_PEND_NON_BLOCKING` |
| `OS_OBJ_QTY OSSemPendAbort (OS_SEM *p_sem, OS_OPT opt, OS_ERR *p_err);` | `Values for 'opt': OS_OPT_PEND_ABORT_1 OS_OPT_PEND_ABORT_ALL OS_OPT_PEND_NO_SCHED (additive)` |
| `void OSSemPost (OS_SEM *p_sem, OS_OPT opt, OS_ERR *p_err);` | `Values for 'opt': OS_OPT_POST_1 OS_OPT_POST_ALL OS_OPT_POST_NO_SCHED (additive)` |
| `void OSSemSet (OS_SEM *p_sem, OS_SEM_CTR cnt, OS_ERR *p_err);` | |

## A-6 任务信号量 – 同步

![](img/ef2060a572efd7e3a5e73acf821080ba_391_0.png)

| 函数 | 参数 | 值 |
|---|---|---|
| OS_SEM_CTR OSTaskSemPend | (OS_TICK timeout, OS_OPT opt, CPU_TS *p_ts, OS_ERR *p_err); | "opt" 的值：OS_OPT_PEND_BLOCKING, OS_OPT_PEND_NON_BLOCKING |
| CPU_BOOLEAN OSTaskSemPendAbort | (OS_TCB *p_tcb, OS_OPT opt, OS_ERR *p_err); | "opt" 的值：OS_OPT_POST_NONE, OS_OPT_POST_NO_SCHED |
| OS_SEM_CTR OSTaskSemPost | (OS_TCB *p_tcb, OS_OPT opt, OS_ERR *p_err); | "opt" 的值：OS_OPT_POST_NONE, OS_OPT_POST_NO_SCHED |
| OS_SEM_CTR OSTaskSemSet | (OS_TCB *p_tcb, OS_SEM_CTR cnt, OS_ERR *p_err); | |





## A-7 消息队列 – 消息传递

![](img/ef2060a572efd7e3a5e73acf821080ba_392_0.png)

```
void
OSQCreate   (OS_Q    *p_q,
             CPU_CHAR   *p_name,
             OS_MSG_QTY max_qty,
             OS_ERR   *p_err);
```

```
OS_OBJ_QTY
OSQDel      (OS_Q    *p_q,
             OS_OPT   opt,
             OS_ERR   *p_err);

Values for "opt":
OS_OPT_DEL_NO_PEND
OS_OPT_DEL_ALWAYS
```

```
OS_MSG_QTY
OSQFlush    (OS_Q    *p_q,
             OS_ERR   *p_err);
```

```
void *
OSQPend     (OS_Q     *p_q,
             OS_TICK   timeout,
             OS_OPT    opt,
             OS_MSG_SIZE *p_msg_size,
             CPU_TS    *p_ts,
             OS_ERR   *p_err);

Values for "opt":
OS_OPT_PEND_BLOCKING
OS_OPT_PEND_NON_BLOCKING
```

```
OS_OBJ_QTY
OSQPendAbort(OS_Q     *p_q,
             OS_OPT    opt,
             OS_ERR   *p_err);

Values for "opt":
OS_OPT_PEND_ABORT_1
OS_OPT_PEND_ABORT_ALL
OS_OPT_POST_NO_SCHED (additive)
```

```
void
OSQPost     (OS_Q     *p_q,
             void      *p_void,
             OS_MSG_SIZE msg_size,
             OS_OPT    opt,
             OS_ERR   *p_err);

Values for "opt":
OS_OPT_POST_ALL
OS_OPT_POST_FIFO
OS_OPT_POST_LIFO
OS_OPT_POST_NO_SCHED (additive)
```

## A-8 任务消息队列 – 消息传递

![](img/ef2060a572efd7e3a5e73acf821080ba_393_0.png)

```
OS_OBJ_QTY
OSTaskQFlush(OS_TCB *p_tcb,
             OS_ERR *p_err);
```

```
void *
OSTaskQPend(OS_TICK   timeout,
            OS_OPT    opt,
            OS_MSG_SIZE *p_msg_size,
            CPU_TS    *p_ts,
            OS_ERR   *p_err);

Values for "opt":
OS_OPT_PEND_BLOCKING
OS_OPT_PEND_NON_BLOCKING
```

```
CPU_BOOLEAN
OSTaskQPendAbort(OS_TCB *p_tcb,
                 OS_OPT opt,
                 OS_ERR *p_err);

Values for "opt":
OS_OPT_POST_NONE
OS_OPT_POST_NO_SCHED
```

```
void
OSTaskQPost(OS_TCB *p_tcb,
            void *p_void,
            OS_MSG_SIZE msg_size,
            OS_OPT opt,
            OS_ERR *p_err);

Values for "opt":
OS_OPT_POST_FIFO
OS_OPT_POST_LIFO
OS_OPT_POST_NO_SCHED (additive)
```

## A-9 等待多个对象

![](img/ef2060a572efd7e3a5e73acf821080ba_394_0.png)

```
OS_OBJ_QTY
OSPendMulti(OS_PEND_DATA *p_pend_data_tbl,
            OS_OBJ_QTY tbl_size,
            OS_TICK timeout,
            OS_OPT opt,
            OS_ERR *p_err);
```

- "opt" 的取值：
- OS_OPT_PEND_BLOCKING
- OS_OPT_PEND_NON_BLOCKING

## A-10 定时器

![](img/ef2060a572efd7e3a5e73acf821080ba_395_0.png)

| 函数 | 详细信息 |
|---|---|
| void OSTmrCreate | (OS_TMR *p_tmr, CPU_CHAR *p_name, OS_TICK dly, OS_TICK period, OS_OPT opt, OS_TMR_CALLBACK_PTR p_callback, void *p_callback_arg, OS_ERR *p_err); |
| | "opt" 的取值：OS_OPT_TMR_NONE, OS_OPT_TMR_PERIODIC |
| CPU_BOOLEAN OSTmrDel | (OS_TMR *p_tmr, OS_ERR *p_err); |
| OS_TICK OSTmrRemainGet | (OS_TMR *p_tmr, OS_ERR *p_err); |
| OS_STATE OSTmrStateGet | (OS_TMR *p_tmr, OS_ERR *p_err); |
| CPU_BOOLEAN OSTmrStart | (OS_TMR *p_tmr, OS_ERR *p_err); |
| CPU_BOOLEAN OSTmrStop | (OS_TMR *p_tmr, OS_OPT opt, void *p_callback_arg, OS_ERR *p_err); |

## A-11 固定大小内存分区 – 内存管理

![](img/ef2060a572efd7e3a5e73acf821080ba_396_0.png)

```
void
OSMemCreate (OS_MEM *p_mem,
     CPU_CHAR *p_name,
     void *p_addr,
     OS_MEM_QTY n_blks,
     OS_MEM_SIZE blk_size,
     OS_ERR *p_err);
```

```
void *
OSMemGet (OS_MEM *p_mem,
          OS_ERR *p_err);
```

```
void
OSMemPut (OS_MEM *p_mem,
          void *p_blk,
          OS_ERR *p_err);
```

## A-12 OSCtxSw()

```
void OSCtxSw (void)
```

| 文件 | 调用自 | 代码启用由 |
|---|---|---|
| OS_CPU_A.ASM | OSSched() | N/A |

OSCtxSw() 由宏 OS_TASK_SW() 调用，而该宏又由 OSSched() 调用以执行任务级上下文切换。调用 OSCtxSw() 时，中断被禁用。

在调用 OSCtxSw() 之前，OSSched() 将 OSTCBCurPtr 设置为指向被切出任务的 OS_TCB，并将 OSTCBHighRdyPtr 设置为指向被切入任务的 OS_TCB。

### 参数

无

### 返回值

无

### 注意/警告

无

### 示例

OSCtxSw() 的伪代码如下：

```
void OSCtxSw( void)
{
  Save all CPU registers;                                    (1)
  OSTCBCurPtr->StkPtr = SP;                                  (2)
  OSTaskSwHook();                                            (3)
  OSPrioCur = OSPrioHighRdy;                                 (4)
  OSTCBCurPtr = OSTCBHighRdyPtr;                             (5)
  SP = OSTCBHighRdyPtr->StkPtr;                              (6)
  Restore all CPU registers;                                 (7)
  Return from interrupt;                                     (8)
}
```

- 1. OSCtxSw() 必须将所有 CPU 寄存器保存到当前任务的堆栈上。OSCtxSw() 从被切出任务的上下文中调用。因此，CPU 堆栈指针指向正确的堆栈。用户必须以与 ISR 启动且所有 CPU 寄存器保存到堆栈上相同的顺序保存所有寄存器。因此，堆栈顺序应与 OSTaskStkInit() 匹配。
- 2. 将当前任务的堆栈指针保存到当前任务的 OS_TCB 中。
- 3. 接下来，OSCtxSw() 必须调用 OSTaskSwHook()。
- 4. 将 OSPrioHighRdy 复制到 OSPrioCur。
- 5. 将 OSTCBHighRdyPtr 复制到 OSTCBCurPtr，因为当前任务现在是被切入的任务。
- 6. 恢复新任务的堆栈指针，该指针位于新任务的 OS_TCB 中。
- 7. 从新任务的堆栈中恢复所有 CPU 寄存器。
- 8. 最后，OSCtxSw() 必须执行从中断返回指令。

## A-13 OSFlagCreate()

```
void OSFlagCreate (OS_FLAG_GRP *p_grp,
                   CPU_CHAR   *p_name,
                   OS_FLAGS   flags,
                   OS_ERR    *p_err)
```

| 文件 | 调用自 | 代码启用由 |
| :--- | :--- | :--- |
| OS_FLAG.C | 任务或启动代码 | OS_CFG_FLAG_EN |

OSFlagCreate() 用于创建和初始化事件标志组。µC/OS-III 允许用户创建无限数量的事件标志组（仅受系统 RAM 大小限制）。

### 参数

**p_grp** 这是指向必须在应用程序中分配的事件标志组的指针。用户需要按所示声明一个“全局”变量，并将该变量的指针传递给 OSFlagCreate()：

```
OS_FLAG_GRP MyEventFlag;
```

**p_name** 这是指向用作事件标志组名称的 ASCII 字符串的指针。该名称可以由调试器或 µC/Probe 显示。

**flags** 这包含要存储在事件标志组中的标志的初始值。

**p_err** 这是指向用于保存错误代码的变量的指针。错误代码可以是以下之一：

- OS_ERR_NONE: 如果调用成功且事件标志组已创建。
- OS_ERR_CREATE_ISR: 如果尝试从 ISR 创建事件标志组（不允许）。
- OS_ERR_NAME: 如果 p_name 是 NULL 指针。
- OS_ERR_OBJ_CREATED: 如果对象已创建。
- OS_ERR_OBJ_PTR_NULL: 如果 p_grp 是 NULL 指针。

### 返回值

无

### 注意/警告

在其他事件标志组服务可以使用事件标志组之前，必须先通过此函数创建它们。

### 示例

```
OS_FLAG_GRP EngineStatus;

void main (void)
{
    OS_ERR err;

    OSInit(&err);    /* Initialize uC/OS-III */
    :

    OSFlagCreate(&EngineStatus,
               "Engine Status",
               (OS_FLAGS)0,
               &err);    /* Create a flag grp containing the engine's status */

    /* Check "err" */
    :

    OSStart();    /* Start Multitasking */
}
```

## A-14 OSFlagDel()

```
void OSFlagDel( OS_FLAG_GRP *p_grp,
                OS_OPT     opt,
                OS_ERR    *p_err );
```

| 文件 | 调用自 | 代码启用由 |
| :--- | :--- | :--- |
| OS_FLAG.C | 仅任务 | OS_CFG_FLAG_EN and OS_CFG_FLAG_DEL_EN |

OSFlagDel() 用于删除事件标志组。应谨慎使用此函数，因为多个任务可能依赖于事件标志组的存在。通常，在删除事件标志组之前，首先删除所有访问该事件标志组的任务。此外，建议用户不要在运行时删除内核对象。

### 参数

- **p_grp** 是指向要删除的事件标志组的指针。
- **opt** 指定用户是否只希望在没有挂起任务时删除事件标志组（`OS_OPT_DEL_NO_PEND`），或者是否无论任务是否挂起都应始终删除事件标志组（`OS_OPT_DEL_ALWAYS`）。在这种情况下，所有挂起任务都将就绪。
- **p_err** 是指向用于保存错误代码的变量的指针。错误代码可以是以下之一：
    - `OS_ERR_NONE` 如果调用成功且事件标志组已删除。
    - `OS_ERR_DEL_ISR` 如果用户尝试从 ISR 删除事件标志组。
    - `OS_ERR_OBJ_PTR_NULL` 如果 `p_grp` 是 NULL 指针。
    - `OS_ERR_OBJ_TYPE` 如果 `p_grp` 不指向事件标志组。
    - `OS_ERR_OPT_INVALID` 如果用户未在 opt 参数中指定提到的选项之一。
    - `OS_ERR_TASK_WAITING` 如果一个或多个任务正在等待事件标志组且指定了 `OS_OPT_DEL_NO_PEND`。





## 返回值

如果没有任务在事件标志组上等待，或发生错误，则返回 0。

> 如果有一个或多个任务在事件标志组上等待，现已就绪并被通知，则返回 0

## 注意/警告

谨慎使用此调用，因为其他任务可能期望事件标志组的存在。

## 示例

```c
OS_FLAG_GRP EngineStatusFlags;

void Task (void *p_arg)
{
    OS_ERR      err;
    OS_OBJ_QTY  qty;
    (void)&p_arg;
    while (DEF_ON) {
        :
        qty = OSFlagPend(&EngineStatusFlags,
                         OS_OPT_DEL_ALWAYS,
                         0,
                         &err);
        /* Check "err" */
        :
        :
    }
}
```

## A-15 OSFlagPend()

```c
OS_FLAGS OSFlagPend (OS_FLAG_GRP *p_grp,
                     OS_FLAGS     flags,
                     OS_TICK      timeout,
                     OS_OPT       opt,
                     CPU_TS      *p_ts,
                     OS_ERR      *p_err)
```

| 文件 | 调用来源 | 由代码启用 |
| :--- | :--- | :--- |
| OS_FLAG.C | 仅任务 | OS_CFG_FLAG_EN |

OSFlagPend() 允许任务等待事件标志组中一组条件（即，事件或位）被置位（或清除）。应用程序可以等待任意条件被置位或清除，或等待所有条件被置位或清除。如果调用任务所需的事件不可用，则调用任务将被阻塞（可选），直到所需条件满足、指定的超时过期、事件标志被删除，或 pend 被另一个任务中止。

### 参数

- **p_grp** 是指向事件标志组的指针。
- **flags** 是一个位模式，指示要检查哪个位（即，标志）。通过在 flags 中设置相应的位来指定所需的位。如果应用程序希望等待位 0 和 1 被置位，请指定 0x03。
- **timeout** 允许任务在指定的时钟滴答数内未从事件标志组接收到所需标志时恢复执行。超时值为 0 表示任务希望永久等待标志。超时值与时钟滴答不同步。超时计数将在下一个时钟滴答时开始递减，这可能会立即发生。
- **opt** 指定是要设置/清除所有位，还是要设置/清除任意位。请指定以下参数：
- **OS_OPT_PEND_FLAG_CLR_ALL** 检查 flags 中的所有位是否为清除（0）
- **OS_OPT_PEND_FLAG_CLR_ANY** 检查 flags 中的任意位是否为清除（0）
- **OS_OPT_PEND_FLAG_SET_ALL** 检查 flags 中的所有位是否为置位（1）
- **OS_OPT_PEND_FLAG_SET_ANY** 检查 flags 中的任意位是否为置位（1）

用户还可以通过将 OS_OPT_PEND_FLAG_CONSUME "添加" 到 opt 参数来指定是否消耗标志。例如，要等待组中任意标志，然后清除满足条件的标志，请将 opt 设置为：

```c
OS_OPT_PEND_FLAG_SET_ANY + OS_OPT_PEND_FLAG_CONSUME
```

最后，您可以指定用户是否希望在标志可用或不可用时阻塞。用户必须"添加"以下选项：

```c
OS_OPT_PEND_BLOCKING
OS_OPT_PEND_NON_BLOCKING
```

请注意，在指定 OS_OPT_PEND_NON_BLOCKING 时，应将 timeout 参数设置为 0，因为使用此选项时超时值无关紧要。

p_ts 是指向时间戳的指针，指示标志何时被发布、pend 何时被中止，或事件标志组何时被删除。如果传递 NULL 指针（即，(CPU_TS *)0），用户将不会获得时间戳。传递 NULL 指针是有效的，并表示用户不需要时间戳。

当任务想要知道事件标志组何时被发布，或任务在事件标志组发布后花了多长时间恢复时，时间戳很有用。在后一种情况下，用户必须调用 OS_TS_GET() 并计算时间戳当前值与 *p_ts 之间的差值，如下所示：

```c
delta = OS_TS_GET() - *p_ts;
```

p_err 是指向错误代码的指针，可以是：

- **OS_ERR_NONE**：无错误。
- **OS_ERR_OBJ_PTR_NULL**：如果 p_grp 是 NULL 指针。
- **OS_ERR_OBJ_TYPE**：p_grp 不指向事件标志组。
- **OS_ERR_OPT_INVALID**：用户指定了无效选项。

| 代码 | 描述 |
| :--- | :--- |
| OS_ERR_PEND_ABORT | 对标志的等待被调用 OSFlagPendAbort() 的另一个任务中止。 |
| OS_ERR_PEND_ISR | 尝试从 ISR 中调用 OSFlagPend，这是不允许的。 |
| OS_ERR_SCHED_LOCKED | 在调度器被锁定时调用此函数。 |
| OS_ERR_PEND_WOULD_BLOCK | 如果指定了非阻塞但标志不可用，并且如果用户指定了 OS_OPT_PEND_BLOCKING，则调用将阻塞。 |
| OS_ERR_TIMEOUT | 标志在指定的时间内不可用。 |

### 返回值

导致任务就绪的标志，如果没有标志就绪，或指示发生错误，则返回 0。

### 注意/警告

必须在使用事件标志组之前创建它。

### 示例

```c
#define ENGINE_OIL_PRES_OK 0x01
#define ENGINE_OIL_TEMP_OK 0x02
#define ENGINE_START 0x04

OS_FLAG_GRP EngineStatus;

void Task (void *p_arg)
{
    OS_ERR err;
    OS_FLAGS value;
    CPU_TS ts;

    (void)&p_arg;
    while (DEF_ON) {
        value = OSFlagPend(&EngineStatus,
                           ENGINE_OIL_PRES_OK + ENGINE_OIL_TEMP_OK,
                           OS_FLAG_WAIT_SET_ALL + OS_FLAG_CONSUME,
                           10,
                           OS_OPT_PEND_BLOCKING,
                           &err);
        /* Check "err" */
        :
        :
    }
}
```

## A-16 OSFlagPendAbort()

```c
OS_OBJ_QTY OSFlagPendAbort( OS_FLAG_GRP *p_grp,
                            OS_OPT opt,
                            OS_ERR *p_err)
```

| 文件 | 调用来源 | 由代码启用 |
| :--- | :--- | :--- |
| OS_FLAG.C | 仅任务 | OS_CFG_FLAG_EN 和 OS_CFG_FLAG_PEND_ABORT_EN |

OSFlagPendAbort() 中止并就绪当前正在等待事件标志组的任何任务。此函数应由另一个任务用于故障中止对事件标志组的等待，而不是通过 OSFlagPost() 正常发送事件标志组信号。

### 参数

**p_grp** 是指向必须中止 pend 的事件标志组的指针。

**opt** 确定要执行的中止类型。

- **OS_OPT_PEND_ABORT_1**：仅中止等待事件标志组的最高优先级任务的 pend。
- **OS_OPT_PEND_ABORT_ALL**：中止等待事件标志组的所有任务的 pend。
- **OS_OPT_POST_NO_SCHED**：指定即使中止了更高优先级任务的 pend，也不应调用调度器。调度将需要从另一个函数中进行。如果调用 OSFlagPendAbort() 的任务将执行其他 pend 中止，则在完成时会重新调度，并且当多个 pend 中止要同时生效时，请使用此选项。

**p_err** 是指向保存错误代码的变量的指针。OSFlagPendAbort() 将 *p_err 设置为以下值之一：

| 代码 | 描述 |
| :--- | :--- |
| OS_ERR_NONE | 至少有一个等待事件标志组的任务已就绪，并被告知等待已中止。检查返回值，了解事件标志组等待被中止的任务数量。 |
| OS_ERR_OBJ_PTR_NULL | 如果 p_grp 是 NULL 指针。 |
| OS_ERR_OBJ_TYPE | 如果 p_grp 不指向事件标志组。 |
| OS_ERR_OPT_INVALID | 如果指定了无效选项。 |
| OS_ERR_PEND_ABORT_ISR | 此函数不能从 ISR 中调用。 |
| OS_ERR_PEND_ABORT_NONE | 没有任务被中止，因为没有任务在等待。 |

### 返回值

OSFlagPendAbort() 返回由此函数使其准备好运行的任务数量。零表示没有任务在事件标志组上处于等待状态，因此此函数无效。

### 注意/警告

必须在使用事件标志组之前创建它们。

### 示例

```c
OS_FLAG_GRP EngineStatus;

void Task (void *p_arg)
{
    OS_ERR  err;
    OS_OBJ_QTY nbr_tasks;

    (void)&p_arg;
    while (DEF_ON) {
        ;
        nbr_tasks = OSFlagPendAbort(&EngineStatus,
                                    OS_OPT_PEND_ABORT_ALL,
                                    &err);
        /* Check "err" */
        ;
    }
}





## A-17 OSFlagPendGetFlagsRdy()

```c
OS_FLAGS OSFlagPendGetFlagsRdy (OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| OS_FLAG.C | 仅任务 | OS_CFG_FLAG_EN |

OSFlagPendGetFlagsRdy() 用于获取导致当前任务准备就绪的标志。此函数允许用户知道“谁做了这件事”。

### 参数

- OS_ERR_NONE：无错误。
- OS_ERR_PEND_ISR：尝试从 ISR 中调用此函数时。

### 返回值

导致当前任务变为就绪状态的标志的值。

### 注意/警告

事件标志组在使用前必须先创建。

### 示例

```c
#define ENGINE_OIL_PRES_OK 0x01
#define ENGINE_OIL_TEMP_OK 0x02
#define ENGINE_START 0x04

OS_FLAG_GRP EngineStatus;

void Task (void *p_arg)
{
    OS_ERR err;
    OS_FLAGS value;
    OS_FLAGS flags_rdy;

    (void)&p_arg;

    while (DEF_ON) {
        value = OSFlagPend(&EngineStatus,
                           ENGINE_OIL_PRES_OK + ENGINE_OIL_TEMP_OK,
                           OS_FLAG_WAIT_SET_ALL + OS_FLAG_CONSUME,
                           0,
                          &err);

        /* Check "err" */
        flags_rdy = OSFlagPendGetFlagsRdy(&err);
        /* Check "err" */
        :
    }
}
```

## A-18 OSFlagPost()

```c
OS_FLAGS OSFlagPost (OS_FLAG_GRP *p_grp,
OS_FLAGS flags,
OS_OPT opt,
OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_FLAG.C | 任务或 ISR | OS_CFG_FLAG_EN |

调用 OSFlagPost() 可设置或清除事件标志位。要清除的位由位掩码（即 flags 参数）指定。OSFlagPost() 会使每个期望位在此次调用中得到满足的任务就绪。用户可以设置或清除已经设置或清除的位。

### 参数

- **p_grp** 是指向事件标志组的指针。
- **flags** 指定要设置或清除的位。如果 opt 为 OS_OPT_POST_FLAG_SET，则 flags 中设置的每个位都会设置事件标志组中的相应位。例如，要设置位 0、4 和 5，请将 flags 设置为 0x31（注意位 0 是最低有效位）。如果 opt 为 OS_OPT_POST_FLAG_CLR，则 flags 中设置的每个位都会清除事件标志组中的相应位。例如，要清除位 0、4 和 5，请将 flags 指定为 0x31（同样，位 0 是最低有效位）。
- **opt** 指示标志是设置（OS_OPT_POST_FLAG_SET）还是清除（OS_OPT_POST_FLAG_CLR）。
- 用户还可以“添加” OS_OPT_POST_NO_SCHED，以便 µC/OS-III 在 post 后不调用调度器。
- **p_err** 是指向错误代码的指针，可以是：
  - OS_ERR_NONE：调用成功。
  - OS_ERR_FLAG_INVALID_OPT：指定了无效选项。
  - OS_ERR_OBJ_PTR_NULL：用户传递了 NULL 指针。
  - OS_ERR_OBJ_TYPE：用户未指向事件标志组。

### 返回值

事件标志的新值。

### 注意/警告

- 1. 事件标志组在使用前必须先创建。
- 2. 此函数的执行时间取决于等待事件标志组的任务数量。但是，执行时间仍然是确定性的。
- 3. 虽然下面的示例显示我们正在从任务中 post，但 OSFlagPost() 也可以从 ISR 中调用。

### 示例

```c
#define ENGINE_OIL_PRES_OK 0x01
#define ENGINE_OIL_TEMP_OK 0x02
#define ENGINE_START 0x04

OS_FLAG_GRP EngineStatusFlags;

void TaskX (void *p_arg)
{
    OS_ERR err;
    OS_FLAGS flags;

    (void)&p_arg;

    while (DEF_ON) {
        ;
        flags = OSFlagPost(&EngineStatusFlags,
                           ENGINE_START,
                           OS_OPT_POST_FLAG_SET,
                           &err);
        /* Check "err" */
        ;
        ;
    }
}
```

## A-19 OSIdleTaskHook()

```c
void OSIdleTaskHook (void);
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_cpu_c.c | 仅 OS_IdleTask() | N/A |

此函数由 OS_IdleTask() 调用。

OSIdleTaskHook() 是 CPU 移植代码的一部分，此函数不得由应用程序代码调用。OSIdleTaskHook() 由 µC/OS-III 移植开发者使用。

OSIdleTaskHook() 在空闲任务的上下文中运行，因此确保空闲任务中有足够的堆栈空间非常重要。OSIdleTaskHook() 不得进行任何 OS???Pend() 调用，调用 OSTaskSuspend() 或 OSTimeDly???()。换句话说，此函数绝不允许进行阻塞调用。

### 参数

无

### 返回值

无

### 注意/警告

- 切勿从 OSIdleTaskHook() 进行阻塞调用。
- 不要从你的应用程序中调用此函数。

### 示例

下面的代码调用应用程序员可以定义的应用程序特定钩子。用户可以简单地将 OS_AppIdleTaskHookPtr 的值设置为指向所需的钩子函数，在此示例中假设该函数定义在 OS_APP_HOOKS.C 中。空闲任务调用 OSIdleTaskHook()，进而通过 OS_AppIdleTaskHookPtr 调用 App_OS_IdleTaskHook()。

当存在可以进入低功耗模式的处理器时，此功能非常有用。当 µC/OS-III 没有其他任务可运行时，处理器可以进入睡眠状态，等待中断将其唤醒。

```c
void App_OS_IdleTaskHook (void)                                        /* See OS_APP_HOOKS.C   */
{
    /* Your code goes here! */
    /* Put the CPU in low power mode (optional) */
}

void App_OS_SetAllHooks (void)                                         /* OS_APP_HOOKS.C       */
{
    CPU_SR_ALLOC();

    CPU_CRITICAL_ENTER();
    :
    OS_AppIdleTaskHookPtr = App_OS_IdleTaskHook;
    :
    CPU_CRITICAL_EXIT();
}

void OSIdleTaskHook (void)                                             /* See OS_CPU_C.C       */
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppIdleTaskHookPtr != (OS_APP_HOOK_VOID)0) {   /* Call application hook */
        (OS_AppIdleTaskHookPtr)();
    }
#endif
}
```

## A-20 OSInit()

```c
void OSInit (OS_ERR *p_err);
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_core.c | 仅启动代码 | N/A |

OSInit() 初始化 µC/OS-III，并且必须在调用任何其他 µC/OS-III 函数之前调用。包括 OSStart()（它将启动多任务）。

### 参数

p_err 是指向错误代码的指针，可以是：

- OS_ERR_NONE 初始化成功。
- OS_ERR_??? OSInit() 的子函数返回的某个其他 OS_ERR_??? 值。

### 返回值

无

### 注意/警告

- OSInit() 必须在 OSStart() 之前调用。
- OSInit() 在检测到其调用的任何子函数中出现错误时立即返回。例如，如果 OSInit() 在初始化任务管理器时遇到问题，将返回适当的错误代码，并且 OSInit() 不会继续执行。因此，用户在启动多任务之前检查错误代码非常重要。

### 示例

```c
void main (void)
{
    OS_ERR  err;

    OSInit(&err);                   /* Initialize uC/OS-III    */
    /* Check "err"                 */
    :

    OSStart(&err);                  /* Start Multitasking        */
    /* Check "err"                 */
    /* Code not supposed to end up here! */
}
```

## A-21 OSInitHook()

```c
void OSInitHook (void);
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_cpu_c.c | OSInit() | 始终启用 |

OSInitHook() 是由 µC/OS-III 的初始化代码调用的函数。OSInitHook() 通常由所用处理器的移植实现者实现。此钩子允许移植扩展以执行设置异常堆栈、浮点寄存器等任务。OSInitHook() 在 OSInit() 开头被调用，在任何 µC/OS-III 任务和数据结构被初始化之前。

### 参数

无

### 返回值

无

### 注意/警告

无

### 示例

```c
void  OSInitHook (void)                                        /* See OS_CPU_C.C  */
{
    /* Perform any initialization code necessary by the port */
}
```





## A-22 OSIntCtxSw()

```c
void OSIntCtxSw (void)
```

| 文件 | 调用自 | 代码启用条件 |
|---|---|---|
| OS_CPU_A.ASM | OSIntExit() | N/A |

OSIntCtxSw() 由 OSIntExit() 调用，在所有嵌套中断返回后执行上下文切换。

调用 OSIntCtxSw() 时，中断被禁用。

OSIntExit() 将 OSTCBCurPtr 设置为指向被切换出去的任务的 OS_TCB，并将 OSTCBHighRdyPtr 设置为指向被切换进来的任务的 OS_TCB。

### 参数

无

### 返回值

无

### 注意/警告

无

### 示例

下面显示了 OSIntCtxSw() 的伪代码。请注意，该代码仅完成了 OSCtxSw() 工作的一半。原因是 OSIntCtxSw() 从中断服务例程中调用，并且假设被中断任务的所有 CPU 寄存器已在中断服务例程开头保存。因此，OSIntCtxSw() 只需恢复新的高优先级任务的上下文。

```c
void OSIntCtxSw (void)
{
    OSTaskSwHook();                                        (1)
    OSPrioCur    =  OSPrioHighRdy;                          (2)
    OSTCBCurPtr   =  OSTCBHighRdyPtr;                      (3)
    SP             =  OSTCBHighRdyPtr->STKPtr;             (4)
    Restore all CPU registers;                             (5)
    Return from interrupt;                                 (6)
}
```

- (1) OSIntCtxSw() 必须调用 OSTaskSwHook()。
- (2) 将 OSPrioHighRdy 复制到 OSPrioCur。
- (3) 将 OSTCBHighRdyPtr 复制到 OSTCBCurPtr，因为当前任务现在将是新任务。
- (4) 恢复新任务的堆栈指针，该指针位于新任务的 OS_TCB 中。
- (5) 从新任务的堆栈中恢复所有 CPU 寄存器。
- (6) 执行从中断返回指令。

## A-23 OSIntEnter()

```c
void OSIntEnter (void);
```

| 文件 | 调用自 | 代码启用条件 |
|---|---|---|
| os_core.c | 仅 ISR | N/A |

OSIntEnter() 通知 µC/OS-III 正在处理中断服务例程，从而允许 µC/OS-III 跟踪中断嵌套。OSIntEnter() 与 OSIntExit() 配合使用。此函数通常在中断服务例程开头调用。请注意，在某些 CPU 架构上，它必须用汇编语言编写（下面以伪代码显示）：

```
MyISR:
    Save CPU registers;
    OSIntEnter();    /* Or, OSIntNestingCtr++ */
    :
    Process ISR;
    :
    OSIntExit();
    Restore CPU registers;
    Return from interrupt;
```

### 参数

无

### 返回值

无

### 注意/警告

- 此函数不得由任务级代码调用。

- 在中断服务例程中直接递增中断嵌套计数器 (OSIntNestingCtr) 以避免函数调用/返回的开销。在中断服务例程中递增 OSIntNestingCtr 是安全的，因为假设在递增 OSIntNestingCtr 时中断已被禁用。但是，这并不适用于所有 CPU 架构。在中断服务例程中直接递增 OSIntNestingCtr 之前，请确保已禁用中断。

- 中断嵌套深度可达 250 级。

## A-24 OSIntExit()

```c
void OSIntExit (void);
```

| 文件 | 调用自 | 代码启用条件 |
|---|---|---|
| os_core.c | 仅 ISR | N/A |

OSIntExit() 通知 µC/OS-III 中断服务例程已完成，从而允许 µC/OS-III 跟踪中断嵌套。OSIntExit() 与 OSIntEnter() 配合使用。当最后一个嵌套中断完成时，OSIntExit() 确定是否有更高优先级的任务准备运行。如果是，中断将返回到更高优先级的任务，而不是被中断的任务。

此函数通常在中断服务例程结束时按如下方式调用，并且在某些 CPU 架构上，它必须用汇编语言编写（下面以伪代码显示）：

```
MyISR:
    Save CPU registers;
    OSIntEnter();
    :
    Process ISR;
    :
    OSIntExit();
    Restore CPU registers;
    Return from interrupt;
```

### 参数

无

### 返回值

无

### 注意/警告

此函数不得由任务级代码调用。另外，如果直接递增 OSIntNestingCtr 而不是调用 OSIntEnter()，用户仍必须调用 OSIntExit()。

## A-25 OSMemCreate()

```c
void OSMemCreate (OS_MEM *p_mem,
CPU_CHAR *p_name,
void *p_addr,
OS_MEM_QTY n_blks,
OS_MEM_SIZE blk_size,
OS_ERR *p_err)
```

| 文件 | 调用自 | 代码启用条件 |
|---|---|---|
| os_mem.c | 任务或启动代码 | OS_CFG_MEM_EN |

OSMemCreate() 创建并初始化内存分区。内存分区包含用户指定数量的固定大小内存块。应用程序可以获取其中一个内存块，并在使用完毕后将该块释放回其来源的同一分区。

### 参数

p_mem 是指向内存分区控制块的指针，该控制块必须在应用程序中分配。假设应用程序中将为内存控制块分配存储空间。换句话说，用户将按如下方式声明一个“全局”变量，并将该变量的指针传递给 OSMemCreate()：

```c
OS_MEM MyMemPartition;
```

p_name 是指向 ASCII 字符串的指针，用于为内存分区提供名称。该名称可以由调试器或 µC/Probe 显示。

p_addr 是用于创建固定大小内存块的内存区域起始地址。内存分区可以在启动期间使用静态数组或 malloc() 创建。请注意，分区必须按指针边界对齐。因此，如果指针宽度为 16 位，分区必须起始于地址以 0、2、4、6、8 等结尾的内存位置。如果指针宽度为 32 位，分区必须起始于地址以 0、4、8 或 C 结尾的内存位置。确保这一点的最简单方法是按如下方式创建静态数组：

```c
void *MyMemArray[N][N * sizeof(void *)]
```

切勿释放从堆中分配的内存块，以防止堆碎片化。只要用户不释放它们，从堆中分配内存块是完全可以接受的。

- **n_blks** 包含指定分区中可用的内存块数量。每个分区至少指定两个内存块。

- **blk_size** 指定分区中每个内存块的大小（以字节为单位）。内存块必须足够大，能够容纳至少一个指针。此外，内存块的大小必须是指针大小的倍数。如果指针宽度为 32 位，则块大小必须为 4、8、12、16、20 等字节（即 4 字节的倍数）。

- **p_err** 是指向保存错误代码的变量的指针：

  - **OS_ERR_NONE** 如果内存分区创建成功
  - **OS_ERR_MEM_INVALID_BLKS** 如果用户未指定每个分区至少两个内存块
  - **OS_ERR_MEM_INVALID_P_ADDR** 如果指定了无效地址（即 `p_addr` 是 `NULL` 指针）或分区未正确对齐。
  - **OS_ERR_MEM_INVALID_SIZE** 如果用户未指定能够容纳至少指针大小变量的块大小，且该大小不是指针大小变量的倍数。

### 返回值

无

### 注意/警告

内存分区必须在使用前创建。

### 示例

```c
OS_MEM   CommMem;
CPU_INT32U *CommBuf[16][32];   /* 16 buffers of 32 words of 32 bits */

void  main (void)
{
    OS_ERR  err;


    OSInit(&err);                   /* Initialize µC/OS-III    */
    :
    OSMemCreate(&CommMem,
                     "Comm Buffers",
                     &CommBuf[0][0],
                     16,
                     32 * sizeof(CPU_INT32U),
                    &err);
    /* Check "err"    */
    :
    OSStart(&err);                  /* Start Multitasking      */
}
```

## A-26 OSMemGet()

```c
void *OSMemGet (OS_MEM *p_mem, OS_ERR *p_err)
```

| 文件 | 调用自 | 代码启用条件 |
|---|---|---|
| os_mem.c | 任务或 ISR | OS_CFG_MEM_EN |

OSMemGet() 从内存分区获取一个内存块。假设应用程序知道每个获取的内存块的大小。此外，当应用程序不再需要该内存块时，必须使用 OSMemPut() 将其返回到同一内存分区。OSMemGet() 可以多次调用，直到分配完所有内存块。

### 参数

- **p_mem**: 是指向所需内存分区控制块的指针。
- **p_err**: 是指向保存错误代码的变量的指针：

  - OS_ERR_NONE: 如果内存块可用并返回给应用程序。
  - OS_ERR_MEM_INVALID_P_MEM: 如果 p_mem 是 NULL 指针。
  - OS_ERR_MEM_NO_FREE_BLKS: 如果内存分区不包含可分配的其他内存块。

### 返回值

OSMemGet() 如果可用，则返回指向分配的内存块的指针。如果内存分区中没有可用的内存块，OSMemGet() 返回 NULL 指针。由于 OSMemGet() 返回 void *，因此由应用程序将指针“强制转换”为适当的数据类型。

### 注意/警告

- 内存分区必须在使用前创建。
- 这是一个非阻塞调用，此函数可以从中断服务例程中调用。





### EXAMPLE

```c
OS_MEM CommMem;

void Task (void *p_arg)
{
    OS_ERR  err;
    CPU_INT08U *p_msg;

    (void)&p_arg;

    while (DEF_ON) {
        p_msg = (CPU_INT08U *)OSMemGet(&CommMem,
                                         err);
        /* Check "err" */
        ;
    }
}
```

## A-27 OSMemPut()

```c
void OSMemPut( OS_MEM *p_mem,
                   void *p_blk,
                   OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_MEM.C | 任务或 ISR | OS_CFG_MEM_EN |

OSMemPut() 将内存块返回到内存分区。假设用户会将内存块返回到分配它的同一内存分区。

### 参数

- `p_mem` 是指向内存分区控制块的指针。
- `p_blk` 是指向要返回到内存分区的内存块的指针。
- `p_err` 是指向保存错误代码的变量的指针：
  - `OS_ERR_NONE` 如果内存块可用并已返回到应用程序。
  - `OS_ERR_MEM_INVALID_P_BLK` 如果用户为要返回到内存分区的内存块传递了 NULL 指针。
  - `OS_ERR_MEM_INVALID_P_MEM` 如果 `p_mem` 是 NULL 指针。
  - `OS_ERR_MEM_MEM_FULL` 如果将内存块返回到已满的内存分区。这将表明用户释放的块多于已分配的块，并且可能未将某些内存块返回到正确的内存分区。

### 返回值

无

### 注意/警告

- 必须在使用前创建内存分区。
- 将内存块返回到正确的内存分区。
- 从 ISR 或任务中调用此函数。

### EXAMPLE

```c
OS_MEM CommMem;
CPU_INT08U *CommMsg;

void Task (void *p_arg)
{
    OS_ERR err;

    (void)&p_arg;
    while (DEF_ON) {
        OSSemPend(&CommSem,
                  0,
                  OS_OPT_PEND_BLOCKING,
                  &err);
        /* Check "err" */
        :
        :
    }
}
```

## A-28 OSMutexCreate()

```c
void  OSMutexCreate (OS_MUTEX  *p_mutex,
                    CPU_CHAR   *p_name,
                    OS_ERR     *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_MUTEX.C | 任务或启动代码 | OS_CFG_MUTEX_EN |

OSMutexCreate() 用于创建和初始化互斥量。互斥量用于获得对资源的独占访问权限。

### 参数

- `p_mutex` 是指向互斥量控制块的指针，该控制块必须在应用程序中分配。用户需要按如下方式声明“全局”变量，并将指向该变量的指针传递给 OSMutexCreate()：

  `OS_MUTEX  MyMutex;`

- `p_name` 是指向 ASCII 字符串的指针，用于为互斥信号量分配名称。调试器或 µC/Probe 可能会显示该名称。

- `p_err` 是指向用于保存错误代码的变量的指针：
  - `OS_ERR_NONE`：如果调用成功且互斥量已创建。
  - `OS_ERR_CREATE_ISR`：如果尝试从 ISR 创建互斥量。
  - `OS_ERR_OBJ_CREATED`：如果 `p_mutex` 已指向互斥量。这表明互斥量已创建。
  - `OS_ERR_OBJ_PTR_NULL`：如果 `p_mutex` 是 NULL 指针。
  - `OS_ERR_OBJ_TYPE`：如果 `p_mutex` 指向不同类型的对象（信号量、消息队列或定时器）。

### 返回值

无

### 注意/警告

互斥量必须在使用前创建。

### EXAMPLE

```c
OS_MUTEX DispMutex;

void main (void)
{
  OS_ERR err;

  :
  OSInit(&err);       /* Initialize uC/OS-III    */
  :
  OSMutexCreate(&DispMutex,
               "Display Mutex",
               &err); /* Create Display Mutex    */

  /* Check "err"    */
  :
  OSStart(&err);      /* Start Multitasking      */
}
```

## A-29 OSMutexDel()

```c
void OSMutexDel (OS_MUTEX *p_mutex,
               OS_OPT opt,
               OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| OS_MUTEX.C | 仅任务 | OS_CFG_MUTEX_EN 和 OS_CFG_MUTEX_DEL_EN |

OSMutexDel() 用于删除互斥量。应谨慎使用此函数，因为多个任务可能依赖互斥量的存在。通常，在删除互斥量之前，先删除所有访问该互斥量的任务。但是，作为一般规则，不要在运行时删除内核对象。

### 参数

- `p_mutex` 是指向要删除的互斥量的指针。

- `opt` 指定是仅在没有挂起任务时删除互斥量 (`OS_OPT_DEL_NO_PEND`)，还是无论任务是否挂起始终删除互斥量 (`OS_OPT_DEL_ALWAYS`)。在此情况下，所有挂起的任务都将就绪。

- `p_err` 是指向用于保存错误代码的变量的指针：
  - `OS_ERR_NONE`：如果调用成功且互斥量已删除。
  - `OS_ERR_DEL_ISR`：如果尝试从 ISR 删除互斥量。
  - `OS_ERR_OBJ_PTR_NULL`：如果 `p_mutex` 是 NULL 指针。
  - `OS_ERR_OBJ_TYPE`：如果 `p_mutex` 未指向互斥量。
  - `OS_ERR_OPT_INVALID`：如果用户未在 `opt` 参数中指定上述两个选项之一。
  - `OS_ERR_TASK_WAITING`：如果有一个或多个任务正在等待互斥量且指定了 `OS_OPT_DEL_NO_PEND`。

### 返回值

正在等待互斥量的任务数量，如果发生错误则为 0。

### 注意/警告

谨慎使用此调用，因为其他任务可能期望互斥量存在。

### EXAMPLE

```c
OS_MUTEX DispMutex;

void Task (void *p_arg)
{
    OS_ERR err;

    (void)&p_arg;
    while (DEF_ON) {
        :
        OSMutexPend(&DispMutex,
                    0,
                    OS_OPT_PEND_BLOCKING,
                    &err);
        /* Check "err" */
        :
    }
}
```

## A-30 OSMutexPend()

```c
void  OSMutexPend (OS_MUTEX  *p_mutex,
               OS_TICK       timeout,
               OS_OPT        opt,
               CPU_TS       *p_ts,
               OS_ERR       *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_MUTEX.C | 仅任务 | OS_CFG_MUTEX_EN |

OSMutexPend() 在任务需要对资源进行独占访问时使用。如果任务调用 OSMutexPend() 且互斥量可用，OSMutexPend() 将互斥量交给调用者并返回到其调用者。请注意，除了将 `p_err` 设置为 `OS_ERR_NONE` 外，实际上没有任何内容交给调用者，此时调用者可以假设它拥有互斥量。

但是，如果互斥量已由另一个任务拥有，OSMutexPend() 会将调用任务放入互斥量的等待列表中。该任务将等待，直到拥有互斥量的任务释放互斥量（从而释放资源），或者直到指定的超时过期。如果在超时过期前发出互斥量信号，µC/OS-III 将恢复等待互斥量的最高优先级任务。

请注意，如果互斥量由低优先级任务拥有，OSMutexPend() 会将拥有互斥量的任务的优先级提升到与请求互斥量的任务相同的优先级。当所有者释放互斥量时，所有者的优先级将恢复到其原始优先级（参见 OSMutexPost()）。

OSMutexPend() 允许嵌套。同一任务可以多次调用 OSMutexPend()。但是，同一任务随后必须调用等效次数的 OSMutexPost() 来释放互斥量。

### 参数

- `p_mutex` 是指向互斥量的指针。

### timeout（超时）

指定超时值（以时钟滴答为单位），用于在互斥量未在指定超时内发出信号（即发布）时允许任务恢复执行。超时值为 0 表示任务希望永久等待互斥量。超时值未与时钟滴答同步。超时计数将在下一个时钟滴答时递减，这可能会立即发生。

### opt

确定用户在互斥量不可用时是否要阻塞。此参数必须设置为以下值之一：

- `OS_OPT_PEND_BLOCKING`，或
- `OS_OPT_PEND_NON_BLOCKING`

请注意，在指定 `OS_OPT_PEND_NON_BLOCKING` 时，超时参数应设置为 0，因为使用此选项时超时值无关紧要。

### p_ts

是指向时间戳的指针，指示发布互斥量、中止挂起或删除互斥量的时间。如果传递 NULL 指针（即 `(CPU_TS *)0`），用户将不会接收时间戳。换句话说，传递 NULL 指针是有效的，并表示不需要时间戳。

当任务需要知道互斥量何时发布，或任务在互斥量发布后花了多长时间恢复时，时间戳很有用。在后一种情况下，用户必须调用 `OS_TS_GET()` 并计算 `OS_TS_GET()` 当前值与 `*p_ts` 之间的差值。换句话说：

```
delta = OS_TS_GET() - *p_ts;
```

### p_err

是指向用于保存错误代码的变量的指针：

- `OS_ERR_NONE`：如果调用成功且互斥量可用。
- `OS_ERR_MUTEX_NESTING`：如果调用任务已拥有互斥量且尚未发布所有嵌套值。
- `OS_ERR_MUTEX_OWNER`：如果调用任务已拥有互斥量。
- `OS_ERR_OBJ_PTR_NULL`：如果 `p_mutex` 是 NULL 指针。





| OS_ERR_OBJ_TYPE | 如果用户未传递互斥量的指针。 |
| OS_ERR_OPT_INVALID | 如果未指定有效选项。 |
| OS_ERR_PEND_ISR | 如果尝试从 ISR 获取互斥量。 |
| OS_ERR_SCHED_LOCKED | 如果在调度器锁定时调用此函数。 |
| OS_ERR_TIMEOUT | 如果在指定超时时间内互斥量不可用。 |

### 返回值

无

### 注意/警告

- 必须在使用互斥量之前创建它们。
- 不要挂起拥有互斥量的任务。此外，不要让互斥量所有者等待任何其他 µC/OS-III 对象（即信号量、事件标志或队列），并延迟拥有互斥量的任务。代码应尽快释放资源。

### 示例

```
OS_MUTEX DispMutex;

void DispTask (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    (void)&p_arg;
    while (DEF_ON) {
        OSSemPend(&DispMutex,
                  0,
                  OS_OPT_PEND_BLOCKING,
                  &ts,
                  &err);
        /* Check "err" */
    }
}
```

## A-31 OSMutexPendAbort()

```
void OSMutexPendAbort (OS_MUTEX *p_mutex,
OS_OPT opt,
OS_ERR *p_err)
```

| 文件 | 调用来源 | 由代码启用 |
| :--- | :--- | :--- |
| OS_MUTEX.C | 仅任务 | OS_CFG_MUTEX_EN 和 OS_CFG_MUTEX_PEND_ABORT_EN |

OSMutexPendAbort() 中止并就绪当前正在等待互斥量的任何任务。此函数应用于故障中止对互斥量的等待，而不是通过 OSMutexPost() 正常发送信号给互斥量。

### 参数

- p_mutex: 是指向互斥量的指针。
- opt: 指定是仅中止等待互斥量的最高优先级任务，还是中止所有等待互斥量的任务：
  - OS_OPT_PEND_ABORT_1: 仅中止等待互斥量的最高优先级任务。
  - OS_OPT_PEND_ABORT_ALL: 中止所有等待互斥量的任务。
  - OS_OPT_POST_NO_SCHED: 指定即使已中止较高优先级任务的挂起，也不应调用调度器。调度将需要从另一个函数中进行。如果调用 OSMutexPendAbort() 的任务将执行其他挂起中止，则用户会选择此选项，在所有任务完成之前不应重新调度，并且多个挂起中止应同时发生。

p_err 是指向用于保存错误代码的变量的指针：

- OS_ERR_NONE: 如果至少中止了一个任务。检查返回值以了解中止的任务数量。
- OS_ERR_OBJ_PTR_NULL: 如果 `p_mutex` 是 NULL 指针。
- OS_ERR_OBJ_TYPE: 如果用户未传递指向互斥量的指针。
- OS_ERR_OPT_INVALID: 如果用户指定了无效选项。
- OS_ERR_PEND_ABORT_ISR: 如果尝试从 ISR 调用此函数
- OS_ERR_PEND_ABORT_NONE: 如果没有任务被中止。

### 返回值

OSMutexPendAbort() 返回由此函数使其准备好运行的任务数量。零表示没有任务在等待互斥量，因此此函数无效。

### 注意/警告

必须在使用互斥量之前创建它们。

### 示例

```
OS_MUTEX DispMutex;

void DispTask (void *p_arg)
{
    OS_ERR  err;
    OS_OBJ_QTY qty;

   (void)p_arg;

    while (DEF_ON) {
        :
        qty = OSMutexPendAbort(&DispMutex,
                               OS_OPT_PEND_ABORT_ALL,
                               &err);
        /* Check "err" */
    }
}
```

## A-32 OSMutexPost()

```
void OSMutexPost (OS_MUTEX *p_mutex,
                 OS_OPT     opt,
                 OS_ERR    *p_err);
```

| 文件 | 调用来源 | 由代码启用 |
|---|---|---|
| OS_MUTEX.C | 仅任务 | OS_CFG_MUTEX_EN |

通过调用 OSMutexPost() 发出信号（即释放）互斥量。仅在先通过调用 OSMutexPend() 获取互斥量时才调用此函数。如果当较高优先级任务尝试获取互斥量时，拥有互斥量的任务的优先级已被提升，则此时会恢复该任务的原始优先级。如果有一个或多个任务正在等待互斥量，则将互斥量分配给等待互斥量的最高优先级任务。然后调用调度器来确定被唤醒的任务是否现在是准备运行的最高优先级任务，如果是，则执行上下文切换以运行就绪的任务。如果没有任务在等待互斥量，则互斥量值仅设置为可用（DEF_TRUE）。

### 参数

- `p_mutex` 是指向互斥量的指针。
- `opt` 决定执行的 POST 类型。
  - `OS_OPT_POST_NONE` 未选择特殊选项。
  - `OS_OPT_POST_NO_SCHED` 发布后不调用调度器，因此即使已发布互斥量且有较高优先级任务在等待互斥量，调用者也会恢复。

如果调用 OSMutexPost() 的任务将执行其他发布操作，如果用户不希望在所有操作完成之前重新调度，并且多个发布操作应同时生效，请使用此选项。

p_err 是指向用于保存错误代码的变量的指针：

| OS_ERR_NONE | 如果调用成功且互斥量可用。 |
| OS_ERR_MUTEX_NESTING | 如果互斥量所有者已嵌套互斥量且尚未完全取消嵌套互斥量。 |
| OS_ERR_MUTEX_NOT_OWNER | 如果调用者不是互斥量的所有者，因此不允许释放它。 |
| OS_ERR_OBJ_PTR_NULL | 如果 p_mutex 是 NULL 指针。 |
| OS_ERR_OBJ_TYPE | 如果未传递指向互斥量的指针。 |
| OS_ERR_POST_ISR | 如果尝试从 ISR 发布互斥量。 |

### 返回值

无

### 注意/警告

- 必须在使用互斥量之前创建它们。
- 不要从 ISR 调用此函数。

### 示例

```
OS_MUTEX DispMutex;

void TaskX (void *p_arg)
{
    OS_ERR err;

    (void)&p_arg;

    while (DEF_ON) {
        OSMutexPend(DispMutex,
                    OS_OPT_PEND_NONE,
                    0,
                    &err);
        /* Check "err" */
    }
}
```

## A-33 OSPendMulti()

```
OS_OBJ_QTY OSPendMulti(OS_PEND_DATA *p_pend_data_tbl,
OS_OBJ_QTY tbl_size,
OS_TICK timeout,
OS_OPT opt,
OS_ERR *p_err);
```

| 文件 | 调用来源 | 由代码启用 |
|---|---|---|
| OS_PEND_MULTI.C | 仅任务 | OS_CFG_PEND_MULTI_EN && (OS_CFG_Q_EN || OS_CFG_SEM_EN) |

当任务预期要等待多个内核对象（具体为信号量或消息队列）时，使用 OSPendMulti()。如果在调用 OSPendMulti() 时多个此类对象已就绪，则所有可用对象和消息（如果有）都将作为就绪返回给调用者。如果没有对象就绪，OSPendMulti() 将挂起当前任务，直到发生以下情况之一：

- 对象变为就绪，
- 发生超时，
- 一个或多个任务被删除或挂起中止，或
- 一个或多个对象被删除。

如果对象变为就绪，且有多个任务正在等待该对象，µC/OS-III 将恢复等待该对象的最高优先级任务。

使用 OSTaskSuspend() 挂起的挂起任务仍可从多挂起消息队列接收消息，或从多挂起信号量获取信号。但是，该任务将保持挂起状态，直到通过调用 OSTaskResume() 恢复它。

### 参数

p_pend_data_tbl 是指向 OS_PEND_DATA 表的指针。调用者将使用此表来了解此调用的结果。此外，调用者必须为每个想要挂起的对象初始化 OS_PEND_DATA 字段的 .PendObjPtr 字段（参见下面的示例）。

- **tbl_size** 是 p_pend_data_tbl 指向的 OS_PEND_DATA 表中的条目数。此值指示任务将要挂起多少个对象。

- **timeout** 指定调用任务愿意等待对象发布的时间量（以时钟滴答为单位）。超时值为 0 表示任务希望永久等待任何多挂起对象。超时值与时钟滴答不同步。超时计数将在下一个时钟滴答开始递减，这可能会立即发生。

**p_err** 是指向保存错误代码的变量的指针：

| 错误代码 | 描述 |
| --- | --- |
| OS_ERR_NONE | 如果任何多挂起对象已就绪。 |
| OS_ERR_OBJ_TYPE | 如果 p_pend_data_tbl 中的任何 .PendObjPtr 是 NULL 指针、不是信号量或不是消息队列。 |
| OS_ERR_OPT_INVALID | 如果指定了无效选项。 |
| OS_ERR_PEND_ABORT | 表示多挂起对象已中止；检查 p_pend_data_tbl 的 .RdyObjPtr 以了解哪个对象被中止。第一个非 NULL .RdyObjPtr 是被中止的对象。 |
| OS_ERR_PEND_DEL | 表示多挂起对象已删除；检查 p_pend_data_tbl 的 .RdyObjPtr 以了解哪个对象被删除。第一个非 NULL .RdyObjPtr 是被删除的对象。 |
| OS_ERR_PEND_ISR | 如果从 ISR 调用此函数。 |
| OS_ERR_PEND_LOCKED | 如果在调度器锁定时调用此函数。 |
| OS_ERR_PEND_WOULD_BLOCK | 如果调用者不想阻塞且没有对象就绪。 |
| OS_ERR_PTR_INVALID | 如果 p_pend_data_tbl 是 NULL 指针。 |
| OS_ERR_TIMEOUT | 如果在指定超时时间内没有多挂起对象就绪。 |





### 返回值

OSPendMulti() 返回就绪的多挂对象数量。如果对象被挂起中止或删除，返回值将为 0。检查 *p_err 的值以了解此调用的确切结果。如果在指定的超时时间内没有就绪的多挂对象，或因任何错误，p_pend_data_tbl 数组中的 .RdyObjPtr 都将为 NULL。

当对象被发布时，p_pend_data_tbl 的 OS_PEND_DATA 字段包含有关发布对象的其他信息：

| .RdyObjPtr | 包含指向就绪或已发布对象的指针，如果对象未就绪或未被发布，则为 NULL 指针。 |
| .RdyMsgPtr | 如果挂起的对象是消息队列且队列已被发布，此字段包含消息。 |
| .RdyMsgSize | 如果挂起的对象是消息队列且队列已被发布，此字段包含消息的大小（以字节数计）。 |
| .RdyTS | 如果挂起的对象已被发布，此字段包含对象发布的时间戳。注意，如果对象被删除或挂起中止，此字段包含条件发生时的时间戳。 |

### 注意/警告

- 消息队列或信号量对象必须在使用前创建。
- 不要从 ISR 中调用 OSPendMulti()。
- 用户不能对事件标志和互斥量进行多挂。

### 示例

```
OS_SEM   Sem1;
OS_SEM   Sem2;
OS_Q     Q1;
OS_Q     Q2;

void  Task (void *p_arg)
{
    OS_PEND_DATA  pend_data_tbl[4];
    OS_ERR        err;
    OS_OBJ_QTY    nbr_rdy;

    (void)p_arg;

    while (DEF_ON) {
        pend_data_tbl[0].PendObjPtr = (OS_FEND_OBJ *)Sem1;
        pend_data_tbl[1].PendObjPtr = (OS_FEND_OBJ *)Sem2;
        pend_data_tbl[2].PendObjPtr = (OS_FEND_OBJ *)Q1;
        pend_data_tbl[3].PendObjPtr = (OS_FEND_OBJ *)Q2;
        nbr_rdy = OSPendMulti(&pend_data_tbl[0],
                              4,
                              OS_OPT_PEND_BLOCKING,
                              &err);

        /* Check "err" */
        ;
        ;
    }
}
```

## A-34 OSQCreate()

```
void OSQCreate (OS_Q *p_q, CPU_CHAR *p_name, OS_MSG_QTY max_qty, OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_q.c | 任务或启动代码 | OS_CFG_Q_EN 和 OS_CFG_MSG_EN |

OSQCreate() 创建一个消息队列。消息队列允许任务或 ISR 将指针大小的变量（消息）发送给一个或多个任务。发送的消息含义特定于应用程序。

### 参数

- **p_q** 是指向消息队列控制块的指针。假设消息队列的存储将在应用程序中分配。用户需要按如下方式声明一个“全局”变量，并将此变量的指针传递给 `OSQCreate()`：
  
  `OS_Q MyMsgQ;`

- **p_name** 是指向用于命名消息队列的 ASCII 字符串的指针。该名称可以由调试器或 uC/Probe 显示。

- **msg_size** 表示消息队列的最大大小（必须非零）。如果用户打算不限制队列的大小，只需传递一个非常大的数字。当然，如果 OS_MSG 池中没有足够的 `OS_MSGs`，发布调用（即 `OSQPost()`）将简单地失败，并且错误代码将指示没有更多的 `OS_MSGs` 可用。

- **p_err** 是指向用于保存错误代码的变量的指针：
  
  `OS_ERR_NONE` 如果调用成功且互斥量已被创建。
  
  `OS_ERR_CREATE_ISR` 如果尝试从 ISR 中创建消息队列。

| 错误代码 | 描述 |
| :--- | :--- |
| OS_ERR_NAME | 如果 p_name 是 NULL 指针。 |
| OS_ERR_OBJ_CREATED | 如果 p_q 已经指向一个消息队列。换句话说，用户正在尝试创建一个已经创建的消息队列。 |
| OS_ERR_OBJ_PTR_NULL | 如果 p_q 是 NULL 指针。 |
| OS_ERR_Q_SIZE | 如果指定的大小为 0。 |

### 返回值

无

### 注意/警告

队列必须在使用前创建。

### 示例

```
OS_Q CommQ;

void main (void)
{
    OS_ERR err;

    OSInit(&err);    /* Initialize uC/OS-III */
    ;
    ;
    OSQCreate(&CommQ,
              "Comm Queue",
              10,
              &err);    /* Create COMM Q */
    /* Check "err" */
    ;
    ;
    OSStart();    /* Start Multitasking */
}
```

## A-35 OSQDel()

```
OS_OBJ_QTY OSQDel(
    OS_Q *p_q,
    OS_OPT opt,
    OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_q.c | 仅任务 | OS_CFG_Q_EN 和 OS_CFG_Q_DEL_EN |

OSQDel() 用于删除消息队列。应谨慎使用此函数，因为多个任务可能依赖于消息队列的存在。一般来说，在删除消息队列之前，先删除所有可以访问该消息队列的任务。但是，强烈建议不要在运行时删除内核对象。

### 参数

- **p_q** 是指向要删除的消息队列的指针。

- **opt** 指定是仅在没有挂起任务时删除队列 (`OS_OPT_DEL_NO_PEND`)，还是无论任务是否挂起始终删除队列 (`OS_OPT_DEL_ALWAYS`)。在这种情况下，所有挂起的任务都将就绪。

- **p_err** 是指向用于保存错误代码的变量的指针。错误代码可以是以下之一：
  - `OS_ERR_NONE` 如果调用成功且消息队列已被删除。
  - `OS_ERR_DEL_ISR` 如果用户尝试从 ISR 中删除消息队列。
  - `OS_ERR_OBJ_PTR_NULL` 如果为 `p_q` 传递 NULL 指针。
  - `OS_ERR_OBJ_TYPE` 如果 `p_q` 不指向队列。
  - `OS_ERR_OPT_INVALID` 如果未指定 `opt` 参数中提到的两个选项之一。
  - `OS_ERR_TASK_WAITING` 如果一个或多个任务正在消息队列上等待消息，并且指定仅在没有任务挂起时才删除。

### 返回值

正在等待消息队列的任务数量，如果检测到错误则为 0。

### 注意/警告

- 消息队列必须在使用前创建。
- 必须谨慎使用此函数。通常期望队列存在的任务 *必须* 检查 `OSQPend()` 的返回代码。

### 示例

```
OS_Q DispQ;

void Task (void *p_arg)
{
    OS_ERR err;

    (void)p_arg;
    while (DEF_ON) {    
        ;
        OSQPend(&DispQ,
                 OS_OPT_PEND_FLAG_CLR,
                 &err);
        /* Check "err" */
    }
}
```

## A-36 OSQFlush()

```
OS_MSG_QTY OSQFlush (OS_Q *p_q,
OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_q.c | 仅任务 | OS_CFG_Q_EN 和 OS_CFG_Q_FLUSH_EN |

OSQFlush() 清空消息队列的内容并消除发送到队列的所有消息。无论任务是否正在等待队列（因此没有消息存在），或者队列包含一个或多个消息，此函数的执行时间相同。队列中的 OS_MSG 将简单地返回到 OS_MSG 的空闲池中。

### 参数

`p_q` 是指向消息队列的指针。

`p_err` 是指向将包含此函数返回的错误代码的变量的指针。

- `OS_ERR_NONE` 如果消息队列已被刷新。
- `OS_ERR_FLUSH_ISR` 如果从 ISR 中调用此函数。
- `OS_ERR_OBJ_PTR_NULL` 如果 `p_q` 是 NULL 指针。
- `OS_ERR_OBJ_TYPE` 如果尝试刷新消息队列以外的对象。

### 返回值

从消息队列释放的 OS_MSG 条目数量。注意，OS_MSG 条目将返回到 OS_MSG 的空闲池中。

### 注意/警告

- 队列必须在使用前创建。
- 请非常小心地使用此函数。刷新队列时，您将丢失对队列条目所指向内容的引用，可能导致 '内存泄漏'。用户指向的、由队列条目引用的数据很可能应该被释放（即，释放）。要刷新包含条目的队列，请改用带有 OS_OPT_PEND_NON_BLOCKING 选项的 OSQPend()。

### 示例

```
OS_Q CommQ;

void Task (void *p_arg)
{
    OS_ERR err;

    (void)p_arg;
    while (DEF_ON) {
        ;
        entries = OSQFlush(&CommQ,
                           &err);
        /* Check "err" */
        ;
    }
}
```





## A-37 OSQPend()

```
void *OSQPend(OS_Q *p_q,
              OS_TICK timeout,
              OS_OPT opt,
              OS_MSG_SIZE *p_msg_size,
              CPU_TS *p_ts,
              OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_q.c | 仅任务 | OS_CFG_Q_EN 和 OS_CFG_MSG_EN |

当任务想要从消息队列接收消息时，使用 OSQPend()。消息通过消息队列发送到任务，发送方可以是 ISR，也可以是使用 OSQPost() 调用的另一个任务。接收到的消息是指针大小的变量，其用途特定于应用程序。如果在调用 OSQPend() 时消息队列中已有至少一条消息，则会检索该消息并返回给调用者。

如果消息队列中没有消息，并且 opt 参数指定了 OS_OPT_PEND_BLOCKING，则 OSQPend() 会挂起当前任务（假设调度器未锁定），直到收到消息或用户指定的超时过期。如果向消息队列发送消息且多个任务正在等待该消息，µC/OS-III 会恢复等待中优先级最高的任务。

使用 OSTaskSuspend() 挂起的等待任务可以接收消息。但是，该任务将保持挂起状态，直到通过调用 OSTaskResume() 恢复。

如果队列中没有消息，并且 opt 参数指定了 OS_OPT_PEND_NON_BLOCKING，则 OSQPend() 会返回适当的错误代码给调用者，并返回一个 NULL 指针。

### 参数

- p_q 是指向接收消息的队列的指针。
- timeout 允许任务在指定的时钟滴答数内未从消息队列接收到消息时恢复执行。超时值为 0 表示任务愿意永远等待消息。超时值与时钟滴答不同步。超时计数将在下一个时钟滴答开始递减，这可能会立即发生。

**opt** 确定在队列中没有可用消息时是否阻塞。此参数必须设置为以下之一：

OS_OPT_PEND_BLOCKING，或

OS_OPT_PEND_NON_BLOCKING

请注意，在指定 OS_OPT_PEND_NON_BLOCKING 时，timeout 参数应设置为 0，因为使用此选项时超时值无关紧要。

**p_msg_size** 是指向变量的指针，该变量将接收消息的大小（以字节数为单位）。

**p_ts** 是指向变量的指针，该变量将接收接收消息的时间戳。如果传递 NULL 指针（即 (CPU_TS *)0），则不会返回时间戳。传递 NULL 指针是有效的，并表示用户不需要时间戳。

当用户希望任务知道消息队列是什么时候发布的，或者任务在消息队列发布后花了多长时间恢复时，时间戳很有用。在后一种情况下，调用 OS_TS_GET() 并计算时间戳当前值与 *p_ts 之间的差值。换句话说：

```
delta = OS_TS_GET() - *p_ts;
```

**p_err** 是指向用于保存错误代码的变量的指针。

| 错误代码 | 描述 |
|---|---|
| OS_ERR_NONE | 已接收消息。 |
| OS_ERR_OBJ_PTR_NULL | p_q 是 NULL 指针。 |
| OS_ERR_OBJ_TYPE | p_q 未指向消息队列。 |
| OS_ERR_PEND_ABORT | 因为另一个任务调用了 OSQPendAbort()，所以等待被中止。 |
| OS_ERR_PEND_ISR | 该函数从 ISR 中调用。 |
| OS_ERR_PEND_WOULD_BLOCK | 以 OS_OPT_PEND_NON_BLOCKING 设置 opt 参数调用此函数，且队列中没有消息。 |
| OS_ERR_SCHED_LOCKED | 在调度器锁定时调用此函数。 |
| OS_ERR_TIMEOUT | 在指定的超时时间内未接收到消息。 |

### 返回值

消息（即指针），如果未接收到任何消息则为 NULL 指针。请注意，实际消息可能为 NULL 指针，因此应检查返回的错误代码，而不是依赖返回值。

### 注意/警告

- 队列必须在使用前创建。
- 用户不能从 ISR 中调用 OSQPend()。

### 示例

```
OS_Q CommQ;

void CommTask( void *p_arg)
{
    OS_ERR   err;
    void     *p_msg;
    OS_MSG_SIZE msg_size;
    CPU_TS   ts;

    (void)p_arg;

    while (DEF_ON) {
        ;
        p_msg = OSQPend(CommQ,
                       100,
                       OS_OPT_PEND_BLOCKING,
                       &msg_size,
                       &ts,
                       &err);
        /* Check "err" */
        ;
    }
}
```

## A-38 OSQPendAbort()

```
OS_OBJ_QTY  OSQPendAbort (OS_Q  *p_q,
                    OS_OPT   opt,
                    OS_ERR  *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_q.c | 仅任务 | OS_CFG_Q_EN 和 OS_CFG_Q_PEND_ABORT_EN |

OSQPendAbort() 中止并使当前正在等待消息队列的任何任务就绪。此函数应用于中止对消息队列的等待（故障中止），而不是通过 OSQPost() 向消息队列发送信号。

### 参数

- p_q 是指向需要中止等待的队列的指针。
- opt 确定要执行的中止类型。

- OS_OPT_PEND_ABORT_1 中止仅等待消息队列的最高优先级任务的等待。

- OS_OPT_PEND_ABORT_ALL 中止所有等待消息队列的任务的等待。

- OS_OPT_POST_NO_SCHED 指定不应调用调度器，即使已中止更高优先级任务的等待。调度将需要从另一个函数执行。如果调用 OSQPendAbort() 的任务正在执行其他等待中止，且在完成前不执行重新调度，并且多个等待中止应同时生效，请使用此选项。

- p_err 是指向保存错误代码的变量的指针：

| 错误代码 | 描述 |
|---|---|
| OS_ERR_NONE | 至少有一个等待消息队列的任务已就绪并被告知等待中止。检查返回值以了解消息队列等待被中止的任务数量。 |
| OS_ERR_PEND_ABORT_ISR | 从 ISR 中调用 |
| OS_ERR_PEND_ABORT_NONE | 没有任务在消息队列上等待 |
| OS_ERR_OBJ_PTR_NULL | p_q 是 NULL 指针。 |
| OS_ERR_OBJ_TYPE | p_q 未指向消息队列。 |
| OS_ERR_OPT_INVALID | 指定了无效选项。 |

### 返回值

OSQPendAbort() 返回由此函数使其准备好运行的任务数量。零表示没有任务在消息队列上等待，因此此函数无效。

### 注意/警告

队列必须在使用前创建。

### 示例

```
OS_Q CommQ;

void CommTask(void *p_arg)
{
    OS_ERR  err;
    OS_OBJ_QTY nbr_tasks;

    (void)p_arg;
    while (DEF_ON) {
        nbr_tasks = OSQPendAbort(&CommQ,
                                 OS_OPT_PEND_ABORT_ALL,
                                 &err);
        /* Check "err"  */
    }
}
```

## A-39 OSQPost()

```
void OSQPost (OS_Q *p_q,
                 void *p_void,
                 OS_MSG_SIZE msg_size,
                 OS_OPT opt,
                 OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_q.c | 任务或 ISR | OS_CFG_Q_EN |

OSQPost() 通过消息队列向任务发送消息。消息是指针大小的变量，其用途特定于应用程序。如果消息队列已满，则向调用者返回错误代码。在这种情况下，OSQPost() 会立即返回给其调用者，并且消息不会放入消息队列。

如果有任何任务正在等待向消息队列发布消息，则最高优先级任务接收消息。如果等待消息的任务优先级高于发送消息的任务，则高优先级任务恢复，发送消息的任务被挂起；也就是说，会发生上下文切换。消息队列可以是先进先出（OS_OPT_POST_FIFO），也可以是后进先出（OS_OPT_POST_LIFO），具体取决于 opt 参数中指定的值。

如果有任何任务正在消息队列处等待消息，OSQPost() 允许用户将消息发布到队列中等待的最高优先级任务（opt 设置为 OS_OPT_POST_FIFO 或 OS_OPT_POST_LIFO），或发布到消息队列中等待的所有任务（opt 设置为 OS_OPT_POST_ALL）。在两种情况下，都会发生调度，除非 opt 也设置为 OS_OPT_POST_NO_SCHED。

### 参数

p_q 是指向正在发布消息的消息队列的指针。

p_void 是实际发布的消息。p_void 是指针大小的变量。其含义特定于应用程序。

msg_size 指定消息的大小（以字节数为单位）。





**opt** 决定执行的 POST 类型。最后两个选项可以添加到 `OS_OPT_POST_FIFO` 或 `OS_OPT_POST_LIFO` 中，以创建不同的组合：

**OS_OPT_POST_FIFO** 将消息 POST 到队列末尾（FIFO），或向单个等待任务发送消息。

**OS_OPT_POST_LIFO** 将消息 POST 到队列前端（LIFO），或向单个等待任务发送消息。

**OS_OPT_POST_ALL** 将消息 POST 到正在等待队列的所有任务。此选项可以添加到 `OS_OPT_POST_FIFO` 或 `OS_OPT_POST_LIFO`。

**OS_OPT_POST_NO_SCHED** POST 后不调用调度器，因此即使消息已发送到优先级高于调用方的任务所在的消息队列，调用方也会恢复执行。如果任务（或 ISR）调用 `OSPost()` 将执行更多 POST 操作，用户不希望在完成前重新调度，且多个 POST 需要同时生效，请使用此选项。

**p_err** 是指向变量的指针，该变量将包含此函数返回的错误代码。

**OS_ERR_NONE** 如果队列上没有任务在等待。在这种情况下，返回值也为 0。

**OS_ERR_MSG_POOL_EMPTY** 如果没有更多的 `OS_MSG` 结构可用于存储消息。

**OS_ERR_OBJ_PTR_NULL** 如果 `p_q` 是 `NULL` 指针。

**OS_ERR_OBJ_TYPE** 如果 `p_q` 不指向消息队列。

**OS_ERR_Q_MAX** 如果队列已满，因此无法接受更多消息。

### RETURNED VALUE

### 返回值

None

无

### NOTES/WARNINGS

### 注意/警告

- Queues must be created before they are used.
- 队列在使用前必须创建。
- Possible combinations of options are:
- 选项的可能组合如下：
  - OS_OPT_POST_FIFO
  - OS_OPT_POST_LIFO
  - OS_OPT_POST_FIFO + OS_OPT_POST_ALL
  - OS_OPT_POST_LIFO + OS_OPT_POST_ALL
  - OS_OPT_POST_FIFO + OS_OPT_POST_NO_SCHED
  - OS_OPT_POST_LIFO + OS_OPT_POST_NO_SCHED
  - OS_OPT_POST_FIFO + OS_OPT_POST_ALL + OS_OPT_POST_NO_SCHED
  - OS_OPT_POST_LIFO + OS_OPT_POST_ALL + OS_OPT_POST_NO_SCHED
- Although the example below shows calling OSQPost() from a task, it can also be called from an ISR.
- 尽管下面的示例显示从任务中调用 OSQPost()，但也可以从 ISR 中调用。

### EXAMPLE

### 示例

```
OS_Q			CommQ;
CPU_INT08U	CommRxBuf[100];

void CommTaskRx (void *p_arg)
{
    OS_ERR err;

    (void)p_arg;
    while (DEF_ON) {
        :
        OSQPost(&CommQ,
                &CommRxBuf[0],
                sizeof(CommRxBuf),
                OS_OPT_POST_FIFO + OS_OPT_POST_ALL + OS_OPT_POST_NO_SCHED,
                &err);
        /* Check "err" */
        :
    }
}
```

## A-40 OSSafetyCriticalStart()

```
void OSSafetyCriticalStart (void)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_core.c | 仅任务 | OS_SAFETY_CRITICAL_EN 165108 |

OSSafetyCriticalStart() 允许您的代码通知 µC/OS-III，您已完成所有内核对象的初始化和创建。调用 OSSafetyCriticalStart() 后，您的应用程序代码将不再被允许创建内核对象。

### ARGUMENTS

### 参数

None

无

### RETURNED VALUE

### 返回值

None

无

### NOTES/WARNINGS

### 注意/警告

None

无

### EXAMPLE

### 示例

```
void AppStartTask (void *p_arg)
{
    (void)p_arg;
    /* Create tasks and other kernel objects */
    OSSafetyCriticalStart();
    /* Your code is no longer allowed to create kernel objects */
    while (DEF_ON) {
        ;
    }
}
```

## A-41 OSSched()

```
void OSSched (void)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_core.c | 仅任务 | 不适用 |

OSSched() 允许任务调用调度器。如果创建一系列“POST”操作，并将 OS_OPT_POST_NO_SCHED 指定为 POST 选项，请使用此函数。

OSSched() 只能由任务级代码调用。此外，如果调度器已锁定（即之前已调用 OSSchedLock()），则 OSSched() 将无效。

如果比调用任务优先级更高的任务准备就绪，OSSched() 将上下文切换到该任务。

### ARGUMENTS

### 参数

None

无

### RETURNED VALUE

### 返回值

None

无

### NOTES/WARNINGS

### 注意/警告

None

无

### EXAMPLE

### 示例

```
void TaskX (void *p_arg)
{
    (void)p_arg;

    while (DEF_ON) {
        ;
        OSQPost();       /* Posts with OS_OPT_POST_NO_SCHED option     */
        /* Check "err"                                 */
        OSQPost();
        /* Check "err"                                 */
        OSQPost();
        /* Check "err"                                 */
        ;
        OSSched();    /* Run the scheduler             */
        ;
    }
}
```

## A-42 OSSchedLock()

```
void OSSchedLock ( OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_core.c | 仅任务 | 不适用 |

OSSchedLock() 会阻止任务重新调度，直到调用其对应函数 OSSchedUnlock() 为止。调用 OSSchedLock() 的任务保留对 CPU 的控制权，即使其他优先级更高的任务准备就绪也是如此。但是，中断仍然被识别和服务（假设中断已启用）。OSSchedLock() 和 OSSchedUnlock() 必须成对使用。

µC/OS-III 允许 OSSchedLock() 嵌套多达 250 层。当进行相同次数的 OSSchedUnlock() 调用时，调度将被启用。

### ARGUMENTS

### 参数

p_err 是指向变量的指针，该变量将包含此函数返回的错误代码。

- OS_ERR_NONE 调度器已锁定。
- OS_ERR_LOCK_NESTING_OVF 如果用户调用此函数次数过多。
- OS_ERR_OS_NOT_RUNNING 如果在调用 OSStart() 之前调用此函数。
- OS_ERR_SCHED_LOCK_ISR 尝试从 ISR 调用。

### RETURNED VALUE

### 返回值

None

无

### NOTES/WARNINGS

### 注意/警告

调用 OSSchedLock() 后，应用程序不得进行会挂起当前任务执行的系统调用；也就是说，应用程序不能调用 OSTimeDly()、OSTimeDlyHMSM()、OSFlagPend()、OSSemPend()、OSMutexPend() 或 OSQPend()。由于调度器被锁定，不允许其他任务运行，系统将死锁。

### EXAMPLE

### 示例

```
void TaskX( void *p_arg )
{
    OS_ERR  err;


    (void)p_arg;
    while (DEF_ON) {
        ;
        OSSchedLock(&err);    /* Prevent other tasks to run   */
        /* Check "err"         */
        ;                       /* Code protected from context switch */
        OSSchedUnlock(&err);   /* Enable other tasks to run   */
        /* Check "err"         */
        ;
    }
}
```

## A-43 OSSchedRoundRobinCfg()

```
void  OSSchedRoundRobinCfg( CPU_BOOLEAN  en,
                            OS_TICK       dflt_time_quanta,
                            OS_ERR       *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_core.c | 任务或启动代码 | OS_CFG_SCHED_ROUND_ROBIN_EN |

OSSchedRoundRobinCfg() 用于启用或禁用轮询调度。

### ARGUMENTS

### 参数

en 设置为 DEF_ENABLED 时启用轮询调度，设置为 DEF_DISABLED 时禁用轮询调度。

dflt_time_quanta 是分配给任务的默认时间片。当任务创建时指定的时间片值为 0 时，将使用此值。换句话说，如果用户未为任务的时间片指定非零值，则将使用此值。如果为该参数传递 0，µC/OS-III 将假设时间片为 tick 频率的 1/10。例如，如果 tick 频率为 1000 Hz 且 dflt_time_quanta 指定为 0，µC/OS-III 将把时间片设置为 10 毫秒。

p_err 是指向用于保存错误代码的变量的指针：

OS_ERR_NONE 如果调用成功。

### RETURNED VALUE

### 返回值

None

无

### NOTES/WARNINGS

### 注意/警告

None

无

### EXAMPLE

### 示例

```
void main (void)
{
    OS_ERR err;

    ;
    OSInit(&err);    /* Initialize uC/OS-III */
    ;
    ;
    OSSchedRoundRobinCfg(DEF_ENABLED,
                         10,
                         &err);

    /* Check "err" */
    ;
    ;
    OSStart(&err);    /* Start Multitasking */
}
```

## A-44 OSSchedRoundRobinYield()

```
void OSSchedRoundRobinYield (OS_ERR *p_err);
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_core.c | 仅任务 | OS_CFG_SCHED_ROUND_ROBIN_EN |

OSSchedRoundRobinYield() 用于自愿放弃任务的时间片，假设有其他任务以相同优先级运行。

### ARGUMENTS

### 参数

- **p_err** 是指向用于保存错误代码的变量的指针：
  - **OS_ERR_NONE**: 如果调用成功。
  - **OS_ERR_ROUND_ROBIN_1**: 如果当前优先级别中只有一个任务准备就绪。
  - **OS_ERR_ROUND_ROBIN_DISABLED**: 如果未启用轮询调度。请参阅 OSSchedRoundRobinCfg() 以启用或禁用。
  - **OS_ERR_SCHED_LOCKED**: 如果调度器已锁定且 µC/OS-III 无法切换任务。
  - **OS_ERR_YIELD_ISR**: 如果从 ISR 中调用此函数。

### RETURNED VALUE

### 返回值

None

无

### NOTES/WARNINGS

### 注意/警告

None

无





## EXAMPLE

```
void Task( void *p_arg )
{
    OS_ERR  err;

    (void)&p_arg;
    while (DEF_ON) {
        ;

        OSSchedRoundRobin(&err);   /* Give up the CPU to the next task at same priority */
        /* Check "err" */
        ;
    }
}
```

## A-45 OSSchedUnlock()

```
void OSSchedUnlock(OS_ERR *p_err);
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_core.c | 仅任务 | 不适用 |

OSSchedUnlock() 与 OSSchedLock() 配对使用时，会重新启用任务调度。

### 参数

- **p_err**: 指向一个变量的指针，该变量将包含此函数返回的错误代码。
- **OS_ERR_NONE**: 调用成功，调度器不再被锁定。
- **OS_ERR_OS_NOT_RUNNING**: 在调用 OSStart() 之前调用此函数时。
- **OS_ERR_SCHED_LOCKED**: 指示调度器仍处于锁定状态。这表明调度器锁尚未完全嵌套解除。
- **OS_ERR_SCHED_NOT_LOCKED**: 用户未调用 OSSchedLock() 时。
- **OS_ERR_SCHED_UNLOCK_ISR**: 尝试从 ISR 中解锁调度器。

### 返回值

无

### 注意/警告

无

## EXAMPLE

```
void TaskX( void *p_arg )
{
    OS_ERR  err;


    (void)&p_arg;
    while (DEF_ON) {
        ;
        OSSchedLock(&err);    /* Prevent other tasks to run   */
        /* Check "err"        */
        ;
        /* Code protected from context switch */
        OSSchedUnlock(&err);  /* Enable other tasks to run    */
        /* Check "err"        */
        ;
    }
}
```

## A-46 OSSemCreate()

```
void OSSemCreate (OS_SEM
 *p_sem,
 CPU_CHAR *p_name,
 OS_SEM_CTR cnt,
 OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| OS_SEM.c | 任务或启动代码 | OS_CFG_SEM_EN |

OSSemCreate() 用于初始化信号量。当任务需要独占访问资源、需要将其活动与 ISR 或任务同步，或正在等待事件发生时，会使用信号量。使用信号量可以向一个或多个任务发出事件发生的信号，并使用互斥量来保护共享资源。然而，从技术角度来看，信号量两者皆可。

### 参数

**p_sem**
指向信号量控制块的指针。假设信号量的存储将在应用程序中分配。换句话说，按如下方式声明一个“全局”变量，并将指向该变量的指针传递给 `OSSemCreate()`：

```
OS_SEM MySem;
```

**p_name**
指向 ASCII 字符串的指针，用于为信号量分配名称。该名称可以由调试器或 µC/Probe 显示。

**cnt**
指定信号量的初始值。

如果信号量用于资源共享，请将信号量的初始值设置为信号量所保护的相同资源的数量。如果只有一个资源，则该值应设置为 1（这称为二元信号量）。对于多个资源，请将该值设置为资源数量（这称为计数信号量）。

如果将信号量用作信号机制，请将初始值设置为 0。

**p_err**
指向用于保存错误代码的变量的指针：

- **OS_ERR_NONE**: 调用成功且信号量已创建。
- **OS_ERR_CREATE_ISR**: 从 ISR 调用此函数时。
- **OS_ERR_NAME**: 如果 `p_name` 是 NULL 指针。
- **OS_ERR_OBJ_CREATED**: 如果信号量已创建。
- **OS_ERR_OBJ_PTR_NULL**: 如果 `p_sem` 是 NULL 指针。
- **OS_ERR_OBJ_TYPE**: 如果 `p_sem` 已初始化为不同的对象类型。

### 返回值

无

### 注意/警告

信号量必须在使用前创建。

### EXAMPLE

```
OS_SEM SwSem;

void main (void)
{
    OS_ERR err;

    ;
    OSInit(&err);    /* Initialize uC/OS-III   */
    ;
    ;
    OSSemCreate(&SwSem,
               "Switch Semaphore",
               0,
               &err);
    /* Check "err" */
    ;
    ;
    OSStart(&err);   /* Start Multitasking     */
}
```

## A-47 OSSemDel()

```
void OSSemDel( OS_SEM *p_sem,
OS_OPT opt,
OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_sem.c | 仅任务 | OS_CFG_SEM_EN 和 OS_CFG_SEM_DEL_EN |

OSSemDel() 用于删除信号量。应谨慎使用此函数，因为多个任务可能依赖于信号量的存在。一般而言，在删除信号量之前，应先删除所有访问该信号量的任务。作为一条规则，强烈建议不要在运行时删除内核对象。

删除信号量不会释放该对象。换句话说，变量的存储将保留在同一位置，除非信号量是从堆中动态分配的。对象的动态分配有其自身的一系列问题。具体来说，鉴于碎片化的可能性很高，不建议嵌入式系统从堆中分配（和释放）对象。

### 参数

- p_sem 是指向信号量的指针。

- opt 指定以下两个选项之一：OS_OPT_DEL_NO_PEND 或 OS_OPT_DEL_ALWAYS。

OS_OPT_DEL_NO_PEND 指定仅在没有任务正在等待信号量时才删除信号量。因为没有任务“当前”正在等待信号量，并不意味着任务以后不会尝试等待该信号量。此类任务将如何处理等待已删除信号量的情况？应用程序代码将不得不处理这种可能性。

OS_OPT_DEL_ALWAYS 指定删除信号量，无论是否有任务正在等待该信号量。如果有任务正在等待信号量，这些任务将被设置为可运行状态，并被告知（通过适当的错误代码）任务被就绪的原因是它正在等待的信号量已被删除。同样的推理也适用于另一个选项，任务将如何处理它们想要等待的信号量不再可用的事实？

p_err 是指向用于保存错误代码的变量的指针。错误代码可能是以下之一：

| 错误代码 | 描述 |
|---|---|
| OS_ERR_NONE | 调用成功且信号量已删除。 |
| OS_ERR_DEL_ISR | 尝试从 ISR 删除信号量时。 |
| OS_ERR_OBJ_PTR_NULL | 如果 p_sem 是 NULL 指针。 |
| OS_ERR_OBJ_TYPE | 如果 p_sem 不指向信号量。 |
| OS_ERR_OPT_INVALID | 如果 opt 参数中提到的两个选项之一未指定。 |
| OS_ERR_TASK_WAITING | 如果有一个或多个任务正在等待信号量。 |

### 返回值

无

### 注意/警告

请谨慎使用此调用，因为其他任务可能期望信号量存在。

## EXAMPLE

```
OS_SEM SwSem;

void Task (void *p_arg)
{
    OS_ERR  err;

    (void)&p_arg;

    while (DEF_ON) {
        ;
        OSSemPend(&SwSem,
                  OS_OPT_PEND_ALWAYS,
                  0,
                  &err);
        /* Check "err" */
        ;
    }
}
```

## A-48 OSSemPend()

```
OS_SEM_CTR OSSemPend (OS_SEM *p_sem,
OS_TICK timeout,
OS_OPT opt,
CPU_TS *p_ts,
OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_sem.c | 仅任务 | OS_CFG_SEM_EN |

当任务需要独占访问资源、需要将其活动与 ISR 或任务同步，或正在等待事件发生时，会使用 OSSemPend()。

当信号量用于资源共享时，如果任务调用 OSSemPend() 且信号量的值大于 0，OSSemPend() 会递减信号量并返回给调用者。但是，如果信号量的值为 0，OSSemPend() 会将调用任务放入信号量的等待列表中。该任务将等待，直到信号量的所有者（在此情况下始终是任务）通过调用 OSSemPost() 释放信号量，或指定的超时时间到期。如果在超时到期前发出信号量信号，µC/OS-III 将恢复等待信号量的最高优先级任务。

当信号量用作信号机制时，调用任务将等待，直到任务或 ISR 通过调用 OSSemPost() 发出信号量信号，或指定的超时时间到期。如果在超时到期前发出信号量信号，µC/OS-III 将恢复等待信号量的最高优先级任务。

使用 OSTaskSuspend() 挂起的处于等待状态的任务可以获取信号量。但是，该任务将保持挂起状态，直到通过调用 OSTaskResume() 恢复。

如果等待被中止或信号量被删除，OSSemPend() 也会返回。

### 参数

p_sem 是指向信号量的指针。





**timeout** 允许任务在指定的时钟滴答数内未发布信号量时恢复执行。超时值为 0 表示任务永久等待信号量。超时值与时钟滴答不同步。超时计数从下一个时钟滴答开始递减，这可能会立即发生。

- **opt** 指定在信号量不可用时调用是阻塞还是不阻塞。
  - **OS_OPT_PEND_BLOCKING** 阻塞调用者，直到信号量可用或发生超时。
  - **OS_OPT_PEND_NON_BLOCKING** 如果信号量不可用，OSSemPend() 不会阻塞，而是返回到调用者并带有适当的错误代码。

**p_ts** 是指向变量的指针，该变量将接收信号量发布、pend 中止或删除的时间戳。传递 NULL 指针是有效的，并表示不需要时间戳。

当任务必须知道信号量何时发布，或任务在信号量发布后花了多长时间才恢复时，时间戳很有用。在后一种情况下，调用 CPU_BOOL() 并计算时间戳当前值与 *p_ts 之间的差值。换句话说：

```
delta = OS_TS_GET() - *p_ts;
```

**p_err** 是指向用于保存错误代码的变量的指针：

- **OS_ERR_NONE** 如果信号量可用。
- **OS_ERR_OBJ_DEL** 如果信号量已被删除。
- **OS_ERR_OBJ_PTR_NULL** 如果 p_sem 是 NULL 指针。
- **OS_ERR_OBJ_TYPE** 如果 p_sem 不指向信号量。
- **OS_ERR_PEND_ABORT** 如果 pend 已中止。
- **OS_ERR_PEND_ISR** 如果此函数从 ISR 中调用。
- **OS_ERR_PEND_WOULD_BLOCK** 如果此函数按指定的 OS_OPT_PEND_NON_BLOCKING 调用且信号量不可用。
- **OS_ERR_SCHED_LOCKED** 如果在调度器锁定时调用此函数。
- **OS_ERR_TIMEOUT** 如果在指定的超时内未发出信号量信号。

### 返回值

信号量计数的新值。

### 注意/警告

信号量必须在使用前创建。

### 示例

```
OS_SEM SwSem;

void DispTask (void *p_arg)
{
    OS_ERR err;
    CPU_TS ts;

    (void)&p_arg;

    while (DEF_ON) {
        :

        OSSemPend(&SwSem,
                  0,
                  OS_OPT_PEND_BLOCKING,
                  &ts,
                  &err); /* Check "err" */
    }
}
```

## A-49 OSSemPendAbort()

```
OS_OBJ_QTY OSSemPendAbort (OS_SEM *p_sem,
OS_OPT opt,
OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_SEM.C | 仅任务 | OS_CFG_SEM_EN 和 OS_CFG_SEM_PEND_ABORT_EN |

OSSemPendAbort() 中止并使当前正在等待信号量的任何任务就绪。此函数应用于故障中止对信号量的等待，而不是通过 OSSemPost() 正常发出信号量信号。

### 参数

- p_sem 是指向需要中止 pend 的信号量的指针。
- opt 确定要执行的中止类型。
  - **OS_OPT_PEND_ABORT_1** 仅中止等待信号量的最高优先级任务的 pend。
  - **OS_OPT_PEND_ABORT_ALL** 中止等待信号量的所有任务的 pend。
  - **OS_OPT_POST_NO_SCHED** 指定不应调用调度器，即使已中止更高优先级任务的 pend。调度将需要从另一个函数中发生。如果调用 OSSemPendAbort() 的任务将执行其他 pend 中止，完成后将重新调度，并且多个 pend 中止应同时生效，请使用此选项。
- **p_err** 是指向保存错误代码的变量的指针。OSSemPendAbort() 将 *p_err 设置为以下值之一：
  - **OS_ERR_NONE**: 至少有一个等待信号量的任务已就绪并被告知中止的等待。检查返回值以获取信号量等待被中止的任务数量。
  - **OS_ERR_OBJ_PTR_NULL**: 如果 `p_sem` 是 NULL 指针。
  - **OS_ERR_OBJ_TYPE**: 如果 `p_sem` 不指向信号量。
  - **OS_ERR_OPT_INVALID**: 如果指定了无效选项。
  - **OS_ERR_PEND_ABORT_ISR**: 此函数从 ISR 中调用。
  - **OS_ERR_PEND_ABORT_NONE**: 没有任务被中止，因为没有任务在等待。

### 返回值

OSSemPendAbort() 返回由此函数使其准备好运行的任务数量。零表示没有任务在信号量上挂起，因此该函数无效。

### 注意/警告

信号量必须在使用前创建。

### 示例

```
OS_SEM SwSem;

void CommTask(void *p_arg)
{
    OS_ERR  err;
    OS_OBJ_QTY nbr_tasks;

    (void)&p_arg;
    while (DEF_ON) {
        :
        nbr_tasks = OSSemPendAbort(&SwSem,
                                   OS_OPT_PEND_ABORT_ALL,
                                   &err);
        /* Check "err" */
        :
    }
}
```

## A-50 OSSemPost()

```
OS_SEM_CTR OSSemPost (OS_SEM *p_sem,
                         OS_OPT opt,
                         OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_SEM.C | 任务或 ISR | OS_CFG_SEM_EN |

通过调用 OSSemPost() 发出信号量信号。如果信号量值为 0 或更大，则将其递增，并且 OSSemPost() 返回到其调用者。如果有任务正在等待信号量信号，OSSemPost() 将等待信号量的最高优先级任务从等待列表中移除并使该任务准备好运行。然后调用调度器以确定唤醒的任务是否现在是准备好运行的最高优先级任务。

### 参数

- `p_sem` 是指向信号量的指针。
- `opt` 确定要执行的 post 类型。
  - `OS_OPT_POST_1` Post 并仅使等待信号量的最高优先级任务就绪。
  - `OS_OPT_POST_ALL` Post 到等待信号量的所有任务。仅当信号量用作信号机制时才使用此选项，绝不要在信号量用于保护共享资源时使用。告诉所有共享资源的任务它们都可以访问该资源是没有意义的。
  - `OS_OPT_POST_NO_SCHED` 此选项表示调用者不希望在 post 后调用调度器。此选项可以与前两个选项中的一个组合使用。如果调用 OSSemPost() 的任务（或 ISR）将执行其他 post，用户不希望在全部完成前重新调度，并且多个 post 应同时生效，请使用此选项。
- **p_err** 是指向保存错误代码的变量的指针：
  - **OS_ERR_NONE**: 如果没有任务在信号量上等待。在这种情况下，返回值也为 0。
  - **OS_ERR_OBJ_PTR_NULL**: 如果 `p_sem` 是 NULL 指针。
  - **OS_ERR_OBJ_TYPE**: 如果 `p_sem` 不指向信号量。
  - **OS_ERR_SEM_OVF**: 如果 post 会导致信号量计数器溢出。

### 返回值

信号量计数的当前值

### 注意/警告

- 信号量必须在使用前创建。
- 您也可以从 ISR 向信号量 post，但信号量必须用作信号机制，而不是用于保护共享资源。

### 示例

```
OS_SEM SwSem;

void TaskX( void *p_arg )
{
    OS_ERR  err;
    OS_SEM_CTR  ctr;


    (void)&p_arg;
    while (DEF_ON) {
        ;

        ctr = OSSemPost(&SwSem,
                        OS_OPT_POST_1 + OS_OPT_POST_NO_SCHED,
                        &err);

        /* Check "err" */
        ;

    }
}
```

## A-51 OSSemSet()

```
void OSSemSet( OS_SEM *p_sem,
OS_SEM_CTR cnt,
OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| OS_SEM.C | 仅任务 | OS_CFG_SEM_EN 和 OS_CFG_SEM_SET_EN |

OSSemSet() 用于更改信号量计数的当前值。当信号量用作信号机制时，通常会选择此函数。然后可以使用 OSSemSet() 将计数重置为任何值。如果信号量计数已经是 0，则仅在没有任务在信号量上等待时才更改计数。

### 参数

- **p_sem**: 是指向用作信号机制的信号量的指针。
- **cnt**: 是信号量应设置为的所需计数。
- **p_err**: 是指向用于保存错误代码的变量的指针：
  - **OS_ERR_NONE**: 如果计数已更改，或未更改，因为有一个或多个任务在信号量上等待。
  - **OS_ERR_OBJ_PTR_NULL**: 如果 p_sem 是 NULL 指针。
  - **OS_ERR_OBJ_TYPE**: 如果 p_sem 不指向信号量。
  - **OS_ERR_SET_ISR**: 如果此函数从 ISR 中调用。
  - **OS_ERR_TASK_WAITING**: 如果有任务在信号量上等待。

### 返回值

无

### 注意/警告

如果信号量用于保护共享资源，请勿使用此函数。





## EXAMPLE

```
OS_SEM SwSem;

void Task (void *p_arg)
{
    OS_ERR err;

    (void)p_arg;

    while (DEF_ON) {
        OSSemPend(SwSem,
                  0,
                  OS_OPT_PEND_BLOCKING,
                  &err); /* Reset the semaphore count */
        0;
        ;
        /* Check "err" */
        :
    }
}
```

## A-52 OSStart()

```
void OSStart ( OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_core.c | 仅启动代码 | N/A |

OSStart() 在 µC/OS-III 下启动多任务。此函数通常在调用 OSInit() 后从启动代码中调用。OSStart() 不会返回给调用者。一旦 µC/OS-III 运行，再次调用 OSStart() 将无效。

### 参数

p_err 是指向用于保存错误代码的变量的指针：

OS_ERR_FATAL_RETURN 如果我们曾返回到此函数。

OS_ERR_OS_RUNNING 如果内核已经在运行。换句话说，如果此函数已经被调用。

### 返回值

无

### 注意/警告

OSInit() 必须在调用 OSStart() 之前调用。OSStart() 应仅由应用程序代码调用一次。但是，如果多次调用 OSStart()，第二次及后续调用将无任何效果。

## EXAMPLE

```
void main (void)
{
    OS_ERR err;

    ;                       /* User Code */
    OSInit(&err);           /* Initialize uC/OS-III */
    /* Check "err" */
    ;                       /* User Code */

    OSStart(&err);         /* Start Multitasking */
    /* Any code here should NEVER be executed! */
}
```

## A-53 OSStartHighRdy()

```
void OSStartHighRdy (void)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| OS_CPU_A.ASM | OSStart() | N/A |

OSStartHighRdy() 负责启动在调用 OSStart() 之前创建的最高优先级任务。

### 参数

无

### 返回值

无

### 注意/警告

无

### 示例

OSStartHighRdy() 的伪代码如下所示。

```
void OSStartHighRdy (void)
{
    OSTaskSwHook();       (1)
    SP = OSTCBHighRdyPtr->StkPtr;   (2)
    Pop CPU registers off the task's stack;   (3)
    Return from Interrupt;   (4)
}
```

- (1) OSStartHighRdy() 必须调用 OSTaskSwHook()。

调用时，OSTCBCurPtr 和 OSTCBHighRdyPtr 均指向所创建的最高优先级任务的 OS_TCB。

OSTaskSwHook() 应检查 OSTCBCurPtr 是否不等于 OSTCBHighRdyPtr，因为这是 OSTaskSwHook() 第一次被调用，且没有任务被切换出。

- (2) 将 CPU 堆栈指针寄存器加载为要启动的任务的栈顶（TOS）。TOS 位于 OS_TCB 的 .StkPtr 字段中。为方便起见，.StkPtr 字段是 OS_TCB 数据结构的第一个字段。这使其易于从汇编语言访问。

- (3) 从任务的堆栈帧中弹出寄存器。请回顾，寄存器应以与在中断服务例程开始时压入相同的顺序放置在堆栈帧中。

- (4) 执行从中断返回，这将启动任务，仿佛它是在从真正的中断返回时恢复的。

## A-54 OSStatReset()

```
void OSStatReset( OS_ERR *p_err )
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_stat.c | 仅任务 | OS_CFG_STAT_TASK_EN |

OSStatReset() 用于重置 µC/OS-III 维护的统计变量。具体而言，包括每个任务的最大中断禁用时间、最大调度器锁定时间、消息到达任务队列所需的最大时间、信号到达任务所需的最大时间等。

### 参数

**p_err** 是指向用于保存错误代码的变量的指针：

- OS_ERR_NONE：调用成功。
- OS_ERR_STAT_RESET_ISR：如果尝试从 ISR 调用。

### 返回值

无

### 注意/警告

无

## EXAMPLE

```
void TaskX( void *p_arg )
{
    OS_ERR  err;

    (void)p_arg;
    while (DEF_ON) {
        ;
        OSStatReset(&err);
        /* Check "err" */
        ;
    }
}
```

## A-55 OSStatTaskCPUUsageInit()

```
void OSStatTaskCPUUsageInit (void)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_stat.c | 仅启动代码 | OS_CFG_TASK_START_EN |

OSStatTaskCPUUsageInit() 确定在没有其他任务执行时，32 位计数器可以达到的最大值。当应用程序中仅创建一个任务且多任务已启动时，必须调用此函数。此函数必须从应用程序创建的第一个且唯一的任务中调用。

### 参数

- p_err 是指向用于保存错误代码的变量的指针：
- OS_ERR_NONE 始终返回此值。

### 返回值

无

### 注意/警告

无

## EXAMPLE

```
void FirstAndOnlyTask (void *p_arg)
{
    :

    #if OS_CFG_TASK_STAT_EN > 0
        OSStatTaskCPUUsageInit();    /* Compute CPU capacity with no task running */
    #endif
    OSTaskCreate();
    OSTaskCreate();    /* Create the other tasks    */
    ;
    while (DEF_ON) {
        ;
    }
}
```

## A-56 OSStatTaskHook()

```
void OSStatTaskHook ( void );
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_cpu_c.c | OSStatTask() | 始终启用 |

OSStatTaskHook() 是由 µC/OS-III 的统计任务 OSStatTask() 调用的函数。OSStatTaskHook() 通常由所使用处理器的移植实现者实现。此钩子允许移植为所使用的处理器执行额外的统计。

### 参数

无

### 返回值

无

### 注意/警告

无

### 示例

以下代码调用应用程序特定的钩子，应用程序程序员可以定义该钩子。为此，用户可以简单地将 OS_AppStatTaskHookPtr 的值设置为指向所需钩子函数（请参阅 OS_APP_HOOKS.C 中的 App_OS_SetAllHooks()）。

在以下示例中，如果 OS_AppStatTaskHookPtr 指针设置为该函数，OSStatTaskHook() 将调用 App_OS_StatTaskHook()。

```
void App_OS_StatTaskHook (void)                                        /* OS_APP_BOOKS.C */
{
/* Your code goes here! */
}
```

```
void App_OS_SetAllHooks (void)                                         /* OS_APP_BOOKS.C */
{
CPU_SR_ALLOC();

CPU_CRITICAL_ENTER();
OS_AppStatTaskHookPtr = App_OS_StatTaskHook;
CPU_CRITICAL_EXIT();
}
```

```
void OSStatTaskHook (void)                                             /* OS_CPU_C.C */
{
#if OS_CFG_APP_HOOKS_EN > 0u
if (OS_AppStatTaskHookPtr != (OS_APP_HOOK_VOID)0) { /* Call application hook */
(*OS_AppStatTaskHookPtr)();
}
#endif
}
```

## A-57 OSTaskChangePrio()

```
void OSTaskChangePrio (OS_TCB *p_tcb,
                       OS_PRIO prio_new,
                       OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| OS_TASK.C | 仅任务 | OS_CFG_TASK_CHANGE_PRIO_EN |

创建任务时（请参阅 OSTaskCreate()），您也会指定所创建任务的优先级。在大多数情况下，无需在运行时更改任务的优先级。但是，有时这样做很有用，而 OSTaskChangePrio() 允许此操作。

如果任务准备运行，OSTaskChangePrio() 只需更改任务在 µC/OS-III 就绪列表中的位置。如果任务正在等待事件，OSTaskChangePrio() 将更改任务在相应对象的挂起列表中的位置，以便挂起列表仍按优先级排序。

由于 µC/OS-III 支持同一优先级的多个任务，因此任务可以具有的优先级没有限制，但优先级零（0）由 µC/OS-III 保留，优先级 OS_PRIO_MAX-1 由空闲任务使用。

请注意，任务优先级不能从 ISR 中更改。

### 参数

- p_tcb 是指向正在更改其优先级的任务的 OS_TCB 的指针。如果传递 NULL 指针，则更改当前任务的优先级。

- prio_new 是新任务的优先级。此值绝不能设置为 OS_CFG_PRIO_MAX-1 或更高，且您不得使用优先级 0，因为它们为 µC/OS-III 保留。

- p_err 是指向将接收错误代码的变量的指针：

- OS_ERR_NONE 如果任务的优先级已更改。
- OS_ERR_TASK_CHANGE_PRIO_ISR 如果尝试从 ISR 更改任务的优先级。





## OS_ERR_PRIO_INVALID

如果指定任务的优先级无效。通过指定大于或等于 OS_PRIO_MAX-1，或 0 的优先级。

## 返回值

无

## 注意/警告

无

## 示例

```
OS_TCB MyTaskTCB;

void TaskX (void *p_arg)
{
    OS_ERR err;

    while (DEF_ON) {
        ;
        OSTaskChangePrio(MyTaskTCB,
                        10,        /* Change the priority of "MyTask" to 10 */
                        &err);
        /* Check "err" */
        ;
    }
}
```

## A-58 OSTaskCreate()

```
void OSTaskCreate (OS_TCB *p_tcb,
 CPU_CHAR *p_name,
 OS_TASK_PTR p_task,
 void *p_arg,
 OS_PRIO prio,
 CPU_STK *p_stk_base,
 CPU_STK_SIZE stk_limit,
 CPU_STK_SIZE stk_size,
 OS_MSG_QTY q_size,
 OS_TICK time_quanta,
 void *p_ext,
 OS_OPT opt,
 OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用者 |
| :--- | :--- | :--- |
| OS_TASK.C | 任务或启动代码 | N/A |

必须创建任务，µC/OS-III 才能将其识别为任务。通过调用 `OSTaskCreate()` 并提供参数来创建任务，以指定 µC/OS-III 如何管理该任务。任务始终以就绪运行状态创建。

任务可以在多任务开始之前（即在调用 `OSStart()` 之前）创建，也可以由正在运行的任务创建。任务不能由 ISR 创建。任务必须编写为无限循环，或者在完成后自行删除。如果任务代码意外返回，µC/OS-III 将通过调用 `OSTaskDel((OS_TCB *)0, &err)` 终止该任务。在 Micrium，我们喜欢使用“while (`DEF_ON`)”来实现无限循环，因为按照惯例，当我们不知道循环会执行多少次时，我们会使用“while”循环。无限循环就是这种情况。当我们知道循环会执行多少次时，我们使用 `for` 循环。

## 作为无限循环的任务：

```
void myTask (void *p_arg)
{
    /* Local variables                                */
    /* Do something with 'p_arg'                      */
    /* Task initialization                            */
    while (DEF_ON) {             /* Task body, an infinite loop.   */
        :
        /* Must call one of the following services:   */
        /*   OSFlagPend()                             */
        /*   OSMutexPend()                            */
        /*   OSQPend()                                */
        /*   OSSemPend()                              */
        /*   OSTaskDel()                              */
        /*   OSTimeDly()                              */
        /*   OSTimeDlyHMSM()                          */
        /*   OSTaskSuspend()                          */
        /*   OSTaskSemPend()                          */
        /*   OSTaskSuspend()   (Suspend self)         */
        /*   OSTaskDel()      (Delete self)           */
        :
    }
}
```

## 运行至完成的任务：

```
void myTask (void *p_arg)
{
    OS_ERR  err;
    /* Local variables                                */
    /* Do something with 'p_arg'                      */
    /* Task initialization                            */
    /* Task body (do work)                            */
    OSTaskDel((OS_TCB *)0, &err);
    /* Check "err"                                    */
}
```

## 参数

**p_tcb** 是指向要使用的任务 OS_TCB 的指针。假设任务的 TCB 存储将由用户代码分配。按如下方式声明“全局”变量，并将此变量的指针传递给 OSTaskCreate()：

OS_TCB MyTaskTCB;

**p_name** 是指向 ASCII 字符串（以 NUL 结尾）的指针，用于为任务分配名称。该名称可以由调试器或 µC/Probe 显示。

**p_task** 是指向任务（即函数名）的指针。

**p_arg** 是指向可选数据区的指针，用于在创建任务时向任务传递参数。当 µC/OS-III 第一次运行任务时，任务会认为它被调用，并传递了参数 p_arg。例如，创建一个处理异步串行端口的通用任务。p_arg 可用于传递任务将管理的串行端口信息：端口地址、波特率、位数、奇偶校验等。p_arg 是下面所示任务接收的参数。

```
void MyTask (void *p_arg)
{
    while (DEF_ON) {
        Task code;
    }
}
```

**prio** 是任务优先级。数字越低，任务的优先级（即重要性）越高。如果 OS_CFG_ISR_POST_DEFERRED_EN 设置为 1，用户不得使用优先级 0。

任务优先级的数字也必须低于 OS_CFG_PRIO_MAX。优先级 0、1、OS_CFG_PRIO_MAX-2 和 OS_CFG_PRIO_MAX-1 是保留的。换句话说，任务的优先级应在 2 到 OS_CFG_PRIO_MAX-3 之间（含）。

p_stk_base 是指向任务堆栈基地址的指针。任务堆栈用于存储局部变量、函数参数、返回地址，以及中断期间可能的 CPU 寄存器。

![](img/ef2060a572efd7e3a5e73acf821080ba_506_0.png)

任务堆栈必须按如下方式声明：

```
CPU_STK MyTaskStk[xxx];
```

然后用户将把 p_stk_base 传递为该数组第一个元素的地址，即 &MyTaskStk[0]。“xxx”表示堆栈的大小。

此堆栈的大小由任务的要求和预期的中断嵌套决定（除非处理器有专门用于中断的单独堆栈）。确定堆栈大小需要知道任务本身及所有嵌套函数的局部变量存储需要多少字节，以及中断的要求（考虑嵌套）。

请注意，可以从堆中为任务分配堆栈空间，但在这种情况下，永远不要删除任务并释放堆栈空间，因为这可能导致堆碎片化，这在嵌入式系统中是不可取的。

**stk_limit** 用于在任务堆栈中定位一个水位限制，该限制可用于监控并确保堆栈不会溢出。

如果处理器没有硬件堆栈溢出检测，或者移植开发者未在软件中实现此功能，则此值可用于其他目的。例如，某些处理器有两个堆栈，一个硬件堆栈和一个软件堆栈。硬件堆栈通常跟踪函数调用嵌套，而软件堆栈用于传递函数参数。**stk_limit** 可用于设置硬件堆栈的大小，如下所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_508_0.png)

**stk_size** 指定任务堆栈的大小（以元素数量为单位）。如果 CPU_STK 设置为 CPU_INT08U（参见 OS_TYPE.H），则 stk_size 对应堆栈上可用的字节数。如果 CPU_STK 设置为 CPU_INT16U，则 stk_size 包含堆栈上可用的 16 位条目数。最后，如果 CPU_STK 设置为 CPU_INT32U，则 stk_size 包含堆栈上可用的 32 位条目数。

**q_size** µC/OS-III 任务包含一个可选的内部消息队列（如果 OS_TASK_Q_EN > 0）。此参数指定任务可以通过此消息队列接收的最大消息数。用户可以通过将参数设置为 0 来指定任务无法接收消息。

**time_quanta** 启用轮转调度时的时间片长度（以时钟滴答数为单位）。如果指定 0，则将使用默认时间片，即滴答速率除以 10。

**p_ext**
是指向用户提供的内存位置（通常是数据结构）的指针，用作 TCB 扩展。例如，用户内存可以在上下文切换期间保存浮点寄存器的内容。

**opt**
包含任务特定选项。每个选项由一位组成。当位被设置时，选中该选项。µC/OS-III 的当前版本支持以下选项：

- **OS_OPT_TASK_NONE** 指定没有选项。
- **OS_OPT_TASK_STK_CHK** 指定是否允许对任务进行堆栈检查。
- **OS_OPT_TASK_STK_CLR** 指定是否需要清除堆栈。
- **OS_OPT_TASK_SAVE_FP** 指定是否保存浮点寄存器。仅当处理器具有浮点硬件且处理器特定代码保存浮点寄存器时，此选项才有效。

**p_err**
是指向将接收错误代码的变量的指针：

- **OS_ERR_NONE** 如果函数成功。
- **OS_ERR_NAME** 如果 `p_name` 是 NULL 指针。
- **OS_ERR_PRIO_INVALID** 如果 prio 高于允许的最大值（即，> `OS_PRIO_MAX-1`）。另外，如果用户将 `OS_CFG_ISR_POST_DEFERRED_EN` 设置为 1 并尝试使用优先级 0。
- **OS_ERR_STK_INVALID** 如果为 `p_stk_base` 指定 NULL 指针。
- **OS_ERR_STK_SIZE_INVALID** 如果指定的堆栈大小小于 `OS_CFG_STK_SIZE_MIN` 当前指定的值（参见 `OS_CFG.H`）。
- **OS_ERR_TASK_CREATE_ISR** 如果尝试从 ISR 创建任务。
- **OS_ERR_TASK_INVALID** 如果为 `p_task` 指定 NULL 指针。
- **OS_ERR_TCB_INVALID** 如果为 `p_tcb` 指定 NULL 指针。

## 返回值

无





## NOTES/WARNINGS

- 堆栈必须使用 CPU_STK 类型声明。
- 任务必须始终调用 µC/OS-III 提供的某项服务，以等待时间到期、挂起任务或等待对象（等待消息队列、事件标志、互斥量、信号量、信号或直接发送到任务的消息）。这样可以让其他任务获得 CPU 控制权。
- 不要使用任务优先级 0、1、OS_PRIO_MAX-2 和 OS_PRIO_MAX-1，因为它们被 µC/OS-III 保留使用。

## EXAMPLE

OSTaskCreate() 可以从 main()（在 C 中）或先前创建的任务中调用。

```c
OS_TCB  MyTaskTCB;                                /* (1) Storage for task's TCB   */
CPU_STK MyTaskStk[200];

void  MyTask (void *p_arg)                        /* (3) The address of the task is its name   */
{
    while (DEF_ON) {                              /* Wait for an event   */
        /* My task body   */
    }
}

void  SomeCode (void)
{
    OS_ERR  err;
    ;
    OSTaskCreate((OS_TCB     *)&MyTaskTCB,        /* (1) Address of TCB assigned to the task   */
                 (CPU_CHAR   *)"My Task",         /* (2) Name you want to give the task        */
                 (OS_TASK_PTR )MyTask,            /* (3) Address of the task itself            */
                 (void      *)0,                  /* (4) "p_arg" is not used                   */
                 (OS_PRIO     )12,                /* (5) Priority you want to assign to the task   */
                 (CPU_STK    *)&MyTaskStk[0],     /* (6) Base address of task's stack          */
                 (CPU_STK_SIZE)10,                /* (7) Watermark limit for stack growth      */
                 (CPU_STK_SIZE)200,               /* (8) Stack size in number of CPU_STK elements  */
                 (OS_MSG_QTY  )5,                 /* (9) Size of task message queue            */
                 (OS_TICK     )10,                /* (10) Time quanta (in number of ticks)     */
                 (void      *)0,                  /* (11) Extension pointer is not used        */
                 (OS_OPT      )(OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR), /* (12) Options    */
                 (OS_ERR     *)&err);             /* (13) Error code                           */
    ;
    /* Check "err"   */
    ;
}
```

- (1) 要创建任务，需为 TCB 分配存储空间，并将指向该 TCB 的指针传递给 OSTaskCreate()。

- (2) 通过传递指向 ASCII 字符串的指针为任务分配 ASCII 名称。ASCII 字符串可以分配在代码空间（即 ROM）或数据空间（即 RAM）。无论哪种情况，都假设代码可以访问该内存。

- (3) 将任务的地址传递给 OSTaskCreate()。在 C 语言中，函数的地址即函数名。

- (4) 要向 MyTask() 提供附加数据，只需传递指向该数据的指针。在此示例中，MyTask() 不需要此类数据，因此传递了一个 NULL 指针。

- (5) 用户必须为任务分配优先级。优先级指定了该任务相对于其他任务的重要性。较低的优先级值表示较高的优先级。优先级 0 是保留给内部任务的最高优先级，可指定的优先级最高可达 OS_PRIO_MAX-2（参见 OS_CFG.H）。请注意，OS_PRIO_MAX-1 也保留给内部任务（即空闲任务）。

- (6) 下一个参数指定任务堆栈的“基地址”。在此示例中，它只是数组 MyTaskStk[] 的基地址。请注意，也可以直接指定数组名。我更喜欢通过编写 &MyTaskStk[0] 来明确表达。

- (7) 设置堆栈增长的水位线限制。如果处理器移植未使用此字段，则将此值设置为 0。

- (8) µC/OS-III 还需要知道任务的堆栈大小。这样 µC/OS-III 就可以在运行时执行堆栈检查。

- (9) µC/OS-III 允许任务或 ISR 直接向任务发送消息。此参数指定该任务可以接收多少条此类消息。

- (10) 此参数指定该任务在 µC/OS-III 强制 CPU 离开该任务并运行同优先级的下一个任务（如果有多个同优先级任务就绪）之前，在 CPU 上运行的时间（以滴答数计）。

- (11) µC/OS-III 允许用户通过传递指向可能包含任务附加信息的内存位置的指针来“扩展” TCB 的功能。例如，可能存在支持浮点运算的 CPU，用户在上下文切换期间可能需要保存浮点寄存器。此指针可以指向这些寄存器的存储区域。

- (12) 创建任务时，必须指定选项。具体来说，这些选项包括：任务创建时是否清空任务堆栈（即填充 0x00）（`OS_OPT_TASK_STK_CLR`）、是否允许 µC/OS-III 检查堆栈使用情况（`OS_OPT_TASK_STK_CHK`）、CPU 是否支持浮点运算，以及任务是否会使用浮点寄存器并因此需要在上下文切换期间保存和恢复它们（`OS_OPT_TASK_SAVE_FP`）。选项是可叠加的。

- (13) µC/OS-III 的大多数服务都会返回一个指示调用结果的错误代码。错误代码始终作为指向 `OS_ERR` 类型变量的指针返回。用户必须在调用 `OSTaskCreate()` 之前为此变量分配存储空间。顺便说一句，指向错误变量的指针始终是最后一个参数，这使其易于记忆。

- (14) 强烈建议用户在调用 µC/OS-III 函数时始终检查错误代码。如果调用成功，错误代码始终为 `OS_ERR_NONE`。如果调用不成功，返回的代码将指示失败原因（参见 OS.H 中的 `OS_ERR_???`）。

## A-59 OSTaskCreateHook()

```c
void OSTaskCreateHook (OS_TCB *p_tcb)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_cpu_c.c | 仅 OSTaskCreate() | N/A |

此函数由 OSTaskCreate() 在将任务添加到就绪列表之前调用。调用 OSTaskCreateHook() 时，假设所有 OS_TCB 字段均已初始化。OSTaskCreateHook() 在初始化 OS_TCB 字段并为任务设置堆栈帧后调用，在任务被放入就绪列表之前。

OSTaskCreateHook() 是 CPU 移植代码的一部分，此函数*不得*由应用程序代码调用。OSTaskCreateHook() 实际上由 µC/OS-III 移植开发者使用。

使用此钩子来初始化和存储浮点寄存器、MMU 寄存器或任何可与任务关联的其他内容的内容。通常，将此附加信息存储在应用程序分配的内存中。

### ARGUMENTS

- p_tcb 是指向正在创建的任务的 TCB 的指针。请注意，OS_TCB 已由 OSTaskCreate() 验证，并在调用 OSTaskCreateHook() 时保证不是 NULL 指针。

### RETURNED VALUE

无

### NOTES/WARNINGS

不要从应用程序调用此函数。

## EXAMPLE

下面的代码调用了应用程序程序员可以定义的应用程序特定钩子。用户可以简单地将 `OS_AppTaskCreateHookPtr` 的值设置为指向所需的钩子函数，如示例所示。`OSTaskCreate()` 调用 `OSTaskCreateHook()`，后者又通过 `OS_AppTaskCreateHookPtr` 调用 `App_OS_TaskCreateHook()`。可以看出，调用时，应用程序钩子会收到新创建任务的 OS_TCB 地址。

```c
void App_OS_TaskCreateHook (OS_TCB *p_tcb)    /* OS_APP_HOOKS.C    */
{
    /* Your code goes here! */
}

void App_OS_SetAllHooks (void)            /* OS_APP_HOOKS    */
{
    CPU_SR_ALLOC();

    CPU_CRITICAL_ENTER();
    :
    OS_AppTaskCreateHookPtr = App_OS_TaskCreateHook;
    ;
    CPU_CRITICAL_EXIT();
}

void  OSTaskCreateHook (OS_TCB *p_tcb)    /* OS_CPU_C.C    */
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppTaskCreateHookPtr != (OS_APP_HOOK_TCB)0) {    /* Call application hook */
        (*OS_AppTaskCreateHookPtr)(p_tcb);
    }
#endif
}





## A-60 OSTaskDel()

```c
void OSTaskDel (OS_TCB *p_tcb,
OS_ERR *p_err)
```

| 文件 | 调用者 | 代码启用条件 |
|---|---|---|
| OS_TASK.C | 仅任务 | OS_CFG_TASK_DEL_EN |

当任务不再需要时，可以将其删除。删除任务并不意味着代码被移除，而是该任务代码不再由 µC/OS-III 管理。OSTaskDel() 可用于创建仅运行一次的任务。在这种情况下，任务不得返回，而应调用 OSTaskDel((OS_TCB *)0, &err)，指示 µC/OS-III 删除当前运行的任务。

任务也可以通过向 OSTaskDel() 指定要删除的任务的 OS_TCB 地址来删除另一个任务。

一旦任务被删除，其 OS_TCB 和栈可被重用以创建另一个任务。这假设新任务的栈需求已由被删除任务的栈大小满足。

尽管 µC/OS-III 允许用户在运行时删除任务，但建议避免此类操作。为什么？因为任务可以“拥有”与其他任务共享的资源。在未先释放资源的情况下删除拥有资源的任务，可能导致奇怪的行为和可能的死锁。

### ARGUMENTS

- **p_tcb**: 是指向要删除的任务的 TCB 的指针，或者是调用任务删除自身的 NULL 指针。如果删除调用任务，将调用调度器，以便执行下一个最高优先级任务。

- **p_err**: 是指向将接收错误代码的变量的指针：
  - OS_ERR_NONE 如果所需任务已被删除（除非任务删除了自身，在这种情况下没有错误可返回）。
  - OS_ERR_TASK_DEL_IDLE 如果尝试删除空闲任务。

### RETURNED VALUE

无

### NOTES/WARNINGS

- OSTaskDel() 验证用户未尝试删除 µC/OS-III 空闲任务和 ISR 处理程序任务。
- 删除拥有资源的任务时要小心。

### EXAMPLE

```c
OS_TCB MyTaskTCB;

void TaskX (void *p_arg)
{
    OS_ERR err;

    while (DEF_ON) {
        ;
        OSTaskDel(&MyTaskTCB,
                 &err);
        /* Check "err" */
        ;
    }
}
```

## A-61 OSTaskDelHook()

```c
void OSTaskDelHook (OS_TCB *p_tcb);
```

| 文件 | 调用者 | 代码启用条件 |
| :--- | :--- | :--- |
| os_cpu_c.c | 仅 OSTaskDel() | 不适用 |

此函数由 OSTaskDel() 在任务从就绪列表或任何挂起列表中移除后调用。

使用此钩子释放分配给任务的存储。

OSTaskDelHook() 是 CPU 移植代码的一部分，此函数不得由应用程序代码调用。OSTaskDelHook() 实际上由 µC/OS-III 移植开发人员使用。

### ARGUMENTS

p_tcb 是指向正在创建的任务的 TCB 的指针。请注意，OS_TCB 已由 OSTaskDel() 验证，并且在调用 OSTaskDelHook() 时保证不是 NULL 指针。

### RETURNED VALUE

无

### NOTES/WARNINGS

不要从应用程序调用此函数。

### EXAMPLE

下面的代码调用应用程序程序员可以定义的应用程序特定钩子。用户只需将 OS_AppTaskDelHookPtr 的值设置为指向所需钩子函数。OSTaskDel() 调用 OSTaskDelHook()，进而通过 OS_AppTaskDelHookPtr 调用 App_OS_TaskDelHook()。可以看出，调用时，应用程序钩子会传递要删除的任务的 OS_TCB 地址。

```c
void App_OS_TaskDelHook (OS_TCB *p_tcb)                                      /* OS_APP_HOOKS.C */
/* Your code goes here! */
}

void App_OS_SetAllHooks (void)                                               /* OS_APP_HOOKS.C */
{
CPU_SR_ALLOC();

CPU_CRITICAL_ENTER();
OS_AppTaskDelHookPtr = App_OS_TaskDelHook;
CPU_CRITICAL_EXIT();
}

void OSTaskDelHook (OS_TCB *p_tcb)                                           /* OS_CPU_C.C */
{
#if OS_CFG_APP_HOOKS_EN > 0u
if (OS_AppTaskDelHookPtr != (OS_APP_HOOK_TCB)0) {             /* Call application hook */
    (*OS_AppTaskDelHookPtr)(p_tcb);
}
#endif
}
```

## A-62 OSTaskQPend()

```c
void *OSTaskQPend( OS_TICK        timeout,
                   OS_OPT         opt,
                   OS_MSG_SIZE   *p_msg_size,
                   CPU_TS        *p_ts,
                   OS_ERR        *p_err)
```

| 文件 | 调用者 | 代码启用条件 |
| :--- | :--- | :--- |
| os_task.c | 仅任务 | OS_CFG_TASK_Q_EN 和 OS_CFG_MSG_EN |

OSTaskQPend() 允许任务直接从 ISR 或另一个任务接收消息，而无需经过中间消息队列。事实上，如果配置常量 OS_TASK_Q_EN 设置为 1，每个任务都有一个内置消息队列。接收到的消息是指针大小的变量，其用途特定于应用程序。如果在调用 OSTaskQPend() 时消息队列中已存在至少一条消息，则检索该消息并将其返回给调用者。

如果任务的消息队列中没有消息，并且 opt 参数指定了 OS_OPT_PEND_BLOCKING，则 OSTaskQPend() 挂起当前任务（假设调度器未锁定），直到收到消息或用户指定的超时过期。使用 OSTaskSuspend() 挂起的挂起任务可以接收消息。但是，该任务将保持挂起状态，直到通过调用 OSTaskResume() 恢复。

如果任务的消息队列中没有消息，并且 opt 参数指定了 OS_OPT_PEND_NON_BLOCKING，则 OSTaskQPend() 返回适当的错误代码给调用者并返回 NULL 指针。

### ARGUMENTS

timeout 允许任务在指定的时钟滴答数内未从任务或 ISR 收到消息时恢复执行。超时值为 0 表示任务希望永久等待消息。超时值与时钟滴答不同步。超时计数将在下一个时钟滴答开始递减，这可能会立即发生。

**opt** 确定用户是否希望在任务队列中没有可用消息时阻塞。此参数必须设置为以下之一：
- OS_OPT_PEND_BLOCKING，或
- OS_OPT_PEND_NON_BLOCKING

请注意，当指定 OS_OPT_PEND_NON_BLOCKING 时，timeout 参数应设置为 0，因为使用此选项时超时值无关紧要。

**p_msg_size** 是指向将接收消息大小的变量的指针。

**p_ts** 是指向指示任务队列被发布或挂起中止的时间戳的指针。如果传递 NULL 指针（即 (CPU_TS *)0），则不会返回时间戳。换句话说，传递 NULL 指针是有效的，并表示不需要时间戳。

当任务必须知道任务消息队列何时被发布，或任务消息队列发布后任务花了多长时间恢复时，时间戳很有用。在后一种情况下，调用 OS_TS_GET() 并计算时间戳当前值与 *p_ts 之间的差值。换句话说：

```c
delta = OS_TS_GET() - *p_ts;
```

**p_err** 是指向用于保存错误代码的变量的指针。
- **OS_ERR_NONE** 如果收到消息。
- **OS_ERR_PEND_ABORT** 如果挂起被中止，因为另一个任务调用了 OSTaskQPendAbort()。
- **OS_ERR_PEND_ISR** 如果从 ISR 调用此函数。
- **OS_ERR_PEND_WOULD_BLOCK** 如果调用此函数时 opt 参数设置为 OS_OPT_PEND_NON_BLOCKING 且任务消息队列中没有消息。
- **OS_ERR_SCHED_LOCKED** 如果在调度器锁定且用户希望阻塞时调用此函数。
- **OS_ERR_TIMEOUT** 如果在指定超时内未收到消息。

### RETURNED VALUE

如果没有错误则返回消息，出错时返回 NULL 指针。检查错误代码，因为有可能发送 NULL 指针消息。换句话说，NULL 指针并不意味着发生了错误。必须检查 *p_err 以确定错误原因。

### NOTES/WARNINGS

不要从 ISR 调用 OSTaskQPend()。

### EXAMPLE

```c
void CommTask (void *p_arg)
{
    OS_ERR  err;
    void   *p_msg;
    OS_MSG_SIZE  msg_size;
    CPU_TS     ts;

    (void)p_arg;

    while (DEF_ON) {
        :
        :
        p_msg = OSTaskQPend(100,
                           OS_OPT_PEND_BLOCKING,
                           &msg_size,
                           &ts,
                           &err);
        /* Check "err" */
        :
        :
    }
}
```




## A-63 OS_TaskQPendAbort()

```
CPU_BOOLEAN  OS_TaskQPendAbort (OS_TCB  *p_tcb,
                                   OS_OPT   opt,
                                   OS_ERR  *p_err)
```

| 文件 | 调用自 | 代码启用条件 |
| :--- | :--- | :--- |
| os_q.c | 仅任务 | OS_CFG_TASK_Q_PEND_ABORT_EN 和 OS_CFG_TASK_Q_PEND_ABORT_EN |

OS_TaskQPendAbort() 中止并就绪当前正在等待其内置消息队列的任务。此函数应用于中止任务消息队列上的故障等待，而不应通过 OS_TaskQPost() 正常发送信号到消息队列。

### 参数

- p_tcb 是指向需要中止挂起的任务的指针。请注意，传递 NULL 指针或调用任务 TCB 的地址没有意义，因为按定义，调用任务不能处于挂起状态。

- opt 为此函数提供选项。

  - OS_OPT_POST_NONE
    未指定选项。

  - OS_OPT_POST_NO_SCHED
    指定即使中止了更高优先级任务的挂起，也不应调用调度程序。调度需要从另一个函数中进行。
    如果调用 OS_TaskQPendAbort() 的任务将执行更多挂起中止，完成后将重新调度，并且多个挂起中止应同时生效，请使用此选项。

- p_err 是指向保存错误代码的变量的指针：

  - OS_ERR_NONE
    任务已由另一个任务就绪，并已被告知中止的等待。

  - OS_ERR_PEND_ABORT_ISR
    如果从 ISR 中调用

  - OS_ERR_PEND_ABORT_NONE 如果任务未在其消息队列上挂起。

  - OS_ERR_PEND_ABORT_SELF 如果 p_tcb 为 NULL 指针。用户正在尝试中止调用任务的挂起，这没有意义，因为按定义，调用者不处于挂起状态。

### 返回值

OS_TaskQPendAbort() 如果任务由此函数变为可运行，则返回 DEF_TRUE。DEF_FALSE 表示任务未挂起，或发生了错误。

### 注意/警告

无

### 示例

```
OS_TCB CommRxTaskTCB;

void CommTask (void *p_arg)
{
    OS_ERR  err;
    CPU_BOOLEAN aborted;


    (void) p_arg;
    while (DEF_ON) {
        :
        aborted =  OS_TaskQPendAbort(&CommRxTaskTCB,
                                   OS_OPT_POST_NONE,
                                   &err);

        /* Check "err" */
        :
    }
}
```

## A-64 OSTaskQPost()

```
void OSTaskQPost (OS_TCB *p_tcb,
                 void *p_void,
                 OS_MSG_SIZE msg_size,
                 OS_OPT opt,
                 OS_ERR *p_err)
```

| 文件 | 调用自 | 代码启用条件 |
| :--- | :--- | :--- |
| os_q.c | 任务或 ISR | OS_CFG_TASK_Q_EN 和 OS_CFG_MSG_EN |

OSTaskQPost() 通过任务的本地消息队列向任务发送消息。消息是一个指针大小的变量，其用途特定于应用程序。如果任务的消息队列已满，则向调用者返回错误代码。在这种情况下，OSTaskQPost() 立即返回到其调用者，并且消息不会被放入消息队列。

如果接收消息的任务正在等待消息到达，它将变为可运行。如果接收任务的优先级高于发送消息的任务，则高优先级任务恢复运行，发送消息的任务被挂起；即，发生上下文切换。消息可以按先进先出 (FIFO) 或后进先出 (LIFO) 方式发布，具体取决于 opt 参数中指定的值。在任一情况下，除非 opt 设置为 OS_OPT_POST_NO_SCHED，否则会进行调度。

### 参数

- p_tcb 是指向任务 TCB 的指针。请注意，可以通过指定 NULL 指针或其 TCB 的地址，向调用任务（即自身）发布消息。

- p_void 是发送到任务的实际消息。p_void 是一个指针大小的变量，其含义特定于应用程序。

- msg_size 指定发布消息的大小（以字节数计）。

- opt 决定执行的 POST 类型。当然，同时发布 LIFO 和 FIFO 没有意义，因此这些选项是互斥的：

- OS_OPT_POST_FIFO 向任务发布消息，如果任务未在等待消息，则将其放在队列末尾。

- OS_OPT_POST_LIFO 向任务发布消息，如果任务未在等待消息，则将其放在队列前面。

- OS_OPT_POST_NO_SCHED 发布后不调用调度程序，因此调用者恢复运行。如果调用 OSTaskQPost() 的任务（或 ISR）将执行更多发布操作，用户不希望在全部完成前重新调度，并且多个发布操作应同时生效，请使用此选项。p_err 是指向将包含此函数返回的错误代码的变量的指针。

  - OS_ERR_NONE 如果调用成功且消息已发布到任务的消息队列。

  - OS_ERR_MSG_POOL_EMPTY 如果用于保存正在发布的消息的 OS_MSG 用完。

  - OS_ERR_Q_MAX 如果任务的消息队列已满且无法接受更多消息。

### 返回值

无

### 注意/警告

无

### 示例

```
OS_TCB    CommRxTaskTCB;
CPU_INT08U CommRxStk[100];

void  CommRxTask (void *p_arg)
{
    OS_ERR  err;

    (void) p_arg;
    while (DEF_ON) {
        OSTaskQPend(&CommRxTaskTCB,
                     (void *)&CommRxBuf[0],
                     sizeof(CommRxBuf),
                     OS_OPT_PEND_FLAG_CLR,
                     0,
                     &err);
        /* Check "err" */
    }
}
```

## A-65 OSTaskRegGet()

```
OS_REG  OSTaskRegGet (OS_TCB  *p_tcb,
                      OS_REG_ID id,
                      OS_ERR   *p_err)
```

| 文件 | 调用自 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_TASK.C | 仅任务 | OS_CFG_TASK_REG_TBL_SIZE > 0 |

µC/OS-III 允许用户在任务寄存器中存储特定于任务的值。任务寄存器不同于 CPU 寄存器，用于保存软件组件中常见的“errno”等信息。任务寄存器还可以存储与任务相关的数据，以便在运行时与任务关联，例如 I/O 寄存器设置、配置值等。一个任务最多可以拥有 OS_CFG_TASK_REG_TBL_SIZE 个寄存器，所有寄存器的数据类型均为 OS_REG。但是，OS_REG 可在编译时声明（参见 OS_TYPE.h）为几乎任何类型（8 位、16 位、32 位、64 位有符号或无符号整数，或浮点数）。

如下所示，通过调用 OSTaskRegSet() 更改任务寄存器，并通过调用 OSTaskRegGet() 读取任务寄存器。所需的任务寄存器作为参数指定给这些函数，其值可介于 0 和 OS_CFG_TASK_REG_TBL_SIZE-1 之间。

![](img/ef2060a572efd7e3a5e73acf821080ba_528_0.png)

### 参数

- **p_tcb** 是指向用户正在从中接收任务寄存器值的任务的 TCB 的指针。NULL 指针表示用户想要调用任务的任务寄存器值。

- **id** 是任务寄存器的标识符，有效值范围为 0 到 OS_CFG_TASK_REG_TBL_SIZE-1。

- **p_err** 是指向将包含此函数返回的错误代码的变量的指针。

  - **OS_ERR_NONE** 如果调用成功且函数返回了所需任务寄存器的值。

  - **OS_ERR_REG_ID_INVALID** 如果未指定有效的任务寄存器标识符。

### 返回值

任务寄存器的当前值。

### 注意/警告

无

### 示例

```
OS_TCB MyTaskTCB;

void TaskX (void *p_arg)
{
    OS_ERR err;
    OS_REG reg;

    while (DEF_ON) {
        ;
        reg = OSTaskRegGet(&MyTaskTCB,
                        &err);
        /* Check "err" */
    }
}
```

## A-66 OSTaskRegSet()

```
void  OSTaskRegSet (OS_TCB   *p_tcb,
                    OS_REG_ID  id,
                    OS_REG     value,
                    OS_ERR    *p_err)
```

| 文件 | 调用自 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_TASK.C | 仅任务 | OS_CFG_TASK_REG_TBL_SIZE > 0 |

µC/OS-III 允许用户在任务寄存器中存储特定于任务的值。任务寄存器不同于 CPU 寄存器，用于保存软件组件中常见的“errno”等信息。任务寄存器还可以存储与任务相关的数据，以便在运行时与任务关联，例如 I/O 寄存器设置、配置值等。一个任务最多可以拥有 OS_CFG_TASK_REG_TBL_SIZE 个寄存器，所有寄存器的数据类型均为 OS_REG。但是，OS_REG 可在编译时声明为几乎任何类型（8 位、16 位、32 位、64 位有符号或无符号整数，或浮点数）。

如下所示，通过调用 OSTaskRegSet() 更改任务寄存器，并通过调用 OSTaskRegGet() 读取任务寄存器。所需的任务寄存器作为参数指定给这些函数，其值可介于 0 和 OS_CFG_TASK_REG_TBL_SIZE-1 之间。

![](img/ef2060a572efd7e3a5e73acf821080ba_531_0.png)




## 参数

- **p_tcb** 是您要设置的任务的 TCB 的指针。`NULL` 指针表示用户希望设置调用任务的任务寄存器的值。

- **id** 是任务寄存器的标识符，有效值范围为 0 到 `OS_CFG_TASK_REG_TBL_SIZE-1`。

- **value** 是由 `id` 指定的任务寄存器的新值。

- **p_err** 是指向将包含此函数返回的错误代码的变量的指针。

- **OS_ERR_NONE** 如果调用成功，且函数设置了所需任务寄存器的值。

- **OS_ERR_REG_ID_INVALID** 如果未指定有效的任务寄存器标识符。

## 示例

```
OS_TCB  MyTaskTCB;

void  TaskX (void *p_arg)
{
    OS_ERR  err;

    while (DEF_ON) {
        ;
        reg =  OSTaskRegGet(MyTaskTCB,
                            5,
                            23,
                            &err);
        /* Check "err"  */
    }
}
```

## A-67 OSTaskReturnHook()

```
void OSTaskReturnHook (void);
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_cpu_c.c | 仅 OS_TaskReturn() | N/A |

此函数由 OS_TaskReturn() 调用。如果用户意外从任务代码返回，则会调用 OS_TaskReturn()。换句话说，任务应实现为无限循环且永不返回，或者任务必须调用 OSTaskDel((OS_TCB *)0, &err) 来删除自身，以防止其退出。

OSTaskReturnHook() 是 CPU 移植代码的一部分，此函数不得由应用程序代码调用。OSTaskReturnHook() 实际上由 µC/OS-III 移植开发者使用。

请注意，在调用 OSTaskReturnHook() 后，OS_TaskReturn() 将通过调用以下内容实际删除任务：

```
OSTaskDel((OS_TCB *)0,
&err)
```

### 参数

- **p_tcb** 是指向表现不符预期的任务的 TCB 的指针。请注意，OS_TCB 由 OS_TaskReturn() 验证，并且在调用 OSTaskReturnHook() 时保证不是 NULL 指针。

### 返回值

无

### 注意/警告

不要从应用程序调用此函数。

### 示例

下面的代码调用了应用程序程序员可以定义的应用程序特定钩子。为此，用户可以简单地将 OS_AppTaskReturnHookPtr 的值设置为指向所需的钩子函数，如示例所示。如果任务返回并忘记调用 OSTaskDel((OS_TCB *)0, &err)，则 µC/OS-III 将调用 OSTaskReturnHook()，进而通过 OS_AppTaskReturnHookPtr 调用 App_OS_TaskReturnHook()。调用时，应用程序钩子会接收返回任务的 OS_TCB 地址。

```
void  App_OS_TaskReturnHook (OS_TCB  *p_tcb)        /* OS_APP_HOOKS.C */
{
    /* Your code goes here! */
}

void  App_OS_SetAllHooks (void)                     /* OS_APP_HOOKS.C */
{
    CPU_SR_ALLOC();


    CPU_CRITICAL_ENTER();
    :
    OS_AppTaskReturnHookPtr = App_OS_TaskReturnHook;
    :
    CPU_CRITICAL_EXIT();
}

void  OSTaskReturnHook (OS_TCB  *p_tcb)            /* OS_CPU_C.C  */
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppTaskReturnHookPtr != (OS_APP_HOOK_TCB)0) {   /* Call application hook */
        (*OS_AppTaskReturnHookPtr)(p_tcb);
    }
#endif
}
```

## A-68 OSTaskResume()

```
void OSTaskResume (OS_TCB *p_tcb,
OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_TASK.C | 仅任务 | OS_CFG_TASK_SUSPEND_EN |

OSTaskResume() 恢复通过 OSTaskSuspend() 函数挂起的任务。事实上，OSTaskResume() 是唯一可以取消挂起任务的函数。显然，挂起的任务只能由另一个任务恢复。如果挂起的任务也在等待其他内核对象（如事件标志、信号量、互斥量、消息队列等），则挂起将被简单地解除（即移除），但任务将继续等待该对象。

用户可以通过调用 OSTaskSuspend() 来“嵌套”挂起任务，因此必须调用等效次数的 OSTaskResume() 来恢复此类任务。换句话说，如果挂起任务五次，则需要对同一任务取消挂起五次以移除任务的挂起。

### 参数

- **p_tcb** 是指向正在恢复的任务的 TCB 的指针。NULL 指针不是有效值，因为无法恢复调用任务；按定义，调用任务正在运行且未挂起。

- **p_err** 是指向将包含此函数返回的错误代码的变量的指针。

- **OS_ERR_NONE** 如果调用成功且所需任务已恢复。

- **OS_ERR_TASK_RESUME_ISR** 如果从 ISR 调用此函数。

- **OS_ERR_TASK_RESUME_SELF** 如果为 p_tcb 传递 NULL 指针。无法恢复调用任务，因为如果已挂起，它就无法执行。

- **OS_ERR_TASK_NOT_SUSPENDED** 如果尝试恢复的任务未挂起。

### 返回值

无

### 注意/警告

无

### 示例

```
OS_TCB    TaskX;

void TaskX (void *p_arg)
{
    OS_ERR  err;

    while (DEF_ON) {
        :
        OSTaskResume(&TaskX,
                     &err);      /* Resume suspended task   */
        /* Check "err"           */
        :
    }
}
```

## A-69 OSTaskSemPend()

```
OS_SEM_CTR  OSTaskSemPend (OS_PICK  timeout,
                                   OS_OPT   opt,
                                   CPU_TS   *p_ts,
                                   OS_ERR   *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_task.c | 仅任务 | 始终启用 |

OSTaskSemPend() 允许任务等待由另一个任务或 ISR 发送的信号，而无需通过信号量等中间对象。如果在调用 OSTaskSemPend() 时任务之前已收到信号，则调用者将恢复。

如果任务未收到任何信号且 opt 参数指定了 OS_OPT_PEND_BLOCKING，则 OSTaskSemPend() 将挂起当前任务（假设调度器未锁定），直到收到信号或用户指定的超时过期。使用 OSTaskSuspend() 挂起的等待任务可以接收信号。但是，任务将保持挂起状态，直到通过调用 OSTaskResume() 恢复。

如果未向任务发送任何信号且 opt 参数指定了 OS_OPT_PEND_NON_BLOCKING，则 OSTaskSemPend() 将带适当错误代码返回给调用者，并返回信号计数 0。

### 参数

- **timeout** 允许任务在指定的时钟滴答数内未从任务或 ISR 收到信号时恢复执行。超时值为 0 表示任务希望永远等待信号。超时值与时钟滴答不同步。超时计数将在下一个时钟滴答开始递减，这可能会立即发生。

- **opt** 确定如果未向任务发送信号，用户是否希望阻塞。将此参数设置为以下之一：
  - OS_OPT_PEND_BLOCKING，或
  - OS_OPT_PEND_NON_BLOCKING

请注意，在指定 OS_OPT_PEND_NON_BLOCKING 时，timeout 参数应设置为 0，因为使用此选项时超时值无关紧要。

p_ts 是指向时间戳的指针，指示任务的信号量何时发布，或等待何时中止。如果传递 NULL 指针（即 (CPU_TS *)0），则不会返回时间戳。换句话说，传递 NULL 指针是有效的，并表示不需要时间戳。

当任务需要知道信号量何时发布，或任务在信号量发布后花费了多长时间恢复时，时间戳很有用。在后一种情况下，调用 OS_TS_GET() 并计算时间戳当前值与 *p_ts 之间的差值。换句话说：

```
delta = OS_TS_GET() - *p_ts;
```

p_err 是指向用于保存错误代码的变量的指针。

| OS_ERR_NONE | 收到信号。 |
| --- | --- |
| OS_ERR_PEND_ABORT | 等待被中止，因为另一个任务调用了 OSTaskSemPendAbort()。 |
| OS_ERR_PEND_ISR | 从 ISR 调用此函数。 |
| OS_ERR_PEND_WOULD_BLOCK | 使用 opt 参数设置为 OS_OPT_PEND_NON_BLOCKING 调用此函数，且未收到信号。 |
| OS_ERR_SCHED_LOCKED | 调度器锁定且用户希望任务阻塞时调用此函数。 |
| OS_ERR_TIMEOUT | 在指定超时内未收到信号。 |

### 返回值

递减后信号计数器的当前值。换句话说，信号计数器中仍剩余的信号数量。

### 注意/警告

不要从 ISR 调用 OSTaskSemPend()。





### 示例

```
void CommTask(void *p_arg)
{
    OS_ERR      err;
    OS_SEM_CTR  ctr;
    CPU_TS      ts;

    (void)&p_arg;
    while (DEF_ON) {
        ;
        ctr = OSTaskSemPend(100,
                            OS_OPT_PEND_BLOCKING,
                            &ts,
                            &err);
        /* Check "err" */
        ;
    }
}
```

## A-70 OSTaskSemPendAbort()

```
CPU_BOOLEAN OSTaskSemPendAbort (OS_TCB *p_tcb,
                                OS_OPT opt,
                                OS_ERR *p_err)
```

| 文件 | 调用自 | 代码启用自 |
| :--- | :--- | :--- |
| OS_TASK.C | 任务 | OS_CFG_TASK_SEM_PEND_ABORT_EN |

OSTaskSemPendAbort() 中止并使当前正在等待其内置信号量的任务就绪。此函数应用于故障中止任务信号量的等待，而非通过 OSTaskSemPost() 正常发送信号给任务。

### 参数

- **p_tcb**: 是指向必须中止其挂起的任务的指针。请注意，传递 NULL 指针或调用任务 TCB 的地址没有意义，因为根据定义，调用任务不能处于挂起状态。
- **opt**: 为此函数提供选项。
- **OS_OPT_POST_NONE**: 未指定选项，默认调用调度器。
- **OS_OPT_POST_NO_SCHED**: 指定即使中止了更高优先级任务的挂起，也不应调用调度器。调度将需要从另一个函数中执行。如果调用 OSTaskSemPendAbort() 的任务将执行其他挂起中止操作，则在完成之前不会重新调度，并且多个挂起中止应同时生效，请使用此选项。
- **p_err**: 是指向保存错误代码的变量的指针：
    - **OS_ERR_NONE**: 指定任务的挂起已中止。
    - **OS_ERR_PEND_ABORT_ISR**: 如果从 ISR 中调用
    - **OS_ERR_PEND_ABORT_NONE**: 如果任务未等待信号。
    - **OS_ERR_PEND_ABORT_SELF**: 如果 p_tcb 是 NULL 指针或指定了调用任务的 TCB。用户试图中止调用任务的挂起，这没有意义，因为根据定义，调用任务不处于挂起状态。

### 返回值

如果任务由此函数变为可运行状态，OSTaskSemPendAbort() 返回 DEF_TRUE。DEF_FALSE 表示任务未挂起，或发生了错误。

### 注意/警告

无

### 示例

```
OS_TCB CommRxTaskTCB;

void CommTask (void *p_arg)
{
    OS_ERR err;
    CPU_BOOLEAN aborted;

    (void)p_arg;

    while (DEF_ON) {
        ;
        aborted = OSTaskSemPendAbort(&CommRxTaskTCB,
                                    OS_OPT_POST_NONE,
                                    &err);
        /* Check "err" */
        ;
        ;
    }
}
```

## A-71 OSTaskSemPost()

```
OS_SEM_CTR OSTaskSemPost (OS_TCB *p_tcb,
                             OS_OPT opt,
                             OS_ERR *p_err)
```

| 文件 | 调用自 | 代码启用自 |
| :--- | :--- | :--- |
| OS_TASK.C | 任务或 ISR | 始终启用 |

OSTaskSemPost() 通过其本地信号量向任务发送信号。

如果接收信号的任务实际上正在等待接收信号，则它将变为可运行状态，并且如果接收任务的优先级高于发送信号的任务，则较高优先级的任务恢复运行，而发送信号的任务被挂起；也就是说，发生上下文切换。请注意，仅当 opt 设置为 OS_OPT_POST_NONE 时才会发生调度，因为 OS_OPT_POST_NO_SCHED 选项不会导致调用调度器。

### 参数

- **p_tcb**: 是指向被发送信号的任务的 TCB 的指针。NULL 指针表示用户正在向自身发送信号。
- **opt**: 为调用提供选项。
- **OS_OPT_POST_NONE**: 无选项，默认情况下将调用调度器。
- **OS_OPT_POST_NO_SCHED**: 发布后不调用调度器，因此调用者恢复运行。如果调用 OSTaskSemPost() 的任务（或 ISR）将执行其他发布操作，重新调度将等待所有操作完成，并且多个发布应同时生效，请使用此选项。
- **p_err**: 是指向将包含此函数返回的错误代码的变量的指针。
- **OS_ERR_NONE**: 如果调用成功且信号已发送。
- **OS_ERR_SEM_OVF**: 发布将导致信号量计数器溢出。

### 返回值

任务信号计数器的当前值，如果从 ISR 中调用且 OS_CFG_ISR_POST_DEFERRED_EN 设置为 1，则为 0。

### 注意/警告

无

### 示例

```
OS_TCB CommTaskXTCB;

void CommTaskRx (void *p_arg)
{
    OS_ERR err;
    OS_SEM_CTR ctr;

    (void)&p_arg;

    while (DEF_ON) {
        ctr = OSTaskSemPend((OS_TCB *)&CommTaskXTCB,
                            OS_OPT_PEND_NONE,
                            0,
                            &err);
        /* Check "err" */
    }
}
```

## A-72 OSTaskSemSet()

```
OS_SEM_CTR OSTaskSemSet (OS_TCB *p_tcb,
                         OS_SEM_CTR cnt,
                         OS_ERR *p_err)
```

| 文件 | 调用自 | 代码启用自 |
|---|---|---|
| OS_TASK.C | 任务或 ISR | 始终启用 |

OSTaskSemSet() 允许用户设置任务信号计数器的值。通过为 p_tcb 传递 NULL 指针来设置调用任务的信号计数器。

### 参数

- **p_tcb**: 是指向任务的 OS_TCB 的指针，用于清除信号计数器。NULL 指针表示用户希望清除调用者的信号计数器。
- **cnt**: 任务信号量计数器的期望值。
- **p_err**: 是指向将包含此函数返回的错误代码的变量的指针。
- **OS_ERR_NONE**: 如果调用成功且信号计数器已清除。
- **OS_ERR_SET_ISR**: 如果从 ISR 中调用此函数

### 返回值

设置前的信号计数器值。

### 注意/警告

无

### 示例

```
OS_TCB    TaskY;

void TaskX (void *p_arg)
{
    OS_ERR  err;

    while (DEF_ON) {
        ;
        OSTaskSemSet(&TaskY,
                     0,
                     &err);
        /* Check "err"  */
        ;
    }
}
```

## A-73 OSTaskStatHook()

```
void OSTaskStatHook (void);
```

| 文件 | 调用自 | 代码启用自 |
|---|---|---|
| os_cpu_c.c | OS_TaskStat() 专用 | OS_CFG_TASK_STAT_EN |

此函数由 OS_TaskStat() 调用。

OSTaskStatHook() 是 CPU 移植代码的一部分，**不得**由应用程序代码调用。OSTaskStatHook() 实际上由 µC/OS-III 移植开发人员使用。

### 参数

无

### 返回值

无

### 注意/警告

不要从应用程序中调用此函数。

### 示例

下面的代码调用应用程序特定的钩子，应用程序程序员可以定义该钩子。用户可以简单地将 OS_AppStatTaskHookPtr 设置为指向所需的钩子函数，如示例所示。统计任务调用 OSTaskStatHook()，进而通过 OS_AppStatTaskHookPtr 调用 App_OS_StatTaskHook()。

```
```c
void  App_OS_StatTaskHook (void)          /* OS_APP_HOOKS.C    */
{
    /* Your code goes here! */
}

void  App_OS_SetAllHooks (void)          /* OS_APP_HOOKS.C    */
{
    CPU_SR_ALLOC();

    CPU_CRITICAL_ENTER();
    ;
    OS_AppStatTaskHookPtr = App_OS_StatTaskHook;
    ;
    CPU_CRITICAL_EXIT();
}

void  OSStatTaskHook (void)                /* OS_CPU_C.C        */
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppStatTaskHookPtr != (OS_APP_HOOK_VOID)0) {     /* Call application hook */
        (*OS_AppStatTaskHookPtr)();
    }
#endif
}
```
```

## A-74 OSTaskStkChk()

```
void OSTaskStkChk( OS_TCB *p_tcb,
                   CPU_STK_SIZE *p_free,
                   CPU_STK_SIZE *p_used,
                   OS_ERR *p_err)
```

| 文件 | 调用自 | 代码启用自 |
|---|---|---|
| OS_TASK.C | 仅任务 | OS_CFG_TASK_STK_CHK_EN |

OSTaskStkChk() 确定任务的堆栈统计信息。具体而言，它计算空闲堆栈空间的大小，以及指定任务使用的堆栈空间大小。此函数要求任务使用 OS_TASK_OPT_STK_CHK 和 OS_TASK_OPT_STK_CLR 选项创建。

堆栈大小调整是通过从堆栈底部开始，计算堆栈上 0 条目的数量，直到找到非零值为止来完成的。如果启动代码清除所有 RAM，并且任务不会被删除，则在创建任务时可以不设置 OS_TASK_OPT_STK_CLR（这会减少 OSTaskCreate() 的执行时间）。

µC/OS-III 的统计任务为每个创建的任务调用 OSTaskStkChk()，并将结果存储在每个任务的 OS_TCB 中，因此如果启用了统计任务，您的应用程序不需要调用此函数。

### 参数

- **p_tcb**: 是指向正在检查其堆栈的任务的 TCB 的指针。NULL 指针表示用户正在检查调用任务的堆栈。
- **p_free**: 是指向 CPU_STK_SIZE 类型变量的指针，将包含正在询问的任务堆栈上的空闲“字节”数。
- **p_used**: 是指向 CPU_STK_SIZE 类型变量的指针，将包含正在询问的任务堆栈上的已用“字节”数。
- **p_err**: 是指向将包含此函数返回的错误代码的变量的指针。





| 代码 | 描述 |
| :--- | :--- |
| OS_ERR_NONE | 调用成功。 |
| OS_ERR_PTR_INVALID | 如果 p_free 或 p_used 为 NULL 指针。 |
| OS_ERR_TASK_NOT_EXIST | 如果任务的堆栈指针为 NULL 指针。 |
| OS_ERR_TASK_OPT | 如果在创建要检查的任务时未指定 OS_OPT_TASK_STK_CHK。 |
| OS_ERR_TASK_STK_CHK_ISR | 如果从 ISR 中调用此函数。 |

### 返回值

无

### 注意/警告

- 此任务的执行时间取决于任务堆栈的大小。

- 应用程序可以通过将 *p_free 和 *p_used 的值相加来确定任务堆栈的总空间（以字节数为单位）。

- 必须声明 #define CPU_CFG_STK_GROWTH（通常来自 OS_CPU.H）。当此 #define 设置为 CPU_STK_GROWTH_IO_TO_HI 时，堆栈从低内存向高内存增长。当此 #define 设置为 CPU_STK_GROWTH_HI_TO_IO 时，堆栈从高内存向低内存增长。

### 示例

```
OS_TCB MyTaskTCB;

void Task (void *p_arg)
{
    OS_ERR      err;
    CPU_STK_SIZE n_free;
    CPU_STK_SIZE n_used;

    (void)&p_arg;

    while (DEF_ON) {
        :

        OSTaskStkChk(&MyTaskTCB,
                     &n_free,
                     &n_used,
                     &err);
        /* Check "err" */
        :
    }
}
```

## A-75 OSTaskStkInit()

```
void OSTaskStkInit( OS_TASK_PTR   p_task,
                 void             *p_arg,
                 CPU_STK          *p_stk_base,
                 CPU_STK          *p_stk_limit,
                 CPU_STK_SIZE     stk_size,
                 OS_OPT           opt);
```

| 文件 | 调用来源 | 启用代码 |
| :--- | :--- | :--- |
| os_cpu_c.c | 仅 OSTaskCreate() | N/A |

此函数由 OSTaskCreate() 调用，用于设置正在创建的任务的堆栈帧。通常，堆栈帧看起来就像刚刚发生过中断，并且所有 CPU 寄存器都已压入任务的堆栈。CPU 寄存器的堆叠顺序非常特定于 CPU。

OSTaskStkInit() 是 CPU 移植代码的一部分，此函数不得由应用程序代码调用。OSTaskStkInit() 实际上由 µC/OS-III 移植开发者定义。

### 参数

p_task 是正在创建的任务的地址（请参见下面的 MyTask）。任务必须按以下方式声明：

```
void  MyTask (void *p_arg)
{
    /* Do something with "p_arg" (optional) */

    while (DEF_ON) {      /* Wait for an event to occur */
        /* Do some work */
    }
}
```

或者，

```
void MyTask (void *p_arg)
{
    OS_ERR err;

    /* Do something with "p_arg" (optional) */
    /* Do some work */

    OSTaskDel((OS_CB *)0,
              &err);
}
```

`p_arg` 是任务首次启动时任务将接收的参数（请参见上面的代码）。

`p_stk_base` 是任务堆栈的基地址。这通常是为任务堆栈保留的存储区域的最低地址。换句话说，如果按以下方式声明任务的堆栈：

```
CPU_STK  MyTaskStk[100];
```

`OSTaskCreate()` 将 `&MyTaskStk[0]` 传递给 `p_stk_base`。

`p_stk_limit` 是任务堆栈限制水位线的地址。此指针是传递给 `OSTaskCreate()` 的同一指针。

`stk_size` 是任务堆栈的大小，以 `CPU_STK` 元素的数量计。在上面的示例中，堆栈大小为 100。

`opt` 是传递给 `OSTaskCreate()` 的选项，用于正在创建的任务。

### 返回值

初始化任务堆栈后的新堆栈顶部。OSTaskStkInit() 将在任务堆栈上放置值，并返回任务的堆栈指针的新指针。返回的值非常特定于处理器。对于某些处理器，返回的值将指向堆栈上放置的最后一个值，而对于其他处理器，返回的值将指向下一个空闲堆栈条目。

### 注意/警告

> 不要从应用程序中调用此函数。

### 示例

以下伪代码显示了此函数执行的典型步骤。请参阅现有的 µC/OS-III 移植以获取示例。此处假设堆栈从高内存向低内存增长。

```
CPU_STK *OSTaskStkInit (OS_TASK_PTR p_task,
 void *p_arg,
 CPU_STK *p_stk_base,
 CPU_STK *p_stk_limit,
 CPU_STK_SIZE stk_size,
 OS_OPT opt)
{
 CPU_STK *p_stk;

 p_stk = &p_stk_base[stk_size - 1u]; (1)
 *p_stk-- = Initialize the stack as if an interrupt just occurred; (2)
 return (p_stk); (3)
}
```

- (1) p_stk 设置为堆栈顶部。假设堆栈从高内存位置向低内存位置增长。如果 CPU 的堆栈从低内存位置向高内存位置增长，用户只需将 p_stk 设置为指向基地址。然而，这也意味着需要以相反方向初始化堆栈帧。

- (2) 使用与中断服务例程 (ISR) 在 ISR 开头保存寄存器时相同的堆叠顺序，将 CPU 寄存器存储到堆栈上。堆栈上寄存器内容的值通常不重要。但是，有些值是关键的。具体来说，将任务的地址放在堆栈帧的适当位置，并且可能需要加载 CPU 寄存器的值，并可能在其中一个 CPU 寄存器中传递 p_arg 的值。最后，如果任务错误地返回，最好将 OS_TaskReturn() 的地址放在堆栈帧的适当位置。这确保有故障的返回任务会被 µC/OS-III 拦截。

- (3) 最后，返回新堆栈帧顶部的堆栈指针值。某些处理器指向最后存储的位置，而其他处理器指向下一个空位置。请查阅处理器文档，以便返回值指向正确的位置。

以下是一个完整示例，展示了 `OSTaskCreate()` 如何使用正确的参数调用 `OSTaskStkInit()`。

```
CPU_STK  MyTaskStk[100];
OS_TCB   MyTaskTCB;

void  MyTask (void *p_arg)
{
    /* Do something with "p_arg" (optional) */
}

void  main (void)
{
    OS_ERR  err;

    OSInit(&err);
    /* Check "err" */

    OSTaskCreate(
                 (OS_TCB     ) &MyTaskTCB,
                 (CPU_CHAR   ) "My Task",
                 (OS_TASK_PTR ) MyTask,
                 (void       ) 0,      /* "p_arg"     of OSTaskStkInit() */
                 (OS_PRIO    ) 10,     /* "prio"       of OSTaskStkInit() */
                 (CPU_STK   )&MyTaskStk[0], /* "p_stk_base" of OSTaskStkInit() */
                 (CPU_STK_SIZE) 10,    /* "p_stk_limit" of OSTaskStkInit() */
                 (CPU_STK_SIZE) 100,   /* "stk_size"    of OSTaskStkInit() */
                 (OS_MSG_QTY  ) 0,
                 (OS_TICK     ) 0,
                 (void       ) 0,
                 (OS_OPT      )(OS_OPT_TASK_STK_CLR | OS_OPT_TASK_STK_CHK), /* "opt" */
                 (OS_ERR     *)&err);
    /* Check "err" */

    OSStart(&err);
    /* Check "err" */
}
```

## A-76 OSTaskSuspend()

```
void  OSTaskSuspend (OS_TCB  *p_tcb,
                    OS_ERR  *p_err)
```

| 文件 | 调用来源 | 启用代码 |
| :--- | :--- | :--- |
| OS_TASK.C | 仅任务 | OS_CFG_TASK_SUSPEND_EN |

OSTaskSuspend() 无条件挂起（或阻塞）任务的执行。调用任务可以通过为 p_tcb 指定 NULL 指针，或者简单地传递其 OS_TCB 的地址来挂起。在这种情况下，另一个任务需要恢复被挂起的任务。如果当前任务被挂起，则会发生重新调度，µC/OS-III 将运行下一个最高优先级的就绪任务。恢复被挂起任务的唯一方法是调用 OSTaskResume()。

任务挂起是累加的，这意味着如果被挂起的任务被延迟直到 n 个时钟滴答过期，则只有在时间过期且挂起被移除时，任务才会恢复。此外，如果被挂起的任务正在等待信号量且信号量被发出，则该任务将从信号量等待列表中移除（如果它是等待信号量的最高优先级任务），但直到挂起被移除后才会恢复执行。

用户可以通过调用 OSTaskSuspend() 来“嵌套”挂起任务，因此调用 OSTaskResume() 相同次数以恢复任务非常重要。如果挂起任务五次，则需要对同一任务取消挂起五次以移除任务的挂起。

### 参数

**p_tcb** 是用户正在挂起的任务的 TCB 的指针。NULL 指针表示挂起调用任务。

**p_err** 是指向将包含此函数返回的错误代码的变量的指针。

- **OS_ERR_NONE** 如果调用成功且所需任务已被挂起。

- **OS_ERR_TASK_SUSPEND_ISR** 如果从 ISR 中调用此函数。





OS_ERR_TASK_SUSPEND_IDLE 如果尝试挂起空闲任务。这是不允许的，因为空闲任务必须始终存在。

OS_ERR_TASK_SUSPEND_INT_HANDLER 如果尝试挂起 ISR 处理程序任务。这是不允许的，因为 ISR 处理程序任务是 µC/OS-III 的内部任务。

### 返回值
无

### 注意/警告
- OSTaskSuspend() 和 OSTaskResume() 必须成对使用。
- 挂起的任务只能由 OSTaskResume() 恢复。

### 示例

```
void  TaskX (void *p_arg)
{
    OS_ERR  err;

    (void)&p_arg;
    while (DEF_ON) {
        :
        :
        OSTaskSuspend((OS_TCB *)0,
                      &err);              /* 挂起当前任务 */
        /* 检查 "err"                  */
        :
    }
}
```

## A-77 OSTaskSwHook()

```
void OSTaskSwHook (void)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_cpu_c.c | OSTaskSw() 或 OSIntCtxSw() | N/A |

OSTaskSwHook() 始终由 OSTaskSw() 或 OSIntCtxSw() 调用（参见 OS_CPU_A.ASM），就在将 CPU 寄存器保存到被切出的任务之后。当 µC/OS-III 执行上下文切换时，此钩子函数允许移植开发人员执行其他操作（如需要）。

在调用 OSTaskSwHook() 之前，OSTCBCurPtr 被设置为指向被切出任务的 OS_TCB，而 OSTCBHighRdyPtr 指向即将切入的新任务的 OS_TCB。

下面示例中显示的代码应包含在 OSTaskSwHook() 的所有实现中，并用于性能测量。此代码使用 C 语言编写以确保可移植性。

### 参数
无

### 返回值
无

### 注意/警告
无

### 示例

下面的代码调用了应用程序员可以定义的应用程序特定钩子。用户只需将 OS_AppTaskSwHookPtr 的值设置为指向所需的钩子函数。当 µC/OS-III 执行上下文切换时，它会调用 OSTaskSwHook()，后者又通过 OS_AppTaskSwHookPtr 调用 App_OS_TaskSwHook()。

```
void App_OS_TaskSwHook (void)            /* OS_APP_HOOKS.C     */
{
    /* 你的代码放在这里！ */
}

void App_OS_SetAllHooks (void)         /* OS_APP_HOOKS.C     */
{
    CPU_SR_ALLOC();
    CPU_CRITICAL_ENTER();
    :
    OS_AppTaskSwHookPtr = App_OS_TaskSwHook;
    :
    CPU_CRITICAL_EXIT();
}
```

```c
void OSTaskSwHook (void)           /* OS_CPU_C.C     */
{
#if OS_CPU_HOOKS_PROFILE_EN > 0u
    CPU_TS      ts;
#endif

#if defined( CPU_CFG_TS_MEAS_INF_DIS_EN )
    CPU_TS      int_dis_time;
#endif

#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppTaskSwHookPtr != (OS_APP_HOOK_VOID)0) {
        (*OS_AppTaskSwHookPtr)();
    }
#endif

#if OS_CFG_TASK_PROFILE_EN > 0u
    ts = OS_TS_GET();
    if (OSTCBHighRdyPtr != OSTCBCurPtr) {
        OSTCBCurPtr->CyclesDelta   = ts - OSTCBCurPtr->CyclesStart;
        OSTCBCurPtr->CyclesTotal   = OSTCBCurPtr->CyclesTotal + OSTCBCurPtr->CyclesDelta;
    }
    OSTCBCurPtr->CyclesStart   = ts;
#endif

#if defined( CPU_CFG_INT_DIS_MEAS_EN )
    int_dis_time = CPU_IntDisMeasMaxCurReset();
    if (int_dis_time > OSTCBCurPtr->IntDisTimeMax) {
        OSTCBCurPtr->IntDisTimeMax = int_dis_time;
    }
#endif

#if OS_CFG_SCHED_LOCK_TIME_MEAS_EN > 0u
    if (OSSchedLockTimeMaxCur > OSTCBCurPtr->SchedLockTimeMax) {
        OSTCBCurPtr->SchedLockTimeMax = OSSchedLockTimeMaxCur;
        OSSchedLockTimeMaxCur         = (CPU_TS)0;
    }
#endif
}
```

## A-78 OSTaskTimeQuantaSet()

```
void  OSTaskTimeQuantaSet( OS_TCB  *p_tcb,
               OS_TICK  time_quanta,
               OS_ERR  *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_TASK.C | 仅任务 | OS_CFG_SCHED_ROUND_ROBIN_EN |

OSTaskTimeQuantaSet() 用于更改在时间片方式下运行多个相同优先级任务时分配给任务的时间量。

### 参数

p_tcb 是指向正在设置时间片的任务的 TCB 的指针。NULL 指针表示用户正在更改调用任务的时间片。

time_quanta 指定当 uC/OS-III 在相同优先级任务之间进行时间片切换时，任务将运行的时间量（以滴答数为单位）。指定 0 表示在调用函数 OSSchedRoundRobinCfg() 时将使用指定的默认时间，或者如果从未调用过 OSSchedRoundRobinCfg()，则为 OS_CFG_TICK_RATE_HZ / 10。

不要为该参数指定“大”值，因为这意味着当多个任务在相同优先级处于就绪状态时，任务将执行该量的时间。时间片的概念是允许其他相同优先级的任务有机会运行。典型的时间片周期应约为 10 ms。值过小会导致更多开销，因为会增加上下文切换次数。

p_err 是指向将包含此函数返回的错误代码的变量的指针。

OS_ERR_NONE 如果调用成功且任务的时间片已更改。

OS_ERR_SET_ISR 如果从 ISR 中调用此函数。

### 返回值
无

### 注意/警告
不要为 time_quanta 指定大值。

### 示例

```
void TaskX (void *p_arg)
{
    OS_ERR  err;

    while (DEF_ON) {
        :
        OSTaskTimeQuantaSet((OS_TCB *)0,
                            OS_CPU_TICK_RATE_HZ / 4,
                            &err);
        /* 检查 "err" */
        :
    }
}
```

## A-79 OSTickISR()

```
void OSTickISR (void)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_CPU_A.ASM | 时钟中断 | N/A |

OSTickISR() 由时钟中断调用，该函数通常使用汇编语言编写。但是，这取决于处理器如何处理中断。（参见第 9 章“中断管理”，第 165 页）。

### 参数
无

### 返回值
无

### 注意/警告
无

### 示例

下面的代码指示如何编写 OSTickISR()，如果所有中断都向量到一个公共位置，并且中断处理程序仅调用 OSTickISR()。如所示，此代码可以完全使用 C 语言编写，并可以放置在 µC/OS-III 移植的 OS_CPU_C.C 中，或放置在板级支持包（BSP.C）中，并可由使用相同 BSP 的应用程序重用。

```
void OSTickISR (void)
{
   Clear the tick interrupt;
   OSTimeTick();
}
```

下面的伪代码显示如何编写 `OSTickISR()`，如果每个中断直接向量到其自身的中断处理程序。在这种情况下，代码将使用汇编语言编写，并放置在 µC/OS-III 移植的 `OS_CPU_A.ASM` 中，或放置在板级支持包（BSP.C）中。

```
void OSTickISR (void)
{
    Save all the CPU registers onto the current task's stack;
    if (OSIntNestingCtr == 0) {
        OSTCBCurPtr->StkPtr = SP;
    }
    OSIntNestingCtr++;
    Clear the tick interrupt;
    OSTimeTick();
    OSIntExit();
    Restore the CPU registers from the stack;
    Return from interrupt;
}
```

## A-80 OSTimeDly()

```
void OSTimeDly( OS_TICK dly,
 OS_OPT opt,
 OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_time.c | 仅任务 | N/A |

OSTimeDly() 允许任务延迟自身整数个时钟滴答。延迟可以是相对的（从当前时间延迟）、周期性的（在固定间隔发生延迟）或绝对的（延迟直到达到某个时间）。

在相对模式下，当时钟滴答数大于零时，总是会发生重新调度。延迟为 0 表示任务未被延迟，OSTimeDly() 会立即返回给调用者。

在周期模式下，必须指定非零周期，否则函数将立即返回并带有适当的错误代码。周期以 "滴答" 数指定。

在绝对模式下，由于所有延迟值都有效，因此总是会发生重新调度。

实际延迟时间取决于滴答率（参见 OS_CFG_TICK_RATE_HZ）。

### 参数

dly 是以时钟滴答数表示的所需延迟。根据 opt 字段的值，延迟可以是相对的或绝对的。

相对延迟意味着延迟是从 "当前时间 + dly" 开始的。

周期延迟意味着周期（以滴答数为单位）。

绝对延迟意味着当 OSTaskTickCtr 达到 dly 指定的值时，任务将唤醒。





**opt** 用于指示延迟是绝对延迟还是相对延迟：

OS_OPT_TIME_DLY
指定相对延迟。

OS_OPT_TIME_PERIODIC
指定周期模式。

OS_OPT_TIME_MATCH
指定当 OSTaskTickCtr 达到 dly 指定的值时任务将唤醒。

**p_err** 是指向变量的指针，该变量将包含此函数返回的错误代码。

- **OS_ERR_NONE** 如果调用成功，且任务已从所需延迟返回。
- **OS_ERR_OPT_INVALID** 如果未指定有效选项。
- **OS_ERR_TIME_DLY_ISR** 如果从 ISR 中调用此函数。
- **OS_ERR_TIME_ZERO_DLY** 如果选项设置为 OS_OPT_TIME_DLY 时指定的延迟为 0。注意，当选项设置为 OS_OPT_TIME_MATCH 时，值 0 是有效的。

### 返回值

无

### 注意/警告

无

### 示例

```
void TaskX( void *p_arg )
{
    OS_ERR  err;

    while (DEF_ON) {
        :
        OSTimeDly(10,
                  OS_OPT_TIME_PERIODIC,
                  &err);
        /* Check "err" */
        :
    }
}
```

## A-81 OSTimeDlyHMSM()

```
void OSTimeDlyHMSM (CPU_INT16U hours,
                    CPU_INT16U minutes,
                    CPU_INT16U seconds,
                    CPU_INT32U milli,
                    OS_OPT opt,
                    OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_time.c | 仅任务 | OS_CFG_TIME_DLY_HMSM_EN |

OSTimeDlyHMSM() 允许任务以小时、分钟、秒和毫秒指定的用户自定义周期延迟自身。与 OSTimeDly() 仅简单指定滴答数相比，这种格式更方便、更自然。当至少一个参数非零时，总会发生重新调度。延迟是相对于调用此函数的时间而言的。

µC/OS-III 允许用户在指示此函数对传递值不严格时（opt == OS_OPT_TIME_HMSM_NON_STRICT）指定几乎任何值。例如，这是一个有用的功能，可用于将任务延迟数千毫秒。

### 参数

hours 是任务延迟的小时数。根据 opt 值，有效范围为 0..99（OS_OPT_TIME_HMSM_STRICT）或 0..999（OS_OPT_TIME_HMSM_NON_STRICT）。请注意，不建议将任务延迟多小时，因为如此长时间内将无法获取任务的反馈。

minutes 是任务延迟的分钟数。有效值范围为 0 到 59（OS_OPT_TIME_HMSM_STRICT）或 0..9999（OS_OPT_TIME_HMSM_NON_STRICT）。请注意，不建议将任务延迟几十到几百分钟，因为如此长时间内将无法获取任务的反馈。

seconds 是任务延迟的秒数。有效值范围为 0 到 59（OS_OPT_TIME_HMSM_STRICT）或 0..65,535（OS_OPT_TIME_HMSM_NON_STRICT）。

milliseconds 是任务延迟的毫秒数。有效值范围为 0 到 999（`OS_OPT_TIME_HMSM_STRICT`）或 0..4,294,967,295（`OS_OPT_TIME_HMSM_NON_STRICT`）。请注意，该参数的分辨率为时钟滴答频率的倍数。例如，如果时钟滴答频率设置为 100Hz，则 4 ms 的延迟将不产生任何延迟。此外，延迟会四舍五入到最近的滴答。因此，15 ms 的延迟实际上会产生 20 ms 的延迟。

**opt** 是所需模式，可以是以下之一：

`OS_OPT_TIME_HMSM_STRICT`（见上文）
`OS_OPT_TIME_HMSM_NON_STRICT`（见上文）

**p_err** 是指向包含此函数返回的错误代码的变量的指针。

- **OS_ERR_NONE** 如果调用成功且任务已从所需延迟返回。
- **OS_ERR_TIME_DLY_ISR** 如果从 ISR 中调用此函数。
- **OS_ERR_TIME_INVALID_HOURS** 如果未为 hours 指定有效值。
- **OS_ERR_TIME_INVALID_MINUTES** 如果未为 minutes 指定有效值。
- **OS_ERR_TIME_INVALID_SECONDS** 如果未为 seconds 指定有效值。
- **OS_ERR_TIME_INVALID_MILLISECONDS** 如果未为 milliseconds 指定有效值。
- **OS_ERR_TIME_ZERO_DLY** 如果指定的延迟为 0，因为所有时间参数均为 0。

### 返回值

无

### 注意/警告

- 请注意，`OSTimeDlyHMSM(0,0,0,0,OS_OPT_TIME_HMSM_STRICT,&err)`（即，小时、分钟、秒、毫秒均为 0）将不产生任何延迟；函数将返回给调用者。
- 总延迟（以滴答数计）不得超过 `OS_TICK` 变量可容纳的最大可接受值。通常 `OS_TICK` 是 32 位值。

### 示例

```
void TaskX( void *p_arg)
{
    OS_ERR  err;

    while (DEF_ON) {
        ;
        OSTimeDlyHMSM(0,
                      0,
                      1,
                      0,
                      OS_OPT_TIME_HMSM_STRICT,
                     &err);   /* Delay task for 1 second */
        /* Check "err" */
        ;
        ;
    }
}
```

## A-82 OSTimeDlyResume()

```
void OSTimeDlyResume (OS_TCB *p_tcb,
OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_time.c | 仅任务 | OS_CFG_TIME_DLY_RESUME_EN |

OSTimeDlyResume() 恢复通过调用 OSTimeDly() 或 OSTimeDlyHMSM() 延迟的任务。

### 参数

- **p_tcb** 是指向正在恢复的任务的 TCB 的指针。NULL 指针无效，因为这将表示用户试图恢复当前任务，而这是不可能的，因为调用者不可能处于延迟状态。

- **p_err** 是指向包含此函数返回的错误代码的变量的指针。

- **OS_ERR_NONE** 如果调用成功且任务已恢复。
- **OS_ERR_STATE_INVALID** 如果任务处于无效状态。
- **OS_ERR_TIME_DLY_RESUME_ISR** 如果从 ISR 中调用此函数。
- **OS_ERR_TIME_NOT_DLY** 如果任务未延迟。
- **OS_ERR_TASK_SUSPENDED** 如果要恢复的任务已挂起且将保持挂起状态。

### 返回值

无

### 注意/警告

不要调用此函数来恢复正在等待带超时的事件的任务。

### 示例

```
OS_TCB AnotherTaskTCB;

void taskX (void *p_arg)
{
    OS_ERR err;

    while (DEF_ON) {
        :
        OSTimeDlyResume(AnotherTaskTCB,
                       &err);
        /* Check "err" */
        :
    }
}
```

## A-83 OSTimeGet()

```
OS_TICK OSTimeGet (OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_time.c | 任务或 ISR | 不适用 |

OSTimeGet() 获取系统时钟的当前值。具体而言，它返回变量 OSTaskTickCtr 的快照。系统时钟是 OS_TICK 类型的计数器，用于计算自通电以来或自 OSTaskTickCtr 最后由 OSTimeSet() 设置以来的时钟滴答数。

### 参数

p_err 是指向包含此函数返回的错误代码的变量的指针。

OS_ERR_NONE 如果调用成功。

### 返回值

OSTaskTickCtr 的当前值（以滴答数计）。

### 注意/警告

无

### 示例

```
void TaskX( void *p_arg)
{
    OS_TICK clk;
    OS_ERR err;

    while (DEF_ON) {
        clk = OSTimeGet(&err); /* Get current value of system clock */
        /* Check "err" */
        ;
    }
}
```

## A-84 OSTimeSet()

```
void OSTimeSet (OS_TICK ticks,
OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_time.c | 任务或 ISR | 不适用 |

OSTimeSet() 设置系统时钟。系统时钟是一个计数器，其数据类型为 OS_TICK，用于计算自通电以来或自系统时钟上次设置以来的时钟滴答数。

### 参数

- **ticks** 是系统时钟的所需值，以滴答数计。
- **p_err** 是指向将包含此函数返回的错误代码的变量的指针。
- **OS_ERR_NONE** 如果调用成功。

### 返回值

无

### 注意/警告

使用此函数时应小心，因为其他任务可能依赖于滴答计数器（OSTickCtr）的当前值。具体而言，任务可以延迟自身（参见 OSTimeDly()）并指定在 OSTickCtr 达到特定值时唤醒。





### 示例

```c
void TaskX( void *p_arg)
{
    OS_ERR  err;

    while (DEF_ON) {
        ;
        ;
        OSTimeSet(0,
                  err);   /* Reset the system clock */
        /* Check "err" */
        ;
    }
}
```

## A-85 OSTimeTick()

```c
void OSTimeTick (void)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_time.c | 仅 ISR | N/A |

OSTimeTick() “宣布”已发生一个时钟滴答，并且需要更新时间延迟和超时。此函数必须从时钟滴答 ISR 中调用。

### 参数

无

### 返回值

无

### 注意/警告

无

### 示例

```c
void MyTickISR (void)
{
    /* Clear interrupt source */
    OSTimeTick();
}
```

## A-86 OSTimeTickHook()

```c
void OSTimeTickHook (void);
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_cpu.c | OSTimeTick() 仅 | N/A |

此函数由 OSTimeTick() 调用，后者假设从 ISR 中调用。OSTimeTickHook() 在 OSTimeTick() 的开头被调用，以便在时钟滴答中断发生时给予用户或移植特定代码优先权。

如果在 OS_CFG.H 中将 #define OS_APP_HOOKS_EN 设置为 1，OSTimeTickHook() 将调用 AppTimeTickHook()。

OSTimeTickHook() 是 CPU 移植代码的一部分，且该函数不得由应用程序代码调用。OSTimeTickHook() 实际上由 µC/OS-III 移植开发人员使用。

### 参数

无

### 返回值

无

### 注意/警告

不要从应用程序中调用此函数。

### 示例

下面的代码调用了应用程序程序员可以定义的应用程序特定钩子。用户只需将 OS_AppTimeTickHookPtr 的值设置为指向所需钩子函数。OSTimeTickHook() 由 OSTimeTick() 调用，后者又通过指针 OS_AppTimeTickHookPtr 调用 App_OS_TimeTickHook()。

```c
void App_OS_TimeTickHook (void)                /* OS_APP_HOOKS.C */
{
    /* Your code goes here! */
}

void OS_App_SetAllHooks (void)                /* OS_APP_HOOKS.C */
{
    CPU_SR_ALLOC();

    CPU_CRITICAL_ENTER();
    {
        OS_AppTimeTickHookPtr = App_OS_TimeTickHook;
    }
    CPU_CRITICAL_EXIT();
}

void OSTimeTickHook (void)                /* OS_CPU_C.C */
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppTimeTickHookPtr != (OS_APP_HOOK_VOID)0) { /* Call application hook */
        (*OS_AppTimeTickHookPtr)();
    }
#endif
}
```

## A-87 OSTmrCreate()

```c
void OSTmrCreate (OS_TMR *p_tmr,
                 CPU_CHAR *p_name,
                 OS_TICK dly,
                 OS_TICK period,
                 OS_OPT opt,
                 OS_TMR_CALLBACK_PTR p_callback,
                 void *p_callback_arg,
                 OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_TMR.C | 仅任务 | OS_CFG_TMR_EN |

OSTmrCreate() 允许用户创建软件定时器。定时器可以配置为连续运行（opt 设置为 OS_TMR_OPT_PERIODIC），或仅运行一次（opt 设置为 OS_TMR_OPT_ONE_SHOT）。当定时器从 period 指定的值递减到 0 时，可以执行可选的“回调”函数。回调可用于向任务发送定时器已过期的信号，或执行任何其他功能。但是，建议保持回调函数尽可能短。

定时器以“停止”模式创建，因此用户必须调用 OSTmrStart() 来实际启动定时器。如果将定时器配置为 ONE-SHOT 模式，并且定时器过期，请调用 OSTmrStart() 来重新触发定时器，或调用 OSTmrDel() 删除定时器（如果不需要重新触发它，或不再使用该定时器）。注意：如果使用 ONE-SHOT 模式，请使用回调函数来删除定时器。

![](img/ef2060a572efd7e3a5e73acf821080ba_581_0.png)

### 周期模式（参见 "opt"）– dly > 0, period > 0

![](img/ef2060a572efd7e3a5e73acf821080ba_582_0.png)

### 周期模式（参见 "opt"）– dly == 0

![](img/ef2060a572efd7e3a5e73acf821080ba_582_1.png)

### 单次模式（参见 "opt"）– dly > 0, period == 0

### 参数

无

**p_tmr** 是指向所需定时器的定时器控制块的指针。假设定时器的存储将在应用程序中分配。换句话说，按如下方式声明一个“全局”变量，并将此变量的指针传递给 OSTmrCreate():

```c
OS_TMR MyTmr;
```

**p_name** 是指向 ASCII 字符串（以 NUL 结尾）的指针，用于为定时器分配名称。该名称可以由调试器或 µC/Probe 显示。

**dly** 指定定时器使用的初始延迟（以定时器滴答单位指定，参见上图）。如果定时器配置为 ONE-SHOT 模式，这是使用的超时。如果定时器配置为 PERIODIC 模式，这是在定时器进入周期模式之前等待的超时。此时间的单位取决于用户调用 OSTmrSignal() 的频率（参见 OSTimeTick()）。如果每 1/10 秒调用一次 OSTmrSignal()（即 OS_CFG_TMR_TASK_RATE_HZ 设置为 10），dly 指定延迟过期前的 1/10 秒数。请注意，定时器在创建时不会启动。

**period** 指定如果配置为 PERIODIC 模式，定时器重复的周期。使用 ONE-SHOT 模式时，将“period”设置为 0。时间单位取决于调用 OSTmrSignal() 的频率。如果每 1/10 秒调用一次 OSTmrSignal()（即 OS_CFG_TMR_TASK_RATE_HZ 设置为 10），period 指定定时器超时前的 1/10 秒数。

**opt** 用于指定定时器是单次模式还是周期模式：

| 选项 | 描述 |
| :--- | :--- |
| OS_OPT_TMR_ONE_SHOT | 单次模式 |
| OS_OPT_TMR_PERIODIC | 周期模式 |

**p_callback** 是指向函数的指针，该函数在定时器过期时（ONE-SHOT 模式）或每次周期过期时（PERIODIC 模式）执行。NULL 指针表示定时器过期时不执行任何操作。回调函数必须按如下方式声明：

```c
void MyCallback (OS_TMR *ptmr, void *p_arg);
```

调用时，回调将接收定时器的指针以及一个参数（p_callback_arg），该参数可用于指示回调要执行的操作。请注意，用户被允许从回调函数中调用所有与定时器相关的函数（即 OSTmrCreate()、OSTmrDel()、OSTmrStateGet()、OSTmrRemainGet()、OSTmrStart() 和 OSTmrStop()）。

*不要在回调函数中进行阻塞调用。*

**p_callback_arg** 是在定时器过期时（ONE-SHOT 模式）或每次周期过期时（PERIODIC 模式）传递给回调函数的参数。该指针声明为 "void *"，因此可以指向任何数据。

**p_err** 是指向包含此函数返回的错误代码的变量的指针。

- OS_ERR_NONE：如果调用成功。
- OS_ERR_OBJ_CREATED：如果定时器已创建。
- OS_ERR_OBJ_PTR_NULL：如果 `p_tmr` 是 NULL 指针。
- OS_ERR_TMR_INVALID_DLY：如果在 ONE-SHOT 模式下指定了无效延迟。换句话说，在 ONE-SHOT 模式下不允许延迟 0。
- OS_ERR_TMR_INVALID_PERIOD：如果在 PERIODIC 模式下指定了无效周期。在 PERIODIC 模式下不允许周期为 0。
- OS_ERR_TMR_INVALID_OPT：如果未指定有效选项。
- OS_ERR_TMR_ISR：如果从 ISR 中调用此函数。

### 返回值

无。

### 注意/警告

- 不要从 ISR 中调用此函数。
- 定时器在创建时不会启动。要启动定时器，请调用 `OSTmrStart()`。
- 不要在回调函数中进行阻塞调用。
- 保持回调函数尽可能短。

### 示例

```c
OS_TMR CloseDoorTmr;

void Task (void *p_arg)
{
    OS_ERR err;

    (void)p_arg;

    while (DEF_ON) {
        OSTmrCreate(CloseDoorTmr,         /* p_tmr    */
                     "Door close",       /* p_name   */
                     10,                 /* dly      */
                     100,                /* period   */
                     OS_OPT_TMR_PERIODIC,/* opt      */
                     DoorCloseFnct,      /* p_callback */
                     0,                  /* p_callback_arg */
                     &err);              /* p_err    */
        /* Check "err" */
    }
}

void DoorCloseFnct (OS_TMR *p_tmr,
                     void *p_arg)
{
    /* Close the door */
}
```





## A-88 OSTmrDel()

```
CPU_BOOLEAN OSTmrDel(OS_TMR *p_tmr, OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_tmr.c | 仅任务 | OS_CFG_TMR_EN and OS_CFG_TMR_DEL_EN |

OSTmrDel() 允许用户删除一个定时器。如果定时器正在运行，它将先被停止，然后被删除。如果定时器已超时并因此停止，则将直接删除。

由用户决定是否删除未使用的定时器。删除定时器后，请勿再次引用它。

### 参数

- p_tmr 是指向要删除的定时器的指针。
- p_err 是指向错误代码的指针，可以是以下任意值：
  - OS_ERR_NONE 如果定时器已被删除。
  - OS_ERR_OBJ_TYPE 如果用户未传递指向定时器的指针。
  - OS_ERR_TMR_INVALID 如果 p_tmr 是 NULL 指针。
  - OS_ERR_TMR_ISR 此函数从 ISR 中调用，这是不允许的。
  - OS_ERR_TMR_INACTIVE p_tmr 指向一个非活动定时器。换句话说，当指向已删除或未创建的定时器时，会出现此错误。
  - OS_ERR_TMR_INVALID_STATE 定时器处于无效状态。

### 返回值

如果定时器已被删除，则为 DEF_TRUE，否则为 DEF_FALSE。

### 注意/警告

- 检查返回值，以确保从此函数接收的内容有效。
- 请勿从 ISR 中调用此函数。
- 删除定时器时，请勿再次引用它。

### 示例

```
OS_TMR  CloseDoorTmr;

void  Task (void  *p_arg)
{
    OS_ERR   err;
    CPU_BOOLEAN  deleted;

    (void)&p_arg;

    while (DEF_ON) {
        deleted = OSTmrDel(&CloseDoorTmr,
                               &err);
        /* Check "err" */
    }
}
```

## A-89 OSTmrRemainGet()

```
OS_TICK OSTmrRemainGet(OS_TMR *p_tmr,
OS_ERR *p_err);
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_tmr.c | 仅任务 | OS_CFG_TMR_EN |

OSTmrRemainGet() 允许用户获取指定定时器的剩余时间（超时前）。返回值取决于定时器任务被信号的频率（以 Hz 为单位，参见 OS_CFG_TMR_TASK_RATE_HZ）。如果 OS_CFG_TMR_TASK_RATE_HZ 设置为 10，则返回值是定时器超时前的 1/10 秒的数量。如果定时器已超时，则返回值为 0。

### 参数

- **p_tmr**: 是指向用户询问的定时器的指针。
- **p_err**: 是指向错误代码的指针，可以是以下任意值：
  - `OS_ERR_NONE`: 如果函数返回了定时器的剩余时间。
  - `OS_ERR_OBJ_TYPE`: 'p_tmr' 未指向定时器。
  - `OS_ERR_TMR_INVALID`: 如果 `p_tmr` 是 NULL 指针。
  - `OS_ERR_TMR_ISR`: 此函数从 ISR 中调用，这是不允许的。
  - `OS_ERR_TMR_INACTIVE`: `p_tmr` 指向一个非活动定时器。换句话说，当指向已删除或未创建的定时器时，会出现此错误。
  - `OS_ERR_TMR_INVALID_STATE`: 定时器处于无效状态。

### 返回值

定时器的剩余时间。返回值取决于定时器任务被信号的频率（以 Hz 为单位，参见 OS_CFG_TMR_TASK_RATE_HZ）。如果 OS_CFG_TMR_TASK_RATE_HZ 设置为 10，则返回值是定时器超时前的 1/10 秒的数量。如果指定了无效定时器，则返回值将为 0。如果定时器已过期，则返回值将为 0。

### 注意/警告

- 检查返回的错误代码，以确保此函数的结果有效。
- 请勿从 ISR 中调用此函数。

### 示例

```
OS_TICK TimeRemainToCloseDoor;
OS_TMR CloseDoorTmr;

void Task (void *p_arg)
{
    OS_ERR err;

    (void)&p_arg;

    while (DEF_ON) {
        TimeRemainToCloseDoor = OSTmrRemainGet(&CloseDoorTmr,
                                               &err);
        /* Check "err" */
    }
}
```

## A-90 OSTmrStart()

```
CPU_BOOLEAN OSTmrStart ( OS_TMR *p_tmr,
             OS_ERR *p_err );
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_tmr.c | 仅任务 | OS_CFG_TMR_EN |

OSTmrStart() 允许用户启动（或重新启动）定时器的倒计时过程。定时器必须先前已创建。

### 参数

**p_tmr** 是指向要启动（或重新启动）的定时器的指针。

**p_err** 是指向错误代码的指针，可以是以下任意值：

- OS_ERR_NONE 如果定时器已启动。
- OS_ERR_OBJ_TYPE 'p_tmr' 未指向定时器。
- OS_ERR_TMR_INVALID 如果 p_tmr 是 NULL 指针。
- OS_ERR_TMR_INACTIVE p_tmr 指向一个非活动定时器。换句话说，如果指向已删除或未创建的定时器，则会发生此错误。
- OS_ERR_TMR_INVALID_STATE 定时器处于无效状态。
- OS_ERR_TMR_ISR 此函数从 ISR 中调用，这是不允许的。

### 返回值

- 如果定时器已启动，则为 DEF_TRUE
- 如果发生错误，则为 DEF_FALSE。

### 注意/警告

- 请勿从 ISR 中调用此函数。
- 定时器必须先前已创建。

### 示例

```
OS_TMR CloseDoorTmr;

void Task (void *p_arg)
{
    OS_ERR err;
    CPU_BOOLEAN status;

    (void)p_arg;

    while (DEF_ON) {
        status = OSTmrStart(&CloseDoorTmr,
                           &err);
        /* Check "err" */
    }
}
```

## A-91 OSTmrStateGet()

```
OS_STATE OSTmrStateGet(OS_TMR *p_tmr, OS_ERR *p_err);
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_tmr.c | 仅任务 | OS_CFG_TMR_EN |

OSTmrStateGet() 允许用户获取定时器的当前状态。定时器可以处于以下四种状态之一：

- OS_TMR_STATE_UNUSED: 定时器未创建
- OS_TMR_STATE_STOPPED: 定时器已创建但尚未启动，或已停止。
- OS_TMR_STATE_COMPLETED: 定时器处于单次模式，且已完成其延迟。
- OS_TMR_STATE_RUNNING: 定时器当前正在运行

### 参数

p_tmr 是指向用户询问的定时器的指针。创建定时器时会返回此指针（参见 OSTmrCreate()）。

p_err 是指向错误代码的指针，可以是以下任意值：

- OS_ERR_NONE: 如果函数返回了定时器的状态。
- OS_ERR_OBJ_TYPE: p_tmr 未指向定时器。
- OS_ERR_TMR_INVALID: 如果 p_tmr 是 NULL 指针。
- OS_ERR_TMR_INVALID_STATE: 定时器处于无效状态。
- OS_ERR_TMR_ISR: 此函数从 ISR 中调用，这是不允许的。

### 返回值

定时器的状态（参见描述）。

### 注意/警告

- 检查返回值，以确保此函数的结果有效。
- 请勿从 ISR 中调用此函数。

### 示例

```
OS_STATE    CloseDoorTmrState;
OS_TMR      CloseDoorTmr;

void Task (void *p_arg)
{
    OS_ERR  err;

    (void)p_arg;

    while (DEF_ON) {
        CloseDoorTmrState = OSTmrStateGet(&CloseDoorTmr,
                                           &err);
        /* Check "err" */
    }
}
```

## A-92 OSTmrStop()

```
CPU_BOOLEAN OSTmrStop (OS_TMR *p_tmr,
                   OS_OPT opt,
                   void *p_callback_arg,
                   OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_tmr.c | 仅任务 | OS_CFG_TMR_EN |

OSTmrStop() 允许用户停止定时器。用户可以在定时器停止时执行其回调函数，并向该回调函数传递与启动定时器时指定的不同参数。这样，回调函数就可以知道定时器已停止，因为可以将回调参数设置为指示此情况（这特定于应用程序）。如果定时器已停止，则不会调用回调函数。

### 参数

- p_tmr 是指向所需定时器的定时器控制块的指针。
- opt 用于指定选项：
  - OS_OPT_TMR_NONE 无选项
  - OS_OPT_TMR_CALLBACK 使用创建定时器时指定的参数运行回调函数。
  - OS_OPT_TMR_CALLBACK_ARG 运行回调函数，但使用在 OSTmrStop() 中传递的参数，而不是创建任务时指定的参数。
- p_callback_arg 是要传递给回调函数的新参数（参见上述选项）。
- p_err 是指向包含此函数返回的错误代码的变量的指针。
  - OS_ERR_NONE 如果调用成功。
  - OS_ERR_OBJ_TYPE 如果 p_tmr 未指向定时器对象。
  - OS_ERR_TMR_INACTIVE 由于定时器处于非活动状态，因此无法停止。





- OS_ERR_TMR_INVALID: 当 p_tmr 参数传递 NULL 指针时。
- OS_ERR_TMR_INVALID_OPT: 如果用户未指定有效选项。
- OS_ERR_TMR_INVALID_STATE: 定时器处于无效状态。
- OS_ERR_TMR_ISR: 如果从 ISR 中调用此函数。
- OS_ERR_TMR_NO_CALLBACK: 如果定时器缺少回调函数。应在创建定时器时指定。
- OS_ERR_TMR_STOPPED: 如果定时器当前已停止。

### RETURNED VALUES

- DEF_TRUE: 如果定时器已停止（即使它已经处于停止状态）。
- DEF_FALSE: 如果发生错误。

### NOTES/WARNINGS

- 检查返回的错误代码，以确保此函数的结果有效。
- 不要从 ISR 中调用此函数。
- 如果定时器已经停止，则不会调用回调函数。

### EXAMPLE

```
OS_TMR  CloseDoorTmr;

void Task (void *p_arg)
{
    OS_ERR  err;

    (void)&p_arg;

    while (DEF_ON) {
        OSTmrStop(&CloseDoorTmr,
                 OS_OPT_OPT_CALLBACK,
                 (void *)0,
                 &err);
        /* Check "err" */
    }
}
```

## A-93 OSVersion()

```
CPU_INT16U OSVersion (OS_ERR *p_err);
```

| 文件 | 调用来源 | 代码启用者 |
|---|---|---|
| os_core.c | 任务或 ISR | N/A |

OSVersion() 获取 µC/OS-III 的当前版本。

### ARGUMENTS

p_err 是指向包含此函数返回的错误代码的变量的指针。
目前，OSVersion() 始终返回：

OS_ERR_NONE

### RETURNED VALUE

版本以 x.yy 乘以 10000 返回。例如，v3.00.00 将作为 30000 返回。

### NOTES/WARNINGS

无

### EXAMPLE

```
void TaskX(void *p_arg)
{
    CPU_INT16U os_version;
    OS_ERR err;

    while (DEF_ON) {
        ;
        os_version = OSVersion(&err); /* Obtain uC/OS-III's version */
        /* Check "err" */
        ;
    }
}
```

# Appendix A

图 B-1 中突出显示的三个 (3) 个文件用于配置 µC/OS-III：OS_CFG.H、OS_TYPE.H 和 OS_CFG_APP.H。

表 B-1 显示了这些文件通常在您的计算机上的位置。

| 文件 | 目录 |
| :--- | :--- |
| OS_CFG.H | \Micrium\Software\uCOS-III\Cfg\Template |
| OS_CFG_APP.H | \Micrium\Software\uCOS-III\Cfg\Template |
| OS_TYPE.H | \Micrium\Software\uCOS-III\Source |

表 B-1 配置文件和目录

- µC/OS-III 配置
  - (1) OS_CFG.H
  - (3) OS_CFG_APP.H

- 应用程序代码
  - APP.C
  - APP.H

- µC/OS-III
  - CPU 无关
  - (2) OS_CFG_APP.C
  - OS_TYPE.H
  - OS_CFG.C
  - OS_DBG.C
  - OS_FLAGS.C
  - OS_MEM.C
  - OS_MUTEX.C
  - OS_MSG.C
  - OS_MUTEX.C
  - OS_PEND_MULTI.C
  - OS_PRIO.C
  - OS_Q.C
  - OS_SEM.C
  - OS_STAT.C
  - OS_TASK.C
  - OS_TICK.C
  - OS_TIME.C
  - OS_TMR.C
  - OS.H

- µC/LIB
  - 库
  - LIB_ASCII.C
  - LIB_ASCII.H
  - LIB_DEF.H
  - LIB_MATH.C
  - LIB_MATH.H
  - LIB_MEM_A.ASM
  - LIB_MEM.C
  - LIB_MEMA.H
  - LIB_STR.C
  - LIB_STR.H

- µC/OS-III
  - CPU 特定
  - OS_CPU.H
  - OS_CPU_A.ASM
  - OS_CPU_C.C

- µC/CPU
  - CPU 特定
  - CPU.H
  - CPU_A.ASM
  - CPU_CORE.C

- BSP
  - 板级支持包
  - BSP.C
  - BSP.H

- CPU
  - *.C
  - *.H

软件/固件

硬件

### CPU

### 定时器

### 中断控制器

### FB-1(1) µC/OS-III 功能 (OS_CFG.H):

OS_CFG.H 用于确定应用程序（即产品）所需的 µC/OS-III 功能。具体来说，此文件允许用户确定是否要包含信号量、互斥量、事件标志、运行时参数检查等。如果以可链接目标文件形式提供 µC/OS-III，则可用功能预先确定。

如果使用预编译的 µC/OS-III 库，请确保使用构建该库时所用的相同 OS_CFG.H 文件，以便所有数据类型正确匹配。

### FB-1(2) µC/OS-III 数据类型 (OS_TYPE.H):

OS_TYPE.H 建立构建应用程序时使用的 µC/OS-III 特定数据类型。它指定用于表示任务优先级的变量大小、信号量计数的大小等。此文件包含 µC/OS-III 的推荐数据类型，但可以更改这些类型以更好地利用 CPU 的原生字大小。例如，在某些 32 位 CPU 上，为性能考虑，将布尔变量声明为 32 位值更好，尽管 8 位数量更节省空间（假设性能比占用空间更重要）。

移植开发人员通常做出这些决策，因为更改文件内容需要深入了解 CPU，最重要的是，数据大小如何影响 µC/OS-III。

如果使用预编译的 µC/OS-III 库，请确保使用构建该库时所用的相同 OS_TYPE.H 文件，以便所有数据类型正确匹配。

### FB-1(3) µC/OS-III 堆栈、池和其他数据大小 (OS_CFG_APP.H):

即使以可链接目标文件形式提供 µC/OS-III，也可以通过 OS_CFG_APP.H 中的 #define 常量在应用程序级别配置 µC/OS-III。这些 #define 允许用户指定所有 µC/OS-III 内部任务的堆栈大小：空闲任务、统计任务、时钟任务、定时器任务和 ISR 处理程序任务。

OS_CFG_APP.H 还允许用户指定任务优先级（空闲任务除外，因为它始终是最低优先级）、时钟速率、时钟轮大小、定时器轮大小等。

您可以简单地将 OS_CFG_APP.H 复制到项目目录并修改此文件的内容以适应应用程序。修改后，只需重新编译 OS_CFG_APP.C，并将编译器生成的目标文件与其余 µC/OS-III 应用程序链接即可。OS_CFG_APP.C 将 OS_CFG_APP.H 中定义的 #define 常量“映射”到 µC/OS-III 在初始化时使用的变量（放置在代码空间，即 ROM）中。此过程是允许以可链接目标文件形式使用 µC/OS-III 所必需的。µC/OS-III 许可证持有者将拥有 µC/OS-III 的完整源代码。

三个配置文件的内容将在以下部分中描述。

## B-1 µC/OS-III 功能 (OS_CFG.H)

编译时配置允许用户确定要启用哪些功能以及哪些功能不需要。这假设用户拥有 µC/OS-III 源代码。通过编译时配置，可以通过仅启用所需功能来减少 µC/OS-III（即其占用空间）的代码和数据大小。

编译时配置通过在应用程序预期提供的名为 OS_CFG.H 的文件中设置若干 #define 常量来实现。拥有 µC/OS-III 完整源代码时，只需将 OS_CFG.H 复制到应用程序目录并更改复制的文件以满足应用程序的要求即可。这样，OS_CFG.H 无需从头开始重新创建。

编译时配置 #define 如下按字母顺序列出，并且不一定按此顺序出现在 OS_CFG.H 中。

### OS_CFG_APP_HOOKS_EN

当设置为 1 时，此 #define 指定可以从 µC/OS-III 的钩子中调用应用程序定义的钩子。这允许应用程序代码扩展 µC/OS-III 的功能。具体来说：

| µC/OS-III 钩子 ... | 通过...调用应用程序定义的钩子 |
|---|---|
| OSIdleTaskHook() | OS_AppIdleTaskHookPtr |
| OSInitHook() | 无 |
| OSStatTaskHook() | OS_AppStatTaskHookPtr |
| OSTaskCreateHook() | OS_AppTaskCreateHookPtr |
| OSTaskDelHook() | OS_AppTaskDelHookPtr |
| OSTaskReturnHook() | OS_AppTaskReturnHookPtr |
| OSTaskSwHook() | OS_AppTaskSwHookPtr |
| OSTimeTickHook() | OS_AppTimeTickHookPtr |

应用程序钩子函数可以如下面的代码所示声明。

```
void App_OS_TaskCreateHook (OS_CB *p_tcb)
{
    /* Your code here */
}

void App_OS_TaskDelHook (OS_CB *p_tcb)
{
    /* Your code here */
}

void App_OS_TaskReturnHook (OS_CB *p_tcb)
{
    /* Your code here */
}

void App_OS_IdleTaskHook (void)
{
    /* Your code here */
}

void App_OS_StatTaskHook (void)
{
    /* Your code here */
}

void App_OS_TaskSwHook (void)
{
    /* Your code here */
}

void App_OS_TimeTickHook (void)
{
    /* Your code here */
}
```

用户还需要设置指针的值，使其指向适当的函数，如下所示。指针不必在 main() 中设置，但在调用 OSInit() 后设置它们。





```
void main (void)
{
    OS_ERR err;

    OSInit(&err);

    ;

    OS_AppTaskCreateHookPtr = (OS_APP_HOOK_TCB) App_OS_TaskCreateHook;
    OS_AppTaskDelHookPtr    = (OS_APP_HOOK_TCB) App_OS_TaskDelHook;
    OS_AppTaskReturnHookPtr = (OS_APP_HOOK_TCB) App_OS_TaskReturnHook;
    OS_AppIdleTaskIdleHookPtr = (OS_APP_HOOK_VOID)App_OS_IdleTaskIdleHook;
    OS_AppStatTaskIdleHookPtr = (OS_APP_HOOK_VOID)App_OS_StatTaskIdleHook;
    OS_AppTaskSwHookPtr     = (OS_APP_HOOK_VOID)App_OS_TaskSwHook;
    OS_AppTimeTickHookPtr   = (OS_APP_HOOK_VOID)App_OS_TimeTickHook;

    ;

    OSStart(&err);
}
```

请注意，并非每个钩子函数都需要定义，只需定义用户希望放置在应用程序代码中的那些函数。

另外，如果您不打算通过这些应用程序钩子扩展 µC/OS-III 的钩子，请将 OS_CFG_APP_HOOKS_EN 设置为 0 以节省 RAM（即指针）。

## OS_CFG_ARG_CHK_EN

OS_CFG_ARG_CHK_EN 决定用户是否希望 µC/OS-III 的大多数函数执行参数检查。当设置为 1 时，µC/OS-III 确保传递给函数的指针非 NULL、传递的参数在允许范围内、选项有效，等等。当设置为 0 时，OS_CFG_ARG_CHK_EN 会减少 µC/OS-III 所需的代码空间和处理时间。如果您确定参数正确，请将 OS_CFG_ARG_CHK_EN 设置为 0。

µC/OS-III 在 40 多个函数中执行参数检查。因此，通过禁用此检查，您可以节省几百字节的代码空间。但是，在确定代码可信之前，请始终启用参数检查。

## OS_CFG_CALLED_FROM_ISR_CHK_EN

OS_CFG_CALLED_FROM_ISR_CHK_EN 决定 µC/OS-III 的大多数函数是否确认该函数未从 ISR 调用。换句话说，µC/OS-III 的大多数函数应由任务级代码调用，但“post”类型函数除外（这些函数也可以从 ISR 调用）。通过将此 #define 设置为 1，µC/OS-III 将确保仅应由任务调用的函数不会被 ISR 调用。强烈建议将此 #define 设置为 1，直到绝对确定代码行为正确且任务级函数始终从任务调用。将此 #define 设置为 0 可以节省代码空间，当然也能节省处理时间。

µC/OS-III 在大约 50 个函数中执行此检查。因此，通过禁用此检查，您可以节省几百字节的代码空间。

## OS_CFG_DBG_EN

当设置为 1 时，此 #define 会添加位于 OS_DBG.C 中的 ROM 常量，以帮助支持内核感知调试器。具体来说，调试器可以查询若干个命名的 ROM 变量，以了解编译选项。例如，调试器可以查明 OS_TCB 的大小、µC/OS-III 的版本号、事件标志组（OS_FLAG_GRP）的大小，以及更多内容。

## OS_CFG_FLAG_EN

OS_CFG_FLAG_EN 在设置为 1 时启用，或在设置为 0 时禁用事件标志服务和数据结构的代码生成。当应用程序不需要事件标志时，这会减少所需的代码和数据空间。当 OS_CFG_FLAG_EN 设置为 0 时，无需启用或禁用本节中的任何其他 OS_CFG_FLAG_XXX #define 常量。

## OS_CFG_FLAG_DEL_EN

OS_CFG_FLAG_DEL_EN 在设置为 1 时启用，或在设置为 0 时禁用函数 OSFlagDel() 的代码生成。

## OS_CFG_FLAG_MODE_CLR_EN

OS_CFG_FLAG_MODE_CLR_EN 在设置为 1 时启用，或在设置为 0 时禁用用于等待事件标志为 0 而非 1 的代码生成。通常，等待事件标志被置位。但是，用户也可能希望等待事件标志被清除，在这种情况下，请启用此选项。

## OS_CFG_FLAG_PEND_ABORT_EN

OS_CFG_FLAG_PEND_ABORT_EN 在设置为 1 时启用，或在设置为 0 时禁用函数 OSFlagPendAbort() 的代码生成。

## OS_CFG_ISR_POST_DEFERRED_EN

当设置为 1 时，OS_CFG_ISR_POST_DEFERRED_EN 会降低中断延迟，因为在 µC/OS-III 内大多数关键代码段中不会禁用中断。相反，在处理这些关键代码段期间会锁定调度器。将 OS_CFG_ISR_POST_DEFERRED_EN 设置为 1 的优势是中断延迟较低，但是，ISR 到任务的响应会略高。在启用以下服务时，建议将 OS_CFG_ISR_POST_DEFERRED_EN 设置为 1，因为将此 #define 设置为 0 可能会导致中断延迟过高：

| µC/OS-III 服务 | 由 ... 启用 |
| :--- | :--- |
| 事件标志 | OS_CFG_FLAG_EN |
| 多重 Pend | OS_CFG_PEND_MULTI_EN |
| 带广播的 OS???Post() | |
| 带 OS_OPT_DEL_ALWAYS 的 OS???Del() | |
| OS???PendAbort() | |

需要权衡的是：

OS_CFG_ISR_POST_DEFERRED_EN 设置为 1
中断延迟短，ISR 到任务响应较长。

OS_CFG_ISR_POST_DEFERRED_EN 设置为 0
中断延迟长（参见上表），ISR 到任务响应较短。

## OS_CFG_MEM_EN

OS_CFG_MEM_EN 在设置为 1 时启用，或在设置为 0 时禁用 µC/OS-III 分区内存管理器及其相关数据结构的代码生成。当应用程序不需要使用内存分区时，此功能允许用户减少所需的代码和数据空间。

## OS_CFG_MUTEX_EN

OS_CFG_MUTEX_EN 在设置为 1 时启用，或在设置为 0 时禁用所有互斥信号量服务和数据结构的代码生成。当应用程序不需要使用互斥量时，此功能允许用户减少所需的代码和数据空间。当 OS_CFG_MUTEX_EN 设置为 0 时，无需启用或禁用本节中的任何其他 OS_CFG_MUTEX_XXX #define 常量。

## OS_CFG_MUTEX_DEL_EN

OS_CFG_MUTEX_DEL_EN 在设置为 1 时启用，或在设置为 0 时禁用函数 OSMutexDel() 的代码生成。

## OS_CFG_MUTEX_PEND_ABORT_EN

OS_CFG_MUTEX_PEND_ABORT_EN 在设置为 1 时启用，或在设置为 0 时禁用函数 OSMutexPendAbort() 的代码生成。

## OS_CFG_OBJ_TYPE_CHK_EN

OS_CFG_OBJ_TYPE_CHK_EN 决定 µC/OS-III 的大多数函数是否应检查函数是否正在操作正确的对象。换句话说，如果尝试向信号量发送消息，用户实际上是否传递了信号量对象，还是错误地传递了另一个对象？建议将此 #define 设置为 1，直到绝对确定代码行为正确且用户代码始终指向正确的对象。将此 #define 设置为 0 可以节省代码空间和数据空间。µC/OS-III 对象类型检查会执行近 30 次，通过禁用此检查，可以节省几百字节的代码空间和处理时间。

## OS_CFG_PEND_MULTI_EN

此常量决定是否启用（1）或不启用（0）用于支持对多个事件（即信号量或消息队列）挂起的代码。

## OS_CFG_PRIO_MAX

OS_CFG_PRIO_MAX 指定应用程序中可用的优先级最大数量。将 OS_CFG_PRIO_MAX 指定为用户打算使用的优先级数量，可减少 µC/OS-III 所需的 RAM 量。

在 µC/OS-III 中，当数据类型 OS_PRIO 定义为 CPU_INT08U 时，任务优先级范围可从 0（最高优先级）到最大 255（最低可能优先级）。但是，在 µC/OS-III 中，可用优先级数量没有实际限制。具体来说，如果将 OS_PRIO 定义为 CPU_INT16U，则最多可有 65536 个优先级别。建议将 OS_PRIO 保留为 CPU_INT08U 并仅使用 256 个不同的优先级（即 0..255），这通常足以满足每个应用程序的需求。始终将 OS_CFG_PRIO_MAX 的值设置为 8 的偶数倍（8、16、32、64、128、256 等）。不同优先级的数量越高，µC/OS-III 消耗的 RAM 就越多。

应用程序不能创建优先级数字高于或等于 OS_CFG_PRIO_MAX 的任务。事实上，µC/OS-III 为自己保留了优先级 OS_CFG_PRIO_MAX-1；OS_CFG_PRIO_MAX-1 保留给空闲任务 OS_IdleTask()。此外，不要为应用程序使用优先级 0，因为它由 µC/OS-III 的 ISR 处理程序任务保留。因此，应用程序任务的优先级可以取 1 到 OS_CFG_PRIO_MAX-2 之间的值（包含两端）。

总结一下，应用程序中应避免的优先级有两个：

| 优先级 | µC/OS-III 保留用于 ... |
| :--- | :--- |
| 0 | ISR 处理程序任务 (OS_IntQTask()) |
| 1 | 保留 |
| 2 | 保留 |
| OS_CFG_PRIO_MAX-2 | 保留 |
| OS_CFG_PRIO_MAX-1 | 空闲任务 (OS_IdleTask()) |

## OS_CFG_Q_EN

OS_CFG_Q_EN 在设置为 1 时启用，或在设置为 0 时禁用消息队列服务和数据结构的代码生成。当应用程序不需要使用消息队列时，这会减少所需的代码空间。当 OS_CFG_Q_EN 设置为 0 时，不要启用或禁用本节中的任何其他 OS_CFG_Q_XXX #define 常量。

## OS_CFG_Q_DEL_EN

OS_CFG_Q_DEL_EN 在设置为 1 时启用，或在设置为 0 时禁用函数 OSQDel() 的代码生成。





### OS_CFG_Q_FLUSH_EN

OS_CFG_Q_FLUSH_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSQFlush() 的代码生成。

### OS_CFG_Q_PEND_ABORT_EN

OS_CFG_Q_PEND_ABORT_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSPendAbort() 的代码生成。

### OS_CFG_SCHED_LOCK_TIME_MEAS_EN

该常量启用（设置为 1 时）或禁用（设置为 0 时）用于测量调度器被锁定时间的代码生成。在确定任务延迟时这很有用。

### OS_CFG_SCHED_ROUND_ROBIN_EN

该常量启用（设置为 1 时）或禁用（设置为 0 时）µC/OS-III 时间片轮转功能的代码生成。

### OS_CFG_SEM_EN

OS_CFG_SEM_EN 启用（设置为 1 时）或禁用（设置为 0 时）信号量管理器及其相关数据结构的代码生成。当应用程序不需要使用信号量时，这将减少所需的代码和数据空间。当 OS_CFG_SEM_EN 设置为 0 时，无需启用或禁用本节中任何其他 OS_CFG_SEM_XXX #define 常量。

### OS_CFG_SEM_DEL_EN

OS_CFG_SEM_DEL_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSSemDel() 的代码生成。

### OS_CFG_SEM_PEND_ABORT_EN

OS_CFG_SEM_PEND_ABORT_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSSemPendAbort() 的代码生成。

### OS_CFG_SEM_SET_EN

OS_CFG_SEM_SET_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSSemSet() 的代码生成。

### OS_CFG_STAT_TASK_EN

OS_CFG_STAT_TASK_EN 指定是否启用 µC/OS-III 的统计任务及其初始化函数。当设置为 1 时，将启用统计任务 OS_StatTask() 和统计任务初始化函数。OS_StatTask() 计算应用程序的 CPU 使用率、每个任务的栈使用量、每个任务在运行时的 CPU 使用率等。

启用后，OS_StatTask() 以 OS_CFG_STAT_TASK_RATE_HZ 的速率执行（参见 OS_CFG_APP.H），并计算 OSStatTaskCPUUsage 的值，该变量包含应用程序使用的 CPU 百分比。OS_StatTask() 每次执行时都会调用 OSStatTaskHook()，以便用户根据需要添加自己的统计信息。有关统计任务的详细信息，请参见 OS_STAT.C。OS_StatTask() 的优先级可由应用程序代码配置（参见 OS_CFG_APP.H）。

当 #define OS_CFG_STAT_TASK_STK_CHK_EN 设置为 1 时，OS_StatTask() 还会计算创建的每个任务的栈使用量。在这种情况下，OS_StatTask() 为每个任务调用 OSStatTaskStkChk()，结果存储在任务的 TCB 中。任务 TCB 的 .StkFree 和 .StkUsed 字段分别表示空闲空间（以字节为单位）和已用空间。

当声明 OS_CFG_STAT_TASK_EN 时（参见 OS.H）。当然，当不启用统计任务时，这将减少 µC/OS-III 所需的 RAM 量。当将 OS_CFG_STAT_TASK_EN 设置为 1 时，统计信息将以 OS_CFG_STAT_TASK_RATE_HZ 的速率确定（参见 OS_CFG_APP.H）。

### OS_CFG_STAT_TASK_STK_CHK_EN

该常量允许统计任务为每个创建的任务调用 OSStatTaskStkChk()。要实现此功能，OS_CFG_STAT_TASK_EN 需要设置为 1（即，需要启用统计任务）。但是，可以从任务中调用 OSStatTaskStkChk() 以获取有关任务的此信息。

### OS_CFG_STK_SIZE_MIN

此 #define 指定每个任务的最小栈大小（以 CPU_STK 元素为单位）。µC/OS-III 使用此设置来验证在创建每个任务时是否提供了足够的栈空间。假设处理器的完整上下文由 16 个 32 位寄存器组成。另外，假设 CPU_STK 声明为 CPU_INT32U 类型，最低限度，将 OS_CFG_STK_SIZE_MIN 设置为 16。但是，不为局部变量、函数调用返回以及可能的嵌套 ISR 预留存储空间是非常不明智的。请参阅所使用处理器的“移植”部分，了解如何设置此最小值。同样，这是一种保障措施，用于确保任务栈有足够的栈空间。

### OS_CFG_TASK_CHANGE_PRIO_EN

OS_CFG_TASK_CHANGE_PRIO_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTaskChangePrio() 的代码生成。

### OS_CFG_TASK_DEL_EN

OS_CFG_TASK_DEL_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTaskDel() 的代码生成。

### OS_CFG_TASK_Q_EN

OS_CFG_TASK_Q_EN 启用（设置为 1 时）或禁用（设置为 0 时）用于直接向任务和 ISR 发送和接收消息的 OSTaskQXXXX() 函数的代码生成。与使用消息队列发送消息相比，直接向任务发送消息更高效，因为发送到任务的消息没有关联的挂起列表。

### OS_CFG_TASK_Q_PEND_ABORT_EN

OS_CFG_TASK_Q_PEND_ABORT_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTaskQPendAbort() 的代码生成。

### OS_CFG_TASK_PROFILE_EN

该常量允许在每个任务的 OS_TCB 中分配变量以保存每个任务的性能数据。如果 OS_CFG_TASK_PROFILE_EN 设置为 1，每个任务都将有一个变量来跟踪任务被切换到的次数、任务执行时间、任务相对于其他任务的 CPU 使用率百分比等。此功能提供的信息在调试时非常有用，但需要额外的 RAM。

### OS_CFG_TASK_REG_TBL_SIZE

该常量允许每个任务具有任务上下文变量。使用任务变量存储“errno”、任务标识符和其他任务特定值等元素。任务包含的变量数量由该常量设置。每个变量由 0 到 OS_CFG_TASK_REG_TBL_SIZE-1 的唯一标识符标识。此外，每个变量都声明为具有 OS_REG 数据类型（参见 OS_TYPE.H）。如果 OS_REG 是 CPU_INT08U，则此表中的所有变量均为该类型。

### OS_CFG_TASK_SEM_PEND_ABORT_EN

OS_CFG_TASK_SEM_PEND_ABORT_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTaskSemPendAbort() 的代码生成。

### OS_CFG_TASK_SUSPEND_EN

OS_CFG_TASK_SUSPEND_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTaskSuspend() 和 OSTaskResume() 的代码生成，分别允许应用程序显式挂起和恢复任务。在调试时，挂起和恢复任务非常有用，尤其是在运行时通过终端接口调用这些函数时。

### OS_CFG_TIME_DLY_HMSM_EN

OS_CFG_TIME_DLY_HMSM_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTimeDlyHMSM() 的代码生成，该函数用于将任务延迟指定的小时数、分钟数、秒数和毫秒数。

### OS_CFG_TIME_DLY_RESUME_EN

OS_CFG_TIME_DLY_RESUME_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTimeDlyResume() 的代码生成。

### OS_CFG_TMR_EN

启用（设置为 1 时）或禁用（设置为 0 时）计时器管理服务的代码生成。

### OS_CFG_TMR_DEL_EN

OS_CFG_TMR_DEL_EN 启用（设置为 1 时）或禁用（设置为 0 时）函数 OSTmrDel() 的代码生成。

## B-2 数据类型 (OS_TYPE.H)

OS_TYPE.H 包含 µC/OS-III 使用的数据类型，仅应由 µC/OS-III 移植的实现者修改。如果用户只能访问已编译的 µC/OS-III 库或目标代码，请确保使用用于编译库的相同 OS_TYPE.H，以便使用 µC/OS-III。当然，如果可以同时访问移植和 µC/OS-III 的源代码，则可以修改 OS_TYPE.H 的内容。但是，了解所更改的每个数据类型将如何影响基于 µC/OS-III 的应用程序的运行非常重要。

修改 OS_TYPE.H 的原因是处理器可能更适合特定的字长。例如，16 位处理器在操作 16 位值时可能更高效，而 32 位处理器更适合处理 32 位值，即使代价是额外的 RAM。换句话说，用户可能需要在处理器性能和 RAM 占用之间进行选择。

如果更改“任何”数据类型，请将 OS_TYPE.H 复制到项目目录并修改该文件（而不是随 µC/OS-III 发行版提供的原始 OS_TYPE.H）。当然，要更改数据类型，用户必须拥有 µC/OS-III 的完整源代码，并使用新数据类型重新编译所有代码。

推荐的数据类型大小在 OS_TYPE.H 的注释中指定。

## B-3 µC/OS-III 栈、池和其他 (OS_CFG_APP.H)

µC/OS-III 允许用户配置空闲任务栈、统计任务栈、消息池、滴答轮、定时器轮、调试表等的大小。这是通过 OS_CFG_APP.H 完成的。

### OS_CFG_TASK_STK_LIMIT_PCT_EMPTY

此 #define 设置空闲、统计、滴答、中断队列处理程序和定时器任务栈的栈限位位置（以空百分比表示）。换句话说，是在栈为空之前留出的空间量。例如，如果栈包含 1000 个 CPU_STK 条目，并且用户将 OS_CFG_TASK_STK_LIMIT_PCT_EMPTY 声明为 10，则当栈达到 90% 已用（即 10% 空闲）时，将设置栈限位。

如果处理器的栈从高内存向低内存增长，则限位将设置在栈的“基地址”方向，即更接近栈的元素 0。

如果所使用的处理器不提供自动栈限位检查，请将 #define 设置为 0。

### OS_CFG_IDLE_TASK_STK_SIZE

此 #define 按如下方式设置空闲任务的栈大小：

```
CPU_STK OSCfg_IdleTaskStk[OS_CFG_IDLE_TASK_STK_SIZE];
```

注意，栈大小需要至少大于 OS_CFG_STK_SIZE_MIN。





### OS_CFG_INT_Q_SIZE

如果 `OS_CFG_ISR_POST_DEFERRED_EN` 设置为 1（参见 `OS_CFG.H`），则此 `#define` 指定可以放入中断队列的条目数。该队列的大小取决于 ISR 处理程序任务处理中断所需时间内可能发生的中断数量。大小还取决于是否允许中断嵌套。一个良好的起点是大约 10 个条目。

### OS_CFG_INT_Q_TASK_STK_SIZE

如果 `OS_CFG_ISR_POST_DEFERRED_EN` 设置为 1（参见 `OS_CFG.H`），则此 `#define` 按如下方式设置 ISR 处理程序任务的堆栈大小：

```
CPU_STK OSCfgIntQTaskStk[OS_CFG_INT_Q_TASK_STK_SIZE];
```

请注意，堆栈大小需要至少大于 `OS_CFG_STK_SIZE_MIN`。

### OS_CFG_ISR_STK_SIZE

这指定了 µC/OS-III 的中断堆栈大小（以 `CPU_STK` 元素为单位，参见 `OS_TYPE.H`）。请注意，堆栈大小需要容纳最坏情况下的中断嵌套，假设处理器支持中断嵌套。

### OS_CFG_MSG_POOL_SIZE

此条目指定 `OS_MSG` 池中可用的 `OS_MSG` 数量。大小以 `OS_MSG` 元素的数量指定。消息池在 `OS_CFG_APP.C` 中按如下方式声明：

```
OS_MSG OSCfgMsgPool[OS_CFG_MSG_POOL_SIZE];
```

### OS_CFG_STAT_TASK_PRIO

此 `#define` 允许用户指定分配给 µC/OS-III 统计任务的优先级。建议将此任务设置为非常低的优先级，甚至可能是仅高于空闲任务一个优先级，即 `OS_CFG_PRIO_MAX-2`。

### OS_CFG_STAT_TASK_RATE_HZ

此 `#define` 定义统计任务的执行速率（以 Hz 为单位）。建议将此速率设置为时钟速率的整数倍（参见 `OS_CFG_TICK_RATE_HZ`）。

### OS_CFG_STAT_TASK_STK_SIZE

此 #define 按如下方式设置统计任务的堆栈大小：

```
CPU_STK OSCfg_StatTaskStk[OS_CFG_STAT_TASK_STK_SIZE];
```

请注意，堆栈大小需要至少大于 `OS_CFG_STK_SIZE_MIN`。

### OS_CFG_TICK_RATE_HZ

此 #define 指定 µC/OS-III 时钟中断的速率（以 Hertz 为单位）。时钟速率应设置在 10 到 1000 Hz 之间。速率越高，对处理器造成的开销越大。所需速率取决于时间延迟和超时所需的粒度。

### OS_CFG_TICK_TASK_PRIO

此 #define 指定分配给 µC/OS-III 时钟任务的优先级。建议将此任务设置为相当高的优先级，但不需要是最高优先级。分配给此任务的优先级必须大于 0 且小于 `OS_CFG_PRIO_MAX-1`。

### OS_CFG_TICK_TASK_STK_SIZE

此条目指定 µC/OS-III 时钟任务堆栈的大小（以 `CPU_STK` 元素为单位）。请注意，堆栈大小必须至少大于 `OS_CFG_STK_SIZE_MIN`。

### OS_CFG_TICK_WHEEL_SIZE

此 #define 确定 `OSTickWheel[]` 表中的条目数。这个“轮”减少了时钟任务需要更新的任务数量。轮的大小应为应用程序中预期任务数量的一个分数。

此值应为 4 到 1024 之间的数字。任务管理开销在一定程度上由轮的大小决定。大量条目可能会减少时钟管理的开销，但会需要更多 RAM。每个条目都需要一个指针和一个计数器，用于轮的每个“辐条”中的条目数。此计数器通常是一个 16 位值。建议 `OS_CFG_TICK_WHEEL_SIZE` 不要是时钟速率的倍数。如果应用程序有许多任务，建议使用较大的轮大小。作为起始值，请使用质数（3、5、7、11、13、17、19、23 等）。

### OS_CFG_TMR_TASK_PRIO

此 #define 允许用户指定分配给 µC/OS-III 定时器任务的优先级。建议将此任务设置为中低优先级，具体取决于定时器任务执行的速度（参见 `OS_CFG_TMR_TASK_RATE_HZ`）、应用程序中运行的定时器数量以及定时器轮的大小等。分配给此任务的优先级必须大于 0 且小于 `OS_CFG_PRIO_MAX-1`。

从以下简单规则开始：

- 定时器速率越快，分配给此任务的优先级越高。
- 定时器轮大小越大，分配给此任务的优先级越高。
- 系统中定时器数量越多，优先级越低。

换句话说：

| 高定时器速率 | 更高优先级 |
| --- | --- |
| 大定时器轮大小 | 更高优先级 |
| 大量定时器 | 更低优先级 |

### OS_CFG_TMR_TASK_RATE_HZ

此 #define 指定 µC/OS-III 定时器任务的速率（以 Hertz 为单位）。定时器任务速率通常应设置为 10 Hz。但是，定时器可以以更快的速度运行，代价是更高的处理器开销。请注意，`OS_CFG_TMR_TASK_RATE_HZ` 必须是 `OS_CFG_TICK_TASK_RATE_HZ` 的整数倍。换句话说，如果将 `OS_CFG_TICK_TASK_RATE_HZ` 设置为 1000，请勿将 `OS_CFG_TMR_TASK_RATE_HZ` 设置为 11，因为每次定时器更新需要 90.91 个时钟，而 90.91 不是整数倍。在此示例中，请使用大约 10 Hz。

### OS_CFG_TMR_TASK_STK_SIZE

此 #define 按如下方式设置定时器任务的堆栈大小：

```
CPU_STK OSCfg_TmrTaskStk[OS_CFG_TMR_TASK_STK_SIZE];
```

请注意，堆栈大小需要至少大于 `OS_CFG_STK_SIZE_MIN`。

### OS_CFG_TMR_WHEEL_SIZE

定时器使用旋转轮机制进行更新。这个“轮”减少了定时器管理器任务需要更新的定时器数量。轮的大小应为应用程序中定时器数量的一个分数。

此值应为 4 到 1024 之间的数字。定时器管理开销在一定程度上由轮的大小决定。大量条目可能会减少定时器管理的开销，但会需要更多 RAM。每个条目都需要一个指针和一个计数器，用于轮的每个“辐条”中的条目数。此计数器通常是一个 16 位值。建议此值不要是时钟速率的倍数。如果应用程序有许多定时器，建议使用较大的轮大小。作为起始值，请使用质数（3、5、7、11、13、17、19、23 等）。

# 从 µC/OS-II 迁移到 µC/OS-III

µC/OS-III 是一个完全新的实时内核，其根源在于 µC/OS-II。µC/OS-II 应用程序编程接口（API）函数名称的部分内容相同，但传递给函数的参数在某些地方已发生重大变化。

附录 C 解释了两个实时内核之间的几个差异。但是，访问 µC/OS-II 和 µC/OS-III 源文件最能突出差异。

表 C-1 是 µC/OS-II 和 µC/OS-III 的功能比较图表。

| 功能 | µC/OS-II | µC/OS-III |
| :--- | :--- | :--- |
| 推出年份 | 1998/2002 | 2009 |
| 图书 | 是 | 是 |
| 源代码可用（仅限许可证持有者） | 是 | 是 |
| 抢占式多任务 | 是 | 是 |
| 最大任务数 | 255 | 无限 |
| 每个优先级的任务数 | 1 | 无限 |
| 轮询调度 | 否 | 是 |
| 信号量 | 是 | 是 |
| 互斥信号量（可嵌套） | 是 | 是 |
| 事件标志 | 是 | 是 |
| 消息邮箱（不需要） | 是 | 否 |
| 消息队列 | 是 | 是 |
| 固定大小内存管理 | 是 | 是 |
| 无需信号量即可向任务发送信号 | 否 | 是 |
| 无需消息队列即可向任务发送消息 | 否 | 是 |
| 软件定时器 | 是 | 是 |
| 任务挂起/恢复（可嵌套） | 是 | 是 |
| 死锁预防 | 是 | 是 |
| 可扩展 | 是 | 是 |
| 代码占用空间 | 6K 到 26K | 6K 到 20K |
| 数据占用空间 | 1K+ | 1K+ |
| 可 ROM 化 | 是 | 是 |
| 运行时可配置 | 否 | 是 |
| 编译时可配置 | 是 | 是 |
| 每个内核对象的 ASCII 名称 | 是 | 是 |
| 中断延迟 | 1200– | < 1000– |
| 等待多个对象 | 是 | 是 |
| 任务寄存器 | 是 | 是 |
| 内置性能测量 | 有限 | 广泛 |
| 用户可定义的钩子函数 | 是 | 是 |
| 发布时的时间戳 | 否 | 是 |
| 内置内核感知支持 | 是 | 是 |
| 可优化的汇编语言调度器 | 否 | 是 |
| 任务级时钟处理 | 否 | 是 |
| 源代码可用 | 是 | 是 |
| 服务数量 | ~90 | ~70 |
| MISRA-C:1998（除 5 条规则外） | 是 | N/A |
| MISRA-C:2004（除 5 条规则外） | 否 | 是 |
| DO178B Level A 和 EUROCAE ED-12B | 是 | 进行中 |
| 医疗 FDA 上市前通知 (510(k)) 和上市前批准 (PMA) | 是 | 进行中 |
| 交通和核系统的 SIL3/SIL4 IEC | 是 | 进行中 |
| IEC-61508 | 是 | 进行中 |

表 C-1 µC/OS-II 和 µC/OS-III 功能比较图表





## C-1 源文件名和内容的差异

表 C-2 显示了两个内核使用的源文件。请注意，少数文件具有相同或相似的名称。尽管 µC/OS-III 有更多源文件，但完整配置的最终编译占用空间实际上更小。

| µC/OS-II | µC/OS-III | Note |
| :--- | :--- | :--- |
| | OS_APP_HOOKS.C | (1) |
| | OS_CFG_APP.C | (2) |
| | OS_CFG_APP.H | (3) |
| OS_CFG_R.H | OS_CFG.H | (4) |
| OS_CORE.C | OS_CORE.C | |
| OS_CPU.H | OS_CPU.H | (5) |
| OS_CPU_A.ASM | OS_CPU_A.ASM | (5) |
| OS_CPU_C.C | OS_CPU_C.C | (5) |
| OS_DBG_R.C | OS_DBG.C | (6) |
| OS_FLAG.C | OS_FLAG.C | |
| | OS_INT.C | (7) |
| | OS_PEND_MULTI.C | (8) |
| | OS_PRIO.C | (9) |
| OS_MBOX.C | | (10) |
| OS_MEM.C | OS_MEM.C | |
| | OS_MSG.C | (11) |
| OS_MUTEX.C | OS_MUTEX.C | |
| OS_Q.C | OS_Q.C | |
| OS_SEM.C | OS_SEM.C | |
| | OS_STAT.C | (12) |
| OS_TASK.C | OS_TASK.C | |
| OS_TIME.C | OS_TIME.C | |
| OS_TMR.C | OS_TMR.C | |
| | OS_VAR.C | (13) |
| | OS_TYPE.H | (14) |
| UCOS_II.H | OS.H | (15) |

- TC-2(1) µC/OS-II 没有此文件，现提供此文件以方便用户添加应用程序钩子。将此文件复制到应用程序目录并编辑文件内容。

- TC-2(2) OS_CFG_APP.C 在 µC/OS-II 中不存在。此文件需要添加到 µC/OS-III 的项目构建中。

- TC-2(3) 在 µC/OS-II 中，所有配置常量都放在 OS_CFG.H 中。在 µC/OS-III 中，部分配置常量放在此文件中，而其他常量在 OS_CFG.H 中。OS_CFG_APP.H 包含特定于应用程序的配置，例如空闲任务堆栈大小、时钟频率等。

- TC-2(4) 在 µC/OS-III 中，OS_CFG.H 保留用于配置内核的某些功能。例如，是否需要任何信号量服务，以及应用程序是否将具有固定大小的内存分区管理？

- TC-2(5) 这些是移植文件，当使用 µC/OS-II 移植作为 µC/OS-III 移植的起点时，少数变量和函数需要更改。

| µC/OS-II 变量更改为 ... | ... 在 µC/OS-III 中 |
|---|---|
| OSIntNesting | OSIntNestingCtr |
| OSTCBCur | OSTCBCurPtr |
| OSTCBHighRdy | OSTCBHighRdyPtr |

| µC/OS-II 函数更改为 ... | ... 在 µC/OS-III 中 |
|---|---|
| OSInitHookBegin() | OSInitHook() |
| OSInitHookEnd() | 不适用 |
| OSTaskStatHook() | OSStatTaskHook() |
| OSTaskIdleHook() | OSIdleTaskHook() |
| OSTCBInitHook() | 不适用 |
| OSTaskStkInit() | OSTaskStkInit() |

OSTaskStkInit() 的名称相同，但此处列出是因为其代码需要稍作更改，因为传递给此函数的几个参数不同。具体来说，不是像在 µC/OS-II 中那样传递栈顶，而是将任务堆栈的基地址和大小传递给 OSTaskStkInit()。

- TC-2(6) 在 µC/OS-III 中，OS_DBG.C 应始终包含在构建中。在 µC/OS-II 中，等效文件 (OS_DBG_R.C) 是可选的。

- TC-2(7) OS_INT.C 包含中断队列处理程序的代码，这是 µC/OS-III 的一项新功能，允许将来自 ISR 的发布调用延迟到任务级处理程序。这样做是为了降低中断延迟（参见第 9 章“中断管理”，第 165 页）。

- TC-2(8) 两个内核都允许任务挂起在多个内核对象上。在 µC/OS-II 中，此代码位于 OS_CORE.C，而在 µC/OS-III 中，代码放在单独的文件中。

- TC-2(9) 确定最高优先级可运行任务的代码在 µC/OS-III 中被隔离并放置在 OS_PRIO.C 中。这允许移植开发人员将此文件替换为汇编语言等效文件，尤其是当所使用的 CPU 支持某些位操作指令和计数前导零 (CLZ) 指令时。

- TC-2(10) µC/OS-II 提供消息邮箱服务。消息邮箱与大小为一的消息队列相同。µC/OS-III 没有这些服务，因为它们可以通过消息队列轻松模拟。

- TC-2(11) 消息队列的消息管理在 µC/OS-III 中被封装在 OS_MSG.C 中。

- TC-2(12) 统计任务及其支持函数已从 OS_CORE.C 提取并放置在 µC/OS-III 的 OS_STAT.C 中。

- TC-2(13) 所有 µC/OS-III 变量都在名为 OS_VAR.C 的文件中实例化。

- TC-2(14) 在 µC/OS-III 中，大多数数据类型的大小更好地适应所使用的 CPU 架构。在 µC/OS-II 中，这些数据类型中的许多的大小是假定的。

- TC-2(15) 在 µC/OS-II 中，主头文件称为 UCOS_II.H。在 µC/OS-III 中，它被重命名为 OS.H。

## C-2 约定更改

从 µC/OS-II 到 µC/OS-III 有许多约定更改。最显著的是使用 CPU 特定的数据类型。表 C-3 显示了两个内核中使用的数据类型之间的差异。

| µC/OS-II (os_cpu.h) | µC/CPU (cpu.h) | 注释 |
| :--- | :--- | :--- |
| BOOLEAN | CPU_BOOLEAN | |
| INT8S | CPU_INT8S | |
| INT8U | CPU_INT8U | |
| INT16S | CPU_INT16S | |
| INT16U | CPU_INT16U | |
| INT32S | CPU_INT32S | |
| INT32U | CPU_INT32U | |
| OS_STK | CPU_OS_STK | (1) |
| OS_CPU_SR | CPU_SR | (2) |
| µC/OS-II (os_cfg.h) | µC/CPU (cpu.h) | |
| OS_STK_GROWTH | CPU_CFG_STK_GROWTH | (3) |

表 C-3 µC/OS-II 与 µC/OS-III 基本数据类型

- TC-3(1) 在 µC/OS-II 中，任务堆栈声明为 OS_STK，现在被 CPU 特定的数据类型 CPU_STK 取代。这两个数据类型是等效的，只不过在 µC/CPU 中定义 CPU 堆栈宽度更有意义。

- TC-3(2) 在 µC/CPU 中声明 CPU 的状态寄存器也很有意义。

- TC-3(3) 堆栈增长（从高到低或从低到高内存）在 µC/CPU 中声明，因为堆栈增长是 CPU 特性而非 OS 特性。

另一项约定更改是使用缩写“cfg”，它代表配置。现在，所有 #define 配置常量和变量都带有“CFG”或“Cfg”缩写，如表 C-4 所示。表 C-4 显示了已从 OS_CFG.H 移至 OS_CFG_APP.H 的配置常量。这样做是因为 µC/OS-III 可在应用程序级别进行配置，而不仅仅是像 µC/OS-II 那样在编译时配置。

| µC/OS-II (OS_CFG.H) | µC/OS-III (OS_CFG_APP.H) | 注释 |
| :--- | :--- | :--- |
| | OS_CFG_MSG_POOL_SIZE | |
| | OS_CFG_ISR_STK_SIZE | |
| | OS_CFG_TASK_STK_LIMIT_PCT_EMPTY | |
| OS_TASK_IDLE_STK_SIZE | OS_CFG_IDLE_TASK_STK_SIZE | |
| | OS_CFG_INT_Q_SIZE | |
| | OS_CFG_INT_Q_TASK_STK_SIZE | |
| | OS_CFG_STAT_TASK_PRIO | |
| | OS_CFG_STAT_TASK_RATE_HZ | |
| OS_TASK_STAT_SIZE | OS_CFG_STAT_TASK_STK_SIZE | |
| OS_TICKS_PER_SEC | OS_CFG_TICK_RATE_HZ | (1) |
| | OS_CFG_TICK_TASK_PRIO | |
| | OS_CFG_TICK_TASK_STK_SIZE | |
| | OS_CFG_TICK_WHEEL_SIZE | |
| | OS_CFG_TMR_TASK_PRIO | |
| OS_TMR_CFG_TICKS_PER_SEC | OS_CFG_TMR_TASK_RATE_HZ | |
| OS_TASK_TMR_STK_SIZE | OS_CFG_TMR_TASK_STK_SIZE | |
| OS_TMR_CFG_WHEEL_SIZE | OS_CFG_TMR_WHEEL_SIZE | |

表 C-4 µC/OS-II 在配置中使用“CFG”

- TC-4(1) µC/OS-II 中非常有用的 OS_TICKS_PER_SEC 在 µC/OS-III 中被重命名为 OS_CFG_TICK_RATE_HZ。“HZ”表示此 #define 表示赫兹（即，每秒的时钟滴答数）。

表 C-5 显示了添加到 OS_CFG.H 的其他配置常量，而几个 µC/OS-II 常量被删除或重命名。

| µC/OS-II (OS_CFG.H) | µC/OS-III (OS_CFG.H) | 注释 |
|---|---|---|
| OS_APP_HOOKS_EN | OS_CFG_APP_HOOKS_EN | |
| OS_ARG_CHK_EN | OS_CFG_ARG_CHK_EN | |
| | OS_CFG_CALLED_FROM_ISR_CHK_EN | |
| OS_DEBUG_EN | OS_CFG_DBG_EN | (1) |
| OS_EVENT_MULTI_EN | OS_CFG_PEND_MULTI_EN | |
| OS_EVENT_NAME_EN | | (2) |
| | OS_CFG_ISR_POST_DEFERRED_EN | |
| OS_MAX_EVENTS | | (3) |
| OS_MAX_FLAGS | | (3) |
| OS_MAX_MEM_PART | | (3) |
| OS_MAX_QS | | (3) |
| OS_MAX_TASKS | | (3) |
| | OS_CFG_OBJ_TYPE_CHK_EN | |
| OS_LOWEST_PRIO | OS_CFG_PRIO_MAX | |
| | OS_CFG_SCHED_ROUND_ROBIN_EN | |
| | OS_CFG_STK_SIZE_MIN | |
| OS_FLAG_EN | OS_CFG_FLAG_EN | |
| OS_FLAG_ACCEPT_EN | | (6) |
| OS_FLAG_DEL_EN | OS_CFG_FLAG_DEL_EN | |
| OS_FLAG_WAIT_CLR_EN | OS_CFG_FLAG_MODE_CLR_EN | |
| OS_FLAG_NAME_EN | | (2) |
| OS_FLAG_NBITS | | (4) |
| OS_FLAG_QUERY_EN | | (5) |
| | OS_CFG_PEND_ABORT_EN | |
| OS_MBOX_EN | | |
| OS_MBOX_ACCEPT_EN | | (6) |





| µC/OS-II (OS_CFG.H) | µC/OS-III (OS_CFG.H) | 备注 |
|---|---|---|
| OS_MBOX_DEL_EN | | |
| OS_MBOX_PEND_ABORT_EN | | |
| OS_MBOX_POST_EN | | |
| OS_MBOX_POST_OPT_EN | | |
| OS_MBOX_QUERY_EN | | (5) |
| OS_MEM_EN | OS_CFG_MEM_EN | |
| OS_MEM_NAME_EN | | (2) |
| OS_MEM_QUERY_EN | | (5) |
| OS_MUTEX_EN | OS_CFG_MUTEX_EN | |
| OS_MUTEX_ACCEPT_EN | | (6) |
| OS_MUTEX_DEL_EN | OS_CFG_MUTEX_DEL_EN | |
| | OS_CFG_MUTEX_PEND_ABORT_EN | |
| OS_MUTEX_QUERY_EN | | (5) |
| OS_Q_EN | OS_CFG_Q_EN | |
| OS_Q_ACCEPT_EN | | (6) |
| OS_Q_DEL_EN | OS_CFG_Q_DEL_EN | |
| OS_Q_FLUSH_EN | OS_CFG_Q_FLUSH_EN | |
| | OS_CFG_Q_PEND_ABORT_EN | |
| OS_Q_POST_EN | | (7) |
| OS_Q_POST_FRONT_EN | | (7) |
| OS_Q_POST_OPT_EN | | (7) |
| OS_Q_QUERY_EN | | (5) |
| OS_SCHED_LOCK_EN | | |
| OS_SEM_EN | OS_CFG_SEM_EN | |
| OS_SEM_ACCEPT_EN | | (6) |
| OS_SEM_DEL_EN | OS_CFG_SEM_DEL_EN | |
| OS_SEM_PEND_ABORT_EN | OS_CFG_SEM_PEND_ABORT_EN | |
| OS_SEM_QUERY_EN | | (5) |
| OS_SEM_SET_EN | OS_CFG_SEM_SET_EN | |
| OS_TASK_STAT_EN | OS_CFG_STAT_TASK_EN | |
| OS_TASK_STK_CHK_EN | OS_CFG_STAT_TASK_STK_CHK_EN | |
| OS_TASK_CHANGE_PRIO_EN | OS_CFG_TASK_CHANGE_PRIO_EN | |
| OS_TASK_CREATE_EN | | |
| OS_TASK_CREATE_EXT_EN | | |
| OS_TASK_DEL_EN | OS_CFG_TASK_DEL_EN | |
| OS_TASK_NAME_EN | | (2) |
| | OS_CFG_TASK_Q_EN | |
| | OS_CFG_TASK_Q_PEND_ABORT_EN | |
| OS_TASK_QUERY_EN | | (5) |
| OS_TASK_PROFILE_EN | OS_CFG_TASK_PROFILE_EN | |
| | OS_CFG_TASK_REG_TBL_SIZE | |
| | OS_CFG_TASK_SUSPEND_ABORT_EN | |
| OS_TASK_SUSPEND_EN | OS_CFG_TASK_SUSPEND_EN | |
| OS_TASK_SW_HOOK_EN | | |
| OS_TICK_STEP_EN | | (8) |
| OS_TIME_DLY_HMSM_EN | OS_CFG_TIME_DLY_HMSM_EN | |
| OS_TIME_DLY_RESUME_EN | OS_CFG_TIME_DLY_RESUME_EN | |
| OS_TIME_GET_SET_EN | | |
| OS_TIME_TICK_HOOK_EN | | |
| OS_TMR_EN | OS_CFG_TMR_EN | |
| OS_TMR_CFG_NAME_EN | | (2) |
| OS_TMR_DEL_EN | OS_CFG_TMR_DEL_EN | |

- **TC-5(1)** DEBUG 被 DBG 替换。

- **TC-5(2)** 在 µC/OS-II 中，所有内核对象在创建后都具有 ASCII 名称。在 µC/OS-III 中，ASCII 名称在创建对象时分配。

- **TC-5(3)** 在 µC/OS-II 中，必须在编译时声明内核对象的最大数量（任务数量、事件标志组数量、消息队列数量等）。在 µC/OS-III 中，所有内核对象在运行时分配，因此不再需要指定这些对象的最大数量。此功能节省了宝贵的 RAM，因为不再需要过度分配对象。

- **TC-5(4)** 在 µC/OS-II 中，事件标志宽度必须通过 `OS_FLAG_NBITS` 在编译时声明。在 µC/OS-III 中，这是通过在 `OS_TYPE.H` 中使用数据类型 `OS_FLAG` 定义宽度（即位数）来实现的。默认值通常为 32 位。

- **TC-5(5)** µC/OS-III 不向应用程序提供查询服务。

- **TC-5(6)** µC/OS-III 不像 µC/OS-II 那样直接提供“accept”函数调用。相反，OS???Pend() 函数提供一个模拟“accept”功能的选项。

- **TC-5(7)** 在 µC/OS-II 中，有多个“post”函数。现在提供的功能已整合到 µC/OS-III 的 OS???Post() 函数中。

- **TC-5(8)** µC/OS-View 功能 `OS_TICK_STEP_EN` 在 µC/OS-III 中不存在，因为 µC/OS-View 是已过时的产品。

## C-3 变量名称更改

µC/OS-II 中的一些变量名称已在 µC/OS-III 中更改，以使其与编码惯例更加一致。重要变量在表 C-6 中显示。

| µC/OS-II (µCOS_II.H) | µC/OS-III (OS.H) | 备注 |
|---|---|---|
| OSTaskCtr | OSTaskCtr | |
| OSCPUUsage | OSStatTaskCPUUsage | (1) |
| OSIdleCtr | OSIdleTaskCtr | |
| OSIdleCtrMax | OSIdleTaskCtrMax | |
| OSIntNesting | OSIntNestingCtr | (2) |
| OSPrioCur | OSPrioCur | |
| OSPrioHighRdy | OSPrioHighRdy | |
| OSRunning | OSRunning | |
| OSSchedNesting | OSSchedLockNestingCtr | (3) |
| | OSSchedLockTimeMax | |
| OSTaskCtr | OSTaskQty | |
| OSTCBCur | OSTCBCurPtr | (4) |
| OSTCBHighRdy | OSTCBHighRdyPtr | (4) |
| OSTime | OSTickCtr | (5) |
| OSTmrTime | OSTmrTickCtr | |

表 C-6 变量命名更改

- TC-6(1) 在 µC/OS-II 中，OSCPUUsage 以百分比格式包含总 CPU 利用率。如果 CPU 有 12% 的时间处于忙碌状态，OSCPUUsage 的值为 12。在 µC/OS-III 中，相同信息由 OSStatTaskCPUUsage 提供。

- TC-6(2) 在 µC/OS-II 中，OSIntNesting 跟踪中断嵌套的数量。µC/OS-III 使用 OSIntNestingCtr。添加了“Ctr”以指示该变量是一个计数器。

- TC-6(3) OSSchedNesting 表示 OSSchedLock() 被调用的次数。µC/OS-III 将此变量重命名为 OSSchedLockNestingCtr，以更好地表示变量的含义。

- TC-6(4) 在 µC/OS-II 中，OSTCBCur 和 OSTCBHighRdy 是指向当前任务的 OS_TCB 以及指向最高优先级且准备运行的任务的 OS_TCB 的指针。在 µC/OS-III 中，通过添加“Ptr”对这些变量重命名，以指示它们是指针。

- TC-6(5) 自上电以来或自上次通过 OSTimeSet() 更改该变量以来的滴答数内部计数器已被重命名，以更好地反映其功能。

## C-4 API 更改

从 µC/OS-II 到 µC/OS-III 最显著的变化发生在 API 中。为了将基于 µC/OS-II 的应用程序移植到 µC/OS-III，有必要更改服务的调用方式。

表 C-7 显示了 µC/OS-III 中处理临界区方式的变化。具体来说，µC/OS-II 定义用于禁用中断的宏，并且它们已移至 µC/CPU，因为它们是 CPU 特定函数。

| µC/OS-II (os_cpu.h) | µC/CPU (cpu.h) | 备注 |
|---|---|---|
| OS_ENTER_CRITICAL() | CPU_CRITICAL_ENTER() | |
| OS_EXIT_CRITICAL() | CPU_CRITICAL_EXIT() | |

表 C-7 变量命名更改

µC/OS-III API 中最大的变化之一是其一致性。事实上，根据所执行的功能，可以推测需要哪些参数以及参数顺序。例如，“*p_err”是指向错误返回变量的指针。当存在时，“*p_err”始终是函数的最后一个参数。在 µC/OS-II 中，错误返回值有时作为“*p_err”返回，有时作为函数的返回值。

### C-4-1 事件标志

表 C-8 显示事件标志管理的 API。

| µC/OS-II (os_flag.c) | µC/OS-III (os_flag.c) | 备注 |
|---|---|---|
| OS_FLAGS OSFlagAccept( OS_FLAG_GRP *pgrp, OS_FLAGS flags, INT8U wait_type, INT8U *perr ); | | (1) |
| OS_FLAG_GRP * OSFlagCreate( OS_FLAGS flags, INT8U *perr ); | void OSFlagCreate( OS_FLAG_GRP *p_grp, CPU_CHAR *p_name, OS_FLAGS flags, OS_ERR *p_err ); | (2) |
| OS_FLAG_GRP * OSFlagDel( OS_FLAG_GRP *pgrp, INT8U opt, INT8U *perr ); | OS_OBJ_QTY OSFlagDel( OS_FLAG_GRP *p_grp, OS_OPT opt, OS_ERR *p_err ); | |
| INT8U OSFlagNameGet( OS_FLAG_GRP *pgrp, INT8U *pname, INT8U *perr ); | | |
| void OSFlagNameSet( OS_FLAG_GRP *pgrp, INT8U *pname, INT8U *perr ); | | (3) |
| OS_FLAGS OSFlagPend( OS_FLAG_GRP *pgrp, OS_FLAGS flags, INT16U wait_type, INT32U timeout, INT8U *perr ); | OS_FLAGS OSFlagPend( OS_FLAG_GRP *p_grp, OS_FLAGS flags, OS_OPT opt, OS_TICK *p_tso, OS_ERR *p_err ); | |
| OS_FLAGS OSFlagPendGetFlagsRdy( void); | OS_FLAGS OSFlagPendGetFlagsRdy( OS_ERR *p_err); | |
| OS_FLAGS OSFlagPost( OS_FLAG_GRP *pGrp, OS_FLAGS flags, INT8U opt, INT8U *perr); | OS_FLAGS OSFlagPost( OS_FLAG_GRP *pGrp, OS_FLAGS flags, OS_OPT opt, OS_ERR *p_err); | |
| OS_FLAGS OSFlagQuery( OS_FLAG_GRP *pGrp, INT8U *perr); | | (4) |

- **TC-8(1)** 在 µC/OS-III 中，没有“accept”API。此功能实际上通过指定 OS_OPT_PEND_NON_BLOCKING 选项内置于 OSFlagPend() 中。

- **TC-8(2)** 在 µC/OS-II 中，OSFlagCreate() 返回 OS_FLAG_GRP 的地址，该地址用作事件标志组的“句柄”。在 µC/OS-III 中，应用程序必须为 OS_FLAG_GRP 分配存储空间，其作用与 OS_EVENT 相同。µC/OS-III 的好处是不需要在编译时预先确定事件标志的数量。

- **TC-8(3)** 在 µC/OS-II 中，用户可以在创建事件标志组后为其分配名称。此功能在 µC/OS-III 中已内置于 OSFlagCreate() 中。

- **TC-8(4)** µC/OS-III 不提供查询服务，因为它们通常很少使用。





## C-4-2 消息邮箱

表 C-9 显示了消息邮箱管理的 API。请注意，µC/OS-III 不直接提供管理消息邮箱的服务。鉴于消息邮箱是大小为一的消息队列，µC/OS-III 可以轻松模拟消息邮箱。

| µC/OS-II (os_mbox.c) | µC/OS-III (os_q.c) | 说明 |
| :--- | :--- | :--- |
| `void * OSMboxAccept( OS_EVENT *pevent);` | | (1) |
| `OS_EVENT * OSMboxCreate( void *pmsg);` | `void OSQCreate( OS_Q *p_q, CPU_CHAR *p_name, OS_MSG_QTY max_qty, OS_ERR *p_err);` | (2) |
| `void * OSMboxDel( OS_EVENT *pevent, INT8U opt, INT8U *perr);` | `OS_OBJ_QTY OSQDel( OS_Q *p_q, OS_OPT opt, OS_ERR *p_err);` | |
| `void * OSMboxPend( OS_EVENT *pevent, INT16U timeout, INT8U *perr);` | `void * OSQPend( OS_Q *p_q, OS_TICK timeout, OS_OPT opt, OS_MSG_SIZE *p_msg_size, CPU_TS *p_ts, OS_ERR *p_err);` | (3) |
| `INT8U OSMboxPostAbort( OS_EVENT *pevent, INT8U opt, INT8U *perr);` | `OS_OBJ_QTY OSQPendAbort( OS_Q *p_q, OS_OPT opt, OS_ERR *p_err);` | |
| `INT8U OSMboxPost( OS_EVENT *pevent, void *pmsg);` | `void OSQPost( OS_Q *p_q, void *p_void, OS_MSG_SIZE msg_size, OS_OPT opt, OS_ERR *p_err);` | (4) |
| `INT8U OSMboxPostOpt( OS_EVENT *pevent, void *pmsg, INT8U opt);` | | (4) |
| `INT8U OSMboxQuery( OS_EVENT *pevent, OS_MBOX_DATA *p_mbox_data);` | | (5) |

表 C-9 消息邮箱 API

- TC-9(1) 在 µC/OS-III 中，没有 “accept” API，因为该功能通过指定 OS_OPT_PEND_NON_BLOCKING 选项已内置于 OSQPend() 中。

- TC-9(2) 在 µC/OS-II 中，OSMboxCreate() 返回 OS_EVENT 的地址，该地址用作消息邮箱的 “句柄”。在 µC/OS-III 中，应用程序必须为 OS_Q 分配存储空间，其作用与 OS_EVENT 相同。µC/OS-III 的好处是无需在编译时预先确定消息队列的数量。

- TC-9(3) µC/OS-III 返回关于已接收消息的附加信息。具体来说，发送方指定消息的大小，同时会获取当前时间戳的快照并将其作为消息的一部分存储。因此，消息接收方知道消息是在何时发送的。

- TC-9(4) 在 µC/OS-III 中，OSQPost() 提供了若干选项，用以替代 µC/OS-II 中提供的两个 post 函数。

- TC-9(5) µC/OS-III 不提供查询服务，因为它们很少被使用。

## C-4-3 内存管理

表 C-10 显示了内存管理 API 的差异。

| µC/OS-II (os_memx.c) | µC/OS-III (os_memx.c) | 说明 |
| :--- | :--- | :--- |
| `OS_MEM * OSMemCreate( void INT8U INT8U INT32U INT32U *perr);` | `void OSMemCreate( OS_MEM *p_mem, CPU_CHAR *p_name, CPU_INT32U mem_addr, CPU_INT32U nblks, OS_MEM_SIZE blk_size, OS_MEM_SIZE blk_size, OS_ERR *p_err);` | (1) |
| `void * OSMemGet( OS_MEM INT8U INT8U *perr);` | `void * OSMemGet( OS_MEM *p_mem, OS_ERR *p_err);` | |
| `INT8U OSMemNameSet( OS_MEM INT8U INT8U INT8U *perr);` | | |
| `void OSMemNameSet( OS_MEM INT8U INT8U INT8U *perr);` | `void OSMemPut( OS_MEM *p_mem, void *p_blk, OS_ERR *p_err);` | (2) |
| `INT8U OSMemPut( OS_MEM void *p_blk);` | | (3) |
| `INT8U OSMemQuery( OS_MEM OS_MEM_DATA *p_mem_data);` | | |

- TC-10(1) 在 µC/OS-II 中，OSMemCreate() 返回 OS_MEM 对象的地址，该地址用作新创建内存分区的 “句柄”。在 µC/OS-III 中，应用程序必须为 OS_MEM 分配存储空间，其作用相同。µC/OS-III 的好处是无需在编译时预先确定内存分区的数量。

- TC-10(2) µC/OS-III 不需要 OSMemNameSet()，因为内存分区的名称是作为参数传递给 OSMemCreate() 的。

- TC-10(3) µC/OS-III 不支持查询调用。

## C-4-4 互斥信号量

表 C-11 显示了互斥信号量管理 API 的差异。

| µC/OS-II (OS_MUTEX.C) | µC/OS-III (OS_MUTEX.C) | 说明 |
| :--- | :--- | :--- |
| `BOOLEAN OSMutexAccept( OS_EVENT *pevent, INT8U *perr);` | | (1) |
| `OS_EVENT * OSMutexCreate( INT8U prio, INT8U *perr);` | `void OSMutexCreate( OS_MUTEX *p_mutex, CPU_CHAR *p_name, OS_ERR *p_err);` | (2) |
| `OS_EVENT * OSMutexDel( OS_EVENT *pevent, INT8U opt, INT8U *perr);` | `void OSMutexDel( OS_MUTEX *p_mutex, OS_OPT opt, OS_ERR *p_err);` | |
| `void OSMutexPend( OS_EVENT *pevent, INT32U timeout, INT8U *perr);` | `void OSMutexPend( OS_MUTEX *p_mutex, OS_TICK timeout, OS_OPT opt, CPU_TS *p_ts, OS_ERR *p_err);` | (3) |
| | `OS_OBJ_QTY OSMutexPendAbort( OS_MUTEX *p_mutex, OS_OPT opt, OS_ERR *p_err);` | |
| `INT8U OSMutexPost( OS_EVENT *pevent);` | `void OSMutexPost( OS_MUTEX *p_mutex, OS_OPT opt, OS_ERR *p_err);` | |
| `INT8U OSMutexQuery( OS_EVENT *pevent, OS_MUTEX_DATA *p_mutex_data);` | | |

表 C-11 互斥信号量管理 API

- TC-11(1) 在 µC/OS-III 中，没有 “accept” API，因为该功能通过指定 OS_OPT_PEND_NON_BLOCKING 选项已内置于 OSMutexPend() 中。

- TC-11(2) 在 µC/OS-II 中，OSMutexCreate() 返回 OS_EVENT 的地址，该地址用作消息邮箱的 “句柄”。在 µC/OS-III 中，应用程序必须为 OS_MUTEX 分配存储空间，其作用与 OS_EVENT 相同。µC/OS-III 的好处是无需在编译时预先确定互斥信号量的数量。

- TC-11(3) 释放互斥量时，µC/OS-III 会返回附加信息。释放方会获取当前时间戳的快照并将其存储在 OS_MUTEX 中。因此，互斥量的新所有者知道互斥量是在何时释放的。

- TC-11(4) µC/OS-III 不提供查询服务，因为它们很少被使用。

## C-4-5 消息队列

表 C-12 显示了消息队列管理 API 的差异。

| µC/OS-II (os_q.c) | µC/OS-III (os_q.c) | 说明 |
| :--- | :--- | :--- |
| `void * OSQAccept( OS_EVENT *pevent, INT8U *perr);` | | (1) |
| `OS_EVENT * OSQCreate( void **start, INT16U size);` | `void *OSQCreate( OS_Q *p_q, CPU_CHAR *p_name, OS_MSG_QTY max_qty, OS_ERR *p_err);` | (2) |
| `OS_EVENT * OSQDel( OS_EVENT *pevent, INT8U opt, INT8U *perr);` | `OS_OBJ_QTY OSQDel( OS_Q *p_q, OS_OPT opt, OS_ERR *p_err);` | |
| `INT8U OSQFlush( OS_EVENT *pevent);` | `OS_MSG_QTY OSQFlush( OS_Q *p_q, OS_ERR *p_err);` | |
| `void * OSQPend( OS_EVENT *pevent, INT32U timeout, INT8U *perr);` | `void * OSQPend( OS_Q *p_q, OS_MSG_SIZE *p_msg_size, OS_TICK timeout, OS_OPT opt, CPU_TS *p_ts, OS_ERR *p_err);` | (3) |
| `INT8U OSQPost( OS_EVENT *pevent, INT8U opt, INT8U *perr);` | `OS_OBJ_QTY OSQPost( OS_Q *p_q, OS_OPT opt, OS_ERR *p_err);` | |
| `INT8U OSQPost( OS_EVENT *pevent, void *pmsg);` | `void OSQPost( OS_Q *p_q, void *p_void, OS_MSG_SIZE msg_size, OS_OPT opt, OS_ERR *p_err);` | (4) |
| `INT8U OSQPostFront( OS_EVENT *pevent, void **pmsg );` | | |
| `INT8U OSQPostOpt( OS_EVENT *pevent, void **pmsg, INT8U opt);` | | (4) |
| `INT8U OSQQuery( OS_EVENT *pevent, OS_Q_DATA *p_q_data);` | | (5) |

表 C-12 消息队列管理 API

- TC-12(1) 在 µC/OS-III 中，没有 “accept” API，因为该功能通过指定 OS_OPT_PEND_NON_BLOCKING 选项已内置于 OSQPend() 中。

- TC-12(2) 在 µC/OS-II 中，OSQCreate() 返回 OS_EVENT 的地址，该地址用作消息队列的 “句柄”。在 µC/OS-III 中，应用程序必须为 OS_Q 对象分配存储空间，其作用与 OS_EVENT 相同。µC/OS-III 的好处是无需在编译时预先确定消息队列的数量。

- TC-12(3) 发布消息队列时，µC/OS-III 会返回附加信息。具体来说，发送方包含消息的大小，并获取当前时间戳的快照并将其存储在消息中。因此，消息接收方知道消息是在何时发布的。

- TC-12(4) 在 µC/OS-III 中，OSQPost() 提供了若干选项，用以替代 µC/OS-II 中提供的三个 post 函数。

- TC-12(5) µC/OS-III 不提供查询服务，因为它们很少被使用。





## C-4-6 信号量

表 C-13 显示了信号量管理的 API 差异。

| µC/OS-II (os_sem.c) | µC/OS-III (os_sem.c) | 注释 |
| :--- | :--- | :--- |
| `INT16U OSsemAccept( OS_EVENT *pevent );` | | (1) |
| `OS_EVENT * OSsemCreate( INT16U cnt );` | `void OSsemCreate( OS_SEM *p_sem, CPU_CHAR *p_name, OS_ERR *p_err );` | (2) |
| `OS_EVENT * OSsemDel( OS_EVENT *pevent, INT8U opt, INT8U *err );` | `OS_OBJ_QTY OSsemDel( OS_SEM *p_sem, OS_OPT opt, OS_ERR *p_err );` | |
| `void OSsemPend( OS_EVENT *pevent, INT16U timeout, INT8U *err );` | `OS_SEM_CTR OSsemPend( OS_SEM *p_sem, OS_TICK timeout, OS_OPT opt, CPU_TS *p_ts, OS_ERR *p_err );` | (3) |
| `INT8U OSsemPendAbort( OS_EVENT *pevent, INT8U opt, INT8U *err );` | `OS_OBJ_QTY OSsemPendAbort( OS_SEM *p_sem, OS_OPT opt, OS_ERR *p_err );` | |
| `void OSsemPost( OS_EVENT *pevent );` | `void OSsemPost( OS_SEM *p_sem, OS_OPT opt, OS_ERR *p_err );` | |
| `INT8U OSsemQuery( OS_EVENT *pevent, OS_SEM_DATA *p_sem_data );` | | (4) |
| `void OSsemSet(OS_EVENT *pevent, INT16U cnt, INT8U *err);` | `void OSSemSet(OS_SEM *p_sem, INT16U cnt, OS_ERR *p_err);` | |

表 C-13 信号量管理 API

TC-13(1) 在 µC/OS-III 中，没有“接受” API，因为此功能已通过指定 OS_OPT_PEND_NON_BLOCKING 选项内置于 OSSemPend() 中。

TC-13(2) 在 µC/OS-II 中，OSSemCreate() 返回 OS_EVENT 的地址，该地址用作信号量的“句柄”。在 µC/OS-III 中，应用程序必须为 OS_SEM 对象分配存储空间，其作用与 OS_EVENT 相同。µC/OS-III 的好处是无需在编译时预先确定信号量的数量。

TC-13(3) 当信号量被发出信号时，µC/OS-III 会返回附加信息。发出信号量信号的 ISR 或任务会获取当前时间戳的快照，并将其存储在被信号的 OS_SEM 对象中。因此，信号的接收者知道信号是什么时候发送的。

TC-13(4) µC/OS-III 不提供查询服务，因为它们很少被使用。

## C-4-7 任务管理

表 C-14 显示了任务管理服务的 API 差异。

| µC/OS-II (os_task.c) | µC/OS-III (os_task.c) | 注释 |
| :--- | :--- | :--- |
| `INT8U OSTaskChangePrio(INT8U oldprio, INT8U newprio);` | `void OSTaskChangePrio( OS_TCB *p_tcb, OS_PRIO prio, OS_ERR *p_err );` | (1) |
| `INT8U OSTaskCreate( void (*task)(void *p_arg), void *p_arg, OS_STK *ptos, INT8U prio );` | `void OSTaskCreate( OS_TCB *p_tcb, CPU_CHAR *p_name, OS_TASK_PTR p_task, void *p_arg, OS_PRIO prio, CPU_STK *p_stk_base, CPU_STK_SIZE stk_limit, CPU_STK_SIZE stk_size, OS_MSG_QTY q_size, OS_TICK time_quanta, void *p_ext, OS_OPT opt, OS_ERR *p_err );` | (2) |
| `INT8U OSTaskCreateExt( void (*task)(void *p_arg), void *p_arg, OS_STK *ptos, INT8U prio, INT16U id, OS_STK *pbos, INT32U stk_size, void *p_ext, INT16U opt );` | `void OSTaskCreate( OS_TCB *p_tcb, CPU_CHAR *p_name, OS_TASK_PTR p_task, void *p_arg, OS_PRIO prio, CPU_STK *p_stk_base, CPU_STK_SIZE stk_limit, CPU_STK_SIZE stk_size, OS_MSG_QTY q_size, OS_TICK time_quanta, void *p_ext, OS_OPT opt, OS_ERR *p_err );` | (2) |
| `INT8U OSTaskDel( INT8U prio );` | `void OSTaskDel( OS_TCB *p_tcb, OS_ERR *p_err );` | |
| `INT8U OSTaskDelReq( INT8U prio );` | | |
| `INT8U OSTaskNameGet( INT8U prio, INT8U *pname, INT8U *perr );` | | |
| `void OSTaskNameSet( INT8U prio, INT8U *pname, INT8U *perr );` | | (3) |
| | `OS_MSG_QTY OSTaskQFlush( OS_TCB *p_tcb, OS_ERR *p_err );` | (4) |
| | `void * OSTaskQPend( OS_TICK timeout, OS_OPT opt, OS_MSG_SIZE *p_msg_size, CPU_TS *p_ts, OS_ERR *p_err );` | (4) |
| | `CPU_BOOLEAN OSTaskQPendAbort( OS_TCB *p_tcb, OS_OPT opt, OS_ERR *p_err );` | (4) |
| | `void OSTaskQPost( OS_TCB *p_tcb, void *p_void, OS_MSG_SIZE msg_size, OS_OPT opt, OS_ERR *p_err );` | (4) |
| `INT32U OSTaskRegGet( INT8U prio, INT8U id, INT8U *perr );` | `OS_REG OSTaskRegGet( OS_TCB *p_tcb, OS_REG_ID id, OS_ERR *p_err );` | |

| µC/OS-II (os_task.c) | µC/OS-III (os_task.c) | 注释 |
| :--- | :--- | :--- |
| `void OSTaskReqSet( INT8U prio, INT8U id, INT32U value, INT8U *perr );` | `void OSTaskReqSet( OS_TCB *p_tcb, OS_REG id, OS_REG value, OS_ERR *p_err );` | |
| `INT8U OSTaskResume( INT8U prio );` | `void OSTaskResume( OS_TCB *p_tcb, OS_ERR *p_err );` | |
| | `OS_SEM_CTR OSTaskSemPend( OS_TICK timeout, OS_OPT opt, CPU_TS *p_ts, OS_ERR *p_err );` | (5) |
| | `CPU_BOOLEAN OSTaskSemPendAbort( OS_TCB *p_tcb, OS_OPT opt, OS_ERR *p_err );` | (5) |
| | `CPU_BOOLEAN OSTaskSemPendAbort( OS_TCB *p_tcb, OS_OPT opt, OS_ERR *p_err );` | (5) |
| | `OS_SEM_CTR OSTaskSemPost( OS_TCB *p_tcb, OS_OPT opt, OS_ERR *p_err );` | (5) |
| | `OS_SEM_CTR OSTaskSemSet( OS_TCB *p_tcb, OS_REG cnt, OS_ERR *p_err );` | (5) |
| `INT8U OSTaskSuspend( INT8U prio );` | `void OSTaskSuspend( OS_TCB *p_tcb, OS_ERR *p_err );` | |

| µC/OS-II (os_task.c) | µC/OS-III (os_task.c) | 注释 |
| :--- | :--- | :--- |
| `INT8U OSTaskStkChk( INT8U prio, OS_STK_DATA *p_task_data );` | `void OSTaskStkChk( OS_TCB *p_tcb, CPU_STK_SIZE *p_free, CPU_STK_SIZE *p_used, OS_ERR *p_err );` | (6) |
| | `void OSTaskTimeQuantaSet( OS_TCB *p_tcb, OS_TICK time_quanta, OS_ERR *p_err );` | (7) |
| `INT8U OSTaskQuery( INT8U prio, OS_TCB *p_task_data );` | | (8) |

表 C-14 任务管理 API

TC-14(1) 在 µC/OS-II 中，每个任务必须具有唯一的优先级。任务的优先级可以在运行时更改，但只能更改为未使用的优先级。这通常不是问题，因为 µC/OS-II 支持多达 255 个不同的优先级别，且应用程序需要所有级别的情况很少。由于 µC/OS-III 支持每个优先级下有无限数量的任务，用户可以将任务的优先级更改为任何可用级别。

TC-14(2) µC/OS-II 提供两个函数来创建任务：OSTaskCreate() 和 OSTaskCreateExt()。推荐使用 OSTaskCreateExt()，因为它提供了更多灵活性。在 µC/OS-III 中，只使用一个 API 来创建任务，即 OSTaskCreate()，它提供了与 OSTaskCreateExt() 类似的功能，并提供了其他附加功能。

TC-14(3) µC/OS-III 不需要 OSTaskNameSet()，因为任务的 ASCII 名称作为参数传递给 OSTaskCreate()。

TC-14(4) µC/OS-III 允许任务或 ISR 直接向任务发送消息，而不必像 µC/OS-II 那样通过邮箱或消息队列传递。

TC-14(5) µC/OS-III 允许任务或 ISR 直接向任务发出信号，而不必像 µC/OS-II 那样通过信号量传递。

TC-14(6) 在 µC/OS-II 中，用户必须为名为 OS_STK_DATA 的特殊数据结构分配存储空间，该结构用于存放任务堆栈检查的结果。该数据结构仅包含两个字段：.OSFree 和 .OSUsed。在 µC/OS-III 中，要求调用者传递指向目标变量的指针，这些值将被放置在其中。

TC-14(7) µC/OS-III 允许用户按任务指定每个任务的时间片。此功能可用是因为 µC/OS-III 支持同一优先级下的多个任务，并允许时间片轮转调度。任务的时间片在创建任务时指定，但可以通过 API 在运行时更改。

TC-14(8) µC/OS-III 不提供查询服务，因为它们很少被使用。

## C-4-8 时间管理

表 C-15 显示了时间管理服务的 API 差异。

| µC/OS-II (os_time.c) | µC/OS-III (os_time.c) | 注释 |
| :--- | :--- | :--- |
| `void OSTimeDly( INT32U ticks );` | `void OSTimeDly( OS_TICK dly, OS_OPT opt, OS_ERR *p_err );` | (1) |
| `INT8U OSTimeDlyHMSM( INT8U hours, INT8U minutes, INT8U seconds, INT16U ms );` | `void OSTimeDlyHMSM( CPU_INT16U hours, CPU_INT16U minutes, CPU_INT16U seconds, CPU_INT32U milli, OS_OPT opt, OS_ERR *p_err );` | (2) |
| `INT8U OSTimeDlyResume( INT8U prio );` | `void OSTimeDlyResume( OS_TCB *p_tcb, OS_ERR *p_err );` | |
| `INT32U OSTimeGet( void );` | `OS_TICK OSTimeGet( OS_ERR *p_err );` | |



| µC/OS-II (OS_TIME.C) | µC/OS-III (OS_TIME.C) | 备注 |
|---|---|---|
| void OSTimeSet( INT32U ticks ); | void OSTimeSet( OS_TICK ticks, OS_ERR *p_err ); | |
| void OSTimeTick(void); | void OSTimeTick(void); | |

- TC-15(1) µC/OS-III 包含一个可选参数，允许用户延迟任务一定数量的时钟滴答，或等待直到时钟计数器达到某个值。在 µC/OS-II 中，仅提供前者。

- TC-15(2) µC/OS-III 中的 OSTimeDlyHMSM() 更加灵活，因为它允许用户指定是否对小时（0 到 999）、分钟（0 到 59）、秒（0 到 59）和毫秒（0 到 999）的范围采取“严格”限制，或是否允许任何值，例如 200 分钟、75 秒或 20,000 毫秒。

## C-4-9 定时器管理

表格 C-16 显示了定时器管理服务的 API 差异。µC/OS-III 的定时器管理与 µC/OS-II 类似，只是 OSTmrCreate() 的参数有微小变化。

| µC/OS-II (OS_TMR.C) | µC/OS-III (OS_TMR.C) | 备注 |
|---|---|---|
| OS_Tmr * OSTmrCreate( INT32U dly, INT32U period, INT32U opt, OS_TMR_CALLBACK *callback, void *callback_arg, INT8U *pname, INT8U *perr ); | void OSTmrCreate( OS_TMR *p_tmr, CPU_CHAR *p_name, OS_TICK dly, OS_TICK period, OS_OPT opt, OS_TMR_CALLBACK *p_callback, void *p_callback_arg, OS_ERR *p_err ); | |
| BOOLEAN OSTmrDel( OS_TMR *ptmr, INT8U *perr ); | CPU_BOOLEAN OSTmrDel( OS_TMR *p_tmr, OS_ERR *p_err ); | |
| INT8U OSTmrNameGet( OS_TMR *ptmr, INT8U *pdest, INT8U *perr ); | | |
| INT32U OSTmrRemainGet( OS_TMR *ptmr, INT8U *perr ); | OS_TICK OSTmrRemainGet( OS_TMR *p_tmr, OS_ERR *p_err ); | |
| INT8U OSTmrStateGet( OS_TMR *ptmr, INT8U *perr ); | OS_STATE OSTmrStateGet( OS_TMR *p_tmr, OS_ERR *p_err ); | |
| BOOLEAN OSTmrStart( OS_TMR *ptmr, INT8U *perr ); | CPU_BOOLEAN OSTmrStart( OS_TMR *p_tmr, OS_ERR *p_err ); | |
| BOOLEAN OSTmrStop( OS_TMR *ptmr, OPT, INT8U *callback_arg, INT8U *perr ); | CPU_BOOLEAN OSTmrStop( OS_TMR *p_tmr, OS_OPT, void *p_callback_arg, OS_ERR *p_err ); | |
| INT8U OSTmrSignal(void); | | |

## C-4-10 杂项

表格 C-17 显示了杂项服务的 API 差异。

| µC/OS-II [OS_CORE.C] | µC/OS-III [OS_CORE.C] | 备注 |
|---|---|---|
| INT8U OS_EventNameGet( OS_EVENT *pevent, INT8U *pname, INT8U *perr ); | | |
| void OS_EventNameSet( OS_EVENT *pevent, INT8U *pname, INT8U *perr ); | | (1) |
| INT16U OS_EventPendMulti( OS_EVENT **pevent_pend, OS_FLAG_GRP **p_pend_rdy, void **pmsg_rdy, INT8U *p_err, INT16U timeout ); | OS_OBJ_QTY OS_PendMulti( OS_PEND_DATA *p_pend_data_tbl, OS_OBJ_QTY nbr_pend_tbl, OS_TICK timeout, OS_OPT opt, OS_ERR *p_err ); | (2) |
| void OSInit( void ); | void OSInit( OS_ERR *p_err ); | (3) |
| void OSIntEnter( void ); | void OSIntEnter( void ); | |
| void OSIntExit( void ); | void OSIntExit( void ); | |
| | void OSSched( void ); | |
| void OSSchedLock( void ); | void OSSchedLock( OS_ERR *p_err ); | (4) |
| | void OSSchedRoundRobinCfg( CPU_BOOLEAN en, OS_TICK dflt_time_quanta, OS_ERR *p_err ); | (5) |
| | void OSSchedRoundRobinYield( OS_ERR *p_err ); | (6) |
| void OSSchedUnlock( void ); | void OSSchedUnlock( OS_ERR *p_err ); | (7) |
| void OSStart( void ); | void OSStart( void ); | |
| void OSStatInit( void ); | void OSStatTaskCPUUsageInit( OS_ERR *p_err ); | (8) |
| INT16U OSVersion( void ); | CPU_INT16U OSVersion( OS_ERR *p_err ); | (9) |

表格 C-17 杂项 API

- TC-17(1) µC/OS-III 中的对象在创建时命名，因此 µC/OS-III 不需要这些函数。

- TC-17(2) 多等待功能的实现已从 µC/OS-II 更改。然而，多等待的目的相同，即允许任务对多个对象进行挂起（或等待）。在 µC/OS-III 中，只能对信号量和消息队列进行多等待，而不能对事件标志和互斥量进行多等待。

- TC-17(3) µC/OS-III 为此函数返回错误代码。如果从 OSInit() 接收到 OS_ERR_NONE，则初始化成功。在 µC/OS-II 中，无法知道配置是否存在导致 OSInit() 失败的错误。

- TC-17(4) µC/OS-III 为此函数返回错误代码。

- TC-17(5) 在运行时启用或禁用 µC/OS-III 的时间片轮转调度，并更改默认时间片。

- TC-17(6) 在时间片到期前完成工作的任务可以将 CPU 让给同优先级的另一个任务。

- TC-17(7) µC/OS-III 为此函数返回错误代码。

- TC-17(8) 注意用于计算运行时 CPU 占用率的 CPU“容量”函数名称的变更。

- TC-17(9) µC/OS-III 为此函数返回错误代码。

## C-4.11 钩子与移植

表格 C-18 显示了用于将 µC/OS-II 移植到 µC/OS-III 的 API 差异。

| µC/OS-II (os_cpu_c.c/.h) | µC/OS-III (os_cpu_c.c/.h) | 备注 |
|---|---|---|
| | OS_TS OSGetTS( void ); | (1) |
| void OSInitHookBegin( void ); | void OSInitHook( void ); | |
| void OSInitHookEnd( void ); | | |
| void OSTaskCreateHook( OS_TCB *ptcb ); | void OSTaskCreateHook( OS_TCB *p_tcb ); | |
| void OSTaskDelHook( OS_TCB *ptcb ); | void OSTaskDelHook( OS_TCB *p_tcb ); | |
| void OSTaskIdleHook( void ); | void OSTaskIdleHook( void ); | |
| | void OSTaskReturnHook( OS_TCB *p_tcb ); | (2) |
| void OSTaskStatHook( void ); | void OSTaskStatHook( void ); | |
| void OSTaskSwInit( void (**task)( void *p_arg ), void *p_arg, OS_STK *ptos, INT16U opt ); | CPU_STK * OSTaskStkInit( OS_TASK_PTR p_task, void *p_arg, CPU_STK *p_stk_base, CPU_STK *p_stk_limit, CPU_STK_SIZE size, OS_OPT opt ); | (3) |
| void OSTaskSwHook( void ); | void OSTaskSwHook( void ); | |
| void OSTCBInitHook( OS_TCB *ptcb ); | | (4) |
| void OSTimeTickHook( void ); | void OSTimeTickHook( void ); | |
| void OSTaskStatHook( void ); | void OSTaskStatHook( void ); | (5) |
| void OSTaskSwHook( void ); | void OSTaskSwHook( void ); | (5) |
| void OSTCBInitHook( void ); | void OSTCBInitHook( void ); | (5) |

表格 C-18 钩子与移植 API

- TC-18(1) µC/OS-III 要求板级支持包（BSP）提供一个 32 位自由运行计数器（从 0x00000000 到 0xFFFFFFFF 并回绕到 0x00000000），用于执行时间测量。发送信号或发布消息时，会读取该计数器并发送给接收方。这样接收方就能知道消息发送的时间。如果没有 32 位自由运行计数器，则使用 16 位计数器模拟一个。

- TC-18(2) µC/OS-III 能够终止返回的任务。请记住，任务不应返回，因为它们应实现为无限循环，或者如果实现为一次性运行，则应被删除。

- TC-18(3) µC/OS-III 中 OSTaskStkInit() 的代码必须稍作更改，因为传递给该函数的若干参数与 µC/OS-II 不同。与 µC/OS-II 中传递栈顶不同，OSTaskStkInit() 传递的是任务堆栈的基地址以及堆栈大小。

- TC-18(4) µC/OS-III 不需要此函数。

- TC-18(5) 这些函数是 OS_CPU_A.ASM 的一部分，仅需更改以下变量的名称：

| µC/OS-II 变量更改为 ... | ... 在 µC/OS-III 中 |
|---|---|
| OSIntNesting | OSIntNestingCtr |
| OSTCBCur | OSTCBCurPtr |
| OSTCBHighRdy | OSTCBHighRdyPtr |

# MISRA-C:2004 和 µC/OS-III

MISRA C 是由汽车工业软件可靠性协会（MISRA）开发的 C 编程语言软件开发标准。其目标是在嵌入式系统（特别是使用 ANSI C 编程的系统）的背景下，促进代码安全性、可移植性和可靠性。MISRA C++ 也有一套指南。

目前，汽车工业外的 MISRA 用户比汽车工业内更多。MISRA 已发展成为航空航天、电信、医疗设备、国防、铁路等领域领先开发者广泛接受的最佳实践模型。

MISRA C 标准的第一版《车载软件中 C 语言使用准则》于 1998 年发布，正式名称为 MISRA-C:1998。MISRA-C:1998 包含 127 条规则，其中 93 条为强制性，34 条为建议性。规则按顺序从 1 编号到 127。

2004 年，第二版《关键系统中 C 语言使用准则》，即 MISRA-C:2004 发布，包含许多重大变更，包括对规则的完整重新编号。

MISRA-C:2004 文档包含 141 条规则，其中 121 条为“强制性”，20 条为“建议性”，分为 21 个主题类别，从“环境”到“运行时故障”。

µC/OS-III 遵循 MISRA-C:2004 的大部分内容，但有五（5）条强制性规则被禁用。其理由将在本附录中讨论。

IAR Embedded Workbench for ARM (EWARM) V5.40 用于验证 MISRA-C:2004 合规性，这需要禁用规则才能实现干净构建。





## D-1 MISRA-C:2004，规则 8.5 (必需)

### 规则描述

头文件中不得定义对象或函数。

### 违规代码如下

```
OS_EXT OS_IDLE_CTR OSIdleTaskCtr;
```

OS_EXT 允许我们在 OS.H 中使用单个声明来声明“extern”和存储，但存储的实际分配发生在 OS_VAR.C 中。

### 规则豁免

µC/OS-III 采用的方法是一种改进方案，因为它避免在多个文件中声明变量。变量的存储必须在一个文件中声明（例如 OS_VAR.C），而另一个文件需要在单独的文件中对变量进行 extern 声明（例如 OS.H）。

### 出现在

OS.H

## D-2 MISRA-C:2004，规则 8.12 (必需)

### 规则描述

当带有外部链接的数组被声明时，其大小应明确说明或通过初始化隐式定义。

### 违规代码如下

```
extern CPU_STK OSCfg_IdleTaskStk[];
```

µC/OS-III 可以以目标文件（可链接目标）形式提供，但要求在应用程序代码中声明已知变量和数组的值和大小。无法知道数组的大小。

### 规则豁免

除了抑制或添加虚构的大小（这不合适）之外别无选择。例如，我们可以指定大小为 1，这样 MISRA-C:2004 就可以通过。

### 出现在：

- OS.H

## D-3 MISRA-C:2004，规则 14.7 (必需)

### 规则描述

函数应在函数末尾只有一个出口点。

### 违规代码如下

```
if (argument is invalid) {
    Set error code;
    return;
}
```

### 规则豁免

我们更倾向于在发现无效参数时立即退出，而不是创建嵌套的 "if" 语句。

### 出现在：

- OS_CORE.C
- OS_FLAG.C
- OS_INT.C
- OS_MEM.C
- OS_MUTEX.C
- OS_PEND_MULTI.C
- OS_PRIO.C
- OS_Q.C
- OS_SEM.C
- OS_STAT.C
- OS_TASK.C
- OS_TICK.C
- OS_TIME.C
- OS_TMR.C

## D-4 MISRA-C:2004，规则 15.2 (必需)

### 规则描述

无条件 break 语句应终止每个非空 switch 子句。

### 违规代码如下

```
switch (value) {
    case constant_value:
        /* Code */
        return;
}
```

### 规则豁免

问题在于使用 return 语句退出函数，而不是使用 break。在 return 之后添加“break”语句时，编译器会抱怨“break”语句的不可达代码。

### 出现在

- OS_FLAG.C
- OS_MUTEX.C
- OS_Q.C
- OS_TMR.C

## D-5 MISRA-C:2004，规则 17.4 (必需)

### 规则描述

数组索引应是唯一允许的指针运算形式。

### 违规代码如下

```
;
p_tcb++;
;
```

### 规则豁免

在 C 语言中，递增指针而不是使用数组索引来完成相同操作是常见做法。这种常见做法与该规则不一致。

### 出现在

- OS_CORE.C
- OS_CPU_C.C
- OS_INT.C
- OS_MSG.C
- OS_PEND_MULTI.C
- OS_PRIO.C
- OS_TASK.C
- OS_TICK.C
- OS_TMR.C

# 参考文献

Bal Sathe, Dhananjay. 1988. 快速算法确定优先级. EDN (印度), 9 月, 第 237 页.

Comer, Douglas. 1984. 操作系统设计：XINU 方法. Englewood Cliffs, New Jersey: Prentice-Hall. ISBN 0-13-637539-1.

Kernighan, Brian W. 和 Dennis M. Ritchie. 1988. C 程序设计语言，第 2 版. Englewood Cliffs, New Jersey: Prentice Hall. ISBN 0-13-110362-8.

Klein, Mark H., Thomas Ralya, Bill Pollak, Ray Harbour Obenza, 和 Michael Gonzalez. 1993. 实时分析从业者手册：实时系统速率单调分析指南. Norwell, Massachusetts: Kluwer Academic Publishers Group. ISBN 0-7923-9361-9.

Labrosse, Jean J. 2002. MicroC/OS-II，实时内核. CMP Books, 2002, ISBN 1-57820-103-9.

Li, Qing. 嵌入式系统实时概念. CMP Books, 2003 年 7 月, ISBN 1-57820-124-1.

机动车工业软件可靠性协会，MISRA-C:2004，关键系统中 C 语言使用准则，2004 年 10 月. www.misra-c.com.

# 附录 F

### 许可政策

本书包含 µC/OS-III，预编译为可链接目标形式，并附带一块评估板和工具（编译器/汇编器/链接器/调试器）。只要最初购买用于教育目的，用户可以随书附带的评估板一起使用 µC/OS-III，无需购买其他任何东西。但是，一旦代码用于创建商业项目/产品以获利，则有必要购买许可证。

在决定在设计中使用 µC/OS-III 时，而非在设计准备投入生产时，有必要购买此许可证。

如果您不确定是否需要为您的应用程序获取许可证，请联系 Micrium 并与销售代表讨论预期用途。

### 联系 Micrium

- 1290 Weston Road, Suite 306
- Weston, FL 33326
- 美国
- 电话：+1 954 217 2036
- 传真：+1 954 217 2037
- 电子邮件：Licensing@Micrium.com
- 网址：www.Micrium.com

# μC/OS-III™ 实时内核

### 以及带 FPU 的 Renesas RX62N 32 位微控制器

Jean J. Labrosse
Fabiano Kovalski

Micrium Press
Weston, FL 33326

Micrium Press
1290 Weston Road, Suite 306
Weston, FL 33326
USA
www.micrium.com

公司用于区分其产品的名称通常被声明为商标。在 Micrium Press 知晓商标主张的所有情况下，产品名称以首字母大写、全大写或遵循供应商的大写偏好出现。读者应联系相应公司以获取有关商标和商标注册的更完整信息。本书中的所有商标和注册商标均为其各自持有者的财产。

除另行注明外，版权所有 © 2010 Micrium Press。由 Micrium Press 出版。保留所有权利。在美国印刷。未经出版商事先书面许可，不得以任何形式或之任何方式复制、分发本出版物，或将其存储在数据库或检索系统中；例外情况是程序清单可以输入、存储并在计算机系统中执行，但不得为出版目的复制。

本书中的程序和代码示例仅用于教学目的。程序和示例经过仔细测试，但不保证适用于任何特定目的。出版商不提供任何担保，也不保证此处任何信息的准确性、充分性或完整性，对任何错误或遗漏不承担责任。出版商对因使用本书中的信息而导致的损害或因使用此信息而导致的任何第三方知识产权侵权不承担责任。

国会图书馆控制号：2010922732

国会图书馆主题词：

- 1. 嵌入式计算机系统
- 2. 实时数据处理
- 3. 计算机软件 - 开发

如需批量订购，请联系 Micrium Press：+1 954 217 2036

100-uCOS-III-Renesas-RX62N-002
ISBN: 978-0-9823375-7-8

![](img/ef2060a572efd7e3a5e73acf821080ba_669_0.png)

# 前言

Renesas RX™ 微控制器提供的复杂性、功能、性能和系统设计机会非常惊人，并且还在不断增长。一个好的操作系统——尤其是经过充分验证的实时操作系统 (RTOS)——可以缩短上市时间，并帮助实现这些设备的巨大解决方案潜力。

许多应用程序需要一个功能经过精心打磨的 RTOS，以提供快速、可靠的系统，充分利用微控制器，并将其转化为构成成功最终产品、设备和电子系统的操作和动作。Micrium 是我们的白金合作伙伴之一，以其流行的 µC/OS-III 实时内核形式提供这种关键软件。为了更好地支持该产品，Micrium Inc. 总裁 Jean Labrosse 撰写了这本非常有信息量的书。

创建实时内核的学术理论相当直接。但是，理论与实践之间存在巨大差异。与设计、测试和实施 RTOS 相关的实际问题多种多样，这些 RTOS 需要提供当今嵌入式系统（尤其是任务关键型或承担巨大安全负担的系统）所需的所有功能。此外，出于必要，还存在与确保充分利用 RTOS 提供的功能相关的复杂性。Labrosse 先生的书是一部巨著；这是一项惊人的努力投资，旨在使系统工程师更容易为不同的全球市场创建强大且可靠的新产品，同时在开发周期中节省宝贵时间。

Micrium 的实时内核是紧凑、可移植的设计，用于数千种产品，包括安全关键型系统。它们可扩展且可烧录到 ROM，支持大多数 MISRA-C 规则，经过第三方认证，并确保应用程序的运行时性能得到保证。在 Micrium 提供的广泛中间件产品中，µC/TCP-IP、µC/USB Host and Device、µC/FS 和 µC/CAN 符合适用标准，高度可靠，并专门将 Renesas RX62N 芯片等微控制器的处理能力以高效率投入工作。




本软件包包含 Labrosse 先生的著作、配套的 Renesas Demo Kit YRDKRX62N、µC/OS-III 实时内核以及带有软件工具的 HEW 集成开发环境，以非常协同的方式结合了 Renesas 和 Micrium 的优势。基于真正的跳出思维定式，它远不止是一个满足甚至最具挑战性的新设计项目要求的便捷入门点。它也是一份宝贵的教程，帮助您充分发挥系统实现的潜力，同时也是一份用于分析和故障排除的宝贵参考。

Renesas 和 Micrium 在创建此软件包时有两个主要目标。我们希望简化并促进 RX600 系列微控制器的应用，并希望帮助您在系统设计中构建尽可能高的质量水平。如果我们成功实现了这些目标，您将享受使用此处提供的系统开发资源，并能够轻松地反复使用它们。

感谢您对 Renesas 微控制器和先进嵌入式系统解决方案的关注。

Ali Sebt
执行副总裁
Renesas Electronics America, Inc.

# 第 1 章

## 简介

本书第二部分通过使用世界一流的工具和逐步说明，向读者传授 µC/OS-III 的使用经验。

本书随附 Renesas Demo Kit (RDK) YRDKRX62N，其中包含带有 Ethernet、CAN 和 USB 连接功能的 Renesas RX62N 超高速 MCU（微控制器单元）。

要构建本书第二部分中提供的示例代码，需要从 Renesas 网站 www.renesas.com/rdk62ninstall 下载 Renesas 开发工具。获奖的 µC/Probe 用于在全书所有示例中监控和更改运行时的应用程序变量（参见第 2 章，设置）。µC/Probe 可在 Micrium 网站 www.Micrium.com/probe 上下载。

评估板的核心是 Renesas RX62N，它是当今市场上性能最高的内核之一。

RX62N 的时钟频率最高可达 100 MHz，并包含 10/100 Ethernet MAC、全速 USB-Host/Device/OTG 控制器、定时器、UART 等高性能外设。YRDKRX62N 中提供的 RX62N 配备 512 KB 的内置 Flash 存储器和 96 KB 的高速静态 RAM。

### Renesas YRDKRX62N

图 1-1 显示了 Renesas Demo Kit YRDKRX62N 的图片，其具有以下特性：

- 低成本
- Renesas RX62N 超高速 MCU
- 使用 National Semiconductors IEEE1588 兼容 PHY 的 10/100 Ethernet 连接器
- USB 主机、设备和即插即用 (OTG) 功能
- RS-232C 母连接器
- 包含收发器的 CAN 2.0 电路
- SPI
- I²C
- Micro Secure Digital (microSD) 卡插座
- 来自 Micron 的 128 MB 相变存储器 (PCM)
- 板载 Segger J-Link 调试器，兼容 µC/Probe
- 温度传感器
- 12 个用户 LED
- 三轴加速度计
- 音频放大器、麦克风、扬声器和输出电路
- 扩展连接器

RX62N 能够运行诸如 Micrium 高质量 µC/TCP-IP 之类的 TCP/IP 协议栈。这使得应用程序可以与其他设备联网，并访问 Internet。Micrium 提供多种应用协议，例如 DHCP 客户端（用于获取 IP 地址）、FTP 客户端/服务器、HTTP 服务器（即 Web 服务器）、SMTP 客户端（用于发送电子邮件）、POP3 客户端（用于接收电子邮件）等。µC/TCP-IP 还可以与 µC/Probe 配合使用，以读取和写入嵌入式目标的数据。

![](img/ef2060a572efd7e3a5e73acf821080ba_674_0.png)

图 1-1 Renesas YRDKRX62N

RX62N 还能够运行诸如 Micrium 的 µC/USB-Host 和 µC/USB-Device 之类的 USB 主机和 USB 设备协议栈。USB 控制器可以充当主机、设备或 OTG，支持全速，并可传输最高 12 Mbps 的数据。作为设备，评估板可以充当人机接口设备 (HID) 或大容量存储设备 (MSD)，尤其是配合板载 microSD 卡插槽和 128 MB 的相变存储器（串行闪存）。换句话说，YRDKRX62N 可以被配置为在 PC 上显示为磁盘驱动器。作为主机，评估板可以连接多种不同类别的设备：通信设备类 (CDC)、人机接口设备 (HID)、大容量存储类 (MSC)、打印机类等。

包含的 microSD 连接器允许应用程序运行诸如 Micrium 的 µC/FS 之类的文件系统。文件系统允许应用程序将内容存储到 microSD 卡中或从中检索内容。microSD 卡可用于将数据记录到文件中。然后可以使用 USB-MSD 协议栈、FTP 服务器从 PC 读取这些数据，也可以取出卡片并使用外部读卡器读取。

RS-232C 连接器允许应用程序将信息输出到终端（或终端模拟器），或用于与 µC/Probe 进行接口连接。

### 致谢

我要感谢以下为本书第二部分的完成付出努力的 Renesas 人员：

Blake Carpenter 先生，在线培训经理，负责管理 Renesas 方面的此项目，并确保从物流角度看的一些细节没有被遗漏。

Mark Rootz 先生，高级市场经理，为 RX 架构章节提供了内容。

Ian Hall 先生，系统应用专家，负责整合大部分示例项目。您的技术专长、奉献精神和耐心再次成为本书成功的关键，并得到了我们所有人的赞赏。与您合作是一种享受。

我也要感谢我 Micrium 团队中的以下人员：

John Paul Umana 先生和 Carlos Diaz 先生，他们不断改进 µC/Probe，并出色地完成了让 µC/Probe 在 YRDKRX62N 上与 J-Link 协同工作的任务。

Jim Royal 先生，负责本书的格式化和整合工作。

Fabiano Kovalski 先生，他处理了第二部分的物流工作，并与 Renesas 团队密切合作。正因为知道您在这个团队中，我才能安心入睡。

### 合著者简介

Fabiano Kovalski 是 Micrium 的软件开发工程师。他曾参与 TCP/IP、USB 和 RTOS 开发工作。Fabiano 拥有美国佛罗里达大西洋大学的 BSEE 和 MSEE 学位。除了嵌入式系统外，他的技术兴趣还包括多核系统架构、并行和分布式编程以及数字信号处理。

# Renesas RX600 微控制器

Renesas 的 RX600 32 位 CPU 使能了一类新型微控制器，满足当今嵌入式实时控制应用的诸多需求，包括：高性能且功耗极低；尽可能小的代码和数据尺寸；最低成本；以及数字信号处理的需求。

RX600 是一种 MCU/DSP 混合器件，即数字信号控制器 (DSC)，作为 MCU 时可产生 1.65 Dhrystone MIPS/MHz，但由于集成了浮点单元 (FPU) 和乘累加 (MAC) 单元，它也是一款非常强大的信号处理器。这种统一处理器拥有 73 条基本指令，外加八条浮点指令和九条 DSP 指令。传统实时嵌入式控制任务和 DSP 算法的代码均使用 C/C++ 为 RX600 开发，采用单一且易于使用的集成开发环境 (IDE)。

DSC 功能涵盖众多应用，包括白色家电和家用电器中的节能电机控制、医疗患者监护、智能计量、工厂/建筑/家庭自动化、个人音频、条码和图像扫描、销售点终端、人机界面以及更多应用。

### 2-1 RX600 的起源

Renesas 的设计团队结合了 SuperH 系列中不断完善的高速 RISC CPU 设计的优势，以及在 H8S/H8SX 和 M16C/R32C 系列中培育的灵活、代码高效的 CISC 设计的优势。具体来说，为了创建下一代 CPU 架构，RX 设计团队将一种具有 5 级流水线的 RISC 类 32 位通用寄存器基 Modified Harvard 架构机器，与一组长度从 8 位到 64 位的 CISC 类变长指令以及丰富的寻址模式相结合。结果，在保持超紧凑代码和数据尺寸的同时，实现了每条指令一个时钟周期的最小执行时间。作为自然延伸，FPU 和 MAC 从 SuperH 和 M16C 传统中继承，以完成 RX600 的 DSC 功能。该 CPU 最高频率可达 200 MHz，产生 1.65 Dhrystone MIPS/MHz，核心仅使用 30 µA/MHz（基于 90 nm 闪存技术）。这种巧妙的设计方法得益于数十年的 MCU 设计经验积累以及应用大量累积的 IP 库。

### 2-2 RX600 系列器件

截至 2010 年 6 月，Renesas 已在 RX600 系列中推出 3 个主要组别，即 RX610、RX62N 和 RX62T。所有这些 MCU 目前最高频率均为 100 MHz，并基于经过验证的 90 nm MONOS（金属氧化物氮化物氧化物硅）嵌入式闪存技术，该技术支持最高 100 MHz 的无等待状态读取访问。这意味着 RX600 CPU 核心将具有全性能，不会因从片上闪存读取代码而出现停顿，也不需要内存加速技术。

这些 RX600 组别各自的关键属性如下：

- RX610 组拥有非常大的内存，闪存高达 2 MB，SRAM 为 128 kB，以及高达 4 M 样本/秒的快速 ADC。
- RX62N 组支持 Ethernet、USB-FS 主机/设备/OTG 和 CAN 连接，并具有驱动彩色 TFT-LCD 的能力。
- RX62T 具有特殊的定时器和模拟功能，用于优化电机控制，包括带可编程增益的内置运算放大器。该 MCU 可以同时驱动两个电机。

图 2-1 显示了当前的 RX600 系列产品阵容。2011 年将推出更多 RX600 器件，扩展连接性、内存大小、封装选择和其他低功耗模式的选项。请访问 www.renesas.com/rx 查看最新产品。




## RENESAS RX RX600 系列

- 1.65 DMIPS/MHz，最大频率 100 MHz
- 精密 32 位浮点运算单元
- 使用 CISC 指令，代码尺寸最多减少 28%
- 100 MHz 时无等待状态 90 nm Flash
- 具有 32 位硬件 MAC 的强大 DSP 功能
- 每 DMIPS 仅耗电 1 mW 的低功耗设计

| RX610 组 | RX62N 组 | RX62T 组 |
| :--- | :--- | :--- |
| Flash: 768KB - 2 MB SRAM: 128KB 数据 Flash: 32KB | Flash: 256KB - 512KB SRAM: 64KB - 96KB 数据 Flash: 32KB | Flash: 64KB - 256KB SRAM: 8KB - 16KB 数据 Flash: 8KB |
| 1 µsec 10b ADC, 4 个单元 外部总线 | 以太网 MAC, 10/100 USB-FS 主机/设备-OTG CAN, LIN TFT-LCD, SDRAM | 特殊电机定时器 可编程波形比较器 窗口比较器 CAN, LIN 1µsec 12b ADC |
| 144, 176 引脚封装 | 85, 100, 144, 145, 176 引脚封装 | 64, 80, 100, 112 引脚封装 |
| 通用型 | 通用型 & 连接型 | 电机/逆变器控制 |

图 2-1 RX600 MCU 系列

全新的 RX200 系列于 2011 年首次推出，保留了通用的 RX CPU 核心，并搭载了许多与 RX600 系列相同的外设，但 RX200 将基于超低漏电 130 nm Flash 存储器工艺，用于超低功耗便携式应用，并增强了模拟功能。RX600 和 RX200 系列将在需要最高性能和最低功耗的应用中相辅相成，如图 2-2 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_678_0.png)

图 2-2 RX 系列

## 2-3 RX600 特性

### CPU

- 32 位修正哈佛架构 CPU 核心
- 5 级指令流水线
- 最短执行时间 每条指令一个 CPU 时钟周期
- 1.65 DMIPS/MHz (Dhrystone v2.1)
- 最大工作频率 200 MHz
- 4-Gbyte 线性地址空间
- CPU 寄存器组
  - 十六个通用 32 位寄存器
  - 九个 32 位控制寄存器
  - 一个 64 位累加器
- 内存保护单元 (MPU)
- 单精度 (32 位) 浮点运算单元 (FPU)
  - 数据类型和浮点异常符合 IEEE754 标准
- 16 x 16 + 48 -> 48 位 乘累加 (MAC)，单周期
- 32 x 32 + 80 -> 80 位 重复乘累加 (RMPA)
- 片上 32 位乘法器：32 x 32 -> 64 位
- 片上除法器：32 / 32 -> 32 位
- 桶形移位器：32 位
- 73 条基本指令，包括：
  - 算术/逻辑
  - 数据传输
  - 相对分支，以优化分支距离
  - 位操作
  - 字符串操作
  - 系统控制
- 8 条浮点指令，包括：
  - 加法
  - 减法
  - 乘法
  - 除法
  - 比较
  - 整数转换
  - 浮点转换
  - 舍入
- 9 条 DSP 指令，包括：
  - 乘累加
  - 重复乘累加
  - 饱和运算
  - 桶形移位
  - 累加器数据舍入
- 10 种寻址方式，包括：
  - 立即数
  - 寄存器直接寻址
  - 寄存器间接寻址
  - 寄存器相对寻址
  - 后递增寄存器间接寻址
  - 前递减寄存器间接寻址
  - 索引寄存器间接寻址
  - 控制寄存器直接寻址
  - PSW 直接寻址
  - 程序计数器相对寻址
- 数据排列
  - 指令：小端序
  - 数据：可选择小端序或大端序

## 2-4 CPU 寄存器

| b31 | b0 |
|---|---|
| R0 (SP) * | |
| R1 | |
| R2 | |
| R3 | |
| R4 | |
| R5 | |
| R6 | |
| R7 | |
| R8 | |
| R9 | |
| R10 | |
| R11 | |
| R12 | |
| R13 | |
| R14 | |
| R15 | |

| b31 | b0 |
|---|---|
| ISP (中断堆栈指针) | |
| USP (用户堆栈指针) | |
| INTB (中断表寄存器) | |
| PC (程序计数器) | |
| PSW (处理器状态字) | |
| BPC (备份 PC) | |
| BPSW (备份 PSW) | |
| FINTV (快速中断向量寄存器) | |
| FPSW (浮点状态字) | |

| b63 | b16 b15 | b0 |
|---|---|---|
| ACC (累加器) | | 0 |

注意：* 堆栈指针 (SP) 可以是中断堆栈指针 (ISP) 或用户堆栈指针 (USP)，具体取决于 PSW 寄存器中 U 位的值。

图 2-3 RX600 程序员模型

### 通用寄存器 R0 至 R15

该 CPU 拥有十六个通用寄存器 (R0 至 R15)。R1 至 R15 可用作数据寄存器或地址寄存器。R0 作为通用寄存器，同时也充当堆栈指针 (SP)。堆栈指针会根据处理器状态字 (PSW) 中堆栈指针选择位 (U) 的值，切换为中断堆栈指针 (ISP) 或用户堆栈指针 (USP) 运行。

### 控制寄存器

该 CPU 拥有以下九个控制寄存器。

- 中断堆栈指针 (ISP)
- 用户堆栈指针 (USP)
- 中断表寄存器 (INTB)
- 程序计数器 (PC)
- 处理器状态字 (PSW)
- 备份 PC (BPC)
- 备份 PSW (BPSW)
- 快速中断向量寄存器 (FINTV)
- 浮点状态字 (FPSW)

### 中断堆栈指针 (ISP)/用户堆栈指针 (USP)

![](img/ef2060a572efd7e3a5e73acf821080ba_683_0.png)

堆栈指针 (SP) 有两种类型，即中断堆栈指针 (ISP) 或用户堆栈指针 (USP)。堆栈指针是作为 ISP 还是 USP 运行，取决于处理器状态字 (PSW) 中堆栈指针选择位 (U) 的值。

### 中断表寄存器 (INTB)

![](img/ef2060a572efd7e3a5e73acf821080ba_684_0.png)

复位后的值：未定义

中断表寄存器 (INTB) 指定可重定位向量表的起始地址。

### 程序计数器 (PC)

![](img/ef2060a572efd7e3a5e73acf821080ba_684_1.png)

复位后的值：地址 FFFFFFFCh 至 FFFFFFFFh 的内容

程序计数器 (PC) 指示当前正在执行的指令地址。

### 处理器状态字 (PSW)

![](img/ef2060a572efd7e3a5e73acf821080ba_684_2.png)

复位后的值：0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0

![](img/ef2060a572efd7e3a5e73acf821080ba_684_3.png)

复位后的值：0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0

| 位 | 符号 | 位名称 | 描述 | 读/写 |
|---|---|---|---|---|
| b0 | C | 进位标志 | 0: 未发生进位。<br>1: 已发生进位。 | R/W |
| b1 | Z | 零标志 | 0: 结果非零。<br>1: 结果为 0。 | R/W |
| b2 | S | 符号标志 | 0: 结果为正值或 0。<br>1: 结果为负值。 | R/W |
| b3 | O | 溢出标志 | 0: 未发生溢出。<br>1: 已发生溢出。 | R/W |
| b4 到 b15 | | (保留) 写入时，将 0 写入这些位。<br>读取的值始终为 0。 | R/W |
| b16 | I | 中断使能位 | 0: 禁用中断。<br>1: 启用中断。 | R/W |
| b17 | U | 堆栈指针选择位 | 0: 选择中断堆栈指针 (ISP)。<br>1: 选择用户堆栈指针 (USP)。 | R/W |
| b18, b19 | | (保留) 写入时，将 0 写入这些位。<br>读取的值始终为 0。 | R/W |
| b20 | PM | 处理器模式选择位 | 0: 选择监督模式。<br>1: 选择用户模式。 | R/W |
| b21 到 b23 | | (保留) 写入时，将 0 写入这些位。<br>读取的值始终为 0。 | R/W |
| b27 到 b24 | IPL[3:0] | 处理器中断优先级 b27 b24 | 0 0 0 0: 优先级 0 (最低) 1 0 0 0: 优先级 8<br>0 0 0 1: 优先级 1 1 0 0 1: 优先级 9<br>0 0 1 0: 优先级 2 1 0 1 0: 优先级 10<br>0 0 1 1: 优先级 3 1 0 1 1: 优先级 11<br>0 1 0 0: 优先级 4 1 1 0 0: 优先级 12<br>0 1 0 1: 优先级 5 1 1 0 1: 优先级 13<br>0 1 1 0: 优先级 6 1 1 1 0: 优先级 14<br>0 1 1 1: 优先级 7 1 1 1 1: 优先级 15 (最高) | R/W |
| b28 到 b31 | | (保留) 写入时，将 0 写入这些位。<br>读取的值始终为 0。 | R/W |

### 备份 PC (BPC)

![](img/ef2060a572efd7e3a5e73acf821080ba_685_0.png)

备份 PC (BPC) 用于加快对中断的响应。在产生快速中断后，程序计数器 (PC) 的内容将保存到 BPC 寄存器中。





### 备份 PSW (BPSW)

![](img/ef2060a572efd7e3a5e73acf821080ba_686_0.png)

备份 PSW (BPSW) 用于加快对中断的响应。在产生快速中断后，处理器状态字 (PSW) 的内容将保存在 BPSW 寄存器中。BPSW 寄存器中的位分配与 PSW 寄存器中的位分配相对应。

### 快速中断向量寄存器 (FINTV)

![](img/ef2060a572efd7e3a5e73acf821080ba_686_1.png)

快速中断向量寄存器 (FINTV) 用于加快对中断的响应。当产生快速中断时，FINTV 寄存器指定分支目标地址。

### 浮点状态字

![](img/ef2060a572efd7e3a5e73acf821080ba_686_2.png)

有关详细位描述，请参见 RX600 软件手册。

### 累加器 (ACC)

![](img/ef2060a572efd7e3a5e73acf821080ba_687_0.png)

复位后的值：未定义

注意：位 15 到 0 始终读取为 0。写入这些位的值将被忽略。

累加器 (ACC) 是一个 48 位寄存器，用于 DSP 和其他指令。累加器在读写访问中被视为 64 位寄存器。从累加器读取数据时，位 15 到 0 的值固定为 0。累加器还用于乘法和乘累加指令；EMUL、EMULU、FMUL、MUL 和 RMPA，在这种情况下，累加器中的先前值由指令执行修改。

## 2-5 CPU 寻址方式

寻址方式是处理器访问数据的方式。表 2-1 显示了 RX600 CPU 可用的十种寻址方式。当然，所有这些对 C 程序员都是透明的，但只是为 C 编译器提供了很大的灵活性。

| 寻址方式 | 汇编语言约定 | 注释 |
| :--- | :--- | :--- |
| 立即数 | #IMM, #UIMM | 1 |
| 寄存器直接 | Rn | 2 |
| 寄存器间接 | [Rn] | 3 |
| 寄存器相对 | disp:[Rn] | 4 |
| 后递增寄存器间接 | [Rn-] | 5 |
| 后递减寄存器间接 | [-Rn] | 6 |
| 索引寄存器间接 | [R1,R0] | 7 |
| 控制寄存器直接 | PC, ISP, USP, INTB, PSW, BPC, PSW, BPSW, FINTV, FPSW | 8 |
| PSW 直接 | C, Z, S, O, I, U | 9 |
| 程序计数器相对 | pcdsp:d | 10 |

表 2-1 RX600 寻址方式

### 注释：

- 1 立即数是最简单的模式，因为操作数是指令中包含的立即数指定的值。
- 2 寄存器直接用于标准算术和逻辑操作。它不涉及地址计算，因为操作数直接存储在寄存器中。
- 3 寄存器间接使用寄存器作为包含操作数的内存位置的指针。
- 4 寄存器相对通过将指定的位移 (d) 与指定寄存器中包含的指针相加来生成有效操作数地址。
- 5 后递增寄存器间接对于连续访问数组内容以从堆栈弹出值特别有用。在这种寻址方式中，地址存储在寄存器中，并在内存访问执行后自动递增。
- 6 后递减寄存器间接用于将值压入堆栈。存储在寄存器中的地址在访问前自动递减。
- 7 索引寄存器间接使用 Rb 作为数组或结构的基地址，并使用 Ri 作为该数组的索引或结构中的偏移量。
- 8 控制寄存器直接访问指定的控制寄存器。
- 9 PSW 直接访问指定的标志或位。
- 10 程序计数器相对通过将指定的位移 (d) 加到程序计数器值来生成有效操作数地址。

## 2-6 中断处理和异常

在 CPU 执行程序期间，某些事件的发生可能需要挂起主程序流的执行并开始执行另一个流。此类事件称为异常。RX CPU 支持图 2-4 中列出的七种异常类型。

![](img/ef2060a572efd7e3a5e73acf821080ba_689_0.png)

异常的发生会导致处理器模式切换到监督模式。

### 未定义指令异常

当检测到未定义指令（未实现的指令）的执行时，将发生未定义指令异常。

### 特权指令异常

当在用户模式下运行时检测到特权指令的执行，将发生特权指令异常。特权指令只能在监督模式下执行。

### 浮点异常

浮点异常包括 IEEE754 标准中规定的五种，即溢出、下溢、非精确、除以零和无效操作，以及在检测到未实现处理时生成的另一种浮点异常。

### 复位

通过向 CPU 输入复位信号进行复位会导致异常请求。这具有任何异常中最高的优先级，并且始终被接受。

### 不可屏蔽中断

不可屏蔽中断由向 CPU 输入不可屏蔽中断信号生成，并且仅在系统中被认为发生了致命故障时才使用。

### 中断

中断由向 CPU 输入中断信号生成。优先级最高的中断可以被选择为快速中断进行处理。

### 无条件陷阱

当执行 INT 或 BRK 指令时，将生成无条件陷阱。

### 异常处理过程

对于异常处理，部分处理由硬件自动处理，部分由用户编写的程序（异常处理程序）处理。图 2-5 显示了接受除复位以外的异常时的处理过程。

请注意，中断分为普通中断和快速中断两种类型。与普通异常相比，快速中断在保存和恢复 CPU 状态方面提供了更多的硬件协助。快速中断可以由固件动态分配给各种中断源。

### 图 2-5 RX600 异常序列

![](img/ef2060a572efd7e3a5e73acf821080ba_691_0.png)

接受异常后，RX CPU 的硬件处理随后进行向量访问以获取分支目标地址。每个异常都分配了一个向量地址。给定异常的处理程序分支目标地址写入每个向量地址。该组合称为向量。

向量地址以两种类型的表格存储在闪存中：固定表和可重定位表。每个表中的每个向量由四个字节组成，并指定相应异常处理程序开始的地址。固定向量表始终从地址 0xFFFFFFC 开始，包含复位向量，而从那里开始的较低地址包含不可屏蔽中断、浮点异常、未定义指令异常和特权指令异常的向量条目。可重定位向量表是一个 1024 字节的区域，最多可容纳 256 个异常处理程序地址。该表的基地址 (IntBase) 由初始化固件或启动代码指定。BRK 指令向量始终分配给此可重定位表的第一个条目，其余 255 个条目分配给按产品定义的所有其他异常。

RX CPU 的硬件预处理负责保存程序计数器 (PC) 和处理器状态字 (PSW) 的内容。对于快速中断，内容分别保存在备份 PC (BPC) 和备份 PSW (BPSW) 中。对于其他普通异常，内容保存在堆栈区域中。

异常处理程序中将要使用的除 PC 和 PSW 以外的通用寄存器和控制寄存器，必须由用户程序代码在异常处理程序开始时保存在堆栈上。

可以通过配置编译器来分配最多四个 16 个 RX 通用寄存器（R12 到 R15）专用于异常处理，不允许其他进程使用这些特定寄存器，从而采用一种技术来减少中断延迟。这消除了在异常处理程序期间将通用寄存器保存到堆栈并从堆栈恢复的需要，在执行实际异常处理程序任务之前和之后节省了时钟周期。

大多数异常处理程序处理完成后，在程序控制下保存的寄存器将被恢复，并执行 RTE 指令以将执行从异常处理程序恢复到原始程序。

从快速中断返回时，改用 RTFI 指令。但是，对于不可屏蔽中断，应结束程序或重置系统，而不返回到原始程序。





由 RX CPU 执行的硬件后处理负责恢复 PC 和 PSW 寄存器的异常前内容。对于快速中断，BPC 和 BPSW 寄存器的内容分别恢复到 PC 和 PSW 寄存器。对于其他普通异常，内容从堆栈区域恢复到 PC 和 PSW 寄存器。

异常以多种处理方式和时机被接受。例如，当前正由 CPU 执行的指令将：

- 1. 当发生复位、未定义指令、特权指令或浮点异常时，立即取消。
- 2. 如果发生中断且指令是重复乘累加（RMPA）或许多字符串操作指令之一，则立即挂起并稍后恢复。
- 3. 完成；对于未在 #2 中列出的指令，中断处理将在指令之间的下一个断点处进行。
- 4. 完成；无条件陷阱的异常处理将在所有指令的下一个断点处发生。

## 2-7 µC/OS-III 感知中断处理

中断服务例程（ISR）可分为内核感知 ISR 或非内核感知 ISR。内核感知 ISR 是指需要通过与 µC/OS-III 交互来通知任务发生了事件的 ISR。OSTickISR() 是内核感知 ISR 的一个示例（参见第 829 页的附录 A），因为它处理 µC/OS-III 来处理系统时钟节拍。所有内核感知 ISR 都应模仿 OSTickISR()。

如果 ISR 不需要向任务发送信号或消息，则称为非内核感知 ISR。因此，响应中断所需完成的所有工作都在 ISR 本身中处理。非内核感知中断通常用于 ISR 非常短以及高速率中断的情况。换句话说，适用于发生频率极高且处理量很小的中断。

ISR 是否允许为内核感知取决于用于禁用中断的中断掩码的值。具体而言，这在 µC/CPU 模块的“关键段配置”部分中确定（参见 CPU.H）。

在 RX600 上，非内核感知中断必须分配高于中断掩码级别的优先级。例如，如果中断掩码（使用 set_ipl()）设置为 12，则内核感知中断必须分配到 1 到 12 级，非内核感知中断从 13 级及以上（参见第 855 页的 A-7 节“内核感知中断与非内核感知中断”）。

## 2-8 零等待状态闪存，最高 100MHz

印刷时，瑞萨电子的所有 RX600 MCU 均采用高速 90 nm 闪存设计，读取速度最高可达 100 MHz（10 ns）。大多数其他 MCU 制造商使用的闪存技术读取速度限制在约 20 至 50 MHz。随着 MCU 工作频率超过闪存读取速度，较慢的闪存比较快的闪存需要更多的等待状态。每增加一个等待状态，CPU 从闪存获取指令所需的等待时间就越长，最终，高频下的 MCU 性能会下降。图 2-6 显示了等待状态对 MCU 性能的影响。为了最大限度地减少因闪存较慢而导致的性能损失，大多数 MCU 制造商使用 64 位或更宽的带缓存的预取缓冲区。然而，当 CPU 执行非顺序代码（例如嵌入式控制应用中经常发生的情况）时，这种技术无法完全克服性能损失。RX600 MCU 采用快速 100 MHz 64 位宽闪存和简单的 64 位宽、4 深度、最多可容纳 32 条指令的预取队列相结合的方式，在所有速度下为 CPU 提供持续的指令流。对于非线性代码执行（例如分支），如果分支指令不在预取队列中，RX600 的闪存访问最大延迟仅为一个 CPU 时钟（10 ns）。这个 CPU 时钟就是重新加载由分支操作启动的新指令流到预取队列所需的全部时间。如果分支指令已经在预取队列中，则不需要额外的 CPU 时钟，执行将无延迟地继续。因此，RX 不需要等待状态，也不需要缓存方法来减少非线性代码执行的延迟。

![](img/ef2060a572efd7e3a5e73acf821080ba_695_0.png)

图 2-6 带有 100MHz 片上闪存的 RX62N

## 2-9 瑞萨 RX62N

本书用于演示的特定 RX600 MCU 组成员是 RX62N。这款 100 MHz MCU 具有刚才描述的 RX CPU 内核，此外还拥有最高 512 kB 的零等待状态闪存、最高 96 kB 的 SRAM、32 kB 的数据闪存，以及 10/100 以太网、USB-FS 主机/设备/OTG、CAN 等连接功能。框图如图 2-7 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_696_0.png)

图 2-7 RX62N 框图

以下是 RX62N 上众多外设中仅有几个的简要描述，这些外设可显著卸载 CPU 工作并增强连接性。

### DMAC（直接存储器访问控制器）

RX62N 上有四个可编程的 DMAC 通道，用于管理外设与存储器、存储器与存储器、外设与外设之间的数据移动，且 CPU 介入开销极小。这些传输在 RX62N 内部的独立物理总线上后台进行，消除了对 RX CPU 即时本地总线用于代码和数据访问的任何限制。DMAC 通道以多种灵活模式运行，包括普通传输、重复传输以及带有突发和周期窃取选项的块传输。还有一个非常有用的选项，即在每次传输后通过递增、递减或偏移量加法自动更新数据传输地址。DMAC 可设置为由片上外设（包括定时器、串行通道、A/D 转换器，以及外部中断引脚和软件）自动激活。

### EXDMAC（外部直接存储器访问控制器）

RX62N 上有两个 EXDMAC 通道，与 DMAC 非常相似，但 EXDMAC 通道控制的是 RX62N 芯片外部的数据移动，而不是操作芯片内部的数据。这意味着 RX62N 可以协调数据从一个外部存储器或设备移动到另一个存储器或外部设备，且数据永远不会进入 RX 芯片。一个很好的例子是 RX62N 使用 EXDMAC 驱动 TFT-LCD 面板。图形图像数据存储在外部 SDRAM（帧缓冲区）中，EXDMAC 自动将图形数据从 SDRAM（一个外部设备）移动到 TFT-LCD 面板（另一个外部设备），以 60 Hz 的速率刷新面板。所有这些操作的 CPU 开销都很小，因为图形数据永远不会进入 RX62N 芯片。

### DTC（数据传输控制器）

DTC 执行的任务与 DMAC 类似。也就是说，触发时，DTC 在无需 CPU 干预的情况下将数据从一个存储位置传输到另一个位置。这减轻了 CPU 的负载，为应用程序和控制任务释放了处理能力。它与 DMAC 的区别在于，数据传输的配置数据是从基于 RAM 的表中实时加载的。这有优势，即可提供比 DMAC 更多的传输通道，因为通道数量仅受可用 RAM 限制。由片上外设模块中断激活的数据传输可以独立于 CPU 完成。每个中断源的传输模式可选择。DTC 支持多种传输模式：普通模式、重复模式或块传输模式。数据传输可指定为字节（8 位）、字（16 位）或长字（32 位）。激活 DTC 的中断也可以发送到 CPU。在一次数据传输完成后可以请求 CPU 中断。最后，在所有指定的数据传输完成后可以请求 CPU 中断。

### MTU2（多功能定时器单元）

RX62N 拥有两个 MTU 定时器单元，可用于复杂的电机控制，或通用定时器/计数器/PWM 功能。每个单元基于六个 16 位定时器通道，提供最多 16 条脉冲输入/输出线和三条脉冲输入线。MTU 可配置为提供 21 个输出比较和输入捕获寄存器。脉冲输出模式可设置为：翻转、PWM 和互补 PWM。MTU 允许多个计数器同步。互补 PWM 输出模式允许用于 3 相逆变器控制的非重叠波形输出、自动死区时间设置、0% 到 100% PWM 占空比值可指定、A/D 转换延迟功能，以及在波峰或波谷处跳过中断。复位同步 PWM 模式允许正负相位的三相 PWM 波形，并可以所需的占空比值输出。相位计数模式允许两相编码器脉冲计数。每个 MTU2 单元均由 DMAC 和 DTC 单元支持。

### TMR（8 位定时器）

RX62N 上有两个 TMR 通道，每个定时器单元为 8 位，支持计数、比较、脉冲和 PWM 输出。这些定时器单元常用于 SCI 串行接口的波特率生成。TMR 通道由 DTC 支持。

### CMT（比较匹配定时器）

RX62N 提供两个 16 位比较匹配定时器。每个 CMT 通道均由 DMAC 和 DTC 单元支持。这些定时器实际上由 µC/OS-III 使用：CMT0 用于生成时钟节拍中断，CMT1 用于时间测量。

### RSPI（瑞萨串行外设接口）

RX62N 上有两个 RSPI 通道。每个通道支持主机、从机和多主机模式，时钟速率最高可达 18 MHz。支持所有标准 SPI 时钟同步传输模式，并在运行时配置，包括所有时钟相位、时钟极性和 MSB/LSB 位顺序的组合。支持 8 到 32 位的可变数据长度传输。在单主机模式下，最多可控制四个从机。最多三个从机



可在多主机模式下控制。数据采用双缓冲以提高吞吐量。每个RSPI通道都有一个简单的RX CPU接口，包含多个寄存器和四个中断。RSPI通道由DMAC和DTC单元支持。

## RIIC (RENESAS I²C总线)

RX62N上有两个RIIC通道。每个通道都支持最高1 Mbps传输速率的主机、从机和多主机模式。每个RIIC通道都有一个简单的RX CPU接口，包含多个寄存器和四个中断。硬件负责处理所有低级I²C数据传输，包括总线仲裁、超时、重新启动、握手、时钟拉伸和时钟保持，以调整主机和从机设备之间不同的速度，以及使用确认位。RIIC通道由DMAC和DTC单元支持。

## 串行通信接口 (SCI)

RX62N有六个SCI通道，每个通道都能进行异步和时钟同步传输。SCI通道还可以处理用于ID卡的智能卡ISO/IEC 7816-3协议。支持多种UART模式，包括多处理器通信（9位UART），速度超过3 Mbps。每个SCI通道都有一个简单的RX CPU接口，包含多个寄存器和四个中断。硬件负责处理所有低级SCI数据传输，并且发送和接收路径中的数据采用双缓冲以提高吞吐量。SCI通道由DMAC和DTC单元支持。

## USB (通用串行总线 - 主机/设备/OTG)

RX62N上最多有两个USB接口，每个接口都支持USB 2.0全速模式（12 Mbps），Host、Device或OTG操作可通过固件选择。每个接口提供10个端点（EP0到EP9），并包含用于主机和设备模式的片上收发器（OTG需要外部电路）。标准命令由硬件自动处理。USB外设支持四种USB传输类型：控制传输、批量传输、同步传输和中断传输。支持DMAC和DTC传输，数据可以自动流入或流出RX62N芯片中的共享SRAM。还有一个专用于USB外设发送和接收数据的2 kB FIFO，以最大限度地提高吞吐量。RX62N USB控制器由Micrium的µC/USB-Host/Device/OTG支持。

## 以太网控制器（介质访问控制器或MAC）

RX62N具有一个介质访问控制（MAC）单元，该单元基于IEEE-802.3格式以10或100 Mbps速率组装和拆分数据帧。MAC包含一个用于发送的2 kbytes FIFO和一个单独的用于接收的2 kbytes FIFO。MAC允许全双工和半双工通信。以太网控制器支持MII标准（介质独立接口）和RMII标准（缩减介质独立接口）连接到外部PHY设备。以太网控制器的数据由专用DMA控制器（即EDMAC）管理，以最大限度地提高数据吞吐量。RX62N以太网控制器由Micrium的µC/TCP-IP及其互补协议栈（DHCP、DNS、FTP、HTTP、POP3、SMTP、SNTP、Telnet等）支持。

## CAN（控制器局域网）

RX62N具有一个支持ISO11898-1 CAN协议标准的CAN接口，运行速率为1 Mbps。该接口支持32个消息邮箱，每个邮箱都可配置为发送或接收，其中最多八个邮箱可以配备FIFO支持以提高吞吐量。有八个接受过滤器应用于这些邮箱，以减少CPU在过滤哪些消息发往CAN总线上的RX62N时的开销。还支持消息的自动时间戳。RX62N CAN控制器由Micrium的µC/CAN支持。

## 外部总线

RX62N在较大的封装（144引脚和176引脚）中支持外部非复用数据总线，最多有32条数据线和24条地址线。有八个可用的存储区域，每个区域都有单独的片选信号和可编程时序。还支持SDRAM内存。

## 2-10 摘要

RX CPU是一种独特的架构，它将CISC和RISC理念理想地结合起来，以实现最低的时钟周期/指令率，同时尽可能减小内存占用大小。由于该RX内核（1.65 DMIPS/MHz）构建在100 MHz无等待状态闪存平台上，因此它提供了大量的确定性CPU处理能力，可为嵌入式系统增加丰富的功能。除此之外，RX的硬件浮点（FPU）和乘累加（MAC）单元的存在使RX的能力超越了标准实时嵌入式控制，进入了数字信号控制器类别。

随本书附带的瑞萨演示套件上的RX62N MCU是目前可用的众多RX600器件之一，未来还将推出更多新品种。有广泛的RX600器件可供选择，涵盖多种存储器和封装尺寸，以及多种不同的通信和模拟功能。要了解整个RX MCU系列，请访问www.renesas.com/rx。

# 第3章 设置

本章介绍了如何在瑞萨演示套件YRDKRX62N上设置运行基于µC/OS-III的项目的环境。

假设以下元素可用：

- 运行32位或64位Windows-XP、Vista或Windows 7的基于Windows™的PC
- 瑞萨演示套件YRDKRX62N以及随RDK附带的USB电缆
- 安装光盘（或Web安装程序）以提供以下软件开发工具：
  - 瑞萨高性能嵌入式工作室（HEW）版本4.08或更高版本
  - GNU工具链（由KPIT Cummins维护）
  - Micrium的µC/Probe
  - 随本书附带的示例代码
  - Segger J-Link Lite调试器

所有所需软件的安装光盘内容或Web安装程序可在以下网页找到：

```
http://www.renesas.com/rdkrx62ninstall
```

本书支持可在以下网址找到：

```
http://www.renesasrulz.com/rdkrx62n
```

### 3-1 下载“HEW”

随本书提供的示例是使用高性能嵌入式工作室（HEW）版本4.08开发的。HEW提供了一个基于GUI的集成开发环境（IDE），用于开发和调试瑞萨微控制器的嵌入式应用程序。示例中使用的编译器是KPIT Cummins GNU.RX编译器，因为瑞萨RX编译器有60天的评估期。瑞萨免费提供其RX编译器的此‘评估’版本。在评估期间，瑞萨RX编译器没有_任何限制_。评估期结束后，瑞萨RX编译器将链接器的输出限制为128 kbytes的大小（代码和数据均包括在内）。

HEW是一个功能强大且易于使用的工具套件，具有行业标准用户界面，并采用模块化方法设计，可无缝集成针对各种调试平台（包括模拟器、仿真器、评估板和演示套件）的系列特定C/C++编译器和调试器元素。这为用户提供了一个单一界面，以充分利用开发工具的高级功能，贯穿整个开发周期，从器件评估到代码开发完成。

HEW使每个流程都能使用合适的工具。HEW支持多工具链集成，使得在单一用户界面下可以开发任意数量的项目。

HEW消除了在编码和调试操作之间或在不同目标之间切换环境的需要，因为所有瑞萨软件和硬件开发工具都在同一单一用户界面下受到支持。

为了方便读者，入门所需的一切都位于以下链接：

```
www.renesas.com/rdkx62ninstall
```

可供下载的单个可执行文件，执行后将安装以下工具和文件：

- HEW（高性能嵌入式工作室）– IDE
- RX工具链（C/C++编译器、汇编器、链接器）





- 3 RX 调试器/Segger J-Link 调试器
- 4 Micrium 文件：
- a. 示例文件
- b. RX62N 移植
- c. µC/Probe
- 5 带有以下已加载文档的手册导航器：原理图、RX62N & RX621 组硬件手册、RX 软件手册、YRDKRX62N 用户手册

此外，所有这些文件的单独下载可在此处获取：

www.renesas.com/rdkrx62n

## 3-2 下载文档

最新的 RX62N 硬件和软件手册可从 Renesas 网站下载：

| 描述 | 文档文件名 |
| :--- | :--- |
| RX62N & RX621 组硬件手册 | rei09b0552_rx62nm.pdf |
| RX 软件手册 | rei09b0435_rxsm.pdf |
| YRDKRX62N 用户手册 | ren10b0009_yrdkrx62n_users_manual.pdf |

表 3-1 可从 Renesas 获取的推荐文档

## 3-3 下载 µC/Probe

µC/Probe 是一款屡获殊荣的基于 Microsoft Windows 的应用程序，允许用户显示或更改连接嵌入式目标中几乎任何变量或内存位置的值（运行时）。有关简要介绍，请参见第 869 页的附录 C，“µC/Probe”。

本书中描述的所有示例均使用 µC/Probe，并允许获取正在运行应用程序的运行时可见性。µC/Probe 有两个版本：

µC/Probe 的完整版包含在所有 µC/OS-III 许可证中。完整版支持 RS-232C、TCP/IP、USB、J-Link 和其他接口。完整版允许用户显示或更改无限数量的变量。

µC/Probe 的试用版不限时，但仅允许用户显示或更改最多八个应用程序变量。但是，试用版允许用户监视任何 µC/OS-III 变量，因为 µC/Probe 了解 µC/OS-III。

两个版本均可从 Micrium 网站获取：

```
www.Micrium.com/probe
```

按照链接下载所需版本（或两者皆下）。必须在 Micrium 网站上注册才能继续下载。下载后，执行相应的 µC/Probe 安装文件：

```
Micrium-uC-Probe-Setup-Full.exe
Micrium-uC-Probe-Setup-Trial.exe
```

## 3-4 µC/OS-III 和 µC/TCP-IP 库

Micrium 和 Renesas 联手提供运行本书附带示例所需的库。

这些库作为可从 Renesas 网站获取的安装光盘的一部分下载：

```
www.renesas.com/rdkrx62ninstall
```

### 3-4-1 µC/OS-III

µC/OS-III 以可链接库格式提供。该库已针对速度和大小进行优化编译，但存在下文列出的限制。但是，µC/OS-III 许可证持有者将获得 µC/OS-III 的完整源代码，因此可以轻松解除所有这些限制。

- 可链接库仅支持 16 个不同的优先级（0 到 15），但允许优先级 0 到 14 上有无限数量的任务（15 保留给空闲任务）。

- 库不支持轮询调度。

- 可链接库不支持 µC/OS-III 多挂起功能。

- 库不执行 API（应用程序编程接口）参数检查，不验证对象类型（将信号量传递给信号量 API），也不验证仅从 ISR（中断服务例程）调用有效 API。禁用这些功能的副作用是提高 µC/OS-III 的性能。

- 库不允许在运行时删除内核对象，不支持 OSTimeDlyResume() API，不支持软件定时器（OSTmr???()），不支持内存分区（OSMem???()）且不支持任务寄存器（OSTaskReg???()）。

- 最后，该库已按“直接发布”模式编译。

### 3-4-2 µC/TCP-IP 和 µC/DHCPc

µC/TCP-IP 和 µC/DHCPc 以可链接库格式提供，主要是为了允许 µC/Probe（参见第 869 页的附录 C，“µC/Probe”）使用以太网连接运行。这些库已针对速度和大小进行优化编译，但也存在下文列出的限制。但是，µC/TCP-IP 许可证持有者将获得 µC/TCP-IP 的完整源代码，因此可以轻松解除所有这些限制。

- µC/TCP-IP 仅支持一个配置了一个 IP 地址的接口

- 已禁用环回模式

- ARP 缓存仅包含三个条目

- 最多允许十个套接字

- 已禁用 select() API

µC/DHCPc 库提供完整功能，因此允许客户端从 DHCP 服务器获取 IP 地址，或在直接连接到 PC 时获取 IP 地址（这称为“AutoIP”或链路本地地址分配）。

## 3-5 瑞萨信号处理库 (SPL)

瑞萨信号处理库 (SPL) 是一组实现滤波器函数和信号处理原语的例程。SPL 已针对基于 RX600 内核的处理器进行性能优化。该库免费提供给使用基于 Renesas RX600 的 MCU 器件的用户。它以目标文件形式分发，用户必须同意点击式许可协议。SPL 实现了典型信号处理应用中一些最常用的函数，例如语音处理、数字滤波器、图像处理等。该库附带用户手册和示例工作区。

## 3-6 本书的 µC/OS-III 项目

安装后，本书附带的所有文件均放置在 \Micrium\Software 目录下，如图 3-1 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_708_0.png)

图 3-1 书籍下载目录

\EvalBoards 子目录的内容将在下一节中详细讨论。其他子目录包含各种 Micrium 模块及其各自的文档目录。

### 3-6-1 \EvalBoards 目录

这是存放所有评估板示例的标准 Micrium 子目录。该目录包含按制造商组织的演示/评估板的其他子目录。在此情况下，\Renesas 是 YRDKRX62N 板的制造商，项目使用带有 GNURX 编译器的 HEW 编译。因此，项目文件位于：

```
\EvalBoards\Renesas\YRDKRX62N\GNURX
```

\EvalBoards\Renesas\YRDKRX62N\GNURX 包含使用 GNURX 编译器的主 HEW IDE 工作区，其中包括本书提供的所有项目。具体来说，文件 GNURX.hws 是使用瑞萨高性能嵌入式工作室打开的工作区。

\EvalBoards\Renesas\YRDKRX62N\BSP 包含用于支持 YRDKRX62N 演示板上外设的板级支持包 (BSP) 文件。BSP 是一组封装对板上外设访问的函数。具体来说，可用的函数包括打开或关闭板载 LED、在 LCD 上显示字符或字符串等。此子目录包含以下文件：

```
bsp.c
bsp.h
bsp_ad7420.c
bsp_ad7420.h
bsp_adx1345.c
bsp_adx1345.h
bsp_gicd.c
bsp_gicd.h
bsp_tick_a.s
bsp_tick_c.c
\DSPLib
rtadspLib.h
SPLib_rx600_s1.a
\Glyph
\TCP/IP-V2
net_bsp.c
net_bsp.h
net_bsp.a.s
net_phy_dp83640.c
net_phy_dp83640.h
\uCOS-III
bsp_os.c
bsp_os.h
```

GNURX 目录包含示例项目子目录：

- \uCOS-III-Ex1
- \uCOS-III-Ex2
- \uCOS-III-Ex3
- \uCOS-III-Ex4
- \uCOS-III-Ex5
- \uCOS-III-Lib

这些示例项目如下：

\EvalBoards\Renesas\YRDKRX62N\GNURX\uCOS-III-Ex1 提供一个简单项目，演示如何正确初始化和启动基于 µC/OS-III 的应用程序。该项目在第 4 章“在 YRDKRX62N 上运行 µC/OS-III 和 µC/Probe”第 715 页中描述。

\EvalBoards\Renesas\YRDKRX62N\GNURX\uCOS-III-Ex2 演示 RX62N 中可用的加速度计。评估板的倾斜度由加速度计捕获，以点亮 LED 圆圈中的一个 LED。该项目在第 5 章“使用加速度计的 PCB 倾斜方向”第 735 页中描述。

\EvalBoards\Renesas\YRDKRX62N\GNURX\uCOS-III-Ex3 提供一个在 µC/OS-III 上测量一些性能指标的项目。该项目在第 6 章“可自定义的性能测量”第 749 页中描述。

\EvalBoards\Renesas\YRDKRX62N\GNURX\uCOS-III-Ex4 提供使用脉冲宽度调制 (PWM) 的变频驱动器 (VFD) 电机控制仿真。对于仿真，使用单个 PWM 输出，并对该输出进行滤波以产生 50 至 200 Hz 之间频率的正弦波。生成的正弦波使用 ADC 重新采样，并对采样信号执行快速傅里叶变换 (FFT)。然后使用测量的频率来改变安装在 YRDKRX62N 上的 12 个 LED 的旋转频率。该项目在第 7 章“电机驱动仿真”第 763 页中描述。





\EvalBoards\Renesas\YRDKRX62N\GNU RX\uCOS-III-Ex 提供了一个带有 Web 服务器的项目。该项目结合了 µC/OS-III、µC/TCP-IP、µC/DHCPc 和 µC/HTTPs，为 YRDKRX62N 评估板的温度传感器和 LED 提供 Web 界面。该项目在第 8 章“Web Server 示例”第 777 页中有所描述。

\EvalBoards\Renesas\YRDKRX62N\GNU RX\uCOS-III-Lib 是存放所有库文件的目录。该目录还包含用于配置这些库的头文件。这些库是为 RX62N 编译的，用于运行本书提供的示例，也可能运行读者创建或修改的示例。这些库包括：

- uC-CPU.a 是一个可链接的目标文件，包含 µC/CPU 模块的代码。µC/CPU 包含 CPU 特定的 typedef、#define、宏和函数。有关更多详细信息，请参见附录 B“µC/CPU 移植到 RX62N”第 859 页。

- uC-DHCPC-V2.a 是一个可链接的目标文件，包含 µC/DHCPc 模块的代码，该模块由 TCP/IP 堆栈用于从路由器或运行 AutoIP 或 Link-Local 地址分配的基于 Windows 的 PC 获取 IP 地址。

- uC-HTTPS.a 是一个可链接的目标文件，包含 µC/HTTPs 模块的代码，该模块由 Web 服务器示例使用。

- uC-LIB.a 是一个可链接的目标文件，包含 µC/LIB 模块的代码，该模块由 µC/TCP-IP 堆栈使用。

- uCOS-III.a 是一个可链接的目标文件，包含 µC/OS-III 的代码。

- uC-TCPIP-V2.a 是一个可链接的目标文件，包含 µC/TCP-IP 堆栈的代码，该堆栈用于运行 µC/Probe。

## 3-7 将 YRDKRX62N 连接到 PC

有三种方法可以将 YRDKRX62N 连接到 PC。假设 PC 运行的是 Microsoft Windows XP、Windows Vista 或 Windows 7。

- 1 使用 RS-232C 连接用于 µC/Probe
- 2 使用直接连接到 PC 的以太网电缆
- 3 使用通过路由器连接的以太网电缆

### 3-7-1 连接 YRDKRX62N (RS-232C)

图 3-2 显示了使用 RS-232C 电缆将 YRDKRX62N 连接到 PC 的简单框图，以便使用此类接口的 µC/Probe。

![](img/ef2060a572efd7e3a5e73acf821080ba_712_0.png)

图 3-2 用于 µC/Probe 的 RS-232C YRDKRX62N 设置

### 3-7-2 连接 YRDKRX62N (以太网 – 自动 IP)

图 3-3 显示了使用以太网电缆将 YRDKRX62N 连接到 PC 的简单框图，用于 µC/Probe，无需路由器。

![](img/ef2060a572efd7e3a5e73acf821080ba_713_0.png)

图 3-3 用于 µC/Probe 的以太网 YRDKRX62N 设置（无路由器）

### 3-7-3 连接 YRDKRX62N (以太网 & 路由器)

图 3-4 显示了使用以太网电缆将 YRDKRX62N 连接到 PC 的简单框图，用于 µC/Probe，但使用路由器获取 IP 地址。

![](img/ef2060a572efd7e3a5e73acf821080ba_714_0.png)

图 3-4 用于 µC/Probe 的以太网 YRDKRX62N 设置（使用路由器获取 IP 地址）

## 在 YRDKRX62N 上运行 µC/OS-III 和 µC/Probe

本章演示了使用瑞萨 HEW 构建基于 µC/OS-III 的应用程序是多么容易。瑞萨演示套件 YRDKRX62N 如图 4-1 所示，是示例的基础。

![](img/ef2060a572efd7e3a5e73acf821080ba_716_0.png)

图 4-1 瑞萨 YRDKRX62N

第一个项目展示了一个简单的项目，演示如何正确初始化和启动基于 µC/OS-III 的应用程序。此示例允许将所有必要组件组合在一起，以便用于更高级的示例。假设已按照第 3 章第 713 页所示的设置，其中 PC 通过路由器使用以太网连接与 YRDKRX62N 进行接口通信。

在继续之前，必须正确安装高性能嵌入式工作坊 (HEW)。使用 USB 电缆将 YRDKRX62N 演示板的 J-Link 调试器连接到 PC 的 USB 端口。调试器连接器在演示板上标记为 J-Link USB。调试器还为板子供电，因此在调试期间，无需连接电源。

启动 HEW 时，将显示“欢迎！”对话框。选择“浏览到另一个项目工作区”，在“打开工作区”对话框中，导航到以下路径打开 GNU RX.hws 文件：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNU RX\GNU RX.hws
```

图 4-2 中的对话框显示了 GNU RX.hws 所在的目录。

![](img/ef2060a572efd7e3a5e73acf821080ba_717_0.png)

图 4-2 打开 HEW 工作区

工作区中保存了作为最后一个活动项目的 uCOS-III-Ex1 项目。此示例 #1 项目已保存在 DefaultSession 配置中。为了允许调试目标，需要为调试会话选择 J-Link 配置。在 HEW 应用程序窗口的右上角，有一个标记为 DefaultSession 的下拉框。单击下拉框并选择 JLink 作为调试目标。将出现一条消息框，提示保存对当前调试会话的修改。单击“是”按钮以确认。

## 4-1 连接到目标

HEW 尝试连接到 YRDKRX62N 板载 J-Link。在此连接过程中，将显示一系列对话框窗口。第一个对话框窗口如图 4-3 所示。第一个可用的仿真器被选为与评估板通信的接口。仿真器序列号（位于仿真器外壳上）可用于区分连接到 PC 的多个评估板。选择正确的仿真器后，单击“确定”按钮以接受设置。

![](img/ef2060a572efd7e3a5e73acf821080ba_718_0.png)

图 4-3 选择仿真器模式

HEW 然后尝试连接到目标并显示图 4-4 中的对话框。在此步骤期间，与评估板没有交互。当过程的这部分完成时，对话框会自动关闭。

![](img/ef2060a572efd7e3a5e73acf821080ba_719_0.png)

连接对话框之后，将出现配置属性对话框窗口，如图 4-5 所示。此对话框负责设置输入时钟频率。YRDKRX62N 上使用的晶体频率为 12 MHz。对话框窗口中输入时钟字段的值必须与晶体频率匹配。正确输入此值后，单击“确定”按钮以接受设置。

![](img/ef2060a572efd7e3a5e73acf821080ba_719_1.png)

最后，首次打开示例工作区时，HEW 窗口左上角应类似于图 4-6。与其他项目相比，标记为 µCOS-III-Ex1 的项目是粗体，这表示工作区中的活动项目。

![](img/ef2060a572efd7e3a5e73acf821080ba_720_0.png)

图 4-6 HEW 下的 µC/OS-III 项目工作区

## 4-2 运行项目

在运行项目之前，必须先构建它。可以通过单击菜单 Build\Build，或按“F7”键的快捷方式来完成此任务。

要可视化项目中的文件，可以通过单击标签旁边的“+”号来展开项目。组内容可以以类似的方式展开。要展开或折叠项目中的所有组和子组，右键单击项目标签将显示上下文菜单“展开/折叠”以执行此任务。“uCOS-III-Ex1”项目中的文件如图 4-7 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_721_0.png)

图 4-7 展开的示例 #1 项目

构建项目后，可执行文件需要下载到评估板。此步骤可以设置为在构建过程后自动完成，也可以通过双击“下载模块”下的文件“uCOS-III-Ex1.x – 00000000”来手动完成（如图 4-7 所示）。除了双击外，在文件列表上右键单击会带上下文菜单，其中带有“下载”选项，执行相同的操作。为了将此过程配置为自动完成，必须更改调试设置。菜单“调试/调试设置...”打开调试设置对话框窗口。在选项选项卡中，必须选中复选框“构建后下载模块”，如图 4-8 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_722_0.png)

一旦可执行文件（即 uCOS-III-Ex1.x）已下载到目标，则必须重置目标才能运行应用程序。菜单“调试\复位并运行”，或图 4-9 所示的工具栏图标，执行此操作。

![](img/ef2060a572efd7e3a5e73acf821080ba_722_1.png)

此示例应用程序以几种不同的序列闪烁用户 LED。





## 4-3 运行 µC/PROBE

µC/Probe 的试用版是所提供的工具和示例“主安装”的一部分。

通过在 PC 上找到 µC/Probe 图标来启动 µC/Probe，如图 4-10 所示。顺便说一句，该图标代表一个“盒子”，“眼睛”可以看到盒子内部（这对应于嵌入式系统）。事实上，在 Micrium，我们喜欢说：“跳出框框思考，但使用 µC/Probe 看向框内！”

![](img/ef2060a572efd7e3a5e73acf821080ba_723_0.png)

图 4-10 µC/Probe 图标

图 4-11 显示了 µC/Probe 首次启动时的初始屏幕。

![](img/ef2060a572efd7e3a5e73acf821080ba_723_1.png)

图 4-11 µC/Probe 启动屏幕

单击“主菜单”图标打开主菜单，如图 4-12 所示。首先，在以前的项目列表中单击“uCOS-III-Ex1-Probe.wsp”以加载为此示例创建的工作区。如果工作区未在以前的项目列表中显示，则需要单击“打开”图标并通过文件浏览器导航到以下目录来定位工作区：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNU\uCOS-III-Ex1
```

![](img/ef2060a572efd7e3a5e73acf821080ba_724_0.png)

图 4-12 µC/Probe 的主菜单

用于演示此第一个示例的 µC/Probe 工作区如图 4-13 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_724_1.png)

图 4-13 示例 #1 的 µC/Probe 工作区

为了与目标通信，µC/Probe 通信协议需要配置为与目标中的通信协议匹配。再次单击“主菜单”图标打开主菜单。“选项”按钮打开用于配置此设置的对话框窗口。选项对话框窗口如图 4-14 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_725_0.png)

图 4-14 µC/Probe 的选项

在选项对话框窗口右侧的“设置”组面板中选择 TCP/IP。现在在“通信”类别中单击 TCP/IP 通信协议。图 4-15 显示了允许修改的 TCP/IP 参数。在测试设置中，DHCP 服务器分配给 YRDKRX62N 板的 IP 地址是 10.10.1.124（远程主机）。DHCP 服务器分配的 IP 地址可能会变化。因此，可能需要在“远程主机”字段中输入不同的 IP 地址。“远程端口”字段不需要任何更改，因为 YRDKRX62N 上的 µC/Probe 服务器代码默认设置为 9930。单击“确定”以接受更改。

![](img/ef2060a572efd7e3a5e73acf821080ba_726_0.png)

图 4-15 目标的 TCP/IP IP 地址和端口号

除了 TCP/IP 通信协议，µC/Probe 还支持通过板载 J-Link 调试器与 YRDKRX62N 通信。使用 µC/Probe 而非 J-Link 调试器的优势在于不需要 µC/Probe 目标端代码。要使用 J-Link 与目标通信，必须重复配置过程。再次单击“主菜单”图标打开主菜单。“选项”按钮打开用于配置此设置的对话框窗口。选项对话框窗口如图 4-14 所示。在选项对话框窗口右侧的“设置”组面板中选择 J-Link。现在在“通信”类别中单击 J-Link 通信协议。图 4-16 显示了允许修改的 J-Link 参数。要与 YRDKRX62N 通信，J-Link 接口模式必须设置为 JTAG。

![](img/ef2060a572efd7e3a5e73acf821080ba_726_1.png)

图 4-16 J-Link 接口设置

最后，单击“运行”图标（见图 4-13），让 µC/Probe 开始从目标收集任务信息并在 µC/Probe 内核感知屏幕上显示它，如图 4-17 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_727_0.png)

图 4-17 µC/Probe 的 µC/OS-III 内核感知

- F4-17(1) 第一列显示项目编号（1 到任务总数）。
- F4-17(2) 第二列显示每个任务的名称。任务名称在应用程序中创建任务时分配。
- F4-17(3) 第三列显示每个任务的优先级。µC/OS-III.lib.a 库配置为最多 16 个优先级（0 到 15）。空闲任务始终分配最低优先级（即，15）。
- F4-17(4) 下一列指示每个任务的状态。任务可以处于本书第一部分第 5 章“任务管理”第 83 页中描述的八种状态之一。空闲任务始终显示为就绪任务。时钟任务和定时器任务要么是就绪，要么是挂起，因为这两个任务都在等待（即，挂起）它们的内部任务信号量。统计任务显示为延迟，因为它每 1/10 秒调用一次 OSTimeDly()。
- F4-17(5) CPU 使用率列指示每个任务相对于系统的 CPU 使用率。OSStatTaskCPUUsage 指示应用程序消耗的总 CPU 使用率。
- F4-17(6) “CtxSwCtr”列指示任务执行的次数。换句话说，就是它被上下文切换到的次数。
- F4-17(7) “中断禁用时间”列指示运行相应任务时中断被禁用的最大时间量。
- F4-17(8) “调度器锁定时间”列指示运行相应任务时调度器被锁定的最大时间量。
- F4-17(9) 接下来的三列指示每个任务的堆栈使用情况。此信息由统计任务每秒收集 10 次。这些数字表示堆栈条目的数量。具体来说，在 RX 架构中，每个条目对应 4 个字节。
- F4-17(10) 接下来的五列提供每个任务内部消息队列的统计信息。如果任务不使用其任务消息队列，则其所有条目均为零。
- F4-17(11) 最后三列提供每个任务内部信号量的运行时统计信息。

## 4-4 示例代码如何工作

main() 的代码如清单 4-1 所示，其中初始化了系统并创建了应用程序任务：

```c
void main(void)
{
    OS_ERR err;

    CPU_IntDis();                                                (1)

    OSInit(&err);                                                (2)

    App_TaskStart();                                             (3)

    OSTaskCreate((OS_TCB     *)&AppTaskStartTCB,
                 (CPU_CHAR   *)"App Task Start",
                 (OS_TASK_PTR )AppTaskStart,
                 (void       *)0,
                 (OS_PRIO     )APP_TASK_START_PRIO,
                 (CPU_STK     *)&AppTaskStartStk[0],
                 (CPU_STK_SIZE)APP_TASK_START_STK_SIZE / 10u,
                 (CPU_STK_SIZE)APP_TASK_START_STK_SIZE,
                 (OS_MSG_QTY  )0u,
                 (OS_TICK     )0u,
                 (void       *)0,
                 (OS_OPT      )(OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR),
                 (OS_ERR     *)&err);

    OSStart(&err);                                                (5)

    while (1) {                                                      (6)
        ;
    }
}
```

清单 4-1 main()

- L4-1(1) main() 首先调用 CPU_IntDis()，确保禁用 CPU 中断（参见附录 B，“µC/CPU 移植到 RX62N”，第 859 页）。
- L4-1(2) 然后调用 OSInit() 来初始化 µC/OS-III。理想情况下，应用程序应验证 OSInit() 是否无错误返回，方法是验证 err 是否包含 OS_ERR_NONE（即值 0）。或者，可以使用调试器单步执行代码（跳过）并在 OSInit() 返回后停止。

根据所选配置选项，OSInit() 创建最多五个内部任务：空闲任务、时钟任务、中断队列处理程序任务、定时器任务和统计任务。

- L4-1(3) 设置所有应用程序钩子。应用程序钩子定义在 OS_APP_HOOKS.C 中。

- L4-1(4) OSTaskCreate() 创建名为 AppTaskStart() 的应用程序任务。OSTaskCreate() 包含 13 个参数，如本书第一部分附录 A，“µC/OS-III API 参考”第 383 页中所述。

AppTaskStartTCB 是任务使用的 OS_TCB。该变量在 APP.C 的“局部变量”部分中声明。

AppTaskStartStk[] 是用于声明任务堆栈的 CPU_STK 数组。在 µC/OS-III 中，每个任务都需要自己的堆栈空间。堆栈大小很大程度上取决于应用程序。在此示例中，堆栈大小通过 APP_TASK_START_STK_SIZE 声明，该大小在 APP_CFG.H 中定义。

APP_TASK_START_PRIO 确定启动任务的优先级，也在 APP_CFG.H 中定义。

应用程序应检查错误代码 ‘err’ 以确保调用成功。或者，可以使用调试器单步执行代码（跳过）并在 OSTaskCreate() 返回后停止。OSTaskCreate() 返回的错误代码可以检查并与 OS.H 上的错误列表（参见 OS_ERR_????）进行比较，以确定错误原因。

- L4-1(5) OSStart() 启动多任务过程。使用应用程序任务，µC/OS-III 在此示例中管理最多六个任务。但是，OSStart() 启动创建的任务中优先级最高的任务。在此示例中，最高优先级任务是 AppTaskStart()。

- L4-1(6) 在正常情况下，OSStart() 不应返回。但是，如果 OSStart() 确实返回，while (1) 允许在调试期间添加断点。因此，可以检查 OSStart() 返回的错误代码以确定错误原因（参见 OS.H 中的 OS_ERR_????）。




清单 4-2 显示了 AppTaskStart() 的代码，它是 µC/OS-III 在 main() 调用 OSStart() 后启动的第一个任务。

```
static void AppTaskStart (void *p_arg)
{
    OS_ERR  err;

#if (APP_CFG_TCPIP_MODULE_EN > 0u)
    NET_ERR  net_err;
#endif

    (void)&p_arg;

    BSP_Init();                                                (1)
    CPU_Init();                                                (2)
    OS_CPU_TickInit();                                         (3)

#if (OS_CFG_STAT_TASK_EN > 0)
    OSStatTaskCPUUsageInit(&err);                              (4)
#endif

    Mem_Init();                                                (5)

#if (APP_CFG_PROBE_COM_MODULE_EN > 0)
    AppProbeInit(&err);                                        (6)
#endif

    OSTaskCreate((OS_TCB     *)&AppBlinkyTaskTCB,              (7)
                 (CPU_CHAR   *)"Blinky Task",
                 (OS_TASK_PTR )AppBlinkyTask,
                 (void       *)0,
                 (OS_PRIO     )BLINKY_TASK_PRIO,
                 (CPU_STK     *)&AppBlinkyTaskStk[0],
                 (CPU_STK_SIZE)BLINKY_TASK_STK_SIZE / 10u,
                 (CPU_STK_SIZE)BLINKY_TASK_STK_SIZE,
                 (OS_MSG_QTY  )0u,
                 (OS_TICK     )0u,
                 (void       *)0,
                 (OS_OPT      )(OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR),
                 (OS_ERR     *)&err);

    BSP_GraphLCD_Init();                                       (8)
    AppGraphLCD_Demo();                                        (9)

#if (APP_CFG_TCPIP_MODULE_EN > 0u)
    AppTCPIP_Init(&net_err);                                   (10)
#endif
}
#ifdef CPU_CFG_INT_DIS_MEAS_EN
    CPU_IntDisMeasMaxCurReset();
#endif

AppTCBpCfg = DEF_TRUE;

OSTaskDel((AppTaskStartTCB,
           &err));

while (DEF_ON) {
    ;
}
}
```

清单 4-2 AppTaskStart()

- **L4-2(1)** AppTaskStart() 首先通过调用 BSP_Init()（参见 BSP.C）来初始化 YRDKRX62N 上使用的外设。BSP 代表板级支持包，它是一组用于与常见外设（如 LED、ADC、DAC、UART 等）接口的函数集合。换句话说，BSP 函数使使用这些外设变得容易。

- **L4-2(2)** 调用 CPU_Init() 以初始化 µC/CPU 模块提供的 CPU 服务。

- **L4-2(3)** 调用位于 BSP_TICK_C.C 中的 OS_CPU_TickInit() 来设置 µC/OS-III 时钟中断。时钟中断使用 CMT0。

- **L4-2(4)** 调用 OSStatTaskCPUUsageInit() 来确定 CPU 的“容量”。µC/OS-III 仅运行其内部任务 1/10 秒，并确定空闲任务循环的最大次数。循环次数被计数并存储在变量 OSStatTaskCtr 中。此值在 OSStatTaskCPUUsageInit() 返回前保存在 OSStatTaskCtrMax 中。OSStatTaskCtrMax 用于在添加其他任务时确定 CPU 使用率。具体来说，当向应用程序添加任务时，OSStatTaskCtr（每 1/10 秒重置一次）由空闲任务递增的次数会减少，因为其他任务消耗了 CPU 周期。CPU 使用率由以下公式确定：

```
OSStatTaskCPUUsage_{(k)} = (100 - \frac{100 \times OSStatTaskCtr}{OSStatTaskCtrMax})
```

OSStatTaskCPUUsage 的值可以通过 µC/Probe 在运行时使用圆形仪表或其他显示对象来显示。

- **L4-2(5)** 初始化 µC/LIB 内存管理服务。TCP/IP 堆栈使用此功能。

- **L4-2(6)** 调用 AppProbe_Init()（参见 APP_PROBE.C）来初始化 µC/Probe，以便通过 RS-232C 或 TCP/IP 使用。此外，µC/Probe 可以通过 J-Link 接口与 RX 一起使用。J-Link 接口可以同时由 µC/Probe 和 HEW 调试器使用。换句话说，µC/Probe 可以通过 RS-232C、TCP/IP 或 J-Link 的调试端口与 YRDKRX62N 进行接口通信。使用 J-Link 端口的好处是，与 RS-232C 或 TCP/IP 不同，不需要 µC/Probe 目标驻留软件。

- **L4-2(7)** 创建“blinky”任务（AppBlinkyTask()）。

- **L4-2(8)** 通过调用 BSP_GraphLCD_Init()（参见 BSP_GLCD.C）来初始化 OKAYA 96x64 图形 LCD。

- **L4-2(9)** 图形显示屏显示加粗的单词 "Micrium"，随后是下两行的 "uC/OS-III" 和 "uC/TCP-IP"，如下所示。

```
" Micrium "
"uC/OS-III"
"uC/TCP-IP"
```

- **L4-2(10)** 调用 AppTCPIP_Init() 以初始化此应用程序所需的所有必要 TCP/IP 堆栈服务。具体来说，µC/TCP-IP 堆栈与 µC/DHCPc 结合使用，以便通过此接口使用 µC/Probe。有关 TCP/IP 堆栈服务的更多详细信息将在后续章节中描述。

- **L4-2(11)** 调用 CPU_IntDisMeasMaxCurReset() 以重置 µC/CPU 模块的中断禁用时间测量功能。这样做是为了在测量最大中断禁用时间时不考虑初始化代码。

- **L4-2(12)** 然后删除启动任务，因为它不再需要。

- **L4-2(13)** 实际上 while 循环不是必须的，因为 OSTaskDel() 不应该返回。

## 4-5 摘要

Renesas HEW 是一个强大的工具，允许开发人员编辑、编译、汇编、链接和调试嵌入式应用程序。

µC/Probe 是一个强大的工具，允许在运行时显示和更改目标变量。试用版限制一次最多显示和/或更改八个应用程序变量。但是，由于 µC/OS-III 内核感知已内置到 µC/Probe 中，因此对 µC/OS-III 的重要运行时信息（任务状态、信号量、队列等）的显示没有限制。

µC/Probe 中的显示屏幕仅显示 µC/OS-III 变量。但是，µC/Probe 允许监控目标中的任何变量，只要该变量声明为全局或静态。事实上，将应用程序任务添加到任务列表中相当容易。

变量在 µC/Probe 数据屏幕上的更新速度取决于接口允许的速度。µC/Probe 通过以太网端口的 TCP/IP 连接进行演示。µC/Probe 还可以通过串行端口（RS-232C）和 J-Link 调试器进行接口通信。使用 RS-232C 和 TCP/IP 时，需要目标驻留代码才能与 µC/Probe 通信。因此，µC/Probe 仅在目标运行时才能更新工作区。当 µC/Probe 通过 J-Link 调试接口通信时，不需要目标驻留代码。

# 使用加速度计的 PCB 倾斜方向

本示例在第一个示例的基础上开发，并演示了以下内容：

- 使用加速度计确定评估板的倾斜度
- 在 I²C 驱动程序中使用互斥量以提供对该资源的独占访问
- 使用 µC/OS-III 延迟函数

在此演示中，RX62N 的 RIIC（Renesas I²C 总线接口）通道 0 用于与 Analog Devices ADXL345 加速度计通信。加速度计测量三个轴的重力加速度，其中两个轴用于确定板子的倾斜度。倾斜方向通过点亮圆形排列的 12 个 LED 中的一个来显示。通过仔细滚动板子，可以将点亮的 LED“滚”过圆圈。如果将板子放回平面（或原始倾斜表面），所有 LED 都会重新点亮。

启动 HEW 并打开以下工作区：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNUx\GNURX.hws
```

如图 5-1 所示，右键单击 HEW 工作区左上角的“uC/OS-III-Ex2”选项卡，并选择“设置为当前项目”。将出现一个消息框，询问是否保存会话设置中的修改。单击“否”以关闭消息框。HEW 将尝试连接到 YRDKRX62N 上的板载 J-Link，如第 4 章“连接到目标”（第 717 页）中所述。连接到目标后，按“F7”键以确保项目已构建。项目构建后，单击“是”以确认下载模块。如果出现请求定位文件的对话框，请单击“取消”以关闭它。




![](img/ef2060a572efd7e3a5e73acf821080ba_737_0.png)

图 5-1 选择示例 #2

## 5-1 运行项目

工作区项目已配置为在每次构建后自动将示例 #2 模块下载到 YRDKRX62N 评估板。如需手动强制将模块下载到目标板，请双击工作区窗口中“下载模块”下的“uCOS III Ex2.x”文件。要定位模块文件，请单击 uCOS-III-Ex2 旁边的“+”号展开项目，然后展开下载模块文件夹。

如需通过以太网运行 µC/Probe，应将以太网电缆连接到 YRDKRX62N。µC/Probe 还支持 J-Link 接口。最后，如图 5-2 所示，单击 HEW 中的复位/运行按钮，或按“Shift”+“F5”键。

![](img/ef2060a572efd7e3a5e73acf821080ba_737_1.png)

图 5-2 运行示例

在 TCP/IP 协议栈初始化期间，LED 按图 5-3 左侧所示的模式点亮（一半 LED 亮起）。一旦 TCP/IP 协议栈初始化完成，所有 LED 都将点亮，如图 5-3 右侧所示。LED 中的数字对应 YRDKRX62N 演示板上的 LED 编号。

![](img/ef2060a572efd7e3a5e73acf821080ba_738_0.png)

随时可以拿起 YRDKRX62N 评估板并进行旋转。此时，只有一个 LED 亮起，看起来就像是 LED 被重力拉动一样。旋转板子时，一个 LED 会沿着倾斜方向移动。通过小心地滚动板子，可以将亮起的 LED“滚”过圆圈。如果将板子放回平坦表面（或原始倾斜表面），所有 LED 都会重新点亮。

## 5-2 示例代码工作原理

本示例的大部分代码位于 APP.C、BSP.C、BSP_ADXL345.C 和 BSP_ADT7420.C 中。main() 与前一个示例中所示的 main() 相同。图 5-4 显示了本示例代码的框图。

![](img/ef2060a572efd7e3a5e73acf821080ba_739_0.png)

图 5-4 示例代码框图

- (1) YRDKRX62N 周围的温度由 Analog Devices ADT7420 温度传感器测量。
- (2) 使用 Analog Devices ADXL345 数字加速度计来测量评估板上的 g 力。加速度计配置为在 +/-16g 全分辨率模式下运行，产生 4 mg/LSB 的比例因子。加速度计能够在倾斜感应应用中测量重力的静态加速度，以及由于运动或冲击产生的动态加速度。这是笔记本电脑硬盘驱动器中使用的设备类型，用于使其能够感知是否正在掉落，如果是这样，则在撞击前快速将磁头移动到磁盘的安全部分。其他用途包括游戏控制器、手机和仪器设备。该特定加速度计具有单击和双击检测以及 32 级 FIFO 功能。
- (3) 温度传感器和加速度计均连接到 I2C 总线。通过 BSP 函数 BSP_RIIC0_MasterRd() 和 BSP_RIIC0_MasterWr() 访问 I2C 总线，这两个函数位于 BSP.C 中。使用互斥信号量（mutex）来确保任意给定时间只有一个任务访问总线。该 mutex 封装在上述两个 BSP 函数中，因此调用者无需实现类似的资源保护。
- (4) AppTempTask() 是一个每 10 毫秒运行一次以读取当前温度的任务。在本示例中，温度实际上未用于任何目的，除了演示使用 mutex 保护对共享资源（I2C 总线）的访问的正确方法。AppTempTask() 分别通过变量 AppTemp_F 和 AppTemp_C 输出华氏度和摄氏度的温度值。这些值可以使用 uC/Probe 轻松显示。
- (5) 当 AppTempTask() 需要从 ADT7420 读取当前温度时，会调用 BSP_Temp_Rd()（位于 BSP_ADT7420.C 中）。BSP_Temp_Rd() 反过来根据需要调用 BSP_RIIC0_MasterRd() 和 BSP_RIIC0_MasterWr()。
- (6) AppAccelTask() 是一个每 100 毫秒运行一次以获取加速度计 X 轴和 Y 轴当前加速度的任务。Z 轴在本示例中未使用，但如果为其他应用需要，也可以同样轻松地读取。AppAccelTask() 的代码将在下面进一步说明。
- (7) 通过调用位于文件 BSP_ADXL345.C 中的 BSP 函数来读取加速度计。有专用函数分别读取三个轴：BSP_Accel_X_AxisRd()、BSP_Accel_Y_AxisRd() 和 BSP_Accel_Z_AxisRd()。与温度传感器一样，这些函数反过来调用 BSP.C 中的 BSP_RIIC0_MasterRd() 和 BSP_RIIC0_MasterWr() 函数来访问 I2C 总线。
- (8) AppAccelTask() 如本章介绍中所述更新 LED。

AppAccelTask() 的代码如清单 5-1 所示，并分为两部分。

```
static void AppAccelTask (void *p_arg)
{
    OS_ERR      err;
    CPU_FP32    angle_radians;
    CPU_FP32    angle_degrees;
    CPU_INT16U  accel_x_axis;
    CPU_INT16S  accel_y_axis;
    CPU_INT16S  accel_z_axis;
    CPU_FP32    x;
    CPU_FP32    y;
    CPU_FP32    z;
    CPU_FP32    sum_x2_y2;

    (void)p_arg;

    angle_radians = 0.0f;
    angle_degrees = 0.0f;

    BSP_Accel_Init();                    (1)
    BSP_Accel_zerocal();                 (2)

    LED_Off(0);                          (3)

    while (DEF_ON) {                     (4)
        OSTimeDlyHMSM(0u, 0u, 0u, 100u,  (5)
                        OS_OPT_TIME_HMSM_STRICT,
                       &err);

        accel_x_axis = BSP_Accel_X_AxisRd();   (6)
        accel_y_axis = BSP_Accel_Y_AxisRd();
if ((APP_ACCEL_ZERO(accel_x_axis, BSP_Accel_X_Zero)) &&          (7)
(APP_ACCEL_ZERO(accel_y_axis, BSP_Accel_Y_Zero))) {
AppQuadrant = 5;
} else if ((APP_ACCEL_NEG(accel_y_axis, BSP_Accel_Y_Zero)) &&
(APP_ACCEL_ZERO(accel_x_axis, BSP_Accel_X_Zero))) {
AppQuadrant = 6;
} else if ((APP_ACCEL_POS(accel_y_axis, BSP_Accel_Y_Zero)) &&
(APP_ACCEL_ZERO(accel_x_axis, BSP_Accel_X_Zero))) {
AppQuadrant = 7;
} else if ((APP_ACCEL_POS(accel_x_axis, BSP_Accel_X_Zero)) &&
(APP_ACCEL_ZERO(accel_y_axis, BSP_Accel_Y_Zero))) {
AppQuadrant = 8;
} else if ((APP_ACCEL_NEG(accel_x_axis, BSP_Accel_X_Zero)) &&
(APP_ACCEL_ZERO(accel_y_axis, BSP_Accel_Y_Zero))) {
AppQuadrant = 9;
} else if ((APP_ACCEL_POS(accel_x_axis, BSP_Accel_X_Zero)) &&
(APP_ACCEL_POS(accel_y_axis, BSP_Accel_Y_Zero))) {
AppQuadrant = 3;
} else if ((APP_ACCEL_POS(accel_x_axis, BSP_Accel_X_Zero)) &&
(APP_ACCEL_NEG(accel_y_axis, BSP_Accel_Y_Zero))) {
AppQuadrant = 4;
} else if ((APP_ACCEL_NEG(accel_x_axis, BSP_Accel_X_Zero)) &&
(APP_ACCEL_POS(accel_y_axis, BSP_Accel_Y_Zero))) {
AppQuadrant = 2;
} else if ((APP_ACCEL_NEG(accel_x_axis, BSP_Accel_X_Zero)) &&
(APP_ACCEL_NEG(accel_y_axis, BSP_Accel_Y_Zero))) {
AppQuadrant = 1;
}
}
```

### 清单 5-1 AppAccelTask()，第 1 部分

- (1) 该任务首先初始化 ADXL345 加速度计。
- (2) 板子当前的静止位置被视为平放位置。很可能，YRDKRX62N 评估板是平放的，电子元件朝上。
- (3) 12 个 LED 都被关闭。BSP_LED_Off() 函数接受一个参数。指定 0 表示关闭所有 LED。非零值指定要打开哪个 LED。LED 函数位于 BSP.C 中。
- (4) 典型的 µC/OS-III 任务实现为无限循环。DEF_ON 在 LIB_DEF.H 中声明为非零值。
- (5) 无限循环首先调用 µC/OS-III OSTimeDlyHMSM() 函数。这允许任务挂起指定的小时、分钟、秒和毫秒数。在本示例中，任务挂起 100 毫秒。
- (6) 将 X 轴和 Y 轴加速度计读取到局部变量中。
- (7) 此代码根据倾斜确定要打开的 LED 的象限。不同的象限如图 5-5 所示（1 到 9）。假设板子的方向使得以太网连接器位于左侧（板子左侧），音频连接器位于右侧（板子右侧）。

![](img/ef2060a572efd7e3a5e73acf821080ba_743_0.png)

图 5-5 根据倾斜确定象限。





图 5-5 中的数字是软件中使用的象限编号。当 X 和 Y 加速度计值都不为零时，为象限 1、2、3 和 4。当加速度计 X 轴为零时，发生象限 6 和 7；当加速度计 Y 轴为零时，发生象限 8 和 9。

象限 5 用于指示 X 轴和 Y 轴值均为零，因此电路板是平放的，或者更准确地说是处于调用 `BSP_Accel_ZeroCal()` 时的方向。在这种情况下，所有 LED 都亮起。

```
x = accel_x_axis;
y = accel_y_axis;
x = ~BSP_Accel_X_zero;
y = ~BSP_Accel_Y_zero;

x2 = x * x;
y2 = y * y;
sum_x2_y2 = x2 + y2;
AppMagnitude = sqrt(sum_x2_y2 / 2.0f);

if ((fabs(x) > 0.5f) && (fabs(y) > 0.5f)) {
angle_radians = atan2(fabs(x), fabs(y));
angle_degrees = (angle_radians * 180.0f) / 3.1415926535897932f;
}

if (AppQuadrant == 5) {
AppDegrees = 0.0f;
if (AppGetPIF_cfg == DEP_TRUE) {
LED_On(4);
LED_On(5);
LED_On(6);
LED_On(7);
LED_On(8);
LED_On(9);
LED_On(10);
LED_On(11);
LED_On(12);
LED_On(13);
LED_On(14);
LED_On(15);
} else {
LED_Off(4);
LED_Off(5);
LED_Off(6);
LED_Off(7);
LED_Off(8);
LED_Off(9);
LED_Off(10);
LED_Off(11);
LED_Off(12);
LED_Off(13);
LED_Off(14);
LED_Off(15);
}
} else {
LED_Off(0);
switch (AppQuadrant) {
case 1:
if (angle_degrees < 30.0f) {
LED_On(4);
} else if (angle_degrees < 60.0f) {
LED_On(5);
} else {
LED_On(6);
}
}
break;
case 2:
AppDegrees = 180.0f - angle_degrees;
if (angle_degrees < 30.0f) {
LED_On(9);
} else if (angle_degrees < 60.0f) {
LED_On(6);
} else {
LED_On(7);
}
break;
case 3:
AppDegrees = angle_degrees + 180.0f;
if (angle_degrees < 30.0f) {
LED_On(10);
} else if (angle_degrees < 60.0f) {
LED_On(11);
} else {
LED_On(12);
}
break;

case 4:
AppDegrees = 360.0f - angle_degrees;
if (angle_degrees < 30.0f) {
LED_On(15);
} else if (angle_degrees < 60.0f) {
LED_On(14);
} else {
LED_On(13);
}
break;

case 6:
AppDegrees = 0.0f;
LED_On(4);
break;

case 7:
AppDegrees = 180.0f;
LED_On(10);
break;

case 8:
AppDegrees = 270.0f;
LED_On(13);
break;

case 9:
AppDegrees = 90.0f;
LED_On(7);
break;
}
}
}
}
```

L5-1(8) 此代码确定合加速度计值的幅值，并通过计算以下方程获得：

```
AppMagnitude = \frac{\sqrt{x^2 + y^2}}{2}
```

幅值实际上不用于确定哪个 LED 亮起，但可以使用 µC/Probe 显示。由于 RX62N 具有内置浮点硬件，因此在该芯片上使用浮点数学对性能影响非常小。

L5-1(9) 计算倾斜角度，以确定象限内的 3 个 LED 中哪个亮起。该角度使用与指南针相同的坐标系，其中 0 度对应北方，如图 5-6 所示。此外，还会计算 0 到 360 度的倾斜方向，并将其写入变量 AppDegrees。

![](img/ef2060a572efd7e3a5e73acf821080ba_747_0.png)

L5-1(10) 如果电路板平放，则 LED 图案取决于 TCP/IP 协议栈是否已初始化。当应用程序启动时，TCP/IP 协议栈使用 DHCP 客户端确定其 IP 地址。在 DHCP 分配 IP 地址之前，环形 LED 中有一半亮起。一旦 TCP/IP 初始化完成，所有 LED 亮起即表示电路板处于“平放”状态。此方案允许用户知道何时可以连接到目标电路板的 µC/Probe 接口。

L5-1(11) 如果电路板倾斜，则要点亮的确切 LED 由倾斜角度和象限决定。

## 5-3 摘要

此简单示例演示了如何使用 YRDKRX62N 上的三轴加速度计和温度传感器。浮点数学运算用于计算电路板的“幅值”以及倾斜角度。RX62N 具有内置硬件浮点功能，非常适合此类应用，且不会带来性能损失。

使用互斥信号量可确保对 I²C 总线的独占访问，从而保证任何给定时间只有一个任务可以使用 I²C 总线。通过使用 µC/OS-III 的 OSTimeDlyHMSM() 函数，演示了以周期性间隔运行的任务。

可以使用 µC/Probe 显示与倾斜计算和温度相关的应用程序变量的值：AppMagnitude、AppDegrees、AppQuadrant、AppTemp_C 和 AppTemp_F。此部分留给读者作为练习。

# 可自定义的性能测量

本章描述的示例演示了 µC/OS-III 性能测量。具体而言，涵盖了 µC/OS-III 的内置时间测量功能，以及计算各种内核对象的 post-to-pend 时间的方法。µC/OS-III 的内置性能测量功能还能够测量最大中断禁用时间，以及调度器被锁定的最长时间。

要设置本章描述的示例，必须安装 HEW 工具链和 µC/Probe。此外，必须将 YRDKRX62N 演示板连接到 PC。

启动 HEW 并打开以下工作区：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNUX\GNURX.hws
```

如图 6-1 所示，右键单击 HEW 工作区左上角的“uC/OS-III-Ex3”，并选择“设置为当前项目”。将出现一个消息框，询问是否保存会话设置中的修改。单击“否”以关闭消息框。HEW 将尝试连接到 YRDKRX62N 上板的 J-Link，如第 4 章“连接到目标”（第 717 页）中所述。连接到目标后，按“F7”键以确保项目已构建。项目构建完成后，单击“是”以确认下载模块。如果对话框要求定位文件，请单击“取消”以关闭它。

![](img/ef2060a572efd7e3a5e73acf821080ba_751_0.png)

图 6-1 选择示例 #3

## 6-1 运行项目

工作区项目已配置为在每次构建后自动将示例 #3 模块下载到 YRDKRX62N 评估板。要手动强制将模块下载到目标，请双击工作区窗口中“下载模块”下的“uCOS III Ex3.x”文件。要定位模块文件，请单击 uCOS-III-Ex3 旁边的“+”号展开项目，然后展开“下载模块”文件夹。

最后，单击 HEW 中的“复位/运行”按钮，或按“Shift”+“F5”键。

### 6-2 使用 µC/PROBE 检查性能测试结果

启动 µC/Probe 并打开以下目录中找到的 uCOS-III-Ex3-Probe.wsp 工作区：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNURX\uCOS-III-Ex3
```

选择“应用程序”选项卡，然后单击 µC/Probe 的“运行”按钮。屏幕应显示如图 6-2 所示（拨盘旋转到位置 16）。拨盘充当旋转开关，用于选择“测试 #”的 21 个值之一。所选测试的执行时间将显示在“执行时间（µs）”显示中。

![](img/ef2060a572efd7e3a5e73acf821080ba_752_0.png)

图 6-2 使用 µC/Probe 选择测试结果

使用鼠标“抓住”拨盘并旋转它。“测试 #”指示器上的数字反映了拨盘上的位置。随着拨盘旋转，“执行时间（µs）”指示器显示正在执行的测试的执行时间。“重置统计”切换开关允许“重置”测试 #15 到 #20 中报告的“最大”值（见下表）。





示例 #3 创建了两个额外任务（与示例 #1 相比），用于执行一系列 21 次性能测量。其中一个任务向另一个任务发送信号或消息，后者等待这些信号或消息。接收任务的优先级高于发送任务。表 6-1 汇总了结果。

| 测试 # | 描述 | 执行时间 (µs) |
| :--- | :--- | :--- |
| 0 | 信号量<br>Rx 任务等待信号量<br>上下文切换到 Tx 任务<br>开始时间测量<br>Tx 任务发送信号量<br>上下文切换到 Rx 任务<br>Rx 任务从等待返回<br>停止时间测量 | 11.3 |
| 1 | 信号量<br>开始时间测量<br>Rx 任务发送信号量<br>Rx 任务等待信号量<br>Rx 任务从等待返回<br>停止时间测量<br>无上下文切换 | 5.3 |
| 2 | 任务信号量<br>Rx 任务等待其内部任务信号量<br>上下文切换到 Tx 任务<br>开始时间测量<br>Tx 任务发送 Rx 任务的任务信号量<br>上下文切换到 Rx 任务<br>Rx 任务从等待返回<br>停止时间测量 | 11.3 |
| 3 | 任务信号量<br>开始时间测量<br>Rx 任务发送其自身的任务信号量<br>Rx 任务等待其任务信号量<br>Rx 任务从等待返回<br>停止时间测量<br>无上下文切换 | 6.0 |
| 4 | 消息队列<br>Rx 任务等待消息队列<br>上下文切换到 Tx 任务<br>开始时间测量<br>Tx 任务向消息队列发送消息<br>上下文切换到 Rx 任务<br>Rx 任务从等待返回<br>停止时间测量<br>无上下文切换 | 11.3 |
| 5 | 消息队列<br>开始时间测量<br>Rx 任务向消息队列发送消息<br>Rx 任务等待消息队列<br>Rx 任务从等待返回<br>停止时间测量<br>无上下文切换 | 6.0 |
| 6 | 任务消息队列<br>Rx 任务等待其内部任务消息队列<br>上下文切换到 Tx 任务<br>开始时间测量<br>Tx 任务向 Rx 任务的内部消息队列发送消息<br>上下文切换到 Rx 任务<br>Rx 任务从等待返回<br>停止时间测量 | 11.3 |
| 7 | 任务消息队列<br>开始时间测量<br>Rx 任务向其自身的任务消息队列发送消息<br>Rx 任务等待其任务消息队列<br>Rx 任务从等待返回<br>停止时间测量<br>无上下文切换 | 7.3 |
| 8 | 互斥信号量<br>开始时间测量<br>Rx 任务等待互斥信号量（互斥信号量可用）<br>Rx 任务释放互斥信号量<br>停止时间测量<br>无上下文切换 | 4.7 |
| 9 | 事件标志组<br>Rx 任务等待事件标志组<br>上下文切换到 Tx 任务<br>开始时间测量<br>Tx 任务设置事件标志组位<br>上下文切换到 Rx 任务<br>Rx 任务从等待返回<br>停止时间测量 | 11.3 |
| 10 | 事件标志组<br>开始时间测量<br>Rx 任务设置事件标志组位<br>Rx 任务等待事件标志组<br>Rx 任务从等待返回<br>停止时间测量<br>无上下文切换 | 5.3 |
| 11 | 备用 | 0 |
| 12 | 备用 | 0 |
| 13 | 备用 | 0 |
| 14 | 备用 | 0 |
| 15 | 中断处理程序队列任务的最大执行时间<br>（假设 OS_CFG_ISR_POST_DEFERRED_EN 设置为 1） | 0 |
| 16 | 统计任务的最大执行时间<br>（假设 OS_CFG_STAT_TASK_EN 设置为 1） | 478.7 |
| 17 | 时钟任务的最大执行时间 | 4.7 |
| 18 | 定时器任务的最大执行时间<br>（假设 OS_CFG_TMR_EN 设置为 1） | 8.0 |
| 19 | 最大中断禁用时间 | 10.7 |
| 20 | 最大调度器锁定时间 | 10.7 |

## 6-3 示例代码工作原理

APP.C 包含此示例的大部分代码。main() 与前面示例中所示的 main() 相同。

AppTaskStart() 也与前面的示例几乎相同，只是调用了函数 AppObjCreate()。该函数初始化本示例中使用的内核对象。AppObjCreate() 的代码如清单 6-1 所示。

```
static void AppObjCreate (void)
{
    OS_ERR err;

    OSSemCreate ((OS_SEM *)&AppSem,
                 (CPU_CHAR *)"App Sem",
                 (OS_SEM_CTR)0,
                 (OS_ERR *)&err);

    OSFlagCreate ((OS_FLAG_GRP *)&AppFlagGrp,
                  (CPU_CHAR *)"App Flag Group",
                  (OS_FLAGS)0,
                  (OS_ERR *)&err);

    OSQCreate ((OS_Q *)&AppQ,
               (CPU_CHAR *)"App Queue",
               (OS_MSG_QTY)20,
               (OS_ERR *)&err);

    OSMutexCreate ((OS_MUTEX *)&AppMutex,
                   (CPU_CHAR *)"App Mutex",
                   (OS_ERR *)&err);
}
```

AppTaskCreate() 创建两个名为 AppTaskRx() 和 AppTaskTx() 的任务。这些任务用于发布-挂起性能测量。AppTaskRx() 的优先级高于 AppTaskTx()。AppTaskRx() 从 AppTaskTx() 接收信号或消息。

图 6-3 显示了两个任务如何交互以执行测试。

![](img/ef2060a572efd7e3a5e73acf821080ba_757_0.png)

| Tx | Rx |
|---|---|
| NULL | NULL |

- F6-3(1) AppTaskRx() 首先执行，因为它的优先级高于 AppTaskTx()。
- F6-3(2) AppTaskTx() 读取表 AppTestTbl[]，该表包含由 AppTaskTx() 和 AppTaskRx() 都需要执行的函数指针。每个条目包含一个要执行的测试。AppTaskRx() 将 AppTestTbl[] 当前条目的地址发布到 AppTaskTx()，以便它可以执行其测试函数。
- F6-3(3) AppTaskRx() 随后根据当前表条目执行其“Rx”测试。在大多数情况下，这对应于挂起于四个创建的内核对象之一，或 AppTaskRx() 的内部任务信号量或消息队列。由于尚未执行任何发布操作，AppTaskRx() 阻塞等待 AppTaskTx() 发送信号或消息。
- F6-3(4) AppTaskTx() 执行并立即等待其内部消息队列。
- F6-3(5) AppTaskTx() 通过调用 CPU_TS_TmrRd() 读取当前时间戳。返回的值存储在名为 AppTS_Start[] 的数组中，使用 AppTestTbl[] 的索引作为 AppTS_Start[] 的索引。
- F6-3(6) 由于 AppTaskRx() 已将当前 AppTestTbl[] 条目的地址发送给 AppTaskTx()，AppTaskTx() 从表中执行其“Tx”函数。这很可能对应于向 AppTaskRx() 发送信号或消息，具体取决于正在执行的测试函数。
- F6-3(7) 由于 AppTaskRx() 具有较高优先级，发生上下文切换，AppTaskRx() 恢复执行。然后，AppTaskRx() 从 µC/CPU 模块读取当前时间戳，并将值存储在另一个数组 AppTS_End[] 中。计算开始时间和结束时间之间的差值，并将其保存在 AppTS_Delta[] 中。这些数组中的所有值均以 CPU_TS_TMR 为单位。

对于 YRDKRX62N，通过调用 CPU_TS_TmrRd() 获取时间戳，该函数以 1.5 MHz 的频率计数（48 MHz 外设时钟 / 32），适用于此评估板。微秒级执行时间只需将 AppTS_Delta[] 条目乘以 0.666667 即可。

AppTaskRx() 的代码如清单 6-2 所示。

```
static void  AppTaskRx (void *p_arg)
{
    OS_ERR   err;
    CPU_INT08U i;
    APP_TEST  *p_test;

    (void)&p_arg;

    i        = 0;
    p_test   = &AppTestTbl[0];
    AppTestDel = 0;
    App_ts_to_us = (CPU_FP32)100000.0f / (CPU_FP32)CPU_TS_TmrFreqGet();    (1)

    for (i = 0; i < APP_TEST_MAX; i++) {                                    (2)
        AppTS_Delta[i] = (CPU_TS_TMR)0;
    }

    while (DEF_ON) {
        LED_Toggle(14);
        OSTimeDlyHMSM(0, 0, 0, 50u,                                         (3)
                      OS_OPT_TIME_HMSM_STRICT,
                      &err);

        if ((*p_test)->Tx == 1) {                                           (4)
            OSTaskQPost((OS_TCB     *)&AppTaskRxTCB,                        (5)
                        (void       *)p_test,
                        (OS_MSG_SIZE)1,
                        (OS_OPT     )OS_OPT_POST_FIFO,
                        (OS_ERR    *)&err);
            (*p_test)->Tx--;                                                (6)
            i++;
            p_test++;
        } else {
            i = 0;
            p_test = &AppTestTbl[0];
        }
    }
}
```



```c
#if OS_CFG_ISR_POST_DEFERRED_EN > 0u
    AppTS_Delta[15] = (CPU_TS_TMR)OSIntEnterTimeTickMax;
#endif

#if OS_CFG_STAT_TASK_EN > 0u
    AppTS_Delta[16] = (CPU_TS_TMR)OSStatTaskTimeTickMax;
#endif

#if OS_CFG_TMR_EN > 0u
    AppTS_Delta[17] = (CPU_TS_TMR)OSTickTaskTimeTickMax;
#endif

#if OS_CFG_ISR_POST_DEFERRED_EN > 0u
    AppTS_Delta[18] = (CPU_TS_TMR)OSIntExitTimeTickMax;
#endif

    AppTS_Delta[19] = (CPU_TS_TMR)OSIntDisTimeTimeMax;
    AppTS_Delta[20] = (CPU_TS_TMR)OSSchedLockTimeTickMax;

    AppTestTime_us = (CPU_INT16U)((CPU_FP32)AppTS_Delta[AppTestSel] * App_TS_to_us);
}
}
```

## 清单 6-2 AppTaskRx()

- L6-2(1) 从 CPU_TS_TMR 到微秒的转换因子是预先计算好的，以避免在执行所有测试的循环中进行除法运算。该值采用浮点数计算，因为频率不是整数倍。
- L6-2(2) 包含执行时间的表被清除（即初始化）。
- L6-2(3) AppTaskRx() 每 50 毫秒执行一次测试，即每秒 20 次测试。
- L6-2(4) AppTaskRx() 遍历 AppTestTbl[] 直到所有测试都执行完毕，并从头开始连续重新启动测试。
- L6-2(5) AppTaskRx() 将当前 AppTestTbl[] 条目的地址发送给 AppTaskTx()。AppTestTbl[] 中的索引作为消息大小发送。
- L6-2(6) AppTaskRx() 然后执行 AppTestTbl[] 中当前条目提供的“Rx”函数。
- L6-2(7) 执行时间（以 CPU_TS_TMR 为单位）被复制到 AppTS_Delta[] 数组的相应位置。
- L6-2(8) 计算测试的执行时间（以微秒为单位），以便 µC/Probe 可以显示它。AppTestSel 对应 µC/Probe 应用程序数据屏幕上的“拨盘”值。

AppTaskTx() 的代码如清单 6-3 所示。

```c
static void AppTaskTx (void *p_arg)
{
    OS_ERR      err;
    OS_MSG_SIZE msg_size;
    CPU_TS      ts;
    APP_TEST    *p_test;

    (void)p_arg;

    while (DEF_ON) {
        LED_Toggle(5);
        p_test = (APP_TEST *)OSTaskQPend((OS_TICK   )0,
                                         (OS_OPT   )OS_OPT_PEND_BLOCKING,
                                         (OS_MSG_SIZE *)&msg_size,
                                         (CPU_TS   *)&ts,
                                         (OS_ERR   *)&err);
        (*p_test->Tx)((CPU_INT08U)msg_size);
    }
}
```

## 清单 6-3 AppTaskTx()

- L6-3(1) AppTaskTx() 等待 AppTaskRx() 发送的消息。
- L6-3(2) 收到消息后，AppTaskTx() 执行 AppTestTbl[] 中当前条目的函数。“Tx”函数期望 AppTS_Start[]、AppTS_End[] 和 AppTS_Delta[] 中的索引，测量结果保存在此处。

## 6-4 摘要

本示例仅展示了 µC/OS-III 执行的性能测试的一小部分。

预留了四个空闲槽位（AppTS_Delta[11] 到 AppTS_Delta[14]）以扩展示例并添加更多性能测量。该数组假设值以 CPU_TS_TMR 单位存放。

使用 µC/Probe，可以显示应用程序任务的性能数据。但是，µC/Probe 试用版一次只能显示八个应用程序变量。µC/OS-III 变量没有限制，因为 µC/Probe 了解 µC/OS-III，µC/OS-III 许可证持有者可获得一份 µC/Probe 完整版的免费许可证，以便在不受任何限制的情况下使用所有可用功能。

# 电机驱动仿真

本章演示了由 PWM 信号控制的变频驱动（VFD）电机仿真，使用专用定时器和输出信号的快速傅里叶变换（FFT）。对于仿真，使用单个 PWM 输出，并对该输出进行滤波以产生频率在 50 到 200 Hz 之间的正弦波。正弦波的频率使用 YRDKRX62N 上的电位器或 µC/Probe 中的滑块对象进行调整。然后将正弦波馈送到 ADC。对 ADC 进行采样，并使用 FFT 计算频率。然后使用测得的频率来改变安装在 YRDKRX62N 上的 12 个 LED 的旋转频率。测得的频率还使用 µC/Probe 和板载 LCD 显示。

本示例演示以下特性：

- RX62N 的电机驱动能力
- FPU 密集型处理
- RX62N 快速、非内核感知 ISR
- µC/OS-III 的内置任务信号量
- µC/Probe 使用滑块写入变量
- 使用瑞萨的信号处理库 (SPL)

## 7-1 交流电机控制理论

演示的示例基于电机控制理论：变频驱动（VFD）。交流电机由交流电源驱动，电机速度由电源频率控制。通过改变供电频率，可以控制电机速度，这种驱动控制系统称为变频驱动。为了控制产生的转矩，供给驱动器的电压也受到控制。

在 VFD 应用中，交流电源通过由高电流驱动器（如 MOSFET（金属氧化物半导体场效应晶体管）或 IGBT（绝栅双极型晶体管））组成的桥电路生成并供给电机。通常，交流电机由三相交流信号驱动，每相有一对驱动器。因此，三相系统总共有六个高电流驱动器，如图 7-1 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_765_0.png)

图 7-1 VFD 电机控制

电机的每相都有一对晶体管。一对用于信号的正侧（A+、B+ 和 C+），一对用于负侧（A-、B- 和 C-）。一对晶体管中的两个晶体管（例如 A+ 和 A-）绝不能同时导通，否则会在电源轨之间产生短路，并肯定会导致桥路失效。由于晶体管通常不会以相同的速度开启和关闭，因此需要在一对晶体管中，一个晶体管关闭和下一个晶体管开启之间插入一些死区时间。在此期间，两个晶体管都不导通。

电机所需的交流波形在微控制器中使用脉冲宽度调制（PWM）生成。瑞萨 RX 微控制器特别适合电机驱动应用，因为具有 MTU2 等外设，MTU2 能够生成由总共六个输出组成的三相互补 PWM 信号。PWM 产生三个正弦波（电机将其视为滤波器），相位相差 120 度。MTU2 可以自动插入死区时间，还可以测量该死区时间，以便在运行期间进行调整，确保系统安全高效运行。MTU2 定时器比较匹配寄存器是缓冲的，这可以放宽 CPU 的中断响应时间，以便更新比较匹配值。瑞萨 RX 微控制器还提供 POE（端口输出使能）外设，可在受到外部源触发时关闭三相信号。因此，外部电路可以监控电机中的电流，如果发生问题，可以在不需要通过软件（如 ISR）的情况下关闭 MTU2 输出。

MTU2 PWM 输出用于生成正弦波。这些正弦波的频率控制交流电机的同步速度。VFD 电机的同步速度基本上取决于输入频率和定子极数，根据以下公式。

$$RPM = \frac{120 \times f}{p}$$

其中，“RPM”是电机转速（每分钟转数，RPM），“f”是交流电源频率（Hz），“p”是定子绕组极数。因此，带有 50Hz 到 200Hz（f）变频电源的 4 极电机（p）将以 1500 到 6000 RPM 的速度运行。

### 7-2 运行项目

启动 HEW 并打开以下工作区：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNURX\GNURX.hws
```

如图 7-2 所示，右键单击 HEW 工作区左上角的 "uC/OS-III-Ex4"，然后选择 "设置为当前项目"。将出现一个消息框，询问是否保存会话设置中的修改。单击 "否" 以关闭消息框。HEW 将尝试连接到 YRDKRX62N 板载 J-Link，如第 4 章 "连接到目标" 第 717 页所述。连接到目标后，按 "F7" 键以确保项目已构建。项目构建完成后，单击 "是" 以确认下载模块。如果出现文件定位对话框，单击 "取消" 以关闭它。





![](img/ef2060a572efd7e3a5e73acf821080ba_767_0.png)

图 7-2 在 HEW 中选择示例 #4

工作区工程已配置为在每次构建后自动将示例 #4 模块下载到 YRDKRX62N 评估板。如需手动强制将模块下载到目标板，请双击工作区窗口中“下载模块”下的 "µC/OS-III Ex4.x" 文件。要定位模块文件，请单击 uCOS-III-Ex4 旁边的“+”号展开工程，然后展开“下载模块”文件夹。

最后，单击 HEW 中的 Reset/Go 按钮，或按 "Shift"+F5 键。

启动 µC/Probe，打开以下目录中的 uCOS-III-Ex4-Probe.wsp 工作区：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNU\RX\uCOS-III-Ex4
```

选择“Application”选项卡，然后单击 µC/Probe 的“Run”按钮。屏幕应显示如图 7-3 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_768_0.png)

图 7-3 µC/Probe 电机控制面板

- F7-3(1) 此滑块决定由 PWM 生成的正弦波频率。
- F7-3(2) 滑块值还通过数字指示器显示。
- F7-3(3) 此开关决定正弦波频率是由本屏幕上的滑块选择，还是由 YRDKRX62N 上的电位器选择。
- F7-3(4) 此数字指示器显示由 YRDKRX62N 上的电位器决定的设定频率。当旋转电位器时，该指示器会相应变化。
- F7-3(5) 这两个指示器类似于 YRDKRX62N 上的 LCD 显示屏。顶部值指示由滑块或电位器决定的正弦波频率设定值。所选值取决于开关的位置。

  底部数字指示器显示通过对生成的正弦波进行 FFT 得到的实际频率。

## 7-3 示例代码的工作原理

与其他示例一样，APP.C 包含本示例的大部分代码。main() 与先前示例中所示的 main() 相同。

AppTaskStart() 也与先前的示例几乎相同，只是创建了另一个任务 AppFFT_Task()。创建此第二个任务后，AppTaskStart() 监视变量 AppStatReset 的值，该值预期会由 µC/Probe 中的开关更改。当开关切换打开时，通过调用 OSStatReset() 重置 µC/OS-III 统计信息。AppTaskStart() 还将所需和实际的正弦波频率信息写入 LCD。

## 7-4 生成正弦波

正弦波是使用工作于互补 PWM 模式的 MTU2 通道生成的。这种正弦波生成用于交流电机控制，RX 微控制器特别适合此应用。

图 7-4 是生成正弦波所涉及部件的框图。正弦波生成由中断驱动，由 APP.C 中的 AppPWM_ISR() 函数处理。

![](img/ef2060a572efd7e3a5e73acf821080ba_770_0.png)

图 7-4 正弦波生成框图

- F7-4(1) AppPWM_Init() 初始化 MTU2 的通道 3 和 4，这两个通道用于生成经过滤波得到正弦波的 PWM 信号。AppPWM_Init() 由 AppFFT_Task() 调用，并将 PWM 载波频率设置为 20 kHz。之所以选择此频率，是因为在大多数电机驱动系统中，PWM 周期设置在人类听觉范围之上。在某些系统中，周期会用随机种子进行调制，以消除任何重复噪声。可以通过示波器探测 C82 上滤波器的输出来监视 PWM 输出，C82 由 AppPWM_Init() 分配给 MTIOC4B。

- F7-4(2) AppPWM_ISR() 服务每 50 µs 发生一次的 PWM 中断。通常，如此快的中断速率在基于内核的应用中会带来巨大的开销。然而，RX62N 可以使用非内核感知中断处理程序处理非常快的中断。

AppPWM_ISR() 独立于内核，因此无需与其他任务通信。换句话说，ISR 不进行任何内核 API 调用，因此被归类为非内核感知中断。该中断的优先级高于内核。事实上，AppPWM_ISR() 的中断优先级为 13，而所有内核感知中断都需要设置为 12 级或更低。

- F7-4(3) 正弦波实际上是通过将 PWM 信号通过一个简单的一阶低通滤波器（由电阻和电容组成）获得的。滤波器截止频率设置为 1 kHz。

输出正弦波的频率由构成正弦波的“步数”控制。由于定时器中断以 20 kHz 发生，因此使用 100 步正弦波（即由 100 个值组成的正弦波，每个值间隔 1/20,000 秒 = 50 µs）来产生 200 Hz 的正弦波频率。如果输出 400 步正弦波，其频率将为 50 Hz。“步”增量是根据设定频率（AppFreqSetpointHz）计算的。

正弦波中的每个步骤在 ISR 发生时均在 ISR 内计算，并将值加载到 MTU2 通道 4 的 TGRD 中。通常，将小比较匹配值加载到比较匹配寄存器会引起问题，因为计算值所需的时间比比较匹配发生所需的时间长，从而导致事件被错过。MTU2 通过将 TGRD 用作 TGRB 的缓冲寄存器来消除此问题。TGRD 的内容在每个 PWM 周期复制一次到 TGRB。

由于正弦波生成独立于 RTOS 且由中断驱动，因此在程序运行期间将继续输出正弦波。

- **F7-4(4)** 正弦波频率由 YRDKRX62N 上电位器的位置或 µC/Probe 中的“滑块”对象决定。AppFreqSetpointSel 是一个变量，映射到 µC/Probe 中的“开关”对象。AppFreqSetpointHz 由 AppTaskStart() 决定，该任务每秒运行 4 次。

- **F7-4(5)** 当 AppFreqSetpointSel 设置为 0（默认值）时，正弦波频率由 YRDKRX62N 上电位器的位置决定。电位器的位置实际上是使用 RX62N 的一个 ADC 通道读取的。ADC 值在 AppTaskStart() 中进行缩放。

- **F7-4(6)** 当 AppFreqSetpointSel 设置为 1 时，正弦波频率由 µC/Probe 中的滑块对象决定。滑块对象映射到 AppFreqSetpointProbeHz，然后将其复制到 AppFreqSetpointHz。

- **F7-4(7)** AppPWM_ISR() 计算要加载到 MTU2 通道 2 的“B”寄存器中的新值。“B”寄存器设置 PWM 的占空比。

## 7-5 计算正弦波的 FFT

图 7-5 显示了确定采样正弦波主频所执行操作的框图。

![](img/ef2060a572efd7e3a5e73acf821080ba_773_0.png)

图 7-5 确定正弦波的主频

- F7-5(1) AppADC_TmrInit() 初始化 MTU2 通道 0 以生成 512 Hz 的频率，用于触发生成的正弦波的 ADC 转换。通过使用定时器触发 ADC，可以获得准确的周期性采样，这在数据与 FFT 函数一起使用时非常重要。采样频率满足奈奎斯特准则，即以至少两倍于所读取最高频率的频率采样模拟信号，以避免混叠。

- F7-5(2) ADC 中断 CPU，这次 ISR 是内核感知的。

- F7-5(3) 数据被复制到 AppADC_Array[] 数组的下一个偶数（实数据）元素中，而奇数（虚数据）元素填充为零。

- F7-5(4) 当所需的转换次数（APP_FFT_N_POINTS）已传输后，ISR 向 FFT 任务（AppFFT_Task()）发送信号，指示需要执行 FFT。该信号通过发送 AppFFT_Task() 的内置任务信号量来执行。在发送信号量之前，ADC 中断被挂起，以允许 FFT 任务对采样数据进行计算。

- F7-5(5) AppADC_ISR_ConversionHandler() 以大约比实际正弦波频率慢 10 倍的速度旋转 YRDKRX62N 的 LED 轮。换句话说，200 Hz 的正弦波会导致显示屏每秒变化 20 次 LED。

  两个 LED 同时“旋转”以模拟 VFD 的控制信号。LED 代码放置在 AppADC_ISR_ConversionHandler() 中，因为 ISR 与正弦波采样同步，且发生得足够快，可以提供合适的“旋转”速度范围。

- F7-5(6) AppFFT_Task() 对采样的 ADC 数据（以 512 Hz 采样）执行复数 FFT，将其从时域转换到频域。输入数据由复数对组成，每对的实元素是 ADC 值，虚元素为零。由 Renesas Electronics America (REA) 提供的 FFT 库函数通常需要使用许可证，该许可证免费且可从 Renesas 获得。FFT 的执行时间被测量并存储在名为 AppFFT_FFT_Time_us 的变量中，可以使用 µC/Probe 显示。





- 7-5(7) FFT 的输出是复数对。AppFFT_Task() 执行均方根（RMS）运算，将实部和虚部值转换为单个幅值。因此，RMS 数据元素的数量减半。RMS 计算的执行时间被测量并存储在名为 AppFFT_RMS_Time_us 的变量中，可以使用 µC/Probe 显示。

- 7-5(8) 扫描频率幅值数据数组（即 AppADC_ArrayRMS[]）以找到最大值。该值表示输入数据中的主频。由于数据以 512 Hz 采样且共有 512 个数据值，数组中的每个元素代表 1 Hz。因此，数组索引等于频率。该值写入变量 AppFreqActual。确定正弦波频率的执行时间存储在名为 AppFFT_Freq_Time_us 的变量中，可以使用 µC/Probe 显示。

最后，ADC 重新启动以再次采样 512 个值。

## 7-5-1 显示设定频率和测量频率

当 TCP/IP 地址信息（包括 IP 地址、子网掩码和网关地址）在 LCD 上显示 10 秒后，LCD 将显示正弦波的设定频率（由 YRDKRX62N 电位器或 µC/Probe 设置）和实际测量频率（AppFreqActual）。

## 7-6 总结

Renesas RX 微控制器是出色的通用微型计算机。像 RX62N 这样的器件在电机控制等特定应用角色中也表现出色，这要归功于 MTU2 等外设，它可以生成所有复杂的互补三相 PWM 信号，包括死区时间，且 CPU 干预极少。为 RX 添加 FPU 单元后，复杂的控制算法和信号处理任务可以轻松处理。这样，CPU 性能就足够用于 HMI（人机界面）任务、以太网、USB 等通信。

µC/OS-III 的一个出色功能是任务信号量，它使任务信号变得简单。代码被最小化，因为不需要创建信号量来发送任务信号。

与 Micrium 的产品一样，Renesas 的信号处理库（SPL）帮助用户快速上手复杂的信号处理功能。完整文档化的预构建、同样重要的经过测试的例程使集成 FFT 功能变得轻而易举。要获取最新的 SPL 库及这些库的用户手册，请访问 www.renesas.com/rx。

# Web 服务器示例

以下项目在之前示例的基础上构建，提供了嵌入式系统中一种流行的服务——Web 服务器。使用 Web 浏览器配置嵌入式系统，或从同一系统读取参数，是行业趋势。以图形方式表示来自或发送到嵌入式系统的信号绝对是一个实用工具。

本项目与示例 #1 类似，因为它主要使用相同的工作区。添加了一个额外模块：µC/HTTPs（超文本传输协议服务器）。

启动 HEW 并打开以下工作区：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNU\RX\GNUX.hews
```

![](img/ef2060a572efd7e3a5e73acf821080ba_778_0.png)

图 8-1 选择示例 #5

如图 8-1 所示，右键单击 HEW 工作区左上角的“µC/OS-III-Ex5”选项卡，并选择“设置为当前项目”。将出现一个消息框，询问是否保存会话设置中的修改。单击“否”以关闭消息框。HEW 将尝试连接到 YRDKRX62N 板载 J-Link，如第 4 章“连接到目标”（第 717 页）中所述。连接到目标后，按“F7”键以确保项目已构建。项目构建后，单击“是”以确认下载模块。如果对话框要求定位文件，请单击“取消”以关闭它。

µC/HTTPs 用户手册包含在本示例的文档包中（参见第 3 章“µC/TCP-IP 和 µC/DHCPc”，第 706 页）。

与示例 #1 工作区相比，右侧显示了带有额外扩展的 µC/HTTPs 组和网页的工作区。µC/HTTPs 组包含头文件，因为 µC/HTTPs 对象代码库通过项目链接器设置链接。需要头文件，因为应用程序代码需要这些文件中找到的定义和声明。

![](img/ef2060a572efd7e3a5e73acf821080ba_779_0.png)

## 8-1 运行项目

![](img/ef2060a572efd7e3a5e73acf821080ba_780_0.png)

当本示例应用程序开始运行时，LED #5、#8、#11 和 #14 将点亮，以指示嵌入式目标正在初始化。本项目使用 DHCP 客户端自动分配演示板的 IP 地址。如果板子直接连接到 PC，DHCP 会为板子分配一个本地链路 IP 地址。如果板子连接到路由器，如图 8-2 所示，路由器的 DHCP 服务器会为板子分配一个 IP 地址。当 TCP/IP 初始化完成时，LED #7 到 #12 将依次点亮，并且 IP 地址将在图形 LCD 上显示。可以在 Web 浏览器地址栏中输入配置的 IP 地址以加载目标网页。例如，如果显示的 IP 地址是 10.10.1.65，要连接到目标 Web 服务器，应在浏览器地址栏中输入 http://10.10.1.65/。

本项目中没有文件系统。实际上，网页和徽标被放置在闪存中。这称为静态文件系统。为了实现这一点，使用常量表来存储文件。这些表由 BIN2UC 实用程序创建。该实用程序读取二进制文件并将其转换为 C 风格数组。每个转换文件的数组都放置在 WEBPAGES.H 中。在 HTTP 服务器初始化函数中，将表添加到静态文件系统。本示例的 HTML 页面和 BIN2UC 实用程序位于以下目录：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNU\RX\uCOS-III-Ex5\Webpages
```

![](img/ef2060a572efd7e3a5e73acf821080ba_781_0.png)

图 8-3 目标 Web 服务器上的网页

图 8-3 显示了运行在嵌入式目标上的 HTTP 服务器的网页截图。网页上显示了 µC/OS-III 和 µC/TCP-IP 的修订版本号。YRDKRX62N 演示板的温度传感器值也显示在网页上，同时以华氏度和摄氏度显示。

网页还可以与评估板进行交互。网页上的两个按钮控制板上的 LED #15 和 LED #4。单击按钮会切换相应的 LED。

## 8-2 示例代码的工作原理

本示例中 main() 的代码与示例 #1 相同。AppTaskStart() 有所不同，因为必须初始化 HTTP 服务器。

```
static void AppTaskStart (void *p_arg)
{
    CPU_INT08U  i;
    CPU_INT08U  j;
    OS_ERR      err;

#if (APP_CFG_TCPIP_MODULE_EN > 0u)
    NET_ERR     net_err;
#endif

#if
    (void)&p_arg;

    BSP_Init();                                        (1)
    CPU_Init();                                        (2)
    OS_CPU_TickInit();                                 (3)

#if (OS_CFG_STAT_TASK_EN > 0u)
    OSStatTaskCPUUsageInit(&err);                      (4)
#endif

    Mem_Init();                                        (5)

#if (APP_CFG_PROBE_COM_MODULE_EN > 0u)
    AppProbe_Init();                                   (6)
#endif

    LED_On(14);                                        (7)
    LED_On(5);
    LED_On(8);
    LED_On(11);

    BSP_GraphLCD_Init();                               (8)
    AppGraphLCD_Hd();                                  (9)

#if (APP_CFG_TCPIP_MODULE_EN > 0u)
    AppTCPIP_Init(&err);                               (10)
    if (net_err == NET_ERR_NONE) {
        AppHTTPs_Init();                               (11)
    }
#endif

#ifdef CPU_CFG_INT_DIS_MEAS_EN
    CPU_IntDisMeasMaxCurReset();                       (12)
#endif
}
```



LED_Off(0u);                                       (13)

while (DEF_ON) {                                   (14)
    for (i = 7u; i <= 12u; i++) {
        LED_On(i);
        OSTimeDlyHMSM(0u, 0u, 0u, 100u,
                     OS_OPT_TIME_HMSM_STRICT,
                     &err);
        LED_Off(i);
    }

    for (i = 11u; i >= 7u; i--) {
        LED_On(i);
        OSTimeDlyHMSM(0u, 0u, 0u, 100u,
                     OS_OPT_TIME_HMSM_STRICT,
                     &err);
        LED_Off(i);
    }
}

### 清单 8-1 AppTaskStart()

- 18-1(1) AppTaskStart() 首先调用 BSP_Init()（参见 BSP-C）来初始化 YRDKRX62N 上使用的外设。BSP 代表“板级支持包”，它是一组用于与常见外设（如 LED、ADC、DAC、UART 等）接口的函数。换句话说，BSP 函数使使用这些外设变得容易。

BSP_Init() 随后调用 LED_Init()，该函数初始化驱动评估板上 LED 的 I/O 端口。一旦 I/O 初始化完成，LED_Init() 就会关闭所有 LED。

- 18-1(2) 调用 CPU_Init() 来初始化 µC/CPU 模块提供的 CPU 服务。

- 18-1(3) 调用位于 BSP_TICK_C.c 中的 OS_CPU_TickInit() 来设置 µC/OS-III 时钟中断。时钟中断使用 CMT0。

- 18-1(4) 调用 OSStatTaskCPUUsageInit() 来确定 CPU 的“容量”。µC/OS-III 仅运行其内部任务 1/10 秒，并确定空闲任务循环的最大时间。循环次数被计数并存储在变量 OSStatTaskCtr 中。此值在 OSStatTaskCPUUsageInit() 返回前保存在 OSStatTaskCtrMax 中。OSStatTaskCtrMax 用于在添加其他任务时确定 CPU 使用率。具体来说，当向应用程序添加任务时，由于其他任务消耗 CPU 周期，空闲任务递增 OSStatTaskCtr（每 1/10 秒重置一次）的次数会减少。CPU 使用率由以下公式确定：

OSStatTaskCPUUsage(%) = (100 - (100 x OSStatTaskCtr / OSStatTaskCtrMax))

OSStatTaskCPUUsage 的值可以通过 µC/Probe 在运行时使用圆形仪表或其他显示对象进行显示。

- 18-1(5) 初始化 µC/LIB 内存管理服务。TCP/IP 协议栈使用此功能。

- 18-1(6) 调用 AppProbe_Init()（参见 APP_PROBE.C）来初始化 µC/Probe，以便通过 RS-232C 或 TCP/IP 使用。此外，µC/Probe 可以通过 J-Link 接口与 RX 配合使用。J-Link 接口可以同时由 µC/Probe 和 HEW 调试器使用。换句话说，µC/Probe 可以通过 RS-232C、TCP/IP 或 J-Link 的调试端口与 YRDKRX62N 进行接口通信。使用 J-Link 端口的好处是，与 RS-232C 或 TCP/IP 不同，不需要 µC/Probe 目标驻留软件。

- 18-1(7) 在 TCP/IP 初始化之前，打开 LED #14、#5、#8 和 #11；

- 18-1(8) 通过调用 BSP_GraphicLCD_Init()（参见 BSP_GLCD.C）初始化 OKAYA 96x64 图形 LCD。

- 18-1(9) 图形显示屏以粗体显示单词“Micrium”，随后在接下来的两行显示“µC/OS-III”和“µC/TCP-IP”，如下所示。

```
" Micrium "
"µC/OS-III"
"µC/TCP-IP"
```

- 18-1(10) 调用 AppTCPIP_Init() 来初始化此应用程序所需的所有必要 TCP/IP 协议栈服务。具体来说，µC/TCP-IP 协议栈与 µC/DHCPc 结合使用，以便通过此接口使用 µC/Probe。有关 TCP/IP 协议栈服务的更多详细信息将在后续章节中描述。

- 18-1(11) AppHTTPS_Init() 初始化 HTTP 服务器。有关 AppHTTPS_Init() 的描述，请参见清单 8-4。

- 18-1(12) 调用 CPU_IntDisMeasMaxCurReset() 来重置 µC/CPU 模块的中断禁用时间测量功能。这样做是为了在测量最大中断禁用时间时不考虑初始化代码。

- 18-1(13) 关闭所有 LED；

- 18-1(14) 此任务按顺序打开和关闭 LED #7 到 #12，然后反转序列。

AppTaskStart() 调用 AppTCPIP_Init() 来初始化并启动 TCP/IP 协议栈。此函数在清单 8-2 中显示。

```
static void AppTCPIP_Init (NET_ERR *perr)
{
    NET_IF_NBR   if_nbr;
    CPU_BOOLEAN  link_state;

*perr = NET_INIT;                           (1)

if (*perr != NET_IF_ERR_NONE) {
    <display error on graphical LCD>        (2)
    return;
}

if_nbr = NetIF_Add((void   *)&NetIF_API_Ether,   (3)
                   (void   *)&NetIF_API_Controller, (4)
                   (void   *)&NetIF_BSP_Controller, (5)
                   (void   *)&NetIF_Dev_CFG_Controller, (6)
                   (void   *)&NetIF_API_Controller, (7)
                   (void   *)&NetIF_Phy_CFG_Controller, (8)
                   (NET_ERR *)perr);                           (9)

if (*perr != NET_IF_ERR_NONE) {
    <display error on graphical LCD>
    return;
}
}
#if (APP_CFG_DHCPc_MODULE_EN == 0u)
    AppTCPIP_CfgStaticAddr(&if_nbr, &err);
    if (*perr != NET_IF_ERR_NONE) {
        <display error on graphical LCD>
        return;
    }
#endif

NetIF_Start(if_nbr, &err);
if (*perr != NET_IF_ERR_NONE) {
    <display error on graphical LCD>
    return;
}

link_state = NetIF_LinkStateGet(if_nbr,
                                &err);
if (link_state == NET_IF_LINK_DOWN) {
    <retry for 30 seconds>
}

#if (APP_CFG_DHCPc_MODULE_EN == 0u)
    <display IP address on graphical LCD>
#else
    AppDHCPc_Init(&dhcp_err);
    if (dhcp_err != DHCPc_ERR_NONE) {
        *perr = NET_IF_ERR_INIT_INCOMPLETE;
        <display error on graphical LCD>
        return;
    }
#endif
```

### 清单 8-2 AppTCPIP_Init()

- 18-2(1) Net_Init() 是网络协议栈初始化函数。

- 18-2(2) 如果初始化过程失败，将在图形 LCD 上显示错误。

- 18-2(3) NetIF_Add() 是一个网络接口函数，负责初始化网络设备驱动程序。第一个参数是以太网 API 函数的地址。if_nbr 是此函数返回的接口索引号。第一个接口是索引号 1。如果配置了回环接口，则其接口索引号为 0。如果在 TCP/IP 协议栈配置中禁用了回环接口，则接口索引号 0 变为保留，且不分配给任何添加的接口。

- 18-2(4) 第二个参数是设备 API 函数的地址。

- 18-2(5) 第三个参数是设备 BSP 数据结构的地址。

- 18-2(6) 第三个参数是设备配置数据结构的地址。

- 18-2(7) 第四个参数是 PHY API 函数的地址。如果不存在 PHY，则传递 NULL 地址。

- 18-2(8) 第五个参数是 PHY 配置数据结构的地址。如果不存在 PHY，则传递 NULL 地址。

- 18-2(9) 错误代码用于验证函数执行的结果。

- 18-2(10) 如果在应用程序中未启用 µC/DHCPc 模块，则通过调用 AppTCPIP_CfgStaticAddr() 配置静态 IP 地址。此函数在清单 8-3 中显示。

- 18-2(11) NetIF_Start() 使网络接口准备好接收和传输数据。

- 18-2(12) 检查接口链路状态，以确保在继续之前接口处于活动状态。这是通过 NetIF_LinkStateGet() API 调用完成的。如果检测到链路状态为下，则等待链路变为活动状态 30 秒。

- 18-2(13) 如果在应用程序中未启用 µC/DHCPc 模块，则在图形 LCD 上显示配置的静态 IP 地址。

- 18-2(14) 如果在应用程序中启用了 µC/DHCPc 模块，则 AppDHCPc_Init() 对其进行初始化。

```
static void AppTCPIP_CfgStaticAddr( NET_IP_NBR   if_nbr,
                                    NET_ERR      *perr)
{
    NET_IP_ADDR  ip;
    NET_IP_ADDR  mask;
    NET_IP_ADDR  gateway;
    CPU_BOOLEAN  cfg_success;

    ip       = NetASCII_Str_to_IP((CPU_CHAR *)"10.10.1.65",
                                   perr);               /* (1) */
    mask     = NetASCII_Str_to_IP((CPU_CHAR *)"255.255.255.0",
                                   perr);               /* (2) */
    gateway  = NetASCII_Str_to_IP((CPU_CHAR *)"10.10.1.1",
                                   perr);               /* (3) */

    cfg_success = NetIP_CfgStaticAddr(if_nbr,
                                      ip,
                                      mask,
                                      gateway,
                                      perr);

    (void)&cfg_success;
}
```

### 清单 8-3 AppTCPIP_CfgStaticAddr()

- 18-3(1) 定义网络接口使用的 IP 地址。NetASCII_Str_to_IP() 将人类可读的地址转换为协议栈所需的格式。在此示例中，使用 10.10.1.0 网络中的 10.10.1.65 地址，子网掩码为 255.255.255.0。要在不同网络上运行代码，必须自定义此地址、子网掩码和默认网关 IP 地址。

- 18-3(2) 这定义了网络接口使用的子网掩码。

- 18-3(3) 这定义了网络接口使用的默认网关地址。

- 18-3(4) NetIP_CfgStaticAddr() 配置接口所需的网络参数（IP 地址、子网掩码和默认网关 IP 地址）。每个接口可以配置多个网络参数集；换句话说，一个接口可以有多个 IP 地址。可以重复 (1) 到 (4) 的行。





为接口配置所需的任意数量的网络参数集。代码构建并加载到目标后，目标将针对每个配置的地址响应 ICMP Echo（ping）请求。

AppTaskStart() 调用 AppHTTPS_Init() 来初始化并启动 HTTP 服务器模块，前提是 TCP/IP 堆栈初始化已成功。AppHTTPS_Init() 的代码如清单 8-4 所示。

```c
static void AppHTTPS_Init(void)
{
    CPU_BOOLEAN cfg_success;

    cfg_success = HTTPs_Init();
    APP_TEST_FAIL(cfg_success, DEF_OK);

    cfg_success = App_FS_Init();
    APP_TEST_FAIL(cfg_success, DEF_OK);

    cfg_success = App_FS_AddFile((CPU_CHAR *)"STATIC_INDEX_HTML_NAME",
                                (CPU_CHAR *)"index.html",
                                (CPU_FNCT_PTR) &Static_Index_HTML,
                                (CPU_INT32U) STATIC_INDEX_HTML_LEN);
    APP_TEST_FAIL(cfg_success, DEF_OK);

    cfg_success = App_FS_AddFile((CPU_CHAR *)"STATIC_LOGO_GIF_NAME",
                                (CPU_CHAR *)"logo.gif",
                                (CPU_FNCT_PTR) &Static_Logo_GIF,
                                (CPU_INT32U) STATIC_LOGO_GIF_LEN);
    APP_TEST_FAIL(cfg_success, DEF_OK);

    BSP_Temp_Init();
    App_TempSensorUpdate();
}
```

### 清单 8-4 AppHTTPS_Init()

- 8-4(1) HTTPS_Init() 启动 HTTP 服务器。
- 8-4(2) Apps_FS_Init() 初始化文件系统。HTTP 服务器需要文件系统来提供网页。在此示例中，文件系统配置为使用加载到闪存中的静态页面。
- 8-4(3) INDEX.HTML 文件随示例一起编译并加载到闪存中。Apps_FS_AddFile() 加载此文件以供 HTTP 服务器使用。这样做是为了节省 RAM 空间。在此处理器上，如同许多微控制器一样，闪存通常比 RAM 大得多。
- 8-4(4) 此示例的 INDEX.HTML 网页使用名为 logo.gif 的图像，该图像也随应用程序一起编译并加载到闪存中。Apps_FS_AddFile() 加载此文件以供 HTTP 服务器使用。
- 8-4(5) 网页显示板载温度传感器的温度，因此初始化温度传感器。
- 8-4(6) 更新温度传感器的值。

为此示例构建的网页显示 µC/OS-III 和 µC/TCP-IP 版本号。尽管这两个值是固定的，但 µC/HTTPS 允许显示动态值。在此示例中，网页使用 YRD-KRX62N 开发板上的温度传感器，并以华氏度和摄氏度显示温度。

为了使网页能够与嵌入式目标发送和接收数据，应用程序中需要定义两个附加函数。它们都位于 APP_HTTP.C 中。第一个函数是 HTTPS_ValReq()。HTTPS_ValReq() 是必须在应用程序中实现的回调函数，并应返回插入 HTML 页面中的标记对应的值。标记以 ${TOKEN} 的形式添加到 HTML 页面中。标记用于从嵌入式目标获取可变数据并将其发送到网页。以下清单描述了此回调函数。

```c
CPU_BOOLEAN HTTPS_ValReq (CPU_CHAR *p_tok,
                          CPU_CHAR **p_val)
{
    static CPU_CHAR val_buf[HTTPs_VAL_REQ_BUF_LEN];                (1)
#if (LIB_VERSION > 126u)
    CPU_INT32U ver;
#elif (LIB_STR_CFG_FP_EN == DEF_ENABLED)
    CPU_FP32 ver;
#endif
    OS_TICK os_time_tick;
#if (LIB_STR_CFG_FP_EN == DEF_ENABLED)
    CPU_FP32 os_time_sec;
#else
    CPU_INT32U os_time_sec;
    CPU_INT32U os_time_ms;
    CPU_SIZE_T os_time_len;
#endif
    OS_ERR os_err;

    (void)Str_Copy((void *)&val_buf[0], "********");
    *p_val = &val_buf[0];                                                (2)

    if (Str_Cmp(p_tok, "OS_VERSION") == 0) {   /* ---- OS VALUES ---- */ (3)
#if (LIB_VERSION > 126u)                                          (4)
#if (OS_VERSION > 30000u)
    ver = OS_VERSION / 10000;
    (void)Str_FmtNbr_Int32U(ver, 2, DEF_NBR_BASE_DEC, '.', DEF_NO, DEF_NO, &val_buf[0]);
    val_buf[2] = '.';
    ver = (OS_VERSION / 100) % 100;
    (void)Str_FmtNbr_Int32U(ver, 2, DEF_NBR_BASE_DEC, '0', DEF_NO, DEF_NO, &val_buf[3]);
    val_buf[5] = '.';
    ver = (OS_VERSION / 1) % 100;
    (void)Str_FmtNbr_Int32U(ver, 2, DEF_NBR_BASE_DEC, '0', DEF_NO, DEF_YES, &val_buf[6]);
    val_buf[8] = '\0';
#else
    ver = OS_VERSION / 100;
    (void)Str_PutNbr_Int32u(ver, 2, DEF_NBR_BASE_DEC, ' ', DEF_NO, DEF_NO, &val_buf[0]);
    val_buf[2] = '.';

    ver = (OS_VERSION % 100) / 10;
    (void)Str_PutNbr_Int32u(ver, 2, DEF_NBR_BASE_DEC, '0', DEF_NO, DEF_YES, &val_buf[3]);
    val_buf[5] = '\0';
#endif

#elif (LIB_STR_CFG_FP_EN == DEF_ENABLED)
#if (OS_VERSION > 30000u)
    ver = (CPU_FP32)OS_VERSION / 10000;
    (void)Str_PutNbr_Int32u(ver, 2, ' ', DEF_NO, &val_buf[0]);

    ver = (CPU_FP32)OS_VERSION / 100;
    (void)Str_PutNbr_Int32u(ver, 0, 1, '\0', DEF_YES, &val_buf[6]);
#else
    ver = (CPU_FP32)OS_VERSION / 100;
    (void)Str_PutNbr_Int32u(ver, 2, 2, '\0', DEF_YES, &val_buf[0]);
#endif
#endif

} else if (Str_Cmp(p_tok, "OS_TIME") == 0) {
    os_time_tick = (OS_TICK)OSTimeGet((OS_ERR *)0);
}

#if (LIB_STR_CFG_FP_EN == DEF_ENABLED)
    os_time_sec = (CPU_FP32)os_time_tick / OS_CFG_TICK_RATE_HZ;
    (void)Str_PutNbr_Int32u(os_time_sec, 7, 3, '\0', DEF_YES, &val_buf[0]);
#else
    os_time_sec = (CPU_INT32U)os_time_tick / OS_CFG_TICK_RATE_HZ;
    (void)Str_PutNbr_Int32u(os_time_sec,
                           7,
                           DEF_NBR_BASE_DEC,
                           '\0',
                           DEF_NO,
                           DEF_YES,
                           &val_buf[0]);
    (void)Str_Cat((void *)&val_buf[0],
                  ".",
                  &val_buf[0]);

    os_time_len = Str_Len((void *)&val_buf[0]);
    os_time_ms = (CPU_INT32U)(os_time_tick % OS_CFG_TICK_RATE_HZ);
    os_time_ms *= 1000 / OS_CFG_TICK_RATE_HZ;
    (void)Str_PutNbr_Int32u(os_time_ms,
                            3,
                            DEF_NBR_BASE_DEC,
                            '0',
                            DEF_NO,
                            DEF_YES,
                            &val_buf[os_time_len]);
#endif

} else if (Str_Cmp(p_tok, "NET_VERSION") == 0) {    /* ------- NETWORK PROTOCOL SUITE VALUES ------- */    (5)
#if (LIB_VERSION < 126u)
#if (NET_VERSION > 25u)
    ver = (NET_VERSION / 10000u);
    (void)Str_PutNbr_Int32u(ver,
                            2,
                            DEF_NBR_BASE_DEC,
                            '0',
                            DEF_NO,
                            DEF_NO,
                            &val_buf[0]);
    val_buf[3] = ':';

    ver = (NET_VERSION / 100) % 100u;
    (void)Str_PutNbr_Int32u(ver,
                            2,
                            DEF_NBR_BASE_DEC,
                            '0',
                            DEF_NO,
                            DEF_NO,
                            &val_buf[3]);
    val_buf[5] = ':';
    ver = (NET_VERSION / 1) % 100u;
    (void)Str_PutNbr_Int32u(ver,
                            2,
                            DEF_NBR_BASE_DEC,
                            '0',
                            DEF_NO,
                            DEF_YES,
                            &val_buf[6]);
    val_buf[8] = '\0';
#else
    ver = NET_VERSION / 100;
    (void)Str_PutNbr_Int32u(ver,
                            2,
                            DEF_NBR_BASE_DEC,
                            '0',
                            DEF_NO,
                            DEF_NO,
                            &val_buf[0]);
    val_buf[2] = ':';
    ver = (NET_VERSION / 1) % 100u;
    (void)Str_PutNbr_Int32u(ver,
                            2,
                            DEF_NBR_BASE_DEC,
                            '0',
                            DEF_NO,
                            DEF_YES,
                            &val_buf[3]);
    val_buf[5] = '\0';
#endif

#elif (LIB_STR_CFG_FP_EN == DEF_ENABLED)
#if (NET_VERSION > 20u)
    ver = (CPU_FP32)NET_VERSION / 10000u;
    (void)Str_PutNbr_Int32u(ver,
                        2,
                        2,
                        '\0',
                        DEF_NO,
                        &val_buf[0]);

    ver = (CPU_FP32)NET_VERSION / 100;
    (void)Str_PutNbr_Int32u(ver,
                        0,
                        2,
                        '\0',
                        DEF_YES,
                        &val_buf[6]);
#else
    ver = (CPU_FP32)NET_VERSION / 100;
    (void)Str_PutNbr_Int32u(ver,
                        2,
                        2,
                        '\0',
                        DEF_YES,
                        &val_buf[0]);
#endif
#endif
```





} else if (Str_Cmp(p_tok, "TMP_C") == 0) {      /* ----- APPLICATION VALUES ----- */   (6)
   (void)Str_FmtNbr_Int32s(App_TempSensorRegCfg,
                               3,
                               DEF_NBR_BASE_DEC,
                               '0',
                               DEF_NO,
                               DEF_YES,
                               sval_buf[0]);
}
} else if (Str_Cmp(p_tok, "TMP_F") == 0) {
   (void)Str_FmtNbr_Int32s(App_TempSensorRegCfg,
                               3,
                               DEF_NBR_BASE_DEC,
                               '0',
                               DEF_NO,
                               DEF_YES,
                               sval_buf[0]);
}

if ((Str_Cmp(p_tok, "TMP_C") == 0) ||          (7)
    (Str_Cmp(p_tok, "TMP_F") == 0)) {
   App_TempSensorUpdate();
}

   return DEF_OK;
}
```

### 清单 8-5 HTTPS_ValReq()

- I8-5(1) 初始化用于将嵌入式目标数据传输到 HTTP 服务器的静态存储位置。

- I8-5(2) 将用作返回参数的指针指向所请求值的存储区域位置。

- I8-5(3) 代码检索 µC/OS-III 版本号并将其转换为传输到 `sval_buf[]` 的字符。从此函数返回后，HTTP 服务器从此位置获取字符并在网页上显示它们。

- I8-5(4) 输入参数 `p_tok` 用于确定 HTTP 服务器请求的是哪个变量。

- I8-5(5) 代码检索 µC/TCP-IP 版本号并将其转换为传输到 aval_buf[] 的字符。

- I8-5(6) 根据 p_tok 选择的温度标度，代码检索评估板上温度传感器的值，并将其转换为传输到 aval_buf[] 的字符。

- I8-5(7) 如果 p_tok 请求了温度，则在下一次读取时更新温度传感器值。

HTTP 服务器所需的第二个函数是 `HTTPS_ValRx()`。此函数是一个回调函数，必须在应用程序中实现，并应处理收到的每个名称-值对的 POST 操作。此回调用于从网页获取数据，可以直接来自用户输入，也可以通过其他方式间接获取。以下是一个 HTML POST 表单示例，其中 LED 的名称以值 LED1 传递：

```
<form action="index.html" method="POST">
<p>
<input name="LED" type="hidden" value="LED1">
<input type="submit" value="Toggle LED 1" class="bluebutton">
</p>
</form>
```

HTTP 服务器回调 `HTTPS_ValRx()` 的实现将在清单 8-6 中描述。

```
CPU_BOOLEAN  HTTPS_ValRx( CPU_CHAR  *p_var,
                          CPU_CHAR  *p_val)
{
  CPU_INT16U   cmp_str;
  CPU_BOOLEAN  ret_val;


  ret_val = DEF_FAIL;


  cmp_str = Str_Cmp((CPU_CHAR *)p_var,
                    (CPU_CHAR *)HTML_LED_INPUT_NAME);                                   (1)

  if (cmp_str == 0) {
      cmp_str = Str_Cmp((CPU_CHAR *)p_var,
                        (CPU_CHAR *)HTML_LED1_TOGGLE_INPUT_VALUE);                    /* Toggle LED 1. */   (2)

      if (cmp_str == 0) {
          LED_Toggle(LED1);
          ret_val = DEF_OK;
      }
  }

  cmp_str = Str_Cmp((CPU_CHAR *)p_var,
                    (CPU_CHAR *)HTML_LED2_TOGGLE_INPUT_VALUE);                        /* Toggle LED 2. */   (3)

  if (cmp_str == 0) {
      LED_Toggle(LED2);
      ret_val = DEF_OK;
  }


  return (ret_val);
}
```

### 清单 8-6 HTTPS_ValRx()

- LS-6(1) 此函数旨在处理多个输入。第一个参数 *p_var 通过检查其名称来确定输入的变量类型。在此示例中，唯一有效的检查名称是 'LED'。

作为第二步，将确定 HTTP POST 变量的值，因为网页上的每个按钮选择不同的 LED。*p_val 的可能值为 “LED1” 或 “LED2”。当选择 “LED1”时，其对应的 LED 由 LED_Toggle() 函数切换。“LED1” 对应评估板上的 LED #15。

当选择 “LED2”时，它由 LED_Toggle() 函数切换。“LED2” 对应评估板上的 LED #4。

## 8-3 总结

本章演示了在 TCP/IP 堆栈运行后，向嵌入式应用程序添加 Web 服务器（即 HTTP 服务器）是多么容易。

提供了一个简单的 INDEX.HTML 网页作为示例。通过此示例，演示了如何向嵌入式目标获取和发送数据。

从此示例中有几点重要内容需要记住：

- 1 HTTP 是一种非常流行的协议，它允许嵌入式系统提供可远程访问的专业外观图形用户界面。在嵌入式系统中使用 Web 服务器可以免去开发人员开发客户端应用程序的必要性，因为功能强大的客户端现已随处可得：Internet Explorer、Safari、Firefox、Chrome 等。

- 2 HTTP 依赖于 TCP（传输控制协议）。TCP 是一种资源密集型协议，需要进行适当的配置和资源分配，以确保开发人员能够利用协议的优势。

# 第 9 章 音频播放器

本示例演示了 RX62N 瑞萨演示套件 (RDK) 的音频播放功能。音频播放器支持 Waveform Audio File Format (WAVE, .wav) 格式以及使用瑞萨提供的 ADPCM 工具转换的 ADPCM 文件 (.dat)。音频文件从演示套件上的 microSD 卡插槽访问。YRDKRX62N 套件未提供 microSD 卡；因此，必须获取一张才能运行示例应用程序。

音频文件可以通过以太网连接使用简单文件传输协议 (TFTP) 上传到 microSD 卡，或者可以使用配备 microSD 卡读卡器的 PC 或使用 microSD 适配器将文件写入 microSD。

本示例演示以下内容：

- 使用 PWM 输出进行音频播放
- 使用数据传输控制器 (DTC) 卸载 PWM 更新
- 用于音频播放的 ADPCM 解压缩
- 使用 µC/FS 读取/写入 microSD 卡上的内容
- µC/FTFPS 访问 microSD 卡介质
- 使用瑞萨电子公司 (REC) ADPCM 库

µC/FS 是 Micrium 的文件系统，并作为可链接库提供。该库有意仅限于提供运行此示例所需的函数和功能。

本章包含瑞萨应用笔记“Subatomic Particle Board (SPB) ADPCM 音频解决方案”中提供的大部分材料，并经瑞萨电子美国公司 (REA) 许可使用。REA 提供了本示例应用程序中使用的 ADPCM 库，该库也可免费用于其他应用程序。

## 9-1 运行项目

启动 HEW 并打开以下工作区：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNUX\GNURX.hws
```

如图 9-1 所示，在 HEW 工作区左上角右键单击 "uCOS-III-Ex6" 并选择 "Set as Current Project"。如果消息框询问是否保存会话设置中的修改，请单击 "No" 以关闭消息框。此示例项目已保存在 DefaultSession 配置中（未连接到开发板）。要连接到目标，需要为调试会话选择 J-Link 配置。在 HEW 应用程序窗口右上角，一个下拉框标记为 DefaultSession。单击下拉框并选择 JLink 作为调试目标。将出现一个消息框以保存当前调试会话的修改。单击 "Yes" 按钮确认。

HEW 尝试连接到 YRDKRX62N 板载 J-Link 调试器，如第 717 页第 4-1 节“连接到目标”中所述。连接到目标后，按 "F7" 键以确保项目已构建。项目构建后，单击 "Yes" 确认下载模块。如果对话框请求定位文件，请单击 "Cancel" 以关闭它。

J-Link 调试会话配置已设置为在每次构建后自动将示例 #6 的可执行代码下载到 YRDKRX62N 评估板。要手动强制将可执行代码下载到目标，请从下拉菜单 "Debug" 中选择 "Download Modules"，然后单击 "All Download Modules"。最后，如图 9-1 所示，单击 HEW 中的 Reset/Go 按钮，或按 "Shift"+"F5" 键。

![](img/ef2060a572efd7e3a5e73acf821080ba_799_0.png)

图 9-1 运行示例





## 9-2 运行 µC/PROBE

要运行 µC/Probe，必须选择 J-Link 接口以连接到 YRDKRX62N。µC/Probe 支持其他接口，但在此示例中，它们已被禁用。

启动 µC/Probe，并从以下目录打开 uCOS-III-Ex6-Probe.wsp 工作区：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNU RX\uCOS-III-Ex6
```

µC/Probe 可能会请求定位符号文件。项目编译后，符号文件 uCOS-III-Ex6.x 位于 \Debug 子文件夹中。

要开始监控目标，请选择“Application”选项卡并单击 µC/Probe 的“Run”按钮。µC/Probe 屏幕如图 9-2 所示。工作区中还提供了内核感知选项卡“µC/OS-III KA”。

![](img/ef2060a572efd7e3a5e73acf821080ba_800_0.png)

图 9-2 µC/Probe 音频播放器应用程序屏幕

- F9-2(1) 选定的歌曲名称
- F9-2(2) 选定的歌曲索引（可用歌曲总数中）
- F9-2(3) 播放状态：播放中；已停止；已暂停
- F9-2(4) 正在播放的歌曲索引（可用歌曲总数中）
- F9-2(5) 正在播放的歌曲名称

## 9-3 音频播放器概述

此示例项目利用 YRDKRX62N 评估板的多个功能。microSD 卡插槽可访问存储音频文件的媒体。以太网连接器允许简单文件传输协议（TFTP）客户端将文件上传到媒体。音频放大器电路提供连接外部扬声器（或耳机）的功能，以防不使用内置扬声器。电位器调节音频输出音量。最后，开关允许浏览并选择要播放的音频文件。

要禁用扬声器，请移除位于扬声器旁边的扬声器跳线（JP7，扬声器启用）。

![](img/ef2060a572efd7e3a5e73acf821080ba_801_0.png)

图 9-3 YRDKRX62N 评估板

在 RDK 的第 2 到第 4 版中，扬声器输出音量过低。此问题在第 5 版中已修复。评估板的修订版本位于板背面右下角。版本以金属掩膜层中的文本形式指示。

放大器电路的输出始终连接到“音频输出插孔”。跳线 JP7（SPK_ENA）用于在“音频输出插孔”之外启用向板载扬声器的音频输出。如果以高音量使用耳塞或耳机，可能会导致永久性听力损失。使用前请将音量设置为安全水平。音量由电位器设置，顺时针方向增加。

![](img/ef2060a572efd7e3a5e73acf821080ba_802_0.png)

图 9-4 音频放大器电路

示例应用程序开始执行后，TCP/IP 协议栈将初始化以提供简单文件传输协议（TFTP）服务。LED 反映初始化过程的状态。如果初始化失败，LED 将按图 9-5 所示的模式点亮（四个 LED 亮起）。如果初始化成功，LED 将按随时间变化的不同模式点亮。音频播放器成功初始化后，图形 LCD 上将显示帮助屏幕，如图 9-6 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_802_1.png)

图 9-5 初始化期间的圆形 LED

帮助屏幕仅在启动示例应用程序时显示一次。按开关 2 (SW2) 关闭帮助屏幕后，显示屏将切换到等待确认从 SD 卡加载文件，如图 9-7 所示。将 microSD 卡放入评估板的 microSD 卡插槽中，按开关 2 (SW2) 可使音频播放器进入信息屏幕。

![](img/ef2060a572efd7e3a5e73acf821080ba_803_0.png)

如果 microSD 卡的 \Music\ 文件夹不包含兼容音频格式的文件，应用程序将显示一条消息，指示未找到歌曲，并停留在该屏幕上，等待确认 microSD 卡中有可用文件，如图 9-7 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_803_1.png)

找到兼容音频文件后，应用程序将显示包含歌曲名称、时长、格式和可用音频文件总数的信息屏幕。播放期间，信息屏幕还显示正在播放的歌曲名称以及已用时间和进度条，如图 9-8 所示。

音频播放器导航使用评估板上的三个开关完成。开关 1 (SW1) 导航到列表中的上一首歌曲。如果选定的歌曲是列表中的第一首，按开关 1 将导航到列表中的最后一首歌曲。开关 3 (SW3) 导航到列表中的下一首歌曲。如果选定的歌曲是列表中的最后一首，按开关 3 将导航到列表中的第一首歌曲。开关 2 具有双重作用：它开始播放选定的歌曲，或者如果选定的歌曲与当前正在播放的歌曲相同，则暂停正在播放的歌曲。

![](img/ef2060a572efd7e3a5e73acf821080ba_804_0.png)

图 9-8 音频播放器信息屏幕

通过同时按下开关组合，可使用两个额外输入。同时按下开关 1 (SW1) 和开关 3 (SW3) 将显示目标的 IP 地址。IP 地址是使用简单文件传输协议将歌曲上传到 microSD 卡所必需的。同时按下开关 1 (SW1) 和开关 2 (SW2) 将弹出重新加载 microSD 卡内容的菜单。这样可以移除 microSD 卡，使用外部卡读取器加载更多音频文件。因此，可以在不重置应用程序或使用 TCP/IP 的情况下更新音频播放器。

## 9-4 以太网连接

本项目使用 DHCP 客户端，使评估板能够自动从路由器或 PC 获取 IP 地址。目标应用程序成功初始化 TCP/IP 后，它将开始监控网络链路状态。当检测到网络连接事件时，它将启动 DHCP 客户端以获取 IP 地址。应用程序在每次网络断开/连接事件后重新初始化 DHCP 客户端。在这种情况下，在使用其服务之前，可能需要通过查看显示屏来验证目标的 IP 地址。通过同时按下演示套件板上的开关 1 (SW1) 和开关 3 (SW3)，配置的 IP 地址将显示在图形 LCD 上。

![](img/ef2060a572efd7e3a5e73acf821080ba_805_0.png)

可以使用不同的网络连接方法将演示板连接到 PC。要将板直接连接到 PC，必须将以太网电缆连接到目标和 PC 的以太网插孔上，如图 9-9 所示。在此方法中，演示板会自动获取 IP 地址，由目标和 PC 协商。目标和 PC 都从链路本地地址范围获取 IP 地址：169.254.0.0/16。此过程可能需要相当长的时间，最长可达 120 秒。或者，如果板连接到路由器，如图 9-10 所示，大多数商用路由器中运行的内置 DHCP 服务器将快速向目标提供 IP 地址。

![](img/ef2060a572efd7e3a5e73acf821080ba_806_0.png)

图 9-10 将评估板连接到路由器

## 9-5 更新 microSD 卡

要通过以太网将歌曲上传到 SD 卡，评估板必须连接到路由器或直接连接到 PC。使用简单文件传输协议（TFTP）服务将文件上传到目标。要将文件传输到演示板，必须知道板的 IP 地址。当您同时按下 SW1 和 SW3 开关时，板的 IP 地址将显示在图形 LCD 上。

应用程序成功初始化后，即可使用简单文件传输协议（TFTP）服务。传输性能范围为 80 kbps 到 320 kbps，具体取决于目标 CPU 负载。文件传输可以在音频播放期间进行。在这种情况下，鉴于媒体吞吐量在播放和上传之间共享，播放可能会受到音频文件特性的影响。




本示例项目提供了以下文件夹中的音频文件示例：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\Resources\Audio Files\
```

由于应用程序不支持某些文件的格式，因此部分文件无法播放。目标应用程序可以扩展以支持更多音频格式，但这留给读者作为练习。

要将文件上传到SD卡，需在PC上执行命令行TFTP应用程序。TFTP命令行应用程序在Windows XP上可用。对于Windows 7，必须通过控制面板中的“程序和功能”选择TFTP来“打开”该应用程序。TFTP的命令行语法如下：

```
TFTP -i [Host] [{GET | PUT}] [Source] \Music\[Destination]
```

对于本示例，应始终指定选项“-i”，因为传输将以二进制格式进行。此外，目标应始终以“\Music\”为前缀，以指示音频播放器期望音频文件上传到的目录。音频文件不会在其他文件夹中搜索，包括“\Music\”可能包含的任何子文件夹。因此，上传到不同位置的文件将不可见于音频播放器。

例如，如果要上传到演示板的文件名为“hours.wav”，且演示板IP地址为192.168.1.45，则要输入的命令行（全部在一行上）如下：

```
TFTP -i 192.168.1.45 PUT
C:\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\Resources\Audio Files\horns.wav
\Music\horns.wav
```

## 9-6 WAVE 文件格式

Waveform Audio File Format（WAVE）是Microsoft资源交换文件格式（RIFF）规范的一个子集。RIFF是为多媒体平台开发的一种标记文件结构。

RIFF文件的基本构建块称为chunk。图9-11显示了chunk的表示。

![](img/ef2060a572efd7e3a5e73acf821080ba_808_0.png)

图9-11 RIFF的chunk定义

- F9-11(1) **ChunkID** 是一个四字符代码，用于标识chunk数据的表示。
- F9-11(2) **ChunkSize** 是一个32位无符号值，用于标识ChunkData部分的大小。
- F9-11(3) **ChunkData** 是固定大小或可变大小的二进制数据部分。

_RIFF form_ 是ChunkID中带有字母“RIFF”的chunk。‘RIFF’chunk中chunk数据的第一个双字是一个四字符代码值，用于标识数据表示或形式类型。在形式类型代码之后是一系列子chunk。文件中存在的子chunk取决于形式类型。

图9-12显示了典型WAVE文件的表示，该文件由RIFF chunks组成。

| 字段名 | 字段大小 |
| :--- | :--- |
| SubChunkID 'RIFF | 4 |
| ChunkSize | 4 |
| SubChunkID 'WAVE | 4 |
| Format = 'WAVE' | 4 |

| 字段名 | 字段大小 |
| :--- | :--- |
| SubChunkID 'fmt ' | 4 |
| SubChunkSize | 4 |
| Audio Format = 0x0001 | 2 |
| Channels | 2 |
| SamplesPerSec | 4 |
| AvgBytesPerSec | 4 |
| BlockAlign | 2 |
| BitsPerSample | 2 |

| 字段名 | 字段大小 |
| :--- | :--- |
| SubChunkID 'data' | 4 |
| SubChunkSize | 4 |
| data | n |

图9-12 WAVE文件格式

F9-12(1) WAVE文件以RIFF form开头。RIFF form的格式为'WAVE'，表示波形音频文件格式。

F9-12(2) WAVE规范中有几个WAVE chunks。本示例仅支持format和data chunks。format chunk描述声音的数据格式：

- **Audio Format**：指定音频编码格式。本示例仅支持Microsoft脉冲编码调制（PCM）格式。
- **Channels**：波形数据中表示的通道数量。
- **SamplesPerSec** 是每个通道应播放的每秒采样数。
- **AvgBytesPerSec** 是波形应传输的平均每秒字节数。
- **BlockAlign** 是波形数据的块对齐（以字节为单位）。

F9-12(3) data chunk包含基于format chunk字段编码的实际声音。

## 9-7 脉冲编码调制压缩

为什么要使用压缩？压缩用于节省内存空间和通信带宽，尤其是在嵌入式系统中，这两种资源都非常宝贵。在描述示例之前，将介绍不同类型的脉冲编码调制（PCM）压缩的背景知识。特别是，本示例使用自适应差分脉冲编码调制（ADPCM）压缩，但也简要介绍了标准PCM和差分脉冲编码调制（DPCM）压缩。

## 9-8 脉冲编码调制（PCM）

脉冲编码调制非常简单。每个采样都用其数值“本身”进行编码，与前一个或后一个采样值无关，也不依赖于它们。换句话说，PCM包含与其旨在再现的模拟信号对应的实际值。

## 9-9 差分脉冲编码调制（DPCM）

如果保存了上一个音频输出值，则只需保存与上一个采样的输出差值。使用最简单的DPCM编码类型，音频信号的下一个值只是当前值的一个偏移量。由于只需保存预测值与实际采样之间的差值，因此需要保存的数据更少。

使用更复杂的DPCM编码时，编码器和解码器都会预测下一个PCM值。然后采样对该预测值进行偏移。预测越好，表示相同信息所需的位数越少。图9-13显示了一种DPCM变体，其中编码器和解码器都会预测下一个PCM值。然后采样是预测值的偏移量。

![](img/ef2060a572efd7e3a5e73acf821080ba_811_0.png)

## 9-10 自适应差分脉冲编码调制（ADPCM）

ADPCM采样的采样大小仅为4位，对应一个16位PCM采样，因此压缩比为4:1。因此，一个100 Kbytes的PCM音频文件在使用ADPCM编码时仅需要25 Kbytes的内存。

在ADPCM中，算法会为每个采样调整单位步长的权重，即“步长”。例如，量化值“1”对于某个采样可能转换为输出PCM值中40的变化，但对于后续采样可能转换为72的值。这允许进一步减少数据带宽。

每个4位采样近似当前值与前一个值之间的差值。编码如图9-14所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_812_0.png)

图9-14 ADPCM编码

幅度只能是0-7个单位，但随着步长的变化或自适应，采样之间的步长最终结果可能会有很大差异。这种尺度变化是非线性的，因为使用了非线性索引表，如清单9-1所示：

```
static const unsigned char stepsizeTable[] = {
    5, 6, 7, 8, 9, 10, 11, 12,
    14, 15, 17, 18, 20, 22, 25, 27,
    30, 33, 37, 40, 44, 49, 54, 59,
    65, 72, 79, 87, 95, 105, 116, 127,
    140, 154, 170, 187, 205, 226, 248, 273,
    301, 331, 364, 400, 440, 485, 533, 586,
    645, 710, 781, 859, 945, 1039, 1143, 1258,
    1384, 1522, 1674, 1842, 2026, 2228, 2451, 2697,
    2966, 3263, 3589, 3948, 4343, 4777, 5255, 5781,
    6359, 6995, 7694, 8464, 9310, 10242, 11266, 12392,
    13632, 14995, 16494, 18144, 19958, 21954, 24150, 26565
};
```

清单9-1 非线性索引表

步长（权重）在每个采样上使用另一个非线性索引表进行更改。

| ADPCM输入 | 表中的索引 |
| :--- | :--- |
| 0 | -1 |
| 1 | -1 |
| 2 | -1 |
| 3 | -1 |
| 4 | 2 |
| 5 | 4 |
| 6 | 6 |
| 7 | 8 |

表9-1 非线性索引表

通过一个示例说明了这两个表的使用：某一时刻的步长为400（清单9-1）。如果下一个采样的幅度为5，则索引表（表9-1）行指示将步长增加到向上四个步骤给出的值，步长变为586。下一个采样是2，索引表指示在步长中使用-1的偏移量，因此新步长应减少到向下一个步骤给出的值，即533。

查找步长后，每个PCM采样由以下公式给出：

```
Output[n] = Output[n-1] ± stepsize × (B2 + 1/2 × B1 + 1/4 × B0 + 1/8)
Sign = + or -, given by B3
```

其中B3...B0是图9-14中显示的位编号。

## 9-11 ADPCM音频文件

要创建本示例项目要播放的ADPCM编码声音文件，Renesas提供了一个WAVE到ADPCM转换工具。启动位于以下目录中的转换工具'ADPCM.exe'：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\Resources\ADPCM Tool
```

将文件格式选择为“Binary”，将转换类型设置为“Encode (WAVE => ADPCM)”，然后按标记为“Go...”的按钮。

| 位 # | 3 | 2 | 1 | 0 |
|---|---|---|---|---|
| 符号 | | 幅度（0到7） | | |

图9-15 ADPCM编码设置




将出现“Encode: Input”对话框窗口以选择要编码的 WAVE 文件。单击“Open”按钮继续。

![](img/ef2060a572efd7e3a5e73acf821080ba_814_0.png)

### 图 9-16 Encode: Input 对话框

将出现“Encode: Output”对话框窗口以保存输出文件。要保存的文件类型（“保存为类型:”）必须是默认的“ADPCM Files (*.dat)”。此实用程序生成的 ADPCM 文件不包含采样率信息。因此，为了使示例应用程序能够正确设置音频硬件，文件名在扩展名之前必须包含采样率：ExampleSong-44100.dat。与 ADPCM 文件不同，WAV 文件 (.wav) 不需要任何特殊的命名约定。但是，文件名不得超过 app_audio.c 中定义的 APP_SONG_NAME_SIZE_MAX（默认为 48）字符数。

![](img/ef2060a572efd7e3a5e73acf821080ba_814_1.png)

### 图 9-17 Encode: Output 对话框

## 9-12 音频管理器

音频管理器负责将应用程序与音频硬件、音频流和音频缓冲区分离。音频管理器源代码位于 audio.c 和 audio.h 中。图 9-17 显示了音频管理器的流程图。

![](img/ef2060a572efd7e3a5e73acf821080ba_815_0.png)

- 图 9-18(1) 通过调用 AudioStream_Open() 打开音频流。该函数根据采样率配置音频硬件。音频硬件配置成功后，音频流将置于“已打开”状态。

- 图 9-18(2) 应用程序通过调用 AudioBuf_Get() 从音频管理器请求缓冲区。如果有缓冲区可用，则消耗音频缓冲区信号（信号量递减）。音频管理器从空闲音频缓冲区池中获取音频缓冲区。

- 图 9-18(3) 音频流模块初始化后，应用程序必须至少调用一次 AudioStream_VolSet() 来设置音频流音量。否则，音频流音量将保持为零。

- 图 9-18(4) 应用程序开始用音频样本填充缓冲区。当缓冲区填满后，将其发送到音频管理器以供硬件处理。AudioBuf_Enqueue() 将缓冲区入队到音频管理器缓冲区队列中。如果音频缓冲区队列中的元素数量已达到最小缓冲阈值，则初始化数据传输控制器 (DTC) 以在无需 CPU 干预的情况下将缓冲区数据复制到 MTU 通道 8 (MTU8)。

- 图 9-18(5) 缓冲区传输到 MTU8 后，将为 MTU9 源生成 DTC 传输完成中断。

- 图 9-18(6) 音频回调函数（从 MTU9 中断向量调用）将处理后的音频缓冲区返回到空闲音频缓冲区池中。

- 图 9-18(7) 如果音频缓冲区队列中有另一个缓冲区可用，则启动另一次 DTC 传输。

- 图 9-18(8) 音频回调函数发出“音频缓冲区信号”信号量，指示缓冲区已返回到空闲音频缓冲区池中。如果应用程序正在等待缓冲区，此操作将恢复该应用程序的执行。

- 图 9-18(9) 应用程序通过调用 AudioStream_Close() 关闭音频流。如果音频缓冲区队列中仍有缓冲区，则音频流不会直接关闭。相反，它将进入“正在关闭”状态，并等待“流关闭信号”信号量。否则，它将进入“已关闭”状态并返回到应用程序。

- 图 9-18(10) 在“正在关闭”状态下，当音频缓冲区队列中的所有缓冲区都已由 DTC 处理完毕时，音频回调函数发出“流关闭信号”信号量，音频流进入“已关闭”状态。如果在所有音频缓冲区处理完毕之前调用了 AudioStream_Close()，则此操作将恢复应用程序的执行。

此音频管理器架构非常高效，因为它将 CPU 从将音频样本从应用程序缓冲区传输到 MTU 的任务中解放出来。该任务由 DTC 处理，无需 CPU 干预。DTC 还降低了系统的总开销，因为仅在完整缓冲区的内容传输完毕时才会中断 CPU。例如，如果应用程序以 44100 Hz 采样，假设缓冲区大小为 1024 字节，每个样本分辨率为 16 位，则音频缓冲区最多可容纳 512 个样本，因此 CPU 每隔 512 × 22.67 µs = 11.6 ms 发生一次中断，而不是每个样本（每个样本每隔 22.67 µs 发生一次）都发生中断。

## 9-13 音频管理器的实现

音频管理器支持具有以下设置的音频流：

- 音频格式：未压缩 PCM 或 ADPCM
- 每个样本的位数：8 或 16 位（未压缩 PCM），或 4 位（ADPCM）。
- 声道数：单声道或立体声。

ADPCM 仅支持单声道格式。由于性能限制，立体声格式在高采样率下可能无法播放。

- 采样率：8000、11025、16000、22050、24000、32000、44100 或 48000 Hz。

音频管理器具有配置参数，可针对不同系统调整其内存需求。可用的配置参数如下：

```c
#define AUDIO_CFG_BUF_NBR 10u
#define AUDIO_CFG_BUF_SIZE 512u
#define AUDIO_CFG_BUF_TH 10u
```

AUDIO_CFG_BUF_NBR 配置音频缓冲区的最大数量。
AUDIO_CFG_BUF_SIZE 配置音频缓冲区的大小。
AUDIO_CFG_BUF_TH 配置在激活音频传输之前的缓冲阈值（以毫秒为单位）。

清单 9-2 显示了由应用程序填充的音频缓冲区数据类型。

```c
typedef struct audio_buf AUDIO_BUF;
struct audio_buf {
    void            *DataPtr;           (1)
    CPU_SIZE_T      Samples;            (2)
    AUDIO_BUF       *NextPtr;           (3)
};
```

### 清单 9-2 音频缓冲区结构

- 1. **DataPtr** 指向音频缓冲区的数据部分。应用程序必须根据其格式将音频数据写入此内存位置。
- 2. **Samples** 是应用程序在音频缓冲区数据部分中提供的样本数。音频缓冲区所持有的样本总数由 **AudioStream_Open()** 函数返回。
- 3. **NextPtr** 是指向下一个音频缓冲区的指针。音频管理器在内部使用它来排队多个音频缓冲区。应用程序不得修改此字段。

清单 9-3 显示了音频流打开函数。

```c
CPU_BOOLEAN AudioStream_Open (CPU_INT08U  fmt,
                              CPU_INT08U  ch,
                              CPU_INT32U  sample_freq,
                              CPU_SIZE_T  *p_samples_buf)

{
    CPU_INT08U  bits_per_sample;
    CPU_INT08U  bits_per_sample;
    CPU_INT32U  freq;
    CPU_INT32U  pwm_per;
    CPU_INT32U  skip_cnt;
    CPU_INT32U  max_buf;
    CPU_INT32U  q_th;
    CPU_SR_ALLOC();

    if (p_samples_buf == (CPU_SIZE_T *)0) {
        return (DEF_FAIL);
    }

    switch (fmt) {                                          (1)
    case AUDIO_STREAM_PWM_04_ADPCM:
        bits_per_sample = 4u;
        if (ch != 1u) {
            return (DEF_FAIL);
        }
        break;

    case AUDIO_STREAM_PWM_08_UNSIGNED:
        bits_per_sample = 8u;
        break;

    case AUDIO_STREAM_PWM_16_UNSIGNED:
    case AUDIO_STREAM_PWM_16_SIGNED:
        bits_per_sample = 16u;
        break;

    default:
        return (DEF_FAIL);
    }

    switch (ch) {                                          (2)
    case 1u:
    case 2u:
        break;

    default:
        return (DEF_FAIL);
    }

    switch (sample_freq) {
    case 8000u:
    case 11025u:
    case 16000u:
    case 22050u:
    case 24000u:
    case 32000u:
    case 44100u:
    case 48000u:
    break;
    default:
    return (DEF_FAIL);
    }

    freq = BSP_CPU_CoreClkFreq();
    if ((sample_freq * 256u * 2u) > freq) {
        return (DEF_FAIL);
    }

    skip_cnt = freq / (sample_freq * 256u * 2u);
    if (skip_cnt > 8u) {
        skip_cnt = 8u;
    }

    pwm_per = freq / (sample_freq * skip_cnt);
    if (pwm_per > DEF_INT_16U_MAX_VAL) {
        return (DEF_FAIL);
    }
    if (pwm_per < DEF_INT_8U_MAX_VAL) {
        return (DEF_FAIL);
    }

    q_th = (sample_freq * AUDIO_CFG_BUF_TH * ch * bits_per_sample +
            (DEF_TIME_NBR_MS_PER_SEC * AUDIO_CFG_BUF_SIZE * DEF_OCTET_NBR_BITS) / 2u /
            (DEF_TIME_NBR_MS_PER_SEC * AUDIO_CFG_BUF_SIZE * DEF_OCTET_NBR_BITS));
    if ((ch == 2u) ||
        (fmt == AUDIO_STREAM_PWM_04_ADPCM)) {
        max_buf = AUDIO_CFG_BUF_NBR - 1u;
    } else {
        max_buf = AUDIO_CFG_BUF_NBR;
    }

    if (q_th < 1u) {
        q_th = 1u;
    } else if (q_th > max_buf) {
        q_th = max_buf;
    }
}





## 清单 9-3 Audio_StreamOpen()

```c
CPU_CRITICAL_ENTER();

if (AudioStream_State != AUDIO_STREAM_CLOSED) {
    CPU_CRITICAL_EXIT();
    return (DEF_FAIL);
}

AudioStream_State        = AUDIO_STREAM_OPENED;          // (9)
AudioStream_BytesPerSample = bits_per_sample;
AudioStream_SampleFreq   = sample_freq;
AudioStream_Channels     = ch;
AudioStream_Fmt          = fmt;
AudioStream_PWMPer       = pwm_per;
AudioStream_Buffering    = DEF_TRUE;

AudioBuf_Qth             = q_th;
CPU_CRITICAL_EXIT();

*p_samples_buf = AUDIO_CFG_BUF_SIZE /
                 (AUDIO_PWM_BITS_PER_SAMPLE + DEF_OCTET_NBR_BITS - 1u) /
                 DEF_OCTET_NBR_BITS;

if ((ch == 2u) ||
    (fmt == AUDIO_STREAM_FMT_04_ADPCM)) {    // (10)
    AudioBuf_Aux = AudioBuf_Get();
} else {
    AudioBuf_Aux = (AUDIO_BUF *)0;
}

if (fmt == AUDIO_STREAM_FMT_04_ADPCM) {    // (11)
    R_adpcm_initDec(&AudioADPCM_Env);
}

PWM_Cfg(pwm_per, skip_cnt);                  // (12)

return (DEF_OK);
}
```

- 19-3(1) 音频管理器支持四种不同的采样格式：
  - AUDIO_STREAM_FMT_04_ADPCM: ADPCM 编码的采样
  - AUDIO_STREAM_FMT_08_UNSIGNED: 无符号 8 位采样 (0...255)
  - AUDIO_STREAM_FMT_16_UNSIGNED: 无符号 16 位采样 (0...65535)
  - AUDIO_STREAM_FMT_16_SIGNED: 有符号 16 位采样 (-32768...32767)

- 19-3(2) 未压缩 PCM 音频流的声道数限制为单声道和立体声。仅支持单声道 ADPCM 音频流。

- 19-3(3) 音频管理器仅支持以下采样率：8000、11025、16000、22050、24000、32000、44100 和 48000 Hz。

- 19-3(4) BSP_CPU_PerClkFreq() 用于获取外设时钟频率。它必须允许 MTU 计数器的两倍过采样。

- 19-3(5) MTU9 具有中断跳过功能，用于创建音频流的过采样。例如，在 48 MHz 外设时钟下，44100 Hz 采样率的音频流每个采样点将跳过 48000000 / (44100 x 256 x 2) = 2 个中断。

- 19-3(6) PWM 周期基于外设时钟频率、音频流采样率和中断跳过次数计算得出。例如，在 48 MHz 外设时钟下，44100 Hz 采样率的音频流将需要 48000000 / (44100 x 2) = 544 个计数的 PWM 周期。

- 19-3(7) DTC 传输激活的音频缓冲区队列阈值基于音频流格式和配置的缓冲阈值 AUDIO_CFG_BUF_TH 计算得出。

- 19-3(8) 立体声和 ADPCM 音频流需要一个辅助缓冲区用于内部处理。

- 19-3(9) 音频流的状态设置为“打开”状态。

- 19-3(10) 为立体声或 ADPCM 音频流分配辅助缓冲区。

- 19-3(11) 对于 ADPCM 音频流，初始化 ADPCM 解码器。

- 19-3(12) 通过使用指定周期和中断跳过次数配置 MTU8 和 MTU9 来初始化 PWM 输出。

清单 9-4 显示了音频缓冲区入队函数以及将音频流样本从 8 位未压缩 PCM 输入转换为 PWM 输出样本所需的处理。

## 清单 9-4 AudioBuf_Enqueue()

```c
void AudioBuf_Enqueue (AUDIO_BUF *p_buf)
{
    AUDIO_BUF    *p_last;
    CPU_INT08U   *p_buf_data_08;
    CPU_INT16U   *p_buf_data_16;
    CPU_INT16U   *p_buf_aux_16;
    CPU_INT16U   *p_sample_aux_16;
    CPU_SIZE_T   buf_ix;
    CPU_SIZE_T   buf_alt_ix;
    CPU_SIZE_T   buf_cnt;
    CPU_INT16S   sample_16;
    CPU_SIZE_T   nbr_samples;
    CPU_INT16U   vol;
    CPU_INT16U   dec;
    CPU_SR_ALLOC();

    if (p_buf == (AUDIO_BUF *)0) {
        return;
    }

    if (AudioStream_State != AUDIO_STREAM_OPENED) {
        AudioOut_Abort(p_buf);
        return;
    }

    if (p_buf->Samples == 0u) {
        AudioOut_Abort(p_buf);
        return;
    }

    switch (AudioStream_Fmt) {
        case AUDIO_STREAM_FMT_04_ADPCM:
            break;

        case AUDIO_STREAM_FMT_08_UNSIGNED:
            p_buf_data_08 = (CPU_INT08U *)p_buf->DataPtr;
            p_buf_data_16 = (CPU_INT16U *)p_buf->DataPtr;

            vol = (CPU_INT32U)(AudioStream_PWMPer * AudioStream_Vol) / DEF_INT_08U_MAX_VAL;

            switch (AudioStream_Channels) {
                case 1u:
                    nbr_samples = p_buf->Samples;                                (4)
                    buf_ix = nbr_samples - 1u;
                    for (buf_cnt = 0u; buf_cnt < nbr_samples; buf_cnt++) {
                        sample_16 = p_buf_data_08[buf_ix];
                        sample_16 -= 128;                                        (5)
                        sample_16 *= vol;
                        sample_16 /= 100;
                        sample_16 <<= AudioStream_FWPerm / 2;                    (6)
                        p_buf_data_16[buf_ix] = sample_16;                       (7)
                        buf_ix--;
                    }
                    break;

                case 2u:
                    p_buf_aux_16 = (CPU_INT16U *)AudioBuf_Aux->DataPtr;
                    nbr_samples = p_buf->Samples / 2u;
                    for (buf_ix = 0u, buf_aux_ix = 0u; buf_ix < nbr_samples; buf_ix++, buf_aux_ix += 2u) {
                        sample_16 = p_buf_data_08[buf_aux_ix + 1u];              (8)
                        sample_16 -= 128;
                        sample_16 *= vol;
                        sample_16 /= 100;
                        sample_16 <<= AudioStream_FWPerm / 2;
                        p_buf_aux_16[buf_ix] = sample_16;

                        sample_16 = p_buf_data_08[buf_aux_ix];                   (9)
                        sample_16 -= 128;
                        sample_16 *= vol;
                        sample_16 /= 100;
                        sample_16 <<= AudioStream_FWPerm / 2;
                        p_buf_data_16[buf_ix] = sample_16;                       (10)
                    }

                    Mem_Copy((CPU_INT08U *)p_buf->DataPtr + (AUDIO_CFG_BUF_SIZE / 2u),
                             p_buf_aux_16,
                             nbr_samples * sizeof(CPU_INT16U));
                    break;

                default:
                    AudioBuf_Abort(p_buf);
                    return;
            }
            break;

        case AUDIO_STREAM_FMT_16_UNSIGNED:
            ...
            break;
        case AUDIO_STREAM_FMT_16_SIGNED:
            ...
            break;
        default:
            AudioBuf_Abort(p_buf);
            return;
    }

    CPU_CRITICAL_ENTER();

    if (AudioBuf_Q_Entries == 0u) {
        AudioBuf_Q_HeadPtr = p_buf;
    } else {
        p_last = AudioBuf_Q_TailPtr;
        p_last->NextPtr = p_buf;
    }

    AudioBuf_Q_TailPtr = p_buf;
    AudioBuf_Q_Entries++;

    if ((AudioStream_Buffering == DEF_TRUE) &&
        (AudioBuf_Q_Entries > AudioBuf_QTh)) {
        AudioStream_Buffering = DEF_FALSE;
        p_buf = AudioBuf_Q_HeadPtr;
        CPU_CRITICAL_EXIT();
        DTC_SetXfer(p_buf);
    } else {
        DTC_En();
    }
    CPU_CRITICAL_EXIT();
}
```

- 19-4(1) 音频缓冲区入队函数检查音频流状态是否为“打开”，以避免在调用 AudioStream_Close() 后继续音频播放。音频缓冲区通过 AudioBuf_Abort() 返回到空闲音频缓冲区池。

- 19-4(2) 如果没有向音频缓冲区写入任何样本，则该缓冲区仅通过 `AudioBuf_Abort()` 返回到空闲音频缓冲区池。

- 19-4(3) 音频管理器支持为每个待入队的音频缓冲区更改音量。音频流音量通过 `AudioStream_VolSet()` 进行调整。由于 PWM 范围取决于采样率，输入样本也必须缩放到完整的 PWM 范围。这两项操作合并为单个音量因子。

- 19-4(4) 对于单声道音频流，输入样本的缩放就地进行。由于 PWM 样本需要 16 位分辨率，仅将音频缓冲区的一半提供给应用程序，以便扩展使用缓冲区的剩余空间。

- 19-4(5) 在缩放输入样本之前，每个样本必须转换为有符号值。这允许对正负样本值进行正确的缩放。

- 19-4(6) 由于 PWM 样本是无符号值，缩放后的输入样本必须移位到 PWM 范围的一半。

- 19-4(7) 将输入样本转换为 PWM 样本后，该值存储在音频缓冲区中。音频缓冲区按逆序处理，以避免任何输入样本被从 8 位到 16 位的扩展所覆盖。

- 19-4(8) 对于立体声音频流，输入样本的处理需要一个辅助缓冲区来去交织左声道和右声道样本。右声道样本被处理并存储在辅助缓冲区中。

- 19-4(9) 左声道样本被处理并存储在音频缓冲区的前半部分。

- 19-4(10) 缩放和去交织过程完成后，辅助缓冲区的样本被复制到音频缓冲区的后半部分。

- 19-4(11) 如果音频缓冲区队列中没有任何元素，则包含转换后输入样本的音频缓冲区将作为第一个元素入队。

- 19-4(12) 如果音频缓冲区队列不为空，后续音频缓冲区将作为最后一个元素入队。





19-4(13) 如果音频流处于缓冲模式且音频缓冲队列中的元素数量大于缓冲阈值，则激活播放。

19-4(14) 数据传输控制器（DTC）使用音频缓冲队列中的第一个元素进行初始化。

19-4(15) 通过启用数据传输控制器（DTC）来激活播放。

清单 9-5 显示了在每次 DTC 传输完成时调用的音频回调函数。

```
void AudioCallbackHandler (void)
{
    AUDIO_BUF *p_buf;
    AUDIO_BUF *p_buf_next;
    OS_ERR   os_err;

    if (AudioBuf_Q_Entries > 0u) {
        p_buf = AudioBuf_Q_HeadPtr;
        if (AudioBuf_Q_Entries > 1u) {
            p_buf_next = p_buf->NextPtr;                    (1)
            DTC_SetXfer(p_buf_next);                        (2)
            DTC_IntAck();                                   (3)
            AudioBuf_Q_HeadPtr = p_buf_next;                (4)
        } else {                                            (5)
            AudioBuf_Q_HeadPtr = (AUDIO_BUF *)0;
            AudioBuf_Q_TailPtr = (AUDIO_BUF *)0;
            AudioStream_Buffering = DEF_TRUE;
            if (AudioStream_State == AUDIO_STREAM_CLOSING) { (6)
                AudioStream_State = AUDIO_STREAM_CLOSED;
                OSSemPost(&AudioStream_ClosedSem,
                          OS_OPT_POST_FLAG,
                         &os_err);
            }
        }
        DTC_Dis();                                          (7)
    }
    AudioBuf_Q_Entries--;
    AudioBuf_Abort(p_buf);                                  (8)
}
```

- 19-5(1) 与 DTC 传输完成相关的音频缓冲区是音频缓冲队列的头部。
- 19-5(2) 如果音频缓冲队列中有多个元素，则音频缓冲队列中的下一个缓冲区必须准备好由 DTC 传输。
- 19-5(3) DTC 使用音频缓冲队列中的下一个元素进行初始化。
- 19-5(4) 确认 DTC 中断以激活下一次传输。
- 19-5(5) 如果音频缓冲队列中只有一个元素，则清空队列并启用音频流缓冲。
- 19-5(6) 如果音频流状态设置为 'closing' 状态，则状态更改为 'closed' 并发布 'Stream Close Signal' 信号量。
- 19-5(7) DTC 被禁用。
- 19-5(8) 通过调用 AudioBuf_Abort() 将与 DTC 传输完成相关的音频缓冲区返回到空闲音频缓冲池。

## 9-14 摘要

得益于 MTU 和 DTC 等外设，RX62N 在音频播放等应用特定角色中表现出色。MTU 生成用于音频输出的 PWM 波形，从而避免了对数字模拟转换器（DAC）的需求。DTC 允许在无需 CPU 干预的情况下在内存与外设之间双向传输数据，从而减少了这些操作原本会对应用程序造成的开销。

瑞萨电子公司（REC）ADPCM 库帮助用户快速上手本示例等应用程序。在本音频播放器应用程序中使用 ADPCM 演示了压缩在减少通信带宽和存储所需空间方面的优势。

有几个有趣的数字信号处理练习可以进一步扩展本示例应用程序：

- 滤波：从文件读取音频样本后，可以将其传递给滤波函数以操纵其值。滤波应用示例包括自动调整音量（自动增益控制）、均衡、立体声流中的人声消除、噪声消除、回声、混响和音调转换等。

- 效果：音频样本也可以作为不一定操纵样本值的滤波函数的输入。此类滤波函数可用于创建例如使用评估板 LED 的可视化效果。快速傅里叶变换可以提供频率箱，阈值检测器可以启用或禁用每个 LED。使用一系列带通无限冲激响应（IIR）滤波器并保持信号能量的运行平均值，也可以实现类似结果。

本示例应用程序的其他增强功能可以包括：

- 解码：音频播放器示例可以扩展以支持其他音频格式，例如 MPEG Layer-3（MP3）。

- 流式传输：使用示例应用程序中提供的 TCP/IP 堆栈，TCP 或 UDP 服务器可以将传入的有效载荷重定向到音频管理器。

# RX600 的 µC/OS-III 移植

本附录描述了 µC/OS-III 对瑞萨 RX600 架构的适配（这称为移植）。该移植由 Micrium/Renesas 完成，这些文件大多数情况下不需要更改。瑞萨 RX600 移植适用于所有 RX600 MCU。

移植文件位于以下目录：

```
\Micrium\Software\uCOS-III\Ports\Renesas\RX600\HEW
\Micrium\Software\uCOS-III\Ports\Renesas\RX600\GNU\RX
```

RX600 的 µC/OS-III 移植文件包含四个文件：

- OS_CPU.H
- OS_CPU_C.C
- OS_CPU_A.INC
- OS_CPU_A.SRC

上述移植文件的内容将在以下各节中详细说明。关于内核感知与非内核感知中断处理程序的说明在第 A-7 节第 855 页。最后一节描述了如何编写 ISR 以满足 µC/OS-III 的要求。

RX600 程序员模型在第 2 章“瑞萨 RX600 MCU”第 675 页中介绍，本附录假设读者已熟悉该模型。

## A-1 OS_CPU.H

OS_CPU.H 包含特定于处理器和实现的 #define 常量、宏和 typedef。OS_CPU.H 如清单 A-1 所示。

```
#ifndef OS_CPU_H                                    (1)
#define OS_CPU_H
#ifdef OS_CPU_GLOBALS                               (2)
#define OS_CPU_EXT
#else
#define OS_CPU_EXT  extern
#endif

/*
*********************************************************************************************************
*                                               MACROS
*********************************************************************************************************
*/

#if    OS_CFG_TS_EN == 1u
#define OS_TS_GET()              (CPU_TS)CPU_TS_Get32()    (3)
#else
#define OS_TS_GET()              (CPU_TS)0u
#endif

/*
*********************************************************************************************************
*                                               PROTOTYPES
*********************************************************************************************************
*/

void   OSCtxSw                 (void);                (4)
void   OSIntCtxSw              (void);
void   OSStartHighRdy          (void);

void   OS_CPU_TickInit(void);                         (5)

#endif
```

- LA-1(1) 这是典型的多重头文件包含保护。
- LA-1(2) OS_CPU_GLOBALS 和 OS_CPU_EXT 允许声明特定于此移植的全局变量。RX600 移植目前未定义任何移植特定变量。
- LA-1(3) 时间戳通过调用 µC/CPU 函数 CPU_TS_Get32() 获得，该函数返回 32 位自由运行计数器的值，即使仅可用 16 位硬件定时器也是如此（参见附录 B，瑞萨 RX600 的 µC/CPU 移植）。
- LA-1(4) 强制性 µC/OS-III 函数的原型。
- LA-1(5) 负责初始化 µC/OS-III 使用的定时器的函数原型。该函数在板级支持包（BSP）中定义。

任务级上下文切换由软件中断执行。软件中断指令的行为几乎与中断完全相同，只不过它是由代码同步调用的。软件中断处理程序由 OS_CPU_A.SRC 中的 OSCtxSw() 实现。

瑞萨 RX 和 GNU RX 编译器的任务级上下文切换宏定义如清单 A-2 所示。

| 编译器 | 定义 |
|---|---|
| 瑞萨 RX 编译器 | `#Define OS_TASK_SW() int_exception(1) /* Renesas RX Compiler */` |
| GNU RX 编译器 | `#Define OS_TASK_SW() _builtin_rx_int(1) /* GNU RX Compiler */` |

清单 A-2 任务级上下文切换宏





## A-2 OS_CPU_C.C

µC/OS-III 移植需要定义以下函数：

- OSIdleTaskHook()
- OSInitHook()
- OSStatTaskHook()
- OSTaskCreateHook()
- OSTaskDelHook()
- OSTaskReturnHook()
- OSTaskStatInit()
- OSTaskSwHook()
- OSTimeTickHook()

## A-2-1 OS_CPU_C.C - OSIdleTaskHook()

空闲任务钩子允许移植开发人员扩展空闲任务的功能。例如，当没有其他更高优先级任务运行时，它可以将处理器置于低功耗模式。这对于电池供电的应用尤其有用。清单 A-3 显示了 OSIdleTaskHook() 的 RX600 代码。

```c
void OSIdleTaskHook (void)
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppIdleTaskHookPtr != (OS_APP_HOOK_VOID)0) {
        (*OS_AppIdleTaskHookPtr)();
    }
#endif
}
```

清单 A-3 OS_CPU_C.C – OSIdleTaskHook()

- LA-3(1) 应用程序级钩子函数由 OS_CFG_APP_HOOKS_EN 启用。

- LA-3(2) 如果应用程序开发人员希望在空闲任务的每次迭代中调用自定义函数，则开发人员需要将 OS_AppIdleTaskHookPtr 的值初始化为指向要调用的所需函数。µC/OS-III 在调用 OSInit() 时将 OS_AppIdleTaskHookPtr 初始化为 NULL，因此应用程序代码必须仅在调用 OSInit() 后设置此指针。

OSIdleTaskHook() 不在临界区内被调用。

应用程序钩子函数不得进行任何阻塞调用，因为空闲任务绝不能阻塞。换句话说，它不能调用 OSTimeDly()、OSTimeDlyHMSM()、OSTaskSuspend()（用于挂起“自身”）以及任何 OS???Pend() 函数。

应用程序钩子的示例可在 OS_APP_HOOKS.C 中找到。

- LA-3(3) 应用程序级空闲任务钩子在不带任何参数的情况下被调用。

## A-2-2 OS_CPU_C.C – OSInitHook()

清单 A-4 显示了 OSInitHook() 的 RX600 代码。OSInitHook() 没有应用程序级钩子。OSInitHook() 对希望添加特定于移植的初始化的移植开发人员很有用。OSInitHook() 由 OSInit() 在 OSInit() 开头处调用。

```c
void OSInitHook (void)
{
}
```

清单 A-4 OS_CPU_C.C – OSInitHook()

## A-2-3 OS_CPU_C.C - OSStatTaskHook()

OSTaskStatHook() 允许移植开发人员通过包含额外统计信息来扩展统计任务的功能。OSStatTaskHook() 在计算总 CPU 使用率后被调用（请参阅 OS_STAT.C 中的 OS_StatTask()）。清单 A-5 显示了 OSStatTaskHook() 的 RX600 代码。

```c
void OSStatTaskHook (void)
{
#if OS_CPU_APP_HOOKS_EN > 0
    if (OS_AppStatTaskHookPtr != (OS_APP_HOOK_VOID)0) {        (1)
        (*OS_AppStatTaskHookPtr)();                            (2)
    }
#endif
}
```

清单 A-5 OS_CPU_C.C - OSStatTaskHook()

- LA-5(1) 如果应用程序开发人员希望 µC/OS-III 的统计任务（即 OS_StatTask()）调用应用程序中的自定义函数，则开发人员必须将 OS_AppStatTaskHookPtr 的值初始化为指向所需函数。µC/OS-III 在调用 OSInit() 时将 OS_AppStatTaskHookPtr 初始化为 NULL，因此应用程序代码必须仅在调用 OSInit() 后设置此指针。

OSStatTaskHook() 不在临界区内被调用。

应用程序钩子函数不得进行任何阻塞调用，因为这会影响统计任务的行为。

应用程序钩子的示例可在 OS_APP_HOOKS.C 中找到。

- LA-5(2) 应用程序级统计任务钩子在不带任何参数的情况下被调用。

## A-2-4 OS_CPU_C.C – OSTaskCreateHook()

OSTaskCreateHook() 为移植开发人员提供了在创建任务时添加特定于移植的代码的机会。OSTaskCreateHook() 在 OS_TCB 字段初始化后、但在使任务准备好运行之前被调用。清单 A-6 显示了 OSTaskCreateHook() 的 RX600 代码。

```c
void OSTaskCreateHook (OS_TCB *p_tcb)
{
#if OS_CPU_HOOKS_EN > 0
    if (OS_AppTaskCreateHookPtr != (OS_APP_HOOK_TCB)0) {      (1)
        (*OS_AppTaskCreateHookPtr)(p_tcb);                     (2)
    }
#else
    (void)p_tcb;                                               /* Prevent compiler warning */
#endif
}
```

清单 A-6 OS_CPU_C.C – OSTaskCreateHook()

- LA-6(1) 如果应用程序开发人员希望在创建任务时调用自定义函数，则开发人员需要将 OS_AppTaskCreateHookPtr 的值初始化为指向要调用的所需函数。µC/OS-III 在调用 OSInit() 时将 OS_AppTaskCreateHookPtr 初始化为 NULL，因此应用程序代码必须仅在调用 OSInit() 后设置此指针。

应用程序钩子函数不得进行任何阻塞调用，并应尽快执行其功能。

OSTaskCreateHook() 不在临界区内被调用。

应用程序钩子的示例可在 OS_APP_HOOKS.C 中找到。

- LA-6(2) 应用程序级任务创建钩子接收正在创建的任务的 OS_TCB 地址。

## A-2-5 OS_CPU_C.C – OSTaskDelHook()

OSTaskDelHook() 为移植开发人员提供了在删除任务时添加特定于移植的代码的机会。OSTaskDelHook() 在任务从所有列表（就绪列表、时钟列表或挂起列表）中移除后被调用。清单 A-7 显示了 OSTaskDelHook() 的 RX600 代码。

```c
void OSTaskDelHook (OS_TCB *p_tcb)
{
#if OS_CPU_HOOKS_EN > 0
    if (OS_AppTaskDelHookPtr != (OS_APP_HOOK_TCB)0) {             (1)
        (*OS_AppTaskDelHookPtr)(p_tcb);                            (2)
    }
#else
    (void)p_tcb;                                                   /* Prevent compiler warning */
#endif
}
```

清单 A-7 OS_CPU_C.C – OSTaskDelHook()

- LA-7(1) 如果应用程序开发人员希望在删除任务时调用自定义函数，则开发人员需要将 OS_AppTaskDelHookPtr 的值初始化为指向要调用的所需函数，µC/OS-III 在调用 OSInit() 时将 OS_AppTaskDelHookPtr 初始化为 NULL，因此应用程序代码必须仅在调用 OSInit() 后设置此指针。

应用程序钩子函数不得进行任何阻塞调用，并应尽快执行其功能。

OSTaskDelHook() 在临界区内被调用。

应用程序钩子的示例可在 OS_APP_HOOKS.C 中找到。

- LA-7(2) 应用程序级任务删除钩子接收正在删除的任务的 OS_TCB 地址。

## A-2-6 OS_CPU_C.C – OSTaskReturnHook()

在 µC/OS-III 中，任务绝不允许返回。但是，如果这种情况“意外”发生，µC/OS-III 会捕获此情况并删除违规任务。但是，在任务被删除之前会调用 OSTaskDelHook()。清单 A-8 显示了 OSTaskReturnHook() 的 RX600 代码。

```c
void OSTaskReturnHook (OS_TCB *p_tcb)
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppTaskReturnHookPtr != (OS_APP_HOOK_TCB)0) {      (1)
        (*OS_AppTaskReturnHookPtr)(p_tcb);                     (2)
    }
#else
    (void)p_tcb;          /* Prevent compiler warning */
#endif
}
```

清单 A-8 OS_CPU_C.C – OSTaskReturnHook()

- LA-8(1) 如果应用程序开发人员希望在任务返回时调用自定义函数，则开发人员需要将 OS_AppTaskReturnHookPtr 的值初始化为指向要调用的所需函数。µC/OS-III 在调用 OSInit() 时将 OS_AppTaskReturnHookPtr 初始化为 NULL，因此应用程序代码必须仅在调用 OSInit() 后设置此指针。

应用程序钩子函数不得进行任何阻塞调用，并应尽快执行其功能。

OSTaskReturnHook() 不在临界区内被调用。

应用程序钩子的示例可在 OS_APP_HOOKS.C 中找到。

- LA-8(2) 应用程序级任务返回钩子接收正在返回的任务的 OS_TCB 地址。

## A-2-7 OS_CPU_C.C - OSTaskStkInit()

此函数初始化正在创建的任务的堆栈帧。当 µC/OS-III 创建任务时，它会使其堆栈看起来就像刚刚发生了中断一样，并模拟将任务的上下文压入任务的堆栈。OSTaskStkInit() 由 OSTaskCreate() 调用。

清单 A-9 显示了 OSTaskStkInit() 的 RX600 代码。OSTaskStkInit() 不在临界区内被调用。

```c
CPU_STK *OSTaskStkInit (OS_TASK_PTR  p_task,
                         void        *p_arg,
                         CPU_STK     *p_stk_base,
                         CPU_STK     *p_stk_limit,
                         CPU_STK_SIZE stk_size,
                         OS_OPT      opt)
{
    CPU_STK *p_stk;


    (void)&p_stk_limit;                                 /* > prevent compiler warning                     */
    (void)&opt;                                         /* >                                            */

    p_stk =    &p_stk_base[stk_size];                   /* > Load stack pointer                         */
    --p_stk;                                           /* > PSW                                        */
    *--p_stk = (CPU_STK)p_task;                         /* > PC of task                                 */
    *--p_stk = 0x00000100u;                             /* > FPSW                                       */
    *--p_stk = 0x15151515u;                             /* > R15                                        */
    *--p_stk = 0x14141414u;                             /* > R14                                        */
    *--p_stk = 0x13131313u;                             /* > R13                                        */
    *--p_stk = 0x12121212u;                             /* > R12                                        */
    *--p_stk = 0x11111111u;                             /* > R11                                        */
    *--p_stk = 0x10101010u;                             /* > R10                                        */
    *--p_stk = 0x09090909u;                             /* > R9                                         */
    *--p_stk = 0x08080808u;                             /* > R8                                         */
    *--p_stk = 0x07070707u;                             /* > R7                                         */
    *--p_stk = 0x06060606u;                             /* > R6                                         */
    *--p_stk = 0x05050505u;                             /* > R5                                         */
    *--p_stk = 0x04040404u;                             /* > R4                                         */
    *--p_stk = 0x03030303u;                             /* > R3                                         */
    *--p_stk = 0x02020202u;                             /* > R2                                         */
    *--p_stk = (CPU_STK)p_arg;                          /* > pass p_arg in R1                           */
    *--p_stk = 0x00000000u;                             /* > ACC (mid, lower word)                      */
    *--p_stk = 0x12345678u;                             /* > ACC (high)                                 */

    return (p_stk);
}
```





LA-9(1) OSTaskStkInit() 由 OSTaskCreate() 调用，并传递五个参数：

任务的入口点（即任务的地址）。

指向任务启动时将传递给任务的参数的指针（即 p_arg）。

RAM 中堆栈存储区的基地址。通常，堆栈声明为 CPU_STK 数组，如下所示。

```
CPU_STK MyTaskStk[stk_size];
```

在此情况下，基地址即 &MyTaskStk[0]。

指示堆栈限制的地址。RX600 不提供硬件堆栈检查，因此忽略此参数。

堆栈的大小也会传递给 OSTaskStkInit()。

最后，OSTaskCreate() 的“opt”参数会传递给 OSTaskStkInit()，以防 OSTaskStkInit() 需要这些参数用于特殊选项。在 RX600 移植中未使用此参数。

LA-9(2) 这两个参数在 RX600 移植中未使用。此表示法用于避免编译器警告。编译器不应生成任何代码。

LA-9(3) 一个局部指针使用要初始化的栈顶地址进行初始化。该指针在堆栈区域之外初始化。这是有效的，因为“p_stk”在将第一个值放入堆栈之前会先递减。对于 RX600，堆栈从高内存向低内存增长，因此初始栈顶位于堆栈存储区域的最高地址。

LA-9(4) RX600 的程序状态字（PSW）寄存器已初始化。初始值允许所有中断。换句话说，当任务启动时，它允许 MCU 接受中断。

LA-9(5) 该寄存器对应程序计数器。该寄存器初始化为任务入口点的地址。

LA-9(6) RX600 的浮点状态字（FPSW）已初始化。

LA-9(7) 通用寄存器被放置在堆栈上。每个寄存器都被初始化，以便在内存转储中轻松识别它们，或在创建任务后立即使用 HEW 调试器检查其内容。

LA-9(8) R1 包含“p_arg”的地址，因为这是在 HEW 工具链的过程调用期间用于传递第一个参数的寄存器。

LA-9(9) 64 位累加器寄存器（ACC）已初始化。仅初始化并保留累加器寄存器的高 48 位，在上下文切换之间保持不变。

LA-9(10) OSTaskStkInit() 将新的栈顶指针返回给 OSTaskCreate()。该值保存在任务的 OS_TCB 的 .Stkptr 字段中。“p_stk”指向压入堆栈的最后一个元素（即 R1）。

正在创建的任务的堆栈帧如图 A-1 所示，在任务的堆栈上最多使用 20 个 32 位值，即 80 字节。因此建议将 OS_CFG.H 中的 OS_CFG_STK_SIZE_MIN 设置为至少 32（128 字节）。

| 寄存器 | 值 |
| :--- | :--- |
| ACC_hi | (0x12345678) |
| ACC_med | (0xABC) |
| R1 (p_arg) | |
| R2 | (0x20022022) |
| R3 | (0x30033033) |
| R4 | (0x40404040) |
| R5 | (0x50505050) |
| R6 | (0x60606060) |
| R7 | (0x70707070) |
| R8 | (0x80808080) |
| R9 | (0x90909090) |
| R10 | (0x10101010) |
| R11 | (0x11111111) |
| R12 | (0x12121212) |
| R13 | (0x13131313) |
| R14 | (0x14141414) |
| R15 | (0x15151515) |
| FPSW | (0x00000100) |
| PC (p_task) | |
| PSW | (0x00010000) |

p_stk

较低内存地址

通用寄存器

&p_stk_base[stk_size - 1u]

较高内存地址

图 A-1 正在创建的任务的堆栈帧。

## A-2-8 OS_CPU_C.C - OSTaskSwHook()

当 µC/OS-III 执行上下文切换时，会调用 OSTaskSwHook()。事实上，OSTaskSwHook() 在保存被挂起任务的上下文后立即调用。OSTaskSwHook() 在中断禁用状态下调用。

清单 A-10 显示了 OSTaskSwHook() 的代码。此函数相当复杂，包含大量条件编译。

```
void OSTaskSwHook (void)
{
#if OS_CFG_TASK_PROFILE_EN > 0u
    CPU_TS  ts;
#ifdef CPU_CFG_INT_DIS_MEAS_EN
    CPU_TS  int_dis_time;
#endif
#endif

#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppTaskSwHookPtr != (OS_APP_HOOK_VOID)0) {      (1)
        (*OS_AppTaskSwHookPtr)();                            (2)
    }
#endif

#if OS_CFG_TASK_PROFILE_EN > 0u
    ts = OS_TS_GET();                                        (3)
    if (OSTCBCurPtr->OSTCBBindRdyPtr) {
        OSTCBCurPtr->CyclesDelta  = ts - OSTCBCurPtr->CyclesStart;
        OSTCBCurPtr->CyclesTotal += (OS_CYCLES)OSTCBCurPtr->CyclesDelta;
    }
    OSTCBHighRdyPtr->CyclesStart  = ts;                      (4)
#endif

#ifdef CPU_CFG_INT_DIS_MEAS_EN
    int_dis_time = CPU_IntDisMeasMaxCurReset();              (5)
    if (OSTCBCurPtr->IntDisTimeMax < int_dis_time) {
        OSTCBCurPtr->IntDisTimeMax = int_dis_time;
    }
#endif

#if OS_CFG_SCHED_LOCK_TIME_MEAS_EN > 0u
    if (OSTCBCurPtr->SchedLockTimeMax < OSSchedLockTimeMaxCur) {
        OSTCBCurPtr->SchedLockTimeMax = OSSchedLockTimeMaxCur;
    }
    OSSchedLockTimeMaxCur = (CPU_TS)0;
#endif
}
```

清单 A-10 OS_CPU_C.C - OSTaskSwHook()

LA-10(1) 如果应用程序开发人员希望在发生上下文切换时调用自定义函数，则开发人员需要将 **OS_AppTaskSwHookPtr** 的值初始化为指向要调用的所需函数。µC/OS-III 在调用 **OSInit()** 时将 **OS_AppTaskSwHookPtr** 初始化为 NULL，因此应用程序代码必须仅在调用 **OSInit()** 后才设置此指针。

应用程序钩子函数 **必须不** 进行任何阻塞调用，并应尽可能快速地执行其功能。

**OSTaskSwHook()** 从关键区域内部调用。

应用程序钩子的示例位于 **OS_APP_HOOKS.C**。

LA-10(2) 应用程序级任务切换钩子不传递任何参数。但是，全局 µC/OS-III 变量 **OSTCBCurPtr** 和 **OSTCBHighRdyPtr** 将分别指向正在切换出的任务的 **OS_TCB** 和正在切换入的任务的 **OS_TCB**。

LA-10(3) 此代码以 **CPU_TS** 为单位测量每个任务的执行时间。这将由统计任务用于计算每个任务使用的相对 CPU 使用率（百分比）。

此代码通过验证 **OSTCBCurPtr** 是否不同于 **OSTCBHighRdyPtr** 来检查 **OSTaskSwHook()** 是否未从 **OSStartHighRdy()** 调用。

如果启用了任务分析（即，**OS_CFG_TASK_PROFILE_EN** 设置为 1），则获取当前时间戳。如果正在切换入新任务，则计算正在切换出的任务的执行周期。此值将累加到该任务的 **OS_TCB** 的 **.CyclesTotal** 字段（64 位值）中。

LA-10(4) OSTaskSwHook() 随后将读取的时间戳存储为正在切换入的新任务的下一个执行周期的开始时间。

每个任务的执行时间还包括任务执行期间发生的任何中断的执行时间。可以排除此时间，但这将增加 CPU 的开销。

LA-10(5) 如果 CPU_CFG_INT_DIS_MEAS_EN 设置为 1，µC/CPU 将按任务基础测量中断禁用时间。此代码块仅检测每个任务的最大中断禁用时间（以 CPU_TS 为单位），并将其存储在正在切换出的任务的 OS_TCB 的 .IntDisTimeMax 字段中。

LA-10(6) 如果 OS_CFG_SCHED_LOCK_TIME_MEAS_EN 设置为 1，µC/OS-III 将跟踪任务为关键区域锁定调度器的最大时间（以 CPU_TS 为单位）。此值保存在正在切换出的任务的 OS_TCB 的 .SchedLockTimeMax 字段中。

## A-2-9 OS_CPU_C.C - OSTimeTickHook()

OSTimeTickHook() 为移植开发人员提供了添加代码的机会，这些代码将由 OSTimeTick() 调用。OSTimeTickHook() 从时钟中断服务程序调用，不得进行任何阻塞调用（无论如何也不允许），并且必须尽可能快速地执行。

清单 A-11 显示了 OSTimeTickHook() 的 RX600 代码。

```
void OSTimeTickHook (void)
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppTimeTickHookPtr != (OS_APP_HOOK_VOID)0) {       (1)
        (*OS_AppTimeTickHookPtr)();                            (2)
    }
#endif
#if (CPU_CFG_TS_EN == DEF_ENABLED)
    CPU_TS_update();                                           (3)
#endif
}
```

清单 A-11 OS_CPU_C.C - OSTimeTickHook()





LA-11(1) 如果应用程序开发人员希望在发生时钟中断时调用自定义函数，则开发人员需要初始化 OS_AppTimeTickHookPtr 的值，使其指向要调用的所需函数。µC/OS-III 在调用 OSInit() 时将 OS_AppTimeTickHookPtr 初始化为 NULL，因此应用程序代码必须仅在调用 OSInit() 后设置此指针。

应用程序钩子函数不得进行任何阻塞调用，并应尽快执行其功能。

OSTimeTickHook() 通常在禁用中断的 ISR 中被调用。

应用程序钩子的示例可在 OS_APP_HOOKS.C 中找到。

LA-11(2) 应用程序级时钟滴答钩子不传递任何参数。

LA-11(3) CPU_TS_Update() 在 OSTimeTickHook() 中被调用，以便时间戳累积的更新速度快于用于时间戳的定时器的溢出速率。对于 RX600 尤其如此，因为它具有 16 位定时器。

## A-3 OS_CPU_A.SRC

OS_CPU_A.SRC 包含三个必须用汇编语言编写的函数的处理器特定代码：

```
OSStartHighRdy()
OSCtxSw()
OSIntCtxSw()
```

### A-3-1 OS_CPU_A.SRC - OSStartHighRdy()

OSStartHighRdy() 由 OSStart() 调用，以启动多任务处理过程。µC/OS-III 切换到就绪运行的最高优先级任务。

清单 A-12 显示了 OSStartHighRdy() 的 RX600 代码。

```
_OSStartHighRdy:
    MOV.L   #_OSTaskSwHook, R5    ; OSTaskSwHook();             (1)
    JSR     R5

    MOV.L   #_OSTCBHighRdyPtr, R5 ; SP = OSTCBHighRdyPtr->StkPtr; (2)
    MOV.L   [R5], R2
    MOV.L   [R2], SP

    OS_CTX_RESTORE                ; Restore CPU registers       (3)
    RTE                           ; Return from interrupt/exception (4)
```

清单 A-12 OS_CPU_A.SRC - OSStartHighRdy()

- LA-12(1) OSStartHighRdy() 首先调用任务切换钩子 OSTaskSwHook()。在此情况下，OSTCBCurPtr 和 OSTCBHighRdyPtr 指向同一个 OS_TCB，向 OSTaskSwHook() 指示它是由 OSStartHighRdy() 调用的。

- LA-12(2) OSStartHighRdy() 随后从要启动的最高优先级任务的 OS_TCB 加载 CPU 堆栈指针。

- LA-12(3) CPU 寄存器从新任务的堆栈中恢复。此操作由宏 OS_CTX_RESTORE 执行（参见 OS_CPU_A.INC）。任务的堆栈由 OSTaskStkInit() 初始化（参见 OS_CPU_C.C）。

- LA-12(4) 在 µC/OS-III 控制下首次运行的任务将在从异常返回后开始执行。PC 和 PSW 由该指令自动加载。

### A-3-2 OS_CPU_A.SRC – OSCtxSw()

OSCtxSw() 由 OSSched() 和 OS_Sched0() 调用，以执行从任务的上下文切换。OSCtxSw() 由宏 OS_TASK_SW() 调用，在 RX600 上该宏实现为软件中断。清单 A-13 包含 OSCtxSw() 的代码，但为简单起见以伪代码显示。

```
_OSCtxSw                          (1)
    Save the CPU registers;                    (2);
    OSTCBCurPtr->StkPtr = SP;                  (3);
    OSTaskSwHook();                            (4);
    OSTCBHighRdyPtr  = OSRdyListHighRdy;       (5);
    OSPrioCur        = OSPrioHighRdy;          (6);
    SP               = OSTCBHighRdyPtr->StkPtr; (7);
    Restore the CPU registers;                 (8);
    Return from interrupt/exception;           (9);
```

清单 A-13 OS_CPU_A.SRC – OSCtxSw()

- LA-13(1) 软件中断指令导致 PSW 和 PC 被保存到当前任务的堆栈上，并强制 MCU 向量到 OSCtxSw()。

- LA-13(2) OSCtxSw() 随后将其余 CPU 寄存器保存到当前任务的堆栈上。此操作由 OS_CTX_SAVE 宏执行（参见 OS_CPU_A.INC）。

- LA-13(3) 随后将新的栈顶保存到当前任务的 OS_TCB 中。这将允许任务在再次成为就绪运行的最高优先级任务时恢复。

- LA-13(4) OSCtxSw() 随后调用任务切换钩子（参见第 A-2-8 节“OS_CPU_C.C – OSTaskSwHook()”，第 842 页）。

- LA-13(5) 当前任务现在将是由 OSTCBHighRdyPtr 指向的最高优先级任务。

- LA-13(6) 新优先级被复制到当前优先级。

- LA-13(7) OSCtxSw() 随后将堆栈指针加载为新的栈顶，该栈顶位于新最高优先级任务的 OS_TCB 中。

- LA-13(8) 新任务的 CPU 寄存器由 OS_CTX_RESTORE 宏恢复到 CPU 中。

- LA-13(9) 新任务通过执行从异常返回来恢复。

### A-3-3 OS_CPU_A.SRC – OSIntCtxSw()

OSIntCtxSw() 由 OSIntExit() 调用，以在最后一个嵌套 ISR 完成时执行上下文切换。OSIntCtxSw() 由 OSIntExit() 直接调用。清单 A-14 显示 OSIntCtxSw() 的代码，也为简单起见以伪代码显示。

```
_OSIntCtxSw
OSIntCtxSwHook(); (1)
OSTCBCurPtr = OSTCBHighRdyPtr; (2)
OSPrioCur = OSPrioHighRdy; (3)
SP = OSTCBHighRdyPtr->StkPtr; (4)
Restore the CPU registers; (5)
Return from interrupt/exception; (6)
```

清单 A-14 OS_CPU_A.SRC – OSIntCtxSw()

- LA-14(1) OSIntCtxSw() 首先调用任务切换钩子（参见第 A-2-8 节，第 842 页）。OSIntCtxSw() 不需要保存被中断任务的 CPU 寄存器，因为假设它们已由 ISR 入口代码保存。

- LA-14(2) 当前任务现在将是由 OSTCBHighRdyPtr 指向的最高优先级任务。

- LA-14(3) 新优先级被复制到当前优先级。

- LA-14(4) OSIntCtxSw() 随后将堆栈指针加载为新的栈顶，该栈顶位于新最高优先级任务的 OS_TCB 中。

- LA-14(5) 新任务的 CPU 寄存器由 OS_CTX_RESTORE 宏恢复到 CPU 中。

- LA-14(6) 新任务通过执行从异常返回来恢复。

## A-4 OS_CPU_A.INC

OS_CPU_A.INC 包含四个汇编语言宏的定义：OS_CTX_SAVE、OS_CTX_RESTORE、OS_ISR_ENTER 和 OS_ISR_EXIT。应用程序 ISR 代码文件（通常用汇编语言编写）应包含 OS_CPU_A.INC：

```
.INCLUDE "os_cpu_a.inc"
```

清单 A-15 OS_CPU_A.INC - 包含指令

- LA-15(1) 此包含指令必须存在于定义 ISR 处理程序的应用程序汇编文件中。还必须将此文件的位置添加到编译器的包含文件目录列表中。

### A-4-1 OS_CPU_A.INC – OS_CTX_SAVE

OS_CTX_SAVE 宏将 CPU 寄存器保存到堆栈中。它保存浮点状态字 (FPSW)、累加器寄存器和通用寄存器 R1-R15。

清单 A-16 显示了适用于 Renesas RX 和 GNU RX 汇编器的 OS_CTX_SAVE 的 RX600 代码。

### Renesas RX Assembler

```
OS_CTX_SAVE .MACRO ; Renesas RX Assembler
PUSH FPSW
MVFCI R1-R15
MVTACHI R1
MVTACHI R2
PUSHC R1-R2
.ENDM
```

### GNU RX Assembler

```
.macro OS_CTX_SAVE ; GNU RX Assembler
PUSH FPSW
MVFCI R1-R15
MVTACHI R1
MVTACHI R2
PUSHC R1-R2
.endm
```

### A-4-2 OS_CPU_A.INC – OS_CTX_RESTORE

OS_CTX_RESTORE 宏用于从堆栈恢复 CPU 寄存器。它恢复浮点状态字 (FPSW)、累加器寄存器和通用寄存器 R1-R15。

清单 A-17 显示了适用于 Renesas RX 和 GNU RX 汇编器的 OS_CTX_RESTORE 的 RX600 代码。

### Renesas RX Assembler

```
OS_CTX_RESTORE .MACRO ; Renesas RX Assembler
    POPM R1-R2
    SHLL #16, R2
    MVTACLO R2
    MVTACHI R1
    POPM R1-R15
    POPC FPSW
.ENDM
```

### GNU RX Assembler

```
.macro OS_CTX_RESTORE ; GNU RX Assembler
    POPM R1-R2
    SHLL #16, R2
    MVTACLO R1
    MVTACHI R1
    POPM R1-R15
    POPC FPSW
.endm
```

清单 A-17 OS_CPU_A.INC – OS_CTX_RESTORE 宏

### A-4-3 OS_CPU_A.INC – OS_ISR_ENTER

OS_ISR_ENTER 宏用于执行内核感知中断服务例程的序言。它将 CPU 寄存器保存到堆栈中，向 µC/OS-III 通知 ISR，并且如果是中断嵌套的第一级，则保存被中断任务的堆栈指针。

清单 A-18 显示了适用于 Renesas RX 和 GNU RX 汇编器的 OS_ISR_ENTER 的 RX600 代码。

### Renesas RX Assembler

```
OS_ISR_ENTER .MACRO ; Renesas RX Assembler
    OS_CTX_SAVE ; Save processor registers on the stack (1)
    MOV.L #_OSIntNestingCtr, R5 ; Notify µC/OS-III about ISR (2)
    MOV.B [R5], R3
    ADD #1, R3
    MOV.B R3, [R5]
    MOV.B R3, R5
    CMP #1, R3 ; if (OSIntNestingCtr == 1) (3)
    BNE ?+
    MOV.L #_OSTCBCurPtr, R5
    MOV.L [R5], R3 ; Save current task's SP into its TCB
    MOV.L SP, [R3]
?:
.ENDM
```

### GNU RX Assembler

```
.macro OS_ISR_ENTER
    OS_CTX_SAVE ; Save processor registers on the stack (1)
    MOV.L #_OSIntNestingCtr, R5 ; Notify µC/OS-III about ISR (2)
    MOV.B [R5], R3
    ADD #1, R3
    MOV.B R3, [R5]
    MOV.B R3, R5
    CMP #1, R3 ; if (OSIntNestingCtr == 1) (3)
    BNE ?+
    MOV.L #_OSTCBCurPtr, R5
    MOV.L [R5], R3 ; Save current task's SP into its TCB
    MOV.L SP, [R3]
?:
.endm
```





- LA-18(1) ISR 需要将所有 CPU 寄存器保存到被中断任务的堆栈上。这是通过 `OS_CTX_SAVE` 宏完成的。

- LA-18(2) ISR 随后需要递增 `OSIntNestingCtr`。所有内核感知的 ISR 都必须递增 `OSIntNestingCtr`，以便 µC/OS-III 服务知道它们是从中断而非任务调用的。

- LA-18(3) 如果是第一层中断嵌套，ISR 将当前堆栈顶保存到被中断任务的 `OS_TCB` 中。

## A-4-4 OS_CPU_A.INC - OS_ISR_EXIT

`OS_ISR_EXIT` 宏用于执行内核感知中断服务程序的尾声。它通知 µC/OS-III 中断服务程序已结束，并从被中断任务的堆栈中恢复 CPU 寄存器。

清单 A-19 显示了适用于 Renesas RX 和 GNU RX 汇编器的 `OS_ISR_EXIT` 的 RX600 代码。

### Renesas RX 汇编器

```
OS_ISR_EXIT .MACRO ; Renesas RX Assembler
MOV.L #_OSIntExit, R5 ; Notify uC/OS-III about end of ISR (1)
JSR R5
OS_CTX_RESTORE ; Restore processor registers from stack (2)
RTE (3)
.ENDM
```

### GNU RX 汇编器

```
.macro OS_ISR_EXIT ; GNU RX Assembler
MOV.L #_OSIntExit, R5 ; Notify uC/OS-III about end of ISR (1)
JSR R5
OS_CTX_RESTORE ; Restore processor registers from stack (2)
RTE (3)
.endm
```

- LA-19(1) 每个 ISR 在恢复 CPU 寄存器之前都需要调用 OSIntExit()。这样，如果时钟中断或其他嵌套 ISR 使比被中断任务更重要的任务准备就绪，µC/OS-III 就可以切换到更高优先级的任务。

- LA-19(2) ISR 恢复所有被压入被中断任务堆栈的 CPU 寄存器。

- LA-19(3) 最后，ISR 执行从中断返回以恢复被中断的代码。

## A-5 BSP_TICK_C.C

µC/OS-III 移植需要一个周期性中断源来生成系统时钟滴答。这通常通过使用一个以 10 到 1000 Hz 的速率生成中断的定时器来实现。时钟滴答率越高，µC/OS-III 对应用程序施加的开销就越大。如果超时和时间延迟需要以 1/10 秒的分辨率，则时钟滴答率应设置为 10 Hz。如果需要更高的分辨率，则时钟滴答率必须更高。对于像 RX600 这样的快速处理器，采用更高的时钟滴答率是合理的。

### A-5-1 BSP_TICK_C.C – OS_CPU_TickInit()

对于 RX600 移植，使用 CMT0 来生成此中断并将时钟滴答率设置为 1000 Hz。如果控制循环需要以高速率周期性运行，建议使用 RX600 的其他定时器之一。换句话说，避免为此类应用程序使用时钟滴答率；它并非为此而设计。

清单 A-20 显示了 OS_CPU_TickInit() 的 RX600 代码。

```
void OS_CPU_TickInit (void)
{
    CPU_INT16U  cmcor;


    cmcor = BSP_CPU_PerClkFreq() / (32u * OSCfg_TickRateHz);                   (1)

    MSTP(CM0)      = 0;      /* Enable CM0 module.                             */
    CM0.CMSTR0.BIT.STR0 = 0; /* Stop timer channel 0.                         */
    CM0.CMCR.BIT.CKS = 1;    /* Set peripheral clock divider.                 */

    CM0.CMCOR      = cmcor - 1u; /* Set compare-match value.                  */
    CM0.CMCNT      = 0;      /* Clear counter register.                       */

    IR(CM0, CMI0)  = 0;      /* Clear any pending ISR.                        */
    IPR(CM0, )     = 3;      /* Set interrupt priority.                       */
    IEN(CM0, CMI0) = 1;      /* Enable interrupt source.                      */

    CM0.CMCR.BIT.CMIE = 1;   /* Enable interrupt.                             */

    CM0.CMSTR0.BIT.STR0 = 1; /* Start timer.                                  */
}
```

清单 A-20 OS_TICK_C.C - OS_CPU_TickInit()

- LA-20(1) CM0 被初始化为自动重载比较匹配源，并启用中断。本书附带的 YRDKRX62N 评估板上的外设时钟设置为 48 MHz，因为该频率对其他外设很方便。

## A-6 BSP_TICK_A.SRC

BSP_TICK_A.SRC 包含 ISR 处理程序 OSTickISR() 的代码。事实上，应用程序员应以 OSTickISR() 为模型来构建任何中断处理程序，如第 855 页的 A-6-1 节所述。

### A-6-1 BSP_TICK_A.SRC – OSTickISR()

时钟滴答 ISR 的完整代码如清单 A-21 所示。应用程序中的其他 ISR 可以将此代码作为模板参考。

```
_OSTickISR:
  OS_ISR_ENTER                 ; Save processor registers on the stack & ... (1)
                               ; ... Notify uC/OS-III about ISR

  MOV.L  #_OSTimeTick, R5      (2)
  JSR    R5

  OS_ISR_EXIT                  ; Notify uC/OS-III about end of ISR & ...
                               ; ... Restore processor registers from stack
```

清单 A-21 BSP_TICK_A.SRC – OSTickISR()

- LA-21(1) 处理程序需要将所有 CPU 寄存器保存到被中断任务的堆栈上，并通知 µC/OS-III 中断服务程序。这是通过 OS_ISR_ENTER 宏完成的。

- LA-21(2) OSTickISR() 随后调用 OSTimeTick()，这是 µC/OS-III 提供的用于处理系统时钟滴答的函数。时钟滴答处理实际上是在 µC/OS-III 时钟滴答任务 (OSTickTask()) 中执行的，OSTimeTick() 只是向该任务发送信号。

- LA-21(3) 处理程序必须通知 µC/OS-III 中断服务程序已结束。这样，如果时钟滴答或其他嵌套 ISR 使比被中断任务更重要的任务准备就绪，µC/OS-III 就可以切换到更高优先级的任务。如果执行流返回到被中断任务，则在从中断返回之前恢复所有 CPU 寄存器。

## A-7 内核感知中断与非内核感知中断

时钟滴答中断被称为内核感知中断，因为它会通知 µC/OS-III 任务需要处理时钟滴答。应用程序可能还有其他需要向任务发送信号以进行进一步处理的 ISR。这些 ISR 被称为内核感知 ISR，因为它们需要与 µC/OS-III 协同工作。OSTickISR() 是内核感知 ISR 的一个示例，因此，所有内核感知 ISR 都应以 OSTickISR() 为模型。

如果 ISR 不需要向任务发送信号或消息，则它被称为 *非内核感知* ISR。换句话说，响应中断所需完成的所有工作都在 ISR 本身中处理。

清单 A-22 显示了一个非内核感知 ISR 的示例。

```
MyNonKernelAwareISR:
    PUSHM   R7-R7?      ; save the registers on the stack       (1)

    MOV.L   #_MyNonKernelAwareISR_Handler, R5
    JSR     R5          ; MyNonKernelAwareISR_Handler();       (2)

    POPM    R7-R7?      ; restore registers from stack       (3)

    RTE                               (4)
```

### 清单 A-22 非内核感知 ISR

- LA-22(1) ISR 需要将所有 CPU 寄存器保存到被中断任务的堆栈上。问号表示 ISR 本身只需保存被修改的寄存器。

- LA-22(2) 随后，ISR 可以直接使用汇编语言处理中断设备，或调用 C 函数来处理中断设备。处理程序应根据中断设备的需要清除中断源。

- LA-22(3) ISR 恢复所有被压入被中断任务堆栈的 CPU 寄存器。这些寄存器必须与 ISR 开始时压入的寄存器相同，且顺序也相同。

- LA-22(4) 最后，ISR 执行从中断返回以恢复被中断的代码。

非内核感知中断通常用于 ISR 非常短以及高速率中断的情况。也就是说，用于发生频率极高且处理量很小的中断。

在 RX600 上，非内核感知中断必须分配高于中断屏蔽级别的优先级。例如，如果中断屏蔽（使用 set_ipl()）设置为 12（参见附录 B 中 CPU_H 的 CPU_CRITICAL_ENTER()），则内核感知中断必须分配到 1 到 12 级，非内核感知中断从 13 级及以上分配。此中断优先级分配如图 A-2 所示。

### RX62N 中断优先级级别

| 级别 |
|---|
| 级别 15 |
| 级别 14 |
| 级别 13 |
| 级别 12 |
| 级别 11 |
| 级别 10 |
| 级别 9 |
| 级别 8 |
| 级别 7 |
| 级别 6 |
| 级别 5 |
| 级别 4 |
| 级别 3 |
| 级别 2 |
| 级别 1 |
| 级别 0 |

图 A-2 内核感知与非内核感知中断优先级





# 附录 A

### µC/CPU 移植到 RX62N

µC/CPU 由封装常见 CPU 特定功能和 CPU 编译器特定数据类型的文件组成。本附录描述了 µC/CPU 与 µC/OS-III 相关的对 Renesas RX62N 的适配。此移植由 Micrium/Renesas 完成，这些文件大多数情况下不需要更改。此移植特定于 Renesas RX62N MCU。对于 Renesas RX610 系列，必须使用 µC/CPU RX610 移植。

在 µC/CPU 中，每个变量、函数、#define 常量或宏都以 CPU_ 前缀开头。这样可以更容易地将其标识为属于 µC/CPU 模块，当被其他模块或应用程序代码调用时。

µC/CPU 文件位于以下三个目录中：

```
\Micrium\Software\uC-CPU\CPU_CORE.C
\Micrium\Software\uC-CPU\CPU_CORE.H
\Micrium\Software\uC-CPU\CPU_DEF.H
\Micrium\Software\uC-CPU\Cfg\Template\CPU_CFG.H
\Micrium\Software\uC-CPU\RX62N\bsp\CPU.H
\Micrium\Software\uC-CPU\RX62N\GNU\RX\CPU.H
```

#### B-1 CPU_CORE.C

CPU_CORE.C 包含适用于所有 CPU 架构的通用 C 代码，此文件不得更改。具体而言，CPU_CORE.C 包含允许 µC/OS-III 和应用程序获取时间戳、测量 CPU_CRITICAL_ENTER() 和 CPU_CRITICAL_EXIT() 宏的 CPU 中断禁用时间的函数、一个模拟计数前导零指令的函数（因为 RX 没有内置该指令）以及其他一些函数。

应用程序代码在调用任何其他 µC/CPU 函数之前必须调用 CPU_Init()。此调用应放在 main() 中，在调用 µC/OS-III 的 OSInit() 之前。

#### B-2 CPU_CORE.H

CPU_CORE.H 包含 CPU_CORE.C 中提供的函数的函数原型，以及模块用于测量中断禁用时间的变量分配。此文件不得修改。

#### B-3 CPU_DEF.H

CPU_DEF.H 包含 µC/CPU 模块使用的各种 #define 常量。此文件不得修改。

#### B-4 CPU_CFG.H

CPU_CFG.H 包含用于为实际项目配置 µC/CPU 的模板。CPU_CFG.H 确定是否启用中断禁用时间的测量、CPU 是否在汇编语言中实现计数前导零指令，或是否将在 C 中模拟，以及更多内容。

文件 CPU_CFG.H 应复制到项目的应用程序目录并根据需要修改。换句话说，随发行版提供的原始 CPU_CFG.H 文件不应修改。

清单 B-1 显示了 Renesas RX62N 的推荐值。

```c
#define CPU_CFG_NAME_EN          DEF_ENABLED            (1)
#define CPU_CFG_NMI_SIZE         32u                    (2)
#define CPU_CFG_TS_32_EN         DEF_ENABLED            (3)
#define CPU_CFG_TS_64_EN         DEF_ENABLED
#define CPU_CFG_TS_WORD_SIZE     CPU_WORD_SIZE_32       (4)
#if DEF_ENABLED
#define CPU_CFG_INT_DIS_MEAS_EN
#endif
#define CPU_CFG_INT_DIS_MEAS_OVRHD_NBR   1u             (6)
#if 0
#define CPU_CFG_LEAD_ZEROS_ASM_PRESENT
#endif
```

清单 B-1 CPU_CFG.H 推荐值

B-1(1) 可以通过调用 `CPU_NameSet()` 为 CPU 分配 ASCII 名称。这可能对调试有用。建议使用以下名称："Renesas RX62N"。以下是 `CPU_NameSet()` 函数的使用示例。

```
CPU_ERR err;

void main (void)
{
    ;
    CPU_Init();
    CPU_NameSet("Renesas RX62N", &err);
    ;
}
```

B-1(2) CPU 名称应限制为 31 个字符加一个 NUL，除非此值被更改。

B-1(3) 这些 #define 启用用于测量时间戳的代码。应用程序可以通过调用 `CPU_TS_Get32()` 获取 32 位时间戳，并通过调用 `CPU_TS_Get64()` 获取 64 位时间戳。任一函数的调用频率必须高于用于进行时间戳测量的定时器的溢出速率。在 RX62N 上，使用以 48 MHz / 32（即 1.5 MHz）运行的 16 位定时器，因此，如果使用其中任何函数，则必须至少每 43.69 毫秒调用一次。为确保发生这种情况，在 `OSTimeTickHook()` 中添加了对 `CPU_TS_Update()` 的调用，该函数每一毫秒调用一次。`CPU_TS_Update()` 内部同时调用 `CPU_TS_Get32()` 和 `CPU_TS_Get64()`。

B-1(4) 此 #define 确定 CPU 时间戳定时器字的大小。如果 CPU 时间戳定时器的大小不是 8 位八位组的二进制倍数（例如，20 位甚至 24 位），则应配置下一个较低的二进制倍数八位组字大小（例如，16 位）。但是，CPU 时间戳定时器支持的最小字大小为 8 位。

B-1(5) 此 #define 确定是否测量中断禁用时间。这是开发期间的一个有用功能，但在部署系统时应关闭，因为测量中断禁用时间会增加测量伪影。

B-1(6) 此 #define 确定在确定测量中断禁用时间所涉及的开销时将执行多少次迭代。对于 Renesas RX62N，推荐值为 1。

B-1(7) Renesas RX62N 指令集不包含计数前导零（CLZ）指令，因此此功能由函数 CPU_CntLeadZeros() 在 C 中模拟（参见 CPU_CORE.C）。

#### B-5 µC/CPU FUNCTIONS IN BSP.C

µC/CPU 需要两个特定于板级支持包（BSP）的函数：

```
CPU_TS_TmrInit()
CPU_TS_TmrRd()
```

这些函数通常在评估板或目标板的 BSP.C 中实现。

Renesas RX62N 处理器仅包含 16 位和 8 位定时器。由于不支持 32 位定时器，µC/CPU 函数用于在软件中扩展精度。如果应用程序代码使用 µC/CPU 函数 CPU_TS_Get32() 或 CPU_TS_Get64()，则必须以高于定时器溢出速率的频率调用这些函数。换句话说，如果定时器以 1.5 MHz 递增，则必须在 43.69 毫秒内调用 CPU_TS_Get32() 或 CPU_TS_Get64()。如第 B-4 节（第 860 页）中所述，OSTimeTickHook() 每一毫秒调用 CPU_TS_Update()，以避免应用程序代码维护此更新。

##### B-5-1 µC/CPU FUNCTIONS IN BSP.C, CPU_TS_TmrInit()

对于 RX62N，CMT1 用于时间戳目的，而 RX62N 更强大且更灵活的定时器保留给用户应用程序。清单 B-2 显示如何初始化 CMT1。

```
#if (CPU_CFG_TS_TMR_EN == DEF_ENABLED)
void  CPU_TS_TmrInit (void)
{
    CPU_INT08U  nka;
    CPU_INT16U  n;
    CPU_INT32U  freq;


    MSTP(CMT1)       = 0;    /* enable the timer in the module stop register      */ /* (1) */
    CMT.CMSTR0.BIT.STR1 = 0;   /* stop timer                                        */ /* */
    cks              = 1;    /* set clock                                         */ /* */
    CMT1.CMCR.BIT.CKS  = cks;  /*   0  sets divider by 8                            */ /* */
    /*   1  sets divider by 8                            */ /* */
    /*   2  sets divider by 32                           */ /* */
    /*   3  sets divider by 128                          */ /* */
    /*   3  sets divider by 512                          */ /* */

    CMT1.CMCOR       = 0xFFFF; /* compare match not used                            */ /* */
    CMT1.CMCNT       = 0;      /* clear counter register                            */ /* */
    CMT1.CMCR.BIT.CMIE = 0;    /* disable compare match interrupt                   */ /* */
    CMT.CMSTR0.BIT.STR1 = 1;   /* start timer                                       */ /* */

    n   = 3 + ((cks & 3) << 1);   /* Set the count rate of the timestamp timer         */ /* */
    freq = BSP_CPU_ClkFreq() >> n;

    CPU_TS_TmrFreqSet(freq);
}
#endif
```

清单 B-2 BSP.C, CPU_TS_TmrInit()

B-2(1) CMT1 初始化为不引起任何中断的自由运行计数器。随本书提供的 YRDKRX62N 评估板上的外设时钟设置为 48 MHz，因为该频率对其他外设很方便。使用 32 的分频系数，CMT1 将以 1.5 MHz 的速率递增，因此每 43.69 毫秒溢出一次。为了进行准确的时间戳测量，CMT1 需要以高于此溢出速率的频率读取。





## B-5-2 BSP.C 中的 µC/CPU 函数，CPU_TS_TmrRd()

用于时间戳的 RX62N 定时器的当前值通过调用 CPU_TS_TmrRd() 读取。CMT1 是一个“递增计数器”，这是 CPU_TS_TmrRd() 的要求。该函数通过使用 CMT1 按清单 B-3 所示实现。

```
#if (CPU_CFG_TS_TMR_EN == DEF_ENABLED)
CPU_TS_TMR  CPU_TS_TmrRd (void)
{
    CPU_TS_TMR    ta_tmr_cnts;


    ta_tmr_cnts = (CPU_TS_TMR)CMT1.CMCNT;
    return (ta_tmr_cnts);
}
#endif
```

## B-6 CPU.H

CPU.H 包含处理器和实现特定的 #define 常量、宏和 typedef。

### B-6-1 CPU.H – #DEFINES

CPU.H 声明了许多处理器特定的 #define 常量和宏。与 µC/OS-III 最相关的内容按清单 B-4 所示。

```
#define  CPU_CFG_STK_GROWTH       CPU_STK_GROWTH_HI_TO_LO       (1)
#define  CPU_SR_ALLOC()           CPU_SR   cpu_sr = (CPU_SR)0   (2)
#define  CPU_CRITICAL_ENTER()     do { cpu_sr = get_irq(); \
                                         set_irq(12);             } while (0)   (3)
#define  CPU_CRITICAL_EXIT()      do { set_irq(cpu_sr);         } while (0)   (4)
```

- LB-4(1) 此 #define 指定 RX62N 堆栈从高内存地址向低内存地址增长。

- LB-4(2) 该宏用于在需要通过禁用中断来保护临界区的函数中分配局部变量。µC/OS-III 使用 `CPU_SR_ALLOC()`，如下所示：

```
void SomeFunction (void)
{
    CPU_SR_ALLOC();

    :
    CPU_CRITICAL_ENTER();
    /* Code protected by critical section */
    CPU_CRITICAL_EXIT();
    :
}
```

如果只声明一个变量，该宏可能看起来不是必需的，但 CPU.H 中的实际代码实际上稍微复杂一些，因此该宏向用户隐藏了这种复杂性。

- LB-4(3) µC/OS-III 调用 `CPU_CRITICAL_ENTER()` 以禁用中断。该宏调用 `get_irq()` 从 RX62N 的处理器状态字 (PSW) 中获取当前中断优先级值，然后通过调用 `set_irq(12)` 禁用所有中断。`get_irq()` 和 `set_irq()` 是由 Renesas 提供的函数，以避免使用汇编语言实现这些功能。CPU.H 中的实际代码比这里显示的稍微复杂一些，但这展示了正在发生的事情的整体逻辑。

- LB-4(4) `CPU_CRITICAL_EXIT()` 调用函数 `set_irq()` 以恢复先前保存的中断优先级。最初保存中断优先级的原因是，在调用 `CPU_CRITICAL_ENTER()` 之前中断可能已经被禁用，因此可防止在退出临界区时意外启用中断。如果在调用 `CPU_CRITICAL_ENTER()` 之前中断已启用，则 `CPU_CRITICAL_EXIT()` 将重新启用它们。

### B-6-2 CPU.H – 数据类型

Micrium 不使用标准 C 数据类型。相反，声明的数据类型既高度可移植又直观。此外，所有数据类型始终以大写声明，这符合 Micrium 的编码标准。

清单 B-5 显示了 Micrium 使用的特定于 RX62N 的数据类型。

```
typedef void CPU_VOID;
typedef char CPU_CHAR; /* 8-bit character */ (1)
typedef unsigned char CPU_BOOLEAN; /* 8-bit boolean or logical */ (2)
typedef unsigned char CPU_INT08U; /* 8-bit unsigned integer */ (3)
typedef signed char CPU_INT08S; /* 8-bit signed integer */
typedef unsigned short CPU_INT16U; /* 16-bit unsigned integer */
typedef signed short CPU_INT16S; /* 16-bit signed integer */
typedef unsigned long CPU_INT32U; /* 32-bit unsigned integer */
typedef signed long CPU_INT32S; /* 32-bit signed integer */
typedef unsigned long long CPU_INT64U; /* 64-bit unsigned integer */ (4)
typedef signed long long CPU_INT64S; /* 64-bit signed integer */
typedef float CPU_FP32; /* 32-bit floating point */ (5)
typedef double CPU_FP64; /* 64-bit floating point */
typedef volatile CPU_INT08U CPU_REG08; /* 8-bit register */
typedef volatile CPU_INT16U CPU_REG16; /* 16-bit register */
typedef volatile CPU_INT32U CPU_REG32; /* 32-bit register */
typedef volatile CPU_INT64U CPU_REG64; /* 64-bit register */
typedef void (*CPU_FNCT_VOID)(void);
typedef void (*CPU_FNCT_PTR)(void *p_obj);
```

- LB-5(1) 假设 RX62N 上的字符为 8 位量。

- LB-5(2) 声明布尔变量通常很方便。但是，尽管布尔值表示 1 或 0，但仍使用整个字节。这样做是因为 ANSI C 不定义单个位变量。

- LB-5(3) 有符号和无符号整数数据类型为 8、16 和 32 位量声明。

- LB-5(4) µC/OS-III 要求编译器定义 64 位数据类型。这些类型在按任务计算 CPU 使用率时使用。在 OS_TYPE.H 中声明 OS_CYCLES 时使用 64 位数据类型。

- LB-5(5) Micrium 的大多数软件组件不使用浮点值。但是，应用程序员很可能会使用浮点功能。

```
#define CPU_CFG_ADDR_SIZE CPU_WORD_SIZE_32 (6)
#define CPU_CFG_DATA_SIZE CPU_WORD_SIZE_32
#if (CPU_CFG_ADDR_SIZE == CPU_WORD_SIZE_32)
typedef CPU_INT32U CPU_ADDR;
#elif (CPU_CFG_ADDR_SIZE == CPU_WORD_SIZE_16)
typedef CPU_INT16U CPU_ADDR;
#else
#error CPU_INT32U CPU_ADDR;
#endif
typedef CPU_INT08U CPU_DATA;
#if (CPU_CFG_DATA_SIZE == CPU_WORD_SIZE_32)
typedef CPU_INT32U CPU_DATA;
#elif (CPU_CFG_DATA_SIZE == CPU_WORD_SIZE_16)
typedef CPU_INT16U CPU_DATA;
#else
#error CPU_INT32U CPU_DATA;
#endif
typedef CPU_DATA CPU_ALIGN;
typedef CPU_ADDR CPU_STK_SIZE_T; (7)
typedef CPU_INT32U CPU_STK;
typedef CPU_ADDR CPU_STK_SIZE;
typedef CPU_INT08U CPU_SR; (8)
```

清单 B-6 CPU.H，数据类型（续）

- LB-6(6) 声明了杂项类型。

- LB-6(7) CPU_STK 声明 CPU 堆栈项的宽度，在 RX62N 上这些项为 32 位宽。µC/OS-III 堆栈必须使用 CPU_STK 声明。CPU_STK_SIZE 是一种用于表示堆栈大小（以 CPU_STK 元素为单位）的数据类型。

- LB-6(8) µC/CPU 提供通过禁用中断来保护临界区的代码。这由 CPU_CRITICAL_ENTER() 和 CPU_CRITICAL_EXIT() 实现，如前所示。当调用 CPU_CRITICAL_ENTER() 时，当前中断优先级保存在局部变量中，以便在调用 CPU_CRITICAL_EXIT() 时可以恢复。保存的中断优先级的局部变量声明为 CPU_SR。

µC/Probe 是一款获奖的基于 Microsoft Windows™ 的应用程序，允许用户在运行时显示或更改连接嵌入式目标上几乎任何变量或内存位置的值。用户只需将 µC/Probe 的图形环境填充为仪表、数字指示器、表格、图表、虚拟 LED、条形图、滑块、开关、推按钮和其他组件，并将每个组件关联到变量或内存位置。

使用 µC/Probe，无需对目标代码进行插装即可在运行时显示或更改值。事实上，无需添加 printf() 语句、诸如发光二极管 (LED)、液晶显示器 (LCD) 之类的硬件，或使用任何其他手段来在运行时获取对嵌入式目标内部的可见性。

Micrium 提供两个版本的 µC/Probe（参见第 704 页的第 3-3 节“下载 µC/Probe”）。

µC/OS-III 许可证持有者可获得一份 µC/Probe 完整版的免费许可证。此完整版支持 RS-232C、TCP/IP、USB、J-Link 和其他接口，并允许显示或更改无限数量的变量。试用版仅允许显示或更改最多八个应用程序变量。但是，它允许监控任何 µC/OS-III 变量，因为 µC/Probe 了解 µC/OS-III。

本书提供的示例假设已下载并安装了这两个版本中的一个 µC/Probe 到 PC 上。

本附录简要介绍了 µC/Probe。

图 C-1 显示了一个典型开发环境的框图，其中添加了与本书提供的 RX62N 配合使用的 µC/Probe。





![](img/ef2060a572efd7e3a5e73acf821080ba_871_0.png)

FC-1(1) 这是正在开发的应用程序代码。假设使用随本书提供的µC/OS-III。但是，µC/Probe不需要RTOS，可以在有或没有RTOS的情况下工作。

FC-1(2) 随本书提供的示例假设使用Renesas高性能嵌入式工作台(HEW)或IAR Systems针对RX的嵌入式工作台(EWRX)，但µC/Probe可与任何工具链一起使用，只要链接器/定位器能够生成.ELF或.IEEE695输出文件。

FC-1(3) 随本书提供的YRDKRX62N评估板包含板载J-Link调试器。J-Link允许调试器将Flash代码下载到板载RX62N微控制器单元(MCU)。J-Link还允许调试应用程序代码。

FC-1(4) µC/Probe读取链接器/定位器生成的完全相同的.ELF或.IEEE695输出文件。从该文件中，µC/Probe能够提取应用程序代码中所有全局变量的名称、数据类型和地址。这些信息允许µC/Probe使用可用的显示对象（仪表、计量表、虚拟LED、条形图、数字指示器、图表等）显示变量的任何值。

FC-1(5) µC/Probe可以使用板载J-Link、RS-232C或以太网（使用TCP/IP）接口与YRDKRX62N板进行接口连接（参见第874页的C-3节“配置µC/Probe接口”）。

# C-1 µC/Probe是基于Windows™的应用程序

如前所述，µC/Probe是一个基于Microsoft Windows的应用程序。打开µC/Probe时，默认加载空工作区，如图C-2所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_872_0.png)

FC-2(1) µC/Probe的主要焦点是数据屏幕。这是拖放对象的位置。µC/Probe拥有大量可视对象，例如仪表、计量表、图表、虚拟LED、滑块、开关等，用于在运行时显示或更改目标变量的值。µC/Probe允许定义任意数量的数据屏幕，每个数据屏幕都可以分配一个名称。每个数据屏幕通过使用数据屏幕区域顶部的选项卡来选择。

FC-2(2) 创建数据屏幕时，它们的名称也会出现在工作区域中。工作区定义了µC/Probe项目的结构。数据屏幕可以从其他项目导入，也可以导出。

FC-2(3) 符号浏览器包含µC/Probe可以在目标中显示或更改的所有变量列表。变量按编译模块（即源文件）按字母顺序组织。可以展开这些组以查看该模块中定义的所有变量。可以使用搜索框搜索符号。

FC-2(4) 对象功能区是查找对象（仪表、计量表、数字指示器、滑块、图表等）以拖放到数据屏幕上的位置。

FC-2(5) 相似对象被分组在一起。每个组通过单击相应的选项卡来选择。将任何对象拖放到可用数据屏幕之一，并将变量关联到实例化对象。某些对象甚至允许关联多个变量。

FC-2(6) µC/Probe支持两种模式：运行和停止。停止模式用于更改或编辑数据屏幕。运行模式用于在运行时显示或更改目标变量的当前值。

图C-3显示了一组计量表对象，图C-4显示了一组电平对象。

![](img/ef2060a572efd7e3a5e73acf821080ba_873_0.png)

图C-3 µC/Probe计量表对象

![](img/ef2060a572efd7e3a5e73acf821080ba_873_1.png)

图C-4 µC/Probe电平对象

图C-5显示了一组滑块对象，可用于修改目标变量。

![](img/ef2060a572efd7e3a5e73acf821080ba_873_2.png)

图C-5 µC/Probe滑块对象

## C-2 将变量分配给对象

如图C-6所示，将变量分配给对象非常简单。假设代码已下载到目标并且目标正在运行。

![](img/ef2060a572efd7e3a5e73acf821080ba_874_0.png)

图C-6 将变量分配给对象

- FC-6(1) 首先，选择允许最佳可视化变量的对象（计量表、温度计、LED等）。
- FC-6(2) 然后，将对象拖放到数据屏幕上。
- FC-6(3) 现在，在符号浏览器中查找变量。只需键入变量的前几个字母，µC/Probe就会缩小搜索范围。单击变量名称左侧的小方框。
- FC-6(4) 要查看变量的值，只需单击左上角的“运行/停止”按钮。

如果已购买“完整版”，则工作区可以拥有的对象数量和数据屏幕数量没有限制。但是，µC/Probe的试用版只允许总共拥有八个应用程序变量，但可以显示任何µC/OS-III变量。

## C-3 配置µC/Probe接口

如前所述，µC/Probe允许使用多种不同的通信接口（例如J-Link、RS-232C、TCP/IP（以太网）、USB等）与目标进行接口连接。随本书提供的示例代码允许使用J-Link、RS-232C或TCP/IP进行接口连接。

使用RS-232C时，必须添加目标驻留代码。但是，此代码由Micrium提供并包含在随本书提供的示例中。使用RS-232C时，只有在目标运行时，µC/Probe才能显示或更改目标数据。µC/Probe还需要知道计算机上哪个COM端口连接到YRDKRX62N，以及波特率。这在µC/Probe“选项”中配置，如图C-7所示。示例项目假设波特率为38,400。但是，µC/Probe支持其他波特率。所选波特率必须与目标配置的波特率匹配。

![](img/ef2060a572efd7e3a5e73acf821080ba_875_0.png)

图C-7 RS-232C配置

如果µC/Probe通过YRDKRX62N板上的以太网端口进行通信，也需要目标驻留代码。事实上，Micrium的µC/TCP-IP以可链接库格式提供，允许使用TCP/IP通信体验µC/Probe。YRDKRX62N的IP地址显示在YRDKRX62N的图形LCD显示屏上，必须与默认端口号9930一起配置到µC/Probe中。这在µC/Probe“选项”中配置，如图C-8所示。类似于RS-232C，只有在目标运行时才能显示和更改数据。但是，以太网接口为µC/Probe提供了最佳的吞吐量和数据更新率。

![](img/ef2060a572efd7e3a5e73acf821080ba_876_0.png)

图C-8 TCP/IP配置

使用J-Link与µC/Probe进行接口连接时，不需要目标驻留代码。内置于YRDKRX62N的J-Link使用RX的调试DMA功能，因此可以在没有CPU干预的情况下访问目标内存。要使用此接口，需要在通信设置中选择J-Link选项，并在J-Link“通信”类别中，*必须*选择JTAG选项才能与YRDKRX62N通信，如图C-9所示。使用J-Link接口，无论目标是停止还是运行，都可以显示和更改数据。

![](img/ef2060a572efd7e3a5e73acf821080ba_877_0.png)

图C-9 J-Link配置

# 附录D

### YRDKRX62N原理图

本附录包含Renesas YRDKRX62N演示板的原理图，该板可单独购买用于与本书配合使用。YRDKRX62N如图D-1所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_878_0.png)

图D-1 YRDKRX62N

![](img/ef2060a572efd7e3a5e73acf821080ba_879_0.png)

| 修订版 | 描述 | 日期 | 批准 |
|---|---|---|---|
| A | 初始发布 | | |
| | | | |

### 以太网PHY - LSI

标题：以太网PHY - LSI
尺寸： 
日期： 
绘制： 
检查： 
文件： 
比例： 
页： 

![](img/ef2060a572efd7e3a5e73acf821080ba_880_0.png)




## 3.3V LDO 电源 1.5A 最大

## 上电复位引脚

## 电源 LED

## 串行端口连接器 (CON)

## RCM 收发器

## 应用读取器

## 接收 WiFi

| RENESAS | |
| --- | --- |
| 标题 | |
| 文档编号 | |
| 尺寸 | |
| 修订版 | |
| 日期 | |
| 工作表 | |

## YRDKRX62N 原理图

## USB 电路

- USB 功能描述
- 件号: 1 / 部件名称: USB 功能
- 件号: 2 / 部件名称: USB 功能
- 件号: 3 / 部件名称: USB 功能
- 件号: 4 / 部件名称: USB 功能
- 件号: 5 / 部件名称: USB 功能
- 件号: 6 / 部件名称: USB 功能

对于 USB 功能 - 如果未使用，这些信号必须保持悬空。

对于 USB 主机 - 如果未使用，这些信号必须保持悬空。

对于 USB OTG - 这些信号将在主机模式下使用，软件应根据 USB 功能相应连接。

| RENESAS | |
| --- | --- |
| YRDKRX62N | |
| 工作表 | |
| 日期 | |
| 修订版 | |
| D | |

| 字段 | 值 |
| --- | --- |
| 标题 | RX68N 扩展连接器 |
| 修订版 | |
| 日期 | |
| 绘制 | |
| 审核 | |
| 批准 | |

## RX68N 扩展连接器

![](img/ef2060a572efd7e3a5e73acf821080ba_883_0.png)

## 瑞萨电子

## 顶视图

## 字符 LCD 显示器

## 图形 LCD 显示器

![](img/ef2060a572efd7e3a5e73acf821080ba_883_1.png)

## 用户推按钮

## 国家半导体

## 音频放大器

## 瑞萨电子

## 麦克风和电路

| 修订版 | 描述 | 日期 | 批准 |
| --- | --- | --- | --- |
| ... | ... | ... | ... |

![](img/ef2060a572efd7e3a5e73acf821080ba_884_0.png)

![](img/ef2060a572efd7e3a5e73acf821080ba_885_0.png)

![](img/ef2060a572efd7e3a5e73acf821080ba_885_1.png)

![](img/ef2060a572efd7e3a5e73acf821080ba_885_2.png)

![](img/ef2060a572efd7e3a5e73acf821080ba_885_3.png)

![](img/ef2060a572efd7e3a5e73acf821080ba_885_4.png)

![](img/ef2060a572efd7e3a5e73acf821080ba_885_5.png)

![](img/ef2060a572efd7e3a5e73acf821080ba_885_6.png)

![](img/ef2060a572efd7e3a5e73acf821080ba_885_7.png)

## SEGGER J-Link Lite 调试器

## 爱普生

![](img/ef2060a572efd7e3a5e73acf821080ba_886_0.png)

| 字段 | 值 |
| --- | --- |
| 公司 | 瑞萨未来设计公司 |
| 修订版 | A |
| 日期 | 2011年12月2日 |

![](img/ef2060a572efd7e3a5e73acf821080ba_887_0.png)

# 附录 E

### 参考文献

瑞萨电子。RX 系列软件手册，文档 REJ09B0435-xxxx，www.renesas.com/rx.

瑞萨电子。RX62N 组 & RX621 组硬件手册，文档 R01UH0033EJ-xxxx，www.renesas.com/rx.

# 附录 F 许可

本书随附预编译为可链接目标形式的 μC/OS-III、一块评估板及工具（编译器/汇编器/链接器/调试器）。只要 μC/OS-III 仅与本书附带的评估板一起使用，您即可免费使用 μC/OS-III。换句话说，如果您打算在旨在盈利的商业项目中使用此代码，则需要购买许可。只要本书、评估板和工具仅用于教育目的，您无需支付除其之外的任何其他费用。

如果您打算在旨在盈利的商业产品中使用 μC/OS-III，则需要为 μC/OS-III 获取许可。您需要在决定将 μC/OS-III 用于您的设计时购买此许可，而不是在准备投产时。

如果您不确定是否需要为您的应用程序获取许可，请联系 Micrium 并与销售代表讨论您的用途。

### 联系 Micrium

Micrium
1290 Weston Road, Suite 306
Weston, FL 33326

+1 954 217 2036
+1 954 217 2037 (传真)

电子邮件：sales@micrium.com
网站：www.micrium.com

## F-1 瑞萨信号处理库 (SPL)

瑞萨信号处理库 (SPL) 是一组实现滤波器函数和信号处理原语的例程。SPL 已针对基于 RX600 内核的处理器的性能进行了优化。该库免费提供给基于瑞萨 RX600 系列 MCU 器件的用户使用。它以目标形式分发，用户需要同意点击式许可协议。SPL 实现了典型信号处理应用中一些最常用的功能，例如语音处理、数字滤波器和图像处理等。该库附带用户手册和示例工作区。

# 附录 G

### 物料清单

以下页面包含瑞萨演示套件 YRDKRX62N 的完整元件列表。

## G-1 物料清单

| 数量 | 描述 | 位置 | 制造商 | 制造商零件号 |
|---|---|---|---|---|
| 1 | RX6XN, LQFP100 | U1 | 瑞萨电子 | R5F56218BDFPU |
| 1 | HD7LV2631A, TTP-80BV-PBF | U3 | 德州仪器 | SN74LVC3G14DCUR |
| 1 | DP83640, LQFP48-SOT1352 | U4 | 国家半导体 | DP83640AVY/NOPB |
| 1 | LM1117-3.3, SOT223 | U6 | 国家半导体 | LM1117IMPX-3.3 |
| 1 | ADM3101E_OSOP16 | U7 | 模拟器件 | ADM3101EAROZ |
| 1 | RZ/A1H1S8 P-SOP8-3x9-4.9-1.27 | U8 | 瑞萨电子 | R2A25416SP |
| 1 | SN74LVC1T45DCK, SC70 | U10 | 德州仪器 | SN74LVC1T45DCK |
| 1 | MAX3352EUEE, TSSOP16 | U11 | 美信 | MAX3352EUEE+ |
| 1 | MC2025-2YM, SO8NB | U12 | 微芯 | MIC2025-2YM |
| 1 | NP0212A13ESF0CE, SO16WB | U13 | 纽美诺克斯 | NP0212A13ESF0CE |
| 1 | LM4888, SO8-SOT96-1 | U14 | 国家半导体 | LM4888MM/NOPB |
| 1 | SSM2167, MSOP10 | U15 | 模拟器件 | SSM2167-RMZ-REEL |
| 1 | ADMP401, LGA, CAV6 | U16 | 模拟器件 | ADMP401ACPZ-RL7 |
| 1 | ADT7420, LFCSP16 | U17 | 模拟器件 | ADT7420 |
| 1 | ADXL345, LGA14 | U18 | 模拟器件 | ADXL345BCCZ-RL |
| 1 | 塞格格 J-Link 调试器 | U19 | 塞格格 | |
| 1 | 74LCV16125GV,SO723-5 | U20 | NXP | 74LCV16125V,125 |
| 1 | LCD OKAYA 96X64 | LCDMODULE1 | 岡谷 | SEB9664WRF-004-102Q |
| 0 | LCD_Z_ACM09602C | (LCMODULE1) | AZ 显示器 | ACM09602C-RH-GBS |
| 1 | 12MHz, 50ppm, 18pf, FA-238V, 晶振 | X1 | 爱普生东京电子 | FA-238V 12.0000MB-C0 |
| 1 | 32.768 KHz, JTX140, 12.5pf, 晶振 | X2 | 爱普生东京电子 | FC-135 32.7680KA-A3 |
| 1 | 25MHz, 50ppm, 18pf, FA-238, 晶振 | X3 | 爱普生东京电子 | FA-238 25.0000MB-C |
| 1 | 18.432MHz, 50ppm, 18pf, FA-238, 晶振 | X4 | 爱普生东京电子 | FA-238 18.4320MB-C |
| 4 | BSS-100F 开关, 8MM, 160GF | SW1,SW2,SW3,SW4 | 欧姆龙 | BSS-100P |
| 2 | AGS-4104 | SW5,SW6 | CTS | 219-4MSTR |
| 1 | 扬声器 | LS1 | 星微电子 | NDT-03C |
| 9 | LED 智能LED 绿色, 0603 | LED1,LED3,LED4,LED5,LED6,LED8,LED9,LED12,LED13,LED16 | 欧司朗 | LG L29K-G2J1-24-Z |
| 7 | LED 智能LED, 红色, 0603 | LED2,LED6,LED7,LED10,LED11,LED14,LED15 | 欧司朗 | LS G2K-J1L2-12-Z-R18-Z |
| 1 | LED, 绿色, 1206 | D6 | 艾维博 | HSMS-C150 |
| 4 | SBP2030P1 | D1,D3,D4,D6 | 二极管公司 | SBP2030P1 |
| 1 | 短接器 | SH1-JP7 - 短接器 | 短接器 | |
| 55 | 0.1UF, X7R, 10%, 25V/0603 | C1-C7,C12,C13,C21,C22,C25,C35,C39,C40,C44-C46,C51,C53,C55,C56,C1-C6,C39,C75,C79,C80,C81,C87-C89,C95,C98,C104-C107 | 基美特 | C0603C104K4RACTU |
| 17 | 10UF, 10V, X7R, 10%/0805 | C8,C20,C24,C58,C37,C43,C47-C49,C52,C76,C79,C81,C96 | 村田 | GRM21BR71A106KE51L |
| 4 | 0.01uF, 50V, X7R, 10%, 0603 | C10,C14,C82,C106 | 松下 | ECJ-1VB1H103K |
| 2 | 12PF, 5%, 0603 | C15,C18 | 松下 | ECU-V1H120JCV |
| 6 | 0.01uF/1000V, 0603 | C38,C50,C64,C68,C111,C105 | 国巨 | 0603K3RX7R0BB102 |
| 5 | 1uF, 16V, 10%, X5R, 0603 | C56,C65,C70,C74,C75 | AVX | 0603YD105KAT2A |
| 1 | 220uF, 10V, 电解 | C57 | 松下 | ECE-V1KA221P |
| 2 | 22PF, 5%, 0603 | C59,C60 | 松下 | ECJ-1VC220J |
| 2 | 3900pF, 5%, 25V, 0603 | C66,C72 | TDK | C1608C0G1E392J |
| 2 | 100uF-10V_钽 D | C68,C71 | 松下 | ECS-T1AD107R |
| 7 | 33pF, 5V, 5%, 0603 | C88,C19,C20,C97,C98,C108,C109 | 村田 | GRM1885C1H330JA01D |
| 2 | 15pF, 50V, 5%, 0603 | C89,C90 | 村田 | GRM1885C1H150JA01D |
| 6 | BLM21PG300SN1, 0605 | L1,L2,L3,L4,L5,L6 | 村田 | BLM21PG300SN1 |
| 1 | 10K, 电位器, T352T | VR1 | 博恩斯 | 3352T-1-103LF |
| 7 | 22K, 5%, 0603 | R1,R2,R3,R4,R50,R1,R33 | 松下 | ERJ-3GEYJ223V |





| 数量 | 描述 | 位置 | 制造商 | 制造商零件号 |
|---|---|---|---|---|
| 10 | 1.5K, 5%, 0603 | R5,R11,R38,R39,R49,R78,R80,R84,R116,R120 | PANASONIC | ERJ-3GEYJ152V |
| 3 | 1M, 5%, 0603 | R77, R9,R35,R44 | PANASONIC | ERJ-3GEYJ105V |
| 1 | 560, 5%, 0603 | R8 | YAGEO | RC0603JR-07560RL |
| 6 | 5.1K, 5%, 0603 | R10,R19,R20,R21,R24,R53,R12,R55 | PANASONIC | ERJ-3GEYJ152V |
| 1 | 4.87K, 1%, 0603 | R13 | STACKPOLE | RMCF1/16T4871F |
| 4 | 49.9, 1%, 0603 | R14,R15,R16,R17 | PANASONIC | ERJ-3EKF49R9V |
| 4 | 510, 5%, 0603 | R22,R23,R25,R26 | PANASONIC | ERJ-3GEYJ511V |
| 4 | 4.7K, 5%, 0603 | R27,R28,R29,R98 | PANASONIC | ERJ-3GEYJ472V |
| 1 | 1K, 5%, 0603 | R32 | PANASONIC | ERJ-3GEYJ102V |
| 1 | 120, 5%, 0603 | R34 | PANASONIC | ERJ-3GEYJ121V |
| 18 | 10K, 5%, 0603 | R36,R41,R42,R48,R51,R52,R54,R56,R60,R61,R63,R65,R66,R67,R72,R73,R79 | PANASONIC | ERJ-3GEYJ103V |
| 5 | 20K, 5%, 0603 | R37,R57,R59,R62,R64 | PANASONIC | ERJ-3GEYJ203V |
| 2 | 24, 5%, 0603 | R39,R40 | DALE | CRCW060324R0JRT1 |
| 1 | 470, 5%, 0603 | R43 | PANASONIC | ERJ-3GEYJ471V |
| 2 | 15K, 5%, 0603 | R45,R46 | YAGEO | RC0603JR-0715KL |
| 0 | 221K, 1%, 0603 | (R47) | YAGEO | RC0603FR-07221KL |

| 数量 | 描述 | 位置 | 制造商 | 制造商零件号 |
|---|---|---|---|---|
| 1 | 2.0K, 1%, 0603 | R46 | PANASONIC | ERJ-3EKF2001V |
| 1 | 68.5, 1%, 1206 | R60 | STACKPOLE | RMC1/16S6855R |
| 0 | TBD, 0603 | (R69,R70) | | |
| 1 | 499K, 1%, 0603 | R71 | PANASONIC | ERJ-3EKF4993V |
| 1 | 100K, 5%, 0603 | R73 | PANASONIC | ERJ-3GEYJ104V |
| 14 | 47K, 5%, 0603 | R74,R76,R85,R96,R99,R106,R105,R113-R115,R117,R119 | PANASONIC | ERJ-3GEYJ473V |
| 1 | 18K, 5%, 0603 | R77 | YAGEO | RC0603JR-0718KL |
| 2 | 27, 5%, 0603 | R81,R82 | PANASONIC | ERJ-3GEYJ270V |
| 1 | 220, 5%, 0603 | R83 | PANASONIC | ERJ-3GEYJ221V |
| 5 | 100, 5%, 0603 | R86,R87,R88,R89,R90 | PANASONIC | ERJ-3GEYJ101V |
| 1 | 390, 5%, 0603 | R92 | PANASONIC | ERJ-3GEYJ391V |
| 2 | 0, 5%, 0603 | (R91,R18,R56) | VISHAY | CRCW06030000Z0EA |
| 6 | 340, 1%, 0603 | R100,R101,R102,R107,R108,R109 | YAGEO | RC0603FR-07340RL |
| 6 | 680, 5%, 0603 | R103,R104,R106,R110,R111,R112 | STACKPOLE | RMC1/16S6805R |
| 0 | CON26_SAM_TST-113-01-T-D | (JN1,JN2) | SAMTEC | TST-113-01-T-D |
| 2 | SIP-2P 1X2 | JP7,(J10),JP13 | Break Away HDR | Break to Fit |
| 0 | JUMPER SOLDER, 0805 | (JP3,JP9,JP11,JP12) | | |

| 数量 | 描述 | 位置 | 制造商 | 制造商零件号 |
|---|---|---|---|---|
| 1 | CON8_RJ45_PUL_100112012IBNL | J1 | PULSE | J00112D12IBNL |
| 1 | HDR_10_AMP_5103308-1 | J2 | AMP | 5103308-1 |
| 1 | Female 2 MM, PWR_JACK | J4 | Switchcraft | RAPC722X |
| 1 | CON-DB8F-747844-4 | J5 | TYCO | 5747844-4 |
| 2 | SIP_SP_3x1 | J6,J7 | Break Away HDR | Break to Fit |
| 1 | HEADER26, REDPINE WIFI, 26 pin Female Socket, Gold Flash, PTH | J8 | Sullins | PPPC132LFBN-RC |
| 1 | CONN USB MINI B JAE | J14 | JAE | DX2R005HA2E700 |
| 1 | CONN USB MINI AB SPOS RA (OTG) | J9 | JAE | DX3R006HA2E700 |
| 1 | CON20_FCL_SPW20P-4STE1LF | J11 | FCI | SFV20R-4STE1LF |
| 1 | CUI-SJ1-3553B | J12 | CUI | SJ1-3553NG |
| 1 | CON8_MICROSD_MXL500873-0801 | J13 | 3M | 2906-0501-MB |
| 0 | 72X HDR | (LCD1) | | |
| 0 | CONN, HDR, FEMALE, 7X2 | (LCD1/AZ DISPLAY TO HDR) | Sullins | PPPC072LFBN-RC |
| 5 | RUBBER FEET, 0.44x0.20, (11.68x5.08mm) ROUND | Z1,22,23,24,25 | 3M | SJ-5003(BLACK) |
| 1 | PCB: 4L, 130mm X 176 mm (5.118" X 6.890") | PCB: 1UP w rails ; (5.901" X 6.890") | | |

# Index

- A
- 交流电机控制理论 . . . . . . . . . . . . . . . . . . . . . . . . 764
- ACC . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 686
- 加速度计 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 735, 739-741, 743, 746
- 加速度计 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 688
- 接受差分脉冲编码调制 . . . . . . . . . . . . . 810
- 将活动任务添加到就绪列表 . . . . . . . . . . . . . . . . . . . . . 319
- 寻址方式 . . . . . . . . . . . . . . . . . . . . . . . . . . . . 686
- ADPCM . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 797, 809-813, 821
- ADPCM 工具 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 797
- ANSI C . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 27, 43, 331, 343, 657
- API . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 28, 619
- API 更改 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 632
- app.c . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 738, 768
- AppCallbackTask() . . . . . . . . . . . . . . . . . . . . . . . . . . 739-740
- AppADC_ISR() ConversionHandler() . . . . . . . . . . . . . . . . . . 773
- AppADC_TmrInit() . . . . . . . . . . . . . . . . . . . . . . . . . . 773
- AppBlinkyTask() . . . . . . . . . . . . . . . . . . . . . . . . . . 732
- app_cfg.h . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 60, 729
- APP_FFT_N_POINTS . . . . . . . . . . . . . . . . . . . . . . . . . 773
- AppFFT_RMS_Time_us . . . . . . . . . . . . . . . . . . . . . . . . 774
- AppFFT_Task() . . . . . . . . . . . . . . . . . . . . . . . . . . . 773-774
- AppFree() getPeakIntHz . . . . . . . . . . . . . . . . . . . . . . . 770
- AppFree() getSampleL . . . . . . . . . . . . . . . . . . . . . . . 771
- AppFree() Init() . . . . . . . . . . . . . . . . . . . . . . . . . . 784, 788
- 应用程序代码 . . . . . . . . . . . . . . . . . . . . . . . . . . . 44
- 应用程序编程接口 . . . . . . . . . . . . . . . . . . . . . . . . 28, 619
- AppObjCreate() . . . . . . . . . . . . . . . . . . . . . . . . . . 755
- app_probe.c . . . . . . . . . . . . . . . . . . . . . . . . . . . . 732, 783
- AppProbe_Init() . . . . . . . . . . . . . . . . . . . . . . . . . . 732, 783
- AppPWM_Init() . . . . . . . . . . . . . . . . . . . . . . . . . . 770
- AppPWM_InitISR() . . . . . . . . . . . . . . . . . . . . . . . . . 768, 770-771
- AppQueuePost() . . . . . . . . . . . . . . . . . . . . . . . . . . 789
- APP_SCT_TASK_STAGE_SIZE_MAX . . . . . . . . . . . . . . . . . . 813
- AppTaskRx() . . . . . . . . . . . . . . . . . . . . . . . . . . . 755-758
- AppTaskStart() . . . . . . . . . . . . . . . . . . . . . . . . . . 64-66, 73, 125-127, 730-731, 768, 781, 788
- APP_TASK_START_PRIO . . . . . . . . . . . . . . . . . . . . . . . 729
- APP_TASK_START_STK_SIZE . . . . . . . . . . . . . . . . . . . . 729
- AppTaskStartCB() . . . . . . . . . . . . . . . . . . . . . . . . . 729
- AppTaskTx() . . . . . . . . . . . . . . . . . . . . . . . . . . . 755, 757
- AppTCPIP_ObjStaticAdd() . . . . . . . . . . . . . . . . . . . . . 768
- AppTCPIP_Init() . . . . . . . . . . . . . . . . . . . . . . . . . . 732, 764
- AppTempTask() . . . . . . . . . . . . . . . . . . . . . . . . . . 789
- 在 µC/Probe 中将变量分配给对象 . . . . . . . . . . . 873
- 异步的 . . . . . . . . . . . . . . . . . . . . . . . . . . . . 165
- 音频缓冲区 . . . . . . . . . . . . . . . . . . . . . . . . . . . 824-825, 827
- 音频缓冲区队列阈值 . . . . . . . . . . . . . . . . . . . 821
- 音频缓冲区信号 . . . . . . . . . . . . . . . . . . . . . . . . 815
- 音频格式 . . . . . . . . . . . . . . . . . . . . . . . . . . . 808
- 音频管理器 . . . . . . . . . . . . . . . . . . . . . . . . . . 814
- 音频输出插孔 . . . . . . . . . . . . . . . . . . . . . . . . . 801
- 音频播放器 . . . . . . . . . . . . . . . . . . . . . . . . . . . 797
- audio.c . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 814
- audio.h . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 814
- AudioBuf_Abort() . . . . . . . . . . . . . . . . . . . . . . . . . 824-825, 827
- AudioBuf_Enqueue() . . . . . . . . . . . . . . . . . . . . . . . . 815
- AudioBuf_Get() . . . . . . . . . . . . . . . . . . . . . . . . . . 815
- AUDIO_CFG_BUF_NBR . . . . . . . . . . . . . . . . . . . . . . . . 817
- AUDIO_CFG_BUF_SIZE . . . . . . . . . . . . . . . . . . . . . . . 817
- AUDIO_CFG_BUF_TH . . . . . . . . . . . . . . . . . . . . . . . . 817
- AudioStream_Close() . . . . . . . . . . . . . . . . . . . . . . . 817
- AudioStream_Open() . . . . . . . . . . . . . . . . . . . . . . . 815-816, 824
- AudioStream_OSDely() . . . . . . . . . . . . . . . . . . . . . . 814, 815
- AudioStream_Post() . . . . . . . . . . . . . . . . . . . . . . . 815, 825
- AudioStream_Post() . . . . . . . . . . . . . . . . . . . . . . . 809
- B
- 背景 . . . . . . . . . . . . . . . . . . . . . . . . . . . . 24, 27
- 备份 PC . . . . . . . . . . . . . . . . . . . . . . . . . . . 682, 684, 691
- 备份 PSW . . . . . . . . . . . . . . . . . . . . . . . . . . . 682, 685, 691
- 双边会合 . . . . . . . . . . . . . . . . . . . . . . . . . . 278, 301-302
- 物料清单 . . . . . . . . . . . . . . . . . . . . . . . . . . 892
- 二进制信号量 . . . . . . . . . . . . . . . . . . . . . . . . 225
- 块传输 . . . . . . . . . . . . . . . . . . . . . . . . . . . 696
- BlockAlign . . . . . . . . . . . . . . . . . . . . . . . . . . . 809
- 绑定支持包 . . . . . . . . . . . . . . . . . . . . . . . . . . . 43, 46, 60, 345, 351, 353, 564, 654, 708
- 有界的 . . . . . . . . . . . . . . . . . . . . . . . . . . . . 241-242
- BPC . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 682, 684, 691
- BPSW . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 682, 685, 691
- 广播 . . . . . . . . . . . . . . . . . . . . . . . . . . . . 267, 294, 299, 319
- 在 post 调用时 . . . . . . . . . . . . . . . . . . . . . . . . . 81
- tokenaphore . . . . . . . . . . . . . . . . . . . . . . . . . . 293
- BSP . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 564, 708




## Index

### B
- BSP_LED_Off() 742
- bsp.c 738-740
  - µC/CPU 函数 862
- BSP_Accel_X_AxisRd() 740
- BSP_Accel_Y_AxisRd() 740
- BSP_Accel_Z_AxisRd() 740
- bsp_adc420.c 740
- bsp_adc420.h 748
- BSP_CPU_ClkFreq() 738, 740
- BSP_GraphLCD_Init() 732, 783
- BSP_Init() 60, 66, 72, 126, 351, 731, 782
- BSP_LED_On() 60, 67, 351
- BSP_RIICO_MasterRd() 739-740
- BSP_RIICO_MasterWr() 739-740

### C
- C/C++ 编译器 702
- 回调函数 587-588, 593-594
- CAN 699
  - 通道 808
  - ChunkData 807
  - ChunkID 807
  - ChunkSize 807
  - 时钟滴答 181
- CLZ 31, 132, 135, 624
- CMT 697
  - 比较匹配定时器 697
  - 计算时间，可配置 33, 89, 620
  - 压缩，PCM 899
  - 可配置 626
  - 配置时间 33, 89, 620
  - 上下文 124, 611
  - OS_StartTask() 29, 301
  - OS_TickTask() 117
  - OS__TrmTask() 127, 208
  - 运行时 29, 33, 620
  - 启动 301
- const 302-303
- 组成部分 40
- 联系 Micrium 40
- 上下文切换 31, 38, 78, 80, 86, 96, 107, 113, 116, 155, 157, 159, 162-163, 222, 225, 358, 360, 376, 396, 418, 440, 460, 464, 524, 542, 558
- 控制寄存器直接 687
- 控制器局域网 682
- 控制器局域网 699
- 约定 30, 127, 202-205, 358
- 计数信号量 232
- CPU 678, 681, 686
- cpu.h 693, 864
  - #defines 864
  - 数据类型 866
- cpu_a.asm 52, 54, 56-57, 346, 348-350, 353, 564
- cpu_c.c 52, 54, 56-57, 346, 348
- cpu_cfg.h 52-53, 56, 61, 78, 82, 113, 346, 348, 360, 860
- cpu_core.c 52-53, 346, 348-349, 859
- cpu_core.h 52-53, 56, 61, 346, 349, 860
- CPU_CRITICAL_ENTER() 53, 78, 80, 220-222, 348-349, 414, 499, 514, 518, 534, 547, 559, 579, 622
- CPU_CRITICAL_EXIT() 53, 78, 80, 220-222, 348-349, 414, 499, 514, 518, 534, 547, 559, 579, 622
- CPU_DATA 132-135, 347
- CPU_INT0S 52-53, 56, 346, 860
- CPU_INT1S 66, 72, 748, 371, 782
- CPU_IntDisMeasMaxCurReset() 733, 784
- CPU_STK 61
- CPU_TS_TmrInit() 757, 864
- CPU_TS_TmrRd() 334
- 创建内存分区 265, 295
- 临界区 77, 366, 379

### D
- 数据传输控制器 696, 797, 815, 826
- 数据类型 (os_type.h) 613
- 死锁 31-32, 238, 253-257, 620
  - 预防 31-32, 620
- 致命拥抱 253
- 默认网关地址 787
- 延迟发布 142-143, 152, 174, 177, 179-180
- 反初始化 805
- 开发环境 870
- DHCP 804
- 差分脉冲编码调制 809
- 直接存储器访问控制器 696
- 直接发布 142, 174-176, 178, 180-181, 183
- 直接与延迟发布方法 180
- 分离的 280
- DMA 696, 698
  - 解码 702
  - HEW 703
  - RX 和 RX62N 文档 704
  - µV/ProBE 809-810
- DTC 696, 698, 797, 815-816, 821, 826-827

### E
- ELF/DWARF 35
- 嵌入式系统 19, 23, 29, 83, 85, 94, 172, 337, 341, 476, 506, 667, 663
- EMUL 686
- EMULU 686
- 入队 824
- 错误检查 30, 28, 35, 41, 47, 86, 166, 275, 298, 300, 699, 711, 713, 736, 804, 870
- 以太网控制器 699
- 事件标志 32, 38-39, 81, 181, 185, 259, 267, 280-282, 284-287, 291, 293-295, 364-365, 388, 620, 633
  - 内部 386
  - 中断 388
  - 同步 282
- 检查测试结果 750
- 示例代码 728, 755, 768, 779
- 异常处理过程 689
- EXDMAC 696
- 外部总线 699
- 外部直接存储器访问控制器 696

### F
- 快速傅里叶变换 709
- 快速中断向量寄存器 682, 685
- µC/OS、µC/OS-II 和 µC/OS-III 的特性 32
- FFT 709, 722-774
- FIFO 73, 299, 306, 310, 314, 391-392, 460-462, 524-526, 699
- FIXTV 682, 685
- 固定大小内存分区内存管理 395
- 浮点状态字 688
- 浮点异常 688
- 浮点状态字 688
- 流控制 682
- FMUL 686
- 占用空间 32, 379, 381, 620
- 前台 24, 27
- 前台/后台系统 24
- FPSW 682
- FPU 94, 168
- 碎片化 90, 331-332, 341, 424, 476
- 释放 331, 341
- 频率 770-771

### G
- 网关 787
- 一般统计 - 运行时 356
- 从分区获取内存块 336
- GNU 编译器 701, 708
- GNURX 708
- 颗粒度 201, 616
- GUI 27

### H
- HEW 701, 708, 715-716, 719, 735, 765, 777, 798, 870
  - 下载 702
- 高性能嵌入式工作室 701
- 钩子和端口 655
- HTTPs_VerifyReq() 789
- HTTPs_VerifyRx() 794-795

### I
- I 总线 739
- I2C 驱动程序 735
- 空闲任务 (OS_IdleTask()) 115
- index.html 789
- 索引寄存器间接 687
- 无限循环 63, 67, 83, 85, 89, 115, 129, 356, 358, 502-503, 533
- INT3 682-683
- 内部任务 114
- 中断 77-79, 81-82, 128, 151, 165-175, 177-181, 183, 219-222, 258-259, 297, 352, 607, 615, 632, 689
  - 控制器 128, 165, 175-176, 178, 180, 219
  - 禁用时间 53, 79, 82, 186, 258, 355-356, 360
  - 禁用时间，测量 78
  - 启用时间 220
  - 驱动程序任务 128
  - 处理程序 692
  - 处理 692
  - 延迟和异常 688
  - 延迟 66, 165, 176, 178, 181, 219, 221, 258, 360, 607, 621, 624
  - 管理 165
  - 响应 166, 176, 178-179
  - 响应 165, 176, 178-179
  - 向量到公共位置 171
- 中断服务例程 259, 338, 692
- 中断堆栈指针 682
- 间隔定时器寄存器 682-683
- 无效表地址 28, 36, 92
- IP 地址 804
- ISP 682
- ISR 259, 338, 692
  - 尾声 170-171, 177, 176, 178
  - 处理程序任务 128-129, 137, 144, 516, 557, 601, 699, 705
  - 处理程序任务 (OS_IntQTask()) 176, 178-179
  - 序幕 128
  - 典型 µC/OS-III ISR 170-173, 176

### J
- J-Link 704, 799, 870
- J-Link 调试器 703, 716, 725, 798
- JPT 800-801

### K
- 内核感知 ISR 692
- 内核感知调试器 31
- 内核感知屏幕 726
- 内核对象 363
- KPT Commune 701

### L
- LCD 696, 732, 767, 783
- LED 34, 43, 67, 351, 710, 721, 733, 737, 740, 742-743, 746-747, 773, 779, 783-784, 796, 801





- LED_Toggle() ........................ 796
- lib_acsi.c ........................ 54, 57
- lib_acsi.h ........................ 54, 57
- lib_def.h ......................... 54, 57, 742
- lib_math.c ........................ 54, 57
- lib_math.h ........................ 54
- lib_mem.c ......................... 54, 57
- lib_mem.h ......................... 54, 57
- lib_mem.asm ....................... 54-56, 57
- lib_types.h ....................... 710
- lib_str.c ......................... 54, 57
- lib_str.h ......................... 54, 57
- licensing ......................... 35, 39-40, 665
- LIFO ............................ 299, 391-392, 460-462, 524-525
- lock/unlock ....................... 222
- locking ......................... 28, 79-82, 128, 146, 219, 222, 258, 297, 358
- locking the scheduler ............. 79
- low power ....................... 116, 183, 414

### M

- MAC ............................. 699
- malloc() ........................ 61, 90, 331, 333-336, 341, 423
- MCU ............................. 43-44, 46, 345
- measured frequency .............. 774
- measuring interrupt disable time 78
- measuring scheduler lock time 80
- media access control ............ 699
- memory management ............... 637
- memory management unit .......... 95
- memory protection ............... 305, 332, 334, 338, 341, 357, 365, 395, 423-424, 426, 429, 607
  - using ........................... 438
- memory protection unit .......... 95
- message mailboxes ............... 635
- message passing ................. 39, 297, 291-313, 319, 321, 326, 359, 640-641, 647, 307-309, 311-313, 319
  - configurable .................... 299
  - internal ........................ 316
- message passing ................. 296
- OSAbort() ....................... 457
- OSCreate() ...................... 447
- OSDelete() ...................... 447
- OSFlush() ....................... 451
- OSPend() ........................ 453
- OSPost() ........................ 461
- OSPostAbort() ................... 522
- OSPostOptimized() ............... 519
- OSStart() ....................... 524
- OSStartPost() ................... 300, 302
- task ............................ 307
- tasks ........................... 307
- messages ........................ 298
- microSD ......................... 673, 797, 802-803
- microSD, updating ............... 805
- migrating ....................... 39, 619
- miscellaneous ................... 651

- MISRA-C ......................... 659
  - 2004, Rule 14.7 (Required) ...... 659
  - 2004, Rule 14.7 (Required) ...... 660
  - 2004, Rule 17.4 (Required) ...... 661
  - 2004, Rule 8.12 (Required) ...... 658
  - 2004, Rule 8.5 (Required) ....... 658
- MMU ............................. 54, 95, 513
- motor ........................... 764
- multi-phase ..................... 764
- MPU ............................. 45
- MTU Channel 8 ................... 815
- MTU2 ............................ 697, 764-765, 768, 770
- MTU8 ............................ 815, 821
- MTU9 ............................ 815, 821
- MUL ............................. 686
- multi-function timer unit ....... 697
- multi-tasks ..................... 68
  - application with kernel objects 68
  - waiting on an semaphore ......... 267
- multitasking .................... 25, 28, 32, 83, 88, 129, 490, 502, 620
- mux ............................. 735, 739
- mutual exclusion semaphore 242, 246-250, 258, 363-364, 403, 608, 638-639
  - internals ....................... 247
  - resource management ............. 387

### N

- nested task suspension .......... 30
- NetASIC_Str_to_IP() ............. 787
- NetIF_Add() ..................... 785
- NetIF_LinkStateGet() ............ 786
- NetIF_Start() ................... 786
- Net_Stat() ...................... 785
- Net_brdCtr() .................... 786
- Net_IGMP_Add() .................. 787
- non-kernel aware ISR ............ 692
- non-maskable interrupt .......... 689
- normal transfer ................. 696

### O

- Object names .................... 31
- one-shot timers ................. 203
- os_h ............................ 729
- os_app_hooks.c .................. 729
- os_cfg_app.c .................... 379
- os_cpu.h ........................ 830
- os_cpu_a.asm .................... 845, 849
- os_cpu_c.c ...................... 842
- os_cpu_w.c ...................... 842
- OS_CritEnter() .................. 731, 782
- OS_CtxSw() ...................... 158, 396, 847
- OS_dbg.c ........................ 366
- OSFlagCreate() .................. 398
- OSFlagDel() ..................... 400
- OSFlagPend() .................... 85, 402, 503
- OSFlagPendAbort() ............... 406
- OSFlagPendGetFlagsRdy() ......... 409
- OSFlagPost() ........................ 411
- OSFlagTaskHook() .................... 413, 832
- OSIntEnter() ........................ 137, 415, 728
- OSIntExit() ......................... 417, 833
- OSIntCtxSw() ........................ 161, 418, 558, 848
- OSIntEnter() ........................ 420
- OSIntExit() ......................... 151, 422
- OS_IntQPost() ....................... 107, 428
- OS_IntQPostFront() .................. 423
- OSMemCreate() ....................... 426
- OSMemPut() .......................... 232, 428
- OSMutexCreate() ..................... 430
- OSMutexDel() ........................ 85, 245-246, 434, 503
- OSMutexPendAbort() .................. 438
- OSMutexPost() ....................... 440
- OSMutexValidate() ................... 443
- OSQCreate() ......................... 447
- OSQDel() ............................ 449
- OSQFlush() .......................... 451
- OSQPend() ........................... 85, 453, 503
- OSQPendAbort() ...................... 457
- OSQPost() ........................... 460
- OSQPostFront() ...................... 463
- OSSched() ........................... 150, 464
- OSSchedLock() ....................... 466
- OSSchedRoundRobin() ................. 152
- OSSchedRoundRobinCfg() .............. 468
- OSSchedRoundRobinYield() ............ 470
- OSSchedUnlock() ..................... 472
- OSSemCreate() ....................... 474
- OSSemDel() .......................... 476
- OSSemPend() ......................... 85, 479, 503
- OSSemPendAbort() .................... 485
- OSSemPost() ......................... 486
- OSSemSet() .......................... 488
- OSStart() ........................... 490, 729
- OSStartHighRdy() .................... 492, 846
- OSStatReset() ....................... 494
- OS_StatTask() ....................... 611
- OSStatTaskCPUUsageInit() ............ 496, 731, 782
- OSStatTaskHook() .................... 498, 834
- OSStatTaskChangePrio() .............. 500
- OSStatReset() ....................... 139, 502, 709
- OSStatTaskHook() .................... 88, 513, 835
- OSStatDel() ......................... 85, 503, 515
- OSStatDelHook() ..................... 517, 836
- OSStatPend() ........................ 85, 503, 519
- OSStatPendAbort() ................... 522
- OSStatPost() ........................ 524
- OSStatRegGet() ...................... 527
- OSStatRegSet() ...................... 530
- OSStatResume() ...................... 535
- OSStatReturnHook() .................. 533, 837
- OSTaskSemPend() ..................... 85, 503, 537
- OSTaskSemPendAbort() ................ 540
- OSTaskSemPost() ..................... 542
- OSTaskSemSet() ...................... 544
- OSTaskStatHook() .................... 546
- OSTaskStkChk() ...................... 548
- OSTaskStkInit() ..................... 551, 555, 838
- OSTaskSuspend() ..................... 85, 560, 565
- OSTaskTimeQuanta() .................. 556, 562
- OSTaskTimeQuantaSet() ............... 561
- OSTickISR() ......................... 563, 855
- OSTickDly() ......................... 85, 122, 192-193, 195, 503, 565
- OSTickDlyHMSM() ..................... 85, 197, 503, 568, 742
- OSTickDlyResume() ................... 199, 571
- OSTickGet() ......................... 573
- OSTickSet() ......................... 575
- OSTickGet() 和 OSTickSet() ......... 576, 800
- OSTickTimeGet() ..................... 118, 200, 577
- OSTickTimeHook() .................... 578, 844
- OSTickCreate() ...................... 213, 580
- OSTickDel() ......................... 585
- OSTickRemainGet() ................... 587
- OSTickStart() ....................... 589
- OSTickStatGet() ..................... 591
- OSTickTimeGet() ..................... 593
- OSTickTimeGet configurable .......... 127, 208
- OS_TS_GET() ......................... 60, 74, 113, 176, 179, 228, 239, 252, 269, 276, 288, 312, 350, 403, 435, 454, 480, 520, 538, 560
- OSVersion() ......................... 596

### P

- partition ........................... 304-305, 331-341, 365, 423-424, 426, 428-429
- partition memory manager ............ 607
- PC .................................. 682-683, 691-692
- PCM ................................. 808-810, 821
- PCM compression ..................... 809
- Pend
  - tasks ............................... 38, 128, 185, 190
  - on a task semaphore ................. 276
  - on multiple objects 30, 33, 81, 181, 321, 371, 393, 621
  - periodic (no initial delay) ......... 204
  - periodic (with initial delay) ....... 204
  - periodic interrupt .................. 194
  - periodic interrupt .................. 191
  - per-task statistics - run-time ...... 23, 43, 91, 345
  - phase, motor ........................ 360
  - poller .............................. 764
  - polling ............................. 165
  - polling ............................. 39, 155, 343, 345
  - post-decrement register indirect .... 687
  - post-increment register indirect .... 687
  - posting (i.e. signaling) a task semaphore 277
  - preemption lock ..................... 77
  - preemptive context switching ........ 92, 142-143





- 优先级 . . . . . . . . . . . .73, 75, 81, 145–146, 152, 154, 158, 163, 165–166, 173, 181, 208, 259, 265, 267, 293, 361, 363, 492, 500, 524, 608–609, 620
- 推理 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 29, 219, 343, 258
- 倒置 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 234, 240–241
- 级别 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 135–136, 139–140
- OS_TmrTask() . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 29, 132, 135–136
- OS_TmrTask() . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 208
- 挂起列表 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 185
- 优先级就绪位图 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 148
- 优先级轮转调度 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 278
- 特权指令异常 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 688
- 处理器状态字 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 682–683, 691
- 生产者 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 302–303
- 程序计数器 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 682–683, 691
- 程序计数器相对 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 687
- 项目 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
- 轮询 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 720, 750, 765
- 协议机制 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 23, 260
- PSW . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 682–683, 691–692
- PSW 直接 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 687
- p_tck . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 793–794
- 脉冲编码调制 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 808
- 脉冲编码调制压缩 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 809
- 脉冲宽度调制 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 709, 764–765, 767, 770
- PWM . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 697, 709, 797, 821, 825

### R
- R . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 38, 101, 128, 131, 136–140, 185, 513, 517
  - 添加任务 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 139
  - 实时内核 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 25
  - 实时操作系统 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 19–20, 27, 117
  - 可重入 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 84–85, 246, 255, 343
  - 寄存器直接 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 687
    - 控制 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 687
  - 寄存器间接 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 687
  - 索引 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 687
  - 后递减 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 687
  - 后递增 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 687
  - 寄存器相对 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 687
    - 控制 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 681
  - 寄存器 R0 到 R15 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 682
  - 会合 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 262, 278, 293–294, 301–302
  - Renesas I2C 总线 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 698
  - Renesas 串行外设接口 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 697
  - 重复传输 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 696
  - 重复乘累加 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 692
  - 需求 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 707
  - 资源交换文件格式 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 807
  - 资源共享 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 219
  - 响应时间 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 24, 30, 165, 285
  - 再触发 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 203
  - 将内存块返回分区 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 337
  - RIIC . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 807–808
  - RIIC . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 698
  - RMPA . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 686, 692
  - RMS . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 92–93
  - 可 ROM 化 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21, 27, 29, 32, 620
  - 轮转调度 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 146
  - 路由器 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 711
  - RPM . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 765
  - RS-232C . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 673, 704, 711, 870
  - RTK . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 687
  - RTE . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 691
  - RTFI . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 691
  - 运行 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 722, 799
  - 运行项目 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 720, 750, 765
  - 运行时可配置 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 29, 33, 620
  - RX 调试器 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 703
  - RX 工具链 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 702
  - RX200 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 677
  - RX600 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 675, 677, 693, 695
    - 异常 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 688
    - 特性 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 678
    - 起源 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 676
    - 程序员模型 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 681
    - 系列 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 676
  - RX610 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 676
  - RX62N . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 671–673, 676, 695–700, 703
  - RX62T . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 676

### S
- S . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 809
- SamplePerSec . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21, 27–28, 32, 620
- 缩放 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 825
- 调度算法 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 182–183
- 调度间隔 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 149
- 调度点 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 144, 154
- SCI . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 698
- SCI 通道 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 698
- 信号量 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 68, 110, 111, 188, 219, 232–244, 264–250, 255, 255, 236, 260–278, 280, 293–295, 297, 309–304, 321, 322, 324–325, 327–328, 330–331, 333–334, 337, 410, 623, 485–486, 488–489, 509, 504, 542–544, 566, 566, 610, 620, 638–639, 642–643, 647
  - 间隔（用于资源共享） . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 235
  - 任务间同步 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 268
  - 同步 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 389
- 串行通信接口 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 698
- 服务器 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 315
- 设定点 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 774
- 短中断服务例程 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 870
- 信号处理库 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 706, 890
- 单任务应用 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 768, 770–772
- 软件定时器 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 60
- 源文件 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 29–30, 32, 38, 50, 620
- 扬声器 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 800
- SPL . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 706, 890




- 栈 86-88, 90-91, 94-98, 102, 106-108, 111-112, 124, 127, 129, 155-157, 168-169, 187, 190, 343, 346, 362, 397, 413, 505-509, 511, 513-548, 549-551, 554-564, 601, 611-612, 614-617, 623, 625, 649, 654
- 大小 155, 157
- 栈溢出 94-95, 97-98
- 栈指针 682
- 栈指针选择位 682
- 静态任务 (OS_StatTask()) 124
- 统计信息 468, 498, 611, 624, 629, 124-125, 127, 129, 355-356, 360, 498, 549
- 状态 106, 399, 590
- 步长 810-812
- 流关闭信号 815, 827
- 子网掩码 787
- 调度器循环 84
- SW1 603-604
- SW2 803
- SW3 803-804
- 切换入 96, 101, 396-397, 418, 558
- 同步 280
- 同步多个任务 293
- 系统时钟滴答 117, 181, 183

## T

- 任务 139
  - 添加到就绪列表 166, 176, 178-179, 361, 610
  - 延迟 384, 644
  - 管理 304
  - 消息队列 300, 382
  - 寄存器 30, 33, 110, 527, 530, 621
  - 信号量 275-278, 295, 303-304, 544
  - 信号 30, 36, 141, 144, 273, 277, 329
  - 栈溢出 95
  - 状态 100
- 任务控制块 61, 86, 105, 318
- 任务管理 100
  - 内部 99
  - 服务 99
- TCP/IP 704, 724
- 温度 739
- 温度传感器 739, 788
- TFT-LCD 796
- TFT 797, 800-801, 805-806
- 线程 25, 83
- 时钟滴答任务 (OS_TickTask()) 117
- 时钟滴答轮 39, 108, 121, 356, 381, 602, 614
- 时间管理 29, 34, 38, 191, 386, 648-649
- 时间片 510
- 时间片轮转 112, 146, 561
- 时间戳 33, 66, 621
- 超时 31, 117, 182-183, 191, 200, 577, 616
- 定时器 649
- 定时器管理 649
  - 内部 205
  - 内部 - OS_TMR 206
  - 内部 - 定时器 211
  - 内部 - 定时器任务 298
  - 内部 - 定时器任务 205
- 定时器任务 (OS_TmrTask()) 127
- 定时器轮 211, 213, 381, 602, 614, 617
- 定时器 127, 183, 201, 203-204, 211-212, 216, 394
- 定时器 - 32位 70, 182, 188, 228, 326-327, 239, 248, 250, 352, 260, 276, 285, 298, 299, 312, 316, 323, 339, 358, 441, 351, 363-365, 403, 425, 454, 460, 460, 530, 538, 639, 641, 643
- TMR 493
- TOS 285-286
- 瞬态事件 764
- 传输 797, 800-801, 805

## U

- UARTs 41
- uc-cpu.a 710
- uc-dhcp-v2.a 710
- uc-http.a 710
- uc-ip.c 710
- uc-os-ii.a 710
- uC/OS-III-Ex1 709, 720
- uC/OS-III-Ex2 709, 735-736
- uC/OS-III-Ex3 709, 749-750
- uC/OS-III-Ex4 709, 765-766
- uC/OS-III-Ex5 710, 778
- uC/OS-III-Ex6 798
- uC/OS-III-Ex6-Probe.wsp 799
- uC/OS-III-Lib 710
- uC-cpv-2.a 710
- 无界优先级反转 29, 219, 240-242, 248, 253, 258
- 无条件陷阱 689
- 陷阱 689
- 未定义指令异常 688
- 单方面会合 262, 278
- 单向同步接收发送器 41
- 解锁 222
- 解锁 128, 219, 258
- USB 35, 698, 704
- USB传输类型 698
- 用户定义钩子 31
- 用户栈指针 682
- 使用事件标志 282
- 使用内存分区 338
- USP, 用户栈指针 682

## V

- 变频驱动 709, 764
- 变量名更改 631
- 向量 84, 166-167, 171, 173, 183, 563
- 向量地址 166, 171
- VFD 709

## W

- 等待列表 34, 38, 128, 185
- 等待状态 693
- 遍历栈 97
- 水位线 64, 87, 107, 506, 510-511, 552
- WAVE 807-808
- 波形音频文件格式 807
- Web服务器 777
- 网页 779
- 什么是 µC/OS-III？ 21
- 这本书有什么新内容？ 21
- 为什么需要新的 µC/OS 版本？ 21

## Y

- 让出 146
- YIRDKRX62N 671-673, 708-711, 715, 718, 724-725, 736-737, 741, 767, 773, 797-798
  - 连接到PC 711
  - 连接到Internet (自动IP) 712
  - 使用以太网连接 (路由器) 713
  - 使用RS-232C连接 711
  - 开发环境 870

## Z

- 零等待状态 693, 695

## Micrium

- µC/CPU 693
- µC/CPU 在 bsp.c 中的函数 862-864
- µC/CPU 在 CPU_TS_TmrInit() 中的函数 863
- µC/DHCPc 706, 786
- µC/FS 27, 706, 797
- µC/GUI 77
- µC/IIC 77
- µC/LIB 43, 54-55
  - 可移植库函数 54
- µC/OS-III 27, 705
  - 特性 29
  - 特性 (os_cfg.h) 603
  - 具有更长临界区的特性 81
  - 目标 25
  - 历史 349
  - 端口、内存池和其他 (os_cfg_app.h) 614
- µC/OS-III 约定更改 625
- µC/OS-III 库 705
- µC/OS-III 项目 707
- µC/Probe 31, 34-36, 45, 49, 109, 111, 207, 226, 235, 247, 249, 269-270, 287, 289, 355, 367, 381, 398, 423, 430, 447, 474, 504, 582, 701, 704, 722, 724, 726, 750, 799, 869-870, 872-874
  - 将变量分配给对象 873
  - 配置 874
  - 下载 874
  - 安装 871-872
- µC/TCP-IP 27, 706
- µC/TCP-IP 库 705
- µC/FTFPs 797
- µC/USB 27




## 瑞萨演示套件中采用的亚德诺产品

### ADXL345 低功耗三轴数字 iMEMS 加速度计

- ±2 g、±4 g、±8 g 和 ±16 g 量程
- 超低功耗
- 全量程测量模式下电流从 30 µA 到 140 µA
- 待机模式下电流为 0.1 µA（VS = 2.5 V，典型值）
- 供电电压：2.0 V 至 3.6 V
- 10 位至 13 位 / 4 mg 分辨率
- SPI 和 I²C 数字接口
- 温度范围：-40°C 至 +85°C
- 3 mm × 5 mm × 1 mm LGA 封装

![](img/ef2060a572efd7e3a5e73acf821080ba_909_0.png)

### ADMP401 模拟输出全向 iMEMS 麦克风

- 信噪比：62 dBA
- 平坦频率响应：100 Hz 至 15 kHz
- 电源抑制比：70 dBV
- 灵敏度：-42 dBV
- 电流消耗：< 250 µA
- 4.72 mm × 3.76 mm × 1.00 mm SMT 封装

### SSM2167 低功耗麦克风前置放大器

- 低关断电流 < 2 µA
- 可调压缩比和噪声门阈值
- 低噪声和失真：0.2% THD + N
- 20 kHz 带宽
- 单 3 V 工作

### ADT7420 高精度 16 位数字温度传感器

- -20°C 至 +105°C 温度精度为 ±0.25°C
- I²C 兼容接口
- 供电电压：2.7 V 至 5.5 V
- 工作温度：-40°C 至 +150°C
- LFCSP 封装

### ADM3101 ±15 kV ESD 防护单通道 RS-232 线路驱动器/接收器

- 符合 EIA/TIA-232E 和 CCITT V.28 规范
- 数据速率：460 kbps
- 0.1 µF 电荷泵电容
- 接触放电：±8 kV，空气放电：±15 kV

## 亚德诺 - 高性能信号处理解决方案领导者

亚德诺在信号处理领域树立了创新与卓越的标准。我们涵盖线性、混合信号、MEMS 和数字处理技术的综合产品组合，由领先的设计工具、应用支持和系统级专业知识提供支持。这些解决方案在将光、声音、温度、运动和压力等现实世界输入转换、调理和处理为电气信号方面发挥着基本作用，这些信号可用于各种电子设备。

在电子制造商中，ADI 与高性能等同。ADI 与每位客户合作，定义用户体验的最高质量。这意味着在数千种消费类、医疗、通信、工业及其他应用中，实现最清晰的图像、最纯净的声音以及最佳的接口、尺寸和性能。

Future Designs, Inc.（FDI）为瑞萨的 YRDKRx62N 平台提供了硬件定制、原理图捕获以及 PCB 设计与布局。此外，FDI 还为生产套件提供了全套交钥匙制造、自动化功能测试和封装服务。

## FDI 提供全方位交钥匙产品设计与生产支持

- 原理图捕获
- 印刷电路板布局与设计
- 新产品概念设计与原型
- PTH 到 SMT 转换
- 制造设计/再设计 (DFM)
- 测试设计 (DFT)
- 大批量/高性价比设计
- 小批量多品种或大批量对成本敏感设计的生产
- 一站式采购，满足您所有的工程和生产需求
- 为合作伙伴客户提供设计与生产的 21 年成功历史

## FDI 战略联盟

- 瑞萨联盟合作伙伴：微控制器与嵌入式设计
- Arrow ACEs 合作伙伴：Arrow Consulting Engineering Services 自豪成员
- Avnet 合作伙伴：嵌入式产品特许分销协议

FDI 近 15 年来一直是嵌入式工程社区的开发套件和工具供应商。我们提供多种 µC 开发工具、Flash ISP 编程器、MDIO 第 22 条和第 45 条以及 FC 工具。

## Omneo™ P5Q

相变存储器
128Mb，90nm，串行接口

相变存储器（PCM）是当今的技术突破。如同 Flash 存储器，PCM 是一种非易失性存储器，即使在没有电源的情况下也能存储位。但与 Flash 不同，其数据读取速度可与 DRAM 和 SRAM 相媲美。PCM 集成了 NOR Flash、NAND Flash、EEPROM 和 RAM 的最佳特性。

Omneo™ P5Q 产品系列是具有多 I/O 功能并兼容常用 SPI NOR 接口的串行 PCM。Omneo PCM 产品旨在满足嵌入式系统的存储器需求。

Omneo P5Q 通过字节可变性（或覆盖能力）无需擦除即可提升整体系统性能并实现软件简化。它还通过提供 100 万次 WRITE 循环寿命（而 NOR Flash 为 10 万次）提高了系统级可靠性。

## Omneo P5Q 特性

- 字节可变性（覆盖能力）
- 100 万次 WRITE 循环寿命
- I/O 总线宽度：
  - 四线 – 50 MHz（最大）
  - 单线/双线 – 66 MHz（最大）
- 单供电电压：2.7-3.6V
- 编程速率：0.7 MB/s
- 温度范围：0°C 至 +70°C

## 应用

- EEPROM 和 SPI NOR 整合
- 电池备份 SRAM 替代
- 软件简化
- 高寿命

| EEPROM | + | SPI NOR | → | Omneo P5Q |

了解这项新技术如何改善您下一款设计的系统性能。立即订购设计样品，或访问 micron.com/pcm 的在线工具。

![](img/ef2060a572efd7e3a5e73acf821080ba_912_0.png)

## 国家半导体

10/100 PHYTER®

### DP83640

IEEE 1588 精确时间协议（PTP）是以太网系统的一项重要改进，可为测试与测量、工厂自动化和电信等应用提供精确时间同步。国家半导体的 DP83640 Precision PHYTER 收发器是业界首个将 IEEE 1588 PTP 功能添加到全功能 10/100 Mbps 以太网 PHY 中的产品。

![](img/ef2060a572efd7e3a5e73acf821080ba_913_0.png)

## 高速工业以太网

| 产品 ID | 温度范围 (°C) | 端口数量 | 接口 | 典型功耗 (mW) | 封装 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| DP83640* | -40 至 85 | 10/100 单口 | MII/RMII | 280 | LQFP-48 |
| DP83848I | -40 至 85 | 10/100 单口 | MII/RMII/SNI | 265 | LQFP-48 |
| DP83848YVB | -40 至 105 | 10/100 单口 | MII/RMII/SNI | 265 | LQFP-48 |
| DP83848J | -40 至 85 | 10/100 单口 | MII/RMII | 265 | LLP-40 |
| DP83849I | -40 至 85 | 10/100 双口 | MII/RMII | 300/端口 | TQFP-80 |

* IEEE 1588

## 彩色 TFT LCD

- 尺寸（对角线）：3.5" - 7"
- 分辨率：QVGA~WVGA
- 背光：LED
- 接口：TTL RGB
- 触摸面板：电阻式、电容式、投射式电容式
- 日光可读选项

![](img/ef2060a572efd7e3a5e73acf821080ba_914_0.png)

## 贴片玻璃 (COG)

- 定制和标准
- 无 PCB，重量轻，成本低
- 最少外部元件
- 文本、图形和段码型
- 高分辨率点阵显示
- RGB 或白色 LED 背光

![](img/ef2060a572efd7e3a5e73acf821080ba_914_1.png)

## 定制 LCD

- 全定制或半定制
- 彩色、图形、COG、面板
- 加固显示器
- 系统级显示
- 定制外形尺寸

![](img/ef2060a572efd7e3a5e73acf821080ba_914_2.png)

![](img/ef2060a572efd7e3a5e73acf821080ba_914_3.png)

![](img/ef2060a572efd7e3a5e73acf821080ba_914_4.png)

![](img/ef2060a572efd7e3a5e73acf821080ba_914_5.png)

## 图形 LCD

- 广泛的尺寸和分辨率范围
- TAB、COG、COB IC
- 黄绿色、蓝色、白色 LED 背光
- 扩展和宽工作温度范围
- 特殊和全定制选项
- 提供触摸面板
- TN、STN、FSTN、ASTN 技术

## 字母数字/文本 LCD

- 8 字符 × 1 行 至 40 字符 × 4 行
- COG、COB IC
- 黄绿色、蓝色、白色 LED 背光
- TAB、COG、COB IC
- 扩展和宽工作温度范围
- 特殊和全定制选项
- TN、STN、FSTN、ASTN 技术

## SEGGER J-Link 调试探头系列现支持瑞萨 RX。

- 极快（比 E1 快 2-6 倍）
- FLASH 断点
- 提供 SDK
- 提供 J-FLASH（Flash 编程实用程序）

对瑞萨 RX 的支持不仅限于我们极快且先进的 J-Link 调试探头系列，还延伸至我们的生产 Flash 编程实用程序及其他产品。我们将从开发到生产全程提供协助。

## 瑞萨 RX 的 SEGGER Flash 编程器

我们的 Flash 编程实用程序（Flasher RX）是上述 J-Link 的超集。它包含所有调试探头功能，同时专为生产环境使用而设计。Flasher RX 配有板载内存以存储您的二进制镜像，从而实现简单的独立 Flash 编程。

![](img/ef2060a572efd7e3a5e73acf821080ba_915_1.png)





## NDT-03C: 小型表面贴装扬声器解决方案

来自星微电子（Star Micronics）的 NDT-03C 动圈扬声器是汽车远程信息处理、手持设备、医疗以及许多其他应用的理想小型表面贴装解决方案。

凭借其独特的设计、高 SPL 额定值和平坦的频率响应，NDT-03C 能在多种音调下提供清晰的声音。NDT-03C 非常适合包含复音音调、语音和音乐在内的音频输出应用。NDT-03C 具有顶部声学端口，并且支持回流焊。NDT-03C 扬声器提供卷带和盘装包装，非常适合大批量应用中的自动贴装。

![](img/ef2060a572efd7e3a5e73acf821080ba_916_0.png)

### NDT-03C 特性包括：

- 顶部声学端口
- 支持回流焊（符合 EIAJ ED-4702 标准）
- 具有高声级的平坦频率响应
- 在严苛环境下具有出色的耐用性
- 紧凑的 15 x 15 x 4 mm 尺寸

## TOTAL PHASE

TOTAL PHASE 是面向全球工程师的 USB、I2C 和 SPI 嵌入式系统开发工具的领先提供商。TOTAL PHASE 的使命是为嵌入式工程师创建强大、高质量且价格合理的解决方案。

![Aardvark I2C/SPI 主机适配器]()
Aardvark I2C/SPI 主机适配器

![Beagle I2C/SPI 协议分析仪]()
Beagle I2C/SPI 协议分析仪

![Cheetah SPI 主机适配器]()
Cheetah SPI 主机适配器

![Beagle USB 5000 协议分析仪]()
Beagle USB 5000 协议分析仪

![Beagle USB 480 协议分析仪]()
Beagle USB 480 协议分析仪

![Beagle USB 12 协议分析仪]()
Beagle USB 12 协议分析仪

## RenesasUniversity

面向教育工作者和学生。使用专业级工具进行教学。采用现代架构学习 MCU。
RenesasUniversity.com

## 联盟合作伙伴

联盟合作伙伴计划可让您立即与数百名合格的设计咨询和承包专业人士建立联系。
America.Renesas.com/Alliance

## Renesas Interactive

获取您所需的技术知识。评估研究，并按自己的节奏、在想要的地方、在想要的时间免费学习。
RenesasInteractive.com

## 每颗芯片附带的丰富支持

America.Renesas.com/Ecosystem

## MyRenesas

在 Renesas 网站上自定义您的数据检索需求。您将收到您感兴趣产品的更新。
America.Renesas.com/MyRenesas

## RenesasRulz

一个论坛和社区网站，可与其他使用 Renesas MCU 和 MPU 的人共享技术信息、问题和意见。
RenesasRulz.com

## Renesas Samples

亲身体验我们的产品。告诉我们您的需求，我们将为您寄送一些样品。简单易行。
America.Renesas.com/Samples

