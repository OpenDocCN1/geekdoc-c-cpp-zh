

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

