```
void Task1 (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    while (DEF_ON) {
        OSSemPend(&MySem,
                  0,
                  OS_OPT_PEND_BLOCKING,
                  &ts,
                  &err);
        switch (err) {
        case OS_ERR_NONE:
            Access Shared Resource;
            OSSemPost(&MySem,
                      OS_OPT_POST_1,
                      &err);
            /* Check "err" */
            break;

        case OS_ERR_PEND_ABORT:
            /* The pend was aborted by another task */
            break;

        case OS_ERR_OBJ_DEL:
            /* The semaphore was deleted */
            break;

        default:
            /* Other errors */
            break;
        }
    }
}
```

# Listing 13-6 Using a semaphore to access a shared resource

L13-6(6) The task pends (or waits) on the semaphore by calling OSSemPend(). The application must specify the desired semaphore to wait upon, and the semaphore must have been previously created.

L13-6(7) The next argument is a timeout specified in number of clock ticks. The actual timeout depends on the tick rate. If the tick rate (see OS_CFG_APP.H) is set to 1000, a timeout of 10 ticks represents 10 milliseconds. Specifying a timeout of zero (0) means waiting forever for the semaphore.