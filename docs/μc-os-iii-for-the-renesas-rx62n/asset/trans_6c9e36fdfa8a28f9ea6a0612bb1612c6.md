

等待信号量被发出。这允许调用任务执行其他 post 函数（如有需要），并使所有 post 同时生效。请注意，OS_OPT_POST_NO_SCHED 是“可叠加”的，这意味着它可以与前面的任一选项一起使用。您可以指定：

- OS_OPT_POST_1
- OS_OPT_POST_ALL
- OS_OPT_POST_1 + OS_OPT_POST_NO_SCHED
- OS_OPT_POST_ALL + OS_OPT_POST_NO_SCHED

## OS 信号量

![](img/ef2060a572efd7e3a5e73acf821080ba_275_0.png)

图 14-6 等待信号量的任务

L14-5(3) OSSemPost() 根据调用结果返回一个错误代码。如果调用成功，err 将包含 OS_ERR_NONE。否则，错误代码将指示错误原因（有关 OSSemPost() 的可能错误代码列表，请参见第 383 页的附录 A，“µC/OS-III API 参考”。）

## 14-2 任务信号量

使用信号量对任务进行信号通知是一种非常流行的同步方法，在 μC/OS-III 中，每个任务都有自己的内置信号量。此功能不仅简化了代码，而且比使用单独的信号量对象更高效。内置到每个任务中的信号量如图 14-7 所示。

μC/OS-III 中的任务信号量服务以 OSTaskSem???() 前缀开头，应用程序员可用的服务在附录 A，“µC/OS-III API 参考”第 383 页中有描述。任务信号量内置于 μC/OS-III 中，不能像其他服务那样在编译时禁用。任务信号量的代码位于 OS_TASK.C 中。

如果代码在事件发生时知道应向哪个任务发送信号，请使用此功能。例如，如果收到以太网控制器的中断，请通知负责处理接收到的数据包的任务，因为最好使用任务而不是 ISR 来执行此处理。

![](img/ef2060a572efd7e3a5e73acf821080ba_276_0.png)

图 14-7 内置于任务中的信号量

可以对任务信号量执行多种操作，如表 14-2 所示。

| 函数名 | 操作 |
|---|---|
| OSTaskSemPend() | 等待任务信号量。 |
| OSTaskSemPendAbort() | 中止对任务信号量的等待。 |
| OSTaskSemPost() | 向任务发送信号。 |
| OSTaskSemSet() | 将信号量计数强制设置为所需值。 |

表 14-2 任务信号量 API 摘要

### 14-2-1 等待（即挂起）任务信号量

创建任务时，它会自动创建一个初始值为零 (0) 的内部信号量。等待任务信号量非常简单，如清单 14-6 所示。

```
void MyTask (void *p_arg)
{
    OS_ERR err;
    CPU_TS ts;
    :
    while (DEF_ON) {
        OSTaskSemPend(10,
                      OS_OPT_PEND_BLOCKING,
                      &ts,
                      &err);
        /* Check "err" */
        :
    }
}
```

清单 14-6 等待（或挂起）任务的内部信号量

- L14-6(1) 任务通过调用 OSTaskSemPend() 对任务信号量进行挂起（或等待）。无需指定哪个任务，因为默认为当前任务。第一个参数是以时钟滴答数指定的超时时间。实际超时时间显然取决于滴答频率。如果滴答频率（请参见 OS_CFG_APP.H）设置为 1000，则 10 个滴答的超时表示 10 毫秒。指定超时为零 (0) 表示任务将永远等待任务信号量。

- L14-6(2) 第二个参数指定如何挂起。有两个选项：OS_OPT_PEND_BLOCKING 和 OS_OPT_PEND_NON_BLOCKING。阻塞选项表示，如果任务信号量未被发出（或 post），则任务将等待，直到信号量被发出、挂起被另一个任务中止，或超时到期。

- L14-6(3) 当信号量被发出时，μC/OS-III 读取一个“时间戳”并将其放入接收任务的 OS_TCB 中。当 OSTaskSemPend() 返回时，时间戳的值将放入局部变量“ts”中。此功能捕获信号实际发生的“时间”。调用 OS_TS_GET() 读取当前时间戳并计算差值。这样可以确定任务从发布任务或 ISR 接收信号花了多长时间。

- L14-6(4) OSTaskSemPend() 根据调用结果返回一个错误代码。如果调用成功，err 将包含 OS_ERR_NONE。否则，错误代码将指示错误原因（有关 OSTaskSemPend() 的可能错误代码列表，请参见第 383 页的附录 A，“µC/OS-III API 参考”。）

