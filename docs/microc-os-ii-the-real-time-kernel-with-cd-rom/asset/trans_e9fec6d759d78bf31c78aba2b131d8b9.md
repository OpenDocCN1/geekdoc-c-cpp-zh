

- 从任务中调用 OSTaskStkChk()，指定要检查的任务优先级。您可以查询任何任务堆栈，而不仅仅是运行中的任务。

## 图 4.2 堆栈检查。

![](img/48effe1f78ef38c2e815fdb3029fd137_155_0.png)

- F4.2(1) 在图 4.2 中，我假设堆栈从高内存向低内存增长（即 OS_STK_GROWTH 设置为 1），但以下讨论同样适用于向相反方向增长的堆栈。µC/OS-II 通过查看堆栈本身的内容来确定堆栈增长方向。堆栈检查是按需执行的，而不是连续执行。

- F4.2(2) 要执行堆栈检查，µC/OS-II 要求在创建任务时将堆栈填充为零。

- F4.2(4) 此外，µC/OS-II 需要知道栈底（BOS）的位置以及分配给任务的堆栈大小。这两个值在创建任务时存储在任务的 OS_TCB 中，但前提是任务是使用 OSTaskCreateExt() 创建的。

- F4.2(5) OSTaskStkChk() 通过从堆栈底部开始并计算堆栈中零值条目的数量，直到找到非零值为止，来计算可用堆栈空间的大小。请注意，堆栈条目是使用堆栈的数据类型进行检查的（请参阅 OS_CPU.H 中的 OS_STK）。换句话说，如果堆栈条目宽度为 32 位，则零值比较是使用 32 位进行的。

- F4.2(8) 已使用的堆栈空间大小是通过从 OSTaskCreateExt() 中指定的堆栈大小减去零值条目的数量来获得的。OSTaskStkChk() 实际上将空闲字节数和已用字节数放入类型为 OS_STK_DATA 的数据结构中（请参阅 uCOS_II.H）。

- F4.2(7) 请注意，在任何给定时间，被检查任务的堆栈指针可能指向初始栈顶（TOS）和最深堆栈增长之间的某个位置。

- F4.2(5) 另外，每次调用 OSTaskStkChk() 时，您可能会得到不同的堆栈可用空间值，直到您的任务达到其最深增长。

您需要在最坏情况下运行应用程序足够长的时间才能获得正确的数值。在 OSTaskStkChk() 为您提供最坏情况下的堆栈需求后，您可以返回并设置堆栈的最终大小。您应该考虑系统扩展，因此请确保分配的堆栈比 OSTaskStkChk() 报告的多出 10% 到 100%。您从堆栈检查中应该得到的是一个大致数字，而不是精确的堆栈使用量。

OSTaskStkChk() 的代码如清单 4.9 所示。数据结构 OS_STK_DATA（请参阅 uCOS_II.H）用于保存有关任务堆栈的信息。我决定使用数据结构有两个原因。首先，我认为 OSTaskStkChk() 是一种查询类型函数，我希望所有查询函数的工作方式相同——在数据结构中返回有关查询的数据。其次，通过数据结构传递数据效率高，并允许我在将来添加其他字段而无需更改 OSTaskStkChk() 的应用程序编程接口（API）。目前，OS_STK_DATA 仅包含两个字段：OSFree 和 OSUsed。如您所见，您通过指定要对其执行堆栈检查的任务优先级来调用 OSTaskStkChk()。

## 清单 4.9 堆栈检查函数。

```
INT8U OSTaskStkChk (INT8U prio, OS_STK_DATA *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif

    OS_TCB    *ptcb;
    OS_STK    *pchk;
    INT32U    free;
    INT32U    size;

#if OS_ARG_CHK_EN > 0
    if (prio > OS_LOWEST_PRIO && prio != OS_PRIO_SELF) {   (1)
        return (OS_PRIO_INVALID);
    }
#endif

    pdata->OSFree = 0;
    pdata->OSUsed = 0;
    OS_ENTER_CRITICAL();
    if (prio == OS_PRIO_SELF) {                            (2)
        prio = OSTCBCur->OSTCBPrio;
    }

    ptcb = OSTCBPrioTbl[prio];
    if (ptcb == (OS_TCB *)0) {                             (3)
        OS_EXIT_CRITICAL();
        return (OS_TASK_NOT_EXIST);
    }
    if ((ptcb->OSTCBOpt & OS_TASK_OPT_STK_CHK) == 0) {    (4)
        OS_EXIT_CRITICAL();
        return (OS_TASK_OPT_ERR);
    }
    free = 0;                                            (5)
    size = ptcb->OSTCBStkSize;
    pchk = ptcb->OSTCBStkBottom;
    OS_EXIT_CRITICAL();
#if OS_STK_GROWTH == 1
    while (*pchk++ == (OS_STK)0) {
        free++;
    }
#else
    while (*pchk-- == (OS_STK)0) {
        free++;
    }
#endif
    pdata->OSFree = free * sizeof(OS_STK);               (6)
    pdata->OSUsed = (size - free) * sizeof(OS_STK);
    return (OS_NO_ERR);
}
```

