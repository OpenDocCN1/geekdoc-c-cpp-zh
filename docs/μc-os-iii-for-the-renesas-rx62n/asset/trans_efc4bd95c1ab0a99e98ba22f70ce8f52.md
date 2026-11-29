

OS_ERR_TASK_SUSPEND_IDLE 如果尝试挂起空闲任务。这是不允许的，因为空闲任务必须始终存在。

OS_ERR_TASK_SUSPEND_INT_HANDLER 如果尝试挂起 ISR 处理程序任务。这是不允许的，因为 ISR 处理程序任务是 µC/OS-III 的内部任务。

### 返回值
无

### 注意/警告
- OSTaskSuspend() 和 OSTaskResume() 必须成对使用。
- 挂起的任务只能由 OSTaskResume() 恢复。

### 示例

```
void  TaskX (void *p_arg)
{
    OS_ERR  err;

    (void)&p_arg;
    while (DEF_ON) {
        :
        :
        OSTaskSuspend((OS_TCB *)0,
                      &err);              /* 挂起当前任务 */
        /* 检查 "err"                  */
        :
    }
}
```

## A-77 OSTaskSwHook()

```
void OSTaskSwHook (void)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_cpu_c.c | OSTaskSw() 或 OSIntCtxSw() | N/A |

OSTaskSwHook() 始终由 OSTaskSw() 或 OSIntCtxSw() 调用（参见 OS_CPU_A.ASM），就在将 CPU 寄存器保存到被切出的任务之后。当 µC/OS-III 执行上下文切换时，此钩子函数允许移植开发人员执行其他操作（如需要）。

在调用 OSTaskSwHook() 之前，OSTCBCurPtr 被设置为指向被切出任务的 OS_TCB，而 OSTCBHighRdyPtr 指向即将切入的新任务的 OS_TCB。

下面示例中显示的代码应包含在 OSTaskSwHook() 的所有实现中，并用于性能测量。此代码使用 C 语言编写以确保可移植性。

### 参数
无

### 返回值
无

### 注意/警告
无

### 示例

下面的代码调用了应用程序员可以定义的应用程序特定钩子。用户只需将 OS_AppTaskSwHookPtr 的值设置为指向所需的钩子函数。当 µC/OS-III 执行上下文切换时，它会调用 OSTaskSwHook()，后者又通过 OS_AppTaskSwHookPtr 调用 App_OS_TaskSwHook()。

```
void App_OS_TaskSwHook (void)            /* OS_APP_HOOKS.C     */
{
    /* 你的代码放在这里！ */
}

void App_OS_SetAllHooks (void)         /* OS_APP_HOOKS.C     */
{
    CPU_SR_ALLOC();
    CPU_CRITICAL_ENTER();
    :
    OS_AppTaskSwHookPtr = App_OS_TaskSwHook;
    :
    CPU_CRITICAL_EXIT();
}
```

```c
void OSTaskSwHook (void)           /* OS_CPU_C.C     */
{
#if OS_CPU_HOOKS_PROFILE_EN > 0u
    CPU_TS      ts;
#endif

#if defined( CPU_CFG_TS_MEAS_INF_DIS_EN )
    CPU_TS      int_dis_time;
#endif

#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppTaskSwHookPtr != (OS_APP_HOOK_VOID)0) {
        (*OS_AppTaskSwHookPtr)();
    }
#endif

#if OS_CFG_TASK_PROFILE_EN > 0u
    ts = OS_TS_GET();
    if (OSTCBHighRdyPtr != OSTCBCurPtr) {
        OSTCBCurPtr->CyclesDelta   = ts - OSTCBCurPtr->CyclesStart;
        OSTCBCurPtr->CyclesTotal   = OSTCBCurPtr->CyclesTotal + OSTCBCurPtr->CyclesDelta;
    }
    OSTCBCurPtr->CyclesStart   = ts;
#endif

#if defined( CPU_CFG_INT_DIS_MEAS_EN )
    int_dis_time = CPU_IntDisMeasMaxCurReset();
    if (int_dis_time > OSTCBCurPtr->IntDisTimeMax) {
        OSTCBCurPtr->IntDisTimeMax = int_dis_time;
    }
#endif

#if OS_CFG_SCHED_LOCK_TIME_MEAS_EN > 0u
    if (OSSchedLockTimeMaxCur > OSTCBCurPtr->SchedLockTimeMax) {
        OSTCBCurPtr->SchedLockTimeMax = OSSchedLockTimeMaxCur;
        OSSchedLockTimeMaxCur         = (CPU_TS)0;
    }
