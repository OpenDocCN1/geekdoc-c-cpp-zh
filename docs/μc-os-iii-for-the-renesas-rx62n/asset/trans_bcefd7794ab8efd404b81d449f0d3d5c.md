

| 代码 | 描述 |
| :--- | :--- |
| OS_ERR_NONE | 调用成功。 |
| OS_ERR_PTR_INVALID | 如果 p_free 或 p_used 为 NULL 指针。 |
| OS_ERR_TASK_NOT_EXIST | 如果任务的堆栈指针为 NULL 指针。 |
| OS_ERR_TASK_OPT | 如果在创建要检查的任务时未指定 OS_OPT_TASK_STK_CHK。 |
| OS_ERR_TASK_STK_CHK_ISR | 如果从 ISR 中调用此函数。 |

### 返回值

无

### 注意/警告

- 此任务的执行时间取决于任务堆栈的大小。

- 应用程序可以通过将 *p_free 和 *p_used 的值相加来确定任务堆栈的总空间（以字节数为单位）。

- 必须声明 #define CPU_CFG_STK_GROWTH（通常来自 OS_CPU.H）。当此 #define 设置为 CPU_STK_GROWTH_IO_TO_HI 时，堆栈从低内存向高内存增长。当此 #define 设置为 CPU_STK_GROWTH_HI_TO_IO 时，堆栈从高内存向低内存增长。

### 示例

```
OS_TCB MyTaskTCB;

void Task (void *p_arg)
{
    OS_ERR      err;
    CPU_STK_SIZE n_free;
    CPU_STK_SIZE n_used;

    (void)&p_arg;

    while (DEF_ON) {
        :

        OSTaskStkChk(&MyTaskTCB,
                     &n_free,
                     &n_used,
                     &err);
        /* Check "err" */
        :
    }
}
```

## A-75 OSTaskStkInit()

```
void OSTaskStkInit( OS_TASK_PTR   p_task,
                 void             *p_arg,
                 CPU_STK          *p_stk_base,
                 CPU_STK          *p_stk_limit,
                 CPU_STK_SIZE     stk_size,
                 OS_OPT           opt);
```

| 文件 | 调用来源 | 启用代码 |
| :--- | :--- | :--- |
| os_cpu_c.c | 仅 OSTaskCreate() | N/A |

此函数由 OSTaskCreate() 调用，用于设置正在创建的任务的堆栈帧。通常，堆栈帧看起来就像刚刚发生过中断，并且所有 CPU 寄存器都已压入任务的堆栈。CPU 寄存器的堆叠顺序非常特定于 CPU。

OSTaskStkInit() 是 CPU 移植代码的一部分，此函数不得由应用程序代码调用。OSTaskStkInit() 实际上由 µC/OS-III 移植开发者定义。

### 参数

p_task 是正在创建的任务的地址（请参见下面的 MyTask）。任务必须按以下方式声明：

```
void  MyTask (void *p_arg)
{
    /* Do something with "p_arg" (optional) */

    while (DEF_ON) {      /* Wait for an event to occur */
        /* Do some work */
    }
}
```

或者，

```
void MyTask (void *p_arg)
{
    OS_ERR err;

    /* Do something with "p_arg" (optional) */
    /* Do some work */

    OSTaskDel((OS_CB *)0,
              &err);
}
```

`p_arg` 是任务首次启动时任务将接收的参数（请参见上面的代码）。

`p_stk_base` 是任务堆栈的基地址。这通常是为任务堆栈保留的存储区域的最低地址。换句话说，如果按以下方式声明任务的堆栈：

```
CPU_STK  MyTaskStk[100];
```

`OSTaskCreate()` 将 `&MyTaskStk[0]` 传递给 `p_stk_base`。

`p_stk_limit` 是任务堆栈限制水位线的地址。此指针是传递给 `OSTaskCreate()` 的同一指针。

`stk_size` 是任务堆栈的大小，以 `CPU_STK` 元素的数量计。在上面的示例中，堆栈大小为 100。

`opt` 是传递给 `OSTaskCreate()` 的选项，用于正在创建的任务。

### 返回值

初始化任务堆栈后的新堆栈顶部。OSTaskStkInit() 将在任务堆栈上放置值，并返回任务的堆栈指针的新指针。返回的值非常特定于处理器。对于某些处理器，返回的值将指向堆栈上放置的最后一个值，而对于其他处理器，返回的值将指向下一个空闲堆栈条目。

### 注意/警告

> 不要从应用程序中调用此函数。

### 示例

以下伪代码显示了此函数执行的典型步骤。请参阅现有的 µC/OS-III 移植以获取示例。此处假设堆栈从高内存向低内存增长。

