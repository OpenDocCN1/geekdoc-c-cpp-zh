

## 图 9.2 事件标志组、事件标志节点和 TCB 之间的关系。

![](img/48effe1f78ef38c2e815fdb3029fd137_230_0.png)

当任务希望等待事件标志组的位时，会创建一个 OS_FLAG_NODE，当事件发生时，该节点会被销毁。换句话说，节点由 OSFlagPend() 创建，我们稍后将看到。在讨论此内容之前，让我们先看看 OS_FLAG_NODE 数据结构。

## 清单 9.2 事件标志组节点数据结构。

```c
typedef struct {
    void    *OSFlagNodeNext;                 (1)
    void    *OSFlagNodePrev;
    void    *OSFlagNodeTCB;                  (2)
    void    *OSFlagNodeFlagGrp;              (3)
    OS_FLAGS OSFlagNodeFlags;                (4)
    INT8U   OSFlagNodeWaitType;              (5)
} OS_FLAG_NODE;
```

- L9.2(1) .OSFlagNodeNext 和 .OSFlagNodePrev 用于维护 OS_FLAG_NODE 的双向链表。双向链表使我们可以轻松地插入，尤其是从等待列表中删除节点。

- L9.2(2) .OSFlagNodeTCB 用于指向等待属于事件标志组的标志的任务的 TCB。换句话说，此指针使我们知道哪个任务正在等待指定的标志。

- L9.2(3) .OSFlagNodeFlagGrp 允许链接回事件标志组。在从双向链表中删除节点时使用此指针，并且当需要删除挂起任务时，OSTaskDel() 需要它。

- L9.2(4) .OSFlagNodeFlags 包含任务正在等待的标志的位模式。例如，您的任务可能已执行 OSFlagPend() 并指定任务要等待位 0、4、6 和 7（位 0 是最右侧的位）。在这种情况下，.OSFlagNodeFlags 包含 0xD1。根据数据类型 OS_FLAGS 的大小，.OSFlagNodeFlags 可以是 8、16 或 32 位。OS_FLAGS 在您的应用程序配置文件中指定，即 OS_CFG.H。由于 uC/OS-II 和移植代码以源代码形式提供，您可以轻松更改事件标志组中的位数，以满足特定应用程序或产品的要求。将位数限制为 8 的原因是减少应用程序的 RAM 和 ROM。但是，为了最大限度地提高应用程序的可移植性，您应将 OS_FLAGS 设置为 INT32U 数据类型。

- L9.2(5) OS_FLAG_NODE 数据结构的最后一个成员是 OSFlagNodeWaitType，它决定任务是等待事件标志组中与 OSFlagNodeFlags 匹配的 ALL（即 AND 等待）位，还是等待其中 ANY（即 OR 等待）位。OSFlagNodeWaitType 可以设置为

```
OS_FLAG_WAIT_CLR_ALL
OS_FLAG_WAIT_CLR_AND
OS_FLAG_WAIT_CLR_ANY
OS_FLAG_WAIT_CLR_OR
OS_FLAG_WAIT_SET_ALL
OS_FLAG_WAIT_SET_AND
OS_FLAG_WAIT_SET_ANY
OS_FLAG_WAIT_SET_OR
```

应注意，AND 和 ALL 含义相同，两者均可使用。我更倾向于使用 OS_FLAG_WAIT_???_ALL，因为它更明显，但您当然可以使用 OS_FLAG_WAIT_???_AND。同样，OR 和 ANY 含义相同，两者均可使用。同样，我更倾向于使用 OS_FLAG_WAIT_???_ANY，因为它更明显，但您也可以使用 OS_FLAG_WAIT_???_OR。还需要注意的是，您可以等待位被置位或清除。

## 9.01 创建事件标志组，OSFlagCreate()

创建事件标志组的代码如清单 9.3 所示。

## 清单 9.3 创建事件标志组。

```c
OS_FLAG_GRP *OSFlagCreate (OS_FLAGS flags, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
OS_FLAG_GRP *pgrp;

if (OSIntNesting > 0) {
   *err = OS_ERR_CREATE_ISR;
   return ((OS_FLAG_GRP *)0);
}

OS_ENTER_CRITICAL();
pgrp = OSFlagFreeList;
if (pgrp != (OS_FLAG_GRP *)0) {
    OSFlagFreeList = (OS_FLAG_GRP *)OSFlagFreeList->OSFlagWaitList;
    pgrp->OSFlagType = OS_EVENT_TYPE_FLAG;
    pgrp->OSFlagFlags = flags;
    pgrp->OSFlagWaitList = (void *)0;
    OS_EXIT_CRITICAL();
    *err = OS_NO_ERR;
} else {
    OS_EXIT_CRITICAL();
    *err = OS_FLAG_GRP_DEPLETED;
}
return (pgrp);
}
```

- L9.3(1) OSFlagCreate() 首先确保它不是从 ISR 调用的，因为这是不允许的。

