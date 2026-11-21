

L9.7(15)

L9.7(16) 如果等待列表为空，我们只需获取事件标志位的当前状态，并将此信息返回给调用者。

L9.7(8) 如果有一个或多个任务正在等待事件标志组，我们将遍历 OS_FLAG_NODEs 列表，以查看新的事件标志位是否现在满足任何等待任务的条件。每个任务可以等待以下四种条件之一：
- 1. PEND 调用中指定的所有位被置位。
- 2. PEND 调用中指定的任意一位被置位。
- 3. PEND 调用中指定的所有位被清除。
- 4. PEND 调用中指定的任意一位被清除。

L9.7(9)

L9.7(10) 请注意，最后两个条件可以通过将 OS_FLAG_WAIT_CLR_EN 设置为 0 来编译掉（参见 OS_CFG.H）。如果你不需要等待清除位的功能，和/或需要减少产品中的 ROM 用量，就会这样做。当等待任务的条件满足时，通过调用 OS_FlagTaskRdy() 使等待任务就绪（参见清单 9.9）。我只讨论第一个等待条件，因为其他情况足够相似。

L9.7(11) 因为任务被设置为可运行，所以必须调用调度器。但是，我们仅在遍历完所有等待任务后才调用调度器，因为每次任务被设置为可运行时都调用调度器没有必要。

L9.7(12) 我们通过跟随链表进入下一个节点。

你应该注意，在遍历等待列表期间，中断被禁用。这意味着 OSFlagPost() 可能会长时间禁用中断，尤其是当多个任务被设置为可运行时。但是，执行时间是有界的，并且仍然是确定性的。

L9.7(13)

L9.7(14) 当我们遍历完整个等待列表后，我们会检查 sched 标志，以查看是否需要运行调度器，从而可能执行上下文切换，切换到刚刚接收到其等待的事件标志的高优先级任务。

L9.7(15)

L9.7(16) OSFlagPost() 返回事件标志组的当前状态。

如前所述，清单 9.8 中的代码被执行以使任务就绪。

### 清单 9.8 使等待任务就绪。

```
static BOOLEAN OS_FlagTaskRdy (OS_FLAG_NODE *pnode, OS_FLAGS flags_rdy)
{
    OS_TCB *ptcb;
    BOOLEAN sched;

    ptcb = (OS_TCB *)pnode->OSFlagNodeTCB;
    ptcb->OSTCBDly = 0;
    ptcb->OSTCBFlagsRdy = flags_rdy;
    ptcb->OSTCBStat &= ~OS_STAT_FLAG;
    if (ptcb->OSTCBStat == OS_STAT_RDY) {
        OSRdyGrp |= ptcb->OSTCBBitY;
        OSRdyTbl[ptcb->OSTCBY] |= ptcb->OSTCBBitX;
        sched = TRUE;
    } else {
        sched = FALSE;
    }
    OS_FlagUnlink(pnode);
    return (sched);
}
```

L9.8(4) 此过程在 μC/OS-II 中是标准的，只是 OS_FLAG_NODE 需要从事件标志组的等待列表中取消链接，同时还要从任务的 OS_TCB 中取消链接（参见第 6.05 节，“使任务就绪，OS_EventTaskRdy()”）。

- L9.8(1)
- L9.8(2)
- L9.8(3) 请注意，尽管此函数从事件标志组等待列表中移除了等待任务，但该任务仍可能处于挂起状态且可能无法运行，这就是为什么使用布尔变量 sched 并将其返回给调用者的原因。

OS_FLAG_NODE 的取消链接由函数 OS_FlagUnlink() 执行，如清单 9.9 所示。图 9.5 显示了 OS_FLAG_NODE 的四个可能位置，需要从事件标志等待列表中移除它。双向链表移除问题是经典的，只是必须调整其他指针。

### 清单 9.9 取消链接 OS_FLAG_NODE。

```
void OS_FlagUnlink (OS_FLAG_NODE *pnode)
{
#if OS_TASK_DEL_EN > 0
    OS_TCB *ptcb;
#endif
    OS_FLAG_GRP *pgrp;
    OS_FLAG_NODE *pnode_prev;
    OS_FLAG_NODE *pnode_next;

    pnode_prev = pnode->OSFlagNodePrev;
    pnode_next = pnode->OSFlagNodeNext;
    if (pnode_prev == (OS_FLAG_NODE *)0) {
        pgrp = pnode->OSFlagNodeFlagGrp;
        pgrp->OSFlagWaitList = (void *)pnode_next;
    }
if (pnode_next != (OS_FLAG_NODE *)0) {
    pnode_next->OSFlagNodePrev = (OS_FLAG_NODE *)0;
}
} else {
    pnode_prev->OSFlagNodeNext = pnode_next;
    if (pnode_next != (OS_FLAG_NODE *)0) {
        pnode_next->OSFlagNodePrev = pnode_prev;
    }
}
#if OS_TASK_DEL_EN > 0
ptcb = (OS_TCB *)pnode->OSFlagNodeTCB;
ptcb->OSTCBFlagNode = (void *)0;
#endif
}
```

