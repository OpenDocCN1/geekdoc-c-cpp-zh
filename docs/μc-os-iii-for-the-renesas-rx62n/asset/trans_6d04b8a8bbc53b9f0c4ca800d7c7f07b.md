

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

## 第 19 章 运行时统计

µC/OS-III 执行大量运行时统计，这些统计可以由内核感知调试器和/或 µC/Probe 显示。具体来说，可以确定上下文切换总数、最大中断禁用时间、最大调度器锁定时间、CPU 使用率、每个任务使用的堆栈空间、µC/OS-III 使用的 RAM 以及更多内容。

没有其他实时内核能提供像 µC/OS-III 这样多的运行时信息。在调试期间，这些信息非常有用，因为它能让人了解应用程序运行得如何以及正在使用哪些资源。

µC/OS-III 还提供关于系统配置的信息。具体来说，是 µC/OS-III 使用的 RAM 数量，包括所有内部变量和任务堆栈。

本章中描述的 µC/OS-III 变量应仅供显示，切勿更改。

### 19-1 常规统计 – 运行时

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

