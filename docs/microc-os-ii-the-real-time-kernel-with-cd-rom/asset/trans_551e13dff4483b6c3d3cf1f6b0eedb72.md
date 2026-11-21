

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

