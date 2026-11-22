

### OS_CREATE_TASK

* 返回值：无

```c
void OS_CREATE_TASK(uchar tasknum, uint taskadd)
{
    ReadyQTop++;        /* Task is added to next available */
    *ReadyQTop = tasknum;   /* position in the READY queue.    */
    task[tasknum].stack[0] = taskadd % 256;
    task[tasknum].stack[1] = taskadd / 256;
}
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_109_0.png)

### OS_RTOS_GO

```
/*********************************************************************************
*
* Function name: OS_RTOS_GO
*
* Function type: Initialisation System call
*
* Description  : This system calls is used to start the RTOS going such that it supervises
                 the application processes.
*
* Arguments    : prior Determines whether tasks ready to be executed are sorted
                 prior to processing
                 not. If prior = 0 a FIFO queue function is implied,
                 if prior = 1 the
                 queue is sorted by task number in ascending order, as a
                 higher priority is
                 associated with smaller task number (task 0 would have
                 the highest
                 priority), such that the first task in the queue, which
                 would eventually
                 run, would be the one with the smallest task number
                 having highest priority.
*
* Returns      : None
*
*********************************************************************************
*/

void OS_RTOS_GO(uchar prior)
{
    if (prior == 1)       /* Checks if tasks priorities     */
        Priority = 1;     /* are to be enabled              */
    else
        Priority = 0;

#if (TICK_TIMER == 0)
    /* Configure Timer 0 in 16-bit timer mode for the 8051     */
    /* TH0 and TL0 are loaded in the TF0 RTOS Tick ISR         */
    TMOD &= 0xF0;         /* Clear T0 mode control, leaving T1 untouched */
    TMOD |= 0x01;         /* Set T0 mode control            */
    CKCON &= 0xF0;       /* Use sysclk/12 (T0M = 0) */
    TR0 = 1;              /* Start timer 0 */
    TF0 = 1;              /* Cause first interrupt immediately */

#elif (TICK_TIMER == 1)
/* Configure Timer 1 in 16-bit timer mode for the 8051 */
/* TH1 and TL1 are loaded in the TF1 RTOS Tick ISR */
    TMOD &= 0xF0;         /* Clear T1 mode control, leaving T0 untouched */
    TMOD |= 0x10;         /* Set T1 mode control */
    CKCON &= 0x8B;        /* Use sysclk/12 (T1M = 0) */
    TR1 = 1;              /* Start timer 1 */
    TF1 = 1;              /* Cause first interrupt immediately */

#elif (TICK_TIMER == 2)
    RCAP2 = BASIC_TICK;   /* Configures Timer 2 in 16-bit auto-reload mode */
    CKCON |= 0xD0;        /* Use sysclk/12 (T2M=0) */
    T2CON = 0x04;         /* TR2 = TF2 = 1, causes first interrupt immediately */

#elif (TICK_TIMER == 3)
    TMR3CN = 0x00;        // Stop timer 3, clear TF3 use SYSCLK/12 as timer base
    TMR3RL = BASIC_TICK;  /* Configures Timer 3 in 16-bit auto-reload mode */
    TMR3 = 0xFFFF;        /* Causes immediate overflow, (reload immediately) */
    EIE2 |= ET3;          /* Enable Timer 3 interrupts */
    TMR3CN |= TR3;        /* Start Timer 3 using sysclk/12 (TR3=1, TF3=TM3=TX3CLK=0) */

#endif
    TinQFlag = 1;         /* Signals scheduler that tasks have been */
    /* added to the queue. */
    EA = 1;               /* Interrupts are enabled, starting the RTOS */
}
```

```
/*
**********************************************************************************************
*/
/*
**********************************************************************************************
```

### OS_RUNNING_TASK_ID

* 函数名：OS_RUNNING_TASK_ID
* 函数类型：任务间通信系统调用
* 描述：此系统调用用于检查并获取当前任务的编号。
* 参数：无
* 返回值：必须从中调用的当前运行任务的编号

```c
uchar OS_RUNNING_TASK_ID(void)
{
    return (Running);
}
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_112_0.png)

### OS_SCHECK

```
/*********************************************************************************
*
* Function name: OS_SCHECK
*
* Function type: Inter-task Communication System call
*
* Description : This system call is used to check if the current task has its signal set.
*               It tests whether there was any signal sent to it by some other task.
*
* Arguments   : None
*
* Returns     : 1 if its signal bit is set, 0 if not set
*
*********************************************************************************/
*/