### 14-2-2 发布（即信号通知）任务信号量

ISR 或任务通过调用 OSTaskSemPost() 向任务发送信号，如清单 14-7 所示。

```
OS_TCB  MyTaskTCB;

void  MyISR (void *p_arg)
{
    OS_ERR  err;


    OSTaskSemPost(&MyTaskTCB,        (1)
                 OS_OPT_POST_NONE,   (2)
                 &err);              (3)

    /* Check "err" */
    :
    :
}
```

清单 14-7 发布（或信号通知）信号量

- L14-7(1) 任务通过调用 OSTaskSemPost() 对任务进行 post（或信号通知）。必须传递所需任务的 OS_TCB 地址。当然，该任务必须存在。

- L14-7(2) 下一个参数指定用户希望如何 post。只有两个选项。

指定 OS_OPT_POST_NONE，表示使用在 post 信号量后调用调度器的默认选项。

或者，指定 OS_OPT_POST_NO_SCHED 表示在 OSTaskSemPost() 结束时不调用调度器，可能是因为还有其他 post 操作，重新调度将在完成后进行（最后一次 post 不会指定此选项）。

- L14-7(3) OSTaskSemPost() 根据调用结果返回一个错误代码。如果调用成功，err 将包含 OS_ERR_NONE。否则，错误代码将指示错误原因（有关 OSTaskSemPost() 的可能错误代码列表，请参见第 383 页的附录 A，“µC/OS-III API 参考”。）

### 14-2-3 双方会合

两个任务可以通过使用两个任务信号量来同步它们的活动，如图 14-8 所示，这称为 _双方会合_。双方会合与单方会合类似，区别在于两个任务必须在继续之前相互同步。双方会合不能在任务和 ISR 之间执行，因为 ISR 不能等待信号量。

![](img/ef2060a572efd7e3a5e73acf821080ba_279_0.png)

双方会合的代码如清单 14-8 所示。当然，双方会合可以使用两个独立的信号量，但内置任务信号量使设置这种同步类型变得非常简单。

```
OS_TCB MyTask1_TCB;
OS_TCB MyTask2_TCB;

void Task1 (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    while (DEF_ON) {
        :
        OSTaskSemPost(&MyTask2_TCB,
                       OS_OPT_POST_NONE,
                       &err);   (1)

        /* Check "err" */
        OSTaskSemPend(&MyTask1_TCB,
                       OS_OPT_PEND_BLOCKING,
                       &ts,
                       &err);   (2)

        /* Check "err" */
        :
    }
}

void Task2 (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    while (DEF_ON) {
        :
        OSTaskSemPost(&MyTask1_TCB,
                       OS_OPT_POST_NONE,
                       &err);   (3)

        /* Check "err" */
        OSTaskSemPend(&MyTask2_TCB,
                       OS_OPT_PEND_BLOCKING,
                       &ts,
                       &err);   (4)

        /* Check "err" */
        :
    }
}
```

清单 14-8 任务同步其活动

- L14-8(1) 任务 #1 正在执行并向任务 #2 的信号量发送信号。

- L14-8(2) 任务 #1 在其内部信号量上挂起以与任务 #2 同步。因为任务 #2 尚未执行，任务 #1 被阻塞，等待其信号量被发出。µC/OS-III 进行上下文切换到任务 #2。

- L14-8(3) 任务 #2 执行，并向任务 #1 的信号量发送信号。

- L14-8(4) 由于已经发出信号，任务 #2 现在已与任务 #1 同步。如果任务 #1 的优先级高于任务 #2，µC/OS-III 将切换回任务 #1。否则，任务 #2 继续执行。

## 14-3 事件标志

当任务需要与多个事件的发生进行同步时，使用事件标志。当任何事件发生时，任务可以同步，这称为析取同步（逻辑 OR）。当所有事件都发生时，任务也可以同步，这称为合取同步（逻辑 AND）。析取同步和合取同步如图 14-9 所示。

应用程序员可以创建无限数量的事件标志组（仅受可用 RAM 限制）。μC/OS-III 中的事件标志服务以 `OSFlag???()` 前缀开头。应用程序员可用的服务在附录 A，“µC/OS-III API 参考”第 383 页中有描述。

事件标志服务的代码位于文件 `OS_FLAG.C` 中，并在编译时通过在 `OS_CFG.H` 中将配置常量 `OS_CFG_FLAG_EN` 设置为 1 来启用。

