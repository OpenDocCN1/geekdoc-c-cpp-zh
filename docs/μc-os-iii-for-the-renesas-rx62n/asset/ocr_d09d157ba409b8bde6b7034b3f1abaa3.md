# RETURNED VALUE

The number of tasks that were waiting for the mutex and 0 if an error occurred.

# NOTES/WARNINGS

Use this call with care as other tasks may expect the presence of the mutex.

# EXAMPLE

```
OS_MUTEX DispMutex;

void Task (void *p_arg)
{
    OS_ERR err;

    (void)&p_arg;
    while (DEF_ON) {
        :
        OSMutexPend(&DispMutex,
                    0,
                    OS_OPT_PEND_BLOCKING,
                    &err);
        /* Check "err" */
        :
    }
}
```