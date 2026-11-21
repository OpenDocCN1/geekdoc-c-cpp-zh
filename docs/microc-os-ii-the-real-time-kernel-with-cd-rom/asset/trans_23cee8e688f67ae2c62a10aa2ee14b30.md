
- L7.2(9)

- L7.2(10) 当 opt 设置为 OS_DEL_ALWAYS 时，所有在信号量上等待的任务都会被就绪。每个任务都认为它可以访问信号量。当然，这是一个危险的结果，因为拥有信号量的整个目的可能是为了防止对资源的多次访问。

- L7.2(11)

- L7.2(12) 在所有挂起的任务都被就绪后，OSSemDel() 将 ECB 标记为未使用，并将 ECB 返回到 ECB 的空闲列表中。

- L7.2(13) 仅当有任务在信号量上等待时才会调用调度器。

- L7.2(14) 同样，你应该注意 OSSemDel() 返回一个 NULL 指针，因为此时不应再通过原始指针访问信号量。

## 7.02 等待信号量（阻塞），OSSemPend()

等待信号量的代码如清单 7.3 所示。

### 清单 7.3 等待信号量。

```
void  OSSemPend (OS_EVENT *pevent, INT16U timeout, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif


if (OSIntNesting > 0) {
    *err = OS_ERR_PEND_ISR;
    return;
}

#if OS_ARG_CHK_EN > 0
if (pevent == (OS_EVENT *)0) {
    *err = OS_ERR_PEVENT_NULL;
    return;
}

if (pevent->OSEventType != OS_EVENT_TYPE_SEM) {
    *err = OS_ERR_EVENT_TYPE;
    return;
}
#endif

OS_ENTER_CRITICAL();
if (pevent->OSEventCnt > 0) {
    pevent->OSEventCnt--;
    OS_EXIT_CRITICAL();
    *err = OS_NO_ERR;
    return;
}
OSTCBCur->OSTCBStat |= OS_STAT_SEM;
OSTCBCur->OSTCBDly = timeout;
OS_EventTaskWait(pevent);
OS_EXIT_CRITICAL();
OS_Sched();
OS_ENTER_CRITICAL();
if (OSTCBCur->OSTCBStat & OS_STAT_SEM) {
    OS_EventTO(pevent);
    OS_EXIT_CRITICAL();
    *err = OS_TIMEOUT;
    return;
}
OSTCBCur->OSTCBEventPtr = (OS_EVENT *)0;
OS_EXIT_CRITICAL();
*err = OS_NO_ERR;
```

- L7.3(1) OSSemPend() 检查是否由 ISR 调用了该函数。从 ISR 调用 OSSemPend() 没有意义，因为 ISR 不能被挂起等待。相反，你应该调用 OSSemAccept()（参见第 7.04 节，“不等待获取信号量（非阻塞），OSSemAccept()”）。

- L7.3(3) 如果 OS_ARG_CHK_EN 设置为 1，OSSemPend() 会检查 pevent 不是 NULL 指针，并且 OSSemCreate() 已经创建了 ECB。

- L7.3(6) 如果信号量可用（其计数非零），则计数递减，函数返回带有表示成功的错误代码给调用者。如果你的代码调用 OSSemPend()，你希望出现这种结果，因为它表明你的代码可以继续并访问资源（如果 OSSemPend() 用于保护共享资源）。这也恰好是通过 OSSemPend() 的最快路径。

- L7.3(6) 如果信号量不可用（计数为零），OSSemPend() 检查是否由 ISR 调用了该函数。从 ISR 调用 OSSemPend() 没有意义，因为 ISR 不能被挂起等待。相反，你应该调用 OSSemAccept() [参见第 7.04 节，“不等待获取信号量（非阻塞），OSSemAccept()”]。我决定添加此检查以防万一。

如果信号量计数为零，调用任务需要被挂起，直到另一个任务（或 ISR）发出信号量信号 [参见第 7.03 节，“发出信号量信号，OSSemPost()”]。OSSemPend() 允许你将超时值（以整数滴答数为单位）作为其参数之一（即 timeout）指定。此功能可用于避免无限期等待信号量。如果传递的值非零，OSSemPend() 将挂起任务，直到信号量被发出信号或指定的超时周期过期。请注意，超时值为 0 表示任务愿意永远等待信号量被发出信号。

- L7.3(7) 为了挂起调用任务，OSSemPend() 在任务的 TCB 中设置状态标志，以指示任务正在等待信号量而被挂起。

- L7.3(8) 超时值也存储在 TCB 中，以便 OSTimeTick() 可以对其递减。你应该回顾（参见第 3.11 节，“时钟滴答”）OSTimeTick() 会在计数非零时递减每个创建任务的 .OSTCBDly 字段。

