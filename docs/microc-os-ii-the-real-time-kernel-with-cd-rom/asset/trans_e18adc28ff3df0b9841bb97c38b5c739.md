

## 图 5.1 延时分辨率。

![](img/48effe1f78ef38c2e815fdb3029fd137_176_0.png)

- F5.1(1) 每 10ms 发生一次时钟中断。
- F5.1(2) 假设您没有在处理其他中断，并且已启用中断，则会调用时钟 ISR。
- F5.1(3) 您可能有几个高优先级任务（HPT）在等待时间到期，因此它们将随即执行。
- F5.1(4) 随后执行图 5.1 中所示的低优先级任务（LPT），并在完成时于所示时刻调用 OSTimeDly(1)。μC/OS-II 将任务挂起，直到下一个时钟滴答。
- F5.1(5)
- F5.1(6) 当下一个时钟滴答到达时，时钟 ISR 执行，但此时没有 HPT 需要执行，μC/OS-II 执行延时一个滴答的任务。如您所见，该任务实际延时少于一个滴答！在负载较重的系统上，任务可以在时钟滴答发生前几十微秒调用 OSTimeDly(1)，因此延时几乎没有延迟，因为任务会立即被重新调度。如果您的应用程序必须至少延时一个滴答，则必须调用 OSTimeDly(2)，从而指定两个滴答的延时。

## 5.01 延迟任务，OSTimeDlyHMSM()

OSTimeDly() 是一个非常有用的函数，但您的应用程序需要知道以滴答为单位的时间。您可以使用全局 #define 常量 OS_TICKS_PER_SEC（参见 OS_CFG.H）通过声明一些 #define 来将时间转换为滴答，如下所示：

```
#define OS_TIME_100MS (INT16U)((INT32U)OS_TICKS_PER_SEC * 100L / 1000L)
#define OS_TIME_500MS (INT16U)((INT32U)OS_TICKS_PER_SEC * 500L / 1000L)
#define OS_TIME_2S (INT16U)(OS_TICKS_PER_SEC * 2)
```

但是，此过程有些笨拙。我添加了 OSTimeDlyHMSM() 函数，以便您可以以小时（H）、分钟（M）、秒（S）和毫秒（ms）指定时间，这更自然。与调用 OSTimeDly() 类似，调用此函数会导致上下文切换，并强制 μC/OS-II 执行下一个就绪的最高优先级任务。调用 OSTimeDlyHMSM() 的任务在指定时间到期，或另一任务通过调用 OSTimeDlyResume() 取消延时时，即变为就绪状态[参见第 5.02 节，“恢复延迟任务，OSTimeDlyResume()”]。同样，该任务只有在再次成为最高优先级任务时才会运行。清单 5.2 显示了 OSTimeDlyHMSM() 的代码。如您所见，您的应用程序通过提供小时、分钟、秒和毫秒的延时来调用此函数。实际上，您应避免长时间延迟任务，因为从任务获取一些反馈活动（例如递增计数器或闪烁 LED）始终是个好主意。但是，如果您确实需要长延时，μC/OS-II 可以将任务延迟 256 小时（接近 11 天）。

## 清单 5.2 OSTimeDlyHMSM()。

```
INT8U OSTimeDlyHMSM (INT8U hours, INT8U minutes, INT8U seconds, INT16U milli)
{
    INT32U ticks;
    INT16U loops;

    if (hours > 0 || minutes > 0 || seconds > 0 || milli > 0) { (1)
        if (minutes > 59) {
            return (OS_TIME_INVALID_MINUTES);
        }
        if (seconds > 59) {
            return (OS_TIME_INVALID_SECONDS);
        }
        if (milli > 999) {
            return (OS_TIME_INVALID_MILLI);
        }
    }

    ticks = (INT32U)hours * 3600L * OS_TICKS_PER_SEC (2)
+ (INT32U)minutes * 60L * OS_TICKS_PER_SEC
+ (INT32U)seconds * OS_TICKS_PER_SEC
+ OS_TICKS_PER_SEC * ((INT32U)milli
+ 500L / OS_TICKS_PER_SEC) / 1000L; (3)
loops = ticks / 65536L; (4)
ticks = ticks % 65536L; (5)
OSTimeDly(ticks); (6)
while (loops > 0) { (7)
OSTimeDly(32768); (8)
OSTimeDly(32768);
loops--;
}
return (OS_NO_ERR);
}
return (OS_TIME_ZERO_DLY); (9)
}
```

- L5.2(1) OSTimeDlyHMSM() 首先检查您为其参数指定了有效值。

- L5.2(9) 与 OSTimeDly() 类似，如果您未指定延时，OSTimeDlyHMSM() 将退出。

由于 μC/OS-II 只了解滴答，因此总滴答数是根据指定时间计算的。清单 5.2 所示的代码显然效率不高。我只是以这种方式展示了方程，以便您可以看到总滴答数是如何计算的。实际代码会高效地考虑 OS_TICKS_PER_SEC。

- L5.2(3) 方程的这一部分根据指定的毫秒数确定滴答数，并四舍五入到最近的滴答。值 500/OS_TICKS_PER_SEC 基本上对应于 0.5 个滴答转换为毫秒。例如，如果滴答率（OS_TICKS_PER_SEC）设置为 100Hz（10ms），则 4ms 的延时将导致无延时！5ms 的延时将导致 10ms 的延时，以此类推。

