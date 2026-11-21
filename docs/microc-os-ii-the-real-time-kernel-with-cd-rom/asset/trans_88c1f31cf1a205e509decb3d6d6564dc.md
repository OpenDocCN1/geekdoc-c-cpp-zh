

## 8.04 无需等待即可获取互斥量（非阻塞），OSMutexAccept()

如果互斥量不可用，可以在不使任务休眠的情况下获取互斥量。此操作通过调用 OSMutexAccept() 完成，该函数的代码如清单 8.6 所示。

### 清单 8.6 无需等待即可获取互斥量。

```c
INT8U OSMutexAccept (OS_EVENT *pevent, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif

if (OSIntNesting > 0) {
    *err = OS_ERR_PEND_ISR;
    return (0);
}

#if OS_ARG_CHK_EN
    if (pevent == (OS_EVENT *)0) {
        *err = OS_ERR_PEVENT_NULL;
        return (0);
    }
#endif

    OS_ENTER_CRITICAL();
#if OS_ARG_CHK_EN
    if (pevent->OSEventType != OS_EVENT_TYPE_MUTEX) {
        OS_EXIT_CRITICAL();
        *err = OS_ERR_EVENT_TYPE;
        return (0);
    }
#endif

    OS_ENTER_CRITICAL();
if ((pevent->OSEventCnt & OS_MUTEX_KEEP_LOWER_8) == OS_MUTEX_AVAILABLE) {
    pevent->OSEventCnt &= OS_MUTEX_KEEP_UPPER_8;      (3)
    pevent->OSEventCnt |= OSTCBCur->OSTCBPrio;
    pevent->OSEventPtr  = (void *)OSTCBCur;           (4)
    OS_EXIT_CRITICAL();
    *err = OS_NO_ERR;
    return (1);
}
OS_EXIT_CRITICAL();
*err = OS_NO_ERR;
return (0);
}
```

- L.8.6(1) 与其他调用一样，如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSMutexAccept() 首先会确保其未从 ISR 中调用，并执行边界检查。

- L.8.6(2) OSMutexAccept() 随后检查互斥量是否可用（.OSEventCnt 的低 8 位设置为 0xFF）。

- L.8.6(3)

- L.8.6(4) 如果互斥量可用，OSMutexAccept() 通过将互斥量所有者的优先级写入 .OSEventCnt 的低 8 位并链接所有者的 TCB 来获取互斥量。

调用 OSMutexAccept() 的代码需要检查返回值。返回值 0 表示互斥量不可用。返回值 1 表示互斥量可用，调用者可以访问资源。

## 8.05 获取互斥量状态，OSMutexQuery()

OSMutexQuery() 允许你的应用程序获取用作互斥量的 ECB 的快照。该函数的代码如清单 8.7 所示。

### 清单 8.7 获取互斥量状态。

