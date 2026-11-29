**timeout** allows the task to resume execution if a semaphore is not posted within the specified number of clock ticks. A timeout value of 0 indicates that the task waits forever for the semaphore. The timeout value is not synchronized with the clock tick. The timeout count begins decrementing on the next clock tick, which could potentially occur immediately.

+   **opt** specifies whether the call is to block if the semaphore is not available, or not block.
+   
+   - **OS_OPT_PEND_BLOCKING** to block the caller until the semaphore is available or a timeout occurs.
+   - **OS_OPT_PEND_NON_BLOCKING** if the semaphore is not available, OSSemPend() will not block but return to the caller with an appropriate error code.

**p_ts** is a pointer to a variable that will receive a timestamp of when the semaphore was posted, pend aborted, or deleted. Passing a NULL pointer is valid and indicates that a timestamp is not required.

A timestamp is useful when the task must know when the semaphore was posted, or how long it took for the task to resume after the semaphore was posted. In the latter case, call CPU_BOOL() and compute the difference between the current value of the timestamp and *p_ts. In other words:

```
delta = OS_TS_GET() - *p_ts;
```

**p_err** is a pointer to a variable used to hold an error code:

+   - **OS_ERR_NONE** if the semaphore is available.
+   - **OS_ERR_OBJ_DEL** if the semaphore was deleted.
+   - **OS_ERR_OBJ_PTR_NULL** if p_sem is a NULL pointer.
+   - **OS_ERR_OBJ_TYPE** if p_sem is not pointing to a semaphore.
+   - **OS_ERR_PEND_ABORT** if the pend was aborted.
+   - **OS_ERR_PEND_ISR** if this function is called from an ISR.
+   - **OS_ERR_PEND_WOULD_BLOCK** if this function is called as specified OS_OPT_PEND_NON_BLOCKING and the semaphore was not available.