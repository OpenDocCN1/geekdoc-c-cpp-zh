

## 3.03 任务控制块 (OS_TCB)

当创建任务时，会为其分配一个任务控制块，OS_TCB（清单 3.4）。任务控制块是 µC/OS-II 用于在任务被抢占时维护任务状态的数据结构。当任务重新获得 CPU 控制权时，任务控制块允许任务从中断处恢复执行。所有 OS_TCB 都位于 RAM 中。你应该注意，我组织了其字段以允许数据结构打包，同时保持成员的逻辑分组。

### 清单 3.4 µC/OS-II 任务控制块。

```
typedef struct os_tcb {
    OS_STK        *OSTCBStkPtr;

#if OS_TASK_CREATE_EXT_EN > 0
    void          *OSTCBExtPtr;
    OS_STK        *OSTCBStkBottom;
    INT32U        OSTCBStkSize;
    INT16U        OSTCBOpt;
    INT16U        OSTCBId;
#endif

    struct os_tcb *OSTCBNext;
    struct os_tcb *OSTCBPrev;

#if ((OS_Q_EN > 0) && (OS_MAX_QS > 0)) || (OS_MBOX_EN > 0) || (OS_SEM_EN > 0) || (OS_MUTEX_EN > 0)
    OS_EVENT      *OSTCBEventPtr;
#endif

#if ((OS_Q_EN > 0) && (OS_MAX_QS > 0)) || (OS_MBOX_EN > 0)
    void          *OSTCBMsg;
#endif

#if (OS_VERSION >= 251) && (OS_FLAG_EN > 0) && (OS_MAX_FLAGS > 0)
#if OS_TASK_DEL_EN > 0
    OS_FLAG_NODE  *OSTCBFlagNode;
#endif
    OS_FLAGS      OSTCBFlagsRdy;
#endif

    INT16U        OSTCBDly;
    INT8U         OSTCBStat;
    INT8U         OSTCBPrio;

    INT8U         OSTCBX;
    INT8U         OSTCBY;
    INT8U         OSTCBBitX;
    INT8U         OSTCBBitY;
#if OS_TASK_DEL_EN > 0
BOOLEAN OSTCBDelReq;
#endif
} OS_TCB;
```

- .OSTCBStkPtr 包含指向任务当前栈顶的指针。µC/OS-II 允许每个任务拥有自己的栈，同样重要的是，每个栈可以是任意大小。一些商业内核假设所有栈大小相同，除非你编写复杂的钩子。当所有任务都有不同的栈需求时，这种限制会浪费 RAM，因为必须为所有任务分配最大预期栈大小。.OSTCBStkPtr 应该是 OS_TCB 数据结构中唯一从汇编语言代码（来自上下文切换代码）访问的字段。我决定将 .OSTCBStkPtr 放在结构体的第一个条目中，以便从汇编语言代码更轻松地访问此字段（它应该位于偏移量零处）。

- .OSTCBExtPtr 是指向用户可定义的任务控制块扩展的指针，它允许你或 µC/OS-II 的用户扩展任务控制块，而无需更改 µC/OS-II 的源代码。.OSTCBExtPtr 仅由 OSTaskCreateExt() 使用，因此你需要将 OS_CFG.H 中的 OS_TASK_CREATE_EXT_EN 设置为 1 以启用此字段。启用后，你可以使用 .OSTCBExtPtr 指向包含任务名称的数据结构，以跟踪任务的执行时间，或跟踪任务被切换入的次数（参见第 1 章中的示例 #3）。请注意，我决定将此指针紧跟在栈指针之后，以防你需要从汇编语言访问此字段。此位置使从数据结构开头计算偏移量更容易。

- .OSTCBStkBottom 是指向任务栈底的指针。如果处理器的栈从高内存位置向低内存位置增长，则 .OSTCBStkBottom 指向栈的最低有效内存位置。同样，如果处理器的栈从低内存位置向高内存位置增长，则 .OSTCBStkBottom 指向最高有效栈地址。.OSTCBStkBottom 由 OSTaskStkChk() 用于在运行时检查任务的栈大小，这允许你确定每个栈可用的空闲栈空间大小。只有当你使用 OSTaskCreateExt() 创建任务时，才能进行栈检查，因此你需要将 OS_CFG.H 中的 OS_TASK_CREATE_EXT_EN 设置为 1 以启用此字段。

- .OSTCBStkSize 以元素数量而非字节数保存栈的大小（OS_STK 在 OS_CPU.H 中声明），这意味着如果栈包含 1,000 个条目且每个条目宽 32 位，则栈的实际大小为 4,000 字节。同样，条目宽 16 位的栈对于相同的 1,000 个条目包含 2,000 字节。.OSTCBStkSize 由 OSTaskStkChk() 使用。同样，此字段仅在你将 OS_CFG.H 中的 OS_TASK_CREATE_EXT_EN 设置为 1 时有效。

- .OSTCBOpt 保存可以传递给 OSTaskCreateExt() 的选项，因此此字段仅在你将 OS_CFG.H 中的 OS_TASK_CREATE_EXT_EN 设置为 1 时有效。µC/OS-II 目前仅定义三个选项（参见 uCOS_II.H）：OS_TASK_OPT_STK_CHK、OS_TASK_OPT_STK_CLR 和 OS_TASK_OPT_SAVE_FP。

- OS_TASK_OPT_STK_CHK 用于指示 OSTaskCreateExt() 为正在创建的任务启用栈检查。µC/OS-II 不会自动执行栈检查，因为我不想在你确实想要进行栈检查之前浪费宝贵的 CPU 时间。栈检查由你的应用程序代码通过调用 OSTaskStkChk() 执行（参见第 4 章，“任务管理”）。