```c
INT8U OSMutexQuery (OS_EVENT *pevent, OS_MUTEX_DATA *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    INT8U     *psrc;
    INT8U     *pdest;

if (OSIntNesting > 0) {
    return (OS_ERR_QUERY_ISR);
}

#if OS_ARG_CHK_EN
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
#endif

OS_ENTER_CRITICAL();
#if OS_ARG_CHK_EN
    if (pevent->OSEventType != OS_EVENT_TYPE_MUTEX) {
        OS_EXIT_CRITICAL();
        return (OS_ERR_EVENT_TYPE);
    }
#endif

pdata->OSMutexPIP = (INT8U)(pevent->OSEventCnt >> 8);
pdata->OSOwnerPrio = (INT8U)(pevent->OSEventCnt & 0x00FF);
if (pdata->OSOwnerPrio == 0xFF) {
    pdata->OSValue = 1;
} else {
    pdata->OSValue = 0;
}

pdata->OSEventGrp = pevent->OSEventGrp;
psrc = &pevent->OSEventTbl[0];
pdest = &pdata->OSEventTbl[0];
#if OS_EVENT_TBL_SIZE > 0
    *pdest++ = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 1
    *pdest++ = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 2
    *pdest++ = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 3
    *pdest++ = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 4
    *pdest++           = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 5
    *pdest++           = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 6
    *pdest++           = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 7
    *pdest             = *psrc;
#endif
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

OSMutexQuery() 接收两个参数：pevent 包含指向互斥量的指针，该指针在创建互斥量时由 OSMutexCreate() 返回；pdata 是指向数据结构（OS_MUTEX_DATA，参见 uCOS_II.H）的指针，该结构保存有关互斥量的信息。因此，你的应用程序需要分配 OS_MUTEX_DATA 类型的变量，用于接收所需互斥量的信息。我决定使用新的数据结构，因为调用者只应关注互斥量特定数据，而非更通用的 OS_EVENT 数据结构。OS_MUTEX_DATA 包含互斥量 PIP（.OSMutexPIP）、拥有互斥量的任务优先级（.OSMutexPrio）以及互斥量值（.OSMutexValue），当互斥量可用时该值设置为 1，不可用时设置为 0。请注意，如果没有任务拥有互斥量，.OSMutexPrio 包含 0xFF。最后，OS_MUTEX_DATA 包含等待互斥量的任务列表（.OSEventTbl[]）和 .OSEventGrp。

- L8.7(1) 与所有互斥量调用一样，OSMutexQuery() 确定调用是否来自 ISR。

- L8.7(2)

- L8.7(3) 如果配置常量 OS_ARG_CHK_EN 设置为 1，OSMutexQuery() 会检查句柄 pevent 不是 NULL 指针，并且 OSMutexCreate() 已创建所指向的 ECB。

- L8.7(4) OSMutexQuery() 随后用相应字段填充 OS_MUTEX_DATA 结构。我们从互斥量的 .OSEventCnt 字段的高 8 位提取 PIP。

- L8.7(5) 接下来，我们从互斥量的 .OSEventCnt 字段的低 8 位获取互斥量值。如果互斥量可用（即，低 8 位设置为 0xFF），则互斥量值假设为 1。

- L8.7(6) 否则，互斥量值为 0（即，不可用，因为它被某个任务拥有）。

- L8.7(7) 最后，互斥量等待列表被复制到 OS_MUTEX_DATA 的相应字段中。出于性能考虑，我决定使用内联代码而不是 for 循环。

## 事件标志管理

µC/OS-II 事件标志由两个元素组成：一系列位（8、16 或 32 位），用于保存组中事件的当前状态，以及等待这些位组合被设置（1）或清除（0）的任务列表。µC/OS-II 提供六种事件标志服务：OSFlagAccept()、OSFlagCreate()、OSFlagDel()、OSFlagPend()、OSFlagPost() 和 OSFlagQuery()。

要启用 µC/OS-II 事件标志服务，必须在 OS_CFG.H 中设置配置常量。具体来说，表 9.1 显示了基于 OS_CFG.H 中配置常量的值而编译哪些服务。请注意，当 OS_FLAG_EN 设置为 0 时，**没有**任何事件标志服务被启用。要启用该功能（即服务），只需将配置常量设置为 1。请注意，OSFlagCreate()、OSFlagPend() 和 OSFlagPost() 不能像其他服务那样单独禁用，因为在启用 µC/OS-II 事件标志管理时，它们始终是必需的。

| µC/OS-II 事件标志服务 | 在 OS_CFG.H 中设置为 1 时启用 |
|---|---|
| OSFlagAccept() | OS_FLAG_ACCEPT_EN |
| OSFlagCreate() | |
| OSFlagDel() | OS_FLAG_DEL_EN |
| OSFlagPend() | |
| OSFlagPost() | |
| OSFlagQuery() | OS_FLAG_QUERY_EN |

图 9.1 显示了一个流程图，以说明任务、ISR 和事件标志之间的关系。请注意，用于表示事件标志组的符号是一系列 8 位，尽管事件标志组可以包含 8、16 或 32 位（参见 OS_CFG.H 中的 OS_FLAGS）。沙漏代表可以通过 OSFlagPend() 调用指定的超时。

如图 9.1 所示，任务或 ISR 可以调用 OSFlagAccept()、OSFlagPost() 或 OSFlagQuery()。但是，只有任务才被允许调用 OSFlagCreate()、OSFlagDel() 或 OSFlagPend()。

### 图 9.1 µC/OS-II 事件标志服务。

![](img/48effe1f78ef38c2e815fdb3029fd137_229_0.png)

## 9.00 事件标志内部

µC/OS-II 的事件标志组由三个元素组成，如 OS_FLAG_GRP 结构（清单 9.1）所示。

### 清单 9.1 事件标志组数据结构。

```c
typedef struct {
    INT8U      OSFlagType;              (1)
    void      *OSFlagWaitList;          (2)
    OS_FLAGS   OSFlagFlags;             (3)
} OS_FLAG_GRP;
```

- L9.1(1) .OSFlagType 是一个变量，用于确保你指向的是一个事件标志组。该字段是结构体的第一个字段，因为它允许 µC/OS-II 服务验证你所指向的结构体类型。例如，如果你将指向事件标志组的指针传递给 OSSemPend()，µC/OS-II 将返回一个错误代码，指示你没有将正确的对象传递给信号量 pend 调用。请注意，事件控制块（ECB）的第一个字节也包含 OS 对象的类型（即，信号量、互斥量、消息邮箱或消息队列）。

- L9.1(2) .OSFlagWaitList 包含等待事件的任务列表。

- L9.1(3) .OSFlagFlags 是一系列标志（即位），用于保存事件的当前状态。使用的位数在编译时决定，可以是 8、16 或 32，具体取决于你在 OS_CFG.H 中为 OS_FLAGS 分配的数据类型。

请注意，事件标志的等待列表与 µC/OS-II 中的其他等待列表不同。对于事件标志，等待列表是通过双向链表实现的，如图 9.2 所示。涉及三个数据结构。OS_FLAG_GRP（如上所述）、OS_TCB（即任务控制块）和 OS_FLAG_NODE，用于跟踪任务正在等待的位以及等待类型（AND 或 OR）。如你所见，涉及大量指针。

