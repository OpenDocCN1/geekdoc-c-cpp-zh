+   L7.2(9)

+   L7.2(10) When opt is set to OS_DEL_ALWAYS, then all tasks waiting on the semaphore are readied. Each task thinks it has access to the semaphore. Of course, that's a dangerous outcome because the whole point of having a semaphore could be to protect against multiple accesses to a resource.

+   L7.2(11)

+   L7.2(12) After all pending tasks are readied, OSSemDel() marks the ECB as unused, and the ECB is returned to the free list of ECBs.

+   L7.2(13) The scheduler is called only if tasks were waiting on the semaphore.

+   L7.2(14) Again, you should note that OSSemDel() returns a NULL pointer because, at this point, the semaphore should no longer be accessed through the original pointer.

# 7.02 Waiting on a Semaphore (Blocking), OSSemPend()

The code to wait on a semaphore is shown in Listing 7.3.

# Listing 7.3 Waiting on a semaphore.

```
void  OSSemPend (OS_EVENT *pevent, INT16U timeout, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif


if (OSIntNesting > 0) {
    *err = OS_ERR_PEND_ISR;
    return;
}

#if OS_ARG_CHK_EN > 0
if (pevent == (OS_EVENT *)0) {
    *err = OS_ERR_PEVENT_NULL;
    return;
}

if (pevent->OSEventType != OS_EVENT_TYPE_SEM) {
    *err = OS_ERR_EVENT_TYPE;
    return;
}
#endif

OS_ENTER_CRITICAL();
```