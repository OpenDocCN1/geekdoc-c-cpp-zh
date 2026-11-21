# 5.00 Delaying a Task, OSTimeDly()

µC/OS-II provides a service that allows the calling task to delay itself for a user-specified number of clock ticks. This function is called OSTimeDly(). Calling this function causes a context switch and forces µC/OS-II to execute the next highest priority task that is ready to run. The task calling OSTimeDly() is made ready to run as soon as the time specified expires or if another task cancels the delay by calling OSTimeDlyResume(). Note that this task runs only when it's the highest priority task.

Listing 5.1 shows the code for OSTimeDly(). Your application calls this function by supplying the number of ticks to delay — a value between 1 and 65,535. A value of 0 specifies no delay.

# Listing 5.1 OSTimeDly().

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

+   - L5.1(1) If you specify a value of 0, you are indicating that you don't want to delay the task, so the function returns immediately to the caller.
+   - L5.1(2) A nonzero value causes OSTimeDly() to remove the current task from the ready list.
+   - L5.1(3) Next, the number of ticks are stored in the OS_TCB of the current task, where OSTimeTick() decrements it on every clock tick. You should note that the calling task is not placed in any wait list. Simply having a non zero value in .OSTCBDly is sufficient for OSTimeTick() to know that the task is delayed.
+   - L5.1(4) Finally, because the task is no longer ready, the scheduler is called so that the next highest priority task that is ready to run is executed.

It is important to realize that the resolution of a delay is between zero and one tick. In other words, if you try to delay for only one tick, you could end up with an intermediate delay between zero and one tick. This is assuming, however, that your processor is not heavily loaded. Figure 5.1 illustrates what happens.