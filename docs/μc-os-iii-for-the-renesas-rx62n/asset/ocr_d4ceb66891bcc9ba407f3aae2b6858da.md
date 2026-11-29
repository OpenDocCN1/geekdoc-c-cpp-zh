# EXAMPLE

```
OS_TCB AnotherTaskTCB;

void taskX (void *p_arg)
{
    OS_ERR err;

    while (DEF_ON) {
        :
        OSTimeDlyResume(AnotherTaskTCB,
                       &err);
        /* Check "err" */
        :
    }
}
```