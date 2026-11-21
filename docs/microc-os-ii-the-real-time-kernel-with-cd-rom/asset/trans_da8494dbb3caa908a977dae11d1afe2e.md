

### 清单 4.13 OSTaskDelReq()。（续）

```c
if (prio >= OS_LOWEST_PRIO && prio != OS_PRIO_SELF) {
    return (OS_PRIO_INVALID);
}
#endif
if (prio == OS_PRIO_SELF) {
    OS_ENTER_CRITICAL();
    stat = OSTCBCur->OSTCBDelReq;
    OS_EXIT_CRITICAL();
    return (stat);
}
OS_ENTER_CRITICAL();
ptcb = OSTCBPrioTbl[prio];
if (ptcb != (OS_TCB *)0) {
    ptcb->OSTCBDelReq = OS_TASK_DEL_REQ;
    err = OS_NO_ERR;
} else {
    err = OS_TASK_NOT_EXIST;
}
OS_EXIT_CRITICAL();
return (err);
}
```

- L4.13(1) 首先，OSTaskDelReq() 在调用者请求删除空闲任务时通知调用者。
- L4.13(2) 接下来，它必须确保调用者并未试图请求删除无效优先级。
- L4.13(3) 如果调用者即为要删除的任务，则返回存储在 OS_TCB 中的标志。
- L4.13(4)
- L4.13(5) 如果你指定了一个优先级不为 OS_PRIO_SELF 且该任务存在的任务，OSTaskDelReq() 会为该任务设置内部标志。
- L4.13(6) 如果任务不存在，OSTaskDelReq() 返回 OS_TASK_NOT_EXIST 以指示该任务必定已自行删除。

## 4.06 更改任务优先级，OSTaskChangePrio()

创建任务时，你会为任务分配一个优先级。在运行时，你可以通过调用 OSTaskChangePrio() 来更改任意任务的优先级。换句话说，µC/OS-II 允许你动态更改优先级。OSTaskChangePrio() 的代码如清单 4.14 所示。

### 清单 4.14 OSTaskChangePrio()。

```c
INT8U OSTaskChangePrio (INT8U oldprio, INT8U newprio)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif

#if OS_EVENT_EN > 0
OS_EVENT *pevent;
#endif

OS_TCB *ptcb;
INT8U x;
INT8U y;
INT8U bitx;
INT8U bity;

#if OS_ARG_CHK_EN > 0
if ((oldprio >= OS_LOWEST_PRIO && oldprio != OS_PRIO_SELF) ||
newprio >= OS_LOWEST_PRIO) {
return (OS_PRIO_INVALID);
}
#endif

OS_ENTER_CRITICAL();
if (OSTCBPrioTbl[newprio] != (OS_TCB *)0) {
OS_EXIT_CRITICAL();
return (OS_PRIO_EXIST);
} else {
OSTCBPrioTbl[newprio] = (OS_TCB *)1;
OS_EXIT_CRITICAL();
y = newprio >> 3;
bity = OSMapTbl[y];
x = newprio & 0x07;
bitx = OSMapTbl[x];
OS_ENTER_CRITICAL();
if (oldprio == OS_PRIO_SELF) {
oldprio = OSTCBCur->OSTCBPrio;
}
ptcb = OSTCBPrioTbl[oldprio];
if (ptcb != (OS_TCB *)0) {
    OSTCBPrioTbl[oldprio] = (OS_TCB *)0;
    if ((OSRdyTbl[ptcb->OSTCBY] & ptcb->OSTCBBitX) != 0x00) {
        if ((OSRdyTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0x00) {
            OSRdyGrp &= ~ptcb->OSTCBBitY;
        }
    }
    OSRdyGrp |= bity;
    OSRdyTbl[y] |= bitx;
#if OS_EVENT_EN > 0
} else {
    pevent = ptcb->OSTCBEventPtr;
    if (pevent != (OS_EVENT *)0) {
        if ((pevent->OSEventTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0) {
            pevent->OSEventGrp &= ~ptcb->OSTCBBitY;
        }
    }
    pevent->OSEventGrp |= bity;
    pevent->OSEventTbl[y] |= bitx;
}
#endif
}
OSTCBPrioTbl[newprio] = ptcb;
ptcb->OSTCBPrio = newprio;
ptcb->OSTCBY = y;
ptcb->OSTCBX = x;
ptcb->OSTCBBitY = bity;
ptcb->OSTCBBitX = bitx;
OS_EXIT_CRITICAL();
OS_Sched();
return (OS_NO_ERR);
} else {
    OSTCBPrioTbl[newprio] = (OS_TCB *)0;
    OS_EXIT_CRITICAL();
    return (OS_PRIO_ERR);
}
}
```

