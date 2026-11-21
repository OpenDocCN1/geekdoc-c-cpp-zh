
## 4.08 Resuming a Task, OSTaskResume()

As mentioned in the previous section, a suspended task can only be resumed by calling OSTaskResume(). The code for OSTaskResume() is shown in Listing 4.16.

### Listing 4.16 OSTaskResume().

```
INT8U OSTaskResume (INT8U prio)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    OS_TCB *ptcb;

#if OS_ARG_CHK_EN > 0
    if (prio >= OS_LOWEST_PRIO) {
        return (OS_PRIO_INVALID);
    }
#endif
    OS_ENTER_CRITICAL();
    ptcb = OSTCBPrioTbl[prio];
    if (ptcb == (OS_TCB *)0) {
        OS_EXIT_CRITICAL();
        return (OS_TASK_RESUME_PRIO);
    }

    if ((ptcb->OSTCBStat & OS_STAT_SUSPEND) != 0x00) {
        if (((ptcb->OSTCBStat & ~OS_STAT_SUSPEND) == OS_STAT_RDY) &
            (ptcb->OSTCBDly == 0)) {
            OSRdyGrp |= ptcb->OSTCBBitY;
            OSRdyTbl[ptcb->OSTCBY] |= ptcb->OSTCBBitX;
            OS_EXIT_CRITICAL();
            OS_Sched();
        } else {
            OS_EXIT_CRITICAL();
        }
        return (OS_NO_ERR);
    }

    OS_EXIT_CRITICAL();
    return (OS_TASK_NOT_SUSPENDED);
}
```