### 图 9.5 从等待列表中移除 OS_FLAG_NODE。

![](img/48effe1f78ef38c2e815fdb3029fd137_249_0.png)

- L9.9(2) OS_FlagUnlink() 首先设置两个局部指针：pnode_next 和 pnode_prev，它们分别指向等待列表中的下一个和前一个 OS_FLAG_NODE。
- F9.5(A,B) 检查前一个指针，以查看是否具有图 9.6 中的前两种情况（等待列表中的第一个节点 OS_FLAG_NODE）。
- L9.9(5) 如果 OS_FLAG_NODE 是第一个节点，则事件标志组的等待列表指针需要指向要移除的 OS_FLAG_NODE 之后的紧邻节点。
- F9.5(B) 如果 OS_FLAG_NODE 位于要删除的节点右侧，则该节点现在指向要删除节点的前一个指针所指向的位置，当然这是一个 NULL 指针，因为要移除的节点是第一个。
- F9.5(C,D) 因为要删除的节点不是等待列表中的第一个节点，所以要删除节点左侧的节点现在必须指向要删除节点右侧的节点。
- L9.9(10) 如果一个节点位于要删除的节点右侧，则该节点的前一个指针现在必须指向要删除节点的前一个节点。
- L9.9(12) 在所有情况下，.OSTCBFlagNode 字段现在必须指向 NULL，因为要删除的节点在从最初创建该节点的任务中释放后将不再存在。

图 9.6 到 9.9 显示了每种情况的前后状态。括号中的数字对应清单 9.9 中括号中的数字。你应该注意，OS_FlagUnlink() 最多更新三个指针。因为被移除的节点存在于被就绪任务的堆栈上（它由 OSFlagPend() 分配），该节点会自动消失！就挂起于事件标志的任务而言，它甚至不知道 OS_FLAG_NODE 的存在。

### 图 9.6 从等待列表中移除 OS_FLAG_NODE，情况 A。

![](img/48effe1f78ef38c2e815fdb3029fd137_251_0.png)

### 图 9.7 从等待列表中移除 OS_FLAG_NODE，情况 B。

![](img/48effe1f78ef38c2e815fdb3029fd137_251_1.png)

### 图 9.8 从等待列表中移除 OS_FLAG_NODE，情况 C。

![](img/48effe1f78ef38c2e815fdb3029fd137_252_0.png)

### 图 9.9 从等待列表中移除 OS_FLAG_NODE，情况 D。

![](img/48effe1f78ef38c2e815fdb3029fd137_252_1.png)

## 9.05 查找事件标志组的事件，OSFlagAccept()

在不等待的情况下，从事件标志组查找所需事件的代码如清单 9.10 所示。此函数与 OSFlagPend() 非常相似，只是如果事件不存在，调用者不会被挂起（即阻塞）。唯一的两个不同之处是：

- 1. OSFlagAccept() 可以从 ISR（中断服务例程）中调用，而其他一些调用则不能。
- 2. 如果条件不满足，调用不会阻塞，而是简单地返回调用者应检查的错误代码。

### 清单 9.10 在不等待的情况下查找事件标志。

```
OS_FLAGS OSFlagAccept (OS_FLAG_GRP *pgrp, OS_FLAGS flags, INT8U wait_type, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_FLAGS   flags_cur;
    OS_FLAGS   flags_rdy;
    BOOLEAN    consume;

#if OS_ARG_CHK_EN > 0
    if (pgrp == (OS_FLAG_GRP *)0) {
        *err = OS_FLAG_INVALID_PGRP;
        return ((OS_FLAGS)0);
    }

    if (pgrp->OSFlagType != OS_EVENT_TYPE_FLAG) {
        *err = OS_ERR_EVENT_TYPE;
        return ((OS_FLAGS)0);
    }
#endif
    if (wait_type & OS_FLAG_CONSUME) {
        wait_type &= ~OS_FLAG_CONSUME;
        consume  = TRUE;
    } else {
        consume  = FALSE;
    }

    OS_ENTER_CRITICAL();
    switch (wait_type) {
```