- L4.14(1) 你不能更改空闲任务的优先级。你可以更改调用任务或另一个任务的优先级。要更改调用任务的优先级，请指定该任务的旧优先级或 OS_PRIO_SELF，OSTaskChangePrio() 会为你确定调用任务的优先级。你还必须指定新的（即期望的）优先级。
- L4.14(2) 因为 µC/OS-II 不能有多个任务在相同优先级下运行，OSTaskChangePrio() 需要检查新的期望优先级是否可用。
- L4.14(3) 如果期望的优先级可用，µC/OS-II 通过向 OSTCBPrioTbl[newprio] 加载某个值来保留该优先级，从而保留该条目，这使得 OSTaskChangePrio() 能够重新启用中断，并知道没有其他任务可以在期望优先级下创建任务，或让另一个任务通过指定相同的新优先级来调用 OSTaskChangePrio()。
- L4.14(4) OSTaskChangePrio() 预先计算一些存储在任务 OS_TCB 中的值。这些值用于将任务放入就绪列表或从中移除（参见第 3.04 节，“就绪列表”）。
- L4.14(5) OSTaskChangePrio() 接下来检查当前任务是否正在尝试更改其自身优先级。
- L4.14(6) 接下来，我们检查 OSTaskChangePrio() 正在尝试更改其优先级的任务是否存在。显然，如果是当前任务，此测试将通过。
- L4.14(17) 但是，如果 OSTaskChangePrio() 正在尝试更改一个不存在的任务的优先级，它必须将“保留”的优先级归还给优先级表 OSTCBPrioTbl[]，并向调用者返回一个错误代码。
- L4.14(7) OSTaskChangePrio() 现在通过插入一个 NULL 指针，从优先级表中移除指向任务 OS_TCB 的指针，从而使旧优先级可供重复使用。
- L4.14(8) 然后，我们检查 OSTaskChangePrio() 正在更改其优先级的任务是否准备好运行。
- L4.14(9)
- L4.14(10) 如果任务准备好运行，则必须从当前优先级的就绪列表中移除该任务，并将其重新插入新优先级的就绪列表。请注意，OSTaskChangePrio() 使用预先计算的值 [L4.14(4)] 将任务插入就绪列表。
- L4.14(11) 如果任务未准备好，它可能正在等待信号量、互斥量、邮箱或队列。如果 OSTCBEventPtr 非 NULL，OSTaskChangePrio() 知道该任务正在等待其中一个事件。
- L4.14(12) 如果任务正在等待一个事件，OSTaskChangePrio() 必须将任务从事件控制块的等待列表（旧优先级处）移除，并将任务重新插入等待列表，但这次是在新优先级处。该任务可能正在等待时间到期（参见第 5 章，“时间管理”），或者该任务可能已被挂起[参见第 4.07 节，挂起任务，OSTaskSuspend()]。在这些情况下，将跳过项目 L4.14(8) 到 L4.14(12)。
- L4.14(13) 接下来，OSTaskChangePrio() 将指向任务 OS_TCB 的指针存储在 OSTCBPrioTbl[] 中。
- L4.14(14)
- L4.14(15) 新优先级保存在 OS_TCB 中，预先计算的值也保存在 OS_TCB 中。
- L4.14(16) OSTaskChangePrio() 退出临界区后，将调用调度器，以防新优先级高于旧优先级或调用任务的优先级。