- OS_TASK_OPT_STK_CLR 表示在创建任务时需要清除栈（即，µC/OS-II 在栈的每个位置写入零）。只有当你打算进行栈检查时，才需要清除栈。如果你不指定 OS_TASK_OPT_STK_CLR 然后创建和删除任务，栈检查会报告不正确的栈使用情况。如果你在任务创建后从不删除任务，并且启动代码清除了所有 RAM，则可以通过**不**指定此选项来节省宝贵的执行时间。传递 OS_TASK_OPT_STK_CLR 会增加 OSTaskCreateExt() 的执行时间，因为它会清除栈的内容。你的栈越大，所需时间越长。同样，栈检查由你的应用程序代码调用，而不是由 µC/OS-II 自动调用。

- OS_TASK_OPT_SAVE_FP 告诉 OSTaskCreateExt() 该任务将执行浮点运算。如果处理器提供硬件辅助浮点功能，则需要为正在创建的任务以及在上下文切换期间保存浮点寄存器。

- .OSTCBId 用于保存任务的标识符。此字段当前未使用，仅为未来扩展而保留。

- .OSTCBNext 和 .OSTCBPrev 用于双向链接 OS_TCB。OSTimeTick() 使用由 .OSTCBNext 指向的 OS_TCB 的前向链接链来更新每个任务的 .OSTCBDly 字段。每个任务的 OS_TCB 在创建任务时链接（使用两个指针），并在删除任务时从列表中移除。双向链表允许链中的元素快速插入或移除。

- .OSTCBEventPtr 是指向事件控制块的指针，稍后将描述（参见第 6 章，“内核结构”）。

- .OSTCBMsg 是指向发送给任务的消息的指针。此字段的用法稍后将描述（参见第 10 和 11 章）。

- .OSTCBFlagNode 是指向事件标志节点的指针（参见第 9 章，“事件标志管理”）。此字段仅由 OSTaskDel() 在删除等待事件标志组的任务时使用。此字段仅在 OS_CFG.H 中的 OS_FLAG_EN 设置为 1 时存在于 OS_TCB 中。

- .OSTCBFlagsRdy 包含在任务等待事件标志组时使任务准备好运行的事件标志（参见第 9 章，“事件标志管理”）。此字段仅在 OS_CFG.H 中的 OS_FLAG_EN 设置为 1 时存在于 OS_TCB 中。

- .OSTCBDly 用于任务需要延迟一定数量的时钟滴答，或任务需要带超时等待事件发生的情况。在此情况下，此字段包含任务允许等待事件发生的时钟滴答数。当此变量为 0 时，任务未延迟或在等待事件时没有超时。

- .OSTCBStat 包含任务的状态。当 .OSTCBStat 为 OS_STAT_READY 时，任务准备好运行。µC/OS-II 可以将其他值赋给 .OSTCBStat，这些值在 uCOS_II.H 中描述（参见 OS_STAT_???）。

- .OSTCBPrio 包含任务优先级。高优先级任务具有较低的 .OSTCBPrio 值（即，数字越低，实际优先级越高）。

- .OSTCBX、.OSTCBY、.OSTCBBitX 和 .OSTCBBitY 用于加速使任务准备好运行或使任务等待事件的过程（以避免在运行时计算这些值）。这些字段的值在创建任务或更改任务优先级时计算。这些值的获取方式如清单 3.5 所示。

### 清单 3.5 计算 OS_TCB 成员。

```
.OSTCBY = priority >> 3;
.OSTCBBitY = OSMapTbl[priority >> 3];
.OSTCBX = priority & 0x07;
.OSTCBBitX = OSMapTbl[priority & 0x07];
```

- .OSTCBDelReq 是一个布尔值，用于指示任务是否请求删除当前任务。此字段的用法稍后将描述（参见第 4 章，“任务管理”）。此字段仅在 OS_CFG.H 中的 OS_TASK_DEL_EN 设置为 1 时存在于 OS_TCB 中。

你可能已经注意到，OS_TCB 结构中的一些字段被条件编译语句包围。这种包装是为了允许你在不需要 µC/OS-II 提供的所有功能时减少 µC/OS-II 所需的 RAM 数量。

应用程序可以拥有的最大任务数（OS_MAX_TASKS）在 OS_CFG.H 中指定，并决定为你的应用程序分配的 OS_TCB 数量。你可以通过将 OS_MAX_TASKS 设置为应用程序实际需要的任务数量来减少所需的 RAM 数量。所有 OS_TCB 都放置在 OSTCBTbl[] 中。请注意，µC/OS-II 为内部使用分配了 OS_N_SYS_TASKS（参见 uCOS_II.H）个额外的 OS_TCB。目前，一个 OS_TCB 用于空闲任务，另一个用于统计任务（如果 OS_CFG.H 中的 OS_TASK_STAT_EN 设置为 1）。当 µC/OS-II 初始化时，表中的所有 OS_TCB 都链接成一个空闲 OS_TCB 的单链表，如图 3.3 所示。当创建任务时，OSTCBFreeList 指向的 OS_TCB 被分配给任务，并且 OSTCBFreeList 调整为指向链中的下一个 OS_TCB。当删除任务时，其 OS_TCB 会返回到空闲 OS_TCB 列表中。

### 图 3.3 空闲 OS_TCB 列表。

![](img/48effe1f78ef38c2e815fdb3029fd137_113_0.png)

