

## 10.03 向邮箱发送消息，OSMboxPost()

将消息存入邮箱的代码如清单 10.4 所示。

### 清单 10.4 向邮箱发布消息，OSMboxPost()。

```c
INT8U OSMboxPost (OS_EVENT *pevent, void *msg)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
    if (msg == (void *)0) {
        return (OS_ERR_POST_NULL_PTR);
    }
    if (pevent->OSEventType != OS_EVENT_TYPE_MBOX) {
        return (OS_ERR_EVENT_TYPE);
    }
#endif
    OS_ENTER_CRITICAL();
    if (pevent->OSEventGrp != 0x00) {
        OS_EventTaskRdy(pevent, msg, OS_STAT_MBOX);
        OS_EXIT_CRITICAL();
        OS_Sched();
        return (OS_NO_ERR);
    }
    if (pevent->OSEventPtr != (void *)0) {
        OS_EXIT_CRITICAL();
        return (OS_MBOX_FULL);
    }
    pevent->OSEventPtr = msg;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

- L10.4(1) 如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSMboxPost() 会检查 pevent 是否不是 NULL 指针，要发布的消息是否不是 NULL 指针，最后确保 ECB 是一个邮箱。
- L10.4(2) OSMboxPost() 随后检查是否有任务正在等待消息到达邮箱。当 ECB 中的 .OSEventGrp 字段包含非零值时，任务正在等待。
- L10.4(3) 等待消息的最高优先级任务由 OS_EventTaskRdy() 从等待列表中移除 [参见第 6.05 节，“使任务就绪，OS_EventTaskRdy()”]，并且该任务被设置为可运行。
- L10.4(4) 随后调用 OS_Sched() 以查看被设置就绪的任务是否现在是可运行的最高优先级任务。如果是，则会发生上下文切换 [仅当 OSMboxPost() 从任务中调用时]，并且就绪任务将被执行。如果就绪任务不是最高优先级任务，OS_Sched() 将返回，并且调用 OSMboxPost() 的任务继续执行。
- L10.4(5) 此时，没有任务在指定邮箱处等待消息。OSMboxPost() 随后检查邮箱中是否已经有一条消息。因为邮箱只能容纳一条消息，如果出现这种情况，将返回一个错误代码。
- L10.4(6) 如果没有任务在等待消息到达邮箱，则将消息指针保存在邮箱中。将指针存储在邮箱中允许下一个任务调用 OSMboxPend() 立即获取消息。

请注意，如果 OSMboxPost() 由 ISR 调用，则不会发生上下文切换，因为仅在 ISR 完成时调用 OSIntExit() 并且从最后一个嵌套 ISR 时，才会从 ISR 进行上下文切换（参见第 3.10 节，“µC/OS-II 下的中断”）。

## 10.04 向邮箱发送消息，OSMboxPostOpt()

您也可以使用名为 OSMboxPostOpt() 的备用且功能更强大的函数向邮箱发布消息。有两个发布调用用于与 µC/OS-II 早期版本保持向后兼容。OSMboxPostOpt() 是较新的函数，可以替代 OSMboxPost()。此外，OSMboxPostOpt() 允许向所有在邮箱上等待的任务（即广播）发布消息。将消息存入邮箱的代码如清单 10.5 所示。

### 清单 10.5 向邮箱发布消息，OSMboxPostOpt()。

```c
INT8U OSMboxPostOpt (OS_EVENT *pevent, void *msg, INT8U opt)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return (OS_ERR_PEVENT_NULL);
    }
    if (msg == (void *)0) {
        return (OS_ERR_POST_NULL_PTR);
    }
    if (pevent->OSEventType != OS_EVENT_TYPE_MBOX) {
        return (OS_ERR_EVENT_TYPE);
    }
#endif
    OS_ENTER_CRITICAL();
    if (pevent->OSEventGrp != 0x00) {
        if ((opt & OS_POST_OPT_BROADCAST) != 0x00) {
            while (pevent->OSEventGrp != 0x00) {
                OS_EventTaskRdy(pevent, msg, OS_STAT_MBOX);
            }
        } else {
            OS_EventTaskRdy(pevent, msg, OS_STAT_MBOX);
        }
        OS_EXIT_CRITICAL();
        OS_Sched();
        return (OS_NO_ERR);
    }
    if (pevent->OSEventPtr != (void *)0) {
        OS_EXIT_CRITICAL();
        return (OS_MBOX_FULL);
    }
    pevent->OSEventPtr = msg;
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

