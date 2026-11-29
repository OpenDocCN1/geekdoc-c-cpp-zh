# EXAMPLE

```
OS_SEM SwSem;

void TaskX( void *p_arg )
{
    OS_ERR  err;
    OS_SEM_CTR  ctr;


    (void)&p_arg;
    while (DEF_ON) {
        ;

        ctr = OSSemPost(&SwSem,
                        OS_OPT_POST_1 + OS_OPT_POST_NO_SCHED,
                        &err);

        /* Check "err" */
        ;

    }
}
```