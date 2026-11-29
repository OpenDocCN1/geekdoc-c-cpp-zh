# A-69 OSTaskSemPend()

```
OS_SEM_CTR  OSTaskSemPend (OS_PICK  timeout,
                                   OS_OPT   opt,
                                   CPU_TS   *p_ts,
                                   OS_ERR   *p_err)
```

| File | Called from | Code enabled by |
| :--- | :--- | :--- |
| os_task.c | Task only | Always enabled |

OSTaskSemPend() allows a task to wait for a signal to be sent by another task or ISR without going through an intermediate object such as a semaphore. If the task was previously signaled when OSTaskSemPend() is called then, the caller resumes.

If no signal was received by the task and OS_OPT_PEND_BLOCKING is specified for the opt argument, OSTaskSemPend() suspends the current task (assuming the scheduler is not locked) until either a signal is received, or a user-specified timeout expires. A pended task suspended with OSTaskSuspend() can receive signals. However, the task remains suspended until it is resumed by calling OSTaskResume().

If no signals were sent to the task and OS_OPT_PEND_NON_BLOCKING was specified for the opt argument, OSTaskSemPend() returns to the caller with an appropriate error code and returns a signal count of 0.

# ARGUMENTS

+   **timeout** allows the task to resume execution if a signal is not received from a task or an ISR within the specified number of clock ticks. A timeout value of 0 indicates that the task wants to wait forever for a signal. The timeout value is not synchronized with the clock tick. The timeout count starts decrementing on the next clock tick, which could potentially immediately.

+   **opt** determines whether the user wants to block or not, if a signal was not sent to the task. Set this argument to either:
+   
+   OS_OPT_PEND_BLOCKING, or
+   
+   OS_OPT_PEND_NON_BLOCKING