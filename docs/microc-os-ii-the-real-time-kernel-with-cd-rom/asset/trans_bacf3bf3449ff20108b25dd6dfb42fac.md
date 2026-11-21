

### 清单 8.4 等待互斥量。（续）

```
pip = (INT8U)(pevent->OSEventCnt >> 8);
mprio = (INT8U)(pevent->OSEventCnt & OS_MUTEX_KEEP_LOWER_8);
ptcb = (OS_TCB *)(pevent->OSEventPtr);

if (ptcb->OSTCBPrio != pip && mprio > OSTCBCur->OSTCBPrio) {
    if ((OSRdyTbl[ptcb->OSTCBY] & ptcb->OSTCBBitX) != 0x00) {

    if ((OSRdyTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0x00) {
        OSRdyGrp &= ~ptcb->OSTCBBitY;
    }

    rdy = TRUE;
    } else {
    rdy = FALSE;
    }

    ptcb->OSTCBPrio = pip;
    ptcb->OSTCBY = ptcb->OSTCBPrio >> 3;
    ptcb->OSTCBBitY = OSMapTbl[ptcb->OSTCBY];
    ptcb->OSTCBX = ptcb->OSTCBPrio & 0x07;
    ptcb->OSTCBBitX = OSMapTbl[ptcb->OSTCBX];
    if (rdy == TRUE) {
        OSRdyGrp |= ptcb->OSTCBBitY;
        OSRdyTbl[ptcb->OSTCBY] |= ptcb->OSTCBBitX;
    }

    OSTCBPrioTbl[pip] = (OS_TCB *)ptcb;
}

OSTCBCur->OSTCBStat |= OS_STAT_MUTEX;
OSTCBCur->OSTCBDly = timeout;
OS_EventTaskWait(pevent);
OS_EXIT_CRITICAL();
OS_Sched();
OS_ENTER_CRITICAL();
if (OSTCBCur->OSTCBStat & OS_STAT_MUTEX) {
    OS_EventTO(pevent);
    OS_EXIT_CRITICAL();
    *err = OS_TIMEOUT;
    return;
}

OSTCBCur->OSTCBEventPtr = (OS_EVENT *)0;
OS_EXIT_CRITICAL();
*err = OS_NO_ERR;
}
```

- L8.4(1) 与所有 μC/OS-II 挂起调用一样，OSMutexPend() 不能从 ISR 中调用，因此 OSMutexPend() 首先检查此条件。

假设配置常量 OS_ARG_CHK_EN 设置为 1，OSMutexPend() 确保句柄 pevent 不是 NULL 指针，并且 OSMutexCreate() 已创建所指向的 ECB。

如果 .OSEventCnt 的低 8 位设置为 0xFF（即 OS_MUTEX_AVAILABLE），则互斥量可用。如果是这种情况，OSMutexPend() 将互斥量授予调用任务，并将 .OSEventCnt 的低 8 位设置为调用任务的优先级。

OSMutexPend() 随后将 .OSEventPtr 设置为指向调用任务的 TCB 并返回。此时，调用者可以继续访问资源，因为返回错误代码设置为 OS_NO_ERR。显然，如果你想要互斥量，这就是你想要的结果。这也恰好是通过 OSMutexPend() 的最快（正常）路径。

如果互斥量由另一个任务拥有，则调用任务需要进入睡眠状态，直到另一个任务释放互斥量 [参见 OSMutexPost()]。OSMutexPend() 允许你将超时值作为其参数之一（即 timeout）。此功能有助于避免无限期等待互斥量。如果传递的值非零，则 OSMutexPend() 将挂起任务，直到互斥量被信号或指定的超时期过期。请注意，超时值为 0 表示任务愿意永远等待互斥量被信号。

在调用任务进入睡眠之前，OSMutexPend() 提取互斥量的 PIP、拥有互斥量的任务的优先级以及指向拥有互斥量的任务的 TCB 的指针。

如果所有者的优先级较低（数值更大）低于调用 OSMutexPend() 的任务，则拥有互斥量的任务的优先级将提升至互斥量的 PIP。此操作允许互斥量的所有者更早释放互斥量。

OSMutexPend() 随后确定拥有互斥量的任务是否准备好运行。

如果任务准备好运行，则该任务不再在所有者的优先级上准备好运行，并且设置标志 rdy 以指示互斥量所有者之前准备好运行。

如果任务之前未准备好运行，则相应地设置 rdy。设置该标志的原因是确定是否需要在新的、更高的优先级（即 PIP）上使任务准备好运行。

OSMutexPend() 随后在 PIP 上计算任务控制块（TCB）元素。你应该注意，我本可以在创建互斥量时将此信息保存在 OS_EVENT 数据结构中，以节省处理时间。但是，保存此信息将意味着每个 OS_EVENT 实例化需要额外的 RAM。

根据这些信息和 rdy 标志的状态，我们确定互斥量所有者是否需要在 PIP 上准备好运行。

- L8.4(18) 要使调用任务进入睡眠，OSMutexPend() 在任务的 TCB 中设置状态标志，以指示任务在等待互斥量时被挂起。

- L8.4(19) 超时值也存储在 TCB 中，以便 OSTimeTick() 可以对其递减。你应该回顾，OSTimeTick() 会递减每个创建任务的 .OSTCBDly 字段，前提是它们非零。

- L8.4(20) 使任务进入睡眠的实际工作由 OS_EventTaskWait() 完成。

- L8.4(21) 因为调用任务不再准备好运行，所以调用调度程序来运行下一个最高优先级的准备就绪任务。

当互斥量被信号（或超时期过期）并且调用 OSMutexPend() 的任务再次成为最高优先级任务时，OS_Sched() 返回。

