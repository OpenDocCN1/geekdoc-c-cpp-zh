# Example 2

E2(1) Now create a task, but this time on a processor for which the stack grows upward. The Intel MCS-51 is an example of such a processor. In this case, OS_STK_GROWTH is set to 0.

E2(2) Note that stack checking has been enabled for this task so you are allowed to call OSTaskStkChk() (TOS stands for top-of-stack and BOS stands for bottom-of-stack).

```
OS_STK *TaskStk[1024];

void main (void)
{
    INT8U err;

    .
    OSInit();                    /* Initialize µC/OS-II */
    .
    err = OSTaskCreateExt(Task,
                          (void *)0,
                          &TaskStk[0],      /* Stack grows up (TOS) */ (1)
                          10,
                          10,
                          &TaskStk[1023],   /* Stack grows up (BOS) */ (1)
                          1024,
                          (void *)0,
                          OS_TASK_OPT_STK_CHK); /* Stack checking enabled */ (2)
    .
    OSStart();                   /* Start Multitasking */
}

void Task (void *pdata)
{
    pdata = pdata;               /* Avoid compiler warning */
    for (;;) {
        .
        .                        /* Task code */
        .
    }
}
```