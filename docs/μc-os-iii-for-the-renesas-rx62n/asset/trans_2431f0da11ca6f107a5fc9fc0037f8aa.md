

## NOTES/WARNINGS

- 堆栈必须使用 CPU_STK 类型声明。
- 任务必须始终调用 µC/OS-III 提供的某项服务，以等待时间到期、挂起任务或等待对象（等待消息队列、事件标志、互斥量、信号量、信号或直接发送到任务的消息）。这样可以让其他任务获得 CPU 控制权。
- 不要使用任务优先级 0、1、OS_PRIO_MAX-2 和 OS_PRIO_MAX-1，因为它们被 µC/OS-III 保留使用。

## EXAMPLE

OSTaskCreate() 可以从 main()（在 C 中）或先前创建的任务中调用。

```c
OS_TCB  MyTaskTCB;                                /* (1) Storage for task's TCB   */
CPU_STK MyTaskStk[200];

void  MyTask (void *p_arg)                        /* (3) The address of the task is its name   */
{
    while (DEF_ON) {                              /* Wait for an event   */
        /* My task body   */
    }
}

void  SomeCode (void)
{
    OS_ERR  err;
    ;
    OSTaskCreate((OS_TCB     *)&MyTaskTCB,        /* (1) Address of TCB assigned to the task   */
                 (CPU_CHAR   *)"My Task",         /* (2) Name you want to give the task        */
                 (OS_TASK_PTR )MyTask,            /* (3) Address of the task itself            */
                 (void      *)0,                  /* (4) "p_arg" is not used                   */
                 (OS_PRIO     )12,                /* (5) Priority you want to assign to the task   */
                 (CPU_STK    *)&MyTaskStk[0],     /* (6) Base address of task's stack          */
                 (CPU_STK_SIZE)10,                /* (7) Watermark limit for stack growth      */
                 (CPU_STK_SIZE)200,               /* (8) Stack size in number of CPU_STK elements  */
                 (OS_MSG_QTY  )5,                 /* (9) Size of task message queue            */
                 (OS_TICK     )10,                /* (10) Time quanta (in number of ticks)     */
                 (void      *)0,                  /* (11) Extension pointer is not used        */
                 (OS_OPT      )(OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR), /* (12) Options    */
                 (OS_ERR     *)&err);             /* (13) Error code                           */
    ;
    /* Check "err"   */
    ;
}
```

- (1) 要创建任务，需为 TCB 分配存储空间，并将指向该 TCB 的指针传递给 OSTaskCreate()。

- (2) 通过传递指向 ASCII 字符串的指针为任务分配 ASCII 名称。ASCII 字符串可以分配在代码空间（即 ROM）或数据空间（即 RAM）。无论哪种情况，都假设代码可以访问该内存。

- (3) 将任务的地址传递给 OSTaskCreate()。在 C 语言中，函数的地址即函数名。

- (4) 要向 MyTask() 提供附加数据，只需传递指向该数据的指针。在此示例中，MyTask() 不需要此类数据，因此传递了一个 NULL 指针。

- (5) 用户必须为任务分配优先级。优先级指定了该任务相对于其他任务的重要性。较低的优先级值表示较高的优先级。优先级 0 是保留给内部任务的最高优先级，可指定的优先级最高可达 OS_PRIO_MAX-2（参见 OS_CFG.H）。请注意，OS_PRIO_MAX-1 也保留给内部任务（即空闲任务）。

- (6) 下一个参数指定任务堆栈的“基地址”。在此示例中，它只是数组 MyTaskStk[] 的基地址。请注意，也可以直接指定数组名。我更喜欢通过编写 &MyTaskStk[0] 来明确表达。

- (7) 设置堆栈增长的水位线限制。如果处理器移植未使用此字段，则将此值设置为 0。

- (8) µC/OS-III 还需要知道任务的堆栈大小。这样 µC/OS-III 就可以在运行时执行堆栈检查。

- (9) µC/OS-III 允许任务或 ISR 直接向任务发送消息。此参数指定该任务可以接收多少条此类消息。