- L4.16(1) Because OSTaskSuspend() cannot suspend the idle task, it must verify that your application is not attempting to resume this task. Note that this test also ensures that you are not trying to resume OS_PRIO_SELF (OS_PRIO_SELF is #defined to 0xFF, which is always greater than OS_LOWEST_PRIO), which wouldn’t make sense — you can’t resume self because self cannot possibly be suspended.

- L4.16(2)

- L4.16(3) The task to resume must exist because you will be manipulating its OS_TCB and must also have been suspended.

- L4.16(4) OSTaskResume() removes the suspension by clearing the OS_STAT_SUSPEND bit in the .OSTCBStat field.

- L4.16(5) For the task to be ready to run, the .OSTCBDly field must be 0 because no flags exist in OSTCBStat to indicate that a task is waiting for time to expire.

- L4.16(6) The task is made ready to run only when both conditions are satisfied.

- L4.16(7) Finally, the scheduler is called to see if the resumed task has a higher priority than the calling task.

## 4.09 Getting Information about a Task, OSTaskQuery()

Your application can obtain information about itself or other application tasks by calling OSTaskQuery(). In fact, OSTaskQuery() obtains a copy of the contents of the desired task’s OS_TCB. The fields available to you in the OS_TCB depend on the configuration of your application (see OS_CFG.H). Indeed, because µC/OS-II is scalable, it only includes the features that your application requires.

To call OSTaskQuery(), your application must allocate storage for an OS_TCB, as shown in Listing 4.17. This OS_TCB is in a totally different data space from the OS_TCBs allocated by µC/OS-II. After calling OSTaskQuery(), this OS_TCB contains a snapshot of the OS_TCB for the desired task. You need to be careful with the links to other OS_TCBs (i.e., .OSTCBNext and .OSTCBPrev); you don’t want to change what these links are pointing to! In general, only use this function to see what a task is doing — a great tool for debugging.

### Listing 4.17 Obtaining information about a task.

```
void MyTask (void *pdata)
{
    OS_TCB MyTaskData;

    pdata = pdata;
    for (;;) {
        /* User code */
        err = OSTaskQuery(10, &MyTaskData);
        /* Examine error code .. */
        /* User code */
    }
}
```

The code for OSTaskQuery() is shown in Listing 4.18.

### Listing 4.18 OSTaskQuery().

```
INT8U OSTaskQuery (INT8U prio, OS_TCB *pdata)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_TCB    *ptcb;

#if OS_ARG_CHK_EN > 0
    if (prio > OS_LOWEST_PRIO && prio != OS_PRIO_SELF) {
        return (OS_PRIO_INVALID);
    }
#endif
    OS_ENTER_CRITICAL();
    if (prio == OS_PRIO_SELF) {
        prio = OSTCBCur->OSTCBPrio;
    }
    ptcb = OSTCBTbl[prio];
    if (ptcb == (OS_TCB *)0) {
        OS_EXIT_CRITICAL();
        return (OS_PRIO_ERR);
    }
    memcpy(pdata, ptcb, sizeof(OS_TCB));
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

- L4.18(1) Note that I allow you to examine all the tasks, including the idle task. You need to be especially careful not to change what .OSTCBNext and .OSTCBPrev points to.

- L4.18(2)

- L4.18(3) As usual, OSTaskQuery() checks to see if you want information about the current task and that the task has been created.

- L4.18(4) All fields are copied using the assignment shown instead of field by field. Using memcpy() is much faster than field-by-field copy or even-structure copies because the compiler will most likely generate memory-copy instructions.

## Time Management

Section 3.11, “Clock Tick,” established that µC/OS-II requires (as do most kernels) that you provide a periodic interrupt to keep track of time delays and timeouts. This periodic time source is called a _clock tick_ and should occur between 10 and 100 times per second, or Hertz. The actual frequency of the clock tick depends on the desired tick resolution of your application. However, the higher the frequency of the ticker, the higher the overhead.

Section 3.10, “Interrupts Under µC/OS-II,” discussed the tick ISR, as well as the function to call to notify µC/OS-II about the tick interrupt — OSTimeTick(). This chapter describes five services that deal with time issues:

- * OSTimeDly(),
- * OSTimeDlyHMSM(),
- * OSTimeDlyResume(),
- * OSTimeGet(), and
- * OSTimeSet().

The functions described in this chapter are found in the file OS_TIME.C.

Some of the time management services must be enabled by setting configuration constants in OS_CFG.H. Specifically, Table 5.1 shows which services are compiled, based on the value of configuration constants found in OS_CFG.H.

### Table 5.1 Time management configuration constants in OS_CFG.H.

| µC/OS-II Time Management Service | Enabled when set to 1 in OS_CFG.H |
| :--- | :--- |
| OSTimeDly() | |
| OSTimeDlyHMSM() | OS_TIME_DLY_HMSM_EN |
| OSTimeDlyResume() | OS_TIME_DLY_RESUME_EN |
| OSTimeGet() | OS_TIME_GET_SET_EN |
| OSTimeSet() | OS_TIME_GET_SET_EN |

## 5.00 Delaying a Task, OSTimeDly()

µC/OS-II provides a service that allows the calling task to delay itself for a user-specified number of clock ticks. This function is called OSTimeDly(). Calling this function causes a context switch and forces µC/OS-II to execute the next highest priority task that is ready to run. The task calling OSTimeDly() is made ready to run as soon as the time specified expires or if another task cancels the delay by calling OSTimeDlyResume(). Note that this task runs only when it's the highest priority task.

Listing 5.1 shows the code for OSTimeDly(). Your application calls this function by supplying the number of ticks to delay — a value between 1 and 65,535. A value of 0 specifies no delay.

### Listing 5.1 OSTimeDly().

```
void OSTimeDly (INT16U ticks)
{
    if (ticks > 0) {                                  (1)
        OS_ENTER_CRITICAL();
        if ((OSRdyTbl[OSTCBCur->OSTCBY] &= ~OSTCBCur->OSTCBBitX) == 0) { (2)
            OSRdyGrp &= ~OSTCBCur->OSTCBBitY;
        }
        OSTCBCur->OSTCBDly = ticks;                   (3)
        OS_EXIT_CRITICAL();
        OSSched();                                    (4)
    }
}
```

- L5.1(1) If you specify a value of 0, you are indicating that you don't want to delay the task, so the function returns immediately to the caller.

- L5.1(2) A nonzero value causes OSTimeDly() to remove the current task from the ready list.

- L5.1(3) Next, the number of ticks are stored in the OS_TCB of the current task, where OSTimeTick() decrements it on every clock tick. You should note that the calling task is not placed in any wait list. Simply having a non zero value in .OSTCBDly is sufficient for OSTimeTick() to know that the task is delayed.

- L5.1(4) Finally, because the task is no longer ready, the scheduler is called so that the next highest priority task that is ready to run is executed.

It is important to realize that the resolution of a delay is between zero and one tick. In other words, if you try to delay for only one tick, you could end up with an intermediate delay between zero and one tick. This is assuming, however, that your processor is not heavily loaded. Figure 5.1 illustrates what happens.
