

```c
void main (void)
{
    OS_ERR err;

    BSP_InitAll();
    OSInit(&err);
    /* Check for "err" */
    OSMutexCreate((OS_MUTEX *) &AppMutex,         (1)
                  (CPU_CHAR *) "My App. Mutex",
                  (OS_ERR *) &err);
    /* Check for "err" */
    OSQCreate ((OS_Q      *) &AppQ,               (2)
               (CPU_CHAR *) "My App Queue",
               (OS_MSG_QTY ) 10,
               (OS_ERR    *) &err);
    /* Check for "err" */
    OSTaskCreate((OS_TCB     *) &AppTaskStartTCB, (3)
                 (CPU_CHAR   *) "App Task Start",
                 (OS_TASK_PTR ) AppTaskStart,
                 (void       *) 0,
                 (OS_PRIO     ) APP_TASK_START_PRIO,
                 (CPU_STK     *) &AppTaskStartStk[0],
                 (CPU_STK_SIZE) APP_TASK_START_STK_SIZE / 10,
                 (CPU_STK_SIZE) APP_TASK_START_STK_SIZE,
                 (OS_MSG_QTY  ) 10,
                 (OS_TICK     ) 10,
                 (void       *) 0,
                 (OS_OPT      ) (OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR),
                 (OS_ERR     *) &err);
    /* Check for "err" */
    OSStart(&err);
    /* Check for "err" */
}
```

- 13-5(1) 创建互斥量只需调用 `OSMutexCreate()`。指定将用于互斥量的 `OS_MUTEX` 对象的地址。第 13 章“资源管理”第 217 页提供了有关互斥信号量的更多信息。

  可以为互斥量分配一个 ASCII 名称，调试时这很有用。

- 13-5(2) 通过调用 `OSQCreate()` 并指定 `OS_Q` 对象的地址来创建消息队列。第 15 章“消息传递”第 297 页提供了有关消息队列的更多信息。

  为消息队列分配一个 ASCII 名称。

  指定消息队列允许接收的消息数量。此值必须大于零。如果发送方发送消息的速度快于接收任务消耗消息的速度，则会丢失消息。可以通过增加消息队列的大小或提高接收任务的优先级来纠正此问题。

- 13-5(3) 已创建第一个应用程序任务。

清单 3-6 显示了多任务启动后如何创建其他任务。

```c
static void  AppTaskStart (void *p_arg)
{
    OS_ERR  err;


    P_Arg   = p_arg;
    BSP_Init();
    CPU_Init();
    BSP_CfgTick();

    OSTaskCreate((OS_TCB     *)&AppTask1_TCB,
                 (CPU_CHAR   *)"App Task 1",
                 (OS_TASK_PTR )AppTask1,
                 (void       *)0,
                 (OS_PRIO     )15,
                 (CPU_STK     *)&AppTask1_Stk[0],
                 (CPU_STK_SIZE)APP_TASK1_STK_SIZE / 10,
                 (CPU_STK_SIZE)APP_TASK1_STK_SIZE,
                 (OS_MSG_QTY  )0,
                 (OS_TICK     )0,
                 (void       *)0,
                 (OS_OPT      )(OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR),
                 (OS_ERR     *)&err);

    OSTaskCreate((OS_TCB     *)&AppTask2_TCB,
                 (CPU_CHAR   *)"App Task 2",
                 (OS_TASK_PTR )AppTask2,
                 (void       *)0,
                 (OS_PRIO     )16,
                 (CPU_STK     *)&AppTask2_Stk[0],
                 (CPU_STK_SIZE)APP_TASK2_STK_SIZE / 10,
                 (CPU_STK_SIZE)APP_TASK2_STK_SIZE,
                 (OS_MSG_QTY  )0,
                 (OS_TICK     )0,
                 (void       *)0,
                 (OS_OPT      )(OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR),
                 (OS_ERR     *)&err);

    BSP_LED_Off(0);
    while (1) {
        BSP_LED_Toggle(0);
        OSTimeDlyHMSM((CPU_INT16U   )0,
                      (CPU_INT16U   )0,
                      (CPU_INT16U   )0,
                      (CPU_INT32U   )100,
                      (OS_OPT       )OS_OPT_TIME_HMSM_STRICT,
                      (OS_ERR      *)&err);
    }
}
```

