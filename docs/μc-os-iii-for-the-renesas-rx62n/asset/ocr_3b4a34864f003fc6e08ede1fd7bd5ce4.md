```
OS_TCB MyTask1_TCB;
OS_TCB MyTask2_TCB;

void Task1 (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    while (DEF_ON) {
        :
        OSTaskSemPend((MYTASK2_TCB,
                       OS_OPT_POST_NONE,
                       &ts,
                       &err);   (1)

        /* Check "err" */
        OSTaskSemPend((OS_OPT_PEND_BLOCKING,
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
        OSTaskSemPend((MYTASK1_TCB,
                       OS_OPT_POST_NONE,
                       &err);   (3)

        /* Check "err" */
        OSTaskSemPend(OS_OPT_PEND_BLOCKING,
                       &ts,
                       &err);   (4)

        /* Check "err" */
        :
    }
}
```

Listing 14-8 Tasks synchronizing their activities