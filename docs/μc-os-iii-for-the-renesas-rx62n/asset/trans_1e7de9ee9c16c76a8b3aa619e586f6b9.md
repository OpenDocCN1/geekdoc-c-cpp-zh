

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

