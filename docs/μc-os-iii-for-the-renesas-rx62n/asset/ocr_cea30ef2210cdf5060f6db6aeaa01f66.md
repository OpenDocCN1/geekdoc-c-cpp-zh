# EXAMPLE

```
OS_FLAG_GRP EngineStatus;

void Task (void *p_arg)
{
    OS_ERR  err;
    OS_OBJ_QTY nbr_tasks;

    (void)&p_arg;
    while (DEF_ON) {
        ;
        nbr_tasks = OSFlagPend(&EngineStatus,
                                OS_OPT_PEND_ABORT_ALL,
                                &err);
        /* Check "err" */
        ;
    }
}
```