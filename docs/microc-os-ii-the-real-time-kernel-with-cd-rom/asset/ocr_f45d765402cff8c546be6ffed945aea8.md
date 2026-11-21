# Figure 8.2 ECB just before OSMutexCreate() returns.

![](bbox=[0.22, 0.14, 0.72, 0.4])

# 8.01 Deleting a Mutex, OSMutexDel()

The code to delete a mutex is shown in Listing 8.3, this service is available only if OS_MUTEX_DEL_EN is set to 1 in OS_CFG.H. This function is dangerous to use because multiple tasks could attempt to access a deleted mutex. You should always use this function with great care. Generally speaking, before you delete a mutex, you should first delete all the tasks that can access the mutex.

# Listing 8.3 Deleting a mutex.

```
OS_EVENT *OSMutexDel (OS_EVENT *pevent, INT8U opt, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    BOOLEAN tasks_waiting;

    if (OSIntNesting > 0) {
        *err = OS_ERR_DEL_ISR;
        return (pevent);
    }

#if OS_ARG_CHK_EN
    if (pevent == (OS_EVENT *)0) {
        *err = OS_ERR_PEVENT_NULL;
        return (pevent);
    }
```