## 4.07 挂起任务，OSTaskSuspend()

有时显式挂起任务的执行很有用。挂起通过 OSTaskSuspend() 函数调用完成。挂起的任务只能通过调用 OSTaskResume() 函数调用来恢复。任务挂起是累加的，这意味着如果被挂起的任务也在等待时间到期，则需要移除挂起且时间需要到期，任务才能准备好运行。一个任务可以挂起自身或另一个任务。OSTaskSuspend() 的代码如清单 4.15 所示。

### 清单 4.15 OSTaskSuspend()。

```c
INT8U OSTaskSuspend (INT8U prio)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif
BOOLEAN self;
OS_TCB *ptcb;

#if OS_ARG_CHK_EN > 0
    if (prio == OS_IDLE_PRIO) {
        return (OS_TASK_SUSPEND_IDLE);
    }
    if (prio >= OS_LOWEST_PRIO && prio != OS_PRIO_SELF) {
        return (OS_PRIO_INVALID);
    }
#endif
OS_ENTER_CRITICAL();
if (prio == OS_PRIO_SELF) {
    prio = OSTCBCur->OSTCBPrio;
    self = TRUE;
} else if (prio == OSTCBCur->OSTCBPrio) {
    self = TRUE;
} else {
    self = FALSE;
}
ptcb = OSTCBPrioTbl[prio];
if (ptcb == (OS_TCB *)0) {
    OS_EXIT_CRITICAL();
    return (OS_TASK_SUSPEND_PRIO);
}
if ((OSRdyTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0x00) {
    OSRdyGrp &= ~ptcb->OSTCBBitY;
}
ptcb->OSTCBStat |= OS_STAT_SUSPEND;
OS_EXIT_CRITICAL();
if (self == TRUE) {
    OS_Sched();
}
return (OS_NO_ERR);
}
```

- L4.15(1) OSTaskSuspend() 确保你的应用程序未尝试挂起空闲任务。
- L4.15(2) 接下来，你必须指定一个有效优先级。请记住，最高有效优先级编号（即最低优先级）是 OS_LOWEST_PRIO-1。请注意，你可以挂起统计任务。你可能已经注意到，第一个测试 [L4.15(1)] 在 [L4.15(2)] 中被复制。我复制这些测试是为了与 µC/OS 保持向后兼容。可以删除第一个测试以节省少量处理时间，但该量确实微不足道，因此我决定保留它。
- L4.15(3) 接下来，OSTaskSuspend() 检查你是否通过指定 OS_PRIO_SELF 来挂起调用任务。在这种情况下，当前任务的优先级从其 OS_TCB 中检索。
- L4.15(4) 你也可以决定通过指定其优先级来挂起调用任务。在这两种情况下，都需要调用调度器，这就是我创建局部变量 self 的原因，它将在适当的时候被检查。如果你不是挂起调用任务，那么 OSTaskSuspend() 不需要运行调度器，因为调用任务正在挂起一个较低优先级的任务。
- L4.15(5) OSTaskSuspend() 接下来检查要挂起的任务是否存在。
- L4.15(6) 如果是，则将任务从就绪列表中移除。请注意，要挂起的任务可能不在就绪列表中，因为它可能正在等待事件或等待时间到期。在这种情况下，OSRdyTbl[] 中要挂起任务的相应位已经被清除（即，0）。再次清除它比检查它是否已清除，然后在未清除时再清除更快。
- L4.15(7) 现在 OSTaskSuspend() 在任务的 OS_TCB 中设置 OS_STAT_SUSPEND 标志，以指示该任务现已挂起。
- L4.15(8) 最后，OSTaskSuspend() 仅在被挂起的任务是调用任务时才调用调度器。