- L3-6(1) 通过调用 **OSTaskCreate()** 创建任务 #1。如果此任务的优先级高于创建它的任务，μC/OS-III 将立即启动任务 #1。如果创建的任务优先级较低，**OSTaskCreate()** 将返回到 **AppTaskStart()** 并继续执行。

- L3-6(2) 已创建任务 #2，如果其优先级高于 **AppTaskStart()**，μC/OS-III 将立即切换到该任务。

```c
static void AppTask1 (void *p_arg)
{
    OS_ERR err;
    CPU_TS ts;

    p_arg = p_arg;
    while (1) {
        OSTimeDly ((OS_TICK )1,
                   (OS_OPT )OS_OPT_TIME_DLY,
                   (OS_ERR *)&err);
        OSQPost ((OS_Q * )AppQ,
                 (void * )1,
                 (OS_MSG_SIZE )sizeof(void *),
                 (OS_OPT )OS_OPT_POST_FIFO,
                 (OS_ERR *)&err);
        OSMutexPend((OS_MUTEX *)&AppMutex,
                    (OS_TICK )0,
                    (OS_OPT )OS_OPT_PEND_BLOCKING,
                    (CPU_TS *)&ts,
                    (OS_ERR *)&err);
        /* Access shared resource */
        OSMutexPost((OS_MUTEX *)&AppMutex,
                    (OS_OPT )OS_OPT_POST_NONE,
                    (OS_ERR *)&err);
    }
}
```

## 清单 3-7 APP.C（第 4 部分）

- L3-7(1) 任务在执行任何有用操作之前，先等待一个时钟滴答过期。如果 μC/OS-III 的时钟速率配置为 1000 Hz，则该任务每毫秒执行一次。

- L3-7(2) 然后，该任务使用消息队列 AppQ 向另一个任务发送消息。在此示例中，显示的是固定消息 ‘1’，但消息也可以是缓冲区的地址、函数的地址，或任何需要发送的内容。

- L3-7(3) 然后，该任务等待互斥信号量，因为它需要与另一个任务访问共享资源。如果资源已被另一个任务拥有，AppTask1() 将永远等待，直到当前所有者释放互斥量。永久等待是通过将 0 作为调用的第二个参数来指定的。

- L3-7(4) 当 OSMutexPend() 返回时，任务拥有该资源，因此可以访问共享资源。共享资源可以是变量、数组、数据结构、I/O 设备等。

- L3-7(5) 当任务使用完共享资源后，必须调用 OSMutexPost() 来释放互斥量。

```c
static void AppTask2 (void *p_arg)
{
    OS_ERR  err;
    void    *p_msg;
    OS_MSG_SIZE msg_size;
    CPU_TS   ts;
    CPU_TS   ts_delta;

    p_arg = p_arg;

    while (1) {
        p_msg = OSQPend((OS_Q     )&AppQ,
                        (OS_MSG_SIZE )&msg_size,
                        (OS_TICK     )0,
                        (OS_OPT      )OS_OPT_PEND_BLOCKING,
                        (CPU_TS     *)&ts,
                        (OS_ERR     *)&err);

        ts_delta = TS_TS_GET() - ts;   /* Process message received */
    }
}
```

## 清单 3-8 APP.C（第 5 部分）

- 13-8(1) 任务 #2 先等待通过消息队列 AppQ 发送的消息。该任务将永远等待消息被接收，因为第三个参数指定了无限超时。

  当接收到消息时，p_msg 将包含消息（即，指向‘某物’的指针）。发送方和接收方必须就消息的含义达成一致。接收到的消息大小保存在“msg_size”中。请注意，“p_msg”可能指向一个缓冲区，“msg_size”将指示该缓冲区的大小。

  另外，当接收到消息时，“ts”将包含消息发送时的时间戳。时间戳是从一个相当快的自由运行定时器读取的值。时间戳通常是无符号 32 位（或更多）的值。

- 13-8(2) 知道消息发送的时间，使用户能够确定此任务获取消息花了多长时间。读取当前时间戳并减去消息发送时的时间戳，使用户能够知道消息被接收花了多长时间。请注意，接收任务可能无法立即收到消息，因为 ISR 或其他高优先级任务可能在接收者运行之前执行。

- 13-8(3) 继续处理接收到的消息。

