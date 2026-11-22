
- 代码中用于处理 C 编译器中 *非标准扩展* 的规定，这些编译器用于流行的低端 CPU 架构（例如，在代码空间中分配常量对象、可重入函数等）

- 基于断言的错误处理策略

![](img/7492738fd56bd2632c3f3134e0cf0873_646_0.png)

图 12.1：QP-nano 组件（灰色）及其与目标硬件、板级支持包（BSP）和应用程序的关系。

QP-nano 设计中最大的挑战是极其紧张的 RAM 预算，我假设其仅为约 100 字节（包括 C 栈）。显然，由于 RAM 如此匮乏，我不得不仔细计算每一个 RAM 字节。这与完整版 QP 形成对比，在完整版 QP 中，如果节省每一个 RAM 字节会降低编程便利性、灵活性或性能，我就不会刻意去节省。

严格限制 RAM 最重要的含义或许是 QP-nano *不* 支持带有任意大小参数的事件。相反，QP-nano 仅允许带有一个标量参数的固定大小事件，可配置为 1、2 或 4 字节（或 0 字节，表示无事件参数）。这带来了深远的简化影响。首先，QP-nano 中的事件队列保存完整的事件，而不仅仅是事件指针（如完整版 QP 所做的那样）。小型固定大小的事件会以值复制的方式简单地复制进出事件队列，这种方式本质上是线程安全的。其次，按值复制策略消除了对事件池的需求，而事件池无论如何也无法装入可用 RAM 中。最后，此设计中不需要对事件进行引用计数。

单个标量事件参数意味着 QP-nano 总是将配置的字节数与每个事件关联，但这并不意味着你只能有一个事件参数。事实上，每个事件可以拥有尽可能多的事件参数，只要能塞进可用位数即可。

目前，QP-nano 不支持软件跟踪（参见第 11 章），因为我假设可用 RAM 太小，无法容纳任何合理的跟踪缓冲区。此外，大多数低端 MCU 的引脚数量都非常有限，因此即使只为开发目的分配一个额外的输出引脚也可能是一项挑战。

## 12.2 使用 QP-nano 实现“Fly ’n’ Shoot”示例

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
