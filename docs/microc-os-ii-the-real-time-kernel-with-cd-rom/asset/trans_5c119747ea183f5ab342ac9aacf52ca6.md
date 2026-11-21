

## 11.08 获取队列状态，OSQQuery()

OSQQuery() 允许您的应用程序获取消息队列内容的快照。该函数的代码如清单 11.9 所示。OSQQuery() 传递两个参数：pevent 包含指向消息队列的指针，该指针由 OSQCreate() 在创建队列时返回；pdata 是指向数据结构（OS_Q_DATA，参见 uCOS_II.H）的指针，该结构包含有关消息队列的信息。因此，您的应用程序需要分配一个 OS_Q_DATA 类型的变量，以接收所需队列的信息。OS_Q_DATA 包含以下字段：

- .OSMsg 包含 .OSQOut 指向的内容（如果队列中有条目）。如果队列为空，.OSMsg 将包含一个 NULL 指针。
- .OSNMsgs 包含队列中的消息数量（即 .OSQEntries 的副本）。
- .OSQSize 包含队列的大小（条目数）。
- .OSQTbl[]
- .OSEventGrp 包含消息队列等待列表的快照。因此，OSQQuery() 的调用者可以确定有多少个任务正在等待队列。

```
Listing 11.9 Obtaining the status of a queue.

INT8U OSQQuery (OS_EVENT *pevent, OS_Q_DATA *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    OS_Q *pq;
    INT8U *psrc;
    INT8U *pdest;

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
    if (pevent->OSEventType != OS_EVENT_TYPE_Q) {
        return (OS_ERR_EVENT_TYPE);
    }
#endif

OS_ENTER_CRITICAL();
pdata->OSEventGrp = pevent->OSEventGrp;
psrc = &pevent->OSEventTbl[0];
pdest = &pdata->OSEventTbl[0];

#if OS_EVENT_TBL_SIZE > 0
    *pdest++ = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 1
    *pdest++      = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 2
    *pdest++      = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 3
    *pdest++      = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 4
    *pdest++      = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 5
    *pdest++      = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 6
    *pdest++      = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 7
    *pdest        = *psrc;
#endif
    pq = (OS_Q *)pevent->OSEventPtr;
    if (pq->OSQEntries > 0) {
        pdata->OSMsg = *pq->OSQout;
    } else {
        pdata->OSMsg = (void *)0;
    }
    pdata->OSNMsgs = pq->OSQEntries;
    pdata->OSQSize = pq->OSQSize;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

- L11.9(1)
- L11.9(2) 与往常一样，如果 OS_ARG_CHK_EN 设置为 1，OSQQuery() 会检查 pevent 不是 NULL 指针，并且它指向包含队列的 ECB。
- L11.9(3) OSQQuery() 随后复制等待列表。您应该注意，我决定将复制作为内联代码，而不是使用循环，出于性能考虑。
- L11.9(4) 如果队列不为空，最旧的消息将从队列中提取（但不删除）并复制到 .OSMsg。换句话说，OSQQuery() 不会移动 .OSQout 指针。如果队列中没有消息，.OSMsg 包含一个 NULL 指针。
- L11.9(5)
- L11.9(6) 最后，当前条目数和队列大小分别放置在 OS_Q_DATA 结构的 .OSNMsgs 和 .OSQSize 字段中。

## 11.09 读取模拟输入时使用消息队列

在控制应用中，定期读取模拟输入通常很有用。要完成此任务，请创建一个名为 OSTimeDly() 的任务 [参见第 5.00 节，“延迟任务，OSTimeDly()”] 并指定所需的采样周期。

如清单 11.5 所示，您可以改用消息队列，并让您的任务带超时地 pend 在队列上。超时对应所需的采样周期。如果没有其他任务向队列发送消息，则在指定超时后恢复任务，这基本上模拟了 OSTimeDly() 函数。

您可能会好奇，既然 OSTimeDly() 已经足够好用，我为什么决定使用队列。通过添加队列，其他任务可以通过发送消息来中止等待，从而强制立即转换。如果您为消息添加一些智能，您可以告诉模数转换器（ADC）任务转换特定通道，告诉任务提高采样率，等等。换句话说，您可以对任务说：“你现在能为我转换模拟输入 3 吗？”在服务完消息后，任务会在队列上发起 pend，这会重新启动扫描过程。

### 图 11.5 读取模拟输入。

![](img/48effe1f78ef38c2e815fdb3029fd137_300_0.png)

## 11.10 将队列用作计数信号量

消息队列可以通过初始化并加载与可用资源数量相同数量的非 NULL 指针 [(void *)1 效果良好] 来用作计数信号量。请求信号量的任务调用 OSQPend()，并通过调用 OSQPost() 释放信号量。清单 11.10 展示了此过程的工作原理。如果您的应用程序只需要计数信号量和消息队列（此时不需要信号量服务），您可以使用此技术来节省代码空间。在这种情况下，将 OS_SEM_EN 设置为 0，仅使用队列而不同时使用队列和信号量。请注意，此技术为信号量守护的每个资源消耗一个指针大小的变量，并需要一个队列控制块。换句话说，您正在牺牲数据空间（即 RAM）以节省代码空间。此外，消息队列服务比信号量服务慢。如果您的计数信号量（在此情况下为队列）守护大量资源，此技术效率非常低（因为您需要一个大型指针数组）。

### 清单 11.10 将队列用作计数信号量。

```
OS_EVENT *QSem;
void *QMsgTbl[N_RESOURCES];