- L7.3(9) 将任务挂起的实际工作由 OS_EventTaskWait() 完成 [参见第 6.06 节，“使任务等待事件，OS_EventTaskWait()”]。

- L7.3(10) 因为调用任务不再处于可运行状态，所以调用调度器来运行下一个最高优先级的可运行任务。就你的任务而言，它调用了 OSSemPend()，并且不知道自己被挂起，直到信号量被发出信号。

- L7.3(11) 当信号量被发出信号（或超时周期过期）时，OSSemPend() 在 OS_Sched() 调用后立即恢复执行。然后 OSSemPend() 检查 TCB 状态标志是否仍然设置，以指示任务正在等待信号量。如果任务仍在等待信号量，则它不可能已被 OSSemPost() 调用发出信号。事实上，该任务必须已被 OSTimeTick() 就绪，表明超时周期已过期。

- L7.3(12)

- L7.3(13) 在这种情况下，通过调用 OS_EventTO() 将任务从信号量的等待列表中移除，并向调用 OSSemPend() 的任务返回错误代码，以指示发生了超时。如果任务 TCB 中的状态标志没有设置 OS_STAT_SEM 位，则信号量必定已由 OSSemPost() 发出信号 [参见第 7.03 节，“发出信号量信号，OSSemPost()”]，并且调用 OSSemPend() 的任务现在可以断定它拥有信号量。

- L7.3(14) 最后，移除对 ECB 的链接。

## 7.03 发出信号量信号，OSSemPost()

发出信号量信号的代码如清单 7.4 所示。

### 清单 7.4 发出信号量信号。

```
INT8U OSSemPost (OS_EVENT *pevent)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
    if (pevent->OSEventType != OS_EVENT_TYPE_SEM) {
        return (OS_ERR_EVENT_TYPE);
    }
#endif
OS_ENTER_CRITICAL();
if (pevent->OSEventGrp != 0x00) {
    OS_EventTaskRdy(pevent, (void *)0, OS_STAT_SEM);
    OS_EXIT_CRITICAL();
    OS_Sched();
    return (OS_NO_ERR);
}
if (pevent->OSEventCnt < 65535) {
    pevent->OSEventCnt++;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
OS_EXIT_CRITICAL();
return (OS_SEM_OVF);
}
```

- L7.4(1)

- L7.4(2) 如果 OS_ARG_CHK_EN 设置为 1，OSSemPost() 会检查 pevent 不是 NULL 指针，并且 pevent 指向的 ECB 已由 OSSemCreate() 创建。

- L7.4(3) 然后 OSSemPost() 检查是否有任何任务在等待信号量。当 ECB 中的 .OSEventGrp 字段包含非零值时，表示有任务在等待。

- L7.4(4)

- L7.4(5) OS_EventTaskRdy() 从等待列表中移除等待信号量的最高优先级任务 [参见第 6.05 节，“使任务就绪，OS_EventTaskRdy()”]。该任务处于可运行状态。然后调用 OS_Sched() 以查看被就绪的任务是否现在是最高优先级的可运行任务。如果是，则会发生上下文切换 [仅当 OSSemPost() 从任务中调用时]，并执行被就绪的任务。换句话说，调用 OSSemPost() 的任务不会继续执行，因为 OSSemPost() 使一个更重要的任务处于可运行状态，µC/OS-II 因此恢复该任务的执行。如果被就绪的任务不是最高优先级任务，OS_Sched() 返回，调用 OSSemPost() 的任务继续执行。

- L7.4(6)
- L7.4(7) 如果没有任务在等待信号量，则信号量计数简单地递增。请注意，µC/OS-II 中的计数信号量使用 16 位变量实现，OSSemPost() 确保信号量不会溢出。

需要注意的是，如果 ISR 调用 OSSemPost()，则不会发生上下文切换，因为从 ISR 进行上下文切换只能在 OSIntExit() 在最后一个嵌套 ISR 完成时被调用时发生（参见第 3.10 节，“µC/OS-II 下的中断”）。

## 7.04 不等待获取信号量（非阻塞），OSSemAccept()

如果信号量不可用，可以在不挂起任务的情况下获取信号量。此操作通过调用 OSSemAccept() 完成，如清单 7.5 所示。

### 清单 7.5 不等待获取信号量。

```
INT16U OSSemAccept (OS_EVENT *pevent)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif
INT16U cnt;

#if OS_ARG_CHK_EN > 0
if (pevent == (OS_EVENT *)0) {
return (0);
}
if (pevent->OSEventType != OS_EVENT_TYPE_SEM) {
return (0);
}
#endif
OS_ENTER_CRITICAL();
cnt = pevent->OSEventCnt;
if (cnt > 0) {
pevent->OSEventCnt--;
}
OS_EXIT_CRITICAL();
return (cnt);
}
```
