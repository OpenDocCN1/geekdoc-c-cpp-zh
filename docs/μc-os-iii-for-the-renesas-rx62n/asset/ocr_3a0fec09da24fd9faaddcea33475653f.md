+   - OS_ERR_PEND_ABORT_NONE if the task was not pending on the task's message queue.
+   - OS_ERR_PEND_ABORT_SELF if p_tcb is a NULL pointer. The user is attempting to pend abort the calling task which makes no sense as the caller, by definition, is not pending.

# RETURNED VALUE

OSTaskPendAbort() returns DEF_TRUE if the task was made ready to run by this function. DEF_FALSE indicates that the task was not pending, or an error occurred.

# NOTES/WARNINGS

None

# EXAMPLE

```
OS_TCB CommRxTaskTCB;

void CommTask (void *p_arg)
{
    OS_ERR  err;
    CPU_BOOLEAN aborted;


    (void) p_arg;
    while (DEF_ON) {
        :
        aborted =  OSTaskPendAbort(&CommRxTaskTCB,
                                   OS_OPT_POST_NONE,
                                   &err);

        /* Check "err" */
        :
    }
}
```