void main (void)
{
    OSInit();
    .
    .
    QSem = OSQCreate(&QMsgTbl[0], N_RESOURCES);
    for (i = 0; i < N_RESOURCES; i++) {
        OSQPost(QSem, (void *)1);
    }
    .
    .
    OSTaskCreate(Task1, ..., ..., ...);
    .
    .
    OSStart();
}

void Task1 (void *pdata)
{
    INT8U err;

    for (;;) {
        OSQPend(&QSem, 0, &err);    /* Obtain access to resource(s) */
        .
            .    /* Task has semaphore, access resource(s) */
            .
        OSQPost(QSem, (void *)1);   /* Release access to resource(s) */
    }
}
```

## 内存管理

您的应用程序可以使用任何 ANSI C 编译器的 malloc() 和 free() 函数分别分配和释放动态内存。但是，在嵌入式实时系统中使用 malloc() 和 free() 是危险的，因为最终，由于碎片化，您可能无法获得单个连续内存区域。碎片化是大量独立空闲区域的发展（即，总空闲内存被碎片化为小的、非连续的片段）。malloc() 和 free() 的执行时间也通常是不确定的，因为用于查找连续空闲内存块的算法。

µC/OS-II 提供了 malloc() 和 free() 的替代方案，允许您的应用程序从由连续内存区域组成的分区中获取固定大小的内存块，如图 12.1 所示。所有内存块大小相同，分区包含整数个块。这些内存块的分配和释放在常数时间内完成，并且是确定性的。

如图 12.2 所示，可以存在多个内存分区，因此您的应用程序可以获取不同大小的内存块。但是，特定内存块必须返回到其来源的分区。这种内存管理不受碎片化影响。

要启用 µC/OS-II 内存管理服务，您必须在 OS_CFG.H 中设置配置常量。具体来说，表 12.1 显示了基于 OS_CFG.H 中配置常量的值编译哪些服务。您应该注意，当 OS_MEM_EN 设置为 0 时，未启用任何内存管理服务。要启用表 12.1 中列出的特定功能（即服务），只需将配置常量设置为 1。您会注意到，OSMemCreate()、OSMemGet() 和 OSMemPut() 不能像其他服务那样单独禁用。这是因为在启用 µC/OS-II 内存管理时，它们始终是必需的。