- L8.4(22) OSMutexPend() 随后检查 TCB 的状态标志是否仍然设置，以指示任务正在等待互斥量。如果任务仍在等待互斥量，则它不可能已被 OSMutexPost() 调用信号。实际上，该任务必定已由 OSTimeTick() 就绪，这表明超时期已过期。

- L8.4(24) 在这种情况下，通过调用 OS_EventTO() 将任务从互斥量的等待列表中移除，并向调用 OSMutexPend() 的任务返回错误代码，以指示发生了超时。

如果任务的 TCB 中的状态标志未设置 OS_STAT_MUTEX 位，则互斥量必定已被信号，调用 OSMutexPend() 的任务现在可以断言它拥有互斥量。

- L8.4(25) 最后，移除对 ECB 的链接。

## 8.03 信号互斥量，OSMutexPost()

信号互斥量的代码如清单 8.5 所示。

### 清单 8.5 信号互斥量。

```
INT8U OSMutexPost (OS_EVENT *pevent)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
INT8U          pip;
INT8U          prio;

if (OSIntNesting > 0) {
    return (OS_ERR_POST_ISR);
}
```

### 清单 8.5 信号互斥量。（续）

```
#if OS_ARG_CHK_EN
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
#endif
    OS_ENTER_CRITICAL();
    pip = (INT8U)(pevent->OSEventCnt >> 8);
    prio = (INT8U)(pevent->OSEventCnt & OS_MUTEX_KEEP_LOWER_8);
#if OS_ARG_CHK_EN
    if (pevent->OSEventType != OS_EVENT_TYPE_MUTEX) {
        OS_EXIT_CRITICAL();
        return (OS_ERR_EVENT_TYPE);
    }
    if (OSTCBCur->OSTCBPrio != pip ||
        OSTCBCur->OSTCBPrio != prio) {
        OS_EXIT_CRITICAL();
        return (OS_ERR_NOT_MUTEX_OWNER);
    }
#endif
    if (OSTCBCur->OSTCBPrio == pip) {
    if ((OSRdyTbl[OSTCBCur->OSTCBY] &= ~OSTCBCur->OSTCBBitX) == 0) {
        OSRdyGrp &= ~OSTCBCur->OSTCBBitY;
    }
    OSTCBCur->OSTCBPrio        = prio;
    OSTCBCur->OSTCBY           = prio >> 3;
    OSTCBCur->OSTCBBitY        = OSMapTbl[OSTCBCur->OSTCBY];
    OSTCBCur->OSTCBX           = prio & 0x07;
    OSTCBCur->OSTCBBitX        = OSMapTbl[OSTCBCur->OSTCBX];
    OSRdyGrp
        |= OSTCBCur->OSTCBBitY;
    OSRdyTbl[OSTCBCur->OSTCBY] |= OSTCBCur->OSTCBBitX;
    OSTCBPrioTbl[prio]
        = (OS_TCB *)OSTCBCur;
    }
    OSTCBPrioTbl[pip] = (OS_TCB *)1;
    if (pevent->OSEventGrp != 0x00) {
    prio
        = OS_EventTaskRdy(pevent, (void *)0, OS_STAT_MUTEX);
    pevent->OSEventCnt &= 0xFF00;
    pevent->OSEventCnt |= prio;
```

### 清单 8.5 信号互斥量。（续）

```
pevent->OSEventPtr = OSTCBPrioTbl[prio];
OS_EXIT_CRITICAL();
OS_Sched();                                   (10)
return (OS_NO_ERR);
}
pevent->OSEventCnt |= 0x00FF;                 (11)
pevent->OSEventPtr = (void *)0;
OS_EXIT_CRITICAL();
return (OS_NO_ERR);
}
```

- L8.5(1) 互斥信号量只能由任务使用，因此会执行检查以确保 OSMutexPost() 不会从 ISR 中调用。

- L8.5(2)

- L8.5(3) 假设配置常量 OS_ARG_CHK_EN 设置为 1，OSMutexPost() 检查句柄 pevent 不是 NULL 指针，并且 OSMutexCreate() 已创建所指向的 ECB。

- L8.5(4) OSMutexPost() 确保信号互斥量的任务确实拥有该互斥量。所有者的优先级必须设置为 PIP（OSMutexPend() 可能已提升所有者的优先级）或互斥量本身中存储的优先级。

- L8.5(5) OSMutexPost() 随后检查互斥量所有者的优先级是否因更高优先级任务尝试访问互斥量而不得不提升至 PIP。如果是这种情况，所有者的优先级将降低到其原始值。原始任务优先级从 .OSEventCnt 的低 8 位提取。

- L8.5(6) 调用任务从 PIP 的就绪列表中移除，并放置在任务原始优先级的就绪列表中。请注意，TCB 字段已针对原始任务优先级重新计算。

- L8.5(7) 接下来，我们检查是否有任何任务正在等待互斥量。当 ECB 中的 .OSEventGrp 字段包含非零值时，任务正在等待。

- L8.5(8) 等待互斥量的最高优先级任务由 OS_EventTaskRdy() 从等待列表中移除 [参见第 6.05 节，“使任务就绪，OS_EventTaskRdy()”]，并且该任务准备好运行。

- L8.5(9) 新所有者的优先级保存在互斥量的 ECB 中。

- L8.5(10) 随后调用 OS_Sched() 以查看被就绪的任务是否现在是准备运行的最高优先级任务。如果是，则会发生上下文切换，并且就绪任务恢复执行。如果就绪任务不是最高优先级任务，则 OS_Sched() 返回，并且调用 OSMutexPost() 的任务将继续执行。

- L8.5(11) 如果没有任务正在等待互斥量，则 .OSEventCnt 的低 8 位设置为 0xFF，这表示互斥量立即可用。

