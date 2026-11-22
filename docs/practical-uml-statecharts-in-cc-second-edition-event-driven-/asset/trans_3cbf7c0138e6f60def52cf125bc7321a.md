

![](img/7492738fd56bd2632c3f3134e0cf0873_665_0.png)

图 12.3：QEP-nano 事件处理器、QF-nano 实时框架以及“飞行射击”应用程序。

QEvent 类表示 QP-nano 中的事件。事件信号 qSignal 被 typedef 为一个字节（uint8_t）。此外，单个标量事件参数直接嵌入到事件中。你不能通过派生向事件添加任何其他参数。事件参数的大小可通过宏 Q_PARAM_SIZE 进行配置。在 QP-nano 中，状态机类 QHsm（以及更简单的 QFsm）包含当前事件。状态机内的事件计入事件队列长度。

QP-nano 还引入了活动对象控制块结构 QActiveCB，其中包含编译时已知的只读数据元素（参见清单 12.1(7)）。每个 QP 应用程序都必须定义常量数组 QF_active[]，该数组包含应用程序中所有活动对象的已初始化活动对象控制块。

QF_active[] 数组的长度必须与 qpn_port.h 头文件中的 QF_MAX_ACTIVE 宏完全匹配。QF_active[] 数组中活动对象控制块的顺序决定了活动对象的优先级。

## 12.3.1 QP-nano 源代码、示例和文档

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

## 12.3.2 QP-nano 中的临界区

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