- L5.2(4)

- L5.2(5) μC/OS-II 仅支持最多 65,535 个滴答的延时。为了支持更长的延时（通过 L5.2(2) 获得），OSTimeDlyHMSM() 确定需要多次延时超过 65,535 个滴答，以及剩余的滴答数。例如，如果 OS_TICKS_PER_SEC 为 100，且您想要 15 分钟的延时，则 OSTimeDlyHMSM() 需要延时 15 x 60 x 100 = 90,000 个滴答。此延时被分解为两个 32,768 滴答的延时和一个 24,464 滴答的延时（因为您不能延时 65,536 个滴答，只能延时 65,535 个）。

- L5.2(6)

- L5.2(7)

- L5.2(8) 在这种情况下，OSTimeDlyHMSM() 先处理余数，然后处理超过 65,535 的次数（即两个 32,768 滴答的延时）。

由于 OSTimeDlyHMSM() 的实现方式，您无法恢复（参见第 5.02 节，“恢复延迟任务，OSTimeDlyResume()”）调用 OSTimeDlyHMSM() 且总时间超过 65,535 个时钟滴答的任务。换句话说，如果时钟滴答以 100Hz 运行，您无法恢复调用 OSTimeDlyHMSM(0, 10, 55, 350) 或更高值的延迟任务。

## 5.02 恢复延迟任务，OSTimeDlyResume()

与等待时间到期不同，延迟任务可以由另一任务取消延时而变为就绪状态。此操作通过调用 OSTimeDlyResume() 并指定要恢复的任务的优先级来完成。事实上，OSTimeDlyResume() 还可以恢复正在等待事件的任务（参见第 7 至 11 章），尽管不建议执行此操作。在这种情况下，挂起在事件上的任务认为等待事件超时。OSTimeDlyResume() 的代码如清单 5.3 所示。

## 清单 5.3 恢复延迟任务。

```
INT8U OSTimeDlyResume (INT8U prio)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_TCB    *ptcb;

    if (prio >= OS_LOWEST_PRIO) {
        return (OS_PRIO_INVALID);
    }

    OS_ENTER_CRITICAL();
    ptcb = (OS_TCB *)OSTCBPrioTbl[prio];
    if (ptcb != (OS_TCB *)0) {
        if (ptcb->OSTCBDly == 0) {
            ptcb->OSTCBDly = 0;
            if ((ptcb->OSTCBStat & OS_STAT_SUSPEND) == OS_STAT_RDY) {
                OSRdyGrp
                |= ptcb->OSTCBBitY;
                OSRdyTbl[ptcb->OSTCBY] |= ptcb->OSTCBBitX;
                OS_EXIT_CRITICAL();
                OS_Sched();
            } else {
                OS_EXIT_CRITICAL();
            }
            return (OS_NO_ERR);
        } else {
            OS_EXIT_CRITICAL();
            return (OS_TIME_NOT_DLY);
        }
    }

    OS_EXIT_CRITICAL();
    return (OS_TASK_NOT_EXIST);
}
```

- L5.3(1) OSTimeDlyResume() 首先确保任务具有有效优先级。

- L5.3(2) 接下来，OSTimeDlyResume() 验证要恢复的任务确实存在。

- L5.3(3) 如果任务存在，OSTimeDlyResume() 会检查任务是否正在等待时间到期。每当 OS_TCB 字段 .OSTCBDly 包含非零值时，任务即正在等待时间到期，因为该任务调用了 OSTimeDly()、OSTimeDlyHMSM() 或后续章节中描述的任何 PEND 函数。

- L5.3(4) 随后通过将 .OSTCBDly 强制设为 0 来取消延时。

- L5.3(5) 延迟任务也可能已被挂起；因此，仅当任务未被挂起时，才会使其变为就绪状态。

- L5.3(6) 当满足上述条件时，任务会被放入就绪列表。

- L5.3(7) 此时，OSTimeDlyResume() 调用调度程序，以查看恢复的任务是否比当前任务具有更高优先级，从而导致上下文切换。

请注意，任务还可以通过等待带超时的信号量、互斥量、事件标志、邮箱或队列来自行延时（参见第 7 至 11 章）。您可以通过分别向信号量、互斥量、事件标志、邮箱或队列发布来恢复此类任务。此场景的唯一问题是，它要求您分配一个事件控制块（参见第 6.00 节，“将任务放入 ECB 等待列表”），因此您的应用程序会多消耗一点 RAM。

## 5.03 系统时间，OSTimeGet() 和 OSTimeSet()

每当发生时钟滴答时，μC/OS-II 都会递增一个 32 位计数器。当您通过调用 OSStart() 启动多任务时，此计数器从零开始，并在 4,294,967,295 个滴答后溢出。在 100Hz 的滴答率下，此 32 位计数器每 497 天溢出一次。您可以通过调用 OSTimeGet() 获取此计数器的当前值。您也可以通过调用 OSTimeSet() 更改计数器的值。两个函数的代码如清单 5.4 所示。请注意，在访问 OSTime 时会禁用中断，因为在大多数 8 位处理器上，递增和复制 32 位值需要多条指令，这些指令必须被视为不可分割。

## 清单 5.4 获取和设置系统时间。

```
INT32U OSTimeGet (void)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    INT32U ticks;

    OS_ENTER_CRITICAL();
    ticks = OSTime;
    OS_EXIT_CRITICAL();
    return (ticks);
}
```

