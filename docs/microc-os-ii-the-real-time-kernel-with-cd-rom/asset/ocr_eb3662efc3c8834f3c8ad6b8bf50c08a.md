+   L7.5(1)
+   L7.5(2) If OS_ARG_CHK_EN is set to 1 in OS_CFG.H, OSSemAccept() starts by checking that pevent is not a NULL pointer and that the ECB being pointed to by pevent has been created by OSSemCreate().
+   L7.5(3)
+   L7.5(4) OSSemAccept() then gets the current semaphore count to determine whether the semaphore is available (i.e., a nonzero value).
+   L7.5(5) The count is decremented only if the semaphore is available.
+   L7.5(6) Finally, the original count of the semaphore is returned to the caller.

The code that calls OSSemAccept() needs to examine the returned value. A returned value of zero indicates that the semaphore is not available; a nonzero value indicates that the semaphore is available. Furthermore, a nonzero value indicates to the caller the number of resources that are available. Keep in mind that, in this case, one of the resources has been allocated to the calling task because the count has been decremented.

An ISR could use OSSemAccept(). However, it's not recommended to have a semaphore shared between a task and an ISR. Semaphores are supposed to be task-level objects. If a semaphore is used as a signalling object between an ISR and a task, the ISR should only POST to the semaphore.

# 7.05 Obtaining the Status of a Semaphore, OSSemQuery()

OSSemQuery() allows your application to take a snapshot of an ECB that is used as a semaphore (Listing 7.6). OSSemQuery() receives two arguments: pevent contains a pointer to the semaphore, which OSSemCreate() returns when the semaphore is created, and pdata is a pointer to a data structure (OS_SEM_DATA, see uCOS_II.H) that holds information about the semaphore. Your application thus needs to allocate a variable of type OS_SEM_DATA that is used to receive the information about the desired semaphore. I decided to use a new data structure because the caller should only be concerned with semaphore-specific data, as opposed to the more generic OS_EVENT data structure, which contains two additional fields (.OSEventType and .OSEventPtr). OS_SEM_DATA contains the current semaphore count (.OSCnt) and the list of tasks waiting on the semaphore (.OSEventTbl[] and .OSEventGrp).

# Listing 7.6 Obtaining the status of a semaphore.

```
INT8U OSSemQuery (OS_EVENT *pevent, OS_SEM_DATA *pdata)
{
#if OS_CRITICAL_METHOD == 3
OS_CPU_SR cpu_sr;
#endif
INT8U *psrc;
INT8U *pdest;
```