- L10.5(1) 如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSMboxPostOpt() 会检查 pevent 是否不是 NULL 指针，要发布的消息是否不是 NULL 指针，最后检查以确保 ECB 是一个邮箱。
- L10.5(2) OSMboxPostOpt() 随后检查是否有任务正在等待消息到达邮箱。当 ECB 中的 .OSEventGrp 字段包含非零值时，任务正在等待。
- L10.5(5) 如果在 opt 参数中设置了 OS_POST_OPT_BROADCAST 位，则所有等待消息的任务都将接收该消息。所有等待消息的任务都由 OS_EventTaskRdy() 从等待列表中移除 [参见第 6.05 节，“使任务就绪，OS_EventTaskRdy()”]。您应该注意，中断禁用时间与等待从邮箱接收消息的任务数量成正比。
- L10.5(6) 如果未请求广播，则只有等待消息的最高优先级任务被设置为可运行。等待消息的最高优先级任务由 OS_EventTaskRdy() 从等待列表中移除。
- L10.5(7) 随后调用 OS_Sched() 以查看被设置就绪的任务是否现在是可运行的最高优先级任务。如果是，则会发生上下文切换 [仅当 OSMboxPostOpt() 从任务中调用时]，并且就绪任务将被执行。如果就绪任务不是最高优先级任务，OS_Sched() 将返回，并且调用 OSMboxPostOpt() 的任务继续执行。
- L10.5(8) 如果没有任务在等待消息，则要发布的消息需要放入邮箱。在这种情况下，OSMboxPostOpt() 确保邮箱中没有已经有一条消息。请记住，邮箱只能包含一条消息。如果尝试向已满的邮箱添加消息，将返回一个错误代码。
- L10.5(9) OSMboxPostOpt() 随后将消息存入邮箱。

请注意，如果 OSMboxPostOpt() 由 ISR 调用，则不会发生上下文切换，因为仅在 ISR 完成时调用 OSIntExit() 并且从最后一个嵌套 ISR 时，才会从 ISR 进行上下文切换（参见第 3.10 节，“µC/OS-II 下的中断”）。

## 10.05 获取消息而不等待（非阻塞），OSMboxAccept()

如果邮箱为空，您可以在不使任务休眠的情况下从邮箱获取消息。通过调用 OSMboxAccept() 来完成此操作，如清单 10.6 所示。

### 清单 10.6 获取消息而不等待。

```c
void *OSMboxAccept (OS_EVENT *pevent)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
void      *msg;

#if OS_ARG_CHK_EN > 0
    if (pevent == (OS_EVENT *)0) {
        return ((void *)0);
    }
    if (pevent->OSEventType != OS_EVENT_TYPE_MBOX) {
        return ((void *)0);
    }
#endif
    OS_ENTER_CRITICAL();
    msg = pevent->OSEventPtr;
    pevent->OSEventPtr = (void *)0;
    OS_EXIT_CRITICAL();
    return (msg);
}
```

- L10.6(1)
- L10.6(2) 如果在 OS_CFG.H 中将 OS_ARG_CHK_EN 设置为 1，OSMboxAccept() 首先检查 pevent 是否不是 NULL 指针，并且 pevent 指向的 ECB 是否由 OSMboxCreate() 创建。
- L10.6(3) OSMboxAccept() 随后获取邮箱的当前内容，以确定是否有可用消息（即非 NULL 指针）。
- L10.6(4) 如果有可用消息，则邮箱被清空。您应该注意，即使消息已经包含 NULL 指针，也会执行此操作。此操作是出于性能考虑而执行的。
- L10.6(5) 最后，邮箱的原始内容将返回给调用者。

调用 OSMboxAccept() 的代码必须检查返回值。如果 OSMboxAccept() 返回 NULL 指针，则表示没有可用消息。非 NULL 指针表示消息已存入邮箱。ISR 应使用 OSMboxAccept() 而不是 OSMboxPend()。

您可以使用 OSMboxAccept() 刷新（即清空）邮箱的内容。

## 10.06 获取邮箱状态，OSMboxQuery()

OSMboxQuery() 允许您的应用程序获取用于消息邮箱的 ECB 的快照。此函数的代码如清单 10.7 所示。OSMboxQuery() 传递两个参数：pevent 包含指向消息邮箱的指针，该指针在创建邮箱时由 OSMboxCreate() 返回；pdata 是指向数据结构（OS_MBOX_DATA，参见 uCOS_II.H）的指针，该结构包含有关消息邮箱的信息。您的应用程序需要分配一个 OS_MBOX_DATA 类型的变量，用于接收所需邮箱的信息。我决定使用一个新数据结构，因为调用者只应关心邮箱特定的数据，而不是包含两个额外字段（.OSEventCnt 和 .OSEventType）的更通用的 OS_EVENT 数据结构。

