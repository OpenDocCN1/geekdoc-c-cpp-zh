As you can see from Figure 7.1, a task or an ISR can call OSSemAccept(), OSSemPost(), or OSSemQuery(). However, only tasks are allowed to call OSSemDel() or OSSemPend().

# Figure 7.1 Relationships between tasks, ISRs, and a semaphore.

![](bbox=[0.18, 0.17, 0.8, 0.32])

# 7.00 Creating a Semaphore, OSSemCreate()

A semaphore needs to be created before it can be used. You create a semaphore by calling OSSemCreate() and specifying the initial count of the semaphore. The initial value of a semaphore can be between 0 and 65,535. If you use the semaphore to signal the occurrence of one or more events, you typically initialize the semaphore to 0. If you use the semaphore to access a single shared resource, you need to initialize the semaphore to 1 (i.e., use it as a binary semaphore). Finally, if the semaphore allows your application to obtain any one of n identical resources, initialize the semaphore to n and use it as a counting semaphore.

The code to create a semaphore is shown in Listing 7.1.

# Listing 7.1 Creating a semaphore.

```
OS_EVENT *OSSemCreate (INT16U cnt)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR cpu_sr;
#endif
    OS_EVENT *pevent;

    if (OSIntNesting > 0) {
        return ((OS_EVENT *)0);
    }

    OS_ENTER_CRITICAL();
    pevent = OSEventFreeList;
    if (OSEventFreeList != (OS_EVENT *)0) {
        OSEventFreeList = (OS_EVENT *)OSEventFreeList->OSEventPtr;
    }
}
```