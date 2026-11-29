# EXAMPLE

```
OS_MUTEX DispMutex;

void TaskX (void *p_arg)
{
    OS_ERR err;

    (void)&p_arg;

    while (DEF_ON) {
        OSMutexPend(DispMutex,
                    OS_OPT_PEND_NONE,
                    0,
                    &err);
        /* Check "err" */
    }
}
```