- L9.3(2) OSFlagCreate() 然后尝试从空闲列表中获取一个空闲事件标志组（即 OS_FLAG_GRP）。

- L9.3(3) 非 NULL 指针表示事件标志组可用。

分配组后，会调整空闲列表指针。请注意，您可以创建的事件标志组数量由应用程序 OS_CFG.H 中定义的 #define 常量 OS_MAX_FLAGS 决定。

OSFlagCreate() 然后填充事件标志组中的字段。OS_EVENT_TYPE_FLAG 表示此控制块是一个事件标志组。由于此字段在数据结构中排在第一位，因此它位于偏移量零处。在 µC/OS-II 中，事件标志组或用于信号量、邮箱、队列和互斥量的事件控制块的第一个字节表示内核对象的类型。此过程允许我们检查是否指向正确的对象。

OSFlagCreate() 然后将事件标志的初始值存储到事件标志组中。通常，您将标志初始化为全 0，但是，如果您正在检查清除的位，则可以将标志初始化为全 1。

因为我们正在创建该组，因此没有任务在等待该组，因此等待列表指针初始化为 NULL。

返回指向创建的事件标志组的指针。如果没有更多组可用，OSFlagCreate() 返回一个 NULL 指针。

## 图 9.3 OSFlagCreate() 返回前的事件标志组。

![](img/48effe1f78ef38c2e815fdb3029fd137_233_0.png)

## 9.02 删除事件标志组，OSFlagDel()

删除事件标志组的代码如清单 9.4 所示。

## 清单 9.4 删除事件标志组。

```c
OS_FLAG_GRP *OSFlagDel (OS_FLAG_GRP *pgrp, INT8U opt, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
BOOLEAN        tasks_waiting;
OS_FLAG_NODE  *pnode;

if (OSIntNesting > 0) {
    *err = OS_ERR_DEL_ISR;
    return (pgrp);
}

#if OS_ARG_CHK_EN > 0
if (pgrp == (OS_FLAG_GRP *)0) {
    *err = OS_FLAG_INVALID_PGRP;
    return (pgrp);
}

if (pgrp->OSFlagType != OS_EVENT_TYPE_FLAG) {
    *err = OS_ERR_EVENT_TYPE;
    return (pgrp);
}

#endif
OS_ENTER_CRITICAL();
if (pgrp->OSFlagWaitList != (void *)0) {
    tasks_waiting = TRUE;
} else {
    tasks_waiting = FALSE;
}

switch (opt) {
case OS_DEL_NO_PEND:
    if (tasks_waiting == FALSE) {
        pgrp->OSFlagType        = OS_EVENT_TYPE_UNUSED;
        pgrp->OSFlagWaitList    = (void *)OSFlagFreeList;
        OSFlagFreeList          = pgrp;
        OS_EXIT_CRITICAL();
        *err                    = OS_NO_ERR;
        return ((OS_FLAG_GRP *)0);
    } else {
        OS_EXIT_CRITICAL();
        *err                    = OS_ERR_TASK_WAITING;
        return (pgrp);
    }
case OS_DEL_ALWAYS:
    pnode = pgrp->OSFlagWaitList;
    while (pnode != (OS_FLAG_NODE *)0) {
        OS_FlagTaskRdy(pnode, (OS_FLAGS)0);
        pnode = pnode->OSFlagNodeNext;
    }

    pgrp->OSFlagType        = OS_EVENT_TYPE_UNUSED;
    pgrp->OSFlagWaitList    = (void *)OSFlagFreeList;
    OSFlagFreeList          = pgrp;
    OS_EXIT_CRITICAL();
    if (tasks_waiting == TRUE) {
        OS_Sched();
    }

    *err = OS_NO_ERR;
    return ((OS_FLAG_GRP *)0);

default:
    OS_EXIT_CRITICAL();
    *err = OS_ERR_INVALID_OPT;
    return (pgrp);
}
```

应谨慎使用此函数，因为多个任务可能尝试访问已删除的事件标志组。一般来说，在删除事件标志组之前，应先删除所有访问该事件标志组的任务。

- L9.4(1) OSFlagDel() 首先确保此函数不是从 ISR 调用的，因为这是不允许的。

- L9.4(3) 然后我们验证传递给 OSFlagDel() 的参数。首先，我们确保 pgrp 不是 NULL 指针，并且 pgrp 指向一个事件标志组。请注意，此代码是有条件编译的，因此，如果 OS_ARG_CHK_EN 设置为 0，则不会编译此代码。此过程是为了允许您减少此模块所需的代码空间。

- L9.4(4) OSFlagDel() 然后确定是否有任务正在等待事件标志组，并相应地设置局部布尔变量 tasks_waiting。

根据调用中传递的选项（即 opt），OSFlagDel() 仅在没有任务挂起于事件标志组时（opt == OS_DEL_NO_PEND）删除该事件标志组，或者即使有任务正在等待也删除该事件标志组（opt == OS_DEL_ALWAYS）。

