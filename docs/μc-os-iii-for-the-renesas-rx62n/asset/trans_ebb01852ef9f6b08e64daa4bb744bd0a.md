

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