#endif
}
```

## A-78 OSTaskTimeQuantaSet()

```
void  OSTaskTimeQuantaSet( OS_TCB  *p_tcb,
               OS_TICK  time_quanta,
               OS_ERR  *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_TASK.C | 仅任务 | OS_CFG_SCHED_ROUND_ROBIN_EN |

OSTaskTimeQuantaSet() 用于更改在时间片方式下运行多个相同优先级任务时分配给任务的时间量。

### 参数

p_tcb 是指向正在设置时间片的任务的 TCB 的指针。NULL 指针表示用户正在更改调用任务的时间片。

time_quanta 指定当 uC/OS-III 在相同优先级任务之间进行时间片切换时，任务将运行的时间量（以滴答数为单位）。指定 0 表示在调用函数 OSSchedRoundRobinCfg() 时将使用指定的默认时间，或者如果从未调用过 OSSchedRoundRobinCfg()，则为 OS_CFG_TICK_RATE_HZ / 10。

不要为该参数指定“大”值，因为这意味着当多个任务在相同优先级处于就绪状态时，任务将执行该量的时间。时间片的概念是允许其他相同优先级的任务有机会运行。典型的时间片周期应约为 10 ms。值过小会导致更多开销，因为会增加上下文切换次数。

p_err 是指向将包含此函数返回的错误代码的变量的指针。

OS_ERR_NONE 如果调用成功且任务的时间片已更改。

OS_ERR_SET_ISR 如果从 ISR 中调用此函数。

### 返回值
无

### 注意/警告
不要为 time_quanta 指定大值。

### 示例

```
void TaskX (void *p_arg)
{
    OS_ERR  err;

    while (DEF_ON) {
        :
        OSTaskTimeQuantaSet((OS_TCB *)0,
                            OS_CPU_TICK_RATE_HZ / 4,
                            &err);
        /* 检查 "err" */
        :
    }
}
```

## A-79 OSTickISR()

```
void OSTickISR (void)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| OS_CPU_A.ASM | 时钟中断 | N/A |

OSTickISR() 由时钟中断调用，该函数通常使用汇编语言编写。但是，这取决于处理器如何处理中断。（参见第 9 章“中断管理”，第 165 页）。

### 参数
无

### 返回值
无

### 注意/警告
无

### 示例

下面的代码指示如何编写 OSTickISR()，如果所有中断都向量到一个公共位置，并且中断处理程序仅调用 OSTickISR()。如所示，此代码可以完全使用 C 语言编写，并可以放置在 µC/OS-III 移植的 OS_CPU_C.C 中，或放置在板级支持包（BSP.C）中，并可由使用相同 BSP 的应用程序重用。

```
void OSTickISR (void)
{
   Clear the tick interrupt;
   OSTimeTick();
}
```

下面的伪代码显示如何编写 `OSTickISR()`，如果每个中断直接向量到其自身的中断处理程序。在这种情况下，代码将使用汇编语言编写，并放置在 µC/OS-III 移植的 `OS_CPU_A.ASM` 中，或放置在板级支持包（BSP.C）中。

```
void OSTickISR (void)
{
    Save all the CPU registers onto the current task's stack;
    if (OSIntNestingCtr == 0) {
        OSTCBCurPtr->StkPtr = SP;
    }
    OSIntNestingCtr++;
    Clear the tick interrupt;
    OSTimeTick();
    OSIntExit();
    Restore the CPU registers from the stack;
    Return from interrupt;
}
```

## A-80 OSTimeDly()

```
void OSTimeDly( OS_TICK dly,
 OS_OPT opt,
 OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_time.c | 仅任务 | N/A |

OSTimeDly() 允许任务延迟自身整数个时钟滴答。延迟可以是相对的（从当前时间延迟）、周期性的（在固定间隔发生延迟）或绝对的（延迟直到达到某个时间）。

在相对模式下，当时钟滴答数大于零时，总是会发生重新调度。延迟为 0 表示任务未被延迟，OSTimeDly() 会立即返回给调用者。

在周期模式下，必须指定非零周期，否则函数将立即返回并带有适当的错误代码。周期以 "滴答" 数指定。

在绝对模式下，由于所有延迟值都有效，因此总是会发生重新调度。

实际延迟时间取决于滴答率（参见 OS_CFG_TICK_RATE_HZ）。

### 参数

dly 是以时钟滴答数表示的所需延迟。根据 opt 字段的值，延迟可以是相对的或绝对的。

相对延迟意味着延迟是从 "当前时间 + dly" 开始的。

周期延迟意味着周期（以滴答数为单位）。

绝对延迟意味着当 OSTaskTickCtr 达到 dly 指定的值时，任务将唤醒。