```c
bit OS_SCHECK(void)
{
    EA = 0;
    if (task[Running].flags & SIGS_FLAG)   /* If a signal is present it's cleared */
    {
        task[Running].flags &= ~SIGS_FLAG; /* and a 1 is returned.    */
        EA = 1;
        return 1;
    }
    else                                   /* If a signal is not present, 0 is returned */
    {
        EA = 1;
        return 0;
    }
}
```

```
/*
*********************************************************************************
*
* Function name: OS_SIGNAL_TASK
*
```

### OS_SIGNAL_TASK

* 函数类型：任务间通信系统调用
*
* 描述：此系统调用用于向另一个任务发送信号。
*
* 参数：task       表示需要向其发送信号的任务。
*
* 返回值：无
*
********************************************************************************************
*/

```c
void OS_SIGNAL_TASK(uchar tasknum)
{

    EA = 0;

    if (task[tasknum].flags & SIGW_Flag)
    {
        task[tasknum].flags &= ~SIGS_Flag;    /* If a task has been waiting     */
        task[tasknum].flags &= ~SIGW_Flag;    /* for a signal, the task no      */
        task[tasknum].timeout = NOT_TIMING;   /* longer has to wait and is      */
        ReadyQTop++;                          /* added to the READY queue.      */
        *ReadyQTop = tasknum;
        TInQFlag = 1;
        EA = 1;
    }
    else                                      /* If it was not waiting, its     */
        task[tasknum].flags |= SIGS_Flag;     /* signal sent bit is set         */
    EA = 1;
}
```

```
/********************************************************************************************
*/

/*
********************************************************************************************
*
* Function name: OS_WAITS
*
```

### OS_WAITS

* 描述：此系统调用导致任务在给定数量的RTOS滴答周期内等待信号到达。如果信号已存在，则任务继续执行。

* 参数：ticks 表示任务将等待信号到达的滴答数。该参数的有效范围为0到4294967295。值为0表示永远等待信号到达。

* 返回值：无

![](img/916e12cdc2251a7cd262f5f07fa7bd16_115_0.png)

```c
void OS_WAITS (uint ticks)
{
    EA = 0;

    if (task[Running].flags & SIGS_Flag) /* If signal already sent it clears the */
    {
        task[Running].flags &= ~SIGS_Flag; /* signal and the task */
        EA = 1; /* continues to run. */
    }
    else /* If signal is not present */
    {
        task[Running].flags |= SIGW_Flag; /* the task is sent in the */
        task[Running].timeout = ticks; /* waiting state, by causing */
        QShift(); /* a task switch. */
    }
}
```

```
/*******************************************************************************************/
```

```
/*******************************************************************************************/
```

```
/*
 *
 * 函数名：OS_WAITT
 *
 * 函数类型：事件等待系统调用
 *
 * 描述：此系统调用导致任务进入等待状态，等待时间由定义的RTOS滴答数给出。
 *
 *
 * 参数：ticks 表示任务将等待的滴答数。该参数的有效范围为1到4294967295。零等待时间
 参数由RTOS本身设置为1
，因为零实际上会终止
 任务，使其永远等待。
 *
 * 返回值：无
```

### OS_WAITT

```c
void OS_WAITT (uint ticks)
{
    EA = 0;

    if (ticks == 0)
    {
        ticks = 1;       /* Task's timeout variable is updated */
        task[Running].timeout = ticks; /* and the task then enters the */
        QShift();        /* waiting state.                     */
    }
}
```

```
/*
******************************************
*
* 函数名：OS_WAITP
*
* 函数类型：事件等待系统调用
*
* 描述      : 此系统调用由任务用于等待其周期性
*             间隔结束。如果间隔已过，则任务继续
*             执行。
*
* 参数        : 无
*
* 返回值      : 无
*
******************************************
*/