```
CPU_STK *OSTaskStkInit (OS_TASK_PTR p_task,
 void *p_arg,
 CPU_STK *p_stk_base,
 CPU_STK *p_stk_limit,
 CPU_STK_SIZE stk_size,
 OS_OPT opt)
{
 CPU_STK *p_stk;

 p_stk = &p_stk_base[stk_size - 1u]; (1)
 *p_stk-- = Initialize the stack as if an interrupt just occurred; (2)
 return (p_stk); (3)
}
```

- (1) p_stk 设置为堆栈顶部。假设堆栈从高内存位置向低内存位置增长。如果 CPU 的堆栈从低内存位置向高内存位置增长，用户只需将 p_stk 设置为指向基地址。然而，这也意味着需要以相反方向初始化堆栈帧。

- (2) 使用与中断服务例程 (ISR) 在 ISR 开头保存寄存器时相同的堆叠顺序，将 CPU 寄存器存储到堆栈上。堆栈上寄存器内容的值通常不重要。但是，有些值是关键的。具体来说，将任务的地址放在堆栈帧的适当位置，并且可能需要加载 CPU 寄存器的值，并可能在其中一个 CPU 寄存器中传递 p_arg 的值。最后，如果任务错误地返回，最好将 OS_TaskReturn() 的地址放在堆栈帧的适当位置。这确保有故障的返回任务会被 µC/OS-III 拦截。

- (3) 最后，返回新堆栈帧顶部的堆栈指针值。某些处理器指向最后存储的位置，而其他处理器指向下一个空位置。请查阅处理器文档，以便返回值指向正确的位置。

以下是一个完整示例，展示了 `OSTaskCreate()` 如何使用正确的参数调用 `OSTaskStkInit()`。

```
CPU_STK  MyTaskStk[100];
OS_TCB   MyTaskTCB;

void  MyTask (void *p_arg)
{
    /* Do something with "p_arg" (optional) */
}

void  main (void)
{
    OS_ERR  err;

    OSInit(&err);
    /* Check "err" */

    OSTaskCreate(
                 (OS_TCB     ) &MyTaskTCB,
                 (CPU_CHAR   ) "My Task",
                 (OS_TASK_PTR ) MyTask,
                 (void       ) 0,      /* "p_arg"     of OSTaskStkInit() */
                 (OS_PRIO    ) 10,     /* "prio"       of OSTaskStkInit() */
                 (CPU_STK   )&MyTaskStk[0], /* "p_stk_base" of OSTaskStkInit() */
                 (CPU_STK_SIZE) 10,    /* "p_stk_limit" of OSTaskStkInit() */
                 (CPU_STK_SIZE) 100,   /* "stk_size"    of OSTaskStkInit() */
                 (OS_MSG_QTY  ) 0,
                 (OS_TICK     ) 0,
                 (void       ) 0,
                 (OS_OPT      )(OS_OPT_TASK_STK_CLR | OS_OPT_TASK_STK_CHK), /* "opt" */
                 (OS_ERR     *)&err);
    /* Check "err" */

    OSStart(&err);
    /* Check "err" */
}
```

## A-76 OSTaskSuspend()

```
void  OSTaskSuspend (OS_TCB  *p_tcb,
                    OS_ERR  *p_err)
```

| 文件 | 调用来源 | 启用代码 |
| :--- | :--- | :--- |
| OS_TASK.C | 仅任务 | OS_CFG_TASK_SUSPEND_EN |

OSTaskSuspend() 无条件挂起（或阻塞）任务的执行。调用任务可以通过为 p_tcb 指定 NULL 指针，或者简单地传递其 OS_TCB 的地址来挂起。在这种情况下，另一个任务需要恢复被挂起的任务。如果当前任务被挂起，则会发生重新调度，µC/OS-III 将运行下一个最高优先级的就绪任务。恢复被挂起任务的唯一方法是调用 OSTaskResume()。

任务挂起是累加的，这意味着如果被挂起的任务被延迟直到 n 个时钟滴答过期，则只有在时间过期且挂起被移除时，任务才会恢复。此外，如果被挂起的任务正在等待信号量且信号量被发出，则该任务将从信号量等待列表中移除（如果它是等待信号量的最高优先级任务），但直到挂起被移除后才会恢复执行。

用户可以通过调用 OSTaskSuspend() 来“嵌套”挂起任务，因此调用 OSTaskResume() 相同次数以恢复任务非常重要。如果挂起任务五次，则需要对同一任务取消挂起五次以移除任务的挂起。

### 参数

**p_tcb** 是用户正在挂起的任务的 TCB 的指针。NULL 指针表示挂起调用任务。

**p_err** 是指向将包含此函数返回的错误代码的变量的指针。

- **OS_ERR_NONE** 如果调用成功且所需任务已被挂起。

- **OS_ERR_TASK_SUSPEND_ISR** 如果从 ISR 中调用此函数。

