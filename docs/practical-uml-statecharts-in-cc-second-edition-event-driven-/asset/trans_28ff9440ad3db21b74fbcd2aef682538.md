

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

## 8.3 将 QF 移植到 µC/OS-II（传统 RTOS）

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

