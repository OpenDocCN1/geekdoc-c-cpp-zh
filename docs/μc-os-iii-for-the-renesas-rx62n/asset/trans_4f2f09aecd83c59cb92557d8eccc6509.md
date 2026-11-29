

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