- L4.9(1) 如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSTaskStkChk() 将验证优先级是否在有效范围内。

- L4.9(2) 如果您指定 OS_PRIO_SELF，该函数假设您想了解当前任务的堆栈信息。

- L4.9(3) 显然，任务必须存在。只需检查 OSTCBPrioTbl[] 中是否存在非 NULL 指针即可确保任务存在。

- L4.9(4) 要执行堆栈检查，您必须使用 OSTaskCreateExt() 创建任务，并且必须传递选项 OS_TASK_OPT_STK_CHK。如果您从使用 OSTaskCreate()（而不是 OSTaskCreateExt()）创建的任务中调用 OSTaskStkChk()，则传递给 OS_TCBInit() 的 opt 参数将为 0，测试将失败。

- L4.9(5) 如果满足所有适当条件，OSTaskStkChk() 将按上述方式计算可用堆栈空间，即从堆栈底部开始，直到遇到非零堆栈条目为止。

- L4.9(6) 最后，计算存储在 OS_STK_DATA 中的信息。请注意，该函数计算的是堆栈上实际空闲字节数和已用字节数，而不是元素数量。显然，可以通过将这两个值相加来获取实际堆栈大小（以字节为单位）。

## 4.04 删除任务，OSTaskDel()

有时有必要删除任务。删除任务意味着任务返回到休眠状态（请参阅第 3.02 节，“任务状态”），并不意味着任务的代码实际上被“删除”。任务代码仅不再由 µC/OS-II 调度。您可以通过调用 OSTaskDel()（清单 4.10）来删除任务。

## 清单 4.10 任务删除。

```c
INT8U OSTaskDel (INT8U prio)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif

#if OS_EVENT_EN > 0
    OS_EVENT  *pevent;
#endif

#if (OS_VERSION >= 251) && (OS_FLAG_EN > 0) && (OS_MAX_FLAGS > 0)
    OS_FLAG_NODE *pnode;
#endif

    OS_TCB    *ptcb;
    BOOLEAN   self;

if (OSIntNesting > 0) {                                 (1)
    return (OS_TASK_DEL_ISR);
}

#if OS_ARG_CHK_EN > 0
    if (prio == OS_IDLE_PRIO) {                         (2)
        return (OS_TASK_DEL_IDLE);
    }

    if (prio >= OS_LOWEST_PRIO && prio != OS_PRIO_SELF) { (3)
        return (OS_PRIO_INVALID);
    }
#endif

    OS_ENTER_CRITICAL();
    if (prio == OS_PRIO_SELF) {                         (4)
        prio = OSTCBCur->OSTCBPrio;
    }
    ptcb = OSTCBPrioTbl[prio];
    if (ptcb != (OS_TCB *)0) {
        if ((OSRdyTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0x00) {
            OSRdyGrp &= ~ptcb->OSTCBBitY;
        }
    }
#if OS_EVENT_EN > 0
    pevent = ptcb->OSTCBEventPtr;
    if (pevent != (OS_EVENT *)0) {
        if ((pevent->OSEventTbl[ptcb->OSTCBY] &= ~ptcb->OSTCBBitX) == 0) {
            pevent->OSEventGrp &= ~ptcb->OSTCBBitY;
        }
    }
#endif
#if (OS_VERSION >= 251) && (OS_FLAG_EN > 0) && (OS_MAX_FLAGS > 0)
    pnode = ptcb->OSTCBFlagNode;
    if (pnode != (OS_FLAG_NODE *)0) {
        OS_FlagUnlink(pnode);
    }
#endif
    ptcb->OSTCBDly = 0;
    ptcb->OSTCBStat = OS_STAT_RDY;
    if (OSLockNesting < 255) {
        OSLockNesting++;
    }
    OS_EXIT_CRITICAL();
    OS_Dummy();
    OS_ENTER_CRITICAL();
    if (OSLockNesting > 0) {
        OSLockNesting--;
    }
    OSTaskDelHook(ptcb);
    OSTCtr--;
    OSTCBPrioTbl[prio] = (OS_TCB *)0;
    if (ptcb->OSTCBPrev == (OS_TCB *)0) {
        ptcb->OSTCBNext->OSTCBPrev = (OS_TCB *)0;
        OSTCBList = ptcb->OSTCBNext;
    } else {