- (10) 此参数指定该任务在 µC/OS-III 强制 CPU 离开该任务并运行同优先级的下一个任务（如果有多个同优先级任务就绪）之前，在 CPU 上运行的时间（以滴答数计）。

- (11) µC/OS-III 允许用户通过传递指向可能包含任务附加信息的内存位置的指针来“扩展” TCB 的功能。例如，可能存在支持浮点运算的 CPU，用户在上下文切换期间可能需要保存浮点寄存器。此指针可以指向这些寄存器的存储区域。

- (12) 创建任务时，必须指定选项。具体来说，这些选项包括：任务创建时是否清空任务堆栈（即填充 0x00）（`OS_OPT_TASK_STK_CLR`）、是否允许 µC/OS-III 检查堆栈使用情况（`OS_OPT_TASK_STK_CHK`）、CPU 是否支持浮点运算，以及任务是否会使用浮点寄存器并因此需要在上下文切换期间保存和恢复它们（`OS_OPT_TASK_SAVE_FP`）。选项是可叠加的。

- (13) µC/OS-III 的大多数服务都会返回一个指示调用结果的错误代码。错误代码始终作为指向 `OS_ERR` 类型变量的指针返回。用户必须在调用 `OSTaskCreate()` 之前为此变量分配存储空间。顺便说一句，指向错误变量的指针始终是最后一个参数，这使其易于记忆。

- (14) 强烈建议用户在调用 µC/OS-III 函数时始终检查错误代码。如果调用成功，错误代码始终为 `OS_ERR_NONE`。如果调用不成功，返回的代码将指示失败原因（参见 OS.H 中的 `OS_ERR_???`）。

## A-59 OSTaskCreateHook()

```c
void OSTaskCreateHook (OS_TCB *p_tcb)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_cpu_c.c | 仅 OSTaskCreate() | N/A |

此函数由 OSTaskCreate() 在将任务添加到就绪列表之前调用。调用 OSTaskCreateHook() 时，假设所有 OS_TCB 字段均已初始化。OSTaskCreateHook() 在初始化 OS_TCB 字段并为任务设置堆栈帧后调用，在任务被放入就绪列表之前。

OSTaskCreateHook() 是 CPU 移植代码的一部分，此函数*不得*由应用程序代码调用。OSTaskCreateHook() 实际上由 µC/OS-III 移植开发者使用。

使用此钩子来初始化和存储浮点寄存器、MMU 寄存器或任何可与任务关联的其他内容的内容。通常，将此附加信息存储在应用程序分配的内存中。

### ARGUMENTS

- p_tcb 是指向正在创建的任务的 TCB 的指针。请注意，OS_TCB 已由 OSTaskCreate() 验证，并在调用 OSTaskCreateHook() 时保证不是 NULL 指针。

### RETURNED VALUE

无

### NOTES/WARNINGS

不要从应用程序调用此函数。

## EXAMPLE

下面的代码调用了应用程序程序员可以定义的应用程序特定钩子。用户可以简单地将 `OS_AppTaskCreateHookPtr` 的值设置为指向所需的钩子函数，如示例所示。`OSTaskCreate()` 调用 `OSTaskCreateHook()`，后者又通过 `OS_AppTaskCreateHookPtr` 调用 `App_OS_TaskCreateHook()`。可以看出，调用时，应用程序钩子会收到新创建任务的 OS_TCB 地址。

```c
void App_OS_TaskCreateHook (OS_TCB *p_tcb)    /* OS_APP_HOOKS.C    */
{
    /* Your code goes here! */
}

void App_OS_SetAllHooks (void)            /* OS_APP_HOOKS    */
{
    CPU_SR_ALLOC();

    CPU_CRITICAL_ENTER();
    :
    OS_AppTaskCreateHookPtr = App_OS_TaskCreateHook;
    ;
    CPU_CRITICAL_EXIT();
}

void  OSTaskCreateHook (OS_TCB *p_tcb)    /* OS_CPU_C.C    */
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppTaskCreateHookPtr != (OS_APP_HOOK_TCB)0) {    /* Call application hook */
        (*OS_AppTaskCreateHookPtr)(p_tcb);
    }
#endif
}

