value is not synchronized with the clock tick. The timeout count starts decrementing on the next clock tick, which could potentially occur immediately.

**opt** determines whether or not to block if a message is not available in the queue. This argument must be set to either:

OS_OPT_PEND_BLOCKING, or

OS_OPT_PEND_NON_BLOCKING

Note that the timeout argument should be set to 0 when specifying OS_OPT_PEND_NON_BLOCKING, since the timeout value is irrelevant using this option.

**p_msg_size** is a pointer to a variable that will receive the size of the message (in number of bytes).

**p_ts** is a pointer to a variable that will receive the timestamp of when the message was received. If passing a NULL pointer (i.e., (CPU_TS *)0), the timestamp will not be returned. Passing a NULL pointer is valid, and indicates that the user does not need the timestamp.

A timestamp is useful when the user wants the task to know when the message queue was posted, or how long it took for the task to resume after the message queue was posted. In the latter case, call OS_TS_GET() and compute the difference between the current value of the timestamp and *p_ts. In other words:

```
delta = OS_TS_GET() - *p_ts;
```

**p_err** is a pointer to a variable used to hold an error code.

| Error Code | Description |
|---|---|
| OS_ERR_NONE | if a message is received. |
| OS_ERR_OBJ_PTR_NULL | if p_q is a NULL pointer. |
| OS_ERR_OBJ_TYPE | if p_q is not pointing to a message queue. |
| OS_ERR_PEND_ABORT | if the pend was aborted because another task called OSQPendAbort(). |