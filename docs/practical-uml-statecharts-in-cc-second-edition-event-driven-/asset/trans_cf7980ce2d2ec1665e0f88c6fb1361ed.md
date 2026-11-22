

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

